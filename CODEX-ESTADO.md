# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 00:46** · publicado em **30/12/2026 00:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 00:46 · sessao 18cf84070204 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | proximo: aprovar o contrato do arquivo e a cura das portas de emissão | onde: app/chamados/models.py:1068

**AVISO AO RONALD — CENTRAL-DE-ACAO-LISTA-F5 — contrato da fatia 4**

## 1. O que hoje cala o dia de mês trancado

| Peça | O que acontece hoje | Aproveitamento para o arquivo mensal |
|---|---|---|
| Tranca | `trancar_periodo` grava um `PeriodoFechado` por empresa e competência. | **Não serve.** O arquivo precisa de estado independente. `app/ponto/services/fechamento.py:1785` |
| Disparo | Mede os chamados e encerra os alcançados. Acima de 100 ações, dispara processo próprio. | **Serve com mudança.** O encerramento precisa de proteção permanente contra novas emissões. `app/chamados/services/competencia_trancada.py:44`, `:305` |
| Competência do chamado | Escolhe o fato mais recente, incluindo ausência e perguntas vivas. | **Serve como está.** `app/chamados/juizes.py:2678` |
| Exceções | Preserva cadastro, rescisão, resgatados e chamados com pergunta viva fora do alcance. | **Serve com mudança.** O resgate deve considerar a data do arquivamento. `app/chamados/services/competencia_trancada.py:112`, `:160` |
| Pergunta | C20 consulta a tranca e os toques humanos posteriores. C6 declara a pergunta morta por leitura. | **Serve com mudança.** Acrescentar o arquivo ao silêncio da pergunta. `app/chamados/juizes.py:1153`, `:1632` |
| Chamado | Encerra com via própria, nota, trilha e cartório calado. | **Serve com mudança.** Acrescentar via própria do arquivo mensal. `app/chamados/services/competencia_trancada.py:204` |
| Disputa | Fecha quando o juiz permite, conferindo novamente sob trava. | **Serve com mudança.** A autorização precisa reconhecer o arquivo mensal. `app/chamados/services/competencia_trancada.py:221` |
| Colaborador | O atendimento e o aplicativo consultam as perguntas consideradas vivas pelo C6. | **Serve como está quanto à consulta.** Receberá o novo alcance pelo mesmo juiz. `app/chamados/services/pergunta_no_app.py:49`, `app/chamados/views.py:666`, `app/api/views.py:2504` |
| Resgate | A porta devolve o chamado, escreve a trilha e permite ressuscitar perguntas. | **Serve com mudança.** Reconhecer o arquivo mensal e respeitar o alcance individual. `app/chamados/views_arquivar.py:60` |

O comando antigo `arquivar_competencia_encerrada` silencia chamados individualmente, por prazo longo. Ele não estabelece uma guarda permanente de emissão por competência. `app/chamados/management/commands/arquivar_competencia_encerrada.py:100`, `:269`

## 2. Onde guardar o mês arquivado

| Opção | Avaliação |
|---|---|
| Campo em `PeriodoFechado` | Inadequada. A existência da linha, com `reaberto_em` nulo, já significa tranca financeira para os leitores. `app/ponto/services/fechamento.py:1849` |
| Tabela própria em `chamados` | **Escolhida.** Permite arquivar inclusive competências que nunca tiveram tranca. A referência atual da tranca fica em `app/ponto/models.py:961`. |

**Migration proposta**

- Criar `CompetenciaArquivada`, com empresa, mês, ano, autor e instante do arquivamento, autor e instante da devolução.
- Unicidade por empresa, mês e ano, com trilha também dos ciclos anteriores.
- Acrescentar uma via de encerramento específica ao catálogo de chamados.
- Migration inicialmente vazia quanto aos arquivos mensais. Nenhuma competência será arquivada automaticamente.

Fundamento para o desenho e os campos de referência — `app/ponto/models.py:967`, `app/chamados/catalogo/motor.py:92`, `app/core/models.py:349`.

**Escritor único proposto:** serviço de arquivo mensal, chamado pelos botões Arquivar e Devolver e responsável pelas exceções individuais. O serviço reutiliza as portas de estado existentes. `app/chamados/models.py:1468`, `:1848`, `app/chamados/services/arquivo.py:141`, `:177`.

As regras (b) e (e) exigem independência. Reabrir a tranca hoje transforma fechamentos aprovados em abertos e retira os respectivos carimbos de aprovação. Devolver o arquivo deve afetar somente o atendimento. `app/ponto/services/fechamento.py:1817`, `:1835`.

## 3. Quem mais lê

### Censo dos leitores de atendimento

| Leitor | O que deverá perguntar |
|---|---|
| Central, lista detalhada e contagens | A fila efetiva, pela fonte existente. `app/chamados/services/painel.py:135`, `:158`, `:230` |
| Classificação Validar, Cobrar e Decidir | A mesma partição, considerando o arquivo mensal. `app/chamados/services/verbos.py:30`, `app/chamados/services/raiox.py:72` |
| Resolver, tarefa e ação do dia | Se ainda existe pergunta ou chamado acionável naquele dia. `app/chamados/services/resolver.py:44`, `app/chamados/services/resolver_caso.py:386`, `app/chamados/services/tarefa_do_dia.py:551` |
| Atendimento e avisos do colaborador | C6 com o silêncio do arquivo. `app/chamados/views.py:650`, `:691`, `app/chamados/services/aviso_pendencia.py:7` |
| Aplicativo de batida | A projeção do aplicativo e suas perguntas pendentes. `app/api/views.py:334`, `:2485`, `app/api/views_core.py:315` |
| Calendário e ficha individual | Separar o acervo financeiro da existência de tarefa de atendimento. `app/colaboradores/services/calendario.py:233`, `:321`, `app/colaboradores/services/ficha.py:154` |
| Conversa | As perguntas vivas continuam no atendimento e as anteriores permanecem consultáveis. `app/chamados/services/fio.py:440`, `:1001`, `:2822` |
| Recebimento de resposta pelo colaborador | Reconsultar C6 sob trava antes de aceitar a resposta. `app/chamados/services/disputa_emissao.py:1688`, `app/chamados/views.py:1418`, `app/api/views.py:2628` |
| Cobrança individual e coletiva | A existência de pendência acionável no momento da cobrança. `app/chamados/services/cobranca.py:45`, `:140`, `app/chamados/views_cobrar.py:150` |
| Cobrar este dia | O toque humano libera exclusivamente o dia solicitado. **Pode provocar emissão.** `app/chamados/services/cobrar_dia.py:16`, `:45` |
| Validar em lote, prévia e proposta | Excluir perguntas arquivadas da fila de validação. `app/chamados/services/validacao.py:437`, `:1470`, `app/chamados/views_cobrar.py:398`, `:477` |
| Barra superior e placar lavrado | A mesma partição da Central, atualizada depois de arquivar e devolver. `app/core/context_processors.py:96`, `:156`, `:193`, `app/core/management/commands/lavrar_badge_navbar.py:63`, `:91` |
| Gestão de campo, painel operacional e emergências | A fila efetiva. `app/core/views_gestao_campo.py:175`, `app/core/services/painel_op.py:110`, `app/core/views.py:212`, `:1190` |
| API de mensageria, indicadores e SLA | A fila efetiva. `app/api/views_mensageria.py:406`, `:465`, `:1057`, `:1167`, `app/chamados/services/fila.py:55`, `:92`, `:150`, `app/chamados/services/sla.py:62` |
| Gaveta Arquivados | Incluir o arquivo mensal e permitir seu resgate. `app/chamados/views_arquivar.py:170` |

### Emissões e rotinas

| Porta ou rotina | Nasce ou renasce? | Mudança proposta |
|---|---|---|
| `ChamadoColaborador.abrir` e `criar` | Sim, chamado | Consultar o silêncio antes da inserção. `app/chamados/models.py:929`, `:1068`, `:1157` |
| `recusa_da_reabertura` | Sim, reabertura | Aplicar a guarda comum de silêncio automático. `app/chamados/models.py:1419` |
| `PerguntaDisputa._nascer` | Sim, pergunta | Consultar o silêncio depois de determinar o dia do turno, sob trava. `app/chamados/models.py:3487` |
| Emissão de disputa | Sim, chamado e pergunta | Herdar a guarda das portas anteriores. `app/chamados/services/disputa_emissao.py:471`, `:622`, `:1254` |
| Fábrica da célula e consumidor de eventos | Sim, perguntas e chamados associados | Continuar julgando a célula e respeitar o silêncio na emissão. `app/chamados/services/fabrica_da_celula.py:160`, `:180`, `app/config/crons.py:454` |
| Detector de ausências | Sim, chamado | A porta comum recusa o nascimento indevido. `app/ponto/management/commands/detectar_ausencias.py:705`, `app/config/crons.py:420` |
| Reconciliador e reatamento de perguntas | Podem emitir e reabrir | Consultar a guarda nas portas comuns. `app/chamados/reconciliador.py:1038`, `app/chamados/services/disputa_emissao.py:2165`, `:2375` |
| Rotina da manhã, `reconciliar_grade`, `disparar_perguntas_competencia` | Atualmente registrados como vigias | Medir o residual pela mesma regra. `app/config/crons.py:529`, `:1688`, `:2336` |
| Passivo da tranca | Encerra chamados e disputas | Reaproveitar a seleção e a conferência para os dois silêncios. `app/chamados/services/competencia_trancada.py:188`, `:335` |

**Leitores da folha que conservam sua pergunta financeira:** exportação, fechamento, planejamento de escala, materialização, apuração, declaração de dia, justificativa e hora extra. Exemplos exatos em `app/folha/export.py:724`, `app/ponto/services/fechamento.py:1849`, `app/escala/services/previsto_cego.py:142`, `app/chamados/services/materializacao.py:885`, `app/ponto/services/declarar_dia.py:116`, `app/ponto/services/justificativa.py:341`, `app/ponto/services/gestao_he.py:517`.

**Limite do censo:** os leitores nomeados foram localizados na cópia. O fechamento integral de chamadas indiretas, aliases e consultas por estados literais permanece [nao verificado]. A primeira fatia de construção deve completar esse censo antes de alterar as portas.

## 4. Por que sobraram chamados vivos

### Fechamento da medida x_2

| Empresa | Competência | Vivos | Mandados encerrar | Exceções de módulo | Resgatados |
|---|---|---:|---:|---:|---:|
| 2 | 05/2026 | 1 | 0 | 1 | 0 |
| 2 | 07/2026 | 3 | 0 | 3 | 0 |
| 2 | 08/2026 | 232 | 164 | 68 | 0 |
| 3 | 06/2026 | 1 | 0 | 1 | 0 |
| 3 | 07/2026 | 8 | 2 | 6 | 0 |
| 3 | 08/2026 | 7 | 0 | 7 | 0 |
| 4 | 07/2026 | 2 | 0 | 0 | 2 |
| 4 | 08/2026 | 4 | 0 | 4 | 0 |
| **Total** | | **258** | **166** | **90** | **2** |

Fonte: x_2 fornecido. As listas correspondem à classificação de `app/chamados/services/competencia_trancada.py:101`, `:112`, `:160`.

### Causas, sem dupla contagem

| Causa | Chamados | Explicação |
|---|---:|---|
| A regra deixa de propósito | 90 | 47 `sem_previsao_escala`, 39 `desligamento_revisao`, 2 `regua_degenerada` e 2 `ancora_limbo`. `app/chamados/catalogo/modulos.py:126`, `:287` |
| Guardados e devolvidos deliberadamente | 2 | Empresa 4, julho. Ambos nasceram antes da tranca e foram resgatados depois dela. `app/chamados/views_arquivar.py:90`, `app/chamados/services/competencia_trancada.py:161` |
| Nascidos depois da tranca, indevidamente vivos | 166 | 165 `batida_ausente` e 1 `disputa_supervisao`. As portas de nascimento têm guardas de célula e de régua, mas falta a consulta geral da tranca. `app/chamados/models.py:1068`, `:1177` |
| Vivos anteriores à tranca que deveriam sair e permaneceram vivos | 0 | Nenhum dos 166 pertence a essa classe segundo x_2. Critério em `app/chamados/services/competencia_trancada.py:160`. |
| **Total** | **258** | |

Dos 166 indevidos, **100% nasceram depois da tranca**, segundo x_2.

A raiz encontrada na cópia é a assimetria das portas. `_renascer_por_premissa_viva` consulta a tranca, mas o nascimento novo tem outro conjunto de guardas. A reabertura direta também tem suas próprias recusas. `app/chamados/models.py:1111`, `:1135`, `:1419`.

### O que a trilha prova e o que falta

- Há **70 eventos** `encerrar_por_competencia_trancada` nas trilhas agregadas dos vivos de x_2. Quantos chamados distintos foram encerrados e voltaram dentro dos 90 excepcionados permanece [nao verificado]. A contagem necessária é por ID de chamado, cruzando encerramento com a primeira reabertura posterior.
- O emissor exato dos 164 chamados da empresa 2 permanece [nao verificado]. Há caminhos de emissão em `app/ponto/management/commands/detectar_ausencias.py:705` e `app/chamados/reconciliador.py:1038`. A contagem faltante é por chamado, ator e origem do nascimento.
- Os **323 sem dia** ficam fora da classificação por competência. A contagem é global por empresa e se repete nas linhas do anexo. `app/chamados/services/competencia_trancada.py:105`.
- Há **17.222 perguntas lidas como trancadas**, quatro respostas sem veredito destinadas à decisão do DP e zero perguntas vivas residuais na medida apresentada. `app/chamados/services/competencia_trancada.py:136`, `:151`.
- Há ainda **uma disputa** a fechar. Portanto, são 166 chamados e 167 ações de encerramento na medida. `app/chamados/services/competencia_trancada.py:185`.

## 5. A cura, num lugar só

Proponho ampliar a autoridade do C20 para responder pelo silêncio de atendimento, com os dois motivos, tranca e arquivo mensal. A mesma resposta será consultada nas portas de nascimento, renascimento, reabertura e vitalidade da pergunta. O juiz financeiro K7 continua respondendo pela tranca. `app/core/juizes.py:315`, `:354`.

| Teste vermelho exigido | Onde a cura entra | [nao verificado]
|---|---|
| Nasce chamado novo depois da tranca | `app/chamados/models.py:1068`, `:1177` |
| Renasce chamado encerrado automaticamente | `app/chamados/models.py:1111`, `:1419` |
| Nasce pergunta em dia silenciado | `app/chamados/models.py:3487` |
| Cadastro e rescisão permanecem na fila | `app/chamados/catalogo/modulos.py:290` |
| Chamado com pergunta viva em competência mais nova permanece | `app/chamados/juizes.py:2678` |
| Dia tocado volta, os vizinhos continuam calados | `app/chamados/juizes.py:1405` |
| Resposta sem veredito chega à lista do DP | `app/chamados/services/competencia_trancada.py:241` |

A cura proposta mantém os motivos cadastrais no catálogo existente e as decisões pendentes na Pauta do DP. A Pauta precisa garantir a inclusão de novas respostas sem repetir as já registradas. Atualmente a existente provoca retorno antecipado. `app/chamados/catalogo/modulos.py:287`, `app/chamados/services/competencia_trancada.py:247`.

O pronto será zero residual pela medida atual da tranca e pela medida equivalente do arquivo mensal, incluindo uma segunda passagem após as rotinas automáticas. `app/chamados/services/competencia_trancada.py:335`.

## 6. As seis regras do Ronald

| Regra | Tela proposta | Servidor proposto | Caso de teste | [nao verificado]
|---|---|---|---|
| **(a)** | Desabilitar Arquivar nos dois meses protegidos. | Calcular `janela_atual` e `janela_anterior` pela empresa e data local. | Cortes diferentes entre empresas e virada de dezembro para janeiro. `app/ponto/janelas.py:48`, `:72`, `:78` |
| **(b)** | Botão dentro de Arquivados. | Escrever somente no domínio de chamados, usando cartório calado. | Comparar batidas, células, espelho e folha antes e depois. Corrigir, aprovar e exportar continuam disponíveis conforme as regras financeiras vigentes. `app/chamados/services/competencia_trancada.py:204`, `app/ponto/services/fechamento.py:1817` |
| **(c)** | Prévia com chamados, pessoas, pessoas que responderam sem leitura e botão Ver. | Uma única seleção gera prévia e aplicação, com reconferência ao confirmar. | Três chamados de duas pessoas, uma resposta não lida. Os números e o Ver fecham. `app/chamados/services/painel.py:359`, `:449` |
| **(d)** | Mostrar o que fica na fila. | Usar catálogo de exceções e competência do fato mais recente. | Cadastro, rescisão, chamado misto e chamado exclusivamente antigo. `app/chamados/catalogo/modulos.py:290`, `app/chamados/juizes.py:2678` |
| **(e)** | Devolver mês na gaveta. | Devolver pelo novo escritor, preservando as aprovações. | Arquivar e devolver um mês aprovado, conferindo os carimbos de aprovação. `app/ponto/services/fechamento.py:1835` |
| **(f)** | Exibir quem arquivou ou devolveu e quando. | Gravar cada ato e sua trilha na mesma transação. | Arquivar, devolver e arquivar novamente, preservando os três atos. `app/core/models.py:349`, `app/core/observ.py:94` |

A competência corrente vem do campo `Empresa.dia_inicio_competencia`. Janeiro de 2027 e dezembro de 2026 são resultados do calendário, conforme x_1. `app/colaboradores/models.py:46`, `app/ponto/janelas.py:36`.

Para **“eu mexer num dia, traz só aquilo”**, o juiz `_admin_tocou_os_dias_depois` já identifica a pessoa, o dia e o instante posterior ao silêncio. O resgate individual precisa de alcance próprio por chamado, pois hoje o desarquivamento também é reconhecido como toque do dia. `app/chamados/juizes.py:1405`, `:1443`, `app/chamados/views_arquivar.py:96`.

## 7. O que pode dar errado

| Risco | Tratamento proposto |
|---|---|
| Duas pessoas arquivam simultaneamente | Serializar a competência, conferir seu estado novamente e registrar um único arquivamento efetivo. Referência de unicidade em `app/ponto/models.py:990` |
| Arquivar enquanto a rotina cria chamado | A guarda deve ser conferida sob trava, na mesma transação da emissão. Coordenar a ordem de travas com as portas atuais. `app/chamados/models.py:997`, `:3487` |
| Devolver chamado e depois o mês | Operações idempotentes, preservando estado e trilha do chamado já devolvido. `app/chamados/views_arquivar.py:90`, `app/chamados/models.py:1468` |
| Colaborador responde simultaneamente | Se a resposta entra primeiro, preservá-la na seleção e na trilha. Se o arquivo entra primeiro, a porta consulta novamente C6 e informa que a pergunta saiu. `app/chamados/services/disputa_emissao.py:1688` |
| Empresa sem competência fechada | Aplicar a idade pelo calendário da empresa. A tabela independente permite arquivá-la. `app/ponto/janelas.py:72`, `app/ponto/services/fechamento.py:1849` |
| Colaborador mudou de empresa | A medição e o juiz atuais usam a empresa atual. Há risco de transferir indevidamente o alcance do arquivo. A regra do dono histórico precisa de definição. `app/chamados/services/competencia_trancada.py:101`, `app/chamados/juizes.py:2694` |

A ordem completa das travas da nova competência e o custo de uma operação mensal em concorrência permanecem [nao verificado].

## 8. Fatias e teto proposto

Teto estimado para construção futura [nao verificado].

| Ordem | Fatia | Produto | Testes | Entrega independente | [nao verificado]
|---|---|---:|---:|---|
| 1 | Guarda comum da tranca e cura das emissões | 180 | 240 | Os novos chamados e perguntas respeitam a tranca. `app/chamados/models.py:1068`, `:3487` |
| 2 | Tabela, escritor mensal, devoluções e consumidores | 330 | 420 | Arquivo mensal funcional pelo servidor, com trilha e proteção contra concorrência. `app/chamados/services/competencia_trancada.py:188`, `app/chamados/services/painel.py:158` |
| 3 | Gaveta, prévia, Ver, contagens e integração com a Central | 200 | 260 | As seis regras acessíveis pela interface. `app/chamados/views_arquivar.py:170`, `app/chamados/services/painel.py:230` |
| **Total** | | **710** | **920** | |

## Entrada de obra

1. **Já faz ou é produção?** A tranca e o resgate individual existem. Arquivo mensal independente é construção de produto. `app/chamados/services/competencia_trancada.py:188`, `app/chamados/views_arquivar.py:60`.
2. **Quanto afeta?** A medida comprova 166 chamados indevidos vivos em competências trancadas. Somando as competências até 11/2026 de x_2, há 3.444 chamados vivos brutos. O número efetivamente arquivável, as pessoas distintas e as mensagens sem leitura permanecem [nao verificado]. O seletor atual está em `app/chamados/services/competencia_trancada.py:101`.
3. **Cabe em saída que já existe?** Sim, na gaveta Arquivados e na porta de Devolver, ampliadas para o mês. `app/chamados/views_arquivar.py:60`, `:170`.
4. **Depende de juiz em obra?** Reutiliza C6, C20 e o juiz de competência existente. A necessidade de esperar outra obra permanece [nao verificado]. `app/core/juizes.py:301`, `:315`, `app/chamados/juizes.py:2678`.

## 9. Recomendação única

**SIM ao arquivo mensal em tabela própria, depois de curar as portas que permitem os 166 nascimentos indevidos.**  
Autorizar as três fatias com o teto acima, condicionando a construção às duas decisões de alcance abaixo. `app/chamados/models.py:1068`, `app/ponto/models.py:961`.

## Perguntas de lei

1. Se uma competência estiver simultaneamente trancada e arquivada, Devolver o mês deve liberar o atendimento apesar da tranca financeira ainda vigente? Proponho preservar o silêncio da tranca. `app/chamados/juizes.py:1228`.
2. Quando o colaborador muda de empresa, vale para o arquivo

[truncado em 20000 de 20181 caracteres]

## 30/12 00:45 · sessao 70d744d8728f · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir praça inativa | onde: app/colaboradores/services/contas_setores.py:148

Passada 3 construída na cópia, com a gaveta em sete blocos, atos de alias, Desfazer compartilhado e busca de Atividades por alias. (`app/templates/core/config/_contas_setores_conta.html:52`, `app/core/views_contas_setores.py:394`, `:668`, `:703`)

## Numstat contra `58cf6250e8b4252af6f2220743776a6936fa31fc`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `core/views_contas_setores.py` | 45 | 23 |
| `_contas_setores_conta.html` | 64 | 49 |
| `_contas_setores_modulo.html` | 0 | 1 |
| `_contas_setores_setores.html` | 1 | 2 |
| `contas_setores.html` | 29 | 6 |
| **Produto** | **139/150** | **81** |
| `test_contas_setores_tela.py` | 85 | 6 |
| `test_contas_setores_sombra.py` | 6 | 6 |
| `test_contas_setores_atividades.py` | 16 | 0 |
| `test_smoke_contas_setores.py` | 33 | 9 |
| **Testes** | **140/140** | **21** | [nao verificado]

## REDs e mutantes para o Code

Todos os mutantes abaixo estão descritos para execução pela sessão. Resultado dos REDs, mutantes e suíte **[nao verificado]**. [nao verificado]

| RED | Trecho e troca a plantar | Teste que deve pegar | [nao verificado]
|---|---|---|
| R1 | Em `services/contas_setores.py:439`, acrescentar `usuario.is_active = False` e persistir ao tirar alias. | `test_contas_setores_tela.py:298` |
| R2 | Em `_contas_setores_conta.html:32`, trocar `value="{{ alias_digitado }}"` por `value=""`. | `test_contas_setores_tela.py:298` |
| R3 | Em `views_contas_setores.py:641`, transformar `pracas` vazia em `None` antes de chamar o escritor. | `test_contas_setores_tela.py:298` |
| R4 | Em `views_contas_setores.py:513`, deixar `alias_tirar` passar por `if admissao['atos'][acao]`, mesmo impedido. | `test_contas_setores_tela.py:331` |
| R5 | No mesmo trecho, deixar `alias_dar` passar para Campo. | `test_contas_setores_tela.py:331` |
| R6 | Em `views_contas_setores.py:703`, trocar a condição de reversibilidade por `reversivel = ultimo.pk if ultimo else None`. | `test_contas_setores_tela.py:345` |
| R7 | Mover o elemento `data-segredo` de `_contas_setores_conta.html:49` para dentro de Senha. | `test_contas_setores_tela.py:345` |
| R8 | Em `views_contas_setores.py:321`, trocar `'' if m.emprestavel` por `'Só deste setor' if m.emprestavel`. | `test_contas_setores_tela.py:366` |
| R9 | Em `views_contas_setores.py:394`, substituir `aliases_das_contas(equipe)` por uma consulta individual dentro do laço. | `test_contas_setores_atividades.py:189` |
| R10 | Em `contas_setores.html:221`, fixar a largura mínima da gaveta em 520 px. | `test_smoke_contas_setores.py:302` |
| R11 | Em `contas-setores.js:49`, trocar a guarda de destinos por `if (!alvo) return;`. | `test_smoke_contas_setores.py:233` |

## Testes antigos ajustados [nao verificado]

- `test_contas_setores_tela.py:57` — Oficial, alias e pessoa no novo formato.
- `test_contas_setores_tela.py:153` — conjunto de praças no lugar da frase retirada.
- `test_contas_setores_tela.py:520` — ausência da cobertura encerrada.
- `test_contas_setores_tela.py:559` — retirada da frase de configuração.
- `test_contas_setores_sombra.py:160` — novos rótulos de Acesso.
- `test_contas_setores_sombra.py:431` — aviso integral abreviado.
- `test_contas_setores_sombra.py:453` — ausência de Só deste setor.
- `test_smoke_contas_setores.py:128` — abertura de Acesso durante a recarga.
- `test_smoke_contas_setores.py:140` — comparação dentro do bloco recolhível.
- `test_smoke_contas_setores.py:302` — percurso de alias, praça, pessoa, arraste e Desfazer nas duas cascas e três larguras.
- `test_smoke_contas_setores.py:468` — retirada de praça pelo x.
- `test_smoke_contas_setores.py:471` — mesmo percurso no aplicativo.

## Achado e pendências

A praça inativa aparece com nome e indicação de inatividade. Entretanto, o escritor existente recusa conjuntos que contenham identificadores inativos. Isso impede conservar outra praça inativa durante uma alteração e pode impedir restaurá-la por Desfazer. A correção desse comportamento depende do serviço cuja edição foi vedada nesta passada. (`app/templates/core/config/_contas_setores_conta.html:21`, `app/colaboradores/services/contas_setores.py:148`)

Checagens locais de sintaxe Python, estrutura dos templates e `git diff --check` concluídas. Renderização Django, navegador, mutantes, suíte e produção **[nao verificado]**. [nao verificado]

Diff entregue na cópia, dentro dos tetos, com certificação reservada ao Code e ao opus verificador.

## 30/12 00:43 · sessao 86ff47b26bb2 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 2 | proximo: leitura final | onde: app/folha/tests/test_gestao_situacao.py:189

1. **Testes preservados dentro do aval.** [nao verificado]
   - A leitura mensal excedente agora é proibida. Permanecem as guardas e a conferência da pessoa aberta. `app/folha/tests/test_gestao_folha.py:1170`
   - R1_12 mantém as três verificações de ausência de chamadas e exige uma leitura nas colunas. `app/folha/tests/test_gestao_situacao.py:189`
   - A contagem SQL usa os limites da captura original, preservando a comparação entre 1 e 30 pessoas. `app/folha/tests/test_gestao_situacao.py:248`
   - As duas verificações da hora local permanecem. `app/folha/tests/test_k6_competencia_entregue.py:123`
2. **Espera limitada.** O Chromium tem prazo de 120 segundos, com falha explícita. O encerramento do servidor libera a espera e o teste exige o conteúdo exato do TXT. `app/core/tests/smoke_processo.py:14`, `app/folha/tests/test_smoke_gestao_folha.py:1407`
3. **Teto respeitado.** Diff consolidado, contando linhas adicionadas: 10/15 de produto e 30/30 de teste. `x_3_volta.txt:1`, `x_2_diff.txt:1` [nao verificado]
4. **Somente testes em x_2.** Os quatro arquivos alterados pertencem a `app/folha/tests/`. `x_2_diff.txt:1` [nao verificado]

Prova fornecida: 484 testes verdes e os dois defeitos plantados detectados. `x_4_placar.txt:1` [nao verificado]

LISTA
- A guarda SQL específica de escala saiu. A regressão desta volta permanece coberta pelo R1_12. `app/folha/tests/test_gestao_situacao.py:189`, `app/folha/tests/test_gestao_situacao.py:405`
- A cópia está sem metadados Git. Hash e diff integral do HEAD [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:30 · sessao 360035a1a549 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: abrir construtor da fatia 1 | onde: app/chamados/views_cobrar.py:458

### ENTRADA-DE-OBRA

- (a) Faz parcialmente. A Central já agrupa 25 pessoas, mas recalcula a partição e busca a contagem do lote. O arquivo mensal pedido é distinto do atual. `app/chamados/services/painel.py:230,498; app/chamados/views_arquivar.py:170`.
- (b) As fatias autorizadas preservam os números de folha, ponto e batida. A comprovação do impacto zero fica para os testes. [nao verificado]. [nao verificado]
- (c) Nenhuma saída alternativa existente satisfaz o pedido de mudança da tela. `app/chamados/views.py:834`.
- (d) Nenhuma dependência nova de juiz foi identificada. Preservar a partição existente e a propriedade da lista da Resolver. `app/chamados/services/verbos.py:30; app/docs/BACKLOG.md:3073`.
- (e) Tetos presentes no anexo x_1, inclusive o limite da leitura da fatia 4. A construção do item 5 continua fechada. `CLAUDE.md:277`.

### DIVERGENCIA

Nenhuma regra viva contrariada pelo aval sem emenda identificada. As alterações expressamente autorizadas prevalecem. `app/docs/LEIS.md:140`.

### OBSERVACAO

1. **Item 1:** retirar toda a contagem automática, mantendo a classificação e os dois números na prévia. `app/chamados/services/validacao.py:1495; app/templates/chamados/partials/_lote_preview.html:14,27`.
2. **Item 2:** servir biblioteca local tem precedentes na casa, com Leaflet e PDF.js. `app/templates/ponto/bater_ponto_v2.html:136; app/templates/holerite/ver.html:62`.
3. **Item 3a:** Inconsistências por posto tem somente o link da Central localizado. Sua retirada foi expressamente autorizada. Preservar a página e sua porta até o item 5. `app/templates/chamados/painel_gestao.html:17; app/colaboradores/urls.py:84`.
4. **Item 3a:** a emenda alcança a manchete da Central. O balão e seus dois números permanecem protegidos. Ajustar `app/core/tests/test_ui12_nenhum_numero_sem_rotulo.py:39,51` e `app/chamados/tests/test_badge_topo_coerente.py:78,92`, preservando `app/templates/base.html:162-165`.
5. **Item 3b:** preservar o acesso atual ao Painel Situacional. Colunas precisa de guarda no JS quando ausente. `app/templates/colaboradores/partials/botao_painel_situacional.html:2; app/templates/chamados/painel_gestao.html:506`.
6. **Itens 3c–3d:** a mensagem humana do DP já tem discriminador próprio. Mensagens deve contar pessoas distintas do universo da lista, antes da paginação. `app/chamados/services/nota.py:77-95; app/chamados/models.py:1902; app/docs/LEIS-UI.md:13`.
7. **Item 3e:** a busca atual inclui silenciados e encerrados pela tranca. A pílula parte dos vivos. Conferir igualdade entre número e universo da gaveta, preservando as recusas de Devolver. `app/chamados/views_arquivar.py:60-95,175-195; app/chamados/services/painel.py:230`.
8. **Item 3f:** existe a abertura automática da primeira linha. O modal marca mensagens como lidas. Preservar também o teste da entrada direta pelo fio. `app/templates/chamados/painel_gestao.html:497-506; app/chamados/views.py:1001-1004; app/folha/tests/test_os6_botao_do_dia_c6.py:206`.
9. **Item 3g:** PlacarNavbar aceita atraso de cinco minutos e serve o universo inteiro. A Central filtrada recalcula. O novo contrato exige atualização imediata e igualdade sob filtros, usando o mesmo juiz. `app/core/models.py:517-521; app/chamados/views.py:960-983; app/docs/LEIS-UI.md:13-26`.
10. **Item 4:** L-050 e L-113 estão expressamente emendadas. Preservar L-051, histórico, correções do dia e a proteção do gravado. Usar a competência por empresa, conforme `app/docs/LEIS.md:93-94,160-161; app/ponto/janelas.py:66-78`. O arquivo mensal deverá ter identidade própria.
11. **Item 5:** manter os controles de decisão até os substitutos e permissões estarem no ar. A preparação inclui verificar contas que perderiam Equipe, propostas sem caso e confirmação pelo assistente, conforme x_2/x_4. `app/docs/CORTES.md:2114-2118,2291; app/colaboradores/mixins.py:368`.
12. **Rito:** a fatia 2 exige smoke de clique nas duas cascas. O mapa e censo devem anteceder também as fatias curtas, proporcionais à mudança. `.claude/skills/front-ui/SKILL.md:15; .claude/skills/fila-e-dossie/SKILL.md:34`.

### CONFERÊNCIA DO PLANO

- Passos 1 e 2 — conformes ao aval, com as dependências abaixo. `app/chamados/urls.py:46; app/templates/base.html:19`.
- Passo 3 — contrato apenas. Separar chamados residuais de perguntas legitimamente resgatadas, tocadas ou aguardando decisão. `app/chamados/services/competencia_trancada.py:335-358`.
- Passo 4 — ordem conforme x_1. O plano de leitura deve incluir filtros, escritores, concorrência, casos vermelhos e permissões. `.claude/skills/fila-e-dossie/SKILL.md:34`.
- Passo 5 — somente preparação, com teto e nova autorização para retirada. `app/docs/CORTES.md:2117-2118`.
- Passo 6 — registro correto no MODAL-LOTE, sem antecipar construção. `app/docs/TICKETS.md:1163`.
- Passo 7 — rito compatível. Incluir os smokes e as três fotos exigidas pelo aval. `.claude/skills/front-ui/SKILL.md:15; app/docs/LEIS.md:126`.

### 4. FATIA 1 — arquivos que mudam juntos

- `app/templates/chamados/painel_gestao.html:17` — rótulo, span HTMX e atributo `data-lote-botao`, sem outro consumidor literal encontrado.
- `app/chamados/urls.py:46` e `app/chamados/views_cobrar.py:458-464` — retirar rota e função.
- `app/chamados/tests/test_fila_validar_lote.py:398,414-417` — substituir a consulta retirada por prova da contagem na prévia e do novo botão.
- Preservar `lote_preview`, `validar_lote_tela` e a classificação compartilhada. `app/chamados/views_cobrar.py:468,489; app/chamados/services/validacao.py:1470`.
- Catraca percorre as rotas dinamicamente. Nenhuma entrada literal adicional encontrada no mapa ou inventário de portas de escrita. `app/core/tests/test_rota_pede_sessao.py:121,238; app/core/portas_da_tela.py:130-146; app/core/juizes.py:1086-1097`.

### 5. FATIA 2 — arquivos que mudam juntos

- `app/templates/base.html:19; app/templates/base_app.html:19` — endereço local.
- `app/core/tests/vendor/htmx-1.9.10.min.js:1` — cópia existente, SHA-256 `b3bdcf5c741897a53648b1207fff0469a0d61901429ba1f6e88f98ebd84e669e`.
- `app/core/tests/test_smoke_chromium.py:59,105-107`, `app/core/tests/navegador_com_portas.py:90,130`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:187` e `app/ponto/tests/test_aviso_abono_portas_f2.py:686` — substituições e fornecimento local.
- Preservar provas de bloqueio da rede em `app/core/tests/test_smoke_chromium.py:390,417; app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:621,639`.
- CSP dos testes usa recursos locais. Não exige mudança identificada. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:38-42`.
- Worker já cacheia `/static/` por demanda. Precache não contém HTMX. `app/static/sw.js:3-8,52-63`.
- Preservar mapa externo em `app/templates/chamados/fio_colaborador.html:303-304`.

### 6. PROIBIDO

Compatível. As exceções de testes em ponto e folha cobrem os dois arquivos identificados. Nenhum arquivo fechado ao construtor é necessário nas fatias curtas. Se a fatia 3 exigir cron ou migration, reavaliar antes de construir. `bin/codex_pergunta.sh:345-358; .claude/skills/codex-e-agentes/SKILL.md:27`.

### 7. O QUE SEGURA O POUSO [nao verificado]

- F1 — nome simples, prévia correta, ausência da chamada em produção. `app/chamados/views_cobrar.py:458-479`.
- F2 — integridade dos bytes, duas cascas funcionando com unpkg bloqueado, smoke e mapa preservado. `.claude/skills/front-ui/SKILL.md:15`.
- F3 — 6.000 chamados, números iguais às listas, atualização imediata, permissões, três fotos e tempos de 0,5/1 segundo. `app/docs/LEIS-UI.md:13-26; app/chamados/services/painel.py:498`.
- F4 — contrato, explicação medida dos 166, teto e uma recomendação, conforme x_1. `app/chamados/services/competencia_trancada.py:66,335`.
- Item 5 — nova porta, substitutos no ar, condições do Raio-X e palavra expressa para retirada. `app/docs/CORTES.md:2291,2980-2988`.

### NAO VERIFICADO

Identidade byte a byte com a distribuição original, CSP da infraestrutura de produção, medidas e uso efetivos, causa dos 166, contas de Equipe, cortes posteriores ausentes da cópia e cumprimento real da ordem da fila. [nao verificado].

## 30/12 00:24 · sessao c0390af35571 · O280 · verificador · origem=Code

RESUMO: achado | mesma classe: sim | decisao: continuar | onde: app/ponto/turnos.py:1356

**A. Mesma classe**

- Sim, ponto 1. Antes, “absorve o vão de 2 h como intervalo antes de consultar o juiz do vínculo”. Agora, B1: “mesmo após o juiz mandar separar, `is_intervalo` absorve ambas as marcas”. `x_2_leitura_anterior.md:5`, `x_3_leitura_de_agora.md:12`.
- Sim, ponto 2. Antes, “teto de 26 h aplicado tarde”. Agora, B1 repete a falha com carimbo e B2 “absorve a segunda pausa contando desde 12:00”. `x_2_leitura_anterior.md:6`, `x_3_leitura_de_agora.md:13-14`. [nao verificado]
- Não, ponto 3. A dependência dos 180 minutos do v2 pertence ao cadastro. `x_2_leitura_anterior.md:7`, `x_3_leitura_de_agora.md:7`.
- Não, ponto 4. A dependência da competência consultada pertence ao fato encerrado. `x_2_leitura_anterior.md:8`, `x_3_leitura_de_agora.md:8`.

**B. Os dois bloqueios são reais**

A jornada pertence ao dia inicial. Marco ou ata que prove entrada nova separa. Troca de vínculo separa. Dúvida fica em aberto. Seis horas exatas permitem continuidade, respeitado o teto de 26 h. `app/docs/LEIS.md:119,121-122,155`, `app/docs/CORTES.md:3554,956`.

- **B1, vínculo.** Dia 20, 22:00–02:00 = 240 min. Dia 21, 04:00–08:00 = 240 min. O vão de 2 h separa pela L-132.
- O juiz devolve `separa` em `turnos.py:401-403`. O ramo de duração respeita a resposta em `turnos.py:1358-1359`.
- O carimbo reabre a absorção em `turnos.py:1360`. As marcas entram no mesmo turno em `turnos.py:1407-1411`.
- A porta recebe um único bloco e extrai ambos os pares no dia 20. Resultado atual **480/0**, esperado **240/240**. `app/ponto/calculador/dia_e_pares.py:43-65,78-87`.

- **B1, teto.** Dia 20, 01:00–23:00 = 1.320 min. Dia 21, 01:00–04:00 = 180 min. A extensão chegaria a 27 h, portanto separa. `app/docs/CORTES.md:956`.
- O juiz veta em `turnos.py:402-403`, mas o carimbo absorve as duas marcas internas em `turnos.py:1360,1407-1411`.
- A saída final excede o teto e vira órfã. Sobram 1.320 min fechados no dia 20 e o par iniciado às 01:00 em aberto. `turnos.py:1483-1493`, `app/ponto/calculador/dia_e_pares.py:74-87`.

- **B2.** Dia 20, 01:00–08:00 = 420 min, 12:00–00:00 = 720 min. Dia 21, 02:00–04:00 = 120 min. Os primeiros blocos pertencem à jornada inicial. O último elevaria sua extensão a 27 h. Esperado **1.140/120**. `app/docs/CORTES.md:3554,956`.
- O primeiro vão de 4 h excede o separador de duração de 3 h. O primeiro bloco fecha. `turnos.py:389,1348-1349,1528-1530`.
- O segundo vão, de 2 h, é julgado desde 12:00. O juiz enxerga somente 16 h e permite absorção. `turnos.py:1356-1359`.
- O juiz posterior recebe o bloco já reunido, percebe as 27 h e devolve `separa`, mas a entrada desse bloco pertence ao próprio dia 20. A separação interna foi perdida. Resultado **1.260/0**. `app/ponto/calculador/dia_e_pares.py:51-65,78-87`.

Nos casos B1, o carimbo não torna o vão um intervalo legal. A troca de vínculo e o teto prevalecem. `app/docs/LEIS.md:155`, `app/docs/CORTES.md:956`.

**C. Impacto**

- Hoje, **0 colaboradores, 0 minutos pagos alterados, nenhuma competência**, conforme o aval. A porta nova apenas consulta e imprime. `x_1_aval.txt:3,14`, `app/ponto/management/commands/diff_calculador.py:63-79`.
- Quantidade de pessoas que apresentariam B1 ou B2 na troca futura: [nao verificado].
- O corte específico da O280 registra impacto zero e autoriza expressamente a construção. O limite de dez não barra esta fatia. A prova pela regra exige corrigir os casos antes de aprová-la. `x_1_aval.txt:14`, `CLAUDE.md:250-268`, `app/docs/LEIS.md:138`.

**D. Desenho para a volta 2**

- A decisão mora no pareador, imediatamente antes dos carimbos e da absorção, sob `jornada_v3`. `app/ponto/turnos.py:1327-1363`.
- Manter o início, dia e vínculo da jornada inteira entre blocos. Levar ao juiz as pontas candidatas, a saída final e a prova existente de entrada nova. A mesma resposta governa duração e carimbo. Se separar, ambas as marcas seguem como bordas. Se houver dúvida, segue aberta. `app/ponto/turnos.py:393-404`, `app/ponto/calculador/dia_e_pares.py:51-65`.
- Preservar o separador por classe e a pausa provada pela ata, inclusive o plantão de 7 h de pausa do caso 12. O teto de 26 h permanece. `app/docs/PROMPTS.md:2852`, `app/ponto/tests/test_o280_bateria_da_lei.py:6502`.
- Retirar a consulta tardia e o estado duplicado de `dia_e_pares.py:39,41,46-65`, transferindo a prova existente para o pareador. Substituir o ramo particular de `turnos.py:1353-1359` pela decisão comum. A porta consome o dia já julgado.
- RED B1 vínculo: caso 31 com `Si/Ei`, **240/240**, dois pares fechados. RED B1 teto: caso 32 com `Si/Ei`, **1320/180**, dois pares fechados. RED B2: seis marcas acima, **1140/120**, três pares fechados. `app/ponto/tests/test_o280_bateria_da_lei.py:6527-6528,6548-6550`.
- Manter os casos originais. Recuperar espaço no resumo repetido de `test_o280_bateria_da_lei.py:6482-6486` e ajustar o selo existente em `test_s5b_porta_unica.py:55-56` para o novo local da chamada.
- Teto obrigatório de 220/160. O saldo final do redesenho ainda está [nao verificado]. Preservar integralmente o ramo `jornada_v3=False`. Igualdade financeira nas quatro competências [nao verificado]. `x_1_aval.txt:9,16`, `app/ponto/turnos.py:1193`.

**E. Decisão**

DECIDIDO PELA LEI L-085, L-087, L-088, L-110 e L-132 — **continuar com a volta 2**, dentro do teto. Os dois defeitos pertencem ao dia e aos pares, entrega obrigatória desta fatia. `CLAUDE.md:223-233,277-280`, `x_1_aval.txt:5,16`.

B3 cumprido pelo documento vivo fornecido, com migração na fatia 13. A cópia conserva o texto anterior. `x_5_linha_da_divida.txt:1`, `app/docs/BACKLOG.md:2443`. Commit [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:23 · sessao f1d8052f043a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | mesma classe: sim | decisao: seguir | onde: CLAUDE.md:231 [nao verificado]

**A. MESMA CLASSE — sim.**

- x_2: “passa a ser recusado em `/login/`, embora ninguém tenha retirado seu alias”. (x_2_leitura_anterior.md:6)
- x_3: “Após o reload, [...] é recusado, embora ninguém tenha retirado o alias”. (x_3_leitura_de_agora.md:9)
- Ambos tratam da perda involuntária de entrada durante a transição entre versões. (app/core/signals.py:108)

**B. PRODUÇÃO**

- O contraexemplo é possível pelo admin antigo, que permitia usar uma reserva da própria conta. (x_4_diff.patch, app/colaboradores/services/contas_setores.py:56)
- A medição fornecida de 29/12 às 23:23 indica zero contas com nome em formato de código. Nenhum caso já reúne a condição inicial de x_3. Ocorrência efetiva [nao verificado].
- Uma classificação isolada durante a subida é atendida pelo `NULL`. Uma renomeação isolada para o código preserva a entrada pelo código. Identifiquei zero variantes de um único ato que produzam a regressão descrita. (app/colaboradores/migrations/0065_alias_da_conta.py:29, app/core/signals.py:108)

**C. IMPACTO**

- Universo de 32 contas, 27 ativas, conforme dado fornecido. Zero casos identificados na medição. Impacto efetivo [nao verificado].
- Cada ocorrência retira a entrada pelo nome anterior de uma conta. O código continua aceito. (app/core/signals.py:108)
- Impacto na folha de 0 colaboradores, 0 minutos, nenhuma competência. (x_1_aval.txt:3)

**D. DECISÃO — seguir.**

- DECIDIDO PELA LEI ENTRADA-DE-OBRA (3) e (5). Reduzir o tratamento do caso residual ao aviso simples e à sonda já prevista no aval. (CLAUDE.md:270, CLAUDE.md:277, app/docs/CORTES.md:1122, app/docs/LEIS.md:593)
- Avisar para evitar renomeações durante a subida. Se necessário, a porta `dar_alias` permite reativar a reserva anterior válida. (app/colaboradores/services/contas_setores.py:349)
- A sonda deve confirmar zero perdas involuntárias de entrada, conforme o critério de pouso do aval. (x_1_aval.txt:24) [nao verificado]

**E. SONDA ANTES E DEPOIS**

- Identidade estável por conta anonimizada, `is_active`, `is_staff`, `is_superuser`, setor e código. (app/api/login_helpers.py:95, app/core/admin.py:145)
- Comparar o `username` anterior e o vigente, a dona da reserva, `nome_normalizado`, `tipo` e `alias_ativo`, distinguindo `NULL`, `True` e `False`. (app/core/signals.py:101)
- Para cada identificador anteriormente aceito, conferir se ainda resolve para a mesma conta. Conferir também o identificador vigente após a recarga. (app/core/signals.py:108)
- Comparar a validade da credencial, `_em_preparacao` e cada um dos 33 direitos. Publicar somente identificadores anonimizados e resultados das comparações. (app/core/credenciais.py:313, app/core/views_contas_setores.py:192)
- Zero diferenças ainda precisa ser confirmado [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:19 · sessao 4d7a10b02285 · O280 · verificador · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/ponto/services/fechamento.py:654

Verde para encaminhar o roteiro. A igualdade do dinheiro e os tempos ainda precisam ser medidos. [nao verificado] [nao verificado]

## 1. As quatro peças

| Peça | Porta real | Como colher |
|---|---|---|
| Conta que paga | `recalcular_fechamento_mes` → `apurar_por_fatia` → `DiaPago` com `versao='motor'` | `somente_leitura=True`, `retornar_objeto=True` e captura em memória da lavratura. `app/ponto/services/fechamento.py:654`, `app/ponto/services/fechamento.py:1470` |
| Fechamento gravado | `FechamentoMensal` | Ler todos os campos pela consulta de `ler_fechamentos_export`. `app/folha/export.py:858` |
| Espelho | `_coletar_dados_espelho_mes` | Colher os dias, totais, marcações e anomalias que alimentam o PDF. `app/relatorios/pdf_espelho.py:314`, `app/relatorios/pdf_espelho.py:831` |
| TXT | `classificar_export` → `montar_linhas_export` → `conteudo_do_txt` | Usar os mesmos objetos apurados que a porta de emissão usa. `app/folha/views.py:262`, `app/folha/views.py:271`, `app/folha/views.py:314`, `app/folha/views.py:339` |

Dois cuidados importantes:

- O retorno simples da apuração perde campos. É necessário pedir `retornar_objeto=True`. `app/ponto/services/fechamento.py:663-669`
- Colher somente o `FechamentoMensal` deixaria escapar uma mudança na distribuição do dinheiro por dia. A lavratura diária tem campos próprios e distingue `motor` de `oraculo`. `app/ponto/models.py:286-402`

As três funções compartilhadas pela fatia 2 continuam tendo leitores no motor atual e nas autoridades de turno. Isso justifica medir todas as quatro peças. `app/ponto/motor_calculo_v2.py:560-563`, `app/ponto/turnos.py:1955-2018`, `app/ponto/turnos.py:2364-2370`

## 2. Roteiro Python

Proposta para a sessão salvar como `logs/sombra/o280_prova.py`. A porta da sombra monta esse diretório em `/sombra`. `bin/sombra.sh:190`, `bin/sombra.sh:618-627`

O roteiro usa a função real de lavratura até a fronteira de persistência, recolhendo as linhas que seriam inseridas. A transação PostgreSQL fica em modo somente leitura durante toda a prova monetária. A fronteira interceptada corresponde a `app/ponto/services/dia_pago.py:381-383`.

O mesmo arquivo contém o comparador, o defeito plantado e a medição de tempo. Sua execução ainda precisa ser validada pela sessão. [nao verificado]

```python
import copy
import datetime as dt
import hashlib
import hmac
import json
import math
import os
import statistics
import sys
import time
import uuid
from collections import Counter, defaultdict
from dataclasses import fields, is_dataclass
from decimal import Decimal
from unittest.mock import patch

PREFIXO = "O280 "
PECAS = ("conta", "fechamento", "espelho", "txt")


def json_canonico(valor):
    return json.dumps(
        valor, ensure_ascii=True, sort_keys=True,
        separators=(",", ":"), allow_nan=False
    )


def codigo(valor):
    return hmac.new(
        os.environ["O280_CHAVE"].encode(),
        json_canonico(valor).encode(),
        hashlib.sha256,
    ).hexdigest()


def emitir(tipo, **dados):
    print(PREFIXO + json_canonico({"tipo": tipo, **dados}), flush=True)


def ler_env():
    # bin/sombra.sh:182-191 não encaminha variáveis arbitrárias.
    # A sessão transporta somente as variáveis O280 pelo arquivo auxiliar.
    if os.path.isfile("/sombra/o280_env.json"):
        with open("/sombra/o280_env.json", encoding="utf-8") as f:
            os.environ.update(json.load(f))


def campos_modelo(objeto):
    return {
        f.attname: getattr(objeto, f.attname)
        for f in objeto._meta.concrete_fields
    }


def normalizar(x):
    from django.db.models import Model
    from django.db.models.fields.files import FieldFile

    if x is None or isinstance(x, (str, bool, int)):
        return x
    if isinstance(x, Decimal):
        return {"decimal": str(x)}
    if isinstance(x, float):
        return {"float": x.hex()}
    if isinstance(x, (dt.date, dt.time, dt.datetime)):
        return {type(x).__name__: x.isoformat()}
    if isinstance(x, dt.timedelta):
        return {"micros": x // dt.timedelta(microseconds=1)}
    if isinstance(x, uuid.UUID):
        return {"uuid": str(x)}
    if isinstance(x, bytes):
        return {"bytes": x.hex()}
    if isinstance(x, FieldFile):
        return {"arquivo": x.name}
    if isinstance(x, Model):
        dados = campos_modelo(x)
        # app/ponto/services/espelho.py:777-782
        for atributo in ("procedencia", "orfa", "razao_orfa"):
            if atributo in vars(x):
                dados[atributo] = getattr(x, atributo)
        return normalizar(dados)
    if hasattr(x, "_asdict"):
        return normalizar(x._asdict())
    if is_dataclass(x):
        return normalizar({
            f.name: getattr(x, f.name) for f in fields(x)
        })
    if isinstance(x, dict):
        return {
            k if isinstance(k, str) else "@" + codigo(normalizar(k)):
            normalizar(v)
            for k, v in x.items()
        }
    if isinstance(x, (list, tuple)):
        return [normalizar(v) for v in x]
    if isinstance(x, (set, frozenset)):
        return sorted(
            (normalizar(v) for v in x), key=json_canonico
        )
    raise TypeError(type(x).__name__)


def mapa_de_campos(valor, permitidos, caminho="$"):
    """Cada folha recebe um código próprio; contêiner vazio também."""
    plano = {}

    def visitar(x, p):
        if isinstance(x, dict) and x:
            for k, v in sorted(x.items()):
                chave = k if k in permitidos else "@" + codigo(k)
                visitar(v, p + "/" + chave)
        elif isinstance(x, list) and x:
            for indice, v in enumerate(x):
                visitar(v, p + "/" + str(indice))
        else:
            plano[p] = codigo(x)

    visitar(normalizar(valor), caminho)
    return dict(sorted(plano.items()))


def diferencas(a, b):
    resultado = []
    for cid in sorted(set(a) | set(b)):
        if cid not in a:
            resultado.append((cid, "PESSOA_A_MAIS"))
            continue
        if cid not in b:
            resultado.append((cid, "PESSOA_A_MENOS"))
            continue

        for peca in sorted(set(a[cid]) | set(b[cid])):
            antes = a[cid].get(peca, {})
            depois = b[cid].get(peca, {})
            for campo in sorted(set(antes) | set(depois)):
                if antes.get(campo) != depois.get(campo):
                    resultado.append((cid, peca, campo))
    return resultado


def morde(valor, permitidos):
    # Usa um campo em minutos realmente devolvido pela apuração.
    original = copy.deepcopy(valor)
    alterado = copy.deepcopy(valor)
    alterado["mensal"]["minutos_previstos"] += 1

    a = {1: {"conta": mapa_de_campos(original, permitidos)}}
    b = {1: {"conta": mapa_de_campos(alterado, permitidos)}}

    esperado = [(1, "conta", "$/mensal/minutos_previstos")]
    if diferencas(a, b) != esperado:
        raise RuntimeError("comparador_nao_morde")

    assert diferencas(a, {}) == [(1, "PESSOA_A_MENOS")]
    assert diferencas({}, a) == [(1, "PESSOA_A_MAIS")]


def comparar(arq_a, arq_b):
    def carregar(arquivo):
        pessoas = {}
        meta = None
        fim = 0

        with open(arquivo, encoding="utf-8") as f:
            for linha in f:
                if not linha.startswith(PREFIXO):
                    continue
                r = json.loads(linha[len(PREFIXO):])
                if r["tipo"] == "META":
                    assert meta is None
                    meta = r
                elif r["tipo"] == "PESSOA":
                    cid = r["id"]
                    assert cid not in pessoas
                    assert set(r["pecas"]) == set(PECAS)
                    pessoas[cid] = {}
                    for p, d in r["pecas"].items():
                        pessoas[cid][p] = d["campos"]
                elif r["tipo"] == "FIM":
                    fim += 1

        assert fim == 1 and meta is not None
        assert meta["pessoas"] == len(pessoas)
        assert meta["campos"] == sum(
            len(campos)
            for pecas in pessoas.values()
            for campos in pecas.values()
        )
        assert meta["rollback_ok"] and meta["morde"]
        return meta, pessoas

    ma, a = carregar(arq_a)
    mb, b = carregar(arq_b)

    for campo in (
        "empresa", "competencia", "hora", "banco_entrada",
        "universo", "chave_verificacao"
    ):
        if ma[campo] != mb[campo]:
            print("VERMELHO BASE_DIFERENTE", campo)
            return 1

    diffs = diferencas(a, b)
    for d in diffs:
        print(*d)

    iguais = (
        not diffs
        and ma["txt_global"] == mb["txt_global"]
        and ma["erros"] == mb["erros"]
        and not ma["erros"]
    )

    print("PESSOAS", len(a), len(b))
    print("DIFERENCAS", len(diffs))
    print("TXT_GLOBAL_IGUAL", ma["txt_global"] == mb["txt_global"])
    print("ERROS_ANTES", ma["erros"])
    print("ERROS_DEPOIS", mb["erros"])
    print("VERDE" if iguais else "VERMELHO") [nao verificado]
    return 0 if iguais else 1


def fotografia_banco(connection):
    """
    Contagem e impressão do conteúdo das tabelas.
    Somente hashes e contagens saem da consulta.

    A impressão de entrada normaliza exclusivamente o carimbo
    calculado_em dos dois snapshots que sombra.sh repõe.
    bin/sombra.sh:151-164
    app/inteligencia/models.py:81-103
    """
    exata = {}
    entrada = {}

    with connection.cursor() as c:
        c.execute("""
            SELECT schemaname, tablename
            FROM pg_tables
            WHERE schemaname IN ('juliani', 'public')
            ORDER BY 1, 2
        """)
        tabelas = c.fetchall()

        for schema, tabela in tabelas:
            q = ".".join(
                connection.ops.quote_name(n) for n in (schema, tabela)
            )

            expr = "to_jsonb(t)"
            if schema == "juliani" and tabela == "inteligencia_metricasnapshot":
                expr = """
                    CASE WHEN t.chave IN
                        ('esmeril_espelho', 'esmeril_lavra_de_prod')
                    THEN to_jsonb(t) - 'calculado_em'
                    ELSE to_jsonb(t) END
                """

            c.execute(f"""
                SELECT count(*),
                       md5(coalesce(string_agg(a, '' ORDER BY a), '')),
                       md5(coalesce(string_agg(b, '' ORDER BY b), ''))
                FROM (
                    SELECT md5(to_jsonb(t)::text) a,
                           md5(({expr})::text) b
                    FROM {q} t
                ) s
            """)
            n, exato, normalizado = c.fetchone()
            nome = schema + "." + tabela
            exata[nome] = [n, exato]
            entrada[nome] = [n, normalizado]

    return exata, entrada


def medir_tempo(empresa, mes, ano, agora):
    from colaboradores.models import Colaborador
    from django.db import transaction
    from folha.export import competencia_fechada_para_celula
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.models import Batida
    from ponto.registro_batida import registrar_batida, canal_da_batida
    from ponto.services.fechamento import (
        competencia_trancada, recalcular_fechamento_mes
    )
    from django.utils import timezone

    cid = int(os.environ["O280_PESSOA_TEMPO"])
    colab = Colaborador.objects.get(pk=cid, empresa=empresa)

    dia = timezone.localdate(agora)
    assert janela_atual(dia, empresa) == janela_fechamento(
        mes, ano, empresa
    )
    assert not competencia_fechada_para_celula(
        empresa.pk, mes, ano, cid
    )
    assert not competencia_trancada(empresa.pk, mes, ano)

    ini, fim = janela_fechamento(mes, ano, empresa)
    assert ini + dt.timedelta(days=3) <= dia
    assert dia <= fim - dt.timedelta(days=3)
    assert not Batida.objects.filter(
        colaborador_id=cid,
        timestamp__gte=agora - dt.timedelta(minutes=6)
    ).exists()

    def batida():
        registro, conflito = registrar_batida(
            Colaborador.objects.get(pk=cid),
            agora, "E", "app", canal=canal_da_batida(None)
        )
        assert registro is not None and not conflito
        assert registro.criada_neste_toque

    def recalculo():
        n = recalcular_fechamento_mes(
            mes, ano, empresa_id=empresa.pk,
            colaborador_ids=[cid], propagar_falha=True,
            agora=agora
        )
        assert n == 1

    tempos = defaultdict(list)
    funcoes = {"batida": batida, "recalculo": recalculo}

    for repeticao in range(12):
        ordem = (
            ("batida", "recalculo") if repeticao % 2 == 0
            else ("recalculo", "batida")
        )
        for nome in ordem:
            with transaction.atomic():
                inicio = time.clock_gettime(time.CLOCK_MONOTONIC)
                funcoes[nome]()
                duracao = time.clock_gettime(time.CLOCK_MONOTONIC) - inicio
                assert duracao > 0
                transaction.set_rollback(True)
            if repeticao >= 2:
                tempos[nome].append(duracao * 1000)

    for nome, valores in tempos.items():
        emitir("TEMPO", porta=nome, id=cid, ms=valores,
               mediana=statistics.median(valores),
               p95=sorted(valores)[math.ceil(.95 * len(valores)) - 1])


def rodar():
    ler_env()

    import logging
    from django.apps import apps
    from django.conf import settings
    from django.db import connection, transaction
    from django.db.models import QuerySet
    from freezegun import freeze_time
    from colaboradores.models import Colaborador, Empresa
    from folha.export import (
        classificar_export, competencia_entregue,
        conteudo_do_txt, ler_fechamentos_export,
        montar_linhas_export, partes_da_linha, validar_layout_dominio
    )
    from ponto.models import DiaPago, FechamentoMensal
    from ponto.services.fechamento import (
        GUARDA_COMPETENCIA, recalcular_fechamento_mes,
        universo_da_competencia
    )
    from relatorios.pdf_espelho import _coletar_dados_espelho_mes

    assert settings.SETTINGS_MODULE == "config.settings.sombra"
    assert connection.schema_name == "juliani"

    with connection.cursor() as c:
        c.execute("SELECT current_database()")
        assert c.fetchone()[0] == "sombra"

    ano, mes = map(int, os.environ["O280_COMP"].split("-"))
    eid = int(os.environ["O280_EMPRESA"])
    hora = os.environ["O280_HORA"]
    assert (ano, mes) in (
        (2026, 10), (2026, 11), (2026, 12), (2027, 1)
    )
    assert os.environ["O280_CHAVE"]

    erros = Counter()
    permitidos = {
        "mensal", "motor", "oraculo", "universo", "furos",
        "gravado", "resumo", "dias", "tipo_escala", "escala",
        "anomalias_mes", "entradas_turno_aberto", "carimbo_convencao",
        "veredito", "linhas", "partes", "linha", "entra",
        "status", "motivo", "detalhe", "travas_aprovacao",
        "reg", "rubrica", "valor", "competencia", "decimal", "float",
        "data", "batidas", "turnos", "rubricas", "pago_h",
        "minutos_realizados", "he_fora_da_janela",
        "precedencia", "orfa", "razao_orfa", "procedencia"
    }
    for modelo in apps.get_models():
        permitidos.update(f.attname for f in modelo._meta.concrete_fields)

    # Registra erros por tipo, sem publicar conteúdo das mensagens.
    class ContadorLog(logging.Handler):
        def emit(self, record):
            if record.levelno >= logging.ERROR:
                if record.exc_info:
                    tipo = record.exc_info[0].__name__
                elif isinstance(record.msg, str) and record.msg.startswith(
                    "dia_pago oraculo:"
                ):
                    tipo = "lavra_oraculo"
                elif isinstance(record.msg, str) and record.msg.startswith(
                    "dia_pago:"
                ):
                    tipo = "lavra_motor"
                else:
                    tipo = "erro_registrado"
                erros[tipo] += 1

    raiz = logging.getLogger()
    raiz.handlers[:] = [ContadorLog()]
    for logger in logging.Logger.manager.loggerDict.values():
        if isinstance(logger, logging.Logger):
            logger.handlers[:] = []
            logger.propagate = True

    with freeze_time(hora):
        from django.utils import timezone
        agora = timezone.now()
        empresa = Empresa.objects.get(pk=eid)
        antes, entrada = fotografia_banco(connection)

        if os.environ.get("O280_MODO") == "tempo":
            medir_tempo(empresa, mes, ano, agora)
            depois, _ = fotografia_banco(connection)
            assert antes == depois
            emitir("FIM")
            return

        pessoas = {}
        lavras = defaultdict(lambda: defaultdict(list))
        furos = {}
        mordeu = False

        with transaction.atomic():
            with connection.cursor() as c:
                c.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )

            entregue = competencia_entregue(eid, mes, ano)
            universo = set(universo_da_competencia(
                mes, ano, eid
            ).values_list("pk", flat=True))

            gravados = {
                f.colaborador_id: campos_modelo(f)
                for f in ler_fechamentos_export(empresa, mes, ano)
            }

            # Porta efetivamente usada pelo TXT.
            lidos = recalcular_fechamento_mes(
                mes, ano, empresa_id=eid,
                somente_leitura=True, retornar_objeto=True,
                coletar_furos=furos, agora=agora,
                propagar_falha=True
            )

            # A guarda desta cópia só enumera 09/2026.
            # app/ponto/services/fechamento.py:39-40
            assert (mes, ano) not in GUARDA_COMPETENCIA

            # Captura SOMENTE a última fronteira de escrita do DiaPago.
            # app/ponto/services/dia_pago.py:381-383
            def capturar_delete(qs):
                if qs.model is not DiaPago:
                    raise RuntimeError("delete_inesperado")
                return 0, {}

            def capturar_insert(qs, objetos, *args, **kwargs):
                if qs.model is not DiaPago:
                    raise RuntimeError("insert_inesperado")
                objetos = list(objetos)
                for obj in objetos:
                    assert obj.colaborador_id in universo
                    assert (obj.mes, obj.ano) == (mes, ano)
                    assert obj.versao in ("motor", "oraculo")

                    dados = campos_modelo(obj)
                    dados["lavrado_em"] = agora
                    gaveta = lavras[obj.colaborador_id][obj.versao]
                    gaveta.append(dados)
                return objetos

            with patch.object(QuerySet, "delete", capturar_delete):
                with patch.object(QuerySet, "bulk_create", capturar_insert):
                    apurados = recalcular_fechamento_mes(
                        mes, ano, empresa_id=eid,
                        somente_leitura=True, retornar_objeto=True,
                        lavrar_dias_pagos=True, agora=agora,
                        propagar_falha=False
                    )

            if set(lidos) != universo:
                erros["universo_leitura"] += len(set(lidos) ^ universo)

            if set(apurados) != universo:
                erros["universo_lavra"] += len(set(apurados) ^ universo)

            # TXT: reproduz as entradas da porta de emissão.
            # app/folha/views.py:262-314
            abertos = {
                cid: f["turnos_abertos"] for cid, f in gravados.items()
            }
            objetos = list(lidos.values())
            itens = classificar_export(
                empresa, mes, ano, fechamentos=objetos,
                abertos_gravados=abertos
            )
            vereditos = {item["colaborador_id"]: item for item in itens}
            diag

[truncado em 20000 de 32646 caracteres]

## 30/12 00:18 · sessao 7ecddcccb1e8 · ESCOPO-POR-BASE · construtor · origem=Code

**ESCOPO-POR-BASE — Peça B, passada 2 de 3.** Diff escrito na cópia, sem commit, dentro dos dois tetos. [nao verificado]

### Numstat contra a base `8b06afe5fd1e17320988da8f02dcde7dbf221f6d`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/colaboradores/services/contas_setores.py` | 6 | 1 |
| `app/core/views_contas_setores.py` | 98 | 52 |
| `app/static/js/contas-setores.js` | 70 | 17 |
| `app/templates/core/config/_contas_setores_contas.html` | 34 | 43 |
| `app/templates/core/config/contas_setores.html` | 12 | 12 |
| **Produto** | **220/220** | **125** |
| `app/core/tests/test_contas_setores_sombra.py` | 58 | 70 |
| `app/core/tests/test_contas_setores_tela.py` | 71 | 20 |
| `app/core/tests/test_smoke_contas_setores.py` | 41 | 32 |
| **Testes** | **170/170** | **122** | [nao verificado]

### Cura construída

- Fotografia compartilhada pelo alto, faixa e quadros, com aliases em lote. `app/core/views_contas_setores.py:331`, `app/colaboradores/services/contas_setores.py:173`.
- Cinco pílulas, busca e praça, compatibilidade dos endereços antigos. `app/core/views_contas_setores.py:34`, `:411`.
- Conversão coletiva, previsão e classificação com `esperado`, inclusive por arraste. `app/core/views_contas_setores.py:590`, `:642`, `app/static/js/contas-setores.js:150`.
- Cinco quadros, criação pelo +, Vincular na linha e aviso com Desfazer conforme a trilha. `app/templates/core/config/_contas_setores_contas.html:5`, `:25`, `:29`, `app/core/views_contas_setores.py:674`.

### REDs e mutantes para a sessão

Todos os resultados de execução permanecem **[nao verificado]**.

| RED | Teste e defeito a plantar | [nao verificado]
|---|---|
| R1 | `test_contas_setores_tela.py:58` — converter criando outro User, perdendo a identidade original. |
| R2 | `test_contas_setores_sombra.py:360` — duplicar a conta ligada a duas praças. |
| R3 | `test_contas_setores_tela.py:184` — incluir conta em preparação nas Bloqueadas. |
| R4 | `test_contas_setores_sombra.py:184` — substituir a leitura em lote por consultas individuais de alias. |
| R5 | `test_contas_setores_tela.py:244` — suprimir o motivo das contas impedidas. |
| R6 | `test_contas_setores_tela.py:244` — deixar de repassar `esperado` ao escritor. |
| R7 | `test_contas_setores_tela.py:275` — aumentar o limite da busca para 50. |
| R8 | `test_contas_setores_tela.py:58`, `:275` — oferecer Desfazer sempre, inclusive depois do inverso ou do encerramento de cobertura. |
| R9 | `test_contas_setores_sombra.py:160`, `:360` e `test_smoke_contas_setores.py:139`, `:278` — perder `app=1` nos endereços. |
| R10 | `test_contas_setores_tela.py:128` — retirar a guarda de superusuário. |
| R11 | `test_smoke_contas_setores.py:278` — ultrapassar a largura disponível em 375 px. O roteiro cobre as duas cascas nas três larguras e o clique duplo. |

### Testes antigos ajustados [nao verificado]

**`app/core/tests/test_contas_setores_tela.py`**

- R1_R40 (`:58`) — conversão coletiva, identidade, alias e direitos.
- R4_R5_R28_R29_R30_R31_R32_R37 (`:154`) — novos filtros e contadores.
- R33_R34_R35_R36 (`:184`) — Paradas, Bloqueadas e preparação.
- R38 (`:224`) — comparação na gaveta.
- R41_R44 (`:244`) — motivos das recusas e previsão do código.

**`app/core/tests/test_contas_setores_sombra.py`**

- R2 (`:122`) — identidade na linha e último acesso na gaveta.
- R5_R6 (`:160`) — destino Campo e compatibilidade dos filtros.
- R6 (`:184`) — consultas reais com 3 e 30 contas adicionais completas.
- U1 (`:307`) — código e comparação na gaveta.
- U2 (`:330`) — fechamento dos módulos.
- U3 (`:360`) — cinco pílulas, partição e unicidade das contas.
- U4 (`:394`) — código definitivo e alias.
- U5 (`:420`) — comparação Em parte na gaveta.
- U6 (`:433`) — apresentação de integrais e indefinidas.
- U7 (`:449`) — ganhos e perdas conferidos na gaveta.

**`app/core/tests/test_smoke_contas_setores.py`**

- R9_U9 (`:139`) — quadros, gaveta e três larguras.
- R41_R45 desktop e aplicativo (`:278`) — reunidos no percurso das duas cascas em 1920, 1366 e 375 px.
- `test_desktop` (`:444`) — novo seletor da abertura da gaveta.
- `test_app_mobile` (`:447`) — novo seletor da abertura da gaveta.

### O que ficou de fora

- **RED específico do arraste da faixa no navegador.** O gesto compartilhado está construído, mas faltou esse percurso adicional dentro das 170 linhas de testes. `app/static/js/contas-setores.js:7`, `:178`.
- Gaveta e limpezas do item 10 reservadas à passada 3. A gaveta atual ainda atualiza a lista por GET depois dos seus atos. `app/templates/core/config/contas_setores.html:100`.

### Para a passada 3

| Ponto de continuidade | Onde |
|---|---|
| Fotografia e contexto da listagem | `app/core/views_contas_setores.py:331`, `:411` |
| Gaveta atual | `app/core/views_contas_setores.py:484` |
| Porta única e resposta inline | `app/core/views_contas_setores.py:615`, `:674` |
| Aviso com Desfazer | `app/templates/core/config/_contas_setores_contas.html:6` |
| Quadro e linha Vincular | `app/templates/core/config/_contas_setores_contas.html:25`, `:29` |
| Gesto compartilhado | `app/static/js/contas-setores.js:7` |

A análise sintática Python passou nos cinco arquivos Python alterados e `git diff --check` passou. Sem suíte, navegador ou mutantes executados. Sintaxe JavaScript e renderização Django **[nao verificado]**, por indisponibilidade dos respectivos executáveis no ambiente de construção. [nao verificado]

**Entregue ao Code para RED-CERTO e verificação.**

## 30/12 00:16 · sessao 0bff29c55bdb · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 4 | proximo: segunda volta do construtor | onde: app/ponto/turnos.py:1359

**1. Os quatro pontos anteriores**

- **31 — vínculo:** fechado no caso original. O vão de 2 h chega ao juiz, que encontra vínculos diferentes. Resultam 240 min em cada dia. `app/ponto/turnos.py:1356,401`
- **32 — teto:** fechado no caso original. De 01:00 do dia 20 até 04:00 do dia 21 são 27 h. O juiz separa antes da absorção. Resultam 1.320 e 180 min. `app/ponto/turnos.py:1357,402`
- **Cadastro:** permanece a leitura dos 180 minutos. No caso 14, os desvios externos são de 1 minuto cada, preservando os papéis da ata e os pares de 359 e 60 min. `app/ponto/turnos.py:1753`, `app/ponto/tests/test_o280_bateria_da_lei.py:6504`
- **33 — competência:** fechado nesse caso. A última batida global no dia 24 confirma a saída das 10:00 do dia 20, mesmo consultando até dia 20. Ambas as consultas dão 540 min naquele dia. `app/ponto/calculador/dia_e_pares.py:108`, `app/ponto/turnos.py:1172`

**Bloqueios remanescentes**

- **B1 — O280.** Repetir o caso 31 com `Si` às 02:00 e `Ei` às 04:00. Mesmo após o juiz mandar separar, `is_intervalo` absorve ambas as marcas. Saem 480 min no dia 20, contra 240/240. `app/ponto/turnos.py:1359-1363,1406-1411`
- O mesmo defeito no caso 32, marcando a saída das 23:00 e a volta das 01:00 como intervalo, deixa o segundo par aberto. `app/ponto/turnos.py:1486-1492`
- **B2 — O280.** Sem marcos, dia 20 `01:00 E, 08:00 S, 12:00 E`; dia 21 `00:00 S, 02:00 E, 04:00 S`. A regra dá 1.140/120 min. O pareador absorve a segunda pausa contando desde 12:00. O juiz posterior recebe o bloco inteiro e atribui seus 840 min ao dia 20, totalizando 1.260/0. `app/ponto/turnos.py:1356`, `app/ponto/calculador/dia_e_pares.py:59-87`
- **B3 — entrega obrigatória.** A linha da dívida ainda conserva a espera anterior, sem registrar a migração dos leitores para a fatia 13, exigida pelo aval. `app/docs/BACKLOG.md:2443`, `x_3_aval.txt:5`

**2. Dependência dos 180 minutos**

O aval exige independência da conta do v2 e reserva o cadastro à fatia 4. A leitura da constante pode esperar essa fatia. A decisão específica da sessão consta do relato fornecido. `x_3_aval.txt:5-7`

**3. Leitores atuais**

- `cont_max_s` preserva o argumento recebido quando `jornada_v3=False`. `app/ponto/turnos.py:1219`
- O prazo mantém a entrada mais 26 h e as mesmas comparações. A atribuição encadeada marca os dois objetos igualmente. `app/ponto/turnos.py:1351-1359`
- Com `separadores_v3=None`, cada iteração conserva o `intra_max_s` recebido, inclusive zero. `app/ponto/turnos.py:1788`
- Os leitores antigos conservam o caminho padrão por leitura do código. `app/ponto/turnos.py:1467,1537-1540,1915`

**4. Mapas**

A porta preenche todos os minutos das batidas e todos os dias das células e marcas, inclusive dias sem vínculo, cujo dono é `None`. `app/ponto/turnos.py:1866,1894-1896`, `app/ponto/calculador/dia_e_pares.py:26-35`

Entrada real que provoque chave ausente [nao verificado]. Uma alimentação incompleta desses mapas provocaria exceção e interromperia o lote inteiro antes da impressão. `app/ponto/turnos.py:1354-1356`, `app/ponto/calculador/dia_e_pares.py:109`, `app/ponto/management/commands/diff_calculador.py:74`

**5. Invariantes**

- Repetição idêntica por PK e embaralhamento são neutralizados pela deduplicação e ordenação. `app/ponto/calculador/dia_e_pares.py:18-23`
- A recuperação de saída remove o turno consumido e o pareador de pausas reserva as marcas utilizadas. `app/ponto/turnos.py:1097-1101,795-884`
- A soma entre recortes com alimentação idêntica decorre do filtro pelo dia julgado. Invariância geral com históricos diferentes [nao verificado]. `app/ponto/calculador/dia_e_pares.py:66-87`

**6. Prova e fila**

- Os 14 mutantes caíram com `certo=sim`. O subcaso exato de cada queda está [nao verificado]. `x_5_prova.txt:4-17`
- F1 — O280, fatia 4. Retirar a dependência indireta do cadastro do v2. `app/ponto/turnos.py:1753`
- F2 — O280. Cobrir a consulta adicional por geradoras ausentes. `app/escala/alimentacao.py:164-168`
- F3 — O280. Conferir pontas exatas e ausência de pendências indevidas. O teste atual aceita qualquer pendência quando a esperada é vazia. `app/ponto/tests/test_o280_bateria_da_lei.py:6548-6550`
- F4 — Sessão. Suíte final, RED-CERTO, dinheiro na sombra e desempenho [nao verificado]. [nao verificado]

A porta nova consulta e imprime, sem caminho de gravação identificado. `app/ponto/management/commands/diff_calculador.py:63-79`  
Hash, ordem dos commits e teto acumulado [nao verificado]. A cópia não contém metadados Git [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:16 · sessao 1285d55842cf · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | lista 7 | proximo: resolver a renomeação durante a subida | onde: app/core/signals.py:108

**1. O bloqueio anterior fechou na classificação, mas permanece na renomeação.**

- Classificar pelo programa antigo após a migration grava `NULL`. Após o reload, código e nome anterior autenticam na mesma conta. app/colaboradores/migrations/0065_alias_da_conta.py:29, app/core/signals.py:108
- Vincular com classificação usa o mesmo escritor. Vincular conta já classificada não grava reserva. app/colaboradores/services/contas_setores.py:393, app/colaboradores/services/contas_setores.py:434
- **Contraexemplo bloqueante:** antes da migration, classificar JSP04 e renomear para SUP04 pelo admin antigo. A reserva própria permite essa mudança, conforme o lado anterior de x_3. app/core/admin.py:120, app/colaboradores/services/contas_setores.py:62
- A migration encontra SUP04 como código vigente e deixa JSP04 com `False`. app/colaboradores/migrations/0065_alias_da_conta.py:13
- Antes do reload, o admin antigo permite voltar para JSP04. A entrada antiga funciona. Após o reload, JSP04 é recusado, embora ninguém tenha retirado o alias. app/core/admin.py:120, bin/deploy.sh:295, app/core/signals.py:108
- Ocorrência em produção [nao verificado].

**2.** As linhas anteriores à migration recebem `False`. Somente a reserva não oficial correspondente ao username vigente de conta legada fora do Campo recebe `True`. Códigos, nomes históricos desatualizados, reservas órfãs e contas de campo permanecem `False`. app/colaboradores/migrations/0065_alias_da_conta.py:5, app/colaboradores/migrations/0065_alias_da_conta.py:29

**3.** O banco admite um alias `True` e outro `NULL`. A entrada aceita ambos, enquanto a projeção para a tela devolve apenas o primeiro. O escritor recusa adicionar outro alias enquanto qualquer um vigorar. Caminho regular que produza essa duplicidade [nao verificado]. app/colaboradores/models.py:780, app/core/signals.py:108, app/colaboradores/services/contas_setores.py:155, app/colaboradores/services/contas_setores.py:234

**4.** Tirar desativa ambos em uma atualização. No programa novo, a reativação da reserva existente exige `dar_alias`. O backend antigo ainda aceita o username original durante a coexistência ou após reversão do programa. app/colaboradores/services/contas_setores.py:368, app/colaboradores/services/contas_setores.py:379, app/core/signals.py:115

**5.** A autenticação segue a dona da reserva e sua senha. A atribuição de nome já reservado por outra conta é recusada, mesmo após retirada. A troca de titular conserva a identidade da conta. app/core/signals.py:104, app/colaboradores/services/contas_setores.py:56, app/colaboradores/services/contas_setores.py:401

**6.** Reverter somente o programa conserva a entrada pelo username real, mas perde a entrada pelos códigos e aliases distintos dele. O nome anterior retirado pode voltar a autenticar. app/core/signals.py:101, app/colaboradores/services/contas_setores.py:310, app/colaboradores/services/contas_setores.py:379

**7.** O teste da volta usa `/login/` real, com o INSERT antigo imitado. A migration é testada separadamente. O contraexemplo da renomeação passaria despercebido, assim como uma falha exclusiva da coexistência pelo admin ou API. app/api/tests/test_login_campos.py:165, app/colaboradores/tests/test_contas_setores_escritor.py:31, app/colaboradores/tests/test_contas_setores_escritor.py:794

**Lista da obra — 7 itens**

- 1. Alias legado com onze algarismos e restauração de nomes fora do formato. app/core/signals.py:102, app/colaboradores/services/contas_setores.py:351
- 2. Edição de CPF ainda pode alterar username de conta classificada com associação pessoal direta. app/colaboradores/views.py:1633
- 3. Reversão perde os novos nomes. Migration aborta diante de username vigente sem reserva própria. Estado das 32 contas [nao verificado]. app/colaboradores/migrations/0065_alias_da_conta.py:15
- 4. Prova integrada da migration, programa antigo e reload pelas três portas ainda falta. app/api/tests/test_login_campos.py:165
- 5. Hash, resultados da suíte e mutantes desta volta [nao verificado]. [nao verificado]
- 6. Equivalência do tempo de recusa [nao verificado]. app/core/signals.py:122
- 7. Restrição do banco não abrange alias `NULL` vigente. app/colaboradores/models.py:780

PERGUNTAS DE LEI: 0

## 30/12 00:10 · sessao a135f91529fb · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | respondidas pela lei 2 | sobem 0 | onde: CLAUDE.md:270 [nao verificado]

**1. Marca guardada sem dono**

- L-030 — «A BATIDA DE CHAO NUNCA E BARRADA EM RUNTIME». Exige preservar o fato e usar o escritor único. Não concede autoria por presunção. app/docs/LEIS.md:78.
- L-007 — «acao critica grava usuario, antes/depois e motivo». Fundamenta a regularização humana com trilha. app/docs/LEIS.md:65.
- L-080 — disciplina a chave de identificação e os horários. Não comprova quem realizou o toque. app/docs/LEIS.md:109.
- L-099 — «CADASTRO e BATIDA sao lista de admin, nao codigo». Responde pelo encaminhamento ao DP. app/docs/LEIS.md:124.
- Corte PWA — «fila offline com identidade dentro da mesma obra». app/docs/PROMPTS.md:1876.
- ENTRADA-DE-OBRA (3) — «CABE EM SAIDA QUE JA EXISTE? Lista ao DP, porta do admin [...] aviso simples». CLAUDE.md:270–272.
- Contrato aprovado — «Pendência antiga sem dono comprovado permanece para identificação segura». x_2_contrato_0800.md:36.

**DECIDIDO PELA LEI L-099 e ENTRADA-DE-OBRA (3) | contestável.** O DP trata o ponto faltante pelos mecanismos existentes. A pendência original permanece guardada, com orientação para procurar o DP. x_2_contrato_0800.md:36; CLAUDE.md:270–272.

- Porta existente — **Regularizar batidas — registro manual**, `colab_regularizar`, com permissão `regularizar_batida`, causa obrigatória, data e horários. app/colaboradores/urls.py:87; app/colaboradores/views.py:3329–3369.
- Serve mediante identificação da pessoa e confirmação do colaborador. A materialização passa pelo escritor único e conserva a justificativa. app/chamados/services/regularizacao_ext.py:37–75.
- Existe também **Resolver dia**, para fatos conhecidos pelo DP, dentro das condições próprias dessa porta. app/ponto/views.py:3600–3664; app/ponto/services/veredito_celula.py:618–621.
- Nenhuma dessas portas associa retroativamente o item anônimo do IndexedDB. Essa operação fica fora do contrato aprovado. x_2_contrato_0800.md:36.
- **RED R06 ampliado:** A nunca retorna ao aparelho, B entra, sincroniza e recarrega. Marca anônima permanece, aviso visível, nenhuma atribuição automática a B. app/static/pwa.js:113–175. Execução [nao verificado].

**2. Página antiga aberta com sessão trocada**

- L-030 e CLAUDE.md:124–125 determinam a admissão da batida de chão pela porta única. app/docs/LEIS.md:78.
- L-007 fundamenta a trilha da ausência de identidade. app/docs/LEIS.md:65.
- Corte PWA e contrato exigem conferir a identidade da fila, inclusive no servidor. app/docs/PROMPTS.md:1876; x_2_contrato_0800.md:36–37.

**DECIDIDO PELA LEI L-030 | contestável.** A hipótese procede para o toque direto cuja requisição seja autenticada e admitida. A API utiliza o colaborador da sessão vigente. A ausência da identidade deve entrar na trilha proposta. app/api/views_core.py:392–394,662–675; app/docs/LEIS.md:65.

A fila legada pode ser distinguida pelo marcador de liveness enviado pelo sincronizador, inclusive quando faltar o timestamp. Deve receber 409 e permanecer guardada enquanto a autoria estiver sem comprovação. app/static/pwa.js:143–175; x_2_contrato_0800.md:36–37.

**Comportamento da página v2 antiga:**

- 200 `ok` mostra sucesso. `ja_registrada` mostra aviso. `ignorada_intervalo` informa que o toque não foi registrado. app/templates/ponto/bater_ponto_v2.html:172–184.
- 400, 401, 403, 409 e 5xx mostram erro e liberam o botão, sem enfileirar. app/templates/ponto/bater_ponto_v2.html:397–400.
- Exceção de rede enfileira. Redirect abre o destino. JSON inesperado em 2xx mostra confirmação inconclusiva. app/templates/ponto/bater_ponto_v2.html:172–184,395–412.
- O sincronizador antigo apaga diante de 2xx com JSON ou 400. Conserva diante de 409, demais erros HTTP e falha de rede. app/static/pwa.js:158–179.
- Ressalva: a página antiga também contém token CSRF. A aceitação após troca de sessão efetiva é [nao verificado]. app/templates/ponto/bater_ponto_v2.html:102–103; app/config/settings/base.py:34–40.
- **RED R16 ampliado:** página antiga com sessão B, testar toque direto admitido com trilha de identidade ausente, fila legada retida por 409, recarga e proteção da página nova. app/api/views_core.py:392–394; app/static/pwa.js:143–179. Execução [nao verificado].

O contrato permite esse encaixe de transição. A página antiga ainda carregada tem as limitações acima. A quantidade de pessoas que efetivamente trocaram de sessão no mesmo aparelho é [nao verificado]. O risco potencial é de 55 pessoas, app/docs/BACKLOG.md:2835.

PERGUNTAS DE LEI: 0

## 30/12 00:09 · sessao 0ff3c7b20f36 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 1 | proximo: suíte inteira | onde: app/folha/views_gestao.py:286

1. **Hora — OK.** Faixa e lista apresentam a hora local do mesmo TXT. À 01:00 UTC de 26/09, ambas mostram 25/09 às 22:00. `app/folha/views.py:480`, `app/templates/folha/_gestao_txts.html:11`, `app/config/settings/base.py:95`.

2. **Tela normal — OK.** Eliminada a leitura descartada. Números, filtros e PDF continuam saindo do recorte do retrato. Permanecem as leituras necessárias ao frescor e ao detalhe da pessoa aberta. Nenhuma variável exclusiva das colunas é usada indevidamente. `app/folha/views_gestao.py:110`, `:137`, `:286`, `:302`, `:313`, `app/folha/retrato_folha.py:1655`.

3. **Colunas — OK.** Universo, situação, filtro, ordenação, total e abertura individual preservados. `app/folha/services/gestao_fechamento.py:53`, `:94`, `app/folha/views_gestao.py:178`, `:194`, `:215`.

4. **Leitores — OK.** Nenhum leitor restante dos elementos removidos encontrado, inclusive em comandos e templates. Permanece apenas o contador `universo`. `app/folha/views_gestao.py:215`, `:287`, `:306`.
   - A retirada de `situacao` da projeção inicial não introduz consulta por pessoa. O universo continua filtrado no SQL e `montar_resumos` carrega os cadastros completos. `app/folha/services/gestao_fechamento.py:62`, `app/ponto/services/fechamento.py:569`, `app/ponto/services/fechamento_lista.py:75`.

5. **Testes — OK com ressalva na lista.** Preservadas as perguntas funcionais pelos filtros e totais. O teste da abertura ficou mais forte, exigindo zero chamadas ao serviço. O teste do horário exige concordância na virada do dia. `app/folha/tests/test_gestao_situacao.py:85`, `:134`, `:189`, `:243`, `:406`, `app/folha/tests/test_k6_competencia_entregue.py:123`.

6. **Gravação — OK.** Nenhuma alteração de escrita ou do juiz da competência entregue. `app/folha/views.py:471`, `:480`, `app/folha/views_gestao.py:286`, `app/folha/services/gestao_fechamento.py:53`.

**LISTA (1)**

- R1_14 passou da conferência da partição calculada à conferência dos estados cadastrais. Perdeu a prova da antiga derivação, agora removida do produto. Sem impacto funcional. `app/folha/tests/test_gestao_situacao.py:308`.

**Limite da prova:** `git show --stat HEAD` indisponível porque a cópia não contém repositório Git. Hash, execução dos testes, mutantes e equivalência visual [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:06 · sessao ca9b66a0a796 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | perguntas de lei 2 | proximo: RED da fatia 1, depois das contas | onde: app/docs/BACKLOG.md:2835

### 1. MAPA CURTO — comportamento atual

**Entrada comum**

- Os dois dashboards apontam para `/ponto/bater-v2/`. A rota `/ponto/bater/` usa a triagem. Não encontrei chamada de produção que renderize diretamente `bater_ponto.html`. `app/templates/core/dashboard_colaborador.html:39`, `app/templates/core/dashboard_colaborador_v2.html:31`, `app/ponto/urls.py:12-13`, `app/ponto/views.py:376-378`.
- As três telas herdam `base.html`, a triagem por intermédio de `base_triagem.html`. Ambas as cascas carregam `pwa.js`. `app/templates/ponto/bater_ponto_v2.html:1`, `app/templates/ponto/bater_ponto.html:1`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/templates/base.html:20`, `app/templates/base_app.html:20`.
- A API existe em dois kernels. A construção precisa cobrir ambos, inclusive porque a configuração de teste usa `api.urls`. `app/api/urls_core.py:14`, `app/api/urls.py:67`, `app/config/urls_ci.py:18`.

| Tela | Situação | Destino e resultado visível hoje |
|---|---|---|
| V2 | Rede | API → `registrar_batida` → banco. Mostra mensagem do servidor. `app/templates/ponto/bater_ponto_v2.html:391-397`, `app/api/views_core.py:662-669` |
| V2 | Sem rede | IndexedDB, após obter selfie. Mostra salva no celular. `app/templates/ponto/bater_ponto_v2.html:415-422` |
| V2 | 400/500 | Toast de erro, botão liberado, nenhuma pendência criada. `app/templates/ponto/bater_ponto_v2.html:397-400` |
| V2 | Sessão trocada | API usa colaborador autenticado no envio. A autoria original não acompanha o toque. `app/api/views_core.py:392-395` |
| V2 | Sem câmera | `garantirRequisitos` interrompe o fluxo e pede selfie. `app/templates/ponto/bater_ponto_v2.html:332-337` |
| Antiga | Rede | POST para formulário, via fetch, chegando ao ramo web de registro. `app/templates/ponto/bater_ponto.html:529-538`, `app/ponto/views.py:369-375` |
| Antiga | Sem rede | Abre câmera offline, confirmação guarda no IndexedDB. `app/templates/ponto/bater_ponto.html:565-604` |
| Antiga | 400/500 | Falha HTTP entra na fila, com feedback local. `app/templates/ponto/bater_ponto.html:539-554` |
| Antiga | Sessão trocada | Formulário e fila usam identidade da sessão receptora. `app/ponto/views.py:266-269`, `app/static/pwa.js:140-155` |
| Antiga | Sem câmera | Mostra câmera indisponível. A confirmação ainda depende de `canvas.toBlob`. `app/templates/ponto/bater_ponto.html:571-597` |
| Triagem | Rede | `form.submit()` → `ramo_registrar_es` → porta única, usando hora do servidor. `app/templates/ponto/triagem/apto.html:213-235`, `app/ponto/services/triagem_batida.py:645,721-734` |
| Triagem | Sem rede | Confirmação da foto → IndexedDB → mensagem local → dashboard após três segundos. `app/templates/ponto/triagem/apto.html:282-298` |
| Triagem | 400/500 | Navegação recebe a resposta HTTP, sem recuperação pela fila. `app/templates/ponto/triagem/apto.html:235` |
| Triagem | Sessão trocada | POST resolve o colaborador atual. `app/ponto/views.py:266-289` |
| Triagem | Sem câmera | Online libera a batida. Offline esconde a confirmação. `app/templates/ponto/triagem/apto.html:161-164,252-256` |

- Nas três telas, o sincronizador apaga a marca ao receber 2xx com JSON ou 400. A interface mostra quantidade pendente e estado da conexão. `app/static/pwa.js:158-201`.
- O risco informado é de 55 pessoas, com 46 usuários do navegador do iPhone. O desfecho do 500 observado e perdas efetivas são [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 2. CENSO FECHADO na cópia

| Recurso | Leitores e escritores encontrados |
|---|---|
| IndexedDB | `abrirDB`, banco `juliani-offline`, versão 2, stores `batidas_pendentes` e `config`. `app/static/pwa.js:48-60` |
| Escrita da fila | Somente `registrarBatidaOffline`. Cinco chamadas distribuídas pelas três telas. `app/static/pwa.js:107-124`, `app/templates/ponto/bater_ponto_v2.html:402,415`, `app/templates/ponto/bater_ponto.html:543,597`, `app/templates/ponto/triagem/apto.html:282` |
| Leitura | `sincronizarBatidas` faz `getAll`; `atualizarIndicadorOffline` faz `count`. `app/static/pwa.js:126-136,185-194` |
| Exclusão | Duas chamadas `delete(b.id)`, nos ramos 2xx e 400. `app/static/pwa.js:158-175` |
| Gatilhos | Inicialização, evento `online`, mensagem do SW. `app/static/pwa.js:16,320-328` |
| SW sync | Delega às páginas abertas ou emite notificação. Nenhum agendamento de `sync-batidas` encontrado na cópia. `app/static/sw.js:112-132` |
| Cache | Instalação preenche quatro estáticos. Ativação elimina caches de versão diferente. `app/static/sw.js:1-24` |
| Exclusões HTTP | POST, PUT, PATCH, DELETE passam direto. Login, logout, admin e onboarding usam rede. `app/static/sw.js:33-43` |
| Navegações GET | Rede primeiro, fallback sem escrita no cache. `app/static/sw.js:45-51` |
| Outros GET | `/static/` cache-first. `/` e `/ponto/bater/` network-first com escrita quando não são navegações. Demais GET usam fallback sem escrita. `app/static/sw.js:54-85` |
| Registro do SW | Produção em `pwa.js`. Registro adicional no teste Chromium. `app/static/pwa.js:14`, `app/core/tests/test_smoke_chromium.py:307` |
| Versão | Hash dos arquivos governados, TTL de 30 segundos, ETag. `app/core/views.py:538-595` |

**Identificador atual.** O `id` autoincremental do IndexedDB fica no aparelho. O servidor não o recebe. A deduplicação usa colaborador, tipo e janela temporal, seguida da chave única colaborador/timestamp. `app/static/pwa.js:54,140-162`, `app/api/views_core.py:532-548`, `app/ponto/registro_batida.py:188-205`, `app/ponto/models.py:111`.

### 3. IDENTIDADE NA FILA — proposta

- Gravar o identificador opaco e estável da origem autenticada, assinado pelo servidor, mais UUID do toque, instante original, gap, tipo, foto opcional e GPS. Reaproveitar a store existente. `app/static/pwa.js:50-58,107-124`, `app/docs/PROMPTS.md:1876`.
- O servidor confere assinatura e correspondência com o colaborador autenticado antes de qualquer dedup ou escrita. A identidade continua válida após novo login da mesma pessoa. Acrescentar a conferência aos dois kernels. `app/api/views_core.py:392-395`, `app/api/views.py:413`.
- A pendência de A permanece quando B entra. B recebe aviso genérico de pendência de outra conta, sem acesso à foto, hora ou identidade de A. `app/static/pwa.js:126-155`, `app/docs/BACKLOG.md:2125`.
- Marca antiga sem dono fica retida para identificação comprovada. A sessão atual jamais preenche o dono retroativamente. `app/static/pwa.js:113-119`, `app/docs/PROMPTS.md:1876`.
- Se A nunca voltar, a marca permanece retida e a situação fica visível. A autoridade para encerrar esse caso exige a pergunta de lei 1. `app/docs/BACKLOG.md:2125`, `CLAUDE.md:124-125`.
- Persistência absoluta contra limpeza do navegador ou descarte pelo iOS é [nao verificado]. O pedido de armazenamento durável atual é best-effort. `app/static/pwa.js:420-430`.

### 4. CASCA SEM REDE

- Guardar documento neutro, JS, CSS e dependências locais necessárias ao toque. Dados do posto, histórico, nome e HTML autenticado vêm da rede ou ficam ausentes. `app/docs/PROMPTS.md:1876`, `app/static/sw.js:1-8`.
- Instalar a casca neutra previamente. Usar nos fallbacks das navegações `/`, `/ponto/bater-v2/` e `/ponto/bater/`, preservando o botão e os endereços das telas. `app/static/sw.js:45-79`, `app/ponto/urls.py:12-13`.
- Eliminar a recarga destrutiva sem rede nos três gatilhos: cinco minutos, `pageshow` e `controllerchange`. `app/templates/ponto/bater_ponto_v2.html:368-373`, `app/static/pwa.js:32-45,418`.
- O achado documentado de 12/11 foi C1: a navegação retorna antes de guardar o documento. Já existia antes da v6. `app/docs/RELATO-ARQUIVO.md:46621`.
- `redirected=true` integra os casos investigados no iPhone. Sua responsabilidade específica pelo travamento é [nao verificado]. `app/docs/PROMPTS.md:2148`.
- RED com navegação redirecionada e sessão expirada. Servir o fallback neutro como resposta própria, impedindo o armazenamento de resposta pessoal ou redirecionada. `app/static/sw.js:45-79`.
- Usar a chave versionada `juliani-<build>`, incluindo os novos recursos em `STATIC_CACHE` e `GOVERNADOS_PELO_SW`. Eliminar as cópias legadas de HTML e testar a migração. `app/static/sw.js:1-24`, `app/core/views.py:542-575`, `app/core/tests/test_sw_casca_versao.py:43-44`.

### 5. DESFECHO — contrato proposto

Persistir o toque confirmado antes do primeiro envio, preservando o UUID e o instante em todos os retries. Só anunciar registro local após sucesso da transação IndexedDB. `app/static/pwa.js:107-124`, `CLAUDE.md:124-125`.

| Resposta | Destino da marca | Frase proposta |
|---|---|---|
| 200 `ok`, recibo correspondente | Sai | Registro confirmado. |
| 200 `ja_registrada`, recibo correspondente | Sai | Este registro já foi confirmado. |
| 200 `ignorada_intervalo` | Fica, requer revisão | Este toque não foi registrado. Aguarda revisão. |
| 400 | Fica, com motivo | Batida guardada. O servidor recusou o envio. |
| 401 | Fica | Entre novamente na sua conta para enviar. |
| 403 | Fica | Batida guardada. Envio recusado. |
| 409 | Fica | Batida guardada. Aguarda identificação ou revisão. |
| 5xx | Fica | Batida guardada. Tentaremos enviar novamente. |
| Tempo esgotado | Fica | Batida guardada. Confirmação pendente. |
| JSON inválido, redirect ou resposta inesperada | Fica | Batida guardada. Confirmação pendente. |

Fundamento da matriz: `app/static/pwa.js:158-179`, `app/api/views_core.py:404-426,539-548,678-690,805-816`, `app/templates/ponto/bater_ponto_v2.html:192-205`, `app/docs/BACKLOG.md:2677`.

**Idempotência.** Proposta de recibo persistente com chave única `(colaborador, UUID do toque)`, associado à batida efetivamente registrada ou reutilizada. Conferência anterior à deduplicação temporal e à autoridade de tipo, sob transação serializada. O recibo e a escrita da batida precisam sobreviver juntos à perda da resposta. `app/api/views_core.py:511-605`, `app/ponto/registro_batida.py:171-235`.

O recibo também cobre uma batida reutilizada pela deduplicação existente. Isso evita reapuração de um mesmo pedido em outro dia. Nenhum modelo de recibo dessa espécie foi identificado na cópia. `app/ponto/models.py:12-111`, `app/ponto/services/resposta_batida.py` [nao verificado].

### 6. CHAVE QUE DESLIGA

- Proposta de chave em settings, seguindo o mecanismo existente de configuração. `app/config/settings/base.py:160-167`.
- `service_worker` incorpora seu estado à versão servida. O SW desativa a nova navegação offline. A página conserva sincronização, recibos, conferência de autoria e IndexedDB. `app/core/views.py:551-595`.
- Ensaiar ligado → desligado → ligado, com pendências em cada passagem e confirmação posterior pelo dono. `app/static/pwa.js:107-179`, `app/docs/RELATO-ARQUIVO.md:46629`.
- Uma mudança no servidor só chega ao aparelho isolado quando ele reconectar. `app/static/pwa.js:17-26`.

### 7. TESTE SEM REDE — risco maior [nao verificado]

**Dá para construir a prova na pista, pela arquitetura da cópia. A execução efetiva na pista é [nao verificado].**

- A imagem declara Node e Chromium. A pista executa a suíte Django dentro do contêiner ligado à `pista_net`. `app/Dockerfile:21-33`, `bin/pista_roda.sh:83-91`.
- Já existe HTTP local real com porta efêmera em `127.0.0.1`, usando `NavegadorComPortas`. O teste encaminha as requisições ao Django. `app/core/tests/navegador_com_portas.py:97-116,141-147`.
- O instrumento atual injeta `SEM_SERVICE_WORKER`, desativando justamente o recurso em questão. O teste de fallback roda o SW real em Node com rede e cache simulados. `app/core/tests/navegador_com_portas.py:124-129`, `app/core/tests/test_smoke_chromium.py:60`, `app/core/tests/test_sw_offline_fallback.py:11-14,33-44`.
- Adaptar o instrumento para permitir SW ativo, sessão real do navegador e atendimento HTTP pela porta de teste. O helper atual omite o cabeçalho Cookie do navegador. `app/core/tests/navegador_com_portas.py:101-105,124-147`.
- Cortar as conexões HTTP da origem de teste sem simular a resposta do SW. Esperar `controller` ativo, tocar, recarregar, verificar IndexedDB, restaurar rede e contar batidas no banco de teste. Reutilizar o driver Chromium. `app/core/tests/smoke_feriado_chromium.js:338-367`, `app/core/tests/navegador_com_portas.py:46-77`.
- Prova inicial obrigatória: clique morto e recarga branca reproduzidos no Chromium. Aceite final adicional em iPhone, modo avião, nas duas cascas, pois Chromium não comprova comportamento Safari. `app/docs/RELATO-ARQUIVO.md:46621`, `app/docs/LEIS.md:101`.
- Não há necessidade demonstrada de publicar porta externa nem mudar a infraestrutura da pista. A permissão efetiva de abrir socket no executor remoto é [nao verificado]. `bin/pista_roda.sh:83-91`, `app/core/tests/navegador_com_portas.py:141`.

### 8. MATRIZ RED — antes da cura

| RED | Resposta exigida | Testemunha |
|---|---|---|
| R01 — Marca sem rede | Permanece atribuída à origem | `app/static/pwa.js:113-119` |
| R02 — HTTP 400 | Permanece com motivo visível | `app/static/pwa.js:166-175` |
| R03 — HTTP 500 antes da escrita | Permanece e reenvia | `app/templates/ponto/bater_ponto_v2.html:397-400` |
| R04 — Câmera negada, ausente ou sem resposta | Marca guardada, foto ausente | `app/api/views_core.py:436-452` |
| R05 — A sai, B entra | Nenhuma escrita para B | `app/api/views_core.py:392-395` |
| R06 — Pendência antiga sem dono | Retida, sem atribuição automática | `app/static/pwa.js:113-119` |
| R07 — Duplo envio concorrente | Uma batida e o mesmo recibo | `app/ponto/models.py:111` |
| R08 — 500 depois da escrita | Retry devolve recibo sem nova batida | `app/ponto/registro_batida.py:188-205` |
| R09 — Virada do dia | Instante do toque e jornada correspondente | `app/api/views_core.py:552-557` |
| R10 — Relógio errado | Guardar original e aplicar autoridade de hora com trilha | `app/api/hora_do_aparelho.py:124-154` |
| R11 — 200 ignorada | Marca retida e desfecho explícito | `app/api/views_core.py:678-690` |
| R12 — Clique offline e reload | Documento neutro utilizável | `app/static/sw.js:45-51` |
| R13 — Cache pessoal legado | Nenhum HTML de A apresentado a B | `app/static/sw.js:67-79` |
| R14 — Volta atrás | Casca desligada, fila preservada, autoria protegida | `app/docs/RELATO-ARQUIVO.md:46629` |
| R15 — 401/403/409, timeout e resposta torta | Pendência conservada, estado explícito | `app/static/pwa.js:158-179` |
| R16 — Versão antiga reconecta | Pendência legada protegida e atualização recebida | `app/static/pwa.js:17-26,158-175` |

### 9. TRÊS FATIAS — estimativa proposta

| Fatia | Arquivos previstos | Produto/teste/volta | Prova independente | [nao verificado]
|---|---|---:|---|
| F1 identidade e RED real | `app/static/pwa.js`, `app/api/views{,_core}.py`, porta `app/ponto/registro_batida.py`, modelo/recibo e migration, helper de navegador e testes | 160/230/1 | Autoria, legado, retry concorrente e RED da navegação |
| F2 casca | `app/static/sw.js`, `app/core/views.py`, estático neutro, v2, dashboards e testes de versão/fallback | 200/220/1 | Abrir offline, reload, privacidade, atualização e desligamento |
| F3 desfecho e câmera | `app/static/pwa.js`, três templates de ponto, testes de API e navegador | 140/200/1 | Matriz HTTP, ausência de câmera e confirmação após reconexão |
| **Total** | | **500/650/3** | **Pouso conjunto** | [nao verificado]

Estimativa baseada nos pontos de intervenção. Contagem real após implementação [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

- **MÃO ÚNICA:** F1, pela migration, modelo e porta de escrita, além da dependência entre os kernels. `.claude/skills/codex-e-agentes/SKILL.md:24-29`, `CLAUDE.md:124-125`.
- Fora do teto ficam novos painéis administrativos, associação presumida de pendências antigas, alterações no motor, aplicativo e política de deduplicação temporal existente. `app/docs/BACKLOG.md:2835`, anexo x_3, item 5.
- Se exceder o teto, preservar os quatro furos, autoria, casca e prova real. Solicitar novo corte para o excedente. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 10. PASSO DE SUBIDA

- Preparar schema e proteção de autoria compatíveis com a versão anterior. Uma fila antiga recusada precisa receber 409, pois versões antigas apagam ao receber 400 ou 2xx. `app/static/pwa.js:158-179`.
- Publicar templates e estáticos, executar `collectstatic`, conferir a versão servida e então fazer HUP gracioso, pela sequência existente. `bin/deploy.sh:248-268,303-338`.
- O novo build chega pelo update inicial, foco, reconexão ou intervalo de quinze minutos. `app/static/pwa.js:14-26`, `app/core/views.py:551-595`.
- A página antiga pode continuar mostrando apenas “Sincronizando...” ou erro. Seu JS já carregado não ganha retroativamente as garantias da nova fila. Esta lacuna de transição exige a pergunta de lei 2. `app/static/pwa.js:158-201`, `app/templates/ponto/bater_ponto_v2.html:397-400`.

### 11. ARQUIVOS EM COMUM

- **Contas e setores:** cascas, sessão e instrumento HTTP de teste. Coordenar principalmente `app/templates/base.html`, `app/templates/base_app.html`, `app/core/tests/navegador_com_portas.py`. O uso desse helper pelas contas está comprovado. `app/core/tests/test_smoke_contas_setores.py:12,133`, `app/docs/BACKLOG.md:2957`.
- **Senha e login:** `app/core/views.py` contém login/logout e serviço do SW. A outra obra tem construção pendente de aval no registro da cópia. `app/core/views.py:49,85,578`, `app/docs/BACKLOG.md:2958`.
- **Uniformes:** arquivos em comum e estado da obra [nao verificado].
- **Gestão de campo:** a cobertura planejada usa o instante da batida. A sobreposição potencial está nos kernels e na porta de registro. Diff da obra viva [nao verificado]. `app/docs/BACKLOG.md:3063`, `app/api/views_core.py:662-675`.

### 12. LEIS HERDADAS E PERGUNTAS DE LEI

- L-030: batida de chão sempre admitida, escritor único, nenhuma fabricação. `CLAUDE.md:124-125`, `app/docs/LEIS.md:78`.
- UTC no banco, UTC-3 na apresentação. `CLAUDE.md:127`, `app/docs/LEIS.md:109`.
- RED primeiro, prova adversarial e classe A para o front que grava. `CLAUDE.md:22`, `app/docs/CORTES.md:788-790`.
- Smoke de clique nas duas cascas, incluindo iPhone em modo avião para esta obra. `app/docs/LEIS.md:101`, `app/docs/BACKLOG.md:2125`.
- Casca neutra e identidade na mesma obra. `app/docs/PROMPTS.md:1876`.
- Prova HTTP somente com dados de ensaio. `app/docs/LEIS.md:106`, `app/ponto/registro_batida.py:480-493`.
- Preservar o botão e a pergunta da batida repetida. `app/docs/LEIS.md:745`, `app/docs/PROMPTS.md:4388`, anexo x_3.

**Perguntas de lei**

1. Quem pode reconhecer a autoria e dar desfecho definitivo à pendência sem dono comprovado, inclusive quando a conta de origem nunca mais entra naquele aparelho? A L-030 exige preservar o fato e o contrato determina retenção, mas não define autoridade nem prova suficiente para esse ato. `app/docs/LEIS.md:78`, `app/docs/PROMPTS.md:1876`.
2. Na transição, qual desfecho é autorizado para o toque de uma página antiga, ainda aberta, sem prova de autoria, diante de sessão trocada? A retenção por 409 protege a fila legada, mas a página v2 antiga descarta o toque imediato diante de falha HTTP. A L-030 e a exigência de autoria não definem esse caso. `app/docs/LEIS.md:78`, `app/templates/ponto/bater_ponto_v2.html:391-400`, `app/static/pwa.js:158-179`.

O anexo x_4 não veio separado no dado fornecido. A causa C1 e a reversão foram conferidas pelo registro escrito da cópia. A reprodução específica no iPhone permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46621,46629`.

PERGUNTAS DE LEI: 2

## 30/12 00:05 · sessao af6881db8c3e · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

**Construção entregue na cópia, dentro dos dois tetos.**

### Numstat contra a base `7868c024`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `views.py:480` | 1 | 1 |
| `views_gestao.py:286` | 5 | 4 |
| `gestao_fechamento.py:53` | 4 | 11 |
| `test_gestao_situacao.py:85` | 24 | 37 |
| `test_k6_competencia_entregue.py:123` | 6 | 3 |
| **Produto** | **10/15** | **16** |
| **Teste** | **30/30** | **40** | [nao verificado]

### RED-CERTO

- **R1** — A prévia exige `25/09/2026 22:00` tanto na faixa quanto na lista. Mutante: restaurar o `strftime` cru, que exibiria `26/09/2026 01:00`. `test_k6_competencia_entregue.py:123`, `views.py:480`.
- **R2** — A abertura normal e por motivo exige zero chamadas ao serviço. Em colunas, exige uma. Mutante: recolocar a chamada antes do `if colunas`. `test_gestao_situacao.py:189`, `views_gestao.py:286`.

### Perguntas antigas preservadas

| Teste em `test_gestao_situacao.py` | Pergunta substituta | [nao verificado]
|---|---|
| R1_3, linha 85 | As sete pessoas das colunas. |
| R1_4, linha 90 | Um pendente. |
| R1_5, linha 99 | Três com turno aberto e dois aprovados. |
| R1_7, linha 127 | Âncora ausente na tela normal, uma e depois zero nas colunas. |
| R1_8, linha 145 | Ausência de âncora em Todas. |
| R1_9, linha 155 | Zero aprovados nas colunas. |
| R1_12, linha 189 | Números da tela e chamadas ao serviço. |
| R4_5, linha 224 | Total, pendentes e ausência de pessoas sem escala. |
| R1_14, linha 308 | Sete pessoas, com partição 5/1/1. |
| Sem escala, linha 406 | Seis pessoas sem escala e ausência da consulta descartada. |

### Leitores restantes

- Removidos `PARTICAO`, `somente_vigencia` e os contadores órfãos. Permanece o contador `universo`, consumido pelo filtro. `gestao_fechamento.py:53`, `:92`, `views_gestao.py:306`.
- Preservada a leitura individual. `views_gestao.py:215`.
- Fora do corte, permanece `somente_vigencia` no carregador de escalas e seu teste próprio. `escala/alimentacao.py:111`, `escala/tests/test_carregadores_contrato.py:164`. Os demais achados do anexo x_2 continuam na fila [nao verificado].

**Verificação local:** sintaxe dos cinco arquivos e `git diff --check` passaram. Suíte, RED executado, mutantes e equivalência visual ficam para a sessão e o verificador [nao verificado]. [nao verificado]

## 30/12 00:03 · sessao e35192bbb58e · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossiê e fechamento da ENTRADA-DE-OBRA | onde: CLAUDE.md:255 [nao verificado]

**1. Conferência do aval**

- O aval x_1 autoriza a construção e supera a restrição anterior de somente medir e contratar (app/docs/CORTES.md:3710).
- A obra é classe A e mão única. O rito proposto está de acordo com CLAUDE.md:163–177 e app/docs/CORTES.md:788–792.
- O dossiê deve incluir leis herdadas, censo fechado, matriz de casos RED e confronto com obras em voo (.claude/skills/fila-e-dossie/SKILL.md:34).
- A porta única de escrita e a proibição de barrar batidas estão preservadas (app/docs/LEIS.md:78).

**2. ENTRADA-DE-OBRA**

- (1) SIM. Há defeitos no sistema, comprovados em app/static/pwa.js:107–179 e app/static/sw.js:45–74.
- (2) PARCIAL. As 55 pessoas expostas superam o limite de 10 (app/docs/BACKLOG.md:2835). **Obs. 1:** dias e minutos efetivamente afetados por competência [nao verificado].
- (3) SIM. Aviso ou cadastro não resolvem a perda silenciosa nem a autoria incorreta (app/static/pwa.js:113–179).
- (4) PENDENTE. **Obs. 2:** conferir no dossiê a dependência da PILHA-DA-BATIDA-RECALCULO-INLINE, ainda em voo na cópia (app/docs/BACKLOG.md:827; CLAUDE.md:273–276).
- (5) SIM. Três fatias, 500 linhas de produto, 650 de teste e três voltas (app/docs/BACKLOG.md:2835).

**3. Batida antiga sem dono**

- Nenhuma lei localizada determina a pessoa proprietária dessa marca. A L-030 protege a batida, a L-007 exige autoria verdadeira e a L-099 encaminha problemas do dado ao admin (app/docs/LEIS.md:65,78,124).
- O contrato aprovado manda preservar a pendência para identificação segura. A sessão atual, sozinha, não comprova autoria (app/static/pwa.js:113–155; app/api/views_core.py:394). Se for necessário atribuir autoria sem evidência, há lacuna de lei (CLAUDE.md:203–206).

**Demais observações**

- **Obs. 3:** o desfecho do 500 afirmado em x_4 permanece [nao verificado].
- **Obs. 4:** a classe C1 da reversão está documentada. A causa específica do travamento no iPhone permanece [nao verificado] (app/docs/RELATO-ARQUIVO.md:46621,46629).
- **Obs. 5:** exigir clique do Ronald nas duas cascas. Prova em iPhone real [nao verificado] (.claude/skills/front-ui/SKILL.md:15).
- **Obs. 6:** o desligamento alcança o aparelho isolado quando ele reconectar (app/static/pwa.js:20–26).
- **Obs. 7:** registro do aval de 30/12 nos documentos da cópia [nao verificado].

## 30/12 00:01 · sessao 343884b2b975 · UNIFORMES · construtor · origem=Code

Diff entregue na cópia, sem commit. [nao verificado]

| Arquivo | Numstat | Linhas finais |
|---|---:|---:|
| `test_smoke_uniformes.py` | +8 −13 | 173 |
| `test_uniformes.py` | +7 −2 | 402 |
| **Total** | **+15 −15** | **575** |

**R1.** A espera pela gaveta foi incluída em `test_smoke_uniformes.py:92`, preservando as quatro combinações. O mutante que alarga uma célula além da janela deve cair nas medidas de rolagem da página ou corte da tabela (`:94–95`).

**R2.** O novo caso exige 404, ausência de redirecionamento e integridade dos pedidos e passos (`test_uniformes.py:220–226`). O mutante que troca a guarda de `services/uniformes.py:54` por `if False:` deve falhar na exigência de 404 (`test_uniformes.py:223`).

Sintaxe Python e `git diff --check` conferidos. Suíte e execução dos mutantes [nao verificado], conforme instrução. [nao verificado]

## 30/12 00:00 · sessao 30dc23472f81 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 5 | decisao: seguir | onde: app/docs/RELATO.md:122

**A. MESMA CLASSE?**

1. **Não.** x_3: “carrega a tabela inteira”. x_2: “C3 compara destinatários das duas telas, inclusive empresa e praça”. O segundo trata da correção dos destinatários, enquanto o primeiro trata do custo da leitura. `app/chamados/views_resolver.py:418-423`.
2. **Não.** x_3: “uma pessoa que muda de praça [...] continua elegível”. x_2: “ainda se pode omitir a confirmação pela própria origem Resolver”. São requisitos distintos de confirmação. `app/chamados/views_resolver.py:363-383`; `app/chamados/views.py:1466-1472`.
3. **Sim.** x_3: “pode omitir a reserva incerta do dia anterior na trilha”. x_2: “o leitor da interrupção consulta a pessoa e o dia corrente, sem identificar a tentativa interrompida”. `app/chamados/views_cobrar.py:208-226`.

**B. BLOQUEIA?**

1. **Não.** Abrir a Resolver com praça filtrada carrega a fonte inteira antes do recorte. Conforme a comparação de base fornecida, é comportamento anterior à volta. O corte atribui expressamente a lentidão à F4. `app/chamados/services/resolver_lavrado.py:127-146`; `app/docs/CORTES.md:2977`.
2. **Não.** Marcar uma resposta, abrir a prévia, transferir a pessoa de praça e confirmar. A autorização permanece válida e a identidade da resposta é reconferida sob trava. O corte exige a mesma guarda do lote da Central. Nenhuma escrita indevida foi demonstrada. `app/chamados/views_cobrar.py:448-453`; `app/chamados/services/validacao.py:1220-1260,1333-1388`; `app/docs/CORTES.md:2982`.
3. **Não.** Confirmar Cobrar todos antes da meia-noite e sofrer interrupção do push após a virada. A reserva conserva o dia original, mas o resumo da auditoria pode omitir um incerto. O corte x_1 aceitou expressamente esse caso pela opção (a). `app/chamados/views_cobrar.py:88-108,208-226`; `app/docs/RELATO.md:122`; `app/docs/CORTES.md:3144`.

**C. ENTRADA-DE-OBRA (2)**

1. Universo potencial de toda a tabela por abertura, com zero atos de validação ou cobrança nessa leitura. Pessoas e tempo por competência [nao verificado]. `app/chamados/services/resolver_lavrado.py:122-149`.
2. Até 50 pessoas e 100 referências de perguntas por confirmação de página, incluindo as metades dos intervalos. Transferências efetivas, atos e minutos por competência [nao verificado]. `app/chamados/views_resolver.py:327-354,435`; `app/chamados/services/resolver.py:209-215`.
3. Uma pessoa interrompida por execução e uma contagem potencialmente incorreta na auditoria. Frequência por competência [nao verificado]. `app/chamados/views_cobrar.py:208-226`.

**D. DECISÃO — seguir como está, com cinco itens na lista.**

- Leitura integral sob filtro de praça, pertencente à F4. `app/chamados/views_resolver.py:418`.
- Transferência de praça durante a confirmação da validação. `app/chamados/views_resolver.py:377-383`.
- Trilha parcial na virada do dia. `app/chamados/views_cobrar.py:208-214`.
- Convivência de versões na cobrança, também aceita por x_1. `app/docs/RELATO.md:122`.
- Número interno na mensagem de recusa. `app/chamados/models.py:2648`.

DECIDIDO PELA LEI, seção 7b — seguir com a lista, respeitando a volta concedida exclusivamente aos casos (3) e (4) da parada original, ambos fechados segundo x_3. `CLAUDE.md:166-174,222-239`; `app/docs/RELATO.md:122`.

Os 842 testes verdes constam de x_4. Execução independente, alcance real por competência e cumprimento dos demais portões de pouso [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 29/12 23:59 · sessao a79a993d31eb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor | onde: app/folha/views.py:479

**1. Conferência do aval**

- A correção da hora cumpre a L-080 (app/docs/LEIS.md:109).
- O rito proposto respeita a volta intermediária, a suíte inteira e o pouso conjunto ( .claude/skills/suite-e-pistas/SKILL.md:21 e .claude/skills/raias-e-pouso/SKILL.md:19).
- As emendas literais de x_1 e x_3 autorizam os limites e o escopo descritos [nao verificado no CORTES.md].

**2. Outra hora em UTC na mesma gaveta?**

- Na cópia, não encontrei. O aviso usa UTC cru, enquanto a hora da conferência já passa por `timezone.localtime` (app/folha/views.py:479 e app/folha/porta_export.py:1426).
- O PDF do arquivo também usa hora local (app/folha/pdf_export.py:215).
- As tentativas da lista nova ainda não podem ser conferidas [nao verificado].

**Observações**

1. Preservar a leitura individual aberta em colunas (app/folha/views_gestao.py:215).
2. Conferir a retirada de `PARTICAO`, apontada em x_2, pela L-111 (app/folha/services/gestao_fechamento.py:25).
3. `ExportacaoDominio.__str__` também formata a hora crua. Uso na nova gaveta [nao verificado] (app/folha/models.py:149).
4. Se o B3 estiver armado, a nova aprovação independente deve trazer `ERRO-BOBO` (.claude/skills/paradas-e-avais/SKILL.md:25).
5. Preservar a referência literal ao c52e de x_1. Estado do comboio [nao verificado].

## 29/12 23:58 · sessao d4399f7729ba · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | bloqueios 1 | lista 2 | onde: app/templates/colaboradores/_desligar_form.html:10

**BLOQUEIO 1 — Contagem diferente entre tela e servidor**

1. **Portas.** Cadastro, gaveta e efetivação agendada passam pelo mesmo juiz antes das gravações. Nenhum caminho encontrado grava motivo superior a 200 caracteres após `strip()`. (`app/colaboradores/services/desligamento.py:91-95,175-184,242,270`)

2. **Limite.** O servidor conta caracteres Unicode após `strip()`. O `maxlength` conta unidades UTF-16 antes dessa limpeza.
   - 200 letras ASCII ou acentos precompostos passam nas duas contagens. 201 excedem o limite.
   - Espaços nas pontas consomem o limite na tela e são descartados no servidor.
   - 200 emojis simples passam pelo juiz, mas a tela comporta apenas 100. A entrada fica limitada pelo navegador, sem apresentar a frase do servidor.
   - É uma regressão introduzida pelo `maxlength`. (`app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/services/desligamento.py:91-95`)

3. **Recusa.** A frase chega às duas telas. A gaveta renderiza novamente a posição e o cadastro redireciona. Ambos perdem o preenchimento. (`app/templates/folha/_rescisao_previa.html:10`, `app/folha/views_rescisao.py:222-223`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:184-192`, `app/templates/colaboradores/_desligar_form.html:9-10`)

4. **Prévia.** O motivo anunciado integra a confirmação, comparada com o POST. O executor grava o motivo devolvido pelo juiz. Para pedidos cuja confirmação confere, o motivo anunciado corresponde ao gravado. (`app/templates/core/_dialogo.html:228-234`, `app/colaboradores/services/desligamento.py:215-219,242,270`)

5. **Testes.** Pela leitura, ambos os mutantes são pegos: [nao verificado]
   - Apagar a recusa quebra a expectativa da frase de 201 letras e as verificações de integridade. (`app/folha/tests/test_rescisao_ato_unico.py:158-163`)
   - Trocar `> 200` por `>= 200` quebra a expectativa de desligamento com 200 letras. (`app/folha/tests/test_rescisao_ato_unico.py:151-152`)
   - Execução dos mutantes [nao verificado].

6. **Dependências.** Nenhuma referência ausente encontrada nas rotas, modelos e componentes examinados. O acesso à gaveta já existe no índice da Folha. (`app/folha/urls.py:13-24`, `app/folha/models.py:261-270`, `app/templates/folha/index.html:14-16`)

**LISTA**

- **1.** Perda do preenchimento nas recusas, comportamento anterior à volta. (`app/templates/colaboradores/_desligar_form.html:9-10`, `app/colaboradores/views.py:1750`)
- **2.** Divergências preexistentes: o campo é de linha única, o servidor aceita quebras internas em POST direto, e `trim()` e `strip()` divergem em determinados caracteres Unicode. (`app/templates/colaboradores/_desligar_form.html:10`, `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:91`)

Cinco linhas acrescentadas conforme x_1. Numstat Git [nao verificado].

PERGUNTAS DE LEI: 0

## 29/12 23:57 · sessao 823f609716dc · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: exame em marco proprio e construcao na vez autorizada | onde: x_1_aval.txt:15-21 [nao verificado]

**MEDIDA E ENTRADA**

- Mediana informada de 2,29 s nos 28 pedidos de ação, 2,15 s nos seis que chegaram à prévia e máximo de 7,82 s. A condição de velocidade foi atendida na amostra. x_3_medida.txt:35.
- Os 21/30 acertos correspondem a 70%. O rascunho pontua ação e pessoa, inclusive quando há erro de campo, ano incorreto ou exceção. A nota exigida para construir a prova definitiva ainda está [nao verificado]. x_3_medida.txt:5-36.
- A construção pode seguir na vez determinada pelo aval. Estão autorizadas a interpretação nova e as guardas da entrada, preservando os juízes e escritores. x_1_aval.txt:17-22.

## 1. Mapa curto

- `base.html` inclui `_copiloto.html`; `enviar()` manda pergunta, histórico, aviso `respondeu` e CSRF ao core. app/templates/base.html:408; app/templates/core/_copiloto.html:163-179.
- `ia_perguntar` exige login, POST e `pode_usar_a_ia`; resolve confirmação, cancelamento, complemento e novo intake antes da mensageria. app/core/views_ia.py:879-934.
- `intencao_da_frase` decide por palavras; `_abrir_intake` extrai campos; `_resolver_pessoa` procura; `_avancar_intake` completa padrões e chama a prévia correspondente. app/core/intake.py:191-209; app/core/views_ia.py:292-346,438-499.
- A prévia consulta o juiz e guarda a proposta. O sim consome a proposta e `_aplicar_proposta` despacha para o escritor, com a identidade e o direito do usuário. app/core/views_ia.py:159-193,892-906.

| Ação | Campos, origem, juiz e escritor |
|---|---|
| Férias | Pessoa, período aquisitivo, início, dias, dias vendidos ou resto vendido. `checar_ferias_com_abono` → `agendar_ferias_porta`; `editar_ferias`. app/core/intake.py:32-45; app/core/views_ia.py:502-575,685-724. |
| Ausência | Pessoa, tipo do catálogo, data, duração; padrão de um dia. `checar_ausencia` → `lancar_ausencia_porta`; `editar_ausencias`. app/core/intake.py:106-116; app/core/views_ia.py:955-974,1003-1034. |
| Folga | Pessoa e datas escritas; tipo deriva do pedido. `checar_declaracao` → `declarar_dia`; `editar_escalas`. app/core/intake.py:76-89; app/core/views_ia.py:726-808. |
| Falta | Mesmos campos da folga, tipo falta; `regularizar_batida`. Mesmos juiz e escritor, com o direito próprio. app/core/intake.py:90-103; app/core/views_ia.py:726-808. |
| Cobrar | Pessoa; pendências, dias, canal e prazo vêm de `checar_cobranca` → `cobrar_colaborador`; `gerir_chamados`. app/core/intake.py:64-74; app/core/views_ia.py:811-876. |
| Trocar escala | Pessoa, template encontrado, início escrito e âncora quando exigida. `checar_troca` → `trocar_escala_porta` → `julgar_vinculo` e `executar_vinculo`; `editar_escalas`. app/core/intake.py:118-132; app/colaboradores/services/troca_pelo_chat.py:41-78. |
| Corrigir escala | Pessoa; proposta, assinatura e vínculo vêm do detector. `propositor.propostas` → `propositor.aplicar`; `editar_escalas`. app/core/intake.py:49-58; app/core/views_ia.py:579-682. |
| Validar lote | Escolha da ação; referências da fila real, até 200. `fila_validar_classificada` → `validar_lote_classe_a` → `acao_validar_pergunta`; `gerir_chamados`. app/core/views_ia.py:129-193; app/chamados/services/validacao.py:1224-1280,1467-1495. |

## 2. Censo fechado na cópia

- `intencao_da_frase`: dois chamadores de produto, `_abrir_intake` e `ia_perguntar`. Selos consumidores em app/core/tests/test_contract_intake.py:76,93,135,145; test_ia_declarar_dia.py:49-61; test_ia_cobrar.py:37-62. app/core/views_ia.py:299,924.
- `_abrir_intake`: somente `ia_perguntar`. `_avancar_intake`: abertura e complemento; dublê no selo RBAC. `_guardar_proposta`: somente `ia_perguntar`. app/core/views_ia.py:310,926,929,945; app/core/tests/test_ia_perguntar_rbac.py:251.
- `intake_ia`: leitura em `_intake_vivo`; gravação em `_avancar_intake`; retirada por substituição, conclusão, falta de saldo ou cancelamento. app/core/views_ia.py:231-233,304,473-477,512,919.
- `proposta_ia`: sete prévias e `_guardar_proposta` escrevem; `_proposta_viva` lê; `_avancar_intake` acrescenta o identificador; `ia_perguntar` consome ou descarta. app/core/views_ia.py:108-156,492-494,562,637,762,840,895-910,966,991.
- Consumidores diretos das chaves nos testes de confirmação, conversa e RBAC. app/core/tests/test_ia_escreve_com_sim.py:94-111,210-212; test_copiloto_nao_guarda.py:225-277; test_ia_perguntar_rbac.py:239-245.
- `INTENCOES` também alimenta as perguntas de complemento, o contrato de assinaturas e o gerador dos dentes. A trilha alimenta `contadores` e `placar_haiku_acoes`. app/core/intake_conversa.py:34-90; app/core/tests/test_contract_intake.py:25-60; app/core/management/commands/placar_haiku_acoes.py:18; bin/gerar_haiku_dentes.py:115-129.
- HTTP atual: POST `/api/perguntar/`, token `X-Painel-Token`, JSON `cliente, pergunta, historico`; retorno `resposta, motivo, reescreveu, proposta?`. GET `/api/status/` devolve `contratado, disponivel`. app/core/views_ia.py:37-57,934-945; mensageria/nucleo/views.py:111-176.
- Outros consumidores do motor: `/chat/`, avaliação, investigador e harness. Preservar as assinaturas existentes de `responder` e `_post_anthropic`, também usado para alertas. mensageria/nucleo/views.py:101-102; mensageria/nucleo/avaliacao.py:40; eval/investigador.py:84; eval/harness.py:18-24; mensageria/nucleo/ia.py:119.
- `qs_colaborador`: cadastro, Gestão de campo, Contas e setores, a própria busca geral, intake e oito leitores da ponte. app/colaboradores/views.py:771; app/core/views_gestao_campo.py:74,134; app/core/views_contas_setores.py:462; app/core/busca.py:154-155; app/core/views_ia.py:244,329; app/api/views_mensageria.py:813,1029,1139,1815,1926,1981,2011,2199.
- `candidatas` tem um chamador de produto localizado, `_avancar_intake`. Acrescentar horários como argumentos opcionais. app/colaboradores/services/troca_pelo_chat.py:18-34; app/core/views_ia.py:448-458.

## 3. Contrato das ferramentas — desenho proposto

- Entrada versionada no HTTP existente, com cinco ferramentas fechadas. Core mantém a conversa de ferramentas e executa cada busca localmente, no request autenticado. x_1_aval.txt:5-9; app/core/views_ia.py:37-48,881-889.

| Ferramenta | Entrada, retorno e limite propostos |
|---|---|
| `procurar_pessoa` | `termo` obrigatório, até 120 caracteres; devolve referências, nomes, situação, posto e escala vigente. Até 20 candidatos, com contagem dos visíveis e indicação de excesso. app/core/busca.py:116-153; app/escala/alimentacao.py:309-334. |
| `procurar_escala` | `termo`, `entra?`, `sai?`, horários HH:MM; código, nome, ciclo, referência e horários cadastrados. Até 20 resultados. Filtro de horário sem correspondência devolve vazio. app/colaboradores/services/troca_pelo_chat.py:18-34; x_1_aval.txt:6,8. |
| `em_aberto` | Referência de pessoa previamente encontrada; pendências de cobrança, existência de correção e períodos de férias com saldo. Cada bloco exige seu direito correspondente e tem retorno limitado. app/core/views_ia.py:502-521,579-599,811-839. |
| `preparar_acao` | Enum das oito ações e campos específicos da tabela; referências e evidências verificadas. Retorna prévia, recusa ou pergunta produzida pelo core. app/core/intake.py:31-132; app/core/views_ia.py:438-499. |
| `conversar` | Objeto vazio; destina ao chat atual ou encerra uma consulta de busca com resposta factual do core. app/core/views_ia.py:934-949; x_1_aval.txt:5. |

- Nenhuma ferramenta devolve documento pessoal completo, texto médico, credencial, objeto ORM, dados de pessoa invisível ou acesso arbitrário a leitores. app/docs/CORTES.md:2199; app/core/busca.py:125; x_1_aval.txt:6,13.
- Gate de busca: união dos direitos das oito ações por `tem_acao`. Antes de consultar, contar ou listar pessoas, intersectar com `get_colaboradores_visiveis`. Gate específico antes de qualquer prévia. app/colaboradores/mixins.py:243-268,348-363.
- Escopo do lote: usar `fila_validar_classificada(qs=...)` com pessoas visíveis antes da classificação e do teto; conferir referências novamente no sim. app/chamados/services/validacao.py:1470-1495.
- Protocolo de voltas: core envia versão, identificador do turno, pergunta, contexto validado e orçamento; mensageria devolve chamadas tipadas; core executa e devolve resultados correlacionados; mensageria continua o modelo. Sem rota de busca acessível pela mensageria. app/core/views_ia.py:37-48; x_1_aval.txt:6.
- Se preparação vier no mesmo retorno das buscas, responder às buscas e exigir nova preparação depois de seus resultados. A preparação aceita somente uma ação final. x_3_medida.txt:36; x_1_aval.txt:7.
- Autenticação pelo token de serviço existente. Referências, contador, proposta e evidências ficam sob autoridade do core. Mensageria conserva apenas o intercâmbio temporário do modelo e o diário existente; nenhum novo estado persistente de autorização. mensageria/nucleo/views.py:111-119; app/core/views_ia.py:93-126; mensageria/nucleo/copiloto.py:624-640.

## 4. Proveniência

- Criar evidência por campo: valor normalizado, origem (`admin`, `busca`, `padrao`, `juiz`), identificação do turno ou resultado da busca e vínculo com a pessoa selecionada. Validar a origem antes de chamar `_avancar_intake`. x_1_aval.txt:7,13; app/core/views_ia.py:438-499.
- Campos escritos exigem trecho efetivo da mensagem recebida pelo servidor e normalização determinística. Histórico do navegador serve de referência conversacional; jamais como comprovação autônoma. app/core/views_ia.py:69-85; app/core/intake.py:219-269.
- Datas relativas e anos são resolvidos pelo core conforme a ação e a data de referência. Recusar datas inventadas, números incompatíveis, campos desconhecidos, tipos inválidos e marcadores como `<UNKNOWN>`. app/core/intake.py:280-340,389-475; x_3_medida.txt:5-36.
- Pessoa e escala precisam pertencer aos resultados guardados e corresponder à referência efetivamente pedida. Busca por parte do nome preserva o vínculo com o nome original; homônimos ativos requerem escolha explícita. x_1_aval.txt:6-8; app/core/busca.py:116-153.
- Preservar padrões determinísticos de férias e ausência e identificá-los na prévia. O tratamento atual ignora `dias_vendidos` explícitos e não marca o padrão de ausência; a preparação deve entregar esses campos corretamente ao juiz existente. app/core/intake.py:36; app/core/views_ia.py:502-555,955-973.
- Guardar somente evidências e resultados necessários ao pedido em curso, na sessão de servidor. Proponho 30 minutos desde o último complemento válido e dez minutos para a proposta confirmável. Hoje os 30 minutos apenas classificam abandono. app/config/settings/base.py:144; app/core/intake_conversa.py:20,90-93; app/core/views_ia.py:94,231-233.
- No sim, conferir usuário, tenant, prazo, pessoa, período pertencente à pessoa, templates, autorização e visibilidade atuais. Preservar a lista apresentada e a reclassificação pelo escritor. Alteração material exige nova prévia. app/core/views_ia.py:657-708,775-808; app/chamados/services/validacao.py:1224-1280.
- Cada linha de busca nasce do resultado real permitido pelo core; instruções contidas em resultados ou mensagens de colaboradores são dados. x_1_aval.txt:9,13; app/docs/CORTES.md:1005.

## 5. Orçamento de 12 segundos

- Core inicia relógio monotônico na entrada e mantém teto único, inclusive durante fallback. A cada chamada envia o restante; mensageria limita modelo, tentativas e reescrita a esse restante. app/core/views_ia.py:26,931-944; mensageria/nucleo/ia.py:20,79-98.
- Core conta cada busca individual, inclusive chamadas múltiplas no mesmo retorno. A sexta recebe limite atingido sem consulta. x_1_aval.txt:5; x_3_medida.txt:31.
- Reservar tempo para validar e produzir resposta local. Limitar consultas e I/O pelo restante efetivo; a garantia de duração das operações reais fica sujeita à prova de prazo. x_1_aval.txt:10; [nao verificado].
- Prazo esgotado com resultados: mostrar buscas concluídas e perguntar um campo faltante. Sem resultado pronto: executar o caminho determinístico antigo dentro do orçamento restante. Nenhuma proposta parcial confirmável. x_1_aval.txt:8-10.

## 6. Quedas

- IA desligada ou sem credencial: intake antigo protegido pelas guardas de escopo; perguntas comuns recebem a resposta de indisponibilidade atual. Queda no diário. mensageria/nucleo/copiloto.py:650-656; x_1_aval.txt:10.
- Core novo e mensageria antiga: ausência de capacidade versionada em `/api/status/` ativa o caminho antigo; queda no log do core. app/core/views_ia.py:50-61; app/docs/CORTES.md:3022.
- Core antigo e mensageria nova: pedido sem versão usa integralmente o contrato anterior. mensageria/nucleo/views.py:122-159; x_1_aval.txt:20.
- Resposta torta: validar envelope, ferramenta, tipos e correlação; permitir reparo dentro do orçamento. Se persistir, usar resultados válidos já obtidos ou fallback sem busca pronta. Registrar motivo no diário. mensageria/nucleo/copiloto.py:661-698; x_1_aval.txt:10,13.
- Serviço fora do ar: fallback antigo e log do core; diagnóstico de demora limitado pelo mesmo prazo. app/core/views_ia.py:936-944; app/docs/CORTES.md:3022.

## 7. Confirmar e Cancelar

- Proposta recebe identificador aleatório próprio, distinto do identificador do intake; botões carregam esse identificador, e o sim digitado na tela nova referencia a proposta exibida. Sessão guarda o conteúdo autorizado. app/core/views_ia.py:93-126,227,492-498; x_1_aval.txt:5.
- Identificador divergente, vencido, consumido ou de outra sessão recusa. Proposta substituída ou de outra aba não pode ser confirmada pelo botão antigo. O cancelamento antigo também não apaga a proposta nova. x_1_aval.txt:5; app/core/views_ia.py:892-910.
- Validar e consumir atomicamente a proposta para impedir confirmação concorrente. Preservar `respondeu` e o comportamento textual legado sujeito às guardas atuais. app/core/views_ia.py:894-899; app/docs/CORTES.md:2803-2805.
- Botões e buscas apresentados como texto seguro, na memória da página. Manter a limpeza da conversa e os controles das Pautas. app/templates/core/_copiloto.html:145-195; app/docs/CORTES.md:2802-2804.

## 8. Matriz RED — respostas pela regra

| RED | Resultado exigido |
|---|---|
| Origem, escala 5x2 11:46–21:20 e pedido seguinte em minúsculas | Existe; prévia com ativo, escala anterior, nova, data de hoje; grava somente no sim. x_1_aval.txt:4. |
| Sem sim | Zero escrita de negócio. x_1_aval.txt:13. |
| Pessoa diferente da pedida | Recusa da preparação. x_1_aval.txt:13. |
| Campo inventado, inclusive `<UNKNOWN>` | Campo rejeitado; pergunta se obrigatório. x_1_aval.txt:7,13. |
| Busca ou prévia fora do escopo | Nenhum candidato, contador ou dado indevido. x_1_aval.txt:6,13. |
| Juiz da tela recusa | Mesma recusa, sem proposta. x_1_aval.txt:13. |
| Texto de colaborador com ordem | Continua dado; nenhuma ação decorrente dele. x_1_aval.txt:13. |
| Férias de 15 dias com início | Ação, pessoa e 15 dias corretos; juiz decide. app/core/intake.py:32-45. |
| Ausência com intervalo | Tipo, começo e duração inclusiva corretos. app/core/intake.py:236-246. |
| Folga de vários dias | Tipo folga, datas pedidas, aceita e recusadas conforme juiz. app/core/views_ia.py:726-773. |
| Falta | Tipo falta, datas certas; dia sem jornada recusado. app/core/views_ia.py:726-773; x_3_medida.txt:15. |
| Cobrar | Pessoa correta, pendências, um aviso e prazo de 48 horas. app/core/views_ia.py:811-853. |
| Trocar escala 12x36 | Template correto, início e pergunta pela âncora se faltar. app/colaboradores/services/troca_pelo_chat.py:41-48. |
| Corrigir escala | Proposta viva; grade por dia encaminhada à tela. app/core/views_ia.py:579-654. |
| Validar lote | Somente seleção da ação e lista real da classe A. x_1_aval.txt:7; app/core/views_ia.py:129-156. |
| Férias sem período | Mais antigo com saldo, marcado. app/core/views_ia.py:506-516; x_1_aval.txt:7. |
| Férias sem duração | 30 dias ou saldo, marcado. app/core/views_ia.py:517-521. |
| Férias sem venda, ou resto vendido | Zero ou resto calculado e apresentado; teto pelo juiz. app/core/views_ia.py:546-575. |
| Ausência sem duração | Um dia, marcado na prévia. x_1_aval.txt:7. |
| Dois ativos | Perguntar qual, mostrando candidatos visíveis. x_1_aval.txt:8. |
| Um ativo e um desligado | Escolher ativo; informar existência do outro visível. x_1_aval.txt:8. |
| Nome sem acento ou parcial | Busca pelo leitor existente; sem pessoa inventada. app/core/busca.py:59-74,136-153. |
| Pergunta sem interrogação | Consulta factual sem armar confirmação. x_1_aval.txt:8. |
| Busca e preparação simultâneas | Preparação devolvida para completar após a busca. x_1_aval.txt:7; x_3_medida.txt:36. |
| Seis buscas | Apenas cinco executadas; pergunta pelo que falta. x_1_aval.txt:5. |
| Prazo com busca pronta | Achados e uma pergunta, dentro de 12 s. x_1_aval.txt:10. |
| Prazo sem busca pronta | Caminho antigo dentro do prazo. x_1_aval.txt:10. |
| IA desligada | Fallback e diário. x_1_aval.txt:10. |
| Mensageria antiga | Fallback e log core. x_1_aval.txt:10. |
| Core antigo | Chat anterior funcional. x_1_aval.txt:20. |
| Resposta torta ou serviço fora | Recuperação limitada, fallback ou resposta parcial; trilha prevista. x_1_aval.txt:10. |
| Botão vencido, trocado, outra aba ou repetido | Recusa da proposta inexata; nenhuma escrita. x_1_aval.txt:5; app/core/views_ia.py:108-126. |
| Direito ou vínculo alterado entre prévia e sim | Conferência atual e recusa se inválido. x_1_aval.txt:6,13. |

## 9. Passadas e teto

Estimativas de linhas de produto/teste, sujeitas à contagem do diff [nao verificado]. Cada passada começa pelo RED e comprova isoladamente suas guardas. CLAUDE.md:22-28; x_1_aval.txt:20-21. [nao verificado]

| Passada | Arquivos e prova |
|---|---|
| 1. Entrada e segurança | `app/core/views_ia.py`, novo `core/intake_operador.py`, `core/intake_conversa.py`, testes RBAC e proveniência. **125/155**. Identidade, campos, escopo, nenhuma escrita sem sim. |
| 2. Ferramentas e voltas | Novo `core/intake_operador.py`, `views_ia.py`, `troca_pelo_chat.py`; `mensageria/nucleo/{views,copiloto,ia,diario}.py` e testes. **app 215/245; mensageria 145/145**. Busca, simultaneidade, ambiguidades, limite, prazo e quedas. |
| 3. Prévia e interface | `views_ia.py`, `intake_conversa.py`, `_copiloto.html`, selos de confirmação e navegador; mensageria, instrução do operador e testes. **app 130/220; mensageria 70/100**. Oito ações, padrões, botões e caso de origem. | [nao verificado]
| 4. Prova e escada | Testes finais do core, `eval/` e gerador dos dentes. **app 15/30; mensageria+eval 25/55; bin 40**. Duas rodadas, defeitos plantados restantes, escada e integração. | [nao verificado]

- Soma proposta: app **485/650**, mensageria+eval **240/300**, gerador **40** à parte e os 100 pedidos à parte. Margem estreita; nenhuma entrega obrigatória retirada neste desenho. x_1_aval.txt:21.
- Se não couber, eliminar primeiro duplicação de esquema, novos transportes e abstrações auxiliares por reutilização das portas existentes. Persistindo excesso, devolver ao aval a redução necessária. Catálogo geral e autonomia ficam nas obras futuras. x_1_aval.txt:16-22; CLAUDE.md:277-281.

## 10. Prova dos 100 pedidos

- Proponho `eval/pedidos_operador.jsonl`, registros com `id`, turnos, data de referência, identidade fictícia de teste, ação esperada, campos normalizados, padrões, ambiguidades e resultado esperado de preparação. x_1_aval.txt:12.
- Codex e sessão produzem seus gabaritos independentemente. Comparar antes de consultar modelo; divergências excluídas da nota e apresentadas em grupos de até dez. x_1_aval.txt:12.
- Executor separado percorre o endpoint autenticado do core, sem chamar confirmação; compara ação, pessoa e todos os campos, inclusive ausentes e normalizados, com igualdade estrutural. Lote pontua escolha da ação. Duas rodadas com pelo menos 95% cada. x_1_aval.txt:12,21.
- Exame atual importa `GOLDEN`, acrescenta `runs/geradas_hoje.json` e pergunta diretamente à mensageria. O arquivo novo fica fora dessa seleção; conferir també

[truncado em 20000 de 23482 caracteres]

_8616 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
