# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 16:37** · publicado em **26/12/2026 16:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 16:37 · sessao ba2efb229854 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: construir depois da A2, da LISTA e da fatia 1 da velocidade, teto de 2 voltas | onde: app/chamados/services/pergunta_no_app.py:145

# CONTRATO — CHAMADOS-NAO-LIDO-FORA-DA-TELA

## 1. RESULTADO

- A gaveta Arquivados mostra primeiro os chamados com mensagem nova escrita pelo DP, de qualquer data. `app/chamados/views_arquivar.py:197` — x_1_aval.txt, item B.
- Abrir a conversa marca suas mensagens como lidas. `app/chamados/services/nota.py:126`
- O ícone Chamados no aplicativo e na PWA mostra quantas conversas ainda precisam ser lidas. `app/api/painel_do_app.py:50`, `app/templates/core/dashboard_colaborador_v2.html:82`
- Cada conversa lida reduz o número até zero. Mensagens automáticas e históricos de autoria indeterminada ficam disponíveis para consulta. `app/chamados/models.py:1887` — x_1_aval.txt, item B.

## 2. O NÚMERO

**Fonte única:** ampliar a conta existente em `projecao_do_app`, reutilizando o universo do titular entregue pela A1. Unidade de contagem = chamado distinto com pelo menos uma mensagem humana do DP, escrita após o pouso, ainda não lida. `app/chamados/services/pergunta_no_app.py:131-161`, `app/chamados/services/janela_colab.py:49`

Hoje exige `VIVOS`. Pelo aval B, retirar essa restrição: encerrados, arquivados e antigos acessíveis também contam quando satisfazem o predicado. Encerrar uma conversa não equivale a lê-la. `app/chamados/catalogo/motor.py:24-31`, `app/chamados/services/pergunta_no_app.py:145`

| Leitor | Hoje | Contrato |
|---|---|---|
| App 34 e iPhone | Chaves antigas de `/api/me/` | Exposição condicionada ao caminho comprovado até a gaveta. `app/docs/CORTES.md:1875` |
| App 35 | Chamados com número zero | Número único em `painel`. `app/api/painel_do_app.py:50` |
| PWA | Ícone sem número | Mesmo número recebido pela view. `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:82` |
| `/api/me/` | Projeção comum | Mesma autoridade nos dois kernels. `app/api/views.py:323`, `app/api/views_core.py:309` |
| Painel do colaborador | Badge com prioridade para perguntas | Preserva apresentação e prioridade, lendo a conta corrigida. `app/colaboradores/views.py:1169`, `app/templates/colaboradores/partials/painel_colaborador.html:195` |
| Abas de Chamados | Contagem própria | Leem subconjuntos da mesma seleção de não lidos. `app/chamados/views.py:698-745` |

O badge administrativo é de outra finalidade, alimentado pela fila de decisão. `app/core/context_processors.py:185`, `app/templates/base.html:173`

**Gaveta:** seção superior com todos os não lidos elegíveis, inclusive os da lista corrente. A busca por datas e o limite atual de 50 aplicam-se ao histórico de consulta, garantindo acesso a todos os marcados. `app/chamados/views_arquivar.py:207-220`

**Com ticket:** conta pelas mensagens locais de `FollowupChamado`. Corrigir o link da gaveta, que hoje aponta sempre para `detalhe_local`, cuja consulta exige ausência de ticket. Abrir pelo detalhe GLPI e apresentar as mensagens locais do titular, pois hoje esse detalhe carrega os followups do GLPI. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:270-297,396`

**Encerrado:** abre no detalhe correspondente, local ou GLPI, e pode ser lido sem reabertura. `app/chamados/views.py:247,392,586`

Impacto informado em x_2: 273 chamados fora da lista, 194 pessoas, sendo 173 antigos, 59 arquivados e 41 internos. Quantidade efetiva de mensagens humanas e número após o pouso [nao verificado]. [nao verificado]

## 3. CARIMBO DE LIDO

O GET `/api/chamados/v2/` seleciona os chamados da janela, mas carimba todas as mensagens do colaborador antes de montar a resposta. `app/api/views.py:1006,1031,1113`

Contrato:

- Materializar a resposta e recolher os IDs das mensagens efetivamente serializadas.
- Carimbar exclusivamente esses IDs, pelo escritor `nota.marcar_lidas`, com a guarda do titular herdada da A2.
- Devolver na mesma resposta `chamados_nao_lidos` calculado após o carimbo. Os campos por cartão conservam a informação de novidade da fotografia entregue.
- Mensagem gravada concorrentemente após a fotografia permanece não lida. `app/api/views.py:1113-1175`, `app/chamados/services/nota.py:126-133`

**Versões e caminho até a gaveta:**

- Android 35 entra pela página `/chamados/meu-atendimento/`, cujo botão Arquivados abre a gaveta. `app/api/painel_do_app.py:50`, `app/templates/chamados/meu_atendimento.html:45`
- A API atende uma tela nativa de Chamados. A versão 34 efetivamente chamar `/api/chamados/v2/`, e o iPhone chamar essa mesma porta, estão [nao verificado]. `app/api/views.py:1033`
- Existe a ponte autenticada para ambos chegarem à página web: `/api/webview/token/`, com `next=/chamados/meu-atendimento/`, seguida de `/webview/entrar/`. `app/api/views.py:2996-3022`, `app/core/views.py:1241-1259`
- A existência de botão ou navegação utilizável nessa direção nos dois binários antigos está [nao verificado].
- Para cliente legado sem percurso comprovado, suprimir o número de mensagens nas chaves de apresentação legadas, usando zero no campo numérico e preservando o badge de perguntas. É supressão de apresentação da conta única. O app 35 recebe a conta pelo `painel`. `app/docs/CORTES.md:1781,1874-1877`, `app/api/views.py:368-383`

A supressão precisa ser comprovada nas chaves efetivamente consumidas pelos clientes antigos. O código dos binários está fora desta cópia. `app/docs/CORTES.md:1781`

## 4. MENSAGEM NOVA DE CHAMADO JÁ VISTO

`chamLidos` guarda o ID do chamado permanentemente no navegador. Uma mensagem nova no mesmo chamado não produz ID novo. Além disso, o navegador registra o chamado como visto sem esperar o sucesso do POST. `app/templates/chamados/meu_atendimento.html:161-177`

Cura: retirar essa autoridade do `localStorage`. A fotografia das mensagens novas vem do servidor; a aba visível confirma os IDs das mensagens apresentadas. Repetição é idempotente. As portas unitária e em lote devem aceitar a fotografia de mensagens, restringida ao universo do titular, evitando carimbar mensagens que chegaram depois dela. `app/chamados/views.py:1245-1269`, `app/chamados/services/nota.py:126`

O cartão já apresenta mensagens novas fora da conversa recolhida. Seu marcador passa a ler o mesmo predicado da conta. `app/templates/chamados/partials/_card_atendimento.html:53-65`

## 5. ESCRITORES DE MENSAGEM DP/RH

Censo dos 18 sítios encontrados no código de produção:

| Escritor | Natureza |
|---|---|
| `app/chamados/views.py:1103` — mensagem rápida | Pessoa |
| `app/chamados/services/fio.py:1085` — resposta DP | Pessoa |
| `app/chamados/services/acoes_chamado.py:304` — resposta livre do gestor | Pessoa |
| `app/colaboradores/views.py:2355` — benefício avaliado | Pessoa quando há resposta digitada; sistema quando usa texto automático |
| `app/chamados/views_arquivar.py:49` — arquivamento | Sistema |
| `app/chamados/views_arquivar.py:100` — resgate | Sistema |
| `app/chamados/views.py:1588` — questionário reaberto | Sistema |
| `app/chamados/services/acoes_chamado.py:72` — exceção aprovada | Sistema |
| `app/chamados/services/acoes_chamado.py:229` — geofence autorizado | Sistema |
| `app/chamados/services/acoes_chamado.py:286` — geofence recusado | Sistema |
| `app/chamados/services/acoes_disputa.py:449` — horário corrigido | Sistema |
| `app/chamados/services/validacao.py:1090` — resposta recusada | Sistema |
| `app/chamados/services/disputa_emissao.py:2021` — recobrança | Sistema |
| `app/chamados/services/cobranca.py:185` — cobrança | Sistema |
| `app/chamados/views_cobrar.py:63` — cobrança push | Sistema |
| `app/chamados/views_cobrar.py:146` — cobrança push em massa | Sistema |
| `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:103` — arquivo em lote | Sistema |
| `app/chamados/management/commands/arquivar_competencia_encerrada.py:299` — arquivo em lote | Sistema |

Textos de registro automático continuam classificados como sistema mesmo quando incluem motivo informado pelo operador. A classificação deve nascer em cada chamada da porta única de escrita. `app/chamados/services/nota.py:75-103`

## 6. ESTADO E MARCA DO POUSO [nao verificado]

**Sim, uma migration.** Proposta de campo `origem_mensagem_dp` em `FollowupChamado`, com valores fechados `pessoa`, `sistema` e `NULL` para legado. `app/chamados/models.py:1887-1928`

- A migration deixa todos os registros históricos com `NULL`. Essa é a marca persistida da fronteira do pouso, sem data literal nem reescrita de mensagens. [nao verificado]
- A porta `anexar_ocorrencia` exige classificação explícita para toda nova nota `dp_rh`. O número entra em serviço quando os escritores atualizados estiverem ativos. `app/chamados/services/nota.py:75-103`
- Legado permanece consultável na gaveta, sem entrar no número, inclusive quando o chamado ainda estiver na lista corrente. `app/chamados/views_arquivar.py:207`
- `autor_user` pode ser nulo ou identificar quem disparou ação automática. `evento_chave` identifica deduplicação e pode faltar em notas automáticas. O argumento `tipo` hoje não é persistido. Nenhum deles resolve sozinho a autoria. `app/chamados/models.py:1896,1911`, `app/chamados/services/nota.py:86-101`
- Reutilizar `lido_colaborador_em` e o escritor existente. Zero estado adicional de leitura. `app/chamados/models.py:1899`, `app/chamados/services/nota.py:126`

## 7. RED PELAS PORTAS REAIS

| Porta e caso | Defeito a plantar |
|---|---|
| Gaveta → detalhe → dashboard: antigo com mais de 50 recentes, número 1 → 0 | Aplicar limite ou datas antes dos marcados. `app/chamados/views_arquivar.py:207-219` |
| `/api/me/` nos dois kernels, painel e PWA: duas mensagens no mesmo chamado, encerrado, arquivado e interno | Contar mensagens, restaurar `VIVOS` ou usar universo cru. `app/chamados/services/pergunta_no_app.py:145` |
| Detalhe de chamado com ticket, inclusive colisão entre PK local e ticket | Link local indevido ou carimbo de mensagem ausente da conversa. `app/chamados/views.py:247-297` |
| GET nativo: mensagem entregue, antiga fora da resposta e mensagem concorrente | Restaurar carimbo global ou carimbar por chamado inteiro. `app/api/views.py:1031,1113` |
| Navegador: ver chamado, receber segunda mensagem e abrir novamente; simular falha do POST | Restaurar `chamLidos` ou confirmar antes do sucesso. `app/templates/chamados/meu_atendimento.html:164-178` |
| Cada uma das 18 portas escritoras, com usuário DP autenticado | Classificar toda nota `dp_rh` como humana ou deduzir pelo texto. `app/chamados/services/nota.py:86-103` |
| Migration sobre histórico misto, seguida de nova resposta humana | Preencher legado como humano ou aceitar nova nota DP sem classificação. `app/chamados/models.py:1895-1917` |
| App legado sem caminho à gaveta e app 35 com caminho | Exibir número inalcançável ou perder o número do 35. `app/api/painel_do_app.py:50`, `app/docs/CORTES.md:1874` |

Controles obrigatórios: os seis módulos internos, outro titular, pergunta de Avisos ligada a interno e operação administrativa. `app/chamados/services/janela_colab.py:30-37`, `app/docs/CORTES.md:1882`

## 8. ARQUIVOS, DEPENDÊNCIAS E APETITE

- `janela_colab.py`, `views_arquivar.py`, `views.py`, `api/views.py`, `pergunta_no_app.py` e `acoes_chamado.py` cruzam A1/A2. Construir sobre a base já integrada, conforme x_1. `app/chamados/services/janela_colab.py:49`
- `fio.py` cruza a CENTRAL-DE-ACAO-GAVETA e é consumido pela LISTA. Alterar a declaração de autoria na porta de mensagem sobre a versão integrada. `app/docs/CORTES.md:2042-2047,2133`, `app/chamados/services/fio.py:1085`
- `models.py`, migration, `nota.py` e os escritores da seção 5 formam a alteração de estado. `app/core/portas.py:243`
- Os dois kernels da API, `painel_do_app.py`, `core/views.py`, templates dos ícones, gaveta, cartões e detalhe são os leitores a ajustar. `app/docs/CORTES.md:1874-1876`
- Interseção efetiva com diffs das demais cópias [nao verificado].

**Cabe em até duas voltas, como estimativa [nao verificado].** Uma fatia integrada. A primeira exclusão de escopo é habilitar o badge nos clientes legados sem navegação comprovada. O restante constitui o aceite obrigatório do B. Bloqueio na segunda volta retorna ao Ronald, conforme x_1.

Migration torna a obra mão única: RED antecedente, mutantes mortos, suite inteira, verificador Codex, opus final e APROVA-DIFF. `CLAUDE.md:163-177`, `.claude/skills/codex-e-agentes/SKILL.md:23-31`

**LEI-AKITA:** origem=`pergunta_no_app.py:145`, testemunha=universo A1, RED=seção 7, quem-mais-le=seções 2 e 8, juízes novos=0, padrão=juiz único/escritor único. `CLAUDE.md:63`, `app/docs/GLOSSARIO.md:12`

## 9. PERGUNTAS DE LEI PARA RONALD

**Zero.** O aval B resolve o alcance, a autoria e a condição de zerar. A migration e o tratamento compatível dos clientes são decisões técnicas. `.claude/skills/paradas-e-avais/SKILL.md:41-46`

Conferência do contrato contra as leis consultadas sem divergência identificada. A restauração do número emenda expressamente a suspensão anterior. `app/docs/CORTES.md:1874-1882`, `CLAUDE.md:203-208`

## 26/12 16:35 · sessao 4d9b5fa8332b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar reconferencia e ABRE A1; B so contrato | onde: CLAUDE.md:239 [nao verificado]
ITENS: A1 verde | A2 fechada | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

**DIVERGENCIA**

Nenhuma no escopo aberto. A divergencia de A2 permanece estacionada (anexo x_5_como_se_cumpre.txt:3-9).

**OBSERVACAO**

1. A1, isoladamente, preserva todas as chaves de `/api/me/`. A contagem e o badge independem de `janela_colab.py` (`app/chamados/services/pergunta_no_app.py:143-162`, `app/api/views.py:323-384`, `app/api/views_core.py:309-368`).
2. O corte anterior proibe mudar `chamados_visiveis_colab`. A1 autoriza expressamente sua refatoracao, preservando o universo da lista de trabalho (`app/docs/CORTES.md:1881`, anexo `x_1_aval.txt:5`, `CLAUDE.md:211-215`).
3. A frase ”o item sem divergencia segue” autoriza a separacao, mas o portao AVAL-CONFERIDO continua exigindo recibo valido desta reconferencia antes do construtor (`CLAUDE.md:239-242`, `bin/disjuntor.py:3395-3397`).
4. A3 e A4 seguem verdes. Preservam Avisos e os portoes de verificacao (`app/docs/CORTES.md:1882`, `CLAUDE.md:175-178`).
5. A5 e B seguem verdes. A prioridade foi expressamente alterada e o contrato de B permanece em leitura (anexo `x_1_aval.txt:9-10`, `CLAUDE.md:211-215`).

**NAO VERIFICADO**

- Recibo efetivamente gravado, vagas, diffs das outras copias e producao [nao verificado].

## 26/12 16:32 · sessao 7ec05afb18e8 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: ABRE fatia 1; devolver A2 ao Ronald | onde: app/chamados/services/pergunta_no_app.py:151
ITENS: A1 verde | A2 vermelho | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

## DIVERGENCIA

- **A2 — A emenda de `/api/me/` precisa abranger também `chamados_badge`.** O aval diz “emenda so nisso o item (4)”. A regra vigente exige que as demais chaves conservem seus valores (`app/docs/CORTES.md:1875,1881`). Entretanto, `chamados_badge` deriva de `chamados_nao_lidos` e necessariamente muda quando a contagem diminui e não há perguntas pendentes (`app/chamados/services/pergunta_no_app.py:151-156`). O painel administrativo também lê essa projeção (`app/colaboradores/views.py:1169`). Preservar a contagem antiga ali contrariaria o juiz único (`CLAUDE.md:14-16`). A emenda precisa autorizar expressamente esse efeito.

## OBSERVACAO

1. **A1 pode começar imediatamente.** O corte tem autoridade para alterar escopo e ordem (`CLAUDE.md:211-215`). A dependência com a GAVETA está no tratamento administrativo de `processar_post_fio` (`app/docs/CORTES.md:2042,2047`).

2. **As portas de A1 existem.** Gaveta, detalhe local, detalhe por ticket, lista parcial, mensagem por ticket e anexo. A lista principal e o GET nativo já excluem internos. Na conferência das rotas, nenhuma porta adicional de leitura pelo titular foi localizada (`app/chamados/urls.py:13-38`, `app/relatorios/urls.py:27`, `app/api/views.py:1006`).

3. **A1 — cuidado com a fronteira.** O universo-base deve incluir os arquivados comuns. O filtro de silêncio pertence à lista de trabalho. A guarda por ticket deve anteceder também o redirecionamento local. Preserve a permissão específica do anexo, `ver_relatorios` (`app/chamados/services/janela_colab.py:69-72`, `app/chamados/views.py:248-267`, `app/relatorios/views.py:21-24,1090-1097`).

4. **A3 — a resposta permanece disponível.** Avisos consulta as perguntas independentemente dos chamados. As portas HTML e API respondem pela identidade e vitalidade da pergunta. A proteção dos chamados pode ser aplicada sem fechar essas portas (`app/chamados/views.py:652-658,1366-1402`, `app/api/views.py:2586-2604`). É exatamente o exigido pelo corte anterior (`app/docs/CORTES.md:1882`). A cobrança recebe texto de cadastro sem consultar o conteúdo da conversa (`app/comunicados/services.py:85-100`).

5. **A4 — APROVA-DIFF.** Sem `bin/`, migration ou pétrea, o juiz retorna `guardado=nenhum` e dispensa mecanicamente o recibo. A leitura final pelo opus continua exigida pelo novo aval, com a inteira verde e o caso de origem conferido (`bin/disjuntor.py:2601-2605,2664-2666,4937-4942`, `CLAUDE.md:46-49`).

6. **A5 — prioridade válida, respeitadas as travas.** O corte altera a ordem anterior. Continuam aplicáveis o teto de vagas, um run por banco, a exclusividade da bateria de host e a certificação da árvore que pousa (`CLAUDE.md:146-154,211-215`, `app/docs/CORTES.md:1462`, `.claude/skills/raias-e-pouso/SKILL.md:41-49`). Pouso próprio é compatível com o rito.

7. **B — o contrato é necessário.** A gaveta atualmente limita a 50 e aponta todos os registros ao detalhe local. `chamLidos` guarda IDs de chamados, e notas automáticas podem ter autoria `dp_rh`. São precisamente os pontos que o contrato precisa resolver antes de construir (`app/chamados/views_arquivar.py:218`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/meu_atendimento.html:164-177`, `app/chamados/views_arquivar.py:46-49`). A devolução do número está autorizada quando o colaborador puder zerá-lo (`app/docs/CORTES.md:1874,1880`).

## NAO VERIFICADO

- Diff das cópias vivas, disponibilidade efetiva das vagas e baterias.
- Percurso nativo da versão 34 e do iPhone.
- Medidas de produção e conteúdo individual dos chamados.
- Registros posteriores de 26/12 ausentes desta cópia, considerados conforme os anexos fornecidos.

Todos [nao verificado] independentemente.

## 26/12 16:29 · sessao e14125b33853 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a premissa de D-2 e certificar a suite | onde: app/chamados/services/acoes_chamado.py:24

- **D-1 — Feito.** Os dois imports retornaram ao topo (`fio.py:234`).
- **D-2 — Feito, com achado.** Mantidos os imports locais (`fio.py:946-947`) e `_ac_geo.MODULOS_GPS` (`fio.py:919`). A constante nasce nesta obra (`acoes_chamado.py:24`) e está ausente no commit informado de produção, `49a1e6b1`.
- **D-3 — Varredura.** Nenhum outro import tardio de produção pede símbolo novo. Há um em teste (`test_resolver_atos.py:577`), excluído pelo selo (`bin/import_tardio_contra_o_ar.py:166`). O import do topo não fecha ciclo de inicialização (`acoes_chamado.py:342-373`).

**Selo isolado** (`bin/tests/test_import_tardio_contra_o_ar.sh:23-44`).

- RED na BASE, 2 acusados.
- Após a cura, rc 0, **OK e MORDE**, 6900 imports tardios, zero acusados.
- Mutante descrito em `fio.py:234`: retirar os dois nomes do topo e restituir os imports locais, reproduzindo o RED da BASE.

Suite e comportamento em execução [nao verificado]. [nao verificado]

## 26/12 16:26 · sessao e2aa3054469b · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: registrar reconferencia verde e seguir ultima volta | onde: CLAUDE.md:238-241 [nao verificado]

## DIVERGENCIA

Nenhuma. D01 permanece resolvida. D02 foi corrigida sem ampliar nem encolher o aceite do Ronald. `CLAUDE.md:31,162-174`; `x_5_como_se_cumpre_o_item_8.txt:5-13`.

## OBSERVACAO

O item (2) corrigido abrange todas as respostas marcadas como catálogo, inclusive `catalogo_erro_transitorio` e `catalogo_pedido_ilegivel`, preservando o comportamento dos erros gerais. Nenhuma nova divergência na EXECUCAO. `x_1_aval.txt:6`; `x_5_como_se_cumpre_o_item_8.txt:13`; `app/core/views_ia.py:1055-1082`.

## NAO VERIFICADO

Implementação, novos REDs e recibo da reconferência pelo wrapper. [nao verificado]

## 26/12 16:20 · sessao 9932219cb317 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: armar construtor atras do pouso do registro | onde: bin/acorda.py:215-245

# A. Desenho da fatia 1

### 1. Identidade

A identidade lógica deve reunir **obra, autorização do plano, SHA, geração, etapa e gatilho**. A sessão declara uma identidade imutável da autorização no plano. A ACORDA guarda essa identidade na reserva, junto de um `passo` exclusivo daquela reserva. (`bin/acorda.py:44-78,222-245`)

**Não precisa mudar `bin/tentativa.py`.** Basta reservar antecipadamente um `passo` como `orq-<uuid>` e passá-lo ao registro. A recuperação procura exatamente `(obra, passo)`, exige uma única abertura e verifica tipo, árvore e evidência. O identificador individual encontrado passa a integrar a trilha. O registro admite duas tentativas com o mesmo `passo`, portanto a unicidade precisa ser garantida pela ACORDA. (`x_3_registro_em_prova.py:138-162`)

### 2. Estados da reserva

Proposta de transições, fundamentada em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410` e `x_3_registro_em_prova.py:44-121`.

| Trilha | Registro | ACORDA | Acorda? |
|---|---|---|---|
| Sem reserva | Desconhecida | Admitir e reservar | Não |
| Reservada | Desconhecida | Despachar sob exclusão da própria reserva, após reconferir ausência de abertura | Não |
| Reservada ou vinculada | Rodando | Vincular, se necessário, e esperar | Não |
| Reservada ou vinculada | Verde íntegro | Conferir identidade e aceite, encaminhar próximo passo autorizado | Não, se houver próximo passo despachável | [nao verificado]
| Reservada ou vinculada | Sem vez | Preservar 75 e reconsiderar pelo juiz do recurso | Se exigir decisão |
| Reservada ou vinculada | Vermelho | Publicar código e evidência | Sim |
| Reservada ou vinculada | Sem fim | Conciliar unidade e eventual recibo remoto; dúvida persistente vira divergência | Sim, se persistir |
| Vinculada | Desconhecida | Divergência, sem repetir | Sim |
| Sem reserva | Tentativa existente | Não adotar tentativa alheia | Sim, quando houver conflito com plano armado |
| Consumida | Mesmo verde íntegro | Reconhecer consumo anterior | Não | [nao verificado]
| Consumida | Qualquer estado contraditório | Divergência | Sim |

Para a volta, retirar o vencimento da reserva em `bin/rc_sem_colher.py:358-368`. Para os demais passos, conservar exatamente a regra atual.

### 3. Recuperação

| Instante da queda | Disco | Passagem seguinte |
|---|---|---|
| Antes da reserva | Plano autorizado | Admissão normal |
| Reserva antes da abertura | Reserva com identidade exclusiva | Executor serializado reconfere o registro antes de abrir |
| Abertura antes do vínculo | Reserva e `abriu` | Recupera a tentativa por igualdade de identificadores |
| Fechamento antes do consumo | Reserva e `fechou` | Confere resultado, publica recibo e retoma consumo |
| Consumo antes da confirmação do sucessor | Consumo e intenção duráveis | Reconcilia o despacho, sem repetir GO incerto |

A trava da reserva deve alcançar o lançador, inclusive na janela em que a ACORDA morre antes de confirmar GO. Ausência de abertura durante um lançamento ainda vivo não autoriza repetição. (`bin/acorda.py:195-212,218-245`; `x_3_registro_em_prova.py:138-162`)

### 4. Plano

Acrescentar ao `PROXIMO.md` uma declaração explícita `- volta:` com etapa, identidade da autorização, cópia, base, saída e teto. Ela identifica uma etapa de `lanca` ou da cadeia existente. A ACORDA chama a porta registrada com argumentos estruturados. Os leitores atuais do plano são a própria ACORDA, o juiz da espera e `colher_rc.py`. (`bin/acorda.py:34-105`; `bin/rc_sem_colher.py:343-349,376-410,548-560`; `bin/colher_rc.py:108-125`)

### 5. Consumo e espera

O juiz continua sendo `bin/rc_sem_colher.py`, especialmente `Acorda.consumiu`, `vai_consumir`, `colheu` e `main`. O consumo da volta passa a ser reconhecido pela identidade exata na trilha. (`bin/rc_sem_colher.py:386-410,883-926`)

A ACORDA publica o `r.rc` compatível, derivado do fechamento registrado e vinculado à tentativa, para conservar a espera única. É necessário porque a volta escreve `.log` e `.fim`, enquanto a espera pergunta novamente ao juiz quando aparece `.rc`. (`bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038`)

### 6. Persistência

**Cabe na trilha existente.** Acrescentar eventos próprios da volta ao TSV de sete colunas, com identidade, vínculo, resultado e consumo no campo de detalhe. Um escritor da trilha, a ACORDA, e leitores compartilhados. O registro conserva seus escritores próprios. (`bin/acorda.py:109-113,218-245`; `bin/rc_sem_colher.py:279-310`; `x_3_registro_em_prova.py:32-41,83-88`)

---

# B. Matriz de casos vermelhos

Os selos abaixo são destinos propostos. A falha indicada corresponde à leitura do código atual, sem execução de testes. [nao verificado] [nao verificado]

**Legenda:** A = `bin/tests/test_acorda.sh`, J = `bin/tests/test_rc_sem_colher.sh`, C = `bin/tests/test_colher_rc.sh`, T = `bin/tests/test_tentativa.sh` após o pouso.

| Caso | Montagem em raiz própria | Resultado exigido | Lacuna atual | Selo / systemd |
|---|---|---|---|---|
| B01 — Dois despachantes | Duas passagens simultâneas, mesmo plano de volta | Uma reserva válida, uma abertura, uma execução | A trava existente protege GO, mas não vincula tentativa registrada. `bin/acorda.py:218-245` | A / não |
| B02 — Queda antes da abertura | Matar após reserva, antes de GO, incluindo corrida com executor atrasado | Uma abertura total, recuperável pela reserva | Reserva atual expira em 180 s. `bin/rc_sem_colher.py:358-368` | A / não |
| B03 — Queda após abertura | Matar despachante antes de gravar vínculo, com unidade viva | Recuperar a tentativa original mesmo depois de 180 s | A trilha guarda PID e caminhos. `bin/acorda.py:242-245` | A / sim |
| B04 — Recibo órfão, antigo ou outra árvore | Plantar fechamento sem abertura, recibo de outra autorização, SHA diferente e `r.rc` anterior | Nenhum avanço, divergência identificada | `_passo` aceita existência de recibo e `_zero` lê o código. `bin/acorda.py:81-105` | A + J / não |
| B05 — Abertura sem fechamento | Registro com abertura; unidade viva, ausente e consulta indisponível | Distinguir rodando de sem fim; sem novo lançamento incerto | A ACORDA ainda não consulta `estado`. `bin/acorda.py:215-245`; `x_3_registro_em_prova.py:99-121` | A / sim, além do teste sintético |
| B06 — Duplicidade ou corrupção | Dois fechamentos, duas aberturas candidatas, linha truncada, campo duplicado | Impedir consumo e acordar por divergência | A ACORDA não lê a integridade do registro. `bin/acorda.py:227-245` | A + J / não |
| B07 — Código original | Porta sai 1 e deixa descendente que termina 0 | Fechamento e recibo continuam 1; nenhuma etapa seguinte | O executor atual descarta o RC recebido do titular. `bin/acorda.py:206-210` | A + T / sim |
| B08 — Cliente morto, pista possível | Saída contém host, ID e SHA do pedido; cliente local morre | Consultar o mesmo recibo; impedir repetição e verde inferido | A identificação remota existe na suite, mas inexiste reconciliação na ACORDA. `bin/suite.sh:669-678,716-782` | A / não, SSH simulado |
| B09 — Falta de vaga | Ocupar a lease real da fixture, depois liberá-la | Nada abre enquanto ocupada; abertura única quando admitida | O portão atual existe, mas falta integração da reserva da volta. `bin/acorda.py:147-192,239-245` | A / não |
| B10 — Sem vez e limite | Registro fecha 75, com controles 1, 3 e 71; decisão de limite entregue pelo juiz | Preservar falta de vez; nenhuma promoção a verde ou vermelho de prova | O caminho atual não interpreta o fechamento registrado. `bin/volta_intermediaria.sh:88-103`; `bin/acorda.py:206-210` | A + J / não |
| B11 — Colheita interrompida | Interromper antes e depois da publicação do recibo, do consumo e da publicação do próximo plano | Retomada idempotente, plano utilizável e consumo único | A colheita atual usa caminho e mtime. `bin/colher_rc.py:94-125,155-168` | A + C / não |
| B12 — Obra encerrada ou verificador bloqueado | Encerrar a obra durante a tentativa; armar sucessor interditado pelo juiz | Entregar decisão à sessão, preservar evidência e dependentes | A seleção da ACORDA percorre planos armados sem ligação ao resultado registrado. `bin/acorda.py:93-105,233-245`; `bin/rc_sem_colher.py:448-462,630-676` | A + J / não |
| B13 — Origem verde | Volta registrada verde e próximo passo mecânico já autorizado | Sucessor abre uma vez; espera real chega ao teto sem listar essa obra | A colheita atual depende de `LANCADO` e hora do `.rc`. `bin/rc_sem_colher.py:386-410` | A + J / não e confirmação na VM |
| B14 — Origem vermelha | Volta registrada fecha 1 durante a espera | A sessão acorda com tentativa, código e caminho da evidência; sucessor não abre | O registro não produz o `.rc` esperado pelo vigia. `bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038` | A + J / não e confirmação na VM |
| B15 — Pausa antes do despacho | Plano armado e `logs/acorda/pausada` presente | Zero aberturas e zero pedidos | O controle direto já existe; falta provar a porta registrada. `bin/acorda.py:218-221` | A / não |
| B16 — Pausa após despacho | Unidade iniciada, portão da pista ainda não chamado; pausar e testar também pausa seguida de soltura | Recusa 71, zero pedidos e zero fallback à VM | O controle direto já existe; a unidade precisa receber `ACORDA_GERACAO`. `bin/suite.sh:417-430,829-832` | A / sim |
| B17 — SHA fora do plano | Cópia com SHA diferente do autorizado, chamada pela unidade | Recusa 71, zero pedidos | A unidade só repassa variáveis explicitamente nomeadas. `bin/suite.sh:420-422`; `x_3_registro_em_prova.py:153-162` | A / sim |

B13–B14 correspondem às duas metades do CASO-DE-ORIGEM. B15–B17 correspondem aos três casos obrigatórios do item (5). (`x_1_aval.txt:3,8`)

## Particularidades que os casos precisam provar

- **Vaga durante a execução:** o titular atual mata o grupo executor se perder o pipe. A unidade do registro vive em outra sessão, portanto B03 precisa medir também a continuidade da lease durante a queda da ACORDA. A correção deve permanecer na ACORDA, usando o protocolo existente de admissão. (`bin/codex_admissao.py:148-165,295-306`; `bin/acorda.py:195-212`; `x_3_registro_em_prova.py:153-162`)
- **Espera realmente exercitada:** B13 e B14 precisam começar com a espera em curso, sem outro `.rc` recente que disfarce a falta de sinal da volta. (`bin/disjuntor.py:4035-4038`; `bin/tests/test_rc_sem_colher.sh:1079-1111`)
- **Pausa com trabalho em voo:** reconciliar e disponibilizar a colheita mesmo com a pausa presente. Hoje `_passagem` retorna imediatamente ao encontrá-la. (`bin/acorda.py:220-221`; `x_1_aval.txt:8`)
- **Fechamento duplicado:** a classificação textual de `estado` pode ser `vermelho` quando há dois fechamentos. O consumidor deve reconhecer a duplicidade como divergência. (`x_3_registro_em_prova.py:65-75,91-121`)
- **Censo do registro:** o C15 de x_4 rejeita leitores novos de `registro.jsonl`. Seu inventário precisa passar a admitir exclusivamente o leitor contratado, conservando o caso que pega leitor clandestino. (`x_4_teste_do_registro.sh:120-148`)
- **Regressões obrigatórias:** os selos `test_suite_pista_c16.sh`, de recibo e coleta, e `test_suite_rota_pista.sh`, de rota, trava e recusa, permanecem verdes. (`bin/tests/test_suite_pista_c16.sh:190-284`; `bin/tests/test_suite_rota_pista.sh:674-714`)

O limite de uso do Codex permanece sob seu juiz. Nesta fatia, B10 prova a preservação da decisão recebida, sem construir um classificador de cota. (`x_1_aval.txt:11`; `bin/volta_intermediaria.sh:94-103`)

---

# C. Defeitos plantados

Proposta de **20 defeitos**, cada qual retirando uma regra da construção. Os resultados da aplicação dos mutantes estão [nao verificado].

| Nº | Defeito plantado | Caso que pega |
|---:|---|---|
| 1 | Retirar a exclusão entre despachantes | B01 |
| 2 | Gravar a reserva depois do GO | B02 |
| 3 | Autorizar repetição quando passam 180 s | B03 |
| 4 | Reabrir quando existe lançador ainda entre reserva e abertura | B02 |
| 5 | Vincular pelo horário ou somente pela obra | B04 |
| 6 | Aceitar tentativa de outro SHA | B04 |
| 7 | Aceitar fechamento sem abertura | B04 |
| 8 | Tratar unidade viva como sem fim apta a repetição | B05 |
| 9 | Aceitar dois fechamentos | B06 |
| 10 | Aceitar registro parcialmente ilegível | B06 |
| 11 | Usar retorno do lançador ou do último descendente como verde | B07 | [nao verificado]
| 12 | Liberar a lease enquanto a unidade continua viva após queda da ACORDA | B03 |
| 13 | Repetir pedido remoto sem consultar o ID aceito | B08 |
| 14 | Despachar sem admissão | B09 |
| 15 | Transformar 75 em sucesso ou vermelho de prova | B10 |
| 16 | Consumir novamente após interrupção | B11 |
| 17 | Avançar após encerramento ou bloqueio | B12 |
| 18 | Calar vermelho ou acordar verde já consumido | B13–B14 | [nao verificado]
| 19 | Ignorar pausa ou omitir `ACORDA_GERACAO` | B15–B16 |
| 20 | Omitir `ACORDA_SHA` | B17 |

Âncoras das regras atacadas: `bin/acorda.py:93-113,147-245`; `bin/rc_sem_colher.py:287-410`; `bin/colher_rc.py:137-168`; `bin/suite.sh:417-430,669-782`; `x_3_registro_em_prova.py:44-162`.

---

# D. Tamanho

Estimativa de linhas novas ou alteradas, sem contar releitura de linhas intactas. [nao verificado]

| Arquivo | Código | Teste | [nao verificado]
|---|---:|---:|
| `bin/acorda.py` | 180–230 | — |
| `bin/rc_sem_colher.py` | 140–190 | — |
| `bin/colher_rc.py` | 15–35 | — |
| `bin/tests/test_acorda.sh` | — | 230–300 |
| `bin/tests/test_rc_sem_colher.sh` | — | 120–170 |
| `bin/tests/test_colher_rc.sh` | — | 60–90 |
| `bin/tests/test_tentativa.sh` | — | 15–25 |
| **Total** | **335–455** | **425–585** |

**Cabe em duas voltas, como orçamento de construção.** [nao verificado]

- Volta 1: casos vermelhos, implementação integral da porta e seus selos, inclusive consumo pela espera.
- Volta 2: cura dos bloqueios confirmados pelo verificador e repetição dos portões.

O ponto de maior risco é a duração da lease sob queda entre GO e confirmação. Se a prova demonstrar que a solução exige mudar o titular, a fronteira a devolver é `bin/codex_admissao.py:148-165,295-306`. Se não for possível despertar pela publicação do recibo existente, a fronteira é `bin/disjuntor.py:4035-4038`. Nenhuma dessas alterações integra o pedido. (`x_1_aval.txt:5,8,10-11`)

---

# E. Pedido do construtor

```
leitores:
- bin/acorda.py:44-105,215-245 — plano, gatilho e despacho.
- bin/rc_sem_colher.py:229-276,287-410,548-560,630-676,883-926
  — trilha, plano, consumo e juiz da espera.
- bin/colher_rc.py:86-125,137-168 — publicação e colheita.
- bin/disjuntor.py:4025-4038,4268-4298 — espera única.
- bin/hook_stop_fila1.py:1732-1801 — juízes existentes.
- bin/rito.py:46-53,108 — leitor e porta de colheita.
- bin/suite.sh:417-430,560-575,669-782,825-835
  — geração, SHA, recibo remoto e recusa.
- bin/tentativa.py — interface do anexo x_3:44-121,138-168,
  reconferir na base pousada.

escritores:
- bin/acorda.py:109-113,218-245 — reserva, vínculo, resultado,
  projeção do recibo e consumo da volta.
- bin/colher_rc.py:66-84,155-168 — PROXIMO e marca V6.
- bin/pausar.sh:33-41,74-91 — pausa e geração.
- bin/codex_pergunta.sh:646-675 — plano legado.
- bin/volta_intermediaria.sh:105-110 — log, fim e código da porta.
- x_3_registro_em_prova.py:32-41,83-88,138-168
  — abertura e fechamento da tentativa.

leis lidas:
- CLAUDE.md:162-178 — princípio, RED e portões.
- CLAUDE.md:292-310 — espera única.
- CLAUDE.md:344-357 — rito da pétrea.
- app/docs/CORTES.md:878-881 — orquestrador e fronteiras.
- app/docs/CORTES.md:1572-1588,1679-1692 — registro novo.
- .claude/skills/cura-e-selos/SKILL.md:13-57 — cura e selos.
- .claude/skills/codex-e-agentes/SKILL.md:22-23,43-70
  — construção, entrega, vaga e resumo.
- .claude/skills/fila-e-dossie/SKILL.md:32-36 — dossiê.
- .claude/skills/raias-e-pouso/SKILL.md:36-50 — cópia e pouso.
- x_1_aval.txt:3-13 — contrato aprovado e emendas.

decisoes:
- Identidade declarada no plano e reserva exclusiva, com passo
  reservado pelo chamador. bin/acorda.py:44-78,242-245;
  x_3_registro_em_prova.py:138-162.
- Persistência na trilha existente. bin/acorda.py:109-113.
- Consumo exato reconhecido pelo juiz da espera.
  bin/rc_sem_colher.py:386-410.
- Aproveitamento da admissão existente.
  bin/acorda.py:147-212.
- A espera recebe o resultado pela publicação do recibo convencional.
  bin/disjuntor.py:4035-4038.
- Pausa antes do despacho e pulso de geração até a pista.
  bin/pausar.sh:74-91; bin/suite.sh:417-430.

perguntas de lei: 0
```

**OBRA:** ESMERIL-DA-FABRICA  
**PAPEL:** construir  
**FATIA:** 1 — orquestrador, somente volta  
**BASE:** @H@  
**COPIA:** @W@

Objetivo aprovado pelo RUNNER-ORQUESTRADOR-DUAS-RESPOSTAS-2612-1550. A construção abre depois do pouso do registro, em vaga livre, sobre a main daquele dia. O pouso espera a semana aprovada. Teto de duas voltas de construção. (`x_1_aval.txt:4-5,9-10`) [nao verificado]

### Arquivos autorizados

- `bin/acorda.py`
- `bin/rc_sem_colher.py`
- `bin/colher_rc.py`
- `bin/tests/test_acorda.sh`
- `bin/tests/test_rc_sem_colher.sh`
- `bin/tests/test_colher_rc.sh`
- `bin/tests/test_tentativa.sh`, exclusivamente para atualizar o censo C15 e provar os leitores autorizados.

Fronteiras fundamentadas em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410`, `bin/colher_rc.py:137-168` e `x_4_teste_do_registro.sh:120-148`.

### Ordem do trabalho

1. Reconferir a interface de `bin/tentativa.py` da base @H@ contra x_3 e x_4. Conferir as leis e o censo de leitores e escritores. (`.claude/skills/cura-e-selos/SKILL.md:13-34`)
2. Escrever e demonstrar os casos vermelhos pelo motivo certo, começando por B13 e B14, o CASO-DE-ORIGEM. (`CLAUDE.md:162-178`; `x_1_aval.txt:3`)
3. Introduzir a declaração explícita da volta no plano e a identidade durável da reserva. Conservar o comportamento dos planos legados. (`bin/acorda.py:34-105`)
4. Reservar sob `lanca.lock`. Usar um `passo` exclusivo, persistido antes de GO. Serializar a abertura por reserva, reconferindo o registro dentro dessa exclusão. (`bin/acorda.py:218-245`; `x_3_registro_em_prova.py:138-162`)
5. Despachar pela admissão existente, usando a interface equivalente a `tentativa.py lanca --obra ... --passo ... --tipo volta --arvore ... --teto ... --env ACORDA_GERACAO --env ACORDA_SHA -- <copia> <base> <saida>`. O `--pasta` deve apontar para a raiz da porta autorizada. (`bin/acorda.py:147-212,238-245`; `bin/volta_intermediaria.sh:35-42`; `x_3_registro_em_prova.py:138-162`)
6. Recuperar reserva, unidade e fechamento sem correlação temporal. Em caso de retorno ambíguo da pista, consultar o host e ID aceitos pela porta existente. Sem prova conclusiva, entregar divergência. (`bin/suite.sh:669-782`; `x_3_registro_em_prova.py:99-121`)
7. Publicar o recibo da volta atomicamente, com identidade e evidência. Persistir o consumo e a intenção do sucessor antes de permitir seu despacho. Uma confirmação incerta de GO do sucessor exige reconciliação ou divergência. (`bin/colher_rc.py:66-84`; `bin/acorda.py:242-245`)
8. Integrar `Acorda.consumiu`, `vai_consumir`, `colheu` e os demais pontos necessários da mesma fotografia do juiz. Verde com sucessor consumido cala. Vermelho e divergência acordam com evidência, inclusive quando a volta produziu um fechamento sem `.rc` legado. (`bin/rc_sem_colher.py:229-276,386-410,487-501,883-926`)
9. Demonstrar todos os selos, defeitos plantados e controles legados, incluindo os testes de pausa e SHA através da unidade registrada. (`x_1_aval.txt:8,10`) [nao verificado]

A recuperação da volta não depende de o relógio passar de 180 s. A condição legada permanece nos demais passos. (`bin/rc_sem_colher.py:358-368`)

### Casos obrigatórios

- B01 — Dois despachantes, uma abertura.
- B02 — Queda após reserva e antes da abertura, incluindo corrida com lançador atrasado.
- B03 — Queda após abertura e antes do vínculo, com recuperação da unidade e continuidade da vaga.
- B04 — Recibo órfão, antigo, de outra autorização ou árvore.
- B05 — Aber

[truncado em 20000 de 23171 caracteres]

## 26/12 16:19 · sessao 481b43ab8791 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: Ronald autorizar a fatia 2 com o escopo abaixo | onde: bin/codex_pergunta.sh:1218-1242

# ESMERIL-DA-FABRICA — Brief da fatia 2

**Recomendo supervisionar o Codex por fora, conservando o wrapper e o Stop.** O registro novo consegue colher o término da unidade. A ACORDA precisa acrescentar a identidade da tarefa, interpretar a evidência e consultar os aceites existentes antes de avançar. (`x_3_registro_em_prova.py:124-168`, `bin/acorda.py:81-105,215-245`)

A construção permanece condicionada a novo aval do Ronald. A relevância da porta vem das 57 tarefas do Codex entre as 131 colheitas da amostra aproximada de 26/12. (`x_1_aval.txt:6-7`)

## 1. O caminho

Proposta de ampliar as portas admitidas por `tentativa.py`, lançando o wrapper da árvore viva sob a mesma supervisão externa da volta. (`x_3_registro_em_prova.py:17,138-162`)

| Papel | Caminho pelo registro |
|---|---|
| Leitura | ACORDA → registro → wrapper `CODEX_PAPEL=leitura` → cópia por hash → resposta. `bin/codex_pergunta.sh:914-939,1157-1160` |
| Censo | Mesmo caminho, com `CODEX_PAPEL=censo` e prova de espera existente. `bin/hook_stop_fila1.py:863-922` |
| Verificador | Mesmo caminho, com `CODEX_PAPEL=verificador` e identidade do laudo. `bin/codex_pergunta.sh:1246-1259` |
| Sonda | Mesmo caminho, passando pela preparação e raspagem dos dados antes do Codex. `bin/codex_pergunta.sh:940-955` |
| Construtor | Registro → wrapper `--construtor <wt>` → juiz do censo → admissão → titular da vaga → executor. `bin/codex_pergunta.sh:703-770`, `bin/codex_admissao.py:224-306` |

### O que o supervisor precisa preservar

- **Vaga:** o construtor tem a vaga e a worktree presas por descritores. O titular transmite os descritores ao executor por `pass_fds`. A ACORDA não deve tomar outra vaga de construtor para lançar essa porta. (`bin/codex_admissao.py:224-271,295-306`, `bin/acorda.py:147-193`)
- **Cópia:** os quatro papéis leitores usam `git archive`, cópia protegida contra escrita e sandbox `read-only`. O construtor usa a worktree autenticada e revalidada. (`bin/codex_pergunta.sh:703-722,914-939,1097-1160`)
- **Conta do Codex:** o wrapper chama `codex` pelo PATH, sem seleção explícita de conta no argumento. A unidade deve conservar o usuário, a configuração e o ambiente necessários da chamada original. A equivalência efetiva das credenciais sob systemd [nao verificado]. (`bin/codex_pergunta.sh:1145-1159`, `x_3_registro_em_prova.py:152-162`)
- **Saídas:** permanecem sob `logs/` da árvore viva. O `.out` do registro é evidência adicional, vinculada ao `r.md`, `.id`, `.jsonl`, `.err` e RC da tarefa correspondente. (`bin/codex_pergunta.sh:227-261,1063-1072,1246-1259`, `x_3_registro_em_prova.py:138-162`)

| Papel | Teto atual do executor |
|---|---:|
| Leitura, censo e sonda | 1.179 s |
| Verificador | 657 s |
| Construtor | 1.929 s |

Fonte dos tetos: `bin/codex_pergunta.sh:151-165,1140-1158`.

O teto da unidade precisa considerar também a preparação da cópia, a raspagem, a espera por slot e o fechamento. Os papéis leitores têm espera potencialmente ilimitada pelo gate. O teto total adequado por papel [nao verificado]. (`bin/codex_pergunta.sh:1002-1060`)

**Quando a unidade é parada**, a vaga deve ficar presa até o último processo que conserva seu descritor terminar. O supervisor usa `ExitType=cgroup` e um pai que espera os descendentes. O ensaio dessa composição com o titular real do Codex ainda está [nao verificado]. (`bin/codex_admissao.py:295-306`, `x_3_registro_em_prova.py:124-135,153-162`)

## 2. O motivo

O contrato novo registra o RC bruto. Hoje seu leitor chama qualquer fechamento com 75 de `sem vez`. Isso é insuficiente para decidir o destino de uma tarefa do Codex. (`x_3_registro_em_prova.py:91-121`)

| Motivo existente | Papel | Conduta proposta |
|---|---|---|
| `SEM_VAGA` | Construtor | Reconsiderar quando houver vaga. |
| `META_OCUPADA` | Construtor | Reconsiderar pela admissão. |
| `PAUSADO` | Construtor | Aguardar retirada da pausa. |
| `ESPERA_SLOT` | Construtor | Reconsiderar quando houver slot. |
| `LIMITE` | Todos | Acordar a sessão com a evidência. |
| 75 sem motivo comprovado | Possível nos quatro papéis leitores | Acordar por divergência. |

Fontes: `bin/codex_pergunta.sh:522-535,745-770,1006-1030,1099-1101,1218-1242`.

O wrapper já emite outros motivos, entre eles `PRE_CHECK`, `PORTAO`, `MESMA_WT`, `REVALIDACAO`, `INVENTARIO`, `LEASE_PERDIDA`, `FALHA_TRILHA`, `FALHA_OPERACIONAL`, `TIMEOUT` e `SINAL`. (`bin/codex_pergunta.sh:522-535,761-771,1103-1119,1203-1242`)

Há três lacunas concretas:

- O marcador `CODEX_RESULTADO rc=... motivo=...` é próprio do construtor. Os leitores detectam `LIMITE`, mas podem devolver 75 sem motivo comprovado. (`bin/codex_pergunta.sh:522-535,873-889,1218-1242`)
- Existem recusas anteriores à instalação do trap que emite o marcador. (`bin/codex_pergunta.sh:118-191,606-607`)
- A linha `fim` da trilha pode publicar RC zero e uma falha posterior fazer o wrapper devolver RC 3. (`bin/codex_pergunta.sh:871-884`)

A ACORDA deve correlacionar o motivo emitido pela porta com o fechamento definitivo da tentativa. Evidência insuficiente ou contraditória gera divergência. A decisão sobre cota, troca de conta ou uso de Sonnet continua com a sessão pela conduta vigente. (`bin/codex_pergunta.sh:1218-1242`, `CLAUDE.md:337-340`, `app/docs/CORTES.md:878-881`)

## 3. O que o veredito diz

Hoje a ACORDA verifica RC zero e, em uma situação específica, consulta o juiz de mão dupla. Ainda precisa receber o veredito do Codex para decidir o avanço. (`bin/acorda.py:81-105`)

A regra escrita distingue `verde`, `achado`, `bloqueia N` e `vermelho`. Na verificação, portão ainda pendente deve aparecer em `proximo:`. (`.claude/skills/codex-e-agentes/SKILL.md:61-69`)

| Papel | Abre sozinho | Acorda a sessão e juiz responsável |
|---|---|---|
| Leitura | Verde, com resposta íntegra e próximo passo mecânico previamente autorizado. | Achado, vermelho, decisão de lei ou conferência que exige aplicação. `CLAUDE.md:208-217` | [nao verificado]
| Censo | Verde, satisfeitos os aceites previamente exigidos. | Censo que exige conferir amostra, completar dossiê ou responder lei. O juiz da entrada do construtor é `disjuntor.py --censo`. `bin/disjuntor.py:4850-4894`, `.claude/skills/fila-e-dossie/SKILL.md:32-35` |
| Verificador | Verde, com fila zero e próximo portão mecânico armado. | Achado, bloqueio, vermelho, laço ou pouso. A sessão julga os achados e o disjuntor registra a triagem. `.claude/skills/cura-e-selos/SKILL.md:38-57`, `bin/disjuntor.py:1678-1729` |
| Sonda | Verde, quando existe próximo passo mecânico autorizado e a evidência satisfaz o aceite previsto. | Achado de produção, decisão de impacto ou lei. A raspagem é julgada pelo wrapper. `bin/codex_pergunta.sh:940-955`, `CLAUDE.md:218-236,328-340` |
| Construtor | Verde, com inventário aceito, identidade íntegra e árvore do próximo passo comprovada. | Recusa, falha, bloqueio, árvore nova ainda sem aceite ou pouso. `bin/codex_pergunta.sh:1203-1259`, `.claude/skills/cura-e-selos/SKILL.md:38-57` |

Em conferência de aval, o juiz específico continua sendo `grava_confere`, que comprova autoria, identidade, hash, chamada e veredito. (`bin/disjuntor.py:3595-3741`)

A palavra `proximo:` é informação do laudo. O plano autorizado determina o que pode ser lançado. (`bin/acorda.py:44-105`, `.claude/skills/codex-e-agentes/SKILL.md:61-69`)

## 4. Precisa mexer no wrapper ou no Stop?

| Arquivo | Resposta recomendada | Motivo |
|---|---|---|
| `bin/codex_pergunta.sh` | **Não** | O supervisor externo consegue colher o RC verdadeiro. Os motivos inequívocos existentes permitem encaminhamento, e os ambíguos acordam a sessão. `x_3_registro_em_prova.py:124-168`, `bin/codex_pergunta.sh:1218-1242` |
| `bin/hook_stop_fila1.py` | **Não** | A prova atual reconhece o wrapper vivo pela raiz, UID, obra, papel e identidade do processo. A unidade deve manter essas condições. `bin/hook_stop_fila1.py:863-922,965-1020` |

Há duas condições para sustentar esse desenho:

1. **Autorização da chamada:** a execução pelo cron precisa consultar o juiz existente `codex_decide`, com a invocação efetivamente reconhecida e seus argumentos vinculados ao plano. O hook atual recebe comandos do PreToolUse, e sua aprovação não nasce automaticamente da unidade systemd. (`bin/disjuntor.py:2978-2986,3066-3105,4331-4374`)
2. **Sinal da espera:** o fechamento no JSONL sozinho não provoca a reconsulta imediata do juiz. Proponho um aviso próprio de decisão pendente em `logs/acorda/aviso.rc`, reconhecido pelo `rc_sem_colher`, preservando o formato da espera única. O encaixe depende de prova [nao verificado]. (`bin/disjuntor.py:4025-4038`, `bin/rc_sem_colher.py:159,242,345`)

Se for exigido motivo estruturado em toda saída dos cinco papéis, **sim**, será necessário alterar o wrapper. Se for exigida a substituição da prova `/proc` pela leitura do registro, **sim**, será necessário alterar o Stop. (`bin/codex_pergunta.sh:606-607,889,1235-1242`, `bin/hook_stop_fila1.py:867-922`)

A **CLÁUSULA PÉTREA** exige, em qualquer desses casos, Codex construtor, mão única, conferência final completa pelo opus e `APROVA-DIFF` antes do merge. O mesmo rito vale se for necessário alterar o disjuntor. (`CLAUDE.md:344-357`)

### A diferença para a fatia b antiga

A antiga fatia b previa gravação dos motivos dentro do wrapper e substituição da prova de censo no Stop. Tinha 34 casos vermelhos contratados. (`app/docs/CORTES.md:1396-1404`, `app/docs/RELATO.md:1302-1314`)

O redesenho passou a prever supervisão de fora e classificação posterior da causa. É esse desenho que recomendo seguir. (`app/docs/CORTES.md:1577`, `x_1_aval.txt:4`)

## 5. Arquivos, linhas e tamanho

Estimativa após a conclusão da fatia 1, desde que sua identidade e seu mecanismo de recuperação possam ser reaproveitados.

| Arquivo | Pontos candidatos | Linhas estimadas |
|---|---|---:|
| `bin/tentativa.py` | Ampliação das portas, ambiente e chamada externa. `x_3_registro_em_prova.py:17,138-162,183-192` | 30–60 |
| `bin/acorda.py` | Plano tipado, admissão por porta, vínculo e despacho. `:44-105,147-245` | 100–150 |
| `bin/rc_sem_colher.py` | Consumo por identidade, divergências e aviso. `:351-410,465-501,630-676` | 80–120 |
| `bin/colher_rc.py` e persistência da fatia 1 | Publicação e consumo idempotentes. `:66-168` | 40–70 |

**Total estimado de código: 250–400 linhas.** [nao verificado]

| Testes | Pontos reaproveitáveis | [nao verificado]
|---|---|
| `bin/tests/test_tentativa.sh` | Casos do anexo x_4, acrescentando a porta Codex e a lease real. |
| `bin/tests/test_acorda.sh` | `:123-270,417-519,723-811` |
| `bin/tests/test_rc_sem_colher.sh` | `:951-961,1060-1118` |
| `bin/tests/test_colher_rc.sh` | `:315-454,501-522` |

**Total estimado de testes: 300–500 linhas novas ou alteradas.** [nao verificado] [nao verificado]

## 6. Casos vermelhos

Cada caso abaixo é uma proposta de prova para a construção futura.

| Regra | O que montar → o que esperar |
|---|---|
| 1. Cinco papéis | Uma chamada por papel → identidade, ambiente e fechamento correspondentes. `bin/codex_pergunta.sh:144-165,1140-1160` |
| 2. Despacho único | Duas ACORDA concorrentes → uma tentativa por passo autorizado. `bin/acorda.py:215-245` |
| 3. Queda na confirmação | Matar despachante após abertura da tentativa e passar 180 s → recuperar a existente. `bin/rc_sem_colher.py:351-410` |
| 4. Admissão | Construtor com uma vaga disponível → uma única lease, tomada pelo wrapper. `bin/codex_admissao.py:224-306` |
| 5. Unidade parada | Parar a unidade com titular e executor vivos → fechamento sem verde e vaga livre após término dos detentores. `x_3_registro_em_prova.py:124-162` | [nao verificado]
| 6. Cliente morto | Matar somente o despachante → unidade continua identificada e sem duplicação. `x_3_registro_em_prova.py:99-121,153-162` |
| 7. Teto | Executor ou descendente excede o teto → término comprovado, avanço impedido. `x_3_registro_em_prova.py:155-162` |
| 8. Sem vaga × limite | Produzir os dois RC 75 → primeiro reconsidera a vaga, segundo acorda a sessão. `bin/codex_pergunta.sh:522-535,1218-1242` |
| 9. Motivo ausente | Leitor devolve 75 sem motivo → divergência. `bin/codex_pergunta.sh:1235-1242` |
| 10. Trilha enganosa | Publicar `fim` com RC zero e falhar a escrita posterior → preservar o RC 3 definitivo. `bin/codex_pergunta.sh:871-884` |
| 11. Resposta velha ou trocada | RC zero acompanhado de `.id` antigo, SHA diferente ou resposta de outro papel → impedir avanço. `bin/codex_pergunta.sh:1246-1259` |
| 12. Registro defeituoso | Fechamento duplicado, abertura órfã ou linha ilegível → impedir avanço e fornecer evidência. `x_3_registro_em_prova.py:44-75` |
| 13. RC zero, laudo vermelho | Construtor ou verificador com RC zero e `RESUMO: vermelho` → acordar. `.claude/skills/codex-e-agentes/SKILL.md:61-69` |
| 14. Achado ou bloqueio | Verificador devolve fila positiva ou bloqueio → triagem pela sessão. `.claude/skills/cura-e-selos/SKILL.md:38-57` |
| 15. Portão pendente | Verificador verde com inteira ainda pendente → exigir do plano o portão restante. `.claude/skills/codex-e-agentes/SKILL.md:66-67` |
| 16. Censo insuficiente | Censo verde com brief incompleto → juiz recusa construtor. `bin/disjuntor.py:4850-4894` |
| 17. Censo morto | Registro antigo de censo, PID morto ou papel diferente → Stop recusa prova de espera. `bin/hook_stop_fila1.py:863-922` |
| 18. Autorização | Armar chamada que viola anexo enxuto ou cujo comando não é reconhecido → impedir despacho. `bin/disjuntor.py:3066-3105` |
| 19. SHA do construtor | Construtor termina produzindo árvore diferente, sem aceite do novo SHA → acordar. `bin/acorda.py:44-78,233-245` |
| 20. Colheita interrompida | Cair entre consumo e publicação do próximo plano → recuperar sem consumir duas vezes. `bin/colher_rc.py:104-168` |
| 21. Obra encerrada | Encerrar a obra antes de terminar a tarefa → reconsiderar dependentes e impedir abertura indevida. `bin/rc_sem_colher.py:630-676` |
| 22. Pausa | Pausar antes do despacho ou após o lançamento → impedir novo despacho e conservar a evidência para a sessão. `bin/acorda.py:215-245` |
| 23. Fechamento sem `r.rc` | Parar a unidade antes da publicação do RC ordinário → juiz da espera reconhece a pendência. `bin/disjuntor.py:4025-4038` |
| 24. Fronteira da cópia | Tentar acessar registro, plano ou trilha da árvore viva a partir de ensaio → isolamento preservado. `x_1_aval.txt:11` |

**Caso de origem proposto:** um construtor Codex terminou com RC zero, `RESUMO: verde`, árvore aceita e volta já armada → a ACORDA abre a volta uma única vez, sem acordar a sessão. Caso real individual correspondente [nao verificado]. (`x_1_aval.txt:3,6-7`, `bin/acorda.py:81-105`)

## 7. Cabe em duas voltas?

**Sim, como estimativa**, com o desenho externo e encaminhamento conservador das situações ambíguas.

- **Volta 1:** cinco papéis, admissão, supervisão, identidade e recuperação.
- **Volta 2:** vereditos, consumo, integração com a espera e provas adversariais.

A estimativa depende do reaproveitamento da fatia 1 e da possibilidade de preservar os juízes atuais. [nao verificado]

Se forem exigidas cobertura estruturada de todos os motivos e migração da prova de censo, recomendo repartir esse trabalho em fatia pétrea própria, com novo teto autorizado, conforme o precedente da antiga fatia b. (`app/docs/CORTES.md:1398-1404`)

## 8. O que reaproveita e o que precisa nascer certo na fatia 1

| Reaproveita | Cuidado desde agora |
|---|---|
| Reserva lógica e identidade | A identidade precisa admitir portas diferentes. Hoje o registro gera a tentativa dentro de `lanca`. `x_3_registro_em_prova.py:138-148` |
| Recuperação após queda | Recuperar pelo vínculo inequívoco. Obra, passo e horário isoladamente podem identificar mais de uma tentativa. `x_3_registro_em_prova.py:138-148`, `bin/rc_sem_colher.py:351-410` |
| Despachante único e pausa | Admitir mecanismos de vaga próprios de cada porta. `bin/acorda.py:147-245` |
| Consumo único | Permitir que cada porta consulte seu aceite específico antes do consumo. `bin/acorda.py:81-105` |
| Publicação de planos | Preservar a recusa de sobrescrever plano utilizável. `bin/colher_rc.py:104-135` |
| Reconhecimento pela espera | Admitir conclusão cuja evidência não seja exclusivamente um `r.rc` de volta. `bin/rc_sem_colher.py:351-410` |

**O ponto mais importante é o SHA.** A volta comprova uma árvore existente. Um construtor pode produzir outra árvore. A fatia 1 deve permitir distinguir a árvore de entrada da árvore aceita para o dependente. Hoje o plano carrega um SHA único, e a troca automática de SHA existe no `--encadeia`, vedado pelo aval. (`bin/acorda.py:44-78,233-245`, `bin/codex_pergunta.sh:677-697,1260-1265`, `x_1_aval.txt:11`)

Se a fatia 1 fixar a admissão da volta, o RC zero e o caminho do recibo como mecanismos universais, a fatia 2 terá de refazer o despacho e parte do consumo. (`bin/acorda.py:81-105,147-212`, `bin/rc_sem_colher.py:351-410`)

## 9. Perguntas para o Ronald

**1. Na fatia 2, toda chamada do Codex deve passar pelo registro, inclusive as chamadas avulsas da sessão?**

- **(a)** Sim. Cobre os cinco papéis e exige adaptar também a forma de lançamento das chamadas avulsas.
- **(b)** Começar pelas chamadas armadas na ACORDA. Menor alcance e menor custo de entrada.

**Recomendo (a).** A diferença de custo e a proporção de chamadas avulsas nas 57 colheitas [nao verificado].

Lei lida: `app/docs/CORTES.md:878-881` e `x_1_aval.txt:7-9`. O aval determina explicitamente a cobertura de todas as voltas pelo registro, mas deixa a contratação da porta Codex para esta leitura.

**2. É suficiente a fatia 2 acordar a sessão quando o motivo da saída for ambíguo, ou ela já deve completar a emissão dos motivos nos cinco papéis?**

- **(a)** Acordar por divergência. Permite manter o teto estimado de duas voltas.
- **(b)** Completar os motivos dentro do wrapper. Acrescenta construção pétrea, selos e revisão final própria.

**Recomendo (a).** O custo adicional de (b) [nao verificado].

Lei lida: `app/docs/CORTES.md:1396-1404,1577` e `x_1_aval.txt:4,7`. O corte antigo previa a gravação interna dos motivos. O redesenho admite classificação posterior, e o aval atual reserva a construção da fatia 2 para nova decisão.

---

**Fecho:** leitura concluída. Nenhum arquivo criado, editado ou apagado. Nenhuma suite, selo ou sonda executada. Efetividade em produção, tetos finais da unidade e cumprimento do orçamento de duas voltas [nao verificado]. [nao verificado]

## 26/12 16:19 · sessao 0733df14d9e5 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · sonda · origem=Code

RESUMO: achado | bloqueia 1 | proximo: ABRE construtor com teto de 2 voltas | onde: app/chamados/views_arquivar.py:208

## 1. ENTRADA-DE-OBRA

**(1) JA FAZ OU E PRODUCAO?** Defeito de sistema. A lista exclui os seis módulos internos, mas a gaveta calcula o complemento dessa lista sobre todos os chamados do colaborador. O detalhe local confere somente a titularidade. (`app/chamados/services/janela_colab.py:30`, `app/chamados/views_arquivar.py:207`, `app/chamados/views.py:396`)

**(2) QUANTO AFETA?** Segundo a sonda fornecida de 26/12, Juliani:

| Módulo | Chamados internos | Pessoas |
|---|---:|---:|
| sem_previsao_escala | 451 | 226 |
| ancora_limbo | 210 | 81 |
| sem_batidas_mes | 174 | 162 |
| regua_suspeita | 145 | 109 |
| desligamento_revisao | 21 | 17 |
| regua_degenerada | 3 | 3 |

Fonte: sonda anexa ao pedido, identificada por `bc64f5de61726730`. Execução independentemente confirmada [nao verificado].

- **410 pessoas com login** alcançam chamados internos na primeira página. São 514 pessoas com internos no universo completo. A divisão das 410 por módulo e quantas das 17 de desligamento aparecem na primeira página estão [nao verificado].
- Os 1.004 chamados sem ticket são alcançáveis pelo detalhe local. A sonda informa 107 vivos, 89 mensagens do DP carimbadas como lidas por 56 pessoas e 68 mensagens escritas por 44 pessoas. A porta responsável por cada carimbo [nao verificado]. (`app/chamados/views.py:396`, `app/api/views.py:1031`)
- A regra dos dez colaboradores trata da entrada de obra por impacto, dias e minutos por competência. Ela não autoriza mostrar informação interna. O texto diz que vale para toda abertura, sem exceção expressa para privacidade. Esta obra já supera o limiar. (`CLAUDE.md:264`)

**(3) CABE EM SAIDA QUE JA EXISTE?** Não. Cadastro, aviso ou lista ao DP deixam abertas as portas de acesso pelo colaborador. A correção cabe no juiz existente. (`CLAUDE.md:270`, `app/chamados/services/janela_colab.py:49`)

**(4) DEPENDE DE JUIZ EM OBRA?**

| Obra | Interseção |
|---|---|
| CENTRAL-DE-ACAO-GAVETA | Sim, `services/fio.py::processar_post_fio`, inclusive ordem de encerramento e aviso. (`app/docs/CORTES.md:2042`, `app/docs/CORTES.md:2047`) |
| CENTRAL-DE-ACAO-LISTA | Seu contrato altera a apresentação e leitura da Resolver administrativa. Dependência do juiz de visibilidade do colaborador [nao verificado]. (`app/docs/CORTES.md:2118`, `app/docs/CORTES.md:2133`) |

**ABRE.** A autoridade a corrigir é a visibilidade do colaborador. A construção deve ser encaixada depois da GAVETA no trecho compartilhado de `processar_post_fio`. O diff efetivo das outras cópias está [nao verificado]. (`CLAUDE.md:273`, `app/docs/BACKLOG.md:3049`)

**(5) APETITE.** Proposta de uma fatia, com teto de duas voltas após a primeira leitura do verificador. (`CLAUDE.md:277`)

## 2. A CLASSE

### Portas de leitura

| Rota | Função | Exclui internos? |
|---|---|---|
| `/chamados/meu-atendimento/` | `meu_atendimento` | Sim, via juiz da janela. `app/chamados/views.py:687` |
| `/chamados/meus-arquivados/` | `meus_arquivados` | **Não.** Inclui-os pelo complemento. `app/chamados/views_arquivar.py:207` |
| `/chamados/local/<id>/` | `detalhe_chamado_local` | **Não.** Confere dono e ausência de ticket. `app/chamados/views.py:396` |
| `/chamados/<ticket>/` | `detalhe_chamado` | **Não.** Confere dono do ticket; também redireciona para o detalhe local. `app/chamados/views.py:247` |
| `/chamados/partial/lista/` | `partial_lista_chamados` | **Não.** Busca tickets do titular. `app/chamados/views.py:359` |
| `/api/chamados/v2/` GET | `api_chamados_v2` | Sim, na seleção dos chamados devolvidos. `app/api/views.py:1006` |
| `/api/chamados/` | `api_chamados` | Desativada, HTTP 410. `app/api/views.py:875` |
| `/api/me/` | `api_me`, ambos os kernels | **Não**, no contador de chamados não lidos. `app/api/views.py:323`, `app/api/views_core.py:309`, `app/chamados/services/pergunta_no_app.py:145` |
| `/chamados/meu-atendimento/`, contadores das abas | `meu_atendimento` | Sim, conta os cartões da lista já filtrada. `app/chamados/views.py:687`, `app/chamados/views.py:698` |
| `/`, contador global de contexto | `_badge_colab` | **Não.** Usa a fila administrativa por colaborador. Exibição efetiva desse badge [nao verificado]. `app/core/context_processors.py:185` |
| `/`, painel principal PWA | `dashboard` | Mostra número de perguntas pendentes e atalhos. `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:74` |
| `/api/me/`, painel Android 35 | `tela_do_app` | Ícone Chamados sem número; Avisos conta perguntas. `app/api/painel_do_app.py:49` |
| `/relatorios/espelho/followup/<id>/baixar/` | `baixar_espelho_followup` | **Não.** Permite ao titular baixar anexo diretamente. `app/relatorios/views.py:1077` |

### Portas de gravação

| Rota | Função | Exclui internos? |
|---|---|---|
| `/chamados/local/<id>/` POST | `detalhe_chamado_local` → `acao_resposta_livre` | **Não.** Pode gravar mensagem do colaborador. `app/chamados/views.py:584`, `app/chamados/services/acoes_chamado.py:304` |
| `/chamados/<ticket>/followup/` | `adicionar_followup` | **Não.** Confere titularidade e grava followup no GLPI. `app/chamados/views.py:307` |
| `/chamados/local/<id>/responder/` | `responder_chamado_colaborador` | **Não.** Confere dono e entra na porta de resposta, inclusive tardia. `app/chamados/views.py:1163` |
| `/api/chamados/v2/` POST | `api_chamados_v2` | **Não.** Busca por PK e colaborador antes de gravar. `app/api/views.py:980` |
| `/chamados/local/<id>/lido/` | `marcar_lido_colaborador` | **Não.** Apenas titularidade. `app/chamados/views.py:1250` |
| `/chamados/marcar-lidos/` | `marcar_lidos_colaborador` | **Não.** Titularidade e IDs fornecidos. `app/chamados/views.py:1267` |
| `/api/chamados/v2/` GET, efeito de escrita | `api_chamados_v2` | **Não.** Carimba todas as mensagens do DP do colaborador, inclusive as de chamados que a própria resposta excluiu. `app/api/views.py:1031` |
| `/chamados/disputa/<id>/solicitar-correcao/` e equivalente `/api/disputa/` | `solicitar_correcao_disputa`, `api_solicitar_correcao_disputa` | Filtro de titularidade e disponibilidade de correção, sem exclusão explícita de internos na seleção dos cartões. `app/chamados/models.py:2708` |

### Push e portas administrativas [nao verificado]

| Rota ou origem | Função | Exclui internos? |
|---|---|---|
| POST do detalhe local pelo DP | `acao_resposta_livre` | **Não.** Envia título e até 80 caracteres da mensagem por Web Push e FCM. `app/chamados/services/acoes_chamado.py:311` |
| POST do fio administrativo | `processar_post_fio` | **Não.** Envia trecho da resposta do DP pelos dois canais. `app/chamados/services/fio.py:1095` |
| `/chamados/cobrar/<id>/` | `cobrar_chamado` | **Não explicitamente.** Aplica guardas de área, folha e frequência. `app/chamados/views_cobrar.py:24` |
| `/chamados/cobrar/massa/` | `cobrar_massa` | **Não explicitamente.** Cabe filtrar o universo da cobrança antes da prévia e do envio. `app/chamados/views_cobrar.py:100` |
| `/chamados/local/<id>/painel/` | `painel_chamado_turno` | Porta reservada ao gestor. `app/chamados/views.py:380` |
| `/chamados/` e `/chamados/painel/` | `painel_gestao` | Universo administrativo. `app/chamados/views.py:824` |
| `/colaboradores/<id>/painel/` | `painel_colaborador` | Exige permissão `ver_cadastro`. Lê chamados e mensagens. `app/colaboradores/views.py:1144` |

Os transportes Web Push e FCM recebem colaborador, título e corpo, sem receber o chamado. A guarda deve ocorrer enquanto o produtor ainda possui a referência ao chamado. (`app/chamados/push_utils.py:114`, `app/chamados/fcm_utils.py:101`)

### Exceção expressamente autorizada

`/chamados/avisos/`, `/api/disputa/perguntas/` e as respectivas portas de resposta podem apresentar e receber **a pergunta** vinculada a chamado interno. O chamado em si permanece reservado. A API de perguntas também fornece identificadores do destino, reforçando a necessidade de proteger o acesso direto pelo ID. (`app/chamados/views.py:636`, `app/api/views.py:2497`, `app/api/views.py:2559`, `app/docs/CORTES.md:1882`)

## 3. HÁ LEI OU CORTE?

**Há corte mandando ocultar o chamado interno.**

- Regra de 10/08: a ação de cadastro é do admin. (`app/chamados/services/janela_colab.py:18`)
- Regra de 19/08: o cadastro é o acusado, o chamado nunca deve ir ao fio do colaborador. (`app/chamados/services/janela_colab.py:31`)
- Corte `AVISOS-ENTRA-JUSTIFICAR-SAI-V2-2512-0245`: exige que a pergunta possa ser respondida mesmo vinculada a chamado interno, **“sem mostrar nada do chamado interno”**. (`app/docs/CORTES.md:1882`, `app/docs/LEIS.md:743`)
- O BACKLOG registra a obra de mensagens não lidas fora da tela como separada e ainda sem construção. (`app/docs/BACKLOG.md:3040`)
- O teste existente verifica a exclusão da lista principal, deixando a gaveta e as demais portas sem essa prova. (`app/chamados/tests/test_chamado_interno_colab.py:38`)

Em `LEIS.md`, `CORTES.md`, `BACKLOG.md` e `JUIZES.md`, autorização para exibir chamados internos especificamente na gaveta [nao verificado].

**DECIDIDO PELA LEI AVISOS-ENTRA-JUSTIFICAR-SAI-V2-2512-0245: ocultar o chamado interno, preservar a pergunta | contestavel.** (`app/docs/CORTES.md:1882`)

## 4. O QUE A PESSOA VÊ HOJE

A gaveta mostra `titulo`, ou `assunto` quando vazio, limitado a 52 caracteres. O detalhe mostra assunto, descrição e conteúdo dos followups. (`app/templates/chamados/partials/_meus_arquivados.html:32`, `app/templates/chamados/detalhe_local.html:38`, `app/templates/chamados/detalhe_local.html:78`, `app/templates/chamados/detalhe_local.html:116`)

| Módulo | Título e conteúdo identificáveis pelo código |
|---|---|
| `sem_previsao_escala` | **LIMBO-FOLGAS**, template sem folga definida. Descrição indica defeito de cadastro, sugestão de folga e ação administrativa. Há também **Grade nao materializada: cobranca de ponto suspensa** e **Nunca bateu ponto — adesao pendente**, que informa posto, telefone, marcos faltantes e providências do supervisor/RH. `app/ponto/management/commands/detectar_ausencias.py:196`, `app/ponto/management/commands/detectar_ausencias.py:521`, `app/chamados/services/limbo_folgas.py:41`, `app/chamados/services/adesao.py:14`, `app/chamados/services/adesao.py:78` |
| `ancora_limbo` | **Sem ancora desde DD/MM/AAAA**. Detalhe informa início da escala, ausência de fase declarada, impossibilidade de calcular calendário e instruções ao RH. `app/ponto/management/commands/detectar_ausencias.py:276` |
| `regua_degenerada` | **REGUA DEGENERADA: template X nao serve de regua**. Informa horários degenerados, suspensão de cobranças e instruções para corrigir o template. `app/escala/regua_defesa.py:56` |
| `regua_suspeita` | Rótulo administrativo **Cadastro: escala nao descreve o real**. Emissor antigo aposentado. Título e descrição exatos dos registros históricos [nao verificado]. `app/chamados/services/desenlace.py:24`, `app/escala/regua_defesa.py:545` |
| `sem_batidas_mes` | Emissor aposentado em 02/07. Título e descrição exatos dos registros históricos [nao verificado]. `app/ponto/services/fechamento.py:1386` |
| `desligamento_revisao` | O código histórico preservado contém **Desligamento \<nome> \<data>**. A descrição registrava data, responsável pela execução, motivo informado, encerramento de chamados/disputas e pedido de resposta oficial para auditoria. `app/chamados/tests/e4b_c12_base.json:14` |

**Desligamento revela informação administrativa sensível.** O emissor histórico gravava explicitamente decisão, motivo e autoria do desligamento. A implementação atual do desligamento registra essas informações no histórico administrativo. A sonda não contém os textos efetivamente gravados nos 21 chamados, portanto seu conteúdo individual está [nao verificado]. (`app/chamados/tests/e4b_c12_base.json:14`, `app/colaboradores/services/desligamento.py:258`)

## 5. A CURA NA ORIGEM

1. Extrair em `janela_colab.py` o universo-base dos chamados acessíveis ao titular, usando exclusivamente `MODULOS_INTERNOS`. (`app/chamados/services/janela_colab.py:30`)
2. Fazer `chamados_visiveis_colab` derivar desse universo a lista de trabalho. (`app/chamados/services/janela_colab.py:49`)
3. Calcular a gaveta pelo universo-base menos a lista, antes da contagem, datas e limite de 50. (`app/chamados/views_arquivar.py:207`)
4. Usar o mesmo universo para detalhe local, GLPI, anexos, respostas e correção por cartão. (`app/chamados/views.py:247`, `app/relatorios/views.py:1085`, `app/chamados/models.py:2708`)
5. Usá-lo nos contadores e carimbos de leitura, inclusive no GET nativo. (`app/chamados/services/pergunta_no_app.py:145`, `app/api/views.py:1031`)
6. Consultá-lo antes de emitir push de mensagem ou cobrança de chamado ao titular. (`app/chamados/services/fio.py:1095`, `app/chamados/views_cobrar.py:52`)
7. Preservar perguntas e respostas de Avisos pelo juiz próprio. (`app/docs/CORTES.md:1882`)
8. Preservar universo, histórico e poderes administrativos. O fio administrativo continua vendo tudo. (`app/chamados/services/fio.py:574`)
9. RED pelas rotas reais, para os seis módulos, com controles positivos de chamado comum arquivado, antigo e atual. (`CLAUDE.md:22`)
10. Padrão `juiz unico`, zero juízes novos. (`app/docs/GLOSSARIO.md:12`, `CLAUDE.md:66`)

## 6. PEDIDO DO CONSTRUTOR

**PAPEL:** construtor  
**OBRA:** CHAMADO-INTERNO-NA-GAVETA-DO-COLAB  
**APETITE:** uma fatia, duas voltas após a primeira leitura do verificador. (`CLAUDE.md:277`)

**CASO-DE-ORIGEM:** col43, chamado 4389, `desligamento_revisao`, medido na sonda de 26/12/2026, data de abertura e competência [nao verificado]. Ao autenticar como titular, o chamado fica inacessível pela gaveta, URL direta, API, anexos e portas de mensagem. O DP mantém acesso. (`app/chamados/services/janela_colab.py:36`, `app/docs/CORTES.md:1882`)

**ARQUIVOS**

- `app/chamados/services/janela_colab.py:49`
- `app/chamados/views_arquivar.py:197`
- `app/chamados/views.py:247`
- `app/chamados/services/fio.py:1095`
- `app/chamados/services/acoes_chamado.py:295`
- `app/chamados/services/pergunta_no_app.py:131`
- `app/chamados/views_cobrar.py:24`
- `app/chamados/models.py:2708`
- `app/api/views.py:962`
- `app/core/context_processors.py:185`
- `app/relatorios/views.py:1077`
- `app/chamados/tests/test_chamado_interno_colab.py:38`

**Decisões**

- Uma autoridade de acesso do titular, derivada da lista já existente em `MODULOS_INTERNOS`. (`app/chamados/services/janela_colab.py:30`)
- Resposta livre e marcação de lido exigem acesso ao chamado. Pergunta de Avisos conserva seu regime próprio. (`app/docs/CORTES.md:1882`)
- Preservar escrita administrativa e suprimir a divulgação do chamado interno ao colaborador. Encaixar o código compartilhado após a CENTRAL-DE-ACAO-GAVETA. (`app/docs/CORTES.md:2042`, `app/docs/CORTES.md:2047`)

**RED**

| Teste pela porta real | Resultado exigido | [nao verificado]
|---|---|
| Gaveta com os seis módulos e chamados públicos antigos | Nenhum interno no HTML, total ou paginação. `app/chamados/views_arquivar.py:217` |
| URLs diretas local, GLPI e anexo | Acesso recusado ao titular de interno e a outro colaborador. `app/chamados/views.py:396`, `app/relatorios/views.py:1077` |
| GET nativo e `/api/me/` | Nenhum chamado interno serializado, contado ou marcado como lido. `app/api/views.py:1006`, `app/api/views.py:1031` |
| Responder por HTML ou API | Recusa antes da gravação, sem nota, reabertura ou push. `app/chamados/views.py:1163`, `app/api/views.py:980` |
| Marcar lido unitário e lote misto | Cada interno conserva seu carimbo anterior. `app/chamados/views.py:1252`, `app/chamados/views.py:1267` |
| DP envia mensagem ou cobrança | Interno permanece no histórico administrativo sem push ao colaborador. Chamado público conserva o envio. `app/chamados/services/acoes_chamado.py:311`, `app/chamados/views_cobrar.py:52` |
| Avisos com pergunta viva vinculada a interno | Pergunta disponível e respondível, sem exposição do chamado. `app/docs/CORTES.md:1882` |
| Controle administrativo | DP continua vendo e operando os seis módulos. `app/chamados/services/fio.py:574` |

Mutantes obrigatórios: retirar a exclusão da autoridade, usar o queryset cru na gaveta, retirar a guarda do detalhe, do POST e do push, e restaurar o carimbo global da API. Cada mutante deve morrer pelo RED correspondente. (`CLAUDE.md:22`) [nao verificado]

**leitores:** lista principal, gaveta, detalhe local, GLPI, anexo, API, contadores, seleção de cartões corrigíveis e produtores de aviso. (`app/chamados/services/janela_colab.py:12`, censo da seção 2)

**escritores:** `nota.anexar_ocorrencia`, `nota.marcar_lidas`, portas existentes de resposta, correção e GLPI. Reutilizar os escritores existentes. (`app/chamados/services/nota.py:75`, `app/chamados/services/nota.py:126`, `app/chamados/models.py:2731`, `app/chamados/views.py:337`)

**Perguntas de lei:** nenhuma para a ocultação do chamado interno. O corte de 25/12 já responde. (`app/docs/CORTES.md:1882`)

**PROIBIDO:** segunda lista de módulos, juiz novo, apagar chamados, reescrever mensagens históricas, alterar cálculo, impedir resposta legítima a Avisos ou modificar a Resolver fora da proteção do destinatário. (`CLAUDE.md:10`, `CLAUDE.md:75`, `app/docs/CORTES.md:1882`)

**ENTREGA:** RED antecedente, cura em cópia, mutantes mortos, suite inteira verde, verificador e opus final. Caso de origem conferido pela porta real antes do pouso. (`CLAUDE.md:22`, `CLAUDE.md:46`, `app/docs/LEIS.md:149`)

**LEI-AKITA:** origem=janela_colab.py:30, testemunha=universo acessível ao titular, RED=portas reais, quem-mais-le=censo da seção 2, juizes novos=0, padrao=juiz unico. (`CLAUDE.md:63`)

## 26/12 16:17 · sessao 7b0e143ccc37 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 2 | proximo: acertar a EXECUCAO do item (2) e reconferir | onde: CLAUDE.md:31

## DIVERGENCIA

**D02 — Item (2), histórico.** O x_5 exclui genericamente “erro” das respostas do catálogo. O aval manda retirar a pergunta sempre que a resposta vier marcada como do catálogo. `x_5_como_se_cumpre_o_item_8.txt:13`, `x_1_aval.txt:6`.

O código distingue `catalogo_erro_transitorio` e `catalogo_pedido_ilegivel` dos erros gerais. Ambos são respostas identificadas do catálogo, inclusive nos testes existentes. `app/core/views_ia.py:1069-1082`, `app/core/tests/test_ia_catalogo_chat.py:648-663`.

A exclusão genérica amplia o aceite do Ronald, contrariando **“ESCOPO DO AVAL E' LITERAL”**. `CLAUDE.md:31`.

A correção é restringir a exceção aos erros gerais do chat e às interrupções anteriores à resposta do catálogo. `x_1_aval.txt:6`.

## OBSERVACAO

1. **D01 resolvida.** O x_5 restabelece os bloqueios do PRINCÍPIO e a L-111, preserva as aceitações expressas e o teto. A decisão pela lei escrita tem autorização em `CLAUDE.md:200-207,238-241`. A madrugada real continua expressamente dispensada como portão. `x_1_aval.txt:12`, `app/docs/LEIS.md:139`.

2. **Itens (1) e (5).** A precedência da ação explícita está correta. A presença isolada de um verbo não basta para caracterizar uma ação. “Quero [nome completo oferecido]” continua sendo escolha quando nenhum assunto foi pedido. `app/core/intake.py:167-172,224-243`, `x_1_aval.txt:5`. As demais decisões de execução do x_5 são compatíveis com as curas conferidas em x_6.

## NAO VERIFICADO

Implementação futura do x_5, novos REDs e recibo da reconferência pelo wrapper. [nao verificado]

## 26/12 16:17 · sessao 0cacf0524e3e · - · - · origem=Ronald (tmux)

A porta do Codex pode preservar o Stop e o disjuntor mediante supervisão externa e manutenção das provas atuais.

- **Espera e censo:** o Stop reconhece o wrapper vivo pela raiz, UID, obra, papel `leitura|censo` e identidade do processo. A unidade transitória deve preservar essas condições. Depois do término, o juiz da espera precisa reconhecer o consumo registrado. `bin/hook_stop_fila1.py:863-922,965-1020`.
- **Sinal de conclusão:** sem publicação de `*.rc`, o fechamento no JSONL não desperta imediatamente a espera atual. Ela consulta o juiz inicialmente, após alterações de `*.rc` ou retorna à sessão pelo teto de 300 segundos. `bin/disjuntor.py:4025-4038`.
- **Anexo enxuto:** a ACORDA pode reutilizar `codex_decide(cmd, agora, transcript_path=None)` antes do lançamento. A função verifica a invocação textual sem estado próprio. É necessário comprovar que reconheceu efetivamente a chamada, pois nenhuma invocação reconhecida também resulta em `None`. A identidade e o consumo único ficam na ACORDA. `bin/disjuntor.py:2978-2986,3066-3105`.
- **Construtor:** o juiz de censo permanece `disjuntor.py --censo`, executado pelo wrapper antes da vaga. Aprovação do brief e lançamento efetivo são fatos distintos. `bin/disjuntor.py:4850-4894,4631-4644`.
- **Verificador:** a sessão confirma achados e registra triagem pelo escritor existente. `--grava-confere` julga a primeira linha e verifica autoria, identidade, hash e chamada quando se trata de conferência de aval. `bin/disjuntor.py:1678-1729,3595-3683,3686-3741`; `.claude/skills/cura-e-selos/SKILL.md:38-57`.
- **Veredito:** verde permite o passo mecânico previamente autorizado, satisfeitos seus aceites. Achado, bloqueia, vermelho e decisões de lei, `!` ou pouso exigem a sessão. Portão pendente não equivale a vermelho. `.claude/skills/codex-e-agentes/SKILL.md:61-71`.
- **Cota:** não existe freio geral automático por percentual. As condutas de limite e troca de conta têm cortes temporários, portanto devem permanecer sob decisão da sessão. `bin/disjuntor.py:160-162,2815-2834,2925-2932`; `app/docs/CORTES.md:1661-1668,1710-1718,2061-2064`.

Nenhum teste, selo ou sonda executado. Efetividade do desenho em produção [nao verificado]. [nao verificado]

## 26/12 16:17 · sessao ae4f1ccae7b2 · - · - · origem=Ronald (tmux)

**A fatia 2 precisa separar admissão, resultado da execução e aceite do próximo passo.** Hoje a ACORDA reserva vaga para todo lançador e descarta o RC recebido do titular. Para Codex, a proposta é o registro supervisionar diretamente o wrapper, cuja admissão permanece própria. (`bin/acorda.py:147-212,215-245`; `x_3_registro_em_prova.py:153-162`)

### Pontos de construção

- Aproveitar trava, pausa e geração da ACORDA. Identificar cada tentativa antes do lançamento, eliminando a possibilidade de repetir apenas pelo vencimento dos 180 segundos. (`bin/acorda.py:215-245`; `bin/rc_sem_colher.py:351-410`)
- Separar SHA de entrada e SHA de saída. O plano atual tem um SHA único. A troca automática após o commit existe na porta `--encadeia`, vedada pelo aval. O construtor precisa de aceite do SHA produzido antes que um dependente seja autorizado. (`bin/acorda.py:44-78,233-245`; `bin/codex_pergunta.sh:677-697,1260-1265`; `x_1_aval.txt`)
- Estender o juiz da espera para consumir resultados associados à identidade da tentativa e ao veredito autorizado. Hoje o consumo aceita exclusivamente RC zero, inclusive por promessa de lançamento. (`bin/rc_sem_colher.py:386-410`)
- Preservar publicação atômica, recusa de substituir plano utilizável e idempotência da colheita. (`bin/colher_rc.py:66-84,104-168`)
- Proposta de aviso de tentativa encerrada sem `r.rc` em `logs/acorda/aviso.rc`. O arquivo sinalizaria mudança ao laço existente, e o juiz consultaria a pendência durável. Essa pasta fica fora do universo de obras. (`bin/disjuntor.py:4035-4037`; `bin/rc_sem_colher.py:159,242,345`). A solução depende de prova [nao verificado].

### Provas reaproveitáveis

- Queda durante GO e concorrência. `bin/tests/test_acorda.sh:123-270`.
- Pausa e transporte do SHA. `bin/tests/test_acorda.sh:417-519`.
- Cadeias, verificador e recibo alheio. `bin/tests/test_acorda.sh:723-811`.
- Reserva antiga, recibo tardio e colheita interrompida. `bin/tests/test_colher_rc.sh:315-454,501-522`.
- Espera com consumo, falha e pendência vencida. `bin/tests/test_rc_sem_colher.sh:951-961,1060-1118`.

Estimativa após a fatia 1, com identidade e ponte de espera generalizadas desde o início, de 250–400 linhas de código e 300–500 de testes [nao verificado]. [nao verificado]

Nenhum arquivo alterado e nenhuma prova executada.

## 26/12 16:16 · sessao 4b03c3cdd1ad · - · - · origem=Ronald (tmux)

**Supervisão externa viável**, com chamada ao wrapper da árvore viva. Para distinguir uniformemente todos os motivos de saída, será necessária alteração do wrapper caso não se aceite devolver os casos ambíguos à sessão. (`bin/codex_pergunta.sh:111-148,522-535,873-889,1218-1242`)

- Os quatro papéis leitores usam a cópia por hash, criada com `git archive`, protegida contra escrita e executada em sandbox `read-only`. O construtor usa worktree autenticada, inventariada e revalidada, com sandbox `workspace-write`. (`bin/codex_pergunta.sh:703-722,794-799,914-939,1097-1160`)
- O construtor conserva a lease da vaga e da worktree por descritores herdados pelo executor. Todos os papéis usam os slots do Codex. A parada da unidade deve alcançar todos os descendentes e a vaga somente fica livre quando fechar a última descrição. Prova na VM dessa composição [nao verificado]. (`bin/codex_admissao.py:224-271,295-306`; `bin/codex_pergunta.sh:1000-1060`; `x_3_registro_em_prova.py:155-162`)
- Os tetos do CLI são 1.929 s para construtor, 657 s para verificador e 1.179 s para leitura, censo e sonda. Esperas anteriores têm orçamento separado. O teto total da unidade requer definição própria. (`bin/codex_pergunta.sh:151-165,1002-1060,1140-1158`)
- A invocação usa `codex` no PATH, sem selecionar explicitamente conta ou credencial. A identidade efetiva da conta no systemd [nao verificado]. (`bin/codex_pergunta.sh:1145-1159`)
- O registro deve vincular sua identidade à resposta, ao hash, ao papel e à identidade da chamada do wrapper. A resposta promovida possui `.id` com obra, papel, hash, PID, fim e SHA do conteúdo. Apenas o construtor publica `.rc`. (`bin/codex_pergunta.sh:865-880,1163-1177,1246-1259`)
- `75 SEM_VAGA`, `META_OCUPADA`, `PAUSADO` e `ESPERA_SLOT` preservam a vez do construtor. `75 LIMITE` encaminha ao caminho anterior, sem repetição. Todos os papéis detectam limite, mas somente o construtor emite o motivo estruturado e normaliza o 75 bruto sem evidência para 1. Os leitores podem retornar 75 sem motivo comprovado. (`bin/codex_pergunta.sh:522-535,873-889,1218-1242`)
- Recusas iniciais precedem o trap que emite `CODEX_RESULTADO`. O fechamento do supervisor precisa prevalecer sobre a trilha anterior, pois a escrita do `.rc` pode alterar o retorno após a publicação da linha `fim` no log. (`bin/codex_pergunta.sh:118-191,606-607,871-884`)
- O wrapper garante a proveniência da resposta, mas não interpreta `RESUMO`. O `--encadeia` pode armar o passo com RC zero independentemente do veredito textual e deve ficar fora desta construção. (`bin/codex_pergunta.sh:1246-1269`)

Nenhuma prova foi executada e nenhum arquivo foi alterado.

## 26/12 16:15 · sessao 3b946eeb1fac · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: despachar o construtor app/ e a lista da sessao | onde: app/core/views_ia.py:950

# A. PEDIDO DO CONSTRUTOR

PAPEL: construir  
OBRA: HAIKU-OPERADOR-PERGUNTA, etapa 1, fatia 1 de 2, volta 3 de 3, a ULTIMA.  
APETITE: 1 passada, curta.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).  
LEIA: x_1_aval.txt, x_4_intake_da_base.py e x_5_tela_e_intake_desde_a_base.patch.

ARQUIVOS: app/core/views_ia.py, app/core/ia_catalogo.py, app/core/intake.py, app/templates/core/_copiloto.html, app/core/tests/test_ia_catalogo_chat.py, app/core/tests/test_ia_catalogo_arquivo.py, app/core/tests/test_smoke_clique_ia_perguntar.py

CASO-DE-ORIGEM: o admin recebe dois candidatos, um deles sai do universo que pode ver, e ele responde com o nome completo dessa pessoa. O catálogo recusa a escolha e encerra o turno sem chamar o serviço geral. Hoje esse percurso pode chegar à chamada de `/api/perguntar/`. `app/core/views_ia.py:928-979,1019-1054`.

decisoes:

- **X-1. (1) B01 — Limite do desempate.** A sessão `pendencia_ia_catalogo_v2` guarda `pedido`, `escolhas`, `indice`, `refs` e, quando necessário, `refs_pessoas`. Faltam os nomes dos candidatos efetivamente oferecidos. Guarde, na mesma pendência do servidor, o nome cadastral associado a cada referência oferecida, na ordem em que apareceu. A sessão é mantida no banco. Não acrescente esses nomes ao histórico persistente do navegador, ao pedido do modelo ou à auditoria. `app/core/views_ia.py:905,928-935`; `app/core/ia_catalogo.py:1100-1115`; `app/config/settings/base.py:143`.

  A classificação da resposta à escolha deve acontecer antes da busca. Use estas regras:

  | Resposta com escolha aberta | Comportamento exigido |
  |---|---|
  | Número correspondente a candidato ainda visível | Resolve o candidato oferecido naquela posição. |
  | Número fora da lista, inclusive zero | Recusa no catálogo. |
  | CPF cru ou formatado | Busca exclusivamente entre as referências oferecidas ainda visíveis. Se não encontrar, recusa. |
  | Nome de candidato oferecido, completo ou parcial, sem outro assunto | Resolve exclusivamente entre os candidatos oferecidos, revalidando a visibilidade. |
  | Nome oferecido acompanhado de expressão de escolha, como «É a Maria Souza, por favor» | Mesmo comportamento da escolha nominal. |
  | Nome oferecido acompanhado de assunto novo, como «Como está a fila da Maria Souza?» | Encerra a pendência e segue o percurso anterior da pergunta nova. |
  | Nome de pessoa que nunca foi oferecida, sem CPF | Pergunta nova, conforme o aval. |

  A comparação nominal usa as palavras do nome, sem caixa, acento ou conectivos, preservando o desempate parcial existente. Identifique o nome pelas palavras dos candidatos guardados e examine o restante da frase para distinguir uma expressão de escolha de um pedido sobre outro assunto. A comparação deve funcionar mesmo que o candidato tenha desaparecido da visibilidade atual. Nome de duas letras sozinho, como `Vi`, fica fora desta volta. `app/core/busca.py:59-67,119-158`; `app/core/tests/test_ia_catalogo_chat.py:205-246`.

  Para candidato nominal oferecido que deixou de estar visível, use a frase **«Não encontrei ninguém com esse nome entre as pessoas que você pode ver.»** Para número inválido ou CPF sem candidato visível entre os oferecidos, use **«A pessoa escolhida não está entre os candidatos visíveis.»** Ambas passam por `recusar` e `_responder_catalogo`, retornando `motivo=catalogo_recusado` e `transitorio=True`. A primeira frase é a redação proposta para realizar o caso de origem do aval. `app/core/ia_catalogo.py:824-826,937-948`; `app/core/views_ia.py:942-943,964-974`.

  Reconfira `faltam_acoes` antes de consultar pessoas e mantenha `get_colaboradores_visiveis(...).filter(pk__in=refs)` como limite da resolução. Ao chamar `consultar`, mantenha o índice em desempate restrito às referências oferecidas. Preserve os filtros, o período e os demais nomes do pedido. `app/core/views_ia.py:953-979`; `app/core/ia_catalogo.py:993-1009,1060-1089`.

  **RED pela porta:** ampliar `test_escolha_revalida_visibilidade` e `test_desempate_busca_so_nas_refs_ainda_visiveis`. Obter os dois candidatos por POST real, retirar um da visibilidade do supervisor e, em pendências renovadas, responder pelo nome completo, nome com expressão de escolha, número e CPF. Incluir CPF de uma terceira pessoa que continua visível, mas nunca foi candidata, e número fora da lista. Usar `svc.assert_not_called()` sobre `_chamar_servico` em cada escolha e conferir a recusa, a auditoria e a ausência de dados da pessoa retirada. Manter os testes de escolha válida, ambiguidade parcial e pergunta nova. Ajustar a lista de chaves esperadas em `test_sessao_so_parametros_e_escolhas` para conferir o novo campo exclusivamente na sessão. `app/core/tests/test_ia_catalogo_chat.py:63-75,186-265,519-529,615-643`.

- **X-2. (2) B02 — Histórico.** Voltar a registrar a pergunta no `hxIaFio` imediatamente ao enviar. Depois, tratar o resultado do POST conforme a tabela.

  | Instante | Conteúdo de `hxIaFio` |
  |---|---|
  | Enviar | Histórico anterior mais a pergunta recém-enviada. |
  | Resposta marcada `transitorio` | Retirar exatamente aquela pergunta guardada. A resposta fica apenas no fio aberto. |
  | Resposta normal | Pergunta já guardada mais a resposta, uma vez cada. |
  | Erro de conexão do navegador | Pergunta já guardada mais a bolha de erro. |

  A remoção precisa identificar a ocorrência enviada, inclusive se houver pergunta anterior com texto igual. Conservar o formato `{q,t,c}`, o limite de 40 turnos guardados, o fio em memória de seis turnos e a restauração imediata. A saída da página antes da resposta conserva a pergunta enviada. O contrato `transitorio` existente também continua valendo para a falha do interpretador devolvida em JSON pelo servidor. `app/templates/core/_copiloto.html:140-172,214-235`; `app/core/views_ia.py:1055-1082`.

  **RED pelo navegador:** em `test_restaura_conversa_imediatamente_com_fetch_pendente`, inverter a asserção de `pendente` para exigir a pergunta nova guardada. Em `test_transitorio_fica_no_fio_e_nao_no_navegador`, exigir a pergunta durante a espera, sua retirada ao concluir e a persistência única do turno normal seguinte. Estender `test_MORDE_enter_aguarda_resposta_ou_erro_preservando_a_proxima_pergunta` para conferir `hxIaFio` após erro real do fetch e após resposta normal. Incluir pergunta repetida. Preservar `test_falha_do_interpretador_nao_grava_pergunta_pessoal` e o smoke de baixar e recarregar. `app/core/tests/test_smoke_clique_ia_perguntar.py:215-234,272-382,426-541`.

- **X-3. (3) B04 — Parâmetros da recusa parcial.** A menor alteração está na chamada de `_recorte_auditavel` em `consultar`. Para pedido recuperado da sessão no clique de arquivo, habilitar `guardado=True`, como já ocorre na recusa inicial de arquivo conhecido. O nome canônico de posto, praça ou empresa deve sobreviver à falta de uma ação. A condição pode usar conjuntamente `formato_arquivo is not None` e `dia_da_resposta is not None`, parâmetros fornecidos pela porta do arquivo a partir da sessão. Conservar a proteção contra texto arbitrário vindo de pedidos externos. Usar o escritor `_auditar` existente. `app/core/ia_catalogo.py:916-941,1012-1034`; `app/relatorios/views.py:1553-1577`.

  **RED pela porta:** ampliar `test_recusa_arquivo_conhecido_mantem_parametros_sem_nome`. Primeiro obter a URL por uma consulta autorizada com pessoa, tipo, posto nominal, período e colunas. Retirar `ver_ausencias`, mantendo `ver_cadastro`, e baixar. Depois retirar as demais ações e repetir. Ambas as recusas devem ser HTTP 403, sem arquivo, com uma linha de auditoria por tentativa e os mesmos parâmetros, inclusive posto canônico, quantidade de pessoas, período, formato efetivo, colunas, dia da resposta e ação faltante. Conferir ausência de nomes de pessoas e CPF. Manter a prova de que o leitor não é chamado. `app/core/tests/test_ia_catalogo_arquivo.py:181-201,534-560`; `app/core/ia_catalogo.py:891-907`.

  É particularmente importante preservar `test_recusas_auditam_uma_vez_com_motivo_e_parametros_seguros`, que fornece `formato_arquivo` diretamente junto de um pedido com texto arbitrário. O formato sozinho não prova a origem canônica do pedido. `app/core/tests/test_ia_catalogo.py:1123-1143`.

- **X-4. (4) B05 — Dia da conta de ausência.** Em `consultar`, estender a escolha de `dia_leitura` para usar `dia_da_resposta` também no assunto `ausencia`, inclusive quando existe período explícito. Preservar a condição atual da escala sem período. O parâmetro já é guardado na resposta e recuperado no clique, portanto basta alterar a seleção do dia entregue ao leitor. `app/core/views_ia.py:920-926`; `app/relatorios/views.py:1554-1557,1574-1575`; `app/core/ia_catalogo.py:1128-1131`.

  **RED pela porta:** montar afastamento aberto iniciado em 15/11/2026 e responder em 26/12/2026. Sem período, conferir 42 dias. Baixar PDF e CSV em 27/12 e exigir os mesmos 42 dias. Repetir para período de 01/12 a 31/12, exigindo 26 dias dentro da janela e a declaração até 26/12. Conferir também período encerrado em 20/12. Comparar resposta, abertura e linhas dos arquivos. A marca de consulta do arquivo continua indicando o dia do clique. A permissão, a visibilidade e os registros continuam sendo relidos naquele clique. `app/core/ia_catalogo.py:238-242,283-287`; `app/core/tests/test_ia_catalogo_arquivo.py:144-163,203-222,430-447,573-587`.

- **X-5. (5) B07 — Ação com anexo.** Corrigir `pede_relatorio` para que as quatro formas abaixo não contem como pedido de arquivo.

  - `o arquivo esta anexado`
  - `segue o arquivo`
  - `arquivo em anexo`
  - `com o arquivo anexado`

  A comparação deve reconhecer também a escrita acentuada e em maiúsculas. Desconsiderar a menção ao anexo apenas para decidir se há pedido de relatório. Preservar a frase original para a leitura dos campos da ação. Uma frase da base que abre uma ação continua abrindo a mesma intenção. `app/core/intake.py:212-241`; x_4 e x_5 fornecidos.

  **Tabela inteira para o teste.** Ler por código `_PEDE_ACAO` e `_GATILHOS` de x_4. O patch x_5 mostra que os dois conjuntos originais foram preservados. A matriz deve percorrer todos os verbos e todos os gatilhos individuais das sete intenções, na ordem declarada. `app/core/intake.py:145-172`.

  A extração da tabela de referência pode ser feita diretamente sobre o texto Python de x_4:

  ```python
  arvore = ast.parse(texto_da_base)
  tabela = {
      no.targets[0].id: ast.literal_eval(no.value)
      for no in arvore.body
      if isinstance(no, ast.Assign)
      and isinstance(no.targets[0], ast.Name)
      and no.targets[0].id in {"_PEDE_ACAO", "_GATILHOS"}
  }
  ```

  Conferir os valores extraídos contra as tabelas importadas de `core.intake`. Gerar a matriz do teste por iteração sobre essas tabelas, sem transcrever verbos ou gatilhos e sem introduzir dependência de Git na execução do teste. [nao verificado]

  Para cada verbo e cada gatilho, calcular a intenção esperada pela ordem e pelas guardas da base, antes de acrescentar as quatro formas. Há combinações em que a primeira intenção encontrada difere da chave do gatilho usado para montar a frase. A prova deve exigir a intenção que a base efetivamente escolheria. `app/core/intake.py:145-172,177-191,224-241`; x_4, função `intencao_da_frase`.

  **Exceção:** havendo pedido efetivo de relatório, lista ou arquivo de um dos quatro assuntos, prevalece o catálogo, inclusive quando a frase contém verbo de ação e uma das quatro menções de anexo. Preservar também os pedidos de formato e as continuações já atendidas. Exemplos de controle são «me passa o relatório de atestados da Maria» e «troque a escala do João e me dê um relatório de escalas». O segundo deve ir ao catálogo pela exceção. `app/docs/CORTES.md:2098`; `app/core/tests/test_ia_catalogo_chat.py:132-185,387-399`.

  **RED pela porta:** substituir a expectativa invertida de `test_todos_os_verbos_de_acao_com_anexo`. Cruzar a tabela integral com as quatro formas, verificar `intencao_da_frase` e realizar o POST autenticado para cada combinação reconhecida pela base. Começar cada caso com ação e proposta limpas. Montar frases com dados faltantes para conferir a intenção registrada na sessão, a resposta `intake_*` e `svc.assert_not_called()`. Incluir o caso de origem «passa para a escala 12x36 do João, o arquivo está anexado». Para a exceção, exigir chamada ao serviço e resposta do catálogo, preservando uma ação anterior aberta. `app/core/tests/test_ia_catalogo_chat.py:557-569`; `app/core/views_ia.py:317-336,463-502,1026-1054`.

leitores:

- `app/core/views_ia.py:950-979` lê a pendência de escolha, incluindo o novo nome associado à referência oferecida.
- `app/core/views_ia.py:1035-1046` lê a classificação de ação e de pedido de relatório.
- `app/templates/core/_copiloto.html:140-172,214-235` lê `hxIaFio` e o JSON de `ia_perguntar`.
- `app/relatorios/views.py:1553-1575` lê o pedido canônico e o dia da resposta guardados na sessão.
- `app/core/ia_catalogo.py:1020-1034,1128-1131` lê os parâmetros de auditoria e a referência temporal da consulta.

escritores:

- `app/core/views_ia.py:908-935` continua sendo o escritor do pedido, pendência e parâmetros do arquivo na sessão.
- `app/templates/core/_copiloto.html:144-172,214-235` grava e retira turnos de `hxIaFio`.
- `app/core/ia_catalogo.py:891-907` continua sendo o escritor único da auditoria, com `estrito=True`.

RED

- X-1: `test_escolha_revalida_visibilidade` ampliado e nova cobertura de número inválido, CPF externo e nome com assunto novo. `app/core/tests/test_ia_catalogo_chat.py:258,630`.
- X-2: restauração com fetch pendente, transitoriedade e conclusão por erro. `app/core/tests/test_smoke_clique_ia_perguntar.py:215,272,313`.
- X-3: recusa parcial comparada à total. `app/core/tests/test_ia_catalogo_arquivo.py:181,534`.
- X-4: ausência aberta baixada no dia seguinte, com e sem período. `app/core/tests/test_ia_catalogo_arquivo.py:144,430,573`.
- X-5: matriz integral de ações da base com as quatro formas e exceção de relatório. `app/core/tests/test_ia_catalogo_chat.py:132,146,557`.

ENTREGA

Primeira linha do r.md: `RESUMO: verde|vermelho|achado|bloqueia N | proximo: <passo> | onde: arquivo:linha`. Depois, uma linha por decisão, identificando arquivo, teste RED, resultado após a cura e defeito plantado que o teste pegou. Se uma decisão estiver errada diante do código, registrar a divergência com arquivo e linha. `.claude/skills/codex-e-agentes/SKILL.md:61-69`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; outro ponto além dos cinco de app/ desta volta; alterar o chat geral, sua busca, o modelo, ponto/, folha/, migration ou o mecanismo de confirmação das ações; guardar CPF na pendência; aceitar dado médico livre na auditoria; executar suite, selo ou sonda; criar `__pycache__`; usar `py_compile`; commit; except genérico novo. Datas fixas nos testes. Texto de tela em português simples, com acento. Preservar o Proibido do V2. `app/docs/CORTES.md:2097-2108`.

# B. LISTA DA SESSÃO

## (1) B01 — Relatório de escala

**Alteração.** `mensageria/nucleo/catalogo.py:25-29,165-186`.

Na precedência de pedido de relatório, lista ou arquivo, considerar `_ASSUNTO`, que inclui escala e cadastro por termos gerais de colaborador. Hoje a comparação anterior a `_SEGUE_COMO_HOJE` usa `_ASSUNTO_DA_PESSOA`, que exclui esses termos.

Aplicar a ampliação somente à precedência do pedido de relatório. Preservar as restrições de procedimento e de assunto do chat anterior.

**RED:**

- Acrescentar «Relatório de escalas do Ponto Azul» a `test_vai_ao_catalogo`. `mensageria/nucleo/tests/test_catalogo.py:119`.
- Pela API real usada por `ApiTests._post`, exigir `catalogo=True`, um pedido de escala e nenhuma chamada a `pergunta_de_rota` ou `contexto_do_chat`. `mensageria/nucleo/tests/test_catalogo.py:182-199`; `mensageria/nucleo/views.py:145-153`.
- Preservar «relatório de HE de quem voltou de férias» no chat anterior. `mensageria/nucleo/tests/test_catalogo.py:87`.

**Frase antiga do golden ameaçada:** «qual a escala do Thiago?», caso `copiloto_homonimo`. Uma ampliação indiscriminada de `_ASSUNTO_DA_PESSOA` faria essa pergunta mudar de destino. O teste que conserva os 68 casos antigos deve continuar passando. `eval/golden.py:325-326`; `eval/test_catalogo.py:38-44`; `mensageria/nucleo/catalogo.py:184-186`.

## (5) B07 — Menção de anexo na mensageria

**Alteração.** `mensageria/nucleo/catalogo.py:27-29,170-186`.

Existe um lado da mensageria: `_LISTA` reconhece `arquiv` independentemente de ser pedido ou menção ao anexo. Desconsiderar as quatro expressões de X-5 ao avaliar a presença de pedido de arquivo. Conservar a frase original no prompt e no diário.

A proteção integral das ações da base pertence ao intake do core, que atua antes da chamada à mensageria. `app/core/views_ia.py:1035-1054`.

**RED:**

- Em `test_segue_como_hoje`, cruzar «qual a escala do Thiago?» com as quatro formas. Exigir o destino que a frase tinha sem o anexo.
- Em `test_vai_ao_catalogo`, cruzar um pedido explícito de relatório de escala com as mesmas quatro formas. Exigir catálogo.
- Repetir os controles pela API real, conferindo os respectivos caminhos com e sem carregamento de contexto geral. `mensageria/nucleo/tests/test_catalogo.py:119-127,182-199,299-303`.

## X-6. (7) B13 — Exame

**Alteração 1.** `eval/juiz.py:248-286`.

Na comparação de `periodo`, exigir `type(v) is int` para `inicio_dia`, `fim_dia`, `mes` e `ano`, inclusive nos períodos dentro de `por_assunto`, quando presentes. Preservar os formatos absolutos e `None`. O core já exige inteiros para os campos numéricos. `app/core/ia_catalogo.py:47-72,868-877`.

**RED:** ampliar `test_forma_errada_e_erro_e_nao_queda` com um período esperado de dias 13 a 22 e os valores devolvidos `13.0` e `22.0`. Exigir erro identificado por `periodo`. Conferir também `mes` e `ano` decimais equivalentes aos inteiros esperados. Confirmar que o período inteiro correto continua aceito. `eval/test_catalogo.py:89-96`; `eval/golden.py:14-18`.

**Alteração 2.** `eval/juiz.py:303-309`.

O julgamento determinístico de mudança de destino deve ocorrer quando existe `pedido` **ou** `catalogo is True`. Uma pergunta antiga marcada como catálogo sem pedido recebe `pedido_errado`, inclusive na falha do interpretador. Perguntas novas sem pedido continuam sendo erro.

**RED:** ampliar `test_pedido_vazio_tambem_mudou_de_destino` com pergunta antiga recebendo `{"catalogo": true, "motivo": "pedido_ilegivel"}`, sem chave `pedido`. Repetir com `erro_transitorio`. Exigir `pedido_errado` e que o juiz externo não seja chamado. Preservar a cobertura existente de pedido vazio. `eval/test_catalogo.py:111-125`; `mensageria/nucleo/catalogo.py:264-267`.

# C. CONTRATO ENTRE OS DOIS LADOS

Nenhum campo novo precisa atravessar a fronteira entre app/ e mensageria/. As alterações dependem destes contratos existentes.

| Campo ou comportamento | Escritor e leitor |
|---|---|
| `catalogo`, descritor dos assuntos | Core envia e mensageria lê. `app/core/views_ia.py:1050-1051`; `mensageria/nucleo/catalogo.py:241-256`. |
| `catalogo=True`, inclusive sem pedido | Mensageria devolve. Core audita e produz a resposta transitória. Eval julga o destino. `mensageria/nucleo/catalogo.py:264-267`; `app/core/views_ia.py:1068-1082`; `eval/juiz.py:303-309`. |
| `pedido.periodo` | Mensageria devolve o período. Core exige a forma válida e valores inteiros. Eval deve conferir a mesma forma. `app/core/ia_catalogo.py:47-72`; `eval/juiz.py:270-286`. |
| Menção de anexo e pedido de relatório | O significado das quatro formas deve coincidir nos dois classificadores. A ação reconhecida é resolvida pelo core e um pedido efetivo segue à mensageria. `app/core/intake.py:212-241`; `mensageria/nucleo/catalogo.py:165-186`. |
| `transitorio=True` | Contrato interno de app/, entre o servidor e o navegador. `app/core/views_ia.py:942-943`; `app/templates/core/_copiloto.html:227-234`. |

O novo campo com os nomes dos candidatos, os parâ

[truncado em 20000 de 25148 caracteres]

## 26/12 16:14 · sessao 989ca8201f2b · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: armar a fatia 1 atras do pouso do registro e despachar o brief da fatia 2 | onde: app/docs/CORTES.md:879

## DIVERGENCIA

Nenhuma demonstrada. As mudanças de ordem foram autorizadas expressamente pelo corte Ronald. Os demais portões continuam exigíveis. (`x_1_aval.txt:4-12`; `CLAUDE.md:30-33,213-217`)

## OBSERVACAO

**1. Item (1) — Ordem e moratória.** A moratória do FOCO-PRODUTO-V2 condicionava novas ferramentas a três pousos. O comboio correspondente consta no ar em 13/12, em `9a9ce8eb9`. O orquestrador recebeu autorização própria em 18/12, posteriormente ajustada pelo presente aval. Não encontrei moratória que impeça esta construção. (`app/docs/BACKLOG.md:1204,1544,3357-3359,3387`; `app/docs/CORTES.md:872,878-881,1401-1402`)

**2. Item (2) — Os 180 segundos.** A ACORDA atual toma vaga pelo titular existente em todo despacho, inclusive quando o lançador contém uma volta. Entretanto, uma reserva vencida não provoca automaticamente outro lançamento. Há dois relógios de 180 segundos:

- A idade da reserva, que determina quando ela deixa de excluir o candidato. (`bin/rc_sem_colher.py:358-368`)
- A idade da publicação do PROXIMO, que determina se a ACORDA ainda pode despachar. (`bin/rc_sem_colher.py:399-404`; `bin/acorda.py:233-245`)

Quando o segundo vence, o gatilho pode voltar à sessão. O caso de duplicação deve incluir republicação do plano após reserva sem confirmação. (`bin/rc_sem_colher.py:406-410`; `bin/tests/test_rc_sem_colher.sh:1085-1105`)

**3. Item (2) — Recuperação da identidade.** O registro em prova gera a identidade individual dentro de `lanca`, com UUID. O construtor precisa demonstrar como a reserva anterior ao lançamento reencontra essa identidade após uma queda. Deve conservar também o vínculo com a evidência da pista, pois o registro guarda o resultado da unidade local. (`x_4_registro_em_prova.py:138-168`; `bin/suite.sh:659-782`)

**4. Item (2) — Emenda documental obrigatória.** Sim, o CLAUDE.md precisa acompanhar a mudança do critério de consumo. Hoje RAIAS item 3 nomeia literalmente `logs/acorda/disparos.tsv` e o teto de 180 segundos. O Codex construtor escreve a atualização na mesma fatia, em cópia, e o opus confere no rito pétreo. (`CLAUDE.md:306-315,344-357,360-366`)

O relógio da espera única pode continuar em 180 segundos. A recuperação de uma tentativa já existente é que passa a ter outro critério. (`bin/disjuntor.py:4026-4038`)

**5. Item (2) e Proibido — Viabilidade sem tocar wrapper, Stop, suite ou volta.** Existe caminho dentro do escopo autorizado, preservando a publicação convencional dos `.rc` e os vereditos do juiz da espera. A espera atual consulta `rc_sem_colher.py` na entrada e volta a consultá-lo quando encontra `.rc` recente. O registro sozinho escreve JSONL. Se a construção retirar os `.rc` dessa porta, precisará alterar a espera do disjuntor, em `bin/disjuntor.py:4035-4038,4283-4286`. Essa retirada deve ficar fora da fatia 1. (`bin/rc_sem_colher.py:229-276`; `x_4_registro_em_prova.py:32-41,138-168`)

**6. Item (4) — Brief antecipado.** Pode largar hoje, em vaga que a ordem viva permita. A leitura antecipada dos contratos das etapas 3 a 5 já foi autorizada pelo LEITURA-LONGA-V2-1912-1945. O brief precisa conter o censo e os casos vermelhos exigidos pelo DOSSIE-ANTES-DO-CONSTRUTOR. (`app/docs/CORTES.md:984-988,1663`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`)

**7. Item (5) — Variáveis, recusas e selos.** Confirmada a passagem explícita de variáveis do ambiente do lançador mediante `--env` e `--setenv`. (`x_4_registro_em_prova.py:153-162,186-198`)

As duas recusas existem:

- SHA fora do plano. `bin/suite.sh:421`.
- Pausa ou geração superada. `bin/suite.sh:422-426`.

Os dois selos nomeados cobrem a rota e a certificação da pista. Os casos específicos de pausa anterior ao despacho, pulso de pausa e divergência de SHA estão também em `test_acorda.sh`, que deve integrar a prova. (`bin/tests/test_suite_pista_c16.sh:325-402`; `bin/tests/test_suite_rota_pista.sh:675-714`; `bin/tests/test_acorda.sh:496-518,575-594,699-711`)

A recusa da suite pode ser 71 e o resultado final da volta ser 1 se o ruff já tiver reprovado. É a precedência vigente do vermelho de prova. (`bin/volta_intermediaria.sh:88-110`)

**8. Item (5) — Pausa e vaga.** O cron de minuto existe. A pausa e o despacho compartilham `lanca.lock`, e a pausa avança a geração. (`app/config/crons.py:345-347`; `bin/acorda.py:215-245`; `bin/pausar.sh:33-41,73-92`)

A prova de queda precisa conferir a conservação da vaga enquanto a unidade transitória permanecer viva. A admissão atual entrega a lease por descritores ao executor, enquanto o registro cria outra unidade pelo systemd. (`bin/codex_admissao.py:148-164,295-306`; `x_4_registro_em_prova.py:153-162`)

**9. Item (6) — Lançadores existentes.** A ACORDA chama o `lanca.sh` indicado no plano. A sessão também pode chamar a porta canônica da volta por um lançador destacado. Portanto, a entrada pelo registro durante a semana pode ser feita nos lançadores das obras, antes do pouso do orquestrador. (`bin/acorda.py:64-79,195-205`; `.claude/skills/raias-e-pouso/SKILL.md:58-65`)

Há duas chamadas internas adicionais:

- `bin/suite.sh:269`, com `--somente-host`.
- `bin/suite_impacto.py:302-306`, com `--somente-host --volta-intermediaria`.

Ambas são partes da execução da volta. Devem continuar como chamadas internas, sob a tentativa da volta completa. (`bin/volta_intermediaria.sh:30-34`)

**10. Item (6) — Guardas de processo e raiz.** O reconhecimento de jobs vivos procura caminhos `logs/<OBRA>` no argv. O Stop confere o executável, o script declarado e o PID real. A introdução do supervisor exige preservar esses caminhos e, quando houver `ESPERANDO` com PID, declarar o processo que efetivamente corresponde ao produtor. (`bin/rc_sem_colher.py:187,465-484`; `bin/hook_stop_fila1.py:685-750`)

A suite deriva a raiz da porta chamada e exige o mesmo repositório Git para a rota de pista. A chamada da unidade deve conservar essa raiz, passando a árvore da obra como argumento da volta. (`bin/volta_intermediaria.sh:15,68-71`; `bin/suite.sh:419,560-567`)

**11. Item (6) — Corte vivo omitido.** RUNNER-QUADRO-VIVO-1912-1425 exige reescrever o `RUNNER.md` a cada colheita da ESMERIL ou da obra que a trava. O escritor continua sendo a sessão. Não há autorização para automatizar essa escrita. O plano deve preservar essa obrigação quando a colheita exigir atuação da sessão. (`app/docs/CORTES.md:966`)

Também permanece vigente a regra de executar mutantes na cadeia de preparação do opus final, preservando os casos e a prova por entrada. (`app/docs/CORTES.md:863,1037-1043`)

**12. Item (7) — Semana, leitura final e APROVA-DIFF.** A ordem é realizável. A construção pode avançar enquanto corre a semana, mas o pouso depende dela. Ao final, a candidata deve ser recomposta sobre a main vigente e receber as provas exigidas sobre a árvore que efetivamente pousará. Uma aprovação anterior só serve se continuar correspondendo ao diff e à árvore certificada. (`.claude/skills/raias-e-pouso/SKILL.md:41-50`; `.claude/skills/codex-e-agentes/SKILL.md:29-34`; `bin/disjuntor.py:2587-2634,2654-2693`)

A bateria de host do pouso permanece devida, inclusive quando a volta já pagou sua bateria. (`.claude/skills/suite-e-pistas/SKILL.md:21-26`)

**13. Proibido e Pronto.** O isolamento, a delegação aos juízes, o teto de construção e o caso de origem estão compatíveis com as regras vivas. A marca de resposta do PAREI deve usar a forma literal `RESPONDIDA por <aval/hora>`. O caso de origem precisa de RED antes da cura e de efeito real registrado após o pouso. Os números de economia ficam para o julgamento conjunto das três fatias, enquanto duplicação e acordada indevida no caso de origem continuam sendo defeitos da primeira. (`x_1_aval.txt:3-12`; `CLAUDE.md:22-33,46-49,191`; `.claude/skills/paradas-e-avais/SKILL.md:54-55`; `.claude/skills/raias-e-pouso/SKILL.md:67-71`)

## NAO VERIFICADO

- **Item (3).** O anexo x_5 permite identificar sete linhas de caminhos `/volta/r.rc`, incluindo uma superada. O universo de 131, as classificações de 57 e 36 e uma eventual inversão da ordem das portas não puderam ser integralmente demonstrados pelo recorte fornecido. [nao verificado]
- O commit `3e8bec9eb`, o pouso efetivo do registro e o resultado das reconferências posteriores aos recortes de 26/12. [nao verificado]
- Os lançadores avulsos em `logs/`, os guardas externos à cópia e eventuais efeitos reais da execução pela unidade transitória. [nao verificado]
- Selos verdes, conservação da lease em queda real e cumprimento da semana de observação. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. Esta conferência é do aval de entrada. [nao verificado]

## 26/12 16:14 · sessao 3431248a1ff4 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 11 | proximo: devolver o item (8) ao Ronald e seguir os itens sem divergencia | onde: CLAUDE.md:166

## DIVERGENCIA

**D01 — Item (8) e Proibido: a lista fechada de bloqueios é menor que a do PRINCÍPIO.**

O aval determina: “O resto vai para a lista do RELATO e nao segura o pouso” e proíbe acrescentar qualquer outro ponto. `x_1_aval.txt:12,15`. [nao verificado]

As regras vivas determinam:

- “Bloqueiam [...] o bug provado no caminho da fatia”. `CLAUDE.md:167-169`.
- “Duvida bloqueia”. `CLAUDE.md:171`.
- “Orfao deixado pela volta sai no mesmo commit pela L-111”. `CLAUDE.md:172`. [nao verificado]
- Bloqueiam também corrupção ou mistura silenciosa de dados e alterações irreversíveis. `CLAUDE.md:166-167`.

As aceitações expressas dos itens (1), (2), (4), (5) e (6) são decisões do Ronald. O problema é a dispensa genérica de todos os demais achados, inclusive os que o PRINCÍPIO manda bloquear e que não foram expressamente aceitos. A leitura final também conserva a autoridade de elevar um item de fila a bloqueio. `.claude/skills/cura-e-selos/SKILL.md:42-45`.

**Emenda suficiente ao item (8):** continuam bloqueando os achados previstos no PRINCÍPIO, ressalvadas as aceitações expressas deste aval. Os órfãos deixados pela volta seguem a L-111. Isso preserva o teto e a ordem de encerrar diante de novo bloqueio. `CLAUDE.md:166-175`, `x_1_aval.txt:13`.

## OBSERVACAO

### 1. Item (1), B01 — A lista de candidatos precisa ganhar o nome oferecido

A cura fecha o escape descrito no laudo, desde que a comparação aconteça antes de encaminhar a frase ao serviço geral. Hoje, uma escolha nominal sem correspondência visível retorna `None` e permite esse encaminhamento. `app/core/views_ia.py:971-974,1020-1048`.

A lista oferecida fica na sessão, na chave `pendencia_ia_catalogo_v2`. Ela guarda o pedido, o índice, as escolhas anteriores e os **IDs dos candidatos**, enquanto a resposta mostra número, nome e posto. `app/core/views_ia.py:904-905,929-935`, `app/core/ia_catalogo.py:1100-1115`.

**Os dados guardados hoje são insuficientes para reconhecer o nome completo de qualquer candidato que perdeu visibilidade.** A solução compatível com o aval é guardar, junto da referência, o nome que já foi apresentado. O reconhecimento usa essa fotografia da oferta, e a consulta continua exigindo a permissão e a visibilidade vigentes. Não é necessário guardar CPF nem buscar novamente pessoas fora do recorte. `app/core/busca.py:86-90,119-153`, `app/core/views_ia.py:950-977`.

O RED deve incluir candidato retirado, CPF fora da lista, número inválido e homônimos que continuem ambíguos. O número inválido também escapa atualmente. `app/core/views_ia.py:963-974`.

### 2. Itens (1) e (5) — Há uma ambiguidade concreta de precedência

Supondo que Maria da Silva seja uma das candidatas oferecidas, o admin digita:

> Cobra Maria da Silva, o arquivo está anexado.

Se “nenhum assunto” significar nenhum dos quatro assuntos do catálogo, o item (1) manda tratar a frase como escolha. O item (5) manda preservar a ação de cobrar. O intake reconhece expressamente esse verbo e essa intenção. `x_1_aval.txt:5,9`, `app/core/intake.py:149-171,212-239`.

A execução precisa distinguir uma ação explícita de uma resposta à escolha. O V2 dá precedência à ação, e o item (5) reafirma sua preservação. `app/docs/CORTES.md:2098,2107`.

Também é necessário distinguir o nome isolado `Vi`, expressamente aceito como saldo, de um nome completo que contenha `Vi` e tenha sido oferecido pelo próprio catálogo. `x_1_aval.txt:5`, `app/core/busca.py:62-64`.

### 3. Item (2), B02 — Cura suficiente

Restabelece a gravação imediata da pergunta e do erro de conexão. Aceita expressamente a permanência da pergunta de catálogo quando a página muda ou a conexão cai antes da classificação da resposta. `x_1_aval.txt:6`.

Há dois cuidados na execução:

- A retirada deve atingir a pergunta correspondente, inclusive quando há perguntas de texto idêntico e o histórico chegou ao limite de 40 turnos. `app/templates/core/_copiloto.html:142-149`.
- Atualmente, `transitorio=True` também marca indisponibilidade, demora e recusa geral de permissão. A retirada precisa distinguir esses casos da resposta reconhecida como catálogo. `app/core/views_ia.py:994-997,1055-1082`.

O histórico em memória também merece o teste do B01. O saneamento atual conserva o nome da pergunta anterior e retira apenas seu CPF quando a resposta foi do catálogo. Uma pergunta posterior com pronome pode reutilizar esse nome. `app/core/views_ia.py:92-111`, `mensageria/nucleo/ferramentas.py:648-668`.

### 4. Item (3), B04 — Cura suficiente

Existe a assimetria descrita no laudo. A recusa total passa pelo escritor que reconhece os parâmetros guardados. A perda parcial chega a `consultar`, que sanitiza o recorte sem reconhecer sua procedência. `app/relatorios/views.py:1558-1577`, `app/core/ia_catalogo.py:916-943,1020-1034`.

A cura deve preservar na auditoria os parâmetros canônicos do arquivo, sem realizar a consulta para descobrir novamente esses valores. O escritor estrito existente já permite esse tratamento. `app/core/ia_catalogo.py:891-907,937-978`.

### 5. Item (4), B05 — Cura suficiente

O dia da resposta já está na sessão e chega à porta do arquivo. Seu aproveitamento ocorre hoje somente na escala sem período. `app/core/views_ia.py:920-926`, `app/relatorios/views.py:1554-1557,1574-1575`, `app/core/ia_catalogo.py:1128-1131`.

A cura deve alcançar a ausência aberta **com e sem período explícito**, pois a conta usa `hoje` para o total e para o recorte. A aceitação de mudança cadastral posterior está escrita claramente. `app/core/ia_catalogo.py:238-242`, `x_1_aval.txt:8`.

### 6. Item (5), B07 — Há dois pontos de roteamento

O core decide primeiro por `pede_relatorio` e `intencao_da_frase`. A mensageria tem sua própria classificação, `_LISTA` e `e_do_catalogo`, que também identifica a palavra “arquivo” como pedido de consulta. `app/core/intake.py:212-239`, `mensageria/nucleo/catalogo.py:25-29,165-186`.

Uma ação reconhecida pelo core termina nele, antes da chamada à mensageria. Quando a frase chega à mensageria, o segundo roteador decide novamente seu destino. `app/core/views_ia.py:1043-1054`, `mensageria/nucleo/views.py:143-153`.

Portanto, **a construção completa dos itens (1) e (5) alcança os dois lados**, incluindo a precedência dos pedidos autênticos de relatório. A alteração pode ficar no intake e no roteador do catálogo, respeitando a proibição de modificar o chat geral. `x_1_aval.txt:5,9,15`.

As quatro formas aceitas estão delimitadas. A prova precisa cruzar as combinações de verbos e gatilhos que efetivamente abriam ações na base, incluindo cobrança, férias, falta, folga, ausência e escala. `app/core/intake.py:145-171`.

### 7. Item (7), B13 — Cura suficiente

Os dois falsos acertos estão confirmados pelo código:

- O core exige `type(v) is int`. O examinador admite floats equivalentes na comparação de dicionários. `app/core/ia_catalogo.py:63-67`, `eval/juiz.py:252-253,270-282`.
- A pergunta antiga encaminhada ao catálogo só entra nessa classificação quando existe a chave `pedido`. A mensageria pode devolver `catalogo=True` sem essa chave. `eval/juiz.py:303-309`, `mensageria/nucleo/catalogo.py:264-267`.

Os dois REDs correspondem diretamente à cura escrita. `x_1_aval.txt:11`.

### 8. Item (6), B10 — Aceitação expressa do Ronald

O defeito permanece no código. O plano de folgas exige `ver_escalas`, busca os vínculos da empresa e entrega no HTML inclusive as linhas escondidas. O recorte oficial pode limitar a visão aos postos do supervisor. `app/escala/views_plano_folgas.py:25-54,61-67`, `app/templates/escala/plano_folgas.html:68-88`, `app/colaboradores/mixins.py:238-262`.

O aval aceita esse saldo e nomeia sua dona. O anexo informa 26 contas com a permissão e zero exposição atual, além da condição de curar as doze portas antes de criar a primeira conta restrita com essa permissão. `x_1_aval.txt:10`, `x_4_linhas_do_backlog.txt:3,5`.

A aceitação é específica e suficiente para retirar B10 dos bloqueios desta obra.

### 9. Demais cortes vivos, Proibido e Pronto

Entre os cortes encontrados por função e por obra, nenhum outro contradiz materialmente o aval:

- O HAIKU-OPERADOR original conserva as portas existentes de escrita, a confirmação humana e a separação entre dado e ordem. O V2 emenda expressamente os leitores e a vez das etapas. `app/docs/CORTES.md:909,2087-2093`.
- A permissão geral da IA e o adiamento da permissão por ferramenta têm lastro anterior. `app/docs/CORTES.md:617,620`, `app/docs/BACKLOG.md:832`.
- As curas anteriores de indisponibilidade, prazo e Enter continuam protegidas pela exigência de preservar o comportamento da base. `app/docs/CORTES.md:1586-1600,1609,1642`.

O Proibido original continua valendo nos limites da emenda, inclusive saúde, escrita, modelo, ações existentes, leitores oficiais e migrations. O Pronto original também conserva os quatro casos, as três combinações adversariais, as permissões, as raízes e o tipo médico vivo. `app/docs/CORTES.md:2097-2108`, `x_1_aval.txt:1,12,15-16`.

O caso de origem novo está escrito no aval e precisa abrir a leitura final na sombra, conforme o CASO-DE-ORIGEM-1812-0825. Replicá-lo literalmente no Pronto atende à forma exigida pela casa. `CLAUDE.md:46-49`, `app/docs/CORTES.md:867`.

### 10. Teto, responsáveis e portões de entrega

A terceira volta cabe no rito. O escalonamento ao opus construtor ocorre acima de três voltas Codex. O encerramento ao gastar o teto foi escrito expressamente pelo Ronald. `.claude/skills/cura-e-selos/SKILL.md:51-53`, `x_1_aval.txt:1,13`.

A divisão entre app/, mensageria/ e eval/ é compatível com o alcance do wrapper. Permanecem RED-CERTO, conferência da sessão, linha LEI-AKITA no commit, padrão nomeado e opus final independente com o digest da árvore que pousará. `.claude/skills/codex-e-agentes/SKILL.md:22-38`, `CLAUDE.md:62-70`.

A madrugada contra o modelo real foi expressamente deslocada para depois do pouso. A EXAME-NOTURNO-SEM-VEREDITO tem saída própria se a obra encerrar bloqueada. O código atual já tenta julgar as respostas gravadas mesmo quando o harness é cortado. `x_1_aval.txt:12-13`, `eval/noturno.py:53-63`.

Como B02 toca o copiloto incluído na casca administrativa, continua devido o smoke nas duas cascas antes do push, inclusive a prova de ausência na casca do colaborador. O V2 põe a prova em produção pelo Ronald depois do pouso. `app/templates/base.html:418`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:34-39`, `app/docs/LEIS.md:101`, `app/docs/CORTES.md:2108`.

### 11. Vaga, pista, bateria e ordem de pouso [nao verificado]

A ordem atrás da CENTRAL-DE-ACAO-GAVETA é compatível com o corte CODEX-VOLTOU e com a precedência do estrutural. `app/docs/CORTES.md:2060,2089`.

“Já” significa a primeira vaga elegível. Continuam aplicáveis:

- Precedência das obras estruturais e ausência de arquivo em comum com outras obras em voo. `.claude/skills/paradas-e-avais/SKILL.md:54-56`, `.claude/skills/raias-e-pouso/SKILL.md:37-39`.
- Conferência de colisões com CONTADOR-ELEGIVEIS-DA-11 e O30-F3-CONSTRUIR. `app/docs/CORTES.md:2105`.
- Portão de saúde e janela das 06:00 às 07:30 quando existe outra vaga viva. `bin/codex_pergunta.sh:770-795`.
- Volta intermediária antes da releitura, inteira e bateria antes do opus final, suite certificada na pista para a árvore que pousa. `CLAUDE.md:150-154`, `.claude/skills/suite-e-pistas/SKILL.md:18-23,46`.

O número de vagas na cópia é dois. O número efetivamente configurado na main atual e a disponibilidade das pistas estão [nao verificado]. `bin/codex_vagas.conf:1`.

## NAO VERIFICADO

- Registro do aval ULTIMA-VOLTA-2612-1555, PAREI das 15:41 no RELATO:3 e medida das 15:47 no RELATO:24061. A cópia contém o registro anterior do V2 e o estado de abertura da obra. `app/docs/CORTES.md:490,2087`, `app/docs/BACKLOG.md:3059`.
- As atualizações posteriores da EXAME-NOTURNO-SEM-VEREDITO e ESCOPO-POR-BASE foram consideradas pelo anexo x_4. A cópia ainda contém os estados anteriores. `app/docs/BACKLOG.md:1419,2945`.
- Os literais RETOMA-VAGA, FOLHA-GESTAO-ETAPA-2-2612-0815 e DUAS-RESPOSTAS-2612-0805, mencionados no OMITI.
- Comparação independente com os objetos Git de `07a8a401`, identidade integral dos arquivos com o hash declarado, resultado das suites, mutantes e novas provas RED.
- Incidência em produção dos escapes B01, exposição potencial B10 e resultado do exame contra o modelo real.

Conferência realizada somente por leitura. Nenhum arquivo criado, editado ou apagado.

## 26/12 16:14 · sessao 1a6cb3cc5651 · PWA-CIRCULO-TEXTO-INTERVALO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED, verde e mutante no Chromium | onde: app/core/tests/test_circulo_de_bater_geometria.py:84

**Cura construída.** Texto centralizado, largura máxima de 104 px, fonte de 15 px e círculo de 132 px. Cores preservadas. `app/templates/core/dashboard_colaborador_v2.html:32-38`.

**Medida de origem:** em Arial, 125 px de texto para 112 px disponíveis. `x_2_geometria_2512.txt:5`.

**Teste:** três frases fornecidas pelo serviço, duas telas, larguras reais de 360 e 412 px e conferência dos quatro cantos de cada linha, com 2 px de folga. `app/core/tests/test_circulo_de_bater_geometria.py:84-131`.

**Mutante:** remover `max-width:104px;text-align:center;` da linha 38. O RED esperado é o extravasamento de “Volta do intervalo”.

**Verificação:** sintaxe Python e compatibilidade estática com o selo anterior conferidas. A execução do RED, do mutante e do selo anterior está pendente por ausência de Chromium e Django no ambiente. A geometria da segunda tela permanece [nao verificado].

LEI-AKITA: origem=app/templates/core/dashboard_colaborador_v2.html:38, testemunha=app/ponto/services/tela_de_bater.py:29, RED=app/core/tests/test_circulo_de_bater_geometria.py:84, quem-mais-le=app/templates/ponto/bater_ponto_v2.html:116, juizes novos=0, padrao=Single Source of Truth.

## 26/12 16:12 · sessao 0fe507c91d39 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · sonda · origem=Code

RESUMO: achado | proximo: decisão do Ronald | onde: app/chamados/services/pergunta_no_app.py:145

## 1. Motivos

Dados da sonda fornecida de 26/12 às 16:09, sem verificação independente em produção.

| Motivo | Chamados | Pessoas |
|---|---:|---:|
| Aberto antes do período corrente | 173 | 135 |
| Arquivado | 59 | 48 |
| Interno do admin | 41 | 40 |
| Outro | 0 | 0 |
| **Total** | **273** | **194** |

- A soma fecha: 173 + 59 + 41 = 273.
- As pessoas aparecem em mais de um grupo. São 223 participações e 194 pessoas distintas.
- Dos 428 chamados não lidos, 155 aparecem na tela e 273 ficam fora.
- A contagem bateu com o juiz em **220 de 220 colaboradores**, sem erros. O juiz conta chamados vivos com pelo menos uma mensagem do DP não lida. `app/chamados/services/pergunta_no_app.py:145`

## 2. O colaborador deveria ler?

- **Interno do admin:** não. A regra escrita atribui esses chamados ao admin e exclui seus módulos da lista do colaborador. O aval também determina que nada do chamado interno seja mostrado. O erro está na contagem. `app/chamados/services/janela_colab.py:18-37`, `app/docs/CORTES.md:1882`
- **Arquivado:** sim, para consultar a conversa. O arquivamento pode ser feito pelo gestor ou automaticamente pelo sistema. Quem arquivou os 59 casos da sonda é [nao verificado]. `app/chamados/views_arquivar.py:26-49`, `app/chamados/management/commands/arquivar_prescritos.py:85-101`
- **Antigo:** sim. A regra preserva a lista principal do período corrente e destina os demais chamados à gaveta de consulta. `app/chamados/services/janela_colab.py:49-72`

**A gaveta Arquivados já permite encontrar os antigos e arquivados.** Mostra os 50 mais recentes, permite busca por datas e leva ao detalhe, onde aparece a conversa. Porém, esse caminho não carimba as mensagens como lidas. `app/chamados/views_arquivar.py:197-220`, `app/templates/chamados/partials/_meus_arquivados.html:9-39`, `app/chamados/views.py:586-589`, `app/templates/chamados/detalhe_local.html:93-122`

**Achado adicional:** a gaveta também pode expor chamados internos do admin, pois consulta todos os chamados que ficaram fora da lista principal. O detalhe verifica a titularidade, sem excluir os módulos internos. `app/chamados/views_arquivar.py:207-209`, `app/chamados/views.py:396-405`

## 3. Pessoa do DP × sistema

| Motivo | Classificados como pessoa do DP | Classificados como sistema |
|---|---:|---:|
| Antigo | 172 | 1 |
| Arquivado | 59 | 0 |
| Interno | 41 | 0 |
| **Total da sonda** | **272** | **1** |

O critério da sonda é insuficiente para distinguir autoria humana de texto automático:

- O arquivamento gera texto automático assinado pelo usuário que executou a ação, sem chave de evento. `app/chamados/views_arquivar.py:44-49`
- Comandos de arquivamento também gravam mensagens dessa forma. `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:101-103`
- Mensagens históricas podem não ter chave, e usuários removidos podem deixar a autoria vazia. `app/chamados/services/nota.py:11-24`, `app/chamados/models.py:1896`

Portanto, **272 e 1 são as classificações dos chamados pela sonda**. Quantas mensagens foram efetivamente escritas por uma pessoa é [nao verificado].

## 4. Menor cura na origem

1. **Internos:** excluí-los da contagem, da gaveta e do acesso ao detalhe pelo colaborador, reutilizando a regra existente. `app/chamados/services/janela_colab.py:30-37`
2. **Arquivados e antigos:** preservar o período atual e destacar os não lidos na gaveta existente, usando o mesmo juiz de visibilidade. `app/chamados/views_arquivar.py:207-218`
3. Carimbar a leitura ao abrir a conversa da gaveta, pela porta existente. `app/chamados/services/nota.py:126`
4. Corrigir também a leitura do aplicativo nativo, que hoje carimba inclusive mensagens de chamados que não entregou à tela. `app/api/views.py:1006,1031`
5. Devolver o número ao ícone após provar que o colaborador consegue zerá-lo. `app/docs/CORTES.md:1874,1880`
6. Estimativa de **1 volta para a correção restrita ou até 2 voltas para a solução completa**. [nao verificado]

Só corrigir a contagem é insuficiente para devolver o número com segurança. Existe também o problema do registro de leitura. `app/templates/chamados/meu_atendimento.html:161-178`, `app/api/views.py:1031`

## 5. Obra viva no caminho

A CENTRAL-DE-ACAO-LISTA altera a Resolver, que já consome funções de `fio.py`. `app/chamados/views_resolver.py:94-99`, `app/chamados/services/resolver.py:143`

A CENTRAL-DE-ACAO-GAVETA também tem alteração registrada em `fio.py`. `app/docs/RELATO.md:23807`

Alterações diretas da LISTA em `janela_colab.py`, `pergunta_no_app.py` ou `views_arquivar.py` são [nao verificado].

**Ordem:** PERGUNTA-CHEGOU-E-VIU → CENTRAL-DE-ACAO-GAVETA → CENTRAL-DE-ACAO-LISTA → fatia 1 da velocidade → esta cura, mediante aval. `app/docs/CORTES.md:2167`, `app/docs/BACKLOG.md:3040,3060`

## 6. Pergunta para o Ronald

Ronald, hoje há 273 chamados com mensagens não lidas fora da lista principal, envolvendo 194 pessoas, pela sonda fornecida.

- **A —** Contar somente os chamados da lista principal. Corrige o número para 194 pessoas. Custo estimado de 1 volta. [nao verificado]
- **B —** Corrigir os chamados internos e facilitar a leitura das mensagens antigas e arquivadas pela gaveta que já existe. São 194 pessoas afetadas, das quais entre 154 e 183 têm mensagens nesses dois grupos, pelos totais da sonda. Custo estimado de até 2 voltas. [nao verificado]

**Recomendo B.** Preserva o acesso às mensagens que o colaborador pode precisar ler e permite que ele próprio zere o número de Chamados. `app/docs/CORTES.md:1874,1880`

## 26/12 15:51 · sessao e24e8d5863f2 · ENTRADA-LOTE8-2612 · leitura · origem=Code

RESUMO: achado | proximo: PWA-CIRCULO-TEXTO-INTERVALO G1, construtor com RED de geometria | onde: app/templates/core/dashboard_colaborador_v2.html:38

**Rito aplicado.** ENTRADA-DE-OBRA, perguntas (1) a (5), MENOS-E-MAIS, L-099 e escopo literal do aval. CLAUDE.md:179-184,255-283; app/docs/LEIS.md:62,124.

As medidas de produção abaixo vêm dos anexos fornecidos. A confirmação independente no banco, nos logs e pelo histórico Git está [nao verificado].

## 1. PWA-TELA-PRINCIPAL-COMO-A-35-SALDO

Obra-mãe fechada em 25/12. Saldo registrado aberto, com smoke do Ronald pendente. app/docs/BACKLOG.md:3041-3042; app/docs/CORTES.md:1888-1898.

**G1 — OBRA.**

- (0–1) Vivo. O servidor fornece o texto certo. O círculo de 132 px não delimita adequadamente o texto. app/core/views.py:250-252; app/templates/core/dashboard_colaborador_v2.html:31-38.
- (2) 25/12: texto de 125 px contra aproximadamente 112 px disponíveis. Pessoas afetadas [nao medido]. Sonda mínima: aberturas durante intervalo e geometria do texto nas duas cascas. app/docs/BACKLOG.md:3042.
- (3–5) Cura local no molde. Sem cruzamento com os arquivos das obras vivas indicadas. Uma volta de teto, sem tocar juiz do turno ou dados protegidos. app/templates/core/dashboard_colaborador_v2.html:38; CLAUDE.md:193-195.

**M24 — JA FAZ.**

- (0–2) Feita em 26/12 pelo anexo x_1: 69 batidas, 35 pessoas, zero sem foto, zero atrasadas. Comparativo anterior e pares inferiores a 20 minutos [nao verificado]. O corte pede também esses números. app/docs/CORTES.md:1898.
- (3–5) Completar o registro da medida existente. Zero voltas de construção, sem cruzamento ou `!`. app/docs/BACKLOG.md:3042.

**S1 — FECHAR.**

- (0–1) Lacuna presente no selo. `so_le` permite que identificadores entre aspas escapem da conferência. O produtor atual utiliza última batida, tipo e tempo. app/ponto/tests/test_l030_forma_js.py:42-49; app/templates/ponto/bater_ponto_v2.html:349-366.
- (2) Sem produtor informado em 25/12. Dano [nao medido]. Sonda mínima: handlers reais com leitura por nome literal. app/docs/BACKLOG.md:3042.
- (3–5) Fecha a entrada. Zero voltas. A eventual prova cabe no selo existente, coordenada com a PILHA se alcançar o fluxo da batida. app/ponto/tests/test_l030_forma_js.py:42-49.

**S2 — FECHAR.**

- (0–1) O selo ainda pode deixar escapar `confirm` por colchetes ou `onclick`. Possui mutantes para outras formas de confirmação. app/ponto/tests/test_l030_forma_js.py:12-18,94-100,181-225.
- (2) Sem produtor informado em 25/12. Dano [nao medido]. Sonda mínima: procurar essas duas formas nos handlers das portas reais. app/docs/BACKLOG.md:3042.
- (3–5) Zero voltas. Reutilizar o selo existente caso apareça produtor. Aplica-se a mesma fronteira da PILHA. app/docs/LEIS.md:78.

**T1 — FECHAR.**

- (0–1) Vivo e fora do aval original. A notificação abre a rota de triagem. O serviço fornece `botao` e `pergunta_antes`, mas o molde utiliza `turno_aberto` e envia sem a pergunta. app/static/sw.js:125; app/ponto/urls.py:12; app/ponto/services/triagem_batida.py:197-208; app/templates/ponto/triagem/apto.html:88-104,210-238.
- (2) [nao medido]. Sonda mínima: acessos pela notificação, voltas de intervalo e toques repetidos nessa porta.
- (3–5) Fecha sem caso medido. Se reaparecer, coordenação com DIA e PILHA. Alterar tipo ou envio exige ampliar o aval literal. Zero voltas agora. app/docs/CORTES.md:1892-1897; CLAUDE.md:193-195.

**C1 — ESPERA !.**

- (0–1) Decisão reservada ao smoke do Ronald. Os botões usam fonte de 11 px e padding de 3 × 8 px. app/templates/core/_dialogo.html:130-135; app/static/css/hasner-ponto.css:389.
- (2) Alvos efetivos e dificuldade de clique [nao medido]. Sonda mínima: Sim e Não no celular.
- (3–5) O smoke existente decide. A caixa é compartilhada, portanto eventual ajuste geral cruza as gavetas vivas. Zero voltas antes do clique. app/docs/CORTES.md:1898.

**N1 — FECHAR.**

- (0–1) Condição ainda possível. A caixa utiliza `inset` e a conferência por `getClientRects()` não verifica sua posição na tela. A promessa pode manter o botão desabilitado. app/templates/core/_dialogo.html:112-114; app/templates/ponto/bater_ponto_v2.html:359-381.
- (2) Zero casos entre 51 pessoas, de 18 a 25/12. Dano efetivo [nao verificado]. Sonda mínima: navegador sem `inset`, posição da caixa e possibilidade de prosseguir. app/docs/BACKLOG.md:3042.
- (3–5) Fecha pela medida disponível. Eventual cura alcança a caixa da casa e a porta da batida, cruzando a PILHA. Zero voltas. app/docs/LEIS.md:78.

## 2. GESTAO-DE-CAMPO-POSTO-GAVETA-SALDO

Obra-mãe fechada em 25/12, às 19:27. Saldo aberto. O corte determina uma gaveta, uma porta de gravação e reutilização da grade. app/docs/BACKLOG.md:3043-3044; app/docs/CORTES.md:1904-1916.

Os destinos em fatia abaixo consideram a GESTAO-DE-CAMPO-PAGINA-UNICA como viva, conforme o pedido. O registro desse nome exato na cópia está [nao verificado].

**1 — FECHAR.**

- (0–1) A porta ainda admite posto inativo. app/colaboradores/views.py:796,824,1626.
- (2) Zero casos em produção, 25/12. app/docs/BACKLOG.md:3044.
- (3–5) Reabre pela validação de cadastro existente se surgir caso. Cruza Gestão e `colaboradores/views.py` da Central. Zero voltas. app/docs/CORTES.md:1914-1916.

**2 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) A recusa é correta no servidor. O aviso fica na gaveta fechada e, portanto, invisível. app/colaboradores/views.py:776-780; app/templates/core/_drawer_generico.html:74-78; app/templates/colaboradores/partials/_gaveta_posto_script.html:150-183.
- (2) [nao medido]. Sonda mínima: respostas 409 que chegam depois do fechamento.
- (3–5) Cabe no aviso da casa, dentro da dona. A mensagem precisa alcançar quem iniciou a gravação. Uma volta conjunta com 3 e o RED correspondente do 9. app/docs/LEIS-UI.md:56-66.

**3 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) O defeito permanece. A busca descarta respostas antigas por série, mas a releitura aplica qualquer resposta recebida. app/templates/colaboradores/partials/_gaveta_posto_script.html:70-83,241-269.
- (2) [nao medido]. Sonda mínima: releituras concorrentes que terminam em ordem inversa.
- (3–5) Reutilizar a proteção existente na própria releitura da tabela. Uma volta conjunta com 2 e 9, pela dona. Mesmo arquivo da gaveta. app/templates/colaboradores/partials/_gaveta_posto_script.html:241-269.

**4 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) Conectivos são retirados da busca por nome. Resta a consulta de matrícula numérica, e a tela mostra “Ninguém encontrado”. app/core/busca.py:56-64,137-147; app/colaboradores/models.py:302; app/templates/colaboradores/partials/_gaveta_posto_script.html:77-80.
- (2) [nao medido]. Sonda mínima: buscas compostas exclusivamente por conectivos.
- (3–5) Cabe aviso de termo insuficiente na porta existente. Dentro da mesma volta de interface da dona. Preserva o juiz de busca compartilhado com o chat. app/colaboradores/views.py:745-756.

**5 — LISTA AO DP.**

- (0–1) A célula já distingue escala indeterminada. O texto explicativo da Semana trata do horizonte de geração. app/colaboradores/services/gaveta_posto.py:82-95; app/templates/colaboradores/partials/_posto_semana.html:17.
- (2) Uma pessoa, posto 527, em 25/12. Dias e minutos [nao medido]. app/docs/BACKLOG.md:3044.
- (3–5) Caso individual para a lista ao DP, com aviso simples pela tela existente. Cruza a Gestão de campo. Zero voltas independentes. Alterar escala ou vínculo exige `!`. app/docs/LEIS.md:124; CLAUDE.md:193-195.

**6 — JA FAZ.**

- (0–1) A presença nos dois postos é correta pela pergunta semanal: entra quem pertenceu ao posto em algum dia. A grade percorre todas as células da pessoa, o que pode produzir atribuição indevida de dias aos postos. app/escala/services/semana_do_posto.py:58-86,137-167.
- (2) Duplicação indevida de dias [nao medido]. Sonda mínima: trocas intrassemanais e células, buracos e extras exibidos fora da vigência do posto.
- (3–5) Fecha o item literal sobre presença nos dois postos. Se comprovada atribuição errada de dias, será fatia da Gestão, coordenada com DIA e HAIKU, pois a grade alimenta outros consumidores. Zero voltas agora. app/escala/services/semana_do_posto.py:109-124,201-257; app/api/views_mensageria.py:2136-2153.

**7 — FECHAR.**

- (0–1) A busca ainda preserva acentos. O filtro comum transforma o texto em maiúsculas. app/core/views_painel_campo.py:77-105; app/core/filtro.py:84-85,200-204.
- (2) [nao medido]. Sonda mínima: buscas reais com falso negativo exclusivamente por diacrítico.
- (3–5) Sem caso demonstrado, fecha. Se reaparecer, cura pelo filtro existente, coordenada com a Gestão. Zero voltas. CLAUDE.md:261-276.

**8 — FECHAR.**

- (0–1) A divergência existe no código. A tabela verifica latitude, enquanto a gaveta verifica latitude e longitude. app/templates/colaboradores/partials/_postos_tabela.html:23; app/templates/colaboradores/partials/painel_posto.html:110.
- (2) [nao medido]. Sonda mínima: postos com coordenadas parciais ou zero que recebem exibições diferentes. app/colaboradores/models.py:264-265.
- (3–5) Sem dano demonstrado, fecha. Eventual cura pertence à Gestão de campo. Zero voltas.

**9 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) Existe teste de fechamento durante gravação seguido de abertura de outro posto. Falta provar a resposta com a gaveta permanecendo fechada e o clique Abrir da equipe. app/core/tests/test_smoke_gaveta_do_posto.py:155-175,271-283; app/templates/colaboradores/partials/painel_posto.html:61.
- (2) [nao medido]. Sonda mínima: fechamentos durante POST e falhas de abertura da ficha.
- (3–5) O teste da resposta tardia acompanha a cura do 2. Abrir já está ligado à porta existente. Sem obra separada de cobertura. Uma volta conjunta. app/templates/core/_drawer_generico.html:95.

**Teto da dona:** uma volta proposta para 2, 3, 4 e o RED pertinente do 9. Sem mudança de motor, gravado exportado ou dados de escala e vínculo. CLAUDE.md:193-195,277-283.

## 3. UI-PILULA-HE-CENTRAL-UMA-SO-SALDO

Obra-mãe fechada em 25/12 às 20:00. Saldo aberto. Na medida original, as seis linhas somavam os 1.686 dias da pílula. Esse número prova a soma da obra-mãe. app/docs/BACKLOG.md:3046-3047.

**1 — JA FAZ.**

- (0–1) O nome da empresa já utiliza `white-space:normal` e `overflow-wrap:anywhere`. O teste existente não comprova especificamente a quebra. app/templates/chamados/partials/_he_da_central.html:17; app/chamados/tests/test_atalho_he_na_central.py:611-612.
- (2) [nao medido]. Sonda mínima: nome longo em largura de 500 px.
- (3–5) Funcionalidade existente. Fecha a sobra de cobertura sem dano demonstrado. Zero voltas, sem cruzamento necessário.

**2 — FATIA DE CENTRAL-DE-ACAO-GAVETA.**

- (0–1) O cabeçalho sticky da tabela possui `z-index:2`, acima do topo da gaveta. A sobreposição registrada tem origem no componente comum. app/static/css/hasner-ponto.css:433-436; app/templates/core/_drawer_generico.html:4-7.
- (2) Incidência [nao medido]. Sonda mínima: gaveta rolada em viewport baixa, com teste de clique no X. [nao verificado]
- (3–5) Cruza Resolver e Gestão de campo pela gaveta compartilhada. Uma volta proposta na dona, condicionada ao recorte que autorize essa alteração comum. app/templates/chamados/resolver.html:48; app/templates/colaboradores/partials/_gaveta_posto_script.html:28; app/docs/CORTES.md:2054.

**3 — OBRA.**

- (0–1) O título continua sujeito a `table-layout:fixed`, `nowrap` e reticências. app/templates/chamados/partials/_he_da_central.html:9; app/static/css/hasner-ponto.css:411-428.
- (2) Recorte demonstrado a 500 px no saldo de 25/12. Pessoas afetadas [nao medido]. Sonda mínima: geometria e visibilidade do título nessa largura. app/docs/BACKLOG.md:3047.
- (3–5) Cura local no cabeçalho da própria gaveta HE. Uma volta, sem alterar CSS comum, contador ou juiz da Resolver. app/templates/chamados/partials/_he_da_central.html:9,17.

**4 — FECHAR.**

- (0–1) A frase existe no rodapé. Os testes já verificam total e travessão. Falta a prova específica da frase. app/templates/chamados/partials/_he_da_central.html:24; app/chamados/tests/test_atalho_he_na_central.py:350-377.
- (2) Dano [nao medido]. Sonda mínima: render com retrato ausente e empresa zerada.
- (3–5) Fecha a dívida de cobertura. Zero voltas, sem cruzamento necessário.

**5 — FECHAR.**

- (0–1) Ocultar a pílula quando o contador falha é expressamente autorizado. A exceção não é registrada nesse caminho, embora exista logger no módulo. app/docs/CORTES.md:1929; app/chamados/views.py:28,848-855.
- (2) [nao medido]. Sonda mínima: frequência das exceções do contador da Central.
- (3–5) Fecha sem falha real demonstrada. Uma futura alteração do leitor comum cruzaria Resolver. Zero voltas. app/chamados/views_resolver.py:15,93,116.

**6 — FECHAR.**

- (0–1) Comentário impreciso permanece. O fallback para rota ainda indisponível existe e possui teste. app/templates/chamados/painel_gestao.html:108-126; app/chamados/tests/test_atalho_he_na_central.py:388-400.
- (2) [nao medido]. Sonda mínima: processo com rota antiga e molde novo.
- (3–5) Fecha o comentário sem consequência funcional demonstrada. Zero voltas.

**7 — FECHAR.**

- (0–1) A pílula é calculada na renderização da Central. A gaveta consulta o leitor novamente ao abrir. app/chamados/views.py:843-855,875-881.
- (2) [nao medido]. Sonda mínima: comparar pílula e gaveta reaberta após decisão, antes do F5.
- (3–5) Existe releitura pela gaveta. O leitor é compartilhado com Resolver e a GAVETA viva já contempla atualização dos seus próprios números. Zero voltas para a Central. app/chamados/views_resolver.py:93,116; app/docs/CORTES.md:2049,2054.

## 4. REGISTRO-LIMPO — exclusivamente o saldo

O gerador que preserva texto manual consta no ar desde 24/12, em bb028cc27. O saldo permanece registrado em obra em curso. app/docs/BACKLOG.md:2949.

**B1 — FECHAR.**

- (0–1) Campo com quebra pode gerar linha técnica inválida e provocar recusa na geração seguinte. O gerador recusa fronteira inconclusiva antes de gravar. bin/gerar_backlog.py:167-170,192-196.
- (2) Laudo de 24/12: zero campos com quebra em 67.175 itens de 255 versões do registro. Referência em app/docs/BACKLOG.md:2949.
- (3–5) A recusa existente protege o documento. Zero voltas e sem cruzamento com as obras de produto.

**B2 — FECHAR.**

- (0–1) Uma linha manual que imite exatamente um sítio pode ser tomada como parte da região técnica. O gerador valida forma, identidade e contagem, sem conhecer a autoria da linha. bin/gerar_backlog.py:107,125-134.
- (2) Laudo de 24/12: 1.310 commits, 560 linhas técnicas distintas, zero produtor manual. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Contraexemplo apenas em memória segundo o laudo. Fecha, zero voltas. Instrumento sem cruzamento de produto.

**B3 — FECHAR.**

- (0–1) A guarda rejeita cabeçalho ou sítio técnico excedente na cauda. O diagnóstico geral não informa a linha. bin/gerar_backlog.py:136-137,194-196.
- (2) Laudo de 24/12: zero linhas com forma de sítio ou cabeçalho técnico fora da região. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Recusa existente suficiente para o saldo medido. Zero voltas, sem cruzamento de produto.

**F1 — FECHAR.**

- (0–1) Famílias diferentes com as mesmas quatro letras iniciais podem gerar IDs iguais. A fórmula continua presente. bin/gerar_backlog.py:127,166.
- (2) Laudo de 24/12: zero prefixos repetidos. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem ocorrência. Zero voltas, sem cruzamento de produto.

**F2 — FECHAR.**

- (0–1) Impressão e pergunta escapam barra vertical, mas o arquivo é interpolado diretamente e a crase permanece sem tratamento específico. bin/gerar_backlog.py:167-170.
- (2) Laudo de 24/12: zero ocorrências. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem dano demonstrado. Zero voltas, sem cruzamento de produto.

**F3 — FECHAR.**

- (0–1) Leitores ainda encontram marcadores por trecho de texto. Na cópia, os marcadores estruturais estão nas linhas esperadas. bin/hook_stop_fila1.py:270-274,389-390; bin/gerar_backlog_topo.py:13-16; app/docs/BACKLOG.md:729,3063.
- (2) Dano histórico [nao medido]. Sonda mínima: ocorrências não estruturais e diferença de veredito dos leitores.
- (3–5) Fecha pela ausência de conflito demonstrado. Se reaparecer, seguirá o rito próprio da pétrea, pois alcança `hook_stop_fila1.py`. Zero voltas. CLAUDE.md:344-358; bin/codex_pergunta.sh:345.

**N1 — JA FAZ.**

- (0–1) As quatro guardas existem: marcador único, soma do total, ID do sítio e contagem por portão. bin/gerar_backlog.py:81,97,128,133.
- (2) Laudo de 24/12: quatro mutantes sobreviveram aos cinco casos. Dano ao registro [nao verificado]. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Código correto, saldo de cobertura. Fecha a abertura independente. Zero voltas. Os casos futuros cabem no selo existente. bin/tests/test_prompt_virou_item.sh:167-238.

**N2 — FECHAR.**

- (0–1) O atualizador aceita ID técnico. As seis posições resultantes do `split('|')` passam pela guarda e a posição 3 é sobrescrita. O gerador seguinte restaura a linha proveniente do registro. bin/backlog_estado.py:33-59; bin/gerar_backlog.py:162-170.
- (2) Laudo de 24/12: zero uso histórico. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem produtor real demonstrado. Eventual cura seria recusar ID técnico na própria porta. Zero voltas, sem cruzamento de produto.

Nenhum item deste saldo exige tocar motor, competência exportada, escala ou vínculo. Os sítios examinados são os instrumentos de publicação e leitura do BACKLOG. bin/gerar_backlog.py:141-204; bin/backlog_estado.py:25-68.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| PWA · 3042 | G1 | **OBRA** | Texto excede espaço útil medido. | app/templates/core/dashboard_colaborador_v2.html:38 |
| PWA · 3042 | M24 | JA FAZ | Medida registrada em 26/12. | app/docs/CORTES.md:1898 |
| PWA · 3042 | S1 | FECHAR | Lacuna de selo sem produtor. | app/ponto/tests/test_l030_forma_js.py:42 |
| PWA · 3042 | S2 | FECHAR | Confirmação alternativa sem produtor. | app/ponto/tests/test_l030_forma_js.py:94 |
| PWA · 3042 | T1 | FECHAR | Porta fora do aval, sem dano medido. | app/templates/ponto/triagem/apto.html:88 |
| PWA · 3042 | C1 | ESPERA ! | Smoke reservado ao Ronald. | app/docs/CORTES.md:1898 |
| PWA · 3042 | N1 | FECHAR | Zero casos nas 51 pessoas. | app/docs/BACKLOG.md:3042 |
| CAMPO · 3044 | 1 | FECHAR | Posto inativo, zero casos. | app/colaboradores/views.py:796 |
| CAMPO · 3044 | 2 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Recusa fica invisível após fechamento. | app/templates/colaboradores/partials/_gaveta_posto_script.html:170 |
| CAMPO · 3044 | 3 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Resposta antiga pode sobrescrever tabela. | app/templates/colaboradores/partials/_gaveta_posto_script.html:241 |
| CAMPO · 3044 | 4 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Aviso existente comporta termo insuficiente. | app/core/busca.py:56 |
| CAMPO · 3044 | 5 | LISTA AO DP | Uma pessoa com escala indeterminada. | app/docs/BACKLOG.md:3044 |
| CAMPO · 3044 | 6 | JA FAZ | Grade semanal inclui os postos vigentes. | app/escala/services/semana_do_posto.py:58 |
| CAMPO · 3044 | 7 | FECHAR | Falso negativo por acento sem caso medido. | app/core/filtro.py:200 |
| CAMPO · 3044 | 8 | FECHAR | GPS parcial sem dano demonstrado. | app/templates/colaboradores/partials/_postos_tabela.html:23 |
| CAMPO · 3044 | 9 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | RED acompanha correção da resposta tardia. | app/core/tests/test_smoke_gaveta_do_posto.py:155 |
| HE · 3047 | 1 | JA FAZ | Quebra do nome já implementada. | app/templates/chamados/partials/_he_da_central.html:17 |
| HE · 3047 | 2 | FATIA DE CENTRAL-DE-ACAO-GAVETA | Cabeçalho sobrepõe topo compartilhado. | app/static/css/hasner-ponto.css:433 |
| HE · 3047 | 3 | **OBRA** | Título truncado a 500 px. | app/templates/chamados/partials/_he_da_central.html:9 |
| HE · 3047 | 4 | FECHAR | Rodapé existente, lacuna de cobertura. | app/templates/chamados/partials/_he_da_central.html:24 |
| HE · 3047 | 5 | FECHAR | Ocultaç

[truncado em 20000 de 23282 caracteres]

## 26/12 15:50 · sessao 1a1995234ac0 · ENTRADA-LOTE7-2612 · leitura · origem=Code

RESUMO: achado | proximo: CHAMADOS-NAO-LIDO-FORA-DA-TELA, estratificar os 272 chamados e preparar RED | onde: app/docs/BACKLOG.md:3040

## 1. FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU

### Remarcação

- **(0)** Viva desde 24/12. O painel deixou de apresentar atos cuja autoria não consegue comprovar. O escritor continua errado. `app/docs/BACKLOG.md:3037`, `app/core/atos_de_gestao.py:491-505`.
- **(1)** Não faz certo. A view não passa o usuário que remarcou. O espelhamento usa `agendado_por` como autor das novas ausências e da auditoria. `app/ferias/views.py:744`, `app/ferias/services.py:711-762`, `app/ponto/services/ausencia.py:759-767,1649`. Contraria L-007. `app/docs/LEIS.md:65`.
- **(2)** Em 24/12, 33 linhas posteriores ao agendamento em 120 dias, duas em 12/2026. Autores efetivamente divergentes, pessoas distintas e minutos [nao medido]. Sonda mínima: confrontar os dias derivados com atos contemporâneos de remarcação e contar pessoas por competência. `app/docs/BACKLOG.md:3037`.
- **(3)** LISTA AO DP para conferir os 33 registros. A medida disponível ainda não caracteriza o alcance do defeito por pessoa. `CLAUDE.md:264-272`.
- **(4)** HAIKU usa os leitores de férias. A cura da autoria pode preservar esses leitores. O painel já protege sua apresentação. `app/docs/CORTES.md:1813-1817,2101,2111`.
- **(5)** Teto atual zero. Se a medida justificar construção, uma volta exclusivamente para autoria prospectiva. Motor, escala, vínculo e gravado exportado fora do escopo. `CLAUDE.md:193-196,277-284`.

### Cancelamento comum

- **(0)-(1)** Vivo. A view chama o cancelamento sem passar o autor e o serviço cancela sem trilha equivalente à das outras ações administrativas. `app/ferias/views.py:357`, `app/ferias/services.py:661-674`.
- **(2)** [nao medido]. Sonda mínima: contar cancelamentos sem registro de ator e identificar pessoas afetadas. `app/ferias/services.py:661-674`.
- **(3)** FECHAR esta entrada por ausência de caso produtivo demonstrado. `CLAUDE.md:260-272`.
- **(4)-(5)** Nenhuma edição necessária nesta entrada. Teto zero, sem `!`. `CLAUDE.md:193-196,273-284`.

### Cancelamento em lote

- **(0)-(1)** JA FAZ autoria. A view passa `request.user`, o serviço registra o usuário e o lote em `obs`, e a rejeição das ausências registra o ator da operação. `app/ferias/views.py:618`, `app/ferias/services.py:701-706`, `app/ponto/services/ausencia.py:1764-1772`.
- **(2)** [nao medido]. Sonda mínima: conferir a correspondência entre usuário, lote e trilha das ausências canceladas.
- **(3)** JA FAZ o registro de quem cancelou. Dano decorrente da ausência de um ato agregado de férias [nao verificado].
- **(4)-(5)** Teto zero, sem edição ou `!`. `CLAUDE.md:260-284`.

O corte das 20:50 proibiu tocar o escritor naquela volta do painel. `app/docs/CORTES.md:1817`.

## 2. APP-MENSAGENS-AVISOS-SALDO

### V1 — Pergunta sem dia

- **(0)-(1)** Saldo aberto, comportamento deliberado. O juiz retorna dia nulo para conversa e o formulário apresenta a data quando existente. Há teste desse percurso. `app/docs/BACKLOG.md:3039`, `app/chamados/juizes.py:346-350`, `app/templates/chamados/partials/_formulario_pergunta.html:17-22`, `app/chamados/tests/test_avisos.py:154-164`.
- **(2)** Zero casos em 25/12. `app/docs/BACKLOG.md:3039`.
- **(3)** JA FAZ.
- **(4)-(5)** Alterar a preparação do formulário cruzaria `fio.py`, da CENTRAL-DE-ACAO-GAVETA/LISTA. Teto zero, sem `!`. `app/chamados/services/fio.py:545-558`, `CLAUDE.md:273-284`.

### F2 — Férias recusadas aparecem como marcadas

- **(0)-(1)** Saldo aberto. A recusa altera a confirmação, mantendo o agendamento. O DP recebe aviso para revisão e dispõe de porta administrativa. `app/ferias/models.py:296-327`, `app/ferias/services.py:912-930`, `app/ferias/views.py:983-1016`.
- **(2)** Zero casos em 25/12. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR pela saída administrativa existente. Avisos lê os agendamentos. `app/chamados/views.py:665-668`.
- **(4)-(5)** Teto zero, sem alteração do escritor ou juiz de férias, sem `!`. `CLAUDE.md:260-284`.

### F7 — Projeção adicional em Chamados

- **(0)-(1)** Vivo. Chamados monta o fio e depois consulta `projecao_do_app` para mostrar quantos Avisos aguardam resposta. A projeção também calcula outros dados. `app/chamados/views.py:688,715-716`, `app/chamados/services/pergunta_no_app.py:131-162`.
- **(2)** Mediana de 26 ms em 25/12. Pessoas afetadas e latência total [nao medido]. Sonda mínima: medir p50 e p95 da projeção e da requisição completa. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR. O contador é exigido pelo corte e o custo medido veio sem dano demonstrado. `app/docs/CORTES.md:1873-1875`.
- **(4)-(5)** Uma consolidação dentro de `fio.py` cruzaria a CENTRAL-DE-ACAO-GAVETA/LISTA. Teto zero, sem `!`. `CLAUDE.md:273-284`.

### F8 — Paginação de Avisos

- **(0)** Absorvido pela PWA-TELA-PRINCIPAL-COMO-A-35, entregue em 25/12, `9fca33527`. `app/docs/BACKLOG.md:3041`.
- **(1)** Abre de 20 em 20 e preserva a quantidade aberta ao responder. `app/chamados/views.py:625-664,1357-1360`, `app/chamados/tests/test_avisos_em_partes.py:34-49`.
- **(2)** Em 25/12, maior página passou de 1.791 KB para 174 KB. `app/docs/BACKLOG.md:3039`.
- **(3)-(5)** JA FAZ. Teto zero, sem cruzamento necessário ou `!`. `app/docs/CORTES.md:1895`, `CLAUDE.md:260-284`.

### N1 — Sessão expirada

- **(0)-(1)** Vivo. O formulário envia a origem pelo POST. O retorno por GET leva a Chamados. O percurso completo de sessão expirada no dispositivo [nao verificado]. `app/templates/chamados/partials/_formulario_pergunta.html:12`, `app/chamados/views.py:1348-1358`.
- **(2)** [nao medido]. Sonda mínima: contar respostas iniciadas em Avisos com sessão expirada e destinos após autenticação.
- **(3)** FECHAR esta entrada sem dano produtivo comprovado. Chamados oferece acesso a Avisos. `app/templates/chamados/meu_atendimento.html:53-54`.
- **(4)-(5)** Uma correção localizada no destino HTTP dispensaria mudança de juiz. Teto atual zero, sem `!`. `CLAUDE.md:260-284`.

### V3 — Dublê do navegador

- **(0)-(1)** Vivo no teste. O dublê fornece `data_evento`, enquanto o formulário consome `dia_da_pergunta`. A produção prepara o atributo correto. `app/core/tests/test_tela_do_colab_navegador_chromium.py:43-50`, `app/chamados/services/fio.py:545-558`.
- **(2)** [nao medido]. Sonda mínima: comparar o HTML do dublê com o renderizado pela rota real.
- **(3)** FECHAR como obra independente. O percurso real possui teste de dia e conversa. `app/chamados/tests/test_avisos.py:154-164`.
- **(4)-(5)** Uma correção do dublê dispensa editar `fio.py`. Teto zero, sem `!`. `CLAUDE.md:260-284`.

### V4 — Usuário sem colaborador e cache

- **(0)-(1)** Saldo de cobertura. Usuário sem colaborador volta ao dashboard, e página de Avisos renderizada recebe `no-store` e `Pragma: no-cache`. `app/chamados/views.py:642-645,670-671`.
- **(2)** [nao medido]. Sonda mínima: GET com e sem colaborador, conferindo destino e cabeçalhos.
- **(3)-(5)** JA FAZ. Teto zero, sem cruzamento necessário ou `!`. `CLAUDE.md:260-284`.

### O18 — Correção de resposta sem cartão

- **(0)-(1)** Lacuna viva de interface. Avisos apresenta pendentes, enquanto respostas ainda vivas seguem ao histórico. A porta existente aceita corrigir pergunta própria viva. `app/chamados/views.py:652,1350-1394`, `app/chamados/services/pergunta_no_app.py:116-128`.
- **(2)** [nao medido]. Sonda mínima: contar respostas por Avisos sem cartão, ainda corrigíveis, com tentativa de correção ou pedido ao DP.
- **(3)** FECHAR esta entrada. Existe porta administrativa sujeita às guardas atuais. Ocorrência produtiva [nao verificado]. `app/chamados/services/acoes_disputa.py:367-450`.
- **(4)-(5)** Alterar `fio.py` ou `acoes_disputa.py` cruzaria a CENTRAL-DE-ACAO-GAVETA/LISTA. Teto atual zero. `CLAUDE.md:273-284`.

### Cinco consultas adicionais por pergunta

- **(0)-(1)** Saldo vivo. O C6 consulta `classificar_falta` quando falta veredito conclusivo. Existe alimentação opcional em lote. A atribuição exata das cinco consultas [nao verificado]. `app/chamados/juizes.py:1650-1676`, `app/escala/servico_jornada.py:280-290`.
- **(2)** Em 25/12, cinco consultas adicionais por pergunta, oito pessoas. Latência e minutos [nao medido]. Sonda mínima: perfil SQL de perguntas com e sem veredito, preservando a identidade das decisões. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR a otimização independente pelo alcance inferior a dez pessoas e ausência de dinheiro errado exportado demonstrado. `CLAUDE.md:265-272`.
- **(4)-(5)** Mudança no julgamento da jornada cruzaria a DIA-DA-BATIDA-JUIZ-UNICO. Teto zero, sem tocar o juiz. `app/chamados/juizes.py:1668-1676`, `CLAUDE.md:273-284`.

## 3. CHAMADOS-NAO-LIDO-FORA-DA-TELA

- **(0)** Vivo, registrado em 25/12. O corte deixou o ícone sem número expressamente por esse defeito. `app/docs/BACKLOG.md:3040`, `app/docs/CORTES.md:1874,1880`.
- **(1)** Há duas populações diferentes. `projecao_do_app` conta chamados vivos com mensagem não lida do DP. A lista do colaborador passa pelo juiz que recorta competência, arquivados e módulos internos. `app/chamados/services/pergunta_no_app.py:145-150`, `app/chamados/services/janela_colab.py:49-76`, `app/chamados/services/fio.py:574-592`.
- **(2)** Em 25/12, 272 dos 430 chamados com mensagem não lida estavam fora da tela, afetando 194 pessoas. Distribuição por causa da exclusão [nao medido]. `app/docs/BACKLOG.md:3040`.
- **(3)** OBRA aproveitando a gaveta Arquivados. Ela já permite buscar chamados fora da lista, mas apresenta até 50 registros, sem filtro de não lidos. A porta de marcar leitura já existe. `app/chamados/views_arquivar.py:197-220`, `app/templates/chamados/partials/_meus_arquivados.html:19-38`, `app/chamados/views.py:1245-1267`.
- **(4)** A cura proposta utiliza o juiz atual da visibilidade e a gaveta existente. Dispensa editar `fio.py`, a Resolver e `colaboradores/views.py`. Este último consome a projeção, cujo contrato deve ser preservado. `app/chamados/services/fio.py:586-592`, `app/colaboradores/views.py:1169-1170`.
- **(5)** Teto proposto de duas voltas. Escopo de leitura, apresentação e carimbo de mensagem lida. Sem motor, escala, vínculo ou competência exportada. `CLAUDE.md:193-196,277-284`, `app/chamados/services/nota.py:126-133`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Remarcar | LISTA AO DP | Autor incorreto, alcance por pessoa ainda desconhecido | `app/ponto/services/ausencia.py:1649` |
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Cancelar comum | FECHAR | Lacuna de trilha sem caso produtivo medido | `app/ferias/services.py:661` |
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Cancelar lote | JA FAZ | Usuário e lote registrados | `app/ferias/services.py:701` |
| APP-MENSAGENS-AVISOS-SALDO | V1 | JA FAZ | Conversa pode não ter dia do turno | `app/chamados/juizes.py:346` |
| APP-MENSAGENS-AVISOS-SALDO | F2 | FECHAR | Recusa volta ao DP, zero casos | `app/ferias/views.py:1010` |
| APP-MENSAGENS-AVISOS-SALDO | F7 | FECHAR | Custo medido sem dano demonstrado | `app/docs/BACKLOG.md:3039` |
| APP-MENSAGENS-AVISOS-SALDO | F8 | JA FAZ | Paginação entregue em 25/12 | `app/docs/BACKLOG.md:3041` |
| APP-MENSAGENS-AVISOS-SALDO | N1 | FECHAR | Ocorrência produtiva não demonstrada | `app/chamados/views.py:1355` |
| APP-MENSAGENS-AVISOS-SALDO | V3 | FECHAR | Divergência restrita ao dublê do teste | `app/core/tests/test_tela_do_colab_navegador_chromium.py:43` |
| APP-MENSAGENS-AVISOS-SALDO | V4 | JA FAZ | Redirecionamento e proteção de cache implementados | `app/chamados/views.py:642,670` |
| APP-MENSAGENS-AVISOS-SALDO | O18 | FECHAR | Lacuna de interface sem ocorrência produtiva medida | `app/chamados/views.py:1350` |
| APP-MENSAGENS-AVISOS-SALDO | +5 consultas | FECHAR | Oito pessoas, dano financeiro não demonstrado | `app/docs/BACKLOG.md:3039` |
| CHAMADOS-NAO-LIDO-FORA-DA-TELA | Não lidos | OBRA | 194 pessoas, gaveta existente permite cura localizada | `app/docs/BACKLOG.md:3040` |

## Pedido do construtor — CHAMADOS-NAO-LIDO-FORA-DA-TELA

**CASO-DE-ORIGEM**

Em 25/12, 272 chamados com mensagem não lida estavam fora da lista, afetando 194 pessoas. Pessoa e chamado individual de origem [nao verificado]. `app/docs/BACKLOG.md:3040`.

**ARQUIVOS**

- `app/chamados/services/pergunta_no_app.py:131-162`
- `app/chamados/views.py:677-748,1245-1267`
- `app/chamados/views_arquivar.py:197-220`
- `app/templates/chamados/meu_atendimento.html:45`
- `app/templates/chamados/partials/_meus_arquivados.html:19-38`
- `app/api/painel_do_app.py:50`
- `app/templates/core/dashboard_colaborador_v2.html:82`

**decisoes**

1. Estratificar os não lidos pela fonte atual e pelo juiz de visibilidade. Separar competência, arquivamento e módulos internos. `app/chamados/services/pergunta_no_app.py:145-150`, `app/chamados/services/janela_colab.py:49-76`.
2. Dar acesso direto às mensagens não lidas elegíveis pela gaveta existente, reutilizando o critério da projeção. L-001 e L-002. `app/docs/LEIS.md:59-60`.
3. Registrar leitura pela porta existente quando a mensagem for apresentada ao colaborador. `app/chamados/services/nota.py:126-133`.
4. Restabelecer o número de Chamados somente após provar que todos os chamados contabilizados têm saída de leitura e que o número pode chegar a zero. `app/docs/CORTES.md:1874,1880`.

**RED**

Criar teste com colaborador que possua chamado vivo de competência anterior, fora da lista principal, com mensagem não lida do DP. Exigir acesso direto pela gaveta, leitura efetiva e redução da contagem. [nao verificado]

Cai hoje porque a gaveta não oferece seleção por não lidos e o ícone não apresenta a contagem. `app/chamados/views_arquivar.py:207-219`, `app/api/painel_do_app.py:50`. Teste executado [nao verificado].

**leitores**

`projecao_do_app`, `chamados_visiveis_colab`, `meus_arquivados`. Preservar o contrato consumido pelo painel do colaborador. `app/chamados/services/pergunta_no_app.py:131`, `app/chamados/services/janela_colab.py:49`, `app/chamados/views_arquivar.py:197`, `app/colaboradores/views.py:1169`.

**escritores**

Exclusivamente a porta existente de leitura de mensagens, `nota.marcar_lidas`. `app/chamados/services/nota.py:126`.

**perguntas de lei (numero)**

1. L-002 — Mesma autoridade para contador e acesso às mensagens. Respondida. `app/docs/LEIS.md:60`.
2. L-007 — Preservar escritor único do carimbo de leitura. Respondida. `app/docs/LEIS.md:65`.
3. L-117 — Se a estratificação revelar mensagens internas cuja inclinação à leitura pelo colaborador exija mudar a regra vigente, formular pergunta específica antes de construir essa parte. Alcance dessa classe [nao verificado]. `app/chamados/services/janela_colab.py:16-37`, `app/docs/LEIS.md:140`.

**PROIBIDO**

Criar contador paralelo, marcar mensagens invisíveis como lidas, ampliar permissões, alterar as chaves legadas de `/api/me/`, modificar o juiz da janela, tocar os arquivos das obras vivas ou modificar motor, folha exportada, escala e vínculo. `app/docs/CORTES.md:1881`, `app/docs/LEIS.md:59-65`, `CLAUDE.md:193-196`.

**TETO**

Duas voltas propostas. A primeira começa pelo dossiê da estratificação e pelo RED. Se a segunda não provar acesso e contagem coerentes, encerra pela entrada de obra. `CLAUDE.md:277-284`.

---

Leitura limitada à cópia e ao dado fornecido. Conferência independente do hash, logs integrais e estado atual de produção [nao verificado].

## 26/12 15:49 · sessao e05896067b1c · - · - · origem=Ronald (tmux)

**PWA-TELA-PRINCIPAL-COMO-A-35-SALDO** — obra-mãe pousada em 25/12, saldo aberto. [BACKLOG.md:3041-3042]. Regem o saldo CLAUDE.md:255-283, LEIS.md:78 e CORTES.md:1888-1898.

| Item | Saída | Motivo |
|---|---|---|
| G1 | OBRA | Texto medido excede espaço útil do círculo. |
| M24 | JA FAZ | Anexo registra medida concluída em 26/12. |
| S1 | FECHAR | Lacuna de selo sem produtor demonstrado na tela. |
| S2 | FECHAR | Lacuna de selo sem produtor demonstrado na tela. |
| T1 | FECHAR | Terceira tela fora do aval, sem dano medido. |
| C1 | ESPERA ! | Ronald decide pelo smoke ainda pendente. |
| N1 | FECHAR | Zero casos em produção, incompatibilidade hipotética. |

**G1.** Continua vivo. O texto vem corretamente do servidor (`app/core/views.py:250-252`, `app/ponto/services/tela_de_bater.py:29-33`), mas o círculo de 132 px tem texto de 15 px sem largura máxima (`app/templates/core/dashboard_colaborador_v2.html:31-38`). Medida de 25/12: 125 px contra aproximadamente 112; pessoas afetadas [nao medido]. Sonda mínima: aberturas durante intervalo e geometria nas duas cascas. Cura CSS local, sem juiz novo ou cruzamento de arquivos das obras vivas. Teto proposto: uma volta, sem motor, competência exportada, escala ou vínculo.

**M24.** Dado x_1 registra 26/12, 69 batidas de 35 pessoas, zero sem foto e zero atrasadas. Comparativo anterior e pares abaixo de 20 minutos [nao verificado]. O rito original pede esses dados (`CORTES.md:1898`), e o BACKLOG da cópia ainda registra saldo (`app/docs/BACKLOG.md:3042`). Nenhuma construção, zero voltas.

**S1.** `so_le` descarta nomes iniciados por aspas do conjunto de identificadores e só proíbe crase/escape (`app/ponto/tests/test_l030_forma_js.py:42-49`), deixando a leitura por aspas escapar. O fluxo atual lê última batida, tipo e tempo (`app/templates/ponto/bater_ponto_v2.html:349-366`). Nenhum produtor segundo o saldo (`BACKLOG.md:3042`), dano [nao medido]. Sonda mínima: ler handlers e verificar mutante de acesso por nome literal. Zero voltas.

**S2.** O tokenizador extrai scripts e descarta aspas na conferência de confirmações (`app/ponto/tests/test_l030_forma_js.py:12-18,94-100`), deixando escapar acesso por colchetes e onclick. Mutantes diretos existentes `:181-225`. Dano [nao medido], sonda mínima por mutante e busca de handlers reais. Sem mudança de juiz ou obra viva, zero voltas.

**T1.** Rota e notificação reais no código (`app/ponto/urls.py:12`, `app/static/sw.js:125`). A triagem fornece `botao` e `pergunta_antes` pelos juízes oficiais (`app/ponto/services/triagem_batida.py:197-208`), porém o molde usa `turno_aberto` para escolher o tipo e rótulo (`app/templates/ponto/triagem/apto.html:88-104`), e `handleBatida` vai ao GPS/POST ou fila sem a pergunta (`:210-238`). Dano [nao medido]. Sonda mínima: acessos da notificação e casos de intervalo/repetição. Eventual alteração do tipo ou POST depende das obras DIA/PILHA se alcançar seus juízes e porta, e o corte anterior proíbe modificar tipo/envio (`CORTES.md:1897`). Fecha a presente entrada, zero voltas.

**C1.** Alvos usam `hx-btn-sm` (`app/templates/core/_dialogo.html:130-135`), cuja classe tem padding de 3 px por 8 px e fonte de 11 px (`app/static/css/hasner-ponto.css:389`). Dimensões reais e dano [nao medido]. Sonda mínima: clique Sim/Não no celular conforme o smoke reservado a Ronald (`CORTES.md:1898`, `BACKLOG.md:3041`). Zero voltas antes dessa decisão.

**N1.** Zero casos entre 51 pessoas de 18 a 25/12 (`BACKLOG.md:3042`). Caixa usa `inset:0` (`app/templates/core/_dialogo.html:112-114`). `getClientRects().length` confere existência da caixa, não a posição visível, e o botão fica desabilitado durante a promessa (`app/templates/ponto/bater_ponto_v2.html:359-381`). O mecanismo da falha é demonstrável pelo código, dano em produção [nao verificado]. Sonda mínima: navegador simulando ausência de inset, posição da caixa, clique e botão destravado; identificar a ocorrência em UA reais. Se o risco lógico for aceito como dano provado pela L-030, cabe uma linha CSS na mesma fatia G1, com teste no navegador. Minha classificação, pelo requisito de fechar sem caso e dano efetivo provado, é FECHAR.

### Pedido de construtor G1

**CASO-DE-ORIGEM**

Na PWA, durante o intervalo, “Volta do intervalo” ocupa 125 px onde a corda disponível do círculo mede aproximadamente 112 px (`app/docs/BACKLOG.md:3042`).

**ARQUIVOS**

`app/templates/core/dashboard_colaborador_v2.html:31-38`, teste de geometria em navegador usando infraestrutura `app/core/tests/test_smoke_chromium.py:76,80,104`.

**decisoes**

Restringir e centralizar o texto dentro do círculo. Preservar o rótulo fornecido por `botao_de_bater` (`app/ponto/services/tela_de_bater.py:29-33`).

**RED**

Renderizar as duas cascas no Chromium, com as três frases do botão, medir cada linha e exigir que fique dentro da corda do círculo com folga. Hoje o caso de intervalo excede o espaço medido, 125 contra ~112 px (`BACKLOG.md:3042`). Testes existentes verificam texto/cor, não geometria (`app/core/tests/test_botao_de_bater_pwa.py:191-206`).

**leitores**

`app/core/views.py:250-252`, interface do colaborador.

**escritores**

Nenhum escritor de domínio.

**perguntas de lei (numero)**

ENTRADA-DE-OBRA (1)-(5), L-030 e corte PWA-COMO-A-35-2512-1255 (`CLAUDE.md:255-283`, `LEIS.md:78`, `CORTES.md:1892-1898`).

**PROIBIDO**

Modificar tipo, juiz de turno, envio, foto, GPS, escala, vínculo, folha, motor ou competência exportada.

**TETO**

Uma volta, só geometria do texto e teste. [nao verificado]

_7175 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
