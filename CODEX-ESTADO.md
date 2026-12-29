# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 17:06** · publicado em **29/12/2026 17:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 17:06 · sessao 128f96149b14 · UI-RESCISAO-V2 · sonda · origem=Code

RESUMO: achado | proximo: conferir a sonda original e o fechamento da obra do TXT | onde: CLAUDE.md:263

**1. Desligados por competência, conforme o dado raspado**

| Competência | Pessoas |
|---|---:|
| 05/2026 | 38 |
| 06/2026 | 64 |
| 07/2026 | 41 |
| 08/2026 | 42 |
| 09/2026 | 39 |
| 10/2026 | 44 |
| 11/2026 | 52 |
| 12/2026 | 37 |
| 01/2027 | 1 |
| 07/2027 | 1 |
| **Total** | **359** |

Números fornecidos pela sonda, sem conferência independente [nao verificado].

**2. Conferência da conta**

- `esta_desligado` julga pela situação gravada. `periodo_da_rescisao` usa a data de demissão e o corte da empresa. As duas funções conferem com o critério pedido. (app/colaboradores/services/desligamento.py:29, app/folha/services/rescisao.py:14, app/ponto/janelas.py:72)
- Pelo dado raspado, sobram zero pessoas com data e ainda não desligadas. Falta atribuir competência a uma pessoa desligada sem data. Há 577 candidatas ao formulário [nao verificado].
- O arquivo `logs/UI-RESCISAO-V2/quanto_afeta_codex/sonda.py` está ausente da cópia. Uso efetivo das funções, universo inteiro e ausência de filtro por pessoa [nao verificado].

**3. Corte de 10:** passa pelo número. Todas as oito competências de 05 a 12/2026 superam o corte. Dias e minutos históricos [nao verificado]. (CLAUDE.md:263)

**4. Demais perguntas da entrada de obra**

- (1) É melhoria de produto. O cadastro desliga, mas a gaveta apenas informa a ausência da data. (app/templates/colaboradores/editar.html:274, app/templates/folha/_rescisao_posicao.html:101)
- (3) Reaproveitar a porta existente resolve a gravação. O ato inteiro na gaveta exige integrar as duas operações. (app/colaboradores/views.py:1750, app/folha/views_rescisao.py:143)
- (4) Há dependência do veredito da TXT-RESCISAO-DOMINIO, cuja leitura final ainda consta pendente. Conferir seu fechamento antes da abertura independente. (app/folha/views_rescisao.py:120, app/docs/RELATO.md:28501, CLAUDE.md:273)
- (5) Passa pelo teto escrito no aval fornecido — 140 linhas de produto, 320 de teste e uma volta. (CLAUDE.md:277) [nao verificado]

**5. Contas:** das 751 ativas, 26 editam a folha e **zero editam sem poder ver**, conforme o dado fornecido. O juiz de permissão foi conferido. (app/colaboradores/mixins.py:334, app/folha/views_rescisao.py:246)

## 29/12 17:06 · sessao b4a22e4d0f7c · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 16 | proximo: conferir a base e completar a prova da medida antes do RED | onde: CLAUDE.md:255-289 [nao verificado]

**DIVERGENCIA**

Nenhuma contradição literal com lei viva encontrada. As quatro emendas autorizam expressamente o novo escopo. `app/docs/BACKLOG.md:1545,3001,3077`.

**OBSERVACAO**

1. **Aval (1) — conforme.** Afastados e pessoas em férias podem receber o formulário. O cadastro pergunta ao juiz `esta_desligado`, sujeito à proteção da conta. A data obrigatória na gaveta está expressamente autorizada. `app/templates/colaboradores/editar.html:213,228,274`; `app/colaboradores/services/desligamento.py:29-65`.
2. **Aval (2) — conforme.** A porta única já grava situação, data, motivo, bloqueio de acesso, encerramento dos vínculos e trilha. `app/colaboradores/services/desligamento.py:237-280`; `app/docs/LEIS.md:67`.
3. **Aval (3) — conforme.** Usar a confirmação da casa. O aviso atual interpola o nome diretamente em JavaScript. Atenção: `hxConfirmSubmit` chama `form.submit()`, enquanto a confirmação HTMX usa `issueRequest`. `app/templates/colaboradores/editar.html:275`; `app/templates/core/_dialogo.html:228-261`; `app/docs/LEIS-UI.md:87`.
4. **Aval (4) — conforme.** Reaproveitar o veredito e os motivos existentes. O botão de TXT continua condicionado à possibilidade real de gerar. O link da empresa exige `editar_cadastro`. `app/folha/views_rescisao.py:75-98,143-178`; `app/colaboradores/views.py:605-608`.
5. **Aval (5) — conforme.** Conferir cada permissão separadamente, inclusive no POST. `tem_acao` com várias ações aceita qualquer uma delas. `app/colaboradores/mixins.py:334-347`; `app/docs/LEIS-UI.md:39-46`.
6. **Aval (6) — conforme.** Há leitura paginada de 20 pessoas, empresa carregada junto e consulta dos participantes do TXT em lote. O rótulo cabe nesse caminho. `app/folha/services/rescisao.py:37-73`.
7. **Aval (7) — conforme.** Aviso trabalhado ou indenizado, prazo e mensagem no cadastro permanecem registrados. Preservar também os demais itens congelados. `app/docs/BACKLOG.md:1545,3001,3077`.
8. **Passo 1 — conforme.** Construtor em cópia própria, RED primeiro e adversarial depois. `CLAUDE.md:22-28`; `.claude/skills/codex-e-agentes/SKILL.md:43`.
9. **Passo 2 — conforme.** Serializar as duas obras onde houver arquivo em comum. Certificar a árvore que efetivamente pousará. `.claude/skills/raias-e-pouso/SKILL.md:36-45`.
10. **Passo 3 — conforme.** Acrescentar ao rito o censo obrigatório de leitores e escritores. Se houver mudança em JS estático ou componente da base, incide também o smoke das duas cascas. `CLAUDE.md:150-178`; `.claude/skills/front-ui/SKILL.md:15-16`.
11. **Passo 4 — conforme.** Respeitar a vez autorizada e o pouso das raias prontas. `.claude/skills/raias-e-pouso/SKILL.md:46-50`.
12. **Passo 5 — conforme.** Atualizar as linhas do BACKLOG no marco correspondente. `.claude/skills/raias-e-pouso/SKILL.md:51-54`.

13. **Porta de hoje (perguntas 2 e 4).**
    - Cadastro exige login, POST e `editar_cadastro`. Busca pelo PK sem recorte de visibilidade. A disputa é expressamente isenta de bloqueio. `app/colaboradores/views.py:1738-1752`; `app/colaboradores/mixins.py:285-306`.
    - Gaveta já recorta busca, lista e posição por `get_colaboradores_visiveis`. Aplicar a mesma função no ato de desligar, inclusive mantendo a autorização válida sob a trava. `app/folha/views_rescisao.py:41-71`; exemplo em `app/folha/services/rescisao_emissao.py:45-58`.
    - A proteção efetiva mora em `_travar_alvo`. A recusa `ContaProtegida` hoje é traduzida pela view. Compartilhar esse tratamento e a composição das mensagens, adaptando o destino à gaveta. `app/core/credenciais.py:91-95`; `app/colaboradores/views.py:1501-1509,1753-1761`.
    - Data vazia significa hoje no cadastro. A gaveta deve recusá-la antes do executor. Data inválida, motivo vazio e futuro acima de 90 dias já são recusados pelo juiz. `app/colaboradores/services/desligamento.py:59-103`.
    - Conta de gestão: o executor chama a função que bloqueia a conta comum ou mantém a protegida, integral ou pessoal. A mensagem correspondente já sai na resposta e no histórico. `app/core/credenciais.py:412-425`; `app/colaboradores/services/desligamento.py:245,272-278`.
    - A posição da gaveta pode abrir qualquer pessoa visível encontrada. Hoje, o espelho depende de existir data de demissão, e a lista exige data registrada. `app/folha/views_rescisao.py:68-71,170-178`; `app/folha/services/rescisao.py:67-73`.

14. **Duplo clique (pergunta 3).** A porta trava, relê e julga novamente. Na efetivação, o segundo pedido recebe “já está desligado”. Agendamento idêntico retorna sucesso sem nova gravação. Agendamentos com datas ou motivos diferentes ainda podem regravar a intenção. Provar os três casos. `app/colaboradores/services/desligamento.py:63-64,156-177,205-219`; `app/chamados/models.py:3315`.

15. **Sem TXT (pergunta 5).** `esta_desligado` responde pelo estado efetivado, e `com_estado_do_desligamento` já o usa na lista. `app/colaboradores/services/desligamento.py:29-56,106-115`.
    - `ler_data_inicio_rescisao` e `veredito_rescisao` respondem pelo início e pelo arquivo vigente, usados na prévia e emissão. O veredito distingue outra saída na mesma competência. Compartilhar o predicado pertinente em lote, evitando chamar o veredito completo por pessoa. `app/folha/services/rescisao_veredito.py:56-57,121-150,199-206`; `app/folha/views_rescisao.py:120`; `app/folha/services/rescisao_emissao.py:56-58`.

16. **Teto (pergunta 6).** Parece caber em 140 linhas com reaproveitamento. Os maiores riscos são os itens (2), (3) e (5), pela resposta compartilhada, confirmação nas duas telas e autorização sob concorrência. Contagem efetiva [nao verificado]. `app/colaboradores/views.py:1743-1761`; `app/templates/core/_dialogo.html:228-261`.

**ENTRADA-DE-OBRA (pergunta 8)**

- (1) O sistema já desliga corretamente pela porta existente. Falta realizar o ato dentro da gaveta, uma entrega de produto. `app/templates/folha/_rescisao_posicao.html:101`.
- (2) A ausência de medida foi suprida: 357 desligados nas oito competências, 577 candidatos ao formulário e zero minutos de mudança de cálculo, segundo x_4. Cada saída registrada corresponde a um dia-colaborador. A validação integral do filtro ainda carece de prova. `x_4_entrada_da_obra.md:5-18`; `CLAUDE.md:263-269`.
- (3) A porta existente resolve a escrita. A integração da tela entrega o ato único solicitado. `app/colaboradores/services/desligamento.py:139`; `CLAUDE.md:270-272`.
- (4) Os juízes necessários existem. Dependência de unificação ainda em obra no topo do comboio [nao verificado]. `CLAUDE.md:273-276`.
- (5) Apetite escrito: uma fatia, 140 linhas de produto, 320 de teste e uma volta. Atende `CLAUDE.md:277-281`. [nao verificado]

**NAO VERIFICADO**

- Identidade exata da base: x_3 cita 45a9f5c15, o pedido cita b7f40bb14 e a cópia não possui metadados Git. Estado da fila e pousos [nao verificado].
- X_4 não demonstra falsos positivos e negativos zerados, nem a cobertura integral da primeira competência, cujo corte pode começar em abril. `CLAUDE.md:265-268`; `app/ponto/janelas.py:66-75`.

**SEGURAM O POUSO (pergunta 7)** [nao verificado]

- Desligamento sem confirmação ou após cancelar. `app/docs/LEIS-UI.md:87-93`.
- Resultado diferente entre as duas telas. `app/docs/LEIS-UI.md:23-29`.
- Duplo clique gravando duas vezes. `app/colaboradores/services/desligamento.py:63-64,212-219`.
- Desligamento sem permissão ou fora da visibilidade. `app/folha/views_rescisao.py:65-71`.
- Regressão, mudança de regra, teto excedido ou caso de origem incompleto. `CLAUDE.md:166-178,277-281`.
- Rito obrigatório incompleto ou leitura final reprovada. `CLAUDE.md:150-154,175-178`.

## 29/12 17:06 · sessao 49e0bd10a7e0 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: construir em copia com RED | onde: CLAUDE.md:20 [nao verificado]

**DIVERGENCIA**

Nenhuma encontrada. As duas divergências anteriores foram resolvidas pelo x_6. `app/docs/LEIS-UI.md:39`, `app/docs/LEIS.md:101`.

**Conferência item por item**

- Aval (1) — Ícone conforme L10, com exceção expressa para as duas cores. `app/docs/LEIS-UI.md:120`.
- Aval (2) — Saída dos caminhos expressamente autorizada. Telas preservadas pelo endereço. `app/docs/CORTES.md:3006`, `app/docs/CORTES.md:3363`.
- Aval (3) — Resolvido pelo x_6, condicionando o Voltar de Rubricas. `app/docs/LEIS-UI.md:39`.
- Aval (4) — Correção do manual coerente com a regra exibida. `app/templates/folha/index.html:81`.
- Aval (5) — Reversão por commit próprio compatível com a lei. `CLAUDE.md:177`. [nao verificado]
- x_2 — Dois textos expressamente autorizados. `app/templates/base.html:247`, `app/templates/base.html:250`.
- x_3 — Mesmo juiz de permissão das duas telas. `app/colaboradores/mixins.py:348`, `app/holerite/views.py:52`.
- Passo 1 — Cópia própria, construtor e RED conforme a lei. `CLAUDE.md:20`, `CLAUDE.md:329`.
- Passo 2 — Alteração dos selos coerente com as emendas. `app/docs/CORTES.md:3008`.
- Passo 3 — Rito de mão única correto, incluindo volta intermediária. `CLAUDE.md:151`, `CLAUDE.md:163`.
- Passo 4 — Ordem compatível com a disciplina de comboios. `.claude/skills/raias-e-pouso/SKILL.md:41`.
- Passo 5 — Segunda divergência fechada. Deploy pelo caminho oficial e push condicionado ao smoke das duas cascas. `app/docs/LEIS.md:101`, `.claude/skills/raias-e-pouso/SKILL.md:79`.

**OBSERVACAO**

1. O script compartilhado precisa permanecer pelos dois links do Fechamento. `app/templates/base.html:343`, `app/templates/ponto/fechamento.html:88`.
2. Selo adicional do Painel usa as mesmas sentinelas e exige quatro atalhos. A alteração prevista nas sentinelas o atende. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:137`, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:158`.
3. Outros selos preservam o atalho do Retrato e o item Folha. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:113`, `app/folha/tests/test_volta_do_fechamento.py:150`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:377`.
4. A resposta preguiçosa de `ver_folha` deve existir também fora do ramo staff, pelo Voltar de Rubricas. Há selo de zero consultas sem acesso. `app/core/context_processors.py:42`, `app/core/tests/test_selo_navbar_preguicosa.py:55`.
5. Ambos os itens antigos do menu eram visíveis ao staff. As portas Folha e Fechamento exigem `ver_folha`. Exportar e Rubricas exigem `editar_folha`. `app/templates/base.html:126`, `app/folha/views_gestao.py:33`, `app/ponto/views.py:1123`, `app/folha/views.py:38`, `app/folha/views.py:122`.
6. Quem vê e edita mantém Rubricas em Mais, Integrações através de Rubricas, Histórico e Gerar TXT com empresa escolhida. `app/folha/views_gestao.py:260`, `app/folha/views_gestao.py:291`, `app/templates/folha/rubricas_quadro.html:11`.
7. Quem só vê perde os caminhos expressamente aceitos no aval, mantendo o Histórico. Quem edita sem ver já era recusado no destino antigo do Voltar. Integrações e Histórico exigem o mesmo direito da Folha nova. `app/folha/views.py:580`, `app/folha/views.py:595`, `app/folha/views.py:654`.
8. O copiloto mantém a indicação antiga, como registrado no aval. O manual também conserva uma orientação sobre aprovação na seção 8. `app/api/views_mensageria.py:66`, `app/templates/core/manual.html:164`.
9. Nas buscas realizadas, nenhuma dependência adicional de teclado ou busca do sistema foi encontrada. `app/templates/base.html:393`, `app/static/js/hasner-ui.js:36`, `app/core/busca.py:207`.
10. As referências do aval aos arquivos de produto conferem. A referência antiga ao BACKLOG:3066 deslocou-se para `app/docs/BACKLOG.md:3077`. A linha da obra está em `app/docs/BACKLOG.md:3101`.

**NAO VERIFICADO**

- O x_6 informa 26 contas que editam e zero sem direito de ver. Contagem independente e distribuição por staff [nao verificado].
- Os zero cliques, a situação dos comboios e a identidade Git do hash [nao verificado].

**6. O que segura o pouso** [nao verificado]

- RED pelo motivo certo, defeitos plantados e teto de 60/180 linhas, uma volta. `CLAUDE.md:20`, x_1.
- Volta intermediária verde e verificador Codex sem bloqueios. `CLAUDE.md:151`. [nao verificado]
- Caso de origem nas duas resoluções, cinco destinos, foto e testes de permissões, sem gerar TXT. x_1, x_3. [nao verificado]
- Suite inteira, bateria do comboio e selos das duas cascas verdes. `app/docs/LEIS.md:100`, `app/docs/LEIS.md:101`.
- Opus final com APROVA-DIFF da árvore certificada. `.claude/skills/cura-e-selos/SKILL.md:49`.
- Commit reversível, vez autorizada, deploy oficial e aviso com frase de reversão. `app/docs/LEIS.md:135`, x_1.
- O smoke de clique nas duas cascas segura o **push**, conforme x_6 e `app/docs/LEIS.md:101`.

## 29/12 17:03 · sessao d29fe1bb91bb · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir alcance coletivo, empresa histórica e índice | onde: app/core/media_protegida.py:81,49; app/ponto/migrations/0084_indice_das_selfies.py:7

**1. Acesso do próprio colaborador**

- Selfies das duas pastas e foto cadastral própria continuam acessíveis. `app/core/media_protegida.py:31-34,124-125`
- Ausências, cartas, holerites, chamados e cadernos continuam recusados ao colaborador comum pela mídia direta. `app/core/media_protegida.py:122-130`
- Holerite próprio, link temporário e anexo autorizado do chamado continuam disponíveis pelas portas específicas. `app/holerite/views.py:1237-1251,1416-1437`, `app/relatorios/views.py:1078-1105`
- **Fila 1:** conferir na virada o colaborador cujo login pessoal ainda seja staff. Ele pode perder acesso à própria foto se ficar sem o direito correspondente. `app/core/credenciais.py:222-228`, `app/core/media_protegida.py:122-125`

**2. Direitos e cobertura das pastas**

- A tabela cobre os dez campos `upload_to` encontrados no código e relacionados em x_5. `app/core/media_protegida.py:53-65`
- Os direitos são cumulativos e a guarda confere todos os titulares encontrados. `app/core/media_protegida.py:71-90`
- A precedência do lote de holerites sobre a pasta individual está correta. `app/core/media_protegida.py:62-63,108`

**3. Coletivos e empresa histórica**

- **Bloqueio 1:** alcance integral é inferido pela visibilidade dos colaboradores atuais. Isso não comprova autoridade integral sobre documentos coletivos de composição histórica desconhecida. `app/core/media_protegida.py:81-90`, `app/relatorios/models.py:98-123`
- **Bloqueio 2:** a consulta descarta empresas históricas nulas. O motor admite holerite cujo CNPJ impresso não corresponde a uma empresa cadastrada. Nesse caso, falta a conferência histórica exigida pelo contrato. `app/core/media_protegida.py:47-49`, `app/holerite/motor.py:501-506`
- **Fila 2:** o maço ainda confere somente `ver_folha`. Sua proteção pertence à fatia 2. `app/holerite/views.py:917-948`

**4. Recusa e trilha**

- Recusas documentais normais devolvem o mesmo 403. Caminho inválido recebe 404 e ausência de sessão segue o `login_required`. `app/core/media_protegida.py:100-105,129-130`
- A trilha deduplica por conta, caminho e ação, dentro da transação. Recusa apenas por direito ou alcance não gera esse evento. `app/core/media_protegida.py:93-97,119-127`, `app/core/observ.py:142-152`
- **Fila 3:** comprovação da origem dos arquivos operacionais, resposta do Caddy e quadro neutro ficam para a fatia 3. `app/core/media_protegida.py:52,66-67,116-117`, `app/templates/core/_d2_feed.html:6`

**5. Índices**

- **Bloqueio 3:** a migration cria dois índices comuns na mesma transação. Escritas de batidas podem esperar até o término dela. `app/ponto/migrations/0084_indice_das_selfies.py:4-10`, `app/ponto/registro_batida.py:230,470`
- O anexo x_3 informa 151.664 arquivos em `batidas/` e 152.567 em `fotos_batidas/`. Quantidade de linhas das tabelas e duração da trava [nao verificado].
- Molde existente com `CONCURRENTLY` não localizado. [nao verificado]
- Menor troca proposta: `atomic = False` e `AddIndexConcurrently` nas duas operações. `app/ponto/migrations/0084_indice_das_selfies.py:4-10`

**6. Consultas**

- Superusuário ativo: duas consultas adicionais por documento com titular, uma pelas referências e outra pelo alcance. `app/core/media_protegida.py:31-34,80-90`
- Staff comum: essas duas, mais resolução do perfil, eventual leitura do colaborador e permissões. Supervisor de posto acrescenta resolução dos donos. `app/colaboradores/mixins.py:150-175,203-234,243-270,348-366`
- Para 60 fotos, são pelo menos 120 consultas adicionais de autorização do superusuário. Para 30, são 60. `app/colaboradores/views.py:1188`, `app/core/views.py:1181`
- **Fila 4:** medir o total por perfil e a latência real. [nao verificado]

**7. Qualidade da prova**

- Os nomes dos testes que falharam em x_4 são coerentes com os defeitos descritos. Motivo exato de cada falha, sem traceback [nao verificado]. [nao verificado]
- Os dois selos da volta anterior foram atendidos no código. `app/core/media_protegida.py:96`, `app/core/tests/test_media_protegida.py:64-67`
- **Fila 5:** faltam testes de isolamento entre clientes, alcance integral apenas aparente, empresa histórica desconhecida, ausência de trilha por simples falta de direito e concorrência na deduplicação. `app/core/tests/test_media_protegida.py:130-220`

**8. Trava e importação**

- Sim. `FOR NO KEY UPDATE` continua incompatível com outra trava do mesmo tipo sobre a mesma conta. A segunda gravação espera a primeira. `app/core/credenciais.py:78-88`, `app/core/media_protegida.py:93-97`
- O teste existente confirma a emissão dessa trava. `app/core/tests/test_chave_contas.py:961-969`
- Nenhum ciclo identificado pela leitura dos imports de UI, core e CI. `app/config/urls.py:21-22`, `app/config/urls_core.py:2`, `app/config/urls_ci.py:3`, `app/core/credenciais.py:40-71`

Suíte informada em x_9: 23.368 testes, verde. Execução independente [nao verificado]. [nao verificado]

## 29/12 17:03 · sessao 4762099efeb0 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: consumidor novo aumenta a disputa pela trava de Empresa mesmo com a chave desligada | proximo: medir bloqueadores e isolar as duas novas travas | onde: app/chamados/reconciliador.py:1745-1754

**1. O que a medida mede**

- `sql_batida` soma o tempo de relógio de cada execução SQL, incluindo espera por trava, execução no banco, I/O e comunicação. O tempo específico de trava não foi publicado. `x_3_roteiro.py:411-438`. [nao verificado]
- A e D têm 29 conexões de batida, uma do consumidor e uma do observador. O disparo reproduz os horários originais, compartilhando uma CPU no runner. `x_3_roteiro.py:449-460,806-852,1563-1569`.
- As rodadas usam o mesmo perfil dentro de cada ensaio, mas a concorrência efetiva varia. Em x_1, D mantém o consumidor por 45 s a cada disparo. Em x_2, mesmo saindo no vazio, D trabalha entre 54 e 66 s por rodada, contra 39 a 44 s de A. `x_1_medida_1.txt:3-6`, `x_2_medida_2.txt:3-6`.
- O roteiro encerra A/D quando acabam as batidas e os eventos novos, podendo deixar estoque antigo. Conta bloqueadores a cada 0,5 s, mas omite essas amostras na saída raspada. `x_3_roteiro.py:168-200,684-686,846-906,1178-1184,1635-1647`.
- A contribuição isolada do roteiro e da concorrência real para a demora permanece [nao verificado].

**2. A consulta a mais**

- É o `exists()` de `ParametroSistema`, procurando empresa, chave `batida_recalculo_na_fila` e valor `1`. `app/ponto/registro_batida.py:171-187`.
- No roteiro, roda em autocommit, antes das transações de lavra. É um SELECT comum, com trava de leitura da tabela e sem trava de linha explícita. `x_3_roteiro.py:139-143`, `app/ponto/registro_batida.py:171-187`.
- Descontada essa consulta, as 58 batidas de x_2 têm contagem SQL idêntica à de A e continuam mais lentas. `x_2_medida_2.txt:11`.

**3. A causa da demora**

- Chave desligada segue pela deduplicação, julgamento de colisão e criação da batida, sem o novo atomic exterior da modalidade FILA. `app/ponto/registro_batida.py:178-261`.
- A criação dispara reconstrução dos turnos, cartório, reconciliação de chamados e adesão. Os novos savepoints desses sinais são condicionados à modalidade FILA. `app/ponto/signals.py:21-61,100-117,171-176,251-280`.
- A batida continua produzindo eventos ordinários. O cartório já disputa Empresa → Colaborador durante a lavra. `app/ponto/nucleo.py:40-97`, `app/ponto/services/cartorio.py:1063-1101`.
- Depois da criação, julga os dias afetados e recalcula o mensal via `on_commit`, executado imediatamente no autocommit do ensaio. `app/ponto/registro_batida.py:295-310`, `app/ponto/services/fechamento.py:2436-2474,2486-2498`.
- Esse mensal já tomava Empresa → Colaborador em A. A trava de Empresa é `FOR NO KEY UPDATE` e permanece durante o recálculo. `app/folha/export.py:655-673`, `app/chamados/models.py:3315-3322`, `app/ponto/services/fechamento.py:2521-2545`.
- **Mudança principal:** o consumidor ordinário de A tomava Colaborador nas duas etapas. D passou a tomar Empresa → Colaborador durante reconciliação, fábrica de perguntas e HE. `app/chamados/reconciliador.py:1745-1754` e x_4, trecho antigo a partir de `app/chamados/reconciliador.py:1644`.
- Assim, o consumidor pode segurar Empresa enquanto espera um colaborador, atrasando batidas de outros colaboradores da mesma empresa. A batida também pode fazer o consumidor esperar. `app/ponto/services/fechamento.py:2528-2545`.
- A fila antiga de REGEN também mudou de Evento → mensal para Empresa → Colaborador → Evento. O consumidor passou a priorizar pedidos financeiros, atualizar o corte temporal e procurar recuperações mesmo com a chave desligada. `app/chamados/reconciliador.py:1682-1727,1780-1835`.
- A trava advisory do consumidor protege contra outro consumidor do mesmo schema. `app/chamados/reconciliador.py:1549-1577`.
- **Certeza alta** sobre a ampliação das travas. Sua participação quantitativa na demora permanece [nao verificado].
- Medida de até 10 minutos, com base preparada: três rajadas D de 29 batidas, normal, com as duas transações ordinárias de A e com cron desativado. Registrar SQL demorado, `wait_event_type`, `pg_blocking_pids` e duração das travas de Empresa. A hipótese é testável nas linhas `app/chamados/reconciliador.py:1747,1752`.

**4. A pessoa diferente**

- `furo_apurado` é um booleano de três estados. O mensal calcula faltas e filtra os dias pelo encerramento efetivo do turno, usando o relógio de cada passada. `app/ponto/models.py:365-376`, `app/ponto/services/fechamento.py:859,1158-1163`, `app/ponto/turnos.py:2066-2096`.
- A corrida mais plausível é a última lavra acontecer antes ou depois do encerramento de um turno. Outra possibilidade é uma batida mudar os fatos entre as leituras do mensal. Ambas existem também em A. `app/ponto/registro_batida.py:250-258`, `app/ponto/services/fechamento.py:453-508`. A corrida concreta é [nao verificado].
- O número final compara todas as fotografias com A1, inclusive A4. A chave inclui data, tipo e versão. Duas diferenças podem ser um único dia nas versões motor e oráculo. `x_3_roteiro.py:1043-1074,1245-1274`, `app/ponto/services/fechamento.py:1496,1553`.
- O x_2 mostra diferença apenas nesse campo, sem identificar rodada, datas, versões ou valores. Erro monetário [nao verificado]. `x_2_medida_2.txt:9`.
- A próxima lavra bem-sucedida recria os valores diários. Competência entregue ou ausência de nova lavra podem impedir a correção. `app/ponto/services/dia_pago.py:364-382`, `app/ponto/services/fechamento.py:1130-1149`.

**5. A menor cura**

- Candidata: restaurar a trava exclusiva de Colaborador nas duas etapas ordinárias, preservando Empresa → Colaborador nos pedidos financeiros. `app/chamados/reconciliador.py:1747,1752,1786`.
- Risco: reintroduzir inversão de travas, adiamento do cartório e veto do mensal em operações disparadas pela reconciliação. Segurança dessa reversão [nao verificado]. `app/ponto/services/cartorio.py:2448-2477`, `app/ponto/services/fechamento.py:1133-1150`.
- Se subir como está, a chave desligada mantém o financeiro da batida inline, mas o consumidor continua com as novas travas. A sombra já mostrou mediana de resposta de 2,47 para 3,81 s, sem falhas nas batidas. Impacto em produção [nao verificado]. `app/ponto/registro_batida.py:293-310`, `app/chamados/reconciliador.py:1745-1754`, `x_2_medida_2.txt:7`.

## 29/12 17:02 · sessao 8daf7077534a · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 8 | proximo: despachar amostra e estudo pelo Codex | onde: CLAUDE.md:325-338

## DIVERGENCIA

**D1 — Item (5), passo 2.** O aval diz «a sessão mede quanto pesa cada passada». A regra determina que a sessão principal não faz sonda nem contagem inline. A emenda cobre quem constrói. Correção mínima: «a sessão despacha a medição pelo Codex». Aplicar também aos passos 1 e 6. (x_1_aval.txt:9; CLAUDE.md:328-338)

## OBSERVACAO

- **O1 — Item (1), passo 1.** Amostra permitida pelo envelope único, em papel sonda, com saída raspada. A construção pode seguir independentemente dela. (.claude/skills/codex-e-agentes/SKILL.md:19; x_1_aval.txt:5)
- **O2 — Item (2).** Grade possível. Preservar frequência, argumentos, empresas e passos. A exceção do lembrete tem fundamento no juiz de prazo. (app/config/crons.py:415-455; app/ponto/turnos.py:3587)
- **O3 — Item (3).** O selo alcança exatamente as rotinas pretendidas, descontadas as duas exceções expressas. (app/config/crons.py:415-455,804)
- **O4 — Item (4), passo 6.** A conferência posterior está expressamente dispensada como condição de pouso. Registrar os dois números e respeitar a tentativa única. (x_1_aval.txt:4,8) [nao verificado]
- **O5 — Item (5).** Existe modo sem gravação. `montar_contexto_painel` e `na_fila` chamam `particionar_verbos` separadamente. `toques` e `bloqueios_para_fechar` já compartilham a partição. (app/core/management/commands/lavrar_badge_navbar.py:63-91; app/chamados/services/painel.py:230; app/chamados/services/na_fila.py:19)
- **O6 — Passo 3.** Opus autorizado para `crons.py`, RED primeiro, cópia e documentação no mesmo commit. Teto da terceira fatia expressamente emendado. (CLAUDE.md:23-37,331; app/docs/LEIS.md:134; x_1_aval.txt:10-12)
- **O7 — Passo 4.** Rito compatível. Acrescentar a checagem de import tardio antes da reserva da VM e respeitar o limite de 30 minutos do comboio. (app/docs/CORTES.md:2419; CLAUDE.md:150-154; .claude/skills/raias-e-pouso/SKILL.md:41-45)
- **O8 — Passo 5.** Instalação depois do deploy, no mesmo ato do pouso. O seco deve mostrar o diff integral, que precisa conter exclusivamente as alterações autorizadas. Há precedente expresso. (app/docs/CORTES.md:2470; bin/crons.sh:18-40)

## GRADE RECOMENDADA — 60 minutos

Cada linha indica todos os minutos de disparo dentro de cada hora. Os dois primeiros grupos são exceções expressas. (x_1_aval.txt:6; app/config/crons.py:415-455)

| Minutos | Rotinas |
|---|---|
| 00–59 | consumir_eventos_celula |
| 00,05,10,15,20,25,30,35,40,45,50,55 | processar_alertas_turno |
| 01,06,11,16,21,26,31,36,41,46,51,56 | lavrar_badge_navbar |
| 02,07,12,17,22,27,32,37,42,47,52,57 | detectar_ausencias, escalonar_chamados_supervisao |
| 03,08,13,18,23,28,33,38,43,48,53,58 | lavrar_perguntas_stale, lavrar_pautas |
| 04,09,14,19,24,29,34,39,44,49,54,59 | lavrar_placar_situacional |
| 04,14,24,34,44,54 | reconstruir_lista_resolver |
| 08,18,28,38,48,58 | vigia_de_hora (3 processos) |
| 12,27,42,57 | reconciliar_fantasmas |
| 07,22,37,52 | reconciliar_chamados |
| 03,33 | processar_alertas_avancados |
| 02,32 | reavaliar_ausencias_lancadas (3 processos) |
| 13,43 | fechar_chamados_ausencia |
| 17 | alertar_chamados_sla |
| 47 | fechar_cobranca_com_lastro |

Grade conservadora: os três últimos ficam nas posições 2 e 3 porque suas durações atuais não foram fornecidas. Existem posições 4 disponíveis caso a medida autorize. (app/config/crons_duracao.json:4,30-31; bin/crons_duracao.py:9-13)
Host preservado: acorda_code.sh a cada 5 minutos, acorda.py a cada minuto, vigia_logins.sh a cada 10, vigia_arvore.sh aos 05, lavrar_abriu_nao_bateu.sh aos 07 e fabrica_estado.py aos 25. (app/config/crons.py:335-365)
A separação é de largada. Com 207 s, o badge iniciado no minuto 1 termina aproximadamente em 4:27 e convive com as passadas seguintes. (x_1_aval.txt:5-6)

## SELO E DEPENDENCIAS

- A grade enumera os 17 comandos contínuos. Todos hoje largam em 0 ou 5, exceto reconstruir_lista_resolver. Os dois horários preservados são exceções do selo. Os horários de hora em hora estão incluídos. Nenhum contínuo diário encontrado. (app/config/crons.py:415-455,804-805)
- `CRONS.md` já omite vigia_de_hora, lavrar_pautas, consumir_eventos_celula, alertar_chamados_sla e fechar_cobranca_com_lastro. Completar a tabela no mesmo commit. (app/docs/CRONS.md:21-34)
- A corrente mantém a espera por arquivo de fim. As rotinas alteradas declaram dependências vazias. (app/config/crons.py:415-455,804; bin/cron_run.sh:15-25)
- O B6 compara horários diários fixos. O bloco da sombra e a ordem diária excluem o estágio contínuo. (app/config/orcamento_cron.py:67-81,98-112; app/chamados/tests/test_contract_crons.py:90,577)
- O medidor usa a agenda instalada e trata horários recorrentes como livres. O placar deriva horários, contagens e atraso da configuração. Preferir listas explícitas de minutos. (bin/crons_duracao.py:43-64; app/config/crons.py:2501-2513; app/core/management/commands/pipeline_placar.py:19-52,124)

## NAO VERIFICADO

- Durações atuais dos três comandos sem medida no aval, posição de menor carga real, resultado da amostra, render, suíte, agenda instalada e resultado após 24 h. [nao verificado] [nao verificado]
- Identidade Git da cópia e situação atual dos comboios. [nao verificado]

## O QUE SEGURA O POUSO [nao verificado]

- Rotina perdida, duplicada, frequência alterada ou horário fora da lista modificado. (x_1_aval.txt:13)
- Mudança na hora do lembrete de fim de turno. (x_1_aval.txt:13)
- Violação do selo, escopo ou teto de construção. (x_1_aval.txt:7,12-14)
- RED sem mordida, defeito plantado sobrevivente, volta do meio, suíte ou bateria vermelha, bloqueio do verificador ou falta de APROVA-DIFF. (CLAUDE.md:150-154,175-177; x_1_aval.txt:12) [nao verificado]
- Precedência da Resolver e do quinto comboio. (x_1_aval.txt:11)
- Render recusado, diff seco estranho ao aval ou instalação sem check verde. (x_1_aval.txt:12; bin/crons.sh:18-40)

## 29/12 17:01 · sessao 8aaf8fa4cc10 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | curas 5 | proximo: medir as duas leituras do dia do fato e as consultas por disputa | onde: app/chamados/services/fila_por_causa.py:160,319

Os 165 s de mediana e 207 s nas piores corridas vêm do anexo fornecido. A divisão desse tempo entre as passadas permanece [nao verificado].

**1. O caminho, na ordem**

- Uma execução global a cada cinco minutos, abrangendo todas as empresas do tenant, com `--apply`. O envelope mede a duração total. `app/config/crons.py:29,433,2050`; `bin/cron_run.sh:7-13`.
- `montar_contexto_painel(so_placar=True)` monta o queryset sem filtros e executa sete contagens por status e urgência. `app/chamados/services/painel.py:200-226`.
- `particionar_verbos` lê os vivos, os créditos das perguntas e classifica cada chamado uma vez. `app/chamados/services/painel.py:230`; `app/chamados/services/raiox.py:72-190`; `app/chamados/services/verbos.py:30-62`.
- Mais doze contagens de resoluções humanas, validações e resoluções automáticas, nas janelas hoje, 48h, 72h e 7d. `app/chamados/services/painel.py:237-280`.
- `placar_aceite` lê cobranças, registros de abertura e respostas dos últimos sete dias. `app/chamados/services/verbos.py:287-362`.
- `particionar` carrega a fila de cobrança, determina o dia de cada chamado, busca vínculos e feriados em lote e lê a última lavra de fase. `app/chamados/services/fila_por_causa.py:159-184`.
- Carrega batidas e células previstas desde o fato mais antigo menos 60 dias. Pareia uma vez por pessoa com batidas e escolhe uma gaveta por chamado. `app/chamados/services/fila_por_causa.py:60,186-211`.
- A escolha da gaveta pode consultar a disputa e suas respostas individualmente por chamado. `app/chamados/services/fila_por_causa.py:214-227`; `app/chamados/services/fio.py:121-135`.
- `toques` recebe a partição pronta, mas pergunta novamente o dia do fato. Agrupa por pessoa, pessoa/semana ou chamado. `app/chamados/services/fila_por_causa.py:295-337`.
- `bloqueios_para_fechar` reaproveita partição e dias. Consulta uma competência corrente por empresa representada nas oito gavetas de fechamento. `app/chamados/services/fila_por_causa.py:342-385`.
- `na_fila` repete a partição por verbo de todos os vivos e conta por pessoa e empresa. `app/chamados/services/na_fila.py:10-26`.
- Grava uma única linha, `pk=1`, com o badge, o JSON dos números e o horário da lavra. `app/core/management/commands/lavrar_badge_navbar.py:91-96`.

**2. O que se lê duas vezes**

- `dias_do_fato`: exatamente os mesmos chamados, primeiro em `particionar`, depois em `toques`. O mapa já está em `p['dias']`. `app/chamados/services/fila_por_causa.py:160,211,319`.
- Esse juiz pode carregar todo o histórico de batidas de uma pessoa, células e escalas, além de julgar tentativas individualmente. Repeti-lo pode custar muito mais que duas consultas. `app/chamados/juizes.py:179-258`; `app/ponto/turnos.py:3154-3250`.
- `particionar_verbos`: duas vezes sobre os mesmos status vivos, globalmente. Mudam a ordenação do queryset e o instante de leitura. `app/chamados/services/painel.py:96-155,230`; `app/chamados/services/na_fila.py:16-19`.
- `qs_na_fila`: usado nas contagens do painel e na montagem das gavetas. Mesmo universo de cobrança, sujeito ao relógio do silenciamento. `app/chamados/services/painel.py:189-226`; `app/chamados/services/fila_por_causa.py:159`.
- A mesma disputa pode ser consultada e julgada para vários chamados. Cada busca individual chama um juiz que já aceita o lote inteiro. `app/chamados/services/fio.py:135,165-193`; `app/chamados/models.py:2094-2147`.
- `placar_aceite` percorre duas vezes as cobranças de sete dias, uma por usuário e outra por colaborador. A carga pode ser compartilhada. `app/chamados/services/verbos.py:318-340`.
- O pareamento histórico do dia do fato e o pareamento cru dos vizinhos usam alimentações diferentes. A equivalência entre eles não está demonstrada. `app/ponto/turnos.py:3231-3247`; `app/chamados/services/fila_por_causa.py:186-201`.

**3. Quem lê cada número gravado**

| Campo | Leitor encontrado |
|---|---|
| `badge_chamados` | Navbar e painel de chamados. `app/core/context_processors.py:84`; `app/templates/base.html:173`; `app/templates/chamados/painel_gestao.html:214` |
| `badge_registrados` | Tooltip da navbar e painel. `app/core/context_processors.py:141`; `app/templates/base.html:172`; `app/templates/chamados/painel_gestao.html:216` |
| `verbos_contagens` | Pílulas Validar, Cobrar, Decidir e Arquivados, atualizadas por JS. `app/templates/chamados/painel_gestao.html:335-338` |
| `equipe_janelas`, `resolvidos_auto` | Quadro de desempenho. Das resoluções automáticas, usa hoje e 7d. `app/templates/chamados/painel_gestao.html:339-341` |
| `aceite` | Lente de cobranças, seis números. `app/templates/chamados/painel_gestao.html:343-349` |
| `na_fila`, `na_fila_por_empresa` | Inteligência, contador de chamados abertos. `app/inteligencia/views.py:119-121`; `app/templates/inteligencia/index.html:97` |
| `lavrado_em` | Idade no tooltip e auditoria de cron parado. `app/core/context_processors.py:123-124`; `app/chamados/management/commands/auditar_invariantes_chamados.py:1279-1283` |

- Sem leitor específico encontrado na aplicação: `badge_admin`, `badge_toques`, `badge_solicitacoes`, `badge_soma_dos_verbos`, `bloqueios_para_fechar_hoje`, `bloqueios_por_empresa`. Há testes que exigem parte desses campos. `app/core/management/commands/lavrar_badge_navbar.py:66-78`; `app/core/tests/test_badge_navbar_consome_particao.py:45-46`.
- Também sem consumo encontrado pelo JS: `registros_n`, `cobranca`, `arquivados`, contagens de atrasados/urgentes dos verbos e histórico. `app/chamados/services/painel.py:291-299`; `app/templates/chamados/painel_gestao.html:334-349`.
- O pré-fechamento calcula seus próprios bloqueios pela função existente. `app/folha/management/commands/pre_fechamento.py:42-46`.
- O endpoint de placar publica o JSON inteiro. Consumidores externos à cópia permanecem [nao verificado]. `app/chamados/views.py:968-987`.

**4. Curas mantendo todos os números**

Ordem provisória por ganho provável, ainda [nao verificado]. Tamanhos estimados de produto.

1. **20–35 linhas.** Buscar disputas em lote pelo juiz existente, carregar perguntas e decisões juntas e reaproveitar o julgamento por disputa. Risco médio, sobretudo a tranca e a precedência da disputa eleita. `app/chamados/services/fio.py:165-193`; `app/chamados/models.py:2094-2147`.
2. **3–5 linhas.** `toques` consome `p['dias']`, como os bloqueios já fazem. Conserva a resposta do mesmo juiz para o mesmo chamado. Risco baixo. `app/chamados/services/fila_por_causa.py:319,364-367`.
3. **8–15 linhas.** Entregar o mapa de verbos produzido pelo painel a `na_fila`. Conservar o agrupamento existente por pessoa e empresa. Risco baixo, desde que o instante e o universo sejam compartilhados. `app/chamados/services/painel.py:230`; `app/chamados/services/na_fila.py:19-26`.
4. **2–5 linhas.** Carregar a célula junto do chamado e dispensar followups na partição por causa. Evita consultas individuais do dia forte e materialização desnecessária. Risco baixo. `app/chamados/juizes.py:105`; `app/chamados/services/painel.py:98-100`; `app/chamados/services/fila_por_causa.py:159-211`.
5. **4–8 linhas.** Pular as contagens de resolvidos, fechados, cancelados e emergências quando `so_placar=True`. Nenhuma delas entra no retorno desse ramo. Risco baixo. `app/chamados/services/painel.py:217-226,291-299`.

**Decisão adicional:** retirar os números sem leitor permitiria dispensar toda a partição por causa nesta rotina. O número de registrados já corresponde à fila de cobrança calculada pelo painel. Exigiria novo aval, pois altera campos gravados e contratos existentes. `app/core/context_processors.py:147-150`; `app/core/tests/test_badge_navbar_consome_particao.py:45-46`.

**5. O que a sessão precisa cronometrar**

- Painel, separando créditos das perguntas, partição por verbo, contagens e aceite. `app/chamados/services/painel.py:200-299`.
- Partição por causa, separando dia do fato, vínculos/feriados, batidas/pareamento e disputa/respostas. `app/chamados/services/fila_por_causa.py:159-227`.
- Toques, sobretudo o segundo `dias_do_fato`, bloqueios, `na_fila` e gravação. `app/core/management/commands/lavrar_badge_navbar.py:64-93`.
- Em cada trecho, tempo total, tempo de SQL, quantidade de consultas e pessoas/chamados/disputas distintos. Distribuição atual e ganho em segundos [nao verificado].

A menor cura demonstrável pelo código é reaproveitar `p['dias']`. A de maior ganho efetivo fica para a medida. `app/chamados/services/fila_por_causa.py:211,319,364`.

## 29/12 17:01 · sessao 2f3f787bd4a9 · - · - · origem=Ronald (tmux)

- `furo_apurado` é um booleano de três estados, separado das horas de falta (`app/ponto/models.py:365-376`). O fechamento obtém os dias sem par pelo motor e filtra os turnos efetivamente encerrados (`app/ponto/motor_calculo_v2.py:3061-3084`, `app/ponto/services/fechamento.py:1158-1163`).
- A hipótese principal é a última lavra ocorrer antes ou depois do encerramento/expiração do turno. Cada passada usa seu próprio relógio (`app/ponto/services/fechamento.py:859,493-508`, `app/ponto/turnos.py:2066-2096`). O mesmo filtro já existia em A, conforme x_4. A concorrência também permite mudança de fatos entre as leituras (`app/ponto/registro_batida.py:250-258`). A corrida concreta permanece [nao verificado].
- As duas diferenças podem representar um dia gravado nas versões motor e oráculo, ambas com a mesma lista de furos (`app/ponto/services/fechamento.py:1496,1553`). O comparador de x_3 conta campos por chave incluindo versão, confrontando todas as rodadas com A1, inclusive A4. Datas, versões, rodada divergente e valores não foram publicados [nao verificado].
- O x_2 não apresenta diferença nas rubricas monetárias. A próxima lavra bem-sucedida recria as linhas e seus booleanos (`app/ponto/services/dia_pago.py:364-382`). A competência entregue pode impedir nova lavra (`app/ponto/services/fechamento.py:1130-1149`). A correção efetiva posterior é [nao verificado].

## 29/12 17:01 · sessao 0e017f97e00a · - · - · origem=Ronald (tmux)

- A mudança principal é a aquisição de uma trava de Empresa durante as duas etapas ordinárias do consumidor. A travava Colaborador. D usa `_colaborador_do_evento_travado`, tomando Empresa antes de Colaborador e conservando ambas durante as operações. Confiança alta no mecanismo, participação efetiva na demora [não verificado]. `app/chamados/reconciliador.py:1745-1754`, `app/ponto/services/fechamento.py:2528-2544`, `app/folha/export.py:655-674`.

- A disputa pela Empresa alcança colaboradores distintos, tanto no fechamento mensal síncrono quanto no julgamento de célula da batida. `app/ponto/services/fechamento.py:2436-2463`, `app/ponto/services/cartorio.py:1063-1099`, `app/ponto/signals.py:100-117`.

- Mesmo desligado, D prioriza obrigações financeiras, consulta pedidos entre grupos ordinários, procura recuperações por lote e atualiza o corte temporal. REGEN também muda para Empresa→Colaborador→Evento. `app/chamados/reconciliador.py:1680-1723,1780-1812`.

- x2 chama o consumidor sem prazo explícito, dispensando polling no vazio. Ainda há concorrência distinta devido às mudanças acima. `app/chamados/management/commands/consumir_eventos_celula.py:31`, `app/chamados/reconciliador.py:1681-1706`.

- Reverter isoladamente as duas transações de `1747` e `1752` permite testar a hipótese. A cura requer preservar Empresa→Colaborador nas operações que dependem da guarda financeira. Sem isso, o cartório pode adiar lavra e o mensal recusar por ordem de travas. `app/ponto/services/cartorio.py:2453-2463`, `app/ponto/services/fechamento.py:1133-1150`, `app/ponto/portas/he.py:160-176`. Segurança da reversão [não verificado].

## 29/12 17:00 · sessao 551a577bbb52 · - · - · origem=Ronald (tmux)

Causa principal provável, com certeza alta sobre a mudança de travas: em D, o consumidor ordinário passou a travar Empresa antes do Colaborador nas duas etapas de processamento. Isso amplia a competição para outras batidas da mesma empresa, inclusive com a chave desligada. `app/chamados/reconciliador.py:1745-1754`, `app/ponto/services/fechamento.py:2521-2545`, `app/folha/export.py:655-673`, x_4.

A consulta adicional é `exists()` de `ParametroSistema`, em `app/ponto/registro_batida.py:171-187`, executada em autocommit no roteiro antes de adquirir travas de Empresa/Colaborador. É leitura simples, sem trava de linha. A consulta não explica a demora remanescente após descontá-la, conforme x_2.

A correção candidata é devolver as duas etapas ordinárias à trava anterior somente de Colaborador, preservando Empresa → Colaborador nos pedidos financeiros. Isso altera o comportamento de lavras disparadas pelo consumidor, que podem adiar execução por ordem inversa. `app/ponto/services/cartorio.py:2448-2477,2510-2542`. A aceitação da correção depende de medir novamente as esperas e validar guardas financeiras. [não verificado]

## 29/12 17:00 · sessao 220ce185224c · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: responder entrada da obra | onde: CLAUDE.md:263

## DIVERGENCIA

- Passo 1. O aval manda construir com “0 colabs, 0 min [...] no pouso”. A ENTRADA-DE-OBRA exige medir os afetados pela função real e restringe obras abaixo de 10 colaboradores. Falta dispensar expressamente esse portão, como em outros pedidos de produto. Correção mínima: “A pergunta (2) da ENTRADA-DE-OBRA se registra e não barra”. CLAUDE.md:255-289. [nao verificado]

## OBSERVACAO

**Conferência item por item**

1. **(1) Formulário:** conforme. Usar `esta_desligado`; exigir data na borda da gaveta, preservando o padrão do cadastro. `app/colaboradores/services/desligamento.py:59-70`.
2. **(2) Escritor:** conforme. Atenção à palavra “liberação”: o corte vigente determina bloqueio da conta de gestão, com exceções protegidas e mensagem. Preservar esse comportamento. `app/docs/CORTES.md:3257`.
3. **(3) Confirmação:** conforme. Compartilhar mensagem e diálogo da casa. `hxConfirmSubmit` chama `form.submit()`, que não preserva o fluxo HTMX. A gaveta dispõe de confirmação com `issueRequest`. `app/templates/core/_dialogo.html:228-243`, `:251-262`; `app/docs/LEIS-UI.md:77-93`.
4. **(4) Resposta:** conforme. Reutilizar `_render_posicao`, `_ler` e os motivos existentes. O link da empresa exige `editar_cadastro`. `app/folha/views_rescisao.py:76-103`, `:119-178`; `app/colaboradores/views.py:605-608`.
5. **(5) Permissões:** conforme. Julgar separadamente `ver_folha`, `editar_cadastro` e `editar_folha`. `tem_acao` com várias ações retorna verdadeiro para qualquer uma delas. `app/colaboradores/mixins.py:334-347`.
6. **(6) Sem TXT:** conforme. A consulta paginada já carrega empresa e participantes de rescisão em lote. `app/folha/services/rescisao.py:49-73`.
7. **(7) Registro:** conforme. As quatro emendas são expressas; os demais itens permanecem registrados. Passo 5 conforme. `app/docs/BACKLOG.md:1545`, `:3001`, `:3077`.
8. **Passos 2 e 3:** compatíveis com cópia isolada, mão única, RED, mutantes, volta intermediária, inteira e verificação final. Dossiê obrigatório antes do construtor. `CLAUDE.md:150-178`; `.claude/skills/fila-e-dossie/SKILL.md:34`.
9. **Passo 4:** ordem compatível com a prioridade expressa no aval; conferir arquivos em comum e pré-requisitos antes de abrir. `.claude/skills/raias-e-pouso/SKILL.md:36-45`.

**Porta de hoje — pergunta 2**

10. O cadastro exige login, POST e `editar_cadastro`; desligamento é isento da trava de disputa. Busca diretamente pelo PK, enquanto a gaveta usa `get_colaboradores_visiveis`. Preservar o recorte da gaveta também no POST. `app/colaboradores/views.py:1738-1752`; `app/folha/views_rescisao.py:65-71`.
   - A data vazia vale hoje no cadastro; data inválida, motivo vazio e futuro superior a 90 dias são recusados pelo juiz existente. `app/colaboradores/services/desligamento.py:59-103`.
   - Compartilhar o tratamento de `ContaProtegida` e a composição da mensagem. Hoje ambos moram na view, inclusive o acréscimo de `conta_gestao`. `app/colaboradores/views.py:1501-1509`, `:1754-1761`.
   - Usar também `resposta_acao` para preservar o registro das recusas; a função aceita HTML preparado pela view. `app/core/respostas.py:146-174`.

**Duplo clique — pergunta 3**

11. A efetivação relê o colaborador sob trava. O segundo POST recebe “já está desligado”. Agendamento idêntico retorna sucesso agendado sem gravar novamente. `app/colaboradores/services/desligamento.py:63-64`, `:158-177`, `:205-219`. Existe teste concorrente exigindo um único informativo. `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:61-67`.

**Afastados, férias e rótulo — perguntas 4 e 5**

12. O cadastro mostra formulário para ambos, condicionado a `pode_editar_conta`. A gaveta permite buscar qualquer colaborador visível; sua lista inicial exige data de demissão. `app/templates/colaboradores/editar.html:213-282`; `app/folha/services/rescisao.py:21-34`, `:67-73`.
   - Efetivado: `esta_desligado`, consumido por `com_estado_do_desligamento`. `app/colaboradores/services/desligamento.py:29-56`, `:106-115`.
   - Data de início e TXT vigente: `ler_data_inicio_rescisao` e `veredito_rescisao`, utilizados pela prévia da gaveta. `app/folha/services/rescisao_veredito.py:56-57`, `:131-150`; `app/folha/views_rescisao.py:119-120`.
   - Reaproveitar essas decisões em lote na lista, considerando o episódio da saída. “Sem TXT” não significa autorizado a gerar: há outras travas vigentes. `app/folha/services/rescisao_veredito.py:175-222`.

## NAO VERIFICADO

- Hash exato do quinto comboio: a cópia não possui metadados Git e o anexo mostra tratamento de várias contas onde a cópia ainda trata uma. [nao verificado]
- Medida de afetados, dossiê concluído e situação atual da fila. [nao verificado]
- **Teto (pergunta 6):** parece viável em 140 linhas. O maior risco é compartilhar confirmação, tratamento da resposta e permissões nos itens (2), (3) e (5). Contagem efetiva e suficiência das 320 linhas de teste [nao verificado]. [nao verificado]

## 7. O que segura o pouso [nao verificado]

- Desligamento sem confirmação ou após cancelar. `app/docs/LEIS-UI.md:87-93`.
- Resultado ou trilha diferente entre cadastro e gaveta. `CLAUDE.md:26-28`.
- Duplo clique produzindo duas gravações. `app/colaboradores/services/desligamento.py:158-177`.
- Desligamento sem permissão ou fora do universo visível. `app/colaboradores/mixins.py:240-267`, `:334-347`.
- TXT liberado contrariando o veredito existente. `app/docs/CORTES.md:2755-2759`.
- Caso de origem, provas obrigatórias, teto ou rito do aval descumpridos. `CLAUDE.md:31-32`, `:46-49`, `:166-178`.

## 29/12 17:00 · sessao 1cde6e55fcf3 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 12 | proximo: corrigir os dois pontos do aval | onde: app/folha/views.py:38

**DIVERGENCIA**

- D1 — Item (3), passo 1: «Voltar [...] para todo perfil». Rubricas aceita `editar_folha` isoladamente, mas a Folha nova exige `ver_folha`. Contraria «Sem ação, sem botão». Emenda mínima: Rubricas volta para Exportar quando o perfil edita sem poder ver. O destino antigo também já recusava esse perfil. app/folha/views.py:38,122,580; app/folha/views_gestao.py:31-34; app/docs/LEIS-UI.md:39-41.
- D2 — Passo 5: o caso no navegador e a foto não completam a L-072, que exige smoke de clique nas duas cascas antes do push. Acrescentar essa condição e a cobertura das duas cascas pelos selos de front. app/docs/LEIS.md:101; .claude/skills/front-ui/SKILL.md:15-16.

**OBSERVACAO**

- O1 — Item (1) e complementos x_2 e x_3 conformes. A exceção ao currentColor é expressa. `tem_acao` é o juiz adequado, inclusive para superusuário ativo. app/docs/LEIS-UI.md:120-122; app/colaboradores/mixins.py:334-347.
- O2 — Item (2) conforme às emendas. Preservar as rotas, os dois links do fechamento e o script que atualiza seus parâmetros. Retirar o comentário desatualizado sobre Mais. app/docs/CORTES.md:3006-3008,3363; app/templates/ponto/fechamento.html:88-89; app/templates/base.html:141-142,341-353.
- O3 — Item (4) conforme. O manual também conserva duas instruções desatualizadas sobre aprovação e exportação nas linhas 164 e 197. app/templates/core/manual.html:162-197; app/templates/folha/index.html:81-83.
- O4 — Item (5) conforme. Um commit reversível atende à rede de volta. CLAUDE.md:173-176. [nao verificado]
- O5 — Passos 1 a 3 conformes quanto à construção em cópia, RED, mutantes, volta intermediária, mão única, verificador e opus depois da inteira. CLAUDE.md:22,32,152-178; .claude/skills/cura-e-selos/SKILL.md:50-54.
- O6 — Passo 4 compatível com pouso em comboio. A vez efetiva permanece [nao verificado]. .claude/skills/raias-e-pouso/SKILL.md:42-49.
- O7 — Passo 2 deve distinguir os testes dos atalhos retirados dos testes dos links remanescentes. Há provas de recorte, mudança HTMX e retorno que precisam sobreviver. app/folha/tests/test_gestao_atalhos.py:40-105; app/folha/tests/test_fechamento_para_folha.py:314-328.
- O8 — Outro selo usa Ver fechamento como referência visual e exige quatro atalhos. Consome a mesma função de renderização pelas sentinelas já previstas. app/escala/tests/test_o122_etapa1_barra_em_tipos.py:137-158; app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:84-86.
- O9 — Outros selos citam Tela anterior, mas referem-se ao Retrato, cujo atalho continua. app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:201-209,347; app/folha/tests/test_volta_do_fechamento.py:150,266,279; app/folha/tests/test_retrato_folha_smoke_chromium.py:377-402.
- O10 — O copiloto ainda indica Exportar, como registrado no aval. A busca geral procura objetos, e o teclado do menu usa ESC para fechar. app/api/views_mensageria.py:62-67; app/core/busca.py:204-213; app/templates/base.html:393-395. Outras referências em scripts ou atalhos de teclado: [nao verificado].
- O11 — As permissões de ver e editar são independentes e podem ser concedidas separadamente. Supervisão padrão não tem nenhuma delas. DP e TI padrão têm ambas. app/core/views_quadro.py:25-48; app/colaboradores/mixins.py:376-405.
- O12 — O número da linha do BACKLOG mudou de 3066 para 3101. `tem_acao` está na linha 334 da cópia, contra 348 de x_5, e sua implementação também difere. As referências explícitas do aval a base, Rubricas, Integrações e manual conferem. app/docs/BACKLOG.md:3101; app/colaboradores/mixins.py:334; app/templates/base.html:256; app/templates/folha/rubricas_quadro.html:4,11; app/templates/folha/integracoes_lista.html:4; app/templates/core/manual.html:186.

**QUEM PERDE O CAMINHO**

- Os dois itens atuais do menu aparecem para staff, mas suas telas exigem `ver_folha`. Supervisão padrão perde links sem acesso efetivo. app/templates/base.html:121,150,255-256; app/folha/views.py:580; app/folha/views_gestao.py:33.
- Quem vê e edita mantém Rubricas, Integrações por Rubricas, Histórico e Gerar TXT com empresa selecionada. Perde os atalhos para as telas antigas. app/folha/views_gestao.py:260-293; app/templates/folha/rubricas_quadro.html:11.
- Quem só vê mantém Histórico e Rescisão. Perde a prévia e os PDFs expressamente dispensados pelo aval. Já não podia abrir Rubricas ou Exportar. app/folha/views.py:38,122,414,538-552; app/folha/views_gestao.py:260-292.
- Quem só edita pode abrir Rubricas e Exportar pelo endereço, mas já não entra pelo menu antigo nem por Mais, cujas telas exigem `ver_folha`. app/folha/views.py:38,122,580; app/folha/views_gestao.py:33,298.
- Voltar de Integrações e Histórico abre para todos os perfis admitidos nessas telas. A exceção é Rubricas para quem só edita, conforme D1. app/folha/views.py:38,595,654; app/folha/views_gestao.py:33.

**NAO VERIFICADO**

- Existência de contas reais com permissões isoladas, zero cliques informado, desempenho, hash efetivo da base b7f40bb14 e situação dos comboios. [nao verificado]

**6. O QUE SEGURA O POUSO** [nao verificado]

- Resolver D1 sem ampliar permissões. app/docs/LEIS-UI.md:39-41.
- Respeitar teto e escopo literal do aval. CLAUDE.md:32-33.
- RED pelo motivo correto, defeitos plantados e volta intermediária verde. CLAUDE.md:22,150-154. [nao verificado]
- Verificador, suite inteira certificada e bateria verde. .claude/skills/cura-e-selos/SKILL.md:38-54; .claude/skills/suite-e-pistas/SKILL.md:18-23.
- Opus final com APROVA-DIFF do diff que pousa. CLAUDE.md:163-178.
- Caso de origem, foto e AVISO com frase de volta, conforme x_1. Execução [nao verificado].
- Pouso na vez autorizada, com deploy no mesmo ato. .claude/skills/raias-e-pouso/SKILL.md:44-49.
- D2 segura o push enquanto faltar o smoke exigido. app/docs/LEIS.md:101.

## 29/12 17:00 · sessao 3b45f62cb88c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: [nao verificado] | proximo: concluir leitura da cópia | onde: app/core/media_protegida.py:1

A verificação solicitada permanece pendente. [nao verificado]

## 29/12 17:00 · sessao 40cf1f6d39d6 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 0c9df6f19c15584b492736558879b95df8760c85 | proximo: suite inteira verde, bateria de selos e leitura final opus/APROVA-DIFF | onde: app/ponto/services/gestao_he.py:446

### 1. A lista

- Mesmos itens, minutos, ordem e repetições nos retratos produzidos pelo lavrador. A espiga considera inclusive dias decididos. O desempate usa o nome do retrato e a ordenação é estável. `gestao_he.py:234-247,455-463`
- Dia decidido sai. Dia revogado volta. Exatamente no limite fica fora. Limite zero ou vazio no cadastro admite minutos positivos. `gestao_he.py:92-107`; `resolver.py:85`; `ponto/portas/he.py:322`
- Minuto nulo é tratado como zero no julgamento. Linha sem dias não entrega itens. `gestao_he.py:237-243,461-463`
- Nome vazio conserva a ordenação. Chave de nome ausente provoca erro nos dois caminhos. Datas ausentes ou inválidas também provocam erro nos dois quando há linhas. O produtor fornece nome, dias, minutos inteiros e datas ISO. `gestao_he.py:247,283-284,452-457`; `he_pendente_lavrado.py:105-117,182`
- **Fila 1.** Pessoa sem cadastro conserva seus itens no leitor, mas a Resolver pode levantar `KeyError` ao montar o caso. Defeito anterior à fatia. Existência desse retrato em produção [nao verificado]. `resolver.py:88-92`; `test_resolver_he_leitura_lista.py:108-113`

### 2. Uma conta só

As três expressões são equivalentes às anteriores do x_1. O enriquecimento usa `_dias_julgados`, `_maior_espiga` inclusive na recomposição filtrada, e `_ordem_espiga`. A extração final é compartilhada. Não encontrei duplicação dessas três expressões. `gestao_he.py:234-247,317,339,385,392,456-463`

### 3. Quem chama

Censo das chamadas de produto:

- `casos_de_he` — quatro chamadas. Lista viva, pessoa individual, catálogo auxiliar da gaveta e lista lavrada. `resolver.py:162,309,311`; `resolver_lavrado.py:52`
- `itens_sem_decisao` — três chamadas. Resolver, ciência em lote e autorização por período. `resolver.py:84`; `ponto/views.py:600,671`
- A Resolver consome somente pessoa, data e minutos do leitor. Busca por CPF e atos continuam no enriquecimento completo. `resolver.py:84-92`; `gestao_he.py:446-460`
- A gaveta individual, seus calendários, a Gestão de HE e o PDF conservam a montagem completa. O catálogo auxiliar da gaveta usa a leitura curta geral. `resolver.py:309-311`; `resolver_he.py:30-36`; `ponto/views.py:817,966`

### 4. Frescor

Cada leitura consulta novamente o retrato e as decisões vigentes, sem cache novo. A lista lavrada também recompõe a HE viva a cada pedido. Decisão confirmada ou revogada aparece no clique seguinte. `he_pendente_lavrado.py:313-319`; `gestao_he.py:441-453`; `ponto/models.py:1320-1324`; `resolver_lavrado.py:48-56,128`

### 5. A foto

A leitura curta cria novas linhas e novos dicionários de dias, além de ordenar uma lista nova. Não altera a fotografia recebida nem a gravada. `gestao_he.py:237-239,444,454-463`

### 6. A tabela pronta

O comando chama `lavrar_lista_resolver`, que passa por `fonte_lista_resolver`, `montar_casos` e `casos_de_he` sem pessoa. Conservados os casos, conservam-se os campos publicados e as chaves. `reconstruir_lista_resolver.py:73`; `lista_resolver_lavrada.py:138-181,248-270,456-472`; `resolver.py:162` [nao verificado]

A execução da reconstrução com gravação após este diff [nao verificado].

### 7. Ganho

- Saem cadastro duplicado, agregação de decisões, soma e cobertura de `DiaPago`, consulta de fechamento, tira, calendário, rótulos e totais. Ficam a consulta da fotografia e a das decisões vigentes. O selo exige exatamente duas consultas no leitor. `gestao_he.py:285-294,330-352,441-463`; `dia_pago.py:869-897`; `test_resolver_he_leitura_lista.py:55-65`
- Com a cura do item (1), o leitor ainda consumia 0,433 s na troca e 0,426 s após decidir. Permanecem os objetos, as respostas, a tabela, a conta da Central e os avisos. Estes últimos consumiam 0,348 s após decidir. `x_5_medida.txt:7,12`
- O tempo efetivamente economizado pelo item (3) em produção [nao verificado].

### 8. Testes [nao verificado]

Os dez defeitos relatados têm testemunhas pertinentes no código.

- D1 e D2 — consultas excedentes e montagem de calendário. `test_resolver_he_leitura_lista.py:34-65`
- D3 e D4 — estado antigo da foto e decisão revogada. `test_resolver_he_leitura_lista.py:67-89`
- D5 a D8 — igualdade no limite, espiga de dia decidido, desempate e repetição. `test_resolver_he_leitura_lista.py:91-113`
- D9 — perda da busca por CPF. D10 — perda do contrato da leitura individual. `test_resolver_he_leitura_lista.py:115-131`; `test_selo_gestao_he_leitura_individual.py:106-122,191-204`

O x_4 registra as falhas esperadas. A asserção exata que caiu em cada execução [nao verificado].

**Fila 2.** Faltam testes diretos da leitura curta com limite zero ou vazio, minuto nulo, linha sem dias, nome vazio ou ausente, datas ausentes ou inválidas, e reutilização do mesmo objeto em memória. `test_resolver_he_leitura_lista.py:34-131` [nao verificado]

O x_6 registra 5.688 comparações e zero diferenças. As listas viva e de tabela exercitam a leitura curta pelos caminhos dos itens 3 e 6. Os argumentos das 12 chamadas diretas de `itens_todos` [nao verificado]. `x_6_igualdade.txt:21-25`; `resolver.py:85,162`; `resolver_lavrado.py:52`

### 9. Dinheiro

Não encontrei mudança de minuto, dia, estado ou universo entregue aos atos. Ciência mantém os dois donos. Autorização por período mantém somente os dias acima do limite. `ponto/views.py:600-623,671-679,751-765`; `gestao_he.py:461-463`

### 10. Sobras

- As três funções novas têm chamadores. Nenhum import órfão introduzido pela fatia. `gestao_he.py:234-247,317,339,385,392,447-458`
- **Fila 3.** A descrição declara os juízes compartilhados, mas falta documentar `leitura_curta` e mencionar a Resolver entre os consumidores de `so_acima=True`. `gestao_he.py:410-438`

**Teto:** 50 linhas de produto, contando adições e remoções, e 131 de teste, conforme x_1. Identidade Git da cópia [nao verificado]. [nao verificado]

**Pouso:** x_9 registra seis falhas na suite inteira e 56 testes verdes na repetição dos arquivos afetados. Ainda falta a suite integral verde na árvore de pouso, a bateria de selos e a leitura final. `x_9_suite.txt:1-9` [nao verificado]

## 29/12 16:59 · sessao 61ac59e25314 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit e0f10147262e109a0791dbf2003850a1500e9c04 | proximo: junção | onde: app/templates/core/config/contas_setores.html:66

**1. Bloqueio anterior fechado.**

- Contas registra o clique mesmo durante o intervalo, sem depender de `configurarQuadro`. Após a recarga do servidor, a página aberta conserva o caminho da gaveta. `app/templates/core/config/contas_setores.html:66,69,188,200`.
- A abertura usa a rota da conta, entrega o foco ao controle escolhido e, ao fechar, devolve-o ao botão da lista. `app/core/urls.py:47`, `app/templates/core/config/contas_setores.html:140,222-234`.
- O filtro preserva conta e comparação. O endereço é atualizado por `replaceState`, sem criar uma entrada adicional no histórico. Uma nova abertura pelo endereço restaura a gaveta. `app/templates/core/config/contas_setores.html:91-111`, `app/core/views_contas_setores.py:444-454`.

**2. Setores e Atividades preservados.**

- Setores mantém o aviso durante o intervalo e recupera o quadro após a recarga e nova abertura. Atividades continua sem o estático e sem os eventos da gaveta. `app/templates/core/config/contas_setores.html:42-69`.

**3. Teste de navegador válido para o bloqueio.** [nao verificado]

- O primeiro GET é renderizado com a ausência simulada da rota do quadro e do estático. O `ExitStack` encerra a simulação antes de entregar o HTML ao navegador. O clique posterior já encontra o servidor restaurado. `app/core/tests/test_contas_setores_sombra.py:268-280`, `app/core/tests/test_smoke_contas_setores.py:131-140`, `app/core/tests/navegador_com_portas.py:164-170`.
- A guarda antiga impediria o registro do clique e faria expirar a espera pelos blocos da gaveta. A prova fornecida registra a queda de q4 nos dois testes R8. `app/core/tests/test_smoke_contas_setores.py:21-26,105-106`, `x_3_provas.txt:3`. Mensagem efetiva da falha [nao verificado].

**4. Aval respeitado.** As duas linhas de produto correspondem ao autorizado. As conferências anteriores permanecem no teste reorganizado e no percurso R9/U9. `app/templates/core/config/contas_setores.html:66,69`, `app/core/tests/test_contas_setores_sombra.py:282-292`, `app/core/tests/test_smoke_contas_setores.py:116-170`. Comparação independente do commit [nao verificado].

**Fila 1 — dono: verificação.** Permanece a confirmação das trocas parciais com o servidor velho efetivo, incluindo filtro e retorno pelo navegador durante a transição. `app/core/views_contas_setores.py:422-448`. Comportamento real nessa janela [nao verificado].

## 29/12 16:57 · sessao 898779ade9c1 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 0 | proximo: leitura defensiva da copia | onde: app/core/media_protegida.py:54 [nao verificado]

A suíte informada passou com 23.368 testes. [nao verificado] [nao verificado]

Os anexos descrevem a preservação das selfies próprias, da foto cadastral e do acesso por titular nas demais portas, cuja revisão pertence à fatia 2. [nao verificado]

A migration 0084 merece revisão pelo impacto operacional durante a criação dos índices. `app/ponto/migrations/0084_indice_das_selfies.py:7`

A comprovação definitiva dos oito pontos depende da leitura da cópia. [nao verificado]

## 29/12 16:04 · sessao 78114ecc9db8 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar suíte e mutantes | onde: app/core/views_gestao_campo.py:79

### Entrega

Meu dia passa à `fila` exclusivamente os chamados da equipe, excluindo os do próprio supervisor. A data vem diretamente da Resolver. A tela Pessoa mantém seus leitores. `app/core/views_gestao_campo.py:79,101,174,220`

### Teto conferido

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `views_gestao_campo.py` | 2 | 6 | −4 |
| `test_gestao_campo.py` | 30 | 15 | +15 |

Dentro do teto pelo `git diff --numstat`. `git diff --check` sem apontamentos.

### Asserções trocadas

| Antes | Depois | Onde |
|---|---|---|
| Universo incluía pedidos próprios visíveis. | Universo contém somente chamados da equipe. | `app/core/tests/test_gestao_campo.py:558` |
| Excluía internos próprios. | Exclui todos os chamados próprios. | `app/core/tests/test_gestao_campo.py:557` |
| Casos pertenciam ao titular. | Casos pertencem à equipe. | `app/core/tests/test_gestao_campo.py:560` |
| Mudança de data própria visível alterava a página. | Página inteira permanece idêntica, inclusive ao cruzar folha paga, na viva e na lavrada. | `app/core/tests/test_gestao_campo.py:576-590` |

Dono, motivo, hora da resposta, sigilo e contadores continuam conferidos com chamados da equipe. `app/core/tests/test_gestao_campo.py:559-574`

### Defeitos a plantar

**R1. Reintroduzir os chamados próprios.**

Substituir a linha 79 por:

```python
titular = next((p for p in pessoas.values() if p.usuario_id == user.pk), None)
proprios = chamados_do_colab(titular) if titular else ChamadoColaborador.objects.none()
universo = ChamadoColaborador.objects.filter(colaborador_id__in=pessoas).exclude(colaborador__usuario=user) | proprios
```

RED esperado em `test_Meu_dia_R5_R6_R12_R13_R16_R17_sigilo`, linha 557.

**R2. Restaurar o comportamento anterior completo.**

Aplicar R1 e recolocar, após a montagem de `chamados`:

```python
ids_proprios = {ch.pk for ch in chamados.values() if titular and ch.colaborador_id == titular.pk}
datas = dias_do_fato([ch for ch in visiveis if ch.pk in ids_proprios], ids_visiveis={ch.pk for ch in visiveis}) if ids_proprios and (visiveis := list(proprios.select_related('celula'))) else {}
```

Restaurar também:

```python
dia = (datas.get(ch.pk) or (c['abertura'] if motivo == resolver.MOTIVO_PEDIDO else None)) if ch.pk in ids_proprios else c['dia_do_fato'] or c['dia']
```

RED esperado em `test_Meu_dia_sigilo_data_interna_folha_paga`, linha 590.

**R3. Retirar o `exclude`.**

```python
universo = ChamadoColaborador.objects.filter(colaborador_id__in=pessoas)
```

RED esperado em `test_Meu_dia_R5_R6_R12_R13_R16_R17_sigilo`, linhas 557-558.

### Pendência de certificação

A fotografia foi adaptada para medir chamados reais da equipe, mantendo os limites de consultas das linhas 625, 632, 633, 665 e 669 de `app/core/tests/test_gestao_campo.py`.

Suíte, contagem efetiva de consultas e morte dos três mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 29/12 16:02 · sessao 8bd1a8de8ef8 · O280 · leitura · origem=Code

RESUMO: achado | casos 1 | fora 15 | sem resposta 1 | linhas 50 [nao verificado] | proximo: escrever caso 25 | onde: app/ponto/tests/test_o280_bateria_da_lei.py:4350

**Referências abreviadas:** B = `app/ponto/tests/test_o280_bateria_da_lei.py`, M = `app/ponto/motor_calculo_v2.py`, LEIS e CORTES = respectivos arquivos em `app/docs/`.

### Regra por regra

**5 — FORA. 0 linhas.**

- Já cobra 369 minutos trabalhados e noturnos, com base de HE de 360, na escala 23h–05h com batidas 22h52–05h01. `app/ponto/tests/test_entrada_antes_do_marco.py:41-65`.
- Lei L-097, emendada em 28/12. `LEIS.md:117`.
- Hoje sim, pela leitura do motor. `M:2055-2066`.

**25 — CASO NOVO. 50 linhas estimadas [nao verificado].**

- O teste existente cruza as 05h dentro do trecho extraordinário. Falta a HE inteiramente depois das 05h. `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:52-74`.
- Lei L-035 e L-036, prorrogação e duração da hora noturna conforme CCT. `LEIS.md:85-86`.
- Cadastro N12, 12x36, 19h–07h, pausa 01h–02h, ativo desde 01/08/2026. CCT vigente concedendo prorrogação e hora noturna de 60 minutos. Janela de HE desligada. `B:1171-1174,1257-1268,2591-2593`.
- Batidas propostas: 02/09/2026 E19h, 03/09 S01h, E02h, S08h. Confirmar dia previsto com `dia_de`. `B:1271-1277`.
- Resposta pela lei: trabalho 780 − 60 = **720 minutos**. Previsto 660. HE50 = 720 − 660 = **60**. Noturno = 600 − 60 = **540**. HE50 noturna das 07h às 08h = **60 minutos**. `LEIS.md:85-86`.
- Onde: `V3Familia4Test`, reaproveitando `test_v3_F4b_a_prorrogacao_vem_do_CADASTRO_e_NAO_de_default` e `_BaseBateria.rodar`. Para o cadastro real da CCT, reaproveitar `app/ponto/tests/test_prorrogacao_pos5h_por_cadastro.py:195-210`. `B:1279-1287,4350-4438`.
- Portas: `julgar_o_dia` → `get_motor` → `calcular_mes`, e `rubricas_por_dia` para o calculador novo, conforme a montagem de `B:129-161,3170-3181`.
- Hoje **não**. O recorte isolado 07h–08h perde a informação de que houve trabalho antes das 05h. Ambos usam a mesma função. `M:107-116,473-480`, `app/ponto/calculador/regras.py:957-968`.
- Pino exige 60 minutos de HE50 noturna. Gêmeo deve medir o zero indicado pela leitura atual. Medição executada [nao verificado]. `B:50-65`.

**32 — FORA. 0 linhas.**

- Já cobra o teto de pontualidade de 10 minutos pela conta 540 − 60 − 470, nas três portas do cálculo. `app/ponto/tests/test_teto_pausa_batida.py:153-217`.
- Lei do corte de 22/12. `CORTES.md:1164-1169`.
- Hoje sim, pela leitura. `M:1164-1218,1395-1433`.

**37 — FORA. 0 linhas.**

- Já cobra falta zero, ausência do evento 8792 e vigência do abono. `app/folha/tests/test_falta_coberta_por_abono.py:71-89,135-147`.
- Lei do corte de 28/12. `LEIS.md:839`.
- Hoje sim. `app/folha/export.py:134-161`.

**41 — FORA. 0 linhas.**

- Já cobra 30 − 30 = 0 minutos de atraso na folha e no cartão, inclusive a separação dos dias. `app/ponto/tests/test_credito_no_proprio_dia.py:76-92`.
- Lastro L-093 e cobertura parcial. `LEIS.md:113`, `CORTES.md:736`. Corte original de 17/09 [nao verificado].
- Hoje o dia pago aplica o abatimento. O calculador novo pode sobrescrevê-lo [nao verificado]. `app/ponto/services/dia_pago.py:280-287,341-350`.

**44 — FORA. 0 linhas.**

- Já cobra 240 minutos na folga-feriado liberada e zero diante da recusa vigente. `app/ponto/tests/test_feriado_l097_c11.py:117-119,166-215`.
- Lei L-097. `LEIS.md:117`.
- Hoje sim. `M:1729-1748`.

**50 — FORA. 0 linhas.**

- Já cobra uma semana de DSR perdida por falta vigente e zero quando prevalece o atestado. `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:41-74`.
- Lei L-085 e L-088. `LEIS.md:119,122`.
- Hoje sim, pelo cálculo semanal do motor. `M:3061-3070,3119-3120`.

**51 — SEM RESPOSTA na parte restante. 0 linhas.**

- A fórmula já tem teste. Três horas extras ÷ três dias trabalhados × quatro repousos = 240 minutos de reflexo. `app/ponto/tests/test_dsr_reflexo_sumula172.py:51-72`.
- Falta provar especificamente a exclusão da dobra. A L-085 define a pertença semanal e a L-086 define a dobra. `LEIS.md:119-120`.
- Falta localizar a norma escrita que determina a exclusão na base do reflexo [nao verificado].
- Hoje o motor faz essa exclusão. Isso apenas registra o comportamento atual. `M:3096-3105,3974-3978`.

**52 — FORA. 0 linhas.**

- Já cobra 41h trabalhadas − 1h de HE paga − 44h previstas = −240 minutos. Também há teste de semana proporcional. `app/ponto/tests/test_banco_horas_art59.py:61-85`, `app/ponto/tests/test_banco_horas_pergunta_ao_vinculo.py:38-60`.
- Art. 59 §2 indicado no mapa. Formulação específica nos três documentos exigidos [nao verificado].
- Hoje sim. `M:3910-3942`.

**53 — FORA. 0 linhas.**

- Já exige zero eventos para isento com fechamento contendo horas extras e atraso. `app/folha/tests/test_isento_cargo_export.py:58-68`.
- Art. 62 indicado no mapa. Mandato de isenção em `CORTES.md:766`. Regra específica do TXT no corte vigente [nao verificado].
- Hoje sim. `app/folha/export.py:484-490`.

**54 — FORA. 0 linhas.**

- Já cobra 30 + 90 = 120 minutos no evento 8069. `app/folha/tests/test_export_8069_antecipada.py:22-27`.
- A ausência de duplicação das extras noturnas também está coberta. `app/folha/tests/test_export_59a.py:13-38`.
- Lei L-093, L-095 e corte da antecipada. `LEIS.md:113,115`, `CORTES.md:623`.
- Hoje sim. `app/folha/export.py:470,491-520`.

**55 — FORA. 0 linhas.**

- Já exige retenção por férias com batida e zero linhas no TXT pela classificação real. `app/folha/tests/test_ferias_com_batida.py:79-105`, `app/folha/tests/test_inventario_competencia.py:593-616`, `app/folha/tests/_celulas.py:44-73`.
- Lastro geral L-095. `LEIS.md:115`. Corte específico de férias com batida [nao verificado].
- Hoje sim. `app/folha/export.py:1069-1080`.

**56 — FORA. 0 linhas.**

- Já exige zero retenções para desligado com três dias pendentes, preservando os três como informação. `app/folha/tests/test_lei_desligado_nao_trava.py:67-104`.
- Lei do desligado. `CORTES.md:795`.
- Hoje sim. `app/folha/export.py:1453-1470`.

**57 — FORA. 0 linhas.**

- Já cobra 90 minutos de HE50 no evento 0150 da rescisão. Outro caso exige evento 8792 de um dia na rescisão e dois dias no mensal. `app/folha/tests/test_rescisao_txt.py:115-133,240-254`.
- Lei L-095 e corte da rescisão. `LEIS.md:115`, `CORTES.md:2753`.
- Hoje sim, pela porta `montar_rescisao_txt`. `app/folha/services/rescisao_txt.py:145-206`.

**59 — FORA. 0 linhas.**

- Já cobra 16 minutos diante do limite de 15, retenção individual e TXT das outras duas pessoas. `app/folha/tests/test_he_retem_so_o_colab.py:68-89,160-188`.
- Lei L-097 e emenda de 17/12. `LEIS.md:117,685`.
- Hoje sim. `app/folha/export.py:1194-1222`.

**60 — FORA. 0 linhas.**

- Já cobra 600 minutos normais + 210 de folga + 135 de folga-feriado = **945 minutos pagos**. `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:207-223`.
- Lei L-095. `LEIS.md:115`. Fórmula específica do corte O156 [nao verificado].
- Hoje sim para a versão motor. Integração com a nova versão [nao verificado]. `app/ponto/services/dia_pago.py:951-991`.

**63 — FORA, inclusive a parte de um minuto. 0 linhas.**

- Já cobra zero pares fechados, um aberto e uma saída órfã nos casos de zero e um minuto. `app/ponto/tests/test_o316_par_de_um_minuto_nao_e_par.py:61-80`.
- A própria bateria também cobra zero trabalho, atraso e HE no caso de um minuto. `B:4193-4220`.
- Corte O316 B13/B14 identificado no teste. Registro específico nos três documentos exigidos [nao verificado]. [nao verificado]
- Hoje sim, pela porta `parear_turnos`. `app/ponto/turnos.py:137-138,1488-1503`.

### Fecho da fatia

- **50 de 180 linhas**, com margem estimada de 130. Inclui cadastro, montagem, catálogo, pino e gêmeo da regra 25 [nao verificado].
- O caso 25 entra na própria bateria. O selo exige correspondência entre `MATRIZ`, `CASOS` e os testes exercidos. `B:1110-1138`. Limite fixo de tamanho do arquivo [nao verificado]. [nao verificado]
- Nenhum caso precisa ser adiado por orçamento. A parte restante da regra 51 aguarda resposta escrita.
- Aprovação dos testes, números efetivamente medidos e impacto financeiro em produção [nao verificado]. [nao verificado]

## 29/12 16:00 · sessao 1ae140faa5c2 · - · - · origem=Ronald (tmux)

- **50 — FORA.** Falta vigente derruba exatamente uma semana de DSR. `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57-65`. Lei L-088 e L-085, `app/docs/LEIS.md:119,122`.
- **51 — FORA quanto à fórmula.** Reflexo de 240 min explicitamente cobrado em `app/ponto/tests/test_dsr_reflexo_sumula172.py:51-72`. A exclusão da dobra permanece sem teste específico localizado e sem norma escrita localizada nos documentos exigidos [nao verificado].
- **52 — FORA.** Exclusão da HE paga e proporção semanal cobradas em `app/ponto/tests/test_banco_horas_art59.py:61-85` e `app/ponto/tests/test_banco_horas_pergunta_ao_vinculo.py:38-60`.
- **53 — FORA.** Zero eventos para isento com fechamento contendo horas extras e atraso. `app/folha/tests/test_isento_cargo_export.py:58-68`.
- **54 — FORA.** Soma do desconto em `app/folha/tests/test_export_8069_antecipada.py:22-27`. Exclusão das duplicatas de HE noturna em `app/folha/tests/test_export_59a.py:13-38`. Lei L-095 e corte da antecipada, `app/docs/LEIS.md:115`, `app/docs/CORTES.md:623`.
- **55 — FORA.** Retenção em férias com batida e zero linhas no TXT cobrados em `app/folha/tests/test_ferias_com_batida.py:79-105` e `app/folha/tests/_celulas.py:44-73`, pela chamada `app/folha/tests/test_inventario_competencia.py:593-616`.

Total proposto de novas linhas nestas seis regras: **0**. A exclusão da dobra da regra 51 depende da confirmação da norma escrita. [nao verificado]

## 29/12 16:00 · sessao bee997f1b630 · - · - · origem=Ronald (tmux)

- **5 FORA.** `app/ponto/tests/test_entrada_antes_do_marco.py:41-65` cobra 369 minutos trabalhados e noturnos, com base HE de 360, no turno 23h–05h com batidas 22h52–05h01. Lei `app/docs/LEIS.md:117`.
- **25 CASO, 30 linhas estimadas [nao verificado].** L-035 e L-036 autorizam a prorrogação e a hora de 60 minutos por cadastro (`app/docs/LEIS.md:85-86`). Reusar N12, ativo desde 01/08, CCT com ambos os parâmetros ligados, janela desligada. Dia 02/09/2026 E19h, dia 03/09 S01h, E02h, S08h. Trabalho 780−60=720, previsto 660, HE50=60, HE50 noturna=60, noturno=600−60=540. Cadastro `app/ponto/tests/test_o280_bateria_da_lei.py:1171-1174,1257-1268`. Hoje não, o recorte 07h–08h perde a prorrogação e resulta em zero pela leitura de `app/ponto/motor_calculo_v2.py:107-116,475-480`. Pino 60 e gêmeo zero, a medição executada fica [nao verificado]. Usar `_BaseBateria.rodar` e `V3Familia4Test` (`app/ponto/tests/test_o280_bateria_da_lei.py:1279-1287,4350-4390`), chamando também `rubricas_por_dia` pelo molde da linha 3170. O teste P5 existente cruza 05h, como mostra `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:52-74`.
- **32 FORA.** `app/ponto/tests/test_teto_pausa_batida.py:153-212,215-217` cobra nas três portas 540−60−470=10 minutos. Lei `app/docs/CORTES.md:1164-1169`.
- **37 FORA.** `app/folha/tests/test_falta_coberta_por_abono.py:71-89,135-147` cobra falta zero, ausência do evento 8792 e vigência do corte. Lei `app/docs/LEIS.md:839`, implementação `app/folha/export.py:134-161`.
- **41 FORA.** `app/ponto/tests/test_credito_no_proprio_dia.py:76-92` cobra 30−30=0 na folha e no cartão, inclusive limites entre dias. Lei `app/docs/LEIS.md:113` e `app/docs/CORTES.md:736`. O corte original de 17/09 não foi localizado nesses documentos [nao verificado]. A lavratura pode sobrescrever o atraso líquido (`app/ponto/services/dia_pago.py:280-287,341-350`).
- **44 FORA.** `app/ponto/tests/test_feriado_l097_c11.py:117-119,166-215` cobra folga-feriado com 240 minutos liberados ou zero diante de recusa. Lei `app/docs/LEIS.md:117`, decisão atual `app/ponto/motor_calculo_v2.py:1729-1748`.

Total desta parte: cinco fora, um caso, 30 linhas estimadas [nao verificado]. Aprovação dos testes [nao verificado]. [nao verificado]

_8472 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
