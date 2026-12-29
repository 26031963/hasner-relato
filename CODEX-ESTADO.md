# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 20:09** · publicado em **29/12/2026 20:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 20:09 · sessao 0ca80bbcae4d · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir alcance da empresa histórica | onde: app/core/media_protegida.py:85-91

**Os três bloqueios anteriores fecharam.**

- Alcance integral passou a depender do perfil da conta. A lista permanece idêntica à anterior, preservando o comportamento dos consumidores de `get_colaboradores_visiveis`. (`app/colaboradores/mixins.py:243-260`)
- Holerite sem empresa reconhecida exige alcance integral. (`app/core/media_protegida.py:87-91`)
- Os dois índices são concorrentes e a migration está fora da transação. (`app/ponto/migrations/0084_indice_das_selfies.py:6-12`)

**1. Colaborador**

- Selfies próprias, inclusive legadas, e foto cadastral continuam acessíveis. (`app/core/media_protegida.py:31-35,125-126`)
- Ausência, carta, caderno, chamado e holerite continuam recusados ao colaborador comum pela porta `/media`. (`app/core/media_protegida.py:115-131`, x_1)
- Anexo autorizado do chamado, holerite próprio pelo site, aplicativo e link assinado continuam disponíveis pelas respectivas portas. (`app/relatorios/views.py:1078-1105`, `app/holerite/views.py:1416-1488`, `app/api/views.py:1238-1275`)
- Nenhuma perda identificada para o colaborador comum nessas pastas.

**2. Conta de equipe**

- Os dez campos `upload_to` do censo x_5 estão contemplados. Os direitos cumulativos e todos os titulares são conferidos. (`app/core/media_protegida.py:19-91`)
- Os três escritores de conteúdo em banco pertencem às portas diretas da fatia seguinte. (`app/relatorios/models.py:58`, `app/folha/models.py:117,263`)
- A comprovação da origem dos arquivos operacionais permanece reservada à fatia 3. (`app/core/media_protegida.py:52,65-67,117-118`)

**3. Coletivos, órfãos e empresa histórica**

- Lote original, AEJ e caderno sem composição histórica exigem autoridade integral. Caderno com alvo exige todos os titulares visíveis. (`app/core/media_protegida.py:23-28,42-45,80-84`)
- **BLOQUEIO:** a empresa histórica é conferida pelos colaboradores atualmente visíveis. Um supervisor com setor ativo naquela empresa pode receber recusa indevida se ela estiver sem colaboradores cadastrados atualmente. O contrato reconhece o alcance pelas empresas dos setores ativos. (`app/core/media_protegida.py:85-91`, `app/colaboradores/mixins.py:262-268`). Ocorrência em produção [nao verificado].
- O maço pertence à fatia 2 e ainda usa sua guarda anterior. (`app/holerite/views.py:917-948`)

**4. Recusa e trilha**

- Recusas documentais retornam 403 com o mesmo texto. Caminho inválido recebe 404 e visitante sem sessão passa pelo login. (`app/core/media_protegida.py:101-131`)
- A trilha deduplica por conta e caminho, sob transação, quando falta referência ou pasta conhecida. Recusa por direito ou alcance dispensa esse evento. (`app/core/media_protegida.py:94-128`, `app/core/observ.py:142-152`)

**5. Migration**

- Risco anterior corrigido. `AddIndexConcurrently` com `atomic=False` permite a escrita durante a criação dos índices. (`app/ponto/migrations/0084_indice_das_selfies.py:1-13`)
- A busca encontrou esse molde na própria 0084. Outro precedente [nao verificado]. Duração efetiva em produção [nao verificado].

**6. Consultas — fila 1**

- Selfie de equipe autorizada normalmente acrescenta três consultas, além das permissões e eventual vínculo. Superusuário acrescenta duas. Em 60 fotos são respectivamente 180 ou 120 consultas, mais esses custos. (`app/core/media_protegida.py:31-35,71-84`, `app/colaboradores/mixins.py:115-175`)
- Holerite ainda materializa todo o cadastro de colaboradores para conferir empresas. Latência efetiva [nao verificado]. (`app/core/media_protegida.py:85-91`)

**7. Prova — filas 2 e 3**

- E4 derrubou a montagem do banco pelo motivo esperado, mas não chegou à execução do teste. Os outros seis defeitos informados atingiram os testes esperados. (`x_4_prova.txt:2-8`, anexo) [nao verificado]
- Faltam selos de isolamento entre clientes, deduplicação concorrente, caminho desconhecido e ausência de trilha nas recusas por direito. O teste histórico também não cobre empresa alcançada sem colaboradores atuais. (`app/core/tests/test_media_protegida.py:180-264`)
- O anexo apresenta sete defeitos plantados. Os demais [nao verificado]. A suíte verde informa hash diferente desta cópia. (`x_9_suite.txt:2`, anexo) [nao verificado]

**8. Trava e importação**

- Sim. `FOR NO KEY UPDATE` continua serializando duas escritas concorrentes da mesma conta. (`app/core/credenciais.py:78-88`)
- Não encontrei ciclo pela cadeia de imports das cascas. Inicialização independente de cada uma [nao verificado]. (`app/config/urls.py:21`, `app/config/urls_core.py:2`, `app/config/urls_public.py:4`, `app/core/credenciais.py:48-71`)

Verificação somente por leitura. Nenhum arquivo alterado.

## 29/12 20:09 · sessao 9dc9a7add00d · UNIFORMES · censo · origem=Code

RESUMO: achado | Uniformes cabe na família cadastro, com três modelos novos em colaboradores, uma porta própria e os componentes de tela existentes. | proximo: construir após o comboio, começando pelos REDs | onde: app/core/portas.py:462

## (1) Onde mora

- Recomendo `colaboradores/models.py` com `PecaUniforme`, `PedidoUniforme` e `PassoPedidoUniforme`, seguindo o precedente de Benefícios. Porta nova `colaboradores/services/uniformes.py`, views novas `colaboradores/views_uniformes.py`, rotas em `colaboradores/urls.py` e templates em `templates/colaboradores/uniformes/`. app/colaboradores/models.py:876; app/core/portas.py:483.
- App próprio exigiria `TENANT_APPS`, configuração comum, URLconfs das duas cascas e revisão dos contratos que enumeram apps. Permanecer em colaboradores evita essa ampliação. app/config/settings/saas.py:34; app/config/urls.py:28; app/config/urls_ci.py:7; app/core/tests/test_contract_import_local_resolve.py:22.
- Regenerar MAPA pelo gerador da casa. Conferir `CLASSIFICAR` para as funções novas que tratam data civil, especialmente o juiz e a porta. app/docs/MAPA.md:1; app/core/tests/test_medida_turno_do_par.py:634.

## (2) Modelos e migration

Proposta de estrutura conforme x_1, itens 1–2.

- `PecaUniforme` — nome único, tipo fechado, tamanhos em JSON, prazo inteiro positivo, ativa. Lista vazia representa sem tamanho.
- `PedidoUniforme` — colaborador, peça, posto nullable, tamanho escolhido, motivo fechado, estado. Todas as referências protegidas.
- `PassoPedidoUniforme` — pedido, tipo, autor, instante, motivo livre da recusa. Uma linha imutável por passo.
- `UniqueConstraint` condicional sobre colaborador e peça nos estados Pedido/Separado. Segunda restrição única sobre pedido e tipo de passo. Índices para estado/posto e colaborador/peça/estado. Estrutura proposta [nao verificado].
- Exigente — `BooleanField(default=False, db_default=False)`. Exemplo literal em app/chamados/migrations/0054_decisao_da_ressuscitacao.py:19.
- Uma migration aditiva com as três tabelas, restrições, coluna e `RunPython` com `bulk_create` das oito peças. Usar modelos históricos e alias do schema. Precedente de semeadura em app/colaboradores/migrations/0061_contas_e_setores.py:29.
- Camisa/Jaqueta P–XG, Calça 36–56 de dois em dois, Calçado 34–46, Crachá/Lanterna/Óculos/Capacete sem tamanho, todos ativos e prazo 3. Fonte x_1(1) e x_3.
- `TransactionTestCase` deve recriar o catálogo na preparação de cada caso, porque o flush pode retirar dados de migration. Precedente: app/colaboradores/tests/test_j3_chave_acao.py:22.
- Recomendo `SET LOCAL lock_timeout = '4s'` na migration atômica. Exemplo da forma em app/chamados/tests/test_e4c_f5_plantio_concorrente.py:44. Prazo específico de migration da casa [nao verificado].
- Últimas migrations da cópia: colaboradores **0064**, core **0019**. Contas e setores já ocupa a sequência de colaboradores. Confirmar o próximo número após a composição da main. app/colaboradores/migrations/0064_conta_campo.py:90; app/core/migrations/0019_troca_obrigatoria_da_conta.py:41.

## (3) Porta única de escrita

- `@transaction.atomic` e `select_for_update` na entidade que serializa o ato. Conferência sob a trava, seguida de gravação e trilha. Molde em app/colaboradores/services/estrutura.py:267.
- Criar pedido serializando pelo colaborador, conferindo peça ativa e pedido aberto. A restrição única protege também a integridade do banco. Retornar o pedido existente ao segundo clique. app/docs/GLOSSARIO.md:30.
- Transição trava o pedido e relê seu estado e passos. Receber a ação explícita; o segundo Separar retorna o autor do Separado já gravado. Assim dois cliques jamais avançam automaticamente até Entregue. app/colaboradores/tests/test_porta_posto_supervisor.py:454.
- Estado e passo gravados na mesma transação. Recusa exige texto não vazio. Cadastro de peças na mesma porta, com desativação e FK `PROTECT`. Decisão proposta conforme x_1 e CLAUDE.md:26.
- Cadastrar os três modelos em `FAMILIA_DE` e `PORTAS['cadastro']`. app/core/portas.py:84,462.
- Modelos novos ficam fora do admin até registro explícito. Caso se deseje consulta administrativa, usar `SoLeitura`, que impede adicionar, alterar e apagar. app/core/admin.py:66.

## (4) Posto na hora do pedido

- `escala/alimentacao.py::vinculo_do_dia_carregado(colaborador_id, data)` consulta a autoridade do vínculo. A versão plural carrega em 2–3 consultas. app/escala/alimentacao.py:309,340.
- `carregar_posto_do_vinculo(colaborador, hoje)` já devolve ID e nome do posto, ou `None`. Usado em vincular, transferir, adicionar e retirar pessoa do posto. app/colaboradores/services/aviso_posto.py:4; app/colaboradores/views.py:427,827,876,1685.
- Sem posto pelo vínculo, ler `Colaborador.posto_id`, FK nullable. Sem ambos, guardar nulo. app/colaboradores/models.py:323.
- Guardar o posto na criação. Transferência posterior não troca o posto do pedido. Decisão conforme x_1(2) e app/docs/GLOSSARIO.md:26.

## (5) Prazo

- Juiz existente `feriados_de(municipio, data_ini, data_fim=None, carregados=None)` devolve conjunto de datas. app/core/feriados.py:70.
- `dias_uteis_do_mes(ano, mes, municipio=None)` conta segunda a sexta excluindo esses feriados. app/colaboradores/models.py:1146.
- Recomendo novo juiz em `colaboradores/services/uniformes.py`, `dias_uteis_decorridos(data_pedido, hoje, municipio=None, *, carregados=None)`. Conta intervalo `(data_pedido, hoje]`, vermelho quando decorrido > prazo. app/colaboradores/models.py:1146; x_1(4).
- Converter o instante do Pedido por `timezone.localdate(instante)` e injetar `hoje` uma vez na borda. Fuso do sistema e datetimes conscientes em app/config/settings/base.py:95–97.
- Município é `Posto.municipio`; sem município só feriado nacional. `resolver_municipio(cidade, uf)` casa texto normalizado com a tabela IBGE durante o cadastro. app/core/feriados.py:40–84; app/colaboradores/models.py:1130; app/colaboradores/views.py:1018.
- Para 500 pedidos: `select_related` de pessoa, peça, posto e município, passos em lote, feriados carregados uma vez do pedido mais antigo a hoje. Usar `carregados` e memoizar por município em memória. app/core/feriados.py:70,96.
- Registrar em `JUIZES['tela']`. app/core/juizes.py:755.
- Frase exigida: `corte Ronald: juiz dias_uteis_decorridos nasce`. Está no x_1(4). A presença no CORTES.md desta cópia [nao verificado]. Deve constar antes do pouso, pelo selo bin/tests/test_juiz_novo_tem_corte.sh:39 e CLAUDE.md:74.

## (6) Exigente

- Checkbox próximo de Ativo, em app/templates/colaboradores/posto_form.html:119.
- `form_posto` monta `dados` e chama `criar_posto` ou `atualizar_posto`. Este último já grava apenas `update_fields`. app/colaboradores/views.py:1035–1079; app/colaboradores/services/estrutura.py:126,150.
- Recomendo enviar o valor original da marca com o formulário. Sob trava, comparar com o atual antes de alterá-lo. A casa já compara a fotografia vista com a realidade travada em app/colaboradores/services/estrutura.py:245,289,316.
- Declarar `('Posto', 'exigente'): (CONSUMIDO, None, 'prioridade dos pedidos de uniforme')` em app/core/configuracao_efeito.py:95–116.
- Django admin mostra automaticamente o campo somente leitura. app/colaboradores/admin.py:57–70.
- Importação de posto: escritor adicional encontrado apenas para município, com campos próprios. Manter padrão falso e preservar a marca em atualizações. app/colaboradores/management/commands/backfill_municipio_posto.py:90; importador geral [nao verificado].
- Trilhar alteração da marca com autor e antes/depois. Molde em app/colaboradores/services/estrutura.py:64–71. A eventual exposição em Atividades exige regra própria em app/core/atos_de_gestao.py:346.
- PDF geral lê lotação do cadastro. API de geofence lê o posto efetivo e geometria. Ambos seguem suas perguntas atuais. app/relatorios/views.py:1414; app/ponto/services/geofence.py:226.
- A marca deve ser lida pelo posto gravado no pedido, inclusive para ordenar pedidos antigos. Decisão conforme x_1(5).

## (7) Quem pode

- `tem_acao(user, *acoes)` responde qualquer direito informado. Usuário inativo é recusado. `conta_de_campo(user=None, *, filtro=False)` identifica conta persistida do setor Campo. app/colaboradores/mixins.py:340–366.
- `get_postos_visiveis(user)` e `get_colaboradores_visiveis(user)` devolvem querysets segundo perfil, empresas e supervisão efetiva. app/colaboradores/mixins.py:203,243.
- Precedente de portão e lista: app/core/views.py:354–371. Busca de pessoas ativas: app/colaboradores/views.py:762–784.
- Ver: `ver_postos`. Pedir, Separar, Entregar e Peças: também `editar_postos`. Recusar: também `tem_acao(user, 'editar_postos', 'editar_beneficios')`. Conta de campo recusada em todos os caminhos. Fonte x_1(6); app/core/views_contas_setores.py:45–51.
- Para conta recortada, exigir pessoa visível e posto do pedido visível na criação. A leitura posterior usa o posto gravado. Sem posto entra apenas no universo integral. Proposta conforme x_1(6) e app/colaboradores/mixins.py:203–273.
- `@login_required`, `@acao_required(...)` ou recusa explícita pelo juiz, POST para atos e nova conferência na porta. app/colaboradores/mixins.py:374.
- Preservar os 33 direitos e módulos atuais. app/colaboradores/tests/test_contas_setores_catalogo.py:151,249; app/core/views_contas_setores.py:40.

## (8) Tela

- Molde mais recente: Folha Gestão, `app/templates/folha/gestao.html:32`, `folha/_gestao_barra.html:8`, com filtro, PDF e barra. Molde do campo opcional: app/core/views_contas_setores.py:437–441 e app/templates/core/_filtro_campos.html:108.
- `_barra_gestao.html` recebe quadros e itens por dicionário. app/templates/core/_barra_gestao.html:15–32. Montar Situação, Prazo, Atalhos conforme x_1(3).
- Adicionar `peca` em `CAMPOS_OPCIONAIS`, rótulo, leitor e select condicionado a `fu.pecas`. Limpar com `vals_limpando` e `campos_todos` incluindo `peca`. app/core/filtro.py:37,182,232; app/core/views_contas_setores.py:440.
- Corrigir a busca universal de CPF cru ou mascarado no aplicador. Hoje compara a string diretamente. app/core/filtro.py:214.
- Para Pedir, reutilizar `qs_colaborador(q, empresa=None)`, intersectado com pessoas ativas e visíveis, em endpoint próprio. A busca genérica só exige staff. app/core/busca.py:116–151; app/core/views.py:95.
- Gaveta no nome, histórico de passos, última entrega da mesma peça, ação seguinte e recusa. Componente `app/templates/core/_drawer_generico.html`. Histórico das encerradas com os mesmos filtros. Fonte x_1(3).
- PDF por `_btn_pdf.html`, chamando `gerar_pdf_selecao` com o resultado filtrado, filtros por extenso, total, autor e data. app/core/relatorio_pdf.py:1–39.
- Carregar um universo de pedidos abertos por recorte, aplicar filtros e derivar contagens e linhas sobre ele. Ordem `-posto__exigente`, instante de Pedido crescente, PK como desempate. app/docs/LEIS-UI.md:12.
- Foto, Recebi, notificação e app dos desenhos ficam nas fatias futuras. Fonte x_1, REGISTRAR.

Leis de UI:

- L1 — contador e lista compartilham universo. app/docs/LEIS-UI.md:12.
- L2 — ação e tela leem o mesmo juiz. app/docs/LEIS-UI.md:23.
- L3 — mostrar o último estado válido. app/docs/LEIS-UI.md:31.
- L4 — botão existe apenas quando pode agir. app/docs/LEIS-UI.md:39.
- L5 — feedback e bloqueio durante ação lenta. app/docs/LEIS-UI.md:56.
- L6 — filtro cumulativo, componente único. app/docs/LEIS-UI.md:68.
- L7 — ajuda em tooltip/componente. app/docs/LEIS-UI.md:77.
- L8 — diálogo da casa. app/docs/LEIS-UI.md:87.
- L9/L10 — PDF padrão e SVG. app/docs/LEIS-UI.md:95,120.
- Smoke nas duas cascas e prova de clique antes do pouso. .claude/skills/front-ui/SKILL.md:15.

## (9) Painel situacional e menu

- `quadros_barra_situacional` monta Operação. Acrescentar parâmetro opcional para a pílula Uniformes, preenchido quando autorizado. app/colaboradores/views.py:2858–2891,3062.
- A pílula consulta pedidos vivos em estado Pedido pelo mesmo leitor da lista, com recorte do usuário e atraso pelo juiz. Aponta para `?estado=pedido`. Fonte x_1(7); app/docs/LEIS-UI.md:12.
- O painel existente tem `PlacarSituacional` lavrado para recortes cobertos e soma viva nos demais. A nova pílula deve ler diretamente os pedidos, independente dessa fotografia. app/colaboradores/views.py:2992–3047.
- Sem `ver_postos`, comparar HTML da barra com a testemunha preexistente e provar ausência de consulta às tabelas novas. app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:225.
- Menu Gestão, seção hoje chamada DP, imediatamente após Benefícios. app/templates/base.html:242–248.
- A cópia contém `base.html` e `base_app.html`; o menu de gestão está no primeiro. Renderizar a entrada administrativa nas duas cascas de serviço e provar ausência na raiz do colaborador. app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:166–194.
- Preservar o SVG novo da Folha, já selado nesta cópia. app/folha/tests/test_gestao_atalhos.py:161. Enumeração independente do menu inteiro [nao verificado].

## (10) Máscara

Com os nomes de campos propostos, acrescentar exatamente:

```python
# TEXTO
('colaboradores', 'PassoPedidoUniforme'): ('motivo_recusa',),
# ISENTOS
'colaboradores_pecauniforme.nome': 'catalogo de pecas',
'colaboradores_pecauniforme.tipo': 'codigo de choices',
'colaboradores_pecauniforme.tamanhos': 'catalogo de tamanhos',
'colaboradores_pedidouniforme.motivo': 'codigo de choices',
'colaboradores_pedidouniforme.tamanho': 'tamanho de catalogo',
'colaboradores_pedidouniforme.estado': 'codigo de choices',
'colaboradores_passopedidouniforme.tipo': 'codigo de choices',
```

Forma baseada em bin/sombra_regras_pessoais.py:85–100,210–220. Inventário verifica nomes e cobertura dos modelos reais em bin/inventario_pessoal_dos_modelos.py:46–80. Confirmar contra os campos efetivamente escolhidos.

## (11) Testes e selos [nao verificado]

- app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52::test_MORDE_nenhuma_escrita_de_satelite_fora_da_porta — incluir as três entidades, manter allowlist vazia.
- app/core/tests/test_censo_escritas.py:312::test_toda_entidade_de_familia_e_modelo_que_existe — nomes registrados têm de existir no Django.
- app/core/tests/test_censo_escritas.py:354::test_toda_porta_declarada_existe_no_disco — arquivo novo real.
- app/core/tests/test_contract_configuracao_nao_mente.py:93::test_MORDE_todo_campo_editavel_esta_declarado — declarar Exigente consumido.
- app/core/tests/test_admin_so_leitura.py:83::test_MORDE_as_entidades_nao_tem_campo_editavel — campo novo trancado no admin de Posto.
- app/core/tests/test_contract_filtro_universal.py:350::test_R6_setor_opcional_e_tela_antiga — espelhar para peça, inclusive limpar e CPF.
- app/core/tests/test_contract_busca.py:102::test_MORDE_cpf_entra_cru_e_mascarado_e_nao_sai — manter o contrato da busca.
- app/core/tests/test_rota_pede_sessao.py:255::test_MORDE_nenhuma_rota_responde_sem_sessao — todas as novas rotas protegidas.
- app/core/tests/test_rota_pede_sessao.py:307::test_MORDE_o_urlconf_de_ci_cobre_a_casca_do_ui — rotas nas duas configurações.
- app/core/tests/test_contract_portas.py:19::test_MORDE_cada_impressao_existe — registro de portas da tela e suas assinaturas.
- app/core/tests/test_contract_smoke_porta.py:38::test_toda_porta_de_fato_apuravel_tem_post_em_teste — novos POSTs exercitados.
- app/core/tests/test_contract_juiz_tela.py:24::test_toda_autoridade_declarada_existe — juiz novo resolvível.
- app/core/tests/test_medida_turno_do_par.py:634::test_a_classificar_publicado_sem_entrar_como_criterio_amplo — registrar funções novas conforme o censo real.
- app/core/tests/test_selo_diagrama_do_codigo.py:44::test_MORDE_o_mmd_commitado_bate_com_o_codigo — regenerar mapa.
- app/core/tests/test_contract_import_local_resolve.py:59::test_MORDE_todo_nome_importado_existe_no_modulo — imports válidos.
- app/core/tests/test_contract_template_bem_formado.py:162::test_MORDE_nenhum_atributo_lixo — novos templates válidos.
- app/core/tests/test_contract_btn_pdf.py:87::test_MORDE_nenhum_botao_de_pdf_fora_do_partial — usar o partial.
- app/core/tests/test_selo_performance.py:403::test_painel_situacional — preservar teto atual e provar consultas fixas com 500 pedidos.
- bin/atomicidade_da_porta.py:38 — todo `select_for_update` sob `atomic`, selo bin/tests/test_atomicidade_da_porta.sh.
- bin/tests/test_juiz_novo_tem_corte.sh:39 — autorização literal do juiz.
- bin/inventario_pessoal_dos_modelos.py:54 — novos textos classificados.

## (12) Matriz RED proposta

Todos os nomes abaixo são testes a escrever [nao verificado], com base no x_1(2,6) e CLAUDE.md:21–28. [nao verificado]

| Transição ou caso | RED | Defeito plantado |
|---|---|---|
| Novo → Pedido | test_pedir | omitir passo inicial |
| Pedido → Separado | test_separar | omitir ator ou instante |
| Separado → Entregue | test_entregar | não encerrar pedido |
| Pedido → Recusado | test_recusar_pedido | vetar recusa válida |
| Separado → Recusado | test_recusar_separado | vetar recusa válida |
| Pedido → Entregue | test_pular_passo | liberar salto |
| Encerrado → qualquer passo | test_terminal | liberar transição terminal |
| Passo repetido simultâneo | test_dois_cliques | retirar trava ou reler estado antigo |
| Novo com pedido aberto | test_pedido_repetido | criar duplicado |
| Recusa sem motivo | test_motivo_obrigatorio | aceitar espaços |
| Peça desativada no meio | test_peca_desativada | impedir conclusão de pedido existente |
| Pessoa desligada no meio | test_pessoa_desligada | impedir conclusão de pedido existente |
| Criar para inativo | test_inativos | retirar guarda de atividade |
| Direito ausente | test_direitos | liberar POST direto |
| Conta de campo | test_campo | liberar por direito herdado |
| Fora do recorte | test_recorte | omitir recorte no detalhe, PDF ou ato |
| Falha na trilha | test_rollback | gravar estado sem passo |

Navegador prova busca, foco, limpar, abertura da gaveta, próximo botão, feedback da recusa, PDF, menu e pílula em 1920/1366. Fotos exigidas pelo x_1. .claude/skills/front-ui/SKILL.md:15.

## (13) Tamanho

Estimativa de linhas novas, produto/teste, ainda [nao verificado]. [nao verificado]

| Itens | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1–2 Modelos, migration e rotas | 135 | 65 |
| 3–4 Porta e posto | 120 | 180 |
| 5 Prazo e leitor | 65 | 60 |
| 6 Exigente | 25 | 40 |
| 7 Direitos | 40 | 65 |
| 8 Tela, gaveta, peças e PDF | 230 | 95 |
| 9 Painel e menu | 30 | 45 |
| 10–16 Registros, compatibilidade e selos | 35 | 40 |
| **Total estimado** | **680** | **590** |

Margem curta. Primeiro cortar JS próprio, estilos duplicados, paginação própria e helpers redundantes. Preservar os casos RED e o escopo integral. Teto e volta única pelo x_1.

## (14) Entre merge e recarga

- O menu com `{% url 'colaboradores:uniformes' %}` pode quebrar toda a base sob URLconf antigo. Usar variável de contexto nova contendo URL e autorização, com `{% if ... %}` externo. Molde de guarda em app/core/context_processors.py:42–46.
- Painel monta pílula nova somente pelo código recarregado. O template existente já itera dicionários. app/templates/core/_barra_gestao.html:68.
- Checkbox novo precisa de guarda de capacidade fornecida pelo código, evitando edição perdida entre merge e HUP. Testar render antirrecarga pelo molde app/core/tests/test_contas_setores_sombra.py:282.
- Deploy aplica migration antes de HUP das cascas. bin/deploy.sh:295,338.

## (15) Arquivos contra obra em voo

- Folha/TXT e Rescisão — `templates/base.html`, registro de portas, mapa e máscara. A cópia contém o novo ícone e os textos da Rescisão na máscara. app/templates/base.html:141; bin/sombra_regras_pessoais.py:117. Uniformes aguarda o comboio pelo x_1.
- Resolver — possível encontro em `core/juizes.py`, `CLASSIFICAR` e mapa. app/core/juizes.py:752; app/docs/CORTES.md:3596. Reconciliar registros após composição.
- Contas e setores — `colaboradores/models.py`, migrations, `core/filtro.py` e `_filtro_campos.html`. app/colaboradores/migrations/0064_conta_campo.py:92; app/core/views_contas_setores.py:440. Aguardar composição necessária, sem esperar

[truncado em 20000 de 22980 caracteres]

## 29/12 20:06 · sessao a9ded6991590 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: esclarecer a falha na prova de cura | onde: app/core/tests/test_media_protegida.py

A revisão completa dos arquivos da cópia está [nao verificado]. Pelo diff e pelos anexos fornecidos:

1. Os cinco escritores usam o mesmo caminho com schema no disco e na descrição. Os eventos saem depois do `Popen`, portanto uma falha no disparo pode deixar arquivo sem evento. `app/holerite/views.py:661-678,1655-1675`, `app/relatorios/lote_espelho.py:124-148`, `app/folha/porta_export.py:1495-1517`, `app/chamados/services/competencia_trancada.py:317-334`.

2. Outros leitores, escritores, comandos e rotinas de limpeza que dependam do caminho antigo: [nao verificado].

3. A consulta escapa os caracteres especiais e exige modelo, ação e término do caminho. O truncamento da descrição, outros escritores da trilha e o custo real da consulta permanecem [nao verificado]. `app/core/media_protegida.py:119-122`.

4. O legado usa a mesma consulta. O `.log` do caderno segue a regra de sistema e o PDF segue a consulta de titulares. `app/core/media_protegida.py:111-128`.

5. `plano/` e a raiz são recusados e anotados, inclusive para superusuário. Telas que ainda apontem para esses caminhos: [nao verificado]. `app/core/media_protegida.py:73-74,119-125`.

6. O quadro atende imagens inseridas depois, preserva tratamento próprio e restaura o texto alternativo quando o endereço muda. O teste verifica um único pedido aos endereços recusados nas duas cascas. Custo do observador, política CSP, janela real de ampliação e tela de entrada: [nao verificado]. `app/templates/core/_quadro_neutro.html:7-28`, `app/core/tests/test_smoke_quadro_neutro.py:26-48`.

7. O parcial é incluído diretamente pelos templates, sem depender de nova função Python. Outras incompatibilidades durante o merge e a recarga: [nao verificado]. `app/templates/base.html:89`, `app/templates/base_app.html:81`.

8. Os 23 defeitos aparecem como detectados em x_4, mas o motivo exato de cada falha permanece [nao verificado]. A prova de cura registra uma falha em `test_a_porta_direta_responde_como_a_media`; sua causa permanece [nao verificado]. A suíte posterior informa sucesso em 23.384 testes no hash solicitado. [nao verificado independentemente]. [nao verificado]

**Fila 1.** Esclarecer a divergência entre a prova de cura vermelha e a suíte final verde. Nenhum bloqueio confirmado pelo material examinado. [nao verificado]

## 29/12 20:06 · sessao 570e06aac678 · ESCOPO-POR-BASE · verificador · origem=Code

[nao verificado] RESUMO: bloqueia 1 | fila 0 | proximo: preservar a resposta do caderno nao concluido | onde: app/relatorios/views.py:1369

- **D-5:** a ordem das verificações do caderno mudou. Isso contraria a exigência de preservar as respostas anteriores, conforme o diff fornecido. `app/relatorios/views.py:1369`
- As demais conclusões, inclusive compatibilidade dos caminhos históricos, consumidores das rotas e cobertura efetiva dos testes, ficam [nao verificado]. [nao verificado]
- A suíte informada está verde, mas corresponde a outro hash. [nao verificado] [nao verificado]

## 29/12 20:06 · sessao 51bdbe85c6e9 · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: concluir dossie e aguardar a vaga | onde: CLAUDE.md:255 [nao verificado]

**DIVERGENCIA**
Nenhuma regra viva não dispensada contrariada foi identificada (CLAUDE.md:11-39, app/docs/CORTES.md:2921-2923).

**1. ENTRADA-DE-OBRA**
- (a) Funcionalidade nova. A solicitação de benefício existente tem outros tipos e estados, sem os três passos pedidos (app/colaboradores/models.py:914-943).
- (b) Impacto declarado de 566 colaboradores, 216 postos, zero minutos e nenhuma competência. A dispensa está expressa no aval (x_1_aval.txt:3,14).
- (c) Cadastro ou aviso isolado não atende ao histórico de entrega solicitado (x_1_aval.txt:6,14).
- (d) Nenhuma dependência impeditiva identificada. Os juízes de vínculo e feriado já existem e as perguntas de acesso permanecem (app/core/juizes.py:197,1343, app/docs/CORTES.md:2921).
- (e) Teto escrito: 700 linhas de produto, 600 de teste e uma volta (x_1_aval.txt:17). [nao verificado]

**2. CONFERÊNCIA DO AVAL**
- (1) Peças: cadastro pela tela, com leitores definidos e desativação. Conforme CLAUDE.md:38-39; cargo livre confirmado em app/colaboradores/models.py:327.
- (2) Pedido: trilha permanente, escritor único e idempotência conformes (CLAUDE.md:26-28, .claude/skills/estrutural/SKILL.md:13). O vínculo deve sair de app/escala/alimentacao.py:248,309; o cadastro subsidiário está expressamente autorizado.
- (3) Tela: barra, gaveta, contador, filtro e PDF seguem os componentes e contratos existentes (app/docs/LEIS-UI.md:12-109).
- (4) Prazo: calendário comercial existente usa o juiz de feriado (app/colaboradores/models.py:1146, app/core/feriados.py:70). O corte autoriza o novo juiz.
- (5) Exigente: cadastro com leitor definido. A gravação do posto já passa por estrutura.py (app/colaboradores/views.py:1074-1079).
- (6) Direitos: Supervisão faz Postos, DP vê Postos e faz Benefícios após a virada. Recusar atende à combinação autorizada (app/docs/CORTES.md:2921-2923, app/core/views_contas_setores.py:46-51). A exclusão de Campo também respeita o corte posterior (app/docs/CORTES.md:3572,3575).
- (7) Pilula e menu: encaixes existentes no quadro Operação e após Benefícios (app/colaboradores/views.py:2886, app/templates/base.html:245).
- FORA DE CHAMADOS: coerente com o escopo literal; classificação existente preservada (app/chamados/classificador.py:229, CLAUDE.md:29).
- QUEM E COMO: mão única corretamente declarada pela migration (bin/mao_unica.py:26).
- VEZ: respeita a fila das contas e os comboios montados (app/docs/CORTES.md:3154-3163,3460-3467).

**3. PLANO DA SESSÃO**
- 1 e 2. Entrada e dossiê conformes (CLAUDE.md:255-283, .claude/skills/fila-e-dossie/SKILL.md:31-35).
- 3. Cópia própria, vermelho primeiro e ordem autorizados (x_1_aval.txt:15-16).
- 4. Rito conforme, com complementos abaixo (.claude/skills/cura-e-selos/SKILL.md:38-57).
- 5. Migration conforme; falta explicitar a proibição de preenchimento de linhas em laço (x_1_aval.txt:16).
- 6, 7 e 8. Preservação das obras em voo, registros futuros e limites conformes (x_1_aval.txt:12-13,15,18).

**OBSERVACAO**
1. Declarar `dias_uteis_decorridos` antes do código. A pergunta geral sobre dia útil permanece em `SEM_JUIZ` (CLAUDE.md:74-76, app/core/juizes.py:377).
2. O filtro universal ainda compara CPF diretamente e não possui campo peça. Estender seu contrato e o limpar (app/core/filtro.py:37,212-215,299-301).
3. Testar recorte pelo posto gravado no pedido, transferências posteriores, pedidos sem posto e acesso direto às portas (app/colaboradores/mixins.py:203-270, x_1_aval.txt:10).
4. Manter o escritor existente do posto, registrar os modelos novos em `portas.py` e cadastrar seus textos na máscara da sombra (app/core/portas.py:471, x_1_aval.txt:16).
5. Explicitar no rito as quatro fotos, a igualdade do painel sem `ver_postos`, a recusa pelo servidor e o aviso de subida com endereço (x_1_aval.txt:19).
6. Registrar a obra no BACKLOG antes da abertura e observar a regra dos 30 minutos para eventual comboio (.claude/skills/fila-e-dossie/SKILL.md:16-21, app/docs/CORTES.md:3154).

**4. PROIBIDO**
Nenhum item exige invadir os caminhos proibidos. A leitura do vínculo em escala é autorizada; cadastro, pedidos e integração de tela podem ficar fora deles (x_1_aval.txt:16,18).

**NAO VERIFICADO**
- Números de produção, ausência de ficha das 38 contas e alcance real dos pushes [nao verificado]. A recusa sem colaborador está confirmada em app/chamados/push_utils.py:20-24.
- Registro deste aval no CORTES, estado efetivo da fila, hash da cópia e futura árvore da main [nao verificado].

**5. SEGURAM O POUSO** [nao verificado]
- Dossiê fechado, teto respeitado, RED demonstrado e defeitos plantados mordidos (x_1_aval.txt:16-17).
- Migration aditiva, espera curta de trava, trilha única e concorrência provada com banco real (x_1_aval.txt:6,16,19).
- Recorte, direitos, contador, PDF, prazo e 500 pedidos com número fixo de consultas provados (x_1_aval.txt:7-10,16).
- Caso de origem e quatro fotos nas resoluções pedidas, clique de aceite nas duas cascas (x_1_aval.txt:19, .claude/skills/front-ui/SKILL.md:15).
- Volta intermediária, verificador, inteira certificada e bateria na árvore que pousa (.claude/skills/suite-e-pistas/SKILL.md:17-24).
- Leitura final com APROVA-DIFF, registros no mesmo marco e merge/deploy no mesmo ato (CLAUDE.md:352, .claude/skills/raias-e-pouso/SKILL.md:41-55).

## 29/12 20:04 · sessao f5b8a5c0e988 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: Code executar RED, mutantes e verificador | onde: app/chamados/services/resolver_lavrado.py:59

## Entrega

Implementado o item (5) nos dois arquivos autorizados.

- Leitura leve do universo, com conferência das quatro referências e das respostas antes do corte. [resolver_lavrado.py:59](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/services/resolver_lavrado.py:59)
- Montagem completa e formatação das respostas dos casos solicitados pela apresentação. [resolver_lavrado.py:144](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/services/resolver_lavrado.py:144)
- Cinco testes novos, com publicação real, GET real e ampliação da cobertura da comparação existente. [test_resolver_lavrado_leitura_pagina.py:40](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:40) [nao verificado]

**Apetite cumprido.** Produto com 37 inserções e 18 remoções, totalizando 55 linhas de diff. Testes com 199 linhas. [nao verificado]

## RED e contraprovas

| Teste | Evidência pela leitura da BASE | [nao verificado]
|---|---|
| A-R1 | A montagem ORM instancia 52 colaboradores e 53 chamados antes da página. A expectativa é de 50 e 50, depois 2 e 2. `resolver_lavrado.py:59-81` na BASE. |
| A-R2 | Busca por nome atualizado e CPF fora da primeira página. Teste novo:93. | [nao verificado]
| A-R3 | Pílulas, HE viva, aviso, folha entregue, páginas e tokens. Teste novo:108. | [nao verificado]
| A-R4 | Recusa empatada com a publicação, fora da página solicitada. Teste novo:159. | [nao verificado]
| A-R5 | Referência inexistente fora da página, para cada uma das quatro entidades. Teste novo:183. | [nao verificado]

Sintaxe AST dos dois arquivos conferida. Execução do RED, caracterizações e contraprovas **[nao verificado]**, conforme a divisão de responsabilidades do despacho.

## Mutantes para o Code

| Original | Defeito a plantar | Teste | [nao verificado]
|---|---|---|
| `_adaptar(linhas, leve=True)` | `_adaptar(linhas)` | A-R1 |
| Compreensão leve de `pessoas`, linha 63 | `pessoas = Colaborador.objects.only('nome', 'cpf').in_bulk(pessoas_ids)` | A-R1 |
| `recorte = resolver.no_recorte(casos, dados['entradas'], empresa)` | Aplicar a substituição abaixo | A-R2 |
| `cpf=cpf` | `cpf=''` | A-R2 |
| `_quadros(dados, he_central, lado, motivo, filtros, he_medicao, he_ausentes)` | `_quadros(dict(dados, vivos=principais), he_central, lado, motivo, filtros, he_medicao, he_ausentes)` | A-R3 |
| `linhas = _he_atual(linhas, he_central, agora)` | Remover a linha | A-R3 |
| `_respostas([c for c in recorte if not c['folha_paga']])` | Aplicar a substituição abaixo | A-R4 |
| `if vigente.respondida_em != linha.resposta_em or not pergunta_respondida(vigente):` | Remover o bloco condicional e seu `return False` | A-R4 |
| Conferência das referências, linha 75 | Acrescentar `not leve and` ao predicado do `if` | A-R5 |
| `resolver.preencher_resposta(caso, resposta)` | `resolver.preencher_resposta(caso, None)` | Teste existente `test_56_recusa_concorrente_e_empate_com_a_fotografia` | [nao verificado]

Mutante de busca, em `resolver_lavrado.py:138`.

```python
recorte = resolver.no_recorte(
    casos, {k: v for k, v in dados['entradas'].items() if k != 'q'}, empresa)
if dados['entradas'].get('q'):
    primeiras = {
        l['caso']['colab'].pk
        for l in resolver.por_pessoa(recorte)[:50]
    }
    recorte = resolver.no_recorte(
        [c for c in recorte if c['colab'].pk in primeiras],
        dados['entradas'], empresa)
```

Mutante de conferência restrita aos principais das primeiras 50 pessoas, em `resolver_lavrado.py:139`.

```python
if not _respostas([
    l['caso'] for l in resolver.por_pessoa(
        [c for c in recorte if not c['folha_paga']])[:50]
]):
    return None, None
```

## Leitores e autoridades conferidos

- Catálogo, recorte, ordenação, contadores e tokens. `resolver.py:99-142,185-232`, `views_resolver.py:324-371`.
- Apresentação, testemunha de igualdade e casos secundários. `resolver.py:260-289`, `test_resolver_lavrado.py:35-115`, teste novo:147-157. [nao verificado]
- Gaveta, avanço adiantado e cobrança. `views_resolver.py:392-461`, `_js_resolver.html:306-341,386-397`, `views_cobrar.py:55-63,150-190,458-511`.
- Escritor e avisos existentes. `lista_resolver_lavrada.py:158-182,248-270,357-418`.

**LEI-AKITA:** origem=`resolver_lavrado.py::_adaptar`, testemunha=linha lavrada corrigida, `no_recorte`, `por_pessoa`, `DecisaoPergunta.composta` e `pergunta_respondida`, RED=A-R1, quem-mais-le=lista, catálogo, tokens e prova de sombra, juízes novos=0, padrão=Single Source of Truth.

## Pendente de certificação

Suite inteira, mutantes executados, igualdade na sombra, bateria, verificador e APROVA-DIFF **[nao verificado]**. [nao verificado]

As medianas anteriores à presente fatia são 0,79–0,87 s para HE e 0,78–0,85 s para Batida (`x_3_medida.txt:10-17`). A melhoria efetiva e o cumprimento do alvo de 0,5 s permanecem **[nao verificado]**.

## 29/12 20:03 · sessao cdbebc234008 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: resolver a regra 51 no papel | onde: CLAUDE.md:197 [nao verificado]

**DIVERGENCIA** — Nenhuma identificada.

**Reconferencia das correcoes**

00. Sim. O construtor inteiro aguarda a resposta da regra 51. (LEIS.md:138)
0a. Sim. A lacuna de lei sera tratada antes do codigo. (CLAUDE.md:197-205)
0b. Sim. A vez condiciona todos os passos. (x_1_aval.txt:1)
0c. Sim. O defeito plantado em memoria preserva a zona inviolavel. (CLAUDE.md:123,177)
0d. Sim. Censo previo e leitura final foram incluidos. (CLAUDE.md:177)

**OBSERVACAO**

1. Conforme. Casos escritos pela regra antes do codigo. (app/docs/LEIS.md:138)
2. Conforme. Uma volta, 180 linhas de teste, zero produto. Pino e gemeo medido preservados. (x_1_aval.txt:1; app/ponto/tests/test_o280_bateria_da_lei.py:54-62)
3. Conforme. A precedencia literal do aval foi respeitada no plano. (x_1_aval.txt:1)
4. Conforme. Mao unica, mutante, volta do meio, certificacao e opus final. (CLAUDE.md:150-177; app/docs/LEIS.md:133-135)
5. Conforme. Nenhuma fatia seguinte foi liberada. (x_1_aval.txt:1)

Escopo — O plano cabe integralmente no aval. (x_1_aval.txt:1)
O1. Usar arquivo de teste novo, conforme o registro da bateria. (app/docs/BACKLOG.md:1785-1786)
O2. A exclusao da dobra aparece no codigo. A autoridade da regra ainda precisa ser localizada. (app/ponto/motor_calculo_v2.py:3099; CLAUDE.md:38)
O3. Registrar a conferencia verde pelo escritor oficial antes do construtor. (bin/disjuntor.py:3395-3396)

**NAO VERIFICADO** — Registro dos documentos de 29/12, cobertura das 15 regras, estimativa de linhas, pousos anteriores, horarios e disponibilidade de vaga. [nao verificado]

**O que segura o pouso** [nao verificado]
- Lacuna da regra 51, casos incompletos ou teto excedido. (LEIS.md:138; CLAUDE.md:31)
- Precedencias ou vaga pendentes. (x_1_aval.txt:1)
- Censo, prova do mutante, volta do meio ou verificacao pendentes. (CLAUDE.md:150-177)
- Suite inteira sem certificacao, arvore divergente, B3 ativo ou opus final sem aprovacao. (CLAUDE.md:176; .claude/skills/cura-e-selos/SKILL.md:50-57; .claude/skills/paradas-e-avais/SKILL.md:21-28)
- Pouso fora da porta oficial ou comboio misturado com instrumento. (app/docs/LEIS.md:133-135)

## 29/12 20:00 · sessao 8751c05fffa9 · O280 · leitura · origem=Code

RESUMO: achado | nenhuma lei escrita responde | proximo: perguntar as duas opções | onde: app/docs/LEIS.md:119-120,138

**Candidatas examinadas**

- `app/docs/LEIS.md:119` — L-085: “A JORNADA PERTENCE AO DIA DE INICIO”. **NÃO RESPONDE PORQUE** determina a semana à qual pertence a jornada.
- `app/docs/LEIS.md:120` — L-086: “domingo ou feriado so pagam dobra em dia NAO previsto”. Emenda: “feriado previsto DOBRA conforme feriado_em_dobra do ciclo”. **NÃO RESPONDE PORQUE** determina quando há dobra.
- `app/docs/LEIS.md:122` — L-088: “falta e dia previsto sem trabalho e sem justificativa”. **NÃO RESPONDE PORQUE** define a falta.
- `app/docs/LEIS.md:117` — L-097: “feriado trabalhado e lei, paga direto pelo ciclo, nao entra no filtro de autorizar HE”. **NÃO RESPONDE PORQUE** dispensa a autorização da HE.
- `app/templates/core/manual.html:367` — “Horas extras refletem no DSR (Súmula 172 TST).” **NÃO RESPONDE PORQUE** não especifica a inclusão da dobra.
- `app/ponto/tests/test_feriado_sumula146.py:1` — “feriado trabalhado paga TODAS as horas em dobro”. **NÃO RESPONDE PORQUE** descreve o pagamento do feriado.
- `app/ponto/tests/test_feriado_12x36_art59a.py:5-10` — Art. 59-A: “serao considerados compensados os feriados”. **NÃO RESPONDE PORQUE** trata da compensação no 12x36.
- `app/docs/CORTES.md:967` — “A dobra de feriado devida pelo ciclo [...] fica fora da conta do PRONTO de frota”. **NÃO RESPONDE PORQUE** trata do critério de aprovação da obra.
- `app/docs/BACKLOG.md:2485` — “HE e reflexo no DSR saem menores que a regra (L-085)”. **NÃO RESPONDE PORQUE** trata do previsto descontado repetidamente.
- `app/docs/BACKLOG.md:1781` — “SDF/intermitente em feriado NAO recebe dobra”. **NÃO RESPONDE PORQUE** delimita quem recebe a dobra.
- `app/docs/RELATO-ARQUIVO.md:20348-20349` — “a folga trabalhada paga 100% tambem e extra; o cartao soma o que o TXT emite”. **NÃO RESPONDE PORQUE** trata do total de extras apresentado no cartão.
- `app/docs/LEIS.md:889` — CCT PR000251/2026, cl. 25: “folgas semanais compensando domingos e feriados sem dobra ou HE a 100%”. **NÃO RESPONDE PORQUE** trata especificamente do regime SDF.
- `app/docs/LEIS.md:928,982` — CCTs PR000573/2026 e PR000687/2026: “piso [...] com DSR incluído”. **NÃO RESPONDEM PORQUE** tratam de comissionados.
- `app/core/regua_cct.py:138-140` — CCT cl. 38-d: “considerada normal de 60 (sessenta) minutos”. **NÃO RESPONDE PORQUE** trata da duração da hora noturna.

**Limite documental:** `app/docs/cct/` não consta na cópia. O inteiro teor da Lei 605/49, das Súmulas 146 e 172 e das convenções permanece [nao verificado]. A skill de validação exige a resposta pela regra (`.claude/skills/validacao-do-calculo/SKILL.md:15-16`).

**Pergunta ao Ronald**

As horas trabalhadas em dia pago em dobro também devem aumentar o reflexo das horas extras no repouso?

Exemplo hipotético, mantendo cinco dias trabalhados, dois repousos, 2h30 extras comuns e 5h trabalhadas em feriado pago em dobro. Fórmula de referência em `app/ponto/tests/test_dsr_reflexo_sumula172.py:4-5`.

- **A — Excluir a dobra:** 150 ÷ 5 × 2 = **60 minutos (1h)** de reflexo.
- **B — Incluir a dobra:** (150 + 300) ÷ 5 × 2 = **180 minutos (3h)** de reflexo.

A opção B acrescentaria 2h de reflexo à apuração. Ambas preservam o pagamento da dobra. A diferença monetária efetiva no holerite está [nao verificado].

**Regra 51 permanece sem resposta normativa localizada.**

## 29/12 19:59 · sessao dbdf2f5b06f5 · O280 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: corrigir item 1 | onde: bin/disjuntor.py:3228

**0. Divergências anteriores**

- Sim. Lacuna de lei registrada antes do código. app/docs/LEIS.md:138.
- Sim. Vez respeitada em todos os passos. x_1_aval.txt:1.
- Sim. Defeito plantado em memória preserva a zona inviolável. CLAUDE.md:123.
- Sim. Censo anterior e leitura final previstos. CLAUDE.md:177.

**DIVERGÊNCIA**

- Item 1. O aval limita a abertura à fatia 1. A frase “a regra 25 segue sem esperar” contraria o dossiê, que exige perguntas resolvidas para abrir construtor. A linha `lei:` estaciona a obra inteira. .claude/skills/fila-e-dossie/SKILL.md:34, bin/hook_stop_fila1.py:1732-1784.
- Correção mínima: “Se a lacuna da regra 51 persistir, a regra 25 fica preparada no papel e o construtor aguarda a resposta.” bin/disjuntor.py:3227-3228.

**OBSERVAÇÃO**

- Item 2. Conforme. Somente testes, 180 linhas, uma volta, com pino e gêmeo medido. x_1_aval.txt:1, app/ponto/tests/test_o280_bateria_da_lei.py:54-61.
- Item 3. Conforme. Todos os passos sujeitos à vez e à vaga sobrante. x_1_aval.txt:1.
- Item 4. Conforme. Mutante em memória permitido, com falha pelo motivo certo. .claude/skills/codex-e-agentes/SKILL.md:22-23.
- Item 5. Conforme. Nenhuma ampliação do escopo autorizado. x_1_aval.txt:1, CLAUDE.md:31.

**NÃO VERIFICADO**

- Cobertura das 15 regras, estimativa de 50 linhas, ausência de lei para a regra 51 e horários dos dois pousos. [nao verificado]

**2. Escopo:** respeitado, ressalvada a divergência do item 1. x_1_aval.txt:1.

**3. Portões do pouso** [nao verificado]

- Lei respondida, dossiê fechado, reconferência válida e vez cumprida. CLAUDE.md:239-241, bin/disjuntor.py:3227-3228, x_1_aval.txt:1.
- Teto respeitado, prova do defeito e volta do meio verdes. x_1_aval.txt:1, CLAUDE.md:150-154.
- Verificador aprovado, inteira certificada e opus final aprovado. .claude/skills/cura-e-selos/SKILL.md:38-54.
- Árvore certificada intacta e deploy pelo rito obrigatório. .claude/skills/raias-e-pouso/SKILL.md:41-49.

## 29/12 19:57 · sessao 5859ae733ddb · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila | onde: CLAUDE.md:248 [nao verificado]

DIVERGENCIA: nenhuma demonstrada pelas regras e pelo dado fornecido.

OBSERVACAO 1 — Cabe ao titular aceitar o risco transitório descrito. A L-107 exige merge e recarga no mesmo ato, e o B3 admite liberação pelo titular. (app/docs/LEIS.md:135; bin/disjuntor.py:2809)

OBSERVACAO 2 — A opção (b) autoriza expressamente a subida como estava. O rearme manual dispensa nova aprovação para liberar o B3. (x_1_aval.txt:1; bin/disjuntor.py:2286-2293)

OBSERVACAO 3 — O escopo relatado respeita o aval literal. A construção da outra obra depende do aval próprio. (CLAUDE.md:196; x_1_aval.txt:1)

OBSERVACAO 4 — Nenhum ato adicional exigido pelo aval literal foi identificado. Seguir a fila e parar em lei ou `!` está de acordo com CLAUDE.md:248.

NAO VERIFICADO — Suíte verde, demais portões do pouso, duração efetiva da janela, trilhas dos rearmes e documentos de 28 e 29/12. [nao verificado] [nao verificado]

## 29/12 19:54 · sessao bfdd443f0633 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: abrir construtor da fatia 1 | onde: CLAUDE.md:255 [nao verificado]

**DIVERGENCIA**

Nenhuma encontrada nas regras conferidas, consideradas as emendas literais do aval.

**0. Divergências anteriores**

- ENTRADA-DE-OBRA (2): sim. A dispensa expressa fecha a divergência. CLAUDE.md:263.
- Hora da foto: sim. A resposta emenda o corte anterior exclusivamente na Folha. app/templates/folha/_gestao_barra.html:6.

**1. ENTRADA-DE-OBRA**

- (a) Pedido de produto. A composição atual da tela ainda contém os elementos que devem sair. app/folha/views_gestao.py:239-293.
- (b) Impacto declarado de 0 colabs e 0 minutos. Os itens preservam as autoridades do cálculo e do TXT. app/folha/retrato_folha.py:1068; app/folha/export.py:590.
- (c) A implementação cabe nas rotinas, componentes e portas existentes. app/folha/views_gestao.py:79; app/folha/services/exportacoes.py:6.
- (d) Nenhuma dependência impeditiva identificada na fatia 1. A fatia 2 espera expressamente a Resolver. CLAUDE.md:274-277; app/chamados/views_resolver.py:392.
- (e) Tetos escritos em x_1, respectivamente 220/350 e 200/300 linhas, uma volta cada. Conforme CLAUDE.md:278.

**OBSERVACAO — 2. Itens do aval**

1. Hora: conservar o juiz, o aviso integral no title e o carimbo mais antigo em Todas as empresas. app/folha/retrato_folha.py:1677; app/folha/views_retrato.py:213.
2. Retiradas: autorizadas pelas emendas. Preservar as rotas e o filtro antigo de Dias. app/folha/views_gestao.py:256-293; app/folha/urls.py:8-12.
3. Blocos: usar `quadros_da_gestao` e `recortar`. Zero deve ser informação sem botão. `aberto` já é estado de apresentação. app/folha/retrato_folha.py:1080-1098; app/folha/views_gestao.py:69; app/docs/LEIS-UI.md:39.
4. Colunas: conservar as situações existentes e o filtro cumulativo. app/folha/views_gestao.py:147-156; app/docs/LEIS-UI.md:68.
5. PDF: transmitir o recorte do bloco aberto, inclusive nas atualizações parciais. app/folha/views_gestao.py:361; app/docs/LEIS-UI.md:12.
6. PDF geral: confirmados 26 templates consumidores. A emenda permite cor e peso. Permanecem partial único, SVG, rótulo e title. app/templates/core/_btn_pdf.html:34-46; app/docs/LEIS-UI.md:95-118.
7. Histórico: a emenda resolve O100 e DINHEIRO (3). Preservar `anotar_vigencia`/`so_vigentes`, cópia fiel e acesso por `ver_folha`. Garantir consulta das tentativas mesmo em competência sem vigente. app/docs/BACKLOG.md:1449; .claude/skills/dinheiro-e-exportacao/SKILL.md:46; app/folha/models.py:294-305; app/folha/views.py:649-683.
8. Rubricas: Configurações exige `ver_configuracoes`, Rubricas exige `editar_folha`. Conservar ambas as travas e as demais portas. app/core/views_config.py:33-37; app/folha/views.py:35-39.
9. Resolver: reutilizar a gaveta e preservar `pode_abrir_resolver`, as permissões dos atos e a leitura do espelho. app/chamados/views_resolver.py:392-459; app/colaboradores/mixins.py:368.
10. Medida anterior à fatia 2: chamar a leitura real dos casos. O resultado não segura a fatia, conforme x_1. app/chamados/views_resolver.py:407.

**3. Plano da sessão**

- (1) Conforme. Entrada respondida e dispensa expressa. CLAUDE.md:255-283.
- (2) Conforme. A cláusula pétrea entrega `.claude/` ao construtor nesta obra nova. CLAUDE.md:344-355.
- (3) Conforme. A volta intermediária inclui também selos de host por tocar `.claude/`. CLAUDE.md:151-154; .claude/skills/codex-e-agentes/SKILL.md:28-34.
- (4) Conforme quanto à separação da fatia 2. CLAUDE.md:274-277.
- (5) Conforme. Medir separadamente as duas permissões pela função real. app/colaboradores/mixins.py:348.
- (6) Conforme à ordem literal do aval. Estado atual dos comboios [nao verificado].
- (7) Conforme. Os três registros ficam fora da construção. app/docs/BACKLOG.md:2844; demais registros [nao verificado].
- (8) Conforme. O escopo é de apresentação e leitura. CLAUDE.md:10-31; CLAUDE.md:195.

**4. Proibido**

Os pontos de atenção são o contador e PDF (3–5), a vigência e preservação do TXT (7), as permissões (8–9) e a reutilização da gaveta (9). Todos têm caminho compatível com o aval. app/folha/retrato_folha.py:1080; app/folha/models.py:294; app/colaboradores/mixins.py:348-372.

**NAO VERIFICADO**

- Hash independente da cópia, cortes de 28–29/12 ausentes, censo informado, dados de produção e situação dos comboios [nao verificado].
- Quantidade de contas do item (8), medida do item (10) e o caso de origem em produção [nao verificado].

**5. O que segura o pouso da fatia 1** [nao verificado]

- RED pelo motivo certo, defeitos plantados, teto e uma volta. CLAUDE.md:19-20; teto em x_1.
- Volta intermediária verde, incluindo selos de host, seguida de verificador independente. CLAUDE.md:151-154. [nao verificado]
- Caso de origem nas duas cascas, a 1920 e 1366, soma dos seis blocos por empresa e três fotos exigidas no Pronto de x_1. CLAUDE.md:38-41.
- Preservação das contas, filtros, arquivos, portas e permissões nos testes. CLAUDE.md:164-177. [nao verificado]
- Suite inteira certificada e bateria de host na árvore que pousa. .claude/skills/suite-e-pistas/SKILL.md:18-23.
- Leitura final independente com `APROVA-DIFF`. CLAUDE.md:352-355.
- Comboio autorizado, merge e deploy no mesmo ato, seguido da linha de aviso exigida em x_1. .claude/skills/raias-e-pouso/SKILL.md:19-20.

## 29/12 19:51 · sessao b1e0c74a03cb · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/reconciliador.py:1748

### Entrega

Diff aplicado na cópia, dentro do teto. [nao verificado]

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/chamados/reconciliador.py` | 5 | 3 |
| `app/ponto/services/fechamento.py` | 5 | 4 |
| `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py` | 80 | 3 |

As duas etapas comuns passam a adquirir exclusivamente a trava do colaborador, com releitura dentro do atomic. O parâmetro `tomar_empresa` mantém o padrão anterior para os demais chamadores. `app/ponto/services/fechamento.py:2522-2545`

A seleção da função comum preserva a assinatura de um argumento dos dublês existentes. `app/chamados/reconciliador.py:1679`

### Asserções

| RED | Antes | Depois |
|---|---|---|
| R1 | Ausente | Evento baixado sem falhas enquanto Empresa está travada. `test_…concorrencia.py:66` |
| R2 | Ausente | Batida persistida e mensal gravado durante cada etapa comum. `test_…concorrencia.py:73` |
| R3 | Ausente | Baixa e igualdade da conta mensal com a execução serial, nas duas ordens. `test_…concorrencia.py:90` |
| R4 | Empresa antes do pedido | Asserção existente preservada. `test_…concorrencia.py:38` |

### Quatro defeitos a plantar

**M1 — Empresa de volta na reconciliação.** `app/chamados/reconciliador.py:1748`

Trecho literal:

```python
with _colaborador_do_evento_travado(colab_id) as colab:
    adiar = _processar_eventos_do_colaborador(colab, lote, instante, efeitos, falhas)
```

Trocar a função do `with` por `fechamento._colaborador_do_evento_travado`. Derruba R1 e R2 na reconciliação pelo bloqueio de Empresa. [nao verificado]

**M2 — Empresa de volta na fábrica.** `app/chamados/reconciliador.py:1753`

```python
with _colaborador_do_evento_travado(colab_id) as colab:
    perguntar_por_eventos(colab, lote, instante)
```

Fazer a mesma troca nessa ocorrência. Derruba R1 e R2 na fábrica pelo bloqueio de Empresa. [nao verificado]

**M3 — Etapa comum sem trava.** `app/ponto/services/fechamento.py:2536`

Trocar:

```python
PerguntaDisputa.trava_na_ordem(colaborador_id)
```

por:

```python
if tomar_empresa: PerguntaDisputa.trava_na_ordem(colaborador_id)
```

Derruba R2 na asserção `self.assertIn(col.pk, colaboradores_travados())`. [nao verificado]

**M4 — Pedido financeiro só com trava da pessoa.** `app/chamados/reconciliador.py:1793`

Trocar:

```python
with _colaborador_do_evento_travado(dono.colaborador_id) as colab:
```

por:

```python
with _colaborador_do_evento_travado(dono.colaborador_id, tomar_empresa=False) as colab:
```

Derruba `test_empresa_antes_do_pedido`, pois o consumidor deixa de alcançar a barreira de Empresa antes do pedido. [nao verificado]

### Travas dentro das etapas

- O cartório detecta a ordem inversa e adia a lavra que exige Empresa para depois do commit. `app/ponto/services/cartorio.py:2453-2477,2533`
- A porta de HE condiciona a aquisição de Empresa à ausência de colaboradores previamente travados. `app/ponto/portas/he.py:160-176`
- A recusa de HE conserva sua trava SHARE da tabela de exportações. `app/ponto/portas/he.py:395-406`
- O fechamento protegido barra a escrita com `ordem_travas` quando falta a precedência de Empresa. `app/ponto/services/fechamento.py:1133-1150`

`git diff --check` passou. Suíte, RED e mutantes ficaram para a sessão, conforme solicitado. A ausência de deadlock eventualmente absorvido pela batida ainda está [nao verificado]. [nao verificado]

## 29/12 19:51 · sessao 485661fc2c52 · CENTRAL-DE-ACAO-LISTA-F4 · censo · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: construir item (5) | onde: app/chamados/services/resolver_lavrado.py:59

## 1. O caminho de hoje

O ponto de economia é a montagem em `_adaptar`. Ela acontece antes de qualquer filtro e instancia os objetos de cadastro e de chamado de todas as pessoas da fotografia corrigida. A apresentação propriamente dita já está limitada à página. (app/chamados/services/resolver_lavrado.py:59-81; app/chamados/views_resolver.py:330-355)

| Ordem | Passo | Trabalho realizado |
|---|---|---|
| 1 | Clique no motivo | A pílula leva os filtros no endereço. O navegador pede a nova lista por GET. (app/chamados/views_resolver.py:259-274; app/templates/core/_barra_gestao.html:68; app/templates/chamados/partials/_js_resolver.html:797-805,150-157) |
| 2 | Porta | `pagina` abre uma fotografia de leitura `REPEATABLE READ`. `_pagina` confere acesso, empresas, filtros e período. (app/chamados/urls.py:31; app/chamados/views_resolver.py:303-322) |
| 3 | Conta da Central | `_pendencia_de_he` consulta os atalhos da HE das empresas visíveis, conforme a permissão. (app/chamados/views.py:868-881) |
| 4 | Tabela | `_controle` verifica geração, versão e validade de 25 minutos. `fila` lê todas as linhas lavradas e confere seus metadados e sinais de falha. (app/chamados/services/resolver_lavrado.py:20-28,104-118) |
| 5 | Avisos | `_reconciliar` fecha o alcance das pessoas avisadas, relê seus casos e substitui as linhas antigas pelas atuais em memória. (app/chamados/services/resolver_lavrado.py:31-45) |
| 6 | HE viva | `_he_atual` retira as linhas de HE lavradas e insere as produzidas pela leitura atual. O item (3) já usa `leitura_curta`. (app/chamados/services/resolver_lavrado.py:48-56; app/chamados/services/resolver.py:67-86) |
| 7 | Objetos | `_adaptar` consulta colaboradores, postos, praças e chamados em lote. Monta o dicionário completo de cada caso e verifica se todas as referências existem. (app/chamados/services/resolver_lavrado.py:59-81) |
| 8 | Catálogo e recorte | Obtém as opções de posto e praça, resolve seleções inválidas e aplica empresa, local, período e busca. (app/chamados/services/resolver_lavrado.py:127-128; app/chamados/services/resolver.py:99-104,111-142) |
| 9 | Respostas | `_respostas` consulta perguntas e decisões, confere o estado histórico de cada resposta dos casos vivos do recorte e preenche os textos. Uma divergência invalida a fotografia inteira para aquele pedido. (app/chamados/services/resolver_lavrado.py:84-101,129-130) |
| 10 | Separação | Os casos pagos viram contadores por lado. Os demais formam `dados['vivos']`. (app/chamados/services/resolver.py:185-189) |
| 11 | Quadro e ordem | Aplica lado e motivo, agrupa por pessoa, escolhe o principal, conta os outros casos e ordena as pessoas. (app/chamados/views_resolver.py:330; app/chamados/services/resolver.py:192-208) |
| 12 | Página | Confere o marcador assinado, retira pessoas anteriormente vistas, corta 50 e calcula avanço e recuo. (app/chamados/views_resolver.py:331-347) |
| 13 | Apresentação | Completa somente os principais da página. (app/chamados/views_resolver.py:348-355; app/chamados/services/resolver_lavrado.py:134-154) |
| 14 | Contadores e desenho | Forma os tokens `contados` das pessoas abertas na página usando todos os seus casos vivos do recorte. Calcula as pílulas sobre `dados['vivos']` e renderiza a tela. (app/chamados/views_resolver.py:364-386) |

A volta para a leitura viva acontece entre os passos 9 e 11, quando o leitor da tabela devolve `(None, None)`. A partir daí, `resolver.fila` fornece os dados e os mesmos filtros e paginação são aplicados. (app/chamados/views_resolver.py:324-352)

## 2. Quem usa cada resultado

| Função | Leitores |
|---|---|
| `_adaptar` | Atualmente, `resolver_lavrado.fila`. (app/chamados/services/resolver_lavrado.py:124) |
| `_respostas` | Exclusivamente a conferência do recorte lavrado em `fila`. (app/chamados/services/resolver_lavrado.py:129) |
| `resolver_lavrado.fila` | `_pagina`, inclusive recarregamentos e trocas de filtro. A prova de sombra intercepta essa função para forçar a leitura viva. (app/chamados/views_resolver.py:324; app/chamados/tests/test_resolver_lavrado.py:65-73) |
| `resolver_lavrado.apresentar` | Os principais da página e a prova de sombra, que deliberadamente apresenta todos os casos. (app/chamados/views_resolver.py:349; app/chamados/tests/test_resolver_lavrado.py:53-62) |
| `catalogo_de_casos` e `no_recorte` | Lista lavrada, fonte viva e escritor da tabela. `no_recorte` também atende gaveta, consulta de HE decidida e cobrança em lote. (app/chamados/services/resolver.py:132-173,292-315; app/chamados/services/resolver_lavrado.py:127-128; app/chamados/views_resolver.py:420; app/chamados/views_cobrar.py:55-63) |
| `do_quadro`, `_antiguidade`, `por_pessoa`, `chave_contada` | Página, gaveta, escolha do próximo caso, tokens de contagem, cobrança e prova de igualdade. (app/chamados/services/resolver.py:106-108,192-208,228-232,307-326,393-397; app/chamados/views_resolver.py:330,367; app/chamados/views_cobrar.py:62-63; app/chamados/tests/test_resolver_lavrado.py:60-79) |

### Gaveta, próxima pessoa e atos

- A gaveta chama `resolver.da_pessoa`, que lê os casos vivos da pessoa. Recebe o endereço do filtro, a chave do caso e o token da lista. (app/chamados/views_resolver.py:392-425,451-461)
- A próxima pessoa é escolhida nas linhas da página. A busca adiantada usa o endereço e o token `contados` da linha correspondente. (app/templates/chamados/partials/_js_resolver.html:306-341,386-397)
- As decisões de chamado e de HE passam pelas portas existentes. (app/chamados/views_resolver.py:485-539)
- A cobrança em lote reaplica o recorte sobre chamados vivos. A validação em lote tem classificação, prévia e gravação próprias. (app/chamados/views_cobrar.py:55-63,150-190,458-511)

A mudança pode ficar inteiramente em `resolver_lavrado.py`. Os leitores comuns continuam usando o mesmo contrato de campos necessário a cada operação. (app/chamados/services/resolver_lavrado.py:59-154; app/chamados/views_resolver.py:324-371)

## 3. Campos necessários antes do corte

| Operação | Campos necessários | Origem atual |
|---|---|---|
| Empresa | `empresa_id` | Linha lavrada ou substituída. (app/chamados/services/resolver_lavrado.py:72; app/chamados/services/resolver.py:101-102) |
| Posto e praça | Identidade do posto e da praça, respectivos nomes para o catálogo | IDs da linha e cadastro. (app/chamados/services/resolver_lavrado.py:61-62,70; app/chamados/services/resolver.py:111-142) |
| Período | `dia`, inclusive ausência de dia | Dia já julgado na linha. (app/chamados/services/resolver_lavrado.py:73; app/chamados/services/resolver.py:89-104) |
| Busca | Nome e CPF atuais | Cadastro do colaborador. Busca normalizada em maiúsculas, por trecho do nome ou do CPF. (app/chamados/services/resolver_lavrado.py:60; app/core/filtro.py:74-108,153-154,213-217) |
| Lado | `lado` | Linha corrigida. (app/chamados/services/resolver.py:106-108) |
| Motivo | `motivo` | Linha corrigida. (app/chamados/services/resolver.py:106-108) |
| Folha entregue | `folha_paga`, `lado` | Linha corrigida. (app/chamados/services/resolver.py:185-189) |
| Principal da pessoa | `dia` ou `abertura`, presença de chamado, PK do chamado, PK da pessoa | Linha corrigida. (app/chamados/services/resolver.py:192-208) |
| Ordem das pessoas | Dia efetivo do principal, nome atual, PK da pessoa | Linha e cadastro. (app/chamados/services/resolver.py:197-200) |
| Outros casos | PK da pessoa e todas as ocorrências no quadro escolhido | Casos vivos após lado e motivo. (app/chamados/services/resolver.py:202-208) |
| Pílulas | `lado`, `motivo`, `folha_paga` | Todo o recorte corrigido, antes da seleção de lado e motivo. (app/chamados/views_resolver.py:234-300) |
| Token `contados` | PK da pessoa, chave, lado, motivo, empresa e competência da HE | Todos os casos vivos do recorte pertencentes à pessoa da página. (app/chamados/services/resolver.py:228-232; app/chamados/views_resolver.py:364-370) |
| Conferência das respostas | `resposta_pergunta_id`, `resposta_em`, `lista_lavrada_em`, `folha_paga` | Linha corrigida, pergunta e decisões consultadas. (app/chamados/services/resolver_lavrado.py:84-101,129) |

Há ainda uma conferência de integridade anterior ao recorte. A ausência de colaborador, chamado, posto ou praça referenciado provoca a leitura viva, mesmo quando a linha ficaria fora da página. Essa propriedade precisa sobreviver à leitura leve. (app/chamados/services/resolver_lavrado.py:66-69,124-126)

### Campos exigidos somente na apresentação

- Assunto, título, contexto, módulo, data de criação e demais campos do chamado carregados atualmente. (app/chamados/services/resolver_lavrado.py:63-65,143-149)
- Dia do fato, verbo, minutos, competência completa, referências e origem da frase. (app/chamados/services/resolver_lavrado.py:72-81,134-154)
- Texto da resposta, supervisor, idade da espera, folha formatada e situação no aparelho. (app/chamados/services/resolver.py:221-226,260-289)

## 4. Desenho mínimo

**Manter o caminho atual até a paginação, alimentando-o com uma representação leve dos casos.**

Proponho mudar somente `app/chamados/services/resolver_lavrado.py`, nos três pontos seguintes.

### A. `_adaptar(linhas, *, leve=False)`

Extrair uma montagem comum dos campos necessários para selecionar e contar. No modo leve:

- Ler `pk`, `nome`, `cpf` por `values_list` de todos os colaboradores referenciados.
- Ler somente os PKs dos chamados para conferir existência e fornecer a identidade usada na ordenação e nos tokens.
- Conservar os objetos de posto e praça necessários ao catálogo.
- Produzir dicionários leves, com referências simples contendo os atributos que os leitores atuais consultam.
- Acrescentar os demais campos e carregar os objetos ORM completos somente no modo de apresentação.

A identidade, seleção e ordem continuam pertencendo aos leitores de `resolver.py`. A adaptação copia campos da fonte já julgada. (app/chamados/services/resolver_lavrado.py:59-81; app/chamados/services/resolver.py:99-142,185-208,228-232)

`fila` chama `_adaptar(linhas, leve=True)`. (app/chamados/services/resolver_lavrado.py:124)

### B. `_respostas(casos)`

Conservar a extensão da conferência e a assinatura.

A função precisa da linha original e da pergunta com suas decisões. Atualmente exige um dicionário completo porque termina chamando `preencher_resposta`, que pode acessar o assunto e o título do chamado.

É possível guardar no dicionário leve o par `(pergunta, leitura_composta)` já conferido e deixar a formação do texto para a apresentação. O instante da composição, seu predicado e o retorno `False` permanecem exatamente os atuais. (app/chamados/services/resolver_lavrado.py:84-101; app/chamados/services/resolver.py:260-269; app/chamados/models.py:5161-5173)

### C. `apresentar(casos, *, agora)`

No início, montar os casos completos das linhas recebidas com `_adaptar`. Transferir a resposta anteriormente conferida, usando `texto_resposta` e `preencher_resposta`. Prosseguir com a apresentação existente.

O chamador de produção já passa somente os principais da página. O chamador da prova de sombra continua podendo passar todos os casos, inclusive os secundários, para comparação. (app/chamados/views_resolver.py:347-355; app/chamados/tests/test_resolver_lavrado.py:53-62)

Essa escolha também preserva os objetos completos no resultado entregue ao template.

**Limite importante:** a produção das linhas substitutas por aviso e HE viva já exige casos da fonte viva. Essa preparação antecede `_adaptar` e permanece como hoje. O corte proposto elimina a montagem completa posterior de toda a fotografia, que é o pedaço identificado como “objetos” no dado fornecido. (app/chamados/services/resolver_lavrado.py:31-56,119-124; app/chamados/services/lista_resolver_lavrada.py:138-173; x_3_medida.txt:19)

Estimativa de implementação dentro de 80 linhas de produto. A contagem efetiva depende do diff. [nao verificado]

## 5. Tempo

A condição de abertura fechou. As medianas posteriores à subida são de 0,79 a 0,87 s para HE e de 0,78 a 0,85 s para Batida. (x_3_medida.txt:10-17)

A decomposição disponível foi medida antes da subida do item (3).

| Pedaço | Medido | Efeito esperado do item (5) |
|---|---:|---|
| Objetos | 0,23 s | Economia principal, descontada a leitura leve e a montagem da página. |
| Respostas | 0,19 s | Pode economizar a formação de textos fora da página. Conserva a conferência inteira. |
| Tabela | 0,13 s | Continua integral. |
| Conta da Central | 0,09 s | Conservada. |
| Página | 0,03 s | Conservada. |
| Desenho | 0,02 s | Conservado. |
| HE | 0,52 s | Medida anterior à cura do item (3). |

Fonte dos tempos e da condição de medição: x_3_medida.txt:19. Atribuição dos trabalhos: app/chamados/services/resolver_lavrado.py:48-131; app/chamados/views_resolver.py:322-386.

A conta para alcançar 0,5 s é:

- Partida aproximada: **0,80 s**.
- Economia necessária: **0,30 s**.
- Mesmo eliminando hipoteticamente os 0,23 s inteiros de objetos, sobrariam **0,57 s**.
- Faltariam pelo menos 0,07 s, além do custo da leitura leve e dos objetos da página.

(x_3_medida.txt:10-19; cálculo sobre os números fornecidos.)

Portanto, **o ganho medido atribuível aos objetos, sozinho, é insuficiente**. O próximo pedaço que poderia contribuir é o das respostas, mas a fonte não discrimina o custo do julgamento e o da formatação. A economia efetiva e a decomposição posterior ao item (3) estão [nao verificado].

O item deve ser entregue se passar na igualdade e melhorar o tempo, conforme o caso de origem do aval. (x_1_aval.txt:4,9-10)

## 6. Testes [nao verificado]

### Testes existentes que passam sem alteração [nao verificado]

| Arquivo | Propriedade |
|---|---|
| app/chamados/tests/test_resolver.py:168-205 | Contadores, motivo, lado e folha entregue. |
| app/chamados/tests/test_resolver.py:318-365 | Período, empresa, posto, praça, nome, CPF, ordem e páginas. |
| app/chamados/tests/test_resolver.py:369-382 | Resposta e rótulo de escolha. |
| app/chamados/tests/test_resolver.py:608-655 | Número de consultas constante, inclusive HE e gaveta. |
| app/chamados/tests/test_resolver_lavrado.py:163-239 | Leitura lavrada, ausência de escrita, filtros, páginas e invalidação. |
| app/chamados/tests/test_resolver_lavrado.py:271-339 | Avisos e HE viva. |
| app/chamados/tests/test_resolver_lavrado.py:372-403 | Identidades da HE, supervisor e espera. |
| app/chamados/tests/test_resolver_lavrado.py:587-671 | Resposta concorrente, empate e deslocamento entre páginas. |
| app/chamados/tests/test_resolver_lavrado.py:673-744 | Igualdade, cobertura, secundários, ordem e custo. |
| app/chamados/tests/test_resolver_lavrado.py:800-858 | HE lida uma vez, decisões e consultas constantes. |
| app/chamados/tests/test_resolver_decide.py:361-476 | Contadores da gaveta, mudanças de lado e custo. |

Em particular, `_fotografia_tela` precisa continuar funcionando sem mudança. Ela passa todos os casos a `apresentar`, compara seus campos e percorre todas as páginas. Alterar essa testemunha para medir somente os principais esconderia divergências dos casos secundários. (app/chamados/tests/test_resolver_lavrado.py:35-115)

### Testes novos [nao verificado]

- **R1:** montagem completa dos objetos ORM somente dos principais da página, com 52 pessoas e casos secundários.
- **R2:** busca por nome e CPF de pessoa que estava na segunda página.
- **R3:** pílulas e tokens conservados com aviso, HE viva, caso entregue e motivo filtrado.
- **R4:** recusa de resposta empatada com a lavratura, pertencente a pessoa fora da página. A leitura deve voltar à fonte viva e corrigir ambos os lados.
- **R5:** referência de cadastro ausente fora da página continua invalidando a leitura lavrada.

R1 é o RED de custo. R2 a R5 caracterizam propriedades já existentes e devem derrubar os respectivos defeitos plantados. (app/chamados/services/resolver_lavrado.py:59-131; app/chamados/views_resolver.py:330-371; app/chamados/tests/test_resolver_lavrado.py:587-744)

## 7. Perguntas de lei

**Zero.**

As candidatas aplicáveis foram conferidas.

| Candidata | Resposta |
|---|---|
| CENTRAL-DE-ACAO-LISTA-5000 | Determina campos, período, ordem e leitura em lote da página. (app/docs/CORTES.md:2210-2234) |
| QUATRO-RESPOSTAS | Determina que a soma das páginas corresponda à pílula do quadro escolhido. (app/docs/CORTES.md:2241-2248) |
| RESOLVER-NUMA-PISCADA | Estabelece a tabela como testemunha reconstruível, com fonte e escritor únicos. (app/docs/CORTES.md:2544-2563) |
| GAVETA-E-RESCISAO | A cura individual e os contratos da HE permanecem aplicáveis. (app/docs/CORTES.md:2600-2607) |
| RESOLVER-LE-A-TABELA-JA | Determina a origem da lista, dos filtros e dos contadores, a leitura viva e a igualdade. (app/docs/CORTES.md:2892-2908) |
| RESOLVER-RELE-SO-A-PESSOA | Define a substituição do alcance avisado e a HE viva. (app/docs/CORTES.md:3395-3408) |
| LISTA-VOLTA-CURTA | Protege coerência de lado e resposta e o avanço da pessoa. (app/docs/CORTES.md:2735-2749) |
| RESOLVER-NADA-FALTA | Conserva as autoridades dos atos em lote. (app/docs/CORTES.md:2976-2993) |
| L-130 | A conferência continua pertencendo ao juiz da resposta. (app/docs/LEIS.md:153) |

O aval fornecido resolve expressamente a seleção anterior à montagem. A escolha da representação leve é definição técnica, abrangida pela PARADA 5. (x_1_aval.txt:9-10; CLAUDE.md:198-207; .claude/skills/paradas-e-avais/SKILL.md:40-46)

O hash é o informado no pedido. `git grep` não pôde ser executado porque a cópia disponível não contém metadados Git acessíveis. O censo de referências foi realizado com `rg`. HEAD e estado de limpeza [nao verificado].

# PEDIDO DO CONSTRUTOR

PAPEL: construir

## Resolver, item (5) — filtrar antes de montar

OBRA: CENTRAL-DE-ACAO-LISTA-F4

AVAL: RESOLVER-PISCA-2912-1345, x_1, itens (5) e (6).

APETITE: uma fatia, 80 linhas de produto, 200 de teste e uma volta depois da primeira leitura do verificador. Rito de mão única conforme o aval. (x_1_aval.txt:9-10,13; CLAUDE.md:161-179) [nao verificado]

CONDICAO DE ABERTURA: cumprida. Com os itens (1), (3) e (4) no ar, as medianas de troca de motivo permanecem acima de 0,5 s. (x_3_medida.txt:10-17)

BASE: @H@ (`cec2fe93bfa50605bf34a9743be70f2205d2c724`, conforme o despacho; conferir HEAD).

COPIA: @W@ (HEAD = BASE, limpa; conferir).

CASO-DE-ORIGEM: em 29/12/2026, competência 01/2027, trocar o motivo da lista Resolver monta os objetos de apresentação somente para as pessoas da página solicitada. A busca encontra qualquer pessoa do recorte. Os casos, campos, ordem, pílulas, páginas e tokens permanecem iguais. Alvo de 0,5 s. (x_1_aval.txt:4,9-10; app/chamados/views_resolver.py:324-371)

ARQUIVOS:

- `app/chamados/services/resolver_lavrado.py`
- `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py` (novo)

## decisoes

**A-1.** Preservar a leitura do controle, a conferência dos metadados, os sinais de falha, a reconciliação dos avisos e `_he_atual`, na ordem atual. A fatia começa na adaptação da fotografia corrigida. (app/chamados/services/resolver_lavrado.py:20-56,104-124)

**A-2.** Acrescentar `leve=False`, somente por palavra-chave, a `_adaptar(linhas, *, leve=False)`. Manter uma montagem comum das chaves `colab`, `posto`, `praca`, `chamado`, `chave`, `lado`, `motivo`, `empresa_id`, `dia`, `abertura`, `folha_paga`, `competencia_he` e `lavrada`. (app/chamados/services/resolver_lavrado.py:59-81)

**A-3.** No modo leve, consultar todos os colaboradores referenciados com `values_list('pk', 'nome', 'cpf')`, formando referências simples com esses atributos. Consultar os PKs dos chamados com `values_list('pk', flat=True)`, formando referências simples com `pk`. Conservar os objetos de posto e praça para o catálogo. Manter integralmente a conferência da existência das quatro referências, inclusive fora dos filtros e da página. (app/chamados/services/resolver_lavrado.py:59-70; app/chamados/services/resolver.py:111-142; app/core/filtro.py:153-157)

**A-

[truncado em 20000 de 35022 caracteres]

## 29/12 19:44 · sessao a83fa761d34a · FOLHA-GESTAO-ETAPA-4 · censo · origem=Code

RESUMO: achado | Os oito itens cabem nas portas existentes, mas a soma dos motivos tem uma armadilha no contador de Falta resolver | proximo: RED da soma com Responsável e do histórico com versões anteriores | onde: app/folha/retrato_folha.py:901,1068

## (1) A hora

- A frase vermelha está na linha 6 da barra. A hora vem de `RetratoFolha.lavrado_em`, usando a foto mais antiga entre as empresas selecionadas. Sem foto, `atualizado=None`. app/templates/folha/_gestao_barra.html:6; app/folha/views_retrato.py:203-222
- Usar sempre `atualizado` em cinza, acrescentando a data quando diferente de `rec['hoje']`. Sem foto, conservar a mensagem da lista. app/folha/views_gestao.py:347; app/templates/folha/_gestao_lista.html:3-4
- Title integral, com os horários locais preenchidos por empresa: `retrato lavrado em DD/MM HH:MM -- DESATUALIZADO: o fechamento mudou em DD/MM HH:MM, depois dele A situação da pessoa é de agora. A lista por motivo é da foto de DD/MM/AAAA HH:MM.` Havendo vários avisos, reunir todos. app/folha/retrato_folha.py:1677-1692; app/folha/views_gestao.py:342-345

## (2) O que sai

- Da barra saem o Raio-X do recorte, a gaveta Mais e o include da legenda. Do contexto saem `raiox_href`, `retrato_legenda` e `_quadro_situacao`. De `_atalhos` saem `link`, `mais`, a chamada de `janela_fechamento` e os três links. app/templates/folha/_gestao_barra.html:7-22; app/folha/views_gestao.py:239-292,353-359
- `PARTICAO` e a contagem de situações perdem o leitor visual da gestão. `ler_fechamentos` também entrega cadastro e universo para colunas. Preservar seu contrato nesta fatia. app/folha/services/gestao_fechamento.py:25,57-105; app/folha/views_gestao.py:318-337
- Permanecem `legenda_dos_leds` e `_retrato_legenda.html`, usados pelo Fechamento e pela ficha individual. app/folha/views_retrato.py:355,369; app/colaboradores/views.py:1229-1240; app/templates/folha/_retrato_o_que_fazer.html:102
- Permanecem os dois Raio-X. O do retrato tem leitor em `_retrato_barra.html:72`. O diário tem leitores em ponto/fechamento.html:87, folha/index.html:38 e folha/exportar.html:56, todos sob app/templates/. Quem cobrar permanece em app/templates/relatorios/index.html:102.
- Dias entra por `saldo` em `ler_grupos`, passa por `no_periodo` e `recortar`, segue nos endereços e no PDF. Retirar somente o quadro visual. Dar saída ao saldo legado pelo limpar, pois hoje esse endereço conserva os grupos. app/folha/retrato_folha.py:716-787,891-898; app/folha/views_retrato.py:223-249,268-272,450

## (3) Os seis blocos

- `MOTIVOS_DA_GESTAO` ordena Batida, Escala, Ausência, HE, Cadastro, Sem causa. A função já calcula todos pela mesma chamada a `recortar`, descartando os zeros ao final. app/folha/retrato_folha.py:1036-1044,1068-1098
- Acrescentar opção de entrega dos seis para a Folha. Manter o comportamento padrão do outro chamador, o PDF, que lê também os quadros Motivo e Dias para rotular o recorte. app/folha/views_retrato.py:439-455
- **Atenção à soma:** `_alterna` ao escolher `f` descarta os outros grupos. Assim, Falta resolver pode contar fora do Responsável ou saldo selecionado enquanto os motivos conservam esses filtros. Ajustar na própria `quadros_da_gestao` o recorte e o endereço de Falta resolver para conservar os eixos pertinentes. Praça, posto, escala e período já chegam em `universo`. app/folha/retrato_folha.py:901-959,1082-1098; app/folha/views_retrato.py:223-238
- `_lista` recebe os motivos, monta os endereços `aberto`, recorta somente o aberto e pagina de 50 em 50. Entram, Rescisão e busca por nome são listas diretas. app/folha/views_gestao.py:79-144
- Normalizar `tipo` legado antes do recorte da Folha para `aberto`, retirando o filtro `tipo` dos endereços e campos ocultos. Para um tipo que pertence a um único motivo, abrir o motivo correspondente. Combinações antigas abrangendo motivos diferentes exigem conservar a leitura direta exata. app/folha/retrato_folha.py:716-741,1036-1044; app/folha/views_gestao.py:83-102
- Tirar os cabeçalhos de dentro de cada `tbody` e usar `.flex .flex-wrap` ou `.grid`, com largura igual utilizando o dimensionamento já empregado no filtro da casa. Uma única tabela abaixo, com as linhas existentes. Zero cinza sem link, `aria-expanded` somente no controle clicável. Se houver retrato vazio, apresentar os seis zeros. app/templates/folha/_gestao_lista.html:3-65; app/static/css/hasner-ponto.css:508-528; app/templates/core/_filtro_campos.html:27-33
- HTMX troca `#gestao-lista`, devolve barra, empresa, filtros e campos de estado por OOB e publica a canônica. Preservar paginação, detalhes, Aprovar e Reabrir. app/templates/folha/_gestao_parcial.html:1-12; app/folha/views_gestao.py:105-144,361-363

## (4) Ver em colunas

- Mover `modo_href` para a linha da Empresa, com atualização OOB própria. O filtro universal inclui `_filtro_campos.html`, lugar do campo opcional `fu.opcoes_situacao`. Preencher essa chave somente na gestão em colunas, após `_filtro_da_tela`. app/templates/folha/gestao.html:15-32; app/templates/core/_filtro_universal.html:20-24; app/folha/views_gestao.py:334-356
- As sete opções vêm de `SITUACOES`. Em Todas, omitir Sem âncora. Substituir o hidden `gestao-situacao` pelo select sem duplicar `name` ou `id`, inclusive no parcial. app/folha/services/gestao_fechamento.py:19-24; app/folha/views_gestao.py:147-155; app/templates/folha/gestao.html:28
- `_estado_colunas` sanitiza situação, ordem e direção. `retorno_ato` reencontra a pessoa na situação e página após um ato. Preservar ambas as funções. app/folha/views_gestao.py:147-199,224-227; app/ponto/views.py:1477

## (5) PDF da Folha

- Usar a posição existente junto ao campo de busca, na ponta direita de `_filtro_campos`, com `pdf_href` opcional, 30 × 128 px e mesmo title. O PDF atual usa link direto. app/templates/core/_filtro_campos.html:117-134; app/templates/folha/_gestao_barra.html:8
- O OOB dos filtros hoje só atualiza inputs e selects, cancelando o swap. Atualizar também o href do PDF pelo seu id, sem perder o foco. app/templates/folha/gestao.html:101-116
- Acrescentar ao `recorte_exportacao` o `tipo` completo de `MOTIVOS_DA_GESTAO` correspondente ao bloco aberto. `retrato_pdf` já aceita esse eixo pela porta comum, inclusive com outros filtros. Página e pessoa ficam fora do PDF. app/folha/views_gestao.py:302,357; app/folha/views_retrato.py:418-451

## (6) Botão PDF do sistema

- As três formas são `<a href>`, `<button type="submit">` e `<button type="button" onclick="hxAbrir(...)">`. O SVG usa `currentColor`. app/templates/core/_btn_pdf.html:34-46; app/templates/core/_icone_pdf.html:4
- Uma classe exclusiva nas três formas e uma regra `.hx-btn.hx-btn-pdf:not(:disabled)` vence fundo, cor e borda `!important` de submit/primary, inclusive hover. Branco, `#b91c1c`, peso 700 e sombra normal. Preservar o tratamento de disabled. app/static/css/hasner-ponto.css:342-390,543-565
- Censo dos 26 arquivos com include direto. Prefixo dos caminhos abaixo: `app/templates/`. A = link, B = botão comum, S = submit, D = classe padrão `hx-btn hx-btn-sm`.

| Arquivo:linha | Forma/classe |
|---|---|
| inteligencia/index.html:12 | A/D |
| ponto/gestao_he.html:38 | S/hx-btn |
| ponto/partials/painel_ausencia.html:220 | A/D |
| chamados/detalhe.html:111 | A/D |
| chamados/detalhe_local.html:119 | A/D |
| escala/cadastro_x_realidade.html:11 | A/D |
| holerite/_busca_resultado.html:29 | A/D |
| holerite/lista_dp.html:66 | A/D |
| holerite/ver.html:54 | A/D |
| holerite/_celula_lista.html:148 | A/D |
| ferias/lista.html:45 | B/D |
| relatorios/espelho_lote.html:80 | S/hx-btn hx-btn-primary |
| relatorios/furos.html:16 | S/hx-btn |
| relatorios/_lote_espelho_progresso.html:53 | A/hx-btn hx-btn-primary hx-btn-sm |
| relatorios/historico_chamados.html:80 | S/hx-btn hx-btn-primary |
| relatorios/ranking_furos.html:32 | B/D |
| relatorios/espelho_pdf_avulso.html:84 | S/hx-btn hx-btn-primary |
| core/_filtro_campos.html:133 | B/D |
| core/partials/_painel_campo_dia.html:12 | A/D |
| core/_quadro_pdf.html:23 | repassa parâmetros |
| folha/historico_exportacoes.html:31 | A/hx-btn |
| folha/_gestao_historico.html:23 | A/D |
| folha/_gestao_barra.html:8 | A/hx-btn |
| folha/_retrato_barra.html:51 | A/hx-btn |
| folha/_rescisao_emissoes.html:14 | A/D |
| folha/_rescisao_posicao.html:20 | S/D |

- Consumidores indiretos incluem os dois PDFs do holerite e os dois PDFs da prévia da Folha. app/templates/holerite/_celula_lista.html:49-51; app/folha/views.py:535-546
- L9 exige partial único, rótulo, title e SVG. Seu texto sobre peso precisa da emenda. O selo de HE exige a regra azul global intacta. app/docs/LEIS-UI.md:95-119; app/core/tests/test_contract_btn_pdf.py:87-137; app/ponto/tests/test_smoke_gestao_he_cascata.py:247-272
- As duas cascas já carregam o CSS pelo `{% static %}`. Produção usa manifesto por conteúdo e o deploy contempla collectstatic. SW usa cache-first para estáticos, cujo endereço versionado muda, e seu BUILD_ID governa outros cinco arquivos. Nenhuma alteração de casca ou SW necessária. app/templates/base.html:17; app/templates/base_app.html:17; app/config/settings/saas.py:111; bin/deploy.sh:242-256; app/core/views.py:541-574; app/static/sw.js:53-65. Selo de hash literal do CSS [nao verificado].

## (7) Gerar TXT

- A prévia atual é HTML montado em `preview_exportacao`, com `ver_folha` e, para origem gestão, `editar_folha`, empresa visível e competência válida. O formulário só nasce se houver elegíveis. app/folha/views.py:413-448,554-575
- `exportacoes_vigentes()` limita hoje os 200 registros globais antes de qualquer recorte por empresa. Chamadores são a gaveta e o histórico antigo. Acrescentar empresa antes do limite, eleger pela função existente e carregar todas as tentativas das competências representadas. Ordenar competências por ano/mês decrescentes. app/folha/services/exportacoes.py:6-24; app/folha/views_gestao.py:390-393; app/folha/views.py:649-661
- `anotar_vigencia` desempata por `(gerado_em, pk)` e consulta o acervo completo. `so_vigentes` seleciona o mais recente. **Último invalidado sem substituto:** `competencia_entregue` ainda verifica `invalidada_em`. Mostrar a invalidação, preservando esse juiz. app/folha/models.py:294-334; app/folha/export.py:724-763
- Registro guarda empresa, competência, arquivo, conteúdo, linhas, hash, autor, data, reexportação, invalidação, motivo e substituto. app/folha/models.py:106-148
- Baixar cópia de substituído já existe por `folha:baixar_exportacao`, com `ver_folha` e conteúdo gravado. PDF por `folha:baixar_exportacao_pdf`, com login, `ver_folha` e conteúdo. Ambas aceitam o id de versão antiga. Nenhuma rota nova necessária. app/folha/urls.py:33-34; app/folha/views.py:664-680,956-976
- Reutilizar trecho de histórico em ambas as gavetas, com `<details>` para tentativas, Baixar somente quando houver conteúdo e legenda `sem cópia`. Preservar Histórico quando não aparecer Gerar TXT. app/templates/folha/_gestao_historico.html:8-27; app/folha/views_gestao.py:260-270
- Após attachment, o JS baixa o blob e mostra feedback. Nesse ramo, reler somente o fragmento de histórico por GET com empresa explícita e atualizar a mesma gaveta. Guardar contra resposta tardia em gaveta trocada. HX-Redirect continua navegando. Recusa HE continua substituindo o corpo pelos casos; anexar o histórico também nessa resposta, se necessário. app/templates/folha/gestao.html:144-198; app/folha/views.py:328-331,353-392
- Atualizar a docstring do serviço e a skill, cuja proibição de versões anteriores foi emendada. Nome canônico e registro permanecem com os seus escritores. app/folha/services/exportacoes.py:7-11; .claude/skills/dinheiro-e-exportacao/SKILL.md:46-51; app/folha/views.py:338-367

## (8) Rubricas

- Link novo no quadro Pessoal & Folha. Hub exige `ver_configuracoes`, Rubricas exige `editar_folha`. Usar `tem_acao` em ambos os contextos para link e Voltar, conservando fallback Folha condicionado a `ver_folha`. app/templates/core/config/hub.html:32-60; app/core/views_config.py:33-37; app/folha/views.py:35-42; app/templates/folha/rubricas_quadro.html:4
- Outras portas permanecem em folha/index.html:156, folha/exportar.html:6, sob app/templates/, e app/folha/portas_retencao.py:71.
- Sonda fornecida: 26 contas editam Folha, zero sem Configurações, zero sem ver Folha. Revalidação independente [nao verificado]. O teste anterior já cobre a conta que edita Rubricas sem ver Folha. app/folha/tests/test_gestao_atalhos.py:133-147

## (9) Testes e selos a ajustar [nao verificado]

- app/folha/tests/test_gestao_folha.py::test_os_motivos_somam_falta_resolver_e_o_clique_abre_o_numero (148) — trocar clique da pílula pelo bloco, conservar soma e ids.
- app/folha/tests/test_gestao_folha.py::test_um_tipo_sozinho_filtra_e_nao_acende_a_pilula_de_varios (164) — abertura do motivo legado.
- app/folha/tests/test_gestao_folha.py::test_so_aparece_o_motivo_que_tem_gente_e_a_acesa_nunca_some (169) — seis, incluindo zeros inertes.
- app/folha/tests/test_gestao_folha.py::test_motivo_e_responsavel_juntos_contam_a_mesma_lista (180) — provar bloco e soma sob Responsável.
- app/folha/tests/test_gestao_folha.py::test_o_aviso_de_retrato_velho_e_o_do_fechamento (216) — testar title e texto cinza.
- app/folha/tests/test_gestao_folha.py::test_os_txt_sao_os_mesmos_do_historico_de_hoje_e_a_versao_velha_fica_fora (327) — uma linha principal, versão velha nas tentativas.
- app/folha/tests/test_gestao_folha.py::test_R1_fechada_e_numeros (447) — seis blocos e projeção zero.
- app/folha/tests/test_gestao_folha.py::test_R2_motivo_abre_e_recolhe (472) — abertura única sem pílula.
- app/folha/tests/test_gestao_folha.py::test_R3_tipo_exato_e_busca (486) — legado normalizado e busca direta.
- app/folha/tests/test_gestao_folha.py::test_R5_periodo_e_saldo (530) — manter dias e recorte, adaptar legado.
- app/folha/tests/test_gestao_folha.py::test_R6_baldes_e_pilulas (542) — blocos ausentes em Entram/Rescisão, soma sob bloqueados.
- app/folha/tests/test_gestao_folha.py::test_R12_pdf_integral_e_auditado (756) — bloco delimita todos os seus registros, independentemente da página.
- app/folha/tests/test_gestao_folha.py::test_A2_R2_raiox_integral_e_atualizado_no_parcial (876) — ausência na Folha, porta disponível.
- app/folha/tests/test_gestao_folha.py::test_A2_R3_legenda_da_autoridade_na_barra_e_no_oob (905) — ausência inicial e OOB.
- app/folha/tests/test_gestao_folha.py::test_A2_R4_dias_contam_pessoas_e_acumulam_filtros (930) — ausência do quadro, preservar recorte.
- app/folha/tests/test_gestao_folha.py::test_A2_R5_saldo_direto_na_url_e_periodo (952) — legado e saída do filtro.
- app/folha/tests/test_gestao_situacao.py::test_R1_3_exclusivo_do_retrato (88) — exclusão nas colunas pelo conjunto.
- app/folha/tests/test_gestao_situacao.py::test_R1_4_pendentes_somente_aberto_sem_turno (94) — filtro Situacao.
- app/folha/tests/test_gestao_situacao.py::test_R1_5_aprovado_com_turno_nos_dois_contadores (100) — pertencimento aos dois filtros.
- app/folha/tests/test_gestao_situacao.py::test_R1_7_precedencia_sem_ancora (129) — preservar precedência.
- app/folha/tests/test_gestao_situacao.py::test_R1_8_todas_nao_pergunta_juiz (147) — Sem âncora indisponível.
- app/folha/tests/test_gestao_situacao.py::test_R1_9_zero_ausente_na_barra (155) — quadro ausente, opção no select.
- app/folha/tests/test_gestao_situacao.py::test_R1_14_particao (305) — provar pessoas/partição pelo serviço.
- app/folha/tests/test_gestao_situacao.py::test_R1_16_T1_abertura (321) — ausência de situação no modo motivos.
- app/folha/tests/test_gestao_situacao.py::test_R1_16_T8_trocar_empresa (367) — valor do select persiste, página/pessoa reiniciam.
- app/folha/tests/test_gestao_atalhos.py::test_3_1_raiox_diario (37) — porta permanece, link sai.
- app/folha/tests/test_gestao_atalhos.py::test_3_3_quem_cobrar_janela_da_empresa (48) — porta por Relatórios.
- app/folha/tests/test_gestao_atalhos.py::test_3_4_rubricas (58) — porta em Configurações.
- app/folha/tests/test_gestao_atalhos.py::test_mais_respeita_as_portas (83) — Mais ausente para todos os perfis.
- app/folha/tests/test_gestao_atalhos.py::test_3_6_menu_le_o_formulario_apos_troca_htmx (91) — provar nova empresa no endereço TXT.
- app/folha/tests/test_gestao_atalhos.py::test_voltar_rubricas_exige_ver_folha (133) — Configurações, fallback e permissões.
- app/folha/tests/test_gestao_volta1.py::test_V6_duas_sessoes (78) — situação atual pelo filtro.
- app/folha/tests/test_gestao_volta1.py::test_V7_rescisao_viva (100) — pertinência consultada por situação.
- app/folha/tests/test_gestao_volta1.py::test_W1_recarga_conserva_sem_escala (111) — preservar resultado após recarga.
- app/folha/tests/test_gestao_volta1.py::test_V8_botoes_da_foto (259) — somente PDF em motivos, mesmos filtros.
- app/folha/tests/test_smoke_gestao_folha.py::test_do_numero_a_pessoa_e_ao_historico (666) — clique no bloco e novo destino histórico.
- app/folha/tests/test_smoke_gestao_folha.py::test_R15_recolher_abrir_e_voltar_nas_duas_cascas (709) — seletores de bloco, aviso e PDF.
- app/folha/tests/test_smoke_gestao_folha.py::test_R8_gaveta_txt_download_e_recusas_nas_duas_cascas (1219) — incluir atualização do histórico após download.

Contratos a preservar na bateria: porta única de recorte e imports (`app/folha/tests/test_gestao_folha.py:370-387`, `test_retrato_pdf.py:331-346`, `test_retrato_folha_um_derivador.py:55-98`, sob app/folha/tests/). L9 (`app/core/tests/test_contract_btn_pdf.py:87-137`), filtro universal (`app/core/tests/test_contract_filtro_universal.py:290-350`), censo de portas (`app/core/tests/test_contract_portas.py:32`), MAPA.md (`app/docs/MAPA.md:218-239`), CLASSIFICAR (`app/core/tests/test_medida_turno_do_par.py:401-403,635-636`). Manter funções e rotas enumeradas. Outros selos específicos de enumeração [nao verificado].

## (10) Vermelho antes

- Hora local/mais antiga/dia/title — mutante usa foto mais nova ou mantém frase visível. app/folha/views_retrato.py:211-222
- Seis zeros e ordem — mutante descarta zeros ou troca motivo. app/folha/retrato_folha.py:1036-1098
- Soma sob cada filtro — mutante limpa Responsável ou saldo. app/folha/retrato_folha.py:901-959
- Legado e abertura única — mutante conserva `tipo` escondido ou abre dois blocos. app/folha/views_gestao.py:83-103
- Situação e retorno — mutante duplica campo, perde filtro ou inclui Sem âncora em Todas. app/folha/views_gestao.py:147-183
- PDF do bloco — mutante ignora bloco ou limita à página. app/folha/views_gestao.py:302,357
- Histórico — mutante limita globalmente, troca vencedor no empate, perde tentativa, oferece cópia inexistente ou confunde inválido com substituído. app/folha/services/exportacoes.py:12-24; app/folha/models.py:305-334
- Rubricas — mutante libera link a leitor ou oferece configuração sem permissão. app/core/views_config.py:33-37; app/folha/views.py:35-42
- Navegador, 1920 e 1366 nas duas cascas: largura igual, quebra sem corte, lista inteira abaixo, foco, PDF atualizado e tamanho 30 × 128, três formas brancas/vermelhas inclusive submit/primary, gaveta que atualiza após download real. app/templates/folha/gestao.html:101-198; app/folha/tests/test_smoke_gestao_folha.py:1219-1228

## (11) Tamanho

Estimativa de linhas entradas, ainda sem diff [nao verificado]: (1) 6/15, (2) 4/30, (3) 45/70, (4) 23/30, (5) 15/30, (6) 12/25, (7) 91/105, (8) 12/25. Total **208 produto / 330 teste**. Usar os testes e gavetas existentes. Se estourar, cortar duplicação de markup, consulta repetida e novos helpers. Preservar todas as regras do corte. [nao verificado]

## (12) Entre merge e recarga

- Template novo recebe `quadros` velhos com Motivo/Situação/Dias e dados ainda esparsos. Usar guarda explícita do novo contexto, mantendo fallback antigo onde necessário. app/folha/views_gestao.py:347-359
- Campo Situação e PDF movido precisam de guardas para contextos ausentes e para OOB de versões diferentes. Histórico novo deve tolerar `regs` sem tentativas. Nenhuma `{% url %}` nova dependente de recarga. app/templates/folha/_gestao_parcial.html:1-12; app/templates/folha/ge

[truncado em 20000 de 22322 caracteres]

## 29/12 19:42 · sessao 54a58c3dcbf7 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura o pouso nao | proximo: aceitar a redução e seguir os portões | onde: CLAUDE.md:166-174,250-253,277-281 [nao verificado]

**1. MESMA CLASSE? Sim.**

- x_2: “conservam nomes digitados isoladamente”. x_1: “o recibo pode conservar a matrícula pessoal”. Ambos discutem valores legíveis na máscara. `bin/sombra_regras_pessoais.py:21-48`
- A perda de formato do TXT já estava na fila de x_2 e reaparece em x_1. `bin/sombra_regras_pessoais.py:55-65`

**2. BLOQUEIO 1.**

- Sim. O código permanece cru no cadastro e nas tabelas de participantes mensal e rescisório, quando preenchidas. `app/colaboradores/models.py:312-315; app/folha/models.py:253,278; bin/sombra_mascara.py:60-77`
- O conteúdo do TXT mensal recebe a máscara antiga. `bin/sombra_regras_pessoais.py:31-35,129`
- O inventário não classifica `codigo_dominio` como campo pessoal. A regra conserva números curtos. O recibo repete um identificador já disponível na sombra. `bin/sombra_regras_pessoais.py:10-12,21,48,192-195`
- O corte fala de texto, inclusive palavras isoladas e siglas. D-3 ressalva expressamente números curtos, embora armazenados como strings. O código segue essa decisão. `bin/sombra_regras_pessoais.py:48`

**3. BLOQUEIO 2.**

- A sonda fornecida encontrou zero ocorrências no cadastro e no recibo. O código de integração da empresa ficou sem medição [nao verificado].
- A porta de criação e edição da integração aceita esses caracteres. A validação do TXT usa `isdigit()`. `app/folha/views.py:611-618,629-633; app/folha/export.py:331-333`
- Se entrassem, haveria perda do formato da linha na sombra, com o conteúdo convertido em código. `bin/sombra_regras_pessoais.py:59-64`

**4. SEGURA O POUSO? Nenhum dos dois achados justifica bloqueio confirmado.** [nao verificado]

- Dinheiro errado e competência exportada: não. A escrita ocorre na sombra. `bin/sombra_mascara_pessoal.py:11-16,41-64`
- Corrupção ou mistura silenciosa: não demonstrada. A linha rejeitada recebe marcador visível. `bin/sombra_regras_pessoais.py:63`
- Sem volta: não. O dump permite reconstruir a cópia. `bin/sombra.sh:327-361`
- Regressão da volta: não demonstrada. A máscara nova preserva as linhas ASCII e mascara integralmente os textos livres. `bin/sombra_regras_pessoais.py:38-65`
- Bug reproduzido pela porta real: [nao verificado]. A possibilidade de entrada está demonstrada no código.
- Entrega obrigatória: o caso central está atendido no código. A redução deve registrar expressamente as duas exceções. `CLAUDE.md:172-174; bin/sombra_regras_pessoais.py:38-65`

**5. IMPACTO.** Sonda fornecida, linhas do arquivo [nao verificado].

- Cadastro: 1.030 pessoas, 888 com código, 885 com código curto, zero com algarismos fora de ASCII.
- Bloqueio 1: zero pessoas e zero linhas de recibo.
- Bloqueio 2: zero pessoas e zero linhas nos universos medidos.
- Impacto na folha: zero minutos, nenhuma competência. Tempo de execução do instrumento [nao verificado].

**6. DECISÃO — (a).** O commit já representa a redução praticável. Registrar os dois pontos como saldo na lista de **ESCOPO-POR-BASE**, fatia da máscara pessoal. Numeração da fatia [nao verificado]. A alternativa (b) encerraria a fatia com aviso interno, deixando a permissividade anterior. `CLAUDE.md:172-174,270-281; app/docs/BACKLOG.md:2956`

`DECIDIDO PELA LEI ENTRADA-DE-OBRA (5): reduzir ao que cabe no teto | contestavel`. Aplica-se também “Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso”. `CLAUDE.md:250-253,277-281`. Contagem independente do diff [nao verificado], pois a cópia não contém metadados Git.

**7. PRIMEIRA CÓPIA NOVA.** Refazer pelo dump completo → máscara inicial → máscara pessoal → selo pessoal → conferir o caso de origem e as exceções registradas → ensaio e carimbo. `bin/sombra.sh:327-431,530-536; CLAUDE.md:46-49`

## 29/12 19:42 · sessao 73bc719187c2 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 18 | proximo: conferir as duas emendas faltantes e abrir os itens liberados | onde: CLAUDE.md:269

## DIVERGENCIA

1. **ENTRADA-DE-OBRA.** O aval declara “0 colabs, 0 min” e abre obra nova. A regra exige: “Abaixo de 10 colabs e sem dinheiro errado ja exportado [...] nao obra”. Menor correção: dispensar expressamente o item (2) por ser pedido de produto, como no precedente da Gestão de Campo. (x_1_aval.txt:3, CLAUDE.md:269, app/docs/CORTES.md:1450).
2. **Item (1).** “Com o dia na frente quando a foto nao for de hoje” contraria o FOLHA-FOTO-COM-DIA-2712-1005, que exige dia, mês, hora e ano quando diferente, além de manter o aviso vermelho. Esse corte ficou fora da EMENDA. Menor correção: acrescentá-lo à EMENDA, exclusivamente quanto à apresentação da data e do aviso na Folha. (app/docs/CORTES.md:2774).

## OBSERVACAO

**Entrada de obra**

1. (a) e (c) — É mudança de apresentação e navegação. Cadastro, decisão administrativa ou lista ao DP não entregam a experiência pedida. Os leitores e as portas principais já existem. (app/folha/views_gestao.py:295).
2. (b) O escopo preserva o cálculo. Os seis números fornecidos somam exatamente 336. O impacto financeiro efetivo permanece [nao verificado]. (x_1_aval.txt:3–4).
3. (d) A fatia 1 utiliza autoridades existentes. A fatia 2 depende da Resolver. Contas e setores preserva a resposta de `tem_acao` até a virada, permitindo consumir essa função. (app/docs/CORTES.md:2921, app/chamados/views_resolver.py:392).
4. (e) Tetos escritos. Fatia 1: 220/350 linhas. Fatia 2: 200/300. Uma volta cada. (x_1_aval.txt:20).

**Conferência dos itens**

5. (1) Fora da divergência apontada, levar o aviso inteiro ao title preserva a autoridade do frescor e atende à L7. (app/folha/retrato_folha.py:1677, app/docs/LEIS-UI.md:77).
6. (2) Retirar os atalhos está expressamente autorizado. Preservar rotas, leitores e endereço com filtro Dias. (app/folha/views_gestao.py:272, app/folha/views_retrato.py:239).
7. (3) A abertura já é estado de apresentação separado do recorte. Os zeros podem aparecer como informação sem botão, conforme L4. Usar `recortar` e `quadros_da_gestao`. (app/folha/views_gestao.py:69, app/folha/retrato_folha.py:1079, app/docs/LEIS-UI.md:39).
8. (4) O campo Situação cabe no filtro existente, preservando as situações e os recortes atuais. (app/folha/services/gestao_fechamento.py:19, app/docs/LEIS-UI.md:68).
9. (5) O PDF deve receber o recorte efetivo do bloco pela mesma autoridade. A rota já lê `_recorte_da_barra`. (app/folha/views_retrato.py:376).
10. (6) A cor e o peso estão expressamente emendados. Conferidos 26 arquivos que incluem o partial. Atualizar também o texto da L9 e o comentário do componente. (app/docs/LEIS-UI.md:95, app/templates/core/_btn_pdf.html:18, app/static/css/hasner-ponto.css:368).
11. (7) A exibição das versões anteriores está expressamente liberada. Histórico, download e PDF já exigem `ver_folha`. Gerar exige `editar_folha`. Manter ambas as travas. (app/folha/views.py:654,667,963, app/folha/views_gestao.py:263).
12. (7) Atenção ao limite de 200, à competência sem versão válida e às tentativas fora do limite. `e_vigente` e `invalidada_em` são informações distintas. Preservar o juiz e o nome canônico. (app/folha/services/exportacoes.py:13, app/folha/models.py:160,294, app/folha/export.py:590).
13. (8) Configurações exige `ver_configuracoes`, hoje equivalente a `gerir_usuarios`. Rubricas exige `editar_folha`. O Voltar e o botão devem consultar os direitos correspondentes. (app/core/views_config.py:35, app/colaboradores/mixins.py:333, app/folha/views.py:38).
14. (9) Reutilizar a gaveta é compatível com a lei. Preservar também a trava `ver_cadastro` do calendário e a janela da competência pela L-090. (app/chamados/views_resolver.py:435, app/colaboradores/views.py:36, app/docs/LEIS.md:125).
15. (10) Medição pela leitura real de casos da pessoa, no período correto, sem gravação. (app/chamados/views_resolver.py:406, CLAUDE.md:29).

**Plano da sessão e Proibido**

16. Plano 1 e 2 — Fechar o dossiê e o censo antes do construtor, incluindo cruzamento de arquivos com obras vivas. Tetos e mudança da skill pelo Codex estão corretos. (.claude/skills/fila-e-dossie/SKILL.md:33, CLAUDE.md:348).
17. Plano 3 — Rito correto. Exigir também selos de host na volta intermediária, pois toca `.claude/`, linha LEI-AKITA no commit, fotos especificadas e aviso de subida. (CLAUDE.md:62,151, x_1_aval.txt:23). [nao verificado]
18. Plano 4 a 8 — Ordem, medidas e registros compatíveis com o aval. Os pontos de contato com o Proibido são o contador de motivo, a eleição do TXT vigente, as travas de acesso, a gaveta e o espelho. Todos devem reutilizar suas fontes existentes. (x_1_aval.txt:19–22, CLAUDE.md:14).

## NAO VERIFICADO

- [nao verificado] Contas reais com `editar_folha` e sem `ver_configuracoes`.
- [nao verificado] Quantidades por empresa em produção, impacto efetivo, acervo de tentativas e quantidade de casos zero da fatia 2.
- [nao verificado] Registro local do aval atual, do corte UM-CAMINHO-V2 e estado dos comboios. Os anexos foram considerados.

## O QUE SEGURA O POUSO DA FATIA 1 [nao verificado]

- (1) Emenda da data e do aviso, title completo e ausência de retrato corretamente indicada. (app/docs/CORTES.md:2774).
- (2) Elementos retirados e portas antigas preservadas. (x_1_aval.txt:7).
- (3) Seis blocos, soma correta por empresa, abertura única, filtros, paginação e endereço antigo. (x_1_aval.txt:8).
- (4) Situação somente em colunas, pela leitura existente. (x_1_aval.txt:9).
- (5) PDF acompanha todo recorte efetivo e desaparece em colunas. (x_1_aval.txt:10).
- (6) Três formas do botão corretas nos 26 consumidores, incluindo submit e classe principal. (x_1_aval.txt:11).
- (7) Histórico atualizado após gerar, tentativas acessíveis, cópias fiéis, vigência e permissões preservadas. (x_1_aval.txt:12).
- (8) Rubricas e Voltar respeitam as duas permissões; medida das contas entregue. (x_1_aval.txt:13).
- **Geral:** teto, RED, defeitos plantados, verificador, caso de origem a 1920 e 1366 nas duas cascas, três fotos, inteira certificada, bateria e APROVA-DIFF da árvore que sobe. (x_1_aval.txt:20–23, CLAUDE.md:175,352).

## 29/12 19:38 · sessao 865366f8c1d6 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: devolver os achados ao responsável pelo corte | onde: bin/sombra_regras_pessoais.py:48,59

**1. Os bloqueios anteriores**

- Os logins e o motivo de correção passaram a ser mascarados integralmente. `bin/sombra_regras_pessoais.py:38-39,184-188`
- Em cada uma das três colunas textuais, `palavraficticia`, `QZX`, `123`, `ação` e `linha\noutra` viram códigos. Vazio e nulo permanecem. `bin/sombra_regras_pessoais.py:38-39`
- No recibo, esses mesmos textos viram códigos sob a chave `motivo`. Número curto fora dessa chave permanece. Vazio e nulo permanecem. `bin/sombra_regras_pessoais.py:41-52`
- **Bloqueio 1.** O recibo pode conservar a matrícula pessoal quando ela contém até seis dígitos. O escritor guarda esse identificador como texto em `foto.codigo_dominio`. A exceção destinada a números acaba preservando também identificadores pessoais. `app/folha/services/rescisao_veredito.py:79,93,125; bin/sombra_regras_pessoais.py:21,48`
- **Fila 1.** Uma chave JSON contendo nome continuaria legível e o selo aceitaria. D-3 manda preservar chaves. Ocorrência real desse caso [nao verificado]. `bin/sombra_regras_pessoais.py:43; bin/sombra_selo_pessoal.py:53`

**2. Chave única**

- Código de 34 caracteres, dentro dos limites de 450 e 150. SHA256 truncado em 128 bits reduz a possibilidade de colisão. A segunda aplicação conserva o código. `app/colaboradores/models.py:768-769; bin/sombra_regras_pessoais.py:24,38-39`
- **Fila 2.** A unicidade prática atende D-2. Existe colisão determinística caso uma reserva original já seja exatamente o código produzido para outra reserva. Existência desse par [nao verificado]. `bin/sombra_regras_pessoais.py:39`

**3. TXT da rescisão**

- A montagem normal produz registros 10 de 43 caracteres e registros 11 de 11 caracteres. A máscara conserva posições, valores e quebras de linha nesses formatos ASCII. `app/folha/export.py:38-49,269-275; bin/sombra_regras_pessoais.py:55-65`
- **Bloqueio 2.** O escritor aceita código de integração com dígitos Unicode. Por exemplo, `１` passa pelo preenchimento e pela validação com `isdigit()`, mas escapa de `[0-9]` na máscara. A linha inteira vira código de 34 caracteres, perdendo o formato. Ocorrência em produção [nao verificado]. `app/folha/views.py:611-618; app/folha/export.py:37-49,331-333; bin/sombra_regras_pessoais.py:59-63`
- **Fila 3.** Uma matrícula original começando por `99` permanece crua e passa no selo. É consequência expressa de D-4. A mesma matrícula gera o mesmo código entre arquivos, mas uma pessoa que trocar de matrícula poderá receber outro código. `bin/sombra_regras_pessoais.py:60-61; bin/sombra_selo_pessoal.py:53`

**4. Selo e primeira cópia**

- O selo recusa valores que ainda seriam alterados nas três colunas textuais, no recibo e no TXT. As exceções apontadas acima também passam pelo selo. `bin/sombra_selo_pessoal.py:49-55,95-98`
- O resultado no banco de ontem está [nao verificado]. Códigos curtos antigos serão recusados pelo selo novo. `bin/sombra_regras_pessoais.py:24,39`
- A sessão precisa refazer a cópia completa antes do ensaio. Remascarar o TXT antigo não recupera as linhas perdidas. O refazer executa máscara e selo em sequência. `bin/sombra.sh:391-402; app/folha/views_rescisao.py:165-168`

**5. Outros leitores**

- O acervo abre para os arquivos de formato preservado. A tradução recebe diretamente a pessoa, independentemente da matrícula mascarada. `app/folha/views_rescisao.py:165-168; app/folha/pdf_export.py:145-147`
- **Fila 4.** Comparação e repetição da emissão podem deixar de reconhecer o recibo anterior. A tela mostra códigos nos motivos, e a consulta de nomes reservados procura o valor original. `app/folha/services/rescisao_emissao.py:27-31,91; app/folha/services/rescisao_veredito.py:153-155; app/colaboradores/services/contas_setores.py:60,161-162; app/templates/folha/_rescisao_previa.html:20`
- O comparador mensal monta novas linhas. Os juízes de correção e transferência consultam outras colunas. Impacto efetivo no ensaio [nao verificado]. `app/folha/management/commands/simular_folha.py:134-155; app/folha/services/rescisao.py:52-63; app/colaboradores/services/estrutura.py:55-58`

**6. Inventário e teto**

- Pelo diff fornecido, as mesmas cinco colunas foram redistribuídas entre três regras novas. Nenhuma alteração de cobertura adicional identificada. O TXT mensal conserva sua regra. `bin/sombra_regras_pessoais.py:129,184-189`
- Contagem do x_1: 39 linhas acrescentadas nos três instrumentos, mais uma no inventário, e 60 no teste. Dentro do teto geral. `git diff --numstat` independente [nao verificado]. [nao verificado]

**7. Prova dos defeitos**

- R1 acusa regra permissiva. R2 acusa recibo permissivo e motivo numérico cru. R3 acusa TXT destruído e matrícula intacta. R4 acusa hash curto e falta de idempotência. `bin/tests/test_sombra_texto_todo.sh:18-57`
- Os sete resultados de mutação fornecidos são coerentes com essas verificações. `x_4_prova.txt:1-9`
- Faltam casos de matrícula original `99`, dígitos Unicode, identificador numérico no recibo e execução do selo propriamente dito. Os testes atuais não detectam os dois bloqueios desta leitura. `bin/tests/test_sombra_texto_todo.sh:18-57`

## 29/12 19:36 · sessao 0b7cacd33d42 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registrar conferencia e abrir construtor | onde: CLAUDE.md:31 [nao verificado]

**DIVERGENCIA**

Nenhuma identificada. A volta adicional está expressamente autorizada em x_1_aval.txt:1, emendando app/docs/CORTES.md:3699.

**OBSERVACAO**

1. **Construção:** compatível com o aval. A cópia disponível já mostra as duas etapas comuns travando somente a pessoa. app/chamados/reconciliador.py:1703-1718.
2. **Rito:** correto. Os mutantes pertencem à única cadeia candidata à leitura final. Preservar o RED pelo motivo certo e o censo obrigatório de concorrência. CLAUDE.md:150-153,177-178 e app/docs/CORTES.md:955.
3. **Medida:** os limites de empate são definição técnica permitida. Devem ser fixados antes da execução. .claude/skills/paradas-e-avais/SKILL.md:40-41.
4. **Pouso:** compatível. A junção deve anteceder a certificação da árvore que sobe. A bateria pertence à árvore do comboio. app/docs/CORTES.md:3158.
5. **Fracasso:** encerrar sem pouso nem segunda volta, apresentando os números. CLAUDE.md:31 e x_1_aval.txt:1. [nao verificado]
6. **Fila:** manter as demais obras andando e respeitar o limite de espera de 30 minutos do comboio. CLAUDE.md:191 e .claude/skills/raias-e-pouso/SKILL.md:41-45.
7. **Limites:** compatíveis com as zonas protegidas e com a chave desligada. O consumidor roda a cada minuto. CLAUDE.md:122-125,193-196, app/docs/CORTES.md:3703 e app/config/crons.py:451.

**ALCANCE DO AVAL**

O plano respeita a autorização de uma volta, os tetos, a mesma medida e a condição de pouso. As duas etapas comuns são o alvo autorizado. x_1_aval.txt:1. [nao verificado]

**NAO VERIFICADO**

- Base 2a8a74a69, teste de concorrência citado, roteiro mede_iso4 e ordem atual dos comboios. A cópia disponível apresenta código anterior ao brief. app/chamados/reconciliador.py:1703-1718.
- Ordem Empresa → pessoa → pedido na base candidata e resultados anteriores das provas [nao verificado].

**O QUE SEGURA O POUSO** [nao verificado]

- Excesso de teto, alteração fora do escopo ou chave ligada. x_1_aval.txt:1 e app/docs/CORTES.md:3703.
- RED, mutantes, volta intermediária ou verificação com bloqueio. CLAUDE.md:22-23,150-153,166-178.
- Qualquer falha de batida, impasse ou limite de empate ultrapassado. x_1_aval.txt:1 e x_2_parada.md:3.
- Dinheiro errado, gravado de competência entregue alterado ou batida perdida. app/docs/CORTES.md:3699.
- Suite inteira sem certificação da árvore que pousa, leitura final reprovada ou B3 ainda armado. .claude/skills/suite-e-pistas/SKILL.md:46 e .claude/skills/paradas-e-avais/SKILL.md:20-31.
- Selos obrigatórios vermelhos ou merge sem deploy no mesmo ato. .claude/skills/suite-e-pistas/SKILL.md:23 e app/docs/LEIS.md:135.

## 29/12 19:35 · sessao 05e03f826a9f · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: achado | proximo: completar o anexo de processos e obter os pares de bloqueio | onde: x_4_processos.txt.txt:623

**1. A amostra vale?**

- A coleta terminou com rc=0, 1.199 de 1.200 leituras previstas (99,92%). Início às 18:50, fim às 19:10:03. (x_2_r.rc.txt:1)
- O anexo 3 tem 1.199 registros. Falta o segundo 18:55:17. (x_3_portas.txt.txt:317-318)
- O anexo 4 fornecido tem 622 linhas completas e uma cortada. Faltam 577 segundos no texto recebido. (x_4_processos.txt.txt:136-137,622-623)
- A coleta vale como amostra parcial para esta análise.

**2. Quantos segundos tiveram espera?**

- 41 segundos com o estado `espera`, somando 55 registros individuais de espera no trecho completo. (x_4_processos.txt.txt:1-622)
- Maior sequência observável: seis leituras consecutivas da `vigia_de_hora`. Duração total da espera [nao verificado]. (x_4_processos.txt.txt:617-622)

**3. Quem esperava, do maior para o menor?**

| Rotina ou atendimento | Registros de espera | Evidência |
|---|---:|---|
| vigia_de_hora | 29 | Anexo 4:8-58,610-622 |
| atende | 25 | Anexo 4:12-49,312-320,492-494,612-622 |
| processar_alertas_turno | 1 | Anexo 4:58 |

- Quem segurava cada processo e qual tela estava sendo atendida [nao verificado]. Os anexos 3 e 4 apresentam identificação e estado dos processos, sem os pares de bloqueio.

**4. Minutos terminados em 0 ou 5**

- 39 segundos com espera em 143 leituras completas (27,3%).
- Outros minutos: dois segundos com espera em 479 leituras completas (0,4%).
- Ambos os números são parciais. (x_4_processos.txt.txt:1-622)

**5. O que fica provado?**

- O empilhamento existe. Às 19:00:03 estavam presentes 19 processos de 15 rotinas. (x_3_portas.txt.txt:603)
- As esperas observadas concentram-se nos minutos de largada conjunta, reforçando o motivo para espalhar as rotinas. (x_4_processos.txt.txt:1-622)
- A causa específica dos bloqueios e o ganho efetivo para quem bate ponto permanecem [nao verificado].
- A comprovação do benefício continua sendo a conferência após 24 horas prevista no aval. (x_1_aval.txt:8)

## 29/12 18:38 · sessao 019c58436371 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit af7cbf9e257c27b41e032760ad8b818a6fe7fe94 | proximo: bateria de selos e leitura final opus com APROVA-DIFF | onde: app/templates/chamados/partials/_js_resolver.html:617

## 1. O bloqueio 1 fechou?

**Sim.** A conclusão incerta impede novas antecipações e o consumo de qualquer guarda até recarregar a página. `app/templates/chamados/partials/_js_resolver.html:320,387,617`

- Incerto em B, voltando para A. B será aberta por GET normal.
- Incerto em A, avançando para B. A guarda de B fica inutilizável.
- Coletivo incerto. O impedimento aberto no início permanece após a conclusão.
- Outra gravação em curso. Sua conclusão certa não elimina o impedimento do incerto.

Os quatro caminhos estão cobertos pela mesma condição. `app/templates/chamados/partials/_js_resolver.html:387-397,607-629`

Trocar filtro ou atualizar a lista descarta a guarda e conserva o impedimento. `app/templates/chamados/partials/_js_resolver.html:134,180,230`

## 2. Comportamento sem incerto

Preservado. O contador sobe uma vez por coletivo e desce uma vez na conclusão certa. Cada conclusão está ligada à respectiva gravação, inclusive na troca via XHR. Não encontrei caminho que produza saldo negativo ou preso. `app/templates/chamados/partials/_js_resolver.html:604-621,674-689,856-861`

A espera pela lista continua dependendo de `gravando`, com os mesmos disparos e conferências de revisão. `app/templates/chamados/partials/_js_resolver.html:148-171,618-634`

## 3. Depois do incerto

Avançar, abrir pela lista e gravar continuam disponíveis pelas portas habituais. O avanço usa GET normal. `app/templates/chamados/partials/_js_resolver.html:353-397,663-689,756-762`

## 4. Testes [nao verificado]

Sim. A retenção espera a resposta do servidor antes de simular a perda. Os testes conferem estados no banco, quantidade de POSTs e, no individual, notas gravadas. `app/core/tests/test_smoke_resolver_lista.py:28-38`, `app/chamados/tests/test_resolver_decide.py:73-74`, `app/core/tests/test_smoke_resolver_proxima_guardada.py:35-40,99,126`

As conferências anteriores foram preservadas, ajustando a contagem para admitir o GET antecipado. `app/core/tests/test_smoke_resolver.py:380-393`, `app/core/tests/test_smoke_resolver_lista.py:347-365`, `app/core/tests/test_smoke_resolver_portas.py:1019-1043`

Correspondência dos defeitos informados em x_4:

- c1, c6, c10 — aproveitamento, retirada local e calendário. `app/core/tests/test_smoke_resolver_proxima_guardada.py:60-73`
- c2, c3, c9, c11 — marca, pedido antigo, fechamento e filtro. `app/core/tests/test_smoke_resolver_proxima_guardada.py:143-172`
- c7, c8 — prazo e limite de buscas. `app/core/tests/test_smoke_resolver_proxima_guardada.py:151-171`
- c4, c5, p1, p2 — gravações individuais e coletivas, certas e incertas. `app/core/tests/test_smoke_resolver_proxima_guardada.py:75-126`
- p3 — fecha a antiga fila 2. O modo `invalidacao` conserva a guarda anterior durante a gravação e exige um GET novo antes de liberar a releitura retida. `app/core/tests/test_smoke_resolver_proxima_guardada.py:82-98`

X_4 informa todos os mutantes detectados pelo motivo esperado. Alterações literais dos mutantes e mensagens das falhas [nao verificado].

## 5. Sobras e teto

Sem sobras identificadas. `app/templates/chamados/partials/_js_resolver.html:22,318-346,387,608-617`

Pelo patch x_5, produto **70/70** (60 adições e 10 exclusões) e testes **180/180** (178 adições e 2 exclusões). O `git diff --numstat` falhou por ausência dos metadados Git. Conferência independente do teto e do HEAD [nao verificado]. [nao verificado]

- **Fila 1:** relógio atrasado, já registrado. `app/templates/chamados/partials/_js_resolver.html:316`
- **Fila 2:** restante da antiga fila 3. Falta prova dedicada de consumo com diferença não nula e de antecipação sob incerto anterior ao commit. `app/core/tests/test_smoke_resolver_proxima_guardada.py:53-126`
- **Fila 3:** o vizinho vermelho informado em x_4 precisa de esclarecimento. Causa e vínculo com esta peça [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:2017`

A única falha da suíte informada em x_9 foi atribuída à documentação. Conforme o dado fornecido, fica fora dos bloqueios desta peça. `app/core/tests/test_crons_na_documentacao.py:87`

_8507 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
