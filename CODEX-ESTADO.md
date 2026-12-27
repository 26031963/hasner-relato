# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 03:49** · publicado em **27/12/2026 03:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 03:49 · sessao 453e01f6e945 · GESTAO-DE-CAMPO-PAGINA-UNICA · leitura · origem=Code

RESUMO: mesma classe em B1, B3 e B4; dois bloqueios | proximo: volta 2/2, corrigir a fronteira da releitura | onde: app/templates/core/partials/_supervisores_script.html:212

**1. Mesma classe?**

- **B1 × B3 — Sim.** B1: “a releitura conserva o seletor antigo”. B3: “os postos passam a apresentar botões”, mas o script correspondente está ausente. Ambos decorrem da atualização parcial do estado da página. `x_1_laudo_1.md:5`, `x_2_laudo_2.md:5`, `app/templates/core/partials/_supervisores_script.html:212-219`.
- **B1 × B4 — Sim.** B1 deixa a praça desatualizada. B4 registra que o supervisor “permanece ausente do Histórico aberto”. São componentes dependentes do servidor que escapam da releitura. `x_2_laudo_2.md:9`, `app/templates/core/painel_campo.html:9-14`.
- Disparam os dois gatilhos do LAÇO, por arquivo e por classe. `CLAUDE.md:217-227`.

**2. Quanto afeta?**

- 745 contas ativas, 26 autorizadas a abrir a tela, zero dessas sem `ver_postos`. A quantidade de acessos efetivos e de contas sem `ver_cadastro` é [nao verificado]. `x_3_medida_contas.txt:3`, `app/core/views_painel_campo.py:121`.
- Impacto declarado no aval: 216 postos, zero colaboradores e zero minutos. Medição por competência, dinheiro errado já exportado e ocorrência efetiva de B3/B4 em produção: [nao verificado]. `x_4_aval_da_obra.txt:3`, `app/docs/BACKLOG.md:3057`.
- O aval expressamente determina que a pergunta (2) seja registrada sem barrar esta obra de produto. `x_4_aval_da_obra.txt:3`, `CLAUDE.md:213-214`.

**3. Veredito por achado**

- **B3 — Bloqueia.** O cadastro permite que outro administrador acrescente um grupo à conta staff pela rota de vínculo de setor. O grupo TI padrão reúne as três permissões necessárias. `app/core/urls.py:87`, `app/core/views_usuarios.py:191-206`, `app/colaboradores/mixins.py:315-325,365-375`.
- A ligação passa pela rota real de gravação. O GET posterior recalcula `abre_posto`, entrega os botões, mas a releitura substitui somente as regiões marcadas. A função chamada no clique continua ausente. `app/core/urls.py:55-56`, `app/core/views_painel_campo.py:121`, `app/templates/core/painel_campo.html:14`, `app/templates/core/partials/_supervisores_script.html:212-216,331`.
- A gaveta já possui sua própria autorização no servidor. A sequência tem produtor de produção; sua reprodução executada está [nao verificado]. A sonda de hoje demonstra frequência inicial zero para a condição específica do laudo, sem demonstrar impossibilidade futura. A dúvida bloqueia. `app/colaboradores/views.py:707-713`, `CLAUDE.md:167-171`, `app/docs/LEIS-UI.md:39-41`.

- **B4 — Bloqueia.** `gravar()` torna inerte somente `#quadros-supervisores`. A barra permanece acionável e chama diretamente `abrirDrawer()`. `app/templates/core/partials/_supervisores_script.html:5,165-195`, `app/templates/core/painel_campo.html:9-11`, `app/core/views_painel_campo.py:58-59`.
- O GET do Histórico pode acontecer antes do commit que cria `LigacaoConta`. Após o commit, os quadros são relidos e o Histórico permanece com o HTML anterior na gaveta. `app/core/views_supervisao_campo.py:249-260`, `app/colaboradores/services/estrutura.py:392-415`, `app/core/atos_de_gestao.py:599-633`.
- Fechar e reabrir pelo atalho dispara outro GET e apresenta a lista atualizada, incluindo a nova ligação para o dia correspondente. `app/templates/core/_drawer_generico.html:12-27,87-92`, `app/core/views_painel_campo.py:73-100`.
- A reversibilidade reduz a gravidade. O defeito pertence ao caminho obrigatório da fatia e tem produtor nas portas reais. A reprodução executada está [nao verificado]. Decide o PRINCÍPIO, `CLAUDE.md:166-174`, e o aval, `x_4_aval_da_obra.txt:11`.

**4. Conserto na origem e custo**

- **(i) Acrescentar regiões.** Hoje são seis regiões descobertas pelo DOM, com troca em cinco linhas. Acrescentar o script como região não garante sua execução; o Histórico é servido por outro GET e mora fora da página. Exigiria tratamento específico dos dois componentes. Três testes mínimos, B1, B3 e B4. Preserva boa parte dos filtros, mas continua expondo perdas de foco nas substituições. `app/templates/core/partials/_supervisores_script.html:212-230`, `app/templates/core/_drawer_generico.html:12-27`.
- **(ii) Trocar uma unidade inteira de conteúdo da Gestão de campo.** Manter os controladores carregados uma vez, inclusive o da gaveta, e restaurar o estado local após substituir o conteúdo vindo do servidor. Incluir a disponibilidade da barra na mesma fronteira de gravação/releitura. É a solução que fecha a classe.
  - A alteração alcança as 40 linhas de `reler()` e as referências/eventos da raiz. Foco, criação aberta, conta escolhida, filtros e praça válida precisam de restauração explícita. `app/templates/core/partials/_supervisores_script.html:5-9,64-86,201-240,291-361`.
  - Estimativa de 60–100 linhas modificadas [nao verificado]. Seis grupos de testes, especificados abaixo. [nao verificado]
- **(iii) Tornar a barra inerte durante a gravação e releitura.** Mudança pequena no trecho de 35 linhas de `gravar()`. Resolve a abertura concorrente de B4, mas B3 continua possível. Dois testes mínimos, bloqueio por clique/teclado e liberação após sucesso/erro. Preservar o aviso acessível e impedir a barra de limpar filtros durante a operação. `app/templates/core/partials/_supervisores_script.html:165-199,428-450`.

A cura da classe é **(ii), incorporando a proteção temporal de (iii)**. O Histórico conserva sua porta existente, com abertura após concluída a gravação; impedir também que uma lista já aberta atravesse uma gravação. Aplicam-se L-001 e L-123, `app/docs/LEIS.md:59,146`, e a proporcionalidade de `CLAUDE.md:179-184`.

**5. Decisão**

`DECIDIDO PELA LEI L-001: continuar, volta 2 de 2, com a cura da fronteira de releitura | contestavel`

Cabe no teto do aval. Novo bloqueio encerra a obra e devolve ao Ronald. `CLAUDE.md:277-281`, `x_4_aval_da_obra.txt:13`.

**6. Contrato da última volta**

ARQUIVOS previstos:

- `app/templates/core/painel_campo.html:7-20`, `app/templates/core/partials/_supervisores_quadros.html:17-85`, `app/templates/core/partials/_supervisores_script.html:165-240,291-450`.
- `app/core/views_painel_campo.py:48-60`, para integrar o atalho à proteção da tela. Preservar as restrições do aval sobre gaveta, permissões e rotas. `x_4_aval_da_obra.txt:14`.

**Dois REDs novos e quatro regressões a conferir/ampliar:**

1. B3: conceder e retirar permissões pela porta de cadastro entre duas leituras; verificar o clique efetivo na gaveta. `app/core/tests/test_painel_campo_postos.py:145`.
2. B4: tentar abrir Histórico antes do commit da ligação, depois concluir e abrir a lista atualizada. Apenas atrasar a resposta de um POST já gravado não reproduz o caso. `app/core/tests/test_smoke_supervisao_campo.py:470-481,756`.
3. Praça desaparecida e praça escolhida manualmente. `app/core/tests/test_smoke_supervisao_campo.py:626-682`.
4. Releitura pela gaveta, preservando criação aberta, foco, conta ainda livre e busca. `app/core/tests/test_smoke_supervisao_campo.py:810`, `app/templates/core/partials/_supervisores_script.html:213-230`.
5. Caso de origem nas duas larguras e cascas, incluindo filtros, marcações, Histórico e retorno. `app/core/tests/test_smoke_supervisao_campo.py:756-788`.
6. Respostas fora de ordem, erro e liberação dos controles após a última releitura. `app/core/tests/test_smoke_supervisao_campo.py:857-928`.

**Pergunta obrigatória ao verificador:** todo componente cujo conteúdo ou disponibilidade depende do servidor está coerente após cada porta de gravação e após a mudança pela gaveta? O que ficou fora da unidade substituída, por qual motivo e com qual garantia? `CLAUDE.md:24-25,222-227`, `app/templates/core/partials/_supervisores_script.html:165-240,419-425`.

Caso de origem executado nesta leitura, tempos comparativos e resultado dos novos REDs: [nao verificado].

## 27/12 03:48 · sessao d5f304cdaefb · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os seis testes e confirmar D5 por subcaso | onde: app/folha/tests/test_smoke_gestao_folha.py:1045

- **D1.** Escapei rótulo e cor na expressão regular. Continua cobrando a correspondência entre legenda e LED na barra inicial e OOB. Mutante: trocar a cor ou omitir um LED. `test_gestao_folha.py:868-876`.
- **D2.** Atualizei o texto esperado para `▸ PESSOA 10 sem posto sem escala`. Continua barrando responsável indevido. `_gestao_lista.html:27-39`, `test_gestao_folha.py:200`.
- **D3.** Corrigi a comparação da legenda em maiúsculas. Percorri a sequência restante e preservei as cobranças de geometria, navegação e conteúdo. Mutante: remover a legenda ou o PDF. `_retrato_legenda.html:27`, `test_smoke_gestao_folha.py:310-555`.
- **D4.** As cinco negativas agora verificam o botão e a chamada da prévia. Mutante: remover a guarda de `editar_folha` ou de empresa única. `gestao.html:87`, `views_gestao.py:133`, `test_gestao_txt.py:86-97`.
- **D5.** Identifiquei outro defeito da fixture. O evento `formdata` reescreve `contexto_volta`, provocando a recusa indevida do POST pelo servidor de teste. Isso explica como arquivo e HE ficam aguardando conteúdo que nunca chega, enquanto recusa aguarda navegação que não ocorre. Corrigi a comparação sem perder campos do formulário ou do recorte, desativei o service worker exclusivamente no HTML servido e substituí a espera periódica por eventos. Os 12 subcasos individuais do anexo permanecem [não verificado], pois faltam seus identificadores e pedidos. `gestao.html:58-93`, `_posicao_volta.html:99-101`, `test_smoke_gestao_folha.py:953-1056`. Mutantes: restaurar a comparação literal do envelope, perder um filtro ou permitir POST duplicado. [nao verificado]
- **D6.** Preservadas as cobranças anteriores, incluindo permissões, endereço, feedback, conteúdo do arquivo, unicidade do POST e ausência de pedidos indevidos, nos três arquivos indicados acima.
- **D7.** R8 cobra os quatro endereços nas duas páginas. O mutante `m_pagina_perde_o_recorte`, retirando o recorte de `fragmento_pagina`, passa a encontrar uma asserção específica para o campo perdido. `_gestao_lista.html:58-60`, `views_gestao.py:110`, `test_gestao_folha.py:609-626`.

**Conferência estática:** somente os três arquivos de teste alterados. Sintaxe Python e `git diff --check` passaram. Suíte, navegador e morte dos mutantes [não verificado], conforme o rito solicitado. [nao verificado]

## 27/12 03:48 · sessao fc7c606ce555 · CENTRAL-DE-ACAO-LISTA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: autorizar o miolo e medir a vazao do escritor | onde: app/ponto/services/gestao_he.py:428

**Conferência do aval.** O desenho respeita a célula soberana, o escritor único e o padrão O-PROJECOES. A fatia 2 da lista segue autorizada. A ampliação para a gaveta espera a resposta de Ronald. O aval atual permite em `ponto/` e `folha/` somente acrescentar avisos. Curas de leitura nesses caminhos exigem autorização própria. (x₁, itens 1, 2, 4; x₃, item 6; `CLAUDE.md:19-32`; `app/docs/PLANO-PADROES.md:11`; `app/docs/CORTES.md:2175`.)

## a) O que a gaveta mostra

A numeração dos atos abaixo segue a ordem dos 31 registros do x₅, seção 3.

**Comum aos casos**

| Pedaço | Fonte | Atos do x₅ que o alteram |
|---|---|---|
| Pessoa, posto, escala, período | `app/chamados/views_resolver.py:199-252` | 21–27 |
| Outros casos, motivos, dias, ordem, entregues e próxima pessoa | `app/chamados/services/resolver.py:123-210,258-262` | 1–31 e relógio |
| Previsto, batido, faltas, marcações cruas, retratadas e GPS | `app/chamados/services/resolver.py:218-256` | 1–4, 8–15, 19, 21–25 |
| Respostas, perguntas do dia e respectivas datas | `app/chamados/services/resolver.py:147-166,236-247` | 9–14 |

**Batida**

| Pedaço | Fonte | Atos |
|---|---|---|
| O que falta, inclusive intervalo ou dia inteiro | `_o_que_falta`, `app/chamados/services/resolver_caso.py:57-68` | 1–4, 8–15 |
| Fala, horário, plausibilidade, confirmar, corrigir, recusar | `_da_pergunta`, `app/chamados/services/resolver_caso.py:70-101` | 10–14 |
| Exceção, horário tentado, anuência e aprovação | `app/chamados/services/resolver_caso.py:261-268`; `app/chamados/views_resolver.py:256-271` | 1, 5, 6, 8 |

**GPS**

| Pedaço | Fonte | Atos |
|---|---|---|
| Hora, distância, localização ausente, mapa, coordenadas e raio | `_do_gps`, `app/chamados/services/resolver_caso.py:104-121`; `app/templates/chamados/partials/_resolver_pessoa.html:61-76` | 1, 2, 5, 8, 24 |
| Ocorrências, explicações, aceitar ou recusar | `app/chamados/services/resolver_caso.py:269-271`; `app/chamados/services/acoes_chamado.py:221,301` | 2, 6, 8; extras 32 e 34 |

**Escala**

| Pedaço | Fonte | Atos |
|---|---|---|
| Classe, evidência, proposta, âncora e destino | `_da_escala`, `app/chamados/services/resolver_caso.py:193-231`; `app/chamados/services/proposta_no_fio.py:36-94` | 1–4, 8, 21–25; extras 33 e 36 |
| Aceitar folga, corroborar, realocar, aplicar, recusar, trocar plantão | `app/chamados/services/resolver_caso.py:200-231`; `app/chamados/services/proposta_no_fio.py:124-177` | 3, 6, 21, 22; extras 33 e 36 |

**Ausência**

| Pedaço | Fonte | Atos |
|---|---|---|
| Tipo, dias cobertos, trabalho/folga, situação e documento | `_da_ausencia`, `app/chamados/services/resolver_caso.py:129-172` | 3, 4, 19–22, 25 e relógio |
| Aviso, horários parciais, aprovar/rejeitar | `app/chamados/services/resolver_caso.py:174-189` | 19, 20; extra 37 |

**Pedido**

| Pedaço | Fonte | Atos |
|---|---|---|
| Assunto, descrição, abertura e últimas cinco mensagens | `app/chamados/services/resolver.py:78-84`; `app/chamados/services/resolver_caso.py:243,276-293` | 5–8, 11; extra 32 |
| Responder, encerrar ou cobrar | `app/chamados/services/resolver_caso.py:124-127,276-293` | 6, 10–14; extra 32 |

**HE**

| Pedaço | Fonte | Atos |
|---|---|---|
| Minutos excedentes, pontas e previsto/batido | `app/chamados/services/resolver_he.py:56-75` | 1–4, 16–19, 21–25 |
| Calendário, competência, estados, autorização e ciência individual/coletiva | `app/chamados/services/resolver_he.py:20-89` | 16–18, 28–31, relógio; extra 35 |

**Outros**

| Pedaço | Fonte | Atos |
|---|---|---|
| Assunto, descrição, perguntas, conversa, resposta e cobrança | `app/chamados/services/resolver_caso.py:233-294` | 5–14; extra 32 |

**Atos adicionais encontrados.** A conta passa de 31 para pelo menos 37 grupos de atos, além do relógio.

- 32. Acrescentar mensagem ou nota sem mudar estado. `app/chamados/services/nota.py:75-113`.
- 33. Recusar proposta de escala. `app/escala/services/propositor.py:705-721`.
- 34. Tornar alerta GPS obsoleto diretamente. `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`.
- 35. Alterar o cadastro da empresa, incluindo limite de HE e início da competência. `app/colaboradores/models.py:82`; `app/colaboradores/services/estrutura.py:20`; `app/colaboradores/views.py:597-634`.
- 36. Corroborar, desfazer e atualizar a régua de confiança. `app/escala/regua_defesa.py:645-753`.
- 37. Alterar catálogo de tipos de ausência. `app/ponto/services/ausencia.py:2027-2053`.
- Anexar documento tem porta própria e entra explicitamente na prova do ato 19. `app/ponto/services/ausencia.py:1214-1237`.

**Limite do desenho.** O calendário de HE mostra dias decididos que já saíram da lista. O espelho mostra dias sem caso, rubricas, feriados, batidas e decisões. Uma linha por caso da lista não representa integralmente esses dias. (`app/chamados/services/resolver_he.py:44-54`; `app/colaboradores/services/calendario.py:943-985`.)

**Decisão técnica.** Montar os casos e seus dias pelo JSON da matriz. Completar os dias decididos de HE pela fonte viva e conservar a requisição do espelho, que já é independente. Evitar repetir uma competência inteira dentro de cada caso. (`app/templates/chamados/partials/_resolver_pessoa.html:154-158`; x₁, item 1.)

## b) O que não pode ser copiado

**Depende de quem olha**

- Acesso à Resolver, empresas, visualização de HE e autorização. `app/chamados/views_resolver.py:38-42,220-225`; `app/chamados/views.py:846-858`.
- Aprovação de exceção, documento e decisão de ausência, editar escala, troca, cobrança e restrição por departamento. `app/chamados/services/resolver_caso.py:157-229,263-291`.
- Espelho, retratação, justificar, materializar saída, encerrar silêncio, editar dia e cobrar. `app/colaboradores/views.py:2205-2259`.
- Guardar fatos e referências. Montar permissões, formulários, botões, CSRF e seleção do caso na requisição. Escopo individual por empresa ainda [nao verificado]. `app/chamados/views_resolver.py:199-252`; x₄, seção 7.

**Depende do relógio**

- Esperando há, silêncio e vencimento. Guardar abertura, resposta e `silenciado_ate`, calcular na leitura. `app/chamados/services/verbos.py:30-57`.
- Competência corrente, janela HE, vida da pergunta e turno encerrado. Guardar datas e prazos dos fatos, consultar os juízes com o relógio comum. `app/ponto/services/gestao_he.py:437-493`; `app/chamados/juizes.py:936-976`.
- Ausência indeterminada, proposta de escala e vencimento de sua recusa. Guardar datas originais, calcular extensão e janela na leitura. `app/chamados/services/resolver_caso.py:161-172`; `app/escala/services/propositor.py:382-416,693-702`.
- As mudanças temporais que alteram colunas de filtro também acionam o escritor pelo passo do relógio. (x₁, item 3.)

**Saúde e texto livre**

- Ausência guarda exclusivamente tipo, dias, situação e booleano de documento. CID, descrição médica, arquivo, URL, formato e horários parciais permanecem na origem. `app/ponto/models.py:773-785`; `app/chamados/services/resolver_caso.py:157-189`.
- Campo sorrateiro: `Chamado.descricao` recebe a descrição da ausência. `app/ponto/services/ausencia.py:964-999`.
- Outros campos perigosos: `assunto`, `titulo`, `resposta`, `frase`, `fala`, `pergunta`, `conversa`, `motivo_anuencia`, `evidencia`, `aviso`, `proposta.evidencia_texto`, `resposta_display` e rótulos de confirmação. `app/chamados/services/resolver_caso.py:77-98,206-279`; `app/chamados/services/resolver.py:152-166,236-247`.
- Também excluir `contexto_json` integral, formulários prontos e dados opacos de objetos. Gerar `contexto_visto` e `resposta_vista` na hora. `app/chamados/services/acoes_chamado.py:34-45`.
- Resposta por PK de `PerguntaDisputa` e data, respeitando destino ou pai pelo `chamado_que_lista`. Conversa por `FollowupChamado` ligado ao chamado. `app/chamados/services/fio.py:98-119`; `app/chamados/models.py:1887-1894`.
- Custo observado de `com_resposta`, em lote: 49 ms/2 consultas sem filtro, 1 ms/0 em HE, 57,3 ms/2 em Batida. Custo isolado dos textos do caso selecionado [nao verificado]. (x₂, vez 1.)

## c) Quanto custa refazer uma linha

Parcelas independentes da primeira execução do x₂. `PREPARO_GAVETA` excluído.

| Modo | Miolo observado do caso escolhido | Tempo | Consultas | Linhas SQL |
|---|---|---:|---:|---:|
| Sem filtro | Dia + caso | 0,2096 s | 18 | 2.015 |
| Batida | Dia + caso | 0,1897 s | 46 | 956 |
| HE | Dia + HE do caso | 0,1498 s | 8 | 1.515 |
| HE | Incluindo leitura do calendário inteiro | 0,2307 s | 36 | 1.552 |

São aproximações do custo individual. A HE depende dos minutos e pontas do retrato. Seu custo marginal reaproveitando a leitura do escritor, o custo de escrita e os casos com múltiplos dias estão [nao verificado]. (`app/chamados/services/resolver_he.py:20-75`; x₂.)

**O excesso da leitura atual**

| Parcela | Custo sem filtro / HE / Batida |
|---|---|
| Pendência geral HE | 0,078 / 0,087 / 0,069 s |
| Todos os casos da pessoa | 1,919 / 2,151 / 1,781 s |
| HE dentro dessa leitura | 1,102 / 1,527 / 0,991 s |

A HE enriquece 6 retratos com 6.557 dias e 895 cadastros, mesmo quando a pessoa não possui caso HE no filtro Batida. (x₂; `app/ponto/services/gestao_he.py:428-435`.)

**A virada de turno ainda não está demonstrada.** O x₂ registra 24.074 avisos em sete dias, mediana 3/min, p95 25/min, pico 193/min, 246 pendentes. Espera mediana 41,4 s, p95 112,5 s, p99 3.560 s, máximo 93.532 s.

- Pico de 193 avisos e 193 células entre 10 pessoas. Quantas linhas da matriz cada aviso invalida [nao verificado]. (x₂.)
- Com `k` linhas por aviso, o orçamento serial é `60 ÷ (193 × k)` = **0,311/k s por linha**. O consumidor atual tem prazo de 45 s, equivalente a **0,233/k s**, antes dos demais trabalhos. `app/chamados/reconciliador.py:1544,1654-1740`.
- Uma linha por aviso consome 36,6–44,5 s/min pelos custos acima. Duas consomem 73,2–89,1 s/min. Refazer a gaveta inteira por aviso consumiria pelo menos 350 s/min. (x₂.)
- Decisão técnica de reunir chaves afetadas pelo mesmo lote e compartilhar leituras equivalentes. Medir quantidade de linhas por aviso, escrita, confirmação e vazão conjunta na rajada de 193/min. (`app/chamados/reconciliador.py:1683-1737`; x₃.)

**Leituras a curar antes de ampliar o escritor**

| Leitura | Custo observado | Quem mais usa / caminho |
|---|---|---|
| `enriquecer`, filtrar pessoa antes, corrigir carga de cadastro | 0,942–1,447 s, 922 consultas | Gestão e atos HE; **ponto/**. `app/ponto/services/gestao_he.py:61,234-435`; `app/ponto/views.py:600,671,817,966` |
| Crédito das perguntas | 0,567–0,587 s | Central, navbar, Copiloto; chamados/. `app/chamados/services/raiox.py:65-176`; `app/core/context_processors.py:90`; `app/api/views_mensageria.py:408` |
| Histórico de marcações, compartilhar carga equivalente | 0,063–0,146 s | Calendário, PDF; **ponto/**. `app/ponto/turnos.py:3154-3247`; `app/colaboradores/services/calendario.py:455`; `app/relatorios/pdf_espelho.py:264` |
| Folha paga e vida das perguntas | 0,015–0,075 s | Resolver e demais leitores de competência; cura em chamados/, consulta folha/. `app/chamados/juizes.py:2676-2753` |

Tempos das parcelas pelo x₂. Ganho efetivo das curas [nao verificado]. Prioridade HE e créditos, preservando os juízes existentes.

## d) Carregar a próxima pessoa

A tela já conhece a próxima pessoa, nomeia o botão e avança automaticamente após resolver a atual. A requisição começa no momento da abertura. `app/templates/chamados/partials/_js_resolver.html:99-159,245-280,455-470`; `app/templates/core/_drawer_generico.html:13-45`.

Antecipar pode esconder os atuais 1,8–2,58 s durante a decisão. Cada abandono da próxima pessoa desperdiçaria uma abertura de 993–1.042 consultas, pela leitura atual. (x₂.)

Decisão técnica de antecipar somente após a matriz entrar em uso. Carregar uma pessoa adiante, conferir chave, filtros, versão e pendências ao avançar. Permissões, respostas e disponibilidade dos atos envelhecem e devem ser conferidas na leitura. Ganho real [nao verificado]. (`app/templates/chamados/partials/_js_resolver.html:245-280`; x₁, item 4.)

## e) Tempo esperado, tamanho e fatias

| Parcela em segundos | Sem filtro | HE | Batida |
|---|---:|---:|---:|
| Mediana atual das três execuções | 2,140 | 1,956 | 2,135 |
| Orçamento de consulta à matriz | 0,100 | 0,100 | 0,100 |
| Resposta viva, referência atual | 0,049 | 0,001 | 0,057 |
| Leitura do caso e permissões, referência atual | 0,099 | 0,0001 | 0,118 |
| Calendário HE complementar | — | 0,081 | — |
| Render + restante da view | 0,084 | 0,108 | 0,095 |
| Reserva adicional | 0,150 | 0,150 | 0,150 |
| **Tempo projetado [nao verificado]** | **0,482** | **0,440** | **0,520** |

Referência x₂, primeira execução e medianas. A projeção é um orçamento condicional. O p95 inferior a 1 s exige prova com 46 mil casos, incluindo textos vivos, permissões e escrita concorrente. O espelho HTMX tem tempo adicional [nao verificado]. (`app/templates/chamados/partials/_resolver_pessoa.html:154-158`; x₃, item 2.)

**Tamanho estimado [nao verificado].** Reservando 2 KiB de JSON e 0,5 KiB de colunas por linha, 46 mil casos ocupam aproximadamente 112 MiB lógicos. Com JSON entre 1 e 4 KiB, 67–202 MiB. Medir `pg_column_size`, índices, TOAST e maiores casos multidias. (x₃, volume de teste.) [nao verificado]

**Reconstrução.** Repetir isoladamente 0,19–0,23 s por linha projetaria 2h25–2h57 para 46 mil casos. Por isso a reconstrução e a comparação horária precisam compartilhar cargas em lote. Duração efetiva [nao verificado]. (x₂; x₁, item 3.)

**Encaixe após autorização.** Fatia 2 recebe o JSON pelo escritor único, fatia 3 prova os 37 grupos e o relógio, fatia 4 adota o leitor. Se a fatia 2 já tiver pousado, acrescentar o miolo como complemento posterior. Antecipação depois. Vale até duas voltas corretivas por fatia. (x₁, itens 1–3; x₃, QUEM E COMO.)

A fatia 4 exige 24 comparações horárias seguidas sem diferença, incluindo viradas da manhã e noite e o bloco de crons da manhã, conforme o tratamento de avisos pendentes determinado pelo x₁, item 3.

## f) Pergunta para Ronald

**Você autoriza acrescentar o miolo da gaveta à matriz, incluindo as curas de leitura necessárias para a fila aguentar, ou prefere terminar primeiro a lista pronta e deixar o miolo para depois?**

- **A. Autorizar agora.** Ganho projetado de aproximadamente 1,5–1,7 s por abertura, condicionado à prova de vazão e à cura de HE em `ponto/`. (x₂.)
- **B. Completar primeiro a lista.** Conserva a gaveta com medianas atuais de 1,96–2,14 s e posterga o custo da ampliação do escritor. (x₂; x₁, item 2.)

**Recomendo A**, com a medição da vazão antes de entregar o miolo à tela. A lista autorizada continua andando enquanto essa prova é feita. (x₁, itens 1–2.)

## 27/12 03:47 · sessao 9478cd899894 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_chromium.py:88

### Decisões entregues

- **D-1.** Manifest removido em `renderiza`, com a constante `SEM_SERVICE_WORKER` compartilhada pelas duas portas. Prova em `app/core/tests/test_smoke_chromium.py:257` e compartilhamento em `app/core/tests/navegador_com_portas.py:133`.
- **D-2.** Resposta local exclusiva para `/hora/`, obtida da própria view e injetada antes dos scripts. Prova em `app/core/tests/test_smoke_chromium.py:257-270`.
- **D-3.** Comparação das chaves com a resposta real de `core:hora`. Classificador preservado. `app/core/tests/test_smoke_chromium.py:273` e `app/core/tests/smoke_feriado_chromium.js:102`.
- **D-4.** Herança interrompida no formulário da troca. O htmx confirma essa semântica em `app/core/tests/vendor/htmx-1.9.10.min.js:1`. O formulário irmão tem o botão presente e nenhum campo com pedido próprio (`app/templates/ponto/partials/_troca_de_plantao.html:12-18`). Prova do console e do botão desabilitado em `app/ponto/tests/test_o10d_troca_no_navegador.py:92,164`.
- **D-5.** Espera pela gaveta substituída, marcada e desocupada. Prova em `app/core/tests/test_smoke_resolver_portas.py:907-913`.
- **D-6.** Espera pelo calendário que contém `f.diaEspelho`. Prova em `app/core/tests/test_smoke_resolver_portas.py:1045-1051`.
- **D-7.** Retenção e liberação pelas portas existentes, com avaliação explícita dos candidatos incorretos nas duas corridas. `app/core/tests/test_smoke_resolver_portas.py:92-109,908-912,1034-1050`.

### REDs esperados na BASE

| Regra | Motivo da queda prevista |
|---|---|
| D-1 | Manifest, registro do SW e relógio produzem erros na página de disco. `test_smoke_chromium.py:257` |
| D-2 | Controle adversarial previsto verde na BASE. A resposta indiscriminada elimina as recusas esperadas. `test_smoke_chromium.py:262` | [nao verificado]
| D-3 | O relógio de disco não devolve o objeto JSON com as chaves da porta. `test_smoke_chromium.py:273` |
| D-4 | A conferência herda o seletor de um botão ainda ausente. `test_o10d_troca_no_navegador.py:164` |
| D-5 | A condição antiga aceita a gaveta ocupada com a marca de reenvio. `test_smoke_resolver_portas.py:910-912` |
| D-6 | A condição antiga aceita a repetição do calendário de janeiro. `test_smoke_resolver_portas.py:1050` |

Resultados dos REDs e mutantes **[nao verificado]**.

### Defeitos a plantar

**Manifest — `app/core/tests/test_smoke_chromium.py:108`.**

Entregue:

```python
    html = re.sub(r'<link\b(?=[^>]*\srel\s*=\s*["\']manifest["\'])[^>]*>', '', html, flags=re.I)
```

Mutante: apagar essa linha. Deve derrubar `test_file_nao_pede_manifest_sw_nem_hora_por_http`.

**Service worker — `app/core/tests/test_smoke_chromium.py:60`.**

Entregue:

```python
SEM_SERVICE_WORKER = '<script>delete Navigator.prototype.serviceWorker;</script>'
```

Mutante:

```python
SEM_SERVICE_WORKER = ''
```

Mesmo RED de D-1.

**Relógio exclusivo — `app/core/tests/test_smoke_chromium.py:116`.**

Entregue:

```javascript
        if (url === '/hora/') return Promise.resolve(new Response({hora}, {{
```

Mutante:

```javascript
        if (true) return Promise.resolve(new Response({hora}, {{
```

Deve derrubar `test_file_preserva_fetch_recusado_e_erro_da_pagina`. Apagar o bloco condicional inteiro deve derrubar o RED de D-1.

**Contrato do relógio — `app/core/tests/test_smoke_chromium.py:111`.**

Entregue:

```python
    hora = json.dumps(hora_servidor(pedido).content.decode())
```

Mutante:

```python
    hora = json.dumps('{}')
```

Deve derrubar `test_file_relogio_tem_as_chaves_da_porta_real`.

**Herança htmx — `app/templates/ponto/partials/_troca_de_plantao.html:24`.**

Entregue:

```html
hx-disabled-elt="#troca-confirmar" hx-disinherit="hx-disabled-elt"
```

Mutante:

```html
hx-disabled-elt="#troca-confirmar"
```

Deve derrubar o console limpo. Em mutação independente, apagar `hx-disabled-elt="#troca-confirmar"` deve derrubar a prova do botão desabilitado (`app/ponto/tests/test_o10d_troca_no_navegador.py:92,164`).

**Gaveta — `app/core/tests/test_smoke_resolver_portas.py:907`.**

Entregue:

```javascript
          const releituraPronta = () => secao() !== antiga && um('[data-reenvio-incerto]') && !secao().hasAttribute('aria-busy');
```

Mutante:

```javascript
          const releituraPronta = () => um('[data-reenvio-incerto]');
```

Deve cair na asserção da gaveta antiga ocupada.

**Calendário — `app/core/tests/test_smoke_resolver_portas.py:1047`.**

Entregue:

```javascript
            return novo && novo !== calendario && novo.querySelector('#' + f.diaEspelho);
```

Mutante:

```javascript
            return novo && novo !== calendario;
```

Deve cair na asserção da repetição de janeiro.

### Quedas de x_2 fora da cura

As seis ocorrências abaixo apresentam divergência no formato do veredito do dublê CDP. A cópia já espera as quatro chaves mostradas no dado (`app/core/tests/test_smoke_feriado_encerramento.py:133-139`).

- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'pendente')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'quadro-tardio')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'erro-no-pipe')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'pendente')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'quadro-tardio')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'erro-no-pipe')`.

`test_troca_perde_resposta_com_outra_gaveta_aberta_e_pessoa_reabre` recebe a cura D-4, mas também simula uma desconexão HTTP deliberada. O motivo específico da queda em x_2 está **[nao verificado]** (`app/core/tests/test_smoke_resolver_portas.py:1083-1152`).

Os testes de página de x_2 examinados usam `renderiza`. Inclusive R8 e o smoke do feriado (`app/core/tests/test_smoke_veredito_encerra.py:260`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:559`). Quantidade efetivamente recuperada das 103 quedas **[nao verificado]**.

### Conferência da entrega

Alterações restritas aos cinco arquivos autorizados. AST dos quatro Python e `git diff --check` passaram. Suite, navegador, mutantes e sintaxe JavaScript **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_chromium.py:88 e app/templates/ponto/partials/_troca_de_plantao.html:24, testemunha=app/core/views.py:16 e app/core/tests/vendor/htmx-1.9.10.min.js:1, RED=test_smoke_chromium.py:257-279 e test_o10d_troca_no_navegador.py:151-164, quem-mais-le=66 arquivos de teste e navegador_com_portas.py:133, juizes novos=0, padrao=Single Source of Truth.

## 27/12 03:46 · sessao 1649fb739fc0 · - · - · origem=Ronald (tmux)

**c) Custo por linha.** X₂, primeira execução, somando exclusivamente etapas independentes que produzem o detalhe escolhido:

| Modo | Etapas | Tempo | Consultas | Linhas SQL |
|---|---|---:|---:|---:|
| Sem filtro | Dia + caso | 0,2096 s | 18 | 2.015 |
| HE | Dia + calendário + caso | 0,2307 s | 36 | 1.552 |
| Batida | Dia + caso | 0,1897 s | 46 | 956 |

O custo marginal real, incluindo escrita, eventual extensão a vários dias e exclusão dos textos e permissões, permanece [nao verificado]. `app/chamados/services/resolver.py:225-250`, `app/chamados/services/resolver_he.py:20-38,63-89`.

O pico de 193 avisos/min concede 0,233 s/aviso com o prazo de 45 s do consumidor existente. Para uma linha/aviso, os três custos consomem respectivamente 40,45, 44,53 e 36,61 s. Com duas linhas/aviso, todos excedem 45 s. Se o consumidor ocupar os 30 s registrados na grade, restam aproximadamente 0,078 s por aviso. Fanout, custo existente sob pico e escrita [nao verificado]. `app/chamados/reconciliador.py:1544,1654-1740`, `app/config/crons.py:446`, `app/config/crons_duracao.json:15`, X₂.

Curar primeiro HE, que enriquece a competência inteira antes de filtrar a pessoa, 0,942–1,447 s e 922 consultas. Compartilhar o recorte antecipado já utilizado no calendário. `app/ponto/services/gestao_he.py:61,234,428-435`, `app/chamados/services/resolver_he.py:29-32`. Essa cura toca `ponto/`, também beneficia os atos em lote `app/ponto/views.py:600,671,817,966`. Requer aval próprio conforme X₃(6).

Também examinar os créditos, 0,567–0,587 s, `app/chamados/services/raiox.py:65-176`, e a carga histórica, 0,063–0,146 s, `app/ponto/turnos.py:3131-3247`. O primeiro atende Central, navbar e Copiloto, o segundo calendário e PDF. `app/chamados/services/painel.py:230`, `app/core/context_processors.py:90`, `app/api/views_mensageria.py:408`, `app/colaboradores/services/calendario.py:455`, `app/relatorios/pdf_espelho.py:264`.

**e) Orçamento de abertura.** X₂ fornece medianas atuais de 2,1401 s, 1,9559 s e 2,1351 s. Com 100 ms reservados para leitura indexada, os custos observados de resposta, caso, calendário HE, próprio da view e render dão aproximadamente 0,332 s, 0,290 s e 0,370 s. Reserva adicional de 150 ms implica orçamento de 0,48 s, 0,44 s e 0,52 s. A matriz e o p95 de abertura continuam [nao verificado]. O espelho externo HTMX precisa de medida separada. `app/templates/chamados/partials/_resolver_pessoa.html:154-158`.

Orçamento de 2 KiB de JSON e 0,5 KiB de colunas por linha implica aproximadamente 112 MiB lógicos em 46 mil casos. Faixa de 1–4 KiB JSON implica 67–202 MiB. Medir tamanho real, TOAST e índices no sintético [nao verificado].

A HE apresenta dias decididos no calendário, embora não sejam casos pendentes da lista. Conservar leitura contextual desses dias, sem repetir calendários inteiros nas linhas pendentes. `app/chamados/services/resolver_he.py:44-54`, `app/ponto/services/gestao_he.py:355-371`, `app/chamados/services/resolver.py:68-76`.

Até duas voltas por fatia, após primeira verificação. X₃. Nenhum arquivo alterado.

## 27/12 03:46 · sessao c42ae17db399 · - · - · origem=Ronald (tmux)

A gaveta inteira foi mapeada e encaminhada ao responsável pela consolidação, com referências e os atos adicionais.

Achados estruturais:

- A HE permite abrir dias decididos que já saíram da lista. O calendário também depende da existência de pendências na competência. `app/chamados/services/resolver_he.py:20-54`
- O espelho semanal ou da competência é carregado em requisição própria. Seu custo não está discriminado no x_2. `app/templates/chamados/partials/_resolver_pessoa.html:154-162`
- A proposta de escala depende de uma janela móvel e da decisão de recusar. O código prevê somente uma dica para apresentação, com recálculo na decisão. `app/escala/services/propositor.py:382-416,693-721`
- Foram identificados atos adicionais relacionados a notas, proposta recusada, alertas GPS obsoletos, parâmetros de HE, régua de confiança e catálogo de ausência. `app/chamados/services/nota.py:75-113`, `app/escala/services/propositor.py:705`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`, `app/colaboradores/models.py:82`, `app/escala/regua_defesa.py:645`, `app/ponto/services/ausencia.py:2027`

Nenhum arquivo foi alterado.

## 27/12 03:46 · sessao 2a6b5b5f06ef · - · - · origem=Ronald (tmux)

**b) Restrições da matriz**

- Permissões avaliadas na leitura, incluindo acesso à Resolver, visualização e autorização de HE, aprovação de exceção, documentos e decisão de ausência, edição de escala, troca de plantão, cobrança e departamento. Referências: `app/chamados/views_resolver.py:38,220-227`, `app/chamados/views.py:846-858`, `app/chamados/services/resolver_caso.py:157-189,202-229,286-291`.
- Guardar datas de abertura, resposta, silêncio, fato, competência e limites de ausência. Calcular idade, vencimento e extensão de ausência indeterminada na leitura. `app/chamados/services/verbos.py:30-57`, `app/chamados/juizes.py:936-976`, `app/chamados/services/resolver_caso.py:161-172`.
- Ausência: somente tipo, dias, situação e presença de documento. A descrição do chamado pode conter a própria descrição médica da ausência. `app/ponto/services/ausencia.py:984-999`. Excluir URL, formato do arquivo, horários parciais e texto livre. `app/chamados/services/resolver_caso.py:157-189`.
- Outros campos que podem reproduzir texto livre: `resposta`, `assunto`, `titulo`, `descricao`, `motivo_anuencia`, `fala`, `conversa`, `pergunta`, `aviso`, `evidencia`, `proposta.evidencia_texto`, rótulos de ações e contexto integral. `app/chamados/services/resolver.py:152-166,236-247`, `app/chamados/services/resolver_caso.py:77-98,206-279`, `app/templates/chamados/partials/_resolver_pessoa.html:59-121`.
- Respostas por PK de `PerguntaDisputa`, data e referência do chamado de destino ou pai, lendo decisões vigentes em lote. Conversa por `FollowupChamado`. `app/chamados/services/fio.py:98-119`, `app/chamados/services/resolver.py:147-166`, `app/chamados/services/apresentacao_resposta.py:16-53`, `app/chamados/models.py:1887-1894`. A medida x₂ registra 49 ms/2 consultas sem filtro, 1 ms/0 HE, 57,3 ms/2 Batida. Custo isolado das referências [nao verificado].

**d) Antecipação**

A tela identifica a próxima pessoa, nomeia o botão e avança após decisão. O GET começa na abertura. `app/templates/chamados/partials/_js_resolver.html:99-159,245-280,455-470`, `app/templates/core/_drawer_generico.html:13-45`.

Antecipar o miolo pode ocultar a latência durante a decisão, mas uma abertura desperdiçada custa atualmente 993–1.042 consultas e aproximadamente 1,8–2,58 s (x₂). Recomendo antecipar somente após adoção da matriz, validando filtros, versão, permissões, pendências e resposta atual no avanço [nao verificado]. O espelho da competência ou semana já tem GET independente, cujo tempo está fora da medição fornecida. `app/templates/chamados/partials/_resolver_pessoa.html:155-158`.

## 27/12 03:44 · sessao 50d97fa1699b · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 0ecce68905fafb4e694ad0e89282e330cf77359e | proximo: volta 2 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B3 — A releitura pode criar um botão de posto que não funciona.** Abra a página com `gerir_usuarios`, sem `ver_postos`. Outro administrador vincula sua conta ao setor TI. Ligue um supervisor e aguarde a releitura. Os postos passam a apresentar botões, mas `abrirPainelPosto` continua indefinida, pois seu script não entrou na página inicial.
- Porta e causa: `app/core/views_usuarios.py:191-206`, `app/core/views_painel_campo.py:121`, `app/templates/core/painel_campo.html:14`, `app/templates/core/partials/_supervisores_script.html:212-216,331`.
- RED proposto: ampliar `app/core/tests/test_painel_campo_postos.py:145` com smoke da concessão de permissão entre abertura e releitura, exigindo que o botão abra a gaveta.

**B4 — O Histórico pode apresentar dados anteriores à gravação em curso.** Inicie uma ligação de conta, retenha o POST antes da confirmação e abra Histórico pela barra. Após receber a lista, deixe o POST concluir. O novo supervisor aparece no quadro, mas permanece ausente do Histórico aberto.
- A barra está fora de `raiz.inert`, e o Histórico fica fora das regiões substituídas. `app/templates/core/painel_campo.html:9-11`, `app/templates/core/partials/_supervisores_script.html:167,189-216`, `app/core/atos_de_gestao.py:599-633`.
- RED proposto: ampliar `app/core/tests/test_smoke_supervisao_campo.py:756` com essa ordem, exigindo a atualização da lista aberta ou a indisponibilidade temporária do atalho.

## FILA

- **F1 residual — GESTAO-DE-CAMPO-PAGINA-UNICA:** a releitura substitui o seletor de conta focado e perde o foco durante a criação. `app/templates/core/partials/_supervisores_script.html:214-230`.
- **F2 nova — Cadastro de usuários/RBAC:** o perfil legado `dp_rh` pode descrever uma conta staff sem nenhuma permissão efetiva. A divergência antecede esta obra e o aval preserva o juiz de elegibilidade existente. `app/colaboradores/mixins.py:169-172,315-325`, `app/api/login_helpers.py:88-98`.

## RESPOSTAS 1 A 10

**1. Curas anteriores.**
- B1 curado para a praça, inclusive escolha manual e desaparecimento. A classe de releitura incompleta permanece em B3 e B4. `app/templates/core/partials/_supervisores_script.html:212-219`.
- B2 curado perante `get_perfil`, com leitura em lote para contas livres e ligadas. `app/core/views_supervisao_campo.py:52-65,80-83,117-123`.
- F1 curado no Cancelar, com perda de foco residual em outra sequência. F2 curado para conta livre, ocupada e busca em curso. `app/templates/core/partials/_supervisores_script.html:222-230,318-323`.
- F3 curado com eliminação do atributo. F4 curado por prazo aplicado a cada requisição. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/templates/core/partials/_supervisores_script.html:157`.

**2. Regiões.** Voltam `barra`, `contas-livres`, `pessoas`, `supervisores`, `pracas` e `postos`. `app/templates/core/painel_campo.html:9`, `app/templates/core/partials/_supervisores_quadros.html:29,42,49,70,79`.
- Fora ficam os filtros locais, criação aberta, molde de praça, cabeçalhos e estrutura estática. Listas visíveis, contadores, destino e botões são reconstruídos por `desenhar`. O aviso é atualizado por `dizer`. `app/templates/core/partials/_supervisores_script.html:28-140,144-153,198,220-230`.
- O script condicional da gaveta e o Histórico aberto podem envelhecer, conforme B3 e B4.

**3. Perfil e permissão.** Para objetos recém-carregados, antes e depois, por leitura: superusuário `admin_ti`/0 consultas, um ou vários setores/perfil prioritário/1, cadastro ligado/perfil cadastral/2, staff sem setor/`dp_rh`/2, conta comum/`colaborador`/2. Anônimo/`colaborador`/0, sem teste direto deste último caso. `app/colaboradores/mixins.py:110-172`, `app/core/tests/test_supervisao_campo.py:296-362`.
- A ausência da relação continua tolerada pelo `getattr`. Outras exceções passam a propagar. Dependência comprovada do engolimento dessas exceções [nao verificado].
- Chamadores diretos incluem dashboard, transições e reabertura de chamados, vínculo e troca de escala, além dos leitores de visibilidade. `app/core/views.py:173,352`, `app/chamados/models.py:146`, `app/chamados/services/trilha_reabertura.py:40`, `app/colaboradores/views.py:492`, `app/escala/regua_defesa.py:311`, `app/core/views_ia.py:981`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/colaboradores/mixins.py:202,240`.

**4. Divergência de perfil.** Sim. Uma conta criada como Supervisão sem setor ativo aparece como `DP / RH (sem setor)`, pois o leitor legado aplica o fallback staff. As permissões efetivas dependem dos grupos e permissões individuais. `app/core/views_usuarios.py:44-59,295-299`, `app/colaboradores/mixins.py:169-172,315-325`. Divergência registrada na fila.

**5. Criação aberta.** Respostas ultrapassadas são descartadas, buscas anteriores invalidadas e contas ocupadas retiradas. Dois cliques durante a gravação encontram `gravando`; concorrência entre contas encontra as restrições de unicidade. `app/templates/core/partials/_supervisores_script.html:166-167,209-269`, `app/colaboradores/services/estrutura.py:403-428`, `app/colaboradores/models.py:684-690`. Permanece a perda de foco da fila.

**6. Prazo.** A tela avisa “Não dá para saber se gravou” e relê o servidor. Se já gravou, apresenta o estado atualizado, sem Desfazer. Se repetir sobre uma leitura ainda antiga, a porta recusa a mudança de dono ou de conta, ou reconhece a mesma ligação. `app/templates/core/partials/_supervisores_script.html:183-199`, `app/colaboradores/services/estrutura.py:234-238,403-428`, `app/core/views_supervisao_campo.py:207-222`. A marcação pode permanecer e passar a oferecer a operação inversa. `app/templates/core/partials/_supervisores_script.html:43,115-119,179`.

**7. Comparação com o laudo anterior.** Mudam as respostas 1, 2, 4, 7, 8, 9 e 10 quanto às curas, perfil compartilhado, propagação de exceções e novos testes. As respostas 3, 5 e 6 conservam sua implementação. B3 e B4 são achados da releitura integral. `app/colaboradores/mixins.py:145-172`, `app/templates/core/partials/_supervisores_script.html:157,212-230,323`, `app/core/tests/test_supervisao_campo.py:296-418`.

**8. Escritores e leitores.** Cadastro escreve grupos e flags; a porta de credenciais escreve `Colaborador.perfil` e `is_staff`. Perfil oficial, competências e Gestão de campo leem esses valores, enquanto RBAC lê permissões efetivas. `app/core/views_usuarios.py:82,204-206,295-299`, `app/core/credenciais.py:126-147`, `app/colaboradores/mixins.py:110-172,315-325`.
- Praça vem dos postos ativos; seleção, regiões, conta escolhida e busca são estados do navegador. A ligação continua escrita exclusivamente pela porta existente. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:212-269,337-361`, `app/colaboradores/services/estrutura.py:392-447`.

**9. Testes.** Os novos testes medem resultados concretos e crescimento de consultas. Faltam os adversariais B3/B4 e `get_perfil(AnonymousUser())`, pois o teste anônimo atual chama apenas `competencias_do_user`. `app/core/tests/test_supervisao_campo.py:333-354,383-418`.
- Não encontrei filha com `setUpTestData` ou `setUpClass` herdada de classe decorada. O mixin `Quadros` que prepara os dados não é decorado. `app/core/tests/test_supervisao_campo.py:53-64,126-127,519-520`.

**10. Mesma classe dos bloqueios anteriores?** **Sim, B1; não, B2.** O laudo anterior dizia que “a correção da praça não cobre a releitura”. Neste laudo, B3 e B4 demonstram outros componentes dinâmicos que ficam fora dela. `app/templates/core/partials/_supervisores_script.html:212-216`, `app/templates/core/painel_campo.html:14`. O perfil oficial de B2 foi compartilhado. `app/core/views_supervisao_campo.py:64-65`.

## NAO VERIFICADO

- Reprodução executada dos novos REDs. Os bloqueios foram demonstrados por leitura dos caminhos de produção.
- O anexo x_7 informa 22.130 testes verdes e os mutantes recusados. Execução independente [nao verificado]. [nao verificado]
- Tempos comparativos, quantidade de contas livres em produção por perfil, identidade Git e junção final com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado].

## 27/12 03:43 · sessao 31f2ebec5b4d · GAVETA-CARREGA-UMA-VEZ-SO · leitura · origem=Code

RESUMO: achado | proximo: RED no navegador e retirada do ouvinte global apos o pouso da GAVETA | onde: app/templates/core/_drawer_generico.html:143

### (1) JA FAZ OU E PRODUCAO?

É defeito da classe de carregamento automático. O ouvinte reprocessa o elemento que acabou de receber a resposta. O x_1 demonstra três GETs por carregamento e o x_2 demonstra repetição em produção. `app/templates/core/_drawer_generico.html:139-145`, anexo `x_1_medida_no_navegador.txt:2-13`.

### (2) QUANTO AFETA?

| Rota | Aberturas | Pedidos | Excedentes | Tempo somado dos excedentes |
|---|---:|---:|---:|---:|
| disponibilidade | 113 | 342 | 229 | 2min15s |
| pendencias_disputa | 105 | 202 | 97 | 28min17s |
| calendario | 492 | 645 | 153 | 3min51s |
| preview_exportacao | 7 | 9 | 2 | [nao verificado] |
| fase_12x36 | 7 | 7 | 0 | 0 |

Fonte: anexo fornecido `x_2_producao.txt:2-6`. Total de 481 pedidos acima das 724 aberturas, com 34min23s de duração somada nas rotas cronometradas. Atribuição integral ao defeito, quantidade de colaboradores distintos e impacto financeiro [nao verificado]. A gaveta nova ainda estava fora do ar na medida.

**Censo dos 13 elementos com `load` na cópia**, todos GET. Caminhos relativos a `app/templates/`.

| Elemento e localização | Alvo | Troca | Pedidos por carregamento |
|---|---|---|---|
| `chamados/partials/_resolver_pessoa.html:158` | próprio div | innerHTML | 3, x_1 |
| `chamados/painel_gestao.html:17` | próprio span | innerHTML | 3 esperados [nao verificado] |
| `colaboradores/partials/painel_situacional.html:319` | próprio div | innerHTML | 98 triplas, 4 únicas, demais no x_2 |
| `colaboradores/partials/painel_situacional.html:323` | próprio div | innerHTML | 33 triplas, 62 únicas, demais no x_2 |
| `core/_painel_grid.html:6` | própria sentinela | outerHTML | 1 por offset esperado |
| `core/_painel_lote.html:8` | própria sentinela | outerHTML | 1 por offset esperado |
| `ponto/fechamento.html:281` | própria linha | outerHTML | 1 por offset esperado |
| `ponto/_fech_lote.html:9` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_situacional.html:306` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/_ps_lote.html:12` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_vinculo.html:172-173` | próprio div | outerHTML | 1, confirmado no x_2 |
| `folha/exportar.html:30` | `#preview-box` | innerHTML padrão | 1 esperado |
| `folha/index.html:96-99` | `#preview-exportacao` | innerHTML padrão | 1 esperado |

As seis sentinelas são substituídas e têm `delay:150ms`. A fase substitui o nó por um parcial sem `load`. Os seletores da folha conservam seu nó e carregam mediante empresa selecionada ou mudança. Contagens esperadas sem medição individual [nao verificado]. `app/templates/colaboradores/partials/_fase_12x36.html:3`, vendor HTMX:1.

### (3) SAÍDA EXISTENTE

Cabe obra curta de infraestrutura da interface. Lista ao DP, cadastro, aviso e bateria do motor não eliminam o reprocessamento nem os pedidos excedentes. `CLAUDE.md:261-272`, `app/templates/core/_drawer_generico.html:143-145`.

### (4) DEPENDE DE JUIZ EM OBRA?

Nenhuma dependência de juiz de domínio demonstrada. Existe conflito de arquivo com CENTRAL-DE-ACAO-GAVETA, em curso exclusivamente para pousar. Ela modificou `abrirDrawer` e `fecharDrawer`; a LISTA e HE-GAVETA-CABECALHO-LEGIVEL também dependem das respectivas telas. `app/docs/CORTES.md:2329,2426`, `app/docs/BACKLOG.md:3050-3053`. PS-UM-MONTADOR-SALDO está aberto (`app/docs/BACKLOG.md:3036`). Outros escritores simultâneos [nao verificado].

### (5) APETITE

Proposta de **1 fatia, até 2 voltas**. RED pela porta, cura na origem e conferência dos três caminhos de navegador. `CLAUDE.md:277-283`.

### (6) O OUVINTE AINDA TEM FUNÇÃO?

Conferido diretamente em `app/core/tests/vendor/htmx-1.9.10.min.js:1`:

- `m` insere e agenda `n.tasks.push(Oe(i))`. `Oe` executa `n(e,Q.config.addedClass);zt(e);Nt(e);qe(e);ce(e,"htmx:load")`. `zt` processa o nó e descendentes. [nao verificado]
- **innerHTML** — `Ue` chama `m(e,n,t,r)`. Processamento automático.
- **outerHTML** — `Ie` chama `m`; para BODY delega a `Ue`. Processamento automático.
- **afterbegin, beforebegin, beforeend, afterend** — `ke`, `Pe`, `Me`, `Xe` chamam `m`. Processamento automático; uso efetivo desses estilos na aplicação [nao verificado].
- **delete e none** — `De` remove o nó; `Fe` retorna diretamente para `none`. Sem inserção principal.
- **OOB** — `Ee` chama `Fe` com as mesmas tarefas de settle. Processamento automático, inclusive quando a troca principal é `none`.
- `hx-preserve` reaproveita o nó existente; `hx-disable` impede processamento. Vendor:1; exemplo `app/templates/core/_filtro_campos.html:106`.

O vendor emite `htmx:afterSwap` antes de `oe(n.tasks,function(e){e.call()})`. `_t` compara `initHash` com `Le`, que inclui atributos como `class`; `Ne` limpa os dados, inclusive `loaded`; `qt` dispara novamente o `load`. Isso confirma a causa do x_1. Vendor:1.

**Férias:** `#ferias-secao` e Corrigir usam `outerHTML`; o HTMX processa os novos formulários nativamente. `app/templates/ferias/_secao_colab.html:1,162-173`.

O HTML vindo de fetch já tem processamento explícito na abertura da gaveta, Espelho e Férias. `app/templates/core/_drawer_generico.html:26-41,180-199`. Há fetches manuais sem processamento explícito, mas também sem emissão de `afterSwap` (`_drawer_generico.html:120-126`). Caminho que dependa exclusivamente do ouvinte [nao verificado].

A emissão manual encontrada está em teste de rótulos, `app/chamados/tests/test_bo_rotulo_encerrado.py:215-229`. Emissor manual em produção [nao verificado].

### (7) MENOR CONSERTO NA ORIGEM

**Retirar o bloco 139-145**, preservando o processamento explícito dos fetches. Perde-se a possibilidade de processamento incidental por `afterSwap` manual. Guardar o ouvinte mediante marcador explícito para conteúdo inserido manualmente também seria possível, mas nenhum consumidor real dessa cobertura foi demonstrado. Filtrar apenas o elemento com `load` deixa o risco de reprocessar seus descendentes. Vendor:1.

Atualizar a referência histórica em `_drawer_generico.html:35-40` e `app/holerite/tests/test_selo_previa_lote.py:15-17`. A asserção desse selo protege o fetch, nas linhas 45-51. O ouvinte próprio da paginação situacional desempenha outra função (`app/templates/colaboradores/partials/painel_situacional.html:98-123`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:70-74`).

### (8) CONSEQUÊNCIA NO USO E NA GRAVAÇÃO

Sim, pode interromper uma edição. O calendário tem formulários e textarea dentro do popover; o observador fecha o popover quando seu gatilho é removido pela troca. `app/templates/colaboradores/partials/_calendario_grade.html:142`, `app/static/js/popover-acao.js:105-108,135-155`. Ocorrência em produção [nao verificado].

Nenhum `hx-post` com `load` no censo. `Ne` remove os antigos ouvintes HTMX antes de reinstalá-los, vendor:1. O x_1 mostra um POST de veredito e um de confirmação, atos distintos. Gravação duplicada [nao verificado].

As duas cascas incluem a gaveta (`app/templates/base.html:416`, `base_app.html:154`). A inclusão adicional da Central está dentro do título (`chamados/painel_gestao.html:3`, `base.html:7`). Dupla instalação executável [nao verificado].

### (9) RED PELA PORTA REAL

Usar `app/core/tests/navegador_com_portas.py:89-92,111-170`, que serve o HTMX local, usa Chromium e registra os pedidos atendidos pelo cliente Django.

- **Resolver:** ampliar `test_troca_e_calendario_por_dentro_da_gaveta`, hoje permissivo com `>=2` calendários. Exigir exatamente um GET de calendário por abertura e por releitura, após settle e quiescência, nas duas cascas. `app/core/tests/test_smoke_resolver_portas.py:92-120,956-1036`.
- **Painel Situacional:** abrir pelo `#btn-painel-sit`, esperar os dois conteúdos, contar exatamente um GET de disponibilidade e um de pendências; repetir ao reabrir. Conferir também um GET por offset. `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `painel_situacional.html:306,319,323`.
- **Férias:** abrir ficha e aba Férias, executar uma correção que substitua `#ferias-secao`; depois clicar em Corrigir (admin) de outro agendamento e confirmar. Exigir um POST HX por ato, saldo, ausências e trilha corretos. `app/templates/ferias/_secao_colab.html:162-173`, `app/ferias/views.py:421-465`, `app/ferias/test_canc_admin_view.py:28-58`.
- Prova de sensibilidade: restaurar o ouvinte deve derrubar a contagem de pedidos; o roteiro de Férias protege a retirada contra regressão. Execução desses REDs [nao verificado].

## 27/12 03:42 · sessao c96506ad266f · - · - · origem=Ronald (tmux)

- **13 elementos** com `hx-trigger` contendo `load`, todos GET. Quatro autoalvos `innerHTML`, seis sentinelas `outerHTML`, uma fase `outerHTML` e dois seletores da folha com alvos separados.
- **Quatro sujeitos à repetição:** `_resolver_pessoa.html:158`, `painel_gestao.html:17`, `painel_situacional.html:319,323`.
- **Sete autoalvos substituídos:** `core/_painel_grid.html:6`, `core/_painel_lote.html:8`, `ponto/fechamento.html:281`, `ponto/_fech_lote.html:9`, `painel_situacional.html:306`, `_ps_lote.html:12`, `painel_vinculo.html:172-173`. Esperado um pedido por sentinela, não medido exceto fase (7/7 no x2).
- **Seletores com alvos distintos:** `folha/exportar.html:30` → `#preview-box`; `folha/index.html:96-99` → `#preview-exportacao`. Ambos `innerHTML` padrão. Um por load esperado, mudanças também pedem.
- **x2:** 481 pedidos acima das aberturas agrupadas, incluindo 229 de disponibilidade, 97 de pendências, 153 de calendário, 2 da prévia, 0 de fase. 2.062,67 segundos-pedido nas três primeiras rotas. Atribuição integral ao defeito [nao verificado].
- O calendário pode fechar a edição aberta porque o observador fecha o popover quando seu gatilho sai do DOM (`app/static/js/popover-acao.js:105-108,135-155`); o calendário contém formulários e textarea (`app/templates/colaboradores/partials/_calendario_grade.html:142`). Ocorrência durante uso real [nao verificado].
- Nenhum POST com load no censo. HTMX remove seus listeners antigos em `Ne` antes da reinicialização (`app/core/tests/vendor/htmx-1.9.10.min.js:1`). Instalação duplicada do ouvinte global em execução [nao verificado].
- A obra é de interface, com proposta de uma fatia e até duas voltas (`CLAUDE.md:255-283`). Coordenar com CENTRAL-DE-ACAO-GAVETA e CENTRAL-DE-ACAO-LISTA (`app/docs/BACKLOG.md:3052-3053`). O saldo do Painel Situacional está aberto (`app/docs/BACKLOG.md:3036`). Nenhuma dependência de juiz demonstrada.

## 27/12 03:42 · sessao ece1d6e4cd20 · - · - · origem=Ronald (tmux)

- **Causa confirmada:** o vendor 1.9.10 agenda `Oe` via `m` para cada nó inserido. `Oe` chama `zt`, que processa o nó e seus descendentes. `afterSwap` acontece antes das tarefas do settle. O reprocessamento manual altera `initHash`, limpa `loaded` e reativa `load`. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:139-145`.
- **Estilos:** `Fe` encaminha `innerHTML` a `Ue`, `outerHTML` a `Ie`, `afterbegin/beforebegin/beforeend/afterend` a `ke/Pe/Me/Xe`. Todos usam `m`. `none` retorna e `delete` chama `De`, sem inserção principal. OOB chama o mesmo `Fe` com as mesmas tarefas. `hx-preserve` reaproveita o nó existente, `hx-disable` impede processamento. Vendor:1.
- **Menor cura:** remover o ouvinte global. Preservar os `htmx.process` explícitos após fetch da gaveta, Espelho e Férias. `_drawer_generico.html:34-41,184-199`.
- **Férias:** a seção e o botão Corrigir são substituídos por `outerHTML`, portanto entram pelo processamento nativo. `_secao_colab.html:1,6,162,166`, `app/ferias/views.py:372-419,852-880`.
- Nenhum produtor manual de `afterSwap` em código de produção encontrado. O teste `app/chamados/tests/test_bo_rotulo_encerrado.py:215-229` simula o evento para conferir rótulos de seletores. Dependência funcional do ouvinte em produção [nao verificado].
- Fetches sem processamento explícito também não disparam `afterSwap`, portanto a manutenção do ouvinte não os sana diretamente. `_drawer_generico.html:120-126`, `app/templates/ponto/turnos_abertos.html:127-139`.
- A citação histórica do ouvinte está em `app/holerite/tests/test_selo_previa_lote.py:15-17`. A asserção protege especificamente o processamento após fetch, nas linhas 45-51.

## 27/12 03:42 · sessao b5bbafb59ecb · - · - · origem=Ronald (tmux)

- **Obra viva**: CENTRAL-DE-ACAO-GAVETA reaberta exclusivamente para pousar `1b7696348` (app/docs/BACKLOG.md:3052). O corte anterior modificou justamente a gaveta genérica para descartar respostas atrasadas (app/docs/CORTES.md:2329,2426). A LISTA aguarda seu pouso (app/docs/BACKLOG.md:3053).
- **Resolver**: aproveitar `test_troca_e_calendario_por_dentro_da_gaveta`, que admite dois ou mais pedidos de calendário (app/core/tests/test_smoke_resolver_portas.py:956,990-992). Exigir exatamente um GET por abertura/releitura, nas duas cascas (:92-120).
- **Painel Situacional**: abrir Central, clicar `#btn-painel-sit`, esperar conteúdo e settle. Contar um GET de disponibilidade e um de pendências por abertura, além de um por offset da paginação (app/templates/chamados/painel_gestao.html:17, app/templates/colaboradores/partials/botao_painel_situacional.html:3,30,41, painel_situacional.html:306,319,323).
- **Férias**: abrir a ficha, clicar aba Férias, corrigir um lançamento concluído, esperar substituição de `#ferias-secao`, clicar Corrigir (admin) de outro em gozo e confirmar. Exigir um POST por ação e conferir saldo, ausências e trilha (app/templates/core/_drawer_generico.html:191-199, app/templates/ferias/_secao_colab.html:162-173, app/ferias/test_corrigir_concluida.py:76-87, app/ferias/test_canc_admin_view.py:51-58).
- **Porta de teste**: `NavegadorComPortas` entrega HTMX local, atende pelo cliente Django e registra cada pedido (app/core/tests/navegador_com_portas.py:89-91,111-170). REDs novos ainda não executados [nao verificado].
- O selo de prévia cita o ouvinte, mas exige processamento explícito da injeção por fetch (app/holerite/tests/test_selo_previa_lote.py:15-17,40-49).

## 27/12 03:41 · sessao 8e0a15108df1 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/tests/test_aviso_abono_portas_f2.py:458

**C-1 — Corrigido.** As três asserções cobram `Já existe a ausência nº {existente.pk} desta pessoa:`, com o identificador consultado no banco pelo próprio teste. [nao verificado]

- `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:115-119`
- `app/ponto/tests/test_aviso_abono_portas_f2.py:449-464`

**C-2 —** Ambos os arquivos foram lidos integralmente. Nenhuma outra cobrança da frase antiga encontrada.

**C-3 —** A busca em `app/` e `bin/` identificou ocorrências que devem permanecer:

- `app/ponto/tests/test_recusa_diz_o_que_fazer.py:139` — contrato da API do colaborador.
- `app/colaboradores/tests/test_bug112_defeito_nao_vira_toast.py:39` — exceção simulada.
- `app/core/tests/test_selo_erro_com_mensagem.py:32` — resposta simulada.

**Mutantes para RED-CERTO**

- Restaurar `return str(erro)` em `app/ponto/services/ausencia.py:79`. Ambos os testes devem falhar pela ausência da frase nova.
- Substituir `{a.pk}` por `{a.pk + 1}` na linha 96. Ambos devem falhar pelo identificador incorreto.

Alterações restritas aos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

## 27/12 02:53 · sessao a62e020ccb99 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/core/partials/_supervisores_script.html:201

## Decisões construídas

- **B1** — O seletor de praça entra na releitura. A praça escolhida permanece enquanto existir no seletor atualizado. `app/templates/core/partials/_supervisores_quadros.html:70`, `_supervisores_script.html:217-219`. Teste `app/core/tests/test_smoke_supervisao_campo.py:626`.
- **B2** — A resolução do perfil foi extraída de `get_perfil` e compartilhada com a tela, com carregamento em lote. `app/colaboradores/mixins.py:145-172`, `app/core/views_supervisao_campo.py:52-65,80-83,120`. Testes `app/core/tests/test_supervisao_campo.py:296,367,383` e `app/colaboradores/tests/test_ligacao_conta.py:601,641`.
- **F1** — Cancelar devolve o foco ao seletor da conta. `_supervisores_script.html:318-323`. Teste `test_smoke_supervisao_campo.py:790`. [nao verificado]
- **F2** — A releitura conserva a criação aberta, a conta disponível e a busca. Fecha quando a conta é ocupada ou a criação é gravada. `_supervisores_script.html:182,214-230`. Teste `test_smoke_supervisao_campo.py:945`. [nao verificado]
- **F3** — Removido `data-nome` das pessoas. Os testes leem o texto exibido. `_supervisores_pessoas.html:3`, `test_supervisao_campo.py:26-47,161-177`, `test_smoke_supervisao_campo.py:392`. [nao verificado]
- **F4** — `pedir` recebe prazo de 60 segundos. `_supervisores_script.html:156-157`. Teste `test_smoke_supervisao_campo.py:857`. [nao verificado]

## RED previsto por leitura

| Regra | Motivo da falha na Base |
|---|---|
| B1 | Litoral permanece no seletor depois da desativação do último posto. Os postos de Curitiba continuam excluídos. `test_smoke_supervisao_campo.py:661-678` |
| B2 | Os casos inativo, sem setor, DP criado pelo cadastro e contas em lote recebem `Sem setor`. `test_supervisao_campo.py:296-418` |
| F1 | O botão cancelado perde a visibilidade sem devolver o foco. `test_smoke_supervisao_campo.py:204-210` |
| F2 | A releitura fecha a criação mesmo com a conta disponível. `test_smoke_supervisao_campo.py:395-413` |
| F3 | O atributo eliminado ainda existe na Base. `test_supervisao_campo.py:172,177` |
| F4 | A requisição pendente não recebe sinal de aborto e a gravação permanece inerte. `test_smoke_supervisao_campo.py:34-38,339-357` |

## Mutantes a plantar pelo Code

Todos os trechos **antes** correspondem à cura entregue.

**B1 — retirar a praça da troca de regiões.** `_supervisores_quadros.html:70`

Antes

```html
<select data-regiao="pracas" data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Depois

```html
<select data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Adversarial da escolha manual em `_supervisores_script.html:218-219`.

Antes

```javascript
if (!Array.from(praca.options).some(opcao => opcao.value === estado.praca)) estado.praca = '';
praca.value = estado.praca;
```

Depois

```javascript
estado.praca = praca.value;
```

**B2 — omitir o perfil oficial.** `app/core/views_supervisao_campo.py:65`

Antes

```python
perfis[conta.pk] = f'{rotulos_perfil.get(perfil, perfil)} (sem setor)'
```

Depois

```python
perfis[conta.pk] = 'Sem setor'
```

Adversarial de consulta por conta em `app/core/views_supervisao_campo.py:64`.

Antes

```python
perfil = perfil_com_competencias(conta, competencias[conta.pk])
```

Depois

```python
perfil = perfil_com_competencias(conta, competencias_por_usuario([conta.pk])[conta.pk])
```

O teste de crescimento compara 2 e 20 contas livres e ligadas. `test_supervisao_campo.py:383-418`. [nao verificado]

**F1 — retirar a devolução do foco.** `_supervisores_script.html:322-323`

Antes

```javascript
alvo.hidden = true;
conta.focus({preventScroll: true});
```

Depois

```javascript
alvo.hidden = true;
```

**F2 — fechar a criação em toda releitura.** `_supervisores_script.html:222`

Antes

```javascript
if (criacaoAberta && (!contaEscolhida || (conta && Array.from(conta.options).some(opcao => opcao.value === contaEscolhida)))) {
```

Depois

```javascript
if (false) {
```

Adversarial da conta que saiu da lista, no mesmo sítio.

```javascript
if (criacaoAberta) {
```

**F3 — restaurar o atributo órfão.** `_supervisores_pessoas.html:3`

Antes

```html
<div data-pessoa="{{ pessoa.pk }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

Depois

```html
<div data-pessoa="{{ pessoa.pk }}" data-nome="{{ pessoa.nome }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

**F4 — retirar o prazo.** `_supervisores_script.html:157`

Antes

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes, signal: AbortSignal.timeout(60000)});
```

Depois

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes});
```

## Lote 5

A leitura ultrapassada continua descartada antes da troca de regiões. A promessa compartilhada continua resolvida ou recusada pela leitura mais recente. A gravação ainda aguarda essa promessa antes de liberar a tela. `_supervisores_script.html:189-239`. O adversarial existente permanece em `test_smoke_supervisao_campo.py:886`.

## Conferência pendente

- HEAD conferido pelo hash informado. Diff restrito aos oito arquivos autorizados.
- Sintaxe Python conferida por AST e `git diff --check` concluído.
- RED, mutantes, consultas efetivas, Chromium e suíte [nao verificado]. [nao verificado]
- Sintaxe JavaScript por Node e referência a `_js_resolver.html` [nao verificado].
- Dados de produção e tempos comparativos [nao verificado].

LEI-AKITA | padrao=Single Source of Truth | perfil em `app/colaboradores/mixins.py:150`, universo de praças em `app/core/views_painel_campo.py:109-119` e seletor atualizado em `_supervisores_script.html:217-219` | certificação pendente do Code e opus.

## 27/12 02:45 · sessao fba2fd950fb1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suíte e verificação Opus | onde: app/folha/tests/test_gestao_txt.py:177

## Entrega A2.2

Construção nos seis arquivos autorizados, sobre a BASE `08c888fe0db2127576435b7ad9214ee7b62a63be`. A conferência estática por AST e `git diff --check` passou. Certificação funcional [nao verificado].

| Decisão | Implementação | Prova escrita |
|---|---|---|
| D1 | Mesmas portas, `app/folha/views.py:167` | R4 |
| D2 | Guardas de acesso, `app/folha/views.py:126` | R1 |
| D3 | Gaveta com endereço canônico, `app/folha/views_gestao.py:134` | R1, R8 |
| D4 | Prévia tardia, `app/folha/views.py:435` | R2, R9 |
| D5 | Formulário e PDFs, `app/folha/views.py:532` | R2 |
| D6 | Envelope de volta validado, `app/folha/views.py:135` | R3, R6 |
| D7 | Download, feedback e recusas, `app/templates/folha/gestao.html:42` | R8 |
| D8 | Sequência financeira conservada, `app/folha/views.py:215` | R4, R5 |
| D9 | Pontos de cruzamento com a PILHA, `app/folha/views.py:247`, `:256`, `:289` | R4 |
| D10 | Encaixe posterior conforme x_2. Diff da PILHA [nao verificado] | R4 |
| D11 | Atalho construído com o recorte disponível, `app/folha/views_gestao.py:127` | R9, R10 |

## Diff da porta mensal

| BASE | Cópia |
|---|---|
| Entrada e sanitização, linhas 139–151 | `app/folha/views.py:167–202` |
| Recusa especial de HE, linhas 274–275 | `app/folha/views.py:314–331` |
| Resposta de download, linhas 303–319 | `app/folha/views.py:358–381` |

Comparei literalmente os trechos financeiros da trava de entrega até a montagem e da validação do layout até o registro do TXT. Ambos permanecem idênticos à BASE. `app/folha/views.py:215`, `:312`, `:333`, `:354`.

## RED e mutantes

Falhas esperadas por leitura da BASE. Execução dos REDs e morte dos mutantes [nao verificado].

| RED | Falha esperada na BASE | Mutante |
|---|---|---|
| [R1](app/folha/tests/test_gestao_txt.py:177) | Atalho navega para Exportar | Retirar uma permissão ou aceitar Todas |
| [R2](app/folha/tests/test_gestao_txt.py:224) | Prévia na gaveta ausente | Pré-calcular na abertura, limitar ao recorte pessoal ou ocultar retidos |
| [R3](app/folha/tests/test_gestao_txt.py:262) | Recusa volta a Exportar | Dispensar carimbo, trocar competência ou devolver fragmento |
| [R4](app/folha/tests/test_gestao_txt.py:303) | Formulário da gaveta ausente | Ler gravado, filtrar pessoas, alterar rubrica, ordem, CRLF ou aprovação com turno aberto |
| [R5](app/folha/tests/test_gestao_txt.py:359) | Geração pela gaveta ausente | Sobrescrever histórico, alterar nome ou duplicar registro |
| [R6](app/folha/tests/test_gestao_txt.py:383) | Parâmetro inválido não devolve a Folha | Aceitar envelope externo, seleção adulterada ou fragmento |
| [R7](app/folha/tests/test_gestao_txt.py:441) | Recusa especial volta à Exportação | Oferecer geração sem elegíveis ou perder links da HE |
| [R8](app/folha/tests/test_smoke_gestao_folha.py:837) | Atalho sai da Folha | Duplicar POST, perder nome do arquivo, redirecionar incorretamente ou substituir a página pela recusa |
| [R9](app/folha/tests/test_gestao_folha.py:977) | Acionamento tardio na gaveta ausente | Pré-carregar a prévia em `_atalhos` |
| [R10](app/folha/tests/test_gestao_txt.py:462) | Percurso pela gaveta ausente | Acionar Recalcular ou Reavaliar vazios |

## Conservação financeira

R4 extrai os formulários reais, fixa o relógio e usa rollback entre as duas gerações. Exige igualdade linha a linha e byte a byte, hash, matrícula, rubricas, faltas, aprovações, valores gravados, registros, carimbo e auditoria. Há também um caso pela apuração real. `app/folha/tests/test_gestao_txt.py:303`, `:348`.

Resultados efetivos [nao verificado].

## Custo

Conta prevista pela leitura da A2.1, com `Q` representando as consultas da tela fechada. O atalho utiliza a lista de empresas já carregada. `app/folha/views_gestao.py:127`.

| Estado | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Fechada | Q | Q |
| Motivo aberto | Q | Q |
| Pessoa aberta | Q+1 | Q+1 |

SQL e tempos efetivos da tela, prévia, polling e POST [nao verificado]. Instrumentação em `app/folha/tests/test_gestao_folha.py:977` e `app/folha/tests/test_gestao_txt.py:462`.

## Navegador

A prova utiliza respostas do Client com corpos e cabeçalhos reais, servidas ao Chromium por uma fixture HTTP local. Inclui download e conferência do arquivo em disco, paginação, dupla submissão, recusas e falhas de transporte. `app/folha/tests/test_smoke_gestao_folha.py:837`.

| Casca | Largura | Resultado |
|---|---:|---|
| base.html | 1366 | [nao verificado] |
| base.html | 1920 | [nao verificado] |
| base_app.html | 1366 | [nao verificado] |
| base_app.html | 1920 | [nao verificado] |

**LEI-AKITA:** origem=portas mensais existentes, testemunha=app/folha/views.py:261 e :435, RED=app/folha/tests/test_gestao_txt.py:303, juízes novos=0, geradores novos=0, escritores novos=0, padrão=fonte única.

Pendente a certificação pelo Code e pelo Opus verificador, conforme `CLAUDE.md:175`.

## 27/12 02:43 · sessao b1bb2783f9dd · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar | onde: app/core/tests/smoke_processo.py:80

### Decisões entregues

- **D-1** — Espera após o sinal final, inclusive na falha de partida. `smoke_processo.py:62,80`. Testes em `test_smoke_processo_prazo.py:139,150`. [nao verificado]
- **D-2** — Leitura de `pgrp`, estado e número de threads em `/proc`, com tratamento de desaparecimento e nomes com parênteses. `smoke_processo.py:85`. Testes em `test_smoke_processo_prazo.py:222,249`. [nao verificado]
- **D-3** — Teto independente de 5 s, com diagnóstico de cenário, PID, nome e estado. `smoke_processo.py:106`. Teste em `test_smoke_processo_prazo.py:161`. [nao verificado]
- **D-4** — Preservação da exceção original, encadeando eventual falha da espera. `smoke_processo.py:73,117`. Testes em `test_smoke_processo_prazo.py:181,206`. [nao verificado]
- **D-5** — Consulta repetida ao grupo até sua morte ou vencimento do teto. `smoke_processo.py:112`. Testes em `test_smoke_processo_prazo.py:139,150,161`. [nao verificado]
- **D-6** — Selo exige a espera incondicional após o sinal. `test_selo_smoke_processo.py:1027,1038`. Testes em `test_selo_smoke_processo.py:2266,2277`. [nao verificado]
- **D-7** — Igualdade integral atualizada com os dois campos vazios. `test_smoke_feriado_encerramento.py:137`.

### REDs previstos na BASE

| Teste | Motivo previsto da falha | [nao verificado]
|---|---|
| Veredito, `test_smoke_processo_prazo.py:139` | Descendente permanece vivo quando a porta devolve. |
| Prazo, `test_smoke_processo_prazo.py:150` | A exceção sobe enquanto o descendente permanece vivo. |
| Teto, `test_smoke_processo_prazo.py:161` | A porta devolve sem a `AssertionError` esperada. |
| Communicate, `test_smoke_processo_prazo.py:181` | A exceção do prazo substitui o erro original. |
| Prazo e erro da espera, `test_smoke_processo_prazo.py:206` | Falta a causa esperada da exceção. |
| Zumbis, `test_smoke_processo_prazo.py:222` | A consulta obrigatória a `/proc` não ocorre. |
| Zumbi com thread viva, `test_smoke_processo_prazo.py:249` | Falta a `AssertionError` esperada. |
| Selos, `test_selo_smoke_processo.py:2266,2277` | As chamadas de espera exigidas estão ausentes. |

Todos os REDs estão **[nao verificado]**. Os sinais tardios têm uma barreira por evento para que o RED não dependa da corrida dos 300 ms (`test_smoke_processo_prazo.py:99`).

### Mutantes a plantar

**D-1 e D-5** — `smoke_processo.py:79`. Remover a espera após o sinal.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
```

**D-2** — `smoke_processo.py:91,96,99`. Plantar separadamente os defeitos de leitura.

```diff
-            cabecalho, _, cauda = (pasta / 'stat').read_bytes().rpartition(b')')
+            cabecalho, _, cauda = (pasta / 'stat').read_bytes().partition(b')')
```

```diff
-        if int(campos[2]) != grupo:
+        if False:
```

```diff
-        if estado == b'X' or (estado == b'Z' and int(campos[17]) <= 1):
+        if estado in (b'X', b'Z'):
```

Para o desaparecimento:

```diff
-            continue  # O processo morreu entre listar e ler.
+            raise
```

**D-3** — `smoke_processo.py:114`. Apagar a falha por vencimento do teto.

```diff
-                raise AssertionError(f'Grupo ainda vivo no cenário {cenario} (pid, nome, estado): {vivos}')
+                return
```

**D-4** — `smoke_processo.py:73,120`. Plantar separadamente a substituição do erro original.

```diff
-                if (expirou.is_set() or monotonic() - inicio >= limite_s) and sys.exception() is None:
+                if expirou.is_set() or monotonic() - inicio >= limite_s:
```

```diff
-        raise erro_original from erro_espera
+        raise
```

**D-6** — `test_selo_smoke_processo.py:2266`. As fontes adversariais removem a espera, antecipam-na ao sinal e colocam-na em ramo condicional.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                if opcao:
                    _espera_grupo(processo.pid, cenario)
```

A remoção da espera na falha de partida também está coberta em `test_selo_smoke_processo.py:2277`.

**D-7** — `test_smoke_feriado_encerramento.py:138`. Reverter a expectativa ao resultado anterior.

```diff
-                        'pronto': True, 'motivo': None, 'errosConsole': [], 'recursosBloqueados': [],
+                        'pronto': True, 'motivo': None,
```

### Entrega

Quatro arquivos autorizados alterados. Leitura sintática e `git diff --check` concluídos. Suite, navegador, REDs e mutantes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/tests/smoke_processo.py:80, testemunha=app/core/processo_grupo.py:9, RED=app/core/tests/test_smoke_processo_prazo.py:139, quem-mais-le=app/core/tests/test_smoke_chromium.py:139 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:567, juizes novos=0, padrao=n/a (instrumento).

## 27/12 02:40 · sessao e409170cf31e · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | fila 5 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/core/views_supervisao_campo.py:40

## BLOQUEIOS

**B1 — Exposição de nomes fora do escopo da conta.** O quadro de permissões permite conceder `gerir_usuarios` a um setor de Supervisão. O juiz de visibilidade restringe essa conta à empresa do setor, mas a Gestão de campo envia os nomes de todas as equipes no HTML. A busca e o Histórico também consultam universos sem esse recorte. `app/core/views_quadro.py:23-45`, `app/colaboradores/mixins.py:239-263`, `app/core/views_supervisao_campo.py:40-49,120-124`, `app/core/views_painel_campo.py:65-79`, `app/templates/core/partials/_supervisores_quadros.html:80`.

RED necessário: duas empresas, usuário de Supervisão de uma delas com `gerir_usuarios`. Conferir página, busca e Histórico, preservando a permissão exigida pelo aval.

**B2 — O conserto da praça é parcial.** Abra a Gestão de campo filtrada por uma praça, desative seu último posto vazio em outra aba e grave uma troca de conta na primeira. O servidor normaliza a praça desaparecida, mas a releitura conserva o seletor e o estado antigos. O quadro fica vazio mesmo havendo postos disponíveis. `app/colaboradores/views.py:1066-1084`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_quadros.html:70-73`, `app/templates/core/partials/_supervisores_script.html:212-218`.

RED necessário: estender `test_endereco_antigo_normaliza_praca_e_estado` para conferir o seletor e os resultados depois da releitura. `app/core/tests/test_smoke_supervisao_campo.py:579`.

**B3 — Perdeu-se o clique no supervisor dentro do posto.** O aval anterior preservava esse acesso ao dia a dia. Na página nova, abra uma praça com supervisor e clique no nome dele dentro do posto. O nome virou texto sem ação. `app/docs/CORTES.md:1908`, `app/templates/core/partials/_supervisores_quadros.html:82`, `app/templates/core/partials/_supervisores_script.html:277-282`.

RED necessário: restaurar a conferência do clique dentro do posto em `test_o_supervisor_continua_abrindo_o_dia_a_dia`, que agora procura o botão em qualquer lugar da página. `app/core/tests/test_painel_campo_postos.py:154-158`.

## FILA

- F1 — GESTAO-DE-CAMPO-PAGINA-UNICA: cancelar escolha de conta esconde o botão focado sem devolver o foco. `app/templates/core/partials/_supervisores_script.html:304-308`.
- F2 — GESTAO-DE-CAMPO-PAGINA-UNICA: releitura vinda da gaveta interrompe a escolha de uma nova conta. `app/templates/core/partials/_supervisores_script.html:215-234`.
- F3 — GESTAO-DE-CAMPO-PAGINA-UNICA: atributo `data-nome` da escolha de pessoas ficou sustentado apenas pelos testes. Limpeza L-111. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155,159`.
- F4 — GESTAO-DE-CAMPO-SUPERVISORES-SALDO: leitor antigo de visibilidade usa vínculos ativos diretamente, enquanto o dono oficial desempata vínculos concorrentes. `app/colaboradores/mixins.py:223-226`, `app/colaboradores/services/estrutura.py:148-163`.
- F5 — GESTAO-DE-CAMPO-PAGINA-UNICA: requisição sem resposta mantém a gravação bloqueada sem prazo local de recuperação. `app/templates/core/partials/_supervisores_script.html:153-198`.

## RESPOSTAS 1–10

**1. AVAL.**
- (1) Página única, largura cheia, endereços antigos, barra e Histórico atendidos. (2) Empresa, equipe, turno, busca e agrupamento atendidos, ressalvados B1–B3. `app/core/views_painel_campo.py:85-124`, `app/templates/core/painel_campo.html:6-20`, `app/templates/core/partials/_supervisores_quadros.html:65-85`.
- (3) Elegibilidade, conta livre, recusa, motivos e legado preservado atendidos. (4) Excluir na linha com destino vazio e sem Desfazer atendido. `app/colaboradores/services/estrutura.py:214-237,340-367,431-448`, `app/templates/core/partials/_supervisores_script.html:263-273,313-314`.
- (5) Frase e confirmação explícita atendidas. (6) Histórico, detalhe, retorno e PDF atendidos, ressalvados B1 e B3. Pronto tem roteiro nas duas larguras e cascas. Medida comparativa de tempo e registro de cobertura temporária [nao verificado]. `app/templates/core/partials/_supervisores_script.html:302-328`, `app/core/views_painel_campo.py:152-177`, `app/core/tests/test_smoke_supervisao_campo.py:675-707`.

**2. Três consertos.** Praça parcial pelo B2. Preservação do lado corrigida na classe, inclusive busca combinada com praça. Releitura compartilhada resolve pela mais recente, incluindo erro e ordem invertida, com a ressalva F5. `app/templates/core/partials/_supervisores_script.html:34-51,204-225,309,411-417`, `app/core/tests/test_smoke_supervisao_campo.py:556,800`.

**3. Concorrência.** As cinco operações usam transações e ordem de postos por PK, depois ligações por PK. A troca relê a ligação nova e Excluir trava origem e destino. Nenhum impasse ou gravação parcial identificado nesses caminhos. A reativação do legado sem conta segue o resultado aceito na triagem. `app/colaboradores/services/estrutura.py:195-242,369-388,431-448`, `app/core/views_supervisao_campo.py:217-257`, `app/colaboradores/tests/test_ligacao_conta.py:346-547`.

**4. Escritores e leitores.** Dono e ligação têm escritor único em `estrutura`; gaveta, campo e Histórico usam suas portas. Motivo usa o mesmo juiz na lista e na recusa. Praça e estado passam por `filtro.ler`. Turno vem de `gaveta_posto.equipes` e `turnos_abertos_de`. Divergência preexistente de visibilidade em F4. `app/core/portas.py:462-463`, `app/core/views_supervisao_campo.py:23-90`, `app/core/views_painel_campo.py:109`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, agrupamento, contagem, PDF e permissão nominal. Retorno conserva dia e busca da lista. Rotas anteriores continuam presentes. B1 afeta o escopo e B3 perdeu um chamador. `app/core/views_painel_campo.py:65-79,92-101,126-177`, `app/core/urls.py:45-60`.

**6. Números.** Equipe usa ativos do posto cadastral, turno usa o leitor oficial em lote, posto inativo fica fora e dono duplicado desempata pelo maior PK válido. Com gente e totais de praça somam o recorte recebido. Não identifiquei segunda conta de turno ou equipe. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/colaboradores/services/estrutura.py:148-163`, `app/templates/core/partials/_supervisores_script.html:34-58,92-96`.

**7. Tela.** Gravação repetida é travada, confirmação precede Excluir, erro de releitura recebe aviso e foco. Persistem B2, B3 e F1–F5. A gaveta genérica desta cópia ainda aceita resposta atrasada. Sua cura na junção com GAVETA fica para a leitura própria. `app/templates/core/partials/_supervisores_script.html:166-225,263-273`, `app/templates/core/_drawer_generico.html:20-39`.

**8. Permissão e dado pessoal.** Rotas de leitura e gravação conferem `gerir_usuarios`, gravações cobram POST e CSRF. Gaveta do posto exige suas duas permissões. Escapamento por template, `escapejs`, `textContent` e `new Option` conferido. Escopo nominal bloqueado por B1. `app/core/views_supervisao_campo.py:129-146,242-257`, `app/core/views_painel_campo.py:85-87,152-170`, `app/colaboradores/views.py:707-711`, `app/templates/core/partials/_painel_campo_abrir.html:1`.

**9. Desempenho.** Carga de equipe, contas, competências e atividade ocorre em lote. Existem testes de consultas com crescimento de postos, supervisores e Histórico. O HTML das opções de contas cresce com supervisores × contas livres. Tempo comparativo real [nao verificado]. `app/core/views_supervisao_campo.py:40-90`, `app/core/tests/test_supervisao_campo.py:391-431`, `app/core/tests/test_painel_campo.py:756-795`, `app/templates/core/partials/_supervisores_linha.html:9-10`.

**10. Testes.** Enfraquecimento comprovado em B3. Os testes de busca que passaram a conferir atributos têm cobertura complementar no Chromium. Nas classes tocadas conferidas, não identifiquei montagem de classe filha herdando classe congelada. `app/core/tests/test_painel_campo_postos.py:110-124,154-158`, `app/core/tests/test_smoke_supervisao_campo.py:517-621`, `app/core/tests/test_supervisao_campo.py:39-43,112-113,434-435`.

## NAO VERIFICADO

- O anexo x_7_provas.txt:2 informa suite inteira verde, 22.128 testes. Execução independente, mutantes dos lotes 1–3 e REDs dos bloqueios acima [nao verificado]. [nao verificado]
- Contas livres em produção por perfil antes da construção, desempenho comparativo na árvore de pouso e integração com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado]. [nao verificado]
- A cópia fornecida não contém metadados Git acessíveis. Identidade independente do hash [nao verificado].

## 27/12 02:40 · sessao bd28e0aa04b2 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B1 — A correção da praça não cobre a releitura.** Abra pelo endereço `?praca=A`, desative o último posto dessa praça em outra janela e ligue uma conta pela Gestão de campo. O servidor normaliza a praça para vazia, mas a releitura conserva o seletor antigo e `estado.praca=A`. A tela continua presa numa praça inexistente no universo atual. `app/colaboradores/views.py:1066`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:33-40,212-219`.
- **RED proposto:** ampliar `app/core/tests/test_smoke_supervisao_campo.py:579` com essa sequência, exigindo a atualização do seletor e dos postos exibidos.

**B2 — O perfil solicitado no item (3) não aparece para toda conta elegível.** Crie uma conta pelo cadastro com perfil DP numa instalação sem setor DP ativo. A conta é criada como staff, com o perfil escolhido, mas aparece em + Supervisor como “Sem setor”. O leitor oficial ainda reconhece o perfil legado `dp_rh`. O teste atual consagra a omissão. `app/core/views_usuarios.py:35-59,262-304`, `app/colaboradores/mixins.py:154-176`, `app/core/views_supervisao_campo.py:52-63,110-118`.
- **RED proposto:** ampliar `app/core/tests/test_supervisao_campo.py:279` criando a conta pela rota de cadastro e cobrando a identificação do seu perfil efetivo.

## FILA

- **F1 — GESTAO-DE-CAMPO-PAGINA-UNICA:** cancelar a escolha da conta esconde o botão focado sem devolver o foco ao seletor. `app/templates/core/partials/_supervisores_script.html:304-308`.
- **F2 — GESTAO-DE-CAMPO-PAGINA-UNICA:** uma releitura da gaveta fecha + Supervisor durante a escolha. `app/templates/core/partials/_supervisores_script.html:215-240`.
- **F3 — GESTAO-DE-CAMPO-PAGINA-UNICA:** `data-nome` das pessoas perdeu o leitor de produção. Sobram consumidores de teste. Limpeza de L-111 no mesmo commit, sem gastar volta. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155-159`, `app/core/tests/test_smoke_supervisao_campo.py:364`, `CLAUDE.md:172`.
- **F4 — GESTAO-DE-CAMPO-PAGINA-UNICA:** requisição que nunca termina conserva a tela inerte indefinidamente, até recarga manual. `app/templates/core/partials/_supervisores_script.html:155-198,201-225`.

## RESPOSTAS 1 A 10

**1. Aval e Pronto**
- (1) Página única, endereços, barra e cascas atendidos. (2) Empresa, equipe, turno, busca, agrupamento e Com gente implementados, com ressalva B1. `app/core/views_painel_campo.py:48-122`, `app/templates/core/partials/_supervisores_quadros.html:63-85`.
- (3) Elegibilidade, recusa, troca atômica, legado e motivo da gaveta atendidos, salvo B2. (4) Excluir na linha ignora destino inferior e suprime Desfazer. (5) Escolha exige confirmação. (6) Histórico, PDF e retorno implementados. `app/colaboradores/services/estrutura.py:340-447`, `app/templates/core/partials/_supervisores_script.html:177,263-333`, `app/core/views_painel_campo.py:151-185`.
- Pronto: roteiro nas duas larguras e cascas presente. Suite verde informada no anexo x_7. Medida comparativa de tempo e inventário de contas livres antes da construção [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:675-708`.

**2. Os três consertos.** Praça/estado corrigidos na entrada, com reincidência B1 após releitura. Lado preservado durante busca ou praça. Releitura ultrapassada compartilha o resultado da mais nova, inclusive falha. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:48-51,201-225,309`.

**3. Dois cliques.** Dar, tirar conta, trocar, Excluir e Desfazer convergem na ordem postos por PK, ligações por PK. A troca relê a ligação substituta, e Excluir tem transação externa abrangendo os dois estados. Não encontrei inversão nesses caminhos. `app/colaboradores/services/estrutura.py:207-237,369-447`, `app/core/views_supervisao_campo.py:217-255`.
- A reativação de posto devolve o dono legado sem conta, conforme triagem aceita, com saída pela ligação ou Exclusão. `app/core/tests/test_supervisao_campo.py:546-579`.

**4. Escritores e leitores.**
- Dono: `_gravar_supervisao` escreve, `donos_dos_postos` lê. Gaveta e quadros usam as mesmas portas. O leitor legado de autorização por `PostoSupervisor` admite vínculos múltiplos, sem a resolução do dono atual. `app/colaboradores/services/estrutura.py:148-163,266-315`, `app/colaboradores/mixins.py:223-227`, `app/core/portas.py:462-463`.
- Conta: `ligar_conta` e `desligar_conta` escrevem. Quadros, Histórico e motivo leem as ligações. A validade vem de `contas_de_gestao`, inclusive a regra vigente que aceita staff sem setor. `app/colaboradores/services/estrutura.py:324-447`, `app/core/atos_de_gestao.py:599-655`.
- Praça: cadastro escreve e página lê. Estado do filtro vem do endereço e do navegador. Turno vem da porta oficial de batidas e do juiz em lote. `app/colaboradores/services/estrutura.py:35-82`, `app/core/views_painel_campo.py:109-119`, `app/ponto/registro_batida.py:171`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, linhas, números, PDF e `gerir_usuarios`. Endereços e chamadores permanecem resolvidos. O ramo da tabela antiga saiu. Órfão identificado em F3. `app/core/views_painel_campo.py:65-100,126-185`, `app/core/urls.py:45-60`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:242-252`.

**6. Números.** Equipe usa ativos do posto cadastral, excluindo pessoa sem posto. Dois vínculos de escala não duplicam a pessoa. Posto inativo fica fora. Praça, supervisor e Com gente agregam a mesma equipe publicada. `app/core/views_supervisao_campo.py:23-92`, `app/colaboradores/services/gaveta_posto.py:28-36`, `app/templates/core/partials/_supervisores_script.html:32-47,91-95`.

**7. Tela.** Confirmação de conta, foco das marcações, recusa de clique repetido e avisos de erro presentes. Persistem B1 e F1–F4. A correção de respostas atrasadas do drawer depende da junção com GAVETA. `app/templates/core/partials/_supervisores_script.html:68-84,165-225,300-333`, `app/templates/core/_drawer_generico.html:12-39`.

**8. Permissão e dados.** Rotas de dados e gravação mantêm `gerir_usuarios`, com POST e CSRF na escrita. Nomes escapados nos atributos, valores JavaScript e títulos. `app/core/views_painel_campo.py:85-87,151-169`, `app/core/views_supervisao_campo.py:130-145,242-255`, `app/templates/core/partials/_painel_campo_abrir.html:1`.
- O HTML entrega nomes da equipe de todos os postos a quem tem `gerir_usuarios`. Essa é a permissão global do aval. Eventual restrição adicional por empresa aplicável a essa população [nao verificado]. `app/core/views_painel_campo.py:104-110`, `app/templates/core/partials/_supervisores_quadros.html:80`, `app/colaboradores/mixins.py:238-263`.

**9. Desempenho.** Carregamentos em lote e testes de crescimento das consultas presentes, inclusive para o Histórico parcial. A comparação temporal contra a soma das abas antigas permanece [nao verificado]. `app/core/tests/test_supervisao_campo.py:391-430`, `app/core/tests/test_painel_campo.py:756-794`.

**10. Testes.** Os testes de concorrência conferem espera efetiva, estado final e trilha. Os três consertos têm adversariais. Não identifiquei montagem de filha por `setUpTestData` ou `setUpClass` herdada das classes decoradas examinadas. `app/colaboradores/tests/test_ligacao_conta.py:248-291,346-546`, `app/core/tests/test_smoke_supervisao_campo.py:579-601,800-841`, `app/core/tests/test_supervisao_campo.py:43,112-113,434-435`.

## NAO VERIFICADO

- Identidade Git da cópia, pois a árvore disponibilizada não contém metadados Git acessíveis [nao verificado].
- Tempos comparativos, contas livres por perfil em produção, registro das coberturas temporárias e lista completa de testes alterados no RELATO [nao verificado]. [nao verificado]
- Junção com GAVETA e CENTRAL-DE-ACAO-LISTA e respectivas provas finais [nao verificado].

Verificação exclusivamente por leitura. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 27/12 02:37 · sessao 58bf9a23da17 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit e0630d3cb404831001c31140ff7d6e3ab2531222 | proximo: suite inteira, bateria de selos, prova 12/01 na sombra e junção com a main | onde: app/escala/models.py:57,1052; bin/tests/test_inventario_pessoal_no_commit.sh:54

Os três bloqueios acolhidos na triagem estão sanados por leitura. Permanecem duas ocorrências na fila. A cópia veio sem metadados Git. A identidade do commit e a comparação independente com a main estão [nao verificado]. [nao verificado]

## 1. Dia curto — sanado

Para um dia com horário próprio, sem janela de pausa e com duração global de 60 minutos, a conta resulta em:

| Jornada bruta | Pausa descontada | Jornada líquida |
|---|---:|---:|
| 4h00 | 0 min | 4h00 |
| 4h01 | 15 min | 3h46 |
| 5h00 | 15 min | 4h45 |
| 6h00 | 15 min | 5h45 |
| 6h01 | 60 min | 5h01 |

Fonte da tabela: `app/escala/models.py:10-24,1049-1055`.

A regra respeita uma duração declarada menor que o piso. Uma pausa de 10 minutos em jornada de 5h continua descontando 10 minutos. O horário padrão conserva a duração declarada. `app/escala/models.py:1052-1055`.

A travessia da meia-noite funciona pela mesma geometria. Um dia próprio das 22h às 02h tem 240 minutos brutos e desconto zero. Das 22h às 04h, tem 360 minutos brutos e desconto de até 15 minutos. `app/escala/models.py:770-776,1051-1055`.

**Produção.** Entre os horários apresentados em x_6:

- Tipo 240: recupera 60 minutos na soma semanal.
- Tipo 357: conserva o desconto declarado de 15 minutos.
- Os demais horários explicitamente apresentados acima de 6h conservam o desconto anterior.
- Tipo 382: continua com horas indeterminadas.

`app/escala/models.py:1052-1069`.

Nenhuma soma incorreta foi identificada nos horários apresentados. X_6 contabiliza 15 tipos, mas apresenta somente 12 registros e amostras parciais de algumas grades. A conferência integral dos 15 tipos permanece [nao verificado].

A alteração está localizada em `carga_nominal()`. Seus leitores produtivos são o cadastro, a prévia, o catálogo e o aviso de vínculo. Marcos, células, previsto e motor continuam consultando suas autoridades anteriores. `app/escala/services/cadastro_tipo.py:381,388; app/escala/views_wizard.py:252; app/escala/views.py:172; app/colaboradores/services/vinculo.py:93; app/ponto/management/commands/gerar_celulas.py:90; app/escala/utils.py:2466; app/ponto/motor_calculo_v2.py:1198,2205`.

## 2. Folga conhecida com horas indeterminadas — sanado

Com uma folga conhecida, duas exigidas e minutos indeterminados, o resultado é `fora=True`, `exige_motivo=True`, `medivel=False`. O texto informa simultaneamente a insuficiência de folgas e a impossibilidade de medir as horas. `app/escala/models.py:57-65`.

| Porta | Comportamento | Fonte |
|---|---|---|
| Criar | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Editar jornada | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Filtro | Inclui o tipo | `app/escala/views.py:276-279` |
| Contador | Conta os ativos irregulares | `app/escala/views.py:169-192` |
| Prévia | Exibe texto e exigência de motivo | `app/templates/escala/_wizard_preview.html:5-7` |
| Vincular | Exibe aviso e permite seguir | `app/colaboradores/views_fase.py:53-58; app/colaboradores/services/vinculo.py:183,420` |

Os consumidores utilizam o julgamento e seu texto. A trilha admite `minutos=None`. Não identifiquei quebra ou ocultação causada pela combinação de minutos indeterminados com `fora=True`. `app/templates/escala/_tipos_resultado.html:18-19,44-45,87; app/escala/services/cadastro_tipo.py:396-403`.

O tipo antigo continua dispensado de motivo quando a fotografia da jornada permanece igual. A comparação inclui horários, duração da pausa, dias, folgas, calendário e ciclo. `app/escala/services/cadastro_tipo.py:321-362,392-403`.

Os testes novos cobrem criação, edição, trilha, filtro e contagem. `app/escala/tests/test_carga_do_tipo.py:218-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967`.

A medida fornecida aponta 11 tipos e 10 pessoas atingidas. A igualdade entre a sonda e o filtro efetivamente executado permanece [nao verificado].

## 3. Edição sobre tela velha — fila 1

A triagem é coerente com o mecanismo atual. A trava de linha protege a leitura e a escrita durante a transação. A submissão continua reaplicando os horários recebidos da tela. `app/escala/services/cadastro_tipo.py:208-230,373-385; app/escala/views_wizard.py:21-79`.

A volta não introduz alteração nesse mecanismo, conforme o diff fornecido. A comprovação independente de que o defeito já existe na main permanece [nao verificado].

Mantida na fila `TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA`.

## 4. Fonte na máscara — sanado

A coluna `CargaSemanal.fonte` entrou no mesmo inventário de texto utilizado pela máscara e pelo selo. `bin/sombra_regras_pessoais.py:100`.

A máscara obtém o modelo Django, percorre seus registros pelo `_base_manager`, transforma os campos inventariados e grava as colunas por `bulk_update`. O selo posterior consulta essas mesmas colunas. Portanto, a fonte é alcançada no banco da sombra. `bin/sombra_mascara_pessoal.py:44-65; bin/sombra_selo_pessoal.py:74-80; bin/sombra.sh:397-400`.

A retirada de `fonte` do inventário derruba o novo caso pelos dois caminhos:

- Direto: a fonte sintética permanece legível e provoca saída 1.
- Isolado: o mesmo caso executa sobre as regras da candidata, antes da saída antecipada do ramo isolado.

`bin/tests/test_inventario_pessoal_no_commit.sh:18,38-79; bin/suite_impacto_host.sh:422-448`.

O resultado é determinado por leitura. A execução efetiva dos dois caminhos permanece [nao verificado].

## 5. Retirada de TypeError — conforme

Não identifiquei produtor de cadastro capaz de gerar `TypeError` dentro da soma.

- Os horários escalares são campos tipados e a gravação passa por `full_clean()`. `app/escala/models.py:106-112,984-991`.
- A duração é campo inteiro, e a porta da tela converte a entrada numérica. `app/escala/models.py:166; app/escala/services/cadastro_tipo.py:241-249`.
- Horários do JSON são convertidos em texto antes da interpretação. Valores ilegíveis produzem os erros de conversão tratados pela soma. Estruturas sem `.get()` produzem `AttributeError`, que permanece tratado. `app/escala/models.py:270-297,403-407,1056-1057`.
- A duração consumida pela soma é convertida por `int()`, e os pares de pausa são horários já interpretados. `app/ponto/juiz_batida.py:151-155`.

O teste novo comprova a intenção de propagar um `TypeError` interno. Os casos de cadastro ilegível continuam representados pelos testes anteriores e ampliados. `app/escala/tests/test_carga_do_tipo.py:127-144`.

A antiga ocorrência sobre tratamento de exceções sai da fila. A existência de valores anômalos adicionais em produção permanece [nao verificado].

## 6. Demais mudanças, segunda conta e órfãos

A volta acrescenta a cobertura dos casos curtos, da soma noturna, das folgas indeterminadas, dos horários ilegíveis e da máscara. `app/escala/tests/test_carga_do_tipo.py:36-144,211-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967; bin/tests/test_inventario_pessoal_no_commit.sh:54-67`.

A condição `bruto <= 360` delimita o alcance da decisão da triagem. Os valores do intervalo continuam saindo da tabela única do Art. 71. Nenhuma segunda tabela de pisos foi introduzida. `app/escala/models.py:10-24,1052-1055`.

**Fila 2.** Permanece o segundo par de pausa dentro do horário próprio. A fotografia reconhece os marcos, mas a soma utiliza as pausas devolvidas por `pausas_do_dia()`, que ainda conhece somente o primeiro par do override. `app/escala/services/cadastro_tipo.py:349-361; app/escala/models.py:364-374`.

A triagem informa zero ocorrências entre 409 tipos. [nao verificado].

Nenhum órfão novo foi identificado nos leitores da soma alterada. A certificação integral contra a base permanece [nao verificado].

## 7. Dinheiro

**Nenhuma alteração financeira direta identificada nesta volta.**

A redução da pausa está confinada à soma nominal de cadastro. O motor continua obtendo seus intervalos pelas portas anteriores, e a fábrica continua excluindo a carga semanal da régua entregue ao motor. O leitor direto da folha continua consumindo a cláusula de dobra de feriado. `app/escala/models.py:1049-1055; app/ponto/motor_calculo_v2.py:1198,2205; app/core/regua_cct.py:510; app/folha/export.py:380`.

A igualdade efetiva de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado].

## Próximo

X_5 informa 1.534 testes aprovados, 14 falhas esperadas, RED anterior à cura e dez mutantes mortos. Execução independente [nao verificado]. [nao verificado]

Portões pendentes:

- Suite inteira, bateria de selos e execução do caso da fonte pelos dois caminhos. [nao verificado] [nao verificado]
- Prova de neutralidade financeira nas competências 12 e 01 na sombra. [nao verificado]
- Junção com a main e leitura final com `APROVA-DIFF`. [nao verificado]
- Confirmação da igualdade entre filtro e sonda, das duas medidas exigidas no item (5) do aval e da medida de 05/01. [nao verificado]

**Volta 1 de 2 liberada para os próximos portões.** Permanecem duas ocorrências de fila e nenhum bloqueio identificado nesta releitura. `app/escala/models.py:57-77,1049-1057; bin/sombra_regras_pessoais.py:100`.

## 27/12 02:35 · sessao 755ab320d0e5 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_lista.py:65

## Entrega do lote 3

Construção entregue para as decisões 3.1 a 3.7 e para o coordenador de navegação D1 (`app/templates/chamados/partials/_js_resolver.html:100`).

**Achado T-1:** falta ao contexto um indicador de que o período foi aplicado automaticamente. A view entrega `periodo_abertura` mesmo quando recebeu datas explícitas. O molde distingue os endereços ordinários pelo parâmetro recebido e conserva a origem da abertura durante a navegação. Quando uma data inválida é descartada pelo servidor, o contexto não permite distinguir essa situação com precisão. Campo proposto: `periodo_aplicado_automaticamente`. Sítio: `app/chamados/views_resolver.py:67,283`.

## Decisões e REDs

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| 3.1 | Caixa com rolagem própria e cabeçalho fixo. `app/templates/chamados/resolver.html:47` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.2 / T-2 | Onze colunas, na ordem autorizada, e Chegou e viu em Cobrar. `app/templates/chamados/resolver.html:49` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.3 / T-4 | Período, ver todos, Limpar e histórico do navegador. `app/templates/chamados/resolver.html:17,41`; `app/templates/chamados/partials/_js_resolver.html:156` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.4 / T-6 | Coordenador único de fotografia, indicador e controles desabilitáveis. `app/templates/chamados/partials/_js_resolver.html:23,100` | `app/core/tests/test_smoke_resolver_lista.py:160,218,435` |
| 3.5 | Validação da data completa pelo campo, dentro do intervalo aceito pelo servidor. `app/templates/chamados/resolver.html:18`; `app/templates/chamados/partials/_js_resolver.html:182` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.6 / T-7 | Dados completos do primeiro sobrevivente, inclusive cadastro, resposta, folha, idade e aparelho. `app/templates/chamados/partials/_resolver_pessoa.html:7`; `app/templates/chamados/partials/_js_resolver.html:345` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.7 / T-3 | Número separado do texto da medição de HE e criação de novas pílulas na releitura. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:369` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| T-5 | Busca automática e atualização manual pelo endereço efetivo, com marco assinado. `app/templates/chamados/partials/_js_resolver.html:123` | `app/core/tests/test_smoke_resolver_lista.py:345` |
| D3 | Soma das linhas em páginas sucessivas, incluindo Outros casos. | `app/core/tests/test_smoke_resolver_lista.py:65` |

A largura `hx-view-full` já estava presente nas duas telas da BASE, conforme a emenda do corte LARGURA-CHEIA-VAI-JA. `app/templates/chamados/resolver.html:6`; `app/templates/core/painel_campo.html:6`; `app/docs/CORTES.md:2445,2448`.

A invalidação da abertura pendente reutiliza `fecharDrawer`, que já incrementava `numeroAberturaDrawer`. `app/templates/core/_drawer_generico.html:13,91`.

## Corridas D1

| RED | Prova |
|---|---|
| D1-A | Troca de lado enquanto a atualização manual está retida. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-B | Troca de motivo no mesmo lado enquanto a fotografia automática está retida. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-C | POST gravado com resposta retida, navegação aguardando conclusão. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-D | Troca de plantão com resposta interrompida no socket e filtro solicitado durante o XHR. `app/core/tests/test_smoke_resolver_lista.py:435` |
| D1-E | Tentativa de submissão e navegação concorrentes durante GET explícito. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-F | Abertura atrasada da pessoa aposentada pela troca de recorte. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-G | Erro de releitura antiga entregue depois da instalação de novo recorte. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-H | Falha explícita preservando aviso, endereço, fotografia e gaveta. `app/core/tests/test_smoke_resolver_lista.py:160,345` |
| D1-I | Folga coletiva em segunda página de ver todos, atualização manual pelo marco corrente. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-J | Prova existente da segunda decisão durante busca coletiva, adaptada ao endereço efetivo. `app/core/tests/test_smoke_resolver_portas.py:535` |
| D1-K | Prova existente do fim recalculado, complementada pelo clique no próximo marco da gaveta. `app/core/tests/test_smoke_resolver_portas.py:502`; `app/core/tests/test_smoke_resolver_lista.py:65,345` |

A corrida D1-B foi instrumentada com Motivo. Período, página e busca têm provas próprias de troca e trava. A repetição da corrida com cada um desses controles permanece [nao verificado].

## Motivos de RED na BASE

Queda esperada pela leitura do contraste com a BASE. Execução [nao verificado].

- **65:** tabela com seis colunas, navegação de documento e ausência de caixa limitada.
- **160:** pílula executava navegação nativa e não havia identidade da navegação explícita.
- **218:** navegação não aguardava a conclusão do POST.
- **255:** faltavam as células novas, a atualização completa e a apresentação textual da medição.
- **345:** atualização manual sem preservação do marco efetivo e navegação nativa.
- **435:** mudança do filtro durante XHR não aguardava a resposta da troca.

Todos em `app/core/tests/test_smoke_resolver_lista.py`, nas linhas indicadas. D1-J e a parte automática de D1-K já possuíam as provas na BASE, conforme `app/core/tests/test_smoke_resolver_portas.py:502,535`.

## Mutantes para o Code plantar

Os trechos de origem abaixo pertencem aos arquivos entregues. Morte efetiva dos mutantes [nao verificado].

| Regra | Antes → depois |
|---|---|
| 3.1 — rolagem | `max-height:65vh;max-width:100%;` → `max-width:100%;`. `app/templates/chamados/resolver.html:47` |
| 3.1 — cabeçalho | `position:sticky;top:0;z-index:1;` → `position:static;`. `app/templates/chamados/resolver.html:49` |
| 3.2 — frase | `{{ c.frase }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:65` |
| 3.2 — Resposta | `{{ c.resposta_lista }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:66` |
| 3.3 — marca | `<input type="hidden" name="ver_todos" value="{{ filtros.ver_todos }}">` → linha removida. `app/templates/chamados/resolver.html:17` |
| 3.4 — feedback | `indicador.hidden = !ativo;` → `indicador.hidden = true;`. `app/templates/chamados/partials/_js_resolver.html:28` |
| 3.4 — trava | `controle.disabled = true;` → `controle.disabled = false;`. `app/templates/chamados/partials/_js_resolver.html:41` |
| 3.4 — links | `link.inert = ativo;` → `link.inert = false;`. `app/templates/chamados/partials/_js_resolver.html:49` |
| 3.5 — data | `if (navegando || !form.checkValidity()) return;` → `if (navegando) return;`. `app/templates/chamados/partials/_js_resolver.html:183` |
| 3.6 — recuperação | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| 3.7 — sobrevivente | `data-primeiro-resposta="{{ primeiro.resposta_lista }}"` → `data-primeiro-resposta="{{ primeiro.resposta }}"`. `app/templates/chamados/partials/_resolver_pessoa.html:8` |
| 3.7 — dica | `dica.title = 'Aberto em ' + dados.primeiroAbertura;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:405` |
| 3.8 — texto de HE | `{{ it.numero_texto\|default:it.numero }}` → `{{ it.numero }}` no ramo optativo. `app/templates/core/_barra_gestao.html:67` |
| 3.8 — delta | `pilula.dataset.numero = atual;` → `pilula.dataset.numero = Number(numero.textContent) + delta;`. `app/templates/chamados/partials/_js_resolver.html:376` |
| 3.9 — marco | `const link = pagina.cloneNode();` → `const link = document.createElement('a'); link.href = tela.dataset.urlInicio;`. `app/templates/chamados/partials/_js_resolver.html:337` |
| D1-A/B | `const vigente = () => geracao === geracaoBusca;` → `const vigente = () => true;`. `app/templates/chamados/partials/_js_resolver.html:105` |
| D1-C/D | `if (explicita) while (gravando.size) await new Promise(resolve => liberarBusca.add(resolve));` → linha removida. `app/templates/chamados/partials/_js_resolver.html:120` |
| D1-E | `if (navegando \|\| !secao?.isConnected \|\| (confirmado && (!form.isConnected \|\| !gavetaVisivel(secao)))) return;` → retirar `navegando \|\|`. `app/templates/chamados/partials/_js_resolver.html:568` |
| D1-F | `fecharDrawer();  // também aposenta a abertura pendente` → linha removida. `app/templates/chamados/partials/_js_resolver.html:154` |
| D1-G | `if (recorteLido !== recorte) return;` → linha removida no tratamento de falha. `app/templates/chamados/partials/_js_resolver.html:450` |
| D1-H | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| D1-I | `destino \|\| tela.dataset.urlAtual` → `destino \|\| tela.dataset.urlInicio`. `app/templates/chamados/partials/_js_resolver.html:123` |
| D1-J | `if (versao !== revisao) continue;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:143` |
| D1-K | `if (fim) preencherFim(fim);` → linha removida. `app/templates/chamados/partials/_js_resolver.html:92` |

## Testes antigos alterados [nao verificado]

- `app/core/tests/test_smoke_resolver.py:27` — substituição da captura do submit nativo pela observação das portas reais; em `:302`, ampliação da conferência da linha de HE.
- `app/core/tests/test_smoke_resolver_portas.py:92,122,407,455,502,535,584,956` — instrumento preparado para o endereço efetivo, contador numérico e navegação no mesmo documento.
- `app/core/tests/test_smoke_painel_campo.py:45,82` — conferência da largura e ausência de rolagem lateral.
- `app/chamados/tests/test_resolver_decide.py:383,394,514` — abertura das exceções sem dia em ver todos.
- `app/chamados/tests/test_resolver_atos.py:63,84,199` — mesmo ajuste nas exceções sem dia.
- `app/chamados/tests/test_resolver_lista_autoridades.py:84,199,204` — abertura dessas exceções em ver todos, pela função `comparar`.

## Verificação entregue

- Seis testes novos, com **12 aberturas de navegador previstas**, pelas duas cascas. `app/core/tests/test_smoke_resolver_lista.py:65,160,218,255,345,435`; `app/core/tests/test_smoke_resolver_portas.py:92`.
- AST dos sete arquivos Python alterados e sintaxe V8 do JavaScript de produção e das sondas novas conferidas. `app/templates/chamados/partials/_js_resolver.html:4`; `app/core/tests/test_smoke_resolver_lista.py:21`.
- RED executado, morte dos mutantes, renderização byte a byte dos demais usuários da barra e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html:100, testemunha=app/chamados/views_resolver.py:277 + primeiro enriquecido em :306, RED=app/core/tests/test_smoke_resolver_lista.py:65, quem-mais-le=lista + gaveta + barra compartilhada, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

_7333 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
