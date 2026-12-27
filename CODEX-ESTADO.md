# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 05:09** · publicado em **27/12/2026 05:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 05:09 · sessao e288b4aca355 · RELATO-ENXUTO-1212-1305 · verificador · origem=Code

RESUMO: verde | divergencias 0 | proximo: incorporar as observacoes ao brief e abrir lote 1A na vaga de instrumento | onde: CLAUDE.md:273-282 [nao verificado]

## 1. O aval contra o código de hoje

Os leitores citados continuam pertinentes, com uma exceção confirmada quanto ao `gerar_estado`.

| Leitor | Situação na cópia |
|---|---|
| Stop | Usa `bloco_do_topo` e o juiz `_estacionadas`. `bin/hook_stop_fila1.py:540-590,1732-1778` |
| RC | Lê o RELATO inteiro e julga RCs das últimas 24 horas. `bin/rc_sem_colher.py:238-260,891-907` |
| Colheita | Consulta marcas históricas para garantir idempotência. `bin/colher_rc.py:94-134` |
| B3 | Fotografa o vivo e julga a elegibilidade das respostas pelo topo. `bin/disjuntor.py:1228-1356` |
| DESPACHO | Procura a exceção no RELATO inteiro. `bin/disjuntor.py:4152-4185` |
| ESTADO | Consome a trilha do disjuntor e a fotografia do disco. Dispensa adaptação. `bin/gerar_estado.py:276-282,302-310` |
| Publicador | Raspa e publica o RELATO vivo. `bin/relato.sh:226-262` |
| Selos | Ainda exigem registros no vivo. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:239-261` |
| Inventário | Resolve referências por caminho, número de linha e identidade da obra. `bin/gerar_inventario.py:376-401` |
| verordem e vercode | Implementação externa [nao verificado]. |

### Mudanças desde o aval

- DIETA implantada no wrapper, incluindo a restrição de subagentes por papel. `bin/codex_pergunta.sh:970-971`
- SELO-SO implantada, com bateria de host por escopo do diff. `bin/suite_impacto.py:289-306`
- Pétrea entregue ao Codex construtor, com os resíduos reservados ao Opus. `bin/codex_pergunta.sh:345-358`
- Fabricante e alarme de sessão ociosa retirados. `app/docs/LAPIDES.md:1008-1018`
- O inventário precisa entrar explicitamente no contrato de rotação. Sua data de introdução permanece [nao verificado]. `bin/gerar_inventario.py:376-430`

A comparação Git integral com 12/12 permanece [nao verificado].

## 2. L-109 e destino dos arquivos

**O aval é suficiente para a alteração específica.** O destino diário e a retenção apenas do dia corrente estão explícitos no literal de Ronald. A decisão de entrada está registrada no recorte fornecido. `x_1_aval.txt:1`, RELATO do x_4:24848.

Há duas redações vigentes a atualizar no marco da fatia 2.

| Local | Alteração |
|---|---|
| `app/docs/LEIS.md:137` | L-109, prazo e destino do arquivamento do RELATO. |
| `.claude/skills/relato-e-pendentes/SKILL.md:18` | Mesma regra operacional. |

**Redação pronta para ambas:**

> O diário dos dias anteriores vai para `app/docs/relato/AAAA-MM-DD.md`, no commit do marco. O RELATO.md guarda o topo vigente e o diário do dia corrente. Conservam-se integralmente os registros e suas evidências. Linhas respondidas acompanham o dia correspondente.

A redação preserva o princípio da L-109 de mover sem apagar e o da L-116 de preservar seções já escritas. `app/docs/LEIS.md:137,157`

Atualizar também as mensagens operacionais dos selos afetados e a referência ao arquivamento em `bin/gerar_cortes.py:131` quando couber no diff. O registro SEUS-CORTES deve permanecer no vivo. `bin/gerar_cortes.py:117-136`

## 3. Lista única das pendências antigas

É compatível com a PARADA 1 e 3 desde que a lista seja uma apresentação das pendências ainda vigentes, conservando suas declarações originais no topo. `CLAUDE.md:191,197-206`

Numerar uma linha à frente do `PAREI:` ou arquivá-la enquanto aberta pode retirar seu efeito mecânico. O juiz interpreta prefixos, identidade da obra e `RESPONDIDA por`. `bin/hook_stop_fila1.py:1759-1778`

**Redação pronta para a fatia 2:**

> Consolidar uma vez, em lista numerada ao Ronald, as pendências sem resposta há mais de sete dias. Preservar no topo as declarações vigentes, com seus prefixos, identidade, números e condição de saída. A baixa ocorre mediante `RESPONDIDA por <aval/hora>`.

A regra de baixa já existe. `.claude/skills/paradas-e-avais/SKILL.md:53-54`

O RED deve demonstrar igualdade do conjunto de obras estacionadas antes e depois do saneamento, pela função `_estacionadas`. `bin/tests/test_parei_estaciona_so_a_obra.sh:112-127`

## 4. Commit em lote [nao verificado]

**Compatível com a L-106.** Existem dois caminhos:

- Repositório privado: documentação no commit do marco. `app/docs/LEIS.md:134`
- Espelho público: commit condicionado à existência de mudanças, pelo timer existente de cinco minutos. `bin/relato.sh:243-262`, `bin/hasner-relato.timer:4-8`

**Redação pronta:**

> Acumular as alterações do RELATO privado até o marco/pouso. O timer existente continua publicando em lote no repositório público. [nao verificado]

A quantidade efetiva de commits exclusivamente documentais e o agrupamento atual por marco permanecem [nao verificado]. [nao verificado]

## 5. Conferência da fatia 1

O leitor comum em `app/core/esteira_vigia.py` cabe na arquitetura existente. Uma função pura de leitura, que entrega conteúdo, origem e fotografia aos juízes existentes, respeita a autoridade destes e a L-007. `app/core/esteira_vigia.py:819-858`, `app/docs/LEIS.md:65`

### Observações a incorporar ao brief

| Ponto | Correção |
|---|---|
| **Legado** | Incluir expressamente `RELATO-ARQUIVO.md` para consumidores que necessitam de registros antigos. O PROXIMO do x_4 já previa vivo, dias e legado. Há registros reais nesse arquivo. `app/docs/RELATO-ARQUIVO.md:25547,25605` |
| **B3** | Preservar a proveniência das respostas originalmente vigentes no topo. Uma citação histórica fora dele jamais deve ganhar elegibilidade pela rotação. `bin/disjuntor.py:1228-1245,1283-1299` |
| **RC** | Provar virada de dia e colisão de marcas com mesmo HH:MM, conservando a semântica V6. `bin/rc_sem_colher.py:190-216,238-260` |
| **Prova** | Conservar também a fiscalização de `RELATORIOS-PLANO.md` e a base de dívida existente. `bin/relato.sh:69-76`, `bin/relato_afirma_com_prova.py:62-118` |
| **Publicação** | Provar e raspar a mesma fotografia completa. O raspador atual pula origens ausentes, portanto cabe ao publicador garantir sua completude. `bin/raspar_publico.py:23-40` |
| **Trava** | A fatia 1 permanece de leitura. Antes de mover, resolver a exclusão concorrente dos escritores prevista no PROXIMO do x_4. A trava do vigia possui resíduos e a colheita utiliza outra trava. `app/core/esteira_vigia.py:843-853`, `bin/colher_rc.py:146-168` |
| **Ordem dos lotes** | Onde x_3 diz «pouso limpo do lote anterior», escrever «entrega conferida do lote anterior na mesma cópia». O pouso será único para a fatia 1, conforme o rito solicitado. `app/docs/LEIS.md:133` |

Acrescentar ao lote 1A o verificador de import tardio antes da reserva da VM. É exigência posterior ao aval, de 26/12. `app/docs/CORTES.md:2343-2350`

O teto permanece 400 linhas de código e 500 de testes, conforme x_3. Se excedido, aplica-se a decisão de apetite da `CLAUDE.md:277-282`. [nao verificado]

## 6. Obras sobrepostas

| Obra | Conferência |
|---|---|
| SELO-LE-O-RELATO-ROTACIONADO | x_4 informa entregue. A cópia ainda contém a linha ABERTO e os selos continuam lendo somente o vivo. Existe inconsistência documental a conferir na abertura. `app/docs/BACKLOG.md:1957`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` |
| PUBLICADOR-NUMA-PASSADA | Primeira fatia registrada no ar, com saldo posterior. x_4 informa ausência de construção concorrente. `app/docs/RELATO.md:11167`, `app/docs/BACKLOG.md:3394` |
| B3-SOLTA-LE-SO-A-SESSAO-ATUAL | Registrada, com sobreposição em `disjuntor.py`. x_4 informa ausência de construção concorrente. `app/docs/BACKLOG.md:3392` |
| ESMERIL-DA-FABRICA | A volta autorizada refere-se à linha 26 de `test_tentativa.sh`. `app/docs/BACKLOG.md:3025` |
| PECA-E-PISTA | Trabalho de conduta registrado, sem conflito de arquivos informado no x_4. `app/docs/BACKLOG.md:3408` |

Nenhuma dependência bloqueante está demonstrada pelo recorte fornecido. Havendo construção efetivamente concorrente no mesmo juiz ou arquivo, aplica-se a incorporação à obra dona. `CLAUDE.md:273-276`

Estado das worktrees [nao verificado].

## 7. Moratória e rito de abertura

**A moratória específica de dezembro perdeu sua condição de vigência.** O pouso requerido das três obras foi registrado em 13/12. O PUBLICADOR, primeiro instrumento previsto depois dela, também teve seu pouso registrado. `app/docs/PROMPTS.md:3870`, `app/docs/RELATO.md:10438,10447,11167`

Os quatro pousos condicionantes do aval RELATO-ENXUTO também estão registrados. `app/docs/RELATO.md:9615,9664,10894,16528`

A abertura respeita estes portões:

- Vaga após as obras de produto. `.claude/skills/paradas-e-avais/SKILL.md:54-55`
- Recibo válido da conferência, quando exigido. `CLAUDE.md:239-242`
- Volta intermediária antes do verificador. `CLAUDE.md:150-154`
- Bateria de host pela regra vigente, suite inteira certificada e Opus final com APROVA-DIFF. `app/docs/CORTES.md:1482`, `.claude/skills/suite-e-pistas/SKILL.md:17-24`, `CLAUDE.md:348-354`
- Pouso próprio de instrumento e primeiro efeito medido antes da fatia 2. `app/docs/LEIS.md:133`, `.claude/skills/raias-e-pouso/SKILL.md:67-71`

## Ficou [nao verificado]

- Vaga disponível no instante da abertura, recibo efetivo e limpeza Git da cópia.
- Implementação dos leitores externos.
- REDs, defeitos plantados, autoria Git das linhas movidas e privacidade do gist.
- Conservação integral das linhas após a rotação.
- RELATO abaixo de 200 KB, redução dos commits documentais e 24 horas sem falso positivo do RC. [nao verificado]

**Veredito:** incorporar as correções de texto acima e abrir 1A pelo rito existente. A autorização de movimentação continua subordinada à conclusão da fatia 1, à conferência dos leitores e ao primeiro efeito medido. `x_1_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67-71`.

## 27/12 05:03 · sessao a164dce97caa · RELATO-ENXUTO-1212-1305 · leitura · origem=Code

RESUMO: achado | proximo: pousar o leitor comum antes dos consumidores | onde: app/core/esteira_vigia.py:819

Vale construir a fatia 1. O crescimento para 6,5 MB informado em x_1 justifica reduzir as leituras integrais recorrentes, especialmente a do juiz RC. O ganho efetivo em segundos ainda é [nao verificado]. `bin/rc_sem_colher.py:891-907`

## Leitor comum

**`app/core/esteira_vigia.py`** deve guardar a função única `ler_relato`. O módulo já concentra as portas de escrita do RELATO, usa a biblioteca padrão e roda no host sem Django. `app/core/esteira_vigia.py:27-47,819-851` `bin/vigia_esteira.sh:8-11`

Já é importado por `bin/disjuntor.py:274-283`, `bin/disco_estado.py:449-458`, `bin/esteira_classes.py:120-123` e `app/core/integrador_lote.py:617`.

Contrato proposto para a função:

- Recebe o caminho explícito do vivo e, opcionalmente, os dias pertinentes.
- Devolve as linhas agrupadas por arquivo, com terminadores, numeração física recuperável e metadados para conferir a fotografia.
- Vivo primeiro, arquivos diários em ordem decrescente de data.
- Pasta ausente ou vazia devolve exatamente o vivo.
- Erro de leitura propaga com identificação do caminho. O `_ler` existente é inadequado porque transforma `OSError` em texto vazio. `app/core/esteira_vigia.py:108-113`
- Preserva a origem necessária ao inventário, ao B3 e à fiscalização de datas. `bin/gerar_inventario.py:390-401` `bin/disjuntor.py:1302-1356` `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

## Dias necessários por leitor

| Leitor | Dias necessários e fundamento | Pasta ilegível |
|---|---|---|
| `rc_sem_colher` | Datas civis abrangidas pelas últimas 24 h. Normalmente hoje e ontem. `bin/rc_sem_colher.py:155,238-260` | RC 1, sem veredito de colheita. |
| `colher_rc` | Histórico inteiro. Aceita RC antigo e verifica idempotência. `bin/colher_rc.py:94-134` | Recusa antes de publicar marca ou PROXIMO. |
| B3 | Resposta posterior ao disparo e à última reprovação. Ler todos os dias enquanto o nome do arquivo não garantir a data da resposta. `bin/disjuntor.py:1228-1299` | Impede soltura por resposta histórica desconhecida. |
| DESPACHO | Histórico inteiro, pois a exceção não expira. `bin/disjuntor.py:4152-4185` | Nega a exceção e identifica a falha. |
| Stop, commit e publicador | Histórico inteiro para prova de ato. `bin/relato_afirma_com_prova.py:36-50,80-118` | Stop bloqueia, commit recusa, publicador retém o RELATO. |
| Registro Fatia 2 | Histórico inteiro enquanto vigorar o contrato do pedido. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236-261` | Selo vermelho. |
| Selo de hora | Registros cuja autoria original seja desde 24/10/2026. `bin/tests/test_hora_da_secao_nao_e_futura.sh:48-119` | Selo vermelho. |
| Inventário | Histórico inteiro, com caminho e número físico da linha. `bin/gerar_inventario.py:376-430` | Recusa a emissão por fonte ilegível. |
| Publicador e gist | Histórico inteiro para conservar o acervo disponível. `bin/relato.sh:226-262` `bin/deploy_agendado.sh:31-46` | Retém atualização do histórico. |
| Stop, handoff, ESPERANDO e PAREI | Somente topo vivo. `bin/hook_stop_fila1.py:518-590` `bin/handoff_sessao.sh:94-135` `bin/rc_sem_colher.py:766-780,907` | Independem da pasta. |
| Disco, vigia, SEUS-CORTES | Vivo, pelas âncoras e registros vigentes. `bin/disco_estado.py:413-446` `app/core/esteira_vigia.py:819-936` `bin/gerar_cortes.py:117-136` | Independem da pasta. |
| `gerar_estado` | Nenhum dia. Lê a trilha e a fotografia do disco. `bin/gerar_estado.py:276-282,302-303` | Independe da pasta. |

O selo de RC pertence à pétrea e suas fixtures copiam os módulos individualmente. Por isso a alteração do juiz RC entra no último lote, junto de seus selos. `bin/tests/test_rc_sem_colher.sh:82,96-97` `bin/codex_pergunta.sh:345-358`

## LOTE 1A

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1A: leitor comum e colheita histórica  
APETITE: 1 passada curta. Teto 65 linhas de código e 80 de testes.   [nao verificado]
BASE: 442d1ab8ed296112d676beeaeb94643c8ef562e7, hash informado. HEAD e limpeza [nao verificado].  
COPIA: `/home/ronald/codex_ws/442d1ab8ed296112d676beeaeb94643c8ef562e7`

CASO-DE-ORIGEM: uma marca V6 existente somente no diário anterior deixa de impedir colheita repetida. `bin/colher_rc.py:110-134`

ARQUIVOS: `app/core/esteira_vigia.py`, `bin/colher_rc.py`, `app/core/tests/test_no_relato_tem_secao_pinada.py`, `bin/tests/test_colher_rc.sh`.

leitores:
- `bin/colher_rc.py:86-134` — identidade, marcas antigas, conflito e idempotência.
- `app/core/tests/test_no_relato_tem_secao_pinada.py:24-49` — fixture existente do módulo comum.

escritores:
- `bin/colher_rc.py:142-168` — publicação sob trava.
- `app/core/esteira_vigia.py:819-936` — escritor e trava do vigia.

decisoes:
- A-1. Implementar `ler_relato` no módulo comum, conforme o contrato acima. Reconhecer somente os arquivos diários de data válida. `app/core/esteira_vigia.py:27-47,108-113`
- A-2. Capturar somente a ausência efetiva da pasta. Propagar erro da pasta existente e de qualquer arquivo selecionado, inclusive desaparecimento durante leitura. `app/core/esteira_vigia.py:108-113`
- A-3. Colheita consulta todas as marcas históricas pela autoridade já existente em `marcas_datadas`. A âncora, a versão conferida e o texto destinado à escrita continuam sendo os do vivo. `bin/colher_rc.py:86-134,146-168`
- A-4. Testar RC antigo, marca idêntica, marca conflitante, pasta ausente, vazia e ilegível. Com ausência ou vazio, cobrar os mesmos retornos e conteúdo da base. `bin/tests/test_colher_rc.sh:50-109,213-224`

RED: na BASE, marca exclusivamente no diário permite repetição ou perde a detecção de conflito. `bin/colher_rc.py:110-134`

Defeitos a plantar: trocar erro por lista vazia, limitar colheita a 24 h, regravar no vivo o texto histórico unido.

perguntas de lei: 0

PROIBIDO: criar instrumento, alterar trava, juiz RC, documentos reais ou arquivos da pétrea, engolir erro, afrouxar selo, criar bytecode, commit. [nao verificado]

ENTREGA: `r.md` com RESUMO na primeira linha, uma linha por decisão, RED/verde, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth. [nao verificado]

## LOTE 1B

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1B: referências históricas do inventário  
APETITE: 1 passada curta. Teto 35 linhas de código e 45 de testes.   [nao verificado]
BASE: pouso limpo do 1A. SHA e cópia de construção [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: referência da GRADE a uma evidência deslocada para um diário deixa de resolver. `bin/gerar_inventario.py:376-401`

ARQUIVOS: `bin/gerar_inventario.py`, `bin/tests/test_grade_fonte_em_dados.py`.

leitores:
- `bin/gerar_inventario.py:376-430,451-466` — resolução da evidência e do rito.
- `app/docs/GRADE-MESTRA.json:4,17` — referências existentes.
- `bin/tests/test_grade_fonte_em_dados.py:1050-1100` — fixture do inventário.

escritores:
- `bin/gerar_inventario.py:694-723` — emissão existente do inventário.

decisoes:
- B-1. Usar `ler_relato` para carregar os documentos, incluindo `relato/AAAA-MM-DD.md:N`. Preservar as referências antigas e os números físicos por arquivo. `bin/gerar_inventario.py:376-401`
- B-2. Preservar identidade inteira da obra, prova de estado, rito e INCERTO para referência sem correspondência. Não procurar outra linha pelo ID para suprir referência inválida. `bin/gerar_inventario.py:390-430,451-466`
- B-3. Resolver referência diária em fixture, cobrar prova correta e testar pasta ilegível, ausente e vazia. Nos últimos dois casos, comparar emissão e veredito com a base. `bin/tests/test_inventario_gerador.sh:6-8`
- B-4. Reendereçar as referências efetivamente deslocadas, incluindo linhas renumeradas do vivo, somente na fatia 2. `bin/gerar_inventario.py:396-401`

RED: referência diária válida com ID e prova de estado permanece INCERTO na BASE. `bin/gerar_inventario.py:390-401`

Defeitos a plantar: retirar reconhecimento de diário, aceitar ID errado, aceitar número errado, converter erro da pasta em documento ausente.

perguntas de lei: 0

PROIBIDO: editar GRADE, suas projeções reais, PROMPTS, BACKLOG ou RELATO, inventar data de prova, afrouxar identidade, criar instrumento, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, referência diária resolvida, contraprovas, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1C

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1C: selos de registro histórico  
APETITE: 1 passada curta. Teto 0 linhas de código produtivo e 80 de testes.   [nao verificado]
BASE: pouso limpo do 1B. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: pedido da Fatia 2 arquivado continua existindo, mas seu selo perde a prova. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261`

ARQUIVOS: `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py`, `bin/tests/test_relato_guarda_pedido_de_patch.sh`.

leitores:
- `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236-282`
- `bin/tests/test_relato_guarda_pedido_de_patch.sh:38-130,143-208,261-329`

escritores:
- `.claude/skills/relato-e-pendentes/SKILL.md:15-18` — registro documental pela sessão.

decisoes:
- C-1. As duas leituras do teste Fatia 2 passam pelo leitor comum de todo o histórico. Conservar os quatro nomes exigidos e a fronteira do markup e dos skips. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:239-282`
- C-2. A porta AST reconhece a chamada do leitor comum e o texto que dela resulta, preservando reconhecimento das aberturas antigas e exclusão de meras citações e fixtures próprias. `bin/tests/test_relato_guarda_pedido_de_patch.sh:38-130,143-208`
- C-3. O comparador e sua antivacuidade julgam o conjunto histórico. Preservar a descoberta dinâmica dos leitores e todos os tokens identificados. `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329`
- C-4. Provar registro exclusivamente diário, retirada de um token de todas as fontes e erro de leitura. Com pasta ausente ou vazia, cobrar mesmo universo, tokens e resultado da base.

RED: pedido exclusivamente no arquivo diário deixa o selo vermelho na BASE. A migração ingênua para a função comum também faz a porta AST perder seu leitor. `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-295`

Defeitos a plantar: ler somente o vivo, esvaziar universo AST, retirar um dos tokens obrigatórios, aceitar pasta ilegível.

perguntas de lei: 0

PROIBIDO: fixar catálogo de leitores, diminuir contratos, alterar skips, markup, documentos reais, criar instrumento, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, universo antes/depois, tokens cobrados, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1D

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1D: selo da hora dos títulos históricos  
APETITE: 1 passada curta. Teto 0 linhas de código produtivo e 60 de testes.   [nao verificado]
BASE: pouso limpo do 1C. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: título futuro deslocado para um diário desaparece da fiscalização. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

ARQUIVOS: `bin/tests/test_hora_da_secao_nao_e_futura.sh`.

leitores:
- `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-119,172-258` — títulos, autoria e fixtures Git.

escritores:
- `.claude/skills/relato-e-pendentes/SKILL.md:15-18` — redação dos marcos.

decisoes:
- D-1. Usar os caminhos do leitor comum, mantendo o julgamento dos três formatos de título, minuto com `x`, fuso e limite pela hora atual. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-119`
- D-2. Preservar autoria original na leitura histórica, mediante blame com detecção de movimentação entre arquivos. Provar em repositório temporário a estratégia de `-M1 -C1 -C1 -C1`. Sua eficácia nesta árvore é [nao verificado].
- D-3. Conservar o tratamento do rascunho vivo e o corte de 24/10/2026. Falha de leitura ou de obtenção da autoria exigida fica vermelha. `bin/tests/test_hora_da_secao_nao_e_futura.sh:48-119`
- D-4. Testar título futuro antes e depois da movimentação simulada, título curto na virada do ano, pasta ilegível, ausente e vazia. Nos últimos dois casos, preservar o resultado da base.

RED: título futuro somente no diário não é fiscalizado na BASE. `bin/tests/test_hora_da_secao_nao_e_futura.sh:34,51-53`

Defeitos a plantar: ler somente o vivo, atribuir autoria pelo nome do diário ou commit da rotação, transformar falha de blame em verde. [nao verificado]

perguntas de lei: 0

PROIBIDO: alterar formatos válidos, período fiscalizado, títulos reais ou relógio de referência, criar instrumento, bytecode ou commit da obra. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, autoria medida antes/depois na fixture, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1E

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1E: prova e espelhos históricos  
APETITE: 1 passada curta. Teto 120 linhas de código e 65 de testes.   [nao verificado]
BASE: pouso limpo do 1D. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: diário fica fora da prova de ato e das duas publicações. `bin/relato.sh:69-76,226-262` `bin/deploy_agendado.sh:46`

ARQUIVOS: `bin/relato_afirma_com_prova.py`, `bin/relato.sh`, `bin/deploy_agendado.sh`, `bin/tests/test_relato_afirma_com_prova.sh`, `bin/tests/test_grade_publicada.py`.

leitores:
- `bin/relato_afirma_com_prova.py:36-50,80-118`
- `bin/relato.sh:69-89,145-157,226-262`
- `bin/deploy_agendado.sh:31-46`

escritores:
- `bin/relato.sh:243-262` — repositório público.
- `bin/deploy_agendado.sh:31-46` — vivo e gist.

decisoes:
- E-1. O checador existente ganha modo explícito de fiscalização histórica pelo leitor comum. Julgar cada arquivo com a mesma janela de seis linhas e a mesma base de dívida antiga. `bin/relato_afirma_com_prova.py:36-50,62-118`
- E-2. O publicador prova e raspa a mesma fotografia. Encaminhar cada diário para `relato/AAAA-MM-DD.md` no destino e incluir os caminhos no add e no commit existentes. `bin/relato.sh:226-262`
- E-3. Se o histórico estiver ilegível ou sem PROVA, reter o RELATO e os diários. ESTADO e SESSÃO seguem com aviso. Raspar as cópias anteriormente publicadas, inclusive os diários. `bin/relato.sh:63-89,145-157`
- E-4. Para o gist existente, compor a leitura histórica em temporário com o nome publicado atual. Preservar a escrita privada e a chamada existente de atualização do gist. Erro histórico impede enviar fotografia parcial. `bin/deploy_agendado.sh:31-46`
- E-5. Testar diário sem PROVA, diário válido, nome e CPF sintéticos, histórico retido já publicado, caminhos do commit e falha de leitura. Pasta ausente e vazia conservam as publicações da base. Usar Git e GH simulados, sem publicar. `bin/tests/test_relato_afirma_com_prova.sh:13-45` `bin/tests/test_grade_publicada.py:572-593`

RED: diário sem PROVA não retém o RELATO e diário válido não chega aos espelhos na BASE. `bin/relato.sh:69-76,226-262` `bin/deploy_agendado.sh:46`

Defeitos a plantar: omitir diário da prova, omiti-lo da raspagem, omiti-lo do pathspec, interromper ESTADO por retenção, enviar fotografia parcial ao gist.

perguntas de lei: 0

PROIBIDO: tocar raspador ou selos residuais, ampliar a base de dívida, alterar privacidade, escrever nos diários, criar timer, cron, hook, instrumento, bytecode, commit ou publicação real. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, vereditos e destinos simulados, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1F — PÉTREA, último

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1F: juiz RC, B3, DESPACHO e portas de prova  
APETITE: 1 passada curta, MÃO ÚNICA, Opus final e APROVA-DIFF. Teto 180 linhas de código e 170 de testes. `CLAUDE.md:348-354`   [nao verificado]
BASE: pouso limpo do 1E. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: marca de ontem causa falso RC SEM COLHER, resposta B3 elegível desaparece, DESPACHO histórico perde validade e ato arquivado escapa do Stop e do commit. `bin/rc_sem_colher.py:891-907` `bin/disjuntor.py:1228-1356,4152-4185` `bin/hook_stop_fila1.py:1827-1862`

ARQUIVOS: `bin/rc_sem_colher.py`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/relato_prova_no_commit.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_rc_sem_colher_trava_vencida.sh`, `bin/tests/test_b3_solta_sozinho.sh`, `bin/tests/test_disjuntor.sh`, `bin/tests/test_agente_no_modelo.sh`, `bin/tests/test_relato_prova_no_stop.sh`.

leitores:
- `bin/rc_sem_colher.py:190-216,487-601,891-907`
- `bin/disjuntor.py:1228-1356,1375-1405,1995-2018,2074-2123,4152-4185`
- `bin/hook_stop_fila1.py:518-590,1732-1778,1827-1862`
- `bin/relato_prova_no_commit.sh:8-12`

escritores:
- `bin/colher_rc.py:142-168` — marcas.
- `bin/disjuntor.py:309-357,2217-2307` — negativa e rearme.
- `app/core/esteira_vigia.py:819-936` — escritor e trava.

decisoes:
- F-1. RC lê marcas das datas civis tocadas pelas 24 h de sua única fotografia temporal. Incluir viradas de dia e mudanças de relógio. Preservar identidade V6, recibo de aval, `superado`, tolerância e prazo de 15 minutos. `bin/rc_sem_colher.py:155-160,190-216,487-601` `bin/tests/test_rc_sem_colher.sh:373-390`
- F-2. Somente os três julgamentos de marcas recebem histórico. O ESPERANDO, censo, estacionamento e ociosidade continuam consultando o vivo. Erro histórico encerra com RC 1 antes das listas. `bin/rc_sem_colher.py:766-808,891-926`
- F-3. B3 conserva a fotografia do topo vivo, separando o histórico de respostas. Fotografar os dias pertinentes nas duas observações. Preservar elegibilidade pelo aval, disparo, reprovação, SHA já fotografado, consumo e aprovação posterior. Erro ou instabilidade histórica impede soltura por resposta. `bin/disjuntor.py:1228-1405,1995-2018,2074-2123`
- F-4. DESPACHO consulta todo o histórico pelo leitor comum. Erro impede conceder exceção. `bin/disjuntor.py:4152-4185`
- F-5. Stop usa o modo histórico do checador. O commit fiscaliza o RELATO e diários **do índice**, inclusive quando somente um diário mudou. Materializar a fotografia do índice na área temporária existente. `bin/hook_stop_fila1.py:1827-1862` `bin/relato_prova_no_commit.sh:8-12`
- F-6. Adaptar as fixtures que copiam módulos isoladamente e conservar os mutantes existentes. Testar RC de ontem, resposta B3 elegível e consumida, reprovação posterior, pergunta antiga sem vigência, DESPACHO antigo, ato sem PROVA no índice e no Stop, pasta ilegível, ausente e vazia. As duas últimas reproduzem todos os vereditos da base. `bin/tests/test_rc_sem_colher.sh:96-97,1499` `bin/tests/test_rc_sem_colher_trava_vencida.sh:40-69` `bin/tests/test_b3_solta_sozinho.sh:403-501` `bin/tests/test_relato_prova_no_stop.sh:20-42`

RED: na BASE, cada evidência exclusivamente diária fica invisível à respectiva porta, pelos caminhos de leitura acima.

Defeitos a plantar: excluir ontem, usar arquivo antigo como topo vigente, aceitar erro histórico como vazio, soltar B3 com resposta consumida, aceitar DESPACHO de outra obra, fiscalizar a árvore em vez do índice, ignorar commit que toca somente diário. [nao verificado]

perguntas de lei: 0

PROIBIDO: alterar elegibilidade B3, DESPACHO, semântica V6, trava de escritor, janela do topo, base de PROVA, dispensar APROVA-DIFF, criar instrumento, hook, cron, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, vereditos das portas, defeitos antes/depois, contagem do diff e material para Opus final e APROVA-DIFF. LEI-AKITA, padrão=Single Source of Truth.

## Raspador — fora dos lotes Codex

**Nenhuma alteração prevista.** O raspador já recebe pares `origem:destino`, suporta caminhos de destino em subpastas e aplica o mesmo juiz de nomes e CPF. Basta o publicador criar a pasta de destino e encaminhar os pares de uma fotografia completa. `bin/raspar_publico.py:19-40`

O selo de publicação já percorre os arquivos rastreados pelo Git, incluindo novos caminhos diários. `

[truncado em 20000 de 21566 caracteres]

## 27/12 05:03 · sessao d244f6b76f79 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/colaboradores/services/troca_pelo_chat.py:75

### Decisões

- **H-1.** Aviso do mesmo julgamento acrescentado à ação, preservando a frase original quando não há aviso. R1 e R2. `app/colaboradores/services/troca_pelo_chat.py:75`, `app/escala/regua_defesa.py:317`.
- **H-2.** Alvo do patch corrigido para `django.urls.reverse`, preservando ambas as verificações. R3. `app/core/tests/test_carga_semanal.py:354`.
- **H-3.** Teste da conversa preservado. Acrescentado teste da frase inteira da realocação, com e sem aviso, verificando também a gravação do vínculo. `app/core/tests/test_haiku_cirurgico.py:221`, `app/escala/tests/test_carga_do_tipo.py:538`.

### RED e mutantes

**R1 — Conversa.** A BASE perde o aviso após a confirmação, conforme x_3. O teste exige `44h00` na resposta final. `app/core/tests/test_haiku_cirurgico.py:221`.

Mutante em `app/colaboradores/services/troca_pelo_chat.py:75`.

Antes:

```python
    msg = executar_vinculo(request, colaborador, v)
    aviso = v.get('aviso_carga')
    if aviso:
        msg = f'{msg.rstrip(".")}. {aviso}'
    return msg
```

Depois:

```python
    return executar_vinculo(request, colaborador, v)
```

**R2 — Realocação.** Na BASE, falta a frase do aviso após `Escala vinculada`. A igualdade da mensagem completa deve falhar no caso de 44h. `app/escala/tests/test_carga_do_tipo.py:538`. RED [nao verificado].

Mutante em `app/escala/regua_defesa.py:317`.

Antes:

```python
    aviso = v.get('aviso_carga')
    if aviso:
        msg = f'{msg.rstrip(".")}. {aviso}'
    return True, 'Vinculo realocado para %s a partir de %s.%s' % (te.codigo or te.descricao, hoje.strftime('%d/%m'),
                                                                 (' ' + msg) if msg else '')
```

Depois:

```python
    return True, 'Vinculo realocado para %s a partir de %s.%s' % (te.codigo or te.descricao, hoje.strftime('%d/%m'),
                                                                 (' ' + msg) if msg else '')
```

**R3 — Hub.** A BASE apresenta `AttributeError` no alvo do patch, conforme x_3. Com o alvo corrigido, o mutante abaixo deve provocar `NoReverseMatch` durante a abertura do hub. `app/core/tests/test_carga_semanal.py:368`.

Mutante em `app/templates/core/config/hub.html:46`.

Antes:

```django
        {% url 'core:lista_cargas_semanais' as url_carga_semanal %}
        {% if url_carga_semanal %}
        <a href="{{ url_carga_semanal }}" class="hx-btn justify-start">Carga semanal</a>
        {% endif %}
```

Depois:

```django
        <a href="{% url 'core:lista_cargas_semanais' %}" class="hx-btn justify-start">Carga semanal</a>
```

### Conferência

Sintaxe AST e `git diff --check` passaram nos quatro arquivos autorizados. Execução dos testes, REDs, mutantes e suite [nao verificado]. Certificação pendente pelo Code e opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/vinculo.py:91, testemunha=mesmo julgamento em app/colaboradores/services/vinculo.py:183, RED=R1/R2/R3 acima, quem-mais-le=app/colaboradores/views.py:562 e app/ponto/management/commands/censo_fase_12x36.py:428, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:02 · sessao d40f4c869669 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: resolver a trava dos chamadores em lote antes de S-5 e S-6 | onde: app/chamados/services/vigia_fio.py:640

## Decisões

- **S-1:** removidos `HistoricosDaLeitura`, seus parâmetros e repasses da Resolver. `app/chamados/views_resolver.py:250`
- **S-2:** unificada a rota de `enriquecer_casos`, com inicialização de `julgadas` quando necessário. `app/chamados/services/resolver_caso.py:395`
- **S-3:** removido o reaproveitamento do mapa das cargas. A presença continua sendo julgada pela autoridade de ponto. `app/chamados/services/resolver_caso.py:358`
- **S-4:** aplicado `somente_vida=True` incondicionalmente. `app/chamados/juizes.py:2854`
- **S-5:** interrompida pela existência de chamadores que julgam pessoas em lote. `app/chamados/services/vigia_fio.py:640`
- **S-6:** interrompida conforme a trava da S-5. `app/chamados/juizes.py:2821`
- **S-7:** nenhum corte adicional construído. Ganhos adicionais [não verificado].
- **S-8:** confirmadas as nove utilizações de `_link_da_pagina`, nas linhas 163, 174, 196, 200, 204, 210, 217, 221 e 233. `app/chamados/tests/test_resolver_gaveta.py:163`

## Achado que impede S-5 e S-6

`censo_alcance` reúne os colaboradores retidos de todas as empresas abrangidas e entrega uma única carga da tarefa para esse universo. A primeira chamada de `tarefa()` dispara `_ler_vida()`, que julga as perguntas do lote. A leitura histórica por pessoa multiplicaria consultas nesse consumidor. `app/chamados/services/vigia_fio.py:575`, `:606`, `:640`; `app/chamados/services/tarefa_do_dia.py:702`, `:743`.

Há ainda uma diferença de alimentação. A carga herdada fornece todos os vínculos carregados, enquanto `turnos_do_colab` pede vínculos filtrados pelo período. Equivalência dos resultados [não verificado]. `app/ponto/turnos.py:3335`, `:3372`, `:3228`; `app/escala/alimentacao.py:151`.

O teste `test_rf4_7_c6_reusa_o_cache_da_entrada_publica_turnos` também exige uma única leitura histórica para duas pessoas. `app/ponto/tests/test_juiz_unico_eventos.py:738`.

## S-4 — atributos exigidos da tarefa

| Atributo | Leitor |
|---|---|
| `_cadastro` | `app/chamados/services/carga_pergunta_viva.py:82` |
| `ini` | `app/chamados/services/carga_pergunta_viva.py:83`, `:99` |
| `fim` | `app/chamados/services/carga_pergunta_viva.py:83`, `:100` |
| `agora` | `app/chamados/services/carga_pergunta_viva.py:85` |
| `_trancado` | `app/chamados/services/carga_pergunta_viva.py:88` |

Todos estão presentes no objeto leve. `pergunta_viva` recebe a carga da vida construída a partir deles. `app/chamados/services/tarefa_do_dia.py:1295`; `app/chamados/juizes.py:2857`.

## Censo dos chamadores de produção

| Chamador de `carga_da_vida` fora da Resolver | Pessoas por chamada |
|---|---|
| `CargaDaTarefa._ler_vida` (`app/chamados/services/tarefa_do_dia.py:702`) | N pessoas da tarefa |
| `_ofertas_da_competencia_corrente` (`app/colaboradores/services/calendario.py:282`) | N pessoas da carga recebida |

Entre os consumidores dessas cargas estão:

- `censo` e `censo_alcance`, N pessoas do universo selecionado. `app/chamados/services/vigia_fio.py:389`, `:640`.
- `fora_da_folha`, N retidos da empresa. `app/folha/fora_da_folha.py:242`.
- `medir`, N pessoas do alvo. `app/chamados/services/furo_sem_canal.py:94`.
- `beco_em_lote`, N pessoas por janela. `app/escala/services/cadastro_realidade.py:552`.
- Calendário individual, retenção individual e retrato individual, uma pessoa. `app/colaboradores/services/calendario.py:234`; `app/folha/portas_retencao.py:298`; `app/folha/retrato_folha.py:1220`.
- `diff_e3_sombra`, N pessoas informadas. `app/chamados/management/commands/diff_e3_sombra.py:134`.

Os números efetivos de pessoas em produção são [não verificado].

`perguntas_vivas_em_lote` também é chamado por `competencias_dos_chamados`, cujo universo é o conjunto de chamados recebido. `app/chamados/juizes.py:2757`.

## Selos preservados e adaptados

Em `app/chamados/tests/test_resolver_lista_autoridades.py`:

| Regra antes coberta | Cobertura atual |
|---|---|
| Dia, frase e folha iguais pelo juiz, com contagem do reaproveitamento | `test_ver_todos_mesmo_dia_do_juiz`, linha 60 |
| Paridade da tela, gaveta, competência, ordem e contadores | `test_ver_todos_paridade_com_os_juizes_singulares_e_corte`, linha 108 |
| Virada de dia e batida retratada | `test_1_2_dia_do_juiz_marca_soltas_e_retratadas`, linha 289 |
| Batida posterior ao corte | `test_frase_de_presenca_inclui_batida_posterior_ao_corte`, linha 506 |
| Presença consultada somente quando necessária | Testes das linhas 480 e 489 | [nao verificado]

O teste de blocos mensais permanece com sua exigência original. A unificação da rota passa a expor nele o agrupamento diário que aguarda S-6. `app/chamados/tests/test_resolver_lista_autoridades.py:456`. Resultado em execução [não verificado].

## RED e mutantes para o Code

**1. Descartar julgamentos de perguntas mortas.**  
`app/chamados/juizes.py:2708`

Antes:

```python
        julgadas.update({p.pk: p.pk in vivos for p in pendentes})
        return [p for p in perguntas if julgadas[p.pk]]
```

Mutante:

```python
        julgadas.update({p.pk: True for p in pendentes if p.pk in vivos})
        return [p for p in perguntas if julgadas.get(p.pk)]
```

Selo: `test_julgadas_guardam_tambem_a_pergunta_morta`, linha 191. Deve detectar o segundo julgamento da pergunta morta.

**2. Voltar a julgar todas as candidatas.**  
`app/chamados/services/resolver_caso.py:398`

Antes:

```python
    vivas = _vivas_da_linha(casos, candidatas, agora=agora, julgadas=julgadas)
```

Mutante:

```python
    vivas = perguntas_vivas_em_lote(candidatas, agora=agora, julgadas=julgadas)
```

Selo: `test_enriquecer_sem_julgadas_julga_so_o_que_muda_a_linha`, linha 207.

**3. Voltar à tarefa completa.**  
`app/chamados/juizes.py:2854`

Antes:

```python
                                 somente_vida=True)
```

Mutante:

```python
                                 somente_vida=False)
```

Selo: `test_ver_todos_meses_mortos_nao_abrem_cargas`, linha 77.

**4. Ignorar a batida posterior ao corte.**  
`app/chamados/services/resolver_caso.py:358`, `:415`

Antes:

```python
def _dias_com_batida(colabs):
```

```python
    batidas = list(batidas_apuraveis(None).filter(colaborador_id__in={c.pk for c in colabs}))
```

```python
    com_batida = _dias_com_batida(pares.values()).intersection(pares) if pares else set()
```

Mutante:

```python
def _dias_com_batida(colabs, *, ate=None):
```

```python
    batidas = list(batidas_apuraveis(None).filter(colaborador_id__in={c.pk for c in colabs}))
    if ate is not None:
        batidas = [b for b in batidas if b.timestamp <= ate]
```

```python
    com_batida = _dias_com_batida(pares.values(), ate=agora).intersection(pares) if pares else set()
```

Selo: `test_frase_de_presenca_inclui_batida_posterior_ao_corte`, linha 506.

**5. Atribuir presença de outro dia à pessoa.**  
`app/chamados/services/resolver_caso.py:428`

Antes:

```python
                              sem_batida=(ch.colaborador_id, caso['dia']) not in com_batida)
```

Mutante:

```python
                              sem_batida=not any(cid == ch.colaborador_id for cid, _ in com_batida))
```

Selo: `test_1_2_dia_do_juiz_marca_soltas_e_retratadas`, linha 289.

**6. Tirar o link Próxima.**  
`app/templates/chamados/resolver.html:86`

Antes:

```html
{% if proxima_pagina %}<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>{% endif %}
```

Mutante: remover a linha inteira.

Selo: `app/chamados/tests/test_resolver_gaveta.py:160`.

**7. Tirar o `depois=` do Anterior.**  
`app/templates/chamados/resolver.html:84`

Antes:

```html
{% if tem_anterior %}<a data-anterior data-navegar-lista href="?{{ busca }}{% if pagina_anterior %}&amp;depois={{ pagina_anterior|urlencode }}{% endif %}">Anterior</a>{% endif %}
```

Mutante:

```html
{% if tem_anterior %}<a data-anterior data-navegar-lista href="?{{ busca }}">Anterior</a>{% endif %}
```

Selo: `app/chamados/tests/test_resolver_gaveta.py:206`.

**8. Mostrar Próxima na última página.**  
`app/templates/chamados/resolver.html:86`

Antes:

```html
{% if proxima_pagina %}<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>{% endif %}
```

Mutante:

```html
<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>
```

Selo: `app/chamados/tests/test_resolver_gaveta.py:204`.

**Pendentes pela trava:** RED de três pessoas para uma na S-5 e de uma carga por mês na S-6. `app/chamados/services/carga_pergunta_viva.py:161`; `app/chamados/juizes.py:2814`.

## Situação da entrega

Seis arquivos de `app/chamados/` alterados. Sintaxe conferida por AST e `git diff --check` sem apontamentos.

Suíte, execução dos mutantes, paridade integral e meta de 21 segundos [não verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver_caso.py:383, testemunha=app/ponto/turnos.py:3071, RED=app/chamados/tests/test_resolver_lista_autoridades.py:207, quem-mais-le=app/chamados/services/tarefa_do_dia.py:702 e app/colaboradores/services/calendario.py:282, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:00 · sessao 22b6b2e2685b · - · - · origem=Ronald (tmux)

- Leitor comum em `app/core/esteira_vigia.py:27–47,819–851`. Já roda no host sem Django (`bin/vigia_esteira.sh:11`) e é importado por `bin/disjuntor.py:274–283`, `bin/disco_estado.py:449–458`, `bin/esteira_classes.py:120–123` e `app/core/integrador_lote.py:617`. O `_ler` atual engole OSError, portanto precisa de uma porta própria de leitura histórica (`app/core/esteira_vigia.py:108–113`).
- RC usa apenas datas civis abrangidas pelas últimas 24 h, incluindo viradas excepcionais de data (`bin/rc_sem_colher.py:155,238–260`; `bin/tests/test_rc_sem_colher.sh:373–390`). Somente os três julgamentos de marcas recebem histórico; o topo continua exclusivamente vivo (`bin/rc_sem_colher.py:901–907`). Erro de leitura encerra com rc 1 antes dos vereditos (`bin/rc_sem_colher.py:225–226,892–893,908–926`).
- Colheita precisa de todo o histórico para idempotência e conflitos, preservando o texto físico vivo na escrita (`bin/colher_rc.py:35–42,86–134,146–168`). Erros conservam as recusas atuais (`bin/colher_rc.py:179–186`).
- RC deve integrar o último lote, pois seu selo pétreo copia apenas módulos de `bin/` e possui mutantes dependentes dos literais atuais (`bin/tests/test_rc_sem_colher.sh:82,96–97,1476,1499`). A fixture isolada também exige ajuste (`bin/tests/test_rc_sem_colher_trava_vencida.sh:40–69`). Colheita pode preceder esse lote usando `bin/tests/test_colher_rc.sh:50–109`.
- `gerar_estado` já lê a trilha e a fotografia, dispensando alteração (`bin/gerar_estado.py:276–282,302–303`).
- Implementação externa de verordem, vercode, verpouso e vercota [nao verificado].

## 27/12 05:00 · sessao 6013404e1151 · - · - · origem=Ronald (tmux)

- Inventário deve aceitar `relato/AAAA-MM-DD.md:N`, com número físico e ID inteiro. Referências obsoletas permanecem incertas. O reendereçamento da GRADE fica na fatia 2. `bin/gerar_inventario.py:376-430,451-466`.
- Registro da Fatia 2 e selo AST devem migrar juntos, preservando todos os tokens e a antivacuidade. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236-282`, `bin/tests/test_relato_guarda_pedido_de_patch.sh:38-130,143-208,261-329`.
- Selo de data deve conservar a autoria original dos títulos deslocados, comprovada mediante fixture Git real, incluindo títulos repetidos e virada de ano. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-119,172-258`. Atribuição segura pelo blame entre arquivos [não verificado].
- Selos acima não apresentam nomes da lista fechada na cópia atual. Classificação do diff futuro [não verificado]. `bin/codex_pergunta.sh:345-358,406-416`.
- Marcadores SEUS-CORTES permanecem no vivo. `bin/gerar_cortes.py:117-136`, `bin/tests/test_cortes_registrados.sh:18`.
- Reserva proposta: 35 linhas de código e 205 de testes para inventário, registro e data. Estimativa [não verificado]. [nao verificado]

## 27/12 05:00 · sessao 7687c0462eea · - · - · origem=Ronald (tmux)

- B3 fotografa o vivo inteiro, mas julga somente o bloco do topo. Preservar janela, mtime e perguntas abertas exclusivamente do vivo. Buscar nos diários somente respostas elegíveis, preservando SHA, fotografia inicial, consumo e aprovação posterior. [bin/disjuntor.py:1228-1356,1375-1405,1995-2018,2074-2123]
- A elegibilidade começa no disparo ou na última reprovação DESENHO. Como a data do arquivo diário ainda não garante a data da resposta, limitar pelo carimbo do aval após ler o histórico. [bin/disjuntor.py:1250-1299]
- DESPACHO precisa do histórico inteiro. Erro de leitura impede conceder a exceção. [bin/disjuntor.py:4152-4185]
- Stop delega a prova ao checador existente, bloqueando quando ele falha. Os demais julgamentos do topo continuam exclusivos do vivo. [bin/hook_stop_fila1.py:518-590,1732-1778,1827-1862]
- Selos do último lote: `test_b3_solta_sozinho.sh:403-501`, `test_disjuntor.sh:1005-1014`, `test_agente_no_modelo.sh:222-246`, `test_relato_prova_no_stop.sh:20-42`.
- Petrea exige mão única, Opus final e APROVA-DIFF. [CLAUDE.md:344-354] [bin/codex_pergunta.sh:324-358,406-416]

Estimativa para o último lote: 100 linhas de código e 130 de testes, execução [nao verificado]. [nao verificado]

## 27/12 04:53 · sessao 88ddc1374257 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suite | onde: app/folha/tests/test_smoke_gestao_folha.py:597

- **K-1:** Ambas as classes apontam `STATIC_ROOT` para a fonte da cópia (`app/folha/tests/test_smoke_gestao_folha.py:597` e `:970`).
- **K-2:** Novo teste compara byte a byte o JavaScript carregado pelas duas cascas com a fonte da cópia (`app/folha/tests/test_smoke_gestao_folha.py:607-632`).
- **K-3:** As exigências anteriores de ausência de erros foram preservadas (`app/folha/tests/test_smoke_gestao_folha.py:646`, `:796` e `:1147`).

**Defeito corrigido** (`app/folha/tests/test_smoke_gestao_folha.py`).

Antes:

```python
class SmokeGestaoFolhaTest(BaseGestao):
```

```python
class SmokeGestaoTxtTest(CenarioTxt, TestCase):
```

Depois:

```python
@override_settings(STATIC_ROOT=Path(__file__).resolve().parents[2] / 'static')
class SmokeGestaoFolhaTest(BaseGestao):
```

```python
@override_settings(STATIC_ROOT=Path(__file__).resolve().parents[2] / 'static')
class SmokeGestaoTxtTest(CenarioTxt, TestCase):
```

**Mutante:** substituir `static` por `staticfiles` no decorador da linha 597, usando o publicado sem o conserto. Falha esperada na comparação dos bytes da linha 628. RED e mutante [nao verificado]. [nao verificado]

**Arquivos exclusivos do publicado:** nenhum identificado nas referências estáticas inspecionadas (`app/templates/base.html:8-88`, `app/templates/base_app.html:8-80`). Requisições efetivas [nao verificado].

AST e `git diff --check` passaram. Suite e navegador [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/tests/test_smoke_gestao_folha.py:597, testemunha=app/core/tests/test_smoke_chromium.py:93, RED=app/folha/tests/test_smoke_gestao_folha.py:607, quem-mais-le=SmokeGestaoFolhaTest e SmokeGestaoTxtTest, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:51 · sessao da01b00784ff · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite; opus verificar | onde: app/templates/ponto/partials/_troca_de_plantao.html:24

- **H-1.** Causa localizada: `sr` incrementa `requestCount`, `_t` chama `Ne`, que apaga a contagem, e `lr` decrementa zero para −1, mantendo a trava. (`app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:143-145`).
- **H-2.** Fieldset `#troca-trava` envolve `#troca-conferencia`, com borda, margem e padding zerados. (`app/templates/ponto/partials/_troca_de_plantao.html:24,43`).
- **H-3.** Comentário registra a regra e sua causa. (`app/templates/ponto/partials/_troca_de_plantao.html:3`).
- **H-4.** Roteiro nas duas cascas ampliado para conferir trava, destrava, conferências simultâneas, envio, recusa e nova confirmação. Usa o prazo comum de 110 segundos. (`app/ponto/tests/test_o10d_troca_no_navegador.py:72,98-165,229,232`).
- **H-5.** Selo `test_nenhum_alvo_por_id_e_tambem_area_travada` percorre os templates e cobra interseção vazia entre os IDs de alvo e trava. (`app/ponto/tests/test_o10d_troca_no_navegador.py:263-271`).

### Mutantes para o RED-CERTO

**1. Voltar a travar o próprio alvo** (`app/templates/ponto/partials/_troca_de_plantao.html:24`).

Antes:
```html
hx-target="#troca-conferencia" hx-disabled-elt="#troca-trava"
```
Depois:
```html
hx-target="#troca-conferencia" hx-disabled-elt="#troca-conferencia"
```

RED esperado: interseção proibida no selo H-5. O roteiro também deve detectar a ausência de trava efetiva no botão. (`app/ponto/tests/test_o10d_troca_no_navegador.py:110,271`) [nao verificado].

**2. Retirar a trava** (`app/templates/ponto/partials/_troca_de_plantao.html:24`).

Antes:
```html
hx-target="#troca-conferencia" hx-disabled-elt="#troca-trava"
```
Depois:
```html
hx-target="#troca-conferencia"
```

RED esperado: «Confirmar deve ficar travado e não enviar pedido durante a nova conferência». (`app/ponto/tests/test_o10d_troca_no_navegador.py:110`) [nao verificado].

**3. Travar somente o botão** (`app/templates/ponto/partials/_troca_de_plantao.html:24`).

Antes:
```html
hx-disabled-elt="#troca-trava"
```
Depois:
```html
hx-disabled-elt="#troca-confirmar"
```

RED esperado: «Confirmar deve continuar travado com uma conferência pendente». (`app/ponto/tests/test_o10d_troca_no_navegador.py:131`) [nao verificado].

**Validação:** AST Python e `git diff --check` passaram. Suite, navegador e mutantes aguardam certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/ponto/partials/_troca_de_plantao.html:24, testemunha=app/core/tests/vendor/htmx-1.9.10.min.js:1, RED=app/ponto/tests/test_o10d_troca_no_navegador.py:232,263, quem-mais-le=app/core/tests/test_smoke_resolver_portas.py:1128,1185, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:51 · sessao 095f8648006a · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutante e suite; opus verificar | onde: app/templates/core/partials/_supervisores_linha.html:2

- **C-1.** Causa confirmada. `guardarFoco` encontra a linha como lista (:279), chama `ondeEstaOFoco` (:284) e acessa o `dataset` de uma praça inexistente (`_supervisores_script.html:87`).
- **C-2.** Quantidade renomeada para `data-total-postos` na origem e no único leitor (`_supervisores_linha.html:2`, `_supervisores_script.html:117`).
- **C-3.** Censo completo. Escritores das listas em `_supervisores_quadros.html:61,77`. Leitores em `_supervisores_script.html:65,125,279,283,366,445,460` e `test_smoke_supervisao_campo.py:63,64,67,122,166,292,305,548,571,608,632,657,691,698,989,1089`.
- **C-4.** O roteiro existente passou a exigir o foco no botão do supervisor Bruno após a releitura (`test_smoke_supervisao_campo.py:1039–1042,1077`). [nao verificado]
- **C-5.** Selo do HTML entregue pelo servidor nas duas cascas exige exatamente as listas `dele` e `postos` (`test_smoke_supervisao_campo.py:1081–1090`).

**Defeito e mutante**, em `_supervisores_linha.html:2`.

Antes:
```html
data-postos="{{ carga.postos }}"
```

Depois:
```html
data-total-postos="{{ carga.postos }}"
```

Mutante a plantar: restaurar somente o trecho anterior. O selo `test_data_postos_identifica_so_as_duas_listas` deverá falhar pelo atributo excedente (`test_smoke_supervisao_campo.py:1089`). RED original registrado em `x_1_a_queda.txt:1`. Execução dos testes e do mutante pendente [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_linha.html:2, testemunha=app/templates/core/partials/_supervisores_script.html:117, RED=app/core/tests/test_smoke_supervisao_campo.py:979,1081, quem-mais-le=censo C-3, juizes novos=0, padrao=Single Source of Truth

## 27/12 04:48 · sessao 5f036d3b3497 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/core/tests/test_smoke_resolver.py:226

- D-1. Texto completo conforme a medição de HE de cada cena. `app/core/tests/test_smoke_resolver.py:98`
- D-2. Comparação integral do `title` antes e depois do ato. `app/core/tests/test_smoke_resolver.py:138` e `:226`
- D-3. HE cobra dois dias antes e exatamente um dia depois. `app/core/tests/test_smoke_resolver.py:137` e `:224`
- D-4. Comparação com a dica de uma nova leitura do servidor. Na falha de releitura, conserva a expectativa anterior ao ato. `app/core/tests/test_smoke_resolver.py:227` e `:298`

**Mutantes para o Code plantar individualmente**

1. Voltar a mostrar zero sem medição. `app/chamados/views_resolver.py:182`

   Antes:
   ```python
   if he_medicao in ('medida', 'mista'):
   ```
   Depois:
   ```python
   if he_medicao in ('medida', 'mista', 'ausente', 'sem_recorte'):
   ```
   Cobra `test_so_responder_mantem_a_pessoa_e_os_numeros`. `app/core/tests/test_smoke_resolver.py:375`

2. Deixar de atualizar o título. `app/templates/chamados/partials/_js_resolver.html:358`

   Antes:
   ```javascript
   pilula.title = pilula.dataset.dica.replace('{chamados}', pilula.dataset.dicaChamados)
     .replace('{he}', pilula.dataset.dicaHe).replace('{plural}', pilula.dataset.dicaHe === '1' ? '' : 's') +
     pilula.dataset.dicaResto;
   ```
   Depois:
   ```javascript
   pilula.title = pilula.title;
   ```
   Cobra `test_validar_a_batida_reduz_pilula_retira_linha_e_abre_proxima`. `app/core/tests/test_smoke_resolver.py:331`

3. Contar HE como chamado. `app/templates/chamados/partials/_js_resolver.html:357`

   Antes:
   ```javascript
   pilula.dataset.dicaChamados = Number(pilula.dataset.dicaChamados) + delta - he;
   ```
   Depois:
   ```javascript
   pilula.dataset.dicaChamados = Number(pilula.dataset.dicaChamados) + delta;
   ```
   Cobra `test_he_de_16_e_17_autoriza_e_abre_a_seguinte_com_recusa_antes`. `app/core/tests/test_smoke_resolver.py:315`

Apenas o arquivo de teste foi alterado. Sintaxe Python, JavaScript e `git diff --check` conferidos. [nao verificado]

Suite e morte dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

LEI-AKITA: padrao=n/a (instrumento).

## 27/12 04:46 · sessao 57244d736c2c · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/pautas/tests/test_smoke_clique_pauta_cancelar.py:99

- **Cancelar** — `test_smoke_clique_pauta_cancelar.py:64-100`. Observa a montagem da lista e termina após a captura do POST ou `SEM-BOTAO`. Espera fixa de 0 ms. Mutante de negócio: exibir Cancelar na pauta feita (`:158`).
- **Escrever** — `test_smoke_clique_pauta_escrever.py:68-120`. Aguarda a aplicação da busca, inclusive vazia, antes de enviar. Permanece o debounce real de 250 ms (`app/templates/core/_copiloto.html:530`). Mutante: enviar sem âncora (`:183` do teste).
- **Feita** — `test_smoke_clique_pauta_feita.py:66-104`. Aguarda a lista, preserva os rótulos do diagnóstico e termina após o gesto. Espera fixa de 0 ms. Mutante: permitir concluir pela remetente (`:167`).
- **Lida** — `test_smoke_clique_pauta_lida.py:75-133`. Termina após a captura do gesto, preservando o observador e as subabas. Espera fixa de 0 ms. Mutante: reabrir Pra mim (`:143`).

**Defeitos a plantar pelo verificador**

| Arquivo entregue | Antes, literal | Depois, mutante |
|---|---|---|
| `test_smoke_clique_pauta_cancelar.py:86` | `observa.observe(lista, {childList: true});` | `termina('SEM-BOTAO');` |
| `test_smoke_clique_pauta_escrever.py:104` | `observa.observe(achados, {childList: true});` | `termina(JSON.stringify(window.__postado));` |
| `test_smoke_clique_pauta_feita.py:90` | `observa.observe(lista, {childList: true});` | `termina('SEM-BOTAO []');` |
| `test_smoke_clique_pauta_lida.py:112` | `if (sub.getAttribute('aria-selected') === 'true') clicaLinha();` | `if (sub.getAttribute('aria-selected') === 'true') aoCarregar(sub, clicaLinha);` |

Os resultados dos mutantes e da suíte estão [nao verificado]. [nao verificado]

**Total previsto de aberturas — 10**, conforme os quatro conjuntos de testes preservados. As classes de teste foram conferidas por AST e permanecem idênticas à base. Sintaxe JavaScript [nao verificado], pois Node está indisponível na cópia. [nao verificado]

LEI-AKITA: origem=app/pautas/tests/test_smoke_clique_pauta_lida.py:89-107, testemunha=app/core/tests/test_smoke_chromium.py:144-181, RED=app/core/tests/test_smoke_veredito_encerra.py:183-189 e mutantes acima [nao verificado], quem-mais-le=quatro portas do lote 2E, juizes novos=0, padrao=n/a (instrumento)

## 27/12 04:45 · sessao 63819fec808f · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code verificar RED, mutante e suite | onde: app/ponto/tests/test_smoke_clique_tipo_ausencia.py:96

- `clica` — migrada para `abre_por_veredito`, com ID e cenário originais, prazo de 120 s e observação de 0 ms. Terminal após captura do clique ou diagnóstico negativo. Restam até 980 ms programados para localizar o formulário. Mutante: permitir postagem sem nome. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:41-109`.

**Total: 3 aberturas**, com as asserções originais preservadas. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:136-163`.

**Mutante a plantar** em `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:72-73`.

Trecho entregue:

```javascript
      b.click();
      conclui();
```

Trecho mutado:

```javascript
      f.noValidate = true;
      b.click();
      conclui();
```

RED esperado: postagem sem nome produz JSON e viola a exigência de `SEM-POST` da linha 149. Execução do RED e da suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_smoke_clique_tipo_ausencia.py:41-109, testemunha=app/core/tests/test_smoke_chromium.py:144-181, RED=app/ponto/tests/test_smoke_clique_tipo_ausencia.py:146 [nao verificado], quem-mais-le=3 chamadas nas linhas 137,147,156, juizes novos=0, padrao=n/a (instrumento)

## 27/12 04:43 · sessao fe6aab1e950b · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code validar suíte, RED e mutantes | onde: app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:83

- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:83` — 3 aberturas. Terminal após clique ou ausência de formulário/botão. Espera adicional configurada em 0 ms. Mutante sem validação da data deve derrubar o teste da linha 131.
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:76` — 2 aberturas. Mesmo protocolo terminal, 0 ms de observação. Mutante sem validação do motivo deve derrubar o teste da linha 121.
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:73` — 3 aberturas. Mesmo protocolo terminal, 0 ms de observação. Mutante que seleciona sempre o primeiro item deve derrubar uma das asserções das linhas 125-131.

**Total: 8 aberturas.** Prazo original de 120 s por abertura e orçamento de recolhimento de 5 s (`app/core/tests/smoke_processo.py:14-16,114-123`).

**Mutantes para o Code**

`app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:59`

```diff
-  b.click();
+  f.querySelector('input[name="data"]').required = false; b.click();
```

`app/chamados/tests/test_smoke_clique_regularizacao_criar.py:60`

```diff
-  b.click();
+  f.querySelector('textarea[name="motivo"]').required = false; b.click();
```

`app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:45`

```diff
-  var f = document.querySelector('form[action="%(action)s"]');
+  var f = document.querySelector('form[action*="/regularizacao/item/"][action$="/del/"]');
```

`git diff --check` passou. Suíte, RED, mutantes e duração real [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_chromium.py:144, testemunha=app/core/tests/smoke_feriado_chromium.js:315-328, RED=três MORDE acima [nao verificado], quem-mais-le=3 portas e 8 aberturas, juizes novos=0, padrao=n/a (instrumento)

## 27/12 04:41 · sessao b2b595291ec3 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte, RED e mutantes [nao verificado] | onde: app/core/tests/test_smoke_chromium.py:144

### Portas migradas e mutantes propostos

- `app/core/tests/test_selo_popover_acao.py:162` — 3 aberturas. Terminal após `toggle` e geometria medida. Espera fixa: 0 ms. Mutante em `:175`, painel cravado sem componente. Antes `med = self._mede(True, vw, vh)` → depois `med = self._mede(False, vw, vh, lado_cravado='left')`.
- `app/core/tests/test_smoke_clique_excluir_feriado.py:80` — 3 aberturas. Terminal após resposta à caixa e suas microtarefas, ou ausência do botão. Espera: 50 ms por confirmação. Mutante em `:65`, cancelar e postar. Antes `document.getElementById('%(botao)s').click();` → depois `document.getElementById('hx-confirma-sim').click();`.
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:94` — 6 aberturas. Terminal após renomeação, resposta à caixa ou resultado negativo observado. Espera: até 50 ms por abertura. Mutante em `:78`, cancelar e excluir. Antes `document.getElementById(%(botao)s).click();` → depois `document.getElementById('hx-confirma-sim').click();`.
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:94` — 6 aberturas. Terminal após captura do POST, cancelamento ou ausência de controle. Espera: até 50 ms por abertura. Mutante em `:78`, cancelar e desativar. Antes `document.getElementById(%(botao)s).click();` → depois `document.getElementById('hx-confirma-sim').click();`.
- `app/core/tests/test_smoke_clique_ia_perguntar.py:161` — 4 aberturas. Terminal após conclusão observada e segundo Enter. Espera: 400 ms exclusivamente no cenário de espaços. Mutante em `:132`, destravar prematuramente. Antes `txt.value = %(segunda)s;` → depois `env.disabled = false; txt.value = %(segunda)s;`.
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:86` — 5 aberturas. Terminal após montagem da tabela e clique, inclusive ausência de caixa do setor inativo. Espera fixa: 0 ms. Mutante em `:69`, inverter o valor enviado. Antes `c.click();` → depois `c.checked = !c.checked; c.click();`.
- `app/core/tests/test_smoke_retratar_1366.py:99` — 2 aberturas. Terminal após medir e fechar todos os painéis pelos eventos `toggle`. Espera fixa: 0 ms. Mutante em `:46`, excluir o painel de retratar da medição. Antes `var dets = Array.prototype.slice.call(document.querySelectorAll('details[data-popover-acao]'));` → depois `var dets = Array.prototype.slice.call(document.querySelectorAll('details[data-popover-acao]')).filter(d => !d.querySelector('[action*="/retratar/"]'));`.
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:28` — 11 aberturas. Terminal após escrita final de cada cenário. Espera original simulada preservada, prazo externo de 60 s. Mutante em `:373`, manter botão desabilitado após recusa. Antes `try {await tentativa;} catch(e){excecao=String(e);}` → depois `try {await tentativa;} catch(e){excecao=String(e);} if(visivel('erro-5')) botao.disabled=true;`.
- `app/core/tests/test_volta_ao_contexto_chromium.py:71` — 1 abertura. Terminal após os quadros agendados e os três gestos. URI completa preservada, espera fixa de 0 ms e prazo externo de 60 s. Mutante em `:58`, omitir envio programático. Antes `ato.submit();` → depois `// ato.submit();`.

**Total:** 41 aberturas previstas, nove portas usando `abre_por_veredito` com `observacao_ms=0`, conforme os pontos acima.

Inspeção estática do diff, AST e interpolação das sondas concluída nos nove arquivos. `git diff --check` sem apontamentos. Suíte, navegador, RED e morte dos mutantes [nao verificado], conforme o rito reservado ao Code. [nao verificado]

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:315-326, testemunha=app/core/tests/test_smoke_chromium.py:144-182, RED=app/core/tests/test_smoke_veredito_encerra.py:187-216 [nao verificado], quem-mais-le=9 portas acima, juizes novos=0, padrao=n/a (instrumento).

## 27/12 04:35 · sessao b9e9d81f1962 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite, RED e mutantes na sessão | onde: app/core/tests/test_smoke_veredito_encerra.py:183

### Lote 2A

Cada mutante abaixo apresenta o trecho original e sua substituição proposta. O RED indicado aguarda execução [nao verificado].

- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:70` — Migrado para `abre_por_veredito`. Mutante em `:53`, `pares.push([k, val]);` → `if (k !== 'app') pares.push([k, val]);`. RED esperado em `:128`. **4 aberturas**.
- `app/core/tests/test_smoke_clique_comunicado_criar.py:69` — Migrado para `abre_por_veredito`. Mutante em `:45`, `campos[k] = String(val);` → `if (k !== 'titulo') campos[k] = String(val);`. RED esperado em `:105-108`. **2 aberturas**.
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:70` — Migrado para `abre_por_veredito`. Mutante em `:50`, `s.textContent.trim() === %(titulo)s` → `s.textContent.trim() !== %(titulo)s`. RED esperado em `:101`. **2 aberturas**.
- `app/core/tests/test_smoke_clique_console_sininho.py:73` — Migrado para `abre_por_veredito`. Mutante em `:46`, `campos[k] = String(val);` → `if (k !== 'voltar') campos[k] = String(val);`. RED esperado em `:114`. **2 aberturas**.
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:74` — Migrado para `abre_por_veredito`. Mutante em `:57`, `emp.value = %(emp)s;` → `emp.selectedIndex = 0;`. RED esperado em `:107-124`. **3 aberturas**.
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:75` — Migrado para `abre_por_veredito`. Mutante em `:48`, `body: opts.body || ''` → `body: (opts.body || '').replace(/&perfil=[^&]*/, '')`. RED esperado em `:111-121`. **4 aberturas**.
- `app/core/tests/test_smoke_clique_feriado_form.py:73` — Migrado para `abre_por_veredito`. Mutante em `:48`, `(campos[k] = campos[k] || []).push(String(val));` → `if (k !== 'fonte') (campos[k] = campos[k] || []).push(String(val));`. RED esperado em `:116`. **3 aberturas**.
- `app/core/tests/test_smoke_clique_grupo_criar.py:76` — Migrado para `abre_por_veredito`. Mutante em `:60`, `o.selected = (o.value === %(membro)s);` → `o.selected = false;`. RED esperado em `:116`. **2 aberturas**.
- `app/core/tests/test_smoke_clique_grupo_salvar.py:83` — Migrado para `abre_por_veredito`. Mutante em `:63`, `if (membros !== null) {` → `if (membros === null) membros = []; if (membros !== null) {`. RED esperado em `:142-144`. **3 aberturas**.
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:85` — Migrado para `abre_por_veredito`. Mutante em `:68`, `if (%(clicar)s) { alvo.click(); }` → `if (%(clicar)s) { alvo.click(); } alvo.checked = true;`. RED esperado em `:137`. **2 aberturas**.
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:69` — Migrado para `abre_por_veredito`. Mutante em `:49`, `body: opts.body || ''` → `body: 'setor_id=&acao=add'`. RED esperado em `:109`. **3 aberturas**.

### Conferência estática

- **11 portas migradas, 30 aberturas previstas**, conforme os leitores acima.
- Sondas, classes de teste, asserções e reenvios pelo Client preservados na comparação sintática com a base, nos onze arquivos acima. [nao verificado]
- Prazo original de 120 s, leitura terminal com `observacao_ms=0` e decodificação com `html.unescape` preservados (`app/core/tests/smoke_processo.py:12`, `app/core/tests/test_smoke_chromium.py:144-181`, `app/core/tests/test_smoke_clique_comunicado_confirmar.py:70-74`).
- Equivalência dos resultados, execução da suíte e morte dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_chromium.py:144, testemunha=app/core/tests/smoke_feriado_chromium.js:73, RED=app/core/tests/test_smoke_veredito_encerra.py:183 [nao verificado], quem-mais-le=censo x_2 seção 3, juizes novos=0, padrao=n/a (instrumento)

## 27/12 04:34 · sessao 60292661c32d · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, suite e sonda dos 21 s | onde: app/chamados/tests/test_resolver_lista_autoridades.py:39

### Decisões construídas

- **P-1:** seleção das perguntas do dia para a frase e o aparelho, com ampliação aos outros dias quando nenhuma está viva. A competência usa o container e o corte da competência exibida. Testes R1 e R4. `app/chamados/services/resolver_caso.py:404`, `app/chamados/juizes.py:2723`.
- **P-2:** os vereditos positivos e negativos de C6 seguem da fila ao enriquecimento pelo parâmetro `julgadas`, com o mesmo `agora`. Teste R1. `app/chamados/views_resolver.py:252`, `app/chamados/juizes.py:2695`.
- **P-3:** `HistoricosDaLeitura` guarda os julgamentos integrais por colaborador. O mesmo julgamento serve aos recortes posteriores quando os insumos coincidem. Testes R2 e R3. `app/ponto/turnos.py:3071`, `app/ponto/turnos.py:3257`.
- **P-4:** `com_resposta` conserva sua leitura porque consulta também respostas de perguntas mortas, necessárias à última resposta do colaborador. C6 consulta suas candidatas à vitalidade. `app/chamados/services/resolver.py:172`, `app/chamados/juizes.py:2680`.
- **P-5:** as autoridades de dia, vitalidade, competência e folha paga continuam sendo chamadas. R3 confere frase, competência exibida, aparelho, folha paga, dia, ordem e contagem. `app/chamados/tests/test_resolver_lista_autoridades.py:112`.
- **P-6:** a gaveta recebe os mesmos parâmetros da abertura e usa o mesmo enriquecimento. R3 compara seu primeiro caso com a linha da lista. `app/chamados/views_resolver.py:319`, `app/chamados/tests/test_resolver_lista_autoridades.py:186`. Tempo da gaveta [nao verificado].

### Chamadores e parâmetros

| Função | Chamadores e alimentação |
|---|---|
| `fila`, `da_pessoa` | `pagina` e `pessoa` entregam `julgadas` e `historico`. `app/chamados/views_resolver.py:253`, `:320` |
| `_enriquecer`, `enriquecer_casos` | Página e gaveta entregam os mesmos objetos criados na borda. Chamadas avulsas conservam os parâmetros opcionais. `app/chamados/views_resolver.py:271`, `:323`, `app/chamados/services/resolver_caso.py:422` |
| `_com_dia` | `fila` e `da_pessoa` entregam `historico`. `app/chamados/services/resolver.py:137`, `:235` |
| `dias_do_fato` | `_com_dia` e `competencias_dos_chamados` encaminham `historico`. Os leitores de fila por causa, juízes do dia, propositor, feriado e comandos continuam usando o parâmetro padrão. `app/chamados/juizes.py:2756`, `app/chamados/services/fila_por_causa.py:162`, `:319`, `:367`, `app/chamados/services/juizes_do_dia.py:95`, `app/escala/services/propositor.py:633`, `app/colaboradores/services/feriado_do_posto.py:255`, `app/chamados/management/commands/nomear_marco_por_lampada.py:51`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:102`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:142`, `app/ponto/management/commands/curar_residuo_bug115.py:77` |
| `chamados_de_folha_paga` | `fila` e `da_pessoa` encaminham `julgadas` e `historico`. `app/chamados/services/resolver.py:139`, `:237` |
| `_pergunta_viva_mais_nova`, `_dias_com_pergunta_viva` | Folha paga e seleção da competência da página encaminham os resultados já julgados. A página fornece também as candidatas já carregadas. `app/chamados/juizes.py:2747`, `:2812`, `:2823` |
| `perguntas_vivas_em_lote`, `_perguntas_vivas_por_bloco` | Recebem o agrupamento por dia ou mês, os vereditos anteriores e o histórico da abertura. `app/chamados/services/resolver_caso.py:411`, `:416`, `app/chamados/juizes.py:2704`, `:2759`, `:2841` |
| `competencias_dos_chamados` | `enriquecer_casos` fornece dias, ausências e as perguntas julgadas que determinam a competência exibida. `app/chamados/services/resolver_caso.py:448` |
| `carga_da_tarefa` | O carregador de C6 usa `somente_vida=True` na abertura. Os leitores da tarefa integral usam o padrão. `app/chamados/juizes.py:2855`, `app/chamados/services/furo_sem_canal.py:94`, `app/chamados/services/vigia_fio.py:389`, `:640`, `app/chamados/services/tarefa_do_dia.py:1308`, `app/colaboradores/services/calendario.py:234`, `app/escala/services/cadastro_realidade.py:552`, `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/folha/retrato_folha.py:1220`, `app/chamados/management/commands/diff_e3_sombra.py:134` |
| `carga_da_vida` | O carregador de C6 fornece `historico`. Tarefa integral e calendário usam o padrão. `app/chamados/juizes.py:2858`, `app/chamados/services/tarefa_do_dia.py:702`, `app/colaboradores/services/calendario.py:282` |
| `_dias_com_batida_da_pagina`, `_dias_com_batida` | Recebem o histórico do enriquecimento. `app/chamados/services/resolver_caso.py:373`, `:459` |
| `dias_das_batidas_identificadas` | Recebe `historico` dos dois degraus de dia do fato e da presença na página. Os demais leitores usam o padrão. `app/chamados/juizes.py:58`, `:202`, `:233`, `app/chamados/services/resolver_caso.py:362`, `app/chamados/services/desvio_escala.py:68`, `:123`, `app/chamados/services/passivo_validado.py:644`, `app/ponto/services/flip_auto.py:59` |
| `_carregar_dias_das_batidas` | O leitor por PK e `_turnos_e_dias` encaminham `historico`. Os demais chamadores usam o padrão. `app/ponto/turnos.py:1880`, `:3065`, `:3094`, `:3125`, `:3162`, `:3305`, `:3307`, `:3409`, `:3418`, `:3434`, `app/colaboradores/services/calendario.py:170`, `app/ponto/management/commands/reconciliar_grade.py:105` |
| `CargaDaJanela` | `CargaDaVida` fornece `historico`. Os demais construtores usam o padrão. `app/chamados/services/carga_pergunta_viva.py:82`, `app/chamados/services/tarefa_do_dia.py:579`, `app/chamados/services/fabrica_da_celula.py:393`, `app/core/services/painel_op.py:299`, `app/relatorios/furos.py:147`, `app/api/views.py:1477`, `app/ponto/status_dia.py:275`, `app/colaboradores/services/calendario.py:429`, `app/escala/services/furos_diarios.py:274`, `app/escala/services/cadastro_realidade.py:1352`, `app/escala/services/previsto_cego.py:155`, `app/ponto/supra_juiz.py:233`, `app/ponto/services/espelho.py:181` |

### Prova do reaproveitamento

- **Batidas:** ambos os caminhos passam por `batidas_apuraveis`. A igualdade compara os campos das marcas, na ordem recebida pelo juiz. Um corte pode compartilhar o julgamento sem corte quando o conjunto efetivamente recebido é igual. `app/ponto/turnos.py:2997`, `:3085`, `:3192`, `:3266`.
- **Células:** o carregador lê as células gravadas e recorta o envelope histórico da pessoa antes do julgamento. Seus campos integram a comparação, inclusive DNA e ata. `app/ponto/turnos.py:3232`, `:3257`.
- **Vínculos:** existe diferença entre os caminhos. O leitor por PK carrega os candidatos do envelope histórico e suas geradoras. C6 fornece todos os vínculos do colaborador, inclusive vínculos fora do envelope. A igualdade compara os vínculos efetivamente apresentados e seus tipos de escala. Insumos diferentes levam a outro julgamento. `app/ponto/turnos.py:3249`, `:3370`, `:3085`, `:3266`.
- **Período:** a resposta integral é guardada antes da seleção das PKs e dos turnos apresentados. Tentativas reapresentadas e eventos de batida ficam fora desse reaproveitamento. `app/ponto/turnos.py:3258`, `:3275`, `:3278`.

R3 monta expressamente a diferença de vínculos com um vínculo inativo futuro e exige dois julgamentos. Também confere a marca posterior ao corte. `app/chamados/tests/test_resolver_lista_autoridades.py:198`.

### RED-CERTO

Motivos previstos para as quedas na BASE, sujeitos à execução pelo Code.

| RED | Motivo da queda | Teste | [nao verificado]
|---|---|---|
| R1 | A folha paga julga a pergunta mais nova e o enriquecimento volta a julgá-la, juntamente com perguntas que não alteram a linha. | `app/chamados/tests/test_resolver_lista_autoridades.py:39` |
| R2 | O histórico da mesma pessoa é pedido pelo dia identificado, pelo dia fraco, pela folha e pela apresentação. O teste conta as chamadas reais ao juiz puro a partir do GET. | `app/chamados/tests/test_resolver_lista_autoridades.py:60` |
| R3 | A BASE julga a pergunta irrelevante do container ligada ao fio de outro chamado. O teste também confronta a apresentação com C6, C14 e dia singulares, com e sem o objeto. | `app/chamados/tests/test_resolver_lista_autoridades.py:112` |
| R4 | A BASE abre cargas para os meses das perguntas mortas que não afetam a linha e lê os fatos da tarefa integral. O teste compara dois e doze meses. | `app/chamados/tests/test_resolver_lista_autoridades.py:81` |

**Mutantes a plantar pelo Code**

1. **R1, R3 e R4 — apagar a seleção das perguntas da linha.** `app/chamados/services/resolver_caso.py:441`

Antes

```python
        vivas = _vivas_da_linha(casos, candidatas, agora=agora, julgadas=julgadas,
                               historico=historico, cargas=cargas)
```

Depois

```python
        vivas = perguntas_vivas_em_lote(candidatas, agora=agora, julgadas=julgadas,
                                        historico=historico, cargas=cargas)
```

2. **R1 — apagar o corte das perguntas da mesma competência.** `app/chamados/juizes.py:2744`

Antes

```python
        if base is None or (dia > base and janela_atual(dia, empresas[ch])[1] !=
                            janela_atual(base, empresas[ch])[1]):
```

Depois

```python
        if base is None or dia > base:
```

3. **R1 — apagar o reaproveitamento dos vereditos de C6.** `app/chamados/juizes.py:2698`

Antes

```python
    pendentes = perguntas if julgadas is None else [p for p in perguntas if p.pk not in julgadas]
```

Depois

```python
    pendentes = perguntas
```

4. **R2 — apagar o reaproveitamento do histórico.** `app/ponto/turnos.py:3266`

Antes

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)
                             and entrada == insumos), None)
```

Depois

```python
            resposta = None
```

5. **R3 — permitir julgamentos compartilhados com alimentação diferente.** `app/ponto/turnos.py:3266`

Antes

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)
                             and entrada == insumos), None)
```

Depois

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)), None)
```

6. **R4 — restaurar a carga integral da tarefa para C6.** `app/chamados/juizes.py:2855`

Antes

```python
        tarefa = carga_da_tarefa(list(colabs.values()), min(datas), max(datas), agora,
                                 **({'somente_vida': True} if historico is not None else {}))
```

Depois

```python
        tarefa = carga_da_tarefa(list(colabs.values()), min(datas), max(datas), agora)
```

### Pendências de conferência

- Conferência estática realizada em oito arquivos Python por AST e `git diff --check`. Execução dos REDs, mutantes e suite [nao verificado], conforme o rito solicitado. [nao verificado]
- A competência exibida usa mês e ano. Nos casos em que outras perguntas pertencem à mesma competência, os campos internos `dia` e `fonte` do fato representativo podem diferir do julgamento integral. `app/chamados/juizes.py:2723`, `app/chamados/services/resolver.py:221`.
- Paridade em produção quando o mapa anteriormente usado por C6 tinha vínculos diferentes do leitor canônico [nao verificado]. `app/chamados/services/resolver_caso.py:370`.
- Quedas do anexo x_8, resultado da suite e tempo de Ver todos ≤ 21 s [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/juizes.py:2695 e app/ponto/turnos.py:3174, testemunha=app/core/juizes.py:301 e :309, RED=app/chamados/tests/test_resolver_lista_autoridades.py:39, :60, :81, :112, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:30 · sessao f6f82e9c2ce4 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suíte [nao verificado] | onde: app/static/js/hasner-table.js:60

- **J-1** — Guarda de cabeçalho e corpo antes de marcar a inicialização. `app/static/js/hasner-table.js:54-61`
- **J-2** — A paginação continua independente. A busca permanece vinculada às tabelas completas. `app/static/js/hasner-table.js:233,286,360`
- **J-3** — Sonda antecipada de `error` e `unhandledrejection`, com verificação em todos os smokes do módulo. Falhas provocadas de download têm mensagens esperadas explícitas. `app/folha/tests/test_smoke_gestao_folha.py:60-88,926,1118`

**RED-CERTO:** o teste nas duas cascas exige lista com pessoa, ausência de exceções, paginação funcional e inicialização da tabela posterior. `app/folha/tests/test_smoke_gestao_folha.py:726-773`

**Mutante a plantar**

Antes:

```js
    // O motor de colunas depende de cabeçalho e corpo.
    if (!thead || !tbody) return;
    table.__hx_init = true;
```

Depois:

```js
    // O motor de colunas depende de cabeçalho e corpo.
    table.__hx_init = true;
```

O mutante deve reproduzir a exceção e impedir a inicialização da tabela posterior. [nao verificado]

**Censo:** a única `.hx-table` sem `<thead>` encontrada nos templates da cópia foi `app/templates/folha/_gestao_lista.html:9`. Ocorrências dinâmicas [nao verificado].

Sintaxe Python conferida. Sintaxe JavaScript, RED, mutante e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/static/js/hasner-table.js:54, testemunha=app/templates/folha/_gestao_lista.html:9, RED=app/folha/tests/test_smoke_gestao_folha.py:726, quem-mais-le=app/templates/base.html:84 e app/templates/base_app.html:78 e app/templates/chamados/painel_gestao.html:293, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:26 · sessao fd764b37843b · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_portas.py:1094

## Decisões implementadas

- **G-1.** Declaração UTF-8 acrescentada à página de teste. As asserções originais foram preservadas. `app/core/tests/test_smoke_chromium.py:288`
- **G-2.** A resposta da view real da fase é obtida com a conta do painel. O driver CDP existente atende o endereço exato, incluindo os parâmetros. A sonda confere o pedido e a inserção do fragmento. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:309,347,406-433`
- **G-3.** Função compartilhada confere quantidade, ordem, literalidade e ausência de trechos repetidos ou vazios. `app/core/tests/test_smoke_chromium.py:184-223`
- **G-4.** Declarações locais dos erros provocados nos Supervisores, na gaveta do posto e na perda da resposta da troca. Retirada a supressão de `htmx:sendError`. `app/core/tests/test_smoke_supervisao_campo.py:481,541`; `app/core/tests/test_smoke_resolver_portas.py:1208`
- **G-5.** Espera baseada no tempo transcorrido desde a abertura da página, com orçamento derivado de `PRAZO_SMOKE_CHROMIUM_S` e folga de 10 segundos para o veredito. Prazo da porta de 120 segundos preservado. `app/core/tests/test_smoke_resolver_portas.py:47,82-88`; `app/core/tests/smoke_processo.py:14`
- **G-6.** Encontrada outra causa para a retenção da resposta. A repetição do calendário e a abertura da troca compartilhavam a origem padrão `body` do HTMX. A abertura ficava enfileirada atrás da resposta que a própria sonda precisava liberar. A repetição agora usa `source: carga`. `app/core/tests/vendor/htmx-1.9.10.min.js:1`; `app/templates/chamados/partials/_js_resolver.html:512`; `app/core/tests/test_smoke_resolver_portas.py:1094`. Confirmação em execução [nao verificado].
- **G-7.** Censo registrado abaixo.

## Destino das 19 quedas de x_1

| Queda | Casca / carregador | Causa | Destino |
|---|---|---|---|
| `test_prazo_cobre_saida_do_contexto_quando_entrada_falha` | — | UnicodeEncodeError | 1f, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150` |
| `test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas` | base / vincular | CORS da fase | 1g, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:438` |
| Idem | base / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| Idem | base_app / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| `test_c4_caixa_vazia_alterna_o_padrao_nas_DUAS_cascas` | base / vincular | CORS da fase | 1g, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:447` |
| Idem | base / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| Idem | base_app / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo` | base | HTTP 500 provocado | 1g, `app/core/tests/test_smoke_supervisao_campo.py:519` |
| Idem | base_app | HTTP 500 provocado | 1g, mesmo teste | [nao verificado]
| `test_quando_a_releitura_ou_a_gravacao_falha_a_tela_diz_qual` | base | HTTP 500 e 502 provocados | 1g, `app/core/tests/test_smoke_supervisao_campo.py:460` |
| Idem | base_app | HTTP 500 e 502 provocados | 1g, mesmo teste | [nao verificado]
| `test_busca_coletiva_falha_e_mantem_aviso_com_link` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:659` |
| `test_decisao_durante_busca_coletiva_descarta_a_resposta_velha` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:610` |
| `test_espelho_decide_outro_dia_e_retorna_ao_caso_batida` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:350` |
| `test_do_dia_do_calendario_ao_desfazer_nas_duas_cascas` | base | `hx-disabled-elt` | 1f, `app/templates/ponto/partials/_troca_de_plantao.html:24` |
| Idem | base_app | `hx-disabled-elt` | 1f, mesmo arquivo |
| `test_file_preserva_fetch_recusado_e_erro_da_pagina` | — | Codificação | 1g, `app/core/tests/test_smoke_chromium.py:313` |
| `test_troca_e_calendario_por_dentro_da_gaveta` | — | Enfileiramento HTMX | 1g, `app/core/tests/test_smoke_resolver_portas.py:1094` |
| `test_troca_perde_resposta_com_outra_gaveta_aberta_e_pessoa_reabre` | — | `hx-disabled-elt` e conexão encerrada deliberadamente | 1f e 1g, `app/core/tests/test_smoke_resolver_portas.py:1208` |

Resultados verdes após as alterações [nao verificado].

## RED-CERTO e mutantes a plantar

### G-1 — Codificação

`app/core/tests/test_smoke_chromium.py:290`

Antes:

```html
<meta charset="utf-8">
```

Depois: apagar essa linha.

RED esperado em `test_file_preserva_fetch_recusado_e_erro_da_pagina`, pela perda dos acentos na mensagem.

### G-2 — Resposta exata da fase

`app/core/tests/test_smoke_chromium.py:171`

Antes:

```python
Path(arquivo_respostas).write_text(json.dumps(respostas), encoding='utf-8')
```

Depois:

```python
Path(arquivo_respostas).write_text(json.dumps({}), encoding='utf-8')
```

RED esperado nos seis subcasos da caixa e em `test_resposta_virtual_so_serve_o_endereco_exato`, que cobra sucesso para a rota declarada e HTTP 404 para a rota com outro parâmetro. `app/core/tests/test_smoke_chromium.py:324-351`

### G-3 — Conferência dos erros

`app/core/tests/test_smoke_chromium.py:184-223`

| Regra | Trecho antes | Trecho depois | RED esperado |
|---|---|---|---|
| Quantidade | `teste.assertEqual(len(erros), len(erros_esperados),` | Remover a asserção inteira | Erro a mais e erro a menos | [nao verificado]
| Repetição | `teste.assertEqual(len(set(erros_esperados)), len(erros_esperados),` | Remover a asserção inteira | Trecho repetido | [nao verificado]
| Ordem e literalidade | `teste.assertIn(trecho, erro, f'Erro de console: {erro!r}; esperado {trecho!r}\n{resumo}')` | `pass` | Ordem trocada e trecho errado | [nao verificado]
| Trecho vazio | `teste.assertTrue(trecho, 'Trecho de erro esperado vazio')` | `pass` | Trecho vazio | [nao verificado]

### G-4 — Declarações locais

Plantar individualmente os seguintes defeitos.

| Antes | Depois | Onde |
|---|---|---|
| `'console: Supervisores: reler Error: HTTP 500',` | `'console: Supervisores: reler Error: HTTP 501',` | `app/core/tests/test_smoke_supervisao_campo.py:482` |
| `'console: Supervisores: gravar Error: HTTP 502',` | `'console: Supervisores: gravar Error: HTTP 503',` | `app/core/tests/test_smoke_supervisao_campo.py:483` |
| `'console: A mudança foi gravada, mas a gaveta não atualizou Error: HTTP 500'` | `'console: A mudança foi gravada, mas a gaveta não atualizou Error: HTTP 501'` | `app/core/tests/test_smoke_supervisao_campo.py:541` |
| `'console: htmx:afterRequest ',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1209` |
| `'console: htmx:sendError ',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1210` |
| `'recurso: Failed to load resource: net::ERR_EMPTY_RESPONSE (',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1211` |

RED esperado por divergência literal ou de quantidade nos respectivos testes. [nao verificado]

### G-5 — Orçamento da espera

`app/core/tests/test_smoke_resolver_portas.py:47`

Antes:

```javascript
while (performance.now() < __PRAZO_ETAPA_MS__) {
```

Depois:

```javascript
for (let i = 0; i < 300; i++) {
```

RED esperado em `PrazoEtapaResolverTest.test_etapa_pronta_em_quatro_segundos`.

Segundo mutante, trocar a mesma condição por:

```javascript
while (true) {
```

RED esperado em `test_etapa_sem_fim_devolve_prazo_da_etapa_antes_da_porta`, pelo vencimento da porta sem o veredito da etapa. Ambos usam prazo parametrizado de 18 segundos. `app/core/tests/test_smoke_resolver_portas.py:91-129`

### G-6 — Origem da repetição

`app/core/tests/test_smoke_resolver_portas.py:1094`

Antes:

```javascript
source: carga, target: carga, swap: 'innerHTML', values: JSON.parse(carga.closest('[data-espelho]').getAttribute('hx-vals'))
```

Depois:

```javascript
target: carga, swap: 'innerHTML', values: JSON.parse(carga.closest('[data-espelho]').getAttribute('hx-vals'))
```

RED esperado em `test_troca_e_calendario_por_dentro_da_gaveta`, pela resposta retida e abertura enfileirada.

## G-7 — Fila dos relógios próprios

| Lote | Arquivo:linha | Tempo nominal |
|---|---|---|
| 2A | `app/core/tests/test_smoke_gaveta_do_posto.py:61` | 2 s, esperas fixas adicionais de 50 ms em :131 e :159 |
| 2B | `app/core/tests/test_smoke_painel_campo.py:30` | 1,5 s |
| 2C | `app/core/tests/test_smoke_resolver.py:46,166` | 6 s e 3 s |
| 2D | `app/core/tests/test_smoke_supervisao_campo.py:47,235,301` | 2 s e esperas fixas de 700 ms |
| 2E | `app/folha/tests/test_smoke_gestao_folha.py:65-68` | 1,5 s e assentamento de 30 ms |
| 2F | `app/folha/tests/test_fechamento_para_folha.py:65` | 80 ms por espera |
| 2G | `app/ponto/tests/test_o10d_troca_no_navegador.py:68-71` | 600 ms e assentamento de 40 ms |

## Conferência

- AST Python dos quatro arquivos alterados, interpolação de `SONDA_CAIXA` e `git diff --check` conferidos. Referências dos arquivos em G-1 a G-6.
- Sintaxe JavaScript pelo Node [nao verificado], executável ausente.
- Suite, Chromium, REDs executados, mutantes e ordem efetiva dos eventos de console [nao verificado], conforme restrição do brief. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_resolver_portas.py:47,1094; testemunha=app/core/tests/smoke_processo.py:14 e app/core/tests/smoke_feriado_chromium.js:186,250; RED=app/core/tests/test_smoke_chromium.py:195,324 e app/core/tests/test_smoke_resolver_portas.py:91; quem-mais-le=app/core/tests/test_smoke_supervisao_campo.py:353 e app/core/tests/test_smoke_resolver_portas.py:189; juizes novos=0 de negócio; padrao=n/a (instrumento)

## 27/12 04:14 · sessao d6b759eb9a43 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e mutantes, seguido do verificador | onde: app/ponto/services/ausencia.py:79

## Decisões implementadas

- **E-1 — B1:** proteção dos fatos adicionais por `ver_ausencias`. R1 cobre prévia, confirmação, Resolver e duplicidade. `ausencia.py:84` · `test_recusa_diz_o_que_fazer.py:180,208`
- **E-2 — B2:** formatador único para os três lotes, exibindo somente o ID enviado quando falta permissão de leitura. R2 em `views.py:2438` · `test_recusa_diz_o_que_fazer.py:131`.
- **E-3 — B3:** orientação conforme `a.pode_aprovar`. R3 em `views.py:2394` · `test_recusa_diz_o_que_fazer.py:110`.
- **E-4 — F2:** seis bloqueadas e duas recusadas, nome com HTML literal, cinco detalhes exibidos e três excedentes. R4 em `test_recusa_diz_o_que_fazer.py:78`.
- F1 e F3 permanecem na fila. Limite desta obra conforme o brief.

## Frases finais

| Caso | Mensagem literal, com campos variáveis entre chaves |
|---|---|
| Prévia sem permissão | `Nao da para lancar assim: ja existe {tipo} em 10/08/2026.` |
| Confirmação sem permissão | `Nao lancou: Ja existe {tipo} em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` |
| Resolver sem permissão | `Nao foi possivel resolver -- 12/08: ausencia: Ja existe {tipo} em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` |
| Duplicidade sem permissão | `Nao lancou: Ja existe {tipo} em 10/08/2026. Procure o DP para corrigir.` |
| Item do lote sem permissão | `#{aid}` |
| Aguardando documento | `#{id} {nome}: Falta o documento: peça o arquivo ao colaborador ou rejeite a ausência.` |
| Aguardando decisão | `#{id} {nome}: {tipo} sem documento anexado: peca o arquivo ao colaborador ou confirme a aprovacao sem lastro. Abra a ausência para confirmar.` |
| Anexo com tipo que desconta | `#{id} {nome}: Anexo com tipo que desconta (falta): reclassifique em Corrigir ou confirme que e falta mesmo. Abra a ausência para confirmar.` |

Fontes: `ausencia.py:84–107,675–677,784–786,978–995` · `views.py:2394–2398,2438–2441` · `test_recusa_diz_o_que_fazer.py:110–155,180–216`.

Com permissão de edição e leitura, o texto do caso nominal continua:

> Já existe a ausência nº {id} desta pessoa: {tipo}, de 10/08/2026 a 14/08/2026, situação Aguardando decisão do DP, com documento. Dois lançamentos não ficam no mesmo dia. Abra a nº {id} na tela de Ausências: corrija as datas dela, ou rejeite a que estiver repetida.

`test_recusa_diz_o_que_fazer.py:41–45`

**Particularidade de E-1:** a prévia entrega `erro=None`. A frase anterior foi recuperada do código histórico da própria cópia, `fb6111472^:app/ponto/services/checar_ausencia.py:37–38`. A confirmação e o Resolver conservam literalmente `str(erro)`, que já continha tipo e datas antes da obra. `ausencia.py:84–88,675–677`

## RED-CERTO

Motivos previstos por leitura. Execução [nao verificado].

| RED | Motivo da queda na BASE |
|---|---|
| R1 | O formatador entrega fatos administrativos mesmo sem permissão. `test_recusa_diz_o_que_fazer.py:180,208` |
| R2 | Os três lotes incluem nome e motivo no item sem permissão. `test_recusa_diz_o_que_fazer.py:131` |
| R3 | O gate aconselha confirmar inclusive em `aguardando_documento`. Em `aguardando_decisao`, falta indicar onde confirmar. `test_recusa_diz_o_que_fazer.py:110` |
| R4 | A mensagem literal esperada inclui a orientação de E-3. A mistura, o limite e o HTML literal já funcionavam na BASE, conforme a montagem existente. `test_recusa_diz_o_que_fazer.py:78–108` · `views.py:2418–2435` |

## Mutantes a plantar

**E-1 — remover a proteção de leitura.** `ausencia.py:84–89`

Antes:

```python
    if not tem_acao(usuario, 'ver_ausencias'):
        if erro is None and ausencia is not None:
            # A prévia do copiloto recebe a linha do juiz, sem exceção.
            return 'ja existe %s em %s.' % (ausencia.get_tipo_display(), ausencia.data.strftime('%d/%m/%Y'))
        return str(erro)
    edita = tem_acao(usuario, 'editar_ausencias')
```

Depois:

```python
    edita = tem_acao(usuario, 'editar_ausencias')
```

**E-2 — liberar identificação em todos os lotes.** `views.py:2438–2441`

Antes:

```python
    if not tem_acao(usuario, 'ver_ausencias'):
        return f'#{aid}'
    return f'#{ausencia.pk} {ausencia.colaborador.nome}: {motivo}'
```

Depois:

```python
    return f'#{ausencia.pk} {ausencia.colaborador.nome}: {motivo}'
```

**E-3 — restaurar o conselho indiscriminado do gate.** `views.py:2394–2398`

Antes:

```python
                if a.pode_aprovar:
                    motivo += ' Abra a ausência para confirmar.'
                else:
                    motivo = 'Falta o documento: peça o arquivo ao colaborador ou rejeite a ausência.'
                detalhes.append(_detalhe_recusa_lote(request.user, aid, a, motivo))
```

Depois:

```python
                detalhes.append(_detalhe_recusa_lote(request.user, aid, a, motivo))
```

**E-4 — perder a composição conjunta.** `views.py:2425`

Antes:

```python
        _msg += ' ' + _resumo_recusas_lote(detalhes)
```

Depois:

```python
        _msg += ' ' + _resumo_recusas_lote(recusadas)
```

## Demais leitores

- Copiloto e Resolver: `core/views_ia.py:960,1021` · `ponto/services/checar_ausencia.py:40` · `ponto/services/veredito_celula.py:631`.
- Portas administrativas individuais: `views.py:2626,2789,2876,3069`.
- Aprovação individual conserva o texto do gate: `views.py:2826` · `ausencia.py:1320`.
- API conserva a mensagem original: `api/views.py:1819`.
- A mensagem do lote chega ao toast por `textContent`: `templates/ponto/ausencias.html:216,321` · `templates/core/_dialogo.html:37`.

## Conferência

Sintaxe AST dos três arquivos e `git diff --check` conferidos. Diff restrito aos três arquivos autorizados.

Suíte, REDs executados, mutantes executados, produção e comportamento no navegador [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth — `ausencia.py:79` centraliza o texto administrativo, `views.py:2438` centraliza a identificação dos lotes e `models.py:737` fornece o predicado existente de aprovação.

_7360 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
