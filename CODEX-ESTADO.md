# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 03:44** · publicado em **29/12/2026 03:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 03:44 · sessao d33de596f802 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe sim | decisao a | proximo: corrigir seletor e repetir prova | onde: app/static/js/contas-setores.js:2-3

**1. Mesma classe? Sim.**

- Primeira leitura: «O segundo envio é descartado pela sincronização `drop`». x_1_primeira_leitura.md:7.
- Releitura: «seu envio é descartado pelo `drop`, sem aviso». x_2_releitura.md:11.
- Permanece a perda silenciosa de um ato confirmado.

**2. Quanto afeta?** Somente superusuário ativo alcança a sequência. `app/core/views_contas_setores.py:105-122,578-585`, `app/colaboradores/mixins.py:334-347`.
- Praças grava normalmente. Cobrir desaparece antes de chegar ao escritor, deixando a configuração pretendida incompleta. `app/core/views_contas_setores.py:613-623`, `app/templates/core/config/_contas_setores_conta.html:25-27`.
- A cobertura ainda está em sombra. Colaboradores, dias e minutos efetivamente afetados em produção [nao verificado]. `app/colaboradores/queries.py:114-116`.

**3. Segura o pouso? Sim.** O corte exige cobertura e trilha. x_6 mantém os critérios dos avais anteriores. `app/docs/CORTES.md:2890-2891`, x_6_corte_uac_na_frente.txt:7.
- x_4 remete ao contrato, cuja lista completa de bloqueios está [nao verificado]. x_4_pedido_do_bloco.md:5.
- Manda o PRINCIPIO, que bloqueia bug provado no caminho da fatia, independentemente do impacto financeiro. `CLAUDE.md:162-171`.

**4. Teto.** x_5 estabelece duas voltas para a fatia Tela. x_6 divide os pousos e conserva os tetos. `app/docs/CORTES.md:2891`, x_6_corte_uac_na_frente.txt:6-7.
- x_4 informa teto de linhas, sem fixar voltas. x_4_pedido_do_bloco.md:10.
- A única volta demonstrada de T2 não esgota duas. Consumo anterior de T1 e eventual teto específico de T2 [nao verificado].

**5. Decisão a — continuar.** A correção cabe no escopo e no PRINCIPIO. `CLAUDE.md:231-235,277-281`.
- Na linha 2, usar `:is(#contas-setores, #drawer-geral) form[hx-post]`. A linha 3 permanece. Procurar qualquer formulário prenderia também a leitura GET disparada pelo filtro. `app/templates/core/config/contas_setores.html:95-99`.
- Prova: substituir as quatro linhas 331-334 do smoke por cinco: função que preenche e envia Cobrir; envio de praças seguido imediatamente de Cobrir; conferência de gravação em curso, ausência de modal e aviso; espera da troca da gaveta; novo envio e confirmação.
- A praça existente já permite gravação real. Acrescentar `pracas` à sequência esperada na linha 458. Conservam-se todas as conferências anteriores, com saldo líquido de uma linha. `app/core/tests/test_smoke_contas_setores.py:331-338,458-472`, `app/colaboradores/services/contas_setores.py:320-327`.
- Total estimado pelo saldo informado: 507/540 linhas. Contagem final e prova executada [nao verificado].

## 29/12 03:36 · sessao 2b1c962650d2 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: pronto | produto 216 de 220, teste 208 de 210, estimados [nao verificado] | perguntas de lei: 0 | onde: app/core/views_gestao_campo.py:38-52

- A conta de campo ativa já é a autoridade de `gestao_campo`. A permissão antiga dada manualmente deixou de conceder acesso. `app/colaboradores/mixins.py:348-364`.
- `recorte_gestao_campo` já reúne ligação de campo vigente, conta ativa, donos efetivos dos postos e colaboradores ativos. `app/colaboradores/services/estrutura.py:349-357`.
- Postos e seu detalhe já têm portão, recorte, busca, equipe, escala, turno aberto e proteção contra gravação. `app/core/views_gestao_campo.py:11-52`.
- Falta tornar o integrante da equipe um link para Pessoa. `app/templates/core/gestao_campo.html:12-19`.
- A ficha, o relógio do dia, as batidas retratadas e a distância GPS têm leitores existentes. `app/colaboradores/services/ficha.py:267-272`, `app/chamados/services/resolver.py:344-390`.
- A tarefa tem uma face por pergunta que recebe somente as perguntas autorizadas, com zero escritores. `app/chamados/services/tarefa_do_dia.py:504-518`.
- Chegada, exibição, resposta e validação têm fontes distintas e leitores existentes. `app/chamados/services/pergunta_no_aparelho.py:59-88`, `app/chamados/services/apresentacao_resposta.py:18-41`.
- O calendário tem janela personalizada, mês civil, navegação e marcas de chamados. Falta permitir que essas marcas recebam o universo autorizado. `app/colaboradores/services/calendario.py:365-425,641-662,1032-1056`.
- O fio completo e o histórico existem. Seus textos e objetos precisam de projeção restrita para esta tela. `app/chamados/services/fio.py:576-601`, `app/chamados/services/historico.py:69-117`.
- Os testes da fatia 1 já oferecem contas CAMPO, dois supervisores, login pelo aplicativo, fiscalização SQL e navegador a 375 px. `app/core/tests/test_gestao_campo.py:39-45,168-274`.
- Falta implementar as portas Pessoa, dia, mês e histórico, a apresentação de leitura e as provas específicas de sigilo. `app/core/urls.py:26-27`.

=== PEDIDO

PAPEL: construir

# FATIA 2/3 — Pessoa, Hoje e No tempo

OBRA: GESTAO-DE-CAMPO-CELULAR.

APETITE: uma chamada de até 32 minutos, teto de 220 linhas de produto e 210 linhas de teste, contando somente adições. Uma volta depois da primeira leitura do verificador, conforme x_1. `CLAUDE.md:277-281`. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: em dados de teste, 28/12/2026, competência 01/2027, dois supervisores com contas CAMPO ativas, postos distintos e 100 pessoas. Um supervisor também trabalha no próprio posto e tem chamados comuns e internos no próprio nome. Incluir turno noturno aberto, batida retratada, alerta GPS, ausência, pergunta entregue e exibida, resposta validada e caso encerrado. Cada supervisor consulta exclusivamente as pessoas do seu recorte. O próprio titular fica sem acesso aos seus chamados internos. Nenhuma gravação funcional. `app/core/tests/test_gestao_campo.py:168-262`, `app/chamados/tests/test_chamado_interno_colab.py:94`, `app/chamados/services/resolver.py:360-390`.

ARQUIVOS:

- `app/core/views_gestao_campo.py`
- `app/core/urls.py`
- `app/templates/core/gestao_campo.html`
- `app/templates/core/_gestao_campo_pessoa.html`
- `app/colaboradores/services/calendario.py`
- `app/chamados/services/fio.py`
- `app/chamados/juizes.py`
- `app/chamados/services/verbos.py`
- `app/chamados/services/raiox.py`
- `app/core/tests/test_gestao_campo.py`

Distribuição prevista do teto, estimativa estática [nao verificado].

| Produto | Adições |
|---|---:|
| Portas e projeções de leitura | 110 |
| URLs | 4 |
| Link da equipe e template Pessoa | 68 |
| Universo autorizado no calendário | 14 |
| Leitura mínima do fio | 8 |
| Carga de perguntas vigentes e encerradas | 4 |
| Parametrização do crédito por pergunta autorizada | 8 |
| **Total** | **216** |

`app/core/views_gestao_campo.py:15-52`, `app/core/urls.py:26-27`, `app/templates/core/gestao_campo.html:12-19`, `app/colaboradores/services/calendario.py:641-662`, `app/chamados/services/fio.py:576-599`, `app/chamados/juizes.py:2702-2715`, `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:72-91`.

Teste: 43 linhas de preparação, 30 de portas e recorte, 65 de conteúdo e sigilo, 45 de fiscalização SQL e consultas, 25 de cascas e navegador. Total previsto 208 [nao verificado]. Reutilizar a preparação da fatia 1. `app/core/tests/test_gestao_campo.py:39-83,168-274`.

Se exceder o teto, cortar primeiro acabamento cosmético, ícones decorativos, cartões adicionais e repetição de legendas. Preservar os campos obrigatórios, todas as recusas, projeções de sigilo e provas. Persistindo o excesso, entregar o saldo e o bloqueio do pouso. `CLAUDE.md:11-34,277-281`. [nao verificado]

leitores:

- `app/core/views_gestao_campo.py:11-19` — autorização pelo direito, carimbo e resposta sem cache.
- `app/colaboradores/mixins.py:348-364` — direito derivado da conta de campo ativa.
- `app/colaboradores/services/estrutura.py:150-165,336-357` — ligação vigente, donos e recorte.
- `app/colaboradores/services/ficha.py:79-96,117-151,219-244,267-272` — cabeçalho, escala vigente e aplicativo.
- `app/core/canal.py:19-30` — existência de canal de aviso.
- `app/ponto/turnos.py:2332,2359-2452` — turno aberto e data do turno.
- `app/chamados/services/resolver.py:344-390` — relógio, batidas, retratadas e GPS.
- `app/chamados/services/tarefa_do_dia.py:143-148,504-518,1247-1252,1300-1311` — juiz da ação exigível e responsável.
- `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:72-91,159-177` — créditos e verbos dos casos.
- `app/chamados/utils.py:40-52` — departamento responsável.
- `app/chamados/services/apresentacao_resposta.py:18-41` — resposta e validação vigentes.
- `app/chamados/services/pergunta_no_aparelho.py:59-88` — chegada e exibição.
- `app/chamados/catalogo/modulos.py:204-221`, `app/chamados/catalogo/query.py:45-64` — motivo neutro e texto canônico da pergunta.
- `app/chamados/services/janela_colab.py:49-54` — universo acessível ao titular.
- `app/chamados/services/fio.py:98-118,576-601` — âncora da pergunta e chamados da pessoa.
- `app/chamados/juizes.py:197-253,1923-1934,2702-2731` — data do fato, dono residual e perguntas.
- `app/colaboradores/services/calendario.py:353-425,641-662,775-819,945-1056` — calendário, status, marcas e navegação.
- `app/core/templatetags/hasner_filters.py:9-14` — vocabulário do status do dia.
- `app/chamados/services/historico.py:69-117,147-160,185-194` — histórico de um caso.
- `app/core/context_processors.py:194-210`, `app/templates/core/_voltar.html:1-11` — cascas e retorno.

escritores:

- Nenhum escritor funcional será chamado pelas novas portas. O portão atual, `tem_acao` e o recorte consultam sessão, cookie e banco. `app/core/views_gestao_campo.py:11-19`, `app/core/utils.py:46-65`, `app/colaboradores/mixins.py:348-364`, `app/colaboradores/services/estrutura.py:349-357`.
- `ficha_do_cabecalho` consulta cadastro, vínculos, aparelho, token, batida e canal. Manter horas, proposta e pendências desligadas pelo próprio leitor. `app/colaboradores/services/ficha.py:117-151,267-272`, `app/core/canal.py:19-30`.
- `turno_aberto_de` e `dia_da_pessoa` leem turno, grade, marcações e alertas. Chamar diretamente os serviços, sem portas de correção. `app/ponto/turnos.py:2332`, `app/chamados/services/resolver.py:360-390`.
- A face `exigencia_das_perguntas` declara zero escritores. `particionar_verbos` e `creditos_perguntas` leem a fila e as perguntas; a lavratura foi retirada da leitura. `app/chamados/services/tarefa_do_dia.py:504-518`, `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:136-144`.
- `RespostaParaTela` lê a decisão composta. Aproveitar o prefetch das decisões. `app/chamados/services/apresentacao_resposta.py:18-41`, `app/chamados/models.py:5035-5061,5161-5174`.
- `anotar_para_o_admin` anota objetos em memória e consulta registros. `registrar_chegada`, `registrar_exibicao` e `_gravar_a_primeira_vez` são os escritores proibidos nesta tela. `app/chamados/services/pergunta_no_aparelho.py:28-88`.
- `contexto_calendario` será chamado com `com_resolver_f1a=False` e `datas_em_aberto=NAO_PERGUNTADO`, dispensando a leitura destinada às ofertas de resolução. O julgamento D4 continua presente. `app/colaboradores/services/calendario.py:353-358,775-819,999-1007`.
- `chamados_do_colab`, o ramo de lista mínima do fio, `dias_do_fato`, a carga de perguntas e `historico_do_chamado` fazem leituras. O ramo mínimo termina antes da preparação dos cartões e ações. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/fio.py:576-601`, `app/chamados/juizes.py:197-253,2702-2731`, `app/chamados/services/historico.py:69-117,147-160`.
- As views existentes de detalhe e modal do fio podem marcar mensagem como lida. Nenhuma delas será utilizada para abrir Pessoa ou seu histórico. `app/chamados/views.py:250-255,305-308,993-1001`.
- O login carimbado permanece na porta existente. Admite-se somente a sessão de login, os lembretes comuns expressamente ressalvados pelo corte e o registro existente de falha de leitor. `app/core/views.py:1273-1285`, `app/docs/CORTES.md:3181`, `app/core/observ.py:73-83`.

decisoes:

- D-1. Acrescentar as portas abaixo, todas pelo mesmo portão e pela mesma view de Pessoa. `app/core/urls.py:26-27`, `app/core/views_gestao_campo.py:11-19`.

  | Endereço relativo a `/webview/gestao-campo/` | Nome |
  |---|---|
  | `pessoa/<int:pk>/` | `gestao_campo_pessoa` |
  | `pessoa/<int:pk>/dia/<int:ano>/<int:mes>/<int:dia>/` | `gestao_campo_pessoa_dia` |
  | `pessoa/<int:pk>/mes/<int:ano>/<int:mes>/` | `gestao_campo_pessoa_mes` |
  | `pessoa/<int:pk>/chamado/<int:chamado_id>/` | `gestao_campo_pessoa_chamado` |

- D-2. A entrada exige `gestao_campo_liberada(request)`, que já consulta direito e carimbo do aplicativo. `app=1` e User-Agent isolados continuam insuficientes. `app/core/views_gestao_campo.py:11-12`, `app/core/utils.py:46-65`.
- D-3. As quatro portas aceitam exclusivamente GET e HEAD. Requisição autorizada com outro método recebe 405. `app/core/views_gestao_campo.py:23-26,39-42`.
- D-4. Buscar a pessoa pelo PK dentro do queryset devolvido por `recorte_gestao_campo(request.user)`. Pessoa alheia, desligada, inexistente e acesso sem direito ou carimbo recebem o mesmo 404 genérico. `app/colaboradores/services/estrutura.py:349-357`.
- D-5. Reconsultar o recorte em cada abertura. Conta CAMPO bloqueada retira o acesso, ainda que a SUP da mesma pessoa permaneça ativa. A regra do superusuário continua subordinada ao recorte territorial. `app/colaboradores/mixins.py:348-364`, `app/core/tests/test_gestao_campo.py:110-118,208-219`.
- D-6. Construir o universo de chamados depois de autorizar a pessoa. Se `colab.usuario_id == request.user.pk`, usar `chamados_do_colab(colab)` para todas as leituras de chamados. Nenhuma lista paralela de módulos internos. `app/chamados/services/janela_colab.py:49-54`.
- D-7. Para outra pessoa autorizada, usar o universo completo do fio administrativo da pessoa, inclusive chamados internos e encerrados. A casa permite a visualização administrativa independentemente da autorização departamental para agir. `app/chamados/services/fio.py:576-595`, `app/chamados/views.py:771-792`, `app/chamados/utils.py:76-80`.
- D-8. Acrescentar ao leitor `montar_chamados_fio` entrada opcional para o queryset autorizado e modo `so_lista`. Nesse modo, retornar os chamados com célula carregada, antes do prefetch de followups e preparação dos cartões. Os consumidores atuais conservam os argumentos e resultados existentes. `app/chamados/services/fio.py:576-601`.
- D-9. O cabeçalho apresenta `ficha.colaborador.nome`, `ficha.cabecalho.lotacao`, `escala`, `telefone` e `telefone_link`. A lotação vem do cadastro atual, já autorizado. O telefone usa o `tel:+55` da casa. `app/colaboradores/services/ficha.py:223-244`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:7-9`.
- D-10. A situação do aplicativo apresenta `ficha.app.plataforma`, `ultima_batida` e `recebe_aviso`. Ausência de canal tem o significado devolvido pelo leitor, sem deduzir desinstalação. `app/colaboradores/services/ficha.py:139-151`, `app/core/canal.py:19-30`.
- D-11. Hoje usa a data local do mesmo relógio da abertura. Havendo turno aberto, seu relógio usa `turno.data_turno`, inclusive quando iniciado na véspera. Identificar a data que está sendo apresentada. `app/ponto/turnos.py:2326-2332,2359-2452`.
- D-12. Entrada, saída do intervalo, volta e saída apresentam os marcos de `dia_da_pessoa()['relogio']`, com nome, previsto, batido e falta de marcação conforme o leitor. Respeitar escalas que tenham quantidade diferente de marcos. `app/chamados/services/resolver.py:344-358,367-382`.
- D-13. As marcações efetivas vêm de `dia_da_pessoa()['batidas']`, com hora, tipo e `retratada`. Retratadas aparecem identificadas, conservando a apresentação da casa. `app/chamados/services/resolver.py:365-382`.
- D-14. A distância vem exclusivamente do campo `gps` das batidas, já composto pelo tipo e distância gravados no alerta. Quando o leitor não fornece alerta, omitir esse campo. `app/chamados/services/resolver.py:369-390`.
- D-15. Hoje apresenta os casos com fato no dia atual ou no turno aberto e os casos vivos da pessoa. A data vem de `dias_do_fato`, e a vitalidade de caso de `qs_vivos`, sempre sobre o universo autorizado. `app/chamados/juizes.py:197-253`, `app/chamados/services/painel.py:135-155`.
- D-16. O problema e o assunto apresentados vêm de `motivo_do_modulo`, com o número do caso autorizado. O catálogo já fornece os rótulos Batida, GPS, Escala, Ausência, Pedido e Outros. `app/chamados/catalogo/modulos.py:204-221`.
- D-17. Carregar as perguntas partindo dos IDs dos chamados autorizados. Parametrizar `perguntas_dos_chamados` com `so_vivas=True` por padrão, permitindo ler as encerradas para os horários históricos. Confirmar também `colaborador_id` e a pertença da âncora de `chamado_que_lista` ao universo autorizado. `app/chamados/juizes.py:2702-2731`, `app/chamados/services/fio.py:98-118`.
- D-18. Mostrar a pergunta de marco pelo texto canônico de `texto_pergunta_com_data` e `instancia_do_motivo`. Para os demais textos, admitir somente os enunciados seguros já fixados no catálogo. `em_ferias` e perguntas de ausência recebem o rótulo neutro Ausência. Perguntas sem enunciado seguro aparecem identificadas como Pergunta, com a data disponível. Nenhum conteúdo de `p.pergunta` ou `p.opcoes` será entregue ao template. `app/chamados/catalogo/perguntas.py:34-138`, `app/chamados/catalogo/query.py:45-64`, `app/chamados/services/declaracao_texto.py:46-61`, `app/chamados/models.py:3031-3032`.
- D-19. O responsável pela pergunta vem de `exigencia_das_perguntas`, a face por pergunta do mesmo juiz `tarefa_do_dia`. Chamar uma vez em lote com perguntas autorizadas. Usar o campo `de` das ações exigíveis e conservar a associação ao caso autorizado. Não apresentar `razao`, `porta`, documento nem ofertas de ação. `app/chamados/services/tarefa_do_dia.py:143-148,504-518`.
- D-20. Para o responsável residual do caso, usar `particionar_verbos` no universo vivo autorizado, `fio_pelos_verbos` e `dono_e_acao_do_fio`. Quando o leitor aponta o admin, apresentar o departamento de `departamento_do_chamado`, se conhecido. Omitir o responsável quando o leitor não o determina. `app/chamados/services/verbos.py:30-61`, `app/chamados/juizes.py:1923-1934`, `app/chamados/services/tarefa_do_dia.py:1247-1252`, `app/chamados/utils.py:40-52`.
- D-21. A alimentação de `particionar_verbos` receberá opcionalmente os IDs de perguntas autorizadas, repassados a `creditos_perguntas` antes do cálculo existente. Isso impede dar a um chamado comum o crédito de pergunta cuja âncora é um interno excluído. O julgamento e os demais consumidores permanecem iguais. `app/chamados/services/verbos.py:30-47`, `app/chamados/services/raiox.py:72-91`.
- D-22. Chegada ao aparelho e aparecimento na tela vêm de `anotar_para_o_admin` sobre as perguntas vivas confirmadas em lote por C6. Mostrar exclusivamente o atributo `no_aparelho` quando presente. `ja_vivas=True` somente depois de `perguntas_vivas_em_lote`. `app/chamados/juizes.py:2717-2731`, `app/chamados/services/pergunta_no_aparelho.py:59-88`.
- D-23. Horários de resposta e validação vêm de `RespostaParaTela.respondida`, `respondida_em` e `validada_em`. A indicação **Respondeu** acompanha a hora confirmada pelo juiz. Os campos `resposta_colab` e `resposta_display` ficam excluídos da projeção. `app/chamados/services/apresentacao_resposta.py:18-54`.
- D-24. Os últimos 14 dias são a janela inclusiva entre hoje menos 13 dias e hoje, pelo modo `custom` de `contexto_calendario`. Cada dia é um link para sua porta de consulta. `app/colaboradores/services/calendario.py:406-420,945-964`.
- D-25. No tempo abre o mês civil atual. As setas usam `mes_ant`, `ano_ant`, `mes_prox` e `ano_prox` do calendário. A grade tem sete colunas e usa `cal_offset`. `app/colaboradores/services/calendario.py:418-420,991-997,1032-1056`.
- D-26. Validar ano e mês pelos limites de `ano_ou` e `mes_ou`. Validar a data completa do detalhe antes de chamar os leitores. Parâmetro inválido recebe 404. Construir os dicionários de janela no servidor, sem encaminhar o GET arbitrário. `app/core/sanitiza.py:11-35`, `app/core/filtro.py:110-121`, `app/colaboradores/services/calendario.py:373-425`.
- D-27. Casos do mês incluem os encerrados. Usar a data devolvida por `dias_do_fato` para selecionar o mês apresentado, sem substituir por `criado_em`. Caso sem data do fato permanece acessível conforme seu universo, sem ganhar dia fictício. O número de casos, se apresentado, é o tamanho da lista exibida. `app/chamados/juizes.py:197-253`, `app/docs/LEIS-UI.md:12-20`.
- D-28. O detalhe do dia mostra o calendário daquele dia, os marcos previstos, batidos, retratadas, GPS e os casos autorizados daquela data. `app/chamados/services/resolver.py:360-390`, `app/colaboradores/services/calendario.py:406-420,945-964`.
- D-29. A marca de chamado vivo do calendário continua vindo de `ticket_falta`. Parametrizar as três consultas que alimentam `_tickets` com o queryset autorizado, conservando o comportamento padrão. Verificar também a pertença do pai agrupador ao universo autorizado antes de atribuir sua marca ou número. `app/colaboradores/services/calendario.py:641-662`, `app/chamados/models.py:904-926`.
- D-30. O histórico abre exclusivamente um chamado encontrado no universo autorizado da pessoa. Chamado alheio ou interno do próprio titular recebe 404 inclusive por endereço direto. Chamar `historico_do_chamado` somente depois dessa seleção. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/historico.py:147-177`.
- D-31. No histórico, conservar ordem, horário, total de eventos e indicação de eventos omitidos pelo teto existente. Entregar somente rótulos neutros derivados de `tipo`: Chamado aberto, Respondeu, Validada, Registrada, Mensagem no chamado e Estado alterado. Um evento `fio` cujo autor é o colaborador aparece como Respondeu, com hora. `app/chamados/services/historico.py:38,47-66,76-117,185-194`.
- D-32. Ausência no calendário, na legenda e no detalhe do dia usa `status` e `rotulo_do_status`, que lê o vocabulário da autoridade D4. Quando houver ausência no dia, a distinção Falta/Ausência usa o booleano `ausencia.falta` já julgado pelo catálogo. `app/colaboradores/services/calendario.py:883-893,951-952`, `app/core/templatetags/hasner_filters.py:9-14`, `app/ponto/status_dia.py:37-43,299-325`.
- D-33. Excluir da projeção do calendário `ausencia.label`, `rotulo_curto`, `icone`, `id`, `fim`, `palavra_dia`, `recusa_precedencia`, `veredito_humano` e textos de procedência. Esses campos podem trazer o tipo, explicações ou referências privadas. `app/colaboradores/services/calendario.py:844-857,883-893,945-964`.
- D-34. Excluir `dia_da_pessoa.tipo_dia`, pois seu mapa contém Férias e admite valor cru. Chamar esse leitor sem argumento `chamado`, aproveitando somente relógio e b

[truncado em 20000 de 36243 caracteres]

## 29/12 03:35 · sessao e5ae3e004fb3 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | commit 99e5af49d155443bd8b08c432bb86a8021f4a008 | proximo: corrigir T2 e repetir a prova | onde: app/static/js/contas-setores.js:2-3

**1. Atividades — fechado.**

- O superusuário sem equipe passa a integrar a consulta. O colaborador comum sem marca de equipe e sem ContaEquipe continua excluído. `app/core/views_contas_setores.py:128`
- A mesma função alimenta Contas, Setores, Atividades, as gavetas e a consulta dos alvos de escrita. As portas continuam reservadas ao superusuário ativo. `app/core/views_contas_setores.py:108-122,335,412,562,590,634`

**2. Segundo ato — bloqueio parcialmente aberto.**

- Na gaveta do módulo, o segundo envio recebe o aviso. O ouvinte também alcança a gaveta da conta. A classe de gravação é administrada pelo HTMX, inclusive nas respostas com erro. `app/static/js/contas-setores.js:1-6`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
- **Reprodução:** abrir uma conta classificada com titular, alterar suas praças, segurar a resposta e confirmar Cobrir. O primeiro formulário grava sem `data-confirmar`, portanto escapa à detecção de gravação. O segundo abre a confirmação e seu envio é descartado pelo `drop`, sem aviso. `app/core/views_contas_setores.py:488-504`, `app/colaboradores/services/contas_setores.py:235-246`, `app/templates/core/config/_contas_setores_conta.html:25-27`, `app/static/js/contas-setores.js:2-3`
- Falharia a extensão de `SmokeQuadroContasSetoresTest` que retivesse a resposta de `pracas` e exigisse gravação ou aviso explícito ao tentar Cobrir. `app/core/tests/test_smoke_contas_setores.py:328-338`
- As trocas de aba usam navegação normal e os demais eventos fora dos formulários selecionados passam pelo ouvinte. `app/templates/core/config/contas_setores.html:56`, `app/templates/core/_barra_gestao.html:68`, `app/static/js/contas-setores.js:1-6`

**3. Prova.** Os dois testes novos atacam corretamente os defeitos plantados. `app/core/tests/test_contas_setores_atividades.py:225-232`, `app/core/tests/test_smoke_contas_setores.py:386-406`. O anexo x_4 declara 50 testes verdes e as quedas esperadas. Execução independente e cenário concorrente de praças com cobertura [nao verificado].

## 29/12 03:34 · sessao beacc24ebe32 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe nao | decisao c | proximo: pedir autorizacao para uma volta curta | onde: CLAUDE.md:278-281

**1. Mesma classe?**
- x_3: “Gestão entra sem cumprir troca obrigatória”. Faltava marcar a conta criada no bootstrap. x_3_leitura_anterior_da_senha.md:5.
- x_1 e x_2: a marca foi corrigida, mas a trilha recupera o autor do esquema público. Outra falha no mesmo percurso. x_1_leitura_da_senha.md:6; x_2_leitura_da_tela.md:5.

**2. Quanto afeta?**
- A sonda mostra um superusuário público, identificador 1, e um cliente cuja primeira conta também tem identificador 1. x_6_producao.txt:3-5.
- O resultado esperado hoje é autoria errada. A migration cria a conta sistema antes do administrador inicial. Se o identificador não existir, o bootstrap falha. app/core/migrations/0003_user_sistema.py:9; app/core/models.py:359.
- Ocorrências reais, frequência e impacto em colaboradores ou minutos [nao verificado].
- O comando `criar_cliente` usa o mesmo provisionamento, mas fora da requisição recebe autoria do processo. app/tenants/management/commands/criar_cliente.py:23; app/core/observ.py:121.

**3. Segura o pouso?** Sim. A lista específica não enumera esse defeito, mas o PRINCÍPIO manda sobre as regras inferiores e bloqueia regressões criadas pela volta e mistura silenciosa de dados. x_4_corte_da_senha.txt:20; CLAUDE.md:162-170. A dependência segura também a tela que grava. x_5_corte_uac_na_frente.txt:6. [nao verificado]

**4. Decisão c.** A volta disponível foi consumida. Sobram 16 linhas de produto e zero de teste. CLAUDE.md:231-234,278-281; saldo informado no despacho. [nao verificado]
- A lei do apetite permite reduzir ou encerrar quando o teto se esgota. Retirar a chamada do bootstrap devolveria o defeito da marca ausente. app/docs/CORTES.md:1088; app/tenants/bootstrap.py:40.
- A LEI-AKITA exige cura na origem, mas não concede outra volta. A autorização precisa ser ampliada. CLAUDE.md:11-12,23-24,278-281.

**5. Cura proposta, se autorizada.**
- Origem certa: `evento`, condicionando a recuperação implícita do usuário à igualdade entre o esquema da requisição e o da conexão. Na divergência, registrar autoria de sistema e preservar o IP. Cabe em menos de 16 linhas, sem função nova. app/core/observ.py:108-127.
- Declarar apenas o autor no bootstrap deixaria aberta a mesma falha no escritor comum. app/core/observ.py:117-119.
- Prova: passar `test_novo_post_provisiona` pelo middleware real, informar o tenant público, manter o 302 e exigir no cliente a trilha com autoria de sistema. app/tenants/test_control_plane.py:36-45.
- Compensar cinco linhas de teste condensando a chamada existente do bootstrap de sete para três linhas e incorporando `get_user_model()` diretamente no `setUp`. Todas as conferências permanecem. app/tenants/tests.py:123-144; app/tenants/test_control_plane.py:20-21.
- Outros consumidores do contexto: pedido de recálculo, memória da tranca e resolução de chamados. app/ponto/portas/celula.py:1757; app/chamados/juizes.py:1306; app/chamados/services/lista_resolver_lavrada.py:311.
- Outra troca de esquema dentro de requisição não foi localizada. O iterador de tenants encontrado serve ao comando de saúde. app/tenants/cron.py:25; app/tenants/management/commands/cron_healthcheck.py:20.
- Execução da prova e contagem final de linhas [nao verificado].

## 29/12 03:33 · sessao cfcc4628a89b · ESMERIL-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar divida e disparar primeiro eixo | onde: app/docs/BACKLOG.md:1950

**DIVERGENCIA**

Nenhuma encontrada. As emendas são expressas. L-117, L-120 e a catraca permanecem vigentes. (app/docs/LEIS.md:140,143; x_1_aval.txt:5-8)

**OBSERVACAO**

1. Preservar a justificativa e o destino em ADR das escolhas de desenho. O teto de 25 achados por eixo deve indicar eventual excedente. (app/docs/BACKLOG.md:1966)
2. Registrar o DESPACHO e respeitar a precedência das obras de produto com passo pronto. (CLAUDE.md:326; x_1_aval.txt:9)
3. Medida A: obter os valores diários da lavratura refeita dentro da transação desfeita. (app/ponto/services/fechamento.py:654-657)
4. Medida B: pausa inferior ao devido em até 10 minutos entra na contagem. Acima de 10 minutos, fica separada. (app/docs/LEIS.md:80)
5. Contabilizar separadamente dias sem lavratura ou sem resposta do juiz. (app/ponto/services/dia_pago.py:994-1008; app/ponto/turnos.py:485)
6. A tabela confirma 40/46 dias fechados e quatro casos de pausa paga. Em col407, conferir também a diferença de 496 para 500 minutos. (x_11_tabela_da_conta_na_sombra.md:52)

**NAO VERIFICADO**

Registro local do aval de 29/12, pouso da parte (1), entrega do AVISO, estado efetivo da produção, disponibilidade das cópias guardadas e resultados das duas medidas. [nao verificado] [nao verificado]

**3. Os 23 lugares — conferem integralmente**

Motor, destino v3, 14 lugares em app/ponto/tests/test_contract_no_batida_date.py:

- `_periodos_pelo_marco` — :298, :299, :300; `_dia_do_turno_do_par` — :301; `_previsto_do_dia` — :302; `_intervalo_descontado_no_dia` — :303.
- `_julgar_pontualidade` — :304 (cinco ordinais), :305; `calcular_mes` — :306, :309.

Fechamento, destino pacote v3 — `apurar_por_fatia` :334; `recalcular_fechamento_mes` :338, :339. Todos no mesmo registro.

Seis sem vez — cobrança :173, :174; grade :238; oráculo :254; competência fechada :257; propositor :313. Todos no mesmo registro.

**4. Linhas adicionais a acertar**

- Ordem viva e caminho crítico do 20/20: app/docs/BACKLOG.md:9,13,2047; app/docs/CORTES.md:1030.
- Guarda e segunda cópia da cobrança: app/docs/BACKLOG.md:1952.
- O280, VAO, APOSENTA-ORACULO e ESMERIL-V2: app/docs/BACKLOG.md:1784,2443,2975,1966.
- Manter O243 parada e explicitar a suspensão de seus passos: app/docs/BACKLOG.md:1692.
- Exceção dos 23 à fila 1: registrar a remissão ao aval em .claude/skills/paradas-e-avais/SKILL.md:58. A moratória e o portão estrutural continuam vigentes. (app/docs/LEIS.md:140,143)

**5. Fontes da MEDIDA B**

- `DiaPago.horas_intra_indenizada` — app/ponto/models.py:342; app/ponto/services/dia_pago.py:1018.
- `turnos_do_colab`, `intervalos_do_turno`, `pausas_abaixo_do_piso` — app/ponto/turnos.py:1864,485,532.
- `intervalo_cadastrado`, `intervalo_declarado_do_dia`, `_intra_minima` — app/ponto/juiz_batida.py:136; app/escala/utils.py:2394; app/ponto/motor_calculo_v2.py:2166.

## 29/12 03:31 · sessao ebd5364a5685 · - · - · origem=Ronald (tmux)

- `ficha_do_cabecalho` já fornece nome, lotação cadastral, escala, telefone, link telefônico e situação do aplicativo. Usar `app.recebe_aviso` para capacidade de receber avisos. O leitor exclui horas, propostas e pendências e só consulta o banco. A escala textual não inclui o posto do vínculo. `app/colaboradores/services/ficha.py:79-96,139-149,219-242,267-273`, `app/core/canal.py:19-30`.
- `dia_da_pessoa` fornece relógio previsto/batido, marcas cruas, retratadas e distância do alerta GPS. Chamar sem `chamado`, descartando `tipo_dia` que pode expor férias e `respostas` que devolve objetos com texto. `app/chamados/services/resolver.py:28-30,344-390`.
- A face por pergunta do mesmo juiz T, `exigencia_das_perguntas`, é o caminho mais seguro. Recebe perguntas autorizadas, retorna razão e ações por PK, consulta somente as âncoras correspondentes na fila e tem zero escritores. Exibir apenas responsável e ação neutra, com ausência de responsável quando não há resposta do leitor. `app/chamados/services/tarefa_do_dia.py:143-148,387-518`.
- A tarefa inteira lê a fila global e agrega donos do dia. Seus campos `fio`, `fila`, `alvo`, `ausencia` e `acao` não servem para exibir o titular com garantia de sigilo. `app/chamados/services/tarefa_do_dia.py:750-787,815-924`, `app/chamados/juizes.py:1826-1852`.
- Perguntas partem do caso autorizado por `perguntas_dos_chamados`, com recorte adicional pela pessoa, data e âncora de `chamado_que_lista`. Confirmar C6 em lote, chamar `anotar_para_o_admin(ja_vivas=True)` e renderizar somente `no_aparelho`. `app/chamados/juizes.py:2702-2731`, `app/chamados/services/fio.py:98-118`, `app/chamados/services/pergunta_no_aparelho.py:59-88`.
- Para perguntas de marco, o texto canônico já existe em `texto_pergunta_com_data`, limitado por `instancia_do_motivo`. Para as demais, exibir existência da pergunta com rótulo neutro e data. O texto cru e as opções podem revelar dados. `app/chamados/catalogo/query.py:45-64`, `app/chamados/services/declaracao_texto.py:46-61`, `app/chamados/catalogo/perguntas.py:34-142`, `app/chamados/models.py:3031-3032`.
- `motivo_do_modulo` já rotula ambos os módulos de ausência como “Ausência”. Nunca usar assunto, título, descrição, subcategoria ou contexto do chamado como texto da Pessoa. O escritor de ausência preenche esses campos com informação privada. `app/chamados/catalogo/modulos.py:204-221`, `app/ponto/services/ausencia.py:977-1006`.
- `RespostaParaTela` lê decisão vigente, com `respondida`, `respondida_em` e `validada_em`. Excluir `resposta_colab` e `resposta_display`, inclusive de atributos HTML. Com decisões prefetched, não faz consultas por pergunta. `app/chamados/services/apresentacao_resposta.py:18-54`, `app/chamados/models.py:5035-5061,5161-5174`.
- `anotar_para_o_admin` apenas anota o objeto carregado e lê registros. Os escritores são `registrar_chegada` e `registrar_exibicao`, com `bulk_create` e `update`, proibidos nesta tela. `app/chamados/services/pergunta_no_aparelho.py:28-88`.
- Estimativa estática: cabeçalho 4–6 consultas, detalhe de dia com retratadas 7–11, exigência por pergunta em lote 9–10, perguntas candidatas 3 e anotação 1. C6 em lote pode acrescentar consultas. Teto existente do calendário 55. Total HTTP e latência efetiva [nao verificado]. `app/colaboradores/services/ficha.py:117-149`, `app/ponto/turnos.py:3131-3252`, `app/escala/alimentacao.py:54,111`, `app/chamados/veredito_lavrado.py:151`, `app/chamados/services/tarefa_do_dia.py:504-518`, `app/core/tests/test_selo_performance.py:260`.

## 29/12 03:29 · sessao 4c129aa25e62 · - · - · origem=Ronald (tmux)

- O calendário usa `contexto_calendario`, com janela controlada de 14 dias ou mês civil. A sentinela `NAO_PERGUNTADO` conserva o julgamento D4 e as marcas de chamados, dispensando a consulta destinada às ações do espelho. `app/colaboradores/services/calendario.py:353-425,638-662,775-819,945-1057`.
- A legenda deve ler `status` pelo filtro existente `rotulo_do_status`. Omitir `ausencia.label`, `ausencia.rotulo_curto`, `ausencia.icone`, `palavra_dia`, `recusa_precedencia` e textos de procedência das batidas. A indicação complementar de falta usa o booleano `ausencia.falta`, já julgado pelo catálogo. `app/colaboradores/services/calendario.py:883-893,945-964`, `app/core/templatetags/hasner_filters.py:9-14`.
- Parametrizar as três consultas de marcas do calendário pelo universo autorizado, controlando também a pertença do pai agrupador antes de mostrar seu número. `app/colaboradores/services/calendario.py:641-662`, `app/chamados/models.py:904-926`.
- Para casos mensais, acrescentar um modo de lista mínima a `montar_chamados_fio`, antes dos carregamentos de cartões e followups. Usar `dias_do_fato` sobre chamados com célula carregada e filtrar pelas datas devolvidas. `app/chamados/services/fio.py:576-599`, `app/chamados/juizes.py:197-253`.
- O assunto seguro pode vir de `motivo_do_modulo`, que classifica inclusive férias e ausência enviada pelo colaborador como **Ausência**. `app/chamados/catalogo/modulos.py:204-221`.
- O histórico de um caso autorizado vem de `historico_do_chamado`. Os eventos de nascimento, fio, estado, resposta, validação e materialização contêm textos sensíveis no campo `rotulo`. Projetar rótulos genéricos pelo campo `tipo` e respeitar `em`, sem apresentar as descrições. Preservar indicação de corte pelo teto de eventos existente. `app/chamados/services/historico.py:69-117,147-160,185-194`.
- Para o titular, o universo autorizado de chamados vem de `chamados_do_colab`, que inclui comuns antigos e arquivados. O fio completo administrativo mantém a visão de todos os chamados da pessoa. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/fio.py:576-599`, `app/chamados/views.py:771-790`.
- Teto proposto para a fixture do mês de uma pessoa de 80 consultas de produto, histórico isolado de 20. A casa guarda teto de calendário 55, mas há custos sensíveis aos dias batidos e aos fatos legados da pessoa. A comparação entre equipes de 1 e 100 deve preservar os dados da pessoa examinada. `app/core/tests/test_selo_performance.py:260,283-288`, `app/colaboradores/services/calendario.py:825`, `app/chamados/juizes.py:146-178`. Valores efetivos [nao verificado].

## 29/12 03:29 · sessao a4fe456f02db · - · - · origem=Ronald (tmux)

**Perguntas de lei: 0.** O corte x_1 e sua emenda x_7 determinam a visibilidade, o sigilo e a leitura exclusiva. CLAUDE.md:197-207, app/docs/CORTES.md:3521-3529, app/colaboradores/mixins.py:348-364.

- O fio da gestão mostra todos os chamados da pessoa. O departamento restringe ações, não a visualização. Na nova tela, restringir ao recorte e aplicar `chamados_do_colab` quando o alvo for o próprio titular. app/chamados/views.py:771-795, app/chamados/utils.py:76-80.
- As portas legadas do chamado e do modal gravam leitura. Consumir diretamente os serviços. app/chamados/views.py:250-255,993-1001.
- O calendário tem teto existente de 55 consultas, com acréscimo de até 20 por dia pendente. O limite das novas portas precisa considerar esse caminho. app/core/tests/test_selo_performance.py:260,285-288,477-493.
- Voltar deve usar URL do posto obtida pelo recorte. O componente comum esconde o link com `app=1`, parâmetro desnecessário após o carimbo. app/templates/core/_voltar.html:6-11, app/core/utils.py:84-94.
- O teste da casa usa navegador real ligado ao Client Django, executa callbacks e verifica ambas as cascas a 375 px. app/core/tests/navegador_com_portas.py:111-159, app/core/tests/test_smoke_contas_setores.py:125-155.
- A legenda de ausência também deve excluir o desenho específico do tipo, que hoje distingue falta, férias e atestado. app/docs/LEIS-UI.md:154-172, app/templates/colaboradores/partials/_calendario_grade.html:110.
- A ressalva de gravação dos lembretes comuns está em app/docs/CORTES.md:3181.
- O AVISO deve indicar Contas e setores → CAMPO → vincular pessoa → Gestão de campo → atribuir postos → abrir Gestão com login pessoal. app/core/urls.py:47-53, app/api/painel_do_app.py:58-60.

## 29/12 03:28 · sessao 598c20c8b374 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit cb4b31222fe20adfe4ebccf35d142d3c0aefd323 | proximo: corrigir encaixe da senha | onde: app/core/observ.py:117

**Bloqueio — abertura de cliente novo**

- O POST em `/painel/novo/` conserva o usuário autenticado do esquema público no contexto da trilha. Durante o bootstrap, `marcar_conta_criada(admin, None)` recupera esse autor público e tenta gravá-lo no tenant. app/tenants/views.py:43, app/tenants/bootstrap.py:40, app/core/middleware.py:106, app/core/observ.py:117.
- Reprodução: provisionar pelo painel com um superusuário público cujo identificador inexista no tenant novo. A FK impede a conclusão do bootstrap. Se o identificador coincidir, a trilha atribui o ato à conta errada. app/core/models.py:359, app/core/credenciais.py:353, app/tenants/bootstrap.py:26.
- Teste que falharia: `test_novo_post_provisiona`, passando pelo middleware real e exigindo criação concluída com autoria correta. O teste atual chama diretamente a view. app/tenants/test_control_plane.py:36. Execução [nao verificado].

**Pontos conferidos**

- T1.1 fechado. O admin exclui `is_active` dos campos editáveis em preparação, inclusive para superusuário. Preserva a edição das demais contas e dispensa a consulta no public. app/core/admin.py:150.
- As demais portas de reativação de contas de gestão passam pela recusa de preparação. Outra porta de ativação não identificada na cópia. app/core/views_usuarios.py:366, app/core/credenciais.py:457, app/colaboradores/services/contas_setores.py:408.
- T1.2 fechado. As duas travas usam `no_key=True`, preservando a ordem por identificador e eliminando o conflito com a FK da trilha descrito em x_1. app/core/credenciais.py:82,88.
- A exclusão continua delegada ao Django. A alteração de nome conserva a trava de nomes. Dependência adicional da trava forte ou corrida durante exclusão [nao verificado]. app/core/admin.py:184,224,232.
- Os REDs atacam os defeitos pedidos. O primeiro verifica a ativação indevida pelo POST; o segundo força a espera cruzada e propaga erro de banco. app/colaboradores/tests/test_contas_setores_escritor.py:458,661.
- A dispensa nova de autor está restrita à criação sem request. A marca da troca permanece dentro da criação atômica. app/core/credenciais.py:329,341,349.

**Fila**

- Dono: construtor T1. Permanece a concentração de regras de apresentação na view. app/core/views_contas_setores.py:43,183,262,301.

Execução dos testes e ocorrência em produção [nao verificado]. [nao verificado]

## 29/12 03:28 · sessao 7c29639f424a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | commit 8f3b693e49e501499ccea39abb157f49e2ab1f6a | proximo: decisão sobre regressão | onde: app/core/observ.py:119

**B1 — Marca corrigida, regressão na autoria da trilha.**

- O bootstrap grava a marca na mesma transação, pelo escritor existente, sem substituir a senha digitada. app/tenants/bootstrap.py:26-40; app/core/credenciais.py:271-298.
- **Bloqueio:** autenticar um superusuário no public → POST `/painel/novo/` → entrar no schema do cliente → registrar a criação. O escritor recupera implicitamente o autor da requisição pública e grava sua chave na auditoria do tenant. Havendo coincidência de identificadores, atribui a criação à conta errada. app/tenants/views.py:43-62; app/core/middleware.py:105-110; app/core/observ.py:112-152; app/core/models.py:359.
- Sem identificador correspondente no tenant, há risco de falha da chave estrangeira. Ocorrência efetiva [nao verificado].
- **Teste que falharia:** estender `test_novo_post_provisiona` para passar pelo middleware real e exigir autoria de sistema na trilha. O teste atual chama diretamente a view, deixando esse percurso descoberto. app/tenants/test_control_plane.py:36-45; app/tenants/tests.py:140-141.
- A guarda do login pessoal foi preservada. A dispensa da marca e do carimbo no public permanece conforme x_2. app/core/credenciais.py:277-287; app/core/signals.py:82-88; app/colaboradores/mixins.py:271-280.

**B2 — Fechado.**

- Falha na auditoria desfaz a alteração nos dois sentidos. A tela informa falha na ação. app/core/credenciais.py:373-383; app/core/observ.py:110-152; app/templates/core/config/usuarios_ad.html:247-248.
- O único chamador encontrado na cópia é a ficha antiga. app/core/views_usuarios.py:369.
- O teste exige reversão tanto no bloqueio quanto na reativação. app/core/tests/test_u3c_ficha_acoes.py:39-52.

**Teto de testes** [nao verificado]

- Nenhuma conferência retirada na volta. As condensações preservam as condições verificadas e acrescentam os casos de bootstrap e reversão do bloqueio. app/core/tests/test_senha_da_conta_de_gestao.py:68-303; app/tenants/tests.py:138-144; app/core/tests/test_u3c_ficha_acoes.py:39-52.
- Saldo exato de 550 linhas e identidade Git independente [nao verificado].

## 29/12 03:27 · sessao c76bea8becc8 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | fila 0 | commit 4c27bd3df667314952915752219f1a4516c0a537 | proximo: suíte inteira no topo do comboio | onde: app/colaboradores/services/contas_setores.py:27

1. **Importações corrigidas.** `Praca` e `LigacaoConta` estão importados na própria peça, resolvendo os dois `NameError` de x_1. `app/colaboradores/services/contas_setores.py:27,117,326`.

2. Nenhuma outra referência nova ou alterada sem definição ou importação identificada na leitura estática da peça. `app/colaboradores/queries.py:15`, `app/colaboradores/services/estrutura.py:11`, `app/colaboradores/views.py:28`, `app/core/admin.py:43,52`, `app/core/atos_de_gestao.py:28`, `app/core/views_painel_campo.py:16`, `app/core/views_usuarios.py:18`.

3. **Sem ciclo novo.** Os modelos estão definidos no próprio módulo de modelos. O caminho por `estrutura` e `cobertura_setor` também não retorna ao escritor de Contas. `app/colaboradores/models.py:177,670`, `app/colaboradores/services/estrutura.py:16`, `app/colaboradores/services/cobertura_setor.py:15`, `app/core/observ.py:7`.

4. O encaixe da correção da peça inferior não introduz ciclo de importação. `app/tenants/bootstrap.py:11`, `app/core/credenciais.py:47,51,70`.

Identidade Git independente da cópia e execução dos testes nesta leitura [nao verificado]. [nao verificado]

## 29/12 03:23 · sessao 8d5709c1b5f6 · ESCALA-BOTAO-ADMIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: fechar mapa, censo e prova da medida antes da tela | onde: CLAUDE.md:263 [nao verificado]

**DIVERGENCIA:** nenhuma comprovada contra a lei viva. As emendas da Central são suficientes. app/docs/LEIS.md:749-750; x_1_aval.txt:11.

**OBSERVACAO**

1. O juiz novo está expressamente autorizado. Manter a frase literal no CORTES e o contrato de entrada da conta. CLAUDE.md:74-76; .claude/skills/cura-e-selos/SKILL.md:15.
2. O BACKLOG fornecido ainda omite a exceção da col592 cuja escala tenha sido trocada. app/docs/BACKLOG.md:2953 (x_5).
3. Preservar as exclusões do botão, as permissões individuais das ações e o quadro fora dos casos e contadores. x_1_aval.txt:5-7; app/chamados/services/resolver.py:288-322.
4. A gaveta já admite pessoa sem caso. Aplicar e Folgas têm predicados existentes que devem ser reutilizados. app/chamados/views_resolver.py:328-394; app/escala/services/cadastro_realidade.py:970-1013.
5. A mediana de 1,8 ms esconde um máximo de 2.939,8 ms. Medir a abertura do espelho antes de decidir pelo carregamento separado. x_7_medida_em_producao.txt:12; x_1_aval.txt:8.
6. Smoke nas duas cascas também para JS próprio, service worker ou template base. Feedback acima de um segundo e leitura final conforme a classificação da obra. .claude/skills/front-ui/SKILL.md:15-17; app/docs/LEIS-UI.md:56; .claude/skills/cura-e-selos/SKILL.md:55-57.

**NAO VERIFICADO:** registro dos quatro documentos novos, pouso efetivo da parte (1), código da sonda e sua identidade com a futura função. [nao verificado] [nao verificado]

**0.** Resolvida quanto ao limite de entrada. São 94 códigos distintos, acima de 10 e abaixo de 130, com col592 acesa e col219 apagada. x_7_medida_em_producao.txt:2-14; CLAUDE.md:268.
As observações anteriores entraram em sua maior parte. Restam os complementos acima e a comprovação dos dias afetados e da competência anterior exigida pela ENTRADA-DE-OBRA. CLAUDE.md:263-268. [nao verificado]

**3.** A saída confirma o mínimo de 8 dias, o limiar superior a 20% e os dois controles nominais. x_7_medida_em_producao.txt:2-7.
As fontes indicadas são compatíveis com o aval. app/ponto/turnos.py:3351-3387; app/core/feriados.py:135; app/escala/regua_defesa.py:393.
A janela exata de 56 dias, o reinício pela vigência, o desvio superior a uma hora em qualquer ponta e todas as exclusões não podem ser certificados pela saída agregada. Os sete excluídos aparecem agrupados como “intermitente ou sem tipo”. x_7_medida_em_producao.txt:2-4. [nao verificado]

## 29/12 03:22 · sessao f11ece87438f · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 8, teste 25 | proximo: Code provar RED-CERTO | onde: app/core/views_contas_setores.py:128

**Cura**

- `_equipe` inclui superusuários sem marca de equipe. `app/core/views_contas_setores.py:128`
- Um único ouvinte impede a segunda confirmação durante a gravação e exibe o aviso solicitado. `app/static/js/contas-setores.js:1`
- O ouvinte atende também à gaveta das contas. `app/templates/core/config/contas_setores.html:56`

**Mutantes para o RED**

- R1. Remover `| Q(is_superuser=True)` em `app/core/views_contas_setores.py:128`. Deve falhar a asserção de autoria em `app/core/tests/test_contas_setores_atividades.py:232`.
- R2. Apagar o ouvinte das linhas 1–6 de `app/static/js/contas-setores.js`. Deve falhar a asserção de confirmação bloqueada em `app/core/tests/test_smoke_contas_setores.py:387`.

O controle da resposta aposentada foi preservado. `app/core/tests/test_smoke_contas_setores.py:399`

**Conferência pendente**

Sintaxe Python e `git diff --check` conferidos. Suíte, navegador, RED e mutantes [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

## 29/12 03:16 · sessao 5aeba24f3c59 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 78 de 90, teste 263 de 150 | proximo: sessão conduzir RED-CERTO e conferir o excedente | onde: app/core/tests/test_supervisao_campo.py:247

## Entrega

O produto corresponde ao x_7 com os três acertos solicitados. Os testes passaram de 300 para **263 linhas adicionadas**, ficando 113 acima do teto. [nao verificado]

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| views_supervisao_campo.py | 19 | |
| views_painel_campo.py | 5 | |
| atos_de_gestao.py | 7 | |
| Templates e rotas | 47 | |
| test_supervisao_campo.py | | 142 |
| test_smoke_supervisao_campo.py | | 90 |
| test_painel_campo.py | | 28 |
| test_painel_campo_externo.py | | 0 |
| test_smoke_painel_campo.py | | 3 |
| **Total** | **78** | **263** |

Contagem efetiva por `git diff --numstat` contra a BASE `9dcc1abbdd242ba4a43409f7e207984e34b18761`. Nenhuma linha adicionada de teste ultrapassa 160 colunas.

## Decisões

| Decisão | Sítio |
|---|---|
| D-1. Guardas de leitura, edição, POST e CSRF | `app/core/views_painel_campo.py:89,157`, `app/core/views_supervisao_campo.py:92,175` |
| D-2. Universo de supervisores | `app/core/views_supervisao_campo.py:48-72` |
| D-3. Motivo único e marca vermelha | `app/core/views_supervisao_campo.py:65`, `app/templates/core/partials/_supervisores_linha.html:2` |
| D-4. Código Campo carregado em lote | `app/core/views_supervisao_campo.py:57-64` |
| D-5. Gaveta e elegibilidade | `app/templates/core/partials/_supervisor_gaveta.html:2-26` |
| D-6. Destinos elegíveis | `app/core/views_supervisao_campo.py:92`, `app/core/views_painel_campo.py:167`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221` |
| D-7. + Supervisor | `app/templates/core/partials/_supervisores_quadros.html:28` |
| D-8. Busca de postos e Histórico | `app/core/views_supervisao_campo.py:30`, `app/core/views_painel_campo.py:93-106` |
| D-9. Soltar na linha | `app/templates/core/partials/_supervisores_linha.html:9`, `_supervisores_script.html:368` |
| D-10. Soltar na gaveta | `app/templates/core/partials/_supervisor_gaveta.html:35-42` |
| D-11. Confirmação | `app/templates/core/partials/_supervisores_script.html:332-343` |
| D-12. Escritor de postos | `app/core/views_supervisao_campo.py:153-172` |
| D-13. Respostas e fotografia vencida | `app/core/views_supervisao_campo.py:163-169` |
| D-14. Desfazer condicionado à origem | `app/core/views_supervisao_campo.py:148,168` |
| D-15. Atualização e releitura | `app/templates/core/partials/_supervisores_script.html:195-203,264-277,321-327` |
| D-16. Recusas | `app/core/views_supervisao_campo.py:103-124,153-187` |
| D-17. Travas | `app/core/views_supervisao_campo.py:159-164`, `app/colaboradores/services/estrutura.py:212-244` |
| D-18. Autoria histórica | `app/core/atos_de_gestao.py:615-637` |
| D-19. Código de cada ato no HTML e PDF | `app/core/atos_de_gestao.py:715-721`, `app/core/views_painel_campo.py:203-205` |
| D-20. Retirada das portas antigas | `app/core/urls.py:56-65` |
| D-21. Reutilização das autoridades existentes | `app/core/views_supervisao_campo.py:57-69,168,181` |
| D-22. Preparação centralizada de Campo | `app/core/tests/test_supervisao_campo.py:41-53`, `app/core/tests/test_painel_campo.py:66` |

## RED-CERTO

Os dez casos estão escritos ou incorporados aos testes existentes. A execução dos RED e dos mutantes permanece **[nao verificado]**. [nao verificado]

| RED | Mutante literal | Testemunha |
|---|---|---|
| R5-01 | `especie='campo'` → `especie='interna'` | `test_supervisao_campo.py:247` |
| R5-02 | Inserir `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` em `supervisores` | `test_supervisao_campo.py:264-282` |
| R5-03 | Retirar `if not carga['motivo']` da lista JSON | `test_supervisao_campo.py:208` |
| R5-04 | Repor `_desligar_a_vista` e sua chamada após mover os postos | `test_supervisao_campo.py:595` |
| R5-05 | Trocar `(None if motivo else ato)` por `ato`, ou ignorar `motivo` no ramo de restauração | `test_supervisao_campo.py:613-618,658-659` |
| R5-06 | Retirar a recusa `_GANHOU_POSTO` | `test_supervisao_campo.py:666` |
| R5-07 | Repor a busca no + Supervisor ou a rota `supervisao_campo_ligar` | `test_supervisao_campo.py:440-456` |
| R5-08 | `ato = solto ? null : feito.ato` ou usar `campos.supervisor` no lugar de `campos.destino` em Soltar | `test_smoke_supervisao_campo.py:743,1619` |
| R5-09 | `conta = contas_por_pk[atos[0]['conta']]` dentro da iteração dos atos | `test_painel_campo.py:286-303` |
| R5-10 | Trocar a guarda de edição por `gestao_campo` ou retirar `@csrf_protect` | `test_supervisao_campo.py:704,723` |

R5-02 compartilha a preparação do R5-01. R5-05 reutiliza a transferência do R5-04 e o caso de reativação do posto. R5-09 estende a prova existente de troca de titular.

## Excedente de testes [nao verificado]

Não consegui atingir 150 linhas preservando os RED e os casos vigentes.

Para chegar aritmeticamente a 150 retirando 113 linhas da entrega atual, este seria um corte exato, **não realizado**. Os números abaixo identificam as linhas adicionadas.

| Arquivo e linhas | Quantidade | Prova comprometida |
|---|---:|---|
| `test_smoke_supervisao_campo.py:18,24,80–84,480–489` | 17 | Preparação compartilhada e releitura |
| `test_smoke_supervisao_campo.py:190,198–202,205–209,212–213,216,227–229,744–745,755,763–764,766,771–774,776` | 28 | R5-08, Soltar na linha, cancelamento, recorte e bloqueio posterior |
| `test_smoke_supervisao_campo.py:257,260–262,1628,1630,1634–1635,1637` | 9 | R5-08, transferência, gaveta e Desfazer |
| `test_smoke_supervisao_campo.py:432,566,691,702,733,738,885–886,890,920–922,924,933,937–939,955–956,959–961,1288,1447,1455,1472,1476,1526–1527,1593,1595,1598,1854–1855,1857–1858` | 36 | Regressões de Histórico, foco, praças, permissões, motivos e gavetas |
| `test_painel_campo.py:146,170,173,275,287–289,293,296,298–303,355,359,414,652,729,808,822,828` | 23 | R5-09, última atividade, PDF e consultas em lote |
| **Total** | **113** | |

## Censo e conferências

- As rotas de busca geral e ligação, seus manipuladores, seletores e leitores de contas livres foram retirados. A busca estática pelos nomes aposentados em `app/` e `bin/` voltou vazia. `app/core/urls.py:56-65`
- Os escritores de postos e de contas continuam nas origens existentes. `app/colaboradores/services/estrutura.py:168-244,434-520`, `app/colaboradores/services/contas_setores.py:315-411`
- `git diff --check` e a análise sintática por AST dos Python alterados passaram.
- Suíte, mutantes, Chromium, concorrência, bateria e verificação final **[nao verificado]**. [nao verificado]

## AVISO AO RONALD

1. Abrir Contas e setores, selecionar Campo, criar CAMPO01, escolher a praça e atribuir a pessoa. `app/core/urls.py:46`
2. Abrir Gestão de campo, selecionar a pessoa e dar os postos. `app/core/views_supervisao_campo.py:135`
3. Entrar no aplicativo pelo login pessoal e abrir Gestão. `app/core/views_gestao_campo.py:9`, `app/api/painel_do_app.py:58`
4. Conferir as duas ordens de bloqueio. Se o login pessoal for superusuário, esse acesso não prova a ligação Campo. `app/colaboradores/mixins.py:351-362`

A sessão ainda deve registrar a ENTRADA-DE-OBRA no RELATO, o futuro login CAMPO no BACKLOG e comparar os 216 postos ativos, cinco com dono e um dono distinto, imediatamente antes e depois do pouso. `x_1_corte.txt:3,7`, `x_6_producao.txt:7-9`. Resultado após o pouso **[nao verificado]**. [nao verificado]

## 29/12 03:15 · sessao 7b6cf67ecc3b · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: verde | produto saldo -1, teste saldo 0 | proximo: certificar RED-CERTO pelo Code | onde: app/relatorios/cartao_pela_celula.py:439

### O que mudou

- Cartão livre recalculado somente quando há falta retirada por abono, preservando a multiplicidade das datas. `app/relatorios/cartao_pela_celula.py:439`
- Rateio da palavra condicionado à vigência da empresa na data efetivamente apresentada. `app/ponto/services/dia_decidido.py:557`
- Exceção por empresa permanece vazia. `app/folha/export.py:127`
- Asserções do controle entre competências preservadas. `app/folha/tests/test_falta_coberta_por_abono.py:181`

### Mutantes a plantar

| RED | Defeito a plantar | Falha esperada |
|---|---|---|
| R1 | Restaurar a conversão das datas em `set`. | Perde a parcela repetida em D+2. `app/folha/tests/test_falta_coberta_por_abono.py:178` |
| R2 | Restaurar a entrada no ramo por `alcancados or`. | Imprime zero falta onde deveria imprimir uma. `app/folha/tests/test_falta_coberta_por_abono.py:173` |
| R3 | Retirar a condição `_falta_alcancada` do rateio. | Palavra histórica imprime 8h em vez de 24h. `app/folha/tests/test_falta_coberta_por_abono.py:117` |

### Conferência

Sintaxe dos três arquivos válida e `git diff --check` limpo. Diff limitado aos três arquivos autorizados, sem commit. [nao verificado]

Execução dos RED, mutantes, suíte, controle entre competências e impacto em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/relatorios/cartao_pela_celula.py:439, testemunha=_parcelas_de_falta e _falta_alcancada, RED=app/folha/tests/test_falta_coberta_por_abono.py, quem-mais-le=cartão PDF, espelho e calendário, juizes novos=0, padrao=Single Source of Truth.

## 29/12 03:13 · sessao 3b5d3a52c57c · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit f635c07ad2bb5d0991012953ca9b09635facf016 | proximo: seguir a fila do aval | onde: app/folha/services/rescisao_txt.py:169

### Os três casos

- **(1) Fechado enquanto o dia antigo permanece gravado.** A comparação usa mês e ano, independentemente do nome da empresa ou da forma de transferência. Recusa com a data e retorna sem linhas. `app/folha/services/rescisao_txt.py:153-173`
- **(2) Fechado.** Abrange HE, folga trabalhada, noturno, intrajornada e dobra. Ciência administrativa posterior à conta recusa quando existe parcela positiva. `app/folha/services/rescisao_txt.py:62-75`
- **(3) Fechado para o retrato e a apuração de furo descritos em x₂.** A testemunha é o ajuste criado junto dos dias. Retrato e apuração de furo podem adiantar o carimbo diário. Ajuste ausente, retratado ou temporalmente incompatível perde valor de prova. `app/ponto/services/dia_pago.py:367-382,604-616,745-750` · `app/folha/services/rescisao_txt.py:30-44,174`
- Autorização posterior com HE antiga positiva recusa. Sem HE positiva, permanece o informativo explícito da autorização excluída. `app/folha/services/rescisao_txt.py:76-98`
- Todas as recusas impedem a emissão. `app/folha/services/rescisao_veredito.py:221-222` · `app/folha/services/rescisao_emissao.py:84-85`

### Fila — quatro achados

1. **Origem apagada pela relavratura.** Após a troca pelo cadastro e a mudança de corte, recalcular a competência antiga pode apagar o dia já pago. A competência nova conserva sua linha e perde-se a testemunha da duplicação. `app/colaboradores/views.py:1602,1631` · `app/ponto/views.py:1280` · `app/ponto/services/dia_pago.py:381-382`  
   O teste de origem precisaria alcançar essa sequência, cuja remoção da linha antiga já está demonstrada no teste vizinho. Existência dessa sequência em produção [nao verificado]. `app/folha/tests/test_rescisao_txt.py:403-419,495-496`

2. **Carimbo pode mentir por concorrência.** O recálculo manual pode ler a decisão antiga, sobreviver à gravação da decisão nova e publicar depois dela, inclusive sobrescrevendo a relavratura correta. A prova registra o instante da escrita. `app/ponto/views.py:1280` · `app/ponto/motor_calculo_v2.py:1655-1679` · `app/ponto/services/fechamento.py:1007-1011,1124,1470` · `app/ponto/models.py:385`  
   Um RED de C3 com essa ordem de execução exigiria recusa e encontraria carimbo aparentemente válido. Ocorrência em produção [nao verificado]. `app/folha/tests/test_rescisao_txt.py:547-563`

3. **Recusa conservadora de noturno legítimo.** Ciência inicial posterior à conta pode prender uma pessoa com adicional noturno devido. Refazer a conta pode resolver se houver sucesso. Repetir a mesma decisão retorna sem recalcular. `app/folha/services/rescisao_txt.py:63-75` · `app/ponto/portas/he.py:226-239` · `app/ponto/views.py:1280`  
   Incidência real [nao verificado].

4. **Autorização legítima com testemunha perdida.** Retratar o ajuste pode eliminar a prova de uma conta correta. O teste demonstra essa recusa. A orientação de conferir o acerto não garante a recuperação da prova. `app/folha/tests/test_rescisao_txt.py:564-578` · `app/folha/views_rescisao.py:94`  
   Incidência real [nao verificado].

### Porta, mensal e testes [nao verificado]

- A porta devolve as mesmas datas numa fotografia estável, inclusive decisão revogada ou projetada. Dia sem decisão gravada devolve vazio. `app/ponto/portas/he.py:153-157` · `app/ponto/models.py:1315-1319` · `app/folha/tests/test_rescisao_txt.py:438-460`
- O caminho mensal permanece preservado pelo diff fornecido. Há guarda de igualdade literal dos bytes de um exemplo. Igualdade geral [nao verificado]. `app/folha/views.py:312,337` · `app/folha/tests/test_rescisao_txt.py:498-505`
- As três frases identificam o problema em linguagem compreensível e apresentam a data. As limitações dos remédios estão na fila acima. `app/folha/views_rescisao.py:92-94,110-116`
- Os REDs mordem os defeitos anteriores pelos motivos esperados. O vizinho do retrato ganhou ajuste criado pela lavratura real, preservando as expectativas monetárias. `app/folha/tests/test_rescisao_txt.py:484-496,547-594` · `app/folha/tests/test_rescisao_gaveta_he.py:86-126`

**Limite da conclusão:** nenhum dos quatro achados novos tem incidência demonstrada no dado de produção fornecido. Pelo aval, ficam na fila. Execução independente dos testes e identidade do commit [nao verificado]. [nao verificado]

## 29/12 03:12 · sessao a835cece2fbb · ESCALA-BOTAO-ADMIN · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 6 | proximo: corrigir o portão da medida e seguir | onde: CLAUDE.md:263

**DIVERGENCIA**

1. O aval diz «até 114 colabs» e o plano condiciona a construção somente aos limites do item (4). A ENTRADA-DE-OBRA exige medir pessoas, dias, competência anterior e encerrar abaixo de 10 afetados sem dinheiro exportado errado. Correção mínima: acrescentar essa condição à medida antes do construtor. CLAUDE.md:263-268.

**OBSERVACAO**

1. As emendas da Central são suficientes. O aviso individual respeita a lista única, não altera a pontualidade nem transfere decisão ao colaborador. app/docs/LEIS.md:90,118,124; x_1_aval.txt:11.
2. O corte autoriza expressamente o novo juiz. A frase literal precisa constar no CORTES.md antes da construção. CLAUDE.md:74-76; bin/tests/test_juiz_novo_tem_corte.sh:39-44.
3. Medir somente depois do pouso da parte (1) da DIA; entregar todos os códigos acesos. No BACKLOG fornecido falta a exceção da col592 cuja escala tenha sido trocada. x_1_aval.txt:6,8; app/docs/BACKLOG.md:2953 (anexo x_5).
4. Preservar o teto de duas voltas, a saída reduzida expressamente autorizada e a prova final de igualdade da lista e dos totais. x_1_aval.txt:9,14.
5. Incluir mapa, censo, volta intermediária e leitura final pelo Codex se mão dupla. CLAUDE.md:150-153; .claude/skills/fila-e-dossie/SKILL.md:32-35; .claude/skills/cura-e-selos/SKILL.md:55-57.
6. Se tocar JS compartilhado ou casca, smoke nas duas cascas. Botões somente com ação permitida e feedback quando demorar mais de um segundo. .claude/skills/front-ui/SKILL.md:15-17; app/docs/LEIS-UI.md:39,56.

**NAO VERIFICADO**

- Registro novo nos quatro documentos, pouso da parte (1) da DIA, quantidade real de acesos, situação das col592 e col219 e desempenho em produção. [nao verificado] [nao verificado]

**3. Contas existentes**

- Nenhuma das contas examinadas tem o critério completo do aval.
- Termômetro: `diagnostico_regua`, janela padrão de 30 dias, mínimo 8, estabilidade de 80%, desvio da entrada mediana superior a 60 min. C7 apenas lê sua lavra. app/escala/regua_defesa.py:96-118,205-210; app/escala/services/cadastro_realidade.py:377.
- A7: cinco dias com deslocamento de mesmo sentido, entre 45 e 600 min, pelas lâmpadas da ata. app/ponto/services/esmeril_espelho.py:159-177.
- C2: duração líquida média contra jornada declarada. C12: diferenças publicadas pelo motor. app/escala/services/cadastro_realidade.py:270-322,447-467.
- Propositor: `medir_padrao` já fornece entrada e saída modais dos turnos fechados. `propor_escala` procura template compatível. app/escala/detector_proposta.py:58-109,156-196.
- Fonte indicada: `CargaDaJanela.celulas_de` e `.turnos`, já usadas pelo calendário. app/colaboradores/services/calendario.py:428-449,529-548.
- Juízes complementares: `marcos_do_dia`, `eh_dia_trabalho`, `vinculo_do_dia`, `feriados_do_colab` e `distancia_do_marco`. app/escala/models.py:1336,1365; app/escala/alimentacao.py:240; app/core/feriados.py:135; app/escala/regua_defesa.py:393.

**4. Calendário**

- Mesmo calendário na ficha, painel lateral, troca de plantão e destinos de calendário da Folha e dos chamados. app/templates/colaboradores/detalhe.html:215; app/templates/colaboradores/partials/painel_colaborador.html:186; app/templates/ponto/partials/_troca_de_plantao.html:46; app/folha/portas_retencao.py:34; app/chamados/services/tarefa_do_dia.py:959.
- Proibido na gaveta da Resolver, já identificada por `na_gaveta`. app/chamados/views_resolver.py:377-378; app/colaboradores/views.py:2281.
- Colaborador, PDF e app têm caminhos próprios, onde o botão também fica ausente. app/ponto/views.py:100-128,213; app/relatorios/services.py:51-71; app/api/views.py:1332-1373.
- A trava da Resolver exige gestor e `ver_saude_sistema`. app/chamados/views_resolver.py:40-43.

**5. Gaveta sem caso**

- Sim. `resolver_pessoa` aceita o ID da pessoa sem exigir chamado. Responde o fragmento HTML com «Nenhum caso em aberto neste filtro», zero casos e próximo vazio. app/chamados/urls.py:32; app/chamados/views_resolver.py:328-394; app/templates/chamados/partials/_resolver_pessoa.html:46; app/chamados/services/resolver.py:389.
- Lista e totais contam casos vivos reais. O token pode conter casos de outros lados e motivos, mesmo quando o filtro atual está vazio. app/chamados/services/resolver.py:198-209,288-322; app/chamados/views_resolver.py:217-233,269.
- Falta ligar a entrada externa à abertura da gaveta na página Resolver. Hoje o clique nasce da linha da lista. app/templates/chamados/resolver.html:87; app/templates/chamados/partials/_js_resolver.html:315.

**6. Portas**

- **Aplicar:** `aplicar_proposta_da_lista`, POST, gestor, sem recorte por posto, empresa visível e `botao_da_proposta == 'aplicar'`. app/escala/views.py:817-846.
- **Vincular:** tela exige `editar_cadastro`; POST `vincular_escala` exige `editar_escalas` e passa por `julgar_vinculo`. app/colaboradores/views.py:38-41,490-531.
- **Folgas:** `plano_folgas` exige `ver_escalas`; toggle e aplicação exigem `editar_escalas`, respeitando o recorte de acesso. app/escala/views_plano_folgas.py:28-65,149-152,196-199. Folga desmentida no 6x1 corrige a folga pela regra END-L2. app/docs/CORTES.md:866.

## 29/12 03:12 · sessao dd5a22f4cd6d · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit 77526065ae75c36da683c0e196977471b698f314 | proximo: corrigir T2 e repetir a prova | onde: app/core/views_contas_setores.py:128

**Bloqueios**

1. **Atividades omite atos de superusuário sem marca de equipe.** Pelo `/admin/`, retirar a marca `is_staff` de um superusuário ativo e sem setor. Com a sessão dele, abrir Contas e setores pelo endereço, emprestar Folha e consultar Atividades. O empréstimo grava com trilha, mas o autor fica fora da consulta de Atividades. A porta que produz esse estado existe. `app/core/admin.py:139-217`, `app/core/views_contas_setores.py:108-131,378-388`, `app/core/atos_de_gestao.py:639`. Falharia o teste de autoria em `app/core/tests/test_contas_setores_atividades.py:225` acrescentando esse percurso.

2. **Segundo ato confirmado pode desaparecer.** Abrir a gaveta de Folha, confirmar empréstimo para SUP, segurar a resposta e confirmar outro empréstimo para TI. Apenas o primeiro botão fica desabilitado. O segundo envio é descartado pela sincronização `drop`, sem chegar à revisão do servidor. `app/templates/core/config/_contas_setores_modulo.html:14-16`, `app/templates/core/_dialogo.html:251-262`. Falharia a extensão do smoke exigindo gravação ou recusa explícita para cada confirmação distinta. `app/core/tests/test_smoke_contas_setores.py:412`.

**Fila**

1. Cobertura aceita conta bloqueada ou em preparação que tenha titular. O aval fornecido não explicita a vedação. Dono da decisão: responsável pela obra. `app/core/views_contas_setores.py:498`, `app/colaboradores/services/contas_setores.py:303-317,543-561`.
2. Atividades apresenta frases que omitem o nível anterior, inclusive na restauração. A fotografia completa está na auditoria. Dono: tela de Atividades. `app/core/atos_de_gestao.py:400-410,625-637`, `app/colaboradores/services/contas_setores.py:171-176`.
3. A oferta dos destinos de cobertura e algumas frases de confirmação são montadas na tela, repetindo condições do escritor. Dono: T2. `app/templates/core/config/_contas_setores_conta.html:48`, `app/static/js/contas-setores.js:54-56`.

**Respostas às demais verificações**

- **Acesso.** GET do módulo e POST dos atos exigem superusuário ativo. Conta comum recebe 404 nas portas válidas, com CSRF válido no POST. `app/core/views_contas_setores.py:108-122,522-525,578-585`.
- **Escritor.** Todos os atos novos passam pelo coordenador existente, com auditoria estrita e transação. `app/core/views_contas_setores.py:528-546,618-626`, `app/colaboradores/services/contas_setores.py:171-193`.
- **Direitos.** As concessões e coberturas permanecem em sombra. `tem_acao` continua consultando as permissões legadas. As respostas das contas reais estão [nao verificado]. `app/colaboradores/mixins.py:334-347`, `app/colaboradores/queries.py:114-156`.
- **Desfazer.** Recupera a fotografia anterior da última alteração, recusa revisão ultrapassada e repetição. `app/colaboradores/services/contas_setores.py:514-532`.
- **Concorrência.** A revisão serializa os escritores. O segundo pedido obsoleto é recusado e nível idêntico não gera nova gravação. `app/colaboradores/services/contas_setores.py:46-53,178-193,471-479`.
- **Proteção.** Contas da equipe, Sistema e Minha equipe não admitem empréstimo. Gestão de campo consta como emprestável no catálogo, conforme x_2. O dono conserva Faz. `app/colaboradores/migrations/0060_contas_e_setores.py:21-25`, `app/colaboradores/services/contas_setores.py:419-440`.
- **Cobertura.** Recusa data ausente, vencida, setor próprio e conta vaga. Na data final deixa de contribuir. Encerrar retira a contribuição e conserva o histórico. `app/colaboradores/services/contas_setores.py:543-573`, `app/colaboradores/queries.py:107-111`, `app/colaboradores/services/cobertura_setor.py:33-38`.
- **Interface.** Rótulos dos atos têm uma palavra. Há tratamento de respostas atrasadas e gavetas aposentadas. Toque físico e texto cortado em 375 px [nao verificado]. `app/colaboradores/services/contas_setores.py:446-458`, `app/static/js/contas-setores.js:92-114`.
- **Virada.** O diff fornecido não contém migration, comando ou promoção, rebaixamento ou bloqueio automático de conta real. Conferência contra o histórico Git [nao verificado].

**Teto e prova.** Pela contagem dos diffs fornecidos, 500 linhas de produto e 519 de teste, dentro dos limites. A cópia não contém `.git`, portanto a confirmação independente do hash e da contagem está [nao verificado]. Nenhuma suíte foi executada nesta leitura. [nao verificado]

## 29/12 03:05 · sessao 002b6869f8a1 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: classe mesma | sobe reduzida | pergunta de lei 0 | onde: CLAUDE.md:230

### 1. Mesma classe?

- **B1 — Sim.** x_2: «Cartão livre ainda tem duas contas». x_3: «Cartão livre perde a multiplicidade». Ambos divergem da fonte financeira no cartão livre. `app/relatorios/cartao_pela_celula.py:439-447`.
- **B2 — Sim.** x_2: «O rateio financeiro e a palavra do dia divergem». x_3: «A palavra do dia ainda pode omitir desconto». `app/ponto/services/dia_decidido.py:485-558`.
- **B3 — Sim.** x_2: «Vigência por empresa incompleta». x_3: «A exceção por empresa depende de preenchimento externo». `app/folha/export.py:126-136`.

### 2. Confronto com o código no ar

- **B1:** antes da obra, o motor contava três dias e o TXT quatro parcelas. A volta introduziu o `set`, reproduzindo a divergência anterior. Há regressão da volta quando havia abono e a primeira versão preservava a multiplicidade. Enquadra-se na divergência entre tela e folha. A sonda registra 0 pessoas e 0 minutos no caso de duas faltas em 12 e 01. Outros descontos sobrepostos e furos sem falta aprovada [nao verificado]. `app/ponto/motor_calculo_v2.py:3038`, `app/folha/export.py:265`, `app/relatorios/cartao_pela_celula.py:445`, x_4, x_6:47.
- **B2:** no ar, a palavra lê exclusivamente a ausência vencedora. Na reprodução, informa 8h quando a folha desconta 16h. Com declaração parcial vencedora, também omite a falta. Ambas são divergências preexistentes, sem regressão nesses casos específicos. Pessoas e minutos em 12 e 01: zero conforme x_6. `app/ponto/services/dia_decidido.py:485-558`, `app/folha/export.py:200`.
- **B2, efeito adicional comprovado:** a volta corrigiu o rateio da palavra sem condicionar a vigência. Em 12, são 3 pessoas, 8 dias e 3.900 minutos descontáveis. Em 11, são 5 pessoas, 15 dias e 7.340 minutos descontáveis cujas palavras também seriam alteradas. Esta última alteração contraria o item (5) do corte. `app/ponto/services/dia_decidido.py:555-557`, x_6:4-21,25-34.
- **B3:** no ar, a falta continua descontando independentemente do momento da entrega. A obra introduz o risco de alterar a conta da competência previamente entregue. A volta oferece a exceção necessária, inicialmente vazia. Em 12 e 01, sete empresas consultadas em cada competência, zero entregues. `app/folha/export.py:126-158,720`, x_5, x_6:23-46.

### 3. DECIDIDO PELA LEI — redução de escopo | contestável

«Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar» e «Lista ao DP [...] aviso simples [...] cabendo, e isso». Abaixo de dez pessoas, sem dinheiro errado exportado naquela classe, aplica-se a saída simples, respeitando os bloqueios. `CLAUDE.md:232-253,268-281`, `app/docs/CORTES.md:918,1088`.

- **B1 — retirar a alteração dos totais do cartão livre.** Preservar a fonte financeira na competência e na lavratura parcial. Retirar a generalização por `alcancados`, `so_motor`, a deduplicação e o acréscimo da palavra histórica. Redução líquida estimada de **13 linhas de produto e 6 de teste**. A multiplicidade no cartão livre fica na lista. `app/relatorios/cartao_pela_celula.py:439-453`, `app/ponto/services/espelho.py:1397-1400`, `app/folha/tests/test_falta_coberta_por_abono.py:171-185`.
- **B2 — retirar a correção global da palavra rateada.** São **3 linhas de produto e 2 de teste**. Preserva-se o rateio financeiro. A palavra dos registros de vários dias permanece como dívida anterior, inclusive os oito dias medidos em 12 sem abono vencedor. `app/ponto/services/dia_decidido.py:555-557`, `app/folha/tests/test_falta_coberta_por_abono.py:117-118`, x_6:25-34.
- **B3 — manter a exceção por empresa.** Zero linhas retiradas. O preenchimento no ato do pouso é cumprimento do item (5) do corte. A guarda e o horizonte já existem no produto. `app/folha/export.py:126-136`, x_1:9.
- **Saldo da redução:** 16 linhas de produto e 8 de teste retiradas. A prova da versão reduzida [nao verificado]. [nao verificado]
- **Dinheiro:** permanece a correção financeira dos dois dias da 12, **440 + 660 = 1.100 minutos**, condicionada às provas do corte. Encerrar a obra deixa esses descontos para tratamento humano. O valor em reais [nao verificado]. `app/folha/export.py:148-158,200-203,228-234`, x_6:30-31.
- Nenhum novo aval necessário para decidir a redução. A lei escrita responde. `CLAUDE.md:198-205,232-236`.

### 4. Portão no pouso e destino da lista [nao verificado]

- Repetir a sonda existente pelas funções reais de cobertura, rateio, palavra e entrega. Conferir multiplicidade, abono parcial, falta de vários dias, os dois dias integrais e todas as empresas. `app/ponto/turnos.py:2817-2834,2872`, `app/folha/export.py:95,200,720`.
- Empresa que entregou antes do pouso entra em `HORIZONTE_FALTA_COBERTA_POR_EMPRESA` com `2027-01`. O código oferece a exceção. O preenchimento é obrigação da sessão pelo corte, cuja execução está [nao verificado]. `app/folha/export.py:127-136`, x_1:9.
- **Parar:** pessoa nova na lista da 12, alteração adicional na 12 conforme o corte, divergência introduzida pela obra, retirada de falta sem abono integral ou alteração histórica/entregue. `x_1_corte.txt:11-16`, `CLAUDE.md:166-170`.
- A sobra estrutural de B1/B2 entra na lista do ESMERIL, com aviso ao DP pelos casos medidos. B3 pertence à sessão de pouso. `CLAUDE.md:172-174,250-253`. [nao verificado]

### 5. Filas dos laudos

- **Fila 5, de ambos — segura o pouso.** Medida na sombra, conferência da sonda, relavratura seletiva, fotografia e reversão são entregas expressas do corte. Realização [nao verificado]. `x_1_corte.txt:11-16`, `CLAUDE.md:167-168`. [nao verificado]
- **Fila 1 — segura se faltar prova obrigatória.** F1 reproduz falta de 440 minutos seguida de folga, em data diferente da origem. A reprodução literal permanece [nao verificado]. Os demais reforços de prova ficam na lista, respeitado o PRONTO. `app/folha/tests/test_falta_coberta_por_abono.py:22,53-95`, `x_1_corte.txt:16`.
- **Filas 2, 3 e 4 — lista.** Alertas antigos, desempenho e concordância da gaveta ainda carecem de medida. Violação concreta do corte nesses itens [nao verificado]. `app/inteligencia/management/commands/gerar_alertas.py:22`, `app/relatorios/cartao_pela_celula.py:447`, `app/chamados/services/resolver.py:356`.

A redução segue para leitura final. Se os bloqueios obrigatórios permanecerem, encerra-se pelo teto consumido. `CLAUDE.md:166-170,277-283`.

## 29/12 02:58 · sessao 1aa5c03ae597 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit fbbc2f3fdefd17657cfcdf9adc2308a5a3356103 | proximo: decisão do corte sobre os bloqueios da volta | onde: app/relatorios/cartao_pela_celula.py:444

### Bloqueios

**B1 — Cartão livre perde a multiplicidade. Mesma classe do B1 anterior.**

- Reprodução pela porta de produção: lançar falta de 09 a 11/12 e materializar outra falta em 11/12 pela resposta `FALTA_DIA`. Essa porta admite sobreposição quando as datas iniciais diferem. app/ponto/views.py:2583, app/chamados/services/materializacao.py:1176, app/ponto/services/ausencia.py:607
- O TXT conta quatro parcelas descontáveis. O cartão livre conta três, pois converte as datas em `set`, inclusive para quem nunca teve abono. app/folha/export.py:228, app/folha/export.py:265, app/relatorios/cartao_pela_celula.py:444
- RED: estender F6 para exigir quatro parcelas no cartão, em igualdade com o TXT. app/folha/tests/test_falta_coberta_por_abono.py:168

**B2 — A palavra do dia ainda pode omitir desconto. Mesma classe do B2 anterior.**

- Na reprodução acima, abonar integralmente 10/12. A folha desconta 480 minutos em 09/12 e 960 em 11/12, numa jornada diária de 480 minutos. A palavra de 11/12 informa somente 8h, relativas ao registro vencedor. app/folha/export.py:200, app/ponto/services/dia_decidido.py:485
- Também é possível lançar falta e depois declaração abonadora de 60 minutos. A falta continua descontando, mas a palavra apresenta somente a declaração. A porta admite esse lançamento. app/ponto/precedencia.py:136, app/ponto/turnos.py:2678, app/ponto/services/dia_decidido.py:543
- RED: estender F3 com a segunda falta e F4 com a conferência da palavra do dia parcialmente abonado. app/folha/tests/test_falta_coberta_por_abono.py:110,123

**B3 — A exceção por empresa depende de preenchimento externo. Mesma classe do B3 anterior.**

- Gerar o TXT de dezembro de uma empresa antes do pouso, deixando outra aberta. Neste commit, ambas recebem o horizonte 12/2026, pois o dicionário de exceções está vazio. app/folha/views.py:362, app/folha/export.py:126
- Quem declara a entrega é `competencia_entregue`, pela existência de TXT vigente e não revogado. O horizonte não consulta esse juiz. app/folha/export.py:720,135
- Empresa que entregar depois do pouso permanece na regra nova, corretamente. A distinção depende de preencher as exceções das empresas entregues anteriormente e conservá-las. Empresas efetivamente entregues antes do pouso [nao verificado]. [nao verificado]
- RED: estender F5 com entrega anterior ao pouso e duas empresas, sem injetar manualmente o horizonte que se pretende provar. app/folha/tests/test_falta_coberta_por_abono.py:139

### Conferência da volta

| Caso | Resultado |
|---|---|
| Dia único e período livre sem falta aprovada | Correção presente. app/relatorios/cartao_pela_celula.py:440 |
| Recorte atravessando competências | Preserva os furos históricos do motor e aplica a regra nova aos dias alcançados. app/relatorios/cartao_pela_celula.py:443 |
| Mês da competência e somente abono | Fonte financeira comum. app/folha/tests/test_falta_coberta_por_abono.py:71 |
| Período terminando hoje | A porta do cartão avulso recusa a emissão. app/relatorios/views.py:1154, app/relatorios/services.py:42 |
| Rateio de uma falta com abono intermediário | Corrigido para o registro isolado. app/folha/tests/test_falta_coberta_por_abono.py:110 |
| DSR, férias, precedência e demais efeitos | Sem regressão financeira identificada pela leitura. app/folha/export.py:158,176, app/folha/tests/test_falta_coberta_por_abono.py:123,193,235 |

### Fila — 5 itens

1. **Construtor:** completar as provas de atestado integral, férias sobre falta e rateio fracionário na palavra. app/ponto/services/dia_decidido.py:162, app/folha/tests/test_falta_coberta_por_abono.py:123
2. **Inteligência:** conferir alertas anteriormente emitidos e abrangência do ranking. app/inteligencia/management/commands/gerar_alertas.py:22, app/inteligencia/views.py:16
3. **Desempenho:** a volta introduziu consultas por dia histórico de `so_motor`, chamando o previsto sem alimentação de escala ou célula. O horizonte por empresa é calculado em memória. Custo de frota [nao verificado]. app/relatorios/cartao_pela_celula.py:447, app/escala/utils.py:2448, app/folha/export.py:135
4. **Resolver/DP:** concordância da gaveta após relavratura [nao verificado]. app/chamados/services/resolver.py:356
5. **Sessão:** conferir novamente a sonda, registrar o caso excluído de atestado e preparar relavratura seletiva com reversão. Execução [nao verificado].

A medida de produção posterior e a ausência de alterações fora da lista da sonda permanecem [nao verificado]. A leitura foi exclusivamente estática. Os três bloqueios pertencem às classes já apontadas antes da volta.

_8249 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
