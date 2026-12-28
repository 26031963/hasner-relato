# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 04:38** · publicado em **28/12/2026 04:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 04:38 · sessao cd1882547eb5 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: entregar os tres lotes ao construtor, na ordem de dependencia | onde: app/ponto/services/fechamento.py:1650

## 1. Conferência da fatia 1

- A cópia contém o produto da fatia 1, inclusive seus testes de concorrência, recuperação e caso de origem. A identificação criptográfica do commit não pôde ser conferida porque a cópia não contém `.git`. Nenhuma suíte foi executada. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` [nao verificado].

### A pergunta única

| Fonte existente | O que entrega | Referência |
|---|---|---|
| `batidas_sem_pedido_recalculo` | Batidas da fila sem pedido materializado e sem quitação | `app/ponto/registro_batida.py:354-370` |
| `exclusoes_sem_quitacao` | Obrigações sobreviventes à exclusão da batida | `app/ponto/registro_batida.py:373-380` |
| `obrigacoes_sem_pedido_recalculo` | Obrigações recuperáveis pelo consumidor, limitadas e com tentativas disponíveis | `app/ponto/registro_batida.py:383-395` |
| `eventos_pendentes` | Eventos vivos | `app/chamados/reconciliador.py:1580` |
| `filtro_evento_morto` | Eventos que esgotaram tentativas | `app/chamados/reconciliador.py:1586` |
| `contas_paradas` | Obrigações financeiras alarmáveis, materializadas ou excepcionais | `app/chamados/reconciliador.py:1599-1631` |
| `baixar_pedido_recalculo` | Confirmação da quitação financeira | `app/ponto/portas/celula.py:1740` |

**Achado principal:** `obrigacoes_sem_pedido_recalculo` sozinho é insuficiente para `conta_pendente`. Ele exclui os mortos, limita o universo e devolve somente identidades, sem competência. `contas_paradas` também é insuficiente sozinho, pois exclui contas jovens ainda recuperáveis. As fontes primárias necessárias já existem. `app/ponto/registro_batida.py:383-395`, `app/chamados/reconciliador.py:1615-1631`.

O construtor deve compartilhar os predicados financeiros existentes e a determinação dos dias hoje feita pelo consumidor. Assim, a pergunta terá uma única origem e nenhuma regra paralela de apuração. `app/chamados/reconciliador.py:1796-1860`.

A resposta precisa distinguir:

- Pendente recuperável.
- Pendente com tentativas esgotadas.
- Quitado.
- Evento ordinário sem obrigação financeira.

A aprovação e as telas consideram os dois primeiros pendentes. A medição exclui temporariamente somente quem possui obrigação recuperável. Se coexistirem um pedido morto e outro vivo, permanece uma conta recuperável naquela competência. `app/docs/CORTES.md:2244`, `app/chamados/reconciliador.py:1615-1628`.

### Identidade da competência

O consumidor já relê o cadastro atual e determina as competências pelos dias do pedido. Para REGEN anterior, usa a data do evento. Para batida, usa os dias registrados no JSON. A pergunta precisa compartilhar essa resolução, inclusive quando uma troca de corte desdobra a competência original. `app/chamados/reconciliador.py:1807-1818`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:98`.

Para obrigação sem pedido, compartilhar também a união dos dias julgados, dos dias da exclusão e dos dias registrados na trilha da falha. A identidade original permanece disponível para diagnóstico. `app/chamados/reconciliador.py:1830-1860`.

## 2. BRIEF PARA O CONSTRUTOR

### Lote 1 — Juiz, aprovação, TXT e medição

**ARQUIVOS de produção**

- `app/ponto/services/conta_pendente.py` — novo módulo proposto. Origem dos predicados em `app/ponto/registro_batida.py:354-395` e `app/chamados/reconciliador.py:1599-1631`.
- `app/core/juizes.py` — registrar a autoridade `conta_pendente`, ao lado da família financeira. O corte literal está presente na cópia. `app/core/juizes.py:330-339`, `app/docs/CORTES.md:2244`.
- `app/ponto/registro_batida.py`, `app/chamados/reconciliador.py` — compartilhar as fontes de obrigação, tentativas e resolução de competência com recuperação e vigia. `app/ponto/registro_batida.py:354-395`, `app/chamados/reconciliador.py:1830-1860`.
- `app/ponto/services/fechamento.py` — `aprovar`, `aprovar_lote`, coordenação com `trancar_periodo`, reutilizando `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:1650-1691`, `app/ponto/services/fechamento.py:1788`, `app/ponto/services/fechamento.py:2475`.
- `app/ponto/views.py` — `ORDEM_TRAVA`, `trava_do_grupo`, `aprovar_fechamento`, `aprovar_colaborador`. `app/ponto/views.py:43-55`, `app/ponto/views.py:1285-1403`, `app/ponto/views.py:1489-1545`.
- `app/folha/export.py` — `classificar_export`, acrescentar `conta_pendente` às travas de aprovação de todos os itens pertinentes. `app/folha/export.py:881-974`.
- `app/folha/views.py` — `gerar_dominio_txt`, recusa sem mensal elegível, quantidade efetivamente carimbada e resultado da aprovação. `app/folha/views.py:248-269`, `app/folha/views.py:294-343`.
- `app/folha/porta_export.py`, `app/templates/folha/_estado_da_porta.html`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py` — `medir`, `lavrar`, `bloco_do_estado` e a testemunha cartão × TXT. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:1430-1456`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

**Construção**

1. `conta_pendente` recebe o recorte de pessoas, empresas e competências, responde em lote e informa se há obrigação recuperável ou esgotada. O chamador reutiliza a resposta em seus produtores internos. Compartilhar a identificação de dias e competências com o consumidor existente. `app/chamados/reconciliador.py:1796-1860`.

2. A pergunta financeira termina na baixa financeira, mesmo quando restarem efeitos ordinários do evento. A existência de vários pedidos da mesma pessoa resulta em uma pessoa pendente no contador da competência. `app/chamados/reconciliador.py:1615-1622`, `app/escala/models.py:2142-2151`.

3. Acrescentar a trava antes das saídas antecipadas de `classificar_export`. Ela deve estar presente também quando coexistir com conta vazia, turno aberto, falta de âncora ou retenção ordinária. Nenhuma dispensa do modo selecionado ou do carimbo automático pode dispensá-la. `app/folha/export.py:942-967`, `app/folha/export.py:875`, `app/ponto/views.py:43-55`.

4. No escritor de aprovação, adquirir Empresa e Colaborador na ordem existente, reler as linhas candidatas e perguntar novamente usando o instante da gravação. Devolver os efetivamente aprovados e os pulados ao chamador, preservando os retornos exigidos pelos consumidores atuais. O nome de quem ficou pendente aparece na resposta do clique. `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/folha/tests/test_porta_folha.py:33-36`.

5. Manter a decisão de trancar dentro da mesma proteção transacional do ato. Uma conta pendente descoberta na reconferência impede a tranca daquela empresa e competência. Considerar também obrigação da pessoa que ainda não tem mensal. `app/ponto/views.py:1390-1399`, `app/ponto/services/fechamento.py:1788-1818`, `app/docs/CORTES.md:2244`.

6. No TXT, conservar o caminho atual de `somente_leitura=True`, a classificação de entrada e a montagem das rubricas pelos mesmos objetos recalculados. Usar a pendência exclusivamente no carimbo e na frase da guarda sem mensal elegível. O contador da trilha de aprovação deve vir da quantidade efetivamente gravada. `app/folha/views.py:248-343`.

7. Na medição, retirar os recuperáveis de ambos os universos antes de incrementar denominadores ou executar testemunhas. O segundo laço e o comando cartão × TXT também devem consumir a exclusão. Persistir a quantidade de pessoas temporariamente excluídas no resultado da medição e mostrá-la no bloco de estado quando positiva. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:807-833`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

8. O carimbo e a tentativa continuam regidos pelo estado atual da porta. A chegada de um pedido financeiro, por si, não dispara nova medição nem recusa o TXT. `app/folha/porta_export.py:1377-1417`, `app/docs/CORTES.md:2246`.

**RED e mutantes**

Arquivos novos propostos em cada linha. [nao verificado].

| Dado e ato | Esperado pela regra | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Evento ordinário, financeiro vivo, morto e baixado | Somente financeiro sem baixa permanece pendente | Incluir evento ordinário ou excluir morto | `app/ponto/tests/test_conta_pendente.py` |
| Falha dupla sem pedido, depois cinco falhas e exclusão da batida | Obrigação continua identificável até quitação | Ler apenas `EventoCelula` | Mesmo arquivo |
| Duas obrigações da mesma pessoa e uma de outra competência | Uma pessoa no contador do mês correto | Contar pedidos ou usar mês civil | Mesmo arquivo |
| Troca de empresa ou corte, inclusive desdobramento | Resposta acompanha as competências que o consumidor vai liquidar | Usar apenas empresa/mês original do JSON | Mesmo arquivo |
| Individual, lote cego e selecionado com uma pessoa pendente e uma limpa | Pendente conserva carimbo, resposta diz seu nome, limpa segue | Dispensar trava no modo selecionado | `app/ponto/tests/test_aprovacao_conta_pendente.py` |
| Pendente com conta vazia ou turno aberto | Mensagem identifica conta chegando e conserva as outras travas | Primeira trava esconde pendência | Mesmo arquivo |
| TXT com mensal aberto, pessoa elegível e conta pendente | Rubricas corretas no TXT, carimbo antigo preservado | Retirar pessoa do TXT ou carimbar pelo recálculo lido | `app/folha/tests/test_txt_conta_pendente.py` |
| Empresa sem mensal elegível e com conta chegando | Recusa atual acrescida da frase; após a conta, TXT correto | Aplicar frase indiscriminadamente ou remover guarda | Mesmo arquivo |
| Medição com pessoa limpa, recuperável e morta | Recuperável fora da cobertura; morta volta a ser medida | Medir vivo, excluir morto ou contar excluído como certo | `app/folha/tests/test_porta_conta_pendente.py` |
| Pessoa pendente exclusiva do segundo universo ou cartão × TXT | Também excluída, uma vez por pessoa | Filtrar apenas primeiro laço | Mesmo arquivo |

Referências das regras dos RED acima: `app/docs/CORTES.md:2244`, `app/docs/CORTES.md:2246`, `app/ponto/registro_batida.py:373-395`, `app/chamados/reconciliador.py:1796-1860`, `app/folha/export.py:942-967`, `app/folha/porta_export.py:681-804`.

#### Concorrência real da aprovação

Acrescentar `TransactionTestCase` em `app/ponto/tests/test_aprovacao_conta_pendente.py`, seguindo o precedente das duas conexões da fatia 1. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:20-53`.

- **Conexão A:** consulta de aprovação vê pessoa limpa e para antes da aquisição das travas do escritor.
- **Conexão B:** registra pelo chokepoint real uma batida do app, com chave ligada, e confirma a transação com o pedido durável.
- **Conexão A:** retoma a aprovação real, adquire as travas e refaz a pergunta. Deve pular a pessoa, mostrar seu nome e conservar o carimbo anterior. No lote, aprova as demais e deixa a competência aberta.
- Repetir com ordem inversa. A aprovação que adquiriu as travas primeiro pode terminar antes da nova batida. A batida posterior permanece livre e durável.
- Repetir a primeira ordem para obrigação sem pedido materializado.
- Usar barreiras com prazo, conexões independentes, commits reais e as travas reais. Mutantes: retirar a reconferência, antecipá-la para antes da trava e soltar a trava antes da escrita. [nao verificado]

Fundamento: `app/docs/CORTES.md:2244`, `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:55-77`.

#### CASO-DE-ORIGEM e prova dos dois TXT

- **CASO-DE-ORIGEM: col707, 24/12/2026, 07:00:07, competência 01/2027 → resposta antes da conta mensal, pedido durável, TXT correto durante a espera e mesmo resultado financeiro após consumo.** A fatia 1 já contém a entrada sintética correspondente, com mensal aberto, dia lavrado e corte 21. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198-249`. A confirmação dos valores individuais reais de produção está [nao verificado].

- Estender esse teste e acrescentar a prova por `app/folha/tests/test_txt_conta_pendente.py`. O caso sintético atual tem zero minutos nas rubricas verificadas e um turno aberto. Para exigir presença física no TXT, preparar também rubrica exportável conhecida pela regra e demonstrar o valor esperado da matrícula. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199-205`, `app/folha/export.py:842-855`.

- Preparar duas bases de teste independentes com os mesmos cadastros, batidas, mensais, TXT vigente e carimbo verde. Na A, gerar o TXT com pedidos pendentes. Na B, consumir completamente os pedidos e posteriormente gerar pela mesma porta. Comparar conteúdo integral, matrícula, rubrica, quantidade e inclusão de pessoas. Conferir a tentativa e o carimbo iniciais e finais. `app/docs/CORTES.md:2246`, `app/folha/porta_export.py:1377-1417`.

**Os três cuidados obrigatórios:**

- Independência das duas execuções, pois o primeiro TXT altera `matriculas_entregues`, que participa do crivo de HE do segundo. Mutante: executar os dois cliques sequencialmente sobre a mesma base. `app/folha/export.py:1121-1129`.
- Caso de HE genuinamente nova antes ou depois do marco, acima do limite aplicável. Conferir os minutos, sua exclusão do pagamento sem decisão e a pendência pela L-097, além da igualdade dos arquivos. Mutante: ambos os TXT concordarem lendo o mesmo retrato antigo. `app/docs/LEIS.md:117`, `app/folha/export.py:1129-1149`.
- Caso com veredito efetivamente diferente após a batida. Assertar os valores anterior e posterior do veredito e o resultado de `_dias_sem_decisao`. Mutante: escolher um caso cujo veredito permaneça igual. `app/folha/export.py:1428-1487`, `app/docs/CORTES.md:2246`.

Empresa sem mensal fica em prova própria, incluindo a variante em que existem mensais, todos fora dos estados elegíveis. `app/folha/views.py:233-249`, `app/docs/CORTES.md:2246`.

Qualquer alteração de linha, inclusão ou exclusão causada pela conta pendente interrompe a obra e volta ao responsável pelo aval. `app/docs/CORTES.md:2246`.

**Testes atuais a estender** [nao verificado]

- `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:107` — o teste dos três crivos ganha cenário com a quarta trava, conforme “Aprovar, um ou em lote, pula a pessoa e diz o nome”. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:252` e `app/folha/tests/test_contrato_export_um_juiz.py:143-218` — acrescentar pendência às travas sem alterar `status` e `motivo` de entrada. Os casos atuais sem obrigação conservam as expectativas. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_folha.py:33-36` e `app/ponto/tests/test_recalculo_apaga_aprovacao.py:234-271` — conservar idempotência, carimbos e comportamento de reabertura, acrescentando reconferência sob trava. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_do_export.py:226-597` — acrescentar exclusão temporária da cobertura sem enfraquecer divergência efetiva, validade do carimbo ou tentativa. `app/docs/CORTES.md:2244`.
- `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` — completar o CASO-DE-ORIGEM com a geração do TXT durante a espera. `app/docs/CORTES.md:2246`.

**Tamanho estimado:** 380–540 linhas de produção e 450–620 de teste. [nao verificado]. [nao verificado]

---

### Lote 2 — Dia, total, espelho, calendário, PDF, cartão e página do app

**ARQUIVOS de produção**

- `app/ponto/services/espelho.py` — `horas_do_dia`, `montar_dias`, `espelho_do_colab`. `app/ponto/services/espelho.py:122-138`, `app/ponto/services/espelho.py:800-854`, `app/ponto/services/espelho.py:1267`.
- `app/relatorios/cartao_pela_celula.py` — `_ler_folha`, `_totais_do_fechamento`, `folha_manda`. `app/relatorios/cartao_pela_celula.py:54-100`, `app/relatorios/cartao_pela_celula.py:292-386`.
- `app/relatorios/pdf_espelho.py` — `_coletar_dados_espelho`, `_coletar_dados_espelho_mes`, `_build_story`. `app/relatorios/pdf_espelho.py:176`, `app/relatorios/pdf_espelho.py:314`, `app/relatorios/pdf_espelho.py:363`.
- `app/colaboradores/services/calendario.py`, `app/colaboradores/services/drawer.py`, `app/colaboradores/views.py` — `contexto_calendario`, `contexto_drawer`, `calendario_ponto`. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:871-906`, `app/colaboradores/services/drawer.py:141-142`, `app/colaboradores/views.py:2211`.
- `app/relatorios/furos.py`, `app/ponto/views.py` — consumidores do calendário em `dataset_furos` e do espelho em `espelho_ponto`. `app/relatorios/furos.py:122-184`, `app/ponto/views.py:100-214`, `app/ponto/views.py:3701-3728`.
- `app/templates/ponto/espelho.html`, `app/templates/colaboradores/calendario_partial.html`, `app/templates/colaboradores/partials/_calendario_grade.html`, `app/templates/colaboradores/partials/painel_colaborador.html`, `app/templates/relatorios/furos.html`. `app/templates/ponto/espelho.html:290`, `app/templates/colaboradores/calendario_partial.html:69-73`, `app/colaboradores/views.py:3254-3256`, `app/relatorios/views.py:1634`.
- `app/folha/services/rescisao.py`, `app/templates/folha/_rescisao_posicao.html` — `posicao` e `saldo_banco_da_rescisao`. `app/folha/services/rescisao.py:73-127`, `app/folha/views_rescisao.py:53-57`.
- `app/colaboradores/services/ficha.py` — propagar a marca do resumo já consumido por `ficha_do_colab`. `app/colaboradores/services/ficha.py:198-211`.

**Construção**

- Levantar a carga de `conta_pendente` uma vez por pessoa e pelas competências abrangidas pela janela. Reusar o mapa no calendário, espelho, totais e PDF. A associação de dia e competência vem da autoridade existente. `app/ponto/services/fechamento.py:2014-2020`, `app/ponto/services/dia_pago.py:786`.

- Dia com `DiaPago` existente, inclusive zero, conserva o número lavrado. Acrescentar a marca **conta chegando** junto da informação financeira. Dia sem lavratura usa `horas_do_dia` e o rótulo **sem apuração ainda**, com a fonte discriminada. `app/ponto/services/espelho.py:122-138`, `app/docs/CORTES.md:2246`.

- O total mensal correspondente recebe a marca. Reutilizar o mapeamento financeiro existente. O PDF conserva a mesma resposta do produtor, inclusive quando a janela cruza competências. `app/relatorios/cartao_pela_celula.py:77-100`, `app/relatorios/pdf_espelho.py:298-299`, `app/relatorios/pdf_espelho.py:448-515`.

- A página `/ponto/espelho/` servida dentro do aplicativo consome o mesmo template web. O JSON nativo mantém sua apresentação contratada. `app/api/painel_do_app.py:41-46`, `app/api/views.py:1328`, `app/docs/CORTES.md:2246`.

- Rescisão que apresenta o período e o saldo individual transporta a marca pela competência efetiva do número mostrado. O cálculo e a emissão do TXT de rescisão ficam sob a obra própria. `app/folha/services/rescisao.py:73-127`, `app/docs/BACKLOG.md:1558`.

**RED e mutantes**

| Dado e ato | Esperado | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Dia lavrado com número antigo e batida nova na fila | Número antigo e marca no dia | Substituir pelo cálculo instantâneo | `app/ponto/tests/test_espelho_conta_pendente.py` |
| Dia lavrado em zero, cálculo atual positivo | Zero gravado com marca | Tratar zero como ausência | Mesmo arquivo |
| Dia sem `DiaPago` | Número de `horas_do_dia` e rótulo sem apuração | Mostrar zero ou apresentar número como lavrado | Mesmo arquivo |
| Janela com duas competências e pendência em uma delas | Marca no recorte afetado e total correspondente | Usar mês civil ou marcar competência alheia | Mesmo arquivo |
| Abrir espelho, PDF e cartão antes e depois do consumo | Mesma marca antes, retirada após baixa e número novo | Omitir marca em um dos três | `app/relatorios/tests/test_cartao_conta_pendente.py` |
| Calendário individual, gaveta e relatório de furos | Mesma marca na informação financeira comum | Marcar apenas a página principal | `app/colaboradores/tests/test_calendario_conta_pendente.py`

[truncado em 20000 de 47094 caracteres]

## 28/12 04:37 · sessao 736c0c703c6a · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 16 de 25, teste 17 de 60 | proximo: Code conferir os sete REDs, mutantes e suite | onde: app/chamados/services/declaracao_texto.py:665

### Sete quedas

- `test_declaracao_textual_reusada_recortada` — pergunta duplicada. Antecipei a montagem à emissão do cartório e acrescentei a conferência da identidade reaproveitada. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:312`.
- `test_inline_misto_e_botoes` — entrada já emitida. Reaproveitei essa pergunta, mantendo a contestação no marco da saída. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:274`.
- `test_a_fila_do_supervisor_gateia_o_aplicar_pelo_aceita` — procura pelo antigo `if`. Agora exige o `elif` e verifica os limites do ramo, incluindo o formulário. `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:300`.
- `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` — import no topo incompatível com o módulo isolado. Restaurei o import anterior e coloquei os novos imports nos consumidores. `app/chamados/services/fio.py:232,478,491`.
- `test_producao_respeita_catraca` — atribuição condicional não reconhecida pela catraca. As duas leituras agora usam atribuição direta do compositor. `app/chamados/services/declaracao_texto.py:667,708`.
- `test_MORDE_get_do_app_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:37`.
- `test_MORDE_par_do_intervalo_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:33`.

### Defeitos a plantar

| Teste | Trecho corrigido → mutante | [nao verificado]
|---|---|
| Três testes da catraca | `resposta = DecisaoPergunta.composta(canonica)` → `resposta = DecisaoPergunta.composta(canonica) if canonica is not None else None`. Plantar em cada sítio separadamente. `declaracao_texto.py:667,708` | [nao verificado]
| OS6 | `from chamados.models import ChamadoColaborador` → `from chamados.models import ChamadoColaborador, DecisaoPergunta, perguntas_vivas_de` no topo. `fio.py:232` |
| O318 | Mover o formulário contendo `Aplicar {{ pt.hora }} e validar` para depois do `{% endif %}` que fecha o ramo. `modal_fio.html:142–154` |
| O199 inline | `hora = PerguntaDisputa.do_fato(c.pk, 'saida_sem_entrada', self._dia()).get()` → restaurar o `PerguntaDisputa.objects.create(...)` da base para o mesmo fato. `test_o199_aceite_de_folga_decide_o_dia.py:274` |
| O199 textual | Mover `ch, d, (p,) = self._questionario(c, dia, ['FOLGA_CONTESTA'])` para depois de `call_command('processar_cartorio', '--empresa', str(self.emp.pk), '--apply', verbosity=0)`. `test_o199_aceite_de_folga_decide_o_dia.py:313–318` |

O teste textual exige a mesma identidade do marco para provar o reaproveitamento. Por isso, antecipei a criação da pergunta e acrescentei a conferência do seu PK após o cartório. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:319`.

**LEI-AKITA:** origem=app/chamados/services/declaracao_texto.py:665, testemunha=DecisaoPergunta.composta, RED=sete quedas de x_1, quem-mais-le=seção D do dossiê, juízes novos=0, padrão=Policy Enforcement Point.

**Conferência:** AST dos quatro arquivos e `git diff --check` passaram. Contagem pelas linhas adicionadas. Execução dos REDs, mordida dos mutantes e suite [nao verificado]. [nao verificado]

## 28/12 04:33 · sessao 30400c8ad89a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: encerra e volta | pioras confirmadas 15 de 15 | commit df1dfea4f83fc0026eb044364be8a94c38e077a5 | proximo: devolver lista de regressões | onde: app/ponto/turnos.py:1417

## 1. Os 15 dias

Valores em minutos trabalhados, hoje → candidato, conforme x_3.

- **col288 22/10 — piora confirmada.** 351 → 60. Jornada até 23:00, pausa prevista anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col465 21/09 — piora confirmada.** 360 → 391. Bruto 391, menos 31 de sobreposição da pausa. Indenização zero. `app/docs/LEIS.md:79,82,117`.
- **col934 16/10 — piora confirmada.** 420 → 1378. Primeiro bloco fechado, retorno aberto, próxima entrada quase 16 horas depois. `app/docs/CORTES.md:908,970`.
- **col516 23/11 — piora confirmada.** 651 → 711. Bruto 711 menos pré-assinalação de 60. Indenização zero. `app/docs/LEIS.md:79,82,119`.
- **col898 30/11 — piora confirmada.** 298 → 358. Bruto 358 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,119`.
- **col288 23/12 — piora confirmada.** 337 → 61. Entrada 17:23, saída computável 23:00, pausa anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col355 25/10 — piora confirmada.** 352 → 54. Jornada 15:00–20:52, pausa anterior à entrada. `app/docs/LEIS.md:82,121`.
- **col992 03/11 — piora confirmada.** 368 → 368, mas surge indenização indevida de 60. Pausa registrada de 55, déficit tolerado de 5. Saída retratada excluída. `app/docs/LEIS.md:76,80`.
- **col320 18/12 — piora confirmada.** 355 → 61. Trabalho comprovado entre retorno 13:05 e saída 19:00. `app/docs/LEIS.md:121,122`.
- **col489 28/08 — piora confirmada.** 839 → 420. Dois blocos de jornada, com descontos de 60 cada, pertencem ao vínculo iniciado em 28/08. `app/docs/LEIS.md:155`.
- **col922 04/11 — piora confirmada.** 398 → 458. Bruto 458 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,121`.
- **col820 28/10 — piora confirmada.** 174 → 610. DNA daquele dia termina às 22:00, entrada às 19:06. `app/docs/CORTES.md:562,916`, `app/docs/LEIS.md:117`.
- **col1074 09/12 — piora confirmada.** 300 → 554. Janela 12:50–19:00 menos pausa de 70. `app/docs/LEIS.md:79,82,117`.
- **col489 27/08 — piora confirmada.** Saída órfã passa a carregar 419 minutos pertencentes ao dia seguinte e ao novo vínculo. `app/docs/LEIS.md:119,122,155`.
- **col922 07/11 — piora confirmada.** 399 → 459. Bruto 459 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,113`.

O recorte da pausa ao trecho alcançado também está explicitamente decidido em `app/docs/PROMPTS.md:3990`. As demais rubricas ausentes de x_3 são [nao verificado].

## 2–3. Causas e padrões para contar

**A. L-084 aplicada prematuramente ao par provisório — 7 dias.** col288 (2), col465, col355, col320, col898 e col1074. O candidato testa a distância da primeira S ao hf antes de conhecer a saída definitiva. Pode impedir a absorção e encerrar precocemente a jornada. Regressão introduzida em `parear_turnos`, `app/ponto/turnos.py:1417-1427`, x_2.
- Padrão. E–S–S, pausa com horário, primeira E distante mais de 180 min de hi, primeira S distante mais de 180 min de hf e próxima de um marco interno em até 90 min. Segunda S próxima da saída prevista. Classes x_5 E `not,trab`, E `atraso,not,trab`, E `trab`, C `atraso,desc,paga,trab`, C `atraso,desc,trab` e C `desc,e50,extra,paga,trab`. `app/ponto/turnos.py:1410-1427`.

**B. Borda ou propriedade da ata prevalece sobre pausa incompleta — 4 dias.** col516, col992 e col922 (2). O candidato passa a consumir propriedade mesmo de luzes cuja ata não publicou papel e veta absorção por borda. Ramos novos em `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1694-1715`, e `parear_turnos`, `:1314-1326,1389-1410,1469`.
- Padrão. Turno noturno, três marcas E–S–S, E–E–S ou E–S–E sem saída apurável, marca intermediária próxima da pausa cadastrada. Classes x_5 C `atraso,desc,not,paga,trab`, C `antec,atraso,desc,not,paga,trab` e D 1→2 `not,paga`. A luz e a guarda efetivamente acionadas em cada caso são [nao verificado].

**Efeito financeiro comum a A e B.** A geometria partida impede a pré-assinalação quando `_pausa_pre_assinalada` exige exatamente um turno. A substituição de períodos pela ata pode ainda recuperar o bruto integral. Defeito preexistente exposto pela regressão do pareamento. `app/ponto/motor_calculo_v2.py:2198-2207,676-751`.

**C. Fecho posicional atravessa descanso — 1 dia.** col934. A retirada do teto previsto+4h permite que a pós-passagem tome a entrada do dia seguinte como saída, quando não encontra hi concorrente. Falta preservar a separação nesse caminho. `app/ponto/turnos.py:972-990,1036-1059`.
- Padrão. E–S–E–E, pausa fechada até 180 min, última E no dia seguinte, vão superior a 180 min após retorno, total inferior a 26h. Classe E `desc,e100,e50,extra,not,trab`, um dia em x_5. `app/docs/CORTES.md:911`, `app/docs/PROMPTS.md:2852`.

**D. Propriedade atravessa vínculo — 2 dias.** col489. A propriedade nova pode anteceder o julgamento da vigência na formação de `data_turno`. O recorte por segmento aceita o dia assim atribuído. Regressão do candidato. `app/ponto/turnos.py:301-302,1192,1709-1712,2026-2032`.
- Padrão. Troca de vínculo à meia-noite, véspera sem marcos, S órfã na véspera e E–S–E–S na madrugada do novo vínculo. Classe em x_4 `caso que piorou ou em duvida`. Correspondência exata em x_5 [nao verificado].

**E. Herança financeira — 1 dia.** col820. O motor conserva a herança legada de até seis horas entre períodos, mesmo diante de outro dia do juiz. Defeito anterior potencialmente exposto. `app/ponto/motor_calculo_v2.py:2815-2843`. A composição exata dos 610 minutos é [nao verificado].
- Padrão para investigação. E–S e E–S subsequente iniciada na madrugada, vão inferior a seis horas, DNA do primeiro dia diurno e template noturno. Classe E `desc,paga,trab`, um dia em x_5.

## 4. Origem e casos separados

- **col922 20/12 — fecha.** 585 − 60 = 525 minutos, indenização zero. x_1, caso de origem, e x_6, caso #148.
- col263 24/08 — ainda paga 13, devido zero. x_6, #54.
- col911 08/09 — ainda paga 21, devido 12. x_6, #143.
- col788 19/12 — ainda paga zero, devido 12. x_6, #129.

## 5. Proibido

- O diff altera reconhecimento de pausas e remove o teto de `_pausa_fechada_carimbada`. A preservação do separador por classe nesse caminho é [nao verificado]. `app/ponto/turnos.py:876-893`.
- Altera a alimentação financeira fora da antecipação ao publicar `atas_curtas` junto às recusadas. `app/ponto/adaptador_motor.py:54-56`, `app/ponto/motor_calculo_v2.py:676`.
- Altera a base da HE e o recorte da pausa para recuperação da entrada, previstos no aval. Os limites numéricos de tolerância permanecem iguais no diff fornecido. `app/ponto/motor_calculo_v2.py:2055-2079,3227-3262,3700-3734`.
- A catraca e o placar não têm alteração direta no diff x_2. Efeito indireto sobre a porta da batida [nao verificado]. `app/api/views_core.py:617-641`, `app/ponto/turnos.py:2372-2379`.
- A decisão de pareamento continua dentro de `parear_turnos`. A coerência entre todos os leitores é [nao verificado].

## 6–7. Decisão e eventual outra volta

**Encerra e volta.** O item (4) de x_1 determina literalmente: “na segunda, se ainda piora alguem ou o caso de origem segue errado sem causa provada, encerra e volta a mim com a lista.”

Além dos 15, x_6 registra 2 regressões entre os 174 casos, col489 28/08 e col988 16/10. A segunda exige investigação própria [nao verificado].

Onde concentrar eventual correção: `app/ponto/turnos.py:1314-1427,1036-1059,301-302,1709-1712`. A herança permanece localizada em `app/ponto/motor_calculo_v2.py:2815-2843`. Preservação dos 54 acertos da leitura cega após outra correção [nao verificado].

A cópia contém o produto apresentado, mas não disponibiliza `.git` para conferência independente do hash e da base [nao verificado].

## 28/12 04:31 · sessao e4251c67fb61 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | commit cd0054b31628e41fdca64ba9e5e855ca5881fe92 | proximo: devolver ao Ronald conforme x_1 | onde: app/chamados/models.py:5364

## Bloqueios

1. **D-2 ainda aberto na classe.** O carimbo de validação pedido explicitamente foi curado. Mas `admin_encerra` → `fechar` → `fechar_por_admin` → `carimbar_identidade` registra SILENCIO e emite 11, embora seja decisão do admin. A mesma classificação incorreta alcança REABERTURA, RETRATACAO e ABSORCAO. `app/chamados/models.py:2372,3741,3755,3999,5364,5738-5739`.
   - RED: ampliar `test_encerrar_uma_pergunta_deixa_a_irma_viva_e_a_disputa_aberta` para exigir 12 e ausência de 11. A disputa permanece aberta, portanto o aviso 9 não salva esse caminho. `app/chamados/tests/test_c7_tela_admin_encerra.py:290-302`.

2. **Batida de chão com selfie ganha aviso de retratação.** A API registra a batida, chama `anexar_foto`, que chama `anotar`, que emite 2 incondicionalmente após qualquer alteração. São três SQL síncronos adicionais no caminho da batida normal. Contraria o corte do item 6. Mesma classe de classificação do D-2, com custo adicional no chão. `app/api/views.py:667,773`, `app/api/views_core.py:762`, `app/ponto/registro_batida.py:391,480`, `app/docs/CORTES.md:2495`.
   - RED: ampliar `test_pwa_com_foto_nao_cria_disputa_de_foto` para exigir ausência do aviso 2. `app/api/tests/test_api_bater_pwa.py:95`.

3. **Batida sem célula pode deixar a frase da Resolver envelhecida.** Reproduzir com chamado vivo, duas perguntas pendentes ancoradas nele, sem célula e sem batida no dia. Publicar a fotografia e registrar a primeira entrada pela porta real. A presença muda «Falta o dia inteiro» para «Falta a entrada e a saída». O cartório retorna sem célula, a primeira entrada não fecha turno anterior e as perguntas sem carimbo continuam vivas. `app/chamados/services/resolver_caso.py:84-95,424-439`, `app/ponto/registro_batida.py:233-241`, `app/ponto/services/cartorio.py:2445-2447`, `app/ponto/nucleo.py:64-71`, `app/chamados/juizes.py:1707-1708`.
   - RED: adaptar a montagem de `test_1_1_falta_dia_inteiro_ou_as_pontas` para esse ramo e exigir igualdade incremental após `registrar_batida`. Classe distinta de D-2/D-4. Execução [nao verificado]. `app/chamados/tests/test_resolver_lista_autoridades.py:534-541`.

## Demais verificações

- **D-4 fechado na classe examinada.** Os quatro registros do emissor e consumidor passam causa sanitizada e `com_rastro=False`. O teste da restrição real cobra SQLSTATE, origem e ausência do conteúdo da linha. `app/chamados/services/lista_resolver_lavrada.py:360-401,484-492,534`, `app/core/observ.py:73-82`, `app/chamados/tests/test_avisos_resolver.py:121-138`.
- **Transporte.** Um receptor com `dispatch_uid` e envio síncrono. Sem receptor registrado, o sinal não grava aviso. As configurações base e SaaS incluem chamados. Escrita durante inicialização ou em processo sem esse app pronto [nao verificado]. `app/chamados/services/avisos_resolver.py:5-11`, `app/chamados/signals.py:19`, `app/chamados/apps.py:8-10`, `app/config/settings/base.py:9-32`, `app/config/settings/saas.py:35-53`.
- **Redundância.** A costura pode emitir 12 pelo save, 13 pela identidade e 4 pelo evento da célula. O x_6 cobra exatamente um 4 por emissão direta e zero quando suprimido. `app/chamados/signals.py:295-312`, `app/chamados/services/fio.py:1258-1263`, `app/chamados/models.py:4075-4080`, `app/chamados/tests/test_avisos_resolver_chamados.py:104-112`.
- **Atomicidade e carga.** Edição, permuta, regeneração, insumos, vínculo e decisões têm emissão dentro das respectivas transações. Os INSERTs do aviso e da falha têm savepoints próprios. Tempo de espera do INSERT e mediana das 200 batidas [nao verificado]. `app/ponto/portas/celula.py:406,809,1399,1479,1600,1725,1749-1752,1803-1807,2115-2117`, `app/chamados/services/vinculos.py:87-104`, `app/chamados/services/lista_resolver_lavrada.py:382-401`.
- **A16 verdadeiro.** O módulo importa UUID, Signal e relógio. A ligação ao escritor fica no módulo de sinais carregado pelo `ready`. O selo restaura `sys.modules` após provar a inércia. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/signals.py:18-19`, `app/core/tests/test_contract_direcao_a16.py:140-172`.
- **Consumidor.** Trava exclusiva por schema, conferência da sessão, reserva dos IDs selecionados e publicação com relógio renovado em REPEATABLE READ. Aviso novo da mesma pessoa permanece pendente se nasceu fora da seleção. Rollback da publicação conserva a tentativa e permite repetir. `app/chamados/services/lista_resolver_lavrada.py:48-94,288-300,459-474,510-529`, `app/chamados/tests/test_avisos_resolver.py:178-237,550-566`.
- **Captura.** A chave de aviso de savepoint desfeito pode permanecer na memória, mas a linha revertida desaparece da fotografia. O teste de cerca cobra reversão conjunta da ata e do aviso. `app/chamados/services/foto_e4b.py:135-138,340-343`, `app/chamados/tests/test_e4b_c4_orm.py:218-245`.

## Tetos e os 34 testes [nao verificado]

- Vínculo 6→8 SQL, sendo três do aviso e um SELECT eliminado. E2 conserva 15 SQL por vivo; C20 conserva delta original 2 e cobra delta total 5. `app/chamados/tests/test_porta_vinculos.py:81,376-393`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:256-257`, `app/chamados/tests/test_c20_juiz3_outbox.py:194-197`.
- O teto de três furos que ficam subiu 225→226. A igualdade de 256 SQL entre base e cura está declarada, sem captura SQL fornecida para conferência independente. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-293` [nao verificado].
- **A1–A9:** os contadores exigem 8/10, 2 e 4/10 avisos conforme os cenários. Conferem quantidade e tripleto SQL, mas os tipos estão somente nos comentários. Trocar 12 por 11 pode conservar todos esses números. A correspondência integral entre cada ocorrência e a regra segue [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:324-335,489,524,559`.
- **B1–B10:** as nove identidades correspondem aos sítios atuais. B11–B14 corrigem falso positivo da catraca: o literal do dicionário conserva a fotografia sem produzir argumento nomeado `data_evento`. `app/chamados/tests/e4b_c12_ast.py:20-28`, `app/chamados/models.py:232,338,503,710,882,902,1548,1846,1866,3637`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126`.
- **C1–C11:** os dublês recebem os atributos exigidos pelo aviso e a assinatura real de `dias_do_salvamento`. `app/ponto/tests/test_justificativa_entrada_c13.py:58-59`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`, `app/ponto/turnos.py:3302`.
- **REDs:** W1, W2, W4 e x_6 mordem perda de emissão. W3 morde a forma AST, preservando a semântica da fotografia. Os motivos efetivos das 61 quedas e o total de linhas contra a base [nao verificado]. `app/chamados/veredito_lavrado.py:300-301`, `app/ponto/tests/test_selo_chokepoint_escrita.py:405-421,524`, `app/chamados/tests/test_porta_vinculos.py:243-244`.

## Fila de x_3

- **B2:** fotografia consolidada ainda pode atribuir mudanças concorrentes de avisos antigos ao relato. `app/chamados/management/commands/backfill_fio_morto_e4b.py:576-580`.
- **B2:** cobertura conjunta de conflito, falha, savepoint desfeito e dois colaboradores no comando real continua incompleta. `app/chamados/tests/test_avisos_resolver_chamados.py:412-484`.
- **B2:** devolução de acervo, validação real de duas perguntas antigas e rollback da retratação continuam sem prova integral. `app/chamados/tests/test_avisos_resolver_chamados.py:326-383`.
- **B2:** agregação dos INSERTs e redução das emissões redundantes, incluindo prova dos tipos por cenário. `app/chamados/services/avisos_resolver.py:14-22`, `app/chamados/services/fio.py:2009-2012`.

Prevalência em produção, latência efetiva e execução dos REDs aqui identificados [nao verificado].

## 28/12 04:29 · sessao 2198c0220eef · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 284 de 420, teste 348 de 380 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/services/gestao_fechamento.py:22

**Construção do bloco 1 entregue na cópia, sem commit.** O verde refere-se à construção e à conferência estática. A certificação dos testes permanece [nao verificado]. [nao verificado]

## Decisões

- D-1. Universo anterior nas colunas, com junção por identidade e identificação de ausência de retrato. `app/folha/services/gestao_fechamento.py:49`
- D-2. Leitura leve em lote na abertura e `montar_resumos` ao abrir colunas. `app/folha/services/gestao_fechamento.py:72`
- D-3. Projeção única de situação na Folha, com precedência existente para Sem âncora. Exportado permanece sem rótulo, conforme x_3. `app/folha/services/gestao_fechamento.py:22`
- D-4. Ordenação global anterior à paginação de 50 pessoas. `app/folha/views_gestao.py:127`
- D-5. Reaproveitamento das autoridades de universo, vínculo, filtro, mensal, resumos e travas. `app/folha/services/gestao_fechamento.py:4`

## REDs e mutantes

Os defeitos plantados abaixo são instruções para a conferência pelo Code. A execução e a morte dos mutantes estão [nao verificado].

| RED | Teste | Mutante, trecho antes → depois | [nao verificado]
|---|---|---|
| 1.1 | `test_gestao_situacao.py:76` | `visiveis.update(l['colab'] for l in ausentes)` → `pass` |
| 1.2 | `test_gestao_situacao.py:82` | `linhas, _ = montar_resumos(...)` → acrescentar novamente as linhas com identidade presente no retrato |
| 1.3 | `test_gestao_situacao.py:87` | `total=len(pessoas)` → `total=len(pessoas) + len(fotos - ids_anteriores)` |
| 1.4 | `test_gestao_situacao.py:93` | `elif status == 'aberto':` → `elif status != 'aprovado':` |
| 1.5 | `test_gestao_situacao.py:99` | `if turnos > 0:` → `if turnos > 0 and status != 'aprovado':` |
| 1.6 | `test_gestao_situacao.py:107` | `rotulo = ''` → `rotulo = 'Pendente'` |
| 1.7 | `test_gestao_situacao.py:128` | `trava_do_grupo(travas) == 'sem_ancora_12x36'` → `'sem_ancora_12x36' in travas` |
| 1.8 | `test_gestao_situacao.py:146` | `montar_resumos(..., empresa_id)` → `montar_resumos(..., empresa_id or rec['emps'][0].pk)` |
| 1.9 | `test_gestao_situacao.py:154` | `if contagem[chave]:` → `if True:` no laço das situações |
| 1.10 | `test_gestao_situacao.py:160` | Preservar a ordem de `montar_resumos` → `linhas.sort(key=lambda r: not (r['faixa'] == 'cego'))` |
| 1.11 | `test_gestao_situacao.py:163` | `ordenar_colunas(linhas, ordem, direcao)` antes de `Paginator` → ordenar somente a página |
| 1.12 | `test_gestao_situacao.py:186` | `if colunas:` que escolhe o montador → `if True:` |
| 1.13 | `test_gestao_situacao.py:195` | `por_id = {f.colaborador_id: f for f in mensais}` → consulta `mensais.filter(colaborador_id=c.pk).first()` dentro de laço |
| 1.14 | `test_gestao_situacao.py:220` | `esta_desligado(c)` → `c.situacao != 'ativo'` |
| 1.15 | `test_gestao_situacao.py:227` | `sem vigência` → `0%` na apresentação do espelho cego |

O RED 1.6 compara também a célula HTML produzida pelas duas telas. A exceção expressamente decidida para os dois estados exportados está registrada no teste. `app/folha/tests/test_gestao_situacao.py:107`

### RED 1.16 — matriz A10

As 42 células estão identificadas individualmente por `subTest`.

| Células | Teste | Defeito plantado | [nao verificado]
|---|---|---|
| S0–S6 T1 | `test_gestao_situacao.py:236` | Abertura por motivos → abertura em colunas ou alteração da contagem pertinente ao estado |
| S0–S6 T2 | `test_gestao_situacao.py:252` | `situacao in r['situacoes']` → `situacao not in r['situacoes']` |
| S0–S6 T3 | `test_gestao_situacao.py:261` | `reverse=direcao == 'desc'` → `reverse=direcao == 'asc'` |
| S0–S6 T7 | `test_gestao_situacao.py:267` | Projeção do mensal relido → projeção do estado anterior |
| S0–S6 T8 | `test_gestao_situacao.py:282` | Preservar situação e descartar página/pessoa → perder situação ou transportar página/pessoa no formulário |
| S0–S6 T9 | `test_gestao_situacao.py:303` | `nav += '&' + lista['estado_colunas']` → `pass` |

## Leituras por estado

| Estado da tela | Leitura |
|---|---|
| Abertura e motivos | Retrato, universo anterior, mensal restrito a identidade/status/turnos e vínculo de referência em lote. `app/folha/services/gestao_fechamento.py:49` |
| Colunas, empresa escolhida | Mensal completo, `montar_resumos`, prontidão, veredito e Sem âncora. `app/folha/services/gestao_fechamento.py:72` |
| Colunas, Todas | Mesmo montador com `empresa_id=None`, conforme comportamento da autoridade anterior. `app/ponto/services/fechamento_lista.py:85` |
| Ordenação e paginação | Conjunto integral filtrado antes da página. `app/folha/views_gestao.py:127` |

O selo SQL existente agora exige exatamente uma leitura leve adicional, preservando a leitura das quatro horas exclusivamente para a pessoa aberta. `app/folha/tests/test_gestao_folha.py:1055`

## Inventário

| Arquivo | Entrega |
|---|---|
| `app/folha/services/gestao_fechamento.py:1` | Novo serviço |
| `app/folha/views_gestao.py:127` | Estado, quadro e paginação |
| `app/templates/folha/_gestao_colunas.html:1` | Nova tabela |
| `app/templates/folha/_gestao_barra.html:13` | Alternância de modo |
| `app/templates/folha/_gestao_lista.html:1` | Inclusão das colunas e LED clicável |
| `app/templates/folha/_gestao_parcial.html:9` | Estado HTMX |
| `app/templates/folha/gestao.html:46` | Integração do redimensionador existente |
| `app/folha/tests/test_gestao_situacao.py:1` | REDs do bloco |
| `app/folha/tests/test_gestao_folha.py:1055` | Emenda do contrato SQL |

Os novos imports estão em `app/folha/services/gestao_fechamento.py:2` e `app/folha/views_gestao.py:22`. As rotas existentes atendem ao bloco. `app/folha/urls.py:8`

## Encadeamento

O bloco 2 recebe `projetar_situacao`, as linhas de `montar_resumos`, o mensal gravado e o estado canônico das colunas. `app/folha/services/gestao_fechamento.py:22`, `app/folha/views_gestao.py:127`

Conferidos por AST os quatro arquivos Python alterados. `git diff --check` sem apontamentos. Execução dos REDs na BASE, mutantes, suíte, navegador, custo real de abertura e igualdade com produção permanecem [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/services/gestao_fechamento.py:22, testemunha=montar_resumos e fechamento gravado, RED=app/folha/tests/test_gestao_situacao.py:76, quem-mais-le=app/folha/views_gestao.py:205, juizes novos=0, padrao=Single Source of Truth.

## 28/12 04:27 · sessao aebc14a4ca48 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 16 | so B 14 | as duas 0 | nenhuma 27 | sem resposta 11 | proximo: conferir a chave | onde: app/docs/CORTES.md:871

```json
[
  {"i":1,"dia":"col1051 2026-12-09","certa":"nenhuma","trab":233,"paga":0,"motivo":"Entrada faltante; pausa 11:52–13:12, 80min; retorno até 17:05. L087/L088 app/docs/LEIS.md:121-122"},
  {"i":2,"dia":"col369 2026-12-13","certa":"nenhuma","trab":410,"paga":0,"motivo":"14:03–21:53, pausa61; saída antecipada limitada a10. B omite desconto. app/docs/CORTES.md:916 app/docs/LEIS.md:113"},
  {"i":3,"dia":"col788 2026-09-25","certa":"nenhuma","trab":936,"paga":0,"motivo":"Folga; 04:40–05:26 e 07:05–21:55, pausa99. Ambas excedem a soma dos pares. L031 app/docs/LEIS.md:80"},
  {"i":4,"dia":"col814 2026-12-24","certa":"B","trab":316,"paga":0,"motivo":"12:00 efetiva–18:13, pausa58, saída antecipada102 pelo teto. L093/L097 app/docs/LEIS.md:113,117"},
  {"i":5,"dia":"col255 2026-10-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"17:56–23:02 fechado; E06:31 próxima de hf, papel de retorno ou saída indeterminado. [nao verificado] app/docs/LEIS.md:121,158"},
  {"i":6,"dia":"col107 2026-10-06","certa":"B","trab":440,"paga":0,"motivo":"06:59–15:52, pausa92. Duas pontas distantes; pontualidade zero. L084 app/docs/LEIS.md:118"},
  {"i":7,"dia":"col522 2026-12-25","certa":"nenhuma","trab":573,"paga":0,"motivo":"Folga; 12:55–23:28, pausa60. Ambas cobram pontualidade indevida. L093 app/docs/LEIS.md:113"},
  {"i":8,"dia":"col940 2026-12-21","certa":"nenhuma","trab":114,"paga":0,"motivo":"Entrada faltante; pausa12:00–13:00, retorno até14:54. Pontualidade em aberto. L088 app/docs/LEIS.md:122"},
  {"i":9,"dia":"col945 2026-10-22","certa":"B","trab":424,"paga":0,"motivo":"08:13–16:18, tipos E corrigidos pelos marcos, pausa preassinalada60; atraso14, antecipada42. L032/L087 app/docs/LEIS.md:82,121"},
  {"i":10,"dia":"col841 2026-11-19","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:51–06:54, pausa01:37–02:39 de62min; tipos intermediários invertidos. L087 app/docs/LEIS.md:121"},
  {"i":11,"dia":"col241 2026-11-08","certa":"A","trab":669,"paga":0,"motivo":"18:51–07:00, pausa61; entrada antecipada integra trabalhado noturno. app/docs/CORTES.md:916"},
  {"i":12,"dia":"col849 2026-10-09","certa":"A","trab":416,"paga":0,"motivo":"11:00–19:00, pausa64. Cadastro distante nas duas pontas; pontualidade zero. L084 app/docs/LEIS.md:118"},
  {"i":13,"dia":"col1026 2026-11-11","certa":"nenhuma","trab":422,"paga":0,"motivo":"Folga; 14:47–22:50, pausa60. Saída antecipada indevida nas duas contas. L093 app/docs/LEIS.md:113"},
  {"i":14,"dia":"col922 2026-10-12","certa":"sem resposta","trab":null,"paga":0,"motivo":"23:10–04:27 fechado; E07:03 próxima de hf, pausa sem fechamento inequívoco. Papel final [nao verificado]. app/docs/LEIS.md:121,158"},
  {"i":15,"dia":"col988 2026-12-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"17:46–05:58, vão54; união daria678 trabalhados, excedendo teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":16,"dia":"col992 2026-11-03","certa":"A","trab":368,"paga":0,"motivo":"19:00–01:07, pausa55, retorno02:03 aberto; saída retratada excluída. L025/L031 app/docs/LEIS.md:76,80"},
  {"i":17,"dia":"col173 2026-11-02","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:49–06:51, bruto722, intervalo ausente60 descontado; marca indenizável sem trilha. app/docs/CORTES.md:916,973"},
  {"i":18,"dia":"col320 2026-12-18","certa":"B","trab":355,"paga":0,"motivo":"Entrada faltante; retorno13:05, S14:05 órfã, saída19:00 pelos marcos. L087 app/docs/LEIS.md:121"},
  {"i":19,"dia":"col262 2026-09-24","certa":"nenhuma","trab":678,"paga":0,"motivo":"17:50–06:08, retorno02:02; saída de pausa faltante, desconto60. Entrada antecipada preservada. app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":20,"dia":"col130 2026-10-29","certa":"nenhuma","trab":672,"paga":0,"motivo":"18:56–07:06, pausa00:33–01:31 de58min. Última E é saída posicional. L115 app/docs/LEIS.md:158"},
  {"i":21,"dia":"col988 2026-11-13","certa":"A","trab":543,"paga":13,"motivo":"09:02–18:52, pausa47, HE autorizada, complemento13; duas pontas distantes. L031/L084 app/docs/LEIS.md:80,118"},
  {"i":22,"dia":"col788 2026-10-01","certa":"nenhuma","trab":1075,"paga":0,"motivo":"Folga; 03:48–04:46 e 06:00–22:58, pausa74. A omite trabalhado; B indeniza pausa tirada. app/docs/LEIS.md:80"},
  {"i":23,"dia":"col247 2026-10-24","certa":"nenhuma","trab":668,"paga":0,"motivo":"18:45–06:53, marca intermediária00:00; pausa incompleta preassinalada60. Entrada antecipada conta. app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":24,"dia":"col087 2026-10-19","certa":"B","trab":373,"paga":12,"motivo":"Entrada efetiva14:00, saída21:11, pausa58; realizado433 supera previsto líquido430. Pontualidade zero. app/docs/CORTES.md:1122 app/docs/LEIS.md:80,117"},
  {"i":25,"dia":"col1069 2026-12-21","certa":"nenhuma","trab":625,"paga":0,"motivo":"Folga; 12:20–23:55, pausa69. Ambas omitem trabalhado e cobram pontualidade. L093 app/docs/LEIS.md:113"},
  {"i":26,"dia":"col988 2026-10-16","certa":"sem resposta","trab":null,"paga":0,"motivo":"S12:00 isolada, quatro E; possível fechamento 17/10 às12:00 excede teto provisório. Pareamento [nao verificado]. app/docs/CORTES.md:871"},
  {"i":27,"dia":"col788 2026-10-02","certa":"sem resposta","trab":null,"paga":null,"motivo":"05:29–06:25 e 07:04–22:58, vão39; extensão excede teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":28,"dia":"col082 2026-10-27","certa":"A","trab":447,"paga":0,"motivo":"06:56–15:50, pausa88. Ambas pontas distantes dos marcos; pontualidade zero. L031/L084 app/docs/LEIS.md:80,118"},
  {"i":29,"dia":"col174 2026-11-11","certa":"B","trab":662,"paga":0,"motivo":"18:59–07:01, pausa61; ambas as pontas reais contam no turno noturno. app/docs/CORTES.md:916"},
  {"i":30,"dia":"col1100 2026-12-24","certa":"B","trab":403,"paga":0,"motivo":"09:24–17:07, pausa60, atraso25, saída antecipada233; última marca encerra jornada. L115 app/docs/LEIS.md:158"},
  {"i":31,"dia":"col272 2026-12-09","certa":"nenhuma","trab":275,"paga":0,"motivo":"Entrada10/12 00:22 pertence ao turno9; saída05:57, pausa incompleta60, atraso383. app/docs/CORTES.md:562 app/docs/LEIS.md:82"},
  {"i":32,"dia":"col489 2026-08-28","certa":"A","trab":839,"paga":0,"motivo":"00:00–08:00 pertence ao novo vínculo; 22:00–06:00 segunda jornada, descanso14h, duas pausas60. L132 app/docs/LEIS.md:155"},
  {"i":33,"dia":"col1105 2026-12-25","certa":"A","trab":660,"paga":0,"motivo":"17:54–06:04, pausa70; entrada real antecipada conta no noturno. app/docs/CORTES.md:916"},
  {"i":34,"dia":"col087 2026-10-25","certa":"B","trab":411,"paga":0,"motivo":"10:23–18:16, pausa61; atraso24 limitado a19 pelo previsto líquido430. app/docs/CORTES.md:1122"},
  {"i":35,"dia":"col277 2026-10-28","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:31–06:33, pausa02:00–03:00 de60min; tipos intermediários invertidos. L087 app/docs/LEIS.md:121"},
  {"i":36,"dia":"col363 2026-12-21","certa":"sem resposta","trab":null,"paga":0,"motivo":"E12:30 equidistante dos marcos de pausa; S13:30 e S17:00. Papel inicial [nao verificado]. L087 app/docs/LEIS.md:121"},
  {"i":37,"dia":"col820 2026-10-05","certa":"sem resposta","trab":null,"paga":0,"motivo":"20:14–21:22 fechado; E00:11 próxima de hf. Papel dessa marca [nao verificado]. L087/L115 app/docs/LEIS.md:121,158"},
  {"i":38,"dia":"col087 2026-11-20","certa":"nenhuma","trab":455,"paga":13,"motivo":"10:56–19:27, pausa57, feriado nacional; ambas omitem indenização13. L031/L097 app/docs/LEIS.md:80,117 app/core/views_config.py:126"},
  {"i":39,"dia":"col382 2026-10-26","certa":"nenhuma","trab":423,"paga":0,"motivo":"23:46–07:50, pausa incompleta preassinalada60; antecipação preservada. app/docs/CORTES.md:916 app/docs/LEIS.md:82"},
  {"i":40,"dia":"col450 2026-10-25","certa":"nenhuma","trab":907,"paga":0,"motivo":"12:56–05:03, bruto967, pausa ausente descontada60. L032 app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":41,"dia":"col087 2026-12-11","certa":"nenhuma","trab":265,"paga":13,"motivo":"14:00 efetiva–19:22, pausa57; complemento13 devido, pontualidade limitada pelo realizado450. app/docs/LEIS.md:80,117"},
  {"i":42,"dia":"col922 2026-11-04","certa":"B","trab":398,"paga":0,"motivo":"23:11–06:49, retorno04:00, pausa preassinalada60; atraso11, antecipada11. L032/L087 app/docs/LEIS.md:82,121"},
  {"i":43,"dia":"col788 2026-11-02","certa":"sem resposta","trab":null,"paga":null,"motivo":"Múltiplos blocos, marcas consecutivas invertidas e extensão superior ao teto. Jornada e pausas [nao verificado]. app/docs/CORTES.md:871"},
  {"i":44,"dia":"col988 2026-11-21","certa":"A","trab":618,"paga":0,"motivo":"07:46–18:59, pausa54; déficit6 dentro da tolerância. HE autorizada. L031 app/docs/LEIS.md:80"},
  {"i":45,"dia":"col348 2026-10-12","certa":"nenhuma","trab":658,"paga":0,"motivo":"Intermitente; 06:37–18:35, intervalo ausente60 descontado, marca retratada excluída. app/docs/CORTES.md:891 app/docs/LEIS.md:76,82"},
  {"i":46,"dia":"col522 2026-12-21","certa":"A","trab":504,"paga":0,"motivo":"13:36–23:00, pausa60; escala atravessa meia-noite, antecipação preservada. app/docs/CORTES.md:916"},
  {"i":47,"dia":"col820 2026-10-28","certa":"A","trab":174,"paga":0,"motivo":"19:06–23:28, saída efetiva22:00; entrada inicial ausente, marca00:43 do dia seguinte. app/docs/CORTES.md:562,916"},
  {"i":48,"dia":"col788 2026-09-30","certa":"sem resposta","trab":null,"paga":0,"motivo":"05:17–06:11 e 08:05–21:59, vão114; extensão excede teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":49,"dia":"col911 2026-10-22","certa":"B","trab":500,"paga":0,"motivo":"Entrada efetiva10:00, E11:00 excedente, retorno14:00, saída19:20; pausa preassinalada60. L032/L087/L097 app/docs/LEIS.md:82,121,117"},
  {"i":50,"dia":"col300 2026-10-28","certa":"nenhuma","trab":673,"paga":0,"motivo":"17:48–06:01, bruto733; desconta60 sem indenização por marca sem trilha. app/docs/CORTES.md:916,973"},
  {"i":51,"dia":"col220 2026-12-20","certa":"nenhuma","trab":435,"paga":0,"motivo":"07:00 pertence à véspera; jornada22:13–07:00, pausa92. Ambas incluem marca indevida. L085/L115 app/docs/LEIS.md:119,158"},
  {"i":52,"dia":"col923 2026-12-26","certa":"B","trab":427,"paga":0,"motivo":"19:26–05:01, pausa148; intervalo efetivamente tirado, pontualidade zero pelo teto. L031/L093 app/docs/LEIS.md:80,113"},
  {"i":53,"dia":"col297 2026-12-20","certa":"B","trab":483,"paga":0,"motivo":"19:57–05:00, pausa60; entrada antecipada preservada, pontualidade zero pelo teto. app/docs/CORTES.md:916 app/docs/LEIS.md:113"},
  {"i":54,"dia":"col865 2026-10-22","certa":"A","trab":403,"paga":0,"motivo":"12:17–20:00 efetiva, pausa59; atraso limitado a1 pelo realizado419 e previsto líquido420. app/docs/CORTES.md:916,1122"},
  {"i":55,"dia":"col788 2026-10-05","certa":"A","trab":1001,"paga":27,"motivo":"Folga; 05:39–06:29 e 07:02–22:52, pausa33, E23:52 aberta. Complemento27. L031 app/docs/LEIS.md:80"},
  {"i":56,"dia":"col245 2026-12-24","certa":"A","trab":511,"paga":0,"motivo":"08:52–18:31, pausa68; duas pontas distantes, entrada real preservada. L084 app/docs/LEIS.md:118 app/docs/CORTES.md:916"},
  {"i":57,"dia":"col1074 2026-12-09","certa":"B","trab":300,"paga":0,"motivo":"Entrada efetiva12:50, saída19:00, retorno faltante, pausa preassinalada70. L032/L097 app/docs/LEIS.md:82,117"},
  {"i":58,"dia":"col489 2026-08-27","certa":"A","trab":null,"paga":null,"motivo":"27/08 apenas S08:00 órfã; pares de28 pertencem ao novo vínculo. Valores [nao verificado]. L132 app/docs/LEIS.md:155"},
  {"i":59,"dia":"col502 2026-10-14","certa":"nenhuma","trab":214,"paga":0,"motivo":"10:00 efetiva–13:33, pausa139, retorno15:52 aberto. L031/L097 app/docs/LEIS.md:80,117"},
  {"i":60,"dia":"col712 2026-12-16","certa":"nenhuma","trab":296,"paga":0,"motivo":"Entrada faltante; pausa11:01–12:04 de63min, retorno até17:00 efetiva. Déficit9 tolerado. app/docs/LEIS.md:80,117,121"},
  {"i":61,"dia":"col1052 2026-11-27","certa":"A","trab":null,"paga":null,"motivo":"Folga27 sem marco, E21:00 aberta; madrugada28 pertence ao próprio dia. Valores [nao verificado]. app/docs/CORTES.md:562"},
  {"i":62,"dia":"col302 2026-12-06","certa":"sem resposta","trab":null,"paga":0,"motivo":"06:01–00:24 excede teto provisório; S06:02 adicional, retorno faltante. Pareamento [nao verificado]. app/docs/CORTES.md:871"},
  {"i":63,"dia":"col922 2026-11-07","certa":"A","trab":399,"paga":0,"motivo":"23:22–07:01, retorno04:00, pausa preassinalada60; atraso limitado21. L032/L093 app/docs/LEIS.md:82,113"},
  {"i":64,"dia":"col861 2026-12-06","certa":"nenhuma","trab":376,"paga":0,"motivo":"Entrada faltante; retorno13:26, S14:26 órfã, saída19:42. Indenização indevida na A. L087/L031 app/docs/LEIS.md:121,79"},
  {"i":65,"dia":"col451 2026-10-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"06:52–07:00 seguinte daria1447min, excedendo teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":66,"dia":"col1105 2026-12-23","certa":"B","trab":672,"paga":0,"motivo":"06:04 pertence à véspera; 17:54–06:03, pausa57, déficit3 tolerado. L085/L031 app/docs/LEIS.md:119,80"},
  {"i":67,"dia":"col988 2026-10-17","certa":"nenhuma","trab":371,"paga":0,"motivo":"S12:00 isolada; 15:39–22:48, pausa58, última E encerra jornada pela posição. L115 app/docs/LEIS.md:158"},
  {"i":68,"dia":"col382 2026-12-25","certa":"nenhuma","trab":513,"paga":0,"motivo":"19:24–04:58, bruto573, pausa fixa ausente descontada60; antecipação conta. app/docs/LEIS.md:82 app/docs/CORTES.md:916"}
]
```

**Causas agrupadas**

- Entrada antecipada perdida em escala que atravessa meia-noite — 2, 11, 19, 23, 29, 33, 39, 46, 53, 66, 68. app/docs/CORTES.md:916.
- Pausa efetivamente tirada tratada como suprimida — 6, 12, 16, 22, 28, 44, 52, 55, 59. app/docs/LEIS.md:80.
- Pausa ausente ou incompleta sem o desconto devido — 9, 17, 19, 23, 39, 40, 42, 45, 49, 50, 63, 68. app/docs/LEIS.md:82 e app/docs/CORTES.md:973.
- Complemento de pausa paga omitido ou incorreto — 21, 24, 38, 41, 55. app/docs/LEIS.md:80.
- Papel da marca determinado incorretamente pelo tipo gravado — 4, 9, 10, 18, 20, 30, 35, 64, 67. app/docs/LEIS.md:121,158.
- Pontualidade cobrada em folga ou jornada aberta — 1, 7, 8, 13, 25, 60. app/docs/LEIS.md:113 e app/ponto/motor_calculo_v2.py:1265.
- Teto de pontualidade incorreto — 2, 24, 34, 54. app/docs/LEIS.md:113 e app/docs/CORTES.md:1122.
- Dia da jornada ou troca de vínculo incorretos — 31, 32, 51, 58, 61, 66. app/docs/LEIS.md:119,155 e app/docs/CORTES.md:562.
- Limite de jornada contínua ou papel de marca insuficientemente determinado — 5, 14, 15, 26, 27, 36, 37, 43, 48, 62, 65. app/docs/CORTES.md:871 e app/docs/LEIS.md:121,158.
- Vínculos inativos sem término foram excluídos da candidatura à vigência nos dias 15, 21, 37, 44, 47, 56. A geradora efetiva da célula não consta do anexo [nao verificado]. app/escala/alimentacao.py:262.
- Para o dia 38, se o feriado não estiver registrado no calendário efetivo, o trabalhado pela janela diurna seria 271; a indenização permanece 13. Calendário efetivo [nao verificado]. app/docs/LEIS.md:80,117.

**Critério da comparação:** considerei rubricas omitidas em contas fechadas como zero. Essa convenção do anexo, a trilha da indenização ausente e os parâmetros empresariais necessários à apuração integral de HE e noturno estão [nao verificado].

## 28/12 04:25 · sessao 5cc81cf04fb3 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 17 | so B 22 | as duas 0 | nenhuma 21 | sem resposta 8 | proximo: conferir a chave | onde: app/docs/LEIS.md:138

```json
[
  {"i":1,"dia":"col829 2026-11-21","certa":"B","trab":453,"paga":0,"motivo":"06:57–16:01, pausa91. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":2,"dia":"col789 2026-12-18","certa":"B","trab":440,"paga":0,"motivo":"08:00–20:20, pausa60, cômputo10:00–18:20 pela janela diurna. app/docs/LEIS.md:117; app/docs/CORTES.md:916"},
  {"i":3,"dia":"col789 2026-12-07","certa":"nenhuma","trab":439,"paga":0,"motivo":"07:30–15:50, pausa60. Folga impõe atraso e antecipada zero. app/docs/LEIS.md:113"},
  {"i":4,"dia":"col288 2026-10-22","certa":"A","trab":351,"paga":0,"motivo":"17:08–23:03, pausa prevista anterior à entrada, cômputo até23:00, atraso limitado305. Atraso em A [nao verificado]. app/docs/LEIS.md:82,113,117"},
  {"i":5,"dia":"col297 2026-09-21","certa":"sem resposta","trab":null,"paga":null,"motivo":"Troca de vínculo na virada, marcas invertidas e período superior a16h. Pareamento indeterminado. app/docs/LEIS.md:155; app/docs/CORTES.md:1604"},
  {"i":6,"dia":"col968 2026-12-20","certa":"A","trab":662,"paga":0,"motivo":"06:58–19:00, pausa60. Duas pontas distantes, jornada única, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":7,"dia":"col407 2026-12-25","certa":"B","trab":504,"paga":0,"motivo":"Folga, 13:11–22:35, pausa60, pontualidade zero. Trabalhado informado por B [nao verificado]. app/docs/LEIS.md:80,113"},
  {"i":8,"dia":"col082 2026-10-14","certa":"B","trab":451,"paga":0,"motivo":"07:06–16:00, pausa83. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":9,"dia":"col638 2026-10-19","certa":"nenhuma","trab":450,"paga":0,"motivo":"06:56–22:14, cômputo11:00–20:00, pausa prevista90 pré-assinalada, flag falsa. app/docs/LEIS.md:79,82,117"},
  {"i":10,"dia":"col638 2026-10-01","certa":"B","trab":447,"paga":0,"motivo":"06:59–15:53, pausa87. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":11,"dia":"col634 2026-12-19","certa":"nenhuma","trab":360,"paga":0,"motivo":"20:05–03:05 seguinte, retorno faltante, pré-assinalação60, atraso limitado300. app/docs/LEIS.md:79,82,113,119"},
  {"i":12,"dia":"col082 2026-10-12","certa":"A","trab":473,"paga":0,"motivo":"06:58–15:51, pausa60, diferença inferior a10; ambas pontas distantes. app/docs/LEIS.md:80,118"},
  {"i":13,"dia":"col282 2026-12-26","certa":"nenhuma","trab":655,"paga":0,"motivo":"19:05–07:00 seguinte, última E no marco hf. Retorno faltante, pré-assinalação60. app/docs/LEIS.md:121; app/docs/CORTES.md:973"},
  {"i":14,"dia":"col820 2026-10-20","certa":"cadastro","trab":null,"paga":null,"motivo":"Vigências sobrepostas em outubro. Vínculo efetivo indeterminado. app/docs/LEIS.md:72"},
  {"i":15,"dia":"col087 2026-12-18","certa":"nenhuma","trab":450,"paga":0,"motivo":"Folga, 10:57–19:27, pausa60. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":16,"dia":"col949 2026-11-03","certa":"cadastro","trab":null,"paga":null,"motivo":"Vigências sobrepostas com escalas diurna e noturna incompatíveis. app/docs/LEIS.md:72"},
  {"i":17,"dia":"col468 2026-11-21","certa":"B","trab":418,"paga":0,"motivo":"08:57–18:00, pausa82. Última E fecha posicionalmente, cômputo09:00–17:20. app/docs/LEIS.md:117,158"},
  {"i":18,"dia":"col922 2026-12-23","certa":"nenhuma","trab":523,"paga":0,"motivo":"23:40–09:25 seguinte, pausa62. Cauda pertence ao dia23; atraso limitado a zero. app/docs/LEIS.md:80,113,119"},
  {"i":19,"dia":"col922 2026-10-25","certa":"sem resposta","trab":null,"paga":null,"motivo":"254 minutos fechados; retorno07:00 e marca23:10 coincidente com próxima jornada deixam fechamento incerto. app/docs/LEIS.md:119,122; app/docs/CORTES.md:1604"},
  {"i":20,"dia":"col735 2026-11-16","certa":"B","trab":380,"paga":0,"motivo":"09:44–17:04, retorno faltante, pré-assinalação60; atraso104, antecipada55. app/docs/LEIS.md:82,121"},
  {"i":21,"dia":"col474 2026-12-24","certa":"B","trab":509,"paga":0,"motivo":"19:31–05:00 seguinte, pausa60. Teto pontualidade zero, cauda pertence ao dia24. app/docs/LEIS.md:113,119"},
  {"i":22,"dia":"col926 2026-10-22","certa":"B","trab":307,"paga":0,"motivo":"08:01–18:06, pausa119, início computável11:00. Trabalho real486 zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":23,"dia":"col465 2026-09-21","certa":"A","trab":360,"paga":0,"motivo":"12:58–19:39, cômputo até19:30, sobreposição da pausa prevista31, atraso limitado290. app/docs/LEIS.md:82,113,117"},
  {"i":24,"dia":"col491 2026-10-17","certa":"B","trab":420,"paga":0,"motivo":"22:50–06:50 seguinte, pausa60. Entrada antecipada integra trabalhado; teto pontualidade zero. app/docs/CORTES.md:916; app/docs/LEIS.md:113"},
  {"i":25,"dia":"col297 2026-09-22","certa":"nenhuma","trab":539,"paga":0,"motivo":"23:28–09:28 seguinte, pausa61, última E fecha. Marcas01:56 e02:56 pertencem ao dia21. app/docs/LEIS.md:119,158"},
  {"i":26,"dia":"col446 2026-12-06","certa":"B","trab":441,"paga":0,"motivo":"Folga, 11:00–19:20, pausa60, pontualidade zero. Trabalhado informado por B [nao verificado]. app/docs/LEIS.md:80,113"},
  {"i":27,"dia":"col915 2026-10-11","certa":"nenhuma","trab":114,"paga":11,"motivo":"08:48–16:34, início computável14:40, pausa49, retorno17:22 aberto. Total pendente. app/docs/LEIS.md:80,122; app/docs/CORTES.md:916,970"},
  {"i":28,"dia":"col474 2026-12-25","certa":"A","trab":507,"paga":0,"motivo":"19:33–05:00 seguinte, pausa60. Madrugada pertence ao dia25; pontualidade zero pelo teto. app/docs/LEIS.md:113,119"},
  {"i":29,"dia":"col1105 2026-12-18","certa":"nenhuma","trab":null,"paga":null,"motivo":"05:59 pertence à jornada anterior; entrada17:57 aberta. Total trabalhado [nao verificado]. app/docs/LEIS.md:119,122"},
  {"i":30,"dia":"col670 2026-11-22","certa":"nenhuma","trab":420,"paga":0,"motivo":"12:38–20:02, cômputo até20:00, sobreposição da pausa prevista22; retorno faltante. app/docs/LEIS.md:79,82,117"},
  {"i":31,"dia":"col087 2026-09-27","certa":"B","trab":424,"paga":11,"motivo":"10:16–18:23, cômputo até18:20, pausa59. Teto líquido430 menos427 reais: atraso3. app/docs/LEIS.md:80,113; app/docs/CORTES.md:1122"},
  {"i":32,"dia":"col836 2026-11-06","certa":"nenhuma","trab":300,"paga":0,"motivo":"08:20–14:36, três pares, pausas13 e63, atraso20, antecipada144. app/docs/LEIS.md:113,154"},
  {"i":33,"dia":"col934 2026-10-16","certa":"B","trab":420,"paga":0,"motivo":"06:59–14:00, pausa59, retorno14:59 aberto. Próxima entrada após16h de vão. app/docs/CORTES.md:908,970"},
  {"i":34,"dia":"col255 2026-11-02","certa":"nenhuma","trab":633,"paga":0,"motivo":"18:27–06:00 seguinte, última E coincide com hf, pausa60 pré-assinalada. app/docs/LEIS.md:121; app/docs/CORTES.md:973"},
  {"i":35,"dia":"col618 2026-10-30","certa":"A","trab":297,"paga":0,"motivo":"07:03–17:00, pausa60, cômputo limitado a13:00 pela janela diurna. app/docs/LEIS.md:117; app/docs/CORTES.md:916"},
  {"i":36,"dia":"col219 2026-11-13","certa":"nenhuma","trab":473,"paga":0,"motivo":"19:07–07:04 seguinte, pausas132 e111; três pares, atraso8. As seis marcas pertencem ao dia13. app/docs/LEIS.md:119,121,154"},
  {"i":37,"dia":"col152 2026-12-27","certa":"nenhuma","trab":481,"paga":0,"motivo":"Folga, 07:26–16:25, pausa59, pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":38,"dia":"col087 2026-10-28","certa":"A","trab":371,"paga":11,"motivo":"12:48–21:10, início computável14:00, pausa59. Real443 supera previsto líquido430; antecipada zero. app/docs/LEIS.md:80,117; app/docs/CORTES.md:1122"},
  {"i":39,"dia":"col516 2026-11-23","certa":"A","trab":651,"paga":0,"motivo":"19:14–07:05 seguinte, retorno faltante, pré-assinalação60. Atraso limitado9. app/docs/LEIS.md:79,82,113,119"},
  {"i":40,"dia":"col986 2026-12-18","certa":"nenhuma","trab":420,"paga":0,"motivo":"13:59–23:00, cômputo até22:00, pausa60 pré-assinalada; atraso limitado180. app/docs/LEIS.md:79,82,113,117"},
  {"i":41,"dia":"col988 2026-11-24","certa":"B","trab":548,"paga":0,"motivo":"08:50–18:54, pausa57. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":42,"dia":"col407 2026-12-26","certa":"B","trab":500,"paga":0,"motivo":"13:16–22:36, pausa61. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":43,"dia":"col599 2026-10-04","certa":"A","trab":661,"paga":0,"motivo":"11:28–23:30, pausa61. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":44,"dia":"col899 2026-09-26","certa":"cadastro","trab":null,"paga":null,"motivo":"Vínculos 6x1 e 12x36 sobrepostos, intervalos distintos. app/docs/LEIS.md:72"},
  {"i":45,"dia":"col788 2026-09-24","certa":"sem resposta","trab":null,"paga":null,"motivo":"Entradas consecutivas, marcas órfãs e possível par de17h01. Papéis e fechamento indeterminados. app/docs/LEIS.md:121,122; app/docs/CORTES.md:1604"},
  {"i":46,"dia":"col866 2026-09-29","certa":"nenhuma","trab":660,"paga":0,"motivo":"05:54–21:58, cômputo06:00–18:00, pausa60 pré-assinalada por duração. HE recusada. app/docs/LEIS.md:117; app/docs/CORTES.md:973"},
  {"i":47,"dia":"col898 2026-11-30","certa":"A","trab":298,"paga":0,"motivo":"18:33–00:31 seguinte, retorno faltante, pré-assinalação60, atraso limitado362. app/docs/LEIS.md:79,82,113,119"},
  {"i":48,"dia":"col995 2026-12-27","certa":"sem resposta","trab":60,"paga":null,"motivo":"15:09–16:09, parte fechada60. Última marca junto ao intervalo, saída definitiva incerta. app/docs/LEIS.md:122; app/docs/CORTES.md:675"},
  {"i":49,"dia":"col865 2026-12-27","certa":"nenhuma","trab":498,"paga":0,"motivo":"Folga, 13:30–22:47, pausa59. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":50,"dia":"col376 2026-12-16","certa":"nenhuma","trab":258,"paga":0,"motivo":"Entrada faltante, pausa72, bloco fechado13:09–17:27. Atraso efetivo [nao verificado]; ambas atribuem atraso. app/docs/LEIS.md:652"},
  {"i":51,"dia":"col751 2026-09-21","certa":"A","trab":485,"paga":0,"motivo":"07:58–17:01, pausa58, intermitente sem marcos. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":52,"dia":"col988 2026-11-09","certa":"B","trab":536,"paga":0,"motivo":"08:40–18:40, pausa64, ambas pontas distantes, HE autorizada. app/docs/LEIS.md:118; app/docs/CORTES.md:916"},
  {"i":53,"dia":"col118 2026-12-09","certa":"nenhuma","trab":226,"paga":0,"motivo":"Entrada faltante, pausa160, bloco fechado14:40–18:27. Atraso efetivo [nao verificado]; ambas atribuem atraso. app/docs/LEIS.md:652"},
  {"i":54,"dia":"col991 2026-12-23","certa":"B","trab":300,"paga":0,"motivo":"08:36–18:00, início computável12:00, pausa60; trabalho real zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":55,"dia":"col988 2026-10-15","certa":"sem resposta","trab":null,"paga":null,"motivo":"03:00, duas saídas11:09 e12:00; papéis de pausa e fechamento incertos. app/docs/LEIS.md:121,122"},
  {"i":56,"dia":"col087 2026-12-26","certa":"nenhuma","trab":348,"paga":12,"motivo":"10:57–20:46, início computável14:00, pausa58 devida70. Déficit indenizável12. app/docs/LEIS.md:80; app/docs/CORTES.md:916"},
  {"i":57,"dia":"col947 2026-12-05","certa":"B","trab":602,"paga":0,"motivo":"08:00–19:01, retorno faltante, pausa60 pré-assinalada, antecipada58. app/docs/LEIS.md:79,82,121"},
  {"i":58,"dia":"col787 2026-12-15","certa":"B","trab":466,"paga":0,"motivo":"07:43–16:45, início computável08:00, retorno faltante, pausa60 pré-assinalada, antecipada limitada58. app/docs/LEIS.md:82,113,117"},
  {"i":59,"dia":"col288 2026-12-23","certa":"B","trab":337,"paga":0,"motivo":"17:23–23:02, cômputo até23:00, pausa prevista anterior à entrada, atraso limitado321. app/docs/LEIS.md:82,113,117"},
  {"i":60,"dia":"col992 2026-12-22","certa":"A","trab":505,"paga":0,"motivo":"19:36–05:00 seguinte, pausa60, antecipada limitada a zero. app/docs/LEIS.md:113,119; app/docs/CORTES.md:916"},
  {"i":61,"dia":"col1102 2026-12-26","certa":"A","trab":665,"paga":0,"motivo":"18:52–06:55 seguinte, pausa58; duração cadastrada0 diverge dos marcos60, ambas pontas distantes. app/docs/LEIS.md:80,118,119"},
  {"i":62,"dia":"col926 2026-12-23","certa":"A","trab":303,"paga":0,"motivo":"07:59–17:03, início computável11:00, pausa61. Trabalho real484 zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":63,"dia":"col355 2026-10-25","certa":"A","trab":352,"paga":0,"motivo":"15:00–20:52, pausa prevista anterior à entrada. Atraso limitado308, rubrica em A [nao verificado]. app/docs/LEIS.md:82,113,121"},
  {"i":64,"dia":"col868 2026-10-19","certa":"nenhuma","trab":395,"paga":0,"motivo":"Primeiro par19:11–01:45 pertence ao dia19; segundo02:52–06:55 ao dia20 pela troca de vínculo. app/docs/LEIS.md:119,155"},
  {"i":65,"dia":"col865 2026-11-21","certa":"A","trab":419,"paga":0,"motivo":"14:49–22:49, pausa60, HE autorizada; antecipada11 limitada a1 pelo teto líquido. app/docs/LEIS.md:113; app/docs/CORTES.md:1122"},
  {"i":66,"dia":"col996 2026-10-23","certa":"B","trab":440,"paga":0,"motivo":"06:55–15:55, cômputo07:00–15:50, retorno faltante, pausa90 pré-assinalada. app/docs/LEIS.md:79,82,117"},
  {"i":67,"dia":"col975 2026-11-01","certa":"A","trab":644,"paga":0,"motivo":"06:14–18:01, pausa63, intermitente sem marcos. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":68,"dia":"col922 2026-12-25","certa":"B","trab":912,"paga":0,"motivo":"06:42–23:36, pausa103, duas pontas distantes. Jornada longa gera aviso. app/docs/LEIS.md:118; app/docs/CORTES.md:911"}
]
```

**Causas agrupadas**

- **Pausa efetivamente gozada tratada como suprimida:** 1, 6, 8, 10, 12, 17, 18, 27, 32, 38, 41, 42, 56, 68. Complemento cadastrado com tolerância de 10 minutos. `app/docs/LEIS.md:80` e `app/docs/CORTES.md:2208`.
- **Pausa pré-assinalada e retorno faltante:** 9, 11, 13, 20, 23, 30, 34, 39, 40, 46, 47, 57, 58, 66. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82` e `app/docs/CORTES.md:973`.
- **Entrada antecipada e saída prorrogada:** 2, 4, 17, 22, 24, 25, 27, 31, 35, 38, 46, 54, 56, 59, 60, 62, 66. O corte escrito restringe a emenda aos turnos que cruzam a meia-noite, no 12x36 e Comercial. `app/docs/LEIS.md:117` e `app/docs/CORTES.md:916`.
- **Horário cadastrado distante da jornada real:** 1, 6, 8, 10, 12, 41, 42, 43, 52, 61, 68. Afastamento das duas pontas superior a três horas. `app/docs/LEIS.md:118`.
- **Madrugada atribuída ao dia errado:** 18, 21, 25, 28, 29, 34, 36, 39, 47, 64. A L-085 inclui expressamente a entrada que escorrega para depois da meia-noite. A troca de vínculo tem a exceção da L-132. `app/docs/LEIS.md:119` e `app/docs/LEIS.md:155`.
- **Tipo gravado e saída posicional:** 4, 13, 17, 20, 23, 25, 34, 57, 58, 59, 63, 66. `app/docs/LEIS.md:121` e `app/docs/LEIS.md:158`.
- **Pontualidade indevida em folga ou superior ao déficit real:** 3, 7, 15, 26, 31, 37, 38, 49, 65. `app/docs/LEIS.md:113` e `app/docs/CORTES.md:1122`.
- **Entrada faltante:** 50 e 53. Os minutos apresentados correspondem ao bloco comprovadamente fechado. `app/docs/LEIS.md:652`.
- **Cadastro conflitante:** 14, 16 e 44. Incluídos nos oito casos sem resposta do resumo. `app/docs/LEIS.md:72`.
- **Pareamento ou fechamento indeterminado:** 5, 19, 45, 48 e 55. `app/docs/LEIS.md:122` e `app/docs/CORTES.md:675`.
- **Limites da comparação:** campos omitidos por A ou B, composição de HE, regime do noturno e trilha cadastral da indenização permanecem [nao verificado]. Os vereditos favoráveis consideram os campos efetivamente apresentados.

## 28/12 04:22 · sessao b734fbacad1d · - · - · origem=Ronald (tmux)

| Dia | Certa | Trab | Paga | Motivo |
|---|---|---:|---:|---|
| 47 | A | 174 | 0 | Par 19:06–23:28, limite diurno 22:00. L097, CORTES.md:916. Pertencimento de 00:43 incerto. |
| 48 | sem resposta | null | null | Dois pares fechados, pausa114, extensão superior ao teto padrão; cadastro empresarial omitido. CORTES.md:871. |
| 49 | B | 500 | 0 | Entrada efetiva10:00, retorno14:00, saída19:20, intervalo preassinalado60. LEIS.md:82,117,121. |
| 50 | nenhuma | 673 | 0 | Bruto733, pausa por duração ausente descontada sem indenização. CORTES.md:916,973. |
| 51 | nenhuma | 435 | 0 | 07:00 pertence à véspera. Jornada22:13–07:00, pausa92. LEIS.md:119,158. |
| 52 | B | 427 | 0 | 19:26–05:01, pausa148. LEIS.md:80, CORTES.md:916. |
| 53 | B | 483 | 0 | 19:57–05:00, pausa60. CORTES.md:916, LEIS.md:80. |
| 54 | A | 403 | 0 | Pausa59, antecipação inexistente, atraso limitado a1 pelo trabalhado real419. CORTES.md:916,1122. |
| 55 | A | 1001 | 27 | Folga, pausa33, 23:52 aberta. LEIS.md:80,113. |
| 56 | A | 511 | 0 | 08:52–18:31, pausa68, vínculo inativo sem fim excluído. CORTES.md:916, LEIS.md:80. |
| 57 | B | 300 | 0 | 12:50–19:00, retorno faltante, preassinalação70. LEIS.md:82,83,117. |
| 58 | A | null | null | 27/08 só saída órfã; pares de28 pertencem ao novo vínculo. LEIS.md:155. |
| 59 | nenhuma | 214 | 0 | 10:00–13:33 efetivo, pausa139, retorno15:52 aberto. LEIS.md:80,117. |
| 60 | nenhuma | 296 | 0 | Entrada faltante, retorno12:04–17:00 efetivo, pausa63. LEIS.md:80,117,121. |
| 61 | A | null | null | Folga27 sem marco, entrada21:00 aberta; madrugada28 sem herança. CORTES.md:562. |
| 62 | sem resposta | null | null | Extensão superior ao teto padrão, duas saídas, retorno faltante. CORTES.md:871. |
| 63 | A | 399 | 0 | 23:22–07:01, retorno04:00, pausa preassinalada60, atraso limitado21. LEIS.md:82,113,121. |
| 64 | nenhuma | 376 | 0 | Retorno13:26–19:42, entrada faltante, papel de14:26 incerto. LEIS.md:79,121. |
| 65 | sem resposta | null | null | Par hipotético1447 minutos excede teto padrão; cadastro empresarial omitido. CORTES.md:871. |
| 66 | B | 672 | 0 | 06:04 pertence à véspera; 17:54–06:03, pausa57. LEIS.md:80,119; CORTES.md:916. |
| 67 | nenhuma | 371 | 0 | 15:39–22:48, pausa58, última E é saída posicional. LEIS.md:118,158. |
| 68 | nenhuma | 513 | 0 | 19:24–04:58 bruto573, pausa fixa ausente descontada60. LEIS.md:82; CORTES.md:916. |

## 28/12 04:21 · sessao 92653de0114e · - · - · origem=Ronald (tmux)

Dias 24–46, pela leitura das marcações e leis:

| Dia | Certa | Trab. | Paga | Motivo |
|---|---|---:|---:|---|
| 24 | B | 373 | 12 | Pausa 58, entrada efetiva 14h, teto sobre realizado bruto. LEIS:80,113,117; CORTES:1122. |
| 25 | nenhuma | 625 | 0 | Folga, 12:20–23:55, pausa 69, pontualidade zero. LEIS:80,113. |
| 26 | sem resposta | null | null | Saída isolada, quatro entradas consecutivas e possível par excessivamente longo no dia seguinte. LEIS:121,158; CORTES:871. |
| 27 | sem resposta | null | null | Blocos 05:29–06:25 e 07:04–22:58 excedem teto de jornada, pausa 39. CORTES:871. |
| 28 | A | 447 | 0 | 06:56–15:50, pausa 88, ambas pontas distantes. LEIS:80,118. |
| 29 | B | 662 | 0 | 18:59–07:01, pausa 61, antecipação noturna integra trabalhado. CORTES:916. |
| 30 | B | 403 | 0 | 09:24–17:07, pausa 60, atraso 25, saída antecipada 233. LEIS:82,158. |
| 31 | nenhuma | 275 | 0 | 00:22–05:57 pertence ao dia 9, pausa incompleta pré-assinalada 60. LEIS:79,82,119; CORTES:562. |
| 32 | A | 839 | 0 | Troca de vínculo atribui pares 00:00–08:00 ao dia 28, segunda jornada 22:00–06:00. LEIS:155; CORTES:562,871. |
| 33 | A | 660 | 0 | 17:54–06:04, pausa 70, antecipação noturna integra trabalhado. CORTES:916. |
| 34 | B | 411 | 0 | 10:23–18:16, pausa 61, atraso limitado a 19 pelo teto líquido. LEIS:113; CORTES:754,1122. |
| 35 | nenhuma | 662 | 0 | 18:31–06:33, pausa 02:00–03:00 reconhecida independentemente dos tipos invertidos. LEIS:80,121. |
| 36 | sem resposta | null | null | Duas marcas disputam os papéis do intervalo, entrada efetiva indeterminada. LEIS:121,158. |
| 37 | cadastro | null | null | Vigências sobrepostas. LEIS:72. |
| 38 | nenhuma | 455 | 13 | 10:56–19:27, pausa 57, feriado nacional; calendário efetivo [nao verificado]. LEIS:80,117; app/core/views_config.py:126. |
| 39 | nenhuma | 423 | 0 | 23:46–07:50, pausa incompleta pré-assinalada 60, antecipação noturna preservada. LEIS:79,82; CORTES:916. |
| 40 | nenhuma | 907 | 0 | 12:56–05:03, pausa não batida pré-assinalada 60. LEIS:79,82; CORTES:916. |
| 41 | nenhuma | 265 | 13 | 10:55–19:22, pausa 57, entrada diurna recortada às 14h. LEIS:80,117,118. |
| 42 | B | 398 | 0 | 23:11–06:49, pausa incompleta pré-assinalada 60, atraso 11, saída antes 11. LEIS:79,82,121. |
| 43 | sem resposta | null | null | Sucessão de blocos e tipos invertidos extrapola limite da jornada. CORTES:871. |
| 44 | cadastro | null | null | Vigências abertas coincidentes. LEIS:72. Isoladamente, 618 trabalhados e pausa54, indenização zero. LEIS:80. |
| 45 | nenhuma | 658 | 0 | 06:37–18:35, pausa cadastrada 60, marca retratada excluída. LEIS:76,79,82; CORTES:891. |
| 46 | A | 504 | 0 | 13:36–23:00, pausa 60, escala atravessa meia-noite. CORTES:916. |

Ressalvas: no dia 27, a pausa de 39 implicaria indenização de 21 minutos se reconhecida na mesma jornada (LEIS:80). No dia 38, no cenário sem feriado efetivo, o trabalhado seria 271 (LEIS:117). No dia 32, as duas jornadas têm pausas efetivas de aproximadamente 60 minutos cada (LEIS:80; CORTES:871).

## 28/12 04:21 · sessao da2f5b54a7d6 · - · - · origem=Ronald (tmux)

Dias 1–23 conferidos, com resultados e referências enviados para consolidação.

Correção relevante do dia 17: nenhuma. Trabalhado 662 minutos e pausa paga zero, conforme app/docs/CORTES.md:973 e :916.

Dias 5, 15 e 18 apresentam ambiguidades de enquadramento. Dia 2 exige verificar a saída antecipada de aproximadamente 10 minutos, conforme app/docs/LEIS.md:113.

## 28/12 04:21 · sessao 3a2b562a777d · - · - · origem=Ronald (tmux)

| Dia | Certa | Trab. | Paga | Motivo |
|---:|---|---:|---:|---|
| 24 | B | 420 | 0 | 22:50–06:50, pausa 60. Entrada antecipada conta, teto da pontualidade zero. CORTES.md:916, LEIS.md:113 |
| 25 | nenhuma | 539 | 0 | 23:28–09:28, pausa 61. Madrugada anterior pertence ao dia 21; última E fecha pela posição. LEIS.md:119,158 |
| 26 | B | 441 | 0 | Folga, 11:00–19:20, pausa 60, pontualidade zero. Trabalhado omitido em ambas [nao verificado]. LEIS.md:113,117 |
| 27 | nenhuma | 114 | 11 | 14:40–16:34, pausa 49, retorno 17:22 aberto. Antecipação em turno diurno obedece L-097. CORTES.md:916,970; LEIS.md:80 |
| 28 | A | 507 | 0 | 19:33–05:00, pausa 60. Madrugada pertence ao plantão do dia 25. LEIS.md:119 |
| 29 | nenhuma | null | null | 17:57 aberto; 05:59 pertence ao plantão anterior. Total [nao verificado]. LEIS.md:119,122 |
| 30 | nenhuma | 382 | 0 | 12:38–20:00, pausa incompleta pré-assinalada 60, antecipação inexistente. LEIS.md:79,82,117 |
| 31 | B | 424 | 11 | 10:16–18:20, pausa 59. Teto líquido 430 menos 427 reais, atraso 3. CORTES.md:1122, LEIS.md:80,113 |
| 32 | nenhuma | 300 | 0 | 08:20–14:36, pausas 13 e 63, atraso 20, antecipada 144. LEIS.md:80,113,154 |
| 33 | B | 420 | 0 | 06:59–14:00, pausa 59, retorno 14:59 aberto. Próxima entrada após 16 horas. CORTES.md:908,970 |
| 34 | nenhuma | 633 | 0 | 18:27–06:00, última marca coincide com HF, pausa pré-assinalada 60. LEIS.md:121, CORTES.md:973 |
| 35 | A | 297 | 0 | 07:03–13:00, pausa 60. Bloco posterior ao marco sem autorização, turno diurno. LEIS.md:117, CORTES.md:916 |
| 36 | nenhuma | 473 | 0 | 19:07–07:04, pausas 132 e 111, três pares. B omite duas marcas da madrugada. LEIS.md:119,121 |
| 37 | nenhuma | 481 | 0 | Folga, 07:26–16:25, pausa 59. Pontualidade zero. LEIS.md:113 |
| 38 | A | 371 | 11 | 14:00–21:10, pausa 59. Trabalho real 443 excede previsto líquido 430. CORTES.md:1122, LEIS.md:80 |
| 39 | A | 651 | 0 | 19:14–07:05, pausa incompleta pré-assinalada 60, atraso limitado a 9. LEIS.md:79,113,119 |
| 40 | nenhuma | 420 | 0 | 13:59–22:00, pausa incompleta pré-assinalada 60. Turno diurno, HE pendente. LEIS.md:79,117; CORTES.md:916 |
| 41 | B | 548 | 0 | 08:50–18:54, pausa 57, ambas pontas longe, pontualidade zero. LEIS.md:80,118 |
| 42 | B | 500 | 0 | 13:16–22:36, pausa 61, ambas pontas longe, pontualidade zero. LEIS.md:80,118 |
| 43 | A | 661 | 0 | 11:28–23:30, pausa 61, turno noturno deslocado, pontualidade zero. LEIS.md:80,118 |
| 44 | cadastro | null | null | Vínculos 6x1 e 12x36 sobrepostos com intervalos distintos. LEIS.md:71,72 |
| 45 | sem resposta | null | null | Entradas consecutivas e turnos abertos impedem determinar pares; jornada de 17 horas suspeita. CORTES.md:1604 |
| 46 | nenhuma | 660 | 0 | 06:00–18:00, pausa por duração pré-assinalada 60, HE recusada no turno diurno. CORTES.md:916,973 |

Caminhos das fontes: `app/docs/LEIS.md` e `app/docs/CORTES.md`. O corte de 17/12 restringe a antecipação computada aos turnos que cruzam a meia-noite (`app/docs/CORTES.md:916`). A regra de unir pares foi emendada, convertendo o teto previsto + 4h em aviso (`app/docs/CORTES.md:911`). O noturno legal depende de cadastro da empresa e convenção, ausentes nos anexos (`app/docs/LEIS.md:84–86`).

## 28/12 04:21 · sessao 26578ae8e496 · - · - · origem=Ronald (tmux)

47 A · 298/0 · 18:33–00:31, retorno faltante, pausa pré-assinalada60; atraso362 pelo teto. LEIS.md:79,82,113.

48 sem resposta · 60/null · 15:09–16:09; última marca junto à pausa, saída definitiva depende de resposta. CORTES.md:675.

49 nenhuma · 498/0 · 13:30–22:47, pausa59; folga sem desconto de pontualidade. LEIS.md:80,113.

50 B · 258/0 · Entrada faltante; pausa72, bloco comprovado 13:09–17:27; atraso [nao verificado]. LEIS.md:652.

51 A · 485/0 · 07:58–17:01, pausa58, intermitente. LEIS.md:80,113.

52 B · 536/0 · 08:40–18:40, pausa64, horário cadastrado distante nas duas pontas, HE autorizada. LEIS.md:118; CORTES.md:916.

53 A · 226/0 · Entrada faltante, pausa160, bloco 14:40–18:27; atraso [nao verificado]. LEIS.md:652.

54 B · 300/0 · 08:36–18:00, início computável12:00, pausa60. LEIS.md:117; CORTES.md:916.

55 sem resposta · 249/0 · 03:00–11:09, início computável07:00; papéis das duas saídas incertos, pausa possível51. LEIS.md:121,122.

56 nenhuma · 348/12 · 10:57–20:46, início computável14:00; pausa58 devida70, déficit12 indenizável. LEIS.md:80; CORTES.md:916.

57 B · 602/0 · 08:00–19:01; última marca junto à saída, retorno faltante, pausa pré-assinalada60. LEIS.md:79,82,121.

58 B · 466/0 · 07:43–16:45, início computável08:00, retorno faltante, pausa pré-assinalada60; teto real limita antecipação. LEIS.md:82,113,117.

59 B · 337/0 · 17:23–23:02, término computável23:00, pausa prevista anterior à entrada; atraso limitado321. LEIS.md:113,117; CORTES.md:916.

60 A · 505/0 · 19:36–05:00, pausa60, antecipação absorvida pelo teto; jornada do início. LEIS.md:113,119; CORTES.md:916.

61 A · 665/0 · 18:52–06:55, pausa58; cadastro duração0 diverge dos marcos60, sem déficit indenizável. LEIS.md:80,119; CORTES.md:916.

62 A · 303/0 · 07:59–17:03, início computável11:00, pausa61. LEIS.md:117; CORTES.md:916.

63 A · 352/0 · 15:00–20:52, pausa prevista anterior à entrada; marca intermediária não define saída final. LEIS.md:82,121.

64 nenhuma · 395/0 · Primeiro par 19:11–01:45 pertence19; segundo 02:52–06:55 pertence20 pela troca de vínculo. LEIS.md:119,155.

65 A · 419/0 · 14:49–22:49, pausa60, HE autorizada; antecipação11 limitada a1. LEIS.md:113; CORTES.md:1122.

66 B · 440/0 · 06:55–15:55; computável07:00–15:50, retorno faltante, pausa pré-assinalada90. LEIS.md:79,82,117; CORTES.md:916.

67 A · 644/0 · 06:14–18:01, pausa63, intermitente sem marcos. LEIS.md:80,113.

68 B nos campos decididos · 912/0 · Pares06:42–07:40 e09:23–23:36; vão103, união excede teto sem ponta ancorada. LEIS.md:79; CORTES.md:871.

As contas 50 e 53 acertam o bloco comprovado, mas lançam atraso sem entrada conhecida. Se o atraso declarado for critério eliminatório, ambos os dias ficam “nenhuma”. LEIS.md:652.

## 28/12 04:21 · sessao 86fe31a3e4a1 · - · - · origem=Ronald (tmux)

Leitura 1–23 enviada ao agente principal, com as contas pelas marcações, os casos de cadastro conflitante e as ambiguidades de pareamento.

A emenda da entrada tem alcance expressamente restrito aos turnos que cruzam a meia-noite. Para os demais, considerei a L-097 e a exceção da L-084. [app/docs/CORTES.md:916] [app/docs/LEIS.md:117–118]

## 28/12 04:19 · sessao fc9703c12408 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | defeitos 30, provas sem defeito 1 | proximo: plantar na pista | onde: app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:77

```json
[
  {
    "n": "k01_perde_prioridade_financeira",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        evs = list(pendentes.filter(criado_em__lte=agora).exclude(pk__in=lidos).order_by(\n            Case(When(pedido_recalculo__isnull=False, recalculado_em__isnull=True, then=0), default=1),\n            'criado_em', 'pk')[:limite])",
    "novo": "        evs = list(pendentes.filter(criado_em__lte=agora).exclude(pk__in=lidos).order_by('criado_em', 'pk')[:limite])",
    "alvo": "test_prioridade_global_e_ordinarios_avancam",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k02_corte_congelado",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    while True:\n        pendentes = eventos_pendentes()\n        agora = timezone.now()",
    "novo": "    agora = timezone.now()\n    while True:\n        pendentes = eventos_pendentes()",
    "alvo": "test_RED_evento_pos_encerramento_com_consumidor_iniciado_antes",
    "modulo": "ponto.tests.test_ponta_pequena_prazo_evento"
  },
  {
    "n": "k03_rele_evento_falho",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        evs = list(pendentes.filter(criado_em__lte=agora).exclude(pk__in=lidos).order_by(",
    "novo": "        evs = list(pendentes.filter(criado_em__lte=agora).order_by(",
    "alvo": "test_tentativas_uma_por_execucao_e_morto_identificavel",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k04_conta_com_batidas_antigas",
    "arquivo": "app/ponto/services/fechamento.py",
    "velho": "        batidas = list(_bap(colab, inicio_busca, fim_busca))",
    "novo": "        batidas = list(_bap(colab, inicio_busca, fim_busca))\n        if pedido_regen is not None:\n            batidas = [b for b in batidas if b.timestamp <= pedido_regen.criado_em]",
    "alvo": "test_duas_batidas_regra_240_minutos",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k05_reintroduz_retratada",
    "arquivo": "app/ponto/services/fechamento.py",
    "velho": "        batidas = list(_bap(colab, inicio_busca, fim_busca))",
    "novo": "        if pedido_regen is not None:\n            from ponto.models import Batida\n            Batida.objects.filter(colaborador=colab, retratada_em__isnull=False).update(retratada_em=None, aprovada=True)\n        batidas = list(_bap(colab, inicio_busca, fim_busca))",
    "alvo": "test_retratada_antes_da_conta",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k06_dia_civil_da_batida",
    "arquivo": "app/ponto/portas/celula.py",
    "velho": "        por_competencia = {}\n        for dia in sorted(dias):\n            por_competencia.setdefault(competencia_do_fato(colaborador, dia), []).append(dia)",
    "novo": "        por_competencia = {}\n        for dia in [timezone.localdate(batida.timestamp)]:\n            por_competencia.setdefault(competencia_do_fato(colaborador, dia), []).append(dia)",
    "alvo": "test_noite_dias_do_pedido_competencia_e_nao_data_civil",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k07_competencia_original",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        for mes, ano in sorted({competencia_do_fato(colab, dia) for dia in dias}):",
    "novo": "        competencias = [(pedido['mes'], pedido['ano'])] if pedido.get('tipo') == 'batida' else sorted({competencia_do_fato(colab, dia) for dia in dias})\n        for mes, ano in competencias:",
    "alvo": "test_corte_atual_desdobra_competencia_original",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k08_pula_toda_entregue",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        for mes, ano in sorted({competencia_do_fato(colab, dia) for dia in dias}):\n            lavrados, vetos = recalcular_fechamento_mes(",
    "novo": "        from folha.export import competencia_entregue\n        for mes, ano in sorted({competencia_do_fato(colab, dia) for dia in dias}):\n            if competencia_entregue(colab.empresa_id, mes, ano):\n                continue\n            lavrados, vetos = recalcular_fechamento_mes(",
    "alvo": "test_guarda_definitiva_e_entregue_fora_da_guarda",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k09_recusa_diaria_impede_baixa",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "            lavrados, vetos = recalcular_fechamento_mes(\n                mes, ano, colaborador_ids=[colab.pk], propagar_falha=True, retornar_barrados=True, pedido_regen=evento)\n            veto = vetos.get(colab.pk)\n            if not lavrados and veto != 'competencia_entregue':",
    "novo": "            completas = {}\n            lavrados, vetos = recalcular_fechamento_mes(\n                mes, ano, colaborador_ids=[colab.pk], propagar_falha=True, retornar_barrados=True, pedido_regen=evento,\n                lavras_completas=completas)\n            veto = vetos.get(colab.pk)\n            if not completas and veto != 'competencia_entregue':",
    "alvo": "test_sem_dia_da_jornada_preserva_lavra_e_baixa",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k10_baixa_conta_falha",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "            lavrados, vetos = recalcular_fechamento_mes(\n                mes, ano, colaborador_ids=[colab.pk], propagar_falha=True, retornar_barrados=True, pedido_regen=evento)\n            veto = vetos.get(colab.pk)\n            if not lavrados and veto != 'competencia_entregue':",
    "novo": "            lavrados, vetos = recalcular_fechamento_mes(\n                mes, ano, colaborador_ids=[colab.pk], propagar_falha=False, retornar_barrados=True, pedido_regen=evento)\n            veto = vetos.get(colab.pk)\n            if pedido.get('tipo') != 'batida' and not lavrados and veto != 'competencia_entregue':",
    "alvo": "test_falha_tecnica_e_veto_transitorio",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k11_desliga_recuperacao",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        recuperacoes = obrigacoes_sem_pedido_recalculo(agora, recuperacoes_lidas, limite, MAX_TENTATIVAS_EVENTO)",
    "novo": "        recuperacoes = []",
    "alvo": "test_recupera_falha_dupla_tripla_e_exclusao_mesmo_off",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k12_perde_quitacao_duravel",
    "arquivo": "app/ponto/portas/celula.py",
    "velho": "                quitar_recalculo_batida(pedido['batida_id'], dias)",
    "novo": "                pass",
    "alvo": "test_quitacao_sobrevive_retencao",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k13_financeiro_nos_leitores",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "            if not so_financeiro:\n                por_colab.setdefault(e.colaborador_id, []).append(e)",
    "novo": "            if True:\n                por_colab.setdefault(e.colaborador_id, []).append(e)",
    "alvo": "test_representante_e_igualdade_off_on",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k14_pedido_antes_da_empresa",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "def _consumir_recalculo_da_regen(evento_id, agora):\n    \"\"\"Descobre o dono sem trava; Empresa e C antecedem a trava do pedido.\"\"\"\n    from datetime import date\n\n    from ponto.portas.celula import baixar_pedido_recalculo\n    from ponto.services.fechamento import (_colaborador_do_evento_travado, competencia_do_fato,\n                                          recalcular_fechamento_mes)\n\n    dono = eventos_pendentes().filter(pk=evento_id, pedido_recalculo__isnull=False, recalculado_em__isnull=True).first()",
    "novo": "@transaction.atomic\ndef _consumir_recalculo_da_regen(evento_id, agora):\n    \"\"\"Descobre o dono sem trava; Empresa e C antecedem a trava do pedido.\"\"\"\n    from datetime import date\n\n    from ponto.portas.celula import baixar_pedido_recalculo\n    from ponto.services.fechamento import (_colaborador_do_evento_travado, competencia_do_fato,\n                                          recalcular_fechamento_mes)\n\n    dono = eventos_pendentes().select_for_update().filter(pk=evento_id, pedido_recalculo__isnull=False, recalculado_em__isnull=True).first()",
    "alvo": "test_empresa_antes_do_pedido",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k15_suprime_segundo_pedido",
    "arquivo": "app/ponto/portas/celula.py",
    "velho": "            emitir_evento_celula(cel, pedido_recalculo={\n                'tipo': 'batida', 'batida_id': batida.pk, 'colaborador_id': colaborador.pk,",
    "novo": "            from escala.models import EventoCelula\n            if EventoCelula.objects.filter(celula_id=cel.pk, processado_em__isnull=True, pedido_recalculo__isnull=False).exists():\n                continue\n            emitir_evento_celula(cel, pedido_recalculo={\n                'tipo': 'batida', 'batida_id': batida.pk, 'colaborador_id': colaborador.pk,",
    "alvo": "test_segunda_batida_durante_a_conta",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k16_dedup_antes_da_trava",
    "arquivo": "app/ponto/registro_batida.py",
    "velho": "    if origem == 'app' and batida_recalculo_na_fila(colaborador.empresa_id):\n        from ponto.services.fechamento import _colaborador_do_evento_travado\n        with _colaborador_do_evento_travado(colaborador.pk) as atual:\n            if batida_recalculo_na_fila(atual.empresa_id):\n                return _registrar_batida(atual, timestamp, tipo, origem, fila=True, **opcoes)\n        colaborador = atual",
    "novo": "    if origem == 'app' and batida_recalculo_na_fila(colaborador.empresa_id):\n        from ponto.models import Batida\n        from ponto.services.fechamento import _colaborador_do_evento_travado\n        g = _dt.timedelta(seconds=60)\n        mesma = Batida.objects.filter(colaborador=colaborador, retratada_em__isnull=True,\n                                      timestamp__gte=timestamp - g, timestamp__lte=timestamp + g,\n                                      tipo=tipo).first()\n        mesma_chave = Batida.objects.filter(colaborador=colaborador, timestamp=timestamp).first()\n        with _colaborador_do_evento_travado(colaborador.pk) as atual:\n            if batida_recalculo_na_fila(atual.empresa_id):\n                if mesma is not None:\n                    return mesma, None\n                if mesma_chave is not None:\n                    return mesma_chave, None\n                if fato_de_chao is None:\n                    fato_de_chao = not autoridade_humana\n                if not fato_de_chao:\n                    from ponto.janelas import competencia_fechada\n                    if dia_da_guarda is ...:\n                        dia_da_guarda = data_turno\n                        if dia_da_guarda is None:\n                            from ponto.turnos import dia_do_turno_da_batida\n                            dia_da_guarda = dia_do_turno_da_batida(atual, tentativa=(timestamp, tipo))\n                    msg = competencia_fechada(atual, timestamp, data_turno=dia_da_guarda)\n                    if msg:\n                        return None, msg + f' (batida {timestamp.isoformat()})'\n                conflito = None\n                g_op, colidem = colisoes_tipo_oposto(atual, timestamp, tipo, com_batidas=True)\n                if colidem:\n                    conflito = (f'colisao tipo-oposto <{int(g_op.total_seconds())}s em {timestamp.isoformat()} '\n                                f'(origem={origem}) -- requer revisao')\n                    if not autoridade_humana:\n                        return None, ColisaoTipoOposto(conflito, g_op, colidem)\n                campos = _sanitiza_geo(campos)\n                campos['tipo_registro'] = 'FILA'\n                with _batida_que_agenda_mensal(atual, timestamp) as dias_lavrados:\n                    batida = Batida.objects.create(colaborador=atual, timestamp=timestamp, tipo=tipo, origem=origem, **campos)\n                batida.criada_neste_toque = True\n                motivo = 'batida com conflito revisado' if conflito else 'batida'\n                dia_do_evento = data_turno if data_turno is not None else timestamp\n                _fechamento_por_evento(atual, dia_do_evento, motivo, batida=batida, criada=True,\n                                      data_turno=data_turno, dias_lavrados=dias_lavrados)\n                return batida, conflito\n        colaborador = atual",
    "alvo": "test_dedup_simultaneo",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k17_cadastro_obsoleto",
    "arquivo": "app/ponto/services/fechamento.py",
    "velho": "            travar_entrega(empresa_id)\n            PerguntaDisputa.trava_na_ordem(colaborador_id)\n            colaborador = consulta.get(pk=colaborador_id)\n            if colaborador.empresa_id != empresa_id:",
    "novo": "            travar_entrega(empresa_id)\n            PerguntaDisputa.trava_na_ordem(colaborador_id)\n            if colaborador.empresa_id != empresa_id:",
    "alvo": "test_transferencia_entre_descoberta_e_trava",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k18_sai_no_primeiro_vazio",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        if not evs and not recuperacoes:\n            restante = prazo_s - (monotonic() - inicio)\n            if not aguardar or restante <= 0:\n                break\n            sleep(min(0.5, restante))\n            if monotonic() - inicio >= prazo_s:\n                break\n            continue",
    "novo": "        if not evs and not recuperacoes:\n            break",
    "alvo": "test_chegada_depois_do_vazio",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k19_baixa_fora_da_transacao",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "        else:\n            baixar_pedido_recalculo(evento, agora)\n            return\n    raise erro",
    "novo": "        else:\n            erro = None\n    if erro is not None:\n        raise erro\n    baixar_pedido_recalculo(evento, agora)",
    "alvo": "test_rollback_entre_lavra_e_baixa",
    "modulo": "ponto.tests.test_batida_recalculo_fila_concorrencia"
  },
  {
    "n": "k20_limite_inclusivo",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    alarme = Q(criado_em__lt=agora - timedelta(seconds=600)) | Q(esgotado=True)",
    "novo": "    alarme = Q(criado_em__lte=agora - timedelta(seconds=600)) | Q(esgotado=True)",
    "alvo": "test_RED_limite_estrito_599_600_601",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k21_exige_idade_e_falhas",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    alarme = Q(criado_em__lt=agora - timedelta(seconds=600)) | Q(esgotado=True)",
    "novo": "    alarme = Q(criado_em__lt=agora - timedelta(seconds=600)) & Q(esgotado=True)",
    "alvo": "test_RED_cinco_falhas_em_20_segundos",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k22_confunde_baixas",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    pedidos = EventoCelula.objects.filter(pedido_recalculo__isnull=False, recalculado_em__isnull=True).annotate(",
    "novo": "    pedidos = EventoCelula.objects.filter(pedido_recalculo__isnull=False, processado_em__isnull=True).annotate(",
    "alvo": "test_RED_financeiro_baixado_morto_ordinario",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k23_falha_apaga_alarme",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    pedidos = EventoCelula.objects.filter(pedido_recalculo__isnull=False, recalculado_em__isnull=True).annotate(",
    "novo": "    pedidos = EventoCelula.objects.filter(pedido_recalculo__isnull=False, recalculado_em__isnull=True, tentativas=0).annotate(",
    "alvo": "test_RED_baixa_extingue_alarme_so_depois_da_conta",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k24_omite_exclusao",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    casos.extend(dict(evento_id=None, colaborador_id=dados['colaborador_id'], batida_id=pk)\n                 for pk, dados in excluidas.values_list('objeto_id', 'valor_depois'))",
    "novo": "    # Exclusoes omitidas do alarme.",
    "alvo": "test_RED_falha_tripla_sem_pedido_e_exclusao_sem_quitacao",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k25_ignora_falhas_excepcionais",
    "arquivo": "app/chamados/reconciliador.py",
    "velho": "    batidas = batidas_sem_pedido_recalculo(agora=agora).annotate(\n        esgotado=Exists(falhas.filter(objeto_id=OuterRef('pk'))[MAX_TENTATIVAS_EVENTO - 1:])).filter(alarme)",
    "novo": "    batidas = batidas_sem_pedido_recalculo(agora=agora).annotate(\n        esgotado=Exists(falhas.filter(objeto_id=OuterRef('pk'))[MAX_TENTATIVAS_EVENTO - 1:])).filter(criado_em__lt=agora - timedelta(seconds=600))",
    "alvo": "test_RED_obrigacao_jovem_cinco_falhas",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k26_libera_identificacao",
    "arquivo": "app/core/views_config.py",
    "velho": "    if not tem_acao(request.user, 'ver_saude_sistema'):  # J3 rbac 20/07",
    "novo": "    if False:  # J3 rbac 20/07",
    "alvo": "test_RED_so_permissao_propria_ve_identificacao",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k27_conta_morto_duas_vezes",
    "arquivo": "app/chamados/management/commands/reconciliar_chamados.py",
    "velho": "        contas_adicionais = sum(conta['evento_id'] not in mortos_ids for conta in contas)",
    "novo": "        contas_adicionais = len(contas)",
    "alvo": "test_RED_morto_financeiro_so_conta_uma_vez",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k28_omite_mensagem_vazia",
    "arquivo": "app/templates/core/config/saude.html",
    "velho": "    {% empty %}\n    <li>Não há conta parada.</li>\n    {% endfor %}",
    "novo": "    {% endfor %}",
    "alvo": "test_RED_tela_vazia",
    "modulo": "ponto.tests.test_batida_recalculo_fila_vigia"
  },
  {
    "n": "k29_conta_antes_da_resposta",
    "arquivo": "app/ponto/registro_batida.py",
    "velho": "            faltantes = _emitir_pedido_recalculo(batida.colaborador, dias, autor=None, motivo=motivo, batida=batida)",
    "novo": "            contar(dias)\n            faltantes = _emitir_pedido_recalculo(batida.colaborador, dias, autor=None, motivo=motivo, batida=batida)",
    "alvo": "test_RED_entrada_24_dezembro_responde_antes_da_conta",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  },
  {
    "n": "k30_pedido_apos_commit",
    "arquivo": "app/ponto/registro_batida.py",
    "velho": "            _pedir_conta_da_batida(batida, dias, quando, motivo)\n            return",
    "novo": "            transaction.on_commit(lambda: _pedir_conta_da_batida(batida, dias, quando, motivo))\n            return",
    "alvo": "test_RED_entrada_24_dezembro_responde_antes_da_conta",
    "modulo": "ponto.tests.test_batida_recalculo_fila_igualdade"
  }
]
```

**Prova sem defeito de queda garantida**

- `test_edicao_e_consumo_ordem_comum` — inverter as travas propostas permite uma intercalação em que a tarefa adquire ambas primeiro e conclui normalmente. A barreira antecede a aquisição efetiva, e a asserção verifica somente a baixa financeira. O mutante pode sobreviver. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:46`, `app/ponto/tests/test_batida_recalculo_fila_concor

[truncado em 20000 de 20183 caracteres]

## 28/12 04:17 · sessao 31933e48129c · BOTAO-PRESO-NO-ENVIANDO · construtor · origem=Code

RESUMO: verde | produto 4 de 8, teste 89 de 90 | proximo: certificação pelo Code e opus verificador | onde: app/templates/holerite/_drawer_celula.html:16

### Decisões

- V1. Fila única herdada por toda a gaveta. `app/templates/holerite/_drawer_celula.html:16`
- V2. Feedback visual do Ver mais restaurado. `app/templates/holerite/_drawer_celula.html:65`
- V3. Cura restrita ao template da gaveta e aos dois testes existentes. `app/templates/holerite/_drawer_celula.html:16`

### RED e mutantes

- **(a) e (c)** — `hx-sync="this:queue last"` → atributo removido. O teste detecta o POST concorrente. `app/core/tests/test_smoke_holerite_botao_envio.py:69`
- **(b)** — Remover o atributo da gaveta e alterar ambos os botões de `hx-disabled-elt="this"` para `hx-disabled-elt="this" hx-sync="this:queue last"`. O GET concorrente viola a trava. `app/core/tests/test_smoke_holerite_botao_envio.py:74`
- **(d)** — `#drawer-celula button.htmx-request:not(:disabled) { opacity: .75; cursor: progress; }` → linha removida. A comparação do estilo computado falha. `app/core/tests/test_smoke_holerite_botao_envio.py:180`

A guarda exige `hx-sync` no ancestral. `app/holerite/tests/test_selo_feedback_envio.py:82`

O percurso original foi preservado. `app/core/tests/test_smoke_holerite_botao_envio.py:93`

**Conferência:** sintaxe Python e JavaScript válidas. Execução da suíte, RED e mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/holerite/_drawer_celula.html:16, testemunha=pedido em curso do htmx, RED=a/b/c/d, quem-mais-le=só a gaveta, juizes novos=0, padrao=Single Writer Principle.

## 28/12 04:14 · sessao 8e327c2e23a4 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | commit a6718802fa77e1a4638a7a23d50b0b926b04d498 | proximo: encerrar sem pouso | onde: app/chamados/services/lista_resolver_lavrada.py:333

**B1 — Classe ainda aberta.** Mesmo bloqueio de x_5, pela perda da proteção contra o reaparecimento de decisões. CLAUDE.md:166–172.

1. Com trilha gravada, duas abas, novo login e outra conta estão cobertos. A consulta independe da sessão. Sem trilha, a cobertura depende da marca de emergência. app/chamados/services/resolver_lavrado.py:112–118.
2. **Sequência bloqueante:** POST `decidir` → falham os avisos, a invalidação e a auditoria → decisão confirma → falha o INSERT da marca no `on_commit` → outra conta abre Resolver e encontra o caso antigo na tabela pronta. Existe ainda uma janela entre o commit e a gravação bem-sucedida da marca. app/chamados/views_resolver.py:430–447, app/chamados/services/lista_resolver_lavrada.py:324–343.
3. RED faltante: `test_B1_login_novo_sem_trilha_e_marca_acaba`, atingindo também o INSERT em `django_session`. O ato permanece gravado, mas falham a resposta de sucesso e a garantia de leitura viva. app/chamados/tests/test_resolver_lavrado.py:422–457.
4. A marca contém somente `resolver=True`, sem identidade autenticada. A invalidação de sessões por login exige `_auth_user_id`. Abertura ou derrubada de sessão por colisão com chave autenticada [nao verificado]. app/chamados/services/lista_resolver_lavrada.py:332–334, app/core/views.py:29–42.
5. **Isolamento entre clientes incompleto.** A tabela é compartilhada e o CRC32 admite colisão. Conferi em memória que `cliente_16wtkpz` e `cliente_1v8pxjl` produzem `d428c0dd`. Ambos são nomes admitidos pela porta de provisionamento. Uma marca de um cliente força leitura viva no outro. O `test_B1_marca_de_outro_cliente` falharia com esse par. app/config/settings/saas.py:22–53, app/tenants/views.py:43–54, app/tenants/services.py:5–11, app/chamados/tests/test_resolver_lavrado.py:511–518.
6. Com relógios concordantes, a montagem iniciada antes do commit conserva a marca, ainda que termine depois. A expiração de 30 minutos supera a validade de 25 minutos da geração antiga. Limpeza efetiva das sessões [nao verificado]. app/chamados/services/lista_resolver_lavrada.py:333–343, app/chamados/services/resolver_lavrado.py:20–27.
7. Com relógios divergentes, um publicador dois minutos adiantado pode carimbar uma fotografia anterior ao commit com hora posterior à marca. A comparação libera a tabela cedo demais. O teste das duas abas falharia com essa divergência. app/chamados/services/lista_resolver_lavrada.py:271–282,341–343, app/chamados/tests/test_resolver_lavrado.py:464–509.
8. A trilha recebe baixa por UUID e usuário na próxima integral bem-sucedida que a enxergar. O cron dispara a cada dez minutos. Falha persistente da baixa estrita pode manter todos no ao vivo indefinidamente, pois desfaz a publicação e inexiste prazo alternativo. Tempo efetivo [nao verificado]. app/chamados/services/lista_resolver_lavrada.py:346–352,438–478, app/config/crons.py:431–432.

**B4 — Classe ainda aberta.** A recusa de deadlock prevista em x_6 continua incompleta. CLAUDE.md:166–172.

9. O `40P01` propagado e aquele capturado diretamente por `salvar_tipo` recebem rollback e a frase inteira. A mudança para `FOR NO KEY UPDATE` elimina a incompatibilidade anterior com a FK do vínculo novo. app/chamados/services/limbo_folgas.py:101–144, app/escala/services/cadastro_tipo.py:440–444.
10. **Sequência bloqueante:** POST `aceitar_folga_limbo` → grava template → fechamento do LIMBO → `40P01` dentro de uma operação protegida pelo best-effort do S143 ou da auditoria → savepoint local desfaz essa operação → aceite continua e confirma. A exceção jamais chega ao tratamento exterior. app/chamados/views.py:464–467, app/chamados/services/limbo_folgas.py:120–144, app/chamados/signals.py:117–135, app/core/observ.py:138–154.
11. RED faltante: ampliar `test_B4_deadlock_engolido`, empregando a mesma injeção SQL real de `40P01` na auditoria do aceite. Falharia a exigência de `RECUSA` e fotografia intacta. app/chamados/tests/test_resolver_decide.py:1747–1766, app/core/auditoria.py:17–26.
12. O `40P01` eventualmente levantado pelo callback da marca após o commit também cairia na captura exterior, produzindo a frase «Nada foi gravado» depois da confirmação. app/chamados/services/lista_resolver_lavrada.py:333–334, app/chamados/services/limbo_folgas.py:99–144.
13. O fechamento mantém as travas do template e das empresas durante os chamados, adquirindo também travas de colaborador, disputa, chamado e eventualmente contador DP. A consulta dos LIMBO segue a ordenação decrescente de criação. app/chamados/services/limbo_folgas.py:99–140, app/chamados/models.py:120,798–799, app/chamados/services/fecho_runtime.py:131–143.
14. Há caminho para push síncrono durante esse fechamento. O LIMBO nasce com `data_inicio`, o receiver julga a célula do dia e o cartório pode abrir cobrança com push. Uma falha posterior no aceite pode desfazer essa cobrança após o envio. Incidência concreta [nao verificado]. app/ponto/management/commands/detectar_ausencias.py:223–234,790–799, app/chamados/signals.py:235–247, app/ponto/services/cartorio.py:2177–2182.
15. Na Central antiga, `registrar_log` captura suas próprias exceções. As validações explícitas da escrita de pauta recebem departamento, âncora e texto válidos por construção. Nenhuma porta alcançável de `ValidationError` após `salvar_tipo` foi identificada. app/core/auditoria.py:17–26, app/chamados/services/fecho_runtime.py:58–84,124–143, app/pautas/services.py:176–188.

**Retiradas e testes** [nao verificado]

- Não encontrei leitor ou escritor remanescente de `resolver_leitura_viva`, `chave_sessao_resolver` ou `_semantica`. A proteção migrou para trilha e marca. Existência de sessões antigas cuja única proteção fosse o dicionário [nao verificado]. app/chamados/services/resolver_lavrado.py:30–45,112–120, app/chamados/services/lista_resolver_lavrada.py:324–352.
- Os REDs de B1 exercitam a perda de proteção por sessão. Os de B4 distinguem `40P01` de `22012` e exercitam concorrência por duas conexões. A fotografia B4 não inclui auditoria, notas ou push. app/chamados/tests/test_resolver_lavrado.py:439–518, app/chamados/tests/test_resolver_decide.py:1737–1820.
- O acerto de `test_B4_editor_legado` endureceu a prova. O editor permanece travado até a resposta, que deve chegar em quatro segundos com a mensagem inteira. Permanecem as verificações de ausência de gravação e sucesso na repetição. app/chamados/tests/test_resolver_decide.py:1674–1715.
- As barreiras das duas conexões são explícitas. B1 congela e avança o relógio deliberadamente. B4 admite ambas as vítimas do deadlock na transferência. Há limites de execução sujeitos ao escalonamento, sem depender de coincidência temporal para estabelecer a ordem. app/chamados/tests/test_resolver_lavrado.py:464–509, app/chamados/tests/test_resolver_decide.py:1774–1820.

A cópia contém os trechos examinados, mas não possui metadados Git. Identidade independente do commit, execução das provas e ocorrências em produção [nao verificado]. [nao verificado]

## 28/12 04:10 · sessao e93d0ee1e19a · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: verde | produto 64 de 110, teste 220 de 220 | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/reconciliador.py:1599

Diff entregue na cópia, sem commit. Análise sintática e `git diff --check` concluídos. Certificação dos testes pelo Code **[nao verificado]**. [nao verificado]

## Decisões

- **L3-1** — Predicado compartilhado de idade superior a 600 segundos ou cinco falhas. Inclui obrigações sem pedido e exclusões sem quitação. `app/chamados/reconciliador.py:1599`
- **L3-2** — Vigia alarma e identifica colaborador, batida e evento pelos IDs. `app/chamados/management/commands/reconciliar_chamados.py:134`
- **L3-3** — Deduplicação pelos IDs dos eventos mortos. `app/chamados/management/commands/reconciliar_chamados.py:116`
- **L3-4** — Listagem nominal protegida por `ver_saude_sistema`, com mensagem para lista vazia. `app/core/views_config.py:595,612`, `app/templates/core/config/saude.html:24`
- **L3-5** — Dublê em memória adaptado às dependências do lote 2, preservando suas asserções. `app/ponto/tests/test_os6_turno_aberto_saida.py:82,165,351,480,529,560`

## RED e mutantes

Provas escritas. Motivo efetivo dos REDs e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal proposto |
|---|---|
| Idades 599, 600 e 601. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:53` | `criado_em__lt` → `criado_em__lte`. Alternativamente, retirar `+ contas_adicionais` da soma. |
| Cinco falhas em 20 segundos. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:58` | `\| Q(esgotado=True)` → `& Q(esgotado=True)`. |
| Financeiro baixado, ordinário morto. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:64` | `recalculado_em__isnull=True` → `processado_em__isnull=True`. |
| Alarme persiste após falha e desaparece com baixa. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:70` | Acrescentar `tentativas=0` ao filtro dos pedidos alarmáveis. |
| Falha tripla e exclusão sem quitação. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:83` | Retirar, individualmente, os `casos.extend(...)` de `batidas` e `excluidas`. Retirar `~Exists(quitacao)` do leitor de exclusões. |
| Obrigação jovem com cinco falhas. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:104` | Substituir `.filter(alarme)` das batidas excepcionais por `.filter(criado_em__lt=agora - timedelta(seconds=600))`. |
| Permissão e sigilo nominal. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:114` | `if not tem_acao(request.user, 'ver_saude_sistema'):` → `if False:`. Separadamente, acrescentar o nome do colaborador à saída do comando. |
| L3-3, contagem única. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:122` | `contas_adicionais = sum(conta['evento_id'] not in mortos_ids for conta in contas)` → `contas_adicionais = len(contas)`. |
| Tela vazia. `app/ponto/tests/test_batida_recalculo_fila_vigia.py:128` | Retirar o bloco `{% empty %}` e sua mensagem. |

## Caso de origem

**col707, 24/12/2026, 07:00:07, competência 01/2027.**

A prova usa a porta real do app, duas conexões e relógio congelado. O cadastro sintético estabelece previamente o esperado pela regra para uma entrada ainda sem par, com zero minutos trabalhados, HE, noturno e atraso, e um turno aberto. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:195`

| Defeito | Mutante literal |
|---|---|
| Conta antes da resposta | Inserir `contar(dias)` no início da tentativa de emissão, em `app/ponto/registro_batida.py:328`. |
| Perda da obrigação no commit | `_pedir_conta_da_batida(batida, dias, quando, motivo)` → `transaction.on_commit(lambda: _pedir_conta_da_batida(batida, dias, quando, motivo))`. `app/ponto/registro_batida.py:306` |

Minutos reais e cadastro de produção de col707 **[nao verificado]**.

## Testes vizinhos [nao verificado]

- Vigia ampliado para provar o alarme e preservar o caráter de leitor. `app/ponto/tests/test_o_outbox_celula.py:557`
- Dublê OS6 atualizado para ordenação, obrigações excepcionais, travas e relógio do consumidor. `app/ponto/tests/test_os6_turno_aberto_saida.py:82`

## O que a fatia 2 recebe

- Pedidos financeiros identificáveis, inclusive após cinco falhas. `app/chamados/reconciliador.py:1614`
- Obrigações excepcionais e exclusões identificáveis até a quitação. `app/ponto/registro_batida.py:354,373`
- Alarme financeiro compartilhado entre os leitores operacionais e a tela autorizada. `app/chamados/reconciliador.py:1599`

A idade das exclusões utiliza o instante registrado na trilha da exclusão, cujo conteúdo preserva colaborador e dias atingidos. `app/ponto/registro_batida.py:379,562`

**Pendente de certificação:** RED-CERTO, mutantes, suíte inteira, concorrência PostgreSQL, caso de origem na sombra e medição do tempo da conta **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/chamados/reconciliador.py::eventos_mortos, testemunha=EventoCelula.pedido_recalculo e marca da batida, RED=os do lote 3, quem-mais-le=vigia e Saúde do Sistema, juizes novos=0, padrao=Single Source of Truth

## 28/12 04:10 · sessao 4e9b37824681 · BOTAO-PRESO-NO-ENVIANDO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit dd9b5bbe037e823bad71a02ed1ff044929082440 | proximo: devolver ao construtor | onde: app/templates/holerite/_drawer_celula.html:62

### Bloqueios

**1. Regressão no botão Ver mais.** A regra retirada também dava feedback à paginação.

- Abrir uma célula com mais de 50 pessoas, clicar em Ver mais e aguardar a resposta. O htmx marca o próprio botão, que permanece habilitado. A regra antiga aplicava opacidade `.75` e cursor `progress`. A nova perdeu esse efeito. `app/holerite/views.py:529`, `app/templates/holerite/_celula_lista.html:160-163`, `app/templates/holerite/_drawer_celula.html:59-62` (x_1).
- Teste que falharia: usar a população de `app/holerite/tests/test_selo_barra_drawer.py:221-235`, reter o GET e conferir os estilos computados durante a espera.

**2. O filtro pode destravar o envio ainda em andamento.** Defeito preexistente no caminho da fatia, que viola a própria L5. `CLAUDE.md:166-171`, `app/docs/LEIS-UI.md:56-60`.

- Mudar a praça, clicar em Validar e enviar antes da resposta do filtro e deixar o GET terminar primeiro. A resposta substitui a lista e recria o botão habilitado, enquanto o POST original continua. Outro clique pode disparar novo POST. Vale também para Reenviar. `app/templates/core/_filtro_campos.html:75-80`, `app/templates/core/_filtro_universal.html:20-24`, `app/templates/holerite/_celula_parcial.html:7-9`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- Teste que falharia: ampliar o percurso de `app/core/tests/test_smoke_holerite_botao_envio.py:41-50` para entregar o GET 200 com o POST pendente e exigir a continuidade da trava, do rótulo de espera e um único POST.

### Demais verificações

1. **Causa original fechada nos dois botões.** Indicador e desabilitado têm contadores distintos. `onload` (500 e 204), `onerror`, `ontimeout` e `onabort` executam `lr()`. O htmx tem timeout padrão zero. `app/templates/holerite/_celula_lista.html:31,39`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`. Exceções durante o processamento da resposta antes de `lr()` têm ocorrência em produção [nao verificado].

2. **Indicador compartilhado.** Filtros e paginação marcam seus próprios emissores. Dois POSTs compartilham o contador do formulário, com cada botão desabilitado individualmente. Outros produtores de botões desabilitados dentro desse formulário [nao verificado]. O cursor dos botões de envio continua sujeito ao `not-allowed !important`. `app/templates/holerite/_drawer_celula.html:42-62`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/static/css/hasner-ponto.css:547-557`.

3. **Clique duplo imediato:** um POST. Clicar no outro botão dispara outro POST, comportamento já existente. `app/templates/holerite/_celula_lista.html:27-41` (x_1).

4. **Swap normal:** formulário e botões retornam em repouso após o assentamento. O teste cobre ambas as cascas, forçando `base_app.html` no segundo percurso. A página DP efetiva estende `base.html`. `app/core/tests/test_smoke_holerite_botao_envio.py:52-55,76-84`, `app/templates/holerite/matriz_dp.html:1`.

5. **Outros consumidores:** Resolver e gaveta do posto controlam seus rótulos por JS próprio. Estão fora dos seletores alterados. A paginação é a regressão identificada no bloqueio 1. `app/templates/chamados/partials/_js_resolver.html:50-69`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:152-153`.

6. **Selo fortalecido.** Passou a exigir os atributos dos dois botões e as duas regras de troca. O navegador cairia no código antigo pelo rótulo preso após 500/rede, mesmo com `disabled` retirado. `app/holerite/tests/test_selo_feedback_envio.py:85-110`, `app/core/tests/test_smoke_holerite_botao_envio.py:103-110`.

### Fila

- **Holerite/serviços:** concorrência preexistente entre os dois verbos, com possibilidade de ambos lerem o estado anterior ao carimbo. Duplicidade efetiva [nao verificado]. `app/holerite/views.py:553-581`, `app/holerite/servicos.py:92-115`.
- **Testes Holerite:** cobrir POST 204, timeout, cancelamento e ausência da classe residual. O 204 atual é do filtro. `app/core/tests/test_smoke_holerite_botao_envio.py:30-50,103-110`.

Execução dos testes e identidade Git da cópia [nao verificado]. [nao verificado]

## 28/12 04:06 · sessao e10d708ea572 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit 8b177bb8d1c9617aaeca5bd842ca277e94022534 | proximo: devolver ao Ronald pelo teto da volta 2 | onde: app/colaboradores/services/estrutura.py:30

## A. Os seis itens da volta 2

1. **Corte — NÃO CURADO integralmente.** As quatro sequências originais ficam barradas quando os arquivos pertencem à empresa editada. Restam dois caminhos de duplicação descritos abaixo. `app/colaboradores/services/estrutura.py:25-37`
2. **PDF — CURADO.** Nome, código e PK vêm da classificação materializada. Referência por PK e aviso explícito de código repetido. `app/folha/validacao_pdf.py:66-77,106-119`
3. **Retrato sem lavratura — CURADO.** O marcador de nascimento sem conta deixa de comprovar cobertura. A linha anteriormente lavrada conserva a cobertura. `app/folha/services/rescisao_txt.py:104-110`
4. **Ordem inversa — CURADO na prova escrita.** Mensal pela rota real, espera pela trava, comparação dos bytes e participantes, rescisão vencedora. `app/folha/tests/test_rescisao_emissao.py:149-172,203-225`. Execução [nao verificado].
5. **Homologação — CURADO.** Mesma autoridade mensal, recebendo as faltas recortadas até a saída. `app/folha/export.py:1184-1208` · `app/folha/services/rescisao_txt.py:125-132`
6. **Fotografia inválida — CURADO para os casos exigidos.** Acesso conferido antes do recibo, validação das chaves e tipos, recusa antes da gravação. `app/folha/services/rescisao_emissao.py:44-71`

## Três bloqueios

**B1 — Mensal vigente de outra empresa escapa da guarda do corte.**

- Gerar dezembro na empresa A, corte 28, incluindo determinada pessoa. Transferi-la pelo cadastro para B, inicialmente também com corte 28. Alterar B para 21, estando B sem arquivos próprios. A alteração passa porque a consulta mensal verifica somente arquivos de B. `app/folha/views.py:363-366` · `app/colaboradores/views.py:1573-1609` · `app/colaboradores/services/estrutura.py:30-37`.
- Desligar a pessoa em 29/12 e emitir a rescisão após o encerramento do dia. Janeiro passa a começar em 21/12, enquanto o mensal de A cobriu até 27/12. A consulta rescisória procura somente janeiro e a soma alcança novamente os dias já pagos. `app/ponto/janelas.py:22-45` · `app/folha/services/rescisao_veredito.py:25-39` · `app/ponto/services/dia_pago.py:869-874`

**B2 — Um corte permitido pode duplicar dinheiro dentro do primeiro TXT.**

- Empresa sem arquivo, corte 28, com HE lavrada em 26/12. Alterar o corte para 21 e recalcular janeiro pelo fechamento. Ambas as operações são permitidas. `app/colaboradores/services/estrutura.py:25-38` · `app/ponto/views.py:1254-1281`
- A nova lavratura escreve janeiro e conserva dezembro. A unicidade inclui mês e ano, permitindo duas linhas do mesmo dia. Ao desligar em 29/12, a rescisão soma ambas; a conferência de cobertura por dicionário não detecta a duplicidade. `app/ponto/services/fechamento.py:1469-1474` · `app/ponto/services/dia_pago.py:380-383,869-874,939-940` · `app/ponto/models.py:391-392`

**B3 — HE cuja decisão mudou pode sair com dinheiro da decisão anterior.**

- Autorizar HE e deixar a conta diária ser lavrada. Trocar a decisão para ciência pelo POST da Gestão HE. Enquanto a relavratura estiver pendente, ou se falhar, abrir e gerar a rescisão. A porta permite a troca e conserva a decisão mesmo quando o recálculo falha. `app/ponto/views.py:508-551` · `app/ponto/portas/he.py:212-251` · `app/ponto/services/fechamento.py:2417-2430`
- A montagem soma a HE anteriormente lavrada, mostra ciência registrada e ignora a defasagem da decisão negativa. A fotografia também omite `he_dias`. Assim, inclusive a aba anterior pode continuar válida com dinheiro já desautorizado. `app/folha/services/rescisao_txt.py:35-48,111-124` · `app/folha/services/rescisao_veredito.py:77-96`
- Há outra inconsistência no mesmo tratamento. Um retrato que conserva HE legitimamente lavrada pode classificá-la como excluída, embora a soma continue pagando-a. `app/ponto/management/commands/lavrar_dias_pagos.py:121-125` · `app/ponto/services/dia_pago.py:605-611` · `app/folha/services/rescisao_txt.py:43-48`

## B e C. Portas cadastrais e efeitos da volta

- Tela e Admin passam pela guarda. Cadastro novo, corte efetivamente igual e edição sem o campo permanecem permitidos. Outra porta produtiva que grave diretamente o campo [nao verificado]. `app/colaboradores/admin.py:9-44` · `app/colaboradores/views.py:643-666` · `app/colaboradores/services/estrutura.py:59-83`
- Mensal da tela relê a empresa sob trava; comando já fazia essa releitura. Homologação mensal conserva a chamada anterior. `app/folha/views.py:215-218` · `app/folha/management/commands/regerar_txt_dominio.py:67-70` · `app/folha/export.py:1122,1201`
- O teste cadastral tem 118 linhas diante do teto de 110 de x_8. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:118`

## Conferência da gaveta

1. **Fotografia e abas.** Assinatura vincula conta, pessoa e opções. Alteração das linhas, exclusões ou condições de geração provoca nova prévia. Repetição válida devolve a cópia. Não há prazo de expiração configurado no token. A exceção monetária é B3. `app/folha/views_rescisao.py:154-156,255-273` · `app/folha/services/rescisao_emissao.py:72-90`
2. **Decisão HE.** Mesma porta e trilha da Gestão HE. Dia, total diário e limite são relidos; decisões vigentes impedem novo ato na gaveta, revogadas deixam de valer. Competência protegida é recusada antes da porta; exportada fora da guarda segue o recálculo individual autorizado. `app/folha/views_rescisao.py:118-136,205-225` · `app/ponto/models.py:1315-1319` · `app/ponto/portas/he.py:212-251`
3. **Travas.** Empresas em PK crescente, colaborador, decisão. Mensal, marca paga e cadastro examinado conservam ordem compatível. Ciclo adicional [nao verificado]. A resposta relê após o atomic e detecta autorização posterior à lavratura, ressalvado B3. `app/folha/services/rescisao_veredito.py:237-250` · `app/folha/services/competencia_paga.py:101,123` · `app/ponto/portas/he.py:167,212-213` · `app/folha/views_rescisao.py:228-235`
4. **Correção automática.** Oferece preparar correção do mesmo desligamento sem solicitação anterior. O motivo continua obrigatório e a emissão exige opções assinadas. A marca paga deixa de barrar a correção conforme o contrato. `app/folha/views_rescisao.py:142-156` · `app/folha/services/rescisao_veredito.py:190-211`
5. **Marca de correção.** Exige autorização vigente posterior ao arquivo, dia previamente excluído e mesma saída. Ciência, revogação, segunda saída e arquivo substituído ficam fora. Readmissão normal limpa a data. Há a lacuna F1 abaixo. `app/folha/services/rescisao.py:49-64` · `app/colaboradores/services/desligamento.py:323`
6. **Permissões.** Leitura, emissão e decisão têm controles distintos. Escrita relê ator e pessoa sob trava. Download filtra novamente o recorte atual. `app/folha/views_rescisao.py:148-155,194-220,240-264,324-331` · `app/folha/services/rescisao_emissao.py:44-51` · `app/colaboradores/mixins.py:231-257`
7. **Cópia.** Conteúdo guardado diretamente, em UTF-8 como no mensal. Sem remontagem no download. `app/folha/views_rescisao.py:327-331` · `app/folha/views.py:350,679`
8. **HTMX.** Cada formulário desabilita seu botão, indica o pedido no formulário e atualiza o mesmo alvo. HE inclui as opções pertinentes. As duas cascas incluem o tratamento global de 403/500. Geometria efetiva em 375 px [nao verificado]. `app/templates/folha/_rescisao_previa.html:3-7,41-76` · `app/templates/core/_dialogo.html:61-76` · `app/templates/base.html:405,416` · `app/templates/base_app.html:145,154`
9. **Testes.** Os testes cadastrais não exercitam B1 ou B2. O teste de HE simula a relavratura e atualiza manualmente o dia pago; não prova B3. O navegador consome respostas 200/204 gravadas, sem provar o POST real, recálculo, 403/500 ou concorrência no servidor. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:39-118` · `app/folha/tests/test_rescisao_gaveta_he.py:124-139,162-231`
10. **Escopo.** A volta altera a permissão cadastral de mudar corte e a releitura do mensal sob trava. A decisão HE continua delegada à porta existente. `app/colaboradores/services/estrutura.py:25-38` · `app/folha/views.py:215-218` · `app/folha/views_rescisao.py:219-221`

## Fila

- **F1.** HE autorizada antes do arquivo, mas ainda excluída quando ele sai, continua sem marca após a relavratura. Também ocorre ao corrigir antes da conclusão do recálculo. `app/folha/services/rescisao.py:49-64`
- **F2.** POST anônimo, quando chega à view, devolve texto com HTTP 200. Diverge do redirecionamento para login usado pelo decorador da casa. `app/folha/views_rescisao.py:194-195,241-242` · `app/colaboradores/mixins.py:328-340`
- **F3.** Mudança concorrente do catálogo de empresas é tratada no POST de HE, mas pode resultar em 500 no POST de emissão. `app/folha/services/rescisao_veredito.py:237-247` · `app/folha/views_rescisao.py:225-226,261-264`

**Limite da verificação:** leitura estática concluída. Hash independente, execução dos 45 defeitos, incidência dos bloqueios em produção e prova do caso de origem na sombra [nao verificado].

## 28/12 04:00 · sessao 7f6b3361e98a · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 187 de 280, teste 340 de 340 | proximo: Code conferir a fixture fora da lista, executar RED-CERTO e mutantes | onde: app/ponto/tests/test_os6_turno_aberto_saida.py:468

Diff construído na cópia, sem commit. Análise sintática dos nove arquivos e `git diff --check` concluídos. Certificação dos testes **[nao verificado]**. [nao verificado]

## Decisões

| Decisão | Construção |
|---|---|
| L2-1 | Prioridade financeira por chegada, entre colaboradores, seguida dos eventos comuns. `app/chamados/reconciliador.py:1683` |
| L2-2 | Tarefa com prazo de 45 segundos, relógio monotônico, nova consulta após o vazio e exclusão dos eventos já lidos. `app/chamados/reconciliador.py:1674` |
| L2-3 | Empresa → Colaborador → pedido, com releitura sob trava. `app/chamados/reconciliador.py:1769` |
| L2-4 | Competências resolvidas pelos dias do pedido e pelo cadastro vigente. Percurso da REGEN preservado. `app/chamados/reconciliador.py:1779` |
| L2-5 | Lavra e baixa na mesma transação, com propagação de falha técnica. `app/chamados/reconciliador.py:1783` |
| L2-6 | Recuperação da obrigação sem pedido, inclusive da exclusão preservada na trilha e após desligar a chave. `app/chamados/reconciliador.py:1794` |
| L2-7 | Pedido financeiro da batida excluído da entrega aos leitores ordinários. `app/chamados/reconciliador.py:1700` |
| L2-8 | Fronteira de falha por colaborador e exclusividade do consumidor por cliente. `app/chamados/reconciliador.py:1732`, `app/chamados/management/commands/consumir_eventos_celula.py:18` |

A espera de 45 segundos é informada pelo comando da tarefa. As chamadas diretas conservam a drenagem imediata, inclusive nos testes existentes com relógio congelado. `app/chamados/management/commands/consumir_eventos_celula.py:31`, `app/chamados/reconciliador.py:1655`

## RED e defeito plantado

Provas escritas. Motivo efetivo dos REDs e morte dos mutantes **[nao verificado]**.

| Prova | Mutante literal proposto |
|---|---|
| Prioridade entre pessoas. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:36` | Retirar `Case(When(...), default=1)` do `order_by`, deixando `order_by('criado_em', 'pk')`. |
| Chegada após o vazio. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159` | Substituir o ramo de espera por `break`, ou mover `agora = timezone.now()` para antes do laço. |
| Cinco tentativas. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:49` | Retirar `.exclude(pk__in=lidos)` ou acrescentar `vivos.filter(tentativas__gte=5).update(recalculado_em=agora)` após a tentativa. |
| Duas batidas, 300 minutos e zero HE. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:57` | Após `batidas = list(_bap(colab, inicio_busca, fim_busca))`, filtrar as marcas por `b.timestamp <= pedido_regen.criado_em`. |
| Batida retratada. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:70` | Reintroduzir a marca antes da conta com `Batida.objects.filter(colaborador=colab, retratada_em__isnull=False).update(retratada_em=None, aprovada=True)`. |
| Turno atravessando o corte. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:78` | Substituir os dias julgados pela data civil da batida. |
| Corte alterado. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:93` | Substituir o conjunto de competências por `[(pedido['mes'], pedido['ano'])]`. |
| Guardada e entregue fora da guarda. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:101` | Acrescentar `if competencia_entregue(colab.empresa_id, mes, ano): continue` antes da lavra. |
| Recusa por falta do dia da jornada. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:109` | Passar `lavras_completas=completas` e substituir `if not lavrados` por `if not completas` na condição de falha. |
| Erro técnico e veto transitório. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:120` | Substituir `propagar_falha=True` por `False` e permitir `baixar_pedido_recalculo(evento, agora)` independentemente do resultado. |
| Recuperação da falha dupla, tripla e exclusão. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:128` | `recuperacoes = obrigacoes_sem_pedido_recalculo(...)` → `recuperacoes = []`. |
| Retenção após quitação. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:147` | Retirar `quitar_recalculo_batida(pedido['batida_id'], dias)` da baixa financeira. |
| Igualdade OFF/ON, HE, perguntas, veredito e representante. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:156` | `if not so_financeiro:` → `if True:`, ou retirar `perguntar_por_eventos(colab, lote, agora)`. |

## Concorrência

As sete intercalações foram escritas com `TransactionTestCase`, conexões independentes e barreiras. Execução PostgreSQL **[nao verificado]**.

| Intercalação | Mutante literal proposto |
|---|---|
| Empresa antes do pedido. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:35` | Antecipar a leitura por `.select_for_update()` do pedido para antes de `_colaborador_do_evento_travado`. |
| Segunda batida durante a conta. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:55` | Inserir, antes da emissão, `if EventoCelula.objects.filter(celula_id=cel.pk, processado_em__isnull=True, pedido_recalculo__isnull=False).exists(): continue`. |
| Reenvio simultâneo. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:70` | Antecipar `mesma = janela.filter(tipo=tipo).first()` e `mesma_chave = Batida.objects.filter(...).first()` para antes da trava, reutilizando esses resultados dentro dela. |
| Edição concorrente. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:77` | Inverter `travar_entrega(empresa_id)` e `PerguntaDisputa.trava_na_ordem(colaborador_id)`. |
| Transferência entre descoberta e trava. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:90` | Retirar a releitura `colaborador = consulta.get(pk=colaborador_id)` posterior às travas. |
| Commit após fila vazia. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:107` | Substituir a espera pelo `break` imediato. |
| Falha entre lavra e baixa. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:121` | Mover `baixar_pedido_recalculo(evento, agora)` para depois da saída do contexto transacional da lavra. |

## Testes vizinhos [nao verificado]

- Ordem de travas ampliada conforme o aval “Empresa, depois Colaborador, depois o pedido, na batida e na tarefa”. A trava do pedido recebe prova concorrente própria. `app/ponto/tests/test_o_outbox_celula.py:481`, `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:35`
- Prazo e nova consulta controlados conforme “a tarefa olha a fila de novo até o fim do minuto dela”. `app/ponto/tests/test_o_outbox_celula.py:508`, `app/ponto/tests/test_o_outbox_celula.py:520`
- Evento posterior ao encerramento passa a chegar após a primeira consulta vazia, conservando a asserção da decisão de HE. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159`

## Achado fora da lista autorizada

O teste em memória de `app/ponto/tests/test_os6_turno_aberto_saida.py:352` extrai o consumidor por AST. Sua fixture fornece apenas `F` e `Q`, além de uma versão simulada do módulo de fechamento. Os novos leitores, `Case`, `When` e o ajudante de travas exigem atualização dessa fixture. `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `app/ponto/tests/test_os6_turno_aberto_saida.py:517`

A adaptação desse arquivo está fora da lista autorizada. O efeito sobre a execução do selo permanece **[nao verificado]**.

## O que o lote 3 recebe

- Quitação financeira durável, independente da retenção ordinária dos eventos. `app/ponto/portas/celula.py:1740`
- Consulta das obrigações excepcionais e das exclusões ainda sem quitação. `app/ponto/registro_batida.py:354`, `app/ponto/registro_batida.py:373`
- Tentativas excepcionais registradas na trilha e limite de cinco na recuperação. `app/chamados/reconciliador.py:1743`, `app/ponto/registro_batida.py:383`

**Pendente de certificação:** RED-CERTO, mutantes, concorrência efetiva, suíte inteira, igualdade financeira e medida do caso de origem na sombra **[nao verificado]**. [nao verificado]

_7852 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
