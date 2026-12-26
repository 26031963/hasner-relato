# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 17:17** · publicado em **26/12/2026 17:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 17:17 · sessao e89118df7ecd · - · - · origem=Ronald (tmux)

Sonda A entregue ao agente principal. A base vem do motor real e o desconto usa as rubricas lavradas HE50, HE100 e folga trabalhada própria, computadas uma única vez. Folga-feriado e adicionais noturnos já integram seus respectivos totais de HE. `app/ponto/services/dia_pago.py:240,253,260,951,994`

Ausência de lavratura, divergência entre trabalho apurado e lavrado e semana incompleta produzem estados explícitos, sem residual numérico. A remuneração efetivamente liquidada e os resultados em produção permanecem [nao verificado].

## 26/12 17:17 · sessao e1392e4d25ec · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar conferencia verde e executar item (5) | onde: app/docs/CORTES.md:1032
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | ORDEM verde [nao verificado]

### DIVERGENCIA

Nenhuma restante. **D1 da primeira conferencia resolvida.** O x_7 aplica literalmente o corte vigente: “minutos acima do teto da semana mista (42h34 [...] ) que a conta diaria nao pegou”. (app/docs/CORTES.md:1032)

### OBSERVACAO

1. **Item (5)(a).** O teto devido é 2554 minutos. A coluna de 2520 minutos é informativa. Permanecem os descontos das parcelas já pagas e a marcação das batidas incompletas, conforme o aval e app/docs/CORTES.md:1032.

2. **Item (5), funções reais.**
   - (a) `fechamento_lido` chama `recalcular_fechamento_mes` em modo somente leitura. Para discriminar os dias, usar `apurar_por_fatia` e `rubricas_por_dia`. (app/ponto/services/fechamento.py:2277, :167; app/ponto/calculador/alimentacao.py:436)
   - (b) Reutilizar a apuração efetiva e o juiz `intervalo_cadastrado`, preservando a fronteira da pausa batida. (app/ponto/juiz_batida.py:136; app/ponto/motor_calculo_v2.py:1155)
   - A frase sobre o MotorComercial confere no ramo dos marcos. O turno partido noturno herda o cálculo que consulta o previsto diário, cujo contrato exclui `intervalo_duracao_min`. (app/ponto/motor_calculo_v2.py:3845, :3551, :4009; app/escala/utils.py:2427)

3. **IMPACTO.** O anexo confirma 14 pessoas e 3434 minutos em `listas_comp12`, além de 15 parciais com 1193 minutos. A contagem posterior de `lista_dp` apresenta 15 completos e 3562,462797 minutos. Preservar a identificação de cada medição. (x_6_numeros_das_sondas.txt:1, :6)

4. **Itens (1) a (4).** O x_7 não altera seus contratos. A carga permanece no cadastro, e a trava específica da tela pode distinguir o wizard do chamado, que também utiliza `salvar_tipo`. As demais portas têm funções próprias. (CLAUDE.md:179; app/escala/views_wizard.py:108; app/chamados/services/limbo_folgas.py:84; app/escala/services/cadastro_tipo.py:376, :391, :425)

5. **Item (7).** Continua compatível com o portão de zero alteração monetária. `get_motor_cct` injeta parâmetros específicos e a carga semanal acrescentada pelo x_5 não integra esses argumentos. O banco de horas continua utilizando sua constante de 44 h. (app/core/regua_cct.py:458-484; app/ponto/motor_calculo_v2.py:3631, :3895)

**Demais verdes preservados**, inclusive item (6), ORDEM, Proibido e Pronto. O corte mantém a medida de 05/01, a validação na origem e a autorização literal de ordem. (app/docs/CORTES.md:1034, :2168; CLAUDE.md:179-183, :212-215)

### NAO VERIFICADO

- Os 102 sem medida não aparecem integralmente na saída truncada do x_6. [nao verificado]
- Estado atual da fila, migrations efetivamente aplicadas, entrega das listas e prova de sombra das competências 12 e 01. [nao verificado] [nao verificado]

## 26/12 17:14 · sessao d7408c419abb · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit f90b9637c3bbdf3718a6046c6146aab42de86f9a | proximo: encerrar a obra pelo teto e devolver os achados ao Ronald, sem LACO | onde: app/chamados/services/resolver_he.py:88

## 1. Releitura dos cinco bloqueios

| Bloqueio | Veredito | Fundamentação |
|---|---|---|
| B1 — Exceção de batida | **Curado** | Oferta e POST consultam o mesmo predicado completo. `app/chamados/services/acoes_chamado.py:27`, `app/chamados/services/resolver_caso.py:247`, `app/chamados/views_resolver.py:267`. |
| B5 — HE | **Curado em parte** | A decisão avulsa protege estado e minutos vistos. O lote continua gravando minutos que podem ser diferentes dos apresentados. `app/chamados/services/resolver_he.py:82`, `:88`, `:126`, `:145`. |
| B9 — Lista e concorrência | **Curado em parte** | A atualização coletiva e a recuperação de resposta perdida ganharam tratamento. Permanecem sequências que misturam a identidade da pessoa ou encerram a navegação prematuramente. `app/templates/chamados/partials/_js_resolver.html:33`, `:117`, `:169`. |
| B10 — Paginação | **Curado em parte** | O marcador agora seleciona exclusivamente pessoas vivas ainda não vistas. A atualização coletiva da página perde parte do histórico de quem já apareceu. `app/chamados/views_resolver.py:156`, `:166`, `app/templates/chamados/partials/_js_resolver.html:50`. |
| B13 — Órfãos | **Curado** | Saíram o campo antigo da ausência, a conferência redundante do período e a transação interna redundante. `app/chamados/services/resolver_caso.py:172`, `app/chamados/services/resolver_he.py:49`, `app/chamados/services/fio.py:1140`. |

Há ainda uma entrega documental determinada pelo aval x_6 que permanece pendente na linha da CENTRAL-DE-ACAO-DEPOIS. `app/docs/BACKLOG.md:3050`.

## 2. Bloqueios e destino pelo PRINCÍPIO 7b

### B5 — A ciência em lote pode registrar uma fotografia que o admin nunca viu

**Classe:** bloqueio por incorreção silenciosa do dado de auditoria produzido pela gaveta. `CLAUDE.md:167`.

Sequência demonstrada pelo caminho produtivo:

1. O administrador abre dois dias de HE, de 122 e 137 minutos.
2. O formulário coletivo transporta as datas e o período. Os minutos dos dois dias ficam de fora. `app/chamados/services/resolver_he.py:87`.
3. O retrato é relavrado e passa a apresentar 133 e 149 minutos. Existe escritor produtivo dessa atualização. `app/ponto/services/he_pendente_lavrado.py:287`.
4. O POST antigo lê o retrato novo. `app/chamados/views_resolver.py:316`.
5. A ciência coletiva confere a decisão vigente e entrega os minutos novos à porta. `app/chamados/services/resolver_he.py:104`, `:122`, `:126`.

A porta grava esses minutos em `minutos_na_decisao`, campo cuja finalidade expressa é registrar a fotografia que o administrador decidiu. `app/ponto/portas/he.py:67`, `:183`.

A ciência continua sem autorizar pagamento. O erro demonstrado é a fotografia histórica da decisão. A Gestão de HE já transporta os minutos da tela em cada item do lote. `app/ponto/views.py:567`.

O teste novo de mudança dos minutos exercita exclusivamente os atos avulsos. `app/chamados/tests/test_resolver_atos.py:485`.

**Destino:** Ronald, pelo teto. A modalidade coletiva precisa preservar a identidade do retrato apresentado.

### B9 — A navegação pode declarar encerrada uma página que acabou de ganhar pessoas

**Classe:** bloqueio de entrega obrigatória do item 9 e de identidade entre contador e universo. `CLAUDE.md:168`, `app/docs/LEIS-UI.md:12`.

Considere 51 pessoas no filtro. O administrador está na última pessoa da primeira página e aceita uma folga que resolve também o chamado de outra pessoa.

- A porta coletiva efetivamente encerra chamados do mesmo template. `app/chamados/services/limbo_folgas.py:90`.
- A releitura calcula a pessoa seguinte pela lista antiga, encontrando nenhuma. `app/templates/chamados/partials/_js_resolver.html:229`.
- A busca coletiva recompõe a página e traz para ela a pessoa que anteriormente estava na segunda página. `app/templates/chamados/partials/_js_resolver.html:40`, `app/chamados/views_resolver.py:158`.
- Como agora todas as pessoas cabem numa página, desaparece o marcador Próxima. A gaveta apresenta **“Não há mais ninguém neste filtro”**, embora exista uma pessoa ainda por atender. O aviso de desatualização também é apagado. `app/templates/chamados/partials/_js_resolver.html:52`, `:169`.

Há outras duas sequências descobertas dentro de B9.

**Identidade da gaveta.** Abrir A, fechar enquanto o GET está pendente e abrir B permite que a resposta atrasada de A substitua o conteúdo de B. O componente genérico muda o título antes do GET e escreve a resposta no corpo compartilhado quando ela chega. O formulário recebido conserva a identidade de A. `app/templates/core/_drawer_generico.html:15`, `:27`, `:75`, `app/templates/chamados/partials/_resolver_pessoa.html:4`.

**Resposta perdida antes do commit.** O POST tem prazo de 60 segundos no navegador. Ao expirar, a releitura pode encontrar o estado anterior enquanto o escritor ainda espera a trava. A gaveta é então substituída por um formulário novamente utilizável. O ato Só responder admite outra nota quando reenviado, pois sua escrita é cumulativa. `app/templates/chamados/partials/_js_resolver.html:289`, `:334`, `:259`, `app/chamados/services/acoes_chamado.py:47`, `app/chamados/services/fio.py:1116`, `app/chamados/services/nota.py:99`.

Os testes de resposta perdida fornecidos fazem a porta gravar **antes** de perder a resposta. A sequência com gravação ainda em curso não foi executada nesta leitura. `app/core/tests/test_smoke_resolver_portas.py:510`.

**Destino:** Ronald, junto ao B10. As sequências estão demonstradas pela composição das portas e do controlador da gaveta. Sua reprodução executada é [nao verificado].

### B10 — A atualização coletiva pode repetir pessoa que já foi mostrada

**Classe:** bloqueio da navegação obrigatória. `CLAUDE.md:168`.

O algoritmo novo resolveu o defeito original quando se segue o marcador recebido. Entretanto, a busca coletiva refaz a página inteira e substitui também o marcador.

Exemplo com 52 pessoas:

1. A primeira página mostra as pessoas 1 a 50.
2. A pessoa 1 tem uma folga de cadastro antiga e outro caso mais recente. A aceitação resolve também o último caso da pessoa 2.
3. A pessoa 1 permanece viva, mas passa ao final da ordenação.
4. A busca coletiva mostra as pessoas 3 a 52 na primeira página.
5. O marcador novo contém somente essas 50 pessoas. A pessoa 1 volta a aparecer ao clicar Próxima.

A ordenação depende do caso mais antigo vigente. O marcador é reconstruído exclusivamente com as linhas da nova página, descartando as substituídas. `app/chamados/services/resolver.py:128`, `app/chamados/views_resolver.py:148`, `:166`, `app/templates/chamados/partials/_js_resolver.html:50`.

O teste da pessoa que mudou de posição conserva o marcador original. Ele prova a cura do defeito anterior, deixando descoberta sua interação com a atualização coletiva. `app/chamados/tests/test_resolver_gaveta.py:211`.

**Destino:** Ronald. Preservar o histórico de pessoas exibidas também durante a atualização da página.

### B14 — Registro determinado pelo aval x_6

**Classe:** bloqueio de entrega obrigatória. `CLAUDE.md:168`.

A decisão funcional do GPS ausente está respeitada. A linha da CENTRAL-DE-ACAO-DEPOIS registra a fatia futura, mas omite o compromisso específico de dar destino à decisão da batida sem localização antes de retirar as ações da Central. `app/docs/BACKLOG.md:3050`.

**Destino:** Ronald, conforme o item 1 do aval x_6. A existência desse registro fora da cópia é [nao verificado].

## 3. B1 — A exceção de batida

A cura ocorreu na origem do predicado:

- Módulo `batida_fora_horario`.
- Ausência de ticket GLPI.
- Tipo e hora da tentativa preenchidos.

Oferta e POST consultam `eh_pedido_de_excecao`. `app/chamados/services/acoes_chamado.py:27`, `app/chamados/services/resolver_caso.py:247`, `app/chamados/views_resolver.py:267`.

| Origem do chamado | Resultado na gaveta |
|---|---|
| Abertura manual com ticket | Sem Aprovar e sem resposta livre local. `app/chamados/services/fio.py:498`, `app/chamados/services/resolver_caso.py:271`. |
| Abertura manual sem ticket | Responder e Responder e encerrar. `app/chamados/services/abertura.py:47`, `app/chamados/services/resolver_caso.py:124`, `:271`. |
| Chamado criado pela tentativa de batida | Aprovar continua disponível para o papel autorizado. Os dois emissores gravam os campos exigidos. `app/ponto/services/triagem_batida.py:353`, `:468`. |

Os testes passam pela abertura real com GLPI simulado disponível ou indisponível, pela leitura da gaveta e pelo POST recusado. `app/chamados/tests/test_resolver_atos.py:51`, `:69`.

A aprovação bem-sucedida, com gravação da batida e aviso após commit, está coberta em `app/chamados/tests/test_resolver_decide.py:366` e `app/chamados/tests/test_resolver_atos.py:132`.

Um único teste integrando a tentativa original até a aprovação pela Resolver é [nao verificado]. [nao verificado]

## 4. B5 — Estado, minutos e correção legítima

| Ato | Comportamento |
|---|---|
| Autorizar dia pendente | Estado vivo diferente do apresentado causa recusa. Minutos diferentes também. `app/chamados/services/resolver_he.py:145`. |
| Ciência avulsa | Preserva autorização concorrente e recusa fotografia diferente. `app/chamados/services/resolver_he.py:140`, `:151`. |
| Repetir decisão idêntica | Retorna informação, sem nova escrita ou trilha. `app/chamados/services/resolver_he.py:149`. |
| Ciência coletiva | Preserva decisões concorrentes, nomeia dias inválidos e fora do período. Permanece o B5 quanto à fotografia dos minutos. `app/chamados/services/resolver_he.py:107`. |
| Transformar ciência em autorização pela gaveta | Continua possível quando o dia com ciência é aberto pelo calendário. `app/chamados/services/resolver_he.py:81`, `:141`. |
| Alterar decisão pela Gestão de HE | A porta antiga continua aceitando os dois estados e registrando a troca. `app/ponto/views.py:539`, `app/ponto/portas/he.py:218`. |

A leitura de minutos antes da trava, no ato avulso, pode deixar o retrato envelhecer durante a espera. O valor efetivamente gravado ainda precisa coincidir com o que veio da tela. A janela para gravar um número diferente do apresentado está no lote. `app/chamados/services/resolver_he.py:104`, `:126`, `:156`.

A porta de HE continua deliberadamente sem recalcular os minutos. `app/ponto/portas/he.py:183`.

Os testes comprovam a proteção contra decisões concorrentes, alteração de minutos, segundo clique e correção legítima de ciência. `app/chamados/tests/test_resolver_atos.py:436`, `:463`, `:476`, `:485`, `:510`, `:529`.

## 5. Fotografia dos demais atos

| Ato | Conferência efetuada |
|---|---|
| Pergunta | Identidade da pergunta, pertencimento ao chamado, resposta vigente, horário da resposta e validade. A leitura ocorre sob a trava do colaborador. `app/chamados/services/acoes_chamado.py:40`, `app/chamados/services/fio.py:945`, `:1009`, `:1039`. |
| GPS | Módulo admitido, chamado vivo, área e hash do contexto, incluindo ocorrências agregadas. `app/chamados/services/fio.py:912`, `:919`. |
| Pedido de batida | Chamado da pessoa, papel, área, vigência, predicado da exceção e contexto apresentado. `app/chamados/views_resolver.py:256`. |
| Proposta de escala | Assinatura do conteúdo, vínculo apresentado, permissão e proposta ainda disponível. A guarda é a existente no fio. `app/chamados/services/proposta_no_fio.py:96`, `:124`, `:158`. |
| Responder e encerrar | Vigência e área sob trava, transição admitida, nota e aviso após commit. A conversa apresentada não possui assinatura própria. `app/chamados/services/fio.py:1141`. |
| Ausência | Documento, pessoa, raiz, situação do registro e exigências da porta de aprovação. `app/chamados/services/resolver_caso.py:129`, `:175`. |
| Troca | Utiliza o formulário e a porta do calendário existente. `app/templates/ponto/partials/_troca_de_plantao.html:24`. |

As novas recusas de fotografia vencida são testadas pelos POSTs da Resolver em `app/chamados/tests/test_resolver_atos.py:195`, `:208`, `:224`, `:241`, `:265`.

As guardas herdadas do fio e das portas antigas que ainda deixam dados da apresentação sem conferência ficam em F5. A concorrência no transporte da resposta da nova gaveta integra B9.

## 6. B9 e B10 — O que os testes agora comprovam [nao verificado]

| Cenário | Resultado da releitura |
|---|---|
| Folga coletiva | Atualiza automaticamente as duas pessoas, os números e as linhas. `app/core/tests/test_smoke_resolver_portas.py:381`. |
| Troca de plantão | Atualiza a lista após a escrita efetiva da troca. `app/core/tests/test_smoke_resolver_portas.py:576`. |
| Resposta perdida após gravar | Relê o mesmo caso e impede repetição do GPS já encerrado. `app/core/tests/test_smoke_resolver_portas.py:559`. |
| Releitura indisponível | Mantém os botões travados e oferece nova leitura. `app/core/tests/test_smoke_resolver_portas.py:562`. |
| 5xx ou conteúdo ilegível | Tratamento de resultado incerto. `app/core/tests/test_smoke_resolver_portas.py:565`, `:568`. |
| Fechar durante POST | Preserva a outra gaveta e atualiza a pessoa original. `app/core/tests/test_smoke_resolver_portas.py:333`. |
| Troca com conexão interrompida | Libera a pessoa pelo `loadend` do próprio XHR. `app/templates/chamados/partials/_js_resolver.html:514`, `app/core/tests/test_smoke_resolver_portas.py:658`. |
| Segunda decisão durante a busca | Aguarda o POST concorrente, descarta a fotografia antiga e faz outra busca. `app/templates/chamados/partials/_js_resolver.html:48`, `app/core/tests/test_smoke_resolver_portas.py:432`. |
| Falha da busca completa | Conserva aviso e link de atualização. `app/core/tests/test_smoke_resolver_portas.py:481`. |

O laço de atualização faz outra consulta somente quando a revisão muda durante a busca. Com quantidade finita de decisões, ele termina. A substituição do HTML atinge a lista, enquanto a gaveta continua em outro elemento. `app/templates/chamados/partials/_js_resolver.html:38`, `:49`, `:50`, `app/templates/core/_drawer_generico.html:4`.

O item 9 é respeitado quanto à frequência das buscas. Atos ordinários fazem releitura individual. Aceitar folga do cadastro e trocar plantão acionam a busca completa. `app/templates/chamados/partials/_js_resolver.html:347`, `:361`, `:523`.

### Paginação isolada

- **Próxima:** elimina apenas os IDs visitados. A pessoa nunca vista que ganha um caso mais antigo entra na página seguinte. `app/chamados/views_resolver.py:158`, `app/chamados/tests/test_resolver_gaveta.py:171`.
- **Anterior:** usa o marcador com o último grupo de 50 pessoas retirado. Reconstitui a página correspondente ao universo vigente. `app/chamados/views_resolver.py:168`, `app/chamados/tests/test_resolver_gaveta.py:190`.
- **Número:** representa as páginas historicamente percorridas mais as ainda necessárias, conforme a própria descrição do componente. `app/chamados/views_resolver.py:160`, `:185`, `app/templates/chamados/resolver.html:68`.
- **Marcador adulterado ou inválido:** recomeça da primeira página. O marcador de outro filtro também é descartado. `app/chamados/views_resolver.py:150`, `app/chamados/tests/test_resolver_gaveta.py:162`.

A composição com a atualização coletiva permanece bloqueada por B10.

## 7. Regressão da volta e outros consumidores

### Responder e atomicidade

O único chamador produtivo encontrado que passa `estado_primeiro=True` continua envolvendo todo o despacho em `transaction.atomic()` e determina rollback para o resultado de erro. `app/chamados/views_resolver.py:288`.

Os chamadores anteriores do fio e modal conservam os argumentos padrão. `app/chamados/views.py:777`, `:1068`.

A retirada do atomic interno elimina redundância sem deixar descoberta a transação desse chamador. `app/chamados/services/fio.py:1140`. Os testes distinguem a falha de nota no fio da falha na gaveta. `app/chamados/tests/test_resolver_decide.py:173`, `:183`.

### Fotografia da batida

A limpeza agora recebe um callback de commit registrado antes dos demais callbacks. Em rollback, os arquivos novos são removidos. Confirmado o banco, a limpeza é desarmada. `app/chamados/views_resolver.py:287`, `:290`, `:303`.

Os testes cobrem foto anterior preservada, `SystemExit` durante a escrita e exceção posterior ao commit. `app/chamados/tests/test_resolver_atos.py:94`, `:115`, `:161`.

A garantia diante de encerramento abrupto do processo sem execução de código de limpeza, por exemplo SIGKILL, é [nao verificado].

### Demais consumidores

| Consumidor | Resultado |
|---|---|
| Fio | Mantém o comportamento anterior pelo argumento padrão. `app/chamados/services/fio.py:1138`, `:1163`. |
| Detalhe | Continua despachando pelos serviços anteriores. `app/chamados/views.py:470`, `:488`. |
| Gestão de HE | Conserva a porta, a fotografia e a possibilidade de trocar decisões. `app/ponto/views.py:508`. |
| Lista de ausências | A gaveta chama as portas existentes. `app/chamados/services/resolver_caso.py:184`, `:190`. |
| Ficha | As mudanças de comportamento ficam condicionadas a `na_gaveta`. `app/colaboradores/views.py:2240`. |
| Central | A Resolver continua consumindo a partição e a pendência de HE existentes. `app/chamados/services/resolver.py:37`, `app/chamados/views.py:858`. |
| Troca fora da gaveta | Conserva o alvo legado do calendário. `app/templates/ponto/partials/_troca_de_plantao.html:46`. |

### Permissão e saúde

A trava geral conserva gestor e `ver_saude_sistema`. `app/chamados/views_resolver.py:38`.

O documento médico permanece condicionado a `ver_ausencias`. A retirada da coleção antiga de ausências reduz o contexto entregue e o teste ainda confere a ausência do texto de CID. `app/chamados/services/resolver_caso.py:157`, `:172`, `app/chamados/tests/test_resolver_decide.py:751`.

Não identifiquei ampliação comprovada de permissão ou exposição médica causada pela volta 2 nesses caminhos.

## 8. Aval, item por item

| Item | Veredito |
|---|---|
| 1 — Filtro e conteúdo | **Cumprido**. `app/chamados/views_resolver.py:52`, `:200`. |
| 2 — Porta e permissão | **Cumprido nos percursos examinados**. `app/chamados/views_resolver.py:256`, `:294`. |
| 3 — HE | **Parcial**, B5. `app/chamados/services/resolver_he.py:68`, `:126`. |
| 4 — GPS | **Cumprido**, conforme o recorte de x_6. `app/chamados/services/resolver_caso.py:104`, `app/chamados/catalogo/natureza.py:21`. |
| 5 — Batida | **Cumprido**, inclusive a cura de B1. `app/chamados/services/resolver_caso.py:70`, `:261`. |
| 6 — Ausência e escala | **Cumprido nas portas**, com saldo de navegação coletiva em B9. `app/chamados/services/resolver_caso.py:129`, `:193`. |
| 7 — Pedido | **Cumprido na ordem da gravação**, com saldo de transporte em B9. `app/chamados/services/fio.py:1141`. |
| 8 — Espelho | **Cumprido nos percursos verificados**. `app/chamados/views_resolver.py:226`, `app/core/tests/test_smoke_resolver_portas.py:252`. |
| 9 — Depois de decidir | **Parcial**, B9 e B10. A frequência das buscas atende ao texto. `app/templates/chamados/partials/_js_resolver.html:334`. |
| 10a — Entregues | **Cumprido**. `app/chamados/services/resolver.py:116`. |
| 10b — Acesso | **Cumprido**. `app/chamados/views_resolver.py:38`. |
| 10c, d, g | Correspondem aos itens 4, 5 e 7 acima. |
| 10e, f — Fatia posterior | **Registrado**. `app/docs/BACKLOG.md:3050`. |
| 10h — Espera e velocidade | **Cumprido no recorte aprovado**. `app/templates/chamados/resolver.html:13`, `app/docs/BACKLOG.md:3051`. |
| 11 — Rito | Reexecução dos portões finais pendente, conforme o pedido. [nao verificado]. |
| Complemento x_6 | **Parcial**, B14. `app/docs/BACKLOG.md:3050`. |

### Proibido

As alterações de produção de x_3 reutilizam os escritores existentes de HE, chamado, escala e batida. `app/chamados/views_resolver.py:294`, `app/chamados/services/resolver_he.py:126`, `app/chamados/services/resolver_he.py:158`.

O espelho reaproveita o calendário da ficha e leva o parâmetro da gaveta. `app/chamados/views_resolver.py:232`, `app/colaboradores/views.py:224

[truncado em 20000 de 25845 caracteres]

## 26/12 17:13 · sessao 37b7ec12a81f · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite inteira; verificador e opus final | onde: app/chamados/views.py:301

- GET redireciona imediatamente ao detalhe. A guarda do POST permanece intacta. `app/chamados/views.py:302-313`
- Internos com ticket, sem ticket e número inexistente têm o mesmo percurso 302 → 404, com POST 404 e sem chamada ao GLPI. `app/chamados/tests/test_chamado_interno_colab.py:229-243`
- Controles positivos existentes preservados. `app/chamados/tests/test_chamado_interno_colab.py:244-252`
- Novo RED cobre os chamados comuns antigo e arquivado sem ticket, seguindo até o detalhe local e conferindo o título. `app/chamados/tests/test_chamado_interno_colab.py:255-265`
- **Mutante:** recolocar o redirecionamento depois da guarda do POST. O novo teste deve falhar na asserção de conteúdo, recebendo 404 em vez de 200. Execução [nao verificado]. [nao verificado]
- Sintaxe dos dois arquivos conferida por AST. RED, mutantes e suite pendentes de certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/views.py:301, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_chamado_interno_colab.py:255, quem-mais-le=detalhe app/chamados/views.py:248, juizes novos=0, padrao=juiz unico.

## 26/12 17:13 · sessao 0812b5d19b7e · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 16 | proximo: corrigir o criterio do item 5(a); demais itens seguem | onde: app/docs/CORTES.md:1032
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 vermelho | 6 verde | 7 verde | ORDEM verde [nao verificado]

**DIVERGENCIA**

- **D1 — Item (5a).** O aval manda "repetir a sonda lista_dp" para determinar minutos a pagar. Essa sonda usou 42 h (`app/docs/RELATO.md:3814`). O EC141-SOLTA-E-MEDE determina expressamente o teto de **42h34 na semana mista de 14 a 20/12** (`app/docs/CORTES.md:1032`). A regra anterior permanece vigente. Repetir pelo teto de 2554 minutos. O item (5b) pode seguir.

**OBSERVACAO**

1. **Item (1).** O cadastro de 17/12 cabe na estrutura atual. A última migration de core continua sendo `app/core/migrations/0017_aplicacaoconvencao.py:10`; a 0018 está disponível. Colaboradores avançou até 0059 (`app/colaboradores/migrations/0059_ligacao_conta.py:8`). A dependência 0057 continua existente.

2. O campo `repousos_semana` já existe no patch, mas ainda precisa entrar na main. As três vigências e seus valores estão corretos. A migration nova semeia dados, conforme a exigência de vigência do `app/docs/BACKLOG.md:2044`. Fonte: x_5, migration proposta `0018_carga_semanal.py:14`.

3. Uma adaptação necessária no patch é impedir que a exceção de carga por posto reduza os repousos gerais. O formulário antigo permite informar ambos livremente, enquanto o novo aval determina os repousos para todos os postos (`x_1_aval.txt:5`; x_5, `app/core/views_config.py:438`).

4. Reancorar as URLs e telas sobre as configurações atuais, que ganharam supervisão de campo. Regenerar o MAPA, cujo censo passou de 199/174 para 206/181 portas/trilhas. `app/core/urls.py:48`, `app/templates/core/config/hub.html:45`, `app/docs/MAPA.md:240`.

5. **Item (2).** Criação e edição pelo wizard convergem em `salvar_tipo`. A origem pode ser passada explicitamente em `wizard_salvar`, preservando os demais chamadores. `app/escala/urls.py:26`, `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:143`.

6. O ciclo atualmente é imutável na edição. A tela declara isso e o payload só recebe ciclo na criação. Considerar a mudança de ciclo na trava sem abrir uma capacidade nova de edição. `app/templates/escala/wizard_tipo_escala.html:62`, `app/escala/views_wizard.py:49`.

7. A soma nominal do cadastro pode morar em TipoEscala, reutilizando `eh_dia_trabalho`, `marcos_do_dia`, `pausas_do_dia`, a geometria da jornada e `intervalo_cadastrado`. Evitar duplicação da autoridade do previsto efetivo por pessoa e dia. `app/escala/models.py:290,335,713,952`, `app/ponto/juiz_batida.py:136`, `app/core/juizes.py:194`, `CLAUDE.md:14`.

8. `evento(estrito=True)` comporta ator, tipo, identificador, motivo, números e instante. Gravar também antes/depois, exigidos pela LEI-AKITA 7, e incluir a gravação do tipo e da trilha na mesma transação. `app/core/observ.py:94-153`, `app/core/models.py:285-305`, `CLAUDE.md:24`.

9. **Item (3).** Aceitar folga pelo chamado utiliza o próprio `salvar_tipo`, portanto seria atingido por uma trava indiscriminada. Copiar, admin e derivar possuem portas distintas. `app/chamados/services/limbo_folgas.py:84`, `app/escala/services/cadastro_tipo.py:376,391,425`.

10. O 6x1 sem dia marcado exige atualmente calendário na criação. Contar uma folga nominal para a validação não deve alterar o julgamento efetivo, que mantém o dia ligado quando falta cadastro. `app/escala/services/cadastro_tipo.py:154`, `app/escala/models.py:971-987`.

11. A conta mensal do 12x36 confere pela proporcionalidade dias × teto semanal ÷ 7. Em 31 dias, 16 × 11h = 176h, abaixo de 186h (42h) e 177h08min34s (40h). Com 12h, são 192h, excedendo **6h** na fase de 42h e **14h51min26s** na de 40h. A fase de 11h cabe também nos meses de 28, 29 e 30 dias. `x_1_aval.txt:7`.

12. **Item (4).** Reutilizar o catálogo e a resolução dos vínculos do dia, explicitando o universo de pessoas ativas, o posto da eventual exceção e os tipos indeterminados. O vínculo já tem porta própria onde cabe o aviso. `app/escala/views.py:126,166,269`, `app/colaboradores/views.py:485`.

13. **Item (5a).** Funções reais: `autoridade_do_periodo` (`app/ponto/services/espelho.py:1031`), `apurar_por_fatia` (`app/ponto/services/fechamento.py:167`) e, para os valores lavrados, `linhas_do_periodo`, `folga_paga_do_dia` e `rubricas_do_dia` (`app/ponto/services/dia_pago.py:917,951,994`). Evitar descontar duas vezes HE de feriado ou subconjuntos noturnos.

14. **Item (5b).** A afirmação confere no ramo citado: MotorComercial desconta do limite somente a pausa com marcos, embora retire a pausa batida do trabalhado. O turno partido noturno herda a apuração diária que consulta `_jornada_do_dia`; o juiz do previsto ignora `intervalo_duracao_min`. A fábrica decide pela geometria. `app/ponto/motor_calculo_v2.py:3674-3678,3817-3856,3551,4009,4112`, `app/escala/utils.py:2427`.

15. A sonda (b) deve partir de `autoridade_do_periodo`, ler os períodos e `dia_da_jornada` reais, a marca `intra_descontada` e a duração por `intervalo_cadastrado`. A cura anterior fornece o predicado de elegibilidade da pausa batida, restrito à pontualidade. `app/ponto/services/espelho.py:1031`, `app/ponto/motor_calculo_v2.py:1155-1204,3743`, `app/ponto/juiz_batida.py:136`, `app/docs/CORTES.md:1072-1077`.

16. **Item (7).** O portão de zero mudança é coerente com o patch. `get_motor_cct` injeta parâmetros convencionais específicos; os três campos novos não entram nessa injeção. O banco de horas permanece com 2640 minutos. As datas são consultadas no início da fatia, sem necessidade de mudar essa fronteira nesta obra. `app/core/regua_cct.py:458-490`, `app/ponto/motor_calculo_v2.py:3631,3895`, `app/ponto/services/fechamento.py:977-1007`.

**DEMAIS CONFERENCIAS**

- Item (6) preserva a medida de 05/01 e o retorno dos resíduos ao Ronald. `app/docs/CORTES.md:1034`.
- ORDEM: compatível com a precedência expressa, a preservação do voo e o estacionamento só da obra bloqueada. `app/docs/CORTES.md:2167,2192`, `CLAUDE.md:191-202`.
- Proibido e Pronto: compatíveis com MENOS-E-MAIS, zonas invioláveis e escopo literal. Continuam exigidos dossiê atualizado, volta intermediária, censo de leitores/escritores e recibo APROVA-DIFF. `CLAUDE.md:124-136,150-183`, `.claude/skills/fila-e-dossie/SKILL.md:32`, `.claude/skills/codex-e-agentes/SKILL.md:27`.
- IMPACTO: 14 completos/3434 min e 15 parciais/1193 min conferem. Também conferem 186 ativos/111 tipos semanais, 346 ativos de outros ciclos e 91 acima da referência. `x_6_numeros_das_sondas.txt:1,8,9`.
- CASO-DE-ORIGEM: 6 × 440 = 2640 min; 5 × 504 = 2520 min; 5 × 528 = 2640 min. Corretos para jornadas líquidas, com os demais requisitos válidos. `x_1_aval.txt:4`, `app/escala/models.py:356`.

**NAO VERIFICADO**

- DOSSIE_v2/v3 integrais, PA2 literal, existência atual do commit e migrations efetivamente aplicadas em produção. A cópia é um arquivo de leitura sem histórico Git. [nao verificado] [nao verificado]
- O número de 102 sem medida consta no registro `app/docs/RELATO.md:3814`, mas o contador correspondente ficou truncado em x_6. Confirmação na fonte [nao verificado].
- A alegação de que a maior parte do excedente nasce da escala irregular exige cruzamento por pessoa, semana e causa. Os agregados fornecidos não demonstram essa proporção. [nao verificado]
- Posição atual da CHAMADO-INTERNO-NA-GAVETA-DO-COLAB na fila, minutos perdidos por HE no item (5b) e DIFF zero nas comps 12 e 01. [nao verificado]

## 26/12 17:10 · sessao d3b1e8f89988 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/tests/test_chamado_interno_fatia2.py:122

**Fatia 2, passo 1 construído** na cópia da base `ba7660249f984636b0d3ab027fe473203022d156`.

### Decisões

- Resposta pela tela e pelo app exige acesso ao chamado pelo universo do titular. `app/chamados/views.py:1151`, `app/api/views.py:981`.
- Leitura unitária, lote misto e GET do app respeitam esse universo. `app/chamados/views.py:1238,1255`, `app/api/views.py:1032`.
- A conta única alimenta `chamados_nao_lidos` e `chamados_badge`, preservando a precedência de Responder DP. `app/chamados/services/pergunta_no_app.py:146-156`.
- A seleção dos cartões corrigíveis consulta a autoridade existente. `app/chamados/models.py:2728`.
- A mensagem do DP grava e ambos os canais de aviso consultam a visibilidade do chamado. `app/chamados/services/acoes_chamado.py:351-369`.
- `_badge_colab` preservado. Seus únicos consumidores em templates estão na navbar de staff e no painel protegido de gestão. `app/core/context_processors.py:185`, `app/templates/base.html:126,173`, `app/templates/chamados/painel_gestao.html:207`, `app/chamados/views.py:814`.
- Avisos, cobrança e gestor titular têm controles de preservação nos testes novos. `app/chamados/tests/test_chamado_interno_fatia2.py:197,287`.
- Passo 2 permanece pendente, em `app/chamados/services/fio.py:1129`.

### RED e mutantes propostos

Todos os testes usam os módulos de `MODULOS_INTERNOS` e controles comuns antigo e arquivado. `app/chamados/tests/test_chamado_interno_fatia2.py:38-44`.

| Mutante a plantar | Teste que deve acusar o RED | [nao verificado]
|---|---|
| Restaurar busca crua na resposta web | `test_chamado_interno_fatia2.py:122` — aceita interno |
| Restaurar busca crua no POST do app | `test_chamado_interno_fatia2.py:126` — aceita interno |
| Restaurar busca crua no lido unitário | `test_chamado_interno_fatia2.py:149` — carimba interno |
| Restaurar filtro de titularidade no lote | `test_chamado_interno_fatia2.py:157` — `n` inclui internos |
| Restaurar carimbo global no GET | `test_chamado_interno_fatia2.py:169` — carimba interno |
| Restaurar queryset cru no contador | `test_chamado_interno_fatia2.py:197` — conta e bolinha indevidas |
| Restaurar seleção crua dos cartões | `test_chamado_interno_fatia2.py:250` — permite correção interna |
| Retirar a guarda de visibilidade no push do detalhe | `test_chamado_interno_fatia2.py:287` — envia Web Push ou FCM interno | [nao verificado]

**Conferência estática:** `git diff --check` e análise sintática dos seis arquivos concluídos. RED, mutantes, suíte e produção [nao verificado], conforme atribuição ao Code. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=chamados_do_colab, RED=app/chamados/tests/test_chamado_interno_fatia2.py:122, quem-mais-le=app/api/views_core.py:309 e app/colaboradores/views.py:1170, juizes novos=0, padrao=juiz unico.

## 26/12 17:10 · sessao 455acf77f87c · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit a9925a53a2f607c82091c1cb1d001f64232d9e7d | proximo: volta 1, corrigir GET da mensagem por ticket e certificar a inteira | onde: app/chamados/views.py:308

## Bloqueio

**1. A porta de mensagem fechou demais para chamados comuns sem ticket.**

- Antes, `GET /chamados/<pk>/followup/` redirecionava ao detalhe por ticket, que redirecionava ao detalhe local e abria o chamado comum do titular. (`x_4_diff.patch` fornecido, `app/chamados/views.py:252`)
- Agora, a guarda exige `ticket_id_glpi=<pk>` antes de permitir o redirecionamento. Um chamado comum sem ticket recebe 404. (`app/chamados/views.py:308-313`)
- O controle positivo dessa porta usa exclusivamente chamados com ticket. Os comuns sem ticket são abertos pela outra porta, deixando essa regressão escapar. (`app/chamados/tests/test_chamado_interno_colab.py:229-245`)

## Conferência das sete perguntas

**1. Caso 4389.** A exclusão precede a contagem e o limite de 50. O detalhe local usa a mesma consulta para interno e inexistente. O endereço por ticket recusa ambos antes de chamar o GLPI. (`app/chamados/views_arquivar.py:208-218`, `app/chamados/views.py:251-262,389-391`)

A sombra fornecida registra ausência na gaveta e 404 nos dois endereços, com zero colaboradores alcançando internos. Comparação integral dos cabeçalhos, corpo e tempos [nao verificado].

**2. Portas de leitura.**

| Porta | Resultado |
|---|---|
| Gaveta | Filtrada antes do total. `app/chamados/views_arquivar.py:208-218` |
| Detalhe local GET e POST | Guarda antes das mensagens e ações. `app/chamados/views.py:389-395` |
| Detalhe por ticket | Guarda antes do redirecionamento e do GLPI, inclusive na recuperação local. `app/chamados/views.py:251-285` |
| Mensagem por ticket | Internos recusados. Regressão descrita no bloqueio. `app/chamados/views.py:308-313` |
| Lista parcial | Consulta ao GLPI limitada aos tickets permitidos. `app/chamados/views.py:344-357` |
| Anexo | 403 antes da leitura do PDF. `app/relatorios/views.py:1093-1102` |

O acesso direto ao arquivo também está protegido para o colaborador comum. (`app/core/media_protegida.py:33-42`)

Outra porta de tela que exponha a conversa interna ao titular comum [nao verificado].

**3. Gestores.** Detalhe e mensagem preservam `is_staff` ou os grupos `dp_rh`, `gestor` e `admin_ti`. O anexo preserva `ver_relatorios` e o acesso do titular gestor. A gaveta pessoal exclui internos de todos. (`app/chamados/views.py:31-45,251,305-310,389-391`, `app/relatorios/views.py:21-24,1093-1102`, `app/chamados/views_arquivar.py:207-218`)

**4. Preservação.** A lista de trabalho conserva janela, silêncio, critérios de exceção e ordenação. Avisos mantém sua consulta independente e o teste responde à pergunta vinculada a cada interno. O fio administrativo conserva seu universo. (`app/chamados/services/janela_colab.py:73-134`, `app/chamados/views.py:624-658`, `app/chamados/tests/test_chamado_interno_colab.py:335-357`, `app/chamados/services/fio.py:574-598`)

**5. Regra única.** Os seis módulos estão na lista original, consumida por um único `exclude`. O campo admite vazio, tem valor padrão vazio e é não anulável. O vazio permanece acessível. (`app/chamados/services/janela_colab.py:30-53`, `app/chamados/models.py:60`)

**6. Testes.** Exercitam as rotas reais, os seis módulos da lista, controles comuns, gestores, usuário sem vínculo e duas consultas na lista de trabalho. A lacuna concreta é o GET descrito no bloqueio. (`app/chamados/tests/test_chamado_interno_colab.py:89-106,185-295,300-371`)

O anexo x_6 informa 623 testes verdes, RED na base e sete mutantes rejeitados. Execução independente [nao verificado]. [nao verificado]

**7. Escopo.** O diff fornecido contém os cinco arquivos autorizados. Alterações em ponto, folha, motor ou nas portas reservadas à fatia 2 não constam dele. Conferência independente do diff integral [nao verificado], pois a cópia não contém `.git`.

## Fila

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar a resposta completa de interno e inexistente. O teste atual verifica status e, no alias, ausência de `Location`. (`app/chamados/tests/test_chamado_interno_colab.py:139-167`)
2. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 2.** Resolver a divergência de `chamados_badge` apontada em x_3. (`app/chamados/services/pergunta_no_app.py:145-161`)
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** A gaveta ainda encaminha chamados com ticket ao detalhe exclusivo de chamados sem ticket. É condição anterior à cura. (`app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`)
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar eventual compartilhamento de `ticket_id_glpi` entre comum e interno. O campo admite duplicidade e a autorização por ticket é existencial. Ocorrência efetiva [nao verificado]. (`app/chamados/models.py:53`, `app/chamados/views.py:260-272`)

**Inteira:** resultado pendente de confirmação [nao verificado]. Após a volta 1, cabe certificar a árvore corrigida e encaminhar à leitura final do opus conforme o aval fornecido.

## 26/12 17:05 · sessao 36f23baff581 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 3e8bec9eb8af280f210d9ad3e3d0f3cfe9c2f1d4 | proximo: juncao com a main, suite inteira, bateria de host, leitura final, pouso e semana de uma porta | onde: bin/tentativa.py:135

## 1. Bloqueio anterior — curado

A primeira coleta da porta fixa seu código. `None` representa exclusivamente a ausência dessa coleta. Após a atribuição, nenhuma passagem posterior pelo laço pode alterar o código. `bin/tentativa.py:124–137`.

| Ordem das coletas | Retorno do pai |
|---|---:|
| Porta 1, PID reutilizado sai 0 | 1 |
| Porta 0, PID reutilizado sai 1 | 0 |
| Órfão de outro PID sai antes da porta | Código da porta |
| Porta 90, PID reutilizado sai 0 | 90 |
| Porta nunca coletada pelo laço | 90 |

Os cinco resultados decorrem de `bin/tentativa.py:128–137`. Enquanto a porta original ainda pode ser coletada, seu PID continua reservado. A reutilização posterior à coleta encontra o código já fixado.

Não encontrei outra ordem normal de coleta capaz de trocar o código da porta. A reprodução com reutilização real de PID é relatada no aval. A prova desta volta usa a substituição de `waitpid`. `x_3_avais.txt:2–6`, `bin/tests/test_tentativa.sh:285–298`.

## 2. Regressões da cura

| Situação | Resultado |
|---|---|
| Porta sai 90 normalmente | Pai devolve 90. Fechamento íntegro com esse código produz estado vermelho. `bin/tentativa.py:91–121,128–137`. |
| Porta morre isoladamente por sinal | Pai converte o sinal em `128+sinal`. C20 confere KILL → 137. `bin/tentativa.py:136–137`, `bin/tests/test_tentativa.sh:284`. |
| Porta sai 75 | Continua `sem vez`, com rc 75 no lançador. `bin/tests/test_tentativa.sh:199–202`. |
| Stop, TERM ou KILL antes do nascimento da porta | Se atingirem o pai, fechamento por sinal e vermelho. Sem fechamento, `sem fim`. Ensaio específico nesse instante [nao verificado]. `bin/tentativa.py:73–121,124–127`. |
| Stop, TERM ou KILL com a porta viva | C2 e C3 conferem vermelho e fim por TERM. O ensaio específico de KILL nessa fase [nao verificado]. `bin/tests/test_tentativa.sh:169–181`. |
| Stop, TERM ou KILL depois da coleta da porta, com filho vivo | C16 exige rc 90, vermelho e fim cru por sinal nos três ramos. `bin/tests/test_tentativa.sh:161–178,248`. |
| Tempo estourado com descendente vivo | C9 exige `timeout/killed/TERM`, rc 90 e vermelho. `bin/tests/test_tentativa.sh:213–217`. |
| OOM após a coleta da porta | C18 exige rc 90, vermelho e `oom-kill`. `bin/tests/test_tentativa.sh:258–261`. |
| OOM antes do nascimento, na porta ou no próprio pai | A política de parada e a regra do verde permanecem iguais. Vítima, fechamento e código exato em cada instante [nao verificado]. `bin/tentativa.py:73–96,157–160`. |
| Intervenção quando todos já terminaram | Se o pai concluiu normalmente em 0 antes da intervenção, o verde é legítimo. Se a intervenção determinar seu fim por sinal, será vermelho quando registrado. O desempate na VM [nao verificado]. `bin/tentativa.py:73–75,131–137`. |

A cura mantém o retorno normal condicionado a `ChildProcessError`. Um descendente que nunca termina continua podendo segurar o verbo `pai` direto. Na unidade existe o teto de execução e a fase de parada de 60 segundos. Nenhuma dessas condições mudou nesta volta. `bin/tentativa.py:124–137,157–158`, `x_6_so_esta_volta.patch:5–21`.

Matar deliberadamente apenas o filho continua no buraco **13**. Pista e contêiner sobrevivente continuam nos buracos **4 e 5**. `x_2_desenho.md:214–229`.

## 3. C20 e C7

**C20 prova a origem pelo motivo certo.** Percorre `main()` → `pai()` diretamente, sem lançar unidade, sem `sudo` e sem precisar fabricar uma reutilização real de PID. O primeiro status vem de uma porta real. A segunda resposta usa seu mesmo PID e status zero. `bin/tests/test_tentativa.sh:285–295`, `bin/tentativa.py:203–207`.

As duas respostas precisam ser consumidas. Se o pai retornar após a primeira ou a segunda entrega do gerador, `gi_frame` ainda existe e o ensaio devolve 2. O terceiro pedido chega ao `waitpid` real, que encerra o gerador por ausência de filhos. O teste também exige stderr vazio, impedindo que uma exceção com traceback e rc 1 passe pelo resultado esperado. `bin/tests/test_tentativa.sh:39–43,289–298`.

Há uma limitação nos subcasos com retorno esperado 90. Se a primeira espera real já encontrar ausência de filhos, o gerador encerra sem entregar status e pode satisfazer esse retorno. O subcaso principal, com retorno esperado 1, falharia nessa situação. A implementação lida mantém o `Popen` vivo e fixa o primeiro status recebido. `bin/tests/test_tentativa.sh:285–298`, `bin/tentativa.py:127–137`.

O RED contra o código guardado e o P7 apresentam exatamente `rc esperado 1, veio 0`. `x_4_provas.txt:12,31,78`.

**C7 entrega a segunda prova do aval.** A porta falsa sai 1 dentro da unidade. O teste exige simultaneamente: [nao verificado]

- rc 1 do lançador;
- estado `vermelho`, com rc 1 da consulta;
- duas linhas no registro;
- fechamento `exit-code/exited/1`.

`bin/tests/test_tentativa.sh:45–75,199–205`.

### Bateria e dispensas

C20 está entre os seis casos executados antes da verificação obrigatória do barramento. Os 14 casos dependentes de systemd aparecem integralmente na linha `DISPENSADOS`. O coletor da bateria preserva essa linha no resumo verde. `bin/tests/test_tentativa.sh:300–310`, `bin/suite_impacto_host.sh:75–90`.

**Ressalva na prova fornecida:** a seção denominada “a bateria sem o systemd” contém os mesmos 20 verdes da VM e nenhuma linha `DISPENSADOS`. Essa saída não corresponde ao ramo sem barramento do código. A execução efetivamente sem barramento fica **[nao verificado]**. `x_4_provas.txt:55–76`, `bin/tests/test_tentativa.sh:301–310`.

A inclusão de C20 na bateria está entregue pelo código. A prova da bateria completa pertence ao próximo passo autorizado. `x_3_avais.txt:6,8–9` e emenda, itens (2) e (3).

## 4. Teto e força dos casos anteriores

| Arquivo | Contagem conferida | Teto |
|---|---:|---:|
| `bin/tentativa.py:221` | 221 | 225 |
| `bin/tests/test_tentativa.sh:310` | 310 | 310 |

O código ganhou uma linha. O selo ganhou vinte. As alterações são o novo caso, sua seleção, sua integração na bateria e o reforço de C7. Nenhuma asserção anterior foi removida ou afrouxada nesta volta. `x_6_so_esta_volta.patch:5–73`.

Os 19 casos anteriores e C20 aparecem verdes na prova da VM. `x_4_provas.txt:33–54`.

Permanecem as limitações anteriores de C2/C3 quanto ao nascimento da porta, de C9 quanto à prova explícita da coleta da porta e de C17 quanto à distinção entre fim do pai e fim do cgroup. A margem do teto de 53 segundos sob carga também permanece [nao verificado]. `bin/tests/test_tentativa.sh:4–5,52–65,169–181,213–217,249–257`.

## 5. Escopo

O diff desta volta apresenta somente `bin/tentativa.py` e `bin/tests/test_tentativa.sh`. O diff inteiro de pouso também contém o coletor da dispensa e seu teste, provenientes das voltas anteriores. `x_6_so_esta_volta.patch:1–73`, `x_1_diff.patch`, `bin/suite_impacto_host.sh:75–90`, `bin/tests/test_suite_impacto.py:761–789`.

A unidade criada é transitória, com `--collect`. A busca na cópia encontrou referências ao registro e ao supervisor concentradas na implementação, no selo e no coletor da sua dispensa. Nenhuma ligação operacional nova foi encontrada. `bin/tentativa.py:16–17,154–163`, `bin/tests/test_tentativa.sh:123–145`, `bin/suite_impacto_host.sh:75–78`.

A comparação independente dos objetos Git com `b60bd3341` está [nao verificado]. A cópia disponível veio sem o repositório Git. A comparação desta volta se sustenta em x_6 e no conteúdo conferido dos arquivos.

## 6. Os 25 defeitos plantados

O anexo contabiliza 19 defeitos de código e seis de teste ou integração. Todos aparecem mortos. A tabela distingue o motivo demonstrado pelo diagnóstico. `x_4_provas.txt:2–31`. [nao verificado]

| Defeito | Motivo da queda | Onde |
|---|---|---|
| T1 | Modo VM aceitando falta de barramento | `test_tentativa.sh:303–308` |
| T2 | Falta da dispensa ou de um dos seis verdes | `test_tentativa.sh:302–305` |
| T3 | C10 falho aceito como verde | `test_tentativa.sh:99–104,300–302` | [nao verificado]
| I1 | Dispensa de outro selo incluída | `test_suite_impacto.py:767–781` |
| I2 | Ordem ou composição incorreta do resumo | `test_suite_impacto.py:781` |
| I3 | Dispensa após o resumo final | `suite_impacto_host.sh:88–90` |
| M1 | Resultado inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M2 | Forma inválida aceita como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M3 | Código inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M4 | Unidade ausente com abertura classificada incorretamente | `test_tentativa.sh:182–187` |
| M5 | Porta executada sem abertura gravada | `test_tentativa.sh:99–104` |
| M6 | TERM produzindo rc 0 | `test_tentativa.sh:169–180` |
| M7 | Código 75 perdendo `sem vez` | `test_tentativa.sh:199–202` |
| M8 | Morte do esperador impedindo o fechamento verde posterior | `test_tentativa.sh:206–212` | [nao verificado]
| M9 | Argumento secreto exposto no diário | `test_tentativa.sh:218–232` |
| N1 | Fechamento órfão aceito como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| N2 | Campo duplicado aceito como verde | `test_tentativa.sh:93,116–120` | [nao verificado]
| N3 | Abertura duplicada aceita como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| P1 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P2 | OOM produzindo rc 0 | `test_tentativa.sh:258–261` |
| P3 | Saída 255 perdida, retornando 90 | `test_tentativa.sh:263–267` |
| P4 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P5 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P6 | Saída 1 perdida, retornando 0 | `test_tentativa.sh:263–267` |
| P7 | Segunda coleta sobrescrevendo o código 1 | `test_tentativa.sh:285–298` |

As mensagens de M1–M3, N1–N3 e P7 identificam diretamente a condição violada. P1, P4 e P5 apresentam o mesmo diagnóstico. A alteração exata de cada mutante, sua aplicação individual e a distinção entre esses três estão [nao verificado], pois x_4 fornece resultados e mensagens, sem os respectivos patches.

### Defeito que escaparia

Uma trava escrita como `and not codigo` aceitaria sobrescrever a primeira coleta quando a porta saísse 0. C20 exercita reutilização após 1 e 90, mas seu caso de saída 0 tem somente a coleta real. Portanto, uma sequência **0 → 1** com PID reutilizado escaparia desse ensaio.

O código entregue usa corretamente `codigo is None`, que fecha essa sequência. A lacuna de cobertura fica na fila dos selos. A execução desse mutante adicional está [nao verificado]. `bin/tentativa.py:135–137`, `bin/tests/test_tentativa.sh:282–298`.

Também falta um ensaio determinístico em que um órfão de PID diferente seja coletado antes da porta. A comparação de PID no código cobre essa ordem. `bin/tentativa.py:131–137`.

## 7. Fila — cinco itens mantidos

Nenhum item anterior se tornou bloqueio pela alteração desta volta. O bloqueio da reutilização de PID foi curado e a prova pendente do pouso recebeu prazo explícito no novo aval. `CLAUDE.md:166–174`, `x_3_avais.txt:5–10`. [nao verificado]

1. **Leitores do registro.** Vocabulário dos códigos 2, 3 e 137, diferença entre resultado da unidade e código, limite do censo literal. O código 71 permanece no buraco **12**. Registro forjado permanece nos **10 e 11**. `bin/tentativa.py:83–121`, `bin/volta_intermediaria.sh:8–13`, `x_2_desenho.md:214–229`.
2. **Selos do ESMERIL.** Limitações anteriores, cobertura de 0 → 1, coleta anterior de órfão e inconsistência da transcrição sem barramento. `bin/tests/test_tentativa.sh:4–5,169–181,213–217,254–298`, `x_4_provas.txt:55–76`.
3. **Isolamento da volta e da inteira.** Descendência fora da unidade, pistas e contêineres, buracos **4 e 5**. `bin/tentativa.py:157–158`, `x_2_desenho.md:218–219`.
4. **Exposição da porta.** Ambiente selecionado e diagnósticos em falhas de lançamento. C11 cobre o argumento secreto em uma execução bem-sucedida. `bin/tentativa.py:154–163,215–217`, `bin/tests/test_tentativa.sh:218–232`.
5. **RUNNER-ORQUESTRADOR.** Semana de uma porta depois do pouso e os demais portões do aval. `app/docs/CORTES.md:827–831`, `x_3_avais.txt:10–11`.

## Próximo

Seguir a precedência da emenda das 16:57, aguardar a GAVETA na condição autorizada e executar a junção com a main, suite inteira, bateria de host, leitura final Opus com APROVA-DIFF e pouso próprio. A volta do meio foi dispensada. A semana de uma porta começa depois do pouso. A execução dessas etapas está [nao verificado]. `x_3_avais.txt:8–10` e emenda, itens (1)–(5). [nao verificado]

Leitura exclusivamente estática, com as provas da VM fornecidas. Uma janela de leitura de 146 linhas excedeu o limite solicitado de aproximadamente 120. `bin/tests/test_tentativa.sh:1–146`.

## 26/12 17:01 · sessao 07812121e09d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: verificador sobre 3e8bec9eb, respeitada a vez da VM | onde: x_1_aval.txt:5
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O corte do Ronald vale como ordem nos seus limites (CLAUDE.md:212-215).

**OBSERVACAO**

1. **Item (1).** Fatia 1 do sigilo → GAVETA → registro → Haiku. Obra encerrada, estacionada em lei ou `!`, ou devolvida ao Ronald libera a seguinte. Confere com CLAUDE.md:191-198 e .claude/skills/fila-e-dossie/SKILL.md:12-13. Dependência real de código continua valendo (:35).

2. **Item (2).** Pode rodar o verificador já, com x_5, assim que houver disponibilidade conforme o item (1). A exigência anterior de ruff, volta e bateria está integralmente abrangida pela dispensa (CLAUDE.md:150-154; app/docs/CORTES.md:848-849). A inteira antes do **opus final** continua obrigatória (.claude/skills/cura-e-selos/SKILL.md:50-54).

3. **Item (3).** PROVA-POR-ENTRADA exige que a bateria de pre-opus e pouso «roda tudo, sempre» (app/docs/CORTES.md:1039). A bateria única integral satisfaz essa exigência. A reutilização na mesma árvore está expressamente autorizada pelo novo corte. O pouso próprio satisfaz a L-105 (app/docs/LEIS.md:133).

4. **Item (3).** Se a junção mudar a árvore, repetir também os casos da VM e os defeitos plantados pertinentes, conforme x_3:8 e app/docs/CORTES.md:1605,1685. Certificar a inteira com motivo de pouso, conferir os arquivos contra a candidata e obter APROVA-DIFF do diff efetivo (.claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:41-42; .claude/skills/codex-e-agentes/SKILL.md:28-34).

5. **Itens (4) e (5).** O retorno da REGRA DO TETO está confirmado: três baterias caíram dividindo a VM (app/docs/CORTES.md:1462,1469). Largada com carga de 1 min <5, VM exclusiva até o rc, uma repetição por queda de teto, com os números registrados (x_4, TXT-ECONOMIA-PRODUTO-V2).

6. **Itens (4) e (5).** Se sigilo ou GAVETA precisarem da VM antes da largada da bateria, têm precedência. Durante a bateria, esperam o rc; depois retomam a prioridade. O sigilo pronto pousa antes do registro. Entrada de código autorizada exige refazer suite e bateria uma vez, dentro das mesmas três horas. A segunda queda de infra, prazo vencido ou virada do dia devolve o registro ao Ronald (x_1_aval.txt:4,7-8). O ensaio do dia continua exigível (.claude/skills/raias-e-pouso/SKILL.md:18).

7. **Item (6).** A exceção temporal do Haiku está escrita: antes da janela conserva a vez, inclusive de pouso se estiver pronto. Durante a janela, construção nas pistas segue. Não encontrei ordem viva incompatível e não dispensada. DUAS-RESPOSTAS preserva a ordem anterior das telas; as outras três predecessoras da GAVETA já pousaram (app/docs/CORTES.md:2093,2192; app/docs/BACKLOG.md:3053,3057,3060).

8. **Proibido e Pronto.** Compatíveis com o escopo literal e o rito do pouso (CLAUDE.md:31-34; app/docs/CORTES.md:1688-1689). A exceção documental conserva a L-106 (app/docs/LEIS.md:134). Registrar o início da semana e medir o primeiro efeito real antes de marcar o instrumento FEITO (.claude/skills/raias-e-pouso/SKILL.md:68-72).

9. **Conferência numérica.** Bate: hash 3e8bec9eb, rc=0 às 15:50:19, colhido às 15:52, 20/20 casos, 19+6=25 defeitos, 221/225 e 310/310 linhas, ruff=0. A linha do sigilo às 16:13 também bate (x_5, prova_reg6/r.rc:1; RELATO:24088,24106).

**NAO VERIFICADO**

- Registro dos cinco avais recentes de 26/12 ausentes do CORTES da cópia, considerados pelos anexos fornecidos. [nao verificado]
- Conteúdo integral da candidata, execução original da prova da VM, disponibilidade atual da VM e futuros recibos de pouso. [nao verificado] [nao verificado]

## 26/12 17:00 · sessao e9b102bcec83 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: abrir fatia 2 na vez do A5 | onde: app/chamados/services/pergunta_no_app.py:145

**DIVERGENCIA**

Nenhuma. O corte resolve integralmente o A2, inclusive a restrição anterior sobre as chaves de `/api/me/`. CLAUDE.md:211-215; app/docs/CORTES.md:1875-1882; x_1_aval.txt:1.

**OBSERVACAO**

1. A conta de chamados não lidos é única nos dois kernels. app/chamados/services/pergunta_no_app.py:145-161; app/api/views.py:323-327; app/api/views_core.py:309-313.
2. Responder DP mantém precedência e conta independente. O Pronto sobre desaparecer a bolinha refere-se à bolinha vermelha, na ausência de perguntas pendentes. app/chamados/services/pergunta_no_app.py:143-156.
3. O GET de chamados do app conta mensagens não lidas por chamado separadamente. app/api/views.py:1112-1137.
4. Meu Atendimento conta chamados não lidos por aba e total; os cartões também verificam mensagens individualmente. app/chamados/views.py:698-745; app/templates/chamados/partials/_card_atendimento.html:53-61.
5. O painel administrativo lê a mesma bolinha. Sua aba Mensagens tem outra soma; a Central conta mensagens do colaborador para o DP. app/colaboradores/views.py:1166-1170; app/templates/colaboradores/partials/painel_colaborador.html:39,196; app/chamados/services/painel.py:364-371.
6. Dashboard atual e Android 35 exibem Avisos pela conta de perguntas; Chamados segue sem número. O template antigo ainda referencia `chamados_nao_lidos`. app/core/views.py:253-273; app/api/painel_do_app.py:49-50; app/templates/core/dashboard_colaborador.html:90-91.
7. O context processor conta fila de chamados, com autoridade própria dessa finalidade. app/core/context_processors.py:59-90,185-189.
8. IMPACTO confere com o anexo, 41 chamados de 40 pessoas, portanto até 40 colabs. A alteração restrita tem 0 min e nenhuma competência. x_4_nao_lidos_por_motivo.md:11; app/chamados/services/pergunta_no_app.py:145-161.
9. Proibido e Pronto cabem juntos na fatia 2, preservando o universo dos comuns e reutilizando a exclusão dos internos. A vez do A5 é válida. app/chamados/services/janela_colab.py:30-37; CLAUDE.md:211-215; x_2_aval_que_este_responde.txt:6-9.

**NAO VERIFICADO**

- Produção, quantidade efetiva de bolinhas vermelhas afetadas, código nativo, vagas e cruzamentos das cópias vivas. [nao verificado]
- Registro dos dois cortes de 26/12 à tarde na cópia. Considerados pelos anexos fornecidos. [nao verificado]

## 26/12 16:57 · sessao c7341a67e07c · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar recorte e mutantes | onde: app/chamados/views.py:248

- Detalhe por ticket volta a ter o redirecionamento local como primeiro `if`, preservando a recusa 404. `app/chamados/views.py:253`.
- Detalhe local passa a classe ao `get_object_or_404` para gestores e o universo do titular para os demais. `app/chamados/views.py:389`.
- Teste novo cobre os seis módulos internos e chamados comuns, exigindo 404, ausência de gravação e nenhuma chamada ao GLPI. `app/chamados/tests/test_chamado_interno_colab.py:185`.
- Mutantes propostos: substituir o universo filtrado pelo queryset irrestrito no detalhe por ticket e pela classe irrestrita no detalhe local. A morte dos mutantes está [nao verificado].
- Os dois testes vizinhos permanecem intactos. `app/core/tests/test_selo_volta_ao_contexto.py:608`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:243`.
- Sintaxe conferida em memória e diff restrito aos dois arquivos autorizados. Suíte e caso 4389 pela porta real [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=universo acessível ao titular, RED=app/chamados/tests/test_chamado_interno_colab.py:185, quem-mais-le=app/chamados/views.py:251,390, juizes novos=0, padrao=juiz unico.

## 26/12 16:45 · sessao 72b43bb89b8c · PWA-CIRCULO-TEXTO-INTERVALO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit d641278ccefdd3a7bf6d86e991a7a67357b1b9d0 | proximo: conferir fonte ampliada | onde: app/core/tests/test_circulo_de_bater_geometria.py:22

**1. Caso de origem**

- A cura limita o texto a 104 px, centraliza e preserva a fonte de 15 px e o círculo de 132 px. `app/templates/core/dashboard_colaborador_v2.html:32-38`
- As três frases possíveis estão cobertas nas larguras de 360 e 412 px, nas duas telas. A execução fornecida passou. `app/ponto/services/tela_de_bater.py:29-33` · `x_4_testes_e_defeitos.txt:1`

**2. Regressões**

- O diff preserva destino do clique, nome acessível, cores e autoridade do texto. `app/templates/core/dashboard_colaborador_v2.html:31-38`
- A aparência no aplicativo nativo permanece [nao verificado].

**3. Qualidade do teste** [nao verificado]

- Mede geometria real no Chromium, com os quatro cantos de cada linha dentro do raio útil. `app/core/tests/test_circulo_de_bater_geometria.py:27-43,121-131`
- RED e mutantes de centralização, fonte menor e linha única falharam. As mensagens individuais das falhas estão [nao verificado]. `x_4_testes_e_defeitos.txt:2-7`
- O relógio das views está fixado. `app/core/tests/test_circulo_de_bater_geometria.py:98-103`
- **Fila 1:** a sonda varia a família tipográfica, mas não amplia a fonte nem confirma qual fonte foi efetivamente utilizada. Também não verifica visibilidade ou recorte por ancestrais. `app/core/tests/test_circulo_de_bater_geometria.py:22-55`

**4. Leis e demais leitores**

- Nenhuma nova infração às LEIS-UI identificada no diff. A autoridade única do texto continua preservada. `app/docs/LEIS-UI.md:23-29` · `app/ponto/services/tela_de_bater.py:29-33`
- O segundo template foi medido e passou. Ambos estendem literalmente `base.html`. `app/templates/ponto/bater_ponto_v2.html:1,116` · `app/templates/core/dashboard_colaborador_v2.html:1` · `x_4_testes_e_defeitos.txt:1`
- **Fila 2:** infração preexistente à L10 pelos emojis de câmera e localização, fora do círculo. `app/docs/LEIS-UI.md:120-121` · `app/templates/ponto/bater_ponto_v2.html:90,98`

Hash conferido independentemente [nao verificado]. A cópia não contém metadados Git acessíveis. Nenhum teste foi reexecutado. [nao verificado]

## 26/12 16:44 · sessao 3f70af30fe67 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/services/janela_colab.py:49

**Decisões implementadas**

- Autoridade única `chamados_do_colab`, reutilizando `MODULOS_INTERNOS`, inclusive na lista de trabalho. `app/chamados/services/janela_colab.py:49`
- Gaveta, total e filtros de datas respeitam o universo permitido, inclusive para titular gestor. `app/chamados/views_arquivar.py:208`
- Detalhes local e por ticket recusam internos com 404, antes do redirecionamento ou da gravação. `app/chamados/views.py:253,393`
- Mensagem por ticket e lista parcial respeitam o mesmo filtro. `app/chamados/views.py:310,346`
- Anexo exige acesso ao chamado pelo titular comum, preservando a autorização administrativa `ver_relatorios`. `app/relatorios/views.py:1093`
- Dez testes novos com relógio fixo, os seis módulos, controles comuns antigos e arquivados. Os três testes anteriores foram preservados. `app/chamados/tests/test_chamado_interno_colab.py:47,69`

**Mutantes para o Code**

| Mutante | Teste que deve rejeitá-lo | [nao verificado]
|---|---|
| Remover a exclusão em `chamados_do_colab` | `test_lista_de_trabalho_preserva_janela_silencio_ordem_e_consultas_e_gaveta_so_comuns` — linha 328 |
| Restaurar consulta crua na gaveta | `test_gaveta_html_total_e_datas_so_comuns_tambem_para_titular_gestor` — linha 131 |
| Restaurar consulta crua no detalhe local | `test_detalhe_local_get_e_post_404_sem_mensagem_nem_estado_gravado` — linha 138 |
| Restaurar consulta crua no detalhe por ticket | Testes das linhas 155 e 183 | [nao verificado]
| Restaurar consulta crua na mensagem por ticket | Teste da linha 196 | [nao verificado]
| Restaurar consulta crua na lista parcial | Teste da linha 215 | [nao verificado]
| Restaurar consulta crua no anexo | Teste da linha 235 | [nao verificado]

Todos os testes citados estão em `app/chamados/tests/test_chamado_interno_colab.py`. RED, mutantes e controles administrativos em execução [nao verificado].

**Censo adicional**

- A verificação pública de autenticidade por hash apresenta metadados do PDF. O alcance por titulares de chamados internos está [nao verificado]. `app/chamados/views.py:1293`, `app/templates/chamados/verificar_pdf.html:37`

**Entrega**

Sintaxe Python e `git diff --check` conferidos. Ruff indisponível localmente. Suíte, caso 4389 e resultado em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=chamados_do_colab, RED=app/chamados/tests/test_chamado_interno_colab.py:69, quem-mais-le=x_2 seção 2, juizes novos=0, padrao=juiz unico.

## 26/12 16:43 · sessao 66a6c7dcea68 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte; leitura final do Opus | onde: app/core/views_ia.py:947

- **B01:** Desempate limitado aos candidatos oferecidos, com visibilidade revalidada e prioridade da ação explícita. RED em `app/core/tests/test_ia_catalogo_chat.py:258,288,733`. Mutantes propostos: retornar `None` na recusa, remover o limite das referências ou inverter a prioridade da ação.
- **B02:** Histórico restaurado ao envio, com retirada individual das perguntas do catálogo. RED em `app/core/tests/test_smoke_clique_ia_perguntar.py:218,284,327,384,406`. Mutantes propostos: atrasar a gravação, remover perguntas pelo texto ou descartar erros gerais.
- **B04:** Parâmetros canônicos preservados na recusa parcial do arquivo. RED em `app/core/tests/test_ia_catalogo_arquivo.py:552`. Mutante proposto: retirar `guardado=True`.
- **B05:** Ausências calculadas pelo dia da resposta, inclusive com período explícito. RED em `app/core/tests/test_ia_catalogo_arquivo.py:144`. Mutante proposto: voltar a usar o dia do clique.
- **B07:** As quatro menções de anexo preservam as ações. Pedidos efetivos de relatório mantêm a precedência. Matriz integral em `app/core/tests/test_ia_catalogo_chat.py:616`. Mutantes propostos: retirar a exclusão das menções ou eliminar a exceção do relatório.

As tabelas de verbos e gatilhos conferem com x_4, inclusive na ordem. `app/core/intake.py:145,167`.

**Resultado após a cura:** sintaxe Python conferida por AST. RED, verde funcional, mutantes e suíte [nao verificado], conforme o rito reservado ao Code e ao Opus. [nao verificado]

## 26/12 16:37 · sessao ba2efb229854 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: construir depois da A2, da LISTA e da fatia 1 da velocidade, teto de 2 voltas | onde: app/chamados/services/pergunta_no_app.py:145

# CONTRATO — CHAMADOS-NAO-LIDO-FORA-DA-TELA

## 1. RESULTADO

- A gaveta Arquivados mostra primeiro os chamados com mensagem nova escrita pelo DP, de qualquer data. `app/chamados/views_arquivar.py:197` — x_1_aval.txt, item B.
- Abrir a conversa marca suas mensagens como lidas. `app/chamados/services/nota.py:126`
- O ícone Chamados no aplicativo e na PWA mostra quantas conversas ainda precisam ser lidas. `app/api/painel_do_app.py:50`, `app/templates/core/dashboard_colaborador_v2.html:82`
- Cada conversa lida reduz o número até zero. Mensagens automáticas e históricos de autoria indeterminada ficam disponíveis para consulta. `app/chamados/models.py:1887` — x_1_aval.txt, item B.

## 2. O NÚMERO

**Fonte única:** ampliar a conta existente em `projecao_do_app`, reutilizando o universo do titular entregue pela A1. Unidade de contagem = chamado distinto com pelo menos uma mensagem humana do DP, escrita após o pouso, ainda não lida. `app/chamados/services/pergunta_no_app.py:131-161`, `app/chamados/services/janela_colab.py:49`

Hoje exige `VIVOS`. Pelo aval B, retirar essa restrição: encerrados, arquivados e antigos acessíveis também contam quando satisfazem o predicado. Encerrar uma conversa não equivale a lê-la. `app/chamados/catalogo/motor.py:24-31`, `app/chamados/services/pergunta_no_app.py:145`

| Leitor | Hoje | Contrato |
|---|---|---|
| App 34 e iPhone | Chaves antigas de `/api/me/` | Exposição condicionada ao caminho comprovado até a gaveta. `app/docs/CORTES.md:1875` |
| App 35 | Chamados com número zero | Número único em `painel`. `app/api/painel_do_app.py:50` |
| PWA | Ícone sem número | Mesmo número recebido pela view. `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:82` |
| `/api/me/` | Projeção comum | Mesma autoridade nos dois kernels. `app/api/views.py:323`, `app/api/views_core.py:309` |
| Painel do colaborador | Badge com prioridade para perguntas | Preserva apresentação e prioridade, lendo a conta corrigida. `app/colaboradores/views.py:1169`, `app/templates/colaboradores/partials/painel_colaborador.html:195` |
| Abas de Chamados | Contagem própria | Leem subconjuntos da mesma seleção de não lidos. `app/chamados/views.py:698-745` |

O badge administrativo é de outra finalidade, alimentado pela fila de decisão. `app/core/context_processors.py:185`, `app/templates/base.html:173`

**Gaveta:** seção superior com todos os não lidos elegíveis, inclusive os da lista corrente. A busca por datas e o limite atual de 50 aplicam-se ao histórico de consulta, garantindo acesso a todos os marcados. `app/chamados/views_arquivar.py:207-220`

**Com ticket:** conta pelas mensagens locais de `FollowupChamado`. Corrigir o link da gaveta, que hoje aponta sempre para `detalhe_local`, cuja consulta exige ausência de ticket. Abrir pelo detalhe GLPI e apresentar as mensagens locais do titular, pois hoje esse detalhe carrega os followups do GLPI. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:270-297,396`

**Encerrado:** abre no detalhe correspondente, local ou GLPI, e pode ser lido sem reabertura. `app/chamados/views.py:247,392,586`

Impacto informado em x_2: 273 chamados fora da lista, 194 pessoas, sendo 173 antigos, 59 arquivados e 41 internos. Quantidade efetiva de mensagens humanas e número após o pouso [nao verificado]. [nao verificado]

## 3. CARIMBO DE LIDO

O GET `/api/chamados/v2/` seleciona os chamados da janela, mas carimba todas as mensagens do colaborador antes de montar a resposta. `app/api/views.py:1006,1031,1113`

Contrato:

- Materializar a resposta e recolher os IDs das mensagens efetivamente serializadas.
- Carimbar exclusivamente esses IDs, pelo escritor `nota.marcar_lidas`, com a guarda do titular herdada da A2.
- Devolver na mesma resposta `chamados_nao_lidos` calculado após o carimbo. Os campos por cartão conservam a informação de novidade da fotografia entregue.
- Mensagem gravada concorrentemente após a fotografia permanece não lida. `app/api/views.py:1113-1175`, `app/chamados/services/nota.py:126-133`

**Versões e caminho até a gaveta:**

- Android 35 entra pela página `/chamados/meu-atendimento/`, cujo botão Arquivados abre a gaveta. `app/api/painel_do_app.py:50`, `app/templates/chamados/meu_atendimento.html:45`
- A API atende uma tela nativa de Chamados. A versão 34 efetivamente chamar `/api/chamados/v2/`, e o iPhone chamar essa mesma porta, estão [nao verificado]. `app/api/views.py:1033`
- Existe a ponte autenticada para ambos chegarem à página web: `/api/webview/token/`, com `next=/chamados/meu-atendimento/`, seguida de `/webview/entrar/`. `app/api/views.py:2996-3022`, `app/core/views.py:1241-1259`
- A existência de botão ou navegação utilizável nessa direção nos dois binários antigos está [nao verificado].
- Para cliente legado sem percurso comprovado, suprimir o número de mensagens nas chaves de apresentação legadas, usando zero no campo numérico e preservando o badge de perguntas. É supressão de apresentação da conta única. O app 35 recebe a conta pelo `painel`. `app/docs/CORTES.md:1781,1874-1877`, `app/api/views.py:368-383`

A supressão precisa ser comprovada nas chaves efetivamente consumidas pelos clientes antigos. O código dos binários está fora desta cópia. `app/docs/CORTES.md:1781`

## 4. MENSAGEM NOVA DE CHAMADO JÁ VISTO

`chamLidos` guarda o ID do chamado permanentemente no navegador. Uma mensagem nova no mesmo chamado não produz ID novo. Além disso, o navegador registra o chamado como visto sem esperar o sucesso do POST. `app/templates/chamados/meu_atendimento.html:161-177`

Cura: retirar essa autoridade do `localStorage`. A fotografia das mensagens novas vem do servidor; a aba visível confirma os IDs das mensagens apresentadas. Repetição é idempotente. As portas unitária e em lote devem aceitar a fotografia de mensagens, restringida ao universo do titular, evitando carimbar mensagens que chegaram depois dela. `app/chamados/views.py:1245-1269`, `app/chamados/services/nota.py:126`

O cartão já apresenta mensagens novas fora da conversa recolhida. Seu marcador passa a ler o mesmo predicado da conta. `app/templates/chamados/partials/_card_atendimento.html:53-65`

## 5. ESCRITORES DE MENSAGEM DP/RH

Censo dos 18 sítios encontrados no código de produção:

| Escritor | Natureza |
|---|---|
| `app/chamados/views.py:1103` — mensagem rápida | Pessoa |
| `app/chamados/services/fio.py:1085` — resposta DP | Pessoa |
| `app/chamados/services/acoes_chamado.py:304` — resposta livre do gestor | Pessoa |
| `app/colaboradores/views.py:2355` — benefício avaliado | Pessoa quando há resposta digitada; sistema quando usa texto automático |
| `app/chamados/views_arquivar.py:49` — arquivamento | Sistema |
| `app/chamados/views_arquivar.py:100` — resgate | Sistema |
| `app/chamados/views.py:1588` — questionário reaberto | Sistema |
| `app/chamados/services/acoes_chamado.py:72` — exceção aprovada | Sistema |
| `app/chamados/services/acoes_chamado.py:229` — geofence autorizado | Sistema |
| `app/chamados/services/acoes_chamado.py:286` — geofence recusado | Sistema |
| `app/chamados/services/acoes_disputa.py:449` — horário corrigido | Sistema |
| `app/chamados/services/validacao.py:1090` — resposta recusada | Sistema |
| `app/chamados/services/disputa_emissao.py:2021` — recobrança | Sistema |
| `app/chamados/services/cobranca.py:185` — cobrança | Sistema |
| `app/chamados/views_cobrar.py:63` — cobrança push | Sistema |
| `app/chamados/views_cobrar.py:146` — cobrança push em massa | Sistema |
| `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:103` — arquivo em lote | Sistema |
| `app/chamados/management/commands/arquivar_competencia_encerrada.py:299` — arquivo em lote | Sistema |

Textos de registro automático continuam classificados como sistema mesmo quando incluem motivo informado pelo operador. A classificação deve nascer em cada chamada da porta única de escrita. `app/chamados/services/nota.py:75-103`

## 6. ESTADO E MARCA DO POUSO [nao verificado]

**Sim, uma migration.** Proposta de campo `origem_mensagem_dp` em `FollowupChamado`, com valores fechados `pessoa`, `sistema` e `NULL` para legado. `app/chamados/models.py:1887-1928`

- A migration deixa todos os registros históricos com `NULL`. Essa é a marca persistida da fronteira do pouso, sem data literal nem reescrita de mensagens. [nao verificado]
- A porta `anexar_ocorrencia` exige classificação explícita para toda nova nota `dp_rh`. O número entra em serviço quando os escritores atualizados estiverem ativos. `app/chamados/services/nota.py:75-103`
- Legado permanece consultável na gaveta, sem entrar no número, inclusive quando o chamado ainda estiver na lista corrente. `app/chamados/views_arquivar.py:207`
- `autor_user` pode ser nulo ou identificar quem disparou ação automática. `evento_chave` identifica deduplicação e pode faltar em notas automáticas. O argumento `tipo` hoje não é persistido. Nenhum deles resolve sozinho a autoria. `app/chamados/models.py:1896,1911`, `app/chamados/services/nota.py:86-101`
- Reutilizar `lido_colaborador_em` e o escritor existente. Zero estado adicional de leitura. `app/chamados/models.py:1899`, `app/chamados/services/nota.py:126`

## 7. RED PELAS PORTAS REAIS

| Porta e caso | Defeito a plantar |
|---|---|
| Gaveta → detalhe → dashboard: antigo com mais de 50 recentes, número 1 → 0 | Aplicar limite ou datas antes dos marcados. `app/chamados/views_arquivar.py:207-219` |
| `/api/me/` nos dois kernels, painel e PWA: duas mensagens no mesmo chamado, encerrado, arquivado e interno | Contar mensagens, restaurar `VIVOS` ou usar universo cru. `app/chamados/services/pergunta_no_app.py:145` |
| Detalhe de chamado com ticket, inclusive colisão entre PK local e ticket | Link local indevido ou carimbo de mensagem ausente da conversa. `app/chamados/views.py:247-297` |
| GET nativo: mensagem entregue, antiga fora da resposta e mensagem concorrente | Restaurar carimbo global ou carimbar por chamado inteiro. `app/api/views.py:1031,1113` |
| Navegador: ver chamado, receber segunda mensagem e abrir novamente; simular falha do POST | Restaurar `chamLidos` ou confirmar antes do sucesso. `app/templates/chamados/meu_atendimento.html:164-178` |
| Cada uma das 18 portas escritoras, com usuário DP autenticado | Classificar toda nota `dp_rh` como humana ou deduzir pelo texto. `app/chamados/services/nota.py:86-103` |
| Migration sobre histórico misto, seguida de nova resposta humana | Preencher legado como humano ou aceitar nova nota DP sem classificação. `app/chamados/models.py:1895-1917` |
| App legado sem caminho à gaveta e app 35 com caminho | Exibir número inalcançável ou perder o número do 35. `app/api/painel_do_app.py:50`, `app/docs/CORTES.md:1874` |

Controles obrigatórios: os seis módulos internos, outro titular, pergunta de Avisos ligada a interno e operação administrativa. `app/chamados/services/janela_colab.py:30-37`, `app/docs/CORTES.md:1882`

## 8. ARQUIVOS, DEPENDÊNCIAS E APETITE

- `janela_colab.py`, `views_arquivar.py`, `views.py`, `api/views.py`, `pergunta_no_app.py` e `acoes_chamado.py` cruzam A1/A2. Construir sobre a base já integrada, conforme x_1. `app/chamados/services/janela_colab.py:49`
- `fio.py` cruza a CENTRAL-DE-ACAO-GAVETA e é consumido pela LISTA. Alterar a declaração de autoria na porta de mensagem sobre a versão integrada. `app/docs/CORTES.md:2042-2047,2133`, `app/chamados/services/fio.py:1085`
- `models.py`, migration, `nota.py` e os escritores da seção 5 formam a alteração de estado. `app/core/portas.py:243`
- Os dois kernels da API, `painel_do_app.py`, `core/views.py`, templates dos ícones, gaveta, cartões e detalhe são os leitores a ajustar. `app/docs/CORTES.md:1874-1876`
- Interseção efetiva com diffs das demais cópias [nao verificado].

**Cabe em até duas voltas, como estimativa [nao verificado].** Uma fatia integrada. A primeira exclusão de escopo é habilitar o badge nos clientes legados sem navegação comprovada. O restante constitui o aceite obrigatório do B. Bloqueio na segunda volta retorna ao Ronald, conforme x_1.

Migration torna a obra mão única: RED antecedente, mutantes mortos, suite inteira, verificador Codex, opus final e APROVA-DIFF. `CLAUDE.md:163-177`, `.claude/skills/codex-e-agentes/SKILL.md:23-31`

**LEI-AKITA:** origem=`pergunta_no_app.py:145`, testemunha=universo A1, RED=seção 7, quem-mais-le=seções 2 e 8, juízes novos=0, padrão=juiz único/escritor único. `CLAUDE.md:63`, `app/docs/GLOSSARIO.md:12`

## 9. PERGUNTAS DE LEI PARA RONALD

**Zero.** O aval B resolve o alcance, a autoria e a condição de zerar. A migration e o tratamento compatível dos clientes são decisões técnicas. `.claude/skills/paradas-e-avais/SKILL.md:41-46`

Conferência do contrato contra as leis consultadas sem divergência identificada. A restauração do número emenda expressamente a suspensão anterior. `app/docs/CORTES.md:1874-1882`, `CLAUDE.md:203-208`

## 26/12 16:35 · sessao 4d9b5fa8332b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar reconferencia e ABRE A1; B so contrato | onde: CLAUDE.md:239 [nao verificado]
ITENS: A1 verde | A2 fechada | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

**DIVERGENCIA**

Nenhuma no escopo aberto. A divergencia de A2 permanece estacionada (anexo x_5_como_se_cumpre.txt:3-9).

**OBSERVACAO**

1. A1, isoladamente, preserva todas as chaves de `/api/me/`. A contagem e o badge independem de `janela_colab.py` (`app/chamados/services/pergunta_no_app.py:143-162`, `app/api/views.py:323-384`, `app/api/views_core.py:309-368`).
2. O corte anterior proibe mudar `chamados_visiveis_colab`. A1 autoriza expressamente sua refatoracao, preservando o universo da lista de trabalho (`app/docs/CORTES.md:1881`, anexo `x_1_aval.txt:5`, `CLAUDE.md:211-215`).
3. A frase ”o item sem divergencia segue” autoriza a separacao, mas o portao AVAL-CONFERIDO continua exigindo recibo valido desta reconferencia antes do construtor (`CLAUDE.md:239-242`, `bin/disjuntor.py:3395-3397`).
4. A3 e A4 seguem verdes. Preservam Avisos e os portoes de verificacao (`app/docs/CORTES.md:1882`, `CLAUDE.md:175-178`).
5. A5 e B seguem verdes. A prioridade foi expressamente alterada e o contrato de B permanece em leitura (anexo `x_1_aval.txt:9-10`, `CLAUDE.md:211-215`).

**NAO VERIFICADO**

- Recibo efetivamente gravado, vagas, diffs das outras copias e producao [nao verificado].

## 26/12 16:32 · sessao 7ec05afb18e8 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: ABRE fatia 1; devolver A2 ao Ronald | onde: app/chamados/services/pergunta_no_app.py:151
ITENS: A1 verde | A2 vermelho | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

## DIVERGENCIA

- **A2 — A emenda de `/api/me/` precisa abranger também `chamados_badge`.** O aval diz “emenda so nisso o item (4)”. A regra vigente exige que as demais chaves conservem seus valores (`app/docs/CORTES.md:1875,1881`). Entretanto, `chamados_badge` deriva de `chamados_nao_lidos` e necessariamente muda quando a contagem diminui e não há perguntas pendentes (`app/chamados/services/pergunta_no_app.py:151-156`). O painel administrativo também lê essa projeção (`app/colaboradores/views.py:1169`). Preservar a contagem antiga ali contrariaria o juiz único (`CLAUDE.md:14-16`). A emenda precisa autorizar expressamente esse efeito.

## OBSERVACAO

1. **A1 pode começar imediatamente.** O corte tem autoridade para alterar escopo e ordem (`CLAUDE.md:211-215`). A dependência com a GAVETA está no tratamento administrativo de `processar_post_fio` (`app/docs/CORTES.md:2042,2047`).

2. **As portas de A1 existem.** Gaveta, detalhe local, detalhe por ticket, lista parcial, mensagem por ticket e anexo. A lista principal e o GET nativo já excluem internos. Na conferência das rotas, nenhuma porta adicional de leitura pelo titular foi localizada (`app/chamados/urls.py:13-38`, `app/relatorios/urls.py:27`, `app/api/views.py:1006`).

3. **A1 — cuidado com a fronteira.** O universo-base deve incluir os arquivados comuns. O filtro de silêncio pertence à lista de trabalho. A guarda por ticket deve anteceder também o redirecionamento local. Preserve a permissão específica do anexo, `ver_relatorios` (`app/chamados/services/janela_colab.py:69-72`, `app/chamados/views.py:248-267`, `app/relatorios/views.py:21-24,1090-1097`).

4. **A3 — a resposta permanece disponível.** Avisos consulta as perguntas independentemente dos chamados. As portas HTML e API respondem pela identidade e vitalidade da pergunta. A proteção dos chamados pode ser aplicada sem fechar essas portas (`app/chamados/views.py:652-658,1366-1402`, `app/api/views.py:2586-2604`). É exatamente o exigido pelo corte anterior (`app/docs/CORTES.md:1882`). A cobrança recebe texto de cadastro sem consultar o conteúdo da conversa (`app/comunicados/services.py:85-100`).

5. **A4 — APROVA-DIFF.** Sem `bin/`, migration ou pétrea, o juiz retorna `guardado=nenhum` e dispensa mecanicamente o recibo. A leitura final pelo opus continua exigida pelo novo aval, com a inteira verde e o caso de origem conferido (`bin/disjuntor.py:2601-2605,2664-2666,4937-4942`, `CLAUDE.md:46-49`).

6. **A5 — prioridade válida, respeitadas as travas.** O corte altera a ordem anterior. Continuam aplicáveis o teto de vagas, um run por banco, a exclusividade da bateria de host e a certificação da árvore que pousa (`CLAUDE.md:146-154,211-215`, `app/docs/CORTES.md:1462`, `.claude/skills/raias-e-pouso/SKILL.md:41-49`). Pouso próprio é compatível com o rito.

7. **B — o contrato é necessário.** A gaveta atualmente limita a 50 e aponta todos os registros ao detalhe local. `chamLidos` guarda IDs de chamados, e notas automáticas podem ter autoria `dp_rh`. São precisamente os pontos que o contrato precisa resolver antes de construir (`app/chamados/views_arquivar.py:218`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/meu_atendimento.html:164-177`, `app/chamados/views_arquivar.py:46-49`). A devolução do número está autorizada quando o colaborador puder zerá-lo (`app/docs/CORTES.md:1874,1880`).

## NAO VERIFICADO

- Diff das cópias vivas, disponibilidade efetiva das vagas e baterias.
- Percurso nativo da versão 34 e do iPhone.
- Medidas de produção e conteúdo individual dos chamados.
- Registros posteriores de 26/12 ausentes desta cópia, considerados conforme os anexos fornecidos.

Todos [nao verificado] independentemente.

## 26/12 16:29 · sessao e14125b33853 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a premissa de D-2 e certificar a suite | onde: app/chamados/services/acoes_chamado.py:24

- **D-1 — Feito.** Os dois imports retornaram ao topo (`fio.py:234`).
- **D-2 — Feito, com achado.** Mantidos os imports locais (`fio.py:946-947`) e `_ac_geo.MODULOS_GPS` (`fio.py:919`). A constante nasce nesta obra (`acoes_chamado.py:24`) e está ausente no commit informado de produção, `49a1e6b1`.
- **D-3 — Varredura.** Nenhum outro import tardio de produção pede símbolo novo. Há um em teste (`test_resolver_atos.py:577`), excluído pelo selo (`bin/import_tardio_contra_o_ar.py:166`). O import do topo não fecha ciclo de inicialização (`acoes_chamado.py:342-373`).

**Selo isolado** (`bin/tests/test_import_tardio_contra_o_ar.sh:23-44`).

- RED na BASE, 2 acusados.
- Após a cura, rc 0, **OK e MORDE**, 6900 imports tardios, zero acusados.
- Mutante descrito em `fio.py:234`: retirar os dois nomes do topo e restituir os imports locais, reproduzindo o RED da BASE.

Suite e comportamento em execução [nao verificado]. [nao verificado]

## 26/12 16:26 · sessao e2aa3054469b · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: registrar reconferencia verde e seguir ultima volta | onde: CLAUDE.md:238-241 [nao verificado]

## DIVERGENCIA

Nenhuma. D01 permanece resolvida. D02 foi corrigida sem ampliar nem encolher o aceite do Ronald. `CLAUDE.md:31,162-174`; `x_5_como_se_cumpre_o_item_8.txt:5-13`.

## OBSERVACAO

O item (2) corrigido abrange todas as respostas marcadas como catálogo, inclusive `catalogo_erro_transitorio` e `catalogo_pedido_ilegivel`, preservando o comportamento dos erros gerais. Nenhuma nova divergência na EXECUCAO. `x_1_aval.txt:6`; `x_5_como_se_cumpre_o_item_8.txt:13`; `app/core/views_ia.py:1055-1082`.

## NAO VERIFICADO

Implementação, novos REDs e recibo da reconferência pelo wrapper. [nao verificado]

## 26/12 16:20 · sessao 9932219cb317 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: armar construtor atras do pouso do registro | onde: bin/acorda.py:215-245

# A. Desenho da fatia 1

### 1. Identidade

A identidade lógica deve reunir **obra, autorização do plano, SHA, geração, etapa e gatilho**. A sessão declara uma identidade imutável da autorização no plano. A ACORDA guarda essa identidade na reserva, junto de um `passo` exclusivo daquela reserva. (`bin/acorda.py:44-78,222-245`)

**Não precisa mudar `bin/tentativa.py`.** Basta reservar antecipadamente um `passo` como `orq-<uuid>` e passá-lo ao registro. A recuperação procura exatamente `(obra, passo)`, exige uma única abertura e verifica tipo, árvore e evidência. O identificador individual encontrado passa a integrar a trilha. O registro admite duas tentativas com o mesmo `passo`, portanto a unicidade precisa ser garantida pela ACORDA. (`x_3_registro_em_prova.py:138-162`)

### 2. Estados da reserva

Proposta de transições, fundamentada em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410` e `x_3_registro_em_prova.py:44-121`.

| Trilha | Registro | ACORDA | Acorda? |
|---|---|---|---|
| Sem reserva | Desconhecida | Admitir e reservar | Não |
| Reservada | Desconhecida | Despachar sob exclusão da própria reserva, após reconferir ausência de abertura | Não |
| Reservada ou vinculada | Rodando | Vincular, se necessário, e esperar | Não |
| Reservada ou vinculada | Verde íntegro | Conferir identidade e aceite, encaminhar próximo passo autorizado | Não, se houver próximo passo despachável | [nao verificado]
| Reservada ou vinculada | Sem vez | Preservar 75 e reconsiderar pelo juiz do recurso | Se exigir decisão |
| Reservada ou vinculada | Vermelho | Publicar código e evidência | Sim |
| Reservada ou vinculada | Sem fim | Conciliar unidade e eventual recibo remoto; dúvida persistente vira divergência | Sim, se persistir |
| Vinculada | Desconhecida | Divergência, sem repetir | Sim |
| Sem reserva | Tentativa existente | Não adotar tentativa alheia | Sim, quando houver conflito com plano armado |
| Consumida | Mesmo verde íntegro | Reconhecer consumo anterior | Não | [nao verificado]
| Consumida | Qualquer estado contraditório | Divergência | Sim |

Para a volta, retirar o vencimento da reserva em `bin/rc_sem_colher.py:358-368`. Para os demais passos, conservar exatamente a regra atual.

### 3. Recuperação

| Instante da queda | Disco | Passagem seguinte |
|---|---|---|
| Antes da reserva | Plano autorizado | Admissão normal |
| Reserva antes da abertura | Reserva com identidade exclusiva | Executor serializado reconfere o registro antes de abrir |
| Abertura antes do vínculo | Reserva e `abriu` | Recupera a tentativa por igualdade de identificadores |
| Fechamento antes do consumo | Reserva e `fechou` | Confere resultado, publica recibo e retoma consumo |
| Consumo antes da confirmação do sucessor | Consumo e intenção duráveis | Reconcilia o despacho, sem repetir GO incerto |

A trava da reserva deve alcançar o lançador, inclusive na janela em que a ACORDA morre antes de confirmar GO. Ausência de abertura durante um lançamento ainda vivo não autoriza repetição. (`bin/acorda.py:195-212,218-245`; `x_3_registro_em_prova.py:138-162`)

### 4. Plano

Acrescentar ao `PROXIMO.md` uma declaração explícita `- volta:` com etapa, identidade da autorização, cópia, base, saída e teto. Ela identifica uma etapa de `lanca` ou da cadeia existente. A ACORDA chama a porta registrada com argumentos estruturados. Os leitores atuais do plano são a própria ACORDA, o juiz da espera e `colher_rc.py`. (`bin/acorda.py:34-105`; `bin/rc_sem_colher.py:343-349,376-410,548-560`; `bin/colher_rc.py:108-125`)

### 5. Consumo e espera

O juiz continua sendo `bin/rc_sem_colher.py`, especialmente `Acorda.consumiu`, `vai_consumir`, `colheu` e `main`. O consumo da volta passa a ser reconhecido pela identidade exata na trilha. (`bin/rc_sem_colher.py:386-410,883-926`)

A ACORDA publica o `r.rc` compatível, derivado do fechamento registrado e vinculado à tentativa, para conservar a espera única. É necessário porque a volta escreve `.log` e `.fim`, enquanto a espera pergunta novamente ao juiz quando aparece `.rc`. (`bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038`)

### 6. Persistência

**Cabe na trilha existente.** Acrescentar eventos próprios da volta ao TSV de sete colunas, com identidade, vínculo, resultado e consumo no campo de detalhe. Um escritor da trilha, a ACORDA, e leitores compartilhados. O registro conserva seus escritores próprios. (`bin/acorda.py:109-113,218-245`; `bin/rc_sem_colher.py:279-310`; `x_3_registro_em_prova.py:32-41,83-88`)

---

# B. Matriz de casos vermelhos

Os selos abaixo são destinos propostos. A falha indicada corresponde à leitura do código atual, sem execução de testes. [nao verificado] [nao verificado]

**Legenda:** A = `bin/tests/test_acorda.sh`, J = `bin/tests/test_rc_sem_colher.sh`, C = `bin/tests/test_colher_rc.sh`, T = `bin/tests/test_tentativa.sh` após o pouso.

| Caso | Montagem em raiz própria | Resultado exigido | Lacuna atual | Selo / systemd |
|---|---|---|---|---|
| B01 — Dois despachantes | Duas passagens simultâneas, mesmo plano de volta | Uma reserva válida, uma abertura, uma execução | A trava existente protege GO, mas não vincula tentativa registrada. `bin/acorda.py:218-245` | A / não |
| B02 — Queda antes da abertura | Matar após reserva, antes de GO, incluindo corrida com executor atrasado | Uma abertura total, recuperável pela reserva | Reserva atual expira em 180 s. `bin/rc_sem_colher.py:358-368` | A / não |
| B03 — Queda após abertura | Matar despachante antes de gravar vínculo, com unidade viva | Recuperar a tentativa original mesmo depois de 180 s | A trilha guarda PID e caminhos. `bin/acorda.py:242-245` | A / sim |
| B04 — Recibo órfão, antigo ou outra árvore | Plantar fechamento sem abertura, recibo de outra autorização, SHA diferente e `r.rc` anterior | Nenhum avanço, divergência identificada | `_passo` aceita existência de recibo e `_zero` lê o código. `bin/acorda.py:81-105` | A + J / não |
| B05 — Abertura sem fechamento | Registro com abertura; unidade viva, ausente e consulta indisponível | Distinguir rodando de sem fim; sem novo lançamento incerto | A ACORDA ainda não consulta `estado`. `bin/acorda.py:215-245`; `x_3_registro_em_prova.py:99-121` | A / sim, além do teste sintético |
| B06 — Duplicidade ou corrupção | Dois fechamentos, duas aberturas candidatas, linha truncada, campo duplicado | Impedir consumo e acordar por divergência | A ACORDA não lê a integridade do registro. `bin/acorda.py:227-245` | A + J / não |
| B07 — Código original | Porta sai 1 e deixa descendente que termina 0 | Fechamento e recibo continuam 1; nenhuma etapa seguinte | O executor atual descarta o RC recebido do titular. `bin/acorda.py:206-210` | A + T / sim |
| B08 — Cliente morto, pista possível | Saída contém host, ID e SHA do pedido; cliente local morre | Consultar o mesmo recibo; impedir repetição e verde inferido | A identificação remota existe na suite, mas inexiste reconciliação na ACORDA. `bin/suite.sh:669-678,716-782` | A / não, SSH simulado |
| B09 — Falta de vaga | Ocupar a lease real da fixture, depois liberá-la | Nada abre enquanto ocupada; abertura única quando admitida | O portão atual existe, mas falta integração da reserva da volta. `bin/acorda.py:147-192,239-245` | A / não |
| B10 — Sem vez e limite | Registro fecha 75, com controles 1, 3 e 71; decisão de limite entregue pelo juiz | Preservar falta de vez; nenhuma promoção a verde ou vermelho de prova | O caminho atual não interpreta o fechamento registrado. `bin/volta_intermediaria.sh:88-103`; `bin/acorda.py:206-210` | A + J / não |
| B11 — Colheita interrompida | Interromper antes e depois da publicação do recibo, do consumo e da publicação do próximo plano | Retomada idempotente, plano utilizável e consumo único | A colheita atual usa caminho e mtime. `bin/colher_rc.py:94-125,155-168` | A + C / não |
| B12 — Obra encerrada ou verificador bloqueado | Encerrar a obra durante a tentativa; armar sucessor interditado pelo juiz | Entregar decisão à sessão, preservar evidência e dependentes | A seleção da ACORDA percorre planos armados sem ligação ao resultado registrado. `bin/acorda.py:93-105,233-245`; `bin/rc_sem_colher.py:448-462,630-676` | A + J / não |
| B13 — Origem verde | Volta registrada verde e próximo passo mecânico já autorizado | Sucessor abre uma vez; espera real chega ao teto sem listar essa obra | A colheita atual depende de `LANCADO` e hora do `.rc`. `bin/rc_sem_colher.py:386-410` | A + J / não e confirmação na VM |
| B14 — Origem vermelha | Volta registrada fecha 1 durante a espera | A sessão acorda com tentativa, código e caminho da evidência; sucessor não abre | O registro não produz o `.rc` esperado pelo vigia. `bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038` | A + J / não e confirmação na VM |
| B15 — Pausa antes do despacho | Plano armado e `logs/acorda/pausada` presente | Zero aberturas e zero pedidos | O controle direto já existe; falta provar a porta registrada. `bin/acorda.py:218-221` | A / não |
| B16 — Pausa após despacho | Unidade iniciada, portão da pista ainda não chamado; pausar e testar também pausa seguida de soltura | Recusa 71, zero pedidos e zero fallback à VM | O controle direto já existe; a unidade precisa receber `ACORDA_GERACAO`. `bin/suite.sh:417-430,829-832` | A / sim |
| B17 — SHA fora do plano | Cópia com SHA diferente do autorizado, chamada pela unidade | Recusa 71, zero pedidos | A unidade só repassa variáveis explicitamente nomeadas. `bin/suite.sh:420-422`; `x_3_registro_em_prova.py:153-162` | A / sim |

B13–B14 correspondem às duas metades do CASO-DE-ORIGEM. B15–B17 correspondem aos três casos obrigatórios do item (5). (`x_1_aval.txt:3,8`)

## Particularidades que os casos precisam provar

- **Vaga durante a execução:** o titular atual mata o grupo executor se perder o pipe. A unidade do registro vive em outra sessão, portanto B03 precisa medir também a continuidade da lease durante a queda da ACORDA. A correção deve permanecer na ACORDA, usando o protocolo existente de admissão. (`bin/codex_admissao.py:148-165,295-306`; `bin/acorda.py:195-212`; `x_3_registro_em_prova.py:153-162`)
- **Espera realmente exercitada:** B13 e B14 precisam começar com a espera em curso, sem outro `.rc` recente que disfarce a falta de sinal da volta. (`bin/disjuntor.py:4035-4038`; `bin/tests/test_rc_sem_colher.sh:1079-1111`)
- **Pausa com trabalho em voo:** reconciliar e disponibilizar a colheita mesmo com a pausa presente. Hoje `_passagem` retorna imediatamente ao encontrá-la. (`bin/acorda.py:220-221`; `x_1_aval.txt:8`)
- **Fechamento duplicado:** a classificação textual de `estado` pode ser `vermelho` quando há dois fechamentos. O consumidor deve reconhecer a duplicidade como divergência. (`x_3_registro_em_prova.py:65-75,91-121`)
- **Censo do registro:** o C15 de x_4 rejeita leitores novos de `registro.jsonl`. Seu inventário precisa passar a admitir exclusivamente o leitor contratado, conservando o caso que pega leitor clandestino. (`x_4_teste_do_registro.sh:120-148`)
- **Regressões obrigatórias:** os selos `test_suite_pista_c16.sh`, de recibo e coleta, e `test_suite_rota_pista.sh`, de rota, trava e recusa, permanecem verdes. (`bin/tests/test_suite_pista_c16.sh:190-284`; `bin/tests/test_suite_rota_pista.sh:674-714`)

O limite de uso do Codex permanece sob seu juiz. Nesta fatia, B10 prova a preservação da decisão recebida, sem construir um classificador de cota. (`x_1_aval.txt:11`; `bin/volta_intermediaria.sh:94-103`)

---

# C. Defeitos plantados

Proposta de **20 defeitos**, cada qual retirando uma regra da construção. Os resultados da aplicação dos mutantes estão [nao verificado].

| Nº | Defeito plantado | Caso que pega |
|---:|---|---|
| 1 | Retirar a exclusão entre despachantes | B01 |
| 2 | Gravar a reserva depois do GO | B02 |
| 3 | Autorizar repetição quando passam 180 s | B03 |
| 4 | Reabrir quando existe lançador ainda entre reserva e abertura | B02 |
| 5 | Vincular pelo horário ou somente pela obra | B04 |
| 6 | Aceitar tentativa de outro SHA | B04 |
| 7 | Aceitar fechamento sem abertura | B04 |
| 8 | Tratar unidade viva como sem fim apta a repetição | B05 |
| 9 | Aceitar dois fechamentos | B06 |
| 10 | Aceitar registro parcialmente ilegível | B06 |
| 11 | Usar retorno do lançador ou do último descendente como verde | B07 | [nao verificado]
| 12 | Liberar a lease enquanto a unidade continua viva após queda da ACORDA | B03 |
| 13 | Repetir pedido remoto sem consultar o ID aceito | B08 |
| 14 | Despachar sem admissão | B09 |
| 15 | Transformar 75 em sucesso ou vermelho de prova | B10 |
| 16 | Consumir novamente após interrupção | B11 |
| 17 | Avançar após encerramento ou bloqueio | B12 |
| 18 | Calar vermelho ou acordar verde já consumido | B13–B14 | [nao verificado]
| 19 | Ignorar pausa ou omitir `ACORDA_GERACAO` | B15–B16 |
| 20 | Omitir `ACORDA_SHA` | B17 |

Âncoras das regras atacadas: `bin/acorda.py:93-113,147-245`; `bin/rc_sem_colher.py:287-410`; `bin/colher_rc.py:137-168`; `bin/suite.sh:417-430,669-782`; `x_3_registro_em_prova.py:44-162`.

---

# D. Tamanho

Estimativa de linhas novas ou alteradas, sem contar releitura de linhas intactas. [nao verificado]

| Arquivo | Código | Teste | [nao verificado]
|---|---:|---:|
| `bin/acorda.py` | 180–230 | — |
| `bin/rc_sem_colher.py` | 140–190 | — |
| `bin/colher_rc.py` | 15–35 | — |
| `bin/tests/test_acorda.sh` | — | 230–300 |
| `bin/tests/test_rc_sem_colher.sh` | — | 120–170 |
| `bin/tests/test_colher_rc.sh` | — | 60–90 |
| `bin/tests/test_tentativa.sh` | — | 15–25 |
| **Total** | **335–455** | **425–585** |

**Cabe em duas voltas, como orçamento de construção.** [nao verificado]

- Volta 1: casos vermelhos, implementação integral da porta e seus selos, inclusive consumo pela espera.
- Volta 2: cura dos bloqueios confirmados pelo verificador e repetição dos portões.

O ponto de maior risco é a duração da lease sob queda entre GO e confirmação. Se a prova demonstrar que a solução exige mudar o titular, a fronteira a devolver é `bin/codex_admissao.py:148-165,295-306`. Se não for possível despertar pela publicação do recibo existente, a fronteira é `bin/disjuntor.py:4035-4038`. Nenhuma dessas alterações integra o pedido. (`x_1_aval.txt:5,8,10-11`)

---

# E. Pedido do construtor

```
leitores:
- bin/acorda.py:44-105,215-245 — plano, gatilho e despacho.
- bin/rc_sem_colher.py:229-276,287-410,548-560,630-676,883-926
  — trilha, plano, consumo e juiz da espera.
- bin/colher_rc.py:86-125,137-168 — publicação e colheita.
- bin/disjuntor.py:4025-4038,4268-4298 — espera única.
- bin/hook_stop_fila1.py:1732-1801 — juízes existentes.
- bin/rito.py:46-53,108 — leitor e porta de colheita.
- bin/suite.sh:417-430,560-575,669-782,825-835
  — geração, SHA, recibo remoto e recusa.
- bin/tentativa.py — interface do anexo x_3:44-121,138-168,
  reconferir na base pousada.

escritores:
- bin/acorda.py:109-113,218-245 — reserva, vínculo, resultado,
  projeção do recibo e consumo da volta.
- bin/colher_rc.py:66-84,155-168 — PROXIMO e marca V6.
- bin/pausar.sh:33-41,74-91 — pausa e geração.
- bin/codex_pergunta.sh:646-675 — plano legado.
- bin/volta_intermediaria.sh:105-110 — log, fim e código da porta.
- x_3_registro_em_prova.py:32-41,83-88,138-168
  — abertura e fechamento da tentativa.

leis lidas:
- CLAUDE.md:162-178 — princípio, RED e portões.
- CLAUDE.md:292-310 — espera única.
- CLAUDE.md:344-357 — rito da pétrea.
- app/docs/CORTES.md:878-881 — orquestrador e fronteiras.
- app/docs/CORTES.md:1572-1588,1679-1692 — registro novo.
- .claude/skills/cura-e-selos/SKILL.md:13-57 — cura e selos.
- .claude/skills/codex-e-agentes/SKILL.md:22-23,43-70
  — construção, entrega, vaga e resumo.
- .claude/skills/fila-e-dossie/SKILL.md:32-36 — dossiê.
- .claude/skills/raias-e-pouso/SKILL.md:36-50 — cópia e pouso.
- x_1_aval.txt:3-13 — contrato aprovado e emendas.

decisoes:
- Identidade declarada no plano e reserva exclusiva, com passo
  reservado pelo chamador. bin/acorda.py:44-78,242-245;
  x_3_registro_em_prova.py:138-162.
- Persistência na trilha existente. bin/acorda.py:109-113.
- Consumo exato reconhecido pelo juiz da espera.
  bin/rc_sem_colher.py:386-410.
- Aproveitamento da admissão existente.
  bin/acorda.py:147-212.
- A espera recebe o resultado pela publicação do recibo convencional.
  bin/disjuntor.py:4035-4038.
- Pausa antes do despacho e pulso de geração até a pista.
  bin/pausar.sh:74-91; bin/suite.sh:417-430.

perguntas de lei: 0
```

**OBRA:** ESMERIL-DA-FABRICA  
**PAPEL:** construir  
**FATIA:** 1 — orquestrador, somente volta  
**BASE:** @H@  
**COPIA:** @W@

Objetivo aprovado pelo RUNNER-ORQUESTRADOR-DUAS-RESPOSTAS-2612-1550. A construção abre depois do pouso do registro, em vaga livre, sobre a main daquele dia. O pouso espera a semana aprovada. Teto de duas voltas de construção. (`x_1_aval.txt:4-5,9-10`) [nao verificado]

### Arquivos autorizados

- `bin/acorda.py`
- `bin/rc_sem_colher.py`
- `bin/colher_rc.py`
- `bin/tests/test_acorda.sh`
- `bin/tests/test_rc_sem_colher.sh`
- `bin/tests/test_colher_rc.sh`
- `bin/tests/test_tentativa.sh`, exclusivamente para atualizar o censo C15 e provar os leitores autorizados.

Fronteiras fundamentadas em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410`, `bin/colher_rc.py:137-168` e `x_4_teste_do_registro.sh:120-148`.

### Ordem do trabalho

1. Reconferir a interface de `bin/tentativa.py` da base @H@ contra x_3 e x_4. Conferir as leis e o censo de leitores e escritores. (`.claude/skills/cura-e-selos/SKILL.md:13-34`)
2. Escrever e demonstrar os casos vermelhos pelo motivo certo, começando por B13 e B14, o CASO-DE-ORIGEM. (`CLAUDE.md:162-178`; `x_1_aval.txt:3`)
3. Introduzir a declaração explícita da volta no plano e a identidade durável da reserva. Conservar o comportamento dos planos legados. (`bin/acorda.py:34-105`)
4. Reservar sob `lanca.lock`. Usar um `passo` exclusivo, persistido antes de GO. Serializar a abertura por reserva, reconferindo o registro dentro dessa exclusão. (`bin/acorda.py:218-245`; `x_3_registro_em_prova.py:138-162`)
5. Despachar pela admissão existente, usando a interface equivalente a `tentativa.py lanca --obra ... --passo ... --tipo volta --arvore ... --teto ... --env ACORDA_GERACAO --env ACORDA_SHA -- <copia> <base> <saida>`. O `--pasta` deve apontar para a raiz da porta autorizada. (`bin/acorda.py:147-212,238-245`; `bin/volta_intermediaria.sh:35-42`; `x_3_registro_em_prova.py:138-162`)
6. Recuperar reserva, unidade e fechamento sem correlação temporal. Em caso de retorno ambíguo da pista, consultar o host e ID aceitos pela porta existente. Sem prova conclusiva, entregar divergência. (`bin/suite.sh:669-782`; `x_3_registro_em_prova.py:99-121`)
7. Publicar o recibo da volta atomicamente, com identidade e evidência. Persistir o consumo e a intenção do sucessor antes de permitir seu despacho. Uma confirmação incerta de GO do sucessor exige reconciliação ou divergência. (`bin/colher_rc.py:66-84`; `bin/acorda.py:242-245`)
8. Integrar `Acorda.consumiu`, `vai_consumir`, `colheu` e os demais pontos necessários da mesma fotografia do juiz. Verde com sucessor consumido cala. Vermelho e divergência acordam com evidência, inclusive quando a volta produziu um fechamento sem `.rc` legado. (`bin/rc_sem_colher.py:229-276,386-410,487-501,883-926`)
9. Demonstrar todos os selos, defeitos plantados e controles legados, incluindo os testes de pausa e SHA através da unidade registrada. (`x_1_aval.txt:8,10`) [nao verificado]

A recuperação da volta não depende de o relógio passar de 180 s. A condição legada permanece nos demais passos. (`bin/rc_sem_colher.py:358-368`)

### Casos obrigatórios

- B01 — Dois despachantes, uma abertura.
- B02 — Queda após reserva e antes da abertura, incluindo corrida com lançador atrasado.
- B03 — Queda após abertura e antes do vínculo, com recuperação da unidade e continuidade da vaga.
- B04 — Recibo órfão, antigo, de outra autorização ou árvore.
- B05 — Aber

[truncado em 20000 de 23171 caracteres]

_7189 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
