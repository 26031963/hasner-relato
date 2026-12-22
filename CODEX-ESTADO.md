# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 15:03** · publicado em **22/12/2026 15:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 15:03 · sessao 9fd4d56dd69b · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: reduzir a entrega conforme o teto de duas voltas e submeter os bloqueios ao Ronald | onde: app/chamados/services/validacao.py:818

## Bloqueios

### B1 — BLOQUEIA. O clique pode decidir uma resposta diferente da exibida

Os formulários de horário e de folga enviam a mesma ação, `validar_pergunta`, e o mesmo identificador de pergunta. A distinção entre os atos é feita pela resposta encontrada no banco durante o POST. `app/templates/chamados/partials/_pergunta_card.html:109-115`, `app/templates/chamados/partials/modal_fio.html:320-326`, `app/chamados/views.py:534-538`.

**Produtor real:** o colaborador pode corrigir sua resposta pela API ou pelo atendimento web enquanto a pergunta estiver viva. `app/api/views.py:2586-2595`, `app/chamados/views.py:1303-1326`, `app/chamados/services/disputa_emissao.py:1688-1740`.

Caminho reproduzível por leitura:

1. O supervisor abre uma pergunta com horário respondido.
2. O colaborador troca a resposta por `FOLGA_CONTESTA`.
3. O supervisor clica no botão anteriormente exibido para validar o horário.
4. O POST identifica a resposta atual como folga e autoriza a declaração do dia, incluindo o encerramento das irmãs. `app/chamados/services/fio.py:986-1009`, `app/chamados/services/validacao.py:624-668`.

A conferência sob trava compara duas leituras realizadas durante o POST. O conteúdo exibido ao supervisor fica fora dessa conferência. A direção inversa também permite que um botão de aceite de folga termine validando um horário. Fere a exigência de aceite individual consciente do aval. `app/chamados/services/validacao.py:818-859`, `app/chamados/services/validacao.py:876-907`.

### B2 — BLOQUEIA. Pergunta retratada pode autorizar a decisão do dia

Na disputa aberta, as duas entradas conferem a listagem da pergunta. A validação confere resposta e validação anterior, mas pode alcançar `_aceitar_a_folga` sem consultar a vitalidade da principal. `app/chamados/views.py:523-538`, `app/chamados/services/fio.py:973-1009`, `app/chamados/services/validacao.py:860-907`.

**Produtor real:** `DisputaSupervisao.remover_motivo` retrata perguntas preservando suas respostas e pode manter a disputa aberta quando existem outros motivos. `app/chamados/models.py:2533-2569`.

A retratação conserva o texto e os instantes de resposta. O C6 considera terminal a identidade retratada. Um POST atrasado pode, entretanto, carimbar essa pergunta, declarar folga e encerrar outras respostas do dia. O retorno negativo de `fechar_por_admin` da principal é ignorado. `app/chamados/models.py:3969-3973`, `app/chamados/models.py:5006-5007`, `app/chamados/juizes.py:1612-1613`, `app/chamados/services/validacao.py:625-676`.

O alcance novo da regressão é a decisão coletiva do dia por uma pergunta que perdeu sua autoridade.

### B3 — BLOQUEIA. A publicação do holerite pode passar entre o veto e a conclusão

A folga individual toma as travas de Empresa e Colaborador. O escritor do holerite publica o lote sob trava da linha de `LoteHolerite`. São autoridades de serialização distintas. `app/chamados/services/validacao.py:830-844`, `app/folha/export.py:599-618`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`.

**Produtor real:** o processamento do lote cria os holerites e, posteriormente, publica o lote. `app/holerite/motor.py:504-511`, `app/holerite/management/commands/processar_lote_holerite.py:127-131`.

No ramo de folga preexistente com célula já em folga:

1. O aceite consulta o veto e encontra o holerite ainda não publicado. [nao verificado]
2. O processamento concorrente publica o lote.
3. O aceite grava as validações e os encerramentos sem uma nova conferência do veto. `app/chamados/services/validacao.py:585-591`, `app/chamados/services/validacao.py:624-667`.

A tranca também possui escritor que altera `PeriodoFechado` sem adquirir `travar_entrega`. `app/ponto/views.py:1388-1393`, `app/ponto/services/fechamento.py:1773-1802`.

A possibilidade de intercalamento está demonstrada pelo código. Ocorrência concorrente em produção [nao verificado].

### B4 — BLOQUEIA. Folga lançada pode ser aceita quando o fato prevalecente é férias

`o_dia_ja_e_folga` verifica a existência de uma linha de folga válida para o vínculo. A precedência de férias sobre folga é uma questão diferente, expressamente prevista no código. `app/ponto/services/declarar_dia.py:61-95`, `app/ponto/precedencia.py:244-271`, `app/ponto/precedencia.py:558-580`.

**Produtor real:** o agendamento de férias admite sobreposição às folgas existentes, preservando as linhas suprimidas. `app/ferias/models.py:432-449`, `app/ponto/precedencia.py:558-580`.

Quando `ja_folga=True`, o aceite pula `checar_declaracao` e, portanto, o veto de precedência. A pergunta de folga e as demais respostas vivas podem ser encerradas como se o dia tivesse sido decidido por folga. `app/chamados/services/validacao.py:591-668`, `app/ponto/services/declarar_dia.py:128-132`.

Além disso, a cura da volta 2 verifica `CelulaDia.trabalha`, sem exigir que o dia tenha deixado de acusar. O contador específico de Cadastro x Realidade continua exigindo `estado == VALIDADA`, enquanto a pergunta validada e materializada retorna `RESOLVIDA`. O item 4 do aval permanece sem garantia nesse ramo. `app/chamados/services/validacao.py:636-649`, `app/chamados/models.py:3714-3716`, `app/chamados/services/vigia_fio.py:271-272`.

Quantidade afetada [nao verificado].

### B5 — BLOQUEIA. O detalhe mantém os cartões das irmãs desatualizados

**Produtor real:** o botão individual do detalhe utiliza HTMX com substituição exclusiva do cartão clicado. A resposta renderiza somente aquela pergunta. `app/templates/chamados/partials/_pergunta_card.html:109-115`, `app/chamados/views.py:407-447`.

O aceite agora encerra várias perguntas. Os cartões vizinhos permanecem exibindo as respostas e os botões anteriores, embora tenham sido encerrados pelo primeiro clique. É uma regressão visual decorrente da ampliação do alcance do ato. `app/chamados/services/validacao.py:523-548`, `app/chamados/services/validacao.py:624-626`.

O modal já renderiza novamente o fio completo. `app/chamados/services/fio.py:866-870`.

## Fila

- **F1 — FILA.** A Central pode oferecer o aceite da principal quando outra pergunta viva do dia tem pendência administrativa ou divergência de data. A porta recusa corretamente o ato inteiro e informa o motivo. A oferta continua baseada na pergunta individual. `app/chamados/services/fio.py:480-494`, `app/chamados/services/validacao.py:604-614`.

- **F2 — FILA.** O recálculo de folga em competência sem TXT permanece sujeito ao processamento após commit. Uma falha nesse processamento pode deixar o fechamento desatualizado após o sucesso do aceite. Esse comportamento vem da porta de fechamento utilizada pela O121. Falha efetiva em produção [nao verificado]. `app/escala/folgas.py:466-467`, `app/ponto/portas/celula.py:1450-1462`, `app/ponto/services/fechamento.py:2319-2352`, `app/ponto/services/fechamento.py:2385-2399`.

- **F3 — FILA.** O memo introduzido na volta 2 atende Central e modal. O detalhe continua consultando a testemunha individualmente por cartão, sem compartilhar o memo. `app/chamados/services/fio.py:533-551`, `app/chamados/services/fio.py:710-711`, `app/chamados/templatetags/chamados_tags.py:161-166`.

- **F4 — FILA.** O lote misto de horário e folga devolve os avisos no JSON, mas a interface apresenta somente a contagem quando alguma validação teve sucesso. O motivo específico do aceite individual fica omitido nesse resultado misto. `app/chamados/views_cobrar.py:227-235`, `app/templates/chamados/partials/_lista_chamados.html:154-168`.

## 1. Escritores, leitores e significados

| Campo | Escritores e leitores conferidos |
|---|---|
| `resposta_colab`, `respondida_em` | Resposta humana, resposta automática, recuperação pela trilha e reabertura. A leitura composta alimenta a tela e o C6. `app/chamados/services/disputa_emissao.py:1700-1740`, `:1834-1892`, `:1934-1975`, `app/chamados/models.py:5150-5163`. |
| `FOLGA_CONTESTA` | Opção das perguntas de horário de entrada, saída e intervalo. O reconhecimento compara o código gravado. `app/chamados/catalogo/perguntas.py:47-61`, `:123-137`, `app/chamados/services/validacao.py:518-520`. |
| `validada_em`, `validada_por` | `_carimbar_validacao` grava o aceite e sua linha `VALIDACAO`. Nova resposta, devolução e reabertura podem desfazê-lo. C6, estado e apresentação leem a composta. `app/chamados/services/validacao.py:164-180`, `:314`, `app/chamados/services/disputa_emissao.py:1713-1715`, `:1834`, `app/chamados/juizes.py:1599-1602`. |
| `materializada_em`, `materializada_por`, `via_resolucao` | `_escrever_carimbo`, pelas portas do modelo. `admin_decidiu` representa encerramento administrativo, inclusive sem batida. `app/chamados/models.py:3724-3742`, `:3796-3800`, `:3950-3984`. |
| `pendencia_admin`, `recusa_motivo` | Materialização de horário inconclusiva e resposta de escape. A guarda visual e a escrita de folga agora consultam a pendência. `app/chamados/services/materializacao.py:1607-1609`, `app/chamados/services/disputa_emissao.py:1719-1732`, `app/chamados/services/validacao.py:604-610`. |
| `data_evento`, `conversa`, `data_conferida_em` | Nascimento, reapontamento e rechaveamento passam pela escrita do dia do fato. A conferência administrativa autoriza a divergência. `app/chamados/models.py:3432-3463`, `app/chamados/services/fio.py:1186-1193`, `:1486`, `app/chamados/services/validacao.py:1254-1260`. |
| `FolgaDia` | Escritores manual e de calendário. O juiz da precedência distingue folga da pessoa e folga vinculada ao calendário. `app/escala/folgas.py:333-336`, `:540-545`, `app/ponto/precedencia.py:244-271`. |
| `CelulaDia.trabalha`, DNA e carimbos de regeneração | A porta de regeneração é a escritora. O aceite verifica se resta célula em trabalho. `app/ponto/portas/celula.py:359-375`, `app/chamados/services/validacao.py:636-649`. |
| Competência, TXT, tranca e holerite | A competência vem da janela do fato. K6 lê a exportação vigente e K9 agrega o holerite publicado da pessoa. `app/ponto/services/fechamento.py:1993-2000`, `:2026-2074`, `app/folha/export.py:700-739`. |

Os carimbos são instantes. `data_evento` representa o dia do turno nas perguntas de fato e o dia civil da emissão nas conversas. A seleção das irmãs exclui conversas, mas a principal ainda é interpretada diretamente por `data_evento`. Produtor de conversa com resposta legal `FOLGA_CONTESTA` [nao verificado]. `app/chamados/juizes.py:346-350`, `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/validacao.py:588-597`.

## 2. Demais leitores da guarda e da testemunha

| Leitor | Efeito |
|---|---|
| Modal e detalhe | Oferecem o rótulo **Aceitar folga do dia**. `app/chamados/templatetags/chamados_tags.py:212-214`, `:296-313`. |
| Central | Pode publicar destino `com_botao` para a folga. `app/chamados/services/fio.py:547-554`, `app/chamados/services/tarefa_do_dia.py:1054-1073`. |
| Resolver dia | Exige `aplicavel` ou `ja_satisfeita`. A folga permanece fora da validação de horário. `app/colaboradores/services/calendario.py:126-133`. |
| Contador BUG-PAR | Continua utilizando a testemunha genérica e suas categorias K6. `app/chamados/services/materializacao.py:373-386`. |
| Explicador | Usa os estados de recusa para explicar se houve efeito. `app/chamados/services/explicador.py:121-131`. |
| Guarda de espera e plantio | Consulta o derivador de horário compartilhado. `app/chamados/services/materializacao.py:843-866`. |

## 3. Matriz tela × porta

| Estado | Resultado |
|---|---|
| Aplicável | Guarda permite. A declaração efetiva permanece sujeita à porta do dia. `app/chamados/services/fio.py:494`, `app/chamados/services/validacao.py:615-623`. |
| Inválida | Folga liberada. Horário inválido barrado. `app/chamados/services/fio.py:488-493`. |
| Espera | Guarda esconde. A resposta de folga retorna do derivador antes da lógica de espera de horário. `app/chamados/services/fio.py:485-487`, `app/chamados/services/materializacao.py:711-715`. |
| Indisponível | Guarda esconde. Falha efetiva desse leitor durante um POST de folga [nao verificado]. `app/chamados/services/fio.py:470-487`. |
| Competência entregue | A entrada genérica recusa. A individual aplica a autorização da O121. `app/chamados/services/validacao.py:820-823`, `app/docs/PROMPTS.md:4179`. |
| Sem dia do fato | Recusa antes do carimbo. `app/chamados/services/materializacao.py:902-904`. |
| Pendência administrativa | Principal e irmãs vivas vetam a escrita. Divergência visual residual em F1. `app/chamados/services/validacao.py:604-610`. |
| Já folga | Aceita sem criar outra `FolgaDia`. Relavra quando encontra trabalho. `app/chamados/services/validacao.py:631-667`. |
| Férias | Folga nova consulta a precedência. Folga preexistente apresenta B4. `app/ponto/services/declarar_dia.py:128-132`, `app/chamados/services/validacao.py:615-623`. |
| Holerite publicado | Veto no estado consultado. Corrida demonstrada em B3. `app/ponto/services/fechamento.py:2067-2068`. |
| TXT gerado | Individual permitido quando ausentes os vetos da O121. Tranca e GUARDA_COMPETENCIA com TXT impedem o ato. `app/ponto/services/fechamento.py:2059-2074`. |

## 4. Outras perguntas e atomicidade

- **Mesma folga, viva e respondida:** recebe `VALIDACAO` com autor e fechamento administrativo. `app/chamados/services/validacao.py:529-534`.
- **Hora ou resposta divergente, viva e respondida:** recebe `RECUSA` com o texto anterior e autor, depois `SILENCIO`. A resposta vigente é limpa. `app/chamados/services/validacao.py:537-547`, `app/chamados/services/disputa_emissao.py:1834-1892`.
- **Muda:** segue pela porta de encerramento do dia, com SILENCIO quando ainda estiver viva no momento do fechamento. `app/ponto/services/veredito_celula.py:217-232`.
- **Outro dia, conversa ou pergunta morta:** fica fora da seleção das irmãs. `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/validacao.py:596-604`.

A hora recusada permanece no histórico, sem plantio de batida. O último SILENCIO produz `silencio_decidido`, sem ação de responder novamente. O ajudante utiliza diretamente a reabertura, evitando a porta que envia o aviso de resposta recusada. `app/chamados/services/tarefa_do_dia.py:180-194`, `app/chamados/services/validacao.py:537-547`, `:1180-1195`.

Recusa da reabertura, falha da relavratura e recusa da declaração desfazem os carimbos e atos das irmãs pelo rollback. A auditoria geral admite falha de registro, e o recálculo ordinário apresenta a ressalva F2. `app/chamados/services/validacao.py:626-655`, `:683-690`, `app/core/auditoria.py:17-27`.

## 5. Ordem das travas e concorrência

| Concorrência | Resultado |
|---|---|
| Dois cliques individuais | Empresa → Colaborador → Disputas → Chamados → Perguntas. A segunda validação relê o estado vigente. `app/chamados/services/validacao.py:830-882`, `:599-603`, `app/chamados/models.py:3239-3256`. |
| Clique × resposta do colaborador | Compartilham a trava do colaborador. A resposta posterior ao encerramento é recusada pelo C6. Permanece B1 para a resposta alterada antes do POST. `app/chamados/services/disputa_emissao.py:1656-1691`. |
| Clique × geração do TXT | Compartilham a trava de Empresa. A antiga validação coletiva de folga sai antes da escrita. `app/folha/views.py:163`, `app/chamados/services/validacao.py:820-834`. |
| Clique × publicação/tranca | B3. |
| Clique × foto automática do calendário | A variante aditiva trava Empresa e Colaborador. A variante comum começa pela trava do vínculo. Serialização integral com o aceite [nao verificado]. `app/escala/folgas.py:251-284`. |

## 6. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Reconhecimento da folga, C6 e K6 reutilizados. `app/chamados/services/validacao.py:518-520`, `:585`, `:604`. |
| Segundo escritor | Reutiliza as portas de validação, reabertura, carimbo e declaração. `app/chamados/services/validacao.py:523-548`, `:668-669`. |
| Relógio fora da borda | A compensação RECUSA/SILENCIO utiliza os instantes sob trava e o juiz do último ato. `app/chamados/services/disputa_emissao.py:1855`, `app/chamados/models.py:5219-5264`. |
| Derivação paralela | A testemunha ainda deriva o estado de horário para uma decisão de folga. A divergência de alcance permanece em F1 e B4. `app/chamados/services/materializacao.py:1035-1041`. |
| Teste que não morde | Os testes das demais guardas injetam estados e o teste de desempenho restringe sua captura às fontes K9. `app/chamados/tests/test_o199_botao_da_folga.py:567-574`, `:754-796`. |
| Ordem de trava | Ordem individual corrigida. Pendência B3. |
| Campo com dois significados | Dia civil e dia do turno discriminados por `conversa`. `app/chamados/juizes.py:346-350`. |
| Pouso antes do pré-requisito | Dependência da O121 demonstrada. Ancestralidade e pouso efetivo [nao verificado]. `app/chamados/services/materializacao.py:905-909`, `app/escala/folgas.py:422-470`. |

## 7. Aval x_3

| Item | Veredito |
|---|---|
| (1) | **Parcial.** Guarda de folga recuperada e demais vetos visuais preservados. Pendência da principal e das irmãs conferida na escrita. Permanecem B2 e B3. `app/chamados/services/fio.py:480-494`, `app/chamados/services/validacao.py:604-614`. |
| (2) | **Parcial.** Rótulo correto e tradução da recusa pelo service. B1 e B5 permanecem. `app/chamados/templatetags/chamados_tags.py:212-214`, `app/chamados/services/acoes_disputa.py:68-74`. |
| (3) | **Implementado no caminho ordinário.** Há testes de clique único, fechamento das irmãs, rollback e rejeição de horário inválido. Execução RED/verde [nao verificado]. `app/chamados/tests/test_o199_botao_da_folga.py:196-270`, `:319-341`, `:539-565`. |
| (4) | **Incompleto.** Relavratura acrescentada, porém permanece B4. `app/chamados/services/validacao.py:631-655`, `app/chamados/services/vigia_fio.py:271-272`. |
| (5) | **Parcial.** Validação coletiva de folga barrada. A medida e lista das escalas antigas infratoras entre as 291 respostas estão [nao verificado]. A obra dona consta em `app/docs/BACKLOG.md:2993`. |

Deploy, smoke real e recontagem após o aceite [nao verificado]. [nao verificado]

## 8. Desenho x_4

O desenho (iii) está implementado quanto ao ajudante único, utilização nos dois ramos, seleção do mesmo dia, sequência RECUSA/SILENCIO e rollback. `app/chamados/services/validacao.py:523-548`, `:593-690`.

As diferenças relevantes são a autorização da folga pelo conteúdo encontrado durante o POST, o tratamento especial da folga preexistente com relavratura e a persistência do cartão desatualizado no detalhe. B1, B4 e B5. `app/chamados/services/validacao.py:818-859`, `:631-655`, `app/chamados/views.py:416-447`.

Os REDs descritos no desenho têm cobertura estática dos casos principais. Execução dos onze REDs e dos mutantes propostos [nao verificado].

## 9. Consultas adicionais

Com Empresa carregada, o primeiro acesso às fontes da guarda, por pessoa e competência, tem o seguinte custo estrutural.

| Situação | Consultas da guarda |
|---|---:|
| Sem registro de TXT | 2 |
| TXT vigente fora da guarda fixa | 4 |
| TXT vigente na guarda fixa, sem veto anterior | 9 |

Fontes do cálculo em `app/folha/export.py:700-739`, `app/folha/models.py:203-226`, `app/ponto/services/fechamento.py:1894-1917`, `:2049-2074`.

Na volta 2, a Central e o modal compartilham essas leituras pelo memo. Para as demais perguntas da mesma pessoa e competência, o acréscimo dessas fontes é **zero consultas**. O detalhe continua pagando por cartão. `app/chamados/services/fio.py:533-551`, `:710-711`, `app/ponto/services/fechamento.py:2054-2074`, `app/chamados/templatetags/chamados_tags.py:166`.

O total efetivo das páginas, incluindo carregamentos de relações e outros juízes, permanece [nao verificado]. O teto declarado do modal é 1238 consultas. `app/chamados/tests/test_selo_teto_modal.py:187`.

## 10. Achados da volta 1

| Achado x_5 | Situação neste hash |
|---|---|
| B1 — Aceite coletivo | **Corrigido.** Recusa explícita s

[truncado em 20000 de 24160 caracteres]

## 22/12 14:44 · sessao 35345c43f164 · O121 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: garantir a estabilidade dos insumos entre os ensaios | onde: app/ponto/services/veredito_celula.py:477

## 1. BLOQUEIA — a grade reaproveitada pode ficar desatualizada

O histórico de batidas é carregado uma vez, mas cada grade consulta novamente outros insumos, inclusive células, escalas, DNA, folgas e justificativas. A condição `not flips` garante igualdade dos tipos candidatos, sem garantir igualdade desses insumos. (`app/ponto/services/veredito_celula.py:403-409`, `app/escala/utils.py:1439-1444`, `app/escala/utils.py:1566-1586`, `app/escala/utils.py:1322-1324`)

**Contraexemplo pelo código, com produtor real.**

1. Dia de trabalho com todos os marcos preenchidos, uma batida órfã adicional e batidas manuais. A primeira grade é imperfeita, sem faltantes e sem flips. (`app/escala/utils.py:1990-2015`, `app/ponto/services/simular_dia.py:12-24`, `app/ponto/services/veredito_celula.py:428-434`)
2. Entre os ensaios, o DP aprova uma justificativa pendente. Existe produtor real que aprova mesmo sem materializar saída. (`app/ponto/services/justificativa.py:385-445`)
3. Antes do diff, a segunda grade encontraria a justificativa aprovada, limparia as órfãs e devolveria sucesso sem novas batidas. (`app/escala/utils.py:1322-1324`, `app/escala/utils.py:1386-1391`, `app/ponto/services/veredito_celula.py:478-479`, conforme o fluxo anterior fornecido)
4. Depois do diff, a grade inicial é reaproveitada. Como não há faltantes, nenhuma batida candidata nasce, não há terceiro ensaio e o resultado é `dia ambiguo`. (`app/ponto/services/veredito_celula.py:477-489`)
5. O GET publica essa recusa e esconde Trabalhou. O produtor pode intercalar com a leitura do calendário, que chama o ensaio sem adquirir a trava do colaborador. (`app/colaboradores/views.py:2131-2146`, `app/colaboradores/services/calendario.py:203-227`, `app/templates/ponto/partials/_veredito_dia.html:54-58`)

**Classificação:** regressão de resultado demonstrável pelo fluxo do código. Ocorrência dessa intercalação em produção [nao verificado].

## 2. Produtores, leitores e significado

| Valor | Produtor | Leitor e significado |
|---|---|---|
| `marcos`, `pausas` | `montar_dna` congela o cadastro. `_marcos_do_dia` extrai o DNA ou consulta a escala vigente. | O decisor de flip recebe quatro posições. O preenchimento recebe todas as pausas. `app/ponto/management/commands/gerar_celulas.py:88-109`, `app/ponto/services/veredito_celula.py:27-54` |
| `marcos0` e `m1` | Construtor da régua da grade. | `dia_perfeito` verifica os tipos e `_faltantes_e_ocupantes` identifica os marcos pelos pares tipo/hora. `app/escala/utils.py:1944`, `app/ponto/services/simular_dia.py:12-24`, `app/ponto/services/veredito_celula.py:437-449` |
| `dd0` e `dd1` | Alinhamento, conservação das órfãs e aplicação das coberturas. | O ensaio lê `tipo_dia`, `celulas`, `orfas`, `missing`, `tipo_real` e ocupantes. `app/escala/utils.py:1939-2030`, `app/ponto/services/veredito_celula.py:411-415`, `app/ponto/services/simular_dia.py:12-24` |
| `_ocupantes_ensaio` | A grade registra as instâncias efetivamente casadas aos marcos. | `_novas` utiliza o horário e tipo do ocupante para completar a pausa. `app/escala/utils.py:1881-1884`, `app/escala/utils.py:2227-2228`, `app/ponto/services/veredito_celula.py:447-463` |
| `flips`, `base` e `novas` | `decidir_tipo_estrito`, `com_flips` e `_novas`. | O próprio juiz julga os candidatos. Tela e POST consomem o vencedor. `app/ponto/services/veredito_celula.py:427-491`, `app/ponto/services/simular_dia.py:27-36` |
| Batidas reais | `registrar_batida` cria. `anotar` altera campos. `flip_tipo` encaminha a inversão a essa porta. | `batidas_apuraveis` exclui retratadas. O ensaio ordena e recorta o histórico. `app/ponto/registro_batida.py:223-225`, `app/ponto/registro_batida.py:343-380`, `app/ponto/services/flip_batida.py:75-83`, `app/ponto/turnos.py:3019-3029` |

Os significados da régua publicada e da cadeia de marcos cadastrados são distintos e continuam explícitos no consumidor. (`app/ponto/services/veredito_celula.py:419-449`)

## 3. Equivalência entre os ensaios

| Situação | Resultado da verificação |
|---|---|
| Sem flips, insumos estáveis | Equivalente. A lista candidata preserva as mesmas instâncias e ordem. `app/ponto/services/simular_dia.py:27-36` |
| Dia inicialmente perfeito | Equivalente. O retorno antecipado acontece antes da alteração. `app/ponto/services/veredito_celula.py:414-415` |
| Eco de flush | Equivalente com histórico estável. O produtor recalcula `_eco_flush` a cada pareamento. Havendo flips, inclusive o candidato vazio continua sendo julgado. `app/ponto/turnos.py:362-382`, `app/ponto/turnos.py:1906-1907`, `app/ponto/services/veredito_celula.py:472-477` |
| Carimbos de intrajornada e papel da ata | O pareador escreve esses atributos nas cópias utilizadas por segmento. `app/ponto/turnos.py:1304-1314`, `app/ponto/turnos.py:1950-1965` |
| Relógio | O mesmo `agora` chega às grades. O dia civil deriva desse instante. `app/ponto/services/veredito_celula.py:407-409`, `app/escala/utils.py:2535-2544`, `app/chamados/veredito_lavrado.py:95-104` |
| Memo | O memo dos fechamentos pertence à oferta. O ensaio não o recebe. O cache das razões das órfãs é local à montagem e essas razões não participam de `dia_perfeito`. `app/colaboradores/services/calendario.py:201-216`, `app/escala/utils.py:1036-1058`, `app/ponto/services/simular_dia.py:12-24` |
| Lavra intercalada | A grade produz uma ata em cópia da célula e consulta novamente as atas gravadas. O escritor real da ata é `lavrar_veredito`. Divergência adicional causada especificamente por uma lavra concorrente [nao verificado]. `app/escala/utils.py:2060-2078`, `app/ponto/portas/celula.py:1743-1752` |

## 4. Tela, POST e isolamento dos resultados

Há dois chamadores de produção de `simular_trabalhou` encontrados.

- Calendário, com histórico previamente carregado pela tela. (`app/colaboradores/services/calendario.py:205-211`, `app/colaboradores/services/calendario.py:440-444`)
- `veredito_celula`, que lê sob a trava e recebe o POST avulso ou em lote. (`app/ponto/services/veredito_celula.py:514-547`, `app/ponto/views.py:3630-3633`)

A decisão geométrica continua compartilhada. A equivalência com insumos estáveis permanece coberta pelo teste de integração que compara os candidatos da oferta e da escrita. (`app/ponto/tests/test_veredito_view.py:391-427`)

Os retornos contêm listas mutáveis, referências às batidas reais nos flips e objetos sintéticos nas novas marcas. O GET consulta esses valores, enquanto o POST pode modificar a instância real por `flip_tipo`. Cada chamada produz seu próprio resultado. Contaminação do outro resultado pelos consumidores atuais [nao verificado]. (`app/ponto/services/veredito_celula.py:467-491`, `app/colaboradores/services/calendario.py:212-227`, `app/ponto/services/flip_batida.py:32-35`, `app/ponto/registro_batida.py:363-380`)

## 5. Selo de custo

**O selo morde.**

- Mede o GET autenticado da rota real, envolvendo `simular_trabalhou` com `wraps`. (`app/core/tests/test_selo_performance.py:343-349`, `app/core/tests/test_selo_performance.py:467-481`)
- Confere exatamente quais dias foram ensaiados. Se a oferta parar de ensaiar, a comparação falha. (`app/core/tests/test_selo_performance.py:479-480`)
- Cobra os dois acessos e a inclinação entre eles. Com os números declarados, o cálculo é `max(0, 5, 15, 20) = 20`. (`app/core/tests/test_selo_performance.py:260`, `app/core/tests/test_selo_performance.py:483-493`)
- A retirada de uma grade redundante confere com o fluxo alterado. As contagens efetivas de 60 e 100 consultas permanecem [nao verificado]. (`app/ponto/services/veredito_celula.py:477`, `app/core/tests/test_selo_performance.py:283-288`, `PLANO_PISCADA.md:145`)

Os novos testes de contagem e eco mordem alterações no controle dos ensaios, mas utilizam uma grade substituta. A equivalência sob alteração concorrente do banco permanece descoberta. (`app/ponto/tests/test_resolver_passa_na_frente.py:442-454`, `app/ponto/tests/test_resolver_f1a.py:865-952`)

## 6. FILA — derivação paralela preexistente

`_abs_marcos` encadeia os instantes e resolve a virada da meia-noite por conta própria. Já existe uma autoridade para esse encadeamento, `encadear_marcos`, consumida por `cadeia_do_dia`. As duas implementações estão no caminho real do ensaio. Divergência de resultado entre elas [nao verificado]. (`app/ponto/services/veredito_celula.py:57-80`, `app/ponto/services/veredito_celula.py:419`, `app/escala/utils.py:331-364`, `app/escala/utils.py:1791-1792`)

A duplicação é anterior ao corte apresentado, portanto fica em FILA.

## 7. Demais classes de reprovação

- **Segundo juiz:** nenhum introduzido. O ensaio continua consultando `grade_dia` e `dia_perfeito`. (`app/ponto/services/veredito_celula.py:406-415`)
- **Segundo escritor:** nenhum introduzido. A materialização continua pelas portas existentes. (`app/ponto/services/veredito_celula.py:572-594`)
- **Ordem de trava:** preservada no ato humano, entrega antes do colaborador. (`app/ponto/services/veredito_celula.py:514-524`)
- **Campo com dois significados:** nenhuma alteração de contrato introduzida no retorno da grade. (`app/ponto/services/simular_dia.py:5-24`)
- **Dinheiro errado, alteração indevida de competência exportada ou corrupção persistida:** [nao verificado].

A prioridade é fechar a regressão de releitura demonstrada no item 1 e selá-la pelo produtor real. (`app/ponto/services/veredito_celula.py:477`, `app/ponto/services/justificativa.py:442-445`)

Autenticação do hash contra o Git, execução dos testes e dados de produção [nao verificado]. A revisão foi exclusivamente por leitura da cópia e do diff fornecido. [nao verificado]

## 22/12 14:10 · sessao cbf1865b3367 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: sessao executar RED-CERTO, suite inteira e verificacao final | onde: app/chamados/services/validacao.py:818

## Construção

| Decisão | Alteração |
|---|---|
| D1 | Folga exige aceite individual, com recusa anterior às travas da porta. A Central reconta as respostas ainda vivas. `app/chamados/services/validacao.py:818`, `app/chamados/views_cobrar.py:231` |
| D2 | Pendência administrativa e data em disputa impedem o aceite antes do carimbo. `app/chamados/services/validacao.py:603`, `app/chamados/services/fio.py:488` |
| D3 | Folga preexistente com célula de trabalho aciona a relavra compartilhada com `lancar_folga`. Recusa ou falha desfaz o ato. `app/chamados/services/validacao.py:630`, `app/escala/folgas.py:491` |
| D4 | Alvo `u163_pula_k6` atualizado. Outros dois alvos já quebrados na base foram corrigidos. `app/chamados/tests/bug_par_mutantes.py:116`, `:153`, `:158` |
| D5 | Ocultação da mensagem de escape no modal de folga. `app/templates/chamados/partials/modal_fio.html:241`, `:265` |
| D6 | Memo de competência compartilhado durante cada leitura do fio e da lista. `app/chamados/services/fio.py:533`, `:586`, `app/chamados/services/materializacao.py:906` |

## Chamadores

| Chamador | Tratamento |
|---|---|
| `app/chamados/services/fio.py:1008` | Clique individual, já informa `ato_humano=True` para folga. |
| `app/chamados/views.py:537` | Clique individual, já informa `ato_humano=True` para folga. |
| `app/chamados/services/acoes_disputa.py:27` | Encaminha a opção e traduz a recusa em aviso. |
| `app/chamados/services/acoes_disputa.py:466` | Correção de horário. |
| `app/ponto/services/veredito_celula.py:343` | Ato restrito à pergunta de horário. |
| `app/api/foto_recebida.py:96` | Validação automática sujeita à recusa. |
| `app/chamados/views_cobrar.py:226` | Lote sujeito à recusa. |
| `app/chamados/management/commands/validar_classe_a.py:132` | Comando sujeito à recusa. |
| `app/chamados/services/declaracao_texto.py:747` | Aplicação de declaração sujeita à recusa. |
| `app/chamados/services/validacao.py:1353` | Lote classe A sujeito à recusa. |
| `app/chamados/services/vigia_fio.py:271` | Leitor do estado da pergunta. |

## RED-CERTO

Foram acrescentados 13 testes. A tabela indica o motivo esperado do RED. Execução com banco e morte dos mutantes [nao verificado]. [nao verificado]

| Decisão | RED em `app/chamados/tests/test_o199_botao_da_folga.py` |
|---|---|
| D1 | `:576` aceite sem autorização chega à escrita; `:594` lote aceita folgas indevidamente; `:625` contagem inclui resposta encerrada. |
| D2 | `:648` pendência principal ignorada; `:661` pendência da irmã ignorada; `:674` divergência de data permite clique. |
| D3 | `:700` célula continua trabalho e folha antiga; `:718` relavra barrada permite aceite; `:731` falha mensal não impede aceite; `:740` célula editada permanece trabalho. |
| D4 | `:800` alvo literal ausente ou ambíguo. |
| D5 | `:745` modal exibe mensagem de escape. |
| D6 | `:754` quatro perguntas repetem consultas das fontes de competência. |

### D7

Testes antigos ajustados para declarar o ato humano, com suas asserções preservadas em `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py`.

- Aceite decide o dia — `:149`.
- Aceite fecha o chamado — `:164`.
- Quatro irmãs e repetição dos aceites — `:192`, `:201`.
- Recusa do juiz — `:224`.
- Casca apresenta recusa e sucesso — `:301`, `:312`.

Os dois testes de recusa genérica com TXT passam a exigir o novo estado e a mensagem de aceite individual. A asserção do K6 da testemunha foi preservada. `app/chamados/tests/test_o199_botao_da_folga.py:211`, `:449`.

**Pendências fora de ARQUIVOS:**

- `app/chamados/tests/test_implausivel_exige_motivo.py:216` precisa informar `ato_humano=True` para conservar o cenário de aceite.
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1647` exige a antiga mensagem de recusa por competência entregue. A nova recusa anterior ao K6 exige adequação da expectativa em `:1649`.

Esses arquivos permanecem sem edição por determinação expressa do brief. A consequência prevista é falha desses testes na inteira [nao verificado]. [nao verificado]

## Dia que ainda acusa

A relavra corrige a célula de trabalho e encaminha o efeito mensal pela rotina existente. Em competência com TXT, a lavra mensal ocorre dentro do ato e propaga falhas. `app/escala/folgas.py:438`, `app/ponto/services/fechamento.py:2318`.

Ainda pode haver acusação por fato independente, como trabalho em dia coberto por ausência aprovada. `app/ponto/supra_juiz.py:486`.

A classificação especial de folga contestada do vigia exige `VALIDADA`. A pergunta aceita e materializada fica `RESOLVIDA`. Assim, eventual acusação restante depende dos destinos existentes de Cadastro x Realidade e Pauta DP. Sem destino reconhecido, pode alcançar o contador `fio_morto`. `app/chamados/models.py:3714`, `app/chamados/services/vigia_fio.py:271`, `:273`, `:438`. Ocorrência em produção [nao verificado].

## Conferência estática

- AST e compilação dos nove arquivos Python alterados concluídas.
- Os 44 alvos de `bug_par_mutantes.py` ocorrem exatamente uma vez, dentro das funções indicadas, e suas fontes mutadas compilam. `app/chamados/tests/test_o199_botao_da_folga.py:800`.
- Os seis patches abaixo compilam em memória nos respectivos arquivos Python.
- `git diff --check` concluído. RED, verde, teto de consultas e inteira [nao verificado]. [nao verificado]

LEI-AKITA origem=app/chamados/services/validacao.py:818, testemunha=app/chamados/services/fio.py:478, RED=app/chamados/tests/test_o199_botao_da_folga.py:576, quem-mais-le=app/chamados/services/acoes_disputa.py:27, juizes novos=0, padrao=Single Writer Principle

## Mutantes

Patches da cura para a versão mutada, com três linhas de contexto. Execução pela sessão [nao verificado].

### D1 — Retirar a exigência individual e restaurar a contagem antiga

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -816,10 +816,6 @@
     par = None
     folga_avulsa = ato_humano and not somente_pergunta
     resposta_de_folga = _e_aceite_de_folga(perg)
-    if resposta_de_folga and not ato_humano:
-        return {'ok': False, 'estado': 'folga_exige_aceite_individual',
-                'msg': 'Aceite a folga do dia no chamado, com um clique por dia.',
-                'erros': []}
     if folga_avulsa and not resposta_de_folga:
         return {'ok': False, 'estado': 'resposta_mudou',
                 'msg': 'A resposta de folga mudou. Recarregue a pergunta.', 'erros': []}
--- a/app/chamados/views_cobrar.py
+++ b/app/chamados/views_cobrar.py
@@ -228,11 +228,8 @@
             validadas += 1
         elif resultado.get('tipo') == 'aviso':
             avisos.append(resultado['msg'])
-    ids_pendentes = {p.pk for p in pendentes}
-    ainda_pendentes = sum(p.pk in ids_pendentes and _pergunta_respondida(DecisaoPergunta.composta(p))
-                          for p in _vivas_de(d))
     return JsonResponse({'ok': validadas > 0, 'validadas': validadas,
-                         'avisos': avisos, 'pendentes': ainda_pendentes})
+                         'avisos': avisos, 'pendentes': len(pendentes) - validadas})
 
 
 # A SEGUNDA COPIA DO MOTIVO SAIU DAQUI (02/10). Havia DUAS strings `MOTIVO_FORA_DE_A` com textos
```

### D2 — Retirar as guardas administrativa e de divergência de data

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -601,16 +601,6 @@
                 p.disputa.chamado_id, p.chamado_destino_id, *(p.chamados_relacionados_ids or ()))],
             abertas_do_colaborador=True, perguntas=[p.pk for p in perguntas])
         vivas = [p for p in candidatas if pergunta_viva(p)]
-        for p in [perg, *vivas]:
-            if p.pendencia_admin:
-                return {'ok': False, 'estado': 'folga_recusada',
-                        'msg': ('Nao aceitei a folga em %s: resolva a pendencia do admin da pergunta #%s (%s) '
-                                'no chamado.' % (dia_br, p.pk, p.recusa_motivo or p.get_pendencia_admin_display())),
-                        'erros': []}
-            motivo = _data_em_disputa(p)
-            if motivo:
-                return {'ok': False, 'estado': 'folga_recusada',
-                        'msg': 'Nao aceitei a folga em %s: %s.' % (dia_br, motivo), 'erros': []}
         if not ja_folga:
             pre = checar_declaracao(colaborador=colab, dias=[dia], tipo='folga', ato_humano=ato_humano)
             if not pre['aceitos']:
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -485,7 +485,7 @@
     if estado in {'espera_declarado_x_gravado', 'indisponivel',
                   'bloqueada_competencia_entregue', 'bloqueada_sem_dia_do_fato'}:
         return False
-    if estado in ('invalida', 'bloqueada_competencia', 'bloqueada_data'):
+    if estado in ('invalida', 'bloqueada_competencia'):
         from chamados.services.validacao import _e_aceite_de_folga
 
         # F6 continua permitindo o toque de horário. Para a folga, o estado
```

### D3 — Pular a relavra da folga preexistente

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -633,7 +633,7 @@
             from escala.servico_jornada import escala_vigente
 
             trabalho = CelulaDia.objects.filter(colaborador=colab, data=dia, trabalha=True)
-            relavrada = trabalho.exists()
+            relavrada = False
             if relavrada:
                 try:
                     ec = escala_vigente(colab, dia)
```

### D4 — Restaurar o alvo inexistente

```diff
--- a/app/chamados/tests/bug_par_mutantes.py
+++ b/app/chamados/tests/bug_par_mutantes.py
@@ -113,8 +113,8 @@
                              V + 'test_matriz_linha1_entregue_fora163_recusa_estado_proprio_esconde_validar'),
     # E4C-F4 (CORTE-U163-NO-K6): o antigo `f1_testemunha_sem_irma` virou mutante EQUIVALENTE (a guarda consulta toda
     # metade; a irma nao e mais procurada) e saiu (L-111). Em seu lugar, um mutante por sitio da cura.
-    'u163_pula_k6': (MAT, 'k6_consulta_a_pergunta', 'if p is None or p.motivo in _PAR_DO_INTERVALO:\n        return p is not None',
-                     'if p is None or p.motivo in _PAR_DO_INTERVALO:\n        return p is not None and not no_universo_163(p)',
+    'u163_pula_k6': (MAT, 'k6_consulta_a_pergunta', 'return p is not None and p.motivo in _PAR_DO_INTERVALO',
+                     'return p is not None and p.motivo in _PAR_DO_INTERVALO and not no_universo_163(p)',
                      K163 + 'test_RED_u163_par_entregue_l1_nada_grava'),
     'u163_l1_no_pendente': (MAT, 'respostas_intervalo_recusadas_paridade',
                             "        if e['estado'] in (BLOQUEADA_COMPETENCIA_ENTREGUE, BLOQUEADA_SEM_DIA_DO_FATO):",
```

### D5 — Restaurar a mensagem de escape

```diff
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -238,7 +238,7 @@
             <div style="border:1px solid #dc2626;background:#fef2f2;border-radius:5px;padding:6px 8px;margin-top:4px;">
               <div style="font-size:10px;color:#991b1b;font-weight:700;">&#9888; {{ perg.estado_aplicacao.detalhe }}</div>
             </div>
-            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' and not perg|e_aceite_de_folga %}
+            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' %}
             <div role="status" style="font-size:10px;color:#991b1b;margin-top:4px;">{{ perg.estado_aplicacao.detalhe }}</div>
             {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'ja_satisfeita' %}
             <div style="border:1px solid #0ea5e9;background:#f0f9ff;border-radius:5px;padding:6px 8px;margin-top:4px;">
@@ -262,7 +262,7 @@
             <div style="border:1px solid #dc2626;background:#fef2f2;border-radius:5px;padding:6px 8px;margin-top:4px;">
               <div style="font-size:10px;color:#991b1b;font-weight:700;">&#9888; {{ perg.estado_aplicacao.detalhe }}</div>
             </div>
-            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' and not perg|e_aceite_de_folga %}
+            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' %}
             <div role="status" style="font-size:10px;color:#991b1b;margin-top:4px;">{{ perg.estado_aplicacao.detalhe }}</div>
             {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'ja_satisfeita' %}
             <div style="border:1px solid #0ea5e9;background:#f0f9ff;border-radius:5px;padding:6px 8px;margin-top:4px;">
```

### D6 — Descartar o memo na consulta da autoridade

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -903,8 +903,7 @@
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            motivo = motivo_que_barra_ato_humano(colaborador, p.data_evento,
-                                                **({'memo': memo} if memo is not None else {}))
+            motivo = motivo_que_barra_ato_humano(colaborador, p.data_evento)
             if motivo:
                 return 'bloqueada_competencia', motivo
             continue
```

A cura está na cópia de construção. Certificação RED-CERTO e APROVA-DIFF [nao verificado].

## 22/12 14:03 · sessao 5d8679ba53b2 · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code medir D3 e certificar RED/mutantes | onde: app/core/tests/test_selo_performance.py:287

**D1 cumprida.** O reuso depende da lista inteira `flips` estar vazia. Entre as contas há somente leituras e preparação dos candidatos. O pareador reinicia `_eco_flush` a cada passagem. (`app/ponto/services/veredito_celula.py:411`, `app/ponto/turnos.py:365`, `:2491`).

**D2 executada.** 44 testes passaram no recorte local (`app/ponto/tests/test_resolver_f1a.py:62`).

| Caso | Grade antes | Depois |
|---|---:|---:|
| Preenchimento sem flip (`:865`) | 3 | 2 |
| Dia perfeito (`:879`) | 1 | 1 |
| Flip sem solução (`:890`) | 4 | 4 |
| Flip incompleto com eco (`:893`) | 3 | 3 |

RED observado pela contagem `3 != 2`. Os quatro casos conferem também o resultado do simulador. Os três últimos caracterizam comportamento preservado (`app/ponto/tests/test_resolver_f1a.py:865`).

**D3 construída.** O selo cobra as consultas por pendência e verifica os dias efetivamente ensaiados no GET medido. Teto original 55, constante nova 0. (`app/core/tests/test_selo_performance.py:260`, `:287`, `:444`). Contagens reais em banco [nao verificado].

### Mutante A

Reusar a grade inicial inclusive no candidato com flip. Morre pela contagem do caso sem solução e pela resposta divergente do flip incompleto (`app/ponto/tests/test_resolver_f1a.py:946`, `:948`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -474,7 +474,7 @@
         # Sem flips, a grade inicial ja julgou este candidato. Com flips,
         # ate o candidato vazio precisa rejulgar: o ensaio anterior pode
         # ter remarcado ecos de flush nas instancias compartilhadas.
-        m1, dd1 = _grade(base) if flips else (marcos0, dd0)
+        m1, dd1 = marcos0, dd0
         if _perfeito(m1, dd1):
             vencedor = (fl, []); break
         falt, ocupantes = _faltantes_e_ocupantes(m1, dd1)
```

### Mutante B

Repetir sempre a conta. Morre com `3 != 2` (`app/ponto/tests/test_resolver_f1a.py:877`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -474,7 +474,7 @@
         # Sem flips, a grade inicial ja julgou este candidato. Com flips,
         # ate o candidato vazio precisa rejulgar: o ensaio anterior pode
         # ter remarcado ecos de flush nas instancias compartilhadas.
-        m1, dd1 = _grade(base) if flips else (marcos0, dd0)
+        m1, dd1 = _grade(base)
         if _perfeito(m1, dd1):
             vencedor = (fl, []); break
         falt, ocupantes = _faltantes_e_ocupantes(m1, dd1)
```

AST e compile em memória passaram nos três arquivos autorizados. Medição D3, inteira e certificação final pendentes [nao verificado].

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:477, testemunha=app/ponto/services/simular_dia.py:5, RED=app/ponto/tests/test_resolver_f1a.py:877, quem-mais-le=app/colaboradores/services/calendario.py:207/:210; app/ponto/services/veredito_celula.py:547; app/chamados/tests/e3_lu3_apoio.py:156, juizes novos=0, padrao=fitness function / selo

## 22/12 13:55 · sessao aa76603a301f · O121 · construtor · origem=Code

RESUMO: achado | proximo: decidir sobre a mutacao em memoria | onde: app/ponto/turnos.py:1907

**D1 bloqueada.** O ensaio com flip altera instâncias compartilhadas entre `reais` e `historico`.

- `com_flips` preserva as instâncias das batidas sem flip (`app/ponto/services/simular_dia.py:35`).
- `_marca_ecos_flush` altera `b._eco_flush` antes da cópia do pareador (`app/ponto/turnos.py:365`, `:379`, `:1907`, `:1954`).
- Os ocupantes também podem referenciar essas instâncias (`app/escala/utils.py:1475`, `:1883`, `:2261`).

Ensaio isolado por AST reproduziu `_eco_flush` mudando de `True` para `False` após o flip (`app/ponto/turnos.py:351`).

AST e compile em memória passaram nos seis arquivos examinados. Parei conforme D1, sem editar arquivos. D2, D3, RED e mutantes pendentes.

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:474, testemunha=app/ponto/turnos.py:1907, RED=pendente, quem-mais-le=app/colaboradores/services/calendario.py:207, juizes novos=0, padrao=fitness function / selo

## 22/12 13:54 · sessao bd79126c20b2 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir os cinco bloqueios e conferir na volta 2 | onde: app/chamados/services/validacao.py:610

## Bloqueios

### B1 — BLOQUEIA. O aceite coletivo também entra pela validação em lote

O encerramento das irmãs ocorre independentemente de `ato_humano`. A entrada antiga `validar_inline` continua percorrendo todas as perguntas respondidas da disputa e chamando essa mesma porta.

**Produtor real:** botão de validação coletiva da Central, em `app/templates/chamados/partials/_lista_chamados.html:83`, servido por `app/chamados/views_cobrar.py:145-233`.

Com quatro respostas de folga, o primeiro aceite encerra as quatro. O laço subsequente pula as outras três, mas contabiliza somente uma validação. A resposta da Central anuncia três pendências que já foram encerradas. Além disso, o botão coletivo permite decidir vários dias da disputa.

**Onde:** `app/chamados/services/validacao.py:610-629`, `app/chamados/views_cobrar.py:223-233`, `app/templates/chamados/partials/_lista_chamados.html:156`.

Fere os itens 2 e 5 do aval.

### B2 — BLOQUEIA. A entrega e o aceite legado podem concorrer

O aceite avulso toma Empresa antes de Colaborador. O aceite legado não toma Empresa, embora agora consulte K6 e encerre todas as irmãs.

**Produtores reais:** `validar_inline`, que toma Colaborador em `app/chamados/views_cobrar.py:217`, e a geração do TXT, que toma Empresa em `app/folha/views.py:163` e registra a entrega em `app/folha/models.py:174-188`.

Existe a seguinte sequência:

1. O aceite legado consulta K6 e encontra a competência livre.
2. Outra transação registra o TXT.
3. O aceite continua gravando validações e encerramentos.

No ramo de folga preexistente, a porta conclui sem nova consulta de K6. No ramo de declaração nova, `_escrever_folga` dispensa a aquisição de Empresa quando encontra Colaborador travado. A regeneração pode posteriormente tentar adquirir Empresa, invertendo a ordem global.

**Onde:** `app/chamados/services/validacao.py:582-629`, `app/ponto/services/declarar_dia.py:211-223`, `app/ponto/portas/celula.py:293-297`, `app/folha/export.py:599-618`.

A ocorrência simultânea em produção está [nao verificado]. A falta de serialização está demonstrada pelo código.

### B3 — BLOQUEIA. A pendência do admin é respeitada pela tela e ignorada pela escrita

A guarda esconde o botão quando existe `pendencia_admin`. A porta de folga não consulta esse campo, nem na principal nem nas irmãs.

**Produtor real:** identificação inconclusiva do marco durante a materialização de horário, que grava `pendencia_admin` e `recusa_motivo`. Uma recusa posterior pode devolver a validação. A nova resposta do colaborador também conserva a pendência anterior.

**Onde:** `app/chamados/services/materializacao.py:748-757`, `app/chamados/services/materializacao.py:1603-1608`, `app/chamados/services/validacao.py:946-954`, `app/chamados/services/disputa_emissao.py:1701-1732`.

Assim, uma folga excluída da oferta individual pode ser validada como irmã pelo aceite de outra pergunta do dia. O teste acrescentado confere somente a guarda visual. [nao verificado]

**Onde:** `app/chamados/services/fio.py:480`, `app/chamados/services/validacao.py:528-531`, `app/chamados/tests/test_o199_botao_da_folga.py:564-571`.

Fere o item 1 do aval.

### B4 — BLOQUEIA. Folga preexistente pode encerrar o fio de um dia que continua acusando

A rota nova permite aceitar folga preexistente em competência com TXT livre. Nesse ramo, encerra as respostas e retorna antes de qualquer relavratura do dia.

**Produtor real:** a foto de calendário pode gravar `FolgaDia` enquanto a regeneração preserva a célula da competência exportada. A tela de escala chama o escritor dessa foto.

**Onde:** `app/escala/views.py:646`, `app/escala/folgas.py:333-358`, `app/ponto/portas/celula.py:352-357`.

O caminho novo encontra a foto, carimba a validação e encerra as perguntas. O classificador específico de Cadastro x Realidade exige `estado == VALIDADA`, mas o estado da pergunta validada e materializada é `RESOLVIDA`.

**Onde:** `app/chamados/services/validacao.py:588-627`, `app/chamados/models.py:3714-3716`, `app/chamados/services/vigia_fio.py:271-272`.

O item 4 do aval fica sem garantia nesse caminho. A quantidade de dias afetados está [nao verificado].

### B5 — BLOQUEIA. A mudança quebrou o alvo de um mutante existente

O mutante `u163_pula_k6` procura literalmente o corpo anterior de `k6_consulta_a_pergunta`. A expressão procurada saiu do código.

O executor exige exatamente uma ocorrência do alvo e lança `ValueError` quando ela falta.

**Onde:** `app/chamados/tests/bug_par_mutantes.py:116-118`, `app/chamados/tests/bug_par_mutantes.py:222-225`, `app/chamados/services/materializacao.py:885-891`.

É uma regressão demonstrável do instrumento de verificação do K6. Sua execução está [nao verificado].

## Fila

- **F1 — FILA.** O modal pode simultaneamente anunciar que a resposta de escape se resolve por Ausência e oferecer **Aceitar folga do dia**. O texto da testemunha ainda vem do derivador de plantio de horário. `app/chamados/services/materializacao.py:707-716`, `app/templates/chamados/partials/modal_fio.html:241-242`, `app/chamados/templatetags/chamados_tags.py:212-215`.

- **F2 — FILA.** A divergência entre o dia da pergunta e o dia do chamado produz `bloqueada_data`, mas a guarda permite o clique e a porta de folga usa diretamente `data_evento`. A divergência tem juiz próprio e conferência prevista. Quantidade de casos de folga nessa condição [nao verificado]. `app/chamados/services/fio.py:40-92`, `app/chamados/services/materializacao.py:187-196`, `app/chamados/services/validacao.py:585-590`.

- **F3 — FILA.** A consulta de impedimentos da O121 passa a ser repetida por pergunta, inclusive entre perguntas da mesma pessoa e competência. O custo cresce com o universo visitado. `app/chamados/services/fio.py:547`, `app/chamados/services/fio.py:705`, `app/ponto/services/fechamento.py:2049-2059`.

## 1. Escritores, leitores e significados

| Campo | Escritores e leitores |
|---|---|
| `resposta_colab`, `respondida_em` | Resposta humana, resposta automática e recuperação pela trilha. A reabertura limpa o par. A leitura composta alimenta C6 e a apresentação. `app/chamados/services/disputa_emissao.py:1701-1740`, `:1834-1887`, `:1934-1974`, `app/chamados/models.py:5150-5163`. |
| `validada_em`, `validada_por` | `_carimbar_validacao` escreve o aceite e a linha VALIDACAO. Devolução, resposta nova e reabertura desfazem a validação. C6, estado, porta e tela leem a composta. `app/chamados/services/validacao.py:162-179`, `:302-316`, `app/chamados/services/disputa_emissao.py:1713-1715`, `:1834`, `app/chamados/juizes.py:1599-1602`. |
| `materializada_em`, `materializada_por`, `via_resolucao` | Porta de carimbo do modelo, usada por `fechar_por_admin`. Representam o encerramento e sua via, podendo existir sem batida. C6, estado e testemunha leem esses campos. `app/chamados/models.py:3724-3742`, `:3950-3985`, `app/chamados/juizes.py:1612-1641`, `app/chamados/services/materializacao.py:996-1014`. |
| `data_evento`, `conversa` | Nascimento, reapontamento e rechaveamento usam a porta do dia do fato. Pergunta de fato guarda dia do turno. Conversa guarda dia civil do pedido. `app/chamados/models.py:3434-3455`, `app/chamados/services/fio.py:1180-1190`, `:1421-1480`. |
| Folga do dia | Foto manual e foto de calendário escrevem `FolgaDia`. O juiz considera a origem e o vínculo do dia. A declaração e o aceite leem essa autoridade. `app/escala/folgas.py:333-336`, `:534-554`, `app/ponto/precedencia.py:226-273`, `app/ponto/services/declarar_dia.py:61-95`. |

Os instantes de resposta, validação e encerramento são distintos do dia do turno. O recorte das irmãs respeita essa distinção mediante `conversa=False`. A principal ainda emprega diretamente `data_evento`. Produtor de conversa com resposta legal `FOLGA_CONTESTA` [nao verificado]. `app/chamados/juizes.py:346-350`, `app/ponto/services/veredito_celula.py:170-181`, `app/chamados/services/validacao.py:585`.

## 2. Outros leitores da guarda e da testemunha

| Leitor | Efeito |
|---|---|
| Modal e detalhe | Liberam a folga inválida pelo derivador de hora e mostram o rótulo específico. `app/chamados/templatetags/chamados_tags.py:212-215`, `:297-306`. |
| Destinos da Central | Passam a anunciar `com_botao` quando o cartão oferece o aceite. `app/chamados/services/fio.py:547`, `app/chamados/services/tarefa_do_dia.py:1048-1069`. |
| Resolver dia | Continua exigindo `aplicavel` ou `ja_satisfeita`, antes de oferecer validação de horário. `app/colaboradores/services/calendario.py:126-133`. |
| Contador BUG-PAR | Consulta a testemunha genérica, sujeita a K6. `app/chamados/services/materializacao.py:373-379`. |
| Explicador | Lê a testemunha para distinguir as vias de recusa. `app/chamados/services/explicador.py:127-131`. |
| Espera e escrita do plantio | Continuam consultando o derivador de horário. `app/chamados/services/materializacao.py:843-858`. |

## 3. Tela versus porta

| Estado | Resultado conferido |
|---|---|
| Aplicável | A guarda oferece. A decisão efetiva depende da declaração. `fio.py:478-492`, `validacao.py:590-597`. |
| Inválida | Oferece para folga. Continua escondendo para horário inválido. `fio.py:486-491`. |
| Espera / indisponível | Esconde. A porta de folga possui verificações próprias, sem reconferir esses estados da testemunha. `fio.py:483-485`, `validacao.py:851-873`. |
| Competência entregue | Entrada genérica recusa por K6. Entrada individual segue a autorização O121. `materializacao.py:902-920`. |
| Sem dia do fato | Ambas recusam antes do carimbo. `materializacao.py:903-916`. |
| Pendência do admin | Divergência demonstrada em B3. |
| Já folga | Carimba e encerra sem nova declaração. B4 permanece. `validacao.py:617-627`. |
| Férias | A declaração nova consulta o veto de precedência. A folga preexistente pula essa consulta. `app/ponto/services/declarar_dia.py:126-132`, `app/ponto/precedencia.py:541-551`, `validacao.py:588-597`. |
| Holerite publicado | A guarda do ato individual veta. `app/ponto/services/fechamento.py:2065-2066`. |
| TXT gerado | Ato individual permitido quando a competência está livre dos vetos da O121. Tranca com TXT e GUARDA_COMPETENCIA vetam. `app/ponto/services/fechamento.py:2060-2072`. |

Nas referências abreviadas da tabela, `fio.py`, `validacao.py` e `materializacao.py` pertencem a `app/chamados/services/`.

A autorização para alterar o gravado individual após TXT está registrada em `app/docs/PROMPTS.md:4179`. O arquivo entregue conserva seu registro histórico em `app/folha/models.py:174-188`.

## 4. Outras perguntas do dia

| Irmã | Destino |
|---|---|
| Viva, mesma folga | VALIDACAO com autor, seguida de fechamento administrativo. `app/chamados/services/validacao.py:528-531`. |
| Viva, hora ou outra resposta | RECUSA com texto anterior e autor, seguida de SILENCIO. A resposta vigente é limpa. `app/chamados/services/validacao.py:535-545`, `app/chamados/services/disputa_emissao.py:1834-1887`. |
| Muda e viva | Fechamento pela porta existente do dia. `app/ponto/services/veredito_celula.py:217-230`. |
| Outro dia, conversa ou morta | Excluída do ajudante de irmãs. `app/ponto/services/veredito_celula.py:170-181`, `app/chamados/services/validacao.py:610`. |

A hora recusada fica no histórico. O último SILENCIO produz `silencio_decidido`, sem ação de responder novamente. `app/chamados/services/tarefa_do_dia.py:180-194`.

O ajudante usa diretamente a reabertura, sem chamar a porta que envia aviso de recusa. `app/chamados/services/validacao.py:535-545`.

A recusa da declaração e o retorno diferente de um na reabertura desfazem a transação das irmãs e da principal. O recálculo ordinário sem TXT pode falhar posteriormente ao commit. `app/chamados/services/validacao.py:612-616`, `:642-650`, `app/ponto/services/fechamento.py:2382-2396`.

## 5. Travas e concorrência

- **Dois cliques individuais:** Empresa → Colaborador → Disputas → Chamados → Perguntas. A validação vigente é relida e impede a repetição. `app/chamados/services/validacao.py:796-848`, `:605-610`.
- **Clique e resposta:** a resposta web/API também adquire Colaborador e reconfere vitalidade. A irmã encerrada perde a possibilidade de nova resposta nessa entrada. `app/chamados/services/disputa_emissao.py:1656-1693`.
- **Clique e declaração automática/legada:** permanece o bloqueio B2.
- **Publicação de holerite concorrente:** a publicação adquire a trava do lote. A serialização com Empresa do aceite está [nao verificado]. `app/holerite/management/commands/processar_lote_holerite.py:124-131`.

## 6. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Reutiliza C6, reconhecimento de folga, K6 e veto O121. `app/chamados/services/validacao.py:516-518`, `:582`, `:610`. |
| Segundo escritor | Reutiliza carimbo, reabertura e declaração existentes. `app/chamados/services/validacao.py:529-545`, `:628-629`. |
| Relógio fora da borda | RECUSA e SILENCIO usam relógio sob trava e a compensação do último ato. `app/chamados/services/disputa_emissao.py:1856`, `app/chamados/models.py:5219-5235`. |
| Derivação paralela | A testemunha de folga conserva a derivação de hora, com a divergência de mensagem F1. |
| Teste que não morde | B5. O teste das demais guardas também injeta estados e não exercita o POST com pendência real. `app/chamados/tests/test_o199_botao_da_folga.py:564-571`. |
| Ordem de trava | B2. |
| Campo com dois significados | `data_evento` possui discriminador `conversa`. `app/chamados/juizes.py:346-350`. |
| Pouso antes do pré-requisito | A dependência da O121 existe na guarda e no recálculo. O pouso efetivo e a ancestralidade de `ae0f1f4b4` estão [nao verificado]. `app/chamados/services/materializacao.py:905-909`, `app/escala/folgas.py:422-469`. |

## 7. Aval x_2

| Item | Veredito |
|---|---|
| (1) | **Parcial.** Guarda visual correta para folga e horas inválidas. Falha B3. |
| (2) | **Parcial.** Rótulo correto nos cartões e motivo devolvido pela casca. A validação coletiva diverge, B1. `app/chamados/services/acoes_disputa.py:62-70`. |
| (3) | **Construído.** Existem testes das duas telas, declaração única, recusa e horas inválidas. Execução RED/verde [nao verificado]. `app/chamados/tests/test_o199_botao_da_folga.py:195-268`, `:536-562`. |
| (4) | **Incompleto.** B4. |
| (5) | **Incompleto.** B1. A contagem de recusas por escala antiga e a lista requerida estão [nao verificado]. |

Deploy, smoke real, recontagem das 291 respostas e cumprimento da ordem da obra [nao verificado]. [nao verificado]

## 8. Desenho x_3

O núcleo do desenho (iii) foi construído: um ajudante, os dois ramos, universo do dia, filtração por C6 e resposta, RECUSA seguida de SILENCIO e rollback. `app/chamados/services/validacao.py:521-545`, `:601-650`.

A diferença relevante é o alcance desse ajudante pela entrada coletiva legada, B1. Também permanecem B2, B3 e B4.

Os testes cobrem os cenários de irmãs com carimbo anterior, falha posterior, outro dia, conversa, POST tardio e instante adiantado da irmã com hora. `app/chamados/tests/test_o199_botao_da_folga.py:278-428`.

A execução dos onze REDs e dos dez mutantes propostos no desenho está [nao verificado].

## 9. Consultas adicionais

A guarda O121 consulta o TXT e o holerite individual. Quando há TXT, consulta também a tranca e, nas competências protegidas, os marcos da empresa.

**Custo estrutural por chamada da testemunha de folga**, contando apenas as consultas dessa guarda e com Empresa já carregada:

| Situação | Consultas novas da guarda | Acréscimo sobre folga fora de intervalo na base |
|---|---:|---:|
| Sem TXT | 2 | +2 |
| TXT vigente, competência fora da guarda fixa | 4 | +4 |
| TXT vigente, competência da guarda fixa, sem veto anterior | 9 | +9 |

Para folga de intervalo, a base já consultava K6, com uma consulta sem exportação e duas quando havia registro. O acréscimo correspondente é +1, +2 ou +7.

**Fontes:** `app/folha/export.py:700-703`, `:731-739`, `app/folha/models.py:203-226`, `app/ponto/services/fechamento.py:1894-1917`, `:2049-2072`.

Central e modal executam a testemunha dentro de laços. O número efetivo de consultas, descontando reutilizações e acrescentando carregamentos de relações, está [nao verificado]. O teto existente do modal é 1238 consultas. `app/chamados/services/fio.py:547`, `:705`, `app/chamados/tests/test_selo_teto_modal.py:187`.

---

A cópia contém a implementação examinada. O hash Git, a comparação de ancestralidade e os números de produção citados nos anexos estão [nao verificado]. O parecer é de leitura estática, sem execução de testes e sem criação ou alteração de arquivos. [nao verificado]

## 22/12 13:47 · sessao e77f2c55abc9 · O121 · censo · origem=Code

RESUMO: a oferta de Trabalhou repete a grade e o julgamento do histórico por candidato, e a validação de hora perde o memo dos fechos | proximo: alimentar os mesmos juízes com uma carga por abertura | onde: app/colaboradores/services/calendario.py:197-237

## 1. Consultas repetidas

A sonda mede somente `contexto_calendario`. A seleção das pessoas e a contagem dos dias retidos acontecem anteriormente. `x_3_sonda.py:14-26`

### A. Simulação de Trabalhou

Cada dia oferecido, sem veto inicial, chama `simular_trabalhou`. A função pode montar a grade de uma a cinco vezes, conforme os candidatos de preenchimento e flip. `app/colaboradores/services/calendario.py:201-211`, `app/ponto/services/veredito_celula.py:388-489`

| Função | Tabela lida | Frequência por ensaio da grade |
|---|---|---|
| `montar_grade_prevista_periodo_por_turno` | EscalaColaborador, TipoEscala, CelulaDia | Duas consultas. Recarrega os vínculos da pessoa e as células da janela. `app/escala/utils.py:1437-1445` |
| `marcos_dna_periodo`, `pausas_dna_periodo` | CelulaDia | Duas consultas do DNA já disponível. `app/escala/utils.py:1566-1567` |
| `folgas_do_periodo` | FolgaDia | Uma consulta, abrangendo meses inteiros. `app/escala/utils.py:1586`, `app/escala/alimentacao.py:83-104` |
| `_parear` → `_carregar_dias_das_batidas` | CelulaDia, EscalaColaborador, TipoEscala | Duas chamadas por ensaio. Cada chamada, quando há contexto histórico, faz uma consulta de células e uma ou duas de vínculos. `app/escala/utils.py:1625,2078`, `app/ponto/turnos.py:3196-3222`, `app/escala/alimentacao.py:145-158` |
| `_aplicar_folgas_foto` | FolgaDia | Uma consulta das folgas lançadas da pessoa. `app/escala/utils.py:1244-1248`, `app/ponto/precedencia.py:226-245` |
| `_marcar_ausencias` | Ausencia, Justificativa, TipoAusencia | Duas consultas mais uma condicional, quando existe cobertura de ausência. `app/escala/utils.py:1305-1325`, `app/ponto/catalogo/ausencias.py:240-280` |
| `_dar_razao_as_sobras` → `cxr_lavrado` | MetricaSnapshot | Até uma consulta por ensaio que precise dessa classificação. `app/escala/utils.py:1028-1053`, `app/ponto/services/cxr_na_lista.py:152-179` |

Ainda existe leitura adicional de células no ramo intermitente, para ampliar a janela da reserva. `app/escala/utils.py:1615-1623`

**A multiplicação importante é dias × ensaios × leituras da grade.** O número efetivo de ensaios e consultas de cada pessoa da sonda permanece [nao verificado].

### B. Validação da pergunta de horário

`_opcoes_resolver_f1a` consulta `estado_aplicacao_pergunta` para cada resposta de horário apresentada pela tarefa. `app/colaboradores/services/calendario.py:116-133`

- `_k6_que_barra` e `_competencia_que_barra` chamam `motivo_que_barra_ato_humano` sem memo compartilhado. Uma aplicação simples pode passar três vezes pela composição, e o caminho de aplicação do par pode passar nove vezes, com retornos antecipados dependendo do resultado. `app/chamados/services/materializacao.py:890-955,1017-1083`
- Cada consulta nova das fontes custa uma ou duas consultas a `ExportacaoDominio` e uma a `Holerite`, com o lote publicado. Quando necessário, consulta também `PeriodoFechado` ou a F6, que lê `Empresa` e `FechamentoMensal`. Repetem-se as fontes da mesma pessoa e competência. `app/folha/export.py:696-742`, `app/folha/models.py:203-222`, `app/ponto/services/fechamento.py:2040-2077`, `app/ponto/janelas.py:49-60,87-105`
- `_ts_tipo_do_plantio` chama `_tipo_pelo_marco`, `_marcos_da_regua` condicionalmente e `_ajustar_saida_overnight`. Reconsulta células e vínculos para cada derivação da hora. Essas consultas também se repetem ao derivar a irmã. `app/chamados/services/materializacao.py:522-606,721-780`, `app/chamados/juizes.py:308-344`
- `_batidas_na_janela_do_plantio` faz uma ou duas consultas a `Batida`. `_vizinha_mesmo_tipo` faz duas por chamada. `_plantio_preenche_furo_na_data` consulta uma `CelulaDia` da pergunta. `app/chamados/services/materializacao.py:96-130,435-486,1091-1100`
- `par_do_intervalo` pode consultar a pergunta irmã e suas decisões, derivar novamente o horário, consultar sua batida existente e repetir quatro consultas de vizinhança para as duas metades. A colisão acrescenta leitura de `Batida` e pode consultar a escala. `app/chamados/services/materializacao.py:154-176,198-270`, `app/ponto/registro_batida.py:124-154`
- `motivo_implausivel_validacao` pode recorrer à escala ativa e ao tipo de escala para encontrar o marco esperado. `app/chamados/juizes.py:2090-2158,2265`, `app/colaboradores/services/calendario.py:131`

### C. Outras consultas recorrentes do calendário

| Função | Custo |
|---|---|
| `flips_de` | Uma consulta a LogAuditoria por dia com batidas. `app/colaboradores/services/calendario.py:825`, `app/ponto/services/flip_batida.py:132-142` |
| `procedencia` | Uma consulta a PerguntaDisputa, com decisões e autor, por dia com marca originada de pergunta. `app/colaboradores/services/calendario.py:831`, `app/ponto/services/procedencia_batida.py:34-53`, `app/chamados/models.py:4205-4224` |
| `classificar_presenca_turno` | Uma a quatro consultas a PingGeo por entrada. `app/colaboradores/services/calendario.py:910`, `app/ponto/presenca.py:29-80` |
| `agrupado_sob_pai_vivo` | Uma consulta ao ChamadoColaborador por filho examinado. Pode repetir o mesmo pai. `app/colaboradores/services/calendario.py:658-663`, `app/chamados/models.py:904-925` |
| `pergunta_viva` | Chamada avulsa por pergunta. Condicionalmente consulta ausência, célula, escala, turnos e lastro da materialização. `app/colaboradores/services/calendario.py:700`, `app/chamados/juizes.py:1595-1691,751-893`, `app/escala/servico_jornada.py:280-405` |
| `dias_trancados` dentro de C6 | A tranca possui memo por competência. A procura de toque humano pode repetir até cinco consultas de trilha, células e chamados, quando o toque continua ausente. `app/chamados/juizes.py:1199-1219,1380-1509` |

## 2. Trabalho caro em memória

O custo mais evidente é o julgamento de **todo o histórico da pessoa por ensaio**.

- `simular_trabalhou` filtra o histórico apurável inteiro a cada dia candidato. `app/ponto/services/veredito_celula.py:402-405`
- A grade reconstrói e ordena esse histórico, substituindo a janela pelas marcas reais ou simuladas. `app/escala/utils.py:1459-1473`
- Cada um dos dois pareamentos percorre o histórico, recompõe as células e os papéis da ata, segmenta os vínculos, copia marcas e executa o pareador antes de recortar o resultado pedido. `app/ponto/turnos.py:3185-3236,1886-1972`
- A carga da tarefa também monta todas as tarefas da janela na primeira solicitação de um dia. Esse trabalho já é memoizado. `app/chamados/services/tarefa_do_dia.py:767-773`
- A composição de decisões da pergunta e o julgamento C6 são repetidos sobre as perguntas da janela. O prefetch economiza consultas, mas permanece a redução das decisões. `app/colaboradores/services/calendario.py:688-702`, `app/chamados/models.py:5150-5162`

A sonda não permite distinguir tempo de SQL, montagem de objetos ORM e CPU dos juízes. [nao verificado]

## 3. O que pertence à O121

Os caminhos da O121 identificáveis nesta cópia são:

- Composição dos fechos para o ato humano e sua aplicação às ofertas de feriado, flip, Trabalhou e validação de horário. `app/ponto/services/fechamento.py:2012-2020`, `app/colaboradores/services/calendario.py:126,162-234,942`
- Ensaio antecipado de Trabalhou para publicar impedimentos antes do POST, inclusive os da virada de competência. `app/colaboradores/services/calendario.py:201-227`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748-773`
- Guarda ampliada da testemunha de aplicação da pergunta, mediante `ato_humano=True`. `app/chamados/services/materializacao.py:895-904,1031-1041`
- Alimentação do histórico cru e apurável na entrada do calendário. `app/colaboradores/services/calendario.py:432-444`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1498-1548`

O pareador, o simulador, a derivação da hora e as consultas ordinárias de apresentação já possuem consumidores ou antecedentes no código. A comparação exata, função por função, contra a árvore sem a obra está [nao verificado].

## 4. Alimentação existente e passagem que falta

| Alimentação existente | Situação |
|---|---|
| `memo_fechos` | Já chega ao flip, à oferta de Trabalhou e à carga da tarefa. `_opcoes_resolver_f1a` não o entrega a `estado_aplicacao_pergunta`. `app/colaboradores/services/calendario.py:126,184,201,216,234-237` |
| `CargaDaJanela` | Já chega a `_marcos_do_dia`. `simular_trabalhou` recebe apenas `batidas`, e `grade_dia` deixa de transmitir a carga ao construtor da grade. `app/colaboradores/services/calendario.py:209-211`, `app/ponto/services/simular_dia.py:5-9` |
| `celulas=` para DNA | Já existe em `marcos_dna_periodo` e `pausas_dna_periodo`. O construtor chama ambos sem repassar `_cels_gr`. `app/escala/utils.py:28-47,85-102,1566-1567` |
| `batidas_lidas`, `celulas_lidas`, `escalas_ata` | Existem no carregador histórico e são utilizados pela carga e pelo flip. O `_parear` dos ensaios usa `turnos_do_colab` sem essas alimentações. `app/ponto/turnos.py:3145-3222,3380-3389`, `app/escala/utils.py:1606-1611` |
| `carga_da_vida` | Já alimenta C6 em lote, inclusive ausências, testemunhas, trilha, vínculos e grades. O calendário inicial chama `_pv` avulso. A tarefa utiliza a carga. `app/chamados/services/carga_pergunta_viva.py:67-162`, `app/colaboradores/services/calendario.py:700`, `app/chamados/services/tarefa_do_dia.py:690-699` |
| `carga=` no plantio | `_ts_tipo_do_plantio`, `_tipo_pelo_marco` e `_ajustar_saida_overnight` já aceitam alimentação. `_estado_pelo_derivador` chama a derivação avulsa. `app/chamados/services/materializacao.py:689,739,778,1026` |
| `pings_por_batida` | Já existe carga plural de PingGeo. O calendário omite `pings=`. `app/ponto/presenca.py:19-29`, `app/colaboradores/services/calendario.py:910` |

## 5. Menor desenho

Proponho três intervenções de alimentação, mantendo as funções decisoras existentes.

**Primeira — aproveitar o memo dos fechos.** Propagar `memo_fechos` desde `_opcoes_resolver_f1a` por `estado_aplicacao_pergunta`, `entrega_que_barra_a_validacao`, `_k6_que_barra` e `_competencia_que_barra`. Conservar as chaves atuais e a composição completa de todos os dias atingidos pelo ato. `app/colaboradores/services/calendario.py:107-139`, `app/chamados/services/validacao.py:214-229`, `app/chamados/services/materializacao.py:890-955`, `app/ponto/services/fechamento.py:2035-2077`

**Segunda — aproveitar a carga da simulação.** Fazer a carga chegar de `simular_trabalhou` a `grade_dia`, aproveitar os mapas de DNA e alimentar os pareamentos com células históricas e vínculos já lidos. Introduzir alimentação das folgas lançadas, cobertura de ausência, catálogo e justificativas. Cada ensaio continua reconstruindo as marcas e atas específicas do seu candidato, com o mesmo universo histórico. `app/ponto/services/veredito_celula.py:388-489`, `app/ponto/services/simular_dia.py:5-9`, `app/escala/utils.py:1437-1473,1566-1625,2022-2078`

**Terceira — aproveitar as cargas das perguntas.** Alimentar C6 e o derivador de hora pelas interfaces existentes. Completar a alimentação das buscas de marcas e irmãs preservando seus filtros, ordenação, desempates e distinção entre marca crua e apurável. `app/chamados/services/carga_pergunta_viva.py:67-162`, `app/chamados/services/materializacao.py:96-176,689-780,1091-1100`

### Provas de igualdade

Estender os testes existentes para comparar o contexto integral, as ofertas e os resultados do POST, com consultas capturadas para 1, 5 e 31 dias candidatos. [nao verificado]

- `test_memo_da_oferta_preserva_a_composicao_e_custa_por_competencia` e `test_leitura_dos_fechos_da_tarefa_custa_por_pessoa_e_competencia`. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1380,1460`
- `test_calendario_reusa_historico_no_corte_inclusivo_sem_mudar_turnos` e `test_alimentada_e_igual_a_do_banco_e_nao_consulta_celula`. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1498`, `app/escala/tests/test_grade_alimentada.py:45`
- Casos de virada, holerite, tranca, relavra e preservação dos fatos na recusa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:690-837,879,934,1656-1672`
- Igualdade das opções C19 e chegada do formulário ao escritor. `app/ponto/tests/test_resolver_f1a_grade.py:208-273`

### Risco de memo velho

O POST relê a empresa sob as travas e consulta novamente fechos e marcas. O lote pode escrever um dia antes de julgar o seguinte. Portanto, proponho cargas locais à abertura e cargas novas sob a trava de cada ato de escrita. `app/ponto/services/veredito_celula.py:274-304,512-548`, `app/ponto/views.py:3630-3643`

Há precedente explícito para esse risco. C20 conserva somente o resultado positivo de toque humano, pois uma resposta negativa pode deixar de valer dentro do próprio pedido. Também há memo associado à aquisição da trava. `app/chamados/juizes.py:1285-1292,1382-1414`

A igualdade após qualquer alteração proposta precisa ser demonstrada pelos testes. [nao verificado] [nao verificado]

## 6. Por que algumas pessoas quase não pagam

Medianas dos três tempos e contagens fornecidos:

| Pessoa | Dias retidos | Sem obra | Com obra | Diferença |
|---|---:|---:|---:|---:|
| col534 | 31 | 104 consultas / 1.206 ms | 975 / 2.642 ms | +871 consultas |
| col717 | 31 | 43 / 130 ms | 42 / 139 ms | −1 consulta |
| col926 | 25 | 138 / 1.391 ms | 1.180 / 7.994 ms | +1.042 consultas |
| col82 | 9 | 231 / 1.531 ms | 587 / 5.839 ms | +356 consultas |

`x_1_com_a_obra.txt:4-7,16`, `x_2_sem_a_obra.txt:4-7,16`

Os dias retidos pela folha e os dias que efetivamente passam pela simulação do calendário têm predicados diferentes. A folha seleciona por motivo de retenção. O calendário exige oferta do Resolver, status admitido, dia passado e ausência dos vetos iniciais. A testemunha de horário depende ainda das perguntas e respostas presentes. `app/folha/fora_da_folha.py:129-168`, `app/colaboradores/services/calendario.py:93-104,191-237`

Isso permite 31 dias retidos com pouquíssimos ensaios caros. A condição concreta de col717, inclusive seu histórico, suas perguntas, seus fechos e quantos candidatos foram simulados, está [nao verificado].

## 22/12 13:30 · sessao 95a29a40e0c7 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: rodar RED, suite e mutante | onde: app/chamados/tests/test_o199_botao_da_folga.py:516

**D1 — Confirmada.** A fixture criava o DNA sem ata. Os leitores extraem os marcos das lâmpadas lavradas e se abstêm quando a régua está vazia (`app/escala/services/leitor_celula.py:523`, `:548` e `app/chamados/services/materializacao.py:522`, `:540`).

**D2 — Corrigida.** A fixture agora chama `lavrar_veredito` com as quatro lâmpadas do DNA, seguindo os testes existentes (`app/chamados/tests/test_o199_botao_da_folga.py:521`, `:528` e `app/chamados/tests/test_hx_crivo_relogio.py:60`).

**D3 — Conferida.** O teste do TXT vigente também usa a fixture e conserva todas as suas asserções, inclusive a declaração de folga e a preservação do hash (`app/chamados/tests/test_o199_botao_da_folga.py:211`). O resultado da execução está [nao verificado].

**RED-CERTO**

Na BASE, o anexo x_2 registra os dois subtestes vermelhos. Após a correção, esperam-se os três motivos originais — `marco oposto`, `default do relogio` e `retratada` (`app/chamados/tests/test_o199_botao_da_folga.py:539`). Verde [nao verificado].

**MUTANTE**

Liberar toda resposta `invalida` deverá derrubar os três subtestes na asserção `assertFalse` da linha 553. Diff conferido com `git apply --check`, sem aplicação.

```diff
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -488,7 +488,7 @@
 
         # F6 continua permitindo o toque de horário. Para a folga, o estado
         # bloqueada_competencia é o veto do ato individual da O121.
-        return _e_aceite_de_folga(pergunta) == (estado == 'invalida')
+        return estado == 'invalida' or not _e_aceite_de_folga(pergunta)
     return True
 
 
```

**LEI-AKITA** juizes novos=0 | padrao=Single Writer Principle (`app/chamados/tests/test_o199_botao_da_folga.py:529`).

Validação estática concluída. AST e `git diff --check` passaram. Diff restrito ao ajudante `_celula_com_marcos`, com sete inserções e uma remoção. Execução com banco e morte do mutante [nao verificado].

## 22/12 13:19 · sessao 742a52ef1c5b · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO, mutantes, recorte e opus final | onde: app/chamados/services/validacao.py:521

## Cura construída

- Irmãs respondidas com folga recebem validação assinada. Respostas divergentes recebem RECUSA com a resposta preservada, seguida de SILENCIO. `app/chamados/services/validacao.py:521`
- Os dois ramos do aceite compartilham o ajudante e a fronteira de rollback. `app/chamados/services/validacao.py:599`
- A trava inclui perguntas, disputas e chamados das irmãs antes do primeiro carimbo. `app/chamados/services/validacao.py:605`
- O aceite reconfere o escopo sob a trava do colaborador. `app/chamados/services/validacao.py:804`

LEI-AKITA: origem=app/chamados/services/validacao.py:549, testemunha=app/chamados/juizes.py:1595, RED=app/chamados/tests/test_o199_botao_da_folga.py:268, quem-mais-le=app/chamados/services/tarefa_do_dia.py:194 e app/ponto/services/veredito_celula.py:170, juizes novos=0, padrao=Single Writer Principle

## RED-CERTO

B = [test_o199_botao_da_folga.py](chamados/tests/test_o199_botao_da_folga.py)  
A = [test_o199_aceite_de_folga_decide_o_dia.py](chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py)

| RED | Sítio | Falha esperada na BASE |
|---|---|---|
| 1 | B:268, A:175 | Irmãs de folga permanecem vivas após o primeiro clique |
| 2, 3 | B:238 | Irmãs respondidas sobrevivem. A muda é controle |
| 4, 9 | B:367 | O aceite de folga preexistente deixa irmãs vivas. A declaração avulsa é controle |
| 5 | B:278 | Carimbo anterior conserva a irmã viva e a trava omite o conjunto da outra disputa |
| 6 | B:317 | A segunda declaração encontra irmãs ainda vivas |
| 7, 8 | B:341 | As irmãs seguem vivas e disponíveis para nova validação |
| 10 | B:391 | Ausência da sequência RECUSA/SILENCIO no relógio lógico |
| D3 | B:405 | Aceite prossegue sem conferir o retorno da reabertura |
| 11 | B:195–565, A:144–302 | Bateria da f1 preservada |

Execução dos REDs e resultado da candidata **[nao verificado]**.

## Mutantes

Os 13 diffs foram preparados em texto e analisados por AST. Aplicar individualmente sobre a candidata. Morte esperada:

| Mutante em `validacao.py` | RED que deve matar |
|---|---|
| M1 — linha 529, substituir condição por `if True` | B:238 |
| M2 — linha 529, substituir por `if False` | B:268 |
| M3 — linha 612, dispensar chamada do ajudante | B:268 |
| M4 — linha 612, acrescentar `not ja_folga and` | B:367 |
| M5 — mover o savepoint da linha 599 para imediatamente antes do ramo da linha 617, deixando os carimbos e o ajudante fora dele | B:317 |
| M6 — linha 603, substituir `_perguntas_do_dia` pelo queryset de todas as vivas do colaborador, sem dia/conversa | B:341 |
| M7 — linha 535, substituir a reabertura por `n = int(recusar_pergunta(irma.pk, autor, motivo)['ok'])` | B:238 |
| M8 — linha 541, chamar `fechar_por_admin(autor, quando=quando)` sem a decisão SILENCIO | B:238 |
| M9 — linhas 535–545, executar fechamento e SILENCIO antes da RECUSA | B:238 |
| M10 — remover chamada da linha 612 e executar o ajudante em `veredito_celula.py:207`, sobre as respondidas vivas, inclusive na declaração avulsa | B:367, primeira metade |
| M11 — retirar o veto `if n != 1` da linha 537 | B:405 |
| M12 — linha 540, substituir `instante_do_silencio` por `timezone.now()` | B:391 |
| M13 — linha 604, substituir `perguntas = [perg, *candidatas]` por `perguntas = [perg]` | B:278 |

Morte dos mutantes **[nao verificado]**.

## Censo

Chamadores de `reabrir_para_correcao`, incluindo o novo:

- `app/chamados/models.py:2811`
- `app/chamados/views.py:1487`
- `app/chamados/services/materializacao.py:1413`
- `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`
- `app/chamados/services/validacao.py:1141`
- `app/chamados/services/validacao.py:535`

O censo AST conservou os cinco sítios de escrita declarados em `app/chamados/tests/test_porta_validacao_pergunta.py:73`. Nenhum selo vermelho identificado pela leitura dos contratos de escrita do par e do carimbo. `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:45`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:554`. Execução dos selos **[nao verificado]**.

## Rótulos do recorte

```text
chamados.tests.test_o199_botao_da_folga
chamados.tests.test_o199_aceite_de_folga_decide_o_dia
chamados.tests.test_selo_teto_modal
chamados.tests.test_f5_contrato_v2_itens_3_5
chamados.tests.test_e3_porta_A_reabrir
chamados.tests.test_e3_porta_A_escritor_do_par
chamados.tests.test_e4c_f5_selo_par_ato_coluna
chamados.tests.test_e4c_f5_selo_chamada
chamados.tests.test_porta_validacao_pergunta
chamados.tests.test_o261e_f2_porta_carimbo
chamados.tests.test_e4c_f5_validacao_plantio
chamados.tests.test_e1_v7_catracas
```

## Entrega

Os três arquivos autorizados foram alterados. AST e `git diff --check` conferidos. HEAD permanece na BASE.

Ruff e execução ORM indisponíveis nesta máquina. Suite, teto do modal, RED-CERTO e certificação permanecem **[nao verificado]**, a cargo do Code e do opus final. [nao verificado]

## 22/12 13:14 · sessao 05ae0160fb69 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: executar a sonda em producao via bin/sonda_leitura.sh | onde: app/chamados/services/disputa_emissao.py:810

```python
import datetime as dt
import io
import logging
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.motor import VIVOS, ENCERRADOS
from chamados.juizes import dias_do_fato, chave_do_turno
from chamados.models import (
    ChamadoColaborador,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA,
    MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.services import disputa_emissao as fabrica
from colaboradores.models import Empresa
from core.observ import engolidos
from ponto import turnos as juiz
from ponto.janelas import janela_fechamento
from ponto.models import Batida

ANO = 2026
MESES = (11, 12)
LOTE = 32
VIRADA = 'turno_fechado_na_virada'
FALHA = object()
erros = []

# Mesmas guardas e contagem de erros do anexo 2.
# bin/sonda_leitura.sh:42,160,238-240.
carregar_real = juiz._carregar_dias_das_batidas


def col(cid):
    return f'col{cid:03d}'


def erro(etapa, pk, dia, classe):
    erros.append(classe)
    print('ERRO', etapa, pk, dia or '-', classe)


def caso(etapa, pk, dia, fn):
    internas = []
    saida = io.StringIO()
    antes = engolidos()['total']

    def capturar(logger, registro):
        if registro.exc_info and registro.exc_info[0]:
            internas.append(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            internas.append('RegistroErroSemExcecao')

    resultado = FALHA
    try:
        with redirect_stdout(saida), redirect_stderr(saida), \
                patch.object(logging.Logger, 'handle', capturar), \
                transaction.atomic():
            resultado = fn()
    except Exception as exc:
        erro(etapa, pk, dia, type(exc).__name__)

    faltantes = engolidos()['total'] - antes - len(internas)
    internas.extend(['EngolidoSemClasse'] * max(0, faltantes))

    if saida.getvalue():
        internas.append('SaidaInternaSuprimida')

    for classe in internas:
        erro(etapa, pk, dia, classe)

    return FALHA if internas else resultado


def motivo_orfao(ch):
    # Universo pelos mapas consumidos pela fábrica.
    # app/chamados/services/disputa_emissao.py:872-878
    cat = (ch.categoria or '').lower().strip()
    sub = (ch.subcategoria or '').lower().strip()
    if cat == 'disputa_supervisao':
        return None
    return (
        MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA.get(cat)
        or MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA.get(sub)
    )


def estado(ch):
    # app/chamados/catalogo/motor.py:24-31
    if ch.status_local in VIVOS:
        return 'ABERTOS'
    if ch.status_local in ENCERRADOS:
        return 'ENCERRADOS'
    return 'OUTROS_ESTADOS'


def candidatos(empresa):
    # Sem corte pela criação do chamado.
    # O dia do fato tem juiz próprio: app/chamados/juizes.py:90-174.
    qs = (
        ChamadoColaborador.objects.filter(
            colaborador__empresa_id=empresa.pk,
        )
        .select_related('colaborador', 'celula')
        .only(
            'id', 'categoria', 'subcategoria',
            'modulo_origem', 'contexto_json', 'status_local',
            'colaborador__id', 'colaborador__empresa_id',
            'celula__id', 'celula__data', 'celula__veredito',
        )
        .order_by('colaborador_id', 'pk')
    )
    grupos = defaultdict(list)
    for ch in qs.iterator(chunk_size=1000):
        motivo = motivo_orfao(ch)
        if motivo in ('orfao_14h', 'saida_sem_entrada'):
            grupos[ch.colaborador_id].append((ch, motivo))
    return grupos


def carregar_lote(cids):
    # Histórico completo, incluindo retratadas para conferir identidade.
    # O universo entregue ao pareador vem da porta real batidas_apuraveis.
    # app/ponto/turnos.py:2997-3030,3154-3249
    brutas = list(
        Batida.objects.filter(colaborador_id__in=cids)
        .order_by('colaborador_id', 'timestamp', 'pk')
    )
    apuraveis = juiz.batidas_apuraveis(None, batidas=brutas)

    # Carga coletiva de células, vínculos, DNA e julgamento.
    # Chama parear_turnos pela geometria real:
    # app/ponto/turnos.py:1963,3220-3241.
    julgados = carregar_real(cids, batidas_exibicao=apuraveis)

    por_pessoa = defaultdict(list)
    civis = defaultdict(dict)
    for b in brutas:
        por_pessoa[b.colaborador_id].append(b)
    for b in apuraveis:
        civis[b.colaborador_id][b.pk] = juiz.data_local(b.timestamp)

    return julgados, por_pessoa, civis


def leitor_do_lote(cids, julgados, civis):
    cids = set(cids)

    def carregar(ids, ini=None, fim=None, *args, **kwargs):
        ids = tuple(ids)

        # Consultas com outras versões ou outros insumos seguem
        # pela porta original, inclusive tentativas do juiz do fato.
        if (
            not set(ids).issubset(cids)
            or args
            or any(v is not None for v in kwargs.values())
            or (ini is None and fim is not None)
            or (ini is not None and fim is None)
        ):
            return carregar_real(ids, ini, fim, *args, **kwargs)

        resultado = {}
        for cid in ids:
            if cid not in julgados:
                continue

            ts, ds = julgados[cid]

            if ini is None:
                resultado[cid] = ts, ds
                continue

            # Somente recorte de apresentação do julgamento já lavrado.
            # Mesmo envelope e seleção de PKs da carga original.
            # app/ponto/turnos.py:3201-3205,3242-3249
            pi, pf = juiz.janela_com_pad(ini, fim)
            apresentadas = {
                pk for pk, d in civis[cid].items() if pi <= d <= pf
            }
            if not apresentadas:
                continue

            recorte = [t for t in ts if ini <= t.data_turno <= fim]
            apresentadas.update(b.pk for t in recorte for b in t.batidas)
            resultado[cid] = (
                recorte,
                {pk: ds[pk] for pk in apresentadas if pk in ds},
            )

        return resultado

    return carregar


def mapa_identidade(brutas, ts):
    por_pk = {b.pk: b for b in brutas}
    por_carimbo = defaultdict(list)
    donos = defaultdict(set)

    for b in brutas:
        if timezone.is_aware(b.timestamp):
            chave = chave_do_turno(
                entrada_timestamp=b.timestamp.astimezone(dt.timezone.utc)
            )
            por_carimbo[b.tipo, chave].append(b.pk)

    for i, t in enumerate(ts):
        for b in t.batidas:
            donos[b.pk].add(i)

    return por_pk, por_carimbo, donos


def por_instante(raw, tipo, por_carimbo):
    try:
        instante = dt.datetime.fromisoformat(str(raw))
    except (ValueError, TypeError):
        return set()

    if timezone.is_naive(instante):
        return set()

    chave = chave_do_turno(
        entrada_timestamp=instante.astimezone(dt.timezone.utc)
    )
    return set(por_carimbo.get((tipo, chave), ()))


def identificar(ch, motivo, ts, dias, indice):
    # Identidade explícita da entrada ou da saída testemunha.
    # app/chamados/juizes.py:2457-2464,2493-2504
    # app/ponto/management/commands/processar_alertas_turno.py:348-352
    # app/api/views.py:646-650,750-755
    # app/chamados/services/disputa_emissao.py:64-79
    ctx = ch.contexto_json or {}
    tipo = 'E' if motivo == 'orfao_14h' else 'S'
    por_pk, por_carimbo, donos = indice
    referencias = []

    if tipo == 'E':
        ess = ctx.get('entrada_sem_saida') or {}
        if isinstance(ess, dict):
            if ess.get('entrada_id'):
                referencias.append(('PK', ess['entrada_id']))
            if ess.get('entrada_aberta_em'):
                referencias.append(('TS', ess['entrada_aberta_em']))
        if ctx.get('entrada_timestamp'):
            referencias.append(('TS', ctx['entrada_timestamp']))

    if ctx.get('batida_id'):
        referencias.append(('PK', ctx['batida_id']))

    if not referencias:
        ub = ctx.get('ultima_batida')
        if isinstance(ub, dict):
            if ub.get('tipo') not in (None, tipo):
                return None, 'FONTE_INCOMPATIVEL'
            if ub.get('id'):
                referencias.append(('PK', ub['id']))
            if ub.get('timestamp'):
                referencias.append(('TS', ub['timestamp']))

    if not referencias:
        return None, 'SEM_FONTE'

    conjuntos = []
    for modo, valor in referencias:
        if modo == 'PK':
            if not str(valor).isdecimal():
                return None, 'FONTE_INCOMPATIVEL'
            pk = int(valor)
            b = por_pk.get(pk)
            if b is None:
                return None, 'FORA_UNIVERSO'
            if b.tipo != tipo:
                return None, 'FONTE_INCOMPATIVEL'
            conjuntos.append({pk})
        else:
            encontrados = por_instante(valor, tipo, por_carimbo)
            if not encontrados:
                return None, 'CARIMBO_SEM_MARCA'
            conjuntos.append(encontrados)

    pks = set.intersection(*conjuntos)
    if not pks:
        return None, 'FONTE_DIVERGENTE'
    if len(pks) != 1:
        return None, 'AMBIGUA'

    pk = next(iter(pks))
    if pk not in dias:
        return None, 'FORA_UNIVERSO'

    indices = donos.get(pk, set())
    if not indices:
        return None, 'SEM_TURNO'
    if len(indices) != 1:
        return None, 'AMBIGUA'

    t = ts[next(iter(indices))]
    borda = t.entrada if tipo == 'E' else t.saida

    if borda is None or borda.pk != pk:
        return None, 'SEM_BORDA'
    if dias[pk] != t.data_turno:
        return None, 'DIA_DIVERGENTE'

    return t, 'IDENTIFICADA'


def fechado_depois_da_meianoite(t, dias):
    # Classe H2/H8 do dossiê, observada sobre o turno identificado.
    # app/ponto/turnos.py:319-331
    if t is None or t.aberto or t.entrada is None or t.saida is None:
        return False

    de = juiz.data_local(t.entrada.timestamp)
    ds = juiz.data_local(t.saida.timestamp)

    return (
        t.cross_meianoite
        and de == ds
        and de > t.data_turno
        and dias.get(t.entrada.pk) == t.data_turno
        and dias.get(t.saida.pk) == t.data_turno
    )


CLASSES_ID = (
    'IDENTIFICADA',
    'SEM_FONTE',
    'FONTE_INCOMPATIVEL',
    'FORA_UNIVERSO',
    'CARIMBO_SEM_MARCA',
    'FONTE_DIVERGENTE',
    'AMBIGUA',
    'SEM_TURNO',
    'SEM_BORDA',
    'DIA_DIVERGENTE',
)

ROTULOS = (
    'UNIVERSO',
    'DIA_FATO_DIVERGENTE',
    'H1',
    'GUARDA_H_TRUE',
    'H2',
    'H2_CONFIRMADO',
    'H2_PROPRIO_FECHADO',
    'H2_SEM_IDENTIDADE',
    'H3',
    'H3_OUTRA_CAUSA',
    'H3_GUARDA_FALSE',
    'H3_SEM_IDENTIDADE',
    *('ID_' + classe for classe in CLASSES_ID),
)


def classificar(ch, motivo, dref, ts, dias, indice, janelas):
    proprio, identidade = identificar(ch, motivo, ts, dias, indice)

    # Com identidade, competência pelo dia atribuído à marca.
    # Sem identidade, conserva o dia publicado pelo juiz do chamado. [nao verificado]
    # app/chamados/juizes.py:90-174
    # app/ponto/turnos.py:3041-3069,3119-3128
    dia = proprio.data_turno if proprio is not None else dref

    if dia is None:
        return 'SEM_DIA', None, identidade, (), ()

    meses = [m for m, (ini, fim) in janelas.items() if ini <= dia <= fim]
    if not meses:
        return 'FORA_COMP', dia, identidade, (), ()
    if len(meses) != 1:
        raise ValueError('JanelasSobrepostas')

    mes = meses[0]
    rotulos = ['UNIVERSO', 'ID_' + identidade]
    casos = []

    if proprio is not None and dref != dia:
        rotulos.append('DIA_FATO_DIVERGENTE')

    # DECISÕES REAIS, sobre o mesmo histórico.
    # app/chamados/services/disputa_emissao.py:786-814,845-886
    causa = fabrica.motivo_fora_da_fabrica(ch)
    guarda = (
        fabrica._orfao_resolvido_cross_meianoite(
            ch.colaborador, dref.isoformat()
        )
        if dref is not None else None
    )

    if causa == VIRADA and guarda is not True:
        raise ValueError('GuardaDivergente')

    # GUARDA_H_TRUE: resultado isolado, inclusive em encerrados.
    if guarda is True:
        rotulos.append('GUARDA_H_TRUE')

    # H1: chamados efetivamente retidos HOJE pela causa H.
    if causa == VIRADA:
        rotulos.append('H1')

        # H2: subconjunto de H1 com turno aberto no mesmo dia julgado.
        if any(t.aberto and t.data_turno == dia for t in ts):
            rotulos.append('H2')

            if proprio is None:
                classe = 'H2_SEM_IDENTIDADE'
            elif (
                proprio.aberto
                or proprio.entrada is None
                or proprio.saida is None
            ):
                classe = 'H2_CONFIRMADO'
            else:
                classe = 'H2_PROPRIO_FECHADO'

            rotulos.append(classe)
            casos.append(classe)

    # H3: a fábrica admite o chamado, embora o seu próprio
    # turno esteja fechado com E e S no dia civil seguinte.
    # H3_OUTRA_CAUSA: mesma geometria, retenção por outra causa.
    # H3_GUARDA_FALSE: mesma geometria, guarda isolada falsa.
    if fechado_depois_da_meianoite(proprio, dias):
        if guarda is False:
            rotulos.append('H3_GUARDA_FALSE')

        if causa is None:
            rotulos.append('H3')
            casos.append('H3')
        elif causa != VIRADA:
            rotulos.append('H3_OUTRA_CAUSA')
            casos.append('H3_OUTRA_CAUSA')

    # Possível geometria H3, identidade insuficiente para atribuição.
    # Este contador fica fora de H3.
    elif proprio is None and causa != VIRADA:
        if any(
            t.data_turno == dia and fechado_depois_da_meianoite(t, dias)
            for t in ts
        ):
            rotulos.append('H3_SEM_IDENTIDADE')

    return mes, dia, identidade, rotulos, casos


def placar(rotulo, escopo, linhas):
    # Unidade = chamado. Pessoas = PKs distintos.
    # Dias = pares (pessoa, dia julgado) distintos.
    print(
        rotulo, *escopo,
        'chamados', len(linhas),
        'pessoas', len({cid for _, cid, _ in linhas}),
        'dias', len({(cid, dia) for _, cid, dia in linhas if dia is not None}),
    )


def medir():
    hoje = timezone.localdate()
    inicio = monotonic()
    tempo_carga = 0.0
    tempo_classificacao = 0.0
    empresas = caso(
        'EMPRESAS', 0, None,
        lambda: list(
            Empresa.objects.filter(ativa=True, em_rollout=True)
            .order_by('pk')
        ),
    )
    if empresas is FALHA:
        return False

    print('DATA', hoje)
    print('EMPRESAS', len(empresas))

    totais = defaultdict(list)
    fora = defaultdict(list)
    previstos = percorridos = 0

    for empresa in empresas:
        eid = empresa.pk
        janelas = {}

        for mes in MESES:
            janela = caso(
                'JANELA', eid, None,
                lambda: janela_fechamento(mes, ANO, empresa),
            )
            if janela is not FALHA:
                janelas[mes] = janela
                print('JANELA', eid, mes, *janela)

        if len(janelas) != len(MESES):
            continue

        grupos = caso(
            'CANDIDATOS', eid, None,
            lambda: candidatos(empresa),
        )
        if grupos is FALHA:
            continue

        previstos += sum(len(ls) for ls in grupos.values())
        ids = sorted(grupos)

        for pos in range(0, len(ids), LOTE):
            cids = ids[pos:pos + LOTE]
            alvos = [item for cid in cids for item in grupos[cid]]

            t0 = monotonic()
            carga = caso(
                'CARGA_JUIZ', eid, None,
                lambda: carregar_lote(cids),
            )
            tempo_carga += monotonic() - t0

            if carga is FALHA:
                continue

            julgados, brutas, civis = carga

            with patch.object(
                juiz, '_carregar_dias_das_batidas',
                leitor_do_lote(cids, julgados, civis),
            ):
                t0 = monotonic()

                # Juiz do dia do chamado em lote.
                # app/chamados/juizes.py:177-239
                fatos = caso(
                    'DIAS_FATO', eid, None,
                    lambda: dias_do_fato([ch for ch, _ in alvos]),
                )

                tempo_carga += monotonic() - t0
                if fatos is FALHA:
                    continue

                # A fábrica recebe o resultado da porta plural real.
                # A guarda H permanece integralmente executada.
                with patch.object(
                    fabrica, 'dia_do_fato',
                    lambda ch: fatos[ch.pk],
                ):
                    for cid in cids:
                        t0 = monotonic()

                        ts = julgados.get(cid, ([], {}))[0]

                        # Função pública real, com carga coletiva já pronta.
                        dias = caso(
                            'DIAS_BATIDAS', col(cid), None,
                            lambda: juiz.dia_das_batidas(cid, None, None),
                        )
                        if dias is FALHA:
                            continue

                        indice = caso(
                            'IDENTIDADE', col(cid), None,
                            lambda: mapa_identidade(brutas[cid], ts),
                        )
                        if indice is FALHA:
                            continue

                        tempo_carga += monotonic() - t0

                        for ch, motivo in grupos[cid]:
                            dref = fatos[ch.pk]
                            st = estado(ch)
                            t0 = monotonic()

                            resultado = caso(
                                'CHAMADO', col(cid), dref,
                                lambda: classificar(
                                    ch, motivo, dref, ts, dias,
                                    indice, janelas,
                                ),
                            )

                            tempo_classificacao += monotonic() - t0
                            if resultado is FALHA:
                                continue

                            percorridos += 1
                            mes, dia, identidade, rotulos, casos = resultado
                            linha = (ch.pk, cid, dia)

                            if mes in ('SEM_DIA', 'FORA_COMP'):
                                fora[mes, st].append(linha)
                                continue

                            for rotulo in rotulos:
                                totais[mes, st, rotulo].append(linha)

                            for classe in casos:
                                print('CASO', mes, st, col(cid), dia, classe)

    estados = ('ABERTOS', 'ENCERRADOS', 'OUTROS_ESTADOS')

    for mes in MESES:
        for st in estados:
            for rotulo in ROTULOS:
                placar(rotulo, (mes, st), totais[mes, st, rotulo])

    for st in estados:
        for rotulo in ('SEM_DIA', 'FORA_COMP'):
            placar(rotulo, (st,), fora[rotulo, st])

    print('CANDIDATOS', previstos)
    print('PERCORRIDOS', percorridos)

    classificados = sum(
        len(totais[mes, st, 'UNIVERSO'])
        for mes in MESES for st in estados
    ) + sum(len(ls) for ls in fora.values())

    if previstos != percorridos or percorridos != classificados:
        erro('COBERTURA', 0, None, 'UniversoIncompleto')

    if timezone.localdate() != hoje:
        erro('HORIZONTE', 0, hoje, 'MudancaDeDia')

    print('SEG_CARGA_JUIZ', round(tempo_carga))
    print('SEG_CLASSIFICACAO', round(tempo_classificacao))
    print('SEG_TOTAL', round(monotonic() - inicio))

    return previstos == percorridos == classificados


completo = False
try:
    if (
        getattr(settings, 'HASNER_SOMBRA', False)
        or connecti

[truncado em 20000 de 22016 caracteres]

## 22/12 13:07 · sessao 1b87386992ae · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir H em uma volta apos O121, com RED de identidade do turno | onde: app/chamados/services/disputa_emissao.py:810

## 1. Mapa da causa H

Os dois sítios J pertencem à mesma decisão, `_orfao_resolvido_cross_meianoite`. O pareamento já vem do juiz, mas a fábrica decide se deve suprimir a cobrança pelas datas civis da entrada e da saída. `app/chamados/services/disputa_emissao.py:801-814`; `app/ponto/tests/test_contract_no_batida_date.py:173-174`.

A decisão alimenta `motivo_fora_da_fabrica`, que devolve `turno_fechado_na_virada`. Seu consumidor booleano, `chamado_orfao_e_regularizavel`, determina a elegibilidade para emissão de perguntas. `app/chamados/services/disputa_emissao.py:877-894`.

**O sistema ainda erra para a classe**, em duas direções.

- Pode calar a cobrança do turno aberto porque outro turno terminou naquele dia civil. `app/chamados/services/disputa_emissao.py:810-813`.
- Pode deixar de reconhecer o turno que começou atrasado, depois da meia-noite, embora o juiz atribua ambas as batidas à jornada da véspera. `app/ponto/turnos.py:306-331`; `app/chamados/services/disputa_emissao.py:812`.

A utilização documentada em 16/09 era de oito chamados retidos por essa causa, entre 36 fora da fábrica. Frequência atual e quantidade de colaboradores atingidos [nao verificado]. `app/chamados/services/disputa_emissao.py:845-850`.

### Conferência independente do bloqueio jga6

Cadastro noturno de 23:50–07:50, dia previsto 20/11. Batidas em 21/11, E 00:02, S 01:00, E 03:00.

- A S das 01:00 está a 70 minutos do marco das 23:50. A condição de reconhecimento de intervalo por duração exige distância superior a 90 minutos. `app/ponto/turnos.py:393-441`.
- O primeiro par pode receber o dia 20/11 pelo envelope da véspera. A existência desse turno fechado na madrugada permite que `_vespera` também encaminhe o segundo turno para 20/11. `app/ponto/turnos.py:306-331,1241-1290`.
- O juiz produz um turno fechado de 58 minutos e outro aberto. O primeiro tem `cross_meianoite=True`, embora suas duas marcas tenham ocorrido fisicamente em 21/11. `app/ponto/turnos.py:319-331,1493-1507`.
- A fábrica atual conserva a elegibilidade da cobrança de 20/11 porque `de == ds`. A troca ingênua por `t.data_turno == dref and t.cross_meianoite` a calaria. `app/chamados/services/disputa_emissao.py:810-814,877-894`.

A regressão descrita no anexo 4 é procedente pela leitura do código. A reprodução executada nesta cópia [nao verificado].

## 2. Censo de leitores e escritores

### Decisões diretamente afetadas

| Símbolo ou valor | Escritor e leitores encontrados |
|---|---|
| `_orfao_resolvido_cross_meianoite` | Definição em `app/chamados/services/disputa_emissao.py:786`. Um chamador de produção, na linha 881. Reexportação em `app/chamados/models.py:5595`. |
| `motivo_fora_da_fabrica` | Define a causa nas linhas 845–886. Leitores diretos em `app/chamados/services/disputa_emissao.py:894` e `app/chamados/services/pergunta_no_app.py:186`. Autoridade registrada em `app/core/juizes.py:306`. |
| `turno_fechado_na_virada` | Produzido em `app/chamados/services/disputa_emissao.py:882`. Nome e dono `sistema` em `app/chamados/services/pergunta_no_app.py:39`. |
| `chamado_orfao_e_regularizavel` | Projeta a causa para booleano em `app/chamados/services/disputa_emissao.py:888-894`. Reexportado em `app/chamados/models.py:5595`. |

### Consumidores do booleano

| Porta | Local |
|---|---|
| Repasse, complemento e filtro sob trava | `app/chamados/services/disputa_emissao.py:1192,1219` |
| Ação do admin de iniciar disputa | `app/chamados/services/acoes_disputa.py:240-252` |
| Modal, por alias `_orf_chk` | `app/chamados/views.py:925-928,975` |
| Desenlace do chamado, por alias `_orf` | `app/chamados/services/fio.py:744-761` |
| Contador do contexto parcial, por alias `_orf_chk` | `app/chamados/services/fio.py:799-832` |
| Alerta de turno | `app/ponto/management/commands/processar_alertas_turno.py:375-385` |
| Alerta avançado | `app/ponto/management/commands/processar_alertas_avancados.py:182-192` |
| Detector de ausência | `app/ponto/management/commands/detectar_ausencias.py:808-818` |

Os três comandos estão declarados no cron, respectivamente a cada 5, 30 e 5 minutos. Execuções efetivas em produção [nao verificado]. `app/config/crons.py:397-399`.

O detector também entra diretamente pelo repasse na linha 830, alcançando a guarda interna. `app/ponto/management/commands/detectar_ausencias.py:825-830`.

### Consumidores da causa

- `retencao` alimenta `medir` e `do_dia`. Estes publicam causa, dono, contagens e diagnóstico por chamado. `app/chamados/services/pergunta_no_app.py:174-206,226-281`.
- Os comandos `chamados_vivos_sem_pergunta_no_app` e `perguntar_chamados_sem_pergunta` consomem a medição. O segundo seleciona `fabrica_nao_rodou` para repasse. `app/chamados/management/commands/chamados_vivos_sem_pergunta_no_app.py:13-23`; `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:20-32`.
- O placar lê a distribuição por causa. `bin/placar_code.sh:319-322`.
- A cobrança manual lê `do_dia` e pode chamar o repasse. `app/chamados/services/cobrar_dia.py:45-70`; `app/chamados/views_cobrar.py:332-347`.
- O diagnóstico do colaborador lê `do_dia`, inclusive pela API de mensageria e pela ficha. `app/ponto/services/dia_do_colab.py:105-113`; `app/api/views_mensageria.py:1992-1993`; `app/colaboradores/services/ficha.py:281-282`.
- O template consome `chamados_orfaos_count` e o desenlace para exibir a ação de cobrança. `app/templates/chamados/partials/modal_fio.html:118-121,663-676`; `app/chamados/services/desenlace.py:98`.

### Escritores do efeito

A guarda atual é somente leitura. O efeito gravado ocorre quando seu consumidor admite o chamado no repasse.

| Efeito | Escritor existente |
|---|---|
| Chamado pai | `ChamadoColaborador.abrir`, chamado em `app/chamados/services/disputa_emissao.py:1254` |
| Disputa e motivos | `app/chamados/services/disputa_emissao.py:1273-1283,1417-1420` |
| Pergunta, destino e dia do evento | `PerguntaDisputa.abrir`, chamado em `app/chamados/services/disputa_emissao.py:936-951` |
| Estado do chamado admitido | `ch.analisar()` em `app/chamados/services/disputa_emissao.py:1215,1323,1385-1415` |

### Campos de entrada

- `Turno.data_turno`, `entrada`, `saida`, `aberto`, `cross_meianoite` e `batidas` são publicados por `_mk`. Os fechamentos complementares também atualizam a saída, o estado e a virada por `_replace`. `app/ponto/turnos.py:319-331,1081-1085,1171-1173`.
- `contexto_json.data_turno` e `entrada_timestamp` são gravados pelos emissores de turno aberto. `app/ponto/management/commands/processar_alertas_turno.py:335-352`; `app/ponto/management/commands/processar_alertas_avancados.py:129-137`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128,151-156`.
- A triagem da saída órfã já pede o dia ao `_T1` antes da emissão. `app/ponto/services/triagem_batida.py:739-754`.

A cura proposta altera a decisão de elegibilidade e seus valores derivados. Os campos acima são insumos de leitura. `app/chamados/services/disputa_emissao.py:786-814,877-894`.

### Testemunhas localizadas

Testes diretos da função e da guarda: [nao verificado]

- `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`.
- `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
- `app/chamados/tests/test_c5_fabrica.py:34-41`.
- `app/chamados/tests/test_pergunta_no_app_causas.py:33-55,65,102-116`.
- `app/chamados/tests/test_chamados_models.py:64-97`.
- `app/chamados/tests/test_o261_fabrica_le_a_lampada.py:60-105`.
- `app/chamados/tests/test_desligado_porta_do_chamado.py:317,386,522,561`.
- `app/chamados/tests/test_cobparc_rotulo_retencao.py:46`.
- `app/chamados/tests/test_e4a2_c5_memoria.py:206`; `app/chamados/tests/test_e4a2_nunca_bateu.py:202`.
- `app/ponto/tests/test_intervalo_fio_escopo.py:60`.

Dublês e consumidores em teste: [nao verificado]

- `app/chamados/tests/test_e1_fila_v2_2_recusa.py:94`; `app/chamados/tests/test_e1_fila_v2_2_consumidores.py:116`; `app/chamados/tests/test_e1_v9.py:439`.
- `app/ponto/tests/test_atela_pergunta_sem_par.py:642`; `app/ponto/tests/test_os6_turno_aberto_saida.py:476`.
- `app/folha/tests/test_os6_botao_do_dia_c2.py:175`; `app/folha/tests/test_os6_botao_do_dia_c5.py:119`.

Selos:

- `app/ponto/tests/test_contract_no_batida_date.py:173-174,423-432`.
- `app/core/tests/test_medida_turno_do_par.py:206,264,522-547`.
- `app/ponto/tests/test_contract_no_inline_turno_pairing.py:30,58`.
- `app/chamados/tests/test_contract_leitores_vitalidade.py:68`.

Censo estático dos símbolos, aliases e valores acima. Chamadas construídas dinamicamente em execução [nao verificado].

## 3. Leis herdadas e cortes

| Lei | Aplicação à H |
|---|---|
| L-001 e L-002 | Cura na origem da decisão. Fábrica lê a autoridade existente. `app/docs/LEIS.md:59-60`. |
| L-003 | Medida pela função real. `app/docs/LEIS.md:61`. |
| L-004, L-005 e L-007 | Escopo literal, construção em cópia e preservação dos escritores canônicos. `app/docs/LEIS.md:62-65`. |
| L-025 | Universo apurável exclui retratadas. `app/docs/LEIS.md:76`. |
| L-085 | A jornada pertence ao dia de início julgado. `app/docs/LEIS.md:119`. |
| L-087 | Papel da marca vem da autoridade do turno e da ata. `app/docs/LEIS.md:121`. |
| L-088 | Furo permanece pergunta em aberto. `app/docs/LEIS.md:122`. |
| L-090 | Competência pelo corte cadastrado. `app/docs/LEIS.md:125`. |
| L-099 | Divergência tem dono. `app/docs/LEIS.md:124`. |
| L-102 e L-103 | Preservar a distinção entre turno sem par e valor apurado. `app/docs/LEIS.md:130-131`. |
| L-110 | Casos pela regra antes do código. DIFF mede impacto. `app/docs/LEIS.md:138`. |
| L-117 | Lei nova depende de corte literal do Ronald. `app/docs/LEIS.md:140`. |
| L-121 e L-123 | Projeções pela porta e padrão declarado. `app/docs/LEIS.md:144,146`. |
| L-129 | Pergunta devida pelo colaborador pertence ao seu fio. `app/docs/LEIS.md:151`. |
| L-132 | Par posterior à troca de vínculo constitui nova jornada. `app/docs/LEIS.md:155`. |
| L-092 e L-113 | Proteções do gravado, TXT, trilha e DIFF conforme cortes vigentes. `app/docs/LEIS.md:127,160-161`. |

Valem o PROIBIDO do DIVIDA-A-ZERO, o limite de uma volta e a proibição de mudança de cálculo junto com a leitura. `app/docs/CORTES.md:809-815,946`.

O aval anterior de volta adicional foi consumido e a disputa retirada da junção pelo bloqueio de dois turnos. A causa H recebe sua construção própria pelo novo aval fornecido. `app/docs/RELATO.md:108,1181`; anexo `x_1_aval.txt`, item (2), H.

## 4. Contrato de entrada e custo

**Unidade da decisão** — chamado, colaborador e fato cobrado. A identidade do turno pode ser mais específica que o dia. `app/chamados/juizes.py:2457-2464,2493-2504`.

O dia da cobrança vem de `chamados.juizes.dia_do_fato`, com precedência de célula, contexto declarado, batida, disputa e contexto fraco. `app/chamados/juizes.py:90-141,144-174`.

O dia das marcas vem de `_T1`, registrado como `ponto.turnos.turnos_do_colab`. `app/core/juizes.py:215-216`.

### Carga

- Janela apresentada atualmente: D−2 até D+3, seis datas inclusivas. `app/chamados/services/disputa_emissao.py:803-805`.
- A carga real julga o histórico apurável do colaborador e recorta a apresentação pelo dia julgado. `app/ponto/turnos.py:1864-1883,3154-3249`.
- Batidas ordenadas por colaborador, instante e PK. Retratadas excluídas, pendentes de DP incluídas. `app/ponto/turnos.py:2997-3030,3172-3182`.
- Vínculos candidatos, células gravadas, geradoras e DNA alimentam o mesmo pareador. `app/ponto/turnos.py:3205-3243`.
- A geometria por segmento consulta o vínculo que responde pelo dia. `app/ponto/turnos.py:1925-1967`.
- Uma marca apurável sem reclamante conserva o dia publicado pelo mapa do juiz. Uma marca ausente do universo devolve `None` na consulta por PK. `app/ponto/turnos.py:3084-3111,3119-3128`.

### Custo

Pelo código, a carga básica compreende:

- Uma consulta de histórico de batidas. `app/ponto/turnos.py:3172-3182`.
- Uma consulta de células. `app/escala/alimentacao.py:54-82`.
- Uma consulta de vínculos, mais uma condicional para geradoras faltantes. `app/escala/alimentacao.py:150-162`.
- DNA extraído das células já carregadas. `app/escala/utils.py:85-109`.

A proposta usa a mesma lista de turnos para localizar o fechado e verificar a existência do aberto. Acréscimo pretendido de consultas nessa decisão: zero. Total efetivo, inclusive consultas indiretas de `dia_do_fato`, [nao verificado]. Medir com `CaptureQueriesContext`, incluindo os dois passes do repasse. `app/chamados/services/disputa_emissao.py:1192,1219`; `app/ponto/tests/test_colabs_em_turno_stored.py:54-56`.

## 5. Matriz pela regra

Nos casos abaixo, `R` significa regularizável pela guarda H e `V` significa retirada pela causa `turno_fechado_na_virada`. As demais condições da fábrica devem ser satisfeitas pela fixture. A emissão efetiva ainda passa pela ata, cobertura, base, deduplicação e portas de nascimento. `app/chamados/services/disputa_emissao.py:845-894,921-951,1192-1233,1360-1415`.

**Resposta da regra antes da leitura comparativa do código:**

| Caso | Cadastro e batidas | Regra e RED exigido | Código atual, por inspeção |
|---|---|---|---|
| H1 | Noturno D, E D 19:00, S D+1 07:00. Cobrança da saída de D. | V. Controle de turno efetivamente fechado. L-085, L-088. | V. `disputa_emissao.py:810-813`. |
| H2 | Previsto D 23:50–07:50. E D+1 00:02, S 07:50. Cobrança de D. | V. Os 468 minutos pertencem a D. RED exige retirada do falso órfão. L-085. | R pela guarda H, pois as duas datas civis coincidem. `turnos.py:306-331`; `disputa_emissao.py:810-814`. |
| H3 | Mesmo cadastro, somente E D+1 00:02. | R. Turno aberto, zero minuto pareado. RED preserva a pergunta. L-088, L-103. | R. `disputa_emissao.py:806-807`. |
| H4 | Mesmo cadastro, somente S D+1 07:50. | R. Falta entrada. RED preserva a saída órfã. L-085, L-088. | R. `disputa_emissao.py:806-807`. |
| H5 | E D 19:00, S D+1 07:00, E D+1 19:00 aberta. Cobrança da última E. | R. O fechado anterior pertence a D. RED exige cobrança de D+1. L-085, L-088. | V pela saída física do primeiro turno. `disputa_emissao.py:810-813`. |
| **H6 — jga6** | Previsto 20/11 23:50–07:50. E 21/11 00:02, S 01:00, E 03:00. Cobrança da terceira marca em 20/11. | **R.** Dois turnos do mesmo dia julgado, primeiro fechado, segundo aberto. RED obrigatório pela fábrica real. L-088. | R. A cura ingênua usando apenas dia julgado e virada devolveria V. `turnos.py:319-331,1241-1290`; `disputa_emissao.py:810-814`. |
| H7 | Mesmo H6, cobrança sem identidade de entrada. | R. A premissa pode pertencer ao aberto. Controle da proteção conservadora existente. L-088. | R. `disputa_emissao.py:810-814`; regra irmã `triagem_batida.py:562-583`. |
| H8 | Mesmo H6, carimbo identifica precisamente a entrada do fechado. | V quando a identidade e a jornada confirmarem o mesmo fato. O chamado da terceira marca continua R. RED distingue os dois chamados. L-085, L-088. | R pela guarda civil atual. `disputa_emissao.py:810-814`; identidade em `chamados/juizes.py:2457-2464`. |
| H9 | Chamado legado `saida_sem_entrada` de D+1, E D 19:00, S D+1 07:00; única fonte compatível. | V. Preservar o contrato do legado. | V. Testemunha existente `app/chamados/tests/test_guard_cross_meianoite.py:37-42`. |
| H10 | Mesmo H9, mais saída realmente órfã de D+1, por exemplo S 15:00 sem entrada, fora do envelope anterior. | R para a saída órfã real. RED exige que o par vizinho não a absolva. L-088. | V se a guarda alcançar o par anterior. `disputa_emissao.py:803-813`; `turnos.py:302-305,1501-1502`. |
| H11 | Corte 21. Previsto 20/12 23:50–07:50; E 21/12 00:02, S 07:50. | V para o fato de 20/12, competência 12. Os 468 minutos da jornada pertencem à 12. L-085, L-090. | R pela guarda H. `disputa_emissao.py:810-814`; `ponto/janelas.py:22-48`. |
| H12 | Vínculo A até D, noturno; B desde D+1, diurno. E D 22:00, S D+1 02:00; nova E D+1 06:00 aberta. | R para o novo turno B. Os 240 minutos do fechado pertencem a A. L-132, L-088. | V se T1 devolver o par fechado anterior, pela inclusão civil de D+1. `turnos.py:1925-1967`; `disputa_emissao.py:810-813`. |
| H13 | Marca identificada na cobrança foi retratada, ou nenhuma borda julgada corresponde à marca. Outro par fechado existe na janela. | A guarda H deve conservar a cobrança para as demais autoridades. RED exige ausência de absolvição por terceiro fato. L-025, L-088. | Pode devolver V pelo outro par. `disputa_emissao.py:803-813`; `turnos.py:3084-3111`. |
| H14 | Noturno E D 22:00, intervalo S D+1 00:30/E 01:30, saída final ausente. | R. Controle do intervalo que cruza a meia-noite. L-087, L-088. | R. `app/chamados/tests/test_cross_meianoite_nucleo.py:30-37`. |
| H15 | Comercial E D 08:00, S D 12:00, sem cruzamento. | R pela guarda H. Controle de mesma data, sujeito às demais guardas. | R. `app/chamados/tests/test_cross_meianoite_nucleo.py:46-52`. |
| H16 | Chamado de furo com marco nomeado pela ata, chamado encerrado ou dia nunca bateu. | Preservar a precedência já existente. | Retorno anterior à guarda H. `disputa_emissao.py:851-873`. |
| H17 | Turno fechado acima de 26 horas, fornecido como teste de contrato da guarda. | Preservar a exclusão de duração existente. | R. `disputa_emissao.py:808-809`. | [nao verificado]

Os caminhos abreviados `disputa_emissao.py`, `turnos.py` e `triagem_batida.py` referem-se, respectivamente, a `app/chamados/services/disputa_emissao.py`, `app/ponto/turnos.py` e `app/ponto/services/triagem_batida.py`.

Há uma correção necessária à tabela do Opus. A afirmação de que H2 já absolve a cobrança de D contraria a condição efetiva `de != ds`. Também um fechamento ocorrido dentro do mesmo dia civil permanece fora desta guarda. `app/chamados/services/disputa_emissao.py:810-814`.

Os resultados são deduções estáticas. RED executado, resultado da fixture completa sob a O121 e minutos efetivamente lavrados [nao verificado].

## 6. Desenho mínimo

**Uma construção, na fábrica existente.**

1. Entregar à guarda o chamado, o motivo canônico e o dia já resolvido por `dia_do_fato`. O único chamador de produção dispõe desses três insumos. `app/chamados/services/disputa_emissao.py:877-882`.
2. Conservar uma única carga de `turnos_do_colab` e o limite de 26 horas. Selecionar o fechado por `data_turno`, `cross_meianoite` e suas bordas julgadas. `app/chamados/services/disputa_emissao.py:803-809`; `app/ponto/turnos.py:319-331`.
3. Quando houver identidade de entrada, usar `chave_do_turno` para localizar o fato. A casa já distingue turnos do mesmo dia dessa forma. `app/chamados/juizes.py:2457-2464,2493-2504`; `app/chamados/reconciliador.py:145-156`.
4. Sem identidade conclusiva, proteger a cobrança diante de outro turno aberto do dia julgado. É a proteção existente no fechamento automático de chamados. `app/ponto/services/triagem_batida.py:562-583`.
5. Para `saida_sem_entrada` legado, conservar a comparação com a data física da saída exclusivamente para identificar a fonte histórica, exigindo ausência de saída órfã concorrente. Há precedente de identificação única da fonte histórica e controle funcional desse legado. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:17-23,95-109`; `app/chamados/tests/test_guard_cross_meianoite.py:37-42`.
6. Manter `turno_fechado_na_virada`, sua tradução, a autoridade C12 e as portas existentes de gravação. `app/chamados/services/disputa_emissao.py:882-894`; `app/chamados/services/pergunta_no_app.py:39`; `app/core/juizes.py:306`.

### Arquivos propostos

| Arquivo | Trabalho |
|---|---|
| `app/chamados/services/disputa_emissao.py` | Cura conjunta dos sítios 810–811 e passagem dos insumos no chamador 881. |
| `app/chamados/tests/test_guard_cross_meianoite.py` | RED pela fábrica, incluindo H5, H6, H8, H9 e H10. |
| `app/chamados/tests/test_cross_meianoite_nucleo.py` | Controles do núcleo e adequação das chamadas diretas ao contrato da guarda. |
| `app/ponto/tests/test_contract_no_batida_date.py` | Baixa das duas entradas J, com eventual registro P da ident

[truncado em 20000 de 27794 caracteres]

## 22/12 13:07 · sessao 4aef3a7a24d6 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construtor F apos pouso da O121, com RED pela regra e uma volta | onde: app/escala/utils.py:1994

# Dossiê F — destino da sobra na grade

## 1. Mapa e veredito

**A dívida é real e a cura envolve mais que a atribuição da sobra livre.** Há cinco pontos dependentes do mesmo significado de dia.

| Lugar | Decisão atual |
|---|---|
| `app/escala/utils.py:1874-1929` | A sobra do alinhamento pertence à linha que a produziu. |
| `app/escala/utils.py:1991-2012` | A sobra livre pertence à data civil. Nessa linha pode ocupar um slot de intervalo, virar órfã ou desaparecer pelo recorte da janela. |
| `app/escala/utils.py:2025-2028` | A cobertura de ausência recebe as sobras agrupadas pela linha escolhida. |
| `app/escala/utils.py:2150-2230` | A reconciliação procura a entrada no dia do turno e a saída noturna no dia seguinte. |
| `app/ponto/services/vigia_pareador_celula.py:84-114` | O vigia procura a sobra na data civil da borda. |

O sistema já acerta quando a marca é devidamente casada, quando o dia civil coincide com o julgado e quando a sobra livre pertence efetivamente ao dia civil. A classe restante tem dois escritores do significado de dia, contrariando a L-085 e o contrato de T1. (`app/escala/utils.py:1874-1929,1991-2012`; `app/ponto/turnos.py:3041-3069`)

A exposição medida é de **23 pessoas em 88 dias na competência 11 e 34 pessoas em 169 dias na competência 12**, sobre o universo informado de 601 pessoas. (`app/docs/RELATO.md:1059`)

Há um achado adicional ao laudo antigo. Mudar a linha da sobra da madrugada também exige transportar seu deslocamento temporal para a cobertura parcial. Hoje `batidas_reais_do_dia` interpreta a hora da órfã como minuto da própria data. Uma S às 02:00 de D+1, transportada para D, passaria a ser interpretada como minuto 120 de D em vez de 1560. (`app/ponto/turnos.py:2770-2805`)

A cópia contém o registro textual de 29 sítios J. O sítio F continua registrado. O hash da árvore e a composição exata main + O121 são os informados no pedido, sem confirmação independente por metadados Git. (`app/ponto/tests/test_contract_no_batida_date.py:238,409`; [nao verificado])

## 2. Censo de escritores e leitores

### 2.1. Escritores e decisões internas

| Função ou valor | Escritor | Leitor imediato |
|---|---|---|
| Dia por PK | `app/ponto/turnos.py:3119-3129,3240-3246` | `dia_das_batidas`, recortes individuais e `CargaDaJanela`. |
| Vínculo do dia | `app/escala/utils.py:1434-1450` | Montagem da régua, dia de trabalho e overlays. |
| `consumed`, ocorrências alinhadas e ocupantes | `app/escala/utils.py:608-704` | Os dois builders. |
| `orfas_por_data`, `_sobras_por_linha` | `app/escala/utils.py:1928-1929` | Montagem de `dias_out`. |
| `orfas`, slot I, `_sobras_por_linha` | `app/escala/utils.py:1991-2012` | Ausência, reconciliação, razões e ata. |
| Limpeza de órfãs por folga, ausência e recorte | `app/escala/utils.py:1007-1025,1228-1253,1334-1344` | Grade publicada. |
| Direções das ocorrências | `app/escala/utils.py:1256-1272,2025-2028` | `batidas_reais_do_dia`, juiz da parcial. |
| `_saidas_da_parcial` | `app/escala/utils.py:1372-1374` | `_dar_razao_as_sobras`. |
| Retirada de sobra para acender ponta | `app/escala/utils.py:2186-2230` | Grade, ata e ensaio. |
| `razoes_orfas` | `app/escala/utils.py:1028-1059`; `app/escala/orfa_classe.py:79-120` | Ata e leitores de apresentação. |
| `minutos_realizados`, estado aberto e sem turno | `app/escala/utils.py:2231-2259` | Cartório, apresentação e classificação. |
| `n_orfas`, `orfas`, `razoes_orfas`, lâmpadas da ata | `app/ponto/services/cartorio.py:770-818` | Porta de lavra e leitores da ata. |
| `CelulaDia.ata` | `app/ponto/portas/celula.py:1697-1776` | Acervo gravado. |
| Contagem do vigia | `app/ponto/services/vigia_pareador_celula.py:44-116` | Command e alarme. |

A classificação de sobra já conserva `batida_id`, instante, data da linha, tipo, hora e razão. Essa representação permite transportar a ocorrência inteira. (`app/escala/orfa_classe.py:111-120`)

### 2.2. Chamadores diretos da grade viva

| Porta | Chamadores de produção localizados |
|---|---|
| `montar_grade_prevista_periodo_por_turno` | Dispatcher em `app/escala/utils.py:2282`; detector de par-relâmpago em `app/ponto/management/commands/detectar_par_relampago.py:85-93`. |
| `montar_grade_prevista_periodo` | Cartório em `app/ponto/services/cartorio.py:1397`; reconciliador em `app/ponto/management/commands/reconciliar_grade.py:117`; contrato de render em `app/escala/utils.py:2542`. |
| `montar_grade_prevista` | Builder legacy em `app/escala/utils.py:1112`. |
| `grade_espelho_janela` | Espelho em `app/ponto/services/espelho.py:510-512`; calendário em `app/colaboradores/services/calendario.py:538-543`; PDF em `app/relatorios/pdf_espelho.py:277-280`; fechamento em `app/ponto/services/fechamento.py:603-606`; simulador em `app/ponto/services/simular_dia.py:5-9`; alias `_contrato` em `app/ponto/management/commands/mapa_divergencia.py:40`. |
| `grade_dia` | Simulação do Trabalhou em `app/ponto/services/veredito_celula.py:407-409`; flip automático em `app/ponto/services/flip_auto.py:312-313`. |

O simulador decide se um candidato deixa o dia perfeito examinando também a existência de órfãs. Portanto, a mudança da linha pode afetar a oferta e a aceitação do candidato. (`app/ponto/services/simular_dia.py:12-23`; `app/ponto/services/veredito_celula.py:410-414`)

### 2.3. Leitores da ata e efeitos publicados [nao verificado]

| Campo ou consumidor | Referências |
|---|---|
| Vinculação da sobra à batida por PK, com tratamento de foto legada | `app/escala/services/leitor_celula.py:254-334` |
| Grade lavrada | `app/escala/services/leitor_celula.py:553-556` |
| Quantidade de batidas e status | `app/ponto/status_dia.py:166-188`; `app/ponto/services/cartorio.py:1702-1708` |
| Fato do dia, classificação e narrativa | `app/ponto/supra_juiz.py:371,595-612` |
| Trabalho em dia sem trabalho | `app/chamados/juizes.py:575` |
| Ponta faltante e pergunta correspondente | `app/escala/orfa_classe.py:49-55`; `app/ponto/services/cartorio.py:842-850,1680-1683` |
| Papel da batida na ata | `app/ponto/juiz_batida.py:229-247`; `app/ponto/turnos.py:1747-1819` |
| Espelho e anomalias | `app/ponto/services/espelho.py:255-259,523,715,781-798,879` |
| Turnos abertos publicados | `app/ponto/services/espelho.py:371-403,636` |
| Fechamento e sobras vinculadas | `app/ponto/services/fechamento.py:593-616,1289` |
| Calendário | `app/colaboradores/services/calendario.py:533-545,786,835-843` |
| PDF | `app/relatorios/pdf_espelho.py:266-280,401,585` |
| Contagem de sobras no dia do colaborador | `app/ponto/services/dia_do_colab.py:158-160` |
| Causa da retenção | `app/folha/causas.py:73,123,154-184`; `app/folha/export.py:1274-1276` |
| Bordas do realizado | `app/ponto/services/bordas_realizado.py:49-68` |
| Cluster espúrio | `app/ponto/services/cluster_espurio.py:31-38,156-213` |
| Esmeril | `app/ponto/services/esmeril_espelho.py:142-166,280-302` |
| Furos diários e ranking | `app/escala/services/furos_diarios.py:12-34,135,183`; `app/ponto/portas/celula.py:1932-1948` |
| Materialização de chamado | `app/chamados/services/materializacao.py:467,527-528,577-578` |
| Propositor, análise de dia | `app/ponto/propositor.py:39-61` |
| Proposta de reorganização | `app/ponto/management/commands/propor_reorganizacao.py:65,104` |
| Tripwire de sobra na borda | `app/ponto/management/commands/tripwire_celulas.py:135-197,266-298` |

O leitor `orfas_e_isencao_da_ata` também existe em `app/relatorios/cartao_pela_celula.py:271-289`. A busca nominal encontrou os testes `app/relatorios/tests/test_cartao_pela_celula.py:159-166` e `app/ponto/tests/test_razao_sobra_porta_pdf.py:180`, com zero chamadores de produção encontrados. A exclusão desse sítio é matéria separada de L-111.

### 2.4. Commands, cron e templates

| Caminho | Referência |
|---|---|
| `reconciliar_grade`, 06:19 | `app/config/crons.py:503` |
| `tripwire_celulas`, 06:05 | `app/config/crons.py:470` |
| `detectar_cluster_espurio`, 06:24 | `app/config/crons.py:647` |
| `detectar_par_relampago`, 06:26 | `app/config/crons.py:656` |
| `processar_cartorio --apply`, 06:27 | `app/config/crons.py:671` |
| `supra_juiz`, 07:31 | `app/config/crons.py:648` |
| `flip_automatico`, 07:49 | `app/config/crons.py:756` |
| `apurar_furos_diarios`, encadeado ao cartório | `app/config/crons.py:1650` |
| `vigia_pareador_celula --alarme` | `app/config/crons.py:1912`; `app/ponto/management/commands/vigia_pareador_celula.py:38-52` |
| HTML do espelho | `app/templates/ponto/espelho.html:155-162,181,259-266` |
| HTML do calendário | `app/templates/colaboradores/partials/_calendario_grade.html:141` |

A frequência efetiva de execução em produção é [nao verificado].

### 2.5. Caminho legacy

O dispatcher conserva o rollback por `GRADE_POR_TURNO=False`. O valor padrão da configuração é verdadeiro. O valor em produção é [nao verificado]. (`app/config/settings/base.py:166`; `app/escala/utils.py:2278-2287`)

O legacy tem o mesmo problema na conservação civil e um segundo problema de geometria. Cada segmento monta e recorta suas próprias linhas antes da união. Uma sobra julgada de outro segmento precisa chegar à linha destinatária, inclusive na troca para dia sem vínculo. (`app/escala/utils.py:837-849,1090-1118`)

O registro atual classifica o sítio legacy como E, sob a premissa de que a sobra não tem turno reclamante. O código apenas verifica `consumed`. Essa premissa é insuficiente. (`app/ponto/tests/test_contract_no_batida_date.py:233`; `app/escala/utils.py:840-848`)

**Conclusão do censo:** há uma dívida J registrada na causa F e uma derivação legacy cuja classificação E necessita prova ou remoção da derivação na mesma construção. O censo acima cobre referências estáticas localizadas, inclusive aliases explícitos. Eventuais chamadas construídas dinamicamente e o universo efetivamente executado são [nao verificado].

## 3. Leis e cortes herdados

| Lei | Aplicação na F |
|---|---|
| L-002 | Tela, ata, PDF e contadores consomem a autoridade comum. `app/docs/LEIS.md:60` |
| L-007 | Escritor canônico da ata e trilha de alteração. `app/docs/LEIS.md:65` |
| L-025 | Universo apurável exclui retratadas. Exibição conserva a marcação crua. `app/docs/LEIS.md:76` |
| L-031 e L-032 | Conservar a regra de intervalo e a distinção entre intervalo e sobra. `app/docs/LEIS.md:79-82` |
| L-084 | Cadastro incoerente com as duas pontas conserva o tratamento próprio. `app/docs/LEIS.md:118` |
| L-085 | Jornada pertence ao dia de início julgado. `app/docs/LEIS.md:119` |
| L-088 e L-089 | Furo, falta e efeito de ausência conservam seus significados. `app/docs/LEIS.md:122-123` |
| L-090 | Competência conforme cadastro da empresa. `app/docs/LEIS.md:125` |
| L-099 | Coerência e idempotência, com dono da divergência. `app/docs/LEIS.md:124` |
| L-102 e L-103 | Sem turno pareado conserva palavra e zero declarado nos respectivos consumidores. `app/docs/LEIS.md:130-131` |
| L-110 e L-114 | RED pela regra, DIFF como medida de impacto. `app/docs/LEIS.md:138,159` |
| L-111 | Zero chamador comprovado implica retirada da resposta morta. `app/docs/LEIS.md:139` |
| L-113 | Preservação da trilha, TXT anterior e DIFF antes de ato de frota. `app/docs/LEIS.md:160` |
| L-115 | Preservar saída posicional após pausa fechada, raio do marco e L-084. `app/docs/LEIS.md:158` |
| L-123 | Declarar o padrão realizado pela cura. `app/docs/LEIS.md:146` |
| L-132 | Respeitar a divisão das jornadas na troca de vínculo. `app/docs/LEIS.md:155` |

Cortes específicos:

- **PDF-SEM-REGRA-PROPRIA.** Marca reclamada aparece no dia do juiz. Marca sem reclamante aparece no dia em que aconteceu, pela resposta da autoridade. (`app/docs/CORTES.md:430`)
- **PARCIAL-BORDA-V2-2511.** S no início e E no fim da ausência parcial estão fora, com precisão de minuto. (`app/docs/CORTES.md:750`)
- **LEIS-AGRUPA-87-0612-1900.** A consulta de tentativa também pertence ao juiz do dia da batida. (`app/docs/CORTES.md:759`)
- **DIVIDA-A-ZERO-1812-1410 e MOTOR-14-VOLTA-2112-0145.** Juiz novo proibido, regra de cálculo protegida, catraca protegida, competência exportada intocada nesta obra. Dia desconhecido sem derrubar mensal ou reter TXT. (`app/docs/CORTES.md:809-815,946`)
- **DIA-POR-CAUSA-V2-2212-1250.** F em uma construção após D, E e G e após o pouso da O121. A e B permanecem aguardando seu próprio aval. (`x_1_aval.txt:5-15`, texto fornecido) [nao verificado]

## 4. Contrato de entrada

O dia deve sair de **`ponto.turnos._dia_das_batidas_puro`**, já consumida por `dia_das_batidas` e pela carga. A resposta pública tem unidade `date`, indexada por PK da ocorrência. (`app/ponto/turnos.py:3041-3069,3119-3129`)

| Aspecto | Contrato |
|---|---|
| Fonte | Histórico da pessoa julgado com células, DNA e vínculos. `app/ponto/turnos.py:3154-3240` |
| Universo | Marca apurável, incluindo pendente de DP. `app/ponto/turnos.py:2997-3029` |
| Exclusão | Retratada sai da apuração. `app/ponto/turnos.py:3022-3029` |
| Identificação | PK por ocorrência. `app/ponto/turnos.py:3058-3063` |
| Janela | Histórico inteiro, resposta recortada com pad de dois dias anteriores e um posterior, incluindo membros dos turnos apresentados. `app/ponto/turnos.py:1848-1861,3241-3246` |
| Escala | Vínculo vigente pela juíza, DNA congelado e cadastro como alimentação. `app/escala/utils.py:1434-1450,1568-1586,1780-1781` |
| Grade | `locs` com instante local, tipo, flag de intervalo e ocorrência. Peneira E/S e deduplicação existente. `app/escala/utils.py:1478-1493,1549-1555` |
| Ensaio | Histórico substituído em memória no intervalo ensaiado. PK sintética negativa distingue as marcas. `app/escala/utils.py:1460-1476`; `app/ponto/services/veredito_celula.py:467` |

Distinções indispensáveis:

1. PK conhecida e reclamada recebe `data_turno`.
2. PK conhecida sem reclamante recebe do próprio juiz o dia em que aconteceu.
3. PK ausente da resposta permanece desconhecida.

A terceira condição difere semanticamente da segunda. (`app/ponto/turnos.py:3084-3110,3119-3129,3241-3246`)

### Carga e custo

A grade já realiza dois julgamentos:

- Pré-passagem com as células carregadas, inclusive reserva do intermitente. (`app/escala/utils.py:1603-1628`)
- Julgamento com a ata formada pela montagem corrente. (`app/escala/utils.py:2062-2078`)

O carregador já devolve o par `(turnos, dias)`. A perda da resposta do dia ocorre nas duas portas que devolvem somente `turnos`. (`app/ponto/turnos.py:1880-1885,3240-3248,3389-3397`)

**Desenho proposto:** transportar os dois resultados já produzidos em cada passagem. O incremento de consulta para obter o mapa dessa mesma passagem é zero por construção. A pré-passagem alimenta o destino das sobras e o julgamento seguinte alimenta a reconciliação e o realizado. (`app/ponto/turnos.py:3240-3248`; `app/escala/utils.py:1603-1628,2078,2231-2242`)

Não há medida de consultas executadas nesta cópia. O ganho real, regressão de custo ou diferença entre os mapas das duas passagens é [nao verificado]. O teste de carga já distingue ata gravada de ata montada. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:119-170`)

## 5. Matriz de casos pela regra

Casos construídos abaixo. D representa o dia previsto do turno. Minutos brutos são diferenças dos instantes nos casos especificados, sem pausa. Os resultados atribuídos ao código são deduções de leitura. Execução dos casos e RED observado são [nao verificado].

| Caso | Cadastro e batidas | Regra e RED exigido | Resposta do código atual |
|---|---|---|---|
| F1 | D 23:50–07:50. E00:02/S07:50 de D+1 | 468 min brutos em D. Marcos cumpridos em D, nenhuma transferência para D+1. Controle L-085. `app/docs/LEIS.md:119` | As marcas cabem no envelope e podem acender os marcos em D. `app/escala/utils.py:661-704` |
| F2 | Mesmo cadastro, sem pausa. E01:30/S07:50 de D+1, ambas reclamadas por D | 380 min brutos em D. Entrada tardia reconciliada em D. RED pela grade pública. `app/docs/LEIS.md:119,158` | Entrada a 100 min do marco, fora do raio de 90. Sobra livre em D+1 e reconciliação da entrada em D. `app/escala/utils.py:1409,661-665,1994,2176-2188` |
| F3 | D 19:00–07:00 com intervalo livre. E19:00, E06:54 espúria sem reclamante, S06:55 de D+1 | Par bruto de 715 min. Espúria em D+1, sem intervalo fabricado. RED distingue PK da borda e PK espúria. `app/docs/LEIS.md:76,79,119`; `app/docs/CORTES.md:430` | O alinhamento pode deixar a espúria na linha produtora D. O teste existente procura 06:54 como órfã de D. `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` |
| F4 | N em 20/12. E01:30/S07:50 de 21/12. Corte 21 | As duas marcas de F2 pertencem à competência 12. RED consulta ambas as competências e a janela terminada em 20/12. `app/docs/LEIS.md:119,125` | A sobra livre segue 21/12 ou fica fora da grade terminada em 20/12. `app/escala/utils.py:1994-1997` |
| F5 | Vínculo A noturno até D, B diurno desde D+1. Marcas de F2 | 380 min brutos da jornada de A. A sobra reclamada fica em A, sem fato fabricado em B. `app/docs/LEIS.md:119,155` | O endereço civil da sobra é a linha de D+1. `app/escala/utils.py:1994-2012` |
| F6 | A seguido de B. D 19:00–07:00. E19:00/S02:00; novo par E06:00/S08:50 de D+1 julgado em B | 420 min brutos em D e 170 em D+1. RED por PK e vínculo impede arrastar o novo par à véspera. `app/docs/LEIS.md:155` | Destino residual depende de consumo posicional e data civil. Resultado integral [nao verificado]. `app/escala/utils.py:1874-1929,1994` |
| F7 | S09:00 de D+1 genuinamente sem entrada e sem turno anterior reclamante | Marca conservada em D+1, zero de trabalho pareado. Controle de ausência de reclamante. `app/docs/LEIS.md:130-131`; `app/docs/CORTES.md:430` | Controle existente espera exatamente uma órfã na linha seguinte. `app/escala/tests/test_razao_sobra_fonte.py:113-130` |
| F8 | Duas ocorrências de PK distinta no mesmo minuto, sobreviventes do dedup existente, com direções opostas | Cada ocorrência conserva identidade, direção e dia do juiz. RED impede colapso por HH:MM ou remoção da ocorrência errada. `app/ponto/turnos.py:3058-3063` | Há conservação por lista e reconciliação por identidade, mas a direção temporal da linha e o destino podem divergir. `app/escala/utils.py:608-615,1256-1272,2186-2230` |
| F9 | Turno noturno D, parcial aprovada de 02:00–03:00 da madrugada seguinte, S residual às 02:00 | S encosta no início e está fora. RED irmão com E02:00 está dentro. Ambos recebem deslocamento 1560 desde D. `app/docs/CORTES.md:750`; `app/ponto/turnos.py:2739-2767` | A sobra na linha D recebe apenas 120 em `batidas_reais_do_dia`. `app/ponto/turnos.py:2801-2804` |
| F10 | PK retratada | Fora do julgamento e conservada na apresentação crua. Controle L-025. `app/docs/LEIS.md:76` | O intermitente e o ensaio filtram explicitamente. O reconciliador passa `c.batidas.all()` para a grade, exigindo controle da fronteira geral. `app/escala/utils.py:1464,1549-1555`; `app/ponto/management/commands/reconciliar_grade.py:117` |
| F11 | PK apurável fornecida à grade, sem resposta no mapa do juiz | Declarar desconhecida, conservar existência e identidade, sem produzir dinheiro ou acusação por dia presumido. RED por ausência explícita de resposta. `app/ponto/turnos.py:3084-3110`; `app/docs/CORTES.md:946` | Sobra livre cai na data civil sem distinguir ausência de resposta. `app/escala/utils.py:1994-2012` |
| F12 | Dia diurno, E08:00/S17:00, cadastro correspondente; sobras do próprio dia, se houver | Mesma grade, mesmos minutos, mesma ata e mesma cobrança. Controle de idempotência. `app/docs/LEIS.md:124,138` | A data civil coincide com o dia julgado. `app/escala/utils.py:1994`; `app/ponto/turnos.py:3119-3129` |
| F13 | Duas pontas a mais de três horas dos marcos | Preservar a classe CADASTRO, lâmpadas e realizado segundo L-084. Controle. `app/docs/LEIS.md:118` | Há guarda explícita na reconciliação. `app/escala/utils.py:2171-2174` |
| F14 | Sobra carimbada de intervalo, com slot I livre; repetir sem slot livre | O destino é o dia do juiz e o critério de ocupação conti

[truncado em 20000 de 34610 caracteres]

## 22/12 13:06 · sessao 07293f669612 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construcao unica da causa C apos O121 e causas D, E, G e F | onde: app/ponto/services/fechamento.py:1279

# Dossiê — causa C

## 1. Mapa curto

| Lugar | Decisão atual | Veredito |
|---|---|---|
| `credito_parcial.py:73` | Atribui o atraso ao dia civil da entrada. | Dívida real. Ignora o dia já apurado pelo motor. |
| `dia_pago.py:109` | Consulta o mapa do motor, com retorno ao dia civil quando falta a identidade do período. | Acerta quando o mapa responde. Conserva um segundo juiz para a ausência de resposta. |

O crédito tem **um chamador produtivo indireto**, pelo agrupador `atraso_por_dia`, utilizado pelo fechamento. O helper do DiaPago tem **dez chamadas produtivas**, distribuídas entre lavratura, calculador e testemunhas da folha. `app/ponto/services/credito_parcial.py:84`, `app/ponto/services/fechamento.py:1279`, `app/ponto/services/dia_pago.py:151`, `app/ponto/calculador/alimentacao.py:399`, `app/folha/porta_export.py:108`.

A causa C não está curada pelo fato de sua exposição medida ser zero. Os dois lugares permanecem J na catraca. `app/ponto/tests/test_contract_no_batida_date.py:323`, `:326`.

**Achado adicional para o desenho:** a dobra da folga em feriado utiliza `_dia_de` durante a composição do próprio mensal, antes da lavratura diária. Portanto, a recusa por cobertura incompleta precisa respeitar também essa fronteira. `app/ponto/services/fechamento.py:1237`, `:1245`.

## 2. Censo de leitores e escritores

### 2.1 Crédito parcial

| Valor ou função | Escritor/decisor | Leitores produtivos |
|---|---|---|
| Dia do período | `credito_parcial.py:73` | `atraso_por_dia`, `credito_parcial.py:84` |
| Minutos de atraso por dia | `credito_parcial.py:80` | `fechamento.py:1279` |
| Créditos por dia | `credito_parcial.py:35` | `fechamento.py:1280` |
| Crédito efetivamente usado | `credito_parcial.py:91` | `fechamento.py:1281` |
| `_atrasos_dia`, `_creditos_dia` | `fechamento.py:1279` | `abater_no_proprio_dia` em `:1281`, lavraturas motor e oráculo em `:1468` e `:1531` |
| `FechamentoMensal.horas_atraso` | `fechamento.py:1282`, persistência em `:1430` | Exportação, consultas do fechamento, relatórios e comparadores |
| `DiaPago.horas_atraso`, `detalhe.credito_parcial_min` | `dia_pago.py:293` | Leitores da lavratura e teste específico em `relatorios/tests/test_s3_cartao_le_dia_pago.py:159` |

Os caminhos nesta tabela são relativos a `app/ponto/services/`, exceto o teste de relatórios. [nao verificado]

As funções irmãs `parciais_pagas_por_dia`, `tem_ponta` e `parciais_com_ponta_por_dia` determinam o universo dos créditos e alimentam também o teto. Seus leitores incluem o motor e o calculador. Devem conservar o contrato atual. `app/ponto/services/credito_parcial.py:16`, `:50`, `:62`, `app/ponto/motor_calculo_v2.py:1442`, `app/ponto/calculador/alimentacao.py:620`.

### 2.2 Todas as chamadas produtivas de `_dia_de`

| Arquivo | Linha | Finalidade |
|---|---:|---|
| `app/ponto/services/dia_pago.py` | 151 | Agrupar dobra de folga-feriado |
| Mesmo | 198 | Períodos normais |
| Mesmo | 250 | FT com escala certa |
| Mesmo | 262 | FT promovida a feriado |
| Mesmo | 276 | FT sem escala certa |
| `app/ponto/calculador/alimentacao.py` | 399 | Dias com promoção a feriado |
| Mesmo | 413 | Distribuição das rubricas da partição FT |
| Mesmo | 424 | Demais períodos em dias com FT |
| `app/folha/porta_export.py` | 108 | Testemunha espelho × DiaPago |
| Mesmo | 346 | Testemunha do teto de HE |

`dobra_da_folga_feriado` possui três chamadas produtivas: mensal, lavratura diária e calculador. `app/ponto/services/fechamento.py:1245`, `app/ponto/services/dia_pago.py:261`, `app/ponto/calculador/alimentacao.py:402`.

### 2.3 Escritores e consumidores da lavratura

- **Mapa de identidade:** o motor escreve `id(periodo) → data_jornada` antes de inserir o período nas listas. O fechamento concatena as listas e mescla os mapas das fatias, mantendo as identidades. `app/ponto/motor_calculo_v2.py:2879`, `:2911`, `:2913`, `:3146`, `app/ponto/services/fechamento.py:427`, `:441`.
- **Lavratura:** `_lavrar_dia_pago` é alias da mesma função, chamado para as versões motor e oráculo. A substituição das linhas é atômica, mediante `delete` e `bulk_create`. `app/ponto/services/fechamento.py:1463`, `:1527`, `app/ponto/services/dia_pago.py:393`.
- **Retrato:** `retratar_exportada` lê o mensal gravado, a grade e as linhas existentes. Escreve os três campos de grade, podendo criar linhas. Não chama `_dia_de`. A justificativa antiga do fallback na docstring desse helper ficou obsoleta. `app/ponto/services/dia_pago.py:123`, `:546`, `:550`, `:622`.
- **Outras portas de escrita:** `apurar_furo_da_exportada` atualiza o furo e seu carimbo. `restaurar_fechamento` é a porta de restauração do mensal. `app/ponto/services/dia_pago.py:761`, `:763`, `app/ponto/services/fechamento.py:1712`.

### 2.4 Leitores dos valores publicados [nao verificado]

| Família | Leitores encontrados |
|---|---|
| TXT | `app/folha/export.py:400`, `:466`. A rubrica de atraso combina atraso com saída antecipada. |
| Testemunhas da folha | `app/folha/porta_export.py:108`, `:274`, `:346`, `:451`, `:623`, `:721` |
| Espelho | `app/ponto/services/espelho.py:117`, `:468`, `:854` |
| PDF e template | `app/relatorios/pdf_espelho.py:298`, `:468`, `:540`, `app/templates/ponto/espelho.html:53`, `:282` |
| Calendário | `app/colaboradores/services/calendario.py:26`, `:872` |
| API | `app/api/views.py:1430`, `:1455` |
| Cartão e extrato | `app/relatorios/cartao_pela_celula.py:134`, `:175`, `:336`, `:422`, `app/relatorios/views.py:554`, `:588` |
| Gestão de HE | `app/ponto/services/gestao_he.py:256`, `app/ponto/services/autorizacao_he_periodo.py:172` |
| Foto e auditoria | `app/chamados/services/foto_e4b.py:300`, `app/ponto/portas/regen_exportada.py:77`, `app/inteligencia/management/commands/calcular_scores.py:74` |
| Leitores internos da entidade | `app/ponto/services/dia_pago.py:634`, `:656`, `:777`, `:849`, `:930`, `:977`, `:1007` |

A identidade do dia afeta todas as rubricas transportadas pelos períodos, os detalhes de FT e crédito e a existência da linha diária. DSR reflexo e banco continuam na linha de ajuste. `app/ponto/services/dia_pago.py:198`, `:250`, `:262`, `:276`, `:293`, `:377`, `:381`.

### 2.5 Comandos, eventos e cron

- `recalcular_fechamento` e a tela entram pelo mesmo escritor. `app/ponto/management/commands/recalcular_fechamento.py:83`, `app/ponto/views.py:1265`.
- `lavrar_dias_pagos` utiliza fechamento e retrato. Sua modalidade de backfill escreve DiaPago, embora preserve o mensal. `app/ponto/management/commands/lavrar_dias_pagos.py:85`, `:108`, `app/ponto/services/fechamento.py:752`.
- `diff_calculador` intercepta `lavrar` pelo alias `_dpm`, captura resultado e partição FT e posteriormente chama `_rubricas_da_particao_ft`. É consumidor adicional do contrato da medição. `app/ponto/management/commands/diff_calculador.py:127`, `:140`, `:299`, `:300`.
- A revisão, os eventos e a regeneração também alcançam a lavratura. `app/ponto/services/fechamento.py:2334`, `:2375`, `:2416`, `:2488`, `app/ponto/portas/regen_exportada.py:286`.
- Os comandos de recálculo, backfill e DIFF são classificados como execução por ato. O cron `gerar_celulas` alcança indiretamente o mensal dos colaboradores tocados pelo evento. `app/config/crons.py:1126`, `:1139`, `:1239`.
- Frequência efetivamente executada e chamadas externas à cópia: [nao verificado].

### 2.6 Testes e aliases [nao verificado]

| Contrato | Testes localizados | [nao verificado]
|---|---|
| Crédito no dia próprio | `app/ponto/tests/test_credito_no_proprio_dia.py:66`, `:73`, `:80`, `:89` |
| Universo das parciais | `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:109`, `:114` |
| Mapa e fallback | `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:55`, `:68`, `:77`, `:84`, `:104`, `:122` |
| Soma, idempotência, FT | `app/ponto/tests/test_dia_pago_soma.py:79`, `:160`, `:229`, `:254`, `:269` |
| Oráculo e recusa | `app/ponto/tests/test_s5b_troca_ligada.py:36`, `:98`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:204` |
| Falha técnica transacional | `app/ponto/tests/test_feriado_um_juiz_porta.py:991` |
| Feriado e testemunhas | `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:471`, `app/ponto/tests/test_feriado_um_juiz.py:1020`, `app/folha/tests/test_porta_do_export.py:347`, `:420` |
| Crédito lido pelo cartão | `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:159` |
| Medida estrutural | `app/core/tests/test_medida_turno_do_par.py:236`, `:294` |
| Mutantes existentes | `app/ponto/tests/ramo2b_c2n_mutantes.py:35`, `app/ponto/tests/ramo2b_c2u_mutantes.py:38`, `app/ponto/tests/feriado_um_juiz_mutantes.py:319` |

Há fixtures de `lavrar` que entregam períodos sintéticos sem mapa, por exemplo `app/ponto/tests/test_dia_pago_soma.py:234` e `:260`. A migração da assinatura tem de alcançar esses testes com uma identidade explicitamente declarada.

O censo nominal fecha as chamadas diretas dos dois helpers e seus aliases produtivos encontrados na cópia. A cobertura integral dos acessos dinâmicos aos campos da entidade e da execução de todos os testes dependentes permanece [nao verificado]. [nao verificado]

## 3. Leis herdadas

| Lei | Aplicação à causa C |
|---|---|
| L-002 | Todas as testemunhas leem a mesma autoridade. `app/docs/LEIS.md:60` |
| L-007 | Escritor único e ausência de resposta declarada. `app/docs/LEIS.md:65` |
| L-025 | Universo de batidas apuráveis, excluídas as retratadas. `app/docs/LEIS.md:76` |
| L-084 | Pontualidade depende do cadastro do dia. `app/docs/LEIS.md:118` |
| L-085 | Jornada atribuída ao dia de início. `app/docs/LEIS.md:119` |
| L-086 | Folga, domingo e feriado pelo dia da jornada, respeitando a emenda do feriado pelo ciclo. `app/docs/LEIS.md:120` |
| L-088 e L-103 | Furo em aberto e zero declarado de dia sem par. `app/docs/LEIS.md:122`, `:131` |
| L-090 | Competência conforme corte da empresa. `app/docs/LEIS.md:125` |
| L-093 | Teto de pontualidade anterior ao crédito. `app/docs/LEIS.md:113` |
| L-095 | Dinheiro diário lavrado uma vez, com testemunhas leitoras. `app/docs/LEIS.md:115` |
| L-099 | Coerência, determinismo, idempotência e dono da divergência. `app/docs/LEIS.md:124` |
| L-110 | Casos pela regra antes do código. DIFF como impacto. `app/docs/LEIS.md:138` |
| L-111 | Retirada de segundo juiz que perde sua finalidade. `app/docs/LEIS.md:139` |
| L-132 | Jornada e pares envolvidos na troca de vínculo segundo o vínculo julgado. `app/docs/LEIS.md:155` |
| L-009, L-094, L-092 e L-113 | Limites do apply, impacto prévio, trilha e proteção do exportado conforme o aval vigente. `app/docs/LEIS.md:67`, `:114`, `:127`, `:160` |

O corte **CREDITO-NO-PROPRIO-DIA**, de 17/09, já estabelece a proibição de transferir crédito entre dias. `app/docs/TICKETS.md:1108`, `app/ponto/services/credito_parcial.py:91`.

O **MOTOR-14-VOLTA-2112-0145** proíbe expressamente dia desconhecido que retenha TXT ou derrube mensal. Essa obrigação alcança a recusa do DiaPago. `app/docs/CORTES.md:946`.

O **DIVIDA-A-ZERO-1812-1410** proíbe juiz novo, mudança conjunta de cálculo e afrouxamento da catraca. `app/docs/CORTES.md:809`.

## 4. Contrato de entrada

### Autoridade, identidade e carga

1. O juiz geométrico é `_data_do_turno`, alcançado por `parear_turnos` e `turnos_de_batidas`. `app/ponto/turnos.py:255`, `:325`, `:1177`, `:1526`.
2. O motor consome as marcas já carregadas e os marcos do DNA. `_dia_do_turno` traduz os turnos em um mapa de instantes de entradas. `app/ponto/motor_calculo_v2.py:976`, `:993`.
3. `calcular_mes` atribui e publica o dia para cada objeto de período que conserva. `app/ponto/motor_calculo_v2.py:2798`, `:2879`, `:3146`.
4. O fechamento entrega o resultado composto, preservando a identidade dos períodos de cada fatia. É esse mapa que a causa C deve consumir. `app/ponto/services/fechamento.py:441`, `:1004`, `:1480`.

**Limite importante:** o mapa publicado pelo motor ainda possui dívida a montante. O índice interno guarda marcas gravadas como E e `calcular_mes` pode preencher o dia civil ou aplicar herança. A causa C passa a ler a resposta publicada. A correção dessa origem pertence às causas B e à obra dona da herança. `app/ponto/motor_calculo_v2.py:999`, `:1003`, `:2798`, `:2826`, `app/ponto/tests/test_contract_no_batida_date.py:306`, `:309`.

### Universo, unidades e custo

| Entrada | Contrato |
|---|---|
| Batidas | Apuráveis do colaborador, ordenadas por timestamp, com um dia de margem em cada lado. Exclui retratadas. `app/ponto/turnos.py:2997`, `app/ponto/janelas.py:12`, `app/ponto/services/fechamento.py:883` |
| Períodos | Objetos pertencentes ao resultado da mesma apuração. Dia dentro da janela julgada pelo motor. `app/ponto/motor_calculo_v2.py:2845`, `:2879` |
| Crédito | Ausência aprovada para folha, tipo pago, parcial, sem período declarado, dentro do recorte. `app/ponto/turnos.py:2609`, `app/ponto/services/credito_parcial.py:29`, `:45`, `:49` |
| Atraso | Minutos de `resultado.periodos`, após o teto. FT fica fora desse agrupamento. `app/ponto/motor_calculo_v2.py:376`, `:3147`, `app/ponto/services/fechamento.py:1279` |
| Conversão | Minutos nos mapas. Horas no mensal e na lavratura, com arredondamento do mensal. `app/ponto/services/fechamento.py:1282`, `app/ponto/services/dia_pago.py:296` |
| Escala | Vínculo e régua da fatia que produziu o período. A partição FT recebe contexto por identidade. `app/ponto/services/fechamento.py:426`, `:1239` |

**Custo da cura proposto: zero consultas adicionais.** A consulta do dia deve ser uma leitura em memória, O(1) por período, sem nova carga do juiz. O fechamento já carrega células em lote e injeta o mapa no motor. `app/ponto/services/fechamento.py:846`, `:1000`, `app/escala/utils.py:85`.

Contagem de queries e duração efetivas da construção: [nao verificado].

## 5. Matriz de casos pela regra

D = 09/12/2026, salvo indicação. Para isolar a causa C, os valores abaixo representam minutos de relógio e atraso já entregue pelo motor, em fixture cujo cadastro sustente esses valores. Resultados executados: [nao verificado].

| Caso | Cadastro e batidas | Resposta da regra e RED exigido | Código atual, por leitura |
|---|---|---|---|
| C1 | Turno 23:50–07:50 em D. E00:20/S07:50 em D+1. Crédito de 30 em D. | Atraso líquido **0**. Linha em D. L-085, L-093 e corte 17/09. | Agrupa 30 em D+1 e conserva os 30 de desconto. `credito_parcial.py:77`, `fechamento.py:1282` |
| C2 | Mesmo turno, crédito de 30 somente em D+1. | Atraso líquido **30** em D. L-085 e corte 17/09. | Usa indevidamente o crédito de D+1 e zera o atraso. Mesmas linhas de C1. |
| C3 | Mesmo turno, crédito de 60 em D, atraso de 30, outro atraso de 20 em outro dia. | Usa 30. Conserva os outros 20. RED do excedente. `credito_parcial.py:91` | Perde o abatimento de D quando a entrada civil cai em D+1. `credito_parcial.py:77` |
| C4 | Turno noturno com crédito em D, porém atraso zero. | Nenhuma alteração de minuto. L-093. | O agrupador não insere atraso zero. `credito_parcial.py:85` |
| C5 | 12x36, plantão em D, folga D+1. E00:02/S07:50 em D+1. | 468 minutos brutos pertencem a D. Não nasce FT em D+1. L-085/L-086. | DiaPago acerta se o mapa publica D. Crédito atribui eventual atraso à entrada civil. `dia_pago.py:128`, `credito_parcial.py:77` |
| C6 | Jornada partida em D, 18:00–22:00 e 03:00–07:00 em D+1 feriado. | Ambos os períodos pertencem a D quando assim julgados. 480 minutos brutos na jornada. L-085/L-086. | Com mapa completo, `_dia_de` agrupa corretamente. `dia_pago.py:128`, `:151` |
| C7 | Corte 21. Turno em 20/12, E21/12 00:20/S07:50. Crédito de 30 em 20/12. | Competência 12, abatimento de 30. Competência 01 sem esse período. L-085/L-090. | Atribuição civil põe o atraso em 21/12, fora do recorte dos créditos da 12. `credito_parcial.py:30`, `:77` |
| C8 | A noturno até D, B diurno desde D+1. Batidas de C1 pertencentes ao plantão de A. | Dia D, crédito de D, vínculo A. L-132. | Com período recebido corretamente da fatia, DiaPago acerta. Crédito erra a chave. `fechamento.py:426`, `:441`, `:1279` |
| C9 | Troca A/B. Par 22:00–02:00 de A em D e novo par 06:00–11:00 de B em D+1, conforme fixture da L-132. | 240 minutos em A/D e 300 em B/D+1. RED contra transferência de crédito ou rubrica entre vínculos. `app/docs/LEIS.md:155` | C conserva o mapa que recebe. Apuração integral após a causa D: [nao verificado]. |
| C10 | Entrada aberta ou saída órfã, sem par fechado. | Zero de trabalho fechado, furo declarado quando aplicável. L-088/L-103. | Não se pode assumir ausência de objeto de período: o motor admite período aberto. `app/ponto/motor_calculo_v2.py:3181`, `app/ponto/calculador/alimentacao.py:42` |
| C11 | Marca que o juiz não conhece, de zero minuto. | Declarar ausência de resposta, sem fabricar dia ou dinheiro. `app/docs/CORTES.md:946` | O motor pode publicar dia civil. `_dia_de` não consegue distinguir a origem desse dia. `motor_calculo_v2.py:2798`, `dia_pago.py:128` |
| C12 | Resultado mensal válido, mas período da projeção diária ausente do mapa. Fixture construída. | Preservar mensal e lavra anterior, declarar cobertura incompleta, impedir marcação de lavra completa. `app/docs/CORTES.md:946`, `app/docs/LEIS.md:115` | `_dia_de` retorna o dia civil. Uma recusa ingênua derrubaria o mensal. `dia_pago.py:132`, `fechamento.py:1502` |
| C13 | Mesma fixture de C12, testemunhas da folha. | Declarar não medido por cobertura incompleta, sem retenção do TXT por esse motivo. `app/docs/CORTES.md:946` | As duas testemunhas recorrem ao dia civil. `app/folha/porta_export.py:108`, `:346` |
| C14 | Ausência real de períodos, com falta, abono ou ajuste já conhecido. | Preservar a rubrica e a linha do fato conhecido. L-088/L-095. | As respectivas linhas nascem independentemente do laço de períodos. `dia_pago.py:300`, `:305`, `:312`, `:381` |
| C15 | Falha técnica genuína durante lavratura motor. | Atomicidade preservada. RED contra captura ampla de exceção. L-007/L-095. | Reverte transação mensal. `fechamento.py:1502` |
| C16 | Competência exportada protegida, chamada de leitura/retrato. | Preservar o gravado nos limites deste aval. | O retrato verifica a guarda e lê a grade do gravado. `dia_pago.py:536`, `:546` |
| C17 | Turno diurno, chave julgada igual à civil, créditos corretamente datados. | Identidade de todos os valores anteriores. L-099/L-110. | Os dois agrupadores concordam. `credito_parcial.py:77`, `dia_pago.py:128` |

Nos casos C1–C8, o RED deve cobrar mensal, dia lavrado e testemunha que lê a lavra. O número financeiro real depende de execução da fixture com a régua e o teto atuais. [nao verificado]

## 6. Desenho mínimo da cura

**Proposta: uma construção dos dois lugares, com a cobertura tratada nas fronteiras consumidoras.**

### Código

1. Fazer `atraso_por_dia` receber obrigatoriamente o mapa correspondente aos períodos. Retirar `dia_do_periodo` pela L-111, usando a leitura do dia já existente. `app/ponto/services/credito_parcial.py:73`, `:80`, `app/docs/LEIS.md:139`.
2. Tornar `_dia_de` uma leitura estrita da identidade publicada, eliminando o retorno civil e a omissão silenciosa de períodos com contribuição financeira. `app/ponto/services/dia_pago.py:109`.
3. Entregar `resultado.dia_da_jornada` ao agrupador de atraso no fechamento. Preservar as fórmulas de crédito, teto, conversão e arredondamento. `app/ponto/services/fechamento.py:1279`, `:1282`.
4. Isolar a recusa específica de cobertura diária após o cálculo mensal válido. Reutilizar o mecanismo de recusa declarada, distinguindo-o de falha técnica. A substituição de lin­has deve ser integral e protegida por savepoint. `app/ponto/services/dia_pago.py:135`, `:393`, `app/ponto/services/fechamento.py:1463`, `:1502`, `:1514`.
5. Excluir a recusa da marca de `lavras_completas`. Conferir também a sinalização de sucesso consumida pelo retrato, pela regeneração e pelo evento. `app/ponto/services/fechamento.py:1565`, `:2345`, `:2379`, `app/ponto/portas/regen_exportada.py:300`.
6. Tratar cobertura incompleta nas duas testemunhas de `po

[truncado em 20000 de 28986 caracteres]

## 22/12 13:02 · sessao e9db9a23c0ea · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar V3, seguir dossies e reancorar a sonda | onde: app/docs/RELATO.md:1005

1. **Correções de fundo resolvidas.** O diário permite que D–H prossigam enquanto A e B esperam. A causa E condiciona corretamente a baixa à prova pela regra. As substituições, preservações e restituições dos donos anteriores são coerentes. (CLAUDE.md:191, app/docs/LEIS.md:138, app/docs/CORTES.md:813-819,878,950, app/docs/PROMPTS.md:3545,3609)

2. **Números conferem.** Inclusive os 26/39 sem resposta do oráculo, a parcialidade da medida do motor e a repetição inválida das 07:32. A correção financeira dos normalizadores permanece [nao verificado]. (x_3_medida_fora.txt:1-26, app/docs/RELATO.md:1136,1179,1267)

3. **Ordem viável.** D, E e C compartilham `fechamento.py`. G consulta a grade de F, mas seu piso é independente. C depende do mapa publicado pelo motor e do tratamento dos casos sem resposta. Na O121, E tem interferência direta nas guardas, D/C são candidatos pela passagem do fechamento e G/H possuem leitores das guardas abrangidas pelo censo. F não apresenta conflito direto identificado. A interseção definitiva dos arquivos da O121 está [nao verificado]. Todas compartilham a catraca. (app/ponto/services/fechamento.py:255,1279,1480, app/ponto/services/cartorio.py:1388,1437, app/chamados/services/disputa_emissao.py:1231, app/docs/CORTES.md:960, app/docs/RELATO.md:1297,11723)

4. **Pronto alcançável condicionalmente.** **29 = 23 + 2 + 1 + 3.** A gd `9a3d7bc21` está documentada como aprovada em cópia, pendente de pouso e responsável pela baixa de um J. `data_de_adesao` está fora do contador. O saldo final será 3 mais eventuais J sem cura ou prova. O círculo do 20/20 continua corretamente remetido ao chat. (app/ponto/tests/test_contract_no_batida_date.py:173-344,390-409, app/docs/RELATO.md:1012,1818,1879, app/core/contratos_estruturais.py:225-231, app/docs/BACKLOG.md:2425)

5. **Motor e exportada.** Nenhuma ampliação do `!`. Permanecem o portão V4, os 15 casos RED, as quatro invariantes e a proibição de tocar o gravado exportado. (app/docs/CORTES.md:878-879,950, app/docs/PROMPTS.md:3700, app/docs/LEIS.md:160-161)

6. **Divergências novas de fundo: zero.** Voltam ao chat a medida e os avais específicos de A/B, a solução do círculo da VAO e eventual lei ainda necessária sobre o período sem dia conhecido. H deve preservar o contraexemplo que barrou jga6. (app/docs/RELATO.md:38,1297,1301, app/docs/BACKLOG.md:2425)

**Citações:** nesta cópia, MOTOR-14-VOLTA está em `app/docs/CORTES.md:950`, a chamada em `app/ponto/motor_calculo_v2.py:2877-2878` e o pouso do último dia em `app/docs/RELATO.md:1022`.

Hash, execução da sonda reancorada, conteúdo dos logs ausentes e declarações de PROCUREI, OMITI e ATALHO [nao verificado].

## 22/12 12:59 · sessao 5a5b370f4d5c · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir D em uma volta após o pouso da O121, com RED histórico da cl1d e DIFF conjunto | onde: app/ponto/services/fechamento.py:396

# Dossiê — causa D da DIA-DA-BATIDA-JUIZ-UNICO

## 1. Mapa e diagnóstico

Os três lugares da causa D continuam presentes na cópia, registrados como J na catraca. As linhas atuais são diferentes das linhas dos anexos antigos. (`app/ponto/tests/test_contract_no_batida_date.py:337-342`)

| Lugar | Local atual | Decisão |
|---|---|---|
| 12 — Fatia | `app/ponto/services/fechamento.py:255,396-398` | Seleciona as batidas que o motor de cada vínculo recebe. Usa o dia civil local. |
| 13 — Descoberta | `app/ponto/services/fechamento.py:1044-1048` | Descobre dias com batida que nenhuma fatia cobriu. Usa o dia civil local. |
| 14 — Apropriação | `app/ponto/services/fechamento.py:1090-1095` | Apropria os minutos dos períodos órfãos pelo dia civil da entrada. |

O lugar 12 é compartilhado pelo fechamento mensal e pela autoridade do espelho. Os lugares 13 e 14 pertencem ao escritor mensal e alimentam também a lavratura diária. (`app/ponto/services/fechamento.py:1004-1012,1262-1264,1467,1530`; `app/ponto/services/espelho.py:1224-1236`)

### Alcance fornecido

| Lugar | Comp. 11 — pessoas/dias/min | Comp. 12 — pessoas/dias/min |
|---|---:|---:|
| 12 | 0/0/0 | 0/0/0 |
| 13 | 1/1/0 | 1/1/0 |
| 14 | 0/0/0 | 1/1/63,07 |
| 13 + 14 | 1/1/0 | 2/2/63,07 |

Universo de 601 pessoas, sem erros nas duas competências, conforme o anexo 3 e `app/docs/RELATO.md:1059`.

**Veredito.** A fatia já atende os casos medidos nas duas competências. A alternância A/B/A continua estruturalmente vulnerável. Os órfãos apresentam divergência efetivamente observada, incluindo 63,07 minutos na competência 12. O DIFF monetário depois da cura permanece [nao verificado]. (`app/ponto/services/fechamento.py:396-398,1044-1048,1090-1095`; `app/docs/RELATO.md:1059`)

## 2. Censo de leitores e escritores

### 2.1. Pertencimento à fatia

| Valor | Escritor | Leitores |
|---|---|---|
| `_batidas_do_dia` | `fechamento.py:255` | Geometria e seleção, `:256,389-398` |
| `batidas_geometria_com_dia` | `fechamento.py:256-259` | Agrupamento físico e reinclusão do envelope, `:262-263,395` |
| `batidas_por_dia` | `fechamento.py:261-263` | Julgamento das duas bordas de troca de vínculo, `:361-383` |
| `_dias_da_fatia` | `fechamento.py:332-334` | Cobertura, régua, bordas, seleção e filtro de anomalias, `:335,352-356,398,434` |
| `batidas_fatia` | `fechamento.py:396-398` | `motor.calcular_mes`, `:419-424` |
| `resultado` composto | `fechamento.py:425-445` | Mensal `:1008` e espelho `espelho.py:1234` |

Os dois chamadores diretos de produção de `apurar_por_fatia` são:

- `recalcular_fechamento_mes`, em `app/ponto/services/fechamento.py:1004`.
- `autoridade_do_periodo`, pelo alias `_apurar_por_fatia`, em `app/ponto/services/espelho.py:1224,1231`.

### 2.2. Descoberta e apropriação órfã

| Valor | Escritor | Leitores |
|---|---|---|
| `_dias_cobertos` | `fechamento.py:247,335` | `_Apuracao.dias_cobertos`, `:446`, consumido em `:1012,1048` |
| `_com_batida` | `fechamento.py:1045-1046` | Descoberta dos órfãos, `:1047` |
| `_dias_orfaos` | `fechamento.py:1042,1047` | Guarda, alvo, consulta, construção do motor, janela da passada e log, `:1049-1081,1098` |
| `_alvo` | `fechamento.py:1050` | Apropriação, `:1092` |
| `_r_orfa` | `fechamento.py:1079-1081` | Períodos normais e FT, `:1090` |
| `_d_orf` | `fechamento.py:1091` | Pertencimento e chave do agrupamento, `:1092-1094` |
| `_orfaos_por_dia` | `fechamento.py:1043,1093-1094` | Total e duas lavraturas, `:1095,1467,1530` |
| `_min_orfaos` | `fechamento.py:1041,1095` | Log e horas trabalhadas mensais, `:1096-1098,1262-1264` |

Referências da tabela relativas a `app/ponto/services/fechamento.py`.

A busca pelos símbolos das variáveis locais encontrou esses escritores e consumidores no fechamento. A chave persistida `o85_dia_sem_vinculo_min` tem escritor em `app/ponto/services/dia_pago.py:303`. O mapa também alimenta `DiaPago.horas_trabalhadas`, em horas, na linha 302.

### 2.3. Escrita persistente e leitores de dinheiro

- `FechamentoMensal` recebe as rubricas calculadas pela porta de fechamento, mediante `save()` ou atualização dirigida pela identidade. (`app/ponto/services/fechamento.py:1399,1420-1454`)
- `DiaPago.lavrar` recebe os mesmos períodos, o mapa da jornada e os órfãos. Escreve as linhas em transação, por colaborador, competência e versão. (`app/ponto/services/fechamento.py:1465-1480,1528-1537`; `app/ponto/services/dia_pago.py:300-303,377-395`)
- A versão `oraculo` também recebe os órfãos. Sua substituição posterior de rubricas precisa entrar no DIFF, pois pode substituir o valor inicialmente acumulado. (`app/ponto/services/dia_pago.py:348-361`)
- As portas de leitura do DiaPago incluem `soma_da_competencia`, `soma_do_periodo`, `linhas_do_periodo`, `pago_do_dia` e `rubricas_do_dia`. (`app/ponto/services/dia_pago.py:634,849,930,977,1007`)
- O retrato da exportada e o complemento de furo são escritores de escopos próprios. (`app/ponto/services/dia_pago.py:491,682,761-763`)

### 2.4. Portas indiretas, aliases e rotinas

| Consumidor | Referência atual |
|---|---|
| Recalcular frota | `app/ponto/services/fechamento.py:575-588` |
| Fechamento lido | `app/ponto/services/fechamento.py:2259-2268` |
| Evento, lavra no ato e revisão | `app/ponto/services/fechamento.py:2334,2375,2416,2488` |
| Reconciliação de chamados | `app/chamados/reconciliador.py:1760` |
| Folgas, inclusive passagem da função por argumento | `app/escala/folgas.py:998,1013,1049` |
| Regeneração exportada | `app/ponto/portas/regen_exportada.py:286` |
| Botão de fechamento | `app/ponto/views.py:1278` |
| Folha, alias `_recalc` | `app/folha/views.py:203-204` |
| DIFF da frota | `app/ponto/services/diff_frota.py:58,84-87` |
| Espelho, autoridade e resumo | `app/ponto/services/espelho.py:396,1309-1311,1376` |
| Gestão de HE | `app/ponto/services/autorizacao_he_periodo.py:96` |
| Porta do export | `app/folha/porta_export.py:77,273,394,540` |
| Classificação e exportação mensal | `app/folha/export.py:948,1030,1212` |
| Cartão | `app/relatorios/cartao_pela_celula.py:65,105,167` |
| PDF | `app/relatorios/pdf_espelho.py:176-180` |
| Extrato | `app/relatorios/views.py:559-570` |
| Calendário | `app/colaboradores/services/calendario.py:26-27` |
| App | `app/api/views.py:1314,1430` |
| Ranking de HE | `app/folha/services/ranking_he.py:213` |
| Foto do chamado | `app/chamados/services/foto_e4b.py:339` |

Chamadores por comando, com caminho relativo a `app/ponto/management/commands/`:

- `recalcular_fechamento.py:130`
- `lavrar_dias_pagos.py:108`
- `apurar_furo_da_exportada.py:111`
- `aplicar_09_corte_b.py:230`
- `plano_b_no_dinheiro.py:110`
- `folga_que_sumiu.py:70`
- `celula_veredito_velho.py:176`
- `diff_reclassificar_partido.py:194,256`
- `medir_p95_juiz_unico.py:62`
- `desvio_o68b.py:94`
- `diff_calculador.py:128,150`
- `diff_janela_he.py:59`
- `aplicar_09_he_intra.py:87`
- `mapa_divergencia.py:70`

Simulação da folha em `app/folha/management/commands/simular_folha.py:123,130`. Instrumentos adicionais em `app/scripts/medir_custo_frota_razao.py:58` e `bin/ensaio_reversao_o263_sombra.sh:196`.

O cron `pre_fechamento` está registrado às 05:35, mas seu comando declara que a atuação consiste em conferência e alerta. A periodicidade efetiva das chamadas indiretas da causa D está [nao verificado]. (`app/config/crons.py:447`; `app/folha/management/commands/pre_fechamento.py:9`)

Templates que recebem os valores ou oferecem o ato:

- `app/templates/ponto/_fech_linha.html:49`
- `app/templates/ponto/partials/painel_fechamento.html:32,116`
- `app/templates/ponto/fechamento.html:102,204`
- `app/templates/relatorios/horas_mes.html:67`
- `app/templates/chamados/fio_colaborador.html:52`

### 2.5. Testes com dependência direta da fatia [nao verificado]

Censo dos módulos que nomeiam, chamam, substituem ou fiscalizam diretamente `apurar_por_fatia` ou sua devolução, sob `app/ponto/tests/`.

| Arquivo | Linhas relevantes |
|---|---|
| `test_composicao_de_fatias_e_total.py` | 86, 104, 127, 165, 197, 284 |
| `test_premarcacao_sem_marcos.py` | 58, 71, 255, 271 |
| `test_ramo2_heranca_vao.py` | 142, 160, 183, 248, 334, 392, 417, 522, 743, 758, 837, 841, 905, 937, 943, 958, 977 |
| `test_feriado_um_juiz.py` | 109, 374, 1109, 1169, 1253 |
| `test_feriado_um_juiz_porta.py` | 410, 421, 1084, 1092, 1185, 1193 |
| `test_ultimo_dia_da_competencia.py` | 179, 199 |
| `test_razao_sobra_fechamento.py` | 143-145 |
| `test_razao_sobra_c11_sem_banco.py` | 271 |
| `test_ramo2b_c2u_export.py` | 16 |
| `test_he_pendente_identity_map.py` | 53, 117-129 |
| `test_o116_lavratura_le_o_dia_do_motor.py` | 140 |
| `test_selo_turnos_abertos_gravados.py` | 31 |
| `feriado_um_juiz_mutantes.py` | 408-409, 507-508, 541-542, 854-857 |

Catracas adicionais em `app/escala/tests/test_contract_juiz_escala.py:81,249`, `app/folha/tests/test_e4_parte5_dinheiro.py:124` e `app/core/tests/test_medida_turno_do_par.py:298-299`.

O censo está fechado lexicalmente para os três locais e seus valores intermediários. A enumeração transitiva de todos os consumidores de todas as rubricas persistidas, inclusive referências dinâmicas, permanece [nao verificado].

## 3. Leis herdadas

| Lei | Aplicação |
|---|---|
| L-001, L-002 | Cura na origem e leitura da autoridade existente. (`app/docs/LEIS.md:59-60`) |
| L-003, L-004 | Medir pela função real e respeitar o escopo literal do aval. (`app/docs/LEIS.md:61-62`) |
| L-006, L-007 | Cadastro determina a régua, estado tem escritor declarado. (`app/docs/LEIS.md:64-65`) |
| L-020, L-021 | DNA da célula e vigência do vínculo. (`app/docs/LEIS.md:71-72`) |
| L-024, L-025 | Previsto pela grade e universo apurável sem retratadas. (`app/docs/LEIS.md:75-76`) |
| L-026, L-085, L-090 | Competência pelo corte da empresa e jornada pelo dia de início. (`app/docs/LEIS.md:77,119,125`) |
| L-030, L-031, L-032 | Preservar batida de chão, intervalo e pré-assinalação. (`app/docs/LEIS.md:78-82`) |
| L-084, L-086, L-093, L-097 | Preservar a régua vigente de pontualidade, feriado, folga, teto e HE. (`app/docs/LEIS.md:113,117-120`) |
| L-088, L-103 | Distinguir furo, falta e dia sem par. (`app/docs/LEIS.md:122,131`) |
| L-099 | Cadastro e batida têm donos próprios. Estrutura deve ser determinística e idempotente. (`app/docs/LEIS.md:124`) |
| L-092, L-094, L-113 | Respeitar gravado protegido, DIFF e rito de impacto financeiro. (`app/docs/LEIS.md:114,127,160`) |
| L-095 | Dinheiro diário lavrado, com procedência. (`app/docs/LEIS.md:115`) |
| L-110 | Gabarito escrito pela regra aplicada ao cadastro e às batidas. (`app/docs/LEIS.md:138`) |
| L-132 | Jornada nova após troca de vínculo, com o alerta de descanso existente. (`app/docs/LEIS.md:155`) |

Cortes aplicáveis:

- `PDF-SEM-REGRA-PROPRIA`, autoridade do dia da marca. (`app/docs/CORTES.md:430`)
- `LEIS-AGRUPA-87-0612-1900`, reconhecimento do dia sem reclamante pela própria autoridade. (`app/docs/CORTES.md:759`)
- `DIA-DA-BATIDA-DIVIDA-A-ZERO`, proibidos de juiz novo, afrouxamento da catraca e mudança simultânea de regra. (`app/docs/CORTES.md:809-814`)
- `MOTOR-14-VOLTA`, teto de uma volta e proibição de dia desconhecido derrubar mensal ou reter TXT. (`app/docs/CORTES.md:946`)
- `DIA-POR-CAUSA-V2`, conforme anexo 1, reúne os três lugares em uma construção, depois da O121. Sua inscrição literal na cópia está [nao verificado].

O corte O85 conserva o trabalho cru de quem possui vínculo na janela e tem um trecho descoberto. Cadastro sem vínculo nem célula na janela inteira segue para tratamento humano. (`app/ponto/services/fechamento.py:1019-1040`)

## 4. Contrato de entrada

### 4.1. Dia da batida

A autoridade atual é `ponto/turnos.py::dia_das_batidas`, que devolve `{PK: date}`. A marca reclamada recebe `data_turno`. A marca viva apresentada e sem turno reclamante recebe, pela própria autoridade, o dia em que aconteceu. (`app/ponto/turnos.py:3041-3068,3119-3128`)

**Atenção à evolução desde a cl1d.** O juiz atual carrega o histórico apurável do colaborador. A janela informada seleciona as PKs e os turnos apresentados na resposta. Reduzir a alimentação ao pad mensal pode mudar a resposta de uma PK cujo efeito vem de uma jornada anterior. (`app/ponto/turnos.py:3060-3068,3165-3207,3239-3245`)

| Aspecto | Contrato |
|---|---|
| Identidade | PK da batida, inclusive em instantes coincidentes. (`turnos.py:3057-3059`) |
| Universo | `batidas_apuraveis`, filtragem de `retratada_em`, com ordem temporal. (`turnos.py:2997-3028`) |
| Janela de trabalho | Datas da competência da empresa e busca física com pad. (`ponto/janelas.py:12`; `fechamento.py:885-889`) |
| Vínculo | `vinculo_do_dia` com geradora vigente e candidatos carregados. (`escala/alimentacao.py:240-299`) |
| DNA | Células históricas, inclusive geradoras do pad. (`turnos.py:3209-3238`) |
| Cobertura | Dias efetivamente visitados pela fatia. (`fechamento.py:332-335`) |

Referências relativas a `app/`.

### 4.2. Carga e custo

A solução mínima recomendada é obter uma resposta histórica por colaborador/intervalo, compartilhada entre a seleção de fatias e a descoberta de órfãos. As duas portas de produção devem receber a mesma semântica, com uma carga por ato. (`app/ponto/turnos.py:3041-3068,3154-3246`; `app/ponto/services/fechamento.py:1004,1045`; `app/ponto/services/espelho.py:1231`)

A porta singular, numa carga fria, realiza estruturalmente:

- Uma consulta de marcas históricas.
- Uma consulta de células históricas.
- Uma consulta de vínculos, com eventual consulta complementar de geradoras.

O DNA é extraído das células fornecidas, em memória. (`app/ponto/turnos.py:3165-3177,3209-3238`; `app/escala/alimentacao.py:54-80,107-163`; `app/escala/utils.py:85-108`)

Existe também a `CargaDaJanela.dia_das_batidas`, compartilhando a resposta histórica com os leitores de turnos. Sua construção dispõe de vínculos e células em lote. O uso e o momento de carregamento precisam preservar o selo de fatos intercalados entre pessoas da última fatia. (`app/ponto/turnos.py:3309-3359,3366-3409`; `app/ponto/tests/test_ultimo_dia_da_competencia.py:153-209`)

Quantidade total de consultas, latência e memória adicional nas 601 pessoas [nao verificado]. A sonda deve medir por pessoa, quantidade de fatias e quantidade de dias, com `CaptureQueriesContext`, exigindo ausência de consulta por PK e por dia.

### 4.3. Dia do período órfão

A fonte é `_r_orfa.dia_da_jornada`, consultada pelo `id()` do próprio período, incluindo FT. O motor publica o dia antes de inserir o período na lista e entrega o mapa no resultado. (`app/ponto/motor_calculo_v2.py:2876-2879,2911-2913,3146`)

Essa publicação ainda contém as decisões de fallback e herança do motor, pertencentes a outras construções. (`app/ponto/motor_calculo_v2.py:2798,2800-2828`)

## 5. Matriz pela regra, antes do código

Considero D = 09/12/2026, salvo indicação, empresa com corte 21, cadastro sem intervalo descontado e régua que preserve os minutos de relógio indicados. Rubricas legais de noturno, HE e tolerâncias dependem da configuração explícita da fixture. (`app/docs/LEIS.md:77,117,119,125`)

A coluna atual apresenta dedução pela leitura. A execução das fixtures nesta árvore está [nao verificado].

| Caso | Cadastro e batidas | Regra / RED obrigatório | Resposta atual |
|---|---|---|---|
| D1 — madrugada | Vínculo único, plantão D 23:50–07:50. E00:02/S07:50 em D+1. | 468 min em D. L-085. | O pad e o motor permitem o par em D. Controle de igualdade. (`fechamento.py:396-424`; `motor_calculo_v2.py:2798,2847-2850`) |
| D2 — A/B/A | A nas células D e D+2, B em D+1. Batidas de D1. | A recebe 468, B recebe 0; um par. L-020/L-085. | A exclui as duas marcas pelo dia civil interno de B. B pode receber o par e excluí-lo pelo dia da jornada. RED para a recuperação de 468 min. (`fechamento.py:240-245,332-335,396-398`; `motor_calculo_v2.py:2847-2850`) |
| D3 — B real | Cadastro de D2, mais E09:00/S13:00 em D+1, com pausa entre jornadas suficiente na fixture. | B mantém 240 min próprios. L-085/L-132. | A seleção civil entrega as marcas de D+1 a B. O valor integral com as quatro marcas depende do julgamento de borda. [nao verificado]. (`fechamento.py:356-398`) |
| D4 — troca | A até D, B desde D+1, plantão de A como D1. | 468 em A e zero em B. L-085/L-132. | O pad das duas fatias e o corte interno do motor existem. Controle da virada. (`fechamento.py:319-320,396-424`; `motor_calculo_v2.py:2847-2850`) |
| D5 — L-132 | D sem marcos, A termina em D, B começa D+1. E22/S02, E06/S11. | D=240, D+1=300, alerta de descanso de 4 h. L-132. | Há dois juízos da troca e condição de confirmação pelas duas pontas. Resultado exato [nao verificado]. (`fechamento.py:356-388`; `motor_calculo_v2.py:2813-2827`) |
| D6 — competência | Plantão de 20/12, E21/12 00:02/S07:50. | 468 na 12, zero na 01. L-085/L-090. | Motor possui guarda dos dois extremos. A descoberta órfã ainda candidata o dia civil se estiver descoberto. (`motor_calculo_v2.py:2847-2850`; `fechamento.py:1044-1048`) |
| D7 — falso órfão | Vínculo termina D, batidas de D1. | D+1 sai dos candidatos órfãos. 468 em D. | D+1 entra em `_dias_orfaos`. O valor produzido pela segunda passada depende do seu mapa. (`fechamento.py:1045-1081`) |
| D8 — órfãos espaçados | 06/12 descoberto E07/S11. Vínculo 07–09/12, plantão D1. Dia 10 descoberto. | 240 órfãos + 468 da fatia = 708 brutos. L-085/O85. | Alvo civil inclui 06 e 10. Se a passada devolver a noite em D, a apropriação civil admite novamente seus 468: total potencial 1176. (`fechamento.py:1045-1095`) |
| D9 — órfão verdadeiro colado | Vínculo acaba D. E08/S12 em D+1 como jornada independente. | 240 órfãos, sem HE, faltas ou DSR novos pelo O85. | A segunda passada tem consulta própria e admite o par pelo dia civil. Controle de preservação. (`fechamento.py:1024-1033,1064-1095`) |
| D10 — os dois consertos | Caso D8, mais jornada verdadeiramente órfã em 10/12, com separação suficiente. | D permanece coberto, 10 permanece órfão. O período de D fica fora da apropriação. | Curar somente a descoberta conserva a possibilidade de incluir o período civil de D em 10. (`fechamento.py:1047-1094`) |
| D11 — sem cadastro | Nenhum vínculo nem célula na janela, E07/S11. | Encaminhamento pelo corte de cadastro, sem pagamento automático O85. L-006/L-099. | A guarda `escalas_periodo` impede a passada. (`fechamento.py:1034-1044`) |
| D12 — retratada | Uma marca viva e outra retratada. | Retratada fora da apuração. L-025. | Consulta `_bap` e seleção de geometria excluem retratadas. (`fechamento.py:254-259,888,1064`; `turnos.py:3020-3028`) |
| D13 — sem reclamante | Marca viva, apresentada, sem turno que a reclame. | O dia sai da própria resposta do juiz. Zero de par quando não existe trabalho fechado. L-103. | A seleção usa civil diretamente. O resultado esperado do dia vem de `turnos.py:3119-3128`. |
| D14 — PK ausente | Marca apresentada cuja PK falta efetivamente no mapa. | Declarar ausência de resposta e provar que a PK não é apropriada por um dia inventado. | Os lugares 12 e 13 presumem o dia pelo instante. (`fechamento.py:255,1045`) |
| D15 — FT | Período FT da passada órfã com dia publicado pertencente ao alvo. | Seus minutos entram crus no O85. | O laço inclui FT, porém verifica a entrada civil. (`fechamento.py:1090-1094`) | [nao verificado]
| D16 — nada muda | Um vínculo, pares diurnos completos, dias civis e julgados iguais. | Mesmas rubricas, faltas, carimbos, pares, dias e totais nas duas portas. | As três seleções coincidem nesse cadastro. (`fechamento.py:396-398,1045-1048,1090-1095`) |

Referências da matriz relativas a `app/ponto/`, salvo LEIS.

### Controle adicional indispensável da cl1d

Geradora da véspera encerrada em 20/10, célula do pad fora da competência, marcas E22:00/S06:00 e outra S18:00. A ata da véspera tem precedência na reivindicação disputada de 06:00. A alimentação explícita do motor mantém sua própria carga e seu teto. O RED deve observar papéis e recusas nos dois julgamentos. 

[truncado em 20000 de 32138 caracteres]

## 22/12 12:59 · sessao b39eb01ddc1c · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir causa E em 1 volta apos D e pouso da O121 | onde: app/ponto/registro_batida.py:208

# Dossiê — causa E — DIA-DA-BATIDA-JUIZ-UNICO

**Veredito: abre com zero perguntas de lei.** A O121 resolveu parte da proteção das competências atingidas pelo ato humano. Restam plantios que chegam à guarda F6 sem o dia do turno, dois ramos de normalização civil a selar e código morto de adesão a retirar pela L-111. (`app/ponto/services/fechamento.py:2026-2092`, `app/ponto/services/justificativa.py:420-432`, `app/ponto/services/adesao.py:31-46`, `app/docs/LEIS.md:139`)

## 1. Mapa dos lugares

| Lugar | Decisão atual | Estado |
|---|---|---|
| `competencia_fechada` | Recusa ajuste quando encontra mensal aprovado ou exportado, consultando a competência física e, quando informado, o dia do turno. | Correto com os dois dias. Incompleto quando o escritor omite o turno. (`app/ponto/janelas.py:87-104`) |
| `_so_a_data`, aware | Localiza o instante no fuso e extrai a data civil. | Projeção legítima para a guarda física e normalização de entradas. (`app/ponto/services/fechamento.py:1949-1962`) |
| `_so_a_data`, naive | Extrai a data contida no datetime. | Projeção legítima quando a entrada é uma data administrativa declarada. (`app/ponto/services/fechamento.py:1949-1962`) |
| `data_de_adesao` | Retorna o dia civil da primeira batida viva, ordenada por timestamp. | Zero chamador de produção localizado. Ainda responde por meio de quatro testes. (`app/ponto/services/adesao.py:31-46`, `app/chamados/tests/test_orfa_sem_candidato.py:49`, `app/chamados/tests/test_emissao_reata_orfa.py:65`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57`, `app/ponto/tests/test_cobparc_v4_procedentes.py:237`) |

**Uso estático na cópia:** quatro sítios produtivos chamam diretamente F6 e onze chamam `_so_a_data`. A frequência de execução de cada sítio em produção está [nao verificado]. O censo nominal segue abaixo.

## 2. Censo dos leitores e escritores

### 2.1 F6 — `competencia_fechada`

Os quatro leitores diretos são estes.

| Leitor | Entrada entregue hoje |
|---|---|
| `app/ponto/registro_batida.py:208` | Timestamp e `data_turno` opcional. |
| `app/ponto/services/flip_batida.py:72` | Timestamp e dia obtido de T1. |
| `app/chamados/services/materializacao.py:958` | Timestamp e dia da pergunta, que admite `None`. |
| `app/ponto/services/fechamento.py:2089` | Instante representativo de uma competência já selecionada pela composição da O121. |

A F6 é a autoridade registrada em `app/core/juizes.py:324`. O valor retornado é texto de recusa ou string vazia. O catálogo traduz a assinatura textual `competencia` + `reabra antes de ajustar` em `COMPETENCIA_APROVADA`. (`app/ponto/janelas.py:101-104`, `app/chamados/catalogo/recusa.py:50-58`)

**Censo dos escritores de batida alcançados pela guarda**

| Porta | Situação na cópia |
|---|---|
| Aprovação de exceção | Monta o instante pela data do chamado, calcula sequência e registra sem `data_turno`. (`app/chamados/services/acoes_chamado.py:36-55`) |
| Aprovação individual de justificativa | Entrega o dia do turno ao escritor somente quando encontra TXT. A porta avulsa já faz a consulta dupla antecipadamente. (`app/ponto/services/justificativa.py:378-382`, `:420-432`) |
| Materialização retroativa de saída | Mesmo comportamento da aprovação individual. (`app/ponto/services/justificativa.py:751-771`) |
| Lote de justificativas | Possui `j.data_turno`, porém registra a saída sem entregá-lo à F6. (`app/ponto/views.py:1791-1824`) |
| Resolver/trabalhou | Entrega o dia quando há motivo ou ato humano. O ramo legado admite `None`. (`app/ponto/services/veredito_celula.py:580-592`) |
| Resposta de hora da disputa | Entrega `_dia_de_turno_da_pergunta(p)`, cujo contrato admite ausência. (`app/chamados/services/materializacao.py:1730-1752`, `app/chamados/juizes.py:346-351`) |
| Resposta de primeira entrada com data e hora | Valida `_dia_do_plantio`, mas deixa de transportar esse dia ao escritor. (`app/chamados/services/materializacao.py:1865-1881`) |

A regularização externa entra pelo default que dispensa F6, pois passa `autoridade_humana=False`. As duas APIs e a triagem de marcação também chegam ao escritor de chão. São controles da fronteira da cura. (`app/chamados/services/regularizacao_ext.py:67-74`, `app/ponto/registro_batida.py:203-210`, `app/api/views.py:659`, `app/api/views_core.py:648`, `app/ponto/services/triagem_batida.py:715`)

O flip tem três portas produtivas: POST avulso, Resolver e comando automático. (`app/ponto/views.py:3497`, `app/ponto/services/veredito_celula.py:574`, `app/ponto/management/commands/flip_automatico.py:72`)

**Leitores da composição criada pela O121**

A composição `motivo_que_barra_ato_humano` torna obrigatório conservar as distinções entre o veto F6, o K6 da entrega, o holerite da pessoa, a tranca e a guarda de competência. (`app/ponto/services/fechamento.py:2026-2092`)

Censo dos consumidores produtivos da composição, incluindo os administrativos:

- `app/ponto/portas/celula.py:283,767`
- `app/ponto/views.py:1678,3351`
- `app/escala/folgas.py:143,305,447,529,862`
- `app/escala/management/commands/lavrar_foto_folgas.py:92`
- `app/chamados/services/tarefa_do_dia.py:621`
- `app/ponto/services/veredito_celula.py:283,529,564,608`
- `app/chamados/services/materializacao.py:902,955`
- `app/ponto/services/flip_batida.py:48,92`
- `app/ponto/services/fechamento.py:2109,2323,2470`
- `app/ponto/services/par_relampago_na_lista.py:339`
- `app/ponto/services/justificativa.py:380,754`
- `app/ponto/services/cartorio.py:1111`
- `app/ponto/services/declarar_dia.py:111`
- `app/colaboradores/services/pos_vinculo.py:74`
- `app/colaboradores/services/calendario.py:201,214,942`

**Testemunhas, comandos e cron**

- A oferta do flip usa `impedimento_flip_avulso` na fila e no calendário. (`app/ponto/views.py:3570`, `app/colaboradores/services/calendario.py:162,182`, `app/templates/ponto/flip_fila.html:17`)
- O painel de justificativa recebe `veto_aprovacao` e publica o impedimento. (`app/ponto/views.py:1678-1688`, `app/templates/ponto/partials/painel_justificativa.html:51-52`)
- A testemunha de materialização e a escrita consultam `_competencia_que_barra`. (`app/chamados/services/materializacao.py:1035,1052-1056,1080,1607,1723-1726`)
- A foto automática de folgas consulta as duas pontas do mês civil pela composição da O121, seguida da guarda de entrega. (`app/escala/management/commands/lavrar_foto_folgas.py:85-99`)
- Cron da foto às 05:47 e do flip automático às 07:49. (`app/config/crons.py:466,756`)

**Achado adicional da recusa:** a aprovação de exceção tenta acessar `_batida.justificativa` quando o escritor devolve conflito com `_batida=None`. O RED pela porta deve cobrar recusa declarada, sem anunciar sucesso nem encerrar o chamado. (`app/chamados/services/acoes_chamado.py:44-68`)

### 2.2 `_so_a_data` — onze chamadas produtivas

| Arquivo e linha | Finalidade |
|---|---|
| `app/ponto/services/fechamento.py:1986,1987` | Normalizar as pontas do intervalo de invalidação. |
| `app/ponto/services/fechamento.py:1999` | Converter a entrada antes de consultar a autoridade de competência. |
| `app/ponto/services/fechamento.py:2360` | Normalizar cada dia do evento antes da deduplicação por competência. |
| `app/ponto/services/fechamento.py:2465` | Acrescentar o instante físico à união dos dias da revisão C13. |
| `app/ponto/registro_batida.py:48` | Conferir distância física da célula para coalescer o disparo mensal. |
| `app/ponto/services/flip_batida.py:102` | Acrescentar a competência física à relavra avulsa. |
| `app/ponto/services/veredito_celula.py:657` | Acrescentar instantes dos plantios à relavra do Resolver. |
| `app/ponto/services/par_relampago_na_lista.py:110` | Conferir vínculos do dia físico e do turno. |
| `app/ponto/services/par_relampago_na_lista.py:361` | Delimitar faixa consultada pela oferta de restauração. |
| `app/ponto/services/par_relampago_na_lista.py:536` | Compor os dias cuja porta será reaberta após restauração. |

O retorno do normalizador apenas alimenta variáveis locais. Seus efeitos indiretos incluem seleção de competências, invalidação do carimbo, agendamento de relavra e viabilidade da revisão. (`app/ponto/services/fechamento.py:1986-2000,2151-2163,2355-2395,2465-2488`)

**Censo dos produtores de eventos**

- Criação e anotação de batida usam `_fechamento_por_evento`, que entrega `dias_da_jornada` obtidos do salvamento. Exclusão entrega a união dos dias atingidos. (`app/ponto/registro_batida.py:267-277,444-447`)
- Restauração C13 tem entrada específica com o timestamp e a união dos dias julgados. (`app/ponto/registro_batida.py:412-420`)
- HE e célula entregam datas declaradas. (`app/ponto/portas/he.py:250,549`, `app/ponto/portas/celula.py:1462,1628`)
- Aceite de folga e validação entregam o dia do fato. (`app/chamados/services/validacao.py:638,865`)
- Flip avulso e Resolver entregam representantes de competências previamente selecionadas. (`app/ponto/services/flip_batida.py:101-108`, `app/ponto/services/veredito_celula.py:655-664`)
- Justificativa avulsa pode entregar o próprio timestamp como representante da competência física com TXT. Esse consumidor requer normalização explícita antes da chamada se o contrato de evento passar a exigir `date` sem `dias_da_jornada`. (`app/ponto/services/justificativa.py:334-354`)
- A revisão do par chama o caminho síncrono para cada competência distinta. (`app/ponto/services/fechamento.py:2477-2488`)

**Achado:** há uma entrada genérica que ainda aceita implicitamente um instante sem dias julgados. A seleção `(quando,)` ocorre quando `dias_da_jornada is None`. O ramo síncrono também resolve diretamente a competência de `quando`. (`app/ponto/services/fechamento.py:2321-2335,2355-2365`)

Leitores produtivos de `invalidar_fechamento`, que passam pela normalização de intervalo: `app/ponto/services/ausencia.py:273`, `app/ponto/services/justificativa.py:452,793`, `app/ponto/views.py:1802` e `app/ponto/portas/celula.py:132`.

A autoridade de competência que esses adaptadores consomem é `competencias_do_intervalo`, que percorre as janelas da empresa. (`app/ponto/services/dia_pago.py:799-817`)

### 2.3 `data_de_adesao` e `primeira_batida`

Censo estático fechado dos chamadores encontrados:

| Função | Chamadores produtivos | Chamadores de teste | [nao verificado]
|---|---:|---|
| `data_de_adesao` | 0 | `app/chamados/tests/test_orfa_sem_candidato.py:49`, `app/chamados/tests/test_emissao_reata_orfa.py:65`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57`, `app/ponto/tests/test_cobparc_v4_procedentes.py:237` |
| `primeira_batida` | 1, exclusivamente `data_de_adesao` | Mock em `app/ponto/tests/test_os6_turno_aberto_saida.py:514` |

A dependência interna está em `app/ponto/services/adesao.py:42`. Nos quatro testes, as chamadas conferem a preparação da fixture de outra regra. Os respectivos cenários de emissão, protesto e cobertura permanecem necessários. (`app/chamados/tests/test_orfa_sem_candidato.py:43-59`, `app/chamados/tests/test_emissao_reata_orfa.py:59-73`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57-83`, `app/ponto/tests/test_cobparc_v4_procedentes.py:231-255`)

`ids_com_adesao` continua vivo. Seus leitores produtivos são `app/api/views_mensageria.py:1254`, `app/escala/services/furos_diarios.py:231` e `app/colaboradores/services/situacional.py:115,150`. A função inteira permanece pela consulta coletiva de existência de batida viva. (`app/ponto/services/adesao.py:48-65`)

Nenhuma chamada adicional por alias nominal, comando, cron ou template foi localizada. Invocação dinâmica externa à cópia está [nao verificado].

### 2.4 Testes e instrumentos que conhecem os contratos [nao verificado]

Além da bateria de adesão já enumerada, o censo das referências diretas encontrou:

- **F6:** `app/ponto/tests/test_f4e_ordem_batida.py:241-242`, `test_resolver_f1a.py:197,379,436,765,792,819,837,978,998,1084,1125`, `test_resolver_f1a_grade.py:170-177`, `test_resolver_passa_na_frente.py:484`, `test_e5_evento_mantem_o_gravado.py:108`, `test_dedup_retratada_c2.py:110`, `test_dia_batida_c1.py:49`, `test_juiz_unico_eventos.py:804` e `test_o121_gerar_txt_nao_fecha.py:333-351`.
- **F6 em chamados:** `app/chamados/tests/test_bug_par_projetado.py:813-855,946-950`, `test_bug_par_volta.py:134`, `test_bug_par_sem_banco.py:162`, `test_fila_validar_lote.py:171` e `test_dia_batida_c1.py:420`.
- **Normalizador:** `app/ponto/tests/test_resolver_f1a.py:158`, `test_resolver_passa_na_frente.py:142,214`, `test_razao_sobra_c15n_sem_banco.py:78,86`, `test_e5_evento_mantem_o_gravado.py:172`, `par_relampago_mutantes.py:300,359` e `app/chamados/tests/test_fila_validar_lote.py:177`.
- **Catracas:** `app/ponto/tests/test_contract_no_batida_date.py:257,343-344` e `app/core/tests/test_medida_turno_do_par.py:217,239,275,297`.

Os campos persistentes consultados incluem `Batida.timestamp`, `Batida.retratada_em`, `Justificativa.data_turno`, `Justificativa.saida_informada`, `Empresa.dia_inicio_competencia` e a tripla de competência com `FechamentoMensal.status`. O desenho proposto altera argumentos e decisões da guarda, sem alteração de esquema. (`app/ponto/models.py:28,72,149,154,413-415`, `app/colaboradores/models.py:46`)

## 3. Leis herdadas e cortes

| Lei | Consequência nesta causa |
|---|---|
| L-001, L-002 | Origem única do julgamento e testemunha consumindo a decisão da mesma autoridade. (`app/docs/LEIS.md:59-60`) |
| L-003 | Medir pela função real chamada pelo sistema. (`app/docs/LEIS.md:61`) |
| L-007 | Preservar escritor único e trilha. (`app/docs/LEIS.md:65`) |
| L-025 | Excluir retratadas da apuração. (`app/docs/LEIS.md:76`) |
| L-030 | Preservar a passagem do fato de chão pelo escritor. (`app/docs/LEIS.md:78`) |
| L-085, L-090 | Dia da jornada pelo turno e competência pelo corte da empresa. (`app/docs/LEIS.md:119,125`) |
| L-088, L-103 | Turno incompleto permanece em aberto e recebe zero declarado na apuração sem par. (`app/docs/LEIS.md:122,131`) |
| L-092, L-113 | Preservar o regime vigente do gravado, da fotografia TXT e das exceções autorizadas. (`app/docs/LEIS.md:127,160-161`) |
| L-099, L-110 | Coerência, idempotência e casos definidos pela regra antes do código. (`app/docs/LEIS.md:124,138`) |
| L-111 | Apagar as funções sem chamador produtivo e retirar as dependências de testes correspondentes. (`app/docs/LEIS.md:139`) |
| L-117 | Perguntas de lei sobem numeradas. (`app/docs/LEIS.md:140`) |
| L-121 | Reconstrução de projeções de competência aberta pela porta, com DIFF e reversão. (`app/docs/LEIS.md:144`) |
| L-132 | Respeitar a mudança de vínculo no julgamento do dia. (`app/docs/LEIS.md:155`) |

O aval novo substitui a ordem e o pronto anteriores. Para E, autoriza três transições J→P, guarda separada e retirada de adesão pela L-111. (`x_1_aval.txt:2,10,13,17`)

Valem as proibições de juiz novo, alteração conjunta da regra de cálculo, afrouxamento de catraca e toque no gravado exportado. (`app/docs/CORTES.md:814,946`, `x_1_aval.txt:15`)

## 4. Contrato de entrada e custo

### Guarda da marca

- **Unidade:** colaborador, instante físico, tipo da marca e dia julgado do turno.
- **Marca existente:** `dia_do_turno_da_batida(colab, batida)`.
- **Tentativa ainda sem PK:** `dia_do_turno_da_batida(colab, tentativa=(timestamp, tipo))`.
- **Plantio de marco de célula:** `dia_do_turno_da_celula(data)`.
- **Pergunta e justificativa:** transportar o dia já declarado na autoridade da pergunta ou do turno que a justificativa identifica. (`app/ponto/turnos.py:3084-3117`, `app/chamados/juizes.py:346-351`, `app/ponto/models.py:149`)

A marca viva sem turno reclamante recebe o dia físico **pelo próprio juiz**. `None` significa ausência do universo julgado, por exemplo uma marca retratada. São duas respostas distintas. (`app/ponto/turnos.py:3084-3109,3119-3128`)

### Carga

T1 consulta o histórico apurável da pessoa, ordenado por colaborador, timestamp e PK, incluindo as células, vínculos e DNA necessários. O pad limita a apresentação do resultado. (`app/ponto/turnos.py:3041-3068,3154-3251`)

A carga prevê:

- Uma leitura do histórico vivo de batidas.
- Uma leitura de células.
- Carga de vínculos em lote, declarada em duas consultas.
- DNA em memória quando as células já foram fornecidas.

(`app/ponto/turnos.py:3168-3179,3212-3247`, `app/escala/alimentacao.py:54,107`, `app/escala/utils.py:85-106`)

O custo completo de T1 por tentativa, incluindo todo o julgamento da ata, está [nao verificado].

**Cuidado de implementação:** aproveitar o julgamento transportado pelo chamador. Para listas, usar a carga histórica compartilhada, cujo exemplo já existe no calendário da O121. (`app/colaboradores/services/calendario.py:155-185`)

A guarda F6 consulta o corte e, no máximo, dois mensais distintos para um par de dias. Com empresa informada por PK, a leitura do corte pode realizar uma consulta adicional. (`app/ponto/janelas.py:47-60,96-104`)

Para `_so_a_data`, ambas as conversões são operações em memória. As consultas de competência e de fechamento pertencem a seus consumidores. (`app/ponto/services/fechamento.py:1949-1962,1993-2000`)

## 5. Matriz de casos

### 5.1 Guarda F6

Todos os casos de virada abaixo usam corte 21 e jornada de 20/11, 19:00, até 21/11, 02:00, salvo indicação. São 420 minutos brutos se o par for materializado. A jornada pertence a 20/11, pela L-085, e as datas alcançam as competências 11 e 12 pela L-090. (`app/docs/LEIS.md:119,125`)

| Caso | Resposta pela regra | Código atual e RED |
|---|---|---|
| E1. Comp. 11 aprovada, 12 aberta, ajuste legado de saída | Recusar pela F6 da competência do turno. | Com `data_turno=None`, consulta apenas 12. RED pelo lote e pelas portas legadas de plantio. (`app/ponto/views.py:1812-1820`, `app/ponto/janelas.py:98-104`) |
| E2. Comp. 11 aberta, 12 aprovada | Recusar pela competência física. | Já recusa. Controle contra mutante que elimina o dia físico. (`app/ponto/janelas.py:98-104`) |
| E3. Ambas aprovadas ou exportadas, sob F6 | Recusar antes de criar marca. | Já correto quando recebe ambos os dias. O teste atual varia a competência que recusa. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| E4. Ambas abertas | Autorizar pela guarda. Jornada em 20/11. | Guarda permite. RED cobra ausência de veto falso e conservação do destino do evento. (`app/ponto/janelas.py:104`, `app/ponto/registro_batida.py:267-277`) |
| E5. Comp. 11 com TXT, 12 aprovada sem TXT, ato avulso O121 | Preservar F6 em dezembro, mesmo havendo autorização da entrega em novembro. | Já composto pela O121. Controle obrigatório de GET e POST. (`app/ponto/services/fechamento.py:2075-2092`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:879-912,1017-1043`) |
| E6. TXT vigente e tranca, holerite próprio ou guarda que barra o ato | Recusar, conservando a fotografia e o gravado segundo o contrato da O121. | Já protegido pela composição. Manter os três casos separados. (`app/ponto/services/fechamento.py:2052-2074`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1656-1672`) |
| E7. Saída de chão em qualquer uma das competências | Registrar o fato conforme L-030 e realizar o evento pelo dia julgado. | F6 dispensada pelo caminho de chão. Controle existente. (`app/ponto/registro_batida.py:203-210,267-277`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:36-41,66-73`) |
| E8. A até 20/11, B desde 21/11. Par A de 19:00–02:00, novo par B de 06:00–08:50 | A recebe 420 minutos brutos em 20/11; B recebe 170 em 21/11. Guarda considera turno e instante de cada ajuste. L-132. | O escritor sem dia julgado conhece somente a competência física. Resultado monetário atual do caso inteiro [nao verificado]. RED cobra o dia entregue por T1 e os dois conjuntos de competências. (`app/docs/LEIS.md:155`, `app/ponto/turnos.py:3084-3109`, `app/ponto/registro_batida.py:208`) |
| E9. Marca viva que nenhum turno reclama | Dia físico atribuído por T1. Permite quando a competência consultada está livre. | T1 já fornece essa resposta. Controle contra r

[truncado em 20000 de 34664 caracteres]

## 22/12 12:58 · sessao 220d79601a4f · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir G depois do pouso da O121, D e E | onde: app/ponto/services/cartorio.py:1446

## 1. Mapa do lugar

**Dívida confirmada.** O cartório escolhe a primeira batida viva de toda a vida do colaborador, mas toma seu dia pela data civil. O piso correto já é respondido pelo juiz T1. (`app/ponto/services/cartorio.py:1444-1446`, `app/ponto/turnos.py:3041-3068`)

O piso alimenta `em_operacao_desde`, que determina a pré-adoção no supra-juiz. Pode alterar a classificação de furo e a acusação de cadastro, com consequências para cobrança e retenção. (`app/ponto/services/cartorio.py:1754-1759`, `app/ponto/supra_juiz.py:344,415-449,535-537`, `app/folha/export.py:1416-1423`)

Três consumidores irmãos já usam corretamente o histórico do juiz:

| Consumidor | Leitura |
|---|---|
| Supra-juiz, comando | Primeira ocorrência do mapa histórico. `app/ponto/management/commands/supra_juiz.py:110-115` |
| Emissor retroativo | Mesma leitura. `app/ponto/management/commands/emitir_furo_retroativo.py:60-65` |
| Reconciliador da grade | Primeira ocorrência por colaborador, em lote. `app/ponto/management/commands/reconciliar_grade.py:104-107` |

O cartório é acionado diariamente por empresa, pela vigia de hora a cada dez minutos e por eventos. (`app/config/crons.py:402,671`, `app/ponto/signals.py:114`, `app/chamados/signals.py:241`)

**Alcance medido:** zero pessoas e zero dias divergentes nas competências 11 e 12, no universo informado de 601 pessoas. Sítio 9, anexo fornecido `x_3_medida.txt:5,18`. Frequência efetiva das chamadas em produção [nao verificado].

## 2. Censo de leitores e escritores

### Superfície diretamente atingida

| Valor ou função | Escritor | Leitor |
|---|---|---|
| `_p` | Consulta da primeira batida viva | Conversão civil na linha seguinte. `app/ponto/services/cartorio.py:1444-1446` |
| `adesao` | `_julgar_colab_corpo` | Guarda de histórico vazio e argumento do classificador. `app/ponto/services/cartorio.py:1446,1452,1758` |
| `em_operacao_desde` | Argumento fornecido pelo consumidor | `classificar_dia`. `app/ponto/supra_juiz.py:257,344` |
| `pre_adocao` | `classificar_dia` | Ramo de furo e ramo de cadastro sem vínculo. `app/ponto/supra_juiz.py:344,415,535` |
| Dia por PK | `_dia_das_batidas_puro`, alimentado por T1 | `dia_das_batidas`. `app/ponto/turnos.py:3119-3128,3238-3247,3064-3068` |

Os quatro fornecimentos produtivos de `em_operacao_desde` encontrados são o ramo nunca bateu, o ramo normal do cartório e os dois comandos irmãos. (`app/ponto/services/cartorio.py:1523,1758`, `app/ponto/management/commands/supra_juiz.py:197`, `app/ponto/management/commands/emitir_furo_retroativo.py:110`)

### Chamadores produtivos

`_julgar_colab_corpo` tem três entradas diretas dentro de `julgar_colab`, correspondentes à primeira passada, ao rejulgamento após reconciliação e à releitura após emissão. (`app/ponto/services/cartorio.py:1131,1166,1223`)

Entradas de `julgar_colab` encontradas:

- `app/ponto/management/commands/processar_cartorio.py:69`
- `app/ponto/management/commands/celula_veredito_velho.py:172`
- `app/ponto/management/commands/lavrar_status_competencia.py:56`
- `app/escala/regua_defesa.py:690`
- `app/ponto/services/cartorio.py:2516`

Pela porta unitária `julgar_celula`, incluindo chamadas qualificadas pelo módulo:

- `app/ponto/signals.py:114`
- `app/chamados/signals.py:241`
- `app/chamados/reconciliador.py:899,901`
- `app/chamados/services/cobrar_dia.py:41`
- `app/ponto/portas/celula.py:569`
- `app/colaboradores/services/pos_vinculo.py:89`
- `app/ponto/services/veredito_celula.py:295,660`
- `app/ponto/services/justificativa.py:351`
- `app/ponto/services/flip_batida.py:105`
- `app/ponto/services/fechamento.py:2477`
- `app/ponto/services/furos_sem_cobranca.py:128`
- `app/ponto/services/vigia_de_hora.py:183`
- `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`
- `app/ponto/management/commands/curar_residuo_bug115.py:146`

A passagem adiada após commit também retorna pela porta unitária. (`app/ponto/services/cartorio.py:2461-2469`)

### Valores derivados e persistência

O piso é uma variável local. Os possíveis efeitos persistidos seguem pelas portas existentes:

- Classificação, `out['cods']`, emissão e fábrica de perguntas. (`app/ponto/services/cartorio.py:1784-1787,2098-2144,1177-1192`)
- `CelulaDia.protestos`, `veredito`, `veredito_via`, `veredito_em`, ata e status, pela porta de lavratura. (`app/ponto/portas/celula.py:1753-1790`)
- Carimbo e insumos pela porta `carimbar`. (`app/ponto/portas/celula.py:1868-1889`)
- `FURO_PRE_ADOCAO` integra a lista de protestos isentos de cobrança do colaborador. (`app/ponto/supra_juiz.py:49-51`)
- Retenção do TXT, prévia e lista fora da folha leem a consequência lavrada. (`app/folha/export.py:1416-1423,1478`, `app/folha/previa.py:180`, `app/folha/fora_da_folha.py:125`)
- Reconciliador de chamados e vigia de furos leem os protestos que autorizam cobrança. (`app/chamados/reconciliador.py:1082`, `app/ponto/services/furos_sem_cobranca.py:35,56`)

Nenhuma referência direta ao piso foi encontrada em templates ou JavaScript. Chamadas dinâmicas externas à cópia [nao verificado].

### Código sem chamador produtivo — pertence à E

`data_de_adesao` chama `primeira_batida`; ambas conservam a derivação civil. (`app/ponto/services/adesao.py:31-45`)

O censo estático encontrou apenas estes consumidores de teste: [nao verificado]

- `app/chamados/tests/test_orfa_sem_candidato.py:27,49`
- `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:27,57`
- `app/chamados/tests/test_emissao_reata_orfa.py:21,65`
- `app/ponto/tests/test_cobparc_v4_procedentes.py:221,237`
- Dublê de `primeira_batida` em `app/ponto/tests/test_os6_turno_aberto_saida.py:514`.

O mesmo módulo contém `ids_com_adesao`, com consumidores produtivos em `app/api/views_mensageria.py:1233`, `app/escala/services/furos_diarios.py:230` e `app/colaboradores/services/situacional.py:114`. A retirada pela L-111 cabe à causa E, conforme anexo 1, item (2). (`app/docs/LEIS.md:139`)

## 3. Leis e cortes herdados

| Lei | Aplicação em G |
|---|---|
| L-001, L-002, L-011 | Leitura da autoridade existente, sem derivação paralela nem juiz novo. `app/docs/LEIS.md:59-60,69` |
| L-007 | Escrita pelos pontos canônicos de lavratura. `app/docs/LEIS.md:65` |
| L-025 | Universo apurável exclui retratadas. `app/docs/LEIS.md:76` |
| L-073, L-088 | Respeitar o encerramento do turno e o significado de furo. `app/docs/LEIS.md:102,122` |
| L-085 | Jornada pertence ao dia de início. `app/docs/LEIS.md:119` |
| L-026, L-090 | Competência pela janela do cadastro da empresa. `app/docs/LEIS.md:77,125` |
| L-099 | Coerência entre os leitores, determinismo e idempotência. `app/docs/LEIS.md:124` |
| L-101 | Cron de prazo delega ao juiz existente. `app/docs/LEIS.md:129` |
| L-110 | Casos pela regra antes do código. DIFF mede impacto. `app/docs/LEIS.md:138` |
| L-111 | Extinção das funções sem chamador produtivo. `app/docs/LEIS.md:139` |
| L-112, L-132 | Início declarado do vínculo e separação das jornadas na troca. `app/docs/LEIS.md:162,155` |
| L-123, L-124 | Padrão declarado e horizonte de relavratura. `app/docs/LEIS.md:146-147` |
| L-092, L-094, L-113 | Proteções do gravado, DIFF e trilha, observadas as emendas. `app/docs/LEIS.md:114,127,160-161` |

Cortes aplicáveis:

- PDF-SEM-REGRA-PROPRIA estabelece o juiz como fonte do dia e o tratamento da marca sem turno reclamante. (`app/docs/CORTES.md:430`)
- LEIS-AGRUPA-87-0612-1900 reforça o universo apurável e o dia dado pelo juiz. (`app/docs/CORTES.md:759`)
- DIA-DA-BATIDA-DIVIDA-A-ZERO mantém as proibições de juiz novo, afrouxamento da catraca e mudança concomitante de cálculo. (`app/docs/CORTES.md:814`)
- MOTOR-14-VOLTA mantém a proibição de tocar gravado exportado e o encerramento ao estourar o teto. (`app/docs/CORTES.md:946`)
- DIA-POR-CAUSA-V2 determina G isolada, depois de D, E e do pouso da O121 nos arquivos envolvidos. Fonte: anexo 1, item (2). Registro independente desse novo aval na cópia [nao verificado]. [nao verificado]

## 4. Contrato de entrada e custo

**Autoridade:** `ponto.turnos.dia_das_batidas(c, None, None)`. O resultado é um mapa `{PK da batida: date}`, produzido pelo julgador histórico T1. (`app/ponto/turnos.py:3041-3068`, `app/core/juizes.py:408`)

| Dimensão | Contrato |
|---|---|
| Unidade | Um colaborador, uma PK como identidade da marca. `app/ponto/turnos.py:3057,3064` |
| Universo | Vida inteira, inclusive anterior à janela de células julgadas. `app/ponto/turnos.py:3172-3177,3181,3200-3207` |
| Exclusões | Retratadas. Batida pendente de aprovação integra o universo. `app/ponto/turnos.py:2997-3029` |
| Ordem | Instante crescente, desempate pela PK. `app/ponto/turnos.py:3176` |
| Cadastro | Células, DNA, vínculos históricos e geradoras da janela histórica. `app/ponto/turnos.py:3209-3239` |
| Seleção | Valor da primeira chave na ordem do mapa. `app/ponto/management/commands/supra_juiz.py:114-115` |
| Marca sem turno reclamante | O próprio juiz publica o dia local dela. `app/ponto/turnos.py:3119-3128,52-55` |
| Histórico vazio | Mapa vazio; piso ausente. `app/ponto/turnos.py:3200-3207,3065-3068` |

**Custo estático da troca:**

- Hoje, uma consulta `first()` por passada do corpo. (`app/ponto/services/cartorio.py:1444-1446`)
- A carga histórica tem uma consulta de batidas, uma de células, uma de vínculos e eventual complemento de geradoras. São três ou quatro consultas explícitas de alimentação com histórico não vazio. (`app/ponto/turnos.py:3172-3177,3216,3229-3231`, `app/escala/alimentacao.py:75-80,150-162`)
- Sem histórico, a saída ocorre depois da consulta de batidas. (`app/ponto/turnos.py:3206-3207`)
- O DNA aproveita as células carregadas. (`app/ponto/turnos.py:3237`, `app/escala/utils.py:91-109`)
- A grade já consulta T1, porém retorna turnos da janela e pode fornecer células próprias à carga. Isso exige cuidado ao tentar aproveitar essa leitura para obter o piso da vida inteira. (`app/escala/utils.py:1604-1611`, `app/ponto/turnos.py:1864-1884`)

Custo SQL total, consultas indiretas, memória e tempo de pareamento [nao verificado]. A escala da carga cresce com o histórico. O orçamento deve ser medido por ato e por passada, incluindo as releituras do cartório. (`app/ponto/turnos.py:3199-3247`, `app/ponto/services/cartorio.py:1131,1166,1223`)

## 5. Matriz pela regra antes do código

D = dia de início declarado da jornada. Para a jornada noturna, considerar 23:50–07:50, sem pausa declarada. Os minutos da matriz são minutos brutos de relógio. A referência da jornada noturna está na fixture existente. (`app/ponto/tests/test_pisos_adesao_f5.py:38-61,71-76`)

As respostas atuais abaixo são deduções da leitura. Execução dos casos novos e RED efetivo [nao verificado].

| Caso e cadastro/batidas | Resposta pela regra | Código atual | RED exigido |
|---|---|---|---|
| G1. Primeira jornada diurna, E07:00/S19:00 em D | Piso D. Dias anteriores elegíveis são pré-adoção. L-085. | Piso D. | Controle de igualdade com os irmãos. `app/ponto/tests/test_pisos_adesao_f5.py:169-185` |
| G2. Primeira jornada noturna, E00:02/S07:50 em D+1 | Piso D, 468 min brutos. L-085. | Piso D+1. Com fato corretamente reconhecido, o ramo de furo total fica fora. | Capturar `em_operacao_desde=D` e duas marcas em D pela porta real. `app/ponto/services/cartorio.py:1446,1706-1708,1758`, `app/ponto/supra_juiz.py:394-397` |
| G3. Mesma escala, apenas E00:02 em D+1 | Piso D; jornada aberta, zero minuto de par fechado. L-085/L-088/L-103. | Piso D+1. | Piso correto e tratamento existente da ponta. `app/ponto/supra_juiz.py:519-531`, `app/docs/LEIS.md:131` |
| G4. Mesma escala, apenas S07:50 em D+1 reclamada por T1 | Piso D; entrada faltante segue pela regra da ponta. | Piso D+1. | Conferir primeiro o dia pelo juiz real e depois o argumento da lavra. `app/ponto/turnos.py:3084-3110`, `app/ponto/services/cartorio.py:1446` |
| G5. Primeira marca retratada em D−2; primeira viva diurna em D+2 | Piso D+2; D continua pré-adoção quando elegível. L-025. | Já acerta a exclusão. | Nenhuma retratada pode definir o piso. `app/ponto/tests/test_pisos_adesao_f5.py:142-167` |
| G6. Sem marca viva, inclusive quando a única marca foi retratada | Piso ausente; conservar a precedência do ramo nunca bateu, inclusive cobertura e folga. | Entra nesse ramo. | Controle de trabalho, folga, cobertura e ausência de emissão. `app/ponto/services/cartorio.py:1452-1576` |
| G7. Primeira PK é pausa solta S00:01 de D+1; par posterior pertence a D | Piso D+1, conforme a primeira marca. | Piso D+1. | Mutante `min(mapa.values())` deve morrer. `app/ponto/tests/test_pisos_adesao_f5.py:292-305` |
| G8. Virada da competência, D=20/12, E00:02/S07:50 de 21/12, corte 21 | Piso 20/12; jornada de 468 min brutos pertence à comp. 12. L-085/L-090. | Piso 21/12, comp. 01 pela data civil. | Piso em dezembro; preservar as duas consultas de competência da O121. `app/docs/LEIS.md:119,125`, `app/ponto/services/fechamento.py:2026-2048` |
| G9. A contém a jornada noturna de D; B diurno desde D+1 | Jornada reclamada por A dá piso D. Jornada nova de B pertence a B. L-085/L-132. | Primeira marca após meia-noite dá piso D+1. | Fixture com os dois vínculos, validando pela resposta de T1 e sem transferir par novo. `app/ponto/turnos.py:1927-1966`, `app/docs/LEIS.md:155` |
| G10. A/B, par 22:00–02:00 e novo par 06:00–11:00 depois da troca | Piso D; 240 min em D e 300 em D+1. L-132. | Piso D pela primeira entrada civil. | Controle da primeira PK e da separação das jornadas. `app/docs/LEIS.md:155` |
| G11. Primeira marca viva sem turno reclamante | Piso é o dia que T1 publica para a marca sem reclamante. | Coincide quando o juiz publica o civil. | Proibir fallback próprio e preservar a marca espúria. `app/ponto/turnos.py:3044-3046,3119-3128` |
| G12. Falha técnica da carga histórica | Propagar a falha. Histórico vazio é uma resposta válida distinta. L-001/L-002. | A consulta civil pode responder sem executar o julgamento histórico. | Interpor exceção na autoridade e verificar ausência de lavratura fundada em piso inventado. `app/ponto/services/cartorio.py:1259-1286` |
| G13. Primeira marca de jornada antiga, fora da janela atual | Piso continua o da primeira marca de toda a vida. | A consulta sem corte já conserva essa propriedade. | Julgar janela distante; matar mutante com mapa limitado a `d0,d1`. `app/ponto/services/cartorio.py:1444-1446`, `app/ponto/turnos.py:3181,3241-3245` |
| G14. D−1 era dia previsto sem marca, antes da primeira jornada de G2 | Continua pré-adoção, quando satisfeitos os demais portões. | Mesmo resultado. | Controle de ausência de cobrança anterior à adesão. `app/ponto/supra_juiz.py:394-418` |
| G15. Registro retroativo anterior à primeira marca ou retratação da primeira | A próxima carga deve escolher a nova primeira PK viva. | Reconsulta a primeira viva civil. | Interpor alterações antes/depois da leitura e exigir uma única fotografia ordenada para a escolha. `app/ponto/tests/test_pisos_adesao_f5.py:196-237,239-276` |

**Distinção importante em G11/G12:** o mapa histórico integral começa com todas as PKs apuráveis e substitui os dias das reclamadas. Uma PK viva sem reclamante possui resposta do juiz; uma PK retratada fica fora da apuração. Uma falha técnica deve seguir a propagação existente. (`app/ponto/turnos.py:3172-3177,3201,3119-3128`, `app/ponto/services/cartorio.py:1259-1286`)

### Ressalva à conclusão do laudo antigo

O efeito do piso não fica limitado ao furo por ausência de fato. O supra-juiz também lê `not pre_adocao` no ramo de trabalho sem vínculo e previsto zero. É necessário um controle adversarial desse segundo leitor, inclusive com os portões da O121. Existência produtiva de uma combinação que altere seu resultado [nao verificado]. (`app/ponto/supra_juiz.py:535-537`, `app/ponto/services/cartorio.py:1314-1331`)

## 6. Desenho mínimo da cura

Substituir as linhas 1444–1446 pelo consumo do mapa histórico, seguindo os comandos irmãos:

```python
from ponto.turnos import dia_das_batidas

dias_por_batida = dia_das_batidas(c, None, None)
adesao = next(iter(dias_por_batida.values()), None)
```

Proposta fundada em `app/ponto/management/commands/supra_juiz.py:110-115` e `app/ponto/turnos.py:3064-3068,3119-3128,3176`.

A leitura fica fora do laço das células. Retirar o parâmetro `Batida` do corpo privado e sua passagem por `_kw`, pois essa consulta é o uso vivo desse parâmetro. (`app/ponto/services/cartorio.py:1045,1114-1117,1289,1444-1446`)

### Arquivos e testes [nao verificado]

| Arquivo | Intervenção proposta |
|---|---|
| `app/ponto/services/cartorio.py:1444-1446` | Migrar a fonte do piso. |
| `app/ponto/tests/test_pisos_adesao_f5.py:89-110,121-167,292-305` | Acrescentar a porta real do cartório à prova de igualdade dos pisos, mais casos G da matriz. |
| `app/ponto/tests/test_contract_no_batida_date.py:319` | Retirar a entrada J quando sua expressão tiver desaparecido. |

Dublês que executam o corpo real e precisam receber a nova fronteira de leitura, conforme necessário:

- `app/chamados/tests/test_o66_classe_c_memoria.py:109,173,177`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:165,181,185`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:123,138-141`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:151,159-163`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:161,196-201`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1246,1279`
- `app/ponto/tests/test_os6_turno_aberto_saida.py:504,528-529`

A necessidade exata de ajuste de cada dublê será confirmada pela execução [nao verificado].

Testes de proteção do entorno: [nao verificado]

- Nunca bateu e readesão. `app/ponto/tests/test_cartorio_nb_readesao.py:11`, `app/ponto/tests/test_x1_folga_sem_adesao.py:83,254-323`.
- Impressão, cobertura e status. `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:53-70`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:250-293`.
- Competência entregue e ato humano. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:631-660,1460-1498,1571-1672`.
- Custo no caminho da batida. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,491-534`.

### Impressão e relavratura

A impressão atual inclui as marcas vizinhas, cadastro e demais insumos, mas o piso absoluto não integra o hash. Existe saída por impressão igual antes da classificação. A sonda deve comparar a classificação forçada e a passagem ordinária, para verificar eventual estoque com classificação anterior. (`app/ponto/services/cartorio.py:504-594,1663-1691`)

Proposta de escopo: conservar o mecanismo de impressão e tratar eventual estoque divergente pela relavratura autorizada e pelo horizonte existente. Necessidade de alterar o hash [nao verificado]. (`app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:1017-1021`)

### Catracas e mutantes

- Remover **somente o J** da linha 319. O P da carga civil vizinha continua legítimo. (`app/ponto/tests/test_contract_no_batida_date.py:318-320`, `app/ponto/services/cartorio.py:1619-1620`)
- A catraca compara sítios efetivos com o registro e acusa registros obsoletos. (`app/ponto/tests/test_contract_no_batida_date.py:416-446`)
- O registro da cópia contém 29 ocorrências J, consideradas as ordens múltiplas. G quita uma ocorrência. A célula estrutural continua vinculada ao saldo real. (`app/ponto/tests/test_contract_no_batida_date.py:298-344,390-409,599-605`, `app/core/contratos_estruturais.py:225-231`)
- Mutantes obrigatórios: retorno ao civil; `min()` dos dias; primeira PK por ordem de inserção; recorte pela competência; inclusão de retratada; exceção transformada em histórico vazio; leitura por célula; perda das guardas de entrega. (`app/ponto/tests/test_pisos_adesao_f5.py:121-167,196-339`, `app/ponto/services/cartorio.py:1107-1119,1427-1435`)

Nenhuma baixa de teto de consultas pode ser numericamente proposta com a evidência disponível. O próprio selo exige justificativa escrita para aumento. (`app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`)

## 7. Impacto em minutos e pessoas

| Competência | Pessoas divergentes | Dias

[truncado em 20000 de 24972 caracteres]

## 22/12 12:54 · sessao 274cc6be2af5 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o alcance do PAREI e a condicao de baixa da causa E no chat | onde: bin/hook_stop_fila1.py:1774

1. **Conferência anterior.** Resolvidos os dois bloqueios originais. A substituição do OBJETIVO e do PRONTO da DIVIDA-A-ZERO agora é expressa. As preservações do MOTOR-14-VOLTA, o portão V4 e a restauração dos donos anteriores conferem. A execução da sonda reancorada permanece [nao verificado]. (CORTES.md:814-817,877-878,949; PROMPTS.md:3545,3609)

2. **Números.** Conferem integralmente com o anexo 3 e o RELATO. Ressalva: o oráculo teve 26 e 39 pessoas sem resposta, respectivamente. A medida externa antecede os pousos de hoje. (RELATO.md:1173,1261,1130,1007; x_3_medida_fora.txt:2,15)

3. **Ordem.** D–E–G–F–C é tecnicamente viável. D, E e C compartilham `fechamento.py`. G lê a grade de F, mas seu piso de adesão é independente. C deve consumir o mapa publicado pelo motor, respeitando os casos sem resposta. (fechamento.py:255,1960,1279,1480; cartorio.py:1388,1437) [nao verificado]

   A O121 interfere diretamente nas guardas relacionadas a E. Há também conflito potencial de todas as construções na catraca, cujo teste de registro por sítio já falhou na O121. A interseção definitiva dos arquivos de produção da O121 está [nao verificado]. (RELATO.md:1242,11717,1291; test_contract_no_batida_date.py:430) [nao verificado]

4. **Pronto.** A conta fecha em **29 = 23 + 3 + 3**. Alvo 6 se os três a situar ficarem fora; 5 se a gd baixar seu J. Os dois de disputa constituem causa própria. A gd está aprovada em cópia, pendente de pouso. O círculo da VAO permanece corretamente remetido ao chat. (RELATO.md:1006,1009,1873; BACKLOG.md:2425; contratos_estruturais.py:225-231) [nao verificado]

5. **Motor e exportada.** Nenhum `!` novo. A, B e a entrada única exigem autorização própria. O proibido de tocar o gravado permanece, observada a L-113 para recálculo por evento já autorizado. (RELATO.md:38; CLAUDE.md:194-196; CORTES.md:786,949; LEIS.md:160)

6. **Divergências de fundo:**

   - O `PAREI` prescrito estaciona **toda a DIA**, inclusive D–E–G–F–C ainda pendentes. O hook reconhece o ID da obra inteira. Isso contraria a suspensão restrita a A e B. (CLAUDE.md:191; bin/hook_stop_fila1.py:1767-1784)
   - E precisa condicionar J→P à prova de que a normalização civil preserva a decisão correta. `_so_a_data` participa da escolha da competência efetivamente recalculada. Zero diferença observada na guarda não prova ausência de efeito financeiro. (fechamento.py:2241-2277,2366-2369; CLAUDE.md:15-16,30-32)

**Erros de citação:** MOTOR-14-VOLTA está em CORTES.md:949 nesta cópia. A chamada de `calcular_periodo` está em motor_calculo_v2.py:2877-2878. O último dia já consta pousado às 12:15 (RELATO.md:1016).

Hash da cópia, sondas literais, PROCUREI, OMITI e ATALHO [nao verificado].

## 22/12 12:50 · sessao e7cbba78d7a8 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: rodar as duas sondas na sombra depois da O121 | onde: app/ponto/tests/test_contract_no_batida_date.py:173

## 1. Censo das âncoras

Os 14 lugares do motor continuam registrados. A numeração das linhas mudou desde o laudo.

| Lugar | Causa | Âncora no motor desta cópia |
|---|---|---|
| M01 | B | `localizar(b.timestamp).date()` — app/ponto/motor_calculo_v2.py:631 |
| M02 | B | `_dmap.get(localizar(e), localizar(e).date())` — app/ponto/motor_calculo_v2.py:743 |
| M03 | B | `_dmap.get(localizar(k), localizar(k).date())` — app/ponto/motor_calculo_v2.py:744 |
| M04 | A | `_dia_t or _ent.date()` — app/ponto/motor_calculo_v2.py:1060 |
| M05 | A | `quando.date()` — app/ponto/motor_calculo_v2.py:1470 |
| M06 | A | `quando.date()` — app/ponto/motor_calculo_v2.py:1556 |
| M07 | A | `_md(e.date())` — app/ponto/motor_calculo_v2.py:2441 |
| M08 | A | `datetime.datetime.combine(e.date(), hora_prev)` — app/ponto/motor_calculo_v2.py:2481 |
| M09 | A | `e.date()` em `cumpriu_a_volta_do_intervalo` — app/ponto/motor_calculo_v2.py:2506 |
| M10 | A | `data_inicio_previsto = e.date() - datetime.timedelta(days=1)` — app/ponto/motor_calculo_v2.py:2586 |
| M11 | A | `data_inicio_previsto = e.date()` — app/ponto/motor_calculo_v2.py:2588 |
| M12 | A | `data_ref = localizar(entrada).date()` — app/ponto/motor_calculo_v2.py:2598 |
| M13 | B | `data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())` — app/ponto/motor_calculo_v2.py:2798 |
| M14 | Sai da obra | `data_jornada = _prev_dj` — app/ponto/motor_calculo_v2.py:2826 |

Os lugares externos ficam assim, conservando os números do segundo laudo e acrescentando F17–F19.

| Lugar | Causa | Arquivo e linha |
|---|---|---|
| F03 | F | app/escala/utils.py:1990 |
| F06 | Sai da obra | app/ponto/calculador/nucleo.py:220 |
| F07 | E | app/ponto/janelas.py:96 |
| F08 | Sai da obra | app/ponto/propositor.py:365 |
| F09 | G | app/ponto/services/cartorio.py:1437 |
| F10 | C | app/ponto/services/credito_parcial.py:77 |
| F11 | C | app/ponto/services/dia_pago.py:130 |
| F12 | D | app/ponto/services/fechamento.py:255 |
| F13 | D | app/ponto/services/fechamento.py:1045 |
| F14 | D | app/ponto/services/fechamento.py:1091 |
| F15/F16 | E | app/ponto/services/fechamento.py:1960 |
| F17/F18 | A situar | app/chamados/services/disputa_emissao.py:807,808 |
| F19 | A situar | app/folha/export.py:514 |

**Fecham 29 lugares**, sendo 14 do motor, 12 externos dos laudos e três externos acrescentados. O registro desdobra as cinco ocorrências de `e.date()` em cinco lugares distintos. (app/ponto/tests/test_contract_no_batida_date.py:173,174,238,244,254,257,298-344,390-409)

### Três correções importantes

- **F09** passa a observar o piso efetivamente lido pelo cartório. A sondagem anterior chamava `data_de_adesao`, cujo único resultado no censo textual de chamadas Python desta cópia foi a própria definição. (app/ponto/services/adesao.py:39; app/ponto/services/cartorio.py:1437)
- **F17/F18** entram pela guarda real de emissão dos chamados. **F19** entra pelo gate real de férias do TXT. São os três lugares ausentes das duas sondas originais. (app/chamados/services/disputa_emissao.py:786-812,845-884; app/folha/export.py:478-530)
- A comparação usa o dia respondido por PK pela autoridade já existente. Instantes iguais com múltiplas PKs ficam sem identidade inequívoca. (app/ponto/turnos.py:3041-3076,3154-3238)

## 2. Sondas

As duas sondas são independentes. Conferem as expressões por AST dentro da função real antes da primeira apuração. A linha informada na saída é descoberta durante essa conferência. A instrumentação em memória devolve o próprio valor produzido pela expressão original. Compatibilidade da instrumentação com o interpretador da sombra [nao verificado].

A exposição diária inclui o dia usado e o dia respondido pelo juiz que estiverem dentro da competência. Os minutos publicados são consultados em `DiaPago`, pela função `pago_do_dia`. A ausência de número publicado aparece como `null`. (app/ponto/services/dia_pago.py:930-954,977-1004)

### sonda_motor.py

```python
import sys
sys.dont_write_bytecode = True

import ast
import inspect
import io
import json
import logging
import os
import textwrap
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

ANO = 2026
MESES = (11, 12)
LUGARES = tuple("M%02d" % n for n in range(1, 15))

# Configuração da cópia entregue ao container.
os.environ.setdefault("SONDA_EMPRESAS", "")

SAIDA = sys.stdout


class Falha(BaseException):
    pass


class Silencio(io.TextIOBase):
    def write(self, s):
        return len(s)


def emitir(**dados):
    print(json.dumps(dados, ensure_ascii=False, allow_nan=False),
          file=SAIDA, flush=True)


def col(cid):
    return "col%03d" % cid


def forma(n):
    return ast.dump(n, include_attributes=False)


def analisar(s):
    n = ast.parse(s).body[0]
    return n.value if isinstance(n, ast.Expr) else n


def unico(arvore, expr, lugar):
    candidatos = [
        n for n in ast.walk(arvore)
        if forma(n) == forma(analisar(expr))
    ]
    if len(candidatos) != 1:
        raise Falha("ancora %s ocorrencias=%d" %
                    (lugar, len(candidatos)))
    return candidatos[0]


def instalar(fn, especificacoes, observar, contagens=()):
    linhas, inicio = inspect.getsourcelines(fn)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))
    raiz = arvore.body[0]
    trocas = {}

    for expr, esperado in contagens:
        n = sum(forma(x) == forma(analisar(expr))
                for x in ast.walk(raiz))
        if n != esperado:
            raise Falha("ancora %s %s ocorrencias=%d" %
                        (fn.__qualname__, expr, n))

    for lugar, ancora, alvo, identidade in especificacoes:
        contexto = unico(raiz, ancora, lugar)
        no = unico(contexto, alvo, lugar)

        if id(no) in trocas:
            raise Falha("ancora sobreposta " + lugar)

        emitir(tipo="ANCORA", lugar=lugar,
               arquivo=inspect.getsourcefile(fn).split("/app/")[-1],
               funcao=fn.__qualname__,
               linha=inicio + no.lineno - 1)

        chamada = ast.Call(
            func=ast.Name(id="_sonda_evento", ctx=ast.Load()),
            args=[ast.Constant(lugar), no,
                  ast.parse(identidade, mode="eval").body],
            keywords=[],
        )
        trocas[id(no)] = ast.copy_location(chamada, no)

    class Instrumentar(ast.NodeTransformer):
        def visit(self, no):
            if id(no) in trocas:
                return trocas[id(no)]
            return super().visit(no)

    arvore = Instrumentar().visit(arvore)

    # Os defaults, as anotações e o objeto função original são
    # preservados. Compila-se somente para obter seu corpo.
    raiz.decorator_list = []
    raiz.returns = None
    raiz.args.defaults = []
    raiz.args.kw_defaults = [None] * len(raiz.args.kwonlyargs)
    for arg in ast.walk(raiz.args):
        if isinstance(arg, ast.arg):
            arg.annotation = None

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, inicio - 1)

    ns = {}
    gs = fn.__globals__
    gs["_sonda_evento"] = observar
    exec(compile(arvore, inspect.getsourcefile(fn), "exec"), gs, ns)

    codigo = ns[fn.__name__].__code__
    if codigo.co_freevars != fn.__code__.co_freevars:
        raise Falha("closure " + fn.__qualname__)
    fn.__code__ = codigo


def log_seguro(logger, registro):
    if registro.levelno < logging.ERROR:
        return

    if (registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
            and registro.args
            and registro.args[0] == "tipo_marco_divergente"):
        return

    raise Falha("log " + registro.name + "." + registro.funcName)


def executar():
    from django.db import connection, transaction
    from django.utils import timezone

    from core import observ
    from ponto import motor_calculo_v2 as motor
    from ponto import turnos
    from ponto.janelas import janela_fechamento
    from ponto.models import DiaPago
    from ponto.services import fechamento as fech
    from ponto.services.dia_pago import pago_do_dia
    from ponto.services.espelho import somar_periodos

    agora = timezone.now()
    if os.environ.get("SONDA_AGORA"):
        agora = datetime.fromisoformat(os.environ["SONDA_AGORA"])
    if timezone.is_naive(agora):
        raise Falha("SONDA_AGORA sem fuso")

    ctx = {}
    cont = defaultdict(Counter)
    dias = defaultdict(set)
    sem = defaultdict(set)
    minutos = {}
    tempos = Counter()
    antigos = Counter()

    # Contador real: app/core/observ.py:60-84.
    def chamar(op, func):
        antes = observ.engolidos()["por_operacao"]
        t0 = time.monotonic()
        try:
            return func()
        except Falha:
            raise
        except Exception as exc:
            raise Falha(op + " " + type(exc).__name__) from None
        finally:
            tempos[op] += time.monotonic() - t0
            depois = observ.engolidos()["por_operacao"]
            for chave, total in depois.items():
                delta = total - antes.get(chave, 0)
                if not delta:
                    continue
                if chave.endswith(".tipo_marco_divergente"):
                    antigos[op] += delta
                else:
                    raise Falha(op + " engolido " + chave)

    def cid_da_apuracao(frame):
        while frame:
            if frame.f_code is fech.recalcular_fechamento_mes.__code__:
                return frame.f_locals["colab"].pk
            frame = frame.f_back
        raise Falha("identidade colaborador motor")

    def entrada_original(frame, quando):
        while frame:
            x = frame.f_locals
            p = x.get("p_atual")
            if p is not None and p.saida is not None:
                if motor.localizar(p.saida) == motor.localizar(quando):
                    return p.entrada

            if (frame.f_code.co_name == "calcular_periodo"
                    and frame.f_code.co_filename.endswith(
                        "/ponto/motor_calculo_v2.py")):
                return x.get("entrada")
            frame = frame.f_back
        return None

    def observar(s, usado, bruto):
        if s == "RESULTADO":
            cid, resultado, orfaos = bruto
            ctx["resultados"][cid] = (resultado, dict(orfaos))
            return usado

        frame = sys._getframe(1)
        cid = cid_da_apuracao(frame)
        chave = (ctx["mes"], s)
        cr = cont[chave]
        cr["passagens"] += 1

        if s == "M04" and not frame.f_locals["_dia_t"]:
            cr["passagens_ramo_civil"] += 1

        if s in ("M05", "M06"):
            bruto = entrada_original(frame.f_back, bruto)

        pk = getattr(bruto, "pk", None)

        if pk is None:
            candidatos = ctx["instantes"].get(
                (cid, motor.localizar(bruto)), set()
            ) if isinstance(bruto, datetime) else set()

            if len(candidatos) != 1:
                cr["sem_identidade"] += 1
                cr["sem_resposta"] += 1
                sem[chave].add(cid)
                return usado

            pk = next(iter(candidatos))

        julgado = ctx["mapas"].get(cid, {}).get(pk)
        if julgado is None or usado is None:
            cr["juiz_sem_resposta"] += 1
            cr["sem_resposta"] += 1
            sem[chave].add(cid)
            return usado

        cr["comparaveis"] += 1

        if usado != julgado:
            cr["passagens_divergentes"] += 1
            ds = {d for d in (usado, julgado)
                  if ctx["ini"] <= d <= ctx["fim"]}
            dias[chave].update((cid, d) for d in ds)
            if not ds:
                cr["divergencias_fora_da_janela"] += 1

        return usado

    # app/ponto/motor_calculo_v2.py:631,743-744
    instalar(motor._periodos_pelo_marco, [
        ("M01", "localizar(b.timestamp).date()",
         "localizar(b.timestamp).date()", "b"),
        ("M02", "_dmap.get(localizar(e), localizar(e).date())",
         "_dmap.get(localizar(e), localizar(e).date())", "e"),
        ("M03", "_dmap.get(localizar(k), localizar(k).date())",
         "_dmap.get(localizar(k), localizar(k).date())", "k"),
    ], observar)

    M = motor.MotorBase

    # app/ponto/motor_calculo_v2.py:1060,1470,1556
    instalar(M._dia_do_turno_do_par, [
        ("M04", "_dia_t or _ent.date()",
         "_dia_t or _ent.date()", "_ent"),
    ], observar)

    instalar(M._previsto_do_dia, [
        ("M05", "quando.date()", "quando.date()", "quando"),
    ], observar)

    instalar(M._intervalo_descontado_no_dia, [
        ("M06", "quando.date()", "quando.date()", "quando"),
    ], observar)

    # app/ponto/motor_calculo_v2.py:2441,2481,2506,2586-2598
    instalar(M._julgar_pontualidade, [
        ("M07", "_md(e.date())", "e.date()", "entrada"),
        ("M08", "datetime.datetime.combine(e.date(), hora_prev)",
         "e.date()", "entrada"),
        ("M09",
         "cumpriu_a_volta_do_intervalo("
         "e.date(), (_hi_d, _hf_d, _hii_d, _hfi_d), "
         "localizar(entrada), localizar(saida) if saida else None)",
         "e.date()", "entrada"),
        ("M10",
         "data_inicio_previsto = e.date() - datetime.timedelta(days=1)",
         "e.date() - datetime.timedelta(days=1)", "entrada"),
        ("M11", "data_inicio_previsto = e.date()",
         "e.date()", "entrada"),
        ("M12", "data_ref = localizar(entrada).date()",
         "localizar(entrada).date()", "entrada"),
    ], observar, contagens=[("e.date()", 5)])

    # app/ponto/motor_calculo_v2.py:2798,2826
    inicial = "_dia_turno_juiz.get(entrada_local, entrada_local.date())"
    instalar(M.calcular_mes, [
        ("M13", "data_jornada = " + inicial, inicial, "entrada_local"),
        ("M14", "data_jornada = _prev_dj", "_prev_dj", "entrada_local"),
    ], observar, contagens=[("entrada_local.date()", 2)])

    # Resultado produzido pelo fechamento real, sem segunda apuração.
    # app/ponto/services/fechamento.py:1391
    retorno = "_forma_da_leitura(fechamento, retornar_objeto)"
    instalar(fech.recalcular_fechamento_mes, [
        ("RESULTADO", "leitura[colab.pk] = " + retorno,
         retorno, "(colab.pk, resultado, _orfaos_por_dia)"),
    ], observar)

    def carregar(ids):
        historicos = defaultdict(list)
        instantes = defaultdict(set)

        qs = turnos.batidas_apuraveis(None).filter(
            colaborador_id__in=ids
        ).order_by("colaborador_id", "timestamp", "pk")

        for b in qs.iterator(chunk_size=5000):
            historicos[b.colaborador_id].append(b)
            instantes[(b.colaborador_id,
                       motor.localizar(b.timestamp))].add(b.pk)

        julgados = turnos._carregar_dias_das_batidas(
            list(ids), batidas_lidas={None: historicos}
        )
        return instantes, {cid: par[1] for cid, par in julgados.items()}

    def medir_publicacao(mes, ids):
        publicados = { [nao verificado]
            (linha.colaborador_id, linha.data): pago_do_dia(linha)
            for linha in DiaPago.objects.filter(
                colaborador_id__in=ids, ano=ANO, mes=mes,
                versao="motor", tipo=DiaPago.TIPO_DIA
            )
        }

        expostos = set().union(*(dias[(mes, s)] for s in LUGARES))
        for cid, dia in expostos:
            if cid not in ids:
                continue

            r, orfaos = ctx["resultados"][cid]
            publico = publicados.get((cid, dia)) [nao verificado]
            apurado = somar_periodos(r, dentro=(dia, dia))
            minutos[(mes, cid, dia)] = (
                None if publico is None else round(publico * 60, 6),
                round(apurado["total_trabalhadas"] * 60
                      + orfaos.get(dia, 0), 6)
            )

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute(
                "SELECT current_database(), current_user, "
                "current_schema(), current_setting('transaction_read_only')"
            )
            if tuple(cursor.fetchone()) != ("sombra", "leitor", "juliani", "on"):
                raise Falha("guarda sombra leitura")

        empresas = chamar("universo_empresas", lambda: sorted(set().union(*[
            set(fech.universo_da_competencia(m, ANO)
                .order_by().values_list("empresa_id", flat=True))
            for m in MESES
        ])))

        filtro = os.environ["SONDA_EMPRESAS"].strip()
        if filtro:
            escolhidas = {int(x) for x in filtro.split(",")}
            if not escolhidas.issubset(empresas):
                raise Falha("SONDA_EMPRESAS desconhecida")
            empresas = [e for e in empresas if e in escolhidas]

        emitir(tipo="INICIO", sonda="motor", agora=agora.isoformat())

        for emp in empresas:
            emitir(tipo="PROGRESSO", empresa=emp, etapa="carga")

            pessoas = chamar("universo", lambda: {
                m: list(fech.universo_da_competencia(m, ANO, emp)
                        .select_related("empresa").order_by("pk"))
                for m in MESES
            })
            ids = {c.pk for ps in pessoas.values() for c in ps}
            instantes, mapas = chamar("juiz_lote", lambda: carregar(ids))

            for mes in MESES:
                ps = pessoas[mes]
                cids = {c.pk for c in ps}
                if not cids:
                    continue

                ini, fim = janela_fechamento(mes, ANO, ps[0].empresa)
                ctx.update(mes=mes, ini=ini, fim=fim,
                           instantes=instantes, mapas=mapas,
                           resultados={})

                emitir(tipo="PROGRESSO", empresa=emp, comp=mes,
                       etapa="apuracao", pessoas=len(cids))

                objs = chamar("recalcular_fechamento_mes", lambda:
                    fech.recalcular_fechamento_mes(
                        mes, ANO, empresa_id=emp,
                        colaborador_ids=sorted(cids),
                        somente_leitura=True,
                        lavrar_dias_pagos=False,
                        calcular_devido=True,
                        retornar_objeto=True,
                        propagar_falha=True,
                        agora=agora,
                    )
                )
                if set(objs) != cids or set(ctx["resultados"]) != cids:
                    raise Falha("recalcular_fechamento_mes retorno incompleto")

                chamar("publicacao", lambda: medir_publicacao(mes, cids))

                emitir(tipo="PROGRESSO", empresa=emp, comp=mes,
                       etapa="concluida")

        transaction.set_rollback(True)

    for mes in MESES:
        for s in LUGARES:
            k = (mes, s)
            cr = cont[k]
            ds = sorted(dias[k])
            linhas = []
            for cid, d in ds:
                pub, ap = minutos[(mes, cid, d)]
                linhas.append(dict(pessoa=col(cid), dia=d.isoformat(),
                                   minutos_publicados=pub,
                                   minutos_apurados=ap))

            conhecidos = [x["minutos_publicados"] for x in linhas
                          if x["minutos_publicados"] is not None]
            hits = cr["passagens"]
            emitir(
                tipo="EXPOSICAO", comp=mes, lugar=s,
                estado="EXERCIDO" if hits else "NAO EXERCIDO",
                passagens=hits,
                comparaveis=cr["comparaveis"],
                passagens_divergentes=cr["passagens_divergentes"],
                passagens_ramo_civil=cr["passagens_ramo_civil"]
                    if s == "M04" else None,
                sem_resposta=cr["sem_resposta"],
                juiz_sem_resposta=cr["juiz_sem_re

[truncado em 20000 de 46989 caracteres]

## 22/12 12:48 · sessao 546568248d44 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir REDs e certificar as inteiras no host | onde: bin/tests/test_rc_sem_colher.sh:1531

## 1. Correções solicitadas

- **B1 — FECHADO.** O RC usa `python3 -B` somente no guarda. As unidades voltam a herdar a política de bytecode do chamador. O pouso mantém a exportação existente na base. `bin/tests/test_rc_sem_colher.sh:1548,1599`; `bin/tests/test_suite_pouso_na_pista.sh:106`.
- **B2 — FECHADO por leitura estática.** Os dois handlers substituíram a sinalização por PID numérico pela sinalização do job identificado na tabela do Bash. `bin/tests/test_rc_sem_colher.sh:1531-1543`; `bin/tests/test_suite_pouso_na_pista.sh:82-92`.
- **F1 — FECHADO.** Os nove casos acrescentados à série levam consigo controles e mutantes, pois a classificação usa o nome do caso exercitado. A contagem estática resulta em 148 unidades em série e 349 em paralelo. `bin/tests/test_rc_sem_colher.sh:1262,1272-1489,1615-1627,1678-1684`.

A política de bytecode corresponde à base nos dois selos. O ambiente completo difere em `HOME` e `TMPDIR` privados, além do cwd e stdin das unidades do RC. `bin/tests/test_rc_sem_colher.sh:1595-1606`; `bin/tests/test_suite_pouso_na_pista.sh:113-118`.

A régua herda o ambiente chamador. O executor de host já fornece `PYTHONDONTWRITEBYTECODE=1`. `bin/regua.sh:140`; `bin/suite_impacto_host.sh:47`.

## 2. Regressões do delta

| Situação | Resultado da leitura |
|---|---|
| Sinal antes de guardar o PID | O fallback por `$!` cobre essa janela. RC:1532; pouso:84. | [nao verificado]
| Guarda com job diferente de `%1` | Nenhum produtor desse cenário encontrado no fluxo externo normal. RC:1529-1548; pouso:81-98. | [nao verificado]
| `wait` dentro do handler | Os sinais tratáveis são ignorados durante a espera pela limpeza. RC:1533-1542; pouso:83-92. | [nao verificado]
| Alteração do rc normal | Ambos capturam e preservam o rc do guarda. RC:1731-1735; pouso:99-103. | [nao verificado]
| Processo residual | Os guardas mantêm o recolhimento dos descendentes. RC:1578-1592,1716-1721; pouso:59-72. | [nao verificado]

Referências RC correspondem a `bin/tests/test_rc_sem_colher.sh` e pouso a `bin/tests/test_suite_pouso_na_pista.sh`.

Comportamento efetivo nas janelas de sinal, reciclagem de PID e limpeza sob KILL [nao verificado].

## 3. Outros prazos reais

- **RC:** `caso_proxima_espera` e `caso_ociosa_espera` continuam em paralelo, mas verificam a testemunha `LACO.entrou`. O teto de quatro segundos existe na forma da espera. O veredito depende da entrada no laço, da saída e do rc. `bin/tests/test_rc_sem_colher.sh:183-189,867-871,913`.
- **Pouso:** existem timeouts reais dos comandos e pausas de três segundos nas releituras. Os casos conferem quantidade, ordem, conteúdo e rc das chamadas. `bin/suite.sh:148-152,501-523,733,764`; `bin/tests/test_suite_pouso_na_pista.sh:498-549`.

Nenhum outro caso com comparação de duração em segundos, equivalente aos corrigidos em F1, foi identificado.

## 4. Fila remanescente

- **B3 — FILA.** O produtor normal cria a pasta e fornece os argumentos internos. O caminho forjado exigiria outro chamador, não identificado na cópia. O escritor potencial continua sendo o mutador Python. `bin/tests/test_rc_sem_colher.sh:89-93,1499-1506,1595-1606,1637-1638,1655-1656`.
- **F2 — FILA.** Sustenta-se. O produtor real do sinal de prazo é o executor de host, cujo `timeout --foreground` captura a saída do selo. Os guardas continuam com limpeza sem teto próprio. Travamento efetivo da limpeza [nao verificado]. `bin/suite_impacto_host.sh:47-48`; `bin/tests/test_rc_sem_colher.sh:1578-1592`; `bin/tests/test_suite_pouso_na_pista.sh:59-69`.
- **F3 — FILA.** Permanece o `mkdtemp` implícito do RC. O host fornece `/tmp` explicitamente. Produtor real de `TMPDIR` inválido [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1710`; `bin/suite_impacto_host.sh:219`.
- **F4 — FILA.** Certificação dinâmica e resultados dos REDs narrados em x_4 [nao verificado].

Mantidos F3 e F4 do laudo anterior, pois continuam pendentes.

## 5. Preservação da cobertura

| Selo | Casos | Controles | Mutantes | Total |
|---|---:|---:|---:|---:|
| RC | 156 | 156 | 185 | 497 |
| Pouso | 53 | 0 separados | 65 | 118 | [nao verificado]

`bin/tests/test_rc_sem_colher.sh:1262-1489,1670`; `bin/tests/test_suite_pouso_na_pista.sh:982-991,1180,1187-1206,1410`.

Pelo x_1 e x_2 fornecidos, os inventários e as mutações foram preservados, inclusive os dois mutantes de bytecode e a mutação do certificador na cópia própria. `bin/tests/test_rc_sem_colher.sh:1398-1399`; `bin/tests/test_suite_pouso_na_pista.sh:1210-1223,1356-1357`.

Identidade independente do hash e da base, mordida integral e tempos efetivos abaixo de 300 segundos [nao verificado].

**Conclusão:** nenhum bloqueante adicional identificado na leitura da correção. Laudo entregue em texto, sem gravação de `r.md`.

_6509 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
