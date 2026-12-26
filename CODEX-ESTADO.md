# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 08:21** · publicado em **26/12/2026 08:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 08:21 · sessao 42afbb6f2640 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: decisao do Ronald sobre os dois atalhos | onde: app/ponto/urls.py:32-36

## 1. A contagem procurou nas rotas certas?

**Sim.** As duas rotas são:

- `/ponto/fechamento/recalcular/` — `app/config/urls.py:29`, `app/ponto/urls.py:32`.
- `/ponto/fechamento/reavaliar-vazios/` — `app/config/urls.py:29`, `app/ponto/urls.py:36`.

Há outras formas de executar operações relacionadas.

| Porta | O que faz | Fonte |
|---|---|---|
| Recalcular no painel lateral | Link para a mesma rota, por GET. A view exige POST e redireciona o GET. | `app/templates/ponto/partials/painel_fechamento.html:116`, `app/ponto/views.py:1256` |
| Reabrir colaborador | Retira a aprovação individual e registra `reabrir_fech_colab`. | `app/ponto/views.py:1475-1484` |
| Reabrir período | Reabre os fechamentos aprovados da competência. | `app/ponto/services/fechamento.py:1816-1835` |
| Comando `recalcular_fechamento` | Recalcula por competência, empresa ou colaboradores selecionados, com `--apply`. | `app/ponto/management/commands/recalcular_fechamento.py:111-131` |
| Gerar TXT | Executa a apuração em memória antes de montar o arquivo. | `app/folha/views.py:204-212` |

### Quem recalcula automaticamente

- Batidas, alterações de células, decisões de HE, folgas e respostas validadas. `app/ponto/registro_batida.py:274-284`, `app/ponto/portas/celula.py:1621-1634`, `app/ponto/portas/he.py:249-250`, `app/chamados/services/validacao.py:637-638,864-865`.
- O cron `gerar_celulas`, às 05:50, recalcula os colaboradores tocados. `app/config/crons.py:467`, `app/ponto/portas/celula.py:1715-1716`.
- A fila `EventoCelula` também executa recálculos decorrentes de regeneração, com consumidor a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1744-1770`.

**Desde quando:** o aval de 27/09/2026 estabeleceu o recálculo por evento. O relato de 28/09 registra sua entrada em funcionamento. `app/ponto/services/fechamento.py:2295-2305`, `app/docs/RELATO-ARQUIVO.md:4801-4817`.

O botão continua oferecendo recálculo integral sob demanda. O caminho automático admite falhas e vetos de competências guardadas. `app/ponto/services/fechamento.py:2408-2425,1599-1627`. A atualização efetiva de todos os números em produção hoje permanece [nao verificado].

## 2. Contagem e limites das fontes

| Fonte | Recalcular | Reavaliar vazios |
|---|---:|---:|
| Acesso, 19 a 26/12/2026, até 08:18 | 0 chamadas | 0 chamadas |
| Auditoria, últimos 30 dias até 26/12 | Sem ação própria | 0 registros |
| Auditoria, 21/04 a 26/12/2026 | Sem ação própria | 1 registro, em 31/07 às 21:28, P1 |

Números dos anexos x_2 e x_3 fornecidos. Conferência direta dos registros de produção [nao verificado].

**Registro de acesso**

- Guarda sete dias rotacionados, mais o arquivo corrente. `app/core/management/commands/rotacionar_access_log.py:31-32,63-78`.
- Registra método, rota e resposta HTTP, incluindo chamadas recusadas que chegaram ao Gunicorn. O status HTTP sozinho não comprova que houve recálculo ou reabertura. `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/ponto/views.py:1420-1448`.
- Escapam os cliques cancelados antes do envio, os comandos e os recálculos internos. `app/templates/ponto/fechamento.html:91-109`, `app/config/crons.py:1239-1249`.
- A janela pega o corte padrão da competência, dia 20/12, mas termina na manhã do dia 26. O corte efetivo de cada empresa e a cobertura da semana real de processamento da folha estão [nao verificado]. `app/ponto/janelas.py:25-33,52-69`.
- O extrato informa três linhas fora do formato e somente uma abertura bem-sucedida da tela antiga. Anexo x_2 [nao verificado].

**Auditoria**

- Reavaliar vazios registra uma linha por lote com resultado. Uma tentativa recusada ou sem aprovados vazios retorna antes do registro. `app/ponto/views.py:1419-1456`.
- Uma falha na própria gravação da auditoria também pode deixar a operação sem registro. `app/core/auditoria.py:16-25`, `app/core/observ.py:94-110`.
- Recalcular chama diretamente o serviço e retorna o resultado, sem ação própria de auditoria. `app/ponto/views.py:1254-1281`.

### Outros rastros do Recalcular

| Rastro | O que permite contar |
|---|---|
| `ponto.log` | Recálculos por evento, falhas, avisos de exportadas e vetos. Cobertura parcial do serviço. `app/config/settings/saas.py:160-181`, `app/ponto/services/fechamento.py:769-775,2415-2425` |
| `FechamentoMensal.derivado_em` | Última apuração de cada pessoa e competência. O carimbo é sobrescrito a cada derivação. `app/ponto/models.py:459-469`, `app/ponto/services/fechamento.py:1452` |
| `DiaPago.evento_origem` | Registros lavrados pelo serviço comum. O rótulo abrange os diferentes chamadores. `app/ponto/models.py:381-385`, `app/ponto/services/fechamento.py:1506` |
| `EventoCelula` | Pedidos de recálculo da regeneração e respectivas baixas, inclusive vetos definitivos. Eventos processados têm retenção de sete dias. `app/escala/models.py:2022-2028`, `app/chamados/reconciliador.py:1543,1740,1764-1766` |
| `/app/logs/recalculo/` | Arquivos de antes/depois das execuções do comando. `app/ponto/management/commands/recalcular_fechamento.py:233-243` |

Nenhum desses rastros permite reconstruir com precisão o total histórico de cliques no botão. Seus números em produção estão [nao verificado].

## 3. Ações parecidas na auditoria

| Ação | Registros em 30 dias (x_3) | Origem no código |
|---|---:|---|
| `recalculo_barrado_guarda` | 82 | Veto do serviço compartilhado pelo botão, eventos, comandos e regenerações. Também pode vir de `DiaPago`. `app/ponto/services/fechamento.py:30-36,1599-1627`, `app/ponto/services/dia_pago.py:522-533` |
| `fechamento_recusado` | 1.514 | Recusas de encerramento de chamados, como dia ainda furado, pergunta viva ou conversa pendente. `app/chamados/models.py:449-484,760-783,858-865` |
| `fechamento_por_dedup` | 16 | Encerramento de chamado duplicado quando outra cobrança do mesmo dia permanece viva. `app/chamados/models.py:747-750,841-854` |

As três contagens são as fornecidas no x_3. A origem individual das 82 recusas de recálculo e sua distribuição por chamador estão [nao verificado].

## 4. Texto para o Ronald

De 19 a 26/12, até 08:18, tivemos zero chamadas aos dois botões no registro de acesso. (x_2, [nao verificado])  
Esse registro guarda sete dias mais o dia corrente e deixa de fora os recálculos automáticos. (`app/core/management/commands/rotacionar_access_log.py:31-32`, `app/config/crons.py:1239-1249`)  
Na auditoria, Reavaliar teve zero registros em 30 dias e um desde 21/04, em 31/07. (x_3, [nao verificado])  
A auditoria deixa de fora tentativas sem resultado e Recalcular não tem registro próprio. (`app/ponto/views.py:1280-1281,1445-1456`)  
Desde 28/09, o recálculo também acontece automaticamente conforme os fatos mudam. (`app/docs/RELATO-ARQUIVO.md:4816-4817`)  
O uso em outras semanas e a cobertura do fechamento efetivo de todas as empresas estão [nao verificado].  
**Você quer trazer os dois atalhos para a Folha nova, trazer apenas um ou manter ambos na tela antiga?**

## 26/12 08:20 · sessao 334e7fe84d5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 08:17 · sessao 8e9bd17b4b87 · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar o aval e preparar o dossie na vez | onde: app/docs/BACKLOG.md:3053

## DIVERGENCIA

**Nenhuma confirmada.** O aval preserva as autoridades existentes, mantém o rito de mão única e condiciona a construção da parte B a uma aprovação posterior. Os limites são compatíveis com `CLAUDE.md:14`, `CLAUDE.md:32` e `CLAUDE.md:163-178`.

## OBSERVACAO

### 1. A1 — Cada pessoa conta uma vez

O pedido é possível com a classificação atual.

- Cada linha tem um único tipo principal. A tabela `MOTIVOS_DA_GESTAO` distribui os tipos entre seis motivos exclusivos. `app/folha/retrato_folha.py:542-549`, `app/folha/retrato_folha.py:1034-1044`.
- O número da pílula sai de `recortar`. A própria ajuda explica que uma pessoa com vários motivos conta pelo de maior precedência no retrato. `app/folha/retrato_folha.py:1042-1044`, `app/folha/retrato_folha.py:1077-1082`.
- Já existe teste que exige a soma dos motivos igual a Falta resolver e o número de pessoas igual ao da pílula clicada. `app/folha/tests/test_gestao_folha.py:125-144`.

A paginação deve preservar essa unidade. A quantidade total corresponde ao motivo inteiro, conforme a L1. `app/docs/LEIS-UI.md:12-15`.

### 2. A1 — Fonte gravada e carregamento

O retrato guarda motivo, datas, dias, fio do responsável, tipo e saldo. Os detalhes diários também são lidos do retrato. `app/folha/retrato_folha.py:103-123`, `app/folha/retrato_folha.py:1439-1460`.

Há duas particularidades da leitura atual:

- O responsável **Hoje** depende da comparação das datas gravadas com o dia recebido pela view. `app/folha/retrato_folha.py:511-540`.
- Com período selecionado, o leitor conta as datas gravadas dentro da janela e ajusta o saldo pelo derivador existente. `app/folha/retrato_folha.py:1516-1565`.

Essas duas operações devem ser preservadas.

Hoje a view carrega todos os retratos do recorte e projeta todas as pessoas visíveis. A1 precisa adiar a projeção das linhas e dos detalhes para a abertura paginada do motivo. `app/folha/views_retrato.py:200-237`, `app/folha/views_gestao.py:55-71`.

O PDF deve continuar lendo o recorte completo pela mesma autoridade, independentemente da página aberta. `app/folha/views_retrato.py:418-429`, `app/docs/LEIS-UI.md:12-15`.

### 3. A2 — Escala, Raio-X e Saldo

Os três já têm fontes utilizáveis.

- **Escala:** `_cadastro` fornece `_escala`, que a tela do retrato já apresenta. `app/folha/views_retrato.py:106-122`, `app/folha/views_retrato.py:330`.
- **Raio-X:** a porta adequada é `folha:retrato_raiox`, que lê `_recorte_da_barra`, agrupa por tipo e usa a mesma gaveta. Existe também o Raio-X da exportação, com finalidade diferente. `app/folha/urls.py:30-39`, `app/folha/views_retrato.py:517-565`.
- **Saldo:** existem as faixas 1 dia, 2 a 5, 6 ou mais e Cadastro. A última é necessária para incluir pessoas cujo motivo não tem forma de dia. `app/folha/retrato_folha.py:312-313`, `app/docs/CORTES.md:574`.

O corte O256-RAIO-X-DO-RETRATO e o corte do Saldo continuam atendidos mediante reutilização. `app/docs/CORTES.md:574`, `app/docs/CORTES.md:583`.

### 4. A2 — Horas gravadas e limite de `ponto/`

O `FechamentoMensal` possui os campos pedidos:

| Dado | Fonte |
|---|---|
| Horas trabalhadas | `app/ponto/models.py:417` |
| Horas noturnas | `app/ponto/models.py:418` |
| Horas extras e suas rubricas | `app/ponto/models.py:419-424` |
| Semanas de DSR e horas de reflexo | `app/ponto/models.py:470-472` |

A leitura por pessoa pode acontecer em `folha/` ao abrir a linha. A ausência de fechamento deve ser distinguida de horas gravadas iguais a zero. `app/ponto/models.py:403-424`, `CLAUDE.md:14-16`.

**A parte A altera código Python em `folha/`, além dos templates.** A paginação, o contexto dos quadros, o PDF e o retorno da exportação passam pelas views desse aplicativo. `app/folha/views_gestao.py:55-71`, `app/folha/views_retrato.py:375-505`, `app/folha/views.py:128-319`.

Nenhum dos pedidos identificados exige alterar `ponto/`. O menu Fechamento já aponta para o retrato em `folha/`, com acesso à tela anterior por atalho. `app/templates/base.html:153`, `app/templates/folha/_retrato_barra.html:93`.

### 5. A2 — Gerar TXT na gaveta

É possível reutilizar as portas atuais.

| Operação | Porta existente |
|---|---|
| Prévia de elegíveis e retidos | `app/folha/views.py:340-474` |
| Estado da porta | `app/folha/views.py:322-336` |
| Geração por POST | `app/folha/views.py:128-319` |
| Montagem das linhas | `app/folha/export.py:804-859` |

O atalho atual exige empresa selecionada e `editar_folha`. A tela Folha exige também `ver_folha` e `ver_saude_sistema`. Essas permissões devem ser preservadas na gaveta. `app/folha/views_gestao.py:21-24`, `app/folha/views_gestao.py:40-49`.

**Retorno atual:**

- **Gerado:** resposta de download com `Content-Disposition: attachment`, registro da exportação, auditoria e cookies de aviso. `app/folha/views.py:286-319`.
- **Recusado:** normalmente retorna à página Exportar, com empresa e competência. `app/folha/views.py:141-154`.
- **Recusa especial por HE:** devolve uma página HTML com os casos e o link de volta à exportação. `app/folha/views.py:263-275`.
- O envelope comum trata redirecionamento HTTP e HTMX. `app/core/respostas.py:173-193`.

A construção precisa contemplar também a recusa especial por HE para cumprir o retorno à Folha.

### 6. A2 — As três afirmações sobre o código

| Afirmação do aval | Conferência |
|---|---|
| Gerar TXT aprova quem entra sem turno aberto | **Confere com ressalva.** Também permanece a trava `sem_ancora_12x36`. `conta_vazia` não impede o carimbo. A aprovação alcança fechamentos gravados em aberto. `app/folha/export.py:875`, `app/folha/export.py:949-955`, `app/folha/views.py:213-247`. |
| Os botões de fechar e reabrir estão escondidos | **Confere.** O bloco começa com `display:none` e contém ambos os formulários. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/fechamento.html:222-249`. |
| A rescisão sai antes de o código Domínio ser olhado | **Confere.** A exclusão por rescisão precede as verificações de código ausente e inválido. `app/folha/export.py:985-1001`. |

O corte LEITURA-LITERAL-DO-CARIMBO, de 12/10, confirma que turno aberto continua impedindo a aprovação. `app/docs/CORTES.md:575`.

### 7. A2 — Recalcular, Reavaliar vazios e Quem cobrar

- **Recalcular:** a view chama o serviço real sem registrar uma ação própria na auditoria. `app/ponto/views.py:1254-1281`.
- **Reavaliar vazios:** só registra a ação de auditoria quando encontra fechamentos aprovados vazios e os reabre. Uma tentativa sem resultado retorna antes desse registro. `app/ponto/views.py:1440-1456`.
- **Access log:** a retenção configurada é de sete dias. A contagem deve distinguir chamadas HTTP de reaberturas efetivamente realizadas. `app/core/management/commands/rotacionar_access_log.py:31-32`, `app/ponto/views.py:1445-1456`.
- **Quem cobrar:** o corte CENTRAL-DE-ACAO-MAPA-DA-TROCA manda levar as ações de cobrança para a Resolver. A tela anterior ainda contém o atalho para a auditoria de espelhos, que pode permanecer conforme o aval. `app/docs/CORTES.md:2015`, `app/templates/ponto/fechamento.html:90`.

A retirada definitiva dos controles do Fechamento pode aguardar a etapa 3, conforme a separação de etapas registrada em `app/docs/BACKLOG.md:3053`.

### 8. Parte B — Emendas necessárias no contrato

A dispensa expressa da ENTRADA-DE-OBRA item (2) vale para B. Os demais itens continuam aplicáveis. `CLAUDE.md:259-281`.

| Regra viva | O que o contrato precisa estabelecer |
|---|---|
| CRON15-E-RESCISAO-0512-0050: “v1 SEM TXT” e “PROIBIDO porta nova de export”. `app/docs/PROMPTS.md:3524` | A exigência de confirmação do layout pelo contador fica dispensada. A autorização da nova porta depende da aprovação do contrato. |
| DINHEIRO item 3: “UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50` | Delimitar a exceção para arquivos de rescisão, inclusive de várias empresas, com armazenamento, trilha e controle de duplicidade próprios. |
| Nota de 31/07: “desligado com demissao na janela NAO trafega no TXT mensal” e “Emitir aqui DUPLICA o acerto”. `app/folha/export.py:975-980` | Autorizar expressamente o arquivo destinado ao módulo de rescisão. Preservar a exclusão do mensal. |
| H12: “Demissao DEPOIS do fim da janela nao e rescisao DESTA competencia”. `app/folha/export.py:54-60`, `app/docs/PROMPTS.md:1860` | Preservar H12. Definir como tratar competências anteriores ainda não pagas sem duplicar eventos que já integraram o mensal. |
| LEI-DESLIGADO-NAO-TRAVA: “desligado nao retem a folha em nenhum dia; dias sem batida = INFORMATIVO ao DP”. `app/docs/BACKLOG.md:747` | Definir se HE pendente impede o novo arquivo de rescisão. A regra vigente resolve a retenção da folha e os dias sem decisão, mas não explicita essa condição para a nova emissão. |
| MARCA-QUATRO-RESCISAO: “v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco”. `app/docs/PROMPTS.md:3561` | Preservar a entrega de horas e fatos ao Domínio. Qualquer cálculo rescisório adicional exige emenda expressa. |
| POUSA-E-RESPONDE, item (3): “PROIBIDO calcular saldo ate a data e juiz novo”. `app/docs/PROMPTS.md:3527` | Caso o novo TXT pretenda levar saldo bancário calculado na data do desligamento, será necessária outra emenda. |

Há base técnica para a montagem: o layout contém código da pessoa, competência, rubrica, valor e código da empresa. O montador mensal, porém, recebe uma empresa por chamada e resolve suas rubricas e integração. `app/folha/export.py:23-45`, `app/folha/export.py:826-859`.

O validador atual confere a estrutura das linhas e os blocos de faltas. A prevenção de dupla emissão exige contrato próprio. `app/folha/export.py:266-309`.

### 9. QUEM E COMO, TETO, Proibido e Pronto

O rito normal do Codex, RED, verificador, suite inteira, mutantes e opus final corresponde à mão única. O corte CODEX-VOLTOU encerrou as dispensas anteriores para voltas novas. `CLAUDE.md:163-178`, `app/docs/CORTES.md:2059`.

Antes da construção:

- Continua devido o dossiê técnico de mão única, com censo, contrato de entrada, matriz RED e arquivos em comum. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.
- A dispensa do LACO no teto está expressa no próprio aval. As obrigações de suite e B3 continuam vigentes. `CLAUDE.md:230-235`, `.claude/skills/paradas-e-avais/SKILL.md:20-31`.
- O carregamento lento deve usar o feedback obrigatório da casa. `app/docs/LEIS-UI.md:56-66`.
- O smoke humano posterior é compatível com alterações locais de templates e views. Caso a implementação toque `static/js/`, service worker ou template base, a regra de smoke humano nas duas cascas passa a ser portão. `.claude/skills/front-ui/SKILL.md:15-17`.
- O ajuste de 500 px também integra o aceite, além das larguras 1920 e 1366. `app/docs/BACKLOG.md:3054`.

### 10. ORDEM

O marcador vigente da cópia é ORDEM-VIVA-1912-1012. As precedências estruturais continuam valendo. `app/docs/BACKLOG.md:8-10`, `app/docs/BACKLOG.md:2042`.

Pelos anexos x_1, x_4 e x_5, a precedência adicional da Folha fica:

1. PERGUNTA-CHEGOU-E-VIU.
2. CENTRAL-DE-ACAO-GAVETA.
3. CENTRAL-DE-ACAO-LISTA.
4. Fatia 1 da velocidade.
5. Fatia 1 do Haiku.
6. FOLHA-GESTAO-ETAPA-2.

Os registros anteriores confirmam as dependências da Lista e do Haiku. `app/docs/CORTES.md:2089`, `app/docs/BACKLOG.md:3049`, `app/docs/BACKLOG.md:3059`.

Uma predecessora encerrada sem pouso deixa de segurar a etapa pela exceção expressa do aval. Isso não altera as dependências efetivas de código nem a prioridade estrutural. A leitura antecipada cabe em vaga ociosa. `.claude/skills/fila-e-dossie/SKILL.md:16-29`, `.claude/skills/fila-e-dossie/SKILL.md:35`.

## NAO VERIFICADO

- Registro literal do aval FOLHA-GESTAO-ETAPA-2-2612-0815 e do QUATRO-RESPOSTAS-2612-0620 na cópia. Foram considerados os anexos fornecidos. [nao verificado]
- Os 581 colaboradores, impacto em produção e tempos de abertura atuais e futuros. [nao verificado]
- Quantidade de usos de Recalcular e Reavaliar vazios, cobertura efetiva de 30 dias da auditoria e quantidade de desligados sem código Domínio válido. [nao verificado]
- Se a lavratura mensal de todos os desligados termina exatamente na demissão. O fechamento recebe a janela da competência, enquanto a posição de rescisão já utiliza o período até a demissão. `app/ponto/services/fechamento.py:875-892`, `app/folha/services/rescisao.py:103-108`. A paridade dos valores depende da medida solicitada em B. [nao verificado]
- Aceitação pelo Domínio de arquivos de rescisão envolvendo múltiplas empresas e o estado atual dos pousos das predecessoras. [nao verificado]

## 26/12 08:13 · sessao 05db9af4ad18 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code verificar RED e mutantes | onde: app/core/tests/navegador_com_portas.py:89
E-1 — Busca pela fonte com manifesto invertido e retorno 404 para arquivo ausente ou caminho inválido.
Guarda explícita em navegador_com_portas.py:97. Implementação interna do Django [nao verificado].
E-2/E-3 — Laço simples, falhas identificadas pela casca e pedidos resumidos em texto. test_smoke_resolver_portas.py:92-124.
E-5/E-6 — Geometria por seletor e 503 somente após POST. test_smoke_resolver.py:63-65 e 158-159.
Outros dois percursos GPS injetam MAPA (test_smoke_resolver_portas.py:319 e 356). Diferenças dos demais JavaScript publicados [nao verificado]. [nao verificado]
Mutantes propostos — restaurar STATIC_ROOT, subTest, mensagens com Pedido, seleção posicional e 503 antes do POST.
Os três arquivos passaram na análise sintática. Suíte e mutantes [nao verificado]. [nao verificado]

## 26/12 08:08 · sessao ade8b170bc9b · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: seguir a volta 1 da GAVETA e preparar a prova do item (3) | onde: app/docs/CORTES.md:2059

## DIVERGENCIA

Nenhuma contradição comprovada com regra vigente que o aval não dispense. Os quatro itens podem seguir, cada qual nos limites autorizados. (`CLAUDE.md:31`, `CLAUDE.md:212-215`; `x_1_aval.txt:2-11`).

## OBSERVACAO

**O1 — Item (1): GPS ausente.** A decisão confirma o comportamento da cópia.

- `gps_ausente` pertence aos módulos de auditoria e recebe verbo `None`. A Resolver seleciona somente chamados com verbo. (`app/chamados/catalogo/natureza.py:18-23`, `:57-75`; `app/chamados/services/resolver.py:35-38`).
- O detalhe oferece autorização com e sem advertência. A recusa é reservada ao GPS fora do geofence. (`app/templates/chamados/detalhe_local.html:255-268`).
- Há um corte adicional que merece atualização no registro. O CENTRAL-DE-ACAO-LISTA-5000-2612-0110, item (2), previa a frase sobre batida sem localização na lista. A decisão mais recente de deixá-la fora esclarece também esse trecho. (`app/docs/CORTES.md:2120`; `x_1_aval.txt:2`).

**O2 — Item (1): L-111.** A expressão *“fica, por este aval, se nao custar volta”* constitui autorização literal e restrita ao código já escrito para esse caso. (`x_1_aval.txt:2`; `CLAUDE.md:212-215`).

A L-111 continua exigindo a remoção de funções órfãs, seus testes e pendentes no mesmo commit. Se a intenção for conservar especificamente uma função comprovadamente sem chamador de produção, convém explicitar a dispensa da L-111. O esmeril da volta deve identificar essa situação. (`app/docs/LEIS.md:139`; `CLAUDE.md:172`; `.claude/skills/cura-e-selos/SKILL.md:23-25`).

A existência desse órfão na cópia da gaveta é [nao verificado].

**O3 — Item (2): encerramento da construção antes do TXT.** Cabe nas regras da ENTRADA-DE-OBRA e da L-099. Lista ao DP, aproveitamento de porta existente e registro de casos na bateria V3 são saídas expressamente previstas. (`CLAUDE.md:260-283`; `app/docs/LEIS.md:124`).

O registro dos 28 dias da pausa e dos 21 dias da leitura das horas cabe na L-110. A construção da bateria fica para o momento autorizado. (`CLAUDE.md:39-57`; `x_1_aval.txt:3`).

**O4 — Item (3): autorização e porta Vincular escala.** Cabe na PARADA 2. O aval reserva a gravação em produção ao Ronald ou ao admin. Existe precedente expresso desse mesmo procedimento no COMPLEMENTO-1-CORTES-F2-F9-1611. (`CLAUDE.md:193-196`; `app/docs/CORTES.md:751`).

A porta existente percorre estes sítios.

| Sítio | Responsabilidade |
|---|---|
| `app/templates/colaboradores/partials/painel_vinculo.html:151-188` | Formulário POST com template, início e âncora. |
| `app/colaboradores/urls.py:13` | Rota `vincular/escala/`. |
| `app/colaboradores/views.py:485-535` | Permissão `editar_escalas`, juiz e executor. |
| `app/colaboradores/services/vinculo.py:90-176` | Validação e julgamento da operação. |
| `app/colaboradores/services/vinculo.py:241-330` | Fechamento das vigências anteriores, absorção das posteriores, criação ou atualização do vínculo. |
| `app/colaboradores/services/vinculo.py:339-409` | Regeneração das células, reconciliação, histórico e auditoria. |

**O5 — Item (3): condições da prova na sombra.**

O smoke deve passar pela porta HTTP real, em banco lateral `juliani_ref_*` dentro do `sombra_db`, com `atomic()` e exceção para desfazer a transação, contagem antes/depois e inicialmente um único caso. São condições cumulativas. (`CLAUDE.md:158-159`; `app/docs/LEIS.md:106`).

A prova da col990 precisa mostrar:

- **Célula-dia:** correção efetiva do cadastro errado, preservação das células editadas e denúncia da regeneração em `dna_anterior`, `regenerada_em` e `regeneracoes`. (`CLAUDE.md:130-136`; `app/ponto/portas/celula.py:148-162`, `:371-379`).
- **Dia vizinho:** previsto, DNA, vigências, atribuição das batidas, veredito e minutos antes/depois. Salvar uma escala a partir de D reescreve a linha do tempo de D em diante e absorve vigências posteriores. Esse é um risco concreto para a proposta de dois salvamentos consecutivos. (`app/docs/BACKLOG.md:1295`; `app/colaboradores/services/vinculo.py:278-287`, `:355-374`).
- **Dinheiro:** pausa, trabalhado, noturno e HE pela regra aplicada ao cadastro e às batidas. (`CLAUDE.md:39-45`; `app/docs/LEIS.md:80`, `:117-119`).
- **TXT:** classificação antes/depois pelo juiz existente, incluindo motivo de eventual retenção e HE pendente. (`app/folha/export.py:881-898`, `:1111-1153`).

O próprio aval determina parar se qualquer dessas condições falhar. Portanto, o risco da porta é objeto do ensaio autorizado, sem constituir divergência do aval. (`x_1_aval.txt:4`).

**O6 — Item (4): contrato conjunto depois do TXT.** Compatível.

O BACKLOG confirma o encerramento da NOTURNO-NAO-APURADO em 21/12 pela opção (b). O ENTRADA-IGUAL-SAIDA-V2 permanece como referência para o alcance da regra. (`app/docs/BACKLOG.md:2161`; `app/docs/CORTES.md:865`).

O contrato deve herdar literalmente:

- Turnos que cruzam a meia-noite, nos regimes 12x36 e Comercial, excluído o Partido.
- Entrada antecipada computada no trabalhado e no noturno, com a pontualidade preservada.
- Uma regra para as duas pontas e aplicação da HE conforme sua janela. (`app/docs/CORTES.md:865`).

A assimetria permanece na cópia. A entrada devolve `marco, fora`, enquanto a saída possui o ramo que preserva a batida no turno que cruza. (`app/ponto/motor_calculo_v2.py:1969`, `:2015-2019`).

A submissão do contrato ao Ronald antes de construir atende à zona inviolável. A futura construção exige aval explícito para o motor e teto escrito. (`CLAUDE.md:123`, `:193-196`, `:277-281`).

**O7 — ORDEM, Proibido e Pronto.** Compatíveis.

- A prova do item (3) entra depois da medida da PILHA, respeitando a prioridade absoluta do ensaio de pouso e a possibilidade de informar a prova pendente no prazo. (`app/docs/CORTES.md:2062-2063`; `x_1_aval.txt:5,8`).
- O rito da GAVETA permanece com verificador Codex e leitura final opus, conforme a emenda do CODEX-VOLTOU. (`app/docs/CORTES.md:2059`).
- Permanecem os portões do aval original da GAVETA, incluindo RED, permissões, suite inteira e bateria. (`app/docs/CORTES.md:2050-2051`).
- As proibições de mudar o motor, gravar em produção, incluir registros sem verbo e alterar a Central são coerentes com as regras citadas. (`CLAUDE.md:123`, `:158`, `:193-196`; `app/docs/CORTES.md:2022`; `x_1_aval.txt:9`).

**O8 — IMPACTO e conferência dos dias.**

| Número do aval | Conferência |
|---|---|
| 17 colabs, 1.573 min | Confere por arredondamento: 1.585 − 12,4 = 1.572,6 min pagos a mais. (`x_5_resultado.md:35`) |
| Comp. 09 a 01/2027 | Confere. (`x_5_resultado.md:7-33`) |
| Comp. 12, 7 colabs, 540 min | Confere: nove dias de 60 min pagos indevidamente. (`x_5_resultado.md:24-32`) |
| Cinco dias candidatos à tela | Conferem pessoas, datas e pausa devida zero. São 300 min em três pessoas. (`x_5_resultado.md:24-32`) |
| Quatro dias restantes | Conferem pessoas, datas e pausa devida zero. São 240 min em quatro pessoas. (`x_5_resultado.md:25-31`) |
| Col788, 19/12 | Confere: 12min27s devidos, aproximadamente 12,4 min, contra zero pago. (`x_5_resultado.md:36`) |

Os 1.573 min representam o excesso dos 27 dias. O caso contrário da col788 deve permanecer discriminado, como faz o aval. (`x_5_resultado.md:35-36`).

A leitura das horas contém efetivamente 21 dias, dos quais cinco somente A certa. São col502 em 01/12 e col923 em 16, 17, 18 e 19/12. O col502 apresenta perda da segunda perna da jornada, causa distinta do recorte da entrada noturna. (`x_6_leitura_das_horas.md:28-33`, `:45-50`).

## NAO VERIFICADO

- A classificação dos cinco dias como cadastro incorreto. Os anexos não demonstram os marcos cadastrados e as duas pontas afastadas mais de três horas, exigidos pela L-084. (`app/docs/LEIS.md:118`). [nao verificado].
- A atribuição causal dos cinco dias piorados à cura isolada da pausa. O placar de cinco dias confere, mas a identificação integral dos candidatos A/B permanece ausente. [nao verificado].
- A eficácia dos dois salvamentos da escala, a preservação dos dias vizinhos e a elegibilidade posterior no TXT. [nao verificado].
- O valor integral do noturno nos casos, dependente do cadastro contratual e sindical. [nao verificado].
- Os avais de 26/12 posteriores ao CENTRAL-DE-ACAO-LISTA-5000-2612-0110 ainda não constam no CORTES desta cópia, cujo registro termina em `app/docs/CORTES.md:2138`. Foram considerados pelos anexos fornecidos. Sua incorporação ao registro oficial é [nao verificado].

**Destino:** a GAVETA segue. O item (3) segue para a prova condicionada na sombra. O item (4) aguarda a confirmação da entrega do TXT e a posterior autorização do Ronald. (`x_1_aval.txt:2-6`).

## 26/12 08:07 · sessao 90269ca73d82 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: provar col990 na sombra, com atenção à regeneração dos dias vizinhos | onde: app/ponto/portas/celula.py:371

**A troca por um dia não é isolada.** Mesmo retomando o template anterior, as células geradas posteriores podem receber outro DNA e outro vínculo gerador. `app/ponto/portas/celula.py:371-386`

### 1. A porta

- Tela `/colaboradores/vincular/`. View `vincular_escala`, POST em `/colaboradores/<cid>/vincular/escala/`. Exige login e permissão `editar_escalas`. `app/colaboradores/urls.py:9-13`, `app/colaboradores/views.py:484-500`.
- Campos `template_id`, `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. A tela usa `modo=direto`. A confirmação é produzida pelo botão Salvar, sem exigência de carta ou motivo digitado. Aceita início retroativo até o começo do período anterior. Exige posto, colaborador não desligado e âncora para vínculo cíclico novo. Não recebe data de fim. `app/colaboradores/services/vinculo.py:64-177`, `app/templates/colaboradores/partials/_salvar_vinculo.html:2-7`.
- A tranca não impede a alteração cadastral, mas TXT entregue ou holerite publicado protegem as células da regeneração. `app/colaboradores/services/vinculo.py:64-80`, `app/folha/export.py:711-744`.

### 2. O que ela grava

São dois atos, supondo uma vigência anterior contínua e sem vínculos já cadastrados nessas datas.

| Ato | Resultado |
|---|---|
| Vincular em 11/12 | Encerra vínculo antigo em 10/12 e abre o novo em 11/12. |
| Vincular novamente em 12/12 | Encerra o vínculo de 11/12 e abre outro com o template original. |

`app/colaboradores/services/vinculo.py:241-330`

O ato também absorve vigências posteriores. O vínculo novo recebe calendário padrão do template, quando existente, e não herda automaticamente o calendário particular anterior. Folgas manuais podem ser reparentadas. `app/colaboradores/services/vinculo.py:180-195,278-330`, `app/escala/folgas.py:699-769`.

**Atenção ao 12x36:** a opção de data declarada na tela iguala início da vigência e âncora. Se 12/12 era folga, essa escolha pode inverter a fase. A fase efetiva de col990 é [nao verificado]. `app/colaboradores/views_fase.py:82-95`, `app/escala/models.py:1439-1445`.

### 3. A célula-dia

A view chama explicitamente `regenerar_celulas_vinculo`, desde o início informado até hoje, e alcança também células futuras já geradas. `app/colaboradores/services/vinculo.py:347-367`.

| Dia | Efeito esperado em célula gerada |
|---|---|
| 10/12 | Fora do alcance direto da regeneração retroativa. |
| 11/12 | DNA e vínculo gerador passam a descrever a escala nova. |
| 12/12 em diante | Primeiro recebem a escala nova, depois a anterior por outro vínculo. |

O DNA contém `vinculo_id`. A regeneração mantém `origem='gerada'`, grava `dna_anterior`, `regenerada_em` e incrementa `regeneracoes`. Células editadas manualmente são preservadas por esse ramo. `app/ponto/management/commands/gerar_celulas.py:104-113`, `app/ponto/portas/celula.py:363-386`.

O cron `gerar_celulas_periodo` segue outro caminho e preserva DNA passado já preenchido. `app/ponto/portas/celula.py:1638-1717`.

A neutralidade financeira dos vizinhos de col990 é [nao verificado].

### 4. O recálculo

- O vínculo dispara sinais de vigência, âncora, folgas, invalidação do previsto e recomposição de turnos materializados. `app/escala/signals.py:35-208`, `app/ponto/signals.py:65-86`.
- A regeneração rejulga células, agenda recálculo mensal, reconcilia chamados, revê cobranças e reapura `FuroDiario`. Há efeitos em `on_commit` e pedidos duráveis em `EventoCelula`. `app/ponto/portas/celula.py:430-445,506-656`, `app/colaboradores/services/pos_vinculo.py:56-111`.
- O modo direto dispensa chamado de aceite. Podem nascer perguntas de marcos faltantes e chamados de batida ausente, conforme o novo veredito. A tela Minha Escala mostra o vínculo ativo e a previsão dos próximos dias. `app/colaboradores/services/vinculo.py:411-467`, `app/chamados/services/fabrica_da_celula.py:110-157,180-222`, `app/escala/views.py:27-86`.
- A decisão humana de HE permanece vigente, embora os minutos apurados possam mudar. `app/ponto/models.py:1330-1337`, `app/ponto/portas/he.py:515-538`.

Chamados, perguntas e avisos efetivamente produzidos para 10, 11 e 12/12 são [nao verificado].

### 5. O TXT

O juiz é `folha.export.classificar_export`, que consulta `motivos_retencao_celula` para a pendência do espelho. Retém, entre outras hipóteses, por célula ausente, veredito acusador, cadastro sem horas e HE sem decisão quando a respectiva trava está ativa. `app/folha/export.py:881-885,1030-1153,1418-1495`.

Troca de escala no meio da competência e `regenerada_em` não são predicados diretos de retenção. O novo julgamento pode, entretanto, produzir uma causa que retenha. O resultado para col990 é [nao verificado]. `app/folha/export.py:1098-1153,1456-1486`.

### 6. O turno

Sim, desde que a célula seja regenerada como dia de trabalho contínuo. O DNA alimenta `turnos_do_colab`, `parear_turnos` e o motor, inclusive na fronteira entre vigências. `app/ponto/turnos.py:1927-1966`, `app/ponto/motor_calculo_v2.py:509-563`, `app/ponto/services/fechamento.py:344-424`.

Para a geometria pretendida:

- As pontas `hi/hf` devem descrever a entrada e saída reais.
- As duas batidas internas devem casar com `hii/hfi`, dentro do raio de 90 minutos e mais próximas dos marcos da pausa que das bordas da jornada.
- A saída final precisa fechar o turno dentro do envelope admitido.

`app/ponto/turnos.py:1217-1239,1356-1383,1437-1487`

Com mínimo de 60 minutos, pausa efetiva de 60,4 minutos dentro da base apurada e turno fechado, a indenização deve zerar. A tolerância financeira é de 10 minutos, distinta do raio de pareamento. `app/ponto/motor_calculo_v2.py:69,2129-2155,3196-3239,3663-3696`.

O trabalhado, noturno e HE corretos de col990 dependem dos horários completos e da régua aplicável, ausentes no anexo [nao verificado].

### 7. Outra porta mais curta

Não encontrei tela que permita alterar arbitrariamente os quatro marcos normativos de uma única célula [nao verificado].

As portas existentes têm outros efeitos.

- **Editar dia da agenda** grava `AgendaDia` e `AgendaBloco`, de natureza informativa. `app/colaboradores/views.py:2544-2587`, `app/escala/models.py:1557-1569`.
- **Plano de Folgas e feriado trabalhado** usam `editar_dia`, que grava `trabalha`, origem editada e DNA derivado do vínculo. `app/ponto/portas/celula.py:693-805`.
- **Troca de plantão** envolve contraparte e altera os dias de trabalho e folga segundo os templates existentes. `app/ponto/views_troca_de_plantao.py:92-109`, `app/ponto/portas/celula.py:866-876`.

### 8. A prova na sombra

1. Banco lateral `juliani_ref_*` dentro de `sombra_db`. Usar `Client`, admin autorizado e `transaction.atomic()` com rollback obrigatório. `CLAUDE.md:158-159`.
2. Escolher o template comparando `TipoEscala.marcos_do_dia(11/12)` com as quatro batidas. Conferir `horarios_por_dia`, `tipo_ciclo`, `tipo_base`, `minutos_jornada`, `intervalo_modo`, perfil de apuração, HE declarada e fase. `app/escala/models.py:48-142,169-209,335-354`.
3. Executar `Client.post()` na porta real, primeiro com `data_inicio=2026-12-11`, depois `2026-12-12`, restaurando o template anterior. Usar os parâmetros efetivamente oferecidos pela tela, inclusive âncora. `app/colaboradores/tests/test_vincular_escala.py:54-59`.
4. Medir antes, entre os POSTs e depois, por dia de 08 a 15/12:

| Medida | Fonte |
|---|---|
| Pausa paga, trabalhado, noturno e HE por rubrica | `DiaPago`, `versao='motor'`. `app/ponto/models.py:320-356` |
| Pareamento e minutos efetivos | `autoridade_do_periodo`, agrupando por `resultado.dia_da_jornada`. `app/ponto/services/espelho.py:1031,1231-1264` |
| DNA, origem, regenerações e veredito | `CelulaDia`. `app/ponto/portas/celula.py:363-386` |
| Chamados, perguntas e decisão HE | `app/chamados/models.py:41,3005`, `app/ponto/models.py:1322` |
| Retenção | `classificar_export` e `motivos_retencao_celula(com_dias=True)`. `app/folha/export.py:881,1352` |

5. Capturar callbacks de `on_commit`. **O rollback externo limita a prova:** há callbacks que exigem sair do atomic e consumidores com transação durável. Esses efeitos permanecem [nao verificado] nessa modalidade. `app/ponto/services/cartorio.py:2455-2463`, `app/chamados/reconciliador.py:1744-1769`.

**Critério de parada:** o anexo x_2 informa 60 minutos pagos em 11/12, com alvo zero. Se houver mudança nos vizinhos, retenção nova ou pergunta de lei, parar conforme x_1. A correção de col990 e dos outros quatro candidatos permanece [nao verificado].

## 26/12 08:06 · sessao 1631d4e79680 · - · - · origem=Ronald (tmux)

**Achado principal**. O procedimento com dois vínculos reescreve as células geradas dos dias a partir de 12/12, mesmo que os horários anteriores voltem, porque o DNA inclui o identificador do vínculo. A regeneração também altera `regenerada_em`, `regeneracoes` e `dna_anterior`. `app/ponto/portas/celula.py:371-386`, `app/ponto/management/commands/gerar_celulas.py:104-113`.

- **1. Porta:** POST `/colaboradores/<cid>/vincular/escala/`, com `editar_escalas`, `template_id`, `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. Retroatividade até o início da competência anterior. Sem campo de fim. A tranca da competência deixou de impedir o cadastro. A regeneração respeita TXT válido e holerite publicado. `app/colaboradores/urls.py:13`, `app/colaboradores/views.py:484-535`, `app/colaboradores/services/vinculo.py:64-177`, `app/ponto/management/commands/gerar_celulas.py:135-189`.
- **2. Vínculos:** dois gestos. Fecha o anterior em 10/12, abre o novo em 11/12, fecha-o em 11/12 e abre outro vínculo em 12/12. Reutiliza linha de mesma data se existir. Vigências posteriores ativas podem ser absorvidas. Novo vínculo recebe calendário padrão, e as folgas manuais sem cobertura podem migrar. A opção de data declarada do ciclo força início e âncora iguais, podendo trocar a fase na volta. `app/colaboradores/services/vinculo.py:180-195`, `:241-330`, `app/escala/signals.py:189-211`, `app/escala/folgas.py:699-769`, `app/colaboradores/views_fase.py:82-95`.
- **3. Células:** fechamento anterior via `update` possui alcance passado vazio. A regeneração explícita alcança da data escolhida até hoje, mais futuras geradas existentes sem teto. O segundo vínculo reescreve novamente as células geradas desde dia 12. A célula editada manualmente sobrevive. O cron `gerar_celulas_periodo` não substitui a regeneração da view. `app/colaboradores/services/vinculo.py:347-374`, `:729-755`, `app/ponto/services/cadastro_futuro.py:8-67`, `app/ponto/portas/celula.py:371-386`, `:1690-1717`.
- **7. Alternativa:** existe “Editar o dia da agenda”, mas grava `AgendaDia` e `AgendaBloco` informativos, não normativos. Existe edição pontual de folga, feriado vira trabalho e troca de plantão. Essas portas recompõem o DNA pelo template do vínculo e mudam a natureza trabalho/folga, sem receber novos marcos arbitrários. A tela apropriada para editar somente marcos de jornada [nao verificado]. `app/colaboradores/urls.py:19-22`, `app/escala/services/agenda.py:11-22`, `app/escala/models.py:1557-1569`, `app/ponto/portas/celula.py:776-805`, `:866-876`, `:1262-1282`.

## 26/12 08:06 · sessao 29c3cef58258 · - · - · origem=Ronald (tmux)

**4. Recálculo.** Vincular escala invalida o previsto, recomputa o turno materializado entre hoje−2 e hoje+1, regenera células e reavalia disputas de âncora ausente quando calibrada. O pós-vínculo rejulga o trecho até hoje, reapura `FuroDiario` e encerra adesão desmentida pelas batidas. `app/escala/signals.py:35-186`, `app/ponto/signals.py:65-86`, `app/colaboradores/services/pos_vinculo.py:56-111`.

O mensal é agendado por competência no `on_commit`, ou encaminhado pelo `EventoCelula` quando há cobrança viva. O consumidor também reapura cobranças, perguntas e recusas automáticas de HE. `app/ponto/portas/celula.py:430-445`, `:642-656`, `:1621-1634`, `app/chamados/reconciliador.py:1654-1718`.

Podem surgir perguntas de entrada, saída ou pausa após o julgamento de marcos faltantes. O chamado de batida ausente pode avisar supervisão e originar disputa com push ao colaborador. A fábrica de perguntas da célula silencia seu próprio push. O modo aceite gera chamado de confirmação e push específico. `app/chamados/services/declaracao_texto.py:43-48`, `app/chamados/services/fabrica_da_celula.py:180-222`, `app/ponto/management/commands/detectar_ausencias.py:788-820`, `app/chamados/services/disputa_emissao.py:1457-1459`, `:2054-2086`, `app/colaboradores/services/vinculo.py:411-467`.

A decisão de HE do admin permanece vigente por pessoa-dia. A revogação automática alcança somente recusa originada pelo sistema cuja ponta ultrapassou o limite. Os minutos pagos podem mudar. Chamados e perguntas concretos de col990 nos três dias [nao verificado]. `app/ponto/models.py:1315-1337`, `app/ponto/portas/he.py:520-550`.

**5. TXT.** `classificar_export` é o juiz geral. A retenção diária decorre de `motivos_retencao_celula`, que lê o veredito gravado, ausência de célula ou de decisão, com isenções inclusive para furo exclusivamente de intervalo. Troca de escala, origem e `regenerada_em` não são motivos diretos. A troca pode ocasionar novo veredito acusador, cadastro zero ou HE sem decisão. Retenção efetiva de col990 [nao verificado]. `app/folha/export.py:881-885`, `:1030-1153`, `:1334-1388`, `:1418-1495`.

**Ressalva da sonda.** O rollback externo descarta callbacks. A captura manual de callbacks é empregada nos testes, porém um ramo do cartório exige estar fora do atomic e o consumidor do pedido financeiro exige atomic durável. Assim, a primeira passagem pode provar a conta e os efeitos síncronos sob rollback. A prova completa exige commit na cópia lateral descartável, com restauração posterior e canais de notificação isolados, pois existe push disparado durante o ato. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:69-72`, `app/ponto/services/cartorio.py:2455-2463`, `app/chamados/reconciliador.py:1744-1769`, `app/chamados/services/disputa_emissao.py:2074-2082`.

## 26/12 08:06 · sessao daff8b0ef170 · - · - · origem=Ronald (tmux)

6. **Turno e pausa.** A célula regenerada congela os marcos da nova escala quando o dia é de trabalho. O pareador e o motor leem esse DNA, ressalvada a regra do segundo intervalo do template. `app/ponto/management/commands/gerar_celulas.py:88-113`, `app/ponto/turnos.py:1927-1966`, `app/ponto/motor_calculo_v2.py:509-563`.

Para o turno contínuo, as batidas internas precisam casar com `hii/hfi` a até 90 minutos e estar mais próximas da pausa que das bordas `hi/hf`. A última saída deve fechar dentro do envelope da jornada. O motor também aceita a ata alinhada, fechada e sem batidas inexplicadas. `app/ponto/turnos.py:1217-1239`, `:1356-1383`, `:1437-1487`, `app/ponto/motor_calculo_v2.py:668-778`.

O motor desconta a pausa efetiva dentro da janela e indeniza somente a falta acima de 10 minutos. Com mínimo de 60 minutos, gozo de 60,4 minutos dentro da base e um turno fechado, a indenização será zero. O perfil de apuração pode determinar outro mínimo. `app/ponto/motor_calculo_v2.py:69`, `:2129-2155`, `:3196-3239`, `:3663-3696`.

Na sonda, comparar os quatro marcos de `TipoEscala.marcos_do_dia(11/12)`, contemplando `horarios_por_dia`, `intervalo_modo`, regime, ciclo, perfil de apuração e HE declarada. Os horários efetivos, as escalas disponíveis e os resultados restantes de col990 são [nao verificado]. `app/escala/models.py:48-109`, `:116-142`, `:169-209`, `:335-354`.

A apuração segmenta as vigências e consulta os dois lados da troca, inclusive células vizinhas. Portanto, a neutralidade de 10 e 12/12 precisa ser provada. `app/ponto/services/fechamento.py:344-424`.

Nenhuma gravação ou execução de suíte foi realizada. [nao verificado]

## 26/12 07:52 · sessao 869943b668f2 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, mutantes e suíte da volta | onde: app/chamados/services/fio.py:1075

## D-0 — Costura entregue

| Cura | RED escrito | Mutante |
|---|---|---|
| Oferta de aprovação pelo predicado da porta. `app/chamados/services/resolver_caso.py:246` | `app/chamados/tests/test_resolver_atos.py:278` | Restaurar a comparação literal do módulo. |
| Delegação de lado e motivo ao serviço de HE, preservando `no_recorte`. `app/chamados/views_resolver.py:212` | `app/chamados/tests/test_resolver_atos.py:287` | Restaurar a guarda na view ou omitir os argumentos do serviço. |
| Push da recusa após o commit na Resolver, com comportamento síncrono nos demais chamadores. `app/chamados/services/validacao.py:1117` | `app/chamados/tests/test_resolver_atos.py:300` | Executar `avisar()` imediatamente, inclusive dentro da transação externa. |

## D-1 a D-8 — Percursos escritos

O servidor usa HTTP em loopback, atende os pedidos pelo cliente Django na thread principal e executa os callbacks de commit. Os smokes registram os POSTs recebidos e conferem seus efeitos no banco de teste. `app/core/tests/navegador_com_portas.py:97,125`; `app/core/tests/test_smoke_resolver_portas.py:89,114`.

| Percurso e RED esperado | Mutante |
|---|---|
| HE de 16 e 17/12, recusa do motivo curto, gravação dos 122 minutos, mudança de cor e abertura do dia seguinte. `app/core/tests/test_smoke_resolver_portas.py:144` | Suprimir o POST ou a releitura seguinte à autorização. |
| GPS de 08/10 a 405 m, posto, raio, seta, distância, aceitação e próxima pessoa. `app/core/tests/test_smoke_resolver_portas.py:187` | Retirar a seta do mapa ou a atualização da lista após aceitar. |
| Recusa de ausência parcial, mensagem da porta e estado preservado. `app/core/tests/test_smoke_resolver_portas.py:219` | Suprimir a mensagem de erro na gaveta. |
| Decisão pelo espelho real e retorno ao caso com os filtros. `app/core/tests/test_smoke_resolver_portas.py:246` | Retirar a interceptação do formulário do calendário. |
| Outro admin decide antes da abertura da gaveta, com POST identificado pelo usuário. `app/core/tests/test_smoke_resolver_portas.py:286` | Retirar a atualização da lista na primeira abertura. |
| Fechar durante o POST atrasado, indicação de gravação, atualização da linha original e preservação da próxima gaveta. `app/core/tests/test_smoke_resolver_portas.py:327` | Abandonar a releitura quando a seção estiver desconectada ou suprimir a indicação de gravação. |
| Folga coletiva, espera da pílula, aviso persistente e atualização da lista pelo botão. `app/core/tests/test_smoke_resolver_portas.py:364` | Retirar `listaMudou()` após o ato coletivo ou retirar a espera da pílula. |
| Troca real, quatro cartas gravadas, calendário aberto no espelho, decisão pelo calendário e retorno ao caso. `app/core/tests/test_smoke_resolver_portas.py:418` | Restaurar o alvo legado do calendário ou retirar a releitura após a troca. |

Os percursos executam nas duas cascas, com larguras de 1366 e 480 pixels, respectivamente. A geometria do espelho integra as asserções. `app/core/tests/test_smoke_resolver_portas.py:55,89`.

### Prazo

O runner preserva o relógio monotônico de `smoke_processo`, inclusive sob `freeze_time`. O servidor usa esse relógio para controlar seu prazo, consultas não bloqueantes à fila e espera real por evento. `app/core/runner_quarentena.py:78`; `app/core/tests/navegador_com_portas.py:135,143`; `app/core/tests/smoke_processo.py:16,46`.

`abre()` conserva o prazo e aceita HTTP por parâmetro. Os dois endereços iniciais dos smokes anteriores receberam `contados`. `app/core/tests/test_smoke_chromium.py:104`; `app/core/tests/test_smoke_resolver.py:101,293`.

## Achados fora da D-0

Outras ações aceitas por `processar_post_fio` ainda podem enviar avisos antes do commit externo da Resolver. [nao verificado]

- `regularizar_disputa` envia push web e FCM. `app/chamados/services/fio.py:1075`; `app/chamados/services/acoes_disputa.py:151,156`.
- `reabrir_disputa_admin` envia push à supervisão e FCM ao colaborador. `app/chamados/services/acoes_disputa.py:320,331`.
- `pedir_confirmacao_ancora` e `iniciar_disputa_orfaos` alcançam o envio síncrono da disputa. `app/chamados/services/disputa_emissao.py:1458,1560,2074`.
- A materialização de batidas também possui caminho síncrono até a emissão de cobrança. `app/ponto/signals.py:168`; `app/ponto/services/cartorio.py:2136`; `app/ponto/management/commands/detectar_ausencias.py:790`. A ocorrência em cada ato concreto permanece [nao verificado].

Esses sítios ficam para a conferência do Code, conforme o limite desta volta.

## Entrega e verificação

- Dez arquivos autorizados escritos, com sintaxe Python conferida estaticamente e `git diff --check` limpo.
- Suíte, Chromium, resultados dos REDs, morte dos mutantes e duração total abaixo de 60 segundos [nao verificado]. Conforme o brief, a certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:282, testemunha=app/chamados/services/acoes_chamado.py:22, RED=app/chamados/tests/test_resolver_atos.py:278+app/core/tests/test_smoke_resolver_portas.py:144, quem-mais-le=app/chamados/views.py:555+app/ponto/services/veredito_celula.py:333, juizes novos=0, padrao=fonte unica.

## 26/12 07:51 · sessao e37f8e68f626 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: verificador | onde: app/templates/core/_copiloto.html:181

Clona somente o SVG por `querySelector('svg')`, eliminando a quebra de linha.
Mutante: restaurar `content.cloneNode(true)`, violando o rótulo esperado em app/core/tests/test_smoke_clique_ia_perguntar.py:251.
RED e mutante [não verificado].

## 26/12 07:50 · sessao 5d1e8db55a04 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar os testes | onde: app/chamados/tests/test_resolver_decide.py:326

- A chave do caso de DIA agora é usada nas duas rodadas (test_resolver_decide.py:329-340).
- A mesma resposta aciona o mesmo prefetch nas duas medições (resolver.py:149,238).
- Igualdade exata, teto de 75 e demais asserts preservados (test_resolver_decide.py:341-346).
- `pessoa` incluída em ordem alfabética (test_medida_turno_do_par.py:355).
- Mutantes propostos: retirar a seleção por chave e retirar a entrada de CLASSIFICAR. Execução e RED [nao verificado].

## 26/12 07:36 · sessao 36d494946b12 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: certificar RED, mutante e suíte | onde: app/core/ia_catalogo.py:644
- H-1. Períodos derivados de `hoje`, preservando conteúdo e ordem em 26/12/2026. `app/core/ia_catalogo.py:644`
- H-2. Novo teste cobre dezembro e março, incluindo `resolver_periodo`. `app/core/tests/test_ia_catalogo.py:1043`
- RED isolado observado. Mutante que restaura a lista fixa morreu pela presença de 2026 em março. `app/core/tests/test_ia_catalogo.py:1054`
- H-3. Retorno direto de `str(valor)` no `except`. `app/core/ia_catalogo.py:133`
- H-4. Situações filtradas por compreensão, preservando a ordem. `app/core/ia_catalogo.py:39`
- H-5. Clone integral do template do ícone antes do texto. `app/templates/core/_copiloto.html:181`
- H-6. Censo atualizado para o nome plural, com igualdade conferida nos dois sentidos. `app/core/censo_pergunta2.py:52`
- H-7. Quatro entradas acrescentadas em ordem alfabética. Censo conferido, sem outras movimentações. `app/core/tests/test_medida_turno_do_par.py:372,448`
- H-8. Contratos preservados. Suíte e equivalência integral da resposta [não verificado]. [nao verificado]
- Nenhuma outra ocorrência nova encontrada no diff de produção do app. O `except-pass` de `app/relatorios/views.py:1387` é anterior à obra e consta na lista legada em `app/ponto/tests/test_contract_no_except_pass.py:42`.

## 26/12 07:35 · sessao d9aa74fbdccb · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: juntar os lotes, certificar os REDs e conferir D-9 | onde: app/ponto/services/gestao_he.py:66

## B6 — Conteúdo do caso

- Respostas e datas das perguntas seguem a identidade do chamado pelo `chamado_que_lista`. O GPS mostra as notas do colaborador e a quantidade de ocorrências. A proposta de escala exige que o chamado aberto esteja entre os resolvidos pela proposta. `app/chamados/services/resolver.py:187,225` e `app/chamados/services/resolver_caso.py:213,266`.
- A consulta de HE decidida respeita o recorte recebido. `app/chamados/views_resolver.py:213`.

**REDs e mutantes**

- Retirar a guarda da identidade da pergunta. Deve voltar a resposta indevida. `app/chamados/tests/test_resolver_gaveta.py:22`.
- Retirar a conversa ou a quantidade de ocorrências do GPS. `app/chamados/tests/test_resolver_gaveta.py:37`.
- Retirar a conferência de `chamados_resolvidos`. A proposta real passa a aparecer no outro chamado. `app/chamados/tests/test_resolver_gaveta.py:48`.
- Retirar as guardas de lado, motivo ou recorte da HE decidida. `app/chamados/tests/test_resolver_gaveta.py:74`.

Consumidores reutilizados: fio e propositor. `app/chamados/services/fio.py:98` e `app/chamados/services/proposta_no_fio.py:72`.

## B8 e D-3 — Espelho e troca

- O calendário aberto pela troca recebe a origem da Resolver e carrega no espelho. Chamados fora do filtro viram texto. `app/templates/ponto/partials/_troca_de_plantao.html:46`, `app/templates/chamados/partials/_resolver_pessoa.html:150,153` e `app/templates/colaboradores/partials/_calendario_grade.html:121`.
- A guarda de cobrança e as permissões adicionais F1A são aplicadas no contexto da Resolver. `app/colaboradores/views.py:2241` e `app/templates/ponto/partials/_veredito_dia.html:62`.

**REDs e mutantes**

- Restaurar o alvo antigo do calendário da troca. `app/chamados/tests/test_resolver_gaveta.py:160`.
- Suprimir o texto do chamado fora do filtro. `app/chamados/tests/test_resolver_gaveta.py:172`.
- Retirar a guarda de cobrança ou de cada ação F1A. `app/chamados/tests/test_resolver_gaveta.py:185`. As opções F1A adicionais são fornecidas ao contexto do teste porque o gerador atual oferece `validar_hora`. `app/colaboradores/services/calendario.py:107`.

Consumidores compartilhados: ficha, calendário e troca. A comparação textual dos ramos legados conservou o código-fonte byte a byte. Equivalência do HTML renderizado [nao verificado].

## B9 — Contadores e decisões concorrentes

- A abertura pela linha envia o retrato assinado. A releitura atualiza os contadores e retira a linha vazia. `app/templates/chamados/resolver.html:52` e `app/templates/chamados/partials/_js_resolver.html:59,106`.
- A atualização após o POST continua mesmo quando a seção saiu do DOM. A troca de pessoa permanece respeitada. `app/templates/chamados/partials/_js_resolver.html:150`.
- A retirada de uma pessoa e os atos de alcance coletivo deixam visível o aviso com **Atualizar a lista**. A escolha foi conservar esse aviso enquanto a lista estiver aberta. `app/templates/chamados/partials/_js_resolver.html:10,106,245,381`.

**RED e mutante:** retirar `contados` do endereço inicial. A abertura do chamado encerrado por outro admin perde a diferença. `app/chamados/tests/test_resolver_gaveta.py:117`.

O comportamento durante o POST requer Chromium [nao verificado].

## B10 — Paginação

O endereço seguinte usa um marco assinado pela ordenação da pessoa e pelas identidades já exibidas. Isso também evita repetir uma pessoa cujo primeiro caso mudou de posição. O endereço com `pagina=` continua atendido. `app/chamados/views_resolver.py:151-174`.

**REDs e mutantes**

- Restaurar a paginação por deslocamento. A passagem das 101 pessoas falha após saírem 30 ou 50. `app/chamados/tests/test_resolver_gaveta.py:128`.
- Retirar a exclusão das pessoas já exibidas. A pessoa deslocada reaparece na página seguinte. `app/chamados/tests/test_resolver_gaveta.py:146`.

## B11 — Desenho e espera

- Cabeçalho com quantidade, posto, escala e período. Espelho responsivo ao lado da decisão. `app/templates/chamados/partials/_resolver_pessoa.html:9,153`.
- Espera das pílulas e indicação de gravação. `app/templates/chamados/partials/_js_resolver.html:230,343,365`.
- Datas cobertas pela ausência acompanhadas do trabalho ou folga, lidos da grade. `app/chamados/services/resolver_caso.py:157` e `app/templates/chamados/partials/_resolver_pessoa.html:88`.

**REDs e mutantes:** retirar o resumo da pessoa ou substituir os tipos de dia por um rótulo constante. `app/chamados/tests/test_resolver_gaveta.py:88,102`.

Autoridade reutilizada: `app/escala/services/leitor_celula.py:494` e `app/escala/servico_jornada.py:15`.

## B13 — Limpeza

Retirados o campo `url` dos casos, `casos_contados`, o ramo `caixa` e a docstring antiga. O grep deixou apenas uma ocorrência de `casos_contados` no nome de um teste. `app/chamados/services/resolver.py:43,74`, `app/chamados/views_resolver.py:1,253`, `app/templates/chamados/partials/_resolver_pessoa.html:131` e `app/chamados/tests/test_resolver.py:330`.

### Asserts antigos alterados

| Local | Motivo |
|---|---|
| `app/chamados/tests/test_resolver.py:343` | Endereço seguinte agora usa o marco. |
| `app/chamados/tests/test_resolver.py:414-415` | Endereço da primeira abertura inclui o retrato. |
| `app/chamados/tests/test_resolver_decide.py:243-246` | Removida a conferência redundante de `casos_contados`. Conservada a assinatura. |
| `app/chamados/tests/test_resolver_decide.py:258,267,298,311,339` | Conferências transferidas para o conteúdo assinado de `contados`. |
| `app/chamados/tests/test_resolver_decide.py:789` | Conferência do endereço do formulário real de ausência parcial. |
| `app/chamados/tests/test_resolver_decide.py:1077` | Retirados o assert do checkbox órfão e seu formulário artificial. A conferência do endereço foi transferida para o teste real acima. |

A montagem antiga da proposta passou a indicar o chamado que ela resolve. `app/chamados/tests/test_resolver_decide.py:983`.

## Achado residual — D-9

O crescimento de consultas da HE já está documentado por um teste que espera nove consultas adicionais para nove pessoas. [nao verificado]

A origem está em `_cadastro`, que carrega o posto sem sua empresa, combinado com a avaliação de `str(_po)` em `enriquecer`. A cura dessa fonte requer alterar um arquivo fora dos ARQUIVOS autorizados para este lote. `app/ponto/services/gestao_he.py:61-66,293`, `app/colaboradores/models.py:276-277` e `app/chamados/tests/test_resolver.py:568-576`.

## Chromium na junção — roteiro e mutantes

1. Resolver um caso por outro admin antes da abertura. Abrir a pessoa pela lista e conferir a retirada da linha, as pílulas e a próxima pessoa. Mutante: retirar a atualização da primeira abertura. `app/templates/chamados/partials/_js_resolver.html:59`.
2. Atrasar a resposta de um POST real, fechar a gaveta, abrir outra pessoa e liberar a resposta. Conferir a atualização da linha original sem perder a pessoa aberta. Mutante: abandonar a releitura quando a seção estiver desconectada. `app/templates/chamados/partials/_js_resolver.html:150`.
3. Aceitar folga que alcance duas pessoas e conferir o aviso persistente e o botão de atualização. Mutante: retirar `listaMudou()` após o ato coletivo. `app/templates/chamados/partials/_js_resolver.html:245`.
4. Abrir Escala, Trocar, Ver o calendário. Conferir a origem do GET, o chamado dentro ou fora do filtro e o retorno de uma decisão real ao caso. Mutante: restaurar o alvo antigo do calendário. `app/templates/ponto/partials/_troca_de_plantao.html:46`.
5. Conferir GPS, Batida, Ausência e Escala em tela larga e estreita. Trocar uma pílula e atrasar um POST real. Mutantes: recolocar o espelho na coluna da decisão, retirar a espera da pílula e retirar a indicação de gravação. `app/templates/chamados/partials/_resolver_pessoa.html:153` e `app/templates/chamados/partials/_js_resolver.html:230,343`.

Os smokes simulados existentes precisam coletar o novo endereço inicial com `contados`. `app/core/tests/test_smoke_resolver.py:103,291`.

## Conferência da entrega

AST dos sete arquivos Python, sintaxe JavaScript no V8 e `git diff --check` conferidos. Os trechos reservados ao lote A foram comparados com a base. `app/chamados/views_resolver.py:38,264,280,311`.

Execução dos REDs, mutantes, suíte, Chromium e medição de consultas [nao verificado]. Certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:142, testemunha=app/chamados/services/fio.py:98 e app/escala/services/leitor_celula.py:494, RED=app/chamados/tests/test_resolver_gaveta.py:22, quem-mais-le=ficha app/colaboradores/views.py:2205 e proponente app/chamados/services/proposta_no_fio.py:72, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11).

## 26/12 07:13 · sessao 54089f427603 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: separar os defeitos de pareamento dos defeitos de janela e conferir as entradas esquecidas | onde: app/ponto/turnos.py:1464, app/ponto/motor_calculo_v2.py:1931, app/docs/LEIS.md:652

## Julgamento pela regra

Adotei a lei escrita mais recente para os turnos noturnos contínuos. A emenda RAMO2 preserva o trabalhado nas pontas da jornada, enquanto a janela classifica a HE. O regime geométrico foi inferido pelos marcos, conforme L-091. O cadastro efetivo do regime contratual é [nao verificado]. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:126`, `app/docs/CORTES.md:865`.

Os valores abaixo estão em **minutos:segundos**, preservando a precisão das batidas. A comparação considera a precisão decimal apresentada em x_2. D+1 indica a manhã seguinte.

Os horários e valores de A/B são os dos anexos fornecidos. Sua correspondência com arquivos locais é [nao verificado].

| Dia | Jornada pela regra e atribuição das marcas | Trabalhado pela regra | Pausa indenizada | A certa? | B certa? | Motivo |
|---|---|---:|---:|---|---|---|
| col243 23/08 | 09:58:47–18:04:38. Pausa 14:58:21–15:53:35 (55:14). E de 24/08 07:00 pertence ao dia seguinte. | **299:34** | 0 | Não | Sim | Corte às 15:00. Suprimido de 4:46 dentro da tolerância. L-097 e L-031, `app/docs/LEIS.md:117`, `:80`. |
| col789 06/09 | 07:59:17–19:22:02. Pausa 15:16:28–16:17:11 (60:43). Todas do dia 06. | **439:17** | 0 | Não | Sim | Conta desde 08:00 até 16:20, retirando a pausa dentro desse período. A conta minutos exteriores e indeniza pausa cumprida. `app/docs/LEIS.md:117`, `:80`. |
| col820 01/09 | 16:19:38–D+1 00:19:51. Pausa 18:38:57–19:39:12 (60:15). Marcas de 31/08 até 01/09 00:01 são do grupo anterior, cuja entrada completa é [nao verificado]. Par de 02/09 14:00–17:39 é outra jornada. | **419:58** | 0 | Não | Não | A perde a pausa e recorta a entrada. B preserva a pausa, mas corta a entrada antecipada do turno noturno. `app/docs/LEIS.md:119`, `:80`, `app/docs/CORTES.md:865`. |
| col840 19/09 | 07:02:09–17:00:06. Pausa 13:34:50–14:34:20 (59:30). S de 18/09 19:00 pertence à véspera. | **180:36** | 0 | Não | Sim | Entrada efetiva às 13:00. Somente uma ponta distante, portanto L-084 não afasta a janela. `app/docs/LEIS.md:117`, `:118`, `:80`. |
| col174 24/10 | Quatro marcas de 23/10 até 24/10 05:12 pertencem a 23/10. As três de 25/10 pertencem à jornada de 24/10. Possível entrada esquecida, pausa 02:32:15–03:31:49 e saída 04:57:35. | [nao verificado] | 0 | Não | [nao verificado] | A regra das três batidas depende da limpeza pelo DP. Se aplicável, há 85:46 comprováveis após a pausa. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col174 25/10 | Três marcas da manhã de 25/10 pertencem a 24/10. E de 26/10 02:27:46 pertence à jornada de 25/10, aberta, sem pausa ou saída comprovada. | **0 de pares fechados** | 0 | Não | Sim¹ | A transfere a jornada anterior. B conserva a entrada aberta. `app/docs/LEIS.md:119`, `:122`, `:131`. |
| col174 26/10 | E de 26/10 02:27 pertence a 25/10. As três marcas de 27/10 pertencem a 26/10. Possível pausa 02:39:56–03:40:39 e saída 05:01:23, com entrada esquecida. | [nao verificado] | 0 | [nao verificado] | Não | Se aplicada a regra da entrada esquecida, há 80:44 após o retorno. B usa a entrada da jornada anterior. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col174 01/11 | Cinco marcas de 31/10 até 01/11 05:08 pertencem a 31/10. Papel das duas E iniciais [nao verificado]. Três marcas de 02/11 pertencem a 01/11, possível pausa 02:47:25–03:47:24 e saída 05:09:11. | [nao verificado] | 0 | [nao verificado] | Não | Possível entrada esquecida, com 81:47 comprováveis após retorno. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col220 10/11 | 21:54:21–D+1 06:00:25. Pausa 03:35:40–04:31:18 (55:38). Todas da jornada de 10/11. | **430:26** | 0 | Não | Não | Última E é saída posicional. Pausa menor em 4:22, dentro da tolerância. `app/docs/LEIS.md:158`, `:80`, `app/docs/CORTES.md:865`. |
| col220 12/11 | 21:59:11–D+1 06:00:20. Pausa 04:01:01–05:00:48 (59:47). Todas da jornada de 12/11. | **421:22** | 0 | Não | Não | Ambas encerram na segunda marca da pausa e perdem a saída posicional. `app/docs/LEIS.md:158`, `:80`. |
| col220 19/12 | Três marcas da manhã de 19/12 pertencem a 18/12. Jornada de 19/12 começa 21:30:36 e termina D+1 07:00:15. Pausa 03:08:25–04:30:08 (81:43). | **487:56** | 0 | Não | Não | Saída posicional e pausa integralmente cumprida. Ambas perdem o trecho após o retorno. `app/docs/LEIS.md:158`, `:80`, `app/docs/CORTES.md:865`. |
| col382 18/12 | Quatro primeiras marcas pertencem a 17/12. Jornada de 18/12 começa 19:25:15 e termina D+1 05:03:05. Pausa 00:47:37–01:27:32 (39:55). | **537:55** | **20:05** | Não | Não | A acerta trabalhado e erra indenização. B também perde pausa e antecipação. `app/docs/LEIS.md:80`, `:118`, `app/docs/CORTES.md:865`. |
| col382 19/12 | Quatro primeiras marcas pertencem a 18/12. Jornada 19:25:06–D+1 05:01:21. Pausa 01:37:13–03:01:50 (84:37). | **491:38** | 0 | Não | Não | A indeniza 60 minutos de pausa cumprida. B perde trabalhado. `app/docs/LEIS.md:80`, `:82`, `app/docs/CORTES.md:865`. |
| col382 20/12 | Quatro primeiras marcas pertencem a 19/12. Jornada 19:20:00–D+1 04:53:58. Pausa 00:57:48–01:49:36 (51:48). | **522:10** | 0 | Não | Sim | B preserva as duas pernas. Suprimido de 8:12 dentro da tolerância. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |
| col474 17/12 | 19:35:06–D+1 05:00:04. Pausa 00:00:04–01:00:06 (60:02). Todas pertencem a 17/12. | **504:56** | 0 | Não | Não | A retira 60 minutos adicionais. B omite a segunda perna. RAMO2 preserva a cauda. `app/docs/CORTES.md:860`, `:865`, `app/docs/LEIS.md:82`. |
| col502 01/12 | 06:02:48–18:00:06. Pausa 16:53:01–17:53:26 (60:25). Todas do dia 01. | **599:41** | 0 | Sim | Não | Conta desde 07:00. Pausa deslocada e cumprida. B omite a segunda perna e indeniza 60. `app/docs/LEIS.md:117`, `:80`, `:82`. |
| col922 20/12 | 23:36:18–D+1 09:21:02. Pausa 06:05:33–07:05:05 (59:32). Todas da jornada de 20/12. | **525:12** | 0 | Não | Não | A perde a segunda perna e indeniza 60. B desconta 60 adicionais. `app/docs/LEIS.md:80`, `:117`, `app/docs/CORTES.md:865`. |
| col923 16/12 | 19:34:48–D+1 06:42:46. Pausa 00:00:28–01:03:28 (63:00). Todas da jornada de 16/12. | **604:58** | 0 | Sim | Não | B corta a entrada antecipada de turno noturno contínuo. `app/docs/LEIS.md:126`, `app/docs/CORTES.md:865`. |
| col923 17/12 | Quatro primeiras marcas pertencem a 16/12. Jornada 19:33:40–D+1 05:01:09. Pausa 00:00:22–00:59:15 (58:53). | **508:36** | 0 | Sim | Não | Pausa deslocada cumprida dentro da tolerância. B perde antecipação e a geometria da pausa. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |
| col923 18/12 | Quatro primeiras marcas pertencem a 17/12. Jornada 19:32:50–D+1 05:10:05. Pausa 00:07:24–01:29:50 (82:26). | **494:49** | 0 | Sim | Não | B perde antecipação e pausa efetiva. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:865`. |
| col923 19/12 | Quatro primeiras marcas pertencem a 18/12. Jornada 19:25:23–D+1 05:07:26. Pausa 01:15:44–02:14:08 (58:24). | **523:39** | 0 | Sim | Não | Pausa dentro da tolerância. B perde antecipação e pausa efetiva. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |

¹ Correta quanto aos pares fechados e à atribuição da entrada aberta. O total efetivamente trabalhado em 25/10 é [nao verificado]. A L-088 exige que o furo permaneça em aberto. `app/docs/LEIS.md:122`.

Nos três dias de col220, a posição também resolve as duas marcas intermediárias gravadas como S. Há precedente expresso dessa figura na bateria da L-115. `app/ponto/tests/test_bateria_lavratura.py:1316`, `:1328`.

## Placar dos 21 dias

Pela interpretação geométrica da L-091, conjugada com a emenda de `app/docs/CORTES.md:865`:

| Veredito | Dias |
|---|---:|
| Somente A certa | **5** |
| Somente B certa | **5** |
| Ambas certas | **0** |
| Nenhuma certa | **8** |
| Sem resposta conclusiva | **3** |
| **Total** | **21** |

Há uma ressalva material. A extensão da RAMO2 à entrada ainda não consta no texto consolidado da L-097 e está registrada como corte em construção. Se prevalecer o recorte antigo da entrada, col820 passa a ter 280:39 trabalhados, tornando B correta. Os casos de col382 e col923 também mudam. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:854`, `:865`.

O adicional noturno em unidade reduzida e sua prorrogação após 05:00 dependem do cadastro contratual e sindical, ausente no anexo. A validação integral da rubrica `noturnos` é [nao verificado]. `app/docs/LEIS.md:85`, `:86`.

## Separação das causas

| Causa | Casos identificados | Sítio no código da cópia |
|---|---|---|
| **Junção e fechamento de turnos** | col174, col220, col474, col502 e col922. Perda de marcas, atribuição à jornada vizinha ou encerramento antes da saída verdadeira. | `app/ponto/turnos.py:255`, `:621`, `:928`, `:1464`. |
| **Corte da janela no motor** | col243 A, col789 A, col840 A. Nos noturnos, col820, col382 e col923 apresentam recortes incompatíveis com a extensão da RAMO2 à entrada. | `app/ponto/motor_calculo_v2.py:1931`, `:1969`, `:2016`, `:2021`. |
| **Valoração da pausa** | col789 A, col840 A, col220, col382 18 e 19/12, col474 A, col502 B e col922. Indenização indevida, suprimido omitido ou desconto adicional. | `app/ponto/motor_calculo_v2.py:2157`, `:3197`, `:3213`, `:3673`. |
| **Batida indeterminada** | col174 24/10, 26/10 e 01/11. A entrada esquecida necessita do tratamento previsto no corte de 23/12. | `app/docs/LEIS.md:652`, `app/docs/CORTES.md:1567`. |

**Achado estrutural na cópia:** `_entrada_efetiva` ainda devolve o marco da entrada quando há minutos exteriores sem autorização. A saída já possui o tratamento específico da RAMO2. Há, portanto, uma assimetria verificável entre as duas pontas diante da lei de 17/12. `app/ponto/motor_calculo_v2.py:1969`, `:2016`, `app/docs/CORTES.md:865`.

A execução específica desses ramos em cada caso e a identidade da conta atualmente utilizada em produção são [nao verificado].

Nenhum arquivo foi criado, editado ou apagado durante esta leitura.

## 26/12 07:12 · sessao bd08af16e717 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: integrar lotes A e B, executar REDs, mutantes e suite pelo Code | onde: app/chamados/views_resolver.py:185

**Lote A construído.** Os seis arquivos autorizados passaram pela análise sintática. REDs, mutantes e suíte [nao verificado]. [nao verificado]

### B1 — Guarda da exceção

- A aprovação confere pessoa, vínculo GLPI, papel, área e módulo de origem. `app/chamados/views_resolver.py:226`.
- REDs: chamado GLPI pela abertura da casa e chamado GPS. Mutantes: retirar a guarda GLPI e retirar `eh_pedido_de_excecao`, respectivamente. `app/chamados/tests/test_resolver_atos.py:32` e `:47`.
- **Junção com B:** usar `eh_pedido_de_excecao(chamado)` no ramo de apresentação da exceção, aproveitando a função de `app/chamados/services/acoes_chamado.py:22` em `app/chamados/services/resolver_caso.py:243`.

### B2 — Recusa sem gravação parcial

- Toda ação da Resolver passa pelo atomic com rollback em `erro`. A resposta `aviso` conserva o ato registrado. A trilha de recusa sai pelo envelope após a transação. `app/chamados/views_resolver.py:247`, `core/respostas.py:164`.
- A correção e a regularização preparam as travas do plantio antes da escrita compartilhada. `app/chamados/services/acoes_disputa.py:434`, `app/chamados/services/fio.py:1035`.
- RED: materialização recusa após a correção efetivamente gravada. Mutante: retirar o rollback em `erro`. O mesmo teste verifica a preservação da validação em `aviso`. `app/chamados/tests/test_resolver_atos.py:91`.
- Chamadores anteriores: fio, modal e detalhe. O teste anterior que exige conservar a correção na porta antiga permanece intacto. `app/chamados/views.py:562`, `:777`, `:1068`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:208`.

### B3 — Foto e aviso

- A Resolver registra a limpeza da foto recém-gravada e agenda o aviso após o commit. A porta original conserva o comportamento padrão. `app/chamados/services/acoes_chamado.py:35`, `:89`, `:103`.
- REDs: recusa após anexar foto e aviso antes do commit. Mutantes: retirar a limpeza do storage e executar o aviso imediatamente. `app/chamados/tests/test_resolver_atos.py:51`, `:72`.

**Achado:** o push do cartório pode sair sincronamente dentro da transação da gaveta, pelo caminho `app/ponto/signals.py:168` → `:114` → `app/ponto/services/cartorio.py:2136` → `app/ponto/management/commands/detectar_ausencias.py:792`. Ocorrência concreta numa recusa da Resolver [nao verificado].

### B4 — Concorrência

- Resposta, GPS e exceção releem o chamado sob a trava da casa, respeitando a ordem Colaborador → Disputa → Chamado → Pergunta. `app/chamados/services/acoes_chamado.py:26`, `app/chamados/models.py:3247`.
- Quatro REDs com `TransactionTestCase` e duas conexões, abrangendo fechamento, cancelamento, GPS e exceção. Mutantes: retirar a releitura sob trava do respectivo ato. `app/chamados/tests/test_resolver_atos.py:203`, `:207`, `:211`, `:215`.

### B5 — Ciência de HE

- Cada dia do lote passa pela conferência do período e da decisão vigente sob a trava da porta. Entradas inválidas e dias já decididos voltam nomeados. `app/chamados/services/resolver_he.py:90`, `:116`.
- REDs: autorização de outro admin entre tela e POST, data inválida e dia fora do período. Mutantes: retirar a guarda de decisão vigente, retirar a guarda do período ou descartar entradas inválidas. `app/chamados/tests/test_resolver_atos.py:231`, `:253`.
- Campos enviados pelo formulário do lote: `de_data` e `ate_data`, já incluídos nos ocultos. `app/chamados/services/resolver_he.py:86`.
- Permanece o escritor da Gestão de HE. `app/ponto/portas/he.py:178`, `:254`.

### B6 — Quarto ponto

- `dia_decidido` recebe e confere lado e motivo. `app/chamados/services/resolver_he.py:45`.
- **Junção com B:** em `app/chamados/views_resolver.py:185`, acrescentar `lado=leitura['lado'], motivo=leitura['motivo']` à chamada.
- RED: decidir HE pelo POST e tentar reabrir o dia com filtro incompatível. Mutante: retirar a guarda de lado e motivo. `app/chamados/tests/test_resolver_atos.py:263`.

**Certificação pendente pelo Code e pelo opus verificador.** [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:226, testemunha=app/chamados/models.py:3247 e app/ponto/portas/he.py:178, RED=app/chamados/tests/test_resolver_atos.py:32, quem-mais-le=app/chamados/views.py:465,777,1068, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11)

## 26/12 07:12 · sessao 33b95000c633 · - · - · origem=Ronald (tmux)

Pela leitura da L-097 literal, com o recorte da entrada e a emenda RAMO2 aplicada à saída do turno noturno: [nao verificado]

| Dia | Trabalhado (min) | Pausa real | Indenizada (min) | A | B |
|---|---:|---:|---:|---|---|
| col243 23/08 | 299,5667 | 55m14s | 0 | Não | Sim |
| col789 06/09 | 439,2833 | 60m43s | 0 | Não | Sim |
| col820 01/09 | 280,65 | 60m15s | 0 | Não | Sim |
| col840 19/09 | 180,6 | 59m30s | 0 | Não | Sim |
| col174 24/10 | [nao verificado] | [nao verificado] | 0 | Não | [nao verificado] |
| col174 25/10 | 0 de pares fechados | Ausente | 0 | Não | Sim |
| col174 26/10 | [nao verificado] | [nao verificado] | 0 | [nao verificado] | Não |

Fundamento: `app/docs/LEIS.md:79-82`, `:117-122`, `:158`, `app/docs/CORTES.md:860`.

Nos dias 24 e 26/10 de col174, a regra da entrada esquecida pode reconhecer a primeira batida como início da pausa e a segunda como retorno, resultando respectivamente em 85m46s e 80m44s de trabalho comprovável. A condição de aplicação e a expressão «em cima» dos marcos não estão resolvidas pelo dado raspado. `app/docs/LEIS.md:652`, `app/docs/CORTES.md:1567`.

A extensão da RAMO2 à entrada antecipada, prevista em `app/docs/CORTES.md:865`, mudaria col820 para 419m58s e ambas as contas seriam incorretas. O corte consta como em construção, e `app/docs/LEIS.md:117` ainda mantém o recorte da entrada.

## 26/12 07:11 · sessao 70653e340ade · - · - · origem=Ronald (tmux)

Subtotal dos sete dias, pela lei escrita incluindo CORTES:854 e :865, que estendem RAMO2 à entrada do turno noturno.

| Dia | Jornada e pausa | Trabalho (min) | Indeniza | A | B |
|---|---|---:|---:|---|---|
| col474 17/12 | 19:35:06–05:00:04, pausa 60m02s | 504m56s | 0 | Não | Não |
| col502 01/12 | 06:02:48–18:00:06, computada desde 07:00, pausa 60m25s | 599m41s | 0 | Sim | Não |
| col922 20/12 | 23:36:18–09:21:02, pausa 59m32s | 525m12s | 0 | Não | Não |
| col923 16/12 | 19:34:48–06:42:46, pausa 63m | 604m58s | 0 | Sim | Não |
| col923 17/12 | 19:33:40–05:01:09, pausa 58m53s | 508m36s | 0 | Sim | Não |
| col923 18/12 | 19:32:50–05:10:05, pausa 82m26s | 494m49s | 0 | Sim | Não |
| col923 19/12 | 19:25:23–05:07:26, pausa 58m24s | 523m39s | 0 | Sim | Não |

As quatro batidas de cada jornada pertencem ao seu dia de início. Em col923, os quatro registros anteriores ao início pertencem à véspera. Fontes L-085, L-087 (LEIS:119,121), PAR (CORTES:820,857,860) e L-115 (LEIS:158). Pausa indenizada pela L-031 complemento (LEIS:80; CORTES:1059).

**Contagem:** cinco somente A, duas nenhuma. Col474 A e col922 B descontam 60 minutos adicionais. Seus pares contrários perdem o segundo bloco. Col502 B perde o segundo bloco e indeniza indevidamente. Em col923 B recorta a entrada ao marco, comportamento encontrado em `app/ponto/motor_calculo_v2.py:1931–1969`, contrariando CORTES:865. Nos últimos três dias também perde a pausa efetiva.

Sítios candidatos para junção de pausas e fecho `app/ponto/turnos.py:1440–1487`. Pré-assinalação artificial adicional pode nascer em `app/ponto/motor_calculo_v2.py:3197–3227` ou `:3662–3688`. A execução específica de cada ramo é [nao verificado].

## 26/12 07:11 · sessao ce61b7510ac5 · - · - · origem=Ronald (tmux)

### Dias 8–14

Todos os minutos abaixo foram calculados pelas marcações de x_1, preservando os segundos. A aplicação integral da RAMO2 é condicional à escala 12x36 ou Comercial que cruza meia-noite. O tipo de escala está ausente no dado (app/docs/CORTES.md:865).

| Dia | Jornada, pausa e atribuição das marcas | Trabalhado integral / com corte | Pausa indenizada | A certa? | B certa? |
|---|---|---:|---:|---|---|
| col174 01/11 | Marcas da noite 31/10 e manhã 01/11 pertencem a 31/10. Em 02/11, 02:47:25 é saída da pausa, 03:47:24 retorno e 05:09:11 saída. Entrada esquecida. Pausa 59m59s | Total [nao verificado]. Trecho final 81m47s / 72m36s | 0 | Não responde | Não responde |
| col220 10/11 | 21:54:21–06:00:25. Pausa 03:35:40–04:31:18, 55m38s | 430,433… / 424,366… | 0 | Não | Não |
| col220 12/11 | 21:59:11–06:00:20. Pausa 04:01:01–05:00:48, 59m47s | 421,366… / 420,216… | 0 | Não | Não |
| col220 19/12 | Marcas da manhã pertencem a 18/12. Jornada 21:30:36–07:00:15, pausa 03:08:25–04:30:08, 81m43s | 487,933… / 398,283… | 0 | Não | Não |
| col382 18/12 | Primeiro bloco pertence a 17/12. Jornada 19:25:15–05:03:05, pausa 00:47:37–01:27:32, 39m55s | 537,916… / 273,166… | 20,083… | Não | Não |
| col382 19/12 | Primeiro bloco pertence a 18/12. Jornada 19:25:06–05:01:21, pausa 01:37:13–03:01:50, 84m37s | 491,633… / 226,733… | 0 | Não | Não |
| col382 20/12 | Primeiro bloco pertence a 19/12. Jornada 19:20:00–04:53:58, pausa 00:57:48–01:49:36, 51m48s | 522,166… / 252,166… | 0 | Não | Sim, se RAMO2 aplicável |

**Fundamentação**

- col174: entrada esquecida, pergunta e retenção da folha, app/docs/LEIS.md:652 e app/docs/CORTES.md:1567.
- col220: saída posicional após único intervalo interior, inclusive S/S, app/docs/LEIS.md:158 e app/ponto/tests/test_bateria_lavratura.py:1310–1326. As duas contas perdem a saída posicional.
- col382: pausa efetivamente batida e tolerância de dez minutos, app/docs/LEIS.md:80 e app/docs/CORTES.md:1059. A conta que reduz a jornada ao marco está condicionada ao alcance da emenda (app/docs/CORTES.md:865).
- Atribuição à véspera pela L-085, app/docs/LEIS.md:119. O adicional noturno reduzido exige informações sobre regime e escala ausentes no dado (app/docs/LEIS.md:85–86).

Placar deste grupo, assumindo a RAMO2 aplicável: cinco nenhuma, uma somente B, uma sem resposta. Sem presumir a escala, são cinco nenhuma e duas sem resposta.

## 26/12 07:07 · sessao 907e340b56a6 · CENTRAL-DE-ACAO-GAVETA · sonda · origem=Code

RESUMO: achado | proximo: conferir a sonda.py e apurar os fechados | onde: app/chamados/catalogo/motor.py:30

## 1. Estoque de `gps_ausente`

| Estado | Chamados |
|---|---:|
| registrado | 12 |
| fechado | 21 |
| resolvido | 17 |
| **Total** | **50** |

Confere: 12 + 21 + 17 = 50. O catálogo considera `registrado` um estado vivo. `(app/chamados/catalogo/motor.py:24)`

- Vivos: **12 chamados, 12 pessoas**. `(app/chamados/models.py:52)`
- Vivos com verbo: **0**. `(app/chamados/catalogo/natureza.py:21)`
- Pessoas sem nenhum outro caso com verbo: **0**, conforme a saída fornecida. O filtro utilizado pela sonda está [nao verificado].

## 2. Vivos por mês do fato

| Mês | Vivos | Entregue ou paga | Fora dela |
|---|---:|---:|---:|
| 2026-11 | 5 | 0 | 5 |
| 2026-12 | 6 | 0 | 6 |
| None | 1 | 0 | 1 |
| **Total** | **12** | **0** | **12** |

O cruzamento acima decorre do total entregue ou pago ser 0. As 12 pessoas estão fora desse conjunto. A soma mensal confere: 5 + 6 + 1 = 12. `(app/chamados/juizes.py:177,2676)`

- Com `batida_id` no contexto: 12.
- Com célula: 0.
- Causa do dia `None`: [nao verificado].

O juiz determina a competência pelo fato datado mais recente. A ausência de fato datado fica fora do conjunto pago. A marca de pagamento externo também conta como competência paga. `(app/chamados/juizes.py:2651,2676; app/folha/services/competencia_paga.py:30)`

## 3. Criados e resolvidos por mês

| Mês | Criados | Resolvidos |
|---|---:|---:|
| 2026-05 | 6 | 2 |
| 2026-06 | 20 | 10 |
| 2026-07 | 8 | 4 |
| 2026-08 | 3 | 1 |
| 2026-10 | 1 | [nao verificado] |
| 2026-11 | 6 | [nao verificado] |
| 2026-12 | 6 | [nao verificado] |
| **Total** | **50** | **17** |

As duas séries conferem com os respectivos totais. Os campos de referência são `criado_em` e `resolvido_em`. `(app/chamados/models.py:74,81)`

| Via dos resolvidos | Chamados |
|---|---:|
| admin | 12 |
| legado | 5 |
| **Total** | **17** |

Confere: 12 + 5 = 17. A via `legado` identifica encerramentos cuja via original não pôde ser derivada na migração. `(app/chamados/migrations/0039_a3_via_backfill.py:9,28)`

Via discriminada por mês: [nao verificado].

**Achado:** existem também 21 `fechado`. O código considera tanto `resolvido` quanto `fechado` encerramentos. A distribuição mensal e as vias desses 21 estão [nao verificado]. `(app/chamados/catalogo/motor.py:30)`

## 4. Conferência dos critérios

- **Verbos:** a partição consulta os créditos das perguntas e aplica o catálogo, que classifica `gps_ausente` como auditoria, com verbo `None`. `(app/chamados/services/raiox.py:65; app/chamados/services/verbos.py:34,47; app/chamados/catalogo/natureza.py:72)`
- **Outros casos com verbo:** o mapa também pode conter `arquivado` e `historico`. É necessário conferir como a sonda tratou essas categorias e qual universo de chamados consultou. `(app/chamados/services/verbos.py:48)`
- **Universo:** a saída informa `CONCLUIU universo=50 erros=0`. Todas as somas apresentadas fecham.

A `sonda.py` não foi localizada na cópia disponibilizada. As definições do código foram conferidas. A correspondência integral entre essas definições e os filtros efetivamente executados em produção permanece [nao verificado].

_7084 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
