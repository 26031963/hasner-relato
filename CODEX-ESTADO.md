# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 19:16** · publicado em **26/12/2026 19:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 19:16 · sessao 556d62adb3b5 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | leitores 69 | portas da fatia 1 13 | cadastro de base sim | teto 2 voltas | proximo: aval do Ronald ao contrato | onde: app/docs/BACKLOG.md:2946
PERGUNTA: Ronald, aprova (A, recomendada) proteger as 12 portas de escala e fechar a consulta geral da IA para o perfil de posto que já existe, usando os postos cadastrados, em até 2 voltas; ou (B) incluir também a própria conta de gestão do supervisor, com um perfil de alcance limitado e revisão dos seus acessos, em duas fatias de até 2 voltas cada?

## 1. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** É obra de autorização. O juiz de visibilidade existe, mas as portas de escala consultam pessoas e vínculos sem aplicá-lo. `app/colaboradores/mixins.py:200-265`, `app/escala/views_plano_folgas.py:61-76`, `CLAUDE.md:261-262`

2. **Quanto afeta?** A sonda fornecida de 26/12 registra 26 contas com `ver_escalas`, 594 colaboradores em quatro empresas e zero contas com exposição excedente. O BACKLOG confirma as 26 contas e a ausência de exposição excedente. Dias, minutos, exposição nas demais portas e quantidade de futuros supervisores [nao verificado]. A trava quantitativa foi dispensada expressamente pelo item (2) de x_1. `app/docs/BACKLOG.md:3067`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** A autoridade existente deve ser reaproveitada, mas cadastro, aviso ou lista ao DP não corrigem a consulta que entrega pessoas de outros postos. `app/colaboradores/mixins.py:238-265`, `app/escala/views.py:357-369`, `CLAUDE.md:270-272`

4. **Depende de juiz em obra?**

   - ESCOPO-POR-BASE é a dona do juiz de visibilidade por posto. A PLANO-DE-FOLGAS-RECORTE já foi incorporada a ela. `app/docs/BACKLOG.md:2946,3067`
   - HAIKU-OPERADOR-PERGUNTA consome o juiz de colaboradores existente. Está em curso, mas seu contrato não manda substituí-lo. `app/docs/CORTES.md:2116,2242`, `app/docs/BACKLOG.md:3066`
   - GESTAO-DE-CAMPO-PAGINA-UNICA está em curso e altera as condições de escrita do vínculo de supervisão, que será entrada do juiz. Exige conferência conjunta dessa entrada. `app/docs/BACKLOG.md:3063`, `app/docs/LEIS.md:766`
   - IA-DOMINIO-POR-FERRAMENTA tem a responsabilidade pelo recorte das consultas da IA. Existe uma dependência de autorização que deve ser resolvida antes de qualquer habilitação de escala ao perfil restrito. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:11-15,34-37`
   - Outra obra viva unificando diretamente os dois juízes de visibilidade [nao verificado].

5. **Apetite.** Uma primeira fatia, com teto proposto de duas voltas, abrangendo as 12 portas registradas e uma porta adicional de isolamento da IA. Construção condicionada à resposta do Ronald. `CLAUDE.md:277-282`, `app/docs/BACKLOG.md:2946`, `app/core/views_ia.py:881-889`

O aval original e a incorporação das 12 portas conferem com a finalidade da leitura. O registro literal do novo aval x_1 na cópia [nao verificado]. `app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/docs/CORTES.md:2242`

## 2. LISTA DE HOJE

**69 leitores e portas confirmados na cópia**, contando as saídas agrupadas conforme x_2 e incluindo as seis portas de gravação de x_3. O universo completo de todas as rotas individuais por ID [nao verificado].

Na coluna de autorização, as ações são permissões RBAC efetivas, com passe de superusuário. A IA usa a união das ações e token do cliente. `app/colaboradores/mixins.py:322-349`, `app/core/ia_acoes.py:63-69`, `app/core/views_ia.py:881-936`

### Core — 12

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/core/views.py:627-656` | `/painel/` | KPI global de postos e cobertura | ver_painel_situacional | Não |
| `app/core/views.py:762-764,845-877` | `/painel/tv/` | Postos, equipe e cobertura | ver_painel_situacional | Empresa opcional |
| `app/core/services/painel_op.py:246-278`, `app/core/views.py:595-640` | `/painel/`, `/painel/lote/` | Grade, cobertura, pessoas e alertas | ver_painel_situacional | Empresa e situação opcionais |
| `app/core/busca.py:116-177,207-216`, `app/core/views.py:90-106` | `/buscar/` | Busca de posto, pessoa e chamado | Staff; também IA | Empresa opcional |
| `app/core/views_config.py:512-540` | `/configuracoes/saude/` | Total de postos e pessoas ativos | ver_saude_sistema | Não |
| `app/core/views_painel_campo.py:66-114`, `app/core/views_supervisao_campo.py:25-54` | `/gestao-de-campo/?aba=postos` ou `supervisores` | Postos, donos, equipe e turno | gerir_usuarios | Praça, estado e busca |
| `app/core/views_supervisao_campo.py:80-105` | `/configuracoes/supervisao-campo/busca/` | Candidatos a supervisor | gerir_usuarios | Ativos e ainda não supervisores |
| `app/core/views_supervisao_campo.py:89-96` | `/configuracoes/supervisao-campo/supervisores/` | Supervisores elegíveis | gerir_usuarios | Ativos |
| `app/core/views_painel_campo.py:48-64,105-114` | `/gestao-de-campo/?aba=historico` | Pessoas, contas e atividade | gerir_usuarios | Dia e busca |
| `app/core/views_painel_campo.py:116-160` | `/gestao-de-campo/<tipo>/<pk>/` e PDF | Atos de gestão por pessoa | gerir_usuarios | Alvo e dia solicitados |
| `app/core/views.py:182-220,1152-1195` | `/`, `/dashboard/dados/` | Pessoas, postos, batidas e alertas | ver_dashboard_gestao | Data e fila |
| `app/core/views.py:971-1015` | `/api/batida/<id>/detalhe/` | Nome, matrícula, posto e histórico | ver_dashboard_gestao | ID solicitado |

### Colaboradores — 22

Rotas relativas a `/colaboradores/`, salvo admin e API. `app/config/urls.py:24-26,37`

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/colaboradores/views.py:316-325,379-393` | `vincular/<cid>/painel/` | Pessoa e seletor de postos | ver_cadastro | Ativos |
| `app/colaboradores/views.py:871-902` | `postos/` | Postos e quantidade de pessoas | ver_postos | Empresa, praça, situação |
| `app/colaboradores/views.py:707-725`, `app/colaboradores/services/gaveta_posto.py:28-68` | `postos/<pid>/painel/` | Equipe e grade semanal | ver_postos + ver_cadastro | Posto solicitado |
| `app/colaboradores/views.py:1334-1338` | `novo/` | Seletor de postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1476-1481` | `<cid>/editar/` | Pessoa e postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1929-1965,2017-2032` | `beneficios/` | Pessoas e postos | ver_beneficios | Filtros opcionais |
| `app/templates/colaboradores/empresas.html:40`, `app/colaboradores/views.py:589-594` | `empresas/` | Total de postos por empresa | ver_cadastro | Empresas da UI |
| `app/templates/colaboradores/pracas.html:31`, `app/colaboradores/views.py:662-666` | `pracas/` | Total de postos por praça | ver_cadastro | Não |
| `app/colaboradores/admin.py:33-36` | `/admin/colaboradores/posto/` | Cadastro de postos | Admin Django | Filtros opcionais |
| `app/colaboradores/admin.py:75-93` | `/admin/colaboradores/devicecolaborador/`, `/admin/autocomplete/` | Aparelho, pessoa e posto | Admin Django | Busca |
| `app/colaboradores/services/geofence_raios.py:35-101` | `/api/mensageria/revisao-semanal/` | Postos com problemas de cerca | Token/IA | Critério do diagnóstico |
| `app/colaboradores/views.py:33-66,125-150` | `vincular/` | Pessoas e postos | editar_cadastro | Empresa e busca |
| `app/colaboradores/views.py:1241-1312` | `/colaboradores/` | Cadastro nominal e posto | ver_cadastro | Filtros opcionais |
| `app/colaboradores/views.py:738-759` | `postos/<pid>/colabs/buscar/` | Candidatos, matrícula e posto atual | ver_postos + ver_cadastro | Ativos fora do posto solicitado |
| `app/colaboradores/admin.py:48-51` | `/admin/colaboradores/colaborador/` | Pessoas e postos | Admin Django | Filtros opcionais |
| `app/colaboradores/views.py:1713-1724` | `usuarios/` | Pessoas, postos e logins | gerir_usuarios | Situação |
| `app/colaboradores/views.py:2845-2938,3027-3095` | `painel-situacional/` e `linhas/` | Pessoas, postos e contadores | ver_painel_situacional | Operação e filtros |
| `app/colaboradores/views.py:3098-3156,3175-3219` | `disponibilidade/` | Pessoas disponíveis e postos | ver_inconsistencias | Data e empresa |
| `app/colaboradores/views.py:3284-3302` | `pendencias-disputa/` | Pessoas na fila de disputas | ver_painel_situacional | Situação da disputa |
| `app/colaboradores/views.py:2037-2083` | `beneficios/novo/` | Seletor nominal | editar_beneficios | Ativos |
| `app/colaboradores/views.py:2159-2187` | `beneficios/exportar/` | CSV de pessoas | ver_beneficios | Competência e situação |
| `app/colaboradores/views.py:2295-2315` | `beneficios/solicitacoes/` | Pessoas e pedidos | ver_beneficios | Situação |

### Escala — 15

As primeiras 12 linhas são as portas registradas em x_3. Rotas relativas a `/escala/`. `app/escala/urls.py:8-39`, `app/docs/BACKLOG.md:2946`

| Arquivo:linha | Rota | O que mostra ou altera | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/escala/views_plano_folgas.py:25-76` | `plano-folgas/` | Pessoas, postos e folgas | ver_escalas | Empresa e posto solicitados |
| `app/escala/views.py:166-189,267-319` | `tipos/` | Pessoas, contagens e busca | ver_escalas | Filtros opcionais |
| `app/escala/views.py:357-369` | `tipos/<tid>/colaboradores/` | Nome, matrícula, empresa e posto | ver_escalas | Tipo solicitado |
| `app/escala/views.py:465-486` | `tipos/<tid>/colaboradores/buscar/` | Pessoas candidatas | ver_escalas | Ativos e disponíveis |
| `app/escala/views.py:518-546` | `folgas/` | Pessoas e contagens por calendário | ver_escalas | Vínculos do calendário |
| `app/escala/views.py:390-410` | `tipos/<tid>/excluir/` | Contagens ativas e históricas na recusa | editar_escalas | Tipo solicitado |
| `app/escala/views_plano_folgas.py:132-176` | `plano-folgas/toggle/` | Prévia e alteração de folga | editar_escalas | ID do vínculo |
| `app/escala/views_plano_folgas.py:179-252` | `plano-folgas/aplicar/` | Prévia e gravação em lote | editar_escalas | IDs solicitados |
| `app/escala/views.py:488-514` | `tipos/<tid>/colaboradores/remove/` | Encerra vínculo de pessoa | editar_escalas | Tipo e pessoa solicitados |
| `app/escala/views.py:609-659` | `folgas/<cid>/aplicar/` | Altera vínculos e células | editar_escalas | Tipo solicitado |
| `app/escala/views.py:549-605` | `folgas/<cid>/editar/` | Calendário compartilhado e vínculos | editar_escalas | Calendário solicitado |
| `app/escala/views_wizard.py:95-125` | `tipos/<tid>/wizard/salvar/` | Altera template e vínculos | editar_escalas | Tipo solicitado |
| `app/escala/services/semana_do_posto.py:232-259` | `/api/mensageria/semana-do-posto/` | Ranking semanal dos postos | Token/IA | Semana |
| `app/escala/views.py:746-772` | `cadastro-x-realidade/` e `?formato=pdf` | Lista nominal e PDF | ver_escala, singular | Juiz aplicado somente ao botão de revisão |
| `app/escala/admin.py:30-44` | `/admin/escala/escalacolaborador/` | Pessoas, postos, tipos e datas | Admin Django | Filtros do admin |

### Ponto — 2

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/ponto/worklist.py:38-99`, `app/colaboradores/views.py:3306-3322` | `/colaboradores/painel-inconsistencias-posto/` | Pessoas e lacunas por posto | ver_inconsistencias | Chamados vivos e escalas ativas |
| `app/ponto/views.py:3284-3330` | `/ponto/cobertura/disponiveis/` | Pessoas, matrículas e postos de origem | editar_cobertura | Disponibilidade |

### Demais apps — 18

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/comunicados/views.py:88-135` | `/comunicados/console/` | Seletores de pessoas e postos | gerir_comunicados | Pessoas ativas |
| `app/ferias/views.py:23-75` | `/ferias/` | Pessoas, saldos e postos | ver_ferias | Empresa e posto opcionais |
| `app/inteligencia/views.py:25-70,108-110` | `/inteligencia/` | KPIs de postos | ver_dashboard_gestao | Empresa opcional |
| `app/inteligencia/views.py:201-230,301-316` | `/inteligencia/api/<slug>/` | Listas de postos e pessoas | ver_dashboard_gestao | Empresa opcional |
| `app/relatorios/views.py:865-921` | `/relatorios/filtro-search/` | Busca de postos e contagens | ver_relatorios | Termo e IDs |
| `app/relatorios/views.py:1494-1497,1565-1567` | `/relatorios/builder/` | Seletor de postos | ver_relatorios | Empresas da UI |
| `app/relatorios/views.py:1427,1484-1488,1504-1562` | `/relatorios/builder/?formato=csv/pdf` | Pessoas agrupadas por posto | ver_relatorios | Filtros solicitados |
| `app/relatorios/views.py:1637-1678,1705-1710` | `/relatorios/ranking-furos/` | Postos, contagens e percentuais | Staff | Empresa |
| `app/relatorios/views.py:840-863` | `/relatorios/colab-search/` | Busca nominal | ver_relatorios | Termo |
| `app/folha/views_retrato.py:104-121,258-264,297-303` | `/folha/exportar/retrato/` e `retrato.pdf` | Pessoas e postos do retrato | ver_folha | Empresa e competência |
| `app/folha/views_gestao.py:21-32,55-69` | `/folha/gestao/` | Pessoas e postos | ver_folha + ver_saude_sistema | Empresa e competência |
| `app/holerite/views.py:414-463` | `/holerite/celula/<empresa>/<ano>/<mes>/` | Pessoas e postos | ver_folha | Empresa e competência |
| `app/chamados/services/disputa_emissao.py:351-359,466-476` | `/chamados/meu-atendimento/`, `/api/disputa/perguntas/` | Opções de postos | Colaborador autenticado | Empresa da pergunta |
| `app/chamados/views_resolver.py:28-31,84-105` | `/chamados/resolver/` | Pessoas, postos e praças da fila | Gestor + ver_saude_sistema | Empresa e filtros |
| `app/chamados/views_resolver.py:110-124` | `/chamados/resolver/<id>/` | Gaveta nominal | Gestor + ver_saude_sistema | ID solicitado |
| `app/api/views_mensageria.py:596-638` | `/api/mensageria/saude/` | Ranking de postos | Token/IA | Retrato global |
| `app/api/views_mensageria.py:1221-1229,1285-1325` | `/api/mensageria/pendencias-cadastro/` | Postos e pessoas com pendências | Token/IA | Cadastro ativo |
| `app/api/views_mensageria.py:2119-2153` | `/api/mensageria/semana-do-posto/?posto=...` | Pessoas e pendências do posto | Token/IA | Posto escolhido |

### Fechamento do censo

| App | Confirmados |
|---|---:|
| Core | 12 |
| Colaboradores | 22 |
| Escala | 15 |
| Ponto | 2 |
| Comunicados | 1 |
| Férias | 1 |
| Inteligência | 2 |
| Relatórios | 5 |
| Folha | 2 |
| Holerite | 1 |
| Chamados | 3 |
| API | 3 |
| **Total** | **69** |

Dos 33 leitores de x_2, todos continuam presentes na classe investigada. A tabela acrescenta 11 portas de x_3 sem duplicar o Plano de Folgas, 17 leitores de core e colaboradores, o detalhe de batida, dois leitores adicionais de escala e cinco dos demais apps. Referências nas linhas acima.

**Já recortados, fora da contagem:**

- Dashboard do supervisor. `app/core/views.py:341-358`
- Diagnóstico da gaveta do colaborador. `app/colaboradores/views.py:3222-3227`
- Rescisões e histórico de rescisões. `app/folha/views_rescisao.py:29-109`, `app/folha/views_gestao.py:84-88`
- Seleção de pessoas para troca de plantão. `app/ponto/views_troca_de_plantao.py:15,49`, `app/ponto/services/troca_de_plantao.py:47-55`

Os leitores novos comprovados incluem Gestão de Campo, Resolver e Folha Gestão. A data de nascimento das demais omissões do mapa anterior [nao verificado]. `app/docs/BACKLOG.md:3051,3056,3060`

## 3. O CADASTRO DE BASE AINDA É PRECISO?

**Sim, para cumprir o produto de 03/12. A primeira fatia pode usar o cadastro de postos já existente.** `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:646-664`

| Questão | Resposta |
|---|---|
| Onde se guarda supervisor → posto? | `PostoSupervisor.supervisor`, `posto` e `ativo`. O par é único. `app/colaboradores/models.py:646-664` |
| Tem vigência por data? | Tem `criado_em` e estado ativo/inativo, sem intervalo de vigência da atribuição. `app/colaboradores/models.py:646-664` |
| Onde se guarda conta → supervisor? | `LigacaoConta.usuario`, `colaborador`, `inicio` e `fim`. Essa ligação identifica quem usa a conta. `app/colaboradores/models.py:670-687` |
| Quem escreve? | Gestão de Campo, pela porta protegida por `gerir_usuarios`, usando o escritor de estrutura. `app/core/views_supervisao_campo.py:140-208`, `app/colaboradores/services/estrutura.py:250-301,325-375` |
| O juiz pode ler dali? | Sim. Já lê `PostoSupervisor` no ramo `supervisor_posto`. Precisa respeitar o dono efetivo que a Gestão de Campo reconhece, inclusive vínculos antigos duplicados e desligamentos. `app/colaboradores/mixins.py:221-229`, `app/colaboradores/services/estrutura.py:146-162` |

**O cuidado decisivo:** a conta de gestão ligada pela Gestão de Campo é diferente do login cadastral do colaborador. A ligação exige conta sem `user.colaborador`, enquanto o juiz de supervisor de posto procura justamente `user.colaborador`. `app/colaboradores/services/estrutura.py:310-322`, `app/colaboradores/mixins.py:154-179,221-229`

O cadastro de usuários oferece Supervisão, DP, Chefe e [nome]. O perfil Supervisor de Posto existe no cadastro de colaboradores. `app/core/views_usuarios.py:35-59`, `app/colaboradores/models.py:283-290`

Portanto, o cadastro de campo já resolve a atribuição individual de postos. O cadastro de base continua necessário para representar:

- Uma base com nome e várias praças.
- Uma conta responsável por várias bases.
- A entrada automática de um posto novo pela sua praça.
- O aviso de supervisão sem base e o tratamento gerencial de praças indefinidas.

`app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:177-190,221-237`

Sem o cadastro de base, perderíamos essas quatro capacidades previstas no aval original.

## 4. CONTRATO DA MENOR PRIMEIRA FATIA

**13 portas, teto de duas voltas, com isolamento do perfil de posto existente.** A ampliação para contas de gestão vinculadas pelo campo depende da escolha de Ronald sobre o perfil limitado. `app/docs/BACKLOG.md:2946`, `app/core/views_usuarios.py:35-59`, `app/core/ia_acoes.py:34-69`

### Origem única

O universo de pessoas vem de `get_colaboradores_visiveis`, e o de postos de `get_postos_visiveis`. Ambos já existem. A origem da atribuição individual é o cadastro de supervisão existente, com a semântica do dono efetivo. `app/colaboradores/mixins.py:200-265`, `app/colaboradores/services/estrutura.py:146-162`

É indispensável conferir também o posto do vínculo de escala. Hoje o juiz de pessoas lê o posto cadastral, enquanto o vínculo de escala guarda seu próprio posto. O RED inclui uma pessoa cadastrada no posto A, mas escalada no B. `app/colaboradores/mixins.py:258-260`, `app/escala/models.py:1007-1009`, `app/escala/views_plano_folgas.py:68-76`

### Portas e RED contratados

| Porta | RED obrigatório proposto |
|---|---|
| 1. GET `plano-folgas/` | Supervisor de A recebe somente pessoas, postos e folgas permitidos. Forçar B no endereço retorna recusa sem dados de B. `app/escala/views_plano_folgas.py:37-76` |
| 2. GET `tipos/` | HTML, HTMX, pesquisa nominal, contagens e opção de escala em uso respeitam o recorte. `app/escala/views.py:166-189,267-319` |
| 3. GET `tipos/<tid>/colaboradores/` | JSON contém somente pessoas autorizadas. `app/escala/views.py:357-369` |
| 4. GET `tipos/<tid>/colaboradores/buscar/` | Buscar nome de pessoa de B devolve zero resultados. `app/escala/views.py:465-486` |
| 5. GET `folgas/` | Nomes e contagens por calendário respeitam o recorte. `app/escala/views.py:518-546` |
| 6. POST `tipos/<tid>/excluir/` | Recusa de exclusão sem revelar contagens de vínculos alheios e sem excluir definição compartilhada. `app/escala/views.py:390-410` |
| 7. POST `plano-folgas/toggle/` | ID de B recusado na prévia e na confirmação, sem gravação. `app/escala/views_plano_folgas.py:132-176` |
| 8. POST `plano-folgas/aplicar/` | Lote contendo A e B é recusado integralmente. `app/escala/views_plano_folgas.py:179-252` |
| 9. POST `tipos/<tid>/colaboradores/remove/` | ID forjado de pessoa de B não encerra vínculo. `app/escala/views.py:488-514` |
| 10. POST `folgas/<cid>/aplicar/` | Calendário aplicado a tipo compartilhado com B é recusado antes de qualquer escrita. `app/escala/views.py:609-659` |
| 11. GET/POST `folgas/<cid>/edita

[truncado em 20000 de 24449 caracteres]

## 26/12 19:15 · sessao 889345d2e0fb · - · - · origem=Ronald (tmux)

55 entradas. VENCIDA 31 | ARQUIVO 2 | LEI 0 | PALAVRA 6 | OBRA 9 | PROVA 5 | SO-ORDEM 2.

NOTURNO-NAO-APURADO | DIFF e5c | 21/12 11:35 | VENCIDA | logs/NOTURNO-NAO-APURADO/sonda_diff_e5c/r.rc:1 rc=0 às 11:50:04; colher o mérito.

O-OUTBOX-PUSH-ANTES-DO-COMMIT | prova de ato desfeito com push | 19/12 19:27 | PROVA | alcance inicial zero; [nao verificado: prova de ato desfeito]. [nao verificado]

O155 | gerador da O50 e passivo com ! próprio | 17/12 11:19 | PALAVRA | O50 fechada sem construir, 214 células na lista DP; o contador depende de retirar células pós-demissão, passivo requer ! (app/docs/BACKLOG.md:1527,1622).

O175 | verif_c3 | 13/12 07:45 | VENCIDA | logs/O175/verif_c3/r.rc:1 rc=0 07:48:32; pouso 62519ac61.

ORACULO-E6-43-DEFEITOS | limite Codex até 10/12 04:27 | 10/12 04:27 (prazo) | VENCIDA | data passou; PROXIMO de 12/12 já registra aposentadoria; [nao verificado: linha do PROXIMO]. [nao verificado]

ORFAS-VOLTOU | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO | 20/12 12:29 | ARQUIVO | app/chamados/services/fio.py e modal_fio.html em comum (app/docs/RELATO.md:4640); O38 pousou, REABRIR encerrou sem pouso; [nao verificado: resolução da condição de pouso da REABRIR].

ORIGEM-DISPUTA-S84-RETRO | pouso_k1 | 13/12 16:56 | VENCIDA | logs/ORIGEM-DISPUTA-S84-RETRO/pouso_k1/r.rc:1 rc=0, pouso 23528f0b5.

PAR-PELO-TURNO | resposta Ronald | 17/12 14:49 | PALAVRA | PAR encerrada sem pouso por aval PAR-ENCERRA-1712-1430, donas definidas (app/docs/BACKLOG.md:3377, app/docs/RELATO.md:15241); retirar da lista de vivas.

PECA-E-PISTA-1312-2100 | PETREA wrapper e disjuntor | 13/12 21:02 | VENCIDA | fatia wrapper/disjuntor/selo pousada 4ea9994d6 em 18/12 20:07 (app/docs/BACKLOG.md:3028).

PETREA-WRAPPER-SALDO | entrada de obra | 19/12 23:09 | VENCIDA | logs/PETREA-WRAPPER-SALDO/entrada/r.rc:1 rc=0; fechada sem obra (app/docs/BACKLOG.md:3403).

PILHA-DA-BATIDA-RECALCULO-INLINE | LISTA e CAMPO | 26/12 19:06 | SO-ORDEM | deixar a vez expressa no aval; chave segue subordinada a Ronald (app/docs/CORTES.md:2212-2213).

PORTA-DO-EXPORT-SEM-BECO | pouso_e1 | 18/12 08:37 | VENCIDA | logs/PORTA-DO-EXPORT-SEM-BECO/pouso_e1/r.rc:1 rc=0, pouso b488a493a.

PORTA-MEDE-A-QUE-VAI-SAIR | carimbo da porta de 23/12 | 22/12 19:45 | PROVA | carimbo de 22/12 tinha uma divergência; [nao verificado: carimbo de 23/12] (app/docs/RELATO.md:259).

POUSO-REGRAVA | pouso da frase na skill | 22/12 19:45 | VENCIDA | logs/POUSO-REGRAVA-NA-SKILL/pouso_1/r.rc:1 rc=0, a34ccafb6 no ar em 22/12 22:07 (app/docs/BACKLOG.md:1420).

PUBLICADOR-NUMA-PASSADA | inteira cj2 dos SELOS-LENTOS | 20/12 10:06 | OBRA | logs/SELOS-LENTOS-CENSO-300/inteira_cj2/r.rc:1 rc=9; falta prova exitosa do comboio; PISTA-PESO fechada posteriormente (app/docs/BACKLOG.md:2950).

PWA-CIRCULO-TEXTO-INTERVALO | pouso_reg6 da ESMERIL | 26/12 17:15 | OBRA | janela exclusiva do registro impede junção na main; falta rc do pouso (app/docs/BACKLOG.md:3044; [nao verificado: pouso_reg6]).

Q-VIVAS-LEITORES-SEM-JUIZ | pouso_ja14 | 20/12 18:13 | VENCIDA | logs/Q-VIVAS-LEITORES-SEM-JUIZ/pouso_ja14/r.rc:1 rc=0, pouso 02f8a79ea (app/docs/BACKLOG.md:1736).

RC1-2-VENCENDO-EXCLUI-VENCIDO | entrada_c1 | 12/12 21:23 | VENCIDA | rc=0 colhido 21:25, 0 afetados (app/docs/RELATO.md:10600); a última linha do PROXIMO diz nada.

RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | ordem dos escritores de ausência | 30/11 00:51 | VENCIDA | LOST-UPDATE 1b3b1f618 e DP-LOTE d0c687aea no ar; passou a saída simples sem obra própria (app/docs/BACKLOG.md:833,2537,2715).

REGUA-DO-PERIODO | construtor_c1 da dona | 17/12 12:12 | VENCIDA | logs/REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE/construtor_c1/r.rc:1 rc=0 às 12:23:00.

RELATO-ENXUTO-1212-1305 | pouso CRON | 12/12 13:15 | VENCIDA | CRON pousada 8efc5be9a em 12/12 (app/docs/BACKLOG.md:886), embora o r.rc antigo não exista.

REMEDE-FIM-DE-FESTA-0412 | pouso da E4B | 04/12 23:16 | VENCIDA | dd003c450 pousado, r.rc=0, deploy OK (app/docs/RELATO.md:6708); ainda conferir a célula de contrato (app/docs/BACKLOG.md:850).

RESOLVER-F1 | smoke do Ronald | 22/12 12:18 | PALAVRA | smoke nominal falta demonstrar (app/docs/BACKLOG.md:2592).

ROTULO-APLICADA-SEM-BATIDA | pouso O38 | 20/12 12:47 | VENCIDA | a682f237e em 21/12, obra fechada com O38 (app/docs/BACKLOG.md:2547).

SAIDA-NOTURNA-NO-DIA-CERTO | K1 ORDEM-CADASTRO-CELULA | 21/12 07:50 | VENCIDA | K1 no ar em bdf65214a e 2f0783f3f, 23/12 21:38 (app/docs/BACKLOG.md:2235).

SELO-ALARME-NO-BWRAP-1212-0058 | construtor_c1 | 12/12 00:59 | VENCIDA | logs/SELO-ALARME-NO-BWRAP-1212-0058/construtor_c1/r.rc:1 rc=0, absorvida pela LIMPEZA-2 [nao verificado: linha PROXIMO].

SELO-LE-O-RELATO-ROTACIONADO | volta_c2 | 06/12 19:54 | OBRA | rc=1 por selo de alarme; c3 depois também rc=1 por host, espera cura dos selos (app/docs/RELATO.md:6892,6903,6928). Falta prova exitosa da volta.

SELO-PERFORMANCE-RESPOSTA-NO-FUTURO | inteira_c49b da SAIDA | 13/12 05:13 | VENCIDA | logs/SAIDA-NOTURNA-NO-DIA-CERTO/inteira_c49b/r.rc:1 rc=0; pouso a4ef445af (app/docs/BACKLOG.md:3011).

SELO-SO-QUANDO-MUDA-1212-0840 | construtor_c2 | 12/12 09:34 | VENCIDA | logs/SELO-SO-QUANDO-MUDA-1212-0840/construtor_c2/r.rc:1 rc=0; e2132d093.

SELOS-DE-HOST-VERMELHOS-NO-MAIN | volta_o1 dos SELOS-LENTOS | 18/12 02:15 | OBRA | logs/SELOS-LENTOS-CENSO-300/volta_o1/r.rc:1 rc=1; falta prova verde dessa volta.

SELOS-LENTOS | inteira_k1 do comboio de host | 13/12 13:26 | VENCIDA | logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1 rc=0; pouso 9a9ce8eb9 (app/docs/BACKLOG.md:1544).

SITUACAO-LEITOR-CRU | inteira_pouso_c11_p2 | 03/12 19:21 | VENCIDA | logs/SITUACAO-LEITOR-CRU/inteira_pouso_c11_p2/r.rc:1 rc=0 cert=0; pouso c06ed46c7.

SMOKE-NAVEGADOR-NAO-FECHA | pouso da LISTA | 26/12 16:04 | OBRA | leitura do veredito e encerramento do navegador; RELATO registra arquivo da GAVETA em comum (app/docs/RELATO.md:24138,24217); [nao verificado: nome exato do arquivo].

SMOKE-PRAZO-CURTO-DEMAIS | inteira_comboio4 | 13/12 07:19 | VENCIDA | logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/inteira_comboio4/r.rc:1 rc=0; pouso 67bf17b71 (app/docs/BACKLOG.md:3012).

SUITE-POR-IMPACTO | decisão Ronald | 05/12 10:52 | PALAVRA | tentativa congelada no CORRIGE-NOITE-0512-1050; [nao verificado: novo aval]. [nao verificado]

TELA-DO-COLAB-NAVEGADOR-V2 | aval novo | 23/12 02:27 | PALAVRA | volta encerrada, bloqueios permanecem; [nao verificado: novo aval].

TELA-VOLTA-AO-CONTEXTO | final_c6d | 04/12 02:50 | VENCIDA | logs/TELA-VOLTA-AO-CONTEXTO/final_c6d/r.rc:1 rc=0 APROVADO; pouso 7869d27e3.

TESTE-RETRATADA-INTERMITENTE | inteira_p1b da ORFAOS | 17/12 00:05 | VENCIDA | logs/ORFAOS-DOS-CENSOS-DE-HOST/inteira_p1b/r.rc:1 rc=0; pouso 242458ef5 (app/docs/BACKLOG.md:3389).

TIPO-NA-FONTE | pouso ATELA e RED item 3 | 06/12 17:03 | PROVA | ATELA pousada effbd15e4 (app/docs/BACKLOG.md:2314); falta provar o RED específico que lê a porta da ata (app/docs/RELATO.md:6744; [nao verificado: RED]).

TOLERANCIA-SEM-LEITOR | INTERVALO na valoração da pausa | 17/12 14:35 (topo 20/12) | VENCIDA | teto da pausa batida no ar d45c06645 em 22/12; INTERVALO fechada (app/docs/BACKLOG.md:1867,2962).

TRAVA-DA-VM-POR-CHEGADA | construtor_t2 ESMERIL | 20/12 21:58 | VENCIDA | logs/ESMERIL-DA-FABRICA/construtor_t2/r.rc:1 rc=0 22:07:44.

TRIAGEM-DAS-PENDURADAS | Codex leitura | 30/11 01:03 | VENCIDA | r.rc=0 01:13, aplicada em b6d106c7d (app/docs/RELATO-ARQUIVO.md:58192,58219).

TRIAGEM-TOPO-1212-1820 | aval corrigido Ronald | 12/12 18:21 | PALAVRA | substituído pelo 1826; nada marcado pelo próprio aval (app/docs/BACKLOG.md:3400).

TRIAGEM-TOPO-1212-1826 | confere/r.rc | 12/12 18:28 | VENCIDA | logs/TRIAGEM-TOPO-1212-1826/confere/r.rc:1 rc=0; aval superado (app/docs/BACKLOG.md:3399).

TRIAGEM-TOPO-1212-1951 | confere/r.rc | 12/12 19:56 | VENCIDA | logs/TRIAGEM-TOPO-1212-1951/confere/r.rc:1 rc=0; fechada com 10 marcas (app/docs/BACKLOG.md:3395).

TXT-RESCISAO-DOMINIO | parte A da FOLHA-GESTAO-ETAPA-2 | 26/12 14:15 | OBRA | usa a lista/gaveta da mesma tela, reorganizada pela parte A; app/folha/views_gestao.py:41-45,84-88 e app/docs/CORTES.md:2208-2209.

UI-GAVETA-ESCRITOR-UNICO | caso real | 18/12 22:38 | PROVA | 1 candidato em 90 dias; falta caso de erro demonstrado (app/docs/BACKLOG.md:3418).

UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO | main congelada por COBPARC e O10-D | 17/12 06:40 | VENCIDA | prazo alternativo de 17/12 08:00 passou; 103884bac no ar (app/docs/BACKLOG.md:2316).

UI-RESCISAO | SMOKE e fila de pousos vazia | 06/12 18:16 | SO-ORDEM | deixar até conferir a fila; SMOKE pousou 557110fab (app/docs/BACKLOG.md:860); [nao verificado: fila vazia].

V3-BATERIA-DE-CASOS-PELA-REGRA | O280 | 26/12 11:23 | OBRA | turno aberto com crédito depende da cura O280, motor de cálculo e produtor do período (app/docs/BACKLOG.md:1780,1782).

VAO-DA-JORNADA-JUIZ | contratos estruturais 20/20 | 05/12 18:30 | PROVA | a fatia restante da ESMERIL-V2 ainda requer 20/20 e ! motor (app/docs/BACKLOG.md:2437).

VIGIA-ORFAS-NO-ESTADO | ordem dos instrumentos | 30/11 00:51 | ARQUIVO | bin/relato.sh em comum com PUBLICADOR-NUMA-PASSADA (app/docs/BACKLOG.md:2225,3392; bin/relato.sh:50-53).

VINCULO-DE-HOJE-FORA-DO-CENSO | host_t3 ESMERIL | 21/12 06:22 | OBRA | logs/ESMERIL-DA-FABRICA/host_t3/r.rc:1 rc=9; falta cura do censo no teto e volta verde.

VOLTA-DO-MEIO-1212-0032 | volta_c80 da FOLHA | 12/12 00:36 | OBRA | logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/volta_c80/r.rc:1 rc=1; falta resultado esperado apesar do próprio pouso 6d4b3f393.

WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | pouso_e2 | 18/12 03:20 | VENCIDA | logs/WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA/pouso_e2/r.rc:1 rc=0; pouso 283c6f0a1.

## 26/12 19:13 · sessao b375a2750a16 · - · - · origem=Ronald (tmux)

45 obras, VENCIDA 24 | ARQUIVO 3 | LEI 2 | PALAVRA 5 | OBRA 3 | PROVA 6 | SO-ORDEM 2.

A-TELA-PARTE-2 | pouso da FOLGA-TRABALHADA-RESOLVE | 21/12 | OBRA | ambas usam o juiz do botão Resolver dia; FOLGA encerrou sem pouso, redefinir destino (app/docs/RELATO.md:6399; app/docs/BACKLOG.md:1165).
A4-PUSH-E-BOTAO-DA-ESPERA | inteira_cb2/r.rc da UI-PILULA | 20/12 | VENCIDA | rc=0, 20991 testes verdes (app/docs/RELATO.md:4249).
A4-PUSH-FILA-DO-VERIF-PB2 | verif_g3/r.rc do AVISO-ABONO | 20/12 | VENCIDA | rc=0, verificador colhido com um bloqueio próprio do AVISO (app/docs/RELATO.md:4592).
ABONO-X-SAIDA-ANTECIPADA | red_c2b/r.rc e pouso SMOKE | 04/12 | VENCIDA | rc=0 no x_2; SMOKE pousada 557110fab em 06/12 (app/docs/BACKLOG.md:860).
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF | leitura_c1 e chegada dos PDFs | 11/12 | LEI | leitura_c1 rc=0; PR000573 recebido, faltam PR000655 e RS000041 (app/docs/RELATO.md:7715,7734).
ABSOLVIDA-PELA-FOLGA | aval novo | 23/12 | PALAVRA | encerrada sem construir (app/docs/BACKLOG.md:2771).
ANEXO-CORTADO | aval novo do Ronald | 14/12 | PALAVRA | espera expressamente registrada (app/docs/BACKLOG.md:3385).
API-RETIDOS-ROTULO | laco_c8/r.rc | 16/12 | VENCIDA | rc=0, parte 2 fechada sem pouso (app/docs/RELATO.md:11860).
APP-LE-PROXIMA-BATIDA | nova versão nativa | 17/12 | PROVA | contrato para Android e iOS, [nao verificado: versão distribuída com cura] (app/docs/BACKLOG.md:2549).
APP-MENSAGENS | E4C D05 e RAIZ F1 | 20/12 | OBRA | MSG-2 usa porta única criada pela MSG-1 (app/docs/RELATO.md:4272-4273).
ATELA-PERGUNTA-PROPRIA-SEM-PAR | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | pousada em effbd15e4 (app/docs/BACKLOG.md:2314).
ATOMICIDADE-PORTA-NO-MAIN | construtor_c1a/r.rc | 12/12 | VENCIDA | pousada em c3f1a165d (app/docs/BACKLOG.md:2716).
AUDITA-REGISTROS | aval Ronald | 18/12 | PALAVRA | limpeza/reorganização exige aval, [nao verificado: linha do PROXIMO, x_2].
AVAIS-1712 | sombra_1/r.rc | 17/12 | VENCIDA | quatro sondas colhidas rc=0 (app/docs/RELATO.md:15009).
BECO-FATIA-3-EXPORT-FORA | aval novo | 23/12 | PALAVRA | fechada com lista ao DP, apenas nova autorização reabre (app/docs/BACKLOG.md:1563).
BECO-FIO-FECHADO-CELULA-ABERTA | dinheiro_r2331/r.rc | 06/12 23:32 | VENCIDA | DINHEIRO 1 rc=0; pouso efetivo 703fa07b3 após revert (app/docs/RELATO.md:7032,7058).
BLOQUEIO-POR-ACHADO-1212-1840 | confere/r.rc e decisão | 12/12 | VENCIDA | conferência rc=0, aval retirado sem executar; não aplicar texto (app/docs/RELATO.md:10736; app/docs/BACKLOG.md:3398).
BO-[nome]-719 | três dias sem retenção até 03/12 | 30/11 | PROVA | prazo passou, [nao verificado: ausência de retenção nos três dias, x_2]. [nao verificado]
BO-ROTULO-FILA-DO-LAUDO-J1 | pouso_rd5b/r.rc | 20/12 | VENCIDA | rc=0, merge 86c488ede (app/docs/RELATO.md:3716).
BO-ROTULO-TERCEIRO-VOCABULARIO | próxima lavra do Retrato | 19/12 | PROVA | pousada, [nao verificado: conferência dos dias 13 e 16 após lavra] (app/docs/BACKLOG.md:2759).
CANARIO-MODELO | confere_aval/r.rc | 11/12 | VENCIDA | rc=0 e decisão da via registrada (app/docs/RELATO.md:8288).
CASO-DE-ORIGEM-1812-0825 | PETREA e lista | 18/12 | VENCIDA | PETREA 4ea9994d6, lista rc=0 (app/docs/BACKLOG.md:3028; app/docs/RELATO.md:16064).
CENTRAL-DE-ACAO-GAVETA | p19/verif/r.rc | 26/12 19:08 | OBRA | última volta, resultado decide junção ou encerramento (app/docs/BACKLOG.md:3052; x_2, r.rc ausente).
CENTRAL-DE-ACAO-LISTA | pouso da GAVETA | 26/12 19:06 | ARQUIVO | app/chamados/views_resolver.py:84,110; lista e gaveta compartilham frase/juiz de caso (app/docs/CORTES.md:2139).
CERCA-DO-DEV-0612 | janela até 07/12 14:33 | 06/12 | VENCIDA | data ultrapassada, falta verificar medição (app/docs/BACKLOG.md:2431).
CHAMADO-INTERNO-NA-GAVETA-DO-COLAB | construtor_e3/r.rc | 26/12 19:08 | VENCIDA | rc=0 às 19:08:33 no x_2, [nao verificado: linha do rc fora da cópia]; fatia 2 segue em prova.
CHAMADOS-NAO-LIDO-FORA-DA-TELA | fatia 2 CHAMADO-INTERNO e LISTA | 26/12 | ARQUIVO | app/api/views_core.py:311,313; contador compartilhado e universo visível fornecido pela fatia anterior (app/docs/CORTES.md:2258-2263).
[nome]-NA-IMPRESSAO | RAZAO-DA-SOBRA e simulação item 1 | 12/12 | PROVA | RAZAO pousada c45e9d33a, obra fechada pela medida; [nao verificado: simulação original] (app/docs/RELATO.md:6657,10976-10977).
CODEX-CUSTO-POR-OBRA | ordem/vaga | 30/11 | SO-ORDEM | Soltar pouso na vez, pré-requisito CLAUDE-MD-ENXUTO já pousado (app/docs/BACKLOG.md:1001,1123).
CODEX-FAZ-TUDO-WRAPPER-2 | célula velha | 30/11 | VENCIDA | pousada c8fe9d364 (app/docs/BACKLOG.md:2078).
CODEX-UPDATE-1212-0750 | pouso do comboio PAR+INTERVALO | 17/12 | SO-ORDEM | Deixar até Ronald revisar sequência de troca, PAR encerrou sem pouso (app/docs/CORTES.md:862; app/docs/BACKLOG.md:2198).
CONFERENCIA-MAO-DUPLA-1312-1940 | pouso da PETREA | 13/12 | VENCIDA | wrapper e disjuntor pousados 4ea9994d6 (app/docs/BACKLOG.md:3028).
COPIAR-TIPO-PERDE-HORARIO | entrada_c1/r.rc | 12/12 | VENCIDA | rc=0, obra própria não abre (app/docs/RELATO.md:10593; app/docs/BACKLOG.md:835).
CRON-MORTO-APARECE-1212-1226 | entrada/r.rc | 12/12 | VENCIDA | rc=0 (app/docs/RELATO.md:9491).
CRON-NAO-CABE-SOMBRA-155-MIN | data 25/12 04:05 | 23/12 | VENCIDA | prazo passou, [nao verificado: resultado do crons.sh check] (app/docs/BACKLOG.md:890).
CRON-NAO-CABE-SOMBRA-87-MIN | inteira_c22/r.rc | 12/12 | VENCIDA | rc=0, pouso 8efc5be9a (app/docs/RELATO.md:9592; app/docs/BACKLOG.md:886).
CURA-DE-FASE-NO-OP-APOS-FALHA | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 | VENCIDA | própria obra pousada e8b7816b9, fechada pela entrada posterior (app/docs/BACKLOG.md:2983; commit no x_2).
CUSTO-DE-COORDENACAO-TURNOS-0912-1830 | limite Codex até 10/12 | 09/12 | VENCIDA | prazo passou, aval substituído (app/docs/BACKLOG.md:3015).
CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | primeiro efeito real de B1 | 18/12 | PROVA | [nao verificado: registro de agente poupado com filho vivo] (app/docs/CORTES.md:926).
CUSTO-DE-COORDENACAO | os dois rc | 02/12 | VENCIDA | pousada ba5074c67 (app/docs/RELATO.md:14160).
DESLIGADO-PORTA-DO-CHAMADO | caso real | 20/12 | PROVA | fatia 2 apenas registrada, [nao verificado: novo caso real] (app/docs/BACKLOG.md:2391).
DIA-DA-BATIDA-JUIZ-UNICO | palavra de Ronald sobre TXT 12 | 26/12 | PALAVRA | medir novamente antes de gerar, cura após entrega declarada (app/docs/BACKLOG.md:1946).
DIETA-CODEX-1212-0055 | inteira_p1/r.rc | 12/12 | VENCIDA | pouso d3b518723 (app/docs/RELATO.md:9609).
DISJUNTOR-B3-TARDIO | ACORDA e V6-FURO-OUTPUT | 04/12 | ARQUIVO | bin/disjuntor.py, V6 fechada sem vez, DISJUNTOR congelada; rever destino (app/docs/BACKLOG.md:2483,2589).
E2-PAI-FECHADO-COM-DISPUTA-VIVA | lei E2 | 30/11 | LEI | quatro perguntas do dossiê e registro sem construir (app/docs/RELATO.md:13212; app/docs/BACKLOG.md:2388).

## 26/12 19:13 · sessao d19c4709589f · - · - · origem=Ronald (tmux)

44 entradas. VENCIDA 24 | ARQUIVO 1 | LEI 0 | PALAVRA 5 | OBRA 8 | PROVA 4 | SO-ORDEM 2.

EC141-JORNADA-42H-1012-1110 | construtor_txt12_l1 | 26/12 17:33 | VENCIDA | rc=0 às 19:07:11 (logs/EC141-JORNADA-42H-1012-1110/construtor_txt12_l1/r.rc:1); colher o cadastro conforme app/docs/BACKLOG.md:2044.

EMENDA-V3-1212-1845 | conferência | 12/12 18:42 | PROVA | Falta rc; excluível por substituição expressa (app/docs/BACKLOG.md:3397).

EMENDA-V3-1212-1850 | conferência | 12/12 18:45 | VENCIDA | logs/EMENDA-V3-1212-1850/confere/r.rc:1, rc=0; superada (app/docs/BACKLOG.md:3396).

EMENDA-V3-1212-1950 | conferência | 12/12 19:56 | VENCIDA | logs/EMENDA-V3-1212-1950/confere/r.rc:1, rc=0; superada (app/docs/BACKLOG.md:3394).

EMENDA-V3-1212-2015 | inteira_k1 | 13/12 13:26 | VENCIDA | logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1, rc=0; pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3393).

ENTRADA-COM-APETITE | construtor_ea1 | 20/12 19:21 | VENCIDA | logs/ENTRADA-DE-OBRA-1112-1620/construtor_ea1/r.rc:1, rc=0 às 19:26:15.

ENTRADA-LOTE-2312 | lote 2 | 23/12 14:09 | VENCIDA | logs/ENTRADA-LOTE2-2312/r.rc:1, rc=0 às 14:29:33.

ENTRADA-LOTE2-2312 | resultado da leitura | 23/12 14:09 | VENCIDA | logs/ENTRADA-LOTE2-2312/r.rc:1, rc=0 às 14:29:33.

ESCADA-PELA-COTA-1312-1825 | LIMPEZA-3-ORIGEM | 18/12 23:32 | VENCIDA | Pouso f1be46164 em 24/12 (app/docs/BACKLOG.md:3029).

ESCOPO-POR-BASE | contrato_2612 | 26/12 19:06 | OBRA | Falta resultado do contrato de recorte dos leitores de escala, logs/ESCOPO-POR-BASE/contrato_2612/r.rc ausente (app/docs/BACKLOG.md:2946).

ESCREVER-CORTA-PAUTA-EM-SILENCIO | censo_1 | 17/12 14:26 | VENCIDA | logs/ESCREVER-CORTA-PAUTA-EM-SILENCIO/censo_1/r.rc:1, rc=0; fechada sem obra (app/docs/BACKLOG.md:1854).

ESMERIL-DA-FABRICA | inteira_reg6 | 26/12 18:57 | OBRA | Falta inteira do registro para certificar a árvore antes do pouso, logs/ESMERIL-DA-FABRICA/inteira_reg6/r.rc ausente (app/docs/BACKLOG.md:3025).

EXAME-NOTURNO-SEM-VEREDITO | HAIKU-OPERADOR-PERGUNTA | 26/12 04:56 | ARQUIVO | eval/harness.py e eval/juiz.py em comum; extensão da parte (f) (app/docs/RELATO.md:23773).

FANTASMAS-CRONICOS-1212-1312 | sonda | 12/12 13:15 | VENCIDA | logs/FANTASMAS-CRONICOS-1212-1312/sonda/r.rc:1, rc=0; tabela colhida (app/docs/RELATO.md:9536).

FERIADO-L097-HERANCA-D1 | DIFF na sombra | 06/12 14:47 | PROVA | Falta DIFF próprio da comp 10; herança afeta HE100 no motor (app/docs/BACKLOG.md:2375).

FILA-LIVRE | entrada_hj068 | 20/12 20:05 | VENCIDA | logs/FILA-LIVRE/entrada_hj068/r.rc:1, rc=0 às 20:05:07.

FIO-DUP | ! B3 | 04/12 00:00 | PALAVRA | Protegida pelo aval desta leitura; resposta e pouso be537f593 registrados (app/docs/RELATO.md:12135,13497).

FOLHA-GESTAO-ETAPA-2 | vez atrás da PILHA | 26/12 13:49 | SO-ORDEM | Deixar na vez, tela de consulta independente do escritor da batida (app/folha/views_gestao.py:55; app/ponto/registro_batida.py:276).

GESTAO-DE-CAMPO-PAGINA-UNICA | construtor_l2 | 26/12 19:06 | OBRA | rc=2 em logs/GESTAO-DE-CAMPO-PAGINA-UNICA/construtor_l2/r.rc:1; falta resultado válido do lote 2 (app/docs/BACKLOG.md:3063).

GRADE-FOLGA-GERADOR | lista do DP | 19/12 17:56 | PROVA | Fora da entrada, depende de nova evidência do defeito no gerador (app/docs/BACKLOG.md:1134; [nao verificado: retorno do DP]).

HAIKU-OPERADOR-PERGUNTA | construtor_v3b | 26/12 18:36 | OBRA | Falta resultado da cura e suas provas antes de juntar (app/docs/BACKLOG.md:3066; logs/HAIKU-OPERADOR-PERGUNTA/construtor_v3b/r.rc ausente).

HAIKU-OPERADOR | HAIKU-OPERADOR-PERGUNTA | 26/12 02:01 | OBRA | A etapa de perguntas implementa os leitores oficiais que compõem os olhos da obra maior (app/docs/CORTES.md:928,2106).

HOLERITE-SHARE-WEBVIEW | verif_c1 | 13/12 07:45 | VENCIDA | logs/HOLERITE-SHARE-WEBVIEW/verif_c1/r.rc:1, rc=0; pouso ffbefbfed (app/docs/BACKLOG.md:2009).

HOOK-STOP-9G-1012-1335 | vaga depois dos produtos | 13/12 05:26 | SO-ORDEM | Soltar pouso quando pronto, mantendo a fila; nenhum conflito específico provado (app/docs/BACKLOG.md:3021; [nao verificado: diffs pendentes]).

INSTRUMENTO-SO-COM-EFEITO | inteira_pouso3_p2 | 03/12 17:32 | VENCIDA | logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso3_p2/r.rc:1, rc=0 cert=0; pouso 0dc008ed3, x_2.

INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | pouso_comboio7 | 13/12 09:47 | OBRA | logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/pouso_comboio7/r.rc:1, rc=3; falta recibo do comboio completo; pouso próprio 149a38f6d consta (app/docs/BACKLOG.md:3008).

INTERVALO-SEM-PREVISTO | E4B e SMOKE | 04/12 08:07 | VENCIDA | E4B dd003c450 e SMOKE 557110fab pousadas (app/docs/RELATO.md:6708,6830).

JUIZ-VE-AVAIS-1112-2245 | censo do disjuntor | 11/12 22:47 | VENCIDA | Censo rc=0 (app/docs/RELATO.md:8453); pouso 40e30c8b8, x_2.

JULGA-B3-INCREMENTAL | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 20:02 | VENCIDA | Pouso próprio 6f2df8585 e efeito medido (app/docs/BACKLOG.md:2429).

JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | pouso_j1 | 16/12 19:23 | VENCIDA | logs/JUSTIFICATIVA-ADMIN-FORA-DA-PORTA/pouso_j1/r.rc:1, rc=0, 076f44eb1.

JUSTIFICATIVA-PAGA-O-PERIODO | dossie_2312 | 23/12 14:48 | VENCIDA | logs/JUSTIFICATIVA-PAGA-O-PERIODO/dossie_2312/r.rc:1, rc=0; entrada concluída (app/docs/BACKLOG.md:2576).

LACO-SUITE-1112-0820 | pouso | 11/12 08:37 | VENCIDA | f02977b26 no ar (app/docs/BACKLOG.md:2998).

LEI-PELO-CODEX-1112-0120 | pouso | 11/12 08:37 | VENCIDA | 0844e7bab no ar (app/docs/RELATO.md:7889); a trava é o recibo, não uma decisão de lei.

LEIS-NA-VOLTA | ! B3-NAO-SEI-TRIAGEM | 04/12 13:21 | PALAVRA | Inteira verde, pouso sujeito ao B3 (app/docs/RELATO.md:23079,23111).

LIMPEZA-1-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3361).

LIMPEZA-2-ALARME-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3362).

LIMPEZA-3-DISCO-1212-0935 | censo | 12/12 09:33 | VENCIDA | logs/LIMPEZA-3-DISCO-1212-0935/censo/r.rc:1, rc=0; substituída (app/docs/BACKLOG.md:3402).

LIMPEZA-3-DISCO-1212-1318 | passada da retenção | 13/12 18:29 | PROVA | Falta comprovar baixa das 101 cópias após pouso e136489d6 (app/docs/BACKLOG.md:3401; [nao verificado: efeito da retenção]).

LISTA-DE-QUARENTENA | ordem | 30/11 00:51 | OBRA | Depende do juiz colab_em_quarentena que deve nascer na QUARENTENA-DO-COLAB (app/docs/BACKLOG.md:837,929).

LOST-UPDATE-AUSENCIA | ! Ronald B3 | 14/12 03:09 | PALAVRA | Protegida pelo aval desta leitura; Ronald respondeu e o pouso 1b3b1f618 consta (app/docs/RELATO.md:637,11702).

MAIN-ESCALA | resposta ao ! | 04/12 10:47 | PALAVRA | Protegida pelo aval desta leitura; resposta E4B-NAMEERROR corrigiu a premissa (app/docs/PROMPTS.md:3487).

MAPA-TRAVAS | corte de ordem | 20/12 18:31 | PALAVRA | Entrada concluída, as filhas dependem de corte para entrar na ordem (app/docs/BACKLOG.md:2234,2239).

MENOS-E-MAIS-1112-1615 | confere_pousam_ja | 11/12 17:36 | VENCIDA | logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/r.rc:1, rc=0; pouso 50a0afb51, x_2.

MOTOR-PASSA-O-TURNO-A-VOLTA | INTERVALO-PRE-ASSINALADO-CONTRATO | 20/12 03:52 | OBRA | INTERVALO pousada d45c06645 (app/docs/BACKLOG.md:2962); fatia da DIA, requer medida residual da volta do intervalo (app/docs/BACKLOG.md:959; app/escala/regua_defesa.py:454).

## 26/12 19:12 · sessao c646377c4d47 · - · - · origem=Ronald (tmux)

Conferidas as 12 portas de escala, todas ainda sem recorte por ator. A fatia está registrada expressamente em `app/docs/BACKLOG.md:2946` e ratificada em `app/docs/CORTES.md:2242`.

Há três condicionantes para o contrato:

- A conta de gestão ligada ao colaborador pelo campo não é reconhecida hoje como `supervisor_posto`. A UI de usuários não oferece esse perfil. `app/colaboradores/models.py:668-687`, `app/colaboradores/mixins.py:154-179,221-229`, `app/core/views_usuarios.py:35-59`.
- O juiz de pessoas usa posto cadastral, enquanto as telas mostram posto do vínculo de escala. O RED precisa cobrir a divergência entre eles. `app/colaboradores/mixins.py:258-260`, `app/escala/views.py:166-189`, `app/escala/views_plano_folgas.py:61-76`.
- `ver_escalas` também abre o Copiloto, cuja autorização atual permite ferramentas sem recorte individual. A obra própria está registrada. O isolamento dessa porta é condição adicional de entrega. `app/core/ia_acoes.py:11-15,34-37,63-69`, `app/core/views_ia.py:882-886`, `app/docs/BACKLOG.md:832`.

A lista detalhada das 12 portas e respectivos RED foi encaminhada ao agente principal. Contagem de escala para o censo ampliado, 15 entradas: as 12 portas, o contador semanal já em x2, Cadastro x Realidade HTML/PDF e a leitura de vínculo no Django admin. `app/escala/urls.py:8-39`, `app/escala/services/semana_do_posto.py:232-259`, `app/escala/views.py:746-772`, `app/escala/admin.py:30-44`.

## 26/12 19:12 · sessao 9d7589413db1 · - · - · origem=Ronald (tmux)

**15 leitores anteriores confirmados, 3 leitores novos comprovados e 2 leitores adicionais identificados, cuja data de nascimento é [nao verificado].** Referências e contagem por aplicação encaminhadas ao agente principal.

A autorização `ver_escalas` também abre o Copiloto por meio da união das ações permitidas. A proteção da primeira fatia precisa contemplar essa porta antes de qualquer concessão de acesso. `app/core/ia_acoes.py:34-37,65-69`; `app/core/views_ia.py:879-889,929-932`.

## 26/12 19:12 · sessao c51b615c447b · - · - · origem=Ronald (tmux)

Censo conferido e enviado ao agente principal. **34 leitores** agrupados por saída ao usuário, sendo 11 em core, 22 em colaboradores e 1 em ponto. Dos 17 do mapa anterior sob minha responsabilidade, todos permanecem. Data de nascimento dos leitores adicionais [nao verificado].

A Gestão de Campo acrescenta cinco leitores de postos, supervisores, candidatos e histórico, todos protegidos por `gerir_usuarios` (app/core/views_painel_campo.py:84-160; app/core/views_supervisao_campo.py:25-105).

A concessão futura de `ver_escalas` também exige considerar o Copiloto, cuja autorização atual aceita qualquer ação da união do mapa, incluindo aquela permissão (app/core/ia_acoes.py:34-37,63-69; app/core/views_ia.py:881-889). Nenhum arquivo foi alterado.

## 26/12 19:09 · sessao c107e27a98a6 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: seguir os quatro itens na vez definida | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O texto tem autoridade de corte Ronald (CLAUDE.md:211-215).

**OBSERVACAO**

1. **(1) CAMPO:** a espera pela LISTA cai expressamente. A ordem anterior registrada em app/docs/CORTES.md:2213 e app/docs/BACKLOG.md:3063 fica emendada. Escopo, teto e portões de pouso permanecem exigíveis (CLAUDE.md:175-178).

2. **(1) LISTA:** continua esperando a GAVETA no ar ou encerrada. A sequência sigilo, Gaveta, EC141 está confirmada em app/docs/CORTES.md:2330. As três correções do QUATRO-RESPOSTAS continuam valendo (app/docs/CORTES.md:2165-2169).

3. **(1) PILHA:** continua depois da LISTA e da PAGINA-UNICA, antes da parte A da Folha. O BATIDA-RESPONDE-ANTES e o TARDE-TRES-ITENS são compatíveis com o novo corte. Nenhum outro aval conflitante identificado na cópia (app/docs/CORTES.md:2212-2214; app/docs/BACKLOG.md:826).

4. **(1) Arquivos comuns:** identificados `painel_campo.html` e `estrutura.py`. A LISTA consome `donos_dos_postos`, enquanto o CAMPO altera o escritor `por_postos_supervisor`. A junção da última obra sobre a primeira respeita a L-107 (app/colaboradores/services/estrutura.py:146-164; app/docs/CORTES.md:2133,2213; app/docs/LEIS.md:135). A PILHA também compartilha `estrutura.py` com o CAMPO (RELATO:24225, anexo).

5. **(2) ENTRADA-DE-OBRA:** a dispensa expressa do bloqueio pela pergunta (2) é escolha de produto do Ronald, com precedente na própria GESTAO-DE-CAMPO. As perguntas (1), (3), (4) e (5) continuam obrigatórias (app/docs/LEIS.md:631,669; CLAUDE.md:258-289). A ACORDA fatia 2 consta como pousada em 4f68724a8 (app/docs/BACKLOG.md:2434).

6. **(2) Contrato:** o código distingue supervisão por empresa de supervisor por posto. `get_colaboradores_visiveis` já utiliza o recorte de postos para `supervisor_posto`. O contrato precisa considerar essa diferença ao avaliar a necessidade do cadastro BASE e as permissões de escala (app/colaboradores/mixins.py:213-226,251-260,322-347; app/docs/BACKLOG.md:2946).

7. **(3) Fila e moratórias:** corrigir trava comprovadamente vencida e devolver a obra à sua posição respeita DEPENDENCIA-PUXA, a ordem do BACKLOG e TUDO-ANDA. Nenhuma ferramenta nova é autorizada. Eventual defeito deve ser registrado com referência à fatia TRAVA-VENCIDA-FONTE já existente (.claude/skills/fila-e-dossie/SKILL.md:25-36; app/docs/PROMPTS.md:3677; app/docs/BACKLOG.md:1543,3365; app/docs/LEIS.md:140).

8. **(3) `rc_sem_colher.py`:** há três causas possíveis para a omissão da ESCOPO-POR-BASE:
   - Pastas de obra sem atualização nas últimas 24 horas ficam fora do universo (bin/rc_sem_colher.py:155,238-243).
   - O leitor exige a chave literal `- travada por:`, e o reconhecimento de pouso exige o ID da obra (bin/rc_sem_colher.py:174,613-618,639-645).
   - A confirmação da dependência ainda consulta o BACKLOG, enquanto o fim da própria obra também consulta commits. É a duplicidade de fonte já registrada (bin/rc_sem_colher.py:431-456,663; app/docs/BACKLOG.md:1543).

9. **(4) e Proibido:** compatíveis. A leitura cabe ao Codex após os construtores indicados, respeitando a exclusividade da bateria de host, a janela do registro, o TXT da 12, as permissões e as paradas por lei ou `!` (app/docs/LEIS.md:673; app/docs/CORTES.md:2289-2292,2330; CLAUDE.md:193-207).

10. **Pronto:** os quatro PROXIMO fornecidos já refletem a nova ordem, inclusive a espera da ESCOPO-POR-BASE somente para leitura e contrato. A tabela operacional das travas e o contrato são entregas compatíveis, observando o teto de 25 linhas por seção de marco do RELATO (x_3_estado_de_hoje.txt:2,8,14,21-23; app/docs/LEIS.md:157).

**NAO VERIFICADO**

- Existência de terceiro arquivo compartilhado entre CAMPO e LISTA. Os diffs completos e os contratos dos lotes não foram fornecidos [nao verificado].
- Qual das condições do `rc_sem_colher.py` efetivamente impediu o alerta antes das 19:06. Falta o PROXIMO anterior e seus metadados [nao verificado].
- A contagem de 317/354 travas, os mapas completos, o término dos construtores das 18:05 e o estado atual da bateria de host [nao verificado].
- Registro do próprio aval SOLTA-O-QUE-SO-A-ORDEM-SEGURA-2612-1910 no commit da cópia [nao verificado]. [nao verificado]

## 26/12 19:09 · sessao 5de617f6d1c1 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere diff, RED e mutantes | onde: app/core/views_ia.py:28

**Os doze sítios corrigidos**

- `core/views_ia.py:92` → `core/views_ia.py:96`
- `core/views_ia.py:532` → `core/views_ia.py:532`
- `core/views_ia.py:909` → `core/views_ia.py:915`
- `core/views_ia.py:949` → `core/views_ia.py:996`
- `core/views_ia.py:1016` → `core/views_ia.py:1013`
- `relatorios/views.py:1549` → `relatorios/views.py:1554`
- `relatorios/views.py:1550` → `relatorios/views.py:1550`
- `ferias/test_a3_situacao_de_ferias.py:426` → `ferias/test_a3_situacao_de_ferias.py:424`
- `ferias/test_a3_situacao_de_ferias.py:496` → `ferias/test_a3_situacao_de_ferias.py:489`
- `ferias/test_a3_situacao_de_ferias.py:596` → `ferias/test_a3_situacao_de_ferias.py:593`
- `ferias/test_a3_situacao_de_ferias.py:972` → `ferias/test_a3_situacao_de_ferias.py:966`
- `ferias/test_a3_situacao_de_ferias.py:1003` → `ferias/test_a3_situacao_de_ferias.py:998`

**Ciclo de imports.** A inspeção estática transitiva alcançou 37 módulos locais, sem caminho de importação de topo até `relatorios.views`. A referência de retorno permanece dentro de `_ler_cadastro` (`app/core/ia_catalogo.py:448-449`). Inicialização efetiva do Django [nao verificado].

**Conferência.** Sintaxe aprovada em memória nos três arquivos. A comparação por AST confirmou os doze imports removidos, os demais preservados e os corpos equivalentes após a qualificação dos nomes. Nenhuma asserção mudou.

**RED e mutante.** O RED existente consta no anexo x_1. Para cada sítio, o mutante consiste em restaurar individualmente o import tardio original e suas referências. O motivo esperado da reprovação é o símbolo ou módulo ausente no commit em produção (`bin/tests/test_import_tardio_contra_o_ar.sh:1-22`). Execução do mutante e suite [nao verificado].

LEI-AKITA: origem=app/core/ia_catalogo.py:15-32, testemunha=app/docs/LEIS.md:60, RED=bin/tests/test_import_tardio_contra_o_ar.sh:1-22, quem-mais-le=app/core/urls.py:15-16 e app/core/context_processors_ia.py:10, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:08 · sessao ff7521adfa0b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir diff, RED, mutantes e suite | onde: app/chamados/tests/test_e4b_c6_memoria.py:159

- `test_RED_fio_entra_no_runtime_pela_acao_real` — dublê do universo do titular corrigido, asserções anteriores preservadas e envio único pelos dois canais exigido. `app/chamados/tests/test_e4b_c6_memoria.py:159-177`

Mutantes a conferir:

- Remover o dublê deve reproduzir o erro informado no anexo x_4.
- Suprimir qualquer um dos avisos deve reprovar a respectiva asserção. `app/chamados/tests/test_e4b_c6_memoria.py:176-177`

Somente o arquivo autorizado mudou. Sintaxe e `git diff --check` conferidos. Execução do teste, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/tests/test_e4b_c6_memoria.py:165, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_e4b_c6_memoria.py:159, quem-mais-le=app/chamados/services/fio.py:1096, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:07 · sessao 8326653aef55 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/core/regua_cct.py:299

Construção do lote 1 concluída, com 26 novos testes escritos. Conferência estática dos 11 arquivos Python realizada por AST. Execução dos testes e certificação [nao verificado]. [nao verificado]

## Decisões e alterações em relação ao x_3

- Três vigências gerais semeadas reversivelmente, com 44h/1, 42h/2 e 40h/2. `app/core/migrations/0018_carga_semanal.py:13`
- Repousos obrigatórios na linha geral e nulos na particular, protegidos pela porta e pelo banco. `app/core/models.py:225`, `app/core/services/carga_semanal.py:78`
- Autoridade única de consulta singular e em lote, com minutos e fonte pelo posto e folgas pela vigência geral. `app/core/regua_cct.py:299`, `app/core/regua_cct.py:339`
- Posto resolvido pelo vínculo do dia solicitado. Lacunas devolvem valores vazios. `app/core/regua_cct.py:329`, `app/core/regua_cct.py:375`
- Porta do x_3 preservada, com autorização, serialização, idempotência e trilha estrita na mesma transação. `app/core/services/carga_semanal.py:24`, `app/core/services/carga_semanal.py:53`, `app/core/services/carga_semanal.py:64`
- Formulário condiciona o campo de folgas à regra geral. Lista e correção apresentam a carga em horas, com o aviso explícito sobre a folha. `app/templates/core/config/carga_semanal_form.html:46`, `app/templates/core/config/carga_semanal.html:25`, `app/core/configuracao_efeito.py:262`
- Rotas e acesso pelo hub reancorados sobre a configuração atual. `app/core/urls.py:73`, `app/templates/core/config/hub.html:46`
- Fábrica do motor preservada. A comparação estática com a base encontrou somente a inclusão de `incluir_carga=False` na chamada à régua. `app/core/regua_cct.py:510`

## Defeitos a plantar

Os números abaixo referenciam `app/core/tests/test_carga_semanal.py`. A morte dos mutantes permanece [nao verificado].

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Tornar o fim exclusivo | `test_fim_inclusivo_nas_duas_fases_fechadas`, linha 80 |
| Tornar o início exclusivo | `test_inicio_inclusivo_nas_duas_viradas`, linha 84 |
| Consultar a lotação atual | `test_posto_do_dia_vence_lotacao_atual_e_ausencia_de_vinculo`, linha 88 |
| Usar os repousos particulares | `test_posto_altera_so_minutos_e_fonte_em_todas_as_fases`, linha 97 |
| Usar a fonte geral quando o posto fornece os minutos | Mesmo teste, linha 97 | [nao verificado]
| Preencher a lacuna com carga padrão | `test_lacuna_explicita_e_posto_sem_geral`, linha 105 |
| Consultar individualmente cada par do lote | `test_lote_uma_consulta_e_mesma_resposta_singular_sem_cache`, linha 113 |
| Conservar resultado após gravação | Mesmo teste, linha 113 | [nao verificado]
| Acrescentar uma segunda consulta à régua | `test_regua_consulta_carga_uma_vez`, linha 132 |
| Omitir carga em algum regime | `test_geral_independe_do_regime_inclusive_cct_aplicada`, linha 143 |
| Alterar parâmetros convencionais | `test_controle_da_regua_anterior_e_da_impressao_do_motor`, linha 163 |
| Consultar ou injetar carga na fábrica | `test_parametros_do_motor_iguais_sem_cadastro_com_geral_e_com_posto`, linha 179 |
| Retirar a recusa de sobreposição da porta | `test_porta_recusa_sobreposicao_inclusive_no_fim_geral_e_posto`, linha 211 |
| Retirar cada restrição de sobreposição do banco | `test_postgres_recusa_sobreposicao_fora_da_porta`, linha 221 |
| Permitir repousos no posto ou omiti-los no geral, na porta ou no banco | `test_porta_e_banco_exigem_repousos_so_na_linha_geral`, linha 234 |
| Recusar períodos consecutivos | `test_aceita_periodos_em_dias_consecutivos`, linha 246 |
| Permitir período invertido na porta ou no banco | `test_recusa_periodo_invertido_na_porta_e_no_banco`, linha 251 |
| Dispensar motivo, fonte ou autor | `test_recusa_motivo_fonte_ou_usuario_ausentes`, linha 261 |
| Retirar a idempotência da criação | `test_repetir_criacao_grava_uma_linha_e_uma_trilha`, linha 277 |
| Estender vigência ou retirar a trilha do encerramento | `test_encerrar_preserva_historia_e_a_correcao_tem_antes_e_depois`, linha 288 |
| Omitir a trilha da desativação | `test_desativar_com_antes_depois_autor_motivo_e_reenvio`, linha 306 |
| Retirar `estrito=True` ou a transação | `test_falha_de_auditoria_desfaz_criacao_e_correcoes`, linha 318 |
| Dispensar `gerir_usuarios` na tela ou na porta | `test_supervisao_sem_permissao_nao_grava_pelo_post_nem_pela_porta`, linha 339 |
| Exigir folgas particulares ou omitir o aviso da folha | `test_dp_grava_posto_pela_tela_e_reexibe_recusas`, linha 354 |
| Impedir o cadastro geral pelo DP | `test_dp_pode_preencher_lacuna_geral_com_as_folgas_pela_tela`, linha 378 |
| Permitir alteração da carga pela tela de encerramento | `test_tela_de_correcao_so_altera_a_vigencia`, linha 387 |
| Retirar a idempotência ou a reversão da semente | `test_semente_reexecutavel_e_reversao_restrita_as_fases`, linha 397 |
| Omitir a semeadura na migration | `test_migration_de_esquema_vai_volta_e_vai_de_novo`, linha 416 |

## Consultas adicionais

Contagem estática pelo caminho do código.

| Caminho | Consultas adicionais |
|---|---:|
| `regua_para` com carga, `app/core/regua_cct.py:389` | +1 por chamada |
| `cargas_nas_datas`, `app/core/regua_cct.py:315` | 1 por lote não vazio |
| `get_motor_cct`, `app/core/regua_cct.py:510` | 0 |
| Fechamento, espelho, alimentação, esmeril e juízes pela fábrica | 0 |
| Leitor direto de `app/folha/export.py:380` | +1 por chamada |

Optei pelo seletor `incluir_carga=False` na fábrica para preservar o orçamento dos caminhos de apuração. Tetos efetivos de desempenho [nao verificado].

## Censo do contrato

Contagem por AST da declaração real: **39 → 45 CONSUMIDO; 64 → 72 declarações**.

- Consumidos: `inicio`, `fim`, `posto`, `minutos_semana`, `repousos_semana`, `ativo`.
- Cadastro: `fonte`, `motivo`.

`app/core/configuracao_efeito.py:238`, `app/core/tests/test_contract_configuracao_nao_mente.py:253`

## Testes anteriores alterados [nao verificado]

- `test_sem_sindicato_devolve_legal` — `app/core/tests/test_regua_para.py:32`
- `test_date_continua_passando` — `app/core/tests/test_regua_valida_tipo.py:63`
- `test_o_numero_do_E0_esta_de_pe` — `app/core/tests/test_contract_configuracao_nao_mente.py:230`

Os dois primeiros incorporam os três campos publicados pela régua. O terceiro incorpora o censo efetivo. [nao verificado]

**Pendente da sessão:** regeneração do MAPA, execução do RED, mutantes, migration, suíte, prova de sombra 12/01 e APROVA-DIFF. Resultados [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/services/carga_semanal.py:64, testemunha=app/core/regua_cct.py:299, RED=app/core/tests/test_carga_semanal.py:80, quem-mais-le=app/core/regua_cct.py:510 e app/folha/export.py:380, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:05 · sessao 1ac633a918af · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suite e opus final | onde: app/templates/core/_drawer_generico.html:12

### Quatro curas

- **(i) HE:** lote transporta `data:minutos`, confere a fotografia sob a trava e nomeia as recusas. `app/chamados/services/resolver_he.py:82,120`
- **(ii) Fim da página:** conta as linhas presentes, considera ambos os marcadores e recalcula após a atualização coletiva. `app/templates/chamados/partials/_js_resolver.html:170`
- **(iv) Resposta atrasada:** abertura aposentada descarta conteúdo, erro, callbacks, eventos e mantém a promessa pendente. `app/templates/core/_drawer_generico.html:12,88`
- **(v) Resposta perdida:** memória por chamado e ato, com confirmação de reenvio pelo `hxConfirm`. `app/templates/chamados/partials/_js_resolver.html:373,398`

### Defeitos a plantar

| Mutante | RED correspondente |
|---|---|
| Enviar somente datas no lote de HE | `app/core/tests/test_smoke_resolver_portas.py:195` |
| Suprimir a conferência dos minutos | `app/chamados/tests/test_resolver_atos.py:498,510` |
| Aceitar minutos ausentes ou ilegíveis | `app/chamados/tests/test_resolver_atos.py:522` |
| Ignorar linhas, marcadores ou retorno ao começo | `app/core/tests/test_smoke_resolver_portas.py:453` |
| Suprimir o recálculo após a folga coletiva | `app/core/tests/test_smoke_resolver_portas.py:500` |
| Suprimir a aposentadoria ao fechar ou trocar de gaveta | `app/core/tests/test_smoke_drawer_resposta_atrasada.py:145,156,163` |
| Entregar erro ou resolver a promessa aposentada | `app/core/tests/test_smoke_resolver_portas.py:812` |
| Suprimir memória, confirmação, cancelamento ou liberação após resposta verdadeira | `app/core/tests/test_smoke_resolver_portas.py:746,752,758` |
| Compartilhar a incerteza entre casos ou atos | `app/core/tests/test_smoke_resolver_portas.py:764` |

### Testes existentes ajustados [nao verificado]

- `app/chamados/tests/test_resolver_atos.py:436` — `test_lote_antigo_preserva_autorizacao_de_outro_admin`.
- `app/chamados/tests/test_resolver_atos.py:574` — `test_lote_nomeia_entrada_invalida_e_dia_fora_do_periodo`.
- `app/chamados/tests/test_resolver_decide.py:640` — `test_ciencia_nos_dias_mostrados_diz_qual_nao_entrou`.
- `app/chamados/tests/test_resolver_decide.py:1236` — `test_o_ato_diz_se_fica_no_mesmo_caso`.
- `app/core/tests/test_smoke_resolver.py:346,400,420` — expectativas do fim da página.

### Censo da gaveta

- Reaberturas intencionais pelo Raio-X, seleção de dia, casos da Resolver e avanço automático. `app/templates/chamados/partials/_raiox_lente.html:5`, `app/templates/core/partials/_painel_campo_dia.html:6`, `app/templates/chamados/partials/_resolver_pessoa.html:27`, `app/templates/chamados/partials/_js_resolver.html:118`.
- Central fecha a gaveta para abrir o painel do fio. `app/templates/chamados/painel_gestao.html:658,526`.
- `abrirPainelColab` consome a promessa para reabrir o calendário. `app/templates/core/_drawer_generico.html:129`.

Escritores externos ao componente, preservados:

- `app/templates/chamados/partials/_busca_arquivados.html:70`
- `app/templates/chamados/partials/_meus_arquivados.html:50`
- `app/static/js/geo-colab-map.js:38`
- `app/templates/chamados/fio_colaborador.html:318`
- `app/templates/chamados/painel_gestao.html:619`
- `app/templates/colaboradores/partials/_gaveta_posto_script.html:143,180,231`
- `app/templates/holerite/_lote_drawer.html:19`
- `app/templates/ponto/partials/_troca_de_plantao.html:46`

### Verificação pendente

AST dos oito arquivos Python editados conferido. Node indisponível no ambiente. Chromium, RED-CERTO, mutantes e suíte **[nao verificado]**. [nao verificado]

A Central e a lista de colaboradores declaram `base.html` literalmente. O teste troca exclusivamente o template-pai durante a prova da casca app. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:118`.

O registro posterior da trava de Cobrar permanece para a sessão, em `app/docs/BACKLOG.md:3050`, fora dos arquivos autorizados nesta volta.

LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12 e app/chamados/services/resolver_he.py:82, testemunha=app/ponto/portas/he.py:254 e app/templates/chamados/resolver.html:37, RED=app/core/tests/test_smoke_drawer_resposta_atrasada.py:145 e app/core/tests/test_smoke_resolver_portas.py:195, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 26/12 18:53 · sessao b9a1a49c17df · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: corrigir item (3); demais itens seguem | onde: app/core/tests/test_contract_direcao_a16.py:112
ITENS: 1 verde | 2 verde | 3 vermelho | 4 verde | 5 verde [nao verificado]

## DIVERGENCIA

**D1 — Item (3).** O aval manda subir o import ao topo e ressalva somente ciclo de import (`x_1_aval.txt:7`). O contrato HX-DIRECAO-A16 estabelece: `chamados -> ponto no TOPO: PROIBIDO` e `ponto -> chamados no TOPO: so de modulos da lista INERTE` (`app/core/tests/test_contract_direcao_a16.py:22-29,112-135`). A restrição vale mesmo sem ciclo.
Correção necessária: ressalvar também os contratos estruturais vigentes e encaminhar seu encaixe pela PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:40-46`).

## OBSERVACAO

1. **Item (1) — Lancador.** A chamada reutiliza o checador existente, preservando a fonte única e a volta do meio. O precedente de alteração de lançadores em `logs/` como conduta consta em `app/docs/CORTES.md:1462`. Nenhuma proibição aplicável foi encontrada (`CLAUDE.md:29-30,150-154`).

2. **Item (1) — Contrato e VM.** A nova regra de pista deve ter o contrato de cinco linhas no RELATO antes da implantação (`.claude/skills/fila-e-dossie/SKILL.md:36`). Preservar a exclusividade da bateria e a coordenação existente em `x_4_conduta_da_vm_nos_lancadores.txt:24-43`.

3. **Item (2) — Retornos reais do checador:**
   - Commit inexistente ou cópia sem repositório Git: cada `git show` falha e retorna `None`. Saem `IMPORT_TARDIO no_ar=... acusados=N`, `IMPORT_TARDIO FALHOU -- 500 agendado...` e acusações `o MODULO ... nao existe no que esta no ar`. **rc 1**, potencialmente com muitos acusados (`bin/import_tardio_contra_o_ar.py:141-147,176-184,204-216`).
   - Executável `git` ausente: `FileNotFoundError` não tratado, traceback, rc 1 sem veredito (`bin/import_tardio_contra_o_ar.py:144,222`).
   - `COMMIT_NO_AR` ausente ou vazio: tenta o stamp. Sem ambos, imprime `IMPORT_TARDIO FALHOU: nao sei qual commit esta no ar ...` e retorna **rc 2** (`bin/import_tardio_contra_o_ar.py:45-55,150-156`).

4. **Item (2) — Distinção sem alterar o checador.** Validar previamente a existência de Git, a raiz da cópia com `git rev-parse --show-toplevel` e o commit com `git rev-parse --verify --end-of-options "$COMMIT_NO_AR^{commit}"`. Há precedente dessas validações em `bin/suite_impacto.py:188-204`. O rc isolado é insuficiente.

5. **Item (2) — Interseção.** Sim, perde antecipadamente o caso em que o ar atual contém X, a obra de baixo remove X e a empilhada ainda importa X tardiamente. Somente a segunda rodada acusa. A bateria após o pouso da primeira continua sendo o portão que captura esse caso (`bin/import_tardio_contra_o_ar.py:196-202`, `x_1_aval.txt:6`).

6. **Item (2) — Mudança do ar.** O checador fixa o commit no início. A prova pode envelhecer antes da bateria. Passar `COMMIT_NO_AR` somente à chamada individual, pois o selo posterior lê o stamp vivo montado na candidata e a jaula não elimina essa variável do ambiente (`bin/import_tardio_contra_o_ar.py:45-55,150`, `bin/suite_impacto_host.sh:235-237,358`).

7. **Item (3) — Teto.** O vermelho de construção anterior à primeira verificação pode ser corrigido fora da contagem de voltas (`CLAUDE.md:150-154,277-282`, `x_3_relato_de_26_12.txt:1`). Limites específicos de correções continuam exigíveis. Há exemplo de até duas correções em `app/docs/CORTES.md:2148` e de vermelho de regra da casa sem gastar volta em `app/docs/CORTES.md:2193`. A resposta de 25/12 confere com `app/docs/PROMPTS.md:4404`.

8. **Item (4).** Compatível com a conduta de medir pela ferramenta real e registrar a prova, sem interromper a bateria em curso (`CLAUDE.md:29-30`, `x_1_aval.txt:8,10`).

9. **Item (5) — Outra regra e selos.** A skill também fixa o conteúdo da volta (`.claude/skills/suite-e-pistas/SKILL.md:20-24`) e deve ser alinhada no futuro pouso, conforme `CLAUDE.md:363-366`. O escopo da bateria é cobrado por `bin/tests/test_suite_impacto.py:791-825,920-924`. O teste de selo avulso trata chamadas a `bin/tests/`, permitindo a distinção do Python direto (`bin/tests/test_suite_impacto.py:685-688`). Preservar também o contrato de rc (`bin/tests/test_volta_intermediaria_rc.sh:117-132,164-171`).

10. **Proibido e Pronto — Verdes.** Mantêm L-005, L-107, bateria integral e caso de origem (`app/docs/LEIS.md:63,135`, `bin/suite_impacto_host.sh:20-76`, `CLAUDE.md:46-49`). O futuro encaixe deve acompanhar pouso de instrumento, conforme L-105 (`app/docs/LEIS.md:133`).

## NAO VERIFICADO

- Execução efetiva nos commits 454c6073a e 40d837635, medição de um minuto e número atual de commits pendentes [nao verificado].
- Estado atual da VM, do deploy.stamp e dos lançadores externos além do anexo fornecido [nao verificado]. [nao verificado]
- Caminho exato do teste de férias entre os 12 acusados. O checador exclui diretórios `tests/`, mas pode alcançar testes fora deles (`bin/import_tardio_contra_o_ar.py:160-167`).
- Registro deste novo aval no CORTES, BACKLOG e RELATO [nao verificado].

## 26/12 18:53 · sessao 3f4de16f50fa · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code conferir o duble antigo e certificar RED, mutantes e suite | onde: app/chamados/tests/test_e4b_c6_memoria.py:159

**Cura entregue**

- Uma consulta a `chamados_do_colab` protege os dois canais. `app/chamados/services/fio.py:1096`
- Gravação, transição de status, título, corpo, URL, tratamento de exceção e retorno preservados. `app/chamados/services/fio.py:1085-1110`
- Teste pelo POST administrativo, cobrindo os seis módulos internos e os comuns antigo e arquivado, com e sem encerramento. `app/chamados/tests/test_chamado_interno_fatia2.py:328`
- Os dois envios da resposta rápida são os únicos que transportam diretamente o texto do chamado. O aviso delegado de regularização usa dados da disputa. `app/chamados/services/fio.py:1059,1098,1106` e `app/chamados/services/acoes_disputa.py:131-155`

**Contratos existentes**

- E4B-C12, sítio E08, exige a chamada exata a `transicionar_com_pauta`. Preservada. `app/chamados/tests/e4b_c12_sitios.json:436`
- **Bloqueio identificado:** o teste em memória do fechamento pelo fio usa um dublê sem suporte à consulta de visibilidade agora exigida. Execução [nao verificado]. O teste permanece intacto, conforme o brief. `app/chamados/tests/test_e4b_c6_memoria.py:159` e `app/chamados/tests/test_e4b_classe_e_memoria.py:167,301,351`

**Defeitos a plantar**

| Mutante | Asserção que deve pegar |
|---|---|
| Retirar a guarda dos dois canais ou somente do Web Push | `test_chamado_interno_fatia2.py:345` | [nao verificado]
| Retirar a guarda somente do FCM | `test_chamado_interno_fatia2.py:346` |
| Subordinar a gravação ou o status à visibilidade | `test_chamado_interno_fatia2.py:340-343` |
| Impedir o envio aos comuns antigos, arquivados ou encerrados | `test_chamado_interno_fatia2.py:348-351` |

Sintaxe e `git diff --check` conferidos nos dois arquivos. RED, mutantes, suite e caso de produção 4389 [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fio.py:1096, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_chamado_interno_fatia2.py:328, quem-mais-le=app/chamados/views.py:765,1056 e app/chamados/services/acoes_chamado.py:311, juizes novos=0, padrao=Single Source of Truth.

## 26/12 18:05 · sessao 37698b08c96e · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 40d8376357048f091f49a96034ce730d0978d70b | proximo: repetir selo host, certificar recorte, defeitos plantados e suite inteira; leitura final opus | onde: app/chamados/views_arquivar.py:20

**1. Conserto de forma.** Confirmado. Os hashes dos dois arquivos coincidem com os do x_9. Invertendo exclusivamente o deslocamento dos imports, reproduzi os dois hashes anteriores declarados no anexo. Mesmos nomes, mesmas funções, nenhuma outra linha nesses arquivos. `app/chamados/views_arquivar.py:20,203-208`, `app/relatorios/views.py:17,1083-1099`

Nenhuma mudança no resultado das portas pela leitura estática. Execução nesta árvore [nao verificado].

**2. Ciclo.** O caminho de carregamento termina em `janela_colab.py`, cujo único import de topo é `django.utils.timezone`. As dependências de modelos, fio e ponto permanecem dentro das funções. Nenhum ciclo introduzido pelas duas novas arestas. `app/config/urls.py:28-30`, `app/chamados/urls.py:2-4`, `app/relatorios/urls.py:3`, `app/chamados/services/janela_colab.py:15,40-71`

**3. Import tardio.** O outro import acrescentado pela fatia, `_is_gestor`, aponta para função preexistente. O import de `ChamadoColaborador` aponta para modelo preexistente. O x_10 registra somente as duas ocorrências agora deslocadas. O checador examina imports dentro de funções. `app/relatorios/views.py:1084-1085`, `app/chamados/views.py:42`, `app/chamados/models.py:41`, `bin/import_tardio_contra_o_ar.py:64-81`

Nenhuma terceira ocorrência identificada. Conferência independente contra o commit no ar [nao verificado]. [nao verificado]

**4. Contratos da casa.** Nenhuma quebra identificada nos contratos examinados.

- A16 conserva as fronteiras entre ponto e chamados. `app/core/tests/test_contract_direcao_a16.py:112-136`
- Resolução dos imports examina tanto o topo quanto o interior das funções. `app/core/tests/test_contract_import_local_resolve.py:26-59`
- Censo de buscas conserva uma ocorrência na gaveta e quatro em relatórios. `app/core/tests/test_contract_busca.py:39-43`, `app/chamados/views_arquivar.py:184`, `app/relatorios/views.py:785,853,901,960`
- Censo de escrita do silêncio conserva o mesmo conjunto de operações. `app/chamados/tests/test_porta_arquivo_silencio.py:417-430`
- Diagrama identifica consumidores pelo símbolo importado ou utilizado. `app/core/management/commands/gerar_diagrama.py:63-103`

**5. Laudo x_8.** O julgamento permanece. O GET da mensagem conserva o redirecionamento inicial, o POST mantém a guarda e a gaveta e o anexo continuam usando o universo autorizado. `app/chamados/views.py:301-313`, `app/chamados/views_arquivar.py:207-219`, `app/relatorios/views.py:1093-1102`

**Fila mantida, quatro itens**

1. **Fatia 1:** comparação integral das respostas de interno e inexistente. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **Fatia 2:** resolver a divergência de `chamados_badge`. `app/chamados/services/pergunta_no_app.py:145-161`
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA:** destino da gaveta para comuns com ticket. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB:** investigar tickets compartilhados. `app/chamados/models.py:53,121`, `app/chamados/views.py:260-272`. Existência em produção [nao verificado].

Certificação dos três verdes e repetição do selo host [nao verificado].

## 26/12 18:03 · sessao e754f2f8ee51 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: construir a ultima volta depois da fatia 2 do sigilo | onde: CLAUDE.md:214 [nao verificado]
ITENS: i verde | ii verde | iii verde | iv verde | v verde | vi verde | ORDEM verde [nao verificado]

## DIVERGENCIA

Nenhuma regra viva não dispensada foi contrariada pelo aval. CLAUDE.md:31,214.

## OBSERVACAO

**1. (i) HE.** `recusar_he_em_lote` aceita cada item como `colab:data:minutos` e repassa os três valores à porta. Entretanto, os botões coletivos atuais da Gestão de HE usam `todos_sem_decisao=1`, que relê o retrato no POST. A afirmação do aval é correta quanto ao contrato da porta. app/ponto/views.py:567,581,623; app/templates/ponto/gestao_he.html:78,146.
A cura cabe inteiramente na gaveta. Transportar os minutos apresentados por dia, conferir contra o retrato vigente e recusar individualmente as diferenças, preservando `recusar_em_lote` e seu escritor único. app/chamados/services/resolver_he.py:88,126 (x_6); app/ponto/portas/he.py:183,254,282.

**2. (ii) Paginação.** Sim. As linhas `data-pessoa` permitem contar as pessoas restantes e os links `data-anterior` e `data-proxima` informam as páginas vizinhas da fotografia apresentada. app/templates/chamados/resolver.html:47,63,65.
O item (9) conserva releitura individual, próximo caso, retirada da linha resolvida, pilulas pelo delta do servidor, próxima pessoa e oferta da página seguinte quando existir. Acrescentar a volta ao começo conforme a emenda. app/docs/CORTES.md:2049; x_1_aval.txt:6.
A contagem das pessoas desta página respeita a unidade anunciada pela tela. app/docs/LEIS-UI.md:12-14.

**3. (iii) Repetição.** A aceitação expressa da pessoa ainda com caso aberto resolve a exigência do B10. A pessoa efetivamente resolvida continua fora do universo vivo. x_1_aval.txt:7; app/chamados/services/resolver.py:37,55.

**4. (iv) Componente.** Ambas as cascas incluem `_drawer_generico.html`. A dispensa do smoke manual antes do pouso nomeia expressamente a L-072. Permanecem os testes de navegador nas duas cascas e o selo de front. app/templates/base.html:416; app/templates/base_app.html:154; app/docs/LEIS.md:101; .claude/skills/front-ui/SKILL.md:15-16; x_1_aval.txt:8.

**5. (iv) Censo dos chamadores produtivos na árvore disponível e nos anexos.**

- Lista e casos da Resolver, abertura simples: app/templates/chamados/resolver.html:48; app/templates/chamados/partials/_resolver_pessoa.html:7,23 (árvore disponível).
- Resolver da obra: `abrirPessoa` usa onload para atualizar lista, avisar e eventualmente abrir outra pessoa imediatamente. O clique do caso no espelho reabre diretamente. x_5_js_resolver_da_copia.html:117,133,436.
- Ficha: `abrirPainelColab` consome a promessa para abrir a aba Espelho no retorno ao calendário. app/templates/core/_drawer_generico.html:114-120.
- Raio-X da Central: ambos passam `__raiox_onload`, que instala cliques para fechar a gaveta e abrir o fio. app/templates/chamados/painel_gestao.html:654-667; app/templates/chamados/partials/_raiox_lente.html:5.
- Editor da Folha: onload executa o script do editor contido no HTML recebido. app/templates/folha/_retrato_o_que_fazer.html:79-85.
- Central e Arquivados, abertura simples: app/templates/chamados/painel_gestao.html:17,118,442; app/templates/chamados/meu_atendimento.html:45.
- Holerite, abertura simples: app/templates/holerite/historico_lotes.html:7; app/templates/holerite/lista_dp.html:12; app/templates/holerite/_quadrinho_celula.html:17.
- Supervisão, abertura e troca de dia sem callback: app/templates/core/partials/_supervisores_script.html:279; app/templates/core/partials/_painel_campo_abrir.html:1; app/templates/core/partials/_painel_campo_dia.html:6.
- Férias, ausências, benefícios e troca, abertura simples: app/templates/ferias/lista.html:81; app/templates/ponto/ausencias.html:235; app/templates/colaboradores/beneficios_lista.html:86; app/templates/ponto/partials/_troca_de_plantao_botao.html:3.
- Posto, abertura simples, inclusive troca direta para ficha da pessoa: app/templates/colaboradores/partials/_gaveta_posto_script.html:28; app/templates/colaboradores/partials/painel_posto.html:61.
- Diagnósticos, abertura simples: app/templates/colaboradores/partials/_ps_linha.html:4; app/templates/colaboradores/partials/pendencias_disputa.html:10.
- Folha, abertura simples: app/templates/folha/index.html:16,37; app/templates/folha/_retrato_barra.html:74; app/templates/folha/_retrato_lista.html:61; app/templates/folha/_retrato_raiox.html:70; app/templates/folha/_gestao_lista.html:10; app/folha/views_gestao.py:42.
- Fechamento produtivo: backdrop, X, Escape e Raio-X antes do fio. Preservar o evento `drawer:fechou`, consumido pelo posto e pelo popover. app/templates/core/_drawer_generico.html:3,7,78,86; app/templates/chamados/painel_gestao.html:658; app/templates/colaboradores/partials/_gaveta_posto_script.html:266; app/static/js/popover-acao.js:174.

Chamadores de teste: [nao verificado]
- Abertura com espera: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:252; app/ponto/tests/test_o10d_troca_no_navegador.py:76; app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:359; app/colaboradores/tests/test_volta_calendario_drawer.py:60.
- Fechamentos e reaberturas: app/core/tests/test_smoke_supervisao_campo.py:156,172,295; app/core/tests/test_smoke_gaveta_do_posto.py:98,112,136,149,165,171; app/core/tests/test_smoke_resolver.py:58; app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:253,493; app/folha/tests/test_smoke_gestao_folha.py:82,85,110,114.

**6. (iv) Cuidado na cura.** Nenhum chamador produtivo identificado precisa que uma abertura invalidada termine. A Resolver, entretanto, escreve aviso no corpo global pelo `.then`; precisa distinguir descarte de falha real. x_5_js_resolver_da_copia.html:117-134.
Existem aberturas por fora do componente: os mapas escrevem título e corpo diretamente. A guarda deve reconhecer também a substituição do conteúdo de espera. app/static/js/geo-colab-map.js:35-42; app/templates/chamados/fio_colaborador.html:313-318; app/templates/chamados/painel_gestao.html:614-619.
Outras escritas externas são Arquivados, posto e swaps HTMX. app/templates/chamados/partials/_busca_arquivados.html:70; app/templates/chamados/partials/_meus_arquivados.html:50; app/templates/colaboradores/partials/_gaveta_posto_script.html:143,180,231; app/templates/holerite/_lote_drawer.html:19; app/templates/ponto/partials/_troca_de_plantao.html:46.
É necessário testar descarte tanto de sucesso quanto de erro atrasado e preservar o efeito do fechamento. app/templates/core/_drawer_generico.html:27-39,74-78.

**7. (v) Resposta perdida.** Responder e Responder e encerrar passam por `processar_post_fio`; Cobrar passa por `cobrar_chamado`. app/docs/CORTES.md:2045,2047; app/chamados/services/fio.py:1080-1106; app/chamados/views_cobrar.py:24-64.
Hoje timeout de 60 s, falha de conexão ou 5xx produzem resultado incerto; a releitura pode substituir o formulário por outro utilizável antes de o POST original terminar. x_5_js_resolver_da_copia.html:259,289,334.
Cabe guardar a incerteza no navegador por pessoa, caso e ato, inclusive nas reaberturas, exigindo confirmação pelo diálogo da casa. app/templates/core/_dialogo.html:172; app/docs/LEIS-UI.md:90-91.
A cobrança consulta a nota anterior, envia o push e depois grava a nota, sem trava que cubra o conjunto. O encaminhamento dessa porta para a obra posterior está expressamente autorizado. app/chamados/views_cobrar.py:43-64; x_1_aval.txt:9.

**8. (vi) Registro confirmado.** A obrigação da batida sem localização já consta na CENTRAL-DE-ACAO-DEPOIS. app/docs/BACKLOG.md:3051; app/docs/CORTES.md:2192.

**9. O QUE BLOQUEIA.** Compatível com os bloqueios de corrupção silenciosa, regressão, bug provado e entrega obrigatória. A dúvida material continua bloqueando. CLAUDE.md:166-175.

**10. QUEM E COMO.** Codex construtor e verificador, RED, mutantes, inteira, bateria e opus final são compatíveis com o rito. A volta intermediária continua exigível. CLAUDE.md:150-154,175-178; app/docs/CORTES.md:2063; .claude/skills/cura-e-selos/SKILL.md:50-54.

**11. ORDEM.** A regra permite juntar sequencialmente a gaveta sobre a main que recebeu o sigilo. Evitar construção simultânea no mesmo arquivo e certificar a árvore resultante. .claude/skills/raias-e-pouso/SKILL.md:34-45.
Registro e Haiku deixam de esperar a gaveta por corte literal. Respeitar a janela do registro, seus pousos próprios e a exclusividade da bateria. CLAUDE.md:212-215; app/docs/LEIS.md:133,135; app/docs/CORTES.md:1462,1469; x_1_aval.txt:13.

**12. Proibido e Pronto.** Compatíveis com origem, escritor único, escopo literal e preservação das permissões. Permanecem os casos de origem anteriores, os testes das portas e as recusas por permissão. CLAUDE.md:11-31,46-49; app/docs/CORTES.md:2054-2055.

## NAO VERIFICADO

- A árvore disponível contém a Resolver anterior. A identidade integral de f90b9637c, o censo de seus arquivos fora dos três anexos e o HTML exato da sua paginação anterior são [nao verificado].
- O registro local dos três avais da tarde de 26/12, além do conteúdo fornecido em x_2, é [nao verificado].
- Estado da fila, conclusão dos pousos precedentes, abertura da janela, conflitos efetivos da junção, execução dos testes e validação em produção são [nao verificado]. [nao verificado]

## 26/12 18:02 · sessao 27bb8dc05daf · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir diff e repetir selo | onde: app/chamados/views_arquivar.py:20

- Import de `meus_arquivados` movido para o topo. app/chamados/views_arquivar.py:20.
- Import de `baixar_espelho_followup` movido para o topo. app/relatorios/views.py:17.
- Ciclo de import descartado por leitura estática. Os carregadores estão em app/chamados/urls.py:4 e app/relatorios/urls.py:3. A dependência importa somente `django.utils.timezone` no topo, em app/chamados/services/janela_colab.py:15.
- Diff conferido byte a byte, exclusivamente duas linhas removidas e duas inseridas. Sintaxe válida nos dois arquivos. app/chamados/views_arquivar.py:20, app/relatorios/views.py:17.
- RED fornecido em x_2. Mutantes: devolver cada import à respectiva função. Selo e suíte aguardam certificação pelo Code [nao verificado]. bin/tests/test_import_tardio_contra_o_ar.sh:2.

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=app/docs/LEIS.md:60, RED=bin/tests/test_import_tardio_contra_o_ar.sh, quem-mais-le=app/chamados/views.py:26, juizes novos=0, padrao=Single Source of Truth

## 26/12 17:35 · sessao 82109cbab222 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e volta intermediaria | onde: app/colaboradores/services/estrutura.py:188

## Lote 1 de 5 — A porta

- Atribuição e Desfazer conferem a conta dos destinatários dentro da transação, sob trava. `app/colaboradores/services/estrutura.py:188`
- Uma função fornece os cinco motivos de inelegibilidade, reutilizando `contas_de_gestao`. `app/colaboradores/services/estrutura.py:340`
- O proprietário legado conserva seu posto e pode receber novos postos depois de ligar uma conta válida. `app/colaboradores/tests/test_porta_posto_supervisor.py:80`
- Tirar posto continua permitido sem conta. Desfazer conserva a regra anterior de restauração do afastado que permanece na empresa, exigindo conta válida. `app/colaboradores/services/estrutura.py:248`
- Desligamento com postos recusa e orienta a trocar a conta ou Excluir. A substituição ocorre atomicamente pela própria porta. `app/colaboradores/services/estrutura.py:431`
- Postos e ligações são travados em ordem crescente de PK. Uma ligação substituída durante a espera é relida e protegida antes da atribuição. `app/colaboradores/services/estrutura.py:207`, `:369`
- Excluir protege as ligações do excluído e do destinatário antes da movimentação. `app/core/views_supervisao_campo.py:181`
- A leitura dos supervisores fornece `motivo` em lote. A lista da gaveta fornece os destinos elegíveis e os motivos dos indisponíveis. `app/core/views_supervisao_campo.py:38`, `:93`

## RED-CERTO — defeitos a plantar

Resultados esperados dos testes abaixo. Execução do RED, dos mutantes e da suíte **[nao verificado]**. [nao verificado]

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| Permitir nova atribuição sem conta | `app/colaboradores/tests/test_porta_posto_supervisor.py:80` |
| Permitir conta desativada | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Permitir conta sem perfil de gestão | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Permitir conta usada como login de colaborador | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Ignorar a situação do colaborador na atribuição | `app/core/tests/test_supervisao_campo.py:169` |
| Excluir o dono legado da leitura de postos | `app/colaboradores/tests/test_porta_posto_supervisor.py:80` |
| Exigir conta para retirar posto | `app/colaboradores/tests/test_porta_posto_supervisor.py:120` |
| Dispensar a elegibilidade no Desfazer | `app/colaboradores/tests/test_porta_posto_supervisor.py:94`, `:120` |
| Permitir desligamento definitivo com posto | `app/colaboradores/tests/test_ligacao_conta.py:115` |
| Dispensar a ligação da substituta ou retirar a atomicidade da troca | `app/colaboradores/tests/test_ligacao_conta.py:115`, `:614` |
| Retirar `no_key` ou inverter a ordem das travas | `app/colaboradores/tests/test_porta_posto_supervisor.py:150` |
| Retirar a trava compartilhada na atribuição ou no desligamento | `app/colaboradores/tests/test_ligacao_conta.py:335`, `:343` |
| Consultar os postos remanescentes antes de travar a ligação | `app/colaboradores/tests/test_ligacao_conta.py:115` |
| Aceitar ligação encerrada durante a espera | `app/colaboradores/tests/test_ligacao_conta.py:343` |
| Dispensar a trava da nova ligação após uma troca | `app/colaboradores/tests/test_ligacao_conta.py:351` |
| Retirar a proteção contra aquisição fora da ordem de PK | `app/colaboradores/tests/test_ligacao_conta.py:470` |
| Impedir troca válida de quem recebeu posto | `app/colaboradores/tests/test_ligacao_conta.py:369` |
| Perder a conta antiga quando a troca falha | `app/colaboradores/tests/test_ligacao_conta.py:376`, `:384` |
| Dispensar a elegibilidade do destino de Excluir | `app/core/tests/test_supervisao_campo.py:357` |
| Retirar a trava do excluído antes de transferir | `app/colaboradores/tests/test_ligacao_conta.py:444`, `:457` |
| Retirar a trava no Excluir sem postos apresentados | `app/colaboradores/tests/test_ligacao_conta.py:394` |
| Dispensar a conferência de postos remanescentes | `app/colaboradores/tests/test_ligacao_conta.py:402` |
| Aceitar a conta anterior depois de uma troca ou exclusão concorrente | `app/colaboradores/tests/test_ligacao_conta.py:487`, `:506` |
| Dispensar a trava da ligação no Desfazer | `app/colaboradores/tests/test_ligacao_conta.py:522`, `:529` |
| Divergir o motivo da lista, da linha e do escritor | `app/core/tests/test_supervisao_campo.py:169` |

A sincronização dos testes concorrentes usa duas conexões, eventos e `pg_blocking_pids`. As verificações incluem donos, ligações vivas, quantidade de registros históricos e trilha. `app/colaboradores/tests/test_ligacao_conta.py:237`, `:328`

## Testes existentes adaptados [nao verificado]

**`app/colaboradores/tests/test_porta_posto_supervisor.py`**

Preparo compartilhado com contas válidas nas linhas 28 e 43.

- 129 — `test_por_devolve_ato_e_repetir_nao_grava_nem_audita`
- 141 — `test_varios_postos_num_ato_so_com_id_comum`
- 150 — `test_atribuir_trava_postos_antes_das_ligacoes_em_ordem_e_entao_le_situacao`
- 178 — `test_um_posto_que_mudou_de_dono_recusa_todos`
- 193 — `test_num_ato_so_os_postos_vem_de_varios_donos_e_pracas_e_cada_um_volta_ao_seu`
- 212 — `test_lote_com_posto_inexistente_recusa_todos`
- 219 — `test_posto_e_colaborador_inativos_recusam_sem_gravar`
- 230 — `test_tirar_desativa_a_mesma_linha_e_repetir_recusa_sem_gravar`
- 242 — `test_transferir_expulsa_o_dono_anterior_e_reativa_a_linha_na_volta`
- 252 — `test_desfazer_por_restaura_posto_solto`
- 260 — `test_desfazer_lote_restaura_todos`
- 267 — `test_desfazer_tirar_reativa_a_linha`
- 274 — `test_desfazer_transferencia_restaura_supervisor_anterior`
- 280 — `test_desfazer_restaura_o_dono_que_a_tela_mostrava_se_ainda_na_empresa`
- 305 — `test_desfazer_recusa_lote_inteiro_ate_se_dono_voltou`
- 315 — `test_falha_na_segunda_linha_da_trilha_desfaz_escritas_e_primeira_linha`
- 330 — `test_perfis_grupos_e_permissoes_sao_os_mesmos_apos_cada_gesto`
- 361 — `test_consultas_do_ato_independem_do_numero_de_postos_fora_a_trilha`
- 387 — `test_ranking_supervisor_agrega_os_furos_apenas_para_o_dono_visivel`
- 399 — `test_ranking_poe_posto_inativo_em_sem_supervisor`
- 422 — `test_atribuicao_espera_posto_sem_travar_colaborador_do_feriado`
- 461 — `test_dois_toques_esperam_o_posto_e_o_segundo_recusa_porque_a_tela_dele_venceu`
- 575 — `test_por_volta_inteiro`
- 579 — `test_lote_volta_inteiro_mesmo_com_os_vinculos_ja_gravados`
- 583 — `test_transferir_deixa_o_posto_com_quem_estava`
- 588 — `test_posto_que_o_ato_nao_muda_tambem_e_relido`
- 592 — `test_desfazer_transferencia_volta_inteiro`
- 599 — `test_desfazer_retirada_volta_inteiro`
- 606 — `test_desfazer_para_posto_sem_supervisor_vale`
- 613 — `test_tirar_e_perder_o_posto_valem`
- 624 — `test_desligamento_depois_da_releitura_e_posterior_ao_ato`
- 631 — `test_tela_avisa_e_o_quadro_fica_como_antes`

**`app/core/tests/test_supervisao_campo.py`**

Preparo compartilhado nas linhas 64–77.

- 111 — `test_todo_posto_ativo_esta_num_dos_tres_lados_tambem_o_vazio`
- 130 — `test_quem_foi_desligado_solta_o_posto_e_quem_se_afastou_fica_com_o_aviso`
- 144 — `test_colaboradores_so_ativo_que_nao_e_supervisor_trinta_por_vez`
- 159 — `test_a_busca_acha_sem_acento_fora_de_ordem_e_por_cpf_e_nunca_um_supervisor`
- 214 — `test_o_posto_do_link_enche_a_busca_sem_filtrar_nada`
- 249 — `test_as_consultas_da_tela_nao_crescem_por_posto_nem_por_supervisor`
- 269 — `test_por_tirar_e_desfazer_de_varias_pracas_e_donos_num_ato`
- 285 — `test_o_aviso_conta_so_o_posto_que_mudou_de_mao`
- 292 — `test_um_posto_que_mudou_de_dono_com_a_tela_aberta_recusa_tudo`
- 301 — `test_pedido_ausente_ou_torto_recusa_sem_gravar`
- 329 — `test_quem_nao_esta_ativo_nao_recebe_mas_perde_e_se_exclui`
- 340 — `test_excluir_passa_os_postos_a_outro_e_o_desfazer_recusa_sem_conta`
- 369 — `test_excluir_quem_so_tem_posto_ou_so_tem_conta`
- 379 — `test_excluir_com_a_tela_vencida_nao_muda_posto_nem_conta`
- 395 — `test_erro_no_meio_do_excluir_nao_muda_posto_nem_conta`
- 404 — `test_ao_gravar_so_a_trilha_cresce_uma_linha_por_posto`
- 417 — `test_sem_gerir_usuarios_nem_a_tela_nem_a_gravacao`
- 434 — `test_so_post_com_csrf`

**`app/core/tests/test_smoke_supervisao_campo.py`**

- 386 — `test_o_caso_de_origem_arrastando`
- 397 — `test_o_mesmo_caminho_so_com_os_botoes`
- 404 — `test_passar_tirar_trocar_a_conta_e_excluir`
- 424 — `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`
- 450 — `test_o_botao_e_a_praca_so_alcancam_o_que_a_busca_mostra`
- 464 — `test_quando_a_releitura_ou_a_gravacao_falha_a_tela_diz_qual`
- 488 — `test_quem_nao_esta_ativo_fica_com_o_aviso_e_nao_recebe`
- 510 — `test_buscar_pessoa_devolver_e_abrir_o_dia_a_dia`
- 520 — `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo`

**Demais adaptações**

- `app/core/tests/test_painel_campo.py:330` — `test_a_ultima_atividade_so_conta_o_periodo_ligado`, preparo como posto legado.
- `app/colaboradores/tests/test_gaveta_do_posto.py:112` — `test_a_lista_de_supervisores_so_vem_no_clique_e_so_com_quem_esta_ativo`, conta válida e contrato da resposta.
- `app/colaboradores/tests/test_ligacao_conta.py:290` — `test_dois_cliques_na_mesma_conta`, `test_dois_cliques_na_mesma_pessoa`, `test_o_mesmo_clique_duas_vezes` e `test_dois_cliques_em_desligar_guardam_o_primeiro_fim`, pelo auxiliar concorrente compartilhado.

## Entrega ao Code

Análise sintática por AST concluída nos oito arquivos Python editados. RED, mutantes, ausência de impasse em execução, suíte e quantidade atual de contas livres por perfil **[nao verificado]**. [nao verificado]

O verde deste resumo indica a conclusão da construção. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:188, testemunha=app/colaboradores/services/estrutura.py:325, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:80 e app/colaboradores/tests/test_ligacao_conta.py:335, quem-mais-le=app/core/views_supervisao_campo.py:38 e :93, juizes novos=0, padrao=Single Source of Truth.

## 26/12 17:25 · sessao d7fca67e62f5 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: medida do item (5) e abertura do lote 1 na vez do aval | onde: app/docs/CORTES.md:1032

# DOSSIE — EC141-JORNADA-42H-1012-1110

## 1. Mapa do cadastro de 17/12

O aval autoriza a obra pelo cadastro, com validação na origem e aviso simples. Está de acordo com a MENOS-E-MAIS e com a LEI-AKITA. Os casos de cálculo ficam destinados à bateria da v3. `x_1_aval.txt:1-3` · `CLAUDE.md:11-20,179-183`

| Sítio | Decisão para a main de hoje |
|---|---|
| `app/core/models.py:187` | Incorporar `CargaSemanal` do x_3, com vigências inclusivas e restrições de sobreposição. |
| `app/core/migrations/0017_aplicacaoconvencao.py:10` | A numeração 0018 continua disponível. |
| `app/colaboradores/migrations/0059_ligacao_conta.py:8` | Colaboradores avançou até 0059. A dependência 0057 usada pelo patch continua existente. |
| `app/core/regua_cct.py:321-380` | Incorporar os três campos publicados pela régua em todos os seus retornos. Corrigir a resolução dos repousos. |
| `app/core/services/carga_semanal.py:1` (proposto no x_3) | Reaproveitar a porta de cadastro, encerramento, desativação, autoria, trilha estrita e exclusão de sobreposição. |
| `app/core/configuracao_efeito.py:234-251` | Incorporar as oito declarações do x_3 e a tela de cadastro. |
| `app/core/urls.py:44-73` | Acrescentar as quatro URLs junto das aplicações de convenção, preservando as rotas da Gestão de Campo. |
| `app/core/views_config.py:373-437` | Reancorar os formulários e views do x_3 após `form_aplicacao`. |
| `app/templates/core/config/hub.html:15,45` | Incorporar o link Carga semanal junto das convenções e preservar o acesso à Gestão de Campo. |
| `app/docs/MAPA.md:237-240` | O censo atual tem 206 portas e 181 sem trilha identificada estaticamente. O carimbo antigo do x_3 perdeu validade. |
| `app/core/tests/test_selo_diagrama_do_codigo.py:43-60` | Regenerar o MAPA pelo gerador existente. A expectativa é 209/184, sujeita à medição. [nao verificado] |

Os dois templates novos do x_3 podem conservar a estrutura, com adaptação do formulário de repousos e da apresentação de linhas particulares. `app/templates/core/config/carga_semanal.html:1` · `app/templates/core/config/carga_semanal_form.html:1` (propostos no x_3).

### O que falta no x_3

A consulta proposta seleciona uma linha inteira, preferindo o posto ao geral. Isso permite que o repouso particular substitua o repouso geral, contrariando a PA2. `app/core/regua_cct.py:296` (proposta x_3) · `x_4_dossie_v3.md:19-25` · `x_1_aval.txt:5`

**Decisão técnica proposta:** resolver separadamente a carga aplicável e os repousos gerais dentro da mesma autoridade de consulta. A linha particular fornece minutos e fonte documental. A linha geral fornece os repousos. Na modelagem nova, permitir `repousos_semana` nulo exclusivamente nas linhas particulares, com validação correspondente na porta e no formulário. `x_1_aval.txt:5` · `CLAUDE.md:14-15,24-25`

As três vigências nascem pela migration de dados, com os valores do x_3.

| Início | Fim inclusivo | Minutos/semana | Repousos |
|---|---|---:|---:|
| `date.min` | 15/12/2026 | 2640 | 1 |
| 16/12/2026 | 15/12/2027 | 2520 | 2 |
| 16/12/2027 | Sem fim | 2400 | 2 |

Fonte da tabela: `app/core/migrations/0018_carga_semanal.py:14-18` (proposta x_3) · `x_1_aval.txt:5`.

A resolução deve respeitar a data solicitada, o posto do vínculo daquele dia e a ausência explícita de cadastro. A mesma consulta deve servir à futura verificação por posto e data, singular ou em lote. `app/core/regua_cct.py:321-339` · `app/escala/alimentacao.py:240-298`

## 2. Censo de leitores e escritores

### Régua — leitores diretos atuais de produção

| Leitor | Consumo |
|---|---|
| `app/core/regua_cct.py:458-490` — `get_motor_cct` | Injeta parâmetros convencionais específicos e conserva a fonte convencional. |
| `app/folha/export.py:363-380` — `feriado_12x36_em_dobra` | Consulta exclusivamente a condição de dobra convencional. |

### Leitores indiretos pela fábrica do motor

- `app/ponto/services/fechamento.py:988-1006` — motor por fatia de vínculo.
- `app/ponto/services/fechamento.py:1072-1081` — motor para batidas órfãs.
- `app/ponto/services/espelho.py:1172-1176` — autoridade de apuração do período.
- `app/ponto/calculador/alimentacao.py:479-497` — família do motor e parâmetros convencionais para rubricas.
- `app/ponto/services/esmeril_espelho.py:193-220` — assinaturas e diagnóstico.
- `app/chamados/juizes.py:2233-2239` — julgamento da pontualidade para apresentação.

Outros consumidores de dinheiro e suas fronteiras:

- `app/ponto/calculador/nucleo.py:303-334` — interpretação das flags convencionais existentes.
- `app/folha/export.py:388-397,845,1174,1192-1197` — classificação mensal, eventos e montagem do TXT.
- `app/relatorios/cartao_pela_celula.py:84` — leitura dos eventos do fechamento.
- `app/folha/porta_export.py:77` — autoridade do período para a porta de exportação.
- `app/ponto/services/autorizacao_he_periodo.py:96` — leitura da apuração na autorização de HE.

Leitores adicionais em comandos de diagnóstico:

- `app/ponto/management/commands/aplicar_09_corte_b.py:135`
- `app/ponto/management/commands/diff_calculador.py:382`
- `app/ponto/management/commands/diff_espelho_alimentacao.py:49`
- `app/ponto/management/commands/plano_b_no_dinheiro.py:75,106,116`
- `app/ponto/management/commands/folga_que_sumiu.py:53,66,75`
- `app/ponto/management/commands/desvio_o68b.py:76,90,101`
- `app/ponto/management/commands/diff_reclassificar_partido.py:137,157,217,229,314`
- `app/relatorios/management/commands/diff_extrato_parcial.py:61`

**Conclusão estática para 12 e 01:** os novos campos `carga_semanal_min`, `repousos_semana` e `carga_fonte` ficam fora dos parâmetros injetados no motor. A classificação das rubricas continua usando os parâmetros convencionais existentes. O banco de horas conserva 2640 minutos de referência. `app/core/regua_cct.py:458-490` · `app/ponto/motor_calculo_v2.py:3631,3895` · `app/ponto/calculador/nucleo.py:303-334`

A neutralidade financeira efetiva na frota continua [nao verificado].

### TipoEscala — escritores

| Origem | Porta atual |
|---|---|
| Wizard de criação e edição | `app/escala/views_wizard.py:98-111` → `app/escala/services/cadastro_tipo.py:143` |
| Aceite de folga pelo chamado | `app/chamados/services/limbo_folgas.py:67-91` → `salvar_tipo` |
| Copiar escala | `app/escala/views.py:382-383` → `app/escala/services/cadastro_tipo.py:391` |
| Django admin | `app/escala/admin.py:25-28` → `app/escala/services/cadastro_tipo.py:376` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:63-84` → `app/escala/services/cadastro_tipo.py:425` |

Os dois chamadores produtivos diretos de `salvar_tipo` são o wizard e `limbo_folgas`. As demais operações têm portas próprias. Existe ainda a reclassificação da base e a exclusão, em `app/escala/services/cadastro_tipo.py:116-139,414`.

### Vínculo pessoa–tipo

A porta é `julgar_vinculo` seguida de `executar` em `app/colaboradores/services/vinculo.py:90-179,199-205,288-331`.

Chamadores:

- `app/colaboradores/views.py:485-565` — tela Vincular escala.
- `app/escala/regua_defesa.py:283-324` — realocação.
- `app/escala/views.py:706,737` — operações de escala.
- `app/chamados/views.py:469-492` — aceite e realocação pelo chamado.
- `app/colaboradores/services/troca_pelo_chat.py:49-75` — preview e confirmação.
- `app/core/views_ia.py:972-994,1033-1051` — Haiku.
- `app/ponto/management/commands/censo_fase_12x36.py:427-428` — comando de diagnóstico.

## 3. A soma no TipoEscala

A soma responde pela carga **nominal do cadastro**, em minutos de relógio e quantidade de repousos. `x_1_aval.txt:6` · `app/docs/LEIS.md:75,82,126`

Reutilizar quatro autoridades existentes:

- `app/escala/models.py:952-1004` — `eh_dia_trabalho`, para os dias da grade semanal.
- `app/escala/models.py:335-356` — `marcos_do_dia`, incluindo horário próprio por dia da semana.
- `app/escala/models.py:290-319` — `pausas_do_dia`, incluindo segunda pausa e prevalência do horário próprio.
- `app/ponto/juiz_batida.py:136-163` — `intervalo_cadastrado(cadastro=True, pausas=...)`. O argumento `None` seleciona duração declarada e `()` representa ausência de pausa fixa.

A jornada bruta utiliza `_jornada_bruta_cadastro`, que já resolve a geometria de meia-noite e as 24 horas quando aplicáveis. `app/escala/models.py:713-720` · `app/escala/servico_jornada.py:104`

**Tratamento por ciclo**

- **5x2, semanal e personalizado com semana determinável:** somar os dias trabalhados, descontar a pausa cadastrada e contar os demais dias como folga. `app/escala/models.py:966-1004`
- **6x1 com dia marcado:** contar os dias de folga distintos efetivamente declarados. `app/escala/models.py:971-987`
- **6x1 sem dia marcado:** contar uma folga nominal. Com jornada uniforme, somar seis jornadas. Com horários desiguais, apresentar a faixa possível ou minutos indeterminados quando faltar a definição do dia. Conservar a exigência existente de calendário ou folga. `x_1_aval.txt:6` · `app/escala/services/cadastro_tipo.py:161-166`
- **12x36 e 24x48:** projetar as fases possíveis do ciclo em mês de 31 dias, respectivamente até 16 e 11 plantões, comparando com `31 × carga_semanal / 7`. Horários próprios participam dessa projeção. `app/escala/models.py:960-965` · `x_1_aval.txt:7`
- **Intermitente ou cadastro sem horários suficientes:** mostrar “não dá para medir”. `app/escala/models.py:956-959,998-1004` · `x_1_aval.txt:7`

O previsto efetivo por pessoa e dia continua na autoridade existente de `minutos_previstos_do_dia`, com vínculo, célula e sua geometria. A soma nominal atende somente cadastro, filtro e aviso. `app/escala/utils.py:2427` · `CLAUDE.md:14-15`

## 4. Trava na origem

- Acrescentar argumento explícito de origem a `salvar_tipo`. `wizard_salvar` fornece origem do cadastro de tipo, usuário autenticado e data da operação. O serviço recebe essa origem por argumento Python controlado pela view. `app/escala/views_wizard.py:98-111` · `app/escala/services/cadastro_tipo.py:143`
- Comparar os valores efetivamente normalizados de entrada, saída, duas pausas, duração, modo de intervalo, horários por dia, dias trabalhados, folgas, calendário e ciclo. Uma troca de horário com a mesma soma semanal também constitui mudança. `app/escala/services/cadastro_tipo.py:182-302` · `app/escala/models.py:899-935`
- Alterações exclusivamente de nome, descrição ou atributos alheios à grade nominal passam pelo cadastro antigo. `x_1_aval.txt:6`
- O ciclo continua imutável na edição do wizard. `app/escala/views_wizard.py:49` · `app/templates/escala/wizard_tipo_escala.html:62`
- Fora do teto **ou** abaixo do número de repousos, exigir motivo escrito, removendo espaços antes de validar. Para ciclos especiais, apresentar o aviso mensal. `x_1_aval.txt:6-7`
- Aproveitar a transação existente de `salvar_tipo`. Após normalização e antes da propagação aos vínculos, gravar `evento(..., estrito=True)` com ator, instante, tipo, antes, depois, métricas e motivo. Qualquer falha na trilha desfaz a operação. `app/escala/services/cadastro_tipo.py:142,309-331` · `app/core/observ.py:94-153`
- A tela deve conservar os campos preenchidos ao recusar e mostrar os números aplicáveis. O preview atual precisa receber todos os dados relevantes para usar a mesma soma do salvamento. `app/escala/views_wizard.py:110-112,226-266` · `app/core/respostas.py:169-179`

## 5. Filtro e aviso ao vincular

**Universo:** tipos do catálogo, inclusive sem pessoas vinculadas, com contagem deduplicada de colaboradores em situação `ativo` e vínculo efetivo na data da consulta. O carregador atual de pessoas por tipo precisa receber esse recorte explícito. `app/escala/views.py:126,166-245` · `app/colaboradores/models.py:295-323`

- Resolver vínculos em lote, incluindo a geradora da célula quando aplicável. `app/escala/alimentacao.py:240-298,332-369`
- Carregar as vigências gerais e particulares por data e posto em lote. Aplicar a mesma soma nominal a cada contexto de uso do tipo. `app/core/regua_cct.py:321-339` · `x_1_aval.txt:8`
- Exibir total de ativos por tipo, indicação geral e quantidade afetada considerando os postos efetivos. Uma exceção contratual pode permitir a carga daquele posto, preservando os repousos gerais. `x_1_aval.txt:5,8` · `x_4_dossie_v3.md:19-25`
- Aplicar o filtro à árvore, preservando as raízes necessárias para apresentar os filhos encontrados e os recortes HTMX/JSON. `app/escala/views.py:246-358` · `app/templates/escala/_tipos_resultado.html:19-81`
- Indeterminado recebe indicação explícita. O contador do filtro e a sonda do DP devem ler a mesma autoridade. `CLAUDE.md:14-15,26-27`

**Aviso ao vincular:** avaliar o tipo candidato pelo posto de destino e pela data efetiva de início, pois o vínculo ainda pode estar por nascer. Apresentar o aviso no preview existente e novamente no retorno da porta, deixando prosseguir. `app/colaboradores/views_fase.py:36-54,95-130` · `app/colaboradores/services/vinculo.py:90-179,305-331`

A confirmação por chat recebe o texto retornado do executor. O preview precisa receber explicitamente o mesmo aviso. `app/colaboradores/services/troca_pelo_chat.py:49-75` · `app/core/views_ia.py:987-994,1042-1051`

## 6. Arquivos por lote e cruzamentos

**Dois lotes**, por dependência técnica entre o cadastro da régua e seus novos consumidores. Uma passada de construção por lote. O rito permanece mão única pela migration. `CLAUDE.md:161-178`

### Lote 1 — cadastro e vigências

1. `app/core/models.py`
2. `app/core/migrations/0018_carga_semanal.py`
3. `app/core/services/carga_semanal.py`
4. `app/core/regua_cct.py`
5. `app/core/configuracao_efeito.py`
6. `app/core/urls.py`
7. `app/core/views_config.py`
8. `app/templates/core/config/carga_semanal.html`
9. `app/templates/core/config/carga_semanal_form.html`
10. `app/templates/core/config/hub.html`
11. `app/core/tests/test_carga_semanal.py`
12. `app/core/tests/test_contract_configuracao_nao_mente.py`
13. `app/core/tests/test_regua_para.py`
14. `app/core/tests/test_regua_valida_tipo.py`
15. `app/docs/MAPA.md`

Escopo sustentado pelo x_3 e pelas âncoras atuais do item 1 deste dossiê.

### Lote 2 — soma, trava, filtro e vínculo

- `app/escala/models.py:290,335,713,952`
- `app/escala/services/cadastro_tipo.py:143`
- `app/escala/views_wizard.py:98,226`
- `app/templates/escala/wizard_tipo_escala.html:62,199`
- `app/escala/views.py:166,269`
- `app/templates/escala/tipos_lista.html:64`
- `app/templates/escala/_tipos_resultado.html:19,51`
- `app/colaboradores/services/vinculo.py:90,199`
- `app/colaboradores/views.py:485`
- `app/colaboradores/views_fase.py:36,95`
- `app/templates/colaboradores/partials/_fase_12x36.html:3,54`
- `app/templates/colaboradores/partials/painel_vinculo.html:151,172`
- `app/colaboradores/services/troca_pelo_chat.py:49`
- `app/core/views_ia.py:972,1033`
- Acrescentar testes do cadastro e do aviso, aproveitando `app/escala/tests/test_wizard_views.py:29`, `app/escala/tests/test_cadastro_tipo_service.py:13`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:783` e `app/core/tests/test_haiku_cirurgico.py:203`.

### Cruzamentos com obras em andamento

| Obra | Cruzamento |
|---|---|
| GESTAO-DE-CAMPO-PAGINA-UNICA | Reancoragem em URLs, hub e MAPA. `app/colaboradores/services/estrutura.py:45-93` e `app/core/views_supervisao_campo.py:140-208` possuem suas próprias escritas de estrutura e supervisão. |
| CENTRAL-DE-ACAO-GAVETA / CHAMADO-INTERNO | Cruzamento funcional pelo aceite de folga e realocação. Preservar os chamadores de `salvar_tipo` e `executar`. `app/chamados/services/limbo_folgas.py:84` · `app/chamados/views.py:469-492`. |
| HAIKU | Cruzamento concreto em `app/core/views_ia.py:972-1051`. Coordenar a cópia com a obra em andamento. As cascas de mensageria já encaminham a operação, conforme `mensageria/nucleo/ferramentas.py:830-849` e `mensageria/nucleo/core_client.py:368-371,414-416`. |

Os diffs ainda em construção e a posição efetiva de cada obra na fila estão [nao verificado]. A ordem aplicável é a do novo corte Ronald. `x_1_aval.txt:12`

## 7. RED pela regra — resposta antes do código

| Caso | Resposta escrita antes | Defeito a plantar |
|---|---|---|
| 6x1, seg–sáb, 7h20 líquidas | 2640 min, 1 folga, recusa sem motivo | Desligar a trava do cadastro |
| 5x2, 8h24 líquidas | 2520 min, 2 folgas, salva | Usar `>=` para excedente |
| 5x2, 8h48 líquidas | 2640 min, 2 folgas, recusa sem motivo | Ignorar excesso de minutos |
| 6x1, 42h e 1 folga | Recusa sem motivo | Ignorar repousos |
| Tipo antigo irregular, muda só nome | Salva | Aplicar a trava a toda edição |
| Motivo vazio ou espaços | Recusa | Aceitar texto sem `strip()` |
| Motivo preenchido | Salva com trilha completa | Omitir motivo ou antes/depois |
| Falha ao gravar trilha | Rollback integral | Retirar `estrito=True` |
| 12x36, 11h líquidas | 176h no mês máximo. Cabe nas fases de 42h e 40h | Julgar pela semana máxima de quatro plantões |
| 12x36, 12h líquidas | 192h. Aviso de excesso de 6h na fase de 42h e 14h51min26s na de 40h. Salva | Suprimir aviso mensal |
| 24x48, 24h líquidas | 264h em 31 dias. Aviso, salva | Contar só dez plantões |
| 15/12/2026 | 2640 min, 1 repouso | Tornar fim exclusivo |
| 16/12/2026 | 2520 min, 2 repousos | Deslocar início um dia |
| 15/12/2027 | 2520 min, 2 repousos | Antecipar fase de 40h |
| 16/12/2027 | 2400 min, 2 repousos | Omitir terceira fase |
| Posto documentado a 44h em dezembro | 2640 min, 2 repousos | Selecionar repouso da exceção |
| Mesmo posto e pessoa sem vínculo vigente naquele dia | Regra geral | Consultar lotação atual |
| Duração declarada sem marcos | Pausa sai uma vez da carga nominal | Ignorar duração |
| Dois intervalos e HPD | Descontar todas as pausas do cadastro aplicável | Descontar somente a primeira |
| Mudança de horário mantendo total | Exigir motivo se irregular | Comparar somente a soma |
| Copiar, aceitar folga, admin e derivar | Operações continuam | Ativar trava em todos os chamadores |
| Vínculo de tipo irregular | Aviso antes de salvar, operação permitida | Transformar aviso em recusa |
| Colaborador desligado com vínculo legado | Fora da contagem de ativos | Omitir o filtro de situação |

Fundamento dos casos: `x_1_aval.txt:4-8` · `app/escala/models.py:290,335,952-1004` · `app/core/observ.py:94-153` · `app/core/regua_cct.py:321-339` · `app/colaboradores/models.py:295-323`.

Os RED e mutantes ainda não foram executados. [nao verificado]

## 8. Prova própria — competências 12 e 01

Na sombra, usar a mesma fotografia dos dados, o mesmo instante congelado e a competência explicitamente informada. Comparar a main anterior à obra com a candidata contendo o cadastro e suas vigências. `CLAUDE.md:157-159` · `app/ponto/services/fechamento.py:654-678`

1. Carregar o universo pela função real `universo_da_competencia`, para 12/2026 e 01/2027, por empresa. `app/ponto/services/fechamento.py:511`
2. Chamar `recalcular_fechamento_mes` com `somente_leitura=True`, `retornar_objeto=True`, `calcular_devido=True`, `propagar_falha=True` e `agora` congelado. Isso alcança inclusive a conta devida em competências guardadas, em memória. `app/ponto/services/fechamento.py:654-683`
3. Comparar todos os campos financeiros por pessoa e competência. Para minutos diários, capturar os resultados da lavra real antes da persistência, incluindo todas as rubricas e ajustes. `app/ponto/services/dia_pago.py:33-43,147-194,327-384`
4. Comparar classificação, entradas, retidos e linhas do TXT pelas funções reais `classificar_export` e `montar_linhas_export`, passando os fechamentos obtidos em memória. `app/folha/export.py:804,881`
5. O comparador existente da folha pode complementar a prova de TXT e retidos. A fotografia mensal arredondada sozinha é insuficiente para provar igualdade de cada minuto. `app/folha/management/commands/simular_folha.py:58-94,160-231`

**Gabarito da prova:** zero pessoas com alteração de minutos, zero dias com alteração, zero rubricas diferentes, zero mudanças de classificação e zero linhas diferentes no TXT, separ

[truncado em 20000 de 26426 caracteres]

## 26/12 17:24 · sessao 52adeb7176e3 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 454c6073a1676de9f46f04f202705f804d0bbb1e | proximo: certificar inteira e leitura final opus | onde: app/chamados/views.py:301

## 0. Bloqueio do x_8 curado

- O GET da mensagem redireciona incondicionalmente ao detalhe, antes da guarda do POST. A autorização ocorre no destino. `app/chamados/views.py:301-313`
- Comum sem ticket: 302 → 302 → 200. Comum com ticket: 302 → detalhe autorizado.
- Interno com ou sem ticket e número inexistente: 302 → 404, antes de consultar o GLPI. `app/chamados/views.py:248-274`
- O POST conserva a recusa dos internos. `app/chamados/views.py:310-332`
- O novo teste percorre os dois redirecionamentos até conferir o título do comum sem ticket. `app/chamados/tests/test_chamado_interno_colab.py:255-265`

Nenhum novo bloqueio identificado nesse percurso.

## 1. Caso de origem 4389

- `desligamento_revisao` pertence à lista de exclusão. `app/chamados/services/janela_colab.py:30-53`
- A gaveta exclui o chamado antes dos filtros de datas, da contagem e do limite de 50. `app/chamados/views_arquivar.py:208-218`
- O endereço local usa a mesma consulta para interno e inexistente, produzindo 404 em ambos. `app/chamados/views.py:389-391`
- O endereço por ticket também recusa antes do GLPI. `app/chamados/views.py:251-262`

O x_7 registra o desaparecimento do 4389 da gaveta e zero colaboradores abrindo internos na sombra anterior à volta. Execução independente e repetição na árvore atual [nao verificado].

A configuração de produção estabelece `DEBUG=False`. Comparação integral do texto, cabeçalhos e tempo de resposta [nao verificado]. `app/config/settings/prod.py:4`

## 2. Portas de leitura

| Porta | Resultado pelo código |
|---|---|
| Gaveta | Exclusão antes do total. `app/chamados/views_arquivar.py:208-218` |
| Detalhe local GET e POST | Recusa antes de carregar mensagens ou executar ações. `app/chamados/views.py:389-395` |
| Detalhe por ticket | Consulta autorizada antes do redirecionamento, GLPI e recuperação local. `app/chamados/views.py:251-285` |
| Mensagem por ticket | GET encaminha ao detalhe protegido. POST exige ticket autorizado. `app/chamados/views.py:301-313` |
| Lista parcial | Somente consulta tickets do universo permitido. `app/chamados/views.py:344-357` |
| Anexo | Recusa 403 antes de ler o PDF. `app/relatorios/views.py:1093-1102` |

A lista principal e o GET do app também selecionam chamados pelo juiz da janela. `app/chamados/services/fio.py:586-589`, `app/api/views.py:1006`

O acesso direto ao arquivo permanece protegido. `app/core/media_protegida.py:33-42`

A verificação pública de PDF apresenta metadados de auditoria. Exposição de conteúdo de chamado interno por essa porta [nao verificado]. `app/chamados/views.py:1290-1325`, `app/templates/chamados/verificar_pdf.html:37-50`

Outra porta de leitura da conversa interna pelo titular comum [nao verificado].

## 3. Gestores

- Detalhe, mensagem e lista parcial conservam `is_staff` ou os grupos `dp_rh`, `gestor` e `admin_ti`. `app/chamados/views.py:31-45,251,305-311,339-351,389-391`
- O anexo conserva `ver_relatorios` e a autorização por titularidade do gestor. `app/relatorios/views.py:21-24,1093-1102`
- A gaveta pessoal exclui internos inclusive para gestor. `app/chamados/views_arquivar.py:204-218`

## 4. Preservação

- Comuns antigos, arquivados e silenciados continuam pertencendo ao universo acessível. `app/chamados/services/janela_colab.py:49-53`
- A lista de trabalho conserva janela, silêncio, critérios de exceção e ordem. A extração do queryset não introduz consulta adicional. `app/chamados/services/janela_colab.py:73-134`
- Avisos mantém sua consulta independente. O teste responde à pergunta vinculada a cada módulo interno. `app/chamados/views.py:624-658`, `app/chamados/tests/test_chamado_interno_colab.py:355-379`
- O fio administrativo conserva a seleção integral dos chamados. `app/chamados/services/fio.py:591-598`

## 5. Regra única

A lista original contém os seis módulos. As portas consomem o mesmo `chamados_do_colab`. O campo `modulo_origem` admite vazio, que permanece acessível, e é não anulável. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/models.py:60`

## 6. Testes [nao verificado]

Os testes usam as rotas reais, os seis módulos extraídos da lista, controles comuns antigos e arquivados, gestor titular, gestor não titular e usuário sem vínculo. A lista de trabalho tem controle de ordem e duas consultas. `app/chamados/tests/test_chamado_interno_colab.py:69-106,185-353,381-391`

O controle novo da regressão do x_8 exige conteúdo efetivo após os redirecionamentos. `app/chamados/tests/test_chamado_interno_colab.py:255-265`

O x_6 informa 624 testes verdes, RED na base e oito mutantes rejeitados, inclusive o retorno da guarda indevida no GET. Execução independente [nao verificado]. [nao verificado]

## 7. Escopo

O diff fornecido apresenta os cinco arquivos autorizados. A alteração da volta corresponde ao GET de `adicionar_followup` e seus testes. `app/chamados/views.py:301-313`, `app/chamados/tests/test_chamado_interno_colab.py:229-265`

As portas de resposta separada, marcação de lido e API continuam com as guardas anteriores. `app/chamados/views.py:1146-1152,1233-1252`, `app/api/views.py:980-1031`

Conferência independente do diff integral contra a base [nao verificado], pois a cópia não contém `.git`.

## Fila

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar respostas completas de interno e inexistente, incluindo cabeçalhos e tempos. Os testes atuais conferem principalmente status e redirecionamento. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 2.** Resolver a divergência de `chamados_badge` identificada no x_3. `app/chamados/services/pergunta_no_app.py:145-161`
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** A gaveta ainda encaminha comuns com ticket ao detalhe exclusivo de chamados sem ticket. Defeito anterior à cura. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar tickets compartilhados. O vínculo admite duplicidade e a autorização existencial sobre um comum permite consultar o conteúdo daquele ticket no GLPI. Existência de vínculo compartilhado com interno [nao verificado]. `app/chamados/models.py:53,120-121`, `app/chamados/views.py:260-272`

**Inteira:** resultado pendente [nao verificado]. Segue para certificação e leitura final do opus conforme o aval fornecido.

_7214 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
