# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 23:55** · publicado em **18/12/2026 23:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 23:55 · sessao 794488ff23e5 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: devolver ao construtor na mesma obra | onde: app/folha/retrato_folha.py:1201

A volta cura os quatro contraexemplos específicos de x_10, mas ainda apresenta três falhas de contrato nos leitores. Os produtores dos estados descritos abaixo existem no código. A ocorrência nominal desses novos contraexemplos em produção está [nao verificado].

## BLOQUEIA

### B1 — O resumo ainda confunde indisponibilidade da ação com falta de permissão

A cura de `sem_acesso` chegou à retenção individual. O resumo da gaveta continua usando outro critério.

**Contraexemplo:** um editor autorizado consulta o Retrato que publicou Plano de Folgas. Depois da correção cadastral, o C19 deixa de oferecer aquela ação. A consulta dos destinos vigentes devolve uma lista vazia. O resumo acrescenta «Sem acesso à tela da ação», apesar de o editor possuir a permissão devida.

A porta normal de correção cadastral permite produzir essa sequência. `app/escala/views_plano_folgas.py:162-176`, `app/folha/portas_retencao.py:297-304`, `app/folha/retrato_folha.py:1196-1202`

O detalhe distingue a ausência de destino pelo estado devolvido pelo C19. O resumo decide pela ausência do botão. `app/folha/retrato_folha.py:1103-1110`

**BLOQUEIA pelo contrato de apresentação e autorização.** O selo novo verifica `sem_acesso` na publicação individual e sua ausência na fotografia, deixando esse caminho do resumo escapar. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300`

### B2 — A terceira competência aberta pode conservar uma A11 falsa indefinidamente

**Contraexemplo:** em dezembro, a competência 10 permanece aberta e contém aviso cadastral publicado em outubro. O administrador cadastra a folga daquele vínculo e mês. O defeito deixa de existir pela autoridade vigente. A lista continua lendo o aviso gravado. [nao verificado]

- A correção normal grava a folga e promove o rejulgamento cadastral. `app/escala/views_plano_folgas.py:162-176`, `app/escala/folgas.py:344-349,369-375,387-396`
- A relavra automática do Retrato visita somente a competência anterior e a atual. `app/folha/retrato_folha.py:1487-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79`
- O leitor novo alcança fotografias mais antigas e aceita o aviso gravado sem conferir seu defeito atual. `app/escala/services/cadastro_realidade.py:659-683`
- Se a A11 estiver isolada, o desempate encerra a iteração antes de consultar o juiz atual. `app/escala/services/cadastro_realidade.py:1309-1318`

Assim, mesmo após sucessivas relavras automáticas, a lista pode continuar mandando cadastrar uma folga cadastrada. A assinatura também alimenta `dias_na_lista` como CADASTRO. `app/escala/services/cadastro_realidade.py:678-681,1376-1383`

**BLOQUEIA pela L-099 e pelo caso obrigatório de encerramento do aviso após a correção do defeito.** O aumento do universo de leitura introduziu um consumo permanente de fotografias fora do universo de atualização automática. `app/docs/LEIS.md:124`, `app/escala/models.py:1388-1397`

### B3 — Competência atual entregue esconde a anterior aberta

**Contraexemplo:** competência 12 entregue por K6, competência 11 ainda aberta, com aviso publicado no Retrato. [nao verificado]

O Esmeril começa na atual inclusive quando entregue e retrocede à anterior aberta. Já o leitor das A11 datadas interrompe a caminhada antes de entregar qualquer janela. Portanto, a A11 da competência 11 desaparece. `app/ponto/services/esmeril_espelho.py:47-54,70-78`, `app/escala/services/cadastro_realidade.py:663-669`

A porta de exportação recebe empresa, mês e ano escolhidos e registra o TXT daquela competência. A entrega é julgada por tripla, sem depender da entrega das competências anteriores. `app/folha/views.py:112-136,277-281`, `app/folha/export.py:693-706`

**BLOQUEIA pela cobertura obrigatória das competências abertas.** O selo de três competências cobre a entrega intermediária, deixando escapar a entrega da atual. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`

A existência dessa configuração de entregas na frota fornecida está [nao verificado].

## FILA

| Achado | Contraexemplo e fundamento |
|---|---|
| F1 — Fotografia ausente | Sem fotografia ou sem aviso conhecido, a lista fica calada quanto à A11 datada. Uma exceção no novo leitor pode derrubar a lista inteira. `app/escala/services/cadastro_realidade.py:659-669,1093-1097` |
| F2 — C11 e A11 simultâneas | Um dia do beco pode apresentar as duas assinaturas. O consumidor deduplica o par, mas a tela conserva ambas. A combinação sem mocks está [nao verificado]. `app/escala/services/cadastro_realidade.py:598-608,1376-1383` |
| F3 — União de linhas | A união concatena datas e tarefas, conservando `dias` e `saldo` de uma das partes. `app/folha/retrato_folha.py:1040-1048` |
| F4 — Permissão da lista admin | O leitor autorizado a consultar Cadastro x Realidade pode receber oferta do Plano sem permissão para editá-lo. A guarda do POST permanece válida. Saldo já destinado ao Esmeril em x_2. `app/escala/views.py:758-766`, `app/escala/views_plano_folgas.py:25-32,132-135` |
| F5 — Entrega parcial | Havendo TXT vigente com colaborador retido fora dele, K6 exclui a competência inteira. Saldo reconhecido em x_2. `app/folha/views.py:228-238`, `app/folha/export.py:700-706`, `app/ponto/services/esmeril_espelho.py:50-51` |
| F6 — Destino da A11 agregada | A lavra mede o EC de ontem. Se hoje começa outro vínculo, a agregada preservada continua oferecendo o posto e mês de hoje. O selo verifica a existência das duas assinaturas, sem verificar o destino da agregada. Deficiência da oferta preexistente. `app/escala/services/cadastro_realidade.py:873-874,1215-1228`, `app/folha/tests/test_dono_cadastral_do_dia.py:476-482` |
| F7 — Legenda HTML desatualizada | O PDF foi corrigido, mas o HTML continua descrevendo as assinaturas A como retrato da vigia. A A11 datada agora nasce também do Retrato da Folha. `app/templates/escala/cadastro_x_realidade.html:18`, `app/escala/services/cadastro_realidade.py:677-681,1420-1421` |
| F8 — Leitor da validação | O bloco «assinaturas no cadastro x realidade» continua lendo apenas o `por_colab` da lavra. Pode omitir uma A11 existente somente na nova lista datada. `app/chamados/services/validacao.py:1364-1375` |
| F9 — Custo da retenção agregada | A consulta do defeito mensal passou a ocorrer também quando `com_motivos_por_dia=False`. Há cache por vínculo/mês, mas cada chave consulta `FolgaDia`. Custo efetivo de frota [nao verificado]. `app/folha/fora_da_folha.py:221-227,257-258`, `app/folha/portas_retencao.py:348-352`, `app/escala/models.py:1393-1397` |

## X_10 — bloqueios anteriores, um a um

| Bloqueio | Veredicto nesta volta |
|---|---|
| B1 — Retenção individual comunica ação errada | **Curado.** Distingue ausência de destino e falta de permissão, conserva o fio e devolve o aviso. `app/folha/portas_retencao.py:353-358`, `app/folha/fora_da_folha.py:355-365` |
| B2 — Supressão indevida da agregada | **Curado quanto à supressão.** Exige identidade do vínculo e mês medidos. Permanece F6 quanto ao destino da agregada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| B3 — Universo de apenas duas competências | **Curado para a terceira competência aberta consecutiva.** A ampliação apresenta os novos bloqueios B2 e B3 deste laudo. `app/escala/services/cadastro_realidade.py:659-669` |
| B4 — Ordem cadastral falsa após desempate | **Curado no contraexemplo original.** Resposta BATIDA ou ESTRUTURA elimina a A11 datada. Resposta `None` conserva o aviso. `app/escala/services/cadastro_realidade.py:1336-1345` |

Os sete bloqueios históricos reproduzidos dentro de x_10 ficam assim.

| Bloqueio histórico | Resultado |
|---|---|
| Segundo juiz do fio | Curado no escritor. `app/folha/portas_retencao.py:383-407` |
| Data escondida | Curado no HTML e PDF da lista. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1436-1444` |
| C14 consulta dia errado | Curado. A presença da C14 obriga o ramo que deriva `dia` da chave da iteração. `app/escala/services/cadastro_realidade.py:1311-1339` |
| Fotografia vence juiz atual | Curado na discordância da F6. A fotografia isolada apresenta B2 deste laudo. `app/escala/services/cadastro_realidade.py:1312-1343` |
| Relavra de entregue | Descartado como bloqueio pela decisão x_2, conforme a natureza da projeção. `app/folha/models.py:284-305` |
| Substituição da ação de outra causa | Curado. A prioridade da ausência parcial permanece. `app/folha/portas_retencao.py:14-17,383-403` |
| Ausência de publicação | Curado para avisos plurais existentes no universo percorrido. Permanece B3 deste laudo. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:663-681` |

## 1. UM DONO

O resultado esperado para os dois dias da medida fornecida é:

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

Fundamento em `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1206`. Resultado efetivo após o pouso [nao verificado].

- **Escritor:** preserva fio e verbo recebidos do C19. O aviso cadastral é publicado separadamente. `app/folha/portas_retencao.py:369-407`
- **Resumo e detalhe:** compartilham os rótulos da publicação, com o defeito de autorização B1. `app/folha/retrato_folha.py:1121-1127,1192-1206`
- **PDF e Raio-X da Folha:** exibem o LED com os donos agregados e suas contagens. A ação operacional individual de cada data não integra essas apresentações. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** o fio colab sem endereço administrativo conserva a indicação de responder à pergunta. `app/folha/fora_da_folha.py:47-57,355-365`

O Vigia continua dando precedência à porta do C19. A classificação cadastral da lista atua nos dias sem porta. `app/chamados/services/vigia_fio.py:644-667`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, escrito em `montar_linhas`. Consumido por `fio_da_linha`, baldes e LED. `app/folha/retrato_folha.py:478-491,1331-1353` |
| `fio`, `dono` da tarefa | Saída operacional C19 e balde correspondente. Consumidos pela agregação, apresentação diária e retenção individual. `app/folha/portas_retencao.py:383-403`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência e, quando aplicável, turno e alvo. Consumido pela gaveta para consultar o destino vigente. `app/folha/portas_retencao.py:149-153,247-267,397-403` |
| `enderecos` | Ofertas estruturadas, enriquecidas com EC/posto quando há Plano de Folgas. `app/chamados/services/tarefa_do_dia.py:925-950`, `app/folha/portas_retencao.py:390-403` |
| `destinos` | Referências resumidas tela/id, mantidas para o acervo. `app/folha/portas_retencao.py:394-403` |
| `aviso_cadastral` | Classificação L-099, data, vínculo, posto e texto. Consumido pela Folha e pela A11 datada. `app/folha/portas_retencao.py:369-381,411-417`, `app/escala/services/cadastro_realidade.py:668-681` |
| `avisos_cadastrais` | Projeção plural do aviso diário, também aceita no formato legado. `app/folha/retrato_folha.py:1272-1276,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1355` |

A data do aviso é a da célula retida. O Plano usa o mês civil dessa data. `dia_do_turno` é transportado separadamente para localizar a operação quando necessário. `app/folha/export.py:1373-1374`, `app/folha/portas_retencao.py:149-153,369-378`, `app/escala/services/cadastro_realidade.py:865-869`

Os dois vocabulários de dono mantêm significado próprio. `app/folha/portas_retencao.py:374-384`

## 3. FOTO

| Caso | Comportamento |
|---|---|
| Fotografia antiga com aviso plural | Recupera o aviso. Na ausência do EC gravado, consulta o vínculo histórico em lote. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:671-681` |
| Fotografia anterior aos avisos e tarefas | Conserva o fio agregado e os mecanismos legados. `app/folha/retrato_folha.py:478-491,1096-1099,1141-1143` |
| Linha mista | Exibe a distribuição de datas por dono. Cor e filtro continuam pertencendo ao balde agregado da pessoa. `app/folha/retrato_folha.py:603-629,660-664` |
| União | Concatena publicações e agrega o fio das partes. Permanece F3. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | Retira o link do Plano. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1133-1137` |
| Usuário sem permissão de Retrato | A consulta retorna um queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | Não publica o aviso de folga indefinida. O C19 pode publicar a ação de vínculo. `app/folha/portas_retencao.py:18-20,346-352`, `app/chamados/services/tarefa_do_dia.py:778-784` |

A lista A11 independe dos `enderecos` operacionais. Se faltar o vínculo recuperável, apresenta «Sem vínculo publicado para o dia». `app/escala/services/cadastro_realidade.py:673-681,865-872`

## 4. LISTA

**C15 saiu inteira desta funcionalidade.** A assinatura nova utiliza A11 no produtor, no registro do juiz e na apresentação. A ocorrência `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:677-681,1279`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`

A medida fornecida contém 500 dias com aviso, dos quais 401 pertencem a pessoas já presentes pela A11 agregada. Isso não demonstra identidade de vínculo e mês entre as assinaturas. Cobertura efetiva dos 500 dias após o pouso [nao verificado]. `x_4_medida.txt:1-3`, `app/escala/services/cadastro_realidade.py:1217-1222`

O desempate F6 volta ao juiz atual ou reaproveita a resposta atual da C11. A C14 usa a data da própria iteração. `app/escala/services/cadastro_realidade.py:1319-1343`

**Consumidores de `dias_na_lista`:**

- **Reatamento:** conserva seu universo próprio, consultando diretamente o produtor C11 e exigindo pai LIMBO na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- **Alarme:** uma A11 datada pode retirar um dia sem porta do fio morto e encaminhá-lo para `fio_do_admin`. A A11 obsoleta do bloqueio B2 também pode provocar essa retirada indevida. `app/chamados/services/vigia_fio.py:196-208,268-279`
- **Disputa/backfill:** o comando seleciona dias classificados como `sem_porta`. A inclusão na lista pode retirar candidatos. A execução do comando é sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,539`, `app/config/crons.py:888-889`

A exclusão usa corretamente K6 por empresa e competência. O defeito está na caminhada quando a atual já foi entregue, conforme B3. `app/folha/export.py:693-706`, `app/ponto/services/esmeril_espelho.py:47-54`

## 5. DINHEIRO

**Nenhuma mudança direta de minuto, fechamento ou conteúdo do TXT foi identificada.**

1. A geração do TXT obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor vigente, que lê as células julgadas. `app/folha/export.py:1096-1101,1356-1392`
3. A publicação cadastral é posterior à classificação e à obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas do TXT continuam saindo dos fechamentos e da seleção de entrada. `app/folha/export.py:826-850`
5. O cron do Retrato chama o lavrador, cujo escritor atualiza `RetratoFolha.linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

A medição monetária de escala certa consulta `assinaturas_do_colab` diretamente. A nova identidade da A11 somente é registrada quando o chamador fornece o dicionário `medida`. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:115-119`

Igualdade de minutos e hashes da frota em produção [nao verificado].

## 6. LEIS

A **L-129 permanece vigente**. A precedência do colaborador com pergunta exigível continua dentro do C19. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`

A **L-099** continua atribuindo ao CADASTRO o defeito de folga, inclusive antes da paridade das batidas. A inconsistência remanescente está no consumo da fotografia descrito em B2. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:98-110`

O predicado da **C11** mantém célula indefinida, pergunta viva sem porta, defeito mensal e condições de âncora terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`

A F6 conserva sua autoridade. O caso de A11 isolada fica fora da consulta de desempate. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:1312-1336`

## 7. SELO

O recibo fornecido em `x_9_red_mutantes.txt:1-8` registra controle de 263 testes verdes e morte dos seis mutantes B1–B4, D1 e D2. [nao verificado]

Os testes mordem comportamento e dados, incluindo preservação do fio, autorização, vínculo histórico, cardinalidade e consulta ao juiz. Também conferem texto e links no HTML e PDF. `app/folha/tests/test_dono_cadastral_do_dia.py:216-300,422-464,573-614`

**Limites da certificação:**

- A fixture da disputa respondida inclui o chamado-container, produzido normalmente pela emissão de disputa. Porém, força veredito, DNA, ata e protestos mediante atualização direta. Reprodução integral pelos escritores naturais [nao verificado]. `app/chamados/services/disputa_emissao.py:602-628`, `app/folha/tests/test_dono_cadastral_do_dia.py:87-116`
- O selo B2 verifica cardinalidade das assinaturas, deixando escapar o destino da agregada em F6. `app/folha/tests/test_dono_cadastral_do_dia.py:476-482`
- O selo B3 cria fotografias diretamente e não cobre a correção cadastral seguida das relavras automáticas. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`
- A combinação C11 usa oferta DP artificialmente suprimida. Reprodução equivalente sem mock [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:679-702`

**Os 13 vermelhos da volta h:** os três motivos de reprovação estão removidos na fonte atual. Desapareceram a derivação pelo carimbo, o `except-pass` e os imports diretos das ofertas pela retenção individual. `app/escala/services/cadastro_realidade.py:1126-1133`, `app/folha/fora_da_folha.py:352-365`

A execução integral dos selos sobre f4j está [nao verificado]. A captura das variáveis do laço está presente na cópia. `app/folha/tests/test_dono_cadastral_do_dia.py:283-284`

## 9. LAVRA DO ESMERIL

Os dois campos são justificáveis como testemunhas necessárias para a supressão segura da A11 agregada.

- `medido_ate` identifica o fim efetivamente medido, independente do instante de gravação.
- `ecs_a11` identifica o vínculo que efetivamente produziu a assinatura, inclusive sem células.

Ambos provêm da medição existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283`

O escritor continua sendo `lavrar` → `gravar_lavra`, com o snapshot como autoridade. `app/ponto/services/esmeril_espelho.py:348-382`

### Censo dos leitores de `ler_lavra`

| Leitor | Lavra antiga sem os campos novos |
|---|---|
| Cadastro x Realidade | Conserva as duas A11 quando houver agregada e datada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| Aplicação da proposta | Lê `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Lê `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Lê `por_colab` e o vínculo atual. Permanece F8. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores normalmente. `app/ponto/services/pautas_do_esmeril.py:57-61` |
| Pauta semanal | Lê `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona explicitam

[truncado em 20000 de 23700 caracteres]

## 18/12 23:38 · sessao c0f5100098d2 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e volta intermediaria | onde: bin/tests/test_pista_admissao.sh:752

## Entrega

| Arquivo | Linhas |
|---|---:|
| `bin/pista.sh` | 312 |
| `bin/pista_roda.sh` | 152 |
| **Produção** | **464** |
| `bin/tests/test_pista_admissao.sh` | 762 |

A meta D13 foi excedida. A produção inclui publicação indivisível, retenção, leitura concorrente de recibos e diagnóstico administrativo, além da preparação e execução preservadas do predecessor. O selo incorpora integralmente as 129 linhas dos predecessores, os dublês e os 16 casos. `bin/pista.sh:112-201`, `bin/pista_roda.sh:34-145`, `bin/tests/test_pista_admissao.sh:553-683`.

**Execução local:** 16 casos passaram. Os 16 mutantes abaixo foram exercitados individualmente e todos devolveram rc 1 por `AssertionError`. Certificação independente pelo Code, inteira de pouso e APROVA-DIFF [nao verificado]. `bin/tests/test_pista_admissao.sh:280-762`.

### Decisões da implementação

- Peso padrão oito, FIFO por ordem de publicação e reserva ponderada sob a mesma exclusão. `bin/pista.sh:130-182`.
- `docker run` anexado, imagem conferida por ID, credenciais e montagens preservadas, captura direta do log. `bin/pista_roda.sh:34-112`.
- Reserva conservada diante de morte do dono, término inconclusivo ou falha de limpeza. `bin/pista.sh:98,185-201`, `bin/pista_roda.sh:136-145`.
- Ping conserva as posições antigas, acrescenta os pesos e repete a data no final para atender à expressão regular do cliente. `bin/pista.sh:279-291`, `bin/suite.sh:501-512`.
- SHA novo exige oito caracteres ou mais para atender ao formato do cliente. IDs históricos de sete continuam consultáveis. `bin/pista.sh:22,76-82,130-133`.
- A migração inicial mantém 200 terminados em `runs`. As consultas resolvem IDs exatos nas duas pastas. `bin/pista.sh:68-82,112-127,185-238`.

O estado persistido acrescenta `peso`, `ordem`, `dono` e `cancelando`. `.ordem` guarda o contador de publicação. O diagnóstico reutiliza `resumo`, e a reserva reutiliza `inicio`. `.pedido-*` constitui armazenamento temporário da publicação. `bin/pista.sh:50,56,157-170,185-201`, `bin/pista_roda.sh:136-145`.

**LEI-AKITA** — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunha `peso` e `inicio`, RED `bin/tests/test_pista_admissao.sh`, demais leitores conforme censo, juízes novos 0.

## Instalação e volta

1. **Medir e guardar.** Medir duas horas por pista antes da troca, com suites/hora, duração média, latência de estado e carga. Guardar cópias, modos e hashes do par instalado e inventário dos recibos. A migração com 5.566 entradas está exercitada em `bin/tests/test_pista_admissao.sh:490-516`. Medidas reais [nao verificado].

2. **Fechar os produtores.** Uma pista por vez. Pausar ACORDA pela porta `bin/pausar.sh`, suspender despachos manuais e fechar novas entradas, inclusive canais de sessões SSH existentes e produtores locais. Conferir a pausa e a geração. `bin/pausar.sh:34-42,74-91`, `bin/acorda.py:217-243`. Configuração administrativa efetiva [nao verificado].

3. **Drenar a geração antiga.** Com a entrada fechada, comprovar que a unidade administrativa contendo todos os produtores e descendentes está vazia. Conferir pedidos sem rc e containers de jobs e auxiliares. Quando essa contenção for desconhecida, usar reinicialização controlada com entradas persistentemente desabilitadas, conferência do novo boot e do daemon reiniciado. O selo usa os predecessores fornecidos, com trava herdável representando a contenção. Exercita suspensão antes de `mkdir`, durante `setsid` e na coleta Docker. `bin/tests/test_pista_admissao.sh:553-683,686-722`. Barreira real [nao verificado].

4. **Trocar o par e migrar.** Instalar `bin/pista.sh` como `$HOME/pista/pista.sh` e `bin/pista_roda.sh` como `$HOME/pista/roda.sh`, ambos executáveis. Sob a barreira, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --arquiva
   ```

   Conferir rc, hashes, inventário dos recibos e limite de 200 terminados. O selo compara o par byte a byte, migra e consulta recibos antigos e novos. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:723-734`.

5. **Conferir e reabrir.** Testar ping, estado e um pedido de certificação em oito, conferindo espera, log e certificador antes da reabertura. Repetir na segunda pista. Soltar a pausa do ACORDA e realizar a medição posterior de duas horas. `bin/tests/test_pista_admissao.sh:280-304,437-451`, `bin/pista_certifica.sh:48-119`. Certificação real, reabertura, medidas e RELATO [nao verificado].

6. **Volta.** Caso B já tenha sido publicado, voltar e certificar seu cliente primeiro. Fechar pela mesma barreira, drenar e executar: [nao verificado]

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --volta
   ```

   A conferência das colisões precede os movimentos. Em erro, preservar ambos os lados. Conferir inventário, restaurar o par anterior com seus modos e hashes, testar recibos pelo predecessor e reabrir. A prova local inclui colisão e leitura dos recibos após restauração. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:735-750`. Volta real [nao verificado].

### Reserva inconclusiva

Fechar a entrada e estabelecer a barreira do passo 3. Identificar o ID exato e comprovar que executor, descendentes e eventual operação pendente do daemon perderam a possibilidade de lançar o job. Preservar os logs e o resultado comprovado. Conferir remoção da cópia e sucesso do `git worktree prune`.

Sob `.admissao`, publicar `resumo`, `fim` e, por último, `rc` por arquivos temporários seguidos de rename. Preservar um rc existente. Sem prova do resultado real, registrar infraestrutura 71. Usar 130 para cancelamento confirmado. Executar `--arquiva` após resolver os pendentes e conferir novamente estado, espera, log e peso. `bin/pista.sh:33,50,112-127,203-238,259-278`, `bin/pista_roda.sh:62-112`.

Reconciliação real [nao verificado]. A causalidade do rc 137 concorrente com cancelamento e a eficácia de um kill anterior ao nascimento tardio do container permanecem no saldo do contrato integral do `cancela`. A reserva continua conservada. `bin/pista.sh:240-257`, `bin/pista_roda.sh:75-112`.

## Mutantes

Cada bloco é aplicável isoladamente sobre a entrega. Os casos indicados falharam por asserção na execução local.

### 01. Restaurar duas vagas fixas — caso01

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -176,7 +176,7 @@
     fila = [o for o in ds if not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)[0] + peso(d) > capacidade:
+    if sum((o / "inicio").exists() for o in ds) >= 2:
         return False
     grava(d / "inicio", agora())
     return True
```

### 02. Separar conferência e reserva — caso02

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -178,7 +178,6 @@
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
-    grava(d / "inicio", agora())
     return True
 
 
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -132,6 +132,7 @@
             if admite(R, capacidade):
                 break
         time.sleep(INTERVALO)
+    grava(R / "inicio", agora())
     try:
         rc, resumo = suite() [nao verificado]
         grava(R / "resumo", resumo)
```

### 03. Ordenar pelo ID textual — caso03

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -174,7 +174,7 @@
 def admite(d, capacidade):
     ds = ativos()
     fila = [o for o in ds if not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila or min(fila, key=lambda o: o.name) != d:
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
```

### 04. Aceitar peso impossível — caso04

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -143,8 +143,6 @@
         else:
             raise Recusa(f"pista: opcao desconhecida: {op}", 64)
     with trava():
-        if par > nucleos():
-            raise Recusa("pista: peso excede os nucleos")
         segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
```

### 05. Converter falha de nproc em cancelamento — caso05

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -127,7 +127,7 @@
                 if peso(R) > capacidade:
                     raise Recusa("peso excede capacidade atual")
             except Recusa as e:
-                terminal(R, 71, str(e))
+                terminal(R, 130, str(e))
                 return
             if admite(R, capacidade):
                 break
```

### 06. Retirar exclusividade do ID — caso06

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -149,7 +149,7 @@
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
             id = t.strftime("%m%d%H%M%S") + "_" + sha[:8]
-            if not any(os.path.lexists(raiz / id) for raiz in (RUNS, ARQUIVO)):
+            if True:
                 break
             t += timedelta(seconds=1)
             if t.year > 2000:
```

### 07. Aceitar PID reciclado — caso07

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -62,7 +62,7 @@
 
 def dono_vivo(d):
     dono = le(d / "dono")
-    return bool(dono and dono == identidade(dono.split()[0]))
+    return bool(dono and identidade(dono.split()[0]))
 
 
 def jobs():
```

### 08. Liberar peso pela morte do dono — caso08

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -96,7 +96,7 @@
 
 
 def medida(ds):
-    voo = sum(peso(d) for d in ds if (d / "inicio").exists())
+    voo = sum(peso(d) for d in ds if (d / "inicio").exists() and dono_vivo(d))
     return voo, sum(peso(d) for d in ds) - voo
 
 
```

### 09. Publicar rc 130 antecipadamente — caso09

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -245,7 +245,7 @@
             print(f"pista: {id} ja terminou rc={rc}")
             return
         grava(d / "cancelando", agora())
-        if not (d / "inicio").exists():
+        if True:
             terminal(d, 130, "cancelado")
             print(f"pista: {id} cancelado")
             return
```

### 10. Interpretar inspect recusado como ausência comprovada — caso10

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,11 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    try:
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
+    except subprocess.CalledProcessError:
+        return 71, "pista: infraestrutura"
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 11. Suprimir log até o término — caso11

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -79,7 +79,7 @@
             return 130, "cancelado"
     except (OSError, Recusa, subprocess.CalledProcessError, TypeError) as e:
         return 71, "pista: infraestrutura: " + str(e)
-    with (R / "log").open("wb") as log:
+    with (R / ".log.novo").open("wb") as log:
         try:
             filho = subprocess.Popen(["docker", "run", "--name", "pista_" + id, "--cpus", par,
                 "--memory", "6g", "--network", "pista_net", "--env-file", P / "env_pista",
@@ -92,6 +92,7 @@
         except OSError as e:
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
+    (R / ".log.novo").rename(R / "log")
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
     status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
                      "pista_" + id).split()
```

### 12. Omitir prune depois da remoção — caso12

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -65,6 +65,8 @@
                 "saas-hasner-core:latest", "rm", "-rf", "/w/" + id)
     if W.exists():
         raise Recusa("remocao da copia inconclusiva")
+    if not W.exists():
+        return
     with trava(".prepara") as fd:
         comando("git", "-C", P / "repo", "worktree", "prune", fd=fd)
 
```

### 13. Consultar Docker sob exclusão global — caso13

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,9 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    with trava():
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 14. Varredura histórica com subprocesso por entrada — caso14

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -184,6 +184,8 @@
 
 def estado():
     with trava():
+        for antigo in ARQUIVO.iterdir():
+            subprocess.check_output(["cat", antigo / "rc"])
         ds = jobs()
         abertos = sorted((d for d in ds if not (d / "rc").exists()), key=ordem)
         fins = sorted((d for d in ds if (d / "rc").exists() and len(d.name) == 19), key=fim_ordem)
```

### 15. Consultar somente runs — caso15

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -75,7 +75,7 @@
 
 def acha(id):
     if ID.fullmatch(id):
-        for raiz in (RUNS, ARQUIVO):
+        for raiz in (RUNS,):
             if (raiz / id).is_dir():
                 return raiz / id
     raise Recusa("pista: id desconhecido", 64)
```

### 16. Mover recibos antes da conferência de colisões — caso16

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -265,8 +265,6 @@
                 raise Recusa("pista: ha pedidos pendentes")
             ARQUIVO.mkdir(exist_ok=True)
             antigos = sorted(ARQUIVO.iterdir())
-            if any(os.path.lexists(RUNS / d.name) for d in antigos):
-                raise Recusa("pista: colisao historica")
             if sys.argv[1:] == ["--arquiva"]:
                 arquiva()
             elif sys.argv[1:] == ["--volta"]:
```

**Pendente de certificação:** conferência independente dos REDs e mutantes, volta intermediária, inteira, APROVA-DIFF, instalação nas pistas e medidas operacionais [nao verificado].

## 18/12 23:32 · sessao 3b13e7c0e8a8 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D1 e D5 do brief antes do construtor | onde: app/ponto/tests/test_teto_vira_aviso.py:796

**A. Aval**

- Conferem a pertença ao dia 16, o vão de 180 min, a regra de 6 h e o fechamento de 1.287 min dentro das 26 h. A autorização do dia 17 não alcança a jornada do dia 16, pelas L-085 e L-097. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- Os 747 min correspondem a 120 HE50 + 627 HE100 na candidata. A main medida tem HE zero nos dois dias. x_2 corrige o erro factual de x_1 sem alterar sua decisão. (`x_4_desenho.md:7-30`, `x_2_registros.md:4`)
- Os seis sítios do motor existem e correspondem ao pedido de cura do laudo. A pendência efetiva precisa ser reapurada pela porta existente. (`app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`, `app/ponto/portas/he.py:178-250`)
- A unicidade na frota inteira, o hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. O laudo registra 10.019 dias sem leitura. Isso limita a certificação do alcance, mas não invalida o destino do caso medido.

**B. Execução**

- D1 reutiliza o envelope existente. Nos 19 pares fornecidos, somente col879 satisfaz o recorte. Os outros 18 ficam contemplados, incluindo os onze de origem. (`app/ponto/turnos.py:224-240`, `x_6_medida_19_pares.txt:5-106`)
- D1 encolhe genericamente a classe autorizada. O envelope cadastrado e o vão de 6 h respondem perguntas diferentes. Uma entrada às 08h pode caber no envelope até 09h mesmo após uma saída às 01h, com vão de sete horas. A equivalência causal está [nao verificado]. (`app/ponto/turnos.py:73-87,224-240`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- D5(c) exige revisão. No `test_x2`, o primeiro par de 870 min permanece pendente até a materialização final. O segundo tem apenas 180 min. D1 não garante recuperar a pertença da main. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`, `app/ponto/turnos.py:1450-1468,1515-1542`)
- **Bloqueio principal:** x_7 sustenta a ausência atual das três configurações dos primeiros N9 entre os 248 colaboradores com escala cruzada. O quarto N9 usa janela ativa, véspera de folga e afastamento pela L-084. D1 não elimina sua causa. Retirar os quatro testes contraria a condição expressa de x_4. (`x_7_janela_por_empresa.txt:3-10`, `app/ponto/tests/test_teto_vira_aviso.py:395-399,762-826`)

**C. Leis**

O aval permite conservar o caso medido e manter o motor intocado. A retirada dos N9, sem prova de eliminação das regressões pelas portas reais, contraria o PRINCÍPIO 7b. O recorte também precisa respeitar a classe autorizada e a autoridade única. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:146`, `app/docs/CORTES.md:710`, `app/docs/PROMPTS.md:3497`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, N9, controles e mutantes K1–K4. DIFF integral das competências 10–12 por rubrica e dia, incluindo HE recusada e a exceção da dobra devida. (`x_5_brief_do_construtor.md:23-27`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714,762-826`)

Execução, morte dos mutantes e DIFF final [nao verificado].

**perguntas de lei: 0**

## 18/12 23:32 · sessao dd54e2ef85fb · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: conferir selo_c7 | onde: bin/tests/test_disjuntor.sh:2699

**B5 — Fora do N.** Corrigir a regra da ESCADA exclusivamente pela palavra após o pouso da LIMPEZA-3-ORIGEM e antes do pouso desta obra, regenerando a referência das linhas de lei. `.claude/skills/paradas-e-avais/SKILL.md:14`, `app/docs/BACKLOG.md:2967`, `bin/tests/test_claude_md_regras_preservadas.sh:116-121`.

## 1. B12 — Curado

O mutante agora usa `ler_cota(time.time(), raiz)`. Os três nomes necessários estão definidos no respectivo escopo. `bin/tests/test_disjuntor.sh:2699`, `bin/disjuntor.py:135`, `:2836`, `:2974`.

**Estado testemunha:** cota de 97%, reset vigente, última fala humana neutra.

- O controle permite o Agent com AVISO. `bin/disjuntor.py:2977-2990`.
- O mutante devolve `cota alta`, pois 97 ≥ 75. `bin/tests/test_disjuntor.sh:2699`, `bin/disjuntor.py:161`.
- O PreToolUse converte esse retorno em negativa B4, levando `_passa` a reprovar o caso com rc 1. `bin/disjuntor.py:4455-4457`, `bin/tests/test_disjuntor.sh:139-142`, `:1167`.

A cadeia estática prova que o mutante voltou a atingir a regra pretendida. O RED efetivamente executado e a ausência de `NameError` durante essa execução permanecem [nao verificado].

### Censo dos demais mutantes pertinentes

As referências introduzidas pelos mutantes abaixo têm escopo válido.

| Corpo atingido | Mutantes conferidos | Referência em `bin/tests/test_disjuntor.sh` |
|---|---|---|
| `b4_decide` | freio-religado-agent | 2697-2699 |
| `_codex_decide_um` | freio-religado-codex, anexo-cheio-passa | 2700-2702, 2809 |
| `_b4_so_aviso` | b4-aviso-calado, escada-aviso-arredonda | 2704, 2787 |
| `escada` | escada-cota-limiar-estrito, escada-cota-ilegivel-arma, escada-cota-sem-ramo, escada-cota-igual, escada-sem-palavra | 2730-2735, 2794 |
| `_b4_transicao` | escada-desde-antes-da-trava, escada-le-b3, escada-muda-b3, escada-rearme-agent, escada-rearme-stop, escada-cota-rele-agent, escada-cota-rele-stop, escada-stop-aviso-calado, escada-observa-fora-trava, escada-stop-desarma-medida-velha, escada-aviso-apos-estado, escada-descarte-gravou, escada-so-desarma-legivel, escada-apaga-estado | 2737-2786 |
| `b4_stop` | escada-stop-sem-guarda, escada-desde-entrada, escada-handoff-antigo | 2726-2728, 2736, 2740 |
| `_com_estado` | escada-estado-regrava, B3-gravou-mente, B3-anuncia-hook-calado, P13-estado-vira-vazio, P13-gravacao-derruba | 2749, 2901, 2971, 3013-3016 |
| `_pretool` | final-sem-obra-passa, b1-handback, P5-diff-cala-tudo, v2-verificador-nao-varre, v2-commit-nao-varre, v2-ff-passa | 2711, 2848, 2988, 3074-3079 | [nao verificado]
| Leitor da cota e fala humana | P6-nan-na-cota, escada-le-harness, escada-le-tool-result | 2991, 2796-2798 |
| Constantes e apresentação | freio-religado-estado, escada-cota-limiar-99, escada-qualquer-lugar | 2703, 2729, 2795 |
| B3 | B3-topo-em-outra-trava | 2960-2964 |

O mutante `escada-desde-entrada` ainda dispõe de `agora` no escopo externo de `b4_stop`. O mutante `freio-religado-codex` também conserva esse parâmetro. `bin/disjuntor.py:3000`, `:3153`.

**D2 conforme no universo pertinente à obra.** A auditoria de nomes de todos os demais mutantes alheios aos corpos conferidos permanece [nao verificado].

## 2. Delta c6 → c7

Calculei os hashes dos cinco arquivos de x_1. Todos coincidem com os respectivos índices finais do diff.

| Arquivo | Hash do blob |
|---|---|
| `bin/disjuntor.py:2974` | `53dcfa488` |
| `bin/hook_stop_fila1.py:1871` | `67850013f` |
| `bin/tests/test_disjuntor.sh:2699` | `aadef7ea9` |
| `bin/tests/test_hook_stop_vivo.sh:62` | `b95102593` |
| `bin/tests/test_orcamento_contexto.sh:798` | `d57eabfa01` |

Invertendo exclusivamente a substituição de `time.time()` por `agora`, em fluxo de leitura, obtive o blob `cbd2bf471`, exatamente o índice anterior de x_5. **A alteração de uma linha está confirmada no arquivo.** `bin/tests/test_disjuntor.sh:2699`.

A comparação independente das árvores completas c6 e c7 permanece [nao verificado], pois a cópia foi disponibilizada sem metadados Git.

### Veredictos das seções 2 a 4 de x_6

- **B11 continua curado.** Os sete chamadores de `b4_decide` respeitam a assinatura atual. `bin/disjuntor.py:4455`, `bin/tests/test_disjuntor.sh:791`, `:885`, `:955`, `:1000`, `:1035`, `:1057`.
- **Instantes preservados.** Os argumentos temporais do Stop e a injeção de relógio dos casos continuam presentes. `bin/tests/test_disjuntor.sh:791-832`, `:869-897`, `:950-977`, `:996-1022`.
- **Executor preservado.** A aplicação do mutante e a interpretação dos retornos continuam conforme c6. `bin/tests/test_disjuntor.sh:2668-2689`.

## 3. Diff inteiro contra o aval

| Exigência | Veredito estático |
|---|---|
| Limiar inclusivo de 98% e prioridade da palavra | Conforme. `bin/disjuntor.py:162`, `:2917-2927` |
| Cota baixa ou ilegível desarma | Conforme nas duas portas. `bin/disjuntor.py:2947-2958` |
| Leitor e escritor únicos da cota | Preservados. `bin/disjuntor.py:2820-2839`, `bin/statusline_cota.py:45-54` |
| Decisão e AVISO pela mesma medida | Conforme. `bin/disjuntor.py:2938-2945`, `:2983-2990` |
| Identidade do disparo e rearme | Observação sob trava e remoção seletiva de `b4_para`. `bin/disjuntor.py:2938-2961`, `:3004-3015` |
| Codex livre de freio gradual | Conforme. `bin/disjuntor.py:3144-3160` |
| Guarda DIFF/apply | Preservada. `bin/disjuntor.py:3005-3006` |
| B1–B3 | Decisões preservadas. A transição adicional consulta somente o estado B4. `bin/disjuntor.py:2947-2958`, `:4409-4455` |
| Trilha e ESTADO | Fontes e responsáveis preservados. `bin/disjuntor.py:222-237`, `:4659`, `bin/gerar_estado.py:279-280` |
| Hook Stop | Mesmas interpretações de `libera`, `lembrete` e `siga`. `bin/hook_stop_fila1.py:1875-1883` |
| Selo do Stop | Cobra RC e decisão recém-gravada na raiz temporária. `bin/tests/test_hook_stop_vivo.sh:41-81` |

O uso de `ler_cota_e_reset` satisfaz o contrato do leitor, pois essa função é a implementação da qual `ler_cota` extrai o percentual. `bin/disjuntor.py:2820-2839`.

No caminho conferido, permanecem preservadas as responsabilidades de decisão, leitura, escrita e significado do estado. `bin/disjuntor.py:2820-2839`, `:2913-3017`.

**B7 permanece como limite aceito em c6.** Uma falha de persistência pode conservar o disparo atendido anteriormente, mesmo após uma observação desarmada. Há diagnóstico e nova tentativa na próxima observação desarmada. `bin/disjuntor.py:2933`, `:2962-2971`.

## 4. Fila consolidada — 8

Classificação mantida pelo PRINCÍPIO 7b. `CLAUDE.md:162-174`.

| Achado | Estado que falha | Destino |
|---|---|---|
| F1 | AST admite leitor indireto. `bin/tests/test_disjuntor.sh:1192-1202` | Fila |
| F2 | 97,9% aparece como 98% no ESTADO e status line. `bin/disjuntor.py:4896`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor admite booleano recusado pelo escritor. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno da cota entre observações conservam disparo antigo. `bin/disjuntor.py:2947-2958` | Fila |
| F5 | Execução direta do selo pode produzir bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Esperas concorrentes sensíveis à carga. `bin/disjuntor.py:382-389`, `bin/tests/test_disjuntor.sh:865-891` | Fila |
| F7 | Base do checador pode desaparecer entre conferência e execução. `bin/tests/test_hook_stop_vivo.sh:47-62` | Fila |
| F8 | Instrumentação do B3 admite acesso indireto ao estado subjacente. `bin/tests/test_disjuntor.sh:1546-1559` | Fila |

Ocorrências efetivas desses saldos [nao verificado].

**Veredito estático:** B12 curado, zero bloqueios novos, oito saldos mantidos na fila. O pouso depende de B5, dos pré-requisitos registrados, do selo integral verde, do opus final e do APROVA-DIFF. `bin/tests/test_disjuntor.sh:2699`, `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Resultado dos 365 jobs, produção e certificação integral [nao verificado].

## 18/12 23:27 · sessao 5561144098cc · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação opus | onde: bin/tests/test_disjuntor.sh:2699

**B12 — Cura aplicada.** O mutante `freio-religado-agent` passou a usar `ler_cota(time.time(), raiz)`, religando o freio gradual com um relógio válido. Alterei somente `bin/tests/test_disjuntor.sh:2699`.

### RED observado

Executei `b4_sem_freio` com a cota de 97%, sem ESCADA, numa cópia temporária (`bin/tests/test_disjuntor.sh:1163-1168`).

```text
--- controle ---
caso b4_sem_freio rc=0
FALHA na trilha: 0

--- mutante ---
caso b4_sem_freio rc=1
FALHA na trilha: 0
NEGOU DISJUNTOR B4: cota alta
NameError ausente
+ return 1
```

A resposta `deny` do PreToolUse derrubou a asserção `_passa` pelo freio religado (`bin/tests/test_disjuntor.sh:139-142`).

### D2 — Mutantes conferidos

Examinei as 242 declarações e compilei os 44 mutantes pertinentes em memória. A análise de escopo encontrou zero referências a nomes globais indefinidos (`bin/tests/test_disjuntor.sh:2697-3094`).

| Corpo | Mutantes | Referência em `bin/tests/test_disjuntor.sh` |
|---|---|---|
| `b4_decide` | freio-religado-agent | 2697 |
| `_codex_decide_um` | freio-religado-codex, anexo-cheio-passa | 2700, 2809 |
| `_b4_so_aviso` | b4-aviso-calado, escada-aviso-arredonda | 2704, 2787 |
| `escada` | escada-cota-limiar-estrito, escada-cota-ilegivel-arma, escada-cota-sem-ramo, escada-cota-igual, escada-sem-palavra | 2730-2735, 2794 |
| `_b4_transicao` | escada-desde-antes-da-trava, escada-le-b3, escada-muda-b3, escada-rearme-agent, escada-rearme-stop, escada-cota-rele-agent, escada-cota-rele-stop, escada-stop-aviso-calado, escada-observa-fora-trava, escada-stop-desarma-medida-velha, escada-aviso-apos-estado, escada-descarte-gravou, escada-so-desarma-legivel, escada-apaga-estado | 2737-2786 |
| `b4_stop` | escada-stop-sem-guarda, escada-desde-entrada, escada-handoff-antigo | 2726, 2736, 2740 |
| `_com_estado` | escada-estado-regrava, B3-gravou-mente, B3-anuncia-hook-calado, P13-estado-vira-vazio, P13-gravacao-derruba | 2749, 2901, 2971, 3013-3016 |
| `_pretool` | final-sem-obra-passa, b1-handback, P5-diff-cala-tudo, v2-verificador-nao-varre, v2-commit-nao-varre, v2-ff-passa | 2711, 2848, 2988, 3074-3079 | [nao verificado]
| `ler_cota_e_reset` | P6-nan-na-cota | 2991 |
| `_fala_humana` | escada-le-harness, escada-le-tool-result | 2796-2797 |
| Demais afetos ao B4 | freio-religado-estado, escada-cota-limiar-99, escada-qualquer-lugar | 2703, 2729, 2795 |

### Selo integral

- Parte 1 — rc 0, 229 jobs, 141 s.
- Parte 2 — rc 0, 136 jobs, 92 s.
- **365 de 365 jobs**, com ambos os selos reportando OK (`bin/tests/test_disjuntor.sh:3168-3179`).

D3 atendida pelo diff de uma única linha. F1–F8 seguem na fila (`bin/tests/test_disjuntor.sh:2699`).

Removi o cache gerado durante a execução do selo apesar de `PYTHONDONTWRITEBYTECODE=1`. A busca final por `__pycache__` retornou vazia. Origem exata do cache [nao verificado].

Certificação formal pelo Code e opus final [nao verificado].

## 18/12 23:26 · sessao 2efdd4d4ae2f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: provar recorte da materialização do par sem regressão financeira | onde: app/ponto/turnos.py:1455

## 1. Fatos — o que a medida demonstra

**A medida sustenta o x_2.** Há dados financeiros dos dois dias, inclusive do dia 17.

| Rubrica em minutos | 16/10 main | 16/10 candidata | 17/10 main | 17/10 candidata |
|---|---:|---:|---:|---:|
| Trabalhadas | 480 | 1.767 | 0 | 0 |
| Noturnas | 411,428571 | 891,428571 | 0 | 0 |
| HE50 | 0 | 120 | 0 | 0 |
| HE100 | 0 | 627 | 0 | 0 |
| HE50 noturna | 0 | 67,469880 | 0 | 0 |
| HE100 noturna | 0 | 352,530120 | 0 | 0 |
| Intrajornada indenizada | 0 | 60 | 0 | 0 |
| Previsto | 480 | 480 | 480 | 480 |

Fonte: `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`, campos `motivos_observados[].antes.pago.rubricas` e `motivos_observados[].depois.pago.rubricas`.

No dia 17, `decisao.minutos_na_decisao=747`, mas `pago.rubricas.horas_extras_50` e `horas_extras_100` são zero. A autorização administrativa existe desde 23/10 e refere-se ao dia 17. O campo que demonstra a regressão financeira é `pago.rubricas` do dia 16. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`).

A causa está demonstrada no código:

- O pareador atribui o segundo par ao dia 17. (`app/ponto/turnos.py:293-317`)
- O motor herda o dia 16 pelo predecessor encerrado três horas antes. (`app/ponto/motor_calculo_v2.py:2663-2693`)
- A janela consulta a decisão pelo dia original do pareador, 17. (`app/ponto/motor_calculo_v2.py:1039-1054`, `1719`, `1830-1837`)

O pagamento de 747 min pela versão efetivamente implantada está [nao verificado]. A medida fornecida identifica uma comparação n1g. Para certificar n1i e a versão implantada, falta repetir a sonda `pago.rubricas`, `periodos_motor`, `janela_julgada` e decisões nos dois dias, identificando os respectivos hashes.

**Conservar o resultado, conforme x_1, significa conservar 480 trabalhados e HE zero no dia 16, zero trabalhado e HE zero no dia 17, além da separação do segundo par.** O acréscimo de 1.287 trabalhados, 747 HE e 60 de intrajornada fica fora deste pouso. (`x_1_aval.txt:1`; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`). [nao verificado]

## 2. Desenho da redução

### Comparação das alternativas

| Alternativa | Sítio | Segundo juiz de 6 h? | HE decidida pelo pareador? | Resultado |
|---|---|---|---|---|
| Recortar pela escala que cruza meia-noite | `app/ponto/turnos.py:1455-1457`, `app/escala/servico_jornada.py:104-111` | Não | Não | O filtro já existe e inclui col879, cujo cadastro é 20h–05h. |
| Vetar fechamento quando a decisão pertence a outro dia | `app/ponto/turnos.py:1458`, `1518-1542` | Sim, caso reproduza a herança internamente | O veto isolado não grava HE, mas subordina o pareamento a uma decisão financeira | Distinguiria col879 na amostra se dispusesse do dia financeiro correto. |
| Retirar a materialização dos pares pendentes | `app/ponto/turnos.py:1518-1542` | Não | Não | Conserva a separação da main e retira também os fechamentos autorizados dos demais casos. |

O problema da segunda alternativa é a dependência circular. O próprio motor utiliza o pareador para montar seus períodos e somente depois determina o dia financeiro pela herança. Consultá-lo para autorizar o fechamento que alimentará esse cálculo não constitui uma leitura independente disponível hoje. (`app/ponto/motor_calculo_v2.py:501-578`, `970-998`, `2663-2693`).

Também seria insuficiente vetar qualquer par com autorização no dia do pareador. Isso alcançaria autorizações legítimas do mesmo dia, cujo universo está [nao verificado]. A classe autorizada continua expressa em `x_3_3_aval_1320.txt:2`.

### Alcance e custo em trabalhadas

Somando o campo `trabalho` do raspado:

| Grupo | Pares | Trabalhadas na candidata |
|---|---:|---:|
| Col879 | 1 | 1.287 |
| Demais pares | 18 | 10.275,252630 |
| Onze pares de origem, dentro dos 18 | 11 | 5.944,738634 |
| Total | 19 | 11.562,252630 |

Fonte: `x_3_1_avisos_19.jsonl:1-19` e identificação dos onze casos em `app/ponto/tests/test_teto_vira_aviso.py:22-38`.

- **Recorte atual:** conserva os 19, inclusive a regressão de col879.
- **Veto que identificasse exatamente a divergência:** conservaria os outros 18 e os onze de origem. Col879 deixaria de ganhar 1.287 min frente à candidata, com perda zero frente à main.
- **Retirada integral do ramo:** suprime os fechamentos recuperados dos 19 pares e compromete o PRONTO dos onze casos. O delta líquido de trabalhadas dos outros 18 frente à main está [nao verificado].

Fontes: `app/ponto/turnos.py:1450-1471`, `1518-1542`; `x_3_1_avisos_19.jsonl:1-19`; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`.

Os 2.404 min da HJ026 correspondem ao impacto anteriormente apontado para dez domingos. O agregado de 5.944,738634 min acima representa as trabalhadas dos onze pares recuperados, incluindo os casos de 29/11. (`app/docs/CORTES.md:707,710`; `app/ponto/tests/test_teto_vira_aviso.py:22-38`).

### Decisão

**DECIDIDO PELA LEI L-123, pelo PRINCÍPIO 7b e pelo aval MOTOR-879-AO-DP: reduzir o alcance da materialização, preservando o resultado medido de col879 | contestavel.**

O menor sítio de alteração possível é a fronteira de materialização dos pendentes, após O68b e O95. Ali já existem a verificação de sobrevivência das pontas e o caminho de declaração como separado. (`app/ponto/turnos.py:1515-1542`).

O predicado capaz de retirar somente a classe causal problemática, conservando os outros 18 e os onze de origem, está **[nao verificado]**.

O x_1 modifica o destino anteriormente decidido em x_2. Ronald aceita conservar a separação existente neste caso e destina sua resolução financeira ao DP. O limite dessa mudança é o caso medido. A autorização pela classe, o PRONTO dos onze pares e a autoridade única do vão continuam estabelecidos. (`x_1_aval.txt:1`; `x_2_laudo_879.md`, seção 4; `x_3_3_aval_1320.txt:2-4`; `app/docs/PROMPTS.md:3497`).

A retirada integral do ramo é tecnicamente suficiente para conservar a main, mas insuficiente para entregar a fatia autorizada. (`app/ponto/tests/test_teto_vira_aviso.py:70-75,495-499`).

## 3. Destino dos vermelhos de x_5

São seis métodos, com dez registros de falha contando os subcasos. (`x_5_vermelhos_do_controle.txt:1-10`).

| Teste | Decisão | [nao verificado]
|---|---|
| `test_col879_decisao_de_he_pertence_ao_dia_da_jornada` | Transferir o caso normativo integral para a bateria V3. Substituir sua cobrança nesta fatia por RED de conservação do resultado da main. |
| `test_x2_pertenca_dos_pares_seguintes_pela_porta` | Decompor as expectativas de pareamento e pertença financeira. Preservar identidades, fechamentos, durações 870/180 e controle D+2. A unificação dos dias pertence à cura da autoridade. |
| `test_n9_janela_desligada_contraexemplo_do_diff` | Preservar o RED financeiro de HE zero. Contraexemplo 120/168. |
| `test_n9_janela_sem_vigencia_contraexemplo_do_diff` | Preservar os dois subcasos. Contraexemplo 120/168. |
| `test_n9_saida_desligada_contraexemplo_do_diff` | Preservar HE zero. Contraexemplo 48/0. |
| `test_n9_janela_integral_afastada_pela_l084` | Preservar HE zero. Contraexemplo 120/708. |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:521-569,571-633,762-826`. Os valores dos contraexemplos constam das fixtures e do laudo. Os valores efetivamente produzidos na execução de x_5 estão [nao verificado].

### O que muda de expectativa

No `test_x2`, a cobrança transitória do pareador deve acompanhar o dia que ele efetivamente julga. A cobrança normativa dos três casos com vão de 30 min continua sendo D/D, com 1.050 min em D. D+2 continua separado. O destino da unificação é DIA-DA-BATIDA-JUIZ-UNICO/VAO-DA-JORNADA-JUIZ e a bateria V3. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`; `app/docs/BACKLOG.md:2397`; `app/docs/PROMPTS.md:3497`).

### O que sai do escopo financeiro da 1/N

As exigências de alteração do motor presentes nos quatro N9 e no caso normativo col879 vão para a bateria pela regra da V3, conservando suas asserções financeiras e de trabalhadas. (`app/docs/BACKLOG.md:1763`; `app/docs/LEIS.md:138`).

**Os N9 continuam bloqueando enquanto o fecho introduzido pela fatia produzir esses contraexemplos pela porta real.** Transferir o teste exige retirar a causa da regressão do alcance desta fatia. O aval x_1 resolve especificamente col879, e o PRINCÍPIO 7b mantém a condição financeira dos demais casos. (`CLAUDE.md:162-170`; `x_1_aval.txt:1`). [nao verificado]

Sem `skip`, `expectedFailure` ou transformação de HE indevida em gabarito. (`CLAUDE.md:18-19,189-192`).

### O que fica

- Onze casos de origem e três domingos da comp 10. (`app/ponto/tests/test_teto_vira_aviso.py:70-75,495-499`)
- N3, pendência de 288 min e HE zero. (`app/ponto/tests/test_teto_vira_aviso.py:688-705`)
- N4, dobra devida de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:707-714`)
- N8, identidade, C9 misto e lavra idempotente. (`app/ponto/tests/test_teto_vira_aviso.py:249-301,716-760`)

O teste `test_col879_par_de_21h27_fecha_com_aviso` exige revisão conforme o recorte escolhido. Sua geometria contém E/E/S, sem o predecessor fechado nem as duas decisões de HE do caso real. (`app/ponto/tests/test_h_portao_teto_do_dia.py:33-44`).

## 4. DP

Existem duas superfícies pertinentes:

- **Cadastro x Realidade, C9.** Recebe o par separado, com dia do pareador, real, cadastrado, situação e dono. O escritor da lavra é `app/ponto/services/teto_na_lista.py:101-108`. O cron a alimenta em `app/config/crons.py:561-562` e a lista lê em `app/escala/services/cadastro_realidade.py:427-442`.
- **Pauta DP.** É a lista adequada para comunicar o gabarito financeiro e solicitar a ação administrativa. Seu escritor é `app/pautas/services.py:176-213`, com porta de emissão manual em `app/pautas/views.py:72-90`.

### A pendência aparece automaticamente?

**Não.** A sonda mostra `he_fora_min=5`, estado `nao` no dia 16, e `he_fora_min=27`, estado `autorizado` no dia 17. Os 747 min são a quantidade registrada na decisão administrativa. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`).

A Gestão de HE apura as pontas do espelho e consulta a decisão vigente por dia. A recusa automática pode ser revista quando surgem minutos acima do limite cadastrado. Essa revisão não revoga automaticamente uma autorização administrativa de outro dia. (`app/ponto/services/he_pendente_lavrado.py:60-74,98-119,186-215`; `app/ponto/portas/he.py:461-553`).

O DP precisa agir pela Gestão de HE, reapurar as pontas e redecidir pela porta existente. O limite cadastrado e a quantidade efetiva da nova pendência estão [nao verificado]. (`app/ponto/views.py:506-550`; `app/ponto/portas/he.py:178-250`).

### Linha para a Pauta DP

> col879 | 16/10/2026, comp 10. Jornada 19:55–05:00, cauda 17/10 08:00–18/10 05:27. Recusa de 5 min no dia 16 e autorização de 747 no dia 17. Main medida: 480 trabalhados, HE 0. Gabarito do laudo: 1767 trabalhados, 891,428571 noturnos, 480 previstos, HE50/100/noturnas/dobra e intra zero. Reapurar pontas e limite, redecidir no dia 16 pela Gestão HE e revisar a autorização do dia 17.

Fonte: `x_1_aval.txt:1`; `x_2_laudo_879.md`, seção 2; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`.

## 5. Caso para a V3-BATERIA-DE-CASOS-PELA-REGRA

**Padrão:** jornada iniciada em D, período seguinte iniciado dentro do vão de seis horas e autorização de HE registrada para D+1. A decisão de D+1 não autoriza HE da jornada de D. (`app/docs/LEIS.md:117-119`; `app/docs/PROMPTS.md:3497`).

Cadastro representativo já existente na fixture n1i:

- CLT, ciclo/base 12x36, escala 20h–05h, pausa 01h–02h e previsto de 480 min.
- Janela HE ativa, piso zero, tetos de 60 min, extras declarados zero.
- D = 16/10. Recusa de 5 min em D e autorização de 747 min para D+1.

Referência: `app/ponto/tests/test_teto_vira_aviso.py:584-604`.

| Data | Batida |
|---|---|
| 16/10 | E 19:55 |
| 17/10 | S 01:00 |
| 17/10 | E 02:00 |
| 17/10 | S 05:00 |
| 17/10 | E 08:00 |
| 18/10 | S 05:27 |

Fonte: `app/ponto/tests/test_teto_vira_aviso.py:595-598`. Os horários das duas batidas internas reais e a CCT efetivamente aplicável estão [nao verificado].

### Gabarito pela regra

| Rubrica | Dia 16 | Dia 17 | Fundamento |
|---|---:|---:|---|
| Trabalhadas, gabarito encaminhado ao DP | 1.767 | 0 | L-085/L-097 |
| Trabalhadas, fixture V3 com emenda da entrada antecipada | 1.772 | 0 | ENTRADA-IGUAL-SAIDA-V2 |
| Noturnas reduzidas | 891,428571 | 0 | L-035/L-097 |
| HE50 | 0 | 0 | L-097 |
| HE100 | 0 | 0 | L-097 |
| HE50 e HE100 noturnas | 0 | 0 | L-097 |
| Dobra | 0 | 0 | L-086/L-097, dia comum |
| Intrajornada indenizada | 0 | 0 | L-031/L-032, base da HE |
| Previsto | 480 | 480, se mantida a célula medida | Cadastro do dia |

Referências: `app/docs/LEIS.md:79-85,117-120,138`; `app/docs/CORTES.md:715`; `app/ponto/motor_calculo_v2.py:3054-3099`.

A conta do gabarito do laudo é 540 − 60 + 1.287 = 1.767 min. Com a emenda da entrada antecipada aplicável à fixture V3, são 545 − 60 + 1.287 = 1.772 min. A primeira noite contribui com `(420 − 60) × 8/7`, e a segunda com `420 × 8/7`. Os dois pares pertencem a D pelo vão de 180 min. (`app/docs/CORTES.md:715`; `app/docs/LEIS.md:85,119`; `app/ponto/motor_calculo_v2.py:1099-1112,2663-2693`).

No dado real, a entrada contém segundos. A emenda acrescentaria 4,622266 min, levando a 1.771,622266 min trabalhados, se o cadastro confirmar seu alcance. Essa incidência está [nao verificado]. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`, `periodos_motor`; `app/docs/CORTES.md:715`).

Faltas, DSR e reflexos de toda a competência exigem os demais fatos e cadastros [nao verificado].

## 6. Brief do construtor

### Decisões

1. Preservar o resultado medido de col879 e encaminhar o gabarito ao DP. (`x_1_aval.txt:1`)
2. Procurar o menor recorte causal na elegibilidade/materialização existente, conservando a identidade das pontas e as recuperações O68b/O95. (`app/ponto/turnos.py:1450-1471,1515-1542`)
3. Conservar a classe autorizada, os onze casos de origem, os três domingos adicionais e a dobra devida. (`x_3_3_aval_1320.txt:2-4`)
4. Concentrar a decisão financeira na porta existente e manter a L-085 sob autoridade única. (`app/ponto/portas/he.py:178-250`; `app/docs/PROMPTS.md:3497`)
5. Exigir sonda de predecessor, sucessor, identidade dos pares, dia financeiro, decisões vigentes e rubricas por dia nas três competências. O universo e os resultados integrais de n1i estão [nao verificado]. (`app/ponto/services/fechamento.py:648-670`; `app/docs/CORTES.md:710,714`)

### Censo

leitores:

- app/ponto/turnos.py:1289 (ocupação da véspera).
- app/ponto/turnos.py:691 (realizado por dia e turnos fechados).
- app/ponto/turnos.py:188 (sobrevivência dos pares C9).
- app/ponto/turnos.py:1983 (alimentação do pareador por vínculo e DNA).
- app/ponto/adaptador_motor.py:71 (períodos provenientes dos turnos).
- app/ponto/motor_calculo_v2.py:501 (pareamento consumido pelo motor).
- app/ponto/motor_calculo_v2.py:987 (mapa do dia original).
- app/ponto/motor_calculo_v2.py:1719 (janela e decisão de HE).
- app/ponto/services/espelho.py:365 (agrupamento pelo dia financeiro).
- app/ponto/services/dia_pago.py:198 (rubricas por dia).
- app/ponto/services/teto_na_lista.py:61 (medida C9).
- app/escala/services/cadastro_realidade.py:427 (apresentação C9).
- app/ponto/services/he_pendente_lavrado.py:98 (pendências da HE).
- app/ponto/services/gestao_he.py:69 (decisões vigentes).

escritores:

- app/ponto/turnos.py:1534 (materialização do par).
- app/ponto/turnos.py:176 (carimbo de situação C9).
- app/ponto/motor_calculo_v2.py:2691 (herança do dia financeiro).
- app/ponto/motor_calculo_v2.py:2744 (publicação do dia do período).
- app/ponto/motor_calculo_v2.py:3092 (intrajornada) e :3093 (trabalhadas).
- app/ponto/motor_calculo_v2.py:3156 (HE).
- app/ponto/services/dia_pago.py:160 (lavra financeira diária).
- app/ponto/services/teto_na_lista.py:101 (snapshot C9).
- app/ponto/portas/he.py:44 (escritor da decisão HE).
- app/pautas/services.py:176 (escritor da Pauta DP).

### REDs e mutantes

| RED | Mutante que precisa morrer |
|---|---|
| Col879 pela porta, 480/0 trabalhados em D/D+1 e HE zero | Supressão do recorte que preserva a separação existente |
| Onze pares e três domingos adicionais | Recorte que exclui antecipações legítimas |
| Autorização do próprio dia | Veto indiscriminado por presença de autorização |
| Pausa deslocada 840/90 e 840/720 | M1, retorno da absorção indevida |
| O68b, O95 e PK repetido | M2, materialização com ponta consumida |
| Carimbo único | M3, declaração dupla |
| L-084, 1.260 min sem C9 e controle de 930 min com C9 | `r_sem_l084` |
| Separação civil 390 > 360, recuperação na véspera | `sem_excesso` |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:70-75,131-179,280-350,495-499,635-679`. Execução e morte dos mutantes [nao verificado].

### Pergunta de lei

A pertença, os valores devidos, o destino ao DP e a proibição de segundo juiz estão respondidos pelas L-085, L-097, L-099, QUATRO-B e x_1. (`app/docs/LEIS.md:117-124`; `app/docs/PROMPTS.md:3497`; `x_1_aval.txt:1`).

A lacuna atual é de desenho e medida. Se a sonda demonstrar que inexiste recorte causal admissível, a única decisão adicional será sobre o alcance do pouso: retirar integralmente a materialização e adiar os onze REDs, ou autorizar outra delimitação da classe. [nao verificado]

As candidatas escritas a essa decisão são:

- TETO-VIRA-AVISO, que exige recuperar os pares da classe. (`app/docs/CORTES.md:710`)
- Aval 1320, que estabelece os onze pares como PRONTO e veda casuísmo. (`x_3_3_aval_1320.txt:2`)
- Aval 2320, que manda preservar especificamente o resultado de col879. (`x_1_aval.txt:1`)
- L-123 e PRINCÍPIO 7b, que exigem cura pela classe e ausência de regressão introduzida. (`app/docs/LEIS.md:146`; `CLAUDE.md:162-179`)

Essas regras não fornecem o predicado do novo recorte. Sua existência permanece [nao verificado].

**Entrega em leitura.** Nenhum arquivo criado, editado ou apagado. Nenhuma escrita em produção. DIFF integral de n1i, suíte e certificação do pouso [nao verificado]. [nao verificado]

## 18/12 23:24 · sessao c79ded248ce7 · - · - · origem=Ronald (tmux)

**Conclusão do desenho.** A classe já recorta escalas que cruzam meia-noite. Col879 pertence à classe, portanto manter o filtro atual de `turno_cruza_meia_noite` deixa passar seu par de 1.287 min, contra teto 780 e envelope 1.560. (`app/ponto/turnos.py:1439-1463`, `app/escala/servico_jornada.py:104-111`, x_3_2, `/dias_que_mudam`).

| Alternativa | Julgamento |
|---|---|
| Recortar novamente a classe | Só seria admissível com atributo causal demonstrado e compatível com o aval 1320. Antecedência, duração arbitrária e ocupação da véspera podem excluir outros pares. Alcance [nao verificado]. |
| Veto por decisão gravada em outro dia | Distinguiria o col879 dos demais 18 no raspado. Em execução, o dia financeiro nasce após o pareamento no motor. Copiar a herança de seis horas viola QUATRO-B. Consultar o motor nesse ponto produz dependência circular. (`app/ponto/motor_calculo_v2.py:501-555,578,2663-2693`, `app/ponto/turnos.py:1178-1204`) |
| Retirar materialização dos pendentes | Preserva a separação da main, mas perde todos os 19 fechamentos recuperados, inclusive os 11 casos de origem. Mantém C9 separado pelo escritor existente. (`app/ponto/turnos.py:1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:22-75`) |

**Minutos.** Se o veto alcançar precisamente a divergência observada, preserva os 18 demais e os 11 de origem, com 1.287 min a menos que a candidata para col879 e zero perda frente à main. No juiz, são 1.227 min de realizado recuperado que deixam de entrar. Retirar o ramo inteiro suprime contribuições candidatas de 11.562,252630 min, sendo 10.275,252630 dos demais 18 e 5.944,738634 dos 11 de origem. Delta financeiro líquido dos demais dias [nao verificado]. (x_3_1, linhas 1–19, x_3_2, `/dias_que_mudam`).

O aval x_1 muda a decisão do x_2 ao determinar preservação do resultado anterior nesse caso e destino ao DP. O limite é esse resultado medido. A classe do aval x_3_3, a proibição de casuísmo e o PRONTO financeiro continuam vigentes. (`app/docs/LEIS.md:146,159`, `CLAUDE.md:162-179`, x_1:1, x_3_3:2-4).

**Ponto mínimo de eventual alteração:** `app/ponto/turnos.py:1518-1542`, antes da materialização, conservando O68b, O95, identidade e carimbo de separado. O predicado que alcança exatamente o caso pela causa, sem segundo juiz, permanece [nao verificado]. A sonda precisa trazer predecessor, sucessor, dia financeiro e decisões vigentes, além de testar o atributo causal nas três competências. Filtro apenas no produtor `turnos_do_colab` deixaria de alcançar os caminhos do próprio motor. (`app/ponto/turnos.py:1992-1995`, `app/ponto/motor_calculo_v2.py:501-555,970-985`).

Nenhuma edição, execução ou medição adicional realizada.

## 18/12 23:23 · sessao 643c9003ac54 · - · - · origem=Ronald (tmux)

### Testes [nao verificado]

O controle `x_5_vermelhos_do_controle.txt` registra seis métodos vermelhos, contabilizando os subcasos separadamente.

- `test_col879_decisao_de_he_pertence_ao_dia_da_jornada` — preservar o caso normativo integral na V3 e escrever o RED de conservação dos valores da main nesta fatia. `app/ponto/tests/test_teto_vira_aviso.py:571–633`, `app/docs/BACKLOG.md:1763`.
- `test_x2_pertenca_dos_pares_seguintes_pela_porta` — conservar identidades, fechos e durações de 870/180. Separar o contrato transitório do pareador e a pertença normativa, que exige 1.050 minutos em D nos três casos com vão de 30 minutos. O controle D+2 permanece. A correção estrutural pertence à autoridade única do dia da jornada. `app/ponto/tests/test_teto_vira_aviso.py:521–569`, `app/docs/BACKLOG.md:2397`, `app/docs/PROMPTS.md:3497`.
- Quatro N9 — transferir intactas as exigências financeiras normativas à bateria pela regra, conservando trabalhadas, intra e HE zero. Os contraexemplos previstos são 120/168, 120/168 nos dois subcasos, 48/0 e 120/708. A transferência dos testes não sana uma regressão que continue reproduzível pela porta. `app/ponto/tests/test_teto_vira_aviso.py:762–826`, `CLAUDE.md:162–170`.
- Conservar N3, N4 e N8, inclusive pendências de 288 minutos, dobra legítima de 432 minutos, C9 por par e idempotência da lavra. `app/ponto/tests/test_teto_vira_aviso.py:688–760`.

### Caso V3

Fixture representativa, conforme `app/ponto/tests/test_teto_vira_aviso.py:584–604`.

- CLT, ciclo/base 12x36, marcos 20:00–05:00, intervalo 01:00–02:00, previsto 480 minutos, HE ativa, piso 0, tetos 60, adicionais declarados zero.
- 16/10 E 19:55, 17/10 S 01:00/E 02:00/S 05:00/E 08:00, 18/10 S 05:27.
- Recusa de 5 minutos em D e autorização de 747 minutos em D+1.
- Ambos os pares pertencem a D pelo vão de 180 minutos. `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:3497`.

| Rubrica | D, gabarito do laudo | D+1 | Autoridade |
|---|---:|---:|---|
| Trabalhadas | 1.767 | 0 | L-085, L-097 |
| Noturnas | 891,428571 | 0 | L-035, L-097 |
| HE50, HE100 e respectivos noturnos | 0 | 0 | L-097 |
| Dobra | 0 | 0 | L-097 |
| Intrajornada indenizada | 0 | 0 | L-031, L-032, base da HE |
| Previsto | 480 | Cadastro do dia | L-110 |

Referências `app/docs/LEIS.md:79–86,117–119,138`, `app/ponto/motor_calculo_v2.py:3053–3094`.

A regra posterior da entrada antecipada determina que os cinco minutos também componham trabalhadas na fixture cruzada, produzindo **1.772 minutos** na V3 pela lei viva. A geometria exata do dado raspado acrescentaria 4,622266 minutos se confirmada a classe cadastral. Convém registrar tanto o gabarito encaminhado ao DP pelo aval quanto a incidência da emenda na bateria V3. `app/docs/CORTES.md:704,715`.

Regime/CCT efetivo, horários das marcas internas reais e incidência da emenda no col879 [nao verificado].

### Mutantes

- `r_sem_l084` — `app/ponto/tests/test_teto_vira_aviso.py:131–154`.
- `sem_excesso` — `app/ponto/tests/test_teto_vira_aviso.py:156–179`.
- M1, absorção indevida de pausa — `app/ponto/tests/test_teto_vira_aviso.py:280–301,635–656`.
- M2, pontas reutilizadas — `app/ponto/tests/test_teto_vira_aviso.py:303–350`.
- M3, declaração dupla — `app/ponto/tests/test_teto_vira_aviso.py:290–301`.

Execução e morte dos mutantes [nao verificado]. Nenhum arquivo alterado.

## 18/12 23:23 · sessao bdb8ca475f8a · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: fechar a exigencia de medicao do LACO | onde: app/docs/CORTES.md:717

## 1. Cabeçalho do selo — verde [nao verificado]

| Linha | Conferência |
|---|---|
| 4 | Verdadeira. Exige título literal único e compara integralmente as duas linhas normativas da seção recortada. `bin/tests/test_copias_por_obra.sh:41-61` |
| 5 | Verdadeira. Reduz sequências de espaços e tabs, aplica `casefold()` e procura as duas substrings. `bin/tests/test_copias_por_obra.sh:41-48` |
| 6 | Verdadeira. As vedações são expressamente lexicais, determinadas pelas expressões regulares. `bin/tests/test_copias_por_obra.sh:31-39` |
| 7 | Verdadeira. O comparador tem o alcance textual declarado. `bin/tests/test_copias_por_obra.sh:41-61` |

Reconferência pelo juiz efetivo em memória:

| Estado | RC |
|---|---:|
| Skill atual | 0 |
| Título literal duplicado | 3 |
| Contraexemplo com ênfase do s5 | 0 |
| H1, cerca de tis, `====` isolado ou `<details>` | 3 |

Fonte: `bin/tests/test_copias_por_obra.sh:25-61`.

Nenhuma promessa excedente nas quatro frases novas. B2 do s5 fechado quanto à fidelidade da garantia declarada. `bin/tests/test_copias_por_obra.sh:4-7`

## 2. Delta s6 — verde [nao verificado]

Hashes Git calculados diretamente sobre os quatro arquivos da cópia:

| Arquivo | Hash | Resultado |
|---|---|---|
| Selo | `beee95e07` | Igual a x_1 e x_3 |
| Skill | `f491fb554` | Igual a x_1 |
| `claude_md_linhas.ref` | `7404ec24d` | Igual a x_1 |
| `claude_md_regras.ref` | `886f53cc2` | Igual a x_1 |

Reverti exclusivamente o comentário **em memória**. O hash resultante foi `b298f6631`, exatamente a base informada em `x_3_delta_s6.patch:2`. Todo o executável e os 20 MORDE permanecem byte a byte iguais à base reconstruída. `bin/tests/test_copias_por_obra.sh:8-168`

O delta fornecido preserva a skill e os dois `.ref`. Comparação independente desses três arquivos com uma cópia física do s5 [nao verificado].

## 3. Decisão do LAÇO

**A redução da promessa do selo é procedente.** O aval exige linha na skill com selo. O comparador literal continua protegendo integralmente a regra avalizada. A redução encontra autorização no MENOS-E-MAIS e no próprio rito do LAÇO. `x_2_aval.txt:1`, `CLAUDE.md:175-179,212-219`

O contraexemplo do título com ênfase está expressamente fora da garantia atual. Nenhum bloqueio por esse contraexemplo. `bin/tests/test_copias_por_obra.sh:7,41-48`

### B1 — BLOQUEIA — condição formal da decisão

O corte posterior determina que toda decisão do LAÇO responda QUANTO AFETA antes de escolher sua saída. A exigência alcança toda decisão, e o corte subsequente também menciona expressamente o LAÇO. `app/docs/CORTES.md:717,724`

**Estado que falha:** x_6 escolhe reduzir escopo e registra a medição exigida como [nao verificado].

A incorporação da frase ao CLAUDE.md aguarda pouso, mas o corte Ronald vale como ordem nos seus limites. A dispensa específica dessa medição para instrumentos [nao verificado]. `CLAUDE.md:207-209`, `app/docs/BACKLOG.md:2944`

Bloqueia a certificação da decisão do LAÇO pelo requisito precedente à escolha e pela dúvida prevista no PRINCIPIO. O delta textual está verde independentemente desse achado. `CLAUDE.md:162-167,212-219` [nao verificado]

### F1 — FILA — autoria

**Estado que falha:** novo despacho de opus construtor seguindo a atribuição original do BACKLOG.

A cláusula pétrea entrega `.claude/` ao Codex nas obras abertas após o corte 0950. Esta obra foi aberta em 13/12. `CLAUDE.md:297-300`, `app/docs/BACKLOG.md:2967`

A instrução de x_6 para o Codex corrigir o selo respeita a porta vigente. A divergência de autoria permanece no registro da obra. `bin/disjuntor.py:4196-4223`

Fila por ser externa à correção textual desta volta. Autoria efetiva [nao verificado]. `CLAUDE.md:168-170`

## 4. Diff inteiro — verde [nao verificado]

| Exigência do aval | Conferência |
|---|---|
| Limpeza no mesmo ato da criação | Skill:75 |
| Preservar as duas cópias mais novas | Skill:75 |
| Limpeza integral no pouso | Skill:75 | [nao verificado]
| Ref anterior em `refs/rescaldo` | Skill:75 |
| Remoção sem `--force` | Skill:75 |
| Seis proibições de remoção | Skill:75 |
| Ressalvas obrigatórias de lease e recusa | Skill:76 |

Skill = `.claude/skills/raias-e-pouso/SKILL.md`.

A linha 76 preserva a lei existente do descarte de cópias recusadas e da perda de lease. `.claude/skills/codex-e-agentes/SKILL.md:44-47`, `bin/codex_pergunta.sh:583,801,1114,1152,1205-1214`

Reconstituí em memória as bases dos três arquivos alterados pelo x_1. Os hashes coincidem com os três hashes anteriores do patch. O diff fornecido preserva todas as frases anteriores, cria somente o selo e mantém `bin/retencao_disco.py` intocado. Comparação direta com a main [nao verificado].

### Referências e leitores

- Referências de linhas recalculadas: **882 linhas, zero faltantes, zero excedentes**. Os três hashes novos correspondem às linhas 74–76 da skill. `bin/tests/claude_md_linhas.ref:321,643,775`, `bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`
- Referência de nomes ordenada, zero nomes faltantes. `bin/tests/claude_md_regras.ref:122`, `bin/tests/test_claude_md_regras_preservadas.sh:55-61,138-150`
- Nenhuma regressão identificada nos leitores inspecionados: `bin/tests/test_instrumento_so_com_efeito.sh:11-31`, `bin/tests/test_agente_no_modelo.sh:357-365,433-440`, `bin/tests/test_segredo_fora_do_argv.sh:34-40`, `bin/tests/test_suite_sh.sh:20-24`, `bin/tests/test_teto_construtores_fonte_unica.sh:47-50`.
- O selo entra pelos runners existentes. `bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`.

## 5. Portões restantes

Selos de host s6, execução dos 20 MORDE, suite integral, registro do LAÇO pelo Code, `APROVA-DIFF`, PROXIMO vivo, primeiro efeito real, GB liberados, df e teto efetivo de cópias [nao verificado]. [nao verificado]

O ato único sobre as cópias existentes continua aguardando `!`. `app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`

A obra exige mão única e opus final com `APROVA-DIFF`. `CLAUDE.md:301-305`

## 18/12 23:22 · sessao 1c4d9ba8b767 · - · - · origem=Ronald (tmux)

**DP e porta da HE**

- A lista **Cadastro x Realidade, assinatura C9**, recebe o retrato dos pares acima do teto. `medir` lê o carimbo do pareador, `lavrar` escreve o `MetricaSnapshot`, e `_teto_do_dia` formata a linha (`app/ponto/services/teto_na_lista.py:61-80,101-108`, `app/escala/services/cadastro_realidade.py:427-442`). O cron chama a lavratura diariamente (`app/config/crons.py:561-562`).
- O C9 conserva o dia do pareador, 17/10, vão de 1.287 min e teto de 780. O gabarito financeiro de 16/10 deve ser comunicado pela **Pauta DP**, cujo escritor único é `app/pautas/services.py:176-213`. A emissão manual existente passa por `app/pautas/views.py:72-90`. A emissão automática por autorização em período exige competência exportada e autorização efetiva (`app/ponto/services/autorizacao_he_periodo.py:291-304`).
- A Gestão de HE soma as pontas efetivamente publicadas pelo espelho e consulta as decisões vigentes pelo dia (`app/ponto/services/he_pendente_lavrado.py:60-74,98-119`, `app/ponto/services/gestao_he.py:69-108`). A sonda mostra 5 min recusados no dia 16 e 27 min com autorização no dia 17. Os 747 min são a foto da decisão do dia 17. Portanto, a pendência de 747 min precisa de encaminhamento humano e reapuração (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`, `app/ponto/services/gestao_he.py:110-129`).
- O cron revisa recusas automáticas quando a pendência medida supera o limite cadastrado. A autorização humana não sofre revogação por essa porta (`app/ponto/portas/he.py:461-469,511-553`, `app/ponto/services/he_pendente_lavrado.py:186-215`). A competência 10 pode precisar de relavração dirigida, pois o escopo regular inclui a atual e a imediatamente anterior se ainda não entregue (`app/ponto/services/he_pendente_lavrado.py:330-347`). Limite cadastrado e valor da pendência reapurada [nao verificado].
- A redecisão cabe à porta existente `app/ponto/portas/he.py:178-250`, chamada pelo POST de `app/ponto/views.py:506-550`. `_gravar` escreve a decisão e sua trilha (`app/ponto/portas/he.py:44-105`).

**Linha proposta para Pauta DP** (`x_1_aval.txt:1`, `x_2_laudo_879.md`, `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`)

> col879 | 16/10/2026 comp 10. Jornada 19:55–05:00, cauda 17/10 08:00–18/10 05:27 (vão 180 min). Recusa 5 min no 16, autorização 747 no 17. Main medida 480 trabalhados, HE 0. Candidata 1767 trabalhados, HE50 120/HE100 627 indevidos. Gabarito L-085/L-097: 1767 trabalhados, 891,428571 noturnos, 480 previstos, HE50/100/noturnas/dobra e intra zero. Reapurar pontas e limite, redecidir no 16 pela Gestão HE e revisar autorização do 17.

A linha é um encaminhamento manual. O montante efetivamente exportado e pago [nao verificado]. Nenhuma escrita efetuada.

## 18/12 23:21 · sessao 39c08ff4d8a2 · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: aviso ao DP e medir alcance | onde: app/folha/views.py:101

## 1. JÁ FAZ?

**Defeito confirmado na cópia.** A competência se perde na chegada à Folha. `app/folha/views.py:88-113`.

| Etapa | Comportamento | Prova |
|---|---|---|
| Fechamento | Conserva 11/2026 com empresa vazia | `app/ponto/views.py:1122-1129` |
| Menu | Produz `?empresa=&mes=11&ano=2026` | `app/templates/ponto/fechamento.html:3-4` |
| JavaScript | Conserva os três parâmetros, pois o valor de Todas no Fechamento é vazio | `app/templates/ponto/fechamento.html:54`, `app/templates/base.html:345-356` |
| Folha | Inicializa mês e ano civis. Só lê a competência recebida se houver empresa selecionada | `app/folha/views.py:100-105` |
| Exportar | Sofre do mesmo defeito pelo mesmo seletor | `app/folha/views.py:122` |

O comportamento está inclusive cristalizado em testes que esperam o mês civil quando a URL contém competência sem empresa. `app/folha/tests/test_fechamento_para_folha.py:178`, `app/folha/tests/test_volta_do_fechamento.py:138`.

A correspondência independente da cópia com o hash informado está [nao verificado]. O aval fornecido confirma o pouso (`x_1_aval.txt:1`). [nao verificado]

## 2. QUANTO AFETA?

- **Quem:** usuários com `ver_folha` que saem do Fechamento pelo menu. O atalho Exportar exige `editar_folha`. `app/ponto/views.py:1118`, `app/folha/views.py:481`, `app/folha/views.py:120`.
- **Prévia sem empresa:** nenhuma. A carga automática exige empresa selecionada e a view devolve resposta vazia quando falta empresa. `app/templates/folha/index.html:97`, `app/folha/views.py:348-357`.
- **TXT sem empresa:** barrado pelo campo obrigatório e pela validação do POST. `app/templates/folha/index.html:95`, `app/folha/views.py:134-145`.
- **Escrita:** possível posteriormente, se o operador escolher uma empresa e gerar o TXT mantendo a competência indevidamente substituída. O servidor poderá aprovar fechamentos e registrar a exportação daquele recorte. `app/folha/views.py:237-247`, `app/folha/views.py:299-303`.

**Medida que falta em produção:**

- Quantidade de travessias Fechamento → Folha/Exportar sem empresa e com competência diferente da civil. [nao verificado]
- Quantidade de colaboradores distintos e dias atingidos por prévias ou exportações da competência trocada. [nao verificado]
- Quantidade de TXT efetivamente gerados nessa condição. [nao verificado]

## 3. CABE NA ORIGEM?

Sim. A menor cura consiste em `_seletores_folha` respeitar mês e ano válidos recebidos quando a empresa estiver ausente, utilizando os sanitizadores existentes e mantendo a inclusão do ano escolhido na lista. `app/folha/views.py:88-113`, `app/core/sanitiza.py:30-35`.

**Juízes novos = 0.** A correção do percurso específico cabe na view compartilhada, sem alteração de `base.html` ou `static/js`. `app/folha/views.py:122`, `app/folha/views.py:491`.

Há uma distinção no Retrato. Nele, Todas vale literalmente `todas`, e o JavaScript compartilhado elimina os três parâmetros. Uma eventual ampliação para esse percurso tocaria `base.html` e exigiria smoke do Ronald nas duas cascas. `app/templates/folha/retrato_folha.html:45`, `app/templates/base.html:352`, `.claude/skills/front-ui/SKILL.md:15`.

### Qual corte vale sem empresa?

| Situação | Regra existente | Prova |
|---|---|---|
| Competência explicitamente escolhida | O mês e ano recebidos definem o recorte | `app/ponto/views.py:1128-1129` |
| Fechamento sem empresa e sem competência | Corte padrão 21 | `app/ponto/janelas.py:48-75` |
| Retrato em Todas | Corte da primeira empresa visível | `app/folha/views_retrato.py:181-184` |
| Apuração de várias empresas | Janela individual de cada empresa | `app/ponto/services/fechamento.py:558-566` |
| Folha sem empresa | Mês civil, pendência declarada | `app/core/juizes.py:837-838` |

### Leis candidatas lidas

- **L-002** responde pela autoridade única, mas não determina o corte de um seletor sem empresa. `app/docs/LEIS.md:60`.
- **L-026 e L-090** determinam a competência pelo corte da empresa, mas não elegem uma empresa de referência quando os cortes divergem. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
- **L-104** autoriza mês civil para holerite e vigência de ausências. Seu escopo não resolve o seletor da Folha. `app/docs/LEIS.md:132`.
- **K8-COMPETENCIA-NAO-E-MES-CIVIL** trata da competência da data do fato para a tranca. `app/docs/CORTES.md:403`.
- **O253** determina a competência corrente da empresa escolhida para o Retrato. Não resolve a ausência de empresa. `app/docs/PROMPTS.md:1170`.

**Contagem de perguntas de lei:** zero para conservar a competência explícita. Uma lacuna para definir o padrão sem empresa quando os cortes divergem. `CLAUDE.md:193-203`.

`lei: Qual referência deve definir a competência inicial da Folha sem empresa e sem competência explícita?` Exemplo reproduzível de duas respostas possíveis com cortes 21 e 26 em 25/09. `app/ponto/tests/test_k8_tela_abre_na_competencia.py:11-14`.

## 4. DECISÃO

**AVISO.** Defeito comprovado, alcance ainda sem medida. A abertura de obra dependerá da contagem exigida pela ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

Aviso operacional ao DP: ao sair de Todas as empresas para Folha/Exportar, conferir mês e ano após escolher a empresa, antes de gerar o TXT. `app/folha/views.py:100-105`, `app/templates/folha/index.html:95-135`.

## 18/12 23:21 · sessao 47bee7b5a3bb · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED-CERTO, inteira e nove mutantes | onde: app/ponto/services/fechamento.py:2019

## Entrega

- `app/ponto/services/fechamento.py:2019` — `invalidar_previsto` seleciona os mensais livres pela guarda existente e executa dentro de savepoint próprio.
- `app/ponto/services/fechamento.py:2073` — `invalidar_fechamento` consulta a mesma guarda dentro do savepoint de cada competência, inclusive em `somente_leitura`.
- `app/ponto/services/fechamento.py:1867` — a consulta por `colaborador_ids` resolve a Empresa gravada e alcança o K6.
- `app/ponto/services/fechamento.py:2022` e `:2053` — documentado o limite de atomicidade com a primeira entrega do TXT.
- `app/ponto/tests/test_previsto_zerado_sem_guarda.py:31` — 13 testes novos com relógio fixo.

Diff restrito aos dois arquivos autorizados. Sintaxe conferida e nove patches de mutação conferidos com `git apply --check`.

## REDs esperados na base

Classificação por leitura do código. Execução dos testes [nao verificado]. [nao verificado]

| Caso | Resultado esperado na base e motivo | Teste | [nao verificado]
|---|---|---|
| Edição real de vínculo | Vermelho. Altera linha e hash da 09 guardada. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99` |
| Derivado guardado | Vermelho. Invalida a linha protegida. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:122` |
| Outra Empresa sem TXT | Vermelho no controle da Empresa guardada. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128` |
| Exportada fora da chave | Vermelho. Alcança também setembro guardado. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145` |
| Revogação | Vermelho antes da revogação. Após revogar, ambos devem escrever. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158` |
| Chave movida | Vermelho. Outubro é invalidado indevidamente. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:175` |
| Sonda READ ONLY | Vermelho. Conta duas competências em vez de uma. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:185` |
| Transferência | Vermelho. Escreve na Empresa de destino guardada. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:212` |
| SQL na seleção do previsto | Vermelho. A seleção ainda inexiste na base. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229` |
| SQL no K6 do previsto | Vermelho. O K6 ainda não é consultado. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:246` |
| SQL no K6 do derivado | Vermelho. O K6 ainda não é consultado. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:268` |
| SQL na segunda competência | Controle esperado verde. Exercita o savepoint preexistente. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:287` |
| Resposta do app livre | Controle esperado verde. Mede a invalidação antes do commit e confere o derivado caso relavrado. | `app/ponto/tests/test_previsto_zerado_sem_guarda.py:307` |

## Mutantes

Cada bloco é um patch independente contra a entrega. Aplicabilidade conferida. Morte efetiva dos mutantes [nao verificado].

### M1 — Retirar o veto do previsto

Deve morrer em `test_edicao_real_de_vinculo_preserva_linha_e_hash_09_guardada`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2026,6 +2026,5 @@
     with transaction.atomic():
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
-        livres = [pk for pk, mes, ano in linhas.values_list('pk', 'mes', 'ano')
-                  if not empresas_com_competencia_guardada(mes, ano, colaborador_ids=[colaborador_id])]
+        livres = [pk for pk, mes, ano in linhas.values_list('pk', 'mes', 'ano')]
         # `auto_now` nao dispara em `update()`; invalidar previsto MUDA o registro.
         return linhas.filter(pk__in=livres).update(previsto_em=None, atualizado_em=timezone.now())
```

### M2 — Retirar o veto do derivado

Deve morrer em `test_derivado_guardado_preserva_toda_a_linha`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:122`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2071,6 +2071,4 @@
         for _m, _a in comps:
             with _tx_inv.atomic():
-                if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
-                    continue
                 linhas = FechamentoMensal.objects.filter(
                     colaborador_id=colaborador.pk, mes=_m, ano=_a, derivado_em__isnull=False)
```

### M3 — Proteger toda chave independentemente do K6

Deve morrer em `test_outra_empresa_sem_txt_na_mesma_chave_invalida_ambos`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2027,5 +2027,5 @@
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
         livres = [pk for pk, mes, ano in linhas.values_list('pk', 'mes', 'ano')
-                  if not empresas_com_competencia_guardada(mes, ano, colaborador_ids=[colaborador_id])]
+                  if (mes, ano) not in GUARDA_COMPETENCIA]
         # `auto_now` nao dispara em `update()`; invalidar previsto MUDA o registro.
         return linhas.filter(pk__in=livres).update(previsto_em=None, atualizado_em=timezone.now())
@@ -2071,5 +2071,5 @@
         for _m, _a in comps:
             with _tx_inv.atomic():
-                if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
+                if (_m, _a) in GUARDA_COMPETENCIA:
                     continue
                 linhas = FechamentoMensal.objects.filter(
```

### M4 — Proteger toda exportada independentemente da chave

Deve morrer em `test_exportada_fora_da_chave_invalida_ambos`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2027,5 +2027,5 @@
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
         livres = [pk for pk, mes, ano in linhas.values_list('pk', 'mes', 'ano')
-                  if not empresas_com_competencia_guardada(mes, ano, colaborador_ids=[colaborador_id])]
+                  if not empresas_exportadas_no_escopo(mes, ano, colaborador_ids=[colaborador_id])]
         # `auto_now` nao dispara em `update()`; invalidar previsto MUDA o registro.
         return linhas.filter(pk__in=livres).update(previsto_em=None, atualizado_em=timezone.now())
@@ -2071,5 +2071,5 @@
         for _m, _a in comps:
             with _tx_inv.atomic():
-                if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
+                if empresas_exportadas_no_escopo(_m, _a, colaborador_ids=[colaborador.pk]):
                     continue
                 linhas = FechamentoMensal.objects.filter(
```

### M5 — Considerar TXT revogado vigente

Deve morrer em `test_revogado_sem_substituto_libera_ambos_sem_ressuscitar_antigo`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -701,5 +701,5 @@
         empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])))
         if exportacoes is None else list(exportacoes))
-    vig = _vig[0] if _vig and _vig[0].invalidada_em is None else None
+    vig = _vig[0] if _vig else None
     if registro:
         return vig
```

### M6 — Usar a Empresa antiga da instância

Deve morrer em `test_empresa_gravada_apos_transferencia_decide_a_guarda`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:212`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2071,5 +2071,5 @@
         for _m, _a in comps:
             with _tx_inv.atomic():
-                if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
+                if empresas_com_competencia_guardada(_m, _a, empresa_id=colaborador.empresa_id):
                     continue
                 linhas = FechamentoMensal.objects.filter(
```

### M7 — Suprimir a invalidação livre

Deve morrer nos testes de Empresa livre e resposta do app, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128` e `:307`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2029,5 +2029,5 @@
                   if not empresas_com_competencia_guardada(mes, ano, colaborador_ids=[colaborador_id])]
         # `auto_now` nao dispara em `update()`; invalidar previsto MUDA o registro.
-        return linhas.filter(pk__in=livres).update(previsto_em=None, atualizado_em=timezone.now())
+        return linhas.filter(pk__in=livres).count()
 
 
@@ -2079,5 +2079,5 @@
                 else:
                     # `auto_now` não dispara em update. Invalidar também atualiza o carimbo de toque.
-                    n += linhas.update(derivado_em=None, atualizado_em=timezone.now())
+                    n += linhas.count()
         if somente_leitura:
             return n
```

### M8 — Alterar o toque da linha protegida

Deve morrer nas comparações da linha inteira, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99` e `:122`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2029,4 +2029,5 @@
                   if not empresas_com_competencia_guardada(mes, ano, colaborador_ids=[colaborador_id])]
         # `auto_now` nao dispara em `update()`; invalidar previsto MUDA o registro.
+        linhas.exclude(pk__in=livres).update(atualizado_em=timezone.now())
         return linhas.filter(pk__in=livres).update(previsto_em=None, atualizado_em=timezone.now())
 
@@ -2072,4 +2073,8 @@
             with _tx_inv.atomic():
                 if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
+                    if not somente_leitura:
+                        FechamentoMensal.objects.filter(
+                            colaborador_id=colaborador.pk, mes=_m, ano=_a, derivado_em__isnull=False
+                        ).update(atualizado_em=timezone.now())
                     continue
                 linhas = FechamentoMensal.objects.filter(
```

### M9 — Retirar os savepoints que protegem o ato do chamador

Deve morrer nos testes de falha SQL, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229`, `:246`, `:268` e `:287`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2024,5 +2024,5 @@
     from django.db import transaction
     from ponto.models import FechamentoMensal
-    with transaction.atomic():
+    with transaction.atomic(savepoint=False):
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
         livres = [pk for pk, mes, ano in linhas.values_list('pk', 'mes', 'ano')
@@ -2070,5 +2070,5 @@
             comps = competencias_do_fato(colaborador, quando, ate)   # le a empresa do banco: dentro do savepoint
         for _m, _a in comps:
-            with _tx_inv.atomic():
+            with _tx_inv.atomic(savepoint=False):
                 if empresas_com_competencia_guardada(_m, _a, colaborador_ids=[colaborador.pk]):
                     continue
```

## Pendências de verificação

- RED efetivo na base, testes da entrega, inteira e morte dos nove mutantes [nao verificado]. [nao verificado]
- A execução com PostgreSQL cabe ao Code, conforme a restrição de acesso a banco do brief.
- Condição de pouso concorrente pendente da decisão do Ronald. `app/ponto/services/fechamento.py:2022`.
- Nenhum commit realizado. Nenhum bytecode encontrado na conferência final. [nao verificado]

**LEI-AKITA** — origem `app/ponto/services/fechamento.py:2019` e `:2034`, testemunha K6 + GUARDA_COMPETENCIA, RED em `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99`, censo fechado conforme brief, juízes novos = 0, padrão escritor único.

Perguntas de lei = 0.

## 18/12 23:20 · sessao 033faa93b1fb · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o RED, mutante e suite | onde: app/folha/tests/test_dono_cadastral_do_dia.py:283

```diff
-                    def pode_abrir(tela):
+                    def pode_abrir(tela, usuario=usuario, abre=abre):
```

Conferido por leitura. Os cinco casos, seus valores esperados e todas as asserções permanecem idênticos (app/folha/tests/test_dono_cadastral_do_dia.py:276-300). Somente esse arquivo foi alterado.

**RED e mutante:** remover os dois argumentos padrão deve restaurar os três B023 detectados pelo contrato existente (app/core/tests/test_contract_esmeril.py:22-24). Execução do Ruff e da suite [nao verificado]. Nenhum teste Django executado.

LEI-AKITA: origem=app/folha/tests/test_dono_cadastral_do_dia.py:283, testemunha=ruff.toml:5, RED=core.tests.test_contract_esmeril, quem-mais-le=nenhum, juizes novos=0, padrao=juiz unico

## 18/12 23:20 · sessao 66d30709915d · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: corrigir o mutante freio-religado-agent e conferir o selo | onde: bin/tests/test_disjuntor.sh:2699

**B5 — Fora do N:** a skill ainda determina ESCADA exclusivamente pela palavra. Corrigir depois da LIMPEZA-3-ORIGEM e antes do pouso. `.claude/skills/paradas-e-avais/SKILL.md:14`, `app/docs/BACKLOG.md:2967`.

## 1. B12 — Referência órfã no mutante. Bloqueia

A c6 retirou `agora` da assinatura de `b4_decide`, mas deixou o mutante `freio-religado-agent` executando `ler_cota(agora, raiz)`. O nome ficou indefinido. `bin/disjuntor.py:2974-2980`, `bin/tests/test_disjuntor.sh:2697-2699`.

**Estado que falha:** cota de 97%, sem palavra ESCADA. O mutante provoca `NameError` antes de conseguir aplicar o freio gradual. O PreToolUse registra FALHA, que basta para `_passa` reprovar o caso. `bin/disjuntor.py:4521-4541`, `bin/tests/test_disjuntor.sh:139-142`, `:1165-1167`.

O executor aceita essa queda como morte do mutante. Assim, perdeu-se a prova comportamental de que o selo detecta o freio gradual religado. `bin/tests/test_disjuntor.sh:2684-2688`.

**Destino:** bloqueia por regressão da c6 no selo obrigatório. Cura mínima: fornecer um relógio válido ao mutante. `CLAUDE.md:163-168`, `:172-174`. Execução do mutante [nao verificado].

## 2. B11 — Curado nos chamadores

| Chamador | Conferência |
|---|---|
| PreToolUse | `bin/disjuntor.py:4455` |
| Concorrência | `bin/tests/test_disjuntor.sh:791` |
| Instante do disparo | `bin/tests/test_disjuntor.sh:885` |
| Falha de gravação | `bin/tests/test_disjuntor.sh:955` |
| Rearme por ilegibilidade | `bin/tests/test_disjuntor.sh:1000` |
| Estado sem disparo | `bin/tests/test_disjuntor.sh:1035` |
| Leitura única | `bin/tests/test_disjuntor.sh:1057` |

O censo por `rg` encontrou os sete chamadores previstos. A cadeia `_pretool` continua utilizando `agora` para polling, B1, B3 e Codex. `bin/disjuntor.py:4375-4455`.

O parâmetro `agora` de `b4_stop` permanece por decisão expressa de escopo. O `prompt` de `b4_decide` já era inutilizado na base. `bin/disjuntor.py:2974`, `:3000-3017`, `bin/hook_stop_fila1.py:1700`, `x_8_brief_c6.md:22`, `x_1_diff.patch` (hunk `-2905`).

A referência órfã nova encontrada está no mutante B12. `bin/tests/test_disjuntor.sh:2699`.

## 3. Instantes dos casos do selo

| Caso | Instantes preservados em `b4_stop` |
|---|---|
| Desarme sem gravar | T, T+1, T+2, T+3. `bin/tests/test_disjuntor.sh:951-977` |
| Rearme por ilegibilidade | T, T+1, T+2, T+3, T+4. `bin/tests/test_disjuntor.sh:996-1022` |
| Concorrência | T, T+1, T+2. `bin/tests/test_disjuntor.sh:791-832` |
| Identidade do disparo | Sequência T0–T4 e respectivas asserções. `bin/tests/test_disjuntor.sh:869-897` |

Os dois auxiliares `no_instante` continuam injetando `D.time.time`. Todos os argumentos temporais anteriormente entregues ao Stop foram preservados. Nenhuma dessas asserções ficou mais frouxa. `bin/tests/test_disjuntor.sh:951-977`, `:996-1022`.

## 4. Diff inteiro contra o aval

| Exigência | Veredito estático |
|---|---|
| 98% inclusivo e palavra prioritária | Conforme. `bin/disjuntor.py:162`, `:2917-2927` |
| Abaixo de 98% e ilegibilidade | Desarma pela transição comum. `bin/disjuntor.py:2947-2958` |
| AVISO pela mesma medida | Conforme. `bin/disjuntor.py:2938-2945`, `:2983-2990` |
| Leitor e escritor únicos da cota | Preservados. `bin/disjuntor.py:2820-2839`, `bin/statusline_cota.py:45-54` |
| Codex sem freio de cota | Preservado. `bin/disjuntor.py:3144-3160` |
| Disparo e proteção DIFF/apply | Preservados. `bin/disjuntor.py:3004-3015` |
| Estado e relógio | Uma posse, observação sob trava, remoção seletiva. `bin/disjuntor.py:384-419`, `:2938-2958` |
| B1–B3 | Lógica decisória preservada. `bin/disjuntor.py:4409-4455`, `bin/tests/test_disjuntor.sh:1578-1592` |
| Hook Stop | Mesma interpretação de `libera`, `lembrete` e `siga`. `bin/hook_stop_fila1.py:1875-1883` |
| ESTADO e trilha | Leitor e escritor preservados. `bin/disjuntor.py:222-236`, `:4659`, `bin/gerar_estado.py:279-280` |
| Isolamento do selo do Stop | RC e decisão na trilha temporária exigidos. `bin/tests/test_hook_stop_vivo.sh:41-81` |

B7 permanece como limite anteriormente aceito. Uma falha de persistência pode conservar a autorização antiga no disco. `bin/disjuntor.py:2933`, `:2962-2971`, `x_6_laudo_c5.md`.

O caminho funcional conferido atende à matriz, ressalvados B7 e os saldos abaixo. A entrega obrigatória do selo permanece bloqueada por B12. `CLAUDE.md:165-174`.

## 5. Fila consolidada

| Achado | Estado que falha | Destino |
|---|---|---|
| F1 | AST admite leitor indireto. `bin/tests/test_disjuntor.sh:1192-1202` | Fila |
| F2 | 97,9% aparece como 98% no ESTADO e status line. `bin/disjuntor.py:4896`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano recusado pelo escritor. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação conservam disparo antigo. `bin/disjuntor.py:2947-2958` | Fila |
| F5 | Execução direta do selo pode produzir bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Esperas concorrentes sensíveis à carga. `bin/disjuntor.py:382-389`, `bin/tests/test_disjuntor.sh:865-891` | Fila |
| F7 | Corrida entre conferir a base e executar o checador do RELATO. `bin/tests/test_hook_stop_vivo.sh:47-62` | Fila |
| F8 | Instrumentação do B3 admite acessos indiretos ao estado. `bin/tests/test_disjuntor.sh:1546-1559` | Fila |

Classificação conforme `CLAUDE.md:162-174`. Ocorrências efetivas desses saldos [nao verificado].

**Veredito:** B11 curado. B12 bloqueia. O verde alegado pelo construtor e os 365 jobs permanecem [nao verificado]. Pouso condicionado também a B5, pré-requisitos, selo integral, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Produção e resultados dos selos [nao verificado].

## 18/12 23:18 · sessao 1ed59820cc03 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir diff, RED e suite | onde: bin/tests/test_copias_por_obra.sh:4

Relatório gravado em [r.md](/tmp/tmp.Se5G3qYxfE/r.md).

## Diff

```diff
--- a/bin/tests/test_copias_por_obra.sh
+++ b/bin/tests/test_copias_por_obra.sh
@@ -4 +4,4 @@
-# Garante a secao literal, visivel e sem titulo acima, com nome e identidade unicos na skill. Nao julga o sentido de outra prosa.
+# Garante o titulo literal unico e as duas linhas normativas da secao recortada pelo juiz.
+# A unicidade textual usa as substrings de nome e identidade, normalizando espacos, tabs e caixa.
+# Aplica as vedacoes lexicais de marcacao e H1 do juiz.
+# Fora da garantia: equivalencia visual ou semantica de titulos Markdown, sentido da prosa de outras secoes e execucao da limpeza.
```

## Conferência das quatro frases

Referências às linhas após a edição.

| Frase | Conferência no juiz |
|---|---|
| 4 | Título literal único, recorte e comparação das duas linhas normativas. `bin/tests/test_copias_por_obra.sh:25-29,41-61` |
| 5 | Normalização de espaços, tabs e caixa, seguida da busca das duas substrings. `bin/tests/test_copias_por_obra.sh:41-51` |
| 6 | Vedações lexicais de marcação e H1. `bin/tests/test_copias_por_obra.sh:31-39` |
| 7 | Os limites declarados correspondem ao alcance das operações textuais do juiz e dos mutantes. `bin/tests/test_copias_por_obra.sh:30-61,65-168` |

D1 cumprida integralmente. D2 conferida byte a byte contra a base, preservando juiz, 20 MORDE, skill e ambos os `.ref`. `bin/tests/test_copias_por_obra.sh:4-168`, `.claude/skills/raias-e-pouso/SKILL.md:74-76`, `bin/tests/claude_md_regras.ref:1`, `bin/tests/claude_md_linhas.ref:1`.

## RED

Execução isolada do selo retornou **rc 0, com 20 MORDE vermelhos**. `bin/tests/test_copias_por_obra.sh:70-84,167-168`.

| MORDE | Mutantes executados |
|---|---|
| 1–3 | Seção apagada, limite 3, pouso apagado. `bin/tests/test_copias_por_obra.sh:86-94` |
| 4–7 | Comentário HTML, frase contrária, ref apagada, proibição de cópia suja apagada. `bin/tests/test_copias_por_obra.sh:95-116` |
| 8 | Duplicata literal. `bin/tests/test_copias_por_obra.sh:117-129` |
| 9–15 | Pre, details, cercas de crases e tis, comentário HTML, H1 ATX e H1 sublinhado. `bin/tests/test_copias_por_obra.sh:131-155` |
| 16 | Proibição com LEASE_PERDIDA apagada. `bin/tests/test_copias_por_obra.sh:157-159` |
| 17–20 | Duplicatas com dois espaços, tab, sublinhado e limite divergente. `bin/tests/test_copias_por_obra.sh:161-165` |

Leitores conferidos em `bin/regua.sh:138-145` e `bin/suite_impacto_host.sh:18-48`.

Suite integral, certificação do Code, APROVA-DIFF do opus e efeito em produção [nao verificado]. [nao verificado]

## 18/12 23:18 · sessao b5982bbc54e2 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: reduzir o escopo do pouso A e reconstruir sobre x_6/x_7 | onde: bin/pista_roda.sh:147

## 1. Julgamento dos sete bloqueios da c5

Conferi os caminhos na cópia. Os três arquivos têm 1.894 linhas. A identidade Git da cópia e a execução independente dos selos e dos mutantes estão [nao verificado].

| Bloqueio | Julgamento | Classificação |
|---|---|---|
| B1 — ordenação concorrente com arquivamento | **Real.** A lista de candidatos sai da exclusão e posteriormente é ordenada. Se uma pasta desapareceu, `ordem()` pode chegar ao `stat()` inexistente. | Regressão da c5. `bin/pista_roda.sh:139-153`, `bin/pista.sh:143-160,443-469`. |
| B2 — criação definitivamente recusada | **Real.** Uma falha anterior ao envio pode deixar `rpc=create`. A recuperação exige evidência do nascimento de um container que jamais nascerá. | Regressão. O executor atual recolhe o retorno do `docker run` e prossegue para o recibo. `bin/pista_roda.sh:90-110`, `bin/pista.sh:350-353`, `x_7_roda_atual.sh:58-73`. |
| B3 — infraestrutura convertida em cancelamento | **Real.** A segunda consulta a `nproc` pode matar o executor antes da admissão. A recuperação publica 130 pela ausência de `inicio`. | Regressão introduzida pela admissão nova. `bin/pista_roda.sh:136-137,197-205`, `bin/pista.sh:179-186,382-384`. |
| B4 — perda do log cancelado | **Real.** O caminho de interrupção confirmada pula `coleta()` e remove o container. | Regressão. O executor atual captura stdout e stderr diretamente no arquivo. `bin/pista.sh:361-390,578-599`, `x_7_roda_atual.sh:58-64`. |
| B5 — prune omitido na retomada | **Real.** Diretório ausente encerra `limpa_copia()` antes do prune. | A falha de prune já podia passar despercebida no predecessor. A promessa de limpeza recuperável da c5 introduziu uma garantia descumprida. `bin/pista.sh:254-274,393-399`, `x_7_roda_atual.sh:71-73`. |
| B6 — barreira de instalação | **Procedente.** O predecessor pode estar suspenso antes de publicar a pasta e lançar o executor depois da troca. | Obrigação operacional de qualquer instalação segura. `x_6_servidor_atual.sh:24-27`, `bin/pista.sh:692-705`. A barreira efetiva nas pistas está [nao verificado]. |
| B7 — cobertura perdida | **Procedente como lacuna de prova.** `docker_lento` cobre criação lenta com executor vivo. Os testes de criação tardia e suspensão anterior ao start cobrem intercalamentos diferentes do start inconclusivo. | Garantia do desenho c5 insuficientemente provada. `bin/tests/test_pista_admissao.sh:440-460,718-745,777-814`. O efeito tardio do daemon real está [nao verificado]. |

**Conclusão:** quatro bloqueios são regressões diretamente introduzidas pelo desenho novo. Os outros três envolvem limpeza, instalação e suficiência do selo. O PRINCIPIO obriga a resolver essas pendências antes de pousar a c5 com seu contrato atual. `CLAUDE.md:163-174`.

## 2. O menor escopo que cumpre o aval literal

O corte é identificado em `app/docs/LEIS.md:557`. Seu conteúdo literal foi fornecido em `x_5_avais.txt:1-2` e `x_10_backlog.txt:1`.

| Decisão de x_4 | O que o aval exige | Escolha técnica |
|---|---|---|
| 1 | Admissão pela soma dos pesos e certificação em 8. | Persistência do peso. |
| 2 | Admissão correta. | FIFO, preservando a disciplina de fila existente em `x_7_roda_atual.sh:10-24`. |
| 3 | Impedir excesso de peso. | Exclusão indivisível e tratamento de reservas inconclusivas. |
| 4 | Duas pistas funcionando com a versão do repositório. | Procedimento de troca, fechamento e volta. |
| 5 | Retenção do histórico que prejudica o estado. | Limite de 200, arquivamento e consulta histórica. |
| 6 | Solucionar o custo das consultas. | Eliminar subprocessos por entrada histórica. |
| 7–10 | Preservar o instrumento e suas portas. | Gramática, campos adicionais, identidade exclusiva e manutenção da credencial no host. |
| 11 | Medição de duas horas antes e depois, por pista. | Procedimento de verificação e desligamento. |
| 12 | Versionar o servidor que possui o verbo `cancela`. | Redesenho completo do cancelamento, recuperação, SQL e auditoria. |

Fontes das decisões `x_4_pedido.md:20-31`. Fontes das obrigações `x_5_avais.txt:1-2`, `x_10_backlog.txt:1`.

### O contrato do cancela

**É de pouso próprio.** O contrato original assim determina expressamente, inclusive atribuindo a construção ao Ronald no srv-glpi. `app/docs/RELATO-ARQUIVO.md:45752`, `x_11_contrato_cancela.txt:1`.

A decisão 12 de x_4 incorporou esse trabalho e ainda acrescentou garantias de coordenação entre lançamento, cancelamento e recuperação. `x_4_pedido.md:31`.

Neste pouso, a interação do `cancela` com a reserva precisa ser correta, porque o servidor atual grava rc 130 antes de confirmar a saída do container. Usar esse rc como sinal de liberação de peso introduziria excesso de admissão. `x_6_servidor_atual.sh:47-54`, `CLAUDE.md:24-29`. [nao verificado]

A entrega integral do PISTA-PESO continua incluindo NOC, vercodex e as medidas operacionais. A adaptação da estimativa do cliente é necessária para que ele aproveite a capacidade ponderada, pois atualmente calcula duas vagas e divide a espera por dois. `x_5_avais.txt:1`, `bin/suite.sh:501-547`.

## 3. Comparação dos desenhos

| Critério | Remendo sobre x_6/x_7 | Prosseguir na c5 |
|---|---|---|
| Código de produção | Base de 129 linhas fornecida. Meta estimada de 230–350 linhas [nao verificado]. | 929 linhas, distribuídas em `bin/pista.sh:1-720` e `bin/pista_roda.sh:1-209`. |
| Selo | Meta estimada de 200–350 linhas [nao verificado]. | 965 linhas em `bin/tests/test_pista_admissao.sh:1-965`. |
| Admissão | Uma exclusão, peso, ordem e reserva persistidos. | Exclusão e índice de ativos já implementados. `bin/pista.sh:103-140,424-435`. |
| Execução | `docker run` anexado, log direto e preparação atual. | `create`, `start`, chamadas auxiliares, reconciliação e coleta posterior. `bin/pista_roda.sh:90-125,154-173`. |
| Histórico | `runs` limitado a ativos e terminados recentes. Migração inicial durante manutenção. | `runs`, `runs_antigos`, índice e arquivamento em lotes. `bin/pista.sh:103-140,443-469`. |
| Falha inconclusiva | Reserva conservada, diagnóstico explícito e reconciliação administrativa. | Recuperação automática parcial, com estados que podem conservar a reserva indefinidamente. `bin/pista.sh:350-353,372-374,408-421`. |

### Estados novos necessários no remendo

Proponho quatro informações persistidas ou reaproveitadas:

1. `peso`, gravado pelo `pede`.
2. `ordem`, estabelecida na publicação sob exclusão.
3. `dono`, com identidade estável do executor.
4. `inicio` como reserva existente até o término confirmado, com um marcador simples de pedido de cancelamento quando necessário.

Os mecanismos correspondentes já podem ser extraídos de `bin/pista.sh:82-91,143-160,424-435,489-524`. A suficiência da implementação menor ainda está [nao verificado].

A c5 acrescenta também `.ativos`, `.ordem`, `.pedido`, `rpc`, `cancelando` com fases distintas e `.fechada`, além de exclusões por operação, autorização, índice e arquivo. `bin/pista.sh:25-33,103-140,350-377,489-524,644-705`, `bin/pista_roda.sh:90-121`.

### Quais bloqueios desaparecem com o recorte?

| Bloqueio | Efeito esperado |
|---|---|
| B1 | Desaparece o intercalamento específico se a decisão FIFO inteira permanecer sob a exclusão curta. `bin/pista_roda.sh:139-153`. |
| B2 | Desaparece a dependência da marca `rpc=create`. A incerteza de um `docker run` continua exigindo reserva conservada. `bin/pista_roda.sh:90-110`, `x_7_roda_atual.sh:58-64`. |
| B3 | Exige tratamento explícito de falha de capacidade após aceite. `bin/pista_roda.sh:136-137`. |
| B4 | Desaparece a perda introduzida pela coleta posterior, preservando a captura direta. `x_7_roda_atual.sh:58-64`. |
| B5 | Desaparece a retomada automática que pula o prune. O retorno da limpeza precisa ser conferido e eventual falha informada. `bin/pista.sh:254-274`, `x_7_roda_atual.sh:71-73`. |
| B6 | Continua obrigatório. `x_6_servidor_atual.sh:24-27`. |
| B7 | Permanece a prova de consultas rápidas diante de abandonados. O intercalamento específico de `create/start` sai com esse mecanismo. `bin/tests/test_pista_admissao.sh:440-460,777-814`. |

### Limite decisivo do remendo

Simplesmente trocar as duas travas antigas por uma soma de pesos seria insuficiente. O `cancela` atual publica rc antes do encerramento, e a morte de um processo pode liberar sua trava enquanto o Docker continua executando. `x_6_servidor_atual.sh:51-54`, `x_7_roda_atual.sh:25-35,58-73`.

A solução menor precisa conservar a reserva quando houver possibilidade de execução. A garantia de liberação automática para toda falha de daemon fica como trabalho adicional, desde que a pista permaneça segura, o impedimento seja visível e haja procedimento administrativo comprovado. `CLAUDE.md:24-29,163-180`.

## 4. Instalação e volta

**Parar os pedidos da sessão e esperar `estado` mostrar a pista vazia é insuficiente.** Um `pede` antigo suspenso antes do `mkdir` ainda pode publicar um job. `x_6_servidor_atual.sh:24-27`.

### Quem mais produz pedidos

| Produtor | Evidência |
|---|---|
| Sessão e raias, inclusive chamada SSH direta | `app/docs/BACKLOG.md:2662-2663`. |
| `suite.sh`, incluindo tentativa na segunda pista | `bin/suite.sh:636-669`. |
| Voltas intermediárias, inteiras de pre-opus e pouso | `bin/volta_intermediaria.sh:71-78`. |
| **ACORDA**, independentemente de despacho novo da sessão | `bin/acorda.py:57-78,85-105,195-245`. |
| Cliente lançado pelo ACORDA | `bin/suite.sh:417-429`, `bin/tests/test_acorda.sh:409-424`. |

A inteira noturna do mapa também executa `manage.py test` diretamente. Seu agendamento e sua concorrência efetiva com os jobs da pista estão [nao verificado]. `bin/suite_impacto_mapa.py:2,476-481`.

### Procedimento proposto

Uma pista por vez, com janela administrativa de indisponibilidade e troca do par completo:

1. Guardar as versões anteriores, seus hashes e a medida de base. `x_5_avais.txt:1-2`, `x_4_pedido.md:23`.
2. Pausar o ACORDA pela porta existente, que usa `lanca.lock` e geração, além de suspender os despachos manuais. `bin/pausar.sh:34-42,74-91`, `bin/suite.sh:417-429`.
3. Impedir novas entradas no servidor, abrangendo sessões SSH existentes capazes de abrir novos canais e eventuais produtores locais. Deixar concluir os produtores já admitidos. A configuração administrativa disponível está [nao verificado].
4. Comprovar que a população de produtores antigos e seus descendentes chegou a zero sob essa barreira. Conferir também containers e pedidos sem rc. Um processo destacado por `setsid` merece atenção expressa. `x_6_servidor_atual.sh:25-27`, `x_7_roda_atual.sh:38-73`.
5. Com a entrada ainda fechada, migrar o histórico, instalar os dois arquivos, conferir os hashes e testar a porta. Reabrir somente depois da conferência do par. `x_4_pedido.md:23`, `CLAUDE.md:163-174`.

A barreira pode aproveitar uma unidade administrativa que contenha integralmente os produtores e descendentes. Sua existência nas pistas está [nao verificado]. Sem essa contenção, uma manutenção com reinicialização controlada e entrada desabilitada até a conferência do par oferece uma fronteira entre gerações de processos. Disponibilidade e adequação desse procedimento aos hosts estão [nao verificado].

**Volta:** fechar pela mesma barreira, drenar, devolver o histórico arquivado com verificação prévia de colisões, restaurar ambos os arquivos, conferir hashes e recibos e reabrir. Se o cliente ponderado já estiver publicado, voltar e certificar primeiro o cliente. `x_4_pedido.md:23,30`. [nao verificado]

## 5. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO, LEI-AKITA 1, 7 e 9, MENOS-E-MAIS: opção 2, reduzir o escopo técnico do pouso A | contestável.** `CLAUDE.md:10-11,26-32,163-180`. [nao verificado]

Razões:

- A origem do problema comprovado é a admissão por duas vagas fixas, agravada pela varredura do histórico. O dado recebido informa 16 trabalhadores em dez núcleos e consultas de estado de 32 e 13 segundos. `x_7_roda_atual.sh:10-35`, `x_6_servidor_atual.sh:34-40`, `x_5_avais.txt:1-2`.
- A sucessão de 4, 5 e 7 bloqueios, conforme os laudos fornecidos, decorre em parte das novas responsabilidades sobre o ciclo de vida do Docker. A c5 introduziu chamadas e fases adicionais que abriram os caminhos B1–B4. `bin/pista_roda.sh:90-153`, `bin/pista.sh:339-399`.
- O contrato do `cancela` possui fronteira própria. A extensão da decisão 12 é uma decisão técnica revisável pela PARADA 5. `app/docs/RELATO-ARQUIVO.md:45752`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

O gatilho literal do LAÇO por arquivo repetido entre c4 e c5 não ocorreu, conforme os laudos fornecidos. A outra condição, repetição de testes vermelhos na inteira, está [nao verificado]. `CLAUDE.md:212-219`. [nao verificado]

A medida adicional exigida pelo corte LACO-MEDE-IMPACTO deve ser considerada. Impacto em colaboradores e minutos por competência, frequência dos bloqueios e produtividade das pistas estão [nao verificado]. A medida pertinente ao instrumento foi determinada diretamente pelo Ronald. `app/docs/CORTES.md:717`, `x_5_avais.txt:1`.

### Saldo para o BACKLOG

| Saldo | Dono proposto |
|---|---|
| Contrato integral do `cancela`: bancos exclusivos, término confirmado, auditoria e prevenção de nascimento posterior. | Ronald, conforme `app/docs/RELATO-ARQUIVO.md:45752`. |
| Recuperação automática de operações Docker inconclusivas, incluindo término real após morte do executor. | Sessão, construção Codex, se a medida justificar mecanismo adicional. `bin/pista.sh:350-407`, `CLAUDE.md:175-180`. |
| Limpeza recuperável de worktrees e helpers abandonados, além da limpeza normal necessária em A. | Sessão/Codex. `bin/pista.sh:254-274`, `x_7_roda_atual.sh:71-73`. |
| Pouso B: estimativa ponderada e compatibilidade dos consumidores. | Sessão/Codex. `bin/suite.sh:501-547,688-748`. |
| NOC e vercodex, consultas paralelas e indicação de ausência de resposta. | Sessão e mantenedor dos painéis. `x_5_avais.txt:1`. Código dos painéis [nao verificado]. |

A barreira de instalação, a segurança da reserva e a preservação dos recibos permanecem condições de A. O registro dos saldos segue o ESMERIL DO MARCO. `CLAUDE.md:163-170`, `.claude/skills/cura-e-selos/SKILL.md:23-27`.

## 6. Brief do construtor

### Decisões numeradas

1. Partir do par x_6/x_7 e preservar preparação, argumentos Django, imagem, credenciais, montagens e captura direta do log. `x_7_roda_atual.sh:37-73`.
2. Publicar pedido, peso, ordem e identidade do dono indivisivelmente. Garantir ID exclusivo também frente ao arquivo histórico. Reutilizar as propriedades da publicação da c5. `bin/pista.sh:489-524`.
3. Substituir vagas fixas por reserva ponderada e FIFO sob uma exclusão curta. Peso padrão oito. Peso impossível recusado sem ID. `bin/pista.sh:424-435`, `x_5_avais.txt:1`.
4. Manter cada operação Docker, Git e limpeza fora da exclusão global. Consultas devem responder independentemente da demora dessas operações. `x_7_roda_atual.sh:37-73`, `bin/suite.sh:501-505`.
5. Liberar reserva somente quando o encerramento estiver comprovado e o executor não puder lançar o job posteriormente. Uma falha comprovadamente anterior ao lançamento permite concluir infraestrutura. Resposta inconclusiva mantém reserva e exige diagnóstico. `bin/pista.sh:350-353,382-399`.
6. Coordenar o cancelamento com a admissão. Um pedido na fila pode ser retirado sob a mesma exclusão. Em voo, preservar a reserva até a confirmação do encerramento. O contrato completo segue seu pouso próprio. `x_6_servidor_atual.sh:47-54`, `app/docs/RELATO-ARQUIVO.md:45752`.
7. Arquivar os terminados antigos durante a migração inicial e incrementalmente depois. Manter os 200 recentes como escolha técnica, os oito exibidos e as consultas por ID. Nenhuma consulta percorre `runs_antigos`. `x_4_pedido.md:24-25`, `x_6_servidor_atual.sh:34-46`.
8. Preservar a gramática consumida pelo cliente. Expor no ping núcleos, peso reservado e peso na fila, conservando a data final. `bin/suite.sh:501-512`, `bin/pista.sh:621-628`.
9. Tratar variação de capacidade e falha de `nproc` explicitamente. Impedir nova admissão se a capacidade consultada for insuficiente. Mudança de núcleos durante execução nas pistas está [nao verificado]. `bin/pista_roda.sh:136-143`.
10. Entregar procedimento administrativo de instalação e volta, com prova usando o predecessor real e conferência do par. `x_6_servidor_atual.sh:24-27`, `x_7_roda_atual.sh:38-73`.

### Censo

| Papel | Sítio |
|---|---|
| Entrada, validação, publicação e cancelamento | `x_6_servidor_atual.sh:5-27,47-54`. |
| Escritor de início, pid, rc, fim, resumo e log | `x_7_roda_atual.sh:8-73`. |
| Leitores de recibos e estado | `x_6_servidor_atual.sh:28-46`. |
| Cliente, seleção de pista, pedido e coleta | `bin/suite.sh:501-547,589-606,636-809`. |
| Certificação | `bin/pista_certifica.sh:48-119`. |
| Leitura dos recibos de impacto | `bin/suite_impacto_estado.py:26-60`. |
| ACORDA e pausa | `bin/acorda.py:195-245`, `bin/pausar.sh:34-42,74-91`. |
| Selos consumidores do protocolo | `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`. |
| NOC, vercodex, crons externos e configuração SSH | [nao verificado]. |

### RED e mutantes

Casos a entregar pela porta real dos scripts, com dublês de infraestrutura e intercalamentos controlados.

| RED | Mutante que deve morrer |
|---|---|
| 1. Dez núcleos: 8+8 espera, 8+2 entra. Dezesseis: dois de 8 entram. | Restaurar as duas vagas fixas. `x_7_roda_atual.sh:25-35`. |
| 2. Dois pedidos disputam a última folga simultaneamente. | Separar conferência e reserva. `bin/pista.sh:424-435`. |
| 3. Primeiro da fila pesa 8, segundo pesa 2. Virada de ano. | Admitir qualquer pedido que caiba ou ordenar pelo ID textual. `x_7_roda_atual.sh:10-24`. |
| 4. Peso ausente vale 8. Peso impossível sai sem ID. | Aceitar peso acima da capacidade. `bin/pista.sh:477-493`. |
| 5. Falha de `nproc` após aceite. | Classificar infraestrutura como cancelamento. `bin/pista_roda.sh:136-137`. |
| 6. Pedidos simultâneos do mesmo SHA e colisão com histórico. | Restaurar `mkdir -p` sem exclusividade. `x_6_servidor_atual.sh:24-27`. |
| 7. Executor suspenso antes da publicação e PID reciclado. | Considerar ausência de `pid` como abandono. `x_7_roda_atual.sh:18-20`. |
| 8. Dono morto com container vivo. | Liberar reserva pela morte do dono. `bin/pista.sh:339-353`. |
| 9. Cancelamento durante preparação ou execução. | Liberar reserva pela publicação antecipada de rc 130. `x_6_servidor_atual.sh:51-54`. |
| 10. Falha definitiva anterior ao lançamento e lançamento inconclusivo. | Tratar ambos como ausência comprovada ou conservar indefinidamente a falha comprovada. `bin/pista_roda.sh:90-110`. |
| 11. Verde, vermelho e log parcial de execução interrompida. | Suprimir o log até a coleta terminal. `x_7_roda_atual.sh:58-64`. | [nao verificado]
| 12. Remoção da cópia seguida de falha no prune. | Considerar desaparecimento da pasta como conclusão do Git. `bin/pista.sh:254-274`. |
| 13. Vários abandonados e Docker lento, com `ping`, `estado` e `pede` concorrentes. | Executar recuperação Docker sob exclusão global. `bin/pista.sh:339-399`, `bin/tests/test_pista_admissao.sh:440-460`. |
| 14. Histórico de 5.566 entradas, nove pedidos, retenção e oito recibos visíveis. | Reintroduzir a varredura histórica com subprocesso por entrada. `x_6_servidor_atual.sh:34-40`. |
| 15. Arquivamento concorrente com `espera`, `log` e consulta a ID legado. | Procurar somente em `runs`. `bin/pista.sh:93-100`. |
| 16. Instalação com predecessor suspenso antes do `mkdir`, durante `setsid` e na coleta Docker. Volta com colisão. | Trocar o executor antes da barreira ou sobrescrever recibos. `x_6_servidor_atual.sh:24-27`, `x_7_roda_atual.sh:58-73`. |

Os 16 mutantes informados da c5 devem ser censados pela sessão e confrontados com o novo desenho. Os diffs individuais e sua execução estão [nao verificado]. Cada propried

[truncado em 20000 de 21178 caracteres]

## 18/12 23:16 · sessao 83de59fc9883 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir selo e encaminhar ao opus final | onde: bin/disjuntor.py:2974

**B11 implementado.** Retirado `agora` de `b4_decide`, do chamador e dos seis usos do selo. O relógio sob a trava e a assinatura de `b4_stop` foram preservados. `bin/disjuntor.py:2938,2974,3000,4455`.

**Selo integral:** RC 0 nas duas partes, totalizando 365 jobs. Controles passaram e mutantes caíram. `disjuntor-parte1.log:21-22`, `disjuntor-parte2.log:1-2`.

RED novo n/a, conforme o brief. Os mutantes existentes que antecipam o relógio ou admitem handoff antigo estão descritos no [r.md](/tmp/tmp.6UesdU7clh/r.md). `bin/tests/test_disjuntor.sh:2736-2740`.

Um `.pyc` surgiu durante a execução e foi removido. A parte 2 repetida com `-B` passou. Cópia final sem bytecode, HEAD na base original e apenas os dois arquivos autorizados modificados. `conferencia-final.log:1-9`. [nao verificado]

F1 a F8 seguem na fila. Produção e demais selos [nao verificado].

## 18/12 23:15 · sessao 615785792135 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: achado 1 | proximo: reduzir a promessa do selo e reconferir | onde: bin/tests/test_copias_por_obra.sh:4

## 1. Aval e alcance do selo

O aval exige literalmente **“linha na skill com selo”**, protegendo a regra de limpeza, o limite de duas cópias, a limpeza no pouso e as proibições de remoção. Não exige um reconhecedor de equivalência entre títulos Markdown. (`x_5_aval.txt:1`) [nao verificado]

O construtor acrescentou a garantia de que a seção seria visível, com nome e identidade únicos em toda a skill. Essa garantia excede a entrega literal do aval. (`bin/tests/test_copias_por_obra.sh:4`)

A regra aprovada e as ressalvas de lease estão integralmente presentes. (`.claude/skills/raias-e-pouso/SKILL.md:74-76`)

## 2. O contraexemplo do s5 bloqueia pelo PRINCIPIO?

**Não, pelos fatos demonstrados no laudo.**

| Critério literal | Aplicação ao contraexemplo |
|---|---|
| Dinheiro errado, exportada, corrupção, mistura silenciosa ou irreversibilidade | Nenhum desses efeitos foi demonstrado. `CLAUDE.md:162-163` |
| Regressão criada pela volta | O s5 demonstra insuficiência de uma garantia que já estava incompleta no s4. `bin/tests/test_copias_por_obra.sh:38-45` |
| Bug provado no caminho da fatia | A reprodução demonstra duplicação textual com corpos idênticos. Erro na execução da limpeza [nao verificado]. `CLAUDE.md:163-166` |
| Entrega obrigatória ou PRONTO descumprido | A unicidade visual universal não consta do aval. `x_5_aval.txt:1` |
| Dúvida bloqueia | Os dois corpos prescrevem a mesma conduta. Dúvida sobre qual conduta aplicar nesse contraexemplo [nao verificado]. `CLAUDE.md:167` |

O s5 demonstrou um defeito real na **promessa escrita do selo**. Sua classificação como bloqueio depende de tratar essa promessa adicional como entrega obrigatória do aval. Essa equiparação não encontra fundamento na letra do aval. (`bin/tests/test_copias_por_obra.sh:4`, `x_5_aval.txt:1`, `CLAUDE.md:164`)

## 3. A classe de variantes

Executei o juiz efetivo em memória, mantendo a seção original e acrescentando cada título com corpo idêntico. Também simulei uma cura limitada à retirada dos marcadores de ênfase na normalização. (`bin/tests/test_copias_por_obra.sh:22-58`)

| Variante acrescentada | Atual | Cura só de ênfase |
|---|---:|---:|
| `## Copias **por obra** (LIMPEZA-3-ORIGEM-1212-**2010**)` | 0 | 3 |
| `## Copias [por obra](#regra) (LIMPEZA-3-ORIGEM-1212-[2010](#regra))` | 0 | 0 |
| `## Copias por&#32;obra (LIMPEZA-3-ORIGEM-1212-&#50;010)` | 0 | 0 |
| `## Copias por&#32;obra (LIMPEZA\-3-ORIGEM-1212-2010)` | 0 | 0 |
| `## Cоpias por obra (LIMPEZА-3-ORIGEM-1212-2010)` | 0 | 0 |

Na última variante, o `о` e o `А` são cirílicos. O escape isolado na identidade retorna 3 porque o nome da seção continua reconhecível. (`bin/tests/test_copias_por_obra.sh:38-48`)

Renderização efetiva dessas variantes [nao verificado].

A classe não fecha pela enumeração de formas. O juiz procura duas substrings após normalização de espaços e caixa. Cada transformação adicional abre combinações que esse reconhecimento precisa contemplar. (`bin/tests/test_copias_por_obra.sh:38-45`)

## 4. Decisão do LAÇO

**DECIDIDO PELA LEI CLAUDE.md:175-179 e 212-219: REDUZIR ESCOPO | contestavel**

O MENOS-E-MAIS proíbe tecnicismo e hemorragia mental. Os laudos sucessivos demonstram que a perseguição de variantes do Markdown está consumindo voltas para sustentar uma garantia adicional ao aval. (`CLAUDE.md:175-179`, `bin/tests/test_copias_por_obra.sh:83-162`)

Quanto afeta: o aval registra 62,6 GB em cópias, crescimento de 2,2 GB/h e disco em 75%. Impacto em colabs e minutos por competência, exigido pelo corte posterior, [nao verificado]. A fatia examinada é de instrumento, conforme `app/docs/BACKLOG.md:2967` e `app/docs/CORTES.md:717`.

A redução preserva integralmente a entrega da limpeza na origem e delimita a garantia do selo à conferência textual que ele efetivamente realiza. (`x_5_aval.txt:1`, `bin/tests/test_copias_por_obra.sh:22-58`)

## 5. Instrução ao construtor

**1. Substituir exclusivamente o comentário da linha 4 do selo** pelo seguinte texto. (`bin/tests/test_copias_por_obra.sh:4`)

```bash
# Garante o titulo literal unico e as duas linhas normativas da secao recortada pelo juiz.
# A unicidade textual usa as substrings de nome e identidade, normalizando espacos, tabs e caixa.
# Aplica as vedacoes lexicais de marcacao e H1 do juiz.
# Fora da garantia: equivalencia visual ou semantica de titulos Markdown, sentido da prosa de outras secoes e execucao da limpeza.
```

**2. Preservar** o comparador literal, as guardas existentes, as linhas 74-76 da skill e os dois `.ref`. A alteração do comentário do selo dispensa regeneração das referências, cujo universo é o texto composto do CLAUDE.md e das skills. (`bin/tests/test_copias_por_obra.sh:22-58`, `bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`)

**3. RED e mutantes.** Os 20 MORDE existentes continuam exigíveis.

| MORDE | Garantia preservada |
|---|---|
| 1–7 | Presença, conteúdo normativo, ref e proibições |
| 8 | Duplicata literal |
| 9–15 | Marcações proibidas e seção sob H1 |
| 16 | Proibição com LEASE_PERDIDA |
| 17–20 | Duplicatas reconhecidas pela normalização existente |

Fonte: `bin/tests/test_copias_por_obra.sh:83-162`.

Reconferi em memória o verde da skill atual e o vermelho por seção apagada, limite 3, pouso apagado, ref apagada, cópia suja, lease apagada e duplicatas reconhecidas. (`bin/tests/test_copias_por_obra.sh:22-58`)

O contraexemplo s5 permanece rc 0, resultado esperado dentro do contrato reduzido. O RED continua sendo exigido para violações da regra avalizada. (`CLAUDE.md:22-23`, `bin/tests/test_copias_por_obra.sh:75-78`)

**4. Rito.** Construtor Codex para a correção do selo, reconferência, suite verde e opus final com `APROVA-DIFF`, depois de o Code conferir e registrar esta decisão. (`CLAUDE.md:215-224,297-305`) [nao verificado]

## 6. Saldo ao BACKLOG

Linhas propostas, com donos:

- **Code:** equivalência visual e semântica de títulos Markdown fora da garantia do selo. Reabrir a avaliação diante de conflito normativo efetivo, conforme `CLAUDE.md:162-170`.
- **Code:** reconciliar a atribuição a opus no registro da obra com a cláusula pétrea vigente. A porta atual atribui ao Codex a construção desses caminhos. Autoria efetiva [nao verificado]. (`app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-300`, `bin/disjuntor.py:4219-4223`)
- **Code/Ronald:** inventário das cópias elegíveis, ato único aguardando `!` e comprovação de GB liberados, df e teto de cópias. (`app/docs/CORTES.md:768`, `x_5_aval.txt:1`)

## 7. Pergunta de lei

Nenhuma. O escopo literal do aval, o MENOS-E-MAIS e a autorização expressa para reduzir escopo no LAÇO respondem à questão. (`CLAUDE.md:31-32,175-179,212-222`)

Suite integral, `APROVA-DIFF`, PROXIMO vivo e primeiro efeito real [nao verificado]. [nao verificado]

## 18/12 23:11 · sessao 5241138037b6 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a reutilização do julgamento L-084 na janela e na pontualidade | onde: app/ponto/motor_calculo_v2.py:1758,1799,2285,3855

## 1. Entrega

Os quatro sítios financeiros do núcleo foram migrados para uma leitura comum da resposta de `periodos_do_dia`. O motor transporta essa resposta no próprio período, incluindo a valoração de referência das classes de conservação. (`app/ponto/motor_calculo_v2.py:2093,3129,3552,1129`)

**Bloqueio B2 de x_5:** a resposta negativa da L-084 continua sendo julgada repetidamente pela janela e pela pontualidade. O RED específico exige uma avaliação única, inclusive quando negativa. Sua resolução exige alterar sítios além das quatro derivações financeiras autorizadas nesta volta. (`app/ponto/motor_calculo_v2.py:1758,1799,2285,3855`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:330`)

O oráculo permanece pendente, conforme a prioridade dos itens 1 e 2 do brief. (`app/ponto/calculador/alimentacao.py:42,416`; `app/ponto/calculador/periodo.py:307,537`)

### Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:233` | Mínimo legado recebido pela origem financeira. |
| `app/ponto/juiz_batida.py:262` | Valoração compartilhada da duração e das pausas localizadas. |
| `app/ponto/juiz_batida.py:733` | Valoração de conservação, reproduzindo os cortes da main. |
| `app/ponto/juiz_batida.py:761` | Evidência pela geometria do pareador, incluindo duração batida. |
| `app/ponto/juiz_batida.py:916` | Resposta financeira para o contexto transportado pelo motor. |
| `app/ponto/motor_calculo_v2.py:2093` | Consumidor financeiro comum às famílias contínuas. |
| `app/ponto/motor_calculo_v2.py:2766` | Transporte dos pares atribuídos ao mesmo dia antes da valoração. |
| `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:19` | Nova bateria com relógio congelado, motor mensal e projeção pelo escritor de DiaPago. |
| `app/ponto/tests/test_intra_tolerancia.py:19` | Inversão do resultado de um minuto, conforme L-031 complemento. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:201` | Selo do piso acompanha sua migração para o juiz. |
| `app/ponto/tests/test_noturno_sitio_unico.py:155` | Selo exige o transporte dos segmentos e do abatimento financeiro. |

As duas últimas alterações de selos acompanham a mudança de autoridade exigida pelo corte de 18/12. (`app/docs/CORTES.md:767`)

## 2. Mapa antes e depois

| Decisão | Antes, na base | Depois |
|---|---|---|
| Mínimo aplicável | motor:2058 | juiz_batida.py:233 |
| Desconto e déficit 12x36 | motor:3068 | motor:3129 → consumidor comum:2093 |
| Desconto e déficit Comercial | motor:3530 | motor:3552 → consumidor comum:2093 |
| Abatimento noturno | motor:1089 | motor:1129, lendo o abatimento decidido |

**Contagem estática do núcleo migrado: 4 → 0 derivações financeiras próprias.** A aritmética legada das classes de conservação está no juiz. Os chamadores avulsos e as demais famílias ainda utilizam a geometria legada do noturno. (`app/ponto/juiz_batida.py:733`; `app/ponto/motor_calculo_v2.py:1093,2093`)

As três derivações reservadas continuam localizadas em:

- Crédito aberto: `app/ponto/motor_calculo_v2.py:2909`.
- Pausa interna do Partido: `app/ponto/motor_calculo_v2.py:3243`.
- Déficit dos vãos do Partido: `app/ponto/motor_calculo_v2.py:3324`.

## 3. Conservação e REDs

A comparação construída cobre todos os campos financeiros do período e todas as rubricas diárias produzidas pelo escritor real de DiaPago. Os valores de referência foram obtidos por leitura das fórmulas da base e dos casos fornecidos. A execução e a identidade integral medida com a main estão **[nao verificado]**. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:125,230`)

| Casos | Teste, linha no novo arquivo | [nao verificado]
|---|---:|
| RED 1–4 | 160, 167, 171, 179 |
| RED 5–6, geometria | 184 |
| RED 7–14 | 192–226 |
| L-084 e col1023, duas datas | 253, 259 |
| Duração mista e cauda HE | 268, 280 |
| Segundos reais | 273 |
| B1a, releitura v3 | 289 |
| B1b, Partido | 302 |
| B1c, nominal legado | 315 |
| B2, decisão financeira única | 323 |
| B2, julgamento L-084 único, bloqueado | 330 |
| 90 minutos de HE | 341 |
| B3, herança | 352 |
| B4, precedência da ata | 370 |
| col349 e col749 | 386 |
| Dois dias consecutivos | 404 |
| Duas pausas e flag histórica | 420 |
| Pausa fixa com cauda HE | 427 |

Referência da bateria: `app/ponto/tests/test_intervalo_nucleo_motor_f2.py`.

A bateria inicial dos 14 REDs foi escrita antes da cura. Os controles adicionais foram completados durante a integração. O cumprimento integral do RED-CERTO está [nao verificado].

O antigo `test_intra_59min_nao_indeniza` passou a exigir um minuto indenizado. A asserção de 15 minutos do segundo caso foi preservada. (`app/ponto/tests/test_intra_tolerancia.py:19,24`; `app/docs/LEIS.md:80`)

## 4. Quem mais lê

| Função ou resposta | Leitores |
|---|---|
| `periodos_do_dia` | `app/ponto/motor_calculo_v2.py:667,2111`; `app/ponto/turnos.py:1645`; `app/chamados/juizes.py:1107`; `app/escala/services/cadastro_realidade.py:301`; `app/folha/export.py:1330` |
| `minimo_intervalo_legado` | `app/ponto/motor_calculo_v2.py:2086` |
| `_intra_minima` | `app/ponto/motor_calculo_v2.py:2110,3324` |
| `_consumir_intervalo` | `app/ponto/motor_calculo_v2.py:3120,3129,3543,3552` |
| `calcular_noturnas` | `app/ponto/motor_calculo_v2.py:1131` |
| Campos financeiros do período | `app/ponto/services/dia_pago.py:198-210`; `app/ponto/calculador/alimentacao.py:42,416`; `app/ponto/calculador/periodo.py:537` |

LEI-AKITA: origem = `app/ponto/juiz_batida.py:916`, testemunha = vínculo, DNA e geometria, novos juízes = 0, consumidor financeiro = `app/ponto/motor_calculo_v2.py:2093`.

## 5. Mutantes para o Code

Os 27 diffs abaixo passaram por `git apply --check`, individualmente sobre a árvore candidata. Nenhum mutante foi aplicado. A morte de cada mutante e o motivo efetivo da falha estão [nao verificado]. [nao verificado]

Os testes indicados pertencem ao novo arquivo, salvo referência expressa ao selo anterior. [nao verificado]

### M01 — B1 volta a indenizar integralmente

Deve cair `test_red_01_b1_fixa_nas_duas_familias`, linha 160.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -453,8 +453,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA'
+                pecas = ()
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 validadas = contexto['pausas_validadas']
```

### M02 — Restabelece tolerância no déficit

Deve cair `test_red_03_deficit_exato_nas_duas_familias`, linha 171, e `test_intra_59min_indeniza_o_minuto`, linha 19 do selo respectivo.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -303,6 +303,8 @@
             return 'MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO'
         pausa['devido'] = devido_total if quantidade == 1 else pausa['nominal']
         deficit = max(0.0, pausa['devido'] - desconto_base)
+        if deficit <= 10:
+            deficit = 0.0
         if deficit > 0 and base <= 240:
             return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
     noturno = minutos_noturnos_dos_intervalos(
```

### M03 — Descarta gozo reconhecido pela geometria

Deve cair `test_red_05_06_duracao_batida_pela_geometria`, linha 184.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -787,7 +787,7 @@
             or localizar(turno.saida.timestamp) != saida):
         return _conservar_intervalo('GEOMETRIA_DIVERGE_DO_PAR')
     marcadas = tuple((localizar(a), localizar(z)) for a, z in _pares_marcados(turno))
-    reconhecidas = tuple((localizar(a), localizar(z)) for a, z in intervalos_do_turno(turno))
+    reconhecidas = ()
     testemunhas = [entrada, saida]
     for a, z in marcadas:
         testemunhas.extend((a, z))
```

### M04 — Reconhece dois minutos como gozo

Deve cair `test_red_10_duas_marcas_abaixo_do_piso`, linha 209.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -478,7 +478,7 @@
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
                     return _conservar_intervalo('PONTAS_DA_PAUSA_INVERTIDAS', julgadas)
-                if (fim - ini).total_seconds() < PISO_INTERVALO_SEGUNDOS:
+                if (fim - ini).total_seconds() < 0:
                     pausa['estado'] = 'ABAIXO_PISO'
                     pecas = ()
                 else:
```

### M05 — Trata uma ponta como B1

Deve cair `test_red_09_uma_ponta`, linha 202.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -456,7 +456,7 @@
                 pausa['estado'] = 'B1'
                 pecas = (janela,)
             elif li != lf:
-                pausa['estado'] = 'UMA_PONTA'
+                pausa['estado'] = 'B1'
                 validadas = contexto['pausas_validadas']
                 if validadas is None:
                     from chamados.models import DecisaoPergunta, PerguntaDisputa
@@ -473,7 +473,7 @@
                         return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
                 elif chaves in validadas:
                     return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
-                pecas = ()
+                pecas = (janela,)
             else:
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
```

### M06 — Desconta toda a pausa fixa

Devem cair os REDs 7, 13, 14 e o caso de 90 minutos de HE, linhas 192, 226, 341.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -291,7 +291,7 @@
     from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
-    recorte = MotorBase._intervalos_na_janela(e, s, pecas)
+    recorte = pecas if pausa['estado'] == 'B1' else MotorBase._intervalos_na_janela(e, s, pecas)
     recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
     desconto = MotorBase._intra_real(recorte)
     desconto_base = MotorBase._intra_real(recorte_base)
```

### M07 — Desconta duração até quatro horas

Deve cair `test_red_12_duracao_ate_quatro_horas`, linha 222.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -261,7 +261,7 @@
 
 def _valorar_duracao_b1(pausa, contexto):
     _, s, s_he, bruto, _, n_bruto = _medidas_intervalo(contexto)
-    if bruto <= 240:
+    if bruto <= 0:
         return None
     mista = 0 < n_bruto < bruto
     if s_he != s:
```

### M08 — Perde abatimento escalar noturno

Deve cair `test_red_11_duracao_toda_noturna`, linha 216.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -273,7 +273,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa.update(desconto=float(nominal), desconto_base=float(nominal),
-                 desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
+                 desconto_noturno=0.0)
     return None
 
 
```

### M09 — Permite alteração financeira L-084

Devem cair `test_l084_dia_inteiro` e `test_col1023_duas_datas`, linhas 253 e 259.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -856,8 +856,6 @@
     ato = _atas_do_ato.get()
     if ata_recusada or (ato is not None and id(celula) in ato.recusadas):
         return _conservar_intervalo('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')
-    if contexto['l084_publicada']:
-        return _conservar_intervalo('L084_COM_PAUSA')
     if not contexto['destinatario_unico']:
         return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
     marcos = vinculo.marcos_do_dia(dia, celulas=contexto['celulas'])
@@ -868,9 +866,6 @@
     marco = marco_de_saida(saida, hi, hf, entrada, dia)
     if marco is None:
         return _conservar_intervalo('L084_SEM_MARCOS')
-    if MotorBase._cadastro_nao_descreve(MotorBase, -minutos_ate_o_marco(entrada, hi, dia),
-                                         (marco - saida).total_seconds() / 60):
-        return _conservar_intervalo('L084_COM_PAUSA')
     turnos = sorted(contexto['turnos'], key=lambda t: t.entrada.timestamp)
     if turnos:
         from ponto.turnos import _borda_posicional
```

### M10 — Escolhe distribuição nas lacunas

Devem cair os controles de duração mista e cauda, linhas 268 e 280.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -264,11 +264,6 @@
     if bruto <= 240:
         return None
     mista = 0 < n_bruto < bruto
-    if s_he != s:
-        outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
-        return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_BASE_HE', (pausa,), outras_classes=outras)
-    if mista:
-        return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_NOTURNO', (pausa,))
     nominal = pausa['nominal']
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
```

### M11 — Trunca segundos reais

Deve cair `test_segundos_reais_chegam_a_rubrica`, linha 273.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -483,7 +483,7 @@
                     pecas = ()
                 else:
                     pausa['estado'] = 'BATIDA'
-                    pecas = ((ini, fim),)
+                    pecas = ((ini.replace(second=0, microsecond=0), fim.replace(second=0, microsecond=0)),)
                     pausa['gozo'] = pecas
 
             motivo = _valorar_pausa(pausa, pecas, devido_total, len(pausas), contexto)
```

### M12 — Julga novamente a mesma pausa

Deve cair `test_c71_b2_resposta_financeira_unica_inclusive_l084_negativa`, linha 323.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2108,6 +2108,8 @@
                         l084_publicada=dia in getattr(self, '_janela_fora_por_l084', ()),
                         valoracao_main=dict(intervalos=intervalos, comercial=comercial,
                                             minimo=self._intra_minima, tolerancia=TOLERANCIA_INTRA_MIN))
+        decisao = periodos_do_dia(celula, self.escala, contexto_intervalo=contexto,
+                                  ata_recusada=contexto.get('ata_recusada', False))['decisao_intervalo']
         decisao = periodos_do_dia(celula, self.escala, contexto_intervalo=contexto,
                                   ata_recusada=contexto.get('ata_recusada', False))['decisao_intervalo']
         periodo.decisao_intervalo = decisao
```

### M13 — Aceita contexto de outra jornada

Deve cair `test_c71_b3_heranca_nao_le_cadastro_de_outro_dia`, linha 352.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -841,8 +841,6 @@
         return _conservar_intervalo('CREDITO_FATIA_4')
     if dia is None:
         return _conservar_intervalo('SEM_DIA_JULGADO')
-    if dia != contexto['dia_pago']:
-        return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['familia'] not in ('comercial', '12x36'):
         return _conservar_intervalo('FAMILIA_FORA_DA_FATIA_2')
     if vinculo is None or vinculo.tipo_escala is None:
```

### M14 — Oculta a classe do crédito aberto

Deve cair `test_col349_e_col749_jornada_aberta`, linha 386.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -838,7 +838,7 @@
     dia = contexto.get('dia')
     vinculo = contexto.get('vinculo')
     if contexto['saida'] is None or contexto.get('jornada_aberta'):
-        return _conservar_intervalo('CREDITO_FATIA_4')
+        return _conservar_intervalo('SEM_DIA_JULGADO')
     if dia is None:
         return _conservar_intervalo('SEM_DIA_JULGADO')
     if dia != contexto['dia_pago']:
```

### M15 — Ignora override no nominal legado

Deve cair `test_c71_b1c_nominal_main_com_override`, linha 315.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -167,6 +167,7 @@
         _pausas_cad = tipo_escala.pausas_do_dia(dia if dia is not None else _dt_cad.date.today()) or ()
     except Exception:                                   # noqa: BLE001 -- sem cadastro nao se inventa pausa
         _pausas_cad = ()
+    _pausas_cad = tipo_escala.pausas_cadastradas()
     if len(_pausas_cad) > 1:
         _tot = 0
         for _pi, _pf in _pausas_cad:
```

### M16 — Impõe mínimo sem prova do ajuste

Deve cair `app/ponto/tests/test_intervalo_nucleo_f2.py:296`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -284,7 +284,7 @@
     violacao = te._validar_intervalo_piso_legal(bruto_cad, nominal)
     if nominal < 30 and violacao == 60 and quantidade == 1:
         return 60
-    return None
+    return 60
 
 
 def _valorar_pausa(pausa, pecas, devido_total, quantidade, contexto):
```

### M17 — Reconhece SDF por texto

Deve cair `app/ponto/tests/test_intervalo_nucleo_f2.py:288`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -489,6 +489,8 @@
             motivo = _valorar_pausa(pausa, pecas, devido_total, len(pausas), contexto)
             if motivo:
                 return _conservar_intervalo(motivo, julgadas)
+            if 'SDF' in te.descricao:
+                pausa['deficit'] = 0.0
 
     return _concluir_intervalo(julgadas, contexto)
 
```

### M18 — Retira a pausa da releitura conservada B1a

Deve cair `test_c71_b1a_releitura_mantem_geometria_main`, linha 289.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -752,6 +752,8 @@
                 intervalos = getattr(p, 'intervalos_do_motor', ()) or ()
                 if any(a == e for a, _ in intervalos) and not math.isclose(desconto, MotorBase._intra_real(intervalos)):
                     intervalos = [(a, z) for a, z in intervalos if e < a]
+            if getattr(p, 'decisao_intervalo', None) and p.decisao_intervalo['conservar_main']:
+                intervalos = ()
             d = periodo_do_dia(e, s_, intervalos, regua, dia)
             # L-031, L-032 e L-097(b): o par integral mede trabalho e pausa descontada.
             # O recorte ate o marco mede juntos a intra indenizada e a base da HE.
```

### M19 — Permite que a ata L-084 reivindique as marcas

Deve cair `test_c71_b4_ata_l084_nao_reserva_a_batida_da_ata_descrita`, linha 370.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1712,7 +1712,7 @@
             _dd = [abs((_p['instante_luz'] - _p['instante_marco']).total_seconds()) / 60
                    for _p in (_hi, _hf)]
             if all(_x > _MB.CADASTRO_NAO_DESCREVE_MIN for _x in _dd):
-                continue
+                pass
         # as luzes de INTERVALO viajam com o dia (R2). Elas nao podem ser lidas de `_acesos` no passo 2:
         # ali essa variavel ja guarda o ULTIMO dia iterado, nao o dia corrente -- foi o bug de escopo que
         # fez a cura da R2 nascer muda, e e o mesmo que o vao teve antes dela.
```

### M20 — Apaga pontualidade no Partido

Deve cair `test_c71_b1b_pontualidade_do_partido`, linha 302.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2282,7 +2282,7 @@
         # +531: as DUAS pontas) segue protegido.
         # A LEITURA: uma ponta longe e' a pessoa chegando tarde ou saindo cedo; as DUAS longe e o TURNO
         # INTEIRO em outro horario, e turno em outro horario nao se julga pelo marco deste.
-        if self._cadastro_nao_descreve(_de, _ds):
+        if isinstance(self, MotorTurnoPartido) or self._cadastro_nao_descreve(_de, _ds):
             _lst = getattr(self, '_cadastro_x_realidade', None)
             if _lst is None:
                 _lst = self._cadastro_x_realidade = []
```

### M21 — Escritor perde o abatimento decidido

Deve cair `test_red_11_duracao_toda_noturna`, linha 216.

```

[truncado em 20000 de 25800 caracteres]

## 18/12 23:10 · sessao 9712ebe63058 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: curar unicidade do titulo com formatacao Markdown e reconferir | onde: bin/tests/test_copias_por_obra.sh:38

## 1. Fidelidade ao aval

Skill = `.claude/skills/raias-e-pouso/SKILL.md`.

| Exigência do aval (`x_2_aval.txt:1`) | Resultado |
|---|---|
| Criador limpa no mesmo ato | Preservada, Skill:75 |
| Conserva as duas cópias mais novas | Preservada, Skill:75 |
| Pouso remove todas as cópias da obra | Preservada, Skill:75 | [nao verificado]
| Ref anterior em `refs/rescaldo` | Preservada, Skill:75 |
| Remoção sem `--force` | Preservada, Skill:75 |
| Sem script operacional novo | Preservada, `x_1_diff.patch:1-52` |
| Proibição de remover cópia com processo vivo, suja, sem ref, branch, volume ou dado de prod | As seis preservadas, Skill:75 |

A linha 76 explicita as ressalvas obrigatórias do CODEX item 1, sem ampliar o mérito da limpeza (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).

O diff também respeita a proibição de alterar `bin/retencao_disco.py` (`x_1_diff.patch:1-52`).

## 2. Compatibilidade com regras vivas

- O aval posterior estabelece o limite de duas cópias, diante do corte anterior de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- A limpeza no pouso respeita a sequência indivisível de merge, commit e deploy (Skill:46-48, `app/docs/LEIS.md:135`).
- O ato sobre o estoque existente continua esperando o `!` (`app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`).
- A mudança é mão única e exige opus final com `APROVA-DIFF` (`CLAUDE.md:301-305`).

Nenhuma contradição identificada no texto da seção nova. A divergência de autoria permanece em F1, abaixo.

## 3. Mordida do selo

Executei em memória o juiz Python efetivo e os filtros `awk` e `sed` dos 20 MORDE (`bin/tests/test_copias_por_obra.sh:15-58,83-162`).

| Estado | Resultado |
|---|---|
| Skill atual | rc 0 |
| 20 MORDE | 20 rc 3 |
| Cada cláusula da linha 75 apagada ou trocada | rc 3 |
| Cada cláusula da linha 76 apagada ou trocada | rc 3 |
| Título apagado ou trocado | rc 3 |

A comparação literal protege todas as frases (`bin/tests/test_copias_por_obra.sh:22-25,50-58`).

### B2 — BLOQUEIA — selo com unicidade incompleta

Acrescentar ao final da skill este título, seguido do corpo integral e idêntico das linhas 75 e 76:

```markdown
## Copias **por obra** (LIMPEZA-3-ORIGEM-1212-**2010**)
```

O título tem o mesmo nome e identidade quando apresentado em Markdown. Os marcadores de ênfase interrompem as duas substrings procuradas pelo juiz (`bin/tests/test_copias_por_obra.sh:38-45`).

Resultado reproduzido em memória:

| Verificação | Resultado |
|---|---|
| Juiz sobre a skill com título duplicado | rc 0 |
| 20 MORDE sobre essa mesma skill | 20 rc 3 |
| Preservação dos hashes existentes | Zero faltantes |

Fontes dos juízes executados: `bin/tests/test_copias_por_obra.sh:15-58,83-162`, `bin/tests/test_claude_md_regras_preservadas.sh:122-129`.

**Bloqueia** por insuficiência do selo obrigatório dentro da garantia expressa de unicidade (`bin/tests/test_copias_por_obra.sh:4`, `CLAUDE.md:163-164`).

O contraexemplo usa corpos idênticos, portanto independe de qualquer contradição semântica entre seções.

## 4. Referências

Hashes recalculados conforme `bin/tests/test_claude_md_regras_preservadas.sh:122-129`.

| Skill | SHA-256 abreviado | `bin/tests/claude_md_linhas.ref` |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | 643 |
| 75 | `dbd184a88fe83d2e…` | 775 |
| 76 | `578ad5e4d761d09d…` | 321 |

- Três hashes acrescentados, zero removidos no diff fornecido (`x_1_diff.patch:16-47`).
- Multiconjunto atual conferido em memória, 882 linhas, zero faltantes, zero excedentes (`bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`).
- Nome da obra presente e ordenado no `bin/tests/claude_md_regras.ref:122`.

Comparação direta com a main [nao verificado].

## 5. Leitores

| Leitor | Arquivo:linha |
|---|---|
| Agentes pelo gatilho da skill | `CLAUDE.md:76-81` |
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-58` |
| Instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservador | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365,433-440` |
| Segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Suite | `bin/tests/test_suite_sh.sh:20-24` |
| Teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15,47-50` |

O preservador lê os dois `.ref` e mantém o escritor existente em `bin/tests/test_claude_md_regras_preservadas.sh:44,66-68,131-150`.

Nenhuma quebra identificada nos leitores inspecionados. O selo novo entra pelos runners existentes (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`).

O diff cria um selo textual, preservando a autoridade da skill e o escritor do `.ref` (`bin/tests/test_copias_por_obra.sh:22-58`, `bin/tests/test_claude_md_regras_preservadas.sh:138`). Nenhum segundo juiz operacional, segundo escritor ou derivação paralela identificado.

## 6. Reconferência de x_3, x_4 e x_5

| Item | Resultado |
|---|---|
| B1 — LEASE_PERDIDA | Fechado. Skill:76 |
| B2 — dois espaços, tab, sublinhado e limite 3 | Os quatro estados fechados. `bin/tests/test_copias_por_obra.sh:38-48` |
| B2 — garantia integral de unicidade | Permanece aberto pelo contraexemplo desta volta. `bin/tests/test_copias_por_obra.sh:38-45` |
| B3 — nome no `.ref` | Fechado. `bin/tests/claude_md_regras.ref:122` |
| F1 — autoria | Permanece em fila. `app/docs/BACKLOG.md:2967` |

Reproduzi também o RED dos quatro casos novos, restaurando em memória o reconhecedor anterior informado em x_3.

| MORDE | Juiz anterior | Juiz atual |
|---|---:|---:|
| 17 | 0 | 3 |
| 18 | 0 | 3 |
| 19 | 0 | 3 |
| 20 | 0 | 3 |

O mutante reprovaria o selo pelo tratamento de rc 0 em `bin/tests/test_copias_por_obra.sh:77,164`.

### B1 — proteção da lease

| Caminho | Cobertura |
|---|---|
| Antes do GO (`bin/codex_pergunta.sh:1152`) | Skill:76 |
| Inventário final (`bin/codex_pergunta.sh:1205-1207`) | Skill:76 |
| Fechamento (`bin/codex_pergunta.sh:582-583`) | Skill:76 |
| Recusa de inventário (`bin/codex_pergunta.sh:1208-1214`) | Descarte pelo comando da `.recusa`, Skill:76 |
| Recusa anterior, rc 2 (`bin/codex_pergunta.sh:799-801,1114`) | Limpeza ordinária, Skill:75-76 |

A perda de lease prevalece inclusive quando já existe uma `.recusa` de inventário. Com a lease preservada, permanece autorizado o descarte específico com `flock` e `--force` (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).

### F1 — FILA — autoria

O BACKLOG atribui ao opus a construção desta linha e selo (`app/docs/BACKLOG.md:2967`). A pétrea vigente entrega `.claude/` ao Codex nas obras posteriores ao corte 0950 (`CLAUDE.md:297-300`).

**Estado que falha** — novo despacho de opus construtor com os quatro arquivos do diff, recusável por `bin/disjuntor.py:4196-4223`.

**Fila**, por divergência externa à fatia textual (`CLAUDE.md:168-170`). Autoria efetiva [nao verificado].

## 7. Vedação de H1 e limite declarado

A skill atual contém títulos H2 e separadores `---` (Skill:1-81). Conferência em memória pelo juiz de `bin/tests/test_copias_por_obra.sh:27-36`:

| Texto acrescentado | Resultado |
|---|---|
| `# comentario` indentado com quatro espaços | rc 0 |
| Separador `---` | rc 0 |
| Separador isolado `====` | rc 3 |
| Código cercado por crases triplas | rc 3 |
| H1 | rc 3 |

A guarda aceita o comentário indentado e os separadores presentes hoje. A limitação do julgamento semântico está corretamente declarada. A promessa de unicidade continua incompleta pelo B2 demonstrado (`bin/tests/test_copias_por_obra.sh:4,38-45`).

## Próximo passo

Curar B2, reconferir, cumprir suite verde e opus final com `APROVA-DIFF` (`CLAUDE.md:171-174,301-305`). [nao verificado]

Execução integral dos scripts, oito MORDE do preservador, origem do `Broken pipe`, PROXIMO vivo, efeito em produção, GB liberados e teto efetivo de cópias [nao verificado].

_4619 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
