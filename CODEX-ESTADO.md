# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 16:08** · publicado em **30/12/2026 16:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 16:08 · sessao 14037555f9ef · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code validar suíte e mutante | onde: app/chamados/tests/test_arquivo_competencia.py:445

- **R-1:** Caso movido para `TransactionTestCase`, com cenário criado no `setUp` e verificação de autocommit. `test_arquivo_competencia.py:439-446`.
- **R-2:** Comparação integral dos registros de chamado, disputa, pergunta e trilha, além da ausência de `CompetenciaArquivada`. `test_arquivo_competencia.py:447-458`.
- **R-3:** Importação pelo caminho pontilhado e chamada efetiva de `operar_arquivo`. `test_arquivo_competencia.py:13,42`.
- **R-4:** Cenário compartilhado, fotografias do banco reutilizadas e asserções repetidas agrupadas. A análise AST confirmou os mesmos 25 casos.

**Linhas compensadas**

| Linhas na base | Consolidação na cópia |
|---|---|
| 99–102, 137–138, 163–164, 218–219 | Verificações agrupadas, com os mesmos valores esperados. |
| 265–269, 286–305 | Fotografias reutilizadas por `foto()`, na linha 26. |
| 335–337 | Contextos unidos na linha 334. |
| 380–387, 416–445 | Verificações de competências, respostas e permissões agrupadas. |

**Mutante RED:** retirar `transaction.atomic(durable=aplicar)` e desindentar seu corpo em `app/chamados/services/competencia_trancada.py:241`. A trava da linha 242 passa a executar em autocommit, provocando erro antes da falha de trilha esperada na linha 455 do teste. Essa conclusão decorre da leitura do código. Execução do mutante [nao verificado].

**Conta final:** 69 linhas adicionadas − 69 removidas = **zero**. Produto: zero linhas. Diff na cópia, sem commit. [nao verificado]

AST válida. Suíte e banco não executados, conforme solicitado. [nao verificado]

## 30/12 16:07 · sessao 7be3d4bb175f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir os seis contra-exemplos | onde: CLAUDE.md:166-171

**Os quatro pontos da volta**

1. **B1 — Origem fechada.** O PK guardado acompanha a pergunta após transferência, no C6 avulso, lote e créditos. `app/chamados/juizes.py:1208-1241`, `app/chamados/services/raiox.py:169-177`.
   - **BLOQUEIA:** pergunta anteriormente calada pela tranca financeira não entra no alcance do arquivo. Transferir o colaborador para empresa sem tranca pode fazê-la reaparecer. `app/chamados/services/competencia_trancada.py:265-274`, `app/colaboradores/views.py:1599`, `app/chamados/juizes.py:1230-1241`.
2. **B2 — Origem fechada dentro da mesma empresa.** `app/chamados/services/competencia_trancada.py:196-205`.
   - **BLOQUEIA:** durante o encerramento em processo separado, uma transferência permite que outra empresa capture o mesmo chamado ainda vivo. A exclusão consulta somente arquivos da empresa atual. `app/colaboradores/views.py:1599,1634`, `app/chamados/services/competencia_trancada.py:196,443-449`.
3. **B3 — Reabertura direta recusada.** `app/chamados/models.py:158-164`.
   - **BLOQUEIA:** [nome] pode mudar um chamado arquivado de fechado para resolvido, substituindo a via por `admin`. A devolução mensal perde esse chamado. Exemplo produzido pelo registro de batida fora da escala leve. `app/api/views_core.py:712-732`, `app/chamados/catalogo/motor.py:151-159`, `app/chamados/models.py:511-515`, `app/chamados/services/competencia_trancada.py:399-405`.
4. **B4 — Cascata direta corrigida.** Os sinais do pai, regularização, materialização, filho e retorno têm guardas. `app/chamados/signals.py:32,143,167,224,388`, `app/chamados/services/becos.py:22`.
   - **BLOQUEIA:** numa disputa mista, validar a pergunta mais nova fecha pelo motivo `veredito`, pois a antiga está calada pelo arquivo. Esse fechamento ordinário retoma regularizações anteriormente impedidas. `app/chamados/tests/test_arquivo_competencia.py:144-177`, `app/chamados/services/materializacao.py:2362-2379`, `app/chamados/signals.py:143-158`, `app/chamados/services/regularizacao_ext.py:117-125,214-228`.

**Devolução e atomicidade**

5. **BLOQUEIA:** chamado `aberto` ou `registrado` retorna como `em_analise`. O registrado passa inclusive pelo filtro de cobrança da fila. `app/chamados/catalogo/motor.py:25-30,114`, `app/chamados/services/painel.py:183-184`.
   - Via e carimbo são limpos, urgência restaurada, atualização renovada. A relavra altera três campos da pergunta. `app/chamados/models.py:275-301,365-368`, `app/chamados/veredito_lavrado.py:283-289`.
   - Disputa limpa os cinco campos do fechamento quando o fio volta a viver. `app/chamados/models.py:2741-2746`.
6. **BLOQUEIA:** arquivo e trilha confirmam antes do disparo. Uma queda nesse intervalo ou entre chamados deixa o mês parcialmente encerrado. `app/chamados/services/competencia_trancada.py:283-292,313-326`. Retomada automática [nao verificado].

**Demais verificações**

- **Ordem dos sinais:** na porta mensal, via do chamado e motivo da disputa são atribuídos antes do `save`. Caminhos ordinários continuam gravando seus próprios motivos, como no B4. `app/chamados/models.py:290,348,2442-2449`.
- **Transação curta:** a porta mensal pula a recusa antecipada. A reconferência continua dentro da trava, com o `atomic` interno. `app/chamados/models.py:2301-2304,2353-2388`.
- **Fila 1 — Custo:** Central e Resolver compartilham os créditos. O aplicativo agrupa a leitura, mas leitores avulsos ganham uma consulta aos arquivos por pergunta. A gaveta consulta por empresa. `app/chamados/services/raiox.py:169-176`, `app/chamados/services/resolver.py:51`, `app/chamados/services/pergunta_no_app.py:71-72`, `app/chamados/juizes.py:1211`, `app/chamados/views_arquivar.py:256-259`. Tempos [nao verificado].
- **Folha:** a porta mensal não chama a reabertura financeira. O B4 conserva caminho indireto para batidas e recálculo. `app/chamados/services/competencia_trancada.py:288-292`, `app/ponto/services/fechamento.py:1832-1837`, `app/ponto/registro_batida.py:228-236`. Alteração efetiva de folha, retrato e TXT [nao verificado].
- **Migration:** tabela nova, FK e unicidade. A alteração do campo existente acrescenta uma opção, mantendo seu tamanho. Cron desnecessário para criá-la. Duração das travas [nao verificado]. Reverter a migration depois de utilizada perde o alcance gravado. `app/chamados/migrations/0066_competencia_arquivada.py:6-21`.
- **Fila 2 — Pouso:** código novo com modelo antigo pode falhar na importação tardia; parcial novo com rotas antigas falha ao resolver a URL. `app/chamados/services/competencia_trancada.py:37`, `app/ponto/services/fechamento.py:1812`, `app/templates/chamados/partials/_busca_arquivados.html:9`. Recarga efetiva das três cascas [nao verificado].
- **Outros leitores:** ficha do colaborador, vigia de cluster, tarefa do dia e Resolver do calendário. `app/colaboradores/services/ficha.py:166`, `app/ponto/services/cluster_espurio.py:104,145`, `app/chamados/services/tarefa_do_dia.py:551`, `app/ponto/services/veredito_celula.py:534`.

Os dois arquivos iniciais não existem na cópia [nao verificado]. Usei os anexos fornecidos e conferi o código presente. Execução dos testes e incidência dos novos contra-exemplos em produção [nao verificado]. [nao verificado]

## 30/12 16:05 · sessao 2df882257750 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: distinguir decisão na própria competência | onde: app/templates/folha/gestao.html:58

**1. O ponto anterior está fechado.**

- Duas decisões seguidas recebem seções distintas, com a contagem atualizada após cada releitura. `app/templates/chamados/partials/_js_resolver_gaveta.html:75`, `:219`.
- Releitura que falha preserva a seção e a contagem original para a nova tentativa. `app/templates/chamados/partials/_js_resolver_gaveta.html:82`, `:99`.
- Gaveta trocada durante a gravação preserva a referência antiga. A marca é aplicada antes da verificação de visibilidade. `app/templates/chamados/partials/_js_resolver_gaveta.html:72`, `:252`.
- O coletivo também conserva a seção original, inclusive na troca de plantão. `app/templates/chamados/partials/_js_resolver_gaveta.html:230`, `:378`, `:405`.

**2. BLOQUEIO 1. A correção elimina uma marca legítima.**

Contraexemplo pela porta de produção:
- Abrir dezembro com zero casos e um dia pendente no próprio espelho. O calendário oferece decisões independentemente da contagem da Resolver. `app/chamados/views_resolver.py:571`, `app/colaboradores/services/calendario.py:100`.
- Decidir «Não trabalhou (falta)» em 16/12. A porta grava a ausência e devolve sucesso. `app/templates/ponto/partials/_veredito_dia.html:61`, `app/ponto/services/veredito_celula.py:654`, `app/ponto/views.py:3692`.
- Se a releitura continua com zero casos, a condição nova impede a marca. O item 9 do aval exige a marca após decidir. `app/templates/folha/gestao.html:58`, `app/docs/CORTES.md:3785`.

É uma regressão da volta, conforme `CLAUDE.md:166`. Execução no navegador [nao verificado].

**3. Outros pontos da tela.** Os blocos e as colunas compartilham a mesma marca, identificada por pessoa e competência. Não encontrei outra implementação independente. `app/templates/folha/gestao.html:51`, `app/templates/folha/_gestao_colunas.html:18`, `app/templates/folha/_gestao_lista.html:36`.

**4. Comparação dos testes.** [nao verificado]

- Sul no lugar de Norte fortalece a prova contra o uso de `empresas[0]`, preservando as verificações anteriores. `app/chamados/tests/test_resolver_gaveta.py:153`, `app/colaboradores/queries.py:92`.
- A marca imediatamente após a releitura ganhou uma verificação temporal. As verificações de erro e console foram preservadas no método extraído. `app/folha/tests/test_smoke_gestao_folha.py:627`, `:694`.
- **FILA 1:** saiu a cobrança na própria competência. Entraram cobrança e decisão na competência anterior, ambas partindo de zero. A condição nova mascara uma eventual falha específica na classificação da cobrança. `app/folha/tests/test_smoke_gestao_folha.py:727`, `:755`.
- Filas 2 e 3 da leitura anterior permanecem registradas. Revalidação nesta volta [nao verificado].

Suíte e defeitos plantados [nao verificado]. [nao verificado]

## 30/12 16:05 · sessao cd871cc882e4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir a conferência do quadro, o alerta histórico e o aceite vazio | onde: app/chamados/services/acoes_chamado.py:35

**1. Quadro que muda enquanto a pessoa lê**

- Retirada e devolução mudam os IDs de pé e invalidam os três atos. `app/chamados/services/acoes_chamado.py:39,307`
- Batida nova agregada muda o contexto sob a mesma trava do colaborador. O ato antigo é recusado. `app/ponto/services/geofence.py:358–367`, `app/chamados/services/fio.py:977–990`
- **Bloqueio 1.** Transferir a pessoa muda o posto mostrado, mas conserva a assinatura. Os três atos podem gravar sobre quadro desatualizado. `app/colaboradores/views.py:1693–1706`, `app/chamados/services/resolver_caso.py:450`, `app/chamados/services/acoes_chamado.py:35–41`
- Outro contraexemplo da mesma classe é inverter Entrada/Saída pelo Espelho. O tipo apresentado muda e a assinatura permanece. `app/ponto/views.py:3513`, `app/ponto/services/flip_batida.py:75–83`

**2. Recorte e pendências anteriores**

- O diff fornecido retirou o evento de troca de posto. O evento antigo de edição do próprio posto permanece. `app/ponto/signals.py:330–348`
- B1 corrigido na leitura do código. O quadro e a assinatura usam a mesma lista de batidas. `app/chamados/services/resolver_caso.py:215,444–464`
- B2 teve a regressão retirada. B3 e B4 permanecem na peça de reavaliação, junto do contador `recusados_mudou`. `app/colaboradores/services/colaborador.py:169–178`, `app/ponto/services/geofence.py:433–461`, `app/ponto/management/commands/reconciliar_geofence.py:45–48`

**3. Atos e trilha**

- Aceitar encerra o chamado inteiro, conservando as batidas. Com advertência, grava também a advertência baseada no contexto original. `app/chamados/services/acoes_chamado.py:239–290`
- Recusar transmite o ID escolhido, confere o pertencimento, retrata somente aquela batida e encerra o chamado. A nota e as auditorias identificam a escolhida e quantas ficaram aceitas. `app/templates/chamados/partials/_js_resolver_gaveta.html:309–318`, `app/chamados/services/acoes_chamado.py:331–365`
- A prova da vigésima exige exatamente a batida das 07:13, 513 m e outras 32 aceitas, em duas larguras. Execução [nao verificado]. `app/core/tests/test_smoke_resolver_portas.py:338–385`
- **Bloqueio 2.** O alerta obsoleto desaparece do quadro, mas sua frase continua sendo gravada na recusa. Existe comando que carimba essa obsolescência. `app/chamados/services/resolver_caso.py:196`, `app/chamados/services/acoes_chamado.py:343–352`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:49–52`
- **Bloqueio 3.** Retirar todas pelo Espelho permite reabrir a gaveta com zero batidas de pé. O botão ainda diz “Aceitar a batida” e permite inclusive advertência. `app/ponto/views.py:3530–3540`, `app/chamados/services/resolver_caso.py:216–224`, `app/chamados/services/acoes_chamado.py:244–286`

**4. Juiz, leitores e custo**

- Distância, raio e classificação vêm das funções da casa. O JavaScript desenha os valores recebidos. `app/chamados/services/resolver_caso.py:188–209`, `app/static/js/geo-colab-map.js:112–144`
- Os dois postos aparecem quando os nomes diferem. **Fila 1:** casos legados sem alerta perdem a frase histórica, e postos homônimos não são distinguidos. Ocorrência real [nao verificado]. `app/templates/chamados/partials/_resolver_pessoa.html:77–88`
- `contexto_visto` conserva o valor anterior fora dos dois módulos GPS. A exceção e os órfãos normais conservam suas assinaturas. `app/chamados/services/acoes_chamado.py:35–41`, `app/chamados/views_resolver.py:673`, `app/chamados/models.py:4658–4676`
- O fio e o detalhe também usam a porta de recusa. A Folha compartilha a gaveta e seu JavaScript. `app/chamados/views.py:600–604`, `app/chamados/services/fio.py:988–990`, `app/templates/folha/gestao.html:33`
- Uma consulta em lote de batidas e outra de alertas. O teste compara a quantidade de consultas entre 3 e 33 batidas. Tempo real [nao verificado]. `app/chamados/services/resolver_caso.py:196,444`, `app/chamados/tests/test_resolver_gaveta.py:71–90`
- **Fila 2.** Entre merge e recarga, processo antigo lendo template novo pode apresentar quadro vazio com atos antigos. Assinaturas GPS de versões diferentes também divergem. Reprodução [nao verificado]. `bin/deploy.sh:2–12`, `app/templates/chamados/partials/_resolver_pessoa.html:77–90`

Classificação pelo PRINCÍPIO de `CLAUDE.md:166–171`. Execução dos testes e frequência das corridas [nao verificado]. [nao verificado]

## 30/12 15:59 · sessao c66084ea67bb · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/views_resolver.py:614

- **R-1.** Sonda retém o GET do htmx e confere quantidade, método e rota. Conferência do console preservada. `app/core/tests/test_smoke_resolver.py:135,271,353`.
- **R-2.** CNPJ visível exclusivo da classe do navegador. `app/core/tests/test_smoke_resolver_portas.py:1090`.
- **R-3.** Quadro condicionado à existência de casos vivos. Teste revisita a HE decidida com zero casos. `app/chamados/views_resolver.py:614`, `app/chamados/tests/test_resolver_gaveta.py:129`.
- **R-4.** Diff restrito aos quatro arquivos citados.

**Teto cumprido:** 2/3 linhas de produto e 20/20 de teste, contando adições e remoções. [nao verificado]

**Defeitos a plantar**

1. Retirar `hx-trigger="load"`. Pega o smoke de HE pela contagem de pedidos.
2. Retirar `and casos` da condição. Pega `test_falha_do_quadro_nao_entra_na_abertura_nem_na_decisao`.

Sintaxe Python e `git diff --check` conferidos. RED, mutantes, navegador e JavaScript [nao verificado]. Suíte e banco reservados ao Code. [nao verificado]

PERGUNTAS DE LEI: 0.

## 30/12 15:59 · sessao 899cdfd5bd4d · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/templates/folha/gestao.html:58

### Entrega

- **R-1.** A marca exige que a seção anterior tivesse casos. A autoridade é `data-total-casos`, lida antes de substituir a seção. `app/templates/folha/gestao.html:58`, `app/templates/chamados/partials/_js_resolver_gaveta.html:72`.
- **R-2.** Teste de dezembro navega para novembro, decide uma falta com sucesso e confere zero casos e ausência da marca em dezembro. `app/folha/tests/test_smoke_gestao_folha.py:748`
- **R-3.** Visibilidade da marca conferida no evento de releitura, antes da carga do espelho. `app/folha/tests/test_smoke_gestao_folha.py:694`
- **R-4.** `STATIC_ROOT` restaurado nas duas classes. `app/folha/tests/test_smoke_gestao_folha.py:623`, `:785`
- **R-5.** O teste usa Ana, da empresa Sul, com corte diferente da primeira empresa da lista. `app/chamados/tests/test_resolver_gaveta.py:153`
- **R-6.** Diff restrito aos três arquivos autorizados, conforme `git status --short`.

### Teto da fatia inteira

| Categoria | Linhas novas | Teto |
|---|---:|---:|
| Produto¹ | 151 | 200 |
| Testes | 300 | 300 | [nao verificado]

¹ Contagem fornecida de 151, com acréscimo de zero nesta volta. Conferência pelo `git diff --numstat 8ff1c7e82b^`.

### RED e três mutantes a plantar

| Mutante | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Retirar `secao.dataset.totalCasos !== '0'` | `test_conversa_cobranca_e_resposta_incerta_com_zero_nao_marcam`, linha 749 |
| Retirar `pintarResolvidos()` da releitura | `test_nome_abre_resolver_na_competencia_e_marca_ultima_decisao`, linha 698 |
| Trocar `colab.empresa` por `empresas[0]` | `test_folha_usa_competencia_da_pessoa_sem_filtros`, linha 161 |

**RED por leitura da BASE.** A decisão no espelho conserva a seção e a competência originais. O sucesso seguido de zero casos satisfazia a condição anterior e pintava indevidamente a marca. `app/templates/chamados/partials/_js_resolver_gaveta.html:218`, `:233`, `:61`; `app/templates/folha/gestao.html:58`.

Diff entregue na cópia, sem commit. `git diff --check` e análise sintática Python concluídos. Suíte, navegador, RED executado e mutantes [não verificado]. [nao verificado]

## 30/12 15:55 · sessao 958a8493337c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte | onde: app/chamados/tests/test_arquivo_competencia.py:276

Diff pronto na cópia. `git diff --check` e análise sintática dos 15 arquivos passaram. Homologação dos testes pela sessão [nao verificado]. [nao verificado]

## J-1 a J-7

- **J-1:** aplicadas as seis trocas e fechada uma sétima entrada pela Defesa 1, que poderia reconciliar o chamado-pai durante o arquivamento. `app/chamados/signals.py:32`.
- **J-2:** prova com duas regularizações confirmadas, sinais reais e execução dos callbacks. Compara todas as batidas, regularizações e itens antes do arquivo e após a devolução. Confere a retomada pelo fechamento comum. `app/chamados/tests/test_arquivo_competencia.py:276`.
- **J-3:** alcance ativo impede captura do chamado por outro mês da empresa. `app/chamados/services/competencia_trancada.py:196`.
- **J-4:** seletor individual recusa a reabertura e manda devolver o mês. A devolução mensal usa `ch.reabrir(humano=True)`, porta distinta de `transicionar`. `app/chamados/models.py:163`, `app/chamados/services/competencia_trancada.py:408`.
- **J-5:** alcance das perguntas consultado em lote pelo C20, com os leitores adaptados. `app/chamados/juizes.py:1208`, `app/chamados/services/carga_pergunta_viva.py:88`, `app/chamados/services/raiox.py:169`.
- **J-6:** corrigidos os dublês dos quatro testes C7, dos dois OS6 e a instrumentação do teste ORM C4. Esperados preservados. `app/chamados/tests/test_e4b_c4v14_memoria.py:67`, `app/ponto/tests/test_os6_turno_aberto_saida.py:338`, `app/chamados/tests/test_e4b_c4_orm.py:57`.
- **J-7:** quatro selos atualizados. A leitura adicional em `carga_pergunta_viva.py` recebeu permissão nominal. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360`, `app/chamados/tests/test_e2_tarefa_do_dia.py:1296`, `app/ponto/tests/test_contract_juiz_fechamento.py:20`, `app/ponto/tests/test_contract_competencia_nao_e_mes_civil.py:51`.

## Caminhos conferidos no J-1

| Caminho | Tratamento |
|---|---|
| Retomada direta da regularização | Guarda em `app/chamados/signals.py:143`. |
| Materialização S144 | Guarda em `app/chamados/signals.py:167`. |
| Fechamento pelo beco | Guarda em `app/chamados/services/becos.py:22`. |
| Filho encerrado acordando o reconciliador | Guarda em `app/chamados/signals.py:388`. |
| Devolução emitindo evento de célula | Via anterior conferida em `app/chamados/signals.py:202` e `:224`. |
| Defesa 1 reconciliando o pai | Sétima entrada fechada em `app/chamados/signals.py:32`. |
| Resolver S143 | Guarda mensal existente em `app/chamados/services/disputa_emissao.py:2192` e `:2275`. |
| Cartório síncrono | Escopo calado em `app/chamados/services/competencia_trancada.py:307` e `:389`. |
| Evento da pergunta após relavra | Os campos gravados pela relavra ficam fora dos campos que acordam o evento. `app/chamados/veredito_lavrado.py:285`, `app/chamados/signals.py:286`. |

## RED-CERTO

Resultados esperados na BASE e mutantes para a sessão certificar.

| Prova | RED esperado e mutante |
|---|---|
| J-2, `test_arquivo_competencia.py:276` | Regularização materializada indevidamente ou disputa encerrada pelo beco. Retirar a guarda de `signals.py:143` ou de `becos.py:22`. |
| J-3, `test_arquivo_competencia.py:103` | PK presente no alcance de outubro. Retirar a exclusão de alcance ativo em `competencia_trancada.py:204`. |
| J-4, `test_arquivo_competencia.py:220` | POST permite reabrir. Retirar a recusa de `models.py:163`. |
| J-5, `test_arquivo_competencia.py:144` | Pergunta reaparece após a transferência. Retirar a leitura do alcance ativo em `juizes.py:1208`, ou reverter individualmente as adaptações dos leitores. |

Execução dos REDs e mutantes [nao verificado].

## Teto

Medido por `git diff --numstat` contra `d66e75c59c48ae0cccdd426910a976f46eb657ed`, em `app`, excluindo `app/docs/`.

| | BASE | Final | Teto |
|---|---:|---:|---:|
| Produto, incluindo migration | 385 | **407** | 422 |
| Testes | 500 | **579** | 579 | [nao verificado]

J-8 reservado à geração pela sessão. Entrega sem commit. [nao verificado]

LEI-AKITA: origem=signals.py, competencia_trancada.py, models.py e juizes.py, testemunha=dias_trancados, RED=test_arquivo_competencia, quem-mais-le=Central, gaveta, aplicativo, raio-x e reconciliador, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 30/12 15:51 · sessao 2b57e7e5705c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suíte | onde: app/chamados/services/resolver_caso.py:215

Diff pronto na cópia, sem commit. [nao verificado]

- **H-1:** `contexto_visto` recebe as batidas e consulta o banco somente quando o argumento é `None`, preservando a ordem dos IDs. `app/chamados/services/acoes_chamado.py:35`
- **H-2:** A marca usa as mesmas batidas do quadro e dos botões, eliminando a segunda consulta. `app/chamados/services/resolver_caso.py:215`
- **H-3:** Novo teste intercala retirada e devolução pelas portas reais, confere a quantidade exibida e verifica a rejeição dos três atos sem gravação. `app/chamados/tests/test_resolver_atos.py:223`
- **H-4:** O contra-exemplo já está coberto por `test_aceitar_as_oito_batidas_distintas_do_chamado`, que usa a marca da gaveta e verifica o fechamento. `app/chamados/tests/test_resolver_decide.py:98`

**RED e mutante:** retirar o argumento `batidas` da chamada em `resolver_caso.py:215` restaura a segunda consulta. O teste deve falhar na exigência de rejeição do ato (`test_resolver_atos.py:253`). Execução [nao verificado]. [nao verificado]

**Contagem contra `d2ef28504c`**, medida por `git diff --numstat`:

| | Antes | Agora | Acréscimo | Teto |
|---|---:|---:|---:|---:|
| Produto | 109 | 111 | 2 | 6 |
| Teste | 109 | 134 | 25 | 25 | [nao verificado]

Sintaxe e `git diff --check` conferidos. Certificação da suíte pendente. [nao verificado]

LEI-AKITA: origem=app/chamados/services/acoes_chamado.py::contexto_visto, testemunha=_batidas_de_pe, RED=test_resolver_atos, quem-mais-le=fio e views_resolver, juizes novos=0, padrao=Single Source of Truth

## 30/12 15:50 · sessao 44b6b924eef3 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · leitura · origem=Code

RESUMO: achado | cabe sim | proximo: passo 1 depois da VINCULAR-UI | onde: app/escala/views.py:362

A conta de linhas é estimada, com margem nos dois passos. O arquivo `x_1_aval.txt` e os metadados Git não estão na cópia. Usei o aval transcrito no pedido. Hash [nao verificado].

## 1. Caso de origem

- Hoje a escala vazia pertence à lista inicial. Se for filha, estará dentro do grupo da mãe. `app/escala/views.py:324-346,362`
- A ordenação é por `tipo_ciclo, codigo`, com a raiz antes das filhas. Não existe ordenação por quantidade de pessoas. A posição exata da primeira vazia de produção depende dos códigos [nao verificado]. `app/escala/views.py:147-152`
- A opacidade `.5` apaga visualmente a raiz vazia e a filha vazia. `app/templates/escala/_tipos_resultado.html:4,35`
- Hoje inexiste o botão 6x1. Escolher posto A reduz o contador de três para dois. Clicar no dois abre o painel com essas duas pessoas. `app/escala/views.py:260-263,361-371`
- Esse painel ainda não oferece PDF. `app/templates/escala/_tipos_resultado.html:108-124`

## 2. Leitores e endereços

- Configurações abre `/escala/tipos/` sem parâmetros. `app/templates/core/config/hub.html:51`, `app/config/urls.py:29`, `app/escala/urls.py:12`
- O formulário e os campos universais montam `praca`, `posto`, `q`. `app/templates/escala/tipos_lista.html:69-71`, `app/templates/core/_filtro_campos.html:75,84,141-144`
- A caixa e o seletor locais acrescentam `so_em_uso=1` e `fora_carga=1`. `app/templates/escala/tipos_lista.html:73-82`
- Os contadores da raiz e da filha acrescentam `painel=<id>` ao recorte existente. A view monta o recorte. `app/templates/escala/_tipos_resultado.html:24-26,48-50`, `app/escala/views.py:395-397`
- Os chips e Limpar também montam endereços. `app/core/filtro.py:248-262,302-312`
- Wizard, cópia e exclusão devolvem a rota da lista. `app/escala/views_wizard.py:142,158`, `app/escala/views.py:481-511`
- O JSON de colaboradores por escala lê o mesmo recorte. `app/escala/views.py:454-465`
- Testes com `painel-escala` em `app/escala/tests/test_o122_etapa2_clique.py:46,128`.
- Testes com `so_em_uso` em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:239,330,343,351,1117` e `app/escala/tests/test_escopo_do_supervisor.py:145`.

## 3. Volta do wizard e da cópia

- Criação e edição recebem o objeto salvo e apontam para a lista sem parâmetros. `app/escala/views_wizard.py:132,156-158`
- No drawer, o HTMX recebe 204 com toast. O JavaScript recarrega o endereço em que estava. Trocar somente a string do endereço seria insuficiente. `app/core/respostas.py:176-191`, `app/templates/escala/tipos_lista.html:165-169`
- A cópia descarta o objeto retornado por `copiar_tipo`, embora o serviço o devolva. `app/escala/views.py:480-481`, `app/escala/services/cadastro_tipo.py:505-522`
- Proposta mínima: retorno de sucesso `?uso=todas&destacar=<id>#escala-<id>` ou âncora da filha. Wizard usa o `redirect_htmx=True` existente. Ajustar o recarregamento antigo para respeitar HX-Redirect. `app/core/respostas.py:152,176-191`, `app/templates/escala/_tipos_resultado.html:4,34`
- Reusar `destacados`, que já colore a linha e abre a árvore. Validar o ID no catálogo visível. O endereço de retorno limpa os filtros que esconderiam a escala. `app/escala/views.py:344,360-371`

## 4. Definições e fontes únicas

| Definição | Situação atual |
|---|---|
| Modelo | Um campo `tipo_ciclo`, sete escolhas: 12x36, 6x1, 5x2, semanal, 24x48, personalizado, intermitente. Os quatro últimos são Outros. `app/escala/models.py:82-99,173-177` |
| Em uso / sem ninguém | Uma leitura dos vínculos do dia, uma contagem por escala e dois pontos que aplicam `so_em_uso` à lista. `app/escala/views.py:214-321,335,361,411` |
| Mãe / filha | Uma FK `template_pai`. Raiz tem pai nulo. A distinção é usada para texto, árvore e exclusão. `app/escala/models.py:203-210`, `app/escala/views.py:156-168,324-346,495-496` |
| Carga | Uma origem de carga nominal, um julgamento e uma obtenção em lote da régua. A apresentação aparece na raiz e na filha. `app/escala/models.py:45-72,1008-1073`, `app/core/regua_cct.py:303-337`, `app/templates/escala/_tipos_resultado.html:18-20,44-46` |

O botão Outros deve também absorver eventual valor legado desconhecido, para fechar a partição. Existência desse dado [nao verificado]. Lei L1, `app/docs/LEIS-UI.md:12`.

A pílula existente da raiz lê o desenho do turno. Sua cor ainda lê `tipo_base`. Nenhum dos dois deve definir o novo botão de modelo. `app/templates/escala/_tipos_resultado.html:8-13`

## 5. Filtro universal

Hoje a carga entra por `_filtro_tipos`, depois de `cfiltro.ler`. O corte usa `fora_ids`, produzido pelo julgamento geral ou pela presença de ativos afetados no posto. Chips, endereço e limpeza acrescentam esse campo localmente. `app/escala/views.py:101-108,306-313,375-403`

Proposta:

- Declarar `modelo`, `uso` e `fora_carga` em `CAMPOS_OPCIONAIS`, com leitores da tela. Aceitar `so_em_uso=1` na entrada como apelido de Em uso. `app/core/filtro.py:37,70-74`
- Aplicar os campos ao catálogo enriquecido com os grupos da leitura existente. Reusar o recorte e a busca de `_pessoas_por_tipo`. `app/core/filtro.py:171-198`, `app/escala/views.py:260-321`
- Levar os valores no formulário e devolver barra e controles ativos por OOB, junto com a lista. `app/templates/core/_filtro_universal.html:6-7`, `app/templates/core/_filtro_ativos.html:9-26`
- A prova de isolamento é `_campos(leitor)` e `campos_exatos`. Os campos opcionais só participam quando a tela declara seu leitor. Há precedente testado para setor e peça. `app/core/filtro.py:70-71,182`, `app/core/tests/test_contract_filtro_universal.py:350-380`

## 6. Números e consultas

- A fonte é o dicionário de pessoas por escala. Calcular, em memória, contadores de pessoas por modelo e contadores de escalas por uso. Cada botão considera todos os filtros, exceto a dimensão do próprio quadro. `app/escala/views.py:315-321,361`, `app/docs/LEIS-UI.md:12-21`
- Em uso significa presença no recorte geográfico. Conservar a máscara geográfica antes da busca textual, respeitando a seleção de ativos já feita quando há filtro de carga. `app/escala/views.py:222-223,260-263`
- A mãe apenas contextual fica fora dos contadores. O modelo de uma filha vem do seu próprio campo. `app/escala/views.py:335-346`, `app/escala/models.py:173`
- Sem modelo aceso, cada pessoa pertence a um único vínculo escolhido para o dia e a uma das quatro classes. Assim a soma fecha. Com modelo aceso, os números das alternativas podem superar o total da lista atual. `app/escala/alimentacao.py:340-376`
- O dado raspado fecha em 370 + 150 + 46 + 11 = 577 pessoas e 202 + 212 = 414 escalas. Conferência independente de produção [nao verificado].

Consultas de dados, excluída a casca:

| Caminho | Teto existente | Proposto |
|---|---:|---:|
| Lista e HTMX | 7 + 1 de carga | Igual |
| DP | 8 + 1 de carga | Igual |
| JSON normal / textual | 5 / 6 | Igual |

Teto selado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:822-878`. A leitura comum tem seis consultas identificáveis e pode chegar a sete pelo carregador de vínculos. `app/escala/alimentacao.py:54-83,111-170,340-376`

O supervisor acrescenta consultas de escopo. Há selo de crescimento constante. O total efetivo de abertura em produção [nao verificado]. `app/escala/views.py:225-228`, `app/escala/tests/test_escopo_do_supervisor.py:397-442`

## 7. Excluir

A precedência atual, da primeira trava para a última, é:

| Trava | Palavra na linha | Fonte |
|---|---|---|
| `editavel=False` | Do sistema | `app/escala/views.py:493-494` |
| Pai nulo | É raiz | `app/escala/views.py:495-496` |
| Vínculo ativo | Em uso em outro posto ou data | `app/escala/views.py:497-499` |
| Vínculo inativo | Tem histórico | `app/escala/views.py:500-505` |
| Filho existente | Tem filhas | `app/escala/views.py:506-507` |

- Hoje a lista repete parcialmente a regra em três condições, usando vínculos e filhos do catálogo recortado. A ação confere referências globais. `app/templates/escala/_tipos_resultado.html:53-56`, `app/escala/views.py:147-152,488-511`
- Extrair a classificação na ordem acima, incluindo os números necessários às mensagens atuais. Lista e ação chamam a mesma função. Anotar as referências globais na própria consulta do catálogo. `app/docs/LEIS-UI.md:23-29`
- A confirmação continua no `hxConfirm` existente. `app/templates/escala/_tipos_resultado.html:54`
- Das 212 vazias de produção, 115 têm histórico e 39 são excluíveis, conforme o dado fornecido. Distribuição das demais por trava e sobreposição [nao verificado].

## 8. Gaveta

- `abrirDrawer(titulo,url,larg,onload,htmlPronto)` já existe nas duas cascas de templates. Faz fetch, processa HTMX e descarta respostas atrasadas. `app/templates/core/_drawer_generico.html:13-45`, `app/templates/base.html:406`, `app/templates/base_app.html:154`
- Exemplos de uso em benefícios, férias e uniformes. `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/ferias/lista.html:81`, `app/templates/colaboradores/uniformes/lista.html:20,44`
- Esc fecha a gaveta, depois de eventual lightbox. O foco precisa ser devolvido pelo acionador, como no exemplo dos supervisores. `app/templates/core/_drawer_generico.html:87-101`, `app/templates/core/partials/_supervisores_script.html:312-316,575,713-718`
- O endereço legado `?painel=<id>` abre a gaveta na carga da página, com o recorte ativo. `app/escala/views.py:365-371`
- A ficha é `colaboradores:detalhe`, sujeita a login e `ver_cadastro`. O link deve aparecer para quem já passa nessa porta. `app/colaboradores/urls.py:31`, `app/colaboradores/views.py:578-588`, `app/colaboradores/mixins.py:348-365`
- Pela L-111 saem o aside `painel-escala`, `painel-escala-titulo`, os grupos `painel-tipo-*`, `grupos_painel`, o WeakMap `estadosPainel` e o ouvinte `beforeSwap` específico do painel. Preservar a memória dos grupos abertos e `afterSwap`. `app/templates/escala/_tipos_resultado.html:108-124`, `app/templates/escala/tipos_lista.html:94-137`, `app/docs/LEIS.md:139`
- Os nomes soltos das escalas inalcançáveis passam ao mesmo leitor da gaveta. `app/templates/escala/_tipos_resultado.html:81-94`

## 9. PDF

- O botão da casa recebe `pdf_href`, desenha SVG e o rótulo PDF, com ajuda no title. `app/templates/core/_btn_pdf.html:34-37`
- O desenho do relatório vem de `core/relatorio_pdf.py`, com A4, tabela, título, contagem e chips no cabeçalho. `app/core/relatorio_pdf.py:33-94`
- Gaveta e PDF recebem a mesma projeção ordenada de `_pessoas_por_tipo`. Por escala, agrupar por posto. No recorte inteiro, agrupar por escala. Para a busca de pessoa, conservar os IDs individuais encontrados. `app/escala/views.py:214-321`
- Usar rótulos dos filtros nos chips e `Content-Disposition: attachment`. Exemplo da casa em `app/core/views_painel_campo.py:197-216`.
- Supervisor passa pelo mesmo `vinculos_visiveis` e pela conferência do vínculo escolhido no dia. Isso vale igualmente para endereço direto da gaveta e do PDF. `app/escala/views.py:219-228`, `app/escala/escopo.py:8-25`

## 10. Processo antigo entre merge e recarga

- O template novo pode ser lido enquanto o processo conserva as views e URLs antigas. Uma rota nova escrita diretamente em `{% url %}` pode dar `NoReverseMatch`. `app/config/settings/base.py:72-76`, `app/docs/INFRA.md:74-94`
- Passo 1 deve preservar a entrada antiga durante esse intervalo, inclusive sua guarda de exclusão e o retorno HTMX antigo. Contexto novo ausente não pode liberar a lixeira. `app/templates/escala/_tipos_resultado.html:53`, `app/core/respostas.py:176-191`
- Passo 2 pode usar a rota existente com formato gaveta/PDF, ou receber os endereços pelo contexto novo. Evitar reversão de rota nova pelo template no processo antigo. `app/escala/urls.py:12`, `app/escala/views.py:352`
- `saas_ui` tem a rota. `saas_core` possui API e saúde. Mensageria tem seu próprio conjunto de URLs. Quebra direta da tela nessas duas últimas [nao verificado]. `app/config/urls.py:29`, `app/config/urls_core.py:4-6`, `mensageria/config/urls.py:10-17`
- O deploy recarrega as três cascas juntas. O ensaio velho/novo deve anteceder o pouso. `bin/deploy.sh:335-339`, `.claude/skills/raias-e-pouso/SKILL.md:18-19`

## 11. Testes atuais que mudam [nao verificado]

Referências abaixo relativas a `app/escala/tests/`.

| Arquivo | Afirmações afetadas |
|---|---|
| `test_o122_etapa1_barra_em_tipos.py:60-64,93,148` | Dois atalhos, sete pílulas, SVGs adicionais, Cadastro x realidade dentro da barra. Preservar a comparação de estilo do atalho Nova escala. Item 1. |
| `test_o122_etapa2_filtro_em_tipos.py:350,361-363` | Todas explícita, ausência de opacidade e saída do checkbox. Item 3. |
| `test_o122_etapa2_filtro_em_tipos.py:203-208,289,373-384,406-407,979,1096` | Busca de pessoa mostra aviso e exige clique para abrir. Item 4. |
| `test_o122_etapa2_filtro_em_tipos.py:430-431` | Nome encontrado somente entre vazias produz aviso e botão. Item 4. |
| `test_o122_etapa2_filtro_em_tipos.py:245,293-301,337,379,407,933-941` | Identificadores e abertura passam à gaveta. Nomes soltos saem da lista. Item 7. |
| `test_o122_etapa2_clique.py:46,128,194-228` | Sonda passa do painel à gaveta, sem perder a prova de persistência dos grupos. Item 7. |
| `test_ui_editar_raiz.py:127` | Retorno passa a identificar e destacar o objeto criado. Item 4. |

Casos que precisam pedir **Todas** para continuar examinando escalas vazias:

- `test_o122_etapa2_filtro_em_tipos.py:446-448,479-493,543-544,652-716,774,789,815-820,1025,1095-1099,1111-1117`.
- `test_o122_etapa2_clique.py:170-179,194-228`.
- `test_ui_editar_raiz.py:69,75,90,96,109`.
- `test_o74_pilula_le_desenho.py:53,59,69`.
- Achado adicional, `test_smoke_clique_wizard_preview.py:149-162,211-242`, precisa Todas para alcançar o lápis das variantes vazias.

Nos casos de busca em que uma escala deixou de corresponder ao texto, afirmar ausência da linha e zero no contexto/JSON. Preservar a prova de que o texto desenhado é o pesquisado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:652-716`

## 12. Teto e arquivos

Estimativa de linhas acrescentadas, sem contar remoções. Diff final [nao verificado].

| Passo | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1 | 159/170 | 208/220 |
| 2 | 134/150 | 194/200 |

**Passo 1, produto**

- `app/escala/views.py` 113, `app/core/filtro.py` 2, `app/escala/views_wizard.py` 2.
- `app/templates/escala/tipos_lista.html` 10, `_tipos_resultado.html` 25.
- Reserva de 3 para `app/templates/core/_barra_gestao.html` e 4 para SVG no componente/sprite existente.
- Testes: 54 adaptações nos arquivos do item 11, 14 no contrato universal, 140 em novos casos reutilizando a fixture existente. [nao verificado]

**Passo 2, produto**

- `app/escala/views.py` 61, `app/templates/escala/tipos_lista.html` 23, `_tipos_resultado.html` 18.
- Novo `app/templates/escala/_quem_usa.html` 28, reserva de 4 para URL.
- Testes: 64 no teste de clique, 30 no teste de filtro, 100 no novo `test_o122_etapa4_quem_usa.py`. [nao verificado]

Se estourar, devolver a conta ao Ronald antes de construir além do teto. Nenhum item obrigatório tem corte autorizado no aval fornecido [nao verificado na cópia].

## 13. RED e defeitos plantados

**Passo 1**

- `test_RED_modelo_uso_contadores_do_recorte` — caso de origem, AND, quatro modelos, mãe contextual.
- `test_RED_busca_sem_uso_ou_pessoa_explicita` — aviso da vazia e ausência de abertura automática.
- `test_RED_excluir_mesma_trava_e_custo` — cinco motivos, precedência e consultas constantes.
- `test_RED_volta_criar_editar_copiar_destaca_mesmo_zero` — objeto encontrado e marcado no retorno.
- `test_RED_barra_htmx_limpar_e_foco` — números OOB, botão aceso, Limpar e três larguras.

Oito mutantes: abrir Todas, ler `tipo_base`, usar OR, contar mãe contextual, filtrar alternativas pelo próprio botão, autoabrir busca, ignorar histórico, retornar sem destaque. Fundamento em `app/docs/LEIS-UI.md:12-29,68-75` e `app/escala/views.py:361-403,488-511`.

**Passo 2**

- `test_RED_gaveta_contador_escala_e_recorte` — duas pessoas do posto A, campos e ordem.
- `test_RED_quem_usa_recorte_inteiro_por_escala` — grupos, escala sem mãe e endereço legado.
- `test_RED_pdf_mesma_ordem_e_rotulos` — mesmas pessoas, filtros por extenso e download.
- `test_RED_drawer_tecla_esc_foco_e_clique` — três larguras, Esc e foco.
- `test_RED_gaveta_pdf_respeitam_posto_e_permissao` — escopo e porta da ficha.

Oito mutantes: esquecer posto, ler vínculo do cadastro, criar segunda conta no PDF, trocar ordem no PDF, liberar ficha indevida, perder painel legado, manter nomes soltos, perder retorno de foco. Fundamento em `app/escala/views.py:214-228`, `app/docs/LEIS-UI.md:12-29,95-119`.

**VINCULAR-UI:** lista exata de arquivos sobrepostos [nao verificado]. Candidatos atuais do fluxo são `app/templates/colaboradores/vincular.html:41,90,149,176` e `app/colaboradores/views.py:43,152,238,495`. Conferir o diff pousado antes de abrir o construtor.

## 14. Decisões técnicas

- **Todas** desliga a restrição de uso. Busca, modelo, praça, posto e carga continuam cumulativos. L6, `app/docs/LEIS-UI.md:68-75`.
- **Busca de pessoa** mantém os IDs encontrados, inclusive quando o texto da própria escala também corresponde à busca. `app/escala/views.py:287-302`
- **Ícones e ajudas** usar o sprite SVG existente e `title`. L7 e L10, `app/docs/LEIS-UI.md:77-85,121-140`.
- **Exclusão** conservar precedência e textos atuais, com classificação compartilhada. L2, `app/docs/LEIS-UI.md:23-29`.
- **Cadastro x realidade** mover somente o atalho agora. Registrar a incorporação futura pela L-040, `app/docs/LEIS.md:90`.
- **Escalas repetidas** registrar a investigação dos 19 grupos, 41 escalas e 213 pessoas. A igualdade completa ainda está [nao verificado].
- **Rito** construção após a dependência pousada, RED primeiro, mutantes, verificador e suite. O rito proporcional e a autonomia técnica estão em `CLAUDE.md:161-181` e `.claude/skills/paradas-e-avais/SKILL.md:38-45`. Estado efetivo da VINCULAR-UI [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 15:49 · sessao 4fbd7c552e5e · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: achado | bloqueia 3 | saldo 1 | cabe nao | proximo: separar a cura da ausencia e completar a prova do chat | onde: app/core/views_ia.py:950, app/ponto/services/ausencia.py:506, bin/tests/test_atomicidade_da_porta.sh:122

Dos três achados do verificador, dois bloqueiam. O selo acrescenta um terceiro bloqueio. A cópia não contém o histórico Git. A comparação com `dc824afdf0` usa as versões anteriores dos diffs fornecidos. Igualdade direta com o commit publicado [nao verificado].

### 1. Mesma classe? Sim.

- Anterior, x_2: “A conta que a tela recusa [...] consegue confirmar pelo chat.” `app/chamados/views_cobrar.py:446`.
- Atual, x_1: “A tela de ausência restringe pessoas a ativo/afastado.” `app/ponto/views.py:2525`.
- Ambos permitem pelo chat um ato que a tela recusa. O defeito anterior de departamento está corrigido nesta árvore. `app/core/views_ia.py:147,192,875,924`. Aplica-se o LAÇO por classe. `CLAUDE.md:222`.

### 2. Confirmação — BLOQUEIA pela convivência entre versões

- Antes: `if proposta and _e_um_sim(pergunta):` (`views_ia.py:895`, x_5).
- Depois: comparação da identidade quando `proposta` vem no POST, seguida de `_gastar_proposta`. `app/core/views_ia.py:951-957`.
- O sim digitado conserva o risco anterior. O botão novo, recebido por processo antigo, pode gravar outra proposta porque aquele processo ignora a identidade. Isso fere B-2 do contrato. `app/templates/core/_copiloto.html:176-177`.
- Gesto: abrir duas prévias em abas distintas e confirmar a primeira durante a troca de processos. Frequência [nao verificado]. O reload gracioso admite processos antigos em trânsito. `bin/deploy.sh:302-307`.
- Pode gravar ação ou pessoa diferente da mostrada. Há trilha do escritor, mas o processo antigo não registra `ia_sim`. Volta depende da ação e da competência. `app/core/views_ia.py:262,1088,1114`.
- Regra: “corrompe ou mistura dado em silêncio” e “dúvida bloqueia”. `CLAUDE.md:166-171`. Cura abaixo, 4 linhas de produto.

### 3. O sim digitado

B-2 diz literalmente “Quem digita ‘sim’ sem botão continua valendo como hoje” (x_3). A peça reduz o risco pelo botão identificado e pelo consumo único. O risco entre abas permanece para a digitação. `app/core/views_ia.py:951-957`.

As prévias individuais mostram pessoa e ato antes do sim. O lote mostra o resumo e remete à lista. `app/core/views_ia.py:159,612,693,812,902,1032,1058`. A aba antiga pode estar mostrando outra pessoa. `app/templates/core/_copiloto.html:180,189`.

### 4. Ausência de desligado — BLOQUEIA

- Antes e depois, o escritor comum é `return criar_ausencia(colaborador=colaborador, ...)`. `app/ponto/services/checar_ausencia.py:46`. O x_5 não altera essa porta.
- Gesto: pedir atestado de pessoa desligada visível ao admin e confirmar. Também alcança quem foi desligado entre prévia e sim. `app/colaboradores/mixins.py:253`, `app/core/views_ia.py:1076-1083`. Frequência [nao verificado].
- Grava ausência aprovada, com autor, trilha e efeitos na projeção. Há cancelamento pela tela. Efeito financeiro real [nao verificado]. `app/ponto/services/ausencia.py:663,762,774`, `app/ponto/views.py:2958`.
- Bloqueia pelo aval x_4, item (9), “ato que a tela de hoje recusa”. A lista da tela admite somente ativo/afastado. `app/ponto/views.py:2525,2563`.
- A tela chama `conferir_situacao_antes_do_ato` somente no INSS. O chat chama `lancar_ausencia_porta`. Ambas chegam a `criar_ausencia`. A recusa comum entra imediatamente após a trava, em **`app/ponto/services/ausencia.py:506`**. A guarda existente de situação protege transições de desligado, e não cobre toda a lista ativo/afastado. `app/colaboradores/services/colaborador.py:55,94`.
- Das oito ações, férias, folga, falta e correção de escala também carecem de veto geral pela situação atual. Podem tratar fatos históricos. Equivalência com uma recusa da tela [nao verificado]. `app/ferias/views.py:246,289`, `app/ponto/services/declarar_dia.py:98`, `app/escala/services/propositor.py:453`.
- Troca de escala já recusa desligado. Cobrança e lote dependem de perguntas vivas, encerradas pela cascata de desligamento. `app/colaboradores/services/vinculo.py:126`, `app/chamados/juizes.py:1998`, `app/colaboradores/services/desligamento.py:264-271`.

### 5. Batida — SALDO

- Antes: `if (resp.ok)` e `else if (resp.status === 400)` apagavam a fila. `app/static/pwa.js:155` na versão anterior, x_6.
- Depois: `if (resp.status === 200 && ['ok', 'ja_registrada'].includes(data?.status))`. `app/static/pwa.js:174`.
- O programa antigo apaga pelas mesmas condições de antes. A página nova passa a permitir batidas sem selfie, antes impedidas, ampliando o conjunto de registros locais sujeitos à perda antiga. `app/templates/ponto/bater_ponto_v2.html:334,404,417`.
- Gesto: sincronizar uma dessas batidas e receber 400 ou `ignorada_intervalo`. A marca pretendida pode não existir no servidor. O antigo conserva somente aviso no console para 400. Recuperação do dado apagado [nao verificado]. `app/api/views_core.py:429,682`, x_6.
- Janela nominal de atualização: 15 minutos mais até 30 segundos de cache do identificador. Sem rede ou com formulário alterado, não há prazo máximo garantido. `app/static/pwa.js:24,41-44`, `app/core/views.py:539`.
- A perda pelo programa antigo está expressamente registrada como saldo autorizado pelo Ronald. `app/docs/BACKLOG.md:2836`, item 3. A cura na origem já está na peça, `app/static/pwa.js:173-181`. **Zero linha adicional.**

### 6. Trocas literais de produto

**`app/core/views_ia.py:943`** — após `pergunta = (request.POST.get('pergunta') or '').strip()`, inserir 2 linhas:
```python
    if 'proposta' in request.POST and request.POST.get('confirmacao') in ('sim', 'cancela'):
        pergunta = request.POST['confirmacao']
```
**`app/templates/core/_copiloto.html:176,186`** — 2 linhas que entram:
```diff
-          var fd=new FormData(); fd.append('pergunta',q);
+          var fd=new FormData(); fd.append(acao?'confirmacao':'pergunta',q);
+              if(r.status===400&&acao)return {resposta:'Essa proposta não vale mais. Peça de novo.'};
```
Inserir a última linha antes de `if(!r.ok)`. O processo antigo recebe pergunta vazia e recusa antes da escrita. `app/core/views_ia.py:944`.

**`app/ponto/services/ausencia.py:395,506`** — 4 linhas que entram:
```diff
-                   ip=None, se_existir='veto', agendamento_ferias=None, dia_unico=False):
+                   ip=None, se_existir='veto', agendamento_ferias=None, dia_unico=False, lancamento_admin=False):
+    from colaboradores.models import Colaborador
             _travar_donos(colaborador.empresa_id, colaborador.pk)
+            if lancamento_admin and not Colaborador.objects.filter(pk=colaborador.pk, situacao__in=('ativo', 'afastado')).exists():
+                raise AusenciaInvalida('Colaborador fora da lista desta tela (so ativo ou afastado): nada foi lancado.')
```
Inserir o import junto aos imports da função. A restrição fica sob a trava existente. O parâmetro delimita o lançamento administrativo e preserva os produtores de fatos históricos. `app/ponto/services/ausencia.py:118,502`.

**`app/ponto/services/checar_ausencia.py:47`** — acrescentar `lancamento_admin=True,` após `ip=ip,` na mesma linha. 1 linha.

**`app/ponto/views.py:2563,2598`** — 2 linhas:
```diff
-            colab = colaboradores.filter(pk=colab_id).first()
+            colab = Colaborador.objects.filter(pk=colab_id).first()
-                            aprovado_por=request.user,
+                            aprovado_por=request.user, lancamento_admin=True,
```
Retirar também os três comentários de 2560-2562, que descrevem a guarda antiga. O filtro da lista permanece para apresentação.

### 7. Testes literais [nao verificado]

**`app/core/tests/test_ia_botoes_da_proposta.py:5,160`** — substituir o import Django e acrescentar os demais imports no topo. Acrescentar a classe ao fim. **35 linhas que entram**, incluindo a linha vazia.
```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier
from django.db import connection
from django.test import Client, TestCase, TransactionTestCase

@freeze_time('2026-12-30 15:00:00')
class CorridaDoSim(TransactionTestCase):
    def test_duas_conexoes(self):
        from core import views_ia
        PropostasFixture.setUpTestData.__func__(self)
        self.client.force_login(self.user)
        identidade = PropostasFixture.pedir(self)['botoes'][0]['proposta']
        barreira, gastar = Barrier(2), views_ia._gastar_proposta
        def antes_da_trava(*args):
            barreira.wait(timeout=10)
            return gastar(*args)
        def sim():
            try:
                with connection.cursor() as cursor:
                    cursor.execute('SELECT pg_backend_pid()')
                    pid = cursor.fetchone()[0]
                cliente = Client()
                cliente.cookies.update(self.client.cookies)
                return pid, cliente.post('/ia/perguntar/', {'confirmacao': 'sim', 'proposta': identidade, 'respondeu': 1}).json()
            finally:
                connection.close()
        with patch('core.views_ia._gastar_proposta', side_effect=antes_da_trava), ThreadPoolExecutor(max_workers=2) as pool:
            futuros = [pool.submit(sim) for _ in range(2)]
            a, b = [f.result(timeout=30) for f in futuros]
        self.assertNotEqual(a[0], b[0])
        self.assertCountEqual([a[1]['motivo'], b[1]['motivo']], ['escrita_aplicada', 'proposta_vencida'])
        self.assertIn(VENCIDA, (a[1], b[1]))
        self.assertEqual(PropostasFixture.escritas(self), 1)
        self.assertEqual(LogAuditoria.objects.filter(acao='ia_sim', usuario=self.user, descricao=identidade).count(), 1)
        self.assertEqual(LogAuditoria.objects.filter(acao='ia_trocou_escala', usuario=self.user).count(), 1)
```

A barreira reúne as duas requisições antes da trava real. Dois PIDs comprovam conexões distintas. O selo exige essa cobertura. `bin/tests/test_atomicidade_da_porta.sh:113-122`. Execução [nao verificado].

**`app/core/tests/test_smoke_operador_botoes.py:53`** — acrescentar 1 linha:
```python
        self.assertTrue(all('pergunta' not in p and p['confirmacao'] in ('sim', 'cancela') for p in (velha, sim, cancela)))
```

**`app/core/tests/test_ia_botoes_da_proposta.py:150`** — acrescentar na classe `BotoesDaProposta`, 10 linhas incluindo separação:
```python
    def test_ausencia_desligado_recusada(self):
        from ponto.models import Ausencia
        from colaboradores.services.colaborador import gravar
        p = self.previa(f'lanca atestado do {self.joao.nome} ontem')['botoes'][0]['proposta']
        gravar(self.joao, 'situacao', {'situacao': 'desligado'})
        self.assertEqual(self.pedir('sim', proposta=p)['motivo'], 'intake_recusado')
        r = self.client.post('/ponto/ausencias/lancar/', {'colaborador': self.joao.pk, 'tipo': 'atestado', 'data': '2026-12-29'})
        self.assertIn('Colaborador fora da lista desta tela', r['HX-Trigger'])
        self.assertFalse(Ausencia.objects.filter(colaborador=self.joao).exists())
```

### 8. Conta e decisão

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça atual | 110 | 230 |
| Confirmação | +4 | +1 |
| Ausência | +7 | +10 |
| Selo | 0 | +35 |
| **Total** | **121** | **276** |
| **Excesso** | **11** | **46** |

Base do teto registrada em `app/docs/RELATO.md:30254`. Redução equivalente sem perda de cobertura [nao verificado].

A cura da ausência exige alterar `ponto/`, proibido pelo contrato x_3. Pela regra do LAÇO, cabe separar essa cura e reduzir ou encerrar o pedaço atual. `CLAUDE.md:231-234`. Nenhum arquivo alterado.

PERGUNTAS DE LEI: 0

## 30/12 15:49 · sessao 46b52d0c0dd4 · VINCULAR-UI · leitura · origem=Code

RESUMO: achado | cabe sim | proximo: passo 1 após PEÇA 1 da Resolver no ar | onde: app/templates/colaboradores/vincular.html:44

## 1. Caso de origem

- **Busca:** `hx-include="#hx-search"` manda somente `q`. Perde empresa e todos os estados. `vincular.html:39-44`.
- **Empresa:** lê `window.location.search`, que pode estar desatualizado depois da busca, e perde o texto digitado. `vincular.html:54-58`.
- **Página:** Anterior e Próxima conservam somente `pendentes` e `empresa_id`. `vinculos_tabela.html:11,16`.
- **Limpar:** ignora Revisar e Completos na condição de aparecimento. `vincular.html:89-94`.
- **Voltar do navegador:** a busca troca somente o tbody, sem `hx-push-url`. Endereço, barra e lista podem divergir. `vincular.html:41-44`. [nao verificado]
- Existe ainda busca local no JavaScript e paginação automática de 50 registros, concorrendo com a paginação do servidor. `app/static/js/hasner-table.js:233-245,287,360-365`.
- Caso de 30+5 pessoas reproduzível pela leitura dessas portas. Execução no navegador [nao verificado].

## 2. Leitores e endereços

Todos chegam a `/colaboradores/vincular/`, cuja view lê os sete parâmetros em `app/colaboradores/views.py:51-70`.

| Endereço antigo | Montador em `vincular.html` |
|---|---|
| `?pendentes=1` | Linha 65 |
| `?sem_posto=1` | Linha 71 |
| `?sem_escala=1` | Linha 77 |
| `?completos=1` | Linha 117 |
| `?revisar=1` | Linha 83 |
| `?empresa_id=ID` | Linhas 54-58 |
| `?q=texto` | Linhas 39-44 |

Outros leitores:

- Menu de administração. `app/templates/base.html:152`.
- Ficha do colaborador, pelo nome. `app/templates/colaboradores/partials/painel_colaborador.html:170`.
- Cadastro x Realidade, pela matrícula Hasner ou nome. `app/escala/services/cadastro_realidade.py:13,810-876,922,1165`.
- Resolver, pela matrícula, com permissões de cadastro e escalas. `app/chamados/views_resolver.py:107-112`.
- Contratos desses endereços. `app/escala/tests/test_o143_batida_sem_vinculo.py:970` e `app/ponto/tests/test_col129_teto_vira_lista.py:297`.

**Painel fixo:**

- `#row-CID`, `.vinc-row`, `abrirPainelVinculo(cid,this)`. `vinculo_row.html:2-5`.
- `#vinc-painel`, `.vinc-painel`, `.vinc-right`, `_painelAtualCid`, `carregarPainel`. `vincular.html:5-15,128-165`.
- Ouvinte `htmx:afterSwap` recarrega a pessoa ativa. `vincular.html:168-172`.
- Testes diretamente dependentes do carregador fixo. `test_ui_vinculo_mostra_calendario.py:369,389-404,438-460` e `test_smoke_data_digitada.py:51,89-120`. [nao verificado]
- `abrirModalAgenda` tem uso próprio e fica. `vincular.html:175-203`.

## 3. Escritores

| Porta | Resposta atual |
|---|---|
| `vincular_posto` | HTML de `#row-CID` e toast, inclusive na recusa. `views.py:447-486` |
| `vincular_escala` | HTML da linha e toast para gravação, aceite, recusa ou operação repetida. `views.py:515-573` |
| `vincular_folga` | HTTP 200 vazio e toast no HTMX, JSON fora dele. `views.py:315-323` |
| Agenda, criar/excluir bloco e enviar aceite | JSON; atualização dos modais. `views.py:2629-2768` e `agenda_edit_dia.html:154-211` |

- Posto e escala apontam para `#row-CID` com `outerHTML`. Folga usa `hx-swap="none"`. `painel_vinculo.html:127-130,151-154,200-202`.
- **Causa do APP errado:** os três montadores de resposta omitem `app_status`. `views.py:458-465,478-485,515-529`. O template cai em Pendente. `vinculo_row.html:39-45`.
- A linha precisa permanecer até fechar a gaveta, pois é o alvo dos próximos POSTs. `painel_vinculo.html:129,153`.

## 4. Definições e lugar único

| Estado | Regra atual e cópias na view |
|---|---|
| Sem posto | Ausente ou nome contém `definir`. 4. `views.py:98,456,476,518` |
| Sem escala | Nenhuma escala ativa. 4. `views.py:99,457,477,519` |
| Incompletos | Sem posto OU sem escala. 2. `views.py:117,123` |
| Completos | Tem ambos. 1. `views.py:129` |
| Revisar | Posto existe e `posto.revisar`. 2. `views.py:131,165` |
| APP | OK = usuário + onboarding + push ativo. Parcial = usuário ou onboarding. Pendente = demais. 1. `views.py:100-103` | [nao verificado]

Há ainda repetição visual de Incompletos em `vinculo_row.html:3,5,32-33` e testes de posto internos em `painel_vinculo.html:34,144-147`. [nao verificado]

Recomendação: extrair o montador de dados da linha de `views.py:95-115`. Lista, contagens e, no passo 2, respostas dos escritores consomem a mesma projeção. Regra existente, zero juiz novo. `app/docs/LEIS-UI.md:12-29`.

## 5. Filtro universal

- Reutilizar `estado` para o quadro VÍNCULO. O leitor pode devolver um conjunto de estados. `app/core/filtro.py:200-206`.
- Acrescentar `empresa_id`, `revisar` e `app` a `CAMPOS_OPCIONAIS`, com leitores declarados pela tela. `app/core/filtro.py:34-37,70-71,181-198`.
- Busca opcional por seis campos: nome, duas matrículas, nome do posto, CEP do posto e razão social. `views.py:63-69`. Core continua aplicando a comparação; o leitor fornece os seis textos.
- A busca padrão nome/CPF permanece no ramo atual. Os opcionais só entram se houver leitor. Essa é a garantia estrutural para as outras telas. `app/core/filtro.py:70-71,215-219`. Prova de regressão existente em `app/core/tests/test_contract_filtro_universal.py:110-148,350-380`.
- Usar `querystring`, `limpar_href` e o formulário da casa, preservando o foco e o histórico. `app/core/filtro.py:224-232,307-314`; `core/_filtro_universal.html:4-14`.
- Tirar o ID `hx-search` e a ativação da segunda paginação. `app/static/js/hasner-table.js:233,363`. Usar o indicador da casa conforme `app/templates/folha/gestao.html:7,30`.

## 6. Números e consultas

Consulta proposta, sobre a projeção única de `views.py:71-115`, aplicando `core/filtro.py:171-221`:

```python
dados = aplicar(todos, filtro, leitor=L)
N = len(aplicar(todos, {**filtro, quadro: valor}, leitor=L))
```

Calcular `N` para as oito pílulas. Cada uma substitui somente o valor do seu quadro. Paginar `dados` depois. `app/docs/LEIS-UI.md:12-20,68-75`.

- Duas consultas para pessoas/postos/empresas e escalas ativas.
- Uma para blocos de escalas personalizadas, evitando N+1 de `nome_canonico`. `app/escala/models.py:507,572`; `app/escala/views.py:536-547`.
- Duas consultas em lote para geo e push. Usuário e onboarding já estão no colaborador. `views.py:78-103`. [nao verificado]
- Uma para as empresas do seletor. `views.py:150`.
- **Estimativa: 6 consultas de dados no GET completo, 5 sem seletor, zero adicionais pelas oito contagens.** SQL executado [nao verificado].

## 7. Gaveta

- Abrir com `abrirDrawer(nome,url,1100)`, pela rota existente `colaboradores:painel_vinculo`. A casa já limita a largura e processa HTMX. `core/_drawer_generico.html:13-52`.
- Depois de POST, atualizar linha, gaveta e barra; folga exige observar também `htmx:afterRequest`. Reconsultar a lista filtrada em `drawer:fechou`. `core/_drawer_generico.html:87-93`; `painel_vinculo.html:200-202`.
- Camadas atuais: agenda 9000, editor 9500, fundo da gaveta 10998 e gaveta 10999. `agenda_modal.html:8`; `agenda_edit_dia.html:8`; `core/_drawer_generico.html:3-4`.
- Proposta: agenda 11000, editor 11001. Esc em captura, conferindo qual está acima e interrompendo a propagação. Os ouvintes atuais são independentes. `agenda_modal.html:184-194`; `agenda_edit_dia.html:143-161`; `core/_drawer_generico.html:95-101`.
- A gaveta **não possui confirmação de fechamento com data digitada**. `core/_drawer_generico.html:87-101`. Pelo aval, fica na lista da obra.

## 8. Emojis e ícones

| Hoje | Substituição |
|---|---|
| 🔍 Busca e Revisar (`vincular.html:40,87`) | `icon-search` |
| ⚠ Incompletos (`vincular.html:69`) | `icon-warning` |
| ✕ Limpar (`vincular.html:92`) | `icon-x` |
| ✓ OK no cabeçalho e APP (`vincular.html:117`; `vinculo_row.html:41`) | `icon-check` |
| 📍 Geo (`vinculo_row.html:12`) | `icon-pin` |
| 📊 Painel Situacional (`botao_painel_situacional.html:4`) | `icon-chart` |
| 👤 Painel vazio (`vincular.html:130`) | `icon-user`, retirado no passo 2 |

Sprite existente em `app/templates/includes/icons.html:3,24,42,54,72,151,206`. Setas de paginação são permitidas pela L10. `app/docs/LEIS-UI.md:121-145`. L9 trata de PDF e não incide neste caso (`:95-119`).

O Painel Situacional conserva a permissão staff/superuser, abertura preguiçosa e janela. Outros leitores são `chamados/painel_gestao.html:111` e `core/painel_operacional.html:139`. Separar o botão preservando esses leitores. `botao_painel_situacional.html:2-4,23-55`.

## 9. Processo antigo

- HTML muda imediatamente no bind-mount. Python fica na memória até o HUP, com `max_requests=0`. `app/docs/INFRA.md:74-95`.
- Passo 1, processo velho: contexto da barra ausente, campos novos ignorados e resposta HTMX antiga incompleta. `views.py:51-57,141-149`.
- Passo 2, processo velho: linha ainda volta sem APP. Abas antigas podem receber uma linha chamando uma função JS inexistente. Preservar `abrirPainelVinculo` como entrada da nova gaveta. `vinculo_row.html:4`; `vincular.html:138`.
- Merge, commit e deploy no mesmo ato, com `--sem-migrate`. HUP e prova das três cascas, core, UI e mensageria. `app/docs/INFRA.md:36-55,79-87`; `bin/deploy.sh:331-351,388-397`.
- Falha efetiva nesta janela em produção [nao verificado].

## 10. Teto e arquivos

Estimativa de linhas adicionadas, uma volta por passo, sem contar exclusões. Diff real [nao verificado].

| Arquivos de produto | Passo 1 | Passo 2 |
|---|---:|---:|
| `app/core/filtro.py` | 12 | |
| `app/colaboradores/views.py` | 67 | 18 |
| `colaboradores/vincular.html` | 43 | 48 |
| `partials/vinculos_tabela.html` | 7 | |
| Novo `partials/_vinculo_barra.html` | 6 | |
| `partials/vinculo_row.html` | 5 | 1 |
| `partials/botao_painel_situacional.html` | 3 | |
| `core/_icone_barra.html` | 1 | |
| `core/_filtro_campos.html` | 12 | |
| `partials/agenda_modal.html` | | 7 |
| `partials/agenda_edit_dia.html` | | 7 |
| **Total** | **156/190** | **81/120** |

Templates sob `app/templates/`. Testes estimados abaixo [nao verificado]. [nao verificado]

| Passo | Arquivos de teste | Linhas | [nao verificado]
|---|---|---:|
| 1 | `core/tests/test_contract_filtro_universal.py` + novo `colaboradores/tests/test_vincular_ui_filtros.py` | **230/240** |
| 2 | Dois testes atuais de calendário/data + novo `colaboradores/tests/test_ui_vinculo_gaveta.py` | **166/200** |

Cabe na estimativa. Caso ultrapasse, devolver ao Ronald com a contagem real, conforme teto do aval [nao verificado].

## 11. RED e defeitos plantados

Nomes propostos, ainda sem execução [nao verificado].

| Passo 1 — teste RED | Defeito a plantar | [nao verificado]
|---|---|
| `test_busca_empresa_pagina_guardam_recorte` | Omitir os demais campos na busca |
| `test_todas_pilulas_sao_condicionais` | Contar antes dos outros quadros |
| `test_um_quadro_troca_ou_apaga` | Acumular duas opções do mesmo quadro |
| `test_sete_enderecos_e_seis_campos` | Retirar matrícula Nexti da busca |
| `test_limpar_e_voltar` | Omitir histórico da busca |
| `test_app_e_definir` | Classificar push sozinho como Parcial | [nao verificado]
| `test_opt_in_e_custo_fixo` | Retirar prefetch de blocos personalizados |
| `test_smoke_1920_1366_375_e_situacional` | Retirar `barra_quebra` |

O último verifica também ausência de emojis, acesso à janela e igualdade de cada número com a lista. Bases: `views.py:51-145`; `app/docs/LEIS-UI.md:12,68,121`; `_barra_gestao.html:63-68`.

| Passo 2 — teste RED | Defeito a plantar | [nao verificado]
|---|---|
| `test_clique_abre_gaveta_e_cabe_375` | Manter painel fixo |
| Prova existente de calendário pela gaveta | Omitir processamento HTMX |
| `test_gravacoes_preservam_app` | Omitir `app_status` |
| `test_folga_atualiza_gaveta_e_linha` | Ignorar POST de folga |
| `test_gravacao_atualiza_contadores` | Conservar barra velha |
| `test_linha_so_some_ao_fechar` | Retirar linha antes |
| `test_agenda_editor_acima_da_gaveta` | Manter agenda atrás |
| `test_escape_fecha_uma_camada` | Esc fechar todas |

Conservar afirmações de calendário e teclado dos testes existentes, inclusive a prova de recusa e o censo dos carregadores. `test_ui_vinculo_mostra_calendario.py:438-499`; `test_smoke_data_digitada.py:89-120`. [nao verificado]

## 12. Decisões e conferência

- Autoridade única da linha, contagem condicional e campo opcional: resolvidos por L1, L2, L6. `app/docs/LEIS-UI.md:12-29,68-75`.
- Remoção do painel fixo e código órfão: L-111. `app/docs/LEIS.md:139`.
- Confirmação de data não salva: encaminhamento já decidido pelo aval [nao verificado].
- Colisão de várias flags antigas do mesmo quadro, como `sem_posto=1&sem_escala=1`: hoje significa interseção (`views.py:121-131`). Recomendo definir precedência na entrada antiga, pois a nova barra admite uma escolha. Não encontrei montador dessa combinação [nao verificado]. **Única pergunta de lei:** qual resultado preservar nesse endereço manual?
- Conferência com `CLAUDE.md:11-34,46-49`, `.claude/skills/front-ui/SKILL.md:11-17` e as leis citadas. Usar a vaga de produto, com RED, mutantes e verificador.
- `x_1_aval.txt` ausente na cópia. Usei o anexo fornecido, que termina cortado. Registro deste aval em CORTES.md, hash Git efetivo e pouso da PEÇA 1 [nao verificado]. Nenhum arquivo alterado. [nao verificado]

PERGUNTAS DE LEI: 1

## 30/12 15:48 · sessao 072cec76624d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Ronald decidir o teto de testes e Code conferir o RED | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6575

**Cura verde em memória. Produto dentro do teto. Testes com 7 linhas excedentes.** [nao verificado]

### R-1 a R-6

- **R-1:** Uma linha trocada. Quando o juiz responde `aberto`, os dois inícios seguem em `resultados`. `app/ponto/turnos.py:1594`
- **R-2:** Conferi a eliminação da possibilidade anterior por prova de entrada, troca de vínculo e estouro das 26 horas. O bloco subsequente recebeu somente o início novo. `app/ponto/turnos.py:397,1594-1599`
- **R-3:** Os três desenhos entraram na tabela como casos 64, 65 e 66. `app/ponto/tests/test_o280_bateria_da_lei.py:6575`
- **R-4:** Retirei o caso 56, duplicata do 15 aberto anterior. Ambos provavam que a entrada confirmada pela ata separa a jornada. O mutante que ignora essa prova ainda é pego pelo 15, inclusive com marcas repetidas. `app/ponto/tests/test_o280_bateria_da_lei.py:6502,6618`
- **R-5:** Comparei em memória os 71 desenhos anteriores, com zero diferenças. O caso 62 preservou 60 minutos certos em D e dois abertos. `app/ponto/tests/test_o280_bateria_da_lei.py:6573`
- **R-6:** Diff de produto restrito à revisão final do ramo `jornada_v3`. `app/ponto/turnos.py:1594`

### RED e verde em memória [nao verificado]

| Caso | RED na base | Verde após a cura | [nao verificado]
|---|---|---|
| 64 | 348 min certos em D+1 | 130,5 min em D, dois abertos |
| 65 | 350 min certos em D+1 | 365,5 min em D, dois abertos |
| 66 | 348 min indevidamente certos em D+1 | 130,5 min em D, 240 min em D+1, dois abertos |

Executei os corpos reais do pareador e do leitor, com alimentação em memória, sem Django e sem banco. Os três casos também passaram com marcas invertidas e duplicadas. `app/ponto/tests/test_o280_bateria_da_lei.py:6575-6577,6618`

### Três defeitos a plantar

| Mutante | Caso que o pega |
|---|---|
| Descartar o início anterior quando `aberto` | 64 e 65 |
| Descartar o início novo quando `aberto` | 64 e 65 |
| Conservar o início anterior mesmo quando `separa` | 66 |

Os três foram ensaiados em memória e produziram RED. `app/ponto/turnos.py:1594`

### Conta desde `8ec79d933`

| Arquivo | Linhas que entram |
|---|---:|
| `app/ponto/turnos.py` | 30 |
| `app/ponto/tests/test_o280_bateria_da_lei.py` | 31 |
| `app/core/tests/test_medida_turno_do_par.py` | 6 |
| **Total de testes** | **37/30** | [nao verificado]

Preservei todos os casos distintos. Diff entregue na cópia, sem commit. [nao verificado]

**[nao verificado]** Suíte, caminho ORM do caso 33, produção e certificação pelo Code e opus. [nao verificado]

## 30/12 15:48 · sessao d1ab9c737939 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir a marca Resolvido agora | onde: app/templates/folha/gestao.html:57

**1. Extração do script.** Não encontrei função perdida ou referência sem definição. A gaveta carrega antes da lista, que registra seus ganchos. `app/templates/chamados/resolver.html:135`, `app/templates/chamados/partials/_js_resolver.html:580`.

**2. HTMX.** Os fragmentos não incluem o script. A navegação pelo histórico força recarga quando falta cache. A trava de gravação continua compartilhada. `app/templates/folha/_gestao_parcial.html:1`, `app/templates/folha/gestao.html:7`, `:35`, `app/templates/chamados/partials/_js_resolver_gaveta.html:221`. Um único POST no navegador [não verificado].

**3. FILA 1.** O código usa corretamente `colab.empresa`. Porém, Norte é a primeira empresa em ordem alfabética. O teste atual deixaria passar `empresas[0]`. `app/chamados/views_resolver.py:525`, `app/colaboradores/queries.py:92`, `app/chamados/tests/test_resolver.py:48`, `app/chamados/tests/test_resolver_gaveta.py:153`.

Acrescentar ao final desse teste, após a linha 171: [nao verificado]

```python
segundo = self.chamado(self.ana, 'gps_fora_geofence', date(2026, 12, 20))
tela = self.gaveta(self.ana, folha='12-2026', empresa='todas')
self.assertEqual([c['chamado'] for c in tela.context['casos']], [segundo])
self.assertEqual(tela.context['periodo_ate'], date(2026, 12, 20))
```

**4. FILA 2.** Sem direito à Resolver, a rota devolve 404. A guarda individual de visibilidade está ausente na gaveta normal e continua ausente na Folha. É uma lacuna anterior à fatia. `app/chamados/views_resolver.py:49`, `:521`. Contas reais afetadas [não verificado].

**5. BLOQUEIO 1.** Conversa, cobrança e resposta incerta estão contempladas. Entretanto, a marca aceita qualquer decisão classificada como sucesso seguida de zero casos, inclusive quando já havia zero antes. `app/templates/chamados/partials/_js_resolver_gaveta.html:233`, `app/templates/folha/gestao.html:58`.

Contraexemplo pela porta de produção: abrir competência sem casos, navegar pelo espelho para outra competência e concluir uma decisão. A releitura conserva a competência original e pode marcá-la como resolvida. `app/templates/colaboradores/calendario_partial.html:46`, `app/ponto/views.py:3600`, `app/templates/chamados/partials/_js_resolver_gaveta.html:61`. Execução [não verificado]. É defeito no caminho da fatia, conforme `CLAUDE.md:166`.

**6. Competência entregue.** Os chamados entregues continuam excluídos. O espelho usa as portas existentes, inclusive as autorizações específicas para correções humanas em competência entregue. Não identifiquei guarda removida. `app/chamados/services/resolver.py:314`, `app/ponto/services/veredito_celula.py:533`, `:709`.

**7. FILA 3.** `folha` e `abre_resolver` ausentes preservam os controles antigos. Porém, `espelho_semana` ausente muda temporariamente o título e a largura do espelho de HE. `app/templates/chamados/partials/_resolver_pessoa.html:231`, `app/templates/folha/_gestao_lista.html:35`.

**8. Outros leitores.** Resolver, testes de decisão e testes do navegador foram contemplados. `app/chamados/tests/test_resolver_decide.py:1306`, `:1496`, `:1617`, `app/core/tests/test_smoke_resolver_portas.py:249`.

Resultados da suíte, mutantes, navegador e contagem de pessoas reais com zero casos [não verificado]. [nao verificado]

## 30/12 15:48 · sessao a91c203046d0 · - · - · origem=Ronald (tmux)

- Gaveta existente em `app/templates/core/_drawer_generico.html:13–45`, fechamento e Escape em `:87–101`. Foco pode seguir o exemplo de `app/templates/core/partials/_supervisores_script.html:575,713–718`. A ficha usa a porta `app/colaboradores/urls.py:31`, autorizada por `ver_cadastro` em `app/colaboradores/views.py:578–588`.
- Retirar painel fixo, seus IDs e o estado exclusivo da troca do painel. Preservar a abertura dos grupos guardados. `app/templates/escala/_tipos_resultado.html:107–125`, `app/templates/escala/tipos_lista.html:93–137`, `app/docs/LEIS.md:139`.
- PDF por `pdf_href`, gerador compartilhado e os mesmos grupos ordenados da gaveta. `app/templates/core/_btn_pdf.html:34–37`, `app/core/relatorio_pdf.py:33–94`. Supervisor segue pelo recorte de `app/escala/escopo.py:8–25`.
- Processo antigo deve tolerar templates novos, links e contexto ausente. A rota existe na UI e as outras duas cascas têm URLconfs próprios. `app/docs/INFRA.md:74–94`, `app/config/urls.py:28–29`, `app/config/urls_core.py:4–6`, `mensageria/config/urls.py:10–17`.
- Orçamento estimado do passo 2: 134 linhas de produto e 194 de teste, conforme detalhamento enviado. Diff efetivo e arquivos exatos da VINCULAR-UI [nao verificado]. [nao verificado]

## 30/12 15:47 · sessao f92e7a6951e3 · - · - · origem=Ronald (tmux)

- Definições da lista e dos escritores em `app/colaboradores/views.py:97–114,117–131,165,456–457,476–477,518–519`. Sem posto e sem escala têm quatro cópias Python cada. Incompletos tem duas e completos uma. Revisar tem duas. Estado do aplicativo tem uma, ausente nos retornos das gravações. Consolidar no montador da linha, preservando as condições internas do painel.
- Reusar `estado` para Vínculo. Declarar `empresa_id`, `revisar` e `app` como campos opcionais e leitor opcional dos seis campos pesquisáveis. `app/core/filtro.py:34–37,70–90,165–220`. Contratos de isolamento e zero consultas em `app/core/tests/test_contract_filtro_universal.py:110–148,350–380`.
- Cada contador chama o mesmo aplicador com `{**filtro, campo_do_quadro: valor_da_pilula}`. São oito contagens em memória, zero consultas adicionais, antes da paginação. `app/docs/LEIS-UI.md:12–20,68–75`.
- Proposta com cinco consultas de universo e uma de empresas: colaboradores com relações, escalas ativas, blocos dos tipos, conjuntos de geolocalização e push. Usuário/onboarding já carregados. Atenção ao N+1 existente de escalas personalizadas no render. `app/colaboradores/views.py:70–94`, `app/colaboradores/models.py:353,371`, `app/escala/models.py:507,572`, `app/escala/views.py:536–547`, `app/colaboradores/queries.py:83–90`.
- Passo 1 estimado em 130 linhas de produto e 230 de teste [nao verificado]. Oito propostas RED, respectivos mutantes e lista de arquivos enviados ao agente principal. [nao verificado]
- A única incompatibilidade possível de endereços é a combinação simultânea de duas flags antigas do mesmo quadro. Hoje ambas valem por AND, enquanto o aval exige exclusividade. `app/colaboradores/views.py:121–131`. Não encontrei produtor dessa combinação [nao verificado].
- Dossiê precede construção e pré-requisito pousado. `.claude/skills/fila-e-dossie/SKILL.md:32–35`. Escopo envolve Python, portanto a vaga é de produto, como determina o aval. `.claude/skills/raias-e-pouso/SKILL.md:36–41`.

## 30/12 15:47 · sessao df343c1b0bb1 · - · - · origem=Ronald (tmux)

- **Modelo** tem uma fonte, `TipoEscala.tipo_ciclo`, com sete escolhas. Outros reúne semanal, 24x48, personalizado e intermitente, além de eventual valor legado desconhecido. `app/escala/models.py:82-99`, `:173`.
- **Uso** vem do vínculo do dia, agrupado por escala. A raiz é definida pela ausência de `template_pai_id`. `app/escala/alimentacao.py:340`, `app/escala/views.py:214-321`, `:324-346`, `:361`.
- **Filtro** deve incorporar modelo, uso e carga aos campos opcionais do aplicador existente. O teste de setor prova o isolamento das telas antigas. `app/core/filtro.py:37`, `:70`, `:171`, `app/core/tests/test_contract_filtro_universal.py:350`.
- **Contagem** pode usar o catálogo e os grupos já carregados, aplicando todos os filtros exceto a dimensão do botão contado. Teto atual de sete consultas de dados mais uma de carga, e uma adicional para DP. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:822-878`. Total real de produção [nao verificado].
- **Exclusão** deve compartilhar juiz único, com precedência sistema, raiz, vínculo ativo, histórico e filhas. Anotar as referências globais no catálogo, sem novas consultas por linha. `app/escala/views.py:147-152`, `:488-511`. Hoje a expressão no template usa referências recortadas e repete a regra parcialmente. `app/templates/escala/_tipos_resultado.html:53`.
- **Teto passo 1** estimado em 159 linhas de produto, com margem de 11 [nao verificado]. O principal ponto de decisão é conciliar busca cumulativa e testes existentes que exigem linhas não correspondentes com contador zero, inclusive em Todas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:448`, `:479`, `:544`, `:774`.

## 30/12 15:47 · sessao 8b71ec37136e · - · - · origem=Ronald (tmux)

**Testes conferidos** [nao verificado]

- `test_o122_etapa1_barra_em_tipos.py:60-64,93,148` muda quantidade de atalhos, pílulas, SVGs, posição do Cadastro x realidade e seleção da sonda de estilo, item (1).
- `test_o122_etapa2_filtro_em_tipos.py:203-208,289,373-384,406-407,979,1096` deixa de exigir abertura automática por nome, item (4).
- Mesmo arquivo, `:350,361-363` exige Todas para o cenário desligado, ausência de opacidade e saída do checkbox, item (3). `:430-431` passa a testar aviso de escala vazia encontrada, item (4).
- Pedem Todas os casos de contador zero e leitura de linhas sem pessoas em `:446-448,479-493,543-544,652-716,774,789,815-820,1025,1095-1099,1111-1117`. Preservar os asserts de texto, identificação e JSON.
- `test_ui_editar_raiz.py:69` pede Todas nos quatro testes de cadastro vazio. `:127` exige endereço de retorno com o clone destacado, item (4). [nao verificado]
- `test_o74_pilula_le_desenho.py:53` pede Todas. As provas de desenho permanecem.
- `test_o122_etapa2_clique.py:170-179` pede Todas nos cenários que dependem da raiz B vazia. A etapa 2 troca a sonda do painel pela gaveta (`:46,128,194-228`), preservando as provas de abertura, fechamento e recarga dos grupos.
- `test_o122_etapa2_filtro_em_tipos.py:245,293-301,337,379,407,933-941` adapta identificadores e abertura do painel à gaveta e extingue nomes soltos, item (7).
- Achado adicional: `test_smoke_clique_wizard_preview.py:149-162,211-242` precisa pedir Todas para alcançar o lápis de variantes vazias.
- `test_escopo_do_supervisor.py:145` testa `painel` com `so_em_uso=1`. Mantém-se como selo de compatibilidade e escopo.
- `test_o122_etapa2_filtro_em_tipos.py:838-878` já fixa teto de consultas da lista/fragmento em 7, DP em 8, JSON em 5, JSON textual em 6, além de uma consulta de carga na lista.

**Plano estimado:** 208 linhas de testes no passo 1 e 193 no passo 2 [nao verificado]. Nomes dos RED, oito mutantes por passo e divisão de custos encaminhados ao agente principal. [nao verificado]

## 30/12 15:46 · sessao daf9c4f1259b · - · - · origem=Ronald (tmux)

- Painel fixo concentrado em `app/templates/colaboradores/vincular.html:128-172`, chamado pela linha `partials/vinculo_row.html:2-4`. Remover `carregarPainel` e seu ouvinte exclusivo, preservando `abrirModalAgenda` (`vincular.html:175-203`), pela L-111 (`app/docs/LEIS.md:139`).
- Gaveta existente suporta largura responsiva, processamento HTMX e cancelamento de aberturas antigas (`app/templates/core/_drawer_generico.html:13-52`). Fechamento dispara `drawer:fechou`, sem confirmação de alterações (`:87-101`). Data digitada fica na lista da obra conforme aval.
- Camadas atuais: agenda 9000, editor 9500, backdrop 10998, gaveta 10999 (`agenda_modal.html:8`, `agenda_edit_dia.html:8`, `_drawer_generico.html:3-4`). Proposta agenda 11000, editor 11001. Esc em captura, com checagem do modal superior e interrupção da propagação, evita três fechamentos (`agenda_modal.html:184-194`, `agenda_edit_dia.html:143-161`).
- Posto e escala substituem `#row-cid`; folga usa `hx-swap="none"` (`painel_vinculo.html:127-130,151-154,200-202`). Folga retorna somente toast no HTMX (`app/colaboradores/views.py:315-323`). Ouvinte deve tratar também `htmx:afterRequest`, mantendo atualização da barra e gaveta, e reconsultar lista no fechamento. Recusa HTTP 200 também merece releitura do gravado (`views.py:285-286,449-469,561-566`).
- Preservar os testes do calendário (`test_ui_vinculo_mostra_calendario.py:369,389-404,438-460`) e teclado/data (`test_smoke_data_digitada.py:51,89-120`), mudando carregador da página Vincular para clique real da gaveta. Censo dos outros carregadores permanece (`test_ui_vinculo_mostra_calendario.py:466-499`). [nao verificado]
- Estimativa passo 2: 81 linhas produto, 166 teste [não verificado]. Arquivos propostos `vincular.html`, `vinculo_row.html`, `views.py`, `agenda_modal.html`, `agenda_edit_dia.html`, os dois testes existentes e novo `test_ui_vinculo_gaveta.py`. [nao verificado]
- RED propostos: abertura e largura 375, três gravações com atualização da linha/gaveta/números e estado APP, recusa preservada, linha excluída somente ao fechar, empilhamento/Esc e resposta tardia sem reabrir gaveta [não verificado].
- Oito mutantes propostos: painel fixo persiste, HTMX não processado, APP omitido, folga sem atualização, números velhos, linha some cedo, modal atrás da gaveta, Esc fecha todas as camadas [não verificado].

## 30/12 15:46 · sessao a4c4cb6614ca · - · - · origem=Ronald (tmux)

- Sete endereços antigos lidos em `app/colaboradores/views.py:51-70`. Montadores em `app/templates/colaboradores/vincular.html:39-44,54-58,65,71,77,83,117`; paginação em `app/templates/colaboradores/partials/vinculos_tabela.html:11,16`.
- Entradas externas pelo menu (`app/templates/base.html:152`), ficha (`app/templates/colaboradores/partials/painel_colaborador.html:170`), Cadastro x Realidade (`app/escala/services/cadastro_realidade.py:13,810-876,922,1165`) e Resolver (`app/chamados/views_resolver.py:107-112`).
- Posto e escala devolvem HTML de `#row-CID` com toast, inclusive recusas (`app/colaboradores/views.py:447-486,515-573`). Nos três construtores dessa resposta falta `app_status`, fazendo a linha mostrar Pendente (`app/templates/colaboradores/partials/vinculo_row.html:39-45`).
- Folga responde HTMX 200 vazio com toast, sem linha (`app/colaboradores/views.py:315-323`). Agenda devolve JSON, recarrega os modais e não devolve linha (`app/colaboradores/views.py:2639-2768`; `app/templates/colaboradores/partials/agenda_edit_dia.html:154-236`).
- A linha precisa permanecer enquanto a gaveta estiver aberta, pois os formulários de posto e escala usam seu ID como alvo HTMX (`app/templates/colaboradores/partials/painel_vinculo.html:127-130,151-154`).
- HTML novo vale imediatamente, Python velho até HUP. A barra nova pode perder contexto e filtros novos serão ignorados pelas views antigas. Conservar contrato de URL e função de abertura para abas antigas. Deploy único, HUP nas três cascas, espera dos workers antigos e uma rota por casca (`app/docs/INFRA.md:50-55,74-95`; `bin/deploy.sh:331-351,388-397`). Falha real em produção [nao verificado].

## 30/12 15:45 · sessao 534c38ca3dea · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: colher prova na pista e seguir pouso | onde: app/chamados/views_resolver.py:614

**PEÇA 1 — Aviso da escala**

1. Na gaveta comum, somente HE, Batida e Escala pedem o quadro. O mesmo juiz decide se acende. O ADMIN conserva sua entrada própria. app/chamados/views_resolver.py:95,547,614

2. Conta refeita à mão em dias elegíveis. app/escala/services/escala_descreve.py:40-66; app/ponto/janela_he.py:41-70
   - Origem, 10–22 contra 07–19: ambos −180 min, 12/12 deslocados conforme o dado fornecido.
   - Noturno, 19–07 contra 22–10: ambos +180 min, incluindo a virada da data.
   - Sem saída ou folga trabalhada: dia excluído.
   - Exatamente 60 minutos nas duas pontas: dia bom.
   - Dois deslocados entre quatro ruins: metade exata, frase comum. app/chamados/views_resolver.py:98-103

3. Os seis campos anteriores conservam suas fórmulas. Acrescentou-se `deslocado`. app/escala/services/escala_descreve.py:22,45-69
   - Leitores de produto: botão ADMIN, quadro ADMIN e novo quadro comum. app/chamados/views_resolver.py:80,95,126,547
   - Demais referências: registro do juiz e testes. app/core/juizes.py:1350; app/escala/tests/test_escala_descreve.py:28; app/chamados/tests/test_escala_botao_admin.py:38

4. Consulta separada pelo `hx-trigger="load"`. Exceção de leitura devolve vazio. Autorizar segue pela porta existente. app/templates/chamados/partials/_resolver_pessoa.html:29; app/chamados/views_resolver.py:122-133,719
   - A rota exige login, acesso à Resolver e pessoa visível. app/chamados/views_resolver.py:49-64,119-125

5. Aplicar, Vincular e Folgas conservam os predicados anteriores. Aplicar exige gestor sem recorte por posto. app/chamados/views_resolver.py:109-115; app/escala/views.py:828
   - Sem os três botões, sai a frase literal do aval. app/templates/chamados/partials/_resolver_quadro_escala.html:10
   - O DP padrão ainda depende da obra da porta da Resolver. Nesta cópia exige-se `ver_saude_sistema`. app/colaboradores/mixins.py:368,402; app/docs/CORTES.md:3847. Conta real do DP [nao verificado].

6. Pela Folha vale a mesma condição. Zero casos na abertura normal dispensa o aviso. app/chamados/views_resolver.py:548-552,574,614
   - **Fila 1:** conferir zero casos vivos ao revisitar HE já decidida. `olhar` pode preencher `caso` mesmo com `casos` vazio. app/chamados/views_resolver.py:564-574; app/chamados/services/resolver_he.py:45-52 [nao verificado].

**PEÇA 2 — Duas linhas no alto**

7. Os ganchos de atualização, total e plural foram preservados. A reconciliação continua substituindo o conteúdo da lista e decrementando a contagem. app/templates/chamados/resolver.html:29,89; app/templates/chamados/partials/_js_resolver.html:94-98,152,443-445
   - Flex com quebra de linha nos dois lados, inclusive sem botão. Prova visual em 1366 e 375 [nao verificado]. app/templates/chamados/resolver.html:27-33,75-92; app/core/tests/test_smoke_resolver.py:29-57

8. Processo antigo sem `carregar_quadro_escala` pula a resolução do endereço novo. A gaveta comum abre. app/templates/chamados/partials/_resolver_pessoa.html:26-30
   - **Fila 2:** no ADMIN antigo, o título pode ficar vazio durante a troca, pois o template novo espera `frase`. app/templates/chamados/partials/_resolver_quadro_escala.html:2 [nao verificado].

9. Contraexemplo calculado: oito dias previstos 10–22, observados 12–20. Acende 8/8, deslocados 0, frase comum. app/escala/tests/test_escala_descreve.py:53-61
   - Outro consumidor afetado pela frase: quadro aberto pelo botão roxo do Espelho. app/colaboradores/views.py:2301-2303; app/chamados/views_resolver.py:77-116

Nenhum bloqueio demonstrado pelo princípio do CLAUDE.md:167-172. Testes, tempos reais, navegador e transição entre processos [nao verificado]. Diffs fornecidos no pedido usados para comparação, histórico Git indisponível [nao verificado]. [nao verificado]

_8855 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
