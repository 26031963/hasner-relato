# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 14:38** · publicado em **26/12/2026 14:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 14:38 · sessao f9d168355a5e · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar os cortes e concluir o brief na vez aprovada | onde: CLAUDE.md:46 [nao verificado]

## DIVERGENCIA

Nenhuma divergência remanescente.

| Divergência anterior (x_9) | Resposta recebida | Reconferência |
|---|---|---|
| 1. Caso de origem incompleto | x_8, item (CASO-DE-ORIGEM), manda escolher pessoa e dia reais da rajada. x_7 identifica col707, 24/12/2026, competência 01/2027, entrada às 07:00:07, com resultado esperado. | **Respondida.** Cumpre a forma exigida em `CLAUDE.md:46-49` e `app/docs/CORTES.md:871`. A ocorrência em produção está [nao verificado]. |
| 2. Recalcular na tela dia já lavrado | x_8, item (2), determina «mostra o gravado ate a conta chegar», com indicação de pendência no dia, total, PDF e cartão. | **Respondida.** Preserva a L-095 e o tratamento existente do dia sem lavratura. `app/docs/LEIS.md:115`; `app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:12-14`. |

A parada pelos cinco leitores também foi respondida. O item (1) de x_8 diz «opcao (a), segue» e estabelece expressamente as condições da prova e da próxima parada. As duas divergências de x_9 e aquela condição de parada estão superadas no desenho aprovado. (`x_8_resposta_do_ronald.txt:3-5`)

## OBSERVACAO

### 1. Caminho do TXT

Censo confirmado em x_9, aproveitado nesta reconferência conforme solicitado.

| Leitor | Campo decisório | Fonte atual | Efeito com conta na fila |
|---|---|---|---|
| `index.html:87` → `app/folha/urls.py:24` | Empresa, mês e ano | POST | Define o universo. |
| `app/folha/porta_export.py:1377-1417` | Liberação da porta | Carimbo gravado | Pode liberar ou recusar a emissão. |
| `app/folha/views.py:179-197` | Existência de mensal aberto/aprovado | Mensal gravado | Pode recusar toda a emissão. |
| `app/ponto/services/fechamento.py:758-814` | Universo da apuração | Cadastro e fatos atuais | Recalcula em memória. |
| `app/ponto/services/fechamento.py:1198-1201` | Estado do mensal | Gravado, ou aberto quando inexistente | Conserva estado anterior. |
| `app/folha/export.py:903-912,978-1015` | Rescisão, código Domínio, férias | Cadastro e fatos | Aplica exclusões ordinárias. |
| `app/folha/export.py:1030-1097` | Cadastro zero | Recálculo e cadastro | Pode excluir por falta de jornada cadastrada. |
| `app/folha/export.py:1430-1495` | Veredito, furo, protesto | Célula gravada | Pode reter pela situação lavrada. |
| `app/folha/export.py:1104,1166-1189` | Rubricas homologadas | Recálculo e catálogo | Pode excluir por rubrica. |
| `app/folha/export.py:1121-1127` | Matrículas entregues | TXT vigente | Preserva inclusão quanto ao crivo de HE. |
| `app/folha/export.py:1129-1149` | HE sem decisão | Retrato gravado | Pode determinar retenção. |
| `app/folha/export.py:832-840` | Estado permitido no TXT | Estado herdado do mensal | Pode excluir da montagem. |
| `app/folha/export.py:419-475,842-849` | Quantidade das rubricas | Recálculo em memória | Apura o valor no clique. |
| `app/folha/export.py:169-185,850-855` | Faltas | Ausências decididas | Acrescenta os lançamentos correspondentes. |
| `app/folha/export.py:34-44` → `app/folha/models.py:204-219` | Linha e conteúdo definitivo | Resultado dos leitores anteriores | Grava o arquivo. |

Os cinco leitores devolvidos na conferência anterior foram expressamente autorizados pelo item (1) de x_8:

- `estado_da_porta`;
- `gerar_dominio_txt`, na guarda `fechamentos.exists()`;
- `_dias_sem_decisao`;
- `he_pendente_lavrado.ler`;
- `montar_linhas_export`.

A autorização exige igualdade linha a linha, inclusão dos casos de HE nova e mudança de veredito, mesmo carimbo da porta e nenhuma medição intermediária. Se a pendência alterar a composição ou o conteúdo do arquivo, a parada volta a valer. (`x_8_resposta_do_ronald.txt:4`)

**Cuidados adicionais da prova:**

- O primeiro TXT altera `matriculas_entregues`. As duas execuções precisam partir do mesmo estado inicial. (`app/folha/export.py:1121-1129`)
- Dois arquivos iguais podem carregar o mesmo erro de HE. A prova pela L-097 continua obrigatória. (`app/docs/LEIS.md:117`)
- O consumo completo também executa a fábrica de perguntas e decisões de HE. A igualdade deve alcançar esses efeitos. (`app/chamados/reconciliador.py:1700-1718`)
- A empresa sem mensal tem prova própria de recusa seguida de emissão, conforme a exceção expressa de x_8. (`app/folha/views.py:179-197`; `x_8_resposta_do_ronald.txt:4`)

### 2. Carimbo, medição e aprovação

| Porta | Situação atual | Entrada de `conta_pendente` |
|---|---|---|
| Gerar TXT | Turno aberto integra `travas_aprovacao`, impedindo o carimbo. | Acrescentar a trava, preservando a classificação para emissão. `app/folha/export.py:950-960`; `app/folha/views.py:236-244`. |
| Aprovação individual | Turno aberto impede aprovação antes do escritor. | Consultar a mesma autoridade. `app/ponto/views.py:1534-1543`. |
| Aprovação em lote | Pula pessoas com trava e aprova as aptas. | Integrar classificação, ordem das travas e mensagem de pulados. `app/ponto/views.py:43-55,1327-1357,1385-1399`. |
| Escritor da aprovação | Grava sem consultar pendência financeira. | Revalidar sob trava, evitando corrida entre consulta e escrita. `app/ponto/services/fechamento.py:1646-1687`. |
| Medição da porta | Mede em dois universos. | Excluir pendentes de ambos os laços e declarar a quantidade excluída. `app/folha/porta_export.py:537-551,681-697,738-804`. |
| Cartão × TXT | Possui universo próprio. | Aplicar a mesma pergunta. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68`. |

Após cinco falhas, a pessoa volta ao universo da medição, mas permanece pendente para aprovação, conforme a distinção expressa do aval. (`x_1_aval.txt:5`)

O carimbo no clique seguinte depende de mensal existente, estado aberto e ausência das demais travas. (`app/folha/views.py:238-240`)

### 3. Cortes vivos

| Corte | Conferência |
|---|---|
| HE-RETEM-SO-O-COLAB-1712-1445 | Preservado. A pendência financeira deixa de ser motivo adicional de retenção. `app/docs/CORTES.md:857`. |
| RESPOSTAS-COERENCIA-1.6 | Continua devido: «o filtro mora DENTRO do juiz». x_7 declara expressamente essa dívida. `app/docs/CORTES.md:709`. |
| COERENCIA-PORTAO | A divergência efetivamente medida continua sujeita à recusa existente. `app/docs/BACKLOG.md:1448`. |
| PORTA-MEDE-O-MES-QUE-FECHA | Preservar medição da competência anterior, validade diária e cartão × TXT por competência. `app/docs/CORTES.md:1064,1125-1134`. |
| POUSO-REGRAVA | Continua integralmente vigente. `app/docs/CORTES.md:1344-1351`. |
| O-OUTBOX-CONTRATO-DE-ENTRADA | Compatível com pedido durável emitido pela porta única, no mesmo atomic do fato. `app/docs/CORTES.md:680`. |
| PORTA-DO-DINHEIRO-JA-EXISTE | Preservar a autoridade financeira existente e a deduplicação por competência. `app/docs/CORTES.md:558`. |

A busca por obra e funções não revelou outro corte contrário às emendas recebidas. Os cortes encontrados no `app/docs/CORTES.md:2064-2074,2167-2180` tratam da ordem e da autorização anterior de medir, posteriormente complementadas pelos anexos x_3, x_1 e x_8.

### 4. Trava JUIZ-NOVO

A frase literal de `x_1_aval.txt:1` contém a autorização exigida para `conta_pendente`. Para satisfazer o selo, precisa constar do `CORTES.md`, que é o arquivo consultado pelo teste. (`CLAUDE.md:74-76`; `bin/tests/test_juiz_novo_tem_corte.sh:27-44`)

A busca pelo identificador `conta_pendente` na cópia não encontrou colisão. A pergunta autorizada é distinta das travas existentes em `app/core/juizes.py:331-340` e `app/folha/export.py:950-960`.

### 5. Chave no cadastro

`ParametroSistema` comporta a chave por empresa sem migration. Existe precedente de leitura operacional com chave ausente significando desligado. (`app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`)

O cadastro pela UI continua obrigatório. A tela atual de parâmetros é somente leitura. O cadastro da empresa possui escritor próprio. (`app/docs/LEIS.md:64`; `app/core/views_config.py:483-497`; `app/colaboradores/services/estrutura.py:20-24`)

Leitores existentes no caminho da batida:

- Cascas da API, entregando colaborador e origem ao chokepoint. (`app/api/views.py:667`; `app/api/views_core.py:656`)
- Apuração, lendo o corte da empresa. (`app/ponto/services/fechamento.py:875`; `app/ponto/janelas.py:48-75`)
- Escritor financeiro, relendo colaborador e empresa sob trava. (`app/ponto/services/fechamento.py:2457-2475`)
- Consumidor, resolvendo a competência pelo cadastro atual e data do evento. (`app/chamados/reconciliador.py:1753-1761`)

### 6. Percursos da batida com a chave ligada

| Caminho | Dono da conta e cuidado |
|---|---|
| Normal | Pedido durável junto da batida, com baixa pelo escritor existente. `app/ponto/registro_batida.py:229-283`; `app/ponto/portas/celula.py:1726-1789`. |
| Pedido dá erro | Conta síncrona prevista pelo aval. Se também falhar, o código atual registra aviso e existe risco de ficar sem pedido durável. `app/ponto/services/fechamento.py:2420-2433`. |
| Dia sem célula | Outra célula da competência serve como representante. Sem nenhuma, conta síncrona, sujeita ao risco anterior. `app/escala/models.py:2020-2028`; `app/ponto/portas/celula.py:1748-1768`. |
| Batida retirada antes do consumo | Retração pelo escritor existente e recálculo pelos fatos apuráveis atuais. `app/ponto/registro_batida.py:399-408`; `app/ponto/turnos.py:2997`. |
| Competência guardada | Veto definitivo com baixa identificada, preservando a guarda. `app/ponto/services/fechamento.py:1608-1625`; `app/chamados/reconciliador.py:1760-1765`. |
| Cinco falhas | Pedido gravado, fora da fila viva, com alarme. Continua pendente até recuperação. `app/chamados/reconciliador.py:1580-1599,1724-1742`. |

Três cuidados sobre as conclusões novas de x_7:

- A recusa `sem_dia_da_jornada` permite processar o mensal, mas preserva eventual lavra diária anterior. A afirmação de que o dia fica sempre sem linha só vale quando não havia linha. (`app/ponto/services/fechamento.py:1465-1467,1507-1514,1573-1578`)
- A ordem de travas proposta precisa ser implantada também no consumidor. Hoje ele trava primeiro o evento financeiro. (`app/chamados/reconciliador.py:1753-1761`)
- Troca de empresa ou corte precisa manter identificável o pedido pendente durante a transição, considerando que o consumidor resolve a competência pelo cadastro relido. (`app/chamados/reconciliador.py:1758-1761`)

A execução deve provar principalmente a falha combinada do pedido e da conta síncrona. O alarme de cinco tentativas cobre pedidos existentes. (`app/chamados/management/commands/reconciliar_chamados.py:116-143`)

### 7. Apresentação do dinheiro

A solução de x_8, item (2), preserva a autoridade do `DiaPago`, incluindo valores zero. O dia sem lavratura conserva o caminho atual e o rótulo «sem apuração ainda». (`app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:12-14`)

A marca na página servida dentro do app está expressamente autorizada no Proibido de x_8. A exceção para o restante do aplicativo também está escrita no item (2). (`x_8_resposta_do_ronald.txt:5,16`)

A prova precisa alcançar o dia, o total mensal correspondente, PDF e cartão. Todos são leitores da mesma autoridade financeira. (`app/docs/LEIS.md:115`)

### 8. Proibido, Pronto, rito e números

- **Proibido:** motor, migration fora da exceção, segundo cálculo mensal, alteração da competência guardada e nova barreira à batida são compatíveis com `CLAUDE.md:123-134` e `app/docs/LEIS.md:78,115`.
- **Pronto:** igualdade entre os dois caminhos é prova de regressão pertinente. Permanecem os casos pela regra e propriedades fixas. (`CLAUDE.md:39-49`; `app/docs/LEIS.md:159`)
- **Rito:** mão única, RED, verificador, inteira, mutantes, opus final e teto de duas voltas por fatia são compatíveis com `CLAUDE.md:163-178,277-283`.
- **Escopo do brief:** incluir consumidor, vigia, cadastro e leitores da API. (`app/chamados/reconciliador.py:1654`; `app/colaboradores/services/estrutura.py:20-24`; `app/api/views.py:1439`)
- **Dependência:** conferir no brief o consumo do juiz do dia ainda em unificação pela DIA-DA-BATIDA-JUIZ-UNICO. A regra de dependência continua vigente. (`CLAUDE.md:273-276`; `app/docs/BACKLOG.md:1946`)
- **Alarme:** a cadência de um minuto, cinco tentativas e vigia de quinze minutos estão confirmados no código. O alarme novo de dez minutos é requisito de construção. (`app/config/crons.py:429-430`; `app/chamados/reconciliador.py:1542-1544`; `app/chamados/management/commands/reconciliar_chamados.py:128-143`)

## NAO VERIFICADO

- Impacto final de 0 colaboradores e 0 minutos e igualdade das rodadas da sombra. [nao verificado]
- P95 de 11 s contra 5 s, atraso de 77 s, estimativa de 20 s, 14 pedidos em sete dias e máximo de 30 s. [nao verificado]
- As 3 batidas sem célula entre 5.645, as 27 batidas da rajada, o caso de origem, as reservas, as trocas de empresa e o alcance por empresa declarados em x_7. [nao verificado]
- Compatibilidade efetiva das marcas com o aplicativo instalado. [nao verificado]
- Entrega do TXT da competência 12 e estado operacional das obras precedentes. [nao verificado]
- Registro dos avais de 26/12 posteriores à cópia e execução efetiva das provas previstas. [nao verificado]

O encaminhamento é verde para o brief, respeitada a vez aprovada. O portão específico dos cinco leitores permanece como condição de aceitação da obra. (`x_8_resposta_do_ronald.txt:4`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`)

## 26/12 14:38 · sessao 48a99c228473 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar a resposta de x_8 e seguir a fila, com medicao previa das contas livres | onde: app/core/views_supervisao_campo.py:89

## DIVERGENCIA

**D1 de x_9 — RESPONDIDA integralmente.**

O Proibido de x_1 mandava dizer que o supervisor ausente da lista estava sem conta.

O item (3) de x_8 determina expressamente:

> A gaveta diz o motivo de verdade, pela mesma funcao do quadro Supervisores do CAMPO-PAGINA-UNICA-2612-1340, que passa a cobrir tambem a pessoa que nao esta ativa, com a situacao dela.

A resposta satisfaz as duas regras que fundamentavam D1.

- L2 — “Tela e acao consultam a MESMA funcao.” `app/docs/LEIS-UI.md:23-25`.
- L7 — o texto explicativo “sai do MESMO mapa que o juiz usa”. `app/docs/LEIS-UI.md:77-80`.

O Proibido de x_8 também autoriza expressamente essa alteração na gaveta. A função compartilhada pode distinguir a situação cadastral da pessoa e a validade da conta, preservando `contas_de_gestao` como autoridade. `app/colaboradores/services/estrutura.py:310-316`, `app/templates/core/partials/_supervisores_linha.html:4`.

**Nenhuma divergência nova decorrente da resposta.** A alteração cabe na rota existente, no momento em que a gaveta carrega a lista de supervisores. `app/core/views_supervisao_campo.py:89-95`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:188-204`.

## OBSERVACAO

As 12 observações de x_9 permanecem aplicáveis. As confirmações anteriores sobre o código foram aproveitadas nesta reconferência.

**O1. Entrada e cortes vivos.** A exceção à pergunta (2) da ENTRADA-DE-OBRA está expressa. As demais perguntas continuam devidas. Preservar a precedência da LISTA e das outras obras já priorizadas, considerando também QUATRO-RESPOSTAS-2612-0620. Nenhum outro corte contrário foi identificado na busca por obra e função. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1984-1991`, `:2150-2156`, `:2193`.

**O2. Impacto.** O registro confirma 216 postos, dos quais 211 estavam sem supervisor, na medição anterior. O item (3) modifica a aceitação de gravações concorrentes e exige o rito correspondente. `app/docs/BACKLOG.md:3057`, `CLAUDE.md:175-178`.

**O3. Endereços antigos.** Preservar os chamadores identificados em x_9.

| Chamador | Referência |
|---|---|
| Pílulas e atalhos | `app/core/views_painel_campo.py:38-44` |
| Formulário e link Sem supervisor | `app/templates/core/painel_campo.html:14-34`, `:61` |
| Configurações | `app/templates/core/config/hub.html:15` |
| Redirecionamento antigo, com `modo_app` | `app/core/views_supervisao_campo.py:58-61` |
| Consulta situacional | `app/colaboradores/views.py:2800` |

Preservar os significados dos parâmetros `posto`, `q`, `praca`, `estado` e `dia`. `app/core/views_painel_campo.py:88-112`.

**O4. Números e busca.** Equipe e turno devem continuar vindo de `gaveta_posto.equipes`. Os contadores, os filtros e as marcações precisam representar o mesmo universo. A busca por pessoa deve preservar a prova contra a combinação indevida de nomes de pessoas diferentes. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/tests/test_painel_campo_postos.py:46`, `:70-72`, `app/docs/LEIS-UI.md:12-25`.

**O5. Elegibilidade e a emenda de x_8.** A lista da gaveta hoje devolve somente `pk` e `nome` dos supervisores ativos. O script deduz a causa da ausência e imprime “não está ativo”. Para cumprir x_8, a resposta dessa mesma rota deve disponibilizar também o motivo real pelo leitor compartilhado, inclusive para o supervisor indisponível que a gaveta já mostrava. O identificador dele já está disponível em `data-dono`. Isso cabe nas permissões expressas dos dois avais. `app/core/views_supervisao_campo.py:89-95`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204`, `app/templates/colaboradores/partials/painel_posto.html:10`.

**O6. Escritores atuais, conforme o censo de x_9.**

| Estado | Escritor | Trava atual |
|---|---|---|
| Supervisor do posto | `por_postos_supervisor` e executor comum | Postos por PK, `no_key=True`. `app/colaboradores/services/estrutura.py:164-166`, `:207-225` |
| Retirada e Desfazer | Mesmo executor | Mesma trava. `app/colaboradores/services/estrutura.py:169-182` |
| Ligação de conta | `ligar_conta` | Transação e unicidade. `app/colaboradores/services/estrutura.py:325-348` |
| Desligamento de conta | `desligar_conta` | Trava da ligação. `app/colaboradores/services/estrutura.py:364-374` |
| Perfil, grupos e ativação | Portas atuais de credenciais e usuários | Sem trava compartilhada com a supervisão. `app/core/credenciais.py:126-141`, `:199-204`, `app/core/views_usuarios.py:70-88`, `:191-212`, `:347-352` |

O Desfazer atribui o dono anterior pelo executor comum, por fora de `por_postos_supervisor`, e também precisa da recusa prevista. `app/colaboradores/services/estrutura.py:174-182`, `:215-225`.

**O7. Ordem das travas.** A recusa cabe nas portas existentes, mantendo a ordem postos → ligações. O desligamento deve proteger a ligação antes de verificar postos, sem adquirir suas travas em ordem inversa. A troca de conta mantém a transação externa, e o Excluir precisa conferir os postos remanescentes com a ligação protegida. A prova concorrente continua devida, inclusive contra a gravação de feriado. `app/colaboradores/services/estrutura.py:207-225`, `:364-374`, `app/core/views_supervisao_campo.py:163-191`, `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`.

**O8. Excluir e conta.** O Excluir da linha envia destino vazio pela rota existente. O quadro inferior conserva seu destino escolhido. Retira-se somente a oferta de Desfazer após Excluir. A correção da seleção por teclado deve impedir a gravação pelo simples evento `change`. `app/core/views_supervisao_campo.py:174-191`, `app/templates/core/partials/_supervisores_script.html:246-259`, `:290-295`.

**O9. Histórico.** Reaproveitar `_historico`, `_dia_de`, a rota do detalhe, o PDF e a gaveta da casa. A troca de dia precisa carregar a origem da abertura e manter a volta quando veio da lista. A etapa 3 da Central permanece apenas registrada, conforme x_8. `app/core/views_painel_campo.py:56-63`, `:116-170`, `app/templates/core/partials/_painel_campo_dia.html:5-9`.

**O10. O que sai pela L-111.**

- Estrutura de abas, `_ABAS`, `_ICONES` e tabela antiga de Postos, preservados os leitores necessários. `app/core/views_painel_campo.py:21-22`, `:66-107`, `app/templates/core/painel_campo.html:46-64`.
- Ramo de atualização exclusivo da tabela antiga. O ramo compartilhado com a página cadastral permanece necessário. `app/templates/colaboradores/partials/_gaveta_posto_script.html:239-263`.
- Quadro Colaboradores, inclusão provisória, estado `novos` e arrastar pessoas. A busca existente continua com chamador na escolha de colaborador. `app/templates/core/partials/_supervisores_quadros.html:26-30`, `app/templates/core/partials/_supervisores_script.html:27-70`, `:262-281`, `:312-330`, `app/core/views_supervisao_campo.py:80-104`.
- Oferta de Desfazer após Excluir. A rota e o escritor continuam necessários aos movimentos de postos e à gaveta. `app/core/urls.py:55-56`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:282-283`.

Código e testes exclusivos que perderem o último chamador saem no mesmo pouso. `app/docs/LEIS.md:139`.

**O11. Testes atingidos.** Mantém-se o censo de x_9, especialmente os testes de abas, inclusão provisória, Excluir seguido de Desfazer, filtros, histórico, gaveta e a prova da trava única antiga. A nova prova da causa real deve cobrir também a situação cadastral da pessoa, conforme x_8. `app/core/tests/test_supervisao_campo.py:133-176`, `:282`, `app/core/tests/test_smoke_supervisao_campo.py:384-420`, `:483-515`, `app/core/tests/test_painel_campo_postos.py:32-119`, `app/colaboradores/tests/test_porta_posto_supervisor.py:89-110`, `app/colaboradores/tests/test_ligacao_conta.py:308-343`.

**O12. Proibido, Pronto e rito.** Com D1 respondida, nenhuma impossibilidade de cumprimento foi identificada. Permanecem RED, volta intermediária, suite inteira, verificação do Codex, mutantes, censo e opus final pela concorrência. Se o diff exigir apagar arquivo usado em produção, a classificação passa pelo juiz de mão única e permanece a exigência de `!`. Os selos de interface abrangem as duas cascas. `CLAUDE.md:150-178`, `:193-196`, `bin/mao_unica.py:285-286`, `.claude/skills/ front-ui/SKILL.md:15-17`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

## NAO VERIFICADO

- Quantidade atual de contas de gestão livres por perfil, exigida antes da construção. **[nao verificado]**
- Impacto atual de zero colaboradores e zero minutos, quantidade de supervisores sem conta e distribuição dos motivos de inelegibilidade. **[nao verificado]**
- Teste manual de 26/12, uso real dos endereços antigos em produção, desempenho e apresentação nas duas larguras. **[nao verificado]** [nao verificado]
- Registro integral de CAMPO-PAGINA-UNICA-2612-1340 e TARDE-TRES-ITENS-2612-1415 na cópia. A reconferência utiliza os textos literais fornecidos nos anexos. **[nao verificado]**
- Estado atual dos pousos da fila. **[nao verificado]**

A pendência de medição das contas livres deve ser cumprida pela função real, considerando as ligações vivas, antes do construtor. `app/colaboradores/services/estrutura.py:310-316`, `app/core/views_supervisao_campo.py:72-77`.

## 26/12 14:32 · sessao a2515e4a5f1a · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: verde | proximo: ligar a chave na emp4 | onde: col707, 24/12 [nao verificado]

**1. Sim, a col707 é uma entrada comum.** Tipo E, origem app, intervalo False, pergunta None, retratada False e substituição None. (sonda/anexos:4)

**2. Alcance em 14 dias inteiros até 25/12/2026**

| Empresa | Batidas/dia média | Maior | Pessoas/dia média | Maior | Pessoas distintas | Fonte |
|---|---:|---:|---:|---:|---:|---|
| emp1 | 0,1 | 1 | 0,1 | 1 | 1 | sonda/anexos:8 |
| emp2 | 670,3 | 792 | 257,6 | 287 | 403 | sonda/anexos:9 |
| emp3 | 141,1 | 169 | 61,7 | 70 | 91 | sonda/anexos:10 |
| emp4 | 25,4 | 36 | 11,4 | 14 | 16 | sonda/anexos:11 |

**3. A emp4 deve ser a primeira a ligar a chave.** É a menor empresa com batidas todos os dias, com mínimo de 16 batidas diárias e 16 pessoas distintas no período. (sonda/anexos:8-11)

Referências numeradas a partir da primeira linha de conteúdo do dado raspado.

## 26/12 14:29 · sessao 4d560bd94be4 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: fechar o brief da fatia 1 e registrar o corte do juiz | onde: app/chamados/reconciliador.py:1753

## 1. MAPA DO CONTRATO

| Seção | Existe hoje | Falta ou diverge |
|---|---|---|
| Resposta antecipada | Escritor único da batida, dedup e resposta pelas três portas de registro. | Retirar a conta mensal da pilha da resposta. `app/ponto/registro_batida.py:171,229-236` |
| Batida e pedido juntos | Outbox transacional e porta única de emissão. | A batida ainda agenda o mensal em memória. `app/ponto/services/fechamento.py:2430`, `app/ponto/portas/celula.py:1726-1737` |
| Falha do pedido | Proteção contra falha do recálculo. | Savepoint próprio para a emissão, seguido do caminho síncrono quando ela falhar. `app/ponto/registro_batida.py:251-259` |
| Dia sem célula | Pedido financeiro associado a `celula_id` obrigatório. | Procurar representante na mesma competência. Hoje a REGEN procura apenas a célula do primeiro dia atingido. `app/escala/models.py:2020`, `app/ponto/portas/celula.py:1748-1768` |
| Fila parada | Fila durável, consumidor de minuto em minuto, exclusividade e cinco tentativas. | Prioridade financeira, novas leituras durante o minuto e alarme financeiro por idade. `app/chamados/reconciliador.py:1542-1599,1654-1742` |
| Aprovação | Autoridade central das `travas_aprovacao`. | Acrescentar a pendência às travas e reconferir no escritor. `app/folha/export.py:881-967`, `app/ponto/services/fechamento.py:1646-1687` |
| TXT | Recálculo em memória e carimbo de aprovação separado da entrada no arquivo. | Pular a aprovação de quem tem conta pendente e modificar a mensagem da empresa sem mensal elegível. `app/folha/views.py:179-244` |
| Medida da porta | Medição por pessoa e carimbo por empresa/competência. | Excluir temporariamente a pessoa da medição, contabilizar a exclusão e reincluir após cinco falhas. `app/folha/porta_export.py:537-551,681-804` |
| Dia sem número | `horas_do_dia` oferece número calculado com identificação da fonte. | Transportar a identificação existente até os leitores pertinentes. `app/ponto/services/espelho.py:122-138` |
| Dia lavrado | O gravado prevalece, inclusive zero. | Acrescentar a marca de pendência. `app/ponto/services/espelho.py:122-138` |
| Total, PDF e cartão | Autoridade compartilhada de totais. | Transportar a pendência das competências abrangidas. `app/relatorios/cartao_pela_celula.py:54-83,292-381` |
| Retrato, fechamento, relatórios e ranking | Leitores de projeções financeiras. | Linha sem número e contador de pessoas pendentes. `app/folha/retrato_folha.py:1380`, `app/ponto/services/fechamento_lista.py:52`, `app/folha/services/ranking_he.py:94-157` |
| Chave e volta | Cadastro de parâmetros por empresa. | Nova chave, escritor pelo cadastro e bifurcação na batida. `app/core/models.py:187-212`, `app/chamados/services/solicitacoes_no_app.py:10-21` |
| Mesmo número | Mesma autoridade mensal e mesmos fatos apuráveis. | Prova de igualdade com a atomicidade definitiva, concorrência e todos os casos RED. `app/ponto/services/fechamento.py:654,1572-1589`, `app/ponto/turnos.py:2997-3030` |

### Achados que qualificam o contrato

- **Os 77 segundos são a mediana da espera.** Nas três rodadas completas B, as medianas foram 77,554 s, 76,683 s e 77,653 s. O pior observado foi 86,806 s. O canário esperou 81,447 s. `x_7_medida_da_sombra.txt:4,6,8,10` (anexo).
- O ganho de P95 foi de aproximadamente 10,3–11,3 s para 4,0–4,8 s. As projeções numéricas fornecidas coincidem nas seis rodadas completas. A previsão de aproximadamente 20 s para a fila reformada permanece [nao verificado]. `x_7_medida_da_sombra.txt:5-10` (anexo).
- **A baixa financeira atual pode declarar concluído um pedido cuja rubrica diária foi recusada.** O mensal incrementa `processados` mesmo com `recusou_motor`; o consumidor aceita `lavrados` como condição de baixa. `app/ponto/services/fechamento.py:1507-1515,1572-1578`, `app/chamados/reconciliador.py:1760-1765`.
- **A fila atual exclui eventos posteriores ao corte inicial da rodada**, mesmo quando ainda existe tempo disponível. `app/chamados/reconciliador.py:1680-1684,1738-1739`.
- A conta mensal preserva os carimbos existentes e cria mensal aberto quando necessário. Assim, um mensal anteriormente aprovado continua aprovado durante a pendência. O novo clique deverá impedir um novo carimbo conforme o aval. `app/ponto/services/fechamento.py:1198-1218,1405-1423`.
- A afirmação sobre HE e veredito exige qualificação. O mensal não é o escritor desses fatos, mas o mesmo consumidor executa posteriormente decisões de HE e outros efeitos da célula representante. A equivalência dos TXT precisa cobrir esses efeitos. `app/chamados/reconciliador.py:1700-1718`, `app/ponto/services/ponta_pequena.py:110-119`.
- A promessa de nenhuma batida barrada deve ser entendida como nenhuma barreira adicional por causa da fila. As recusas e a deduplicação atuais continuam regidas pelas portas existentes. `app/docs/LEIS.md:78`, `app/ponto/registro_batida.py:189-225`.

## 2. ESCRITORES

### Batida e agendamento financeiro

- `registrar_batida` — criação e chamada de `_fechamento_por_evento`. `app/ponto/registro_batida.py:229-236`.
- API de ponto, casca principal — registro pelo chokepoint. `app/api/views_core.py:654-674`.
- API de ponto, outra casca — registro pelo mesmo chokepoint. `app/api/views.py:665-685`.
- PWA — registro de chão com origem `app`. `app/ponto/services/triagem_batida.py:719-735`.
- `anotar` — alteração de campos e agendamento quando muda a apuração. `app/ponto/registro_batida.py:337-397`.
- `retratar_batida` — retirada lógica da marca, delegando a `anotar`. `app/ponto/registro_batida.py:399-408`.
- `restaurar_batida` — reapresentação e recálculo síncrono na revisão. `app/ponto/registro_batida.py:411-429`.
- `apagar` — exclusão e chamada direta de `recalcular_por_evento`. `app/ponto/registro_batida.py:431-453`.
- `anexar_foto` — grava foto e anota a Batida, podendo despertar novamente seus sinais. `app/ponto/registro_batida.py:460-475`.
- `semear` — criação em lote para ensaio. `app/ponto/registro_batida.py:495-499`.
- `apagar_em_ensaio` — exclusão de lote para ensaio. `app/ponto/registro_batida.py:505-509`.
- Resolução pelo chamado — registro, anotação, foto e retratação. `app/chamados/services/acoes_chamado.py:44-69,262`.
- Materialização de resposta de disputa — criação e vinculação da pergunta de origem. `app/chamados/services/materializacao.py:1753,1817,1880`.
- Regularização externa — criação, exclusão e alteração. `app/chamados/services/regularizacao_ext.py:67,139,157`.
- Justificativas — criação e anotação de saída. `app/ponto/services/justificativa.py:424,440,764,782`.
- Ajustes pela página de ponto — anotação, exclusão e criação. `app/ponto/views.py:464,1812-1834`.
- Troca de tipo — anotação e relavra das competências julgadas. `app/ponto/services/flip_batida.py:53-107`.
- Retratação humana — retirada e anotação pela porta. `app/ponto/services/retratar_humano.py:171,203`.
- Veredito de célula — criação de marca pela porta. `app/ponto/services/veredito_celula.py:503`.
- Revisão da retratação — restauração pela porta. `app/ponto/services/par_relampago_na_lista.py:511`.
- Foto posterior das duas APIs e da tela — delegação a `anexar_foto`. `app/api/views_core.py:760,826`, `app/api/views.py:771,847`, `app/ponto/views.py:3130`.

A declaração dos escritores permitidos de Batida e FotoBatida confirma a concentração em `registro_batida.py`. `app/core/portas.py:105-106`.

### EventoCelula

- `emitir_evento_celula` — INSERT único. `app/ponto/portas/celula.py:1726-1737`.
- `_emitir_pedido_recalculo` — pedido financeiro da REGEN. `app/ponto/portas/celula.py:1748-1768`.
- `salvar_e_emitir` — emissão no atomic da célula. `app/ponto/portas/celula.py:1780-1789`.
- Emissão de folgas reescritas. `app/ponto/portas/celula.py:1771-1777`.
- Emissão na reescrita da grade. `app/ponto/portas/celula.py:1594`.
- Núcleo — emissão pelo turno aberto que fechou. `app/ponto/nucleo.py:87-97`.
- Signal da pergunta — emissão. `app/chamados/signals.py:224-232`.
- Nascimento de chamado pelas duas portas. `app/chamados/models.py:1078-1079,1199-1200`.
- `PerguntaDisputa.acordar_celulas` — emissão por mudança relevante da pergunta. `app/chamados/models.py:4044-4063`.
- Vigia de hora — emissão pelo prazo vencido. `app/ponto/services/vigia_de_hora.py:103-124`.
- Semeadura — chamados vivos e perguntas órfãs. `app/chamados/reconciliador.py:1617-1649`.
- `baixar_pedido_recalculo` — grava `recalculado_em`. `app/ponto/portas/celula.py:1740-1745`.
- REGEN — baixa imediata quando aquele ato já produziu a lavra completa. `app/ponto/portas/celula.py:1766-1768`.
- Consumidor — baixa financeira depois da lavra ou veto definitivo. `app/chamados/reconciliador.py:1744-1769`.
- Consumidor — incrementa tentativas, registra erro, adia ou baixa o processamento geral. `app/chamados/reconciliador.py:1724-1733`.
- Morte — predicado de cinco tentativas, sem nova escrita de estado. `app/chamados/reconciliador.py:1582-1594`.
- Retenção — apaga eventos processados depois de sete dias. `app/chamados/reconciliador.py:1543,1740`.
- Rearme de pedido financeiro morto — nenhuma porta localizada na busca de escritores. [nao verificado].

### Mensal e rubricas do dia

- `recalcular_fechamento_mes` — criação, gravação e atualização dos números. `app/ponto/services/fechamento.py:654,1210-1218,1403-1423`.
- `recalcular_fechamento_frota` — delega ao mesmo escritor. `app/ponto/services/fechamento.py:575-589`.
- `recalcular_por_evento` — agenda ou executa o escritor financeiro. `app/ponto/services/fechamento.py:2318-2433`.
- `lavrar_efeito_mensal_no_ato` — recálculo sob as travas do ato. `app/ponto/services/fechamento.py:2436-2453`.
- `recalcular_na_revisao` — relavra da revisão de batida. `app/ponto/services/fechamento.py:2480-2522`.
- Aprovação individual. `app/ponto/services/fechamento.py:1658-1687`.
- Aprovação coletiva, inclusive pelo TXT. `app/ponto/services/fechamento.py:1646-1655`.
- Reabertura individual. `app/ponto/services/fechamento.py:1694-1699`.
- Reabertura coletiva. `app/ponto/services/fechamento.py:1689-1691`.
- Reabertura de período. `app/ponto/services/fechamento.py:1816-1836`.
- Reposição do previsto da REGEN. `app/ponto/services/fechamento.py:1711-1720`.
- Restauração financeira. `app/ponto/services/fechamento.py:1723-1774`.
- Invalidação do previsto. `app/ponto/services/fechamento.py:2113-2130`.
- Invalidação do derivado. `app/ponto/services/fechamento.py:2133-2187`.
- Exclusão financeira de ensaio. `app/ponto/services/fechamento.py:2288-2292`.
- `dia_pago.lavrar` — substituição atômica das rubricas da competência. `app/ponto/services/dia_pago.py:147,380-382`.
- `dia_pago.retratar_exportada` — atualização das linhas existentes e criação das faltantes. `app/ponto/services/dia_pago.py:478,605-616`.
- `dia_pago.apurar_furo_da_exportada` — atualização específica do furo. `app/ponto/services/dia_pago.py:669,746-750`.
- Backfill de DiaPago — escritor mensal em modo de lavratura diária. `app/ponto/management/commands/lavrar_dias_pagos.py:108`.
- Recálculo pela tela. `app/ponto/views.py:1280`.
- Recálculo pelo comando existente. `app/ponto/management/commands/recalcular_fechamento.py:216`.
- Lavra de célula e regeneração — agendamentos financeiros. `app/ponto/portas/celula.py:1634,1800`.
- Decisão e revogação de HE — agendamentos financeiros. `app/ponto/portas/he.py:250,549`.
- Validação de pergunta e folga — agendamentos financeiros. `app/chamados/services/validacao.py:638,865`.
- Veredito humano — agendamento ou relavra no ato. `app/ponto/services/veredito_celula.py:298,666`.
- Justificativa humana — relavra no ato. `app/ponto/services/justificativa.py:354`.

A chave nova alcança somente as três portas de registro de chão. Os demais caminhos permanecem com a temporalidade que já possuem. `app/api/views_core.py:656`, `app/api/views.py:667`, `app/ponto/services/triagem_batida.py:721`.

## 3. LEITORES

Proposta de entrada compartilhada da marca por `conta_pendente`, carregada em lote e entregue aos produtores atuais de contexto. As funções abaixo são os pontos de integração existentes.

### Dia, cartão e totais

| Leitor | Entrada da marca |
|---|---|
| Espelho individual web | `espelho_do_colab` e `montar_dias`. `app/ponto/services/espelho.py:412,1267` |
| Espelho do gestor | Mesmo produtor do espelho. `app/ponto/views.py:163-166` |
| Calendário individual | `contexto_calendario`. `app/colaboradores/services/calendario.py:365,871-906` |
| Calendário na gaveta | Mesmo `contexto_calendario`. `app/colaboradores/services/drawer.py:141-142` |
| Relatório de furos com calendário | Consumir a marca do contexto calendário. `app/templates/relatorios/furos.html:44` |
| Espelho PDF | `_coletar_dados_espelho`. `app/relatorios/pdf_espelho.py:176,615-618` |
| Cartão-ponto | `folha_manda` e coletor compartilhado do PDF. `app/relatorios/cartao_pela_celula.py:292`, `app/relatorios/pdf_espelho.py:693` |
| Total mensal no espelho | `folha_manda`. `app/ponto/services/espelho.py:1376` |
| Ficha do copiloto | `ficha_do_colab`, recebendo a marca do resumo. `app/colaboradores/services/ficha.py:99,200-211` |
| Rescisão, rubricas diárias | `posicao`. `app/folha/services/rescisao.py:91`, `app/templates/folha/_rescisao_posicao.html:53-54` |
| Rescisão, total e banco | `posicao` e `saldo_banco_da_rescisao`. `app/folha/services/rescisao.py:73,91` |
| Espelho dentro do app servido pelo servidor | Mesmo espelho web. `app/api/painel_do_app.py:41-46` |
| API nativa, dias | `api_espelho_v2`, lendo `horas_do_dia`. `app/api/views.py:1507,1577` |
| API nativa, totais | Resumo de `espelho_do_colab`. `app/api/views.py:1640-1668` |

`espelho_do_colab` cobre simultaneamente web, parte do PDF e resumo da API. `folha_manda` cobre os totais compartilhados. `contexto_calendario` cobre o calendário individual e sua gaveta. `app/ponto/services/espelho.py:1267,1376`, `app/colaboradores/services/drawer.py:141-142`, `app/api/views.py:1652-1664`.

### Decisões financeiras

| Leitor | Entrada da marca |
|---|---|
| Aprovar individual | `classificar_export.travas_aprovacao`, reconferido em `aprovar`. `app/ponto/views.py:1534-1543`, `app/ponto/services/fechamento.py:1658` |
| Aprovar lote | Mesmo classificador e `aprovar_lote`. `app/ponto/views.py:1327-1399`, `app/ponto/services/fechamento.py:1646` |
| Aprovação decorrente do TXT | Mesmas travas. `app/folha/views.py:236-244` |
| Gerar TXT | `classificar_export` para o carimbo e `gerar_dominio_txt` para a mensagem da empresa sem mensal elegível. `app/folha/export.py:881`, `app/folha/views.py:196-244` |
| Medir a porta | `medir`, compartilhando a carga entre seus dois universos. `app/folha/porta_export.py:537,681` |
| Medida cartão × TXT | `divergencia` e comando que a percorre. `app/relatorios/cartao_pela_celula.py:207-245`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68` |
| Estado e apresentação da porta | `estado_da_porta`, lendo cobertura da medição. `app/folha/porta_export.py:1377-1417` |
| Reavaliar vazios | `reavaliar_vazios`, evitando atuação pelo zero provisório. `app/ponto/views.py:1411,1437-1452` |
| Trancar competência | `classificar_export` e `trancar_periodo`. `app/ponto/services/fechamento.py:1784-1814` |
| Validação de PDF | `referencia_do_espelho`. `app/folha/validacao_pdf.py:29,61` |

### Painéis e relatórios

| Leitor | Entrada da marca |
|---|---|
| Lista do fechamento mensal | `montar_resumos`. `app/ponto/services/fechamento_lista.py:52-122` |
| Linhas paginadas do fechamento | Mesmo `montar_resumos`. `app/ponto/views.py:1067-1113` |
| Painel lateral do fechamento | `painel_fechamento`. `app/ponto/views.py:992,1016-1032` |
| Retrato da folha | Carga em lote na leitura do retrato. `app/folha/views_retrato.py:132,202-222` |
| PDF do retrato | Mesmo conjunto de linhas consumido pela tela. `app/folha/views_retrato.py:375` |
| Raio-X da folha | Mesmo retrato e sua classificação. `app/folha/views_retrato.py:517` |
| Prévia da folha | `montar_previa`, repassando a pendência do classificador. `app/folha/previa.py:29-45` |
| Horas do mês e CSV | Carga do relatório. `app/relatorios/views.py:76-120` |
| Extrato parcial | Carga e resumo do extrato. `app/relatorios/views.py:554-587` |
| Gestão de HE e PDF | Produtor da gestão. `app/ponto/services/gestao_he.py:278,321`, `app/ponto/views.py:860` |
| Prévia de autorização de HE | Produtor da autorização. `app/ponto/services/autorizacao_he_periodo.py:172-175` |
| Ranking HE | `ranking`. `app/folha/services/ranking_he.py:94-157` |
| Consulta individual HE | `apuracao_colab`. `app/folha/services/ranking_he.py:174,209-235` |
| API de mensageria, ranking | Consumidor de `ranking` e `apuracao_colab`. `app/api/views_mensageria.py:1637-1675` |
| API de mensageria, classificação financeira | Carga do classificador. `app/api/views_mensageria.py:292` |
| Painel de supervisão | `dashboard_supervisor`. `app/core/views.py:341,421` |
| Ficha 360 | `contexto_detalhe`. `app/colaboradores/services/detalhe.py:10,115-140` |
| Fio do colaborador | Produtor de histórico mensal. `app/inteligencia/resumo.py:36-38` |
| Inteligência, agregado, HE e PDF | Carga dos respectivos relatórios. `app/inteligencia/views.py:116-126,388-399,538` |
| Alertas e scores financeiros | Carga dos comandos existentes. `app/inteligencia/management/commands/gerar_alertas.py:132`, `app/inteligencia/management/commands/calcular_scores.py:88` |

A pendência deve ser carregada antes de agregar, contar ou ordenar por horas. Ocultar somente o número na última coluna deixaria os agregados e rankings usando a informação antiga. `app/folha/services/ranking_he.py:111-157`, `app/ponto/services/fechamento_lista.py:52-122`.

A exaustividade fora dos caminhos identificados pelo censo e pelos anexos permanece [nao verificado].

## 4. CONTRATO DE ENTRADA DE `conta_pendente`

| Elemento | Desenho proposto |
|---|---|
| Fonte | `EventoCelula.pedido_recalculo` e `recalculado_em`. `app/escala/models.py:2027-2028` |
| Unidade | Empresa, colaborador, mês e ano da competência atingida. `app/ponto/services/fechamento.py:2010,2398-2410` |
| Universo | Pessoas alcançadas por pedido financeiro sem baixa, inclusive sem mensal gravado. `app/ponto/portas/celula.py:1748-1768` |
| Exclusão | Eventos ordinários com `pedido_recalculo=None` e pedidos financeiros com `recalculado_em` preenchido. `app/chamados/reconciliador.py:1699-1701` |
| Pendente vivo | Pedido sem baixa financeira e com menos de cinco tentativas. `app/chamados/reconciliador.py:1542,1582` |
| Pendente morto | Pedido sem baixa financeira e com cinco ou mais tentativas. Continua pendente para apresentação e aprovação. `app/chamados/reconciliador.py:1585-1594` |
| Em execução | Continua pendente até o commit da lavra e da baixa. O modelo atual não possui estado individual de execução. `app/escala/models.py:2020-2028` |
| Outros efeitos pendentes | Pedido com baixa financeira e processamento geral incompleto fica fora da pendência financeira. `app/chamados/reconciliador.py:1700-1733` |

Interface proposta: receber em lote os pares de empresa, pessoa e competência e devolver um mapa com presença de pendência, quantidade viva e quantidade esgotada. A mesma resposta serve para aprovação, marca, alarme e medida da porta. A estrutura existente permite a distinção pelos campos citados. `app/escala/models.py:2020-2028`.

**Uma consulta por página ou ato.** Carregar todos os pedidos relevantes dos IDs do recorte, de uma vez. Resolver as competências legadas com os colaboradores e empresas já carregados. Os leitores recebem o mapa, inclusive os produtores que chamam outros produtores. `app/folha/export.py:927-939`, `app/ponto/services/fechamento.py:2010`.

Para os pedidos novos, guardar no JSON a identidade original da empresa, competência atingida, batida, dias julgados, autoria e motivo. `EventoCelula.data` conserva a data da célula representante. A caixa JSON existente comporta os campos adicionais. `app/escala/models.py:2020-2028`, `app/ponto/portas

[truncado em 20000 de 44702 caracteres]

## 26/12 14:18 · sessao 1c2da1ff3d62 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: completar o caso de origem e corrigir os registros x_7 e x_8 antes do construtor | onde: CLAUDE.md:46 [nao verificado]

## DIVERGENCIA

Nenhuma confirmada no aval literal. As duas respostas da Batida respeitam a autoridade do gravado, condicionam a construção à prova e preservam as proibições anteriores. A etapa 3 da Central continua sendo exclusivamente registro. (`CLAUDE.md:31-49`, `app/docs/LEIS.md:115`, `x_1_aval.txt:4-13`)

## OBSERVACAO

### 1. Conferência das cláusulas, inclusive Proibido e Pronto

| Trecho do aval | Conferência |
|---|---|
| Nada muda na ordem | Compatível com a ordem anteriormente aprovada nos anexos. O corte anterior da DIA já a retirava da frente. `app/docs/CORTES.md:2192` |
| Impacto 0 colabs e 0 min | Declara o efeito imediato do registro. O impacto da construção ainda exige medida pela função real. `CLAUDE.md:259-268` |
| Caso de origem escrito antes do construtor | Compatível. Falta materializar pessoa por id, dia, competência e resultado esperado pela regra. `CLAUDE.md:46-49` |
| Item (1), igualdade dos TXT e parada se divergirem | Compatível com o escopo literal e a preservação do resultado financeiro. `CLAUDE.md:31-32,42-49` |
| Item (2), gravado com marca | Cumpre a L-095. A apresentação provisória não autoriza uma segunda conta diária. `app/docs/LEIS.md:115` |
| Item (3), mesma função dos Supervisores | Compatível com juiz único e com a exceção expressa para a frase da gaveta. `CLAUDE.md:35-37`, `x_1_aval.txt:6,12` |
| Item (4), registro da etapa 3 | Compatível com o mapa. Permanecem a validação da etapa 2, CHEGOU-E-VIU no ar e a solução da batida sem localização. `app/docs/CORTES.md:2023-2027,2192` |
| Proibido | Preserva motor, competência guardada, versão do app, escritor único, permissões atuais e as fronteiras das obras. `CLAUDE.md:123-134,201-203`, `x_3_aval_batida.txt`, `x_4_aval_campo.txt` |
| Pronto | É o pronto do registro deste aval. Continuam exigíveis as provas de construção dos avais anteriores. `CLAUDE.md:31-32,169-180`, `x_1_aval.txt:13` |
| Conferência, PROCUREI, OMITI e ATALHO | A conferência é compatível com o rito. A busca declarada pelo autor está [nao verificado]. `CLAUDE.md:239-242` |

### 2. Cortes vivos encontrados por função e por obra

| Corte | O que permanece obrigatório |
|---|---|
| RESPOSTAS-COERENCIA-1.6 | O filtro `STATUS_NO_TXT` deve morar dentro de `classificar_export`. **O código atual ainda filtra em `montar_linhas_export`.** O aval novo não dispensa aquele corte. `app/docs/CORTES.md:709`, `app/folha/export.py:832-840` |
| HE-RETEM-SO-O-COLAB-1712-1445 | HE acima do limite e sem decisão continua sendo motivo de retenção individual. `app/docs/CORTES.md:857` |
| PORTA-MEDE-O-MES-QUE-FECHA-2212-0230 | Continua a medição diária da competência anterior até a entrega, com cartão × TXT por competência. `app/docs/CORTES.md:1125-1133` |
| POUSO-REGRAVA-2212-1900 | Continua o dever de regravar e medir as competências abertas cuja conta mudou por pouso. `app/docs/CORTES.md:1344-1351` |
| O-OUTBOX-CONTRATO-DE-ENTRADA | Emissão pela porta única e no mesmo atomic do fato. `app/docs/CORTES.md:680` |
| ESPELHO-TELA-LE-A-FOLHA | Tela e cartão compartilham a autoridade dos totais. `app/docs/CORTES.md:521` |
| O256-RAIO-X-DO-RETRATO | O Raio-X da Folha conserva a função de aceite das cobranças. `app/docs/CORTES.md:587` |
| GESTAO-POSTO-ABRE-A-GAVETA-2512-1750 | A gaveta do posto é compartilhada pelas duas páginas e pelas portas existentes. `app/docs/CORTES.md:1908-1916` |
| FOLHA-GESTAO-ETAPA-2-2612-0815 | O encaminhamento da pessoa retida à Resolver pertence à futura troca. `app/docs/CORTES.md:2193` |

O corte RESPOSTAS-COERENCIA-1.6 merece atenção especial no brief. Seguir com a prova dos cinco leitores não constitui dispensa para conservar o filtro de estado fora do juiz. (`CLAUDE.md:14-20`, `app/docs/CORTES.md:709`)

### 3. Dois TXT sob o mesmo carimbo da porta

**Sim, o código atual permite.** Uma tentativa concluída, verde e do mesmo dia libera sucessivos cliques. Gerar o TXT aprova os elegíveis e registra uma exportação, sem solicitar automaticamente outra medição. (`app/folha/porta_export.py:1377-1417,1458-1473`, `app/folha/views.py:238-244,298-299`)

O que pode disparar medida nova entre os dois:

- Clique com estado `SEM_MEDICAO` ou `FALHA`. (`app/folha/porta_export.py:1468-1473`)
- Virada do dia ou carimbo antigo que ainda contabilizava a HE como falha da empresa. (`app/folha/porta_export.py:1366-1417`)
- Execução do comando de medição pelo cron ou manualmente. (`app/config/crons.py:1933`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:21-26,244-268`)
- Regravação e medição exigidas por pouso que mudou conta. (`app/docs/CORTES.md:1346`)

A prova deve conferir a identidade da tentativa e do carimbo, além do conteúdo dos dois arquivos. (`app/folha/porta_export.py:1406-1417`)

### 4. Os cinco leitores e os cuidados na prova

| Leitor | Confirmação |
|---|---|
| `he_pendente_lavrado.ler` | Lê o retrato gravado da HE. `app/ponto/services/he_pendente_lavrado.py:313-320` |
| `_dias_sem_decisao` | Lê veredito e protestos da célula gravada. `app/folha/export.py:1428-1487` |
| `montar_linhas_export` | Filtra pelo estado do mensal. `app/folha/export.py:832-840` |
| `estado_da_porta` | Lê pedido e carimbo da medição. `app/folha/porta_export.py:1377-1417` |
| `fechamentos.exists()` | Exige algum mensal aberto ou aprovado. `app/folha/views.py:179-197` |

Três cuidados indispensáveis:

- A primeira geração registra um TXT vigente. A segunda passa a considerar suas matrículas no crivo de HE. A prova precisa distinguir esse efeito da chegada da conta. (`app/folha/models.py:204-219`, `app/folha/export.py:1121-1129`)
- O retrato da HE é atualizado também pela medição. Os dois TXT podem concordar lendo o mesmo retrato anterior. A pessoa com HE nova precisa ter seu resultado conferido também pela L-097. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61,267-268`, `app/docs/LEIS.md:117`)
- O cartório julga a célula no sinal da própria batida. O caso de mudança de veredito deve demonstrar essa mudança efetivamente. (`app/ponto/signals.py:97-114,167-171`)

**Empresa sem mensal:** a recusa atual está em `app/folha/views.py:196-197`:

> Nenhum fechamento calculado para %s em %02d/%d — recalcule a competencia.

A mesma recusa alcança uma empresa cujos mensais existentes estejam todos fora dos estados admitidos. A frase nova precisa distinguir a pendência financeira dessa outra situação. (`app/folha/views.py:179-197`)

### 5. Censo dos leitores do dia e dos totais

**Número gravado por dia**

| Lugar | Arquivo:linha |
|---|---|
| Espelho individual, colaborador e gestor | `app/ponto/views.py:163-166`, `app/templates/ponto/espelho.html:290-314` |
| Calendário individual | `app/colaboradores/services/calendario.py:871-906`, `app/templates/colaboradores/partials/_calendario_grade.html:165` |
| Calendário na gaveta | `app/colaboradores/services/drawer.py:141-142` |
| Relatório de furos com calendário | `app/templates/relatorios/furos.html:44` |
| Espelho PDF e cartão-ponto | `app/relatorios/pdf_espelho.py:615-618,693` |
| Rescisão, rubricas diárias | `app/templates/folha/_rescisao_posicao.html:53-54` |
| API do espelho, dias com e sem batidas | `app/api/views.py:1507-1524,1577-1592` |

**Totais do período ou competência**

| Lugar | Arquivo:linha |
|---|---|
| Espelho web, badges e rubricas mensais | `app/templates/ponto/espelho.html:40-88` |
| Espelho, total das linhas | `app/ponto/services/espelho.py:937-950` |
| Cartão e PDF, badges e total das linhas | `app/relatorios/pdf_espelho.py:448,615-618` |
| Fechamento mensal e paginação | `app/ponto/views.py:1106-1113,1166-1182`, `app/templates/ponto/_fech_linha.html:49-51` |
| Painel lateral do fechamento | `app/ponto/views.py:1016-1032`, `app/templates/ponto/partials/painel_fechamento.html:32-34` |
| Relatório Horas do mês e CSV | `app/relatorios/views.py:76-120`, `app/templates/relatorios/horas_mes.html:33,67-69` |
| Extrato parcial, individual e agregado | `app/relatorios/views.py:554-587`, `app/templates/relatorios/extrato_parcial.html:71-91` |
| Gestão de HE, tela e PDF | `app/ponto/services/gestao_he.py:278,321`, `app/templates/ponto/gestao_he.html:223`, `app/ponto/views.py:860` |
| Prévia de autorização de HE | `app/ponto/services/autorizacao_he_periodo.py:172-175` |
| Ranking HE e consulta individual | `app/folha/services/ranking_he.py:111-157,209-235`, `app/api/views_mensageria.py:1637-1675` |
| Ficha 360 | `app/colaboradores/services/detalhe.py:115`, `app/templates/colaboradores/detalhe.html:48-58` |
| Ficha do copiloto | `app/colaboradores/services/ficha.py:200-211` |
| Fio do colaborador, histórico mensal | `app/inteligencia/resumo.py:36-38`, `app/templates/chamados/fio_colaborador.html:42-52` |
| Inteligência, agregado, lista de HE e PDF | `app/inteligencia/views.py:116-126,388-399,538` |
| Rescisão, totais | `app/templates/folha/_rescisao_posicao.html:29-32` |
| API do espelho, resumo mensal | `app/api/views.py:1640-1668` |

Os totais hoje têm fontes diferentes conforme o recorte. `folha_manda` pode ler a lavratura diária ou o fechamento calculado em memória. Portanto, a presença de um pedido pendente precisa acompanhar os leitores antes de chegar ao desenho da marca. (`app/relatorios/cartao_pela_celula.py:54-65,330-381`, `app/ponto/services/fechamento.py:2277-2285`)

A Folha nova também deverá herdar a marca quando incorporar as horas gravadas previstas na parte A2. (`app/docs/CORTES.md:2193`)

### 6. App, PDF legal e documentos já emitidos

- **Página do app servida pelo sistema:** o painel do app 35 abre Espelho em `/ponto/espelho/`. Essa página usa o mesmo template do sistema, inclusive a casca do app. (`app/api/painel_do_app.py:41-46`, `app/templates/ponto/espelho.html:1`, `app/core/context_processors.py:210`)
- **API nativa:** o gravado prevalece inclusive quando vale zero. Sem lavratura, existe a leitura calculada e identificada como tal. (`app/ponto/services/espelho.py:122-138`, `app/api/views.py:1490-1507`)
- **Batida recente:** o servidor devolve imediatamente os dados da batida registrada e dispõe da leitura da última marcação. (`app/api/views_core.py:800-810`, `app/api/painel_do_app.py:64-72`)
- **Espelho legal:** não encontrei proibição escrita de acrescentar a marca de pendência ao PDF novo. Permanecem a exibição das marcações cruas, o limite até ontem, a recusa por disputa aberta e o procedimento de hash. (`app/docs/LEIS.md:76`, `app/relatorios/services.py:15-48`, `app/relatorios/pdf_espelho.py:812-851`)
- **PDF já emitido:** a marca deve integrar uma nova geração, preservando a autenticidade e o artefato anterior. (`app/relatorios/pdf_base.py:149-180`, `app/relatorios/models.py:12-58`)
- **TXT já gerado:** conteúdo e hash são imutáveis. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`)
- **Holerite publicado:** continua fora da mudança conforme o contrato. Seu universo e sua fonte são próprios. (`app/docs/LEIS.md:132`, `x_7_contrato_batida_depois.md:35`)

### 7. A função da frase dos Supervisores

O produtor do quadro já existe: `supervisores(linhas)` reúne donos dos postos, contas ligadas e respectivas cargas. (`app/core/views_supervisao_campo.py:38-53`)

A autoridade para determinar se uma conta é de gestão também existe: `contas_de_gestao()`. (`app/colaboradores/services/estrutura.py:310-316`)

A função compartilhada que explica **sem conta, conta desativada, sem perfil de gestão, conta presa ao login de colaborador ou pessoa inativa** ainda precisa nascer na obra de Gestão de campo. Hoje a linha dos Supervisores desenha diretamente a situação do colaborador. (`app/templates/core/partials/_supervisores_linha.html:2-10`)

A frase atual da gaveta é decidida no JavaScript. Quando o dono atual fica fora da lista devolvida pelo servidor, acrescenta-se literalmente **«não está ativo»**. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:195-203`)

### 8. Afirmações sobre a Central

| Afirmação | Veredito |
|---|---|
| Existe quadro Equipe | Confirma. `app/templates/chamados/painel_gestao.html:130` |
| Hoje, 48h, 72h e 7 dias | Confirma, com último rótulo `7d`. `app/templates/chamados/painel_gestao.html:132-135` |
| Contador do sistema sozinho | Confirma. Hoje conta encerramentos sem `respondido_por`. `app/chamados/services/painel.py:276`, `app/templates/chamados/painel_gestao.html:136` |
| Raio-X da Folha usa `placar_aceite` | Confirma, quando o dono Colab está aceso. `app/folha/views_retrato.py:571-574` |
| Raio-X leva o filtro aceso | Confirma para verbo e empresa. Praça, busca e urgência ficam fora desse transporte atual. `app/templates/chamados/painel_gestao.html:665-667`, `app/chamados/views.py:1620-1628` |
| Raio-X está junto de Resumo e Colunas | Confirma. `app/templates/chamados/painel_gestao.html:218-254` |
| Histórico usa `atos_de_gestao.py` | Confirma. `app/core/views_painel_campo.py:56-63` |
| Histórico pede `gerir_usuarios` | Confirma na página, no dia a dia e no PDF. `app/core/views_painel_campo.py:84-86,142-152` |
| Resolver pede `ver_saude_sistema` | Confirma, cumulativamente com a condição de gestor. `app/chamados/views_resolver.py:28-31` |

A leitura do Histórico hoje é diária. Ela entrega instante, grupo, cor e frase, embora a trilha original carregue antes e depois. A etapa 3 terá de ampliar essa mesma leitura para cumprir integralmente o mapa. (`app/core/atos_de_gestao.py:519-535,599-644`)

### 9. Fidelidade de x_7 aos itens (1) e (2)

**Item (1):** foram preservados a igualdade linha a linha, os dois casos adicionais, o mesmo carimbo, a ausência de nova medida, a condição de parada e a prova própria da empresa sem mensal. (`x_1_aval.txt:4`, `x_7_contrato_batida_depois.md:59-66`)

Há uma afirmação acrescentada:

> A conta do mês não escreve os quatro primeiros.

Precisa ser qualificada. A conta cria mensal quando ele falta, e o estado desse mensal é justamente um dos cinco insumos identificados. O objeto calculado em memória também nasce aberto nesse caso. (`app/ponto/services/fechamento.py:1198-1218`)

**Item (2):** preservou gravado, marca diária, marca no total, PDF, cartão e limite das páginas servidas pelo sistema. (`x_7_contrato_batida_depois.md:30-35`)

Dois ajustes de redação:

- O dia sem gravado deve conservar a identificação **sem apuração ainda**, conforme a S3, no caminho autorizado. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:11-13`)
- A frase inicial «Nada no botão nem no app» precisa refletir a exceção expressa para a página servida pelo sistema. (`x_7_contrato_batida_depois.md:6,33`)

A prova adicional de desaparecimento da marca quando a conta chega é consequência do item (2). (`x_1_aval.txt:5`, `x_7_contrato_batida_depois.md:76`)

### 10. Fidelidade de x_8 ao item (4)

A linha preserva a abertura da Resolver pela Central, os filtros, a volta, a condição do número, o acesso pela pessoa retida na Folha e a preservação do Raio-X da Folha. (`x_1_aval.txt:8-10`, `x_8_linha_do_backlog.md:1`)

Faltaram estes trechos do quadro Equipe:

| Trecho do aval | Situação em x_8 |
|---|---|
| «sem nascer um segundo Equipe em Atalhos» | Ausente. |
| «os ultimos 7 dias ao lado do dia» | Os sete dias estão presentes. Falta manter expressamente o dia ao lado. |
| «nas cores de hoje» | Ausente. |
| «o placar do Raio-X morre com ele» | Implícito na substituição do placar. Convém registrar literalmente. |
| «hoje o Historico pede gerir_usuarios e a Resolver pede ver_saude_sistema» | Ausente. Ficou somente a decisão futura das permissões. |

Referência dos cinco trechos: `x_1_aval.txt:11` e `x_8_linha_do_backlog.md:1`.

## NAO VERIFICADO

- Pessoa por id, dia, competência e resultado concreto da rajada de origem das 07:00. [nao verificado]
- Igualdade efetiva dos TXT, impacto financeiro após o dreno, tempos da sombra e atraso da fila. [nao verificado]
- Comportamento visual do aplicativo instalado e disponibilidade efetiva da versão 35. [nao verificado]
- Registro dos avais posteriores às 08:15 de 26/12, das duas paradas respondidas e da nova linha do BACKLOG na árvore viva. [nao verificado]
- Entrega efetiva do TXT da competência 12 e estado operacional das obras precedentes. [nao verificado]
- Exaustividade dos leitores fora dos caminhos de código identificados nesta conferência. [nao verificado]

O aval pode seguir para registro. A abertura do construtor continua condicionada ao caso de origem completo, ao dossiê e à conferência das dependências. (`CLAUDE.md:46-49,273-283`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`)

## 26/12 14:11 · sessao 2fbe8239d5b4 · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: verde | proximo: validar contrato da batida assincrona | onde: col707, 24/12 [nao verificado]

**CASO-DE-ORIGEM: col707, 24/12/2026, 07:00:07, 01/2027 -> a tela responde sem esperar a conta do mes; a conta chega pela fila com o mesmo numero de hoje; o TXT gerado nesse meio tempo ja traz a pessoa com o numero certo.** [nao verificado]

**Escolha:** col707 é a primeira entrada da rajada, com mensal aberto e somente o dia 24/12 lavrado pelo motor e pelo oráculo. A classificação como batida normal é [nao verificado]. (`sonda/anexos:8`)

**Reservas:**

- col953 — 24/12, 07:00:11, comp 01/2027. (`sonda/anexos:11`)
- col974 — 24/12, 07:00:20, comp 01/2027. (`sonda/anexos:16`)

Ambas atendem aos mesmos critérios observáveis.

**Rajada:** 27 batidas, 27 pessoas distintas. Coincide com as 27 informadas na medida de 26/12. (`sonda/anexos:3`) A medida independente é [nao verificado].

Referências numeradas a partir da linha `sonda_leitura` do dado raspado.

## 26/12 14:07 · sessao 139cf1d6e100 · TXT-RESCISAO-DOMINIO · sonda · origem=Code

RESUMO: verde | proximo: seguir análise da rescisão | onde: app/colaboradores/views.py:1642

1. **Trocas de empresa**, segundo a sonda:
   - Maio/2026: 1 troca.
   - Junho/2026: 2 trocas.
   - Total: 3 trocas, 2 pessoas distintas.
   - Desligados após a troca: 0.
   - Desligados na mesma competência: 0.

   A transferência registra a mudança de CNPJ em `app/colaboradores/views.py:1642-1652`. A edição direta do cadastro altera a empresa sem gravar esse histórico (`app/colaboradores/views.py:1555` e `:1584`). Quantas trocas ocorreram por essa via e quantas pessoas distintas trocaram em cada mês: [nao verificado].

2. **Não.** As sete empresas apresentam a mesma janela, de 21/12/2026 a 20/01/2027, segundo a sonda. O corte é configurável por empresa (`app/colaboradores/models.py:46`).

3. **Não.** A sonda retornou `marcas de paga fora []`. O registro é definido por empresa, mês e ano (`app/folha/models.py:77-81`).

Implementação da sonda `s.py`: [nao verificado].

## 26/12 14:05 · sessao 8085c6b2dc39 · GESTAO-DE-CAMPO-PAGINA-UNICA · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: decidir D1, conferir contas livres e aguardar a LISTA | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204

# 1. Mapa dos seis itens

## Item 1 — Uma página

| Já existe | Falta | Menor caminho |
|---|---|---|
| Página comum às três abas, barra de gestão e casca escolhida por `base_tpl`. | Abertura simultânea dos quadros, navegação interna e Histórico na gaveta. | Transformar `pagina` numa abertura dos quadros com interpretação compatível dos endereços antigos. `app/core/views_painel_campo.py:84-114` |
| Classes `hx-view-lg` e `hx-view-full`. | Usar a largura cheia. | Aproveitar a alteração da LISTA ou realizá-la nesta obra se aquela encerrar sem pouso. `app/static/css/hasner-ponto.css:291-293`, `app/docs/CORTES.md:2122` |
| Barra com duas pílulas e três atalhos. | Pílulas agindo na página e somente Histórico em Atalhos. | Adaptar `_quadros` e conservar o componente da barra. `app/core/views_painel_campo.py:34-45`, `app/templates/core/painel_campo.html:9` |

## Item 2 — Quadro Postos

| Já existe | Falta | Menor caminho |
|---|---|---|
| Todos os postos ativos, praça, dono e número de pessoas. | Empresa em todos os postos, equipe e turno. | Alimentar os quadros com `_com_equipe` e `gaveta_posto.equipes`. `app/core/views_supervisao_campo.py:25-35`, `app/core/views_painel_campo.py:66-74` |
| Praça recolhida, marcas individuais e coletivas, arrastar e botões. | Total de pessoas por praça, pílula Com gente e busca nos dois lados. | Ampliar os dados do molde e a partição existente em `desenhar`, `preencher` e `praca`. `app/templates/core/partials/_supervisores_script.html:17-54`, `:72-139` |
| Busca dos quadros sem acento por posto e praça. Busca da tabela por posto, supervisor e colaborador. | Reunir as duas capacidades sem misturar nomes de colaboradores diferentes. | Reutilizar os nomes carregados em lote e a normalização existente. `app/core/views_painel_campo.py:66-79`, `app/templates/core/partials/_supervisores_script.html:13`, `:38-39`, `app/core/tests/test_painel_campo_postos.py:70-72` |
| Evento de atualização após fechar a gaveta do posto. | Atualizar todos os números novos pela mesma releitura. | Conservar `postos:mudaram` e `reler`. `app/templates/core/partials/_supervisores_script.html:213-224`, `:367-369` |

## Item 3 — Só recebe posto quem tem conta válida

| Já existe | Falta | Menor caminho |
|---|---|---|
| `contas_de_gestao`, `contas_livres` e busca de colaboradores ativos. | + Supervisor, com conta escolhida antes da pessoa e gravação imediata da ligação. | Aproveitar a busca e a rota ligar existentes. `app/colaboradores/services/estrutura.py:310-348`, `app/core/views_supervisao_campo.py:72-104`, `:163-171` |
| Supervisor aparece quando possui posto ou ligação viva. | Motivo vermelho da conta inválida e condição de receber postos. | Enriquecer a leitura de `supervisores` mantendo a autoridade de `contas_de_gestao`. `app/core/views_supervisao_campo.py:38-53` |
| Escritores transacionais, conferência do dono visto e trilha. | Conferência da conta sob trava compartilhada na atribuição, retirada de conta e Desfazer. | Completar `estrutura.py` e a composição transacional da view. `app/colaboradores/services/estrutura.py:185-247`, `:325-374`, `app/core/views_supervisao_campo.py:201-210` |

## Item 4 — Excluir na linha

Já existe a confirmação da casa e a operação que transfere postos e desliga a conta numa transação. Falta o botão na linha, com destino vazio obrigatório, e retirar o Desfazer deste ato. O quadro inferior continua usando o destino escolhido. `app/templates/core/partials/_supervisores_script.html:246-259`, `app/core/views_supervisao_campo.py:174-210`.

## Item 5 — Conta

Hoje o `change` do seletor grava imediatamente. A escolha com as setas do teclado pode, portanto, produzir o POST. O menor caminho é o seletor com confirmação explícita da escolha, aproveitando a rota e os campos atuais. A frase sobre perfil e ligação cabe junto da coluna existente. `app/templates/core/partials/_supervisores_linha.html:7-11`, `app/templates/core/partials/_supervisores_script.html:290-295`.

## Item 6 — Histórico

`_historico`, `_dia_de`, a rota de detalhe, o PDF e a gaveta genérica já existem. Falta devolver a lista como parcial pela rota existente, conservar dia e busca na navegação interna e distinguir a origem do detalhe. `app/core/views_painel_campo.py:56-63`, `:116-170`, `app/templates/core/_drawer_generico.html:12-39`.

O seletor de dia do detalhe atualmente reabre a própria gaveta levando somente `dia`. Deve preservar também o contexto de retorno quando a abertura veio do Histórico. `app/templates/core/partials/_painel_campo_dia.html:5-9`.

# 2. Leitores e escritores

## PostoSupervisor

| Leitor ou escritor | Função |
|---|---|
| `app/colaboradores/services/estrutura.py:146-161` | `donos_dos_postos`, autoridade do dono visível. |
| `app/core/views_supervisao_campo.py:25-53` | Postos, cargas e supervisores da página. |
| `app/core/views_supervisao_campo.py:89-104` | Lista da gaveta e busca de pessoas, indiretamente. |
| `app/core/views_supervisao_campo.py:184-185` | Conferência de postos remanescentes no Excluir. |
| `app/colaboradores/views.py:718-722` | Dono exibido na gaveta do posto. |
| `app/escala/services/furos_diarios.py:140-144` | Ranking de furos por supervisor. |
| `app/colaboradores/mixins.py:221-225` | Leitura direta dos vínculos ativos para escopo de postos do perfil supervisor de posto. |
| `app/colaboradores/services/estrutura.py:214-225`, `:250-289` | Leitura durante a escrita, normalização dos vínculos e releitura final. |
| `app/core/atos_de_gestao.py:365-368`, `:422-425` | Interpretação da trilha para o Histórico. |
| `app/colaboradores/services/estrutura.py:281-284` | Escritor efetivo, `bulk_update` e `bulk_create`. |

A porta registrada é exclusivamente `estrutura.py`. Há ainda a cascata prevista nas FKs de `PostoSupervisor` caso se exclua fisicamente o posto ou colaborador. Chamador de produção dessa exclusão, no escopo desta obra, [nao verificado]. `app/core/portas.py:462`, `app/colaboradores/models.py:646-667`.

A LISTA também tem previsto o consumo de `donos_dos_postos` para a coluna Supervisor. A semântica desse leitor deve ser preservada para mostrar os donos antigos, inclusive os que perderam a conta. `app/docs/CORTES.md:2125`.

## LigacaoConta

| Leitor ou escritor | Função |
|---|---|
| `app/colaboradores/services/estrutura.py:319-322` | `ligacoes_vivas`, ligação sem `fim`. |
| `app/core/views_supervisao_campo.py:48-51` | Conta atual de cada supervisor. |
| `app/core/views_supervisao_campo.py:72-77` | Excluir as contas ocupadas das contas livres. |
| `app/core/views_supervisao_campo.py:189-190` | Conferência da conta ausente no Excluir. |
| `app/colaboradores/services/estrutura.py:351-362` | Conferência de unicidade do par. |
| `app/colaboradores/services/estrutura.py:367-374` | Leitura travada para desligamento. |
| `app/core/atos_de_gestao.py:590-596` | Contas que são ou já foram de gestão. |
| `app/core/atos_de_gestao.py:599-637` | Ligações vigentes durante o dia, para atribuir atos às pessoas. |
| `app/core/atos_de_gestao.py:641-653` | Última atividade dentro dos períodos ligados. |
| `app/core/atos_de_gestao.py:367-368`, `:425` | Interpretação dos atos de ligar e desligar. |
| `app/colaboradores/services/estrutura.py:325-348` | Criação da ligação. |
| `app/colaboradores/services/estrutura.py:364-374` | Encerramento da ligação mediante gravação do `fim`. |

As ligações históricas precisam continuar disponíveis ao Histórico, inclusive após desativação da conta. O modelo protege suas FKs e estabelece uma ligação viva por conta e por colaborador. `app/colaboradores/models.py:670-690`.

## Chamadores das funções a mudar

| Função | Chamadores de produção |
|---|---|
| `por_postos_supervisor` | `_por` e `_excluir`, este último quando há destino. `app/core/views_supervisao_campo.py:140-145`, `:180-182` |
| `tirar_posto_supervisor` | `_tirar` e `_excluir` sem destino. `app/core/views_supervisao_campo.py:147-151`, `:180-182` |
| `desfazer_supervisao` | `_desfazer`. `app/core/views_supervisao_campo.py:153-155` |
| `_executar_supervisao` | As três portas anteriores. `app/colaboradores/services/estrutura.py:164-182` |
| `ligar_conta` | `_ligar`. `app/core/views_supervisao_campo.py:163-171` |
| `desligar_conta` | `_desligar_a_vista`, chamada por `_ligar` e `_excluir`. `app/core/views_supervisao_campo.py:158-191` |
| `supervisores` | Página, lista da gaveta e busca de colaboradores. `app/core/views_painel_campo.py:93`, `app/core/views_supervisao_campo.py:89-104` |
| `postos_e_donos` | Os mesmos três leitores. `app/core/views_painel_campo.py:92`, `app/core/views_supervisao_campo.py:89-104` |
| `contas_livres` | A página. `app/core/views_painel_campo.py:98-100` |
| `quem_pode_ser` | A página e a rota de busca. `app/core/views_painel_campo.py:100`, `app/core/views_supervisao_campo.py:98-104` |
| `contas_de_gestao` | `contas_livres` e `ligar_conta`. `app/core/views_supervisao_campo.py:74-77`, `app/colaboradores/services/estrutura.py:334-335` |
| `gaveta_posto.equipes` | `_com_equipe` e `equipe_com_escala`. `app/core/views_painel_campo.py:66-74`, `app/colaboradores/services/gaveta_posto.py:39-48` |

As rotas de atribuição, retirada e Desfazer também são consumidas diretamente pelo script da gaveta do posto. A recusa tem de funcionar pelos dois pontos de entrada. `app/templates/colaboradores/partials/painel_posto.html:10-12`, `app/templates/core/partials/_supervisores_quadros.html:21-24`.

## Escritores que podem invalidar uma conta

Estes continuam podendo alterar a elegibilidade, produzindo o aviso vermelho previsto pelo aval.

| Estado | Escritor identificado |
|---|---|
| Ativação da conta | `alternar_ativo_de_sistema`. `app/core/credenciais.py:196-204` |
| Perfil e `is_staff` | `alterar_perfil`. `app/core/credenciais.py:126-145`, `app/colaboradores/views.py:1727-1737` |
| `is_superuser` | `alternar_super_admin`. `app/core/views_usuarios.py:70-88` |
| Grupos | `vincular_setor_usuario`. `app/core/views_usuarios.py:191-212` |
| Perfil inicial de nova conta de gestão | `_criar_usuario_sistema`. `app/core/views_usuarios.py:262-304` |
| Associação posterior de uma conta existente como login de colaborador | Censo completo desse escritor [nao verificado]. A condição lida é `colaborador__isnull=True`. `app/colaboradores/services/estrutura.py:310-316` |

# 3. Contratos de entrada dos números

| Número | Fonte | Unidade, universo e exclusões |
|---|---|---|
| Postos | `postos_e_donos` | Um por PK de posto ativo, incluindo posto vazio e sem supervisor. Exclui posto inativo. `app/core/views_supervisao_campo.py:25-35` |
| Pessoas | Anotação `Count` dos colaboradores do posto | Pessoa com cadastro ativo, pelo posto cadastral. Exclui afastados, férias, desligados e pessoas sem aquele posto cadastral. `app/core/views_supervisao_campo.py:26-27` |
| Equipe | `gaveta_posto.equipes` | Quantidade das pessoas ativas do posto cadastral. Mesmo universo de Pessoas. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/views_painel_campo.py:66-74` |
| Em turno agora | `turnos_abertos_de` | Pessoa da equipe cujo turno retornado é diferente de `None`, numa leitura temporal. Usa o juiz de turno existente. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/ponto/turnos.py:2359-2405` |
| Supervisores | `supervisores` | Pessoa distinta com ao menos um posto visível ou uma ligação viva. Inclui quem perdeu a validade da conta e quem possui conta sem posto. `app/core/views_supervisao_campo.py:38-53` |
| Sem supervisor | `donos_dos_postos` e página | Posto ativo sem dono reconhecido pelo leitor. Exclui da escolha do dono os colaboradores desligados. `app/colaboradores/services/estrutura.py:146-161`, `app/core/views_painel_campo.py:112-113` |
| Postos de um supervisor | `supervisores` | Quantidade de postos ativos cujo dono visível é aquela pessoa. `app/core/views_supervisao_campo.py:41-47` |
| Pessoas de um supervisor | `supervisores` | Soma da equipe dos postos visíveis desse dono. `app/core/views_supervisao_campo.py:41-47` |
| Com gente | Contrato novo apoiado na equipe existente | Postos com equipe maior que zero, independentemente de haver turno aberto. Pílula desligada na abertura. `app/core/views_painel_campo.py:66-74`; comportamento novo [nao verificado]. |
| Totais da praça | `praca` recebe a lista já repartida | Hoje conta postos. Deve também somar as pessoas dos postos daquele recorte. `app/templates/core/partials/_supervisores_script.html:72-107` |
| Atos do dia | `atos.dia_a_dia` e `_historico` | Número de atos reconhecidos da pessoa ou conta, dentro dos períodos de ligação. `app/core/atos_de_gestao.py:599-637`, `app/core/views_painel_campo.py:56-63` |
| Última atividade | `atos.ultima_atividade` | Último ato nos intervalos em que a conta esteve ligada à pessoa. `app/core/atos_de_gestao.py:641-653` |

### Onde os números podem discordar

- Atualmente a busca reduz os postos renderizados, mas os contadores dos lados usam as listas completas. Também ficam fora desse filtro os postos do supervisor escolhido. `app/templates/core/partials/_supervisores_script.html:38-51`.
- A barra conta todos os postos ativos sem dono, enquanto a lista pode estar recortada por busca, praça ou Com gente. Ao clicar na pílula da barra, o recorte precisa corresponder ao número prometido. `app/core/views_painel_campo.py:108-113`, `app/docs/LEIS-UI.md:12-21`.
- Hoje a soma de Sem supervisor, Com outro e postos do escolhido corresponde ao universo total. Exibir achados nos dois lados exige especial cuidado para que um posto do escolhido não seja contado ou marcado duas vezes. `app/templates/core/partials/_supervisores_script.html:17-25`, `:38-51`.
- Equipe e Pessoas usam o mesmo conceito, atualmente por consultas diferentes. Uma alteração concorrente de cadastro entre as consultas pode produzir fotografias diferentes. Derivá-los da mesma carga em lote na página única resolve essa diferença de fonte. `app/core/views_supervisao_campo.py:26-27`, `app/colaboradores/services/gaveta_posto.py:28-36`.
- A situação da conta não determina se o posto tem dono. Um supervisor com conta inválida continua contando como dono. `app/colaboradores/services/estrutura.py:146-161`.
- O escopo de acesso do perfil supervisor de posto consulta os vínculos ativos diretamente. Em dados antigos com dois vínculos ativos, pode divergir do dono único mostrado na página. `app/colaboradores/mixins.py:221-225`, `app/colaboradores/services/estrutura.py:146-161`.
- Uma pessoa pode ter posto cadastral diferente do posto da escala. A equipe permanece cadastral, e o turno é o reconhecido pelo juiz de turno. `app/colaboradores/services/gaveta_posto.py:28-48`.

### Dado de produção disponível

| Medição | Resultado |
|---|---:|
| Postos ativos registrados na entrega anterior | 216 — `app/docs/BACKLOG.md:3057` |
| Sem supervisor naquela entrega | 211 — `app/docs/BACKLOG.md:3057` |
| Com supervisor naquela entrega, por diferença | 5 — `app/docs/BACKLOG.md:3057` |
| Pessoas na medição anterior da gaveta | 553 — `app/docs/BACKLOG.md:3043` |
| Supervisores com posto sem conta | [nao verificado] |
| Contas livres por perfil | [nao verificado] |
| Postos com gente e pessoas em turno agora | [nao verificado] |
| Impacto atual em colaboradores e minutos | [nao verificado] |

A quantidade de contas livres deve sair da função real, excluindo ligações vivas. O anexo não contém o resultado dessa sonda. `app/core/views_supervisao_campo.py:72-77`.

# 4. A recusa do item 3

## Quatro causas

O juiz atual considera conta de gestão aquela que está ativa, satisfaz `is_admin_user` e não é login de colaborador. `app/colaboradores/services/estrutura.py:310-316`.

| Cadastro encontrado | Estado da linha e resposta esperada |
|---|---|
| Nenhuma ligação viva | Vermelho, Sem conta, seletor Escolha a conta. Recusar novos postos. `app/colaboradores/services/estrutura.py:319-322`; recusa nova [nao verificado]. |
| Ligação viva com conta desativada | Vermelho, Conta desativada. Permitir corrigir pela troca ou Excluir. `app/colaboradores/services/estrutura.py:310-316`; comportamento novo [nao verificado]. |
| Conta sem condição de gestão | Vermelho, Sem perfil de gestão. Recusar em conferência pelo juiz existente. `app/api/login_helpers.py:88-99`; comportamento novo [nao verificado]. |
| Conta vinculada ao login de colaborador | Vermelho, Conta usada como login de colaborador. Recusar recebimento. `app/colaboradores/services/estrutura.py:310-316`; comportamento novo [nao verificado]. |

A conferência deve usar a mesma autoridade na página, na lista da gaveta, no destino de Excluir e dentro do escritor. O texto do motivo deve sair dessa leitura comum. `app/docs/LEIS-UI.md:23-25`, `:77-80`.

A condição de gestão aceita `is_staff`, `is_superuser` ou os grupos reconhecidos em `is_admin_user`. O colaborador ainda precisa estar ativo para nova atribuição. `app/api/login_helpers.py:88-99`, `app/colaboradores/services/estrutura.py:218-220`.

## Ordem de trava

A proposta mínima a ser provada pelo construtor é:

1. Em atos sobre postos, travar todos os postos pedidos, em ordem crescente de PK e com o `no_key` atual. `app/colaboradores/services/estrutura.py:207-225`.
2. Ainda na mesma transação, travar as ligações necessárias em ordem determinística, exclusivamente suas linhas. No Excluir com transferência, incluir a ligação do excluído e a do destinatário antes de mover, evitando que dois Excluir cruzados adquiram essas travas em ordem inversa. `app/colaboradores/services/estrutura.py:367-374`, `app/core/views_supervisao_campo.py:174-191`; ordem nova [nao verificado].
3. Sob as travas, reler a ligação viva, o juiz da conta, os donos e a trilha pertinente. Se uma troca encerrou a ligação encontrada durante a espera, a conta nova precisa ser efetivamente relida e protegida ou a operação deve recusar para releitura. `app/colaboradores/services/estrutura.py:214-247`, `:325-374`; comportamento novo [nao verificado].
4. No desligamento definitivo da conta, travar a ligação antes de consultar os postos remanescentes. Fazer essa consulta sem adquirir posteriormente trava de posto. `app/colaboradores/services/estrutura.py:364-374`; guarda nova [nao verificado].
5. Manter a troca em uma transação externa, incluindo fechamento da antiga, criação da nova e trilha. `app/core/views_supervisao_campo.py:163-171`, `:201-210`.
6. Releitura final, gravação e trilha conservam a atomicidade existente. `app/colaboradores/services/estrutura.py:225-230`, `:281-303`.

A recusa precisa estar no escritor `desligar_conta`, com tratamento explícito da substituição atômica. Deixá-la somente na view conservaria uma chamada da porta capaz de desligar a conta sem conferir postos. `app/colaboradores/services/estrutura.py:364-374`, `app/core/portas.py:463`.

A ordem também precisa conservar o teste de ausência de impasse com feriado e a releitura contra desligamento do próprio colaborador. `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`, `:451-582`.

## Dois cliques juntos

Respostas exigidas na nova implementação, ainda sem prova de execução.

| Concorrência | Primeiro ato vence | Segundo ato |
|---|---|---|
| Dar posto × desligar conta | Dar posto grava | Desligamento recusa com orientação para trocar conta ou Excluir. |
| Desligar conta × dar posto | Desliga, quando ainda sem postos | A atribuição recusa por falta de ligação válida. |
| Trocar conta × dar posto | Troca válida termina | Atribuição lê e protege a ligação que passou a valer. | [nao verificado]
| Dar posto × trocar conta | Posto é atribuído | Troca válida continua permitida atomicamente. |
| Trocar conta com erro × dar posto | Troca sofre rollback | Atribuição pode prosseguir com a conta antiga válida. |

Fundamento atual das transações e ponto da extensão dos cinco casos: `app/colaboradores/services/estrutura.py:185-230`, `:325-374`, `app/core/views_supervisao_campo.py:163-1

[truncado em 20000 de 54141 caracteres]

## 26/12 14:05 · sessao eea16e0d0aae · TXT-RESCISAO-DOMINIO · censo · origem=Code

RESUMO: achado | perguntas de lei 4 | proximo: responder as perguntas da secao 10 e aguardar a parte A | onde: app/folha/services/competencia_paga.py:46

## 1. Mapa do contrato

| Seção | O que existe | O que falta |
|---|---|---|
| O que nasce | Gaveta individual, lista paginada, busca e histórico de PDFs. | Emissão de TXT individual e seleção de várias pessoas. `app/folha/urls.py:11-17` |
| Quem entra | Cadastro com data de demissão, código Domínio e juiz de desligamento efetivado. | Data de início do TXT por empresa, verificação da lavratura e apresentação dos motivos de recusa. `app/colaboradores/models.py:40-46`, `app/colaboradores/models.py:311-325`, `app/colaboradores/services/desligamento.py:27-54` |
| Quem saiu no mensal | Registro do arquivo, conteúdo, hash e classificação dos colaboradores. | Relação histórica entre arquivo e cadastro de cada pessoa participante. `app/folha/models.py:105-139`, `app/folha/export.py:830-859` |
| Trava por pessoa | K6 e K10 respondem por empresa e competência. | Consulta à participação individual em mensais de todas as empresas do tenant, com tratamento do passado desconhecido. `app/folha/export.py:670-709`, `app/folha/services/competencia_paga.py:30-63` |
| Competência anterior | O mensal exclui quem foi desligado até o fim da janela. Desligamento posterior ao fim permite participação no mensal anterior. | Aplicar a guarda individual e a data de início também nessa competência. `app/folha/export.py:54-60` |
| Fonte dos números | Leitura diária lavrada e leitura por janela livre existem. | Entregar essa fonte ao montador do TXT e comprovar cobertura do intervalo. `app/ponto/services/dia_pago.py:621-640`, `app/ponto/services/dia_pago.py:836-914` |
| HE sem decisão | Retrato de HE pendente, decisões vigentes e endereços da Gestão de HE. | Informativo na rescisão, fotografia dos minutos excluídos e indicação de correção necessária. `app/ponto/services/gestao_he.py:69-107`, `app/folha/portas_retencao.py:94-107` |
| Gerar novamente | Mensal registra cada geração. PDFs permitem recuperar o arquivo armazenado. | Repetição idempotente e cadeia de substituição por desligamento individual. `app/folha/models.py:204-219`, `app/folha/views_rescisao.py:105-111` |
| Guarda | `ExportacaoDominio` e `RegistroPDFAuditavel`. | As três tabelas estipuladas pelo contrato. `app/folha/models.py:105-139`, `app/folha/services/rescisao.py:54-60` |
| Permissão | `ver_folha`, `editar_folha` e universo de colaboradores visíveis. | Conferência de edição e visibilidade de cada integrante da emissão ou correção. `app/folha/views.py:128-132`, `app/folha/views_rescisao.py:50-58`, `app/colaboradores/mixins.py:238-264` |
| Emendas | Regra do mensal e exclusão da rescisão já escritas. | Remissões autorizadas e porta própria da rescisão. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/BACKLOG.md:1555`, `app/folha/export.py:54-60` |
| Vez e provas | Parte A aprovada no corte da etapa 2. | Construção posterior em duas fatias, conforme o contrato fornecido. `app/docs/CORTES.md:2193`, `x_1_contrato.md:93-94` |

**Diferença importante:** a gaveta atual limita os dias ao último dia encerrado. Além disso, quando o recorte coincide exatamente com uma competência, `folha_manda` ainda pode consultar `fechamento_lido`. O TXT de rescisão precisa ler diretamente as parcelas diárias lavradas, inclusive nesse caso. `app/relatorios/cartao_pela_celula.py:27-40`, `app/relatorios/cartao_pela_celula.py:330-379`

## 2. Censo dos leitores e escritores

### 2.1 ExportacaoDominio

**Escritores identificados**

| Operação | Autoridade | Chamador |
|---|---|---|
| Registrar mensal | `app/folha/models.py:204-219` | Tela em `app/folha/views.py:299-302` |
| Registrar mensal regenerado | Mesmo escritor | `app/folha/management/commands/regerar_txt_dominio.py:123-125` |
| Invalidar | `app/folha/models.py:174-201` | `app/folha/management/commands/regerar_txt_dominio.py:126-128` |

**Leitores identificados**

| Uso | Arquivo:linha |
|---|---|
| Vigência e acervo histórico | `app/folha/models.py:149-172`, `app/folha/models.py:222-263` |
| K6 e K10 | `app/folha/export.py:694-709`, `app/folha/services/competencia_paga.py:46-63` |
| Tela inicial, download e PDF | `app/folha/views.py:482-489`, `app/folha/views.py:569-580`, `app/folha/views.py:864-869` |
| Histórico da Gestão | `app/folha/services/exportacoes.py:3-24`, `app/folha/views_gestao.py:75-78` |
| Tradução do TXT e retidos | `app/folha/pdf_export.py:55-71`, `app/folha/retidos_pdf.py:4` |
| Consulta e comparação histórica | `app/folha/haiku_export.py:65-67`, `app/folha/haiku_export.py:98-100`, `app/folha/haiku_export.py:156-157` |
| Vigia do TXT | `app/folha/services/vigia_txt.py:201` |
| Tarefa do dia | `app/chamados/services/tarefa_do_dia.py:625-635` |
| Geração de células e medição de passivo | `app/ponto/management/commands/gerar_celulas.py:160-182`, `app/chamados/management/commands/medir_passivo_slot_celula.py:123-130` |
| Regeneração | `app/folha/management/commands/regerar_txt_dominio.py:75-86` |

A porta de HE também acessa a tabela de exportações para adquirir trava `SHARE`, inclusive quando ainda inexiste registro mensal. `app/ponto/portas/he.py:386-398`

### 2.2 Marca de competência paga fora

- Modelo com chave empresa, mês e ano e unicidade parcial da marca ativa. `app/folha/models.py:77-99`
- Escritores exclusivos `marcar` e `desfazer`, com motivo, autoria e trilha. `app/folha/services/competencia_paga.py:93-133`
- Interface administrativa chama esses escritores. Exclusão pela interface é vedada. `app/folha/admin.py:36-55`
- Leitor de negócio atual é K10. A própria tela administrativa consulta as marcas para apresentá-las. `app/folha/services/competencia_paga.py:46-63`, `app/folha/admin.py:13-21`

### 2.3 K6

A autoridade é `competencia_entregue`. Ele responde pela tripla empresa, mês e ano e descarta a entrega invalidada sem substituto. `app/core/juizes.py:345-353`, `app/folha/export.py:670-709`

Censo das chamadas diretas e das principais composições encontradas em código operacional:

| Área | Leitores |
|---|---|
| Folha | `app/folha/views.py:384`, `app/folha/export.py:732,769,1121`, `app/folha/services/competencia_paga.py:58`, `app/folha/services/ranking_he.py:89` |
| Fechamento e HE | `app/ponto/services/fechamento.py:1664,1770,2349,2446`, `app/ponto/services/gestao_he.py:479`, `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/portas/he.py:397` |
| Atos de ponto | `app/ponto/services/veredito_celula.py:292,586,661`, `app/ponto/services/justificativa.py:341`, `app/ponto/services/flip_batida.py:103`, `app/ponto/services/declarar_dia.py:116`, `app/ponto/services/par_relampago_na_lista.py:202,206`, `app/ponto/services/cartorio.py:1322,1431`, `app/ponto/services/esmeril_espelho.py:50`, `app/ponto/services/ponta_pequena.py:58` |
| Escala | `app/escala/folgas.py:304,460,863,957,1044`, `app/escala/services/cadastro_realidade.py:666`, `app/escala/services/previsto_cego.py:143` |
| Chamados | `app/chamados/services/vigia_fio.py:833,858,860`, `app/chamados/services/materializacao.py:885,1746`, `app/chamados/services/passivo_validado.py:144,443`, `app/chamados/services/tarefa_do_dia.py:635`, `app/chamados/services/foto_e4b.py:249,256`, `app/chamados/services/fio.py:1152,1749`, `app/chamados/services/fabrica_da_celula.py:233`, `app/chamados/services/disputa_emissao.py:1231,2150`, `app/chamados/models.py:416`, `app/chamados/reconciliador.py:943` |
| Comandos e medições | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93`, `app/ponto/management/commands/gerar_celulas.py:182,207,213`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:45`, `app/ponto/management/commands/lavrar_status_competencia.py:43`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:114`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:273,440,507`, `app/chamados/management/commands/medir_passivo_slot_celula.py:130`, `app/escala/management/commands/lavrar_foto_folgas.py:96` |

A expansão integral de todos os chamadores transitivos dos serviços intermediários permanece [nao verificado].

### 2.4 K10

- Autoridade `competencia_ja_paga`, com leitura em lote por `competencias_ja_pagas`. Quando coexistem as duas fontes, retorna `exportacao`. `app/folha/services/competencia_paga.py:23-63`
- Consumidores diretos encontrados em `app/chamados/juizes.py:2684-2704`, `app/chamados/services/cobranca_folha.py:47-78` e `app/ponto/services/fechamento.py:1917-1925`.

### 2.5 data_demissao

**Escritores:** agendamento grava a data, efetivação grava data e situação, reativação limpa a data. Todos usam as portas do cadastro. `app/colaboradores/services/desligamento.py:191-205`, `app/colaboradores/services/desligamento.py:224-230`, `app/colaboradores/services/desligamento.py:315-327`

**Leitores encontrados:**

- Cadastro, vínculos e agendamentos — `app/colaboradores/services/desligamento.py:62,108,161`, `app/colaboradores/services/vinculo.py:123-124`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-42`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:42-64`, `app/colaboradores/management/commands/tripwire_vinculo_orfao.py:57`.
- Escala e apuração — `app/escala/services/leitor_celula.py:39-52`, `app/escala/services/previsto_cego.py:170`, `app/ponto/services/fechamento.py:540-568`, `app/ponto/services/fechamento_lista.py:27-28`, `app/ponto/utils.py:167,197,200`.
- Folha e rescisão — `app/folha/export.py:54-60,984-989,1265-1266,1438-1439,1474`, `app/folha/services/rescisao.py:12-17,47-51`, `app/folha/views_rescisao.py:56,92`, `app/folha/services/ranking_he.py:217`, `app/folha/services/vigia_pausa.py:29`.

O desligamento agendado pode ter `data_demissao` preenchida e continuar ativo. A emissão própria deve conferir o desligamento efetivado pelo juiz existente. `app/colaboradores/services/desligamento.py:27-54,88-113`

### 2.6 codigo_dominio

**Escritores:** admissão e edição do cadastro, com validação numérica. Na edição, o valor anterior pode ser sobrescrito no mesmo cadastro. `app/colaboradores/views.py:1344-1345,1448-1454,1505-1506,1574-1584`

**Leitores encontrados:**

- Cadastro e pendências — `app/colaboradores/services/cadastro.py:50-60`, `app/api/views_mensageria.py:1297-1299`, `app/colaboradores/admin.py:62`.
- Classificação, montagem e homologação — `app/folha/export.py:843,959,991-1002,1127`.
- Prévia, retrato e apresentação — `app/folha/previa.py:99`, `app/folha/retrato_folha.py:92,96,254-255,306-308,405,450,877,1445`, `app/folha/views.py:444,678,764-774,829,853`.
- Conferência de arquivos — `app/folha/haiku_export.py:111-116`, `app/folha/services/vigia_txt.py:99-114`, `app/folha/pdf_export.py:147-148`, `app/folha/validacao_pdf.py:72`, `app/folha/retidos_pdf.py:103`.
- Holerite e relatórios — `app/holerite/matriz.py:90-91`, `app/holerite/motor.py:210`, `app/relatorios/views.py:1719,1726-1727`, `app/relatorios/views_pend.py:49-50`.

O campo admite repetição no banco. A relação histórica proposta identifica o cadastro pelo próprio PK. `app/colaboradores/models.py:311-324`

## 3. Contrato de entrada dos números da rescisão

### Fonte e recorte

A cadeia atual é:

`rescisao.posicao` → `_coletar_dados_espelho` → `espelho_do_colab` → `folha_manda` → `soma_do_periodo`. `app/folha/services/rescisao.py:91-106`, `app/relatorios/pdf_espelho.py:239-247`, `app/ponto/services/espelho.py:1372-1378`, `app/relatorios/cartao_pela_celula.py:330-338`

Para o TXT, a soma deve abranger do começo da competência até o dia do desligamento, inclusive, usando `DiaPago` de tipo `dia`, versão `motor`. O ajuste da competência fica excluído. `x_1_contrato.md:34-38`, `app/ponto/services/dia_pago.py:836-875`

### Parcelas emitidas

| Evento | Fonte lavrada e transformação | Unidade no TXT |
|---|---|---|
| HE 50% | `horas_extras_50`. Minutos dos períodos divididos por 60. | Horas centesimais. `app/ponto/services/dia_pago.py:191`, `app/folha/export.py:453` |
| HE 100% normal | `horas_extras_100` menos `horas_extras_100_feriado`. | Horas centesimais. `app/folha/export.py:437-439,454` |
| HE 100% feriado | `horas_extras_100_feriado`, incluindo a partição da folga em feriado e a regra de vigência do mensal. | Horas centesimais. `app/ponto/services/dia_pago.py:245-261`, `app/folha/export.py:388-397,455` |
| Folga trabalhada | `horas_folga_trabalhada`, relativa à folga com escala certa. | Horas centesimais. `app/ponto/services/dia_pago.py:237-244`, `app/folha/export.py:458` |
| Adicional noturno | `horas_noturnas`, proveniente dos minutos noturnos legais, inclusive os da folga. | Horas centesimais. `app/ponto/services/dia_pago.py:190,233-244`, `app/folha/export.py:459` |
| Intrajornada | `horas_intra_indenizada`, também presente na folga trabalhada quando devida. | Horas centesimais. `app/ponto/services/dia_pago.py:197,233-244`, `app/folha/export.py:460` |
| Atraso e saída antecipada | `horas_atraso` após crédito parcial, mais `horas_saida_antecipada`. Arredondar cada parcela como o mensal antes da soma. | Horas centesimais, rubrica 8069. `app/ponto/services/dia_pago.py:278-285`, `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-416,463-464` |
| Faltas | Ausências aprovadas dos tipos que descontam pelo catálogo, recortadas no intervalo. | Quantidade de dias, com registros 10 e 11. `app/folha/export.py:71-94,169-186,215-221` |

Exclusões e condições:

- HE noturna é subconjunto das horas extras e entra também na base do adicional noturno. A montagem evita emitir novamente esse subconjunto. `app/folha/export.py:440-455`
- Horas trabalhadas normais, saldo de banco, DSR, férias e abonos informativos não são eventos emitidos nessa montagem. Existe leitor de dias abonados 8932, mas o montador mensal atual utiliza eventos e o bloco de faltas. `app/folha/export.py:193-213,452-473,845-858`
- Cargo isento zera os eventos de horas pela função existente. `app/folha/export.py:430-436`
- Lacuna de batida permanece informativo. Falta requer decisão. `app/folha/export.py:169-182,1391-1404`
- Rubricas vêm do cadastro ativo da empresa, com prevalência sobre o cadastro global. Eventos de valor zero ou sem rubrica são pulados pelo montador atual. `app/folha/export.py:845-852,1156-1163`
- Código da pessoa vem do cadastro e código do sistema vem de `EmpresaIntegracao`. O layout é validado pela mesma função de hoje. `app/folha/export.py:23-44,266-308,843`

### Cobertura e arredondamento

**Achado técnico:** `soma_do_periodo` distingue falta de lavratura por competência, mas a presença de uma única linha diária pode satisfazer sua cobertura. Isso não comprova que todos os dias exigíveis da rescisão estão lavrados. `app/ponto/services/dia_pago.py:852-854,889-914`

O leitor `linhas_do_periodo` permite conferir os dias individualmente. A casa já distingue ausência de linha legítima, fora de vínculo ou folga, de ausência de evidência de trabalho devido. `app/ponto/services/dia_pago.py:424-475,917-940`

A ordem de arredondamento precisa ser compartilhada. `soma_da_competencia` arredonda campos separadamente. `soma_do_periodo` devolve a soma bruta. O teste deve demonstrar a igualdade da rubrica 8069 com o mensal usando a mesma função. `app/ponto/services/dia_pago.py:621-640,870-875`, `app/folha/export.py:400-416`

### Dado raspado

| Medida informada | Resultado |
|---|---:|
| Universo do ensaio lavrado | 363 |
| Com lavratura completa | 128 |
| Com linhas a pagar | 80 |
| Linhas validadas | 198 |
| Iguais ao recálculo | 124 de 128 |
| Sem lavratura suficiente | 235 |
| Barrados pela data de início entre esses 235 | 229 |
| Restantes sem lavratura suficiente | 6 |
| Pessoas com dia lavrado após a saída | 7 |

Fonte exclusiva dos números da tabela: `x_1_contrato.md:36,67-73`. Medição independente e dados individuais [nao verificado].

O anexo atribui as nove diferenças ao arredondamento e à mudança histórica da apuração da competência 10. A medição relatada indica que o arredondamento corrigido eliminou as diferenças das competências 11 e 12. `x_1_contrato.md:67-73`

## 4. Quem saiu no mensal

### Ponto da guarda

O ponto comum de gravação é `ExportacaoDominio.registrar`. A tela e o comando já chegam ali dentro da transação com a trava da empresa adquirida. `app/folha/models.py:204-219`, `app/folha/views.py:127-164,299-302`, `app/folha/management/commands/regerar_txt_dominio.py:65-67,123`

A fotografia deve ser colhida durante a montagem, conservando da mesma instância de colaborador:

- PK da pessoa.
- Código Domínio utilizado.
- Empresa utilizada na emissão.

`app/folha/export.py:830-858`, `x_1_contrato.md:17-21`

Há três universos no código:

| Universo | Fonte |
|---|---|
| Classificados como `entra` | `app/folha/export.py:830` |
| Aprovados pelo ato de gerar | `app/folha/views.py:233-249` |
| Participantes da montagem | `app/folha/export.py:832-858` |

A fotografia deve acompanhar a participação na montagem, incluindo quem passou pelo filtro existente `STATUS_NO_TXT` e produziu zero linhas. O contrato explicitamente inclui a pessoa sem eventos a pagar. `app/folha/export.py:801,832-858`, `x_1_contrato.md:77`

Um colaborador pode produzir linhas sem receber o carimbo de aprovação. Por isso `_apv` é uma fonte inadequada para guardar participação. `app/folha/views.py:214-249`

Também é preciso distinguir lista conhecida vazia de lista inexistente por uma indicação persistida de completude, pois a tabela de integrantes sozinha não expressa essa diferença. `x_1_contrato.md:28,86`

### Todos os caminhos que geram o mensal

| Caminho | Comportamento |
|---|---|
| POST `exportar/gerar/` | Calcula, valida, registra e devolve TXT. `app/folha/urls.py:24`, `app/folha/views.py:128-302` |
| `regerar_txt_dominio --aplicar` | Monta, valida, registra e invalida o anterior quando há substituição. `app/folha/management/commands/regerar_txt_dominio.py:90-128` |
| `regerar_txt_dominio` sem aplicar | Grava arquivos de comparação em disco, sem registrar emissão no banco. `app/folha/management/commands/regerar_txt_dominio.py:18-20,83-106,121` |
| Download histórico | Recupera conteúdo já armazenado. `app/folha/views.py:569-580` |
| Simulação | Monta linhas sem registrar emissão. `app/folha/management/commands/simular_folha.py:20,134` |

**Caso especial do comando:** quando o hash coincide, ele termina sem nova gravação **no banco**. Os arquivos de comparação já foram escritos antes dessa saída. `app/folha/management/commands/regerar_txt_dominio.py:103-125`

Minha proposta para o caso idêntico sem lista é registrar a nova emissão com seus mesmos bytes e hash e guardar a participação no ato. Assim, o registro antigo permanece historicamente desconhecido, inclusive para quem saiu entre as duas gerações. Igualdade de bytes não comprova igualdade de cadastros participantes. `app/folha/export.py:830-859`, `app/folha/models.py:204-219`, `x_1_contrato.md:28,85-86`

A forma canônica, a ordem das linhas e o SHA-256 continuam pelas funções existentes. A prova de igualdade antes e depois é futura [nao verificado]. `app/folha/export.py:536-581`

## 5. Troca de empresa

O banco conserva o mesmo PK quando o cadastro troca empresa ou código Domínio. A edição direta sobrescreve os valores. A transferência pela tela de postos também registra um evento histórico, incluindo observação textual da mudança de empresa. `app/colaboradores/views.py:1555-1584,1628-1652`

`HistoricoVinculo` guarda pessoa, posto, data, motivo, observação e autoria. Ele não possui campos estruturados de empresa anterior e código Domínio anterior. `app/colaboradores/models.py:548-588`

O fechamento mensal é identificado por colaborador, mês e ano. A seleção da empresa utiliza o cadastro atual. `app/ponto/models.py:490`, `app/folha/export.py:834-836`

### Marca externa

Hoje vale a marca da tripl

[truncado em 20000 de 39004 caracteres]

## 26/12 13:53 · sessao daf63175ed91 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 8 | proximo: devolver ao chat os leitores do gravado que decidem a emissao do TXT | onde: app/folha/export.py:1129

## DIVERGENCIA

**1. O caso de origem está incompleto.**

O aval diz «no pico das 07:00 uma pessoa bate» e exige no Pronto a reprodução desse caso na sombra. 

A regra viva exige literalmente `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`. Faltam a identificação anonimizada da pessoa, a data e a competência. O aval não dispensa esses elementos. (`CLAUDE.md:46-49`; `app/docs/CORTES.md:871`)

**2. A fonte do dinheiro diário durante a pendência.**

O contrato aprovado manda que o dia pendente mostre o número calculado na hora por `horas_do_dia`.

A L-095 estabelece que «todo leitor le; ninguem recalcula». O caminho citado permite a conta em memória quando falta a lavratura. Existindo `DiaPago`, inclusive com valor zero, ele prevalece. A dispensa dessa precedência para um dia já lavrado cuja conta esteja na fila precisa ser explicitada. (`app/docs/LEIS.md:115`; `app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:11-13`)

## OBSERVACAO

### 1. O caminho inteiro do TXT — condição de parada acionada

A premissa do aval é parcialmente verdadeira. `gerar_dominio_txt` chama o recálculo somente de leitura e entrega os mesmos objetos à classificação e à montagem do arquivo. Contudo, vários leitores decisórios consultam dados gravados. (`app/folha/views.py:204-211,261`)

| Leitor e sítio | Campo ou decisão | Fonte | Efeito enquanto a conta está na fila |
|---|---|---|---|
| Formulário e rota (`app/templates/folha/index.html:87`; `app/folha/urls.py:24`) | Empresa, mês, ano | POST | Define o escopo do clique. |
| `abrir_a_porta` → `estado_da_porta` (`app/folha/views.py:165`; `app/folha/porta_export.py:1377-1417,1458-1473`) | Liberação do TXT | Pedido e carimbo gravados em `MetricaSnapshot` | Pode impedir a geração inteira ou liberar pela medição anterior. |
| `gerar_dominio_txt` (`app/folha/views.py:179-197`) | Existência de fechamento aberto/aprovado | `FechamentoMensal` gravado | Sem nenhuma linha nesses estados, recusa todo o arquivo, mesmo havendo batidas apuráveis. |
| `recalcular_fechamento_mes` (`app/ponto/services/fechamento.py:758-814,885-886,1007-1011`) | Universo e apuração | Cadastro, batidas e fatos atuais | Produz os valores em memória nas competências abertas. |
| `_destacar_fechamento` (`app/ponto/services/fechamento.py:1198-1201,2261-2267`) | `status` e demais fatos do mensal | Linha gravada copiada; sem linha nasce `aberto` | O estado anterior acompanha o novo valor calculado. |
| `classificar_export` (`app/folha/export.py:903-912,978-1015`) | Rescisão, código Domínio, férias com batida | Cadastro, férias e batidas apuráveis | Conserva os motivos ordinários de exclusão. |
| `classificar_export` (`app/folha/export.py:1030-1097`) | Cadastro zero | Horas recalculadas, batidas e previsto | Pode excluir quando há batidas e o cadastro não descreve jornada. |
| `motivos_retencao_espelho` → `_dias_sem_decisao` (`app/folha/export.py:1098,1430-1495`) | Furo, veredito, protestos, ausência de célula | **`CelulaDia` gravada** | Pode reter pela situação lavrada do dia. |
| `_codigos_nao_homologados` (`app/folha/export.py:1104,1166-1189`) | Rubricas homologadas | Valores em memória, catálogo e faltas decididas | Pode excluir por rubrica fora do catálogo. |
| `classificar_export` (`app/folha/export.py:1121-1127`) | Matrículas já entregues | Conteúdo do TXT vigente | Preserva quem já estava no TXT quanto à retenção por HE. |
| `he_pendente_lavrado.ler` (`app/folha/export.py:1129-1149`; `app/ponto/services/he_pendente_lavrado.py:313-320`) | Dias e minutos de HE pendente | **Retrato gravado** e decisões vigentes | Pode incluir ou reter a pessoa por informação de HE anterior à batida. |
| `montar_linhas_export` (`app/folha/export.py:801,832-840`) | Estados admitidos no TXT | **`status` herdado do mensal gravado** | Uma pessoa classificada como `entra`, mas com estado `exportado`, fica fora da montagem. |
| `eventos_do_fechamento_da_competencia` (`app/folha/export.py:388-397,419-475,842-849`) | Quantidade das rubricas | Objeto recalculado e cadastro | Em competência aberta, utiliza os valores apurados no clique. |
| `datas_falta` (`app/folha/export.py:169-185,850-855`) | Datas e quantidade de faltas | Ausências decididas | Acrescenta os blocos de falta pela autoridade existente. |
| `montar_linha_10` → `ExportacaoDominio.registrar` (`app/folha/export.py:34-44`; `app/folha/views.py:277-299`; `app/folha/models.py:204-219`) | Linha definitiva e conteúdo do arquivo | Valores recebidos dos leitores anteriores | Grava o TXT produzido pelo conjunto de decisões. |

**Leitores que devem voltar ao chat pelos termos do próprio aval:**

- `folha.porta_export.estado_da_porta` — carimbo de conferência que libera o arquivo inteiro.
- `folha.views.gerar_dominio_txt` — guarda `fechamentos.exists()`.
- `folha.export.motivos_retencao_espelho` / `_dias_sem_decisao` — veredito e protestos lavrados.
- `ponto.services.he_pendente_lavrado.ler` — retrato da HE que determina retenção.
- `folha.export.montar_linhas_export` — filtro `STATUS_NO_TXT` sobre estado herdado do gravado.

A condição de parada está satisfeita independentemente das duas divergências de regra.

### 2. O que decide exclusivamente o carimbo de aprovado

O aval acerta o comportamento de `matriculas_entregues`, com uma ressalva: a preservação alcança o crivo específico de HE. A pessoa continua sujeita aos demais motivos de retenção. (`app/folha/export.py:1121-1127`)

O turno aberto segue este caminho:

| Leitor | Decisão |
|---|---|
| `gerar_dominio_txt` (`app/folha/views.py:209-211`) | Carrega `turnos_abertos` gravados. |
| `classificar_export` (`app/folha/export.py:950-960`) | Insere `turno_aberto` em `travas_aprovacao`. |
| `motivos_retencao_espelho` (`app/folha/export.py:1489-1495`) | Ignora a contagem de turnos abertos e inconsistências recebida. Consulta a célula. |
| `gerar_dominio_txt` (`app/folha/views.py:236-244`) | Exclui do carimbo quem tem trava, preservando a classificação do TXT. |

O precedente para `conta_pendente` é adequado quanto ao carimbo. A aprovação no clique seguinte depende de mensal existente, estado `aberto` e ausência das outras travas. Quem já estava aprovado também exige atenção, pois o filtro do carimbo só alcança abertos. (`app/folha/views.py:238-240`)

### 3. Medir a porta e aprovar

**Medição.** Inserir a pergunta única em todos estes pontos:

- Primeiro laço de `medir`, antes de incrementar o universo e produzir as testemunhas da pessoa. (`app/folha/porta_export.py:537-551`)
- Segundo laço, que mede pessoas com mensal ou lavratura mesmo fora do TXT. (`app/folha/porta_export.py:681-697`)
- Comando `cartao_x_txt_divergentes`, que possui universo próprio, abrange todas as empresas e chama `divergencia`, cujo lado TXT ainda lê o mensal gravado. (`app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68`; `app/relatorios/cartao_pela_celula.py:240-245`)
- Resultado e lavratura do carimbo, com quantidade explícita de pessoas ainda sem medição. (`app/folha/porta_export.py:738-804`)

Excluir somente no primeiro laço deixaria a pessoa reaparecer nos outros contadores. Depois das cinco falhas, o aval determina sua reinclusão na medição, embora continue pendente para aprovação. (`x_1_aval.txt:5`)

**Aprovação individual.** A pergunta entra na autoridade das `travas_aprovacao`, lida por `aprovar_colaborador`. Hoje turno aberto provoca recusa nominal antes de chamar o escritor. A única dispensa do modo selecionado é `conta_vazia`. (`app/ponto/views.py:36,1534-1543`)

**Aprovação em lote.** A mesma resposta entra em `classificar_export`, em `ORDEM_TRAVA`, nos grupos de pulados e nas respectivas mensagens. Hoje as pessoas com turno aberto são puladas, as aptas seguem e o período permanece sem tranca. (`app/ponto/views.py:43-55,1327-1357,1385-1399`)

Ambos os escritores precisam reconferir a pendência sob as travas do ato. Atualmente `aprovar_lote` executa `update` diretamente, e `aprovar` não consulta a fila financeira. (`app/ponto/services/fechamento.py:1646-1687`)

### 4. Cortes vivos encontrados por função e por obra

| Corte ou regra | Conferência |
|---|---|
| `LEITURA-LITERAL-DO-CARIMBO` | Confirma a exceção de conta vazia e a manutenção da trava de turno aberto. Compatível com o modelo escolhido. (`app/docs/CORTES.md:579`; `app/folha/export.py:876`) |
| `HE-RETEM-SO-O-COLAB-1712-1445` | A retenção específica por HE permanece vigente. O abandono do segundo motivo proposto pelo contrato está correto. (`app/docs/CORTES.md:857`; `app/docs/LEIS.md:117`) |
| O1 `COERENCIA-PORTAO` | O TXT recusa quando `pdf_x_espelho` ou `cartao_x_txt` divergem. A dispensa de medição durante a pendência é expressa no novo aval, devendo ficar restrita a esse estado. (`app/docs/BACKLOG.md:1448`) |
| `PORTA-MEDE-O-MES-QUE-FECHA-2212-0230` | Continua exigindo medição da competência anterior até a entrega e cartão × TXT uma vez por competência. (`app/docs/CORTES.md:1125-1130`) |
| `POUSO-REGRAVA-2212-1900` | A proposta anterior de retenção por divergência caiu. Regravação no pouso continua devida onde a conta mudar. (`app/docs/CORTES.md:1344-1348`) |
| `FOLHA-ESTRATIFICA-1712-1845` | Exige impacto por classe, pela função real. A porta do export continua como rede de proteção. (`app/docs/CORTES.md:867`) |
| `O-OUTBOX-CONTRATO-DE-ENTRADA` | Emissão pela porta única, no mesmo atomic do fato. Compatível com a proposta. (`app/docs/CORTES.md:680`) |

A ordem nova é expressa como corte. A dependência com a unificação do dia da batida continua precisando ser examinada no brief, pois a obra consome os dias julgados para escolher as competências. (`CLAUDE.md:273-275`; `app/docs/BACKLOG.md:1946`; `app/ponto/registro_batida.py:274-283`)

### 5. Trava JUIZ-NOVO

**A frase tem a forma literal exigida:** `corte Ronald: juiz conta_pendente nasce`.

O selo procura exatamente essa frase em `app/docs/CORTES.md` para a função declarada em `core/juizes.py`. O anexo fornece a autorização, mas ela ainda precisa estar registrada no arquivo que o selo consulta. (`CLAUDE.md:74-76`; `bin/tests/test_juiz_novo_tem_corte.sh:27-44`)

A busca por `conta_pendente` na cópia não encontrou ocorrência. A pergunta nova é distinta das três travas existentes de aprovação. (`app/core/juizes.py:331-340`; `app/folha/export.py:950-960`)

A ressalva de `x_4` sobre a proibição de o Codex construtor tocar `ponto/portas/celula.py` está desatualizada. A skill viva permite expressamente esse caminho. (`.claude/skills/codex-e-agentes/SKILL.md:36-42`)

### 6. Chave por empresa

**Existe caminho sem migration.** `ParametroSistema` já comporta chave e valor por empresa, com unicidade do par, e existe precedente de switch operacional desligado quando falta o registro. (`app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`)

Se a escolha for acrescentar um campo booleano diretamente em `Empresa`, será necessária a migration expressamente admitida no aval. (`app/colaboradores/models.py:40-46,54-57`)

O cadastro pela UI permanece obrigatório. A tela atual de parâmetros é somente leitura. A porta de cadastro de empresa já delega ao escritor `atualizar_empresa`. (`app/docs/LEIS.md:64`; `app/core/views_config.py:483-497`; `app/colaboradores/views.py:630-635`; `app/colaboradores/services/estrutura.py:20-24`)

Leitores atuais do cadastro da empresa no caminho da batida:

- Ambas as cascas da API entregam o colaborador e a origem `app` ao chokepoint. (`app/api/views.py:667`; `app/api/views_core.py:656`)
- A apuração usa o corte cadastrado pela empresa. (`app/ponto/services/fechamento.py:875`; `app/ponto/janelas.py:48-75`)
- O mensal por evento relê colaborador e empresa sob trava. (`app/ponto/services/fechamento.py:2457-2475`)
- O consumidor relê a empresa para determinar a competência do pedido. (`app/chamados/reconciliador.py:1753-1758`)

O alcance exato da chave precisa distinguir o registro vindo do app dos atos posteriores de correção e retransmissão. (`app/ponto/registro_batida.py:171-235,337-397`)

### 7. Percurso da batida com a chave ligada

| Caminho | Dono da conta e condição necessária |
|---|---|
| Normal | O pedido deve ficar durável junto da batida. Hoje o registro grava primeiro e agenda posteriormente. (`app/ponto/registro_batida.py:229-236,274-283`) |
| Erro ao inserir pedido | O savepoint deve preservar a batida e permitir a conta síncrona. Se esta também falhar, o caminho atual apenas registra aviso. Existe risco de conta sem pedido durável. (`app/ponto/registro_batida.py:251-259`; `app/ponto/services/fechamento.py:2420-2433`) |
| Dia sem célula | `EventoCelula` exige `celula_id`. Outra célula da competência permite emitir sem migration. Sem representante, resta o caminho síncrono, sujeito ao risco anterior. (`app/escala/models.py:2020-2028`; `app/ponto/portas/celula.py:1748-1768`) |
| Batida retirada antes do consumo | A retratação agenda recálculo e retira a marca do universo apurável. O pedido anterior deve recalcular pelos fatos vivos existentes no consumo. (`app/ponto/registro_batida.py:399-408`; `app/ponto/turnos.py:2997`; `app/chamados/reconciliador.py:1753-1765`) |
| Competência guardada | O escritor veta a lavra. O consumidor pode baixar o pedido por veto definitivo `competencia_entregue`, com trilha da guarda. (`app/ponto/services/fechamento.py:1608-1625,1951-1963`; `app/chamados/reconciliador.py:1760-1765`) |
| Cinco falhas | O evento permanece gravado, mas sai da fila viva. O vigia alarma os mortos. A conta continua sem atendimento automático até existir uma recuperação. (`app/chamados/reconciliador.py:1580-1599,1724-1742`; `app/chamados/management/commands/reconciliar_chamados.py:116-143`) |

Há ainda três condições financeiras importantes:

- A baixa deve significar lavra completa. Hoje `processados` pode aumentar mesmo com recusa do motor diário, e o consumidor usa esse número para baixar. (`app/ponto/services/fechamento.py:1572-1578`; `app/chamados/reconciliador.py:1757-1765`)
- O pedido deve conservar a empresa e a competência originais. Atualmente o consumidor as determina pelo cadastro relido e pela data do evento. (`app/chamados/reconciliador.py:1753-1758`)
- Usar uma célula representante também acorda os consumidores de chamados e HE daquele dia. Esses efeitos precisam ser considerados na prova de equivalência. (`app/chamados/reconciliador.py:1700-1718`; `app/ponto/services/ponta_pequena.py:110-119`)

### 8. Rito, Proibido, Pronto e números

- **Mão única, RED, verificador, inteira, mutantes e opus final:** compatíveis. Permanecem exigidos o dossiê e o censo dos leitores e escritores. (`CLAUDE.md:163-180`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`; `.claude/skills/cura-e-selos/SKILL.md:31-53`)
- **Duas fatias, duas voltas cada, encerramento sem LACO:** teto escrito e dispensa expressa no aval. (`CLAUDE.md:277-283`)
- **Proibido motor, segunda função mensal, tocar competência guardada e barrar batida:** compatível com as regras vivas. A promessa de nenhuma nova barreira por causa da fila precisa preservar as recusas anteriores da API e a deduplicação existentes. (`CLAUDE.md:123-134`; `app/api/views_core.py:400-412`; `app/ponto/registro_batida.py:189-225`)
- **Pronto por igualdade:** é prova adequada de regressão de uma mudança de execução. Os casos pela regra e as propriedades fixas continuam obrigatórios. (`app/docs/LEIS.md:138,159`)
- **Escopo:** o consumidor, o vigia e o cadastro exigem sítios também em `chamados/`, `colaboradores/` e possivelmente `api/` e `core/`. O brief precisa declarar esses caminhos. (`app/chamados/reconciliador.py:1654`; `app/colaboradores/views.py:597`; `app/core/models.py:187`)
- **Alarme:** o consumidor existente tem cadência de um minuto, teto de 45 segundos, lote de até 500 e cinco tentativas. O vigia de 15 minutos já conta mortos, mas a idade ainda é informação e não alarme por dez minutos. (`app/config/crons.py:429-430`; `app/chamados/reconciliador.py:1542-1544,1654,1738`; `app/chamados/management/commands/reconciliar_chamados.py:128-143`)

## NAO VERIFICADO

- Impacto de **0 colaboradores e 0 minutos** após o dreno, igualdade das rodadas e igualdade do TXT linha a linha. [nao verificado]
- P95 de **11 s contra 5 s**, espera de 77 s, estimativa de 20 s, 14 pedidos em sete dias, máximo de 30 s, e as 3 batidas sem célula entre 5.645. Constam dos anexos, sem resultados primários disponíveis. [nao verificado]
- O registro histórico de 643 fotos perdidas, 223 colaboradores afetados, 99% sem foto acima de 30 s e 234–258 consultas por batida consta do BACKLOG. Sua reprodução em produção está [nao verificado]. (`app/docs/BACKLOG.md:826`)
- Compatibilidade da apresentação provisória dos números com o aplicativo instalado. [nao verificado]
- Registro dos cortes `TRES-RESPOSTAS-2612-1245` e `BATIDA-RESPONDE-ANTES-2612-1355` na documentação posterior à cópia, entrega efetiva do TXT da competência 12 e situação operacional das obras precedentes. [nao verificado]
- Identidade do hash pelo Git, pois a cópia não contém o repositório Git. [nao verificado]

**Encaminhamento:** voltar ao chat antes do construtor, conforme a condição expressa do aval. O leitor determinante é `he_pendente_lavrado.ler`, acompanhado dos outros quatro sítios decisórios identificados acima. (`app/folha/export.py:1129`)

## 26/12 13:53 · sessao 1a61b98dddc1 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: emendar o texto da gaveta e seguir os itens liberados | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:199

## DIVERGENCIA

**D1. O Proibido manda apresentar uma causa que pode ser falsa.**

Trecho do aval: “trocar o texto que chama de nao ativo o supervisor fora da lista, para dizer que ele esta sem conta.”

Regra viva: “Tela e acao consultam a MESMA funcao” e o texto de ajuda “sai do MESMO mapa que o juiz usa”. `app/docs/LEIS-UI.md:23-25`, `app/docs/LEIS-UI.md:77-80`.

O supervisor pode estar afastado, possuir uma conta de gestão válida e continuar dono de postos. A lista da gaveta exclui colaboradores inativos, enquanto a ligação da conta continua existindo. Portanto, ausência na lista não significa ausência de conta. `app/core/views_supervisao_campo.py:89-95`, `app/colaboradores/services/estrutura.py:146-161`, `app/colaboradores/services/estrutura.py:319-322`.

O próprio item (3) distingue conta inexistente, desativada, sem perfil de gestão e vinculada ao login de colaborador. A troca literal da frase na gaveta perderia essas distinções. `app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204`.

**Emenda necessária:** permitir que a gaveta informe a causa real da indisponibilidade, pela mesma autoridade utilizada no quadro Supervisores.

## OBSERVACAO

### O1. Entrada, ordem e cortes anteriores

- A exceção escrita à pergunta (2) da ENTRADA-DE-OBRA é compatível com o rito adotado anteriormente para produto novo. As perguntas (1), (3), (4) e (5) continuam devidas. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1770`.
- A ordem proposta cabe antes da parte A da Folha. A prioridade da LISTA, da primeira fatia de velocidade e da primeira fatia do Haiku consta do corte anterior. A nova obra deve respeitar as demais precedências, conforme determina seu próprio texto. `app/docs/CORTES.md:2193`, `app/docs/BACKLOG.md:3056`.
- Há um corte posterior ao aval da LISTA, QUATRO-RESPOSTAS-2612-0620, que resolve sua conferência e separa a primeira fatia da velocidade. Deve ser considerado na entrega da dependência. `app/docs/CORTES.md:2150-2156`.
- SUPERVISORES-UMA-LINHA-2612-0020 está registrado e sua mudança aparece no código. É preciso preservar `modo_app`, inclusive quando o endereço recebido não contém `app=1`. `app/docs/PROMPTS.md:4408`, `app/core/views_supervisao_campo.py:58-61`.

Não encontrei outro corte contrário ao desenho da página única dentre os resultados relativos à obra e às funções citadas. Os contratos anteriores de escritor único, trilha, gaveta compartilhada, atomicidade e releitura do dono permanecem aplicáveis. `app/docs/CORTES.md:1636`, `app/docs/CORTES.md:1729`, `app/docs/CORTES.md:1908-1916`, `app/docs/CORTES.md:1984-1991`.

### O2. Impacto declarado

Os 216 postos estão documentados no endereço citado pelo aval. O mesmo registro informa 211 sem supervisor. A contagem anterior de 553 pessoas consta da entrega da gaveta. `app/docs/BACKLOG.md:3057`, `app/docs/BACKLOG.md:3043`.

A expressão “so tela” descreve apenas parte do trabalho. O item (3) altera a aceitação de gravações de supervisão e de ligações de conta. O dossiê precisa tratar esse comportamento como alteração de negócio concorrente. `app/colaboradores/services/estrutura.py:164-230`, `app/colaboradores/services/estrutura.py:325-374`, `CLAUDE.md:175-178`.

### O3. Item (1) — página única e endereços antigos

A cópia ainda possui `hx-view-lg`. A classe `hx-view-full` já existe e é utilizada pela Central. `app/templates/core/painel_campo.html:6`, `app/templates/chamados/painel_gestao.html:7`, `app/static/css/hasner-ponto.css:291-293`.

Censo dos endereços:

| Origem | Endereço ou comportamento | Referência |
|---|---|---|
| Pílula Supervisores | `aba=supervisores` | `app/core/views_painel_campo.py:38` |
| Pílula Postos sem supervisor | `aba=postos&estado=sem` | `app/core/views_painel_campo.py:39-40` |
| Atalhos das três abas | `aba={chave}`, inclusive histórico | `app/core/views_painel_campo.py:42-44` |
| Formulário da tela | `aba`, `dia`, `praca`, `estado`, `q` | `app/templates/core/painel_campo.html:14-34` |
| Link Sem supervisor | `aba=supervisores&posto=...`, com casca | `app/templates/core/painel_campo.html:61` |
| Configurações | `aba=supervisores` | `app/templates/core/config/hub.html:15` |
| Endereço antigo de supervisão | Redireciona para `aba=supervisores`, preservando a casca | `app/core/views_supervisao_campo.py:58-61` |
| Consulta situacional | Entrada sem aba, com `next=/` | `app/colaboradores/views.py:2800` |

A interpretação dos parâmetros deve acontecer na entrada da página única. Hoje `posto` alimenta a busca dos quadros, enquanto `q`, `praca` e `estado` alimentam a tabela de Postos. No Histórico, `q` filtra nomes. `app/core/views_painel_campo.py:88-112`.

A tela própria do celular continua sendo outro endereço, `/webview/gestao-campo/`. `app/core/urls.py:25`.

### O4. Item (2) — números, busca e recortes

| Afirmação do aval | Conferência |
|---|---|
| Todos os postos ativos entram nos quadros | Confirmada. `app/core/views_supervisao_campo.py:25-35` |
| Os quadros já mostram quantidade de pessoas | Confirmada. `app/templates/core/partials/_supervisores_quadros.html:66` |
| Empresa aparece apenas na tabela | Parcial. O quadro já mostra empresa quando há nomes de postos repetidos. `app/core/views_supervisao_campo.py:30-35` |
| Equipe e Em turno agora vêm da tabela | Confirmada. `app/core/views_painel_campo.py:66-74`, `app/templates/core/painel_campo.html:59-63` |
| Praças chegam fechadas | Confirmada. `app/templates/core/partials/_supervisores_script.html:7`, `:98-117` |
| Busca atual dos quadros ignora acento | Confirmada, atualmente para posto e praça. `app/templates/core/partials/_supervisores_script.html:13`, `:38-39` |

A fonte de equipe e turno é `gaveta_posto.equipes`, que consulta ativos pelo posto cadastral e chama `turnos_abertos_de` em lote. Deve alimentar os quadros, preservando os testes de paridade da tabela e da gaveta. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/tests/test_painel_campo_postos.py:46`.

A busca deve conservar a propriedade de não juntar nomes de pessoas diferentes como se fossem um único achado. `app/core/tests/test_painel_campo_postos.py:70-72`.

Com gente, os lados, as praças e as marcações precisam compartilhar o mesmo universo visível. A pílula da barra também deve conservar o universo que promete alcançar. `app/docs/LEIS-UI.md:12-21`, `app/templates/core/partials/_supervisores_script.html:38-45`, `:121-139`.

### O5. Item (3) — contas e elegibilidade

O juiz indicado existe. `contas_de_gestao()` exige conta ativa, reconhecida por `is_admin_user`, sem login de colaborador associado. `app/colaboradores/services/estrutura.py:310-316`.

Seu significado é mais amplo que um perfil cadastral específico. `is_admin_user` aceita `is_staff`, `is_superuser` ou participação nos grupos de gestão reconhecidos. Esse é o predicado que o aval manda conservar. `app/api/login_helpers.py:88-99`.

A lista de contas livres já exclui ligações vivas, mas devolve somente identificador e nome. Será necessário apresentar a informação de perfil pela leitura do cadastro existente. Os perfis de criação e a condição atual do usuário têm representações diferentes. `app/core/views_supervisao_campo.py:72-77`, `app/core/views_usuarios.py:35-61`, `:139-144`.

A busca existente exclui quem já é supervisor. Pode servir ao novo botão, mantendo a escolha de conta diretamente na linha dos supervisores antigos sem conta. `app/core/views_supervisao_campo.py:80-84`, `app/templates/core/partials/_supervisores_linha.html:7-10`.

### O6. Item (3) — censo dos escritores

| Estado | Escritor atual | Trava atual |
|---|---|---|
| Atribuição de posto | `por_postos_supervisor` → `_executar_supervisao` → `_gravar_supervisao` | Postos em ordem crescente de PK, `no_key=True`. `app/colaboradores/services/estrutura.py:164-166`, `:207-225`, `:281-284` |
| Retirada de posto | `tirar_posto_supervisor` → mesmo escritor | Mesma trava dos postos. `app/colaboradores/services/estrutura.py:169-171`, `:207-225` |
| Desfazer | `desfazer_supervisao` → mesmo escritor | Mesma trava, conferência da última trilha e do dono. `app/colaboradores/services/estrutura.py:174-182`, `:233-247` |
| Ligar conta | `ligar_conta` | Transação e restrições de unicidade. Não trava previamente a ligação. `app/colaboradores/services/estrutura.py:325-348`, `app/colaboradores/models.py:684-690` |
| Desligar conta | `desligar_conta` | Trava a própria linha de `LigacaoConta` antes de gravar `fim`. `app/colaboradores/services/estrutura.py:364-374` |
| Perfil de colaborador | `credenciais.alterar_perfil`, chamado pela tela de cadastro | Grava perfil e `User.is_staff`, sem trava compartilhada com a supervisão. `app/colaboradores/views.py:1727-1737`, `app/core/credenciais.py:126-141` |
| Superusuário | `alternar_super_admin` | Grava `is_superuser`. `app/core/views_usuarios.py:70-88` |
| Grupos de usuário | `vincular_setor_usuario` | Adiciona ou remove grupos. `app/core/views_usuarios.py:191-212` |
| Ativação da conta de sistema | `ficha_usuario_acao` → `alternar_ativo_de_sistema` | Grava `is_active`. `app/core/views_usuarios.py:347-352`, `app/core/credenciais.py:199-204` |

O registro de escritores atribui `PostoSupervisor` e `LigacaoConta` exclusivamente a `estrutura.py`. Há também atribuição por fora de `por_postos_supervisor`: o Desfazer restaura donos diretamente pelo executor comum. `app/core/portas.py:462-463`, `app/colaboradores/services/estrutura.py:174-182`, `:215-225`.

Os leitores externos identificados do dono são a gaveta do posto, o ranking de furos e o escopo de postos do supervisor. A validação de novas atribuições deve permanecer no escritor, conservando esses leitores. `app/colaboradores/views.py:718`, `app/escala/services/furos_diarios.py:140-144`, `app/colaboradores/mixins.py:221-225`.

### O7. Item (3) — a recusa cabe nas portas existentes

A implementação é viável, condicionada à seguinte ordem de trava:

1. Nas operações sobre postos, manter a trava ordenada dos postos, depois adquirir as ligações necessárias em ordem determinística. Conferir a elegibilidade após a aquisição. `app/colaboradores/services/estrutura.py:207-225`.
2. No desligamento simples, adquirir a mesma ligação antes de conferir se ainda existem postos. A conferência dos postos pode ser uma leitura, evitando adquirir a trava dos postos em ordem inversa. `app/colaboradores/services/estrutura.py:364-374`.
3. Na troca de conta, preservar a transação externa que engloba desligar a antiga e ligar a nova. A recusa precisa distinguir retirada definitiva de substituição válida, inclusive quando a nova ligação falhar. `app/core/views_supervisao_campo.py:163-171`, `:201-210`.
4. No Excluir, a conferência final de postos remanescentes precisa ocorrer com a ligação protegida. Hoje ela ocorre antes de `_desligar_a_vista`. Isso importa inclusive quando a tela mostrava zero postos. `app/core/views_supervisao_campo.py:174-191`.
5. No Desfazer, validar todos os destinos anteriores antes da escrita. Hoje a recusa examina a situação de desligamento, sem verificar conta válida. `app/colaboradores/services/estrutura.py:233-247`.

É especialmente importante conservar a prevenção de impasse com a gravação de feriado do posto. Existe teste concorrente específico dessa ordem de trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`.

A prova deverá usar duas conexões, em ambas as ordens de chegada, incluindo atribuição contra retirada de conta, troca, Excluir e Desfazer. A existência das transações atuais permite esse desenho, mas o comportamento concorrente novo ainda exige prova. `CLAUDE.md:175-178`, `app/colaboradores/tests/test_porta_posto_supervisor.py:394`, `app/colaboradores/tests/test_ligacao_conta.py:202`.

### O8. Itens (4) e (5) — Excluir e conta

O aval descreve corretamente o comportamento atual:

- Excluir usa o destino escolhido no quadro inferior, a confirmação da casa e a rota `supervisao_campo_desligar`. `app/templates/core/partials/_supervisores_script.html:246-259`.
- A operação devolve um identificador de ato, que a interface oferece para Desfazer. `app/core/views_supervisao_campo.py:174-191`, `app/templates/core/partials/_supervisores_script.html:156-164`, `:188-207`.
- A seleção de conta grava no evento `change`. Isso explica o comportamento das setas do teclado. O saldo também registra o defeito. `app/templates/core/partials/_supervisores_script.html:290-295`, `app/docs/BACKLOG.md:3059`.

O Excluir na linha deve enviar sempre destino vazio. O Excluir do quadro inferior preserva o destino escolhido. Ambos podem continuar usando a mesma função e transação. `app/core/views_supervisao_campo.py:174-191`.

### O9. Item (6) — Histórico

A lista atual já possui um leitor separado, `_historico(dia)`, baseado em `atos.dia_a_dia`. O detalhe e o PDF compartilham `_dia_de`. Essas três funções continuam necessárias. `app/core/views_painel_campo.py:56-63`, `:116-146`, `:151-170`.

A gaveta da casa aceita uma URL e substitui seu conteúdo. O histórico pode aproveitar a rota de página existente em uma resposta parcial, enquanto o detalhe permanece na rota atual. `app/templates/core/_drawer_generico.html:12-39`, `app/core/urls.py:45-47`.

A data escolhida e a origem da abertura precisam acompanhar o detalhe: hoje trocar o dia chama novamente `abrirDrawer`, levando somente a data. `app/templates/core/partials/_painel_campo_dia.html:5-9`.

### O10. O que sai pela L-111

| Componente | Destino |
|---|---|
| `_ABAS`, `_ICONES` e desvio por aba | Retirar a estrutura de abas. Preservar a interpretação dos endereços antigos. `app/core/views_painel_campo.py:21-22`, `:34-45`, `:88-107` |
| Tabela antiga de Postos | Retirar o molde. Reutilizar `_com_equipe` e a leitura de busca na página única. `app/templates/core/painel_campo.html:46-64`, `app/core/views_painel_campo.py:66-79` |
| Ramo especial de atualização da tabela antiga | Retirar `data-tabela-postos="refaz"` e a correspondente condição do script. A atualização da página de Postos do cadastro permanece necessária. `app/templates/core/painel_campo.html:53`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:239-263`, `app/templates/colaboradores/partials/_postos_tabela.html:12` |
| Quadro Colaboradores | Retirar a seção, inclusão provisória, estado `novos`, `linhaNova`, `incluir`, `sair` e os ramos de arrastar pessoas. `app/templates/core/partials/_supervisores_quadros.html:26-30`, `:68`, `app/templates/core/partials/_supervisores_script.html:27-37`, `:56-70`, `:148-152`, `:262-281`, `:312-330` |
| Busca de colaboradores | Reaproveitar a rota `supervisao_campo_busca`, sua busca e o partial para a escolha de colaborador da conta. `app/core/urls.py:49`, `app/core/views_supervisao_campo.py:80-104` |
| Histórico como tabela principal | Transportar seu conteúdo para a gaveta. Conservar os leitores e o botão PDF. `app/templates/core/painel_campo.html:65-75`, `app/core/views_painel_campo.py:56-63`, `:151-170` |
| Desfazer do Excluir | Retirar a oferta específica. A rota, o escritor e os botões de Desfazer continuam com chamadores nos quadros e na gaveta do posto. `app/core/urls.py:55-56`, `app/templates/core/partials/_supervisores_script.html:288`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:282-283` |

A L-111 exige retirar também os testes exclusivos de caminhos que perderem todos os chamadores de produção. `app/docs/LEIS.md:139`.

### O11. Testes para retirada ou adaptação [nao verificado]

A lista inicial dos testes atingidos é: [nao verificado]

- `app/core/tests/test_supervisao_campo.py:133-176` — quadro Colaboradores, busca, entrada antiga e empresa.
- `app/core/tests/test_supervisao_campo.py:282` — Excluir seguido de Desfazer.
- `app/core/tests/test_smoke_supervisao_campo.py:384-420` — caminhos de inclusão, arrastar, troca e Excluir.
- `app/core/tests/test_smoke_supervisao_campo.py:483-515` — inatividade, inclusão e devolução de pessoas.
- `app/core/tests/test_painel_campo_postos.py:32-119` — provas da tabela substituída, números, busca, permissões e gaveta.
- `app/core/tests/test_painel_campo.py:628-647` — filtros de Postos e Histórico.
- `app/core/tests/test_smoke_painel_campo.py:78-103` — Histórico nas duas cascas.
- `app/core/tests/test_smoke_gaveta_do_posto.py:222-273` — atualização da tela pela gaveta.
- `app/colaboradores/tests/test_porta_posto_supervisor.py:89-110` — afirma expressamente que existe uma única trava, sobre postos. A nova trava exige adaptar essa prova.
- `app/colaboradores/tests/test_ligacao_conta.py:308-343` — desligamento, troca atômica e conta mostrada pela tela.

As provas de gravar postos sem conta precisam receber contas válidas quando estiverem comprovando atomicidade, trilha ou concorrência. Acrescentar a recusa explícita aos casos pertinentes. `app/colaboradores/tests/test_porta_posto_supervisor.py:68-294`.

Há compartilhamento de infraestrutura de testes. `Campo`, `em` e `hora`, de `test_painel_campo`, são importados pelos testes da gaveta e dos quadros. `app/colaboradores/tests/test_gaveta_do_posto.py:17`, `app/core/tests/test_smoke_supervisao_campo.py:17`.

O teste de ponto citado no aval anterior abre o endereço geral sem aba. Continua atendido se a página única conservar essa entrada. `app/ponto/tests/test_o10d_troca_no_navegador.py:145`.

### O12. Proibido, Pronto e rito

Com a correção de D1, os requisitos funcionais cabem nas portas, leitores e componentes existentes.

Há uma condição para a classificação final como mão dupla. Se a L-111 resultar na exclusão de um arquivo utilizado em produção, o juiz classifica o diff como mão única. Apagar esse arquivo também está entre os atos que exigem `!`. `bin/mao_unica.py:285-286`, `CLAUDE.md:163-165`, `CLAUDE.md:193-196`.

A verificação final do Codex, os mutantes, o censo e o opus final estão corretamente previstos pela concorrência. RED antes, volta intermediária e suite inteira continuam obrigatórios. `CLAUDE.md:22-23`, `:150-154`, `:175-178`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

O Pronto de preservar números deve ser acompanhado pelas provas existentes de fonte única e igualdade entre lista, barra e gaveta. `CLAUDE.md:14-16`, `:29-30`, `app/docs/LEIS-UI.md:12-25`.

## NAO VERIFICADO

- Quantidade atual de contas de gestão livres, discriminada por perfil. O registro de 27 contas é de 24/12 e antecede as ligações posteriores. `app/docs/CORTES.md:1765`. **[nao verificado]**
- Impacto real de zero colaboradores e zero minutos, quantidade atual de postos sem conta e distribuição das quatro causas previstas no item (3). **[nao verificado]**
- O teste manual de 26/12 relatado no aval e o uso real dos endereços antigos fora dos chamadores encontrados na cópia. **[nao verificado]** [nao verificado]
- Texto integral de SUPERVISORES-UMA-LINHA-2612-0020. Há registro resumido em `app/docs/PROMPTS.md:4408` e a implementação correspondente em `app/core/views_supervisao_campo.py:58-61`.
- Estado atual do pouso da LISTA, das demais obras da fila, desempenho da página e comportamento a 1920 e 1366 pixels. **[nao verificado]** [nao verificado]
- Identidade independente do hash da cópia, pois ela não contém metadados Git. **[nao verificado]**

A medição das contas livres exigida antes da construção permanece pendente. Deve entrar no RELATO pela função real `app/colaboradores/services/estrutura.py:310`, com a exclusão de ligações vivas já utilizada em `app/core/views_supervisao_campo.py:72-77`.

## 26/12 13:51 · sessao d00167f1c987 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: consolidar o contrato e devolver as lacunas que alterem o pedido antes de construir | onde: app/folha/export.py:858

## DIVERGENCIA

Nenhuma das duas divergências da conferência anterior permanece.

- **L-080:** guardar a relação com o próprio cadastro no momento da emissão elimina o reconhecimento posterior por matrícula. A lei permanece inteira. (`x_1_aval.txt:3`, `CLAUDE.md:126`, `app/docs/LEIS.md:109`).
- **DINHEIRO item 3:** o corte autoriza expressamente a exceção de exibição de metadados e de trava na gaveta da rescisão. A regra original do O100 permanece vigente no mensal. (`x_1_aval.txt:6`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/BACKLOG.md:1445`).

## OBSERVACAO

### 1. A premissa da troca de cadastro confere

A edição permite substituir a empresa e o código Domínio no mesmo cadastro, conservando o identificador da pessoa. A porta `salvar_inteiro` grava o objeto completo, sem conservar ali os valores anteriores. (`app/colaboradores/views.py:1555-1584`, `app/colaboradores/services/colaborador.py:152-161`).

A transferência pela tela de postos tem uma particularidade: registra histórico da mudança de empresa. Esse histórico não comprova qual código foi efetivamente utilizado em determinado TXT. (`app/colaboradores/views.py:1628-1652`).

A duplicação silenciosa descrita no aval é, portanto, um contraexemplo válido pelo código. Sua ocorrência em produção permanece [nao verificado].

### 2. Quem efetivamente saiu no TXT

Existem três conjuntos distintos.

| Conjunto | Autoridade |
|---|---|
| Elegíveis | `classificar_export`, com `status == 'entra'`. (`app/folha/export.py:830`) |
| Pessoas que recebem carimbo automático | Elegíveis com fechamento gravado aberto e sem as travas aplicáveis. (`app/folha/views.py:233-249`) |
| Pessoas que efetivamente produzem linhas | Aquelas cujo `_buf` recebe eventos ou faltas durante a montagem. (`app/folha/export.py:838-858`) |

**Para guardar quem efetivamente saiu no arquivo, o terceiro conjunto é a evidência direta.** O segundo retorno de `montar_linhas_export` é `entra_set`, que pode incluir pessoas sem nenhuma linha. (`app/folha/export.py:830-859`).

- Uma pessoa pode ser elegível, receber carimbo e produzir zero linhas. (`app/folha/export.py:862-878`, `app/folha/views.py:235-249`).
- Uma pessoa pode produzir linhas e ficar sem carimbo. (`app/folha/views.py:214-220`).
- Uma pessoa pode produzir exclusivamente faltas. Nesse caso, o bloco contém um registro `10` seguido dos registros `11`. (`app/folha/export.py:215-221`, `app/folha/export.py:854-858`).

O contrato precisa fixar expressamente o tratamento da pessoa elegível sem eventos, pois guardar `entra_set` responderia uma pergunta diferente da presença efetiva no arquivo. (`x_1_aval.txt:3`, `app/folha/export.py:859`).

### 3. Existe um escritor de registro, com dois chamadores

| Caminho | Gravação |
|---|---|
| Tela mensal | `app/folha/views.py:299` |
| Comando `regerar_txt_dominio --aplicar` | `app/folha/management/commands/regerar_txt_dominio.py:123` |
| Escritor comum | `app/folha/models.py:204-219` |

Ambos passam por transação e pela trava da entrega. A guarda da lista precisa alcançar os dois caminhos. (`app/folha/views.py:127-128`, `app/folha/views.py:164`, `app/folha/management/commands/regerar_txt_dominio.py:65-67`).

### 4. Gravação conjunta e preservação do mensal

É possível registrar a relação de pessoas na mesma transação, preservando os identificadores, códigos e empresas utilizados na montagem. O conteúdo é formado antes do registro, e o hash depende exclusivamente dos bytes do conteúdo. (`app/folha/views.py:259-302`, `app/folha/export.py:553-581`, `app/folha/models.py:204-219`).

A guarda adicional, por desenho, pode preservar linhas, ordem, nome e hash. A igualdade efetiva será demonstrada pelas provas previstas no aval. (`x_1_aval.txt:8-9`).

A lista constitui um fato histórico da emissão, sujeito ao escritor único e à trilha da LEI-AKITA 7. (`CLAUDE.md:26-28`).

### 5. O que liga as empresas do grupo

O limite disponível hoje é o **tenant**. Cada cliente possui um schema próprio, dentro do qual ficam as empresas, os colaboradores e a folha. (`app/tenants/models.py:1-14`, `app/config/settings/saas.py:34-49`).

A transferência altera `Colaborador.empresa` e conserva o cadastro da pessoa. (`app/colaboradores/views.py:1633-1652`).

O mensal seleciona o universo pela empresa atual do colaborador. O fechamento mensal é identificado por colaborador, mês e ano. Portanto, uma transferência não cria automaticamente dois fechamentos separados por CNPJ. (`app/ponto/services/fechamento.py:569-572`, `app/folha/export.py:834-836`, `app/ponto/models.py:490`).

A fotografia histórica permitirá reconhecer a pessoa no TXT da empresa anterior pelo mesmo cadastro. O contrato também precisa esclarecer empresas com datas de corte diferentes, pois a janela é definida por empresa. (`app/ponto/janelas.py:54-69`, `app/folha/services/rescisao.py:12-17`).

### 6. K6, K10 e pagamento externo

Confirma-se a premissa herdada do aval anterior.

- K6 reconhece a entrega vigente por empresa e competência. (`app/folha/export.py:670-709`).
- K10 devolve a fonte TXT antes da fonte pagamento externo, quando ambas existem. (`app/folha/services/competencia_paga.py:47-63`).
- A marca externa é cadastrada por empresa, mês e ano, com escritor próprio e trava da entrega. (`app/folha/models.py:77-99`, `app/folha/services/competencia_paga.py:94-118`).

Resta explicitar o alcance da marca externa quando a pessoa foi transferida: o cadastro comprova pagamento por empresa, enquanto a trava nova consulta a pessoa em qualquer empresa do grupo. (`x_2_aval_emendado.txt:4`, `x_1_aval.txt:3`).

### 7. Mensais anteriores à obra

| Situação | Tratamento pelo aval |
|---|---|
| Vigente, sem lista | Confirmação e motivo por pessoa. (`x_1_aval.txt:4`) |
| Substituído, sem lista | Presença histórica desconhecida. Confirmação e motivo. (`x_1_aval.txt:4-6`) |
| Invalidado sem substituto, sem lista | Presença histórica desconhecida. Confirmação e motivo. (`x_1_aval.txt:4-6`) |
| Novo vigente, com pessoa na lista | Recusa. (`x_1_aval.txt:3`, `x_2_aval_emendado.txt:4`) |
| Novo vigente sem a pessoa, com mensal antigo sem lista | Permanece a incerteza sobre o arquivo anterior. (`app/folha/models.py:204-219`) |
| Sem mensal registrado | Segue a regra da primeira geração, satisfeitas as demais condições. (`x_2_aval_emendado.txt:3-4`) |

É necessário distinguir ausência de fotografia histórica de ausência comprovada da pessoa na fotografia. Existem inclusive registros antigos sem conteúdo guardado. (`app/folha/views.py:574-580`).

### 8. Regenerar o mensal nem sempre resolve o passado

**Contraexemplo:** uma pessoa saiu num mensal anterior à obra e foi desligada depois. O mensal é regenerado após a obra. O novo arquivo exclui a pessoa, porque agora ela está desligada naquela janela. O primeiro continua guardado, sem lista histórica. (`app/folha/export.py:54-60`, `app/folha/export.py:981-990`, `app/folha/models.py:204-219`).

Se o primeiro foi importado, liberar a rescisão apenas pela ausência no segundo pode pagar novamente os mesmos eventos. A ocorrência real permanece [nao verificado].

Há ainda uma particularidade importante: o comando de regeneração, quando encontra conteúdo idêntico, termina sem criar novo registro. Nesse caminho, a frase “gerar aquele mensal de novo cria a lista” não se cumpre automaticamente. (`app/folha/management/commands/regerar_txt_dominio.py:118-125`).

A competência anterior também admite o caminho mensal, e a reativação limpa a data de desligamento, permitindo futura elegibilidade mensal. São casos que precisam constar da matriz de transições. (`x_2_aval_emendado.txt:6`, `app/colaboradores/services/desligamento.py:315-327`, `app/folha/export.py:54-60`).

### 9. Os números e os códigos repetidos

O encaminhamento ao DP está conforme a L-099, que atribui correções de cadastro ao responsável pelo dado. (`app/docs/LEIS.md:124`, `.claude/skills/estrutural/SKILL.md:14`).

Existe precedente de quatro **colaboradores** em colisão de código. Ele não comprova quatro códigos distintos repetidos na medição atual. (`app/docs/BACKLOG.md:2552`).

O cadastro permite códigos Domínio repetidos, enquanto a montagem usa esse campo preenchido com zeros. A relação histórica pelo cadastro distingue as pessoas mesmo nessa situação. (`app/colaboradores/models.py:311-324`, `app/folha/export.py:843`).

O impacto declarado de zero minutos é compatível com a etapa contratual. Sua comprovação em produção permanece [nao verificado].

### 10. Cortes vivos encontrados por função e por obra

Além dos já tratados na conferência anterior, há três referências importantes para a execução.

- **CONTA-VAZIA-NAO-BARRA-O-CARIMBO:** confirma que conta vazia não exclui automaticamente o carimbo. (`app/docs/CORTES.md:577`).
- **RESPOSTAS-COERENCIA-1.6:** determina que o filtro `STATUS_NO_TXT` pertença ao juiz. A respectiva obra encerrou sem pouso, e o filtro continua na montagem. A guarda histórica precisa acompanhar a montagem efetiva existente. (`app/docs/CORTES.md:709`, `app/docs/BACKLOG.md:810`, `app/folha/export.py:832-837`).
- **CODIGO-DOMINIO-VALIDO:** o código não numérico tem tratamento próprio de cadastro. A rescisão deve contemplar essa condição quando reutilizar o layout. (`app/docs/BACKLOG.md:2214`, `app/folha/export.py:991-1002`).

O K10, o H12, o O100 e a etapa 2 da Folha foram igualmente localizados. Nenhum deles contraria a emenda nos limites declarados. (`app/docs/CORTES.md:748`, `app/docs/BACKLOG.md:2116`, `app/docs/BACKLOG.md:1445`, `app/docs/CORTES.md:2193`).

A omissão da trava vencida de 05/12 é pertinente, pois se refere ao funcionamento da esteira. (`app/docs/BACKLOG.md:1542`).

### 11. Proibido, Pronto e as dez observações anteriores

O **Proibido** respeita o escopo literal, a classificação de cadastro pela L-099 e a vez autorizada. (`x_1_aval.txt:8`, `CLAUDE.md:31-32`, `app/docs/CORTES.md:2193`).

O **Pronto** é compatível com a etapa contratual e com as provas posteriores de preservação do mensal. A igualdade linha a linha demonstra preservação do arquivo. A certificação da conta da rescisão continua sujeita à L-110. (`x_1_aval.txt:9`, `app/docs/LEIS.md:138`).

As dez observações anteriores devem ser incorporadas considerando as respostas deste corte e preservando o caso de origem, as duas fatias, o teto e a fonte lavrada. (`x_1_aval.txt:7`, `x_2_aval_emendado.txt:3-9`, `x_3_aval_tres_respostas.txt:8-9`).

Continuam devidos o dossiê, o censo, a matriz com RED, a revisão de concorrência e o registro da parada como `RESPONDIDA por <aval/hora>`. (`.claude/skills/fila-e-dossie/SKILL.md:32-35`, `.claude/skills/paradas-e-avais/SKILL.md:53-54`).

### 12. Remissão ao lado do DINHEIRO item 3

**Pode ir com a fatia 1.**

A remissão é parte da regra de produto expressamente emendada. A manutenção do texto no local onde a regra mora é obrigatória. (`CLAUDE.md:362-366`, `x_1_aval.txt:6`).

O rito exigido é:

- Codex construtor em cópia autorizada. (`CLAUDE.md:348-351`).
- Mão única, verificador, mutantes, suite inteira e opus final. (`CLAUDE.md:163-177`, `CLAUDE.md:352-353`). [nao verificado]
- `APROVA-DIFF` do diff efetivamente levado ao merge, incluindo a migration e a skill. (`bin/disjuntor.py:2562-2569`, `bin/disjuntor.py:2655-2693`).
- Volta intermediária com os selos de host, por tocar `.claude/`. (`CLAUDE.md:148-153`).

A exigência de pouso próprio para instrumento não impede essa remissão documental da própria obra de produto. (`.claude/skills/raias-e-pouso/SKILL.md:48-49`).

## NAO VERIFICADO

- Registro dos três avais posteriores às 08:11 de 26/12 na documentação da cópia. Foram considerados pelos anexos fornecidos. [nao verificado]
- Os 877 códigos, os quatro códigos repetidos, a troca de código e o impacto de zero minutos na medição atual. [nao verificado]
- As nove diferenças, os números do ensaio lavrado e seus resultados individuais. [nao verificado]
- Importação e pagamento efetivos no Domínio, inclusive dos arquivos substituídos ou invalidados. [nao verificado]
- Atualização do contrato, marcação da parada e provas futuras de igualdade do mensal. [nao verificado]

**Verde para consolidar o contrato.** As lacunas de mensal antigo e transferência devem ser resolvidas antes da construção, devolvendo ao chat qualquer decisão que altere o pedido, conforme o próprio aval. (`x_1_aval.txt:4-7`, `x_1_aval.txt:10`). [nao verificado]

## 26/12 13:49 · sessao e6bc7861bb12 · CENTRAL-DE-ACAO-LISTA · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: aguardar pouso da gaveta e abrir RED do lote 1 | onde: app/templates/chamados/partials/_js_resolver.html:29

# 1. O que o brief anterior diz e já não vale

O principal achado é que D1 e a atualização automática introduzida pela volta 2 precisam compartilhar o mesmo mecanismo de troca da lista. A gaveta já protege a fotografia contra decisões concorrentes, mas a navegação por filtro, pílula e página continua sendo uma navegação de documento inteiro. `app/templates/chamados/partials/_js_resolver.html:29-55,468-472`; `app/templates/chamados/resolver.html:13,67-69`

| Decisão, função ou RED do brief anterior | Correção para a árvore da volta 2 |
|---|---|
| A atualização da lista após ato coletivo depende do aviso e de clique manual. R3.9. | Folga coletiva e troca de plantão já disparam `atualizarListaCompleta`. A gaveta permanece aberta após a atualização automática. `app/templates/chamados/partials/_js_resolver.html:29-55,339-350,360,525-527` |
| O swap da lista seria um mecanismo novo, introduzido inteiramente por D1. | Já existe um swap de todos os filhos de `#tela-resolver`, incluindo formulário, pílulas, tabela e paginação. Deve ser aproveitado pela construção. `app/templates/chamados/partials/_js_resolver.html:44-47` |
| `gravando` protege o POST e a releitura consequente. | Agora `concluir` retira a pessoa de `gravando` antes da releitura. `aria-busy` continua na seção antiga até o `finally`. `app/templates/chamados/partials/_js_resolver.html:332-354` |
| A lista pode ser protegida apenas verificando a conexão da linha e seu token. | A volta 2 acrescentou `revisao`, que invalida um GET iniciado antes de outra decisão, e `fotografia`, que identifica a substituição integral da lista. `app/templates/chamados/partials/_js_resolver.html:9-13,34-47,239-248` |
| Aviso de lista mudada tem um único estado. | Há dois estados visíveis, atualização em curso e lista possivelmente desatualizada. O link manual fica escondido enquanto a busca corre. `app/templates/chamados/partials/_js_resolver.html:15-27` |
| A falha de releitura pede recarregar a página e libera a decisão. | A releitura malograda mantém os botões travados e oferece **Tentar de novo**, que faz somente GET. `app/templates/chamados/partials/_js_resolver.html:258-280` |
| Erro do POST simplesmente mantém a gaveta antiga. | Recusa conhecida continua assim. Resposta perdida, ilegível ou 5xx produz estado incerto e releitura do mesmo caso. Caso esgotado permanece visível nessa circunstância. `app/templates/chamados/partials/_js_resolver.html:249-256,282-318,339-351` |
| Diferença da gaveta chega como dicionário no contexto e como `diferenca_json` ao molde. | O contexto agora entrega somente `diferenca`, já serializada. O molde a grava em `data-diferenca` e JS interpreta o JSON. `app/chamados/views_resolver.py:243-245`; `app/templates/chamados/partials/_resolver_pessoa.html:5`; `app/templates/chamados/partials/_js_resolver.html:179-181` |
| Marco assinado contém busca, chave de ordenação e vistos. | Contém `[busca, pessoas_vistas]`. A primeira página dos ainda não vistos é calculada novamente. Uma pessoa nunca vista que ganha caso mais antigo passa a entrar normalmente. `app/chamados/views_resolver.py:148-169` |
| Existe acesso direto por `pagina=2` e Anterior numérico. | Ambos foram retirados. Anterior também usa marco assinado, removendo os últimos 50 vistos. `app/chamados/views_resolver.py:159-169,182-187`; `app/templates/chamados/resolver.html:64-69` |
| R3.11 precisa criar todo o contrato de continuação. | A continuação após saídas, a pessoa inédita que muda de posição e a volta pelo Anterior já têm testes. Restam integração com o período e D1. `app/chamados/tests/test_resolver_gaveta.py:145-215` |
| A próxima pessoa é obtida apenas pela linha atual. | `proximaDaGaveta` também usa `data-seguintes` quando a linha saiu. `avancar` procura pelo PK uma linha substituída pela nova fotografia. `app/templates/chamados/partials/_js_resolver.html:103-109,143-159,248-255` |
| O fim da página é montado uma vez. | `preencherFim` é chamado novamente quando muda o estado da busca automática. Enquanto ela corre, a próxima página da gaveta fica indisponível. `app/templates/chamados/partials/_js_resolver.html:24-25,160-176` |
| HE decidida é recortada por `dia_decidido`, que recebe `entradas`. | A função perdeu esse argumento. A view monta o candidato e passa pelo `resolver.no_recorte`, inclusive empresa, posto e praça. `app/chamados/services/resolver_he.py:52-61`; `app/chamados/views_resolver.py:201-210` |
| A frase de HE utiliza sempre `caso['minutos']`. | `do_caso` prioriza os minutos do dia encontrado no calendário, usando os minutos do caso quando ele não está no calendário. `app/chamados/services/resolver_he.py:71-81` |
| Exceção de batida é identificada apenas pelo módulo. | Agora exige módulo correto, ausência de ticket GLPI, tipo de batida e hora da tentativa. A frase perde o ramo de hora não gravada. `app/chamados/services/acoes_chamado.py:27-31`; `app/chamados/services/resolver_caso.py:261-267` |
| A frase de GPS pode ser extraída junto com os formulários antigos. | Os formulários passaram a levar `contexto_visto`. A extração precisa preservar essa assinatura, a verificação de pertencimento da batida e a oferta de Recusar. `app/chamados/services/resolver_caso.py:104-122` |
| Os atos da pergunta podem ser reproduzidos com ID e resposta. | Levam também `resposta_vista`, calculada da apresentação vigente. O POST confere o retrato depois da trava. `app/chamados/services/resolver_caso.py:70-80`; `app/chamados/services/fio.py:946-948,1007-1009,1036-1038` |
| `aberto['ausencia']['dias']` contém os objetos das ausências. | O retorno contém `datas`, `documento` e `criada`. A grade conserva exclusivamente os dias cobertos pelo documento. `app/chamados/services/resolver_caso.py:152-174`; `app/chamados/tests/test_resolver_gaveta.py:104-118` |
| HE avulsa pode ser testada com POST contendo apenas ação e dia. | Exige `estado_visto` e `minutos_vistos`. Confere estado depois da trava, minutos do retrato corrente e preserva idempotência. `app/chamados/services/resolver_he.py:85-94,141-163`; `app/chamados/views_resolver.py:310-321` |
| Responder mantém uma transação interna em `processar_post_fio`. | A transação da Resolver está em `views_resolver.decidir`. O ramo `estado_primeiro` transiciona, anota e agenda aviso dentro dela. `app/chamados/services/fio.py:1134-1160`; `app/chamados/views_resolver.py:286-305` |
| Limpeza de foto é liberada ao sair do bloco interno da decisão. | `ExitStack.pop_all` passou a callback de commit. Erro antes do commit limpa a foto; falha de callback posterior preserva a foto comprometida. `app/chamados/views_resolver.py:286-305`; `app/chamados/tests/test_resolver_atos.py:115-130,161-190` |
| GPS sem localização seria cenário positivo da lista. | Continua registro de auditoria, com verbo `None`, excluído pela partição da Resolver. Eliminar o mutante que exige sua inclusão e conservar o que tenta incluí-lo indevidamente. `app/chamados/catalogo/natureza.py:18-24,41-67`; `app/chamados/services/resolver.py:37-40` |
| Chegou e viu precisava corrigir a ordem das horas. | O escritor já utiliza `Greatest('chegou_em', agora)`. `app/chamados/services/pergunta_no_aparelho.py:55-56` |

## REDs anteriores já entregues pela gaveta

Estes testes existem na árvore atual. A execução e os mutantes efetivamente mortos permanecem [nao verificado]. [nao verificado]

| Prova que deve ser preservada | Teste existente | [nao verificado]
|---|---|
| Atualização automática após folga coletiva, mantendo a gaveta. | `app/core/tests/test_smoke_resolver_portas.py:381-430` |
| Segundo POST durante busca coletiva, fotografia velha descartada e nova busca. | `app/core/tests/test_smoke_resolver_portas.py:432-479` |
| Falha de busca coletiva conserva aviso e link manual. | `app/core/tests/test_smoke_resolver_portas.py:481-511` |
| Resposta perdida, 5xx ou resposta ilegível depois da gravação. | `app/core/tests/test_smoke_resolver_portas.py:513-568` |
| Troca de plantão, resposta perdida com outra gaveta aberta e reabertura posterior. | `app/core/tests/test_smoke_resolver_portas.py:657-727` |
| Contexto de GPS, exceção ou resposta mudou depois da abertura. | `app/chamados/tests/test_resolver_atos.py:195-280` |
| HE antiga não sobrescreve decisão alheia e confere retrato. | `app/chamados/tests/test_resolver_atos.py:436-540` |

# 2. Censo de leitores e escritores

## Lote 1 — Autoridades da apresentação

| Dado | Autoridade/escritor | Leitores conferidos |
|---|---|---|
| Perguntas de um caso | `chamado_que_lista`, `pergunta_viva`, `perguntas_do_caso`. `app/chamados/services/fio.py:98-118`; `app/chamados/juizes.py:936-963`; `app/chamados/services/resolver_caso.py:48-54` | Gaveta, frase de falta e futura lista. `app/chamados/services/resolver_caso.py:245-256` |
| Resposta vigente | `responder_pergunta_disputa_core`, `carimbar`, `DecisaoPergunta.registrar`; leitura da sequência por `DecisaoPergunta.leitura`. `app/chamados/services/disputa_emissao.py:1636,1702`; `app/chamados/models.py:3810,5030-5063,5304` | `RespostaParaTela`, `com_resposta`, pergunta exibida e assinatura do ato. `app/chamados/services/apresentacao_resposta.py:8-52`; `app/chamados/services/resolver.py:152-167`; `app/chamados/services/acoes_chamado.py:40-44` |
| Frase de falta | `_o_que_falta` recebe perguntas e presença de batida. `app/chamados/services/resolver_caso.py:57-67` | `do_caso` e futura coluna comum. `app/chamados/services/resolver_caso.py:250-256` |
| Presença de batida | Universo `batidas_apuraveis` e juiz de dia das batidas. `app/ponto/turnos.py:2997-3030,3071-3075` | Gaveta pelo cru, juiz de fatos e futura carga da frase. `app/chamados/services/resolver.py:225-248`; `app/chamados/juizes.py:177-238` |
| Contexto de GPS/exceção | `renovar_contexto` e `contexto_visto`. `app/chamados/services/contexto.py:82`; `app/chamados/services/acoes_chamado.py:27-38` | Frases, formulários, porta GPS e aprovação de exceção. `app/chamados/services/resolver_caso.py:104-122,261-267`; `app/chamados/services/fio.py:919-926`; `app/chamados/views_resolver.py:255-271` |
| Competência | C14, `competencia_do_chamado`, com `dias_do_fato`, ausência e perguntas vivas do container. `app/chamados/juizes.py:2629-2673` | Exclusão de pagos, verificações de competência e futura coluna Folha. `app/chamados/juizes.py:2676-2716`; `app/chamados/services/resolver.py:115-117`; `app/chamados/tests/test_decidir642.py:40-59` |
| Chegou e viu | Escritor único `_gravar_a_primeira_vez`, registrado em `app/core/portas.py:246`. `app/chamados/services/pergunta_no_aparelho.py:28-56` | `anotar_para_o_admin`, fio, detalhe e cartão que retorna de ação. `app/chamados/services/pergunta_no_aparelho.py:59-83`; `app/chamados/services/fio.py:714`; `app/chamados/services/acoes_chamado.py:421`; `app/chamados/views.py:441` |

As entradas persistentes de Chegou e viu continuam sendo os dois kernels, PWA, Avisos e a rota das perguntas. `app/api/views.py:385,2543`; `app/api/views_core.py:369`; `app/core/views.py:276`; `app/chamados/views.py:672`

## Lote 2 — Universo e dados da página

| Dado | Escritor da representação | Leitores |
|---|---|---|
| Dia exibido | `_com_dia`, conservando a abertura para Pedido. `app/chamados/services/resolver.py:78-84` | `no_recorte`, `_antiguidade`, `ordem_pessoa`, gaveta. `app/chamados/services/resolver.py:87-140,170-193` |
| Posto e praça | `_caso` usa o cadastro do colaborador já carregado. `app/chamados/services/resolver.py:43-54,72-75` | Filtros, seletores, linhas e resumo da gaveta. `app/chamados/services/resolver.py:99-120`; `app/templates/chamados/partials/_resolver_pessoa.html:10-13` |
| Supervisor | `donos_dos_postos`; persistência por `_executar_supervisao`, inclusive `bulk_update` e `bulk_create` dos vínculos. `app/colaboradores/services/estrutura.py:146-161,164-185,255-284` | Gestão de campo, conferência das próprias portas e futura coluna. `app/core/views_supervisao_campo.py:29,184`; `app/colaboradores/services/estrutura.py:214,286` |
| HE | `casos_de_he` lê os recortes e `itens_sem_decisao`. O estado da decisão é de `estado_por_dia`; a gravação permanece em `porta.decidir_he` e `recusar_em_lote`. `app/chamados/services/resolver.py:57-75`; `app/ponto/services/gestao_he.py:72-98,397-434`; `app/ponto/portas/he.py:178,254` | Lista, calendário, pílulas, ato individual e lote. `app/chamados/views_resolver.py:84-136,201-225,310-321`; `app/chamados/services/resolver_he.py:23-163` |
| Período e demais filtros | `_leitura`, `_busca`, `fila` e `core.filtro`. `app/chamados/views_resolver.py:44-66`; `app/chamados/services/resolver.py:99-120`; `app/core/filtro.py:68-101,159-206` | Página, gaveta, pílulas, fotografias assinadas, marcos e POST de HE. `app/chamados/views_resolver.py:68-82,103-187,199-245,319` |
| Contagem | `por_pessoa`, `por_motivo`, `_quadros`, `_contados` e `_diferenca`. `app/chamados/services/resolver.py:133-144,196-209`; `app/chamados/views_resolver.py:68-82,103-136,170-176` | Pílulas, Outros casos, gaveta e atualizações incrementais. `app/templates/chamados/resolver.html:9-10,38-59`; `app/templates/chamados/partials/_js_resolver.html:179-225` |

## Lote 3 — Estado do navegador

| Estado | Escritores | Leitores |
|---|---|---|
| `revisao` | `concluir` após sucesso, aviso, informação ou estado incerto. `app/templates/chamados/partials/_js_resolver.html:332-351` | `atualizarListaCompleta` verifica antes de aplicar nova fotografia. `app/templates/chamados/partials/_js_resolver.html:34-45` |
| `fotografia` | Swap integral da lista. `app/templates/chamados/partials/_js_resolver.html:46-47` | `abrirPessoa` e `reler`, para impedir delta sobre fotografia já substituída. `app/templates/chamados/partials/_js_resolver.html:117-133,227-255` |
| `gravando` | `travar` e `concluir`, inclusive conclusão do XHR de troca. `app/templates/chamados/partials/_js_resolver.html:324-337,516-527` | Busca coletiva, abertura da pessoa, avanço e submissões. `app/templates/chamados/partials/_js_resolver.html:43,117,148-155,358-359,490-497` |
| `buscandoLista`, `listaDesatualizada` | `atualizarListaCompleta`, `listaMudou`. `app/templates/chamados/partials/_js_resolver.html:29-55` | Avisos de lista e gaveta, fim da página e próxima pessoa. `app/templates/chamados/partials/_js_resolver.html:15-27,160-176,408-418` |
| Corpo da gaveta | `abrirDrawer`, `reler`, `avancar`. `app/templates/core/_drawer_generico.html:12-40`; `app/templates/chamados/partials/_js_resolver.html:143-167,227-262` | Calendário, formulários, pergunta selecionada, mensagem e próximo caso/pessoa. `app/templates/chamados/partials/_resolver_pessoa.html:4-110` |
| Endereços da lista | View, formulário, barra e links de paginação. `app/chamados/views_resolver.py:62-66,103-111,148-187`; `app/templates/chamados/resolver.html:13-34,64-69` | Navegação nativa, busca automática, abertura da gaveta e links clonados. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:35,117-119,169-176` |

# 3. Brief integral do construtor

**Escopo e entrada:** abrir após o pouso da gaveta, sobre a árvore efetivamente pousada. Entregar largura, colunas, período inicial, ajustes registrados e D1/D3; seguir a ordem dos três lotes abaixo. O corte de velocidade tem fila própria. `app/docs/CORTES.md:2114-2134`; x_2(2)-(3) [nao verificado quanto ao pouso].

Os nomes de arquivos novos, APIs auxiliares e REDs abaixo são propostas de construção [nao verificado].

## Lote 1 — Autoridades das colunas

### Arquivos

- `app/chamados/juizes.py`
- `app/chamados/services/resolver_caso.py`
- `app/chamados/services/resolver_he.py`
- `app/chamados/services/pergunta_no_aparelho.py`
- `app/chamados/tests/test_resolver_lista_autoridades.py` (novo)

### Decisões

**1.1. Frase comum.** Extrair um único apresentador de frase alimentado pelos fatos já lidos. `do_caso` de chamado e HE e o enriquecedor da lista chamam esse apresentador. A extração deve preservar ordem dos ramos, assunto/título residual e frase literal da gaveta. Origem em `app/chamados/services/resolver_caso.py:233-267` e `app/chamados/services/resolver_he.py:71-81`.

**1.2. Batida e perguntas.** Compartilhar a seleção das perguntas pelo chamado que as lista, a ordem por data/PK e a escolha padrão da pergunta. A lista apresenta o dia do caso principal; a gaveta conserva a escolha interna de dia e pergunta. A presença de batida apurável deve usar `batidas_apuraveis` e `dias_das_batidas_identificadas`, em lote. Origem em `app/chamados/services/resolver_caso.py:48-67,250-256`; `app/ponto/turnos.py:2997-3030,3071-3075,3131-3154`.

**1.3. GPS, ausência e exceção.** Carregar batidas e ausências referenciadas pelo conjunto dos casos da página. Compartilhar os predicados de pertencimento e identificação da exceção. Separar a obtenção da frase dos formulários, documentos, grade, proposta de escala e conversa. Preservar os retratos assinados dos atos. Origem em `app/chamados/services/resolver_caso.py:104-122,129-174,193-230,261-267`; `app/chamados/services/acoes_chamado.py:27-44`.

**1.4. HE.** A frase comum recebe os minutos do caso lido. Na gaveta, o calendário permanece a fonte preferida dos minutos e dos estados oferecidos ao ato. Preservar `estado_visto`, `minutos_vistos` e o lote de ciência delimitado pelas datas. Origem em `app/chamados/services/resolver_he.py:71-94,98-163`.

**1.5. C14 em lote.** Compartilhar entre a competência singular e a coletiva a seleção do maior `(dia, fonte)` e `janela_atual`. Alimentar a coletiva com o dia original do juiz, ausência e perguntas vivas datadas no container da disputa. Preservar a otimização específica do booleano de folha paga. Origem em `app/chamados/juizes.py:2629-2753`.

A âncora visual pertence ao fio. C14 consulta o container. Ambas as relações precisam existir na carga coletiva, conforme `app/chamados/services/fio.py:98-118` e `app/chamados/juizes.py:2638-2665`.

**1.6. Chegou e viu.** Se confirmado seu pouso, alimentar `anotar_para_o_admin` com a pergunta padrão que a gaveta abriria, compartilhando a vitalidade já julgada. Célula sem texto quando a pergunta escolhida não espera o colaborador ou a leitura falha. Origem em `app/chamados/services/pergunta_no_aparelho.py:59-83`; `app/chamados/services/resolver_caso.py:250-256`. Estado efetivo no ar [nao verificado].

**1.7. Custo da carga.** A camada de apresentações recebe no máximo os 50 casos principais e seus dados relacionados. A vitalidade deve continuar em C6. Atenção à carga de trancas por empresa/competência que hoje existe dentro de `dias_trancados`. Origem em `app/chamados/juizes.py:936-963,1126-1138,1197-1203`; `app/chamados/services/carga_pergunta_viva.py:67-142`.

### Leitores e escritores

- A função comum escreve exclusivamente a frase em memória, lida por ambas as apresentações. `app/chamados/services/resolver_caso.py:239-267`; `app/chamados/services/resolver_he.py:71-81`.
- C14 escreve o resultado de competência em memória, lido pela coluna e pela autoridade de exclusão dos pagos. `app/chamados/juizes.py:2651-2716`.
- `anotar_para_o_admin` escreve `no_aparelho` em memória. O escritor persistente permanece `_gravar_a_primeira_vez`. `app/chamados/services/pergunta_no_aparelho.py:40-71`.
- As assinaturas e transações dos atos continuam sob as autoridades da gaveta. `app/chamados/services/fio.py:946-948,1007-1009,1036-1038,1134-1160`; `app/chamados/views_resolver.py:286-305`.

### REDs e mutantes

Arquivo proposto para todos os REDs desta tabela: `app/chamados/tests/test_resolver_lista_autoridades.py` [nao verificado].

| RED | Dado → ato → esperado | Mutante |
|---|---|---|
| 1.1 | Entrada e saída faltantes, nenhuma marca válida → ler lista e gaveta → ambas dizem “Falta o dia inteiro”. Com marca válida, dizem “Falta a entrada e a saída”. | Usar existência de célula como presença de batida. `app/chamados/services/resolver_caso.py:57-67` |
| 1.2 | Marca sem turno reclamante, saída após m

[truncado em 20000 de 60549 caracteres]

## 26/12 13:40 · sessao f67441185279 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: aguardar os tres pre-requisitos e abrir os RED da A1 | onde: app/docs/BACKLOG.md:3056

# Dossiê — FOLHA-GESTAO-ETAPA-2, parte A

A construção pode aproveitar o retrato existente, sua autoridade de recorte, os componentes da casa e as portas atuais do TXT. O principal trabalho da A1 é separar a leitura necessária aos contadores da montagem das linhas e dos detalhes individuais. A A2 aproveita leitores e operações que já existem. (app/folha/views_gestao.py:55, app/folha/views_retrato.py:132, app/folha/views.py:128)

O dossiê considera o impacto declarado de 581 colaboradores e a capacidade pretendida de 5.000. Tempos reais, distribuição atual dos motivos e resultados de execução dos testes estão [nao verificado]. (app/docs/CORTES.md:2193)

## 1. Mapa do aval

### A1 — Recolher e abrir

| Pedido | Existe hoje | Falta |
|---|---|---|
| Motivos com número, fechados | Seis motivos, com contagem e links | Apresentação recolhida com carregamento sob demanda. app/folha/retrato_folha.py:1034 |
| Pessoa numa linha | Nome, posto, motivo, responsável e dias | Seta de expansão e escala na linha. app/templates/folha/_gestao_lista.html:6 |
| Dias ao abrir a pessoa | Motivos diários com datas gravadas e alternativa textual | Carregar e apresentar somente quando a pessoa for expandida. app/folha/views_gestao.py:27 |
| Abrir até a pessoa com motivo escolhido ou busca | Recorte por `tipo` e busca universal `q` | Abrir automaticamente o nível das pessoas. app/folha/views_retrato.py:224 |
| Entram e Rescisão diretamente por pessoa | Baldes próprios e lista de pessoas | Paginação e apresentação direta desses baldes. app/folha/retrato_folha.py:126 |
| Paginação | Central pagina colaboradores em 25 e Resolver em 50 | A Folha materializa todas as linhas. app/chamados/services/painel.py:497, app/chamados/views_resolver.py:96, app/folha/views_gestao.py:65 |
| Igualdade entre motivo e pílula | Ambos usam o eixo `tipo` e o mapa de motivos da gestão | A apresentação agrupada precisa consumir essa mesma lista. app/folha/retrato_folha.py:1060 |
| Nome abre a gaveta atual | Já implementado, levando mês e ano | Preservar o clique independente da seta. app/templates/folha/_gestao_lista.html:10 |
| PDF completo do recorte | Já implementado | Manter independente da paginação e das expansões. app/folha/views_retrato.py:416 |

### A2 — O que falta do Fechamento

| Pedido | Situação da cópia |
|---|---|
| Escala | Já carregada em `_cadastro`, inclusive para o filtro e PDF. Falta expor na linha da Folha. app/folha/views_retrato.py:89 |
| Raio-X | Existe a rota `retrato_raiox`, que usa o mesmo recorte. Falta seu atalho na Folha. app/folha/views_retrato.py:517 |
| Legenda | Existe `legenda_dos_leds()` e seu partial. Falta incluir na Folha. app/folha/retrato_folha.py:1330, app/templates/folha/_retrato_barra.html:132 |
| Dias/Saldo | O parâmetro funciona. Falta o quadro que mostra e permite desligar a seleção. app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:1095 |
| Trabalhadas, noturnas, extras e DSR | Os quatro campos existem no fechamento gravado e são apresentados na antiga. app/templates/ponto/_fech_linha.html:49 |
| Gerar TXT na gaveta | Atalho atual navega ao Exportar. Prévia, retidos, conferência e geração existem. app/folha/views_gestao.py:40, app/folha/views.py:340 |
| Recalcular e Reavaliar vazios | Existem como POST no Fechamento anterior. Permanecem lá. app/templates/ponto/fechamento.html:91 |
| Fechar e reabrir | Os formulários estão dentro de um bloco escondido. app/templates/ponto/fechamento.html:167, app/templates/ponto/fechamento.html:224 |

Há duas referências antigas distintas. O Fechamento do menu abre o Retrato. A tela anterior, em `ponto/fechamento.html`, contém os comandos de escrita e as colunas de horas. A Folha reaproveita principalmente o primeiro para leitura e a segunda como referência das horas gravadas. (app/templates/base.html:153, app/templates/folha/_retrato_barra.html:95, app/templates/ponto/_fech_linha.html:49)

## 2. Leitores, escritores e autoridades

### Dados

| Campo | Autoridade e escritor | Leitores relevantes |
|---|---|---|
| Universo mensal, `status`, `motivo` | `classificar_export`, publicado por `fora_da_folha` e `montar_linhas` | Retrato, Folha, PDF e Raio-X através de `_recorte_da_barra`. app/folha/export.py:881, app/folha/retrato_folha.py:1380, app/folha/views_retrato.py:132 |
| JSON do retrato | `lavrar_retrato_folha`, por empresa/mês/ano | `linhas_do_retrato`. app/folha/management/commands/lavrar_retrato_folha.py:77, app/folha/retrato_folha.py:135 |
| `tipo` | `_tipo_cru`, usando motivo e causa gravada | `tipo_da_linha`, `recortar`, `motivo_da_gestao`. app/folha/retrato_folha.py:422, app/folha/retrato_folha.py:542, app/folha/retrato_folha.py:1060 |
| `causa_espelho` | Escritor do fechamento, lido em lote pelo lavrador | `_causas_gravadas`. app/folha/retrato_folha.py:1348 |
| `dono` | Fio publicado pela fonte e gravado pelo lavrador | `fio_da_linha`, `dono_da_linha`, `responsavel_da_gestao`. app/folha/retrato_folha.py:1430, app/folha/retrato_folha.py:479, app/folha/retrato_folha.py:511 |
| `datas`, `dias`, `motivos_por_dia` | Dias publicados pelos retentores da folha | `no_periodo`, `motivos_diarios`, lista, PDF e gaveta. app/folha/retrato_folha.py:1380, app/folha/retrato_folha.py:1516, app/folha/retrato_folha.py:103 |
| `saldo` | `_saldo_cru`, gravado pelo lavrador e recortado por `no_periodo` | `saldo_da_linha` e `recortar`. app/folha/retrato_folha.py:436, app/folha/retrato_folha.py:552 |
| Nome, CPF, posto, praça | Cadastro do colaborador e posto do vínculo ativo | `_cadastro` e filtro universal. app/colaboradores/views.py:1551, app/colaboradores/views.py:1638, app/folha/views_retrato.py:89 |
| Escala | `EscalaColaborador`, incluindo escrita pela porta de vínculo | `_cadastro`, que escolhe vínculo ativo mais recente. app/colaboradores/services/vinculo.py:317, app/folha/views_retrato.py:104 |
| Horas e DSR | `FechamentoMensal`, escrito pelo serviço de fechamento | Tela anterior e seu painel individual. app/ponto/services/fechamento.py:1233, app/ponto/services/fechamento.py:1382, app/ponto/services/fechamento.py:1403, app/templates/ponto/partials/painel_fechamento.html:32 |

### Endereço e filtros

| Parâmetro | Quem escreve e quem lê |
|---|---|
| `empresa` | Seletor, links da barra e preferência do usuário. `_recorte_da_barra` lê e chama `PreferenciaUI.set_pref`. app/templates/folha/gestao.html:14, app/folha/views_retrato.py:156, app/colaboradores/models.py:212 |
| `mes`, `ano` | Seletor, setas e campos ocultos. Leitura sanitizada pelo recorte, com competência corrente dada por `janela_atual`. app/folha/views_retrato.py:179, app/templates/folha/gestao.html:21 |
| `f` | Pílulas dos três baldes, via `_pilula` e `_alterna`. Leitura por `ler_grupos` e `recortar`. app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:930 |
| `tipo` | Pílulas de Motivo. Um motivo pode representar vários tipos. app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1077 |
| `dono` | Pílulas de Responsável. Leitura por `dono_da_linha`. app/folha/retrato_folha.py:702, app/folha/retrato_folha.py:1089 |
| `saldo` | Links do quadro Dias no Fechamento, ou endereço digitado. Leitura atual já funciona na Folha. app/folha/retrato_folha.py:1020, app/folha/retrato_folha.py:714 |
| `q`, `de`, `ate`, `praca`, `posto`, `escala`, `estado`, `comp` | Contrato universal de filtros. `ler` normaliza, `aplicar` consome os campos pertinentes. app/core/filtro.py:34, app/core/filtro.py:68, app/core/filtro.py:159 |
| `de_data`, `ate_data` | Calendário universal. Na Folha são entregues a `no_periodo` para contar dias. app/templates/core/_filtro_campos.html:49, app/folha/views_retrato.py:225 |
| `parcial` | Pedido HTMX da lista. A view escolhe o template parcial e devolve a barra e os chips por OOB. app/folha/views_retrato.py:281, app/folha/views_gestao.py:61, app/templates/folha/_gestao_parcial.html:1 |

Paginação e identificação do fragmento a expandir serão parâmetros de apresentação. O conjunto filtrado continuará vindo de `_recorte_da_barra`. O precedente é `Paginator.get_page` na Resolver. (app/chamados/views_resolver.py:96, app/folha/views_retrato.py:132)

## 3. Contratos de entrada dos números

| Número exibido | Fonte | Unidade, universo e exclusões |
|---|---|---|
| Total Folha | `len(universo)` | Pessoas do retrato após empresa, competência e filtro universal. app/folha/retrato_folha.py:1091 |
| Falta resolver | `_balde == 'bloqueado'` | Pessoas retidas, excluídas Entram e Rescisão. app/folha/retrato_folha.py:126 |
| Entram | `_balde == 'entram'` | Pessoas cujo status gravado é `entra`. app/folha/retrato_folha.py:128 |
| Rescisão | `_balde == 'modulo_proprio'` | Pessoas com motivo `rescisao_modulo_proprio`. app/folha/retrato_folha.py:35, app/folha/retrato_folha.py:130 |
| Número do motivo | `len(recortar(...))` | Pessoas bloqueadas classificadas em um motivo, com a precedência do retrato. app/folha/retrato_folha.py:1042, app/folha/retrato_folha.py:1081 |
| Dias da pessoa | `dias` e `datas` gravados | Dias que retêm na competência ou período escolhido. Vazio quando a fonte carece de dias ou quando nenhum está na janela. app/folha/retrato_folha.py:1516 |
| Dias/Saldo | `saldo_da_linha` | Contagem de pessoas por faixa de 1, 2–5, 6 ou mais dias e Cadastro. Exclui Entram e Rescisão. app/folha/retrato_folha.py:312, app/folha/retrato_folha.py:465 |
| Trabalhadas | `FechamentoMensal.horas_trabalhadas` | Horas decimais da pessoa e competência. app/ponto/models.py:417 |
| Noturnas | `horas_noturnas` | Horas decimais gravadas. app/ponto/models.py:418 |
| Extras | `horas_extras` | Total gravado de horas extras. app/ponto/models.py:419 |
| DSR | `horas_reflexo_dsr` | Horas de reflexo DSR, campo usado pela antiga. app/ponto/models.py:472, app/templates/ponto/_fech_linha.html:52 |
| Entram e retidos da gaveta TXT | `dias_que_seguram` | Pessoas da empresa e competência, pelo veredito atual do Exportar. Aqui os retidos incluem rescisão. app/folha/views.py:358, app/folha/fora_da_folha.py:129 |

As quatro horas devem ser lidas da competência inteira, mesmo com o período de Dias selecionado. Ausência de `FechamentoMensal` deve aparecer como ausência de dado. Zero gravado é apresentado como zero. O modelo tem unicidade por colaborador/mês/ano. (app/ponto/models.py:417, app/ponto/models.py:490, app/docs/LEIS.md:95)

## 4. A1 — Custo e carregamento

### O que acontece hoje

1. `_recorte_da_barra` carrega os retratos completos da competência.
2. `_cadastro` enriquece todas as linhas.
3. O filtro universal e `no_periodo` constroem o universo.
4. `recortar` e `ordenar` produzem a lista.
5. `quadros_da_gestao` faz os recortes das pílulas.
6. `_linha` é chamada para cada pessoa visível e monta motivos diários, LED, responsável e detalhes.
7. O template renderiza todas as pessoas e datas.

(app/folha/views_retrato.py:198, app/folha/views_retrato.py:224, app/folha/views_gestao.py:27, app/folha/views_gestao.py:55, app/templates/folha/_gestao_lista.html:8)

### Consultas pela leitura estática

Sejam `E` o número de empresas visíveis e `C` o total de competências corrente/anterior dessas empresas, com `C ≤ 2E`.

| Operação | Consultas explícitas |
|---|---:|
| Empresas visíveis | 1 |
| Preferência | Variável conforme leitura, criação ou atualização |
| Empresa específica | Até 1 |
| Retratos da competência | 1 |
| Cadastro e escalas | 2 com pessoas, 0 sem pessoas |
| Frescor, nova leitura de empresas | 1 |
| Frescor, retrato e máximo de atualização do fechamento | 2 por empresa/competência |

(app/folha/views_retrato.py:89, app/folha/views_retrato.py:156, app/folha/views_retrato.py:198, app/folha/retrato_folha.py:1606, app/colaboradores/models.py:205)

Com pessoas, o subtotal do caminho explícito é `5 + 2C + consulta da empresa específica + operações da preferência`. Autenticação, permissões, contexto do template e infraestrutura podem acrescentar consultas. Total SQL da requisição medido em execução [nao verificado].

O teste existente compara o número de consultas com retrato cheio e reduzido. Ele cobra estabilidade por quantidade de pessoas, sem fixar um total absoluto. (app/folha/tests/test_gestao_folha.py:345)

### O que cresce com 5.000 pessoas

- Tamanho dos JSON recuperados, objetos de cadastro e vínculos carregados. (app/folha/models.py:383, app/folha/views_retrato.py:89)
- As passadas em memória dos filtros e dos contadores, e a ordenação da lista. (app/core/filtro.py:159, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:881)
- Leitura das datas para o período, quando ativo, e das tarefas publicadas ao desenhar responsáveis. (app/folha/retrato_folha.py:1516, app/folha/retrato_folha.py:612)
- Até 5.000 chamadas a `_linha`, com todos os motivos diários e respectivas datas indo para o HTML inicial. (app/folha/views_gestao.py:65, app/folha/retrato_folha.py:103)

### Carregamento mínimo

| Abertura | Trabalho necessário |
|---|---|
| Tela | Ler retrato, cadastro necessário aos filtros, recorte e contadores. Renderizar os cabeçalhos dos motivos. |
| Motivo | Ler o mesmo recorte com o eixo `tipo` correspondente, paginar e projetar somente as pessoas da página. |
| Pessoa, pela seta | Ler a linha pertencente ao recorte, os pares diários gravados e a alternativa textual. A A2 acrescenta uma consulta ao fechamento gravado. |
| Pessoa, pelo nome | Abrir a gaveta atual. |

Proposta baseada nos leitores existentes e na paginação da Resolver. (app/folha/views_retrato.py:132, app/folha/retrato_folha.py:1060, app/chamados/views_resolver.py:96, app/templates/folha/_gestao_lista.html:10)

A paginação pode ocorrer em memória, pois `RetratoFolha.linhas` é JSON. Com páginas de 50, um motivo de 5.000 pessoas teria 100 páginas e até 50 linhas projetadas por abertura. O universo necessário aos filtros continua sendo lido integralmente. A contagem de 50 é uma escolha técnica apoiada no precedente da Resolver. (app/folha/models.py:383, app/chamados/views_resolver.py:96)

### Molde da Central e do Exportar

A Central reúne chamados previamente filtrados por colaborador, pagina pessoas e busca objetos apenas para a página. A seta alterna o atributo `hidden`, portanto os detalhes da página já vieram no HTML. A Folha pode aproveitar o desenho visual e postergar também a obtenção dos detalhes. (app/chamados/services/painel.py:449, app/templates/chamados/partials/_lista_resumo.html:84)

O Exportar usa `<details>` e `<summary>`, com número igual ao tamanho da lista de retidos do motivo. Também monta os detalhes antecipadamente. (app/folha/views.py:421)

### Pílula, motivo e soma

Cada motivo corresponde a uma partição dos tipos gravados:

- Batida — `nao_bate`.
- Escala — `escala`, `folga`, `sem_escala`.
- Ausência — `falta`, `ferias`.
- HE — `hora_extra`.
- Cadastro — `cadastro`.
- Sem causa — `sem_causa`.

(app/folha/retrato_folha.py:1034)

O cabeçalho e a pílula devem consumir o mesmo resultado de `recortar` para o motivo. Cada pessoa bloqueada pertence a um único grupo. A soma desses grupos reproduz Falta resolver antes da paginação. (app/folha/retrato_folha.py:1042, app/folha/retrato_folha.py:1081, app/folha/tests/test_gestao_folha.py:131)

**Achado de borda:** com Entram ou Rescisão selecionado, o código atual conserva `f` ao contar os motivos. Isso zera e esconde essas pílulas, embora Falta resolver ainda tenha seu próprio número. Para cumprir literalmente a igualdade solicitada, inclusive nesses estados, as pílulas de motivo podem apontar para o recorte correspondente de bloqueados, enquanto a lista principal apresenta diretamente o balde selecionado. O filtro e a contagem continuam compartilhados. (app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:1077)

Outro caso a preservar é `?tipo=escala`, que seleciona somente um tipo dentro do motivo Escala. Existe teste específico para esse endereço. A expansão automática deve respeitar o subconjunto selecionado. (app/folha/tests/test_gestao_folha.py:146)

## 5. A2 — Gerar TXT pela gaveta

### As portas existentes

| Porta | Permissão e função |
|---|---|
| `GET /folha/exportar/` | `editar_folha`. Desenha os seletores. app/folha/views.py:118 |
| `/folha/exportar/preview/` | `ver_folha`. Calcula a prévia atual e os retidos. app/folha/views.py:340 |
| `GET /folha/exportar/estado/` | `ver_folha`. Lê o estado da conferência. app/folha/views.py:322 |
| `POST /folha/exportar/gerar/` | `editar_folha`. Executa a geração real. app/folha/views.py:128 |
| Atalho da Folha | Tela exige `ver_folha` e `ver_saude_sistema`, atalho exige ainda empresa específica e `editar_folha`. app/folha/views_gestao.py:21, app/folha/views_gestao.py:47 |

Endereços registrados em `app/folha/urls.py:23`.

A gaveta do TXT deve reaproveitar a prévia existente, com a condição do atalho aplicada também no servidor ao abrir o fragmento. O componente `abrirDrawer` já faz a requisição ao ser chamado. (app/folha/views.py:340, app/templates/core/_drawer_generico.html:12)

### Onde está a conta pesada

A prévia chama `dias_que_seguram`, que chama `classificar_export` e reúne os dias de quem está retido. Depois agrupa todos os retidos e monta a tabela. É esse caminho que deve ficar atrás da abertura da gaveta. (app/folha/views.py:358, app/folha/fora_da_folha.py:129)

Existe ainda a atualização do estado da porta. Quando pronta e com a trava de HE habilitada, `bloco_do_estado` pode chamar `classificar_export` caso os itens estejam ausentes. Esse pedido também pertence ao conteúdo da gaveta. (app/folha/porta_export.py:1430)

### Sequência da geração que precisa ser conservada

| Passo | Verificação ou operação |
|---|---|
| 1 | Permissão, POST e sanitização da empresa/competência. app/folha/views.py:128 |
| 2 | Trava de entrega e conferência do carimbo. app/folha/views.py:163 |
| 3 | Carimbo verde vigente do dia e da tentativa correspondente. Estados restantes recusam ou aguardam medição. app/folha/porta_export.py:1377 |
| 4 | Configuração da integração Domínio. app/folha/views.py:169 |
| 5 | Existência de fechamento aberto ou aprovado. app/folha/views.py:180 |
| 6 | Recalcular em memória, com `somente_leitura=True`, e classificar pelo juiz atual. app/folha/views.py:204 |
| 7 | Aprovar os elegíveis que satisfazem as travas de aprovação. `conta_vazia` está dispensada do carimbo automático. app/folha/views.py:217, app/folha/export.py:875 |
| 8 | Montar linhas com os mesmos itens e fechamentos que produziram o veredito. app/folha/views.py:255 |
| 9 | Recusar arquivo vazio ou layout inválido. app/folha/views.py:259 |
| 10 | Montar conteúdo, nome canônico, auditoria, registro vigente e avisos. app/folha/views.py:281 |

O próprio comando de geração executa a apuração em memória. A restrição de cálculo ao abrir a tela é atendida ao manter essa operação no POST autorizado. (app/folha/views.py:204, app/docs/CORTES.md:2193)

### O destino da resposta

Há quatro saídas que a construção precisa considerar.

- Sucesso retorna arquivo `attachment` em resposta HTTP normal. O formulário convencional de download pode ser aproveitado dentro da gaveta. (app/folha/views.py:286, app/folha/views.py:301)
- Recusas comuns usam `recusou`, que aponta para Exportar com empresa, mês e ano. A origem Folha deve mudar esse destino para o recorte integral da Folha. (app/folha/views.py:148)
- Parâmetros inválidos têm retorno anterior à construção de `volta`. Precisam do destino apropriado quando a origem válida for Folha. (app/folha/views.py:142)
- A recusa especial quando todos estão retidos por HE devolve HTML com a lista de casos e link de volta. Deve conservar a mensagem e os links de HE na experiência da Folha, aproveitando o bloco atual da gaveta. Trocar apenas a variável `volta` seria insuficiente nesse ramo. (app/folha/views.py:262)

O envelope `contexto_volta` e `destino_volta` oferecem a base existente para preservar e validar a origem. O formulário da prévia hoje envia somente CSRF, empresa, mês e ano. A origem Folha precisa viaj

[truncado em 20000 de 36397 caracteres]

## 26/12 13:37 · sessao 439c0e4f8b90 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 10 | proximo: devolver as duas divergencias ao chat antes de consolidar o contrato | onde: app/docs/LEIS.md:109

## DIVERGENCIA

**1. Identificação da pessoa pela matrícula Domínio.**

- Aval: “barra so quem esta no arquivo mensal vigente daquela competencia, lido do conteudo guardado, com o codigo Dominio” (`x_1_aval.txt:4`).
- Regra viva: “Chave de match SEMPRE CPF ou nome completo. NUNCA matricula” (`CLAUDE.md:126`, `app/docs/LEIS.md:109`).

Ler o código presente no arquivo é permitido. Usá-lo isoladamente para estabelecer a identidade da pessoa contraria a L-080, que o aval não emenda. O precedente do `classificar_export` também não dispensa essa lei (`app/folha/export.py:1122-1127`).

**2. Exibição de mensal substituído na tela.**

- Aval: “a tela diz qual arquivo e quando” (`x_1_aval.txt:5`).
- Regra viva: versões anteriores “NUNCA na UI -- consulta pelo HAIKU-EXPORT” (`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`).
- Corte O100: versões anteriores ficam “em silencio e fora da UI”; versão, data e hash ficam no registro interno (`app/docs/BACKLOG.md:1445`).

O TRES-RESPOSTAS dispensa o DINHEIRO item 3 para os arquivos de rescisão e preserva a regra do mensal. A exibição de metadados do mensal substituído exige explicitar essa exceção (`x_2_aval_emendado.txt:7`).

## OBSERVACAO

**1. K10 confirmado, inclusive a precedência das fontes.**

`competencia_ja_paga(..., fonte=True)` devolve uma única fonte:

- `'exportacao'`, se K6 reconhecer TXT vigente;
- `'paga_fora_do_sistema'`, se houver marca ativa;
- `None`, nos demais casos.

O `if/elif` confirma que o TXT prevalece quando ambos existem. (`app/folha/services/competencia_paga.py:23-63`).

A marca independente pode ser lida em `CompetenciaPagaForaDoSistema`, filtrando empresa, mês, ano e `ativo=True`. Seus escritores são `marcar` e `desfazer`. O aval preserva corretamente o K10 e esses escritores (`app/folha/models.py:77-99`, `app/folha/services/competencia_paga.py:94-137`).

**2. Como o `classificar_export` reconhece quem foi entregue.**

Essa leitura ocorre especificamente no tratamento da HE pendente, quando a empresa tem a trava e a janela de HE ativas. O código consulta `competencia_entregue(..., registro=True)`, percorre o conteúdo guardado, chama `partes_da_linha` e recolhe exclusivamente matrículas dos registros `10`. Compara-as ao código atual do colaborador preenchido com zeros até dez posições (`app/folha/export.py:1111-1134`).

A leitura fornece presença de um código no arquivo. O contrato precisa distinguir essa informação da identidade histórica da pessoa, conforme a L-080 (`app/docs/LEIS.md:109`).

**3. Casos de identificação no arquivo.**

| Caso | Resultado pelo código atual | O contrato precisa especificar |
|---|---|---|
| Pessoa com somente falta | Encontrada pelo registro `10` que antecede os registros `11`. | Reutilização do leitor existente. |
| Pessoa elegível sem nenhuma linha | Ausente do conteúdo, mesmo podendo ter recebido o carimbo de aprovação. | Distinguir elegibilidade, ausência de eventos e entrega efetiva. |
| Código alterado após o mensal | O código atual pode deixar de encontrar a entrega anterior. | Como comprovar a identidade histórica e tratar a ausência dessa prova. |
| Duas pessoas com o mesmo código | Ambas podem ser consideradas entregues pelo mesmo registro. | Tratamento explícito da ambiguidade. |
| Dois desligamentos da mesma pessoa com o mesmo código | O TXT mensal não identifica qual desligamento corresponde à linha. | Identidade estável por pessoa, desligamento, empresa e competência. |

Fundamento: `app/folha/export.py:215-255`, `app/folha/export.py:830-858`, `app/folha/export.py:1122-1127`, `app/folha/views.py:214-249`, `app/colaboradores/models.py:311-319`, `app/colaboradores/views.py:1574-1584`.

**4. Mensal substituído e mensal invalidado são estados distintos.**

Cada geração fica em `ExportacaoDominio`, com conteúdo, nome, hash, quantidade de linhas, data e responsável (`app/folha/models.py:105-132`, `app/folha/models.py:204-219`).

- **Substituído:** existe registro mais recente na mesma tripla, considerando data e PK. Pode não possuir `invalidada_em` nem `substituida_por` (`app/folha/models.py:151-171`, `app/folha/models.py:222-260`).
- **Invalidado:** passou pela porta `invalidar`, com motivo, data, trilha do responsável e eventual referência à substituta (`app/folha/models.py:173-201`).

Se o último arquivo foi invalidado sem substituta, K6 devolve `None`. O anterior não volta a valer (`app/folha/export.py:670-709`).

A frase do aval cobre expressamente o substituído. Falta definir o destino de quem consta exclusivamente de um arquivo invalidado sem substituta, cuja importação também pode ser desconhecida (`x_1_aval.txt:5`).

**5. Caminhos na competência do desligamento.**

Considerando satisfeitas as demais condições do contrato:

| Situação | Primeira geração | Correção de rescisão |
|---|---|---|
| Antes do mensal | Gera rescisão. | Com anterior própria e motivo. |
| Mensal vigente sem a pessoa | Gera rescisão. | Permitida nas mesmas condições. |
| Mensal vigente com a pessoa | Recusa. | Recusa. Destino indicado no aval é mensal novamente ou acerto no Domínio. |
| Pessoa somente no mensal substituído | Confirmação e motivo escrito. | Falta esclarecer se a confirmação também se aplica à correção. |
| Marca ativa de pagamento externo | Recusa. | Permitida com anterior própria e motivo, desde que ausente do mensal vigente. |
| Somente no mensal invalidado sem substituta | Indefinido. | Indefinido quanto ao tratamento desse histórico. |

Fonte das transições: `x_1_aval.txt:4-7`, `x_2_aval_emendado.txt:5-7`, `app/folha/export.py:704-709`.

**6. Competência anterior e resposta à pergunta 7.**

**Sim.** O `classificar_export` atual permite que uma pessoa desligada na competência seguinte entre no mensal anterior. A exclusão ocorre quando `data_demissao <= fim_janela`. Demissão posterior ao fim dessa janela não configura rescisão daquela competência (`app/folha/export.py:54-60`, `app/folha/export.py:981-990`).

O corte H12 estabelece precisamente esse comportamento (`app/docs/BACKLOG.md:2116`).

| Competência anterior | Destino pelo aval |
|---|---|
| Sem mensal | Mensal normal. |
| Mensal vigente sem a pessoa | Mensal gerado novamente. |
| Mensal vigente com a pessoa | Informa a entrega, sem nova geração para ela. |
| Marca externa ativa | Barra a geração. |
| Pessoa somente em versão substituída | Falta explicitar como a confirmação se relaciona com a regeneração mensal. |

A entrada no mensal permanece condicionada às demais verificações do export. Regenerá-lo não garante que a pessoa produza linhas (`app/folha/export.py:991-1109`, `app/folha/export.py:838-858`).

A correção da rescisão precisa limitar-se à competência do seu próprio registro. A competência anterior tem o caminho mensal definido pelo aval (`x_1_aval.txt:6-7`).

**7. Há caminhos possíveis de duplicação.**

- Mensal antigo contém a pessoa, foi importado e depois substituído por outro sem ela. A confirmação libera a rescisão, mas o lançamento antigo pode continuar no Domínio. O motivo escrito registra a decisão sem comprovar a retirada do pagamento anterior (`x_1_aval.txt:5`, `app/folha/models.py:204-219`).
- Rescisão gerada, seguida de reativação da pessoa. A porta de reativação limpa `data_demissao`; uma futura geração mensal pode voltar a considerá-la elegível (`app/colaboradores/services/desligamento.py:315-327`, `app/folha/export.py:54-60`).
- Geração concorrente com mensal ou marca externa. A unicidade da rescisão prevista no contrato protege contra duas rescisões vigentes, porém o mensal e a marca possuem portas próprias. A conferência precisa acontecer sob a trava de entrega existente (`x_3_contrato_antes.md:38`, `app/folha/export.py:601-622`, `app/folha/views.py:164`, `app/folha/services/competencia_paga.py:101-103`).

São casos de caminho possível pelo desenho, cuja ocorrência em produção está **[nao verificado]**.

**8. Data de início e competências 10 e 11.**

Há confirmação documental de que a 10 foi paga externamente e a 11 já foi paga (`app/docs/CORTES.md:760`, `app/docs/CORTES.md:1065`, `app/docs/CORTES.md:1350`).

O contrato precisa explicitar a aplicação da data de início também quando a competência anterior é examinada. A formulação antiga verifica apenas a data do desligamento. O recorte deve respeitar a janela da empresa (`x_3_contrato_antes.md:11-18`, `app/ponto/janelas.py:66-83`).

**9. Correção, fonte do dinheiro e cortes anteriores.**

A geração integral da pessoa, preservação da versão anterior, motivo escrito e aviso de retirada do lançamento anterior são coerentes com o escritor único e a trilha exigida pela casa (`x_2_aval_emendado.txt:7`, `CLAUDE.md:26-28`).

A correção deve exigir anterior do mesmo desligamento. Uma rescisão de outro desligamento da pessoa não comprova o direito à exceção (`x_3_contrato_antes.md:34-38`).

Os demais cortes relevantes foram localizados:

- K6 por empresa e competência (`app/docs/CORTES.md:604`).
- K10 e cadastro de pagamento externo (`app/docs/CORTES.md:748`, `app/docs/CORTES.md:760`).
- HE retém somente a pessoa, com a extensão para desligados autorizada pelo TRES-RESPOSTAS (`app/docs/CORTES.md:857`, `x_2_aval_emendado.txt:6`).
- Gerar TXT não fecha a competência para o administrador (`app/docs/CORTES.md:1047-1061`).

A fonte lavrada permanece obrigatória pela L-002 e L-095. O arredondamento das diferenças de 0,6 minuto deve compartilhar a autoridade existente, conforme o contrato e a LEI-AKITA (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:115`, `app/folha/export.py:400-416`).

**10. Escopo, Proibido, Pronto, vez e teto.**

O aval da etapa 2 está disponível na cópia. Ele dispensa a medição da ENTRADA-DE-OBRA item 2 por ser pedido de produto, dispensa a espera pelo contador e condiciona a nova porta à aprovação do contrato (`app/docs/CORTES.md:2193`).

- **Proibido:** preservação do K10, do mensal e da vez está alinhada aos cortes e ao escopo literal do aval (`CLAUDE.md:31-32`, `app/docs/CORTES.md:2193`).
- **Pronto:** atualizar o contrato e marcar a parada como respondida é coerente com a etapa documental. A marca deve identificar o aval que respondeu (`.claude/skills/paradas-e-avais/SKILL.md:53-54`).
- **Vez e teto:** permanecem as duas fatias de duas voltas autorizadas no anexo anterior (`x_2_aval_emendado.txt:9`).
- **Antes do construtor:** continuam devidos o dossiê, o censo de escritores e leitores, a matriz de transições com RED e o rito de mão única (`.claude/skills/fila-e-dossie/SKILL.md:32-35`, `CLAUDE.md:163-177`).

O registro documental remanescente é compatível com `PROCUREI`, `OMITI`, `ATALHO` e a continuidade da fila. As duas divergências identificadas exigem a devolução prevista pelo próprio aval (`x_1_aval.txt:11-15`).

## NAO VERIFICADO

- Registro do RESCISAO-TRAVA-POR-PESSOA-2612-1315 e do TRES-RESPOSTAS-2612-1245 na documentação da cópia. Os textos foram examinados pelos anexos fornecidos.
- Conteúdo efetivamente importado no Domínio, pagamentos individuais, marcas atualmente ativas e ocorrência real de códigos duplicados ou alterados.
- Validação independente dos nove casos de divergência, do ensaio refeito com dados lavrados e do impacto declarado de zero minutos.
- Atualização do contrato e registro da parada das 13:05 como respondida.

Esses itens permanecem **[nao verificado]**.

## 26/12 13:37 · sessao 3c8cd27ef200 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e suite | onde: app/core/views_ia.py:1060

- **W-1** — Restauração imediata e porta exclusivamente POST. REDs `test_restaura_conversa_imediatamente_com_fetch_pendente` e `test_perguntar_so_aceita_post`. Mutantes: reintroduzir a restauração via fetch ou aceitar o GET da marca. app/templates/core/_copiloto.html:155, app/core/views_ia.py:986, app/core/tests/test_smoke_clique_ia_perguntar.py:272, app/core/tests/test_ia_catalogo_chat.py:760.
- **W-2** — Conversa preservada integralmente e consultas transitórias fora do armazenamento. Mutante: gravar incondicionalmente a pergunta e a resposta. app/core/tests/test_smoke_clique_ia_perguntar.py:313.
- **W-3** — TestCase com usuário real, JSON corrigido e auditoria conferida. **Achado:** a regra de produção já existe na BASE, portanto o teste atualizado não tem RED de produção contra ela. Mutantes: retirar `transitorio`, retirar a auditoria ou gravá-la na resposta normal. app/core/views_ia.py:1060, app/core/tests/test_ia_demora_nao_e_indisponivel.py:30.
- **W-4** — Aviso condicionado à falta de permissão. RED `test_link_do_conselho_chega_ao_json`. Mutante: retirar `if not pode_editar`. app/core/ia_catalogo.py:510, app/core/tests/test_ia_catalogo_chat.py:571.
- **W-5** — Expectativa corrigida para `['maria', 'João Reis']`. Mutante: guardar os termos originais em `_pedido_canonico`. app/core/tests/test_ia_catalogo.py:124, app/core/ia_catalogo.py:981.

REDs, mutantes e suite [nao verificado]. [nao verificado]

## 26/12 13:14 · sessao 7a94f80a1947 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e resolver incompatibilidade do selo externo ao lote A | onde: app/core/tests/test_ia_demora_nao_e_indisponivel.py:10,32,54,64

As alterações de V-1 a V-13 estão nos nove arquivos autorizados. A incompatibilidade remanescente está em um teste fora de `ARQUIVOS`, que exige o JSON anterior sem `transitorio` e usa `SimpleTestCase`, embora V-2 passe a exigir auditoria estrita com escrita no banco. [nao verificado]

## Decisões e RED-CERTO

| Decisão | Cura | RED esperado e mutante |
|---|---|---|
| V-1 | Permissão antes do desempate e busca restrita às referências ainda visíveis. `app/core/views_ia.py:946-982` | `test_ia_catalogo_chat.py:603,618`. Mutantes que antecipam a busca à permissão ou retiram o recorte de visibilidade. |
| V-2 | Auditoria estrita das falhas de interpretação, transporte, envelope e permissão. `app/core/views_ia.py:1000-1003,1059-1088` | `test_ia_catalogo_chat.py:633,667`. Mutantes que retiram a auditoria de cada fronteira ou sua propagação estrita. |
| V-3 | Recusa de arquivo conhecido reaproveita a montagem dos parâmetros auditáveis. `app/core/ia_catalogo.py:935-975`, `app/relatorios/views.py:1554-1571` | `test_ia_catalogo_arquivo.py:534`. Mutante que volta a registrar somente assunto e formato. |
| V-4 | O servidor declara `transitorio` e a tela decide a persistência por esse campo. `app/core/views_ia.py:942-943,1067-1074`, `app/templates/core/_copiloto.html:253-254` | `test_smoke_clique_ia_perguntar.py:272,343`. Mutantes que retiram a marca ou restauram a decisão pelo motivo. |
| V-5 | Limpeza do legado por arquivo ou marca obtida do servidor. As três chaves de sessão foram versionadas. `app/templates/core/_copiloto.html:156-184`, `app/core/views_ia.py:904-905,993-999`, `app/core/ia_catalogo.py:40` | `test_smoke_clique_ia_perguntar.py:272`, `test_ia_catalogo_chat.py:692,748`, `test_ia_catalogo_arquivo.py:562`. Mutantes que retiram a limpeza pela marca ou restauram qualquer chave antiga. |
| V-6 | Recortes desconhecidos ou invisíveis são recusados. Os reconhecidos usam valores cadastrais. Nomes resolvidos são canonizados e CPF ambíguo conserva apenas referências autorizadas para o desempate. `app/core/ia_catalogo.py:979-1008,1038-1051,1100-1109` | `test_ia_catalogo_chat.py:703,754,778`. Mutantes que guardam o recorte digitado, aceitam universo vazio ou conservam CPF na pendência. |
| V-7 | A validação recusa filtros nulos antes dos leitores. `app/core/ia_catalogo.py:845-865` | `test_ia_catalogo_chat.py:737`. Mutante que restaura o descarte silencioso de valores nulos. |
| V-8 | A frase informa quantos afastamentos estão abertos e até quando seus dias foram contados, independentemente das colunas. `app/core/ia_catalogo.py:219-242,283-287` | `test_ia_catalogo_arquivo.py:573`. Mutantes que retiram a declaração ou contam os dias futuros dos afastamentos abertos. |
| V-9 | A lista de assuntos depende de `diz_os_assuntos=True`. O teste anterior de 44h foi invertido. `app/core/views_ia.py:1100-1102` | `test_ia_catalogo_chat.py:546`. Mutantes que acrescentam a lista incondicionalmente ou ignoram a marca positiva. |
| V-10 | O link de leitura abre o vínculo analisado no plano de folgas, inclusive encerrado. `app/core/ia_catalogo.py:504-520` | `test_ia_catalogo.py:1398`. O teste segue o GET como usuário somente com `ver_escalas`. Mutante que restaura o link à lista de escalas vigentes. |
| V-11 | `pede_relatorio` reconhece o vocabulário solicitado e conserva a precedência da ação com anexo. `app/core/intake.py:212-221` | `test_ia_catalogo_chat.py:132,557`. Mutantes que retiram as palavras novas ou a distinção da ação com anexo. |
| V-12 | Varredura das fronteiras, leitores e valores persistidos, detalhada abaixo. | Testes de permissão, auditoria, canonização e persistência das V-1 a V-7. Seus mutantes exercitam cada fronteira. | [nao verificado]
| V-13 | Retirada de `avisos` da projeção de saldos. A antiga asserção desse campo saiu. `app/core/ia_catalogo.py:328-334`, `app/core/tests/test_ia_catalogo.py:391` | `test_ia_catalogo_chat.py:764`. Mutante que recoloca `avisos` na projeção. |

**Execução dos REDs, mutantes e suíte inteira:** [nao verificado]. [nao verificado]

## Varredura V-12

### Retornos das portas

| Caminho | Auditoria e persistência |
|---|---|
| Metadados da marca | GET autenticado com a permissão da IA. Não recebe pergunta. `app/core/views_ia.py:993-999` |
| Usuário sem ação da IA | Auditoria estrita e `transitorio=True`. `app/core/views_ia.py:1000-1003` |
| Pergunta vazia | Recusa 400. `app/core/views_ia.py:1004-1006` |
| Confirmação, cancelamento e lançamento anteriores | Conservam os caminhos das ações existentes, conforme item 4 do aval. `app/core/views_ia.py:1008-1051` |
| Desempate | Permissão e visibilidade reavaliadas, auditoria e retorno transitório. `app/core/views_ia.py:946-982` |
| Demora | Auditoria e retorno transitório. `app/core/views_ia.py:1063-1067` |
| Serviço fora | Auditoria e retorno transitório. `app/core/views_ia.py:1069-1070` |
| Envelope inválido | Auditoria e retorno transitório. `app/core/views_ia.py:1071-1074` |
| Catálogo sem pedido | Auditoria e retorno transitório. `app/core/views_ia.py:1075-1088` |
| Catálogo com pedido | Auditoria de resposta, recusa ou esclarecimento e retorno transitório. `app/core/ia_catalogo.py:1010-1137`, `app/core/views_ia.py:942-943,1089-1096` |
| Chat anterior | Resposta sem nova trilha do catálogo. `app/core/views_ia.py:1097-1105` |
| Arquivo sem permissão | Auditoria estrita antes do 403. `app/relatorios/views.py:1558-1566` |
| Arquivo desconhecido ou formato inválido | Auditoria estrita antes do 404. `app/relatorios/views.py:1567-1571` |
| Consulta recusada no clique | Auditoria pelo catálogo antes do 403. `app/relatorios/views.py:1573-1577` |
| PDF e CSV | Auditoria estrita anterior à geração e proteção `never_cache`. `app/relatorios/views.py:1547,1573-1584` |

### Leituras de pessoas

| Leitor | Universo |
|---|---|
| Resolução inicial | `get_colaboradores_visiveis` após autorização. `app/core/ia_catalogo.py:1025-1051` |
| Desempate | Visíveis cruzados com referências oferecidas. `app/core/views_ia.py:960-975` |
| Busca nominal e por referências | Queryset previamente autorizado. `app/core/ia_catalogo.py:991-1007` |
| Nomes parecidos | Mesmo queryset autorizado. `app/core/ia_catalogo.py:1093-1096` |
| Ausências | IDs das pessoas autorizadas. `app/core/ia_catalogo.py:190-214` |
| Férias | Pessoas autorizadas no leitor oficial. `app/core/ia_catalogo.py:299-302,328-329` |
| Escalas | IDs das pessoas autorizadas. `app/core/ia_catalogo.py:360-383` |
| Cadastro | Seleção sobre pessoas autorizadas. `app/core/ia_catalogo.py:448-451` |
| Conselho de escala | Propositor, diagnóstico e vínculo da pessoa autorizada. `app/core/ia_catalogo.py:475-477,504-505,547` |
| Conselho de férias | Leitor da própria pessoa e colegas novamente recortados por visibilidade. `app/core/ia_catalogo.py:569-586` |
| Arquivo | Reexecução da consulta com o usuário do clique. `app/relatorios/views.py:1573-1577` |

As buscas das ações e dos relatórios anteriores têm percursos próprios, inclusive leituras diretas de `Colaborador`. Estão fora da cura do catálogo pelo limite expresso do aval, item 4. `app/core/views_ia.py:269,354,484,567,632,690,766,814,847,892,1116,1138,1170,1199`, `app/relatorios/views.py:385,474,528,783,854,887,959,1156,1181,1270,1597`.

### Valores guardados e transportados

| Valor | Fechamento |
|---|---|
| Assunto | Chaves declaradas em `CATALOGO`. `app/core/ia_catalogo.py:831-842` |
| Tipo | Cadastro vigente ou categoria médica reconhecida. `app/core/ia_catalogo.py:657-671,1031-1036` |
| Situação | Valores declarados pelos assuntos. `app/core/ia_catalogo.py:41-44,861-865` |
| Dias | Inteiro na faixa declarada. `app/core/ia_catalogo.py:854-859` |
| Período | Datas resolvidas e serializadas. `app/core/ia_catalogo.py:47-114,876-877` |
| Saída | Enumeração fechada. `app/core/ia_catalogo.py:39,866-868` |
| Colunas | Seleção autorizada e disponível. `app/core/ia_catalogo.py:878-886` |
| Posto, praça e empresa | Nome cadastral ou ID reconhecido dentro do universo visível. `app/core/ia_catalogo.py:1038-1051` |
| Nome resolvido | Nome do cadastro. `app/core/ia_catalogo.py:979-985` |
| Nome ainda ambíguo | Palavras efetivamente utilizadas pela busca. CPF ambíguo conserva referências dos candidatos. `app/core/ia_catalogo.py:979-985,1100-1109`, `app/core/busca.py:63-64,143-150` |
| Escolhas e referências | IDs revalidados no recorte autorizado. `app/core/ia_catalogo.py:1052-1089` |
| Sessão e continuidade | Escritor único guarda o pedido canonizado e devolve esse pedido ao modelo. `app/core/views_ia.py:915-934,1052-1056` |
| Auditoria | Escritor único `_auditar`, com campos reconhecidos e `estrito=True`. `app/core/ia_catalogo.py:889-905,914-975` |
| Log técnico | Classe da exceção e duração. `app/core/views_ia.py:1063-1064` |
| Pergunta original | Segue pela ponte existente, com saneamento do histórico anterior marcado. A persistência no navegador depende do campo `transitorio`. `app/core/views_ia.py:78-112,1053-1056`, `app/templates/core/_copiloto.html:253-254` |

## Achado remanescente

`app/core/tests/test_ia_demora_nao_e_indisponivel.py:10,24,32,54,64` precisa acomodar duas exigências novas do aval:

- O retorno de falha contém `transitorio=True`.
- A auditoria estrita passa a ser obrigatória, inclusive nesses cenários simulados.

O arquivo está fora da lista autorizada. A incompatibilidade permanece para o Code, respeitando o teto desta última volta. O resultado efetivo da suíte está [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=portas do catálogo; testemunha=RBAC, leitores oficiais e auditoria existente; RED=testes acima; quem-mais-le=chat, arquivo, navegador e mensageria; juízes novos=0; padrão=Policy Enforcement Point. `app/docs/GLOSSARIO.md:33`

Conferência estática realizada com AST dos oito arquivos Python, análise sintática do JavaScript alterado e `git diff --check`. Certificação funcional e incidência em produção [nao verificado].

## 26/12 13:08 · sessao 46714c4e88f1 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de confronto diario na sombra | onde: app/ponto/services/fechamento.py:1283-1289,1389-1506

## 1. As nove pessoas

A conta fecha em **nove pessoas com divergência nos eventos-horas do TXT**, sendo cinco na competência 10, duas na 11 e duas na 12. Fonte: x_1, linhas individuais abaixo, e x_3, seção de diferenças ainda sem explicação.

Os valores absolutos de D e M não foram impressos por x_2. O dado disponível é M menos D. Os valores absolutos ficam [a medir].

| Pessoa | Competência | Recorte | Rubrica | D (min) | M (min) | Linha de x_1 |
|---|---|---|---|---:|---:|---|
| col863 | 202610 | 21/09–16/10 | Atraso | [a medir] | D + 0,60 | `col863 ... DM.evento.atraso_diurno=0.60` |
| col946 | 202610 | 21/09–10/10 | Atraso e saída | [a medir] | D + 60,00 | `col946 ... DM.evento.atraso_diurno=60.00` |
| col963 | 202610 | 21/09–20/10 | Atraso e saída | [a medir] | D + 6,60 | `col963 ... DM.evento.atraso_diurno=6.60` |
| col963 | 202610 | 21/09–20/10 | Intrajornada | [a medir] | D − 120,00 | `col963 ... DM.evento.intrajornada_diurna=-120.0` |
| col855 | 202610 | 21/09–20/10 | Intrajornada | [a medir] | D − 120,00 | `col855 ... DM.evento.intrajornada_diurna=-120.0` |
| col951 | 202610 | 21/09–17/10 | HE feriado | [a medir] | D + 441,00 | `col951 ... DM.evento.hora_extra_feriado_diurna=441.00` |
| col909 | 202611 | 21/10–18/11 | Atraso | [a medir] | D + 0,60 | `col909 ... DM.evento.atraso_diurno=0.60` |
| col967 | 202611 | 21/10–10/11 | Atraso | [a medir] | D + 0,60 | `col967 ... DM.evento.atraso_diurno=0.60` |
| col924 | 202612 | 21/11–18/12 | Atraso | [a medir] | D + 0,60 | `col924 ... DM.evento.atraso_diurno=0.60` |
| col935 | 202612 | 21/11–15/12 | Atraso | [a medir] | D + 0,60 | `col935 ... DM.evento.atraso_diurno=0.60` |

São nove pessoas e dez ocorrências de divergência em eventos-horas, porque col963 tem duas. As referências são identificadas pelo conteúdo das linhas do anexo x_1 fornecido.

### Outros campos divergentes das mesmas pessoas

| Pessoa | Campo | M − D, minutos | Linha de x_1 |
|---|---|---:|---|
| col863 | Horas trabalhadas | +20,40 | `col863 ... DM.horas_trabalhadas=20.40` |
| col946 | Horas trabalhadas | −60,00 | `col946 ... DM.horas_trabalhadas=-60.0` |
| col946 | Atraso na entrada | +30,60 | `col946 ... DM.horas_atraso=30.60` |
| col946 | Saída antecipada | +29,40 | `col946 ... DM.horas_saida_antecipada=29.40` |
| col963 | Horas trabalhadas | −120,60 | `col963 ... DM.horas_trabalhadas=-120.60` |
| col963 | Saída antecipada | +6,60 | `col963 ... DM.horas_saida_antecipada=6.60` |
| col855 | Horas trabalhadas | −120,00 | `col855 ... DM.horas_trabalhadas=-120.00` |
| col951 | HE100 e seu subconjunto HE100 feriado | +441,00 cada | `col951 ... DM.horas_extras_100=441.00,DM.horas_extras_100_feriado=441.00` |

A divergência de col951 aparece em dois campos porque a HE de feriado integra a HE100 total. O exportador subtrai o subconjunto para obter a HE100 normal. `app/folha/export.py:437-457`.

Considerando todos os campos comparáveis de x_1, há **16 pessoas com algum DM diferente de zero**. As outras sete são col126, col457, col473, col576, col726, col746 e col954. Esta última possui divergência em falta posterior à demissão, tratada separadamente em x_3. Fonte: x_1, respectivas linhas individuais.

## 2. De onde nasce cada número

### D — dia lavrado

1. O fechamento reúne os períodos calculados pelo motor, a classificação das folgas trabalhadas, os órfãos, as faltas, os atrasos, os créditos e os mapas da grade. Entrega esses insumos ao escritor `lavrar()`. `app/ponto/services/fechamento.py:1469-1506`.
2. `lavrar()` distribui os valores pelo dia da jornada publicado pelo motor. Converte os minutos dos períodos em horas e acumula as rubricas em cada dia. `app/ponto/services/dia_pago.py:108-119,184-197,233-311`.
3. Constrói os objetos `DiaPago` e substitui as linhas existentes daquela competência e versão. O carimbo `lavrado_em` representa a última lavratura registrada. `app/ponto/services/dia_pago.py:354-383`; `app/ponto/models.py:385`.
4. A leitura rescisória determina o início da competência e a demissão inclusive. `soma_do_periodo()` soma os campos diários desse intervalo. `app/folha/services/rescisao.py:12-16`; `app/ponto/services/dia_pago.py:836-874`.

### M — fechamento em memória

1. `fechamento_lido()` chama `recalcular_fechamento_mes()` com `somente_leitura=True` e `retornar_objeto=True`. `app/ponto/services/fechamento.py:2277-2285`.
2. A apuração consulta a janela mensal, as batidas, as células, os vínculos, os feriados e as ausências do período. `app/ponto/services/fechamento.py:829-953`.
3. O resultado do motor alimenta os campos mensais, com arredondamento individual por campo. `app/ponto/services/fechamento.py:1233-1289`.
4. A leitura retorna o objeto mensal destacado, antes da persistência. A própria leitura pode devolver o gravado quando a competência está guardada. `app/ponto/services/fechamento.py:802-820,1389-1395`.

**D e M nascem das mesmas peças do motor quando apurados no mesmo ato.** A comparação feita por x_2 confronta a distribuição diária anteriormente persistida com uma leitura mensal realizada posteriormente. `app/ponto/services/fechamento.py:1463-1506`; x_2, funções `ler_diario()` e `ler_memoria()`.

### 2.1. Achado demonstrável — arredondamento da rubrica de atraso

A lavratura guarda os campos de horas com precisão de ponto flutuante. O leitor D soma esses campos sem arredondar cada dia. `app/ponto/models.py:331-342`; `app/ponto/services/dia_pago.py:184-197,869-874`.

M arredonda separadamente:

- `horas_atraso` para duas casas decimais.
- `horas_saida_antecipada` para duas casas decimais.

`app/ponto/services/fechamento.py:1286-1287`.

O evento 8069 soma os dois componentes. `app/folha/export.py:400-416,465-466`.

Consequentemente, x_2 confronta duas ordens de operação:

- D: arredondamento da soma dos dois componentes brutos.
- M: soma dos dois componentes previamente arredondados.

Fonte: x_2, funções `projetar_diario()`, `valores_da_fonte()` e `em_minutos()`.

Nas linhas de **col863, col909, col924, col935 e col967**, os componentes individuais não apresentam divergência na precisão comparada, mas o evento composto apresenta +0,60 minuto. Isso demonstra a diferença de ordem de arredondamento na representação agregada desses cinco eventos. A igualdade dos insumos brutos por dia permanece [a medir]. Fonte: x_1, cinco linhas individuais citadas.

O tamanho dessa diferença de composição pode chegar a 0,01 hora, ou **0,60 minuto**. A operação pode produzir o mesmo efeito em desligamentos novos. `app/ponto/services/fechamento.py:1286-1287`; `app/folha/export.py:416`.

### 2.2. Demais pontos de divergência

| Ponto | Como D e M podem divergir | Magnitude possível | Pode voltar em desligado novo? |
|---|---|---|---|
| Precisão | M arredonda campos mensais individualmente. D acumula a precisão diária. Existe também arredondamento em duas etapas de horas trabalhadas. `app/ponto/services/dia_pago.py:869-874`; `app/ponto/services/fechamento.py:1264-1269,1286-1289` | 0,60 min na composição do atraso ou no duplo arredondamento identificado. | Sim, pela mesma ordem de operações. |
| Corte na demissão | D exclui os dias posteriores. M ainda pesquisa órfãos e faltas pela janela mensal inteira. `app/folha/services/rescisao.py:12-16`; `app/ponto/services/fechamento.py:1048-1055,1181-1183` | Soma dos minutos apurados nos dias posteriores. x_1 mede, por exemplo, 439,80 min de falta posterior. | Sim, quando houver fatos posteriores dentro da competência. |
| Feriado | O motor lê o cadastro de feriados vigente na apuração. A classificação de folga também consulta `feriado_vira_folga()`. Uma alteração retroativa pode coexistir com a célula histórica. `app/ponto/services/fechamento.py:829-840,898-901`; `app/ponto/calculador/regras.py:418-450`; `app/ponto/services/cadastro_futuro.py:70-96` | Pode alterar a rubrica de toda a jornada. Os 441 min de col951 são compatíveis com essa magnitude. Causa específica [a medir]. | Sim, se houver mudança retroativa de calendário ou de sua classificação. |
| Célula regenerada | A regeneração reescreve o DNA e conserva somente a versão imediatamente anterior. A apuração posterior pode usar marcos diferentes daqueles existentes na lavratura. `app/escala/models.py:1855-1889`; `app/ponto/portas/celula.py:364-379,506-614` | Pode mudar minutos de pontualidade, HE, intervalo e a classificação de uma jornada inteira. | Sim, se houver regeneração entre os atos de apuração. |
| Ausência ou decisão posterior | O fechamento lê ausências aprovadas, justificativas, créditos por dia e decisões vigentes de HE. `app/ponto/services/fechamento.py:891-954,1283-1289`; `app/ponto/motor_calculo_v2.py:1640-1664,1685-1731` | Desde os minutos de um crédito parcial até a liberação ou supressão de um período inteiro. A intrajornada depende ainda do intervalo mínimo e do intervalo efetivamente considerado. `app/ponto/motor_calculo_v2.py:2129-2157,3198-3231` | Sim, se uma decisão posterior modificar os insumos antes de existir nova lavratura correspondente. |
| Turno que cruza a demissão ou meia-noite | A jornada pertence ao dia de início publicado pelo juiz. Uma mudança de pareamento ou atribuição pode deslocar a rubrica entre dias ou para fora do recorte. `app/docs/LEIS.md:119`; `app/ponto/motor_calculo_v2.py:2765-2851`; `app/ponto/services/dia_pago.py:108-119` | Até o valor integral do período cuja atribuição mudou. O limite específico depende das batidas e marcos. | Sim, nas jornadas que atravessam as fronteiras do recorte. |

O dado x_1 informa uma batida de cauda atribuída a jornada iniciada até a demissão, no universo de 363 pessoas. A identidade dessa pessoa e sua relação com os nove casos estão [a medir]. Fonte: x_1, `A_FATOS_POSTERIORES`.

### 2.3. Situação individual das causas

| Pessoa | Achado |
|---|---|
| col909, col967, col924, col935 | Ordem de arredondamento do evento composto demonstrada. Dia e igualdade dos minutos brutos [a medir]. |
| col863 | Mesmo efeito de arredondamento no atraso. A diferença adicional de +20,40 min trabalhados permanece [a medir]. |
| col946 | Alteração de 60 min trabalhados, acompanhada de 60 min de desconto de pontualidade. Dia e insumo responsável [a medir]. |
| col963 | Alteração de intrajornada, trabalho e saída antecipada. Dia e insumo responsável [a medir]. |
| col855 | Alteração simultânea de −120 min trabalhados e −120 min de intrajornada. Dia, intervalo e classificação responsável [a medir]. |
| col951 | Alteração de +441 min na classificação de HE feriado. Dia, calendário, célula e decisão responsável [a medir]. |

Fonte: x_1, linhas individuais das nove pessoas; `app/ponto/services/fechamento.py:1233-1289`.

Pela L-099, a atribuição de dono aos casos ainda pendentes depende de demonstrar se houve divergência estrutural ou alteração dos fatos de cadastro e batidas. `app/docs/LEIS.md:124`.

## 3. Sonda para a sombra

O objeto retornado por M possui totais mensais. Para obter os dias, a sonda captura os insumos da própria passada do fechamento e chama o escritor real `lavrar()`, interrompendo-o imediatamente antes da persistência. Assim obtém a projeção diária dos insumos de M e pode reconciliá-la com os valores mensais efetivamente retornados. `app/ponto/services/fechamento.py:1395,1470-1506`; `app/ponto/services/dia_pago.py:354-383`.

O cadastro `Feriado` carece de campo próprio de criação. A sonda consulta o carimbo da trilha de criação, quando existente, e informa sua ausência. `app/core/models.py:5-30,285-307`; `app/core/views_config.py:83-94,135-153`.

O envelope é o mesmo de x_2, com tenant `juliani`, banco `sombra`, role `leitor`, proteção somente leitura e código montado em modo `ro`. `bin/sonda_leitura.sh:142-180,235-240`.

A sonda está preparada para execução nesse envelope. Execução, duração efetiva e resultados [a medir].

```python
import contextlib
import datetime
import json
import linecache
import logging
import multiprocessing as mp
import signal
import sys
import time
from collections import defaultdict
from decimal import Decimal
from types import SimpleNamespace

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from chamados.models import DecisaoPergunta
from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab
from core.models import Feriado, LogAuditoria
from escala.models import CelulaDia
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    _ciclo_do_colab,
    _feriado_no_mensal,
    datas_falta_janela,
    eventos_do_fechamento,
    eventos_do_fechamento_da_competencia,
    feriado_12x36_em_dobra,
)
from folha.services.rescisao import periodo_da_rescisao
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago,
    FechamentoMensal, Justificativa,
)
from ponto.services.dia_pago import (
    CAMPOS_DIA, CAMPOS_GRADE,
    lavrar, linhas_do_periodo, por_dia_da_grade, soma_do_periodo,
)
from ponto.services.fechamento import (
    fechamento_lido, recalcular_fechamento_mes,
)
from ponto.turnos import (
    _q_cobertura, ausencias_do_periodo, batidas_apuraveis,
    dia_das_batidas, turnos_do_colab,
)

# Escopo exclusivamente desta sonda:
# x_1, linhas individuais das nove pessoas.
ALVOS = {
    863: ("2026-09-21", "2026-10-16", 202610),
    946: ("2026-09-21", "2026-10-10", 202610),
    963: ("2026-09-21", "2026-10-20", 202610),
    855: ("2026-09-21", "2026-10-20", 202610),
    951: ("2026-09-21", "2026-10-17", 202610),
    909: ("2026-10-21", "2026-11-18", 202611),
    967: ("2026-10-21", "2026-11-10", 202611),
    924: ("2026-11-21", "2026-12-18", 202612),
    935: ("2026-11-21", "2026-12-15", 202612),
}

EVENTOS = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
)

METRICAS = CAMPOS_DIA + tuple("evento." + e for e in EVENTOS)
ATRASO = "evento.atraso_diurno"

AGORA = timezone.now()
LIMITE = time.monotonic() + 590
LIMITE_PESSOA = 60
NAO_VERIFICADO = "[nao verificado]"


class Sumidouro:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def referencia(arquivo, linha):
    if arquivo.startswith("/app/"):
        return "app/" + arquivo[len("/app/"):] + f":{linha}"
    return arquivo.rsplit("/", 1)[-1] + f":{linha}"


def erro_seguro(exc):
    tb = exc.__traceback__
    ultimo = "sonda.py:0"
    ultimo_app = None
    while tb:
        ultimo = referencia(tb.tb_frame.f_code.co_filename, tb.tb_lineno)
        if ultimo.startswith("app/"):
            ultimo_app = ultimo
        tb = tb.tb_next
    return type(exc).__name__ + "@" + (ultimo_app or ultimo)


class RegistroSeguro(logging.Handler):
    def __init__(self):
        super().__init__()
        self.locais = []

    def emit(self, registro):
        if registro.exc_info or registro.levelno >= logging.ERROR:
            self.locais.append(
                referencia(registro.pathname, registro.lineno)
            )


# Mesmo tratamento de logs de x_2.
REGISTRO = RegistroSeguro()
for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True

raiz = logging.getLogger()
raiz.handlers.clear()
raiz.addHandler(REGISTRO)
raiz.setLevel(logging.WARNING)


def serializar(v):
    if isinstance(v, datetime.datetime):
        if timezone.is_aware(v):
            return timezone.localtime(v).isoformat()
        return v.isoformat()
    if isinstance(v, (datetime.date, datetime.time)):
        return v.isoformat()
    if isinstance(v, Decimal):
        return str(v)
    raise TypeError("tipo_de_saida_nao_permitido")


def emitir(dados):
    print(
        json.dumps(dados, default=serializar, ensure_ascii=False),
        flush=True,
    )


def bruto_minutos(campo, valor):
    """Unidade de exibição diária, sem arredondamento de centésimo de hora."""
    if valor is None:
        return None
    fator = 1 if campo in CAMPOS_GRADE else 60
    return round(float(valor) * fator, 6)


def minutos_x2(campo, valor):
    """Mesma precisão usada por x_2 para comparar os totais."""
    if valor is None:
        return None
    arredondado = Decimal(str(round(float(valor), 2)))
    if campo in CAMPOS_GRADE:
        return arredondado
    return arredondado * 60


def valores(objeto, leitor_eventos):
    if objeto is None:
        return {}
    v = {k: getattr(objeto, k, None) for k in CAMPOS_DIA}
    eventos = dict(leitor_eventos(objeto))
    v.update({
        "evento." + e: eventos.get(e, 0)
        for e in EVENTOS
    })
    return v


def namespace(c, mes, ano, campos):
    return SimpleNamespace(
        colaborador=c, mes=mes, ano=ano, **campos
    )


def leitor_diario_de_eventos(c, mes, ano):
    # Mesma escolha de eventos_do_fechamento_da_competencia.
    # app/folha/export.py:388-397,1192-1197
    if _feriado_no_mensal(mes, ano, c.empresa_id):
        return eventos_do_fechamento

    ciclo = _ciclo_do_colab(c, mes, ano)
    dobra = feriado_12x36_em_dobra(c, mes, ano)

    def ler(objeto):
        return eventos_do_fechamento(
            objeto,
            tipo_ciclo=ciclo,
            feriado_12x36_em_dobra=dobra,
        )

    return ler


def ler_D(c, ini, dem):
    # Mesma verificação de cobertura de x_2.
    # app/ponto/services/dia_pago.py:836-940
    somas, sem_lavra, sem_apuracao = soma_do_periodo([c], ini, dem)
    if c.pk in sem_lavra:
        return None, "sem_lavratura"
    if c.pk in sem_apuracao:
        return None, "sem_apuracao"
    if c.pk not in somas:
        return None, "sem_linha_diaria"

    grade = grade_da_celula(c, ini, dem)
    esperados = set().union(*(set(m) for m in por_dia_da_grade(grade)))
    esperados.update(datas_falta_janela(c, ini, dem))
    esperados.update(
        t.data_turno
        for t in turnos_do_colab(c, ini, dem, ate=AGORA)
        if t.entrada is not None
        and t.saida is not None
        and not t.aberto
    )
    presentes = set(linhas_do_periodo(c, ini, dem))

    if esperados - presentes:
        return None, "dia_esperado_sem_lavra"

    return somas[c.pk], None


def conferir_ganchos():
    # Guardas específicas da cópia lida.
    # Falha fechada se a posição do código mudar.
    arquivo_m = recalcular_fechamento_mes.__code__.co_filename
    arquivo_d = lavrar.__code__.co_filename

    if "leitura[colab.pk] = _forma_da_leitura" not in (
        linecache.getline(arquivo_m, 1395)
    ):
        raise RuntimeError("gancho_mensal_mudou")

    if linecache.getline(arquivo_d, 380).strip() != (
        "with transaction.atomic():"
    ):
        raise RuntimeError("gancho_lavra_mudou")

    if ".delete()" not in linecache.getline(arquivo_d, 381):
        raise RuntimeError("persistencia_lavra_mudou")


def ler_M(c, mes, ano):
    capturado = {}

    # app/ponto/services/fechamento.py:1389-1395
    codigo = recalcular_fechamento_mes.__code__

    def observar(frame, evento, arg):
        if evento == "line" and frame.f_lineno == 1395:
            if frame.f_locals["colab"].pk == c.pk:
                capturado.update(frame.f_locals.copy())
        return observar

    def selecionar(frame, evento, arg):
        if frame.f_code is codigo:
            return observar
        return None

    anterior = sys.gettrace()
    sys.settrace(selecionar)
    try:
        with transaction.atomic():
            mensal = fechamento_lido(c, mes, ano, agora=AGORA)
            transaction.set_rollback(True)

        if mensal is None:
            capturado.clear()

            # Fallback diagnóstico de x_2, ainda somente leitura.
            with transaction.atomic():
                mensal = recalcular_fechamento_mes(
                    mes, ano,
                    colaborador_ids=[c.pk],
                    somente_leitura=True,
                    retornar_objeto=True,
  

[truncado em 20000 de 41377 caracteres]

## 26/12 13:05 · sessao 5f12f09655ae · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: Ronald aprovar contrato e emenda da retenção individual | onde: app/ponto/registro_batida.py:229

## 1. HOJE

O caminho da batida possui cinco etapas.

| Etapa | Natureza e transação | Onde |
|---|---|---|
| Receber o toque | API valida e interpreta a marcação. | `app/api/views_core.py:386,654` |
| Gravar a batida | Fato. `registrar_batida` grava pelo escritor único, hoje sem atomic externo próprio. | `app/ponto/registro_batida.py:171,229` |
| Julgar turno e célula | Cálculo síncrono pelo núcleo e cartório, com transações próprias e travas de Empresa e Colaborador. | `app/ponto/signals.py:19,167,245` · `app/ponto/services/cartorio.py:1072,1090` |
| Calcular dinheiro do dia e mês | `on_commit` executado inline em autocommit. Mensal e rubricas diárias são lavrados pelo mesmo escritor, em transação própria. | `app/ponto/services/fechamento.py:1122,1465,2430,2457` |
| Foto e resposta | Foto é fato, anexado posteriormente à batida. Ainda há tratamento de anomalias, geofence e cobranças antes da resposta. O APK também pode enviar foto em POST separado. | `app/api/views_core.py:738-828` · `app/ponto/registro_batida.py:460` |

As duas cascas da API têm acesso ao escritor de batida. A porta web também delega o registro ao serviço existente. `app/api/urls.py:67` · `app/api/urls_core.py:14` · `app/ponto/views.py:366`

**Tempos disponíveis:**

- Medida histórica do mensal, por colaborador isolado: P50 de 122 ms e P95 de 243 ms, em 12 amostras. `app/ponto/services/fechamento.py:2311`
- Medida posterior do callback: 234–258 consultas e aproximadamente 250–320 ms por batida. `app/docs/BACKLOG.md:826`
- Medida da rajada de 26/12, conforme o aval fornecido: P95 da porta de registro de 11 s no jeito atual e 5 s no jeito fila. `x_1_aval.txt:10` (anexo).
- Tempos separados da gravação, cartório, foto e mensal nessa rajada [nao verificado].

**Lacuna do insumo:** o x_2 fornecido contém o roteiro prospectivo, o diff experimental e o programa de medida. Os resultados das seis rodadas estão ausentes do anexo. [nao verificado]

## 2. JUNTOS

Hoje existe uma janela de perda entre `Batida.objects.create` e o agendamento de `_fechamento_por_evento`. Uma queda nesse intervalo deixa a batida gravada. Mesmo depois do agendamento, o callback reside na memória do processo. Um reenvio pode encontrar a batida existente e retornar pelo dedup sem agendar novamente. `app/ponto/registro_batida.py:189,229,235,251,274` · `app/ponto/services/fechamento.py:2430`

O próprio experimento B do x_2 conserva uma janela entre os dois commits. [nao verificado] [nao verificado]

**Proposta de contrato:**

- A criação da batida e todos os pedidos das competências atingidas entram no mesmo atomic.
- Cada pedido guarda batida, pessoa, empresa, competência, dias atingidos, motivo e autoria.
- O INSERT passa exclusivamente por `emitir_evento_celula`.
- A baixa financeira ocorre no mesmo atomic da lavra completa ou do veto definitivo devidamente identificado.

Há precedente dessa atomicidade em `salvar_e_emitir` e `baixar_pedido_recalculo`. `app/ponto/portas/celula.py:1726-1745,1771-1789` · `app/docs/CORTES.md:680`

A nova transação precisa preservar a ordem Empresa → Colaborador e tratar falhas dos signals com savepoints adequados. Hoje esses signals são defensivos e alguns engolem exceções. `app/ponto/services/fechamento.py:2457-2475` · `app/ponto/signals.py:95-122`

A falha financeira, ausência de célula ou fila parada jamais deve recusar uma batida. Uma falha técnica do próprio INSERT do pedido exige retry da transação inteira. A capacidade de persistir durante indisponibilidade do banco está [nao verificado]. `app/docs/LEIS.md:78`

## 3. DIA SEM CÉLULA

O pedido financeiro existente nasce na regeneração. `_emitir_pedido_recalculo` escolhe o primeiro dia atingido de cada competência e busca uma `CelulaDia` naquela data. Sem a célula, o laço deixa de emitir o pedido, mesmo que outro dia da competência tenha célula. `app/ponto/portas/celula.py:429-446,1748-1768`

O modelo exige `celula_id`. O núcleo declara expressamente que dia sem célula não emite evento. `app/escala/models.py:2020` · `app/ponto/nucleo.py:87-94`

| Opção | Custo e limite |
|---|---|
| Procurar célula representante na competência | Sem migration. Resolve parte dos casos. |
| Manter inline quando faltar representante | Conserva a demora e a janela atual de perda do pedido. |
| **Permitir pedido financeiro sem célula no EventoCelula** | Uma migration para tornar `celula_id` anulável, adaptação do escritor e do consumidor. |

Viabilidade proposta a partir de `app/escala/models.py:2006-2035` · `app/ponto/portas/celula.py:1726-1768`.

**Recomendo a terceira opção.** O pedido financeiro usa pessoa, data e competência, e o consumidor identifica que não houve evento de lavra da célula. A célula verdadeira continua sendo o dado soberano da escala. `CLAUDE.md:127-134` · `app/chamados/reconciliador.py:1744-1769`

## 4. FILA PARADA OU ATRASADA

| Característica | Hoje |
|---|---|
| Consumidor | `app/chamados/reconciliador.py:1654` |
| Ritmo | A cada minuto. `app/config/crons.py:429` |
| Exclusividade | Advisory lock por schema. `app/chamados/reconciliador.py:1552-1577` |
| Lote | Até 500 eventos, ordenados por criação e PK. `app/chamados/reconciliador.py:1681` |
| Prazo | 45 s, verificados entre lotes. `app/chamados/reconciliador.py:1544,1738` |
| Falha | Até cinco tentativas. Depois, o evento sai da fila de vivos. `app/chamados/reconciliador.py:1542,1582,1724` |

Se o consumidor cair antes da confirmação financeira, o pedido permanece gravado. Se cair depois dela, a etapa seguinte pode retomar sem repetir essa lavra. `app/chamados/reconciliador.py:1699-1724,1753-1765`

O consumidor informa idade, quantidade pendente e mortos. O vigia de 15 minutos alarma mortos e outros resíduos. A idade hoje é apenas medida. `app/chamados/management/commands/consumir_eventos_celula.py:36-37` · `app/chamados/management/commands/reconciliar_chamados.py:128-143` · `app/config/crons.py:430`

**Proposta:** pedido financeiro sem baixa continua pendente para os leitores, inclusive quando esgota as tentativas. O vigia ganha idade financeira, quantidade, pessoas atingidas e possibilidade de rearmar pela porta auditada. `app/escala/models.py:2027-2028` · `app/chamados/reconciliador.py:1580-1599`

**Pior atraso financeiro medido:** [nao verificado]. A cadência de um minuto e o prazo de 45 s entre lotes não constituem garantia de prazo individual.

## 5. QUEM TEM DE ESPERAR

Proponho uma única consulta à pendência financeira por empresa, pessoa e competência, derivada dos pedidos duráveis sem conclusão. A verificação precisa acontecer sob a mesma ordem de travas que protege o ato financeiro. `app/escala/models.py:2027-2028` · `app/ponto/services/fechamento.py:2457-2475`

| Leitor | Risco da leitura antecipada | Proposta |
|---|---|---|
| Aprovação coletiva | Aprova pelo mensal antigo. | Pular somente as pessoas pendentes e aprovar as aptas. `app/ponto/views.py:1298-1395` |
| Aprovação individual | Deriva valor ao vivo, mas carimba o gravado. | Aguardar a lavra da pessoa. `app/ponto/views.py:1498-1544` |
| Escritor da aprovação | Pode gravar após uma checagem já vencida. | Revalidar sob trava no próprio escritor. `app/ponto/services/fechamento.py:1646-1687` |
| Classificador do TXT | Horas e turnos abertos podem estar defasados. | Retenção nominal temporária, inclusive pessoa ainda sem mensal. `app/folha/export.py:881,950,1015` |
| Gerar TXT | A rubrica deriva ao vivo, mas o carimbo usa também o gravado. | Exportar somente o conjunto apto e efetivamente conferido. `app/folha/views.py:179-260` |
| Medir porta do TXT | Mistura testemunhas diárias e mensais de instantes diferentes. | Medir o mesmo conjunto que sairá, registrar pessoas pendentes e cobertura por pessoa. `app/folha/porta_export.py:537,622,681,804` |
| Estado da porta | Hoje um carimbo por empresa/competência decide a liberação. | Preservar a validade da conferência dos aptos e identificar as pessoas ainda sem conferência válida. `app/folha/porta_export.py:1377-1417,1458` |
| Retrato da folha | Publica classificação e causas antigas. Seu frescor pode ignorar a fila. | Publicar pendência nominal e atualizar após a baixa. `app/folha/retrato_folha.py:1348-1467,1626-1648` |
| Reavaliar contas vazias | Pode reabrir por um zero antigo. | Esperar a pessoa. `app/ponto/views.py:1437-1452` |
| Trancar competência | Pode consolidar período ainda incompleto. | Aprovar as demais pessoas e deixar a tranca final para depois das pendências. `app/ponto/services/fechamento.py:1784-1814` |
| HE e pauta DP | Pode usar valor pago ou pendência de HE defasados. | Aguardar as testemunhas da pessoa. `app/folha/export.py:1118-1153` · `app/ponto/services/autorizacao_he_periodo.py:174` |
| Validação do PDF | Pode comparar contra valores antigos. | Identificar pessoa em apuração. `app/folha/validacao_pdf.py:29,61` |
| Rescisão | Pode ler saldo de banco anterior. | Esperar a lavra quando a competência afetada for a fonte do saldo. `app/folha/services/rescisao.py:74` |
| Alertas e scores | Pode produzir alerta ou classificação prematura. | Adiar apenas a pessoa. `app/inteligencia/management/commands/gerar_alertas.py:132` · `app/inteligencia/management/commands/calcular_scores.py:88` |
| Ausência e correção manual | O teto de invalidação pode ignorar competência nova pendente. | Incluir as competências enfileiradas e permitir o ato humano. `app/ponto/services/ausencia.py:220-247` |

Reabertura e correção continuam disponíveis para resolver o fato. `app/ponto/registro_batida.py:399-429` · `app/ponto/views.py:1469-1481`

**O corte precisa ser emendado.**

O POUSO-REGRAVA-2212-1900 revogou a retenção individual por divergência do desenho anterior e autorizou somente uma nova proposta de contrato. A retenção de HE continua vigente como regra específica. `app/docs/CORTES.md:1344-1351,857` · `app/docs/LEIS.md:117`

A emenda proposta deve autorizar expressamente a retenção temporária da pessoa por pedido financeiro pendente, incluindo o alcance da medição da porta. Deve nomear também a O1 COERENCIA-PORTAO e o PORTA-MEDE-O-MES-QUE-FECHA. `app/docs/BACKLOG.md:1448` · `app/docs/CORTES.md:1125-1134`

**Atenção ao TXT vigente.** Gerar novamente substitui o arquivo vigente da empresa. Omitir uma pessoa que constava do anterior pode retirar seus lançamentos do substituto. Esse é um ponto de decisão do Ronald. `app/folha/views.py:296-319`

## 6. O QUE CADA TELA MOSTRA

Regra proposta: fatos já gravados aparecem imediatamente. Valores financeiros em apuração recebem indicação explícita e ficam indisponíveis até a lavra correspondente, respeitando a L-095. `app/docs/LEIS.md:115`

| Tela | O que lê hoje e onde | Frase proposta |
|---|---|---|
| Bater ponto no app | Confirmação com horário. `app/api/views_core.py:802` | “Batida registrada. Horas em apuração.” |
| Espelho no app | Batidas, rubricas diárias e resumo. `app/api/views.py:1427,1504,1574,1647` | “Horas em apuração.” |
| Calendário | Horas e rubricas diárias. `app/colaboradores/services/calendario.py:509,871` | “Apuração do dia pendente.” |
| Espelho e cartão | DiaPago e mensal. `app/ponto/services/espelho.py:464,841,1372` · `app/relatorios/cartao_pela_celula.py:338,375` | “Dia em apuração.” |
| PDF e ficha | Números do espelho. `app/relatorios/pdf_espelho.py:538,565,615` · `app/colaboradores/services/ficha.py:200` | “Apuração pendente na emissão.” |
| Fechamento mensal | Resumos, números e situação. `app/ponto/views.py:1106,1163` · `app/ponto/services/fechamento_lista.py:89` | “Aguardando cálculo.” |
| Supervisão | Indicadores mensais. `app/core/views.py:421` | “N pessoas em apuração.” |
| Detalhe 360 | Fechamento. `app/colaboradores/services/detalhe.py:115` | “Fechamento em atualização.” |
| Inteligência e relatórios | Agregados, históricos e CSV. `app/inteligencia/views.py:113,360,521` · `app/relatorios/views.py:76,147,559` | “Total parcial. N pessoas em apuração.” |
| Gestão e ranking de HE | HE lavrada. `app/ponto/services/gestao_he.py:278` · `app/folha/services/ranking_he.py:111,209` | “HE em apuração.” |
| Prévia e gestão da folha | Classificação e pendências. `app/folha/previa.py:45` · `app/folha/fora_da_folha.py:151,335` | “Aguardando cálculo.” |
| Retrato da folha | Fotografia lavrada. `app/folha/views_retrato.py:202-222` | “Retrato de HH:mm. N pessoas em apuração.” |
| Conferência e geração do TXT | Estado da porta. `app/folha/porta_export.py:1377,1458` | “Conferido para N pessoas. M aguardam cálculo.” |
| Mensageria | Classificação financeira. `app/api/views_mensageria.py:292` | “Conta pendente do sistema.” |

Holerite publicado e PDF de exportação anterior continuam exibindo suas fotografias históricas. `app/holerite/views.py:1226,1396` · `app/folha/pdf_export.py:54`

**Impedimento a provar no app instalado:** o código diz que o app antigo ignora campos aditivos, incluindo o rótulo da fonte dos totais. A pendência APP-MOSTRA-MOTOR-SEM-ROTULO registra essa dificuldade. `app/api/views.py:1659-1664` · `app/docs/PENDENTES_RONALD.json:252-258`

A frase da confirmação pode usar o campo `mensagem` já existente. A apresentação e ocultação dos valores no espelho precisam ser demonstradas no cliente instalado. A compatibilidade com uma resposta temporária no GET do espelho, incluindo o comportamento do cache, está [nao verificado].

## 7. GANHO

| Métrica | Resultado disponível |
|---|---|
| P95 antes | 11 s |
| P95 com fila | 5 s |
| Redução do P95 | **6 s, aproximadamente 54,5%** |
| Redução do pior caso de 77 s | [nao verificado] |
| Pior tempo da fila | [nao verificado] |

Os valores de P95 constam no aval fornecido. `x_1_aval.txt:10` (anexo).

O BACKLOG registra 643 fotos perdidas, 223 colaboradores atingidos e 99% sem foto quando a resposta passou de 30 s. `app/docs/BACKLOG.md:826`

Ainda ficam na resposta a gravação, recomposição dos turnos, cartório, sinais, emissão durável e trabalhos posteriores da API. Outros saves, inclusive o da foto, também podem chamar o cartório. `app/ponto/signals.py:45,167,245` · `app/api/views_core.py:738-802` · `app/ponto/registro_batida.py:460`

O ganho integral do POST e o ganho após introduzir a atomicidade definitiva estão [nao verificado].

## 8. MESMO NÚMERO

A base da equivalência é conservar o escritor da batida, o juiz dos dias atingidos e o escritor financeiro `recalcular_fechamento_mes`. `app/ponto/registro_batida.py:229,274` · `app/ponto/turnos.py:3260-3306` · `app/ponto/services/fechamento.py:654`

| Risco | Condição proposta para equivalência |
|---|---|
| Ordem dos eventos | Recalcular pelos fatos vivos, preservando serialização e baixa individual. `app/chamados/reconciliador.py:1681,1744` |
| Duas batidas seguidas | Pedido novo permanece pendente mesmo que o anterior já esteja em processamento. `app/escala/models.py:2009-2011` |
| Retratação | Recalcular pelo universo apurável, que exclui a marca retratada. `app/ponto/turnos.py:2997` |
| Correção manual | Preservar a relavra no atomic da revisão e impedir baixa de pedido antigo sobre fato novo. `app/ponto/registro_batida.py:411-429` |
| Virada de competência | Registrar todas as competências dos dias julgados, incluindo jornadas que cruzam a borda. `app/ponto/services/fechamento.py:2010,2481` |
| Mudança de empresa ou cadastro | Relê-los sob travas e tratar a chave original do pedido. `app/ponto/services/fechamento.py:2457-2475` |
| Recusa da lavra diária | A contagem de mensais processados pode incluir recusa do DiaPago. A baixa precisa distinguir esse caso. `app/ponto/services/fechamento.py:1509,1574-1578` |
| Chamados e HE produzidos pelo consumidor | Conferir novamente os efeitos posteriores à etapa financeira. `app/chamados/reconciliador.py:1700-1718` |
| Passivo e exportada | Preservar motivo, trilha e guardas financeiras vigentes. `app/ponto/services/fechamento.py:1571,2405` · `app/docs/LEIS.md:160-161` |

A prova exige igualdade de `Batida`, `FechamentoMensal`, `DiaPago` por rubrica, estados de aprovação e efeitos financeiros após o dreno, além de casos concorrentes pela porta real. `app/docs/LEIS.md:159`

A igualdade efetiva das seis rodadas [nao verificado].

## 9. VOLTA

Proponho uma chave operacional por empresa em `ParametroSistema`, desligada por padrão e consultada em runtime. A casa já possui esse modelo e um precedente de switch consultado a cada chamada. `app/core/models.py:187-234` · `app/chamados/services/solicitacoes_no_app.py:10-21`

Ao desligar, novos registros retomam o cálculo inline de hoje. Os pedidos anteriores continuam sendo consumidos e protegendo as decisões financeiras até sua conclusão. A alteração fica auditada pela porta operacional. O modelo existente comporta a chave sem migration adicional. A implementação está [nao verificado].

## 10. TAMANHO E TETO

**Proposta: três fatias, duas voltas por fatia, seis voltas no máximo.** A exigência de teto consta em `CLAUDE.md:277-281`.

| Fatia | Arquivos principais previstos | Prova |
|---|---|---|
| 1. Fato e fila | `app/ponto/registro_batida.py`, `app/ponto/portas/celula.py`, `app/escala/models.py`, migration de escala, `app/chamados/reconciliador.py`, `app/ponto/services/fechamento.py`, signals e vigia existentes. | Queda entre operações, rollback, dedup, dia sem célula, retry, duas batidas concorrentes, switch OFF e dreno. |
| 2. Guardas financeiras | `app/ponto/views.py`, `app/folha/export.py`, `app/folha/views.py`, `app/folha/porta_export.py`, `app/folha/retrato_folha.py`, escritor do retrato e demais portas decisórias do item 5. | Uma pessoa pendente e outra pronta. Aprovação, medida, TXT e retrato coerentes. Teste da corrida entre batida, conferência e geração. |
| 3. Telas e ensaio | `app/api/views.py`, `app/api/views_core.py`, adaptadores e templates das telas do item 6. | Cliente instalado, nenhum valor antigo apresentado como atual, ensaio A/B, igualdade financeira e reversão em runtime. |

Lista e teto propostos [nao verificado]. O total exato de arquivos depende do censo dos adaptadores de apresentação.

- **Migration:** uma, na opção recomendada para pedido sem célula. `app/escala/models.py:2020`
- **Motor:** fora do escopo autorizado. `CLAUDE.md:123`
- **Padrão:** outbox. `app/docs/BACKLOG.md:826`
- **Construção:** a porta `ponto/portas/celula.py` está entre os arquivos vedados ao Codex construtor pelo rito vigente. A futura fatia precisa respeitar essa raia. `app/docs/LEIS.md:149`

A chave só pode ser ligada após a prova conjunta das três fatias. [nao verificado]

## 11. PERGUNTAS QUE SÓ O RONALD RESPONDE

**1. Aprova a emenda para retenção individual por cálculo pendente?**

- **(a) Recomendada:** reter temporariamente a pessoa, medir e emitir para as aptas.
- (b) Aguardar a conclusão da pessoa antes de gerar o arquivo, com possível demora para toda a empresa.
- (c) Calcular sincronamente no clique, com retorno da disputa de trava e latência financeira.

A opção (a) exige a emenda estreita dos cortes identificados no item 5. `app/docs/CORTES.md:1344-1348` · `app/docs/BACKLOG.md:1448`

**2. E quando a pessoa pendente já constava no TXT vigente?**

- **(a) Recomendada:** permitir a emissão conscientemente parcial, indicando pessoas omitidas e exigindo reemissão integral após a conclusão.
- (b) Aguardar a conta dessa pessoa antes de substituir o TXT vigente.

A opção (a) libera as demais pessoas, mas precisa de indicação inequívoca ao DP devido ao caráter substitutivo do arquivo. `app/folha/views.py:296-319`

**3. Se o app instalado não conseguir representar a pendência financeira?**

- **(a) Recomendada:** manter a ativação desligada até provar uma apresentação compatível com o cliente atual.
- (b) Fazer o GET dos números aguardar a lavra, transferindo parte da espera para o espelho.

A viabilidade das duas alternativas depende da prova no cliente instalado. [nao verificado] `app/api/views.py:1659-1664`

---

**Conclusão:** o desenho da fila existente comporta a separação. Os pontos determinantes do contrato são a atomicidade do pedido, a ausência

[truncado em 20000 de 20247 caracteres]

## 26/12 13:03 · sessao 832426d39f17 · - · - · origem=Ronald (tmux)

## Leitores financeiros e telas

A retenção proposta precisa ser apresentada como emenda expressa ao POUSO-REGRAVA-2212-1900. Ele revogou o desenho anterior de retenção individual por divergência e autorizou somente a elaboração de outro contrato. A retenção por cálculo pendente é uma condição distinta, que deve ter autorização explícita. `app/docs/CORTES.md:1344-1357`

| Leitor | Risco e proposta |
|---|---|
| Aprovação coletiva | Lê fechamento gravado e pode aprovar e trancar período com cálculo atrasado. Pular somente pessoas pendentes, inclusive as sem mensal gravado, e conservar a aprovação parcial. `app/ponto/views.py:1298-1393` |
| Aprovação individual | A guarda usa cálculo ao vivo em competências elegíveis, mas carimba a linha gravada. Esperar a lavra dessa pessoa. `app/ponto/views.py:1498-1544` |
| Reavaliar vazios | Pode reabrir por conta vazia antiga. Esperar a pessoa. `app/ponto/views.py:1437-1452` |
| Reabertura e correção | Leem estado do ato. Continuar permitindo correção e reabertura. `app/ponto/views.py:1469-1481,1548-1575` |
| TXT | Rubricas vêm de cálculo ao vivo, porém aprovação automática depende dos turnos abertos gravados. O conjunto efetivamente calculado, medido e exportado deve coincidir. `app/folha/views.py:179-260` |
| Medição do TXT | Compara mensal, diário, espelho, PDF e cartão. Excluir nominalmente pendentes de todas as testemunhas pertinentes, registrar cobertura e verificar sob mesma trava antes da emissão. A pessoa pendente precisa aparecer como não medida. `app/folha/porta_export.py:537-550,622-631,681-703,793-832,1377-1417` |
| Retrato da folha | Usa classificação e causas gravadas. A comparação de frescor pelo carimbo do mensal não detecta cálculo ainda na fila. Publicar estado pendente por pessoa e atualizar após o cálculo. `app/folha/retrato_folha.py:1348-1467,1626-1648`; `app/folha/management/commands/lavrar_retrato_folha.py:65-80` |
| HE | Classificação lê retrato de HE e decisões vigentes. Verificar também atualização desse retrato antes de quitar a pendência financeira. `app/folha/export.py:1118-1153`; `app/ponto/services/he_pendente_lavrado.py:287-321` |
| Pauta DP de HE | Usa lavratura para representar valor pago. Esperar valor coerente e preservar valor histórico entregue. `app/ponto/services/autorizacao_he_periodo.py:174-186` |
| Invalidação por ausência | Usa última competência derivada como teto. Incluir competências já enfileiradas, preservando o ato da ausência. `app/ponto/services/ausencia.py:220-247` |

As verificações de aprovação precisam alcançar o escritor real e a tranca comum, evitando a corrida entre consulta da pendência e gravação. `app/ponto/services/fechamento.py:1646-1687,1784-1814`

**App: bloqueio de desenho.** A API entrega batidas, rubricas lavradas e `fonte_dos_totais`; o próprio código declara que o app velho ignora o campo aditivo. A pendência registrada APP-MOSTRA-MOTOR-SEM-ROTULO confirma o problema histórico. A capacidade do cliente atualmente instalado de exibir a frase proposta **“Batida registrada. Horas em apuração.”** precisa ser demonstrada. Talvez seja possível usar uma resposta já compreendida pelo GET do espelho, sem tocar no POST da batida; a renderização e o comportamento do cache estão [nao verificado]. `app/api/views.py:1427-1438,1504-1529,1574-1593,1659-1664`; `app/docs/PENDENTES_RONALD.json:252-258`

**TXT vigente.** Gerar novamente substitui o arquivo anterior da empresa, conservando sua versão histórica. Reter temporariamente alguém que já constava do vigente pode retirar seus lançamentos do substituto. Ronald precisa autorizar o procedimento de reemissão integral após destravar a pessoa, com indicação inequívoca da cobertura parcial. `.claude/skills/dinheiro-e-exportacao/SKILL.md:45-48`; `app/folha/views.py:296-319`

_7137 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
