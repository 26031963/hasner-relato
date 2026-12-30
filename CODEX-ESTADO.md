# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 05:47** · publicado em **30/12/2026 05:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 05:47 · sessao be19c251f64e · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 9 | proximo: volta 2 de 2 e nova leitura | onde: app/templates/core/partials/_supervisores_script.html:405

## 1. B1 a B4

| Bloqueio anterior | Veredito | Caminho conferido |
|---|---|---|
| B1 | **CURADO** | POST confirmado → atualização do molde → `desenhar()` → números da linha e da gaveta. A chegada atrasada da gaveta também passa pelo desenho. `app/templates/core/partials/_supervisores_script.html:53-54`, `:354-370`, `:698`. |
| B2 | **FALTA** | A fila ganhou promessa própria e esconde Desfazer enquanto trabalha. Permanecem caminhos que descartam cliques e avisos durante Habilitar. `app/templates/core/partials/_supervisores_script.html:150`, `:387-409`. |
| B3 | **CURADO** conforme V-3 e V-4 | A raiz mudou, a seção Passar nasce escondida e a permissão ausente produz uma página sem edição. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18-25`, `app/templates/core/partials/_supervisores_quadros.html:24-32`. |
| B4 | **DIFERE** | A identificação própria do arrasto fecha o caminho do estado residual. A compatibilidade do arrasto real entre navegadores e após substituição do DOM permanece [nao verificado]. `app/templates/core/partials/_supervisores_script.html:491-527`. |

## 2. Bloqueios de pouso [nao verificado]

### C1 — Posto pode ser vinculado ao supervisor diferente daquele mostrado

**Caminho de produção:**

1. Habilitar B e, enquanto sua resposta está em trânsito, escolher A e vincular um posto.
2. A releitura decorrente do posto chega depois da criação da conta de B. B já aparece elegível, com A escolhido.
3. Chega a resposta de Habilitar. O código atribui B a `estado.destinatario` e inicia outra leitura, sem redesenhar imediatamente.
4. Antes dessa leitura chegar, clicar em outro +. A tela ainda mostra A escolhido, mas o pedido usa B.

`app/templates/core/partials/_supervisores_script.html:377-405`, `:437-446`.

O servidor pode aceitar B porque a conta dele está ativa e o dono anterior do posto confere. A porta verifica a elegibilidade e o dono visto. `app/colaboradores/services/estrutura.py:308-319`.

Se B ainda estiver ausente ou inelegível na fotografia anterior, o mesmo clique é descartado em `mover()`. `app/templates/core/partials/_supervisores_script.html:334`.

**Conserto:** em `app/templates/core/partials/_supervisores_script.html:405`, publicar a mudança de destinatário juntamente com o desenho que mostra essa escolha. Provar o clique entre a resposta de Habilitar e a releitura.

### C2 — Segundo toque oferecido fica perdido

**Caminho de produção:** durante uma fila de postos, tocar Habilitar para uma pessoa e depois Habilitar para outra. A primeira chamada fica esperando `fimFila`. O segundo botão continua disponível, mas a chamada retorna imediatamente por `habilitando`.

`app/templates/core/partials/_supervisores_linha.html:6`, `app/templates/core/partials/_supervisores_script.html:387-393`.

Há também concorrência entre confirmações. Enquanto a consulta de Habilitar está em trânsito, pode-se tocar Vincular para um lote acima de 20. Quando a consulta termina, a segunda confirmação cancela automaticamente a primeira pela implementação da casa.

`app/templates/core/partials/_supervisores_script.html:339`, `:395-398`, `app/templates/core/_dialogo.html:187-194`.

**Conserto:** coordenar a disponibilidade dos controles de habilitação e as confirmações concorrentes em `app/templates/core/partials/_supervisores_script.html:339`, `:387-409`. O controle indisponível precisa ficar explicitamente indisponível.

**Mesma classe de B2.**

### C3 — Habilitar apaga a recusa ou o Desfazer de um ato de posto

**Caminho de produção:** iniciar Habilitar, gravar um + e deixar o POST de Habilitar terminar depois do POST do posto.

O posto foi efetivamente vinculado e seu aviso oferece Desfazer. A resposta de Habilitar chama `dizer()` com ato nulo, apagando esse Desfazer. Se o posto foi recusado, a mesma chamada pode apagar a recusa.

`app/templates/core/partials/_supervisores_script.html:143-151`, `:374-377`, `:403`.

Na ordem inversa, o aviso da fila pode apagar o resultado ou a recusa de Habilitar. `app/templates/core/partials/_supervisores_script.html:376`, `:403-408`.

**Conserto:** preservar os resultados dos dois atos concorrentes e o Desfazer do último ato de posto em `app/templates/core/partials/_supervisores_script.html:143-151`, `:376`, `:403-408`.

**Mesma classe de B2**, com perda de um controle que funcionava anteriormente.

### C4 — Arrasto real entre navegadores ainda sem prova

O código usa diretamente `transporte.types.includes()`. Num navegador que exponha `types` como coleção sem esse método, tanto `dragover` quanto `drop` falham antes de completar o gesto.

`app/templates/core/partials/_supervisores_script.html:493`, `:513`, `:520`.

A prova oferecida constrói `DataTransfer` e dispara `DragEvent` programaticamente. Chrome, Firefox e Safari com gesto físico e substituição da origem durante o gesto estão [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:161-166`.

**Conserto:** tratar as representações de `types` em `app/templates/core/partials/_supervisores_script.html:493` e provar o arrasto físico durante o redesenho nos navegadores solicitados.

Pela regra de dúvida do aval, este ponto segura o pouso. [nao verificado]

## 3. A espera por `fimFila`

| Situação | Resultado da leitura |
|---|---|
| Fila ordinária | A promessa nasce quando entra o primeiro pedido e termina depois da retirada do último. `app/templates/core/partials/_supervisores_script.html:340-377`. |
| Recusa ou falha de rede | A exceção é capturada, o pedido sai da fila e os demais continuam. O fetch tem prazo de 60 segundos. `app/templates/core/partials/_supervisores_script.html:156`, `:371-377`. |
| Promessa que nunca termina | Não encontrei caminho ordinário pela rede ou pela recusa. Uma exceção fora do tratamento poderia impedir `concluirFila()`, mas caminho real que a produza está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:375-377`. |
| Termina antes da hora | Termina antes da releitura integral, conforme a decisão. Passar utiliza a fotografia atualizada pelos atos confirmados. `app/templates/core/partials/_supervisores_script.html:377-382`, `:412-414`. |
| Gaveta trocada ou fechada | A identidade da abertura é conferida novamente depois da espera. `app/templates/core/partials/_supervisores_script.html:535`, `:599-603`, `app/templates/core/_drawer_generico.html:87-92`. |
| Lista desatualizada | Se o servidor encontrar dono diferente ou posto adicional no Passar, recusa a operação inteira. `app/core/views_supervisao_campo.py:166-182`, `app/colaboradores/services/estrutura.py:316-317`. |

**Dois toques esperando juntos:** a promessa acorda ambos. Ela própria não serializa as continuações. Dois Passar podem disputar a confirmação da casa. Desfazer pode marcar `gravando` antes de outro atendente prosseguir, fazendo-o retornar. O caminho de dois controles distintos da mesma gaveta simultaneamente disponíveis durante uma fila está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:598-608`, `app/templates/core/_dialogo.html:187`.

O caminho efetivamente oferecido de dois Habilitar está no C2.

## 4. Habilitar e + ao mesmo tempo

| Resultado dos pedidos | O que fica gravado |
|---|---|
| Ambos aceitos | Conta com pessoa vinculada e posto atribuído ao destinatário enviado pelo +. |
| Habilitar recusado | O + independente pode gravar normalmente. |
| + recusado | Habilitar pode criar ou reativar a conta normalmente. |
| Resposta de Habilitar perdida | A conta pode ter sido gravada. O resultado concreto fica desconhecido. |
| Resposta do + perdida | O posto pode ter mudado de dono. A fila registra a incerteza e solicita releitura. |

Fundamento: `app/core/views_supervisao_campo.py:192-201`, `:223-247`, `app/colaboradores/services/contas_setores.py:406-456`, `app/templates/core/partials/_supervisores_script.html:371-409`.

A tela tem uma única área de aviso para esses resultados. A última resposta pode esconder a anterior, inclusive seu Desfazer, conforme C3. Na perda da resposta de Habilitar, o tratamento mostra “Não foi possível confirmar ou atualizar” e não solicita nova leitura. `app/templates/core/partials/_supervisores_script.html:403-409`.

As duas garantias do servidor continuam presentes.

- Conta e pessoa participam do mesmo ato atômico. `app/colaboradores/services/contas_setores.py:406-426`, `:436-456`.
- Somente superusuário ativo pode habilitar. `app/core/views_supervisao_campo.py:224-225`, `app/colaboradores/mixins.py:348-362`.

## 5. Arrasto com tipo próprio

A identidade aleatória acrescida do número de série distingue o arrasto atual de arquivo, link, texto e arrasto anterior. O `drop` exige o mesmo tipo que o `dragover`. `app/templates/core/partials/_supervisores_script.html:491-525`.

O redesenho conserva o estado JavaScript e os postos capturados no começo do gesto. Se o navegador entregar o `drop` correspondente, o pedido segue usando o dono visto originalmente. Caso esse dono tenha mudado, a porta recusa. `app/templates/core/partials/_supervisores_script.html:271-279`, `:483-498`, `app/colaboradores/services/estrutura.py:316-317`.

A continuidade do gesto físico após a remoção do elemento de origem permanece [nao verificado], conforme C4.

## 6. Números da gaveta

- **Busca e praça.** A linha e a gaveta usam o universo integral. Os quadros de postos usam o universo filtrado. `app/templates/core/partials/_supervisores_script.html:32-54`, `:61-65`.
- **Posto inativo.** Fica fora da leitura de ambos. Também é recusado caso tenha sido desativado depois da leitura. `app/core/views_supervisao_campo.py:25`, `app/colaboradores/services/estrutura.py:289-293`.
- **Supervisor fora da lista.** Após perder seu último posto e sem conta ativa, a linha sai, a gaveta recebe zero e a releitura fecha a gaveta. `app/templates/core/partials/_supervisores_script.html:53-54`, `:279-280`, `:369-370`.
- **Gaveta recém-aberta sem ato local concorrente.** Conserva os números da consulta do servidor. Uma alteração externa entre as duas consultas pode produzir fotografias diferentes até a próxima releitura. `app/core/views_painel_campo.py:166-170`, `app/templates/core/partials/_supervisores_script.html:698-699`.

O caso específico de B1 foi contemplado pelo teste que segura a chegada da gaveta e o segundo POST. `app/core/tests/test_smoke_supervisao_campo.py:1459-1464`.

## 7. Subida e comparação de classes

**Página antiga com servidor novo:** segundo o diff fornecido, a busca pela raiz antiga deixa de encontrar o conteúdo e segue pelo tratamento de releitura diferente. A nova gaveta esconde Passar. Há um erro residual no callback antigo da gaveta, capturado pelo componente genérico. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18`, `app/templates/core/_drawer_generico.html:34-44`.

**Página nova com servidor antigo:** a resolução da URL usa a forma `as`, e os controles exigem `pode_editar`. O botão de habilitação, os botões de posto e o arrasto ficam indisponíveis. `app/templates/core/partials/_supervisores_quadros.html:24-32`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-7`.

A execução efetiva das duas combinações em navegadores permanece [nao verificado].

| Achado | Classe de x_2 |
|---|---|
| C1 | B2 e mudança involuntária de destinatário |
| C2 | **Mesma classe de B2** |
| C3 | **Mesma classe de B2** |
| C4 | Continuação da dúvida de B4 |

## 8. Lista da obra

1. **L2:** troca automática do lado inicial mesmo sem busca. `app/templates/core/partials/_supervisores_script.html:41-42`.
2. **L3:** Passar e Desfazer ainda aguardam a releitura integral. `app/templates/core/partials/_supervisores_script.html:164-200`.
3. **L5 / L-111:** `data-total-postos` continua escrito sem consumidor de produção localizado. Também permanece o ramo de foco para `[data-abre-supervisor]` dentro do posto, cujo botão foi retirado. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:50`, `:105`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-6`.
4. **L6:** linha própria F3 no BACKLOG [nao verificado]. Referência à obra localizada na lápide. `app/docs/LAPIDES.md:1071`.
5. **L7:** cobertura de gestos físicos e concorrências ainda incompleta. `app/core/tests/test_smoke_supervisao_campo.py:161-166`, `:1457-1462`.
6. **Subida:** callback antigo da gaveta encontra estrutura retirada. O componente captura a exceção e mantém o conteúdo recebido. `app/templates/core/partials/_supervisor_gaveta.html:1-27`, `app/templates/core/_drawer_generico.html:42`.
7. **Dois atendentes da fila:** provar concorrência de Passar e Desfazer na mesma abertura. `app/templates/core/partials/_supervisores_script.html:598-608`.
8. **Escopo:** x_5 contém alterações na Central de Atendimento e no formulário de Contas e setores. A origem dessas duas alterações na sequência de commits está [nao verificado]. `app/templates/chamados/painel_gestao.html:17`, `app/templates/core/config/_contas_setores_conta.html:7`.
9. **Teto de teste da volta:** excedido em duas linhas pelo x_4. `app/core/tests/test_smoke_supervisao_campo.py:1459-1486`.

### L-111 e tetos

A volta direta da gaveta do posto foi retirada, com os dois chamadores restantes utilizando a assinatura reduzida. A lápide 84 foi atualizada. `app/templates/core/partials/_supervisores_script.html:452`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/docs/LAPIDES.md:1071-1075`.

Minha contagem das linhas `+` dos diffs fornecidos, incluindo linhas em branco e substituições:

| Recorte | Linhas | Teto | Resultado |
|---|---:|---:|---|
| Produto inteiro, x_5 | 434 | 450 | Dentro |
| Produto da volta, x_4 | 48 | 48 | No teto |
| Testes da volta, x_4 | 30 | 28 | **Excedeu 2** | [nao verificado]
| Testes da fatia inteira | [nao verificado] | 500 | Sem contagem integral independente | [nao verificado]

A volta soma 40 linhas no script e oito nos demais templates. Nos testes, são 27 no smoke, duas no teste do painel e uma no teste de supervisão. `app/templates/core/partials/_supervisores_script.html:5-699`, `app/core/tests/test_smoke_supervisao_campo.py:69-1486`, `app/core/tests/test_painel_campo_postos.py:33-39`, `app/core/tests/test_supervisao_campo.py:563-570`.

A cópia não possui `.git`. O anexo x_5 também não traz o diff integral dos testes. Por isso, a contagem total de teste e a confirmação independente do hash estão [nao verificado]. [nao verificado]

## Prova e conclusão

O anexo x_6 relata a detecção dos doze defeitos plantados, inclusive `v1_chegada` depois da correção do teste. A execução independente desses resultados está [nao verificado]. [nao verificado]

O caso original de B1 foi curado. A volta introduziu uma janela em que a escolha apresentada e o destinatário usado podem divergir, além de manter perdas de interação durante atos concorrentes. `app/templates/core/partials/_supervisores_script.html:387-409`, `:437-446`.

**Pouso retido.** Os quatro bloqueios acima cabem na última volta de correção autorizada pelo aval fornecido. A verificação foi somente por leitura. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:47 · sessao 51dae9899ea5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | erros 11 | produto 405 | teste 820 | perguntas 0 | proximo: levar ao dono | onde: app/chamados/views_resolver.py:534

## 1. ERROS DO PAPEL

Referências utilizadas:

- R = `app/chamados/services/resolver_caso.py`
- V = `app/chamados/views_resolver.py`
- C, M, D, F = `app/templates/chamados/` → `painel_gestao.html`, `partials/modal_fio.html`, `detalhe_local.html`, `fio_colaborador.html`.

**Onze linhas precisam de correção:**

| Nº | Frase certa |
|---|---|
| 4 | A prévia nova mostra as selecionadas. A antiga também informa as excluídas por classe. V:374–378, `app/chamados/views_cobrar.py:455–472`. |
| 6 | Valida as respostas apresentadas, inclusive fora da classe A. Respostas já validadas são puladas, podendo ser materializadas por outra resposta do conjunto. `app/chamados/services/validacao.py:1342–1386`. |
| 7 | Mesmo escritor de cobrança, com oferta diferente. A lista antiga verifica cobrança já feita no dia. R:459–461, `app/templates/chamados/partials/_lista_chamados.html:85`. |
| 8 | Cobrar resposta no fio exige disputa muda. A Resolver também oferece pelo lado Cobrar. M:380–394, R:459–461. |
| 10 | HE da Resolver cobre os dias acima do limite. A Central conta todos os pendentes de decisão. `app/chamados/services/resolver.py:73–90`, `app/ponto/services/gestao_he.py:532–536`. |
| 23 | Mesmo escritor, com conferências adicionais de identidade e desligamento. M:126–146, `app/chamados/services/fio.py:967–975,1093–1117`. |
| 25 | Mesma guarda administrativa efetiva. A nova oferta verifica previamente as recusas da reabertura. M:430–461, R:374–381. |
| 26 | Mesmo escritor, mas o conjunto de órfãos oferecido pela Resolver é mais restrito. `app/chamados/services/fio.py:845–902,1055–1073`. |
| 40 | Mesma janela de troca de plantão, com restrição departamental adicional na Resolver. R:302–303,462; `app/ponto/views_troca_de_plantao.py:39–73`. |
| 42 | O encerramento pelo ato próprio ainda não substitui todas as mudanças de status. R:205–208,447–453, M:699–723. |
| 43 | Fecha o Pedido sem porta própria. A resposta do fio e a do detalhe têm escritores distintos, embora compartilhem a transição final. `app/chamados/services/fio.py:1328–1362`, `app/chamados/services/acoes_chamado.py:345–396`. |

**Demais linhas da conferência obrigatória:**

- **3, 5 e 9:** mesmos escritores e guardas. Seleção e recorte da Resolver seguem x_3(2–3). V:327–405. Paridade da ordem antiga de validação [nao verificado].
- **11, 12 e 13:** ressalvas procedentes. A Gestão de HE existente atende consulta por competência, empresa, ausência de retrato e dias fora da fila. Basta preservar seu acesso. C:121–129, `app/templates/chamados/partials/_he_da_central.html:14–19`.
- **22 e 24:** ressalvas procedentes. Conferir data tem diferença de oferta por área. Reenviar acrescenta confirmação do alcance e recusa de desligado. `app/chamados/views.py:1479–1489,1575–1630`.
- **27:** mesmo materializador. O saldo fora da fila permanece [nao verificado]. R:382–390, `app/chamados/services/fio.py:1213–1277`.
- **28–30:** mesma porta de encerramento, com confirmação adicional. A página antiga alcança todas as disputas abertas da pessoa. R:349–359, `app/chamados/services/acoes_disputa.py:286–313`.
- **35–36:** falta a proposta exclusivamente cadastral e a paridade de área. M:41–66, R:286–301,462.
- **41:** falta preservar a ciência e a consulta do registro, inclusive após a ausência decidida. R:219–220, `app/chamados/views.py:1710–1735`.

## 2. MENOS CÓDIGO

Aplicar MENOS-E-MAIS e reaproveitar as portas existentes. `CLAUDE.md:179–184`.

| Entrega | De → para produto/teste | Fundamentação | [nao verificado]
|---|---:|---|
| Aceite | 35/55 → 20/35 | Pedido em x_3 Tarde(4). Mover a leitura e o atualizador existentes. `app/chamados/services/painel.py:304–314`, C:345–351. |
| Equipe | 100/140 → 75/110 | Pedido em x_3 Tarde(4) e x_4 EQUIPE(a). Reutilizar Histórico, acrescentar período e assuntos, ajustar acesso. `app/core/views_painel_campo.py:40–90,176–189`. |
| Entrada no caso | 100/150 → 50/90 | Pedido em x_3 Mapa(7). Reusar caso, dia, pergunta e volta. Avisar quando o caso estiver ausente. V:520–546. |
| Proposta cadastral | 40/60 → 40/60 | Escolha b de x_4. Reutilizar proposta e POST existentes, fora dos totais. `app/chamados/services/proposta_no_fio.py:59–92`, `app/chamados/services/fio.py:1008–1018`. |
| Disputas | 45/70 → 15/30 | Link para a página existente, pela guarda atual. Regularização antiga fica até prova da cobertura. `app/chamados/views_disputa_admin.py:43–58`, R:382–390. |
| HE | 20/40 → 10/20 | Link para Gestão de HE com empresa e competência. `app/ponto/views.py:900–948`. |
| Inconsistências | 50/65 → 10/25 | Filtro Posto existente e link temporário de consulta da página atual. `app/templates/chamados/resolver.html:51–54`, `app/colaboradores/views.py:3389–3405`. |
| Ausência | 10/20 → 10/20 | Reutilizar o link que registra ciência. `app/chamados/views.py:1710–1735`. |
| **Total** | **400/600 → 230/390** | **Economia estimada de 170/210** [nao verificado]. |

A saída definitiva da página de inconsistências espera a cobertura dos 51 casos do dado fornecido, conforme x_1(3a,5). O filtro sozinho ainda não a prova. V:418–424.

**Novo teto geral proposto: 405 de produto e 820 de teste**, incluindo porta 40/150 e retirada 135/280. Estimativas anteriores ao diff [nao verificado]. [nao verificado]

## 3. PRIMEIRA RETIRADA PEQUENA

Depois da porta aberta, da validação pelo dono, da Central limpa e do aval de retirada, conforme x_1(5), x_3 Mapa(7–8) e x_4(3).

| O que pode sair | Produto/teste estimados | Prova exigida | [nao verificado]
|---|---:|---|
| Validar em lote e sua prévia, incluindo encaminhar o assistente à Resolver | 10/30 | `app/chamados/tests/test_resolver_validacao_lote.py:160,176,402,459`. |
| Cobrar TODOS | 5/20 | V:391–405. Conferir recortes e envio único em `app/chamados/tests/test_resolver_cobrar_massa.py:208,317–323`. |
| Dois botões cegos, linhas 47–48 | 0/10 | M:195–205. Atualizar `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:214`. |
| **Primeira retirada** | **15/60** | Estimativa incluída no teto geral [nao verificado]. |

Confirmar, corrigir, rejeitar respostas, GPS normal, exceção, aceitar folga e régua já têm atos correspondentes. Podem integrar a retirada seguinte assim que os links abrirem o caso certo e a paridade estiver provada. R:102–127,190–201,265–280,434–440.

Ficam para depois o Raio-X, HE, inconsistências, propostas cadastrais, disputas fora da fila, mudança livre de status e os demais atos dependentes da chegada correta. V:524–546, R:286–301,349–390; x_3 Tarde(4).

## 4. O QUE SOBE COM RISCO

- Avisos já enviados apontam para fio e painel antigos. Preservar destino e consulta. `app/api/views.py:2155,2162`, `app/chamados/services/acoes_disputa.py:379`.
- Um link pode abrir outro chamado da mesma pessoa silenciosamente. V:524–535.
- Contas de outra área podem perder decisão de ausência, proposta ou troca de plantão. R:286–303,462. Quantidade de contas [nao verificado].
- ADMIN precisa conservar guarda própria de TI antes da abertura. V:75–83,410,512–516.
- No celular, preservar os destinos do colaborador, pois a gestão tem entrada restrita. `app/core/middleware.py:309–313`, `app/templates/core/dashboard_colaborador_v2.html:73–83`.
- Uso de Assumir/Liberar, saldo das âncoras e regularização de batidas [nao verificado]. F:217–226, M:684–693, R:360–364.

## 5. PERGUNTAS AO DONO

Nenhuma nova. As escolhas de Equipe, proposta cadastral e assistente constam de x_4. As condições restantes são de cobertura, paridade e medição, conforme `app/docs/CORTES.md:2114–2118`.

Conferência exclusivamente em leitura. Validação em produção, censo de contas e execução dos testes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:45 · sessao 9cc586116742 · - · - · origem=Ronald (tmux)

**Pouso 2 revisto:** 230 linhas de produto e 390 de teste, redução estimada de 170/210 [nao verificado]. [nao verificado]

| Entrega | Produto/teste | Simplificação | [nao verificado]
|---|---:|---|
| Aceite | 20/35 | Mover o trecho existente para as pílulas. O JSON e o atualizador já existem. x_3 Tarde(4), `painel.py:304–314`, `painel_gestao.html:345–351`. |
| Equipe | 75/110 | Reusar Histórico, acrescentar sete dias e assuntos, ajustar a guarda da gaveta e dos atos. x_3 Tarde(4), x_4 EQUIPE(a), `views_painel_campo.py:40–90,176–189`, `atos_de_gestao.py:687–726`. |
| Entrada | 50/90 | Reusar caso/dia/pergunta e envelope de volta. Avisar se o caso não aparecer, sem abrir outro automaticamente. x_3 Mapa(7), `views_resolver.py:520–546`, `nav_extras.py:42–108`. |
| Proposta cadastral | 40/60 | Abrir quadro independente de chamado, reutilizando a proposta e o POST existentes. x_4 BBB, `proposta_no_fio.py:59–92`, `fio.py:1008–1018`, `views_resolver.py:638–665`. |
| Disputas | 15/30 | Link em Mais para a página existente, que lista todas as disputas abertas. Preservar regularização antiga até prova da cobertura. x_3 Mapa(4), `acoes_disputa.py:310–313`. |
| HE | 10/20 | Link para Gestão de HE por competência/empresa. A Resolver só inclui HE acima do limite. `gestao_he.py:488–497`, `resolver.py:73–90`, `ponto/views.py:900–948`. |
| Inconsistências | 10/25 | Filtro existente; manter transitoriamente link para consulta dos 51 casos ausentes, até provar cobertura conforme x_1(3a,5). `resolver.html:51–54`, `colaboradores/views.py:3389–3405`. |
| Ausência | 10/20 | Preservar link existente que registra ciência; nenhum mecanismo adicional. `chamados/views.py:1710–1735`. |

MENOS-E-MAIS determina trava na origem e aviso simples para evitar mecanismos novos (`CLAUDE.md:179–184`).

Com os tetos originais dos pousos 1 e 3, total proposto 405/820 [nao verificado]. A retirada parcial exige reestimar o terceiro.

Riscos concretos:

- Avisos antigos têm endereços gravados para o painel do chamado e o fio. `api/views.py:2155,2162`, `acoes_disputa.py:379`.
- Acervo da Folha pode conter `href` pronto; adaptar na leitura. `tarefa_do_dia.py:1128–1156,1189–1202`.
- Resolver bloqueada no celular de equipe; Avisos e Chamados do colaborador precisam conservar seus destinos. `core/middleware.py:309–313`, `dashboard_colaborador_v2.html:73–83`.

## 30/12 05:45 · sessao 1700859bce8c · - · - · origem=Ronald (tmux)

- **27–30:** regularização e encerramento possuem escritores existentes, mas a gaveta restringe a disputa e exige confirmação do alcance. Preservar a página administrativa existente como destino para disputas fora da fila. `app/chamados/services/resolver_caso.py:349–390`, `app/chamados/services/fio.py:1213–1232`, `app/chamados/services/acoes_disputa.py:286–310`.
- **35–36:** falta proposta exclusivamente cadastral e paridade de área. `app/templates/chamados/partials/modal_fio.html:39–66`, `app/chamados/services/resolver_caso.py:286–301,462`.
- **40:** a Resolver acrescenta recusa departamental à troca de plantão. A porta existente exige os dois direitos e a visibilidade da pessoa. `app/chamados/services/resolver_caso.py:302–303,462`, `app/ponto/views_troca_de_plantao.py:39–73`.
- **41:** reutilizar o link existente que registra ciência e abre a ausência. `app/chamados/views.py:1710–1735`.
- **42–43:** fechamento de Pedido existe, mas a Resolver usa a resposta livre do fio, enquanto o detalhe usa `acao_resposta_livre`. Ambos chamam a transição compartilhada. `app/chamados/views_resolver.py:647–650`, `app/chamados/services/fio.py:1328–1362`, `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:345–396`.
- **7–8:** mesma porta de cobrança, ofertas diferentes. `app/chamados/views_cobrar.py:138–150`, `app/templates/chamados/partials/_lista_chamados.html:85`, `app/templates/chamados/partials/modal_fio.html:380–394`, `app/chamados/services/resolver_caso.py:459–462`.
- **Primeiro pouso:** candidatos 18–21, 31–34, 37–39, 47–48, após comprovar acesso ao caso exato e paridade dos atos. Testes existentes `app/chamados/tests/test_resolver_decide.py:123,135,487,501,539,567,606,619,1099,1122,1168,1182`. Os controles cegos constam em `app/templates/chamados/partials/modal_fio.html:195,202`, sem tratador identificado.
- Validação produtiva, uso real e quantidade de contas atingidas [nao verificado].

## 30/12 05:45 · sessao 4c9781349a4a · - · - · origem=Ronald (tmux)

- 4: prévia antiga mostra o universo inteiro, as classes excluídas e a ordem das perguntas. A nova mostra as selecionadas. A seleção por página foi aprovada em x_3(2). `app/chamados/views_cobrar.py:455–472`, `app/chamados/views_resolver.py:327–378`.
- 6: mesmo escritor, inclusive respostas fora da classe A. A nova confirmação limita às respostas vistas e exige par de intervalo confirmado. Já validadas são puladas. `app/chamados/services/validacao.py:1342–1386`.
- 11–13: preservar a Gestão de HE existente por link, inclusive quando faltam retratos ou não há pendências. `app/templates/chamados/painel_gestao.html:121–129`, `app/templates/chamados/partials/_he_da_central.html:14–19`.
- 23, 25 e 26: mesmas portas de escrita, com conferências adicionais na Resolver. A oferta de órfãos também filtra desligamento, dias já presentes e marcos elegíveis. `app/chamados/services/fio.py:891–902,967–975,1055–1073,1093–1133`.
- 3, 5 e 9: equivalência de guarda e escritor confirmada, sujeita aos recortes aprovados. `app/chamados/views_resolver.py:327–405`.
- 22 e 24: ressalvas do papel confirmadas. `app/chamados/views.py:1479–1489,1575–1630`.

## 30/12 05:39 · sessao bf23cfbcd4a2 · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/core/tests/test_batida_sem_rede_desfecho.py:100

Construção entregue na cópia, dentro dos dois tetos. HEAD permanece em `42783cd22d91d93af5987b0bc965c490209f1c53`.

## Numstat contra a BASE

**Produto — 65/90 linhas de entrada.**

```text
52  32  app/static/pwa.js
 4   9  app/static/sem-rede.html
 1   1  app/static/sw.js
 8   8  app/templates/ponto/bater_ponto_v2.html
```

**Teste — 88/88 linhas de entrada.** [nao verificado]

```text
 9   3  app/core/tests/navegador_sem_rede.py
 9   7  app/core/tests/test_batida_sem_rede.py
30  15  app/core/tests/test_batida_sem_rede_casca.py
39  10  app/core/tests/test_batida_sem_rede_desfecho.py
 1   1  app/folha/tests/test_os6_botao_do_dia_c5.py
```

## Decisões

| Decisão | Construção |
|---|---|
| D-1 | Casca anônima, confirmação Sim/Não, recusa persistida por identidade e atribuição em transação. `app/static/pwa.js:117,155,246` |
| D-2 | Frase de confirmação após guardar sem identidade. `app/static/pwa.js:140`, `app/static/sem-rede.html:46` |
| D-3 | POST online sem timestamp do aparelho, fila envia `b.timestamp` corrigido. `app/templates/ponto/bater_ponto_v2.html:387`, `app/static/pwa.js:206` |
| D-4 | Guarda de toque em curso nas quatro recargas. `app/static/pwa.js:46,518`, `app/templates/ponto/bater_ponto_v2.html:147,367,369` |
| D-5 | Tentativa após guardar, repetição por minuto e uma sincronização em curso por página. `app/static/pwa.js:143,179,405` |
| D-6 | 409 e 200 inconclusivo entram na fila. O 409 também deixa a autoria pendente de confirmação. `app/templates/ponto/bater_ponto_v2.html:184,396,405` |
| D-7 | Marca do SW comparada como texto com `'true'`. `app/static/sw.js:2` |
| D-8 | Identidade exigida para inicialização e sincronização do colaborador. `app/static/pwa.js:6,179,233,412` |
| D-9 | Órfãos retirados e `aberta_do_container` restaurada no teste da folha. `app/static/pwa.js:99,393`, `app/folha/tests/test_os6_botao_do_dia_c5.py:113` |

A cena de origem verifica a pergunta com **30/12/2026, 07:02**, seguida de Sim. A segunda cena verifica Não, reabertura pela primeira pessoa e confirmação pela segunda. `app/core/tests/test_batida_sem_rede_casca.py:38,74`

## Defeitos a plantar

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| D-1 | `app/static/pwa.js:158` — `else store.put({...atual, recusas: [...(atual.recusas \|\| []), identidadeDaPagina]});` | `else return;` | `test_R13_A_recusa_e_B_confirma_a_mesma_batida`, casca:74 |
| D-2 | `app/static/pwa.js:140` — `aviso.textContent = 'Quando a internet voltar, abra o site e confirme que foi você.'` | `aviso.textContent = '1 ' + avisoSemDono` | `test_toque_em_aba_de_A_depois_de_B_entrar`, batida:75 |
| D-3 | `app/static/pwa.js:206` — `form.append('timestamp_dispositivo', b.timestamp);` | Usar `b.timestamp_dispositivo` | `test_T8_T9_origem_500_antes_e_depois_da_escrita`, desfecho:100 |
| D-3 | `app/templates/ponto/bater_ponto_v2.html:387` — `fd.set('gps_accuracy', window._gpsAccuracy==null?'':Math.round(window._gpsAccuracy));` | Acrescentar `fd.set('timestamp_dispositivo', new Date(instante).toISOString());` | `test_online_hora_do_servidor_e_atualizacao_durante_toque`, desfecho:151 |
| D-4 | `app/static/pwa.js:46` — `\|\| window.batidaEmCurso?.()` | Retirar a guarda | `test_online_hora_do_servidor_e_atualizacao_durante_toque`, desfecho:151 |
| D-5 | `app/static/pwa.js:143` — `if (navigator.onLine) Promise.resolve(syncEmCurso).then(sincronizarBatidas);` | Apagar a chamada | `test_rede_volta_antes_de_guardar_e_reenvio_por_minuto`, desfecho:161 |
| D-5 | `app/static/pwa.js:405` — `if (paginaColaborador) setInterval(sincronizarBatidas, 60000);` | Apagar a linha | Mesmo teste, desfecho:161 |
| D-5 | `app/static/pwa.js:180` — `if (!syncEmCurso)` | Retirar a condição | `test_T2_resposta_atrasada_nao_ressuscita_item_confirmado`, desfecho:68 |
| D-6 | `app/templates/ponto/bater_ponto_v2.html:396` — `\|\| r.status===409` | Retirar a condição | `test_409_e_200_sem_confirmacao_entram_na_fila`, desfecho:144 |
| D-6 | `app/templates/ponto/bater_ponto_v2.html:184` — `throw new Error('Sem confirmação');` | `v2Aviso('Não foi possível confirmar. Confira no seu espelho.');` | Mesmo teste, desfecho:144 |
| D-7 | `app/static/sw.js:2` — `'__TELA_SEM_REDE__' === 'true'` | `__TELA_SEM_REDE__` | `test_marca_crua_entregue_pelo_programa_antigo_desliga_a_casca`, casca:138 |
| D-8 | `app/static/pwa.js:6` — `!!identidadeDaPagina &&` | Retirar a exigência | `test_login_e_gestao_sem_banco_nao_abrem_banco`, batida:97 |

## Pendências de certificação

- Divergência fora do escopo autorizado. `app/ponto/tests/test_pergunta_da_batida_repetida.py:169` ainda exige o timestamp online, contrariando D-3.
- `git diff --check` concluído sem ocorrências.
- RED cronológico, execução dos mutantes e suíte, conforme delegação expressa ao Code — **[nao verificado]**. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:39 · sessao 848e4f3216bb · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: substitutos construídos, cobertura e permissões ainda incompletas | pousos 3 | produto 575 | teste 1030 | perguntas 0 | proximo: conferencia | onde: app/chamados/views_resolver.py:505

## 1. Tabela atualizada

Referências abreviadas: **R** = `app/chamados/services/resolver_caso.py`; **V** = `app/chamados/views_resolver.py`; **C, M, D, F** = `app/templates/chamados/{painel_gestao.html,partials/modal_fio.html,detalhe_local.html,fio_colaborador.html}`.

| Nº de x_2 | Substituto atual | Faz igual? |
|---|---|---|
| 1 | Filtro Posto, `app/templates/chamados/resolver.html:51` | Em parte. O botão antigo já saiu. |
| 3 | Validar várias, `V:474` | Sim, mesma guarda e escritor por resposta. |
| 4 | Prévia da validação, `V:327–386` | Sim, dentro da seleção oferecida. |
| 5 | Confirmação das selecionadas, `app/chamados/services/validacao.py:1276–1383` | Sim. A marcação por página é a mudança aprovada em x_3(2). |
| 6 | Validar todas as respostas do chamado, `V:547–555` | Sim, inclusive respostas fora da classe A. Mesma guarda e materialização. `app/chamados/tests/test_resolver_validacao_lote.py:310`. |
| 9 | Cobrar todos, `V:391–405` | Mesmo escritor e permissão. O resultado depende do recorte da Resolver, inclusive seu período. |
| 11 | Gestão de HE alternativa, `V:205–258` | Em parte. Já sinaliza retrato ausente, falta o acesso correspondente à Gestão de HE. |
| 12 | Calendário HE, `app/chamados/services/resolver_he.py:21–38` | Em parte. É individual. Falta a visão por empresa e competência. |
| 13 | Autorizar/Dar ciência, `app/chamados/services/resolver_he.py:79–92` | Mesma decisão. Falta o destino de consulta da gaveta antiga. |
| 14 | Botão Resolver, `C:244–249` | Construído. Retirada do Raio-X ainda condicionada. |
| 15 | Lista Resolver, `V:426–479` | Em parte. Faltam aceite nas pílulas e histórico em Equipe. |
| 16 | Abrir pessoa, `V:520–546` | Em parte. Um chamado fora do filtro pode abrir outro caso. |
| 22 | Conferir data, `R:338–347` | Mesmo escritor e guarda POST. Diverge a oferta para outra área, conforme seção 3. |
| 23 | Aplicar hora da conversa, `R:391–395` | Sim. Mesmo escritor e área, com conferência da oferta. |
| 24 | Reenviar questionário, `R:323–337` | Mesma porta. A Resolver acrescenta conferência do alcance e recusa desligado. `app/chamados/views.py:1575–1633`. |
| 25 | Reabrir pela TI, `R:373–381` | Sim, inclusive a guarda administrativa efetivamente praticada. |
| 26 | Perguntar ao colaborador, `R:365–371` | Sim. Mesmo escritor de perguntas órfãs da pessoa. |
| 27 | Regularizar disputa, `R:382–390` | Mesmo escritor, inclusive materialização de resposta validada. Cobertura fora da fila pendente. `app/chamados/services/fio.py:1213–1277`. |
| 28 | Mais, `R:349–359` | Em parte. Falta alcançar todas as disputas acessíveis no link antigo. |
| 29 | Encerrar perguntas sem resposta, `app/chamados/views_disputa_admin.py:36–78` | Mesmo escritor e guarda. A página antiga alcança disputas da pessoa fora do caso escolhido. |
| 30 | Selecionar perguntas e justificar, `app/templates/chamados/partials/_resolver_pessoa.html:211–213` | Sim, dentro da disputa oferecida. |
| 35 | Aplicar proposta, `R:286–298` | Em parte. Falta proposta exclusivamente cadastral e paridade de área. |
| 36 | Recusar proposta, `R:295–301` | Mesma ressalva da 35. |
| 41 | Aprovar/Rejeitar ausência, `R:210–263` | Em parte. A abertura antiga também registra ciência e existem diferenças de área. |
| 42 | Responder e encerrar, `R:205` | Em parte. Falta comprovar que todos os encerramentos necessários acontecem pelo ato próprio. `app/chamados/services/fio.py:1328–1362`. |

Seguem cumpridas as linhas **7, 8, 10, 17–21, 31–34, 37–40, 43, 47 e 48**, ressalvada a abertura da Resolver. Os dois botões cegos continuam sem tratador: `M:195,202`; `R:110,190–301,362`.

**Linhas condicionadas da lista anterior:**

- **2:** a página de inconsistências usa a ata do dia e o posto da escala ativa. A Resolver usa seu próprio recorte de chamados. O dado fornecido aponta 449 casos, dos quais 47 entregues e 4 arquivados ficam fora. A cobertura integral ainda falta. `app/ponto/worklist.py:38–83`; `app/chamados/services/resolver.py:192–197`; x_1(3a).
- **44–45:** Assumir/Liberar. Uso individual nos últimos 30 dias [nao verificado]. `F:217–226`.
- **46:** resolução das duas âncoras legadas [nao verificado]. `M:684–693`.
- **49–50:** Regularizar batidas já tem link no Mais para a página existente. Uso em 90 dias [nao verificado]. `R:360–364`; `app/chamados/urls.py:62–68`.
- **51–52:** permanecem no detalhe, conforme a exceção aprovada. `D:255–268`; `app/docs/LEIS.md:760`.

## 2. Pousos e tetos

Tetos propostos de linhas **adicionadas**, incluindo linhas substitutas. São estimativas anteriores ao diff [nao verificado].

| Pouso | Produto | Teste | Entrega | [nao verificado]
|---|---:|---:|---|
| 1. Porta | 40 | 150 | Resolver aberta ao DP e à Supervisão. |
| 2. Completar destinos | 400 | 600 | Tudo que ainda precisa receber o trabalho da Central. |
| 3. Retirada | 135 | 280 | Limpeza simultânea e troca dos caminhos externos. |
| **Total** | **575** | **1030** | Porta incluída. |

**Pouso 1 — porta, teto já aprovado em x_4.** [nao verificado]

- Abrir pela mesma guarda da Central, igualar as permissões dos atos e separar a guarda TI do ADMIN. `app/colaboradores/mixins.py:368`; `R:462–465`.
- Conta do teto: 10 linhas de porta, 10 de ADMIN, 20 de paridade; testes 60 de quatro perfis, 40 de ADMIN, 50 de atos. [nao verificado]
- Depende dos botões F5 no ar e da palavra do dono. Reversível pela restauração da guarda anterior enquanto a Central oferece os atos antigos. x_4(1–3).

**Pouso 2 — completar destinos, sem retirar controles.** [nao verificado]

| Entrega | Produto/teste | [nao verificado]
|---|---:|
| Aceite das cobranças nas pílulas, reutilizando `app/chamados/services/painel.py:314` | 35/55 |
| Equipe, mesma leitura do Histórico, sete dias e assuntos. `app/core/atos_de_gestao.py:687–726` | 100/140 |
| Endereço de entrada na Resolver com pessoa, chamado, dia, pergunta e volta. `V:491–546` | 100/150 |
| Proposta cadastral fora da fila, opção b. `R:286–301` | 40/60 |
| Disputas e regularização alcançáveis fora da fila. `R:349–390` | 45/70 |
| Consulta HE por competência/empresa e retrato ausente. `V:205–258` | 20/40 |
| Cobertura das inconsistências por posto, inclusive consulta dos entregues e arquivados. `app/ponto/worklist.py:38–83` | 50/65 |
| Preservar ciência e acesso ao registro de ausência. `app/chamados/views.py:1710–1735` | 10/20 |

Depende da porta, do Chegou e Viu e da Central limpa. A volta retira as novas entradas enquanto os controles antigos seguem disponíveis. `app/docs/BACKLOG.md:3074,3087`; x_1(5), x_3 Mapa(5).

**Pouso 3 — retirada, depois do novo aval.** [nao verificado]

- Saem Raio-X, HE, lote, Cobrar todos, página de inconsistências e atos repetidos no modal, fio, detalhe e turno, após satisfeitas suas condições individuais. `C:15,107,121,250`; `M:125–693`; `D:225–406`; x_3 Mapa(7).
- Entram os links **Resolver** no caso certo, preservando as portas POST compartilhadas e os endereços antigos de consulta. `app/chamados/urls.py:16–68`.
- Produto: 34 locais de chegada previstos × 2 linhas + 22 de adaptação de endereços gravados + 24 de abertura do caso nas quatro telas + 21 de compatibilidade = **135**.
- Teste: seis grupos de links × 20 + quatro percursos de volta × 15 + dez verificações de retirada × 5 + cinco percursos de consulta/recusa × 10 = **280**. [nao verificado]
- A reversão restaura as interfaces e os links antigos com os mesmos escritores. A ordem de volta dos pousos dependentes é 3, 2, 1. `app/chamados/urls.py:21–68`.

## 3. O que trava de verdade

A Central aceita staff ou membros dos grupos `dp_rh`, `gestor`, `admin_ti`. A Resolver ainda exige também `ver_saude_sistema`. `app/chamados/views.py:51–54,853`; `app/colaboradores/mixins.py:368–371`.

| Papel | Perda ou diferença encontrada |
|---|---|
| DP | Sem saúde do sistema perde todos os atos transferidos pela porta atual. Com a abertura, mantém atos da sua área. A validação em lote já recusa DP puro na Central. `app/chamados/views_cobrar.py:446–452`. |
| Supervisão | Mesmo bloqueio de entrada. Pode ter direito de ausência e perder a oferta na Resolver por ser outra área. `app/colaboradores/mixins.py:395–402`; `R:462`; `app/ponto/views.py:2806,2911`. |
| DP/Gerência com direito de escala | A proposta cadastral era decidida por pessoa, com `editar_escalas`. A Resolver exige ainda caso e área compatível. `app/chamados/services/fio.py:1008–1018`; `R:287–299,462`. |
| TI | Entra quando satisfaz ambas as guardas. Reabrir e encerrar administrativamente aceitam também qualquer staff, inclusive DP/Supervisão. `app/chamados/services/acoes_disputa.py:272–273`; `app/chamados/views_disputa_admin.py:36–39`. |
| Demais gestores/staff | A abertura deve seguir a Central. Direitos efetivos e departamento continuam determinados pelas portas existentes. `app/chamados/utils.py:55–91`. |

Número de contas em cada situação [nao verificado].

Há ainda uma divergência inversa: Conferir data aparece na Resolver para quem tem `gerir_chamados`, mesmo de outra área. O modal antigo oculta esse botão por área, embora sua porta POST já aceite aquele direito. `M:126,177–182`; `R:337–350`; `app/chamados/views.py:1481`.

O ADMIN precisa continuar exclusivo da TI nos quatro lugares. `app/colaboradores/views.py:2298`; `V:75,410,512–515`. A diferença administrativa encontrada deve ser comunicada com o número de contas [nao verificado], conforme x_4(2).

Equipe tem acesso decidido por **EQUIPE(a)**. A guarda da Central deve valer também na gaveta histórica e no detalhe dos atos, hoje sujeitos a `ver_gestao_de_campo`. `C:134–140`; `app/core/views_painel_campo.py:90,176–189`.

Outras travas:

- Aceite das cobranças e Equipe precisam estar no ar antes do Raio-X sair. A Folha continua consumindo `placar_aceite`. `app/folha/views_retrato.py:580`; `app/docs/CORTES.md:2291`.
- Cobertura das validadas sem materialização, casos sem ato próprio, âncoras e uso de regularização/atribuição. Saldos atuais [nao verificado]. `app/docs/CORTES.md:2114,2985–2987`.
- Botões F5 validados pelo dono em produção, porta aberta, Central limpa e novo aval da retirada. Estado efetivo em produção [nao verificado]. x_1(5), x_4(3–4).

### Caminhos externos do pouso 3 [nao verificado]

- Folha, célula e retrato: `app/chamados/services/tarefa_do_dia.py:919,944`; `app/folha/views.py:788`; `app/folha/retrato_folha.py:1154`.
- Espelho, calendário e Cadastro x Realidade: `app/templates/ponto/espelho.html:251`; `app/templates/colaboradores/partials/_calendario_grade.html:121`; `app/escala/services/cadastro_realidade.py:857,893`.
- Assistente e pautas: abrir a Resolver para revisar o lote, opção b. `app/templates/core/_copiloto.html:77,200,239,555`; `app/pautas/semanal.py:137`.
- Justificativa, turno e diagnóstico: `app/templates/ponto/partials/painel_justificativa.html:86`; `app/templates/chamados/partials/painel_chamado_turno.html:69,92`; `app/colaboradores/services/drawer.py:147`.
- Avisos de equipe: `app/chamados/services/acoes_disputa.py:379`; `app/api/views.py:2155,2162`; `app/chamados/services/cobranca.py:275,282`; `app/ponto/utils.py:73,152`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:102,118,176,192`.
- Endereços já gravados: adaptar na leitura, preservando identidade e origem. `app/chamados/services/tarefa_do_dia.py:1128–1156,1189–1202`.
- Barra, conversa, benefícios, relatórios, aceite do colaborador e arquivados mantêm acesso de consulta. `app/templates/base.html:163`; `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`; `app/relatorios/views.py:1046`; `D:133–199`.

## 4. Testes que prendem a retirada [nao verificado]

Caminhos abaixo relativos a `app/chamados/tests/`, salvo indicação.

| Testes | Mudança | [nao verificado]
|---|---|
| `test_resolver.py:132,147`; `test_resolver_decide.py:812`; `test_resolver_validacao_lote.py:132`; `test_resolver_mais_portas.py:353` | Atualizar a antiga porta TI, mantendo as recusas por ato. |
| `app/colaboradores/tests/test_escala_botao_admin.py:46,61,108` | Preservar exclusividade TI do ADMIN. |
| `test_fila_validar_lote.py:417–448`; `test_ui_fatia0.py:6–30` | Trocar verificações dos botões antigos. Preservar classe A, irmã do intervalo e ordem. |
| `test_central_rapida.py:203–212`; `test_selo_painel_oferece_cobrar.py:176–296` | Retirar expectativa de Cobrar na Central. Preservar filtros e regra de recobrança. |
| `test_atalho_he_na_central.py:340–595` | Mudar a localização. Preservar acesso, competência e retrato ausente. |
| `test_aceite_placar_vivo.py:16–30`; `test_central_rapida.py:108–128` | Mover aceite e Equipe para os novos leitores. |
| `test_c7_tela_admin_encerra.py:197–245`; `test_reabertura_que_a_porta_recusa.py:126–177` | Mudar oferta e tela. Preservar seleção, motivo e recusas. |
| `test_bo_rotulo_encerrado.py:416`; `test_e4d_contrato_rota_b_reabrir.py:121–147` | Rever seletor de status e oferta antiga, conservando as regras demonstradas. |
| `test_resolver_validacao_lote.py:310–473`; `test_resolver_cobrar_massa.py:116–229,317–366` | Preservar validação integral, filtros, prévia, trava e envio único. |
| `test_resolver_mais_fio.py:119–149,246–381`; `test_resolver_mais_portas.py:139–325` | Preservar materialização, hora, reabertura, data, encerramento e regularização. |
| `app/folha/tests/test_retrato_destinos_no_core.py:66–279`; `app/core/tests/test_selo_volta_ao_contexto.py:347–621` | Trocar destino esperado, provando o mesmo caso e a volta. |

Suíte, testes de navegador, medidas e censo produtivo não executados [nao verificado]. [nao verificado]

## 5. Perguntas ao dono

Nenhuma nova. As opções de Equipe, proposta cadastral e assistente já foram decididas em x_4. A exceção de GPS também está escrita em `app/docs/LEIS.md:760`. As lacunas restantes exigem cobertura, conferência ou medida, conforme `app/docs/CORTES.md:2114–2118` e `CLAUDE.md:203–207`.

PERGUNTAS DE LEI: 0

## 30/12 05:37 · sessao 18e6d8bc4746 · - · - · origem=Ronald (tmux)

**Porta e regressões de acesso**

- Central abre por `is_staff` ou grupo `dp_rh`, `gestor`, `admin_ti`. Resolver exige também `ver_saude_sistema`. DP e SUP que abrem a Central sem esse direito perderiam todos os atos retirados antes do pouso da porta. `app/chamados/views.py:40,51,853`; `app/colaboradores/mixins.py:368`.
- SUP com `ver_ausencias` e `editar_ausencias` atualmente abre, dá ciência e decide ausência. Resolver suprime os atos no chamado DP pela área, mesmo com direito de decidir. O padrão semeado SUP possui ambos os direitos. `app/colaboradores/mixins.py:395–402`; `app/chamados/views.py:1710–1735`; `app/ponto/views.py:2099,2806,2911`; `app/chamados/services/resolver_caso.py:250–263,462`; `app/chamados/catalogo/modulos.py:120`.
- DP, GER ou outra competência com `editar_escalas` pode aplicar/recusar proposta via fio, cuja porta não cobra área. Resolver exige caso associado e suprime atos fora da área. `app/chamados/services/fio.py:1008–1018`; `app/chamados/services/proposta_no_fio.py:136,168`; `app/chamados/services/resolver_caso.py:287–299,462`.
- Cobrar, conferir data e validar integral exigem `gerir_chamados` em ambas as portas. Lote exige também Supervisão. Confirmar individualmente, GPS, responder/encerrar e os atos de folga/régua usam gestor e área. `app/chamados/views_cobrar.py:139,155,245,446`; `app/chamados/views.py:472–612,1481`; `app/chamados/views_resolver.py:370,425,549`; `app/chamados/services/fio.py:1033–1052,1080–1110,1328–1356`.
- Conferir data ganha oferta fora da área na Resolver, apesar de o modal ocultá-la. A porta antiga já permite a quem tem `gerir_chamados`, sem área. `app/templates/chamados/partials/modal_fio.html:126,177`; `app/chamados/services/resolver_caso.py:337–350,371`; `app/chamados/services/validacao.py:1163–1191`.
- DP/SUP staff também passam na guarda de reabrir/encerrar disputa administrativa, que aceita staff ou grupo `admin_ti`. X4 pede relatar a divergência com a regra textual “só TI”, mantendo a porta atual. `app/chamados/services/acoes_disputa.py:272–273,325`; `app/chamados/views_disputa_admin.py:36–39`. Quantidade [nao verificado].
- Equipe hoje é incondicional para quem abre a Central. EQUIPE (a) exige que a entrada e o detalhe compartilhado do Histórico admitam esse público. Gestão de Campo inteira continua com sua guarda própria. `app/templates/chamados/painel_gestao.html:134–140`; `app/core/views_painel_campo.py:77–105,176–189`; `app/colaboradores/mixins.py:332`.

**Testes da porta** [nao verificado]

- Ajustar `app/chamados/tests/test_resolver.py:132,147`, `test_resolver_decide.py:812`, `test_resolver_validacao_lote.py:132–159` e `test_resolver_mais_portas.py:352–365`.
- Preservar recusa para quem não abre a Central, para ação sem direito, fora da área e lote sem Supervisão. Preservar identidade da guarda em `test_resolver_mais_portas.py:325–335`.
- ADMIN continua TI nos quatro pontos `app/colaboradores/views.py:2298`; `app/chamados/views_resolver.py:75,408,505`. Ajustar o nome da guarda nos testes `app/chamados/tests/test_escala_botao_admin.py:46,61,108–115`.
- Teto da porta já aprovado em x4: produto 40, teste 150, uma volta. As diferenças de cobertura devem receber o tratamento de paridade antes da retirada. [nao verificado]

Nenhuma execução de testes ou alteração de arquivos. [nao verificado]

## 30/12 05:36 · sessao bbcee7968707 · - · - · origem=Ronald (tmux)

- A abertura externa exige uma entrada própria para a Resolver. Hoje `?pessoa=` abre o quadro ADMIN, e uma chave de chamado ausente na gaveta pode abrir outro caso. `app/chamados/views_resolver.py:410,491–493,520–546`.
- Deve preservar os endereços antigos do Retrato, inclusive aqueles armazenados como `href`, e converter os destinos de decisão na leitura. `app/chamados/services/tarefa_do_dia.py:1128–1156,1189–1210`.
- O Assistente ainda confirma lotes diretamente. A opção b aprovada leva essa confirmação à Resolver. `app/templates/core/_copiloto.html:17,76–77,218–250`.
- Teto estimado da retirada e troca dos links, excluídas as linhas removidas, de 135 linhas de produto e 280 de testes. A entrada canônica na Resolver representa cerca de 100/150 linhas adicionais em pouso anterior [nao verificado]. [nao verificado]
- As referências completas dos links e testes afetados foram encaminhadas ao agente principal. Nenhum arquivo alterado e nenhuma suíte executada. [nao verificado]

## 30/12 05:36 · sessao 6c6f5aa02720 · - · - · origem=Ronald (tmux)

- **3–5:** substitutos implementados, com mesma guarda, escritor e resultado por pergunta. A abrangência muda para a resposta da linha/página e seu par confirmado. `app/chamados/views_resolver.py:327–386`; `app/chamados/views_cobrar.py:446–501`.
- **6:** validação integral disponível, inclusive fora da classe A, com o mesmo escritor e guarda. Exige confirmação da seleção. `app/chamados/views_resolver.py:548–554`; `app/chamados/services/validacao.py:1228–1263`; `app/chamados/tests/test_resolver_validacao_lote.py:310`.
- **9:** cobrança em massa usa exatamente a porta anterior, respeitando os filtros da Resolver. `app/chamados/views_resolver.py:391–405`; `app/chamados/views_cobrar.py:153–236`.
- **22–27:** atos implantados no Mais, compartilham portas de escrita, com confirmações adicionais de identidade e alcance. Reenviar também recusa desligado. `app/chamados/services/resolver_caso.py:323–395`; `app/chamados/views.py:1460–1491,1555–1654`; `app/chamados/services/fio.py:1055–1133,1213–1277`.
- **28–30:** encerramento implantado pelo mesmo escritor e guarda staff/admin_ti. Falta abranger disputas fora da fila, pois a página antiga consulta a pessoa e o Mais depende da disputa eleita do caso. `app/chamados/views_disputa_admin.py:36–78`; `app/chamados/services/resolver_caso.py:349–359`.
- **35–36:** proposta sem chamado resolvido ainda não alcançada. `app/chamados/services/resolver_caso.py:286–301`; `app/templates/chamados/partials/modal_fio.html:41–65`.
- **41:** decisão disponível. A consulta antiga também registra ciência e transição para análise, efeito ausente na gaveta. `app/chamados/views.py:1710–1735`; `app/chamados/services/resolver_caso.py:210–264`.
- **42:** mudança livre de status continua sem equivalente integral. O formulário anterior aceita os estados do catálogo. `app/chamados/services/fio.py:1328–1362`.
- **Porta:** Central aceita staff ou grupos dp_rh, gestor, admin_ti. Resolver exige adicionalmente ver_saude_sistema. Encerrar e reabrir administrativamente aceitam staff, inclusive staff de setores diversos. Quantidade de contas [nao verificado]. `app/chamados/views.py:51–55`; `app/colaboradores/mixins.py:368–371`; `app/chamados/services/acoes_disputa.py:272–273`.

Testes e referências detalhadas enviados ao agente principal. Nenhum arquivo alterado ou teste executado. [nao verificado]

## 30/12 05:31 · sessao 7f760ac66d03 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: Code gerar HAIKU-DENTES e executar RED-CERTO | onde: app/core/intake_operador.py:200

Construção da volta 1 entregue na cópia, sobre a base `b7bd17ffd50176351b34b52d0f50fe6e55973605`. Certificação da suíte, dos REDs e dos mutantes [nao verificado].

## Teto

Medido com `git diff --numstat e5ee05243`, contando as linhas que entram.

| Área | Entram | Teto | Folga |
|---|---:|---:|---:|
| Produto em app/ | 500 | 500 | 0 |
| Testes em app/ | 650 | 650 | 0 | [nao verificado]
| Gerador dos dentes | 14 | 40 | 26 |

`git diff --check` retornou zero. Os quatro arquivos alterados são:

- [app/core/intake_operador.py](core/intake_operador.py)
- [app/core/views_ia.py](core/views_ia.py)
- [app/core/tests/test_ia_operador.py](core/tests/test_ia_operador.py)
- [bin/gerar_haiku_dentes.py](../bin/gerar_haiku_dentes.py)

## Decisões

| Decisão | Implementação |
|---|---|
| V-1 | Substituição da ação ao mudar de pessoa. Divergência sem nome confirmado reinicia os campos. Trilha `substituida`. `app/core/intake_operador.py:200` |
| V-2 | Palavra inteira, tolerância de uma letra e prefixo condicionado à inexistência da palavra inteira. `app/core/intake_operador.py:85` |
| V-3 | Testemunhas guardadas na ação, com a data civil de cada frase para preservar o sentido de datas relativas à meia-noite. Estado antigo começa com a frase corrente. `app/core/intake_operador.py:218` |
| V-4 | Data mais recente, intervalo completo, início inequívoco, âncora separada e quantidade derivada do intervalo. `app/core/intake_operador.py:33`, `app/core/intake_operador.py:227`, `app/core/intake_operador.py:253` |
| V-5 | Revalidação dos nomes em dúvida antes da chamada à mensageria. `app/core/intake_operador.py:293` |
| V-6 | Escolha da ação pelo modelo preservada. `app/core/intake_operador.py:174` |
| V-7 | CPF por referência numerada, telefone mascarado, resolução local e exibição dos três últimos dígitos do CPF. `app/core/intake_operador.py:109`, `app/core/intake_operador.py:124`, `app/core/intake_operador.py:335` |
| V-8 | Achados conservados após exceção ou segunda resposta torta. `app/core/intake_operador.py:313`, `app/core/intake_operador.py:352` |
| V-9 | Consumo persistente da proposta com `select_for_update`, antes da chamada ao escritor. `app/core/views_ia.py:918` |
| V-10 | Seis degraus, coluna por classe e nota do D5. `bin/gerar_haiku_dentes.py:157`, `bin/gerar_haiku_dentes.py:164`, `bin/gerar_haiku_dentes.py:222` |
| V-11 | `hj`, `agora`, domingo passado e identificação da escala pelos horários escritos. `app/core/intake_operador.py:21`, `app/core/intake_operador.py:28`, `app/core/intake_operador.py:236` |
| V-12 | Horários da linha de busca conferidos contra a frase do administrador. `app/core/intake_operador.py:128` |

## Testes reunidos [nao verificado]

Todos os destinos abaixo estão em `app/core/tests/test_ia_operador.py`.

| Casos anteriores | Destino e asserções preservadas |
|---|---|
| Sem sim e página antiga | `:82` — ausência de gravação antes do sim, botão antigo, identidade e aplicação. |
| Pessoa diferente, referência inventada, data inventada e `<UNKNOWN>` | `:103` — tabela dos campos que devem ficar faltando. |
| Prazo com achado e falhas da mensageria | `:155` — achado preservado, uma pergunta e quantidade de chamadas. |
| Endpoint inexistente e formato torto persistente | `:173` — recuo, endpoint, chamadas e ausência da pergunta no log. |
| Direitos de busca, ação e blocos em aberto | `:198` — consultas impedidas, recusa e serviços autorizados. |
| Homônimos, desligados, erro de letra, sobrenome vizinho, nome inteiro e escolha por referência | `:251` — pessoa selecionada, ambiguidade, ausência de proposta e identificação do desligado. |
| Completar ação aberta | `:291` — ação em curso e colaborador da prévia, acrescidos dos dois casos de substituição. |
| Horário exato, horário alterado pelo modelo e termo inventado | `:349` — busca vazia, escala faltando e linha sem termo indevido. |
| Expiração e cancelamento da memória | `:367` — escala esquecida e cancelamento sem modelo. |
| Férias de Caio, sobrenome Dias e dias vendidos | `:439` — pessoa, prévia, período padrão e argumentos do juiz. O caso das datas soltas agora exige completar o início. |
| Resposta do colaborador como dado e consulta em aberto | `:463` — ausência do texto da ordem nos resultados e resposta em frases. |
| Datas relativas e de fim de ano | `:478` — mesmas datas esperadas, agrupadas em `subTest`, com os casos novos. |

## Defeitos a plantar

Os REDs abaixo são os esperados pelos testes escritos. Execução [nao verificado]. [nao verificado]

| Regra | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `app/core/intake_operador.py:203` — retirar `and not mudou` de `mesma`. | `:291` — pessoa anterior reaproveitada. |
| V-2 | `app/core/intake_operador.py:85` — voltar a `if not all(any(t in n for n in nome) for t in termos):`. | `:251` — Ana confundida com Mariana. |
| V-3 | `app/core/intake_operador.py:226` — trocar a leitura por `[datas(t, a, hoje, campos=True) for t in memoria['textos']]`. | `:439` — data da consulta aceita nas férias. |
| V-3 | `app/core/intake_operador.py:226` — trocar `dt.date.fromisoformat(dia)` por `hoje`. | `:317` — data relativa muda à meia-noite. |
| V-4 | `app/core/intake_operador.py:227` — trocar `reversed(leituras)` por `leituras`. | `:317` — correção da data ignorada. |
| V-4 | `app/core/intake_operador.py:59` — trocar `if grupos == 1 and extremos <= 2` por `if ds`. | `:327` — início aceito com duas datas soltas. |
| V-4 | `app/core/intake_operador.py:51` — trocar `if dia and ancora:` por `if False:`. | `:327` — âncora confundida com início. |
| V-4 | `app/core/intake_operador.py:35` — trocar `(?:a\|ao\|ate)` por `(?:a\|ate)`. | `:478` — intervalo incompleto. |
| V-4 | `app/core/intake_operador.py:22` — retirar a normalização de `entre os dias`. | `:478` — intervalo incompleto. |
| V-4 | `app/core/intake_operador.py:253` — acrescentar `k == 'dias_corridos' and` à condição de `intervalo`. | `:439` — juiz recebe o padrão de férias em vez de seis dias. |
| V-5 | `app/core/intake_operador.py:297` — trocar `[n for n in ambig if n in nomes]` por `ambig`. | `:282` — nome invisível reaparece. |
| V-7 | `app/core/intake_operador.py:115` — trocar o retorno de `re.sub` por `return texto`. | `:413` — CPF e telefone expostos no corpo. |
| V-7 | `app/core/intake_operador.py:335` — trocar a resolução de `termo` por `termo=e['termo']`. | `:413` — CPF numerado deixa de achar a pessoa. |
| V-7 | `app/core/intake_operador.py:124` — retirar o mascaramento de `termo`. | `:413` — CPF exposto na linha de busca. |
| V-8 | `app/core/intake_operador.py:313` — trocar o retorno parcial por `return None`. | `:155` — achado perdido na exceção. |
| V-8 | `app/core/intake_operador.py:319` — trocar `break` por `return None`. | `:155` — achado perdido na segunda resposta torta. |
| V-9 | `app/core/views_ia.py:925` — retirar `request.session.save()`. | `:426` — proposta continua no banco ao entrar no escritor. |
| V-9 | `app/core/views_ia.py:919` — retirar `.select_for_update()`. | `:426` — contagem das travas deixa de ser dois. |
| V-10 | `bin/gerar_haiku_dentes.py:162` — retirar a definição do D5 e regenerar o documento. | `:503` — definição ausente. |
| V-11 | `app/core/intake_operador.py:21` — trocar `hoje\|hj\|agora\|amanha` por `hoje\|amanha`. | `:478` — datas relativas ausentes. |
| V-11 | `app/core/intake_operador.py:28` — retirar a condição de passado de `declarar_folga`. | `:117`, `:478` — domingo errado. |
| V-11 | `app/core/intake_operador.py:236` — retirar o bloco de identificação somente pelos horários. | `:349` — escala faltando. |
| V-12 | `app/core/intake_operador.py:129` — voltar a `entra, sai = entrada.get('entra'), entrada.get('sai')`. | `:349` — horário inventado na linha. |

LEI-AKITA: origem=app/core/intake_operador.py:174, testemunha=app/core/intake_operador.py:223, RED=app/core/tests/test_ia_operador.py:291, quem-mais-le=app/core/views_ia.py:448 e app/core/intake_conversa.py:34, juízes novos=0, padrão=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 30/12 05:24 · sessao c18c87977d3c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/chamados/painel_gestao.html:400

As quatro curas estão na cópia. O teto foi respeitado. A certificação permanece com a sessão. [nao verificado]

## Numstat contra `e5ee05243`

| Categoria | Entradas | Saídas | Teto |
|---|---:|---:|---:|
| Produto | 348 | 443 | 350 |
| Teste | 450 | 33 | 450 | [nao verificado]

Contagem conferida pelo `git diff --numstat`, classificando os caminhos `/tests/` como testes. O `git diff --check` passou. [nao verificado]

## Curas

- **C-1** — Pedido de correção identificado como sistema, inclusive na leitura das notas antigas. `app/chamados/models.py:2839` e `app/chamados/services/painel.py:513`
- **C-2** — Devolver disponível também após vencer o arquivamento. `app/chamados/views_arquivar.py:202`
- **C-3** — Troca de modo preserva os filtros e retira os parâmetros de abertura. `app/templates/chamados/painel_gestao.html:400` e `:447`
- **C-4** — A identidade do carregamento protege a conversa atual. A falha atual escreve a mensagem no corpo. `app/templates/chamados/painel_gestao.html:500`, `:507` e `:527`

## Linhas devolvidas ao teto

**Produto — quatro linhas**

- Imports de `FollowupChamado` unificados. `app/chamados/services/painel.py:17`
- Total calculado na entrada do contexto. `app/chamados/services/painel.py:529`
- Comentário de desempate retirado, ordenação preservada. `app/chamados/services/painel.py:500`
- Estilo anterior de Ficha completa restaurado. `app/templates/chamados/painel_gestao.html:281`

**Teste — treze linhas previstas em x_2** [nao verificado]

| Redução | Linhas | Asserções preservadas |
|---|---:|---|
| Comentário e três docstrings | 4 | `test_selo_painel_oferece_cobrar.py:293`, `test_contract_origem_do_catalogo.py:91`, `test_ui45_a_gaveta_nao_engole_a_acao.py:204`, `test_ui_fatia2_taxonomia.py:113` |
| GET e status reunidos, print retirado | 2 | `test_central_rapida.py:102-106` |
| Total e pessoas reunidos | 1 | `test_central_rapida.py:145` |
| Fala ausente e aviso por ler reunidos | 1 | `test_central_rapida.py:171` |
| JSON, incorporação de R8 em R7 e ambos os status 404 | 4 | `test_central_rapida.py:187-191` |
| Chamada direta na asserção do payload | 1 | `test_central_rapida.py:198` |

**Dezessete linhas adicionais da própria peça**, necessárias para manter o ensaio anterior e acrescentar o percurso real da troca de modo.

- Oito separadores vazios entre métodos auxiliares. `test_central_rapida.py:32-55`
- Três linhas pela reunião dos seis casos parametrizados. `test_central_rapida.py:75-84`
- Cinco linhas pela reunião dos GETs com suas verificações de pílulas. `test_central_rapida.py:125`, `:132`, `:136`, `:144`, `:216`
- Uma linha pela reunião do GET do modal com o status esperado. `test_central_rapida.py:135`

Todas as referências de teste acima ficam em `app/chamados/tests/`. [nao verificado]

## Mutantes a plantar

Cada queda abaixo é esperada pela leitura do código. Execução [nao verificado].

| Decisão e sítio | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| C-1 `models.py:2839` | Retirar `, origem_mensagem_dp='sistema'` | `test_b8_smoke_reabertura.py:58` |
| C-1 `services/painel.py:513` | Retirar `\| Q(conteudo__startswith='[Solicitacao de correcao - ')` | `test_central_rapida.py:170` |
| C-2 `views_arquivar.py:202` | Acrescentar `and ch.silenciado_ate > agora` à primeira condição | `test_central_rapida.py:74` e navegador de 375 px em `test_smoke_central_limpa.py:87` |
| C-3 `painel_gestao.html:400` | Retirar `p.set('so_filtro', '1');` | `test_smoke_central_limpa.py:138` |
| C-3 `painel_gestao.html:401` | Voltar a `p.delete('pagina');` | `test_smoke_central_limpa.py:138` |
| C-3 `painel_gestao.html:447` | Voltar a `if (fio.fioDireto) {` | `test_smoke_central_limpa.py:139` |
| C-4 `painel_gestao.html:507` | Retirar `\|\| abertura !== document.getElementById('fio-conteudo').firstElementChild` | `test_smoke_central_limpa.py:155` |
| C-4 `painel_gestao.html:527` | Retirar `&& abertura === document.getElementById('fio-conteudo').firstElementChild` | `test_smoke_central_limpa.py:155` |
| C-4 `painel_gestao.html:527` | Trocar a atribuição de `textContent` por `avisoDestino.hidden = false` | `test_smoke_central_limpa.py:158` |

A prova de preservação de `colab_id` sozinho e de destino explícito com `so_filtro=1` fica em `app/chamados/tests/test_smoke_central_limpa.py:150` e `:160`. O caso de origem confere também `lido_dp_em=None` em `:147`.

**Pendência:** RED anterior à cura, mutantes, suíte e verificação final pelo opus. Conforme solicitado, a sessão executará essas provas. [nao verificado] [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:11 · sessao da6f0483531e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe não | seguram 5 | entram 9 de produto e 18 de teste, cabem sim | proximo: segunda volta dentro do teto | onde: CLAUDE.md:166-172 [nao verificado]

## 1. Comparação das leituras

Quatro achados continuam bloqueios anteriores. O quinto achado funcional é novo.

| x_2 | x_3 | Resultado |
|---|---|---|
| B2: “nota escrita pelo sistema” | “Sobrou outro escritor” | Mesma classe. `app/chamados/models.py:2839` |
| B5: “Devolver pode anunciar sucesso sem devolver” | “Chamado vivo guardado perde a possibilidade de voltar” | Mesma entrega incompleta. `app/chamados/views_arquivar.py:202` |
| B6: “Perda do filtro por pessoa” | “Trocar de modo pode marcar mensagem como lida” | Regressão da cura. `app/templates/chamados/painel_gestao.html:397` |
| B9: “Pronto ainda não demonstrado integralmente” | “Pronto parcialmente demonstrado” | Mesma classe. `CLAUDE.md:168` |
| Sem correspondente direto | “Aviso falso na conversa” | Defeito novo. `app/templates/chamados/painel_gestao.html:525` |

## 2. Os cinco achados e suas curas mínimas

**1 — Nota automática. SEGURA pelo item 3c do aval e pelo PRINCIPIO.** A porta web (`app/chamados/urls.py:22`, `app/chamados/views.py:1514`) ou API (`app/api/urls.py:94`, `app/api/views.py:2694`) chama `reabrir_por_colab`, que grava a nota automática (`app/chamados/models.py:2839`). O novo seletor a apresenta como fala humana (`app/chamados/services/painel.py:510-519`). O escritor preexistia. A apresentação incorreta nasceu na peça, conforme x_5.

Cura de **2 linhas de produto**.

- Em `app/chamados/models.py:2839`, acrescentar `origem_mensagem_dp='sistema'` à chamada existente.
- Em `app/chamados/services/painel.py:517`, substituir pela linha `Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__startswith='[Solicitacao de correcao - '))`.

**2 — Arquivamento vencido. SEGURA pela entrega obrigatória 3e.** A porta de arquivar continua registrada (`app/chamados/urls.py:41`), grava o silêncio (`app/chamados/views_arquivar.py:41-46`) por 30 dias (`app/chamados/catalogo/motor.py:84`). Vencido o prazo, o juiz classifica como Histórico (`app/chamados/services/verbos.py:48-51`). A busca encontra o chamado, mas não oferece Devolver (`app/chamados/views_arquivar.py:184-203`). A porta de devolução aceita o silêncio vencido (`app/chamados/views_arquivar.py:89-98`).

O caminho anterior já retirava esses chamados da fila. A condição defeituosa do novo botão nasceu na peça, conforme x_5. O cron citado em x_3 está desativado (`app/config/crons.py:1592`). Quantidade efetivamente afetada em produção [nao verificado].

Cura de **1 linha de produto**, em `app/chamados/views_arquivar.py:202`.

`ch.pode_devolver = bool((ch.status_local in VIVOS and ch.silenciado_ate)`

**3 — Leitura involuntária. SEGURA por regressão que grava estado de leitura.** Clique na detalhada (`app/templates/chamados/partials/_lista_chamados.html:44`), filtro preenchido (`app/templates/chamados/painel_gestao.html:637-644`), fechamento da conversa e troca de modo (`:397-403`). O `colab_id` vira ordem de abertura (`app/chamados/templatetags/chamados_tags.py:26-32`), chegando à gravação de leitura (`app/chamados/views.py:1029-1040`). O lado menos de x_5 não transportava o filtro do formulário na troca.

Cura de **3 linhas de produto**, em `app/templates/chamados/painel_gestao.html:397-446`.

```javascript
p.set('so_filtro', '1');
['pagina', '_abrir_volta', 'chamado_id', 'pergunta_id', 'foco'].forEach(k => p.delete(k));
if (fio.fioDireto && (!urlParams.has('so_filtro') || fioVolta || chamadoFromUrl || perguntaFromUrl || urlParams.get('foco'))) {
```

A última linha substitui a condição atual. Preserva os endereços explícitos que usam somente `colab_id`, existentes em `app/escala/services/cadastro_realidade.py:15`.

**4 — Aviso falso. SEGURA por regressão da peça.** Abrir A, abrir B e receber a falha atrasada de A acende o aviso sobre B (`app/templates/chamados/painel_gestao.html:497-525`). A porta é `app/chamados/urls.py:53`. No lado menos de x_5, esse tratamento de falha não existia.

Cura de **3 linhas de produto**, usando o elemento de carregamento como identidade de cada abertura, inclusive duas aberturas da mesma pessoa (`app/templates/chamados/painel_gestao.html:498-525`).

```javascript
var abertura = document.getElementById('fio-conteudo').firstElementChild;
if (_fioAberto !== id || abertura !== document.getElementById('fio-conteudo').firstElementChild) return;
}).catch(function(){ if (_fioAberto === id && abertura === document.getElementById('fio-conteudo').firstElementChild) document.getElementById('fio-conteudo').textContent = 'Não foi possível carregar a conversa.'; });
```

**5 — Prova. SEGURA pelo Pronto.** É entrega obrigatória, sem alteração de produto. `CLAUDE.md:168`, `app/chamados/tests/test_central_rapida.py:96-118`. Os quatro caminhos funcionais acima são alcançáveis pelas portas do código. Ocorrências reais em produção [nao verificado].

## 3. Censo da fala humana

**Encontrei 10 escritores de texto montado pelo sistema em nome do colaborador.** Quatro registram exclusivamente o ato realizado.

- Agenda e escala respondidas, já corrigidos. `app/chamados/services/acoes_chamado.py:159`, `:204`
- Comprovante anexado, já corrigido. `app/api/views.py:3150`
- Pedido de correção, ainda sem origem. `app/chamados/models.py:2839`

Seis montam texto contendo informações fornecidas ou escolhidas pela pessoa.

- Regularização de retorno, com horário e motivos. `app/ponto/services/regularizacao.py:137-139`
- Autorização, com motivo escrito pela pessoa. `app/ponto/services/triagem_batida.py:328`, `:371`
- Resposta de pergunta, contendo pergunta e resposta. `app/chamados/services/disputa_emissao.py:1820-1828`
- Declarações de não trabalho e horário. `app/chamados/services/declaracao_texto.py:224`, `:464-466`
- Resposta tardia, contendo os dados enviados. `app/chamados/services/resposta_tardia.py:18-27`, `:52-54`

Há ainda cinco escritores de conteúdo livre da pessoa (`app/api/views.py:994`, `:2149`, `app/chamados/views.py:1268`, `app/colaboradores/views.py:2350`, `app/chamados/services/acoes_chamado.py:354-355`).

A porta de origem é única (`app/chamados/services/nota.py:75-94`). Os quatro avisos automáticos devem declarar `sistema`. As respostas formatadas carregam informação humana que precisa ser preservada. A exclusão indiscriminada delas eliminaria respostas da apresentação.

O legado precisa da mesma cura de leitura. O prefixo resolve as notas antigas de correção sem regravar o banco. A distinção perfeita de uma fala antiga idêntica ao texto automático permanece [nao verificado], conforme a ressalva admitida em x_4.

## 4. Onde cabe

Contagem pelas linhas adicionadas em x_5 e x_6.

| Operação | Produto | Teste | [nao verificado]
|---|---:|---:|
| Já gasto | 350 | 450 |
| Entram na cura | 9 | 18 |
| Saem por substituição de linhas da própria peça | −5 | −5 |
| Reduções adicionais abaixo | −4 | −13 |
| **Total final proposto** | **350** | **450** |

**Produto — devolver quatro linhas ao teto.**

- Unificar os dois imports locais de `FollowupChamado` no import existente, 2 → 1. `app/chamados/services/painel.py:17`, `:238`, `:507`
- Calcular `sum(g['n'] for g in lista)` diretamente na entrada `total` do contexto, 2 → 1. `app/chamados/services/painel.py:499`, `:533`
- Retirar o comentário redundante sobre desempate, 1 → 0. `app/chamados/services/painel.py:502`
- Restaurar o estilo anterior do botão Ficha completa, alteração cosmética fora do aval, 1 → 0 no diff. `app/templates/chamados/painel_gestao.html:281`

**Teste — devolver treze linhas ao teto, preservando as verificações.** [nao verificado]

- Tirar comentário redundante, encurtar docstring e retirar outra docstring repetida pelas asserções, economizando uma linha em cada. `app/chamados/tests/test_selo_painel_oferece_cobrar.py:293`, `app/chamados/tests/test_contract_origem_do_catalogo.py:87`, `app/chamados/tests/test_ui45_a_gaveta_nao_engole_a_acao.py:203`
- Restaurar a docstring anterior, ainda verdadeira, 1 → 0 no diff. `app/chamados/tests/test_ui_fatia2_taxonomia.py:79`
- Retirar o `print` de consultas, mantendo todos os limites e comparações, 1 → 0. Juntar GET e conferência do status, 2 → 1. `app/chamados/tests/test_central_rapida.py:111-118`
- Juntar asserções de total e pessoas, e de ausência de fala com aviso por ler, cada par 2 → 1. `app/chamados/tests/test_central_rapida.py:162-163`, `:188-189`
- Incorporar R8 ao final de R7, mantendo a troca de usuário e ambas as recusas, 2 → 0 nas linhas separadoras. Juntar os dois status, 2 → 1. Juntar GET e conferência do JSON, 2 → 1. `app/chamados/tests/test_central_rapida.py:199-213`
- Passar a chamada de `montar_contexto_painel` diretamente à asserção de payload, 2 → 1. `app/chamados/tests/test_central_rapida.py:217-224`

**RED da segunda volta — orçamento de 18 entradas de teste.** [nao verificado]

- Nota de correção real com origem `sistema` e nota antiga excluída da fala, 2 linhas. `app/chamados/tests/test_b8_smoke_reabertura.py:57`, `app/chamados/tests/test_central_rapida.py:184`
- Usar arquivo vencido no cenário de 375 px, ajustar a contagem esperada e transportar essa condição ao navegador, 3 substituições. `app/chamados/tests/test_smoke_central_limpa.py:64`, `:101`, `:103`
- Estender a detalhada com fechamento, troca para Resumo, conferência do filtro e da conversa fechada após recarregar. Ajustar a seleção dos pedidos anteriores à troca, 4 linhas. `app/chamados/tests/test_smoke_central_limpa.py:112-133`
- Estender o ensaio de resposta atrasada com duas aberturas da mesma pessoa, rejeição da primeira e falha da abertura atual, conferindo a mensagem correta, 9 linhas. `app/chamados/tests/test_smoke_central_limpa.py:145-149`

O orçamento é uma proposta de composição do diff. Sua contagem final e a execução das provas permanecem [nao verificado].

## 5. Pronto e decisão

Além dos três tempos pendentes, falta conferir o conteúdo das oito fotos e demonstrar no navegador os números corretos, as 25 primeiras pessoas e a última fala no cenário de 6.000 chamados. x_7 relata a execução, enquanto os testes da cópia demonstram separadamente esses aspectos (`app/chamados/tests/test_central_rapida.py:96-118`, `app/chamados/tests/test_smoke_central_limpa.py:64-106`). A conferência integral [nao verificado]. Os registros do RED anterior à cura também permanecem [nao verificado].

**Decisão: continuar na segunda volta, com as quatro curas, as reduções enumeradas e a conclusão da prova.** Saldo projetado necessário ao Ronald de **0 linhas de produto e 0 de teste**. O laço cabe no aval se o diff final confirmar essa conta. `CLAUDE.md:277-281`. Se não a confirmar, encerra-se a volta dentro da regra do teto. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:10 · sessao 4077040f0c85 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e verificar o diff | onde: app/templates/core/partials/_supervisores_script.html:54

Construção entregue na cópia, dentro dos dois tetos. Execução dos testes, mutantes e suíte [nao verificado]. [nao verificado]

## Teto da volta

`git diff --numstat d4197df1683ce4ba685522df5c8cd594d4e8571a`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `painel_campo.html` | 1 | 1 |
| `_supervisor_gaveta.html` | 2 | 2 |
| `_supervisores_linha.html` | 2 | 2 |
| `_supervisores_quadros.html` | 3 | 3 |
| `_supervisores_script.html` | 40 | 21 |
| **Produto — teto 48** | **48** | **29** |
| `test_painel_campo_postos.py` | 2 | 2 |
| `test_smoke_supervisao_campo.py` | 25 | 9 |
| `test_supervisao_campo.py` | 1 | 1 |
| **Teste — teto 28** | **28** | **12** | [nao verificado]

## Bloqueios

- **B1 — V-1 e V-2.** A gaveta recebe os contadores da página, com singular e plural. A chegada tardia usa a identidade da abertura e a série de atividade. Passar acompanha a carga. `_supervisores_script.html:54,540,564,698`; `_supervisor_gaveta.html:17`.
- **B2 — V-5 e V-6.** Desfazer fica escondido durante a fila. Os atos da gaveta aguardam sua promessa de conclusão. Habilitar possui marca própria. `_supervisores_script.html:150,342,377,389,601`.
- **B3 — V-3 e V-4.** Raiz renomeada para `painel-campo-quadros`. Passar nasce escondido. A condição de permissão existente permanece em `_supervisores_quadros.html:54`. `painel_campo.html:15`; `_supervisor_gaveta.html:18`.
- **B4 — V-7.** Arrasto recebe tipo próprio com série. Tanto a indicação de destino quanto a soltura conferem essa identidade. `_supervisores_script.html:493,506,508`.

**V-8 coube integralmente.** Situação exibida na linha e Habilitar identificado na busca. `_supervisores_linha.html:5`; `_supervisores_script.html:475`.

## Testes alterados [nao verificado]

Arquivo principal `app/core/tests/test_smoke_supervisao_campo.py`.

| Teste | Prova acrescentada | [nao verificado]
|---|---|
| `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`:1451 | Gaveta inicialmente vazia, três cliques, segundo preso, carga atualizada, Passar aguardando a fila e Desfazer do último ato. |
| `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`:674 | Um + durante Habilitar retido. |
| `test_o_caso_de_origem_arrastando`:663 | Origem retirada pelo redesenho, arrasto de texto recusado e arrasto próprio aceito. |
| `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`:734 | Visibilidade de Passar com zero postos. |
| `test_releitura_troca_o_html_inteiro_antes_de_desenhar`:1205 | Identificador novo e resposta sem a raiz esperada. |

Também ajustados o leitor da raiz em `test_painel_campo_postos.py:36` e a prova do HTML escondido em `test_supervisao_campo.py:570`.

## Defeitos a plantar

Todos aguardam certificação pelo Code [nao verificado].

| Decisão | Arquivo e trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `_supervisores_script.html:54` — apagar a chamada `cargaGaveta(local, ...)` | Gravação com releitura mais nova, carga durante a fila. |
| V-2 | `_supervisor_gaveta.html:17` — `{% if pode_editar %}` → `{% if carga.postos and pode_editar %}` | Gravação com fila e `test_excluir_quem_so_tem_posto_ou_so_tem_conta`. |
| V-3 | `painel_campo.html:15`, `_supervisores_quadros.html:7`, `_supervisores_script.html:5` — `painel-campo-quadros` → `painel-campo-conteudo` | Releitura do HTML inteiro, guarda da raiz antiga. |
| V-3 | `_supervisor_gaveta.html:18` — `<section class="hx-card" hidden>` → `<section class="hx-card">` | `test_excluir_quem_so_tem_posto_ou_so_tem_conta`. |
| V-4 | `_supervisores_quadros.html:54` — retirar o `{% if pode_editar %}` que envolve Vincular | `test_destinatario_so_aparece_se_pode_receber_e_tirar_independe_de_dar`:700, pela prova de leitura sem edição. |
| V-5 | `_supervisores_script.html:150` — `desfazer.hidden = !ato \|\| (area === aviso && fila.length > 0);` → `desfazer.hidden = !ato;` | Gravação com fila, Desfazer indevidamente visível. |
| V-5 | `_supervisores_script.html:601` — `if (fila.length) await fimFila;` → `if (fila.length) return;` | Gravação com fila, Passar perdido. |
| V-6 | `_supervisores_script.html:389` — `habilitando = true;` → `habilitando = gravando = true;` | Caso de origem inteiro, + durante Habilitar. |
| V-7 | `_supervisores_script.html:493` — retirar `!transporte?.types.includes(arrastado.tipo) \|\|` | Caso de origem arrastando, conteúdo externo aceito. |

## Limpeza V-9

Eliminados após busca por leitores:

- `[data-supervisor-gaveta] summary` e `[data-supervisor-gaveta] [data-posto]` — `_supervisores_quadros.html:16`.
- `data-barra-carga` — `_supervisores_linha.html:8`.

`data-total-postos` possui leitor em `test_smoke_supervisao_campo.py:900` e foi preservado.

**PERGUNTAS DE LEI: 0**

## 30/12 05:09 · sessao 3c1f0ee58106 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 9 | entram 161 de produto e 88 de teste, cabem sim | proximo: redesenhar autoria e hora | onde: CLAUDE.md:167-179 [nao verificado]

A contagem é um orçamento de construção, dentro do saldo informado de 183/88. A contagem do futuro diff e sua aprovação nos testes são [nao verificado]. [nao verificado]

## 1. Mesma classe

**Sim.** A primeira leitura já identificava a classe de autoria incerta: “novo toque em aba cuja sessão mudou” (x_3, B2). A segunda encontra “autoria na casca neutra” (x_4, B4). Ambas chegam à possibilidade de atribuir um toque à pessoa errada. `app/static/pwa.js:93-136`.

A incompatibilidade durante a publicação também aparece nas duas leituras, respectivamente em B1 e B9. São manifestações diferentes da mesma classe de defeito. `bin/deploy.sh:242-305`.

## 2. Julgamento dos nove pontos

**B4 — Autoria na casca neutra — SEGURA.**

- Caminho: navegação sem rede → SW entrega a casca → recupera última identidade → outra pessoa toca → fila guarda identidade anterior → titular reconecta → API aceita a identidade correspondente à sessão. `app/static/sw.js:50-54`, `app/static/sem-rede.html:103-115`, `app/static/pwa.js:93-136,189-210`, `app/api/views_core.py:398-402`.
- Nasceu na peça. O lado menos do SW não entregava essa casca. Mistura silenciosa de autoria. `CLAUDE.md:124-126,167-169`.
- Mínimo: usar `Promise.resolve(null)` para `identidadeDaTela` na casca neutra, mostrar sempre `el('tela-batida').hidden = false;` e retirar `if (!identidade) return;`. **2 linhas entram**, mais aviso e apresentação da pendência ao DP. `app/static/pwa.js:93`, `app/static/sem-rede.html:103-105`.

**B5 — Hora e repetição — SEGURA.**

- Caminho: `/ponto/bater-v2/` → toque → relógio bruto no POST → autoridade da hora aceita atraso de até 48h → gravação → eventual 500 → fila reenvia → autoridade pode escolher outro instante. `app/ponto/urls.py:13`, `app/templates/ponto/bater_ponto_v2.html:374-405`, `app/api/hora_do_aparelho.py:124-153`, `app/api/views_core.py:517-546,668`.
- A hora bruta da fila era anterior. Mandá-la também online e recuperar o 500 posterior à escrita são novidades da peça. Uma segunda marca pode nascer fora da janela de deduplicação. `app/ponto/registro_batida.py:188-205`.
- Mínimo parcial: retirar `fd.set('timestamp_dispositivo', new Date(instante).toISOString());` e enviar pela fila o instante corrigido já guardado em `b.timestamp`. **1 substituição**, insuficiente para fechar a repetição. A solução completa está na seção 3.

**B6 — Recarga destrutiva — SEGURA.**

- Caminho: botão inicia `_enviando` → espera câmera/GPS/HTTP/IndexedDB → `controllerchange`, `pageshow` ou retorno após cinco minutos → recarga online. `app/templates/ponto/bater_ponto_v2.html:330-409`, `app/static/pwa.js:39-49,498`.
- A recarga já existia. A peça acrescenta operações durante as quais ela pode destruir o toque, inclusive a recuperação do 500. Defeito no caminho da entrega obrigatória. `CLAUDE.md:169`.
- Mínimo: expor `window.batidaEmCurso = () => _enviando;`, acrescentar `!window.batidaEmCurso?.()` nas duas recargas comuns e `!_enviando` nas duas da v2, liberando o estado após confirmação. **7 linhas entram.** `app/static/pwa.js:45-49,498`, `app/templates/ponto/bater_ponto_v2.html:366-409`.

**B7 — Reconexão antes de guardar — SEGURA.**

- Caminho: evento `online` sincroniza a fila vazia → termina a gravação → atualiza somente o indicador. Um 500 online também entra nesse caminho. `app/static/pwa.js:124-149,383-395`.
- A corrida era anterior. O 500 online enfileirado é novo. A entrega automática contratada continua incompleta. `app/docs/BACKLOG.md:2835`.
- Mínimo: após gravar, `if (navigator.onLine) tentarSync();`, reutilizando a sincronização também num intervalo controlado, com uma tentativa automática por vez. **8 linhas de orçamento.** `app/static/pwa.js:149,179-223,383`.

**B8 — Desfecho inconclusivo — SEGURA.**

- Caminho: aba antiga → sessão diferente → POST recebe 409 → toast e retorno. No 200 desconhecido, `v2RespostaDoServidor` também encerra o toque. `app/templates/ponto/bater_ponto_v2.html:172-183,388-405`, `app/api/views_core.py:398-402`.
- O 409 de autoria nasceu nesta peça. O encerramento diante de 200 desconhecido já existia.
- Mínimo: `if (r.status === 409) throw new Error('Autoria incerta');` e substituir o aviso final de `v2RespostaDoServidor` por `throw new Error('Sem confirmação');`. **2 linhas entram**, conduzindo à fila existente. `app/templates/ponto/bater_ponto_v2.html:183,396-405`.

**B9 — Publicação incompatível — SEGURA.**

- Caminho: `collectstatic` publica SW novo → processo anterior lê arquivo → substitui somente `__BUILD_ID__` → marcador `__TELA_SEM_REDE__` chega sem definição. `bin/deploy.sh:242-275`, `app/static/sw.js:2`, `app/core/views.py:589-591`.
- A janela de publicação era anterior. A incompatibilidade do marcador e a dependência da identidade são novas.
- Mínimo: **0 linhas**, mediante publicação em duas etapas, detalhada na seção 5.

**B10 — Gestão criando banco — SEGURA.**

- Caminho: conta sem `is_staff` com permissão administrativa → `/ponto/turnos-abertos/` → `tem_acao` autoriza → base marca como colaborador → PWA abre banco. A configuração de privilégios existe no admin. `app/core/admin.py:160-210`, `app/ponto/urls.py:16`, `app/ponto/views.py:382-384`, `app/colaboradores/mixins.py:348-360`, `app/templates/base.html:16`, `app/static/pwa.js:94-97,391-395`.
- O indicador incorreto era anterior. A garantia V-8, introduzida pela volta, depende dele. Quantidade de contas afetadas [nao verificado].
- Mínimo: bloco `{% block pwa_colaborador %}{% endblock %}` nas bases, preenchido pelas páginas efetivamente destinadas ao colaborador. Usar esse marcador na criação e sincronização e gravar `null` ao limpar a identidade. **8 linhas de orçamento.**

**B11 — Órfão — SEGURA.**

- O lado menos chamava `obterGap()` na gravação. O novo lê diretamente `ntp_gap`. Restaram somente a função, `JulianiPWA.agora` e a exportação. `app/static/pwa.js:117-130,369-380`.
- Nasceu na peça. A retirada é obrigatória pelo PRINCIPIO. `CLAUDE.md:172`.
- Mínimo: **0 linhas entram**, saem 11 linhas de código dessa cadeia. A medição do gap permanece em `calcularESalvarGap`. `app/static/pwa.js:99-115`.

**B12 — Teste quebrado e prova — SEGURA.** [nao verificado]

- O caminho é de teste. `funcao()` executa a função extraída no ambiente fornecido, que perdeu `aberta_do_container`. A função executada continua chamando esse nome. `app/chamados/tests/e4_apoio.py:8-20`, `app/chamados/services/fio.py:662`, `app/folha/tests/test_os6_botao_do_dia_c5.py:113-132`.
- Regressão introduzida pelo lado mais do patch.
- Mínimo: restaurar `for nome in ('aberta_do_container', 'disputa_do_cabecalho_no_fio', 'disputa_fechada_da_reabertura_admin'):`. **1 linha de teste entra.** Suíte integral, RED cronológico e iPhone físico [nao verificado]. São entregas obrigatórias. `CLAUDE.md:174-177`. [nao verificado]

## 3. A hora

**Antes, na v2 online, a autoridade era o servidor.** O formulário e o POST não enviavam `timestamp_dispositivo` no lado menos do patch. A API usa `timezone.now()` e, sem timestamp informado, conserva `agora`. `app/templates/ponto/bater_ponto_v2.html:386-395` (lado menos), `app/api/views_core.py:507-519`, `app/api/hora_do_aparelho.py:132-139`.

**Nesta peça, o aparelho passou a fornecer a hora online**, quando seu instante está na janela aceita pelo servidor. `app/templates/ponto/bater_ponto_v2.html:387`, `app/api/hora_do_aparelho.py:141-153`.

É possível preservar a autoridade anterior e usar a hora corrigida somente na fila. A página já mede o gap e guarda `tsCorrigido`. `app/static/pwa.js:99-115,129-137`.

O problema é a perda da resposta depois da escrita. Com somente a hora como chave, a primeira gravação usa a chegada e a segunda pode usar o toque corrigido. A unicidade atual é sobre colaborador e instante. `app/ponto/models.py:111`.

Para garantir a repetição, o desenho precisa conservar um identificador do toque e seu desfecho durável. A proposta é reintroduzir `codigo_toque`, agora com consumidor, e reutilizar o recibo do primeiro processamento nas duas portas, inclusive para `ja_registrada` e `ignorada_intervalo`. A atomicidade dessa proposta com a porta existente é [nao verificado]. `app/api/views_core.py:668-700`, `app/ponto/registro_batida.py:231-247`.

## 4. Celular dividido

| Saída | Julgamento |
|---|---|
| A. Mostrar nome e pedir confirmação | Identidade declarada pela pessoa, sujeita a confirmação errada. Garantia de autoria [nao verificado]. |
| B. Guardar sem dono | Permite o toque e impede atribuição automática. Reaproveita identidade nula e guarda existente. `app/static/pwa.js:130-145,189` |
| C. Como está | Atribui à última conta conhecida, mesmo sem saber quem tocou. `app/static/pwa.js:93-97,130-136` |

**B é a menor saída compatível com a lei.** A pendência fica no aparelho para identificação pelo DP. A tabela `Batida` exige colaborador, portanto a marca definitiva precisa esperar a identificação. A tela atual do DP também exige uma batida já vinculada. `app/ponto/models.py:26`, `app/ponto/views.py:446-458`, `CLAUDE.md:124-126`.

A apresentação segura dessa pendência ao DP ainda precisa ser construída e provada.

## 5. Subida

Ordem atual do deploy: [nao verificado]

1. Arquivos copiados entram na árvore por bind-mount, enquanto processos antigos continuam com módulos em memória. `bin/deploy.sh:3-7`.
2. `collectstatic` publica os estáticos, seguido da prova de casca e do selo. `bin/deploy.sh:252-283`.
3. Migração, quando aplicável. `bin/deploy.sh:295-297`.
4. HUP simultâneo de `saas_core`, `saas_ui` e `mensageria`, seguido da espera pela saída dos workers antigos. `bin/deploy.sh:338-351`.

**Dois pousos resolvem a janela específica de B9 sem linha adicional.** Primeiro, servidor compatível e metadados de identidade, conservando os estáticos antigos. Segundo, publicação do PWA, SW e casca novos. A convivência entre abas durante essa passagem ainda exige prova. `app/core/views.py:589-591`, `app/templates/base.html:16-21`, `bin/deploy.sh:338-351`.

## 6. Desenho menor — orçamento

- Casca guarda toque sem autoria comprovada. V2 conserva autoria da página e protege o toque em curso. `app/static/sem-rede.html:103-124`, `app/static/pwa.js:124-149`.
- Online usa hora do servidor. Fila conserva hora corrigida. Código estável e recibo durável reconhecem a mesma tentativa nas duas portas. `app/api/views_core.py:517-546`.
- Após gravação local, tentar enviar com rede. Desfecho desconhecido permanece guardado. `app/static/pwa.js:149,213-222`.
- **Produto:** `pwa.js` 32, `sem-rede.html` 6, `bater_ponto_v2.html` 18, `triagem/apto.html` 1, bases e marcadores de página 5.
- **Produto, continuação:** helper de recibo 36, modelo 8, migração 23, duas views API 12, `hora_do_aparelho.py` 8, `registro_batida.py` 12.
- **Teste:** `navegador_sem_rede.py` 5, `test_batida_sem_rede.py` 14, `test_batida_sem_rede_casca.py` 16, `test_batida_sem_rede_desfecho.py` 32, testes SW 8, pergunta 7, câmera 1, forma JS 4, folha 1. [nao verificado]
- **Total estimado: 161/183 e 88/88.** Viabilidade da implementação e suficiência dessa distribuição [nao verificado].
- Saem a cadeia órfã, a atribuição automática na casca, o timestamp bruto no envio online e as expectativas de teste que exigem esses comportamentos. `app/static/pwa.js:93,117-122,369-380`, `app/templates/ponto/bater_ponto_v2.html:387`.

## 7. O que pode subir sozinho

A proteção contra criação concorrente da mesma batida é separável. Se dois envios disputarem a mesma chave, a porta recupera a marca já gravada, evitando o 500 provocado pela colisão. São 14 linhas de produto da peça. `app/ponto/registro_batida.py:185-247`. Seu aval independente depende da prova obrigatória [nao verificado].

## 8. Decisão

**Redesenhar dentro do teto.** Autoria e autoridade da hora precisam ser resolvidas juntas com o reenvio, antes de ativar a casca. O orçamento proposto cabe aritmeticamente, mas ainda não constitui um conserto contado e provado.

O risco potencial de 55 pessoas está registrado. A quantidade de batidas efetivamente perdidas ou atribuídas à pessoa errada é [nao verificado]. `app/docs/BACKLOG.md:2835`.

PERGUNTAS DE LEI: 0

## 30/12 04:58 · sessao 2b5ea0da47e3 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | lista 6 | proximo: corrigir os caminhos de autoria, hora e perda do toque e refazer a prova | onde: app/templates/ponto/bater_ponto_v2.html:387

## Bloqueios

**B4 — FALTA — Autoria na casca neutra.** A tela recupera a última identidade do aparelho, mesmo que a sessão tenha vencido. Em celular dividido, outra pessoa pode abrir essa tela sem rede, guardar uma batida atribuída à conta anterior e vê-la enviada quando o titular voltar. A casca não possui confirmação da identidade de quem está batendo. É um caminho novo, introduzido pela abertura sem rede.  
**Conserto:** estabelecer a autoria do toque na casca neutra e conservar para o DP os toques cuja autoria não puder ser estabelecida. `app/static/pwa.js:93-97,124-136`; `app/static/sem-rede.html:103-115`.

**B5 — FALTA — Hora errada e possibilidade de duplicação.** A v2 passou a mandar o relógio bruto do celular também online. Um relógio atrasado uma hora produz uma batida uma hora atrasada. Se estiver adiantado, o servidor usa a hora da chegada. Após um 500 posterior à escrita, um reenvio suficientemente tardio pode produzir outro timestamp e outra batida, fora da janela de deduplicação.   [nao verificado]
**Conserto:** preservar o instante do toque, aplicar a autoridade da hora e assegurar que a repetição seja reconhecida mesmo quando o relógio do aparelho estiver fora da janela aceita. `app/templates/ponto/bater_ponto_v2.html:374,387,405`; `app/api/hora_do_aparelho.py:124-153`; `app/api/views_core.py:517-546`; `app/ponto/models.py:111`.

**B6 — FALTA — Recarga destrutiva.** Uma atualização do SW pode recarregar a v2 enquanto ela aguarda câmera, GPS, resposta HTTP ou gravação na IndexedDB. `_formSujo` observa eventos de entrada em formulários. O toque no botão não estabelece essa proteção. A recarga ao retornar após cinco minutos também ignora `_enviando`.  
**Conserto:** impedir a recarga durante o toque em andamento e liberá-la após o desfecho seguro. `app/static/pwa.js:39-49,498`; `app/templates/ponto/bater_ponto_v2.html:366-409`.

**B7 — FALTA — Reconexão anterior à gravação.** Na v2, a rede pode voltar enquanto a batida ainda está sendo preparada ou guardada. O evento `online` encontra a fila vazia. A gravação posterior atualiza somente o indicador. O mesmo ocorre com um 500 recebido enquanto o aparelho continua online. A batida pode ficar esperando indefinidamente outra abertura de página ou reconexão.  
**Conserto:** solicitar sincronização após a confirmação da gravação local quando houver rede, com novas tentativas controladas. `app/static/pwa.js:124-149,383-395`.

**B8 — FALTA — Toque descartado diante de resposta inconclusiva ou troca de sessão.** Uma aba de A, com a sessão já trocada para B, recebe 409 na tentativa online. A v2 mostra o erro e encerra o toque sem conservá-lo. Um HTTP 200 com desfecho desconhecido também encerra a tentativa sem fila.  
**Conserto:** guardar o toque para resolução segura nesses caminhos, preservando sua autoria e seu instante. `app/api/views_core.py:398-402`; `app/templates/ponto/bater_ponto_v2.html:172-183,397-405`.

**B9 — FALTA — Janela de publicação incompatível.** Entre a publicação dos estáticos e a recarga dos processos, o servidor antigo pode entregar o SW novo com `__TELA_SEM_REDE__` ainda por substituir. O JS novo também pode receber documento produzido pelo contexto antigo, sem identidade. A batida offline ficará sem dono, embora a pessoa esteja autenticada.  
**Conserto:** estabelecer uma etapa de compatibilidade anterior à ativação dos estáticos novos e provar a passagem entre versões. `app/static/sw.js:2`; `app/core/views.py:547-591`; `app/static/pwa.js:5,93-97,124-136`; `bin/deploy.sh:242-275,302-305`; comportamento anterior descrito em x_3 [nao verificado independentemente].

**B10 — DIFERE — V-8 usa o indicador errado para distinguir gestão de colaborador.** As cascas classificam como colaborador todo usuário sem `is_staff`. A autorização das páginas de gestão usa `tem_acao`, que pode conceder acesso independentemente desse atributo. A gestão assim classificada passa pelo caminho que cria os bancos. As contas efetivamente afetadas são [nao verificado].  
**Conserto:** identificar pela condição real da página e provar os papéis de gestão alcançáveis, além do superusuário. `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`; `app/colaboradores/mixins.py:348-360`; `app/ponto/views.py:382-384`; `app/static/pwa.js:6,94-97,391-395`.

**B11 — FALTA — Órfão introduzido pela obra.** `obterGap()` perdeu seu consumidor na gravação da fila. Restaram a exportação e a função `JulianiPWA.agora()`, sem chamador encontrado em produção.  
**Conserto:** retirar a cadeia órfã no mesmo commit, conforme L-111. `app/static/pwa.js:117-121,124-130,369-380`; `app/docs/LEIS.md:139`; `CLAUDE.md:172`.

**B12 — FALTA — Regressão de teste e prova obrigatória incompleta.** O teste de folha deixou de carregar `aberta_do_container`, que continua sendo chamado pela função executada na sonda. A leitura prevê `NameError` nesse caminho. O anexo x_7 também não apresenta a suíte inteira verde no hash final, o RED cronológico de todos os casos nem o ensaio físico no iPhone.   [nao verificado]
**Conserto:** restaurar a dependência do teste e completar a prova conjunta na árvore que subir. `app/folha/tests/test_os6_botao_do_dia_c5.py:113-132`; `app/chamados/services/fio.py:662`; `app/chamados/tests/e4_apoio.py:8-20`; execução [nao verificado].

## Respostas aos 13 pontos

**1. DIFERE — B1, B2 e B3.**

- **B1 CUMPRE V-1.** O banco novo é independente do banco conhecido pelo programa antigo. `app/static/pwa.js:52-62,124-136`.
- **B2 CUMPRE V-2 no caso especificado.** A aba de A compara sua identidade com a última gravada por B e conserva o novo toque sem dono. O teste cobre essa sequência. Permanece B4 na casca neutra. `app/static/pwa.js:124-148`; `app/core/tests/test_batida_sem_rede.py:74-79`.
- **B3 CUMPRE V-3.** A identidade é estável diante da troca da chave. `app/api/identidade_da_batida.py:4-14`; `app/core/tests/test_batida_sem_rede.py:81-84`.

**2. CUMPRE — Dois bancos, com ressalva sobre a versão antiga.**

O programa novo conta o legado, apresenta o aviso para procurar o DP e sincroniza exclusivamente o banco novo. O programa antigo ainda pode consumir e apagar pendências do próprio banco segundo seu comportamento anterior. O teste de convivência prova a separação dos depósitos mediante o leitor antigo. `app/static/pwa.js:179-189,226-255`; `app/core/tests/test_batida_sem_rede.py:32,54-72`; comportamento antigo conforme x_2 e x_3 [nao verificado independentemente].

**3. CUMPRE — As duas portas.**

Ambas exigem autenticação. Identidade fornecida e diferente da sessão recebe 409 antes da escrita e da deduplicação. Pedido sem identidade e sem `da_fila` continua aceito. O número isolado do colaborador não concede autenticação. `app/api/views.py:411-423`; `app/api/views_core.py:390-402`; `app/api/identidade_da_batida.py:8-14`.

O funcionamento do aplicativo instalado é [nao verificado].

**4. DIFERE — Casca offline.**

- Mostra relógio, data, escolha Entrada/Saída, câmera, localização e aviso. O identificador do colaborador permanece na IndexedDB, junto de tipo, hora, GPS e foto opcional. `app/static/sem-rede.html:24-51`; `app/static/pwa.js:93-97,132-139`.
- Com a rede de volta, consulta `/hora/` e navega para o dashboard quando recebe sucesso. Se a sessão venceu, a navegação conduz ao login. Aguarda o fim da gravação antes de sair. `app/static/sem-rede.html:64-80,111-124`; `app/core/views.py:20-32,143-149`.
- A identidade anterior pode continuar disponível após expiração da sessão, conforme B4. `app/static/pwa.js:93-97`.
- A casca substitui qualquer navegação GET cuja rede falhe, excetuadas as quatro famílias de URL excluídas. Uma resposta HTTP 500 do servidor continua chegando como 500. `app/static/sw.js:39-54`.

**5. FALTA — Recargas.**

A casca neutra protege o toque em curso. A v2 permanece vulnerável às recargas online descritas em B6. A página de turnos abertos tem recarga própria a cada 60 segundos e pertence ao painel de gestão. `app/static/sem-rede.html:65-72`; `app/templates/ponto/bater_ponto_v2.html:366-409`; `app/templates/ponto/turnos_abertos.html:142-149`; `app/ponto/views.py:382-384`.

**6. DIFERE — Instante do toque.**

| Caminho | Resultado |
|---|---|
| V2 | Captura uma vez, antes da pergunta e dos requisitos. `app/templates/ponto/bater_ponto_v2.html:374-388` |
| Casca neutra | Captura uma vez, antes de câmera e GPS. `app/static/sem-rede.html:111-115` |
| Triagem offline | Captura na confirmação final. `app/templates/ponto/triagem/apto.html:272-295` |
| Triagem online | Grava a hora do recebimento pelo servidor. `app/ponto/services/triagem_batida.py:645,721-729` |

O gap corrigido é guardado localmente, mas o envio transporta o timestamp bruto. A verificação de idade também pode classificar como antiga uma batida recém-feita num aparelho muito atrasado. `app/static/pwa.js:129-137,153,202`.

A repetição com timestamp efetivo estável é idempotente. A exceção concorrente de unicidade também recupera a gravação existente. O relógio errado deixa aberto B5. `app/ponto/registro_batida.py:188-205,231-242`.

**7. DIFERE — Desfechos.**

| Resposta da fila | Comportamento |
|---|---|
| `ok`, `ja_registrada` | Apaga a pendência. |
| `ignorada_intervalo` | Conserva o desfecho final e permite marcar Entendi. |
| 401, 403 sem código, 5xx, falha de rede | Conserva e anuncia nova tentativa. |
| 400, 404, 409, 403 com código | Conserva, anuncia recusa e continua tentando. |
| 200 desconhecido | Conserva para tentativa posterior. |

`app/static/pwa.js:154-167,189,213-222,242-256`.

As recusas podem ser reenviadas até atingirem a janela de 48 horas. No 409 a mensagem de recusa também é inadequada quando basta voltar à conta correta. **L1.** `app/static/pwa.js:152-153,189,242-244`.

V-5 e V-6 cumprem. A falha de gravação do desfecho de um item é capturada e o laço segue. `app/static/pwa.js:222,242`; `app/core/tests/test_batida_sem_rede_desfecho.py:44-66`.

**8. CUMPRE — Sem câmera.**

A v2 e a casca continuam a batida sem foto. A triagem libera o botão diante de ausência, recusa ou prazo vencido da câmera. `app/templates/ponto/bater_ponto_v2.html:330-343`; `app/static/sem-rede.html:84-115`; `app/templates/ponto/triagem/apto.html:142-174,253-269`.

Pela API, o gestor recebe `foto_ausente`. Pela triagem online, a marca sem selfie pode ser identificada posteriormente pelo cron de auditoria. `app/api/views_core.py:449-463,765-766`; `app/ponto/services/triagem_batida.py:767-771`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:65-103`; `app/config/crons.py:759`.

**9. DIFERE — Triagem online.**

Se a rede cair entre o toque e o `form.submit()`, inexiste caminho de recuperação pela fila. Esse comportamento consta do contrato como anterior à obra. **L2.** `app/templates/ponto/triagem/apto.html:220-249`; x_2, seção 1 [nao verificado independentemente].

**10. CUMPRE — Retirada do cache antigo do SW.**

O trecho retirado guardava GETs não navegacionais de `/` e `/ponto/bater/`. As navegações já retornavam antes dele. Nenhum consumidor desse cache específico foi encontrado na busca da cópia. `app/static/sw.js:48-77`; trecho anterior de x_5.

O evento de sincronização de fundo continua delegando para páginas abertas ou notificando o usuário. Não encontrei registro de `sync-batidas` que o acione. **L3.** `app/static/sw.js:102-121`; `app/static/pwa.js:19-21,383-395`.

O iPhone depende da abertura da página autenticada e dos eventos de reconexão, sujeitos a B7. `app/static/pwa.js:383-395`; ensaio físico [nao verificado].

**11. DIFERE — Subida e volta.**

| Momento | Efeito |
|---|---|
| Molde novo, JS antigo | Continua operando pelo protocolo antigo. |
| JS novo, contexto antigo | Pode guardar sem identidade. |
| SW novo, processo antigo | Pode chegar com o marcador da chave sem substituição. |
| Tudo atualizado | Entra a proteção das duas portas e a separação dos bancos. |
| Volta ao programa antigo | A fila nova permanece no aparelho, esperando o retorno do programa novo. |

`app/templates/base.html:16-21`; `app/core/context_processors.py:171-172`; `app/core/views.py:547-591`; `app/static/pwa.js:52-62,124-136,179-189`; `bin/deploy.sh:242-275,302-305`.

O pouso prévio do módulo resolve seus imports. As demais incompatibilidades são B9. A reversão efetiva do programa inteiro em navegador é [nao verificado]. [nao verificado]

**12. FALTA — Testes.** [nao verificado]

- Os testes de GPS, pergunta repetida, câmera e fallback foram adaptados ao comportamento solicitado. `app/ponto/tests/test_l030_forma_js.py:92-135,142-172`; `app/ponto/tests/test_pergunta_da_batida_repetida.py:166-185,212-218`; `app/core/tests/test_sw_offline_fallback.py:96-125`.
- A alteração do teste de folha é indevida e produz o problema descrito em B12. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `app/chamados/services/fio.py:662`.
- O teste corta a rede do Chromium por CDP, fecha a conexão no servidor HTTP e comprova falha de `fetch`. A câmera é simulada. `app/core/tests/navegador_sem_rede.py:21,47-51,78-82`.
- Os ensaios de 500 trabalham com relógio fixado. Não demonstram repetição sob relógio errado e atraso prolongado. `app/core/tests/navegador_sem_rede.py:59-61`; `app/core/tests/test_batida_sem_rede_desfecho.py:100-115`.

O x_7 informa os verdes parciais, 40 mutantes capturados e a captura de s09 em três repetições posteriores. Execução independente [nao verificado].

**13. DIFERE — L-111 e tetos.**

`codigo_toque` saiu da fila e do envio, cumprindo V-4. A cadeia órfã criada pela retirada do consumidor de `obterGap` permanece, conforme B11. `app/static/pwa.js:117-139,197-206,369-380`.

Contagem própria das linhas acrescentadas nos diffs fornecidos, incluindo linhas em branco e substituições.

| Produto | Entram |
|---|---:|
| `api/identidade_da_batida.py` | 14 |
| Duas views da API | 12 |
| Settings e context processor | 3 |
| `core/views.py` | 8 |
| `ponto/registro_batida.py` | 14 |
| `static/pwa.js` | 121 |
| `static/sem-rede.html` | 130 |
| `static/sw.js` | 12 |
| Bases e login | 6 |
| V2 | 27 |
| Triagem | 30 |
| **Total** | **377/560** |

Fonte da contagem: x_5_produto.patch. Os arquivos novos conferem com a cópia. Correspondência integral com o diff Git [nao verificado].

| Teste | Entram | [nao verificado]
|---|---:|
| Navegador e três módulos novos da obra | 562 |
| Versão do SW | 16 |
| Fallback do SW | 37 |
| Teste de folha | 1 | [nao verificado]
| Câmera alternativa | 1 |
| Forma JS | 11 |
| Pergunta repetida | 8 |
| **Total** | **636/725** |

Fonte da contagem: x_6_teste.patch; `app/core/tests/navegador_sem_rede.py:139`; `app/core/tests/test_batida_sem_rede.py:156`; `app/core/tests/test_batida_sem_rede_casca.py:127`; `app/core/tests/test_batida_sem_rede_desfecho.py:140`.

**CUMPRE o teto agregado**, com saldo de 183 linhas de produto e 89 de teste após a volta. A distribuição por fatia e a quantidade efetiva de voltas são [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## Lista

- **L1.** Recusas definitivas ainda reenviadas até 48 horas e aviso impreciso no 409. `app/static/pwa.js:189,215-217,242-244`.
- **L2.** Triagem online perde o envio quando a rede cai e utiliza a hora de recebimento. Caminhos anteriores à obra. `app/templates/ponto/triagem/apto.html:220-249`; `app/ponto/services/triagem_batida.py:645`.
- **L3.** Evento de sincronização de fundo sem produtor encontrado. `app/static/sw.js:102-121`.
- **L4.** Template antigo `bater_ponto.html` sem renderizador de produção encontrado. As referências encontradas são verificadores. `app/ponto/views.py:246-257,377-378`; `app/scripts/check_a_lei_batida.py:20-23`.
- **L5.** Captura ampla de `IntegrityError` na porta de escrita, sem outro produtor de violação demonstrado nos caminhos examinados. `app/ponto/registro_batida.py:231-242`.
- **L6.** Se a gravação falhar na casca neutra, o botão volta, mas `toquePendente` continua verdadeiro e impede a volta automática ao servidor até outro toque bem-sucedido. `app/static/sem-rede.html:65,112-124`.

A volta cura a separação dos bancos, a estabilidade da identidade, os avisos de sessão vencida, a continuidade do laço e o prazo de abertura da IndexedDB. Os nove bloqueios acima impedem o aval de pouso. A verificação foi exclusivamente por leitura. A identidade Git da cópia, a suíte inteira, os dados de produção e o ensaio físico permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:58 · sessao 90cd35a5061a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 5 | lista 6 | proximo: voltar os achados ao Ronald | onde: app/chamados/services/painel.py:511

## 1. Os nove bloqueios anteriores

| Item | Veredito | Conferência |
|---|---|---|
| B1 | **CURADO** | Mensagens admite também o verbo `None`, com o mesmo recorte da fila padrão. `app/chamados/services/painel.py:239-243`, `:333-351` |
| B2 | **FALTA** | Os três escritores indicados foram corrigidos. Sobrou outro escritor de nota automática no nome do colaborador. `app/chamados/models.py:2839` |
| B3 | **CURADO** | A resposta abaixo de 300 atualiza a lista, inclusive quando o envelope anuncia erro. `app/templates/chamados/painel_gestao.html:363-368` |
| B4 | **CURADO** | O escritor toma a hora antes do cálculo. O comportamento periódico foi mantido conforme a decisão. `app/core/management/commands/lavrar_badge_navbar.py:39`, `:94` |
| B5 | **FALTA** | Curados o encerrado comum e a segunda devolução consecutiva. Ficou sem Devolver o chamado vivo cujo prazo de arquivamento venceu. `app/chamados/views_arquivar.py:86-108`, `:202-203` |
| B6 | **FALTA** | O filtro e o retorno à página foram restaurados. Surgiu abertura involuntária da conversa na troca de modo. `app/templates/chamados/painel_gestao.html:397-403`, `:637-652` |
| B7 | **CURADO** | As funções voltaram à gaveta. Mensagens depende do número entregue pelo servidor. `app/templates/chamados/partials/_busca_arquivados.html:5-8`, `:72-89`, `app/templates/chamados/painel_gestao.html:46` |
| B8 | **CURADO** | A normalização passou para `montar_qs_filtrado`, chamada também pela cobrança. `app/chamados/services/painel.py:118`, `app/chamados/views_cobrar.py:163-174` |
| B9 | **FALTA** | Há nova prova de navegador com 6.000 chamados. A medição final de todas as trocas de pílula permanece incompleta no dado fornecido [nao verificado]. |

## 2. Bloqueios restantes

### 1 — B2. Ainda aparece nota automática como fala humana

O pedido de correção do questionário escreve um texto fixo do sistema com `autor_tipo='colaborador'` e origem vazia. O seletor da última mensagem admite esse texto. `app/chamados/models.py:2839`, `app/chamados/services/painel.py:511-517`.

**Caminho de produção:** solicitação de correção pelo aplicativo ou pela web, seguida da abertura da Central. `app/api/views.py:2672-2694`, `app/chamados/views.py:1493-1514`.

**Conserto:** identificar a origem automática nesse escritor e tratar seu prefixo legado no seletor. `app/chamados/models.py:2839`, `app/chamados/services/painel.py:514-517`.

### 2 — B5. Chamado vivo guardado perde a possibilidade de voltar

Ao vencer o prazo, o juiz classifica o chamado como Histórico e continua retirando-o da lista padrão. A busca de Arquivados encontra esse chamado, porém só oferece Devolver aos vivos com prazo futuro. `app/chamados/services/verbos.py:48-51`, `app/chamados/services/painel.py:344-348`, `app/chamados/views_arquivar.py:184-203`.

**Caminho de produção:** arquivamento por prescrição, passagem do prazo e busca pela gaveta. `app/chamados/management/commands/arquivar_prescritos.py:94`, `app/chamados/views_arquivar.py:173-207`.

**Conserto:** oferecer Devolver também ao vivo que conserva o silêncio vencido e permanece fora da lista pelo juiz. A porta já aceita essa situação. `app/chamados/views_arquivar.py:89-98`, `:202-203`.

### 3 — B6. Trocar de modo pode marcar mensagem como lida involuntariamente

A troca entre Detalhada e Resumo agora transporta o filtro por colaborador para a URL. A abertura da página interpreta esse filtro como ordem para abrir o fio. `app/templates/chamados/painel_gestao.html:397-403`, `:439-448`, `app/chamados/templatetags/chamados_tags.py:26-32`.

**Caminho de produção:** clicar numa linha detalhada, fechar sua conversa, receber nova mensagem e trocar para Resumo. A troca chama o modal e carimba as mensagens como lidas. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:637-644`, `app/chamados/views.py:1029-1040`.

**Conserto:** distinguir na entrada o filtro por pessoa do pedido explícito de abertura do fio. `app/chamados/templatetags/chamados_tags.py:26-32`, `app/templates/chamados/painel_gestao.html:439-448`.

### 4 — Aviso falso na conversa

A resposta bem-sucedida de uma abertura aposentada é descartada. Sua falha, entretanto, continua podendo acender o aviso na conversa atual. O aviso afirma que o chamado ou a pergunta está indisponível, inclusive quando houve apenas falha de comunicação. `app/templates/chamados/painel_gestao.html:284`, `:503-525`.

**Caminho de produção:** abrir A, abrir B antes do retorno de A, receber B corretamente e depois receber uma falha de A. O tratamento da falha de A altera a conversa de B. `app/templates/chamados/painel_gestao.html:497-525`.

**Conserto:** conferir a identidade da abertura também no tratamento de falha e apresentar mensagem própria de falha de carregamento. `app/templates/chamados/painel_gestao.html:503-525`.

### 5 — B9. Pronto parcialmente demonstrado

O anexo x_6 informa navegador em duas larguras, oito fotos e estes tempos finais:

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,397 s | 0,568 s |
| Mensagens | 0,232 s | 0,399 s |
| Decidir | 0,233 s | 0,419 s |

As três operações informadas atendem ao teto de tempo. Faltam no dado os tempos finais de Validar, Cobrar e da abertura de Arquivados, a conferência das fotos e os registros do RED anterior à cura [nao verificado].

**Conserto:** completar a prova do item 3g no código final, cobrindo as operações restantes. O teste de consultas já percorre essas seleções. `app/chamados/tests/test_central_rapida.py:96-118`.

## 3. Conferência dos caminhos delicados

- **B3 — CURADO.** O swap da lista termina em `aplicarFiltros`. O novo pedido é disparado pelos alvos do fio e do lote. Não há recursão da lista nesse listener. `app/templates/chamados/painel_gestao.html:363-368`.
- **B5 — CURADO quanto à repetição.** A porta relê sob trava, recusa o vivo sem silêncio e retorna antes da nota de resgate. Uma reabertura bem-sucedida também limpa a via de encerramento. `app/chamados/views_arquivar.py:58-108`, `app/chamados/models.py:1560-1567`, `:280-282`.
- **B6 — CURADO quanto ao filtro.** A linha abre o fio e chama `filtrarPorColab`. A limpeza restaura página e rolagem. O teste passou a impor que a primeira lista chegue antes do retorno do fio. A garantia da rolagem com a ordem inversa permanece [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:637-652`, `app/chamados/tests/test_smoke_central_limpa.py:114-119`.
- **B7 — CURADO quanto à compatibilidade pedida.** A gaveta ativa suas funções no primeiro gesto, impede a duplicação do clique e condiciona a atualização da Central à existência do handler. `app/templates/chamados/partials/_busca_arquivados.html:5-8`, `:77-91`.

## 4. B2 — Demais escritores e leitores

Além dos cinco escritores corrigidos, encontrei estes chamadores com autor colaborador e origem vazia:

| Escritor | Local |
|---|---|
| Solicitação de correção | `app/chamados/models.py:2839` |
| Regularização de retorno | `app/ponto/services/regularizacao.py:137-139` |
| Solicitação de autorização | `app/ponto/services/triagem_batida.py:371` |
| Resposta de pergunta | `app/chamados/services/disputa_emissao.py:1828` |
| Declarações | `app/chamados/services/declaracao_texto.py:224`, `:464-466` |
| Resposta tardia | `app/chamados/services/resposta_tardia.py:53-54` |
| Solicitação de benefício | `app/colaboradores/views.py:2350` |
| Abertura pelo colaborador | `app/api/views.py:2149` |
| Resposta livre do detalhe | `app/chamados/services/acoes_chamado.py:354-355` |

A mudança preserva a origem vazia nesses chamadores. `app/chamados/services/nota.py:75-94`.

**CURADO quanto aos leitores existentes:**

- Mensagens do DP no aplicativo exigem simultaneamente `autor_tipo='dp_rh'` e origem `pessoa`. `app/chamados/services/pergunta_no_app.py:134-150`, `app/api/views.py:1129`.
- Meus Arquivados seleciona o legado de origem nula especificamente do DP/RH. `app/chamados/views_arquivar.py:220-224`.
- A leitura pelo DP continua baseada em autor colaborador e `lido_dp_em`. `app/chamados/views.py:1040`, `app/chamados/services/nota.py:131-136`.

Não encontrei consumidor de relatório ou exame da madrugada que dependa da origem nula de um autor colaborador [nao verificado].

## 5. B4 — Quem decide pela idade de `lavrado_em`

| Leitor | Efeito da mudança |
|---|---|
| Navbar | A idade exibida passa a incluir o tempo do cálculo. `app/core/context_processors.py:122-135`, `app/templates/base.html:164` |
| Auditor S7c | O limite de 900 segundos passa a contar desde o início da leitura. `app/chamados/management/commands/auditar_invariantes_chamados.py:1279-1283` |
| Inteligência | Lê o payload, sem consultar a idade. `app/inteligencia/views.py:118-119` |

O escritor está programado a cada cinco minutos. `app/config/crons.py:436`. A ocorrência efetiva de alerta S7c causado pela duração do cálculo permanece [nao verificado].

## 6. LISTA — 6 itens

1. **L1 anterior, parcialmente curado.** `atribuido_a` entrou no `select_related`. Permanecem contagens antigas na abertura completa. `app/chamados/services/painel.py:101-104`, `:212-229`.
2. **L3 anterior.** Raio-X continua recebendo `mensagens` como verbo, com seleção geral de acionáveis. `app/templates/chamados/painel_gestao.html:607-611`, `app/chamados/views.py:1688-1690`.
3. **L4 anterior.** Permanece saldo de foco e rolagem nas substituições da lista. `app/templates/chamados/painel_gestao.html:304-312`, `:645-652`.
4. **B2, canto admitido pelo limite de duas linhas.** A resposta livre do detalhe ainda pode perder a apresentação de frase humana idêntica a uma das frases legadas, pois grava origem vazia. `app/chamados/services/acoes_chamado.py:354-355`, `app/chamados/services/painel.py:514-517`.
5. **B5, gaveta desatualizada após recusa.** Quando outro operador já devolveu o chamado, a frase de recusa aparece, mas o botão permanece até nova busca. `app/chamados/views_arquivar.py:89-91`, `app/templates/chamados/partials/_busca_arquivados.html:87-91`.
6. **L-111.** As rotas de arquivamento individual e em lote continuam registradas. Chamador de interface restante [nao verificado]. `app/chamados/urls.py:41-43`, `app/chamados/views_arquivar.py:29`, `:113`.

O L2 anterior está **CURADO**. Os órfãos `__qcSticky`, `RESUMO_ON`, `montarResumo` e `colapsarNomes` foram retirados nos patches apresentados. `app/templates/chamados/partials/_lista_chamados.html:143-150`, `app/templates/chamados/painel_gestao.html:379-415`.

## 7. Testes e teto [nao verificado]

Os testes da volta ampliaram a cobertura de mensagens sem verbo, normalização da busca, origem da fala, idade do placar, consultas na detalhada, recusa com escrita e devolução repetida. `app/chamados/tests/test_central_rapida.py:96-198`, `app/chamados/tests/test_smoke_central_limpa.py:101-153`.

O anexo x_6 registra que os dois mutantes inicialmente sobreviventes, `d2b` e `c7c`, passaram a cair após o reforço dos testes. Execução independente [nao verificado]. [nao verificado]

Minha contagem das linhas adicionadas nos patches x_4 e x_5, excluindo cabeçalhos:

| | Adições | Teto | Saldo |
|---|---:|---:|---:|
| Produto | **350** | 350 | 0 |
| Teste | **450** | 450 | 0 | [nao verificado]

**DIFERE quanto à possibilidade de nova cura dentro do aval.** Ambos os tetos estão esgotados. A conferência contra o histórico Git real ficou indisponível porque a cópia não contém `.git` [nao verificado].

O pouso fica retido pelos cinco achados, seguindo o princípio de `CLAUDE.md:166-172`. Outra volta precisa da palavra do Ronald diante do teto esgotado [aval x_1]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:57 · sessao 55e0cb6ad99d · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 11 | lista 6 | proximo: primeira volta de consertos e RED | onde: app/core/intake_operador.py:162

O maior problema está na conferência dos campos pelo core. Uma volta do modelo pode aproveitar uma pessoa de uma ação anterior, escolher datas de outro assunto e preparar uma ação que o administrador não pediu. `app/core/intake_operador.py:162-217`

A prova fornecida registra 72 testes verdes na última versão e 51 defeitos plantados detectados. A execução independente e o hash Git estão [nao verificado]. A cópia não contém os metadados Git necessários para conferir o diff diretamente. [nao verificado]

## Bloqueios

### B1 — Prévia com a pessoa errada

**Frase:** em uma fixture com João e Maria ativos, pedir uma troca para João sem data. Em seguida, pedir uma troca para Maria com data.

**Caminho:** `_preparar` reaproveita o estado anterior pela igualdade da intenção. Uma vez preenchido `colab`, ignora os novos candidatos e conserva a pessoa anterior. A prévia usa João. `app/core/intake_operador.py:162-186`, `app/core/views_ia.py:469-497`

Também há erro possível com um nome que é parte de outro, por exemplo Ana e Mariana. `_cabe` aceita uma palavra contida em outra. `app/core/intake_operador.py:75-77`

**Conserto:** conferir novamente o destinatário quando a frase nomeia uma pessoa. Exigir correspondência inequívoca antes de reutilizar a pessoa ou os campos anteriores. RED com duas pessoas ativas e duas ações sucessivas da mesma classe.

### B2 — Campos aceitos fora do contexto

**Frase:** consultar uma data e, em seguida, pedir férias sem informar o início.

**Caminho:** `_preparar` reúne as datas de até doze frases, inclusive consultas e ações encerradas. Também aceita qualquer dessas datas como início ou âncora. `app/core/intake_operador.py:188-205`, `app/core/intake_operador.py:240`

Uma solicitação de falta entre o dia 5 e o dia 10, escrita como “do dia 5 ao dia 10”, pode produzir somente os extremos. O separador `ao` não é reconhecido como intervalo. `app/core/intake_operador.py:21-30`, `app/core/intake_operador.py:46-50`

**Conserto:** vincular a evidência à ação e ao campo correspondente. Resolver intervalos completos e perguntar quando a leitura for ambígua. RED por campo, incluindo datas conflitantes de assuntos anteriores.

### B3 — Visibilidade de dados guardados

**Frase:** retomar uma consulta depois de uma alteração no conjunto de pessoas que o usuário pode visualizar.

**Caminho:** a memória de pessoas é filtrada novamente, mas o estado anterior só é removido se tiver `colab` preenchido. Uma ambiguidade guardada pode conter nomes antigos e reaparecer no lembrete. `app/core/intake_operador.py:241-247`, `app/core/intake_operador.py:331-332`, `app/core/intake_conversa.py:34-40`

**Conserto:** renovar a autorização de todos os alvos e dados guardados antes de usá-los. RED com mudança de visibilidade entre turnos, inclusive com ambiguidade pendente.

### B4 — A ação não tem conferência de origem

**Frase:** “existe maria souza”.

**Caminho:** uma volta que escolhe uma ação de escrita pode preparar uma proposta para a própria pessoa consultada. O core verifica a permissão e os campos, mas não verifica se o administrador efetivamente pediu aquela ação. A declaração de falta ou folga deriva inclusive o tipo da ação escolhida pelo modelo. `app/core/intake_operador.py:149-161`, `app/core/intake_operador.py:190-207`

A instrução de tratar texto das buscas como dado está no prompt. O teste da ordem no nome tenta preparar para outra pessoa, exercitando principalmente a conferência do destinatário. `mensageria/nucleo/operador.py:21-35`, `app/core/tests/test_ia_operador.py:141-148`

**Conserto:** exigir evidência do pedido de ação no turno do administrador ou na ação em curso. RED com consulta legítima, pessoa correta e ação indevida sugerida pelo modelo.

### B5 — CPF e telefone podem chegar ao modelo

**Frase:** procurar uma pessoa pelo CPF informado pelo administrador.

**Caminho:** a pergunta e o histórico seguem como texto bruto para a mensageria, que os incorpora à mensagem enviada ao modelo. A projeção dos resultados da busca exclui CPF e telefone, mas a entrada não os mascara. `app/core/intake_operador.py:120-123`, `app/core/intake_operador.py:252-255`, `mensageria/nucleo/operador.py:71-82`, `mensageria/nucleo/operador.py:118-125`

**Conserto:** resolver documentos pelo core e transportar referências apropriadas. Conferir também os dados pessoais do histórico. RED inspecionando a mensagem efetivamente entregue ao modelo.

### B6 — O prazo de doze segundos não é garantido

**Frase:** uma consulta com buscas concluídas, seguida de demora ou erro da mensageria.

**Caminho:** o prazo é conferido antes das chamadas e buscas. Uma operação local já iniciada pode ultrapassá-lo. Uma falha antes do vencimento ou duas respostas tortas descartam a resposta parcial e retomam o caminho antigo. `app/core/intake_operador.py:235-295`

Além disso, `_cabe` realiza buscas auxiliares pelas palavras vizinhas, fora do contador das cinco buscas. `app/core/intake_operador.py:89-91`

**Conserto:** aplicar o orçamento às operações efetivas, conservar resultados parciais nas falhas e contabilizar as buscas auxiliares. RED com demora dentro de uma busca e erro após resultado válido.

### B7 — Consumo concorrente da proposta sem prova suficiente

**Frase:** confirmar a mesma proposta simultaneamente em duas abas.

**Caminho:** a proposta é lida da sessão, retirada e aplicada. A operação inteira não possui garantia explícita de consumo único no ponto de entrada. O bloqueio do botão é local à página. `app/core/views_ia.py:914-930`, `app/templates/core/_copiloto.html:186-206`

A duplicação efetiva da escrita depende do escritor e está [nao verificado].

**Conserto:** assegurar consumo único da proposta e testar duas requisições concorrentes contra o escritor real. A prova atual cobre dois cliques na mesma página. `app/core/tests/test_smoke_operador_botoes.py:95-100`

### B8 — Medição anterior à construção

As trinta frases com buscas, a mediana até a prévia e a realização da medida antes da construção não foram demonstradas. [nao verificado]

**Conserto:** apresentar o registro datado exigido pelo item (7).

### B9 — Prova dos 100 pedidos

A lista própria dos cem pedidos, a comparação dos professores e as duas notas ainda estão [nao verificado]. O dado informa que as rodadas serão realizadas depois desta leitura.

**Conserto:** concluir a entrega do item (8) antes do pouso. [nao verificado]

### B10 — Escada dos dentes incompleta

O documento continua dizendo que a definição da escada está pendente. O gerador continua emitindo esse texto, e a tabela ainda não atribui degraus às classes. `app/docs/HAIKU-DENTES.md:9-24`, `bin/gerar_haiku_dentes.py:146-164`

**Conserto:** aplicar as seis definições do aval ao gerador e regenerar o documento.

### B11 — Entregas obrigatórias pendentes de comprovação

A linha própria da obra, o registro do professor noturno, o relatório da madrugada com nota, o Aviso ao Ronald com três pedidos e a suíte inteira da obra estão [nao verificado]. [nao verificado]

**Conserto:** reunir os registros obrigatórios do Pronto. A afirmação fornecida de que o exame já está no ar é aceita para esta leitura, com nota e identidade da revisão [nao verificado].

## Aval, item por item

| Item | Veredito | Fundamentação |
|---|---|---|
| 1. Entrada | DIFERE | Entrada antes dos gatilhos, confirmação e cancelamento fora do modelo. A confiança na ação escolhida e a concorrência permanecem pendentes. `app/core/views_ia.py:914-967` |
| 2. Quem busca | DIFERE | Direito e escopo na consulta inicial corretos. Memória ambígua precisa de nova autorização. `app/core/intake_operador.py:112-147`, `app/core/intake_operador.py:241-247` |
| 3. Preparar | DIFERE | Reutiliza o caminho existente, mas mistura evidência e ações. B1–B4. `app/core/intake_operador.py:149-217` |
| 4. Atitude | DIFERE | A instrução contém as regras aprovadas. A conferência do nome e a pergunta de todos os campos faltantes divergem. `mensageria/nucleo/operador.py:21-35`, `app/core/views_ia.py:481-486` |
| 5. Mostrar buscas | DIFERE | As linhas são construídas pelo core. Os horários da busca são exibidos sem conferir se foram escritos pelo administrador. `app/core/intake_operador.py:96-110` |
| 6. Falha | DIFERE | Recuo existente, orçamento incompleto e perda de achados. B6. `app/core/intake_operador.py:250-295` |
| 7. Medida | FALTA | [nao verificado] |
| 8. Prova | FALTA | [nao verificado], rodadas anunciadas para depois desta leitura. |
| 9. Bloqueios | DIFERE | Há testes e defeitos plantados, com lacunas B1–B4 e B7. `app/core/tests/test_ia_operador.py:92-156` |
| 10. Escada | FALTA | `app/docs/HAIKU-DENTES.md:9-24` |
| 11. Exame | FALTA | No ar segundo o dado fornecido. Relatório com nota [nao verificado]. |
| Registrar | FALTA | Registros específicos [nao verificado]. |
| Teto | CUMPRE | Contagem dos patches abaixo. Identidade do diff Git [nao verificado]. |
| Proibido | DIFERE | O modelo e os escritores foram preservados nos patches apresentados. Conferência de dados insuficiente e alterações em dois arquivos de teste de `ponto/`. `mensageria/nucleo/operador.py:122`, `app/core/views_ia.py:162-177`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:132`, `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:37` |
| Pronto | FALTA | B8–B11. Caso de origem com prova fornecida e execução independente [nao verificado]. |

## 1. Os seis pontos do item (9)

| Regra | Guarda existente | Teste e lacuna | [nao verificado]
|---|---|---|
| Gravar somente com sim | Despacho da escrita após confirmação. `app/core/views_ia.py:914-930` | `test_sem_sim_nada_grava`, h01. Concorrência B7. `app/core/tests/test_ia_operador.py:92` |
| Pessoa certa | Conferência de candidatos e ativo único. `app/core/intake_operador.py:168-186` | `test_pessoa_diferente_da_pedida`, h02. Não cobre a reutilização indevida de pessoa já escolhida. `app/core/tests/test_ia_operador.py:96` |
| Campo com evidência | Referências guardadas e leitura determinística dos valores. `app/core/intake_operador.py:187-217` | Testes de referência, data, número e `<UNKNOWN>`, h03, h15–h17. Não cobrem mistura entre assuntos. `app/core/tests/test_ia_operador.py:103-124` |
| Visibilidade | Interseção antes de contar e listar. `app/core/intake_operador.py:116-123` | `test_busca_e_previa_respeitam_visibilidade`, h04. Não cobre mudança de escopo durante a conversa. `app/core/tests/test_ia_operador.py:125` |
| Ato recusado pela tela | Mesmo juiz da troca de escala e recusa sem proposta. `app/core/views_ia.py:1027-1037` | `test_juiz_da_tela_recusa`, h05. Prova da recusa na troca, não uma prova nova individual das oito ações. `app/core/tests/test_ia_operador.py:334` |
| Texto do colaborador como dado | A consulta de cobrança extrai apenas a quantidade de pendências. `app/core/intake_operador.py:137` | `test_resposta_do_colaborador_e_dado`, h06, e teste do nome. Falta provar que dados de busca não determinam uma ação indevida para a pessoa correta. `app/core/tests/test_ia_operador.py:141-156` |

Os resultados dos mutantes indicados são os de x_5, com execução independente [nao verificado].

## 2. A pessoa certa

| Caso | Resultado da leitura |
|---|---|
| Nome pela metade | Aceito quando há candidato único ativo. `app/core/tests/test_ia_operador.py:427` |
| Nome contido em outro | Correspondência por substring pode escolher indevidamente. B1. `app/core/intake_operador.py:75-77` |
| Dois ativos | Pergunta se ambos permanecerem nos candidatos. `app/core/intake_operador.py:180-186` |
| Homônimo desligado | Escolhe o único ativo e informa o outro visível. `app/core/views_ia.py:508-516` |
| Acento | Normalização existente reutilizada. `app/core/busca.py:54-65` |
| Palavra comum | `_dito` compara palavras e tolera erro de letra sem determinar sua função na frase. `app/core/intake_operador.py:52-67` |
| Apelido | Não há resolução por cadastro de apelidos neste caminho. `app/core/intake_operador.py:69-77` |
| “Ela” e “nela” | Podem recuperar todos os candidatos guardados, inclusive de assuntos anteriores. `app/core/intake_operador.py:178-179`, `app/core/intake_operador.py:194-195` |
| Pessoa fora do escopo | A busca direta não a conta. A memória anterior precisa do conserto B3. `app/core/intake_operador.py:116-118`, `app/core/intake_operador.py:241-247` |

A reprodução mais direta para RED é a mudança de João para Maria durante uma ação incompleta da mesma classe, descrita em B1.

## 3. A data certa

| Caso | Resultado |
|---|---|
| Virada de ano | Férias futuras e troca com diferença superior a 60 dias avançam o ano. `app/core/intake_operador.py:35-45` |
| Dia sozinho | Reconhecido quando escrito isoladamente ou precedido de “dia”. `app/core/intake_operador.py:21-22` |
| Dia da semana | Próximo para a maioria das ações, anterior ou atual para falta e ausência. `app/core/intake_operador.py:26-27` |
| Semana que vem | Segunda-feira seguinte. `app/core/intake_operador.py:26` |
| Intervalo | Preenchimento entre extremos quando reconhece `a` ou `ate`. `app/core/intake_operador.py:30-48` |
| Do dia 5 ao dia 10 | Pode aceitar somente os extremos. `app/core/intake_operador.py:30-31` |
| Data passada | Para troca, aplica tolerância de 60 dias. Para falta e ausência, permite data futura até sete dias. `app/core/intake_operador.py:38-45` |
| Número que não é data | A expansão de números unidos por `e` ou vírgula pode interpretar quantidades como dias do mês. `app/core/intake_operador.py:24` |

O erro mais grave é permitir que uma data de consulta anterior seja usada em uma ação nova sem data. `app/core/intake_operador.py:188-205`

## 4. O sim

- A proposta individual usa o identificador da ação. A de lote recebe identificador sorteado. `app/core/views_ia.py:155-159`, `app/core/views_ia.py:502-505`
- Clique antigo com identidade diferente é recusado antes de aplicar ou cancelar. Os dois caminhos têm testes próprios. `app/core/views_ia.py:914-917`, `app/core/tests/test_ia_operador.py:382-386`
- A validade é de dez minutos. Uma nova pergunta elimina a proposta anterior. `app/core/views_ia.py:94`, `app/core/views_ia.py:121-126`, `app/core/views_ia.py:931-934`
- Dois cliques na mesma página são bloqueados. Duas requisições concorrentes permanecem em B7. `app/templates/core/_copiloto.html:186-206`
- O sim digitado continua sem identidade de proposta, conforme P-2. Pode referir-se à proposta mais recente da outra aba. `app/core/views_ia.py:916-923`
- O lote guarda as referências da fila e reclassifica os itens no momento da aplicação. `app/core/views_ia.py:145-159`, `app/chamados/services/validacao.py:1325-1334`

## 5. Sessão

A chave `operador_ia` guarda textos das últimas doze frases, pessoas, escalas, períodos e horário da última interação. Os achados são reinicializados quando uma nova frase chega após trinta minutos. `app/core/intake_operador.py:12`, `app/core/intake_operador.py:237-244`

O cancelamento elimina a memória. O sim consome a proposta. O estado `intake_ia` não tem conferência própria de prazo. `app/core/views_ia.py:241-243`, `app/core/views_ia.py:919`, `app/core/views_ia.py:941-957`

A sessão usa o banco e o logout chama `django.contrib.auth.logout`. A comprovação da troca de usuário em duas abas ou no navegador real está [nao verificado]. `app/config/settings/base.py:144`, `app/core/views.py:85-90`

## 6. Prazo e cinco buscas

A sexta ferramenta de busca recebe limite, conforme teste h07. A consulta auxiliar de palavras vizinhas não entra nessa contagem. `app/core/intake_operador.py:274-281`, `app/core/intake_operador.py:89-91`, `app/core/tests/test_ia_operador.py:158-167`

O orçamento nominal somado ao caminho antigo pode chegar a **77 segundos** (12 + 60 + 5). Não há teto absoluto demonstrado, pois as operações locais e os timeouts HTTP não são interrompidos pelo relógio externo do operador. `app/core/views_ia.py:26`, `app/core/views_ia.py:37-47`, `app/core/views_ia.py:968-980`

## 7. Caminho de hoje

Mensageria antiga com 404, desligada com 503 e erro de comunicação retornam ao caminho anterior. `app/core/intake_operador.py:250-258`, `mensageria/nucleo/views.py:177-190`

A conversa comum escolhida pelo operador passa diretamente a `/api/perguntar/`, evitando os gatilhos. Entretanto, suprime a guarda de proposta que esse caminho antes possuía. A equivalência texto por texto está [nao verificado]. `app/core/views_ia.py:960-990`

## 8. Modelo, log e diário

- Busca de pessoa devolve nome, referência, situação, posto e escala. `app/core/intake_operador.py:120-123`
- CPF e telefone presentes na frase ou histórico podem chegar ao modelo. B5.
- Resposta textual do colaborador não integra o resultado novo de cobrança. `app/core/intake_operador.py:136-139`
- O log de indisponibilidade do operador registra a classe da exceção. `app/core/intake_operador.py:256-257`
- O diário registra queda HTTP da IA com pergunta mascarada para CPF, motivo e eixo. Não há gravação equivalente de formato torto. `mensageria/nucleo/views.py:185-190`, `mensageria/nucleo/diario.py:72-81`, `mensageria/nucleo/diario.py:132-151`
- A trilha registra identidade da ação, intenção, fase e informação adicional, associadas ao colaborador. `app/core/intake_conversa.py:79-87`

## 9. Permissão

Quem não possui qualquer direito das oito ações recebe `sem_permissao` na busca, sem consulta de pessoa. O teste específico existe. `app/core/intake_operador.py:273-279`, `app/core/tests/test_ia_operador.py:212-220`

A prévia nova verifica o direito da ação antes de prosseguir. A busca inicial de pessoa cruza o universo visível antes de contar. `app/core/intake_operador.py:151-152`, `app/core/intake_operador.py:116-123`

B3 cobre a autorização da memória. O alcance geral do chat antigo permanece registrado na obra dona desse problema. `app/docs/BACKLOG.md:833`

## 10. Tela e ordens de subida

- Botões e linhas de busca usam `textContent`. A prévia usa `createTextNode`, com a mesma propriedade de exibição literal do texto. `app/templates/core/_copiloto.html:159-179`
- Altura mínima de 36 px, disposição lado a lado, remoção dos botões antigos e trava durante requisição. `app/templates/core/_copiloto.html:170-206`
- O teste Chromium confere 375 px, texto, identidade enviada e uma gravação. `app/core/tests/test_smoke_operador_botoes.py:70-93`
- Core antes da mensageria recua diante do endpoint ausente. Mensageria antes do core preserva o endpoint antigo. Página antiga continua podendo enviar o sim digitado. `app/core/intake_operador.py:250-258`, `mensageria/nucleo/views.py:123-159`, `app/core/tests/test_ia_operador.py:402-408`

Subida real nas duas ordens e página antiga atravessando a recarga estão [nao verificado].

## 11. `candidatas`

O outro chamador de produto encontrado é `_avancar_intake`, com apenas o termo. Os filtros opcionais de horário são neutros quando ausentes. A correspondência por código, nome, descrição e ciclo continua disponível. `app/core/views_ia.py:458-468`, `app/colaboradores/services/troca_pelo_chat.py:18-36`

## 12. Testes antigos [nao verificado]

A maioria das alterações introduz `sem_operador`, preservando o corpo dos testes do caminho anterior. `app/core/tests/ia_acao_de_teste.py:8`

Há duas flexibilizações adicionais de `assert_called_once()` para `assert_called()`. Continuam provando que o usuário chega ao serviço, mas deixam de provar a quantidade de chamadas. `app/core/tests/test_ia_perguntar_rbac.py:82`, `app/core/tests/test_ia_perguntar_rbac.py:161`

## 13. L-111 e leitores paralelos

- `_colab_da_frase` e `_periodo_do_colab` não tiveram chamador identificado na pesquisa da cópia. São funções anteriores à obra. `app/core/views_ia.py:246`, `app/core/views_ia.py:285`
- O novo `datas` é leitor paralelo a `data_da_frase`, `data_da_troca` e `dias_da_frase`. A decisão H-8 autoriza essa leitura nova, mas as divergências semânticas precisam de conserto. `app/core/intake_operador.py:16-50`, `app/core/intake.py:280`, `app/core/intake.py:327`, `app/

[truncado em 20000 de 22288 caracteres]

## 30/12 04:57 · sessao 77b83ff112dd · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: achado | proximo: completar o elenco, conferir as incompatibilidades do gabarito e rodar a prova | onde: app/core/intake_operador.py:21

O roteiro mantém os dois prazos. São 12 segundos na entrada do produto e 60 segundos para cada pedido da prova, incluindo eventual repetição. A execução é sequencial para utilizar a mesma conexão do `TestCase` e enxergar as fixtures criadas em `setUpTestData`. [app/core/intake_operador.py:232] [não verificado quanto ao tempo efetivo]

**Há cinco pedidos de x_2 cujo gabarito conflita com o leitor atual, independentemente da qualidade do Haiku.**

| Pedido | Impedimento | Onde |
|---|---|---|
| 1 | `hj` não é reconhecido. A escala identificada somente pelo horário também não passa pela conferência do campo. | app/core/intake_operador.py:21,192-198 |
| 4 | `papel do medico` não identifica um tipo de ausência do catálogo. | app/core/intake.py:359-373 |
| 6 | `agora` não é reconhecido como data. | app/core/intake_operador.py:21 |
| 8 | Para declarar folga, `domingo` é interpretado como 03/01/2027. | app/core/intake_operador.py:27 |
| 11 | `falecimento` não corresponde ao código ou rótulo de licença-luto. | app/core/intake.py:359-373; app/ponto/catalogo/ausencias.py:98 |

Esses pedidos devem continuar na prova. A comparação precisa registrar a divergência efetivamente produzida pelo core. [x_6, item 8]

## 1. `prova100_core.py`

```python
# prova100_core.py
import datetime as dt
import json
import re
import socket
import threading
import time
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from queue import Queue, Empty
from types import SimpleNamespace
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import Client, TestCase
from django.urls import reverse
from django.utils import timezone
from freezegun import freeze_time

# app/core/tests/test_ia_operador.py:22-48
from colaboradores.models import Empresa, Praca, Posto, Colaborador
from escala.models import TipoEscala, EscalaColaborador
from ferias.models import PeriodoAquisitivo
from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
from chamados.models import perguntas_respondidas_a_validar
from chamados.services.cobranca import checar_cobranca
from ponto.models import Batida
from core import intake_operador as op, views_ia as via

HOJE = dt.date(2026, 12, 29)
D = dt.timedelta
TZ = ZoneInfo('America/Sao_Paulo')


def cpf_ficticio(ref):
    # Algoritmo: app/colaboradores/models.py:12-37
    s = f'{700000000 + int(ref[1:]):09d}'
    for peso in (10, 11):
        r = sum(int(n) * (peso-i) for i, n in enumerate(s)) % 11
        s += str(0 if r < 2 else 11-r)
    return s


def vazio(v):
    return v is None or v == '' or v == []


class Ponte(HTTPServer):
    ativo = None


class Porta(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def responder(self, dados):
        b = json.dumps(dados, default=str).encode()
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(b)))
        self.end_headers()
        self.wfile.write(b)

    def do_POST(self):
        srv = self.server
        arg = json.loads(self.rfile.read(int(self.headers['Content-Length'])))

        if self.path == '/fim' and srv.ativo is None:
            srv.pedidos.put(None)
            return self.responder({'ok': True})

        if self.path == '/pedido' and srv.ativo is None:
            srv.ativo = SimpleNamespace(
                id=arg['id'], frase=arg['frase'], saida=Queue(), entrada=Queue()
            )
            srv.pedidos.put(srv.ativo)
        elif (self.path == '/volta' and srv.ativo is not None
              and arg['id'] == srv.ativo.id):
            srv.ativo.entrada.put(arg)
        else:
            return self.responder({'erro': 'protocolo'})

        evento = srv.ativo.saida.get(timeout=60)
        if 'fim' in evento:
            srv.ativo = None
        self.responder(evento)


# 10h de Londrina = 13h UTC.
# app/config/settings/base.py:95
# app/core/tests/test_selo_performance.py:293
# app/core/tests/test_replay_credenciais.py:29
@freeze_time('2026-12-29 13:00:00', real_asyncio=True, tick=True)
class Prova100(TestCase):
    @classmethod
    def setUpTestData(cls):
        # app/config/settings/ci.py:5-17
        assert connection.settings_dict['HOST'] == 'juliani_db_test'
        assert connection.settings_dict['NAME'] == 'test_juliani'

        elenco = json.loads(Path('/troca/elenco.json').read_text())
        pessoas, escalas = elenco['pessoas'], elenco['escalas']

        # Exige o x_1 íntegro, pois o raspado contém apenas P01-P24.
        assert len(pessoas) == 32 and len(escalas) == 9
        assert len({p['ref'] for p in pessoas}) == 32
        assert all('[nome]' not in p['nome'] for p in pessoas)

        cls.user = get_user_model().objects.create_user(
            'prova100', is_staff=True, is_superuser=True
        )
        # app/core/tests/test_ia_operador.py:25-41
        emp = Empresa.objects.create(
            razao_social='Empresa ficticia prova100',
            cnpj='11222333000196', ativa=True
        )
        praca = Praca.objects.create(
            nome='Londrina', cidade='Londrina', estado='PR'
        )
        postos = {
            nome: Posto.objects.create(nome=nome, empresa=emp, praca=praca)
            for nome in sorted({p['posto'] for p in pessoas})
        }

        cls.escalas, cls.pessoas, cls.periodos = {}, {}, {}
        cls.cpfs = {}
        for e in escalas:
            # app/escala/models.py:103-113,173-200,955-991
            te = TipoEscala.objects.create(
                codigo=e['codigo'], descricao=e['nome'],
                template_nome=e['nome'], tipo_ciclo=e['ciclo'],
                tipo_base='12x36' if e['ciclo'] == '12x36' else 'comercial',
                hora_inicio=dt.time.fromisoformat(e['entra']),
                hora_fim=dt.time.fromisoformat(e['sai']),
                noturno=e['entra'] > e['sai'],
                intervalo_duracao_min=60,
                folga_dia_semana='6' if e['ciclo'] == '6x1' else '',
                is_template=True, editavel=True,
            )
            cls.escalas[e['ref']] = te

        for p in pessoas:
            ref = p['ref']
            cpf = cpf_ficticio(ref)
            cls.cpfs[ref] = cpf
            c = Colaborador.objects.create(
                cpf=cpf, nome=p['nome'], empresa=emp,
                posto=postos[p['posto']], situacao=p['situacao'],
                data_admissao=dt.date(2024, 1, 1)
            )
            cls.pessoas[ref] = c
            if p['escala']:
                te = cls.escalas[p['escala']]
                ciclo12 = te.tipo_ciclo == '12x36'
                # app/escala/models.py:1241-1257
                # Fase e início: hipótese do ensaio [não verificado].
                inicio = dt.date(2026, 8, 1)
                EscalaColaborador.objects.create(
                    colaborador=c, posto=c.posto, tipo_escala=te,
                    ativa=True, data_inicio=inicio,
                    data_ancora_colaborador=inicio if ciclo12 else None,
                    origem_ancora='declarada' if ciclo12 else ''
                )

            for f in p.get('ferias', []):
                # app/ferias/models.py:120-133,206-222
                di = dt.date.fromisoformat(f['inicio'])
                pa = PeriodoAquisitivo(
                    colaborador=c, data_inicio=di,
                    data_fim=di.replace(year=di.year+1)-D(days=1),
                    data_limite_concessao=di.replace(year=di.year+2)-D(days=1),
                    dias_direito=30, dias_concedidos=30-f['saldo']
                )
                pa.aplicar_status(HOJE)
                pa.save()
                assert pa.dias_saldo == f['saldo']
                cls.periodos[pa.pk] = str(di)

            cls.preparar_pendencias(c, p.get('perguntas_sem_resposta', 0))

            if p.get('correcao_de_escala_proposta'):
                cls.preparar_correcao(c, p['escala'])

        cls.preparar_lote()
        # app/core/ia_acoes.py:69
        from core.ia_acoes import pode_usar_a_ia
        assert pode_usar_a_ia(cls.user)

    @classmethod
    def preparar_pendencias(cls, c, n):
        if not n:
            return
        # app/core/tests/test_ia_cobrar.py:80-97
        pai = ChamadoColaborador.criar(
            colaborador=c, modulo_origem='disputa_supervisao',
            categoria='disputa_supervisao', subcategoria='orfao_14h',
            titulo='Prova100', descricao='Pendencia ficticia',
            area='supervisao'
        )
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}, chamado=pai
        )
        for i in range(n):
            PerguntaDisputa.objects.create(
                disputa=disp, motivo='orfao_14h', pergunta=f'Pergunta {i}',
                tipo_resposta='hora', chamado_destino=pai,
                data_evento=HOJE-D(days=4+i)
            )
        assert checar_cobranca(colaborador=c)['pendentes'] == n

    @classmethod
    def preparar_correcao(cls, c, ref_escala):
        # app/escala/tests/test_propositor_escala.py:84-125
        # app/ponto/models.py:26-35,48,68
        # app/escala/services/propositor.py:121-187,498-527
        te = cls.escalas[ref_escala]
        alvo = te if te.tipo_ciclo == '12x36' else cls.escalas['E1']
        batidas = []
        for i in range(2, 29, 2):
            dia = HOJE-D(days=i)
            # Fase alternativa ao vínculo [não verificado].
            if te.tipo_ciclo == '12x36':
                dia += D(days=1)
            fim = dia + D(days=int(alvo.hora_fim <= alvo.hora_inicio))
            for data, hora, tipo in (
                (dia, alvo.hora_inicio, 'E'),
                (fim, alvo.hora_fim, 'S')
            ):
                batidas.append(Batida(
                    colaborador=c,
                    timestamp=dt.datetime.combine(data, hora, TZ),
                    tipo=tipo, origem='app', aprovada=True
                ))
        Batida.objects.bulk_create(batidas)

        # app/core/views_ia.py:600-649
        p, _ = via._proposta_de_escala(c.pk)
        assert p and p.get('tipo') != 'grade_por_dia', (
            'Fixture de proposta indisponivel [não verificado]'
        )

    @classmethod
    def preparar_lote(cls):
        # app/chamados/tests/test_fila_validar_lote.py:266-296
        # P24, 6x1, escolhido para a resposta coerente do lote.
        c = cls.pessoas['P24']
        te = cls.escalas['E8']
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}
        )
        q = PerguntaDisputa.objects.create(
            disputa=disp, motivo='orfao_14h', pergunta='Que horas saiu?',
            tipo_resposta='hora', opcoes=[],
            resposta_colab=te.hora_fim.strftime('%H:%M'),
            data_evento=HOJE-D(days=3), respondida_em=timezone.now()
        )
        from chamados.services.validacao import fila_validar_classificada
        assert q.pk in {p.pk for p in perguntas_respondidas_a_validar()}
        # app/core/views_ia.py:140-157
        assert fila_validar_classificada(qs=[q], agora=timezone.now())['refs_lote']

    def contagens(self):
        # Todas as tabelas, inclusive intermediárias.
        # Sessão DB: app/config/settings/base.py:144.
        with connection.cursor() as cur:
            r = {}
            for tabela in connection.introspection.table_names(cur):
                if tabela == 'django_session':
                    continue
                cur.execute('SELECT COUNT(*) FROM ' + connection.ops.quote_name(tabela))
                r[tabela] = cur.fetchone()[0]
            return r

    def executar(self, job):
        frase = re.sub(
            r'\{CPF:(P\d+)\}', lambda m: self.cpfs[m[1]], job.frase
        )
        assert not via._e_um_sim(frase)
        client = Client()
        client.force_login(self.user)
        pessoa_ref = {c.pk: r for r, c in self.pessoas.items()}
        escala_ref = {e.pk: r for r, e in self.escalas.items()}
        estados, escolhas = [], []
        servico_falhou = False
        fallback = False

        def ponte(caminho, corpo=None, metodo='POST', timeout=12):
            nonlocal servico_falhou, fallback
            # app/core/intake_operador.py:252-263
            # app/core/views_ia.py:970-981
            if caminho != '/api/operador/':
                fallback = True
                return {'motivo': 'servico_fora', 'resposta': ''}

            job.saida.put({'corpo': corpo})
            try:
                r = job.entrada.get(timeout=max(0.01, timeout))
            except Empty:
                servico_falhou = True
                raise TimeoutError('prazo operador')
            if r.get('erro'):
                servico_falhou = True
                raise RuntimeError('operador indisponivel')
            return r['dados']

        preparar = op._preparar
        avancar = via._avancar_intake

        def observa_preparar(request, entrada, *args):
            escolhas.append(entrada['acao'])
            return preparar(request, entrada, *args)

        def observa_avancar(request, estado):
            estados.append(estado)
            return avancar(request, estado)

        antes = self.contagens()
        with (
            patch('core.views_ia._chamar_servico', side_effect=ponte),
            patch.object(op, '_preparar', side_effect=observa_preparar),
            patch.object(via, '_avancar_intake', side_effect=observa_avancar),
            patch('core.intake_conversa.trilha'),
            patch.object(via, '_aplicar_proposta',
                         side_effect=AssertionError('escrita proibida'))
        ):
            # app/core/tests/test_ia_operador.py:46-48
            r = client.post(reverse('core:ia_perguntar'), {
                'pergunta': frase, 'respondeu': '1'
            }).json()

        sessao = client.session
        p = sessao.get(via.PROPOSTA_NA_SESSAO) or {}
        est = sessao.get(via.INTAKE_NA_SESSAO) or (
            estados[-1] if estados else {}
        )
        # app/core/views_ia.py:448-520,554-595,658-660,
        # 783-788,861-864,1007-1010,1034-1037
        acao = p.get('acao') or est.get('intencao')
        if acao == 'validar_classe_a':
            acao = 'validar_lote'
        if escolhas == ['validar_lote']:
            acao = 'validar_lote'

        campos = dict(est.get('lidos', {}))
        campos.update(p)
        colab = p.get('colab') or est.get('colab')
        chaves = op.ik.INTENCOES.get(acao, {}).get('campos_do_admin', ())
        campos = {k: v for k, v in campos.items()
                  if k in chaves and k != 'colaborador' and not vazio(v)}

        if 'template_id' in campos:
            campos['escala'] = escala_ref.get(campos.pop('template_id'), '?')
        if 'periodo' in campos:
            campos['periodo'] = self.periodos.get(campos['periodo'], '?')
        if acao in ('declarar_falta', 'declarar_folga'):
            campos.pop('tipo', None)

        # Defaults permitidos pelo aval e pelo core.
        # app/core/views_ia.py:522-551,568-585
        defaults = []
        if est.get('periodo_padrao'):
            defaults.append('periodo')
        if est.get('dias_padrao'):
            defaults.append('dias_corridos' if acao == 'lancar_ausencia' else 'dias')
        if acao == 'agendar_ferias' and campos.get('dias_vendidos') == 0:
            defaults.append('dias_vendidos')

        falta = [
            {'template_id': 'escala', 'colaborador': 'pessoa'}.get(k, k)
            for k in r.get('faltando', [])
        ]

        depois = self.contagens()
        mudou = [t for t in antes if antes[t] != depois.get(t)]

        return {
            'acao': acao, 'escolhas': escolhas,
            'pessoa': pessoa_ref.get(colab, None if colab is None else '?'),
            'campos': campos, 'defaults': defaults,
            'falta': falta, 'resposta': r.get('resposta', ''),
            'previa': bool(p), 'motivo': r.get('motivo'),
            'mudou': mudou, 'falhou': servico_falhou, 'fallback': fallback
        }

    def test_prova100(self):
        srv = Ponte(('0.0.0.0', 0), Porta)
        srv.pedidos = Queue()
        th = threading.Thread(target=srv.serve_forever, daemon=True)
        th.start()
        host = socket.gethostbyname(socket.gethostname())
        Path('/troca/endereco.txt').write_text(
            f'http://{host}:{srv.server_port}'
        )
        limite = time.monotonic()+12600
        terminou = False
        try:
            while time.monotonic() < limite:
                try:
                    job = srv.pedidos.get(timeout=5)
                except Empty:
                    continue
                if job is None:
                    terminou = True
                    break

                # Mantém a fixture estável inclusive entre tentativas.
                with transaction.atomic():
                    resultado = self.executar(job)
                    transaction.set_rollback(True)
                job.saida.put({'fim': resultado})
                if resultado['mudou']:
                    self.fail('Contagem de negocio mudou')
        finally:
            srv.shutdown()
            srv.server_close()
            th.join()
        self.assertTrue(terminou)
```

## 2. `prova100_msg.py`

```python
# prova100_msg.py
# BASE, SOURCE e JSONL são fornecidos pelo lançador pelo stdin.

import json
import statistics
import sys
import time
import types
import uuid
from collections import Counter
from unittest.mock import patch

import httpx
from django.db import connection, transaction
from nucleo import diario
from nucleo.models import AtivacaoCliente

# mensageria/nucleo/operador.py:7-12,118-141
operador = types.ModuleType('nucleo.operador')
sys.modules[operador.__name__] = operador
exec(compile(SOURCE, 'operador.py', 'exec'), operador.__dict__)

assert connection.vendor == 'postgresql'
# mensageria/config/settings.py:30-34
# mensageria/nucleo/models.py:4-39
with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute('SET TRANSACTION READ ONLY')
    cli = AtivacaoCliente.objects.only(
        'slug', 'ativo', 'ia_ativa', 'ia_token', 'ia_modelo'
    ).get(slug='juliani')

# mensageria/nucleo/views.py:177-185
assert cli.ativo and cli.ia_ativa and cli.ia_token

diario_mem = []
modelo_real = operador._modelo

LINHAS = [json.loads(s) for s in JSONL.splitlines() if s.strip()]
assert len(LINHAS) == 100
assert {l['n'] for l in LINHAS} == set(range(1, 101))

for l in LINHAS:
    assert set(l) >= {'n', 'frase', 'acao', 'pessoa', 'campos', 'falta'}
    assert not set(l['campos']) & set(l['falta'])

core = httpx.Client(base_url=BASE, trust_env=False, timeout=60)


def post(rota, corpo, limite):
    resta = limite-time.monotonic()
    if resta <= 0:
        raise TimeoutError('prazo pedido')
    r = core.post(rota, json=corpo, timeout=resta)
    r.raise_for_status()
    j = r.json()
    assert 'erro' not in j
    return j


def pedido(frase, limite, medida):
    ident = uuid.uuid4().hex
    queda = False
    torta = False

    # A resposta pública de volta descarta usage.
    # mensageria/nucleo/operador.py:118-141
    def mede_modelo(*args, **kwargs):
        medida['voltas'] += 1
        j = modelo_real(*args, **kwargs)
        u = j.get('usage') or {}
        medida['tokens'].update({
            k: v for k, v in u.items()
            if isinstance(v, int) and k.endswith('_tokens')
        })
        return j

    evento = post('/pedido', {'id': ident, 'frase': frase}, limite)
    while 'fim' not in evento:
        corpo = evento['corpo']
        corpo['resta'] = min(corpo['resta'], limite-time.monotonic())
        resposta = {'id': ident}

        try:
            if corpo['resta'] <= 0:
                ra

[truncado em 20000 de 28783 caracteres]

## 30/12 04:54 · sessao 7b80cec53374 · - · - · origem=Ronald (tmux)

- Mensageria usa exclusivamente `nucleo.ia` e `httpx` para chamar o Haiku. Instrumentar `_modelo` permite obter tokens sem modificar a resposta de `volta`. `mensageria/nucleo/operador.py:118-141`.
- O diário pode ficar em memória. `volta` não grava, e a view registra as quedas HTTP. `mensageria/nucleo/views.py:185-189`.
- A execução deve ficar integralmente sob `bin/trava_teste.sh`, mantendo o descritor da trava aberto até terminar o contêiner. `bin/trava_teste.sh:14-30`, `326-340`.
- Os exemplos 1, 4, 8 e 11 têm incompatibilidades determinísticas com o reconhecimento de campos da cópia. `app/core/intake_operador.py:21`, `27`, `191-198`, `app/core/intake.py:359-373`.

Os detalhes e as alternativas de implementação foram encaminhados ao agente principal.

_8675 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
