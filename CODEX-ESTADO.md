# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 00:48** · publicado em **29/12/2026 00:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 00:48 · sessao e865c0d97aea · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | produto 187 de 190, teste 218 de 220 | perguntas de lei: 0 | onde: app/core/views_gestao_campo.py:13

**O que existe e o que falta**

- A entrada do aplicativo existe, com direito `gestao_campo`, carimbo do aplicativo, 404 e proteção contra cache. Falta restringir os métodos HTTP. `app/core/views_gestao_campo.py:9-19`
- A tela ainda mostra 150 pessoas fictícias distribuídas em oito postos. Falta substituir integralmente esse universo. `app/core/gestao_campo_exemplo.py:13-50`
- O aplicativo 35 já recebe Administração → Gestão. O aplicativo anterior e o iPhone têm a entrada Chamados → Supervisão → Gestão. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`
- Ligação vigente, validade da conta de gestão e dono efetivo do posto têm leitores próprios. Falta reuni-los pelo login pessoal. `app/colaboradores/services/estrutura.py:149-164,326-339`
- A lista de postos com equipe e pessoas em turno já existe em lote. Falta aceitar o recorte do celular antes de carregar as equipes. `app/core/views_supervisao_campo.py:23-49`
- O detalhe já tem leitor de equipe, turno aberto e escala vigente. Falta a porta HTTP protegida e sua apresentação no celular. `app/colaboradores/services/gaveta_posto.py:28-51`
- O município está cadastrado no posto. Falta carregá-lo junto da empresa e praça. `app/colaboradores/models.py:219-231`
- Os testes atuais protegem a entrada, mas ainda exigem o exemplo e uma tela cujos postos não abrem. `app/core/tests/test_gestao_campo.py:73-229`
- Os três caminhos administrativos existem, sendo o direito concedido pelo Django Admin. `app/core/admin.py:114-160`, `app/templates/core/partials/_supervisores_quadros.html:27-43`
- A previsão de linhas acima inclui entradas e saídas. O tamanho efetivo do diff e o custo medido das consultas estão [nao verificado].

=== PEDIDO

# FATIA 1/3 — Entrada e Postos do supervisor no celular

PAPEL: construir

OBRA: GESTAO-DE-CAMPO-CELULAR.

APETITE: uma chamada de até 32 minutos, teto de 190 linhas de produto e 220 de teste, contando adições **mais** remoções. Uma volta depois da primeira leitura do verificador, conforme x_1 fornecido. `CLAUDE.md:277-281` [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

Referências da cópia indicada pelo identificador `019df441ef3909e9cd5c26230da3d5180622e056`. Confirmar os sítios eventualmente deslocados na main de abertura. Hash Git efetivo [nao verificado].

CASO-DE-ORIGEM: em dados de teste, 28/12/2026, competência 01/2027, dois supervisores com logins pessoais, contas de gestão distintas, direito individual e 100 pessoas distribuídas em postos distintos. Incluir um posto próprio vazio, um com turno noturno atravessando a meia-noite e um posto inativo. Cada supervisor abre Gestão pelo aplicativo, encontra exclusivamente seus postos ativos, consulta suas equipes e recebe 404 ao trocar o endereço para posto alheio. Nenhuma gravação funcional. `app/colaboradores/services/estrutura.py:149-164,326-339`, `app/colaboradores/services/gaveta_posto.py:28-51`

ARQUIVOS:

- `app/colaboradores/services/estrutura.py`
- `app/core/views_supervisao_campo.py`
- `app/core/views_gestao_campo.py`
- `app/core/urls.py`
- `app/templates/core/gestao_campo.html`
- `app/core/gestao_campo_exemplo.py`
- `app/core/tests/test_gestao_campo.py`

**Distribuição prevista do teto**

| Produto | Linhas \+ e − |
|---|---:|
| Retirada do exemplo integral | 50 |
| Recorte em estrutura | 16 |
| Parametrização dos leitores de postos | 14 |
| Entrada, busca e detalhe | 38 |
| URL | 2 |
| Template compartilhado | 67 |
| **Total previsto** | **187** |

`app/core/gestao_campo_exemplo.py:1-50`, `app/colaboradores/services/estrutura.py:326-339`, `app/core/views_supervisao_campo.py:23-49`, `app/core/views_gestao_campo.py:1-19`, `app/core/urls.py:26`, `app/templates/core/gestao_campo.html:1-42`

Teste: reservar 100 linhas para retirar o exemplo, suas expectativas, nomes e imports, e 118 para preparação do caso, RED, guardas, consultas e navegador. Total previsto 218. `app/core/tests/test_gestao_campo.py:1-30,34-47,114-117,141-231`

Se exceder o teto, cortar primeiro acabamento visual adicional, busca por município e preservação cosmética do filtro na volta. Reusar um único template para lista e detalhe. Preservar integralmente a segurança, os dados obrigatórios e suas provas. Se ainda exceder, registrar o saldo e parar sem propor pouso incompleto. `CLAUDE.md:22-31,277-281`, `app/docs/LEIS-UI.md:12-27`

leitores:

- `app/core/views_gestao_campo.py:9-19` — portão e resposta sem cache.
- `app/core/utils.py:46-65,74-94` — carimbo e seleção da casca.
- `app/colaboradores/mixins.py:322-334` — direito `gestao_campo`.
- `app/colaboradores/models.py:322-323,351,670-695` — login pessoal, posto da pessoa e ligação da conta de gestão.
- `app/colaboradores/services/estrutura.py:149-164,326-339` — donos, contas válidas e ligações vigentes.
- `app/core/views_supervisao_campo.py:23-49` — identificação, equipe, nomes e total em turno.
- `app/colaboradores/services/gaveta_posto.py:28-51` — equipe, turno e escala.
- `app/ponto/turnos.py:2359-2452` — turno aberto em lote.
- `app/escala/alimentacao.py:332-372` — vínculo vigente em lote.
- `app/core/templatetags/hasner_filters.py:76-110` — rótulo da escala.
- `app/colaboradores/models.py:219-231` — empresa, praça e município.
- `app/core/busca.py:116-147,172-178` — busca da casa.
- `app/core/filtro.py:165-211` — filtragem da lista carregada.
- `app/api/painel_do_app.py:58-60` — ícone Gestão.
- `app/chamados/views.py:740-758`, `app/templates/chamados/partials/_quadro_supervisao.html:2-8` — entrada anterior pelo aplicativo.
- `app/core/context_processors.py:194-210`, `app/templates/core/_voltar.html:1-11` — cascas e retorno.

escritores:

- Nenhum escritor funcional será chamado pelas portas desta fatia. `app/core/views_gestao_campo.py:13-19`
- `app/colaboradores/services/estrutura.py:408-468` — escritores da ligação e troca da conta, usados pelo cadastro administrativo existente.
- `app/colaboradores/services/estrutura.py:167-178,266-305` — escritores da atribuição e retirada dos postos.
- `app/core/admin.py:114-160` — administração protegida dos privilégios.
- `app/core/views.py:1269` — sessão carimbada pelo portão existente.
- `app/core/observ.py:73-83` — registro de falha de leitor da casa.
- Lembretes comuns de página conforme x_1 e `app/docs/CORTES.md:3176`.

decisoes:

- D-1. A entrada permanece `/webview/gestao-campo/`, com o nome `core:gestao_campo` e o portão `gestao_campo_liberada` consumido por Chamados. `app/core/urls.py:26`, `app/core/views_gestao_campo.py:9-15`, `app/chamados/views.py:740-758`
- D-2. Criar em `app/colaboradores/services/estrutura.py` a função compartilhada `recorte_gestao_campo(usuario)`, recebendo exclusivamente a conta do login pessoal e devolvendo os IDs dos postos próprios ativos e o queryset das pessoas ativas desses postos. `app/colaboradores/models.py:322-323,351`, `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-3. O recorte compõe `ligacoes_vivas`, `contas_de_gestao` e `donos_dos_postos`. Selecionar os candidatos do cadastro e conservar somente os donos efetivos julgados pelo leitor existente, inclusive quando há vínculos antigos concorrentes. `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-4. Sem ligação vigente, devolver postos vazios e queryset de pessoas vazio. `app/colaboradores/services/estrutura.py:335-339`
- D-5. Ligação cuja conta esteja desativada, seja login de colaborador ou tenha perdido a condição de conta de gestão devolve o mesmo recorte vazio. `app/colaboradores/services/estrutura.py:326-339`
- D-6. A pessoa desligada recebe recorte vazio, conforme o julgamento já presente em `donos_dos_postos`. `app/colaboradores/services/estrutura.py:149-164`
- D-7. Login sem `Colaborador.usuario` correspondente recebe recorte vazio, mesmo que o teste simule carimbo válido. `app/colaboradores/models.py:351`, `app/api/login_helpers.py:149-163`
- D-8. O superusuário se submete ao mesmo recorte pelo login pessoal. Sem pessoa e ligação válida, recebe a resposta vazia. Nenhum tratamento de visão integral para teste. `app/colaboradores/mixins.py:322-334`, `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-9. Recalcular o recorte a cada abertura segundo a ligação vigente. A troca para outra conta válida conserva os postos próprios da pessoa. A perda da ligação válida elimina seu alcance. `app/colaboradores/services/estrutura.py:448-468`
- D-10. Conservar `get_postos_visiveis` e `get_colaboradores_visiveis` para todos os consumidores atuais. O novo leitor será consumido pelas três telas deste celular. `app/colaboradores/mixins.py:198-258`
- D-11. Ambas as portas respondem 404 a quem não tem o direito ou não possui carimbo de aplicativo. Parâmetro `app=1` e User-Agent sozinhos continuam insuficientes. `app/core/views_gestao_campo.py:9-15`, `app/core/utils.py:46-82`
- D-12. Acrescentar `/webview/gestao-campo/posto/<int:pk>/`, protegendo o detalhe pelo mesmo portão e selecionando o posto dentro do recorte ativo. Posto alheio, inativo e inexistente recebem o mesmo 404 genérico, sem revelar sua existência. `app/core/urls.py:26`, `app/colaboradores/services/estrutura.py:149-164`
- D-13. Ambas as portas aceitam GET e HEAD, mediante `require_safe` ou a guarda equivalente da casa. Qualquer método restante é recusado. Para cliente autorizado e requisição regular, POST recebe 405. `app/core/views_gestao_campo.py:13-19`
- D-14. Parametrizar `postos_e_donos` e `postos_com_equipe` com o universo autorizado opcional, mantendo o comportamento de quem os chama hoje sem argumento. Aplicar a restrição antes da carga dos postos, das equipes, da busca e de qualquer limite. `app/core/views_supervisao_campo.py:23-49`, `app/core/views_painel_campo.py:107-124`
- D-15. Exibir **Postos**, com **Todos N**, sendo N o tamanho da lista efetivamente apresentada, inclusive quando a busca está preenchida. `app/docs/LEIS-UI.md:12-20`
- D-16. Cada linha de posto apresenta nome, empresa, praça, município, quantidade de integrantes da equipe e quantidade em turno agora. O detalhe identifica nominalmente quem está em turno. `app/core/views_supervisao_campo.py:23-49`, `app/colaboradores/models.py:219-231`
- D-17. A busca por nome de posto ou pessoa encontra exclusivamente postos autorizados. Buscar pessoas pelo leitor `qs_colaborador` restrito ao queryset de pessoas do recorte antes da avaliação ou limite e reunir os resultados na lista de postos. Exibir cada posto correspondente uma única vez. `app/core/busca.py:116-147`, `app/core/views_supervisao_campo.py:34-49`
- D-18. A lista inclui o posto próprio sem integrantes, informando equipe vazia e zero pessoas em turno. Preservar a classificação da casa `sem_escala`, que não equivale a posto totalmente descoberto. `app/colaboradores/services/gaveta_posto.py:28-37`, `app/ponto/selecao_periodo.py:237-249`
- D-19. O detalhe apresenta nome e dados do posto, a equipe com nomes, escala vigente e indicação de turno aberto de cada integrante, consumindo `equipe_com_escala` uma vez por abertura do detalhe. `app/colaboradores/services/gaveta_posto.py:39-51`
- D-20. Apresentar a escala pelo rótulo da casa. Caso a escala pertença a outro posto, seu nome só pode aparecer se esse posto também pertencer ao recorte. `app/core/templatetags/hasner_filters.py:76-110`, `app/templates/colaboradores/partials/painel_posto.html:58`
- D-21. Turno aberto, inclusive o noturno iniciado no dia anterior, vem exclusivamente de `turnos_abertos_de`. Equipe cadastrada e presença agora são grandezas distintas. `app/colaboradores/services/gaveta_posto.py:28-37`, `app/ponto/turnos.py:2359-2452`
- D-22. **Falta gente**, **Completos**, **Dia**, **Noite**, **Folga**, **Semana** e seus números, filtros e barras ficam ausentes do HTML. `app/docs/LEIS-UI.md:39-54`, `app/colaboradores/services/gaveta_posto.py:53-70`, `app/docs/CORTES.md:3049-3065`
- D-23. Quem tem o portão liberado e está sem postos lê exatamente **“Você ainda não tem postos sob sua supervisão.”** Nenhum outro posto, pessoa ou total da empresa. Frase de x_2, seção 3. `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-24. Postos lê cadastro de equipe, escala e turno. Nenhuma lista, número, marca ou texto de chamado integra esta fatia. Na Pessoa e no Meu dia, toda leitura de chamado do próprio titular partirá de `chamados_do_colab`, conforme x_1 e x_6. `app/colaboradores/services/gaveta_posto.py:28-51`, `app/chamados/services/janela_colab.py:49-54`
- D-25. Nenhuma gravação funcional em GET ou HEAD. Admite-se somente sessão, lembretes comuns de página e registro existente de falha de leitor. `app/docs/CORTES.md:3176`, `app/core/observ.py:73-83`
- D-26. Com 100 pessoas, prever de 10 a 12 consultas de produto na lista e de 11 a 13 no detalhe. Fixar no teste teto de **14 consultas na lista e busca e 15 no detalhe**, excluindo somente sessão, autorização e contexto comum de página. Capturar também as consultas da resposta HTTP inteira. A estimativa é estática e a medição efetiva está [nao verificado]. `app/colaboradores/services/estrutura.py:149-164,326-339`, `app/colaboradores/services/gaveta_posto.py:28-51`, `app/ponto/turnos.py:2359-2452`, `app/escala/alimentacao.py:332-372`
- D-27. As consultas de produto não podem crescer por posto nem por pessoa. Provar a lista com muitos postos e 100 integrantes e o detalhe com 100 integrantes no mesmo posto, incluindo escala personalizada e rótulos renderizados. Carregar município junto da empresa e praça. `app/core/tests/test_supervisao_campo.py:508-539`, `app/colaboradores/services/gaveta_posto.py:39-51`
- D-28. Usar um template compartilhado com `base_tpl`, `hx-view-sm`, cartões, campo de busca, lista de linhas que abrem o detalhe e o componente Voltar. `app/templates/core/gestao_campo.html:1,18-21`, `app/static/css/hasner-ponto.css:289,392`, `app/templates/core/_voltar.html:1-11`
- D-29. Voltar do detalhe leva a Postos. A prova de navegador a 375 px cobre abertura, busca, detalhe e retorno, sem rolagem lateral. Exercitar diretamente ambas as cascas por teste de renderização controlado, pois o acesso real carimbado escolhe `base_app.html`. `app/core/context_processors.py:194-210`, `app/core/tests/navegador_com_portas.py:111-159`
- D-30. Conservar os caminhos Gestão pelo painel do aplicativo 35 e pelo quadro SUPERVISÃO de Chamados nos anteriores e no iPhone. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`, `app/core/tests/test_app_35.py:76-96`
- D-31. Retirar o arquivo `gestao_campo_exemplo.py`, seus imports, testes dependentes e símbolos exclusivos, incluindo `PessoaExemplo`, `POSTOS_EXEMPLO`, `PESSOAS`, `resumir_pessoas`, `ROTULOS` e os identificadores do resumo fictício. Preservar os testes da permissão, carimbo e entradas reais. `app/core/gestao_campo_exemplo.py:6-50`, `app/core/tests/test_gestao_campo.py:141-260`

RED:

| Caso e resposta esperada | Defeito literal a plantar |
|---|---|
| R1. Supervisor A abre lista e número exclusivamente próprios. | Chamar `postos_com_equipe()` sem passar o recorte. |
| R2. O detalhe alheio, inativo e inexistente responde 404. | Buscar por `Posto.objects.get(pk=pk)` sem o recorte. |
| R3. Buscar nome exclusivo da equipe de B retorna lista vazia para A. | Fazer a busca de pessoas sobre `qs_colaborador(q)` sem restringi-la às pessoas do recorte. |
| R4. Após trocar a ligação durante o dia, a próxima abertura usa a ligação atual. | Guardar os IDs autorizados na sessão e reutilizá-los. |
| R5. Conta ligada desativada deixa a lista vazia. | Validar a existência da ligação somente por `ligacoes_vivas`. |
| R6. Sem conta, desligado e login sem pessoa recebem recorte vazio. | Usar todos os postos ativos quando não houver pessoa ou ligação. |
| R7. Superusuário sem pessoa vê a mesma resposta vazia. | Introduzir `if usuario.is_superuser: return todos_os_postos`. |
| R8. Navegador, aplicativo sem direito e parâmetro `app=1` respondem 404. | Substituir `carimbo_app` por `modo_app` ou retirar `tem_acao` do portão. |
| R9. GET e HEAD abrem, POST recebe 405 e os demais métodos são recusados. | Retirar a guarda de métodos de uma das duas portas. |
| R10. Nenhuma linha funcional criada, alterada ou excluída pelas leituras. | Inserir `LogAuditoria.objects.create(...)` em GET autorizado como registro de abertura. |
| R11. Todos coincide com a lista, inclusive após a busca. | Calcular o total antes de filtrar a lista. |
| R12. Posto vazio permanece na lista e não recebe classificação inventada de descoberto. | Filtrar postos pela existência de integrantes. |
| R13. Turno noturno aberto aparece em turno agora. | Considerar somente batida de entrada da data civil corrente. |
| R14. Contagem em turno corresponde aos integrantes marcados no detalhe. | Usar o tamanho da equipe como quantidade em turno. |
| R15. Não aparecem Falta gente, Completos, Dia, Noite, Folga e Semana. | Renderizar `Completos 0` ou uma aba Semana sem leitor nesta fatia. |
| R16. Consulta em lote mantém o teto e não cresce com postos ou integrantes. | Chamar `equipes([posto.pk])` em laço por posto, ou buscar escala individualmente. |
| R17. Caso de turno e escala de pessoa própria cujo vínculo aponta para posto alheio preserva o sigilo territorial. | Renderizar incondicionalmente `posto_da_escala.nome`. |
| R18. Postos e detalhe abrem e retornam corretamente a 375 px. | Retirar o link do detalhe ou impor largura mínima superior à viewport. |

Fundamento dos RED: D-1 a D-31, `app/core/tests/test_gestao_campo.py:49-138`, `app/core/tests/test_supervisao_campo.py:508-539`, `app/core/tests/test_smoke_contas_setores.py:125-148`, `CLAUDE.md:22-24`.

Os mutantes do contrato sobre posto parcialmente ocupado contado como totalmente descoberto, equipe contada como posições vagas, cobertura vencida e resposta do DP contada como pendência pessoal ficam para as fatias que entreguem essas leituras. Nesta fatia, o posto vazio e a igualdade dos números com suas listas têm RED próprio. `app/ponto/selecao_periodo.py:237-249`, `app/docs/CORTES.md:3049-3065`, x_2 seção 9.

O mutante de sigilo do chamado interno do próprio titular e os de tipo de ausência no assunto, texto livre e histórico ficam em Pessoa e Meu dia, conforme x_1 e x_6. `app/chamados/services/janela_colab.py:49-54`

GUARDA:

- RED antes pelo endereço HTTP real. Registrar a resposta esperada, a falha observada e o defeito plantado que o teste derruba. `CLAUDE.md:22-24` [nao verificado]
- Reusar a preparação de login carimbado dos testes existentes. Testar Android, iPhone, navegador sem carimbo, direito retirado e acesso após troca de ligação. `app/core/tests/test_gestao_campo.py:49-138`
- Preparar os dados e completar o login antes de fotografar o banco. Contar linhas das tabelas funcionais antes e depois de GET, HEAD, busca, detalhe autorizado, detalhe recusado e POST recusado. Comparar também os valores ou capturar SQL para derrubar UPDATE sem mudança de quantidade. Executar os callbacks da requisição. Excluir da comparação apenas as ressalvas expressas do x_1, identificadas pelo escritor existente. `app/core/tests/test_contas_setores_sombra.py:45-48`, `app/core/tests/navegador_com_portas.py:111-120`
- Provar o limite de consultas também com os rótulos de escala renderizados e iniciar o teste variando o número de postos e pessoas. `app/core/tests/test_supervisao_campo.py:508-539`
- No Chromium da casa, entrar pelo teste com carimbo real, abrir Postos, buscar, abrir detalhe, voltar e conferir `scrollWidth <= clientWidth` a 375 px. Provar `base.html` em render controlado e a recusa da rota pelo navegador comum. `app/core/tests/navegador_com_portas.py:111-159`, `app/core/tests/test_smoke_contas_setores.py:125-148`, `.claude/skills/front-ui/SKILL.md:14-17`
- Seguram o pouso vazamento territorial, gravação funcional, contador divergente, perda da guarda de entrada ou página quebrada. `CLAUDE.md:8-31`, `app/docs/LEIS-UI.md:12-27`
- A sessão mede na sombra, antes do pouso, lista e detalhe com 100 pessoas, no mínimo dez aberturas d

[truncado em 20000 de 25450 caracteres]

## 29/12 00:42 · sessao 6bd10fe00d8c · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir Postos quando houver vaga | onde: app/docs/CORTES.md:3517

**DIVERGENCIA**

- Nenhuma encontrada. O plano respeita o novo aval, seus tetos e suas emendas. app/docs/CORTES.md:3517-3532, app/docs/LEIS.md:852.

**OBSERVACAO**

1. Preservar o carimbo do aplicativo e a recusa 404 pelo navegador comum. app/core/views_gestao_campo.py:9, app/docs/CORTES.md:1442.
2. Aplicar o recorte também aos contadores de chamados e às marcas do calendário. app/core/services/painel_op.py:94, app/colaboradores/services/calendario.py:643.
3. Retirar o tipo da ausência e o texto livre também dos assuntos e eventos históricos. app/chamados/services/resolver_lavrado.py:145, app/chamados/services/historico.py:80-116.
4. Posto sem ninguém permanece classificado como sem escala. app/ponto/selecao_periodo.py:237.
5. O primeiro pouso precisa atualizar os testes que exigem o arquivo de exemplo. app/core/tests/test_gestao_campo.py:179,194,219.
6. Registrar os minutos da bateria e se o pouso foi junto ou sozinho. app/docs/CORTES.md:3154.

**NAO VERIFICADO** — Hash Git, disponibilidade efetiva da vaga, permissões reais, tempos na sombra e execução dos testes. [nao verificado] [nao verificado]

**3. Os três pontos anteriores**

- Sigilo do titular: respondido pelo corte e pelo item 4 do plano. app/docs/CORTES.md:3523.
- Restrição de métodos: respondida pelo item 5, com GET e HEAD. app/docs/CORTES.md:3524.
- Caminho de teste nos três avisos: respondido pelo item 9. app/docs/CORTES.md:3522,3531.

**4. Gravações dos leitores**

- Há também atualização dos contadores de falhas em memória e do cache local do catálogo de ausências. app/core/observ.py:73, app/ponto/catalogo/ausencias.py:269-287, app/ponto/models.py:855.
- Nenhuma gravação funcional adicional no banco foi encontrada. Os testes existentes da Resolver verificam ausência de INSERT, UPDATE e DELETE. app/chamados/tests/test_lista_resolver_lavrada.py:332, app/chamados/tests/test_resolver.py:583.
- Ausência de gravação indireta por todas as novas rotas ainda [nao verificado].

## 29/12 00:41 · sessao 41161ea75f95 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: completar o plano e abrir a leitura das causas | onde: app/docs/CORTES.md:3431

**DIVERGENCIA**

Nenhuma regra viva contrariada pelo aval, consideradas suas emendas expressas. O ensaio das duas linhas tem autorização específica, conforme exige CLAUDE.md:123.

**OBSERVACAO**

1. Acrescentar ao item 3 do plano duas condições expressas do aval: causa B permanece fechada quanto à origem do dia e as pontas do período entram somente se a causa de col922 estiver ali. Referência anterior: app/docs/CORTES.md:3436.
2. Explicitar zero piora em cada degrau, os quatro invariantes do motor, os casos MOTOR como portão e a leitura dos 40 dias transferida para a construção futura. app/docs/CORTES.md:1035,1041,3434.
3. As seis horas inclusivas têm fundamento literal na regra geral de 04/12. A transferência para `vao_da_jornada` conserva seu valor. app/docs/PROMPTS.md:3481,3497-3498. O motor confirma essa borda em app/ponto/motor_calculo_v2.py:2802.
4. Há corte posterior atribuindo ao separador da classe a separação de jornadas, além das 26 horas. O aval atual emenda expressamente essa disposição no vão de até seis horas. Permanecem as exceções das L-085, L-087, L-088 e L-132. app/docs/CORTES.md:3098; app/docs/LEIS.md:119,121,122,155.
5. **Relavra desfeita:** a célula e o `EventoCelula` são gravados no mesmo `atomic`. O recálculo mensal é agendado por `on_commit`, assim como eventual relavra adiada. O rollback descarta essas gravações e callbacks. Calcular o total dentro da transação, antes de desfazê-la. app/ponto/portas/celula.py:1780-1799; app/ponto/services/fechamento.py:2428-2430; app/ponto/services/cartorio.py:2463.
6. **Existe efeito fora da transação:** a relavra pode emitir cobrança e chamar `push_supervisao` diretamente, chegando a `webpush`. A sombra desliga as chaves VAPID e usa proxy morto. Confirmar essas barreiras antes do ensaio. app/ponto/services/cartorio.py:2136; app/ponto/management/commands/detectar_ausencias.py:790-800; app/chamados/push_utils.py:38-46; app/config/settings/sombra.py:54-60; bin/sombra.sh:183-189.
7. Logs e contadores de processo também sobrevivem ao rollback. A porta padrão da sombra monta logs e mídia em memória temporária. Conferir antes/depois a ata, fechamento, chamados, perguntas e eventos. app/core/observ.py:73-91; app/config/settings/saas.py:179-182; bin/sombra.sh:188-189; app/ponto/services/cartorio.py:1185-1188.
8. As 91 perguntas devem ser classificadas individualmente. O limite de 20 considera perguntas novas por competência. A ultrapassagem continua sujeita à decisão expressa. app/docs/CORTES.md:3434.

**NAO VERIFICADO**

- Existência da ref, conteúdo dos dois commits e estado efetivo da sombra. [nao verificado] [nao verificado]
- Cache externo em todos os caminhos indiretos da relavra e efeitos efetivamente disparados no caso col922. [nao verificado]
- Quatro causas exatas, resultado da relavra, impacto das duas linhas e classificação dos 91 dias. [nao verificado]
- Registro do aval de 29/12 no repositório. Conferência do seu literal feita pelo anexo fornecido. [nao verificado]

## 28/12 23:49 · sessao 1632c7c54733 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: juiz 4 | motor 5 | cadastro 0 | recomendacao b | teto 360/300 | onde: app/ponto/turnos.py:1115-1174

Dos quatro atribuídos ao juiz, três apresentam geometria errada comprovada e um exige localizar o desaparecimento de um par. A causa exata deste último está [nao verificado].

## 1. Os nove dias

**Motor — cinco dias com a jornada e a pausa corretamente reconhecidas pelo juiz.**

| Dia | Caminho das marcas até o resultado, em minutos |
|---|---|
| col923 19/12 | 19:25–05:07 = 582,03. Pausa de 58,40. Devido 523,64. |
| col923 17/12 | 19:33–05:01 = 567,49. Pausa de 58,88. Devido 508,61. |
| col923 18/12 | 19:32–05:10 = 577,24. Pausa de 82,43. Devido 494,80. |
| col923 24/12 | 19:34–05:06 = 572,83. Pausa de 59,53. Devido 513,29. |
| col382 20/12 | 19:20–04:53 = 573,98. Pausa de 51,80. Devido 522,18. |

Fonte dos cinco dias: x_5_os_nove_dias.md:6-35. A pausa sai pelo juiz e chega ao adaptador, conforme app/ponto/turnos.py:1145-1149,499-500 e app/ponto/adaptador_motor.py:79-82.

**A causa comum está no motor.** Nesta cópia, as guardas citadas em x_4 estão nas linhas 3243 e 3711. Elas podem impedir o desconto da pausa na janela de cálculo, mesmo quando a entrada real é recuperada depois. `_recuperar_entrada` conserva essa decisão e recompõe o trabalhado bruto. Os valores de noturno preservados nos cinco dias são compatíveis com a pausa reconhecida. O marco efetivo de entrada de cada dia está [nao verificado]. app/ponto/motor_calculo_v2.py:2088-2099,3235-3278,3705-3738.

**Juiz — os outros quatro dias.**

- **col922, 20/12.** A primeira perna tem 389,25 min e a segunda 135,95. Na parte (1), ambas entram no motor, com mais 60 min descontados, dando 465,21. Na parte (2), desaparece a segunda perna. Sobram 389,26 trabalhados e nascem 60 indenizados. O próprio T termina às 06:05, sem reconhecer a pausa. O resultado devido é 525,20 e zero indenizado. x_5_os_nove_dias.md:1-5; app/docs/CORTES.md:3072.
- Nesse caso, a precedência de borda da ata em `reservada`/`continua` pode impedir a união. O motor ainda pode substituir os períodos pelo `hf` da ata, contando órfãs somente até esse `hf`. Assim, 07:05 e 09:21 podem ficar fora da guarda. A ata efetiva e o ramo preciso que descartou a segunda perna estão [nao verificado]. app/ponto/turnos.py:1138-1148; app/ponto/juiz_batida.py:341-352; app/ponto/motor_calculo_v2.py:730-750.
- **col899, 26/09.** A pausa 12:59–14:01 continua reconhecida, mas 21:00 vira outra entrada aberta. Perdem-se 418,57 min, ficando somente 119,15 da primeira perna. A saída posicional obrigatória pela L-115 precisa recuperar 21:00. O veto específico entre `inicio`, borda da ata e estado de concorrência está [nao verificado]. x_5_os_nove_dias.md:36-41; app/ponto/turnos.py:1157-1184,893-894; app/docs/LEIS.md:158.
- **col841, 19/11.** A pausa invertida 01:37–02:39 é confirmada pelos marcos segundo o gabarito. O juiz separa a entrada 18:51 e o motor paga 01:37–06:54, 316,99 min, incluindo a pausa. Devido 661,52. A confirmação da pausa e a disputa entre entradas precisam ser corrigidas no juiz. O predicado exato que recusou o par está [nao verificado]. x_5_os_nove_dias.md:42-46; app/ponto/turnos.py:1138-1156; app/docs/LEIS.md:121.
- **col219, 13/11.** 19:07–05:11 menos 131,87 de pausa = 472,19. O par 07:03:07–07:04:17 acrescentava 1,17, produzindo 473,36. A antiga soma é compatível com a herança de seis horas, mas ela continua no motor. O segundo par desapareceu do D; seu destino no juiz ou na substituição pela ata está [nao verificado]. x_5_os_nove_dias.md:47-51; app/ponto/motor_calculo_v2.py:2833-2862,745-749.

As três classificações de cadastro em x_2 identificam divergências cadastrais. As regressões observadas decorrem da apuração das marcas e dos períodos. x_2_medida.txt:16-18; app/docs/LEIS.md:118,158.

## 2. O que a fatia 3 resolve e as quedas dos testes [nao verificado]

**Cinco dias têm geometria suficiente para a correção exclusivamente no motor. Três precisam de correção comprovada do juiz e o quarto precisa de rastreio.** Nenhum dos nove tem piora demonstrada exclusivamente pela herança de seis horas. x_5_os_nove_dias.md:1-51; app/ponto/motor_calculo_v2.py:2833-2862.

| Queda de x_6 | Diagnóstico |
|---|---|
| Casos 7 e 8 | Os excedentes coincidem com a saída após o marco, respeitado o recorte da pausa pré-assinalada. Rever o gabarito à luz da L-097 emendada. app/ponto/tests/test_juiz_do_turno_parte_dois.py:84-85,127-129; app/docs/LEIS.md:117. |
| Casos 12 e 13 | Mesma família dos 60 min indevidos do caso de origem. A primeira perna fechada é apurada isoladamente, embora exista retorno da pausa. As duas mudanças de guarda, sozinhas, são insuficientes. app/ponto/tests/test_juiz_do_turno_parte_dois.py:89-90,118-126; app/ponto/motor_calculo_v2.py:3213-3256. |
| 09-24 | O teste exige fechar 04:40–05:26 do dia seguinte. O gabarito de x_2 classifica precisamente essa saída como disputada. A expectativa do teste deve ser reconciliada com a opção A da L-088. app/ponto/tests/test_juiz_do_turno_parte_dois.py:166,183-185; x_2_medida.txt:43; app/docs/LEIS.md:122. |

A retirada da herança precisa preservar a RAMO2-LEI-A no feriado e respeitar a troca de vínculo. app/docs/CORTES.md:895; app/docs/LEIS.md:155.

## 3. Tamanho e simplificação

- O primeiro passe de decisão de pertencimento ocupa 60 linhas físicas. Dentro dele, 20 concentram exceções por figura, condições de concorrência, disputas e absorções especiais. app/ponto/turnos.py:1115-1174, especialmente 1129-1131,1135-1137,1144,1150-1156,1165-1167,1169-1171.
- Estimo aproximadamente 100–120 das 336 linhas formatadas para essas exceções. As outras 216–236 compreendem regras gerais, construção dos turnos e integração. A divisão exata no diff reformatado está [nao verificado].
- Há uma redundância concreta: `hasattr(b, '_papel_ata')` desativa a recuperação posicional em toda batida que passou pelo novo pareamento, pois o atributo é sempre atribuído. app/ponto/turnos.py:634,1109.
- Há também uma divergência de limites. Para o partido, `_limites_da_classe` devolve os limites do MotorBase, enquanto o motor declara intervalo zero. app/ponto/turnos.py:1233-1236; app/ponto/motor_calculo_v2.py:3349-3350.
- A simplificação deve concentrar as decisões na L-085, L-087, L-088, L-115 e L-132, com o separador da classe. A eliminação de cada exceção sem perder dias certos exige contraprova individual [nao verificado].

## 4. Perguntas novas ao DP

| Competência | Abrem/fecham | Classificação possível |
|---|---:|---|
| 10 | 25/15 | 2 certas (col788 25/09 e col868 19/10), 1 falsa (col899 26/09), 22 [nao verificado]. |
| 11 | 34/17 | 1 indicada como certa (col174 26/10, sujeita à limpeza pelo DP), 2 dependentes da ata (col130 29/10 e col277 28/10), 1 falsa (col841 19/11), 30 [nao verificado]. |
| 12 | 32/15 | 32 [nao verificado] individualmente. |

Fontes: x_2_medida.txt:43,46,53-56,152-154; x_5_os_nove_dias.md:36-46; app/docs/LEIS.md:121-122.

As três competências excedem o limite de 20 novas perguntas. O corte obriga a decisão do responsável mesmo que parte delas seja legítima. x_1_aval.txt:10.

## 5. As três saídas

| Saída | Custo e consequência |
|---|---|
| **a** | Zero linhas adicionais. Evita as regressões da parte (2), perde seus 33 acertos da ficha e mantém o caso de origem errado. x_2_medida.txt:5-9; x_5_os_nove_dias.md:1-5. |
| **b** | Novo teto proposto de **360 linhas de produto e 300 de teste**, contando código formatado. A correção das duas guardas do motor custa duas linhas; a proteção contra recorte pela ata exige intervenção adicional cujo tamanho final está [nao verificado]. app/ponto/motor_calculo_v2.py:3243,3711,730-750. |
| **c** | Uma parcela isolada com zero piora permanece [nao verificado]. A medida conjunta alcançou 768 dias, 622 fora da ficha. x_2_medida.txt:134-139. |

**Recomendação única — b.** Autorizar um novo teto para corrigir o pertencimento das marcas e concluir a obra junto com a fatia 3 do motor. A parte (2) atual deve permanecer na cópia até demonstrar os 525 minutos do caso de origem, zero piora e perguntas legítimas ao DP. x_1_aval.txt:10-11; app/docs/CORTES.md:3072-3074.

## 28/12 23:48 · sessao b732dc140366 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 5 | proximo: acertar o texto do plano | onde: app/docs/CORTES.md:2320

**DIVERGENCIA**

- 1. O contrato inclui chamados encerrados da pessoa. O corte de sigilo exige preservar os chamados internos perante o próprio titular. Acrescentar essa proteção, inclusive no histórico do supervisor que pertence ao próprio posto. app/docs/CORTES.md:2320, app/chamados/services/janela_colab.py:49.
- 2. O contrato, seção 2, exige restringir a entrada a GET. Acrescentar expressamente essa condição ao plano. app/core/views_gestao_campo.py:13.
- 3. O Pronto do x_1 exige o tempo e o caminho de teste no AVISO de cada tela. Acrescentar o caminho nos três avisos. x_1_aval.txt:15. [nao verificado]

**OBSERVACAO**

- 1. O alvo continua sendo 1 segundo, com limite de pouso de 2 segundos. x_1_aval.txt:9. [nao verificado]
- 2. Preservar a consulta de comboio com espera máxima de 30 minutos. app/docs/CORTES.md:3139.
- 3. `ligacoes_vivas` inclui ligações de contas inativas. Conferir a validade da conta pela autoridade existente. app/colaboradores/services/estrutura.py:326,335,352.
- 4. Posto sem ninguém é classificado como sem escala. Preservar essa resposta no contador. app/ponto/selecao_periodo.py:237.
- 5. Registrar a ENTRADA-DE-OBRA e conferir a dependência da releitura da Resolver, que toca o mesmo leitor. CLAUDE.md:254,273, app/docs/CORTES.md:3384.

**NAO VERIFICADO** — Registro local do aval novo, situação atual da fila, permissões efetivamente concedidas, hash Git e tempos reais. [nao verificado]

**3. Direito:** funciona no login pessoal ativo por permissão direta. app/colaboradores/mixins.py:322, app/core/tests/test_gestao_campo.py:34-79.
- Caminho existente: superusuário em `/admin/auth/user/`, editar o usuário pessoal e conceder `rbac_gestao_campo`. app/core/admin.py:114,124,153,216, app/config/urls.py:24.
- Conta ligada e postos pela Gestão de campo do computador, `/gestao-de-campo/`. app/core/urls.py:48,55,61.

**4. Leitores com ressalvas**

- `postos_e_donos` e `postos_com_equipe`: carregam todos os postos ativos e suas equipes. app/core/views_supervisao_campo.py:23,40.
- `montar_painel_operacional`: carrega a frota, escalas e chamados antes do recorte por supervisor. app/core/services/painel_op.py:68-98,246.
- `cell_ultimas_batidas`: limita a 30 batidas globais e carrega alertas do dia inteiro. app/core/cell.py:7-19.
- `qs_colaborador` e `_posto`: falta o recorte do supervisor antes do limite da busca. app/core/busca.py:116,172.
- `resolver_lavrado.fila`: carrega tabela e avisos inteiros, devolve respostas e assuntos, registra erro se falhar. `apresentar` ainda recupera tipo de ausência. app/chamados/services/resolver_lavrado.py:63,98,109,117,138-151.
- `dia_da_pessoa`: devolve objetos de perguntas com respostas. app/chamados/services/resolver.py:368-379.
- `RespostaParaTela`: expõe texto livre e pode registrar erro de resposta inválida no log. app/chamados/services/apresentacao_resposta.py:40,44, app/chamados/models.py:4488-4514.
- `contexto_calendario`: devolve tipo, ícone e rótulo específico da ausência e registra falhas no log. app/colaboradores/services/calendario.py:713,889-893,945-952.
- `montar_chamados_fio`: carrega todo o histórico da pessoa, followups com texto e anexos; registra falhas. app/chamados/services/fio.py:576-600,753,780, app/chamados/models.py:1901-1913.
- `historico_do_chamado`: devolve conteúdo de followup, descrição da auditoria e texto da resposta. app/chamados/services/historico.py:80-116,147.
- `anotar_para_o_admin`: leitura dos carimbos, com log em caso de falha. Os escritores são separados. app/chamados/services/pergunta_no_aparelho.py:40-76, app/core/observ.py:73-92. Nenhuma gravação funcional pelos leitores acima comprovada no caminho normal. [nao verificado] para os efeitos indiretos.

## 28/12 23:46 · sessao 83d0e82b72a3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor na vaga da DIA | onde: app/docs/CORTES.md:3366

**DIVERGENCIA:** nenhuma. O plano respeita o escopo, a volta adicional e a ordem autorizada. x_1_aval.txt:5-9.

**OBSERVACAO 1:** O RED precisa reproduzir também o turno completo que fazia a guarda antiga calar o turno incompleto. app/escala/servico_jornada.py:248-261.
**OBSERVACAO 2:** O K10 já responde pelas duas formas de pagamento. A cerca deve alcançar somente a cobrança nova, preservando a competência pelo dia do turno. app/folha/services/competencia_paga.py:23-59; app/docs/LEIS.md:119.
**OBSERVACAO 3:** Corrigir a linha LEI-AKITA do commit, incluindo o RED verdadeiro e todos os leitores. CLAUDE.md:62-70. [nao verificado]
**OBSERVACAO 4:** Conferir o hash manualmente. O `digest_guardado` devolve vazio quando nenhum caminho protegido muda. bin/disjuntor.py:2587-2605.
**OBSERVACAO 5:** Registrar a conferência verde e, se armado, liberar o B3 pelo novo opus independente. bin/disjuntor.py:3395-3415; .claude/skills/paradas-e-avais/SKILL.md:20-28.

**NAO VERIFICADO:** os 16 colaboradores e zero minutos são os números informados em x_1_aval.txt:3. A nova medida, a dívida final, a ref guardada e o estado da fila estão [nao verificado].

**3. Chamadores:** encontrei outras entradas de produção que passam pelos mesmos dois pontos de decisão.

- `classificar_falta` cria perguntas pelo repasse e pelas entradas pendentes. app/chamados/services/disputa_emissao.py:296,903,1366,1399,1434.
- As portas API e PWA podem criar disputas via `motivo_da_lei`. app/escala/servico_jornada.py:566; app/api/views.py:641,770; app/api/views_core.py:626,755; app/ponto/services/triagem_batida.py:676,753.
- Julgam materialização e pergunta viva. app/chamados/juizes.py:813,1693.
- Retratação ou emissão sob `--apply`. app/ponto/marcos.py:217; app/ponto/management/commands/reconciliar_grade.py:241,289; app/chamados/management/commands/retratar_chamados_lei_cala.py:30,55. O cron da grade roda sem apply. app/config/crons.py:524-526.
- Apenas auditoria F1/F3. app/chamados/management/commands/auditar_invariantes_chamados.py:1679,1811.
- `motivo_fora_da_fabrica` tem dois chamadores diretos: o filtro de repasse e a leitura de retenção. app/chamados/services/disputa_emissao.py:894; app/chamados/services/pergunta_no_app.py:196.
- O filtro alimenta cobranças pelos crons `processar_alertas_turno.py:382`, `detectar_ausencias.py:815` e `processar_alertas_avancados.py:189`, todos em app/ponto/management/commands/.
- Também alimenta o repasse manual e os leitores de tela. app/chamados/services/acoes_disputa.py:250; app/chamados/views.py:1015; app/chamados/services/fio.py:781,847.

**4. Toque do admin:** chama o cartório com `toque=True`, que pergunta pela ata. app/chamados/services/cobrar_dia.py:40-51; app/ponto/services/cartorio.py:1188,2072.
No repasse, `cobra_marcos_da_ata` passa antes da guarda da virada e pergunta diretamente pelos marcos, sem `classificar_falta`. Preservar esse caminho dispensa regra nova na tela. app/chamados/services/disputa_emissao.py:858,1312-1340.

## 28/12 23:46 · sessao 47363e08398a · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 335c2c089c1b926f76ed7e79db1e38acd7f6adb8 | proximo: prova de igualdade na sombra e medicao | onde: app/chamados/services/resolver_lavrado.py:43

**1. Igualdade da lista**

- O corte ocorre antes da partição, em conjunto. `_alcances` fecha transitivamente os vínculos atuais e os gravados, inclusive mudança de titular, pai e destino. (`app/chamados/services/resolver.py:44-47`, `app/chamados/services/lista_resolver_lavrada.py:93-135`)
- Pessoa sem caso tem suas linhas antigas retiradas. O desligado segue o mesmo critério de estado vivo da leitura integral. (`app/chamados/services/resolver_lavrado.py:45`, `app/chamados/services/painel.py:155`)
- Posto vazio continua selecionável pelo cadastro visível. Caso sem colaborador é vedado pelo modelo. (`app/chamados/services/resolver.py:111-129`, `app/chamados/models.py:52,5664`)
- O teste novo compara todos os campos gravados em quatro recortes, incluindo mudança de titular e aviso coletivo. A igualdade para toda a população da sombra permanece [nao verificado]. (`app/chamados/tests/test_resolver_lavrado.py:766-798`)

**2. Dependências de outras pessoas**

- O crédito de pergunta depende do destino vivo. O fechamento de `_alcances` preserva essa dependência. (`app/chamados/services/raiox.py:178-187`, `app/chamados/services/lista_resolver_lavrada.py:115-135`)
- Cobertura de ausência, dia e folha paga continuam consultados pelos mesmos leitores. Referências a batidas de outro titular também são carregadas. (`app/chamados/services/carga_pergunta_viva.py:96-106`, `app/chamados/services/resolver.py:164-168`, `app/chamados/juizes.py:208-212`)
- Troca de plantão avisa ambos os envolvidos. Supervisor é consultado na apresentação. Permissões e filtros continuam aplicados à lista recomposta. (`app/chamados/signals.py:482-486`, `app/chamados/services/resolver.py:272-279`, `app/chamados/services/resolver_lavrado.py:123-131`, `app/chamados/views_resolver.py:40-43`)

**3. Decisões e concorrência**

- Resolvidos saem do universo vivo. O GET usa uma fotografia consistente e substitui o alcance avisado antes dos contadores. (`app/chamados/catalogo/motor.py:24-31`, `app/chamados/views_resolver.py:243-251`, `app/chamados/services/resolver_lavrado.py:30-45`)
- Avisos recebem UUIDs próprios. O relógio confirma somente os IDs visíveis na sua fotografia, preservando avisos posteriores mesmo com empate de horários. (`app/chamados/services/lista_resolver_lavrada.py:326-330,443-475`)
- Há testes por POST real para 1, 5 e 20 pessoas, publicação concorrente e duas abas. A execução concorrente nesta leitura permanece [nao verificado]. (`app/chamados/tests/test_resolver_lavrado.py:468-513,719-743`)

**4. Chamadores e reconstrução**

- `fonte_lista_resolver`: reconciliação passa `True`; reconstrução usa o padrão `False`. (`app/chamados/services/resolver_lavrado.py:43`, `app/chamados/services/lista_resolver_lavrada.py:138,456`)
- `montar_casos`: recebe o parâmetro da fonte; leitura ao vivo usa `False`. (`app/chamados/services/lista_resolver_lavrada.py:145-146`, `app/chamados/services/resolver.py:178-179`)
- `chamados_por_lado`: recebe o parâmetro da montagem; gaveta e consulta auxiliar usam `False`. (`app/chamados/services/resolver.py:154-155,299-302`)
- Reconstrução integral ou individual conserva a partição global, a HE e a persistência. O relógio continua integral, com `--apply`, a cada dez minutos. (`app/chamados/services/lista_resolver_lavrada.py:138-146,445-475`, `app/config/crons.py:431`)
- A tela recompõe HE uma vez, respeitando a permissão de quem olha. (`app/chamados/services/resolver_lavrado.py:48-56`, `app/chamados/views.py:868-880`)

**5. Proibido e desempenho**

- O diff fornecido respeita as restrições. O escritor permanece em `_persistir`, e as regras de verbo, lado e motivo permanecem nas fontes existentes. (`app/chamados/services/lista_resolver_lavrada.py:248-270`, `app/chamados/services/resolver.py:32,47-64`)
- Conferência independente do diff integral e do hash está [nao verificado]. A cópia não contém metadados Git acessíveis.
- O POST mantém seu caminho de decisão. Os testes verificam quantidade de consultas, e a latência antes/depois permanece [nao verificado]. (`app/chamados/views_resolver.py:417-447`, `app/chamados/tests/test_resolver_lavrado.py:841-852`)

**Fila 1 — dono: construtor.** Acrescentar à prova de igualdade um alcance superior a 50 pessoas, misturando titulares com chamados e titulares exclusivamente com HE. A retirada da HE pode alterar as fronteiras dos lotes de enriquecimento, cenário ausente do teste novo. Divergência efetiva [nao verificado]. (`app/chamados/services/lista_resolver_lavrada.py:147-155`, `app/chamados/tests/test_resolver_lavrado.py:766-798`)

## 28/12 23:46 · sessao 3c27eb16e416 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 25daa1d40f067c1ee36aff6801c5b13820dc2a3e | proximo: leitura final e conferencia dos 4 dias da col297 | onde: app/ponto/motor_calculo_v2.py:2034

**1. Cura do par repetido**

- O filtro adicional exige igualdade das duas pontas. O par da ata é acrescentado uma única vez após o filtro. Permanece a regra anterior de substituição pelo dia do juiz. `app/ponto/motor_calculo_v2.py:747-750`
- Períodos diferentes sobrevivem ao filtro adicional, inclusive quando compartilham uma ponta. O teste exige três períodos distintos. `app/ponto/tests/test_par_repetido_pelo_marco.py:54-60`
- Segundos e microssegundos são recuperados da batida original. A truncagem serve somente para localizar a marca. Datetimes conscientes de fuso com o mesmo instante comparam iguais. `app/ponto/motor_calculo_v2.py:654-670`
- A ata incompleta sai antes da substituição. Um par aberto não satisfaz a igualdade com um fechado. `app/ponto/motor_calculo_v2.py:689-703`
- Não identifiquei perda do par causada pela nova condição. `app/ponto/motor_calculo_v2.py:748-750`

**2. Pausas**

- A pausa da ata é gravada em `intervalos[ent]`. O cálculo consulta pela entrada do período sobrevivente. A exclusão da cópia preserva essa ligação. `app/ponto/motor_calculo_v2.py:784`, `app/ponto/motor_calculo_v2.py:2915`
- O desconto residual de aproximadamente 118 minutos da col992 permanece na exceção expressamente autorizada em x_1. `app/ponto/motor_calculo_v2.py:3244`

**3. Herança**

- x_8 registra 26.856 dias em cada árvore, dois pares repetidos antes, zero depois e nenhuma alteração em outros dias.
- col992, 18/12, passa de 923,00 para 623,26 minutos. col200, 30/10, passa de dois pares para um, sem alteração de minutos. `x_8_medida.txt:8-12`
- A herança continua dependendo da saída anterior e do intervalo de até seis horas. `app/ponto/motor_calculo_v2.py:2837-2868`
- A comparação individual de 17, 18 e 19/12 e de 29, 30 e 31/10 nos arquivos solicitados está [nao verificado]. Os diretórios de medida não estão disponíveis na cópia.

**4. Portões**

- Dos 174 casos, x_9 informa 88 certos nos dois, 72 errados nos dois, três acertos e 11 à parte. Nenhuma regressão de certo para errado aparece na classificação. `x_9_casos.txt:4`
- **O portão de turno que não cruza ainda carece de comprovação.** A contagem fornecida contém quatro dias da col297 classificados como `cadastro, NAO CRUZA`.
- O juiz examina os marcos previstos. A travessia das batidas reais não demonstra que o turno previsto cruza. `app/escala/servico_jornada.py:104-111`
- Os marcos efetivamente recebidos pelo motor nesses quatro dias e seus números individuais estão [nao verificado]. O teste pertinente é `test_guardas_da_janela`, aplicado às marcas e ao vínculo desses dias. `app/ponto/tests/test_entrada_antes_do_marco.py:117`
- O resultado individual dos 30 dias cegos está [nao verificado].

**5. Leitores**

- Fechamento e espelho continuam usando `calcular_mes`. O aplicativo e o cartão consomem o espelho. Calendário e TXT consultam os valores lavrados nos respectivos caminhos. `app/ponto/services/fechamento.py:419`, `app/ponto/services/espelho.py:1249`, `app/api/views.py:1341`, `app/relatorios/pdf_espelho.py:240`, `app/colaboradores/services/calendario.py:773`, `app/folha/export.py:461`
- A seleção de períodos continua chamando `montar_periodos`. Sua chamada direta não alimenta células nem vínculo para a substituição pela ata. `app/ponto/selecao_periodo.py:36-40`, `app/ponto/motor_calculo_v2.py:630-634`
- Não encontrei leitor que exija a duplicação. A releitura já possui um portão específico para pares repetidos. `app/ponto/calculador/periodo.py:756-763`

**6. Testes** [nao verificado]

- col992: as marcas fornecidas produzem 299,738 + 323,521 = 623,259 minutos, antes da correção pendente da pausa.
- col200: o teste exige uma única ocorrência do par, independentemente de seu valor em minutos. Restaurar o filtro anterior derruba as duas asserções de unicidade, conforme a medida x_8. `app/ponto/tests/test_par_repetido_pelo_marco.py:43-52`
- O teste usa a fábrica e o cálculo mensal reais. A execução do RED e dos mutantes está [nao verificado]. [nao verificado]

**7. Proibido**

- Pelo diff x_6, a cura respeita o trecho autorizado e acrescenta duas linhas de produto. `app/ponto/motor_calculo_v2.py:746-748`
- A guarda de 09/2026 permanece no código. A medida de diferenças da competência não comprova alteração de números gravados. `app/ponto/services/fechamento.py:39-56`
- A inexistência de gravação em competência entregue e a identidade integral do diff contra o commit-base estão [nao verificado]. [nao verificado]

**Fila — 5 itens**

1. Code: conferir os quatro dias da col297 pelo marco efetivo do juiz. `app/ponto/motor_calculo_v2.py:2034`
2. Code: conferir os 30 casos cegos, os 11 à parte e as seis datas vizinhas nos artefatos de medida. [nao verificado]
3. Motor, fatia 3, e DP: col992, 18/12, pausa residual. `app/ponto/motor_calculo_v2.py:3244`
4. DP: col1105, 18/12, exceção autorizada em x_1. [nao verificado]
5. Motor: col1010, 05/11, exceção autorizada em x_1. [nao verificado]

## 28/12 22:27 · sessao e11c5173ec23 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 566 de 585, teste 420 de 420 | proximo: sessão executar RED-CERTO, mutantes e provas nas duas cascas | onde: app/core/tests/test_contas_setores_tela.py:57

## Entrega T1 — lote 2

Construção entregue na cópia, dentro dos dois tetos. A tela consulta o Miolo e encaminha as operações aos escritores entregues pelo lote 1. `app/core/views_contas_setores.py:411,480`

### Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Guarda por `tem_acao(usuario)` e apresentação pelo mesmo juiz. `app/core/views_contas_setores.py:108`, `app/core/views_config.py:37` |
| D-2 | Cinco endereços e atalho no hub. `app/core/urls.py:46`, `app/templates/core/config/hub.html:14` |
| D-3 | POST protegido por CSRF e portas GET de leitura. `app/core/views_contas_setores.py:124,477` |
| D-4 | Setor persistido e catálogo do Miolo. Removido `regra_contas_setores.py`. `app/core/views_contas_setores.py:142,204,304`, `app/core/tests/test_contas_setores_sombra.py:237` |
| D-5 | Universo por User, incluindo bloqueadas e contas em preparação. `app/core/views_contas_setores.py:128` |
| D-24 | Escolha de praças cadastradas por PK, com indicação das referências inativas. `app/core/views_contas_setores.py:269,496,511`, `app/templates/core/config/_contas_setores_conta.html:38` |
| D-25 | Empresa toda e aviso obrigatório. `app/templates/core/config/_contas_setores_contas.html:1` |
| D-26 | Praça, setor, busca e estado cumulativos pelo filtro universal. `app/core/filtro.py:165,195,204` |
| D-27 | Identidade, titular, vacância e histórico pela ligação. `app/core/views_contas_setores.py:265,294,439` |
| D-28 | Último acesso registrado, incluindo consulta à trilha de login. `app/core/views_contas_setores.py:128,268` |
| D-29 | Etiquetas independentes de provisória, bloqueada e pessoa desligada. `app/templates/core/config/_contas_setores_contas.html:17` |
| D-30 | Contagem das pílulas sobre a relação filtrada, excluindo bloqueadas das demais contagens. `app/core/views_contas_setores.py:167,273,281` |
| D-31 | Coluna Ainda entra pelo antigo, baseada na conversão persistida e na atividade da conta. `app/core/views_contas_setores.py:292` |
| D-32 | Níveis atuais, origens cumulativas e cobertura vigente pela mesma projeção. `app/colaboradores/queries.py:114,151` |
| D-35 | Atualização da gaveta, lista e contadores por fragmentos, com proteção de abertura aposentada. `app/templates/core/config/contas_setores.html:75,120,133` |
| D-36 | Confirmação da casa e provisória exclusivamente na resposta da gravação. `app/templates/core/config/_contas_setores_conta.html:14,27` |
| D-37 | Formulários determinados por `atos_da_conta`, rótulos de uma palavra e feedback de gravação. `app/core/views_contas_setores.py:427`, `app/templates/core/config/_contas_setores_conta.html:47` |
| D-38 | Smoke de navegação e gravação em 1440 e 375 px, incluindo Setores. `app/core/tests/test_smoke_contas_setores.py:67,128,258,261` |
| D-40 | Setores permanece em leitura. `app/core/tests/test_contas_setores_sombra.py:439` |

### RED-CERTO

Testes escritos e mutantes descritos abaixo para execução pela sessão. Resultados efetivos [nao verificado]. [nao verificado]

| RED | Defeito literal a plantar | Resposta esperada |
|---|---|---|
| R1 | Omitir `escritor.definir_pessoa(...)` ou a chamada de redefinição. | Caso JSP04 falha na ligação ou na provisória. `app/core/tests/test_contas_setores_tela.py:57` |
| R2 | `tem_acao(usuario, 'gerir_usuarios')` | Conta comum recebe abertura indevida. `app/core/tests/test_contas_setores_tela.py:96` |
| R3 | Substituir `@csrf_protect` por `@csrf_exempt` ou retirar `@require_POST`. | POST sem token ou GET da ação derruba o teste. `app/core/tests/test_contas_setores_tela.py:96` |
| R4 | `_sugestao(conta) or INDEFINIDO` em `_setor`. | Classificação persistida TI perde para o prefixo JSP. `app/core/tests/test_contas_setores_tela.py:122` |
| R5 | Acrescentar `is_active=True` à seleção da equipe. | Bloqueada desaparece. `app/core/tests/test_contas_setores_tela.py:122` |
| R28 | Acrescentar `[:1]` ao conjunto de praças do POST. | Uma das duas praças deixa de encontrar a conta. `app/core/tests/test_contas_setores_tela.py:122` |
| R29 | Unir por OR os resultados de Praça e Setor. | Interseção vazia passa a apresentar contas. `app/core/tests/test_contract_filtro_universal.py:118` |
| R30 | `base = [l for l in base for _ in l['pracas_ids'] or {None}]` | Duplicação da conta diverge do contador. `app/core/tests/test_contas_setores_tela.py:122` |
| R31 | Substituir o titular por `conta.username`. | Nome apresentado diverge da ligação. `app/core/tests/test_contas_setores_tela.py:122` |
| R32 | Remover a frase obrigatória sobre a praça. | Lista e gaveta perdem o aviso. `app/core/tests/test_contas_setores_tela.py:57,122` |
| R33 | Ler exclusivamente `conta.last_login`. | Último login registrado na trilha desaparece. `app/core/tests/test_contas_setores_tela.py:155` |
| R34 | Substituir `ultimo <= agora - timedelta(days=60)` por comparação estrita `<`. | Conta no limite de 60 dias desaparece das Paradas. `app/core/tests/test_contas_setores_tela.py:155` |
| R35 | Retirar o `continue` das pílulas vazias ou substituir `grupos = {'bloqueadas'}` por `grupos.add('bloqueadas')`. | Contagens indevidas. `app/core/tests/test_contas_setores_tela.py:155` |
| R36 | `provisoria = conta.last_login is None` | Etiqueta diverge da marca persistente. `app/core/tests/test_contas_setores_tela.py:155` |
| R37 | Substituir `Vigente — Legado` por `Sim — até 27/03/2027`. | Prazo da virada aparece antecipadamente. `app/core/tests/test_contas_setores_tela.py:122` |
| R38 | `nivel = concessao.nivel_fabrica` ou omitir `dado['origens'].append(origem)`. | Barra, nível ou origens divergem. `app/core/tests/test_contas_setores_tela.py:187` |
| R40 | Guardar `senha` em `request.session['provisoria']` e devolvê-la no GET da gaveta. | Segredo reaparece na reabertura. `app/core/tests/test_contas_setores_tela.py:57` |
| R41 | Substituir `data-confirmar` por `hx-confirm`. | Confirmação da casa desaparece. `app/core/tests/test_contas_setores_tela.py:208` |
| R42 | Omitir `queueMicrotask(atualizarLista)` ou a atualização OOB da barra. | Linha e contadores deixam de acompanhar a gravação. `app/core/tests/test_smoke_contas_setores.py:212` |
| R43 | Retirar `if (abertura !== numeroAberturaDrawer) e.preventDefault()` do `htmx:beforeOnLoad`. | POST aposentado substitui a gaveta recém-aberta. `app/core/tests/test_smoke_contas_setores.py:235` |
| R44 | Substituir `Redefinir` por `Redefinir senha` ou retirar a recusa retornada por `atos_da_conta`. | Rótulo ou botão indevido aparece. `app/core/tests/test_contas_setores_tela.py:208` |
| R45 | Omitir `app_query` dos POST ou retirar o limite de largura da gaveta. | Perda da casca ou rolagem lateral. `app/core/tests/test_smoke_contas_setores.py:128,258,261` |

### Achado para o escritor

`atos_da_conta` fornece admissibilidade pelo estado da conta. A disponibilidade de alguma praça elegível não participa dessa resposta. Se o cadastro estiver sem praças elegíveis, o formulário apresenta a situação e `_pracas` recusa a gravação. A existência desse cenário em produção está [nao verificado]. Eventual ajuste da admissibilidade pertence ao escritor, com custo estimado de uma pequena alteração e seu RED, ainda [nao verificado]. `app/colaboradores/services/contas_setores.py:115,180`, `app/templates/core/config/_contas_setores_conta.html:40`

### Testes antigos ajustados [nao verificado]

- Fixtures da sombra classificadas pelos escritores, preservando a prova da barra e dos 33 direitos. `app/core/tests/test_contas_setores_sombra.py:79,148,275`
- Selos de guarda e pureza dos GET ampliados, com inclusão das contas bloqueadas. `app/core/tests/test_contas_setores_sombra.py:49,96`
- Selo de ausência de escrita conservado na aba Setores. `app/core/tests/test_contas_setores_sombra.py:241,439`
- Filtro universal selado também para pertinência em conjuntos de praças. `app/core/tests/test_contract_filtro_universal.py:118`
- Smoke antigo ampliado para visitar Setores e smoke de gravação cobrindo classificação composta, titular, redefinição, cancelamento, resposta atrasada e troca de senha. `app/core/tests/test_smoke_contas_setores.py:67,164,258`

### Censo dos leitores e escritores

| Sítio | Responsabilidade |
|---|---|
| `app/colaboradores/mixins.py:334` | Juiz vigente dos direitos |
| `app/colaboradores/services/contas_setores.py:161,180` | Coordenação, revisão e admissibilidade |
| `app/colaboradores/services/contas_setores.py:277,285,303,340,367` | Escritores chamados pela tela |
| `app/colaboradores/services/estrutura.py:424,436` | Elegibilidade compartilhada entre busca e ligação |
| `app/colaboradores/queries.py:103,107,114` | Praças, cobertura e projeção dos módulos |
| `app/core/credenciais.py:275,385,447,468` | Marca, senha, atividade e acesso integral |
| `app/core/atos_de_gestao.py:611,651` | Atividades e Gestão de campo |
| `app/core/filtro.py:171` | Aplicador universal |
| `app/core/views_contas_setores.py:480` | Porta HTTP para o coordenador |

**LEI-AKITA:** origem=`app/colaboradores/services/contas_setores.py:161,180`; testemunha=`tem_acao` e escritores canônicos; RED=R1–R5, R28–R38, R40–R45; quem-mais-le=Contas e setores, Gestão de campo, Atividades e leitores do filtro universal; juízes novos=0; padrão=Single Source of Truth.

### Conferências e pendências

- AST dos dez arquivos Python alterados ou novos e balanceamento estático das tags dos templates conferidos.
- `git diff --check` sem ocorrências. HEAD conferido na BASE declarada.
- Compilação dos templates pelo Django, RED efetivos, mutantes mortos, suíte, bateria, navegador real e APROVA-DIFF [nao verificado]. [nao verificado]
- As 891 comparações de direitos e 378 equivalências contratuais em produção [nao verificado].

A entrega permanece no diff da cópia, pronta para as provas conduzidas pela sessão.

## 28/12 22:18 · sessao 75fb87a3aa67 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | casos 24 de 24 | produto 120 de 120, teste 240 de 240, contra 46dcf80d3 | proximo: Code conferir RED-CERTO, mutantes, suíte e sombra | onde: app/ponto/turnos.py:1093

## 1. Entrega e conferência

Diff entregue na cópia, sem commit. Os 24 casos de x_3 e os 25 cenários de x_8 estão materializados. A aprovação deles na suíte permanece [nao verificado]. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:76,132,152`.

| Conferência estática | Resultado | Onde |
|---|---:|---|
| Linhas acrescentadas de produto | 120/120 | `app/ponto/turnos.py:1008` |
| Linhas acrescentadas de teste | 240/240 | `app/ponto/tests/test_juiz_do_turno_parte_dois.py:76` |
| Sítios sem registro / registros obsoletos | 0/0 | `app/ponto/tests/test_contract_no_batida_date.py:427` |
| Composição congelada | 58 funções, coincidente com o inventário | `app/core/tests/test_medida_turno_do_par.py:142` |
| Pareadores / derivações de dia | 9/45, estáveis | `app/core/tests/test_medida_turno_do_par.py:140` |
| Universo cru / copiadores | 0/4, teto de 8 | `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:184` |
| FD6 | Os dois métodos são textualmente idênticos aos da parte (1) | `app/ponto/tests/test_o280_bateria_da_lei.py:6000` |

A sintaxe dos arquivos do diff acumulado foi conferida por AST. Suíte, RED-CERTO, execução dos mutantes e medida de produção [nao verificado]. [nao verificado]

### Quedas de x_9

| Queda | Cura |
|---|---|
| Casos 7, 8, 9, 10, 12 e 13 | `motor._ec` recebe `pk=ec.pk`. O caso 12 conserva a entrada pela conta mensal. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:45,120` |
| Caso 17 | O aparecimento de entradas sucessivas curtas deixa de marcar indevidamente as entradas anteriores. As duas saídas concorrentes recebem a disputa. `app/ponto/turnos.py:1149,1157` |
| Caso 18 | A entrada ambígua das 00:11 fica marcada. A entrada posterior conserva sua própria saída. `app/ponto/turnos.py:1157` |
| Caso 23 | Mantidos os 1.200 minutos. A fixture passa a ser 16:00–12:00, com marcos 19:00–07:00, para representar uma jornada longa cujas pontas estão mais próximas das próprias bordas, conforme x_8. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:141` |
| x_8, 01/11 | A saída anterior ao início comprovado da jornada seguinte pode fechar seu próprio par. `app/ponto/turnos.py:1119` |
| x_8, 24/09 | A saída das 04:04 fica em disputa diante da continuidade concorrente. A entrada das 06:00 conserva a saída das 23:01. `app/ponto/turnos.py:1138` |
| x_8, 28–29/10 | A disputa da madrugada deixa de absorver a entrada das 19:07, que conserva a saída das 22:01. `app/ponto/turnos.py:1149,1153` |

No x_8 de 17/10 e de 28–29/10, o teste passa a cobrar a disputa na **entrada** que está mais próxima da jornada anterior, respectivamente 08:00 e 00:43. A conferência da lista de disputas passa de inclusão para igualdade, cobrando também a ausência de marcações excedentes. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:159,174,185`.

## 2. Ordem da posse

1. Filtrar as marcas apuráveis e limpar os carimbos de julgamentos anteriores. `app/ponto/turnos.py:1024`.
2. Ler e carimbar o papel de todas as marcas pela ata antes do consumo. `app/ponto/turnos.py:1093`.
3. Consultar a vigência e os marcos da célula da jornada em instantes absolutos. `app/ponto/turnos.py:1035,1447,1668`.
4. Proteger os pares declarados, os confirmados pelos marcos e os de autoridade mista. `app/ponto/turnos.py:1123,1126,1131`.
5. Reconhecer continuidade S/E com trabalho dos dois lados, respeitando o separador da classe e a entrada seguinte comprovada. `app/ponto/turnos.py:1129,1132`.
6. Exigir confirmação ordenada dos marcos ou da ata para a pausa invertida. `app/ponto/turnos.py:1126,1141`.
7. Julgar a segunda pausa, inclusive sem saída final. `app/ponto/turnos.py:1132`.
8. Aplicar as 26 horas à volta e tratar a disputa na ponta ambígua, conservando as pernas comprovadas. `app/ponto/turnos.py:1120,1145,1150`.
9. Carimbar a saída posicional quando comprovada. `app/ponto/turnos.py:1146`.
10. Materializar os turnos a partir dos papéis decididos. `app/ponto/turnos.py:1163`.
11. Fechar somente as pontas disponíveis, respeitando as 26 horas e a posse órfã. `app/ponto/turnos.py:887,1175,1199`.
12. Emitir o C9 sobre a jornada fechada acima do previsto mais quatro horas. `app/ponto/turnos.py:1201`.

## 3. As 16 causas e a prova pela leitura

As contas abaixo são a leitura manual das marcas fornecidas. O veredito de execução dos respectivos testes permanece [nao verificado]. [nao verificado]

| Causa | Caminho das marcas e número cobrado | Cura e testemunha |
|---|---|---|
| x_5.1 — Segunda pausa | 08E/12S/13E/16S/16:30E/20S: reservar as duas pausas, fechar às 20, **720−60−30=630**. F7 e v3 F7: 08–19 menos 75 = **585**. RED_06: 08:30–17:30 menos 60 = **480**. | `app/ponto/turnos.py:1132`. `test_bateria_lavratura.py:964`, `test_o280_bateria_da_lei.py::test_F7_intervalo_dividido_em_dois`, `test_teto_pausa_batida.py:235` |
| x_5.2 — Partido | FS4: 08–12 e 12:20–19, 640 trabalhados, 160 suprimidos, **480 de dobra**. Partido noturno: 19–00:20 e 03–07, **560 trabalhados**, 20 suprimidos. RED da cauda: 18:19–22 e 01–05, com 60 fora da base, **401 na base**, 180 noturnos. | Limites Base no leitor de turnos, marcos preservados, separador zero no motor. `app/ponto/turnos.py:1221,1240`. `test_ramo2b_motor_reds.py:120`, `test_ramo2b_c2_base_da_he.py:378` |
| x_5.3 — Disputa derruba par | 08:50E/15E/16S/19E, marcos 08–17 e pausa 12–13. As entradas soltas permanecem abertas. 16S confirma o par de 15E, **60 minutos**. | `app/ponto/turnos.py:1141,1157`. `test_bateria_lavratura.py:1467,1510` |
| x_5.4 — Separador ignorado | C10: 07–13:20 e 18–19 = **440**. Variante 07–10:30 e 18–19 = **270**. F10i: 19–23:30 e 05–07 = **390**, 90 noturnos. Os vãos ultrapassam três horas. | `app/ponto/turnos.py:1133`. `test_o280_bateria_da_lei.py::test_C10_a_IDA_para_o_intervalo_se_perdoa_por_PROXIMIDADE_e_a_VOLTA_por_JUIZ`, `test_F10i_GUARDA_sem_trabalho_em_00_05_a_cauda_nao_prorroga` |
| x_5.5 — Carimbo posicional | Caso 19: 22E/02:05S/03:04S/06E. Pausa confirmada de 59, última E é saída, **480−59=421**. O caso antigo A exige 550, mas contém a divergência descrita na seção 6. | `app/ponto/turnos.py:1146,726`. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:112`, `test_bateria_lavratura.py:1425` |
| x_5.6 — Saída comprovada vira pausa | 18:51E/07:04S fecha 733 minutos. 07:32E/07:43S fecha 11. Total **744**, em dois períodos. A classificação dos 11 minutos de HE continua dependente do motor. | `app/ponto/turnos.py:1132`. `test_o280_bateria_da_lei.py::test_v3_B_I28_o_par_da_CAUDA_nao_tem_janela_e_o_dia_paga_HE` |
| x_6.A — Entrada seguinte consumida | 10:02:53–13:09:50 e 14:11:16–18:27:10. A segunda E cumpre o início 14:40: dois pares, **442,85 minutos**. A posterior de 07:05:31–11:01:49 conserva **236,30**. Na outra família, 20–00 e 01–05 são dois pares de 240; a herança existente responde pelo extra/reflexo de 120 minutos. | `app/ponto/turnos.py:1129,1132`. `test_ultimo_dia_da_competencia.py:144,153,210,215`, `test_ramo2_heranca_vao.py:466,479,490` |
| x_6.B — Autoridade mista | Ata E/S/X/S: 09:58–19:10 = 552. Pausa 15:10–17:08, **434**. Variante 15:15–17:07, **440**. As duas pontas mantêm seus carimbos de autoridades diferentes. | `app/ponto/turnos.py:1127,1134`. `test_r1_pausa_de_autoridade_mista.py:87,100,108,146,262` |
| x_6.C — Pontas reservadas | 19E/01:05S/02S/03E/07S: 02–03 vence o candidato anterior, **60 de pausa**. Ata E/S/Xi/Xi/S também reserva 14–15. Ata E/E/S/X/S conserva 14:30–15:30 como trabalho e 15:30–16:00 como pausa. No caso E/X/E/S, conserva 12–19, menos janela 60 = **360**. | `app/ponto/turnos.py:1123,1131,1153`. `test_r1_pausa_de_autoridade_mista.py:173,243,273,335` |
| x_6.D — Saída prematura | 18–04:30 menos 21–22 e 00:30–01 = **540**. Dois pares X/X reservam 14–14:30 e 15:30–16, preservando o trabalho entre eles. Após pausa 03:55–05:00, a S das 05:28 permanece interna diante da S comprovada às 07:50. | `app/ponto/turnos.py:1132,1153`. `test_motor_pareia_pelo_dna.py:91`, `test_r1_pausa_de_autoridade_mista.py:116`, `test_o95_pausa_so_absorve_quem_voltou.py:98` |
| x_7.1 — Partido | 19–23 e 06–10:30, ou DNA 16–20 e 03–07:30: **510−480=30 de HE**. Vão de 30 dos 60 devidos dá **30 indenizados**. Vão de 160 dos 180 cadastrados dá **20 indenizados**. | `app/ponto/turnos.py:1221,1240`. `test_motor_partido_dia_do_turno.py:105,110`, `test_turno_partido_zona4.py:19`, `test_ramo2b_c2h_saida.py:147` |
| x_7.2 — Fecho prematuro | 07E/11S/12E/15S/15:30E: duas pausas e **um turno aberto** às 16. 19E/01S/01:02E/02:01S/07:01S: pausa curta reconhecida geometricamente; saída comprovada às 07:01, **um turno**. | `app/ponto/turnos.py:1132,1153`. `test_alertas_nucleo.py:149`, `test_pareador_envelope_saida.py:37,47` |
| x_7.3 — Bordas da ata consumidas | Ata externa E/S: 22–06 e 08–16, **480+480**. Com geradora inválida, 22–06 menos pausa de 60 = **420**. Com geradora válida, 22–01 e 02–06, **180+240**, zero pausas entre esses turnos. | `app/ponto/turnos.py:1093,1132,1447`. `test_premarcacao_sem_marcos.py:414,458,554` |
| x_7.4 — Par posterior engolido | 20E/23S fecha 180. 23:40E/00:20S conserva **40 minutos trabalhados e noturnos**, atribuídos à sua entrada. | `app/ponto/turnos.py:1132`. `test_noturno_v4_janela_dia_do_turno.py:449` |
| x_7.5 — Tentativa desaparece | A tentativa S das 06:50 entra no lote em memória e pode consultar o turno 19–07: **300 segundos, zero conflitos**. A E às 14 conserva 60 segundos. | `app/ponto/turnos.py:1024,2704`. `test_dia_batida_c1.py:20,35` |
| x_7.6 — Volta e fecho confundidos | 06E em D, 07:30S e 08E em D+1: volta exatamente às 26 horas, pausa de 30 carimbada. S16 está às 34 horas e fica órfã. Às 08:01, a volta já passa do envelope. | `app/ponto/turnos.py:1120,1175`. `test_premarcacao_sem_marcos.py:396` |

## 4. Testes velhos e leis aplicadas [nao verificado]

| Teste | Antes → depois | Lei e sítio | [nao verificado]
|---|---|---|
| Caso3, gêmeo | Motor 360, juiz 300, um aberto → **660, fechado** | L-085/L-115. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:173` |
| Caso4b | Cobrança antiga de 146, juiz 236 | Preservado para conferência da janela no motor, L-097. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:192` |
| Caso8 | Juiz 447, motor 351 → **zero fechado** | L-087/L-088. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:209` |
| B col270 e suas duas propriedades | 421, pausa 60 → **192 confirmados, aberto** | L-087/L-088. `app/ponto/tests/test_bateria_lavratura.py:1386,1487,1504` |
| B-O272 | 810 trabalhados e 30 HE | Preservado. O 120 de HE da lei envolve o limite de cálculo do motor. L-031/L-032. `app/ponto/tests/test_o280_bateria_da_lei.py:2489` |
| C6/C6b | 300, dois abertos → **660, um fechado, pausa 60** | L-115. `app/ponto/tests/test_o280_bateria_da_lei.py:3161,3174` |
| FD6 | **120 de dobra**, preservado. Pino da lei de 100 preservado | R9b, FERIADO-12X36-PASSADA-POR-DIA. `app/ponto/tests/test_o280_bateria_da_lei.py:6000,6017` |
| F7e | Dois períodos, 60 indenizados, 90 HE → **um, 30 indenizados, 120 HE**, 630 trabalhados | L-031/L-032. `app/ponto/tests/test_o280_bateria_da_lei.py:3694` |
| F10d/v3 F10e | Dois períodos → **um, 660, zero dobra em D+1** | L-085. `app/ponto/tests/test_o280_bateria_da_lei.py:1589,4349` |
| F7f/v3 F7f | Dois períodos, 390/445,71 → **um, 480/548,57** noturnos | L-035/L-085. `app/ponto/tests/test_o280_bateria_da_lei.py:1832,4255` |
| F10h | Dois períodos, 600 de dobra, 60 indenizados → **um, 660 de dobra, zero indenizado, 480 HE100 noturna** | L-032/L-035/L-085. `app/ponto/tests/test_o280_bateria_da_lei.py:1619` |
| O73 | Dois blocos → **um período, 416, zero atraso** | L-032/L-093. `app/ponto/tests/test_o73_volta_do_intervalo.py:88` |
| Acima do teto | Aberto, zero → **570, fechado** | TETO-VIRA-AVISO. `app/ponto/tests/test_ultimo_dia_da_competencia.py:289` |
| Sem marcos de borda | Legado aberto → **um fechado às 15:51** | L-115. `app/ponto/tests/test_parear_borda_vs_intervalo.py:43` |
| Dupla entrada | Segundo par fechado → **duas entradas abertas, saída disputada** | L-088. `app/ponto/tests/test_turnos.py:25` |
| Ata muda, dois tipos anteriores | Zero pausa → **60 de pausa**, pelos dois marcos confirmados | L-087, corte A2. `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:191` |
| C15 | Saída das 21 fechava segunda entrada → **zero par fechado, duas abertas** | L-088. `app/ponto/tests/test_justificativa_sem_pk_c15.py:138` |
| Col129 | Dois turnos → **um de 780 minutos, um C9** | TETO-VIRA-AVISO. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` |
| Inventário por sítio | Registro obsoleto → **0/0** | L-085. `app/ponto/tests/test_contract_no_batida_date.py:350,427` |

Os pinos de caso3, F7e, F7g, C6c e F10h foram convertidos em cobranças efetivas da lei, retirando o `expectedFailure`. Isso evita que a geometria curada produza sucessos inesperados. As asserções continuam exigindo os números da lei. A efetiva satisfação desses pinos [nao verificado]. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:168`, `app/ponto/tests/test_o280_bateria_da_lei.py:1627,1632,1839,3190,3694`.

## 5. RED e mutantes propostos, por decisão

Os mutantes abaixo são substituições deliberadas para o Code aplicar e certificar. Nenhum deles foi executado.

| Decisão | Defeito literal que o RED deve pegar | Linha correta → mutante |
|---|---|---|
| R1 | A pausa declarada perde a ponta para uma adjacência anterior | `reservada = par == ['Xi', 'Xi'] or mista or (confirma and not borda)` → `reservada = False`. Caso 19 e autoridade mista. `app/ponto/turnos.py:1131` |
| R2 | A entrada seguinte comprovada vira volta de pausa | `continua = not borda and not nova and ...` → retirar `not nova and`. Caso de 01/11 e regressões de x_6.A. `app/ponto/turnos.py:1132` |
| R3 | A saída posterior ao envelope impede que a volta válida pertença ao turno | `(volta.timestamp-ent.timestamp).total_seconds()` → `(fim.timestamp-ent.timestamp).total_seconds()`. `test_premarcacao_sem_marcos.py:396`, `app/ponto/turnos.py:1120` |
| R4 | A disputa remove também a ponta comprovada | `alvo._em_disputa` → marcar incondicionalmente `ent._em_disputa` e `b._em_disputa`. Casos 17 e 18. `app/ponto/turnos.py:1151` |
| R5 | A geometria fecha pela posição, mas o leitor perde o carimbo | `b._saida_posicional = True` → `b._saida_posicional = False`. O caso 19 cobra o carimbo além do intervalo. `app/ponto/turnos.py:1148`, `app/ponto/tests/test_juiz_do_turno_parte_dois.py:112` |
| R6 | O leitor dos blocos do Partido recebe separador zero | Retorno Base quando `AUT_MARCOS_INTERVALO` é falso → retornar sempre os limites do motor. Caso 22. `app/ponto/turnos.py:1221`, `app/ponto/tests/test_juiz_do_turno_parte_dois.py:136` |
| R7 | O pós-fecho rouba uma saída já julgada órfã ou disputada | Retirar a guarda `_posse_orfa` e `_em_disputa` do fecho posterior. `app/ponto/turnos.py:887`. Mordida específica de cada retirada [nao verificado] |
| R8 | O par longo contabilizado desaparece do C9 | Suprimir `_declara_separado_pelo_teto(...)`. Caso 23 e três jornadas longas de x_8. `app/ponto/turnos.py:1205`. O literal textual foi conferido em `app/escala/services/cadastro_realidade.py:438` |
| R9 | Volta da geometria anterior e dos números antigos | Retirar a alternativa S/E de `if reservada or ...`. C6/F7e e casos 1–6. `app/ponto/turnos.py:1133` |
| R9b | A saída do primeiro par de FD6 é absorvida apesar do separador | Retirar `gap <= intra_max_s` da continuidade. O FD6 de hoje deve perder sua geometria dos dois pares. `app/ponto/turnos.py:1133` |
| R10 | A tentativa em memória desaparece | Reverter o dublê de `batidas_apuraveis` para a lista vazia. A janela perde a tentativa. É mutação do dublê. `app/ponto/tests/test_dia_batida_c1.py:35` |
| R11 | A pausa invertida é admitida pelo raio, mesmo com ambas as marcas próximas da volta | Retirar as duas comparações de marco mais próximo de `confirma`. Col518, casos invertidos de x_8. `app/ponto/turnos.py:1126` |
| R12 | Uma função efetivamente chamada fica ausente do inventário | Retirar `_limites_da_classe` de `COMPOSICAO_REGISTRADA`. Divergência estrutural. `app/core/tests/test_medida_turno_do_par.py:142` |
| R13 | A presença da retratada ou o fecho de ponta solta modifica o número do dia | Reverter `batidas = batidas_apuraveis(None, batidas=batidas)` para `batidas = list(batidas)`. Caso 13. Para caso 12, aceitar continuidade mesmo sem trabalho posterior comprovado. `app/ponto/turnos.py:1024,1132` |
| R14 | Uma batida cumpre o marco de outro dia pela hora isolada | `(ts - h).total_seconds()` → distância ao `h.time()` projetado sobre a data da própria marca. Casos 12/12 e 11/10 de x_8. `app/ponto/turnos.py:315` |
| R15 | Fecha par longo com ponta mais próxima da jornada vizinha, ou disputa ambas as pontas | Retirar `dur > teto and outra` da condição de disputa, ou marcar sempre `b` em vez de `alvo`. Casos 16–18 e 24/08, 17/10 e 28/10 de x_8. `app/ponto/turnos.py:1149,1150` |
| R16 | A tabela deixa passar disputa excedente ou o fecho prematuro da segunda pausa | Restaurar a comparação por inclusão das disputas no teste, ou retirar `pausa and fim is None` do produto. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:185`, `app/ponto/turnos.py:1132` |

## 6. Achados que impedem declarar verde [nao verificado]

**A col263, regressão x_5.5.** Há incompatibilidade entre a asserção antiga de 550 minutos e o critério mais estrito de x_8. A fixture tem marcos de pausa 14:00–15:00 e marcas internas 15:00E/16:00S. As duas estão mais próximas do marco da volta. A confirmação estrita de x_8 recusa esse par sem ata que o confirme. Pela leitura do ramo, o resultado pode continuar sendo 370, com a última E aberta. Mantive o teste de 550. `app/ponto/tests/test_bateria_lavratura.py:1359,1384`, `app/ponto/turnos.py:1126`. Resultado efetivo [nao verificado].

**B2, controle antigo.** Analogamente, a fixture de pausa 19:00–20:00 com marcas 18:11S/19:11S não confirma a volta pelo critério de marco mais próximo. A asserção antiga de 421 depende da autoridade efetivamente produzida pela ata. `app/ponto/tests/test_bateria_lavratura.py:1365,1388`, `app/ponto/turnos.py:1126`. Resultado efetivo [nao verificado].

**Números de x_8.** A tabela do teste mede minutos geométricos do juiz. O anexo também contém números da apuração do motor. Por exemplo, 13:00–16:16 corresponde a 196 minutos geométricos, enquanto x_8 declara 96; 21:55–01:01 corresponde a 186 pelos horários fornecidos, enquanto x_8 declara 187. Não há fundamento para fabricar a diferença no pareador. `app/ponto/tests/test_juiz_do_turno_parte_dois.py:155,158`. A reconciliação com os números integrais da ficha [nao verificado].

**Dependências do motor.** FD6, B-O272, caso4b e a classificação dos 11 minutos do B-I28 permanecem na lista do motor. Os dias de col820 sujeitos à herança também exigem a fatia 3. `app/ponto/tests/test_o280_bateria_da_lei.py:2489,6000`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:192`, `app/ponto/motor_calculo_v2.py:2802`.

## 7. O que saiu

- A decisão de continuidade que ocorria dentro do laço de fechamento, substituída pela passagem de posse. `app/ponto/turnos.py:1093,1163`.
- A leitura dos marcos internos pela data civil da marca nesse caminho, substituída pela cadeia absoluta da jornada. `app/ponto/turnos.py:1035`.
- O uso de previsto mais quatro horas como separador automático do par. O teto passa ao aviso C9. `app/ponto/turnos.py:1201`.
- As funções que deixaram de compor o juiz saíram da lista congelada, assim como os sítios obsoletos. `app/core/tests/test_medida_turno_do_par.py:142`, `app/ponto/tests/test_contract_no_batida_date.py:350`.
- Docstrings históricas que descreviam o par separado pelo teto e os resultados anteriores dos testes atualizados. `app/ponto/services/teto_na_lista.py:1`, `app/ponto/tests/test_o280_bateria_da_lei.py:1619`.

## 8. Portão restante

O caso de origem está representado por 23:36:18–06:05:33 e 07:05:05–09:21:02. A soma é **525,2 minutos 

[truncado em 20000 de 20549 caracteres]

## 28/12 21:58 · sessao 84951fa1e9e5 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 de 10, teste 60 de 60 | proximo: Code conferir RED, mutantes, suite e sombra | onde: app/ponto/motor_calculo_v2.py:746

### Decisões

- **D-1.** Exclusão do par cru com entrada e saída idênticas às da ata. Preservado o filtro pelo dia do juiz. `app/ponto/motor_calculo_v2.py:748`
- **D-2.** Dicionário `intervalos` intacto. `app/ponto/motor_calculo_v2.py:749`
- **D-3.** Comentário curto explicando a abertura gravada como saída. `app/ponto/motor_calculo_v2.py:746`
- **D-4.** Três testes pela fábrica e pelo `calcular_mes` reais, com células em memória. Ambos os cadastros selecionam `Motor12x36ComEscala`. `app/ponto/motor_calculo_v2.py:4182`, `app/ponto/tests/test_par_repetido_pelo_marco.py:38`
- **D-5.** Datas e batidas fixas nos três casos. `app/ponto/tests/test_par_repetido_pelo_marco.py:43`

### Conta à mão

| Caso | Antes, estimado | Depois, estimado |
|---|---:|---:|
| col992, 18/12 | 299,738 × 2 + 323,521 = 923,00 min | **623,26 min** |
| col200, 30/10 | 2 pares | **1 par** |

O par da col200 tem duração bruta de 239,60 minutos. O teste exige sua unicidade em toda a lista de períodos. A pausa de 118,02 minutos da col992 permanece para a fatia autorizada posteriormente. `app/ponto/motor_calculo_v2.py:748`, `app/ponto/motor_calculo_v2.py:3244`

### RED-CERTO

| Defeito | Linha atual | Linha mutante | Teste que deve cair | [nao verificado]
|---|---|---|---|
| (a) Restaurar a duplicação | `if _dmap.get(localizar(e), localizar(e).date()) != dia and (e, x) != (ent, sai)]` | `if _dmap.get(localizar(e), localizar(e).date()) != dia]` | Casos 1 e 2, duas cópias |
| (b) Comparar só entrada | Mesma linha 748 | `if _dmap.get(localizar(e), localizar(e).date()) != dia and e != ent]` | Caso 3, desaparece o par com saída diferente |
| (c) Comparar só saída | Mesma linha 748 | `if _dmap.get(localizar(e), localizar(e).date()) != dia and x != sai]` | Caso 3, desaparece o par com entrada diferente |
| (d) Suprimir o par da ata | `periodos.append((ent, sai))` | `pass` | Casos 1 e 2, nenhuma cópia. Caso 3, falta o par da ata |

A expectativa na BASE é RED nos casos 1 e 2 e passagem no caso 3. A execução permanece [nao verificado]. `app/ponto/tests/test_par_repetido_pelo_marco.py:43`

### Guardas e entrega

- Dois arquivos alterados, dentro do teto, com sintaxe verificada por AST.
- Zero juiz novo e regra de pausa preservada. `app/ponto/motor_calculo_v2.py:745`
- O teste existente B-P4b injeta deliberadamente uma cópia para conferir a releitura. Permanece intacto. `app/ponto/tests/test_o280_bateria_da_lei.py:5370`
- Os leitores incluem fechamento, espelho, cartão, calendário e exportação. `app/ponto/services/fechamento.py:419`, `app/ponto/services/espelho.py:1249`, `app/relatorios/pdf_espelho.py:180`, `app/colaboradores/services/calendario.py:782`, `app/folha/export.py:4`

### Pendências

A configuração empresarial da janela de HE não consta do dado fornecido. O teste utiliza a janela desativada e cadastro em memória para isolar a duplicação, com `SimpleTestCase`. `app/ponto/tests/test_par_repetido_pelo_marco.py:29`

RED, mutantes, suíte, impacto nas quatro competências e eventual efeito da herança de seis horas aguardam conferência pelo Code e pelo opus verificador. [nao verificado] [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 28/12 21:54 · sessao 70eb5b7e0885 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 379 de 400, teste 401 de 430 | proximo: ajustar a fixture da matriz antiga e executar RED-CERTO pela sessão | onde: app/colaboradores/tests/test_contas_setores_quadro.py:126

## Entrega T1 — lote 1

Construção dos atos concluída na cópia, sobre a BASE `aa3e65b3cd887cfb6b22756a5fdb7c255719efca`.

**Pendência identificada:** a matriz antiga classifica a própria conta do ator. D-6 passa a recusar essa operação. O ajuste necessário custa uma linha de teste, usando outro superusuário como alvo. O arquivo está fora da lista autorizada deste lote. `app/colaboradores/tests/test_contas_setores_quadro.py:126-129`

## Decisões

| Decisão | Implementação |
|---|---|
| D-6 | Recusa da própria conta, `admin` e `sistema`, compartilhada entre consulta e escritor. `app/core/credenciais.py:287` |
| D-7 | Proteção do login pessoal com frase indicando o cadastro. `app/core/credenciais.py:326` |
| D-8 | Classificação expressa pelo escritor. Campo recusado. `app/colaboradores/services/contas_setores.py:277,69` |
| D-9 | Código gerado, setor imutável e conversões obrigatórias protegidas antes da geração. `app/colaboradores/services/contas_setores.py:78-113` |
| D-10 | Atribuição com classificação composta opcional e fotografia auditada. `app/colaboradores/services/contas_setores.py:312-364` |
| D-11 | Troca delegada ao escritor dos períodos e encerramento da cobertura. `app/colaboradores/services/estrutura.py:490-531` |
| D-12 | Liberação sem alterar credenciais. Ressalva pré-virada disponível na confirmação. `app/colaboradores/services/contas_setores.py:214,321` |
| D-13 | Criação inativa, marcada e com provisória devolvida uma vez. `app/colaboradores/services/contas_setores.py:285-299` |
| D-14 | Redefinição coordenada, marca e revogação dos acessos anteriores. `app/core/credenciais.py:378-398` |
| D-15 | Exigir conserva a senha e registra a marca. `app/core/credenciais.py:361-366` |
| D-16 | Bloqueio explícito com auditoria e revogação. `app/core/credenciais.py:430-465` |
| D-17 | Reativação com provisória e recusa das contas em preparação. `app/core/credenciais.py:447-465` |
| D-18 | Classificação e substituição de pessoa desligada na mesma transação da reativação. `app/colaboradores/services/contas_setores.py:367-401` |
| D-19 | Promoção pelo escritor comum, com `senha_de_promocao`. `app/core/credenciais.py:468-486` |
| D-20 | Rebaixamento preserva senha e concessões legadas. A porta antiga delega. `app/core/credenciais.py:468-486`, `app/core/views_usuarios.py:98` |
| D-21 | Travas por PK, autoridade relida sob trava e proteção do último superusuário ativo. `app/core/credenciais.py:84,294-311` |
| D-22 | Aviso sobre a assinatura das rotinas nas confirmações de Bloquear e Rebaixar. `app/colaboradores/services/contas_setores.py:209-233` |
| D-23 | Revisão global, transação coordenada e recusa de fotografia ou ato obsoleto. `app/colaboradores/services/contas_setores.py:161-177,340-364` |
| D-24 | Conjunto de praças validadas por PK, com fotografia anterior e posterior. `app/colaboradores/services/contas_setores.py:115-129,303-309` |
| D-33 | Frases de classificação, praça e Exigir. Fotografias do coordenador excluídas da contagem de atos e efeitos. `app/core/atos_de_gestao.py:313-314,383-385` |
| D-34 | Auditoria estrita de credenciais, com estado e marca antes/depois. `app/core/credenciais.py:112,281,340-398` |
| D-39 | Fonte legada preservada. Prova das 33 respostas e 14 equivalências escrita por ato. `app/colaboradores/mixins.py:334-347`, `app/colaboradores/tests/test_contas_setores_escritor.py:617` |

## Interface entregue ao lote 2

Em `app/colaboradores/services/contas_setores.py`:

- `atos_da_conta(ator, usuario)` — admissibilidade, motivos de recusa, confirmações e aviso de assinatura. Linha 180.
- `classificar_conta(...)`, `definir_pracas(...)` — conta e revisão. Linhas 277 e 303.
- `definir_pessoa(...)` — aceita `ContaEquipe.pk` ou `usuario_id` para conta sem classificação. A tela deve enviar o ato explícito `atribuir`, `trocar` ou `liberar`. Linha 340.
- `criar_conta(...)` — retorna `(conta, revisão, senha_provisória)`. Linha 285.
- `agir_credencial(...)` — recebe `User.pk` e retorna `(usuario, revisão, senha_provisória_ou_None)`. Linha 367.

A liberação implícita de uma conta já vaga conserva a idempotência do Miolo, sem gravação adicional. A operação explícita da gaveta recebe recusa nesse estado. `app/colaboradores/services/contas_setores.py:350-358`

## RED-CERTO

Testes escritos e mutantes **descritos para execução pela sessão**. Resultado da execução [nao verificado]. [nao verificado]

Na tabela, as linhas numéricas referenciam `app/colaboradores/tests/test_contas_setores_escritor.py`, salvo indicação de outro arquivo.

| RED | Defeito literal a plantar | Resposta esperada |
|---|---|---|
| R6 | Retirar `ator.pk == user.pk` ou a proteção `{'admin', 'sistema'}` | Recusa de todos os atos protegidos. Linha 368 |
| R7 | `_motivo_login_pessoal` devolver `None` | Login híbrido indevidamente admitido derruba o teste. Linha 368 | [nao verificado]
| R8 | Aceitar `codigo='SUP99'` ou retirar a recusa de classificação definitiva | Código arbitrário e reclassificação recusados. Linhas 99, 392 |
| R9 | Retirar `(setor.pk, numero) in reservados` ou a conversão `GERENCIAJULIANI → GER01` | Criação recebe GER02 e as demais conversões conservam seus números. Linha 392 |
| R10 | Retirar `setor.pk == 'CAMPO'` da recusa | Campo recusado na classificação e criação. Linhas 282, 392 |
| R11 | Retirar `situacao='ativo'`, ignorar `_conta_ja_e_dela` ou criar colaborador para externo | Pessoa inválida recusada e externo sem ficha fictícia. Linha 412 |
| R12 | Suprimir `_encerrar_periodo` ou `encerrar_cobertura_da_ligacao` | Período anterior e cobertura encerrados. Linhas 226, 412 |
| R13 | Retirar `motivo_para_desligar_conta` do escritor de estrutura | Pessoa com postos conserva a ligação. Linha 412 |
| R14 | Inserir `resetar_senha_de_sistema` na liberação | Hash, sessão, praças e direitos preservados. Linhas 412, 617 |
| R15 | Substituir `marcar_conta_criada` por `senha = None` ou criar com `is_active=True` | Conta inativa, marcada, auditada e com provisória válida. Linha 458 |
| R16 | Gravar `last_login=None` ou omitir `revogar_acesso_web` e `_marcar_troca` | Último acesso preservado, acessos revogados e marca presente. Linha 472 |
| R17 | Inserir `set_password` ou `revogar_acesso_web` em Exigir | Senha, sessão e token conservados. Linha 472 |
| R18 | Substituir a operação explícita e sua recusa de estado por `user.is_active = not user.is_active` | Repetição do bloqueio recusada. Linha 472 |
| R19 | Omitir a redefinição na reativação ou fazer `_em_preparacao` retornar `False` | Legada recebe nova provisória e preparada permanece bloqueada. Linhas 458, 472 |
| R20 | Reativar antes da troca ou recusar classificação da bloqueada | Operação composta válida e rollback completo na falha. Linha 519 |
| R21 | Substituir `senha_de_promocao` por `None` ou omitir a trilha `alternar_super` | Provisória válida, acessos revogados e trilha presente. Linha 556 |
| R22 | Alterar senha ou chamar `user.user_permissions.clear()` no rebaixamento | Hash, grupos e direitos preservados. Linha 556 |
| R23 | Usar `atual = ator` em vez de reler o ator sob trava | Segundo ato cruzado recusado. Linha 649 |
| R24 | Substituir `aviso` por `''` | Confirmações da conta de assinatura perdem aviso e derrubam o teste. Linha 556 | [nao verificado]
| R25 | Retirar `linha.revisao != revisao` | Revisão antiga recusada mesmo para ato atualmente admissível. Linhas 201, 472 |
| R26 | Passar `estrito=False` à auditoria de credenciais | Falha propaga e desfaz o ato. Linhas 209, 519, 587 |
| R27 | Substituir validação de `_pracas` por `return sorted(ids)` | Conjunto inválido recusado integralmente. Linha 183 |
| R28 | Gravar `ids[:1]` | As duas praças são exigidas pela prova. Linhas 183, 617 |
| R39 | Omitir Exigir, contar fotografias como efeitos ou resolver autoria pelo titular atual | Frases, horários e pessoas históricas exatos. `app/core/tests/test_contas_setores_atividades.py:113` |
| R40 | Inserir `senha_temp` em `valor_depois` | Provisória, hash e token ausentes da trilha. Linhas 472, 587 |
| R46 | Consultar `modulos_em_sombra` dentro de `tem_acao` para conta classificada | Vetor legado permanece igual em cada ato de preparação. Linha 617 |

## Testes antigos ajustados [nao verificado]

- Criação e atribuição em preparação agora exigem senha utilizável, marca obrigatória e conta inativa. `app/colaboradores/tests/test_contas_setores_escritor.py:282,324`
- Teste de classificação admite conta legada bloqueada, conforme D-18. `app/colaboradores/tests/test_contas_setores_escritor.py:99`
- Testes de criação recebem a terceira posição do retorno, reservada à provisória. `app/colaboradores/tests/test_contas_setores_escritor.py:56`
- Prova de praça conserva também a fotografia da praça posteriormente inativada. `app/colaboradores/tests/test_contas_setores_escritor.py:183`

## Censo dos leitores e escritores

| Sítio | Responsabilidade |
|---|---|
| `app/colaboradores/services/contas_setores.py:161` | Coordenação, revisão e fotografia |
| `app/colaboradores/services/estrutura.py:424,482,533` | Elegibilidade, períodos, postos e trilha de ligação |
| `app/core/credenciais.py:340,385,414,447,468` | Senhas, marca, bloqueio e acesso integral |
| `app/core/views_usuarios.py:98,366` | Porta antiga delegada |
| `app/colaboradores/services/desligamento.py:244` | Bloqueio decorrente de desligamento |
| `app/core/atos_de_gestao.py:599` | Autoria histórica compartilhada por Atividades e Gestão de campo |
| `app/colaboradores/queries.py:103` | Praças elegíveis |
| `app/colaboradores/mixins.py:334` | Juiz vigente dos direitos |
| `app/core/portas.py:559` | Cadastro atualizado do escritor de privilégio |

O censo estático de privilégios retornou **zero escritas fora das portas registradas**. `app/core/censo_escritas.py:886`

## Conferência e pendências

- Sintaxe AST dos oito arquivos modificados conferida. `git diff --check` sem ocorrências.
- O selo estático antigo das credenciais apresenta seis funções acusadas na BASE e quatro na cópia, pela aplicação de seu próprio predicado AST. A triagem desse selo cabe à sessão. `app/core/tests/test_bug116_credencial_deixa_trilha.py:199-218`
- RED executados, mutantes mortos, suíte, bateria, concorrência efetiva e APROVA-DIFF [nao verificado]. [nao verificado]
- Caso JSP04 em navegador e as 891 comparações antigas mais 378 equivalências em produção [nao verificado].

**LEI-AKITA:** origem=`app/colaboradores/services/contas_setores.py:161` e `app/core/credenciais.py:340`; testemunha=`tem_acao` e escritor canônico da ligação; RED=R6–R28, R39, R40 e R46 deste lote; quem-mais-le=Atividades, Gestão de campo, credenciais e porta antiga; juízes novos=0; padrão=Single Source of Truth.

HEAD preservado. Entrega restrita ao diff da cópia. Nenhum commit, suíte, migration ou acesso à produção executado. [nao verificado]

## 28/12 21:39 · sessao b7bc9bab8abe · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: pronto | lote 1 produto 350, teste 310 | lote 2 produto 230, teste 230 | perguntas de lei: 0 | onde: app/colaboradores/services/contas_setores.py:229-376

**O que existe e o que falta**

- A página já tem as abas Contas, Setores e Atividades, no mesmo endereço e com guarda de superusuário ativo. `app/core/views_contas_setores.py:29-45,231-274`
- Setores já apresenta cinco colunas responsivas, cartões dos módulos e Só vê no pé. Ainda lê a regra estática, com cartões sem ação. `app/core/views_contas_setores.py:196-202`, `app/templates/core/config/_contas_setores_setores.html:1-23`
- O Miolo já tem catálogo, concessões, dono, fábrica e níveis Nada, Vê e Faz. `app/colaboradores/models.py:706-749`
- Os escritores de empréstimo, retirada, leitura, restauração, cobertura e Desfazer já existem. `app/colaboradores/services/contas_setores.py:229-376`
- A revisão global, a transação e a auditoria estrita já estão no coordenador. `app/colaboradores/services/contas_setores.py:137-156`
- A projeção `modulos_em_sombra` já considera a data exclusiva da cobertura e a exceção de Contas ao cobrir GER. Hoje conserva somente a origem do maior nível. `app/colaboradores/queries.py:107-136`
- Atividades já possui leitor único e autoria pelo titular no instante do ato. Faltam as frases próprias dos atos da T2. `app/core/atos_de_gestao.py:375-387,579-617`
- Os testes do Miolo já exercitam operações, expiração, concorrência, falha de trilha e Desfazer obsoleto. `app/colaboradores/tests/test_contas_setores_quadro.py:82-366`, `app/colaboradores/tests/test_contas_setores_escritor.py:441-495`
- O navegador já prova leitura nas duas cascas, em 1440 e 375 px. Falta provar as gravações e os gestos da T2. `app/core/tests/test_smoke_contas_setores.py:120-149`
- A T2 deve substituir o selo que hoje proíbe cartões clicáveis e arrastar, preservando a prova do catálogo e do desenho. `app/core/tests/test_contas_setores_sombra.py:446-466`
- A fronteira é a D-40 do pedido T1 fornecido. A implementação efetiva dessa T1 ainda está [nao verificado].
- A divisão proposta consome exatamente o teto fornecido de 580 linhas de produto e 540 de teste. O tamanho do diff futuro está [nao verificado]. [nao verificado]

=== PEDIDO

# LOTE 1 — Atos, cobertura e gaveta do módulo

PAPEL: construir

OBRA: ESCOPO-POR-BASE, tela Contas e setores que grava, bloco T2, lote 1 de 2.

APETITE: até 350 linhas de produto e 310 de teste, contando linhas que entram. Uma chamada de até 32 minutos. Os dois lotes compõem a mesma T2 e seu pouso próprio, dentro da volta autorizada para o bloco. Teto conjunto de 580/540, conforme x_7 fornecido. [nao verificado] [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

Abrir sobre a T1 completa, pela ordem do item (3) de x_1. As referências abaixo pertencem à árvore a95da61ff2e15bfac0b5bc567833f34a13a73256. Reconferir os sítios deslocados pela T1 antes do primeiro RED. [nao verificado]

CASO-DE-ORIGEM: em dados de teste, JSP04, conta comum, 28/12/2026, comp nenhuma. Sobre a atribuição da pessoa e a configuração SUP da T1, o superusuário abre Folha e convenção em DP, empresta ao SUP e lê Faz com origem DP na gaveta da conta e na do módulo. Atividades mostra autor, horário e empréstimo. As 33 respostas legadas da conta continuam iguais. `app/colaboradores/services/contas_setores.py:239-264`, `app/colaboradores/queries.py:107-136`, `app/docs/CORTES.md:2881-2897`

ARQUIVOS:

- `app/core/views_contas_setores.py`
- `app/core/urls.py`
- `app/core/atos_de_gestao.py`
- `app/colaboradores/queries.py`
- `app/colaboradores/services/contas_setores.py`
- `app/templates/core/config/contas_setores.html`
- `app/templates/core/config/_contas_setores_setores.html`
- `app/templates/core/config/_contas_setores_conta.html`
- `app/templates/core/config/_contas_setores_modulo.html`
- `app/core/tests/test_contas_setores_tela.py`
- `app/core/tests/test_contas_setores_sombra.py`
- `app/core/tests/test_contas_setores_atividades.py`
- `app/colaboradores/tests/test_contas_setores_quadro.py`
- `app/colaboradores/tests/test_contas_setores_escritor.py`

O partial do módulo é novo. `test_contas_setores_tela.py` é esperado da T1, conforme x_7. [nao verificado]

leitores:

- `app/colaboradores/mixins.py:334-347` — `tem_acao`, autoridade vigente.
- `app/core/views_contas_setores.py:108-114` — respostas dos 33 direitos de hoje.
- `app/core/views_contas_setores.py:145-202` — blocos, resumo e colunas existentes.
- `app/colaboradores/models.py:706-764` — catálogo, concessões e conta classificada.
- `app/colaboradores/models.py:787-817` — períodos de cobertura e revisão.
- `app/colaboradores/queries.py:107-136` — projeção compartilhada para a virada.
- `app/colaboradores/services/estrutura.py:335-345` — ligação viva e identificação do titular interno ou externo.
- `app/core/atos_de_gestao.py:533-617,634-685` — Atividades e Gestão de campo.
- `app/core/models.py:349-379` — trilha auditada.
- `app/templates/core/_drawer_generico.html:13-46,87-101` — gaveta da casa.
- `app/templates/core/_dialogo.html:247-263` — confirmação.
- `app/core/respostas.py:195-207` — fragmento e feedback.

escritores:

- `app/colaboradores/services/contas_setores.py:137-156` — coordenador transacional.
- `app/colaboradores/services/contas_setores.py:263-264` — `emprestar_modulo`.
- `app/colaboradores/services/contas_setores.py:268-270` — `tirar_emprestimo`.
- `app/colaboradores/services/contas_setores.py:274-278` — `definir_leitura`.
- `app/colaboradores/services/contas_setores.py:281-285` — `voltar_fabrica`.
- `app/colaboradores/services/contas_setores.py:349-366` — `iniciar_cobertura`.
- `app/colaboradores/services/contas_setores.py:370-376` — `encerrar_cobertura`.
- `app/colaboradores/services/contas_setores.py:333-345` — encerramento pela ligação.
- `app/core/observ.py:94-152` — auditoria estrita.
- `app/core/portas.py:473-479` — registro dos escritores existentes.

decisoes:

- D-1. Página, gavetas e ações exigem `tem_acao(ator)` sem argumentos, exclusivamente para superusuário ativo. Preservar a recusa direta de conta comum, anônima e inativa. `app/colaboradores/mixins.py:334-347`, `app/core/views_contas_setores.py:29-45`

- D-2. Acrescentar GET `modulo/<codigo>/` sob o endereço existente, com 404 para módulo desconhecido. `app/core/urls.py:46-47`, `app/core/views_contas_setores.py:278-281`

- D-3. Todos os atos usam o POST `acao/` entregue pela T1, com CSRF obrigatório e despacho explícito de operações e parâmetros. Os GET permanecem puros. `app/core/views_contas_setores.py:29-36`, `app/core/urls.py:46-47`

- D-4. As cinco colunas leem `SetorAcesso`, `ModuloAcesso` e `ConcessaoModulo.nivel_atual`. Fábrica vem de `nivel_fabrica`; contagem das contas vem do universo preparado pela T1. `app/colaboradores/models.py:706-764`

- D-5. Cada cartão distingue módulo próprio de empréstimo recebido. Módulo emprestado aparece em amarelo com a frase “Emprestado de [setor dono]”. `app/colaboradores/models.py:725-737`, `app/colaboradores/queries.py:116-124`, `app/docs/CORTES.md:2891`

- D-6. O clique no cartão abre a gaveta do módulo, mostrando os cinco setores e seus níveis persistidos Nada, Vê e Faz. A titularidade do módulo permanece com seu dono. `app/colaboradores/models.py:722-749`

- D-7. **Emprestar** chama `emprestar_modulo(modulo, origem, destino, ator, revisao)` para conceder Faz no módulo inteiro. A origem é o setor dono. Trilha `ConcessaoModulo/emprestar_modulo`. `app/colaboradores/services/contas_setores.py:239-264`

- D-8. Cada destinatário recebe sua concessão independente. O empréstimo permanece até retirada ou mudança expressa do nível. O cartão recebido jamais oferece reempréstimo. `app/colaboradores/services/contas_setores.py:229-270`

- D-9. Contas da equipe, Sistema e Minha equipe jamais admitem empréstimo Faz. Campo ainda não recebe empréstimos. O servidor recusa a tentativa direta, inclusive com origem forjada. `app/colaboradores/services/contas_setores.py:239-248`, `app/docs/CORTES.md:2890`

- D-10. A escolha Vê ou Nada chama `definir_leitura`. Trilha `ConcessaoModulo/definir_leitura`. Os módulos protegidos admitem configuração desses dois níveis nos setores destinatários, conforme o escritor existente. `app/colaboradores/services/contas_setores.py:273-278`, `app/colaboradores/tests/test_contas_setores_quadro.py:199-215`

- D-11. O setor dono conserva Faz. Seus controles de alteração de nível ficam ausentes. `app/colaboradores/services/contas_setores.py:229-236`

- D-12. **Restaurar**, na concessão emprestada, chama `tirar_emprestimo`, voltando ao nível original de fábrica. Trilha `ConcessaoModulo/tirar_emprestimo`. Uma concessão originalmente Vê volta a Vê. `app/colaboradores/services/contas_setores.py:267-270`

- D-13. **Restaurar**, no quadro completo, chama `voltar_fabrica`. Restaura as 70 concessões em uma transação, preservando titulares, setores das contas, praças e coberturas. Trilha `ConcessaoModulo/voltar_fabrica`. `app/colaboradores/services/contas_setores.py:280-285`, `app/colaboradores/tests/test_contas_setores_quadro.py:345-354`

- D-14. Restaurar desaparece quando o respectivo nível ou quadro já está no padrão de fábrica. As operações sem mudança de estado não geram botão nem trilha repetida. `app/docs/LEIS-UI.md:39-54`, `app/colaboradores/models.py:739-748`

- D-15. **Cobrir**, na gaveta da conta classificada com titular vivo, chama `iniciar_cobertura`, com a PK de `ContaEquipe`, setor coberto e data final obrigatória. Trilha `CoberturaSetor/iniciar_cobertura`. `app/colaboradores/services/contas_setores.py:349-366`

- D-16. A cobertura admite outro setor administrativo, inclusive TI, titular interno ou externo. Recusar vaga, setor próprio, Campo, data inválida, data igual ou anterior a hoje e segunda cobertura vigente. `app/colaboradores/services/contas_setores.py:68-75,349-366`, `app/colaboradores/tests/test_contas_setores_quadro.py:123-198,241-253`

- D-17. A cobertura pertence à ligação da pessoa. Troca ou liberação da conta encerra a cobertura anterior na transação de estrutura, preservando o histórico. `app/colaboradores/services/estrutura.py:518-520`, `app/colaboradores/services/contas_setores.py:333-345`

- D-18. A data final é exclusiva pela data civil local. Exibir “Cobrindo [setor] — encerra em DD/MM/AAAA” e esclarecer que naquele dia já deixa de contribuir. Ontem contribui, na data final e depois dela deixa de contribuir, inclusive sem escrita no banco. `app/colaboradores/queries.py:107-113`, `app/colaboradores/tests/test_contas_setores_quadro.py:217-239`

- D-19. A configuração resultante toma o maior nível entre setor próprio, concessão e cobertura. Cobrir GER jamais acrescenta Contas da equipe. Direitos de origem própria são conservados. `app/colaboradores/queries.py:115-136`

- D-20. **Encerrar** chama `encerrar_cobertura` exclusivamente quando há cobertura vigente. Trilha `CoberturaSetor/encerrar_cobertura`. O encerramento antecipado retira imediatamente sua contribuição. `app/colaboradores/services/contas_setores.py:326-330,369-376`

- D-21. A gaveta do módulo apresenta duas listas, Faz e Vê, consumindo a mesma projeção que a T1 usa na gaveta da conta. Completar `modulos_em_sombra` somente onde a T1 ainda não tiver conservado todas as origens pertinentes. Uma conta aparece uma vez, pelo maior nível. Nada não entra nessas listas. `app/colaboradores/queries.py:107-136`

- D-22. Cada conta da gaveta do módulo apresenta código, titular vivo ou indicação de vaga, setor e origem da configuração. Sem classificação persistida, indicar pendência de definição. Bloqueadas conservam sua etiqueta e o acesso integral ativo aparece identificado pelo mesmo tratamento da gaveta da conta. A lista descreve a configuração para a virada. `app/colaboradores/models.py:751-764`, `app/colaboradores/services/estrutura.py:335-345`, `app/templates/core/config/_contas_setores_conta.html:1-15`

- D-23. Quando um módulo aparece por cobertura, a gaveta do módulo e a da conta mostram o setor coberto e a mesma data final. Quando aparece por empréstimo, ambas mostram o dono original. `app/colaboradores/queries.py:119-136`

- D-24. Exibir em Setores e nas duas gavetas: **“Configuração para a virada. Emprestar, cobrir e restaurar ainda não mudam o acesso de ninguém.”** Preservar o aviso de avaliação da página. `app/templates/core/config/contas_setores.html:37-40`, `app/docs/CORTES.md:2887,2893`

- D-25. Todos os atos levam a revisão da fotografia exibida e passam pela única trava de `RevisaoContas`. Reler a autoridade do ator sob a disciplina de travas herdada da T1, inclusive se outro administrador o rebaixou ou bloqueou. `app/colaboradores/services/contas_setores.py:28-35,137-156`, `app/colaboradores/mixins.py:334-347`

- D-26. Dois superusuários partindo da mesma revisão têm no máximo um ato confirmado. O segundo recebe recusa informativa e quadro atualizado, sem reaplicação automática da intenção. Pode executar novo ato após conferir a revisão recebida. `app/colaboradores/tests/test_contas_setores_escritor.py:441-495`

- D-27. `LogAuditoria` recebe o ator, instante, alvo, antes, depois e revisão pela trilha estrita do coordenador. Falha de auditoria desfaz a gravação completa. `app/colaboradores/services/contas_setores.py:137-156`, `app/core/models.py:349-379`

- D-28. Atividades reconhece empréstimo, retirada, alteração de nível, restauração, início e encerramento de cobertura no leitor `atos_de_gestao`. As frases identificam módulo, setor, conta ou período pelos dados da trilha. A autoria humana vem da ligação no instante do ato. `app/core/atos_de_gestao.py:375-387,416-454,533-617`

- D-29. O fechamento automático pela troca de titular conserva sua trilha estrita e o vínculo com o ato de troca. Preservar a história da pessoa e evitar contagem duplicada do mesmo clique. `app/colaboradores/services/contas_setores.py:333-345`, `app/core/atos_de_gestao.py:562-602`

- D-30. Toda operação oferece confirmação pelo diálogo da casa, com o módulo, setor ou conta e a consequência antes do sim. Cancelar não envia POST. `app/templates/core/_dialogo.html:247-263`

- D-31. Sucesso e recusa de negócio retornam fragmentos HTML com o quadro, revisão e gaveta pertinentes atualizados e feedback da casa. Preservar filtros, aba, `app=1` e a proteção da gaveta aberta pela T1. `app/core/respostas.py:195-207`, `app/templates/core/_drawer_generico.html:13-46`

- D-32. Rótulos dos atos têm uma palavra: Emprestar, Vê, Nada, Cobrir, Encerrar e Restaurar. Faz é o nível concedido pelo ato Emprestar. Nome do módulo e etiquetas são identificação. `app/docs/LEIS-UI.md:39-61`, x_6 item (6) e x_2 fornecidos.

- D-33. Neste lote, todos os atos ficam utilizáveis por formulário e clique. Arrastar e Desfazer entram no lote 2. `app/docs/CORTES.md:2891`, `app/core/tests/test_contas_setores_sombra.py:446-466`

RED:

| Caso e resposta esperada | Defeito literal a plantar |
|---|---|
| R1. JSP04/SUP recebe Folha de DP na tela e nas duas gavetas. | Despachar Emprestar sem chamar `emprestar_modulo`. |
| R2. Guarda de GET e POST direto. | Usar `tem_acao(ator, 'gerir_usuarios')`. |
| R3. POST com CSRF e GET puro. | Aplicar `@csrf_exempt` à ação ou aceitar GET para gravar. |
| R4. Quadro lê concessão persistida. | Montar a coluna por `nivel_fabrica` em vez de `nivel_atual`. |
| R5. Empréstimo identifica DP como origem. | Mostrar o setor destinatário como origem. |
| R6. Dois destinatários independentes. | Alterar todas as concessões do módulo ao emprestar para um setor. |
| R7. Reempréstimo recusado. | Omitir a comparação `origem != concessao.modulo.setor_dono_id`. |
| R8. Três módulos protegidos e Campo recusam Faz. | Retirar `emprestavel` ou a recusa de destino CAMPO. |
| R9. Dono conserva Faz. | Retirar `destino == concessao.modulo.setor_dono_id`. |
| R10. Vê e Nada gravam os níveis escolhidos. | Chamar sempre `emprestar_modulo` ao selecionar um nível. |
| R11. Retirada volta à fábrica daquele destinatário. | Gravar sempre `'nada'`. |
| R12. Restaurar quadro preserva conta, praça e cobertura. | Incluir `CoberturaSetor` na restauração. |
| R13. Quadro original não oferece Restaurar. | Renderizar Restaurar incondicionalmente. |
| R14. Cobertura exige titular e setor admissível. | Retirar a recusa de ligação inexistente ou de setor próprio. |
| R15. Cobertura exige data final posterior a hoje. | Aceitar `data_fim <= hoje` ou campo vazio. |
| R16. Uma cobertura vigente por pessoa. | Substituir a cobertura aberta sem recusa. |
| R17. Expiração exclusiva nas duas gavetas, sem escrita. | Trocar `data_fim__gt=hoje` por `data_fim__gte=hoje`. |
| R18. Cobertura de GER preserva a exclusão de Contas. | Retirar a condição `modulo_id == 'contas_equipe'`. |
| R19. Nível próprio maior permanece. | Sobrescrever o resultado próprio com qualquer nível da cobertura. |
| R20. Encerrar retira contribuição imediatamente. | Omitir a gravação de `fim_antecipado`. |
| R21. Troca e liberação encerram a cobertura anterior. | Omitir `encerrar_cobertura_da_ligacao`. |
| R22. Contas que fazem e veem coincidem com a gaveta da conta, inclusive quando a cobertura muda o nível. | Montar a lista apenas por `ContaEquipe.setor_id`. |
| R23. Titular externo e vaga aparecem corretamente. | Usar `username` como nome da pessoa. |
| R24. Revisão obsoleta e duplo clique não sobrescrevem o primeiro ato. | Retirar `linha.revisao != revisao`. |
| R25. Dois superusuários disputam empréstimo ou restauração. | Retirar `select_for_update` da revisão. |
| R26. Ator que perdeu acesso não grava. | Usar a autoridade obtida antes da trava, sem releitura. |
| R27. Falha da trilha deixa quadro, revisão e cobertura iguais. | Trocar `estrito=True` por auditoria best effort. |
| R28. Atividades apresenta o ato e o titular histórico. | Omitir `emprestar_modulo` do leitor ou usar o titular atual. |
| R29. Cancelar confirmação não emite POST. | Retirar `data-confirmar` do formulário. |
| R30. Fragmento atualizado sem recarga. | Responder sucesso sem atualizar quadro e revisão. |
| R31. Botões com uma palavra. | Renderizar “Voltar ao padrão de fábrica” como rótulo de botão. |
| R32. As 33 respostas e as 14 equivalências permanecem iguais após cada ato. | Fazer `tem_acao` consultar `modulos_em_sombra`. |

Fundamento dos RED: D-1 a D-33, `app/colaboradores/tests/test_contas_setores_quadro.py:82-366`, `app/colaboradores/tests/test_contas_setores_catalogo.py:70-152`, `app/colaboradores/tests/test_contas_setores_escritor.py:441-495`.

GUARDA:

- Reutilizar a matriz do Miolo. Os RED novos atravessam a porta HTTP e a apresentação, além das lacunas da projeção compartilhada. `app/colaboradores/tests/test_contas_setores_quadro.py:123-366`
- Preservar o contrato da T1 para titular, praça, credenciais, proteção do último superusuário e filtros. A T2 completa a fronteira D-40 fornecida. [nao verificado]
- Ajustar o selo U8 somente para admitir o clique e os novos atos do quadro. A recusa de arrastar permanece até o lote 2. `app/core/tests/test_contas_setores_sombra.py:446-466`
- Preservar os leitores históricos, a autoria externa e a trilha única de Atividades. `app/core/tests/test_contas_setores_atividades.py:58-110`
- Seguram a entrega abertura indevida, nível errado, divergência entre gavetas, perda de atualização, cobertura fora do período, ato sem trilha, erro de página ou regressão do caso de origem. `CLAUDE.md:12-34,46-49`

PROIBIDO:

Virada, mudança de `tem_acao`, redefinição automática de senha por cobertura, mudança de setor da conta, abertura de Campo, concessão territorial, juiz novo, escritor paralelo, migration, cron, ORM de gravação na view, direito avulso, nome de direito interno no HTML, diálogo nativo, CSS novo onde existe componente, botão sem ação, operação em conta real, motor, batida, folha, arquivo fora da lista, suíte ou migrate pelo construtor, commit pelo construtor. `app/docs/CORTES.md:2887-2897`, `CLAUDE.md:12-34`, `.claude/skills/codex-e-agentes/SKILL.md:19-45`

ENTREGA:

Primeira linha do r.md:

`RESUMO: verde|achado | produto N de 350, teste N de 310 | proximo: <passo

[truncado em 20000 de 35052 caracteres]

## 28/12 21:35 · sessao 7dd38b70ac30 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: abrir construtor em copia | onde: app/ponto/motor_calculo_v2.py:741-745

DIVERGENCIA: nenhuma encontrada entre o roteiro e as regras vigentes (CLAUDE.md:196, app/docs/CORTES.md:3365).

OBSERVACAO
1. O conserto na origem, pela igualdade das duas pontas, respeita o escopo autorizado e o padrão Single Source of Truth (x_1_aval.txt:5-10, CLAUDE.md:11-14).
2. Os testes vermelhos, os três dias excepcionados e a medida na sombra correspondem ao aval (x_1_aval.txt:5-8, app/docs/CORTES.md:3365).
3. A volta intermediária, a inteira certificada e as leituras paralelas estão na ordem correta (CLAUDE.md:150-153, app/docs/CORTES.md:3372).
4. O rearme do B3 cabe à autoridade do aval. O APROVA-DIFF manual continua necessário pelo corte anterior (app/docs/CORTES.md:3365, .claude/skills/paradas-e-avais/SKILL.md:20-38).
5. A regravação deve considerar todas as competências e empresas elegíveis afetadas pela parte (1) completa, inclusive a 10 se elegível (app/docs/CORTES.md:1423).
6. A ficha do gabarito deve preceder as novas medidas da parte (2) e da fatia 1, conforme a expressão «antes de rodar qualquer medida» (app/docs/CORTES.md:3428-3432).
7. Leitores da lista:
   - Motor 12x36, comercial e plantão. O partido retorna antes da substituição (app/ponto/motor_calculo_v2.py:616-627,3177,3325,3636,3979).
   - Seleção de períodos, que cria motor sem células alimentadas (app/ponto/selecao_periodo.py:36-40, app/ponto/motor_calculo_v2.py:628-633,916).
   - Fechamento, espelho e, indiretamente, TXT. A repetição infla as somas (app/ponto/services/fechamento.py:419, app/ponto/services/espelho.py:1231, app/folha/export.py:461).
   - A releitura considera a cópia um defeito e zera suas rubricas. Nenhum leitor examinado depende da duplicação legítima (app/ponto/calculador/periodo.py:721-759).

NAO VERIFICADO: registro do novo aval no CORTES, identidade do comboio c28, dados completos dos casos, elegibilidade atual das competências e resultado das provas futuras [nao verificado].

## 28/12 21:32 · sessao c8325c82c6ce · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 6 | proximo: completar item 5 do roteiro | onde: CLAUDE.md:150-153

**DIVERGENCIA 1:** O rito do item 5 não inclui expressamente a volta intermediária. A regra exige `bin/volta_intermediaria.sh` antes do verificador e da inteira. Correção mínima: acrescentar essa etapa antes do item 5(c). CLAUDE.md:150-153.

**OBSERVACAO 1:** O aval x_1 autoriza a cura na origem, pelo par cru completo, preservando o juiz e as pausas. As três exceções estão expressamente autorizadas. app/ponto/motor_calculo_v2.py:741-745.

**OBSERVACAO 2:** A inteira antes da leitura final, as leituras paralelas e o pedido de rearme do B3 estão corretos. .claude/skills/cura-e-selos/SKILL.md:50, app/docs/CORTES.md:3372, .claude/skills/paradas-e-avais/SKILL.md:20-28.

**OBSERVACAO 3:** A regravação prevista respeita a regra vigente, inclusive a elegibilidade condicional da competência 10. .claude/skills/dinheiro-e-exportacao/SKILL.md:20-35.

**OBSERVACAO 4:** A nova junção e medida são obrigatórias. Conferir a ficha do gabarito antes da medida da parte (2). app/docs/CORTES.md:3428,3432.

**OBSERVACAO 5:** Leitores diretos: motores 12x36, Comercial, Plantão e Intermitente por herança. O Partido sai antes do filtro. `selecao_periodo` usa motor sem células alimentadas. app/ponto/motor_calculo_v2.py:616-633,916,3177,3325,3636,3979,4018, app/ponto/selecao_periodo.py:37-40.

**OBSERVACAO 6:** Nenhum leitor examinado depende da duplicação original. Fechamento e espelho consomem os períodos calculados. A releitura protege contra duplicatas e o teste B-P4b injeta sua própria cópia. app/ponto/services/fechamento.py:1283-1292, app/ponto/services/espelho.py:82-84, app/ponto/calculador/periodo.py:721-756, app/ponto/tests/test_o280_bateria_da_lei.py:5436-5452.

**NAO VERIFICADO:** Registro de x_1 no CORTES.md, identidade da árvore c28, dados completos dos dois casos, estado atual das competências e resultados das provas ainda pendentes.

## 28/12 21:29 · sessao f7b93af32e86 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: ajustar o rito e reconferir | onde: .claude/skills/cura-e-selos/SKILL.md:50-51

**DIVERGENCIA 1** — O roteiro põe a inteira depois da leitura final. A regra exige «Suite INTEIRA [...] VERDE» e o opus «depois dela». O aval permite as duas leituras em paralelo. Correção mínima: certificar a inteira antes de abrir ambas. .claude/skills/cura-e-selos/SKILL.md:50-51, app/docs/CORTES.md:3373.

**OBSERVACAO 1** — Escopo correto: retirar somente o par idêntico, conservar períodos distintos e manter o dicionário de pausas. app/ponto/motor_calculo_v2.py:741-745, x_1_aval.txt:5-10.

**OBSERVACAO 2** — Os portões dos 174 e dos 30 casos foram recuperados, respeitadas as três exceções expressas. app/docs/CORTES.md:3365, x_1_aval.txt:7.

**OBSERVACAO 3** — Regravação correta. A 10 depende também de ausência de tranca e holerite publicado. Exigir prova de frota e hash antes/depois das exportadas. .claude/skills/dinheiro-e-exportacao/SKILL.md:20-34.

**OBSERVACAO 4** — Rearme B3 e recomposição da parte (2) e da fatia 1 estão previstos corretamente. .claude/skills/paradas-e-avais/SKILL.md:20-33, app/docs/CORTES.md:3432.

**OBSERVACAO 5** — Leitores: 12x36, Comercial, Plantão e variantes. Partido retorna antes do trecho alterado. app/ponto/motor_calculo_v2.py:588,616-627,3177,3325,3636,3979,4018.

**OBSERVACAO 6** — `calcular_mes` percorre cada par, alimentando a herança de seis horas e as somas. `montar_periodos_de` também recebe a lista. Nenhum leitor encontrado depende da duplicação. app/ponto/motor_calculo_v2.py:2742,2795-2826,2878,324-354, app/ponto/selecao_periodo.py:37-40.

**OBSERVACAO 7** — `guardado=nenhum` não fornece digest. O laudo deve vincular a aprovação manual ao diff e à árvore efetivos. bin/disjuntor.py:2603-2605,4937-4942.

**NAO VERIFICADO** — Registro local do aval das 21:25, identidade da árvore c28, cadastros atuais, resultados da medida e cumprimento dos portões.

## 28/12 21:27 · sessao 1e68d2f0f8b1 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | teto 640 de produto e 640 de teste | números com leitor 1 de 4 | recomendação: confirmar o login pessoal como entrada e aprovar somente as leituras que já têm fonte na casa | onde: app/docs/CORTES.md:2433

## 1. Contrato das três telas

A contagem acima considera um leitor de postos descobertos pela regra atual. Os quatro números completos da versão 4 ainda dependem de leitores adicionais. Nenhuma fórmula de negócio deve nascer no celular. app/core/views.py:661, app/docs/LEIS-UI.md:23.

### Meu dia

| O que o protótipo mostra | Leitor e destino nesta fatia |
|---|---|
| 1. Postos totalmente descobertos | `montar_painel_operacional` devolve postos classificados como descobertos. Reaproveitar a contagem existente, com o alcance do supervisor e a situação atual da cobertura explicitada. app/core/services/painel_op.py:253, app/core/views.py:661. |
| 2. Posições sem cobertura | Sem leitor do saldo exato. O painel tem previsto e presença, mas seu `total` representa a equipe cadastrada. Fora. app/core/services/painel_op.py:257,268. |
| 3. Coberturas em andamento | Sem leitor da situação exigida pelo protótipo. Fora pelo x_3. app/docs/CORTES.md:3054. |
| 4. Pendências que pedem ação do supervisor | Sem leitor exato. `exige_o_admin` conta validar e decidir, mas a responsabilidade individual do supervisor e os pedidos de autorização ainda faltam. Fora o total integral. app/chamados/services/verbos.py:25. |
| Lista de postos totalmente descobertos | A mesma lista classificada que alimenta o primeiro número. app/core/services/painel_op.py:260. |
| Lista de posições vagas, com e sem substituto | Sem leitor completo. Fora pelo x_3. app/docs/CORTES.md:3057. |
| Quantidade de vagas sem solução | Sem leitor. Fora pelo x_3. app/docs/CORTES.md:3054. |
| Lista e quantidade de coberturas atrasadas | Sem leitor. Fora pelo x_3. app/docs/CORTES.md:3054. |
| Lista e quantidade de substitutos que chegaram | Sem leitor da situação definitiva. Fora pelo x_3. app/docs/CORTES.md:3055. |
| Lista de respostas para validar | `resolver_lavrado.fila` devolve casos com lado, verbo, motivo e resposta. Entra para consulta dos casos do recorte. app/chamados/services/resolver_lavrado.py:104. |
| Lista de pedidos para autorizar e respectivos totais | Sem leitor confirmado. Fora. [nao verificado] |
| Últimas batidas, 2, 4 e 8 horas, e quantidade | `cell_ultimas_batidas` lê marcações cruas e geofence. Reaproveitar a leitura com janela e recorte parametrizados, antes do limite de resultados. app/core/cell.py:7. |
| Busca de pessoas e postos | `qs_colaborador` e `_posto`, limitados ao universo autorizado antes da busca. app/core/busca.py:116,172. |
| Comece por aqui, três primeiros e fila completa | Sem leitor da ordem de prioridade da versão 4. Fora essa ordenação. app/docs/CORTES.md:3054. |
| Todos os casos por posto | `tarefa_do_dia` devolve ações exigíveis por marco e responsável. A Resolver fornece casos da central para consulta. app/chamados/services/tarefa_do_dia.py:43,1300. |
| Com você, com o colaborador, com o DP | Há leitores de verbo, departamento e responsável. Sem leitor da partição exata nesses três grupos. Fora os três contadores. app/chamados/services/verbos.py:30, app/chamados/utils.py:40. |
| Ocupação por posto, barra e proporção | Sem leitor do denominador operacional completo da versão 4. Fora. app/core/services/painel_op.py:253. |
| Postos em ordem e quantidade | Sem leitor confirmado de posto sem qualquer caso do protótipo. Fora. [nao verificado] |
| Casos resolvidos hoje e quantidade | `dia_a_dia` devolve atos humanos, sem equivalência confirmada com casos resolvidos. Fora. app/core/atos_de_gestao.py:603. |
| Posto mais próximo, visita registrada e horário | Sem leitor confirmado. Fora. [nao verificado] |
| Próximo compromisso e solicitações à central | Sem leitor confirmado. Fora. [nao verificado] |

### Postos e detalhe do posto

| O que mostra | Leitor e destino |
|---|---|
| Todos, quantidade e lista | `postos_e_donos` devolve posto ativo, praça, empresa e dono. Entra limitado ao recorte. app/core/views_supervisao_campo.py:23. |
| Falta gente, quantidade e lista | Sem leitor completo que inclua substituições. Fora. app/docs/CORTES.md:3057. |
| Completos, quantidade e lista | Mesma dependência. Fora. app/core/services/painel_op.py:243. |
| Equipe, quantidade e nomes | `postos_com_equipe` já devolve esses campos. Entra. app/core/views_supervisao_campo.py:40. |
| Pessoas em turno agora | `gaveta_posto.equipes` devolve cada pessoa com turno aberto ou `None`. Entra. app/colaboradores/services/gaveta_posto.py:28. |
| Quem falta e quem vem substituir | Sem leitor exato. Fora pelo x_3. app/docs/CORTES.md:3054. |
| Empresa, praça e município | Cadastro do posto e leitor de postos e donos. app/colaboradores/models.py:219,230,231, app/core/views_supervisao_campo.py:23. |
| Escala de cada integrante | `equipe_com_escala` devolve escala vigente e eventual posto diferente da escala. Entra. app/colaboradores/services/gaveta_posto.py:39. |
| Dia, Noite, Folga, suas listas e contadores | Sem leitor desses três agrupamentos prontos. Fora os agrupamentos. app/colaboradores/services/gaveta_posto.py:39. |
| Semana, dias previstos, trabalhados e folgas | `semana` devolve a grade com sete dias, equipe e situação de cada dia. Leitor existente, mas fica para outra fatia pelo custo. app/colaboradores/services/gaveta_posto.py:53. |

### Pessoa — Hoje

| O que mostra | Leitor e destino |
|---|---|
| Nome, posto, escala e telefone | `ficha_do_cabecalho` devolve esses campos, sem cálculo de horas. app/colaboradores/services/ficha.py:219,267. |
| Situação do aplicativo | A mesma ficha devolve plataforma, última batida e disponibilidade de canal de aviso. app/colaboradores/services/ficha.py:139. |
| Entrada, saída, intervalo e volta | `dia_da_pessoa` devolve relógio previsto e marcações efetivas, inclusive a identificação das retratadas. app/chamados/services/resolver.py:356. |
| Problema, pergunta, resposta e responsável atual | `tarefa_do_dia`, `RespostaParaTela` e `dia_da_pessoa`. app/chamados/services/tarefa_do_dia.py:43, app/chamados/services/apresentacao_resposta.py:8, app/chamados/services/resolver.py:356. |
| Distância da batida | `dia_da_pessoa` devolve o tipo e a distância gravados no alerta GPS. app/chamados/services/resolver.py:379. |
| Chegou ao celular e apareceu na tela | `anotar_para_o_admin` fornece os registros para perguntas vivas aguardando resposta. app/chamados/services/pergunta_no_aparelho.py:59. |
| Horários de resposta e validação | `RespostaParaTela` devolve leitura da decisão vigente e seus horários. app/chamados/services/apresentacao_resposta.py:29. |
| Trilha inteira do aviso imediato do turno | Sem leitor confirmado. Fora. [nao verificado] |
| Situação da cobertura da pessoa e do posto | Sem leitor completo. Fora pelo x_3. app/docs/CORTES.md:3054. |
| Sugestão de substituto livre | Fora pelo x_3. app/docs/CORTES.md:3058. |
| Pedidos de mudança, próximo caso e quantidade de respostas para validar | Sem leitor da fila específica do supervisor. Fora. [nao verificado] |
| Últimos 14 dias | `contexto_calendario`, em janela personalizada, devolve dias, situações e batidas. app/colaboradores/services/calendario.py:365,945. |

### Pessoa — No tempo

| O que mostra | Leitor e destino |
|---|---|
| Calendário mensal, meses anterior e seguinte, legenda | `contexto_calendario` devolve dias, situação, rótulos e navegação. app/colaboradores/services/calendario.py:945,1031. |
| Lista de casos do mês | `montar_chamados_fio` devolve os chamados da pessoa, inclusive encerrados. `dias_do_fato` fornece as datas para o recorte mensal. app/chamados/services/fio.py:576, app/chamados/juizes.py:197. |
| Detalhe do dia, previsto e batido | `dia_da_pessoa`. app/chamados/services/resolver.py:356. |
| Respostas, validações e decisões anteriores | `historico_do_chamado` devolve os eventos do caso. app/chamados/services/historico.py:147. |
| Marca de caso no calendário | O calendário já fornece a indicação de chamado vivo. A marca de qualquer caso histórico fica fora até haver leitor correspondente. app/colaboradores/services/calendario.py:945. |
| Trilha completa de envio, entrega e exibição de perguntas encerradas | Sem leitor confirmado. Fora. [nao verificado] |

## 2. Quem vê o quê

- A entrada permanece `/webview/gestao-campo/`, com `tem_acao(user, 'gestao_campo')`, carimbo do app e resposta 404 para quem estiver fora. Acrescentar restrição a GET. app/core/urls.py:26, app/core/views_gestao_campo.py:9.
- **Achado:** `LigacaoConta` liga uma conta de gestão a uma pessoa. O login pessoal do celular é `Colaborador.usuario`. São ligações distintas e a conta administrativa é recusada no login móvel. app/colaboradores/models.py:351,670, app/api/login_helpers.py:149.
- Contrato proposto: login pessoal → pessoa → `ligacoes_vivas` por `colaborador_id` → postos cujo dono efetivo é essa pessoa, por `donos_dos_postos`. app/colaboradores/services/estrutura.py:335,149.
- Adaptar o leitor oficial `get_postos_visiveis` para esse caminho. Hoje o recorte por dono exige o perfil `supervisor_posto`, que o x_1 mantém vazio. app/colaboradores/mixins.py:198,220.
- O recorte vale para listas, contadores, busca, endereço direto da pessoa e histórico. app/docs/LEIS-UI.md:12, app/docs/CORTES.md:2437.
- Ao trocar a conta de gestão durante o dia, a ligação anterior termina. Na próxima consulta, a leitura usa a ligação vigente. O login pessoal continua pertencendo à mesma pessoa. app/colaboradores/services/estrutura.py:448.
- Os atos anteriores continuam atribuídos a quem estava ligado no instante do ato. app/core/atos_de_gestao.py:569.

## 3. Sem posto

**“Você ainda não tem postos sob sua supervisão.”** Proposta para a resposta vazia. Nenhum nome, posto, histórico ou contador da empresa aparece. app/colaboradores/services/estrutura.py:149, app/docs/CORTES.md:2437.

## 4. Superusuário em teste [nao verificado]

Uma proposta: ver todos os postos ativos, inclusive os sem dono, com a indicação **Visão de teste — todos os postos**, pelo portão existente. app/colaboradores/mixins.py:208,322.

O teste atual simula a entrada do superusuário por token. A entrada real desse login pelo aplicativo precisa ser confirmada, pois o login móvel administrativo é recusado. app/core/tests/test_gestao_campo.py:114, app/api/login_helpers.py:155. [nao verificado]

## 5. Custo com 100 pessoas

Estimativas estáticas, excluindo consultas comuns de sessão e autorização. Tempo real e totais definitivos [nao verificado].

- **Meu dia:** aproximadamente 26–29 consultas no caminho limpo, somando painel, Resolver lavrada e últimas batidas. Há acréscimos variáveis por turnos encerrados e avisos pendentes. app/core/services/painel_op.py:74,285, app/chamados/services/resolver_lavrado.py:104,134.
- **Postos:** 7–8 consultas em lote. Detalhe de um posto com escala: 8–10. app/core/views_supervisao_campo.py:23,40, app/colaboradores/services/gaveta_posto.py:28,39.
- **Semana do posto:** aproximadamente 103 consultas para 100 integrantes, antes das explicações de buracos. Fica fora. app/escala/services/semana_do_posto.py:90,126,177.
- **Pessoa — Hoje:** uma pessoa por abertura. Calendário com teto existente de 55 consultas, acrescido do cabeçalho e detalhe do dia. app/core/tests/test_selo_performance.py:260,439.
- **Pessoa — No tempo:** mesmo teto do calendário, acrescido da leitura dos chamados. Total exato [nao verificado]. app/chamados/services/fio.py:576.
- O leitor pesado é a Resolver ao vivo, seguido da leitura de calendário e da semana do posto. A tabela `CasoResolverLavrado` já guarda motivos, verbos, responsáveis, referências e respostas. app/chamados/models.py:5629.
- Reutilizar `resolver_lavrado.fila` com seu controle de validade, avisos pendentes e retorno à fonte viva. A implementação atual carrega a tabela inteira e precisa receber o recorte. app/chamados/services/resolver_lavrado.py:20,104.
- Medir futuramente na sombra com 100 pessoas, por tela, SQL, tempo mediano, p95, volume lido, lista fresca e vencida, turno noturno, troca de ligação e escala personalizada. Meta proposta de p95 até 1 segundo. [nao verificado]

## 6. Fora pela cobertura

- Quantidade e lista de posições vagas, cobertura sem solução e cobertura simultânea por titular. app/docs/CORTES.md:3053,3057.
- A caminho, atrasada, chegou, terminou, não veio, respectivos horários e listas. app/docs/CORTES.md:3054.
- Prioridade da fila fundada em cobertura atrasada ou falta descoberta. app/docs/CORTES.md:3054,3057.
- Identificação de quem substitui quem, confirmação da chegada e situação do posto após substituição. app/docs/CORTES.md:3055.
- Sugestão de substitutos, conferência de descanso, disponibilidade e efeito em outros postos. app/docs/CORTES.md:3058.
- Mandar, substituir, cancelar cobertura e comunicar ao celular. app/docs/CORTES.md:3059,3060.
- Separadamente, ficam fora todas as gravações de ponto, validações, cobranças, visitas, agenda, mudanças de posto ou escala e permutas, pelo limite de leitura do x_1. app/core/views_gestao_campo.py:13.

## 7. Duas cascas e aplicativo

Reaproveitar `base_tpl`, `hx-view-sm`, cartões, botões e o componente Voltar. O aplicativo já recebe o ícone Gestão pelo servidor. app/templates/core/gestao_campo.html:1,18, app/api/painel_do_app.py:58.

Abas inferiores Meu dia e Postos com os componentes existentes. Pessoa abre por detalhe, com Hoje e No tempo. Efetivo e Agenda ficam fora. app/templates/core/config/contas_setores.html:7, app/static/css/hasner-ponto.css:508.

Provar ambas as cascas, o retorno interno e a entrada pelo aplicativo, sem alterar o CSS compartilhado. .claude/skills/front-ui/SKILL.md:15.

## 8. Fatias e teto proposto

| Fatia | Produto | Teste | Arquivos | [nao verificado]
|---|---:|---:|---|
| 1. Escopo, entrada e Postos | 190 | 220 | `app/colaboradores/mixins.py`, `app/core/views_gestao_campo.py`, `app/core/views_supervisao_campo.py` |
| 2. Meu dia | 230 | 210 | `app/core/services/painel_op.py`, `app/chamados/services/resolver_lavrado.py`, `app/core/cell.py` |
| 3. Pessoa | 220 | 210 | `app/core/views_gestao_campo.py`, `app/templates/core/gestao_campo.html` |
| **Total** | **640** | **640** | Testes em `app/core/tests/test_gestao_campo.py:32` e partials da tela |

Proposta de uma volta por fatia, condicionada a novo aval. CLAUDE.md:277.

**Caso de origem proposto:** em dados de teste, 28/12/2026, competência 01/2027, dois supervisores, 100 pessoas e postos distintos. Um posto sem ninguém e outro com turno noturno aberto. Conferir listas, batidas, histórico, troca de ligação durante a sessão, tentativa de endereço alheio e ausência de gravação. app/core/tests/test_gestao_campo.py:74, app/colaboradores/tests/test_porta_posto_supervisor.py:243.

## 9. Defeitos a plantar futuramente

1. Contar posto parcialmente ocupado como totalmente descoberto. O teste deve falhar. app/ponto/selecao_periodo.py:246.
2. Contar equipe inteira como posições vagas. Deve falhar; número indisponível nesta fatia. app/core/services/painel_op.py:268.
3. Exibir cobertura vencida como em andamento. Deve falhar na fatia de cobertura. app/docs/CORTES.md:3054.
4. Contar resposta entregue ao DP como pendência pessoal do supervisor. Deve falhar; total indisponível nesta fatia. app/chamados/utils.py:40.

Acrescentar defeito de vazamento ao trocar a ligação e acessar diretamente uma pessoa de outro posto. app/colaboradores/services/estrutura.py:448.

## 10. Lei viva

**Divergência que precisa de resposta:** o x_1 associa a entrada do supervisor à conta, enquanto o corte vigente determina login pessoal no celular. O código confirma essa separação. app/docs/CORTES.md:2433, app/api/login_helpers.py:149.

O restante do contrato respeita contador igual à lista, um leitor por regra, botão somente quando age, previsão pela grade e teto explícito. app/docs/LEIS-UI.md:12,23,39, CLAUDE.md:130,277.

Contrato entregue somente em leitura. Nenhum arquivo alterado, teste executado ou ambiente operacional consultado. [nao verificado]

## 28/12 21:26 · sessao 0c47cd921af5 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: pronto | T1 produto 985, teste 850 | T2 produto 580, teste 540 | perguntas de lei: 0 | onde: app/core/views_contas_setores.py:231-302

**O que existe e o que falta**

1. A página, as três abas, a gaveta, a barra dos 14 módulos e a área Atividades já existem. `app/core/views_contas_setores.py:205-302`
2. A tela ainda é exclusivamente GET, com guarda própria, e exclui contas inativas. `app/core/views_contas_setores.py:29-49`
3. Setor, código futuro e fábrica ainda saem da regra provisória da sombra. Essa fonte deve ser substituída pelo Miolo. `app/core/regra_contas_setores.py:1-35`
4. O Miolo já tem classificação, geração de código, reserva, praças, definição de pessoa, revisão e auditoria estrita. `app/colaboradores/services/contas_setores.py:137-226`
5. Já existe a projeção de módulos próprios, emprestados e recebidos por cobertura. `app/colaboradores/queries.py:107-136`
6. A criação pelo Miolo ainda nasce inativa e com senha inutilizável. O escritor de credenciais já sabe gerar a provisória e marcar a conta criada. `app/colaboradores/services/contas_setores.py:178-187`, `app/core/credenciais.py:285-299`
7. Redefinir e Exigir existem no serviço. Falta ligá-los à gaveta. `app/core/credenciais.py:303-335`
8. Bloquear, Reativar, Promover e Rebaixar precisam completar o escritor de credenciais, com proteção dos alvos e concorrência. `app/core/credenciais.py:373-383`, `app/core/views_usuarios.py:83-106`
9. Falta tratar a conta legada bloqueada, ainda sem classificação, ligada a pessoa desligada. A classificação atualmente exige conta ativa. `app/colaboradores/services/contas_setores.py:159-175`
10. Praça, situação do login antigo, etiquetas, pílulas novas e recuperação do último acesso ainda não estão na lista. `app/core/views_contas_setores.py:22-26,182-194`
11. Atividades já reconhece ligação, senha, bloqueio e acesso integral. Faltam Exigir e os novos atos de configuração pertinentes. `app/core/atos_de_gestao.py:375-387`
12. **T1:** pôr a pessoa na conta e redefinir sua senha. **T2:** emprestar o módulo, operar Setores, cobertura, fábrica e Desfazer. Juntas cumprem o caso JSP04. `app/docs/CORTES.md:2890-2891`, `x_1_aval.txt:4,7`

=== PEDIDO

PAPEL: construir

OBRA: ESCOPO-POR-BASE, tela Contas e setores que grava, bloco T1 — aba Contas e gaveta da conta.

APETITE: até **985 linhas de produto e 850 de teste**, contando as linhas que entram. Um commit e uma volta depois da primeira leitura do verificador. [nao verificado]

- T1 original, C1: 650 de produto e 450 de teste. [nao verificado]
- Emenda E6: mais 115 de produto e 140 de teste. [nao verificado]
- Acréscimo da senha e do bloqueio: reservar 220 de produto e 260 de teste para T1. [nao verificado]
- T2 recebe os 30 de produto e 40 de teste restantes, passando a 580 de produto e 540 de teste. [nao verificado]

A divisão consome exatamente o adicional autorizado de 250/300 e conserva o teto conjunto de duas voltas da Tela. T1 e T2 têm pousos próprios. Não couber, PARE e diga o que ficou de fora. `x_3_contrato.md`, C1 e E6, `x_5_senha_e_bloqueio.txt:20`, `x_1_aval.txt:6-7`

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

A BASE é a junção da main com as três peças, tela no desenho, Miolo e senha. Constrói já em cópia. Se uma delas mudar, a sessão refaz a junção. O pouso espera seus pré-requisitos. T2 abre sobre T1. `x_1_aval.txt:6-7` [nao verificado]

**Anexos**

- x_1 — UAC-NA-FRENTE-2812-2115, especialmente o item (3).
- x_2 — Pedido T1 com as emendas.
- x_3 — Contrato inteiro com emenda 1.
- x_4 — CONTAS-E-SETORES-2712-1925.
- x_5 — UAC-SENHA-E-BLOQUEIO-2812-1630.
- x_6 — UAC-NO-DESENHO-2812-1615.
- x_7 — Modelo de pedido aceito, para a forma.
- x_8 — UAC-DOIS-NOMES-E-PRACA-2812-1115.

CASO-DE-ORIGEM: em dados de teste, JSP04, conta comum, 28/12/2026, comp nenhuma. O superusuário abre Contas e setores, classifica a conta como SUP, atribui col01 e escolhe praça cadastrada. A lista e a gaveta mostram a mesma identidade, a pessoa e a configuração para a virada. Clica em Redefinir, recebe a provisória uma vez e derruba a sessão anterior da conta. JSP04 entra, continua obrigada a trocar a senha ao tentar outra página e, depois da troca, segue normalmente. Atividades mostra quem atribuiu e quem redefiniu, com os horários. O último acesso registrado não desaparece e as 33 respostas legadas de `tem_acao` continuam iguais. Na T2, completa-se o caso emprestando Folha ao SUP, com origem DP. `app/core/credenciais.py:271-335`, `app/colaboradores/services/contas_setores.py:159-226,263-265`, `x_1_aval.txt:4`

ARQUIVOS:

```text
app/core/views_contas_setores.py
app/core/regra_contas_setores.py
app/core/urls.py
app/core/views_config.py
app/core/views_usuarios.py
app/core/credenciais.py
app/core/atos_de_gestao.py
app/core/portas.py
app/core/filtro.py
app/colaboradores/queries.py
app/colaboradores/services/contas_setores.py
app/colaboradores/services/estrutura.py
app/templates/core/config/hub.html
app/templates/core/config/contas_setores.html
app/templates/core/config/_contas_setores_contas.html
app/templates/core/config/_contas_setores_conta.html
app/templates/core/_filtro_campos.html
app/core/tests/test_contas_setores_tela.py
app/core/tests/test_contas_setores_sombra.py
app/core/tests/test_contas_setores_atividades.py
app/core/tests/test_smoke_contas_setores.py
app/core/tests/test_contract_filtro_universal.py
app/core/tests/test_chave_contas.py
app/colaboradores/tests/test_contas_setores_escritor.py
```

`test_contas_setores_tela.py` é novo. Os demais sítios já existem na árvore, com os escritores e leitores discriminados abaixo.

leitores:

- `app/colaboradores/mixins.py:334-347` — `tem_acao`, juiz vigente dos direitos e do passe integral.
- `app/core/views_contas_setores.py:98-114` — `acesso_hoje`, interface da tela e da sonda para os 33 direitos.
- `app/colaboradores/models.py:706-817` — setores, módulos, concessões, identidade da conta, reservas, praças, coberturas e revisão.
- `app/colaboradores/queries.py:95-136` — praças cadastradas elegíveis e projeção de módulos em sombra.
- `app/colaboradores/services/estrutura.py:334-393,416-465` — ligação viva, titular e elegibilidade.
- `app/colaboradores/models.py:670-704` — histórico dos períodos da ligação.
- `app/core/credenciais.py:271-281` — marca de troca obrigatória e distinção do login pessoal.
- `app/core/models.py:349-390` — LogAuditoria e marca persistente da senha.
- `app/core/views.py:62-73` — produtor da trilha de login do site.
- `app/core/atos_de_gestao.py:579-617,634-685` — Atividades e leitores da Gestão de campo.
- `app/core/filtro.py:34-51,70-107,152-212` — contrato universal dos filtros.
- `app/pautas/services.py:72-92` — identidade de autoria das rotinas, incluindo o primeiro superusuário ativo.
- `app/templates/core/_drawer_generico.html:13-46,87-101` — abertura, descarte de resposta aposentada e fechamento da gaveta.
- `app/core/respostas.py:173-207` — resposta HTML e feedback da casa.
- `app/colaboradores/urls.py:50` — endereço da ficha do colaborador cujo login pessoal está protegido.

escritores:

- `app/colaboradores/services/contas_setores.py:137-156` — coordenador, revisão, serialização e auditoria estrita.
- `app/colaboradores/services/contas_setores.py:159-175` — `classificar_conta`.
- `app/colaboradores/services/contas_setores.py:178-187` — `criar_conta`.
- `app/colaboradores/services/contas_setores.py:190-195` — `definir_pracas`.
- `app/colaboradores/services/contas_setores.py:198-226` — `definir_pessoa`.
- `app/colaboradores/services/estrutura.py:424-465,482-534` — escritor canônico de ligação, troca e encerramento de período.
- `app/core/credenciais.py:285-299,303-307,324-349` — criação marcada, Exigir, Redefinir e senha de promoção.
- `app/core/credenciais.py:352-383` — escritores existentes de bloqueio e atividade, a completar para os atos da T1.
- `app/core/views_usuarios.py:83-106` — escrita atual do acesso integral, a concentrar no serviço de credenciais.
- `app/core/observ.py:94-152` — trilha estrita.
- `app/core/portas.py:472-478,558-565` — registro dos escritores.

decisoes:

**D-1. Guarda.** Página, gaveta, criação, busca de pessoas e ações exigem `tem_acao(ator)` sem argumentos, que já responde exclusivamente para superusuário ativo. Usar o mesmo juiz na apresentação e no servidor. Preservar a recusa de acesso direto da tela atual. `app/colaboradores/mixins.py:334-347`, `app/core/views_contas_setores.py:29-45`

**D-2. Endereços.** Crescer sobre as duas rotas atuais. Acrescentar GET `conta/nova/`, GET `pessoas/` e POST `acao/`. O hub oferece Contas e setores ao superusuário, ao lado da tela antiga. `app/core/urls.py:46-47`, `app/templates/core/config/hub.html:13`, `app/docs/CORTES.md:2891`

**D-3. POST.** Toda gravação usa POST com CSRF obrigatório. Os GET continuam puros. A nova porta de escrita não recebe a isenção de CSRF da guarda atual. `app/core/views_contas_setores.py:29-36`, `CLAUDE.md:26-29`

**D-4. Fonte.** A T1 passa a ler o Miolo. Retirar `regra_contas_setores.py`, conforme o destino já escrito nele. Preservar exclusivamente o mapeamento necessário para apresentar, pelo nome dos módulos, as respostas legadas de `tem_acao`. Catálogo, fábrica e concessões vêm das tabelas. `app/core/regra_contas_setores.py:1-35`, `app/colaboradores/queries.py:107-136`, `app/docs/CORTES.md:3141`

**D-5. Universo.** Uma linha por `User.pk` da equipe, incluindo as contas bloqueadas. Incluir as contas criadas em preparação. Distinguir `User.pk` de `ContaEquipe.pk` ao chamar o escritor. `app/core/views_contas_setores.py:48-49,278-281`, `app/colaboradores/models.py:751-764`

**D-6. Alvos protegidos.** Nenhum ato da T1 sobre a própria conta, `admin` ou `sistema`. Recusar também POST forjado. Os botões só aparecem quando o serviço admite o ato. `app/core/views_usuarios.py:83-106`, `x_5_senha_e_bloqueio.txt:12-13`, `app/docs/LEIS-UI.md:23-30,39-54`

**D-7. Login pessoal.** Conta que também é `Colaborador.usuario` permanece consultável, com indicação e link para o cadastro. Nenhuma ação desta gaveta altera essa conta ou sua credencial. `app/core/credenciais.py:277-281`, `app/colaboradores/urls.py:50`

**D-8. Classificação.** Conta ainda sem setor persistido apresenta **A decidir**. A sugestão existente por prefixo continua identificada como preparação. O botão **Atribuir**, no formulário de classificação, chama `classificar_conta`, recebe setor e praças por PK e grava a trilha `ContaEquipe/classificar_conta`. Nenhuma conta recebe Campo nesta etapa. `app/core/views_contas_setores.py:52-68`, `app/colaboradores/services/contas_setores.py:68-96,159-175`

**D-9. Código.** O código vem do escritor de classificação ou criação e fica imutável. JSP e JDP conservam o número na conversão prevista. A conversão exata para GER01 também deve ser garantida pelo escritor. Recusar colisão e impedir que uma criação nova tome código reservado a uma conversão obrigatória. `app/core/regra_contas_setores.py:3-4`, `app/colaboradores/services/contas_setores.py:38-96`, `app/docs/CORTES.md:3164`

**D-10. Atribuir pessoa.** Conta vaga ou ainda sem pessoa recebe **Atribuir**, chamando `definir_pessoa` com colaborador elegível ou nome externo. Na conta legada sem classificação, a classificação expressa pode integrar o mesmo ato, em transação única. A ligação grava `LigacaoConta/ligar_conta` e a fotografia da configuração. `app/colaboradores/services/contas_setores.py:159-175,198-226`, `app/colaboradores/services/estrutura.py:424-465`

**D-11. Trocar.** Chamar `definir_pessoa` com o novo titular. Encerrar o período anterior e sua cobertura e abrir o período novo, preservando a conta e suas praças. Autor, instante e períodos ficam na trilha de estrutura. Recusar retirada de quem ainda possui postos. `app/colaboradores/services/contas_setores.py:198-226`, `app/colaboradores/services/estrutura.py:416-465,482-534`

**D-12. Liberar.** Chamar `definir_pessoa` sem colaborador e sem nome externo. Encerrar o período e a cobertura, com `LigacaoConta/desligar_conta`. Preservar senha, sessões e permissões legadas. Mostrar a ressalva de entrada antes da virada. `app/colaboradores/services/contas_setores.py:198-226`, `app/docs/CORTES.md:2890`

**D-13. Criar.** O botão chama `criar_conta` e, dentro da mesma transação coordenada, `credenciais.marcar_conta_criada`. A segunda função gera senha quando ela é inutilizável, cria a marca obrigatória e devolve a provisória uma vez. A conta nova permanece inativa, preparada para a virada, sem concessão legada. Trilhas de criação do Miolo e `User/criar_usuario_adm`, ambas sem senha. Falha de qualquer trilha desfaz conta, reserva, praça, marca e revisão. `app/colaboradores/services/contas_setores.py:178-187`, `app/core/credenciais.py:285-299`, `app/colaboradores/mixins.py:167-174`

**D-14. Redefinir.** Chamar `credenciais.resetar_senha_de_sistema` pelo coordenador. Mostrar a provisória uma vez, marcar a troca, derrubar sessões do site e revogar tokens WebView. Preservar `last_login`. Trilha `User/reset_senha_adm`. `app/core/credenciais.py:317-335`

**D-15. Exigir.** Chamar `credenciais.exigir_troca_de_sistema`. Marcar com ator e instante, conservar a senha e cobrar na próxima entrada. Trilha `User/exigir_troca_senha_adm`, com frase correspondente no leitor de Atividades. `app/core/credenciais.py:303-307`, `app/core/atos_de_gestao.py:380-387`

**D-16. Bloquear.** Completar o escritor de `credenciais.py` com operação de estado explícito. Bloquear grava `is_active=False`, revoga as sessões da conta e registra `User/toggle_ativo_adm` com antes/depois. Confirmar pela casa. Repetição de POST obsoleto não alterna de volta o estado. `app/core/credenciais.py:317-321,352-383`

**D-17. Reativar.** O mesmo escritor admite a conta legada bloqueada, grava `is_active=True` e chama o escritor de redefinição para gerar e marcar a provisória. Trilhas `User/toggle_ativo_adm` e `User/reset_senha_adm`. Conta criada exclusivamente para a preparação continua bloqueada até a virada, identificável pela reserva do código sem nome anterior. `app/core/credenciais.py:324-335,373-383`, `app/colaboradores/services/contas_setores.py:171-172,178-187`

**D-18. Pessoa desligada.** Exibir Pessoa desligada e exigir, antes de Reativar, nova pessoa elegível ou pessoa externa. A troca e a reativação constituem um único ato transacional. Tratar também a conta legada bloqueada ainda sem `ContaEquipe`, permitindo sua classificação expressa sob a guarda do coordenador, sem relaxar a elegibilidade das portas de Gestão de campo. `app/colaboradores/services/contas_setores.py:159-175,198-226`, `app/colaboradores/services/estrutura.py:416-465`, `x_5_senha_e_bloqueio.txt:12`

**D-19. Promover.** Concentrar no escritor de credenciais a escrita hoje feita por `alternar_super_admin`. Promover estabelece `is_superuser=True`, aproveita `senha_de_promocao`, marca a provisória e revoga os acessos anteriores. Trilha `User/alternar_super` com antes/depois, além da trilha de credencial correspondente. A confirmação informa o acesso integral e a consequência para a senha. `app/core/views_usuarios.py:83-106`, `app/core/credenciais.py:338-349`

**D-20. Rebaixar.** Pelo mesmo escritor, estabelecer `is_superuser=False`, preservar o hash da senha e conservar as concessões legadas da conta. Trilha `User/alternar_super`. A confirmação informa que a conta perde o passe integral e volta aos direitos que já possui. A porta antiga delega ao escritor comum, preservando seu contrato. `app/core/views_usuarios.py:83-106`, `app/core/tests/test_chave_contas.py:157-202`

**D-21. Último superusuário.** Bloquear e Rebaixar concorrem sob a mesma disciplina de travas. Travar ator e alvo em ordem estável, reler a autoridade do ator depois da trava, verificar a existência de superusuário ativo remanescente e recusar estado ou revisão obsoletos. Dois atos cruzados, inclusive um Bloquear contra um Rebaixar, não retiram o último passe integral. Atualizar o registro do escritor. `app/core/credenciais.py:77-95`, `app/core/portas.py:558-565`, `app/colaboradores/services/contas_setores.py:137-156`

**D-22. Conta de assinatura.** Se o alvo for o primeiro superusuário ativo escolhido pelo auxiliar de autoria da casa, a confirmação explica a consequência para a assinatura das rotinas. `app/pautas/services.py:72-92`

**D-23. Revisão.** O POST leva a revisão apresentada. O coordenador serializa classificação, criação, pessoa, praça e atos de credenciais. Repetição ou fotografia antiga recebe recusa e estado atualizado. Atos compostos são atômicos, seguindo a ordem de travas do escritor de estrutura. `app/colaboradores/services/contas_setores.py:137-156`, `app/colaboradores/services/estrutura.py:424-465`

**D-24. Praça.** Selecionar uma ou mais praças por PK de `pracas_elegiveis_conta()`. Atribuir ou Trocar, no formulário de praça, chama `definir_pracas`, com trilha `ContaEquipe/definir_pracas`. Excluir A definir, T e praças inativas da escolha. Preservar referência histórica de praça inativada. Sem escolha anterior, mostrar A escolher. `app/colaboradores/queries.py:95-104`, `app/colaboradores/services/contas_setores.py:99-113,190-195`

**D-25. Alcance.** Mostrar **Empresa toda** e o texto obrigatório: “A praça é uma etiqueta da conta. Ela ainda não limita o que esta conta vê.” Nenhuma consulta de autorização recebe a praça como condição. `app/docs/CORTES.md:3165`, `app/colaboradores/mixins.py:198-263,334-347`

**D-26. Filtro.** Acrescentar Praça ao filtro universal, admitindo pertinência em um conjunto de PKs e preservando o uso escalar dos demais leitores. Praça, setor, busca e estado compõem por E. Uma conta com duas praças aparece em cada filtro individual e uma vez na lista geral. Preservar filtros em uso, vagas e cobrindo. `app/core/filtro.py:152-212`, `app/templates/core/_filtro_campos.html:73-107`, `app/docs/LEIS-UI.md:64-76`

**D-27. Identidade apresentada.** Nome da pessoa vem da ficha ou do nome externo da ligação viva. Conta classificada sem titular apresenta Vaga. Conta legada ainda sem identificação da pessoa apresenta Falta dizer quem é. Histórico lê todos os períodos, inclusive encerrados. `app/colaboradores/models.py:670-704`, `app/core/views_contas_setores.py:177-195`

**D-28. Último acesso.** Usar `User.last_login`. Quando vazio, procurar o último `LogAuditoria` da própria conta com `modelo=User` e `acao=login`. Sem qualquer registro, mostrar Sem registro. O mesmo valor alimenta lista, gaveta e pílulas. `app/core/views.py:62-73`, `app/core/atos_de_gestao.py:604-617`, `app/core/views_contas_setores.py:193,294`

**D-29. Etiquetas.** Provisória resulta da marca persistente de troca obrigatória. Bloqueada resulta de `is_active=False`. Pessoa desligada resulta da situação da pessoa ligada. Podem coexistir na mesma conta. `app/core/credenciais.py:271-281`, `app/core/views_contas_setores.py:48-49`, `x_5_senha_e_bloqueio.txt:14`

**D-30. Pílulas.** Provisórias, Bloqueadas e Paradas aparecem individualmente quando sua contagem for maior que zero. Bloqueadas ficam fora das demais contagens. Parada é conta ativa, com acesso registrado e último acesso há pelo menos 60 dias. Cada número corresponde exatamente à lista que seu filtro abre, conservando os outros filtros acesos. `app/core/views_contas_setores.py:71-96`, `app/docs/LEIS-UI.md:13-21`, `x_5_senha_e_bloqueio.txt:12,14`

**D-31. Login antigo.** Acrescentar a coluna **Ainda entra pelo antigo**. Antes da virada, mostrar Vigente — Legado para a conta com conversão preparada, Não — conta impedida quando bloqueada e “—” para a identidade sem mudança. O resolvedor definitivo, prazo e alias de 90 dias pertencem à virada E1/E2. Nesta T1, nenhuma autenticação ou username é alterado por classificação. `app/docs/CORTES.md:3163-3164`, `app/core/views_contas_setores.py:60-68`

**D-32. Módulos.** A gaveta mostra a configuração para a virada, com Faz, Vê, Nada, origem própria, fábrica, empréstimo e cobertura vigente. Usar `modulos_em_sombra`, completando sua apresentação para conservar as origens pertinentes e o maior nível. A barra e os blocos fecham pel

[truncado em 20000 de 32027 caracteres]

## 28/12 21:25 · sessao ae8d21c6359c · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 5 | proximo: completar roteiro antes do construtor | onde: app/docs/CORTES.md:3365

**DIVERGENCIA**

1. A medida do item (3) cobre a cura isolada, mas o aval mantém o pouso anterior «com estas tres excecoes». Falta exigir novamente zero piora nos 174+30 casos, zero mudança em turno que não cruza e releitura dos cadastros ou batidas alterados. Correção: explicitar ambos os portões. x_1_aval.txt:8; app/docs/CORTES.md:3365.
2. O item (5) fixa três competências para regravação. A regra exige «toda competencia [...] em que a conta mudou» e «depois mede a porta». Correção: incluir toda competência elegível afetada, inclusive a 10 se couber, medir a porta, guardar a reversão e entregar a lista completa da 12 ao DP no mesmo dia. app/docs/CORTES.md:1423,3365.

**OBSERVACAO**

1. Escopo, teto, testes vermelhos e três exceções conferem. A pausa restante fica expressamente dispensada neste pouso. x_1_aval.txt:4-10. [nao verificado]
2. Leitores: cálculo mensal, motores 12x36, Comercial e Plantão; Partido retorna antes da substituição. app/ponto/motor_calculo_v2.py:616-627,2742,3177,3325,3636,3979.
3. Outro leitor direto é `montar_periodos_de`, que cria motor sem células alimentadas e, portanto, passa pela guarda anterior à cura. app/ponto/selecao_periodo.py:36-40; app/ponto/motor_calculo_v2.py:628-633,916.
4. Nenhum leitor encontrado exige a cópia repetida. As somas a contam novamente, e a releitura possui proteção expressa contra a duplicação. app/ponto/motor_calculo_v2.py:325-399; app/ponto/calculador/periodo.py:721-760.
5. Rearme B3 e nova junção estão corretos. Conferir o recibo APROVA-DIFF exigido pelo aval, pois a trava automática de digest pode dispensá-lo quando não há caminhos guardados. .claude/skills/paradas-e-avais/SKILL.md:20-39; app/docs/CORTES.md:3432-3433; bin/disjuntor.py:2664-2667.

**NAO VERIFICADO:** registro do aval novo no CORTES, identidade da árvore c28, dados completos dos casos e impacto efetivo da cura.

## 28/12 21:25 · sessao 8288722b9889 · - · - · origem=Ronald (tmux)

**Pessoa**

- Cabeçalho, posto, escala, telefone, situação do aplicativo: `ficha_do_cabecalho`, leitura sob demanda, sem horas, propostas ou pendências (`app/colaboradores/services/ficha.py:267`).
- Previsto, batidas reais, GPS, distância gravada e respostas: `dia_da_pessoa` (`app/chamados/services/resolver.py:356`).
- Pergunta, resposta vigente e horário: `RespostaParaTela` (`app/chamados/services/apresentacao_resposta.py:8`).
- Chegada ao aparelho e exibição: `anotar_para_o_admin`, exclusivamente para perguntas vivas aguardando resposta. A chegada significa inclusão na resposta do servidor ao aparelho (`app/chamados/services/pergunta_no_aparelho.py:59`, `app/chamados/models.py:5614`).
- Trilha completa de envio e entrega de perguntas encerradas: sem leitor confirmado.
- Calendário de 14 dias e mês: `contexto_calendario`, modos custom e mes, com status, rótulos, batidas, chamados vivos e navegação (`app/colaboradores/services/calendario.py:365`, `:818`, `:945`, `:1031`).
- Casos do mês: `montar_chamados_fio` devolve chamados inclusive encerrados, e `dias_do_fato` dá sua data em lote. Perguntas encerradas completas ficam fora dessa leitura (`app/chamados/services/fio.py:576`, `:405`, `app/chamados/juizes.py:197`).
- Histórico dos atos: `historico_do_chamado`, incluindo nascimento, followups, estado, resposta, validação e materialização (`app/chamados/services/historico.py:69`, `:147`).

**Postos**

- Equipe e turno efetivamente aberto: `equipes`, estima-se 5–6 consultas para 100 pessoas em lote (`app/colaboradores/services/gaveta_posto.py:28`, `app/ponto/turnos.py:2359`, `app/escala/alimentacao.py:107`).
- Escala vigente: `equipe_com_escala`, estima-se 8–10 consultas, incluindo equipe (`app/colaboradores/services/gaveta_posto.py:39`, `app/escala/alimentacao.py:332`).
- Semana: `semana` e `grade_do_posto`, 103 consultas para 100 pessoas antes de consultar explicações individuais de buracos (`app/colaboradores/services/gaveta_posto.py:53`, `app/escala/services/semana_do_posto.py:90`, `:126`, `:177`).
- Dia/noite/folga: sem leitor dos três grupos e respectivos contadores já prontos. O painel fornece previsão e tipo de turno individual (`app/core/services/painel_op.py:199`).

**Custo de Pessoa**

- Calendário existente tem teto de 55 consultas, mais 20 por dia pendente quando habilitada a preparação de atos (`app/core/tests/test_selo_performance.py:260`, `:284`). Usar uma pessoa por abertura, sem preparação desses atos.
- Leitura curta de status do dia pela D4 com carga única suporta toda a janela, estima-se 5–7 consultas de base, mais 5–6 quando precisa da natureza do dia, consultada uma vez por pessoa com carga compartilhada (`app/ponto/turnos.py:3318`, `:3154`, `app/ponto/status_dia.py:222`).
- Tempo e SQL total da nova tela [nao verificado].

_8168 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
