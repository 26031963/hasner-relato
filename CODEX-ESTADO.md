# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 23:56** · publicado em **27/12/2026 23:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 23:56 · sessao 22ea27553c53 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 5a3405aec720258fc172a8d1b2c97ab23220d5a4 | proximo: Ronald | onde: app/core/juizes.py:830

**Bloqueio B-R3 — regressão no registro de autoridades**

A volta eliminou o predicado próprio do cartão, mas deixou sua impressão antiga no registro de pendências. (app/templates/chamados/partials/_card_atendimento.html:53; app/core/juizes.py:830)

- Reprodução pela porta de produção: GET autenticado em `/api/mensageria/registros-pendentes/`. A família `tela` contabiliza uma pendência já curada. (app/api/urls.py:32; app/api/views_mensageria.py:1463-1475)
- Teste que falharia: `test_MORDE_pendente_curado_sai_da_lista`, pois a impressão registrada desapareceu do template. (app/core/tests/test_contract_juiz_tela.py:34-38)
- Classe distinta dos bloqueios de x_3. É regressão introduzida nesta volta. O princípio 7b exige a retirada do registro órfão no mesmo commit. (CLAUDE.md:167-173) [nao verificado]

**Conferência dos oito pontos**

1. **Bloqueio anterior fechado na classe.** GET, confirmação unitária e lote protegem a escrita contra falha na construção da resposta. O GET inclui a renderização na transação. (app/api/views.py:1180-1193; app/chamados/views.py:1253-1268)

2. **Transação do GET.**
   - A fotografia é preparada antes da transação. A trava abrange atualização, contagem restante e renderização. Escritas concorrentes nas mesmas notas podem esperar. Duração efetiva [nao verificado]. (app/api/views.py:1105-1193; app/chamados/services/nota.py:132-139)
   - A view reutiliza o renderizador e o tipo de mídia negociados. O teste exige uma única renderização JSON. O comportamento de `finalize_response`, dos cabeçalhos finais e da negociação HTML está [nao verificado]. (app/api/views.py:1188-1193; app/chamados/tests/test_chamado_interno_fatia2.py:259-263)
   - O middleware de mensagens de erro e o registro de chegada dos dois `/me/` conservam seus caminhos. (app/core/middleware.py:24-46; app/api/views.py:389; app/api/views_core.py:369)

3. **Número e alcance.** A seleção inclui antigos, arquivados e encerrados, com exclusão dos internos e de outros titulares. Os detalhes local e GLPI apresentam as notas locais e confirmam sua leitura. A pergunta vinculada a interno conserva sua porta própria. (app/chamados/services/pergunta_no_app.py:134-171; app/chamados/services/janela_colab.py:30-53; app/chamados/views.py:249-307,584-587; app/chamados/tests/test_chamado_interno_fatia2.py:358-452)

4. **Predicado único.** App, PWA, gaveta, abas e painel do colaborador convergem à seleção humana compartilhada. O contador administrativo continua contando mensagens do colaborador para o DP. (app/chamados/services/pergunta_no_app.py:134-171; app/chamados/services/fio.py:622-625; app/chamados/views_arquivar.py:209; app/core/views.py:253-256; app/colaboradores/views.py:1169-1170; app/chamados/services/painel.py:365-370)

5. **Compatibilidade.** Ambos os kernels entregam zero na chave legada e preservam a quantidade e o badge das perguntas pendentes. A PWA consulta primeiro a rede. Comportamento dos binários antigos e páginas efetivamente armazenadas em cache [nao verificado]. (app/api/views.py:329-374; app/api/views_core.py:311-356; app/static/sw.js:46-48)

6. **Gaveta.** Marcados sem limite, acima da busca. Histórico conserva filtro temporal e limite de 50, excluindo os marcados e incluindo os legados correntes. O volume de objetos, parâmetros SQL e HTML cresce com o universo. O teste compara quantidade de consultas com um e 53 marcados. Latência efetiva [nao verificado]. (app/chamados/views_arquivar.py:209-224; app/templates/chamados/partials/_meus_arquivados.html:8-42; app/chamados/tests/test_c3_meus_arquivados.py:85-108)

7. **Carimbos.** A atualização permanece restrita aos carimbos nulos. GET e detalhes recolhem os IDs da fotografia entregue. As confirmações POST recebem IDs do cliente, restringidos ao titular e à autoria DP/RH. Recebimento físico pelo usuário [nao verificado]. (app/chamados/services/nota.py:132-139; app/api/views.py:1119-1132,1181-1182; app/chamados/views.py:249-254,1240-1268)

8. **REDs.** As asserções correspondem aos defeitos pedidos. A-R2 e B-R3 também protegem comportamentos já corrigidos na base, enquanto a ausência do número posterior provoca a queda esperada na base. (app/chamados/tests/test_chamado_interno_fatia2.py:235-402)

**Fila 1 — dono Ronald**

- Alteração de fixture em `ponto/`, fora dos arquivos autorizados em x_5. Acrescenta `FollowupChamado` ao módulo simulado, sem alterar as asserções de domínio. A necessidade dessa exceção ao corte deve ficar registrada. (app/ponto/tests/test_resolver_passa_na_frente.py:173)

Identidade Git da cópia, execução independente dos testes e ocorrência dos casos em produção [nao verificado]. [nao verificado]

## 27/12 23:56 · sessao 2190ebbcc671 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit a1b70da80d134c59bc7caa745adb6146b5f6e8ec | proximo: volta do construtor | onde: app/templates/chamados/painel_gestao.html:393

**Bloqueios — PRINCIPIO do 7b, CLAUDE.md:166-172.**

1. **Lado ou empresa anteriores durante o HTMX.** Acender Cobrar e clicar em Resolver antes da resposta abre o lado anterior. O mesmo vale ao trocar empresa. O controle muda imediatamente, enquanto o link consulta o último parcial recebido. Contraria o corte. `app/templates/chamados/painel_gestao.html:185-190,396-402,495-515`; `app/docs/CORTES.md:2932`.
   - RED faltante em L2: atrasar a resposta HTMX e clicar na pílula durante a troca. O teste atual só examina parciais já instalados. `app/core/tests/test_setas_voltar_origem.py:120-154`.

2. **Regressão por ausência de `#filtros-efetivos`.** Expirar a sessão e disparar filtro que receba a página de login como parcial. A leitura de `.dataset` sobre `null` interrompe `aplicarFiltros` antes do contador e do tratamento das linhas. `app/chamados/views.py:830-831`; `app/core/views.py:45-77`; `app/templates/chamados/painel_gestao.html:272,396,423-459`.
   - RED faltante em L3: receber HTML sem o marcador e exigir que `aplicarFiltros` termine sem exceção. Reprodução no navegador [nao verificado].

3. **Espera presa quando a navegação é cancelada.** Clicar em Resolver, interromper o carregamento com Esc antes de sair da Central e tentar novamente. A pílula continua desabilitada. O único desligamento registrado depende de `pageshow`. `app/templates/chamados/painel_gestao.html:409-420`.
   - RED faltante em L2: cancelar a navegação e exigir que o segundo clique seja aceito. A sonda atual dispara `pageshow` artificialmente. `app/core/tests/test_setas_voltar_origem.py:120-131`. Reprodução real [nao verificado]. A dúvida bloqueia pelo `CLAUDE.md:172`.

**Conferência dos demais pontos**

- **Permissão:** predicado equivalente ao anterior, compartilhado literalmente. A Central exige gestor e a Resolver acrescenta `ver_saude_sistema`. A troca conserva o acesso. `app/chamados/views.py:47-54,832-857`; `app/chamados/views_resolver.py:40-43`; `app/colaboradores/mixins.py:315-325`.
- **Ida após HTMX concluído:** correta nos dois modos. O `href` é atualizado pelo parcial efetivo e pode ser aberto em outra aba. `app/templates/chamados/partials/_lista_chamados.html:2`; `app/templates/chamados/partials/_lista_resumo.html:4`; `app/templates/chamados/painel_gestao.html:393-420`.
- **Voltar pelo navegador:** `pageshow` libera a pílula quando o documento é restaurado. Em caso de recarga, a Central recebe a URL anterior à troca HTMX. Comportamento real do histórico [nao verificado]. `app/templates/chamados/painel_gestao.html:420,514`; `app/chamados/views.py:838-849`.
- **Volta pela seta Central:** preserva busca, urgência, estado, verbo, empresa, praça, colaborador, modo e página efetiva. `app/templates/chamados/painel_gestao.html:255,396-403`.
- **Envelope:** atravessa motivo, lado, ver todos, limpar, busca, próxima e anterior. A reconciliação do formulário conserva o campo oculto, protegido de substituição pelo capturador comum. `app/chamados/views_resolver.py:196-223,271-275,305-320`; `app/templates/chamados/resolver.html:40,109-111`; `app/templates/chamados/partials/_js_resolver.html:79-99,229-235`; `app/templates/core/_posicao_volta.html:56-58`.
- **Segurança:** destino externo recusado pela validação existente. Filtros são codificados na URL e os atributos novos usam escape do template. Não encontrei caminho de execução de HTML ou script pelo envelope. `app/core/respostas.py:51-71,80-121`; `app/templates/core/_voltar.html:6`; `app/templates/chamados/resolver.html:24,40`; `app/templates/chamados/painel_gestao.html:255-256,399-403`.
- **Assinatura e contagem:** o envelope fica fora de `busca`, `_vistas`, `_marco` e `_contados`. A seleção das pessoas antecede sua leitura. `app/chamados/views_resolver.py:269-291,305-324`.
- **Cascas e acessibilidade:** lista e resumo compartilham a pílula. A Central usa `base.html` fixamente e a Resolver usa `base_tpl`. O link é navegável por teclado e anuncia a espera. Experiência em celular e leitor de tela [nao verificado]. `app/templates/chamados/painel_gestao.html:1,256-258,273-275`; `app/templates/chamados/resolver.html:1`.

**Fila**

1. Dono Central/UI — paginação anterior ao pedido pode perder `colab_id`, modo e parte da busca contendo `&`. O envelope guarda o parcial resultante. `app/templates/chamados/partials/_paginacao_chamados.html:6,11`; `app/templates/chamados/partials/_lista_resumo.html:12,17`.
2. Dono Central/UI — a faixa interna de controles não quebra linha e a nova pílula aumenta sua largura. Medir em celular [nao verificado]. `app/templates/chamados/painel_gestao.html:205,256-262`.
3. Dono testes de Chamados — atualizar a docstring de `PortaTest`, que ainda afirma que nenhuma tela leva à Resolver. `app/chamados/tests/test_resolver.py:124-125`.

**RED e escopo**

- L1–L3 e L6 caem na base pela ausência da pílula. L4 perde o envelope na troca de motivo. L5 perde o envelope na troca de lado e distingue a aceitação de origem externa pelo endereço de volta. `app/chamados/tests/test_resolver.py:155-215`; `app/core/tests/test_setas_voltar_origem.py:105-173`.
- A substituição de `test_nenhuma_tela_leva_ate_ela` é justificada pelo novo link autorizado. O dashboard continua coberto. `app/chamados/tests/test_resolver.py:150-164`.
- O diff fornecido está dentro dos arquivos autorizados e não acrescenta escrita de domínio. Identidade do HEAD e execução dos testes [nao verificado]. [nao verificado]

## 27/12 23:56 · sessao 3c155c80e400 · - · - · origem=Ronald (tmux)

A leitura confirma que E2 pode reaproveitar o veredito travado, o montador e as autoridades existentes. A identidade passa a ser pessoa e competência, conforme x_6/x_7. A transação de substituição, a unicidade condicional e a fotografia da prévia permanecem necessárias. `app/folha/services/rescisao_veredito.py:60-154`, `app/folha/services/rescisao_txt.py:46-127`, `app/folha/models.py:270-289`.

A repetição exige reconhecer a alteração produzida pela própria emissão de final para `ja_gerada`, sem dispensar a recomposição das linhas, exclusões, permissão e demais vetos. `app/folha/services/rescisao_veredito.py:90-133`.

A prova do x_7 que cria duas rescisões vigentes na mesma competência precisará ser adaptada à restrição de banco. As guardas R17/R18, o leitor de E1 e as guardas mensais devem continuar válidos. `app/folha/tests/test_rescisao_veredito.py:141-149,212-235`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:149-176`, `app/folha/tests/test_lista_do_mensal.py:334-354`.

Enviei ao agente principal as referências atualizadas, trechos literais, distinção entre segunda via e repetição vencida, requisitos da fotografia e testes vizinhos. Resultados de execução [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 5cdc81aff038 · GESTAO-DE-CAMPO-CELULAR-F1 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: dossie e sonda somente leitura | onde: x_1_aval.txt:13 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | VEZ verde | Proibido verde — x_1_aval.txt:5-15. [nao verificado]

**DIVERGENCIA**

Nenhuma identificada contra as regras vivas examinadas.

**OBSERVACAO**

1. **(1)** O molde de restrição sem extensão existe. Preservar as declarações passadas como terminais e provar a concorrência das novas designações. `app/core/models.py:227-244`, `app/ponto/models.py:1168-1180`.
2. **(2) Juiz novo.** A frase literal do aval basta como autorização. Deve constar no CORTES.md antes da declaração do juiz, conforme a TRAVA JUIZ-NOVO. `CLAUDE.md:74-76`.
   `ativa_para` e `esta_ativa_em` respondem pela vigência da ordem. `classificar_cobertura` responde pelo efetivo do posto. Nenhum deles responde às sete situações propostas. `app/ponto/models.py:1190-1204`, `app/ponto/selecao_periodo.py:237-248`.
3. **(3)** Os três caminhos já encaminham a batida ao chokepoint. Centralizar a associação pelo instante efetivo, preservando a marcação crua, UTC e a apuração vigente. `app/api/views_core.py:554-562`, `app/api/views.py:570-578`, `app/ponto/services/triagem_batida.py:695-728`, `CLAUDE.md:124-147`.
4. **(4)** Não encontrei obrigação de perguntar ao colaborador exclusivamente por cumprir cobertura autorizada. A L-084 exige CADASTRO x REALIDADE para o turno inteiro em horário divergente. O corte de 14/09 mantém a batida órfã informativa. Preservar essas autoridades e os furos reais, além dos avisos de GPS. `app/docs/LEIS.md:118`, `app/docs/TICKETS.md:1199`, `app/ponto/services/geofence.py:254-258`.
5. **(5)** Compatível com a L-061 e a L-088. Cobrir o posto não resolve a premissa da falta do titular. O aval emenda os três consumidores que hoje fecham ou calam essa cobrança. `app/docs/LEIS.md:97,122`, `app/ponto/services/cobertura.py:117-138`, `app/ponto/management/commands/detectar_ausencias.py:366-395`, `app/ponto/management/commands/reconciliar_grade.py:390-409`.
   O corte de 13/09 e o SELO-FECHAR3-QUEM-SOBREVIVE continuam regendo a declaração passada. Nenhum conflito encontrado. `app/docs/TICKETS.md:525`, `app/docs/CORTES.md:713`.
6. **(6)** O descanso semanal é barreira da permuta porque ela é compensação. O aviso na cobertura pode compartilhar a conferência, preservando aquela barreira. Manter também as guardas de ausência viva, cartas e folha entregue da permuta. `app/ponto/portas/celula.py:1134-1218`, `app/docs/CORTES.md:1785-1797`, `app/docs/BACKLOG.md:3433-3435`.
7. **(7)-(8)** Cancelamento com motivo, aviso e auditoria é compatível com a LEI-AKITA 7. A trilha precisa guardar antes/depois e a consulta deve respeitar o recorte autorizado. `CLAUDE.md:25-27`, `app/docs/BACKLOG.md:2950`.
   O endereço atual do push não tem rota correspondente na cópia. A tela existente envia CSRF e a porta usa `csrf_exempt`. `app/ponto/services/cobertura.py:169`, `app/ponto/urls.py:51-52`, `app/templates/core/painel_operacional.html:397-412`, `app/ponto/views.py:3263`.
8. **Proibido e rito.** Compatíveis com as zonas invioláveis, mão única, volta intermediária, RED, censo, selos e pouso. As demais perguntas da ENTRADA-DE-OBRA permanecem devidas. `CLAUDE.md:122-176,255-289`, `.claude/skills/raias-e-pouso/SKILL.md:18-19`.
9. **VEZ.** Nenhum furo ou ciclo identificado entre as obras citadas.
   - PILHA-DA-BATIDA-RECALCULO-INLINE e FOLHA-GESTAO-ETAPA-3 precedem a F1. `app/docs/BACKLOG.md:826,3088`, x_1_aval.txt:14.
   - HAIKU-OPERADOR-PERGUNTA mantém sua precedência, sem dependência nova da F1. `app/docs/BACKLOG.md:3089`, x_1_aval.txt:14.
   - Contas e quatro pontos da ESCOPO-POR-BASE têm preferência em vaga disponível. `app/docs/BACKLOG.md:2950`, x_2_linhas_do_backlog.md:2.
   - GESTAO-DE-CAMPO-CELULAR, telas, espera a F1 e aval próprio. `x_2_linhas_do_backlog.md:3`.
10. **Arquivo compartilhado adicional.** O detector tem migração registrada na DIA-DA-BATIDA-JUIZ-UNICO. Conferir a dependência na pergunta (4) da ENTRADA-DE-OBRA, mantendo o juiz do dia como autoridade. `app/docs/BACKLOG.md:961`, `CLAUDE.md:272-275`.

**NAO VERIFICADO**

- Registro de COBERTURA-BASE-2712-2310 no CORTES.md e atualização das linhas do BACKLOG posteriores ao commit. O anexo fornece o texto, sem confirmação na cópia. [nao verificado] [nao verificado]
- Impacto zero em folha, contagens por situação, faltas caladas, escalas flexíveis afetadas e uso atual da porta em produção. O uso zero consta no inventário, sem medição atual independente. `app/core/juizes.py:1194` [nao verificado].

## 27/12 23:55 · sessao 0cc189a7f688 · - · - · origem=Ronald (tmux)

As três gravações do chamado convergem em `POST /chamados/local/<id>/`. Central e Resolver apresentam formulários que enviam diretamente a essa rota. O cadastro lateral da escala já recusa o supervisor recortado. `app/config/urls.py:28`, `app/chamados/urls.py:16`, `app/chamados/views.py:447–479`, `app/templates/chamados/partials/modal_fio.html:596–630`, `app/chamados/services/resolver_caso.py:265–280`, `app/escala/views.py:788–843`.

O menor ponto de fechamento das três é uma guarda compartilhada antes de `app/chamados/views.py:458`, perguntando a `recortado_por_posto`, preservando a guarda departamental existente. O quarto ato precisa da proteção na validação específica, pois também chega pelo fio. `app/colaboradores/mixins.py:192–194`, `app/chamados/views.py:447–479`, `app/chamados/services/fio.py:972–1011`.

A edição da folga no template tem alcance coletivo. Sua autorização por posto exigiria conferir inclusive vínculos encerrados alcançados pela regeneração futura. `app/escala/services/cadastro_tipo.py:427–488`. Entretanto, o corte vigente exige recusa de **toda edição**, inclusive no próprio posto. `app/docs/CORTES.md:2841,2870`, `app/docs/LEIS.md:805`. O verde de escrita pelo supervisor no próprio posto depende de emenda explícita.

Quinta gravação, fora da fatia: recusa pessoal do aceite de escala, pela mesma rota, restrita ao colaborador alvo. Reverte os vínculos ao snapshot e regenera células futuras. `app/chamados/views.py:490–491`, `app/chamados/services/acoes_chamado.py:177–205`, `app/colaboradores/services/vinculo.py:1103–1148`.

Os testes podem aproveitar a fotografia dos dados de escala, os atores e os postos divergentes já montados em `app/escala/tests/test_escopo_do_supervisor.py:27–121`, acrescentando chamados, decisões e notas à fotografia. As três rotas de escrita já têm provas positivas reutilizáveis em `app/chamados/tests/test_resolver_decide.py:935–1005`.

Estimativa para a guarda compartilhada e os três REDs: 4–7 linhas de produto, aproximadamente 90–195 linhas de teste, por executar a rota real e comparar as fotografias. Contagem final [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 1da8959404b0 · - · - · origem=Ronald (tmux)

- Referências das leis confirmadas e suficientes. L-002, L-006, L-007, L-080, L-095, L-097, L-110 e L-117 permanecem em `app/docs/LEIS.md:60,64-65,109,115,117,138,140`. Os cortes específicos permanecem em `app/docs/CORTES.md:2215-2216` e `app/docs/LEIS.md:763-764`. Perguntas ao Ronald **0**, conforme `CLAUDE.md:197-207`.
- Permissão e escopo devem ser relidos sob trava, usando ator fresco. `app/colaboradores/mixins.py:123-174,231-259,315-326`. Trilha estrita na transação, com rollback integral em caso de falha. `app/core/observ.py:94-155`.
- H1 sai. A leitura histórica da transferência permanece no veredito, conforme o contrato. `app/folha/services/rescisao_veredito.py:92-100`. A identidade do participante passa a seguir x_6 e x_7.
- O escritor não deve simular uma correção para repetir a primeira emissão, pois isso ignoraria indevidamente a marca paga. `app/folha/services/rescisao_veredito.py:101-115`.
- O precedente de concorrência com conexão independente e sincronização determinística está em `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:16-59`. A ordem Empresa→pessoa também tem provas em `app/chamados/tests/test_e4c_f5_c4_red.py:1104-1202`.
- O módulo novo exige cabeçalho `@bolha/@entra/@sai/@invariante`. `app/core/tests/test_selo_mapa_contrato.py:41-58`. Os demais selos conferidos e referências atualizadas foram comunicados ao agente principal.
- A remissão do corte ao DINHEIRO item 3 segue pendente para o fechamento da fatia 1. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2216`.

Execução dos testes, impacto em produção e contagens do futuro diff [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 80d70cabb101 · - · - · origem=Ronald (tmux)

- Esquema: as três tabelas existentes bastam. Acrescentar uma `JSONField` no participante para guardar a fotografia P-7 e a solicitação apresentada, incluindo a versão anterior. Trocar a unicidade condicional para `('colaborador', 'mes', 'ano')`, mantendo o vínculo de substituição. `app/folha/models.py:261-289`, `app/folha/services/rescisao_txt.py:56-61,108-127`, `app/folha/services/rescisao_veredito.py:66-70,90-132`.
- Ajustar a própria 0015 pelas premissas fornecidas sobre produção. Ela já cria as três tabelas juntas e verifica a estrutura física quando preexistente. Aplicação anterior em outros ambientes [nao verificado]. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:23-51,73-78,120-139`.
- H1 e a parte de H6 dedicada à identificação do episódio saem. A troca transacional e a proteção da vigência ficam, inclusive para correção de outra data. `app/folha/tests/test_rescisao_esquema.py:82-96`.
- Alterações obrigatórias nos testes: conjunto exato dos campos, unicidade agora por competência e fixture que fabrica duas vigentes da mesma competência. `app/folha/tests/test_rescisao_esquema.py:56-96`, `app/folha/tests/test_rescisao_veredito.py:141-149`.
- Registrar as duas entidades na mesma porta de escrita e incluir ambas no gate. `app/core/portas.py:73-79,505-520`, `app/folha/tests/test_chokepoint_folha_gate.py:32-36,63-79`. O módulo exige inscrição `@bolha/@entra/@sai/@invariante`. `app/core/tests/test_selo_mapa_contrato.py:41-58`.
- Guardas restantes sem necessidade comprovada de alteração: migration manual e acervo, censo dinâmico, serialização única, leitor de desligamento e mensal byte a byte. `app/folha/tests/test_rescisao_esquema.py:137-200`, `app/core/tests/test_censo_escritas.py:298-359`, `app/folha/tests/test_l113_a0_forma_do_txt.py:210-241`, `app/core/tests/test_selo_leitores_de_desligamento.py:173-186`, `app/folha/tests/test_lista_do_mensal.py:240-257,334-354`.
- A repetição da primeira emissão exige recomposição sob a trava com as guardas originais. Transformá-la artificialmente em correção dispensaria indevidamente a marca paga. `app/folha/services/rescisao_veredito.py:109-132,140-154`. O recibo precisa reconhecer somente a mudança de versão causada pelo próprio pedido, enquanto o sucessor correspondente permanece vigente.

Resultados de testes e bancos [nao verificado]. Não houve edição de arquivos. [nao verificado]

## 27/12 23:04 · sessao 2de4736f9bc5 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, plantar mutantes e certificar a suíte | onde: app/chamados/views_cobrar.py:55

Construção entregue na cópia da BASE `2adb50f27e9d8a1f41f77648a2a5113a164327cb`. O verde refere-se à construção e à conferência estática. A certificação dos testes permanece **[nao verificado]**.

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Recorte preparado pela F4, antes do agrupamento e da paginação, entregue à cobrança compartilhada. `app/chamados/services/resolver_lavrado.py:170`, `app/chamados/views_resolver.py:351`, `app/chamados/views_cobrar.py:133` |
| D-2 | Individual admite chamado sem data; massa exige verbo Cobrar e competência elegível. `app/chamados/views_cobrar.py:55-85` |
| D-3 | Reserva diária sob trava do colaborador, com transação confirmada antes do push. `app/chamados/views_cobrar.py:59-89` |
| D-4 | Resultado desconhecido conserva a reserva. Não envio comprovado permite nova tentativa. `app/chamados/views_cobrar.py:34-51,91-113` |
| D-5 | Nota legada, desfecho, sumário e contagens de exclusão, inclusive incertos. `app/chamados/views_cobrar.py:98-113,183-192`, `app/core/atos_de_gestao.py:350`, `app/templates/chamados/painel_gestao.html:83` |
| D-6 | Recorte e destinatários autenticados pelo servidor. A confirmação relê verbo, área e folha dos candidatos. `app/chamados/views_resolver.py:319`, `app/chamados/views_cobrar.py:138-190` |
| D-7 | Imports no topo e referência de patch do push preservada. `app/chamados/views_cobrar.py:5-20` |
| D-8 | Aviso NOTA após nota efetivamente registrada. Atualização da lista pelo mecanismo existente. `app/chamados/services/lista_resolver_lavrada.py:296`, `app/chamados/views_cobrar.py:100-113`, `app/templates/chamados/partials/_js_resolver.html:713` |

## RED-CERTO

Os testes abaixo foram escritos. As quedas na BASE e as mortes dos mutantes ainda estão **[nao verificado]**. [nao verificado]

Arquivo dos REDs: `app/chamados/tests/test_resolver_cobrar_massa.py`.

| RED | Teste e queda esperada na BASE | Mutante a plantar, antes → depois | [nao verificado]
|---|---|---|
| C1 | Linha 74. Recorte com 52 destinatários, filtros combinados e pessoas além da primeira página. A BASE carece da porta Resolver. | `for c in cobraveis` → `for c in cobraveis[:50]`. |
| C2 | Linhas 98, 124. Alterações posteriores à prévia e pessoa que ganha token depois dela. | Reusar mapa velho: `ids = [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']` → `ids = list(recorte) if recorte is not None else [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']`. Na releitura sob trava, `if particionar_verbos(vivos)['mapa'].get(ch.pk) != 'cobrar':` → `if not vivos.filter(pk=ch.pk).exists():`. Para ampliação dos destinatários, `if confirmados is not None and pessoa not in confirmados:` → `if False:`. |
| C3 | Linha 139. Mesmos destinatários da Central, em três recortes, sem DML ou push na prévia. | `'a_enviar': len(destinatarios)` → `'a_enviar': len(ids)`. | [nao verificado]
| C4 | Linha 160. Individual sem data e sem pergunta aceita, exclusões preservadas. | `if massa or motivo != 'sem_data':` → `if True:`. |
| C5 | Linhas 248, 251, 254. Três corridas em `TransactionTestCase`, conexões distintas, dois gestores e chamados diferentes da mesma pessoa. | `PerguntaDisputa.trava_do_colaborador(ch.colaborador_id)` → `PerguntaDisputa.trava_na_ordem(None, chamados=[ch.pk])`. |
| C6 | Linhas 258, 281. Resposta perdida e falha ao gravar desfecho. Na BASE a primeira escrita sucede ao push. | Mover `reserva = evento('cobranca_reserva', ...)` para dentro do `with transaction.atomic():` posterior ao push, junto ao desfecho. | [nao verificado]
| C7 | Linha 290. Falha na reserva exige zero push. | No escritor da reserva, `estrito=True` → `estrito=False`. | [nao verificado]
| C8 | Linha 297. Nota legada bloqueia ambas as modalidades e produz a trilha humana da recusa. | Remover `estados.update({pessoa: 'ja_cobrados' for pk, pessoa in notas.items() if pk not in notas_novas})`. |
| C9 | Linhas 307, 322. Pessoas distintas, não envio comprovado, dia seguinte e virada da meia-noite com duas notas legítimas. | `acao='cobranca_reserva', valor_depois__dia=hoje.isoformat()` → `acao='cobranca_reserva'`. Para a identidade da nota, `objeto_ref=hoje.isoformat()` → `objeto_ref=timezone.localdate().isoformat()`. |
| C10 | Linha 338. Sumário completo, leitor da gestão e nova tentativa após resultado incerto. | No evento `cobrar_massa`, `depois=resultado` → `depois={'enviados': resultado['enviados']}`. |
| C11 | Linha 372. Uma nota real gera um aviso; repetição recusada conserva um aviso. | Remover `lavra.avisar_ato_resolver(origem, AvisoResolver.TipoAto.NOTA, ch.colaborador_id, chamado_id=ch.pk)`, junto da condição que o envolve. |
| C12 | Linha 382. Prévia sem reserva; confirmação com publicador ocupado e escritor integral interditado pelo teste. | Antes do retorno da prévia, inserir `evento('cobranca_reserva', 'Colaborador', destinatarios[0], depois={'dia': timezone.localdate().isoformat()}, ator=request.user, estrito=True)`. | [nao verificado]

As corridas incluem barreira e observação da espera pelo bloqueio no PostgreSQL. A primeira tentativa fica suspensa antes do INSERT, permitindo distinguir trava por pessoa de trava por chamado. `app/chamados/tests/test_resolver_cobrar_massa.py:177-246`.

## Teto

Contagem das linhas inseridas conforme `git diff --numstat`, incluindo o arquivo novo.

| Categoria | Inseridas | Teto |
|---|---:|---:|
| Produto | 248 | 320 |
| Testes | 420 | 420 | [nao verificado]

## Imports e testes vizinhos [nao verificado]

- `app/chamados/views_cobrar.py:5-20` — `signing`, `transaction`, `AvisoResolver`, `PerguntaDisputa`, `lavra`, `_nota`, `_muda_a_folha`, `particionar_verbos`, `pode_agir_chamado`, `recusa_de_area`, `LogAuditoria` e `evento`.
- `app/chamados/views_resolver.py:27` — `cobrar_massa`.
- `app/chamados/tests/test_resolver_cobrar_massa.py:2-23` — dependências das fixtures, auditoria, relógio, concorrência e captura de consultas.
- `app/chamados/tests/test_e5b_cobrar_massa.py:52-63` — teste vizinho passa a confirmar pelo envelope da prévia e a repetir exatamente a mesma confirmação. O teste de filtro direto permanece disponível na linha 66.

## Conferência e pendências

- Sintaxe dos oito arquivos Python conferida por AST e `git diff --check` sem achados.
- O contrato textual do teste vizinho de competência foi conferido estaticamente. `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:127-146`.
- O POST legado da Central conserva a seleção pelos filtros existentes. A nova interface confirma pelo envelope autenticado. `app/chamados/views_cobrar.py:138-150`, `app/templates/chamados/painel_gestao.html:78`.
- Na virada da meia-noite, a reserva conserva o dia da tentativa. A marca histórica da Central continua lendo o dia de criação da nota. Comportamento visual nessa virada **[nao verificado]**. `app/chamados/views_cobrar.py:81-107`, `app/chamados/services/painel.py:351-359`.
- REDs executados, mutantes executados, Ruff, mypy, suíte inteira, navegador e tempo de resposta **[nao verificado]**. [nao verificado]
- Commit e certificação ficam com a sessão. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_cobrar.py:55, testemunha=app/chamados/services/resolver_lavrado.py:170, RED=C1-C12, quem-mais-le=Central, trilha de gestão e nota, juízes novos=0, padrão=Single Source of Truth.

## 27/12 22:58 · sessao add04a0a5b33 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 14 de 50, teste 82 de 110 | proximo: Code conferir RED-CERTO e mutantes | onde: app/folha/services/rescisao_veredito.py:80

### Diff entregue na cópia

```text
14  4  app/folha/services/rescisao_veredito.py
82  4  app/folha/tests/test_rescisao_veredito.py
```

Contagem por `git diff --numstat`. `git diff --check` sem apontamentos.

- Vigência por pessoa e competência, com preferência pela mesma data. [Produto:80](folha/services/rescisao_veredito.py#L80)
- Recusa da segunda saída, com intervalo informativo e identificação do arquivo vigente. [Produto:119](folha/services/rescisao_veredito.py#L119)
- Se houver várias rescisões vigentes de datas diferentes, foi mantida a ordem existente por desligamento mais recente. [Produto:78](folha/services/rescisao_veredito.py#L78)

### RED e mutantes a plantar

Todos os mutantes abaixo se aplicam a `app/folha/services/rescisao_veredito.py`.

| Caso | Teste em `test_rescisao_veredito.py` | De → Para | [nao verificado]
|---|---|---|
| 1 | `test_outra_saida_na_competencia` (157) | L90 `vigente = vigentes[0]` → `vigente = None` |
| 2 | `test_correcao_de_outra_data_monta_competencia_inteira` (164) | L127 `if correcao and not vigente:` → `if correcao and (not vigente or vigente.data_demissao != saida):` |
| 2, motivo obrigatório | Mesmo teste (164) | L129 `if correcao and not motivo:` → `if correcao and not motivo and not vigente:` | [nao verificado]
| 3 | `test_vigencia_filtra_pessoa_competencia_e_substituicao` (176) | L80 `vigentes = [p for p in historico if p.substituido_por_id is None]` → `vigentes = historico` |
| 4 | Mesmo teste (176) e `test_mesma_data_em_outra_competencia` (200) | L86 `vigentes = [p for p in vigentes if (p.mes, p.ano) == (competencia.month, competencia.year)]` → `vigentes = vigentes[:]` | [nao verificado]
| 5 | `test_R10_episodio_e_segunda_via` (141) | L120 `if not anterior and vigente.data_demissao != saida:` → `if not anterior:` |
| 5, preferência | `test_saida_nova_anterior_e_preferencia_da_mesma_data` (208) | L88 `vigente = next((p for p in vigentes if p.data_demissao == saida), None)` → `vigente = next(iter(vigentes), None)` |
| 6 | Mesmo teste (208) | L122 `if vigente.data_demissao < saida:` → `if vigente.data_demissao != saida:` | [nao verificado]
| 7 | `test_correcao_de_outra_data_marca_e_mensal_vigente` (220) | L114 `if marca and not (correcao and vigente and not anterior):` → `if marca:` |
| 7, mensal | Mesmo teste (220) | L100 `if no_vigente:` → `if no_vigente and not correcao:` | [nao verificado]
| 8 | `test_vigencia_filtra_pessoa_competencia_e_substituicao` (176) | L77 `.filter(colaborador=colaborador)` → `.filter(codigo_dominio=colaborador.codigo_dominio)` |

A guarda campo a campo está em `app/folha/tests/test_rescisao_veredito.py:194`. O caso sem rescisão do episódio permanece na linha 141.

**Certificação pendente:** execução dos testes, motivo efetivo do RED e morte dos mutantes [nao verificado]. Cabem ao Code e ao opus verificador, conforme o brief. [nao verificado]

## 27/12 22:52 · sessao 541aaaf6801f · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: bateria de selos do c12 | onde: CLAUDE.md:166-178 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde — CLAUDE.md:166-178,210-214 [nao verificado]

### DIVERGENCIA

Nenhuma identificada. Os quatro itens respeitam as regras vivas e os limites dos cortes anteriores. CLAUDE.md:210-214

### OBSERVACAO

1. **Rescisão.** O contrato já separa os casos: exige rescisão anterior **do mesmo desligamento** (x_7_contrato_da_rescisao.md:94). Guarda pessoa, desligamento e competência (linha 72). A identidade técnica do desligamento ainda carece de definição. O histórico existente registra desligamento e reativação. app/colaboradores/services/desligamento.py:260-265,330-342
2. A recusa apenas impede outra emissão. Preserva o cálculo lavrado, o mensal vigente e o dinheiro gravado. Os dias restantes são informação ao DP. x_1_aval.txt:5; app/docs/LEIS.md:60,115
3. Permanecem a data de início, as travas anteriores, a prévia, o motivo da correção e o pouso após a entrega da 12/2026 nas três empresas. app/docs/CORTES.md:2237-2239,2567-2568,2707-2714
4. **Gaveta, B8.** A escrita do posto está correta segundo o laudo. Falta uma linha na apresentação do Dia a dia, recuperável mediante releitura. O aceite específico permite registrar o saldo e pousar. x_6_as_paradas_e_as_duas_leituras.md:3; CLAUDE.md:166-174
5. **Escala, B11/B12.** São brechas reais de autorização. Alterar um template pode regenerar células de vários vínculos. Contudo, o dado fornecido registra zero supervisores de posto ativos e acesso ao admin restrito a superusuários. app/escala/services/cadastro_tipo.py:429-467; x_6_as_paradas_e_as_duas_leituras.md:4
6. **Escala, B13/B14.** Botões recusados pelo servidor e exposição do nome de calendário. Nenhum efeito concreto de corrupção, dinheiro errado, alteração de exportada ou irreversibilidade está demonstrado pelos bloqueios aceitos. O PRINCÍPIO do 7b permite o aceite nas condições medidas. CLAUDE.md:166-174; x_6_as_paradas_e_as_duas_leituras.md:4
7. A chave precede a fatia corretiva de quatro pontos. Continua proibido conceder o perfil prematuramente. As sondas após cada pouso preservam a condição do aceite. x_1_aval.txt:7; app/docs/CORTES.md:2407,2871
8. **Comboio.** O rito informado é compatível com uma suíte por árvore certificada, bateria de host, leitura final independente por obra e merges com deploy imediato. Falha exige revert seguido de deploy. .claude/skills/raias-e-pouso/SKILL.md:43-48,62-64
9. **Dial.** A cópia já contém `vagas_codex=2`. A retirada da condição do orquestrador é emenda expressa. bin/codex_vagas.conf:1; app/docs/CORTES.md:957; x_1_aval.txt:8
10. **BACKLOG.** Nenhuma obra ganha estacionamento novo. A CENTRAL-DE-ACAO-LISTA-F4 pode seguir, e a F5 pode construir ao lado da rescisão. Permanecem as dependências anteriores da FOLHA-GESTAO-ETAPA-3 e HAIKU-OPERADOR-PERGUNTA, além da chave e das fatias seguintes da ESCOPO-POR-BASE. app/docs/BACKLOG.md:2950,3062,3087-3089

### NAO VERIFICADO

- Registro do novo aval no CORTES.md e contrato original na VM. Conferência feita pelos anexos fornecidos.
- Certificação independente da árvore c12, execução da suíte, mutantes, selos pendentes e estado atual da produção. A contagem fornecida abrange contas ativas. [nao verificado] [nao verificado]

## 27/12 22:44 · sessao a1ee94dac67e · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 38 de 120, teste 131 de 200 | proximo: Code certificar RED-CERTO | onde: app/folha/export.py:808

Diff entregue nos sete arquivos de produto e três de teste autorizados. Verificação estática de sintaxe e `git diff --check` concluída. Execução dos REDs e mutantes [nao verificado]. [nao verificado]

### Curas e mutantes

**B1 — Fotografia mensal.** Uma leitura materializada alimenta a classificação, a montagem e os retidos do simulador. `app/folha/export.py:808`

REDs trocam o código 127 por 456 entre classificação e montagem, conferindo os bytes literais, SHA-256 e participantes. `app/folha/tests/test_lista_do_mensal.py:282-332`

Mutantes a plantar:

- Comando: `linhas, _ = montar_linhas_export(e, MES, ANO, itens=itens)`.
- PDF e vigia: retirar `fechamentos=fechamentos` da montagem.
- Montador sem argumentos: mover a materialização para depois da classificação.
- Simulador: retirar a materialização compartilhada ou passar `fechamentos=None` aos retidos.

**B2 — Incerteza retrospectiva.** Ausência em lista de origem `comando` exige confirmação e motivo. Presença continua reconhecida. `app/folha/services/rescisao_veredito.py:35`

REDs cobrem o comando idêntico e as três situações contratuais de participação. `app/folha/tests/test_lista_do_mensal.py:217`, `app/folha/tests/test_rescisao_veredito.py:73`

Mutante: restaurar `situacao=('desconhecido' if a.lista_participantes_em is None else 'ausente' if not a.participou else ...)`.

**B3 — HE autorizada.** O retrato conserva os 30 minutos no informativo com motivo próprio. A lavratura posterior retira a autorização do informativo, inclusive quando os minutos couberam na jornada normal. `app/folha/services/rescisao_txt.py:35`

RED exercita o escritor real do retrato e as duas lavraturas posteriores. `app/folha/tests/test_rescisao_txt.py:325`

Mutante: retirar o ramo `elif linha.evento_origem == 'retrato':`.

### Censo dos chamadores

| Chamador | Onde |
|---|---|
| Tela mensal | `app/folha/views.py:268,311` |
| Comando | `app/folha/management/commands/regerar_txt_dominio.py:92` |
| PDF | `app/folha/validacao_pdf.py:66` |
| Vigia | `app/folha/services/vigia_txt.py:231` |
| Simulador, incluindo retidos | `app/folha/management/commands/simular_folha.py:135,155` |
| Montagem direta | `app/folha/export.py:814` |
| Materialização do passivo | `app/chamados/management/commands/materializar_passivo_validado.py:293` |
| Rescisão individual | `app/folha/services/rescisao_txt.py:117` |

**Guarda mensal.** Teste literal preservado, incluindo CRLF, terminador final, hash, nome, seleção e aprovação. `app/folha/tests/test_lista_do_mensal.py:240`

Precedência do E1 preservada. `app/folha/services/rescisao_veredito.py:67-71`

Certificação comportamental e igualdade em produção [nao verificado].

## 27/12 22:41 · sessao 16c9072356f7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir V1-V14, plantar mutantes e certificar a suite | onde: app/chamados/services/validacao.py:1257

## Decisões

- **D-1.** Classificação restrita à abertura da marcação e às respostas da página. `app/chamados/views_resolver.py:265,368`
- **D-2.** Reutilização de `_pode_validar_lote` com a guarda da Resolver. `app/chamados/views_resolver.py:294,302`
- **D-3.** Envelope assinado com usuário, recorte, pergunta, disputa, cartão, colaborador, instante e `resposta_vista`. `app/chamados/views_resolver.py:259`; `app/chamados/services/validacao.py:1212,1252`
- **D-4.** Validação integral pela disputa aberta eleita para o chamado, incluindo respostas destinadas a outros cartões dela. `app/chamados/services/validacao.py:1220,1227`; `app/chamados/views_cobrar.py:176,233`
- **D-5.** Executor comum para os itens confirmados, com classe A exigida na marcação da lista. `app/chamados/services/validacao.py:1257,1351`
- **D-6.** Reconferência da principal e da irmã sob a trava do plantio, com identificação das confirmações e materializações. `app/chamados/services/validacao.py:1328,1345,1393`
- **D-7.** Trilha `validou_lote_tela` compartilhada, com quantidades e resultados individuais. `app/chamados/views_cobrar.py:405,426`
- **D-8.** Reutilização de `RespostaParaTela`, `resposta_vista`, assinatura Django e autoridades do plantio. `app/chamados/views_resolver.py:9,22`; `app/chamados/services/validacao.py:1212,1277`
- **D-9.** Endereços fornecidos pela view, conservação de `contexto_volta`, prévias e atualização da lista. `app/chamados/views_resolver.py:286,390,467`; `app/templates/chamados/partials/_js_resolver.html:654,682`

## Encaixe com a F4

A BASE contém a leitura coerente da resposta lavrada em `app/chamados/services/resolver_lavrado.py:128,138,144`. A marcação compara essa leitura com a identidade da resposta corrente. `app/chamados/views_resolver.py:275`

A rota nova entra no reconhecimento dos avisos por ato da F4. `app/chamados/services/lista_resolver_lavrada.py:296,305`; `app/chamados/signals.py:424`

## RED-CERTO

Os testes foram escritos. As quedas na BASE abaixo são previstas por leitura estática. A execução dos REDs e dos mutantes está **[nao verificado]**. [nao verificado]

Todos os testes estão em `app/chamados/tests/test_resolver_validacao_lote.py`.

| RED | Asserção e queda prevista na BASE | Defeito a plantar |
|---|---|---|
| V1 | Botão presente sem chamada ao classificador. `:79` | `marcando = pode_marcar and request.GET.get('marcar') == '1'` → `marcando = pode_marcar`. `views_resolver.py:368` |
| V2 | DP exclusiva recebe 403, ausência de acesso Resolver recebe 404 e supervisão valida. `:83` | `_fora = recusa_de_area(request.user, departamento='supervisao')` → `_fora = None`. `views_cobrar.py:368` |
| V3 | Três respostas validadas, três identidades aceitas, baixa da lista, pílulas e trilha. `:109` | `for ref in refs:` → `for ref in refs[:1]:`. `services/validacao.py:1296` |
| V4 | Somente A da página aparece e pode ser executada. `:124` | `confirmados = {pk: identidade for pk, identidade in itens if str(pk) in escolhidas}` → `confirmados = {p.pk: validacao.identidade_confirmada(RespostaParaTela(p)) for p in PerguntaDisputa.objects.filter(pk__in=escolhidas)}`. `views_resolver.py:307` |
| V5 | Resposta alterada durante a aquisição da trava é recusada, outras duas seguem. `:146` | `_recusa_confirmacao(request, perg, confirmados, chamado)` → `_recusa_confirmacao(request, achadas[ref], confirmados, chamado)`. `services/validacao.py:1338` |
| V6 | Envelope adulterado recusado e texto distinto com instante igual recusado. `:162` | Remover `resposta_vista(tela)` da lista retornada por `identidade_confirmada`. `services/validacao.py:1216` |
| V7 | Duas respostas fora de A são validadas pela porta integral, inclusive outro destino. `:215` | `if chamado is None and classe_do_lote(perg)[0] != LOTE_A:` → `if classe_do_lote(perg)[0] != LOTE_A:`. `services/validacao.py:1351` |
| V8 | Disputa fechada, desvinculada ou alheia recebe recusa. Confirmação indevida de implausibilidade recebe o motivo da porta. `:224,233,246` | Trocar `d = _disputa_do_chamado(chamado)` por `d = DisputaSupervisao.objects.filter(chamado_id=chamado.pk).first()` ou por `d = DisputaSupervisao.objects.filter(colaborador_id=chamado.colaborador_id, fechada_em__isnull=True).first()`. Para implausibilidade, remover os dois `request.POST.pop(...)`. `services/validacao.py:1223,1356` |
| V9 | Resposta nova após a prévia permanece sem validação. `:268` | Substituir a seleção assinada por `confirmados = {p.pk: validacao.identidade_confirmada(RespostaParaTela(p)) for p in validacao.pendentes_inline(validacao.disputa_do_inline(chamado))}` no integral. `views_resolver.py:307` |
| V10 | As duas metades confirmadas gravam e contam como aceitas. `:293` | Remover `if ref in pelo_par: validadas += 1; continue`. `services/validacao.py:1297` |
| V11 | Irmã fora da seleção impede o ato dependente. `:300` | `if recusa or (chamado is None and classe_do_lote(q)[0] != LOTE_A):` → `if chamado is None and classe_do_lote(q)[0] != LOTE_A:`. `services/validacao.py:1346` |
| V12 | Irmã alterada após prévia impede o par. `:306` | `recusa = _recusa_confirmacao(request, q, confirmados, chamado)` → `recusa = None if q.pk in confirmados else 'Resposta fora da confirmação.'`. `services/validacao.py:1345` |
| V13 | Recusa do escritor conserva motivo e contagem pelo carimbo, incluindo caso real de paridade. `:173,313` | `if validada:` → `if True:` e `if resultado.get('tipo') != 'sucesso':` → `if False:`. `services/validacao.py:1381,1384` |
| V14 | Aviso presente ao término de cada ato real, sem lavra integral no clique. `:183` | Retirar `'chamados:resolver_validar'` de `_PORTAS_RESOLVER` e emitir os avisos somente depois de `resultado = validacao.validar_lote_classe_a(...)`. `services/lista_resolver_lavrada.py:296`; `views_resolver.py:308` |

## Teto

| Arquivo | Entradas | Retiradas |
|---|---:|---:|
| `app/chamados/services/validacao.py` | 110 | 10 |
| `app/chamados/views_resolver.py` | 81 | 4 |
| `app/chamados/views_cobrar.py` | 18 | 15 |
| `app/chamados/services/lista_resolver_lavrada.py` | 1 | 1 |
| `app/chamados/urls.py` | 1 | 0 |
| `app/templates/chamados/resolver.html` | 14 | 2 |
| `app/templates/chamados/partials/_resolver_pessoa.html` | 14 | 0 |
| `app/templates/chamados/partials/_js_resolver.html` | 49 | 0 |
| **Produto** | **288** | **32** |
| **Testes** | **324** | **0** | [nao verificado]

Contagem obtida pelo diff e pelo tamanho do arquivo novo. Produto com **320 linhas de alteração total** e testes com **324/400 linhas**. [nao verificado]

## Imports e leitores

- Imports de apresentação, assinatura e guardas em `app/chamados/views_resolver.py:9,12,22,24,27`.
- Imports locais de identidade, seletor da disputa e trava do plantio em `app/chamados/services/validacao.py:1212,1220,1234,1277`.
- Extração dos leitores e da trilha compartilhada em `app/chamados/views_cobrar.py:176,405`.

Os testes vizinhos permanecem com suas expectativas originais. A Central e a IA conservam suas chamadas legadas ao executor. `app/chamados/views_cobrar.py:289,425`; `app/core/views_ia.py:145,186`

## Conferência pendente

HEAD conferido em `ae669b74f656690259d842c5dd0b15f57d0b7ee3`. Análise sintática Python por AST e `git diff --check` concluídos.

**[nao verificado]** Execução dos REDs, mutantes, testes vizinhos, suíte inteira, navegador, desempenho e import tardio contra o ar. [nao verificado]

LEI-AKITA: origem=app/chamados/services/validacao.py:1257 (BASE:1212), testemunha=app/chamados/services/lista_resolver_lavrada.py:305, RED=V1-V14, quem-mais-le=fila antiga/fio/IA, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:34 · sessao f5364b46f8f6 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | bloqueios confirmados 3 de 4 | perguntas de lei 1 | produto 7, testes 3 | proximo: construir volta 1 | onde: app/folha/management/commands/regerar_txt_dominio.py:92

## 1. Os quatro bloqueios

### B1 — Lista mensal diferente do arquivo. CONFIRMADO.

A sequência é possível pelas portas existentes:

1. O comando trava a empresa. `app/folha/management/commands/regerar_txt_dominio.py:65-70`
2. O classificador consulta os fechamentos e guarda o código Domínio 127 no item. `app/folha/export.py:922-928,978`
3. A edição do cadastro pode trocar o código para 456, travando o colaborador. `app/colaboradores/views.py:1575-1584`, `app/colaboradores/services/colaborador.py:72-91,152-162`
4. O montador consulta novamente os fechamentos, lê 456 e emite a linha. `app/folha/export.py:844-857`
5. O escritor guarda 127 na lista e 456 no arquivo. `app/folha/management/commands/regerar_txt_dominio.py:131-133`, `app/folha/models.py:224-240`

Isso viola a obrigação de guardar o código e a empresa usados na emissão. `app/docs/CORTES.md:2216`

**Cura na origem:** materializar uma única leitura dos fechamentos com seus colaboradores e entregar os mesmos objetos ao classificador e ao montador. Preservar a ordenação e os filtros existentes. `app/folha/export.py:844-857,922-928`, `app/ponto/models.py:489`

Quem mais faz essas leituras:

| Chamador | Situação | Onde |
|---|---|---|
| Tela mensal | Já compartilha os objetos | `app/folha/views.py:258-269,311,365` |
| Comando | Duas leituras | `app/folha/management/commands/regerar_txt_dominio.py:92-93` |
| PDF de validação | Duas leituras | `app/folha/validacao_pdf.py:65-73` |
| Vigia do TXT | Duas leituras | `app/folha/services/vigia_txt.py:231-232` |
| Simulação pelo gravado | Duas leituras e outra para os retidos | `app/folha/management/commands/simular_folha.py:64-88,120-134,153` |
| Montagem sem argumentos | Duas leituras internamente | `app/folha/export.py:842-851` |

A prévia mensal atual consulta o classificador, mas constrói um informativo de dias e motivos. A gaveta de rescisão atual ainda apresenta a posição do espelho. `app/folha/previa.py:45-105`, `app/folha/views_rescisao.py:53-58`

A simulação pelo lido e o comando de materialização do passivo já fornecem os fechamentos em mãos. `app/folha/management/commands/simular_folha.py:129-134`, `app/chamados/management/commands/materializar_passivo_validado.py:291-293`

### B2 — Lista posterior transforma incerteza em ausência. CONFIRMADO.

- Uma pessoa pode participar do mensal sem produzir linha. `app/folha/tests/test_lista_do_mensal.py:31,119-133`
- Depois do desligamento, o classificador a exclui. Os bytes podem permanecer idênticos. `app/folha/export.py:1004-1009`
- O comando completa o registro legado com a seleção atual e a origem `comando`. `app/folha/management/commands/regerar_txt_dominio.py:122-125`, `app/folha/models.py:233-245`
- `_mensais` olha a existência da lista e da pessoa, ignorando a origem. A falsa ausência elimina a exigência de confirmação. `app/folha/services/rescisao_veredito.py:34-38,85-99`

O contrato x₂, seção **O que barra**, responde expressamente ao caso da pessoa desligada entre as duas gerações. A incerteza do arquivo antigo permanece, conforme `app/docs/CORTES.md:2216`.

| Origem da lista | Pessoa presente | Pessoa ausente |
|---|---|---|
| `geracao` | Participação registrada | Ausência comprovada |
| `comando` posterior | Participação reconhecida pelo contrato | Desconhecido |
| Sem lista | Desconhecido | Desconhecido |

Fontes da distinção: `app/folha/models.py:134-141,228-245`, `app/docs/CORTES.md:2216`, contrato x₂ fornecido.

O único leitor funcional encontrado da tabela nova é `_mensais`. O comando consulta o carimbo para decidir se completa a lista. `app/folha/services/rescisao_veredito.py:25-38`, `app/folha/management/commands/regerar_txt_dominio.py:123`

### B3 — HE autorizada desaparece do informativo. CONFIRMADO.

1. A porta grava a autorização e agenda o recálculo após o ato. `app/ponto/portas/he.py:232-250`
2. A autorização pode permanecer gravada enquanto o recálculo está pendente ou falhou. `app/ponto/services/fechamento.py:2408-2430`
3. O comando de lavratura, na exportada, chama `retratar_exportada`. `app/ponto/management/commands/lavrar_dias_pagos.py:117-128`
4. O retrato atualiza os minutos da grade, a origem e `lavrado_em`, preservando as rubricas diárias de dinheiro. `app/ponto/services/dia_pago.py:551-557,604-611`
5. `_he_de_fora` considera suficiente o carimbo posterior à autorização. `app/folha/services/rescisao_txt.py:33-40`

**A prova monetária** está nas rubricas do `DiaPago` da versão motor, do colaborador e do dia correspondente:

- HE50 e HE100, lidas por `rubricas_do_dia`, sem somar novamente os subconjuntos noturno e feriado. `app/ponto/services/dia_pago.py:917-940,994-1021`
- Folga trabalhada, quando for essa a rubrica que contém a hora autorizada. `app/ponto/services/dia_pago.py:951-961`, `app/folha/export.py:457-463`

O carimbo também é atualizado pela apuração isolada de furo. Acrescentar somente um teste de `evento_origem` seria insuficiente. `app/ponto/services/dia_pago.py:738-750`

A quantidade lavrada precisa sustentar a incorporação da HE. Uma HE anterior de outra origem, mesmo com minutos suficientes, não prova por si só a incorporação dessa autorização. O modelo guarda totais diários e a decisão guarda a fotografia dos minutos autorizados. Lastro individual ligando aqueles minutos à lavratura [nao verificado]. `app/ponto/models.py:333-385,1355-1368`

Quando a incorporação estiver incerta, conservar a informação dos minutos excluídos. A autoridade do dinheiro continua sendo a lavratura. `app/docs/LEIS.md:115`, `app/docs/CORTES.md:2214`

### B4 — Dois desligamentos na mesma competência. RISCO CONFIRMADO EM MEMÓRIA.

A leitura integral do contrato x₂, dos cortes e das leis dá estas respostas:

- Uma montagem e uma fonte para os números. `app/docs/LEIS.md:60,115`
- Identidade da pessoa pelo cadastro. `app/docs/LEIS.md:109`, `app/docs/CORTES.md:2216`
- Vigência por pessoa e desligamento, correção com motivo escrito. `app/docs/CORTES.md:2214-2215`

Sequência:

1. Desligar grava a data da saída. `app/colaboradores/services/desligamento.py:230`
2. Reativar volta a pessoa para ativa e limpa essa data. `app/colaboradores/services/desligamento.py:315-337`
3. Desligar novamente aceita outra data. `app/colaboradores/services/desligamento.py:57-99`
4. O veredito reconhece apenas o episódio da data atual. `app/folha/services/rescisao_veredito.py:72-76,109-118`
5. A montagem volta ao início da competência e soma os dias inclusive. `app/folha/services/rescisao_txt.py:50,97`, `app/ponto/services/dia_pago.py:869-874`

**O mensal:** a pessoa reativada pode voltar à seleção normal, pois o veto de rescisão olha a data de demissão atual. O classificador não consulta a tabela de rescisões. O contrato manda preservar esse comportamento. `app/folha/export.py:57-63,1004-1009`

**Aplicação do princípio 7b:** esta cópia possui os modelos e a leitura individual, mas ainda não possui escritor de arquivo de rescisão. As rotas existentes geram o PDF do espelho. O único produtor encontrado dos registros de rescisão é a preparação dos testes. `app/folha/models.py:261-289`, `app/folha/urls.py:13-19`, `app/folha/views_rescisao.py:90-104`, `app/folha/tests/test_rescisao_veredito.py:39-44`

B4 perde a condição de bloqueio por reprodução com produtor existente. B2 e B3 têm produtores reais dos estados que provocam os defeitos e contrariam entregas expressas do contrato. Nenhuma emissão indevida de rescisão em produção foi demonstrada. `CLAUDE.md:166-173`

### Pergunta de lei única

Para uma pessoa, na mesma competência, dois desligamentos em datas diferentes podem admitir duas rescisões vigentes. Em uma janela com corte fixo há de 28 a 31 datas distintas, e o banco limita a vigência por pessoa e data da saída. Frequência real [nao verificado]. `app/ponto/janelas.py:23-47`, `app/folha/models.py:286-289`

Exemplo com 60 minutos já incluídos na primeira rescisão e 30 minutos adicionais antes da segunda: o desenho atual permite emitir 60 e depois 90, totalizando 150 minutos em arquivos referentes a 90 minutos lavrados. `app/folha/services/rescisao_txt.py:50,97`, `app/ponto/services/dia_pago.py:869-874`

- **A. Recusar nova rescisão de outro episódio na mesma competência**, informando o arquivo anterior. Custo potencial de 30 minutos a acertar pelo DP.
- **B. Permitir uma segunda rescisão com recorte exclusivo após a primeira saída.** Custo de tratar os intervalos, alterações de datas e vigências, exigindo regra adicional aprovada.

A opção A é a guarda mais restritiva que pode ser construída para impedir os 60 minutos duplicados. A decisão definitiva sobre o tratamento desses episódios permanece [nao verificado]. `CLAUDE.md:166-173`, `app/docs/CORTES.md:2214`

## 2. Fila

- **NOVO_ em disco.** Confirmado. O comando grava o arquivo antes da operação transacional da lista. O rollback do banco não desfaz essa escrita. Fila do comando mensal, cujo arquivo também serve à conferência em leitura. Consequência operacional em produção [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:108-136`
- **Rubrica fora do catálogo homologado.** Fila da homologação da Folha, a conferir antes da emissão efetiva da rescisão. O mensal tem o crivo, enquanto a rescisão passa diretamente pela montagem e pela validação de layout. Exigência específica e ocorrência real na rescisão [nao verificado]. `app/folha/export.py:1123-1129,1185-1210`, `app/folha/services/rescisao_txt.py:115-125`

## 3. PEDIDO DA CONSTRUÇÃO

PAPEL: construir  
OBRA: TXT-RESCISAO-DOMINIO — fatia 1, volta 1 de 2  
APETITE: produto 7 arquivos, testes 3 arquivos, exclusivamente o recorte abaixo.   [nao verificado]
BASE: @H@  
COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: fotografia divergente no mensal, falso conhecimento retroativo, HE autorizada ainda sem dinheiro incorporado e proteção provisória contra segunda rescisão sobreposta. `app/folha/management/commands/regerar_txt_dominio.py:92-125`, `app/folha/services/rescisao_txt.py:33-40`, `app/folha/services/rescisao_veredito.py:72-99`

ARQUIVOS:

- `app/folha/export.py:807` — compartilhar a leitura dos fechamentos.
- `app/folha/management/commands/regerar_txt_dominio.py:92` — usar essa leitura.
- `app/folha/validacao_pdf.py:65` — usar essa leitura.
- `app/folha/services/vigia_txt.py:231` — usar essa leitura.
- `app/folha/management/commands/simular_folha.py:120` — compartilhar a leitura no ramo gravado, inclusive com os retidos.
- `app/folha/services/rescisao_veredito.py:34` — preservar a incerteza e recusar provisoriamente outro episódio sobreposto.
- `app/folha/services/rescisao_txt.py:33` — conferir a incorporação monetária da HE.
- `app/folha/tests/test_lista_do_mensal.py:153,231,251`.
- `app/folha/tests/test_rescisao_veredito.py:61,125`.
- `app/folha/tests/test_rescisao_txt.py:323`.

leitores:

- Tela mensal — `app/folha/views.py:268,311`.
- Comando, PDF, vigia e simulador — `app/folha/management/commands/regerar_txt_dominio.py:92`, `app/folha/validacao_pdf.py:65`, `app/folha/services/vigia_txt.py:231`, `app/folha/management/commands/simular_folha.py:133`.
- Veredito mensal por pessoa — `app/folha/services/rescisao_veredito.py:25-38`.
- Dinheiro diário — `app/ponto/services/dia_pago.py:917,994`.

escritores:

- Mensal e participantes — `app/folha/models.py:214-245`.
- Cadastro — `app/colaboradores/services/colaborador.py:152-162`.
- Decisão de HE — `app/ponto/portas/he.py:232-250`.
- Lavratura monetária e retrato — `app/ponto/services/dia_pago.py:147,478`.
- Futuro escritor de rescisão — previsto em `app/folha/models.py:261-289`.

decisoes:

- Preservar a fotografia originais de código, empresa e pessoa, inclusive participantes sem linha. `app/docs/CORTES.md:2216`.
- Ausência histórica incerta exige confirmação e motivo. `app/folha/services/rescisao_veredito.py:90-99`, contrato x₂.
- Conservar a HE autorizada sem incorporação comprovada. `app/docs/LEIS.md:115`, `app/docs/CORTES.md:2214`.
- Guarda provisória do B4 por pessoa, mês e ano, entre empresas, sem retirar a segunda via nem a correção do mesmo episódio. `app/folha/services/rescisao_veredito.py:72-76,109-114`.
- Preservar o campo E1 na cópia indicada e sua precedência. `app/folha/services/rescisao_veredito.py:66-70,149`.

RED:

1. **B1.** Regra escrita: lista e linha têm o cadastro da mesma leitura. Alterar código 127 para 456 entre classificação e montagem, pelo caminho do comando. Conferir linha literal, hash e participante. Repetir a prova nos leitores afetados. Defeito a plantar: `linhas, _ = montar_linhas_export(e, MES, ANO, itens=itens)` com releitura do gravado. `app/folha/management/commands/regerar_txt_dominio.py:93`, `app/folha/tests/test_lista_do_mensal.py:231-285`.

2. **B2.** Regra escrita: completar lista retrospectiva não comprova a ausência. Gerar mensal legado com participante sem linha, desligá-lo, completar pelo comando idêntico, exigir confirmação e motivo. Provar também ausência com origem `geracao` e presença com origem `comando`. Defeito a plantar: `'ausente' if not a.participou else` ignorando a origem. `app/folha/services/rescisao_veredito.py:36`, `app/folha/tests/test_lista_do_mensal.py:153`, `app/folha/tests/test_rescisao_veredito.py:61`.

3. **B3.** Regra escrita: autorização permanece no informativo até haver incorporação monetária demonstrada. Caso de 30 minutos, com outra rubrica emitível, autorização, retrato apenas da grade, HE preexistente e posterior lavratura monetária efetiva. Após mudar somente a grade, trocar a expectativa `{}` pela permanência dos 30 minutos, pois nenhuma rubrica da HE mudou. Defeito a plantar: `if linha is None or decisao.atualizada_em > linha.lavrado_em:`. `app/folha/services/rescisao_txt.py:35`, `app/folha/tests/test_rescisao_txt.py:323-347`.

4. **B4.** Regra provisória restritiva antes do escritor: uma primeira vigência sobreposta impede nova emissão de outro episódio. Criar o histórico inicial, exercer reativação e novo desligamento, conferir recusa explícita e preservação da correção do mesmo episódio. Provar também competência distinta. Defeito a plantar: `p.data_demissao == saida and p.substituido_por_id is None` como única pesquisa de vigência impeditiva. `app/folha/services/rescisao_veredito.py:75`, `app/folha/tests/test_rescisao_veredito.py:125`.

GUARDA: mesmo mensal, mesmas linhas na mesma ordem, mesmos bytes CRLF com terminador final, mesmo SHA-256, mesma seleção, nome e carimbo de aprovação. Preservar o teste literal do mensal. `app/folha/export.py:556-584`, `app/folha/tests/test_lista_do_mensal.py:31,113-117,212-229`.

perguntas de lei: 1 — disposição definitiva da segunda rescisão na mesma competência.

PROIBIDO: motor_calculo_v2, qualquer escrita em competência exportada além da lista legada já aprovada, py_compile, criar __pycache__, except que engula erro, afrouxar ou pular teste, relógio solto, import novo dentro de função, rodar suite ou migrate, commit, incluir os dois itens da fila, alterar a regra do mensal. [nao verificado]

ENTREGA: diff dos arquivos autorizados, REDs literais, defeitos plantados e restaurados, guarda mensal e censo dos chamadores. A decisão definitiva do B4 precede a abertura do escritor de rescisão. `CLAUDE.md:166-177`

**Limite da conferência:** leitura estática. A cópia fornecida não contém metadados Git acessíveis para conferir HEAD ou árvore limpa. Hash do checkout, execução dos REDs, igualdade de bytes em produção e frequência dos quatro casos [nao verificado].

## 27/12 22:29 · sessao 182c192cde78 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | produto no total da volta: 75 de 100 | testes 313 | quedas explicadas 25 de 34 | proximo: identificar os avisos divergentes e o SQL residual | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:567

As 34 quedas se dividem em **9 de A, 14 de B e 11 de C**. B e C têm conserto localizado. Em A, oito quedas têm o mecanismo identificado, mas falta identificar os avisos divergentes. A nona excede efetivamente o teto de consultas restantes. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333,567`

A cópia veio sem `.git`. A contagem parte do diff fornecido em x_2. HEAD e limpeza da árvore [nao verificado].

## 1. A — As nove quedas

`sql_sem_avisos` exige primeiro uma quantidade exata de INSERTs de aviso. Depois retira três comandos SQL por aviso. A primeira asserção interrompe oito dos nove testes antes de verificar o custo restante. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333`

A operação emitida pelo escritor tem esta forma, reconstruída pela chamada ORM em `app/chamados/services/lista_resolver_lavrada.py:381-386`.

```sql
SAVEPOINT ...;
INSERT INTO "chamados_avisoresolver" (...) VALUES (...)
    ON CONFLICT DO NOTHING;
RELEASE SAVEPOINT ...;
```

| Queda | Causa imediata | Onde |
|---|---|---|
| A1. `test_uma_entrada_por_chamado_1_furo` | 8 avisos, esperava 6 | `app/chamados/tests/test_e4b_c12_uma_entrada.py:50` |
| A2. `test_uma_entrada_por_chamado_3_furos` | 10 avisos, esperava 8 | `app/chamados/tests/test_e4b_c12_uma_entrada.py:53` |
| A3. `test_RED_lote_da_tranca_remove_periodo_avulso_no_chokepoint` | 8 avisos, esperava 6 | `app/chamados/tests/test_e4b_c4_orm.py:114` |
| A4. `test_gate_da_premissa_fecha_com_dia_e_celula` | 2 avisos, esperava 1 | `app/ponto/tests/test_selo_chokepoint_escrita.py:487` |
| A5. `test_o_gate_custa_constante_por_chamado_no_chokepoint` | 8 avisos, esperava 6 | `app/ponto/tests/test_selo_chokepoint_escrita.py:590` |
| A6. `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` | 8 avisos, esperava 6 | `app/ponto/tests/test_selo_chokepoint_escrita.py:525` |
| A7. `test_registrar_batida_com_1_furo_vivo_que_fica` | 4 avisos, esperava 5 | `app/ponto/tests/test_selo_chokepoint_escrita.py:560` |
| A8. `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` | 10 avisos, esperava 8 | `app/ponto/tests/test_selo_chokepoint_escrita.py:530` |
| A9. `test_registrar_batida_com_3_furos_vivos_que_ficam` | 226 SQL restantes, teto 225 | `app/ponto/tests/test_selo_chokepoint_escrita.py:567` |

### Quem emite os avisos

- Tipo 4, julgamento da célula. Pode ocorrer também na batida comum, sem furo aberto. `app/ponto/portas/celula.py:1750-1752,1805-1807`
- Tipo 5, nascimento do chamado. `app/chamados/signals.py:220`
- Tipo 6, transição de estado do chamado. `app/chamados/models.py:338-341`
- Tipo 8, alteração do espelho dos marcos faltantes. `app/ponto/management/commands/detectar_ausencias.py:563`
- Tipo 9, fechamento da disputa. `app/chamados/signals.py:141`
- Tipos 10, 11 e 12, nascimento e decisão da pergunta. `app/chamados/signals.py:301-307`, `app/chamados/models.py:5365`

Os INSERTs dos avisos excedentes e do aviso ausente não aparecem integralmente no rastro fornecido. Sua atribuição individual [nao verificado].

A mudança para `Signal` conserva a emissão síncrona e o INSERT na mesma tabela. O seletor de `sql_sem_avisos` continua reconhecendo a consulta. `app/chamados/services/avisos_resolver.py:7-11`, `app/chamados/signals.py:19`

A9 passou pela retirada dos dez tripletos. Há uma consulta acima do teto restante. A consulta exata, seu escritor e sua incidência sem furo [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:557,567`

### Conserto de A

- A1–A8. Conferir tipo, escopo, pessoa, dia e origem de cada aviso. Corrigir duplicidade ou omissão na porta emissora, se houver. Só corrigir a expectativa quando estiver provada a legitimidade do aviso. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333`
- A3 e A5. A primeira medição já abortou. As pernas avulsa e sem gate precisam da mesma conferência. `app/chamados/tests/test_e4b_c4_orm.py:114`, `app/ponto/tests/test_selo_chokepoint_escrita.py:583-593`
- A9. Capturar SQL integral e origem com `connection.execute_wrapper`. Comparar a mesma fixture, relógio e memo frio. Se for carga diferida, carregar o campo na consulta de origem. Identificação e preço dessa cura [nao verificado].

**Batida de chão.** O aval admite a gravação curta isolada na transação e manda medir a mediana de 200 batidas antes e depois, com aumento máximo de 20 ms. O rastro não contém essa medição. `app/docs/CORTES.md:2495`

A eliminação integral do custo SQL do aviso exigiria mudar o desenho da gravação síncrona com ponto de retorno próprio. `app/docs/CORTES.md:2495`

## 2. B — As 14 quedas

### Nove registros deslocados

O próprio contrato declara que a linha integra a identidade do sítio e que deslocamentos exigem revisão do registro `CORPO`. Os nove sítios conservam função e operação, sem alteração de decorador demonstrada pelo diff x_2. `app/chamados/tests/e4b_c12_ast.py:17-29`

| Queda | Sítio registrado → atual | Conserto |
|---|---|---|
| B1 | `transicionar` 231 → 232 | Atualizar registro de `_aplicar` |
| B2 | `_aplicar` 502 → 503 | Atualizar registro de `_gravar_estado` |
| B3 | `_gravar_estado` 337 → 338 | Atualizar registro de `save` |
| B4 | `reconciliar` 709 → 710 | Atualizar registro de `_gravar_estado` |
| B5 | `cancelar` 881 → 882 | Atualizar registro de `_gravar_estado` |
| B6 | `analisar` 901 → 902 | Atualizar registro de `_gravar_estado` |
| B7 | `reabrir` 1547 → 1548 | Atualizar registro de `_gravar_estado` |
| B8 | `encerrar` 1845 → 1846 | Atualizar registro de `_gravar_estado` |
| B9 | `encerrar_por_competencia_trancada` 1865 → 1866 | Atualizar registro de `_gravar_estado` |

As linhas atuais são de `app/chamados/models.py`. As antigas estão em `app/chamados/tests/e4b_c12_ast.py:20-28`.

B10. `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` acusa os mesmos nove sítios. A atualização de `CORPO` resolve a identidade corrente, conservando o manifesto, a base congelada e `EXCECOES` vazio. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`, `app/chamados/tests/e4b_c12_ast.py:30`

### Quatro quedas da catraca do dia do fato

| Queda | Caso | Onde |
|---|---|---|
| B11 | `test_escritor_grava_o_dia_do_juiz`, `_nascer` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:342` |
| B12 | `test_a_catraca_MORDE`, `gravar_dia_do_fato(p, data_evento)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |
| B13 | Mesmo teste, mutante `gravar_dia_do_fato(p, _dia_fato)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |
| B14 | Mesmo teste, mutante `setattr(cls, 'data_evento', data_evento)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |

A catraca interpreta a keyword `data_evento=` em `dict(...)` como escrita. A linha acusada guarda a fotografia anterior da pergunta para avisar a origem após a costura. `app/chamados/models.py:3637,3681`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126-136`

Conserto de uma linha, em `app/chamados/models.py:3637`.

```python
anterior = {'chamado_destino_id': ex.chamado_destino_id, 'colaborador_id': ex.colaborador_id, 'data_evento': ex.data_evento}
```

A escrita real permanece em `gravar_dia_do_fato`, na linha 3691. O RED de fotografia anterior já existe em `app/chamados/tests/test_e4_expand.py:391-421`.

## 3. C — As 11 quedas

| Queda | Caso | Onde |
|---|---|---|
| C1 | Escolha das 19h, avulsa | `app/ponto/tests/test_justificativa_entrada_c13.py:212` |
| C2 | Escolha das 19h, lote | `app/ponto/tests/test_justificativa_entrada_c13.py:212` |
| C3 | Formulário de 48h, avulsa | `app/ponto/tests/test_justificativa_entrada_c13.py:201` |
| C4 | Formulário de 48h, lote | `app/ponto/tests/test_justificativa_entrada_c13.py:201` |
| C5 | Resposta à justificativa pendente | `app/ponto/tests/test_justificativa_entrada_c13.py:223` |
| C6 | Célula ligada, dia canônico | `app/ponto/tests/test_justificativa_celula_c14.py:51` |
| C7 | Preservação da entrada vinculada | `app/ponto/tests/test_justificativa_celula_c14.py:81` |
| C8 | Cobrança sem célula | `app/ponto/tests/test_justificativa_celula_c14.py:68` |
| C9 | Entrada do turno aberto | `app/ponto/tests/test_dia_batida_leitores_c10.py:297` |
| C10 | Entrada pelo dia do turno | `app/ponto/tests/test_dia_batida_leitores_c10.py:291` |
| C11 | Anotação que destroca tipo | `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:220` |

C1–C10 compartilham o mesmo dublê `Chamado`. A porta de vínculo agora usa `atualizado_em` e `colaborador_id` para emitir o aviso 8 depois do save. Ambos existem no modelo ORM, com `atualizado_em` declarado `auto_now=True`. `app/ponto/tests/test_justificativa_entrada_c13.py:57-64`, `app/chamados/services/vinculos.py:82-92`, `app/chamados/models.py:53,83`

Conserto comum. Acrescentar ao dublê `colaborador_id = 7` e `atualizado_em = instante(DIA, 8)`. O segundo atributo faltante provocaria outra exceção após corrigir o primeiro. `app/ponto/tests/test_justificativa_entrada_c13.py:57,120`

C11. A função real `dias_do_salvamento` tem `criada=False` por padrão. O dublê exige o argumento. Corrigir a assinatura da lambda para `lambda b, *, criada=False:`. `app/ponto/turnos.py:3302-3306`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`

Os objetos e as chamadas desses caminhos produtivos estão conformes ao contrato real. `app/ponto/services/justificativa.py:106-124`, `app/ponto/registro_batida.py:387-392`

## 4. O preço

| Alteração | Produto adicional no diff da volta | Teste adicional | [nao verificado]
|---|---:|---:|
| Nove posições de `CORPO` | 0 | 9 |
| Literal `anterior`, models.py:3637 | 0¹ | 0 |
| Dois atributos do dublê C13 | 0 | 2 |
| Assinatura do dublê C15n | 0 | 1 |
| A1–A8, três substituições de expectativas, se justificadas | 0 | 0² |
| A9, cura na origem | [nao verificado] | [nao verificado] |
| RED adicional do aviso 8 na justificativa, `test_porta_vinculos.py:242` | 0 | 2 |

¹ A linha substituída já integra as 75 entradas do x_2.
² As três expectativas já integram linhas novas do x_2.

**Subtotal dos consertos comprovados: 75 linhas de produto e 325 de teste.** Com o RED adicional, 327 de teste. Restam 25 linhas de produto para A. Contagem derivada do x_2 fornecido, mais as alterações acima. [nao verificado]

As 313 entradas de teste atuais já excedem o teto de 220 em 93. Isso vai ao RELATO conforme x_1, item 4. O teto de produto permanece 100. O preço fechado de A [nao verificado]. [nao verificado]

## 5. Vizinhos fora dos três apps

Módulos identificados pela cobrança de escritores, identidade, consultas ou portas relacionadas. A execução individual dos 99 contratos [nao verificado].

- `core.tests.test_censo_escritas` — `app/core/tests/test_censo_escritas.py:182-253`
- `core.tests.test_contract_escritores_estado` — `app/core/tests/test_contract_escritores_estado.py:227`
- `core.tests.test_contract_trilha` — `app/core/tests/test_contract_trilha.py:62`
- `core.tests.test_contract_direcao_a16` — `app/core/tests/test_contract_direcao_a16.py:24`
- `core.tests.test_o20_contrato_julga_codigo` — `app/core/tests/test_o20_contrato_julga_codigo.py:66`
- `core.tests.test_tripwire_contagem_de_pendencia` — `app/core/tests/test_tripwire_contagem_de_pendencia.py:368`
- `core.tests.test_selo_performance` — `app/core/tests/test_selo_performance.py:406-414`
- `core.tests.test_expiracao_aberta_leitores` — `app/core/tests/test_expiracao_aberta_leitores.py:150`
- `api.tests.test_f2_teto_consultas_app` — `app/api/tests/test_f2_teto_consultas_app.py:54`
- `api.tests.test_rotulo_da_espera_no_app` — `app/api/tests/test_rotulo_da_espera_no_app.py:275`
- `api.tests.test_contract_mensageria_le_o_juiz` — `app/api/tests/test_contract_mensageria_le_o_juiz.py:52`
- `colaboradores.tests.test_situacional_um_montador` — `app/colaboradores/tests/test_situacional_um_montador.py:206`
- `folha.tests.test_dono_cadastral_do_dia` — `app/folha/tests/test_dono_cadastral_do_dia.py:958`
- `pautas.tests.test_atomicidade_contador` — `app/pautas/tests/test_atomicidade_contador.py:13-16`

## 6. Pedido ao construtor

**PAREI no preço.** As nove quedas de A ainda impedem fechar a lista de curas e garantir o teto de produto. O dado necessário é a sequência integral dos SQLs, com a identidade dos avisos, nos cenários de `app/ponto/tests/test_selo_chokepoint_escrita.py:496-593`.

Emitir agora um pedido de construção fechado exigiria assumir a legitimidade dos avisos divergentes e a origem do SQL excedente. Ambos [nao verificado].

## 27/12 22:28 · sessao bcd57bb7d399 · - · - · origem=Ronald (tmux)

A tem nove quedas. Oito são de expectativa exata sobre INSERT de aviso, e uma é de teto residual. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333,363,487,522,557,567`.

- Seis quedas por expectativa `n+5`: foram 8 e 10 INSERTs, contra 6 e 8 esperados. A comparação falha antes da retirada dos avisos. `app/ponto/tests/test_selo_chokepoint_escrita.py:522`.
- Uma por expectativa 1, com 2 INSERTs no fechamento isolado. `app/ponto/tests/test_selo_chokepoint_escrita.py:487`.
- Uma por expectativa 5, com 4 INSERTs no cenário em que um furo permanece. `app/ponto/tests/test_selo_chokepoint_escrita.py:557`.
- Uma com 226 consultas restantes, contra teto 225, após retirada dos dez tripletos de aviso. O SQL excedente, sua autoria e sua existência sem furo são [não verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:557,567`.

Cada aviso síncrono custa `SAVEPOINT`, `INSERT INTO "chamados_avisoresolver" ... ON CONFLICT DO NOTHING`, `RELEASE SAVEPOINT`. A mudança para `Signal` conserva essa escrita. `app/chamados/services/avisos_resolver.py:7-11`, `app/chamados/signals.py:19`, `app/chamados/services/lista_resolver_lavrada.py:371-386`.

Os tipos possíveis são 4 da célula julgada, 5 do chamado nascido, 6 da transição, 8 do espelho de marcos alterado, 9 da disputa fechada, 10 da pergunta criada e 11/12 do ato da pergunta. A identificação exata dos avisos excedentes e ausentes é [não verificado]. `app/ponto/portas/celula.py:1750-1752,1805-1807`, `app/chamados/signals.py:141,220,301-307`, `app/chamados/models.py:341,5365`, `app/ponto/management/commands/detectar_ausencias.py:563`.

O aviso de célula também pode existir na batida comum. A batida em si não recebe aviso de nascimento. `app/ponto/registro_batida.py:237-244`, `app/ponto/signals.py:168-171`, `app/chamados/tests/test_avisos_resolver_chamados.py:89-103`. O aval original admite a gravação curta isolada na transação e exige comparação de medianas de 200 batidas, com limite de aumento de 20 ms. `app/docs/CORTES.md:2495`. A medição de latência é [não verificado].

Corte provisório de teste de três linhas para as expectativas 2, `n+7` e 4 no caso de um furo, condicionado à identificação dos avisos e às pernas restantes dos mutantes. O preço do produto para a consulta residual permanece [não verificado]. Plantar RED da atribuição com `execute_wrapper`, preservar contagens exatas, tripletos, callbacks, comparação dos ramos reais/mutados e teto residual. A prova do SQL excedente antecede qualquer cura na origem. [nao verificado]

## 27/12 22:28 · sessao 855d9dc6c8ac · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 6284adc57565861012a0aa4abae51a449ac755f7 | proximo: primeira volta de correcao | onde: app/folha/management/commands/regerar_txt_dominio.py:92

**Bloqueios**

1. **B1b — lista mensal pode divergir do arquivo.** O comando classifica, depois consulta novamente os fechamentos e os códigos dos colaboradores. Entre essas consultas, a edição do cadastro pode trocar o código de 127 para 456. O TXT leva 456 e a lista guarda 127. A edição trava o colaborador, enquanto o comando trava a empresa. Viola a fotografia exigida pelo contrato. `app/folha/management/commands/regerar_txt_dominio.py:69,92-93` · `app/folha/export.py:844-857,978` · `app/colaboradores/views.py:1575-1584` · `app/colaboradores/services/colaborador.py:72-91`.
   - RED: ampliar `test_codigo_e_empresa_sao_os_do_dia` para o comando, com edição entre classificação e montagem. O teste atual muda o cadastro depois da montagem. `app/folha/tests/test_lista_do_mensal.py:231-246`.

2. **B1d — lista retroativa transforma incerteza em ausência comprovada.** Gerar mensal legado com uma pessoa que entrou sem emitir linha; desligá-la; executar `regerar_txt_dominio --aplicar` com bytes idênticos; consultar sua rescisão. O comando completa a lista conforme a seleção atual. O veredito ignora a origem `comando`, declara ausência comprovada e pode liberar sem confirmação. Contraria o tratamento da incerteza do passado aprovado em x₃. `app/folha/management/commands/regerar_txt_dominio.py:122-125` · `app/folha/models.py:233-245` · `app/folha/services/rescisao_veredito.py:34-38,85-99`.
   - RED: combinar `test_comando_identico_completa_lista_legada` com R4, desligando a pessoa sem linhas antes de completar a lista. Esperar confirmação obrigatória. `app/folha/tests/test_lista_do_mensal.py:153` · `app/folha/tests/test_rescisao_veredito.py:61`.

3. **B1c — HE autorizada desaparece do informativo sem incorporação ao dinheiro lavrado.** Após autorização ainda pendente de recálculo, o comando `lavrar_dias_pagos`, numa competência exportada, pode atualizar somente a grade e o carimbo. `_he_de_fora` passa a considerar a HE incorporada. Havendo outra rubrica a lançar, a rescisão pode sair omitindo essa HE do registro do que ficou de fora. `app/ponto/portas/he.py:232-250` · `app/ponto/management/commands/lavrar_dias_pagos.py:125` · `app/ponto/services/dia_pago.py:551-557,604-611` · `app/folha/services/rescisao_txt.py:33-40`.
   - O próprio teste reproduz a condição e cobra a resposta errada, `{}`, após mudar somente a grade. A expectativa contratual de conservar a HE excluída falharia em `test_he_autorizada_ainda_nao_lavrada`. `app/folha/tests/test_rescisao_txt.py:323-344`.

4. **B1d/B1c — dois desligamentos na mesma competência podem repetir dinheiro.** Gerar rescisão, reativar a pessoa e desligá-la novamente com outra data na mesma competência. A segunda saída ganha outro episódio e soma novamente os dias anteriores já incluídos na primeira rescisão. A mesma sequência permite que uma correção da data da saída seja tratada como geração nova. `app/colaboradores/services/desligamento.py:230,315-337` · `app/folha/services/rescisao_veredito.py:72-76,109-127` · `app/folha/services/rescisao_txt.py:50,97` · `app/ponto/services/dia_pago.py:869-874`.
   - RED: ampliar R10 para duas saídas na mesma competência, com uma rubrica lavrada antes da primeira. O contrato não fecha o tratamento desse dinheiro sobreposto. Dúvida bloqueia pelo `CLAUDE.md:166-172`. `app/folha/tests/test_rescisao_veredito.py:125`.

**Fila**

- **B1b:** falha da lista desfaz o registro no banco, mas o comando já deixou o TXT `NOVO_` em disco. O teste de atomicidade cobre a tela e o escritor, faltando o comando. `app/folha/management/commands/regerar_txt_dominio.py:108-136` · `app/folha/tests/test_lista_do_mensal.py:190-210`.
- **B1c:** rubrica mapeada, numérica e fora do catálogo homologado passa na rescisão. O mensal a retém. O efeito na importação e a exigência específica de homologação na rescisão estão [nao verificado]. `app/folha/export.py:1123-1129,1185-1210` · `app/folha/services/rescisao_txt.py:115-125`.

**Demais conferências**

- **Mensal:** a montagem, a serialização e o hash permanecem os mesmos pelo diff. A tela registra a lista junto ao arquivo. O comando idêntico com lista conhecida preserva o registro. Igualdade em produção [nao verificado]. `app/folha/views.py:311,335,362-366` · `app/folha/models.py:214-245` · `app/folha/tests/test_lista_do_mensal.py:153-187,212-229`.
- **Exportada:** a única escrita nova em registro anterior completa os três campos da lista legada, expressamente autorizada. A migration acrescenta campos anuláveis e tabelas, preservando o acervo inclusive na reversão. `app/folha/models.py:242-245` · `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:24-105`.
- **Soma:** versão motor, linhas diárias, intervalo inclusivo, cobertura por grade/falta/turno fechado, recusa por buraco e arredondamento por parcela. DSR e banco ficam fora. `app/folha/services/rescisao_txt.py:71-119` · `app/ponto/services/dia_pago.py:836-874` · `app/ponto/services/fechamento.py:1233-1289`.
- **Resposta:** precedência da data de início, veto do mensal vigente, marca externa, confirmação por histórico/transferência registrada e saída parcial estão presentes. Correção exige motivo e episódio vigente. `app/folha/services/rescisao_veredito.py:41-52,66-127`.
- **Identidade:** mensal e rescisão cruzam por PK da pessoa, inclusive entre empresas. Código Domínio é usado na emissão. `app/folha/services/rescisao_veredito.py:25-38,72-76` · `app/folha/models.py:235-240`.
- **Trava:** empresas por PK, depois colaborador, releitura do cadastro e novo veredito dentro da transação do chamador. A leitura pública não contém escrita direta. `app/folha/services/rescisao_veredito.py:55-149`.
- **Testes:** há expectativas literais de linhas, bytes, motivos e identidade. A exceção relevante encontrada é a expectativa da HE do bloqueio 3. `app/folha/tests/test_lista_do_mensal.py:212-229` · `app/folha/tests/test_rescisao_txt.py:98-159,323-344`.

Leitura estática. Execução dos REDs, os 38 defeitos declarados, estado de produção e confirmação independente do hash do checkout [nao verificado].

## 27/12 22:28 · sessao 6f73a1c3be37 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e guardas, opus verificar E1 | onde: app/colaboradores/models.py:47

E1 construído na BASE indicada. [Entrega completa em r.md](/tmp/tmp.Tfrw7xiDqv/r.md), com as oito decisões, os nove testes, os mutantes literais, as consultas e a dependência para E2. [nao verificado]

| Inclusões | Linhas | Teto |
|---|---:|---:|
| Produção | 81 | 180 |
| Testes | 180 | 180 | [nao verificado]
| **Total** | **261** | **360** |

**Mutantes descritos para o Code**

- Aceitar data nula, trocar `>` por `>=` ou dispensar o corte na correção e competência anterior. `app/folha/services/rescisao_veredito.py:72-75`.
- Converter POST omitido em nulo ou usar o relógio como default. `app/colaboradores/views.py:631`.
- Retirar a permissão, a trilha estrita ou restaurar o `save()` integral. `app/colaboradores/views.py:600`, `app/colaboradores/services/estrutura.py:28,46-48`.
- Liberar o campo no admin. `app/colaboradores/admin.py:20`.
- Antecipar a leitura à trava ou aplicar o corte ao mensal. `app/folha/services/rescisao_veredito.py:139-153`, `app/folha/export.py:958`.

O leitor para E2 é `ler_data_inicio_rescisao`, definido em `app/folha/services/rescisao_veredito.py:55`.

AST e `git diff --check` conferidos. RED na BASE, morte dos mutantes, suíte, migrations e medições de consultas **[nao verificado]**. [nao verificado]

Juízes novos = 0. Escritores novos = 0. `app/core/portas.py:460`, `app/colaboradores/services/estrutura.py:32-49`.

## 27/12 22:27 · sessao 982d07858540 · - · - · origem=Ronald (tmux)

B: 14 quedas explicadas, com custo de 9 linhas novas de teste e nenhuma linha adicional no diff de produto. [nao verificado]

- Nove registros de `CORPO` deslocados em uma linha. O próprio contrato exige a revisão dessas posições, conservando os nove escritores nominais e a lista de exceções vazia (`app/chamados/tests/e4b_c12_ast.py:17-30,222-225`).
- A décima queda verifica os mesmos nove registros na árvore atual (`app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`). A base congelada e o manifesto permanecem válidos.
- As quatro restantes são provocadas por `dict(data_evento=ex.data_evento, ...)`, uma leitura que a catraca interpreta como escrita (`app/chamados/models.py:3637`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126-136`). Trocar por literal de dicionário mantém a fotografia anterior e preserva a cobrança do escritor real em `models.py:3691`. Essa linha já integra as 75 entradas de produto.
- O RED da fotografia anterior existe em `app/chamados/tests/test_e4_expand.py:391-421`, com a asserção do aviso da origem anterior.

Execução dos consertos e mutantes [nao verificado].

## 27/12 22:27 · sessao 9a3d5fbdacdf · - · - · origem=Ronald (tmux)

- C13: cinco quedas em `app/ponto/tests/test_justificativa_entrada_c13.py:192,205,216`. C14: três em `app/ponto/tests/test_justificativa_celula_c14.py:47,66,76`. C10: duas em `app/ponto/tests/test_dia_batida_leitores_c10.py:289,293`. Todas usam o mesmo dublê `Chamado` de C13:57.
- A porta passa a ler `atualizado_em` e `colaborador_id` para emitir o aviso 8 após o save. Ambos existem no modelo real (`app/chamados/services/vinculos.py:66,82-92`, `app/chamados/models.py:53,83`). O ORM entrega o chamado pelos caminhos de `app/ponto/services/justificativa.py:16-40,106-124`. O `auto_now` já é cobrado pelo teste ORM em `app/chamados/tests/test_porta_vinculos.py:237-242`.
- Conserto comum, duas linhas de teste em C13:57: `colaborador_id = 7` e `atualizado_em = instante(DIA, 8)`. A primeira previne a próxima exceção que surgiria após resolver a segunda. Os três conjuntos usam colaborador 7 (`C13:120`, `C14:14`, `C10:303`). [nao verificado]
- C15n: uma queda em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:214-223`. A chamada produtiva de `dias_do_salvamento(batida)` é legítima para batida existente (`app/ponto/registro_batida.py:338-346,387-392`), pois `criada=False` é o padrão real (`app/ponto/turnos.py:3302-3306`). Uma linha de teste em C15n:84, acrescentando esse padrão à lambda.

Preço mínimo C: **0 produto, 3 teste**. Acrescentar duas linhas em `app/chamados/tests/test_porta_vinculos.py:242` para verificar `criado_em` do aviso 8 igual a `ch.atualizado_em` mata o mutante que suprime o aviso específico da justificativa. O aviso 2 já é cobrado pelos atos de retratar/restaurar/apagar em `app/chamados/tests/test_avisos_resolver_chamados.py:104-121`. Nenhum teste executado [nao verificado].

## 27/12 22:18 · sessao fe078bac0aac · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: A e B entregues na cópia | próximo: RED-CERTO, mutantes e verificação pela sessão | onde: app/api/views.py:1180

## A — Confirmação de leitura

**A1.** O GET grava os carimbos da fotografia, consulta a quantidade restante e renderiza a resposta dentro da mesma transação. Uma exceção durante a montagem provoca rollback. `app/api/views.py:1180-1193`

**A2.** As confirmações unitária e em lote constroem o JSON dentro de `transaction.atomic()`. O lote conserva o número efetivamente atualizado pelo escritor. `app/chamados/views.py:1253-1268`

**A3.** Os detalhes local e GLPI continuam utilizando o confirmador existente após a renderização. `app/chamados/views.py:249-254,307,587`

### REDs A

Todos os resultados de execução abaixo estão [nao verificado]. As quedas são previstas por inspeção.

| RED | Queda esperada na BASE | Mutante a plantar |
|---|---|---|
| A-R1 | M1 permanece carimbada após falha do renderizador. `test_chamado_interno_fatia2.py:235` | Trocar `with transaction.atomic():` por `if True:` no GET. `app/api/views.py:1180` |
| A-R2 | A fotografia já era protegida na BASE. O teste combinado com B-R4 falha pela ausência do número posterior. `test_chamado_interno_fatia2.py:248` | Retirar `pk__in=followup_ids` do escritor. Em mutação separada, retirar `**{campo + '__isnull': True}` do escritor canônico. `app/api/views.py:1182`, `app/chamados/services/nota.py:138` |
| A-R3 | A mensagem fica carimbada quando `JsonResponse` lança exceção. `test_chamado_interno_fatia2.py:283` | Trocar `with transaction.atomic():` por `if True:` na unitária. `app/chamados/views.py:1253` |
| A-R4 | A falha do JSON deixa o lote carimbado. `test_chamado_interno_fatia2.py:291` | Trocar `with transaction.atomic():` por `if True:` no lote. `app/chamados/views.py:1265` |

O teste de A-R2 também exige uma única chamada ao escritor, uma única renderização e preservação do primeiro carimbo após a repetição. `app/chamados/tests/test_chamado_interno_fatia2.py:248-281`

## B — Seleção, gaveta e número

- **B1.** O predicado compartilhado exige autoria DP/RH humana e carimbo nulo. A seleção parte do universo autorizado e conta chamados distintos, independentemente do estado. `app/chamados/services/pergunta_no_app.py:134-160`
- **B2.** Os cartões e as abas utilizam as mensagens previamente carregadas, avaliadas pelo mesmo predicado. `app/chamados/services/fio.py:621-625`, `app/chamados/views.py:696,739-740`
- **B3 e B4.** A gaveta apresenta primeiro todos os marcados. O histórico recebe os filtros de data, o limite de 50 e os chamados correntes com notas legadas. Ambos utilizam o destino local ou GLPI. `app/chamados/views_arquivar.py:209-224`, `app/templates/chamados/partials/_meus_arquivados.html:8-42`
- **B5.** O GET conserva a novidade da fotografia entregue e inclui `chamados_nao_lidos` calculado após o carimbo. `app/api/views.py:1117-1132,1180-1193`
- **B6 e B7.** Android 35 e PWA recebem a quantidade verdadeira. Os dois kernels entregam zero na chave legada e preservam o badge de perguntas. A projeção mantém a prioridade consumida pelo painel do colaborador. `app/api/painel_do_app.py:49-50`, `app/core/views.py:253-273`, `app/api/views.py:329-387`, `app/api/views_core.py:311-367`, `app/chamados/services/pergunta_no_app.py:160-171`

### REDs B

| RED | Queda esperada na BASE e teste | Mutante literal proposto | [nao verificado]
|---|---|---|
| B-R1 | Número diferente de 4. `app/chamados/tests/test_chamado_interno_fatia2.py:358` | Substituir a contagem de chamados pela contagem dos followups elegíveis. Separadamente, acrescentar `status_local__in=VIVOS`, substituir `chamados_do_colab(colab)` por `ChamadoColaborador.objects.all()` ou retirar `origem_mensagem_dp='pessoa'`. `app/chamados/services/pergunta_no_app.py:136-160` |
| B-R2 | Seção de marcados ausente. `app/chamados/tests/test_c3_meus_arquivados.py:73` | Aplicar os filtros `criado_em__date__gte` e `criado_em__date__lte` aos marcados, acrescentar `[:50]` à seleção superior ou retirar `.exclude(pk__in=[c.pk for c in marcados])` do histórico. `app/chamados/views_arquivar.py:209-224` |
| B-R3 | Número inicial e seção superior ausentes. `app/chamados/tests/test_chamado_interno_fatia2.py:372` | Trocar o seletor de destino da seção superior por `{% url 'chamados:detalhe_local' c.pk as detalhe %}`. Separadamente, acrescentar uma exclusão de `ENCERRADOS` à confirmação de leitura do detalhe. `app/templates/chamados/partials/_meus_arquivados.html:11`, `app/chamados/views.py:249-254` |
| B-R4 | `chamados_nao_lidos` ausente da resposta. `app/chamados/tests/test_chamado_interno_fatia2.py:248` | Mover a expressão `chamados_nao_lidos_do_colab(colab).count()` para antes do escritor ou retirar `pk__in=followup_ids`. Outra mutação consiste em atribuir o número a `resposta.data` após `resposta.render()`. `app/api/views.py:1180-1193` |
| B-R5 | O renderizador deixa de receber o número posterior esperado. `app/chamados/tests/test_chamado_interno_fatia2.py:301` | Trocar `with transaction.atomic():` por `if True:`. `app/api/views.py:1180` |
| B-R6 | Mensagens automáticas ou legadas recebem marcador. `app/chamados/tests/test_meu_atendimento_caracterizacao.py:94` | Trocar `fu.novo_colaborador` por `fu.autor_tipo == 'dp_rh' and not fu.lido_colaborador_em`. Separadamente, restaurar a supressão persistente por `chamLidos` após o primeiro POST bem-sucedido. `app/templates/chamados/partials/_card_atendimento.html:61`, `app/templates/chamados/meu_atendimento.html:170-191` |
| B-R7 | Ícone Chamados recebe zero e chaves legadas apresentam a conta anterior. `app/core/tests/test_dashboard_badge.py:83` | Trocar `numero=chamados` por `numero=avisos` ou `numero=0`. Restaurar `'chamados_nao_lidos': chamados_nao_lidos` nos kernels. `app/api/painel_do_app.py:50`, `app/api/views.py:372`, `app/api/views_core.py:354` |
| B-R8 | A autoria indeterminada entra na conta antiga. `app/core/tests/test_dashboard_badge.py:83` | Retirar `origem_mensagem_dp='pessoa'` do predicado ou substituir `chamados_nao_lidos_do_colab(colab).count()` por `0` na projeção. `app/chamados/services/pergunta_no_app.py:136,160` |

Execução dos REDs e morte dos mutantes [nao verificado].

### Controles

Os testes abrangem os seis módulos internos, titular alheio, titular gestor, consulta administrativa, pergunta vinculada a interno, repetição da leitura e preservação de carimbos antigos. `app/chamados/tests/test_chamado_interno_fatia2.py:167-202,248-281,358-444`

A gaveta tem uma comparação de quantidade de consultas com um e 53 chamados marcados. O custo efetivo está [nao verificado]. `app/chamados/tests/test_c3_meus_arquivados.py:85-108`

## Testes vizinhos alterados de propósito [nao verificado]

| Arquivo | Alteração autorizada pelo aval |
|---|---|
| `app/chamados/tests/test_chamado_interno_fatia2.py:77,235-445` | Autoria humana, confirmação transacional, alcance e supressão legada. “O carimbo do GET do app valer so para o que ele entregou.” |
| `app/chamados/tests/test_c3_meus_arquivados.py:73` | Marcados visíveis independentemente das datas e do limite do histórico. “Mostra em cima, marcados [...] de qualquer data.” |
| `app/chamados/tests/test_meu_atendimento_caracterizacao.py:86-117` | Segunda mensagem humana volta a marcar. “Mensagem nova em chamado ja visto na lista tambem marca.” |
| `app/chamados/tests/test_e3_app_orm.py:28-78` | Encerrados incluídos, conta verdadeira e apresentação legada suprimida. “O numero [...] e so o que a pessoa consegue achar e zerar.” |
| `app/core/tests/test_dashboard_badge.py:42-138` | Chamados e Avisos apresentam suas quantidades, com dois chamados e três perguntas. “O numero volta ao icone Chamados no app e na PWA.” |
| `app/core/tests/test_tela_do_colab_navegador_chromium.py:59-85,274` | Fotografia dos dublês com autoria humana, registros automáticos e legados. “Texto que o sistema escreve sozinho [...] nao conta.” |
| `app/api/tests/test_painel_do_app.py:145-158` | Número verdadeiro no painel 35 e supressão legada. “O numero volta ao icone Chamados no app.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74-110,141-188` | Extração AST da seleção compartilhada e equivalência dos kernels. “O numero conta as escritas depois do pouso.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:115-191` | Painel com quantidade verdadeira e contratos legados revistos. Mesmo aval do número alcançável. |
| `app/colaboradores/tests/ui_painel_fontes.py:31-35` | Atualização dos alvos literais dos mutantes de precedência, acompanhando as chaves legadas. |
| `app/core/tests/test_tripwire_contagem_de_pendencia.py:81,141,371-377` | Declaração de contagem por estado retirada e teto reduzido de 24 para 23, conforme a inclusão de encerrados e a regra do próprio selo. |

O alvo de autoria da E3 continua situado dentro de uma definição de função, compatível com seu instrumento de mutação. `app/chamados/services/pergunta_no_app.py:134-136`, `app/chamados/tests/e3_mutantes.py:89-90,181-192`

## Apetite

Contagem por `git diff --numstat`, com registro de A antes da construção de B.

| Parte | Produção entram | Produção saem | Testes entram | Testes saem | [nao verificado]
|---|---:|---:|---:|---:|
| A | 22/45 | 12 | 35/100 | 1 |
| B | 78/200 | 47 | 256/350 | 68 |
| Total | 100 | 59 | 291 | 69 |

## Conferência e entrega

- Análise sintática dos arquivos Python alterados, equivalência AST dos dois `api_me` e `git diff --check` conferidos por inspeção estática.
- A instalação local do DRF não estava disponível ao interpretador. O projeto declara a versão 3.17.1. A integração efetiva da renderização está [nao verificado]. `app/requirements.txt:14`
- Caso de origem em produção, consultas efetivas, RED antecedente, mutantes, navegador e suíte inteira [nao verificado]. [nao verificado]

**LEI-AKITA.** Origem em `app/chamados/services/pergunta_no_app.py:134-160`, testemunha em `app/chamados/services/janela_colab.py:49-53`, escritor em `app/chamados/services/nota.py:132-139`. Juízes novos = 0.

Próximo portão da sessão conforme `CLAUDE.md:150-177` e `app/docs/CORTES.md:2279-2281`.

_7724 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
