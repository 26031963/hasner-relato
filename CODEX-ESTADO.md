# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 06:39** · publicado em **02/01/2027 06:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 06:39 · sessao a585e99ca84f · ENTRADA-LOTE87-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: [nao verificado]

A leitura do commit não foi executada. Assim, não há fundamento para declarar obra aberta, confirmar as consultas pelos modelos ou emitir pedido de construtor. [nao verificado]

O anexo contém 16 linhas, com registros históricos de fechamento, absorção e pendências. A situação atual de cada uma permanece [nao verificado].

## 02/01 06:39 · sessao 6efff2db17e4 · BO-354 · sonda · origem=Code

RESUMO: achado | fila 2 | proximo: lista ao DP e conferir o pareamento dos 12 sem par | onde: app/chamados/reconciliador.py:1361

### 1. As causas

**Há 12 perguntas de marco especial e cinco de marco nominal.** Elas obedecem a caminhos diferentes de encerramento. `app/chamados/juizes.py:1054-1066`

- **A — Casos 4, 5, 6, 8, 10, 11, 13 e 15.** A última lâmpada é S, mas a batida gravada é E. O caso 8 tem também a entrada invertida e o 6 tem inversões na pausa. Todos têm origem `batida_sem_par`. Dado raspado, causalidade do pareamento [nao verificado].
- **B — Casos 1, 2 e 14.** Falta exclusivamente a volta da pausa. Deveria ser perguntado `intervalo_volta`. `app/ponto/marcos.py:86-87`
- **C1 — Casos 3, 12, 16 e 17.** Todas as lâmpadas acesas, inclusive a saída com tipo real S. O caso 12 tem inversões anteriores. A ata registra `batida_sem_par`, mas o dado não traz as sobras nem o pareamento que justificaram essa lavra. [nao verificado]
- **C2 — Caso 7.** Todas as lâmpadas acesas, pergunta nominal, disputa fechada e veredito `cobrado`. Esse veredito ainda pertence aos que acusam. `app/escala/models.py:2066-2067`
- **D — Caso 9.** Entrada apagada, saída acesa com tipo real E. Pela ata, o marco nominal a cobrar é a entrada. `app/ponto/marcos.py:78-81`

### 2. Quem escreve e quem mantém viva

**A e C1:** o cartório recebe a indicação de turno aberto, lavra `batida_sem_par` e o repasse cria a pergunta especial. `app/escala/orfa_classe.py:48-55`, `app/ponto/services/cartorio.py:842-851`, `app/chamados/services/disputa_emissao.py:1331-1338`

É desenho deliberado. A regra admite furo sem par mesmo com todas as lâmpadas nominais acesas, quando o realizado é inferior ao previsto. `app/docs/CORTES.md:1007`, `app/ponto/supra_juiz.py:373-386`

O lastro especial permanece falso enquanto existir o marcador correspondente na ata. A pergunta deve viver se esse furo estiver comprovado. `app/ponto/services/lastro.py:165-177`

A inversão do tipo merece conferência porque o pareador já prevê que o papel da ata prevaleça sobre o tipo gravado. `app/ponto/turnos.py:1200-1215`

**B, C2 e D:** são nominais. A fábrica pela ata já conhece os motivos corretos, mas o repasse por episódio ainda pode emitir o motivo de `classificar_falta` antes de complementar pela ata. `app/chamados/services/fabrica_da_celula.py:52-74`, `app/chamados/services/disputa_emissao.py:1377-1392`

Não há histórico da ata no nascimento dessas cinco perguntas. Qual emissor as criou e se o marco já estava aceso naquela hora são [nao verificado].

**O ponto comum aos 17:** o juiz exige `materializada` para encerrar pela lâmpada acesa. Sem carimbo, encontra o veredito acusador e devolve VIVA em `app/chamados/juizes.py:1673-1680`. O lote chama esse mesmo juiz em `app/chamados/juizes.py:2889-2898`.

Nas cinco nominais há um agravante comprovado: todas estão em disputas fechadas. O consumidor que carimba perguntas satisfeitas seleciona exclusivamente disputas abertas. `app/chamados/reconciliador.py:1356-1363`

### 3. Quem vê e o que segura

- **Aplicativo:** os 12 casos especiais são pendentes. Os cinco nominais ficam no histórico das perguntas vivas, pois suas disputas estão fechadas. `app/chamados/services/pergunta_no_app.py:119-131`
- **Robô de alerta:** seleciona disputas abertas e pode avisar nos 12 especiais. O serviço de cobrança também usa os pendentes do aplicativo. Entrega efetiva dos avisos [nao verificado]. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-64`, `app/chamados/services/cobranca.py:45-48`
- **Resolver:** julga as perguntas associadas ao chamado pelo mesmo C6, inclusive quando procura perguntas de outro dia do chamado. A exposição de cada cartão específico é [nao verificado]. `app/chamados/services/resolver_caso.py:505-518`
- **Folha:** B tem a isenção L-033, que permite pagar quando falta somente a pausa. Os outros 14 apresentam vereditos potencialmente retentores. A retenção efetiva e o dinheiro calculado são [nao verificado]. `app/folha/export.py:1363-1406`, `app/folha/export.py:1492-1499`, `app/folha/export.py:1563-1567`

### 4. Se a pessoa responder

A hora passa pelo C6, é gravada por `DecisaoPergunta.registrar` e fica aguardando validação. `app/api/views.py:2609-2639`, `app/chamados/services/disputa_emissao.py:1748-1752`

Como os 17 dias ainda acusam, a simples concordância da hora com a lâmpada não encerra a pergunta respondida. `app/chamados/juizes.py:1592-1596`

Na validação, o materializador deriva o tipo pelo marco, procura batida existente, verifica paridade e pode chamar `registrar_batida`. `app/chamados/services/materializacao.py:540-556`, `app/chamados/services/materializacao.py:1616-1637`, `app/chamados/services/materializacao.py:1753-1763`

- A: declarar o horário da batida gravada como E pode gerar colisão com o S pretendido.
- B, C2 e D: pode reutilizar uma batida existente, recusar ou plantar outra, conforme a hora e o contexto do chamado.
- C1: o mesmo mecanismo depende do lastro especial e das demais batidas.

O resultado individual depende da resposta e do conjunto completo de batidas [nao verificado]. As opções Falta e Atestado seguem diretamente ao materializador de ausência. `app/chamados/services/disputa_emissao.py:1779-1782`

### 5. Menor cura na origem

- **A e C1:** conferir primeiro o resultado de `realizado_do_dia` que alimentou a lavra. Se houver erro, corrigir sua origem. O teste existente exige furo especial com premissa válida e o rejeita quando ela inexiste. Tamanho da correção [nao verificado]. `app/escala/utils.py:2234-2249`, `app/ponto/tests/test_atela_pergunta_sem_par.py:77-100`
- **B, C2 e D:** testar a inclusão das disputas fechadas no consumidor de perguntas satisfeitas, usando a porta `encerrar_fantasma` existente. Estimativa de 1–3 linhas de produto e 15–25 de teste [nao verificado]. `app/chamados/reconciliador.py:1361`, `app/chamados/models.py:4154-4162`, `app/chamados/tests/test_orfas_pelo_evento.py:96`
- **Nascimento de B e D:** se comprovado que nasceram com a ata já lavrada, fazer os dois caminhos do repasse respeitarem os faltantes retornados pela ata. Estimativa de 6–12 linhas de produto e 25–40 de teste [nao verificado]. `app/chamados/services/disputa_emissao.py:1381-1392`, `app/chamados/services/disputa_emissao.py:1413-1424`, `app/chamados/tests/test_fabrica_pela_ata.py:53`
- Preservar a exigência do carimbo no C6. Existe teste explícito dessa decisão. `app/chamados/tests/test_bug117_marco_no_espelho.py:137-143`

A mudança no consumidor evita tocar `juizes.py`, arquivo da PIRAMIDE-DOS-JUIZES. Cruza o domínio da O261. Uma alteração no pareador exige coordenação com O280 e AEJ-GERADOR. Sobreposição exata das alterações em andamento [nao verificado]. `app/docs/BACKLOG.md:1713`, `app/docs/BACKLOG.md:1785`, `app/docs/BACKLOG.md:2436`, `app/docs/BACKLOG.md:2940`

### 6. A conta

Contagem do anexo em **perguntas / pessoas / datas distintas**. A identidade foi retirada, portanto algumas quantidades de pessoas só admitem limites. [nao verificado]

| Causa | 12/2026 | 01/2027 |
|---|---:|---:|
| A | 7 / 6–7 / 7 | 1 / 1 / 1 |
| B | 2 / 2 / 2 | 1 / 1 / 1 |
| C1 | 2 / 1–2 / 2 | 2 / 2 / 2 |
| C2 | 1 / 1 / 1 | 0 |
| D | 1 / 1 / 1 | 0 |
| **Total perguntas** | **13** | **4** |

Saída proposta: A e C1 ao DP para conferir os pares e minutos. B para cobrar somente a volta da pausa. C2 para encerrar a pergunta satisfeita e rejulgar o chamado. D para conferir a entrada. Nenhuma causa isolada alcança dez pessoas neste recorte. Dinheiro errado [nao verificado]. `app/docs/CORTES.md:1331`

### 7. O emissor original da BO-354

O defeito potencial continua no código: `detectar_bloqueio_turno_orfao` chama `parear_turnos` sem alimentar os papéis da ata. Nessas condições o pareador usa o tipo gravado. `app/ponto/utils_turno_orfao.py:28-32`, `app/ponto/turnos.py:1214-1215`

O detector ainda acrescenta `orfao_14h` e a API encaminha o motivo à emissão. `app/chamados/detector_anomalias.py:29-53`, `app/api/views_core.py:752-762`

Os 12 especiais têm outro escritor identificado. Das cinco nominais, nenhuma pode ser atribuída com certeza ao emissor original. Também não se pode confirmar emissão errada recente com este dado. [nao verificado]

A BO-354 permanece congelada conforme a linha do anexo, também localizada em `app/docs/BACKLOG.md:1334`.

## 02/01 06:23 · sessao ab651c3f8039 · ENTRADA-LOTE85-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/PROMPTS.md:3502

**ENTRADA-LOTE85-0201 — 02/01/2027**

O critério vigente exige bug provado travando a fila para abrir instrumento novo. A existência de um mutante sobrevivente, sozinha, não satisfaz esse corte. `app/docs/PROMPTS.md:3502`

**Respostas comuns às perguntas (2)–(6)**

- B — Dano ou bloqueio desde 01/12/2026 [nao verificado] para todos os itens, salvo 1211, cuja cura já pousou. Os logs citados não estão disponíveis [nao verificado]. [nao verificado]
- (3) — As saídas existentes são os selos, avisos e registros indicados na tabela. Aplica-se o encerramento pela `CLAUDE.md:267-283`.
- (4) — Pelos arquivos identificados, nenhum instrumento cruza diretamente as obras guardadas. Exceção de leitura indireta no piloto 1225, indicada abaixo. Dependências adicionais [nao verificado].
- (5) — Teto de **0 voltas de construção** para todas as saídas propostas. Nenhuma exige alteração de motor, exportada, escala, vínculo ou migration. `app/docs/CORTES.md:1208`, `app/docs/LEIS.md:67`
- (6) — FOCO-PRODUTO-V2-1312-0225 esperava três pousos, cumpridos em 13/12 às 14:22. Permanecem o corte FIM-DAS-FERRAMENTAS e as exceções expressamente autorizadas. `app/docs/PROMPTS.md:3870,3502`, `app/docs/RELATO.md:11044-11045`, `app/docs/CORTES.md:3510,4267,4296,5157`

**Tabela de decisão.** A coluna BACKLOG refere-se a `app/docs/BACKLOG.md`. As sondas são propostas de medição, sem execução nesta leitura.

| BACKLOG | Item | A / (0)–(1): situação no commit | (2) Medida ou sonda mínima | Saída | Motivo | [nao verificado]
|---|---|---|---|---|---|
| 1042 | Hora de lista/log | Sim. Selo só lê títulos do RELATO. Mãe fechada em 11/12. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-54,75-85`, `app/docs/BACKLOG.md:1041` | 3 reincidências em 01/11, BACKLOG:1042. Sonda: horários contra publicação. | FECHAR | Obra-mãe encerrada, dano recente sem prova. |
| 1063 | Opus cancelado | Não. Conta handback REPROVADO. `bin/disjuntor.py:880-895,1467-1468` | 1 disparo em 17/11, BACKLOG:1063. | JA FAZ | Cancelamento sem veredito não alimenta contador. |
| 1064 | Frase/número | Não. Igualdade da frase inteira FP/FR. `bin/tests/test_recusa_estado.sh:137-186` | [nao medido]. Sonda: divergência frase/contador. | JA FAZ | Selo compara frase completa. |
| 1065 | Saída escondida | Sim. Descarte de saída permanece. `bin/tests/test_recusa_estado.sh:230` | [nao medido]. Sonda: falhas com motivo oculto. | FECHAR | Falha diagnóstica sem bloqueio recente comprovado. |
| 1066 | Dois relógios | Parcial. Recusas compartilham dia; outros placares releem relógio. `bin/gerar_estado.py:80,250-256,275-280,407` | Igualdade host/container anotada em 17/11, :250. Sonda: virada do dia. | FECHAR | Caminho principal corrigido; dano residual sem prova. |
| 1067 | Reatribuição AST | Não para Assign comum. Igualdade e uma atribuição exigidas. `bin/tests/test_recusa_estado.sh:33-47` | [nao medido]. Sonda: mutante de reatribuição. | JA FAZ | Reatribuição comum coberta. |
| 1068 | 1. `hoje` reatribuído | Sim, lacuna do selo. Código corrente recebe dia único. `bin/tests/test_recusa_estado.sh:39-47`, `bin/gerar_estado.py:251-256,407` | Mutante rc=0 em 17/11, BACKLOG:1068. | FECHAR | Lacuna sintética sem dano recente provado. |
| 1068 | 2. Walrus | Sim. Selo inspeciona Assign, não NamedExpr. `bin/tests/test_recusa_estado.sh:39-47` | Mutante rc=0 em 17/11, BACKLOG:1068. | FECHAR | Lacuna sintética sem dano recente provado. |
| 1069 | 3. Dict | AST permissiva; hash protege alteração. `bin/tests/test_recusa_estado.sh:57-83` | [nao medido]. Sonda: dict alterado. | JA FAZ | Guarda existente já impede alteração. |
| 1069 | 4. Esperado duplicado | Sim. `bin/recusa_estado.py:67`, `app/core/recusa_critica.py:138` | [nao medido]. Sonda: divergência dos esperados. | FECHAR | Duas fontes sem divergência real provada. |
| 1069 | 5. Relógio CLI | Sim. `bin/recusa_estado.py:41,64,81-82` | [nao medido]. Sonda: execução na meia-noite. | FECHAR | Corrida residual sem ocorrência comprovada. |
| 1069 | Mensagem do selo | Sim, mensagem genérica. `bin/tests/test_recusa_estado.sh:19,47,230` | [nao medido]. Sonda: motivo oculto por falha. | FECHAR | Diagnóstico insuficiente sem bloqueio provado. |
| 1104 | Relógio PDC | PDC não pousada; CLI atual opera disjuntor sem PDC. `app/docs/BACKLOG.md:988`, `bin/disjuntor.py:4913-4918` | 9 voltas em 31/10, BACKLOG:988. | ESPERA PALAVRA | Desenho da obra-mãe estacionado por Ronald. |
| 1105 | Painel PDC | PDC não pousada; painel genérico representa dúvida. `bin/disjuntor.py:4829-4832` | [nao medido]. Sonda da candidata guardada. | ESPERA PALAVRA | Mesmo corte de desenho da PDC. |
| 1127 | 1. Outra obra na pergunta | Não. Parser separa cabeça e pergunta. `bin/disjuntor.py:1125-1134`, `bin/tests/test_disjuntor.sh:936-938` | [nao medido]. Sonda: caso 25 existente. | JA FAZ | Obra citada na pergunta não libera B3. |
| 1127 | 2. Mutante uppercase | Parcial. Caso 25 cobre linha inteira; caixa isolada ainda escapa. `bin/tests/test_disjuntor.sh:909-911,936,954-959` | [nao medido]. Sonda: O9A versus O9a. | FECHAR | Lacuna residual sem consequência provada. |
| 1127 | 3. Fullmatch | Não. Validação e casos presentes. `bin/disjuntor.py:753-758`, `bin/tests/test_disjuntor.sh:900-911` | [nao medido]. Sonda: cauda inválida. | JA FAZ | Cauda já julgada pelo parser. |
| 1127 | 4. Segundo RELATO | Não. Marcador encerra topo após linha útil. `bin/hook_stop_fila1.py:540-570` | [nao medido]. Caso existente `bin/tests/test_parei_estaciona_so_a_obra.sh:206-213`. | JA FAZ | Limite do topo implementado. |
| 1127 | 5. UTF-8 após 8 KB | Sim, possível cauda não decodificada. `bin/disjuntor.py:1320-1352` | [nao medido]. Sonda: byte inválido após 8 KB. | FECHAR | Nenhuma recusa indevida recente provada. |
| 1129 | PISTA no anexo | Sim. ANEXO_CHEIO não inclui PISTA; rito atual também mora na skill. `bin/disjuntor.py:2967-2970,3098-3105`, `.claude/skills/suite-e-pistas/SKILL.md:16-18` | [nao medido]. Sonda: instrução perdida por chamada. | FECHAR | Ausência de PISTA sem dano demonstrado. |
| 1131 | Contexto sem conduta | Gerador não localizado nesta cópia [nao verificado]. Candidata guardada, teto resolvido por ponteiros. `app/docs/BACKLOG.md:1212`, `app/docs/PROMPTS.md:1729` | 42,7 KB em 31/10; A/B do complemento [nao medido]. `app/docs/RELATO-ARQUIVO.md:48234` | FECHAR | Complemento sem efeito próprio comprovado. |
| 1147 | Universo do push | Não. Universo de commits delimitado. `bin/tests/test_lei_akita.sh:475-481,507-539` | [nao medido]. Sonda: universo do próximo push. | JA FAZ | Selo julga universo correto. |
| 1147 | Lápides e padrão | Presentes os dois registros e mutante. `app/docs/LAPIDES.md:804-805`, `bin/tests/test_lei_akita.sh:816-841` | 2 commits identificados em 31/10, BACKLOG:1147. | JA FAZ | Padrão e lápides registrados. |
| 1148 | Pre-push e JA VERDE | Não. Selo executado antes do atalho. `bin/pre-push.sh:33-38,66-70` | [nao medido]. Sonda: commit posterior à régua. | JA FAZ | Guarda antecede o atalho. |
| 1148 | Mutantes merge/piso | Casos presentes. `bin/tests/test_lei_akita.sh:818-841,1006-1011` | [nao medido]. Sonda: mutantes existentes. | JA FAZ | Merge e piso têm cobertura escrita. |
| 1174 | a. p_teste | Absorvido. Testes agora são do Codex pela regra nova. `CLAUDE.md:329-335`, `bin/codex_pergunta.sh:320-335` | [nao medido]. Sonda: recusa indevida por caminho. | JA FAZ | Corte posterior substituiu a restrição. |
| 1174 | b. Caminho relativo | Não. p_fora deixou de liberar opus; retorna NEG_MODELO. `bin/disjuntor.py:4023,4126-4150,4220-4226` | [nao medido]. Sonda: ARQUIVOS relativo a app/. | JA FAZ | Caminho sozinho não autoriza opus. |
| 1174 | c. RAIAS 3 | Não. Lista literal comparada. `bin/tests/test_agente_no_modelo.sh:387-391` | [nao medido]. Sonda: alterar lista sintética. | JA FAZ | Selo já compara a lista. |
| 1174 | d. tblib | Contador, dependência e teste existentes. `app/chamados/management/commands/tblib_ausente_na_imagem.py:15-20`, `app/requirements.txt:50`, `app/core/tests/test_contract_tblib_no_paralelo.py:24-49` | [nao medido]. Sonda: contador existente. | FECHAR | Ausência efetiva na imagem [nao verificado]. |
| 1182 | Clear sem marco | Risco permanece se SessionStart não dispara. Caso correlato fechado em 11/12 sem mexida. `bin/hook_stop_fila1.py:1379-1415`, `.claude/settings.json:49-57`, `app/docs/BACKLOG.md:2871` | 64% versus 17,6% em 30/10, BACKLOG:1182. Sonda: evento clear versus marco. | FECHAR | Reincidência desde dezembro [nao verificado]. |
| 1206 | B4-CODEX | Absorvido por aviso e medida. `bin/disjuntor.py:160-162,2925-2932,4810-4818`, `app/docs/PROMPTS.md:3044-3045` | [nao medido]. Sonda: orçamento diário publicado. | JA FAZ | Corte posterior converteu B4 em aviso. |
| 1206 | ANEXO-ENXUTO | Implementado. `bin/disjuntor.py:2965-2968,3093-3105` | [nao medido]. Sonda: negativas de anexo cheio. | JA FAZ | Guarda existe. |
| 1206 | C1-PISO | Implementado pelo piso medido. `bin/hook_stop_fila1.py:1414-1429`, `bin/orcamento_contexto.py:287-294,435-439` | [nao medido]. Sonda: limiar versus disparo. | JA FAZ | Gatilho lê piso medido. |
| 1206 | ESTADO | Publica medidas. `bin/gerar_estado.py:276-282`, `bin/disjuntor.py:4821-4847` | [nao medido]. Sonda: publicação corrente. | JA FAZ | Medidas já aparecem no ESTADO. |
| 1211 | Máscara 0x | Não. Ordem corrigida e casos fixos escritos. `bin/tests/test_b3_solta_sozinho.sh:2012-2017,2148-2189` | 17/12, 1 falso vermelho entre 140 selos. Em 20/12, 142 verdes. `app/docs/RELATO.md:15457,4798` | JA FAZ | Absorvida pela B3-SOLTA-INSTAVEL, BACKLOG:1208. |
| 1212 | AGENTS e selo | Candidata guardada; gerador não localizado [nao verificado]. `app/docs/BACKLOG.md:1212` | A/B original 4×4, 30/10. `app/docs/RELATO-ARQUIVO.md:48739` | FECHAR | A/B neutro, nenhum desbloqueio demonstrado. |
| 1212 | Brief independente | Wrapper recebe pergunta integral. `bin/codex_pergunta.sh:955-981`; conduta atual em `app/docs/CORTES.md:1154` | [nao medido]. Sonda: viés por hipótese no brief. | FECHAR | Conduta existente; dano não comprovado. |
| 1212 | Texto GPT-6 e remedição | Candidata não pousada. `app/docs/BACKLOG.md:1212` | Remedição neutra, 30/10. `app/docs/RELATO-ARQUIVO.md:48736` | FECHAR | Nenhum ganho comprovado. |
| 1225 | B1 dias | Absorvido pela UI-RESCISAO, pousada em 06/12. `app/templates/folha/_rescisao_posicao.html:43-52`, `app/docs/BACKLOG.md:1545` | [nao medido]. Sonda: divergência dos dias exibidos. | JA FAZ | Dias já apresentados na gaveta. |
| 1225 | B4 retenções | Absorvido pelo informativo ao DP. `app/folha/export.py:1466-1478`, `app/templates/folha/_rescisao_posicao.html:76-78`, `app/docs/CORTES.md:881` | [nao medido]. Sonda: informação faltante ao DP. | JA FAZ | Corte posterior governa a saída. |
| 1225 | Papel construtor | Absorvido pela L-126. `app/docs/LEIS.md:149`, `bin/codex_pergunta.sh:1145-1149` | [nao medido]. Sonda: chamadas pelo papel. | JA FAZ | Construtor é papel implementado. |
| 1230 | Cópia, sandbox, cabeçalho | Pousado em 29/10. `bin/codex_pergunta.sh:928-981,1158-1159`, `app/docs/RELATO-ARQUIVO.md:49079-49083` | [nao medido]. Sonda: chamada pelo wrapper. | JA FAZ | Via de leitura implementada. |
| 1230 | Teto e sessão | Teto atual 6, sessão registrada. `bin/codex_pergunta.sh:147-148,1268`, `CLAUDE.md:340` | [nao medido]. Sonda: simultaneidade efetiva. | JA FAZ | Teto posterior e registro implementados. |
| 1230 | Conduta do verificador | Escrita na skill. `.claude/skills/cura-e-selos/SKILL.md:32-37` | [nao medido]. Sonda: briefs com hipótese. | JA FAZ | Regra de independência registrada. |

**Cortes que merecem registro específico**

- **1104/1105:** PDC-DESENHO, de 31/10, mandou estacionar antes da décima volta, sem prazo de retomada. Pergunta: **Ronald autoriza reabrir a PDC com juiz único da causa da morte do mutante e novo teto?** `app/docs/PROMPTS.md:1768`, `app/docs/RELATO-ARQUIVO.md:48136,46220`. Literal próprio no CORTES [nao verificado].
- **1212:** CONSTRUTORES-EM-VOO condicionou o pouso à entrega dos briefs F1/V-FASE. Palavra pessoal obrigatória [nao verificado]. `app/docs/BACKLOG.md:1212`, `app/docs/RELATO-ARQUIVO.md:46522`
- **1225:** Eventual mudança dos juízes de turno e férias cruzaria PIRAMIDE-DOS-JUIZES. A gaveta já consome essas fontes. `app/folha/services/rescisao.py:127-134`

**Nenhuma obra abre.** Portanto, não há pedido de construtor a preparar pelo critério de `app/docs/PROMPTS.md:3502` e `CLAUDE.md:273-283`.

## 02/01 06:23 · sessao e69cee8719b6 · ENTRADA-LOTE83-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1059

As 15 linhas do anexo conferem com o BACKLOG. O arquivo `x_1_linhas.md` e os metadados Git estão indisponíveis na cópia [nao verificado].

**Regra de entrada.** Abaixo de 10 pessoas, sem dinheiro exportado errado, cabe lista ao DP. Juiz em obra pertence à sua dona. Toda obra precisa de teto (CLAUDE.md:255-283). A PIRÂMIDE voltou em 31/12 para leitura e guarda P3. Cada conserto exige outra palavra do Ronald (app/docs/CORTES.md:4693-4709,4828-4831).

## Julgamento das 15 linhas

- **1036 — TT6.** O calendário já lê a lavra D4, mas o pendente foi mantido expressamente. A descrição antiga merece revisão, porém a baixa exige condição literal, censo não vazio, contador e reversão. [nao medido]. Cruza PIRÂMIDE e PILULA pelo calendário. Autoriza baixar TT6 após cumprir as quatro condições da L-118? (app/core/juizes.py:891-896, app/colaboradores/services/calendario.py:867, app/docs/LEIS.md:141, app/docs/CORTES.md:768).
- **1058 — LEN-VIVOS (c).** Pousado. A execução já lê a lavra por `pode_executar_csf`. O emissor retroativo continua passando `len(vivos)`, mas consome apenas FURO_SEM_COBRANCA, para o qual esse parâmetro é inerte. A diferença entre universos permanece no alarme. (app/docs/BACKLOG.md:1058,1061, app/ponto/management/commands/supra_juiz.py:193-234, app/ponto/management/commands/emitir_furo_retroativo.py:106-115).
- **1059 — A6.** Defeito permanece. Em 31/10, 23:3x, acusava cobrança sem furo em 2 dias-pessoa da empresa 2 e 1 da empresa 3. A lavra dizia cobrado. IDs, dias e incidência atual [nao verificado]. Cruza PIRÂMIDE. Autoriza migrar o alarme A6 para a lavra na obra dona? (app/docs/BACKLOG.md:1059, app/ponto/supra_juiz.py:545-552, app/ponto/management/commands/supra_juiz.py:243-254, app/docs/CORTES.md:4701).
- **1071 — LIVE-CELL.** Encerrada em 23/12. Linha escondida deixa de receber busca normal. Uma requisição já em voo ainda pode recolocar a linha filtrada. [nao medido]. Sem ocorrência persistida, mantém encerramento. Eventual reabertura exige prova nas duas cascas. (app/docs/BACKLOG.md:1071, app/static/js/live-cell.js:29-63).
- **1072 — BUGPAR103.** A corrida permanece em outro endereço. A pergunta é selecionada antes da trava, e a lista pode usar a instância antiga após a recusa. Em 17/12, universo de 103 perguntas, 44 pessoas. Dano da corrida [nao medido]. Cabe na próxima execução manual, pela lista impressa prevista no corte do K6. (app/chamados/management/commands/bug_par_103.py:54,119-128, app/chamados/services/validacao.py:370-378, app/docs/BACKLOG.md:1072, app/docs/CORTES.md:942).
- **1088 — NONE-LEITORES.** Cartório já pergunta ao juiz. Alertas, emissão retroativa, explicação do dia e relatório da frota ainda podem calar ou chamar de folga o indeterminado. Em 20/12, 30 dias de uma pessoa nas competências 12 e 01. A regra manda cobrar o limbo quando a ata não absolve. Lista de cadastro ao DP, eventual alteração de escala exige `!`. (app/docs/BACKLOG.md:1088, app/ponto/services/cartorio.py:1492-1495,1737-1740, app/ponto/management/commands/processar_alertas_avancados.py:49, app/ponto/management/commands/emitir_furo_retroativo.py:144, app/ponto/services/dia_do_colab.py:136, app/relatorios/dia_da_frota.py:50, app/docs/CORTES.md:867).
- **1096 — EMIS, três leitores.** `flip_auto` recusa a véspera indeterminada, auditor ignora a candidata, declaração omite seus marcos. O juiz distingue indeterminado de folga. [nao medido]. COBERTURA-PARCIAL pousou em 11/12. A dependência antiga acabou, mas a P4 continua fechada. Autoriza migrar os três leitores na obra dona? (app/ponto/services/flip_auto.py:222, app/chamados/management/commands/auditar_invariantes_chamados.py:1576, app/chamados/services/declaracao_texto.py:124, app/chamados/juizes.py:529-544, app/docs/BACKLOG.md:936,1096, app/docs/CORTES.md:4701).
- **1122 — ISENTO.** Superada por ISENTO-H10. `impressao_insumos` inclui isenção na regra 4+. Em 02/11, a tentativa antiga alcançava 868 status, 12 atas, 4 exportadas, 2 entradas e 5 saídas. L-124 revogou os avais antigos e reservou o passado ao BACKFILL-UNICO. A cura vigente já existe. (app/docs/BACKLOG.md:1122, app/ponto/services/cartorio.py:571-582,1657-1663, app/docs/LEIS.md:147, app/docs/CORTES.md:869).
- **1146(1) — DIFF.** Já lê HE100 feriado e partilha a folga pelo cálculo do fechamento. Divergência atual [nao medido]. (app/ponto/management/commands/diff_calculador.py:325,339, app/ponto/services/fechamento.py:1241-1258).
- **1146(2) — Noturnas.** Em 31/10, divergências estruturais de +372/+157 horas, com suspeita de régua e intermitente. Pessoas e dias [nao medido]. A O280 absorve expressamente as filhas V3. Noturno é fatia 7, teto de 3 voltas, pelo motor novo. (app/docs/BACKLOG.md:1146, app/docs/CORTES.md:3947,4635-4650).
- **1146(3) — CCT.** O caminho antigo ainda resolve régua pelo início da janela; o cadastro novo resolve por dia. Exemplo nominal [nao verificado]. Pertence à O280, fatia 4, teto de 1 volta. O motor pagador segue sob a guarda do Ronald. (app/escala/alimentacao.py:488-504,662, app/ponto/calculador/cadastro.py:27-55, app/docs/CORTES.md:3930-3945).
- **1146(4) — Cadastro.** Um dia da competência 09 tinha célula gerada por vínculo intermitente encerrado. Hoje o juiz devolve vínculo ausente quando a geradora perdeu vigência. Lista ao DP, correção de vínculo mediante `!`. (app/docs/BACKLOG.md:1146, app/escala/alimentacao.py:289-306).
- **1151(1) — Travas.** Ordem global e releitura já existem, inclusive no reapontamento. Deadlock atual [nao medido]. (app/chamados/models.py:789-809,3264-3365, app/chamados/services/fio.py:1530-1572).
- **1151(2) — Ramo admin morto.** O trecho citado foi substituído. Dano [nao medido]. Fecha a entrada. (app/ponto/portas/celula.py:640-670).
- **1151(3) — SUPERAR.** A porta antiga morreu, mas a matriz ainda responde SUPERAR. A etiqueta também tem leitor histórico legítimo. L-111 exige tratar o juiz sobrevivente. [nao medido]. Autoriza retirar a transição órfã preservando a leitura histórica? (app/chamados/models.py:888-892, app/chamados/catalogo/motor.py:97,118, app/ponto/services/cluster_espurio.py:140, app/docs/LEIS.md:139).
- **1151(4) — Limbo de folgas.** A recusa de reata hoje mantém o furo vivo e desfaz a reata. A condição denunciada deixou de justificar obra. [nao medido]. (app/chamados/services/limbo_folgas.py:292-338).
- **1151(5) — Marco aceso.** C2 ainda usa veto geral sem a exceção explícita do marco. Há outros caminhos que consultam o marco corretamente. Ocorrência [nao medido]. Autoriza a fatia da PIRÂMIDE para unificar esse leitor? (app/chamados/reconciliador.py:1112-1116,1378-1400, app/ponto/marcos.py:169-210, app/docs/CORTES.md:4701).
- **1151(6) — Comentário.** O comentário agora corresponde à guarda de fato novo após decisão administrativa. (app/chamados/models.py:1441-1455).
- **1151(7) — Marca de árvore.** A prova moderna identifica a árvore. O `.out` antigo e seu dano [nao verificado]. Fecha. (bin/selos_pouso.py:44,79,102-113).
- **1151(8) — Ressuscitar.** Existe leitura pura do universo e trilha do ato. O corte de 17/11 determina competência entregue para lista DP e aberta para admin. Registrado até a fatia dona do leitor da tarefa, que deve publicar estoque antes do pouso. [nao medido]. (app/chamados/models.py:1574-1658,4907, app/docs/CORTES.md:955, app/docs/BACKLOG.md:2264).
- **1183 — ANALISAR.** Já relê sob trava antes de decidir. Um chamado encerrado por outro escritor encontra a matriz que recusa ANALISAR. Caso histórico concreto [nao medido]. (app/chamados/models.py:789-809,894-903, app/chamados/catalogo/motor.py:113-118).
- **1237 — E2 EMISSORES.** Defeito permanece: em 17/12, 05:02, 8 faltas em folga, 4 pessoas. A porta veta feriado e consulta célula, mas não veta diretamente a folga avulsa da pessoa. O correto é calar a cobrança quando essa folga vence. Cruza PIRÂMIDE, cabe lista DP. (app/docs/BACKLOG.md:1237, app/ponto/management/commands/detectar_ausencias.py:618-642, app/ponto/precedencia.py:244-288, app/docs/CORTES.md:868).
- **1250(3) — Pergunta viva.** Em 27/11, 99 chamados retidos. Col824, #36444 e #39230, disputa #5271. Hora e dia do fato [nao verificado]. A guarda ainda retém chamados com pergunta viva sem reata. O juiz já absolve parte desses casos; reincidência atual [nao verificado]. Autoriza tratar o saldo na PIRÂMIDE? (app/docs/BACKLOG.md:1250, app/chamados/models.py:427-479, app/chamados/juizes.py:1671-1700).
- **1250(5) — Resposta concordante.** A lei já foi respondida SIM em 27/11, 19:19, com trilha e sem vez imediata. C6 já reconhece concordância em certas condições; O168 ainda seleciona respostas sem veredito, inclusive concordantes. A via literal «confirmada pela batida» [nao verificado]. Autoriza construir a fatia registrada? (app/docs/RELATO-ARQUIVO.md:56803, app/chamados/juizes.py:1537-1599,1648-1658, app/chamados/models.py:2119-2151). Registro correspondente em CORTES.md [nao verificado].
- **1310 — Nasce em exportada.** #27308 nasceu em 30/09, 11:20, para 01/09 do col900. Em 17/12, 12 de 6.234 chamados, 10 pessoas. As portas ainda não têm veto geral de exportação. L-092 protege o gravado; o corte de 28/12 autorizou guarda específica da virada, depois encerrada em 29/12, com lista ao DP. Autoriza guardar apenas o nascimento automático em competência entregue, preservando o ato humano? (app/docs/BACKLOG.md:1310, app/chamados/models.py:1002-1020,1158-1195, app/docs/LEIS.md:127,160, app/docs/CORTES.md:3578-3589,3694-3704).
- **1317 — Origem S84.** Já faz. A materialização exige resposta conforme L-130 e recusa plantio sem anuência. O lote histórico de 16/08, 13:52, tinha 1.753 batidas em 329 pessoas, com golden col438. A origem está curada. (app/docs/BACKLOG.md:1317, app/chamados/services/materializacao.py:1518-1573, app/docs/LEIS.md:153).
- **1317 — Passivo.** Em 17/12, 819 batidas vivas, 191 pessoas, 566 dias, 7 folgas e 258 sem célula. O `!` histórico foi dado para 07–09/2026. O classificador ainda chama `None` de FOLGA. O comando retrata com trilha, mas sua execução não demonstra REGEN-EM-EXPORTADA. Ato adicional exige `!`, cruzando AEJ e PIRÂMIDE. (app/docs/BACKLOG.md:1317, app/ponto/services/passivo_s84.py:88, app/escala/models.py:1983-1986, app/ponto/management/commands/passivo_disputa_retro.py:35-43,119-175).
- **1317 — Marca no espelho.** Hoje a procedência diz «Sem pergunta de origem registrada». O corte pede «lançada sem resposta». Ocorrência atual em 12/01 [nao verificado]. Cruza AEJ pelo modelo de Batida. Autoriza explicitar a marca do passivo no espelho? (app/ponto/services/procedencia_batida.py:73-89, app/ponto/services/espelho.py:789-790, app/ponto/models.py:24,36-47, app/docs/BACKLOG.md:1317,2940).

## Sondas somente leitura para 12/2026 e 01/2027

Executar futuramente por empresa `e`, para `(m,a)=(12,2026),(1,2027)`, com `i,f=janela_fechamento(m,a,e)`. Para cada resultado `S={(colaborador_id,dia)}`, contar pessoas por `len({c for c,d in S})` e dias-pessoa por `len(S)`. Competência segue a janela empresarial (app/ponto/janelas.py:22-69, app/colaboradores/models.py:46). Nenhuma sonda foi executada [nao medido].

- **Base.** `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f))`; `H=ChamadoColaborador.objects.filter(colaborador__empresa=e)`; `V=H.filter(status_local__in=VIVOS)`; `P=PerguntaDisputa.objects.filter(disputa__colaborador__empresa=e,data_evento__range=(i,f))`; `d(ch)=dia_do_fato(ch,estruturado=True)`. (app/escala/models.py:1978-1986, app/chamados/models.py:53-82,3040-3075, app/chamados/juizes.py:92-143, app/chamados/catalogo/motor.py:24).
- **1036.** Por pessoa, chamar `contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=agora)`. Comparar `(status,status_rotulo)` de cada dia com `status_dos_dias_lavrados`, usando a mesma carga da janela. Contar pares divergentes. (app/colaboradores/services/calendario.py:404-469,867-928, app/ponto/status_dia.py:224-251).
- **1058/1059.** `call_command('supra_juiz',empresa=e.pk,ini=str(i),fim=str(f),dump=True,stdout=StringIO())`; do dump, extrair pares `COBRANCA_SEM_FURO` cuja `C.filter(colaborador_id=cid,data=d,veredito='cobrado').exists()`. Separar ausência de lavra. Para os dois universos, comparar nos chamados vivos do dia `len(vivos)` com a seleção `not dia_sem_trabalho(cel) and marcos_acesos(ch,cel) is not True`, sobre a ata publicada. A ata em voo original [nao verificado]. (app/ponto/management/commands/supra_juiz.py:49-65,193-254, app/ponto/services/cartorio.py:1739-1767).
- **1071.** Corrida de navegador sem persistência no modelo. Sonda mínima é disparar atualização e aplicar filtro durante a requisição, nas duas cascas. Contagem histórica de pessoas/dias [nao verificado]. (app/static/js/live-cell.js:29-63).
- **1072.** `P.filter(pk__in=_carregar_universo_bug_par().U103)`; selecionar `paridade_absolvida_bug_par_103(p)` e estratificar por `competencia_do_fato(p,e)`. Conta candidatas atuais. A mudança durante execução antiga [nao verificado]. (app/chamados/services/universo_bug_par.py:12-27, app/chamados/services/materializacao.py:279-292,872-887).
- **1088.** `S={(c.colaborador_id,c.data) for c in C.filter(trabalha__isnull=True) if not dia_sem_trabalho(c)}`. Para os emissores, conferir ainda `escala_vigente(c.colaborador,c.data).eh_dia_trabalho(c.data)` quando houver vínculo. Esse é o universo da divergência de predicado (app/chamados/juizes.py:529-544, app/escala/models.py:1339).
- **1096.** Flip: dias `C.filter(trabalha=False)` com marco que cruza meia-noite, comparar véspera `(v.trabalha is not True)!=dia_sem_trabalho(v)`. Auditor: iterar `FolgaDia.objects.filter(escala_colaborador__colaborador__empresa=e,data__range=(i,f))`, aplicar vigência e guarda exportada do próprio C5, comparar o mesmo predicado. Declaração: `grade_da_celula(c,d,d)['dias']`, comparar `tipo_dia!='trabalho' and not ausencia_parcial_cobra_o_resto(dia)` com `dia_sem_trabalho(cel)`. (app/ponto/services/flip_auto.py:211-225, app/chamados/management/commands/auditar_invariantes_chamados.py:1562-1580, app/chamados/services/declaracao_texto.py:124, app/escala/models.py:1879-1897).
- **1122.** `C.filter(colaborador__isento_ponto=True,julgada_em__isnull=False)` conta candidatas à comparação da impressão. A divergência exige comparar a impressão real pelos insumos do cartório, com `versao_para`. (app/ponto/services/cartorio.py:288,504,571-582, app/escala/models.py:2042, app/colaboradores/models.py:294).
- **1146(1)(2).** `diff_calculador --mes M --ano A --periodos-do-fechamento --pares-da-autoridade`, sem `--csv`, para cada competência. O comando fornece horas e pessoas/dias divergentes por rubrica. (app/ponto/management/commands/diff_calculador.py:35-67,625-631,731-734).
- **1146(3)(4).** Comparar `impressao_da_regua(get_motor_cct(c,i,tipo_escala=te))` com a régua do dia `k` e seu vínculo vigente, pelo `cadastro_dos_dias`. Cadastro: `C.filter(origem='gerada',escala_geradora__tipo_escala__tipo_ciclo='intermitente',escala_geradora__data_fim__lt=F('data'))`, mantendo existência de `EscalaColaborador.objects.filter(colaborador_id=cel.colaborador_id,tipo_escala__tipo_ciclo='6x1').filter(q_vinculo_cobre_a_data(cel.data))`. (app/core/regua_cct.py:463-511, app/ponto/calculador/cadastro.py:27-55, app/escala/alimentacao.py:221-245).
- **1151(1)(2)(6)(7).** Deadlock, ramo removido, comentário e arquivo de prova não têm contagem exata de pessoas/dias demonstrável pelos modelos [nao verificado].
- **1151(3)(4).** `H.filter(status_local='superado')` conta o acervo histórico por `d(ch)`. Para agrupamento, `H.filter(contexto_json__has_key='agrupado_em')`, separar terminal com pergunta ainda viva por `pergunta_viva(p)` e pai ainda vivo. (app/chamados/models.py:67-70,905-925, app/chamados/services/limbo_folgas.py:292-338).
- **1151(5)(8).** C2: `P.filter(chamado_destino__isnull=True,motivo__in=MOTIVOS_DO_DIA_SEM_FECHAR)` e reunir candidatas com `fato_do_marco_no_espelho(p) is True`, `pergunta_viva(p)` e `celula_veta_cobranca(p.colaborador_id,p.data_evento)`. Ressuscitadas efetivas: `DecisaoPergunta.objects.filter(da_ressuscitacao=True,ato='reabertura',pergunta__in=P).values_list('pergunta__colaborador_id','pergunta__data_evento').distinct()`. Estoque potencial por `ch.perguntas_a_ressuscitar()`. (app/chamados/reconciliador.py:998-1116, app/chamados/models.py:1574-1658,4907).
- **1183.** `LogAuditoria.objects.filter(modelo='ChamadoColaborador',acao='estado_chamado').order_by('objeto_id','id')`. Procurar atos consecutivos cujo primeiro termina em estado terminal e o segundo declara anterior aberto/registrado e posterior em análise. Mapear ao chamado por `objeto_id` e `d(ch)`. Causa concorrente exata [nao verificado]. (app/core/models.py:349-371, app/chamados/models.py:328-333).
- **1237.** `V.filter(modulo_origem='batida_ausente')`, selecionar `f=fatos_do_dia(ch.colaborador,d(ch))` com `f['faixa']=='folga' and f['fatos']['folga_lancada']`. Separar folga manual de vínculo antigo por `FolgaDia.objects.filter(escala_colaborador__colaborador=ch.colaborador,data=d(ch),calendario_origem__isnull=True)`. (app/ponto/precedencia.py:274-288,418-499, app/escala/models.py:1879-1897).
- **1250(3).** `V.filter(modulo_origem='batida_ausente')`; selecionar `ch.premissa_regularizada()` e `v,r=ch._plano_pergunta_viva('resolvido')` com `bool(v) and r is None`. (app/chamados/models.py:427-450,1358-1415).
- **1250(5).** `DisputaSupervisao.sem_veredito_entre(P.filter(conversa=False),ignorar_tranca=True)`; selecionar `_resposta_concorda_com_a_luz(p,DecisaoPergunta.composta(p).resposta_colab) is True`. (app/chamados/models.py:2119-2151, app/chamados/juizes.py:1537-1599).
- **1310.** Para cada `ch` de `H`, com `d(ch)` na janela, buscar `x=ExportacaoDominio.objects.filter(empresa_id=e.pk,mes=m,ano=a,gerado_em__lte=ch.criado_em).order_by('-gerado_em','-pk').first()`. Conta se `x and (x.invalidada_em is None or x.invalidada_em>ch.criado_em)`. Agrupar também `modulo_origem`. Mudança posterior de empresa ou dia impede reconstrução histórica integral [nao verificado]. (app/folha/models.py:106-125,150-171, app/folha/export.py:731-769).
- **1317.** `ponto.services.passivo_s84.classificar()` é leitura. Agrupar por `competencia`, `classe`, `colaborador_id`, `dia`; conferir FOLGA exclusivamente com `CelulaDia.trabalha is False`. Separar indeterminado e sem turno. O comando `passivo_disputa_retro` escreve arquivo inclusive no dry. (app/ponto/services/passivo_s84.py:50-105, app/ponto/management/commands/passivo_disputa_retro.py:105-114).

## Fecho

Teto de **zero voltas de obra independente** para estas entradas. As fatias da O280 conservam seus tetos autorizados. Alterar motor pagador, gravado exportado, escala, vínculo ou migration exige o aval correspondente (CLAUDE.md:193-195,275-283, app/docs/CORTES.md:3938-3945,4648-4650).

| Linha | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1036 | TT6 | ESPERA PALAVRA | Falta condição literal para baixar pendente | app/core/juizes.py:891 |
| 1058 | c | JA FAZ | Escritor já consulta lavra | app/ponto/management/commands/supra_juiz.py:214 |
| 1059 | A6 | ESPERA PALAVRA | PIRÂMIDE exige autorização | app/docs/CORTES.md:4701 |
| 1071 | Live-cell | FECHAR | Encerramento existente, corrida sem dano medido | app/docs/BACKLOG.md:1071 |
| 1072 | Pauta | LISTA AO DP | Corrigir leitura no próximo ato manual | app/chamados/management/commands/bug_par_103.py:119 |
| 1088 | Cartório | JA FAZ | Consulta juiz único | app/ponto/services/cartorio.py:1737 |
| 1088 | Demais leitores | LISTA AO DP | Uma pessoa, saída de cadastro | app/docs/BACKLOG.md:1088 |
| 1096 | Flip | ESPERA PALAVRA | Fatia PIRÂMIDE | app/ponto/services/flip_auto.py:222 |
| 1096 | Auditor | ESPERA PALAVRA | Fatia PIRÂMIDE | app/chamados/management/commands/auditar_invariantes_chamados.py:1576 |
| 1096 | Declaração | ESPERA PALAVRA | Fatia PIRÂMIDE | app/chamados/services/declaracao_texto.py:124 |
| 1122 | Isento | JA FAZ | Absorvida pelo horizonte H10 | app/docs/CORTES.md:869 |
| 1146 | 1 | JA FAZ | Instrumento lê a p

[truncado em 20000 de 21850 caracteres]

## 02/01 06:22 · sessao 8d2980b72edc · O280 · leitura · origem=Code

RESUMO: achado | proximo: aprovar a troca de 6 linhas e rodar os REDs | onde: app/ponto/calculador/he_diaria.py:169

Referências: C = `app/ponto/calculador/`, T = `app/ponto/tests/`, L = `app/docs/LEIS.md`.

### 1. Os três casos pela regra

Quatro dias autorizados de 528 min somam 2.112. Carga semanal de 2.520. A L-097 exclui a entrada antecipada diurna do trabalho e conserva a saída tardia, sujeita à decisão. L:117.

- **Segunda partida recusada:** 07–12/16:40–20:20. Trabalho = 300−60+220 = 460. Excedente semanal = 460+2.112−2.520 = 52. Retenção = 20. **Autorizados = 32.** L:117.
- **Feriado com recusa expressa:** 07–12/16:45–20:30. Trabalho = 300−60+225 = 465. Excedente = 57. Retenção = 30. **Autorizados = 27.** A dobra automática pela escala certa continua sendo a regra geral. A hipótese de recusa expressa já está contemplada em T/test_v3_ajustes_semanais.py:118–120 e L:117.
- **Saída indecisa:** 07–12/17:10–20:20. Trabalho = 300−60+190 = 430. Excedente = 22. Retenção da saída = 20. **Autorizados = 2.** Os 20 minutos ficam sujeitos à decisão administrativa. L:117.

### 2. A menor troca

```diff
diff --git a/app/ponto/calculador/he_diaria.py b/app/ponto/calculador/he_diaria.py
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -99,7 +99,10 @@ def he_diaria(rs, c, p, intra, trabalho, base, janela):
         certa = not any('escala incerta' in r.pendencias for r in rs)
         campos = (*RUBRICAS[:4],*RUBRICAS[6:]) if feriado else RUBRICAS[4:6]
         if negada:
-            return _resultado(retidos=_retidos(trabalho,janela,_medida(trabalho)-(0 if folga else c.regua.previsto_min or 0)))
+            pontas = _fora(trabalho,base)
+            saldo = max(0,_medida(trabalho)-(0 if folga else c.regua.previsto_min or 0)-_medida(pontas))
+            retidos = _unir((*pontas,*_retidos(_fora(trabalho,pontas),janela,saldo,minimo=1e-7)))
+            return _resultado(retidos=retidos if sobra(_medida(pontas)+saldo) else ())
         if folga and any('classificação do cadastro indisponível' in r.pendencias for r in rs):
             return _resultado(causa='classificação do cadastro indisponível',campos=campos,pendente=None)
         if feriado and intra.indenizado is None:
@@ -167,7 +170,7 @@ def he_diaria(rs, c, p, intra, trabalho, base, janela):
     livres = _fora(trabalho,_unir(t for q in cotas for t in q.trechos))
     livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres
-    retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
-    pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
+    pontas = _dentro(livres,ponta) if not autorizada else ()
+    retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
     retidos = _unir((*pontas,*_retidos(_fora(livres,pontas),janela,retido-medida(pontas),fator,minimo=1e-7))) if sobra(retido) else ()
     espera_100 = max(0,pendencia-degrau) if pendencia is not None else 0
     noturna = _medida(_dentro(retidos,janela))
```

**6 linhas entram.** A ponta física estabelece o mínimo da retenção. O saldo adicional ocupa somente os trechos restantes. A semana desconta esses trechos na unidade legal correspondente. C/he_diaria.py:137–171, C/ajustes_semanais.py:27–41.

O feriado precisa da primeira alteração porque seu ramo retorna antes da retenção normal. C/he_diaria.py:98–102.

### 3. Guardas refeitas com a troca

| Caso | Conta após a troca | Referência |
|---|---|---|
| Entrada recusada | 5×528−2.520−0 = **120** | T/test_v3_ajustes_semanais.py:126–131 |
| Entrada e saída recusadas | 2.640+60−2.520−60 = **120** | T/test_v3_ajustes_semanais.py:128–132 |
| Noite 22–07, entrada às 21 | 5×480×8/7+60−2.520−60 = **222,857** | T/test_v3_ajustes_semanais.py:133–139 |
| Partida, entrada às 07 | 480+4×528−2.520−0 = **72** | T/test_v3_ajustes_semanais.py:140–142 |
| Entrada 07:57, saída 17:52 | 2.644−2.520−4 = **120** | C/noturno.py:108–116, C/ajustes_semanais.py:35–37 |
| CCT, partida 10–14/18–22 | Sem aval = 60+60×8/7 = 128,571. Retido = max(68,571;128,571−60) = **68,571** | C/he_diaria.py:129–151,169–171 |
| 12x36 com dobra | 14×660 = 9.240. Dobra = **660**. Semana fora do cálculo | T/test_o280_fechamento.py:86–92, C/ajustes_semanais.py:19–23 |
| Horista | Retenção física = 0. 5×480÷6 = **400**. Reflexo pendente = 60÷6 = 10 | T/test_v3_ajustes_semanais.py:143–147 |
| Folga recusada | Trabalho 240, retenção 240. Excedente adicional autorizado = **0** | C/he_diaria.py:102, T/test_o280_fechamento.py:150–155 |
| Duas jornadas | Normal 630 + folga 420 = 1.050. Folga autorizada = **420**. No misto feriado recusado, 1.140−660 = **480** retidos | T/test_v3_he_diaria_dos_julgados.py:129–154 |

### 4. Testes para colar [nao verificado]

Em `AjustesSemanaisTest`, após T/test_v3_ajustes_semanais.py:142. São 12 linhas, contando as vazias.

```python
    def confere_ponta_real(self, decisao, feriado, volta, saida, trabalho, autorizado):
        js = dict.fromkeys(range(1,5), jornada('17:48',528))
        c,n = semana(JAN,js|{0:('08:00 20:00 12:00 16:00',f'07:00 12:00 {volta} {saida}',480,dict(decisao=decisao,feriado=feriado,dobra=feriado))})
        s, = apura(c,n)
        self.assertEqual((n[JAN].trabalho_min,s.excedente,s.autorizada,s.pendente),(trabalho,trabalho+2112-2520,autorizado,0))
        self.assertEqual(n[JAN].semana.tolerados,((instante('20:00',JAN),instante(saida,JAN)),))
    def test_RED_ponta_recusada_com_atraso(self):
        self.confere_ponta_real('nao',False,'16:40','20:20',460,32)  # L-097: hoje 52.
    def test_RED_ponta_recusada_no_feriado(self):
        self.confere_ponta_real('nao',True,'16:45','20:30',465,27)  # L-097: hoje 57.
    def test_RED_ponta_indecisa_com_atraso(self):
        self.confere_ponta_real(None,False,'17:10','20:20',430,2)  # L-097: hoje 22.
```

Vermelhos previstos por leitura. O primeiro tem sem aval = 80−40 = 40; o terceiro, 80−70 = 10. Ambos perdem a retenção ao descontar 60. O feriado perde porque 465−480 < 0. C/he_diaria.py:102,129–171.

### 5. Três defeitos para plantar

- `retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))` → cai `test_RED_ponta_recusada_com_atraso`, 52 em vez de 32. C/he_diaria.py:169–171.
- `pontas = ()` no ramo de feriado recusado → cai `test_RED_ponta_recusada_no_feriado`, 57 em vez de 27. C/he_diaria.py:101–102.
- `pontas = _dentro(livres,ponta) if negada else ()` no ramo normal → cai `test_RED_ponta_indecisa_com_atraso`, 22 em vez de 2. C/he_diaria.py:169–171.

### 6. Limites

- A quantidade diária à espera ainda merece estudo próprio. No terceiro caso, `pendente_min` continua 10, embora existam 20 minutos físicos retidos. C/he_diaria.py:151–155,174–177.
- Decisões diferentes em duas jornadas e o ramo especial do feriado misto continuam sujeitos à composição existente. C/noturno.py:79–99,116.
- Permanecem as duas ocorrências da fila anterior, causas repetidas e espera inferior a um segundo. C/ajustes_semanais.py:81–93, C/fechamento.py:66–67.

Veredito por leitura. Nenhum arquivo alterado. Execução dos testes, hash independente e ocorrência em produção [nao verificado]. [nao verificado]

## 02/01 06:21 · sessao 7a6316af72ff · IMPORT-TARDIO-PREMISSA-DO-TOPO · construtor · origem=Code

RESUMO: verde | proximo: certificação Code e opus verificador | onde: bin/import_tardio_contra_o_ar.py:196

### Conferência

- Fechos separados por servidor e alcance transitivo dos imports tardios. `bin/import_tardio_contra_o_ar.py:206`
- **Teto respeitado: 90/90 linhas acrescentadas**, contra `f600735826`. `bin/import_tardio_contra_o_ar.py:154`
- Único arquivo alterado, com HEAD na BASE.

### Medição contra x_3 e x_4

| Servidor | Memória real | Fecho | Lidos tarde | Reais fora do fecho |
|---|---:|---:|---:|---:|
| saas_ui | 295 | 308 | 185 | **0** |
| saas_core | 152 | 167 | 243 | **0** |

`bin/import_tardio_contra_o_ar.py:207`

Com `COMMIT_NO_AR=f600735826`:

```text
IMPORT_TARDIO lidos_ao_subir=308+167 lidos_tarde=185+243 nomes_acusados=0
```

**Tempo: 9,49 s. RC 0.** `bin/import_tardio_contra_o_ar.py:285`

### RED e selo

Na BASE, o caso **d** falhou com RC 0, quando esperava RC 1. `bin/tests/test_import_tardio_contra_o_ar.sh:68`

Após a cura:

| Caso | RC esperado | RC obtido |
|---|---:|---:|
| Nada mudou | 0 | 0 |
| a | 1 | 1 |
| b | 0 | 0 |
| c | 0 | 0 |
| d | 1 | 1 |
| e | 0 | 0 |
| f | 2 | 2 |

`bin/tests/test_import_tardio_contra_o_ar.sh:64`

Corrida sem argumento idêntica à BASE, byte por byte, com `f600735826` e `a216cd89^`. O caso histórico continua acusando `previstas_do_periodo`. `bin/tests/test_import_tardio_contra_o_ar.sh:37`

### Três mutantes executados em cópia descartável

1. **Juntar novamente os servidores**, substituindo a linha 207 por:

   ```python
   b = _fecho({m: topo for m, (_, topo, _) in velho.items()}, raizes + ['config.urls', 'config.urls_core'])
   ```

   Caiu no caso **d**. `bin/tests/test_import_tardio_contra_o_ar.sh:68`

2. **Ignorar os imports de topo**, substituindo a linha 214 por:

   ```python
   for linha, dono, nomes in dentro:
   ```

   Caiu no caso **a**. `bin/tests/test_import_tardio_contra_o_ar.sh:65`

3. **Acusar também quando o dono é tardio**, substituindo na linha 215:

   ```python
   m in t and dono in b
   ```

   por:

   ```python
   m in t
   ```

   Caiu no caso **e**. `bin/tests/test_import_tardio_contra_o_ar.sh:69`

## 02/01 06:21 · sessao a2800d636bde · - · - · origem=Ronald (tmux)

- **1206 — JA FAZ.** B4 virou aviso e orçamento medido (`bin/disjuntor.py:160-162,2925-2932,4810-4818`), ANEXO-ENXUTO está ativo (`:3093-3105`), C1 usa piso medido (`bin/orcamento_contexto.py:287-294`), ESTADO publica ambos (`bin/gerar_estado.py:276-282`). Impacto recente [nao medido].
- **1211 — JA FAZ.** Máscaras corrigidas e casos fixos em `bin/tests/test_b3_solta_sozinho.sh:2012-2017,2148-2189`. Vermelho falso em 17/12, 1 de 140 selos (`app/docs/RELATO.md:15457`). Absorvida pela B3-SOLTA-INSTAVEL, 142 selos verdes em 20/12 (`app/docs/BACKLOG.md:1208`, `app/docs/RELATO.md:4798`).
- **1212 — FECHAR.** Obra parada esperando briefs (`app/docs/RELATO-ARQUIVO.md:46522`, `app/docs/BACKLOG.md:1212`). Gerador/AGENTS ausentes [nao verificado]; wrapper recebe pergunta integral (`bin/codex_pergunta.sh:955-981`). A/B neutro, empate original 4×4 e remedição 3×4 nos achados Opus (`app/docs/RELATO-ARQUIVO.md:48736,48739`). Trava recente [nao verificado]. Briefs de construtor hoje seguem outro corte (`app/docs/CORTES.md:1154`).
- **1225 — JA FAZ.** Papel absorvido pela CODEX-CONSTRUTOR-NEGOCIO (`app/docs/RELATO-ARQUIVO.md:46521`, `app/docs/LEIS.md:149`, `bin/codex_pergunta.sh:1145-1149`). B1 diário entregue na UI-RESCISAO, pousada 06/12 (`app/docs/BACKLOG.md:1545`, `app/templates/folha/_rescisao_posicao.html:43-52`). B4 absorvido pelo informativo ao DP, conforme corte vigente (`app/docs/CORTES.md:881`, `app/folha/export.py:1466-1478`, `app/templates/folha/_rescisao_posicao.html:76-78`). A antiga fonte B4 continua em `app/folha/fora_da_folha.py:327`. Mudança de juízes cruzaria PIRAMIDE (`app/folha/services/rescisao.py:127-134`).
- **1230 — JA FAZ.** Pouso de 29/10 (`app/docs/RELATO-ARQUIVO.md:49079-49083`). Wrapper copia por hash, impõe leitura e registra sessão (`bin/codex_pergunta.sh:928-940,1158-1159,1268`); teto ampliado a seis por medida de 29/10 (`:16-19,147`). Conduta de pergunta sem hipótese e conferência por amostra em `.claude/skills/cura-e-selos/SKILL.md:32-37`.

Moratória original em `app/docs/PROMPTS.md:3870`, soltura documentada em 13/12 (`app/docs/RELATO.md:11045,11054`). Cortes posteriores ainda restringem exceções a fatias expressamente autorizadas (`app/docs/CORTES.md:3510,4267,4296,5157`). Nenhuma dessas entradas exige construção. Teto zero voltas, sem alterações sujeitas a !.

1131, complemento solicitado: medida de 31/10 de 42,7 KB (`app/docs/RELATO-ARQUIVO.md:48234`), teto solucionado por ponteiros, 30.000 B com folga de 2 KB (`app/docs/PROMPTS.md:1729`). A/B separado [nao medido].

## 02/01 06:21 · sessao 6ff4307248f9 · - · - · origem=Ronald (tmux)

- **1127.1, .3, .4 — JA FAZ.** Cabeçalho isolado, validação da cauda, limite do segundo `# RELATO` e respectivos casos escritos. `bin/disjuntor.py:753-758,1125-1134`, `bin/tests/test_disjuntor.sh:900-911,936-938`, `bin/hook_stop_fila1.py:540-570`.
- **1127.2, .5 — FECHAR.** Teste de caixa isolada no chamador permanece incompleto. UTF-8 após o bloco encerrado pode ficar sem decodificação. Dano posterior [nao verificado]. `bin/tests/test_disjuntor.sh:909-911,954-959`, `bin/disjuntor.py:1320-1352`.
- **1129 — FECHAR.** `ANEXO_CHEIO` segue sem PISTA.md, serve para recusar anexos grandes nas voltas intermediárias. Dano [nao medido]. `bin/disjuntor.py:2970,3098-3105`, `app/docs/RELATO.md:17621`.
- **1131 — FECHAR.** Gerador ausente, contexto guardado, A/B anterior neutro. Teto respondido com ponteiros e 30.000 B. `app/docs/BACKLOG.md:1212`, `app/docs/RELATO-ARQUIVO.md:48736-48739`, `app/docs/PROMPTS.md:1729`.
- **1147 e 1148 — JA FAZ.** Universo, lápides, chamada antes do atalho do pre-push, fixtures de merge e piso presentes. `bin/tests/test_lei_akita.sh:475-481,507-539,818-841,1006-1011`, `app/docs/LAPIDES.md:804-805`, `bin/pre-push.sh:33-38`.
- **1174a–c — JA FAZ.** Regra nova permite testes pelo Codex, p_fora não concede vaga opus, selo compara RAIAS 3. `CLAUDE.md:329-335`, `bin/codex_pergunta.sh:320-335`, `bin/disjuntor.py:4023,4126-4150,4220-4226`, `bin/tests/test_agente_no_modelo.sh:387-391`.
- **1174d — FECHAR.** Existe contador, declaração da dependência e teste. Instalação efetiva [nao verificado]. `app/chamados/management/commands/tblib_ausente_na_imagem.py:15-20`, `app/requirements.txt:50`, `app/core/tests/test_contract_tblib_no_paralelo.py:24-49`.
- **1182 — FECHAR.** Caso correlato fechado em 11/12 sem intervenção. Stop ainda lê marco e depende do SessionStart gravá-lo. Clears retrospectivos constam no RELATO, persistência efetiva [nao verificado]. `app/docs/BACKLOG.md:2871`, `bin/hook_stop_fila1.py:1379-1415`, `.claude/settings.json:49-57`, `app/docs/RELATO.md:800,202-204`.

Nenhum dano específico após 01/12 comprovado nesses itens [nao verificado]. Teto zero para encerramento conforme `app/docs/PROMPTS.md:3502` e `CLAUDE.md:273-283`. Nenhum arquivo alterado, teste ou suíte executado.

## 02/01 06:21 · sessao f32a749cb296 · ENTRADA-LOTE84-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1334

**Base da leitura.** O anexo foi fornecido na mensagem. O arquivo `x_1_linhas.md` e a identificação Git da cópia estavam indisponíveis [nao verificado]. Nenhuma consulta de produção foi executada. Aplico o limite de 10 pessoas, a preferência pela saída existente e a regra de dependência entre obras (CLAUDE.md:255-283).

## Conferência das 14 linhas

**1255 — GATE10.** FATIA DA O280. Em 22/10, 40 pares pessoa-rubrica, 34 pessoas de 230, ESTRUTURA 109 dias/26 pessoas, BATIDA 13 dias/10 pessoas, CADASTRO zero. Col79, 29/09, rubrica 8069 zerada contra 4,25 h devidas, horário [nao verificado]. O gate mudou de endereço e permanece em `app/ponto/motor_calculo_v2.py:2547`. O calculador novo ainda declara ausência de marco julgado em `app/ponto/calculador/pontualidade.py:144`. Prioridade 243, 75 dias/13 pessoas. Sete pares sem dia nomeado e cinco pessoas sem dono exigem correção do instrumento. BATIDA vai ao DP. L-084, L-093, L-099 e L-110 (`app/docs/LEIS.md:113,118,124,138`; `app/docs/BACKLOG.md:1255`). Teto da O280, zero volta independente, motor v2 exige `!`.

**1286 — SELO-TXT.** JA FAZ. Fechado em 28/09, 205 pessoas, três contadores zerados. A porta ainda mede e confere a coerência antes de emitir (`app/folha/porta_export.py:378,834`; `app/folha/views.py:208`). E6 de 92,9% perdeu a função de certificado (`app/docs/LEIS.md:159`). Caso de divergência hoje [nao verificado]. Cruza fechamento e calendário da PILULA. Teto zero (`app/docs/BACKLOG.md:1286`).

**1305 — DIA-PAGO S5.** FATIA DA O280. A dupla lavratura `motor`/`oraculo` existe e o espelho lê DiaPago (`app/ponto/services/fechamento.py:1516`; `app/ponto/services/espelho.py:477`). A substituição integral ainda espera a fatia 12 e o `!`. Exemplo de bateria do corte, semana 04–10/01, HE 120 min, reflexo 48 min no motor antigo contra 20 min pela regra. Produção atual [nao verificado]. Teto das fatias 8–10 de três voltas, sujeito às emendas (`app/docs/CORTES.md:4985,5005,5097`; `app/docs/BACKLOG.md:1785`). Remoção das antigas conciliações fica na dona. Cruza O280, PIRAMIDE e fechamento.

**1334 — BO-354.** O defeito do emissor permanece no código. A API chama detector que pareia sem ata e pode tomar o tipo gravado como papel (`app/api/views.py:460`; `app/chamados/detector_anomalias.py:29`; `app/ponto/utils_turno_orfao.py:20`; `app/ponto/turnos.py:1191`). Col354, 24–25/09, S07:01 E11:27 S12:30 E16:00, duas cobranças de saída em dias completos, mais P35636 em 23/09 cobrando saída quando faltava volta da pausa. O correto são zero cobranças nos dois dias completos. A inconsistência do carimbo já tem guarda na origem (`app/chamados/reconciliador.py:343`). FATIA DA PIRAMIDE, cruza juiz do turno e chamado, com o censo antes da construção. Teto proposto de uma volta na dona, zero independente. Caso atual [nao verificado] (`app/docs/BACKLOG.md:1334`; `app/docs/LEIS.md:116`).

**1335 — E6-14.** FECHAR o critério antigo. Os 14 tornaram-se 19 em 02/10. A certificação passou à bateria e o E6 foi aposentado em 11/12. Cadastro/batida confirmados vão ao DP, estrutura à O280. Remoção do instrumento espera palavra. Exemplo individual [nao verificado]. Teto zero (`app/docs/BACKLOG.md:1335,1349,2980`; `app/docs/CORTES.md:3750`; `app/docs/LEIS.md:159`).

**1336 — FOLGA-DIA-ERRADO.** Já existe diagnóstico A2/A8 e botão Plano de Folgas para 6x1. O juiz da escala veta 100% quando o cadastro não descreve o trabalho (`app/ponto/services/esmeril_espelho.py:81`; `app/escala/services/cadastro_realidade.py:867`; `app/escala/services/escala_certa.py:19`). A dupla recorrência 3/4 e a ação do Resolver para o vínculo ainda esperam corte. Caso quarta/domingo, horários e valores [nao verificado]. Impacto [nao medido]. Cruza Supervisor, PIRAMIDE e PILULA. Teto zero até autorização, alteração de escala/vínculo exige `!` (`app/docs/BACKLOG.md:1336`; `app/docs/CORTES.md:3431`). **Autoriza o chamado a oferecer correção da folga pelo cadastro, com trilha e `!` para aplicar?**

**1338 — GEO-DECISAO.** Ainda existe autorização com advertência; a recusa retrata a batida e volta a cobrar o furo. O desenho exige motivo catalogado, evidência congelada e decisão administrativa do dia (`app/chamados/services/acoes_chamado.py:241,380`). Etapa 2 reutiliza drawer e PDF. Cruza CENTRAL, Supervisor, GESTAO-DE-CAMPO e PILULA (`app/core/views_gestao_campo.py:209`; `app/ponto/services/geofence.py:95`; `app/colaboradores/services/drawer.py:17`). Dano, dia e horário atuais [nao medido]. Congelamento confirmado em 30/12, corte ainda pendente, zero voltas (`app/docs/CORTES.md:4095`; `app/docs/PENDENTES_RONALD.json:320`; `app/docs/LEIS.md:116,122`). **Autoriza que a recusa carimbada pelo admin decida o dia sem nova pergunta ao colaborador?**

**1338 — GEO-SILENCIO.** FECHAR a entrada de construção. O corte de 11/10 retirou o vigia da ordem e transformou o ping em requisito do próximo release de APK/iOS. Retorna quando houver ping e medida refeita. Já existe classificação de presença sem ping (`app/ponto/presenca.py:29`). X, Y e impacto de dezembro/janeiro [nao medido]. Cruza GESTAO-DE-CAMPO, turnos e crons. Zero voltas, eventual cadastro/migration exige autorização (`app/docs/BACKLOG.md:601`; `app/docs/PENDENTES_RONALD.json:2512`).

**1339 — O73b.** JA FAZ. A O73 foi arquivada como FEITA em 18/12. Col81, marco 16:00, retorno 18:29, cobrança histórica de 149 min contra zero de atraso devido à volta da pausa, +44,42 h no mês. O teste usa 01/09, 15:56/17:24/18:27/23:55. A guarda atual zera pontualidade das pontas internas e mantém a das externas (`app/ponto/motor_calculo_v2.py:3129`; `app/ponto/tests/test_o73_volta_do_intervalo.py:29,59,89`). Teto zero. Caso de regressão vai à bateria O280. Mexer na 09 exige `!` (`app/docs/BACKLOG.md:1579`; `app/docs/CORTES.md:1094`).

**1340 — CORTE-B-30.** LISTA AO DP. O comando já separa campos movidos fora do item e perda de hora com saída real. A contagem histórica foi 35 + 10; a remedição de 02/10 registra 30→16. O dado individual e os dias [nao verificado]. Cruza fechamento e motor novo. Zero voltas. Qualquer reapply da competência guardada exige `!` (`app/ponto/management/commands/aplicar_09_corte_b.py:92,256`; `app/docs/BACKLOG.md:1340,1349`; `CLAUDE.md:193`).

**1349 — PLACAR-E.** FECHAR os quatro entregáveis. Em 02/10, 89,2% na 09 e 87,4% na 10, distância 695/296 dias, 242 pessoas, contratos 8/22. Congelados remedidos e meta histórica superada pela L-114. O placar existe (`app/core/espelho_verdade.py:169`; `app/core/placar_estrutural.py:701`). Teto zero. Resultado de hoje [nao medido] (`app/docs/BACKLOG.md:1349`; `app/docs/LEIS.md:159`).

**1351 — R1.** O matcher passou a preferir o papel do turno, mantendo alinhamento por distância nos casos restantes (`app/escala/utils.py:617,666`). Em 30/09, somente um dos 98 casos tinha gravado coerente: col451, 01/08 06:51, E gravada e S atribuída. O achado anterior de col920, 01/09, perdeu 716 min após inverter 12:21 S. Caso atual [nao verificado]. Cabe pela porta supervisionada de tipo de batida. Cruzaria PIRAMIDE, O280 e AEJ se alterasse o juiz ou o registro. Zero voltas, `!` para intervenção no passado pago (`app/docs/RELATO-ARQUIVO.md:1758,1783,5999`; `app/docs/BACKLOG.md:1351`).

**1354 — ORFAOS-DO-MOTOR.** O primeiro órfão deixou de sê-lo: `fechamento` chama `particionar_ft`, que usa `feriado_em_dobra_do_ciclo` (`app/ponto/services/fechamento.py:1241`; `app/ponto/calculador/regras.py:445`). O segundo, `horas_extra_100_normal`, continua com somente a definição (`app/ponto/motor_calculo_v2.py:367`). Não há erro de dia demonstrado por essa função inativa. Censo histórico de 202 nomes em 15/10. Lápide e retirada dos testes são fatia da O280 sob L-111 e `!` do motor. Zero voltas independentes. MAX_TURNO_MIN permanece fora desta entrada, pertence à O276 (`app/docs/LEIS.md:139`; `app/docs/BACKLOG.md:1354,1781`).

**1422 — O121 F4.** FECHAR. Corte POUSO-REGRAVA-2212-1900 encerrou a fatia sem construir, manteve o clique atual e transferiu a regravação ao pouso de curas financeiras. A porta calcula em memória e classifica elegíveis (`app/folha/views.py:267,277`). Censo 22/12, empresa 2, 204 s e sete bloqueios. O corte manda manter a 10 fora e registra a execução de 11/12/01 em 22/12. Teto zero. Dia e valor de divergência atual [nao verificado] (`app/docs/BACKLOG.md:1422`; `app/docs/CORTES.md:1522`).

**1470 — HE-OCORRENCIA.** ESPERA `!`. O desenho de cinco degraus existe, mas as pontas ainda moram no JSON e as decisões são por pessoa/dia (`app/inteligencia/models.py:81`; `app/ponto/services/he_pendente_lavrado.py:238`; `app/ponto/models.py:1348`). A regra já distingue intervalo de ponta externa, como no col369 de 30/09, saída 12:45, 45 min anteriormente indevidos, correto zero (`app/ponto/janela_he.py:263`). Dano atual da representação em bloco [nao medido]. Cruza AEJ, O280, CENTRAL e Resolver (`app/chamados/services/resolver_he.py:24`). O corte de 01/10 está em PROMPTS, sua presença em CORTES [nao verificado]. Zero voltas até troca S5b, migration exige autorização (`app/docs/PROMPTS.md:336`; `app/docs/GRADE-MESTRA.md:125`). **Autoriza a migração das ocorrências após a troca do motor?**

## Sondas propostas, somente leitura

Em todas, repetir para `(m,a)=(12,2026),(1,2027)`, por empresa ativa, com `i,f=janela_fechamento(m,a,e)`. `N(S)=len({c for c,d in S}),len(S)` conta pessoas e pares pessoa-dia distintos. Nenhuma sonda foi executada (`app/ponto/janelas.py:66`; `app/colaboradores/models.py:40`).

- **1255/1305:** `diff_calculador --mes M --ano A --contra-gravado`, sem CSV. Contagens por rubrica, pessoa e dia, com diferença mensal gravada em separado. Mede divergência, certificação pela regra fica na bateria (`app/ponto/management/commands/diff_calculador.py:35,603,663`; `app/ponto/models.py:341,424`).
- **1286/1422:** `r=folha.porta_export.medir(e,m,a)` e `N({(x['colab'],x['dia']) for x in r['espelho_x_dia_pago']})`. Consultar também `r['fechamento_x_soma_dias_pagos']`, `r['espelho_x_dia_pago_nao_medido']` e `cartao_x_txt_divergentes --mes M --ano A --ids`. Divergência exclusivamente mensal não identifica dia (`app/folha/porta_export.py:724`; `app/ponto/models.py:341,434`).
- **1334:** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,motivo='orfao_14h',data_evento__range=(i,f))`; `N({(p.colaborador_id,p.data_evento) for p in perguntas_vivas_em_lote(P,agora=timezone.now()) if p.via_resolucao=='sem_turno_aberto'})`. Para emissão, comparar entradas abertas de `parear_turnos(list(batidas_apuraveis(c)))` com `turnos_do_colab(c,i,f)` por `entrada.pk`, recortando pelo dia do turno. (`app/chamados/models.py:3030,3196`; `app/chamados/juizes.py:2722`; `app/ponto/turnos.py:1993`).
- **1335/1349:** `e6_oraculo --mes M --ano A --so-txt` para os antigos não certificados e sem `--so-txt` para frota. Sem CSV. Resultado por dono, pessoas, dias e horas, como termômetro (`app/ponto/management/commands/e6_oraculo.py:294,423`).
- **1336:** `N({(c.pk,d) for c in Colaborador.objects.filter(empresa=e) for d in assinaturas_do_colab(c,i,f,so_escala=True).get('A8',[])})`. Para a dupla recorrência, por janela de 28 dias completos, cruzar `apurar_colab(c,inicio,fim)` com `fur>0` e `turnos_do_colab(c,inicio,fim)` fechados em `CelulaDia.objects.filter(colaborador=c,trabalha=False,data__range=(inicio,fim))`, agrupados por dia semanal, ambos com pelo menos três ocorrências. (`app/escala/models.py:1978`; `app/escala/services/furos_diarios.py:18`; `app/ponto/services/esmeril_espelho.py:94`).
- **1338:** `ids=LogAuditoria.objects.filter(modelo='Batida',acao='recusar_batida_fora_do_posto').values('objeto_id')`; `N(set(Batida.objects.filter(pk__in=ids,colaborador__empresa=e,timestamp__date__range=(i,f)).values_list('colaborador_id','timestamp__date')))`. Conta dias civis das marcas recusadas. A distinção trabalhou/não trabalhou ainda não é recuperável por motivo catalogado (`app/core/models.py:349`; `app/ponto/models.py:27`; `app/ponto/services/registro_batida.py:327`).
- **1338 ping:** formar turnos de `turnos_do_colab(c,i,f)` com entrada, excluídos isentos, associando o PK dessa entrada. `PingGeo.objects.filter(batida_entrada_id__in=ids,from_mock=False).values('batida_entrada_id').annotate(n=Count('pk'))`. Contar `N` por zero/1–3/4+ pings, incluindo entradas ausentes do resultado como zero (`app/ponto/models.py:1067`; `app/ponto/turnos.py:1993`).
- **1339:** candidatos reais via `DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia',colaborador__empresa=e,horas_atraso__gt=0)` e cruzamento pessoa/data com `CelulaDia.escala_geradora.tipo_escala.intervalo_modo='duracao'`. Conferir no motor somente os dias com vários blocos, pela guarda O73. A primeira consulta mede exposição, a confirmação exige identificar o bloco que sofreu desconto (`app/ponto/models.py:341,360`; `app/escala/models.py:159,1988`; `app/ponto/motor_calculo_v2.py:3156`).
- **1340:** comparar `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e)` com `recalcular_fechamento_mes(m,a,empresa_id=e.pk,somente_leitura=True,calcular_devido=True)`. Aplicar em memória os predicados `CAMPOS-CAMPOS_DO_ITEM-{'mes','ano','saldo_banco_horas'}` movidos e `_hora_total` com `_tem_saida_real_em_turno_aberto`. Conta pessoas separáveis hoje. A separação histórica e a atribuição diária não são recuperáveis pelo total mensal [nao verificado] (`app/ponto/management/commands/aplicar_09_corte_b.py:47,92,256`; `app/ponto/services/fechamento.py:654`).
- **1351:** para cada turno completo de `turnos_do_colab(c,i,f)`, selecionar tipos gravados alternando E/S e comparar cada marca ao mapa `papel_por_minuto_da_ata(c,i,f)` na chave de minuto local. Contar `N` dos turnos onde papel E/S contradiz tipo gravado. (`app/ponto/models.py:27`; `app/ponto/turnos.py:1652,1756,1993`).
- **1354:** candidatos à rubrica via `q=DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia',colaborador__empresa=e,horas_extras_100__gt=F('horas_extras_100_feriado'))`; `N(set(q.values_list('colaborador_id','data')))`. Mede exposição à rubrica. Impacto da função órfã exige censo de chamadas, que permanece zero fora da definição (`app/ponto/models.py:341,355`; `app/ponto/motor_calculo_v2.py:367`).
- **1470:** `ds=DecisaoHE.objects.vigentes().filter(colaborador__empresa=e,data__range=(i,f))`; `r=apurar(e,m,a,decisoes={(x.colaborador_id,x.data):x for x in ds})`; `N({(c['colab'],d['data']) for c in r['colabs'] for d in c['dias'] if d['pontas']})`. Repetir com `d['estado']=='sem_decisao'`, somar minutos e informar `r['erros']`. Universo atual do leitor são ativos (`app/ponto/models.py:1341,1378`; `app/ponto/services/he_pendente_lavrado.py:98,120`).

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1255 | Estrutura/rubricas | FATIA DE O280 | Mesmo calculador em substituição | app/docs/BACKLOG.md:1785 |
| 1255 | Batida/cadastro | LISTA AO DP | Dado corrigido na origem | app/docs/LEIS.md:124 |
| 1255 | Furos do instrumento | FATIA DE O280 | Bateria pela regra | app/docs/LEIS.md:138 |
| 1286 | Coerência TXT | JA FAZ | Porta existente | app/folha/porta_export.py:834 |
| 1305 | Sombra e calculador | FATIA DE O280 | Substituição já contratada | app/docs/CORTES.md:4985 |
| 1305 | Troca e remoções | ESPERA ! | Troca integral depende de autorização | CLAUDE.md:193 |
| 1334 | 1. Emissor | FATIA DE PIRAMIDE-DOS-JUIZES | Pareamento sem ata | app/ponto/utils_turno_orfao.py:20 |
| 1334 | 2. Carimbo | JA FAZ | Guarda de pergunta viva | app/chamados/reconciliador.py:343 |
| 1334 | 3. Censo | FATIA DE PIRAMIDE-DOS-JUIZES | Medir a mesma causa | CLAUDE.md:258 |
| 1335 | Certificação E6 | FECHAR | Critério aposentado | app/docs/BACKLOG.md:2980 |
| 1336 | Diagnóstico existente | JA FAZ | Plano de Folgas disponível | app/escala/services/cadastro_realidade.py:867 |
| 1336 | Vigia e rota Resolver | ESPERA PALAVRA | Nova rota cadastral aguarda corte | app/docs/BACKLOG.md:1336 |
| 1338 | Etapa 1, decisão | ESPERA PALAVRA | Corte de lei pendente | app/docs/PENDENTES_RONALD.json:320 |
| 1338 | Etapa 2, histórico | ESPERA PALAVRA | Depende do ato carimbado | app/docs/BACKLOG.md:1338 |
| 1338 | Silêncio de ping | FECHAR | Retorno condicionado à medida | app/docs/BACKLOG.md:601 |
| 1339 | Volta da pausa | JA FAZ | Cura na pontualidade | app/ponto/motor_calculo_v2.py:3156 |
| 1340 | Separados | LISTA AO DP | Acerto individual | app/docs/BACKLOG.md:1340 |
| 1349 | 1–4, placar | FECHAR | Entregáveis fechados | app/docs/BACKLOG.md:1349 |
| 1351 | Caso único | ESPERA ! | Competência paga, um caso | app/docs/RELATO-ARQUIVO.md:1783 |
| 1354 | Feriado em dobra | FECHAR | Chamador produtivo encontrado | app/ponto/calculador/regras.py:445 |
| 1354 | HE100 órfã | ESPERA ! | Lápide na fatia O280 | app/ponto/motor_calculo_v2.py:367 |
| 1422 | F4 | FECHAR | Corte encerrou a construção | app/docs/CORTES.md:1522 |
| 1470 | Ocorrência e migração | ESPERA ! | Espera troca S5b | app/docs/PROMPTS.md:336 |

**Nenhuma obra independente abre.** A primeira providência é medir as causas restantes e encaminhá-las às obras donas ou às portas existentes (CLAUDE.md:263-283).

## 02/01 06:21 · sessao 63056c0bd353 · - · - · origem=Ronald (tmux)

- **1042 — FECHAR.** Ainda escapa linha de lista e `logs/`, pois selo só lê cabeçalhos do RELATO. Mãe fechada em 11/12. Três ocorrências em 01/11. Dano desde dezembro [nao verificado]. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33–85`, `app/docs/BACKLOG.md:1041–1042`.
- **1063 — JA FAZ.** Somente handback REPROVADO alimenta o contador. Um disparo registrado em 17/11. `bin/disjuntor.py:880–895,1467–1468`, `app/docs/BACKLOG.md:1063`.
- **1064 — JA FAZ.** Igualdade da frase completa, formato AST e hash. `bin/tests/test_recusa_estado.sh:137–186,75–83`.
- **1065 — FECHAR.** Saída ainda descartada e erro genérico. Impacto [nao medido]. `bin/tests/test_recusa_estado.sh:230`.
- **1066 — FECHAR.** Dois contadores de recusa compartilham dia, outros placares relêem relógio. Igualdade host/container anotada em 17/11. `bin/gerar_estado.py:80,250–256,275,280,407`.
- **1067 — JA FAZ.** Igualdade e uma atribuição comum de `_hoje_recusa` exigidas. `bin/tests/test_recusa_estado.sh:33–47`.
- **1068 — FECHAR (ambos).** Selo ainda omite reatribuição de parâmetro `hoje` e `NamedExpr`. Dois mutantes rc=0 em 17/11. `bin/tests/test_recusa_estado.sh:39–47`, `app/docs/BACKLOG.md:1068`.
- **1069 — JA FAZ para dict**, hash impede medidor alterado, apesar da AST permissiva. **FECHAR** literal duplicado, relógio duplo da CLI e mensagem genérica. `bin/tests/test_recusa_estado.sh:52–83,230`, `bin/recusa_estado.py:41,64–67,81–82`, `app/core/recusa_critica.py:138`.
- **1104/1105 — ESPERA PALAVRA.** PDC interrompida, nove voltas, nunca pousada. Corte de 31/10 explicitamente cancela próxima volta e estaciona. Pergunta: autoriza reabrir PDC com juiz único da causa da morte do mutante e novo teto? `app/docs/BACKLOG.md:988`, `app/docs/PROMPTS.md:1768`, `app/docs/RELATO-ARQUIVO.md:48136,46220`. CLI e painel atuais tratam disjuntor sem PDC. `bin/disjuntor.py:4913–4918,4829–4832`.

Todos os danos específicos desde 01/12 [nao verificado]. Sonda mínima por item remanescente seria contar ocorrências e consequência nos registros da fila e, quando pertinente, reproduzir o mutante em cópia. Nenhum cruza arquivos guardados pelo escopo descrito. Teto 0 voltas nas saídas propostas. O critério de ferramenta permanece `app/docs/PROMPTS.md:3502`. A moratória específica de 13/12 tinha condição cumprida às 14:22 do mesmo dia, `app/docs/PROMPTS.md:3870`, `app/docs/RELATO.md:11044–11045`. A pasta de logs não está disponível.

## 02/01 06:19 · sessao b7744b515ad7 · - · - · origem=Ronald (tmux)

- **1122 — JA FAZ.** ISENTO-H10 absorveu o item. A impressão inclui a isenção desde a versão 4 da regra, preservando o horizonte anterior. L-124 e corte de 02/11 revogam os avais antigos. Medida histórica conforme BACKLOG:1122. Código `app/ponto/services/cartorio.py:571-582`, `app/docs/LEIS.md:147`, `app/docs/CORTES.md:869`.
- **1146 (1) — JA FAZ.** DIFF lê HE100 feriado e partilha de folga pelo cálculo existente. `diff_calculador.py:325,339`; `fechamento.py:1241-1258`.
- **1146 (2), (3) — FATIA DE O280.** A alimentação antiga mantém régua por início da janela, enquanto o cadastro novo resolve por dia. As filhas da V3 pertencem expressamente à O280. `alimentacao.py:488,501-504,662`; `cadastro.py:27-55`; `CORTES.md:3947`.
- **1146 (4) — LISTA AO DP.** Geradora fora da vigência devolve vínculo ausente, conduzindo ao cadastro. `escala/alimentacao.py:289-306`.
- **1151 (1) — JA FAZ.** Trava global ordenada e releitura antes dos atos. `chamados/models.py:789-809,3264-3365`; `fio.py:1530-1572`.
- **1151 (2) — FECHAR.** Trecho citado substituído; ramo morto sem dano demonstrado. `ponto/portas/celula.py:640-670`.
- **1151 (3) — FATIA DE PIRAMIDE-DOS-JUIZES.** SUPERAR ainda responde na matriz, mas a etiqueta histórica tem leitor legítimo. `chamados/catalogo/motor.py:97,118`; `ponto/services/cluster_espurio.py:140`; L-111 `LEIS.md:139`.
- **1151 (4) — JA FAZ.** A recusa mantém o furo vivo e desfaz a reata; fechamento e reata são atômicos. `limbo_folgas.py:292-338`.
- **1151 (5) — FATIA DE PIRAMIDE-DOS-JUIZES.** C2 mantém veto geral sem exceção explícita do marco aceso. `reconciliador.py:1112-1116`; `ponto/marcos.py:169-210`. Dano atual [nao verificado].
- **1151 (6) — FECHAR.** Comentário sobre fechamento administrativo corresponde à guarda vigente. `chamados/models.py:1441-1455`.
- **1151 (7) — FECHAR.** Instrumento posterior prova árvore; artefato antigo [nao verificado]. `bin/selos_pouso.py:44,79,102-113`.
- **1151 (8) — FATIA DE E4C-F5-SILENCIO-ADMIN.** Corte entrega estoque pago ao DP e aberto ao admin; ficha própria exige medida prévia. `CORTES.md:955`; `BACKLOG.md:2264`; `chamados/models.py:1574-1658,4907`.
- **1183 — JA FAZ.** `analisar()` relê sob trava antes de decidir. Matriz admite análise somente a partir de aberto ou registrado. `chamados/models.py:789-809,894-903`; `chamados/catalogo/motor.py:113-118`. Ocorrência histórica exata [nao verificado].

Todas as sondas detalhadas foram comunicadas ao agente principal. Nenhum arquivo criado, alterado ou apagado, nenhum teste ou consulta de produção executado. [nao verificado]

## 02/01 06:19 · sessao 4f9596a1b508 · - · - · origem=Ronald (tmux)

**1237** — LISTA AO DP. O emissor ainda veta `feriado`, não `folga` avulsa quando a célula permite cobrança. Medida de 17/12, 05:02, 8 faltas/4 pessoas. [BACKLOG:1237] [detect_ausencias.py:618-642] [precedencia.py:254-272]. Sonda de chamados vivos `modulo_origem='batida_ausente'`, `fatos_do_dia(c,d)['faixa']=='folga'`, `fatos['folga_lancada']`, competência pelo corte empresarial. Teto zero.

**1250(3)** — FATIA PIRÂMIDE. Gate ainda retém quando premissa regularizada e `_plano_pergunta_viva('resolvido')` devolve vivas sem reata. 99 chamados em 27/11, caso col824 #36444/#39230, disputa 5271, hora [nao verificado]. [BACKLOG:1250] [chamados/models.py:427-479,1358-1410]. Sonda `ch.premissa_regularizada() and bool(v) and r is None`, com `v,r=ch._plano_pergunta_viva('resolvido')`, por pessoa/dia/competência.

**1250(5)** — FATIA PIRÂMIDE, sem vez. Lei SIM já respondida, PROMPTS.md:3165-3166, RELATO-ARQUIVO.md:56803, corte nominal [nao verificado] em CORTES. C6 mata concordante mas O168 ainda retém resposta sem veredito/materialização. Reconciliador carimba `celula_absolveu`, via nominal `confirmada pela batida` [nao verificado]. [chamados/juizes.py:1537-1599,1648-1658] [chamados/models.py:2120-2151] [chamados/reconciliador.py:753,799-857]. Sonda `DisputaSupervisao.sem_veredito_entre(PerguntaDisputa.objects.filter(conversa=False,data_evento__isnull=False),ignorar_tranca=True)` e concordância `_resposta_concorda_com_a_luz(p,DecisaoPergunta.composta(p).resposta_colab) is True`.

**1310** — ESPERA PALAVRA. 27308, 30/09, 11:20 para 01/09 col900; 17/12, 12/6234, 10 pessoas. [BACKLOG:1310]. Portas de nascimento vetam desligado e não exportada [chamados/models.py:1002-1020,1158-1195]. L-113 permite edição; L-092 protege gravado. [LEIS:127,160] [CORTES:726,1225-1234]. CORTES:3578-3589 guardava nova cobrança da virada, revogada em CORTES:3694-3704, lista DP e DIA congelada até nova palavra. Autoriza guarda só para nascimento automático em competência entregue/paga, preservando ato humano?

Sonda histórica: dia pelo `dia_do_fato(ch,estruturado=True)` [juizes.py:92-143], `(m,a)=competencia_de(d,ch.colaborador.empresa)` [passivo_s84.py:38-48]. `e=ExportacaoDominio.objects.filter(empresa_id=ch.colaborador.empresa_id,mes=m,ano=a,gerado_em__lte=ch.criado_em).order_by('-gerado_em','-pk').first()` e `e and (e.invalidada_em is None or e.invalidada_em>ch.criado_em)`. [folha/models.py:106-125,150-171] [folha/export.py:731-769]. Contar pessoas/pares distintos e módulo. Mudança histórica posterior de empresa/dia [nao verificado].

**1317** — origem JA FAZ: guarda unificada recusa sem resposta, L-130. [materializacao.py:1518-1546,1592-1594]. Rótulo de origem pousado 13/12 [BACKLOG:1894] [ponto/models.py:24]. Passivo ESPERA ! para 09 guardada ou fora do escopo autorizado, PROMPTS.md:278, fechamento.py:39-49. Em 17/12, 819 batidas vivas/191 pessoas/566 dias, 7 folga/258 sem célula [BACKLOG:1317]. `passivo_s84.classificar()` é leitura de turno, célula e batida, por competência e classe [passivo_s84.py:50-105]. Filtrar `i['competencia'] in ('12/2026','01/2027')`, contar `colaborador_id`, pares `(colaborador_id,dia)`. Sem turno à parte. `trabalha=None` cai indevidamente como FOLGA nessa função [passivo_s84.py:88, escala/models.py:1987-1990]. Comando existente escreve até em dry e não chama REGEN na execução lida [passivo_disputa_retro.py:105-114,119-175]. Marca no espelho “lançada sem resposta” [nao verificado], ESPERA PALAVRA. Cruza PIRÂMIDE `ponto/turnos.py` e AEJ `ponto/models.py`; livro aguarda autorização [BACKLOG:2940]. Teto zero.

## 02/01 06:19 · sessao b86bc70dc429 · - · - · origem=Ronald (tmux)

- **1036 — ESPERA PALAVRA.** O calendário já lê D4, mas o pendente foi preservado de propósito. `app/colaboradores/services/calendario.py:867`, `app/core/juizes.py:891-896`. L-118 exige condição literal, censo não vazio, contador, teste e reversão. Não encontrei condição específica para TT6. `[nao medido]`. Autoriza a baixa após prova pela função real e contador? `app/docs/LEIS.md:141`, `app/docs/CORTES.md:768`.
- **1058 — JA FAZ.** A execução consulta a lavra pelo juiz, embora a classificação continue recebendo `len(vivos)`. O emissor só consome `FURO_SEM_COBRANCA`, sobre o qual esse parâmetro é inerte. `app/ponto/management/commands/supra_juiz.py:193-234`, `app/ponto/management/commands/emitir_furo_retroativo.py:106-115`, `app/docs/BACKLOG.md:1061`.
- **1059 — ESPERA PALAVRA, fatia PIRAMIDE.** A6 continua julgando novamente e levantando alarme. Medida anterior 31/10, emp2 dois e emp3 um dia-pessoa, detalhes individuais `[nao verificado]`. `app/ponto/supra_juiz.py:545-552`, `app/ponto/management/commands/supra_juiz.py:243-254`, `app/config/crons.py:677-681`, `app/docs/BACKLOG.md:1059`. CORTES:4701 exige nova palavra para cada conserto.
- **1071 — FECHAR.** A corrida ainda é possível quando a requisição está em andamento. A linha oculta normalmente não recebe nova busca. Sem registro persistido da corrida, `[nao medido]`. `app/static/js/live-cell.js:29-32,45-63`, `app/templates/colaboradores/partials/painel_situacional.html:58,135`, `app/docs/BACKLOG.md:1071`. A consulta e a célula passaram a ter um montador comum em 25/12, com 551/551 linhas iguais, prova distinta da corrida. `app/docs/BACKLOG.md:2328`.
- **1072 — LISTA AO DP.** Uma recusa da porta pode refletir nova versão da pergunta enquanto a lista posterior utiliza a antiga. Universo congelado em 17/12, 103 perguntas e 44 pessoas, incidência da corrida `[nao medido]`. `app/chamados/management/commands/bug_par_103.py:54,119-124`, `app/chamados/services/validacao.py:370-378`. O corte define Pauta DP como saída impressa do comando. `app/docs/CORTES.md:942`.
- **1088 — LISTA AO DP.** Cartório migrou para o juiz, mas os quatro leitores restantes calam `None`. `app/ponto/services/cartorio.py:1492-1495,1737-1740`, `app/ponto/management/commands/processar_alertas_avancados.py:49`, `app/ponto/management/commands/emitir_furo_retroativo.py:144`, `app/ponto/services/dia_do_colab.py:136`, `app/relatorios/dia_da_frota.py:50`. Medida 20/12, 30 dias de uma pessoa nas competências 12 e 01. `app/docs/BACKLOG.md:1088`. O juiz distingue indeterminado de folga. `app/chamados/juizes.py:529-544`.
- **1096 — ESPERA PALAVRA, fatia PIRAMIDE.** Permanecem três predicados paralelos, `app/ponto/services/flip_auto.py:222`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1576`, `app/chamados/services/declaracao_texto.py:124`. O pré-requisito COBERTURA-PARCIAL-UM-JUIZ pousou, mas P4 continua fechada e cada conserto exige nova palavra. `app/docs/BACKLOG.md:936`, `app/docs/CORTES.md:4693-4701`. `[nao medido]`. Autoriza migrar esses leitores na obra dona?

Sondas exatas, campos conferidos, condicionantes e referências de competência foram transmitidos ao agente principal. Nenhuma dessas entradas justifica obra independente.

## 02/01 06:19 · sessao cff172ccb0c9 · - · - · origem=Ronald (tmux)

- **1354 — L111-ORFAOS-DO-MOTOR:** `feriado_em_dobra_do_ciclo` deixou de ser órfão. O fechamento chama `particionar_ft`, que utiliza a função para classificar a rubrica. **FECHAR** essa parte. `horas_extra_100_normal` continua sem chamador produtivo identificado. **FATIA DA O280**, com `!` para retirar a propriedade, seus testes e registrar a lápide. Censo histórico de 202 nomes em 15/10, impacto atual em produção [nao verificado]. `app/ponto/services/fechamento.py:1241`, `app/ponto/calculador/regras.py:445`, `app/ponto/motor_calculo_v2.py:367`, `app/docs/LEIS.md:139`, `CLAUDE.md:123`, `app/docs/GRADE-MESTRA.md:44`.

- **1422 — O121-GERAR-TXT-F4:** **FECHAR**. Corte de 22/12 encerrou a fatia, preservou o clique e determinou regravação das competências abertas no pouso. O TXT calcula em memória e classifica as pessoas usando os mesmos objetos da montagem. Histórico de 204 s na empresa 2 e sete bloqueios. Em 22/12 às 19:43, 12 portas prontas e uma divergente, col171 em 01/2027. Exemplo diário atual [nao verificado]. Teto zero. `app/docs/BACKLOG.md:1422`, `app/docs/CORTES.md:1522–1525`, `app/folha/views.py:267–316`.

- **1470 — HE-OCORRENCIA-COMO-LINHA:** **ESPERA !**. O desenho permanece registrado, com cinco degraus de migração. A implementação atual conserva as pontas no JSON de `MetricaSnapshot` e as decisões vigentes em `DecisaoHE`. A regra já exclui o intervalo: col369, 30/09, saída para almoço às 12:45 gerava 45 minutos indevidos, hoje a seleção da primeira entrada e última saída dá zero. Dano atual da representação em bloco [nao verificado]. Cruza Central/Resolvedor, modelos de ponto e O280. O corte literal está em `app/docs/PROMPTS.md:336`, não localizado no CORTES. `app/docs/CORTES.md:4985`, `app/docs/CORTES.md:5097`, `app/docs/RELATO-ARQUIVO.md:22783`, `app/ponto/janela_he.py:263–291`, `app/ponto/services/he_pendente_lavrado.py:238–255`, `app/ponto/models.py:1348`, `app/chamados/services/resolver_he.py:24–33`. Pergunta: Ronald autoriza a migração da ocorrência de HE depois da troca do motor?

**Sondas propostas**, sem execução, para cada `(m,a)` em `[(12,2026),(1,2027)]` e empresa ativa:

- Órfãos: universo exposto, não erro: `q=DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia',colaborador__empresa=e,horas_extras_100__gt=F('horas_extras_100_feriado')); q.values('colaborador_id').distinct().count(),q.values('colaborador_id','data').distinct().count()`. `app/ponto/models.py:341–367`.
- TXT: `r=medir(e,m,a); d={(x['colab'],x['dia']) for x in r['espelho_x_dia_pago']}; c={x['colab'] for x in r['fechamento_x_soma_dias_pagos']}|{i for i,_ in d}; len(c),len(d)`. Reportar também `r['cartao_x_txt']` e não medidos. `app/folha/porta_export.py:378`, `app/folha/porta_export.py:724–737`.
- HE: `ini,fim=janela_fechamento(m,a,e); ds=DecisaoHE.objects.vigentes().filter(colaborador__empresa=e,data__range=(ini,fim)); r=apurar(e,m,a,decisoes={(x.colaborador_id,x.data):x for x in ds}); p={(c['colab'],d['data']) for c in r['colabs'] for d in c['dias'] if d['pontas']}; len({i for i,_ in p}),len(p),r['erros']`. Para pendências, filtrar `d['estado']=='sem_decisao'`. `app/ponto/janelas.py:66`, `app/ponto/models.py:1341`, `app/ponto/models.py:1378`, `app/ponto/services/he_pendente_lavrado.py:98–184`.

## 02/01 06:18 · sessao 8b3063ef2e3e · - · - · origem=Ronald (tmux)

- **1334 BO-354, FATIA DE PIRÂMIDE DOS JUÍZES.** Emissor ainda chama pareamento sem ata (`app/ponto/utils_turno_orfao.py:20-47`), que recorre ao tipo gravado (`app/ponto/turnos.py:1191-1215`). A contradição do carimbo foi corrigida em `app/chamados/reconciliador.py:343-410`. Impacto atual [nao medido].
- **1336 Folga, ESPERA PALAVRA.** Diagnóstico e porta cadastral A2/A8 já existem (`app/escala/services/cadastro_realidade.py:867-873`), mas o predicado duplo e a nova rota pelo Resolver aguardam corte. Aguardando autorização explícita (`app/docs/BACKLOG.md:1336`, `app/docs/CORTES.md:3432`).
- **1338 Geo, ESPERA PALAVRA.** A recusa ainda retrata a marca e volta a cobrar o furo (`app/chamados/services/acoes_chamado.py:380-427`). O corte permanece pendente (`app/docs/PENDENTES_RONALD.json:320-327`), e a obra congelada (`app/docs/CORTES.md:4095`).
- **1338 Silêncio de ping, FECHAR.** Registro como requisito de release, com retorno condicionado à existência de ping e nova medição (`app/docs/BACKLOG.md:601-612`, `app/docs/PENDENTES_RONALD.json:2512-2523`).

Sondas, exemplos e referências detalhadas enviados ao agente principal. Nenhuma consulta executada nem arquivos modificados.

## 02/01 06:17 · sessao f11de92f2e07 · - · - · origem=Ronald (tmux)

- **1255 — FATIA DE O280**, BATIDA para LISTA AO DP. Em 22/10, 109 dias/26 pessoas de estrutura e 13 dias/10 pessoas de batida. O gate do atraso permanece em `app/ponto/motor_calculo_v2.py:2547-2569`; `app/ponto/calculador/pontualidade.py:144-146` declara causa e teto indisponível. Col79, 29/09, 0 contra 4,25h na leitura histórica da regra. Horário e resultado atual [nao verificado]. L-084, L-093, L-099, L-110 (`app/docs/LEIS.md:118,113,124,138`). Sem teto independente.
- **1286 — JA FAZ.** Fechado 28/09, 205 pessoas, três contadores zerados (`app/docs/BACKLOG.md:1286`). A porta confere o carimbo e recusa o TXT (`app/folha/views.py:208-223`). E6 deixou de ser critério (`app/docs/LEIS.md:159`). Resultado de dezembro/janeiro [nao medido].
- **1305 — FATIA DE O280.** A lavratura lateral `oraculo` e `motor` já existe (`app/ponto/services/fechamento.py:1516-1556`), leitores usam DiaPago (`app/ponto/services/espelho.py:477-479`). O novo motor tem porta própria, paga somente após fatia 12 e troca com `!` (`app/docs/CORTES.md:3926-3942,4985-5008`; `app/docs/BACKLOG.md:1785`). Impacto atual da construção 0, segundo corte; exemplo de teste 04–10/01, 120min HE, reflexo atual 48min, correto 20min. Três voltas por fatia 8–10, prorrogadas por cortes posteriores.
- **1335 — FECHAR critério antigo**, cadastro/batida confirmados à lista DP, casos estruturais à bateria O280. Os 14 eram 19 em 02/10 (`app/docs/BACKLOG.md:1349`); critério E6 aposentado em 11/12 (`app/docs/BACKLOG.md:2980-2981`). A remoção do instrumento espera palavra (`app/docs/CORTES.md:3750`). Hoje [nao medido].
- **1349 — FECHAR.** Entregáveis fechados em 02/10, 89,2%/87,4%, distância 695/296 dias, 242 pessoas, 8/22 contratos (`app/docs/BACKLOG.md:1349`). Placar existente (`app/core/espelho_verdade.py:169-225`), R1 somente termômetro pela L-114. Medida atual [nao medido].

**Sondas propostas, sem execução**

Para cada competência, 12/2026 e 01/2027, sem `--csv`:

- 1255/1305: `diff_calculador --mes M --ano A --contra-gravado` (`app/ponto/management/commands/diff_calculador.py:35-67,603-631`). Mede impacto por rubrica, pessoas e dias, sem certificar.
- 1335/1349: `e6_oraculo --mes M --ano A`, acrescentar `--so-txt` para 1335 (`app/ponto/management/commands/e6_oraculo.py:294-347,423-457`).
- 1286: `R=[medir(e,M,A) for e in Empresa.objects.filter(ativa=True)]; P={(x['colab'],x['dia']) for r in R for x in r['espelho_x_dia_pago']}; print(len({c for c,d in P}),len(P))`. `medir` em `app/folha/porta_export.py:378,725-789`; chaves em `:26-129`. Campos reais em `app/colaboradores/models.py:40-44`, `app/ponto/models.py:341-375,424-453`. Cartão × TXT mensal conta colabs, não dias divergentes.

Nenhuma obra independente abre neste conjunto (`CLAUDE.md:255-283`).

## 02/01 06:11 · sessao 61104b7b1f35 · ENTRADA-LOTE81-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/CORTES.md:3701

As 15 linhas foram localizadas no BACKLOG. O anexo físico e a confirmação independente do hash estão [nao verificado]. Usei o anexo textual e a cópia disponível.

**Critério comum:** nenhuma obra independente sem impacto demonstrado e teto definido. Alterações no motor, escala, vínculo e gravado exportado exigem `!`. CLAUDE.md:194,255–283.

## Leitura e sondas

Para todas as sondas abaixo, repetir em `(12,2026)` e `(1,2027)`, usando `janela_fechamento(mes,ano,colaborador.empresa)`. Contar o conjunto `S` de pares distintos `(colaborador_id,dia)` e `len({i for i,d in S})`. Separar dias ainda em curso e dias desconhecidos. Nenhuma sonda foi executada. app/ponto/janelas.py:66; CLAUDE.md:38.

**946 — SELO-FECHAR3-INSTAVEL.** Pousado 28/10, 18:1x. Antes: explicava #175 quando o teste esperava #174. Hoje C8 escolhe o mais novo por `-criado_em,-pk`; o gate preserva esse sobrevivente. O teste cobre ambas as ordens. Impacto atual [nao medido]. Cruza PIRAMIDE em `chamados/juizes.py`. Teto novo zero. app/docs/BACKLOG.md:946; app/docs/CORTES.md:848; app/chamados/juizes.py:2494; app/chamados/models.py:842; app/chamados/tests/test_fechar3_retorno_do_gate.py:85.
**Sonda 946.** `ChamadoColaborador.objects.filter(status_local__in=VIVOS,modulo_origem__in=CALADOS_POR_ISENCAO)`. Agrupar pelo `dia_do_fato(ch,fortes=True)`; nos grupos com irmãos e premissa ainda furada, testar se `cobranca_viva_do_dia(ch.colaborador,CALADOS_POR_ISENCAO,d)._gate_premissa_do_fechamento(registrar=False)` permite fechar. Esperado zero. app/chamados/models.py:53,811; app/chamados/juizes.py:92,2494.

**951 — ACERVO.** Em 24/12, 00:49, cinco grupos de cinco pessoas da competência 09 exportada, emp2. A exclusão é deliberada; o código veta o componente inteiro. Estoque atual [nao medido]. Destino REGEN com DIFF e Pauta DP, somente após `!`. Cruza identidade E1 e exportação. Teto [nao verificado]. TRES-DO-TOPO consta no BACKLOG; literal correspondente no CORTES [nao verificado]. app/docs/BACKLOG.md:951; app/chamados/management/commands/backfill_decisoes_pergunta.py:389,656; app/docs/LEIS.md:127.
**Sonda 951.** Para cada colaborador `c`, `G=[pks for _,_,pks in fio.grupos_de_colisao(colaborador_id=c.pk)]`; `fora,grupos,sem=_grupos_fora(G,lambda ds: fio.veto_de_competencia(c.empresa,ds,{}) if ds else None)`. Contar `PerguntaDisputa.objects.filter(pk__in=fora)` por `colaborador_id,data_evento`. app/chamados/services/fio.py:1995,2804; app/chamados/models.py:3051.

**954 — A2 e origem.** (A) Ainda devolve a chave quando A2 alcança zero dias. (B) A porta já distingue origem inexistente e estrangeira, porém o fecho ainda admite ambas; deveriam sair do universo como a retratada. Caso atual com data, hora e número [nao verificado]. Cruza DIA, PIRAMIDE e AEJ pela identidade da batida. Teto zero. app/chamados/services/fio.py:2360–2413,2488–2525,2695; app/docs/BACKLOG.md:954.
**Sonda 954.** `PerguntaDisputa.objects.filter(conversa=False,data_evento__isnull=False).exclude(via_resolucao__in=PerguntaDisputa.VIAS_FORA_DO_FATO)`. A: filtrar `batida_origem__isnull=True,instancia_marco=''` e contar `not fio._dias_alcancados_sem_dia([p],{},dia_da_chave=p.data_evento)`. B: filtrar origem não nula, classificar `getattr(fio._episodio_sem_dia(p,{}),'motivo',None)` nas duas causas e testar pertença a `fio.fecho_do_fato([p])`. app/chamados/models.py:3051–3076; app/chamados/services/fio.py:2562,2620. [nao medido].

**961 — CODEX-ESTADO.** Pousada 29/10, 01:1x, `0161967a`. Schema, seleção de finais, raspagem isolada, erro de leitura, histórico, atos sem prova e truncamento existem. Medida de 29/10: 23 finais, máximo 17.521 caracteres, teto 20.000. Achado: uma final com cabeçalho `NAO PUBLICAR` passa pelo filtro atual; o selo não injeta esse caso. Publicação efetiva dessa classe, URL e dano [nao verificado]. Sonda de host: contar finais com esse cabeçalho nos JSONL e conferir o arquivo publicado. Instrumento, sem ORM de pessoas/dias. Teto novo zero. app/docs/BACKLOG.md:961; bin/gerar_codex_estado.py:6–28,77–159; bin/codex_estado.sh:24–38; bin/tests/test_codex_estado.sh:30–68.

**963 — JUIZ DO PAR, grupo 1.** Pouso 1 em 29/10, 20:1x, DIFF zero. Detector ainda chama `_match_marcos(...,derivar=False)` sem turno: segunda resposta declarada. A ata, declaração e lastro já leem caminhos comuns. Restam leitores no propositor, flip, materialização, reorganização e desvio. Caso atual e frota [nao medido]. app/docs/BACKLOG.md:963; app/chamados/detector_anomalias.py:186–200; app/ponto/propositor.py:128,265,331; app/ponto/services/flip_auto.py:243; app/chamados/services/materializacao.py:435; app/ponto/management/commands/propor_reorganizacao.py:107; app/chamados/services/desvio_escala.py:80; app/ponto/services/cartorio.py:462; app/chamados/services/declaracao_texto.py:123; app/ponto/services/lastro.py:85.
**Sonda 963.** Por `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim))`, carregar `turnos_do_colab(c,d,d)` e `marcos_turno(ec.tipo_escala,d,ec=ec)`, com `ec=escala_vigente(c,d)`. No universo do detector, comparar `_match_marcos(marcos,locs,[False]*len(locs),90,derivar=False)` com a chamada incluindo `turno=t`; `locs=sorted((timezone.localtime(b.timestamp),b.tipo) for b in t.batidas)`. Contar divergência de ocupantes, para julgamento pela regra. app/escala/models.py:1978; app/escala/utils.py:608–645; app/escala/servico_jornada.py:15,69.

**964 — MOTOR PASSA TURNO.** A chamada ainda entrega somente o período. Medida de 29/10: 573/5.505 dias, com 565 na coluna do BACKLOG; diferença entre números [nao verificado]. Caso col911, 06/10, E13:44:02/S14:42:26: sem a guarda atribuiria a entrada à volta e cobraria 438 minutos antecipados. A L-084 manda Cadastro x Realidade; a guarda atual protege esse caso. Resíduo atual [nao medido]. Cruza motor, DIA e O280. O `!` antigo ficou suspenso; teto atual zero no v2. app/ponto/motor_calculo_v2.py:2542; app/escala/regua_defesa.py:457; app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:301; app/docs/CORTES.md:3753.
**Sonda 964.** Capturar em memória as chamadas `(d,m,e,s,resposta)` de `cumpriu_a_volta_do_intervalo` durante `autoridade_do_periodo(c,ini,fim,competencia=(ano,mes))`, em conexão somente leitura. Localizar `e` na volta reconhecida por `intervalos_do_turno(t)+pausas_abaixo_do_piso(t)`; comparar a resposta com o ocupante de `hfi` do `_match_marcos(...,turno=t)` e tolerância de 10 minutos. Contar divergências por dia do turno; dinheiro e correção pela lei exigem julgamento separado. app/ponto/services/espelho.py:1057; app/ponto/turnos.py:499,546,1993; app/ponto/models.py:12; app/ponto/motor_calculo_v2.py:60.

**Corte comum 954, 963 e 964:** DIA-FECHA-PELO-CADASTRO, 29/12, 01:45, itens (1) e (7), congela os lugares restantes até corte próprio. O280 recebe os lugares do motor e fechamento na troca. **Ronald, autoriza retomar A2, fecho e leitores restantes do par na DIA?** app/docs/CORTES.md:3695,3701,3750–3753.

**967 — O261 complemento.** Obra independente fechada em 24/12, absorvida pela O261-E-CELULA-20-UM-DONO. Origem: col292, 21/09, #4376, p#34412/p#51322, 4h14; hora [nao verificado]. (A) 453 dias históricos, alcance pelo juiz da porta. (B) 2.970 carimbos históricos, guarda C6 instalada. (C) 807 casos históricos, emissão busca chamado vivo; exportada tem tratamento próprio pelo DP. (D) vigia mede alcance e carimbos. Estoque atual [nao medido]. Cruza PIRAMIDE, CENTRAL e Resolver do supervisor. Teto independente zero. app/docs/BACKLOG.md:967,1045; app/docs/CORTES.md:865; app/chamados/juizes.py:1940; app/chamados/models.py:3930; app/chamados/services/disputa_emissao.py:491; app/chamados/reconciliador.py:2051.
**Sonda 967.** A/D: `vigia_fio.censo_alcance(agora=agora,competencia=(mes,ano),limite=10**9)['alcance_dias']`, pares `(r[1],r[2])` por rota `r[4]`, causa `r[5]` e detalhe `r[6]`. B: `carimbos_sem_lastro_por_dono()` e `PerguntaDisputa.objects.filter(pk__in=ids,respondida_em__isnull=True,resposta_colab='')`. C: `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas())`, aplicar `pergunta_viva(p)` e verificar `ChamadoColaborador.objects.filter(pk=chamado_que_lista(p),status_local__in=TERMINAIS).exists()`. app/chamados/services/vigia_fio.py:526,631,807; app/chamados/services/fio.py:100; app/chamados/models.py:3075,4266.

**969 — C6 TETO.** Já fechado. Em 14/12, 00:02, 30 perguntas de 27 pessoas, nenhuma do próprio marco pendente. Caso histórico #46480, 21/10, 14:45:08: carimbo antes das 14:50. Hoje emissão espera vencimento e C6 preserva a pergunta até o teto. Teto zero; cruza PIRAMIDE. app/docs/BACKLOG.md:969; app/ponto/services/cartorio.py:934; app/chamados/services/fabrica_da_celula.py:35; app/chamados/juizes.py:1681; app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:1–16.
**Sonda 969.** `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),celula__isnull=False,motivo__in=MARCO_DA_PERGUNTA)`. Aplicar `pergunta_viva(p,agora=agora)` e testar todos os instantes de `instantes_dos_marcos_para_texto(p)` ainda anteriores ao vencimento (`agora < t+timedelta(minutes=TETO_MARCO_MIN)`). Para carimbos, consultar `materializada_em__isnull=False,via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU`; comparar com o teto. Reconstrução de cadastro histórico [nao verificado]. app/chamados/juizes.py:963,1023,1102; app/chamados/models.py:4266.

**973 — DUAS PISTAS.** STATUS pousada, programa base 7da04cc63, baixa 11/12. E2 no caminho O261, E3 lavra status e rótulo, E4 catraca 7→0. V3 segue O280, casos L-110 e DIFF de impacto por rubrica; fatias 8–10 autorizadas, 11 em diante espera palavra. Impacto pago dessas fatias zero pelo contrato, caso real atual [nao verificado]. Tetos da dona, nenhuma volta independente. app/docs/BACKLOG.md:972,973; app/escala/models.py:2115; app/core/medida_leitor_do_dia.py:302–339; app/docs/CORTES.md:4985–5008.
**Sonda 973.** Status: `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim),status_dia__isnull=True)` e separar pelas fontes de `status_dos_dias_lavrados`. V3: `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao__in=['motor','oraculo'])`; comparar por pessoa/dia as rubricas comuns, contando ausentes separadamente. Isso mede diferença lavrada; a certificação é pela bateria. app/ponto/status_dia.py:224–302; app/ponto/models.py:338–362; app/docs/LEIS.md:138.

**977 — E4 CONTRATO 20.** Os sete leitores chegaram a zero; os três crons viraram vigias em 04, 05 e 06/11; disparar perguntas também em 09/11. O corte E4-1 de 31/10, 14:5x, manda feriado perguntar A2: ler a coluna diretamente fecharia indevidamente 11 chamados. Sistema já segue a decisão. Cruza PIRAMIDE e O261; resíduo atual [nao medido], teto zero. app/core/medida_leitor_do_dia.py:339; app/config/crons.py:2196–2257; app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1–18.
**Sonda 977.** Feriado: pares retornados por `feriado_reavaliar.espurios(feriado_reavaliar.universo())`. Lastro: pares de `com_lastro_sem_evento(julgar())`. Reconciliação: `ChamadoColaborador.objects.filter(status_local__in=VIVOS)`, excluir colaboradores de `eventos_pendentes()`, selecionar `_veredito_premissa(ch)` existente e morto, aplicar guarda CSF, `retencao_da_retratacao(...) is None` e `ch.reconciliaria(agora=agora)`; datar por `dia_do_fato(ch)`. app/chamados/services/feriado_reavaliar.py:15–41; app/ponto/services/lastro.py:238,512; app/chamados/management/commands/reconciliar_chamados.py:65–104.

**979 — GRADE EXPORTADA.** Substituída pela GRADE-v5 em 31/10, 16:2x. Dezesseis dias de célula, oito de tipo de dia, na medida histórica. Grade viva usa juiz da folga; PDF lê espelho, simulação e mapa usam grade comum. A 09 permanece guardada; diferença vai ao DP. Cruza PIRAMIDE e PILULA/calendário. Novo caso [nao medido], teto zero. app/docs/BACKLOG.md:979,995–996; app/docs/CORTES.md:868; app/escala/utils.py:1229; app/relatorios/pdf_espelho.py:240; app/ponto/services/simular_dia.py:5; app/ponto/management/commands/mapa_divergencia.py:104; app/ponto/services/espelho.py:523.

**981/982 — B3.** Ambos implementados: primeira reprovação do opus e terceira volta procedente do Codex. Liberação atual exige palavra do Ronald para desenho, ou aprovação independente para erro bobo. Corte posterior restringe o bloqueio ao merge. Sonda de host: contar reprovações e triagens procedentes por obra e conferir o estado B3. Datas e impacto atual [nao medido]. Instrumento, sem ORM aplicável e teto novo zero. bin/disjuntor.py:11–28,151–152,1678–1706,1953–1985,4363–4383; app/docs/CORTES.md:993,995.

**983 — TRAVA.** (1) Inteira com motivo pre-opus/pouso e volta intermediária já existem. (2)(3) Histórico e aviso ficaram registrados no runner ESMERIL. Em 20/12, 18:18, dois jobs aguardavam 2h35 e 2h29; reincidência em dois dias [nao verificado]. Sonda de host: observar entrada e aquisição da vez por obra, total em 24h e dias acima de 30 minutos. Histórico necessário ainda sem escritor localizado. Teto novo [nao verificado]. ESMERIL reaberta 01/01, 09:52, exclusivamente para receita da prova, uma volta. **Ronald, autoriza reabrir histórico da fila e aviso de espera acima de 30 minutos em dois dias?** CLAUDE.md:150; bin/suite.sh:290–347; bin/trava_teste.sh:231–250; app/docs/BACKLOG.md:3525; app/docs/CORTES.md:1207,5147–5161.

**987 — ADR.** Correção incorporada. Célula contém fato e referência viva; fotografia no gravado e versões do TXT. L-113 posterior limita guarda à 09; alteração de exportada gera aviso DP. Selo de natureza consta como futuro. Caso atual [nao verificado], teto zero. app/docs/ADR/0003-celula-tres-naturezas.md:18–35,128; app/docs/LEIS.md:161; app/ponto/services/fechamento.py:619–630.
**Sonda 979/987.** Para cada `ExportacaoDominioParticipante` com `arquivo__mes=mes,arquivo__ano=ano,arquivo__invalidada_em__isnull=True`, obter `por_dia_da_grade(grade_da_celula(c,ini,fim))`; comparar seus mapas de abono, previsto e realizado com `DiaPago.objects.filter(colaborador=c,mes=mes,ano=ano,versao='motor',tipo='dia')` nos três campos `minutos_abonados,minutos_previstos,minutos_realizados`. Contar dias divergentes e ausentes separadamente. O TXT dá fotografia mensal; diferença financeira diária histórica [nao verificado]. app/folha/models.py:106,248; app/ponto/models.py:375–377; app/ponto/services/dia_pago.py:386; app/escala/services/leitor_celula.py:494.

## Fecho

| BACKLOG | Item | Saída | Motivo | Fonte |
|---|---|---|---|---|
| 946 | Gate | JA FAZ | Sobrevivente determinístico | app/chamados/juizes.py:2494 |
| 951 | Cinco grupos | ESPERA ! | Competência 09 protegida | app/docs/BACKLOG.md:951 |
| 954 | A2 vazio | ESPERA PALAVRA | DIA congelada | app/docs/CORTES.md:3701 |
| 954 | Origem inválida | ESPERA PALAVRA | Fecho permanece incompleto | app/chamados/services/fio.py:2406 |
| 961 | 1 Schema | JA FAZ | Schema medido | bin/gerar_codex_estado.py:6 |
| 961 | 2 Final | JA FAZ | Seleção explícita da fase | bin/gerar_codex_estado.py:96 |
| 961 | 3 Raspagem | JA FAZ | Raspador instalado | bin/codex_estado.sh:30 |
| 961 | 4 Falha | JA FAZ | Publicação isolada | bin/codex_estado.sh:24 |
| 961 | 5 Data | JA FAZ | Histórico e carimbo | bin/gerar_codex_estado.py:132 |
| 961 | 6 Prova | JA FAZ | Rotula ato sem evidência | bin/gerar_codex_estado.py:117 |
| 961 | Cabeçalho | FECHAR | Lacuna sem publicação indevida demonstrada | bin/gerar_codex_estado.py:107 |
| 963 | Grupo 1 | ESPERA PALAVRA | Detector mantém segunda resposta | app/chamados/detector_anomalias.py:196 |
| 964 | Turno | ESPERA PALAVRA | Motor de hoje congelado | app/docs/CORTES.md:3753 |
| 967 | A Alcance | FATIA DE O261 | Estoque pertence à dona | app/docs/BACKLOG.md:967 |
| 967 | B Carimbo | FATIA DE O261 | Porta instalada, medir passivo | app/chamados/models.py:3930 |
| 967 | C Pai terminal | FATIA DE O261 | Emissão e reate na origem | app/chamados/services/disputa_emissao.py:491 |
| 967 | D Vigia | FATIA DE O261 | Censo instalado | app/chamados/services/vigia_fio.py:526 |
| 969 | Teto C6 | JA FAZ | Emissão respeita vencimento | app/chamados/services/fabrica_da_celula.py:35 |
| 973 | E2/E3/E4 | JA FAZ | Status lavrado e catraca zero | app/core/medida_leitor_do_dia.py:339 |
| 973 | V3 | FATIA DE O280 | Motor novo tem contrato próprio | app/docs/CORTES.md:4985 |
| 977 | Feriado | JA FAZ | Vigia lê A2 | app/config/crons.py:2227 |
| 977 | Lastro | JA FAZ | Evento substituiu varredura | app/config/crons.py:2216 |
| 977 | Reconciliação | JA FAZ | Vigia sem escrita | app/config/crons.py:2230 |
| 977 | Disparar | JA FAZ | Exceção encerrada em novembro | app/config/crons.py:2207 |
| 977 | Telas | JA FAZ | Catraca zerada | app/core/medida_leitor_do_dia.py:339 |
| 979 | Grade exportada | FECHAR | Aval substituído por GRADE-v5 | app/docs/BACKLOG.md:995 |
| 981 | B3 Opus | JA FAZ | Limiar um instalado | bin/disjuntor.py:151 |
| 982 | B3 Codex | JA FAZ | Limiar três instalado | bin/disjuntor.py:152 |
| 983 | 1 Suite | JA FAZ | Porta de motivo instalada | bin/suite.sh:290 |
| 983 | 2 Histórico | ESPERA PALAVRA | Saldo do runner guardado | app/docs/CORTES.md:5157 |
| 983 | 3 Aviso | ESPERA PALAVRA | Reincidência ainda sem medida | app/docs/BACKLOG.md:3525 |
| 987 | ADR | FECHAR | Correção já incorporada | app/docs/ADR/0003-celula-tres-naturezas.md:18 |

**Nenhuma obra independente abre.** Os resíduos comprovados do produto pertencem à DIA congelada ou a donas existentes; os demais carecem de caso atual medido e teto. Não cabe pedido de construtor neste lote. CLAUDE.md:255–283; app/docs/CORTES.md:3701,5157.

## 02/01 06:11 · sessao 0a731656631a · ENTRADA-LOTE82-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: app/docs/BACKLOG.md:1009,1012,1014; CLAUDE.md:265-283

**Critério aplicado.** Os números de outubro e novembro são históricos. Impacto em 12/2026 e 01/2027 [nao medido]. As sondas abaixo ficam propostas, sem execução. Exemplos sintéticos identificam o comportamento deduzido do código, pela L-110. A entrada exige medida, saída existente, dependência e teto. (CLAUDE.md:255-283; app/docs/LEIS.md:138)

### Base comum das sondas

Para cada `(m,a)` em `[(12,2026),(1,2027)]`, percorra `Colaborador.objects.select_related('empresa').all()`. Para `co`, use `I,F=janela_fechamento(m,a,co.empresa)`, `D` como todas as datas de I a F inclusive e `C=CelulaDia.objects.filter(colaborador=co,data__range=(I,F)).select_related('colaborador','ausencia')`. Fixe `agora` uma vez. Cada sonda acumula pares distintos `R={(colaborador_id,data)}`. Pessoas = `len({p for p,d in R})`; dias = `len(R)`. (app/colaboradores/models.py:323-327; app/escala/models.py:1978-1989,2090; app/ponto/janelas.py:22-35,66-69)

As sondas de estoque precisam de confirmação da causa e dos falsos positivos e negativos antes de constituírem medida de abertura. (app/docs/CORTES.md:1045)

### As 15 linhas

**988 — PADRAO-DE-CIMA.** Interrompida em 31/10, 22:01, após nove voltas. O B3 continua contando por obra. Exemplo sintético, 01/01 às 12h, dois DESENHOS de obras distintas sobre a mesma entidade: falta comprovação do bloqueio conjunto pedido. Instrumento, sem consulta ORM de pessoas/dias aplicável. Sonda mínima: contar DESENHOS por entidade em 24h. Teto consumido; sem mudança de produto. (app/docs/BACKLOG.md:988; bin/disjuntor.py:1952-1966)
PDC-DESENHO, registrado em 31/10, exige novo desenho do harness. Prazo e literal em CORTES [nao verificado]. **ESPERA PALAVRA:** autoriza uma volta para redesenhar o harness? (app/docs/PROMPTS.md:1768; app/docs/RELATO-ARQUIVO.md:48136)

**999 — E4-7-D4-ABERTO-SEM-TURNO.** Já faz. Teste de 17/09, entrada 07h e saída 11h, às 12h, previsto até 19h: 240 minutos, status aberto e rótulo de andamento, corretamente. Medida histórica: 171 em 31/10. Cruza PILULA-UMA-MEDIDA e PIRAMIDE pelo calendário e juiz do turno. Teto zero. (app/ponto/tests/test_e4cal_l1_d4_natureza.py:140-172; app/ponto/status_dia.py:286-296; app/docs/BACKLOG.md:999; app/colaboradores/services/calendario.py:862-867)
Sonda: `L=CargaDaJanela([co],I,F); S=status_dos_dias_lavrados([(co,d) for d in D],agora=agora,carga=L); M=L.dias_encerrados(co,agora,motivos=True)`. Conte os pares em que `S[co.pk,d]['status']=='aberto' and M.get(d) not in ('turno_aberto','turno_aberto_relogio') and S[co.pk,d]['rotulo']!=ROTULO_EM_ANDAMENTO`. (app/ponto/status_dia.py:197-224,286-296; app/ponto/turnos.py:3529-3533)

**1006 — CODEX-CUSTO-POR-OBRA.** Dossiê pronto, esperando ordem. Agregação ainda por papel. Exemplo sintético, 01/01 às 12h, duas chamadas de obras diferentes no mesmo papel: agregado de duas chamadas, pedido exige uma linha por obra. Em 31/10, 0 disparos ANEXO-ENXUTO para 35 verificadores. Sonda: chamadas finalizadas por obra/papel, tokens das sessões e triagem. Consulta de pessoas/dias inaplicável. Cruza instrumento pétreo. Teto proposto de uma volta. (app/docs/BACKLOG.md:1006; bin/disjuntor.py:4526-4599,4805-4818; bin/codex_limite_estado.py:49-82)
Corte SOLTA-O-QUE-SO-A-ORDEM-SEGURA, 26/12 19:05, devolve a ordem ao Ronald, permitindo construção em cópia. **ESPERA PALAVRA:** autoriza liberar esta obra para o próximo pouso de instrumentos? (app/docs/CORTES.md:2517-2529; app/docs/RELATO.md:652)

**1009 — PARCIAL-NA-PORTA.** Guarda nos emissores existe; falta na porta de nascimento. AST exclui justamente `ChamadoColaborador.abrir`. Caso de teste 28/10, 480 minutos previstos, declaração de 300 sem período, batidas 08:00 e 11:01: emissão normal zero; nascimento direto potencialmente um, quando os demais vetos permitem. Regra exige zero. Cruza PIRAMIDE e Central (`chamados/views.py:1172`). (app/ponto/services/cartorio.py:428-460; app/chamados/models.py:1061-1071,3501-3550; app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:10-23,299-346)
Sonda: para cada `c` de C com `parcial_so_lista(co.pk,c.data,c.ata,c.julgada_em,agora)`, conte se `c.chamados.filter(status_local__in=VIVOS,modulo_origem__in=modulos_do_veto()).exists()` ou `any(p.viva for p in c.perguntas.filter(conversa=False,motivo__in=motivos_da_familia(FAMILIA_MARCO)))`. Estratifique sem período/com período; estoque atual, não emissão indevida histórica. (app/chamados/models.py:51-67,3038-3062,4317; app/ponto/services/cartorio.py:428-460)
Corte de 01/11: sem construir até E4-L1, já pousada. Literal específico em CORTES [nao verificado]. A cura dos lugares da Pirâmide exige outra palavra desde 31/12. **ESPERA PALAVRA:** autoriza medir a porta e incluir sua cura na dona, com uma volta? (app/docs/BACKLOG.md:1007,1009; app/docs/CORTES.md:4703-4708)

**1012 — PORTAO-PARCIAL-JUIZ-UNICO.** Restam cinco portões. Sintético 22/12, folga, declaração 10–11h (60 minutos): expressão admite passagem, juiz diz sem trabalho; dano efetivo [nao verificado]. (app/relatorios/furos.py:224; app/inteligencia/calculadores.py:52,149; app/escala/services/furos_diarios.py:45; app/chamados/services/declaracao_texto.py:124; app/chamados/juizes.py:516-543)
Sonda: `g=grade_da_celula(co,c.data,c.data)['dias'][0]`; conte quando `g['tipo_dia'] not in ('fora_vinculo','sem_celula') and (g['tipo_dia']!='trabalho' and not ausencia_parcial_cobra_o_resto(g)) != dia_sem_trabalho(c)`. Fatia PIRAMIDE, juiz C18 registrado em app/core/juizes.py:314. Teto proposto uma volta.
Corte PIRAMIDE-VOLTA, 31/12, mantém paradas as fatias de 23/12. Em 01/01 soltou somente a guarda. **ESPERA PALAVRA:** autoriza consolidar os cinco portões após a medida? (app/docs/CORTES.md:4693-4716,5092)

**1014 — MATERIALIZACAO.** Ainda deriva a cobertura do cadastro. Sintético 22/12: ata parcial 14–17h, 180 minutos; cadastro vencedor agora integral, 480 minutos. Materializador cala a cobrança, ata ainda indica resto. Divergência persistente [nao verificado]. K1 já pousou. Cruza Central pela materialização e PIRAMIDE pelo juiz da cobertura. (app/chamados/services/materializacao.py:60-87; app/chamados/reconciliador.py:1069-1094; app/chamados/services/resolver_caso.py:27; app/docs/BACKLOG.md:1014,2243)
Sonda: `t=c.ata or {}; bool(t) and _coberto_por_ausencia(co,c.data)!=(t.get('tipo_dia')=='ausencia' and (not t.get('cobertura_parcial') or t.get('periodo_parcial')=='sem_periodo'))`. Separar pelo status de `ausencia_cobre(co,c.data,para='cobranca')`, pois pendência pode calar legitimamente. FATIA DE PARCIAL-NA-PORTA, dentro do teto dela. (app/ponto/turnos.py:2733-2743)

**1016 — PARCIAL-DEMISSAO.** Já faz com dispensa. Teste 21/10, 08–12/13–17, quatro dispensas, ausência de 480 minutos. Borda sintética 22/12, parcial 10–11h, zero batidas e zero dispensas: fora_vinculo, zero minutos. Regra que obrigue 480 nessa borda [nao verificado]. Cruza motor novo/O280 pelo vínculo e AEJ pelo cadastro. (app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:80-97; app/escala/services/leitor_celula.py:49-71,524-528; app/ponto/calculador/cadastro.py:40-59; app/colaboradores/models.py:327)
Sonda: `t=c.ata or {}`; conte `c.data==co.data_demissao and t.get('cobertura_parcial') and t.get('periodo_parcial') not in (None,'sem_periodo') and not(t.get('minutos_realizados') or t.get('n_orfas') or any(l.get('luz') for l in t.get('lampadas',[]))) and grade_da_celula(co,c.data,c.data)['dias'][0]['tipo_dia']=='fora_vinculo'`. Teto zero agora; eventual mudança de motor, exportada ou dado de vínculo exige !. (app/ponto/services/cartorio.py:770-815; CLAUDE.md:193-196)

**1017 — VOCABULARIO.** Colisão possível. Sintético 22/12, jornada 08–17h, pausa 12–13h, quatro lâmpadas dispensadas pelo tipo denominado `justificativa`: leitor devolve justificado=True sem justificativa aprovada; correto False. Zero tipos em 01/11. Cruza AEJ em `ponto/models.py`. Cabe na validação de cadastro; o código reservado ainda não é validado. (app/ponto/models.py:603; app/ponto/services/ausencia.py:2051-2082; app/escala/services/leitor_celula.py:134-145; app/docs/BACKLOG.md:1017)
Sonda: `TipoAusencia.objects.filter(codigo='justificativa').count()`; pares de C em que `_justificado_lavrado(c.ata or {}) and c.ausencia_id and c.ausencia.tipo=='justificativa' and not Justificativa.objects.filter(colaborador=co,data_turno=c.data,status='aprovada').exists()`. Teto zero sem caso; validação simples se necessária. (app/ponto/models.py:162-186; app/escala/models.py:2090)

**1018 — PARCIAL-JUSTIF.** Mecanismo permanece. Sintético 15/12, previsto 480 minutos, parcial 08–13h, zero batidas, esqueci_saida aprovada sem marco casado: pode resultar FURO_SEM_COBRANCA, quando a classe deve ir ao cadastro. A dona encerrou como lista DP e bateria V3 em 23/12. Cruza O280/motor novo. (app/escala/utils.py:1335-1392; app/ponto/supra_juiz.py:394-454; app/docs/CORTES.md:843,860,922; app/docs/BACKLOG.md:2585)
Sonda: `J=set(Justificativa.objects.filter(colaborador=co,status='aprovada',data_turno__range=(I,F)).values_list('data_turno',flat=True)); A=cobertura_ausencia_periodo(co,I,F,para='folha')`. Conte C filtrada por `veredito_via='cartorio',protestos__contains=['FURO_SEM_COBRANCA']`, com `c.data in J and c.data in A and cobre_parte_do_dia(A[c.data])`. Teto zero para obra independente; motor v2 somente com novo ! e DIFF. (app/ponto/models.py:162-186; app/escala/models.py:2043-2077; CLAUDE.md:193-196)

**1019 — H10-PARCIAIS-09.** Absorvida por BACKFILL-UNICO. Medida 02/11, dump 01:34: 38 parciais; rejulgar 09 acrescentava 15 batida_ausente, 56 perguntas e 12 disputas. Pela L-124, correto preservar a foto até fato novo. Horários individuais [nao verificado]. Cruza PIRAMIDE/fechamento e O280. (app/docs/BACKLOG.md:1019,1115; app/docs/LEIS.md:147; app/ponto/services/fechamento.py:39-54)
Sonda: `A=cobertura_ausencia_periodo(co,I,F,para='folha')`; conte `d,a` com `cobre_parte_do_dia(a) and versao_para(d,co.empresa)==1`. A versão aplicável nas duas competências já é posterior à 1. Corte HORIZONTE-PARA-FRENTE de 02/11 13:38, registrado até o último horizonte; solta o backfill único no fim. Teto próprio [nao verificado]; gravado exportado exige !. (app/ponto/services/cartorio.py:162-165,288-307; app/docs/CORTES.md:869)

**1020 — H10-COL926.** Lista DP, 1 pessoa e 1 dia, 03/09, dono BATIDA. Horário, valores comparados e pauta efetivamente gravada [nao verificado]. L-099 determina destino administrativo. Cruza BACKFILL-UNICO/fechamento somente para eventual ato posterior. Teto zero. (app/docs/BACKLOG.md:1020,1115; app/docs/LEIS.md:124)
Sonda: `P=Pauta.objects.vivas().filter(ancora_tipo='dia',destinatario_departamento='dp').values_list('ancora_id',flat=True)`; conte `d in D` com `f'{co.pk}:{d.isoformat()}' in P`, parcial vigente e `InsumosDoDono(co,I,F,timezone.localdate(agora),agora=agora,sem_motor=True).dono(d)=='BATIDA'`. (app/pautas/models.py:45-83; app/ponto/management/commands/e6_oraculo.py:118-151,195-213)

**1024 — PAREI-FM-CORRENTE.** Instrumento antigo; arquivo citado ausente na cópia. Em 02/11, empresa 2, 22:00–22:04, disparo falso por alteração legítima da competência 11. Hoje, repetição [nao verificado]. E4 pousada em 03/11. Fechar, teto zero. (app/docs/BACKLOG.md:1024; app/docs/RELATO-ARQUIVO.md:48021)
Sonda: comparar duas fotos ordenadas de `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa_id=e).order_by('pk').values()` nas triplas onde `competencia_entregue(e,m,a)` responde verdadeiro. Pessoas pelas linhas modificadas; dias não identificáveis pelo FM mensal. (app/ponto/models.py:424-435; app/folha/export.py:731-768)

**1025 — SELO-CAMPOS-ACORDAM.** Teste ainda incompleto. Código correto: em 22/09 às 13h, D5 altera status, deve gerar zero EventoCelula e uma auditoria da mudança; mutante poderia gerar evento adicional sem ser visto pela foto do teste. O121 absorveu a contagem e encerrou em 24/12. Cruza o juiz de competência da PIRAMIDE. Teto zero. (app/ponto/tests/test_e3_status_lavrado.py:287-331; app/ponto/portas/celula.py:1726,1788-1793,1940-1953; app/docs/CORTES.md:1239; app/docs/BACKLOG.md:1419-1422)
Sonda: nas competências entregues, C filtrada por `data__lt=hoje,julgada_em__isnull=False,status_dia__isnull=True`. Conte pessoas/dias elegíveis e consulte `EventoCelula.objects.filter(celula_id__in=C.values('pk'))` e `LogAuditoria.objects.filter(modelo='CelulaDia',objeto_id__in=C.values('pk'),acao='veredito_celula')`. Estoque atual não prova emissão histórica. (app/escala/models.py:2115,2160-2164; app/core/models.py:360-371)

**1031 — DOCS-VELHAS.** Já corrigido no código: comentário atualizado, calendário lê D4, TELA-66 atualizada. Mensagem original de 95aa4fe1 [nao verificado]. Nenhum erro numérico atual demonstrado; consulta ORM inaplicável. Sonda mínima: referências AST a `eh_trabalho`. Cruza PIRAMIDE e calendário PILULA-UMA-MEDIDA; teto zero. (app/core/juizes.py:952-954; app/colaboradores/services/calendario.py:93-108; app/docs/BACKLOG.md:3229)

**1032 — PAREADOR-JANELA-ORFA.** Já faz: histórico carregado antes de recortar a janela. Teste com saída órfã 09/09 às 07h e par 13/09 19h–14/09 07h, 720 minutos. Sonda: reutilize S da linha 999 e conte `S[co.pk,d]!=status_do_dia_lavrado(co,d,agora=agora)`. Cruza PIRAMIDE, O280 e calendário PILULA. Teto zero. (app/ponto/turnos.py:3283-3390; app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:151-161,202-218)

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 988 | Desenho | ESPERA PALAVRA | Nove voltas consumidas, desenho interrompido. | app/docs/BACKLOG.md:988 |
| 999 | Aberto sem turno | JA FAZ | Rótulo diferencia andamento de saída faltante. | app/ponto/status_dia.py:286 |
| 1006 | Custo por obra | ESPERA PALAVRA | Dossiê pronto, liberação de ordem pendente. | app/docs/RELATO.md:652 |
| 1009 | Porta parcial | ESPERA PALAVRA | Guarda ausente na porta; cura cruza juízes. | app/chamados/models.py:1061 |
| 1012 | Portão parcial | ESPERA PALAVRA | Cinco repetições; fatias permanecem paradas. | app/docs/CORTES.md:4708 |
| 1014 | Materialização | FATIA DE PARCIAL-NA-PORTA | Mesma dependência entre cadastro, ata e cobrança. | app/docs/BACKLOG.md:1014 |
| 1016 | Demissão | JA FAZ | Dispensa reconhecida; borda restante sem dano provado. | app/escala/services/leitor_celula.py:68 |
| 1017 | Vocabulário | FECHAR | Zero tipos medidos; cabe validação de cadastro. | app/docs/BACKLOG.md:1017 |
| 1018 | Parcial e justificativa | LISTA AO DP | Dona encerrada; casos destinados ao DP e V3. | app/docs/BACKLOG.md:2585 |
| 1019 | Horizonte 09 | FATIA DE BACKFILL-UNICO | Foto protegida até fato novo ou backfill. | app/docs/CORTES.md:869 |
| 1020 | Col926 | LISTA AO DP | Um dia de dono BATIDA. | app/docs/BACKLOG.md:1020 |
| 1024 | Hash FM | FECHAR | Episódio antigo, dano atual sem prova. | app/docs/BACKLOG.md:1024 |
| 1025 | Selo D5 | FECHAR | Absorvido pela O121 encerrada. | app/docs/CORTES.md:1239 |
| 1031 | Documentos velhos | JA FAZ | Referência obsoleta retirada do código. | app/core/juizes.py:952 |
| 1032 | Janela órfã | JA FAZ | Pareamento anterior ao recorte da janela. | app/ponto/turnos.py:3283 |

**Nenhum pedido de construtor abre nesta entrada**, pelas perguntas (2), (3), (4) e pelos cortes de espera. (CLAUDE.md:265-283; app/docs/CORTES.md:4693-4716)

## 02/01 06:10 · sessao a55ad846bee7 · IMPORT-TARDIO-PREMISSA-DO-TOPO · construtor · origem=Code

RESUMO: achado | proximo: Opus integrar o bloco do selo e Code certificar | onde: bin/tests/test_import_tardio_contra_o_ar.sh:14

**Cura construída.** O modo `--lidos-tarde` calcula o fecho pelo commit no ar e confere os imports de topo dos módulos lidos tarde. `bin/import_tardio_contra_o_ar.py:197-214`

### Medições locais

- Sem argumento, BASE e cópia produziram saída idêntica, com 6.944 imports e rc 0. `bin/import_tardio_contra_o_ar.py:283`
- Modo novo: 313 módulos ao subir, 194 lidos tarde, zero nomes acusados, em **26,34 segundos**. `bin/import_tardio_contra_o_ar.py:282`
- Commit ilegível e boot vazio retornaram rc 2. `bin/import_tardio_contra_o_ar.py:208,230-232`

### Selo e RED

O selo está reservado ao Opus pela JUIZ-FECHADA, pois na BASE nomeia exclusivamente `deploy.sh` da lista fechada. `bin/tests/test_import_tardio_contra_o_ar.sh:14,28`; `bin/codex_pergunta.sh:351-356`

Preparei o [bloco temporário de 40 linhas](/tmp/tmp.WB7GmcBxbt/import_tardio_lidos_tarde.bloco.sh:1). Na BASE, o caso (a) falhou pelo motivo esperado. Na cópia, os quatro casos retornaram respectivamente 1, 0, 0 e 0. Certificação pendente pelo Code.

**Três mutantes experimentados**

| Trecho literal a substituir | Substituição | Caso que cai |
|---|---|---|
| `if m in tarde and a[1] in boot and a[2]` | `if m in tarde and a[1] not in boot and a[2]` | (a) |
| Mesmo trecho | `if m in novo and a[1] in boot and a[2]` | (c) |
| `tarde = _fecho(novo, sementes, boot \| (comandos - sementes))` | `tarde = (set(novo) & sementes) - boot` | (d) |

`bin/import_tardio_contra_o_ar.py:212-213`

**Limites do fecho:** chamada com argumento novo, método novo em objeto velho e import montado por texto. `bin/import_tardio_contra_o_ar.py:17`

**Teto:** instrumento 90/90 linhas acrescentadas. Selo 0/45 na cópia, com bloco proposto de 40/45. O diff permanece sem commit. [nao verificado]

## 02/01 06:10 · sessao 91b4db5dd902 · - · - · origem=Ronald (tmux)

- **963 — ESPERA PALAVRA.** O detector segue deliberadamente usando `derivar=False`, com selo que declara a dívida. Os leitores posicionais restantes precisam da DIA congelada. A retomada exige novo corte. [detector_anomalias.py:196](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/chamados/detector_anomalias.py:196), [CORTES.md:3701](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/docs/CORTES.md:3701).
- **964 — ESPERA PALAVRA.** O v2 ainda passa somente o período à régua. O caso col911, 06/10, 13:44–14:42, já tem guarda para impedir 438 minutos indevidos. Resíduo de dezembro/janeiro [nao medido]. [motor_calculo_v2.py:2542](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/ponto/motor_calculo_v2.py:2542), [test_juiz_do_par_ata_casa_pelo_turno.py:301](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:301).
- **973 — JA FAZ (STATUS), FATIA DE O280 (V3).** A catraca caiu de sete para zero. A construção do motor novo permanece subordinada aos cortes próprios. [medida_leitor_do_dia.py:302](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/core/medida_leitor_do_dia.py:302), [CORTES.md:5094](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/docs/CORTES.md:5094).
- **977 — JA FAZ.** Os quatro crons saíram dos juízes por varredura. O selo do feriado proíbe expressamente a leitura da coluna `status_dia`, pois fecharia indevidamente 11 chamados medidos em 31/10. [crons.py:2196](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/config/crons.py:2196), [test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1).

As sondas detalhadas, assinaturas e limites das competências por empresa foram encaminhados ao agente principal. Nenhuma alteração ou execução em produção.

_3461 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
