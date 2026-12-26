# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 15:48** · publicado em **26/12/2026 15:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 15:48 · sessao ecbb3a89924b · - · - · origem=Ronald (tmux)

Todos os itens da GESTAO-DE-CAMPO-POSTO-GAVETA-SALDO seguem registrados como abertos. A obra original pousou em 25/12, às 19:27, em 602c5ed3e. A ordem é manter uma gaveta, uma porta de gravação e a grade semanal existente. `app/docs/BACKLOG.md:3043-3044`, `app/docs/LEIS.md:746`, `app/docs/CORTES.md:1904-1916`.

| Item | Julgamento e saída | Prova |
|---|---|---|
| 1 | **FECHAR.** Posto inativo é aceito pela porta atual e pela transferência. Zero casos em produção em 25/12. Se surgir caso, cabe validação de cadastro na porta existente. Cruza também arquivo da Central. Teto zero. | `app/colaboradores/views.py:796`, `:824`, `:1626`; `app/docs/BACKLOG.md:3044` |
| 2 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Recusa corretamente o POST e registra o motivo, mas a resposta fica invisível após fechar a gaveta. [nao medido]. Sonda mínima: respostas 409 recebidas após fechamento. Reusar o toast existente. | `app/colaboradores/views.py:776-780`; `app/templates/core/_drawer_generico.html:74-78`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:150-183` |
| 3 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** A busca descarta resposta antiga por número de série, mas a releitura da tabela aplica qualquer resposta. [nao medido]. Sonda: refrescos concorrentes respondidos fora de ordem. | `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-83`, `:241-269` |
| 4 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Cabe aviso simples de termo insuficiente. A busca elimina conectivos e, sem palavras, resta apenas busca de matrícula, que é numérica. [nao medido]. Sonda: buscas compostas exclusivamente por conectivos. Preservar o juiz compartilhado com o chat. | `app/core/busca.py:56-64`, `:137-147`; `app/colaboradores/models.py:302`; `app/colaboradores/views.py:745-756`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:79` |
| 5 | **LISTA AO DP.** Um colaborador, posto 527, em 25/12. A célula indeterminada já recebe “sem escala definida”. O texto explica somente o limite de geração da competência. Cabe aviso na tela existente, sem alterar dados. | `app/docs/BACKLOG.md:3044`; `app/colaboradores/services/gaveta_posto.py:82-95`; `app/templates/colaboradores/partials/_posto_semana.html:17`; `app/docs/LEIS.md:124` |
| 6 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA**, com medição antes de construir. Pertencer aos dois postos durante a semana é correto. O erro potencial é exibir em ambos todas as células, inclusive dias sem vigência naquele posto, contaminando buracos e extras. [nao medido]. Sonda: trocas intrassemanais e células/buracos/extras atribuídos a posto sem vigência naquele dia. A fonte também alimenta chat e propostas. Cruzamento adicional com juiz do turno. | `app/escala/services/semana_do_posto.py:58-86`, `:109-124`, `:137-167`, `:201-224`, `:247-257`; `app/api/views_mensageria.py:2136-2153` |
| 7 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** O filtro universal compara texto em maiúsculas e conserva acentos. [nao medido]. Sonda: buscas com falso negativo exclusivamente por diacrítico. Cura no aplicador existente. | `app/core/views_painel_campo.py:77-105`; `app/core/filtro.py:84-85`, `:200-204` |
| 8 | **FECHAR** até caso medido. Tabela testa somente latitude, a gaveta testa latitude e longitude. Ambas são anuláveis. [nao medido]. Sonda: postos com coordenadas parciais ou zero que recebem estados visuais divergentes. | `app/templates/colaboradores/partials/_postos_tabela.html:23`; `app/templates/colaboradores/partials/painel_posto.html:110`; `app/colaboradores/models.py:264-265` |
| 9 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Já existe teste de fechamento durante gravação seguido de abertura de outro posto. Falta a resposta com a gaveta permanecendo fechada e o clique Abrir da equipe. [nao medido]. Sonda: fechamentos durante POST e falhas ao abrir ficha. Completar os testes junto aos itens 2 e 3. | `app/core/tests/test_smoke_gaveta_do_posto.py:155-175`, `:271-283`; `app/templates/colaboradores/partials/painel_posto.html:61`; `app/templates/core/_drawer_generico.html:95` |

Teto sugerido de uma volta conjunta para ajustes de interface e respectivos testes. Todos cruzam a tela ou gaveta da obra viva Gestão de campo informada no pedido. O item 6 depende de medição e da coordenação dos consumidores da grade. Nenhum ajuste proposto exige escrever dado de escala, vínculo, motor ou competência exportada. Havendo essa necessidade, espera `!` conforme `CLAUDE.md:193-195`, `:255-280` e `app/docs/CORTES.md:1914-1916`.

Nenhuma obra independente abre deste saldo.

## 26/12 15:48 · sessao 35ec8d681d36 · - · - · origem=Ronald (tmux)

### APP-MENSAGENS-AVISOS-SALDO

**V3 — FECHAR.**

- (0) Saldo registrado em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) A produção prepara `dia_da_pergunta` pelo juiz. O dublê fornece `data_evento`, atributo diferente do consumido pelo formulário. `app/chamados/services/fio.py:545`, `app/templates/chamados/partials/_formulario_pergunta.html:15`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:43`. O percurso real tem teste de dia e conversa. `app/chamados/tests/test_avisos.py:154`.
- (2) [nao medido]. Sonda mínima: comparar o cabeçalho renderizado pelo dublê com o da rota real.
- (3) Falta de fidelidade do dublê, corrigível quando o teste for tocado. Dano produtivo [nao verificado]. [nao verificado]
- (4) A correção isolada do dublê não exige mudança no juiz nem em `fio.py`.
- (5) Teto zero para obra independente. Sem `!` para corrigir exclusivamente o teste. `CLAUDE.md:193`, `CLAUDE.md:272`. [nao verificado]

**V4 — JA FAZ.**

- (0) Cobertura de teste pendente em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) Usuário sem colaborador recebe redirecionamento ao dashboard. A resposta renderizada de Avisos recebe `Cache-Control: no-store` e `Pragma: no-cache`. `app/chamados/views.py:642`, `app/chamados/views.py:670`. O caminho sem colaborador retorna antes desses cabeçalhos.
- (2) [nao medido]. Sonda mínima: GET autenticado com e sem colaborador, conferindo status, destino e cabeçalhos.
- (3) Cobertura pode acompanhar futura manutenção da página. Dano produtivo [nao verificado].
- (4) O teste isolado de Avisos não exige mudança nas obras vivas. [nao verificado]
- (5) Teto zero. Sem `!`. `CLAUDE.md:193`, `CLAUDE.md:260`.

**O18 — FECHAR como entrada independente.**

- (0) Registrado em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) Há lacuna na interface. Avisos usa apenas as pendentes, enquanto a partição remete as respondidas vivas ao histórico. A porta existente aceita corrigir pergunta própria viva, inclusive sem cartão. `app/chamados/views.py:652`, `app/chamados/services/pergunta_no_app.py:116`, `app/chamados/views.py:1350`. O teste atual exige que os formulários desapareçam depois do envio. `app/chamados/tests/test_avisos.py:106`.
- (2) [nao medido]. Sonda mínima: respondidas por Avisos sem cartão, ainda vivas, com tentativa de corrigir ou pedido ao DP.
- (3) A porta de correção existe. O admin pode atuar pelos mecanismos existentes, sujeitos às respectivas guardas. `app/chamados/services/acoes_disputa.py:367`. Nenhum caso produtivo dessa impossibilidade foi medido.
- (4) Eventual mudança em `fio.py` ou `acoes_disputa.py` cruzaria CENTRAL-DE-ACAO-GAVETA/LISTA. Uma alteração só na apresentação de Avisos pode ler o histórico existente.
- (5) Teto zero nesta entrada. Se houver caso medido, proposta de duas voltas exclusivamente na apresentação, reutilizando a escrita existente. `app/docs/CORTES.md:1872`, `app/chamados/services/disputa_emissao.py:1636`.

**+5 consultas — FECHAR a otimização independente.**

- (0) Saldo registrado. `app/docs/BACKLOG.md:3039`.
- (1) O caminho já agrupa a consulta de perguntas. Na ausência do veredito conclusivo da célula, C6 chama `classificar_falta`, que dispõe de alimentação opcional em lote. `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/juizes.py:1650`, `app/escala/servico_jornada.py:280`. A atribuição exata das cinco consultas [nao verificado].
- (2) Em 25/12, +5 consultas por pergunta, oito pessoas. `app/docs/BACKLOG.md:3039`. Latência, dias e minutos [nao verificado]. Sonda mínima: perfil SQL de uma e cinco perguntas em dias sem veredito, pela rota real, conferindo igualdade das decisões. O teste existente cobre dias julgados. `app/chamados/tests/test_avisos.py:227`.
- (3) A otimização independente fica abaixo de dez colaboradores, sem dinheiro errado exportado demonstrado. `CLAUDE.md:265`. Se a sondagem revelar dias que demandam decisão do DP, lista ao DP pela saída existente.
- (4) Mudança no juiz da jornada cruza potencialmente DIA-DA-BATIDA-JUIZ-UNICO. `app/chamados/juizes.py:1668`, `app/escala/servico_jornada.py:280`.
- (5) Teto zero. Alimentar a autoridade em lote pode ser uma otimização posterior, preservando o julgamento. `app/docs/LEIS.md:60`, `CLAUDE.md:272`.

| Item | Saída | Motivo | Onde |
|---|---|---|---|
| V3 | FECHAR | Dublê incorreto, percurso real coberto, dano produtivo não provado | `app/chamados/tests/test_avisos.py:154` |
| V4 | JA FAZ | Redirecionamento e cabeçalhos já implementados | `app/chamados/views.py:642`, `app/chamados/views.py:670` |
| O18 | FECHAR | Porta existente, ausência de correção na interface sem impacto medido | `app/chamados/views.py:1350` |
| +5 consultas | FECHAR | Oito pessoas, abaixo do limiar, dano financeiro não demonstrado | `app/docs/BACKLOG.md:3039`, `CLAUDE.md:265` |

Nenhuma obra independente abre entre estes quatro itens.

## 26/12 15:48 · sessao fe8401c2c9af · - · - · origem=Ronald (tmux)

**FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU**

- (0) Aberta desde 24/12. O painel protege a exibição dos atos, mas o escritor permanece incorreto. `app/docs/BACKLOG.md:3037`, `app/core/atos_de_gestao.py:308`, `app/docs/CORTES.md:1813-1817`.
- (1) Remarcar atribui os novos dias a quem agendou, inclusive na auditoria. Cancelar normalmente não registra ato. O cancelamento em lote já registra usuário e identificação do lote em `obs`, além da trilha de rejeição de cada ausência. `app/ferias/views.py:357,618,744`, `app/ferias/services.py:661-674,701-706,711-762`, `app/ponto/services/ausencia.py:767,1649,1764-1772`.
- (2) Em 24/12, 33 linhas posteriores ao agendamento em 120 dias, duas em 12/2026. Pessoas distintas, divergências efetivas de autoria, minutos, cancelamentos sem autoria e exportadas [nao medido]. Sonda mínima: confrontar agendamento, dias derivados e atos contemporâneos comprovados, contar pessoas e dias distintos por competência. `app/docs/BACKLOG.md:3037`.
- (3) LISTA AO DP para conferir os casos de remarcação e medir os cancelamentos comuns. A autoria divergente efetiva e o limiar de abertura ainda [nao verificado]. Lote JA FAZ autoria. `CLAUDE.md:264-272`, `app/ferias/services.py:701-706`.
- (4) HAIKU usa os leitores de férias, mas a autoria pode ser corrigida nas portas existentes sem mudar esses leitores. Gestão de campo já protege sua testemunha. Nenhuma colisão de escritor demonstrada. `app/docs/CORTES.md:1813-1817,2101,2107,2111`.
- (5) Teto proposto de uma volta, se a medida justificar abertura. Apenas autoria prospectiva e trilha. A invalidação atual consulta o juiz dos dias e a guarda da competência, ambos fora da cura. Proibido modificar motor, competências exportadas, escala ou vínculo. `CLAUDE.md:276-281`, `app/docs/LEIS.md:65`, `app/ponto/services/ausencia.py:255-272`, `app/ponto/services/fechamento.py:2173-2180`.

O aval das 20:50 limitava expressamente aquela volta do painel. `app/docs/CORTES.md:1817`.

## 26/12 15:48 · sessao 177f1ebfa829 · - · - · origem=Ronald (tmux)

A obra original está fechada desde 25/12. O saldo continua aberto, com o smoke do Ronald pendente. `app/docs/BACKLOG.md:3046-3047`, `app/docs/CORTES.md:481`.

| Item | Saída proposta | Motivo | Prova |
|---|---|---|---|
| 1 | JA FAZ | Nome já quebra; falta somente teste específico. | `app/templates/chamados/partials/_he_da_central.html:17` |
| 2 | FATIA DE CENTRAL-DE-ACAO-GAVETA | Cabeçalho da tabela sobrepõe título e fechamento da gaveta compartilhada. | `app/static/css/hasner-ponto.css:433-436`, `app/templates/core/_drawer_generico.html:4-7` |
| 3 | OBRA | Texto truncado a 500 px, conforme dado de origem. | `app/templates/chamados/partials/_he_da_central.html:9`, `app/static/css/hasner-ponto.css:411-428` |
| 4 | FECHAR | Rodapé correto; ausência de teste sem dano demonstrado. | `app/templates/chamados/partials/_he_da_central.html:24` |
| 5 | FECHAR | Ocultar contador que falha é comportamento expressamente aprovado. | `app/docs/CORTES.md:1929`, `app/chamados/views.py:848-855` |
| 6 | FECHAR | Comentário impreciso; fallback funciona e tem teste. | `app/templates/chamados/painel_gestao.html:108-126`, `app/chamados/tests/test_atalho_he_na_central.py:388-400` |
| 7 | FECHAR | Gaveta reconta ao abrir; divergência em produção não demonstrada. | `app/chamados/views.py:845-855`, `:874-881` |

Incidência individual dos sete itens [nao medido]. A medida original de 25/12 é de 1686 dias distribuídos em seis linhas, 581 colaboradores e zero minutos alterados, e constitui medida da obra original. `app/docs/BACKLOG.md:3046`, `app/docs/CORTES.md:1925`.

Sondas mínimas, respectivamente: nome longo a 500 px, gaveta rolada com teste de clique no X, cabeçalho a 500 px, rodapé em render com retrato ausente e empresa zerada, frequência de exceções do contador, processo com rota antiga e molde novo, comparação pílula/gaveta após decisão antes do F5. Propostas com base nos caminhos citados acima. [nao verificado]

O item 2 cruza o componente genérico utilizado pela Resolver e pelo posto. `app/templates/chamados/resolver.html:48`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:28`. Registrar na dona, condicionado ao recorte aprovado que preserva a Central. `app/docs/CORTES.md:2054`.

O item 7 compartilha o leitor de HE com a Resolver, e a dona já tem contrato para atualizar suas próprias pílulas após decisão. `app/chamados/views_resolver.py:15`, `:93`, `:116`, `app/docs/CORTES.md:2049`. Todos os itens dispensam mudança de motor, competência exportada, escala e vínculo pelos caminhos examinados.

Para o item 3, teto de uma volta com correção local no cabeçalho e teste Chromium a 500 px usando `app/core/tests/test_smoke_chromium.py:104-114`. Nenhum escritor de negócio, apenas a leitura da gaveta. `app/chamados/views.py:875-881`.

## 26/12 15:48 · sessao 34af3f0daf65 · - · - · origem=Ronald (tmux)

| Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|
| V1 | JA FAZ | Conversa não cobra dia do turno; comportamento deliberado e testado. | app/chamados/juizes.py:346, app/chamados/tests/test_avisos.py:154 |
| F2 | FECHAR | Recusa volta ao DP para revisão; zero casos medidos. | app/ferias/views.py:1010, app/docs/BACKLOG.md:3039 |
| F7 | FECHAR | Custo de 26 ms, sem dano demonstrado; contador exigido. | app/chamados/views.py:715, app/docs/CORTES.md:1875 |
| F8 | JA FAZ | Paginação entregue pela PWA em 25/12. | app/chamados/views.py:625, app/docs/BACKLOG.md:3041 |
| N1 | FECHAR | Retorno GET perde origem; sem caso de produção medido. | app/chamados/views.py:1355, app/docs/BACKLOG.md:3039 |

Nenhuma obra independente abre nestes cinco itens. Teto proposto de zero voltas, segundo CLAUDE.md:260-284. Detalhamento e sondas mínimas encaminhados ao agente principal.

## 26/12 15:45 · sessao b9e0ac4306e8 · PLANO-DE-FOLGAS-RECORTE · sonda · origem=Code

RESUMO: achado | proximo: incorporar a cura na ESCOPO-POR-BASE | onde: app/docs/BACKLOG.md:2946

## 1. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** Defeito estrutural de autorização. O Plano de Folgas exige `ver_escalas`, mas busca todos os vínculos da empresa escolhida. O recorte por posto é opcional e controlado pelo solicitante. `app/escala/views_plano_folgas.py:25-28,37-76`

2. **Quanto afeta?** Na sonda fornecida, de 26/12:
   - 26 contas com `ver_escalas` — 11 DP, 5 supervisão e 10 admin TI.
   - 594 pessoas distribuídas em quatro empresas.
   - **Zero contas com exposição excedente.**
   - **Zero dessas contas afetadas entraram nos últimos 30 dias**, pois o conjunto afetado é vazio. Datas de último acesso das demais contas [nao verificado].
   - Exposição nas outras portas, gravações indevidas anteriores e impacto financeiro [nao verificado].

   A regra dos dez colaboradores trata da medição de impacto de cálculo, em colaboradores, dias e minutos por competência. Não autoriza tolerar furos de permissão. O texto diz que vale para toda abertura, sem excepcionar expressamente segurança. `CLAUDE.md:250-253,263-269`

3. **Cabe em saída existente?** A cura exige aplicar o juiz de visibilidade que já existe. Lista ao DP ou ajuste cadastral não corrige a autorização das portas. `app/colaboradores/mixins.py:238-265`

4. **Depende de juiz em obra?** Sim. **ESCOPO-POR-BASE** está registrada em curso e prevê alterar `get_postos_visiveis`, do qual depende `get_colaboradores_visiveis`. A GESTAO-DE-CAMPO-SUPERVISORES está fechada. HAIKU-OPERADOR-PERGUNTA consome o juiz existente. Outra obra viva alterando diretamente a view ou seu template [nao verificado]. `app/docs/BACKLOG.md:2946,3057,3061`; `app/colaboradores/mixins.py:258-260`; `app/docs/CORTES.md:2101`

5. **Ap​​etite. NAO ABRE como obra independente.** Incorporar uma fatia à ESCOPO-POR-BASE, conforme a PARADA 3. Teto proposto de uma fatia, com até duas voltas. Teto contratado dessa fatia [nao verificado]. `CLAUDE.md:273-282`

## 2. A classe

Todas as rotas abaixo têm prefixo `/escala/`. `app/config/urls.py:27`

### Leitura

| Rota | Função | Exposição e recorte |
|---|---|---|
| `plano-folgas/` | `plano_folgas` | Nomes, postos e folgas do mês. Sem recorte de visibilidade. `app/escala/views_plano_folgas.py:37-76`; `app/templates/escala/plano_folgas.html:74` |
| `tipos/` (HTML e fragmento HTMX) | `lista_tipos_escala` | Pessoas por escala, contagens e busca nominal. Sem recorte de visibilidade. `app/escala/views.py:166-167,267-319`; `app/templates/escala/_tipos_resultado.html:79-110` |
| `tipos/<tid>/colaboradores/` | `colaboradores_por_escala` | JSON de nome, matrícula, empresa e posto. Sem recorte. `app/escala/views.py:357-369` |
| `tipos/<tid>/colaboradores/buscar/` | `escala_buscar_colabs` | JSON de ativos disponíveis para vinculação. Sem recorte. `app/escala/views.py:466-486` |
| `folgas/` | `lista_folga_calendarios` | Nomes e contagem de pessoas vinculadas a cada calendário. Sem recorte. `app/escala/views.py:518-546` |
| `tipos/<tid>/excluir/` | `excluir_tipo_escala` | A mensagem de recusa revela contagens de vínculos ativos e históricos de toda a escala. Sem recorte. `app/escala/views.py:390-410` |

### Gravação

| Rota | Função | Efeito e recorte |
|---|---|---|
| `plano-folgas/toggle/` | `plano_folgas_toggle` | Prévia e confirmação de alteração de folga por ID de vínculo. Sem recorte. `app/escala/views_plano_folgas.py:135-176` |
| `plano-folgas/aplicar/` | `plano_folgas_aplicar` | Prévia e gravação em lote por IDs de vínculos. Sem recorte. `app/escala/views_plano_folgas.py:182-252` |
| `tipos/<tid>/colaboradores/remove/` | `escala_remove_colab` | Encerra vínculo ativo de pessoa indicada no POST. Sem recorte. `app/escala/views.py:490-514` |
| `folgas/<cid>/aplicar/` | `aplicar_folga_calendario` | Troca calendário, materializa folgas e relavra células de todos os vínculos ativos do tipo. Sem recorte. `app/escala/views.py:610-659` |
| `folgas/<cid>/editar/` | `editar_folga_calendario` | Alteração do calendário compartilhado e sincronização das fotos futuras de todos os vínculos associados. Sem recorte. `app/escala/views.py:550-596`; `app/escala/folgas.py:799-829` |
| `tipos/<tid>/wizard/salvar/` | `wizard_salvar` | Alteração do template compartilhado, com regeneração de células atuais e futuras dos seus vínculos. Sem recorte. `app/escala/views_wizard.py:97-120`; `app/escala/services/cadastro_tipo.py:309-373` |

### Portas com outra autorização

- `cadastro-x-realidade/` e `cadastro-x-realidade/?formato=pdf` — `cadastro_x_realidade`. Lista e PDF sem recorte por colaborador. Exigem a ação singular `ver_escala`, diferente da ação investigada. `app/escala/views.py:23,747-772`; `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8`
- `tipos/propostas-limbo.pdf` — `propostas_limbo_pdf`. Redireciona para Cadastro x Realidade. `app/escala/views.py:662-672`
- As três ações de régua e aplicação de proposta usam `_is_gestor`, com alcance também superior ao juiz de visibilidade. `app/escala/views.py:675-744`; `app/chamados/views.py:41-44`

As demais portas de busca, cópia, criação e prévia de templates operam sobre definições de escala e calendário. `app/escala/views.py:375-387,419-464`; `app/escala/views_wizard.py:64-95,136-200,225-269`; `app/escala/services/cadastro_tipo.py:391-412`

## 3. Há lei autorizando visão da empresa inteira?

**Não encontrei** nos quatro documentos pedidos nem nos comentários pesquisados. [nao verificado] quanto a eventual corte fora da cópia.

O código distingue expressamente a ação permitida do universo de pessoas visíveis. Supervisão vê as empresas dos seus setores. Supervisor de posto vê somente os colaboradores dos seus postos. `app/colaboradores/mixins.py:238-265,322-349`

O corte HAIKU-OPERADOR-PERGUNTA confirma essa composição expressamente para `ver_escalas`. `app/docs/CORTES.md:2101`; `app/docs/LEIS.md:756`

## 4. Cura na origem

- Usar `get_colaboradores_visiveis` como fonte única do recorte por ator nas portas de escala. `app/colaboradores/mixins.py:238-265`
- Aplicá-lo antes da busca, agregação, montagem de fragmentos e PDF.
- Resolver IDs de gravação pelo mesmo universo autorizado, inclusive na confirmação.
- Nas alterações compartilhadas, recusar o ato se houver vínculos fora do universo autorizado, preservando a propagação integral.
- DP, admin e supervisão mantêm os resultados quando já possuem visibilidade integral. `app/colaboradores/mixins.py:248-260`
- **RED leitura:** supervisor de um posto recebe somente nomes do seu posto, inclusive no JSON e HTMX.
- **RED gravação:** tentativa de alterar folga ou vínculo de pessoa de outro posto é recusada, sem alteração persistida.
- **RED lote:** incluir vínculo invisível em lote ou template compartilhado deve impedir a gravação indevida.

Desenho proposto, execução dos RED [nao verificado].

## 5. Perguntas de lei para Ronald

**Zero.** O juiz de visibilidade existente e o corte HAIKU já determinam o recorte. `app/colaboradores/mixins.py:238-265`; `app/docs/CORTES.md:2101`

## 26/12 15:44 · sessao d5d10988292e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes, prova na VM e verificador | onde: bin/tentativa.py:135

## Cura entregue

- O pai guarda o código da primeira leitura do PID da porta e espera todos os descendentes. O marcador `None` permite preservar inclusive uma saída real 90. `bin/tentativa.py:124–137`
- C20 cobre a reutilização do PID, o esgotamento das leituras, as saídas 0, 3, 75 e 90, KILL e ausência de leitura da porta. `bin/tests/test_tentativa.sh:282–299`
- C7 ganhou a prova adicional de saída 1, estado vermelho e fim cru `exit-code/exited/1`. `bin/tests/test_tentativa.sh:199–204`
- A linha de dispensados foi preservada. `bin/tests/test_tentativa.sh:304`

**`wc -l` medido**

| Arquivo | Base | Entrega | Teto |
|---|---:|---:|---:|
| bin/tentativa.py:221 | 220 | 221 | 225 |
| bin/tests/test_tentativa.sh:310 | 290 | 310 | 310 |

`git diff --check` retornou 0. O diff contém somente os dois arquivos autorizados.

## RED e execução local

Na BASE `b60bd3341`, com o teste novo:

```text
VERMELHO C20: rc esperado 1, veio 0
```

Na cura, rc 0 em 6,543 segundos:

```text
VERDE C10 [nao verificado]
VERDE C12 [nao verificado]
VERDE C14 [nao verificado]
VERDE C15 [nao verificado]
VERDE C19 [nao verificado]
VERDE C20 [nao verificado]
DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 C16 C17 C18 por falta do systemd do usuario (rodam na prova da VM)
```

`bin/tests/test_tentativa.sh:282–310`

Os 14 casos dispensados, inclusive a ampliação de C7, o teto de 53 segundos com barramento, a suite inteira e o pouso estão [nao verificado]. [nao verificado]

## Mutantes

Resultados observados localmente:

| Mutante | Caso | Resultado |
|---|---|---|
| M1 | C14 | resultado deu verde | [nao verificado]
| M2 | C14 | forma deu verde | [nao verificado]
| M3 | C14 | codigo deu verde | [nao verificado]
| N1 | C14 | orfa deu verde | [nao verificado]
| N2 | C14 | campo-duplicado deu verde | [nao verificado]
| N3 | C14 | abriu-duplicada deu verde | [nao verificado]
| P3 | C19 | rc esperado 75, veio 90 |
| P6 | C19 | rc esperado 1, veio 0 |
| P7 | C20 | rc esperado 1, veio 0 |

Todos os resultados acima deram vermelho no caso indicado. `bin/tests/test_tentativa.sh:116–122,263–299`

M5 passou em C10 no isolamento e falhou posteriormente por ausência de barramento. Sua mordida depende da execução na VM [nao verificado]. M4, M6, M7, M8, M9, P1, P2, P4 e P5 [nao verificado]. [nao verificado]

### Aplicabilidade

Conferi com `git apply --check` sobre a cópia curada:

- M1, M4, M5, M7, M8, N1, N2, N3, P1 e P2 aplicam literalmente como fornecidos em x_3.
- M2, M3, M6 e M9 falham na BASE e na cura por contexto desatualizado. Seus patches ajustados estão abaixo.
- P3, P4, P5, P6 e P7 também passaram no `git apply --check`. `bin/tentativa.py:124–137`

O x_3 fornecido contém 18 mutantes anteriores. Os outros seis mencionados no aval estão [nao verificado].

### P3 — descarta o Popen — C19

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -124,7 +124,7 @@
 def pai(comando):
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
-    porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
+    porta_pid = subprocess.Popen(comando).pid
     codigo = None
     while True:
         try:
@@ -132,7 +132,7 @@
         except ChildProcessError:
             return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
-        if pid == porta.pid and codigo is None:
+        if pid == porta_pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

### P4 — retorna antes de colher os descendentes — C16

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -134,7 +134,7 @@
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
         if pid == porta.pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
-            codigo = codigo if codigo >= 0 else 128 - codigo
+            return codigo if codigo >= 0 else 128 - codigo
 
 def lanca(args):
     if (RAIZ / '.git').is_file():
```

### P5 — remove a adoção dos órfãos — C16

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -122,8 +122,6 @@
 
 
 def pai(comando):
-    if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
-        return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
     codigo = None
     while True:
```

### P6 — devolve zero incondicionalmente — C19

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -130,7 +130,7 @@
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
+            return 0  # so volta quando nenhum descendente sobrou
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
         if pid == porta.pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
```

### P7 — remove a trava da primeira leitura — C20

Este patch repõe exatamente o código da BASE. O RED foi reproduzido com esse conteúdo. `bin/tentativa.py:125–137`

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -125,14 +125,13 @@
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
-    codigo = None
+    codigo = 90
     while True:
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
-        # O PID da porta pode ser reutilizado depois que o pai a colheu.
-        if pid == porta.pid and codigo is None:
+            return codigo  # so volta quando nenhum descendente sobrou
+        if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

### Ajustes de contexto dos mutantes anteriores

M2 — ignora a forma — C14.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -72,7 +72,7 @@
 
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
 def ambiente_systemd():
     return {'XDG_RUNTIME_DIR': f'/run/user/{os.getuid()}', **os.environ}
```

M3 — ignora o código de saída — C14.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -72,7 +72,7 @@
 
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and fechou[0]['forma'] == 'exited')
 
 def ambiente_systemd():
     return {'XDG_RUNTIME_DIR': f'/run/user/{os.getuid()}', **os.environ}
```

M6 — devolve o código do cliente — C2.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -151,7 +151,7 @@
     pasta = Path(args.pasta).resolve()
     gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
@@ -161,12 +161,7 @@
         f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
         '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
-    _, fechamentos, integro = le(tentativa)
-    if verde(fechamentos, integro): [nao verificado]
-        return 0
-    codigo = codigo_saida(fechamentos, integro)
-    print(f'{tentativa}: fim sem verde (rc {codigo})', file=sys.stderr) [nao verificado]
-    return codigo
+    return cliente.returncode
 
 
 def valida(expressao):
```

M9 — expõe argumentos na descrição — C11.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -153,7 +153,7 @@
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
     subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
-        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
+        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo} ' + ' '.join(args.argumentos[1:]),
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
```

## Quem mais lê

- Escritor do registro e leitores internos. `bin/tentativa.py:16,32–44,83–121, release 164`
- Leitor externo do registro confirmado pelo censo literal e C15. `bin/tests/test_tentativa.sh:34,123–145`
- Coletor da linha `DISPENSADOS`. `bin/suite_impacto_host.sh:75–79`
- Teste do coletor com selo sintético. `bin/tests/test_suite_impacto.py:761–789`

LEI-AKITA: origem=bin/tentativa.py:124–137, testemunha=primeira leitura de waitpid, RED=bin/tests/test_tentativa.sh:282–299, quem-mais-le=censo acima, juizes novos=0, padrao=n/a (instrumento).

Entrega da construção concluída. Certificação pelo Code e pelo opus verificador [nao verificado].

## 26/12 15:43 · sessao af6721afad37 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os oito RED e encaminhar ao opus verificador | onde: app/chamados/services/fio.py:850

- **C-1:** Imports locais restaurados, inclusive os exclusivos de `estado_primeiro`. Mutante: devolver os imports ao topo. `app/chamados/services/fio.py:918,945,977,1028,1055,1142`.
- **C-2:** Imports de `ponto` adiados para as funções consumidoras. Mutante: subir os três imports ao topo. `app/chamados/services/resolver_he.py:23,100`.
- **C-3:** Marcador inválido reinicia explicitamente a lista. Mutante: restaurar o `pass`. `app/chamados/views_resolver.py:155`.
- **C-4:** Recuo do E08 corrigido nos dois campos, com correspondência textual confirmada por AST. Mutante: restaurar o recuo anterior. `app/chamados/tests/e4b_c12_sitios.json:441`, `app/chamados/services/fio.py:1151`.
- **C-5:** Varredura sem outro achado novo. Os dois `except-pass` preexistentes em `app/colaboradores/views.py:1380,2399` já constam da exceção contratual em `app/ponto/tests/test_contract_no_except_pass.py:24`.

Suite e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 26/12 15:38 · sessao b2c6bbfc8861 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | commit e12e24cc89701ec8307de8f0da2f806cda3c1276 | proximo: encerrar a obra e devolver ao Ronald, conforme o teto do aval | onde: app/docs/CORTES.md:2105

## 1. Bloqueios que permanecem

A classificação segue o PRINCÍPIO 7b, considerando regressão, permissão, integridade dos dados e entrega obrigatória. `CLAUDE.md:161-179`.

### B01 — Permissão pelo roteamento e desempate

**Classe: bloqueio de permissão. Curado em parte.**

A permissão agora antecede a busca no desempate, e os candidatos são cruzados com a visibilidade vigente. A cura desse percurso foi na origem. `app/core/views_ia.py:950-961`.

Permanece um escape pela própria porta de desempate:

1. O usuário recebe dois candidatos.
2. Um deles deixa de estar no seu universo visível.
3. O usuário responde com o nome completo ou CPF desse candidato.
4. A busca restrita devolve zero. A função retorna `None` e a pergunta segue para o serviço geral.

`app/core/views_ia.py:971-974,1016-1019,1047-1054`.

A mensagem sem assunto explícito pode seguir para a busca global pela credencial da mensageria. Essa busca ocorre antes da montagem da resposta e sem a identidade do administrador. `mensageria/nucleo/views.py:145-153`; `mensageria/nucleo/ferramentas.py:648-668,676-705`; `app/api/views_mensageria.py:1029-1039`.

O mesmo risco existe no reconhecimento inicial. A precedência da lista usa `_ASSUNTO_DA_PESSOA`, que exclui escala e os termos gerais de colaborador. Uma frase como “relatório de escalas do Ponto Azul” encontra `ponto` e pode seguir ao chat geral. `mensageria/nucleo/catalogo.py:25-48,173-186`.

Também permanecem nomes válidos de duas letras excluídos pelo roteador, como `Vi`. O leitor oficial admite palavras de duas letras. `mensageria/nucleo/catalogo.py:67-69,106-111`; `app/core/busca.py:63-64,143-153`.

**Testes:** a consulta por número e a busca nominal restrita estão cobertas. A escolha nominal fora da visibilidade seguida pela API geral ficou descoberta. O teste da pergunta nova utiliza um serviço falso que devolve diretamente uma resposta. `app/core/tests/test_ia_catalogo_chat.py:205-229,258-265,615-643`.

**Destino:** Ronald. Incidência em produção [nao verificado].

### B02 — Navegador e histórico do chat anterior

**Classe: bloqueio de regressão. Curado em parte.**

O servidor marca corretamente as respostas do catálogo como transitórias, e a tela respeita essa marca. A restauração voltou a ser imediata. `app/core/views_ia.py:942-943`; `app/templates/core/_copiloto.html:155-163,227-234`.

A comparação com a base revela uma regressão que o acerto W-1 deixou passar.

- Na base, a pergunta é guardada imediatamente ao enviar.
- Na versão atual, a pergunta só entra no armazenamento depois de uma resposta válida e persistível.
- Se o usuário trocar de página enquanto a resposta normal estiver pendente, perde a pergunta que acabou de enviar.

`07a8a401:app/templates/core/_copiloto.html:142-173`; `app/templates/core/_copiloto.html:214-231`.

O próprio teste novo cristaliza essa diferença ao exigir que o armazenamento continue com o conteúdo anterior enquanto a pergunta nova está pendente. `app/core/tests/test_smoke_clique_ia_perguntar.py:272-311`.

Os erros de conexão do chat anterior também deixaram de ficar no histórico persistente. Na base, o `catch` gravava a bolha. Agora ela é transitória. `07a8a401:app/templates/core/_copiloto.html:188-189`; `app/templates/core/_copiloto.html:234`.

**Destino:** Ronald. A proteção do catálogo funciona, mas a preservação integral do histórico anterior ficou incompleta.

### B04 — Auditoria das recusas de arquivo

**Classe: bloqueio de entrega obrigatória. Curado em parte.**

As novas auditorias de demora, indisponibilidade, envelope inválido, falha do interpretador e ausência de permissão foram centralizadas corretamente no escritor estrito. `app/core/views_ia.py:994-997,1055-1082`; `app/core/ia_catalogo.py:891-907,937-978`.

A recusa de um arquivo conhecido, quando o usuário perde **todas** as ações, conserva os parâmetros guardados. O formato inválido também recebe esse tratamento. `app/relatorios/views.py:1553-1571`.

Entretanto, se perder `ver_ausencias` e conservar `ver_cadastro`, passa pela porta geral da IA e chega a `consultar`. Nessa função, o filtro cadastral guardado por nome é convertido em `None` para auditoria, antes de qualquer busca, e a permissão faltante encerra o percurso. Perde-se um parâmetro conhecido do pedido.

`app/relatorios/views.py:1573-1577`; `app/core/ia_catalogo.py:916-935,1020-1034`.

**Testes:** `test_acao_retirada_antes_do_clique` exercita exatamente a perda parcial de permissão, porém confere somente saída e ação faltante. A prova dos parâmetros completos está concentrada na perda total de permissões. `app/core/tests/test_ia_catalogo_arquivo.py:181-201,534-560`.

**Destino:** Ronald.

### B05 — Ausência aberta e arquivo baixado depois

**Classe: bloqueio de consistência da entrega. Curado em parte.**

A frase principal agora declara quantos afastamentos estão abertos e até quando foram contados. O período corrente deixa de contar dias futuros. `app/core/ia_catalogo.py:238-242,283-287`.

A consulta e o arquivo ainda podem apresentar números diferentes, com o mesmo banco e os mesmos parâmetros, exclusivamente pela mudança do dia.

O dia da resposta é guardado na sessão, mas seu aproveitamento na leitura é exclusivo da escala sem período. A ausência usa o dia atual do clique. `app/core/views_ia.py:920-926`; `app/relatorios/views.py:1554-1557,1574-1575`; `app/core/ia_catalogo.py:1128-1131`.

Exemplo deduzido diretamente do código: um afastamento aberto contado até 26/12 em uma consulta sem período ganha mais um dia no arquivo baixado em 27/12. Nenhuma alteração cadastral é necessária. `app/core/ia_catalogo.py:241-242`.

A revalidação das permissões e dos dados no clique continua necessária. O problema é a alteração implícita da referência temporal da conta. O teste equivalente da escala já preserva essa referência. `app/core/tests/test_ia_catalogo_arquivo.py:213-222,430-447`.

**Testes:** os arquivos de ausência aberta são conferidos no mesmo dia. Falta a prova atravessando a mudança de data. `app/core/tests/test_ia_catalogo_arquivo.py:144-163,573-587`.

**Destino:** Ronald.

### B07 — Regressão de uma troca de escala

**Classe: bloqueio de regressão de ação existente. Curado em parte.**

O caso `passou_de_44h` recuperou a resposta anterior, e os novos termos de relatório foram incorporados. `app/core/views_ia.py:1095-1098`; `app/core/tests/test_ia_catalogo_chat.py:132-144,546-555`.

A nova condição de relatório quebra uma frase de ação reconhecida pela base:

> passa para a escala 12x36 do João, o arquivo está anexado

A base declara expressamente `passa para a escala` como gatilho de troca e aceita `passa ` como verbo de ação. `07a8a401:app/core/intake.py:155-171,191-209`.

Na versão atual, `pede_relatorio` encontra `arquivo` e exclui `passa` dos verbos que preservariam a ação. Retorna verdadeiro, e `intencao_da_frase` devolve `None`. A frase escapa da ação de troca. `app/core/intake.py:212-239`.

O roteador da mensageria encontra escala e pedido de arquivo, encaminhando ao catálogo. `mensageria/nucleo/catalogo.py:25-29,181-186`.

**Teste:** `test_todos_os_verbos_de_acao_com_anexo` aceita expressamente `passa` como palavra compartilhada. A única prova pela porta completa usa `Troque`. A classe de ações que a base reconhecia por `passa para a escala` ficou descoberta. `app/core/tests/test_ia_catalogo_chat.py:557-569`.

**Destino:** Ronald.

### B10 — Link do conselho de escala

**Classe: bloqueio de permissão. Curado em parte.**

A volta corrigiu a identidade do vínculo analisado, o mês de referência e a mensagem dirigida a quem pode editar. O teste passou a abrir o destino efetivo e encontrar a escala anterior. `app/core/ia_catalogo.py:504-525`; `app/core/tests/test_ia_catalogo.py:1399-1447`.

O novo destino, porém, recebe a empresa inteira. A tela do plano de folgas:

- Exige `ver_escalas`.
- Busca todos os vínculos do mês daquela empresa.
- Renderiza todas as linhas no HTML, marcando as demais como `hidden`.

`app/escala/views_plano_folgas.py:25-54,61-82`; `app/templates/escala/plano_folgas.html:68-88`.

Um supervisor restrito a determinados postos pode consultar legitimamente uma pessoa do seu posto e receber, pelo link do catálogo, o HTML com pessoas de outros postos da empresa. Seu universo oficial é restrito pelos postos visíveis. `app/colaboradores/mixins.py:238-262`.

O teste usa um usuário `is_staff=True` sem perfil restritivo, que pela compatibilidade do sistema recebe o perfil DP/RH. Portanto, demonstra a abertura do vínculo histórico, mas não a preservação do recorte de pessoas. `app/core/tests/test_ia_catalogo.py:1406-1425`; `app/colaboradores/mixins.py:154-176`.

**Destino:** Ronald. O destino já existia, mas a obra passou a oferecê-lo diretamente dentro de uma consulta com recorte obrigatório. [nao verificado]

### B13 — Falso acerto no exame

**Classe: bloqueio de integridade do julgamento. Curado em parte.**

As saídas desconhecidas, os assuntos em caixa incorreta e os rótulos inventados deixaram de ser aceitos. A validade do veredito passou a depender da lista declarada. `eval/juiz.py:25-40,270-286`.

Permanece um falso acerto demonstrável no próprio caso golden do relatório de duas pessoas.

O período esperado contém:

```json
{"inicio_dia": 13, "fim_dia": 22}
```

`eval/golden.py:14-18`.

O período abaixo passa pela conferência do juiz:

```json
{"inicio_dia": 13.0, "fim_dia": 22.0}
```

O juiz compara os dicionários por igualdade, que em Python considera iguais esses inteiros e floats. O core exige explicitamente `type(v) is int`, recusando o pedido. `eval/juiz.py:252-253,282`; `app/core/ia_catalogo.py:63-67`.

Além disso, a identificação de uma pergunta antiga encaminhada indevidamente ao catálogo depende da presença de `pedido`. Uma resposta marcada `catalogo=True`, mas sem pedido devido à falha do interpretador, escapa dessa classificação determinística. `eval/juiz.py:303-309`; `mensageria/nucleo/catalogo.py:264-267`.

**Testes:** cobrem o tipo externo do período, mas deixam seus valores internos sem essa prova. `eval/test_catalogo.py:76-96,111-125`.

**Destino:** Ronald.

---

## 2. Censo dos bloqueios e itens de fila anteriores

Os sete bloqueios acima contabilizam as causas ainda abertas. O saldo de B06 integra a falha de reconhecimento de pessoa de B01.

| Item de x_2 | Veredito | Produção e teste | [nao verificado]
|---|---|---|
| B01 — Permissão | **Curado em parte.** | `app/core/views_ia.py:950-974`; `app/core/tests/test_ia_catalogo_chat.py:615-643`. |
| B02 — Navegador | **Curado em parte.** Transitoriedade correta, regressão do histórico. | `app/templates/core/_copiloto.html:214-234`; `app/core/tests/test_smoke_clique_ia_perguntar.py:272-311,426`. |
| B03 — CPF e texto livre | **Curado na origem.** Canonização e referências do CPF ambíguo. | `app/core/ia_catalogo.py:981-986,1040-1053,1101-1115`; `app/core/tests/test_ia_catalogo_chat.py:704-748,791-802`. |
| B04 — Auditoria | **Curado em parte.** | `app/core/views_ia.py:1055-1082`; `app/core/tests/test_ia_catalogo_chat.py:645-703`; ressalva acima. |
| B05 — Ausência aberta | **Curado em parte.** Conta e declaração corretas no mesmo dia. | `app/core/ia_catalogo.py:238-287`; `app/core/tests/test_ia_catalogo_arquivo.py:573-587`. |
| B06 — Continuidade | **Curado em parte.** Novembro sozinho e Li funcionam. A exclusão de outros nomes curtos permanece. | `mensageria/nucleo/catalogo.py:106-111,155-198`; `mensageria/nucleo/tests/test_catalogo.py:129-147,322-331`. |
| B07 — Ordem e ações | **Curado em parte.** | `app/core/intake.py:212-239`; `app/core/tests/test_ia_catalogo_chat.py:546-569`. |
| B10 — Conselho | **Curado em parte.** Vínculo certo, recorte do destino incompleto. | `app/core/ia_catalogo.py:504-525`; `app/core/tests/test_ia_catalogo.py:1399-1447`. |
| B12 — Pedido malformado | **Curado na origem**, quanto aos contraexemplos anteriores. | `app/core/ia_catalogo.py:850-867`; `mensageria/nucleo/catalogo.py:211-223`; `app/core/tests/test_ia_catalogo_chat.py:749-758`; `mensageria/nucleo/tests/test_catalogo.py:281-292`. |
| B13 — Exame | **Curado em parte.** | `eval/juiz.py:270-286`; `eval/test_catalogo.py:89-96,146-154`. |
| B14 — Rejulgamento | **Curado na origem.** Trava, fusão dos vereditos e publicação atômica. | `eval/juiz.py:43-63,435`; `eval/test_catalogo.py:160-184`. |
| F02 — Carregamento de escala | **Fila.** Permanece a composição repetida dos carregadores oficiais. | `app/core/ia_catalogo.py:383-392`; `app/escala/alimentacao.py:350-374`. |
| F03 — Avisos órfãos de saldo | **Curado.** A projeção redundante saiu. | `app/core/ia_catalogo.py:331-336`; `app/core/tests/test_ia_catalogo_chat.py:777-789`. |

B08, B09 e B11 continuam com as respectivas curas anteriores preservadas. As provas estão em `app/core/tests/test_ia_catalogo.py:409,457,1344,1365` e `app/core/tests/test_ia_catalogo_arquivo.py:296,319,341,351,384`.

**Destino de F02:** esmeril, conforme o contrato x_3. `CLAUDE.md:173-174`.

## 3. Comparação com o chat de produção da base

Consegui consultar os objetos Git da base indicada no repositório local. A cópia de trabalho entregue para verificação não possui `.git`. A identidade independente de cada arquivo da cópia com o objeto Git está [nao verificado].

| Percurso | Resultado da comparação |
|---|---|
| Fila, hora, HE, folha | As respostas normais do caminho anterior conservam seu envelope. A exceção de `capacidade_ausente` ganhou a condição correta para 44h. `app/core/views_ia.py:1094-1102`; `eval/test_catalogo.py:46-49`. |
| Lançar, corrigir, agendar e cobrar | A porta existente continua sendo utilizada quando a intenção é reconhecida. `app/core/views_ia.py:317-336,1020-1046`. |
| Trocar escala e anexo | Regressão concreta descrita em B07. |
| Desempatar ação anterior | Continua usando a busca anterior à obra. O desempate novo do catálogo tem a proteção parcial descrita em B01. `app/core/views_ia.py:338-370,946-980`. |
| Permissão geral da IA | A união das permissões existentes continua derivada do mapa original. `app/core/ia_acoes.py:29-51,76-82`. |
| Histórico guardado | Regressão concreta descrita em B02. |
| Auditoria | Pergunta normal respondida pelo serviço anterior segue sem linha nova. Demora, indisponibilidade e ausência de permissão ganharam as linhas previstas em V-2. `app/core/views_ia.py:994-997,1055-1102`; `app/core/tests/test_ia_catalogo_chat.py:645-703`. |

As respostas reais do modelo e a incidência dessas diferenças nas conversas humanas de produção estão [nao verificado].

## 4. O que fica guardado

| Destino | Veredito |
|---|---|
| Navegador | Consultas marcadas como transitórias ficam no fio aberto. Respostas do chat geral continuam podendo guardar pergunta inteira, nome, CPF e texto médico. `app/templates/core/_copiloto.html:166-172,214-234`. |
| Sessão | Pessoas resolvidas ficam pelo nome cadastral e referência. CPF ambíguo fica pelas referências autorizadas. Filtros reconhecidos ficam pelo nome cadastral ou ID. Períodos ficam absolutos. `app/core/ia_catalogo.py:981-986,1040-1053,1101-1115`; `app/core/views_ia.py:908-933`. |
| Auditoria | Guarda autor, referências, assunto, parâmetros e motivo. A falha de conservação de parâmetro na recusa parcial está em B04. `app/core/ia_catalogo.py:891-907,916-978`. |
| Diário | Guarda a pergunta com a máscara existente de CPF e os assuntos reconhecidos. Nome e texto livre da pergunta continuam possíveis. A resposta registrada pelo catálogo contém somente os assuntos. `mensageria/nucleo/diario.py:68-77,129-145`; `mensageria/nucleo/catalogo.py:258-263`. |
| Modelo | Recebe a pergunta original e o pedido anterior canônico. O conteúdo das linhas consultadas pelo core fica fora desse percurso. `mensageria/nucleo/catalogo.py:200-209,257`; `app/core/ia_catalogo.py:1124-1133`. |
| Log | A falha de transporte registra classe da exceção e duração. O diário registra exceções de gravação com `exc_info=True`. O conteúdo efetivamente gravado nos logs está [nao verificado]. `app/core/views_ia.py:1057-1058`; `mensageria/nucleo/diario.py:143-145`. |

A comparação com a base confirmou que `hxIaFio` guardava objetos `{q,t,c}` e que a sessão mantinha a proposta e a ação em curso. `07a8a401:app/templates/core/_copiloto.html:141-156`; `07a8a401:app/core/views_ia.py:93,225`.

Assim, a retirada da limpeza de consultas antigas do navegador é correta diante do dado fornecido de que nenhuma versão desta obra foi ao ar. A inexistência desses estados em produção foi informada em x_3. Conferência direta de produção [nao verificado].

### Auditoria estrita

Quando `observ.evento` falha com `estrito=True`, a exceção propaga e a resposta ou o arquivo deixam de sair. `app/core/observ.py:94-110`; `app/core/tests/test_ia_catalogo_chat.py:679-703`; `app/core/tests/test_ia_catalogo_arquivo.py:397-404`.

No navegador, uma resposta HTTP de erro é convertida na mensagem genérica de falha do assistente. Para a recusa inicial HTTP 403, vale o mesmo tratamento. `app/templates/core/_copiloto.html:224-234`. O resultado HTTP efetivo da falha inesperada em produção está [nao verificado].

A auditoria tem um escritor central. As fronteiras cobertas conferem o incremento de uma linha por tentativa. `app/core/ia_catalogo.py:891-907`; `app/core/tests/test_ia_catalogo_chat.py:645-677`.

## 5. Ausências abertas e filtros

### A conta

Considerando um afastamento aberto iniciado em 15/11 e a consulta realizada em 26/12, o funcionamento deduzido é:

| Período pedido | Dias no período | Declaração |
|---|---:|---|
| 01/12 a 20/12 | 20 | Até o fim do período. |
| 01/12 a 31/12 | 26 | Até hoje. |
| Janeiro futuro | 0 | Até hoje. |
| Sem período | 42 | Histórico transcorrido até hoje. |

`app/core/ia_catalogo.py:190-192,238-242,283-287`; `app/ponto/turnos.py:2927-2944`.

A raiz aberta permanece elegível em uma janela futura pelo leitor oficial de vigência. Por isso pode aparecer como um lançamento com zero dias transcorridos naquela janela. `app/ponto/turnos.py:3473-3520`.

Texto, lista, PDF e CSV consomem a mesma projeção da consulta. A ressalva da mudança de dia está em B05. `app/core/ia_catalogo.py:771-793,806-821`; `app/relatorios/views.py:1574-1583`.

### Filtros

| Entrada | Comportamento |
|---|---|
| Nulo | Recusa antes da leitura de pessoas. `app/core/ia_catalogo.py:850-867`; `app/core/tests/test_ia_catalogo_chat.py:749-758`. |
| Desconhecido | Recusa. O texto arbitrário do filtro não fica na sessão. `app/core/ia_catalogo.py:1035-1053`. |
| Cadastro existente fora da visibilidade | Mesma recusa por ausência no universo visível. `app/core/ia_catalogo.py:1040-1051`; `app/core/tests/test_ia_catalogo_chat.py:767-775`. |
| Nome com maiúsculas ou espaços externos | Busca `iexact` após `strip`, guardando nome cadastral. `app/core/ia_catalogo.py:1044-1053`; `app/core/tests/test_ia_catalogo_chat.py:715-748`. |
| Dois cadastros de posto, praça ou empresa com o mesmo nome | O filtro alcança a união dos cadastros homônimos dentro da visibilidade. A auditoria registra os respectivos IDs. `app/core/ia_catalogo.py:1045-1053`. |
| Duas pessoas com mesmo nome | Pede escolha e conserva o restante do pedido. Ressalvas de permissão e reconhecimento em B01 e B06. `app/core/ia_catalogo.py:1072-1115`; `app/core/tests/test_ia_catalogo.py:115-134`. |

O caso de dois locais homônimos permanece sem prova específica identificada. [nao verificado].

## 6. Segunda regra, mensageria e exame

A leitura dos quatro assuntos permanece ligada aos leitores oficiais:

- Ausências — `ausencias_do_dp`, `dias_da_ausencia` e tipos médicos vivos. `app/core/ia_catalogo.py:190-254`; `app/ponto/catalogo/ausencias.py:472`.
- Férias — agenda, situação oficial, padrões da ação existente e avisos de agendamento. `app/core/ia_catalogo.py:299-344,573-648`.
- Escala — vínculos do dia, células, marcos, propositor e diagnóstico. `app/core/ia_catalogo.py:383-408,475-568`.
- Permissão — `tem_acao` e 

[truncado em 20000 de 26950 caracteres]

## 26/12 15:37 · sessao 92375cd8fa0e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: seguir x_7 corrigido | onde: app/docs/CORTES.md:1039

## DIVERGENCIA

Nenhuma. O ponto 4 corrigido de x_7 cumpre a regra «roda tudo, sempre», inclusive com árvore idêntica. Resolve o bloqueio de x_9 sem ampliar nem encolher o aval. A divergência original permanece resolvida. (`x_7_como_se_cumpre_o_item_5.txt:4–8`, `CLAUDE.md:150–154`, `app/docs/CORTES.md:1037–1039`)

## OBSERVACAO

1. A bateria integral é obrigatória tanto no pre-opus quanto no pouso. A dispensa condicional dos 168 mutantes continua restrita à volta do meio. (`app/docs/CORTES.md:1037–1039`, `.claude/skills/suite-e-pistas/SKILL.md:23`)

## NAO VERIFICADO

- Cumprimento efetivo das provas e dos ritos de execução. [nao verificado]

## 26/12 15:37 · sessao ebc63b3475f0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: Ronald decidir a antecipacao da construcao e a cobertura das portas | onde: app/docs/CORTES.md:1685

# ESMERIL-DA-FABRICA — Contrato do orquestrador

## 1. Contrato integral

### Objeto

Ler o registro de tentativas, despachar o próximo passo autorizado de cada obra e acordar a sessão somente por lei, laço, divergência ou pouso. A precedência, a admissão e os aceites são decisões dos juízes existentes. (`app/docs/CORTES.md:878-881`)

### Entrada

O registro é `logs/tentativas/registro.jsonl`. A versão guardada admite exclusivamente a porta da volta. (`x_3_registro_novo.py:14-23`)

| Campo | Significado para o orquestrador |
|---|---|
| `evento` | Abertura ou fechamento da tentativa. |
| `tentativa` | Identidade individual, gerada a cada lançamento. |
| `obra` | Obra declarada pelo chamador. |
| `passo` | Passo declarado pelo chamador. |
| `tipo` | Porta executada. Atualmente, somente `volta`. |
| `arvore` | SHA declarado ou `nao declarado`. |
| `recurso` | Recurso declarado ou `nao declarado`. |
| `evidencia` | Caminho da saída da unidade. |
| `teto` | Limite de execução em segundos. |
| `hora` | Instante da abertura ou do fechamento. |
| `invocacao` | Identidade da execução no systemd. |
| `resultado` | Resultado informado pelo systemd. |
| `forma` | Forma de término do processo. |
| `codigo` | Código de saída ou informação de sinal. |

Fonte dos campos e seus escritores: `x_3_registro_novo.py:20-23,32-41,83-88,138-162`.

O registro antigo também informaria comando, insumos, reserva, início efetivo, causa julgada, decisão da porta e vínculos entre jobs. Esses campos desapareceram. A árvore declarada tampouco constitui uma certificação automática da árvore executada. (`app/docs/CORTES.md:872`; `x_3_registro_novo.py:138-162`)

O orquestrador precisa receber separadamente o plano autorizado, suas dependências, a geração do despacho e as referências aos aceites exigidos. A chave lógica do passo deve ser vinculada à tentativa individual antes de seu resultado poder ser consumido. (`bin/acorda.py:44-105,215-245`)

### Leitura dos estados

| Estado | Conduta |
|---|---|
| Verde | Fechamento único, íntegro, `success`, `exited`, código inteiro zero. Consultar o aceite exigido para avançar. | [nao verificado]
| Rodando | Aguardar a execução identificada. |
| Sem vez | Consultar a decisão da porta e reconsiderar quando o recurso estiver disponível. |
| Vermelho | Entregar a evidência ao juiz competente. |
| Sem fim | Reconciliar lançamento, término e recursos. Persistindo a dúvida, devolver divergência. |
| Desconhecida | Conferir se houve efetivamente lançamento. |

A palavra `vermelho` do registro é um fato de execução. Na volta, 1 significa vermelho de prova, 3 significa que a suite ficou sem rodar, 75 significa falta de vez e 71 significa infraestrutura. (`x_3_registro_novo.py:73-121`; `bin/volta_intermediaria.sh:88-110`)

### Saída e escritores

- **Plano e autorização:** sessão e juízes competentes.
- **Reserva lógica, despacho, vínculo com a tentativa e consumo único:** orquestrador.
- **Abertura:** `tentativa.py lanca`.
- **Fechamento:** gancho de término da unidade transitória.
- **Evidência e veredito:** porta executada e juiz competente.
- **Aceites finais e decisões:** sessão, pelo rito vigente.

(`bin/acorda.py:215-245`; `bin/colher_rc.py:86-168`; `x_3_registro_novo.py:83-88,138-168`; `.claude/skills/cura-e-selos/SKILL.md:42-57`)

O despacho produz uma tentativa vinculada, uma espera comprovada, um próximo passo autorizado ou uma solicitação de decisão à sessão. A reserva e o consumo devem sobreviver à queda do despachante. (`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410`)

### Casos vermelhos obrigatórios

| Caso | Exigência |
|---|---|
| Dois despachantes | Um lançamento efetivo por passo autorizado. |
| Queda entre despacho e confirmação | Recuperar a tentativa existente ou declarar divergência. |
| Recibo órfão, antigo ou de outra árvore | Impedir avanço. |
| Abertura sem fechamento | Distinguir execução viva de fim desconhecido. |
| Fechamento duplicado ou registro ilegível | Impedir avanço. |
| Porta vermelha, descendente posterior verde | Preservar o código da porta colhido inicialmente. | [nao verificado]
| Cliente local morto com trabalho remoto possivelmente vivo | Consultar o recibo da pista antes de repetir. |
| Falta de vaga e limite de uso | Preservar as respectivas decisões do juiz. |
| Colheita interrompida | Consumir uma vez, preservando plano utilizável. |
| Verificador com bloqueio ou obra encerrada | Encaminhar a decisão e reconsiderar os dependentes. |

(`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410,630-676`; `bin/colher_rc.py:104-168`; `bin/suite.sh:669-782`; `bin/codex_pergunta.sh:522-535`; `x_3_registro_novo.py:44-75,124-136`; `x_1_aval.txt:2-6`)

### Fronteiras

Arquivos candidatos à construção, mediante aval:

- `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py` e seus selos.
- `bin/tentativa.py`, caso seja autorizada a ampliação da lista de portas.
- Uma peça pequena para persistir a identidade lógica e o consumo, caso essas responsabilidades não caibam nas interfaces existentes.

(`bin/acorda.py:215-245`; `bin/rc_sem_colher.py:343-410`; `bin/colher_rc.py:137-168`; `x_3_registro_novo.py:17`)

Proibidos o uso de `--encadeia` como fundamento do novo despacho, a duplicação da política dos juízes, o pouso automático, a aceitação de verde pelo retorno de um script lançador, a substituição do certificador da pista e a retirada prematura dos leitores vigentes. Unidade ou timer permanente e alterações pétreas exigem autorização e rito próprios. (`app/docs/CORTES.md:881,1580,1688`; `bin/suite.sh:669-782`; `CLAUDE.md:344-357`)

A sessão conserva a porta única de espera. A proposta é aproveitar o cron existente, fazendo o juiz da espera reconhecer as decisões pendentes do orquestrador. O encaixe definitivo desse aviso ainda exige prova. (`bin/disjuntor.py:4026-4038,4268-4298`; `app/config/crons.py:343-347`)

### Pronto

| Medida | Referência | Pronto proposto |
|---|---:|---:|
| Turnos COLHE-AUTO em 99 min | 276 | Menos de 276 |
| Turnos por hora | 167,27 | Menos de 167,27 |
| Pontos de cota em 99 min | 1,208 | Menos de 1,208 |
| Pontos de cota por hora | 0,732 | Menos de 0,732 |
| Peso da mecânica em 24 h | 31,0% | Menos de 31,0% |
| Peso da mecânica em 72 h | 30,1% | Menos de 30,1% |
| Passos prontos parados com vaga disponível | [nao verificado] | 0 |
| Despachos duplicados e acordadas mecânicas indevidas | [nao verificado] | 0 |

As comparações usam janelas, cargas e critérios equivalentes. A medida histórica COLHE-AUTO inclui todo o trabalho das respectivas janelas. A medida nova inclui vigiar, colher, despachar e registrar. (`app/docs/CORTES.md:880`; `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12`)

O pronto também exige casos vermelhos demonstrados, defeitos plantados pegos, pelo menos uma cadeia completa despachada e colhida pelo orquestrador, conferência final e pouso próprio. (`.claude/skills/cura-e-selos/SKILL.md:42-57`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`)

Quem desliga é a sessão autorizada, pela porta de pausa, recuperando a execução anterior com reconciliação dos trabalhos vivos. (`bin/pausar.sh:48-92`)

---

## Conferência do contrato antigo, x_2

Abaixo estão os destinos de suas disposições e a conferência de suas interfaces na cópia viva.

### Seções 1 e 2 — Atualização e mapa

| Linha ou disposição de x_2 | Destino | Conferência |
|---|---|---|
| Etapa 3 do mapa | Fica | `app/docs/CORTES.md:878-881` |
| Dependências da a13, a16 e a16c | Cai | Registro anterior encerrado. `app/docs/CORTES.md:1572` |
| Recibo, árvore, RC bruto e publicação da sombra pelo registro | Muda | O novo registro tem declaração e fechamento da porta, sem aquelas integrações. `x_3_registro_novo.py:20-23` |
| Provas dos 44 mutantes e cura do E1 | Cai como pré-requisito | A fonte agora é o registro com pai. `app/docs/RELATO.md:2146-2155` |
| Duas raias e empréstimo | Muda | A configuração atual apresenta três tempos. `app/docs/BACKLOG.md:9-14` |
| Pouso do registro pendente | Fica | A reabertura vem do aval fornecido. Pouso efetivo [nao verificado]. `x_1_aval.txt:1,9` | [nao verificado]

| Sítio citado em x_2 | O que há na cópia viva |
|---|---|
| `bin/acorda.py` | Lê plano e seleciona passo, usa admissão, escreve trilha sob trava. O leitor do executor descarta seu RC. `:44-105,109-113,147-245` |
| `bin/rc_sem_colher.py` | Continua reconstruindo pendência por RC, caminhos, mtime, trilha e processos. Reserva envelhecida em 180 s e identidade por caminho ainda existem. `:229-276,287-410,465-501` |
| `bin/colher_rc.py` | Continua publicando PROXIMO atomicamente, recusando sobrescrever plano vivo e marcando colheita no RELATO. `:66-84,86-168` |
| `bin/hook_stop_fila1.py` | Continuam os juízes de estacionamento, obras despacháveis e parada. `:1732-1801` |
| `bin/codex_pergunta.sh` | Continua escrevendo PROXIMO pelo `--encadeia`, sob trava. `:646-675` |
| `bin/codex_admissao.py` | Ficam titular, lease, identidade do executor e retorno. `:148-176,224-306` |
| `bin/suite.sh` | Ficam aceite remoto, coleta, conferência do recibo e preservação do RC. `:669-782,907-943` |
| `bin/volta_intermediaria.sh` | Fica a decisão da volta. `:68-110` |
| `bin/suite_impacto_host.sh` | Fica o julgamento de cada selo. `:16-67` |
| `bin/sombra.sh` e `bin/sombra_trava.sh` | Ficam execução e posse da trava. `:571-628` e `:21-39` |
| `bin/disjuntor.py` e `app/config/crons.py` | Ficam espera única e disparo periódico. `:4026-4038` e `:343-347` |

Os cinco arquivos principais pedidos ainda usam as interfaces antigas. A cópia não contém histórico Git utilizável nem o arquivo `bin/tentativa.py`. A conferência do registro guardado foi feita sobre x_3. Alterações exatas de código desde 21/12 [nao verificado].

Há uma mudança normativa comprovável desde aquela data, a substituição das duas raias pelos três tempos. As cabeças de raia em `rc_sem_colher.py` servem à lista de ociosas. A ACORDA percorre os planos válidos. (`app/docs/BACKLOG.md:9-14`; `bin/rc_sem_colher.py:717-726,799-825`; `bin/acorda.py:233-245`)

A política delegada da seção 2 de x_2 fica integralmente:

- Vagas e leases. (`bin/codex_pergunta.sh:618-623,729-770`)
- Pétrea. (`bin/codex_pergunta.sh:338-359`; `CLAUDE.md:344-357`)
- B3. (`bin/hook_stop_fila1.py:1687-1725`)
- Cota e orçamento. (`bin/hook_stop_fila1.py:1871-1892`)
- Prova de espera. (`bin/hook_stop_fila1.py:867-922,965-1020`)

### Seções 3 e 4 — Entrada, saída e vermelhos

| Disposição de x_2 | Destino |
|---|---|
| Identidade e declaração imutável | Muda para abertura declarada e vínculo externo com o plano. `x_3_registro_novo.py:138-145` |
| Reservado, rodando, terminado | Muda para abertura, fechamento e consulta de vida. `x_3_registro_novo.py:99-121` |
| Verde, CODIGO, AMBIENTE, SUPERADO, SEM CAUSA | Muda. A causa passa ao leitor competente. `app/docs/CORTES.md:1577` |
| Universo de todas as portas | Muda. A versão guardada cobre somente volta. `x_3_registro_novo.py:17` |
| Falha do registro preserva RC em até 2 s | Cai. Falha ao abrir impede lançamento; término sem prova pode devolver 90. `x_3_registro_novo.py:91-96,143-148,163-168` |
| Quatro saídas do orquestrador | Ficam, com vínculo à nova tentativa. `bin/acorda.py:215-245` |
| Máquina de estados, escritor único e idempotência | Ficam como obrigações do consumidor. `bin/colher_rc.py:137-168` |

Dos dez vermelhos de x_2:

| Vermelho antigo | Destino |
|---|---|
| Dois despachantes | Fica. `bin/acorda.py:215-245` |
| Queda depois de GO | Fica, com recuperação pela identidade lógica. `bin/acorda.py:242-245` |
| Causa ausente | Muda para evidência da porta e divergência quando insuficiente. `app/docs/CORTES.md:1577` |
| RC órfão ou antigo | Fica. `bin/rc_sem_colher.py:365-398` |
| Executor vivo com despachante morto | Fica. `bin/codex_admissao.py:148-176` |
| Aceite remoto | Fica. `bin/suite.sh:669-782` |
| Vaga livre | Fica. `app/docs/CORTES.md:880` |
| Colheita interrompida | Fica. `bin/colher_rc.py:104-168` |
| Obra encerrada | Fica. `bin/rc_sem_colher.py:630-676` |
| Verificador com bloqueio | Fica. `.claude/skills/cura-e-selos/SKILL.md:42-57` |

Os selos antigos continuam sendo material aproveitável. Os casos de concorrência, encadeamento, reserva vencida e recibo órfão precisam ganhar a identidade nova em sua prova. (`bin/tests/test_acorda.sh:155-270,723-811`; `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`)

### Seções 5 a 8 — Fronteiras, dependências e pronto

| Disposição de x_2 | Destino |
|---|---|
| RED do isolamento da bateria de host | Fica na etapa de isolamento. A bateria ainda pode preceder a trava da suite. `bin/suite.sh:248-276,886-897` |
| Fatia a e antiga b como pré-requisitos | Cai. A nova b é a semana. `app/docs/CORTES.md:1685`; `x_1_aval.txt:10` |
| ACORDA e colheita como núcleo candidato | Fica. `bin/acorda.py:215-245`; `bin/colher_rc.py:137-168` |
| TRAVA-DA-VM-POR-CHEGADA | Fica como interface do juiz do recurso. `bin/trava_teste.sh:14-19,194-214` |
| PROVA-POR-ENTRADA e precedência da VM | Ficam sujeitas à ordem vigente. `x_1_aval.txt:9` |
| Rito pétreo | Fica. `CLAUDE.md:344-357` |
| Isolamentos e desligamento dos leitores X | Ficam como etapas posteriores, salvo substituição pontual comprovada. `app/docs/CORTES.md:879`; `app/docs/LEIS.md:139` |
| Três perguntas antigas | Continuam respondidas. `app/docs/RELATO.md:6343` |
| Medida de 276 turnos, 1,208 ponto e zero passo parado | Fica, acrescida das medidas de 24 h e 72 h. `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12` |
| Lacuna sobre interface definitiva do registro | Muda. A interface está descrita em x_3. Ainda faltam o pouso, a prova semanal e a contratação das demais portas. `x_3_registro_novo.py:17-23`; `x_1_aval.txt:9-10` | [nao verificado]

## 2. Quantas voltas vale

**Recomendo três fatias, com teto de seis voltas de código**, duas por fatia. É uma estimativa de construção [nao verificado].

| Fatia | Entrega |
|---|---|
| 1 | Leitura do registro, reserva lógica, despacho da volta, recuperação e consumo único. |
| 2 | Cobertura das demais portas necessárias, encadeamento autorizado e tratamento das evidências emitidas pelos juízes. |
| 3 | Integração com colheita, espera única, acordadas por decisão, substituição comprovada e medida. |

A divisão separa a correção da identidade, a verdade do resultado de cada porta e a substituição da coordenação antiga. São três problemas que o registro novo deixa ao consumidor. (`x_3_registro_novo.py:17-23,138-168`; `bin/acorda.py:215-245`; `bin/disjuntor.py:4026-4038`)

Orçamento inicial proposto de quatro a cinco arquivos de código, três a quatro de teste, aproximadamente 400–700 linhas de código e 400–700 de testes novos ou alterados [nao verificado]. Uma ampliação que exija mexer no wrapper ou no Stop terá de ser dimensionada pelo rito pétreo antes de entrar nesse teto. (`CLAUDE.md:344-357`) [nao verificado]

Seis voltas é o teto recomendado para **o orquestrador**. A volta atual do registro continua com seu teto próprio de uma volta, 225 linhas de código e 310 de teste. (`x_1_aval.txt:7`) [nao verificado]

## 3. A fatia b

**A antiga fatia b deixa de ser pré-requisito técnico. A nova fatia b continua sendo portão obrigatório.** O redesenho retirou a integração interna do registro e o aval novo identifica expressamente a b com a semana de uma porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt:10`)

| Custo | Antiga b | Nova b, proposta |
|---|---|---|
| Arquivos de código | Wrapper e leitor do Stop | 0 |
| Linhas de código | [nao verificado] | 0 |
| Voltas de construção | Teto de 2 | 0 |
| Casos vermelhos próprios | 34 | Provas do registro já exigidas |
| Pétrea | Sim | 0 alterações |
| Bateria de host adicional | Exigida no pouso | 0 pela observação | [nao verificado]
| Prazo | [nao verificado] | 7 dias corridos |

A antiga b cobriria os cinco papéis do Codex, seus motivos desde a entrada e a migração da prova de espera. (`app/docs/RELATO.md:1302-1314`)

A nova b pode consistir no lançamento diretamente pela porta `volta`, no registro já previsto, nas evidências ordinárias e num quadro de conciliação diário e final. O custo operacional depende da quantidade de voltas reais [nao verificado]. (`x_3_registro_novo.py:138-168`; `app/docs/RELATO.md:1839-1840`)

A bateria obrigatória do pouso do registro permanece, bem como as baterias exigidas pelas voltas realizadas durante a semana. (`x_1_aval.txt:9`; `bin/volta_intermediaria.sh:68-82`)

### O que se perde sem a antiga b

A falta de vaga e o limite de uso continuam podendo produzir o mesmo código 75. O marcador `CODEX_RESULTADO` distingue motivos no papel construtor, mas sua cobertura é parcial. (`bin/codex_pergunta.sh:522-535,606-607,762-770,889,1229-1232`)

Há ainda saídas posteriores que podem mudar o RC depois da publicação da trilha. (`bin/codex_pergunta.sh:871-880`)

Consequentemente, é possível começar o orquestrador sem refazer aquela fatia, usando os juízes e as evidências existentes. Quando a decisão for insuficiente, haverá divergência e acordada. A prova de censo continuará usando `/proc` até existir uma substituição equivalente. (`bin/hook_stop_fila1.py:867-922`)

Isso permite uma primeira entrega sobre a volta. A economia integral sobre o Codex depende de completar a cobertura das demais portas [nao verificado].

Sem a **nova** b, perde-se a observação real do registro antes de confiar nele para avançar obras. Dispensá-la exigiria mudar o corte vigente. (`app/docs/CORTES.md:1685`)

## 4. Construção em cópia durante a semana

**Recomendo permitir a construção depois do pouso do registro, durante a semana, prendendo o pouso do orquestrador ao resultado dela.** Essa antecipação depende da decisão solicitada no item (7) do aval. (`x_1_aval.txt:10-11`) [nao verificado]

O ganho potencial é antecipar até sete dias de calendário de construção. A economia de cota em produção somente poderá ser constatada após a entrada em uso [nao verificado].

| Consequência | Avaliação |
|---|---|
| Construção e selos dos leitores podem avançar durante a observação | Provável, se houver vaga livre. |
| Recomposição com a main antes do pouso | Provável. | [nao verificado]
| Ajustes na correlação entre plano, tentativa e recibo | Provável, pela ausência dessa identidade lógica no registro. |
| Mudança dos campos ou da regra de fechamento | Possível, caso apareça defeito novo. |
| Perda de parte substancial da construção | Possível, se a semana invalidar a fonte de verdade. |

Fundamentos dessa avaliação: `x_3_registro_novo.py:20-23,73-121,138-168`; `.claude/skills/raias-e-pouso/SKILL.md:36-50`. Probabilidades e custo efetivo [nao verificado].

Se a semana revelar defeito no registro:

- **Cura interna sem mudar sua interface:** recompor a cópia do orquestrador, repetir os testes de consumo e recuperação e validar novamente o registro. O caso da trava do primeiro código tem essa natureza. (`x_1_aval.txt:5-6`) [nao verificado]
- **Mudança de campos ou significado de estados:** refazer a leitura, as transições afetadas e seus selos. (`x_3_registro_novo.py:20-23,73-121`)
- **Verde falso:** suspender a liberação do orquestrador e devolver o caso ao Ronald. Proponho reiniciar a semana depois da cura e de seu pouso. (`x_1_aval.txt:8`; `app/docs/CORTES.md:1647-1648`)
- **Erro na forma de chamar a porta:** corrigir a chamada e recompor a amostra válida. O registro guardado supervisiona a volta diretamente. (`x_3_registro_novo.py:153-162`)

Deve-se ainda conservar a precedência das outras obras e a exclusividade exigida pela bateria de host. A experiência de execução concorrente registrou três quedas nas três primeiras baterias. (`x_1_aval.txt:9`; `app/docs/CORTES.md:1462,1469`)

## 5. O que a semana precisa provar

O requisito escrito é que cada abertura tenha fechamento ou seja reconhecida como sem fim. O aval admite essa última condição. (`app/docs/CORTES.md:1588,1685`; `app/docs/RELATO.md:1839`)

Proponho a seguinte régu

[truncado em 20000 de 24222 caracteres]

## 26/12 15:33 · sessao 4d80968387a3 · - · - · origem=Ronald (tmux)

- **Hook e wrapper confirmados na cópia.** O Stop conserva prova viva pelo `/proc`, também consumida pelo handoff e pelo leitor de obras ociosas (`bin/hook_stop_fila1.py:867-922,965-1020`). Conserva os juízes de estacionamento, despacho e parada (`:1732-1801`), B3 (`:1687-1725`) e orçamento (`:1871-1892`). O wrapper conserva publicação atômica do PROXIMO pelo `--encadeia` (`bin/codex_pergunta.sh:646-675`), admissão (`:729-770`) e motivos do construtor (`:522-535,606-607,889,1152,1229-1243`). Histórico Git indisponível. Diffs exatos desde 21/12 [nao verificado].
- **Falta de vaga e limite continuam compartilhando o código 75.** O marcador `CODEX_RESULTADO` permite distinguir os motivos no construtor, mas não cobre os outros papéis nem todas as recusas anteriores à instalação do trap. O `chamadas.log` pode publicar verde antes de falhar a escrita do `.rc`. (`bin/codex_pergunta.sh:522-535,606-607,762,871-889,1229-1232`; `app/docs/RELATO.md:1314`)
- **Antiga fatia b:** cinco papéis, migração do leitor do Stop, 34 casos vermelhos, duas voltas de código, descobertos zero e meta de causa superior a 42% em três dias (`app/docs/RELATO.md:1302-1314`). Alterações no wrapper, hook e selos que os nomeiam exigiriam rito pétreo (`CLAUDE.md:344-358`; `bin/codex_pergunta.sh:338-359`). Quantidade de linhas [nao verificado].
- **Nova fatia b:** semana de uma porta depois do pouso. Estimativa de zero arquivos de código, zero linhas de código, zero voltas de construção, zero mudança pétrea e zero bateria de host adicional para a observação. Permanecem os recibos normais e duas linhas de registro por tentativa regular, além do quadro de conciliação da semana. A bateria de cada volta segue a decisão vigente da porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt`, item 6; `x_3_registro_novo.py`, funções `grava` e `lanca`).
- **Sem a antiga b,** um consumidor consegue usar o registro novo e os juízes existentes. Para automatizar todos os papéis do Codex, a cobertura precisa ser ampliada. O construtor pode fornecer motivo pelo marcador existente, enquanto motivos ausentes ou contraditórios exigem divergência e acordada. O ganho integral sobre a rotina de Codex permanece [nao verificado]. (`bin/codex_pergunta.sh:522-535,606-607,889`; `bin/hook_stop_fila1.py:867-907`; `x_3_registro_novo.py`, constante `PORTAS`)
- **Bateria de host:** a experiência de 23/12 terminou com as três primeiras baterias reprovadas dividindo a VM e aprovadas em nova rodada exclusiva. A regra do teto voltou a valer. Construção antecipada em cópia deve respeitá-la. (`app/docs/CORTES.md:1462,1465,1469`)

Nenhum arquivo foi alterado e nenhuma prova foi executada.

## 26/12 15:33 · sessao 92d16079f8ba · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 3 | proximo: corrigir o ponto 4 de x_7 e seguir os itens independentes | onde: app/docs/CORTES.md:1039

## DIVERGENCIA

**1. Nova divergência no cumprimento do item (5).**

O ponto 4 de x_7 diz que “a bateria da volta do meio vale para o pouso so se a arvore for a mesma”. (`x_7_como_se_cumpre_o_item_5.txt:8`) [nao verificado]

O corte vivo PROVA-POR-ENTRADA-2112-0845 determina expressamente que a bateria de pre-opus e de pouso rode tudo, sempre. A volta do meio pode aproveitar a prova dos 168 mutantes do censo, sob condição. (`app/docs/CORTES.md:1037–1039`)

O código também distingue essas execuções. (`bin/suite_impacto_host.sh:54–59`, `bin/volta_intermediaria.sh:70–83`)

A bateria integral do pouso continua obrigatória mesmo com árvore idêntica. Corrigir esse ponto de x_7 pela lei escrita. [nao verificado]

## OBSERVACAO

1. **A divergência original está resolvida.** A construção e a prova na VM podem andar nas vagas disponíveis. A volta do meio e o verificador esperam as duas obras prioritárias. Esse encaixe respeita a precedência, o escopo literal e a bateria obrigatória antes do verificador, pela PARADA 3 e 5. (`x_7_como_se_cumpre_o_item_5.txt:3–7`, `CLAUDE.md:29–30,150–154,198–206`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`)

2. **A prova antecipada na VM é compatível com o aval.** Se a junção mudar a árvore, os casos e defeitos plantados também precisam ser certificados sobre a candidata do pouso. (`x_1_aval.txt:9`, `x_6_avais_citados.txt`, ESMERIL-BATERIA-4-CASOS-2312-1729) [nao verificado]

3. **A complementação do C7 cabe no escopo autorizado.** Preservar a prova da saída 75 e acrescentar a da saída 1, com tentativa própria e estado vermelho. Isso satisfaz o caso de origem declarado. (`x_1_aval.txt:4,6`, `x_5_teste_guardado.sh:199–202`, `x_7_como_se_cumpre_o_item_5.txt:10`)

## NAO VERIFICADO

- Cumprimento efetivo das correções dos selos, captura das dispensas e respeito ao teto de 310 linhas. [nao verificado]

## 26/12 15:33 · sessao 413f30c8f57f · - · - · origem=Ronald (tmux)

- O registro novo mantém dois portões: registro pousado e semana de uma porta concluída. A semana passa a ser a fatia b, conforme x_1(6). A ordem antiga da a16c está superada. (`app/docs/CORTES.md:1588,1685`; x_1)
- A semana custa sete dias corridos, zero voltas de código e zero linhas de código, sem alteração pétrea ou bateria adicional pela observação em si. A execução da semana ainda está [nao verificado].
- O contrato exige teto escrito, dossiê, contrato de instrumento em cinco linhas, conferência dos achados pela sessão e pouso próprio com prova da árvore efetivamente aprovada. (`CLAUDE.md:277-280,344-357`; `app/docs/PISTA.md:174-180`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`; `.claude/skills/cura-e-selos/SKILL.md:42-57`; `.claude/skills/raias-e-pouso/SKILL.md:44-50`)
- A configuração de duas raias do contrato antigo está superada. O marcador atual apresenta três tempos. O orquestrador precisa consultar o juiz da ordem vigente. (`app/docs/BACKLOG.md:9-14`)
- As três perguntas do contrato anterior já receberam resposta. (`app/docs/RELATO.md:6343`)
- A referência histórica é de 276 turnos e 1,208 ponto de cota em 99 minutos, contando todo o trabalho das janelas COLHE-AUTO. (`app/docs/RELATO.md:11708,11718`)
- A bateria de host exige VM exclusiva, carga de um minuto inferior a 5 e uma repetição antes da parada por teto. O piloto de execução concorrente encerrou após três quedas. (`app/docs/PROMPTS.md:4193`; `app/docs/CORTES.md:1462,1469`)

Recomendo perguntar a Ronald se autoriza construir em cópia durante a semana, com o pouso retido, e se aceita incorporar a cobertura das demais portas nas próprias fatias do orquestrador. Os cortes existentes não autorizam expressamente a antecipação nem resolvem a cobertura futura do registro reduzido a uma porta. (`app/docs/CORTES.md:872,879-881,1685`; x_1(6)-(7); x_3)

Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 26/12 15:33 · sessao 487e7f18596a · - · - · origem=Ronald (tmux)

As três interfaces da cópia continuam compatíveis com as citações de x_2:

- `bin/acorda.py:44-105,109-113,147-245` lê o plano, consulta a admissão e escreve a trilha. O RC do executor é descartado pelo leitor.
- `bin/rc_sem_colher.py:229-276,287-410,465-501` reconstrói pendência e consumo por caminhos, RC, mtime e processos. A reserva de 180 segundos não comprova o fim de um executor. A seleção por cabeças de raia pertence à lista de ociosas (`:717-726,799-825`), enquanto a ACORDA percorre todos os planos válidos (`:343-349`).
- `bin/colher_rc.py:66-84,86-134,137-168` preserva publicação atômica, colheita idempotente e recusa de sobrescrita de plano utilizável.

O orquestrador novo precisa de identidade lógica persistente, vínculo com a tentativa e consumo único. A janela entre GO e LANCADO permanece exposta a resultado incerto (`bin/acorda.py:242-245`; `bin/rc_sem_colher.py:358-370`).

A fatia b atual é a semana de uma porta. A antiga integração pétrea foi retirada pelo redesenho aprovado (`app/docs/CORTES.md:1577,1588,1685`; x_1, item 6). A distinção entre falta de vaga e limite continua necessária para cobertura integral do Codex.

Histórico Git indisponível na cópia. Alterações efetivas desde 21/12 [nao verificado]. Nenhum arquivo alterado e nenhum teste executado. Uma janela de leitura teve 133 linhas. [nao verificado]

## 26/12 15:24 · sessao 65583dfca188 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: conferir a dependencia do juiz do turno e abrir os REDs na vez aprovada | onde: app/chamados/reconciliador.py:1753

# 1. Conferência antes da construção

## 1.a. O que já existe

| Parte | Reaproveitar | Mudança necessária |
|---|---|---|
| Escritor da batida | `registrar_batida`, inclusive deduplicação | Vincular a emissão financeira à mesma transação da nova batida. `app/ponto/registro_batida.py:171-236` |
| Pedido durável | `EventoCelula.pedido_recalculo` e `recalculado_em` | Estender o pedido existente às batidas do app. `app/escala/models.py:2020-2028` |
| Escritor do pedido | `emitir_evento_celula` | Transportar a identidade das competências atingidas pela batida. `app/ponto/portas/celula.py:1726-1737` |
| Conta mensal | `recalcular_fechamento_mes` | Reutilizar a mesma função, com propagação de falha no percurso financeiro da fila. `app/ponto/services/fechamento.py:1572-1593` |
| Tarefa | `consumir_eventos_celula`, exclusividade por schema, cinco tentativas | Prioridade financeira, releituras durante o minuto e ordem de travas. `app/chamados/reconciliador.py:1542-1599,1654-1769` |
| Vigia | `reconciliar_chamados --alarme` | Incorporar idade superior a 600 segundos à condição de alarme financeiro. `app/chamados/management/commands/reconciliar_chamados.py:116-143` |
| Cadastro | `ParametroSistema`, com chave por empresa | Acrescentar chave desligada por padrão, formulário e leitor operacional. `app/core/models.py:187-212` |

A perda atual está localizada entre a gravação da batida e a execução de `on_commit`. O reenvio encontra a batida existente e retorna antes de agendar novamente a conta. `app/ponto/registro_batida.py:189-202,229-236`; `app/ponto/services/fechamento.py:2420-2433`.

## 1.b. Dependência da DIA-DA-BATIDA-JUIZ-UNICO

**Sim, existe dependência semântica do juiz do turno.**

| Pergunta | Autoridade atual |
|---|---|
| A qual dia pertence uma batida? | `dia_do_turno_da_batida`, resposta de T1. `app/ponto/turnos.py:3084-3108` |
| Quais dias foram atingidos por uma gravação? | `julgar_evento_da_batida`, incluindo mudanças nos demais turnos atingidos. `app/ponto/turnos.py:3260-3293` |
| Como reutilizar o julgamento da gravação? | `dias_do_salvamento`. `app/ponto/turnos.py:3295-3307` |
| A qual competência pertence cada dia? | `competencia_do_fato`. `app/ponto/services/fechamento.py:2010-2017` |

A obra DIA permanece viva pela cura do juiz do turno, especialmente pausa batida e entrada anterior ao marco em jornada noturna. O contrato dessa cura está previsto para depois da entrega do TXT 12. `app/docs/BACKLOG.md:1946-1947`; `app/docs/CORTES.md:2192`.

A fatia proposta consegue utilizar as interfaces já existentes. Antes de abrir o construtor, deve-se conferir se alguma delas está sendo substituída pela obra DIA. Se estiver, aplica-se a pergunta 4 da ENTRADA-DE-OBRA, incorporando a dependência à obra dona do juiz. O estado posterior à cópia está [nao verificado]. `CLAUDE.md:273-276`.

O construtor deve aproveitar exatamente a união de dias que `_fechamento_por_evento` já entrega hoje. `app/ponto/registro_batida.py:274-283`.

## 1.c. Falha dupla e dono da conta

**Hoje ninguém fica dono da conta.** A execução registra aviso quando o cálculo falha, e a falha de agendamento também termina em aviso. `app/ponto/services/fechamento.py:2420-2433`.

A simples invalidação de `derivado_em` também é insuficiente. Ela depende de mensal existente, pode falhar e seu vigia apenas alarma. `app/ponto/services/fechamento.py:2133-2248`.

### Desenho mínimo proposto

1. Pedido normal e batida entram no mesmo atomic. Todos os pedidos financeiros daquela batida têm um savepoint comum. `app/ponto/portas/celula.py:1726-1737`.
2. Quando a emissão falhar, preservar a batida e registrar a obrigação de recuperação antes do commit. Executar imediatamente a conta pelo escritor mensal existente, conforme o contrato. `app/ponto/registro_batida.py:251-283`.
3. Para a obrigação excepcional, aproveitar `LogAuditoria`, que já possui identidade do objeto, JSON, timestamp e escritor em modo estrito. Registrar abertura e quitação por batida e competência. A abertura deve sobreviver inclusive à morte do processo antes da conta imediata. `app/core/models.py:285-314`; `app/core/observ.py:94-152`.
4. A própria tarefa existente recupera obrigações sem quitação. Havendo célula representante, materializa pelo escritor único do pedido. Sem célula, executa a mesma autoridade mensal. A baixa da obrigação acompanha a lavra ou o veto definitivo. `app/ponto/portas/celula.py:1740-1768`; `app/chamados/reconciliador.py:1744-1769`.

Essa utilização da trilha como testemunha durável da falha dupla é proposta de construção [nao verificado]. A prova deverá derrubar simultaneamente a emissão e a conta imediata, encerrar a execução e demonstrar recuperação por uma nova execução da tarefa.

Há um limite técnico a conferir. Se também falhar a gravação da própria testemunha durável, a solução acima ainda não demonstra como preservar simultaneamente a batida e a obrigação. A entrega fica condicionada à prova de ausência de perda, conforme o contrato. [nao verificado].

## 1.d. Ordem das travas

| Caminho atual | Achado | Impasse possível |
|---|---|---|
| Etapa financeira da tarefa | Trava `EventoCelula` antes de carregar o colaborador. `app/chamados/reconciliador.py:1753-1765` | Inverte a ordem exigida quando outra transação possui Empresa e Colaborador e espera o pedido. |
| Reconciliação e fábrica da tarefa | Adquire Colaborador diretamente. `app/chamados/reconciliador.py:1703-1718` | Pode chegar à decisão financeira com Empresa ainda ausente. |
| Edição da célula | A edição humana toma Empresa antes de Colaborador. A automática pode começar por Colaborador. `app/ponto/portas/celula.py:758-784` | Uma aquisição posterior de Empresa produziria ciclo com a batida nova. |
| Cartório | Reconhece ordem inversa e adia determinadas lavras. `app/ponto/services/cartorio.py:1063-1103,2448-2476` | Herdar Colaborador sem Empresa pode adiar uma lavra que o pedido precisa representar. |
| Decisão de HE | `_travar_dono_da_decisao` toma Colaborador e, condicionalmente, Empresa antes dele. `app/ponto/portas/he.py:151-167,214-215` | A tarefa pode entregar à decisão uma transação que já possui Colaborador e ainda precisa de Empresa. |
| Sinal do núcleo | Recompõe turnos, com escritas dentro de atomic próprio. `app/ponto/nucleo.py:40-97` | Escritas nas projeções anteriores à trava do dono podem competir com a nova batida sob trava. |
| Sinal dos chamados | Percorre portas que também travam Colaborador. `app/ponto/signals.py:246-257`; `app/chamados/reconciliador.py:580,630,1848-1873` | Pode conservar Colaborador até o fim do novo atomic, alterando a ordem de uma operação posterior. |
| Escritor mensal | Já reconhece e veta determinadas ordens inversas. `app/ponto/services/fechamento.py:1126-1156` | A inversão pode deixar o pedido pendente por veto `ordem_travas`, mesmo sem deadlock SQL. |

Os ciclos descritos são possibilidades decorrentes da ordem de aquisição. A ocorrência efetiva em produção está [nao verificado].

A construção deve reutilizar `travar_entrega`, `PerguntaDisputa.trava_na_ordem` e a releitura do cadastro de `_colaborador_do_evento_travado`. A ordem vale também nas etapas posteriores à conta. `app/folha/export.py:601-624`; `app/chamados/models.py:3239`; `app/ponto/services/fechamento.py:2457-2475`.

## 1.e. Efeitos defensivos da batida

| Efeito existente | Ponto de retomada necessário |
|---|---|
| `_recompute_around` | Savepoint envolvendo recomposição e emissão reativa, antes da captura existente. `app/ponto/signals.py:19-33` |
| `_julgar_dias` | Utilizar o parâmetro `usando_savepoint` já existente no receiver da batida. `app/ponto/signals.py:97-114,168-171` |
| `publicar_batida` | Isolar o SQL de `pg_notify` antes do `except` existente. `app/ponto/realtime.py:22-46` |
| Reconciliação de chamados | Savepoint próprio antes da captura existente. `app/ponto/signals.py:246-257` |
| Fechamento de adesão | Savepoint independente do anterior. `app/ponto/signals.py:269-276` |
| Emissão financeira | Savepoint para a tentativa inteira, antes da fronteira de erro já existente. `app/ponto/registro_batida.py:251-283` |

O precedente está em `invalidar_fechamento`, cuja captura sem savepoint já deixou o atomic do chamador abortado. `app/ponto/services/fechamento.py:2163-2187`.

A conversão de campos geográficos ocorre antes da gravação. Os demais receivers examinados pertencem a exclusão, escala, ausência ou alteração de posto, fora da criação normal da batida. `app/ponto/registro_batida.py:10-21,187`; `app/ponto/signals.py:61-95,175-201,289-346`.

## 1.f. O que a tarefa faz além da conta

A tarefa executa também:

- Rejunção, retratação de cobranças, revisão de premissas e fechamento pelo lastro. `app/chamados/reconciliador.py:1773-1805`.
- Fabricação de perguntas pela leitura das células atuais. `app/chamados/services/fabrica_da_celula.py:290-305`.
- Decisão automática de ponta pequena de HE, utilizando os minutos, o limite da empresa e o instante pertinente. `app/ponto/services/ponta_pequena.py:83-119`.

**A igualdade final ainda precisa ser demonstrada.** A célula representante de uma competência pode pertencer a outro dia. Se o pedido financeiro novo for tratado como evento ordinário desse dia, poderá despertar perguntas ou decisões adicionais. `app/chamados/reconciliador.py:1700-1718`; `app/chamados/services/fabrica_da_celula.py:290-305`.

Identificar os pedidos novos como financeiros na caixa JSON existente. Preservar os eventos ordinários gerados pelos sinais e os pedidos legados da REGEN. Os efeitos de chamado e HE devem conservar seus dias verdadeiros. `app/escala/models.py:2027`; `app/ponto/portas/celula.py:1748-1800`.

---

# 2. Brief integral do construtor

**Padrão:** Transactional Outbox — O-OUTBOX, com escritor único do fato, do evento e do dinheiro. `app/docs/GLOSSARIO.md:17`; `app/docs/PLANO-PADROES.md:10-23`.

**Entrada:** depois das quatro obras precedentes identificadas no contrato. Ancorar a alteração de cadastro por `form_empresa`, pelo texto de leitura de `regime_trabalhista` e pelas chamadas `atualizar_empresa` e `criar_empresa`. O patch fornecido da obra precedente altera `calendario_ponto`. O pouso efetivo está [nao verificado]. `app/colaboradores/views.py:597-654`.

Os arquivos novos abaixo são propostas. Todos os caminhos indicados estão dentro das classes permitidas pelo wrapper. `bin/codex_pergunta.sh:317-359`.

## Lote 1 — Cadastro, batida, pedido e isolamento

### ARQUIVOS

- `app/colaboradores/views.py` — `form_empresa`. `app/colaboradores/views.py:597`.
- `app/colaboradores/services/estrutura.py` — `criar_empresa`, `atualizar_empresa`. `app/colaboradores/services/estrutura.py:15-24`.
- `app/templates/colaboradores/empresa_form.html` — formulário do cadastro. `app/colaboradores/views.py:653`.
- `app/core/configuracao_efeito.py` — declaração do leitor da chave. `app/core/configuracao_efeito.py:65`.
- `app/ponto/registro_batida.py` — `registrar_batida`, `_fechamento_por_evento`. `app/ponto/registro_batida.py:171,274`.
- `app/ponto/portas/celula.py` — `emitir_evento_celula`, `_emitir_pedido_recalculo`. `app/ponto/portas/celula.py:1726,1748`.
- `app/ponto/signals.py`, `app/ponto/realtime.py` — isolamento dos efeitos defensivos. `app/ponto/signals.py:19,97,246`; `app/ponto/realtime.py:22`.
- `app/ponto/services/fechamento.py` — percurso estrito da conta imediata autorizada. `app/ponto/services/fechamento.py:2318-2433`.
- `app/ponto/tests/test_batida_recalculo_fila.py` e `app/colaboradores/tests/test_empresa_recalculo_fila.py` — novos. [nao verificado].
- `app/ponto/tests/test_selo_chokepoint_escrita.py` — prova OFF e calibração medida do teto. `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351`.

### Decisões

**1.1. Chave.** Usar `ParametroSistema`, com nome técnico proposto `batida_recalculo_na_fila`. Ausência significa desligada. Cadastro antigo sem o campo conserva o valor existente. Gravar pela porta da empresa e declarar seu leitor, seguindo o precedente `app_solicitacoes`. `app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`; `app/colaboradores/views.py:620-635`.

**1.2. OFF.** A bifurcação acontece antes das travas e consultas exclusivas do percurso ON. Aplicar somente à origem `app`, compartilhada pelas duas APIs e pela PWA. `app/api/views.py:667`; `app/api/views_core.py:656`; `app/ponto/services/triagem_batida.py:721`.

**1.3. ON.** Abrir atomic externo, tomar Empresa e Colaborador, reler cadastro, executar dedup, criar batida e executar os efeitos existentes. Emitir os pedidos financeiros dentro de savepoint, antes do commit. `app/ponto/registro_batida.py:189-236`; `app/ponto/services/fechamento.py:2457-2475`.

**1.4. Identidade do pedido.** Conservar no JSON o tipo de pedido, ID da batida, ID original da empresa, competência original, dias julgados, motivo e autoria. Uma batida distinta gera seu próprio pedido por competência atingida. `app/escala/models.py:2006-2028`; `app/ponto/portas/celula.py:1755-1764`.

**1.5. Representante.** Preferir célula do dia atingido. Procurar outra da mesma pessoa e competência pelo recorte da autoridade existente. Sem representante, executar a conta imediata autorizada. `app/ponto/services/fechamento.py:2010-2017`; `app/ponto/portas/celula.py:1748-1768`.

**1.6. Falha.** Desfazer a tentativa inteira de emissão, preservar a batida e entregar a obrigação à recuperação durável descrita em 1.c. A conta imediata utiliza modo estrito do escritor mensal. `app/ponto/registro_batida.py:251-283`; `app/ponto/services/fechamento.py:1579-1593`.

### REDs e mutantes

Arquivo `app/ponto/tests/test_batida_recalculo_fila.py` proposto [nao verificado], exceto R1.1, também no teste de cadastro.

| RED | Dado → ato → esperado pela regra | Mutante |
|---|---|---|
| R1.1 | Duas empresas sem parâmetro → criar e editar pela UI → ambas OFF; ligar uma no ensaio, somente ela passa a ON. | Default ligado ou parâmetro global. `app/core/models.py:187-212` |
| R1.2 | Mesma base, chave ausente e explicitamente desligada → passar pelas três portas reais → mesma resposta, mesmo SQL normalizado e mesma conta, admitida exclusivamente a leitura da chave. | Tomar trava, abrir atomic novo ou gerar pedido em OFF. `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351` |
| R1.3 | Jornada comum, chave ON → registrar entrada → batida e pedido visíveis juntos depois do commit; cálculo mensal ainda não executado. | Emitir em `on_commit` ou calcular antes da resposta. `app/ponto/registro_batida.py:229-236` |
| R1.4 | Mesmo instante reenviado e segunda batida efetivamente distinta → registrar ambos → reenvio conserva ID; segunda marca tem pedido próprio. | Emitir novamente no dedup ou deduplicar pedidos pendentes por célula. `app/ponto/registro_batida.py:189-202`; `app/escala/models.py:2009-2011` |
| R1.5 | Dia sem célula, outra célula na mesma competência → bater → pedido aponta representante válida e guarda o dia verdadeiro do fato. | Usar representante de outra competência ou perder a data real. `app/ponto/portas/celula.py:1755-1764` |
| R1.6 | Pessoa sem célula na competência → bater → batida gravada e conta imediata. | Inventar célula ou deixar a conta sem dono. `app/escala/models.py:2020-2028` |
| R1.7 | Duas competências atingidas; erro SQL no segundo INSERT → bater → nenhum pedido parcial, batida preservada, ambas as competências entregues à conta imediata. | Savepoint individual por pedido ou captura dentro do atomic abortado. `app/ponto/services/fechamento.py:2163-2187` |
| R1.8 | Falha SQL separadamente em cada um dos cinco efeitos defensivos → bater → batida comprometida, transação utilizável e obrigação financeira preservada. | Retirar o savepoint de cada efeito, um mutante por sítio. `app/ponto/signals.py:19-33,97-114,246-276`; `app/ponto/realtime.py:22-46` |
| R1.9 | Emissão falha e cálculo imediato falha → terminar execução → obrigação continua durável, identificável e recuperável. | Conservar somente o warning atual. `app/ponto/services/fechamento.py:2420-2433` |
| R1.10 | Entrada em competência guardada → bater → marca de chão preservada; guardas financeiras continuam vigentes. | Transformar veto financeiro em veto à marca. `app/docs/LEIS.md:78,160-161` |
| R1.11 | Registro manual com empresa ON → gravar → temporalidade existente preservada. | Aplicar a chave a qualquer origem. `app/ponto/registro_batida.py:171-236` |

### Testes atuais [nao verificado]

- Acrescentar a leitura da chave ao orçamento medido dos cenários de origem `app` em `test_selo_chokepoint_escrita.py`. Frase do aval, «com a chave desligada, a resposta e as consultas da batida são as de hoje, salvo ler a chave». `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351,380-414`.
- Preservar as expectativas de deduplicação e colisão existentes em `RegistrarBatidaGuardTest`. Frase do aval, «nenhuma batida e barrada». `app/ponto/tests/test_registrar_batida.py:32-67`.
- Preservar a atomicidade da REGEN e a autoria dos seus vetos. `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-125`.

**Estimativa:** 220–340 linhas de produção e 300–450 de teste. [nao verificado]. [nao verificado]

---

## Lote 2 — Consumidor, recuperação, travas e equivalência

### ARQUIVOS

- `app/chamados/reconciliador.py` — `consumir_eventos_celula`, `_consumir_recalculo_da_regen`, `_processar_eventos_do_colaborador`. `app/chamados/reconciliador.py:1654,1744,1773`.
- `app/chamados/management/commands/consumir_eventos_celula.py` — `_rodar`. `app/chamados/management/commands/consumir_eventos_celula.py:25`.
- `app/ponto/services/fechamento.py` — `_colaborador_do_evento_travado`, resultado da lavra e veto. `app/ponto/services/fechamento.py:1572-1625,2457-2475`.
- `app/ponto/portas/celula.py` — `baixar_pedido_recalculo`. `app/ponto/portas/celula.py:1740-1745`.
- `app/ponto/tests/test_o_outbox_celula.py`. `app/ponto/tests/test_o_outbox_celula.py:481-565`.
- `app/ponto/tests/test_ponta_pequena_prazo_evento.py`. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159-199,342-383`.
- `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py` e `app/ponto/tests/test_batida_recalculo_fila_igualdade.py` — novos. [nao verificado].

### Decisões

**2.1. Prioridade.** Na seleção, pedidos financeiros vivos e ainda sem baixa passam antes dos eventos ordinários. Dentro da prioridade conservar `criado_em, pk`. As etapas ordinárias continuam tendo oportunidade de processamento em cada execução. `app/chamados/reconciliador.py:1582,1680-1701`.

**2.2. Releitura.** Retirar o filtro temporal fixado no começo. A tarefa real consulta novamente inclusive após encontrar a fila vazia, com pequena espera limitada pelo prazo. Preservar o limite de execução de 45 segundos como ponto de partida do ensaio e a cadência existente de um minuto. `app/chamados/reconciliador.py:1544,1680-1689,1738-1739`; `app/config/crons.py:429`.

Para não converter cada teste de drenagem em espera real de 45 segundos, deixar o prazo e a espera controláveis pelos testes. A execução do comando real deve exercitar a releitura contínua. `app/ponto/tests/test_o_outbox_celula.py:505-518`.

**2.3. Relógio.** Eventos que chegam depois do começo recebem instante válido de julgamento e de baixa. Conservar `lidos` durante toda a execução, de modo que uma falha consuma apenas uma tentativa por passada. `app/chamados/reconciliador.py:1684-1689,1724-1739`; `app/ponto/services/ponta_pequena.py:110-119`.

**2.4. Travas.** Usar a leitura inicial do pedido somente para descobrir o dono. Dentro do atomic, tomar Empresa, Colaborador e então pedido por `select_for_update`; reconferir sua existência, pendência e identidade. Aplicar Empresa antes de Colaborador também nas etapas de fábrica e HE. `app/ponto/services/fechamento.py:2457-2475`; `app/chamados/reconciliador.py:1703-1718,1753-1765`.

**2.5. Competência vigente.** Reaplicar `competencia_do_fato` aos dias originais com o cadastro

[truncado em 20000 de 41012 caracteres]

## 26/12 15:21 · sessao 3cf49905b308 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 9 | proximo: esclarecer o item (5) com Ronald e seguir os itens independentes | onde: CLAUDE.md:150

## DIVERGENCIA

**1. Item (5) — bateria de host antes do verificador.**

O aval manda que “a construcao, a prova na VM e o verificador andam ja”, mas determina que “a bateria de host e o pouso daqui so largam depois das duas”. (`x_1_aval.txt:9`) [nao verificado]

A regra viva exige que a volta do meio rode a bateria de host quando o diff toca `bin/`, **ANTES do verificador**, precisamente o caso desta cura. (`CLAUDE.md:150–154`)

O próprio código aplica essa condição. (`bin/suite_impacto.py:204–217`, `bin/suite_impacto.py:296–306`)

Ronald precisa esclarecer se a espera abrange apenas a bateria do pouso ou se dispensa expressamente a bateria da volta do meio antes do verificador. [nao verificado]

## OBSERVACAO

**1. Reabertura e moratória de ferramenta.** O encerramento de 24/12 às 01:34, sua causa, o ref guardado e o hash `b60bd3341` conferem. A exceção à moratória já existe para esta fatia no RUNNER-REGISTRO-DO-JOB-1812-1305. Convém citá-la no aval. (`app/docs/BACKLOG.md:3025,3359`, `app/docs/CORTES.md:872,1679–1685`)

**2. Motivo e cura do item (1).** O bloqueio 1 procede. O laço compara cada PID colhido com `porta.pid` e sobrescreve `codigo` mesmo depois da primeira coleta. A cura deve distinguir se a porta já foi colhida por uma condição própria, pois 90 também é um código de saída possível. O retorno inicial de 90 e a espera dos demais descendentes precisam ser preservados. (`x_2_laudo_que_bloqueou.md:5`, `x_4_codigo_guardado.py:124–136`)

**3. Item (2) — o teste direto prova o bloqueio?** Sim, prova o defeito lógico no pai sob a sequência de respostas que caracteriza a reutilização do PID. [nao verificado]

O teste precisa: [nao verificado]

- Chamar a função `pai` real.
- Entregar duas coletas com o PID da porta, usando os estados brutos de `waitpid` correspondentes às saídas 1 e 0. Para saída 1, o estado bruto é 256.
- Terminar a sequência com `ChildProcessError`, assegurando que o pai consumiu ambas as coletas.
- Exigir retorno 1 e demonstrar que retirar a trava devolve 0.

Isso exercita exatamente o ramo defeituoso. A ocorrência da reutilização real de PID no kernel continua sendo uma prova distinta. (`x_4_codigo_guardado.py:124–136`, `.claude/skills/cura-e-selos/SKILL.md:16–18`)

**4. CASO-DE-ORIGEM — falta uma prova.** Nenhum dos 19 casos existentes exige expressamente que uma porta real saia com 1 dentro da unidade e produza `estado=vermelho`.

C14 usa registro sintético. C19 verifica saída 1 diretamente no pai. C7 exerce saída 75 na unidade. A execução precisa acrescentar a prova integrada dentro do arquivo de teste autorizado, para cumprir o caso de origem. (`x_5_teste_guardado.sh:80–97,114–121,199–202,261–278`, `CLAUDE.md:46–51`) [nao verificado]

**5. Contagens e tetos.**

| Afirmação | Conferência |
|---|---|
| 19 casos anteriores | Confere a existência de C1 a C19. `x_5_teste_guardado.sh:281–290` |
| 24 defeitos plantados | Relatados pelo laudo. A execução individual está [nao verificado]. `x_2_laudo_que_bloqueou.md:36` |
| 220 linhas de código e 290 de teste | Confirmado pelo laudo e pelo teto anterior. `x_2_laudo_que_bloqueou.md:33`, `app/docs/CORTES.md:1684` |
| 225 e 310 | Novos tetos expressos, com margens de 5 e 20 linhas. `x_1_aval.txt:7` |
| Um defeito plantado adicional | Total esperado de 25. A prova ainda está por fazer. `x_1_aval.txt:6` |

**6. Dispensas da bateria.** O selo guardado executa cinco casos sem barramento e dispensa 14. O corte original era de quatro executados e 11 dispensados. O novo caso direto deve executar na bateria, ajustando o seletor e a contagem de dispensas se receber o nome C20. A dispensa precisa aparecer no log da bateria. (`app/docs/CORTES.md:1605,1684`, `x_5_teste_guardado.sh:13,281–290`)

O coletor da cópia principal descarta a saída de sucesso dos selos comuns. O laudo relata que a candidata já contém a cura desse coletor. A junção deve preservar essa cura. (`bin/suite_impacto_host.sh:54–84`, `x_2_laudo_que_bloqueou.md:35`)

**7. Item (4) — mudança de encerramento clara.** O aval anterior mandava encerrar diante de verde falso novo ou teto ultrapassado. O novo manda parar a obra e devolver a decisão ao Ronald, com o caso e sua reprodução. Nenhuma volta adicional está autorizada. (`app/docs/CORTES.md:1684`, `x_1_aval.txt:8`)

Portão futuro ainda pendente não constitui vermelho do verificador. Isso é compatível com a regra da casa. A guarda dos dois scripts da prova anterior, contudo, continua sendo uma obrigação herdada. (`.claude/skills/codex-e-agentes/SKILL.md:66–67`, `app/docs/CORTES.md:1681`, `x_2_laudo_que_bloqueou.md:6`)

**8. Ordem, vagas e VM do item (5).** Além da divergência apontada, a execução deve respeitar:

- O teto de duas vagas do Codex. (`bin/codex_vagas.conf:1`, `app/docs/CORTES.md:914`)
- A exclusividade da VM durante a bateria de host e carga inicial inferior a 5. A experiência de compartilhar a VM foi encerrada. (`app/docs/CORTES.md:433,1465,1469`)
- A precedência temporária como preferência sobre esta volta da ESMERIL, preservando a ordem das demais obras. (`app/docs/CORTES.md:946,2064,2167`)
- A retirada apenas do pedido próprio ainda enfileirado. O juiz da trava continua consultando a precedência anterior, de modo que a conduta expressa no aval é necessária. (`bin/trava_teste.sh:113–118,152–164,297–319`)

**9. Itens (6), (7), (8), Proibido e Pronto.** A leitura do contrato pode ocorrer sem abrir construtor do orquestrador ou da fatia b. A semana de uma porta e a fatia b são portões herdados, respectivamente, do aval de 24/12 e do FATIA-B-CONSTROI-JA. A construção de ambos continua dependendo de nova palavra de Ronald. (`app/docs/CORTES.md:881,1402,1685`, `x_1_aval.txt:10–14`)

O pouso pode cumprir o pronto desta volta. A obra de instrumento fica **NO AR SEM EFEITO** até a primeira utilização real medida. O RUNNER.md também continua sujeito à atualização em cada colheita, pelo corte vivo que o aval omite. (`.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/CORTES.md:966`)

A medida mecânica acrescenta uma referência ao pronto do orquestrador, cujas medidas anteriores eram 276 turnos e 1,208 ponto de cota. (`app/docs/CORTES.md:880`, `x_1_aval.txt:12`)

## NAO VERIFICADO

- Reprodução de 26/12 com reutilização real do PID, resultados 2/2 e códigos 0, 3, 75 e 137. [nao verificado]
- Impacto efetivamente medido de 0 colabs e 0 min, execução dos 24 mutantes anteriores, guarda dos scripts e provas completas de pouso. [nao verificado] [nao verificado]
- `/tmp/mecanico.py`, saída das 72 h e medidas de 31,0% e 30,1%. [nao verificado]
- Estado atual das vagas, das duas obras prioritárias e da fila da VM. [nao verificado]
- Registro do novo aval no CORTES.md e demais cortes posteriores ao último registro da cópia. [nao verificado]

## 26/12 15:21 · sessao 89ad98677a72 · SMOKE-NAVEGADOR-NAO-FECHA · leitura · origem=Code

RESUMO: achado 1 | proximo: isolar tempo virtual e migrar a abertura para encerramento por veredito | onde: app/core/tests/test_smoke_chromium.py:115

## 1. ENTRADA-DE-OBRA — ABRE

Pelo rito de `CLAUDE.md:255-283`:

| Pergunta | Resposta |
|---|---|
| (1) Já faz? | Não. Existe proteção contra processo interminável, mas falta encerramento por conclusão da página nas aberturas com `--dump-dom`. `app/core/tests/smoke_processo.py:40-74` |
| (2) Quanto custa? | **536 quedas em 16 logs.** A 120 s por queda, equivalem a **17 h 52 min** de espera, fora o custo de refazer suítes. A duração individual das quedas antigas é [nao verificado]. `x_3_paradas_antigas.txt:2-17` |
| (3) Cabe em saída existente? | A cura cabe no lançador de navegador existente. Já existe um protocolo CDP de conclusão explícita que pode ser reaproveitado. `app/core/tests/smoke_feriado_chromium.js:40-73` |
| (4) Depende de juiz em obra? | A cura é de infraestrutura de teste. GAVETA usa `abre`, HAIKU tem comando próprio e LISTA está aberta. Há dependência de coordenação dos arquivos de teste. A coincidência exata com os diffs vivos é [nao verificado]. `app/core/tests/test_smoke_resolver.py:92`, `app/core/tests/test_smoke_clique_ia_perguntar.py:142-146`, `app/docs/BACKLOG.md:3049-3061` |
| (5) Teto | Proponho uma fatia, duas voltas de verificação. O teto precisa constar do contrato antes da abertura efetiva. `CLAUDE.md:277-283` |

**SMOKE-CHROMIUM-ENCERRA-0 não cobre esta parada.** A obra anterior tratou a saída prematura do Chromium. O pouso consta em `app/docs/BACKLOG.md:860`. O driver CDP trata a saída prematura e encerra após publicar o veredito, mas `abre` continua esperando `--dump-dom`. `app/core/tests/smoke_feriado_chromium.js:40-50,97-98`, `app/core/tests/test_smoke_chromium.py:115-125`.

O diff do commit `557110fab` é [nao verificado].

## 2. CAUSA

### O que está provado

- 6/19 paradas chegaram a `PASSO fim`. As 13 restantes ficaram entre passos. Todas tinham zero bytes de DOM na saída capturada. `x_1_paradas.txt:2-20`.
- `PASSO fim` é emitido antes da criação do veredito, inclusive após uma exceção capturada pela sonda. Portanto, chegar ao fim não comprova aprovação da tela. `x_2_instrumentacao.txt`, hunk de `test_smoke_resolver.py:261`.
- O helper espera o processo terminar para ler o veredito. O prazo externo de 120 s encerra o grupo e levanta a falha. `app/core/tests/test_smoke_chromium.py:115-125`, `app/core/tests/smoke_processo.py:12,40-74`.
- A sonda instrumentada corta o processo após aproximadamente 28 s, incluindo a amostragem de CPU. Ela não observa se aquelas mesmas 19 aberturas permaneceriam presas durante 120 s. `x_2_instrumentacao.txt`, hunk de `test_smoke_chromium.py:101`.
- Rodada a: 0/836 paradas. Rodada b: 19/625, ou 3,04%. Máquina e comportamento do `AbortSignal.timeout` mudaram juntos. `x_2_instrumentacao.txt:1-3`.

### Mecanismo possível

Uma hipótese comum aos dois casos é que o avanço do tempo virtual ou a finalização da captura fique condicionado a trabalho pendente do navegador. Isso explicaria tanto a sonda incompleta quanto a concluída sem saída de DOM. A presença de `Compositor` e `VizCompositorTh` nas amostras é compatível com essa hipótese, mas não identifica o bloqueio. [nao verificado]

O orçamento virtual de 4 s é distinto do prazo externo de 120 s. Há inclusive registro no código de transições CSS que não avançam sob tempo virtual. `app/core/tests/test_smoke_chromium.py:117`, `app/core/tests/smoke_processo.py:12`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:342`.

A relação causal entre compositor, pedido pendente e o prazo de 60 s do `AbortSignal` é [nao verificado]. A atribuição desse prazo ao código original também é [nao verificado] nesta cópia. A instrumentação fornecida demonstra a substituição do timeout por um sinal que nunca vence.

### Menor medida discriminante

Manter os mesmos casos, navegador, instrumentação e quantidade de aberturas. Completar o cruzamento de fatores identificado em `x_2_instrumentacao.txt:1-3`:

| Máquina | AbortSignal original | AbortSignal sem vencimento |
|---|---|---|
| pista3 | Medir | Medir |
| pista | Medir | Medir |

Registrar, por abertura, tempo real, avanço do relógio virtual, pedidos iniciados e concluídos, evento de aborto, último passo, veredito recebido e saída do processo. Depois, variar isoladamente o modo de tempo virtual e o compositor, caso a primeira medida aponte para eles. **Resultados dessas medidas: [nao verificado].**

## 3. ORIGEM — censo das portas

### `abre` — 26 arquivos chamadores externos e dois pontos de chamada no próprio módulo

Todos chegam à mesma abertura em `app/core/tests/test_smoke_chromium.py:104-125`.

- `app/core/tests/test_smoke_chromium.py:168,215`
- `app/core/tests/test_smoke_resolver.py:92`
- `app/core/tests/test_smoke_supervisao_campo.py:349`
- `app/core/tests/test_smoke_painel_campo.py:96`
- `app/core/tests/test_smoke_gaveta_do_posto.py:204`
- `app/core/tests/test_smoke_chromium_fio_geofence.py:147`
- `app/core/tests/test_hx_nao_se_captura_no_load.py:146`
- `app/core/tests/test_toast_le_o_motivo.py:93`
- `app/core/tests/test_setas_voltar_origem.py:206`
- `app/chamados/tests/test_atalho_he_na_central.py:622`
- `app/chamados/tests/test_bo_rotulo_encerrado.py:266`
- `app/colaboradores/tests/test_calendario_sete_colunas.py:159`
- `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:199`
- `app/colaboradores/tests/test_feriado_botao_cortado.py:232`
- `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:378`
- `app/colaboradores/tests/test_ui_pilulas_quebram_linha.py:70`
- `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:407`
- `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:122`
- `app/folha/tests/test_fechamento_para_folha.py:21`
- `app/folha/tests/test_raiz_disputa_col476.py:168`
- `app/folha/tests/test_retrato_folha_smoke_chromium.py:263`
- `app/folha/tests/test_smoke_gestao_folha.py:146,158`
- `app/ponto/tests/test_camera_alternativa_previa.py:172`
- `app/ponto/tests/test_o10d_troca_no_navegador.py:150`
- `app/ponto/tests/test_pergunta_da_batida_repetida.py:141`
- `app/ponto/tests/test_smoke_gestao_he_cascata.py:201`
- `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:131`

### Comando próprio com tempo virtual — 31 portas adicionais

- `app/core/tests/test_selo_popover_acao.py:163`
- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:74`
- `app/core/tests/test_smoke_clique_comunicado_criar.py:73`
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:74`
- `app/core/tests/test_smoke_clique_console_sininho.py:77`
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:78`
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:79`
- `app/core/tests/test_smoke_clique_excluir_feriado.py:79`
- `app/core/tests/test_smoke_clique_feriado_form.py:77`
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:93`
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:93`
- `app/core/tests/test_smoke_clique_grupo_criar.py:80`
- `app/core/tests/test_smoke_clique_grupo_salvar.py:87`
- `app/core/tests/test_smoke_clique_ia_perguntar.py:144`
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:81`
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:88`
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:73`
- `app/core/tests/test_smoke_retratar_1366.py:99`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:31`
- `app/core/tests/test_volta_ao_contexto_chromium.py:75`
- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:80`
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:73`
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:70`
- `app/escala/tests/test_o122_etapa2_clique.py:186`
- `app/escala/tests/test_smoke_clique_folga_calendario.py:199`
- `app/escala/tests/test_smoke_clique_wizard_preview.py:116`
- `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:93`
- `app/pautas/tests/test_smoke_clique_pauta_escrever.py:112`
- `app/pautas/tests/test_smoke_clique_pauta_feita.py:97`
- `app/pautas/tests/test_smoke_clique_pauta_lida.py:130`
- `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:99`

### CDP — quatro chamadores reais, uma implementação

Estes já têm encerramento explícito por veredito:

- `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:131,566`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:36-41,193`
- `app/core/tests/test_smoke_clique_rescisao.py:78-79,132`
- `app/ponto/tests/test_aviso_abono_portas_f2.py:669-670,692`
- Driver comum — `app/core/tests/smoke_feriado_chromium.js:40-73,144-148`.

Há também testes do protocolo com dublês: [nao verificado]

- `app/core/tests/test_smoke_chromium_interceptacao.py:217-218`
- `app/core/tests/test_smoke_feriado_encerramento.py:126-127`
- `app/core/tests/test_smoke_feriado_chromium_encerramento.py:491-497`

**A fronteira comum já existe.** `executa_com_prazo` controla o processo e seu prazo. O selo existente fiscaliza as portas de lançamento. A migração precisa alcançar as 32 portas com tempo virtual, incluindo `abre`, e reaproveitar o driver CDP. `app/core/tests/smoke_processo.py:16-74`, `app/core/tests/test_selo_smoke_processo.py:2454-2455`.

O censo é da cópia fornecida. As classes adicionais presentes no anexo da GAVETA e nos diffs vivos são [nao verificado].

## 4. CURA PROPOSTA

1. Generalizar o driver CDP existente para receber o veredito terminal da sonda. `app/core/tests/smoke_feriado_chromium.js:144-148`.
2. Fazer a conclusão depender desse evento, com tempo real para execução da página. `app/core/tests/smoke_feriado_chromium.js:201-232`.
3. Publicar veredito e erros uma única vez e encerrar o navegador. `app/core/tests/smoke_feriado_chromium.js:40-54`.
4. Preservar a limpeza de todo o grupo pelo lançador existente. `app/core/tests/smoke_processo.py:40-66`.
5. Migrar `abre` e as 31 portas próprias, preservando seus contratos de medição. `app/core/tests/test_smoke_chromium.py:104-125`.
6. RED determinístico: dublê emite o veredito correto e permanece vivo até receber encerramento explícito. A porta antiga expira. A nova deve devolver o veredito e recolher o processo. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:593-608`.
7. Contraprovas: sonda sem conclusão, saída prematura, veredito de erro e pedido necessário sem resposta devem continuar vermelhos. `app/core/tests/smoke_feriado_chromium.js:52-54,97-98,225-232`.
8. Usar o selo de lançamento existente para impedir portas antigas sobreviventes. `app/core/tests/test_selo_smoke_processo.py:2454-2455`.

Sem reabertura e sem aumento do prazo, conforme `CLAUDE.md:11-23` e a restrição desta obra. RED e cura ainda [nao verificado].

## 5. Até o pouso — classificação de suíte vermelha [nao verificado]

`^AssertionError: Prazo de` basta **para localizar falhas de prazo do lançador**, quando o traceback passa pela porta que as produz. `app/core/tests/smoke_processo.py:30,69-72`.

Para classificar a causa:

| Evidência | Conclusão autorizada |
|---|---|
| Prazo de 120 s em `abre` | A abertura não terminou no prazo. `app/core/tests/test_smoke_chromium.py:115-122` |
| `PASSO fim` e DOM de saída vazio | A sonda chegou ao final, sem entrega do resultado ao Python. `x_1_paradas.txt:2-20` |
| Veredito completo e válido, seguido de processo preso | Parada de encerramento demonstrável pelo protocolo. `app/core/tests/smoke_feriado_chromium.js:40-50` |
| Último registro `PASSO espera` | Causa da espera [nao verificado]. |
| Veredito contendo erro ou asserção de tela violada | Suíte vermelha pela medição da tela. `app/core/tests/test_smoke_resolver.py:94-104` |

**A última queda fornecida em `p15/r1_parou` prova o vencimento do processo.** Pelo traceback e pela saída vazia, a qualidade da tela e a causa específica da parada permanecem [nao verificado]. As mensagens DBus e VAAPI, isoladamente, são insuficientes. `x_3_paradas_antigas.txt`, trecho final.

A assinatura serve para triagem. Absolver a tela exige o veredito íntegro e a avaliação das asserções originais. `app/core/tests/test_smoke_resolver.py:94-104`.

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

_7155 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
