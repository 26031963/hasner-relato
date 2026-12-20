# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 01:49** · publicado em **20/12/2026 01:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 01:49 · sessao 157bde265865 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 17 | proximo: resolver a escrita de FuroDiario em competencia entregue e provar a fronteira | onde: app/escala/services/furos_diarios.py:76

A inteira da junção está verde, com 20.973 testes, 95 pulados e 28 falhas esperadas. O bloqueio identificado em fd1 permanece demonstrável pelo código. A sonda fornecida não demonstra sua ocorrência no estoque atual. `x_4_inteira.txt:1-5`, `x_5_placares.txt:15-17`, `app/escala/services/furos_diarios.py:72-108`.

## 1. Escritores, leitores e significado dos campos

| Campo ou valor | Escritor ou fonte | Leitor |
|---|---|---|
| `EscalaColaborador.data_inicio`, `data_fim`, `ativa` | Porta de vínculo, incluindo encerramento e absorção | Juíza de vigência e dona do dia. `app/colaboradores/services/vinculo.py:227-322`, `:609-669`, `:816-827`, `app/escala/alimentacao.py:207-298` |
| `CelulaDia.escala_geradora_id` | Porta da célula, na geração e regeneração | `vinculo_do_dia`, alimentada por `vinculos_dos_dias`. `app/ponto/portas/celula.py:346-352`, `:1470`, `app/escala/alimentacao.py:281-298`, `:367-370` |
| `data`, `tipo_dia`, lâmpadas, órfãs e cobertura parcial | Célula e ata do cartório | `grade_da_celula`, `contagem_de_marcos`, `apurar_colab`. `app/ponto/services/cartorio.py:763-807`, `app/escala/services/leitor_celula.py:515-574`, `app/relatorios/furos.py:53-59` |
| `isento_ponto` | Tela Passe Livre pela porta de cadastro | Juiz de isenção e apuração de furos. `app/colaboradores/views.py:181-184`, `app/core/constants.py:13-18`, `app/escala/services/furos_diarios.py:28` |
| `regua_confianca`, `regua_classe`, `regua_avaliada_em` | Termômetro e atos de corroboração pela porta `gravar_regua` | `rotulo_regua_para_espelho`, apuração de furos, universo da empresa e juiz de chamados. `app/escala/regua_defesa.py:660-666`, `:728-767`, `app/colaboradores/services/vinculo.py:1086-1121`, `app/chamados/juizes.py:579-581` |
| `FuroDiario.data`, `marcos_previstos`, `marcos_furados`, `orfas`, `avaliada_em` | `gravar_furos`, chamada pelo cron e pelo pós-vínculo | Rankings, Quem Cobrar, pendências, auditoria A4 e deslogados. `app/ponto/portas/celula.py:1877-1904`, `app/escala/services/furos_diarios.py:107-108`, `:132-186`, `app/colaboradores/services/pos_vinculo.py:89-93`, `app/ponto/services/deslogados.py:94-102` |
| `rbac_ver_painel_situacional` | Migration, semente de grupos e edição de permissões | `tem_acao`, tela, lote e célula viva. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:12-38`, `app/colaboradores/signals.py:25-31`, `app/core/views_quadro.py:37-45`, `app/colaboradores/mixins.py:322-331`, `app/colaboradores/views.py:2726`, `:2918`, `app/colaboradores/painel_cell.py:74` |

### Fronteiras do dia

- A vigência inclui `data_inicio` e `data_fim`. A troca em 05/08 encerra o anterior em 04/08. `app/escala/alimentacao.py:227-235`, `app/colaboradores/services/vinculo.py:227`.
- Grade, carga dos donos e exclusão de FuroDiario usam intervalo inclusivo. A apuração ordinária termina em ontem. `app/escala/services/leitor_celula.py:515-574`, `app/escala/alimentacao.py:76-80`, `app/escala/services/furos_diarios.py:26-28`, `app/ponto/portas/celula.py:1900-1904`.
- O pós-vínculo inclui hoje mediante `hoje + 1 dia`. Deslogados também lê até hoje, inclusive. Essas diferenças de fronteira são anteriores ao diff. `app/colaboradores/services/pos_vinculo.py:62-63`, `:89-93`, `app/ponto/services/deslogados.py:98-102`.
- A régua é o estado gravado do vínculo no momento da leitura. O termômetro ordinário percorre vínculos ativos. Uma avaliação histórica específica para cada data apurada permanece [nao verificado]. `app/escala/regua_defesa.py:618-631`, `app/escala/management/commands/termometro_regua.py:33-43`.

## 2. Diferenças entre main e junção

A main fornecida veta o colaborador inteiro pela régua do vínculo ativo mais recente. A junção veta individualmente os dias segundo a régua do respectivo dono. `x_1_diff_que_pousa.patch`, trecho de `app/escala/services/furos_diarios.py:25`, `app/escala/services/furos_diarios.py:35-56`.

Para um dia elegível com previsão positiva, a partição completa é:

| Régua consultada pela main | Régua do dono do dia | Main | Junção e efeito na próxima rodada |
|---|---|---|---|
| Confiável ou ausente | Confiável | Inclui | Inclui e atualiza |
| Suspeita | Suspeita | Exclui | Exclui e apaga |
| Suspeita | Confiável | Exclui | Inclui, cria ou recupera |
| Confiável ou ausente | Suspeita | Inclui | Exclui e apaga |
| Suspeita | Sem dono | Exclui | Inclui pela ata |
| Confiável ou ausente | Sem dono | Inclui | Inclui pela ata |

`app/escala/services/furos_diarios.py:35-56`, `app/ponto/portas/celula.py:1890-1904`, `x_1_diff_que_pousa.patch`, trecho removido de `apurar_colab`.

Nos quatro primeiros casos, a junção segue a autoridade do vínculo do dia. Nos dois últimos, a regra geral de cobrança para uma geradora inválida merece a ressalva da FILA 1. `app/escala/alimentacao.py:281-298`, `app/escala/services/furos_diarios.py:50-56`.

O termo «suspeita» nesse quadro abrange qualquer retorno diferente de `None` do leitor da régua, inclusive faixa incerta. A regra já era essa na main. `app/escala/regua_defesa.py:581`, `:597-631`.

A troca testada produz os seguintes resultados, considerando dois marcos furados por dia.

| Cenário | Main | Junção |
|---|---|---|
| Atual suspeito | Nenhum dia | 03 e 04/08 |
| Anterior suspeito | Cinco dias | 05, 06 e 07/08 |
| Vínculo único suspeito | Nenhum dia | Nenhum dia |

`app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-119`.

Isenção, ausência integral, ausência parcial, folga e previsão zero continuam sujeitos aos mesmos filtros. `app/escala/services/furos_diarios.py:26-28`, `:45-56`.

### BLOQUEIA 1 — Escrita em competência entregue

**Já estava em x_2, bloqueio 1. A sonda de x_5 não o encerra.**

Contraexemplo concreto de código:

1. Empresa com corte 21, execução em 22/08, competência de agosto entregue e ainda sem tranca.
2. O juiz `competencia_entregue` responde verdadeiro diante de TXT vigente. `competencia_trancada` consulta outro registro.
3. O cron inclui 21/07–20/08 porque verifica somente a tranca.
4. Com o vínculo atual suspeito e o anterior confiável, a junção cria ou recupera os FuroDiario de 03 e 04/08 nessa competência.

`app/ponto/janelas.py:22-45`, `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`, `app/escala/services/furos_diarios.py:72-108`, `app/ponto/portas/celula.py:1892-1904`.

O estado entregue sem tranca tem produtor no código. A geração do TXT registra `ExportacaoDominio` e devolve o arquivo, independentemente do ato de trancar. `app/folha/views.py:279-320`, `app/folha/models.py:174-188`.

Há ainda duas fronteiras a considerar na resolução:

- A janela corrente entra incondicionalmente no cron. `app/escala/services/furos_diarios.py:67-77`.
- O pós-vínculo grava o trecho inteiro solicitado, sem consultar K6 nessa escrita. `app/colaboradores/services/pos_vinculo.py:86-93`.

**Alcance medido:** sete empresas aparecem com `entregue=False trancada=False`. Nenhuma entregue sem tranca está listada. O estoque de criações, exclusões e alterações permanece [nao verificado]. `x_5_placares.txt:15-17`.

Pelo critério solicitado de escrita em exportada, mantenho o bloqueio. Alteração efetiva de dinheiro, do TXT entregue ou de FuroDiario de uma competência entregue em produção permanece [nao verificado]. O TXT é montado pela apuração do fechamento, enquanto FuroDiario é a projeção de acompanhamento. `app/folha/views.py:203-210`, `app/escala/models.py:2040-2052`.

## 3. Segurança da chave `donos[(colab.pk, dt_)]`

**Nenhum `KeyError` demonstrado para a grade real.**

O leitor produz uma lista de dias com datas dentro da janela. O carregador recebe todos os pares que poderão chegar ao acesso indexado e devolve uma entrada para cada par, inclusive quando a resposta é `None`. `app/escala/services/leitor_celula.py:515-574`, `app/escala/services/furos_diarios.py:35-50`, `app/escala/alimentacao.py:362-370`.

| Caso | Resposta da autoridade |
|---|---|
| Dia sem dono | Chave presente, valor `None` |
| Inativo com término válido | Continua dono das datas que cobre |
| Inativo sem término, sem geradora | Fica fora da candidatura |
| Inativo sem término, nomeado pela célula | A geradora prevalece, conforme o teste existente | [nao verificado]
| Dois vínculos sobrepostos | A geradora válida prevalece. Sem geradora, usa atividade e início |
| Geradora fora da vigência | Carregada pelo `mais`, mas juíza responde `None` |
| Dia sem célula | Grade responde `sem_celula`, sem apuração |

`app/escala/alimentacao.py:207-298`, `:362-370`, `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151-157`, `app/escala/services/leitor_celula.py:521-523`.

### FILA 1 — Ata positiva com geradora inválida

**Já estava em x_2, fila 1.**

Contraexemplo: ata de trabalho em 05/08 apontando para geradora encerrada em 04/08, com vínculo atual suspeito. A main exclui o dia. A junção pode criar FuroDiario porque a juíza devolve `None` e a ata continua positiva. `app/escala/alimentacao.py:281-298`, `app/escala/services/leitor_celula.py:525-553`, `app/escala/services/furos_diarios.py:50-56`.

O teste antigo prova ata positiva sem vínculo cadastrado. O caso específico da geradora inválida está sem prova dedicada de apuração. A autorização D2 citada por x_2 [nao verificado], pois seu documento de origem não foi anexado. `app/escala/tests/test_hx_furos_diarios_celula.py:13-30`, `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:80-86`.

## 4. Consultas do cron

### FILA 13 — Custo adicional por colaborador e janela

**Achado novo, ausente de x_2 e x_3.**

A carga dos donos executa duas consultas, mais uma quando precisa buscar geradoras ausentes da seleção inicial. O leitor da régua usa campos já carregados, sem consulta adicional por dia. `app/escala/alimentacao.py:54-80`, `:107-163`, `:362-370`, `app/escala/regua_defesa.py:618-631`.

Para cada janela não vazia de um colaborador anteriormente aceito e com vínculo ativo encontrado, a carga substitui uma consulta pelo ativo por duas ou três consultas. O aumento isolado é de uma ou duas consultas.

Contraexemplo de escala: 100 colaboradores, duas janelas não vazias, todos com vínculo ativo anteriormente aceito. São 200 cargas, com acréscimo de 200 a 400 consultas somente nessa substituição. `app/escala/services/furos_diarios.py:72-98`, `app/escala/alimentacao.py:362-370`.

Para colaboradores antes vetados integralmente, também passam a executar a leitura da grade e possíveis escritas dos dias confiáveis. `x_1_diff_que_pousa.patch`, trecho de `apurar_colab`, `app/escala/services/furos_diarios.py:35-56`, `:98-108`.

O teste comprova igualdade entre cinco e trinta dias para um colaborador com dois vínculos. Ele executa as autoridades reais mediante `wraps`. Não mede o cron inteiro de uma empresa. Tempo, SQL total e impacto no orçamento de produção [nao verificado]. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:121-144`.

## 5. Leitores de FuroDiario afetados

### FILA 2 — `apurado` esconde cadastro suspeito

**Já estava em x_2, fila 2.**

Dois dias confiáveis recuperados antes de uma troca para vínculo suspeito fazem o colaborador receber `classe='apurado'`. O relatório de pendências cadastrais exclui essa classe e deixa de apresentar a suspeita atual. `app/escala/services/furos_diarios.py:277-282`, `:300-314`, `app/relatorios/pendencias.py:123-133`.

### FILA 3 — Ranking por template atribui o passado ao ativo

**Já estava em x_2, fila 3.**

Se os dias 03 e 04/08 pertencem ao template A e o vínculo atual usa template B, os furos recuperados entram agrupados em B. A dívida permanece expressamente em `ABERTO`. `app/escala/services/furos_diarios.py:119`, `:155-159`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:221-222`.

### FILA 4 — Deslogados e pauta de supervisão

**Já estava em x_2, fila 4.**

Dois plantões integralmente furados, recuperados antes da troca para vínculo suspeito, podem formar uma corrida de deslogamento. Satisfeitos os demais predicados, o comando encadeado grava o retrato e abre pauta. A exclusão dos dias suspeitos também pode retirar um colaborador da lista e fechar a pauta existente. `app/ponto/services/deslogados.py:64-65`, `:94-186`, `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-89`, `app/config/crons.py:1680-1682`.

A necessidade de modificar a regra de deslogados permanece [nao verificado].

A auditoria A4 também muda seu universo quando um par ganha ou perde FuroDiario furado. Ela consulta o dia do fato pelo juiz e cruza os pares com `marcos_furados__gt=0`. `app/chamados/management/commands/auditar_invariantes_chamados.py:1379-1389`, `:1411-1430`.

## 6. Lote situacional

O diff contra a main altera somente o corpo da resposta de recusa. O predicado de autorização já estava presente no lado removido do patch.

| Usuário | Main | Junção |
|---|---|---|
| Anônimo | Redirecionamento para login | Igual |
| Staff sem ação | 403 | 403 |
| Pessoa autorizada sem staff | 200 | 200 |
| Superusuário | 200 | 200 |

`x_1_diff_que_pousa.patch`, trecho de `app/colaboradores/views.py:2917`, `app/colaboradores/views.py:2716-2728`, `:2903-2920`, `app/colaboradores/mixins.py:322-331`.

O consumidor HTMX trata 403 pelo status e apresenta recado próprio. O texto antigo não participa dessa decisão. Dependência externa do texto antigo [nao verificado]. `app/templates/core/_dialogo.html:56-73`.

### Filas confirmadas de x_3

| Achado | Contraexemplo conferido | Origem |
|---|---|---|
| **FILA 5 — Interrupção do lote** | Revogação entre lotes mantém a sentinela de carregamento e apresenta mensagem de sessão expirada. Inserção de página de login após 302 no navegador [nao verificado]. `app/templates/core/_dialogo.html:56-73`, `app/templates/colaboradores/partials/_ps_lote.html:12` | x_3 F01 |
| **FILA 6 — Botão por staff** | Pessoa sem staff e com ação recebe 200 nas rotas, mas não recebe o botão. `app/colaboradores/tests/test_lote_situacional_exige_acao.py:61-68`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` | x_3 F02 |
| **FILA 7 — Busca divergente** | 31 resultados exclusivamente por matrícula. A tela inclui os primeiros 30 e o lote perde o restante. `app/colaboradores/views.py:2784-2787`, `:2947-2949` | x_3 F03 |
| **FILA 8 — Praça móvel** | Tela aberta na praça A sem parâmetro explícito, preferência alterada para B em outra aba. O próximo lote consulta B. `app/colaboradores/views.py:2733-2737`, `:2895-2900`, `:2930-2931` | x_3 F04 |
| **FILA 9 — Célula viva com universo ampliado** | Um leitor autorizado consulta diretamente colaborador desligado por PK, excluído do universo operacional da tela. `app/colaboradores/painel_cell.py:74-81`, `app/colaboradores/queries.py:25-29`, `:50-63` | x_3 F05 |
| **FILA 10 — Derivação paralela da linha viva** | Device ativo e última batida há dois dias. O painel de sete dias apresenta atividade e a atualização individual pode pintar «sem device ativo». `app/colaboradores/painel_cell.py:27-71`, `app/colaboradores/services/situacional.py:176-180`, `app/templates/colaboradores/partials/_ps_linha.html:12` | x_3 F06 |
| **FILA 11 — Semente DP divergente** | Dois grupos DP, um anterior à migration e outro criado posteriormente, sem edição manual. Recebem permissões diferentes. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:18-20`, `app/colaboradores/mixins.py:363-369` | x_3 F07 |
| **FILA 12 — Selo de paginação incompleto** | Lote que devolve apenas uma linha distinta das primeiras 30 satisfaz a asserção de não interseção. `app/core/tests/test_selo_placar_situacional.py:246-261` | x_3 F08 |

Todos esses caminhos antecedem a alteração do recado demonstrada em x_1. Ocorrência concreta em produção [nao verificado].

## 7. Junção, órfãos e classes de reprovação

A cópia contém os cinco testes de fd1, os dois de lt2, a alteração de `apurar_colab`, a mensagem equiparada à tela e a transferência do sítio para `CURADOS`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-144`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:48-68`, `app/escala/services/furos_diarios.py:35-56`, `app/colaboradores/views.py:2920`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44`.

A equivalência integral com os commits `a37f8a695` e `0495b28fb`, seus ancestrais e a main permanece [nao verificado]. A cópia não disponibiliza o histórico Git.

### FILA 14 — Relógio fora da borda

**Achado novo, ausente de x_2 e x_3.**

`apurar` aceita `hoje` explícito, mas `colaboradores_em_operacao` consulta novamente `timezone.localdate()`. Contraexemplo: reexecutar apuração para 20/08 no dia seguinte, quando um vínculo já deixou de cobrir hoje. Um colaborador sem FuroDiario prévio pode ficar fora do universo. `app/escala/services/furos_diarios.py:66-94`, `app/colaboradores/queries.py:59-63`.

É anterior ao diff. Os dois novos testes congelam o relógio. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:15`.

### FILA 15 — Documentação de autoridade envelhecida

**Achado novo, ausente de x_2 e x_3.**

- O modelo FuroDiario declara `apurar` como escritor único, embora o pós-vínculo também chame a porta. `app/escala/models.py:2040-2043`, `app/colaboradores/services/pos_vinculo.py:89-93`.
- A docstring da tela declara DP/RH bloqueado, embora DP possa receber a ação. `app/colaboradores/views.py:2718-2728`, `app/colaboradores/mixins.py:363-369`.

Ambas as divergências são anteriores à junção. Import morto ou função tornada órfã pelo diff [nao verificado].

### FILA 16 — Proveniência do RED de lt2

**Achado novo da comparação de x_1 com x_5.**

O RED de lt2 informa duas falhas compatíveis com o retorno ao juiz por staff. Contra a main exibida em x_1, a autorização por ação já existe. A diferença diretamente demonstrável é a igualdade do corpo de 403, testada na linha 59. `x_5_placares.txt:8-11`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:55-68`, `app/colaboradores/views.py:2918-2920`.

O RED fornecido comprova o recorte informado. Sua execução contra a base exata de x_1 [nao verificado].

### FILA 17 — Duas leituras temporais da mesma célula

**Achado novo, ausente de x_2 e x_3.**

Contraexemplo de intercalação: a apuração lê a ata antiga, uma regeneração muda a geradora, e a carga seguinte lê a geradora nova. A decisão resultante combina marcos da primeira leitura com a régua da segunda. O `atomic` da escrita começa posteriormente. `app/escala/services/furos_diarios.py:34-39`, `app/escala/services/leitor_celula.py:497-500`, `app/ponto/portas/celula.py:346-352`, `:1892-1904`.

Uma ocorrência concorrente em produção e seu impacto persistente [nao verificado].

### Catraca das classes recorrentes

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum novo demonstrado. A carga delega ao juiz existente. `app/escala/alimentacao.py:370` |
| Segundo escritor fora da porta | Nenhum novo demonstrado. `app/escala/services/furos_diarios.py:106-108`, `app/ponto/portas/celula.py:1877` |
| Relógio fora da borda | FILA 14 |
| Derivação paralela | FILA 10, anterior à junção |
| Selo sem mordida | O selo estrutural e os novos comportamentais têm mordida informada. FILAS 12 e 16 permanecem |
| Ordem de trava | BLOQUEIA 1 e FILA 17 |
| Pouso antes do pré-requisito | Guarda RBAC presente na main fornecida. Ancestralidade dos commits [nao verificado] | [nao verificado]
| Campo com dois significados | FILA 2 |

## 8. Certidão das provas

| Recorte | Controle | RED | Mutantes |
|---|---|---|---|
| fd1 | 28 verdes | 8 falhas | M1: 8, M2: 7, M3: 6 |
| lt2 | 43 verdes | 2 falhas | M1: 2, M2: 1 |

`x_5_placares.txt:1-11`.

A inteira informa `rc=0`, hash solicitado e 20.973 testes. Não há regressão de suíte informada. Os tracebacks individuais dos mutantes, Ruff da junção e confirmação independente do hash [nao verificado]. `x_4_inteira.txt:1-5`

[truncado em 20000 de 20376 caracteres]

## 20/12 01:38 · sessao 1e2070c6d599 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar as duas sondas de leitura | onde: app/colaboradores/services/colaborador.py:160, app/chamados/models.py:1442

## Resultado da ENTRADA-DE-OBRA

| Obra | (1) Já faz? | (2) Quanto afeta? | (3) Cabe na origem? | (4) Depende de juiz em obra viva? |
|---|---|---|---|---|
| CDV-D3-SAVE-INTEGRAL | Parcialmente. Desligamento corrigido. Quatro portas ainda integrais. | Dano [nao verificado]. | Sim, na porta de gravação. Requer código. | Nenhuma dependência demonstrada. |
| VETO-ATO-HUMANO-MOSTRA-E-TRILHA | Parcialmente. Já registra assinatura humana em alguns atos. Falta registrar o veto ultrapassado. | Dano histórico [nao verificado]. | Sim, na porta de reabertura. Requer código. | Nenhuma dependência demonstrada para esse recorte. |

Fundamentos: `app/colaboradores/services/colaborador.py:126-201`, `app/colaboradores/services/desligamento.py:157-230`, `app/chamados/models.py:327-337,1227-1246,1442-1547`.

A pergunta (2) continua pendente para ambas. A abertura de obra depende da medida de dano, conforme `CLAUDE.md:233-238` e `app/docs/CORTES.md:855`.

## 1. CDV-D3-SAVE-INTEGRAL

### 1.a. O que mudou e quais rastros existem

| Porta | Código atual | Rastro |
|---|---|---|
| Vincular | Integral | Histórico de posto, omitido quando o anterior e o destino são iguais. `app/colaboradores/views.py:350,377-379` |
| Transferir | Integral | Histórico com posto de destino. `app/colaboradores/views.py:1496,1515-1529` |
| Editar | Integral | Sem antes/depois cadastral. `app/colaboradores/views.py:1428-1478` |
| Reativar | Integral | Histórico de reativação. `app/colaboradores/services/colaborador.py:184-201`, `app/colaboradores/services/desligamento.py:318-339` |
| Desligar | Campos específicos após releitura sob trava | Histórico e auditoria. `app/colaboradores/services/desligamento.py:157-185,201-205,230,260-266` |

A trava de `salvar_inteiro` protege a situação contra retorno indevido de desligado. As demais colunas continuam vindo da instância carregada anteriormente. `app/colaboradores/services/colaborador.py:55-91,152-161`.

**Rastros disponíveis:**

| Rastro | Escritor | Conteúdo útil |
|---|---|---|
| `HistoricoVinculo` | `app/colaboradores/services/historico_vinculo.py:7-27` | Colaborador, posto, motivo, destino e carimbo. |
| `LogAuditoria` | `app/core/observ.py:95-152`, `app/core/auditoria.py:8-21` | Objeto, ação, antes/depois, autor e carimbo, conforme o chamador. |
| Carimbos cadastrais | `app/colaboradores/models.py:380-381,415-426` | Criação e última atualização da linha. |
| Access log | `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/middleware.py:111-162` | Rota, método, status, duração e ator. Retenção configurada de sete dias. `app/core/management/commands/rotacionar_access_log.py:31-32,67-83` |

O `codigo_dominio` tem somente seu valor cadastral corrente. A edição integral não registra sua sucessão de valores nem o instante em que carregou a instância. `app/colaboradores/models.py:311-314`, `app/colaboradores/views.py:1356,1451-1478`.

**Conclusão do dano:** as 92 pessoas do dado fornecido representam exposição. Sobrescritas efetivas, colaboradores prejudicados e dinheiro errado exportado permanecem [nao verificado]. `app/docs/BACKLOG.md:2198`.

### 1.b. Outros escritores do mesmo cadastro

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, carimbos de permissões, termos, telefone, email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| App | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2730,2899`, `app/api/views_core.py:997,1053-1065,1234` |
| Sinais de batida e aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`, `app/config/crons.py:489` |
| Agendamento e efetivação de desligamento | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`, `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização de identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

O próprio `Colaborador.save` acrescenta os campos de onboarding a algumas gravações parciais. `app/colaboradores/models.py:415-426`.

A gravação de `codigo_dominio` e `matricula_nexti` na admissão pertence à criação de um colaborador. Para cadastro existente, o escritor encontrado é a edição integral. `app/colaboradores/views.py:1298-1334,1452-1461`.

**Pares possíveis de escritores:**

- Edição de código Domínio × vinculação, transferência ou reativação.
- Edição de cadastro × outra edição de cadastro.
- Qualquer gravação integral × os escritores parciais da tabela.
- Agendamento de desligamento × gravação integral que carregou os campos de demissão anteriormente.

A possibilidade decorre de `app/colaboradores/services/colaborador.py:84-91,126-161,184-201`. Ocorrência efetiva desses pares [nao verificado].

### 1.c. Limite do que a sonda consegue provar

Existem antes/depois declarados para:

- Isenção: `app/colaboradores/views.py:191-194`.
- Perfil: `app/core/credenciais.py:132-148`.
- Reversão de situação: `app/ponto/management/commands/reverter_situacao_afastado.py:73-80`.
- Desligamento efetivo: `app/colaboradores/services/desligamento.py:260-266`.
- Backfill de plataforma: `app/colaboradores/management/commands/backfill_plataforma_fossil.py:72-79`.

Há um defeito adicional na auditoria de plataforma da API. O valor anterior é lido depois que `gravar` já modificou a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.

A sonda abaixo conta apenas pares de rastros identificáveis e sequências de retorno registradas. As janelas de 1, 5, 30 e 60 segundos são parâmetros exploratórios. A duração da concorrência real permanece [nao verificado]. Mesmo uma sequência A→B→A pode corresponder a dois atos deliberados.

**Campos consultados:**

- `HistoricoVinculo`: `colaborador`, `tipo`, `motivo`, `posto`, `criado_em`. `app/colaboradores/models.py:565-584`.
- `LogAuditoria`: `modelo`, `objeto_id`, `acao`, `criado_em`, `valor_antes`, `valor_depois`. `app/core/models.py:296-307`.
- Chaves JSON conforme os escritores acima. Credenciais usam `colaborador_id` dentro de `valor_depois`. `app/core/credenciais.py:58-80,141-148,175-181`.

### Sonda 1 — CDV

Executar a partir de `app/`, no ambiente Django correspondente. No backend multitenant, fornecer `SONDA_SCHEMA` com o schema operacional. A escolha do backend e dos apps por tenant consta em `app/config/settings/saas.py:21-51,83-94`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):
    raise Prazo()

signal.signal(signal.SIGALRM, parar)
signal.setitimer(signal.ITIMER_REAL, 74)
logging.disable(logging.CRITICAL)

def medir():
    from django.db.models import Q
    from django.utils import timezone
    from colaboradores.models import HistoricoVinculo
    from core.models import LogAuditoria

    fim = timezone.now()
    inicio = fim - timedelta(days=90)
    atos = defaultdict(list)
    postos = defaultdict(list)
    trans = defaultdict(list)

    hv = HistoricoVinculo.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
        tipo='posto',
        motivo__in=('admissao', 'vinculo', 'desvinculo',
                    'transferencia', 'desligamento', 'reativacao'),
    ).order_by('criado_em', 'pk').values_list(
        'colaborador_id', 'criado_em', 'motivo', 'posto_id'
    )

    for cid, t, motivo, posto in hv.iterator(chunk_size=500):
        integral = motivo in ('transferencia', 'reativacao')
        atos[cid].append((t, integral))

        if motivo in ('admissao', 'vinculo',
                      'desvinculo', 'transferencia'):
            destino = None if motivo == 'desvinculo' else posto
            postos[cid].append((t, destino))

        if motivo == 'reativacao':
            trans[cid, 'situacao'].append(
                (t, 'desligado', 'ativo')
            )

    qs = LogAuditoria.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
    ).filter(
        Q(modelo='Colaborador', acao__in=(
            'fcm_token_removido', 'notificacao_negada',
            'plataforma_mudanca', 'plataforma_backfill',
            'reverter_situacao_afastado'
        )) |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='isento_ponto') |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='historico_vinculo_id') |
        Q(modelo='User', acao__in=(
            'reset_senha_adm', 'alterar_perfil_adm',
            'reset_onboarding_adm'
        ), valor_depois__has_key='colaborador_id')
    ).order_by('criado_em', 'pk').values_list(
        'modelo', 'objeto_id', 'acao', 'criado_em',
        'valor_antes', 'valor_depois'
    )

    chaves = {
        'plataforma_backfill': ('plataforma_principal', 'plataforma'),
        'reverter_situacao_afastado': ('situacao', 'situacao'),
        'alterar_perfil_adm': ('perfil', 'perfil'),
    }

    for modelo, oid, acao, t, a, b in qs.iterator(chunk_size=500):
        a = a if isinstance(a, dict) else {}
        b = b if isinstance(b, dict) else {}
        cid = b.get('colaborador_id') if modelo == 'User' else oid

        if type(cid) is not int or cid <= 0:
            continue

        duplicado = (
            modelo == 'Colaborador' and acao == 'editar'
            and 'historico_vinculo_id' in b
        )
        if not duplicado:
            atos[cid].append((t, False))

        chave = chaves.get(acao)
        if acao == 'editar':
            chave = (
                ('situacao', 'situacao') if duplicado
                else ('isento_ponto', 'isento_ponto')
            )

        if chave:
            campo, k = chave
            if k in a and k in b:
                trans[cid, campo].append((t, a[k], b[k]))

        if acao == 'plataforma_mudanca':
            # Antes imprestável: interrompe a sequência.
            trans[cid, 'plataforma_principal'].append(
                (t, None, None)
            )

    print('rastros', sum(map(len, atos.values())),
          'colaboradores', len(atos))
    print('coleta_completa', 1)

    for segundos in (1, 5, 30, 60):
        pares = integrais = 0
        ids = set()
        ids_int = set()

        for cid, eventos in atos.items():
            eventos.sort()
            esquerda = n_int = 0

            for i, (t, integral) in enumerate(eventos):
                while (
                    t - eventos[esquerda][0]
                ).total_seconds() > segundos:
                    n_int -= eventos[esquerda][1]
                    esquerda += 1

                n = i - esquerda
                n2 = n if integral else n_int
                pares += n
                integrais += n2

                if n:
                    ids.add(cid)
                if n2:
                    ids_int.add(cid)

                n_int += integral

        print('segundos', segundos,
              'pares_rastros', pares,
              'pessoas', len(ids), 'ids', sorted(ids),
              'pares_com_integral_rastreada', integrais,
              'pessoas', len(ids_int), 'ids', sorted(ids_int))

        retornos = defaultdict(int)
        pessoas = defaultdict(set)

        for cid, eventos in postos.items():
            distintos = []
            for t, destino in eventos:
                if not distintos or distintos[-1][1] != destino:
                    distintos.append((t, destino))

            for (t0, a), (t1, b), (t2, c) in zip(
                distintos, distintos[1:], distintos[2:]
            ):
                if (
                    a == c and a != b and t0 < t1 < t2
                    and (t2 - t1).total_seconds() <= segundos
                ):
                    retornos['posto'] += 1
                    pessoas['posto'].add(cid)

        for (cid, campo), eventos in trans.items():
            eventos.sort(key=lambda x: x[0])

            for (t0, a, b), (t1, c, d) in zip(
                eventos, eventos[1:]
            ):
                if None in (a, b, c, d):
                    continue
                if (
                    a != b and a == d and b == c and t0 < t1
                    and (t1 - t0).total_seconds() <= segundos
                ):
                    retornos[campo] += 1
                    pessoas[campo].add(cid)

        for campo in (
            'posto', 'isento_ponto', 'situacao',
            'perfil', 'plataforma_principal'
        ):
            print('segundos', segundos,
                  'retorno_registrado', campo,
                  retornos[campo], len(pessoas[campo]),
                  sorted(pessoas[campo]))

try:
    modulo = os.environ.setdefault(
        'DJANGO_SETTINGS_MODULE', 'config.settings.saas'
    )
    if modulo in ('config.settings.saas', 'config.settings.prod'):
        if not os.path.isdir('/app/logs'):
            raise Prazo()

    import django
    from django.conf import settings
    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction

    contexto = nullcontext()
    if hasattr(connection, 'set_schema'):
        from django_tenants.utils import schema_context
        contexto = schema_context(os.environ['SONDA_SCHEMA'])

    with contexto, transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '74000ms'")
        medir()

    print('completa', 1)
except BaseException:
    print('completa', 0, 'aviso_interrompida', 1)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
PY
```

A sequência de posto utiliza três destinos registrados, com `desvinculo` interpretado conforme o escritor que grava `posto=None`. `app/colaboradores/views.py:737-743`. A reativação usa a transição exigida pela porta. `app/colaboradores/services/colaborador.py:195-201`.

A sonda não consegue recuperar a edição cadastral silenciosa nem o eventual retorno silencioso de `codigo_dominio`. Quantidade de sobrescritas efetivas desse campo [nao verificado].

## 2. VETO-ATO-HUMANO-MOSTRA-E-TRILHA

### 2.a. O que mudou em relação ao x_2

A reabertura atual aceita `autor` e `motivo`, produz uma assinatura validada e grava `reabertura_assinada` na auditoria da transição. `app/chamados/models.py:327-337,1468-1478,1492-1493,1547`, `app/chamados/services/trilha_reabertura.py:29-42`.

O veto continua consultado somente na guarda da reabertura automática. A assinatura permite a passagem humana, porém não contém o dia e o motivo do veto ultrapassado. `app/chamados/models.py:1442-1445,1492-1498,1547`.

| Rastro humano | O que permite identificar |
|---|---|
| `estado_chamado`, via `admin`, encerrado→vivo | Transição humana. `app/chamados/models.py:143-164,231,499-503` |
| `estado_chamado`, `reabertura_assinada` | Autor e motivo da reabertura assinada. `app/chamados/models.py:327-337,1547` |
| `reabrir_por_competencia_reaberta` | Reabertura da competência que retornou sucesso. `app/chamados/services/competencia_trancada.py:51,294-301` |
| Desarquivamento | Pode ser apenas levantamento do véu. `app/chamados/views_arquivar.py:77-101`, `app/chamados/services/arquivo.py:121-138,194-212` |
| Reabertura administrativa de disputa | A nota pode existir mesmo sem transição bem-sucedida do chamado. `app/chamados/services/acoes_disputa.py:275-293` |

O usuário gravado na auditoria, isoladamente, é insuficiente para classificar uma reabertura como humana, pois o escritor também recupera o ator da requisição. `app/core/observ.py:94-102,110-127`.

### 2.b. Juiz real e temporalidade

O juiz registrado é `ponto/services/furos_vetados.py::motivo_do_veto`, em `app/core/juizes.py:310`. A porta `_veto_da_regua` o consulta em `app/chamados/models.py:1227-1246`.

| Insumo | Autoridade | Campos nos models |
|---|---|---|
| Universo e dia do chamado | `app/ponto/services/furos_vetados.py:78-85`, `app/chamados/juizes.py:90-132` | `modulo_origem`, `contexto_json`, `celula`, `colaborador`, `status_local`. `app/chamados/models.py:52,60-66` |
| Vínculo do dia | `app/escala/servico_jornada.py:15-66`, `app/escala/alimentacao.py:240-296` | `CelulaDia.colaborador`, `data`, `escala_geradora`. `app/escala/models.py:1839-1854`. `EscalaColaborador.colaborador`, `tipo_escala`, `data_inicio`, `data_fim`, `ativa`. `app/escala/models.py:1008-1013` |
| Régua degenerada | `app/escala/regua_defesa.py:16-33`, `app/escala/models.py:335-354` | Horas previstas, `intervalo_modo`, `horarios_por_dia`. `app/escala/models.py:49-55,102,202` |
| Régua suspeita | `app/escala/regua_defesa.py:552-560,597-605,639-642` | `regua_confianca`, `regua_avaliada_em`, `regua_dias_baixo`. `app/escala/models.py:1018-1021` |

**O veto de hoje aplicado ao dia antigo pode divergir do veto no momento da reabertura.** Há atualização do escore por avaliação e corroboração e existe trilha parcial das alterações da régua, sem reconstituição integral dos seus insumos históricos. `app/escala/regua_defesa.py:664-667,720-722,762-767`, `app/colaboradores/services/vinculo.py:1081-1119`.

A trilha do veto propriamente dita registra recusas. `app/chamados/models.py:1256-1289`. Portanto:

| Contagem solicitada | Resultado pelo dado fornecido |
|---|---|
| Reaberturas humanas que efetivamente ultrapassaram veto no instante do ato | [nao verificado] |
| Pessoas e dias atingidos naquele instante | [nao verificado] |
| Chamados que ficaram vivos sob aquele veto | [nao verificado] |
| Reaberturas humanas documentadas cujo dia seria vetado pela régua atual | Sonda abaixo |
| Destas, chamados ainda vivos sob veto atual | Sonda abaixo |
| Todos os chamados atualmente vivos em dia vetado | Sonda abaixo |

### Sonda 2 — VETO

A sonda chama `motivo_do_veto`, `vinculo_do_emissor` e `dia_do_fato(fortes=True)`, seguindo precisamente o caminho de leitura do vigia. `app/ponto/services/furos_vetados.py:21-47,88-114`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import Counter, defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):

[truncado em 20000 de 29095 caracteres]

## 20/12 01:34 · sessao 5e87eba556d3 · - · - · origem=Ronald (tmux)

**CDV-D3-SAVE-INTEGRAL permanece aberto.** A porta grava a instância inteira após verificar apenas a situação gravada, inclusive na reativação. O desligamento já usa escrita restrita. Dano ocorrido e quantidade de pessoas efetivamente atingidas [nao verificado]. `app/colaboradores/services/colaborador.py:84-91,152-161,184-201`, `app/colaboradores/services/desligamento.py:201,230`.

### Outros escritores no cadastro

Cada escrita abaixo pode coincidir com a janela entre a carga da instância e a gravação integral.

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, permissões, aceite dos termos, telefone/email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| Aplicativo | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2719,2729-2730,2899`; `app/api/views_core.py:997,1053-1054,1064-1065,1234` |
| Sinais de batida/aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-102,105-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`; `app/config/crons.py:489` |
| Desligamento agendado/efetivo | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`; `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

A escrita de `codigo_dominio` e `matricula_nexti` em `views.py:1331` pertence à admissão recém-criada. A edição de colaborador existente grava esses campos em `app/colaboradores/views.py:1452-1461`. O par relevante é essa edição com vincular, transferir ou reativar. `app/colaboradores/views.py:350,377,1496,1517`; `app/colaboradores/services/desligamento.py:327`.

### Rastros disponíveis

- Histórico de vínculo registra atos e alguns destinos de posto. As vinculações sem mudança textual são omitidas. `app/colaboradores/services/historico_vinculo.py:7-27`.
- Auditoria guarda `isento_ponto`, mudança de perfil, reversão da situação e backfill de plataforma com antes/depois declarados. `app/colaboradores/views.py:191-194`, `app/core/credenciais.py:141-146`, `app/ponto/management/commands/reverter_situacao_afastado.py:77-80`, `app/colaboradores/management/commands/backfill_plataforma_fossil.py:75-79`.
- Há um defeito adicional no rastro da plataforma da API. O valor anterior é lido depois de `gravar` modificar a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.
- O lançamento INSS cria ou reabre uma ausência e grava `situacao` no mesmo atomic. A auditoria da ausência não identifica inequivocamente esse escritor cadastral. `app/ponto/views.py:2548-2568`, `app/ponto/services/ausencia.py:576-577,732-740,1180-1183`.
- O access log registra ator, rota, status e duração, com retenção configurada de sete dias. `app/core/middleware.py:111-162`, `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/management/commands/rotacionar_access_log.py:31-32,67-83`.

É possível sondar proximidade entre atos registrados e retornos declarados de valor A→B→A em campos com trilhas suficientes. A janela efetiva de concorrência e a reversão silenciosa de `codigo_dominio` continuam retrospectivamente indeterminadas. `app/colaboradores/models.py:311-314,380-381`, `app/colaboradores/views.py:1451-1464`.

## 20/12 01:34 · sessao 4cd94890a646 · - · - · origem=Ronald (tmux)

**VETO-ATO-HUMANO-MOSTRA-E-TRILHA continua aberto.** Desde o anexo, a reabertura passou a aceitar assinatura explícita, que também permite ultrapassar o veto. A assinatura registra autor e motivo humano, mas o veto ultrapassado segue ausente da trilha. `app/chamados/models.py:1442-1445,1473-1478,1492-1498,1544-1558,327-337`.

O juiz real permanece `ChamadoColaborador._veto_da_regua`, que consulta o dia forte, o vínculo e a régua atual. `app/chamados/models.py:1227-1246`, `app/chamados/juizes.py:90-132`, `app/ponto/services/furos_vetados.py:21-47`.

A trilha permite contar três grupos de reaberturas comprovadamente humanas.

- Transições de encerrado para vivo com `via='admin'`. `app/chamados/models.py:143-164,231,499-503`, `app/chamados/catalogo/motor.py:24-31,88-96`.
- Reaberturas assinadas, com autor e motivo. `app/chamados/models.py:327-337,1547`, `app/chamados/services/trilha_reabertura.py:29-42`.
- Reaberturas de competência bem-sucedidas. `app/chamados/services/competencia_trancada.py:51,294-301`.

Desarquivamentos sem assinatura e reaberturas administrativas de disputa não possuem trilha que identifique inequivocamente a transição do chamado. O desarquivamento pode apenas levantar o véu, e a nota de disputa administrativa é registrada mesmo quando `ch.reabrir()` não retorna sucesso. `app/chamados/views_arquivar.py:77-101`, `app/chamados/services/arquivo.py:121-138,194-212`, `app/chamados/services/acoes_disputa.py:275-293`.

A contagem de reaberturas efetivamente vetadas no instante histórico permanece [nao verificado]. A régua muda com avaliações e ações de cadastro. Existe trilha parcial das mudanças de escore, excluindo o carimbo de avaliação, insuficiente para reconstruir integralmente todos os insumos históricos do juiz. `app/colaboradores/services/vinculo.py:1078,1081-1119`, `app/escala/regua_defesa.py:659-665,717-720,763-765`.

Encaminhei ao agente principal a sonda para contar os atos comprováveis, os dias e colaboradores vetados pela régua atual, os respectivos chamados ainda vivos e o vigia global, com os grupos ambíguos separados. Nenhuma contagem de produção foi executada [nao verificado].

## 20/12 01:34 · sessao 2473b22d93fa · - · - · origem=Ronald (tmux)

**CDV-D3-SAVE-INTEGRAL: achado confirmado.**

A cópia ainda grava integralmente na vinculação, transferência, edição e reativação. O desligamento relê sob trava e grava campos específicos. `app/colaboradores/services/colaborador.py:84-91,152-161,184-201`, `app/colaboradores/services/desligamento.py:157-185,201,230`.

As 92 pessoas registradas representam exposição. Sobrescritas efetivamente ocorridas e dinheiro errado exportado permanecem [nao verificado]. `app/docs/BACKLOG.md:2198`.

A sonda entregue ao coordenador conta proximidade entre rastros identificáveis e retornos observados de posto, perfil, situação, isenção e plataforma. Os escritores atuais não registram histórico completo do `codigo_dominio`. `app/colaboradores/views.py:1451-1478`, `app/colaboradores/models.py:311-314,565-584`, `app/core/models.py:296-307`.

- **(1) Já faz?** Parcialmente. `app/colaboradores/services/colaborador.py:126-161`.
- **(3) Cabe na origem?** Requer restringir os campos gravados na porta existente. A validação numérica aceita um código antigo válido. `app/colaboradores/views.py:1382-1384,1461`.
- **(4) Depende de juiz em obra viva?** Nenhuma dependência demonstrada. A classe LOST-UPDATE-AUSENCIA já pousou, aplicando releitura e `update_fields` em outra entidade. `app/docs/BACKLOG.md:2688`, `app/ponto/services/ausencia.py:817,1173,1981`.

## 20/12 01:32 · sessao ee7860bbed84 · ENTRADA-DE-OBRA-1112-1620 · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED e opus final confere APROVA-DIFF | onde: CLAUDE.md:46 [nao verificado]

[Relatório r.md com o diff completo e as linhas exatas alteradas](/tmp/tmp.EI09bMrdoe/r.md).

- Os dois textos foram inseridos literalmente. A LEI-AKITA conserva os 13 itens. `CLAUDE.md:46-49,259-262`
- O extrator reconheceu os quatro nomes, inclusive `CASO-DE-ORIGEM-1812-0825`. `bin/tests/claude_md_regras.ref:18-19,77-78`
- `claude_md_linhas.ref` permanece reservado à sessão. `bin/tests/test_claude_md_regras_preservadas.sh:116-138`

**Mutantes para o Code:** apagar individualmente cada bloco inserido, preservando suas referências. O RED esperado acusa a falta dos respectivos nomes. `bin/tests/test_claude_md_regras_preservadas.sh:66-73`

Suite e execução dos mutantes [nao verificado], conforme a PROVA. [nao verificado]

## 20/12 01:29 · sessao 8fc41a444958 · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: verde | proximo: inserir as duas frases pelo rito da petrea e atualizar as referencias | onde: CLAUDE.md:254 [nao verificado]

### 1. Compatibilidade com a lei viva

**Compatível, com uma ressalva de interpretação.**

- A pergunta (2) mantém o limiar de 10 colaboradores e o destino dos casos abaixo dele. A estratificação qualifica a medição. `CLAUDE.md:247-249`, `x_1_aval_estratifica.txt:1`.
- O LACO já exige medição pela função real. O novo corte reforça essa exigência, conforme também determina a LEI-AKITA 8. `CLAUDE.md:240-243`, `CLAUDE.md:29-30`.
- A MENOS-E-MAIS continua aplicável. A estratificação serve à decisão de escopo e destino por causa. `CLAUDE.md:175-180`, `app/docs/LEIS.md:124`.
- A ressalva é preservar a certificação do cálculo pela bateria de casos e pelas propriedades fixas. Usar a estratificação como certificação colidiria com a LEI-AKITA 13, a L-110 e a L-114. `CLAUDE.md:39-45`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`.
- A origem literal do corte satisfaz a L-117. `app/docs/LEIS.md:140`, `x_1_aval_estratifica.txt:1`.

A diferença de unidades já existe na cópia: colaboradores e dias na abertura, colaboradores e minutos por competência no LACO. O item (1) preserva ambas as medidas. `CLAUDE.md:247`, `CLAUDE.md:241-242`, `x_1_aval_estratifica.txt:1`.

### 2. Alcance dos avais posteriores

**Os dois avais decidiram o encerramento daquela obra.** O primeiro restringiu a investigação aos 17 FN das competências 10 e 12. O segundo destinou os 17 resíduos à lista e encerrou a obra. A regra geral do item (1) permanece vigente. `x_4_avais_posteriores.txt:1-2`, `x_1_aval_estratifica.txt:1`.

### 3. Frase exata proposta

> FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845). Em toda abertura, LACO e BO, QUANTO AFETA se responde por estratificacao, com afetados pelo rotulo do juiz real e filtro so por atributo de causa (nunca id de colab), testado no universo inteiro da comp ate falso positivo e falso negativo zerados e conferido na comp anterior sem ajuste.

Fonte — `x_1_aval_estratifica.txt:1`.

Inserir depois do trecho literal **“entrada como obra independente.”**, ao final da ENTRADA-DE-OBRA. `CLAUDE.md:254`.

### 4. Frase do CASO-DE-ORIGEM

**Cabe integralmente, sem ajuste.** O ponto de inserção continua sendo depois de:

> novo por DIFF contra o velho e PROIBIDO, e amostra nao e prova. **L-110**.

`CLAUDE.md:45`, `x_3_laudo_caso_de_origem.md:41-43`.

A ampliação do LACO por CLASSE continua dentro do item (c). A sonda do caso de origem antecede a medição de impacto e a decisão. `CLAUDE.md:212-243`, `x_2_aval_caso_de_origem.txt:1`.

### 5. Filtro que não consegue zerar

**Lacuna.** O aval exige FP e FN zerados, mas não estabelece o procedimento geral quando isso é inalcançável. Os avais posteriores resolvem somente os resíduos daquela obra. `x_1_aval_estratifica.txt:1`, `x_4_avais_posteriores.txt:1-2`.

### 6. Referências do selo

Para as duas frases acima, entram estas três linhas em `bin/tests/claude_md_regras.ref`, em ordem lexicográfica:

```text
CASO-DE-ORIGEM
FOLHA-ESTRATIFICA
FOLHA-ESTRATIFICA-1712-1845
```

Conferido pelo extrator literal de `bin/tests/test_claude_md_regras_preservadas.sh:54-56`:

```bash
_regras() {
  "$G" -oE '\bL-[0-9]{3}\b|\b[A-Z][A-Z0-9]*(-[A-Z0-9]+)+\b' "$1" | LC_ALL=C sort -u
}
```

O mesmo commit deve atualizar `claude_md_linhas.ref`, conforme `bin/tests/test_claude_md_regras_preservadas.sh:116-124`.

Resultado dos selos completos e hash Git da cópia [nao verificado].

## 20/12 01:21 · sessao f3215550911b · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar os modulos e revisar as tres familias D5 | onde: app/ponto/tests/test_porta_celula_dia.py:160

**Cura entregue nos 14 arquivos autorizados.** `python3 -m py_compile` e `git diff --check` retornaram 0. Todas as asserções preexistentes foram preservadas na comparação AST.

- [r.md — relato por teste, atos encerrados, D2 e módulos a rodar](/tmp/tmp.PVsfagVYNA/r.md) [nao verificado]
- [Diff completo da frente B](/tmp/tmp.PVsfagVYNA/frente_b.diff)

Os registros E/C das fixtures são encerrados pelo instrumento existente. Os casos que exigem commit real usam `TransactionTestCase`. Os testes concorrentes aguardam a segunda conexão antes da aquisição real das travas. (`app/chamados/tests/_ato_da_fixture.py:17-35`, `app/ponto/tests/test_o10b_editar_dia_troca.py:65-69`, `app/chamados/tests/test_e4c_f5_passivo_releitura.py:86-113`.)

### Achados D5 preservados

- Quatro POSTs de fase sujeitos à trava da matrícula anterior (`app/colaboradores/tests/test_fase_12x36_tela.py:127,168,223,263`).
- O segundo colaborador do O207 (`app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:219`).
- A abertura explícita da lavra depois de C já registrado (`app/ponto/tests/test_porta_celula_dia.py:160-178`).

### Mutantes para certificação

Restaurar os registros residuais das fixtures, inverter a ordem E/C ou recolocar o concorrente após a aquisição real das travas. Esses mutantes devem reproduzir as respectivas recusas dos grupos 1, 2 e 3. (`app/ponto/services/cadastro_futuro.py:49-67`, `app/chamados/services/passivo_validado.py:440-442`.)

Suite, RED executado e morte dos mutantes **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## 20/12 01:21 · sessao 9663b1fe8e2b · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir rito da petrea | onde: CLAUDE.md:217–254

### 1. Fidelidade aos cortes

**Conforme.**

- **Gatilho por classe:** preserva a comparação entre verificadores consecutivos da mesma obra, os trechos dos dois laudos, o rito decisório e o registro por disparo. Vale inclusive com arquivos diferentes. (x_2_aval.txt:3–6; CLAUDE.md:217–224)
- **Quarta pergunta:** preserva juiz, célula ou entrada de juiz em unificação, destino como fatia k/N da dona e aplicação às obras vivas na próxima colheita. (x_2_aval.txt:2–4; CLAUDE.md:245–254)
- **Medida de impacto:** coincide integralmente com a frase corrigida no laudo, incluindo as condições cumulativas das obras antigas e do limite de 10 colaboradores. (x_3_laudo_impacto.md:9; app/docs/CORTES.md:736; CLAUDE.md:240–243)

### 2. Integridade do diff

**Conforme.** A reversão das alterações em memória reproduziu os três hashes anteriores informados no anexo x_1 (`c0a79b69b`, `d408abd5c`, `d20145930`). O restante do texto está preservado, inclusive sua ordem.

Os SHA-256 calculados das três linhas substituídas correspondem exatamente às três retiradas da referência.

| CLAUDE.md anterior | Hash retirado (prefixo) |
|---|---|
| 217 | `b02cc17a42ef` |
| 237 | `570729b7cb09` |
| 238 | `dbc81e96618b` |

A comparação do multiconjunto completo de linhas encontrou **zero diferenças**, e a conferência dos nomes de regras encontrou zero ausências. Os três novos nomes estão registrados. (bin/tests/test_claude_md_regras_preservadas.sh:54–56,116–129; bin/tests/claude_md_regras.ref:61,115–116)

### 3. Compatibilidade

- PARADA 2 e 3, MENOS-E-MAIS e L-117 preservadas. (CLAUDE.md:175–180,189–203,224–235)
- PARADA 4, PARADA 5 e B3 continuam aplicáveis. A redução de escopo respeita expressamente os bloqueios e portões vigentes. (CLAUDE.md:243; .claude/skills/paradas-e-avais/SKILL.md:20–46)
- A skill de verificação remete ao LACO em seus próprios termos. Os bloqueios do PRINCIPIO 7b continuam soberanos. (CLAUDE.md:158–170; .claude/skills/cura-e-selos/SKILL.md:42–57)

### 4. Consumidores

| Consumidor | Conferência |
|---|---|
| Selo de preservação | Referências conferidas por hash. `bin/tests/test_claude_md_regras_preservadas.sh:122–150` |
| Selos com recortes por âncora | Âncoras preservadas. `bin/tests/test_agente_no_modelo.sh:359–369,433–440`; `bin/tests/test_lei_akita.sh:44–47`; `bin/tests/test_suite_sh.sh:22–33` |
| Hook Stop | Lê BACKLOG e RELATO. `bin/hook_stop_fila1.py:1754–1784` |
| Wrapper e disjuntor | Tratam o arquivo por conteúdo integral e caminho. `bin/codex_pergunta.sh:274–301,357–358`; `bin/disjuntor.py:3098–3105` |
| Publicação do RELATO | Mantém o arquivo integral na raspagem. `bin/relato.sh:226–246` |

Nenhuma quebra identificada nesses leitores por inspeção estática.

### Fila — 2 achados preexistentes

1. **FOLHA-ESTRATIFICA:** falta incorporar a estratificação exigida para a pergunta (2). O encerramento da medição está registrado. (app/docs/CORTES.md:743; app/docs/BACKLOG.md:2634; CLAUDE.md:247–248)
2. **CASO-DE-ORIGEM:** falta incorporar o portão do caso de origem e sua sonda no LACO, pelo corte próprio. (app/docs/CORTES.md:747; CLAUDE.md:39–44,212–243)

**Limites:** execução integral dos selos, hash do commit e cumprimento efetivo dos ritos de pouso [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 20/12 01:20 · sessao 3a01dfd705c9 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: integrar assinaturas com a frente de fixtures e certificar REDs | onde: app/escala/tests/test_vigencia_um_escritor.py:106

- [Relatório r.md com censo e mutantes K7, K8 e K9](/tmp/tmp.RwunLf3Pzm/r.md)
- [Diff completo](/tmp/tmp.RwunLf3Pzm/o50.diff)

Sintaxe dos 46 arquivos alterados aprovada pelo `py_compile`. O censo estático encontrou 35 leituras de relógio e 21 entradas na catraca de folga, sem divergências dos respectivos tetos.

Quatro arquivos da frente paralela precisam receber as assinaturas novas. As causas dos grupos 21 e 22, a suíte e a execução dos mutantes continuam [nao verificado]. [nao verificado]

## 20/12 01:04 · sessao d966294c69ac · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code executar teste, RED e M5 | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107

- **D1:** comentário corrigido conforme o significado do mapa em `app/ponto/services/fechamento_lista.py:83`. Alteração em `app/ponto/views.py:1198-1200`.
- **D2:** célula gerada pela porta real, dois vínculos cobrindo o último dia, precedência sem geradora escolhendo A e referências singular e em lote exigindo B. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107-132`.
- **D3:** asserções existentes preservadas. A janela invertida permanece fora desta volta. `app/escala/alimentacao.py:382-393`.

Sintaxe conferida com `python3 -m py_compile`, rc 0, nos dois arquivos alterados. `git diff --check` passou. Suite, RED e morte do mutante [nao verificado]. [nao verificado]

## M5

Ao omitir `celulas`, a precedência escolhe A (`app/escala/alimentacao.py:283-298`). A falha esperada é na asserção do lote em `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:132`, no teste `test_RED_lote_respeita_geradora_encerrada_com_vigencia_sobreposta`.

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`, rc 0.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -370 +370 @@
-    return {(cid, d): vinculo_do_dia(cid, d, _escs.get(cid, []), celulas=_cels) for cid, d in _pares}
+    return {(cid, d): vinculo_do_dia(cid, d, _escs.get(cid, [])) for cid, d in _pares}
```

## Diff da entrega

```diff
diff --git a/app/ponto/tests/test_vinculo_de_referencia_em_lote.py b/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
index ac872a202..c65c7120a 100644
--- a/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
+++ b/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
@@ -104,6 +104,33 @@ class VinculoDeReferenciaEmLoteTest(TestCase):
             self.assertEqual([lote[c.pk].tipo_escala.tipo_ciclo for c in (unico, troca, encerrado)],
                              ['12x36', '12x36', '12x36'])
 
+    def test_RED_lote_respeita_geradora_encerrada_com_vigencia_sobreposta(self):
+        from escala.alimentacao import (celulas_do_periodo, escalas_do_periodo,
+                                        vinculo_cobre_a_data, vinculo_do_dia, vinculos_de_referencia)
+        from ponto.services.fechamento import vinculo_de_referencia
+
+        ini, fim = JANELA_11
+        colab = self._colab(0, self.posto11)
+        # A celula nasce de B enquanto ele esta ativo. A passa a cobrir o
+        # mesmo dia depois do encerramento de B, com inicio distinto.
+        encerrado = self._vinculo(colab, self.te12, fim, fim, encerrado=True)
+        ativo = EscalaColaborador.objects.create(
+            colaborador=colab, posto=colab.posto, tipo_escala=self.te5,
+            data_inicio=ini, ativa=True, data_ancora_colaborador=ini)
+
+        celulas = celulas_do_periodo([colab.pk], ini, fim)
+        self.assertEqual(celulas[colab.pk, fim].escala_geradora_id, encerrado.pk)
+        escalas = escalas_do_periodo(colab.pk, ini, fim,
+                                     mais={c.escala_geradora_id for c in celulas.values()})
+        self.assertCountEqual([ec for ec in escalas if vinculo_cobre_a_data(ec, fim)],
+                              [ativo, encerrado])
+        # Sem o carimbo da celula, a precedencia escolheria o ativo.
+        self.assertEqual(vinculo_do_dia(colab.pk, fim, escalas, celulas={}), ativo)
+
+        singular = vinculo_de_referencia(colab.pk, ini, fim, escalas, celulas)
+        self.assertEqual(singular, encerrado)
+        self.assertEqual(vinculos_de_referencia({colab.pk: JANELA_11}), {colab.pk: encerrado})
+
     def _dupla_com_troca_posterior(self, indice):
         # A troca de 11/09 ocorre fora da competencia do corte 11, mas
         # dentro da janela default 21. O primeiro tambem tem o fim orfao.
diff --git a/app/ponto/views.py b/app/ponto/views.py
index a4968e5d8..a012f2040 100644
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1196,8 +1196,8 @@ def fechamento_mensal(request):
         pode_aprovar, n_sem_ancora = False, None
     sem_calculo = sum(1 for r in resumos if not r['fechamento'])
     # 31/07 PERF: era 1 EXISTS por colaborador dentro do laco (465 queries
-    # na J.A). O conjunto de quem TEM escala ativa ja e derivavel de _esc_lbl,
-    # montado numa query so la em cima.
+    # na J.A). _esc_lbl guarda o vinculo de referencia da competencia,
+    # e a chave falta quando nenhum dia da janela tem vinculo que responda.
     sem_escala = sum(1 for r in resumos if r['colaborador'].pk not in _esc_lbl)
     return render(request, 'ponto/fechamento.html', {
         'empresas': empresas,
```

## 20/12 01:01 · sessao 5c6f87cd8672 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | seguem vermelhos 19 grupos | producao 2 | proximo: curar contratos de preparo, fixtures e selos numa volta | onde: app/ponto/services/cadastro_futuro.py:26-38,49-87

## 1. Resultado da leitura da c9

A contagem reúne 19 grupos com falha ainda demonstrável pela leitura, incluindo um grupo com parte dos testes cuja causa foi removida na c9. Outros três grupos têm resultado indeterminado. Os dois grupos de produção correspondem a infrações estruturais dos contratos existentes de relógio e de folga lançada. Incidência efetiva em produção [nao verificado]. [nao verificado]

A execução integral na c9 e a execução na base `90bcd7bdb` estão [nao verificado]. A cópia disponibilizada não contém o histórico Git.

### Grupo 1 — Entrega exigida depois de um ato anterior

**Segue vermelho em parte. Causa predominante nas fixtures.**

O preparo exige Empresa antes de Colaborador. A cada aquisição, o registro permanece na fila de `on_commit` até terminar a transação. O `TestCase` mantém aberta uma transação que atravessa atos que, em produção, teriam commits independentes. O próprio repositório documenta essa diferença e fornece um mecanismo de encerramento de ato de fixture. (`app/ponto/services/cadastro_futuro.py:49-67`, `app/folha/export.py:650-665`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/chamados/tests/_ato_da_fixture.py:1-29`.)

**Testes que conservam a causa:** [nao verificado]

| Arquivo em `app/` | Testes do x1 | Evidência na c9 | [nao verificado]
|---|---|---|
| `chamados/tests/test_a27_recusa_com_dono.py` | `test_lote_classe_a_reverte_so_o_item_cuja_consulta_do_lote_falha` | Atendimento preparado anteriormente, linhas 220-239, 278-288 e 441-465. |
| `chamados/tests/test_bug_par_projetado.py` | `test_RED_6_lote_trava_colaborador_disputa_e_chamados_antes_da_batida`, `test_9_lote_trava_as_quatro_antes_da_batida` | Validação antecede o lote, linhas 426-434 e 776-785. |
| `chamados/tests/test_o330_plantio_nao_abre_turno.py` | Os seis testes vermelhos de `ReparoNaoAbreTurnoTest` | Criação de dois colaboradores e preparação anterior ao lote, linhas 56-88 e 125-128. |
| `colaboradores/tests/test_feriado_por_posto.py` | `test_A3_ajustar_marca_muda_PELA_PORTA_e_desfazer_nasce_pela_nova` | Atos sucessivos na mesma transação de teste, linhas 803-813. |
| `colaboradores/tests/test_vincular_folga_view.py` | `test_post_grava_calendario_e_materializa`, `test_vazio_volta_ao_padrao_do_template` | A troca de calendário precede materialização, `app/colaboradores/views.py:248-253`, `app/colaboradores/services/vinculo.py:492`. |
| `escala/tests/test_termometro_camada3.py` | `test_realocar_para_destino_pela_porta_unica` | Segundo colaborador criado antes da realocação, linhas 89-100. |
| `escala/tests/test_vigencia_um_escritor.py` | `test_a_porta_humana_RECUSA_com_mensagem` | Dois donos no ato da fixture, linhas 102-117. |
| `ponto/tests/test_declarar_dia.py` | `test_MORDE_a_folga_declarada_fecha_o_chamado_do_dia` | Preparação anterior ao declarar, linhas 161-175. A folga continua entrando por `app/ponto/services/declarar_dia.py:179-212`. |

Os onze `setUpClass` de `P1MatrizTrocaNaMeiaNoite`, `Adversariais`, `Bordas`, `EditarDiaContrato`, `FixtureDoCadastro`, `Golden`, `AtomicidadeETravas`, `FixtureDaPermuta`, `NadaSaiAntesDoCommit`, `PermutaEfetiva` e `RegrasDaLei` têm a mesma causa. A fixture compartilhada cria quatro colaboradores e depois regenera o passado, mantendo registros anteriores de C. (`app/ponto/tests/test_o10b_editar_dia_troca.py:87-93`, `app/ponto/tests/test_o10d_permuta_reciproca.py:54`, `app/colaboradores/models.py:427-438`.)

**Causa removida pela mudança da c9, resultado integral ainda [nao verificado]:**

A c9 passou a preparar E antes de C na geração inicial de período passado quando ainda não existe C registrado. (`app/ponto/portas/celula.py:1524-1526`.)

- `HistoricoVinculoTest`: os dois vermelhos.
- `PosVinculoTest`: os dois vermelhos.
- `PortaAncoraTest`: os dois vermelhos.
- `TemplateRegeneraCelulasTest`: os dois vermelhos.
- `VinculoRegeneraCelulasTest`: `test_trocar_template_pela_porta_regenera_passado`.

Essas classes utilizam a preparação compartilhada de `app/colaboradores/tests/test_vinculo_regenera_celulas.py:20-26`.

Também têm a causa original removida pela geração antecipada:

- `test_MORDE_com_data_fim_declarada_regenera` — `app/escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:36-41`.
- `test_stale_gritado_e_zerado_pos_regen` — `app/escala/tests/test_celula_dia.py:323-333`.
- Os quatro erros de `CausasParciaisComAtaTest` que passam pelo signal de vigência — `app/folha/tests/test_causas.py:474-479,601-605,799-813`.
- `test_MORDE_corrigido_o_cadastro_pela_porta_o_par_sai_da_lista` — `app/ponto/tests/test_col129_teto_vira_lista.py:184-198`.
- `test_RED_R5_competencias_10_e_11_entregues_sob_trava` — `app/ponto/tests/test_abandono_nucleo.py:55-78,128-153`. O comando já adquire E antes das consultas de entrega em `app/ponto/management/commands/marcar_abandono_provisorio.py:73-99`.

**Indeterminados dentro deste grupo:**

- Os quatro testes de `FaseMarcadaNoCalendario`. [nao verificado]
- `test_MORDE_caso_2_sem_batida_no_trecho_a_data_declarada_vale_igual`.
- Os dois testes de `FuroSemPremissaTest`. [nao verificado]
- `test_falha_apos_reescrita_desfaz_segmento_e_a_mesma_lista_pode_ser_retomada`.
- `test_ela_repassa_a_abertura_da_lavra_porque_o_uso_e_competencia_exportada`.

A existência de C anterior, o caminho da fixture e o dia utilizado na regeneração determinam se a nova preparação do gerador resolve o erro. (`app/colaboradores/tests/test_fase_12x36_tela.py:46-70`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:83-90`, `app/escala/tests/test_bug135_furo_sem_premissa.py:45-65`, `app/escala/tests/test_cura_de_fase_virada_data.py:59-73,169-198`, `app/ponto/tests/test_porta_celula_dia.py:160-178`.)

**Cura:** reproduzir as fronteiras dos atos mediante `TransactionTestCase` ou preparação de fixture com encerramento dos registros pertencentes ao próprio ato. Conservar as asserções de ordem E/C, rollback, plantio e aplicação. (`app/chamados/tests/_ato_da_fixture.py:15-29`.)

A existência de uma falha equivalente nas portas humanas de produção deste grupo está [nao verificado].

### Grupo 2 — Universo ampliado depois da trava do colaborador

**Segue vermelho. Teste/fixture.** [nao verificado]

São os 14 blocos:

- `CelulaDiaTest`: paridade, idempotência e editada/passado imutáveis.
- `ChokepointFase2Test`: os três herdados e `test_juiz_le_celula_editada`.
- `DnaContratoTest`: os três herdados, backfill, DNA congelado e vocabulário/conteúdo.
- `TripwireCelulasTest.test_feriado_relampago`.

A fixture cria dois colaboradores sem matrícula explícita. O segundo `save` registra a trava do primeiro para calcular a matrícula. A geração posterior alcança ambos e encontra universo parcialmente travado. A c9 mantém essa recusa. (`app/escala/tests/test_celula_dia.py:34-49,400-407`, `app/colaboradores/models.py:427-438`, `app/ponto/services/cadastro_futuro.py:63-67`.)

**Cura:** preparar a fixture com atos concluídos e conservar os contratos de paridade, imutabilidade, idempotência e DNA. Arquivo `app/escala/tests/test_celula_dia.py`.

### Grupo 3 — Concorrência instrumentada na fronteira antiga

**Segue vermelho. Teste que descreve a forma antiga.** [nao verificado]

Os sete testes são: [nao verificado]

- `GuardaPlantioS144ConcorrenteTest.test_RED_passivo_foto_velha_recusa_escopo_e_mesa_valida_mesmo_pk`.
- `PassivoReleituraTest.test_RED_batida_fora_do_slot_muda_a_classe_com_TS_igual`.
- `test_RED_conferencia_da_avulsa_recusa_o_grupo_sem_DATA_EM_DISPUTA`.
- `test_RED_corte_da_empresa_muda_a_competencia_com_dia_e_TS_iguais`.
- `test_RED_data_evento_muda_o_dia_com_TS_e_competencia_iguais`.
- `test_RED_marco_fixo_muda_o_TS_com_dia_e_competencia_iguais`.
- `test_RED_slot_do_contexto_muda_o_dia_e_a_competencia_sem_data_evento`.

O lote prepara E/C/D/Ch/P antes de `travar_o_ato_do_plantio`. Os testes interceptam essa segunda operação e esperam outra conexão concluir a alteração. A outra conexão encontra as linhas já travadas. Essa configuração explica os timeouts fornecidos no x1. (`app/chamados/services/passivo_validado.py:430-442`, `app/ponto/services/cadastro_futuro.py:44-87`, `app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:99-112,317-338`.)

**Cura:** posicionar o concorrente depois da fotografia inicial e antes da aquisição real, mantendo a segunda conexão, as mutações, a recusa por escopo alterado e os controles de ausência de gravação e validação posterior do mesmo PK. Os testes continuam exercitando as travas reais. (`app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:317-338`.)

A atribuição desses timeouts simplesmente à carga está [nao verificado].

## 2. Testes sem banco e fixtures quebradas [nao verificado]

| Grupo | Testes | Causa na c9 e cura | [nao verificado]
|---|---|---|
| **4 — Passivo sem banco** | Os cinco vermelhos de `DiaDoPassivoValidadoTest` | Seguem vermelhos. Dublês omitem `entregas_travadas`, `PerguntaDisputa` e a classe de exceção usada pelo `except`. Reconstituir o preparo e a exceção no ambiente AST. `app/chamados/tests/test_dia_batida_c1.py:16-30,44-90`, `app/chamados/tests/e4_apoio.py:52-77`, `app/chamados/services/passivo_validado.py:441,460,522`. |
| **5 — Plano de folgas sem banco** | L1, L2 e L3 de `EscalaNaoDescreveC5Test` | Seguem vermelhos. O teste substitui módulos de travas e `_travar_correcao`. A c9 prepara o universo coletivo na view. Reconstituir a transação simulada e os dublês de E/C. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,78-81,100`, `app/escala/views_plano_folgas.py:117-126`, `app/escala/folgas.py:440,469`. |
| **6 — Município sem banco** | `test_atomic_definir_municipio_desfaz_update`, `test_atomic_municipio_desfaz_save` | Seguem vermelhos. O dublê substitui `colaboradores.models` por módulo que contém somente `Posto`. Acrescentar Posto ao módulo preparado, preservando Colaborador. `app/ponto/tests/test_cadastro_futuro_c3.py:182-218`, `app/ponto/services/cadastro_futuro.py:20`, `app/colaboradores/services/estrutura.py:86,125`. |
| **7 — Mensal sem banco** | `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Segue vermelho. Dublê de `cadastro_futuro` omite `preparar_regeneracao`. Completar o dublê. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:372-389`, `app/escala/services/cadastro_tipo.py:312-318`. |
| **8 — Resolver hora sem banco** | Os doze vermelhos de `ResolverHoraTest` | Seguem vermelhos. Falta `colaboradores_travados` no dublê da trava. Completar preparo e registro coerentes. `app/ponto/tests/test_resolver_f1a.py:115-116`, `app/chamados/services/validacao.py:759-764`, `app/chamados/services/trava_do_colaborador.py:55`. |
| **9 — Importação de patch** | `FormaDaPortaTest.test_reparar_none_recusa_sem_escrever` | Segue vermelho. `patch` é chamado e não importado. `app/ponto/tests/test_cadastro_futuro_c5e.py:18,250`. |
| **10 — Fixture O317** | Os 17 blocos de `O317B2LavraUnicaTest`, R1 a R13 | Seguem vermelhos. Chamada de `setUpTestData` sobre fixture que fornece `setUp` de `TransactionTestCase`. Extrair preparação reutilizável entre as duas classes. `app/chamados/tests/test_o317_b1_lavra_unica.py:43-58`, `app/chamados/tests/test_o317_passivo_pela_porta.py:41-64`. |
| **11 — CPF da fixture O199** | `test_MORDE_C5_aceite_desfaz_carimbo_e_folga_se_fecho_falha` | Segue vermelho. Sufixo alfanumérico deixa dez dígitos após normalização. Usar identificador sintético numérico único. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:82,305`, `app/colaboradores/models.py:418`, `app/core/identifiers.py:39-43`. |

### Mordidas que devem permanecer

- **Grupo 4:** corte de competência, overnight, dia forte, primeira entrada exportada e distinção dry/apply. (`app/chamados/tests/test_dia_batida_c1.py:161-252,296-310,426-460`.)
- **Grupo 5:** recálculo e pauta DP, conservação do TXT e confirmação do calendário sem foto. (`app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:149-191`.)
- **Grupo 6:** falha após a escrita desfaz a alteração do município. (`app/ponto/tests/test_cadastro_futuro_c3.py:75-107,182-218`.)
- **Grupo 7:** invalidação das duas competências tocadas, preservação da vizinha e ausência de recálculo no commit. (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:383-389`.)
- **Grupo 8:** irmã correta, horários declarados, implausibilidade, rollback de resposta/nota/log, identidade dos pares, competência overnight, idempotência e batida retratada. (`app/ponto/tests/test_resolver_f1a.py:261-507`.)
- **Grupo 9:** recusa de `hoje=None` antes de classificar/escrever, com controle positivo. (`app/ponto/tests/test_cadastro_futuro_c5e.py:241-252`.)
- **Grupo 10:** lavra única, retrato, pauta, hash, vizinha, rollback, recuperação do oráculo e alterações de corte, feriado e CCT. (`app/chamados/tests/test_o317_b1_lavra_unica.py:139-646`.)
- **Grupo 11:** reversão do carimbo de aceite e da folga quando o fechamento falha. (`app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:307-317`.)

## 3. Demais vermelhos determinísticos

### Grupo 12 — Contagem de callbacks do E2

**Segue vermelho. Teste da forma anterior.** [nao verificado]

`CustoDoE2SemFalta.test_custo_do_E2_sem_falta_aberta_e_medido` espera um callback. A preparação acrescentou dois sentinelas de trava na fila usada pelo teste. (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329-335`, `app/folha/export.py:616-618`, `app/chamados/services/trava_do_colaborador.py:74-84`.)

**Contrato:** distinguir os sentinelas pelo tipo, exigir um callback funcional do E2 e conservar seu teto de quatro consultas. O custo efetivo na c9 está [nao verificado]. O agendamento mensal também precisa permanecer observável. (`app/ponto/portas/celula.py:680-697,1471-1482`.)

### Grupo 13 — Primeira consulta do gerador de fotos

**Segue vermelho. Testes da forma anterior.** [nao verificado]

- `test_materializa_e_carrega_provenance`.
- `test_sincronizar_foto_futura_trava_o_vinculo_e_grava_a_foto`.

O preparo agora consulta e trava o dono antes de travar o vínculo. A asserção da primeira consulta ficou incompatível com a ordem introduzida. (`app/escala/tests/test_gerador_folgas.py:42-68,94-102`, `app/escala/folgas.py:175-180,710-715`, `app/ponto/services/cadastro_futuro.py:39-70`.)

**Cura:** exigir E quando aplicável, C antes de EC, e EC antes da escrita da foto. Conservar as verificações de procedência, materialização e trava das células.

### Grupo 14 — Catraca do ativo

**Segue vermelho. Detector da forma anterior.**

`test_guarda_estrutural_da_arvore_sem_sitio_novo_nem_lista_velha`.

A leitura `ativa=True` permanece em `_propagar_regeneracao_template`, agora através de `qs`. O scanner reconhece a raiz do modelo e seus aliases, mas perde a raiz do queryset. (`app/escala/services/cadastro_tipo.py:340-346`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:127,278-291,350-355`.)

**Cura:** recuperar a detecção do sítio explicitando a consulta equivalente no código ou fazendo o detector acompanhar o queryset. A retirada da exceção permanece condicionada à cura real do sítio.

### Grupo 15 — Leituras de relógio acima do teto

**Segue vermelho. Produção da obra, infração estrutural.**

Abrange `CatracaDoRelogioNoInteriorTest.test_catraca_so_encolhe` e os mutantes:

- `test_a_catraca_MORDE_anotacao_sem_valor_nao_apaga`
- `test_a_catraca_MORDE_apelido_por_desempacotamento`
- `test_a_catraca_MORDE_escopo_de_comprehension_e_lambda`
- `test_a_catraca_MORDE_leitura_dentro_do_alvo`
- `test_a_catraca_MORDE_leitura_nova_com_apelido`
- `test_a_catraca_MORDE_nome_atribuido_ao_relogio`
- `test_a_catraca_MORDE_none_por_variavel`
- `test_a_catraca_MORDE_none_posicional`
- `test_a_catraca_MORDE_valor_resolvido_antes_do_alvo`
- `test_a_catraca_MORDE_value_none`
- `test_a_catraca_MORDE_walrus_none_no_argumento`
- `test_def_class_import_redefinem_o_nome`

Os mutantes exigem que o censo encontre exclusivamente o furo que cada teste introduz. Os nove excedentes reais contaminam essas comparações. (`app/ponto/tests/test_cadastro_futuro_c5e.py:601-611,629-651,695-704`.)

#### Inventário sítio a sítio

| Sítio na c9 | Classificação |
|---|---|
| `app/colaboradores/services/estrutura.py:85` — `atualizar_posto` | Leitura deslocada de `_evento_do_municipio`. |
| `app/colaboradores/services/estrutura.py:124` — `definir_municipio_posto` | Outra materialização da leitura deslocada. |
| `app/colaboradores/services/vinculo.py:887` — `encerrar_vinculo` | Leitura para preparar E/reparentamento. |
| `app/colaboradores/services/vinculo.py:1039` — `criar_trecho_retroativo` | Leitura para o novo preparo. |
| `app/colaboradores/services/vinculo.py:1053` — `corrigir_vinculo_retroativo` | Leitura para o novo preparo. |
| `app/escala/folgas.py:176` — `gerar_foto_folgas` | Leitura ligada ao preparo. |
| `app/escala/folgas.py:356` — `lancar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:438` — `alterar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:615` — `reparentar_folgas_do_colaborador` | Fallback de relógio interior. |
| `app/colaboradores/services/pos_vinculo.py:62` — `reconciliar_apos_vinculo` | Leitura já admitida, teto 1. O excedente é injetado pelo mutante. |
| `app/colaboradores/services/vinculo.py:614` — `fechar_vigencia` | Leitura introduzida pelo próprio teste mutante. |

O teto antigo de `_evento_do_municipio` permanece em `app/ponto/tests/test_cadastro_futuro_c5e.py:353`. As injeções em `fechar_vigencia` e `reconciliar_apos_vinculo` estão nas linhas 629-651 e 695-704 do mesmo arquivo. A origem histórica exata contra a base está [nao verificado].

**Portas humanas e consequências possíveis:**

- A vinculação de folgas escolhe os meses por um dia e o materializador lê novamente o relógio para preparar e relavrar. Na virada do mês, os dois recortes podem divergir. (`app/colaboradores/views.py:248-253`, `app/escala/folgas.py:176-180,299-318`.)
- O encerramento de vínculo calcula o dia do fim na tela e o serviço lê outro dia para determinar o preparo. (`app/escala/views.py:504`, `app/colaboradores/services/vinculo.py:887-889`.)
- A correção retroativa fixa o dia na borda, mas os escritores e signals podem reler durante o ato. (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:196-219,232-238`, `app/colaboradores/services/vinculo.py:1039-1055`, `app/escala/signals.py:66,112`.)

Uma manifestação concreta em produção está [nao verificado].

**Cura:** descer o mesmo `hoje` desde a borda até os escritores e leitores. Retirar os sítios desaparecidos do teto e reduzir o total na mesma volta, conforme `app/ponto/tests/test_cadastro_futuro_c5e.py:608-611`.

### Grupo 16 — Segunda seleção da folga lançada

**Segue vermelho. Produção da obra, infração estrutural.**

`CatracaFolgaLancadaUmJuizTest.test_so_encolhe` acusa dois sítios dentro de `preparar_regeneracao`, a leitura da origem e o filtro de FolgaDia manual. Ambos permanecem na c9. (`app/ponto/services/cadastro_futuro.py:26-38`, `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:86-108,139-181`.)

A consulta dimensiona a necessidade de travar E antes de C devido ao possível reparentamento. Os escritores de vínculo a alcançam em `app/colaboradores/services/vinculo.py:888-889,1040-1041,1054-1055,1189,1209`. O signal e a porta que migram a folga estão em `app/escala/signals.py:176-193` e `app/escala/folgas.py:592-626`.

**Cura:** reaproveitar a autoridade de carregamento e julgamento da folga lançada, preservando todas as candidatas, inclusive as presas em vínculos anteriores. O carregador e o predicado existentes estão em `app/ponto/precedencia.py:226-271`. Preservar a consulta coletiva, o recorte e a necessidade de E.

O x1 demonstra a violação do selo. Folga migrada incorretamente ou entrega alcançada

[truncado em 20000 de 29220 caracteres]

## 20/12 01:00 · sessao 4ae63f4e064e · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED, M4, M5 e suite | onde: app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88

## Entrega

- **D1.** Comentário com o retorno esperado pela regra e asserção dos quatro campos do diagnóstico. `app/ponto/tests/test_completude_marcos_do_dia.py:56`.
- **D2.** Abertura `E09:00` e motivo `incompleto 0<1` exigidos. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:137`.
- **D3.** Corrigidos os três textos sobre a autoridade da decisão e removido o atributo `cls.ec`. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13`, `:66`, `:118`, `:134`.
- **D4.** Dublê removido após confirmar a ausência de leitor no `handle`. `app/ponto/tests/test_dia_batida_c1.py:123`, `app/ponto/management/commands/reconciliar_fantasmas.py:157`.
- **D5.** Novo teste encerra a vigência no domingo, comprova a ausência de dono na segunda e exige que o diagnóstico de sábado termine em S16:00. `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88`.
- **D6.** Help atribui a decisão ao núcleo e à premissa. `app/ponto/management/commands/reconciliar_fantasmas.py:144`.
- **D7.** Todas as asserções anteriores preservadas. A comparação por AST confirma que a única alteração de produção é o help. `app/ponto/management/commands/reconciliar_fantasmas.py:144`.

## Prova

`python3 -m py_compile` retornou rc 0 nos cinco arquivos alterados, com cache temporário removido. `git diff --check` retornou rc 0. Os dois mutantes passaram em `git apply --check --recount --unidiff-zero`.

Resultado comportamental dos testes, morte dos mutantes e suite [nao verificado]. [nao verificado]

### M4

Retorno incondicional de ausência de escala. As novas asserções de `test_dia_normal_intervalo_ainda_exigido` e `test_RED_sitio2_S_retratada_nao_COMPLETA_o_turno` devem falhar pela ausência de `E09:00` e do motivo esperado.

`app/ponto/tests/test_completude_marcos_do_dia.py:64`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:137`.

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -75,0 +76,1 @@
+    return (False, 'sem escala no dia', 0, 0, 'sem diagnostico')
```

### M5

A próxima entrada sem dono deixa de encerrar a janela. `test_RED_proxima_abertura_em_dia_sem_dono_encerra_janela` deve falhar pela incorporação de S22:00 ao diagnóstico de sábado, com duas saídas e distância de 360 minutos do fim previsto.

`app/ponto/management/commands/reconciliar_fantasmas.py:108`, `:120`, `:136`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:98`.

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -109,1 +109,1 @@
-            return True
+            return False
```

LEI-AKITA: origem=app/ponto/management/commands/reconciliar_fantasmas.py::_completude, testemunha=escala/alimentacao.py::vinculos_dos_dias, RED=app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico

Desvio de leitura registrado. Duas janelas iniciais excederam 120 linhas, em `app/ponto/management/commands/reconciliar_fantasmas.py:1` e `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:1`.

## Diff entregue

Cinco arquivos, 29 inserções e 12 remoções na cópia.

```patch
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -144,4 +144,4 @@
     help = (
-        "Varre e reconcilia chamados turno_aberto/entrada_bloqueada fantasmas (turno "
-        "completo, morfologia OK). Dry-run por padrao; --apply escreve (auditado, idempotente)."
+        "Varre e reconcilia chamados turno_aberto/entrada_bloqueada fantasmas (nucleo indica turno "
+        "fechado e premissa do catalogo morta). Dry-run por padrao; --apply escreve (auditado, idempotente)."
     )
diff --git a/app/ponto/tests/test_completude_marcos_do_dia.py b/app/ponto/tests/test_completude_marcos_do_dia.py
--- a/app/ponto/tests/test_completude_marcos_do_dia.py
+++ b/app/ponto/tests/test_completude_marcos_do_dia.py
@@ -56,6 +56,9 @@
     def test_dia_normal_intervalo_ainda_exigido(self):
+        # Regra: segunda E09:00 e S12:00 so de almoco, sem saida final.
+        # Diagnostico: (False, 'E09:00', 1, 0, 'incompleto 0<1').
         seg = datetime.date(2026, 7, 13)
         self._b(seg, 9, 0, 'E')
         self._b(seg, 12, 0, 'S')  # so almoco: falta a saida final
         completo, marcos, esp, n, motivo = _completude(self.colab.pk, seg)
         self.assertFalse(completo)
+        self.assertEqual((marcos, esp, n, motivo), ('E09:00', 1, 0, 'incompleto 0<1'))
diff --git a/app/ponto/tests/test_dia_batida_c1.py b/app/ponto/tests/test_dia_batida_c1.py
--- a/app/ponto/tests/test_dia_batida_c1.py
+++ b/app/ponto/tests/test_dia_batida_c1.py
@@ -123,4 +123,3 @@
         ns = dict(datetime=dt, ChamadoColaborador=SimpleNamespace(objects=Query([chamado])),
                   MODULOS_ALVO=['entrada_bloqueada_turno_aberto'], VIVOS=['aberto'],
-                  EscalaColaborador=SimpleNamespace(objects=Query()),
                   PerguntaDisputa=SimpleNamespace(objects=Query()),
diff --git a/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py b/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
--- a/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
+++ b/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
@@ -10,5 +10,5 @@
-Os tres sitios e o que cada um decidia com uma batida que a apuracao nao ve:
+Os tres sitios e o efeito de uma batida que a apuracao nao ve:
   1. `ponto/utils_turno_orfao.py::detectar_bloqueio_turno_orfao` -- o gate de turno orfao >=14h, lido
      por `chamados/detector_anomalias.py:31` (motivo `orfao_14h`);
-  2. `ponto/management/commands/reconciliar_fantasmas.py::_completude` -- quem decide se um chamado de
-     turno aberto e FANTASMA (e com `--apply` morre) ou LEGITIMO (e fica);
+  2. `ponto/management/commands/reconciliar_fantasmas.py::_completude` -- diagnostico dos marcos e da
+     completude do turno, exibido na reconciliacao cuja decisao cabe ao nucleo e a premissa;
@@ -66,3 +66,3 @@
-        cls.ec = EscalaColaborador.objects.create(
+        EscalaColaborador.objects.create(
             colaborador=cls.colab, posto=cls.posto, tipo_escala=cls.te, ativa=True,
             data_inicio=datetime.date(2026, 1, 1))
@@ -117,6 +117,6 @@
     def test_RED_sitio2_S_retratada_nao_COMPLETA_o_turno(self):
-        """`_completude` decide fantasma x legitimo. Com a unica S retratada, o turno esta ABERTO.
+        """`_completude` diagnostica turno ABERTO com a unica S final retratada.
 
-        O custo de errar aqui nao e um relatorio: `reconciliar_fantasmas --apply` FECHA o chamado que
-        ele chama de fantasma. Um turno fechado por batida retratada mata um chamado legitimo.
+        O comando usa o diagnostico no detalhe da reconciliacao, inclusive na ocorrencia e na trilha
+        com `--apply`. A decisao sobre o chamado cabe ao nucleo e a premissa do catalogo.
         """
@@ -133,4 +133,5 @@
         self.assertFalse(completo,
-                         'o turno foi dado por COMPLETO pela S RETRATADA (marcos=%s motivo=%s): com '
-                         '--apply o chamado legitimo morreria como fantasma' % (marcos, motivo))
+                         'o diagnostico deu o turno por COMPLETO pela S RETRATADA '
+                         '(marcos=%s motivo=%s)' % (marcos, motivo))
         self.assertEqual(n, 0, 'a S retratada entrou na contagem de saidas do turno: %s' % marcos)
+        self.assertEqual((marcos, esp, motivo), ('E09:00', 1, 'incompleto 0<1'))
diff --git a/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py b/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
--- a/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
+++ b/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
@@ -12,4 +12,5 @@
 from chamados.models import ChamadoColaborador
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.alimentacao import vinculos_dos_dias
 from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from ponto.management.commands.reconciliar_fantasmas import _completude
@@ -84,4 +85,17 @@
         self.assertEqual(_completude(self.colab.pk, self.dia),
                          (True, 'E07:00 S16:00', 1, 1, 'ok'))
 
+    def test_RED_proxima_abertura_em_dia_sem_dono_encerra_janela(self):
+        # A vigencia termina no domingo. E13:00 de segunda abre outra
+        # janela mesmo sem dono; S22:00 pertence a esse outro turno.
+        sem_dono = self.troca + datetime.timedelta(days=1)
+        EscalaColaborador.objects.filter(colaborador=self.colab, data_inicio=self.troca).update(
+            ativa=False, data_fim=self.troca)
+        self._par(self.dia, 7, 16)
+        self._par(sem_dono, 13, 22)
+        chave = (self.colab.pk, sem_dono)
+        self.assertIsNone(vinculos_dos_dias([chave])[chave])
+        self.assertEqual(_completude(self.colab.pk, self.dia),
+                         (True, 'E07:00 S16:00', 1, 1, 'ok'))
+
     def test_RED_dia_sem_dono_com_vinculo_ativo_hoje(self):
```

## 20/12 00:58 · sessao 55fd25c84d25 · - · - · origem=Ronald (tmux)

**Três causas comprovadas nas falhas de trava.**

1. **Registro de atos anteriores retido pelo TestCase.** `ponto/services/cadastro_futuro.py:49-67` exige que Empresa esteja registrada antes do primeiro Colaborador. A fila mantém os registros até o fim da transação (`chamados/services/trava_do_colaborador.py:35-85`, `folha/export.py:599-665`). O próprio repositório documenta a diferença entre TestCase e produção sem `ATOMIC_REQUESTS` em `chamados/tests/_ato_da_fixture.py:1-29`.

   A c9 remove a causa quando a fixture gera inicialmente células passadas de um único colaborador, pois agora o gerador prepara E antes de C (`ponto/portas/celula.py:1524-1526`). Exemplos são a base compartilhada `colaboradores/tests/test_vinculo_regenera_celulas.py:21-26`, `escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:36-41`, `folha/tests/test_causas.py:601-605,799-813`, `ponto/tests/test_col129_teto_vira_lista.py:184-198`, `ponto/tests/test_abandono_nucleo.py:55-73`, `escala/tests/test_celula_dia.py:323-333`. Resultado integral dos testes [nao verificado].

   Nos demais atos que já chegam com C, a trava continua recusando. Preservar o contrato de rollback, aplicação e ordem de cada teste, usando atos reais com commit ou o padrão de encerramento do ato da fixture já documentado, sem alterar os verificadores de produção. [nao verificado]

2. **Universo crescente depois de C.** Os 14 blocos de `CelulaDiaTest`, `ChokepointFase2Test`, `DnaContratoTest` e `TripwireCelulasTest.test_feriado_relampago` seguem vermelhos por leitura. As fixtures criam múltiplos colaboradores sem matrícula explícita (`escala/tests/test_celula_dia.py:34-47,400-407`). A atribuição da matrícula registra C do maior colaborador (`colaboradores/models.py:426-438`). A preparação do gerador ainda recusa universo que mistura dono anteriormente travado com novo dono (`ponto/services/cadastro_futuro.py:64-67`). A cura acompanha a fronteira real do ato em `escala/tests/test_celula_dia.py`, preservando idempotência, DNA, paridade e o papel do vigia.

3. **Gancho concorrente na fronteira antiga.** Os sete timeouts de `PassivoReleituraTest` e `GuardaPlantioS144ConcorrenteTest` seguem vermelhos. O passivo prepara E/C/D/Ch/P antes do gancho `travar_o_ato_do_plantio` (`chamados/services/passivo_validado.py:430-442`). Os testes interceptam esse gancho e esperam o commit na segunda conexão (`chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `chamados/tests/test_e4c_f5_guarda_plantio_s144.py:99-112,317-338`). O timeout de quatro segundos decorre dessa espera circular. Os dois arquivos de teste devem interpor a alteração depois da foto e antes da primeira aquisição real, conservando mutantes de comparação, segundo PID, recusa do escopo, ausência de batida e validação posterior do mesmo PK.

Nos rastros atribuídos a esses três grupos, uma falha remanescente da mesma ordem em produção não ficou comprovada [nao verificado]. `marcar_abandono_provisorio.py:75-99` já adquire E antes de K6. `colaboradores/views.py:220-253` realiza a mudança do calendário e as fotos em atos próprios. `colaboradores/services/feriado_do_posto.py:325-374` separa atos de marca, retratação e propagação. As recusas de c5 nesses testes são compatíveis com a retenção do registro pelo TestCase.

## 20/12 00:57 · sessao 83436fd2b6ce · - · - · origem=Ronald (tmux)

### Grupos examinados

| Grupo | Situação estática na c9 | Causa |
|---|---|---|
| Catraca de relógio, incluindo todos os mutantes de `CatracaDoRelogioNoInteriorTest` | Vermelho | Nove leituras excedentes persistem. As mutações esperam exclusivamente a infração introduzida pelo teste. `ponto/tests/test_cadastro_futuro_c5e.py:601-611,629-651,695-704`. |
| Catraca da folga lançada | Vermelho | Consulta direta de `FolgaDia` para dimensionar o preparo das travas. `ponto/services/cadastro_futuro.py:26-38`. |
| Catraca do vínculo ativo | Vermelho | A leitura permanece, mas passou pelo queryset `qs`, que o censo não reconhece como alias do modelo. `escala/services/cadastro_tipo.py:340-346`, `escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:278-291,350-355`. |
| Custo E2 | Vermelho | O teste conta três callbacks como se todos fossem eventos. Dois registram travas. `chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329-335`, `folha/export.py:618`, `chamados/services/trava_do_colaborador.py:84`, `ponto/portas/celula.py:697`. |
| Guarda estrutural da lavra | Vermelho | Busca textual por `if apesar_da_lavra:`. A condição agora é ternária. `ponto/tests/test_contract_competencia_lavrada.py:123-133`, `ponto/portas/celula.py:329,337-338,520-528`. |
| Gerador de fotos, os dois testes | Vermelho | A primeira consulta agora prepara os colaboradores e antecede a trava do vínculo. `escala/tests/test_gerador_folgas.py:42-68,94-102`, `ponto/services/cadastro_futuro.py:39-70`, `escala/folgas.py:175-180,710-715`. |

### Sítios do relógio

- `colaboradores/services/estrutura.py:85,124` deslocaram e duplicaram a leitura de `_evento_do_municipio`, cujo teto antigo permanece em `ponto/tests/test_cadastro_futuro_c5e.py:353`.
- `colaboradores/services/vinculo.py:887,1039,1053` leem para o preparo de regeneração.
- `escala/folgas.py:176,356,438,615` leem para o preparo das fotos, alterações e reparentamento.
- `colaboradores/services/pos_vinculo.py:62` conserva sua leitura autorizada. A segunda leitura pertence ao mutante do selo em `ponto/tests/test_cadastro_futuro_c5e.py:695-704`.
- A leitura de `fechar_vigencia` denunciada nos mutantes também é inserida pelo próprio selo, em `ponto/tests/test_cadastro_futuro_c5e.py:629-651`.

A correção consiste em descer o dia da borda e diminuir o teto correspondente aos sítios efetivamente removidos. A atribuição histórica exata de cada leitura à base é [nao verificado].

### Contratos a conservar

- Folga lançada: recorrer ao carregador `ponto/precedencia.py:226-241` e ao predicado de folga manual `:254-271`, preservando todas as candidatas do alcance. A consulta detectada dimensiona travas, portanto um efeito funcional incorreto por essa duplicação é [nao verificado].
- Vínculo ativo: conservar a detecção da leitura ainda existente, explicitando sua raiz no modelo ou fortalecendo o reconhecimento do queryset, sem ampliar a lista de exceções.
- E2: distinguir os sentinelas e exigir exatamente um callback funcional, conservando o teto de quatro consultas do E2. Custo efetivo na c9 [nao verificado].
- Lavra: verificar o default fechado, abertura motivada e trilha, preservando a proibição adicional pós-desligamento.
- Fotos: verificar Empresa, quando aplicável, Colaborador e vínculo na ordem, além da gravação da foto, sua procedência e a trava das células antes da relavra.

As referências dos chamadores de produção, testes afetados por eventuais mudanças de assinatura e propostas de cura foram enviadas ao agente principal. Nenhum arquivo foi alterado. [nao verificado]

## 20/12 00:56 · sessao e8dfac708753 · - · - · origem=Ronald (tmux)

Dos grupos examinados, há **8 grupos com falha ainda demonstrável pela leitura da c9**, todos em testes ou fixtures. O grupo FakeDate permanece indeterminado quanto à repetição efetiva. A execução na base é [nao verificado]. [nao verificado]

| Grupo | Causa e prova | Cura |
|---|---|---|
| 5 testes `DiaDoPassivoValidadoTest` | Dublês incompletos e exceção ausente do ambiente AST (`test_dia_batida_c1.py:44-90`, `e4_apoio.py:52-77`, `passivo_validado.py:441,460,522`). | Completar preparo e classe de exceção, preservar contratos de corte, overnight, dia forte e dry/apply (`test_dia_batida_c1.py:161-252,296-310,426-460`). | [nao verificado]
| 3 testes `EscalaNaoDescreveC5Test` | Substituição dos módulos contendo as travas e `_travar_correcao` simulada na forma anterior (`test_escala_nao_descreve_c5_sem_banco.py:50,78-81,100`, `views_plano_folgas.py:117-126`, `folgas.py:440,469`). | Preservar dublês de E/C do teste-base, simular atomic da view e acompanhar preparo coletivo, mantendo asserções de pauta, TXT e edição (`test_escala_nao_descreve_c5_sem_banco.py:149-191`). | [nao verificado]
| 2 testes `C3Test` de rollback de município | Dublê redefine `colaboradores.models` somente com Posto (`test_cadastro_futuro_c3.py:187,205`, `cadastro_futuro.py:20`). | Acrescentar Posto ao módulo já preparado, mantendo rollback (`test_cadastro_futuro_c3.py:75-107,182-218`). | [nao verificado]
| `EventoDoMensalTest.test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Dublê contém só regeneração futura (`test_razao_sobra_c15n_sem_banco.py:372-382`, `cadastro_tipo.py:312-318`). | Acrescentar preparo, conservar invalidação das duas competências sem reapurar no commit (`test_razao_sobra_c15n_sem_banco.py:383-389`). | [nao verificado]
| 12 testes `ResolverHoraTest` | Dublê de trava carece de `colaboradores_travados` (`test_resolver_f1a.py:115-116`, `validacao.py:759-764`). | Completar dublês de preparo/trava mantendo corpos e asserções reais de horários, carimbo, recusa, pares, rollback, competência e idempotência (`test_resolver_f1a.py:261-505`). | [nao verificado]
| `FormaDaPortaTest.test_reparar_none_recusa_sem_escrever` | `patch` ausente nos imports (`test_cadastro_futuro_c5e.py:18,250`). | Importar `patch`; manter a recusa antes de escrever e o controle positivo (`test_cadastro_futuro_c5e.py:241-252`). |
| 17 testes `O317B2LavraUnicaTest` | Fixture mudou para `TransactionTestCase.setUp`, chamada continua procurando `setUpTestData` (`test_o317_passivo_pela_porta.py:41-64`, `test_o317_b1_lavra_unica.py:43-58`). | Compartilhar preparação em função sem decorador, usada pelas duas classes. Preservar testes de lavra única, retrato, pauta, hash, vizinha, rollback, grade, consumidor, corte, feriado e CCT (`test_o317_b1_lavra_unica.py:139-646`). | [nao verificado]
| `O199AceiteDeFolgaDecideODiaTest.test_MORDE_C5_aceite_desfaz_carimbo_e_folga_se_fecho_falha` | Sufixo alfanumérico aplicado ao CPF sintético (`test_o199_aceite_de_folga_decide_o_dia.py:82,305`), recusado por normalizador (`colaboradores/models.py:418`, `core/identifiers.py:39-43`). | Usar sufixo numérico único, preservar asserções do rollback (`test_o199_aceite_de_folga_decide_o_dia.py:307-317`). |

`C5bTest.test_feriado_salvo_entrega_date_ao_servico` usa identidade estrita de tipo (`test_cadastro_futuro_c5b.py:225-229`) e o dado c5 mostra mistura de `FakeDate` com `date`. A conversão existe na fronteira (`core/signals.py:22-37`). Se reproduzido, corrigir teste para aceitar subclasses de `date`, rejeitando `datetime` e texto, preservando comparação do conjunto e spy da conversão. Origem exata do relógio congelado e recorrência na c9 [nao verificado].

Todos os arquivos e referências completos foram enviados ao coordenador. Nenhum arquivo alterado.

## 20/12 00:55 · sessao d20d0b3b3a07 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: conferir RED comportamental e registrar pendencias | onde: app/ponto/management/commands/reconciliar_fantasmas.py:98

## 1. Leitores de `_completude`

O único leitor operacional consome `r[1]` e `r[4]` para montar `detalhe`. O booleano de completude e os contadores de saídas são consumidos pelos testes (`app/ponto/management/commands/reconciliar_fantasmas.py:190`, `app/ponto/tests/test_completude_marcos_do_dia.py:53`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132`).

O diagnóstico tem três destinos:

- Texto de legítimo ou fantasma (`app/ponto/management/commands/reconciliar_fantasmas.py:232`, `:246`).
- Conteúdo da ocorrência, gravado depois da decisão de retratar (`app/chamados/reconciliador.py:647–669`).
- Descrição e campo `detalhe` da trilha de auditoria (`app/ponto/management/commands/reconciliar_fantasmas.py:282–295`).

A decisão de escrita continua subordinada ao núcleo, à premissa do catálogo e às portas de retratação (`app/ponto/management/commands/reconciliar_fantasmas.py:226–278`).

## 2. Dono de cada dia

| Caso | Comportamento verificado |
|---|---|
| `d0` | Consulta a autoridade pelo dia solicitado (`reconciliar_fantasmas.py:77`). |
| Dia posterior a `d0` | Consulta em lote e recuperação do dono por `t.data_turno` (`reconciliar_fantasmas.py:99–113`). |
| Dia anterior a `d0` | Excluído da carga. Se encontrado posteriormente pelo laço com entrada, a ausência da chave significa abertura (`reconciliar_fantasmas.py:101–122`). |
| Turno sem data | Excluído da carga. O pareador atribui `None` quando faltam entrada e saída (`app/ponto/turnos.py:319–331`). |
| `d0` sem dono | Retorna a tupla de ausência de diagnóstico (`reconciliar_fantasmas.py:79–80`). |
| Turno posterior sem dono | Com entrada, encerra a janela como próxima abertura. Sem entrada, permite continuar somando saídas (`reconciliar_fantasmas.py:103–125`). |

A autoridade consulta a geradora da célula e aplica as regras de vigência existentes. O carregador delega cada par a `vinculo_do_dia` (`app/escala/alimentacao.py:285–298`, `:362–370`).

Alcance de turno anterior **com entrada** depois de `idx0` [nao verificado].

## 3. Decisões e efeitos

Concluído o diagnóstico normalmente, a comparação com x_7 preserva:

| Comportamento | Autoridade preservada |
|---|---|
| Legítimos | Núcleo (`reconciliar_fantasmas.py:226–234`) |
| Skip | Âncora estruturada e catálogo (`reconciliar_fantasmas.py:175–184`, `:235–241`) |
| Fantasmas | Núcleo fechado e premissa morta (`reconciliar_fantasmas.py:235–249`) |
| Recusas | Cerca da retratação e do resolver (`reconciliar_fantasmas.py:265–278`) |
| Alarme e código de saída | `fant` e `--alarme`, com `SystemExit(2)` (`reconciliar_fantasmas.py:309–313`) |

O cron está configurado com `--alarme` a cada quinze minutos (`app/config/crons.py:427`). A ausência de regressões comportamentais em dados reais e o eventual efeito de exceções nas novas consultas [nao verificado].

## 4. Testes existentes [nao verificado]

**C4 preserva sua prova.** O dublê anterior devolvia uma consulta vazia, cujo `first()` retornava `None`. O diagnóstico real já ficava fora daquele ensaio. O novo dublê mantém as asserções de classificação pelo núcleo e de ausência de retratação (`app/ponto/tests/dia_batida_c1_apoio.py:85`, `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:64–69`, `:97–116`, x_7).

Os testes de sábado reduzido e madrugada preservam as asserções positivas. Os dois testes negativos apresentam a lacuna descrita na fila 2 (`app/ponto/tests/test_completude_marcos_do_dia.py:50–93`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–136`).

## 5. RED e mutantes

| Ensaio | Veredito por inspeção |
|---|---|
| M1 | Quatro falhas coerentes. O fim de hoje, 22h, fica a 360 minutos da saída histórica às 16h. Também dá dono ao dia originalmente sem vínculo (`test_reconciliar_fantasmas_vinculo_do_dia.py:72–114`, x_4_placar.txt:3). |
| M2 | Falha específica esperada. E13:00 é interpretada pelos marcos antigos como volta do intervalo, incorporando S22:00 ao diagnóstico (`test_reconciliar_fantasmas_vinculo_do_dia.py:78–85`, x_4_placar.txt:4). |
| M3 | Falha específica esperada. O dia sem dono passa a apresentar E13:00 S22:00 com motivo `ok` (`test_reconciliar_fantasmas_vinculo_do_dia.py:87–94`, x_4_placar.txt:5). |
| RED | A falha do dry-run e as três falhas estruturais são coerentes com a base antiga. Os 15 errors comprometem a leitura do RED comportamental completo (x_4_placar.txt:2). |

O placar confirma os nomes dos testes mortos. As mensagens efetivas das asserções e os tracebacks [nao verificado]. [nao verificado]

## 6. Achados

### FILA 1 — Derivação histórica residual

O pareamento continua usando os marcos fixos de `d0` em todo o histórico, antes de consultar os donos posteriores (`reconciliar_fantasmas.py:95–101`).

**Contraexemplo dedutível:** vínculo antigo 19h–07h, intervalo 03h–04h. Batidas E19:00 S01:00. No dia seguinte, vínculo novo 05h–09h e batidas E05:00 S09:00. O pareador pode ancorar o segundo par em `d0`, fazendo `_abre` interpretar E05:00 pelos marcos antigos e incorporar S09:00 ao diagnóstico (`app/ponto/turnos.py:298–317`, `:1279–1288`, `reconciliar_fantasmas.py:98–125`).

A limitação atinge o diagnóstico. Sua execução com essa fixture e ocorrência em produção [nao verificado].

### FILA 2 — Asserções negativas perderam não-vacuidade

O teste de dia normal aceita qualquer retorno falso. O teste O247 aceita `False` e zero saídas. Ambos agora aceitam também a tupla de ausência de escala (`app/ponto/tests/test_completude_marcos_do_dia.py:56–61`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–136`).

**Contraexemplo:** devolver indevidamente `(False, 'sem escala no dia', 0, 0, 'sem diagnostico')` para 13/07/2026 satisfaz as duas asserções sem exercitar o pareamento (`reconciliar_fantasmas.py:80`).

### FILA 3 — Ausência de dono posterior sem selo específico

Os quatro casos novos exercitam troca de vínculo, ausência de dono em `d0` e dry-run. A abertura posterior sem dono permanece sem caso específico nessa bateria (`test_reconciliar_fantasmas_vinculo_do_dia.py:72–117`).

**Contraexemplo:** E07:00 S16:00 em `d0`, seguidas de E13:00 S22:00 num dia sem dono. Alterar o retorno de `_abre` para `False` diante da ausência de vínculo incorporaria S22:00 indevidamente (`reconciliar_fantasmas.py:108–125`). Morte desse mutante na suíte completa [nao verificado]. [nao verificado]

### FILA 4 — RED contaminado pela assinatura

A base recebe cinco argumentos. Os testes novos passam dois. O dublê C4 também deixou de fornecer `EscalaColaborador` (`x_7_delta.patch`, hunks de `_completude` e C4). [nao verificado]

**Contraexemplo:** restaurar somente a assinatura antiga já provoca incompatibilidade nas chamadas diretas, independentemente da correção do dono do dia (`test_reconciliar_fantasmas_vinculo_do_dia.py:75`). A causa efetiva dos 15 errors [nao verificado].

### FILA 5 — Órfãos

- O dublê `EscalaColaborador` ficou obsoleto no teste de saída antecipada (`app/ponto/tests/test_dia_batida_c1.py:125`).
- O247 ainda declara que `_completude` decide fantasma versus legítimo, inclusive na mensagem da asserção (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13`, `:118–135`).
- O atributo `cls.ec` perdeu seu leitor no O247. A criação do vínculo continua necessária à fixture (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66`, `:132`).
- O help ainda associa reconciliação a morfologia OK. Um par fechado a 360 minutos do fim pode ser retratado legitimamente pelo núcleo (`reconciliar_fantasmas.py:145–146`, `app/ponto/tests/test_reconciliar_fantasmas.py:111–119`).

## 7. Classes de reprovação

- **Segundo juiz:** autoridade de vínculo preservada (`app/core/juizes.py:1339`, `app/escala/alimentacao.py:370`).
- **Relógio fora da borda:** fixture nova congelada e consultas parametrizadas pelas datas dos turnos (`test_reconciliar_fantasmas_vinculo_do_dia.py:20`, `reconciliar_fantasmas.py:77–113`).
- **Derivação paralela:** fila 1.
- **Selo sem mordida:** filas 2–4.
- **Órfão:** fila 5.

A volta informa 20.948 testes, zero vermelhos, zero fora da catraca e Ruff zero para o hash indicado (x_5_volta.txt:1). Certificação independente do hash e da execução [nao verificado]. [nao verificado]

**Conclusão:** nenhum bloqueio demonstrado pelos insumos disponíveis. Alteração de dinheiro, competência exportada ou corrupção silenciosa de dados em produção [nao verificado].

A verificação foi somente em leitura. Duas janelas iniciais excederam o limite solicitado de aproximadamente 120 linhas (`reconciliar_fantasmas.py:1–143`, `test_dia_batida_reconciliacao_c4.py:1–133`).

## 20/12 00:55 · sessao e5b8a25cfe1c · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: fechar lacunas do selo e atualizar significado do contador | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:65

## 1. Paridade entre lote e singular

**Confere para janelas válidas, sobre o mesmo estado do banco.** Ambos procuram o último dia que recebe resposta de `vinculo_do_dia`. (`app/escala/alimentacao.py:382-393`, `app/ponto/services/fechamento.py:144-151`)

Os conjuntos carregados podem diferir. O singular recebe candidatos da janela individual, enquanto o lote carrega o envelope das datas pedidas. Entretanto, ambos incluem as geradoras das células consultadas e delegam a decisão diária à mesma autoridade. (`app/ponto/services/fechamento.py:891-895`, `app/escala/alimentacao.py:365-370`)

| Caso | Resposta |
|---|---|
| Janela futura | A vigência declarada pode fornecer referência, mesmo sem célula. `app/escala/alimentacao.py:222-224` |
| Vínculo iniciado depois da janela | Não responde. `app/escala/alimentacao.py:294-298` |
| Célula sem geradora | Aplica a precedência da vigência. `app/escala/alimentacao.py:283-299` |
| Geradora fora da vigência | Dia órfão, prossegue para o anterior. `app/escala/alimentacao.py:294-296` |
| Colaborador sem empresa | O modelo exige empresa. A função de janela aceita `None` e usa corte 21. `app/colaboradores/models.py:321`, `app/ponto/janelas.py:48-69` |

Existência de colaboradores sem empresa em produção [nao verificado].

## 2. Leitores e significado

- Página inicial e lotes compartilham `montar_resumos`. (`app/ponto/views.py:1106`, `:1174`)
- A coluna lê o vínculo inteiro, seu tipo e a data de início. O contador lê a ausência da chave no mesmo mapa. (`app/templates/ponto/_fech_linha.html:38-43`, `app/ponto/views.py:1201`)
- O ranking usa o ciclo da referência para selecionar fechamentos mensais, incluindo todas as HE de cada fechamento selecionado. (`app/folha/services/ranking_he.py:129-161`, `app/api/views_mensageria.py:1657`)

**FILA 1 — Significado do contador desatualizado.** O comentário ainda descreve escala ativa. Exemplo: hoje é 05/10, competência de 21/09 a 20/10, único vínculo começa em 15/10. O contador deixa de contar essa pessoa como sem escala, pois existe referência na janela. A decisão D2 autoriza esse comportamento, mas o texto da interface permanece ambíguo sobre a data considerada. (`app/ponto/views.py:1199-1201`, `app/templates/ponto/fechamento.html:79`, `app/escala/alimentacao.py:382`)

## 3. Efeitos colaterais

| Área | Verificação |
|---|---|
| Prontidão e ordenação | Preservadas as escalas históricas, a chamada à prontidão e a chave de ordenação. `app/ponto/services/fechamento_lista.py:66-69`, `:98-99`, `:140-143` |
| Tique e TXT | Preservada a chamada a `classificar_export`. `app/ponto/services/fechamento_lista.py:87-92` |
| Travas | Continuam provenientes do veredito. `app/ponto/services/fechamento_lista.py:111-117` |
| Rescisão | Mesmo fim da janela por empresa e mesmo predicado. `app/ponto/services/fechamento_lista.py:77-79`, `:122`, `app/folha/export.py:54-60` |
| Gravado | Os novos consumidores leem os registros e constroem resultados em memória. `app/ponto/services/fechamento_lista.py:118-144`, `app/folha/services/ranking_he.py:145-171` |
| Carimbo do ranking | Pode mudar como consequência do recorte. Continua consultando as empresas das linhas selecionadas. `app/folha/services/ranking_he.py:77-91`, `:142`, `:164` |

Alterações efetivas em dados de competências exportadas [nao verificado].

## 4. Custo do lote

Para 600 colaboradores e janelas de 31 dias, no pior caso:

| Operação | Pares | Consultas |
|---|---:|---:|
| Último dia | 600 | Até 3 |
| Janela inteira dos pendentes | 18.600 | Até 3 |
| Total | **19.200** | **Até 6** |

Os 600 últimos dias podem ser julgados duas vezes. (`app/escala/alimentacao.py:362-393`, `:150-161`, `:75-79`)

- Lista em Todas, até **8 consultas**, incluindo a carga inicial dos colaboradores e escalas históricas. (`app/ponto/services/fechamento_lista.py:66-83`)
- Ranking com ciclo, até **7 consultas** antes do carimbo e dos filtros opcionais. (`app/folha/services/ranking_he.py:111-142`)
- Cortes diferentes podem ampliar a janela de carga para 57 dias, potencialmente materializando 34.200 células na segunda etapa. (`app/ponto/janelas.py:23-32`, `:63`, `app/escala/alimentacao.py:366-369`)
- `tipo_escala` é carregado nas duas consultas de candidatos. (`app/escala/alimentacao.py:154`, `:160`)

Tempo e memória efetivos na frota [nao verificado].

## 5. RED e mutantes

As mortes registradas em `x_4_placar.txt:2-6` são coerentes com as seguintes asserções:

| Mutante | Mordida esperada |
|---|---|
| M1 | Mapa recebe vínculo posterior e inclui quem deveria estar ausente. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:136`, `:148` |
| M2 | IDs dos integrantes do ranking ficam invertidos. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:171` |
| M3 | Vínculo encerrado antes do fim desaparece da referência. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:85-94` |
| M4 | Escolhe o 5x2 anterior ao 12x36 esperado. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81-94` |

O RED apresenta as falhas comportamentais previstas e um erro no teste do carregador. A causa exata do erro e as asserções efetivamente atingidas em cada execução [nao verificado]. [nao verificado]

A guarda estrutural foi fortalecida pela transferência dos dois leitores para `CURADOS`, mantendo a exigência de chamada à autoridade e a proibição da leitura por `ativa=True`. (`app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44-45`, `:348-372`)

**FILA 2 — Lacuna no selo da alimentação.** Os vínculos dos novos testes têm vigências sucessivas e geradoras concordantes com essas vigências. Contraexemplo para ampliar o selo: dois vínculos sobrepostos, A ativo e B encerrado com vigência cobrindo o último dia. A célula nomeia B. A resposta precisa ser B, embora a precedência sem geradora escolha A. A bateria nova não discrimina essas respostas. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:51-104`, `app/escala/alimentacao.py:283-299`)

A volta fornecida registra 20.948 testes, zero vermelhos e zero fora da catraca. (`x_5_volta.txt:1`) [nao verificado]

## 6. Classes de reprovação

- **Segundo juiz:** a decisão diária permanece centralizada. (`app/escala/alimentacao.py:370`)
- **Derivação paralela:** existem duas implementações da busca pelo último dia respondido, conforme D1. (`app/ponto/services/fechamento.py:145-151`, `app/escala/alimentacao.py:382-393`)
- **Campo com dois significados:** a documentação desatualizada do contador está na FILA 1. (`app/ponto/views.py:1199-1201`)
- **Selo sem mordida:** os quatro mutantes têm asserções discriminantes. A lacuna adicional está na FILA 2. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:94`, `:136`, `:148`, `:171`)
- **Órfão:** ausência de referência exclui a chave do mapa e o colaborador do ranking filtrado por ciclo. (`app/ponto/services/fechamento_lista.py:83`, `app/folha/services/ranking_he.py:140-142`)

**FILA 3 — Divergência em janela invertida.** Se `ini=21/10`, `fim=20/10` e houver vínculo cobrindo 20/10, o lote devolve esse vínculo e o singular devolve `None`. Os dois consumidores constroem janelas válidas pelo calendário oficial, portanto o contraexemplo fica fora de seus caminhos normais. (`app/escala/alimentacao.py:382-383`, `app/ponto/services/fechamento.py:145-151`, `app/ponto/janelas.py:23-32`)

Nenhum bloqueio demonstrado pelos contraexemplos acima. Incidência em produção e identidade Git da cópia [nao verificado].



## 20/12 00:54 · sessao 901797dc6538 · O38 · construtor · origem=Code

RESUMO: achado 4 | proximo: Code executar RED-CERTO e inteira | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:163

**Entrega:** [r.md](/tmp/tmp.GqZ7s7tPvN/r.md) · [Diff completo da cura](/tmp/tmp.GqZ7s7tPvN/cura.patch)

- **D1:** completado o dublê de batida conforme o contrato do escritor, que sempre devolve `tipo` e `timestamp` quando retorna uma batida. (`app/ponto/registro_batida.py:185-230`, `app/chamados/tests/test_bug_par_sem_banco.py:227`)
- **D2:** a reprodução isolada revelou um `ImportError` no ambiente simulado e, após suprir essa dependência, o `AttributeError` de `tipo`. Ambos corrigidos na fixture. A guarda continuou barrando setembro antes da batida. (`app/chamados/tests/test_e4_backfill_porta_c3.py:459`, `:555`, `:742`)
- **D3:** a guarda identificada foi a disputa fechada. A regra C7 já existia antes da dz1. A âncora agora nasce em disputa própria. (`app/chamados/services/disputa_emissao.py:1930`, `app/chamados/models.py:2137`, `app/chamados/tests/test_validar_diz_o_desfecho.py:174`)
- **D4:** o modal agora apresenta a proposta mesmo sem disputa, conservando a permissão e o formulário existentes. (`app/templates/chamados/partials/modal_fio.html:125`)
- **D5–D6:** censo registrado no relatório. Asserções originais preservadas e duas verificações acrescentadas. (`app/chamados/tests/test_validar_diz_o_desfecho.py:175`, `:262`)

**Mutante M7**, que restaura a dependência indevida da disputa. O RED correspondente é `test_RED_modal_aplica_declaracao_pela_porta_do_detalhe`, em `app/chamados/tests/test_validar_diz_o_desfecho.py:260`.

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -125 +125 @@
-  {% if chamado.propostas_texto and pode_agir_map|get_dict:chamado.pk %}
+  {% if chamado.disputa_obj and chamado.propostas_texto and pode_agir_map|get_dict:chamado.pk %}
```

`py_compile` e `git diff --check` retornaram rc 0. M1–M6 aplicam na base e na árvore da cura. M7 também aplica na árvore da cura. Os respectivos sítios estão no [relatório](/tmp/tmp.GqZ7s7tPvN/r.md).

Suíte, REDs completos e morte dos mutantes **[nao verificado]**. [nao verificado]

## 20/12 00:54 · sessao 4c6a2ad31674 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: verde | proximo: Code medir os callbacks no recorte e certificar os REDs | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:310

## D1 — Contagem de callbacks

Todos os seis cenários têm **+1 registro previsto por leitura**. A sessão fará a medição no recorte.

| Cenário | Antes | Depois | Justificativa |
|---|---:|---:|---|
| Sem pergunta | 1 | 2 | Uma entrada, mesmo sem pergunta. |
| 3 perguntas | 1 | 2 | Uma chamada para as três perguntas. |
| 1 furo fecha | 4 | 5 | A saída preparatória precede `_oc0`. |
| 3 furos fecham | 4 | 5 | Uma entrada, três fechamentos. |
| 1 furo fica | 3 | 4 | Uma entrada, chamado permanece vivo. |
| 3 furos ficam | 4 | 5 | Uma entrada, uma varredura dos três chamados. |

Justificativas registradas ao lado dos números em `app/ponto/tests/test_selo_chokepoint_escrita.py:310`.

- Cada inserção passa pelo receiver em `app/ponto/signals.py:254`.
- O segundo chamador de produção executa dentro de outro callback, que permanece na fila do `TestCase`. `app/chamados/signals.py:398`.
- O registro novo é incondicional. Seu custo após commit inclui atomic próprio, trava do colaborador, consulta das órfãs e eventual retratação. `app/chamados/reconciliador.py:1960`, `:1973`.
- A trava antecipada podia barrar o mensal por `ordem_travas`. `app/ponto/services/fechamento.py:1120`.

O cenário da órfã de intervalo também recebe o registro adicional, mas possui somente o teto SQL de 32 consultas. `app/ponto/tests/test_selo_chokepoint_escrita.py:296`, `:410`.

A comparação de callbacks continua exata, por `assertEqual`. `app/ponto/tests/test_selo_chokepoint_escrita.py:351`.

## D2 — Tetos SQL

`TETOS` integralmente preservado. `app/ponto/tests/test_selo_chokepoint_escrita.py:73`.

## D3 — Transação simulada do OS6

Escolhida a semântica de registro sem execução, equivalente ao recorte do `TestCase`. A fila descarta registros feitos dentro de um atomic simulado que sofre rollback. `app/ponto/tests/test_os6_turno_aberto_saida.py:139`, `:145`, `:157`, `:168`.

O selo continua executando o reconciliador real extraído da produção e verificando religação, carimbo, fechamento e baixa do outbox. A execução pós-commit e a corrida pertencem aos testes da or6. `app/ponto/tests/test_os6_turno_aberto_saida.py:360`, `:379`, `:688`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470`, `:518`, `:607`.

As duas asserções de zero exceções permanecem intactas. `app/ponto/tests/test_os6_turno_aberto_saida.py:673`, `:674`.

## D4 — Censo dos demais testes [nao verificado]

| Arquivo e linha | Resultado da leitura |
|---|---|
| `app/chamados/tests/test_e4b_c4_orm.py:99`, `:115` | Conta callbacks da batida, comparando lote e avulso. Ambos recebem +1. |
| `app/ponto/tests/test_juiz_unico_eventos.py:835`, `:846` | Conta callbacks do mensal. O simulador chama somente os receivers do núcleo e do cartório. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:132` | Reconciliador substituído por `Mock`. |
| `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:47`, `:318` | Inserção simulada sem receivers. Contagem específica da regeneração. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:263` | Extrai somente o consumidor do outbox. |
| `app/chamados/tests/test_os6_relogio_memoria.py:587` | Extrai funções de retratação diferentes da função alterada na or6. |

Nenhuma alteração adicional indicada por essa leitura. Execução **[nao verificado]**.

## D5 — Produção

O diff contém exclusivamente os dois arquivos autorizados. Nenhum defeito adicional demonstrado nos caminhos examinados. Comportamento em execução **[nao verificado]**.

## RED-CERTO — Mutante

Duplicar o registro deve derrubar os seis cenários com contagem exata. Por exemplo, o cenário sem pergunta passa a registrar três callbacks, diante dos dois esperados. `app/ponto/tests/test_selo_chokepoint_escrita.py:311`, `:351`, `:386`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1973 +1973,2 @@
     transaction.on_commit(_retratar_apos_commit)
+    transaction.on_commit(_retratar_apos_commit)
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`. A morte do mutante e o RED por ausência do registro ficam para certificação pelo Code. **[nao verificado]**.

## Validação

- `py_compile` executado pelo entry point `__main__`, interceptando a escrita de bytecode em memória. Dois arquivos compilados com sucesso.
- `git diff --check` passou. [nao verificado]
- Suite, REDs e opus final **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_selo_chokepoint_escrita.py:310, testemunha=connection.run_on_commit, RED=app/ponto/tests/test_selo_chokepoint_escrita.py:351, quem-mais-le=app/ponto/signals.py:254 e app/chamados/signals.py:402, juizes novos=0, padrao=juiz unico.

_5344 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
