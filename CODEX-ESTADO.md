# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 06:25** · publicado em **28/12/2026 06:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 06:25 · sessao d01f871243be · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 do segundo pouso | onde: app/chamados/services/fio.py:921

### Bloqueios

**B1 — Reenviar apaga resposta posterior à confirmação.**

- A prévia identifica perguntas somente por PK e dia. Uma resposta nova na mesma pergunta conserva a assinatura e a contagem. `app/chamados/services/fio.py:921`, `app/chamados/views.py:1591-1605`.
- Reprodução pela porta de produção. Colaborador responde 08:00, gestor abre Mais, colaborador corrige para 09:00 pela porta `responder_pergunta_disputa`, gestor confirma a oferta antiga. A resposta de 09:00 volta a pendente. `app/chamados/views.py:1376-1433`, `app/chamados/services/disputa_emissao.py:1700-1738`.
- RED derivado de M9 deve exigir recusa, preservação de 09:00 e ausência de push. O M9 atual muda dia e quantidade, deixando esse caso descoberto. `app/chamados/tests/test_resolver_mais_portas.py:119`.

**B2 — Conferir data aceita pergunta de outro atendimento.**

- A oferta identifica o chamado, mas a porta ignora `chamado_id` e entrega somente a PK da pergunta ao escritor. `app/chamados/services/resolver_caso.py:338-345`, `app/chamados/views.py:1455-1463`.
- Reprodução. Abrir uma divergência da pessoa A e postar o formulário na URL de uma pergunta divergente da pessoa B, conservando o chamado anunciado de A. O escritor carimba B e registra a justificativa. `app/chamados/services/validacao.py:1159-1189`.
- RED derivado de M13 deve exigir recusa e ausência de carimbo nas duas perguntas. `app/chamados/tests/test_resolver_mais_portas.py:136`.

**B3 — Recobrança anuncia um universo e registra outro.**

- A oferta conta somente perguntas mudas vivas. O escritor da recobrança conta todas as não respondidas, inclusive encerradas. `app/chamados/services/fio.py:913-918`, `app/chamados/services/disputa_emissao.py:2012-2036`.
- Reprodução. Duas mudas, encerrar somente uma pelo Mais e reenviar o questionário. A prévia e o retorno dizem uma pergunta, enquanto a ocorrência e a auditoria registram duas. `app/chamados/models.py:2360-2394`, `app/chamados/views.py:1608-1615`.
- RED composto de M19 e M7 deve exigir igualdade entre quantidade anunciada, retorno e trilha. `app/chamados/tests/test_resolver_mais_portas.py:55,200`.

**B4 — A tela nova expõe números de registro nas recusas.**

- O formulário permite enviar seleção vazia. A porta devolve a frase com número interno da disputa, literalmente reapresentada pela Resolver. `app/templates/chamados/partials/_resolver_pessoa.html:201-210`, `app/chamados/models.py:2223-2228`, `app/chamados/views_disputa_admin.py:69`.
- RED derivado de M20 deve conferir também a frase recebida na gaveta. O teste atual confere somente o tipo `erro`. `app/chamados/tests/test_resolver_mais_portas.py:217-226`.

### Fila

1. **ESMERIL — Guarda TI duplicada pela volta 1.** Oferta e porta de encerramento possuem predicados equivalentes, escritos separadamente. Divergência funcional [nao verificado]. `app/chamados/services/acoes_disputa.py:272`, `app/chamados/views_disputa_admin.py:36`.
2. **ESMERIL — Aviso em acervo com donos divergentes.** A volta 1 retirou o aviso explícito ao dono da disputa. A criação normal exige igualdade dos donos. O código contempla legado divergente, mas ocorrência real e produtor pelas portas pertinentes [nao verificado]. `app/chamados/models.py:4123-4129,4408-4413`, `app/chamados/services/disputa_emissao.py:1052-1061`.

### Demais conferências

- **1. Reenviar.** A eleição, contagem e guarda de desligamento são relidas sob trava. Mudança de disputa, quantidade ou dia recusa antes da reabertura. B1 e B3 permanecem. `app/chamados/services/acoes_disputa.py:120-131`, `app/chamados/views.py:1587-1615`.
- **2. Conferir data.** Conserva permissão, justificativa, carimbo único e auditoria dos dois dias. A identidade anunciada falha em B2. `app/chamados/services/validacao.py:1159-1189`.
- **3. Encerrar.** O `atomic` externo mantém a conferência e o encerramento juntos. Recusa de negócio propaga até fora dele. Seleção vazia, alheia e resposta superveniente têm guardas. A devolutiva discrimina as efetivamente carimbadas e recusadas. `app/chamados/services/acoes_disputa.py:277-312`, `app/chamados/models.py:2222-2228,2285-2295,2382-2394`.
- **4. Reabertura TI.** A fechada mais recente, com desempate por PK, usa o mesmo seletor. Eleição, instante, limite e desligamento são conferidos sob trava na Resolver. O cartão antigo conserva a seleção anterior. `app/chamados/services/fio.py:196-229,649-663`, `app/chamados/services/acoes_disputa.py:337-357`, `app/chamados/models.py:2636-2668,2710-2715`.
- **5. Regularizar batidas.** Oferta e tela usam `_gate`. A abertura consulta os lotes e renderiza, sem criar lote. `app/chamados/services/resolver_caso.py:356-360`, `app/chamados/views_regularizacao.py:19-37`.
- **6. Permissões.** As três portas compartilhadas conferem a origem antes do ato. A reabertura TI pela Resolver passa por `_exige_acesso`. `app/chamados/views.py:56-71,1455,1547`, `app/chamados/views_disputa_admin.py:51`, `app/chamados/views_resolver.py:578-580`.
- **7. Avisos.** Há um aviso por pergunta escrita, dentro da transação do escritor. Duas perguntas da mesma pessoa produzem dois avisos distintos. A reconciliação reúne os donos em conjunto. Fora da origem Resolver, o lote conserva a escrita anterior. `app/chamados/models.py:4122-4132`, `app/chamados/services/disputa_emissao.py:1848-1894`, `app/chamados/services/resolver_lavrado.py:34-50`.
- **8. Tela antiga.** As devolutivas legadas de reenviar, reabrir TI e encerrar permanecem nas respectivas ramificações. Equivalência integral de renderização [nao verificado]. `app/chamados/views.py:1555-1564,1614-1649`, `app/chamados/services/acoes_disputa.py:295-312,398`.
- **9. Tela nova.** O JS trava novos cliques durante o envio e exige confirmação de reenvio incerto. Os envelopes com origem Resolver atendem HTMX e redirecionamento. Celular no navegador [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:589-674`, `app/core/respostas.py:175-191`.
- **10. Custo.** No caminho com TI, disputa própria aberta e corrigíveis, há oito consultas adicionais de carregamento quando existem candidatas à conferência. Três das corrigíveis, duas das divergências, duas das mudas e uma nova eleição. Somam-se guardas e juízes avulsos por pergunta. O pedido 7 troca o `exists` por chamado por um prefetch único, com predicado equivalente na mesma fotografia. Total medido [nao verificado]. `app/chamados/services/resolver_caso.py:321-382`, `app/chamados/juizes.py:1725,1986`, `app/chamados/services/fio.py:884-894,902-938`, `app/chamados/services/disputa_emissao.py:860-862`.

### Testes e alcance da leitura [nao verificado]

- M21 passou a escolher a irmã ainda muda. Assim distingue a recusa por mudança da prévia da recusa antiga por resposta sem veredito. `app/chamados/tests/test_resolver_mais_portas.py:238-249`.
- M26 verifica multiplicidade com uma pergunta por dono, por chamada direta ao escritor. Equivalência de um lote misto por porta de produção [nao verificado]. `app/chamados/tests/test_resolver_mais_portas.py:305-325`.
- Os ajustes vizinhos examinados acompanham os adaptadores introduzidos. O selo AST permite as novas delegações sem retirar a exigência de chamar `admin_encerra` e capturar somente `RecusaDaPorta`. `app/chamados/tests/test_c7_tela_admin_encerra.py:786-810`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:349-381`, `app/folha/tests/test_os6_botao_do_dia_c2.py:183`.
- Motivo efetivo das quedas na BASE, mutantes e identidade Git da cópia [nao verificado]. A leitura foi feita sobre os arquivos disponibilizados, sem executar suíte. [nao verificado]

Os quatro bloqueios têm sequência por porta de produção e correspondem a defeitos no caminho da fatia ou requisito obrigatório de entrega. `CLAUDE.md:167-173`, `app/docs/CORTES.md:2935-2938`.

## 28/12 06:25 · sessao 9e31d5147636 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 0 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 do segundo pouso | onde: app/chamados/services/declaracao_texto.py:744

### Bloqueios

**B1. A hora aplicada pode ser diferente da confirmada.** O colaborador declara 08:03 pelo formulário de horário e depois corrige para 08:12. Ambas as declarações ficam na conversa. O admin confirma 08:03 na Resolver, mas a porta reaproveita a resposta vigente de 08:12 e valida essa hora. `app/chamados/views.py:1228-1243`, `app/chamados/services/declaracao_texto.py:446-455,732-749`.

RED derivado de M16, pelas duas portas reais: confirmar a primeira declaração e exigir 08:03 gravada ou recusa integral. O teste atual começa com duas notas sem resposta previamente declarada. `app/chamados/tests/test_resolver_mais_fio.py:166-184`.

**B2. A hora da conversa pode ser atribuída ao dia errado.** Com dois turnos abertos, o colaborador regulariza o mais recente pela porta de retorno. Essa porta copia a nota com data e hora da saída para todos os chamados vivos dos módulos selecionados. Ao abrir o chamado do turno anterior, a proposta extrai somente a hora e a associa ao dia desse outro atendimento. `app/ponto/views.py:3417-3455`, `app/ponto/services/regularizacao.py:127-140`, `app/chamados/services/declaracao_texto.py:29-39,633-664`.

RED derivado de M16: regularizar o turno mais recente e exigir ausência de oferta daquela declaração no turno anterior. A batida indevida é bloqueio pelo PRINCIPIO. `CLAUDE.md:166-171`.

**B3. Perguntar permite repetir o encaminhamento já executado.** Emitir a pergunta de um furo passado com marco nomeado na ata. Sem resposta do colaborador, abrir novamente o Mais. O chamado continua elegível, a pergunta existente é deduplicada e o repasse pode retornar sucesso e enviar outro push. A confirmação também desconsidera a existência da pergunta. `app/chamados/services/fio.py:882-899`, `app/chamados/services/disputa_emissao.py:859-860,930-935,1245,1335-1344,1458-1461`.

RED derivado de M4: confirmar o repasse, repetir o mesmo POST e exigir recusa sem novo push. Conferir novamente a oferta após o primeiro sucesso. `app/chamados/tests/test_resolver_mais_fio.py:69-83`.

### Demais conferências

- **Perguntar:** desligamento conferido novamente sob trava. O dia reservado à lista do admin passa pelo mesmo leitor na oferta e no repasse. O filtro em lote do pedido 7 equivale ao `exists()` anterior sobre a mesma fotografia. `app/chamados/services/fio.py:882-893,1042-1054`, `app/chamados/services/disputa_emissao.py:861-863,1171-1186`.
- **Regularizar:** oferta e ato compartilham as prontas. A confirmação contém a identidade da disputa eleita, respostas, dias, universo da trava e destinos do fecho direto. O POST recusa disputa de outra pessoa. `app/chamados/services/fio.py:941-952,1203-1227`, `app/chamados/services/materializacao.py:2450-2458,2534-2565`.
- **Alcance residual da regularização:** a cascata contribui com dias, enquanto as identidades confirmadas são as das prontas e seu fecho direto. Equivalência integral dos demais atendimentos alcançados e ausência de ciclos entre portas concorrentes [nao verificado]. `app/chamados/services/materializacao.py:2402-2440,2461-2501`, `app/chamados/services/fio.py:941-952`.
- **Autor da hora:** confere chamado, identidade da mensagem e `autor_tipo='colaborador'`. A igualdade entre `autor_user` e o usuário do colaborador [nao verificado]. `app/chamados/services/fio.py:955-963,1086-1102`.
- **Tela antiga:** os três despachos conservam as chamadas e as frases antigas no caminho sem `estado_primeiro`. Equivalência integral dos demais controles [nao verificado]. `app/chamados/services/fio.py:1055-1059,1097-1103,1246-1259`.
- **Recusa:** a transação externa cobre trava e ato, com rollback para `erro`. A regularização parcial conserva sua devolutiva de `aviso`. Os pushes existentes são síncronos e anteriores ao commit externo. `app/chamados/views_resolver.py:589-609`, `app/chamados/services/fio.py:1243-1259`, `app/chamados/services/acoes_disputa.py:139-163`.
- **Tabela pronta:** a rota está reconhecida e os sinais registram avisos por fato. Os testes com `alcance()` verificam conjuntos de pessoas, portanto não certificam emissão exatamente uma vez. `app/chamados/services/lista_resolver_lavrada.py:296-333`, `app/chamados/signals.py:423-468`, `app/chamados/tests/test_resolver_decide.py:58-63`.
- **Tela:** Mais pode aparecer em chamado encerrado ou de outra área para o repasse coletivo da pessoa. HE usa outro leitor. Regularização e hora passam pelo filtro de área. `app/chamados/services/resolver_caso.py:360-394,447-458`, `app/chamados/views_resolver.py:485-489`.
- **Dois cliques e resposta perdida:** o JS trava a gaveta durante o envio e sinaliza reenvio incerto para Perguntar. O bloqueio B3 permanece no servidor. `app/templates/chamados/partials/_js_resolver.html:589-673`.
- **Custo:** o lote de órfãos acrescenta duas consultas de carga, com leitura adicional por atendimento elegível no filtro do admin. A regularização cresce com perguntas, candidatas e destinos. A hora consulta mensagens e memoriza o julgamento por fato distinto. Número total de consultas e tempo [nao verificado]. `app/chamados/services/fio.py:882-893,941-963`, `app/chamados/services/disputa_emissao.py:1023-1049`, `app/chamados/services/declaracao_texto.py:640-669`.
- **REDs:** os nove testes cobrem os caminhos previstos nos anexos, com as lacunas demonstradas acima. O preparo alterado nos pedidos posteriores silencia os emissores e afirma inexistência inicial de perguntas. Execução dos REDs e mutantes [nao verificado]. `app/chamados/tests/test_resolver_mais_fio.py:46-220`.

Conferência estática. Identidade do HEAD [nao verificado], pois a cópia disponibilizada não contém metadados Git acessíveis.

## 28/12 06:25 · sessao 96395884d6ca · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 de 2 | onde: app/chamados/services/validacao.py:1309

### Os 11 bloqueios

**Pedido 2 — Validar várias**

- **B1 — Fechou a classe.** Oferta e confirmação têm assinaturas distintas. A confirmação contém somente a seleção apresentada e suas irmãs elegíveis. `app/chamados/views_resolver.py:262-325`. REDs `app/chamados/tests/test_resolver_validacao_lote.py:87,94`.
- **B2 — Fechou a mudança de data_evento.** A data integra a identidade reconferida sob trava. `app/chamados/services/validacao.py:1216,1252,1348`. RED em `app/chamados/tests/test_resolver_validacao_lote.py:103`.
- **B3 — Fechou a classe de reapontamento da âncora.** A marcação confronta o chamado apresentado com o atual. `app/chamados/views_resolver.py:276`. RED em `app/chamados/tests/test_resolver_validacao_lote.py:117`.
- **B4 — Fechou o caso e a classe de pares elegíveis.** A irmã entra na prévia e ambas são reconferidas pelo seletor existente. `app/chamados/views_resolver.py:286-293`; `app/chamados/services/validacao.py:1351-1363`. REDs em `app/chamados/tests/test_resolver_validacao_lote.py:369,396`.
- **B5 — BLOQUEIA.** Fechou o cenário de três respostas independentes. A trilha incompleta ainda pode divergir dos fatos gravados. `app/chamados/services/validacao.py:1309,1393`. REDs em `app/chamados/tests/test_resolver_validacao_lote.py:232,235`.

**Pedido 3 — Cobrar todos**

- **B1 — Fechou.** A partição antecede o corte dos IDs confirmados e considera os demais chamados vivos das pessoas selecionadas. `app/chamados/views_cobrar.py:172-180`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:154`.
- **B2 — Fechou a classe dos filtros assinados.** Central conserva seus filtros e Resolver reaplica os seus, inclusive sob trava. `app/chamados/views_cobrar.py:56-64,76-95,166-180`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:77`.
- **B3 — Fechou.** A confirmação vence na mudança do dia local, inclusive na conferência individual da massa. `app/chamados/views_cobrar.py:96-98,169`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:428-439`.
- **B4 — Fechou.** Oferta e confirmação vinculadas ao schema e usuário. `app/chamados/views_resolver.py:344-348`; `app/chamados/views_cobrar.py:169`. RED em `app/tenants/test_isolamento.py:45`.
- **B5 — BLOQUEIA por dúvida.** A convivência entre versões durante o HUP permanece possível. O fechamento depende de qual versão estará atendendo imediatamente antes do pouso. `bin/deploy.sh:302-305,330-345`. Compatibilidade do worker anterior com a reserva [nao verificado].
- **B6 — BLOQUEIA.** O cenário de falha no segundo desfecho fechou. A trilha ainda atribui um envio incerto a qualquer exceção da cobrança individual. `app/chamados/views_cobrar.py:214-219`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:323`.

### Reprodução dos três bloqueios restantes

1. **Validação parcial.** Pela Central, validar um par elegível, seguido de outro item que estoura. As duas metades podem ficar gravadas, porém `pelo_par` só é preenchido com `confirmados`. Além disso, uma falha na releitura posterior ao commit omite o próprio item já gravado. `app/chamados/services/validacao.py:694-698,1373-1397`. RED faltante: variantes de V5 Central com par e com falha na releitura pós-commit, exigindo a contagem das gravações reais. `app/chamados/tests/test_resolver_validacao_lote.py:213,369`.
2. **Recarga.** Worker anterior consulta ausência de cobrança e demora no envio. Durante a drenagem, worker novo reserva a mesma pessoa e envia. RED faltante: C5 cruzando as duas versões pelas portas individual e massa. `bin/deploy.sh:302-305,330-338`; `app/chamados/tests/test_resolver_cobrar_massa.py:287`. A versão anterior efetivamente presente no pouso [nao verificado].
3. **Cobrança parcial.** Confirmar três destinatários, gravar o primeiro e falhar na reserva do segundo. A exceção ocorre antes do push, mas a trilha acrescenta um incerto. `app/chamados/views_cobrar.py:107-109,219`. RED faltante: combinar C6 com C7, exigindo um enviado, zero incertos e uma interrupção. `app/chamados/tests/test_resolver_cobrar_massa.py:323,346`.

Os três enquadram-se no PRINCIPIO, pela entrega obrigatória da trilha fiel, pela cobrança única ou pela dúvida expressa. `CLAUDE.md:166-171`.

### Prévia, trilha e Central

- Validação da Resolver assina usuário, schema, disputa, chamado, colaborador, data, instante e identidade do texto. A lista assina também a seleção expandida do par. `app/chamados/views_resolver.py:262-293`; `app/chamados/services/validacao.py:1216`; `app/chamados/services/acoes_chamado.py:40-45`.
- Envelope de validação de ontem ainda passa se a identidade e as guardas permanecerem válidas. O recorte da validação é transportado, sem reconferência dos filtros. A Central conserva suas referências legadas. `app/chamados/views_resolver.py:307-325`; `app/chamados/views_cobrar.py:502-503`.
- Cobrança rejeita confirmação de ontem, outro usuário, outro schema ou outra tela. `app/chamados/views_cobrar.py:166-170`.
- A exceção original sobe mesmo se o registro da interrupção falhar. A trilha bem-sucedida sai uma vez por interrupção tratada, com as lacunas dos bloqueios acima. `app/chamados/services/validacao.py:1257-1265`; `app/chamados/views_cobrar.py:488-504`.
- A Central mantém o formato normal das respostas. O registro coletivo da validação ficou estrito e detalhado, conforme B5. O POST legado e o contador de chamados permanecem disponíveis. `app/chamados/views_cobrar.py:159-180,200-230,480-505`.
- Equivalência de destinatários nas três prévias exigidas é coberta por C3. Igualdade integral do JSON permanece [nao verificado]. `app/chamados/tests/test_resolver_cobrar_massa.py:172-190`.

### Encerrar e demais consumidores

- Encerrar conserva a transação, a trava inicial do colaborador, a releitura, a eleição e as frases. Sem origem Resolver, usa `nullcontext` e segue diretamente para `admin_encerra`, sem consulta adicional de conferência. `app/chamados/views_disputa_admin.py:51-97`; `app/chamados/services/acoes_disputa.py:277-311`.
- Lote legado e IA continuam usando o executor sem confirmação ou trilha parcial nova. Cobrar um continua usando a reserva comum. `app/chamados/views_cobrar.py:143,364`; `app/core/views_ia.py:186`.
- Os outros três consumidores de `descarimbar_em_lote` conservam os campos e o retorno do update. O dono único do aviso é coerente com a identidade do modelo. `app/chamados/models.py:1790,4125-4133,4408-4413`; `app/chamados/services/disputa_emissao.py:1892`; `app/chamados/services/validacao.py:488`.
- A chave `encerrada_quando` tem produtor e consumidor correspondentes. `app/chamados/services/resolver_caso.py:377`; `app/templates/chamados/partials/_resolver_pessoa.html:196`.

### Testes [nao verificado]

- V1 direto, âncora, transferência, crédito no destino, vencimento, isolamento e interrupção da cobrança têm asserções pertinentes aos respectivos defeitos. `app/chamados/tests/test_resolver_validacao_lote.py:87,117`; `app/chamados/tests/test_resolver_cobrar_massa.py:77,154,323,428`; `app/tenants/test_isolamento.py:45`.
- V2 data, V4 par e V5 Resolver, contra o produto antigo integral, podem cair antes da causa específica pela ausência do protocolo `previa_validacao`. Os mutantes individuais isolam essas causas. `app/chamados/tests/test_resolver_validacao_lote.py:66-74,103,213,369`. Motivo efetivo das quedas em r_v11 [nao verificado].
- M21 foi fortalecido. M26 exige multiplicidade, mas o conjunto de donos do código anterior já eliminava duplicatas quando ambos coincidiam. `app/chamados/tests/test_resolver_mais_portas.py:238-249,305-321`.
- O selo C7 ampliou somente os dois adaptadores autorizados. Os dublês e o cadastro de `TipoAusencia` ajustam a preparação dos testes. X99 recompõe o contador declarado. `app/chamados/tests/test_c7_tela_admin_encerra.py:802`; `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:349,378`; `app/folha/tests/test_os6_botao_do_dia_c2.py:183`; `app/chamados/tests/test_avisos_resolver.py:377`; `app/chamados/views_cobrar.py:200`.

### Fila — 5

- **F4/avisos:** atualização redundante após validação devolvida. `app/chamados/services/validacao.py:180,314`.
- **Chamados/UI:** Central conserva confirmação vazia e concorrência das prévias. Resolver já impede a confirmação com zero destinatários. `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_resolver.html:699`.
- **Chamados:** diferença entre dia da reserva e dia da nota na virada da meia-noite. `app/chamados/tests/test_resolver_cobrar_massa.py:378`; `app/chamados/services/painel.py:356`.
- **Chamados/Comunicados:** texto do push pode mudar pelo console entre apresentação e envio. Condição anterior à volta, comum às duas telas. `app/comunicados/views.py:207-220`; `app/chamados/views_cobrar.py:109`; `app/templates/chamados/resolver.html:77-78`.
- **Sessão:** permanece a ressalva de escopo sobre o smoke vizinho e sua exceção transacional. `app/core/tests/test_smoke_resolver_portas.py:184-187`.

**Limite:** identidade Git da cópia, execução dos testes e ocorrência em produção [nao verificado]. [nao verificado]

## 28/12 06:25 · sessao 2354a6c94168 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 | onde: app/chamados/views_resolver.py:537

**Bloqueios — CLAUDE.md:165-172**

1. **Envelope reutilizável entre contas e tenants.** A conta A abre a gaveta, guarda o envelope e a conta B, com acesso à Resolver, repete o POST. A assinatura contém apenas colaborador, chamado e chave do caso. Entre tenants com IDs coincidentes, pode carimbar a conversa de outra pessoa. Também aceita envelope antigo depois de encerrado o chamado. `app/chamados/views_resolver.py:523,537-551`, `app/config/settings/saas.py:34-38`. RED que falharia: ampliar R3 para outra conta e reproduzir o isolamento de schema de `app/tenants/test_isolamento.py:45`.

2. **Telefone fora da autorização de cadastro.** Conta staff com apenas `ver_saude_sistema` abre diretamente a gaveta de pessoa sem chamados e recebe seu telefone. A consulta exige somente o acesso à Resolver e o PK da pessoa. O cadastro exige `ver_cadastro`. `app/chamados/views_resolver.py:459-460,521`, `app/templates/chamados/partials/_resolver_pessoa.html:18-21`, `app/colaboradores/views.py:569-577`. RED que falharia: R5 com essa conta e pessoa sem casos, exigindo ausência do telefone (`app/chamados/tests/test_resolver_conversa.py:120`).

3. **Leitura sem exibição.** Clicar em Ver a conversa, concluir o POST e perder sua resposta antes de chegar ao navegador deixa mensagens carimbadas e o destaque da Central removido, embora a conversa integral nunca tenha aparecido. R9 cobre falha de renderização no servidor, anterior ao commit. `app/chamados/views_resolver.py:546-551`, `app/templates/chamados/partials/_js_resolver.html:528,656-657`, `app/chamados/services/painel.py:364-370`. RED que falharia: R9 com perda da resposta após commit, exigindo preservação dos não lidos (`app/chamados/tests/test_resolver_conversa.py:148`).

4. **Trilha administrativa pode registrar estado posterior falso.** No fio legado, A começa Só responder em chamado aberto. B encerra o chamado enquanto A está entre a consulta e a gravação da nota. A grava a mensagem e registra `aberto` antes e depois, embora o banco esteja resolvido. A releitura ocorre somente na Resolver ou na recusa. `app/chamados/services/fio.py:1267-1281,1316-1348`. RED que falharia: ampliar R7 com dois POSTs intercalados e confrontar `valor_depois` com o estado persistido (`app/chamados/tests/test_resolver_conversa.py:167`).

**Conferência dos demais pontos**

- **Quem lê:** o filtro por IDs materializados, chamado e autor colaborador preserva as mensagens concorrentes posteriores à seleção. GET, navegação entre casos e releitura da gaveta não chamam o carimbo novo. `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/nota.py:126-133`, `app/chamados/views_resolver.py:452-534`.
- **Quem pode:** perda da permissão Resolver impede novo POST. Área restringe decisão, enquanto a visualização é permitida ao gestor. Posto e praça funcionam como filtros da gaveta. O envelope não reconfere esse recorte vivo. `app/chamados/views_resolver.py:45-48,537-545`, `app/chamados/utils.py:68-73`, `app/chamados/services/resolver.py:289-308`.
- **Central:** preserva a nota na recusa de encerramento por `ValueError` ou `UniversoMudouSobATrava`. Falha estrita da nova trilha desfaz nota e transição. O push ocorre após o atomic. `app/chamados/services/fio.py:1316-1351`.
- **Resolver:** ações reconhecidas continuam nos seus caminhos anteriores, sob atomic externo, inclusive quando recebem conteúdo. A limpeza de fotos conserva o `ExitStack` e o cancelamento após commit. `app/chamados/services/fio.py:996-1263`, `app/chamados/views_resolver.py:589-612`.
- **Trilha:** a recusa inicial por área registra quantidade zero. O leitor humano reconhece `responder_admin`; o canal textual continua filtrando `responder`, e o vigia de estado continua filtrando `estado_chamado`. `app/chamados/services/fio.py:1312-1315`, `app/core/atos_de_gestao.py:354-357`, `app/chamados/canal.py:19-35`, `app/chamados/services/vigia_loop.py:28-32`. Demais efeitos na IA [nao verificado].
- **Tabela pronta:** NOTA nasce dentro da transação do efeito. Repetição da leitura sem novos carimbos não emite outro aviso. A reconciliação alcança a pessoa e o chamado. `app/chamados/views_resolver.py:546-551`, `app/chamados/services/fio.py:1283-1288`, `app/chamados/services/resolver_lavrado.py:34-52`.
- **Tela:** conteúdo usa escape do template e a inserção da conversa verifica o ID do chamado. A releitura imediatamente posterior preserva a conversa no mesmo caso. `app/templates/chamados/partials/_resolver_pessoa.html:3-6`, `app/templates/chamados/partials/_js_resolver.html:468-501`. Celular e navegador real [nao verificado].
- **Custo:** telefone e assinatura não acrescentam consultas próprias ao GET. Conversa integral materializa todas as notas e atualiza os IDs selecionados. A leitura em lote do x_8 mantém o predicado de existência de pergunta materializada para o mesmo conjunto de destinos. `app/chamados/views_resolver.py:521-523`, `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/fio.py:884-892`, `app/chamados/services/disputa_emissao.py:860-862`. Tempos e equivalência medida [nao verificado].
- **Testes:** R1–R9 têm expectativas pertinentes. A mudança vizinha de Só responder decorre do aviso NOTA aprovado. Faltam os quatro casos dos bloqueios acima. `app/chamados/tests/test_resolver_conversa.py:48-213`, `app/chamados/tests/test_resolver_decide.py:217-222`, `app/docs/CORTES.md:2938`.

**Fila — dono CENTRAL-DE-ACAO-LISTA-F5**

1. Telefone não vazio com formato inválido produz `tel:` inválido; o campo aceita texto livre. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_resolver_pessoa.html:21`.
2. Leitura da conversa em modo de marcação remove o checkbox da pessoa mesmo sem alterar a elegibilidade. `app/templates/chamados/partials/_js_resolver.html:440-442`.
3. Releitura posterior por outro ato perde a conversa integral anteriormente aberta. `app/templates/chamados/partials/_js_resolver.html:468-501`.

A cópia não contém metadados Git acessíveis. Identidade criptográfica da árvore, execução dos REDs, mutantes e prova r_v11 [nao verificado].

## 28/12 06:21 · sessao 18d75dfd8e6c · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 33 de 45, teste 127 de 130 | proximo: Code executar RED-CERTO, suite e verificação final | onde: app/chamados/views.py:987

## Bloqueios tratados

- **D-1.** POST do supervisor recortado deixa de carimbar mensagens como lidas. GET e demais perfis preservam o comportamento anterior. `app/chamados/views.py:987`.
- **D-2.** Painel recorta calendários e projeções, preserva os calendários ligados ao vínculo aberto e apresenta as folgas em leitura. `app/colaboradores/views.py:362`, `app/templates/colaboradores/partials/painel_vinculo.html:200`.
- **D-3.** Admin de TipoEscala consulta o catálogo autorizado pelo juiz existente. `app/escala/admin.py:25`.
- **D-4.** Resultado de `recortado_por_posto` guardado no objeto do usuário durante o pedido. `app/colaboradores/mixins.py:192`.

## RED e mutantes para o Code

| RED | Teste | Mutante a plantar | [nao verificado]
|---|---|---|
| 1.1 | `test_modal_recusa_sem_carimbar_e_preserva_a_leitura` — `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:218` | Retornar à chamada incondicional `_nota.marcar_lidas(...)`. |
| 2.1 | `test_painel_vinculo_recorta_calendarios_e_so_le_folgas` — `app/escala/tests/test_escopo_do_supervisor.py:206` | Substituir o recorte por `calendarios = catalogo`. Separadamente, remover a união do calendário vinculado ou fixar `'folgas_somente_leitura': False`. |
| 2.2 | `test_admin_tipo_escala_recorta_lista_e_objeto` — `app/escala/tests/test_escopo_do_supervisor.py:251` | `return super().get_queryset(request)` |
| 3.1 | `test_fio_dp_consultas_a_setores_constantes_com_cartoes_de_celula` — `app/chamados/tests/test_resolver_decide.py:1182` | Restaurar `return user is not None and get_perfil(user) == 'supervisor_posto'`. O mesmo mutante alcança o teste de releitura do grupo em `app/escala/tests/test_escopo_do_supervisor.py:277`. |

## Achados fora da cura

- O admin de EscalaColaborador ainda lista tipos de escala sem recorte próprio, para contas com permissão nativa de visualização. `app/escala/admin.py:46-55`. Exposição efetiva [nao verificado].
- O painel do vínculo aceita o identificador do colaborador mediante `ver_cadastro`; a resolução por PK ainda permite solicitar outro vínculo. `app/colaboradores/views.py:322-328`. Exposição efetiva [nao verificado].

## Conferência

Diff entregue nos oito arquivos autorizados, sem commit. `git diff --check` e análise sintática AST dos sete arquivos Python passaram. [nao verificado]

RED, mutantes, suite, contagem efetiva de consultas e regressões anteriores [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/mixins.py e app/escala/escopo.py, testemunha=get_postos_visiveis, RED=1.1 a 3.1, quem-mais-le=o fio, a Resolver e as portas de escala, juizes novos=0, padrao=Policy Enforcement Point

## 28/12 06:08 · sessao b49b1b32a5b1 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 02748b72ccd53d86fb05061e91036639f60ad5d6 | proximo: devolver ao Ronald | onde: app/chamados/views.py:986

**BLOQUEIOS**

1. **Recusa com gravação.** Deixe uma mensagem do colaborador não lida e mande `validar_pergunta` para uma folga contestada pelo POST de `/chamados/modal/<id>/`. Antes da recusa, a view grava `lido_dp_em` em todos os followups correspondentes. Viola a entrega de banco igual ao anterior. `app/chamados/views.py:986`, `app/chamados/services/nota.py:126`.
   - Falharia `test_folga_contestada_recortado` com uma mensagem não lida na preparação do caso. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.

2. **Nome do calendário alheio ainda exposto por duas portas.**
   - Supervisor com `ver_cadastro` abre `/colaboradores/vincular/<id>/painel/`. Recebe todos os calendários no seletor, inclusive os exclusivos de outros postos, e o botão Salvar folgas, que o servidor recusa. `app/colaboradores/views.py:322`, `app/colaboradores/views.py:359`, `app/templates/colaboradores/partials/painel_vinculo.html:209`, `app/templates/colaboradores/partials/painel_vinculo.html:228`, `app/colaboradores/views.py:246`.
   - Supervisor staff com permissão nativa de visualizar TipoEscala abre `/admin/escala/tipoescala/<id>/change/` de tipo alheio. O cadastro permanece consultável sem recorte e inclui o calendário padrão, cujo rótulo é o nome. `app/escala/admin.py:21`, `app/escala/models.py:145`, `app/escala/models.py:1836`.
   - Falharia `test_calendario_padrao_oculto` estendido aos dois GETs. O teste entregue cobre somente a lista de calendários. `app/escala/tests/test_escopo_do_supervisor.py:189`.

3. **Regressão de consultas no fio para perfis amplos.** Com DP autorizado, abra o modal de uma pessoa com vários chamados vinculados a células. Cada botão Trocar volta a consultar os setores do usuário. `tem_acao` chama `recortado_por_posto`, que usa `get_perfil` sem aproveitar o cache das competências. O mesmo ocorre nas novas guardas de folga contestada. `app/templates/chamados/partials/modal_fio.html:94`, `app/ponto/services/troca_de_plantao.py:32`, `app/colaboradores/mixins.py:115`, `app/colaboradores/mixins.py:145`, `app/colaboradores/mixins.py:333`, `app/chamados/services/fio.py:483`.
   - Falharia uma conferência de consultas constantes com 1 e 20 cartões, ampliando `test_troca_no_mesmo_lugar_e_botao_legado_identico`. `app/chamados/tests/test_resolver_decide.py:1155`. Medição executada [nao verificado].

**DEMAIS PONTOS**

- **1.** As três gravações diretas estão barradas. O aceite contestado chega à guarda comum antes de materializar. A declaração textual verifica a resposta reaproveitada antes da emissão. `app/chamados/views.py:457`, `app/chamados/services/validacao.py:546`, `app/chamados/services/declaracao_texto.py:707`.
- Lote classe A exclui folga contestada. IA exige `editar_escalas`. O app encaminha a contestação para decisão humana. `app/chamados/services/validacao.py:1331`, `app/chamados/services/validacao.py:1383`, `app/core/intake.py:80`, `app/core/views_ia.py:785`, `app/chamados/services/disputa_emissao.py:1719`.
- **2.** Fora o carimbo de leitura do modal, as guardas examinadas antecedem os escritores. A casca devolve aviso quando `ok=False`. Push efetivamente emitido [nao verificado]. `app/chamados/services/validacao.py:546`, `app/chamados/services/acoes_disputa.py:62`.
- **3.** Administração de TipoEscala fecha inclusão, alteração e exclusão, inclusive a ação nativa em massa. Preserva as permissões nativas dos perfis amplos. EscalaColaborador já é somente leitura. `app/escala/admin.py:25`, `app/escala/admin.py:42`, `app/core/admin.py:66`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578`.
- **4.** Validação mista conserva o botão quando há resposta diferente de folga. Troca usa o mesmo gate da rota. Superusuário ativo continua autorizado. `app/chamados/templatetags/chamados_tags.py:320`, `app/ponto/views_troca_de_plantao.py:38`, `app/colaboradores/mixins.py:329`.
- **5.** A lista considera calendário direto e padrão. Wizard e edição exigem autorização de escrita. PDF e demais textos de recusa [nao verificado]. `app/escala/escopo.py:21`, `app/escala/views_wizard.py:81`, `app/escala/views.py:658`.
- **6.** Posto obrigatório desde a migration inicial. Os ramos retirados são inalcançáveis em vínculos persistidos sob esse schema. Estado efetivo do banco [nao verificado]. `app/escala/migrations/0001_initial.py:43`, `app/escala/models.py:1129`.
- **7.** Lista de chamados consulta o recorte uma vez e retorna cedo para perfis amplos. O fio tem a regressão do bloqueio 3. `app/templates/chamados/partials/_lista_chamados.html:30`, `app/chamados/templatetags/chamados_tags.py:314`.
- **8.** Os testes dos quatro POSTs exigem recusa e igualdade do retrato, com controle positivo autorizado. Mordida efetiva [nao verificado]. `app/chamados/tests/test_limbo_folgas.py:97`, `app/chamados/tests/test_resolver_decide.py:982`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.
- **9.** Escritores principais preservados e recusa pessoal da escala mantida. `app/chamados/views.py:462`, `app/chamados/services/validacao.py:602`, `app/chamados/services/acoes_chamado.py:177`.

**FILA — 1, dono Code**

- RED textual contra a base falha primeiro pela chave `folga` inexistente na proposta, antes de alcançar o POST. A mordida específica da guarda depende do mutante entregue. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:326`, `app/chamados/services/declaracao_texto.py:707`.

Classificação conforme `CLAUDE.md:166–171`. Identidade Git da cópia, execução dos testes e contagem atual de contas em produção [nao verificado]. [nao verificado]

## 28/12 05:59 · sessao e6337d0d8251 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 2 de 15, teste 50 de 50 | proximo: Code conferir RED-CERTO | onde: app/folha/views_retrato.py:105

As duas cargas de `_cadastro` usam `.only()`, retirando os campos excedentes e o JOIN da empresa. Posto, praça e tipo de escala continuam inteiros. A montagem do resultado foi preservada. (`app/folha/views_retrato.py:103-125`)

**Quem mais lê**

- Folha e filtros cadastrais — `app/folha/views_gestao.py:299,336`.
- Pessoas ausentes do retrato — `app/folha/services/gestao_fechamento.py:71`.
- Retrato, PDF e Raio-X — `app/folha/views_retrato.py:306,418,552`.

**RED-CERTO — resultados esperados**

| RED | BASE esperada | Mutante literal a plantar |
|---|---|---|
| 6.1 | Falha por campos excedentes | Remover cada `.only(...)` separadamente. `test_gestao_situacao.py:257` |
| 6.2 | Passa | Trocar `'tipo_escala'` por `'tipo_escala__codigo'` no `.only()`, provocando consultas por pessoa. `test_gestao_situacao.py:265` |
| 6.3 | Passa | Remover `.order_by('data_inicio')`, fazendo prevalecer o vínculo mais antigo. `test_gestao_situacao.py:289` |

**Conferido:** sintaxe AST e `git diff --check` dos dois arquivos, dentro do apetite.

**Pendente:** execução dos REDs, mutantes, suíte e nova medição na sombra contra os 176 ms e 193 ms do caso de origem. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/folha/views_retrato.py:89, testemunha=cadastro e vínculo ativo, RED=6.1 a 6.3, quem-mais-le=tela do Retrato, juizes novos=0, padrao=Single Source of Truth

## 28/12 05:53 · sessao 7fb84aa4d66b · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 0, teste 79 de 90 | proximo: Code executar RED-CERTO e suíte | onde: app/chamados/tests/e3_lu3_apoio.py:30

Diff entregue na cópia, sem commit. Sintaxe AST e `git diff --check` conferidos. [Relatório r.md](/tmp/tmp.wLD0Bk6i8f/r.md:1) [nao verificado]

**Mutante:** substituir `pendente = (colab.pk, mes, ano) in contas` por `pendente = False`. O teste novo deve rejeitar as 8 h online diante das 3,25 h gravadas. `app/relatorios/cartao_pela_celula.py:69`, `app/relatorios/tests/test_ramo2_c15_pdf.py:236`.

RED, morte do mutante e resultado da suíte **[nao verificado]**. [nao verificado]

## 28/12 05:42 · sessao 3fb0ea2f64b4 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 0 de 25, teste 46 de 90 | proximo: Code rodar recorte e mutantes | onde: app/folha/tests/test_gestao_atalhos.py:122

**As 14 quedas**

1. `test_3_12` — teste. Faltavam os horários obrigatórios da escala. `app/folha/tests/test_gestao_atalhos.py:195`.
2. `test_2_3` — teste. Faltava `registrado_por` na ausência. `app/folha/tests/test_gestao_atos.py:102`.
3. `test_3_9` — teste. O endereço da foto passa por JSONField, cuja ordem de chaves pode variar. A comparação agora confere integralmente endereço, parâmetros, fragmento, quantidade de links e minutos. `app/folha/models.py:383`, `app/folha/tests/test_gestao_atalhos.py:140`. Ordem efetivamente retornada pelo banco [nao verificado].
4. `test_duas_sessoes` — teste. O segundo login staff invalidava a primeira sessão antes dos atos. Agora são duas contas independentes, com conferência da pessoa aberta e da situação. `app/core/signals.py:46`, `app/folha/tests/test_gestao_atos.py:338`.
5. R15 `base.html`, 1366 — teste. Quatro campos ausentes na fixture. `app/folha/tests/test_smoke_gestao_folha.py:58`.
6. R15 `base.html`, 1920 — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
7. R15 `base_app.html`, 1366 — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
8. R15 `base_app.html`, 1920 — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
9. R16 `corrida` — teste. Pedido recusado pela fixture incompleta. `app/folha/tests/test_smoke_gestao_folha.py:58`.
10. R16 `500` — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
11. R16 `rede` — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
12. R16 `busca-sucesso` — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
13. R16 `busca-rede` — mesma causa. `app/folha/tests/test_smoke_gestao_folha.py:58`.
14. `test_do_numero_a_pessoa_e_ao_historico` — teste. Mesmos quatro campos ausentes. `app/folha/tests/test_smoke_gestao_folha.py:58`.

**Mutantes para o Code**

- Retirar `dia` do endereço de HE. `app/chamados/services/tarefa_do_dia.py:1116`.
- Substituir o vínculo de referência pelo atual. `app/ponto/services/fechamento_lista.py:83`.
- Limpar os filtros no salto de página. `app/folha/views_gestao.py:128` e `:172`.
- Retirar `data__range=janela` das ausências. `app/folha/services/gestao_fechamento.py:120`.
- Retirar `pessoa` do endereço de retorno dos atos. `app/ponto/views.py:1474`.

Diff na cópia, com 35 inserções e 11 remoções nos três arquivos de teste citados. AST e `git diff --check` conferidos. Resultado dos 2.441 testes e execução dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/views_gestao.py:56, testemunha=a foto publicada e o endereço canônico, RED=as 14 quedas de x_2, quem-mais-le=só a tela Folha, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 28/12 05:35 · sessao 4b2efe361131 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 185 de 340, teste 340 de 340 | proximo: Code ajustar dublês fora da lista e executar RED-CERTO | onde: app/ponto/services/espelho.py:153

Diff entregue na cópia, sem commit. Conferidos o HEAD, a sintaxe de 15 arquivos Python, `git diff --check` e a ausência de `__pycache__`. [nao verificado]

[Relatório completo r.md](/tmp/tmp.mIbJWCupQ5/r.md)

## Decisões

| Decisão | Construção |
|---|---|
| F2-9 | Consulta em lote e transporte do mapa aos produtores. `app/ponto/services/espelho.py:153`, `app/relatorios/furos.py:147` |
| F2-10 | Número lavrado preservado, inclusive zero, com marca textual comum. Dia sem lavratura apresenta o cálculo com seu rótulo. `app/ponto/services/espelho.py:178` |
| F2-11 | Total marcado pela competência efetivamente contada. `app/relatorios/cartao_pela_celula.py:404`, `app/ponto/services/espelho.py:1446` |
| F2-12 | Marca no PDF, cartão e página servida ao app. `app/relatorios/pdf_espelho.py:299`, `app/templates/ponto/espelho.html:40` |
| F2-13 | Marca na posição, no saldo da rescisão e na ficha. `app/folha/services/rescisao.py:98`, `app/colaboradores/services/ficha.py:212` |

## RED e mutantes

Provas escritas. Execução e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal a plantar |
|---|---|
| Dia lavrado antigo. `app/ponto/tests/test_espelho_conta_pendente.py:54` | `round(pago, 2)` → `horas_do_dia(None, periodos)[0]` |
| Zero lavrado. Mesmo arquivo:65 | `if linha is None:` → `if linha is None or not pago_do_dia(linha):` |
| Dia sem lavratura. Mesmo arquivo:74 | `horas, _ = horas_do_dia(linha, periodos)` → `horas = 0`. Retirar isoladamente `'mostrar_sem_apuracao': True`. |
| Duas competências. Mesmo arquivo:86 | `competencias_do_intervalo(inicio, fim, colaborador.empresa)` → `[(inicio.month, inicio.year)]`. Retirar isoladamente `resumo.update(marca_da_conta())`. |
| Espelho, cartão e PDF antes e depois do consumo. `app/relatorios/tests/test_cartao_conta_pendente.py:18` | `pendente = (colab.pk, mes, ano) in contas` → `pendente = False`. Retirar isoladamente as marcas do cabeçalho, da coluna diária e do total do PDF. Retirar `pago_txt = '0h'`. |
| Calendário, gaveta e furos. `app/colaboradores/tests/test_calendario_conta_pendente.py:15` | Retirar `**conta_do_dia(...)` ou `contas=contas` em furos. Retirar isoladamente `{{ dia.marca_conta }}` da grade. |
| Página do app e JSON nativo. `app/api/tests/test_conta_pendente_webview.py:11` | Retirar isoladamente as marcas do dia e do total. Substituir o retorno nativo por `return Response({'erro': 'Atualize o app'}, status=426)`. |
| Caso de origem. `app/ponto/tests/test_espelho_conta_pendente.py:122` | `contas=contas` → `contas={}` na chamada de `montar_dias`. |
| Rescisão e ficha. `app/relatorios/tests/test_cartao_conta_pendente.py:50` | Retirar a projeção de `marca_da_conta()` do saldo e `horas['conta_chegando'] = r['conta_chegando']` da ficha. |
| Custo com 1 e 300 pessoas. `app/ponto/tests/test_espelho_conta_pendente.py:97`, `app/colaboradores/tests/test_calendario_conta_pendente.py:33` | Substituir `conta_pendente(pessoas=pessoas, ...)` por consultas individuais dentro de um laço. |

## Testes vizinhos [nao verificado]

Extensões pelo aval TARDE-TRES-ITENS-2612-1415 (`app/docs/CORTES.md:2246`).

- O48 ganha o ramo pendente, preservando a leitura online sem pendência. `app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122`
- Calendário conserva a identidade da linha lavrada. `app/colaboradores/tests/test_calendario_le_dia_pago.py:180`
- S3 confere a marca no total lavrado. `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:215`
- App confere a marca na página servida e a compatibilidade do JSON. `app/api/tests/test_espelho_app_fonte_e_geometria.py:91`

## Achados fora da lista autorizada

Dublês que precisam receber a nova carga financeira ou o argumento `contas`:

- `app/relatorios/tests/test_ramo2_c15_pdf.py:34`
- `app/relatorios/tests/test_lavratura_parcial.py:21`
- `app/ponto/tests/test_ramo2_heranca_vao.py:714`
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:511`
- `app/chamados/tests/e3_lu3_apoio.py:31`

Impacto efetivo na suíte **[nao verificado]**. [nao verificado]

## O que o lote 3 recebe

Mapa por pessoa e competência, incluindo obrigações recuperáveis e esgotadas, e componente textual compartilhado. `app/ponto/services/conta_pendente.py:4`, `app/ponto/services/espelho.py:145`

## Pendências de certificação

RED-CERTO, mutantes, suíte, igualdade OFF, medidas de consultas, consumo financeiro e leitura final **[nao verificado]**. O custo adicional da medição também requer reconferência. `app/folha/porta_export.py:560`

**LEI-AKITA** — origem=`app/ponto/services/espelho.py:178`, testemunha=`conta_pendente` e número gravado, RED=os do lote 2, quem-mais-le=cartão, PDF, calendário, furos, app e rescisão, juízes novos=0, padrão=Single Source of Truth.

## 28/12 05:32 · sessao 3785919bf7f2 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: achado | produto 90 de 90, teste 150 de 150 | proximo: Code confere REDs, mutantes e sonda | onde: app/folha/retrato_folha.py:1643

**Decisões construídas**

- D-1 — Carga restrita a pessoa, dia e geradora. A carga direta continua completa. `app/escala/alimentacao.py:54-83`.
- D-2 — A escolha continua em `vinculo_do_dia`, incluindo a alimentação das geradoras pelo `mais=`. `app/escala/alimentacao.py:248,376-379`.
- D-3 — Frescor em duas consultas para todo o universo, preservando ordem e rótulos. `app/folha/retrato_folha.py:1643-1674`.
- D-4 — Corte adicional dos campos e junções dos vínculos na abertura por motivos. O clique individual continua recebendo o vínculo completo. `app/folha/views_gestao.py:216,320`, `app/escala/alimentacao.py:155-158`.

**Consultas**

Pelo anexo x_2, saem 14 consultas do frescor (16 → 2). A redução prevista para dezembro é empresa 2 de 37 → 23 e Todas de 36 → 22. `app/folha/retrato_folha.py:1652-1657`. [nao verificado]

**RED-CERTO**

| RED | BASE prevista | Teste | [nao verificado]
|---|---|---|
| 4.1 | Cai, 5 contra 17 consultas | `app/folha/tests/test_frescor_do_retrato.py:165` |
| 4.2 | Passa | `app/folha/tests/test_frescor_do_retrato.py:183` |
| 4.3 | Cai pela presença do DNA no SQL | `app/escala/tests/test_carregadores_contrato.py:146` |
| 4.4 | Passa | `app/escala/tests/test_carregadores_contrato.py:159` |
| 4.5 | Passa, pela leitura estática | `app/folha/tests/test_gestao_situacao.py:220` |

Execução dos REDs [nao verificado].

**Mutantes para o Code aplicar**

- **4.1** — `app/folha/retrato_folha.py:1661-1662`

  Antes:
  ```python
  _lav = _lavras.get((_eid, _m, _an))
  _novo = _fechamentos.get((_eid, _m, _an))
  ```

  Depois:
  ```python
  _r = RetratoFolha.objects.filter(empresa_id=_eid, mes=_m, ano=_an).first()
  _lav = _r.lavrado_em if _r is not None else None
  _novo = FechamentoMensal.objects.filter(
      colaborador__empresa_id=_eid, mes=_m, ano=_an
  ).aggregate(_x=Max('atualizado_em'))['_x']
  ```

- **4.2** — `app/folha/retrato_folha.py:1655-1662`

  Trocar `.values_list('colaborador__empresa_id', 'mes', 'ano')` por `.values_list('mes', 'ano')`, a chave do mapa por `(_m, _an)` e a leitura por `_fechamentos.get((_m, _an))`.

- **4.3** — `app/escala/alimentacao.py:376`

  `_cels = celulas_do_periodo(_ids, _ini, _fim, somente_geradora=True)` → `_cels = celulas_do_periodo(_ids, _ini, _fim)`.

- **4.4** — `app/escala/alimentacao.py:290`

  `ger = getattr(cel, 'escala_geradora_id', None)` → `ger = None`.

- **4.5** — `app/folha/services/gestao_fechamento.py:82`

  `por_id = {f.colaborador_id: f for f in mensais}` → `por_id = {c.pk: f for c in pessoas if (f := mensais.filter(colaborador_id=c.pk).first()) is not None}`.

- **D-4**, guarda adicional em `app/folha/tests/test_gestao_situacao.py:353` — trocar `somente_vigencia=not colunas` por `somente_vigencia=False` em `app/folha/views_gestao.py:321`.

**Guardas existentes**

Os carregadores mantêm os argumentos anteriores. Conferir especialmente os dublês de aridade fixa em `app/ponto/tests/test_juiz_unico_eventos.py:168` e `app/ponto/tests/test_ramo2_heranca_vao.py:585,640`, caso alcancem o novo argumento `somente_geradora`. [nao verificado]

**Entrega e pendências**

Diff de sete arquivos, com 57 inclusões e 33 exclusões de produto e 147 inclusões e três exclusões de testes. Leitura sintática por AST e `git diff --check` passaram. [nao verificado]

Suite, mutantes, igualdade dos números nos dez recortes e metas de 202 ms e 262 ms [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/alimentacao.py:376, testemunha=CelulaDia.escala_geradora por vinculo_do_dia, RED=4.1–4.5, quem-mais-le=app/ponto/services/fechamento_lista.py:83, app/folha/services/ranking_he.py:141, app/folha/fora_da_folha.py:227, juizes novos=0, padrao=Single Source of Truth.

## 28/12 05:22 · sessao eb35b1517a60 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: E | mesma classe: sim | regressao da volta: 2 | ja no ar hoje: 4 | perguntas de lei: 0 | onde: CLAUDE.md:277

**Contagem:** P3 e P4 são regressões em relação à versão anterior à volta. Somente P3 é inédito em relação ao ar. P4 reabre uma falha herdada. `app/templates/core/config/usuarios_ad.html:191`, `app/colaboradores/services/desligamento.py:186-188`.

As comparações foram feitas pelas cópias dos três hashes. A identidade Git delas está [nao verificado].

## 1. Mesma classe? Sim.

- x_2, bloqueio 1: “Escalada em dois passos”. x_4, bloqueios 1 e 2: acesso superusuário mediante credencial anterior à promoção. `app/core/credenciais.py:257-267,298-306`.
- x_2, bloqueio 5: “CPF antigo regravado silenciosamente”. x_4, bloqueios 4 e 5: restauração silenciosa de dados antigos. `app/colaboradores/services/colaborador.py:163-168`.

O gatilho do LAÇO por classe está satisfeito. `CLAUDE.md:223-227`.

## 2. Impacto

| Bloqueio x_4 | Universo e frequência conhecidos |
|---|---|
| 1. Senha própria | 16 comuns com `gerir_usuarios`, 17 comuns ativos potencialmente promovíveis. 20 resets por comuns e uma promoção em 180 dias. Coincidência e exploração [nao verificado]. `x_5_producao_hoje.txt:2,10,15-16` |
| 2. WebView | Mesmo universo. Uma promoção em 180 dias. Quantidade de links emitidos e intercalações [nao verificado]. `x_5_producao_hoje.txt:2,10,15` |
| 3. Ficha errada | 10 superusuários podem promover. Uma promoção em 180 dias. Trocas de ficha durante a resposta [nao verificado]. `x_5_producao_hoje.txt:2,15` |
| 4. Agendamento | Um agendamento vivo. Zero colaboradores diretamente ligados a superusuário. Uma conta da equipe diretamente ligada a colaborador. A identidade do agendamento e sua frequência de substituição [nao verificado]. `x_5_producao_hoje.txt:12-15` |
| 5. Formulário antigo | 16 comuns podem editar postos. Número de editores de cadastro, contas expostas e frequência de alteração do documento [nao verificado]. `x_5_producao_hoje.txt:11-13` |

Colaboradores efetivamente afetados, minutos por competência e dinheiro exportado errado [nao verificado]. A medida disponível não permite dispensar a proteção expressamente exigida pelo corte. `CLAUDE.md:250-253`, `app/docs/CORTES.md:2871`.

## 3. Comparação com o ar

`3935:` identifica a versão no ar. Referências sem prefixo identificam a volta.

| Bloqueio | Hoje | Passos no ar | Passos na volta |
|---|---|---|---|
| 1 | **Pior** | Comum redefine senha de super diretamente. Também pode redefinir senha de comum antes da promoção, que conserva a senha. `3935:app/core/views_usuarios.py:70-89,324-352` | Reset direto recusado. Promoção troca senha. Troca da própria senha iniciada anteriormente sobrescreve a provisória. `app/core/credenciais.py:65-69,257-267,298-306` |
| 2 | **Pior** | Promoção conserva credencial e links. Usuário autenticado emite e consome link com a conta promovida. `3935:app/core/views_usuarios.py:82-83`, `3935:app/api/views.py:2995-3023`, `3935:app/core/views.py:1252-1259` | Promoção invalida links pendentes. Emissão iniciada antes pode terminar depois. Consumo iniciado antes também pode carregar a conta já promovida. `app/core/credenciais.py:266`, `app/api/views.py:2995-3023`, `app/core/views.py:1252-1259` |
| 3 | **Não existe** | Promoção somente recarrega a ficha. `3935:app/templates/core/config/usuarios_ad.html:177-192` | Super promove uma conta, seleciona outra e recebe a primeira senha na segunda ficha, sem identificação do titular. `app/templates/core/config/usuarios_ad.html:112-125,185-192` |
| 4 | **Igual no efeito** | Cadastro antigo restaura agendamento substituído. Cron aceita o histórico anterior e bloqueia a conta. `3935:app/colaboradores/services/colaborador.py:152-161`, `3935:app/colaboradores/services/desligamento.py:160-166,230-231` | Cadastro continua restaurando data e motivo anteriores. Cron reconhece a intenção antiga e efetiva sem conferir o privilégio do autor. `app/colaboradores/services/colaborador.py:163-168`, `app/colaboradores/services/desligamento.py:161-188,233-234` |
| 5 | **Igual** | Formulário aberto com valor A, alteração para B, envio do formulário antigo. A é gravado novamente no cadastro e no login. `3935:app/colaboradores/views.py:1545-1552,1584-1587` | Repete os passos porque A é interpretado como alteração expressa. `app/colaboradores/views.py:1562-1569,1601-1606` |

**O que a chave efetivamente fecha:**

| Poder da conta comum hoje | Porta fechada pela chave |
|---|---|
| Alterar setor de conta, criar, editar ou excluir setor | `3935:app/core/views_usuarios.py:191-206,239-254,356-385` → `app/core/views_usuarios.py:217-227,268-278,388-411` |
| Conceder e retirar direitos | `3935:app/core/views_quadro.py:14-45` → `app/core/views_quadro.py:22-23` |
| Criar conta da equipe | `3935:app/core/views_usuarios.py:262-280,309-316` → `app/core/views_usuarios.py:289-290,335-345` |
| Alterar perfil de colaborador | `3935:app/colaboradores/views.py:1727-1737` → `app/core/credenciais.py:186-197` |
| Editar dados, redefinir senha e bloquear diretamente superusuário | `3935:app/core/credenciais.py:185-204` → `app/core/credenciais.py:65-69,245-253,270-280` |

Nenhum dos cinco demonstra ampliação de autorização direta frente ao ar. P3 cria uma possibilidade nova de entregar senha superusuária à pessoa errada, que passaria a ter acesso indevido. Entrega efetiva [nao verificado]. `app/templates/core/config/usuarios_ad.html:185-192`.

## 4. Julgamento pelo PRINCÍPIO

| Bloqueio | No ar | Na volta |
|---|---|---|
| 1 | Bug herdado | «Entrega obrigatoria [...] nao cumprida». Proteção da senha superusuária incompleta. |
| 2 | Bug herdado | «Entrega obrigatoria [...] nao cumprida». A credencial anterior ainda permite alcançar a conta protegida. |
| 3 | Inexistente | «Regressao criada pela volta». |
| 4 | Corrupção herdada | «Corrompe ou mistura dado em silencio». A volta também reabre a efetivação que a primeira construção recusava. |
| 5 | Corrupção herdada | «Corrompe ou mistura dado em silencio» e «bug provado no caminho da fatia». |

Fundamento dos cinco: `CLAUDE.md:166-171`, `app/docs/CORTES.md:2871,2882`. Nenhum reúne as condições para saldo elegível de ESTRUTURA. `CLAUDE.md:169-173`.

## 5. Decisão E — encerrar

A redução possível por mera retirada de código não fecha o portão.

| Retirada examinada | Consequência |
|---|---|
| Apresentação da senha nova em `app/templates/core/config/usuarios_ad.html:179-195` | Elimina P3, mas deixa a senha provisória sem entrega ao promotor. |
| Troca de senha acrescentada em `app/core/credenciais.py:257-267`, `app/core/views_usuarios.py:99` e `app/core/admin.py:170-174` | Reabre x_2 nº 1, que já existe no ar. P1 e P2 voltam inclusive na sequência simples. |
| Dispensa de autorização do cron em `app/colaboradores/services/desligamento.py:186-188,234` | Reabre x_2 nº 4, interrupção do lote, inexistente no ar. Permanece a restauração silenciosa do agendamento. |
| Proteção acrescentada em `app/colaboradores/services/colaborador.py:163-168` | Reabre x_2 nº 5, existente no ar. P5 continua. |

A cura de x_2 nº 6, ordem das travas administrativas, pode permanecer. `app/core/admin.py:137-191`. Sua permanência não resolve os cinco bloqueios.

**DECIDIDO PELA LEI — CLAUDE.md:277-281, PRINCÍPIO: E | contestavel.**

Teto gasto, entrega obrigatória incompleta e nenhuma redução admissível demonstrada. Perguntas de lei: zero. Outra volta exige novo aval de escopo. `CLAUDE.md:203-207,231-236`.

## 6. As duas opções

- **Encerrar e guardar a cópia.** Zero linhas novas. Continuam abertas as portas atuais de alteração de contas e direitos. `3935:app/core/views_usuarios.py:324-352`.
- **Autorizar mais uma volta.** Estimativa de 50–86 linhas de produto e 105–165 de teste, a confirmar [nao verificado]. Até a prova final, permanece o risco de acesso indevido e restauração de dados antigos. `CLAUDE.md:166-171`. [nao verificado]
- P1: 18–30 + 30–45 linhas. `app/core/credenciais.py:298`, `app/core/views.py:286`, `app/api/views.py:2880`, `app/api/views_core.py:1203`.
- P2: 20–32 + 35–50. `app/api/views.py:2995`, `app/core/views.py:1252`.
- P3: 3–6 + 10–20. `app/templates/core/config/usuarios_ad.html:191`.
- P4: 1–3 + 15–25. `app/colaboradores/services/colaborador.py:163`.
- P5: 8–15 + 15–25. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1562`.
- Provas concentradas em `app/core/tests/test_chave_contas.py:191,323,546,752` e `app/core/tests/test_webview_bridge.py:22`. Contagem efetiva [nao verificado].

## 7. Quatro pontos e miolo

- **Quatro pontos:** nenhuma dependência da chave demonstrada nos respectivos caminhos. Podem construir e pousar independentemente, respeitados os próprios avais e portões. `app/chamados/views.py:458-478`, `app/chamados/services/resolver_caso.py:270-290`, `app/escala/admin.py:20-28`, `app/escala/views_wizard.py:166-178`. Conteúdo efetivo de `refs/rescaldo/escopo-quatro3` [nao verificado].
- **Miolo:** pode construir em cópia expressamente. A chave no ar não é condição literal para seu pouso. Este depende da ordem e da equivalência comprovada dos 33 direitos. Contrato e prova efetiva [nao verificado]. `app/docs/CORTES.md:2872,2879-2882`, `app/docs/PROMPTS.md:3677`.

O setor Campo espera o miolo. A virada espera a competência entregue e o aval específico. `app/docs/CORTES.md:2870,2877-2878`.

## 28/12 05:21 · sessao ea45d196496e · - · - · origem=Ronald (tmux)

- Chave fecha a concessão de direitos, criação e alteração de setores, criação de contas da equipe, alteração de perfil e edição/reset/bloqueio de superusuários. A conta comum pode hoje exercer essas operações pelas portas de `app/core/views_usuarios.py:191-389`, `app/core/views_quadro.py:14-45` e `app/colaboradores/views.py:1727-1737` da base. Na volta, as recusas estão em `app/core/views_usuarios.py:217,268,289,361,388`, `app/core/views_quadro.py:22` e `app/core/credenciais.py:65-69,186-187`.
- Miolo pode construir em cópia expressamente. A letra não estabelece a chave como condição explícita de pouso do miolo, embora exija respeito à ordem e igualdade dos direitos. `app/docs/CORTES.md:2872,2879-2882`; `app/docs/PROMPTS.md:3677`. Campo espera o miolo e a virada espera a competência entregue e autorização. `app/docs/CORTES.md:2870,2877-2878`.
- Os arquivos dos quatro pontos identificados em x_3 são iguais entre a base e a volta, inclusive o juiz de acesso. Não há dependência demonstrada da chave. A autorização específica, o conteúdo da referência e seus portões de pouso permanecem [nao verificado]. `app/chamados/views.py:458-478`, `app/chamados/services/resolver_caso.py:270-290`, `app/escala/admin.py:20-28`, `app/escala/views_wizard.py:166-178`. Dois saldos continuam registrados em `app/docs/BACKLOG.md:882-883`, conforme `app/docs/CORTES.md:2885`.

## 28/12 05:20 · sessao 7dfd03854440 · - · - · origem=Ronald (tmux)

- **#1 — No ar, pior.** A conta comum com `gerir_usuarios` pode redefinir diretamente a senha de uma conta superusuária, editar seus dados e bloquear seu acesso. A promoção conserva a senha conhecida. No ar, `app/core/views_usuarios.py:16-17,70-89,324-352` e `app/core/credenciais.py:185-203`. Na volta, a proteção recusa reset direto, e a promoção troca a senha, mas a troca própria ainda pode sobrescrevê-la depois dessa promoção (`app/core/credenciais.py:65-69,257-267,283-306`). A gravação restrita à senha já existia antes da volta (`8af092ee/app/core/credenciais.py:268`). A intercalação idêntica no ar pode inclusive desfazer a promoção pelo save completo, embora o ataque sequencial já baste (`3935de20b/app/core/credenciais.py:222-223`).
- **#2 — No ar, pior.** A promoção mantém senha e tokens anteriores. A emissão e o consumo do link têm o mesmo código no ar e na volta (`app/api/views.py:2995-3023`, `app/core/views.py:1252-1259`). A volta invalida os links pendentes, mas deixa as duas janelas concorrentes (`app/core/credenciais.py:266`). Conta staff sem vínculo pessoal também pode obter os tokens pelo login desktop da API (`app/api/login_helpers.py:88-99,145-162`, `app/api/views.py:217-257`).
- Ambos bloqueiam pela frase “o bug provado no caminho da fatia e a entrega obrigatoria […] nao cumpridos” (`CLAUDE.md:167-171`). Retirar a rotação de senha reabre x2 #1. Retirar a invalidação do link permite novamente seu uso sequencial. Nenhuma redução resolve esses dois.
- Impacto potencial de 16 comuns contra 17 contas comuns promovíveis, com uma promoção e 20 resets por comuns em 180 dias. No ar, há dez superusuários diretamente alcançáveis pelo reset. Ocorrência e frequência das intercalações [nao verificado]. `x_5_producao_hoje.txt:2,10-15`.
- Estimativa de cura de #1, 18–30 linhas de produto em `core/credenciais.py`, `core/views.py` e nos dois kernels da API, mais 30–45 de teste (`core/tests/test_chave_contas.py:752-772`). #2, 20–32 de produto em `api/views.py` e `core/views.py`, mais 35–50 de teste (`core/tests/test_webview_bridge.py:22-51`). Contagem efetiva e execução [nao verificado].

## 28/12 05:20 · sessao 184a97e1ec04 · - · - · origem=Ronald (tmux)

Dos três bloqueios examinados, dois reproduzem falhas que já existem no ar e um é regressão da volta.

| Bloqueio x_4 | Estado no ar | Efeito da redução |
|---|---|---|
| 3. Senha na ficha errada | Não existe. A promoção anterior apenas recarrega a ficha. `3935:app/templates/core/config/usuarios_ad.html:177-192` | Retirar a apresentação elimina a mistura, mas perde a entrega da senha provisória. Retirar a troca de senha reabre x_2 #1. `app/core/views_usuarios.py:97-105` |
| 4. Agendamento restaurado | Igual. O cadastro grava todos os campos e o cron aceita a intenção anterior. `3935:app/colaboradores/services/colaborador.py:152-161`, `3935:app/colaboradores/services/desligamento.py:160-166,230-231` | Retirar a dispensa da autorização na efetivação reabre x_2 #4, inexistente no ar. `app/colaboradores/services/desligamento.py:186-188,234` |
| 5. Formulário antigo restaura identificador | Igual. O formulário antigo é interpretado como alteração expressa. `3935:app/colaboradores/views.py:1545-1552,1584-1587` | Retirar a proteção da gravação reabre x_2 #5, já existente no ar. `app/colaboradores/services/colaborador.py:163-168` |

Estimativas de cura, ainda [nao verificado]:

- #3: 3–6 linhas de produto e 10–20 de teste. `app/templates/core/config/usuarios_ad.html:191`, `app/core/tests/test_chave_contas.py:191-221`.
- #4: 1–3 linhas de produto e 15–25 de teste. `app/colaboradores/services/colaborador.py:163-168`, `app/core/tests/test_chave_contas.py:323-342`.
- #5: 8–15 linhas de produto e 15–25 de teste. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1562-1606`, `app/core/tests/test_chave_contas.py:546-560`.

**E**, pois a redução não encerra os bloqueios remanescentes. `CLAUDE.md:166-171`.

## 28/12 05:17 · sessao e2a4aa6bfc02 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 3124030f54ebc542abe2501e436014887eda4e72 | proximo: voltar ao Ronald | onde: app/core/credenciais.py:298

## Bloqueios

1. **P1 — Troca da própria senha durante a promoção.** C redefine a senha de T, entra como T e inicia uma troca de senha. S promove T depois da conferência da senha atual e antes da gravação. C prossegue, sobrescreve a provisória e consegue entrar como superusuário. O escritor não relê a credencial sob trava. Mesma classe do bloqueio 1 de x_4. `app/core/views.py:286-299`, `app/core/credenciais.py:298-306`, `app/api/views.py:2880-2915`, `app/api/views_core.py:1203-1238`. RED faltante: intercalar a promoção no RED70 e exigir a sobrevivência da provisória.

2. **P1 — WebView atravessa a promoção.** C autentica a emissão do link como T. S promove T e inutiliza os tokens existentes. C conclui a emissão depois disso e consome o novo link. O bridge autentica com a conta já promovida. Também há janela entre marcar o token consumido e carregar seu usuário. Mesma classe do bloqueio 1 de x_4. `app/api/views.py:2995-3024`, `app/core/credenciais.py:267`, `app/core/views.py:1252-1259`. RED faltante: intercalar a promoção nos dois momentos do bridge real.

3. **P2 — Provisória apresentada na ficha errada.** S confirma a promoção de T, seleciona outra conta enquanto o POST está pendente e recebe a resposta depois de carregar a segunda ficha. A senha de T substitui essa ficha sem identificar T. O reset anterior identifica expressamente o titular. Regressão da volta. `app/templates/core/config/usuarios_ad.html:112-125,185-192,220-228`. RED faltante: variante do navegador da linha 191 com resposta retida e seleção de outra conta.

4. **P3 — Agendamento substituído pode voltar.** C agenda T para D1 e inicia edição ordinária do cadastro. S promove T e substitui o agendamento por D2. C conclui o save antigo, restaurando D1 e seu motivo. O histórico de D1 continua existente e o cron aceita essa intenção antiga, bloqueando T. Mesma classe de corrupção silenciosa do bloqueio 5 de x_4, agravada pela dispensa de ator na efetivação. `app/colaboradores/views.py:1601-1606`, `app/colaboradores/services/colaborador.py:159-168`, `app/colaboradores/services/desligamento.py:161-187,200-209`. RED faltante: variante intercalada do RED22.

5. **P5 — Formulário antigo ainda restaura CPF.** C abre a edição de uma conta comum com CPF A. S altera para B. C envia o formulário antigo depois da alteração. A view carrega B, interpreta A como troca intencional e grava novamente A na pessoa e na conta. O teste atual intercala somente depois da leitura da instância. Mesma classe do bloqueio 5 de x_4. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1492-1496,1561-1569,1601-1606`. RED faltante: GET anterior à alteração e POST posterior, exigindo preservação de B.

## Demais conferências

- **P1:** promoção sequencial troca a senha dentro do atomic. Rebaixamento conserva a senha. Senha anterior, sessão anterior, JWT carimbado e token WebView pendente têm provas sequenciais. `app/core/views_usuarios.py:83-105`, `app/core/tests/test_chave_contas.py:151-189`.
- **Admin:** criação por comum recusada. Promoção de conta existente troca a senha dentro da transação. `app/core/admin.py:117-118,153-174`. Troca obrigatória pelo login nativo [nao verificado].
- **Sigilo:** a provisória fica fora dos valores da trilha e da URL construída. A prova consulta LogAuditoria e LogEntry. Vazamento por infraestrutura, cookies ou logs externos [nao verificado]. `app/core/credenciais.py:112-126,244-268`, `app/core/tests/test_chave_contas.py:187-189`.
- **P2:** promoção, rebaixamento e recusa sequenciais coerentes. Os demais chamadores encontrados são testes. `app/core/views_usuarios.py:84-105`, `app/templates/core/config/usuarios_ad.html:179-195`, `app/core/tests/test_u1_niveis.py:37-56`.
- **P3:** agendar conta já superusuária exige a chave. O POST manual entrega sempre uma proposta. O cron passa `None`. `app/colaboradores/services/desligamento.py:173-175`, `app/colaboradores/views.py:1719-1721`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`.
- **P4:** as quatro portas do Admin e a promoção adquirem Colaborador antes de User. Admissão cria User novo e a gaveta trabalha com LigacaoConta. Nenhum ciclo adicional demonstrado nesses caminhos. `app/core/admin.py:137-191`, `app/core/views_usuarios.py:91-92`, `app/colaboradores/views.py:1419-1449`, `app/colaboradores/services/estrutura.py:370-459`.
- **P5:** os três chamadores de produção de `salvar_inteiro` foram contemplados. A releitura protege a instância antiga e a troca expressa sincroniza o login. `app/colaboradores/views.py:438,1603-1606,1660`, `app/colaboradores/services/colaborador.py:163-168`.
- **P6:** contraprovas de leitura, senha, acesso, CPF intencional, desligamento e reativação comuns presentes. `app/core/tests/test_chave_contas.py:643-699`.
- **P7:** os REDs sequenciais têm motivo de queda no código antigo. O navegador espera condições do DOM e troca o cliente antes de entregar a ficha, sem atraso fixo para acertar a recusa. Execução [nao verificado]. `app/core/tests/test_chave_contas.py:151-221,323-342,481-494,546-560`, `app/core/tests/navegador_com_portas.py:164-171`.

## x_7 e defeito plantado

- **Selo:** passou a aceitar trilha por chamada transitiva no mesmo arquivo. A retirada da trilha de `_gravar_acesso` continua acusando `definir_acesso`. A análise é existencial, sem garantia por ramo. `app/core/tests/test_bug116_credencial_deixa_trilha.py:199-224`.
- **Travas:** o lote agora trava todos os PKs capturados ainda existentes, inclusive conta que deixou de satisfazer o filtro original. A exclusão conserva o filtro e o limite dos PKs. `app/core/admin.py:185-191`, `app/core/credenciais.py:61-62`.
- **Teste sem banco:** a porta simulada recebe a credencial e continua examinando a cascata do desligamento. `app/chamados/tests/test_os6_relogio_memoria.py:225-274`.
- **P8:** retiradas as duas menções a `is_superuser`, a guarda de `senha_de_promocao` ainda relê a conta promovida e recusa o ator comum. Isso alcança também a autopromoção. O atomic externo desfaz a gravação. Retirada também essa última guarda, o RED33 deve cair na comparação do retrato. `app/core/admin.py:153-174`, `app/core/credenciais.py:65-80,248-263`, `app/core/tests/test_chave_contas.py:83-87,437-441`. Falta prova isolada das guardas administrativas.

**Fila:** sete saldos herdados, incluindo a gaveta retirada pelo teto, conforme x_5 e x_6, mais a prova isolada do P8, dono Testes. Persistência dos saldos no registro [nao verificado]. [nao verificado]

Identidade Git, exploração em produção e resultados de execução [nao verificado]. Os bloqueios decorrem das portas de produção identificadas no código, pelo PRINCÍPIO de `CLAUDE.md:166-173`.

## 28/12 05:11 · sessao 1f19d33bb821 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 299 de 480, teste 620 de 620 | proximo: Code ajustar os dublês fora da lista e executar RED-CERTO | onde: app/ponto/services/conta_pendente.py:8

Diff entregue na cópia, sem commit. Análise sintática dos 22 arquivos alterados e `git diff --check` concluídos. Certificação pelo Code **[nao verificado]**. [nao verificado]

## Decisões

| Decisão | Construção |
|---|---|
| F2-1 | Pergunta única em lote, usando os dias da obrigação e o cadastro vigente. `app/ponto/services/conta_pendente.py:8` |
| F2-2 | Obrigações financeiras sem baixa, inclusive excepcionais e esgotadas. Deduplicação por pessoa e competência. `app/ponto/services/conta_pendente.py:33` |
| F2-3 | Juiz registrado com o corte literal autorizado. `app/core/juizes.py:330` |
| F2-4 | Quarta trava antes das saídas antecipadas do classificador. `app/folha/export.py:962` |
| F2-5 | Reconferência da aprovação sob Empresa e Colaborador, com nomes dos pulados. `app/ponto/services/fechamento.py:1658`, `app/ponto/views.py:1397` |
| F2-6 | Tranca consulta toda a empresa dentro da transação, inclusive pessoas sem mensal. `app/ponto/services/fechamento.py:1820` |
| F2-7 | TXT conserva sua montagem, com o número efetivamente carimbado na trilha e a frase condicional na recusa. `app/folha/views.py:249`, `app/folha/views.py:345` |
| F2-8 | Recuperáveis excluídos da cobertura estrutural dos dois laços e do cartão, com contador persistido. Esgotados permanecem medidos. `app/folha/porta_export.py:547`, `app/folha/porta_export.py:710`, `app/folha/porta_export.py:830` |

A coleta de HE necessária ao retrato foi preservada durante a exclusão estrutural, pois esse retrato participa da decisão de entrada no TXT. `app/folha/porta_export.py:555`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:47`

## RED e mutantes

Provas escritas. Motivo efetivo do RED e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal a plantar |
|---|---|
| Financeiro vivo, morto, baixado e ordinário. `app/ponto/tests/test_conta_pendente.py:34` | Acrescentar `.filter(esgotado=False)` à consulta financeira. |
| Falha dupla, cinco tentativas e exclusão. `app/ponto/tests/test_conta_pendente.py:48` | `batidas = list(...)` → `batidas = []`. Separadamente, `exclusoes = list(...)` → `exclusoes = []`. |
| Deduplicação por competência. `app/ponto/tests/test_conta_pendente.py:64` | `competencia_do_fato(cadastro[cid], dia)` → `(dia.month, dia.year)`. |
| Transferência com desdobramento. `app/ponto/tests/test_conta_pendente.py:73` | Filtrar os pedidos por `pedido_recalculo__empresa_id` original. |
| Aprovação individual, cega e selecionada. `app/ponto/tests/test_aprovacao_conta_pendente.py:58` | `IGNORA_NO_SELECIONADO = ('conta_vazia',)` → `('conta_vazia', 'conta_pendente')`. |
| Travas coexistentes. `app/ponto/tests/test_aprovacao_conta_pendente.py:66` | Mover `'conta_pendente'` para o fim de `ORDEM_TRAVA`. |
| Tranca com obrigação de pessoa sem mensal. `app/ponto/tests/test_aprovacao_conta_pendente.py:76` | Retirar `raise ContaPendente(nomes)`. |
| TXT durante a espera. `app/folha/tests/test_txt_conta_pendente.py:86` | Acrescentar `'conta_pendente'` a `TRAVAS_FORA_DO_CARIMBO_DO_TXT` ou fazê-la alterar `item['status']` para `'fora'`. |
| Guarda sem mensal elegível. `app/folha/tests/test_txt_conta_pendente.py:96` | Retirar `if conta_pendente(...)`, tornando a frase incondicional. |
| Cobertura com recuperável e morto. `app/folha/tests/test_porta_conta_pendente.py:50` | `if estado == RECUPERAVEL` → `if estado == ESGOTADA`. |
| Segundo universo e cartão. `app/folha/tests/test_porta_conta_pendente.py:50`, `:58` | `_com_dado - _vistos - recuperaveis` → `_com_dado - _vistos`. Separadamente, retirar o `continue` do cartão. |
| Persistência do contador. `app/folha/tests/test_porta_conta_pendente.py:67` | `'contas_chegando': r.get('contas_chegando', 0)` → `'contas_chegando': 0`. |
| Custo com 1 e 300 pessoas. `app/ponto/tests/test_conta_pendente.py:81` | Substituir a consulta em lote por consultas dentro de um laço por pessoa. |

## Concorrência e TXT

- **Concorrência:** `TransactionTestCase`, conexões independentes e barreiras com prazo. Foram escritas as intercalações de batida primeiro, obrigação sem pedido primeiro e aprovação primeiro. Mutantes: `pendentes = conta_pendente(...)` → `pendentes = {}`, antecipar a consulta para antes de `travar_entrega` ou deslocar a escrita para fora do `atomic`. `app/ponto/tests/test_aprovacao_conta_pendente.py:127`
- **Dois TXT:** isolamento por rollback integral entre os cliques, confrontando conteúdo, matrícula, rubrica, quantidade, tentativa e carimbo. A prova também consulta a HE nova pela L-097 e exige mudança efetiva de veredito. Mutantes: retirar `transaction.set_rollback(True)`, conferir apenas a fotografia anterior ou omitir a mudança de veredito. `app/folha/tests/test_txt_conta_pendente.py:115`
- **Caso de origem:** col707, 24/12/2026, 07:00:07, competência 01/2027. A fixture sintética foi ampliada com rubrica exportável conhecida e aprovação durante a espera. Valores reais de produção **[nao verificado]**. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199`

Execução PostgreSQL, igualdade efetiva dos TXT e medição das consultas **[nao verificado]**.

## Testes vizinhos [nao verificado]

- Quarta trava e mensagem nominal. `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:125`
- Trava antes da saída antecipada do classificador. `app/folha/tests/test_contrato_export_um_juiz.py:153`
- Carimbo do TXT sem dispensa da pendência. `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:284`
- Quantidade efetivamente aprovada. `app/folha/tests/test_porta_folha.py:44`
- Reconferência sob as duas travas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271`
- Exibição condicional da exclusão medida. `app/folha/tests/test_porta_do_export.py:589`

## Achado fora da lista autorizada

Três fixtures sem banco precisam fornecer a nova resposta do juiz por meio de seus dublês:

- `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:11`
- `app/folha/tests/test_ferias_com_batida.py:116`, compartilhada também por `app/folha/tests/test_retrato_portas_ferias_com_batida.py:81`
- `app/folha/tests/test_raiox_dias_deriva.py:26`

Esses arquivos estão fora da lista desta entrega. O efeito na suíte permanece **[nao verificado]**. [nao verificado]

## O que os lotes 2 e 3 recebem

Mapa por `(colaborador_id, mês, ano)`, com estados `RECUPERAVEL` e `ESGOTADA`, disponível para os leitores financeiros e suas telas. `app/ponto/services/conta_pendente.py:4`

**Pendente de certificação:** RED-CERTO, mutantes, suíte inteira, concorrência, igualdade dos TXT, custos efetivos e opus final **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/conta_pendente.py:8, testemunha=EventoCelula.pedido_recalculo e marca da batida, RED=os do lote 1, quem-mais-le=aprovação, TXT, medida e telas, juizes novos=conta_pendente (CORTES.md:2244), padrao=Single Source of Truth

## 28/12 05:04 · sessao f41ac44dcfd7 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | tempo estimado 15 min [nao verificado] | perguntas de lei: 0 | onde: app/folha/views_retrato.py:164

```python
"""Sonda FOLHA-GESTAO-ETAPA-3. Django carregado. PostgreSQL de ensaio."""
import sys
sys.dont_write_bytecode = True
import logging
import os
import re
from html.parser import HTMLParser
from statistics import median
from time import perf_counter
from urllib.parse import urlencode
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.core.cache import cache
from django.db import connection, transaction
from django.test import RequestFactory, override_settings
from django.urls import resolve, reverse

from colaboradores.mixins import tem_acao
from colaboradores.models import Empresa, PreferenciaUI
from folha.views_gestao import gestao_folha

logging.disable(logging.CRITICAL)
RF = RequestFactory()
ERROS = 0
COLS = "pront folha causa trabalhadas noturnas extras dsr abertos status".split()
ROT = dict(total="Total", ativos="Ativos", desligados="Desligados",
           outros="Afast./férias", aprovados="Aprovados", pendentes="Pendentes",
           turno_aberto="Turno aberto", sem_escala="Sem escala",
           sem_ancora="Sem âncora", sem_calculo="Sem cálculo")
GRUPOS = list(ROT)[4:]


class No:
    def __init__(self, tag="", attrs=()):
        self.tag, self.a, self.c = tag, dict(attrs), []

    def filhos(self, tag=None):
        return [n for n in self.c if isinstance(n, No) and (tag is None or n.tag == tag)]

    def todos(self, tag=None):
        for n in self.filhos():
            if tag is None or n.tag == tag:
                yield n
            yield from n.todos(tag)

    def bruto(self):
        return "".join(n.bruto() if isinstance(n, No) else n for n in self.c)

    def txt(self):
        return " ".join(self.bruto().split())


class HTML(HTMLParser):
    VAZIOS = set("area base br col embed hr img input link meta param source track wbr".split())

    def __init__(self, conteudo):
        super().__init__()
        self.raiz = No()
        self.pilha = [self.raiz]
        self.feed(conteudo)
        self.close()

    def handle_starttag(self, tag, attrs):
        n = No(tag, attrs)
        self.pilha[-1].c.append(n)
        if tag not in self.VAZIOS:
            self.pilha.append(n)

    def handle_startendtag(self, tag, attrs):
        self.pilha[-1].c.append(No(tag, attrs))

    def handle_endtag(self, tag):
        for i in range(len(self.pilha) - 1, 0, -1):
            if self.pilha[i].tag == tag:
                del self.pilha[i:]
                break

    def handle_data(self, data):
        self.pilha[-1].c.append(data)


def url(rota, **q):
    return reverse(rota) + "?" + urlencode(q)


def pedido(view, endereco):
    r = RF.get(endereco)
    r.user = get_user_model().objects.get(pk=USUARIO)
    r.resolver_match = resolve(r.path_info)
    return r


def resposta(view, r):
    resp = view(r)
    if resp.status_code != 200:
        raise RuntimeError("HTTP")
    return resp


def html(view, endereco):
    resp = resposta(view, pedido(view, endereco))
    return HTML(resp.content.decode(resp.charset)).raiz


def linha(tr, antiga):
    td = {n.a["data-col"]: n for n in tr.filhos("td") if "data-col" in n.a}
    c = {k: td[k].txt() for k in COLS if k != "folha"}
    c["_escala"] = td["escala"].txt()
    c["_estado"] = tr.a.get("data-status", "")
    c["status"] = next(n.txt() for n in td["status"].todos("span")
                       if "badge" in n.a.get("class", "").split())
    if antiga:
        p = td["pront"].filhos("span")[0]
        bs = p.filhos("b")
        c["pront"] = bs[0].txt() if bs else p.txt()
        itens = p.filhos()
        depois = itens[itens.index(bs[0]) + 1:] if bs else []
        c["folha"] = " ".join(n.txt() for n in depois + td["pront"].filhos("a")
                              if n.txt())
    else:
        c["folha"] = td["folha"].txt()
    return int(tr.a["data-colab" if antiga else "data-pessoa"]), c


def paginas(view, endereco, antiga=False):
    dados, visitadas, primeira = [], set(), None
    while endereco:
        if endereco in visitadas:
            raise RuntimeError("paginacao_circular")
        visitadas.add(endereco)
        doc = html(view, endereco)
        primeira = doc if primeira is None else primeira
        marca = "data-colab" if antiga else "data-pessoa"
        dados.extend(linha(tr, antiga) for tr in doc.todos("tr") if marca in tr.a)
        if antiga:
            endereco = next((tr.a["hx-get"] for tr in doc.todos("tr")
                             if "offset=" in tr.a.get("hx-get", "")), "")
            if endereco:
                view = fechamento_linhas
        else:
            endereco = next((a.a["href"] for nav in doc.todos("nav")
                             if nav.a.get("aria-label") == "Páginas de pessoas"
                             for a in nav.todos("a") if a.txt() == "Próxima"), "")
    if len(dados) != len(dict(dados)):
        raise RuntimeError("id_repetido")
    return primeira, dict(dados)


def pilulas(doc, antiga=False):
    if antiga:
        bloco = next(n for n in doc.todos("div") if n.a.get("class") == "fc-topo")
    else:
        bloco = next(n for n in doc.todos("div")
                     if any(f.txt() == "Situação" for f in n.filhos("div")))
    out = {}
    for n in bloco.todos("span"):
        if "hx-stat" not in n.a.get("class", "").split() or not n.filhos("b"):
            continue
        b = n.filhos("b")[-1].txt()
        rotulo = n.txt().removesuffix(b).strip()
        out[rotulo] = (int(b.replace(".", "").replace("\xa0", "")),
                       re.search(r"location.href='([^']+)'", n.a.get("onclick", "")))
    return out


def membros(dados, antigo=False):
    from colaboradores.models import Colaborador
    from colaboradores.services.desligamento import esta_desligado
    m = {k: set() for k in ROT}
    m["total"] = set(dados)
    for c in Colaborador.objects.filter(pk__in=dados).only("situacao"):
        m["ativos" if c.situacao == "ativo" else
          "desligados" if esta_desligado(c) else "outros"].add(c.pk)
    for cid, r in dados.items():
        for k, cond in (
            ("aprovados", r["status"] == "Aprovado"),
            ("pendentes", r["status"] == "Pendente" and r["_estado"] != "exportado"),
            ("turno_aberto", int(r["abertos"]) > 0),
            ("sem_escala", r["_escala"] == "A definir"),
            ("sem_calculo", r["status"] == "Sem dados"),
        ):
            if cond:
                m[k].add(cid)
    return m


def comparar(emp, mes):
    q = dict(empresa=emp, mes=mes, ano=2026)
    qold = dict(q, empresa="" if emp == "todas" else emp)
    velho, a = paginas(fechamento_mensal, url("ponto:fechamento", **qold), True)
    novo, b = paginas(gestao_folha, url("folha:gestao_folha", **q, modo="colunas"))
    motivos = html(gestao_folha, url("folha:gestao_folha", **q))
    comuns = a.keys() & b.keys()
    excecao = {i for i in comuns if a[i]["_estado"] == "exportado" and b[i]["status"] == ""}
    print("LINHAS antigo/novo", len(a), len(b), "exclusivos", len(a.keys()-b.keys()), len(b.keys()-a.keys()))
    print("ORDEM", list(a) == list(b), "EXPORTADO excecao", len(excecao), sorted(excecao)[:5])
    for k in COLS:
        dif = [i for i in comuns if a[i][k] != b[i][k] and not (k == "status" and i in excecao)]
        print("COLUNA", k, len(dif), sorted(dif)[:5])
    va, vb = membros(a, True), membros(b)
    pa, pb, pm = pilulas(velho, True), pilulas(novo), pilulas(motivos)
    for k, rot in ROT.items():
        n = len(vb[k])
        if k == "sem_ancora" and emp == "todas":
            print("QUADRO", k, "ausente", rot not in pb and rot not in pm)
            continue
        if k in GRUPOS:
            item = pb.get(rot)
            href = item[1].group(1) if item and item[1] else url(
                "folha:gestao_folha", **q, modo="colunas", situacao=k)
            _, filtradas = paginas(gestao_folha, href)
            n = len(filtradas) if k == "sem_ancora" else n
            print("FILTRO", k, len(filtradas), "ok",
                  set(filtradas) <= b.keys() if k == "sem_ancora" else set(filtradas) == vb[k])
        rotold = {"sem_ancora": "Sem ancora", "sem_calculo": "Sem calculo"}.get(k, rot)
        antigo = pa.get(rotold, (None, None))[0]
        col = pb.get(rot, (None, None))[0]
        mot = pm.get(rot, (None, None))[0]
        esperado = n or None
        print("QUADRO", k, "motivos", mot, "colunas", col, "linhas", n,
              "antigo_visivel", antigo, "antigo_linhas", len(va[k]) if k != "sem_ancora" else None,
              "ok_colunas", col == esperado,
              "ok_motivos", mot == (None if k == "sem_ancora" else esperado))


def peso(emp, mes):
    amostras = []
    for _ in range(3):
        r = pedido(gestao_folha, url("folha:gestao_folha", empresa=emp, mes=mes, ano=2026))
        consultas = []
        def contar(execute, sql, params, many, context):
            consultas.append(1)
            return execute(sql, params, many, context)
        with connection.execute_wrapper(contar):
            t = perf_counter()
            resposta(gestao_folha, r)
            amostras.append((len(consultas), round((perf_counter()-t)*1000, 2)))
    print("PESO", amostras, "MEDIANA consultas/ms", *(median(v) for v in zip(*amostras)))


def rodar(func, recortes):
    global ERROS
    for emp, mes in recortes:
        print(func.__name__, "empresa", emp, "competencia", mes, 2026)
        try:
            with transaction.atomic():
                func(emp, mes)
        except Exception as e:
            ERROS += 1
            print("ERRO", type(e).__name__)


try:
    with override_settings(ALLOWED_HOSTS=["testserver"], CACHES={
        "default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}
    }), patch.object(PreferenciaUI, "set_pref", return_value=None), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cache.set("ia_hasner_estado", "indisponivel", timeout=None)
        USUARIO = next(u.pk for u in get_user_model().objects.filter(is_active=True)
                       .order_by("-is_superuser", "-is_staff", "pk")
                       if tem_acao(u, "ver_folha") and tem_acao(u, "ver_saude_sistema"))
        empresas = list(Empresa.objects.filter(ativa=True).order_by("pk").values_list("pk", flat=True))
        recortes = [(e, m) for m in (12, 11) for e in empresas + ["todas"]]
        rodar(peso, recortes)
        if os.environ.get("SO_PESO") != "1":
            from freezegun import freeze_time
            from django.utils import timezone
            from ponto.views import fechamento_mensal, fechamento_linhas
            with freeze_time(timezone.now()):
                rodar(comparar, recortes)
except Exception as e:
    ERROS += 1
    print("ERRO GERAL", type(e).__name__)
print("FIM ERROS", ERROS)
```

- **Paginação** antiga de 30 linhas, seguida de lotes de 100 pela sentinela HTMX. Nova de 50 linhas. `app/ponto/views.py:1085`, `app/ponto/views.py:1183`, `app/templates/ponto/_fech_lote.html:8`, `app/folha/views_gestao.py:185`.
- **Identidade** antiga `data-colab`, nova `data-pessoa`. `app/templates/ponto/_fech_linha.html:2`, `app/templates/folha/_gestao_colunas.html:10`.
- **Decoradores** atravessados normalmente com usuário autenticado e autorizado. `app/ponto/views.py:1066`, `app/folha/views_gestao.py:32`, `app/folha/views_gestao.py:367`.
- **Gravação evitada** substituindo `PreferenciaUI.set_pref` durante a sonda. Cache exclusivamente em memória e transação PostgreSQL somente leitura. `app/folha/views_retrato.py:164`, `app/colaboradores/models.py:212`, `app/core/context_processors_ia.py:29`, `app/pautas/context_processors.py:33`.
- **Achado de texto** `sem vigencia` versus `sem vigência`, `sem calculo` versus `sem cálculo` e `✓` versus `✓ Entra` contam como diferenças. `app/templates/ponto/_fech_linha.html:9`, `app/templates/ponto/_fech_linha.html:16`, `app/templates/folha/_gestao_pessoa.html:9`, `app/templates/folha/_gestao_colunas.html:28`.
- **Sem âncora** é contado ao abrir colunas, por depender das travas do juiz. `app/folha/services/gestao_fechamento.py:35`, `app/folha/services/gestao_fechamento.py:85`.
- **Pendentes** na tela antiga tem contador agregado oculto. A referência da sonda é a etiqueta individual, com a exceção exportado prevista em x_5. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/_fech_linha.html:72`.
- **Todas as empresas** tem diferença potencial de universo, pois a nova restringe às empresas visíveis. `app/folha/services/gestao_fechamento.py:60`, `app/ponto/services/fechamento.py:569`.
- Execução, `ast.parse`, resultados, duração efetiva e compatibilidade com `3935de20b` [nao verificado].

## 28/12 04:58 · sessao af9aa216b960 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | linhas mudadas 139 | tempo estimado da rodada inteira 45 min | perguntas de lei: 0 | onde: preparo, chave da empresa, relógio, quitação e projeção final [nao verificado]

```diff
--- a/roteiro.py
+++ b/roteiro.py
@@ -74,18 +74,19 @@
     django.setup()
 
-    from django.conf import settings
     from django.db import connections, transaction
     from django.db.models import Max
     from django.utils import timezone
 
     from colaboradores.models import Colaborador
-    from ponto.models import Batida, FechamentoMensal, DiaPago
+    from colaboradores.services.estrutura import atualizar_empresa
+    from core.models import LogAuditoria
+    from chamados.models import PerguntaDisputa
+    from ponto.models import Batida, FechamentoMensal, DiaPago, DecisaoHE
     from ponto import registro_batida as registro, turnos
     from ponto.services import fechamento
     from escala.models import EventoCelula
     from chamados import reconciliador
 
-    settings.PILHA_MEDIDA_FILA = jeito == "B"
     registro.exigir_banco_de_ensaio("pilha_medida")
 
     erros = Counter()
@@ -101,6 +102,8 @@
     dias_esperados = {}
     mensais_a = defaultdict(list)
     baixas_visiveis = {}
+    quitacoes_visiveis = {}
+    falhas_sem_pedido = set()
     eventos = {}
     cron = Counter()
     bloqueios = Counter()
@@ -201,7 +204,7 @@
             # O consumidor adia alguns eventos e eles ficam na fila, como na producao: passa ate parar de baixar.
             while len(passadas) < 8:
                 n = reconciliador.eventos_pendentes().count()
-                r = reconciliador.consumir_eventos_celula(limite=100, prazo_s=PRAZO_PREPARO)
+                r = reconciliador.consumir_eventos_celula(limite=max(100, n))
                 passadas.append([n, reconciliador.eventos_pendentes().count(), r["adiados"], r["falhas"]])
                 print("PASSADA", *passadas[-1], flush=True)
                 if passadas[-1][1] >= n and not r["falhas"]:
@@ -244,6 +247,12 @@
     lote = lote[:LIMITE] if LIMITE else lote
     n = len(lote)
     exigir(n > 0, "fotografia sem rajada elegivel")
+
+    empresas = {b.colaborador.empresa_id: b.colaborador.empresa for b in lote}
+    for empresa in empresas.values():
+        atualizar_empresa(empresa, batida_recalculo_na_fila=jeito == "B")
+        exigir(registro.batida_recalculo_na_fila(empresa.pk) == (jeito == "B"),
+               "chave nao gravada")
 
     perfil = Counter(
         (int((b.criado_em - ini).total_seconds()),
@@ -283,6 +292,7 @@
     ultimo_evento = EventoCelula.objects.aggregate(
         maior=Max("pk")
     )["maior"] or 0
+    ultimo_log = LogAuditoria.objects.aggregate(maior=Max("pk"))["maior"] or 0
     pendentes_iniciais = reconciliador.eventos_pendentes().count()
 
     # Captura os dias entregues pela porta em ambos os jeitos.
@@ -327,15 +337,27 @@
         if not da_batida:
             return mensal_real(mes, ano, *args, **kwargs)
 
-        sem_dia = kwargs.setdefault("lavras_sem_dia", set())
-        retorno = mensal_real(mes, ano, *args, **kwargs)
-        with mutex:
-            mensais_a[original].append(
-                (mes, ano, bool(retorno) and not sem_dia)
-            )
+        retorno, vetos = mensal_real(
+            mes, ano, *args, retornar_barrados=True, **kwargs)
+        def confirmar():
+            with mutex:
+                mensais_a[original].append(
+                    (mes, ano, bool(retorno) or
+                     "competencia_entregue" in vetos.values(),
+                     timezone.now()))
+        transaction.on_commit(confirmar)
         return retorno
 
     fechamento.recalcular_fechamento_mes = mensal_observado
+
+    def registrar_observado(*args, **kwargs):
+        def capturar(execute, sql, params, many, context):
+            retorno = execute(sql, params, many, context)
+            if sql.lstrip().upper().startswith('INSERT INTO "PONTO_BATIDA"'):
+                transaction.on_commit(lambda: setattr(local, "commit_em", timezone.now())) [nao verificado]
+            return retorno
+        with connections["default"].execute_wrapper(capturar):
+            return registro.registrar_batida(*args, **kwargs)
 
     # N conexões da rajada, uma do cron e uma do observador.
     N = min(n, 80)
@@ -355,6 +377,7 @@
                 try:
                     colab = Colaborador.objects.get(pk=b.colaborador_id)
                     local.original = b.pk
+                    local.commit_em = None [nao verificado]
 
                     inicio = time.monotonic()
                     with mutex:
@@ -364,7 +387,7 @@
                         max_ativos = max(max_ativos, ativos)
 
                     try:
-                        nova, conflito = registro.registrar_batida(
+                        nova, conflito = registrar_observado(
                             colab, b.timestamp, b.tipo, "app",
                             autoridade_humana=False,
                             canal=b.canal,
@@ -393,10 +416,11 @@
                            and not conexao.run_on_commit,
                            "transacao residual")
 
+                    exigir(local.commit_em is not None, "commit nao observado") [nao verificado]
                     resultado.update(
                         pk=nova.pk,
                         cid=nova.colaborador_id,
-                        criado_em=nova.criado_em,
+                        commit_em=local.commit_em, [nao verificado]
                         segundos=fim_porta - inicio,
                         atraso_disparo=max(0, inicio - previsto),
                     )
@@ -435,7 +459,8 @@
 
                 with reconciliador.consumidor_exclusivo() as pegou:
                     if pegou:
-                        r = reconciliador.consumir_eventos_celula()
+                        r = reconciliador.consumir_eventos_celula(
+                            prazo_s=reconciliador.PRAZO_CONSUMO_S)
                         with mutex:
                             cron["disparos"] += 1
                             cron["falhas"] += r["falhas"]
@@ -460,7 +485,7 @@
         # app/escala/models.py:2027-2028
         linhas = list(EventoCelula.objects.filter(
             pk__gt=ultimo_evento,
-            pedido_recalculo__has_key="batida_id",
+            pedido_recalculo__tipo="batida",
         ).values(
             "pk", "colaborador_id", "data",
             "pedido_recalculo", "recalculado_em",
@@ -474,6 +499,17 @@
             eventos[pk] = linha
             if linha["recalculado_em"] is not None:
                 baixas_visiveis.setdefault(pk, agora)
+
+        for pk, acao in LogAuditoria.objects.filter(
+            pk__gt=ultimo_log, modelo="Batida", acao__in=(
+                "quitar_recalculo_batida",
+                "recalculo_batida_falhou",
+                "tentativa_recalculo_batida",
+            ),
+        ).values_list("objeto_id", "acao"):
+            if acao == "quitar_recalculo_batida":
+                quitacoes_visiveis.setdefault(pk, timezone.now())
+            else:
+                falhas_sem_pedido.add(pk)
 
     threads = [
         threading.Thread(target=executar_batidas, daemon=True)
@@ -494,7 +530,7 @@
         pronta.wait(timeout=35)
         verificar_sessoes(db)
 
-        inicio_monotono = time.monotonic() + 1
+        inicio_monotono = time.monotonic() + 61 - (time.time() + 1) % 60
         partida.set()
 
         indice = 0
@@ -533,6 +569,7 @@
     except Exception:
         errar("instrumento")
     finally:
+        janela_fim_em = timezone.now()
         parar.set()
         ate_cron = time.monotonic() + PRAZO_PARADA_CRON
         partida.set()
@@ -601,52 +638,47 @@
         erros["pedido_estranho"] += 1
 
     atrasos = []
-    vetos = Counter()
+    atrasos_visiveis = []
+    sem_carimbo = 0
     censuradas = 0
 
     for r in boas:
         original = r["original"]
         comps = esperadas.get(original, set())
         if jeito == "A":
-            feitas = mensais_a[original]
-            realizadas = {(m, a) for m, a, ok in feitas if ok}
-            if realizadas != comps:
+            feitas = [f for f in mensais_a[original] if f[3] <= janela_fim_em]
+            realizadas = {(m, a) for m, a, ok, t in feitas if ok}
+            if not comps or realizadas != comps:
                 erros["mensal_A_incompleto"] += 1
+                censuradas += 1
+            else:
+                atrasos.append((max(f[3] for f in feitas) - r["commit_em"]).total_seconds()) [nao verificado]
             if len(feitas) != len(comps):
                 erros["mensal_A_repetido_ou_ausente"] += 1
             continue
 
         pedidos = por_batida[r["pk"]]
-        realizados = set()
-        vistos = []
-        for e in pedidos:
-            comp = fechamento.competencia_do_fato(
-                colabs[r["cid"]], e["data"]
-            )
-            realizados.add(comp)
-            resultado = e["pedido_recalculo"].get("resultado_medida")
-            if (e["pk"] in baixas_visiveis and resultado == "lavra"):
-                vistos.append(baixas_visiveis[e["pk"]])
-            elif resultado:
-                vetos[resultado] += 1
-
-        if realizados != comps or len(pedidos) != len(comps):
+        realizados = {
+            (e["pedido_recalculo"]["mes"], e["pedido_recalculo"]["ano"])
+            for e in pedidos
+        }
+        if not realizados <= comps or len(pedidos) != len(realizados):
             erros["cobertura_B"] += 1
 
-        if pedidos and len(vistos) == len(pedidos) and realizados == comps:
-            atrasos.append(
-                (max(vistos) - r["criado_em"]).total_seconds()
-            )
-        else:
+        quitada = quitacoes_visiveis.get(r["pk"])
+        if not comps or quitada is None or any(
+            e["pk"] not in baixas_visiveis for e in pedidos
+        ):
             censuradas += 1
+            continue
+
+        atrasos_visiveis.append((quitada - r["commit_em"]).total_seconds()) [nao verificado]
+        if pedidos:
+            atrasos.append((max(e["recalculado_em"] for e in pedidos)
+                            - r["commit_em"]).total_seconds()) [nao verificado]
+        else:
+            sem_carimbo += 1
 
     if jeito == "B":
         erros["fila_incompleta"] += censuradas
 
@@ -680,6 +712,25 @@
             (cid, mes, ano, sorted(fm, key=str), sorted(dp, key=str))
         )
 
+    perguntas = PerguntaDisputa.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data_evento", "motivo", "instancia_marco",
+        "conversa", "batida_origem__timestamp", "batida_origem__tipo",
+        "origem_marco", "tipo_resposta", "opcoes", "pergunta",
+        "resposta_colab", "via_resolucao", "pendencia_admin",
+        "veredito_lavrado", "respondida_em", "validada_em", "materializada_em",
+    )
+    perguntas = [(*r[:-3], *(v is not None for v in r[-3:])) for r in perguntas]
+    decisoes = DecisaoHE.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data", "estado", "minutos_na_decisao",
+        "origem", "motivo", "decidida_por_id", "revogada_motivo",
+        "minutos_na_revogacao", "revogada_em",
+    )
+    decisoes = [(*r[:-1], r[-1] is not None) for r in decisoes]
+
     resultado = {
         "universo": n,
         "foto_total": len(foto),
@@ -699,13 +750,21 @@
         "atraso_disparo_s": estatistica(
             [r["atraso_disparo"] for r in boas]
         ),
-        "fila_s": estatistica(atrasos),
+        "conta_s": estatistica(atrasos),
+        "fila_s": estatistica(atrasos if jeito == "B" else []),
+        "conta_visivel_s": estatistica(atrasos_visiveis if jeito == "B" else atrasos),
         "censuradas": censuradas,
-        "vetos": dict(vetos),
+        "contas_para_tras": censuradas,
+        "contas_sem_carimbo_quitadas": sem_carimbo,
+        "carimbos_antes_commit": sum(t < 0 for t in atrasos),
         "competencias": digest(sorted(
             (pk, sorted(comps)) for pk, comps in esperadas.items()
         )),
         "projecao_numerica": digest(projecao),
+        "projecao_perguntas": digest(sorted(perguntas, key=str)),
+        "projecao_he": digest(sorted(decisoes, key=str)),
         "pedidos_financeiros": len(eventos),
+        "pedidos_falharam": sum(e["tentativas"] > 0 for e in eventos.values()),
+        "pedidos_para_tras": sum(e["recalculado_em"] is None for e in eventos.values()),
+        "batidas_falharam_sem_pedido": len(falhas_sem_pedido & novas),
         "pendentes_iniciais": pendentes_iniciais,
         "cron": dict(cron),
         "amostras_bloqueio": dict(bloqueios),
@@ -897,7 +956,7 @@
                     stdout=subprocess.PIPE,
                     stderr=subprocess.PIPE,
                     text=True,
-                    timeout=prazo(PRAZO_PREPARO if preparo else max(310, janela + 100)),
+                    timeout=prazo(PRAZO_PREPARO if preparo else max(370, janela + 160)),
                 )
                 linhas = [
                     linha[len("RESULTADO "):]
@@ -905,8 +964,6 @@
                     for linha in p.stdout.splitlines()
                     if linha.startswith("RESULTADO ")
                 ]
-                if len(linhas) != 1:
-                    print("STDERR " + p.stderr[-1500:], flush=True)
                 exigir(len(linhas) == 1, "runner sem resultado")
                 dado = json.loads(linhas[0])
                 rodada.update(dado)
@@ -931,8 +988,6 @@
             except Exception as exc:
                 erros += 1
                 rodada["falha"] = type(exc).__name__
-                ate = getattr(exc, "stdout", None) or b""
-                rodada["ate_onde"] = (ate if isinstance(ate, str) else ate.decode())[-300:]
             finally:
                 try:
                     remover_runner(nome)
@@ -963,6 +1018,7 @@
 
         for campo in (
             "identidade", "competencias", "projecao_numerica",
+            "projecao_perguntas", "projecao_he",
             "pendentes_iniciais",
         ):
             if len({r[campo] for r in rodadas}) != 1:
```

- Chave `batida_recalculo_na_fila`, gravada pelo cadastro em `ParametroSistema`, lida por `registrar_batida`. A/B usam a mesma cópia. `app/colaboradores/services/estrutura.py:29-38`, `app/ponto/registro_batida.py:171-187`.
- Sem migration na fatia. Os campos necessários existem. `app/core/models.py:251-274`, `app/ponto/models.py:32`, `app/escala/models.py:2150-2154`.
- Obrigação gravada por competência sob o atomic da batida. `app/ponto/registro_batida.py:182-185,314-348`, `app/ponto/portas/celula.py:1763-1791`.
- **Achado:** `recalculado_em` recebe o horário tomado antes da execução do lote. Pode subestimar a espera real. O JSON mantém também a espera até a quitação visível. `app/chamados/reconciliador.py:1716,1824`, `app/ponto/portas/celula.py:1746-1759`.
- Tarefa a cada minuto, prazo de 45 segundos e advisory lock por esquema, isolado por banco. `app/config/crons.py:446`, `app/chamados/reconciliador.py:1545-1576`.
- Perguntas e decisões comparadas por projeções ordenadas, publicadas somente por hash. `app/chamados/models.py:3033-3060,3173-3214`, `app/ponto/models.py:1353-1409`.
- Rodada extra dispensada pelo teste `SeloAppOffTest.test_RED_tres_portas_off_mesmo_percurso`. Confere resposta, consultas, callbacks e mensal. `app/ponto/tests/test_selo_chokepoint_escrita.py:587-631`. Comparação direta com `3935de20b` [nao verificado].
- O instante do commit é aproximado pela confirmação ao cliente. Aplicabilidade do diff, execução, contagem de linhas e duração efetiva [nao verificado]. [nao verificado]

## 28/12 04:58 · sessao c2b634454a02 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 115 de 180, teste 196 de 220 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/views_gestao.py:256

Diff entregue na cópia, sem commit. Verde da conferência estática dos arquivos Python e do `git diff --check`. Certificação funcional [nao verificado]. [nao verificado]

## Decisões

- D-1. Mais integrado ao quadro Atalhos, com os cinco destinos e suas permissões existentes. `app/folha/views_gestao.py:256-294`
- D-2. Quem cobrar recebe a janela explícita da competência da empresa. `app/folha/views_gestao.py:288-290`
- D-3. Folha/Exportação utiliza o formulário vigente após troca HTMX. `app/templates/folha/gestao.html:4-5`
- D-4. Salto de página utiliza endereços canônicos nos dois modos. `app/folha/views_gestao.py:144,199`
- D-5. Janela, rescisão e permissão do espelho consumidas pelas autoridades existentes. `app/folha/views_gestao.py:14-29,224-232`
- HE por motivos utiliza os dias, minutos e endereços publicados na fotografia. `app/folha/views_gestao.py:56-69,119`

## REDs e mutantes

Morte dos mutantes e execução dos REDs na BASE [nao verificado].

| RED | Teste em `app/folha/tests/test_gestao_atalhos.py` | Mutante literal antes → depois |
|---|---|---|
| 3.1 | :36 | `'folha:raiox_export'` → `'folha:retrato_raiox'` |
| 3.2 | :40 | `'folha:exportar'` → `'folha:preview_exportacao'` |
| 3.3 | :47 | `data_ini=ini.isoformat(), data_fim=fim.isoformat()` → `**competencia` |
| 3.4 | :57 | `link('Rubricas', 'folha:lista_rubricas', **empresa)` → `link('Rubricas', 'folha:lista_rubricas')` |
| 3.5 | :61 | `link('Tela anterior', 'ponto:fechamento', **selecao)` → `link('Tela anterior', 'ponto:fechamento', **empresa)` |
| 3.6 | :84 | `{% block menu_folha_form %}gestao-form{% endblock %}` → `{% block menu_folha_form %}retrato-form{% endblock %}` |
| 3.7 | :100 | `{% voltar rotulo='Painel de Gestão' %}` → `{% voltar fallback='folha:index' rotulo='Folha de Pagamento' %}` |
| 3.8 | :109 | `r.colaborador.data_demissao` → `r.colaborador.data_admissao` |
| 3.9 | :122 | `href="{{ dia.href }}"` → `href="{{ dia.href\|cut:'&dia=' }}"`. Mutante da leitura visível `{{ dia.dia_minutos }}` → vazio. |
| 3.10 | :143 | `endereco(pagina=n)` → `rec['url'] + '?' + urlencode({'pagina': n})`. Nos motivos, `link_pagina(n)` → `rota + '?' + urlencode({'pagina': n})`. |
| 3.11 | :168 | `{% if ver_espelho and r.colaborador %}` → `{% if ver_espelho and r.colaborador and abre_pessoa %}` |
| 3.12 | :184 | `r.escala.data_inicio` → `r.colaborador.escalas.first.data_inicio` |
| Permissões de Mais | :76 | `if pode_editar:` → `if True:` nos atalhos de Exportar e Rubricas, individualmente. |

## Comparação x_4

| ID | Leitura | Onde ficou | Testemunha |
|---|---|---|---|
| R75 | Menu com recorte | `app/templates/folha/gestao.html:4-5` | RED 3.6 |
| A02 | Voltar com contexto | `app/templates/folha/gestao.html:10-12` | RED 3.7 |
| A03 | Fallback Painel de Gestão | `app/templates/folha/gestao.html:14` | RED 3.7 |
| A09 | Total clicável | `app/folha/views_gestao.py:243-247` | Bloco 1 |
| A21 | Total do universo | `app/folha/services/gestao_fechamento.py:89` | RED 1.14 |
| A22 | Ativos | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A23 | Desligados | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A24 | Afastados/férias | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A48 | Selo de desligamento | `app/templates/folha/_gestao_colunas.html:19-22` | RED 3.8 |
| A51 | HE com link, dia e minutos | `app/templates/folha/_gestao_pessoa.html:1-4,23` | RED 3.9 |
| A70 | Seletor de página | `app/templates/folha/_gestao_colunas.html:2-8` | RED 3.10 |
| A77 | Ver espelho | `app/templates/folha/_gestao_pessoa.html:19-22` | RED 3.11 |
| A97 | Início da escala de referência | `app/templates/folha/_gestao_colunas.html:38` | RED 3.12 |
| A98 | Menu com recorte após HTMX | `app/templates/folha/gestao.html:5,16-25` | RED 3.6 |
| R39 | LED clicável | `app/templates/folha/_gestao_lista.html:40` | `app/folha/tests/test_gestao_situacao.py:329` |
| A66 | Largura persistente | `app/templates/folha/gestao.html:60` | `app/folha/tests/test_gestao_situacao.py:329` |

## Pendências

REDs na BASE, morte dos mutantes, suíte, navegador em 1920 e 1366, desempenho e igualdade com produção [nao verificado]. [nao verificado]

Compilação dos templates [nao verificado], pois o ambiente local não disponibilizou `django.conf`.

LEI-AKITA: origem `app/folha/views_gestao.py:256`, testemunhas `app/ponto/janelas.py:66` e rotas existentes, REDs em `app/folha/tests/test_gestao_atalhos.py:36-196`, quem-mais-lê Folha, juízes novos 0, padrão Single Source of Truth.

_7877 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
