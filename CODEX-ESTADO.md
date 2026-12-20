# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 17:09** · publicado em **20/12/2026 17:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 17:09 · sessao 889982483a77 · FURO-APURADO-FALSE-EM-VEZ-DE-NONE · leitura · origem=Code

RESUMO: achado | proximo: construir após o pouso da ABONO-LE-O-CATALOGO | onde: app/ponto/services/dia_pago.py:378

## A — ENTRADA

| Pergunta | Resposta |
|---|---|
| Já faz? | **Não.** O código registra expressamente a dívida e continua gravando `False` para o dia em voo. `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:378`. |
| Quanto afeta? | 328 linhas, 296 colaboradores, segundo a medição de 19/12 declarada no anexo `x_1_backlog.txt:1`. |
| Cabe na origem com validação ou aviso? | A cura cabe na origem, mediante correção do contrato de lavratura. Validação cadastral não resolve esse estado incorreto. `CLAUDE.md:175-179,233-238`. |

**Entrada aprovada pelo critério de dimensão.** Os 296 colaboradores superam o corte de dez estabelecido em `CLAUDE.md:233-238`.

### As 328 linhas se corrigem na lavra seguinte?

Por desenho, sim, quando o dia passa a ser afirmado encerrado e o colaborador volta ao universo do recálculo. A lavratura substitui atomicamente as linhas anteriores da competência. `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:391-396`.

A resposta da lavra seguinte depende do encerramento efetivo do turno. Um turno ainda vivo ou sem encerramento afirmável pode continuar sem resposta. `app/ponto/turnos.py:2074-2091`.

Os anexos não individualizam as 328 linhas por data, encerramento, competência ou corrida seguinte. Portanto:

- Quantas já foram corrigidas — [nao verificado].
- Quantas permanecem em competência aberta — [nao verificado].
- Quantas chegaram a uma competência entregue — [nao verificado].
- Dinheiro incorreto efetivamente exportado — [nao verificado].

A sonda de divergência compara os valores conhecidos com a pertinência à lista dos afirmáveis. Um `False` indevido em dia fora dessa lista passa nessa comparação. `logs/REGISTRO-LIMPO/nove_sombra/r.md:796-809`, fornecido em x_2.

A dependência da ABONO-LE-O-CATALOGO está declarada em x_1 e sua construção consta em `app/docs/BACKLOG.md:2326`. Seu pouso efetivo está [nao verificado].

## B — MAPA DO FLUXO

| Etapa | Autoridade ou operação | Local |
|---|---|---|
| 1 | Motor produz `resultado.datas_falta`. | `app/ponto/services/fechamento.py:1467-1475` |
| 2 | `_furos_encerrados` filtra essa lista usando a juíza do encerramento. | `app/ponto/services/fechamento.py:447-502` |
| 3 | Fechamento entrega os furos afirmáveis à lavratura. | `app/ponto/services/fechamento.py:1441-1476` |
| 4 | `lavrar` transforma pertinência à lista em booleano. | `app/ponto/services/dia_pago.py:160-185,378` |
| 5 | Substituição atômica das linhas. | `app/ponto/services/dia_pago.py:391-396` |
| 6 | Vigia O140 procura linhas diárias com `NULL`. | `app/ponto/services/dia_pago.py:656-679` |
| 7 | Porta de exportação publica o contador estrutural. | `app/folha/porta_export.py:485-505,726-728` |

O ponto de perda da informação está entre as etapas 2 e 4. A lista filtrada reúne somente os furos afirmáveis e já perdeu a distinção entre dia limpo e dia ainda inap urável. `app/ponto/services/fechamento.py:481-502`, `app/ponto/services/dia_pago.py:378`.

### Autoridade única para a cura

`ponto.turnos.dia_encerrado` é a autoridade. Seu resultado depende do encerramento pelo fato e pelo instante previsto, incluindo turnos vivos que atravessam a meia-noite. `app/ponto/turnos.py:2001-2046,2074-2091`.

Já existe a operação em lote **`dias_encerrados`**, que devolve o mapa por data, carrega a janela de turnos e vínculos e aplica o mesmo predicado. `app/ponto/turnos.py:2094-2143`.

A candidata de construção é colher esse mapa para a janela inteira do colaborador, no mesmo instante da apuração, combinar com `resultado.datas_falta` na origem e entregar a resposta diária pronta ao escritor. Isso aproveita as autoridades existentes e elimina a consulta individual atualmente empregada no filtro. `app/ponto/services/fechamento.py:487-502`, `app/ponto/turnos.py:2094-2143`.

## C — LEITORES

Lista fechada dos consumidores explícitos encontrados na busca do campo no código de produção.

| Leitor | Resposta atual | Efeito da cura |
|---|---|---|
| `lavratura_sem_furo` — `app/ponto/services/dia_pago.py:656-679` | Qualquer linha diária nula denuncia competência sem apuração. | **Muda.** Deve reconhecer o `None` legítimo lavrado. |
| `_medir_dia_pago` — `app/folha/porta_export.py:485-505` | Acrescenta o colaborador à lista de lavraturas sem furo apurado. | A troca isolada para `None` produziria falso alarme. |
| Publicação da medida — `app/folha/porta_export.py:726-728,746,813` | Expõe e carimba o contador estrutural. | Recebe a classificação corrigida do vigia. |
| Selo — `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152` | Apresenta o contador esperado zero. | Recebe a mesma classificação corrigida. |
| Backfill — `app/ponto/services/dia_pago.py:739-748` | Seleciona todos os `NULL` existentes para apuração. | Precisa reconhecer os nulos legítimos para preservar seu significado. |
| Inventário do backfill — `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70` | Conta linhas nulas por versão e colaboradores. | Precisa distinguir nulo legítimo de candidato ao backfill histórico. |

### Exportação, prontidão e tela

**A porta de exportação dispararia um alarme falso com a alteração isolada do escritor.** Ela pressupõe que `NULL` em competência não exportada represente lavratura anterior à O140. `app/folha/porta_export.py:486-495`.

Esse contador é estrutural e está fora de `falhas`. Portanto, seu aumento isolado não constitui veto ao TXT por esse caminho. `app/folha/porta_export.py:726-728,795-813`.

Nenhum outro leitor explícito do campo foi encontrado decidindo prontidão, tela ou rubrica pelo `False`. Consumidores indiretos ou dinâmicos [nao verificado].

As listas `datas_furo_apurado` do espelho possuem origem própria no resultado do motor. `app/ponto/services/espelho.py:384`, `app/ponto/services/dia_decidido.py:351`, `app/relatorios/pdf_espelho.py:295`.

## D — ESCRITORES

| Escritor | Contrato | Efeito da obra |
|---|---|---|
| Lavratura normal | `app/ponto/services/dia_pago.py:160-185,378,391-396` | Passar a receber respostas por dia. |
| Retrato da exportada | `app/ponto/services/dia_pago.py:491-570` | Preservar a porta histórica dos três campos de grade. |
| Backfill O140 | `app/ponto/services/dia_pago.py:682-774` | Preservar a restrição às linhas históricas elegíveis e existentes. |
| Modelo e migração | `app/ponto/models.py:374-376`, `app/ponto/migrations/0073_diapago_furo_apurado.py:21` | A coluna já comporta os três estados. |

A lavratura normal tem dois chamadores declarados. Um foi localizado em `app/ponto/services/fechamento.py:1441-1476`. O segundo é referido em `app/ponto/services/fechamento.py:684-696`; sua localização exata está [nao verificado].

A saída `coletar_furos` possui consumidor próprio no comando histórico de backfill. Seu contrato de lista filtrada deve ser preservado. `app/ponto/services/fechamento.py:684-696`, `app/ponto/management/commands/apurar_furo_da_exportada.py:109-116`.

## E — LEIS HERDADAS

| Lei ou corte | Consequência nesta obra |
|---|---|
| L-073 — `app/docs/LEIS.md:102` | O teto é o encerramento pelo fato ou instante. |
| L-099 — `app/docs/LEIS.md:124` | O erro estrutural deve ser corrigido na estrutura. |
| L-092 — `app/docs/LEIS.md:127` | Gravado da exportada intocável. Diferença encaminhada ao DP. |
| L-110 — `app/docs/LEIS.md:138` | O gabarito é a regra sobre cadastro e batidas. |
| L-111 — `app/docs/LEIS.md:139` | Derivação órfã deve ser removida no ato da cura. |
| L-117 — `app/docs/LEIS.md:140` | Lei nova depende de corte literal. |
| L-121 — `app/docs/LEIS.md:144` | Reconstrução pela porta das não exportadas, com DIFF anterior e reversão, quando aplicável à cura. |
| L-123 — `app/docs/LEIS.md:146` | Nomear padrão existente e curar a classe. |
| L-124 — `app/docs/LEIS.md:147` | Horizonte para frente e preservação da fotografia histórica. |
| L-114 — `app/docs/LEIS.md:159` | Certificação pela bateria de cenários baseada na regra. |

O corte **CHAMADO-X-JUIZ-CORRIGIDO** estabelece a autoridade única do encerramento do turno e revoga o teto pela simples data civil. `app/docs/CORTES.md:55,62,465`.

Precedentes relevantes do backlog:

- ABONO-LE-O-CATALOGO em construção. `app/docs/BACKLOG.md:2326`.
- Caso histórico da competência 09, com dias fora do universo e preservação da lavratura. `app/docs/BACKLOG.md:3327`.
- Item específico desta obra, fornecido em `x_1_backlog.txt:1`. Linha correspondente no backlog da cópia [nao verificado].

Regras de obra:

- MÃO ÚNICA e RED primeiro. `CLAUDE.md:159-173`.
- Validação e aviso na origem quando o problema é de cadastro. `CLAUDE.md:175-179`.
- Paradas e perguntas de lei. `CLAUDE.md:189-203`.
- Entrada de OBRA. `CLAUDE.md:233-238`.

O `CLAUDE.md` encontrado está na raiz da cópia. `app/docs/CLAUDE.md` [nao verificado].

## F — CONTRATO DE ENTRADA

| Elemento | Contrato proposto | Lastro |
|---|---|---|
| Fonte do furo | `resultado.datas_falta` | `app/ponto/models.py:358-366` |
| Fonte do encerramento | `ponto.turnos.dias_encerrados`, pela autoridade existente | `app/ponto/turnos.py:2094-2143` |
| Instante | O mesmo `agora` da apuração | `app/ponto/services/fechamento.py:487-502` |
| Unidade | Colaborador, data do turno, competência e versão | `app/ponto/models.py:390-393`, `app/ponto/turnos.py:2127-2143` |
| Universo | Linhas diárias que a lavratura efetivamente produz | `app/ponto/services/dia_pago.py:191-210,320-324,372-379` |
| Exclusões | Linha de ajuste, ausência de linha e portas históricas de exportadas | `app/ponto/services/dia_pago.py:380-390,682-774` |

### Resposta por dia

| Estado | Valor |
|---|---|
| Encerrado e presente nos furos do motor | `True` |
| Encerrado e ausente dos furos do motor | `False` |
| Encerramento ainda não afirmado pela juíza | `None` |
| Chamador sem apuração de furo | `None` |
| Ajuste sem data | `None` |

Contrato derivado de `app/ponto/models.py:368-376`, `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:378-390`.

A exclusão explícita dos isentos já pertence à origem e deve ser preservada. `app/ponto/services/fechamento.py:447-502`.

### Lastro do desconhecido

Os dois motivos de `None` precisam ser distinguíveis pelo leitor. Minha candidata técnica é gravar, no `detalhe` existente da linha, um marcador explícito de encerramento não afirmado, somente quando a informação vier da apuração corrente. `app/ponto/models.py:383-386`, `app/ponto/services/dia_pago.py:378`.

O vigia passa a identificar `NULL` sem esse lastro, incluindo as linhas legadas sem marcador. Assim, sua resposta continua baseada na lavra, inclusive quando todos os dias de uma lavra forem legitimamente nulos. `app/ponto/services/dia_pago.py:656-679`, `app/docs/GLOSSARIO.md:34`.

Consultar novamente a juíza na leitura introduziria a diferença entre o instante da lavratura e o instante do vigia. `app/ponto/turnos.py:2074-2091`, `app/ponto/services/dia_pago.py:378`.

## G — MATRIZ DE CASOS

Cada linha é uma asserção candidata da bateria. O vermelho de hoje está classificado por inspeção do código. Execução dos testes [nao verificado]. [nao verificado]

| RED | Cadastro e batidas | Resposta da regra | Vermelho hoje? |
|---|---|---|---|
| R01 | Diurno previsto, durante o turno, sem batidas | `None` | Sim, nasce `False`. `dia_pago.py:378`, `turnos.py:2074-2091` |
| R02 | Diurno previsto, entrada registrada, ainda aguardando saída | `None` | Sim. `fechamento.py:481-502`, `dia_pago.py:378` |
| R03 | Diurno com par registrado antes do instante previsto de encerramento | `None` enquanto a juíza calar | Sim. `turnos.py:2074-2091`, `dia_pago.py:378` |
| R04 | Noturno 19h–7h, na manhã seguinte às 6h, sem encerramento | `None` | Sim. `turnos.py:2001-2046`, `dia_pago.py:378` |
| R05 | Dia passado com turno ainda vivo | `None` | Sim. `turnos.py:2074-2091`, `dia_pago.py:378` |
| R06 | Dia encerrado, furo presente em `datas_falta` | `True` | Controle verde. `fechamento.py:487-502`, `dia_pago.py:378` | [nao verificado]
| R07 | Dia encerrado, par completo e sem furo pelo motor | `False` | Controle verde. `dia_pago.py:378` | [nao verificado]
| R08 | R01 seguido de encerramento sem par | Transição `None → True` | Vermelho na primeira lavra. `fechamento.py:481-485`, `dia_pago.py:378,391-396` |
| R09 | R02 seguido de encerramento com par completo | Transição `None → False` | Vermelho na primeira lavra. `fechamento.py:481-485`, `dia_pago.py:378,391-396` |
| R10 | Isento de ponto, excluído pela origem | Sem furo afirmado pela exclusão existente | Controle. `fechamento.py:447-502` |
| R11 | Dia sem previsto, havendo linha diária e juíza sem afirmar encerramento | `None` no contrato diário | Sim, se a linha existir. `turnos.py:2034-2037`, `dia_pago.py:378`. Existência da linha [nao verificado]. |
| R12 | Chamador sem apuração, linha diária nula legada | `None` com denúncia O140 | Controle verde. `dia_pago.py:178,679` | [nao verificado]
| R13 | Nova lavra com `None` legítimo, inclusive todos os dias nulos | Vigia sem denúncia O140 | Sim após a troca isolada do escritor. `dia_pago.py:679`, `porta_export.py:491-495` |
| R14 | Linha de ajuste da competência | `None`, fora do vigia diário | Controle verde. `dia_pago.py:380-390,679` | [nao verificado]
| R15 | Exportada com dinheiro e lavratura existentes | Fotografia preservada | Controle obrigatório. `app/docs/LEIS.md:127`, `porta_export.py:457-490` |

Nos caminhos abreviados da matriz, `dia_pago.py` e `fechamento.py` pertencem a `app/ponto/services/`, `turnos.py` a `app/ponto/` e `porta_export.py` a `app/folha/`.

Acrescentar ao certificado o controle de independência entre furo geométrico e falta decidida por ausência cadastrada. Os dois fatos têm autoridades e campos diferentes. `app/ponto/models.py:358-366`.

## H — PADRÃO NOMEADO

**Tagged union / sum type (TIPO-SOMA)** — `app/docs/GLOSSARIO.md:34`.

É o padrão principal. A apuração positiva, a apuração negativa e o desconhecido são estados distintos.

**Single Writer Principle** — `app/docs/GLOSSARIO.md:12`.

A origem transmite a resposta da autoridade existente e o escritor a lavra no ato já estabelecido. `app/ponto/turnos.py:2094-2143`, `app/ponto/services/dia_pago.py:372-396`.

## I — ARQUIVOS E MUTANTES

### ARQUIVOS a tocar

Menor lista candidata, preservando os contratos dos consumidores identificados.

| Arquivo | Alteração |
|---|---|
| `app/ponto/services/fechamento.py:447-502,684-696,1441-1476` | Colher encerramento em lote, montar respostas diárias e alimentar ambos os chamadores. |
| `app/ponto/services/dia_pago.py:160-185,378,656-679,739-748` | Lavrar o estado diário, distinguir a origem do `None` no vigia e proteger o backfill. |
| `app/ponto/models.py:368-386` | Atualizar o contrato documentado dos três estados e do lastro utilizado. |
| `app/folha/porta_export.py:486-495` | Corrigir a premissa documentada sobre a nulidade. |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70` | Ajustar o universo de candidatos ao backfill histórico. |
| `app/ponto/tests/test_inventario_ausencia.py:143` | Bateria da regra e das transições da lavratura. |
| `app/folha/tests/test_porta_do_export.py:165` | Controles de legado, `None` legítimo e exportação. |

A coluna existente já aceita `None`. A candidata dispensa migração de esquema. `app/ponto/models.py:374-376`.

### Sete mutantes

| Mutante | Deve morrer em |
|---|---|
| M1 — Trocar `None` legítimo por `False`. `dia_pago.py:378` | R01–R05 |
| M2 — Entregar a lista crua do motor e afirmar furo antes do encerramento. `fechamento.py:487-502` | R01, R04 |
| M3 — Encerrar usando data anterior a hoje. `app/docs/CORTES.md:55,62` | R04, R05 |
| M4 — Tratar uma lista apurada vazia como ausência de pergunta. `dia_pago.py:178` | R07 |
| M5 — Denunciar todo `NULL`, inclusive o legítimo. `dia_pago.py:679` | R13 |
| M6 — Calar todo `NULL`, inclusive o legado sem lastro. `dia_pago.py:679` | R12 |
| M7 — Incluir `None` legítimo na atualização histórica do backfill. `dia_pago.py:739-763` | R13, R15 |

Certificar também que a carga do encerramento ocorre por janela e mantém a paridade com a juíza individual. `app/ponto/turnos.py:2094-2143`.

## J — DINHEIRO

### Competência aberta

A correção isolada do estado de furo não altera rubricas nem somatórios. O campo representa a geometria do dia, enquanto a falta decidida reside nos campos monetários próprios. `app/ponto/models.py:358-376`, `app/ponto/services/dia_pago.py:174-185`.

A próxima lavra normal pode substituir o estado pelo resultado afirmável, usando a porta atômica existente. `app/ponto/services/dia_pago.py:391-396`.

Para o pouso, comprovar o DIFF monetário e a reconstrução pela porta comum das competências abertas abrangidas, conforme o contrato aplicável de `app/docs/LEIS.md:144` e `app/docs/PLANO-PADROES.md:29-31`.

### Competência entregue

**Gravado da exportada intocável.** L-092, `app/docs/LEIS.md:127`.

A exceção histórica O140 possui autorização e porta próprias, para apuração aditiva em linhas existentes. `app/ponto/services/dia_pago.py:682-774`. Esta obra não autoriza novas escritas sobre o passado exportado.

A porta de exportação já preserva a fotografia e restringe o retrato aos campos de grade previstos. `app/folha/porta_export.py:427-435,457-484`.

O efeito monetário efetivo das 328 linhas é [nao verificado]. A medição fornecida não contém valores exportados nem DIFF financeiro dessas linhas.

## K — PERGUNTAS DE LEI

**0.**

| Candidata examinada | Resolução |
|---|---|
| Qual autoridade diz encerrado? | Respondida por L-073 e pelo corte. `app/docs/LEIS.md:102`, `app/docs/CORTES.md:55,62,465`. |
| Como representar desconhecido? | Respondida pelo contrato de três estados e pelo TIPO-SOMA. `app/ponto/models.py:368-376`, `app/docs/GLOSSARIO.md:34`. |
| Como preservar a exportada? | Respondida por L-092. `app/docs/LEIS.md:127`. |
| Como distinguir os dois motivos de `None`? | Decisão técnica de representação do lastro e leitura do estado existente. `CLAUDE.md:195-203`. |

A política de exportação permanece a já estabelecida, com o vigia estrutural fora de `falhas`. `app/folha/porta_export.py:726-728`.

## L — BRIEF DO CONSTRUTOR

**PAPEL: construir**

OBRA FURO-APURADO-FALSE-EM-VEZ-DE-NONE. Curar o contrato diário na origem, depois do pouso da ABONO-LE-O-CATALOGO. `x_1_backlog.txt:1`, `app/ponto/services/fechamento.py:481-485`.

**ARQUIVOS:**

- `app/ponto/services/fechamento.py:447-502,684-696,1441-1476`
- `app/ponto/services/dia_pago.py:160-185,378,656-679,739-748`
- `app/ponto/models.py:368-386`
- `app/folha/porta_export.py:486-495`
- `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70`
- `app/ponto/tests/test_inventario_ausencia.py:143`
- `app/folha/tests/test_porta_do_export.py:165`

**leitores:**

`lavratura_sem_furo`, porta de exportação, selo do contador e inventário/backfill O140. `app/ponto/services/dia_pago.py:679,739-748`, `app/folha/porta_export.py:491-495,728,813`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152`, `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70`.

**escritores:**

Lavratura normal, retrato histórico e backfill O140. `app/ponto/services/dia_pago.py:378,491-570,761-763`.

**perguntas de lei: 0**

`app/docs/LEIS.md:102,127`, `app/docs/GLOSSARIO.md:34`.

**DECISOES:**

1. Empregar TIPO-SOMA e Single Writer Principle. `app/docs/GLOSSARIO.md:12,34`.
2. Colher encerramento pela janela inteira, usando `dias_encerrados` e o mesmo instante da apuração. `app/ponto/turnos.py:2094-2143`.
3. Compor a resposta diária na origem e alimentar a lavratura. `app/ponto/services/fechamento.py:481-502`, `app/ponto/services/dia_pago.py:378`.
4. Registrar o lastro do `None` legítimo no ato existente. Candidata técnica baseada em `app/ponto/models.py:383-386`.
5. Preservar o alarme de ausência de apuração histórica e o contrato de `coletar_furos`. `app/ponto/services/dia_pago.py:656-679`, `app/ponto/services/fechamento.py:684-696`.
6. 

[truncado em 20000 de 21011 caracteres]

## 20/12 17:09 · sessao 1d31fcd38d1f · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | proximo: construir volta 5 pela LEI-PAR-ANINHADO, apos conferencia de sobreposicao | onde: app/escala/utils.py:480

# PAR-NAO-ADJACENTE — dossiê da volta 5

## A. ENTRADA

**Já faz?** Parcialmente. O juiz reconhece pares declarados com pontas não adjacentes, mas `_papeis_do_turno` exige `_iz == _i + 1` para transcrevê-los. A divergência pertence à ESTRUTURA. `app/ponto/turnos.py:791`, `app/escala/utils.py:480`, `app/docs/LEIS.md:124`.

**Quanto afeta?**

| Competência | Universo | Colabs | Dias | Exportada errada | Fonte |
|---|---:|---:|---:|---|---|
| 08/2026 | 779 | 13 | 14 | Não medido | x_2, d2.out:3 |
| 09/2026 | 737 | 3 | 4 | Não medido | x_2, d2.out:7 |
| 10/2026 | 698 | 3 | 4 | Não | x_2, d2.out:12 |
| 11/2026 | 654 | 3 | 3 | Não | x_2, d2.out:18 |
| 12/2026 | 603 | 0 | 0 | Não | x_2, d2.out:24 |

Total de 25 dias e 22 ocorrências colaborador-competência. Quantidade de colaboradores distintos entre competências e minutos afetados na frota [nao verificado]. `x_2, d2.out:3,7,12,18,24`.

**Decisão de entrada — obra.** Agosto ultrapassa o limite de dez colaboradores. Outubro, novembro e dezembro, considerados individualmente, cabem no critério de saída simples. A classificação consolidada como obra já consta da peneira. `CLAUDE.md:233`, `app/docs/CORTES.md:744`, `app/docs/BACKLOG.md:1372`.

**Cabe na origem?** Sim, mediante correção da transcrição da geometria existente. Validação de cadastro ou aviso são insuficientes para recuperar o par que o juiz já reconheceu. `app/escala/utils.py:450`, `app/ponto/turnos.py:781`.

## B. MAPA DO FLUXO

| Etapa | Autoridade |
|---|---|
| Ler ata, DNA e batidas | `app/ponto/turnos.py:1562` |
| Extrair pares marcados, com prioridade ao declarado | `app/ponto/turnos.py:781` |
| Distinguir intervalo e pausa abaixo do piso | `app/ponto/turnos.py:485`, `:532` |
| Transcrever papéis sobre os índices das batidas | **`app/escala/utils.py:450`** |
| Assentar bordas, pares e soltas nos marcos | `app/escala/utils.py:524` |
| Produzir células e órfãs | `app/escala/utils.py:617` |
| Montar ata em memória e reparear | `app/escala/utils.py:2042`, `:2053` |
| Obter realizado da autoridade | `app/escala/utils.py:2207` |
| Formar e lavrar ata | `app/ponto/services/cartorio.py:770`, `:2206` |

O circuito fecha pela leitura da ata produzida. Portanto, uma mudança de lâmpada pode alterar o papel entregue na próxima leitura e, consequentemente, o turno utilizado no cálculo. `app/escala/utils.py:2018`, `app/ponto/turnos.py:1562`.

## C. LEITORES

### C.1. Lista fechada dos chamadores diretos do alinhamento encontrados

| Leitor | Recebe a mudança diretamente? |
|---|---|
| `_match_marcos`, único chamador de `_papeis_do_turno` | Sim. `app/escala/utils.py:628` |
| Builder por turno, alinhamento definitivo | Sim, recebe `turno=`. `app/escala/utils.py:1853` |
| Builder por turno, pré-passagem | Não, usa `derivar=False`. `app/escala/utils.py:1802` |
| Builder single | Não, usa `derivar=False`. `app/escala/utils.py:818` |
| `marco_ocupado_pela_batida` | Não diretamente. `app/escala/utils.py:440` |
| Zona 5 do motor | Não diretamente. `app/ponto/motor_calculo_v2.py:3353` |
| Detector de anomalias | Não, usa `derivar=False`. `app/chamados/detector_anomalias.py:200` |

`cumpriu_a_volta_do_intervalo` consulta `marco_ocupado_pela_batida`, portanto herda o caminho sem turno explícito. `app/escala/regua_defesa.py:487`.

### C.2. Qual leitor da ata muda de resposta?

**`papel_por_minuto_da_ata`**. A lâmpada interna reconhecida entrega papel de pausa. A batida interna sem marco pode entregar `X`. No caso do anexo, a cura troca quais instantes são as pontas reconhecidas da pausa. `app/ponto/turnos.py:1562`, `:1639`, `app/docs/BACKLOG.md:1372`.

Leitores subsequentes identificados:

- `periodos_do_dia`, autoridade que interpreta a ata. `app/ponto/juiz_batida.py:240`, `app/ponto/turnos.py:1565`.
- Pareador alimentado pela ata. `app/ponto/turnos.py:1905`.
- Motor. `app/ponto/motor_calculo_v2.py:548`.
- Fechamento. `app/ponto/services/fechamento.py:404`.

### C.3. Leitores identificados do realizado

| Arquivo | Linha |
|---|---:|
| `app/escala/services/leitor_celula.py` | 552 |
| `app/escala/folgas.py` | 758 |
| `app/ponto/services/cartorio.py` | 782 |
| `app/ponto/services/espelho.py` | 929 |
| `app/ponto/supra_juiz.py` | 249 |
| `app/colaboradores/services/calendario.py` | 484 |
| `app/folha/causas.py` | 108, 174, 195 |
| `app/folha/validacao_pdf.py` | 48 |
| `app/ponto/status_dia.py` | 190 |
| `app/folha/porta_export.py` | 560 |
| `app/ponto/services/bordas_realizado.py` | 87 |
| `app/escala/orfa_classe.py` | 52 |
| `app/ponto/services/dia_pago.py` | 423 |

A varredura de referências alcançou esses sítios. Fechamento transitivo de todos os consumidores de ata e de realizado [nao verificado].

## D. ESCRITORES

| Sítio | Efeito |
|---|---|
| `app/escala/utils.py:2042` | Ata provisória em memória para realimentar o juiz |
| `app/escala/utils.py:2219` | Número realizado no resultado do builder |
| `app/ponto/services/cartorio.py:770` | Formação da ata |
| `app/ponto/services/cartorio.py:2206` | Encaminhamento da ata para lavratura |
| `app/ponto/portas/celula.py:1646` | Porta canônica `lavrar_veredito` |
| `app/ponto/portas/celula.py:1698`, `:1725` | Atribuições à ata pela porta |

O modelo declara `lavrar_veredito(ata=)` como escritor único. Foi localizada outra atribuição em `app/ponto/portas/celula.py:1850`, cuja natureza não foi conferida. Exclusividade efetiva dos escritores [nao verificado]. `app/escala/models.py:1936`.

## E. LEIS HERDADAS

| Lei | Consequência para a volta 5 |
|---|---|
| LEI-PAR-ANINHADO | Externa declarada prevalece, interna absorvida, contador `aninhado_absorvido` e trilha. Outros intervalos em conflito conservam HEAD. `app/docs/PROMPTS.md:2003` |
| L-007 | Escritor único e trilha. `app/docs/LEIS.md:65` |
| L-032 | Intervalo cadastrado e reconhecimento da pausa. `app/docs/LEIS.md:82` |
| L-084 | Guarda das duas pontas superiores a três horas. `app/docs/LEIS.md:118` |
| L-085 | Jornada pertence ao dia de início. `app/docs/LEIS.md:119` |
| L-087 | Papel vem da ata e do DNA, instante vem da batida. `app/docs/LEIS.md:121` |
| L-099 | Coerência determinística, idempotência e classificação por dono. `app/docs/LEIS.md:124` |
| L-092 | Gravado de exportada protegido. `app/docs/LEIS.md:127` |
| L-110 | Casos respondidos pela regra, RED primeiro. `app/docs/LEIS.md:138` |
| L-123 | Padrão nomeado obrigatório. `app/docs/LEIS.md:146` |
| L-124 | Horizonte, fotografia do passado e backfill. `app/docs/LEIS.md:147` |

Cortes aplicáveis:

- ESPELHO-ONLINE-0312-1810 — recomposição operacional e lista das diferenças ao DP. `app/docs/CORTES.md:726`.
- LACO-MEDE-IMPACTO-1712-1530 — alcance medido antes da decisão do laço. `app/docs/CORTES.md:744`.
- Registro da obra e rejeição expressa da volta 4. `app/docs/BACKLOG.md:1372`.
- Origem, testemunha, juiz existente, RED, escritor único e escopo literal. `CLAUDE.md:11`, `:12`, `:17`, `:20`, `:24`, `:28`, `:38`.

## F. CONTRATO DE ENTRADA

- **Fonte:** turno fechado e pares reconhecidos pelo juiz, com identificação da pausa declarada. `app/ponto/turnos.py:781`, `app/escala/utils.py:450`.
- **Unidade:** ocorrência de batida identificada pelo instante completo em `locs`. A saída é uma lista `(k, papel)` na ordem cronológica das batidas. `app/escala/utils.py:460-487`.
- **Universo:** turno transcrevível, com entrada e saída presentes, todas as suas batidas localizáveis e disponíveis. `app/escala/utils.py:458-466`.
- **Exclusões:** turno aberto, ausência de borda, batida ausente ou consumida. Permanecem os caminhos de alinhamento existentes. `app/escala/utils.py:456`, `:661`.
- **Bordas:** entrada e saída são exclusivas dos papéis `ent` e `sai`. `app/escala/utils.py:471`, `:480`, `:486`.
- **Identidade de pausa:** número crescente para cada par aceito, em ordem cronológica. `app/escala/utils.py:482-483`, `:552`.
- **Precisão:** instante completo na transcrição, minuto local na leitura da ata. Ambiguidade de duas batidas no mesmo minuto continua sujeita às guardas do leitor. `app/escala/utils.py:464`, `app/ponto/turnos.py:1614`, `:1749`.

A absorção exige distinguir efetivamente a externa declarada. `_pares_marcados` dispõe dos carimbos `_intra_declarado`, enquanto as duas consultas atualmente entregam tuplas de instantes. `app/ponto/turnos.py:521`, `:548`, `:791`.

## G. MATRIZ DE CASOS

Resultados estáticos esperados. Execução efetiva dos REDs neste hash [nao verificado].

| Caso | Cadastro e batidas | Resposta pela regra | Vermelho hoje? | Fonte |
|---|---|---|---|---|
| R1 | 08/12/13/17, E08 S12 E12:20 E13 S17 | Par 12–13 inteiro, 12:20 solta | Sim | `app/escala/utils.py:480`, x_4 |
| R2 | Noturno, bordas 14:51–02:50, pausa declarada 20–22, duas soltas internas | Par 20–22, 599 min | Sim, papéis | `app/escala/utils.py:480`, x_4 |
| R3 | Mesmo noturno, pausa declarada 21:01–22, soltas 20 e 21:02 | Par 21:01–22, 660 min, órfãs 20 e 21:02 | Sim | `app/docs/BACKLOG.md:1372`, x_4 |
| R4 | Duas pausas cadastradas, 10–11 e 14–15, uma solta dentro de cada | Pares 0 e 1, quatro pontas assentadas | Sim | `app/escala/utils.py:480`, x_4 |
| R5 | Três pausas, 10–11, 13–14, 16–17, soltas internas | Pares 0, 1 e 2 | Sim | `app/escala/utils.py:480`, x_4 |
| R6 | 08/12/13/17, externa declarada 12–13, interna 12:10–12:30 | Só externa, absorvido=1, trilha | Sim | `app/docs/PROMPTS.md:2003` |
| R7 | Externa declarada 20–22, interna de oito segundos | Externa preservada, absorvido=1, trilha | Sim | `app/docs/PROMPTS.md:2003`, x_4 |
| R8 | Intervalos cruzados 12–12:30 e 12:10–13 | Resposta adjacente do HEAD | Controle | `app/docs/PROMPTS.md:2003`, `app/escala/utils.py:480` |
| R9 | Pausa 10–11, pausa curta separada 14–14:02 | Ambas conservam seu papel | Controle | `app/escala/utils.py:468`, x_4 |
| R10 | Par curto cruzando intervalo reconhecido | Intervalo prevalece na transcrição, caso isolado com mock | Sim, segundo x_4 | `app/ponto/turnos.py:485`, `:781`, x_4 |
| R11 | Par adjacente regular | Mesmos papéis e lâmpadas | Controle | `app/escala/utils.py:480` |
| R12 | `locs` fora de ordem e timestamps repetidos | Ordem de `_bats`, primeiro índice de `locs` conforme contrato atual | Controle | `app/escala/utils.py:460-464`, x_4 |
| R13 | Par cuja segunda ponta coincide com a última batida | Última batida exclusivamente `sai` | Controle | `app/escala/utils.py:480`, `:486` |
| R14 | Turno aberto, batida ausente ou consumida | `None` | Controle | `app/escala/utils.py:458-466` |
| R15 | R3, reler a ata curada e montar novamente | Mesmo par, mesmas lâmpadas, mesmas órfãs e 660 min | Provar em integração | `app/escala/utils.py:2042`, `:2207` |

R4 e R5 precisam também verificar o alinhador, pois a numeração dos pares determina o casamento com as pausas do cadastro. `app/escala/utils.py:550-585`.

## H. PADRÃO NOMEADO

**`padrao=fonte unica`**, alias estabelecido de Single Source of Truth. A transcrição deve conservar a resposta do juiz e a ata resultante deve realimentar a mesma autoridade. `app/docs/GLOSSARIO.md:11`, `app/docs/PLANO-PADROES.md:49`, `app/docs/LEIS.md:146`.

## I. ARQUIVOS, REAPROVEITAMENTO E MUTANTES

### Aproveita-se do x_4

- Casamento não adjacente de pares independentes, conservação das bordas e numeração crescente.
- Retorno ordenado pela posição em `_bats`, preservando o índice `k` original.
- Casos com uma, duas e três pausas, noturno, timestamps repetidos, desordem de `locs` e ponta final.
- Distinção entre testes com pareador real e testes com consultas simuladas. [nao verificado]

Fonte dos quatro itens: x_4, hunks de `app/escala/utils.py:451` e `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:47`.

### O que a lei derruba

- O teste que conserva o intervalo interno adjacente e veta a externa declarada. `x_4, app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:166`, `app/docs/PROMPTS.md:2003`.
- O controle de aninhamento que mantém ambas as pausas soltas quando realmente existe externa declarada. `x_4, app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:266`, `app/docs/PROMPTS.md:2003`.
- A aplicação da guarda de conflitos antes de distinguir o caso legal de absorção. `x_4, app/escala/utils.py:452`, `app/docs/PROMPTS.md:2003`.

**A alteração da catraca do x_4 ficou superada.** Hoje existe `CONTAGENS_REGISTRADAS` e teste que aceita deslocamento de linhas. O ajuste de `LINHAS_REGISTRADAS` do patch antigo perdeu sua finalidade. `app/core/tests/test_medida_turno_do_par.py:249`, `:562`, `app/docs/BACKLOG.md:2555`.

### Menor lista de arquivos

| Arquivo | Finalidade |
|---|---|
| `app/escala/utils.py` | Correção de `_papeis_do_turno`, linha 450 |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py` | REDs e controles na família existente, linha 114 |

**Ponto obrigatório de integração:** `app/ponto/turnos.py::_pares_marcados`, linha 781. Se a absorção permanecer apenas na transcrição, o realizado ainda pode receber os dois intervalos e descontá-los cumulativamente. A execução de R6 com o pareador real deve determinar a alteração necessária nesse arquivo para cumprir integralmente a lei. `app/ponto/turnos.py:739-742`.

Sítio existente adequado para emitir a trilha e o contador [nao verificado].

### Conferência de sobreposição com INTERVALO-PRE-ASSINALADO-CONTRATO

| Função a conferir | Local |
|---|---|
| `_papeis_do_turno` — alteração principal desta obra | `app/escala/utils.py:450` |
| `_alinhar_por_papel` — contrato consumido | `app/escala/utils.py:524` |
| `_match_marcos` — entrada da transcrição | `app/escala/utils.py:617` |
| `montar_grade_prevista_periodo_por_turno` — ata e realizado | `app/escala/utils.py:1409`, `:1853`, `:2042`, `:2219` |
| `_pares_marcados`, `intervalos_do_turno`, `realizado_dos_turnos` — efeitos da absorção | `app/ponto/turnos.py:781`, `:485`, `:690` |

O corte da INTERVALO estabelece a autoridade `periodos_do_dia` e a leitura do cadastro pelo juiz existente. A lista de funções efetivamente modificadas na cópia externa [nao verificado]. `app/docs/CORTES.md:794`.

### Oito mutantes

| Mutante | Caso que deve matar |
|---|---|
| Restaurar a exigência de adjacência | R1 |
| Escolher a solta mais próxima em lugar da ponta declarada | R3 |
| Fixar o número de par em 0 ou 1 | R5 |
| Permitir que o interno vete a externa declarada | R6 |
| Absorver intervalo cruzado como se fosse aninhado | R8 |
| Apagar pausa curta independente | R9 |
| Ordenar a saída por `k` em vez da cronologia | R12 |
| Admitir segunda ponta na última batida | R13 |

Mutantes propostos a partir de `app/escala/utils.py:460-487`, `app/docs/PROMPTS.md:2003` e x_4. Resultado de execução [nao verificado].

## J. DINHEIRO

Há três efeitos distintos a conferir.

**1. Transcrição de um turno já julgado.** O cálculo de `realizado_dos_turnos` usa as bordas e os intervalos do próprio turno. A correção isolada de `_papeis_do_turno` preserva essa aritmética. Para o caso de 21:01–22, são 719 − 59 = 660 minutos. Com pausa de 20–22, são 719 − 120 = 599 minutos. `app/ponto/turnos.py:723-752`, x_4.

**2. Remontagem da ata.** A ata entra novamente no pareador antes do cálculo do realizado. Por essa rota existe possibilidade concreta de mudança de minuto, e o caso histórico registra diferença de 61 minutos. `app/escala/utils.py:2042`, `:2053`, `:2207`, `app/docs/BACKLOG.md:1372`.

**3. Aninhamento acima do piso.** Para R6, se o juiz entregar simultaneamente 12–13 e 12:10–12:30, o somatório atual desconta 80 minutos de 540, produzindo 460. A regra da externa única corresponde a 480 minutos. É necessário provar a absorção também nessa passagem antes de declarar a propriedade de conservação dos minutos. `app/ponto/turnos.py:739-742`, `app/docs/PROMPTS.md:2003`.

| Estado da competência | Tratamento |
|---|---|
| Aberta | Rejulgar pela porta existente, conferir diferenças de ata e minutos e encaminhar alterações ao DP. `app/docs/CORTES.md:726` |
| Entregue/exportada | Preservar gravado, registrar divergência para o DP conforme a lei. `app/docs/LEIS.md:127` |

A comp09 de col211 consta no relato histórico como já gravada com 660 minutos. `app/docs/RELATO-ARQUIVO.md:47282`. Quantidade atual de minutos ou valores financeiros incorretos exportados [nao verificado], conforme x_2.

## K. PERGUNTAS DE LEI

**0.**

A precedência da externa declarada, absorção, contador, trilha e tratamento dos intervalos em conflito estão respondidos pela LEI-PAR-ANINHADO. A rota técnica da absorção e emissão da trilha deve ser definida pela autoridade e pelo escritor existentes. `app/docs/PROMPTS.md:2003`, `app/docs/LEIS.md:65`, `CLAUDE.md:200-204`.

## L. BRIEF DO CONSTRUTOR

**PAPEL: construir**

Obra PAR-NAO-ADJACENTE, volta 5, MÃO ÚNICA. Rebase sobre a árvore posterior ao pouso da INTERVALO-PRE-ASSINALADO-CONTRATO, conferindo as funções indicadas em I. `app/docs/BACKLOG.md:1372`, `app/docs/CORTES.md:794`.

**ARQUIVOS:**

- `app/escala/utils.py:450`
- `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:114`
- `app/ponto/turnos.py:781` — incluir se necessário à absorção demonstrada pelo RED integrado R6.

**leitores:** `_match_marcos`, builder por turno, cartório, `papel_por_minuto_da_ata`, retorno ao pareador e leitores do realizado descritos em C. `app/escala/utils.py:628`, `:1853`, `:2042`, `app/ponto/turnos.py:1562`.

**escritores:** ata pela porta `lavrar_veredito`; realizado pelo builder consultando a autoridade. `app/ponto/portas/celula.py:1646`, `app/escala/utils.py:2219`.

**perguntas de lei: 0**

**DECISOES:**

1. Transportar as duas pontas do par reconhecido através das batidas soltas. `app/escala/utils.py:450`.
2. Preservar a externa declarada quando houver pausa inteiramente aninhada. Emitir `aninhado_absorvido` e trilha. `app/docs/PROMPTS.md:2003`.
3. Conservar a resposta adjacente nos demais conflitos entre intervalos. `app/docs/PROMPTS.md:2003`.
4. Conservar ordem cronológica, índices, bordas, guardas de transcrição, L-084 e cluster-guard. `app/escala/utils.py:460`, `:480`, `:602`, `:631`.
5. Conferir R6 na autoridade do realizado, incluindo a possível dupla subtração. `app/ponto/turnos.py:739`.
6. Preservar o gravado exportado e respeitar o horizonte. `app/docs/LEIS.md:127`, `:147`.
7. `padrao=fonte unica`. `app/docs/GLOSSARIO.md:11`.

**TESTES:** [nao verificado]

- Matriz R1–R15, RED primeiro, controles e oito mutantes de I.
- Selo integrado de relavratura e convergência, com pareador real.
- Conferência de minutos do caso noturno e do aninhamento acima do piso.
- Contagem da catraca AST vigente e suíte inteira. [nao verificado]

Fundamento: `CLAUDE.md:20`, `app/docs/LEIS.md:138`, `app/core/tests/test_medida_turno_do_par.py:562`.

---

**Limites da leitura:** conferência do hash Git indisponível na cópia sem metadados Git [nao verificado]. Permanecem pendentes o censo transitivo integral de leitores, a identificação exata da porta da trilha, o número de aninhados na frota, a execução dos REDs e a comparação com a cópia externa da INTERVALO [nao verificado]. Nenhum arquivo foi construído, editado ou apagado.

## 20/12 17:08 · sessao 0aaec650107b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar a ordem Vínculo × Empresa × Colaborador com as demais partes do mapa | onde: app/colaboradores/services/vinculo.py:896-950 e app/ponto/portas/celula.py:267-280

## 1. Mapa das portas

Leitura parcial realizada no limite de oito comandos. O conteúdo dos signals e algumas etapas das cascatas ficaram pendentes. [nao verificado]

Para leitura da tabela:

- **V** = `EscalaColaborador`, o vínculo de escala (`app/escala/models.py:1007-1010`).
- **C** = Colaborador, **E** = Empresa, **P** = Posto, **CD** = CelulaDia.
- **R** = DisputaSupervisao → ChamadoColaborador → PerguntaDisputa, quando presentes no universo solicitado (`app/chamados/models.py:3308-3340`).
- **FK** indica referência ao pai sujeita à trava de integridade referencial. O momento exato da aquisição depende das constraints efetivas do banco. [nao verificado]
- **NV** = [nao verificado].

### A. Feriado, vínculo e estrutura

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `aplicar_marca` | ① P `select_for_update(no_key=True)` e UPDATE da marca. ② P → transição do chamado. ③ P → V UPDATE → E → C, quando há cobrança viva na regeneração → CD INSERT/UPDATE. Futuras também travadas por `(colaborador_id,data)`. `app/colaboradores/services/feriado_do_posto.py:326,337,348,355,366,371`; `app/colaboradores/services/estrutura.py:94`; `app/colaboradores/services/vinculo.py:930,943,949`; `app/folha/export.py:612`; `app/chamados/models.py:3304`; `app/ponto/portas/celula.py:278-280,345-357`; `app/ponto/services/cadastro_futuro.py:32`. | Três segmentos, com um atomic por chamado e por vínculo. `feriado_do_posto.py:325,347,365` | **Parcial.** Relê P e candidatos, inclusive vínculo, cargo e dono do dia, sob P. O plano inicial limita os candidatos dos segmentos seguintes. `feriado_do_posto.py:224-225,254-259,332,346-371` | Trilha da marca, transição, nota e propagação dentro dos respectivos segmentos. Regeneração com pedido mensal durável no ramo de cobrança. `feriado_do_posto.py:340-360`; `app/ponto/portas/celula.py:407-422` | Autor, motivo, município, marca ainda vigente, pertencimento ao posto e feriado. Trava de C condicional na regeneração. `feriado_do_posto.py:275-285,315-320,349-370`; `app/ponto/portas/celula.py:271-280` | Ato humano. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:3-6,121-124` |
| `reaplicar_marca` | Mesma sequência da propagação acima, P → V → E → C → CD no ramo com cobrança. `feriado_do_posto.py:327-332,365-379`; `app/colaboradores/services/vinculo.py:930-950`; `app/ponto/portas/celula.py:267-280,345-357` | Segmentos de `aplicar_marca`. `feriado_do_posto.py:325,365` | **Parcial.** A própria marca desejada vem do posto relido. `feriado_do_posto.py:327-330,366-371` | Regeneração e trilha do vínculo. `app/colaboradores/services/vinculo.py:931-952` | Marca declarada e vínculo divergente. `feriado_do_posto.py:329-330,369-370` | Serviço público. Chamador em produção NV. |
| `previa_da_marca` | Mesmas travas da porta real, acumuladas sob atomic externo. `feriado_do_posto.py:418-424` | `feriado_do_posto.py:418` | Parcial, conforme `aplicar_marca`. `feriado_do_posto.py:419-421` | Executa porta real e desfaz a transação. Efeitos externos internos às dependências NV. `feriado_do_posto.py:422-426` | Exige `HASNER_SOMBRA=True`. `feriado_do_posto.py:399-403` | Prévia humana, fora de produção por guarda explícita. |
| Comando `marcar_feriado_do_posto` | Delega a `aplicar_marca` ou `previa_da_marca`. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:121-124` | Conforme serviço chamado | Parcial, conforme serviço chamado | Conforme serviço chamado | `--apply`, escolha explícita OPERA/FECHA, autor e motivo. `marcar_feriado_do_posto.py:27-39,71-75,118-124` | Pessoa |
| Comando `sincronizar_feriado_admin` | V UPDATE em cada `marcar_trabalha_em_feriado` → E → C condicional à cobrança → CD. Futuras com trava CD. Nenhuma trava explícita de P no trecho executável do comando. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73`; `app/colaboradores/services/vinculo.py:896,930-950`; `app/ponto/portas/celula.py:267-280,345-357`; `app/ponto/services/cadastro_futuro.py:32` | Por vínculo, `vinculo.py:896`; regeneração, `celula.py:267`; futuras, `cadastro_futuro.py:52` | **Não.** Lista, cargo, marca, template e valor desejado são decididos antes da chamada escritora. `sincronizar_feriado_admin.py:45-73`; `vinculo.py:924-930` | Trilha e regeneração no atomic do vínculo. Pedido mensal durável no ramo de cobrança. `vinculo.py:931-952`; `celula.py:407-422` | Predicado administrativo e exclusão do universo da marca, ambos na leitura inicial. `sincronizar_feriado_admin.py:54-65` | Comando sob ordem, `app/config/crons.py:1519`. Agendamento efetivo NV. |
| `criar_empresa` | E INSERT. `app/colaboradores/services/estrutura.py:13-15` | Sem atomic explícito local | Não | Criação direta | Nenhuma local identificada. `estrutura.py:13-15` | Cadastro, chamador NV |
| `atualizar_empresa` | E UPDATE por `save()` completo. `estrutura.py:18-22` | Sem atomic explícito local | Não | Gravação direta | Nenhuma local identificada. `estrutura.py:18-22` | Cadastro, chamador NV |
| `normalizar_cnpj_empresa` | E UPDATE por PK. `estrutura.py:25-28` | Herda do chamador | Não | Gravação direta | Filtro por PK. `estrutura.py:28` | Comando de normalização. `app/colaboradores/management/commands/normalizar_identificadores.py:110-112` |
| `criar_posto` | P INSERT; FK E (`app/colaboradores/models.py:221`). `estrutura.py:43-45`. Signal de P identificado, ordem adicional NV. | Sem atomic explícito local | Não | Signal existente. `app/colaboradores/signals.py:49-51` | Nenhuma local identificada | Cadastro, chamador NV |
| `atualizar_posto` | P UPDATE → regeneração de vínculos do posto, E → C quando há cobrança viva → CD. Futuras com trava CD. `estrutura.py:74-78,59-63`; `vinculo.py:989-998`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32`. Possíveis travas adicionais do signal de P NV. | `estrutura.py:66` | **Parcial.** Lê município anterior antes do UPDATE, lê vínculos depois. `estrutura.py:74-78`; `vinculo.py:989-998` | Regeneração durante a transação, com `recalculo=False`. Demais efeitos NV. `vinculo.py:992-998` | Recusa alteração de marca por esta porta, restringe `update_fields`. `estrutura.py:68-77` | Tela do posto. `estrutura.py:68` |
| `definir_municipio_posto` | P UPDATE → E → C condicional → CD, pelo evento do município. `estrutura.py:98-106,59-63`; `vinculo.py:989-998`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32` | `estrutura.py:98` | **Parcial.** Município anterior antes do UPDATE, P depois do UPDATE. `estrutura.py:102-106` | Regeneração dentro do atomic. `estrutura.py:106`; `vinculo.py:992-998` | Teste de município alterado. `estrutura.py:59` | Backfill. `estrutura.py:100` | [nao verificado]
| `gravar_posto_ativo` | P UPDATE. `estrutura.py:82-86`. Signal de P, efeitos adicionais NV. | Sem atomic explícito local | Não. Conferência de colaboradores ativos atribuída ao chamador. `estrutura.py:83` | Grava `ativo`. `estrutura.py:86` | Restrição aos campos gravados. `estrutura.py:86` | Pessoa, chamador NV |
| `marcar_opera_em_feriado` | P UPDATE. `estrutura.py:90-95` | Herda o atomic de `aplicar_marca`. `feriado_do_posto.py:325-337` | Sim, no caminho da marca. `feriado_do_posto.py:326,337` | Gravação da marca dentro do segmento | Depende da guarda do serviço chamador. `estrutura.py:91-94` | Pessoa |
| Comando `backfill_municipio_posto` | P → regeneração, pela porta `definir_municipio_posto`. `app/colaboradores/management/commands/backfill_municipio_posto.py:90-93`; `estrutura.py:98-106` | Por posto, no serviço | **Não para a decisão do município.** Praça, cidade, UF e ausência de FK são lidas antes. `backfill_municipio_posto.py:48-68` | Trilha do backfill depois da chamada escritora. `backfill_municipio_posto.py:93-100` | `--apply`, posto inicialmente sem município. `backfill_municipio_posto.py:58-68,87-89` | Pessoa |
| Serviço `trocar_escala_porta` | Chama executor que fecha vigências e depois faz UPDATE/INSERT de V. INSERT referencia C e P. `app/colaboradores/services/troca_pelo_chat.py:67-75`; `vinculo.py:244-249,271-287,313,317-329`; `app/escala/models.py:1008-1009`. Posteriormente regenera CD. `vinculo.py:358-366`. Travas completas iniciais e dos signals NV. | Executor, `vinculo.py:226`; regenerações com atomic próprio, `celula.py:267`; `cadastro_futuro.py:52` | **Parcial/NV.** O juiz roda antes do executor, que recebe seu veredito. `troca_pelo_chat.py:72-75`; `vinculo.py:209-218` | Regeneração posterior à escrita, efeitos adicionais NV. `vinculo.py:339-366` | Juiz de vínculo e ramo `no_op`. `troca_pelo_chat.py:72-74` | Pessoa pelo chat |
| Comando `corrigir_escala_retroativa` | UPDATE V ou INSERT V com FK C/P → regeneração com E → C condicional → CD → pós-vínculo → futuras CD. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-212,231-245`; `vinculo.py:1005-1009,1018`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32`. Travas dos signals NV. | Comando sem atomic abrangente nos trechos lidos. Serviços de regeneração têm atomic próprio | **Não para os valores passados à escrita.** `corrigir_escala_retroativa.py:63-68,172-192` | Auditoria, regeneração e reconciliação em chamadas sucessivas. `corrigir_escala_retroativa.py:198-219,231-245` | Validação de âncora e vigência, proteção de lavra com exceção motivada. `corrigir_escala_retroativa.py:81-86,185-189,233`; `vinculo.py:1004,1014` | Pessoa, `--apply`. `corrigir_escala_retroativa.py:158-162` |
| Comando `fechar_vinculo_de_desligado` | V UPDATE. Signals de vigência podem alcançar regeneração de CD. `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:56-61`; `vinculo.py:870-873`; `app/escala/signals.py:34-35,71-81`. Ordem completa dos signals NV. | `vinculo.py:870` | **Não.** Situação e data de demissão vêm da seleção inicial. `fechar_vinculo_de_desligado.py:35-57` | Trilha no atomic, sinais de regeneração. `vinculo.py:855-859,873-879` | Validação da vigência. `vinculo.py:863` | Comando de backfill, `fechar_vinculo_de_desligado.py:52-61` |
| Comando `efetivar_desligamentos_agendados` | C → R → UPDATE C → User → fechamento dos V ativos → encerramento dos atendimentos → eventual Pauta. `app/colaboradores/services/desligamento.py:158-184,230-254`; `app/chamados/models.py:3304,3315,3331,3338`; `vinculo.py:883-893`. Linha da escrita final de V em `fechar_vigencia` NV. | `desligamento.py:156` | **Sim para a intenção, data, situação e universo de atendimento.** `desligamento.py:159-184` | Trilha dentro do atomic e push ao DP em `on_commit(robust=True)`. `desligamento.py:260-269` | `donos_relidos_sob_a_trava`, conferência do universo antes/depois das travas, até três tentativas. `desligamento.py:154-188` | Cron 06:06, `app/config/crons.py:481` |

### B. Pós-vínculo, chamados e pauta

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `fechar_adesao_com_batida` | Transição de chamado → eventual ContadorPauta DP → advisory de âncora → Pauta. Travas iniciais internas ao fechamento NV. `app/colaboradores/services/pos_vinculo.py:36-51`; `app/chamados/models.py:695-710`; `app/chamados/services/fecho_runtime.py:164-172,130-141,92`; `app/pautas/services.py:375` | `fecho_runtime.py:164`, `app/chamados/models.py:705` | **Parcial/NV.** Testa existência de batida antes da transição. `pos_vinculo.py:36-48` | Pauta dentro do atomic da transição, nota depois do retorno. `fecho_runtime.py:164-172`; `pos_vinculo.py:48-51` | Resultado verdadeiro do reconciliador para registrar fechamento. `pos_vinculo.py:48-51` | Sistema, pós-vínculo e caminho de batida declarado em `pos_vinculo.py:28-30`. Chamador efetivo da batida NV. |
| `reconciliar_apos_vinculo` | Cartório por dia → FuroDiario (FK C nas criações) → fechamento de adesão. Ordem final do cartório NV. `pos_vinculo.py:68-97`; `celula.py:1892-1904`; `app/escala/models.py:2044` | Sem atomic abrangente local. Furos em `celula.py:1892` | **Parcial.** Solicita `forcar=True`, mas seleciona dias humanos antes da chamada. `pos_vinculo.py:68-80` | Cartório pode adiar lavra por `on_commit` quando encontra ordem inversa E/C. Trilha posterior e tratamento de falhas. `app/ponto/services/cartorio.py:2444-2470`; `pos_vinculo.py:83-102` | Pula decisões humanas e dias já julgados. `pos_vinculo.py:68-76` | Sistema após vínculo |
| Comando `pauta_aparelhos_compartilhados` | Pauta INSERT → ContadorPauta de supervisão, criação se faltar ou UPDATE. `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:107-110`; `app/pautas/services.py:203-211,390-395`. Âncora do posto é passada como ID textual. | Por pauta, `app/pautas/services.py:175` | **Não.** Disputas, aparelho, dono e posto são lidos antes da escrita. `pauta_aparelhos_compartilhados.py:47-72,96-110` | Pauta e trilha dentro do atomic. `app/pautas/services.py:203-211` | Autor existente, validações da porta de pauta. `pauta_aparelhos_compartilhados.py:89-94`; `app/pautas/services.py:180-188` | Comando com `--apply`. Cron efetivo NV. |

### C. Escritas diretas de cadastro

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Comando `normalizar_identificadores` | **C por ID crescente → E por ID crescente**, UPDATE de cada linha. `app/colaboradores/management/commands/normalizar_identificadores.py:32,45,106-112`; `app/colaboradores/services/colaborador.py:169-173`; `estrutura.py:28` | Um atomic para toda a operação. `normalizar_identificadores.py:106` | Não. Planos completos anteriores ao atomic. `normalizar_identificadores.py:31-55` | UPDATE direto e saída no terminal depois do atomic. `normalizar_identificadores.py:108-118` | Validação dos identificadores e `_conferir` dos campos. `normalizar_identificadores.py:35-55,89-97`; `colaborador.py:169` | Comando de manutenção |
| Comando `regerar_senhas_iniciais` | User UPDATE → C UPDATE. `app/core/credenciais.py:53-57`; `colaborador.py:126-136` | Um atomic para todo o lote. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-73` | Não. Seleção dos elegíveis, CPF e usuário antes do atomic. `regerar_senhas_iniciais.py:22-48` | Trilha por usuário dentro do atomic. `credenciais.py:58-63` | `--apply`, elegibilidade inicial, `_conferir`. `regerar_senhas_iniciais.py:22-48,59-70`; `colaborador.py:129` | Comando de manutenção |
| Comando `backfill_plataforma_fossil` | C UPDATE por PK, sem signal. `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73-74`; `colaborador.py:164-173` | Sem atomic explícito abrangente | Não. Último aparelho ativo e plataforma atual são lidos antes. `backfill_plataforma_fossil.py:48-56` | Evento posterior ao UPDATE. `backfill_plataforma_fossil.py:73-79` | `--apply` e conferência dos campos. `backfill_plataforma_fossil.py:62-74`; `colaborador.py:169` | Comando de manutenção |
| Comando `importar_telefones_nexti` | C UPDATE via `salvar_campos`. `app/colaboradores/management/commands/importar_telefones_nexti.py:110-113`; `colaborador.py:140-148` | Sem atomic explícito abrangente | Não. CPF e contatos examinados antes de gravar. `importar_telefones_nexti.py:74-108` | Gravação direta | Match inicial por CPF, opção de sobrescrita e `_conferir`. `importar_telefones_nexti.py:74-108`; `colaborador.py:143` | Pessoa, comando de importação |

### D. Escritores de entidades auxiliares com FK para as entidades do mapa

As travas de FK abaixo têm momento de aquisição efetivo NV. Signals e ações em cascata ainda podem ampliar as sequências.

| Porta | Escrita e FK relevante | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `registrar_aparelho` | DeviceColaborador `get_or_create`/UPDATE; FK C na criação. `app/colaboradores/services/aparelho.py:28-55`; `app/colaboradores/models.py:875` | Atomic interno de ORM NV | Não para o cadastro C. | Signal de onboarding identificado. `app/colaboradores/signals.py:105-106` | Aparelho pessoal com outro dono. `aparelho.py:39-42` | Login/pareamento segundo `aparelho.py:17-24`; entrada concreta NV |
| `desparear_todos` | DeviceColaborador DELETE. `aparelho.py:66-70`. Outras travas NV. | Sem atomic explícito local | Não | Trilha atribuída ao chamador. `aparelho.py:63-64` | Seleção por colaborador. `aparelho.py:67` | Chamador NV |
| `registrar_mudanca` | HistoricoVinculo INSERT com referências C e P. `app/colaboradores/services/historico_vinculo.py:13-17`. Constraints e travas efetivas NV. | Herda chamador | Não | Histórico direto | Retorna quando valores iguais. `historico_vinculo.py:10-11` | Serviço de cadastro |
| `registrar_evento_de_vinculo` | HistoricoVinculo INSERT com C e posto recebido. `historico_vinculo.py:25-27`. Constraints NV. | Herda chamador | Não localmente | Histórico direto | Nenhuma local identificada. `historico_vinculo.py:20-27` | Serviço de cadastro |
| `salvar_conta_bancaria` | Histórico INSERT (FK C) → ContaBancaria UPDATE, ou ContaBancaria INSERT (OneToOne C). `app/colaboradores/services/conta_bancaria.py:13-44`; `app/colaboradores/models.py:675,699` | Sem atomic explícito local | Não | Histórico anterior à atualização. `conta_bancaria.py:13-32` | Nenhuma local identificada | Tela de conta, `conta_bancaria.py:3-4` |
| `criar_beneficio` | Beneficio INSERT, FK C. `app/colaboradores/services/beneficios.py:9-11`; `app/colaboradores/models.py:733` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `cancelar_beneficio_lancado` | Beneficio UPDATE completo. `beneficios.py:14-17`. Eventual FK C, NV. | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `registrar_solicitacao_beneficio` | SolicitacaoBeneficio INSERT, FK C. `beneficios.py:20-22`; `app/colaboradores/models.py:775` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Pedido do colaborador, `beneficios.py:5` |
| `concluir_solicitacao_beneficio` | SolicitacaoBeneficio UPDATE completo. `beneficios.py:25-32`. Eventual FK C, NV. | Sem atomic explícito local | Não | Escrita final da avaliação. `beneficios.py:26` | Nenhuma local identificada | DP |
| `criar_linha_transporte` | LinhaTransporte INSERT, FK C. `beneficios.py:36-38`; `app/colaboradores/models.py:803` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `desativar_linha_transporte` | LinhaTransporte UPDATE de `ativa`. `beneficios.py:41-44` | Sem atomic explícito local | Não | Escrita direta | Filtro por C e PK. `beneficios.py:44` | Cadastro |
| `salvar_configuracao_va` | ConfiguracaoVA `update_or_create`, FK E na criação. `beneficios.py:47-60`; `app/colaboradores/models.py:831` | Atomic interno de ORM NV | Não para Empresa | Escrita direta | Chave empresa/mês/ano. `beneficios.py:50-53` | Configuração do VA |

Também há `criar_praca`, `atualizar_praca`, `criar_setor`, `renomear_setor`, `gravar_setor_ativo` e `excluir_setor`. As escritas diretas são de Praça/Setor e não pude fechar eventuais travas indiretas das entidades do mapa. `app/colaboradores/services/estrutura.py:31-39,110-129`. [nao verificado]

## 2. (a) Pares com ordem invertida

| Par | Sequência de cada porta | Concorrência em produção |
|---|---|---|
| **Propagação da marca × desligamento agendado** | Marca: **P → V → E → C**, quando há cobrança viva. `feriado_do_posto.py:366-372`; `vinculo.py:930,943`; `celula.py:267-280`. Desligamento: **C → R → fechamento de V**. `desligamento.py:158-184,230-232`; `vinculo.py:883-893`. A linha final de UPDATE de fechamento de V ficou NV. | Potencialmente alcançável entre ato humano de marcação e cron das 06:06. `marcar_feriado_do_posto.py:121-124`; `app/con

[truncado em 20000 de 33970 caracteres]

## 20/12 17:08 · sessao acecf2621abc · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | proximo: fechar o contrato de leitura do previsto zero e da folga prevista, com proteção da entrega e sem regenerar o passivo | onde: app/escala/models.py:1242

# O50-CELULA-APOS-DESLIGAMENTO — dossiê da fatia 2/4

**PARECER: há divergência na origem.** O leitor do vínculo devolve o trabalho gravado na célula, mesmo após o desligamento efetivado. O leitor da célula lavrada já reconhece o desligamento e apresenta previsto zero. O esmeril, por sua vez, interpreta diretamente `trabalha=False` como insumo de folga trabalhada. `app/escala/models.py:1233-1243`, `app/escala/services/leitor_celula.py:38-59,514-540`, `app/ponto/services/esmeril_espelho.py:81-91`.

A construção da fatia precisa preservar três respostas distintas.

- Jornada prevista posterior igual a zero, conforme o item 2 do aval.
- Batida própria posterior como fato encaminhado ao DP, conforme os itens 3 e 4.
- Veredito de furo preservado quando a O66 assim exige. `app/docs/BACKLOG.md:1513,1548,1599`; aval fornecido em x_2, itens 2–4.

## 1. Censo dos leitores

Para a tabela, considere um colaborador efetivamente desligado, no dia seguinte à demissão, com vínculo ainda cobrindo a data e uma célula anterior que declara trabalho.

| Leitor | Sem batida hoje | Com batida própria hoje | Destino na fatia |
|---|---|---|---|
| `EscalaColaborador.jornada_prevista_no_dia` | [nao verificado] | [nao verificado] | A busca pelo nome não identificou esse método em `app/escala/models.py`. A autoridade localizada para os minutos é `minutos_previstos_do_dia`. `app/escala/utils.py:2395`. |
| `EscalaColaborador.eh_dia_trabalho` | Retorna o `trabalha` gravado, potencialmente `True`. | Mesma resposta. A função não consulta batidas. | **Origem a corrigir.** `app/escala/models.py:1216-1243`. |
| `EscalaColaborador.eh_dia_trabalho_calculado` | Calcula pela escala quando não existe célula. | Mesmo caminho de cálculo. | Conferir o contrato do fallback e dos geradores. `app/escala/models.py:1243,1399-1516`. |
| `EscalaColaborador.marcos_do_dia` | Marcos do DNA e, na ausência deles, do template. | Mesma resposta. | Preservar o contrato dos marcos, inclusive o uso legítimo na atribuição de turnos. `app/escala/models.py:1245-1280,1298-1307`. |
| `intervalo_do_dia`, `pausas_do_dia` | Pausas declaradas pela célula ou pelo template. | Mesma resposta. | Leitores distintos dos minutos efetivamente previstos. `app/escala/models.py:1282-1338`. |
| `minutos_previstos_do_dia` | Pode resultar em previsto positivo. | Pode resultar no mesmo previsto positivo. | Lê trabalho e marcos na origem. A cura desses insumos deve produzir zero. `app/escala/utils.py:2395-2486`. |
| `intervalo_declarado_do_dia` | Pode devolver intervalo positivo. | Mesma resposta. | Deve acompanhar o zero previsto, pois exige `eh_dia_trabalho is True`. `app/escala/utils.py:2362-2392`. |
| `leitor_celula._fora` | `POS_DEMISSAO_CURA` se inexiste batida apurável posterior em todo o período considerado. | `POS_DEMISSAO_DP`. | Reutilizar a classificação existente, corrigindo a identificação temporal da batida. `app/escala/services/leitor_celula.py:38-68`. |
| `leitor_celula.grade_da_celula` | Fora do vínculo, previsto zero. | Também fora do vínculo, previsto zero. O ramo devolve uma linha vazia de realizado. | Já responde zero. Conferir a exposição do fato posterior e do veredito sem perda do lavrado. `app/escala/services/leitor_celula.py:514-557`. |
| `esmeril_espelho._escala_do_colab` | Sem turno e duas batidas, o dia não entra em A8. | Uma célula com `trabalha=False` pode entrar nas assinaturas A8/A2. | **Origem a corrigir** para excluir o significado excepcional posterior das assinaturas de folga prevista. `app/ponto/services/esmeril_espelho.py:81-91,122-132,178`. |
| `calculador.periodo` e `calculador.alimentacao` | Recebem o previsto do juiz dos minutos. | Recebem esse previsto e os insumos do realizado. | Herdam a cura numérica. Conferir o insumo de trabalho que converte a resposta com `is not False`. `app/ponto/calculador/periodo.py:512-515`, `app/ponto/calculador/alimentacao.py:442,514,604`. |
| `calculador.regras` | Sem minutos trabalhados, inexiste fato para classificar como FT. | Pode classificar FT pelos insumos de folga, escala certa e autorização. | Demonstrar correção pela entrada da regra. `app/ponto/calculador/regras.py:370-454,471-500`. |
| Motor mensal | Pode receber previsto positivo. | Pode interpretar `eh_dia_trabalho(...) is False` como folga. | Sítio protegido. Correção de regra interna pertence à DIA-DA-BATIDA-JUIZ-UNICO. `app/ponto/motor_calculo_v2.py:1425,2732-2753`, `CLAUDE.md:119`. |
| `fechamento.recalcular_fechamento_mes` | Pode incluir o previsto posterior no fechamento elegível. | Pode incluir previsto posterior e classificação monetária derivada. | Deve receber a resposta correta da origem. `app/ponto/services/fechamento.py:563,968,1243,1343`. |
| `espelho.espelho_do_colab` | O resumo consulta os minutos previstos. | Também consulta os minutos previstos, junto ao cálculo do realizado. | Herdará a mudança da leitura viva. `app/ponto/services/espelho.py:1214,1260,1338-1344`. |
| Exportação | A contagem de dias previstos consulta a autoridade dos minutos. | A mesma leitura coexiste com as rubricas do fechamento. | Conferir a guarda de entrega e rescisão. `app/folha/export.py:460,982-989,1065-1070`. |
| `folha.porta_export` | Consulta previsto por dia. | Consulta previsto por dia no contexto das verificações monetárias. | Já lê a autoridade numérica. `app/folha/porta_export.py:388,409,589`. |
| Cartão/PDF | Pode apresentar totais gravados e leituras do espelho. | Idem, incluindo realizado. | Conferir a fonte usada em cada modalidade. `app/relatorios/cartao_pela_celula.py:110,160-183`, `app/docs/LEIS.md:87-88`. |
| Holerite | Valor efetivamente publicado [nao verificado]. | Valor efetivamente publicado [nao verificado]. | A condição publicada integra a proteção da entrega. `app/folha/export.py:709-740`. |
| API | As consultas de escala usam `eh_dia_trabalho` e marcos. | Os mesmos leitores são usados quando o cálculo chega ao dia em questão. | Herdam a cura, mas é necessário conferir rótulos e elegibilidade da rota. `app/api/views.py:266-267,912-918,1550-1552`, `app/api/views_core.py:252-253`. |
| Telas de escala e colaborador | Podem apresentar trabalho previsto. | A declaração de trabalho permanece baseada no vínculo/célula. | Herdam a cura da origem. `app/escala/views.py:56-59`, `app/colaboradores/views.py:296-299,2384-2394`. |

### Outros leitores localizados

| Família | Sítios | Consequência |
|---|---|---|
| Grade e jornada | `app/escala/utils.py:802-810,1757-1759`; `app/escala/servico_jornada.py:77,439,548` | Conferir os caminhos que usam trabalho e marcos separadamente. |
| Alimentação e precedência | `app/escala/alimentacao.py:431`; `app/ponto/precedencia.py:434,623` | Uma mudança em `True/False/None` alcança esses consumidores. |
| Diagnósticos de escala | `app/relatorios/furos.py:86`; `app/escala/regua_defesa.py:143,168,191,357` | Conferir limbo, contagem de folgas e previsto. |
| Chamados e faltas | `app/chamados/detector_anomalias.py:153`; `app/ponto/services/cartorio.py:2111-2112,2302-2305`; `app/ponto/services/faltas_de_hoje.py:40` | A resposta de trabalho é insumo da exigibilidade. |
| Painel operacional | `app/core/services/painel_op.py:34,131` | Lê previsão pelo vínculo. |
| Retornos de folga | `app/colaboradores/views.py:3045-3049`; `app/ferias/management/commands/alertar_retornos.py:34` | Interpretam diretamente as transições entre `False` e `True`. |
| Pareamento e seleção | `app/ponto/turnos.py:2288`; `app/ponto/selecao_periodo.py:138` | Consomem marcos, inclusive para delimitação da jornada. |
| Verificadores e emissores | `app/ponto/management/commands/detectar_ausencias.py:144,188,491`; `app/ponto/management/commands/emitir_furo_retroativo.py:144-147` | A exigibilidade depende da resposta de trabalho. |

A conferência integral dos corpos desses consumidores adicionais está [nao verificado].

## 2. Escritores do previsto gravado

| Escritor | O que alcança |
|---|---|
| `regenerar_celulas_vinculo` | Calcula `trabalha`, cria célula ou modifica trabalho e DNA existentes. `app/ponto/portas/celula.py:140,341-359`. |
| Porta de edição | Cria célula editada e modifica `trabalha` e `dna`. `app/ponto/portas/celula.py:749-753`. |
| Porta de reversão | Restaura DNA e trabalho anteriores. `app/ponto/portas/celula.py:1370`. |
| `gerar_celulas_periodo` | Materializa célula pelo resultado calculado e completa DNA ausente. `app/ponto/portas/celula.py:1415,1465-1480`. |
| `montar_dna` | Materializa a declaração de jornada correspondente à geração. `app/ponto/management/commands/gerar_celulas.py:73-106`. |
| Cartório e portas da ata | Gravado do dia, inclusive `minutos_previstos`. `app/ponto/services/cartorio.py:781`; `app/ponto/portas/celula.py:1698,1725,1850`. |
| `recalcular_fechamento_mes` | Grava o previsto mensal e rubricas derivadas. `app/ponto/services/fechamento.py:1243,1343,1415-1426`. |
| Portas de vínculo | A sobrevivência do vínculo futuro e sua eventual exclusão alcançam a relação entre célula, geradora e DNA. `app/colaboradores/services/vinculo.py:893-903,1190-1204`; `app/docs/BACKLOG.md:1512,2867`. |

A guarda dos escritores pertence à fatia 3/4. A existência de previsto gravado positivo exige preservar seus campos e sua trilha até a autorização específica sobre o passivo. `app/docs/BACKLOG.md:1513`.

## 3. Autoridade única

Há duas perguntas já respondidas por autoridades existentes.

| Pergunta | Autoridade |
|---|---|
| O desligamento foi efetivado? | `esta_desligado`, pelo estado cadastral gravado em `situacao`. `app/colaboradores/services/desligamento.py:27-55`. |
| O dia está depois do desligamento efetivado? | `_fora(colab)(data, ata).apos_demissao`, que combina a data com `esta_desligado` e retorna a classe correspondente. `app/escala/services/leitor_celula.py:30-59`. |

A função `esta_desligado` aceita objeto, mapa, lote e filtro. Um aviso prévio agendado conserva a resposta relativa ao estado vigente até a efetivação. `app/colaboradores/services/desligamento.py:27-55,91-101`.

### Quem já lê essas autoridades

- Leitor da célula, pela classificação `_fora`. `app/escala/services/leitor_celula.py:502,517`.
- Cartório, inclusive para dispensa de falta de batida e veto de cobrança ao desligado. `app/ponto/services/cartorio.py:1639,1750,2090,2155`.
- Turnos, pela seleção unitária e em lote de desligados. `app/ponto/turnos.py:2342-2344,2395-2398`.
- Fechamento, na seleção de colaboradores da competência. `app/ponto/services/fechamento.py:556-563`.
- API, no controle de situação. `app/api/views.py:121,408`, `app/api/views_core.py:175,392`.
- Cadastro e vigência, nas portas de vínculo. `app/colaboradores/services/vinculo.py:59,120-124`.

### Onde existe resposta divergente

- `EscalaColaborador.eh_dia_trabalho` lê a célula e responde trabalho independentemente do desligamento efetivado. Viola o item 2 do aval no caso posterior positivo. `app/escala/models.py:1233-1243`.
- `minutos_previstos_do_dia` herda essa resposta e pode retornar minutos positivos. `app/escala/utils.py:2422-2439`.
- `_escala_do_colab` usa diretamente `x.trabalha is False` para reconhecer a folga que participa de A8/A2. Viola o significado exigido para a célula excepcional quando o novo estado alcança esse leitor. `app/ponto/services/esmeril_espelho.py:81-91`.
- `_fora` usa a existência de batida apurável a partir da meia-noite civil posterior. Essa consulta pode incluir a saída do último turno noturno. `app/escala/services/leitor_celula.py:53-57`.

**Atenção à O66:** `POS_DEMISSAO_DP` atualmente é uma classificação do colaborador reutilizada na janela. Existe inclusive um RED nominal sobre batida apurável em outro dia. Torná-la simplesmente uma classificação de batida própria por dia pode alterar a O66. `app/escala/services/leitor_celula.py:40-59`, `app/chamados/tests/test_o66_classe_c_memoria.py:279,296`.

Deve-se conservar essa semântica da O66 e consultar o dia atribuído pela autoridade de turnos para determinar o fato posterior. `app/ponto/turnos.py:3295-3407`, `app/docs/BACKLOG.md:1548,1929`.

## 4. Escopo mínimo

### Arquivos candidatos

| Arquivo | Função | Responsabilidade |
|---|---|---|
| `app/escala/models.py` | `eh_dia_trabalho` | Resolver o trabalho posterior na fonte lida pelos consumidores. Linha 1216. |
| `app/escala/services/leitor_celula.py` | `_fora`, `grade_da_celula` | Usar a atribuição correta das batidas e preservar a resposta da O66 e os fatos lavrados. Linhas 38 e 487. |
| `app/ponto/services/esmeril_espelho.py` | `_escala_do_colab`, `assinaturas_do_colab` | Excluir a célula excepcional posterior das assinaturas de folga prevista nos dois caminhos do esmeril. Linhas 81, 94, 132 e 178. |
| `app/escala/utils.py` | `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` | Conferir se a resposta da origem basta para garantir zero nos dois leitores. Linhas 2362 e 2395. |
| Testes da O50/O66 | REDs do item 6 | Selar previsto, significado da célula, último turno, passivo e veredito. `app/chamados/tests/test_o66_classe_c_memoria.py:200,258,279,296,306`. |

**O ponto crítico é o contrato de `eh_dia_trabalho`.** Devolver `False` posteriormente pode acionar FT no motor. Devolver `None` também exige prova, pois há consumidores que interpretam `is not False` como trabalho possível. A escolha da representação precisa passar pelos REDs antes de fechar esse escopo. `app/ponto/motor_calculo_v2.py:2732-2753`, `app/ponto/calculador/alimentacao.py:514`.

Uma alteração geral de `marcos_do_dia` tem risco comprovável pelo contrato documentado, que conserva os marcos do template em dias de folga. `app/escala/models.py:1298-1307`.

**Sítio que sai para DIA-DA-BATIDA-JUIZ-UNICO:** se os insumos existentes não permitirem distinguir a folga legítima do fato posterior no cálculo de FT, a mudança necessária no motor ou na atribuição pelo juiz de turno pertence à obra dona. `CLAUDE.md:119`, `app/docs/CORTES.md:854-855`, `app/docs/BACKLOG.md:1929,2553`.

### Dependência da fatia 3

- A fatia 2 pode estabelecer o significado da leitura para células já existentes.
- O nascimento de célula excepcional, a edição subsequente, a regeneração e a preservação física do passivo dependem das portas da fatia 3. `app/ponto/portas/celula.py:341-359,749-753,1370,1465-1480`.

**Pode pousar antes da fatia 3? Condicionalmente.** É necessário demonstrar que os leitores novos preservam entregas e que os escritores atuais não violam o contrato intermediário. A independência técnica dessas condições está [nao verificado]. O princípio impede pouso com regressão ou entrega obrigatória faltando. `CLAUDE.md:162-169`. [nao verificado]

## 5. Dinheiro e competências

### Medida fornecida

Transcrição do x_1, seção 2. A execução independente da sonda está [nao verificado].

| Competência | Estado | Colabs | Dias | Previsto positivo posterior | Redução teórica do previsto se todo o grupo passasse a zero |
|---|---|---:|---:|---:|---:|
| 10/2026 | Entregue | 1 | 1 | 660 min | 11 h, sujeito à proteção da entrega |
| 10/2026 | Não entregue | 4 | 91 | 41.250 min | 687 h 30 min |
| 11/2026 | Não entregue | 4 | 76 | 38.550 min | 642 h 30 min |
| 12/2026 | Não entregue | 4 | 74 | 37.430 min | 623 h 50 min |

Os valores positivos observados coincidem integralmente com os valores classificados como passivo. A identidade dos quatro colaboradores e sua coincidência entre competências estão [nao verificado].

### Rubricas e campos alcançados

| Campo/rubrica | Efeito |
|---|---|
| `FechamentoMensal.minutos_previstos` | É o campo diretamente atingido pela mudança numérica, caso o fechamento seja recalculado. `app/ponto/services/fechamento.py:1343,1426`. |
| `horas_folga_trabalhada` | Pode mudar pela interpretação da folga e pela classificação da escala certa. `app/ponto/calculador/regras.py:370-454`, `app/ponto/services/fechamento.py:1243`. |
| `horas_extras_100_feriado` | Pode mudar na classificação de folga que também é feriado. `app/ponto/calculador/regras.py:375`. |
| `folga_trabalhada_diurna` | Rubrica consumida pela exportação. `app/folha/export.py:460`. |
| Horas comuns, HE, faltas e atraso | Diferença individual e monetária [nao verificado]. O previsto integra os insumos do cálculo por dia. `app/ponto/motor_calculo_v2.py:1425`. |

A sonda mede 7.560 minutos previstos nos dias posteriores com batida e vínculo em outubro aberto, e 2.940 em novembro aberto. A rubrica efetivamente errada, se existente, está [nao verificado].

O efeito monetário pode alcançar uma folga legítima anterior à demissão, dentro da competência, pela contaminação das assinaturas A8/A2. A escala certa utiliza esse julgamento para a rubrica de FT. `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:19-51`, `app/ponto/calculador/regras.py:398-454`.

### Competência entregue e nova leitura

| Saída | O que acontece se mudar apenas a leitura |
|---|---|
| Tela do espelho | O resumo dinâmico pode mudar, pois consulta `minutos_previstos_do_dia`. `app/ponto/services/espelho.py:1338-1344`. |
| Tela pela célula lavrada | Já suprime o previsto posterior pela classe fora do vínculo. `app/escala/services/leitor_celula.py:514-521`. |
| PDF reemitido | A lei exige a mesma fonte do espelho. Uma emissão que consulte dados vivos pode acompanhar a nova leitura. `app/docs/LEIS.md:87-88`. |
| Cartão baseado no mensal | O campo de horas previstas provém do fechamento gravado. `app/relatorios/cartao_pela_celula.py:110`. |
| TXT reemitido | Pode consultar leituras novas de previsto em sua geração. Existe exclusão da rescisão no TXT mensal. Alteração concreta do TXT para o colaborador entregue [nao verificado]. `app/folha/export.py:982-989,1065-1070`. |
| TXT entregue | Deve conservar a versão anterior intacta. `app/docs/LEIS.md:160-161`. |
| Holerite publicado | Fonte e comportamento exato da reemissão [nao verificado]. | [nao verificado]

A proteção precisa alcançar a reinterpretação do acervo na leitura, além dos escritores. A igualdade do banco antes e depois é insuficiente para provar igualdade de uma saída dinâmica. `app/ponto/services/espelho.py:1338-1344`, `app/docs/LEIS.md:87-88`.

### Preservação do passivo

A lei geral L-113 permite recálculo fora da guarda especial. O aval x_2 estabelece a restrição adicional da O50 para competências exportadas e a preservação do passivo. O BACKLOG reserva a regeneração do estoque a etapa com DIFF por empresa e competência e `!` próprio. `app/docs/LEIS.md:160-161`, `app/docs/BACKLOG.md:1513`.

Portanto, para esta fatia:

- A correção da resposta viva deve ser demonstrada sem reescrita de `trabalha`, DNA, ata, veredito e fechamento histórico.
- Os 660 minutos de outubro entregue entram na lista de proteção e conferência ao DP.
- O eventual rejulgamento monetário passa pelo DIFF e pelo `!` específico do Ronald. `app/docs/BACKLOG.md:1513,1548`.

O DIFF contemporâneo de produção está [nao verificado].

## 6. REDs e mutantes

Datas abaixo são casos de prova propostos para o contrato. A execução dos testes está [nao verificado]. A coluna final apresenta a consequência demonstrável ou suspeita pela leitura. [nao verificado]

| Caso | Cadastro e batidas | Resposta da regra | Vermelho hoje? |
|---|---|---|---|
| R1 — Posterior com vínculo, sem batida | Demissão efetivada 30/11, vínculo cobre 01/12, célula antiga `trabalha=True` | Previsto zero e ausência de cobrança | **Sim**, pela resposta positiva possível. `app/escala/models.py:1233-1243`, `app/escala/utils.py:2422-2439`. |
| R2 — Posterior com vínculo e batida | Mesmo cadastro, batidas próprias em 01/12 | Previsto zero, fato DP, preservação do veredito | **Sim**, quanto ao previsto positivo possível. `app/escala/models.py:1242`, `app/docs/BACKLOG.md:1548`. |
| R3 — Posterior sem vínculo e sem célula | Demissão efetivada, nenhum vínculo cobre o dia, nenhuma batida | Previsto zero e nenhum nascimento | Zero já respondido pelo juiz dos minutos. O veto de

[truncado em 20000 de 29715 caracteres]

## 20/12 17:06 · sessao 715ca46efaae · - · - · origem=Ronald (tmux)

Leitura concluída em três comandos, sem escrita.

- **Entrada de obra** — `CLAUDE.md:233-238`. As 296 pessoas declaradas em x_1 superam o limiar. A representação incorreta de estado é estrutural, portanto a validação cadastral não resolve a classe (`app/docs/LEIS.md:124`, `CLAUDE.md:175-179`).
- **Autoridade** — `app/docs/CORTES.md:55,62,465` e `app/docs/LEIS.md:102` (L-073). `dia_encerrado` decide pelo fato encerrado, inclusive no turno que cruza a meia-noite.
- **Padrões** — `app/docs/GLOSSARIO.md:12` Single Writer Principle e `:34` Tagged union / sum type (TIPO-SOMA). Este último exige distinguir desconhecido de vazio.
- **Competência aberta** — `app/docs/LEIS.md:144` (L-121), `app/docs/PLANO-PADROES.md:29-31`. Reconstrução pela porta, DIFF antes e reversão quando aplicável.
- **Exportada** — `app/docs/LEIS.md:127` (L-092). Gravado imutável, diferença encaminhada ao DP. `app/docs/BACKLOG.md:3327` registra precedente da 09 permanecer NULL.
- **Verificação** — `app/docs/LEIS.md:138,146,159` (L-110, L-123 e L-114). Certificado pela regra aplicada a cadastro e batidas. Padrão existente nomeado. `CLAUDE.md:159-173` exige mão única, RED, censo e mutante.
- **Perguntas de lei** — 0 para a correção semântica restrita. O significado da chave e a representação do lastro pertencem à decisão técnica (`CLAUDE.md:195-203`). Alterar a política de exportação exigiria investigação adicional [nao verificado].
- **Dependência** — `app/docs/BACKLOG.md:2326` registra ABONO-LE-O-CATALOGO em construção em 19/12. A linha exata da obra FURO não ficou disponível na saída truncada [nao verificado].

`CLAUDE.md` está na raiz da cópia. `app/docs/CLAUDE.md` não foi encontrado.

## 20/12 17:06 · sessao 2486063561f5 · - · - · origem=Ronald (tmux)

- **Autoridade:** `dia_encerrado` é o juiz único, cuja resposta resulta do turno vivo e da passagem do fim previsto. Sem previsto, não afirma encerramento. O carregador `dias_encerrados` resolve a janela usando o mesmo predicado e uma carga de turnos e vínculos por colaborador. `app/ponto/turnos.py:2001-2046`, `2074-2143`.
- **Defeito confirmado:** `_furos_encerrados` consulta somente os dias presentes em `datas_falta`, exclui isentos e descarta os dias ainda sem encerramento afirmado. O próprio código registra a dívida. `app/ponto/services/fechamento.py:447-502`.
- **Proposta:** usar o mapa de encerramento da janela inteira, compor o resultado diário de furo na origem e entregá-lo ao escritor. Preservar `coletar_furos` como lista filtrada para o backfill existente. `app/ponto/turnos.py:2094-2143`, `app/ponto/services/fechamento.py:684-696`.
- **Escrita normal:** a assinatura é atualmente por colaborador, e a linha recebe `None` ou o resultado de pertinência à lista. Somente linhas já determinadas pela lavratura recebem o campo. A linha de ajuste é separada. A substituição é atômica. `app/ponto/services/dia_pago.py:160-185`, `372-396`.
- **Autocorreção:** prevista pelo desenho de lavratura diária. A execução real da próxima corrida e a distribuição das 328 linhas entre estados temporários e estados dependentes de novos fatos permanecem [nao verificado]. `app/ponto/services/fechamento.py:481-485`, `app/ponto/turnos.py:2049-2058`.
- **Vigia:** `lavratura_sem_furo` sinaliza qualquer linha diária nula, sustentado pela premissa atual de nulidade uniforme por competência. O contrato futuro precisa distinguir falta de apuração da resposta diária legítima `None`. `app/ponto/services/dia_pago.py:656-679`.
- **Exportada:** `apurar_furo_da_exportada` altera somente linhas nulas existentes, atribui `True` ou `False`, grava carimbo e trilha. `retratar_exportada` escreve três campos da grade e pode criar a linha ausente. Ambas são portas históricas distintas. `app/ponto/services/dia_pago.py:491-570`, `682-774`.
- **Dinheiro:** o campo de furo fica fora de rubricas e somatórios. A alteração isolada do contrato diário dispensa uma relavração extraordinária da competência entregue. `app/ponto/services/dia_pago.py:174-185`, `693-703`.

Quatro comandos de leitura utilizados. Segundo call site exato e implementação do cron diário [nao verificado].

## 20/12 17:06 · sessao e1b398434308 · - · - · origem=Ronald (tmux)

**Leitores do campo `DiaPago.furo_apurado`, identificados por busca global no código de produção**

- `app/ponto/services/dia_pago.py:679` — consulta existência de linhas de dia com `NULL`.
- `app/ponto/services/dia_pago.py:739` — consulta estado anterior para backfill.
- `app/ponto/management/commands/apurar_furo_da_exportada.py:61` — levantamento do estado por versão e colaborador.
- `app/folha/porta_export.py:491–495` — consumidor da consulta de `NULL`, exclusivamente em competência não exportada e com lavratura disponível.
- `app/folha/porta_export.py:726–728,813` — publica e carimba a lista de colaboradores, fora de `falhas`.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152` — apresenta o contador estrutural esperado zero.

**Muda a resposta do vigia O140.** Um `None` legítimo produziria atualmente um falso alarme de lavratura sem pergunta. A porta presume `NULL` anterior à O140. `app/folha/porta_export.py:486–495`.

O alarme não impede o TXT, pois está fora de `falhas`, cujo valor é carimbado separadamente. `app/folha/porta_export.py:726–728,795–813`. Nenhum consumidor explícito do `False` para decidir prontidão, tela ou export foi identificado na busca. Consumidores indiretos ou dinâmicos [nao verificado].

As listas homônimas `datas_furo_apurado` têm origem no resumo do motor, conforme `app/ponto/services/espelho.py:384`, sendo consumidas por `app/ponto/services/dia_decidido.py:351` e `app/relatorios/pdf_espelho.py:295`.

**Escritores**

- Lavra normal em `app/ponto/services/dia_pago.py:378`.
- Backfill especial, somente sob autorização O140, em `app/ponto/services/dia_pago.py:761,763` e `app/config/crons.py:931–939`.

A competência exportada está fora do vigia. Seu gravado permanece imutável pela L-092, enquanto o retrato reproduz os três campos de grade. `app/folha/porta_export.py:427–435,457–484,485–490`. Dinheiro efetivamente exportado incorretamente [nao verificado].

O contrato do vigia precisa distinguir ausência de pergunta e impossibilidade legítima de responder na hora da lavra. A proveniência persistida na própria linha é candidata de implementação, sujeita à verificação das leis e dos modelos. `app/ponto/services/dia_pago.py:378,679`.

Executados três comandos de leitura. Nenhum arquivo alterado.

## 20/12 17:06 · sessao dc454a7dc192 · - · - · origem=Ronald (tmux)

### Férias — mapa parcial de escritores

Referências abreviadas usadas na tabela:

- S = `app/ferias/services.py`
- V = `app/ferias/views.py`
- M = `app/ferias/models.py`
- A = `app/ponto/services/ausencia.py`

**Sequência E (espelho)**. O `save` do agendamento grava primeiro o AgendamentoFerias, depois chama a sincronização quando altera status, datas ou período. O espelho lê o Colaborador do período e compara datas antes de adquirir os donos. Se o espelho já coincide, retorna sem adquirir as travas dos donos. Caso contrário, chama `travar_entrega(empresa_id)` quando nenhuma trava de colaborador ou entrega correspondente existe, depois `PerguntaDisputa.trava_na_ordem(colaborador_id)` se necessário. Seguem DELETE de Ausencia, criação via `criar_ausencia`, chamada de invalidação de FechamentoMensal e eventual Pauta pelo serviço `escrever`. As implementações finais dessas travas e de ContadorPauta não foram lidas. M:444-449, A:1609-1662, A:115-125, A:257-273, A:1670-1693.

**Trava P** = `PeriodoAquisitivo.select_for_update`, S:499. **Trava G** = `AgendamentoFerias.select_for_update`, S:646; seguida da trava P quando o status admite a operação, S:649-650.

| Porta | Travas/escritas em ordem | Atomic | Relê cadastro? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `agendar_ferias_porta` | P → `executar_agendamento` → INSERT Agendamento → E → UPDATE PA; eventual novo P e UPDATE abono, S:300-316,588-594 | S:297,574 | Parcial: saldo, abono e agendamento sob P; donos no E | E, emissão Pauta condicional na transação A:1670-1693; outros [nao verificado] | Juízes de S:301,347-354,585-587 | Pessoa, S:277-281 |
| `executar_agendamento` | P → INSERT agendamento → E → UPDATE PA, S:575,588-594 | S:574 | Parcial, S:576-587 e E | E | Duplicata, saldo, fracionamento, colisão S:576-587 | Pessoa, V:279-283,315,690 |
| `agendar_ferias` | Executa porta acima, V:289,315 | S:574 | Parcial | E; restantes [nao verificado] | S:576-587 | Pessoa V:289 |
| `agendar_lote` | Cada execução agendamento acima, V:639,675,690; abrangência da transação do lote [nao verificado] | S:574 | Parcial | E | S:576-587 | Pessoa V:639 |
| `registrar_gozo_historico` | P → INSERT agendamento → E → UPDATE PA, S:527-558 | S:526 | Parcial, saldo e dias vendáveis sob P, S:545-552 | E | Coerência de datas, teto venda e saldo, S:524-552 | Pessoa, S:512-519 |
| `garantir_periodo_aquisitivo` | Advisory por identificador do colaborador → PAs existentes por pk → INSERT PA ou novo P e UPDATE PA, S:424-434,482-487. FK Colaborador M:119-121; modo/momento [nao verificado] | S:423,483 | Parcial, status relido se PA existente; `defaults` recebidos S:425-426 | [nao verificado] | Serialização ciclos S:471-487 e guarda sobreposição M:193-206 | Serviço público S:416 |
| `criar_periodo_aquisitivo` | Atomic V:169 (anexo x_2); demais chamadas [nao verificado] | V:169 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa V:133 |
| `sincronizar_status_periodo` | P → UPDATE PA, S:383-399 | S:382 | Parcial, PA relido e faltas consultadas sob P, M:144-150 | Nenhum efeito externo explícito no corpo S:382-402 | Juiz status S:385-399 | Cron e tela M:152-158 |
| `saldo_ferias` / `secao_ferias_colab` | Chamadas à sincronização descritas em M:152-158; escopo exato das chamadas nas views [nao verificado] | S:382 | Parcial PA | [nao verificado] | S:383-399 | Pessoa V:108,852 |
| `aplicar_art130` | UPDATE PA opcional, S:405-412 | Sem atomic explícito S:405-413 | Não, lê `pa.faltas_periodo` e `pa.dias_direito` recebidos S:408-412; chamado com PA travado e `salvar=False` em S:390 | Nenhum explícito S:405-413 | Comparação S:409 | Serviço público S:405; chamadas diretas externas [nao verificado] |
| `cancelar_agendamento_dp` | G → P → UPDATE PA → UPDATE agendamento → E, S:669-674 | S:668 | Parcial | E | Recusa cancelado/concluído S:669, M:305-308 | Pessoa V:349, S:661 |
| `executar_cancelamento_admin` | G → P → UPDATE PA → rejeitar ausências → UPDATE Agendamento → E, S:696-706. Travas internas de rejeitar ausências [nao verificado] | S:691 | Parcial | E; rejeição A:1732, UPDATE A:1763 localizado, restante [nao verificado] | S:695-696 | Pessoa S:679 |
| `cancelar_agendamento_admin` | Serviço cancelar admin V:398 | S:691 | Parcial | E | S:695-696 | Pessoa V:372 |
| `corrigir_concluida_admin` | Serviço cancelar admin permissivo V:452 | S:691 | Parcial | E | S:695-696, permite concluído | Pessoa V:421 |
| `cancelar_admin_massa` | Serviço cancelar admin por item V:618 | S:691 | Parcial | E | S:695-696 | Pessoa V:575 |
| `corrigir_datas_agendamento` | G → P → apagar Ausencia → UPDATE Agendamento → E → UPDATE PA, S:724,742,746,748. Travas internas de apagar Ausencia [nao verificado] | S:723 | Parcial | E, apagamento A:1711,1725 localizado | Status e saldo S:724-731 | Pessoa S:753-755 |
| `editar_datas_admin` | G → P V:537, depois corrigir datas V:542 | V:535, S:723 | Parcial | E | S:724-731 | Pessoa V:471 |
| `remarcar_agendamento` | G → P → apagar Ausencia → UPDATE Agendamento → E → UPDATE PA, S:724-748,762 | S:723 | Parcial | E | Status, não iniciado e saldo S:724-731 | Pessoa S:758 |
| `editar_agendamento` | Remarcar V:744 | S:723 | Parcial | E | S:724-731 | Pessoa V:708 |
| `aprovar_solicitacao` | UPDATE Solicitacao → P por menor limite de concessão → INSERT Agendamento → E → UPDATE PA, S:773-806 | S:772,791 | Parcial, período/saldo relidos, solicitação recebida; view trava solicitação V:802 (anexo x_2) | E | Saldo S:785-788, `full_clean` S:802 | Pessoa, S:765 |
| `rejeitar_solicitacao` | UPDATE Solicitacao S:818 | Sem atomic próprio S:812-819 | Não, instância recebida S:812-818 | [nao verificado] | [nao verificado] | Pessoa S:812 |
| `avaliar_solicitacao` | Trava Solicitacao V:802; ramo aprovar/rejeitar [nao verificado] | V:801 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa V:795 |
| `editar_periodo_aquisitivo` | Advisory por colaborador → PAs pk ascendente → P alvo → UPDATE PA, S:859-872,482-487 | S:854 | Parcial, PA sob P e admissão lida via relação sem trava Colaborador comprovada, S:866-867 | Nenhum explícito S:854-878 | Direito cobre consumidos, guarda sobreposição S:861-874 | Serviço público S:846 |
| `editar_periodo` | View V:884; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `excluir_periodo_aquisitivo` | P → contagem de agendamentos ativos → delete de cada agendamento (apagar Ausencia antes) → DELETE PA, S:888-894, M:451-454 | S:887 | Parcial | Invalidação derivada [nao verificado] | PA sem agendamentos ativos S:889-891 | Serviço público S:881 |
| `excluir_periodo` | View V:915; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `pedir_confirmacao` | G → P → UPDATE Agendamento sem campos de espelho, S:904-907, M:442-449 | S:903 | Sim para estado do agendamento, S:904 | Nenhum explícito no serviço S:903-909 | Recusa cancelado S:904 | Pessoa DP S:897-899 |
| `agendamento_enviar` | View V:938; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `registrar_resposta_do_colab` | G → P → UPDATE Agendamento sem campos de espelho, S:922-929, M:442-449 | S:921 | Sim para estado do agendamento | Nenhum explícito S:921-931 | Recusa cancelado e ação inválida S:919-922 | Pessoa S:912-914 |
| `agendamento_colab_responder` | View V:983; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `vender_dias_do_periodo` / `vender_dias` | P → UPDATE PA, S:939-952; view V:1036 | S:938 | Sim para saldo do PA | Nenhum explícito S:938-954 | Teto e saldo S:940-949 | Pessoa V:1024 |
| `alinhar_status_por_data` | G → UPDATE Agendamento → E, S:969-973 | S:968 | Parcial, datas e status sob G, S:969-971; cadastro de donos no E | E | Cancelado terminal S:971 | Cron S:957-964 |
| `realinhar_concedidos` | P → UPDATE PA → auditoria, S:192-206 | S:191 | Sim para PA e soma | Trilha dentro atomic S:202-206,460-468 | Soma maior que concedidos S:194 | Serviço público |
| `reverter_realinhamento` | P → UPDATE PA → auditoria, S:229-238 | S:228 | Sim PA, identidade e último ato | Trilha dentro atomic S:237-238 | S:230-232 | Serviço público |
| Comando `realinhar_concedidos_ferias --apply/--reverter` | Apply P por período; reversão PAs ordenados pk e P reentrante por item, `app/ferias/management/commands/realinhar_concedidos_ferias.py:123-133,175-176` | Mesmo arquivo:123,175 | Sim na porta, embora snapshot de candidatos seja anterior | Arquivo .aplicado.jsonl escrito e fsync antes do commit, mesmo arquivo:175-182 | Guardas S:194,230-232 | Pessoa `--por`, mesmo arquivo:96-106 |
| Comando `listar_ferias_dp --simular` | Cancelamento admin permissivo, depois consulta outros PAs; rollback, `app/ferias/management/commands/listar_ferias_dp.py:98-111` | :98 | Parcial | [nao verificado] | Só banco sombra :52-53; rollback :109-111 | Pessoa; não alcançável em prod pelo critério :52-53 |
| Cron `alertar_ferias_vencendo` | P → UPDATE PA por período, `app/ferias/management/commands/alertar_ferias_vencendo.py:26-32`, M:158, S:383-399 | S:382 | Parcial: PA relido, mas `antes` e relação Colaborador carregados antes, comando:22-32 | Push DP e Colaborador após portas, comando:48-85 | Juiz S:385-399 | Cron, comando:2 |
| Comando `sincronizar_status_ferias` | Porta de alinhar status descrita em S:957-969; demais chamadas [nao verificado] | S:968 | Parcial | E quando muda status | S:971 | Cron S:957-959 |
| Comando `pautas_de_ferias` | Consulta Pauta viva → `escrever`, `app/ferias/management/commands/pautas_de_ferias.py:145-170`; trava interna [nao verificado] | [nao verificado] | Não comprovado sob trava | Pauta criada com `--aplicar`, mesmo arquivo:161-170 | Checagem duplicidade :151-157 | Cron/pessoa [nao verificado] |
| Django admin `AfastamentoAdmin` | CRUD herdado; FK Colaborador, `app/ferias/admin.py:4-15`, M:510-512, modo/momento [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Guarda específica [nao verificado] | Pessoa, admin registrado :4 |

### Inversões e cadastro anterior

- Possível ciclo com portas que travam Colaborador primeiro e depois PA, pois férias trava PA antes dos donos na materialização (S:575, M:447-449, A:1626,115-125). A porta inversa precisa ser demonstrada pelos trechos de colaboradores. Simultaneidade em produção [nao verificado].
- Dentro de férias, exclusão toma P antes de DELETE de Agendamento (S:888-894, M:451-454), enquanto demais escritoras existentes tomam G antes de P (S:646,649-650). Contudo, exclusão só avança sem agendamentos ativos e os demais escritores recusam cancelados (S:889-891,646-654, M:305-308). Ciclo de espera alcançável [nao verificado].
- `garantir_periodo_aquisitivo` incorpora os `defaults` recebidos sem releitura do cadastro Colaborador demonstrada, portanto datas/direito derivados antes da trava podem ser persistidos se o chamador os calculou de uma admissão antiga (S:425-426; origem dos defaults [nao verificado]).
- `espelhar_ferias` resolve `colab` e seu `empresa_id` antes de adquirir donos (A:1609,1626). Mudança concorrente da empresa pode fazer a porta travar a entrega antiga. Efeito definitivo sobre folha e gravação [nao verificado].
- `aplicar_art130(salvar=True)` calcula e grava sem trava própria do PA (S:405-413). Sob chamada direta, pode usar direito anterior. Chamadores diretos de produção [nao verificado].
- `editar_periodo_aquisitivo` usa admissão via PA relido, mas sem prova de trava da linha Colaborador (S:859-867). A gravação de datas pode não representar admissão alterada simultaneamente.
- `alertar_ferias_vencendo` usa status `antes` e Colaborador da consulta anterior (comando:22-36); efeitos sobre envio de alertas duplicados ou para cadastro antigo [nao verificado].

### Guardas

Nenhum uso explícito de `exigir_colaboradores_travados` nas funções S lidas, S:180-975. As guardas de férias comprovadas protegem estado/saldo/período; garantias de ordem global não foram demonstradas. Em A:115-125 a própria porta adquire donos condicionalmente, dispensando a aquisição quando já travados. 

A guarda exigiria já existir a trava de Colaborador antes da chamada. Nas portas que fazem E essa condição não vale universalmente, pois dono pode ser adquirido somente depois de G/P, e pode nem ser adquirido quando o espelho coincide (A:1623-1626). Assim, impor a guarda na entrada de agendar/cancelar/remarcar/cron de status mudaria a aceitação atual. Nas portas exclusivamente PA (realinhamento, abono, edição, sincronização) não existe prova de aquisição de trava Colaborador (S:191-206,854-872,938-952,382-399). Onde caberia sem alteração no comportamento depende dos chamadores que já tomem a trava de Colaborador [nao verificado].

### Cobertura e lacunas

- Lidos `app/ferias/services.py` (até 975), `models.py` (janelas 108-158,185-207,291-327,415-525), `admin.py` (1-18), `app/ponto/services/ausencia.py` (115-150,232-275,1590-1693).
- Lidos `app/ferias/management/commands/realinhar_concedidos_ferias.py:93-187`, `listar_ferias_dp.py:39-116`, `alertar_ferias_vencendo.py:1-88`, `alertar_retornos.py:1-46`. Este último apenas lê e chama push DP (:20-45), persistência interna de push [nao verificado].
- `app/ferias/views.py`, `management/commands/pautas_de_ferias.py`, `management/commands/sincronizar_status_ferias.py` sofreram truncamento de saída do terceiro comando; referências das views são do índice `rg`, do anexo ou de chamadas comprovadas em S/M.
- Restaram `urls.py`, `situacao.py`, `apps.py`, `management/commands/listar_ferias_com_batida.py`, `tripwire_status_ferias.py`, implementações de `criar_ausencia`, `apagar_ausencias_de_ferias`, `rejeitar_ausencias_de_ferias`, `travar_entrega`, `PerguntaDisputa.trava_na_ordem`, `invalidar_fechamento`, `pautas.services.escrever`, `_sync_ausencia`, triggers/migrations de FKs, demais arquivos e testes [nao verificado]. Não houve quarto comando.

## 20/12 17:05 · sessao f7fbc3323d0b · - · - · origem=Ronald (tmux)

### Evidência confirmada

| Porta | Entidades e sequência | Atomic | Releitura | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | Colaborador, chamada a `gravar` (app/colaboradores/views.py:164-184). Trava interna [nao verificado] | [nao verificado] | Não na view (app/colaboradores/views.py:164-184) | Auditoria após gravação (app/colaboradores/views.py:191-210). Outbox [nao verificado] | Motivo obrigatório (app/colaboradores/views.py:171-180). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:152-161) |
| `vincular_folga` | EscalaColaborador, chamada a `trocar_calendario_de_folga`, histórico, materialização de folgas (app/colaboradores/views.py:232-253). Travas internas [nao verificado] | [nao verificado] | Não na view (app/colaboradores/views.py:232-246) | Histórico e foto chamados após serviço (app/colaboradores/views.py:247-253) | Autorização `editar_escalas` (app/colaboradores/views.py:228-231). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:228-231) |
| `vincular_posto` | Colaborador via `salvar_inteiro`, seguido de HistoricoVinculo (app/colaboradores/views.py:377-379). FK e travas internas [nao verificado] | app/colaboradores/views.py:376 | Não na view. C e Posto lidos antes do atomic (app/colaboradores/views.py:350-376) | Histórico dentro do atomic (app/colaboradores/views.py:378-379). Outros efeitos [nao verificado] | Autorização `editar_postos` (app/colaboradores/views.py:344-347). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:344-347) |
| Admin `DeviceColaborador` | Campos incluem colaborador e posto (app/colaboradores/admin.py:75-97). Travas FK, momento e modo [nao verificado] | [nao verificado] | [nao verificado] | Signal candidato (app/colaboradores/signals.py:105-106), efeito [nao verificado] | [nao verificado] | Pessoa (app/colaboradores/admin.py:74-97) |

ColaboradorAdmin e PostoAdmin são declarados `SoLeitura` (app/colaboradores/admin.py:33,48,65-71).

### Guarda existente

- `exigir_colaboradores_travados` confere os identificadores presentes no registro da transação e recusa os ausentes (app/chamados/services/trava_do_colaborador.py:92-100).
- O registro deriva da fila `run_on_commit` da conexão, fica vazio fora de atomic e sua alimentação está reservada a `trava_na_ordem` após a aquisição (app/chamados/services/trava_do_colaborador.py:55-62,74-84).
- `donos_relidos_sob_a_trava` exige o registro e relê o cadastro do proprietário com Empresa, conforme contrato documentado (app/chamados/services/trava_do_colaborador.py:103-118).
- Aplicação sem mudança de comportamento exige que todos os proprietários já estejam registrados na mesma transação (app/chamados/services/trava_do_colaborador.py:92-100). Nos caminhos acima essa condição é [nao verificado].

### Decisões antecipadas

- `passe_livre` compara o estado de isenção antes da gravação, podendo registrar um valor anterior desatualizado (app/colaboradores/views.py:164-194).
- `vincular_folga` escolhe vínculo ativo e calendário padrão antes da chamada ao escritor. Pode operar sobre vínculo ou calendário que mudou nesse intervalo (app/colaboradores/views.py:232-246).
- `vincular_posto` captura o posto anterior antes do atomic. O valor anterior registrado no histórico pode estar desatualizado (app/colaboradores/views.py:350-379).

Ordens invertidas e concorrência efetiva em produção [nao verificado].

### Cobertura pendente

Identificadas por `rg`, com corpos ainda [nao verificado] em app/colaboradores/views.py:

- `vincular_escala`:428, `admitir_colaborador`:1211, `editar_colaborador`:1353, `transferir_posto`:1491, `reativar_colaborador`:1546, `desligar_colaborador`:1567.
- `alterar_perfil`:1604, `resetar_senha`:1621, `resetar_onboarding`:1638, `disparar_onboarding`:1661, `disparar_onboarding_massa`:1681, `definir_senha_manual`:1703, `toggle_acesso`:1730.
- `conta_bancaria`:1748, `lancar_beneficio`:1914, `lancar_beneficio_lote`:1965, `cancelar_beneficio`:2022, `solicitar_beneficio`:2120, `avaliar_solicitacao_beneficio`:2206.
- `linhas_transporte`:2269, `remover_linha_transporte`:2301, `configuracao_va`:2310, `agenda_bloco_criar`:2422, `agenda_bloco_deletar`:2476, `agenda_enviar_aceite`:2501, `agenda_edit_dia_view`:2566, `colab_regularizar`:3119.

Signals identificados com corpo [nao verificado]: app/colaboradores/signals.py:49-51,86-87,105-106.

Serviços localizados e pendentes de leitura: app/colaboradores/services/colaborador.py, app/colaboradores/services/vinculo.py, app/colaboradores/services/desligamento.py.

Dois comandos consumidos. A saída do segundo foi truncada, limitando a leitura verificável dos corpos.

## 20/12 17:05 · sessao 4e38b6c4474b · - · - · origem=Ronald (tmux)

Cadastro Empresa/Posto e feriado do posto entregues à consolidação, com dois comandos de leitura.

Achados principais:

- Concorrência na desativação de Posto, pois a contagem de colaboradores ativos precede a escrita (`app/colaboradores/views.py:947-960`).
- Município anterior lido antes da aquisição da trava de escrita, com possibilidade de omitir regeneração em atualizações concorrentes (`app/colaboradores/services/estrutura.py:74-78,102-106`).
- Marca de feriado serializa Posto com `FOR NO KEY UPDATE`, seguida de escrita de vínculo ou transição de chamado em segmentos atômicos distintos (`app/colaboradores/services/feriado_do_posto.py:325-374`).
- Travas internas das regenerações, transições e notas, configuração dos comandos em produção e efeitos observados em produção [nao verificado].

A lista de portas, referências, guardas e lacunas foi encaminhada ao agente principal. Nenhum arquivo foi alterado.

## 20/12 17:02 · sessao 7cfc2ce12439 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de trava pendentes e conferir a inversão envolvendo ContadorPauta | onde: app/pautas/services.py:367-376

## 1. Ordem de travas comprovada

O helper `PerguntaDisputa.trava_na_ordem` adquire as seguintes travas, conforme os argumentos recebidos.

| Ordem | Entidade | Trava | Referência |
|---|---|---|---|
| 0 | MetricaSnapshot, quando solicitado | `select_for_update` | `app/chamados/models.py:3299` |
| 1 | Colaborador | `select_for_update(no_key=True)`, por PK crescente | `app/chamados/models.py:3304` |
| 2 | DisputaSupervisao | `select_for_update`, por PK crescente | `app/chamados/models.py:3313-3316` |
| 3 | ChamadoColaborador | `select_for_update`, por PK crescente | `app/chamados/models.py:3329-3332` |
| 4 | PerguntaDisputa | `select_for_update(of=('self',))`, por PK crescente | `app/chamados/models.py:3336-3339` |

O registro da trava de Colaborador ocorre em `app/chamados/models.py:3305-3306`. A guarda `exigir_colaboradores_travados` consulta esse registro e recusa a escrita se faltar algum dono em `app/chamados/services/trava_do_colaborador.py:92-100`. A função `donos_relidos_sob_a_trava` também confere a existência do dono e entrega Colaborador com Empresa relida em `app/chamados/services/trava_do_colaborador.py:103-123,135-143`.

A consulta de Empresa nesse helper é uma leitura por `select_related`, sem trava explícita sobre Empresa (`app/chamados/services/trava_do_colaborador.py:138`).

## 2. Mapa das portas

Para facilitar a leitura das referências, os nomes dos comandos abaixo são relativos a `app/chamados/management/commands/` ou `app/pautas/management/commands/`, conforme a tabela.

Abreviações das entidades: **C** = Colaborador, **D** = DisputaSupervisao, **Ch** = ChamadoColaborador, **P** = PerguntaDisputa, **CP** = ContadorPauta, **FM** = FechamentoMensal.

As sequências C → D → Ch → P remetem às linhas exatas do helper na seção 1. Nas gravações de FK identificadas, o momento da aquisição da trava sobre o pai permanece [nao verificado].

### Chamados

| Porta | Entidades travadas na ordem observada | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `arquivar_competencia_encerrada` | Chama `trava_a_ordem_para_escrever` → UPDATE Ch → INSERT Followup com FK Ch. Ordem interna do helper [nao verificado]. `app/chamados/services/arquivo.py:170-173`, `app/chamados/services/nota.py:88-103` | `arquivar_competencia_encerrada.py:286-299` | **Não.** Empresa, corte e motivo anteriores à trava, `:279-285` | Evento e nota dentro do atomic, `:286-299`. Destino externo [nao verificado] | Autor e idempotência, `arquivo.py:156-169` | Pessoa, `app/config/crons.py:1472-1475` |
| `arquivar_prescritos` | Mesmo serviço de arquivo, repetido para vários Ch no mesmo atomic. Ordenação global do lote [nao verificado]. `arquivar_prescritos.py:91-101`, `arquivo.py:170-173` | Atomic do lote, `:91` | **Não.** Relê filtro de silêncio, `:92-93`, após seleção de status, verbos e resgate, `:49-62` | Evento dentro do atomic, `arquivo.py:173` | Filtro de silêncio e guarda do serviço, `:92-94`, `arquivo.py:156-169` | Cron desligado, `app/config/crons.py:1566` |
| `backfill_decisoes_pergunta` | Todos C → D → P, `:247,261-264`. INSERT DecisaoPergunta com FK P, `app/chamados/models.py:5335`. Retratação subsequente C → D → P, `app/chamados/services/fio.py:1845-1850` | `:240`. Segundo atomic `:618` consta do anexo x_2, corpo [nao verificado] | **Sim**, ramo principal. Empresa, horizonte, competência e mérito, `:268-320,329-350` | Acorda células, `models.py:5354`. Auditoria `:367-377`. Execução efetiva externa [nao verificado] | `exigir_colaboradores_travados`, `models.py:5329`, veto `:286` | Pessoa, execução em produção [nao verificado] |
| `backfill_fio_morto_e4b` | Chamada de `travar_entrega` por Empresa, `:473-474`, trava efetiva [nao verificado]. Todos C, `:327` → D → Ch, `:338-339` → P por ato, `:229`. INSERT Decisão, `models.py:5335`. Fábrica e materialização, `:232-235`. Ordem completa posterior [nao verificado] | `:467`, savepoint `:538` | **Parcial.** Refresh de C, `:476-477`, empresa, competência e replanejamento, `:496-536` | Push silenciado, arquivo de reversão dentro do atomic, `:467-486`. Manipulação de callbacks, `:547-576,594-609` | Universo adquirido, `:343-350`, conferência de SQL/efeitos, `:547-565`, guarda pré-commit, `:586-589`, `exigir_colaboradores_travados` no registro da decisão, `models.py:5329` | Pessoa, execução em produção [nao verificado] | [nao verificado]
| `carimbar_por_batida_coincidente` | Contexto: helper do Ch → UPDATE Ch. Vínculo: helper do Ch → UPDATE Ch incluindo FK CelulaDia. `app/chamados/services/contexto.py:97-104`, `app/chamados/services/vinculos.py:95-101` | `carimbar_por_batida_coincidente.py:96-99` | **Não.** Batida e CelulaDia lidas antes, `:59-86` | Log após atomic, `:100-107` | Checagem de célula nula, `vinculos.py:95-101` | Pessoa, `app/config/crons.py:1419-1424` |
| `consumir_eventos_celula` | Advisory por schema declarado em `:1-6`, wrapper exclusivo `:18-23` → consumidor `:31`. Implementação da trava e demais entidades [nao verificado] | [nao verificado] | [nao verificado] | Consumo de eventos do outbox, `:1-6`, stdout `:32-37` | Exclusividade, `:19-22` | Cron a cada minuto, `:1` |
| `consumir_eventos_celula --semear` | Mesmo wrapper exclusivo, `:18-23` → `semear_eventos_celula`, `:29`. Demais travas [nao verificado] | [nao verificado] | [nao verificado] | stdout, `:29` | Exclusividade, `:19-22` | Pessoa, semeadura única, `:14-15` |
| `encerrar_perguntas_com_fato` | Primeiro laço: UPDATE P, `models.py:4109-4118`. Segundo laço: `Disputa.fechar`, `encerrar_perguntas_com_fato.py:89`. Aquisições internas [nao verificado] | `:68-77,88-91` | **Não**, primeiro laço. Seleção de fato/via, `:31-44`, teste em instância, `models.py:4109-4118` | Evento dentro do atomic, `:68-77` | Predicados de via e fato, `models.py:4109-4118` | Pessoa, `app/config/crons.py:1450-1455` |
| `estoque_l130_instante_sem_texto` | Todos C → D → Ch → P, `:78-82`. Serviço de devolução chamado em `:105`, ordem subsequente [nao verificado] | `:73` | **Sim**, universo e elegibilidade relidos, `:91-102` | Arquivo de reversão antes do atomic, `:61-68` | Comparação de donos/FKs, `:91-96`, elegibilidade, `:97-102`, conferência do lote, `:111-113` | Pessoa, `app/config/crons.py:877-881` |
| `materializar_passivo_validado` | Serviço de reparo, `:113-114`. Sítios de trava localizados em `app/chamados/services/passivo_validado.py:433,521`. Cadeia efetiva [nao verificado] | Ensaio com rollback, `:102-110`. Atomic do apply [nao verificado] | [nao verificado] | Relatório após o serviço, `:117-130` | Ensaio restrito à sombra, `:72-78`. Guardas do apply [nao verificado] | Pessoa, `app/config/crons.py:950-955` |
| `medir_passivo_slot_celula` | SQL `READ ONLY`, `:182-184`. Porta de leitura | `:182`, durable | Inaplicável | TSV, `:225-234` | Transação read-only, `:184` | Invocação [nao verificado] |
| `medir_ramo_slot_celula` | SQL `READ ONLY`, `:264-266`. Porta de leitura | `:264`, durable | Inaplicável | TSV, `:282-285` | Transação read-only, `:266` | Invocação [nao verificado] |
| `migrar_data_evento_dia_do_turno`, ida | Todos C → D → Ch → P, `:397-400`, reentrada `:411-412` → UPDATE P com FK CelulaDia, `fio.py:1367-1378,1105` | `:237,403`, `fio.py:1339` | **Parcial.** Relê pergunta e data, `:413-415`. Empresa vem da fotografia inicial, `:149-150,326-328`. Revalidação do dia da origem condicionada à existência de batida, `:430-435` | Arquivo de reversão dentro da transação, `:278-279`. Outbox da célula antiga, `fio.py:1326,1380` | Veto do grupo, `:416`, dedup, episódio, conversa e resolvedora, `fio.py:1346-1376` | Pessoa, execução em produção [nao verificado] |
| `migrar_data_evento_dia_do_turno`, reversão | Todos C → D → Ch → P, `:517-520`, reentrada `:529-531` → rechaveamento de P, `:559-560` | `:512` | **Sim**, objeto, data e dono relidos, `:525-543`, veto `:549-555` | Outbox e auditoria, `fio.py:1380-1383` | Conferência de escrita original, `:534-539`, FK esperada `:564`, rollback por falha `:568-569` | Pessoa, execução em produção [nao verificado] |
| `nomear_marco_por_lampada` | Helper do Ch → UPDATE Ch/contexto, `contexto.py:97-104` | `nomear_marco_por_lampada.py:107-118` | **Não.** CelulaDia e marcos lidos antes, `:47-87` | Evento dentro do atomic, `:107-118` | Predicado sobre marcos, `:47-87` | Pessoa, `app/config/crons.py:1466-1471` |
| `reatar_beco_folga_ao_limbo` | C → Ch pai, `:110-112` → serviço de limbo, `limbo_folgas.py:231-238` → reentrada C, `fio.py:1177-1186`. Existe ramo subsequente D → Ch → P em `fio.py:1215-1222`, alcance pelo apply [nao verificado] | `:107`, `fio.py:1177` | **Parcial.** Seleção inicial de beco, `:54-68`, releitura de fila, `:113`, refresh na porta interna, `fio.py:1186` | Arquivo de reversão antes do atomic, `:94-99` | Releitura da fila e resolvedora, `:113`, `fio.py:1223-1225` | Pessoa. Apply em produção bloqueado até corte, `app/config/crons.py:922-925` |
| `relavrar_via_i6` | UPDATE P por item, `app/chamados/services/relavra_via.py:127-128`. Travas internas do save [nao verificado] | Atomic do lote, `relavrar_via_i6.py:101-102` | **Não.** Via e destino anteriores ao atomic, `:49-69`, instâncias reaproveitadas em `relavra_via.py:117-138` | Evento dentro do atomic, `relavra_via.py:132-138` | Guarda de trava [nao verificado] | Pessoa, `app/config/crons.py:1498-1502` |
| `validar_classe_a` | C, `:124` → `travar_o_ato_do_plantio`, `validacao.py:756-760` → carimbo P, `:809` → materialização, `:810-819`. Ordem completa [nao verificado] | `validar_classe_a.py:118`, `validacao.py:756` | **Parcial.** Relê pergunta e decisões e reclassifica, `:125-132`. Releitura integral de cadastro [nao verificado] | Materialização/recalcular, `validacao.py:810-819`. Externalização [nao verificado] | Desligamento, resposta, ato, implausibilidade e entrega, `validacao.py:761-804` | Pessoa, `app/config/crons.py:1456-1460` |
| `smoke_chamados` | Escritas de Empresa, Posto e C pelos serviços, `:65-80`, emissão D/P, `:99-105`, criação/transição Ch, `:125-141`. Travas internas [nao verificado] | `:40-46`, rollback | [nao verificado] | [nao verificado] | Recusa banco sem `test` no nome, `:31-36` | Pessoa, `app/config/crons.py:1549`. Produção excluída pelo predicado do comando, `:33-36` |

### Pautas

A gravação comum de Pauta acontece em `app/pautas/services.py:203-208`, seguida da trilha em `:209-210` e da atualização de CP em `:390-395`. A referência ao pai da Pauta é FK em `app/pautas/models.py:101-102`. As âncoras de empresa, colaborador, posto e dia são campos textuais em `app/pautas/models.py:83-87`.

| Porta | Entidades travadas na ordem observada | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `lavrar_pautas --apply` | CP `get_or_create` → UPDATE, `app/pautas/services.py:390-395` | Comando sem atomic abrangente, `lavrar_pautas.py:23-52` | **Não.** Alvos pré-lidos, `:24-32`, contagens anteriores ao UPDATE, `services.py:394-395` | stdout, `:38-40` | Sem guarda de Colaborador no serviço, `services.py:382-397` | Cron, `:1-8` |
| `pauta_dia_em_aberto` | INSERT Pauta → CP, repetido para filhas, `services.py:203-208,390-395`. FK Pauta pai, `models.py:101-102` | Comando sem atomic abrangente, `:76-146`. Atomic próprio de `escrever` [nao verificado] | **Não.** Empresa, passivo e dedup, `:96-119` | stdout, `:120-145`, trilha `services.py:209-210,407-411`. `on_commit` [nao verificado] | Dedup, `:107-119`, validações de Pauta, `services.py:180-188` | Pessoa, deploy, `:7-12,67-74` | [nao verificado]
| `pauta_folga_nao_definida_exportada`, escrita | INSERT Pauta → CP → repete para filhas, `:134-140`, `services.py:203-208,390-395` | `:133` | **Não.** Empresa/competência exportada, `:92-93`, dias `:104-105`, nomes `:112`, dedup `:125-131` | JSON de reversão dentro da transação, `:137,142,149-155`. Trilha `services.py:407-411` | Juiz de competência, predicado e dedup, `:92-131`, validações `services.py:180-188` | Pessoa, `:12-21,41-46` |
| `pauta_folga_nao_definida_exportada --reverter` | UPDATE Pauta → CP, `services.py:317-320,390-395` | `services.py:303` | **Não.** Pauta pré-lida, `:56-62`, checagens anteriores ao UPDATE, `services.py:311-316` | stdout, `:64`, trilha `services.py:319` | Autor, feito e cancelado, `services.py:311-316` | Pessoa, `:46-51` |
| `pauta_pago_x_devido_exportada`, escrita | C, `:202` → FM `select_for_update`, `:205` → INSERT Pauta, `:216,220` → CP, `services.py:390-395`. Repete escrita das filhas | `:198` | **Parcial.** Hash e dedup relidos, `:208-215`. C, Empresa, entregue, pago, devido, âncora e filhas pré-lidos, `:102-137,163-172` | JSON antes e dentro do atomic, `:160,226,298-314`. Trilha `services.py:407-411` | Trava de C, `:202`, hash e dedup, `:208-215` | Pessoa, `:23-26,64-71` |
| `pauta_pago_x_devido_exportada --reverter` | UPDATE Pauta → CP, `services.py:317-320,390-395` | `services.py:303` | **Não.** Pauta pré-lida, `:284-293`, checagens `services.py:311-316` | stdout, `:295-296`, trilha `services.py:319` | Marca/schema, `:276-281`, autor, feito e cancelado, `services.py:311-316` | Pessoa, `:71-75` |
| `suporte_hasner --responder [--fechar]` | INSERT Pauta com FK pai → CP, `services.py:203-208,390-395`. Fechamento opcional em chamada separada, `:136` → UPDATE Pauta → CP, `services.py:270-274,390-395` | Atomic de `escrever` [nao verificado]. `marcar_feita`, `services.py:255` | **Não.** Pauta/destino pré-lidos, `:119-125`, âncora reaproveitada, `services.py:215-223` | stdout, `:139-141`, trilha `services.py:209,273,407-411` | Destino, `:122-125`, texto `:129`, remetente e destinatário, `services.py:180,263-266` | Pessoa, `:41-50` |
| `suporte_hasner --feita` | UPDATE Pauta → CP, `services.py:270-274,390-395` | `services.py:255` | **Não.** Pauta pré-lida, `:119-125,145-147`, feito/lido antes do UPDATE, `services.py:267-271` | stdout, `:150`, trilha `services.py:273` | Destinatário, `services.py:263-266` | Pessoa, `:46` |
| `suporte_hasner --instalar` | Empresa ativa lida, `:75` → criação de Setor, `:79`, `app/colaboradores/services/estrutura.py:110` → inclusão em grupo, `:91`. Trava efetiva da FK Empresa [nao verificado] | [nao verificado] | **Não.** Empresa escolhida previamente, `:72-85` | stdout, `:92-94` | Existência de setor, Empresa e grupo, `:72-89` | Pessoa, `:43,59-61` |
| `suporte_hasner --fila` | Leitura de Pautas, `:97-114` | Inaplicável | Inaplicável | stdout, `:97-114` | [nao verificado] | Pessoa, `:97-114` |

## 3. Pares com ordem invertida

**Nenhum ciclo de espera entre duas transações ficou integralmente demonstrado nesta leitura.** A principal lacuna é a cadeia posterior às entradas de materialização e de Pauta do E4B [nao verificado].

| Par de portas | Sequências | Resultado | Alcançáveis simultaneamente em produção? |
|---|---|---|---|
| E4B × cancelamento ou fechamento de Pauta pelos comandos | E4B: CP primeiro, conforme comentário de `app/pautas/services.py:370-371` e trava implementada em `:373-376`. Demais comandos: UPDATE Pauta → CP, `:270-274,317-320,392-395` | Candidato a inversão **CP/Pauta**. Caminho efetivo de E4B de CP até uma Pauta preexistente, com conflito na mesma linha, [nao verificado] | [nao verificado] |
| `reatar_beco_folga_ao_limbo` × portas da ordem completa | Reatar: C → Ch pai, `reatar_beco_folga_ao_limbo.py:110-112`, possível D posterior, `fio.py:1215-1222`. Ordem completa: C → D → Ch → P, `models.py:3304,3315,3331,3338` | Candidato a inversão **Ch/D**. Alcance do ramo posterior pelo apply [nao verificado] | Apply de reatar bloqueado até corte, `app/config/crons.py:922-925` |
| `arquivar_prescritos` × `estoque_l130_instante_sem_texto` | Arquivar percorre chamados no mesmo atomic, com helper de escrita por item, `arquivar_prescritos.py:91-101`, `arquivo.py:170`. Estoque adquire todos C antes de D/Ch/P, `estoque_l130_instante_sem_texto.py:73-82` | Possível aquisição de novo C após Ch anterior. Implementação e universo efetivo da primeira sequência [nao verificado] | Cron de arquivar desligado, `app/config/crons.py:1566`. Execução manual [nao verificado] |
| `relavrar_via_i6` × portas de lote | Relavrar: UPDATE P por item no atomic do lote, `relavrar_via_i6.py:101-102`, `relavra_via.py:127-128`. Lote do estoque: todos C → D → Ch → P, `estoque_l130_instante_sem_texto.py:78-82` | Aquisições internas do save de P e eventual inversão P/C [nao verificado] | [nao verificado] |

A criação de cabeça e filhas de Pauta também intercala INSERT Pauta → CP → INSERT de outra Pauta na mesma transação em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:133-140` e `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-220`. A existência de conflito entre essas inserções e outra transação sobre linhas preexistentes permanece [nao verificado].

## 4. Decisões por dados lidos antes da trava

Os efeitos abaixo são consequências possíveis do código sob alteração concorrente. A ocorrência concreta em produção permanece [nao verificado].

| Porta | Dado potencialmente errado gravado | Evidência |
|---|---|---|
| `arquivar_competencia_encerrada` | Silenciamento motivado por situação de competência desatualizada | `arquivar_competencia_encerrada.py:279-299` |
| `arquivar_prescritos` | Silenciamento de chamado resgatado ou cujo status mudou após seleção | `arquivar_prescritos.py:49-62,91-94` |
| `carimbar_por_batida_coincidente` | CelulaDia incorreta ou contexto antigo sobrescrevendo informação atual | `carimbar_por_batida_coincidente.py:59-99`, `contexto.py:97-104`, `vinculos.py:95-101` |
| `nomear_marco_por_lampada` | Identificação de marco que mudou após a leitura inicial, inclusive sobrescrita de outras chaves do JSON | `nomear_marco_por_lampada.py:47-87,107-118`, `contexto.py:97-104` |
| `encerrar_perguntas_com_fato` | Via de encerramento baseada em fato que mudou ou sobrescrita de decisão posterior | `encerrar_perguntas_com_fato.py:31-44,68-77`, `models.py:4109-4118` |
| `relavrar_via_i6` | Via ou veredito baseados na instância anterior | `relavrar_via_i6.py:49-69,101-102`, `relavra_via.py:117-138` |
| `migrar_data_evento_dia_do_turno`, ida | Veto ou liberação pela Empresa antiga. Data/CelulaDia do turno antigo em pergunta sem batida de origem | `migrar_data_evento_dia_do_turno.py:149-150,326-328,413-435`, `fio.py:1367-1378` |
| `lavrar_pautas` | Contador gravado com contagens anteriores à aquisição da trava pelo UPDATE | `app/pautas/services.py:390-395` |
| `pauta_dia_em_aberto` | Dias, classificação, nomes ou Posto desatualizados no texto. Duplicação por dedup concorrente | `pauta_dia_em_aberto.py:96-119,126-143`, `app/ponto/services/dias_em_aberto.py:104-131` |
| `pauta_folga_nao_definida_exportada` | Pauta correspondente a estado de exportação, classificação ou dias que mudaram. Duplicação por dedup concorrente | `pauta_folga_nao_definida_exportada.py:92-133` |
| `pauta_pago_x_devido_exportada` | Pauta de Empresa anterior, estado de entrega ou valor devido desatualizado, inclusive quando o hash do gravado permanece íntegro | `pauta_pago_x_devido_exportada.py:102-137,163-172,198-215` |
| Reversões de Pauta e fechamento pelo Hasner | Cancelamento ou fechamento baseado em estado anterior de feito, lido ou cancelado | `app/pautas/services.py:263-275,311-321` |
| Resposta pelo Hasner | Resposta com destino ou âncora reaproveitados da Pauta anteriormente lida | `suporte_hasner.py:119-125,133-134`, `app/pautas/services.py:215-223` |

## 5. Portas sem guarda

No sentido específico da guarda de Colaborador, a ausência foi constatada nos seguintes corpos de escrita examinados.

- Escrita de Pauta e respostas, `app/pautas/services.py:176-223`.
- Marcação de feita e cancelamento de Pauta, `app/pautas/services.py:255-321`.
- Atualização do ContadorPauta, `app/pautas/services.py:382-397`.

Essas portas têm validações funcionais de destinatário, autor, texto ou es

[truncado em 20000 de 28104 caracteres]

## 20/12 17:01 · sessao 90593f31831b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar os pares invertidos e conferir sua incidência em produção | onde: app/colaboradores/models.py:429-439

## MAPA-TRAVAS — colaboradores

Hash informado `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. Leitura parcial, encerrada no oitavo comando.

**Achado principal:** existe ordem explícita para Colaborador → Disputa → Chamado → Pergunta. Entretanto, a geração de matrícula pode adquirir a trava de outro Colaborador depois de o primeiro já estar travado. A composição com os escritores de cadastro permite uma inversão entre duas linhas de Colaborador. `app/chamados/models.py:3304-3338`, `app/colaboradores/models.py:429-439`, `app/colaboradores/services/colaborador.py:84-91`.

### 1. Mapa das portas

Convenções para leitura da tabela:

- **C, D, Ch, P** representam Colaborador, DisputaSupervisao, ChamadoColaborador e PerguntaDisputa. As travas efetivas são adquiridas, respectivamente, em `app/chamados/models.py:3304`, `:3315`, `:3331`, `:3338`.
- C usa `select_for_update(no_key=True)`. `app/chamados/models.py:3304`.
- FK indica uma referência ao pai que pode exigir trava para verificação da integridade referencial. O instante e a modalidade efetivamente empregados pelo banco de produção estão [nao verificado].
- `EscalaColaborador` é a entidade de vínculo examinada nesta leitura. `app/escala/models.py:1007-1010`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `desligar_colaborador` | Agendamento: C → UPDATE C → histórico com FK para C e Posto. Efetivação conforme executor abaixo. `app/colaboradores/views.py:1574`, `app/colaboradores/services/desligamento.py:158-175`, `:201-203` | Executor `desligamento.py:156` | Sim, quanto à situação e intenção. `desligamento.py:159-170` | Conforme executor | `donos_relidos_sob_a_trava`, juiz do desligamento | Pessoa, POST. `app/colaboradores/views.py:1565-1575` |
| `executar_desligamento` | C de todos os donos por PK → D → Ch → P → UPDATE C → usuário → UPDATE vínculo → CelulaDia futura → fechamento de P/D/Ch já travados → histórico com FK C/Posto. `app/colaboradores/services/desligamento.py:158-185`, `:230-262`, `app/colaboradores/services/vinculo.py:669`, `app/ponto/services/cadastro_futuro.py:32` | `desligamento.py:156`, até três tentativas `:154-189` | Sim, dono principal e universo dos chamados. Parcial quanto às demais entidades. `:159-183` | Push DP em `on_commit`. Histórico e auditoria dentro. `:259-269` | Dono relido, juiz, conferência de crescimento do universo e contexto da cascata. `:159-185`, `:227-228` | Serviço público |
| `efetivar_desligamentos_agendados --apply` | Mesma sequência do executor de efetivação, por colaborador. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-45` | Executor `desligamento.py:156` | Sim. Confere novamente data, motivo e intenção vencida. `desligamento.py:160-170` | Mesmo `on_commit` do executor | Mesmas guardas do executor | Cron cadastrado às 06:06. `app/config/crons.py:481` |
| `reativar_colaborador` | C → UPDATE C inteiro → UPDATE usuário → histórico com FK C/Posto. `app/colaboradores/views.py:1551-1557`, `app/colaboradores/services/colaborador.py:194-200`, `app/colaboradores/services/desligamento.py:321-339` | `desligamento.py:321` | Parcial. Relê somente PK e situação antes de salvar o objeto inteiro. `colaborador.py:195-200` | Trilha e alteração de acesso dentro. Signal de isento em `on_commit`, quando aplicável. `app/core/credenciais.py:114-124`, `app/chamados/signals.py:302-313` | `DesligadoSemReadmissao` | Pessoa |
| `executar_reativacao` | Mesma sequência da view anterior. `app/colaboradores/services/desligamento.py:321-339` | `:321` | Parcial, pela porta `salvar_reativacao` | Conforme linha anterior | Guarda de retorno de desligado. `app/colaboradores/services/colaborador.py:195-200` | Serviço público |
| `Colaborador.save`, sem matrícula | C da maior matrícula elegível → INSERT/UPDATE do objeto. `app/colaboradores/models.py:433-439` | Bloco interno `:429` termina antes do `super().save()` em `:439` | Parcial. Relê maior matrícula após a trava, usando a mesma consulta da faixa. `:436-438` | Signal de isentos após commit. `app/chamados/signals.py:302-313` | Unicidade da matrícula. `models.py:302-305` | Model |
| `Colaborador.save`, com matrícula | UPDATE C existente ou INSERT C novo. FK Empresa/Posto quando aplicável. `app/colaboradores/models.py:321-322`, `:415-439` | Dependente do chamador | Não. Usa atributos do objeto, inclusive para decidir onboarding. `:418-426` | Signal de isentos em `on_commit`. `app/chamados/signals.py:313` | Normalização de CPF. `models.py:416-417` | Model |
| `gravar` | Com `situacao`: C explícito → UPDATE C. Sem `situacao`: UPDATE C, sujeito ao ramo de matrícula do model. `app/colaboradores/services/colaborador.py:126-136`, `app/colaboradores/models.py:427-439` | `colaborador.py:107`, `:131` somente com situação | Parcial com situação. Não nos demais campos. `:84-91`, `:126-136` | Signal conforme o model | Campos autorizados e, quando aplicável, `DesligadoSemReadmissao`. `:110-115`, `:134` | Serviço público |
| `salvar_campos` | Mesma ordem condicional de `gravar`. `app/colaboradores/services/colaborador.py:140-148` | `:145` | Parcial com situação. Não nos demais campos | Signal conforme o model | Mesmas guardas de `gravar` | Serviço público |
| `salvar_inteiro` | C alvo → eventual C da maior matrícula → UPDATE C inteiro. `app/colaboradores/services/colaborador.py:159-160`, `app/colaboradores/models.py:429-439` | `colaborador.py:159` | Parcial, somente a guarda de situação consulta o banco. `:84-91` | Signal conforme o model | `DesligadoSemReadmissao` | Serviço público |
| `salvar_reativacao` | C alvo → eventual C da maior matrícula → UPDATE C inteiro. `app/colaboradores/services/colaborador.py:193-200`, `app/colaboradores/models.py:429-439` | `colaborador.py:193` | Parcial, PK e situação | Signal conforme o model | Exige desligado gravado e destino ativo. `:195-199` | Serviço público |
| `atualizar_em_lote` | Com situação: C do lote, PK crescente → UPDATE das linhas selecionadas. Sem situação: UPDATE diretamente, ordem física [nao verificado]. `app/colaboradores/services/colaborador.py:164-181` | `:174`, quando escreve situação | Parcial com situação. Sem situação, nenhuma releitura explícita | UPDATE sem signal. `:165` | Campos autorizados, proíbe posto e protege retorno de desligado | Serviço público |
| `criar_colaborador` | INSERT C, passando pela geração de matrícula quando necessária, e FKs Empresa/Posto. `app/colaboradores/services/colaborador.py:204-206`, `app/colaboradores/models.py:321-322`, `:427-439` | Depende do chamador | Parcial quanto à matrícula | Signal conforme o model | Unicidade e normalização no model | Serviço público |
| `admitir_colaborador` | INSERT usuário → C da maior matrícula → INSERT novo C, FK Empresa/Posto. Depois, UPDATE de códigos e histórico quando aplicáveis. `app/colaboradores/views.py:1291-1341` | `:1292`, bloco de criação | Parcial quanto à matrícula | Histórico subsequente à criação. Signal em `on_commit` | Validações e unicidade. `:1278-1289` | Pessoa |
| `editar_colaborador` | C → eventual C da matrícula → UPDATE C inteiro → UPDATE usuário se CPF mudou. `app/colaboradores/views.py:1458-1464` | `:1460` | Parcial, situação | Signal conforme o model. Efeito de armazenamento de foto [nao verificado] | Guarda de `salvar_inteiro` | Pessoa |
| `vincular_posto` | C → UPDATE C inteiro → histórico com FK Posto/C. `app/colaboradores/views.py:376-379` | `:376` | Parcial, situação. Posto anterior vem da leitura inicial. `:349-370` | Histórico dentro | Guarda de `salvar_inteiro` | Pessoa |
| `transferir_posto` | C → UPDATE C inteiro, incluindo empresa e posto → histórico com FK Posto/C. `app/colaboradores/views.py:1514-1528` | `:1514` | Parcial, situação. Empresa e posto lidos antes em `:1496-1513` | Histórico dentro | Guarda de `salvar_inteiro` | Pessoa |
| `posto_add_colab` | UPDATE C → histórico com FK C/Posto, com ramo eventual da matrícula antes do UPDATE. `app/colaboradores/views.py:708-718` | `:708` | Não. `:701-706` | Histórico dentro | Autorização da view e campos permitidos. `:695`, `app/colaboradores/services/colaborador.py:129` | Pessoa |
| `posto_remove_colab` | UPDATE C → histórico com FK C/Posto, com ramo eventual da matrícula. `app/colaboradores/views.py:735-743` | `:735` | Não. Pertencimento ao posto conferido em `:732` | Histórico dentro | Autorização da view e campos permitidos | Pessoa |
| `Empresa.save` | INSERT/UPDATE Empresa. `app/colaboradores/models.py:172-175` | Dependente do chamador | Não | [nao verificado] | Normalização CNPJ | Model |
| `form_empresa` | INSERT/UPDATE Empresa pela estrutura. `app/colaboradores/views.py:575-595`, `app/colaboradores/services/estrutura.py:13-22` | Sem bloco local nas funções examinadas | Não | [nao verificado] | Validações de formulário, regime e CNPJ. `views.py:562-585` | Pessoa |
| `criar_empresa` | INSERT Empresa. `app/colaboradores/services/estrutura.py:13-15` | Dependente do chamador | Não aplicável à linha nova | [nao verificado] | Normalização no model | Serviço público |
| `atualizar_empresa` | UPDATE Empresa inteiro. `app/colaboradores/services/estrutura.py:18-22` | Dependente do chamador | Não | [nao verificado] | Normalização no model | Serviço público |
| `normalizar_cnpj_empresa` | UPDATE Empresa direto. `app/colaboradores/services/estrutura.py:25-28` | Dependente do chamador | Não | [nao verificado] | [nao verificado] | Serviço de comando |
| `form_posto` | INSERT Posto e FK Empresa, ou UPDATE Posto → revalidação síncrona de chamados → eventual regeneração de células pela troca de município. `app/colaboradores/views.py:927-932`, `app/colaboradores/services/estrutura.py:67-78`, `app/colaboradores/signals.py:49-82` | Atualização em `estrutura.py:66` | Parcial. Município anterior lido antes do UPDATE. `:73-77` | Reavaliação geofence em `on_commit`. `app/ponto/signals.py:331-346` | Proibição de editar marca de feriado por essa porta. `estrutura.py:70-72` | Pessoa |
| `criar_posto` | INSERT Posto → FK Empresa. `app/colaboradores/services/estrutura.py:43-45`, `app/colaboradores/models.py:221` | Dependente do chamador | Não aplicável à linha nova | Geofence em `on_commit`; signal de revalidação retorna se criado. `app/colaboradores/signals.py:58-59`, `app/ponto/signals.py:346` | [nao verificado] | Serviço público |
| `atualizar_posto` | UPDATE Posto → C/D/Ch/P da revalidação, quando ativa → eventual regeneração de células. `app/colaboradores/services/estrutura.py:73-78`, `app/chamados/models.py:2516-2525`, `app/colaboradores/services/vinculo.py:989-998` | `estrutura.py:66` | Parcial | Geofence em `on_commit`; revalidação síncrona | Recusa marca de feriado no dict | Serviço público |
| `toggle_posto` | UPDATE Posto → possível revalidação de chamados em transação própria do receiver. `app/colaboradores/views.py:950-960`, `app/colaboradores/services/estrutura.py:81-85` | Sem atomic local demonstrado; receiver abre em `app/chamados/models.py:2516` | Não. Contagem de ativos anterior ao UPDATE. `views.py:950-953` | Geofence em `on_commit` | Contagem de ativos e autorização | Pessoa |
| `definir_municipio_posto` | UPDATE Posto → releitura Posto → regeneração de CelulaDia. `app/colaboradores/services/estrutura.py:96-103`, `app/colaboradores/services/vinculo.py:989-998` | `estrutura.py:94` | Parcial. Município anterior lido antes do UPDATE | Efeitos da regeneração | [nao verificado] quanto à guarda de ordem | Comando backfill. `app/colaboradores/management/commands/backfill_municipio_posto.py:90` |
| `aplicar_marca` | Posto `FOR NO KEY UPDATE` → UPDATE Posto ou, em outros segmentos, Posto → chamado ou vínculo → regeneração. `app/colaboradores/services/feriado_do_posto.py:325-374` | Por segmento, `:325`, `:347`, `:365` | Sim para marca do posto. `:326`, `:348`, `:366` | Signal de Posto; transição com pauta quando aplicável | Relê marca, recusa autor/motivo ausentes. `:315-329` | Serviço público |
| Signal `posto_post_save_revalida_disputas` | Se chamado sob atomic de edição: Posto já travado → C → D → Ch → P, repetido por disputa. `app/colaboradores/signals.py:49-82`, `app/chamados/models.py:2516-2525` | Atomic da remoção de motivo, acrescido do atomic externo quando existente | Parcial. Relê disputa; fato originário vem do signal. `chamados/models.py:2525-2534` | Síncrono | Motivo presente e disputa aberta | Signal |
| Signal `_isentos_post_save_colaborador` | Após commit, porta de silêncio chama `trava_a_ordem_para_escrever` antes do UPDATE Ch. `app/chamados/signals.py:302-313`, `app/chamados/services/arquivo.py:170-172` | `app/chamados/services/silencio_isentos.py:41` | Parcial. Seleciona isentos atuais em `:25-31`; releitura sob trava [nao verificado] | `on_commit` | Autor e idempotência. `arquivo.py:156-164` | Signal |
| Signal `batida_marca_onboarding` | UPDATE C via `gravar`, eventual trava de matrícula. `app/colaboradores/signals.py:87-102`, `app/colaboradores/models.py:427-439` | Dependente da transação da batida, [nao verificado] | Não. Usa `instance.colaborador`. `signals.py:97-100` | Signal síncrono | Condições de onboarding; nenhuma guarda explícita de C nessa escrita | Batida de chão |
| Signal `device_marca_onboarding` | UPDATE C via `gravar`, eventual trava de matrícula. `app/colaboradores/signals.py:105-119` | Dependente do chamador | Não | Signal síncrono | Condição de onboarding | Pareamento de aparelho |

### 2. Travas adicionais alcançadas pelo desligamento

| Entidade | Comportamento comprovado |
|---|---|
| Vínculo | UPDATE de `ativa=False, data_fim=data_fim` após travar C/D/Ch/P. O UPDATE contém o predicado `data_inicio__lte=data_fim`. `app/colaboradores/services/vinculo.py:669`, `:890-893` |
| CelulaDia | Seleção das futuras geradas com `select_for_update`, em ordem de colaborador e data, após o UPDATE do vínculo. `app/colaboradores/services/vinculo.py:687-692`, `app/ponto/services/cadastro_futuro.py:31-32`, `:52-65` |
| Empresa | O dono é relido com `select_related('empresa')`. Essa consulta é uma leitura simples. `app/chamados/services/trava_do_colaborador.py:135-142` |
| Posto | O histórico referencia Posto. O executor também usa o posto do dono relido. `app/colaboradores/models.py:570-576`, `app/colaboradores/services/desligamento.py:259-260` |
| Pauta/ContadorPauta | Quando a transição coleta recusas ancoradas, adquire ContadorPauta DP → advisory por âncora ordenada → INSERT Pauta → UPDATE contador. `app/chamados/services/fecho_runtime.py:130-143`, `app/pautas/services.py:373-395`. Ocorrência desse ramo durante desligamento [nao verificado]. |
| Ausencia e FechamentoMensal | A regeneração alcança outras portas de ponto. A sequência integral de escritas nessas entidades durante o desligamento permanece [nao verificado]. |

## (a) Pares de portas com ordem invertida

### A1. Colaborador × Colaborador — geração de matrícula

**Inversão demonstrável pelo código.**

Considere um colaborador A existente, sem matrícula, e um colaborador B com a maior matrícula válida.

- `editar_colaborador` / `salvar_inteiro`: **C(A) → C(B)**. Primeiro a guarda trava A, depois `Colaborador.save` trava B para obter a matrícula. `app/colaboradores/services/colaborador.py:159-160`, `app/colaboradores/models.py:429-438`.
- `posto_add_colab`: **C(B) → UPDATE C(A)**. A escrita somente de posto dispensa a trava explícita de A na porta `gravar`, passa pelo mesmo ramo de matrícula e grava A posteriormente. O atomic externo mantém a trava de B. `app/colaboradores/views.py:708-718`, `app/colaboradores/services/colaborador.py:130-136`, `app/colaboradores/models.py:429-439`.

As duas portas podem ser acionadas por pessoas sobre o mesmo colaborador. As respectivas funções aceitam essa identidade por PK. `app/colaboradores/views.py:702`, `:1353`.

Existência de colaboradores sem matrícula e ocorrência simultânea desse par em produção [nao verificado].

### A2. Posto × Colaborador

- `form_posto`: **UPDATE Posto → C → D → Ch → P**, através do signal síncrono de revalidação. `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:49-82`, `app/chamados/models.py:2516-2525`.
- `executar_desligamento` / `transferir_posto`: **C → histórico com FK Posto**. `app/colaboradores/services/desligamento.py:158`, `:259-260`, `app/colaboradores/views.py:1514-1528`, `app/colaboradores/models.py:573-576`.

A ordem das entidades é invertida. A incompatibilidade das modalidades de trava precisa ser distinguida. O código de aplicação da marca do posto já usa `no_key=True` expressamente para preservar a compatibilidade com o KEY SHARE da FK. `app/colaboradores/services/feriado_do_posto.py:321-326`.

As portas existem em caminhos operacionais concorrentes. Ocorrência de espera circular entre elas em produção [nao verificado].

### A3. Colaborador × Disputa em revalidação de vários donos

- `executar_desligamento`: **todos os C → todos os D → todos os Ch → todos os P**. `app/colaboradores/services/desligamento.py:157-183`.
- `form_posto` com múltiplas disputas: pode manter **C₁ → D₁ → Ch₁ → P₁ → C₂** dentro da transação externa, porque o receiver percorre disputas e executa a remoção individualmente. `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2525`.

Há possibilidade de inversão quando o universo do desligamento incluir os donos e disputas alcançados pela revalidação. Interseção real desses universos e concorrência em produção [nao verificado].

### A4. Colaborador × Vínculo

- Desligamento: **C → vínculo**, por UPDATE de vigência. `app/colaboradores/services/desligamento.py:158`, `:232`, `app/colaboradores/services/vinculo.py:669`.
- Propagação de feriado: **Posto → UPDATE vínculo → regeneração que, havendo cobrança, solicita C**. `app/colaboradores/services/feriado_do_posto.py:365-374`, `app/colaboradores/services/vinculo.py:930`, `:943-947`, `app/ponto/portas/celula.py:267-279`.

**Par candidato.** Falta confirmar se o segundo caminho já possui C antes do UPDATE do vínculo. A inversão completa e a concorrência efetiva ficam [nao verificado].

### A5. Colaborador × CelulaDia

O desligamento tem a ordem **C → vínculo → CelulaDia futura**. `app/colaboradores/services/desligamento.py:158`, `app/colaboradores/services/vinculo.py:669`, `:687-692`, `app/ponto/services/cadastro_futuro.py:32`.

A regeneração futura adquire CelulaDia antes de chamar a porta de regeneração. Contudo, a aquisição explícita de C nessa porta depende de cobrança envolvendo dia até hoje. O suplemento do desligamento trabalha com `data__gt=hoje`. `app/ponto/services/cadastro_futuro.py:25-32`, `:52-65`, `app/ponto/portas/celula.py:264-279`.

O caminho inverso completo permanece [nao verificado].

### A6. ORDEM-GLOBAL-CONTADORPAUTA

- Agrupamento de recusas: **ContadorPauta → advisory de âncora → Pauta**. `app/chamados/services/fecho_runtime.py:130-143`, `app/pautas/services.py:373-376`.
- Escrita ordinária: **INSERT Pauta → UPDATE ContadorPauta**. `app/pautas/services.py:175`, `:207-216`, `:390-395`.

Existe inversão na ordem das entidades. A Pauta ordinária é uma linha nova, portanto falta demonstrar conflito circular sobre as mesmas linhas. Ocorrência em produção [nao verificado].

## (b) Portas que podem decidir por cadastro anterior à trava

| Porta | Dado que pode ficar incorreto |
|---|---|
| `executar_reativacao` | Empresa, posto, campos pessoais e demais atributos de uma instância antiga podem ser regravados pelo save inteiro, apesar da situação devidamente conferida. `app/colaboradores/services/colaborador.py:195-200` |
| `editar_colaborador`, `vincular_posto`, `transferir_posto` | O save inteiro guarda a situação contra retorno indevido, mas pode repor outros atributos alterados concorrentemente. `app/colaboradores/services/colaborador.py:84-91`, `:159-160` |
| `transferir_posto` | Empresa do posto de destino e d

[truncado em 20000 de 28697 caracteres]

## 20/12 17:00 · sessao b3ce572ac8ea · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar a ordem das travas descendentes de cadastro_futuro e das pautas do fechamento | onde: app/ponto/services/cadastro_futuro.py:54-66

## 1. Mapa de travas

**Achado principal:** o fechamento mensal possui um ramo que trava Empresa → Colaborador → FechamentoMensal. A regeneração do cadastro futuro começa travando CelulaDia, antes de consultar os vínculos donos dos dias. A existência de uma ordem global entre essas entidades permanece [nao verificado]. (`app/ponto/services/fechamento.py:1106-1194`, `app/ponto/services/cadastro_futuro.py:31-66`)

### Convenções da tabela

- **E** = Empresa, **C** = Colaborador, **V** = VinculoEscala (`EscalaColaborador`), **CD** = CelulaDia, **FM** = FechamentoMensal.
- **S4U** = `select_for_update`.
- **M** = sequência da porta `recalcular_fechamento_mes`, detalhada na primeira linha.
- **CF** = sequência da porta `regenerar_futuras_do_cadastro`, detalhada na seção de cadastro futuro.
- **NV** = [nao verificado].
- `fechamento.py` e `cadastro_futuro.py` referem-se aos arquivos de `app/ponto/services/`.

### Fechamento mensal e seus escritores

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| **M — `recalcular_fechamento_mes`** | No lote guardado, E em ordem crescente (`fechamento.py:773-791`; `app/folha/export.py:611-613`). No ramo guardado, E → C (`fechamento.py:1106-1132`; `app/chamados/models.py:3304-3306`). FM por S4U no ramo `avisar_dp` (`fechamento.py:1186-1194`); demais casos por `get_or_create`, `save` ou UPDATE (`:1198-1200`, `:1385`, `:1405-1435`). | `:1104`, `:1191`, `:1500` | Parcial. Confere empresa do C em `:1133-1138`; insumos vêm de `:749-877`. | DiaPago dentro do atomic (`:1441-1491`); pautas DP previstas no mesmo atomic (`:677-679`), ordem concreta NV. | Competência guardada e exportação (`:773-791`, `:1106-1138`); estado do FM (`:1436-1440`). | Serviço público |
| `recalcular_fechamento_frota` | M, repetido por empresa conforme chamadas em `fechamento.py:569-583`. Travas anteriores NV. | M | M | M | M | Serviço público |
| `aprovar_lote` | FM por UPDATE dos abertos (`fechamento.py:1624-1630`). | Externo NV | Não (`:1621-1630`) | UPDATE no próprio ato (`:1624-1630`) | Estado aberto (`:1624-1626`) | Serviço público |
| `aprovar` | FM por `save` no ramo exportado (`fechamento.py:1639-1643`); UPDATE no outro ramo (`:1651-1654`). | `:1650`, para o segundo ramo | Não. Empresa consultada antes (`:1639`). | Gravação síncrona (`:1643`, `:1651-1654`). | Exportação; condição de estado; recusa se nenhuma linha atualizada (`:1639`, `:1651-1660`). | Serviço público |
| `reabrir_lote` | FM por UPDATE (`fechamento.py:1664-1666`). | Externo NV | Não (`:1664-1666`) | Síncrono (`:1666`) | Guarda de C ausente no corpo (`:1664-1666`). | Serviço público |
| `reabrir` | FM por `save(update_fields=...)` (`fechamento.py:1669-1674`). | Externo NV | Não (`:1669-1674`) | Síncrono (`:1674`) | `FechamentoMensal.save` verifica estado (`app/ponto/models.py:501-508`). | Serviço público |
| `restaurar_previsto_exato` → `_repor_previsto_da_regen` | UPDATE FM (`fechamento.py:1686-1695`). Travas anteriores da REGEN NV. | Externo NV | Não na função auxiliar (`:1686-1695`). | Síncrono (`:1695`). | Universo e identidade do chamador (`:1682-1683`, `:1692-1693`). | Serviço |
| `restaurar_fechamento` | FM S4U `of=('self',)` → UPDATE FM (`fechamento.py:1741`, `:1749`). Descendência da publicação NV. | `:1739` | Parcial. Relê C relacionado e exportação sem travar C/E (`:1741-1745`). | `_publicar_movimento_exportado` dentro do atomic (`:1750-1751`); log depois (`:1752-1754`). | Campos, motivo e competência guardada (`:1719-1729`). | Serviço público |
| `trancar_periodo` | PeriodoFechado `get_or_create`/`save` → disparo de chamados (`fechamento.py:1767-1778`, `:1784-1787`). Travas dos chamados NV. | Externo NV | Não (`:1759-1788`) | Disparo síncrono com captura de falha (`:1784-1787`). | Estado do período (`:1767-1778`) | Pessoa, parâmetro `por` |
| `reabrir_periodo` | PeriodoFechado por `save` → reabertura da fila → FM por UPDATE (`fechamento.py:1800`, `:1804-1807`, `:1808-1811`). | Sem novo atomic próprio (`:1794`) | Não (`:1791-1811`) | Reabertura síncrona da fila (`:1804-1807`). | Estado do período e FM aprovado (`:1791-1811`) | Pessoa, parâmetro `por` |
| `invalidar_previsto` | FM por UPDATE (`fechamento.py:2019`). | `:2014` | Não. Consulta de guarda sem trava E/C (`:2015-2017`). | `previsto_em=NULL` no ato (`:2019`). | Exportação/competência guardada (`:2015-2017`). | Serviço de escala (`:2008`) |
| `invalidar_fechamento` | FM por UPDATE (`fechamento.py:2063-2069`). | `:2057`, `:2060` | Não. Competências derivadas da empresa do objeto recebido (`:1976`, `:2057-2058`). | Invalidação síncrona, captura e log de erro (`:2063-2069`, `:2076-2080`). | Guarda de exportação (`:2061-2062`). | Serviço público |
| `recalcular_por_evento`, serializado | E → C (`fechamento.py:2324-2325`; `app/folha/export.py:611-613`; `app/chamados/models.py:3304-3306`) → M (`fechamento.py:2263-2264`). | `:2322`, depois M | Sim para C/E (`:2326-2328`); insumos conferidos em `:2258-2260`. | `on_commit` (`:2279-2284`); captura de falhas (`:2273-2287`). | Empresa trocada, conferência de insumos e guardas de M (`:2327-2328`, `:2258-2264`). | Evento de batida/célula (`:2217-2218`) |
| `recalcular_por_evento`, sem serialização | M. Objeto recebido através de `nullcontext` (`fechamento.py:2249-2250`, `:2263-2264`). | M | Não (`:2249-2253`). | `on_commit` (`:2279-2284`). | Guardas de M | Serviço público |
| `recalcular_por_evento`, `no_atomic_do_ato` | M, sob transação do chamador (`fechamento.py:2226-2238`). Travas anteriores NV. | Do ato | Não no corpo desse ramo (`:2226-2238`). | Callback no ato; falha propagada (`:2231-2238`). | Guardas de M | Serviço público |
| `lavrar_efeito_mensal_no_ato` | E/C adquiridos pelo chamador segundo contrato da função (`fechamento.py:2291`) → M (`:2304-2306`). | Do chamador | Não no corpo (`:2290-2307`). | Dentro do ato (`:2304-2306`). | Mesma pessoa/competência, exportação e período trancado (`:2294-2302`). | Serviço público |
| `recalcular_na_revisao` | E → C → Batida, conforme contrato do chamador (`fechamento.py:2337-2340`) → M (`:2357`). | Do ato | Sim. Relê C/E (`:2349-2350`). | Síncrono, falha desfaz revisão (`:2337-2340`, `:2357`). | Competência exportada (`:2352-2356`). | Revisão administrativa |
| `apagar_em_ensaio` | DELETE FM (`fechamento.py:2177-2181`); cascatas NV. | Externo NV | Não aplicável | DELETE no ato (`:2181`) | `exigir_banco_de_ensaio` (`:2177-2181`) | Ensaio; implementação da restrição NV |

**Detalhe importante:** a chamada de `PerguntaDisputa.trava_na_ordem` em `fechamento.py:1132` está dentro do ramo `if grava and (mes, ano) in GUARDA_COMPETENCIA`, em `:1106`. A chamada recebe apenas o PK do colaborador. Nesse formato, a trava adquirida é a de C, pois as travas de Disputa, Chamado e Pergunta dependem dos argumentos opcionais (`app/chamados/models.py:3293-3340`).

### Chamadores do fechamento identificados

As referências M e às demais portas remetem às sequências de travas acima. Travas próprias adicionais dos chamadores estão indicadas quando verificadas.

| Porta | Ordem | Atomic | Relê? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| View de recálculo (`app/ponto/views.py:1278`) | M | M | M | M | M | Pessoa |
| View de aprovação em lote (`app/ponto/views.py:1388-1393`) | Aprovação FM → tranca do período quando acionada | Externo NV | NV | Síncronos (`:1388-1393`) | FM aberto (`:1388`) | Pessoa |
| View de reabertura em lote (`app/ponto/views.py:1449`) | `reabrir_lote` | NV | NV | UPDATE | NV | Pessoa |
| View de aprovação individual (`app/ponto/views.py:1532-1541`) | `aprovar` | NV | Classificação anterior à escrita | Síncrono | Travas de aprovação (`:1532-1539`) | Pessoa |
| View `reabrir_periodo` (`app/ponto/views.py:1546-1574`) | `reabrir_periodo` | NV | Consulta período antes (`:1566`) | Log posterior (`:1570-1573`) | Permissão, motivo e período (`:1550`, `:1561-1568`) | Pessoa |
| Lote de justificativas (`app/ponto/views.py:1784-1798`) | `travar_origem_antes` NV → Justificativa S4U (`:1786`) → FM UPDATE por `invalidar_fechamento` | `:1784` | Relê justificativa (`:1786`); C/E NV | Invalidação no ato (`:1797-1798`) | Justificativa pendente (`:1786`) | Pessoa |
| Batida de chão, efeito mensal (`app/ponto/registro_batida.py:267-277`) | Ramo serializado de `recalcular_por_evento` | Do callback | Sim no callback | `on_commit`; proteção inclusive contra falha de import (`:244-251`) | Conferências do callback | Evento |
| `anotar` Batida (`app/ponto/registro_batida.py:375-388`) | Batida salva (`:380`) → efeito mensal serializado | Atomic anterior NV | NV | Efeito após commit | NV | Serviço |
| `retratar_batida` (`app/ponto/registro_batida.py:392-401`) | `anotar` → efeito mensal | Conforme `anotar` | Relê a linha conforme contrato (`:395-396`) | `on_commit` | Idempotência documentada (`:395-397`) | Serviço |
| `restaurar_batida` (`app/ponto/registro_batida.py:404-420`) | E → C → Batida declarados pelo chamador (`:407-410`) → revisão mensal (`:419`) | Do ato | Sim no recálculo | Dentro do ato | Batida retratada (`:415`) | Administração |
| `apagar` Batida (`app/ponto/registro_batida.py:424-450`) | C (`:434`, `app/chamados/models.py:3304-3306`) → Batida S4U (`:435`) → DELETE (`:442`); após commit E → C → M (`:446-447`) | `:433` | Relê Batida (`:435`); C/E no callback | Efeito mensal após commit | Existência da linha (`:436-437`) | Serviço |
| Comando `recalcular_fechamento --apply` (`app/ponto/management/commands/recalcular_fechamento.py:121-132`) | M | M | M | M | `--apply`, guardas de M | Comando |
| Comando `simular_folha`, ramo gravador (`app/folha/management/commands/simular_folha.py:122-123`) | M | M | M | M | M | Comando |
| Reconciliador (`app/chamados/reconciliador.py:1760`) | M; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Foto E4b (`app/chamados/services/foto_e4b.py:78`) | `lavrar_efeito_mensal_no_ato` | Do chamador NV | NV | Dentro do ato | Guardas da porta | Serviço |
| Validação de folga (`app/chamados/services/validacao.py:636`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Outra validação (`app/chamados/services/validacao.py:820`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Decisão HE (`app/ponto/portas/he.py:250`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Revogação HE (`app/ponto/portas/he.py:549`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| REGEN exportada (`app/ponto/portas/regen_exportada.py:286`) | M; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Invalidação por célula (`app/ponto/portas/celula.py:132`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Efeito por célula (`app/ponto/portas/celula.py:1411`) | Ramo serializado → E → C → M | Callback | Sim no callback | `on_commit` | Guarda do callback | Serviço |
| Lavra de célula (`app/ponto/portas/celula.py:1577`) | Ramo serializado → E → C → M | Callback | Sim no callback | `on_commit` | Guarda do callback | Serviço |
| Ausência (`app/ponto/services/ausencia.py:273`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Justificativa (`app/ponto/services/justificativa.py:406`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Justificativa (`app/ponto/services/justificativa.py:737`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Signal de escala (`app/escala/signals.py:146`) | `invalidar_previsto` | NV | NV | NV | Guarda da competência | Signal |

Cron efetivamente instalado, frequência, identidade do processo e execução concorrente em produção: [nao verificado].

### Cadastro futuro e seus chamadores

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| `alcance_celulas_geradas(travar=True)` | CD S4U por `(colaborador_id, data)` (`cadastro_futuro.py:23-33`), sem JOIN (`:11-17`). | `:31`, `savepoint=False` | Relê CD | Nenhum efeito externo no corpo (`:8-35`). | Origem gerada e data futura (`:23-29`). | Serviço público |
| **CF — `regenerar_futuras_do_cadastro`** | CD (`cadastro_futuro.py:31-33`, `:54-57`) → consulta de V donos (`:58-62`) → porta `regenerar_celulas_vinculo` (`:64-66`), travas descendentes NV. | `:52` | Parcial. Donos consultados depois da trava CD se `substitui_dono=False`; instância `ec` original continua em uso. | Descendência NV | Origem/data/dono (`:23-29`, `:58-62`). | Serviço público |
| `regenerar_futuras_por_feriado` | Seleciona células e vínculos → CF por grupo (`cadastro_futuro.py:81-96`). | CF por grupo | Parcial. V pré-carregado em `:81-92`; CF confere dono. | `recalculo=False` (`:94-96`); demais efeitos NV. | Data futura e dono (`:78`, `:94-96`, `:58-62`). | Serviço público |
| Feriado `post_save` (`app/core/signals.py:28-36`) | Feriado já salvo → regeneração por feriado → CF | CF | Parcial | Síncrono (`:35-36`) | Datas afetadas | Signal |
| Feriado `post_delete` (`app/core/signals.py:39-43`) | Feriado removido → regeneração por feriado → CF | CF | Parcial | Síncrono (`:43`) | Data afetada | Signal |
| Signal de vigência (`app/escala/signals.py:34-83`) | V já salvo → regeneração retroativa (`:69-78`) → CF (`:80-83`). Travas da retroativa NV. | Externo NV; CF | Não relê dono em CF (`substitui_dono=True`, `:83`). | Síncrono (`:69-83`). | Mudança de vigência (`:54-63`). | Signal |
| Signal de âncora (`app/escala/signals.py:131-132`) | CF; anteriores NV | CF | NV | NV | NV | Signal |
| Alteração de tipo (`app/escala/services/cadastro_tipo.py:365-372`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:292-313`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:391-418`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:663-688`) | CD S4U (`:671`) → CF (`:688`). | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:363-364`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:685-690`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:777-778`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Regeneração por vínculo (`app/colaboradores/services/vinculo.py:948-952`) | CF; anteriores NV | CF | NV | NV | NV | Serviço |
| `reavaliar_pela_troca_de_municipio` (`app/colaboradores/services/vinculo.py:962-998`) | Leitura de V do posto (`:989-994`) → CF (`:995-998`). | CF | Parcial | `recalculo=False` (`:995-998`) | Cobertura/ dono (`:991-994`; `cadastro_futuro.py:58-62`) | Serviço |
| `reverter_para_snapshot` (`app/colaboradores/services/vinculo.py:1039-1073`) | V S4U (`:1056-1057`) → CD S4U (`:1061-1062`) → DELETE/UPDATE V (`:1065-1068`) → CF (`:1071`). | `:1053` | Relê vínculos (`:1070`); CF substitui dono (`:1071`). | Agenda mensal (`:1072-1073`); mecanismo NV. | Recusa célula editada (`:1063-1064`). | Serviço |
| Comando `corrigir_escala_retroativa` (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-245`) | CREATE/UPDATE V (`app/colaboradores/services/vinculo.py:1005-1018`) → regeneração retroativa (`:229-239` do comando) → CF (`:242-245`). | NV | NV | NV | Piso da regeneração (`:225-234`) | Comando |

**FKs:** a prova dos pontos de aquisição de travas de pai por FK, incluindo CREATE de FM, V, CD e pautas, ficou [nao verificado]. Os pontos de escrita identificados estão nas tabelas. A ordem não pode ser completada apenas pelas chamadas de `save` e `get_or_create`.

## (a) Pares de portas com ordem invertida

**Nenhum par integralmente invertido foi comprovado nesta parte da leitura.** Os seguintes cruzamentos estão abertos.

| Portas confrontadas | Sequência da primeira | Sequência da segunda | Inversão e simultaneidade |
|---|---|---|---|
| Snapshot × cadastro futuro | V → CD (`vinculo.py:1056-1062`) | CD → leitura de V (`cadastro_futuro.py:54-62`) | A leitura de V não comprova aquisição de trava. Trava posterior de V e simultaneidade em produção [nao verificado]. |
| Fechamento por evento × cadastro futuro | E → C → M (`fechamento.py:2324-2325`, `:2263-2264`) | CD → regeneração descendente (`cadastro_futuro.py:54-66`) | CD → C e C → CD precisam de prova adicional. Simultaneidade [nao verificado]. |
| Fechamento exportado × restauração | E → C → FM (`fechamento.py:1106-1194`) | FM → publicação (`fechamento.py:1741-1751`) | Eventual retorno a E/C pela publicação [nao verificado]. |
| Fechamento × reabertura de período | FM e possíveis pautas (`fechamento.py:1192`, `:677-679`) | PeriodoFechado → fila → FM (`fechamento.py:1800-1811`) | Travas efetivas de chamados e Pauta/ContadorPauta [nao verificado]. |

Há uma proteção explícita da ordem E → C no ramo guardado do fechamento. O código verifica as travas previamente registradas antes de tentar a entrega da Empresa (`fechamento.py:1111-1138`).

## (b) Decisões tomadas com cadastro anterior à trava

| Porta | Leitura anterior | Possível dado gravado incorretamente |
|---|---|---|
| Recálculo mensal direto | Universo, empresa, posto, feriados, células, janela, batidas e ausências (`fechamento.py:749-877`). | Mensal ou DiaPago calculado com insumos anteriores a uma alteração. A eficácia de toda revalidação do escritor permanece [nao verificado]. |
| Cadastro futuro | `ec` recebido; relê os donos, mas envia o mesmo `ec` (`cadastro_futuro.py:54-66`). | CD regenerada com atributos anteriores do vínculo. Campos concretos afetados [nao verificado]. |
| Feriado | Seleção de células e vínculos anterior às travas de CF (`cadastro_futuro.py:81-96`). | Universo desatualizado de células a regenerar. |
| Mudança de vigência | Vigência anterior consultada no `pre_save` (`app/escala/signals.py:18-31`); CF substitui dono (`:80-83`). | Seleção de células baseada em vigência anterior. Ocorrência efetiva [nao verificado]. |
| Troca de município | Vínculos e cobertura consultados previamente (`vinculo.py:989-994`). | Universo de regeneração incompatível com cadastro alterado concorrentemente. |
| Aprovação individual | Empresa/exportação consultadas antes da escrita (`fechamento.py:1639-1643`). | Escolha do ramo incorreta e possível sobrescrita de campos pelo `save()` integral com instância antiga. |
| Invalidação de previsto | Guarda consultada sem trava E/C (`fechamento.py:2015-2019`). | Carimbo de previsto invalidado durante uma entrega concorrente. A própria função registra essa corrida em `:2010`. |
| Invalidação de fechamento | Competência calculada pela empresa do objeto recebido (`fechamento.py:1976`, `:2057-2058`). | `derivado_em` invalidado na competência errada, sobrevivendo o carimbo da correta (`:2063-2069`). |
| Evento sem serialização | Objeto anterior no `nullcontext` (`fechamento.py:2249-2253`). | Recálculo de competência determinada por cadastro antigo. |
| Restauração de fechamento | FM travado, C/E sem trava correspondente durante consulta de exportação (`fechamento.py:1741-1751`). | Restauração de campos com decisão de publicação baseada em entrega ou empresa anterior. |

Esses efeitos são possibilidades decorrentes dos caminhos de código citados. Ocorrências reais, colaboradores afetados, dias e dinheiro exportado incorretamente [nao verificado].

## (c) Portas sem guarda

A ausência de guarda geral de ordem deve ser distinguida das guardas de estado, competência e propriedade.

- `reabrir_lote` executa UPDATE direto sobre o queryset recebido (`fechamento.py:1664-1666`).
- `alcance_celulas_geradas` e CF possuem filtros de origem, data e dono, sem `exigir_colaboradores_travados` no corpo (`cadastro_futuro.py:8-6

[truncado em 20000 de 26765 caracteres]

## 20/12 16:58 · sessao 3dcfeb849d7b · - · - · origem=Ronald (tmux)

Referências abaixo relativas a `app/chamados/management/commands/`, salvo indicação explícita.

| Porta | Ordem de travas | Atomic | Releitura | Efeitos | Guarda | Agente |
|---|---|---|---|---|---|---|
| `backfill_decisoes_pergunta` | Todos C `:247` → D → P `:261-264` → Decisão INSERT `app/chamados/models.py:5335` → retratação P `:365`, `app/chamados/services/fio.py:1845-1871` | `:240`, `:618` (anexo x₂) | Sim, empresa, horizonte, competência e mérito `:268-320`, silêncio `:329-350` | Acorda células `app/chamados/models.py:5354`, auditoria `:367-377` | `exigir_colaboradores_travados` no registro `app/chamados/models.py:5329` e veto `:286` | Pessoa, produção [nao verificado] |
| `backfill_fio_morto_e4b` | Entrega por Empresa `:473-474` → todos C `:327` → D → Ch `:338-339` → P por ato `:229` → Decisão `app/chamados/models.py:5335`. Fábrica `:232` e materialização `:235` podem escrever outras entidades, ordem completa [nao verificado] | `:467`, `:538` | Parcial, refresh C `:477`, empresa/competência `:496-522`, replanejamento `:523-536` | Push silenciado, arquivo reversão dentro do atomic `:467-486`, callbacks `:547-576`, rollback dry `:594-609` | Replanejamento fora D/Ch adquiridos `:343-350`; conferência de efeito/SQL `:547-565`; guarda pré-commit `:586-589`; exigir C no registro de decisão `app/chamados/models.py:5329` | Pessoa, produção [nao verificado] |
| `migrar_data_evento_dia_do_turno`, ida | Todos C → D → Ch destino → P `:397-400` → UPDATE P incluindo nova FK CelulaDia `app/chamados/services/fio.py:1369-1378,1105` | `:237,403`, `app/chamados/services/fio.py:1339` | Parcial. Relê P/dia `:413-415` e dia da origem quando existe `:430-435`, mas usa empresa do objeto da triagem `:149-150,326-328` | Arquivo reversão `:278-279`, O-OUTBOX da célula antiga `app/chamados/services/fio.py:1326,1380` | Veto grupo `:416`; dedup, episódio, conversa, resolvedora `app/chamados/services/fio.py:1346-1376` | Pessoa, produção [nao verificado] |
| `migrar_data_evento_dia_do_turno`, reversão | Todos C → D → Ch destino → P `:517-520`; reentrada `:529-530`; UPDATE P e FK CelulaDia pela mesma porta `:559-560` | `:512` | Sim, recarrega objeto/data `:525-543`; veto `:549-555` | O-OUTBOX e auditoria `app/chamados/services/fio.py:1380-1383` | Confere escrita original e data atual `:534-539`, veto `:550`, conferir FK esperada `:564`, rollback em falha `:568-569` | Pessoa, produção [nao verificado] |
| `medir_passivo_slot_celula` | Leitura, transação SQL READ ONLY `:182-184` | `:182` | Inaplicável | TSV `:225-234` | READ ONLY `:184` | Pessoa [nao verificado] |
| `medir_ramo_slot_celula` | Leitura, transação SQL READ ONLY `:264-266` | `:264` | Inaplicável | TSV `:282-285` | READ ONLY `:266` | Pessoa [nao verificado] |

O cadastro antigo pode influenciar o veto de competência na ida da migração, pois `ln['colab_obj'].empresa` é lida da fotografia inicial em `:149-150,326-328`. Para pergunta sem origem, o novo dia inicialmente escolhido também passa sem a comparação posterior com a batida de origem em `:430-435`. Alteração concorrente desses dados e ocorrência efetiva em produção [nao verificado].

A fábrica alcançada pelo E4B abre os ramos de Pauta cadastro e DP limbo exportado em `app/chamados/services/fabrica_da_celula.py:203-221`. A ordem do ContadorPauta permanece [nao verificado]. A materialização confirma releitura do escopo principal e irmãs sob C→D→Ch→P em `app/chamados/services/materializacao.py:2347-2368`. Demais travas de materialização e emissão [nao verificado].

A guarda de colaborador já existe nas linhas de decisão. Na porta de rechaveamento, o C é adquirido explicitamente em `app/chamados/services/fio.py:1343-1345`. A possibilidade de aplicar a guarda nesse ponto depende da confirmação de identidade dos donos sob trava.

Leitura parcial de cinco comandos atribuídos, `app/chamados/services/fio.py`, `materializacao.py`, `fabrica_da_celula.py` e `app/chamados/models.py`. Truncaram os trechos finais da materialização, a reabertura de credor e o trecho adicional do atomic `backfill_decisoes_pergunta.py:618`. Os serviços downstream de Pauta, emissão, folha/export e outbox ficaram [nao verificado]. No total, quatro comandos de leitura.

## 20/12 16:58 · sessao 426bf7fcbd17 · - · - · origem=Ronald (tmux)

Prefixos usados nas referências à tabela: `P=app/pautas/management/commands`, `S=app/pautas/services.py`, `M=app/pautas/models.py`, `R=app/chamados/reconciliador.py`.

| Porta | Ordem das entidades | Atomic | Releitura | Efeitos externos | Guarda | Ator |
|---|---|---|---|---|---|---|
| `lavrar_pautas --apply` | ContadorPauta `get_or_create` S:390–391 → `UPDATE` S:392–395 | Sem atomic abrangente no comando P/lavrar_pautas.py:23–52 | Não. Alvos pré-lidos P/lavrar_pautas.py:24–32 e contagens calculadas antes do UPDATE S:394–395 | stdout P/lavrar_pautas.py:38–40 | Sem guarda de Colaborador S:382–397 | Cron P/lavrar_pautas.py:1–8 |
| `pauta_dia_em_aberto` | INSERT Pauta S:203–208 → ContadorPauta S:390–395, repetido para filhas. FK pai M:101–102, momento físico [nao verificado] | Comando sem atomic abrangente P/pauta_dia_em_aberto.py:76–146. Atomic próprio do serviço [nao verificado] | Não. Empresa, passivo e dedup antes da escrita P/pauta_dia_em_aberto.py:96–119 | stdout :120–145, trilha S:209–210,407–411; on_commit [nao verificado] | Dedup :107–119, validações S:180–188 | Pessoa, deploy P/pauta_dia_em_aberto.py:7–12,67–74 |
| `pauta_folga_nao_definida_exportada` | Pauta INSERT S:203–208 → ContadorPauta S:390–395 → repete para filhas, FK pai M:101–102 | P/pauta_folga_nao_definida_exportada.py:133 | Não. Empresa/entregue :92–93, dias :104–105, nomes :112, dedup :125–131 | JSON reversão dentro da transação :137,142,149–155, trilha S:407–411; on_commit [nao verificado] | Juiz competência, predicado folga, dedup e validações S:180–188 | Pessoa P/pauta_folga_nao_definida_exportada.py:12–21,41–46 |
| `pauta_folga_nao_definida_exportada --reverter` | UPDATE Pauta S:317 → contador S:320,390–395 | S:303 | Não. Leitura e filtros P/pauta_folga_nao_definida_exportada.py:56–62, checagens S:311–316 pré-UPDATE | stdout P/pauta_folga_nao_definida_exportada.py:64, trilha S:319 | Autor, feito, cancelado S:311–316 | Pessoa P/pauta_folga_nao_definida_exportada.py:46–51 |
| `pauta_pago_x_devido_exportada --escrever` | Colaborador :202 via trava_na_ordem → FechamentoMensal SFU :205 → Pauta INSERT :216,220 via S:203 → ContadorPauta S:390–395, repete filhas; FK Pauta pai M:101–102 | P/pauta_pago_x_devido_exportada.py:198 | Parcial. Hash e dedup relidos :208–215, Colaborador/empresa/entregue/pago/devido pré-lidos :102–137 e âncora/filhas :163–172 | JSON :160 antes e :226 dentro; implementação :298–314, trilha S:407–411; on_commit [nao verificado] | Trava PD :202, hash :208–210, dedup :211–215 | Pessoa P/pauta_pago_x_devido_exportada.py:23–26,64–71 |
| `pauta_pago_x_devido_exportada --reverter` | UPDATE Pauta S:317 → contador S:320,390–395 | S:303 | Não. Pauta pré-lida :284–293, guardas S:311–316 antes do UPDATE | stdout P/pauta_pago_x_devido_exportada.py:295–296, trilha S:319 | Marca/schema :276–281, autor/feito/cancelado S:311–316 | Pessoa P/pauta_pago_x_devido_exportada.py:71–75 |
| `suporte_hasner --responder [--fechar]` | INSERT Pauta S:203–208 com FK pai M:101–102 → ContadorPauta S:390–395. Opcional fechamento em chamada separada P/suporte_hasner.py:136 → UPDATE Pauta S:270–271 → contador S:274,390–395 | Atomic de `escrever` [nao verificado]; marcar_feita S:255; comando sem atomic abrangente P/suporte_hasner.py:127–141 | Não. Pauta pré-lida :119–125, destino e âncora reaproveitados S:215–223, feito/lido pré-UPDATE S:267–271 | stdout P/suporte_hasner.py:139–141, trilha S:209,273,407–411 | Destino Hasner :122–125, texto :129, remetente S:180, destinatário S:263–266 | Pessoa P/suporte_hasner.py:41–50 |
| `suporte_hasner --feita` | UPDATE Pauta S:270–271 → contador S:274,390–395 | S:255 | Não. Pauta pré-lida P/suporte_hasner.py:119–125,145–147; feito/lido pré-UPDATE S:267–271 | stdout :150, trilha S:273 | Destinatário S:263–266 | Pessoa P/suporte_hasner.py:46 |
| `suporte_hasner --instalar` | Empresa ativa lida :75, cria Setor :79 via `app/colaboradores/services/estrutura.py:110`; FK Empresa/trava física [nao verificado]. Group add :91 | [nao verificado] | Não. Empresa escolhida antes da criação P/suporte_hasner.py:72–85 | stdout :92–94 | Existência de setor/empresa/grupo P/suporte_hasner.py:72–89 | Pessoa P/suporte_hasner.py:43,59–61 |
| `consumir_eventos_celula` | Advisory por schema conforme comentário `app/chamados/management/commands/consumir_eventos_celula.py:1–6`, entrada por `consumidor_exclusivo` :18–23 → serviço :31. Demais travas [nao verificado] | [nao verificado] | [nao verificado] | stdout :32–37; consumidor de outbox :1–6 | Exclusividade :19–22 | Cron a cada minuto :1 |
| `consumir_eventos_celula --semear` | Mesmo wrapper :18–23 → `semear_eventos_celula` :29; demais travas [nao verificado] | [nao verificado] | [nao verificado] | stdout :29 | Exclusividade :19–22 | Pessoa, semeadura única :14–15 |

**Inversões.** Pauta UPDATE → ContadorPauta em marcar_feita/cancelar (S:270–274,317–320) contra ContadorPauta → Pauta no E4B é candidato a inversão. O serviço S:367–376 documenta a obtenção antecipada da linha do contador pelo E4B. A identidade das linhas e a sobreposição em produção dependem da leitura dessa porta e de dados [nao verificado]. O risco de FK das filhas exige verificar o momento da trava efetiva da FK, M:101–102.

**Cadastro pré-lido.** `pauta_dia_em_aberto` pode gravar texto com dias/nomes/posto/classes obsoletos ou duplicar cabeça/filhas (P/pauta_dia_em_aberto.py:96–119,126–143; `app/ponto/services/dias_em_aberto.py:104–131`). Folga exportada pode registrar classificação/exportação/nomes/dias obsoletos e duplicar por dedup fora de atomic (P/pauta_folga_nao_definida_exportada.py:92–133). Pago x devido pode gravar âncora de empresa anterior, estado entregue ou devido envelhecido embora o hash do gravado permaneça intacto (P/pauta_pago_x_devido_exportada.py:102–137,163–172,198–215). Contador pode registrar contagens calculadas antes da trava do UPDATE (S:392–395). Cancelamento/fechamento trabalham com estado inicial e só refrescam os campos depois do UPDATE (S:263–275,311–321).

**Guarda.** A guarda de Colaborador caberia no trecho de `pauta_pago_x_devido_exportada` após trava_na_ordem do pk e dentro do atomic (:198–202). Em escrita genérica, contador, reversão, Hasner e pautas por competência, a âncora é textual e pode significar objetos diversos (M:30–41,83–87), sem necessariamente haver um colaborador determinado. Exigir a guarda aí alteraria a abrangência existente. Validações funcionais de cada porta estão na tabela. Não identifiquei `exigir_colaboradores_travados` nos corpos de escrita examinados S:176–321,382–397.

**Arquivos lidos.** Os cinco comandos de pautas e o comando `consumir_eventos_celula.py` foram integralmente lidos. `suporte_hasner --fila` só lê filas P/suporte_hasner.py:97–114. Serviços examinados S:42–105,176–326,357–424, M:1–102, `app/ponto/services/dias_em_aberto.py:104–145`, `app/escala/services/cadastro_realidade.py:492–570`, `app/ponto/services/fechamento.py:648–746`, `app/folha/export.py:668–712`.

**Lacunas.** A saída das leituras de `R:557–790,1260–1355,1426–1514,1540–1847`, `app/colaboradores/services/estrutura.py:104–130` e `app/ponto/portas/regen_exportada.py:59–95` ficou truncada. Atomic de `escrever` em S:175, implementação de trilha externa, SQL de FK e corpo posterior do cálculo de devido permanecem [nao verificado]. Quatro comandos utilizados.

## 20/12 16:58 · sessao 2214d2b66e11 · - · - · origem=Ronald (tmux)

Leitura parcial concluída em quatro comandos, com os resultados enviados para consolidação.

A ordem explícita verificada é Colaborador → Disputa → Chamado → Pergunta (`app/chamados/models.py:3304`, `:3315`, `:3331`, `:3338`).

Há decisões anteriores à trava em `arquivo.silenciar` e `contexto.renovar_contexto`, respectivamente em `app/chamados/services/arquivo.py:161-172` e `app/chamados/services/contexto.py:97-104`. A concorrência efetiva dessas portas em produção permanece [nao verificado].

## 20/12 16:57 · sessao 1625abbb71f5 · - · - · origem=Ronald (tmux)

Leitura da região final de `app/ponto/services/fechamento.py` concluída até a linha 2357. Evidências encaminhadas ao agente principal.

Achados centrais:

- O recálculo principal adquire Empresa → Colaborador somente nas competências pertencentes a `GUARDA_COMPETENCIA` (`fechamento.py:1106–1138`).
- O evento serializado adquire Empresa → Colaborador e relê o cadastro antes de decidir a competência; a batida segue protegida pelo callback pós-commit com captura de falhas (`fechamento.py:2249–2287`, `2322–2331`). [nao verificado]
- As invalidações de previsto e derivação apresentam corrida declarada com a primeira entrega do TXT (`fechamento.py:2010–2019`, `2041–2069`).
- A restauração trava apenas o fechamento mensal, embora consulte o cadastro relacionado para decidir a publicação do movimento exportado (`fechamento.py:1739–1751`).
- Inversão efetiva envolvendo os chamados ou Pauta e ocorrência simultânea em produção: [nao verificado].

## 20/12 16:56 · sessao 7df16084bbac · Q-VIVAS-LEITORES-SEM-JUIZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: refazer a medida da frota na j3b e certificar a volta | onde: app/chamados/services/janela_colab.py:74

## 1. Bloqueios 1 e 2 — curados

**Bloqueio 1.** O contraexemplo da reabertura administrativa está coberto.

- A reabertura do chamado pode ser recusada por premissa regularizada. Mesmo assim, o produtor cria a conversa sem destino explícito. `app/chamados/models.py:1452-1454`, `app/chamados/services/acoes_disputa.py:275-283`.
- A pergunta original mantém o chamado entre as candidatas de `q_vivas`. A conversa entra pelo container na segunda seleção e recebe a âncora de `chamado_que_lista`. `app/chamados/services/janela_colab.py:74-94`.
- O C6 encontra a conversa viva e conserva o chamado, inclusive quando o limite de correções foi esgotado. O selo percorre o produtor administrativo real. `app/chamados/tests/test_c1_janela_colab.py:230-269`.

Toda pergunta do cartão de um chamado encerrado candidato participa da triagem, inclusive as que estão fora de `q_vivas`. A eleição e o recorte da disputa para correção também são compartilhados. `app/chamados/services/fio.py:330-349`, `app/chamados/services/janela_colab.py:86-103`, `app/chamados/models.py:2704-2706`.

Há uma conservação adicional deliberada no teste: uma pergunta viva de disputa fechada pode preservar o chamado, embora o fio do colaborador carregue as disputas abertas. Isso merece ser contado na medida da frota. `app/chamados/tests/test_c1_janela_colab.py:139-149`, `app/chamados/services/fio.py:323-334`.

**Bloqueio 2.** Curado nos três elos.

- Em 20/12/2026, a pergunta de 21/10 ainda encontra falta dentro da janela viva.
- Em 20/01/2027, o mesmo carimbo absolve a pergunta pela saída da janela viva.
- A correção passa a estar disponível porque recebe janeiro nos três elos até C6.

O teste congela dezembro e exige o resultado de janeiro. `app/chamados/juizes.py:649-687,783-798`, `app/chamados/services/janela_colab.py:103`, `app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:226-237`, `app/chamados/tests/test_c1_janela_colab.py:305-335`.

## 2. Bloqueio 3 — incompatibilidade da carga confirmada

Considere uma conversa sem resposta, nascida em 20/11, cuja competência foi posteriormente trancada, sem toque administrativo naquele dia.

| Julgamento | Resultado | Fundamento |
|---|---|---|
| Conversa pelo C6 avulso | Viva | `app/chamados/juizes.py:346-350,1111-1114,1678-1679` |
| Conversa pelo C6 com a carga | Morta | `app/chamados/services/carga_pergunta_viva.py:143-144`, `app/chamados/juizes.py:1605-1606` |
| Pergunta de fato daquele dia | Morta nas duas formas | `app/chamados/juizes.py:1092-1114`, `app/chamados/services/carga_pergunta_viva.py:143-144` |

O produtor grava precisamente o dia civil na conversa. O selo E1 existente confirma a distinção entre conversa e fato. `app/chamados/models.py:3443-3452`, `app/chamados/tests/test_e1_v9.py:421-432`.

**A incompatibilidade específica ainda não atinge os dois leitores de produção citados.**

| Leitor | Guarda existente |
|---|---|
| Calendário | Obtém as candidatas exclusivamente de `carga._perg`. `app/colaboradores/services/calendario.py:198-211` |
| Tarefa do dia | Constrói `_perg` com `conversa=False`. Tanto `candidatas` quanto `app` derivam desse conjunto. `app/chamados/services/tarefa_do_dia.py:576-585,643-684` |

Consequentemente, um erro atual nesses dois leitores causado pela tranca da conversa não foi demonstrado. Ocorrência de outras divergências entre julgamento carregado e avulso [nao verificado].

## 3. Custo — FILA 1

A parada D5 procede. Ela autoriza entregar D1 a D3 quando incorporar a carga exigiria alterar o resultado do juiz. `x_3_brief.md:24-26`.

### Consultas

Estimativa estática, com empresa carregada, uma competência destrancada e uma avaliação do queryset final.

| Caso | Consultas |
|---|---:|
| Sem candidata | 2 |
| Candidatas somente não encerradas | 2 |
| Encerrados que resolvem a triagem no degrau barato de vida | 5 |
| Encerrados mortos que exigem também eleição pelo destino | 7 |

Fundamento em `app/chamados/services/janela_colab.py:63-105`, `app/chamados/services/fio.py:137-182`, `app/chamados/juizes.py:1126-1151,1308-1332`.

O custo adicional por pergunta aparece quando falta resposta, falta veredito conclusivo da célula e o dia permanece dentro da janela viva, como no caso da entrada pendente do teste temporal. `app/chamados/tests/test_c1_janela_colab.py:312-327`, `app/chamados/juizes.py:1666-1674`.

- Quatro consultas adicionais num caso simples sem vínculo e sem histórico de batidas, considerando a célula da pergunta já carregada: ausência, célula para o vínculo, candidatos a vínculo e batidas. `app/escala/servico_jornada.py:41-66,349-365,401-405`, `app/ponto/turnos.py:3158-3193`.
- Com vínculo gerador diurno e histórico alcançado, o caminho comum passa por cinco consultas: ausência, vínculo pela célula, batidas, células do histórico e vínculos do histórico. `app/escala/servico_jornada.py:46-63,349-365,401-405`, `app/ponto/turnos.py:3158-3217`.
- A materialização pode repetir a classificação da falta e alcançar consultas adicionais de testemunhas. `app/chamados/juizes.py:789-798,806-831,883-891`.

A quantidade efetiva por pergunta na frota j3b [nao verificado].

A main já pagava esse tipo de custo na mesma tela. A API executava `consulta_do_app`, que consulta C6 por pergunta, e carregava os cartões separadamente. O PWA também consulta vida e disponibilidade de correção durante a montagem dos cartões. As novas instâncias carregadas pelo seletor não compartilham o memo por instância desses leitores. `app/api/views.py:989-1005,1151`, `app/chamados/services/pergunta_no_app.py:53-79`, `app/chamados/services/fio.py:539-541,601-602`, `app/chamados/juizes.py:956-977`.

**Juízo pelo PRINCÍPIO.** A frase aplicável é:

> Satisfeitos os demais portoes, a obra pousa com a lista do que falta.

`CLAUDE.md:170-171`.

O custo residual fica em FILA pela autorização expressa de D5. Dinheiro errado, alteração de competência exportada ou corrupção de dados provocados por esse custo [nao verificado]. `CLAUDE.md:162-171`, `x_3_brief.md:24-26`.

## 4. Portas do colaborador

| Ação | Veredito |
|---|---|
| Responder ou alterar resposta viva | Preservada dentro do universo da base, inclusive conversa pelo container. `app/chamados/services/janela_colab.py:86-94` |
| Responder pergunta morta | As portas já recusavam pelo C6. `app/chamados/views.py:1280-1287`, `app/api/views.py:2568-2575` |
| Solicitar correção e reabrir questionário | Preservada pelo mesmo juiz do cartão, eleição e limite de duas correções. `app/chamados/models.py:2700-2706,2775-2780` |
| Declarar horário ou não trabalho | Preservada nos estados `aberto` e `em_analise`, conservados entre as candidatas. `app/templates/chamados/partials/_card_atendimento.html:215-231,408-425` |
| Mensagem tardia | A porta continua acessível pelo detalhe do resolvido e pelo POST existente. `app/templates/chamados/detalhe_local.html:374-416`, `app/chamados/views.py:1087-1096` |
| Aceitar escala ou agenda | Ambas as portas já recusam `ENCERRADOS`. `app/chamados/services/acoes_chamado.py:89-94,132-137` |
| Anexar comprovante | O produtor normal conserva o chamado enquanto a ausência está aberta. `app/ponto/services/ausencia.py:986-1005,1014-1024` |

**Ressalva a incluir na medida da frota.** Um `ausencia_colab` encerrado, candidato, com ausência ainda aberta e sem documento, perderia o formulário do cartão se saísse da lista. A autorização de anexar depende do estado da ausência. A existência desse cruzamento na produção [nao verificado]. `app/templates/chamados/partials/_card_atendimento.html:67-74`, `app/api/views.py:1026-1040,3041-3047`.

Nenhuma perda de ação produzida pela j3b ficou demonstrada nos caminhos examinados.

## 5. Compatibilidade de `hoje`

Os chamadores anteriores conservam a chamada sem data explícita.

- Disponibilidade no cartão e na porta de reabertura. `app/chamados/services/fio.py:255-257`, `app/chamados/models.py:2725-2728`.
- Relatório, detalhe e montagem do fio. `app/chamados/relatorios_disputa.py:28`, `app/chamados/views.py:236`, `app/chamados/services/fio.py:602`.

`hoje=None` chega ao C6 com a semântica anterior, que resolve a data local quando precisa dela. O seletor fixa sua própria data uma vez e a compartilha entre vida e correção. `app/chamados/juizes.py:658-662,1719-1720`, `app/chamados/services/janela_colab.py:63,94,103`.

## 6. Eleição dentro do contexto da tranca

Confere. A eleição consulta disputas abertas, priorizando a própria do container e depois a aberta da pergunta de maior PK pelo destino. A propriedade `aberta` lê `fechada_em`. O contexto de tranca do C6 não interfere nessa eleição. `app/chamados/services/fio.py:137-182,260-276`, `app/chamados/models.py:2079-2080`.

O token de `TRANCA_DA_CONSULTA` é restaurado no `finally`, inclusive se a preparação, a eleição ou a correção levantar exceção. `app/chamados/juizes.py:1325-1332`.

Uma leitura concorrente durante alterações de estado em produção [nao verificado].

## 7. RED, mutantes e relógio

Os dezesseis mutantes aparecem vermelhos no placar fornecido. As mordidas abaixo conferem por inspeção das trocas propostas. `x_4_placar.txt:4-19`.

| Mutante | Mordida esperada em `test_c1_janela_colab.py` |
|---|---|
| M1 | Excluir encerrado morto, linha 133 |
| M2 | Preservar viva, linha 147 |
| M3 | Preservar aberto, linha 156 |
| M4 | Preservar corrigível, linha 169 |
| M5 | Respeitar limite, linha 172 |
| M6 | Dispensar C6 na janela, linha 194 |
| M7 | Igualdade de consultas, linha 228 |
| M8 | Entregar `hoje` ao C6, linha 149 |
| M9 | Eleição da própria aberta, linha 176 |
| M10 | Carregar pergunta validada adicional, linha 186 |
| M11 | Conversa ancorada preserva chamado, linha 266 |
| M12 | Conversa morta deixa sair, linha 289 |
| M13 | Correção recebe janeiro, linha 333 |
| M14 | Correção recebe janeiro, linha 333 |
| M15 | Correção recebe janeiro, linha 333 |
| M16 | Conversa isolada não amplia candidatas, linha 303 |

### FILA 2 — certificação dos REDs e da volta

- **RED main.** A exclusão do encerrado morto deve falhar pela seleção generosa da base. A prova da correção temporal tem um erro registrado, compatível com a assinatura antiga que não aceita `hoje=` na linha 335. O traceback efetivo [nao verificado]. `x_1_diff.patch`, `x_4_placar.txt:2`, `app/chamados/tests/test_c1_janela_colab.py:133,335`.
- **REDJ2.** Os dois testes que distinguem esta volta falham pelos nomes esperados. As mordidas são a inclusão da conversa na linha 266 e a correção em janeiro na linha 333. `x_4_placar.txt:3`, `app/chamados/tests/test_c1_janela_colab.py:266,333`.
- As trocas efetivamente executadas dos mutantes e as linhas exatas das falhas [nao verificado].

A j3 teve 21.088 testes com um vermelho, Ruff zero. A j3b teve 17 testes dirigidos verdes. `x_5_volta.txt:1-3`. [nao verificado]

A suíte completa verde no hash j3b [nao verificado]. Continua sendo condição do pouso pelo `CLAUDE.md:172`. [nao verificado]

### FILA 3 — alcance do selo estático do relógio

Os quatro testes acrescentados na j3 congelam o relógio. Os demais testes novos de vida passam `HOJE`, e os casos baratos de correção encerram o julgamento antes dos degraus temporais. `app/chamados/tests/test_c1_janela_colab.py:126-228,261-335`, `app/chamados/juizes.py:1619-1631`.

A retirada do arquivo da lista de exceções satisfaz mecanicamente o selo, pois seu scanner considera a presença de qualquer `freeze_time` suficiente para dispensar o arquivo inteiro. `app/core/tests/test_selo_teste_sem_relogio.py:28-35,72-74`.

Os testes antigos das linhas 58-81 continuam lendo o relógio real. Por exemplo, criar o chamado imediatamente antes da virada da competência e consultar a lista imediatamente depois pode mudar a asserção da linha 64. Essa fragilidade é anterior à j3b. `app/chamados/tests/test_c1_janela_colab.py:58-81`.

## 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza C6, `ENCERRADOS`, âncora e eleição existentes. `app/chamados/services/janela_colab.py:56-60,79-103` |
| Derivação paralela | A âncora e a eleição são delegadas às autoridades existentes. `app/chamados/services/janela_colab.py:92,98-103` |
| Import circular | Imports novos dentro da função, como o import reverso existente. `app/chamados/services/janela_colab.py:54-61`, `app/chamados/services/fio.py:460-462` |
| Selo sem mordida | O teste de consultas morde a retirada do prefetch. A prova dos degraus caros ficou pendente pela D5, FILA 1. `app/chamados/tests/test_c1_janela_colab.py:196-228`, `x_4_placar.txt:10` |
| Órfão | Os métodos modificados possuem chamadores efetivos. A perda de porta da j2 foi curada. `app/chamados/services/janela_colab.py:94-103`, `app/chamados/services/fio.py:257,602` |
| Texto excedendo o código | Corrigida a identificação dos leitores. `api_disputa_perguntas` efetivamente lê `consulta_do_app`. `app/chamados/services/janela_colab.py:7-13`, `app/api/views.py:2454-2463` |

## 9. FILA 4 — medida da frota anterior à j3b

Os números precisam ser reconciliados.

| Medida | Quantidade |
|---|---:|
| Chamados identificados inicialmente | 774 |
| Encerrados entre esses chamados | 558 |
| Demais estados | 216 |
| Retirados na j1 | 613 |
| Diferença mínima a explicar | 55 |

`x_7_alcance.md`, seção A, `x_8_impacto.txt:1-2`.

Se o universo e a fotografia forem os mesmos, 613 retiradas são incompatíveis com o máximo inicial de 558 encerrados. A identificação dos conjuntos e a igualdade das fotografias [nao verificado].

**Refazer antes do pouso, sobre a mesma fotografia e o mesmo `hoje`, comparando main e j3b.** Contar: [nao verificado]

1. Chamados e colaboradores por estado, candidatas com destino explícito e IDs que entram ou saem. `app/chamados/services/janela_colab.py:63-82`.
2. Encerrados conservados por C6, incluindo os preservados exclusivamente pela conversa do container e os de disputa fechada. `app/chamados/services/janela_colab.py:86-94`.
3. Encerrados conservados por correção e respectiva disputa eleita. `app/chamados/services/janela_colab.py:95-103`.
4. Nos retirados, possíveis ações restantes, incluindo o cruzamento de ausência aberta sem documento. `app/chamados/models.py:2700-2706`, `app/api/views.py:1034-1040`.
5. Consultas e latência p50, p95 e máximo, tanto do seletor como das quatro portas completas. Contar separadamente as perguntas que atingem falta e materialização. `app/api/views.py:989-1005`, `app/chamados/services/fio.py:462-473`, `app/chamados/views.py:233-240`, `app/chamados/views_arquivar.py:207-220`, `app/chamados/juizes.py:1666-1687`.

O custo reportado da j1 já mostra p95 de 20 para 111 ms e de 2 para 20 consultas, inclusive colaboradores cuja lista permaneceu do mesmo tamanho. `x_8_impacto.txt:3-5`. O custo correspondente da j3b [nao verificado].

**Veredito:** cura funcional de D1 a D3 confirmada. D5 justifica a parada da integração da carga. Restam as quatro filas descritas, com nova medida da frota e certificação da suíte antes do pouso. `app/chamados/services/janela_colab.py:74-105`, `x_3_brief.md:21-26`, `CLAUDE.md:162-174`.

Correspondência Git do hash da cópia [nao verificado]. A verificação foi realizada somente por leitura.

## 20/12 16:56 · sessao 0fb8bb703bbb · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar a inversão Justificativa × Colaborador e conferir as cascatas de CelulaDia | onde: app/ponto/services/regularizacao.py:87–116 e app/ponto/services/justificativa.py:71–132

## MAPA-TRAVAS — chamados e API

**Resultado parcial da LEITURA.** Existe uma ordem explícita para as quatro entidades do atendimento. As portas examinadas também alcançam outras ordens de aquisição, inclusive uma inversão entre duas portas da API. A existência de uma ordem global abrangendo todas as entidades permanece [nao verificado].

### Referências comuns à tabela

| Entidade | Aquisição identificada |
|---|---|
| Colaborador (C) | `select_for_update(no_key=True)`, por PK crescente. `app/chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, por PK crescente. `app/chamados/models.py:3313–3316` |
| ChamadoColaborador (Ch) | `select_for_update`, por PK crescente. `app/chamados/models.py:3329–3332` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, por PK crescente. `app/chamados/models.py:3336–3339` |
| Empresa | `select_for_update(no_key=True)`. `app/folha/export.py:611–618` |
| Guarda de C | `exigir_colaboradores_travados` confere o registro da transação corrente e levanta exceção se faltar algum dono. `app/chamados/services/trava_do_colaborador.py:92–100` |
| Releitura de C | `donos_relidos_sob_a_trava` exige a guarda e consulta Colaborador com Empresa. `app/chamados/services/trava_do_colaborador.py:103–123,135–151` |

Nas sequências abaixo, C, D, Ch e P remetem às aquisições acima. A abreviatura FK identifica a relação declarada pelo modelo. O instante efetivo de aquisição das travas implícitas dessas FKs depende das constraints instaladas no banco [nao verificado].

## 1. Tabela das portas de chamados

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `abrir_chamado` (`app/chamados/views.py:147`) | C → INSERT Ch. FK para C e CelulaDia, `models.py:52,64,1164,1196`. Ramo DP também trava C em `services/abertura.py:166` | `models.py:1156`; ramo DP `services/abertura.py:159` | Parcial. Situação relida pela recusa de nascimento. Empresa e Posto usados no contexto da instância recebida, `services/abertura.py:61–62,190–192` | Push e GLPI depois do nascimento local, `services/abertura.py:71–118,209–211` | `recusa_nascimento`, `services/trilha_reabertura.py:8–26` | Pessoa |
| `adicionar_followup` (`views.py:304`) | Escrita no GLPI, `views.py:333–334` | [nao verificado] | Não. Autorização consultada em `views.py:315–320` | Chamada direta ao GLPI, `views.py:333–334` | Autorização da view, `views.py:311–320` | Pessoa |
| `detalhe_chamado_local` (`views.py:389`) | Despacha validação, recusa, correção, regularização, declaração e ações de chamado, `views.py:458–560`. Na validação, C → D → Ch → P, `services/materializacao.py:2353–2354` | `services/validacao.py:756` para validação. Demais ramos [nao verificado] | Parcial. Validação relê pergunta e resposta, `services/validacao.py:760–804` | Mensal agendado, `services/validacao.py:818–825`. Demais efeitos [nao verificado] | Guarda de C na decisão, `models.py:5329` | Pessoa |
| `fio_colaborador` (`views.py:694`) | Despacho para `processar_post_fio`, `views.py:704`. Aquisições de C e C → Ch identificadas em `services/fio.py:874,1045`. Sequência por ramo [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `modal_fio_colaborador` (`views.py:907`) | Mesmo despacho `processar_post_fio`, `views.py:991`; demais ramos [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `abrir_chamado_rapido` (`views.py:999`) | Abertura e nota, `views.py:1024–1026`. Caminho completo [nao verificado] | [nao verificado] | [nao verificado] | Push, `views.py:1029`; momento [nao verificado] | [nao verificado] | Pessoa | [nao verificado]
| `atribuir_chamado` (`views.py:1049`) | C → Ch → UPDATE responsável, `services/vinculos.py:131–135`, `models.py:529–540` | `services/vinculos.py:131` | Não. Compara o responsável anterior antes do atomic, `services/vinculos.py:129` | Nota chamada pela view, `views.py:1059`; sequência restante [nao verificado] | Trava de campo `models.py:540`; recusa de área `views.py:1055` | Pessoa |
| `responder_chamado_colaborador` (`views.py:1082`) | Followup e ramos de declaração de hora/ausência, `views.py:1106,1130,1144`. Cascata [nao verificado] | [nao verificado] | [nao verificado] | Push, `views.py:1111,1135,1147`; momento [nao verificado] | [nao verificado] | Pessoa | [nao verificado]
| `marcar_lido_colaborador` (`views.py:1169`) | UPDATE Followup, `services/nota.py:126–133`; chamada candidata `views.py:1175` | UPDATE próprio | Não. Predicado de nota ainda não lida no UPDATE, `services/nota.py:132` | [nao verificado] | Idempotência pelo predicado do UPDATE | Pessoa |
| `marcar_lidos_colaborador` (`views.py:1180`) | UPDATE Followup, `services/nota.py:126–133`; chamada candidata `views.py:1190` | UPDATE próprio | Não. Predicado de nota ainda não lida | [nao verificado] | Predicado `services/nota.py:132` | Pessoa |
| `responder_pergunta_disputa` (`views.py:1269`) | C → Ch (pai e destino) → escrita de P/DecisaoPergunta, `services/disputa_emissao.py:1657–1670`, `models.py:5329–5335`. Materialização posterior [nao verificado] | `services/disputa_emissao.py:1654` | Sim para situação, pergunta, tipo e opções. `services/disputa_emissao.py:1658–1690` | Cascata de materialização [nao verificado] | `exigir_colaboradores_travados`, `dono_desligado_sob_trava`, `services/disputa_emissao.py:1658,1671` | Pessoa |
| `conferir_data_pergunta` (`views.py:1328`) | C → UPDATE P, `services/validacao.py:1101,1115` | `services/validacao.py:1100` | Parcial. Relê P e divergência da data, `services/validacao.py:1102–1112` | Auditoria dentro do atomic, `services/validacao.py:1116–1121` | Encerramento por desligamento e divergência, `services/validacao.py:1105–1112` | Pessoa |
| `solicitar_correcao_disputa` (`views.py:1357`) | Serviço/modelo de reabertura não seguido integralmente [nao verificado] | [nao verificado] | [nao verificado] | Push e nota, `views.py:1397,1408` | [nao verificado] | Pessoa | [nao verificado]
| `reabrir_disputa_supervisao` (`views.py:1419`) | C → D → Ch, `services/acoes_disputa.py:111`; depois reabertura de perguntas, `views.py:1484`, `services/disputa_emissao.py:1851–1852` | `views.py:1475` | Parcial. Relê disputa eleita, dono e quantidade de respostas, `services/acoes_disputa.py:112–117`, `views.py:1479–1484` | Nota e push depois do atomic, `views.py:1503–1518`. Ramo de recobrança chamado dentro dele, `views.py:1492–1494` | Conferência de disputa anunciada e conjunto corrigível. Exigência de C na reabertura | Pessoa |
| `ir_para_ausencia` (`views.py:1560`) | Possível escrita de nota, `views.py:1581`; restante [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `arquivar_chamado` (`views_arquivar.py:26`) | Em autocommit, UPDATE Ch → INSERT Followup, `services/arquivo.py:170–173`, `models.py:538–540`, `services/nota.py:103` | Sem atomic explícito abrangendo a operação na view, `views_arquivar.py:26–50` | Não. Usa Ch recebido, `services/arquivo.py:161–172` | Trilha e nota, `services/arquivo.py:173`, `views_arquivar.py:46–49` | Recusa de área e idempotência. Trava C condicional a atomic | Pessoa |
| `desarquivar_chamado` (`views_arquivar.py:56`) | C de todo o fecho → D → Ch → P, `services/disputa_emissao.py:1114–1129`; UPDATE Ch, `services/arquivo.py:209–210` | `views_arquivar.py:54` | Sim para dono e situação, `models.py:1565–1567` | Nota dentro do atomic, `views_arquivar.py:99–100` | `donos_relidos_sob_a_trava`, conferência de crescimento do fecho | Pessoa |
| `arquivar_lote` (`views_arquivar.py:105`) | **C1 → Ch1 → C2 → Ch2 → ...** quando alcança colaboradores diferentes. Travas por item, `views_arquivar.py:146–159`, `services/arquivo.py:170`, `models.py:540` | Um atomic para todo o lote, `views_arquivar.py:146` | Não para eleição do verbo e filtros iniciais, calculados antes, `views_arquivar.py:127–139` | Trilha dentro do atomic, `services/arquivo.py:173` | Permissão por chamado, `views_arquivar.py:149`; ausência de conferência do conjunto de donos no topo | Pessoa |
| `cobrar_chamado` (`views_cobrar.py:24`) | INSERT Followup, FK Ch, `services/nota.py:103–107`, `models.py:1894`; possível limpeza de token C pelo caminho FCM, `fcm_utils.py:30–42` | Savepoint da nota quando há chave, `services/nota.py:106` | Não. Consulta cobrança anterior antes do envio, `views_cobrar.py:34–44` | Push direto antes da nota, `views_cobrar.py:44–56` | Throttle por consulta, `views_cobrar.py:36–43` | Pessoa |
| `cobrar_massa` (`views_cobrar.py:61`) | Por item, mesmo caminho de push e Followup, `views_cobrar.py:116–133` | Atomic da nota, `services/nota.py:106` | Não. Monta seleção antes dos envios, `views_cobrar.py:77–97` | Push direto, `views_cobrar.py:123–129` | Área, folha e throttle, `views_cobrar.py:91–97,117–121` | Pessoa |
| `cobrar_dia_view` (`views_cobrar.py:326`) | Delega a `cobrar_dia`, `views_cobrar.py:332`, `services/cobrar_dia.py:16`; travas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `validar_inline` (`views_cobrar.py:145`) | C → D → Ch → P, `views_cobrar.py:218`, `services/materializacao.py:2353–2354` | Por pergunta, `views_cobrar.py:214` | Parcial. Reexecuta seleção da disputa e da pergunta; validação relê P, `views_cobrar.py:222–223`, `services/validacao.py:760` | Mensal agendado, `services/validacao.py:818–825` | Conferência de disputa/cartão e C na decisão, `models.py:5329` | Pessoa |
| `validar_lote` (`views_cobrar.py:250`) | C → D → Ch → P por item, `services/validacao.py:1199,1208`, `services/materializacao.py:2353–2354` | Por item, `services/validacao.py:1196` | Parcial. Relê resposta validada e classe A, `services/validacao.py:1200–1207` | Mensal agendado, `services/validacao.py:818–825` | Guarda da classe A e registro de C | Pessoa |
| `validar_lote_tela` (`views_cobrar.py:396`) | Mesmo serviço `validar_lote_classe_a`, `views_cobrar.py:403` | `services/validacao.py:1196` | Parcial, `services/validacao.py:1200–1207` | Mesmo caminho da validação, `services/validacao.py:818–825` | Mesma guarda do lote | Pessoa |
| `encerrar_disputa_admin` (`views_disputa_admin.py:63`) | Chama `admin_encerra`, `views_disputa_admin.py:77`, `models.py:2410`; aquisição completa [nao verificado] | [nao verificado] | [nao verificado] | Auditoria após retorno, `views_disputa_admin.py:88–100` | Admin e `RecusaDaPorta`, `views_disputa_admin.py:64,78` | Pessoa |
| `regularizacao_criar` (`views_regularizacao.py:42`) | C → INSERT Ch → INSERT RegularizacaoExterna, `services/regularizacao_ext.py:321,240,252`. FKs C e Ch, `models.py:5473,5493` | `services/regularizacao_ext.py:320,239` | Parcial. Situação e dedup relidos; nome vem do objeto recebido, `services/regularizacao_ext.py:322–327,246–247` | [nao verificado] | `recusa_nascimento` | Pessoa |
| `regularizacao_add_item` (`views_regularizacao.py:78`) | `get_or_create` de RegularizacaoItemBatida, `services/regularizacao_ext.py:337–339`, FK regularização e batidas, `models.py:5524,5534,5538,5547` | Atomic interno do nascimento [nao verificado] | Não no serviço, `services/regularizacao_ext.py:334–340` | [nao verificado] | Dedup pelo `get_or_create` | Pessoa |
| `regularizacao_del_item` (`views_regularizacao.py:141`) | DELETE item, `services/regularizacao_ext.py:347` | [nao verificado] | Não no serviço, `services/regularizacao_ext.py:343–348` | [nao verificado] | Teste de PK | Pessoa |
| `regularizacao_enviar` (`views_regularizacao.py:158`) | UPDATE RegularizacaoExterna, se necessário, `services/regularizacao_ext.py:353–355` | Sem atomic explícito no serviço | Não. Status da instância recebida | Push chamado em `views_regularizacao.py:174,181` | Comparação de status | Pessoa |
| `regularizacao_colab_responder` (`views_regularizacao.py:192`) | Confirmação: UPDATE RegularizacaoExterna; depois C do fecho → D → Ch → P → batidas/itens → UPDATE regularização, `services/regularizacao_ext.py:364–368,104–127,192–209`. Recusa: UPDATE regularização → Followup, `services/regularizacao_ext.py:268–277` | Materialização `services/regularizacao_ext.py:104`; confirmação anterior | Parcial. Disputa aberta relida; status inicial da regularização recebido da borda | Nota e transição dentro da materialização, `services/regularizacao_ext.py:205–209`; push da view `views_regularizacao.py:212` | Conferência do conjunto de donos e disputa aberta, `services/regularizacao_ext.py:111–125` | Pessoa |

## 2. Tabela das portas da API

`app/api/urls.py:59–106` e `app/api/urls_core.py:8–19` declaram dois conjuntos de rotas. A configuração efetivamente utilizada em produção permanece [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `views.api_bater_ponto` (`app/api/views.py:394`) | INSERT Batida, `app/ponto/registro_batida.py:223`. Signal alcança cartório, `app/ponto/signals.py:168–171`. Cartório toma Empresa → C ou adia a lavra condicionada, `cartorio.py:1064–1102,2444–2470`. Depois, chamados e disputas em C → D → Ch, `views.py:709,756–759`, `disputa_emissao.py:704–715`. Foto opcional C → Batida, `registro_batida.py:347–348` | Atomic dos atos posteriores. Mensal `fechamento.py:2322` | Parcial. Mensal relê Empresa/C, `fechamento.py:2324–2328`; anomalia vem das leituras da API, `views.py:700–717` | Mensal por `on_commit`, `fechamento.py:2282–2284`; emissão chama push dentro do atomic, `disputa_emissao.py:718,779–782` | Dedup e colisão na gravação, `registro_batida.py:186–220`. Guarda de nascimento nos chamados | Pessoa |
| `views_core.api_bater_ponto` (`app/api/views_core.py:378`) | Mesmo núcleo `registrar_batida`, `views_core.py:648`; emissão `views_core.py:698,745–748`; foto `views_core.py:752–754`. Sequência adicional de entrada sincronizada `views_core.py:772` [nao verificado] | Mesmos serviços acima | Parcial, pelos mesmos serviços | Mesmo agendamento mensal, `registro_batida.py:267–277`, `fechamento.py:2284` | Mesmas guardas do núcleo | Pessoa |
| `views.api_upload_foto` (`views.py:828`) | C → Batida → UPDATE, atomic separado. Depois FotoBatida `update_or_create`. Depois C → decisão automática; C → D → Ch → P na validação. `registro_batida.py:346–380,464–468`, `api/foto_recebida.py:75–96` | `registro_batida.py:346`; `api/foto_recebida.py:75,92`; `validacao.py:756` | Sim para seleção da foto/pergunta nas duas transações, `api/foto_recebida.py:64–77,93–95` | Arquivo da selfie gravado pelo save dentro do atomic. Materialização e fechamento posterior, `api/foto_recebida.py:121–132` | Releitura da seleção, guarda da validação | Pessoa |
| `views_core.api_upload_foto` (`views_core.py:807`) | Mesmo caminho, `views_core.py:819,828–830` | Mesmos atomics da porta anterior | Sim para seleção, `api/foto_recebida.py:64–95` | Mesmos efeitos | Mesmas guardas | Pessoa |
| `views.api_chamados_v2` (`views.py:954`) | Caminho de nota/resposta, `views.py:971,1015,1054`. Travas completas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_abrir_chamado` (`views.py:2042`) | C → INSERT Ch → INSERT Followup, `models.py:1164,1196`, `views.py:2105–2106` | `models.py:1156`; nota conforme `services/nota.py:103–107` | Parcial. Situação relida pelo nascimento; Empresa usada posteriormente no push vem de `colab`, `views.py:2113` | Push após retorno da criação, `views.py:2108–2120` | `recusa_nascimento`, `models.py:1165` | Pessoa |
| `views.api_ausencias` (`views.py:1657`) | Empresa → C → Ausencia existente/INSERT nova, `ausencia.py:115–125,499–509,541,732`. Signal de Ausencia alcança cartório, `ponto/signals.py:179–183`. Depois, outro ato C → Ch, `views.py:1827`, `ausencia.py:986`, `models.py:998–1001` | `ausencia.py:499`; anexo complementar `ausencia.py:376`; nascimento do chamado `models.py:998` | Parcial. Empresa escolhida da instância recebida, `ausencia.py:503`; fato de ausência consultado sob trava, `ausencia.py:541–550` | Storage dentro do ato com limpeza em falha, `ausencia.py:510–514,714–735`. Push DP depois do chamado, `ausencia.py:1007–1010` | Sobreposição, dedup e admissão. Usa registro de C/Empresa para evitar inversão | Pessoa |
| `views.api_ausencia_documento` (`views.py:3023`) | Empresa → C → Ausencia → UPDATE documento/estado, `ausencia.py:135–140,376–377,1223–1236`. Depois escreve contexto, texto e nota Ch, `views.py:3086–3097` | `ausencia.py:376` | Parcial. Relê ausência e status sob trava, `ausencia.py:140,1224`; Empresa inicial vem da instância, `ausencia.py:136` | Storage no atomic, `ausencia.py:1229–1230`; atualização do chamado depois do anexo | Guarda de ausência aberta e vedação de férias derivadas | Pessoa |
| `views.api_justificativas` (`views.py:1914`) | **C → D → Ch → Justificativa** existente com `select_for_update`, ou INSERT, `justificativa.py:72,132,168`. Depois vincula Ch à justificativa, `justificativa.py:178–183` | `justificativa.py:71` | Parcial. Relê situação pelo nascimento e elegibilidade do turno/cobrança, `justificativa.py:73–91`; Justificativa pendente sob lock | [nao verificado] | `recusa_nascimento`; guardas de origem e entrada, `justificativa.py:139–153` | Pessoa |
| `views.api_regularizar_turno` (`views.py:2783`) | **Justificativa INSERT/UPDATE → Empresa → C → Ausencia**, no ramo com dias intermediários. `regularizacao.py:87–116`, `ausencia.py:115–125,503,541`. Depois chamados em análise, `regularizacao.py:134–139`. Cascata de signals anterior à ausência pode adquirir travas adicionais [nao verificado] | `regularizacao.py:87` abrangendo o ato | Não para eleição do turno órfão, `regularizacao.py:52–66` | Nota e auditoria dentro do atomic, `regularizacao.py:136–152` | Validação anterior à transação; guardas das ausências delegadas | Pessoa |
| `views_core.api_regularizar_turno` (`views_core.py:1118`) | Mesmo candidato a caminho inverso pelo serviço importado em `views_core.py:1134`; chamada integral [nao verificado] | Serviço `regularizacao.py:87` | [nao verificado] para a borda | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_disputa_responder` (`views.py:2540`) | C → Ch → escrita P/DecisaoPergunta no núcleo de resposta, `disputa_emissao.py:1654–1670`, `models.py:5329–5335` | `disputa_emissao.py:1654` | Sim para pergunta, situação, tipo e opções, `disputa_emissao.py:1661–1690` | Materialização e demais efeitos [nao verificado] | `_exigir`, guarda de vitalidade e de desligamento | Pessoa |
| `views.api_solicitar_correcao_disputa` (`views.py:2628`) | Modelo de disputa chamado pela borda. Caminho completo [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_regularizacao_responder` (`views.py:2943`) | Importa confirmação/materialização e recusa, `views.py:2946–2947`, caminho descrito na regularização web, `regularizacao_ext.py:265–278,359–368,104–209` | Materializador `regularizacao_ext.py:104` | Parcial | [nao verificado] para efeitos específicos da API | Conferência de donos e disputa aberta no materializador | Pessoa |
| `views_core.api_regularizacao_responder` (`views_core.py:1278`) | Mesmo serviço `confirmar_e_materializar`, `views_core.py:1282` | `regularizacao_ext.py:104` | Parcial | [nao verificado] | Mesma guarda do materializador | Pessoa |
| `views.api_registrar_fcm` (`views.py:2377`) | UPDATE C dos antigos donos do token, depois UPDATE C do solicitante, `views.py:2395–2399`, `colaboradores/fcm.py:49–62`, `colaboradores/services/colaborador.py:173,136` | Sem atomic comum explícito, `views.py:2395–2401`; escritor sem `situacao` usa `nullcontext`, `colaborador.py:105–107,130` | Não | Auditoria da retirada do token, `colaborador

[truncado em 20000 de 40720 caracteres]

## 20/12 16:56 · sessao 6affbb3abb45 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: concluir o mapa das travas transitivas e conferir os ciclos Colaborador × VinculoEscala e Colaborador × CelulaDia | onde: app/colaboradores/services/vinculo.py:244,313,425 e app/colaboradores/services/desligamento.py:158,232

## 1. Mapa de travas

**Existe inversão de ordem entre o desligamento e o vínculo com aceite.** O desligamento trava primeiro o Colaborador. O executor do vínculo pode escrever vínculos e células antes de adquirir explicitamente a trava do Colaborador no aceite. `app/colaboradores/services/desligamento.py:156–184,230–232`, `app/colaboradores/services/vinculo.py:198–244,313–329,358–366,411–425`.

### Convenções da tabela

Os caminhos abaixo são relativos a `app/`. As referências abreviadas conservam o arquivo e a linha.

| Sigla | Entidade ou operação |
|---|---|
| C | Colaborador |
| V | VinculoEscala, implementado como EscalaColaborador |
| CD | CelulaDia |
| E | Empresa |
| P | Posto |
| A | Ausencia |
| F | FechamentoMensal |
| D, Ch, Q | DisputaSupervisao, ChamadoColaborador, PerguntaDisputa |
| CP | ContadorPauta |
| SFU | `select_for_update()` |
| U | Escrita de linha por `UPDATE` ou `save()` |
| NV | [nao verificado] |

As sequências seguintes são reutilizadas na tabela, com as respectivas linhas de aquisição.

| Referência | Ordem comprovada |
|---|---|
| **T1** | C por PK crescente, SFU `no_key=True`. `chamados/models.py:3301–3306`. |
| **T2** | C → D → Ch → Q, quando solicitados pelo chamador. `chamados/models.py:3304,3315,3331,3338`. |
| **T3** | E, SFU `no_key=True` → C, quando há cobrança viva no intervalo da regeneração → CD por INSERT/UPDATE. `folha/export.py:612–618`, `ponto/portas/celula.py:267–282,345–356`. |
| **T4** | CD futura, SFU por `(colaborador_id,data)` → regeneração e respectivas escritas. `ponto/services/cadastro_futuro.py:30–33,52–67`. |
| **T5** | V por PK, SFU → CD referenciando a geradora, SFU → exclusão/restauração de V. `colaboradores/services/vinculo.py:1053–1068,1168–1174`. |
| **T6** | CP do DP, SFU → advisory locks das âncoras ordenadas → escrita de Pauta, quando a transição produz recusas ancoradas. `chamados/services/fecho_runtime.py:86–92,118–142`, `pautas/services.py:373–376`. |
| **T7** | Na gravação de Colaborador sem matrícula Hasner, C da maior matrícula, pela T1, seguido de releitura da maior matrícula e `super().save()`. `colaboradores/models.py:427–439`. |

Há FKs de C para E e P, de V para C e P, de CD para C e V. Inserções e mudanças dessas referências podem demandar trava no pai. O momento efetivo e o modo das verificações das constraints nesta instalação são [nao verificado]. `colaboradores/models.py:321–322`, `escala/models.py:1008–1010,1839–1854`.

A compatibilidade entre `FOR NO KEY UPDATE` de P e `KEY SHARE` da FK é explicitamente considerada pela porta de feriado. `colaboradores/services/feriado_do_posto.py:321–324`.

### 1.1. Serviços públicos de Colaborador

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `gravar` | Com situação, T1 → C U. Sem situação, C U. T7 condicional antes do save. `colaboradores/services/colaborador.py:126–136`, `colaboradores/models.py:427–439` | `colaborador.py:131` condicional | Parcial. Situação gravada, quando a guarda precisa consultá-la. `:55–69,130–133` | Signals do save, cadeia completa NV | Campos permitidos e `DesligadoSemReadmissao`, `:110–115,133` | Pessoa/sistema |
| `salvar_campos` | Com situação, T1 → C U. Demais campos, C U. T7 condicional. `colaboradores/services/colaborador.py:140–148` | `:145` condicional | Parcial, apenas situação. `:144–148` | Signals NV | Campos e situação, `:143–147` | Pessoa/sistema |
| `salvar_inteiro` | T1 → eventual T7 → C U completo. `colaboradores/services/colaborador.py:158–160`, `colaboradores/models.py:427–439` | `colaborador.py:158` | Parcial. Consulta situação, grava objeto inteiro. `:159–160` | Signals NV | `DesligadoSemReadmissao`, `:84–91` | Pessoa/sistema |
| `atualizar_em_lote` | Sem situação, C U em lote. Com situação, T1 do conjunto → C U. `colaboradores/services/colaborador.py:172–181` | `:174`, com situação | Parcial. Situação do conjunto delimitado pelos PKs. `:177–181` | UPDATE sem signal, `:165` | Campos, proibição de posto e guarda de situação, `:169–180` | Pessoa/sistema |
| `salvar_reativacao` | T1 → eventual T7 → C U completo. `colaboradores/services/colaborador.py:193–200` | `:193` | Parcial. Confere desligamento gravado e destino ativo. `:195–200` | Signals NV | `DesligadoSemReadmissao`, `:196–199` | Pessoa |
| `criar_colaborador` | T7 → INSERT C → possíveis FKs E/P. `colaboradores/services/colaborador.py:206`, `colaboradores/models.py:321–322,427–439` | Model `:429`, atomic externo depende do chamador | Parcial. Relê maior matrícula. `models.py:437` | Signals NV | Nenhuma guarda de ordem da porta comprovada, `colaborador.py:204–206` | Pessoa/comando |
| `conferir_situacao_antes_do_ato` | T1, sem escrita própria. `colaboradores/services/colaborador.py:90–102` | Exige atomic do chamador, `:100` | Sim, quanto à situação que pode ser escrita. `:55–69,91` | Nenhum próprio, `:102` | Atomic e situação | Pessoa |

`colaborador_em_memoria` apenas instancia um objeto, sem escrita. `colaboradores/services/colaborador.py:209–212`.

### 1.2. Serviços públicos de VinculoEscala

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `executar_vinculo`, direto | V U de anteriores → T4 → V U de sobrepostos → T4 → V U de posteriores → V U/INSERT → regenerações T3/T4 condicionais. `colaboradores/services/vinculo.py:244–287,313–329,358–366,669,690,827` | `:198,226` | Não. Recebe veredito e objetos anteriores à trava. `:209–218,297–328` | Signals, histórico, auditoria e pós-vínculo dentro do atomic externo. `:313,339–409` | Validação de vigência e guardas das células. Guarda C no começo, ausente. | Pessoa/comando |
| `executar_vinculo`, aceite | Sequência anterior → T1 → fechamento de chamados → eventual T6 → criação Ch. `colaboradores/services/vinculo.py:411–457`, `chamados/models.py:1164,1196` | `vinculo.py:198,416` | Parcial. C relido somente no estágio de aceite. `:425` | Push em `on_commit`, `:460–465` | `donos_relidos_sob_a_trava` e veto desligado, `:53–61` | Pessoa |
| `trocar_calendario_de_folga` | V U → V SFU → CD SFU → T4. `colaboradores/services/vinculo.py:488–493`, `escala/folgas.py:667–690` | `vinculo.py:488`, `folgas.py:667` | Não quanto ao calendário anterior. `vinculo.py:487`, `folgas.py:668,675` | Foto e auditoria dentro do atomic, `vinculo.py:493–499` | Comparação de calendário, `:491` | Pessoa |
| `fechar_vigencia` | V U em lote → T4. `colaboradores/services/vinculo.py:669,687–692` | `:668` | Parcial. O UPDATE repete o filtro de vigência, a foto anterior é obtida antes. `:650,666–669` | Auditoria e suplemento futuro dentro, `:674–692` | `data_inicio__lte=data_fim` no UPDATE | Pessoa/comando/sistema |
| `reabrir_vigencia_impossivel` | V U → T4. `colaboradores/services/vinculo.py:758,777–780` | `:757` | Não, valida o objeto anterior ao UPDATE. `:739–758` | Auditoria, histórico e regeneração dentro, `:759–780` | Vigência impossível, motivo, validade do novo fim, `:734–756` | Comando |
| `absorver_vigencias_posteriores` | V U por conjunto de PKs, ordem SQL NV. `colaboradores/services/vinculo.py:822–827` | `:826` | Não. Seleciona candidatos antes e atualiza por PK. `:816–827` | Auditoria e histórico dentro, `:832–848` | Filtros anteriores ao UPDATE | Pessoa/comando |
| `encerrar_vinculo` | V U → signals de vigência → T3/T4. `colaboradores/services/vinculo.py:873`, `escala/signals.py:56–83` | `vinculo.py:870` | Não, valida vigência antes. `:863–869` | Regeneração e trilha síncronas, `:873–879`, `signals.py:69–83` | `validar_vigencia` | Pessoa/comando |
| `fechar_vinculos_ativos` | V U → T4, pela `fechar_vigencia`. `colaboradores/services/vinculo.py:890–893,669,690` | `:668` ou atomic externo | Parcial, tal como `fechar_vigencia` | Suplemento futuro e auditoria, `:670–692` | Filtro de vigência | Desligamento |
| `marcar_trabalha_em_feriado` | V U → T3 condicional → CD U/INSERT → T4. `colaboradores/services/vinculo.py:930,943–952` | `:896` | Não. Usa EC recebida, chave e empresa da instância. `:926–939` | Auditoria e regeneração dentro, `:931–952` | Comparação do valor e relógio, `:924–927` | Pessoa/comando |
| `reavaliar_pela_troca_de_municipio` | Por vínculo, T3 condicional → T4. `colaboradores/services/vinculo.py:989–998` | Portas de célula, `ponto/portas/celula.py:267`, `ponto/services/cadastro_futuro.py:52` | Não quanto ao cadastro dos vínculos usados na regeneração, `vinculo.py:989–998` | Regenerações, `recalculo=False` | Cobertura de vigência e guardas de célula, `:991–998` | Pessoa/comando |
| `criar_trecho_retroativo` | INSERT V com FKs C/P. `colaboradores/services/vinculo.py:1005–1009` | Sem atomic próprio explícito | Não | Signals de criação, extensão NV | `validar_vigencia`, `:1004` | Comando |
| `corrigir_vinculo_retroativo` | V U → signals T3/T4 condicionais. `colaboradores/services/vinculo.py:1014–1018`, `escala/signals.py:73–83,125–134` | Sem atomic próprio explícito | Não | Signals síncronos | `validar_vigencia` | Comando |
| `invalidar_ancoras_incoerentes` | V U em lote. `colaboradores/services/vinculo.py:1025–1030` | Sem atomic próprio explícito | Parcial. Filtro no UPDATE | Sem signal por UPDATE | Predicados SQL, nenhuma guarda C | Pós-vínculo |
| `reverter_para_snapshot` | T5 → T4 → agendamento mensal. `colaboradores/services/vinculo.py:1056–1073` | `:1053` | Parcial. Relê células referenciadas travadas; snapshot vem do chamado. `:1041–1064` | Regeneração dentro, mensal por `on_commit`, `:1069–1073`, `ponto/services/fechamento.py:2282–2284` | Valida vigência e veta remoção de geradora de célula editada, `:1051,1063` | Pessoa |
| `gravar_regua` | V U, `colaboradores/services/vinculo.py:1108` | `:1106` | Não. SELECT da trilha precede UPDATE. `:1107–1108` | Auditoria dentro, `:1109–1118` | Comparação para trilha, sem guarda C | Pessoa/cron |
| `ajustar_vinculo_pelo_sistema` | V U → T4 → INSERT V com FKs C/P. `colaboradores/services/vinculo.py:1146–1154` | Atomic de `fechar_vigencia` e do chamador | Não. Herda campos da EC de entrada. `:1149–1154` | Signals e trilha da chave, `:1128–1136` | `fechar_vigencia` e juiz da chave | Comando |
| `desfazer_ajuste_do_sistema`, ainda futuro | T5 → mensal. `colaboradores/services/vinculo.py:1168–1177` | `:1168` | Parcial. Relê CD referenciada sob trava, decide ramo antes, `:1163,1170` | Mensal `on_commit`, `ponto/services/fechamento.py:2282–2284` | Veto de célula editada | Comando |
| `desfazer_ajuste_do_sistema`, já vigente | V U do novo → T4 → INSERT V antigo composto da instância recebida. `colaboradores/services/vinculo.py:1179–1189` | Atomic de `fechar_vigencia` e do chamador | Não | Signals e trilha | Vigência e juiz da chave | Comando |

**Particularidade importante de T5.** Os dois `select_for_update()` de CelulaDia não declaram `of=('self',)` nem ordenação explícita. O próprio código de cadastro futuro documenta que a ordenação padrão de CelulaDia pode produzir JOIN com Colaborador e travar também C. Assim, a abrangência exata dessas duas consultas é uma pendência adicional. `colaboradores/services/vinculo.py:1061–1062,1170`, `ponto/services/cadastro_futuro.py:11–17,32`.

### 1.3. Chamadores com atos compostos

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `vincular_escala` | Sequência de `executar_vinculo` | `colaboradores/services/vinculo.py:198` | Não inicial, parcial no aceite. `colaboradores/views.py:441,466,478` | Conforme direto/aceite | Juiz anterior à execução, `:466–478` | Pessoa |
| `trocar_escala_porta` | Sequência direta de `executar_vinculo`. `colaboradores/services/troca_pelo_chat.py:72–75` | `vinculo.py:198` | Não quanto ao veredito | Conforme executor | Juiz de vínculo | Pessoa, chat |
| Correção de escala pela régua | Sequência de `executar_vinculo`. `escala/regua_defesa.py:298,314` | Atomic externo NV | NV | Conforme executor | NV | Pessoa |
| `censo_fase_12x36` | Sequência de `executar_vinculo`. `ponto/management/commands/censo_fase_12x36.py:428` | Atomic externo NV | NV | Conforme executor | NV | Comando |
| `executar_desligamento`, agendamento | T1 → C U de data e motivo → histórico com FKs. `colaboradores/services/desligamento.py:158–174,201–205` | `:156` | Sim, relê dono e refaz juiz. `:159–169` | Histórico/auditoria dentro | `donos_relidos_sob_a_trava` | Pessoa |
| `executar_desligamento`, efetivação | T1 do conjunto → D → Ch → Q → C U → V U → T4 → escritas Q/D/Ch → eventual T6. `colaboradores/services/desligamento.py:157–184,230–254` | `:156` | Sim. Relê dono, recalcula universo e confere expansão. `:159,169,176–183` | Push DP `on_commit`, `:267–269` | Donos relidos e `UniversoMudouSobATrava` | Pessoa/cron |
| `desligar_colaborador` | Sequência anterior. `colaboradores/views.py:1574` | `desligamento.py:156` | Sim no executor | Conforme executor | Conforme executor | Pessoa |
| `efetivar_desligamentos_agendados` | Sequência de efetivação. `colaboradores/management/commands/efetivar_desligamentos_agendados.py:45` | `desligamento.py:156` | Sim. Confere intenção vencida, `:160–169` | Conforme executor | Conforme executor | Comando/cron, instalação NV |
| `executar_reativacao` | T1 → eventual T7 → C U → histórico/credencial. `colaboradores/services/desligamento.py:321–339`, `colaborador.py:194–200` | `desligamento.py:321` | Parcial, situação relida | Histórico e acesso dentro | Guarda de reativação | Pessoa |
| `reativar_colaborador` | Sequência de `executar_reativacao`. `colaboradores/views.py:1557` | `desligamento.py:321` | Parcial | Conforme executor | Conforme executor | Pessoa |
| `lancar_ausencia`, INSS | T1 → chamada escritora A → C U. Demais travas da ausência NV. `ponto/views.py:2547–2567` | `:2547` | Parcial. Confere situação antes da ausência | Anexo e limpeza em falha, `:2574–2579`; demais efeitos NV | `conferir_situacao_antes_do_ato` | Pessoa |
| `reverter_situacao_afastado` | T1 → C U. `ponto/management/commands/reverter_situacao_afastado.py:73` | `colaborador.py:131` | Parcial, pelo serviço | NV | Guarda de situação | Cron indicado em `ponto/views.py:2563–2565`, instalação NV |
| `acao_responder_escala`, recusa | T5 → T4 → ocorrência e transição Ch → eventual T6. `chamados/services/acoes_chamado.py:142–155` | `:142` | Não quanto a status/contexto do chamado. `:132–149` | Push DP após atomic local, `:156–166` | Categoria, status, pertencimento, snapshot e célula editada | Pessoa |
| `acao_responder_escala`, aceite | Ocorrência e transição Ch → eventual T6. Trava interna da ocorrência NV. `chamados/services/acoes_chamado.py:153–155` | `:142` | Não quanto ao status inicial, `:134` | Push DP após atomic local, `:160–166` | Categoria, status e pertencimento | Pessoa |
| `aplicar_no_vinculo` | V U → T4 → INSERT V → regeneração explícita CD. `escala/services/escala_auto_executor.py:101–108` | `:101` | Não quanto às entradas de EC, `:98–103` | Histórico dentro, `:110–113` | Aval, classe automática, data futura, `:96–100` | Comando |
| `desfazer`, escala automática | Ramo de `desfazer_ajuste_do_sistema` → regeneração CD. `escala/services/escala_auto_executor.py:137–151` | `:144` | Não quanto à identificação do ajuste ainda válido | Histórico dentro | Prazo, marca e identificação anterior ao atomic, `:128–143` | Pessoa/comando |
| `ajustar_escalas_auto` | Sequência de `aplicar_no_vinculo`. `escala/management/commands/ajustar_escalas_auto.py:95` | `escala_auto_executor.py:101` | Conforme executor | Conforme executor | Conforme executor | Comando |
| `aplicar_marca`, propagação | P SFU `no_key=True` → V U → T3 condicional → T4. `colaboradores/services/feriado_do_posto.py:365–372` | `:365` por vínculo | Parcial. Relê P e seleciona novamente vínculo elegível | Auditoria/regeneração dentro | Marca ainda igual à intenção e elegibilidade | Pessoa/comando |
| `aplicar_marca`, retração | P SFU `no_key=True` → transição Ch → eventual T6. `colaboradores/services/feriado_do_posto.py:347–361` | `:347` por chamado | Parcial. Relê P e vivos do posto | Nota dentro, `:356–360` | Marca vigente e feriado do posto | Pessoa/comando |
| `reaplicar_marca` | Segmentos de `aplicar_marca`. `colaboradores/services/feriado_do_posto.py:377–379` | `:325,347,365` | Parcial | Conforme marca | Conforme marca | Pessoa/comando |
| `marcar_feriado_do_posto` | Segmentos de `aplicar_marca`. `colaboradores/management/commands/marcar_feriado_do_posto.py:122` | Conforme marca | Parcial | Conforme marca | Conforme marca | Comando |
| `sincronizar_feriado_admin --apply` | V U → T3/T4. `colaboradores/management/commands/sincronizar_feriado_admin.py:45–73`, `vinculo.py:930–952` | `vinculo.py:896` por vínculo | **Não.** Materializa lista de decisões antes das escritas. | Conforme marca do vínculo | Filtra vínculos da marca antes do apply | Comando |
| `atualizar_posto` | P U → regeneração T3/T4 dos vínculos. `colaboradores/services/estrutura.py:74–78,59–63` | `:66` | Não quanto ao município anterior, `:74` | Evento do município dentro | Proíbe escrita da marca de feriado, `:71–73` | Pessoa |
| `definir_municipio_posto` | P U → relê P → T3/T4. `colaboradores/services/estrutura.py:102–106` | `:98` | Parcial. Município anterior lido antes do UPDATE | Evento dentro | Comparação de município | Comando |
| `backfill_municipio_posto` | Sequência anterior. `colaboradores/management/commands/backfill_municipio_posto.py:93` | `estrutura.py:98` | Parcial | Conforme serviço | Conforme serviço | Comando |
| `avaliar_e_gravar_regua` | V U, possivelmente duas escritas. `escala/regua_defesa.py:740,763` | `vinculo.py:1106` por escrita | Não quanto ao diagnóstico e histerese, `regua_defesa.py:733–762` | Auditoria por escrita | Regra de escore, nenhuma guarda de trava C | Cron/sistema |
| `corroborar_regua` | V U → eventual nota Ch. `escala/regua_defesa.py:660–671` | `vinculo.py:1106` | Não, `regua_defesa.py:655` | Nota depois da gravação, atomic externo NV | Corroboração anterior | Pessoa |
| Desfazer corroboração | V U → rejulgamento de furos, travas posteriores NV. `escala/regua_defesa.py:717–724` | `vinculo.py:1106` | Não, `regua_defesa.py:709–713` | Rejulgamento depois da escrita | Motivo e corroboração existente | Pessoa |
| `termometro_regua` | V U pelas avaliações. `escala/management/commands/termometro_regua.py:43` | `vinculo.py:1106` | Não, pelo avaliador | Conforme avaliador | Conforme avaliador | Cron indicado em `escala/models.py:1014–1017` |

### 1.4. Outras entradas de Colaborador e vínculo localizadas

Nestes chamadores, a sequência interna do serviço foi lida. Quando o contexto inteiro da view, API ou comando ficou fora das janelas, atomic externo, guarda adicional, releitura própria e efeitos externos permanecem [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | C U, `colaboradores/views.py:184` | NV | NV | NV | Campos de cadastro | Pessoa |
| `vincular_posto` | T1 → C U → histórico/FKs P. `colaboradores/views.py:376–379` | `:376` | Parcial. Situação apenas no serviço | Histórico dentro | Guarda de situação | Pessoa |
| `posto_add_colab` | C U → FK P. `colaboradores/views.py:710` | `:708` | NV | NV | Campos da operação posto | Pessoa |
| `posto_remove_colab` | C U. `colaboradores/views.py:737` | `:735` | NV | NV | Campos da operação posto | Pessoa |
| `admitir_colaborador` | T7 → INSERT C → C U complementar. `colaboradores/views.py:1291–1304,1331` | `:1291` | Parcial quanto à matrícula | Criação de usuário dentro, `:1292–1295` | Guarda de criação e campos, demais NV | Pessoa |
| `editar_colaborador` | T1 → C U completo. `colaboradores/views.py:1460–1461` | `:1460` | Pa

[truncado em 20000 de 43736 caracteres]

_5805 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
