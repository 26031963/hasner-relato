# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 23:57** · publicado em **01/01/2027 23:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 23:57 · sessao a98f0ceb6502 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar os briefs e seguir a vez aprovada | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por item**

- (1) Sem divergência. O corte Ronald autoriza expressamente a mudança de ordem. CLAUDE.md:214, app/docs/CORTES.md:3150.
- (2) Sem divergência. A cobertura conserva sua vez original. app/docs/CORTES.md:3165, app/docs/BACKLOG.md:3088.

**b) Dependência da cobertura**

- Validar: sim. `Batida.posto_efetivo` já existe e recebe o posto da substituição. app/ponto/models.py:94, app/api/views.py:589, app/ponto/services/triagem_batida.py:702.
- Uniformes: nenhuma dependência encontrada da cobertura futura. O pedido já guarda seu posto e usa o vínculo do dia. As portas de pedir e entregar existem. app/colaboradores/models.py:1187, app/colaboradores/services/uniformes.py:71,75,185.
- O recorte dos postos do supervisor também existe. app/colaboradores/services/estrutura.py:454.

**c) e d)** Sem outra divergência encontrada. A leitura da emenda está correta. As exceções de escrita e acesso às fotos estão expressas no anexo x_2, frente às regras anteriores de app/docs/CORTES.md:3620,3868,4369,4374.

**Observações**

1. A linha da exceção é especificamente GESTAO-DE-CAMPO-CELULAR-F1, em app/docs/BACKLOG.md:3088. Seu registro atualizado, o AVISO RESPONDIDA e a conferência anterior estão [nao verificado]. Os anexos x_1 e x_2 foram conferidos pelo texto fornecido.
2. Preservar a precedência da peça 1. A cópia ainda julga pelo posto da ficha. app/ponto/services/geofence.py:433, app/ponto/signals.py:343. Seu pouso posterior está [nao verificado].
3. Preservar também a prova no aplicativo, a medição de desempenho e todos os critérios de Pronto do anexo x_2:23–27.
4. A liberação do B3 pelo Ronald é compatível com a regra viva, que também prevê liberação por aprovação independente em caso de ACHADO. .claude/skills/paradas-e-avais/SKILL.md:20–32.

## 01/01 23:54 · sessao b4669bc6cf53 · ENTRADA-LOTE72-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255

**Referências:** B = app/docs/BACKLOG.md, C = app/docs/CORTES.md, L = app/docs/LEIS.md. A numeração do anexo está uma linha adiante da cópia. O arquivo `x_1_linhas.md` e os metadados Git estavam indisponíveis. Hash da cópia [nao verificado].

**Regra de entrada:** abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Todas as entradas fechadas têm zero voltas novas. Motor, escala, vínculo e competência entregue exigem `!` (CLAUDE.md:193-196,255-283).

**Medidas e sondas:** o anexo não identifica dia, hora e pessoa de cada ocorrência [nao verificado]. Os exemplos X→Y abaixo são condicionais, em 01/01 às 09h. Sondas propostas, nenhuma executada.

- **Q1:** `DecisaoPergunta.objects.filter(ato='recusa',ato_texto__in=['07:00','00:00'],pergunta__tipo_resposta='hora')`. Contar `pergunta__colaborador_id, pergunta__data_evento`. Origem e toque [nao verificado] (app/chamados/models.py:3039-3076,4886-4891).
- **Q2:** `FuroDiario.objects.filter(colaborador__posto__isnull=True)` pelos campos `colaborador_id,data`. `PostoSupervisor.objects.all()` por `supervisor_id,criado_em__date`. Medem universo e vínculos, respectivamente (app/escala/models.py:2179-2190, app/colaboradores/models.py:648-666).
- **Q3:** `LogAuditoria.objects.filter(modelo=M,acao=A)` por `usuario_id,criado_em__date`. Para F1, `_trilhas()[0].filter(da_correcao=True,modelo='PerguntaDisputa')`, cruzar `objeto_id` com `PerguntaDisputa.pk`. Para F2, perfil, filtrar `modelo='User',acao='alterar_perfil_adm'`, contar `valor_depois__colaborador_id,criado_em__date` (app/core/models.py:349-373, app/core/atos_de_gestao.py:582-591).
- **Q4:** `TokenAcessoWeb.objects.filter(plataforma__gt='',usuario__colaborador__isnull=False)` por `usuario__colaborador__pk,criado_em__date`. Mede pessoas-dia com sessão. Exposição à tela [nao verificado] (app/core/models.py:393-420).
- **Q5:** `Ausencia.objects.filter(tipo='ferias',agendamento_ferias__isnull=False)` por `colaborador_id,data,registrado_por_id,agendamento_ferias__agendado_por_id`. Para ausências em geral, aplicar `dias_do_registro_que_contam` ao intervalo mensal. A igualdade de autores não prova remarcação errada (app/ponto/models.py:774-854, app/relatorios/views.py:205-223).
- **Q6:** para cada colaborador, `consulta_do_app(c)['pendentes']`, contar `colaborador_id,data_evento`. Para mensagens, `FollowupChamado.objects.filter(**filtros_mensagem_nao_lida(),chamado__in=chamados_do_colab(c))`, contar `chamado__colaborador_id,criado_em__date` (app/chamados/models.py:1892-1910, app/chamados/services/pergunta_no_app.py:76,134-171).
- **Q7:** pares de `EnvioHolerite` da mesma empresa e competência com `a.iniciado_em<b.concluido_em` e `b.iniciado_em<a.concluido_em`. Interseção de `alvo`, cruzar com `Holerite.pk` e `colaborador_id`. Mede risco de envio simultâneo (app/holerite/models.py:104-108,243-263).
- **Q8:** `HistoricoVinculo.objects.filter(motivo='vinculo')` por `colaborador_id,data`. `CelulaDia.objects.filter(Q(regenerada_em__isnull=False)|Q(editada_em__isnull=False))` por `colaborador_id,data` (app/colaboradores/models.py:550-585, app/escala/models.py:1978-2029).
- **Q9:** `CasoResolverLavrado.objects.filter(competencia_ano=ano,competencia_mes=mes)` por `colaborador_id,dia`. Para HE, acrescentar `tipo='he'`. `AvisoResolver.objects.filter(aviso_estado__in=['pendente','falha'])` por `colaborador_id,dia` (app/chamados/models.py:5652-5680,5776-5789).
- Aplicar às sondas datadas os intervalos `[01/12,01/01)` e `[01/01,01/02)`. Sobre os pares distintos `(pessoa,dia)`, contar pessoas distintas e pares pessoa-dia. Onde falta histórico, a ocorrência passada permanece [nao verificado].

| Anexo → B / item | Código hoje, impacto e sonda | Cruzamento / teto | Saída | Motivo | Onde |
|---|---|---|---|---|---|
| 3047→3046 Ausências | Três portas ainda separadas. [nao medido], Q5 | Aparência, templates de ausência | ESPERA PALAVRA | Aguarda desenho e autorização | app/relatorios/urls.py:13-17, C:4180,4590 |
| 3049→3048 Toque | API pode aceitar 07:00 sem toque → próxima versão exige toque. 85 recusas, 34 pessoas, 29 com sinal app em 30/12. Q1 | Livro/ESMERIL-V2, api/views.py. Versão próxima | FATIA DE APP | Aval já dado, preserva versões atuais | app/api/views.py:2584-2634, app/chamados/views.py:1476-1488, C:4180 |
| 3064→3063 (1) Regex | Regex própria permanece. Parser comum disponível. [nao medido], instrumento | ESMERIL-DA-FABRICA | ESPERA PALAVRA | Selo precisa reabrir | bin/tests/test_censo_antes_da_vaga.sh:286-290, bin/rc_sem_colher.py:190-203 |
| 3064→3063 (2) Prova | SHA indisponível ou recibo inválido → roda tudo. [nao medido] | Mesma dona | ESPERA PALAVRA | Falha segura | bin/tests/test_censo_antes_da_vaga.sh:282-346 |
| 3064→3063 (3) RED | Byte e Git têm testes isolados. Cadeia completa faltante. [nao medido] | Mesma dona | ESPERA PALAVRA | Teste complementar reservado | bin/tests/test_censo_antes_da_vaga.sh:730-752,885-905 |
| 3064→3063 (4) Host | Quatro recusas presentes. Negativos faltantes. [nao medido] | Mesma dona | ESPERA PALAVRA | Código já recusa | bin/tests/test_censo_antes_da_vaga.sh:252-267 |
| 3064→3063 (5) Timeout | 90 segundos podem produzir vermelho por carga. [nao medido] | Mesma dona | ESPERA PALAVRA | Reservado à reabertura | bin/tests/test_censo_antes_da_vaga.sh:892,910, C:1214-1224 |
| 3065→3064 Concorrência | Células e feriados em lote. Corrida efetiva [nao verificado]. Q8 | O280, fechamento.py, calculador. `!` se motor | ESPERA PALAVRA | Sobras da DIA congeladas | app/ponto/services/fechamento.py:833-901, C:3695-3702 |
| 3065→3064 Comentário | Última batida já vem de fora. Texto incompleto. [nao medido] | Motor novo, nucleo.py | FECHAR | Documentação sem erro demonstrado | app/ponto/calculador/nucleo.py:398-444, app/ponto/motor_calculo_v2.py:854 |
| 3068→3067 Postos | Relê dono após gravação, recusa conflito 409. Pousos 24/12. Q2 | Gestão de campo, estrutura.py | JA FAZ | Entrega pousada | app/colaboradores/services/estrutura.py:295-354,405-411 |
| 3068→3067 Cliques/testes | Cinco cliques pendentes. Teste 409 presente. Demais casos [nao verificado] | Uma última volta já concedida | FECHAR | Resta conferência do Ronald | app/core/tests/test_smoke_supervisao_campo.py:1502,1584, C:1905-1919 |
| 3068→3067 Docstrings | Texto antigo. [nao medido] | Gestão de campo celular, mixins.py | FATIA DE GESTAO-DE-CAMPO-CELULAR | Acerto junto da própria tela | app/colaboradores/services/estrutura.py:7, app/colaboradores/mixins.py:223 |
| 3068→3067 Ranking | `ranking()` existe, só chamadores de teste encontrados. Q2 | Limpeza ESMERIL, L-111 | FATIA DE ESMERIL | Apagar juiz órfão pela lei | app/escala/services/furos_diarios.py:122-167, L:139, CLAUDE.md:172 |
| 3073→3072 F1 | Corrigir e validar antes dava duas linhas → agora uma. 226 ocorrências/120 dias. Q3 | Gestão de campo, atos_de_gestao.py | JA FAZ | Pousou 01/01 10:19 | app/core/atos_de_gestao.py:337,582-591 |
| 3073→3072 F2 | Confirmar trabalho, encerrar pergunta, arquivar e cadastrar feriado classificados. Cerca de 80 confirmações. Q3 | Gestão de campo/F5 | JA FAZ | Parte principal pousada | app/core/atos_de_gestao.py:365-438 |
| 3073→3072 F2 perfil | Alterar perfil ainda cai como efeito. Setor já é ato. Q3, [nao medido] | atos_de_gestao.py | FECHAR | Sobra sem impacto comprovado | app/core/credenciais.py:230-234, app/core/atos_de_gestao.py:432,457-460 |
| 3073→3072 F4 | Frases sem acento. Q3, [nao medido] | Aparência | FECHAR | Defeito textual sem dano | app/core/atos_de_gestao.py:218 |
| 3073→3072 F5 | 15 frases antigas sem nome em 24/12. Q5 | Gestão de campo | FECHAR | Saldo histórico já encerrado | app/core/atos_de_gestao.py:222-227 |
| 3073→3072 F6 | Ex-gestor nunca ligado pode sumir. Q3, [nao medido] | Gestão de campo | FECHAR | Sem caso medido | app/core/atos_de_gestao.py:695-700 |
| 3073→3072 F8 | Primeiro instante do clique agrupado. Q3, [nao medido] | Gestão de campo | FECHAR | Diferença visual sem dano | app/core/atos_de_gestao.py:621-631 |
| 3073→3072 N1 | Cura registra evento. Uma linha/120 dias | Ponto, trilha | JA FAZ | Escrita tem auditoria | app/ponto/management/commands/curar_ausencia_sem_fim.py:60-66 |
| 3073→3072 Célula apagada | 0 em 691. Q3, excluir `objeto_id__in=CelulaDia.objects.values('pk')` | Gestão de campo | FECHAR | Zero ocorrência medida | app/core/atos_de_gestao.py:365-367,468 |
| 3073→3072 Ator sistema/feriados | Ator reconhecido. Importação ainda sem ato específico. Q3, [nao medido] | Gestão de campo | FECHAR | Sem dano demonstrado | app/core/atos_de_gestao.py:331, app/core/views_config.py:147-185 |
| 3074→3073 S1 | Filtro usa device, contador usa sessão. Busca por matrícula diverge. Q4, [nao medido] | Situacional, aparência | FECHAR | Tela não envia esses filtros | app/colaboradores/services/situacional.py:40-114, app/colaboradores/views.py:3140-3151 |
| 3074→3073 S2 | Lê histórico inteiro. 138.025 linhas/70 ms em 25/12. Q4 | Mesmo serviço | FECHAR | Custo medido sem dano | app/colaboradores/services/situacional.py:40-46 |
| 3074→3073 S3 | Comentário antigo, sete dias definidos separadamente. [nao medido] | Pirâmide, auditor de chamados | FECHAR | Sem divergência atual provada | app/core/management/commands/lavrar_placar_situacional.py:29, app/chamados/management/commands/auditar_invariantes_chamados.py:1245 |
| 3074→3073 S4 | Docstring antiga, teste complementar. [nao medido] | Pirâmide | FECHAR | Cobertura complementar | app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:25-29 |
| 3074→3073 S5 | Atualização do recorte com tela aberta [nao verificado]. Sonda navegador | Aparência | FECHAR | Sem reclamação ou medida | B:3073 |
| 3075→3074 Remarcar | Dia novo recebe autor original → deveria receber quem remarcou. 33 registros em 26/12. Q5 | Ausência, férias | LISTA AO DP | Reabre acima de dez pessoas | app/ponto/services/ausencia.py:1675, app/ferias/views.py:739-750 |
| 3075→3074 Cancelar comum | Autor ausente na porta. Q5, [nao medido] | Férias | FECHAR | Sem caso medido | app/ferias/services.py:661-676 |
| 3075→3074 Cancelar lote | Grava usuário na observação. Q5 | Férias | JA FAZ | Autor já registrado | app/ferias/services.py:679-707 |
| 3076→3075 Avisos | Formulário e contador compartilhados. 518/518 em 25/12. Q6 | App e PWA | JA FAZ | Pousou, resta clique | app/chamados/views.py:665-696, app/api/painel_do_app.py:49-52, C:2046-2065 |
| 3078→3077 Não lidos | 272/430 chamados, 194 pessoas em 25/12. Predicado humano e visível. Q6 | F5, escolhido | JA FAZ | Pousou 28/12 | app/chamados/services/pergunta_no_app.py:134-171 |
| 3078→3077 Gaveta ticket | URL agora vem da porta própria. Q6 | Templates chamados | JA FAZ | Destino corrigido | app/templates/chamados/partials/_meus_arquivados.html:39 |
| 3078→3077 Comentário ticket | Usa identificador do ticket. Q6 | Chamados/views.py | JA FAZ | 404 de origem corrigido | app/templates/chamados/detalhe.html:131, app/chamados/views.py:276-362 |
| 3078→3077 Fila final | 500 transitório, três moldes, guarda antiga. [nao medido] | F5, ESMERIL-V2. Migration 0064 já pousada | FECHAR | Sem novo caso comprovado | B:3077, app/chamados/services/nota.py:93, C:2426-2428 |
| 3079→3078 Holerite | Indicador e desabilitado no mesmo botão. [nao medido] | Holerite. Teto de uma volta gasto | FECHAR | Depende da trava de envio | app/templates/holerite/_celula_lista.html:31,39 |
| 3079→3078 Folha | Botão usa somente desabilitação | Folha | JA FAZ | Combinação retirada | app/templates/folha/_gestao_lista.html:30 |
| 3080→3079 Envio | Dois pedidos podem enviar dois avisos → esperado um. 28/12: 0 concorrentes, 0 duplicatas. Q7 | Holerite, mão única | FECHAR | Reabre com dez pessoas duplicadas | app/holerite/servicos.py:92-154, app/holerite/views.py:635-649 |
| 3087→3086 Dia/período | Ainda depende de desenho. Q8, [nao medido] | Celular, vínculo `!` | ESPERA PALAVRA | Corte reserva operação | C:2082-2095 |
| 3087→3086 Escala junto | Vínculo e escala desde amanhã já disponíveis. Q8 | Colaboradores/services/vinculo.py | JA FAZ | Porta existente | app/colaboradores/views.py:796-849, app/colaboradores/services/vinculo.py:1238-1296 |
| 3087→3086 Desfazer | Desfazer supervisor existe. Desfazer colocação aguarda. Q8 | Vínculo `!` | ESPERA PALAVRA | Falta desenho | app/templates/colaboradores/partials/_gaveta_posto_script.html:283-295, C:2093-2094 |
| 3087→3086 Casos | [nao medido], Q9 | Celular/F5 | ESPERA PALAVRA | Só registrado | C:2082-2095 |
| 3087→3086 Histórico | [nao medido], Q8 | Gestão de campo | ESPERA PALAVRA | Só registrado | C:2082-2095 |
| 3087→3086 Celular | Postos/Pessoa/Meu dia em leitura. Escrita aguarda desenho. Q8 | GESTAO-DE-CAMPO-CELULAR | ESPERA PALAVRA | Corte autoriza somente leitura | app/core/views_gestao_campo.py:127-156, C:3613-3627 |
| 3095→3094 Lista | Página, colunas e recorte implementados. Q9 | F5 | JA FAZ | Lista pousada | app/chamados/views_resolver.py:156-170,438-480 |
| 3095→3094 (1) HE gaveta | Recorta pessoa aberta. Q9 | F5, resolver.py | JA FAZ | Leitura curta existente | app/chamados/services/resolver.py:73-92, app/ponto/services/gestao_he.py:443-465 |
| 3095→3094 (4) Próxima pessoa | Pré-carregamento presente. Duração real [nao medido] | F5, teto 70/180, uma volta | JA FAZ | Próxima pessoa já carregada | app/templates/chamados/partials/_js_resolver.html:275-357, C:3801 |
| 3095→3094 Fatia 3 | Mais, marcar, cobrar e trilha implementados. Q9 | F5 | JA FAZ | Absorvida pela F5 | B:3125, app/templates/chamados/resolver.html:76-102, app/chamados/views_cobrar.py:476-488 |
| 3095→3094 Cinco campos futuros | Previsto/batido, antigos, agrupamento, responsável, saldo. [nao medido], Q9 | F5 | ESPERA PALAVRA | Alteração de produto reservada | C:2310-2319 |
| 3095→3094 Matriz única | Miolo ficou fora pelo aval posterior. Q9 | F5 | FECHAR | Desenho substituído | C:2686-2698 |
| 3095→3094 Espera e textos | Espera visível e textos presentes. Sonda navegador | F5 | JA FAZ | Complemento absorvido | app/templates/chamados/resolver.html:10-22,62-65 |
| 3096→3095 (1) Leitor de tela | `role=status` dentro da área ocupada. Anúncio [nao verificado]. Sonda leitor | F5 | FECHAR | Sem dano medido | app/templates/chamados/resolver.html:62, app/templates/chamados/partials/_js_resolver.html:48-60 |
| 3096→3095 (2) Endereço | Chave agora usa mapa de bits comprimido. Sonda tamanho com 1.250 pessoas | F5 | JA FAZ | Representação substituída | app/chamados/views_resolver.py:175-195 |
| 3096→3095 (3) Sem dia | Julgamento individual permanece. Q9, perguntas sem `data_evento`. [nao medido] | Pirâmide, F5 | FECHAR | Sem impacto provado | app/chamados/juizes.py:2735, app/chamados/services/resolver_caso.py:505-518 |
| 3096→3095 (4) Espera atrás | Índices 2 e 10999 permitem sobreposição. Sonda navegador | F5, aparência | FECHAR | Sem dano medido | app/templates/chamados/resolver.html:10, app/templates/core/_drawer_generico.html:3-4 |
| 3096→3095 (5) Coletiva | Pode escolher dia distinto do fato mostrado. Comparar `data_evento` com `dia_do_fato(chamado)`. [nao medido] | F5, escala `!` se gravada | FECHAR | Sem caso real demonstrado | app/chamados/views_resolver.py:369-377, app/chamados/services/resolver.py:95-101 |
| 3096→3095 (6) Recusa simultânea | Fotografia transacional e retorno à leitura viva. Q1 | F5 | JA FAZ | F4 protege leitura | app/chamados/views_resolver.py:335-340,443-447, app/chamados/services/resolver_lavrado.py:97-148 |
| 3096→3095 (7) Última pessoa | Pode dizer acabou com pessoa nova. Sonda concorrente, [nao medido] | F5 | FECHAR | Achado raro aceito no corte | app/templates/chamados/partials/_js_resolver.html:552-568, C:2914-2923 |
| 3096→3095 (8) HE | Leitura curta já implementada. Q9 | F5, ponto | JA FAZ | Absorvida pela leitura curta | app/ponto/services/gestao_he.py:443-465 |
| 3096→3095 (9) Avisos externos | Ato pode esperar dez minutos. Após 25, leitura viva. Q9 | F5 | FECHAR | Reabre mediante reclamação ou medida | C:3675-3685, app/chamados/services/resolver_lavrado.py:20-27 |
| 3096→3095 (10) Teste | Tipo de ausência criado se faltar | F5, somente teste | JA FAZ | Cura presente | app/chamados/tests/test_avisos_resolver.py:381-388 |
| 3099→3098 F4 relógio | Cron e leitura viva presentes. 27/12: 17 e 14 segundos. Q9 | F5, sem migration | JA FAZ | Relógio corrigido | app/config/crons.py:434-435, app/chamados/views_resolver.py:443-453 |
| 3099→3098 (2) Medida | 28/12, cópia: 1,6–7,3 s contra 14,7–20,5 s. Tempo atual [nao medido] | F5 | FATIA DE CENTRAL-DE-ACAO-LISTA-F5 | Falta medida após pousos | B:3098, C:3801 |
| 3099→3098 (3) HE lista | Leitura somente dos itens necessários. Q9 | F5. Teto 50/150, uma volta | JA FAZ | Otimização presente | app/ponto/services/gestao_he.py:443-465 |
| 3099→3098 (5) Filtrar antes | Recorte anterior à montagem presente. Tempo atual [nao medido] | F5. Teto 80/200, uma volta | JA FAZ | Caminho já otimizado | app/chamados/services/resolver_lavrado.py:59-150 |
| 3099→3098 Reler pessoa | Releitura recortada presente. Q9 | F5 | JA FAZ | Fatia incorporada | app/chamados/services/resolver_lavrado.py:154-181 |
| 3099→3098 Fila, folga grande | Cerca de 110 pessoas numa rodada. Q9, duração atual [nao verificado] | F5 | FECHAR | Sem nova medida | B:3098 |
| 3099→3098 Parâmetro/ramo/texto | Parâmetro sem uso, texto velho. Ramo atual [nao verificado] | F5 | FECHAR | Limpeza sem impacto medido | app/chamados/services/resolver_lavrado.py:122, app/chamados/models.py:5722-5728 |
| 3099→3098 Cron travado/aba | Ocupado previsto, alarme [nao verificado]. JS atual envia X-Resolver. Q9 | F5 | FECHAR | Sem ocorrência demonstrada | app/chamados/management/commands/reconstruir_lista_resolver.py:65-71, app/templates/chamados/partials/_js_resolver_gaveta.html:113 |
| 3099→3098 Trava folgas | Atomic externo permanece. Q8, [nao medido] | F5, escala/vínculo `!` | FECHAR | Sem corrida produtiva demonstrada | app/chamados/services/limbo_folgas.py:100-119, app/chamados/views.py:482-489 |

**Instrumentos:** a conduta da prova já vive em CLAUDE.md:151-155, .claude/skills/suite-e-pistas/SKILL.md:21-26 e bin/volta_intermediaria.sh:2-12. A regra manda rodar tudo na dúvida. O texto da última batida já está no código do motor. Sua presença em CLAUDE.md, skill ou bin/ [nao verificado].

**Perguntas ao Ronald — sim ou não:** autoriza abrir AUSENCIAS-UI (C:4180)? Reabre o selo ESMERIL (C:1214-1224,5147)? Descongela o saldo da DIA (C:3695-3702)? Autoriza desenhar as operações restantes da gaveta do posto (C:2082-2095)? Autoriza os cinco campos futuros da Resolver (C:2310-2319)?

**Nenhuma obra independente abre.** As sondas de exposição a defeitos visuais, concorrência e autoria histórica permanecem incompletas por falta de registro individual [nao verificado]. Aplica-se a ENTRADA-DE-OBRA (CLAUDE.md:255-283).

## 01/01 23:53 · sessao f0616d5c4c28 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 6 | proximo: leitura final | onde: app/templates/colaboradores/partials/_form_regularizar.html:12

1. **Recusa:** a quebra acrescentada é descartada pelo navegador. Preservam-se zero, uma ou duas quebras digitadas e os espaços nas pontas. O sinal `<` recebe escape automático. `app/colaboradores/views.py:3340`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13`. Ensaio no navegador [nao verificado].
2. **Campo vazio:** o valor permanece vazio. A quebra acrescentada não segue no POST. A gravação continua usando `.strip()`. `app/colaboradores/views.py:3323,3337`.
3. **Gaveta:** mantém o botão, a permissão, a observação vazia e a linha inicial de itens. `app/templates/colaboradores/partials/_drawer_diagnostico.html:19-26`, `app/colaboradores/services/drawer.py:161-162`.
4. **Teste:** compara HTML bruto. A retirada da quebra faz faltar exatamente o segundo `\n` exigido na asserção. O placar registra 29 testes verdes e seis falhas na mutação, compatíveis com o defeito plantado. `app/chamados/tests/test_regularizacao_criar_view.py:32,102`, `x_4_placar.txt:1-2`. Detalhes das falhas [nao verificado].
5. **Mensagem do commit:** [nao verificado]
   - Ambos os serviços publicam o endereço preservado. O GET agora entrega página com casca. `app/escala/services/cadastro_realidade.py:906`, `app/ponto/services/diagnostico_escala.py:222`, `app/templates/colaboradores/regularizar.html:1-8`.
   - Sucesso devolve origem, filtros, nome e dias. Sem origem válida, devolve `/`. `app/core/respostas.py:80-118,184-192`, `app/colaboradores/views.py:3342-3344`.
   - Recusa preserva a observação e mostra o erro. Datas e horas inválidas em linhas com dia são tratadas. `app/colaboradores/views.py:3326-3341`.
   - Endereço, permissão e escritor preservados. Nenhum juiz novo na peça. `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3316-3318,3335-3337`.
   - Caso de origem em produção, autoria e sessão [nao verificado].
6. **Teto:** produto 40/40 (22+9+1+8), teste 61/70 (59+2), contando entradas do anexo `x_3_peca.patch`. Numstat Git real [nao verificado]. [nao verificado]

**Fila**

1. Escopo das contas remetido à obra de permissões pelo aval. `x_5_aval.txt:4`.
2. Abertura pelo consumidor do diagnóstico [nao verificado].
3. Prova visual, teclado, duas resoluções e valores efetivos dos campos no navegador [nao verificado].
4. Hora inválida em linha sem dia continua ignorada. `app/colaboradores/views.py:3329`.
5. Retorno a parcial interno. `app/core/respostas.py:114-115`.
6. Numstat e mensagem efetiva do commit: cópia sem Git, anexos disponíveis no texto fornecido [nao verificado]. [nao verificado]

## 01/01 23:52 · sessao 5a13eef23c8e · - · - · origem=Ronald (tmux)

AUSENCIAS-UI aguarda palavra do Ronald. RESPOSTA-0700 segue como fatia da próxima versão do aplicativo. GESTAO-DE-CAMPO-POSTOS, Avisos e Chamados não lidos já têm suas entregas principais no código. [app/docs/CORTES.md:4180,1905,2046,2426]

Ficam como saldo a mudança de perfil ainda classificada como efeito do sistema, a importação de feriados sem trilha, a divergência dos filtros situacionais e o ranking órfão. Sem impacto demonstrado, fechar as entradas independentes e encaminhar a limpeza do ranking pela L-111. [app/core/credenciais.py:230; app/core/atos_de_gestao.py:457; app/core/views_config.py:147; app/colaboradores/services/situacional.py:87; app/escala/services/furos_diarios.py:122; app/docs/LEIS.md:139; CLAUDE.md:172]

Férias permanece LISTA AO DP pelos 33 registros informados. A remarcação ainda atribui o novo dia ao responsável pelo agendamento original. [app/docs/BACKLOG.md:3074; app/ponto/services/ausencia.py:1675]

Não identifiquei obra independente que satisfaça a entrada neste bloco. [CLAUDE.md:255-283]

## 01/01 23:51 · sessao 7d420db9a90f · - · - · origem=Ronald (tmux)

Leitura concluída das três linhas da Central, com decisões, referências e sondas encaminhadas ao agente principal. Nenhuma obra independente abre. Os saldos sem dano medido fecham pela ENTRADA-DE-OBRA (CLAUDE.md:255-283). Os cinco campos futuros aguardam palavra do Ronald (app/docs/CORTES.md:2310-2319). O resultado em produção após os pousos permanece [nao verificado].

## 01/01 23:50 · sessao 85aac8d42245 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/ponto/services/geofence.py:423

Cura construída na cópia solicitada, com o HEAD na BASE original e sem commit. Os quatro arquivos compilam em memória e `git diff --check` passou. Execução dos testes e certificação [nao verificado]. [nao verificado]

## D-1 a D-9

| Decisão | Implementação |
|---|---|
| D-1 | Cada batida consulta `posto_para_calculo` e o juiz existente. `app/ponto/services/geofence.py:441` e `:461` |
| D-2 | Exclui retiradas pela autoridade `batidas_apuraveis`. Chamado sem ocorrência restante permanece vivo. `app/ponto/services/geofence.py:440-459` |
| D-3 | Ocorrência legada conserva posto da ficha e precisão desconhecida. `app/ponto/services/geofence.py:441` |
| D-4 | Posto ausente ou sem pino impede encerramento. `app/ponto/services/geofence.py:457-459` |
| D-5 | Transação por chamado, postos em PK crescente, trava da pessoa pela porta única, releitura e retratação sob trava. `app/ponto/services/geofence.py:450-468` |
| D-6 | Julgamento compartilhado entre aplicação e leitura. Sem `aplicar`, usa `nullcontext`. `app/ponto/services/geofence.py:450-467` |
| D-7 | Seleção inclui substituições de pessoas de outros postos. A ocorrência vinculada é conferida antes de encerrar. `app/ponto/signals.py:343-347`, `app/ponto/services/geofence.py:459` |
| D-8 | Preserva retorno, recusas, nota e auditoria. `app/ponto/services/geofence.py:463-479` |
| D-9 | Evento limitado à edição do posto. `app/ponto/signals.py:332-348` |

## RED-CERTO

Motivos esperados por leitura da BASE. Vermelhos executados [nao verificado].

| Caso | Motivo do vermelho na BASE | Teste | [nao verificado]
|---|---|---|
| Origem inteira | Encerra indevidamente o quarto chamado, julgando-o pela ficha. | `app/ponto/tests/test_reconciliar_geofence.py:128` |
| Pessoa de outro posto | O evento deixa seu chamado fora da seleção. | `app/ponto/tests/test_reconciliar_geofence.py:128` |
| Retirada fora, outra dentro | A retirada continua sustentando a acusação. | `app/ponto/tests/test_reconciliar_geofence.py:147` |
| Todas retiradas | Encerra mesmo sem batida de pé. | `app/ponto/tests/test_reconciliar_geofence.py:147` |
| Posto efetivo sem pino | Usa o pino da ficha e encerra. | `app/ponto/tests/test_reconciliar_geofence.py:147` |
| Edição concorrente | A segunda conexão consegue adquirir a trava do posto durante o encerramento. | `app/chamados/tests/test_resolver_atos.py:533` |
| Pino alterado durante a espera | O julgamento antigo prevalece. | `app/chamados/tests/test_resolver_atos.py:579` |
| Transferência durante a espera | Encerra sem conferir a dependência do novo posto. | `app/chamados/tests/test_resolver_atos.py:579` |

Proteções existentes preservadas por leitura:

- Ocorrência legada e precisão desconhecida. `app/ponto/tests/test_reconciliar_geofence.py:76`
- Recusa por competência entregue. `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`

## Oito mutantes para a sessão plantar

| Mutante | Trecho literal e troca |
|---|---|
| M1 — Julgar pela ficha | `b.posto_para_calculo if b else ch.colaborador.posto` → `ch.colaborador.posto`. `app/ponto/services/geofence.py:441` |
| M2 — Contar retiradas | `batidas_apuraveis(None, batidas=dados.values())` → `dados.values()`. `app/ponto/services/geofence.py:440` |
| M3 — Encerrar sem batida de pé | Suprimir `or not occ`. `app/ponto/services/geofence.py:457` |
| M4 — Soltar antes de encerrar | Mover o bloco iniciado por `ok, motivo = _rec.retratar_com_motivo(...)` para fora do `with transaction.atomic()`. `app/ponto/services/geofence.py:468` |
| M5 — Pessoa antes do posto | Mover `PerguntaDisputa.trava_na_ordem(...)` para antes do `select_for_update(no_key=True)`. `app/ponto/services/geofence.py:452-454` |
| M6 — Evento sem substitutos externos | Suprimir `\| Q(colaborador_id__in=instance.batidas_como_efetivo.values('colaborador_id'))`. `app/ponto/signals.py:344` |
| M7 — Não reler os postos | Mover `occ = ocorrencias_de_pe(ch)` para antes das travas e usar esse `occ` também na descoberta dos postos. `app/ponto/services/geofence.py:452-456` |
| M8 — Aceitar posto sem trava | Suprimir `or (aplicar and p.pk not in travados)`. `app/ponto/services/geofence.py:458` |

Morte dos oito mutantes [nao verificado].

## Idas ao banco

Contagem estática para os querysets dos leitores de produção, que carregam a pessoa e o posto antecipadamente.

- **Seleção do evento:** uma consulta com subconsulta. `app/ponto/signals.py:343-346`
- **Dry-run:** até uma consulta por chamado. `app/ponto/services/geofence.py:436-442`
- **Apply:** até sete consultas por chamado até o julgamento, incluindo duas leituras das batidas, uma trava dos postos, três consultas da porta global e uma releitura do chamado. `app/ponto/services/geofence.py:452-461`, `app/chamados/models.py:3312-3356`

Consultas internas da retratação e contagem efetiva em execução [nao verificado].

## Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/ponto/services/geofence.py` | 35 |
| `app/ponto/signals.py` | 5 |
| **Produto** | **40/40** |
| `app/ponto/tests/test_reconciliar_geofence.py` | 50 |
| `app/chamados/tests/test_resolver_atos.py` | 40 |
| **Teste** | **90/90** | [nao verificado]

Medido por `git diff --numstat HEAD`. Funções de teste alteradas ou novas têm entre 12 e 40 linhas. Novos `except` **0**, novos `fallback` **0**. O tratamento legado D-3 está explícito em `app/ponto/services/geofence.py:441`.

LEI-AKITA: origem=app/ponto/services/geofence.py:423, testemunha=app/ponto/models.py:103 e app/ponto/services/geofence.py:101, RED=app/ponto/tests/test_reconciliar_geofence.py:128, quem-mais-le=app/ponto/signals.py:347 e app/ponto/management/commands/reconciliar_geofence.py:34, juizes novos=0, padrao=Single Writer Principle.

**PERGUNTAS DE LEI: 0.**

## 01/01 23:50 · sessao 780284813290 · - · - · origem=Ronald (tmux)

- **3063 | (1)–(5) | ESPERA PALAVRA.** Prova por entrada já pousada, saldo reservado à reabertura do selo. Regex própria, recibo estrito, testes de cadeia incompletos, restrições do host e timeout permanecem. Dúvida executa tudo. Consulta de pessoas/dias inaplicável. `app/docs/BACKLOG.md:3062-3063`, `bin/tests/test_censo_antes_da_vaga.sh:252-346,730-752,885-910`, `bin/rc_sem_colher.py:190`, `app/docs/CORTES.md:1214-1224`. Conduta já consta de `CLAUDE.md:151-155`, `.claude/skills/suite-e-pistas/SKILL.md:21-26`, `bin/volta_intermediaria.sh:2-12`. Autoriza reabrir o selo para tratar esse saldo?
- **3064 | Concorrência | FATIA DE O280.** Células e feriados carregados antes do laço; erro efetivo [nao verificado]. Sonda de candidatos `CelulaDia.objects.filter(data__range=(d0,d1)).filter(Q(regenerada_em__isnull=False)|Q(editada_em__isnull=False)).values('colaborador_id','data').distinct()`. Coincidência temporal com leitura não demonstrável pelo modelo. `app/ponto/services/fechamento.py:833-851,866-901`, `app/escala/models.py:1978-2029`.
- **3064 | Documentação | FECHAR.** Última batida já chega de fora, com memo opcional; comentário incompleto sem erro demonstrado. `app/ponto/calculador/nucleo.py:398-410`, `app/ponto/services/fechamento.py:345-348,870-872`, `app/ponto/motor_calculo_v2.py:567,854`. Sobras do motor congeladas pelo `app/docs/CORTES.md:3695-3702`; tocar v2 exige `!`.
- **3078 | Botões holerite | FECHAR.** Ambos ainda combinam indicador e desabilitação. Uma volta consumida, dependência da concorrência fechada. `app/templates/holerite/_celula_lista.html:31,39`, `app/docs/BACKLOG.md:3078-3079`. Botão da folha **JA FAZ**, somente desabilitado, `app/templates/folha/_gestao_lista.html:30`.
- **3079 | FECHAR.** Corrida persiste, mas em 28/12 a medida fornecida registra zero concorrências e duplicatas. Reabre com dez pessoas avisadas duas vezes. `app/holerite/servicos.py:92-115,134-154`, `app/holerite/views.py:605-618,635-649,734-748`. Consulta de duplicatas exatas inviável: aviso individual sobrescrito e auditoria agregada. Sonda de risco dos lotes por interseção de `EnvioHolerite.alvo` para pares de mesma empresa/competência cujos intervalos `iniciado_em`/`concluido_em` se sobrepõem. Mapear IDs para `Holerite.colaborador_id`. `app/holerite/models.py:104-108,129-136,243-263`.
- **3086 | Escala junto | JA FAZ.** Grava vínculo desde amanhã. `app/colaboradores/views.py:796-849`, `app/colaboradores/services/vinculo.py:1238-1296`, `app/docs/CORTES.md:4452-4469`. Frase antiga ainda diz apenas cadastro, `app/templates/colaboradores/partials/painel_posto.html:90`.
- **3086 | Por dia/período, desfazer colocação, casos, histórico, mesmas telas móveis | ESPERA PALAVRA.** Corte exige novo desenho/resposta, sem data de liberação. Desfazer atual é do supervisor e celular tem leitura própria. `app/docs/CORTES.md:2082-2095,3613-3627`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:283-295`, `app/core/views_gestao_campo.py:127-156`. Cruza aparência e GESTAO-DE-CAMPO-CELULAR. Autoriza o desenho das operações restantes da gaveta? Sonda de atos existentes, sem aferir demanda reprimida, `HistoricoVinculo.objects.filter(data__range=(d0,d1),motivo='vinculo').values('colaborador_id','data').distinct()`, `app/colaboradores/models.py:550-585`. Escala/vínculo gravados exigem `!` conforme `CLAUDE.md:193-196`.

## 01/01 23:48 · sessao bbadcce755c6 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/templates/colaboradores/partials/_form_regularizar.html:12

Troca aplicada exatamente como no anexo `x_1_troca.patch`. Nenhuma discordância identificada. [nao verificado]

- **R-7:** quebra de linha acrescentada no formulário compartilhado. `app/templates/colaboradores/partials/_form_regularizar.html:12`
- **R-8:** teste exige as duas quebras no HTML, preservando a linha em branco digitada. `app/chamados/tests/test_regularizacao_criar_view.py:32,102`
- **R-9:** permissão e gravação preservadas. `app/colaboradores/views.py:3316,3323,3335`

**Mutante:** retirar a quebra acrescentada pelo template. A asserção da linha 102 deverá falhar. RED e mutante executados pela sessão [nao verificado].

**Teto medido contra `f23c9de110`:**

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 40 | 40 |
| Teste | 61 | 70 | [nao verificado]

Diff restrito aos dois arquivos autorizados, sem commit. `git diff --check` passou. [nao verificado]

Perguntas de lei: **0**, conforme o escopo do aval `x_3_aval.txt:3` e `CLAUDE.md:29`.

## 01/01 23:47 · sessao 57ada110f9fd · ENTRADA-LOTE72-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:3073 [nao verificado]

A leitura da cópia não foi executada. Os estados abaixo vêm exclusivamente do anexo fornecido e precisam de conferência no código.

| Linha do BACKLOG | Item | Saída | Motivo | Referência |
|---|---|---|---|---|
| 3047 | Ausências UI | ESPERA PALAVRA | Aguarda decisão do Ronald | BACKLOG.md:3047 |
| 3049 | Toque na hora | FATIA DE APP | Decidida para próxima versão | BACKLOG.md:3049 |
| 3064 | Prova, 1–5 | ESPERA PALAVRA | Depende da reabertura do selo | BACKLOG.md:3064 |
| 3065 | Último dia | [nao verificado] | Impacto ainda sem número | BACKLOG.md:3065 |
| 3068 | Postos | JA FAZ | Dois pousos registrados, cinco cliques pendentes | BACKLOG.md:3068 |
| 3073 | F1 e F2 | JA FAZ | Pouso registrado em 01/01 | BACKLOG.md:3073 | [nao verificado]
| 3073 | F4, F5, F6, F8 | FECHAR | Encerrados sem dano medido | BACKLOG.md:3073 |
| 3073 | N1 | JA FAZ | Entrada anterior registrou comportamento correto | BACKLOG.md:3073 |
| 3075 | Autor das férias | LISTA AO DP | 33 registros identificados | BACKLOG.md:3075 |
| 3076 | Avisos | JA FAZ | Pouso registrado, números conferidos | BACKLOG.md:3076 | [nao verificado]
| 3078 | Chamados não lidos | JA FAZ | Pouso registrado, repetição da sonda pendente | BACKLOG.md:3078 | [nao verificado]
| 3079 | Botão preso | FECHAR | Teto gasto, saldo em linha própria | BACKLOG.md:3079 |
| 3080 | Envios simultâneos | FECHAR | Nenhuma duplicidade medida | BACKLOG.md:3080 |
| 3087 | Gaveta do posto | ESPERA PALAVRA | Depende de desenho e decisão | BACKLOG.md:3087 |

As linhas 3074, 3095, 3096 e 3099, a lei viva, os cortes, os modelos, as consultas de produção e os cruzamentos de arquivos permanecem [nao verificado].

**Entrada incompleta.** Nenhum pedido de construtor foi validado.

## 01/01 23:47 · sessao d827d28261a4 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/colaboradores/views_uniformes.py:47

A troca foi aplicada na cópia. Os hashes dos dez arquivos coincidem com x_4, descontadas as cinco linhas adicionais de prova em `app/colaboradores/tests/test_uniformes.py:86`.

### Decisões conferidas

| Decisão | Parecer | Evidência |
|---|---|---|
| U-1 | Concordo. Dono do posto do pedido. | `app/colaboradores/views_uniformes.py:55` |
| U-2 | Concordo. Um mapa compartilhado na lista e no PDF. | `app/colaboradores/views_uniformes.py:50` |
| U-3 | Concordo. Links externos ignoram a escolha guardada. Valor inválido produz recorte vazio. | `app/core/filtro.py:75` |
| U-4 | Concordo. Lista, barra, Histórico e PDF partem do mesmo universo. | `app/colaboradores/views_uniformes.py:55` |
| U-5 | Concordo. Contexto explícito acompanha a aba. | `app/colaboradores/views_uniformes.py:34` |
| U-6 | Concordo. Campo oculto e sessão ignorada no aplicativo. O parâmetro explícito continua aceito pelo contrato existente. | `app/core/filtro.py:78`, `app/colaboradores/views_uniformes.py:105` |
| U-7 | Concordo. O recorte sucede a autorização existente. | `app/colaboradores/services/uniformes.py:60` |

### Teto medido por `git diff --numstat HEAD`

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 36 | 40 |
| Teste | 70 | 70 | [nao verificado]

### RED e mutantes

Mutantes a conferir pela sessão:

- Trocar o posto do pedido pelo posto atual da ficha, ignorar o recorte, aceitar inválido como Todos ou perder a escolha na volta. `app/colaboradores/tests/test_uniformes.py:56`.
- Repetir a consulta de donos por posto ou leitor de visibilidade. `app/colaboradores/tests/test_uniformes.py:286`, `app/colaboradores/tests/test_uniformes.py:294`.
- Retirar o aviso, perder o supervisor na pílula ou deixar o X sem efeito na sessão. `app/colaboradores/tests/test_smoke_uniformes.py:112`.
- Impedir o campo Supervisor fora do layout de uma linha. `app/core/tests/test_contract_filtro_universal.py:368`.
- **Prova adicional:** retirar o supervisor dos endereços da foto ou do campo oculto de Pedir, inclusive quando a aba está em Todos. `app/colaboradores/tests/test_uniformes.py:86`.

Sintaxe Python conferida por AST e `git diff --check HEAD` limpo. Execução do RED, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

Diff entregue sem commit. [nao verificado]

## 01/01 23:42 · sessao c4ff6fdc318f · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte; opus verificador | onde: app/ponto/calculador/fechamento.py:123

**O280 — construção entregue na cópia**, com nove arquivos alterados. HEAD permanece em `5e3a3fe854565e6737b54435e6698fd0509310b4`.

### Decisões e RED-CERTO

Os motivos dos vermelhos abaixo foram conferidos por leitura. A execução dos REDs e dos mutantes permanece [nao verificado].

| Decisão | Cura e motivo do RED na BASE |
|---|---|
| D-1 | Corte 1 responde fevereiro civil. A BASE devolve 02/01–01/02. `app/ponto/janelas.py:23`, `app/ponto/calculador/dia_e_pares.py:111`, `app/ponto/tests/test_o280_fechamento.py:74` |
| D-2 | 480 + 4 × 528 − 2.520 = 72. A BASE retém indevidamente os 480 minutos do feriado recusado. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/tests/test_v3_ajustes_semanais.py:120` |
| D-3 | 540 + 2.100 − 2.520 = 120. A BASE sobrepõe pausa indenizada e espera, oferecendo novamente 60 à semana. `app/ponto/calculador/he_diaria.py:163`, `app/ponto/tests/test_v3_ajustes_semanais.py:125` |
| D-4 | Dos 180 minutos extras, 120 são declarados a 50% e 60 esperam a 100%. A BASE atribui a espera à classe de 50%. `app/ponto/calculador/he_diaria.py:165`, `app/ponto/calculador/noturno.py:118`, `app/ponto/tests/test_o280_fechamento.py:176` |
| D-5 | 5 × 528 − 2.520 = 120 por semana, conservados na resposta semanal. A BASE atribui subtotal à HE50 apesar da classe indefinida. `app/ponto/calculador/fechamento.py:94`, `app/ponto/tests/test_o280_fechamento.py:184` |
| D-6 | Os 120 pendentes da semana e seu reflexo conservam a causa de consulta indisponível. A BASE publica falta de decisão. `app/ponto/calculador/noturno.py:116`, `app/ponto/calculador/ajustes_semanais.py:107`, `app/ponto/tests/test_o280_fechamento.py:186` |
| D-7 | Saída órfã ou marca sem par produz trabalho indeterminado. A BASE responde zero. `app/ponto/calculador/fechamento.py:54`, `app/ponto/tests/test_o280_fechamento.py:128` |
| D-8 | Isento conserva 10.080 + 240 = 10.320 trabalhados, com eventos de ponto zerados. A BASE perde os 240. `app/ponto/calculador/fechamento.py:68`, `app/ponto/tests/test_o280_fechamento.py:156` |
| D-9 | Três descansos conhecidos somam 1.260 minutos, com a quarta semana em dúvida. A BASE omite a semana indeterminada. `app/ponto/calculador/ajustes_semanais.py:149`, `app/ponto/tests/test_o280_fechamento.py:192` |
| D-10 | Plantão cíclico aberto produz reflexo não respondido. A BASE responde zero. `app/ponto/calculador/fechamento.py:84`, `app/ponto/tests/test_o280_fechamento.py:162` |
| D-11 | O selo reconhece o apelido anotado. Na BASE, `a: object = fechar_mes_v3` escapa da coleta. `app/ponto/tests/test_s5b_porta_unica.py:104`, `app/ponto/tests/test_s5b_porta_unica.py:708` |
| D-12 | Pontos 2, 8 e 14 reservados conforme x_5. A comparação de D-2 utiliza `sobra`. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/calculador/pontualidade.py:73` |

### Defeitos a plantar

Cada troca é independente.

| Decisão | Trecho literal e mutante |
|---|---|
| D-1 | `fechamento.py:123` — `janela_fechamento(mes, ano, empresa, corte_minimo=1)` → `janela_fechamento(mes, ano, empresa)` |
| D-2 | `he_diaria.py:64` — `sobra(minutos) <= 0` → `not sobra(minutos)` |
| D-3 | `he_diaria.py:163` — apagar `livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres` |
| D-4 | `he_diaria.py:165` — `pendente_100=max(0,pendencia-degrau) if pendencia is not None else 0` → `pendente_100=0` |
| D-5 | `fechamento.py:94` — `if s.trechos and s.classe is None:` → `if False:` |
| D-6 | `noturno.py:116` — `'decisão indisponível' if 'decisão indisponível' in pendencias_he else rs[0].decisao` → `rs[0].decisao` |
| D-7 | `fechamento.py:54` — retirar `or causas & {'saida orfa', 'marca sem par'}` |
| D-8 | `fechamento.py:68` — retirar `not isento_ponto(pessoa) and` |
| D-9 | `ajustes_semanais.py:149` — apagar `causas.append('descanso do horista indeterminado')` e sua condição |
| D-10 | `fechamento.py:84` — retirar `or d.causa == 'ciclo: média mensal' and None in (n.he50_min,n.he100_min)` |
| D-11 | `test_s5b_porta_unica.py:708` — `isinstance(no, (ast.Assign, ast.AnnAssign))` → `isinstance(no, ast.Assign)` |

D-12 delimita o escopo, sem mutante próprio.

### Teto medido

Por `git diff --numstat d09027da47538303ecdc66eda5240754ef754a16`.

| Grupo | BASE | Final | Teto |
|---|---:|---:|---:|
| Produto | 192 | **220** | 220 |
| Testes sem selo | 186 | **228** | 228 | [nao verificado]
| Selo excluído | 13 | 17 | — |

A contagem inicial de 199 testes incluía as 13 linhas do selo. [nao verificado]

- `except` novos: **0**.
- `fallback` novos: **0**.
- Sintaxe AST e `git diff --check`: aprovados.
- Funções de teste alteradas: todas dentro de 40 linhas. [nao verificado]
- RED executado, mutantes, suíte, propriedades e impacto em produção: [nao verificado]. [nao verificado]

**CASO-DE-ORIGEM:** fevereiro de 2027, 10.440 trabalhados, 120 pagos, 120 à espera e 20 de reflexo confirmado. Caso escrito pela janela oficial em `app/ponto/tests/test_o280_fechamento.py:71`. Resultado executado [nao verificado].

LEI-AKITA: origem=app/ponto/calculador/fechamento.py:120, testemunha=respostas julgadas do dia e da semana, RED=test_o280_fechamento.py, quem-mais-le=app/ponto/management/commands/diff_calculador.py:74, juizes novos=0, padrao=Single Source of Truth

**PERGUNTAS DE LEI: 0.** Nenhuma divergência com as decisões do brief.

## 01/01 23:37 · sessao 768cbc9019a7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar os briefs e seguir a fila | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por item**

- **(1) Uniformes — verde.** Teto próprio de 40/70, uma volta e subida separada. Central e Resolver conservam 150/260. Emenda expressa em x_1_aval.txt:2,5. [nao verificado]
- **(2) Regularização — verde.** Mais uma volta exclusivamente para a linha em branco, dentro de 40/70. x_1_aval.txt:3; app/docs/BACKLOG.md:3598.
- **(3) Permissões — verde.** Manter o direito atual e registrar o caso na obra das contas respeita app/docs/CORTES.md:3018 e app/docs/BACKLOG.md:2961.
- Os dois avisos ganham RESPONDIDA. x_1_aval.txt:1.

**b) LEIS-UI**

- Nenhuma divergência encontrada. O recorte de Uniformes deve ser comum à lista, aos contadores e ao PDF. app/docs/LEIS-UI.md:13,24,69,96.
- A autorização expressa de aparência consta do aval anterior. Permanecem as medidas da casa. x_2_supervisor_grudado.txt:1; app/docs/LEIS-UI.md:204,217.

**c) VEZ, TETO e RITO**

- Leitura correta. As peças não seguram comboio montado nem uma à outra. As peças móveis 1 e 2 não esperam Uniformes; a 3 espera somente para subir. x_1_aval.txt:7.
- Estouro de teto ou volta retorna ao Ronald. x_1_aval.txt:9; x_2_supervisor_grudado.txt:21.
- O rito de construção, revisão, certificação e pouso é compatível com CLAUDE.md:150,163-178 e .claude/skills/raias-e-pouso/SKILL.md:41-49.

**Quatro observações**

1. Os anexos foram lidos pelo texto colado. Registro dos três avais na cópia, estado do c78, contagens de produção e números das duas fichas [nao verificado].
2. O brief também deve fechar o censo de escritores. .claude/skills/fila-e-dossie/SKILL.md:34.
3. A regra geral do B3 admite também liberações específicas por revisão independente. Aguardar Ronald é compatível com ela. .claude/skills/paradas-e-avais/SKILL.md:23-38.
4. Se o diff tocar JS, service worker ou template base, vale a exigência de smoke nas duas cascas antes da subida. .claude/skills/front-ui/SKILL.md:15-16.

**d) Cobertura no servidor**

O aval não responde. Sua emenda ao SUPERVISOR-NO-CELULAR trata exclusivamente da VEZ relativa a Uniformes. x_1_aval.txt:5,7.

O corte anterior dispensou a espera pela cobertura somente para as telas de leitura. app/docs/CORTES.md:3150,3624.

## 01/01 23:35 · sessao 4524499a29af · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie da peca 1, manter 2 e 3 paradas | onde: app/docs/CORTES.md:3150

**0 e a) Conferência por peça**

- **Peça 1 — verde.** Os dois defeitos estão presentes na cópia. A emenda autoriza expressamente sua cura. app/ponto/services/geofence.py:433,452, app/ponto/signals.py:342, x_1_aval.txt:20 (anexo).
- A reavaliação na transferência da pessoa continua somente registrada. app/docs/BACKLOG.md:3038.
- **Peças 2 e 3 — corretamente paradas.** A cobertura no servidor deve anteceder as telas que gravam. A exceção anterior alcança somente telas de leitura. app/docs/CORTES.md:3150,3624.
- A lei escrita já determina a ordem vigente. Somente uma nova emenda do Ronald pode dispensá-la. CLAUDE.md:201,207.
- Fora dessa dependência, os novos atos e o acesso às fotos estão expressamente autorizados pelas emendas. x_1_aval.txt:20 (anexo).
- A parada das peças 2 e 3 não impede a peça 1 de seguir. CLAUDE.md:198.

**b) Leis de UI**

- Os botões podem gravar pelos novos endereços autorizados. Os existentes conservam GET e HEAD. app/docs/CORTES.md:3620, x_1_aval.txt:22 (anexo).
- Contagem e lista devem coincidir. Botão somente quando houver ação disponível. Ação lenta exige feedback e trava do botão. app/docs/LEIS-UI.md:12,23,39,56.
- A confirmação deve usar o diálogo da casa. app/docs/LEIS-UI.md:87, app/templates/core/_dialogo.html:16.
- A volta ao contexto já tem componente e caminho próprios. app/templates/core/gestao_campo.html:15,16.

**c) Proibido**

- Peça 1 cabe nos campos existentes e no juiz atual. app/ponto/models.py:65,72,94, app/ponto/services/geofence.py:95.
- Peça 2 cabe nas coordenadas existentes e na porta de edição. app/colaboradores/models.py:265, app/colaboradores/services/estrutura.py:157.
- Peça 3 cabe nos modelos, passos, fotos e avisos existentes. app/colaboradores/models.py:1181,1201, app/colaboradores/services/uniformes.py:166.
- As duas cascas já carregam o mapa Google. Há também Leaflet local. app/templates/base.html:88, app/templates/base_app.html:80, app/templates/ponto/bater_ponto_v2.html:138.

**d) Travas**

- A ordem Posto → Colaborador já está expressa no código da gaveta GPS. É compatível com a ordem global do atendimento. app/chamados/services/acoes_chamado.py:55,65, app/chamados/models.py:3264.

**e) Encerramento do GPS**

- A edição do posto já dispara a reavaliação após o commit, com retratação e trilha pela porta existente. Nenhuma regra nova de encerramento é necessária. app/ponto/signals.py:350, app/ponto/services/geofence.py:452, app/chamados/reconciliador.py:562.
- Permanecem as recusas por retenção, competência entregue e transição. app/chamados/reconciliador.py:595,605.

**f) VEZ e TETO**

- Corretos conforme o aval. Tetos 40/90, 190/210 e 200/220, duas voltas cada. x_1_aval.txt:22,25 (anexo).
- O rito de cópia, certificação, leitura final e pouso está alinhado às regras. CLAUDE.md:150,175, .claude/skills/raias-e-pouso/SKILL.md:37,41,46.

**Observações**

1. A cópia ainda fecha pelo resultado da primeira avaliação. A cura precisa reler sob as travas. app/ponto/services/geofence.py:431,451.
2. Se houver alteração em JS compartilhado ou template base, o clique do Ronald deve anteceder o pouso. .claude/skills/front-ui/SKILL.md:15.
3. Política de conteúdo efetivamente servida e funcionamento do mapa no aplicativo [nao verificado].
4. Reservar ao Ronald a liberação do B3 é mais restritivo que a regra geral, que prevê outras formas de liberação. .claude/skills/paradas-e-avais/SKILL.md:20.
5. Medidas de produção, fila atual, comboio c78 e presença dos avais de 01/01 na cópia [nao verificado]. Conformidade efetiva com os tetos depende do futuro diff.

## 01/01 23:33 · sessao 1369119a9166 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: peça 2 cabe na estrutura existente; a cura da peça 1 é pré-requisito | proximo: RED da leitura em lote e da validação sob trava | onde: app/ponto/services/geofence.py:417

## 1. Lugar da equipe — contrato de entrada

- Função proposta em `geofence.py`, recebe os postos já carregados e `agora`, devolve um resultado por posto. Uma chamada atende lista, detalhe e validação. Anexo x_1_aval.txt:10-12.
- Consulta `Batida` com `agora - 30 dias <= timestamp <= agora`, `retratada_em__isnull=True`, `gps_accuracy__gte=0`, `gps_accuracy__lte=100`, posição completa conforme `tem_gps`. app/ponto/models.py:63-70; app/ponto/services/geofence.py:126.
- Universo, em uma consulta com dois ramos unidos por OR:
  - `posto_efetivo_id__in=ids`: substituição realizada no posto consultado, inclusive por pessoa de outra equipe.
  - `posto_efetivo__isnull=True`, `ordem_substituicao__isnull=True`, `colaborador__posto_id__in=ids`, `colaborador__situacao='ativo'`, sem histórico recente dos três motivos. app/ponto/models.py:87-106; app/colaboradores/models.py:324-325.
- A exclusão usa `NOT EXISTS` de `HistoricoVinculo` pelo colaborador, `data` no intervalo local correspondente e `motivo__in=('transferencia','vinculo','desvinculo')`. Os três motivos existem nos escritores. app/colaboradores/views.py:451,846,879.
- O histórico serve exclusivamente para excluir. A substituição registrada no posto permanece elegível mesmo quando a pessoa mudou de vínculo. Anexo x_1_aval.txt:10.
- Agrupar pelo posto efetivo ou pelo posto da ficha, contar pessoas distintas e dias distintos por `timezone.localtime(timestamp).date()`. Calcular medianas separadas dos dois campos. app/ponto/models.py:106; app/core/views_gestao_campo.py:222.
- Previsão de **uma consulta adicional**, independentemente do número de postos, usando `Exists` e `values_list`. Plano SQL real [nao verificado].
- Índices existentes: `batida_timestamp_idx` e unicidade colaborador/timestamp. Um índice composto no histórico por colaborador, data e motivo ajudaria futuramente. O aval proíbe migration nesta peça. app/ponto/models.py:111-114; app/colaboradores/models.py:572-580; anexo x_1_aval.txt:26.

## 2. Tabela de decisão e limites

Sejam N as batidas elegíveis, D os dias, C as batidas dentro do raio em torno da mediana, F as batidas fora do raio do pino atual e R o resultado de `raio_do_posto`. app/ponto/services/geofence.py:86,199; anexo x_1_aval.txt:10-11.

| Caso | Entrada | Resposta e texto proposto |
|---|---|---|
| a | N≥10, D≥3, 10C≥7N, pino existente, distância>R | Dois pontos, distância, pessoas e batidas. “A equipe bate a X m do local cadastrado.” Validar. |
| b | N≥10, D≥3, 10C≥7N, sem pino | Um ponto. “O posto está sem local cadastrado.” Validar. |
| c | N≥10, D≥3, 10C<7N e (sem pino ou 2F>N) | “A equipe bate em lugares diferentes.” |
| d | Demais combinações | Quadro ausente. |

Fonte de todas as transições: anexo x_1_aval.txt:11.
- Igualdade no raio conta dentro. Exatamente 10 batidas, três dias e 70% satisfazem os mínimos. Maioria significa estritamente mais da metade. Anexo x_1_aval.txt:10-11.
- Uma pessoa distinta: destacar “Estas batidas são de uma só pessoa”. Marca na lista para a) e b). Anexo x_1_aval.txt:11.
- `calcular_distancia` devolve metros inteiros truncados. Os limites devem usar essa mesma função, inclusive os 50 m. app/ponto/services/geofence.py:86-92.

## 3. Mapa no celular

- O mapa Leaflet do registro de ponto já usa CSS e JS locais, dois pontos e círculo. app/templates/ponto/bater_ponto_v2.html:6,138,231-251.
- O fio já ajusta o enquadramento aos dois pontos com `fitBounds`. app/templates/chamados/fio_colaborador.html:321-333.
- Outra engine existente, Google Maps, é carregada nas duas cascas e usa uma gaveta de 600 px. app/templates/base.html:88; app/templates/base_app.html:80; app/static/js/geo-colab-map.js:21,36.
- Caminho proposto: Leaflet local, mapa dentro do cartão, largura 100%, altura aproximada de 220 px, marcadores identificados e `fitBounds`. Texto permanente com os mesmos fatos do mapa. app/templates/core/gestao_campo.html:13-17; app/templates/chamados/fio_colaborador.html:323-333.
- Recursos externos: imagens dos mapas OpenStreetMap. O Leaflet já está no estático. A política CSP efetiva em produção nas duas cascas é [nao verificado]. app/config/settings/base.py:54-67; app/templates/base.html:89; app/templates/base_app.html:81.
- A página usará posições das batidas existentes. Anexo x_1_aval.txt:14.

## 4. O ato

- Nova rota proposta `webview/gestao-campo/posto/<pk>/validar/`, exclusivamente POST, com CSRF. Endereços atuais conservam seu contrato de leitura. app/core/urls.py:26-32; app/config/settings/base.py:59.
- Entrada: PK da rota e um comprovante assinado do lugar exibido, vinculado ao posto. O lugar exibido serve para comparação. Anexo x_1_aval.txt:12; implementação [nao verificado].
- Verificar `gestao_campo_liberada`, recorte atual, abrir transação, travar o posto com `select_for_update(no_key=True)` e repetir o recorte após a trava. A porta de atribuição de supervisores usa essa mesma trava. app/core/views_gestao_campo.py:44; app/colaboradores/services/estrutura.py:317,454.
- Refazer a conta. Se deixou de ser a)/b) ou o lugar mudou mais de 50 m, recusar e pedir nova leitura. Exatamente 50 m é permitido. Anexo x_1_aval.txt:12.
- Chamar `atualizar_posto(posto, ator=request.user, latitude=..., longitude=...)`. A porta grava precisamente as chaves recebidas por `update_fields`. app/colaboradores/services/estrutura.py:157-177.
- Trilha própria usando `evento`, com ator, antes e depois, `estrito=True`, na mesma transação. O horário já é campo automático. app/core/observ.py:94-153; app/core/models.py:371.
- Dois toques concorrentes: o segundo espera a trava, relê o pino já corrigido e encontra caso d). Uma gravação e uma trilha. Anexo x_1_aval.txt:12.
- Os campos têm sete casas decimais, `max_digits=10`. A mediana deve ser normalizada à precisão persistida antes da apresentação e da conta. Isso mantém a comparação consistente após gravar. app/colaboradores/models.py:265-266.
- Após commit, o sinal reavalia chamados GPS vivos. Na cópia atual, seleciona apenas colaboradores da ficha do posto e julga todas as ocorrências contra ela. A peça 1 precisa corrigir esse universo. app/ponto/signals.py:330-346; app/ponto/services/geofence.py:432-445.
- Outro sinal existente revalida disputas abertas de posto desativado quando o posto está ativo. app/colaboradores/signals.py:49-83.
- A central pode salvar posteriormente um formulário antigo com o pino anterior. Saldo expressamente aceito. app/colaboradores/views.py:1048-1071; anexo x_1_aval.txt:12.

## 5. Confirmação e portas

- Usar a confirmação da casa, “Este lugar é mesmo o posto?”, com Confirmar e Cancelar. Nas duas cascas o componente já existe. app/templates/core/_dialogo.html:119-141; app/templates/base.html:395; app/templates/base_app.html:145.
- Após confirmar, feedback durante o processamento e retorno ao detalhe por redirect. Mensagens propostas: “Local do posto atualizado” ou “O lugar mudou. Confira novamente”. app/docs/LEIS-UI.md:56; app/templates/base.html:328; app/templates/base_app.html:92.
- Posto alheio, inexistente, inativo ou perdido: 404 no GET do detalhe e no GET/POST direto do endereço novo, com requisição autenticada e CSRF válido. POST antigo continua 405. app/core/views_gestao_campo.py:143-152; anexo x_1_aval.txt:13.

## 6. MEDIR

- Universo informado: 24 postos previstos, 79 colaboradores. Anexo x_1_aval.txt:3.
- Postos a)/b): **[nao verificado]**. Postos c): **[nao verificado]**. Total de quadros a)+b)+c): **[nao verificado]**. Chamados que encerrariam: **[nao verificado]**.
- A sonda deve usar a função da peça 2 em lote, dentro de transação de leitura, e comparar a reavaliação dos chamados com o pino atual e com os pinos propostos simultaneamente. Contar chamados distintos que perderiam a premissa. app/core/views_gestao_campo.py:111-118; app/ponto/services/geofence.py:417.
- A função real é `reavaliar_chamados_geofence(chamados, aplicar=False)`: hoje lê `ch.colaborador.posto`, que pode receber o pino em memória. Após a peça 1, garantir que a leitura em seco aceite os postos propostos por identidade, inclusive substituições. app/ponto/services/geofence.py:417-445.
- Perder premissa e efetivamente encerrar são contagens distintas. Conferir `retencao_da_retratacao` e `reconciliaria()`, ambas leituras. A equivalência integral com a cerca transacional de competência permanece [nao verificado]. app/chamados/reconciliador.py:442,593-604; app/chamados/models.py:712.
- Saída agregada apenas. O comando atual imprime identificação individual, portanto sua saída bruta é inadequada ao AVISO. app/ponto/management/commands/reconciliar_geofence.py:34-39.

## 7. CENSO

**LEITORES**
- Lista e detalhe: app/core/views_gestao_campo.py:127,143; app/core/views_supervisao_campo.py:24,44; app/templates/core/gestao_campo.html:13,33.
- Dono e equipe: app/colaboradores/services/estrutura.py:242,454.
- Cerca e consumidores: app/ponto/services/geofence.py:254,417; app/ponto/signals.py:341; app/ponto/management/commands/reconciliar_geofence.py:25.
- Demais leitores do juiz: app/api/views.py:2374; app/api/views_core.py:943; app/ponto/views.py:3239; app/chamados/services/acoes_chamado.py:345; app/colaboradores/views.py:2834.

**ESCRITORES**
- Edição do pino: app/colaboradores/services/estrutura.py:157; chamada da central em app/colaboradores/views.py:1071. Admin somente leitura em app/colaboradores/admin.py:58.
- Dono do posto: app/colaboradores/services/estrutura.py:273,279,295.
- Histórico de vínculo: app/colaboradores/services/historico_vinculo.py:7,20.
- Registro da substituição: app/api/views.py:595; app/api/views_core.py:573; app/ponto/services/triagem_batida.py:702.
- Trilha e encerramento: app/core/observ.py:94; app/chamados/reconciliador.py:562.

**PROVAS**
- Leitura, ausência de escrita SQL, contagem estável, sigilo e navegação a 375 px: app/core/tests/test_gestao_campo.py:235,448,613,673.
- Reavaliação seca, fechamento, chamado ainda fora e sinal: app/ponto/tests/test_reconciliar_geofence.py:68,91,99.
- Selos do juiz, raio, porta de cadastro e diálogo: app/ponto/tests/test_contract_geofence_juiz_unico.py:44,55; app/core/tests/test_selo_raio_de_um_sitio.py:89; app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52; app/core/tests/test_contract_l8_dialogo.py:86.
- Duas cascas e mapa existente: app/colaboradores/tests/test_geo_painel.py:40.

**TESTES QUE CAEM** [nao verificado]
- O teste atual recusa escrita nas rotas antigas, exige SQL constante e impõe teto de 14 consultas na lista e 15 no detalhe. Uma consulta adicional pode estourar esse teto. Execução [nao verificado]. app/core/tests/test_gestao_campo.py:245-274.
- Com a rota de escrita independente, o teste de somente leitura continua compatível. Os selos mordem uma segunda porta de cadastro, raio duplicado ou confirmação nativa. app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52; app/core/tests/test_selo_raio_de_um_sitio.py:89; app/core/tests/test_contract_l8_dialogo.py:86.

Padrões realizados: Single Writer Principle, Clock Injection, evento após commit e idempotência do ato. app/docs/GLOSSARIO.md:12,15,19,30.

## 8. RED e oito defeitos para plantar

- Matriz RED: os quatro casos da tabela, limites 9/10 batidas, 2/3 dias, 60%/70%, dentro/no raio/fora, 50/51 m, uma pessoa, cancelamento, sucesso e desaparecimento do botão. Anexo x_1_aval.txt:10-12.
- Defeitos plantados, cada qual com teste que deve falhar: (1) posto alheio, (2) troca de dono entre abertura e toque, (3) dois toques, (4) recém-transferido contaminando mediana, (5) substituição atribuída ao posto errado, (6) retirada incluída, (7) raio ou endereço gravado junto, (8) limite de 50 m ignorado. Anexo x_1_aval.txt:23. [nao verificado]
- Caso de origem obrigatório: três chamados encerrados com trilha, quarto chamado ainda vivo e botão ausente, nas duas cascas a 375 px. Anexo x_1_aval.txt:4,27.

**Orçamento estimado** [nao verificado]:
- Produto: `geofence.py` 62, `views_gestao_campo.py` 55, `urls.py` 1, `gestao_campo.html` 34, JS do mapa 25. Total **177/190**.
- Testes: serviço 85, `test_gestao_campo.py` 115. Total **200/210**. Duas voltas. Anexo x_1_aval.txt:25. [nao verificado]

## 9. PERGUNTAS

Zero perguntas de lei. A construção tem contrato suficiente. Permanecem pendentes os números da sonda, a confirmação da CSP em produção e os resultados dos testes [nao verificado]. [nao verificado]

## 01/01 23:33 · sessao 912a56bbf689 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: quatro pontos de escape incorreto confirmados por leitura | proximo: corrigir na saida e provar no navegador | onde: app/templates/ponto/fila_justificativas.html:68

## 1. Os quatro achados

- **A — Fila de justificativas.** O `status` vem do endereço e chega ao contexto sem normalização. Entra diretamente em código JavaScript dentro de um atributo HTML. O escape automático do Django protege o HTML, mas o navegador decodifica as entidades do atributo. app/ponto/views.py:1723-1774, app/templates/ponto/fila_justificativas.html:68.
- **B1 — Turnos abertos.** O `escapejs` protege a passagem inicial do nome para JavaScript. Depois, o nome volta a ser interpretado como HTML pelo `innerHTML`. app/templates/ponto/turnos_abertos.html:78, app/templates/ponto/turnos_abertos.html:128-132.
- **B2 — Dashboard.** O nome sai do banco pelo JSON e entra diretamente na montagem de HTML da gaveta. app/core/views.py:1025-1054, app/templates/core/dashboard2.html:277-284.
- **B3 — Espelho em lote.** A busca mostra o nome corretamente com `textContent`, mas a tabela de selecionados usa `innerHTML`. app/relatorios/views.py:853-863, app/templates/relatorios/espelho_lote.html:101-102,152.

Nos três casos B, o navegador pode interpretar como marcação um texto que deveria permanecer literal. A própria casa documenta esse defeito. app/static/js/hasner-ui.js:73-88.

A execução efetiva de JavaScript e a prova no navegador ficam [nao verificado].

## 2. Permissões e cadastro

| Tela | Exigência | Fonte |
|---|---|---|
| Justificativas | `ver_justificativas` | app/ponto/views.py:1718-1721 |
| Turnos abertos | Login e `ver_painel_situacional` | app/ponto/views.py:385-388 |
| Dashboard | Login e `ver_dashboard_gestao` | app/core/views.py:144,186,992 |
| Espelho em lote | Login e `ver_relatorios` | app/relatorios/views.py:23-26,1214-1226 |

O juiz comum também recusa usuários anônimos e inativos. app/colaboradores/mixins.py:348-356.

A autorização não resolve o escape incorreto de A. O comportamento de um link externo preparado fica [nao verificado].

**Gravação do nome**

- Admissão e edição exigem `editar_cadastro`. app/colaboradores/views.py:1357-1359,1513-1515.
- O campo aceita até 200 caracteres, sem validador específico para sinal de menor. app/colaboradores/models.py:322.
- A validação de tamanho confere comprimento. app/core/validacao.py:46-59.
- O Django admin de colaboradores é somente leitura. app/colaboradores/admin.py:73, app/core/admin.py:66-79.
- A confirmação de contato pelo próprio colaborador grava telefone e e-mail. app/core/views.py:1137-1158.
- O importador localizado grava telefone e e-mail. app/colaboradores/management/commands/importar_telefones_nexti.py:110-113.

Outras portas próprias ou importadores que gravem o nome [nao verificado].

## 3. Outros pontos para revisão preventiva

A varredura textual encontrou outros lugares que merecem a mesma conferência de escape. A exploração deles [nao verificado].

| Arquivo | Linha |
|---|---:|
| app/templates/core/painel_operacional.html | 370 |
| app/templates/core/painel_tv.html | 220-233 |
| app/templates/relatorios/historico_chamados.html | 170-173 |
| app/templates/inteligencia/index.html | 255 |

## 4. Conserto e prova

A casa já possui **`hxEsc()`**, usado inclusive na busca do espelho avulso. app/static/js/hasner-ui.js:81-88, app/templates/relatorios/espelho_pdf_avulso.html:132.

- **A:** codificar o parâmetro de URL e aplicar `escapejs` no contexto JavaScript. app/templates/ponto/fila_justificativas.html:68.
- **B:** aplicar `hxEsc()` aos valores textuais inseridos no HTML ou usar `textContent`. app/templates/ponto/turnos_abertos.html:130, app/templates/core/dashboard2.html:280, app/templates/relatorios/espelho_lote.html:101.

**Teste vermelho proposto.** Aproveitar a guarda existente de valores crus em HTML e acrescentar prova de navegador com texto literal contendo caracteres especiais. app/core/tests/test_contract_template_bem_formado.py:180-184, app/core/tests/test_smoke_chromium.py:92-135.

Quatro regressões que a prova deve detectar em ambiente isolado:

1. Perda da codificação do filtro.
2. Perda da preservação literal do nome em Turnos.
3. Perda da preservação literal do nome no Dashboard.
4. Perda da preservação literal do nome no Espelho.

Resultado vermelho e mutantes executados [nao verificado].

**Estimativa inicial:** até 20 linhas de produto e 80 de teste [nao verificado]. [nao verificado]

Os dois modelos em `templates/ponto/` exigem mão única e leitura final com `APROVA-DIFF`. A classificação considera qualquer segmento `ponto/` ou `folha/` no caminho. CLAUDE.md:163-165,357-358, bin/mao_unica.py:26,233-241.

## 5. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| Já faz? | A casa tem a função de escape e a guarda, mas os quatro pontos escaparam. app/static/js/hasner-ui.js:73-88, app/core/tests/test_contract_template_bem_formado.py:180-184. |
| Quanto afeta? | Quatro telas confirmadas por leitura. Pessoas, dias, minutos e competências afetadas [nao verificado]. |
| Cabe em saída existente? | Sim, reutilizar a função e a guarda existentes. app/core/tests/test_contract_template_bem_formado.py:115-126. |
| Depende de juiz em obra viva? | Nenhuma alteração de juiz é necessária para a correção proposta. CLAUDE.md:273-275. |
| Teto | Proposta de uma fatia, duas voltas, 20 linhas de produto e 80 de teste [nao verificado]. | [nao verificado]

**Recomendação:** registrar o achado antigo e tratar a correção em uma fatia pequena de segurança, conforme o destino previsto para achados fora do marco. CLAUDE.md:172-174.

Nenhum arquivo foi criado, editado ou apagado. A revisão ficou restrita à leitura. O hash Git da cópia [nao verificado].

## 01/01 23:27 · sessao bc31c19e95da · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | proximo: RED da peça 1, corrigir posto efetivo e travar antes de encerrar | onde: app/ponto/services/geofence.py:433

## 1. O posto da batida

- A batida guarda `ordem_substituicao`, FK para `OrdemSubstituicao`, e `posto_efetivo`, FK protegida para `Posto`. Ambos admitem valor nulo. `app/ponto/models.py:87-100`
- Os dois kernels da API e a triagem preenchem esses campos durante a substituição. `app/api/views.py:595-596`, `app/api/views_core.py:573-574`, `app/ponto/services/triagem_batida.py:701-702`
- A autoridade já existe: **`Batida.posto_para_calculo`**. Devolve o posto efetivo ou, na ausência dele, o posto da ficha. `app/ponto/models.py:102-105`
- O produtor `verificar_geofence` usa essa propriedade; a reavaliação usa exclusivamente `ch.colaborador.posto`. B3 confirmado na cópia. `app/ponto/services/geofence.py:258,433-444`
- A cura proposta carrega as batidas com `select_related('posto_efetivo', 'colaborador__posto')` e pergunta à propriedade de cada uma. Continua usando `calcular_distancia`, `raio_do_posto` e `classificar_posicao`. `app/ponto/services/geofence.py:442-444`

## 2. Batidas retiradas e casos antigos

- O filtro é `retratada_em__isnull=True`. A autoridade reutilizável é `batidas_apuraveis`, inclusive para filtrar um lote em memória. `app/ponto/turnos.py:3126-3151`
- A própria Resolver já filtra as batidas ligadas ao chamado por pessoa e retratação. `app/chamados/services/acoes_chamado.py:322-326`
- Carregar primeiro as batidas ligadas, inclusive retiradas, permite distinguir uma retirada de uma ocorrência antiga sem batida encontrada. Preservar o julgamento legado com o posto da ficha e precisão desconhecida. `app/ponto/services/geofence.py:409-415,436-444`
- Se todas as ocorrências forem descartadas, manter o chamado vivo. O destino está registrado na lista do DP. `app/docs/BACKLOG.md:3030`
- Posto inexistente ou sem pino impede o encerramento. Aplicar essa guarda a cada posto utilizado. `app/ponto/services/geofence.py:434-435`
- Posto desativado continua existindo e pode ter pino. A regra atual permite julgá-lo. A exclusão física é protegida pelas relações da batida e da pessoa. `app/colaboradores/services/estrutura.py:180-184`, `app/ponto/models.py:94-100`, `app/colaboradores/models.py:324`

## 3. AS TRAVAS

| Porta | Ordem atual | Onde |
|---|---|---|
| Edição do posto | Posto, explicitamente quando grava `exigente`, e pelo UPDATE nos demais campos | `app/colaboradores/services/estrutura.py:156-176` |
| Mudança de município | Escrita do posto → regeneração dos vínculos | `app/colaboradores/services/estrutura.py:197-204` |
| Atribuição de supervisor | Postos por PK → ligações de conta por PK | `app/colaboradores/services/estrutura.py:317-326,503-504` |
| Cadastro da pessoa | Pessoa → gravação | `app/colaboradores/services/colaborador.py:72-88,156-178` |
| Troca de posto da pessoa | Empresas → pessoas → vínculos por PK → células por data | `app/colaboradores/views.py:777-784,1683-1689`, `app/colaboradores/services/vinculo.py:1242-1253` |
| Troca de calendário | Empresa → pessoa → vínculo | `app/colaboradores/services/vinculo.py:517-519` |
| Restauração de vínculo | Vínculos por PK → células | `app/colaboradores/services/vinculo.py:1133-1143,1308-1310` |
| Retratação automática | Pessoa → disputas → chamados → perguntas, quando necessárias | `app/chamados/reconciliador.py:571-599,630` |
| Produtor geofence | Pessoa → criação ou agregação ao chamado | `app/ponto/services/geofence.py:357-389` |
| Reavaliação geofence | Julgamento sem trava → porta de retratação | `app/ponto/services/geofence.py:431-457` |

A ordem global é centralizada em `PerguntaDisputa.trava_na_ordem`, com PK crescente dentro de cada grupo. `app/chamados/models.py:3264-3364`

**Sequência proposta, por chamado:**

1. Abrir `transaction.atomic()` e descobrir os postos candidatos pelas ocorrências. `app/ponto/services/geofence.py:409-415`
2. Travar os postos em PK crescente com `select_for_update(no_key=True)`. Há precedente na casa. `app/colaboradores/services/estrutura.py:317-318`
3. Travar pessoa, disputas e chamados pela porta global. `app/chamados/models.py:3264-3287`
4. Reler chamado, situação, pessoa, batidas e postos. Se apareceu posto ainda não travado, abandonar esse encerramento sem adquirir nova trava. `app/chamados/services/acoes_chamado.py:55-72`
5. Julgar novamente as ocorrências elegíveis. Havendo acusação, falta de pino ou ausência de ocorrências elegíveis, manter vivo. `app/ponto/services/geofence.py:433-446`
6. Encerrar pela mesma `retratar_com_motivo`, mantendo as travas até o commit, a trilha e as recusas existentes. `app/chamados/reconciliador.py:562-606,647-670`

**Risco de espera circular:** a marca de feriado já trava posto antes de encerrar chamados. A Resolver também trava posto antes da pessoa. Inverter essa ordem na cura permite que cada porta espere pela outra. `app/colaboradores/services/feriado_do_posto.py:348-373`, `app/chamados/services/acoes_chamado.py:55-72`

Usar `no_key=True` segue o precedente que permite referências por FK durante a trava do posto. `app/colaboradores/services/estrutura.py:316-318`

## 4. Evento e vigia

- O sinal atual seleciona somente chamados vivos de pessoas cadastradas no posto editado. `app/ponto/signals.py:342-345`
- Consulta proposta: manter esse ramo e acrescentar `Q(colaborador_id__in=batidas_apuraveis(None).filter(posto_efetivo_id=instance.pk).values('colaborador_id'))`. Uma consulta SQL de seleção, com subconsulta. `app/ponto/turnos.py:3126-3159`, `app/ponto/signals.py:342-345`
- Dentro da reavaliação, conferir se a batida efetiva pertence às ocorrências daquele chamado. Isso exclui candidatos encontrados por substituições antigas sem relação com o chamado vivo. Há consultas adicionais por chamado na releitura sob trava. Contagem executada [nao verificado].
- O contexto guarda nome, endereço, geometria e raio do posto original, além dos IDs das batidas. Falta identificador do posto por ocorrência. `app/ponto/services/geofence.py:344-351,377-394`
- Manter `transaction.on_commit`. O evento adquire suas próprias travas após a edição ser confirmada. `app/ponto/signals.py:337-346`
- B4 confirmado: hoje existe uma janela entre julgamento e encerramento. O evento posterior só encontra chamados vivos. `app/ponto/services/geofence.py:431-457`, `app/ponto/signals.py:342-345`
- O vigia das 07h24 usa `--alarme`, apenas conta candidatos e sai com código 2 quando os encontra. Com `--apply` manual, usa a mesma cura e pode encerrar candidatos diferentes dos atuais. `app/config/crons.py:554`, `app/ponto/management/commands/reconciliar_geofence.py:27-43`

## 5. CENSO

**LEITORES**

- Reavaliação, dois chamadores de produção encontrados: sinal de posto e comando de reconciliação. `app/ponto/signals.py:345`, `app/ponto/management/commands/reconciliar_geofence.py:34`
- Posto efetivo: produtor, geometria do turno e ping dos dois kernels e do ponto web. `app/ponto/services/geofence.py:222,258`, `app/api/views.py:2352`, `app/api/views_core.py:921`, `app/ponto/views.py:3220`
- Gaveta da Resolver: permanece medindo pelo posto da ficha, conforme aval. `app/chamados/services/resolver_caso.py:436-442`

**ESCRITORES**

- Registro, retirada e restauração de batidas. `app/ponto/registro_batida.py:171,399-424`
- Cadastro e edição do posto. `app/colaboradores/services/estrutura.py:127-131,156-184`
- Alertas e chamados GPS, inclusive agregação de ocorrências. `app/ponto/services/geofence.py:254-389`
- Fechamento, justificativa vinculada, perguntas e trilha de retratação. `app/chamados/reconciliador.py:647-670`

**PROVAS**

- Reavaliação, legado, dry-run, precisão e evento. `app/ponto/tests/test_reconciliar_geofence.py:68-112`
- Posto efetivo normal e substituição. `app/ponto/tests/test_motor_substituicao.py:187-206`
- Agrupamento do produtor. `app/ponto/tests/test_geofence_dedup.py:42-91`
- Juiz único, posto de referência e raio. `app/ponto/tests/test_contract_geofence_juiz_unico.py:44-71`, `app/ponto/tests/test_juiz_classificar_posicao_nasce.py:30-48`, `app/core/tests/test_selo_raio_de_um_sitio.py:89`
- Catálogo e retratação atômica com recusas. `app/ponto/tests/test_geofence_catalogo_premissa.py:67-72`, `app/ponto/tests/test_jz1_autoridade_unica.py:187`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`
- Catraca da trava global e prova concorrente já utilizável como molde. `app/chamados/tests/test_e1_v7_catracas.py:387`, `app/chamados/tests/test_resolver_atos.py:530`

**TESTES QUE CAEM** [nao verificado]

- Se simplesmente excluir toda ocorrência sem batida encontrada, caem as provas que usam IDs históricos sem registro correspondente. `app/ponto/tests/test_reconciliar_geofence.py:41-45,83`, `app/ponto/tests/test_jz1_autoridade_unica.py:199-208`
- Se exigir batida ligada até no legado, cai também a prova da recusa por competência entregue. `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`
- Com o desenho proposto, nenhuma quebra de teste existente identificada por leitura. Execução [nao verificado]. [nao verificado]

## 6. Contrato e matriz de testes [nao verificado]

Entrada: chamados GPS vivos, contexto novo ou legado, `aplicar=False` por padrão e relatório opcional. Preservar retorno e motivos de recusa. `app/ponto/services/geofence.py:409-429,457-465`

| Teste proposto | Resultado exigido | Onde | [nao verificado]
|---|---|---|
| R1. Batida normal corrigida | Encerra com trilha | `app/ponto/services/geofence.py:446-465` |
| R2. Substituição ainda acusando | Permanece vivo | `app/ponto/models.py:103-105` |
| R3. Substituição corrigida em outro posto | Encerra pelo evento | `app/ponto/signals.py:342-345` |
| R4. Retirada fora e outra dentro | Encerra | `app/ponto/turnos.py:3148-3151` |
| R5. Todas retiradas | Permanece vivo | `app/docs/BACKLOG.md:3030` |
| R6. Ocorrência antiga sem batida | Julgamento anterior preservado | `app/ponto/services/geofence.py:409-415` |
| R7. Posto efetivo sem pino | Permanece vivo | `app/ponto/services/geofence.py:434-435` |
| R8. Edição concorrente entre julgamento e fecho | Edição espera pela trava | `app/chamados/tests/test_resolver_atos.py:530` |
| R9. Transferência durante espera da trava | Recusa encerramento se surgir posto não travado | `app/chamados/services/acoes_chamado.py:69-72` |
| R10. Competência entregue | Recusa preservada | `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524` |

R2–R5, R7 no posto efetivo, R8 e R9 devem demonstrar os defeitos ou suas corridas. R1, R6 e R10 protegem comportamento existente. Vermelhos efetivamente executados [nao verificado].

Padrões realizados: **Single Writer Principle**, arquitetura orientada a eventos e registro imutável com evento compensatório. `app/docs/GLOSSARIO.md:12,16,28`

## 7. Seis defeitos para plantar

1. Julgar tudo pelo posto da ficha. R2. `app/ponto/services/geofence.py:433`
2. Contar batida retirada. R4. `app/ponto/turnos.py:3148`
3. Encerrar quando a lista elegível fica vazia. R5. `app/docs/BACKLOG.md:3030`
4. Liberar a trava antes de encerrar. R8, duas conexões. `app/chamados/tests/test_resolver_atos.py:530`
5. Retirar o ramo das substituições do sinal. R3. `app/ponto/signals.py:342`
6. Travar pessoa antes do posto. R8, conferindo também a ordem de aquisição. `app/colaboradores/services/feriado_do_posto.py:348-356`

## 8. Teto e perguntas

| Arquivo | Adições estimadas |
|---|---:|
| `app/ponto/services/geofence.py` | 35 |
| `app/ponto/signals.py` | 5 |
| `app/ponto/tests/test_reconciliar_geofence.py` | 56 |
| `app/chamados/tests/test_resolver_atos.py` | 34 |
| **Total produto / teste** | **40 / 90** | [nao verificado]

Cabe na estimativa, sem folga. Diff efetivo e execução dos seis defeitos [nao verificado].

**Produção:** o anexo B3 informa zero substituições entre os 237 chamados vivos medidos anteriormente. O efeito quantitativo atual da cura permanece [nao verificado]. O estoque e o evento de transferência seguem registrados em `app/docs/BACKLOG.md:3038`.

**PERGUNTAS DE LEI: 0.**

Leitura somente. Banco, logs, suíte e confirmação independente do hash Git [nao verificado]. [nao verificado]

## 01/01 23:27 · sessao 7a2dc281b261 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: a porta de Uniformes comporta o modo supervisor | proximo: RED do recorte pelo posto do pedido | onde: app/colaboradores/services/uniformes.py:75

## 1. Modo próprio do supervisor

- Hoje `proprio=True` identifica o colaborador pelo login em `pedir`, limita seus pedidos em `recorte` e permite confirmar recebimento em `_passar`. `ler_pedidos` atende à central. `app/colaboradores/services/uniformes.py:47,60,75,143,231`
- Proposta: acrescentar `campo=True`, exclusivo em relação a `proprio`, em `pedir`, `_passar` e `ler_pedidos`. Usar `recorte_gestao_campo` para obter os postos efetivamente pertencentes ao supervisor. `app/colaboradores/services/estrutura.py:454`
- Preservar integralmente `pode_ver`, `exigir` e `recorte`. As chamadas sem o modo novo continuam sujeitas aos direitos da central. `app/colaboradores/services/uniformes.py:38,42,60`
- `test_campo_recusado` já protege lista, PDF, gaveta e gravações da central. `test_pilula_sem_direito_e_barra_igual` protege a pílula. Falta repetir ambos com o login pessoal de supervisor habilitado. `app/colaboradores/tests/test_uniformes.py:168,327`

## 2. Lista e número

- Usar `PedidoUniforme.posto_id` dentro dos postos retornados pelo recorte, inclusive quando a pessoa já foi transferida. A ficha atual serve para escolher quem pode receber pedido novo. `app/colaboradores/models.py:1185-1187`
- Reutilizar `ler_pedidos`, seus dias úteis e seus relacionamentos carregados em lote. No modo campo, ordenar Separado primeiro e depois por antiguidade. Preservar a ordem da central. `app/colaboradores/services/uniformes.py:215,231-254`
- Mostrar pessoa, posto, peça, tamanho, motivo, dias úteis, foto e Entreguei quando Separado. `app/colaboradores/models.py:1181-1193`
- Na leitura proposta, estimam-se cinco consultas de dados para 100 pessoas com pedidos: duas do recorte, pedidos, passos com autores e feriados. Consultas da sessão e permissões são adicionais. `app/colaboradores/services/estrutura.py:242,454`; `app/core/feriados.py:96` [nao verificado]
- Meu dia reutiliza os IDs de postos que já possui e conta Separados pelo mesmo queryset em uma consulta `COUNT`. `app/core/views_gestao_campo.py:56`; `app/docs/LEIS-UI.md:12`
- O seletor de pessoas usa `vinculos_do_dia_carregado` em lote, com duas a três consultas previstas pelo carregador. `app/escala/alimentacao.py:340`

## 3. Entreguei e Pedir

- Entreguei chama `_passar` no modo campo, exclusivamente para `entregue`, partindo de Separado. Grava o usuário pessoal em `autor` e dispara o aviso após o commit. `app/colaboradores/services/uniformes.py:143-171`
- Preservar `recebido_em` para a confirmação posterior da própria pessoa. O comando de aviso já atende app e PWA. `app/colaboradores/services/uniformes.py:151,168`; `app/colaboradores/management/commands/avisar_uniforme.py:23-31`
- A ordem proposta de travas é posto, colaboradores envolvidos e pedido. Relê o recorte sob a trava do posto, compartilhada com a troca de supervisor. Conferir também ligação viva e alterações da equipe durante a espera. `app/colaboradores/services/estrutura.py:317,328,487`; `app/chamados/models.py:3264`
- Pedir exige pessoa ativa com posto da ficha pertencente ao supervisor. Havendo vínculo do dia, o posto desse vínculo também precisa pertencer a ele. A gravação usa a regra existente de `posto_do_pedido`. `app/colaboradores/services/estrutura.py:462`; `app/colaboradores/services/uniformes.py:71,85`
- Aplicar essa conferência no seletor e novamente na gravação, após a trava. `app/colaboradores/views_uniformes.py:167-175`; `app/colaboradores/services/uniformes.py:83`
- Continua existindo um único pedido aberto por pessoa e peça. Se estiver no posto do pedido pretendido, devolver o existente. Se estiver em outro posto, informar **Há um pedido aberto na central.** sem devolver seu identificador. `app/colaboradores/models.py:1197`; `app/colaboradores/services/uniformes.py:90-95`; anexo `x_1_aval.txt:17`
- Separar, Recusar e cadastro de peças conservam suas portas atuais. `app/colaboradores/services/uniformes.py:179,191,197`

## 4. Foto

- `/media/uniformes/` é bloqueado inclusive para staff. `app/core/media_protegida.py:11-18`
- A URL própria serve a foto ao titular ou à central autorizada, responde 404 fora do recorte e usa `FileResponse` sem cache. `app/colaboradores/views_uniformes.py:237-255`
- Acrescentar endereço de foto da Gestão de campo que reutilize essa entrega de arquivo, aplicando exclusivamente o recorte pelo posto do pedido. A porta pessoal existente continua atendendo Meus pedidos. `app/colaboradores/views_uniformes.py:239`; `app/core/views_gestao_campo.py:44`
- Endereço direto de foto ou Entreguei de outro supervisor deve responder 404, inclusive depois de troca de dono. `app/colaboradores/services/estrutura.py:454`; anexo `x_1_aval.txt:17`

## 5. Nome

- Hoje `nome_autor` reconhece o titular do pedido. Para qualquer outro autor, devolve nome completo ou username, que pode ser CPF no login pessoal. `app/colaboradores/services/uniformes.py:221-228`; `app/colaboradores/views.py:1438-1441`
- Buscar o colaborador ligado ao usuário autor por `autor__colaborador` no carregamento existente. Havendo vínculo, mostrar seu nome cadastrado. Para conta da central sem colaborador, manter o retorno atual. `app/colaboradores/models.py:353`; `app/colaboradores/services/uniformes.py:233`
- A apresentação de autores alimenta lista, histórico, PDF, gaveta e mensagem de confirmação. A expressão “A própria pessoa” na lista de abertos tem corte próprio. `app/colaboradores/views_uniformes.py:64-68,135`; `app/templates/colaboradores/uniformes/lista.html:27`; `app/templates/colaboradores/uniformes/_gaveta.html:10`; `app/docs/CORTES.md:4780`

## 6. Só registrar

- **Histórico da Gestão de campo não reconhece esses atos.** Ele lê `LogAuditoria` e `HistoricoVinculo`, enquanto Pedir e Entreguei gravam `PassoPedidoUniforme`. A atribuição histórica também segue as contas ligadas, pelo usuário da conta de gestão. `app/core/atos_de_gestao.py:577-596,640,710-724`; `app/colaboradores/services/uniformes.py:105,166`
- **Meu dia com aviso pendente:** qualquer aviso pendente ou falho impede a leitura lavrada quando há universo restrito. Meu dia então refaz a fila viva. O tempo efetivo não foi medido. `app/chamados/services/resolver_lavrado.py:137-140`; `app/core/views_gestao_campo.py:81-84` [nao verificado]

## 7. Cruzamento com a outra peça

- O supervisor escolhido na central pode cruzar `recorte`, `ler_pedidos`, `pilula` e a conferência de posto em `pedir`. Manter a seleção da central dentro de seu modo e o recorte móvel em ramo próprio. `app/colaboradores/services/uniformes.py:60,88,231,257`
- Já existe `recorte_supervisor` em estrutura, cujo resultado inclui postos e colaboradores pela ficha atual. O recorte móvel de Uniformes precisa dos postos do pedido. `app/colaboradores/services/estrutura.py:260-270`
- Aval integral e andamento da outra peça em espera [nao verificado].

## 8. CENSO

**LEITORES**

- Central: lista, histórico, PDF, gaveta, peças, seletor de pessoas e mensagens dos atos. `app/colaboradores/views_uniformes.py:45,119,133,154,184`
- Pessoa: Meus pedidos, foto e contador individual. `app/colaboradores/views_uniformes.py:214,239`; `app/colaboradores/services/uniformes.py:266,287`
- Pílula central, painel do aplicativo nos dois servidores e tela principal da PWA. `app/colaboradores/views.py:3063`; `app/api/painel_do_app.py:90`; `app/api/views.py:398`; `app/api/views_core.py:376`; `app/core/views.py:261`
- Aviso de mudança de estado e trilha de autores. `app/colaboradores/management/commands/avisar_uniforme.py:19`; `app/colaboradores/services/uniformes.py:249`
- Gestão de campo partilha a casca e o recorte entre Meu dia, Postos e Pessoa. `app/templates/core/gestao_campo.html:6-14`; `app/core/views_gestao_campo.py:56,132,148,219`

**ESCRITORES**

- Pedido e primeiro passo em `pedir`, foto em `_gravar_foto`, estados e passos em `_passar`, catálogo em `salvar_peca`. `app/colaboradores/services/uniformes.py:103,109,164,197`
- A restrição de uma porta escritora para os três modelos está registrada. `app/core/portas.py:488-490`
- Atribuição de postos pela porta `_executar_supervisao`, com trava antes da alteração. `app/colaboradores/services/estrutura.py:295,317,347`

**PROVAS**

- Estados, repetição, recusa, permissões, recorte por posto, ordem, consultas e concorrência. `app/colaboradores/tests/test_uniformes.py:56,77,139,168,185,254,433,440,449`
- Nome, foto, confirmação pessoal, aviso após commit e concorrência. `app/colaboradores/tests/test_uniformes_pessoa.py:52,75,123,161,202,256`
- Navegador nas cascas. `app/colaboradores/tests/test_smoke_uniformes.py:111`; `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:117`; `app/core/tests/test_gestao_campo.py:673`
- Selos da porta escritora, juiz dos dias úteis e ordem de travas. `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:92`; `app/core/juizes.py:772`; `app/core/tests/test_medida_turno_do_par.py:375`; `app/chamados/tests/test_e1_v7_catracas.py:387`

**TESTES QUE CAEM com a mudança** [nao verificado]

- Se alargar a central, caem as provas de direito e recorte. Se alterar a ordem comum, cai a prova dos 500 pedidos. `app/colaboradores/tests/test_uniformes.py:168,201,270`
- Se trocar a confirmação pessoal pela entrega administrativa, cai a prova de preservação do autor e de `recebido_em`. `app/colaboradores/tests/test_uniformes_pessoa.py:161-178`
- Atenção ao orçamento existente do Meu dia, 48 consultas com fonte lavrada e 95 com leitura viva. A consulta adicional precisa caber. `app/core/tests/test_gestao_campo.py:632`
- Os testes antigos de GET/HEAD e recusa de POST continuam válidos. A proposta preserva seus contratos. Nenhum teste executado nesta leitura. `app/core/tests/test_gestao_campo.py:597-611` [nao verificado]

**Contrato de entrada**

- Novos endereços de lista e foto por GET, Pedir e Entreguei por POST com CSRF. Sessão pessoal, direito `gestao_campo`, carimbo do aplicativo e recorte relido no servidor. `app/core/views_gestao_campo.py:44,111-124`; `app/config/settings/base.py:59`
- Pedir recebe pessoa, peça, tamanho e motivo. Entreguei recebe o ID do pedido. Usuário, posto autorizado e estado vêm do servidor. `app/colaboradores/services/uniformes.py:75,143`

**Matriz de transições — cada linha é um RED proposto**

| Entrada | Resultado esperado |
|---|---|
| Pedir sem aberto | Pedido e um passo, autor supervisor. `uniformes.py:103` |
| Pedir com aberto no mesmo posto | Mesmo pedido e passo. `uniformes.py:90` |
| Pedir com aberto em outro posto | Mensagem da central, zero gravações. Anexo `x_1_aval.txt:17` |
| Pedido → Entreguei | Recusa do ato. `uniformes.py:159` |
| Separado → Entreguei | Entregue, um passo e um aviso. `uniformes.py:164-170` |
| Entregue → Entreguei | Já registrado, autor original preservado. `uniformes.py:156` |
| Recusado → Entreguei | Estado preservado, zero aviso. `uniformes.py:157` |
| Entregue → Recebi pelo titular | Confirmação pessoal, passo preservado. `uniformes.py:151-158` |
| Perdeu o posto antes do ato | 404, zero gravações. `estrutura.py:454` |

Padrões realizados: **Single Writer Principle**, **Policy Enforcement Point** e contador igual ao universo. `app/docs/GLOSSARIO.md:12,33`; `app/docs/LEIS-UI.md:12,23`

**Teto estimado, linhas acrescentadas**

- Produto: `services/uniformes.py` 80, `views_gestao_campo.py` 52, `views_uniformes.py` 8, `core/urls.py` 4, `gestao_campo.html` 6, `_gestao_campo_meu_dia.html` 3, novo parcial Uniformes 40. **193/200**. [nao verificado]
- Teste: novo `test_gestao_campo_uniformes.py` 160, `test_gestao_campo.py` 50, `test_uniformes_pessoa.py` 10. **220/220**. [nao verificado] [nao verificado]

## 9. Oito defeitos para plantar

1. Recortar pela ficha atual, vazando pedido de outro posto na lista e no número. `app/colaboradores/services/uniformes.py:67`
2. Abrir foto fora do recorte. `app/colaboradores/views_uniformes.py:243`
3. Entregar pedido alheio ou de posto perdido durante a espera. `app/colaboradores/services/estrutura.py:317,454`
4. Permitir Separar ou Recusar pelo modo campo. `app/colaboradores/services/uniformes.py:179,191`
5. Permitir Pedir para pessoa com ficha em posto alheio. `app/colaboradores/services/estrutura.py:462`
6. Ignorar vínculo do dia em posto alheio. `app/colaboradores/services/uniformes.py:86`
7. Dois toques produzirem dois passos ou dois avisos. `app/colaboradores/services/uniformes.py:146,156,168`
8. Retornar o username pessoal como autor na central. `app/colaboradores/services/uniformes.py:225-228`

## 10. PERGUNTAS

Zero. As decisões de produto estão no aval fornecido, itens (8) a (11). `x_1_aval.txt:16-19`

**Produção:** a sonda informa 79 colaboradores e 24 postos. Quantidade de pedidos, fotos, tempos de abertura e hash da cópia [nao verificado]. Nenhum arquivo alterado.

## 01/01 23:26 · sessao 97448b218e20 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: iniciar peca 1 e esclarecer a dependencia das pecas 2 e 3 | onde: app/docs/CORTES.md:3150

**a) Conferência por peça**

- **Peça 1 — verde. Segue.** Corrige os dois defeitos herdados, preservando o juiz e a porta de encerramento. app/ponto/services/geofence.py:258,420-462.
- **Peças 2 e 3 — divergência comum de VEZ.** O COBERTURA-BASE exige a cobertura antes de qualquer tela do supervisor no celular. A dispensa posterior alcança somente as telas de leitura. Os itens (4), (5), (8) e (9) introduzem gravação sem emendar expressamente essa dependência. app/docs/CORTES.md:3150,3624.
- A cobertura ainda consta como registrada na cópia. Basta Ronald esclarecer a dispensa para essas ações. A peça 1 segue independentemente. app/docs/BACKLOG.md:3088.

**b) LEIS-UI**

- Contadores, listas e ações devem compartilhar a mesma fonte. Botões aparecem somente quando podem agir. Ações acima de um segundo exigem feedback. app/docs/LEIS-UI.md:12-29,39-65.
- Validar pode usar a confirmação da casa, disponível nas duas cascas. Diálogo nativo é proibido. app/docs/LEIS-UI.md:87-93, app/templates/core/_dialogo.html:16-19.
- Preservar a volta ao Meu dia ou aos Postos, usando a autoridade existente de destino. app/templates/core/gestao_campo.html:15-16, app/docs/CORTES.md:1021.
- O mapa e os três botões pedidos são compatíveis com as leis de aparência. app/docs/LEIS-UI.md:203-228.

**c) Proibido**

- Peça 1 cabe sem migration, juiz novo ou versão do aplicativo. Os campos da batida e o juiz já existem. app/ponto/models.py:63-105, app/core/juizes.py:1230.
- Peça 2 cabe usando coordenadas existentes e `atualizar_posto`, que grava somente os campos recebidos. A trilha deve ser estrita, na mesma transação. app/colaboradores/models.py:265-271, app/colaboradores/services/estrutura.py:157-176, app/core/observ.py:94-110.
- Peça 3 cabe com os modelos existentes, modo próprio e recorte do supervisor. As portas da central permanecem fechadas à conta de campo. app/colaboradores/models.py:1181-1204, app/colaboradores/services/uniformes.py:38-43,60-105.
- Ambas as cascas já carregam o código de mapas. Leaflet também existe localmente. app/templates/base.html:88-89, app/templates/base_app.html:80-81, app/templates/ponto/bater_ponto_v2.html:6,138,237.
- Política de conteúdo efetivamente servida em produção e funcionamento no aparelho [nao verificado].

**d) Ordem das travas**

- Correta. O código já declara expressamente que Posto precede Colaborador. A ordem interna Colaborador → Disputa → Chamado → Pergunta continua válida. app/chamados/services/acoes_chamado.py:55-72, app/chamados/models.py:3264-3273.

**e) Encerramento GPS**

- Já coberto. A edição do posto dispara a reavaliação após o commit, pela porta existente de retratação, com trilha e recusas preservadas. A cura da peça 1 é suficiente em desenho. app/ponto/signals.py:331-346, app/ponto/services/geofence.py:420-462, app/chamados/reconciliador.py:562-602.

**f) VEZ, TETO e rito**

- Tetos e duas voltas conforme o aval fornecido. Merge e deploy no mesmo ato e comboio montado preservado. CLAUDE.md:269-281, .claude/skills/raias-e-pouso/SKILL.md:43-47.
- Observação: se houver alteração em `static/js` ou template base, o smoke de Ronald nas duas cascas antecede o pouso. .claude/skills/front-ui/SKILL.md:14-16.
- Posição real das vagas, SUPERVISOR-GRUDADO, c78, medidas de produção e registro local do aval novo [nao verificado].

## 01/01 23:24 · sessao 26d89968ef8f · ENTRADA-LOTE71-0101 · leitura · origem=Code

RESUMO: achado | proximo: IMPORT-TARDIO-PREMISSA-DO-TOPO, RED do import de topo em memória velha | onde: bin/import_tardio_contra_o_ar.py:64

A numeração do BACKLOG na tabela segue o anexo. Na cópia, as linhas estão uma posição antes, em `app/docs/BACKLOG.md:3018-3043`. Hash conferido pelo Git [nao verificado].

## Leitura dos instrumentos

- **3019 — DIETA.** Substituída e incorporada. As duas regras estão no wrapper e têm selo próprio. Medida anterior: 12/12, 20,5 mil caracteres por sed, pico de 142 mil, 173 sessões consumindo 695 MB. Pouso registrado em 13/12, 14:06. `bin/codex_pergunta.sh:970-971`, `bin/tests/test_codex_pergunta.sh:1456-1465`, `app/docs/RELATO.md:10271`.
- **3020 — MENOS-E-MAIS.** Item 1 pousado na validação do intervalo. Item 2 incorporado literalmente ao PRINCIPIO. Pouso conjunto registrado em 11/12, 18:56. `CLAUDE.md:179-184`, `app/docs/BACKLOG.md:3024`, `app/docs/RELATO.md:8945`.
- **3021 — ENTRADA.** Já contém caso de origem, estratificação, laço por classe, impacto, teto e revisão das obras vivas. Aplicação efetiva a todas elas [nao verificado]. `CLAUDE.md:46-49,222-233,255-291`.
- **3022 — CODEX-EFFORT.** Divergência ainda presente. Em 11/12, 18:35, foi pedido medium para sonda/censo. Hoje o wrapper envia high. Custo dessa diferença [nao medido]. Sonda mínima: comparar tempo e tokens da mesma pergunta nos dois esforços. Sem dano demonstrado, fecha a entrada independente. `bin/codex_pergunta.sh:1149,1159`, `app/docs/BACKLOG.md:3021`.
- **3023 — CANÁRIO.** Itens 1 e 3 tiveram medições em 12/12, às 01:21 e 09:38, com 39 e 195 chamadas, respectivamente, sem inválidas. Item 2, comparativo de até três voltas, resultado [nao verificado]. `app/docs/RELATO.md:9202,9287-9299`, `app/docs/BACKLOG.md:3022`.
- **3024 — UPDATE.** Rito permanente escrito. Registro de 26/12 informa 0.177.3 em uso e três selos restantes. Fumaça e reversão [nao verificado]. `app/docs/CORTES.md:1025`, `app/docs/RELATO.md:653`.
- **3028 — SELO-PERFORMANCE.** Pousado 13/12, 09:47. Erro anterior: 94 consultas contra 53. A fixture agora antecede o relógio congelado, com teste específico dessa propriedade. `app/core/tests/test_selo_performance.py:339-342,375-380`, `app/docs/BACKLOG.md:3027`.
- **3029 — SMOKE.** Pousado 13/12, 09:48. Antes, prazo de 30 ms e uma queda em 20.075 testes. Hoje o teste admite 5 segundos e verifica recolhimento da pane abaixo de 1 segundo. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:66-78,100-108`.
- **3035 — IMPORT.** Defeito vivo. Em 30/12, 10:40, 48/48 conferências verdes no c56u, embora a troca de arquivos quebrasse três memórias. O checador ignora imports de topo. Deve acusar essa classe. Um trem reprovado, exceção à moratória de ferramenta. `bin/import_tardio_contra_o_ar.py:15-18,64-81`, `app/docs/RELATO.md:30833-30836`, `app/docs/BACKLOG.md:3034,3445`.
- **3036 — MAPA.** A linha perdida em 30/12, 09:35, foi reposta. O selo continua ignorando `JUIZES['tela']`. Medida: uma linha perdida. Até autorização, regenerar e comparar byte a byte. Cruza PIRAMIDE pelo leitor `app/core/juizes.py`. ESMERIL reaberta exclusivamente para a receita de prova. Autoriza corrigir o selo de todas as famílias? `bin/tests/test_mapa_juizes.sh:26-43`, `app/core/juizes.py:756-773`, `app/docs/MAPA-JUIZES.md:174`, `app/docs/CORTES.md:5147-5162`.

Para esses instrumentos, pessoas/dias de 12/2026 e 01/2027 [nao medido]. Os caminhos citados operam sobre chamadas, arquivos e provas. A sonda correspondente é contar chamadas, falhas ou selos, conforme cada caso. Teto de zero voltas novas para entradas encerradas. `CLAUDE.md:259-283`.

## Produto

**3025 — INTERVALO.** Já faz. O mesmo juiz recusa o cadastro e alimenta a lista ao DP. Pouso em 13/12, 09:53. Saldo fechado em 01/01, 07:40, incluindo a fila de nove itens. Novo caso errado [nao verificado]. `app/escala/models.py:653-667,889-895`, `app/relatorios/pendencias.py:138-165`, `app/docs/BACKLOG.md:3024-3026`.

**3034 — SALDOS C60.** Complementos registrados, sem dano monetário próprio medido. `app/docs/BACKLOG.md:3033`.
- (1) O prazo vencido deixa de dar dono pelo juiz. A foto ainda imprime o prazo gravado. Exemplo de teste: 06/01/2027, 00:00, prazo 05/01; foto ainda diz "até 05/01". O corte manda a vencida ao DP pela manhã. PDF ainda tem coluna de 26 mm. Fechar entrada independente. `app/chamados/services/tarefa_do_dia.py:814-819`, `app/folha/portas_retencao.py:484-492`, `app/folha/views_retrato.py:502`, `app/docs/CORTES.md:4235-4239`.
- (2) Filtro de lado ainda seleciona a gaveta. Abrir nome em outra aba contorna o acionamento JavaScript. Caso em produção [nao medido]. Complemento da próxima intervenção na Folha/Resolver. `app/chamados/views_resolver.py:568`, `app/chamados/services/resolver.py:335`, `app/templates/folha/_gestao_lista.html:35`.
- (3) Parcial aprovada já deixa de virar falta. Consulta adicional e textos antigos permanecem. Medida da cura original em 30/12, 16:22: cinco pessoas, 887 minutos nas competências 10–12, nenhuma em 01. Medida das sobras [nao medido]. O texto de `app/ponto/views.py` cruza livro dos toques. `app/folha/export.py:132-146`, `app/relatorios/cartao_pela_celula.py:441-446`, `app/ponto/models.py:599`, `app/ponto/views.py:2873-2877`, `app/docs/CORTES.md:4210-4226`.

**3039 — GPS.** Continua registrado. Em 30/12, 08:46, 237 chamados vivos, quatro com todas as batidas dentro do posto atual. Chamado 40590: 29 de 29 dentro, deveria encerrar com trilha. A troca da pessoa ainda carece do evento. Cadastro antigo pode sobrescrever empresa, e o recálculo lê posto atual mesmo com posto efetivo na batida. Corrida de edição concorrente [nao verificado]. O estoque cabe em `reconciliar_geofence`. Cruza os leitores do juiz em `app/core/juizes.py:1230`, `app/api/views.py:2367` e `app/api/views_core.py:936`. `app/colaboradores/services/colaborador.py:169-178`, `app/ponto/services/geofence.py:433-451`, `app/ponto/signals.py:326-346`, `app/docs/CORTES.md:4074-4082,4156`. Teto próprio ainda por autorizar. Autoriza abrir GPS-REVE-NA-TROCA-DE-POSTO com a revisão e o estoque?

**3040 — QUADRO.** Corte de 30/12, 15:06, exige palavra individual. Registro sem prazo final. `app/docs/CORTES.md:4180-4182`.
- (1) Calendário móvel ainda corta: 30/12, tela 375 px, grade de 418 px. Cruza a gaveta da Resolver. Autoriza ajustar antes da abertura aos supervisores? `app/templates/chamados/partials/_resolver_pessoa.html:33-44`, `app/docs/BACKLOG.md:3593`.
- (2) Plano etapas 3 e 4 já no ar em 31/12, 10:15 e 10:18. 426 escalas, 204 com gente, 577 pessoas. Falta clique final. Teto original de uma volta cada cumprido conforme registro. `app/docs/BACKLOG.md:3040`, `app/escala/views.py:388-487`, `app/docs/CORTES.md:4201-4203`.
- (3) Cartões em lote conserva sua tela e job. Autoriza adequar a tela ao padrão? `app/templates/relatorios/espelho_lote.html:1-38`, `app/relatorios/models.py:81-145`.
- (4) Ausências ainda separadas. Cruza aparência nos templates de ausência. Autoriza unificar Absenteísmo, Atestados e Afastados? `app/templates/relatorios/index.html:170-200`, `app/docs/CORTES.md:4590`.
- (5) Relatórios ainda tem telas separadas. Espera validações da Resolver, Folha e Supervisores. Autoriza o desenho residual depois dessas validações? `app/templates/relatorios/index.html:150-210`, `app/docs/BACKLOG.md:3141`.
- (6) Regularização ainda expõe identificador de batida e lote. Espera POS-20 e CADEIA-DO-CONTRATO-20. Autoriza a adequação depois da cadeia? `app/templates/chamados/regularizacao_editar.html:46-75`, `app/docs/BACKLOG.md:1326`.
- (7) Tela do colaborador: quatro defeitos no smoke de 22/12, 23:34. Uma volta, depois da TELA-DO-COLAB-NAVEGADOR-V2 nos arquivos comuns. Autoriza a volta visual? `app/docs/BACKLOG.md:2747`. Cruzamento de leitura com PILULA em `app/static/css/hasner-ponto.css`, pelas duas cascas.
- (8) Lista de emojis pronta em 31/12, 10:57: 57 telas, 285 pontos, 71 arquivos. A troca acontece por tela, quando autorizada. Postos e ficha já têm destino na PILULA. `app/docs/BACKLOG.md:3047`, `app/docs/CORTES.md:4180,5122,5129`.

**3043 — ATESTADO.** Backend já oferece anexo pelo chamado visível e possui porta de upload. Botão do aplicativo nativo [nao verificado]. Medida específica [nao medido]. Registro sem construir até novo aval. Cruza livro dos toques e ESMERIL-V2 se mudar `app/api/views.py`. Autoriza oferecer diretamente o anexo quando se espera documento? `app/api/views.py:1045-1065,1155,3076-3133`, `app/docs/CORTES.md:4241`.

**3044 — ESCALA REPETIDA.** Wizard ainda salva sem aviso de duplicidade. Em 30/12, 15:07, 19 grupos, 41 escalas, 213 pessoas. Igualdade integral [nao verificado]. Cabe em aviso simples. Autoriza esse aviso após medir igualdade integral? `app/escala/views_wizard.py:124-160`, `app/escala/services/cadastro_tipo.py:392-423`, `app/docs/CORTES.md:4197`.

## Sondas mínimas, somente leitura

Para cada empresa `e` e competência `(m,a)=(12,2026),(1,2027)`, obter `i,f=janela_competencia(e,m,a)`. Contar no conjunto `P` de pares distintos pessoa/data `len({p[0] for p in P}),len(P)`. `app/folha/export.py:51-55`. Todas as contagens abaixo [nao medido].

- **3025:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),trabalha=True,escala_geradora__isnull=False)`. Para cada célula, consultar `escala_geradora.tipo_escala.violacoes_intervalo_piso_legal()` e selecionar o piso violado no dia da semana. Exposição à validação. `app/escala/models.py:889-895,1978-1996`.
- **3034(1):** `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).values_list('linhas',flat=True)`. Selecionar `(l['colab'],r['data'])` em `l['tarefas_retencao']` quando `r['acao']['prazo_documento']` antecede hoje e `tarefa_do_dia(colab,data,agora)` já não publica esse prazo. `app/folha/models.py:451-464`, `app/chamados/services/tarefa_do_dia.py:1317-1328`.
- **3034(2):** `PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`. Selecionar pares com `pergunta_viva(p,agora=agora)` e `chamados_por_lado(agora).get(chamado_que_lista(p))=='cobrar'`. Provar omissão na gaveta pelo navegador. `app/chamados/models.py:3051-3077`, `app/chamados/juizes.py:963`, `app/chamados/services/resolver.py:42-56`.
- **3034(3):** `Ausencia.objects.filter(colaborador__empresa=e,status='aprovada',tipo__in=('atraso','saida_antecipada'),data__lte=f)`. Expandir `datas_no_periodo(aus,i,f)`, selecionar `parcial_sem_falta(aus,d,e)`. A frequência da consulta adicional requer medição da tela. `app/ponto/models.py:775-790,840`, `app/folha/export.py:67-73,144-146`.
- **3039:** `ChamadoColaborador.objects.filter(colaborador__empresa=e,subcategoria='gps_fora_geofence',status_local__in=VIVOS)`. Usar `reavaliar_chamados_geofence(qs,aplicar=False)` e recuperar os `batida_id` por `ocorrencias_do_chamado`. Contar pares de `Batida.colaborador_id` e data local de `timestamp` dentro da janela. Separadamente, `HistoricoVinculo.objects.filter(colaborador__empresa=e,tipo='posto',data__range=(i,f)).values_list('colaborador_id','data').distinct()`. A corrida de edição exige reprodução concorrente. `app/chamados/models.py:52-81`, `app/ponto/models.py:28-29,94-105`, `app/colaboradores/models.py:550-589`.
- **3043:** `Ausencia.objects.filter(colaborador__empresa=e,data__lte=f,status='aguardando_documento').filter(Q(documento='')|Q(documento__isnull=True))`. Excluir as ausências cujos IDs aparecem em `chamados_visiveis_colab(c).filter(modulo_origem='ausencia_colab')`, pelo `contexto_json['ausencia_id']`. Expandir `dias_da_ausencia(tipo,data,data_fim,i,f)`. Mede falta de oferta no servidor. `app/ponto/models.py:771-815,835-838`, `app/ponto/turnos.py:3056-3070`, `app/chamados/services/janela_colab.py:56-76`.
- **3044:** Agrupar `TipoEscala` por todos os campos concretos, excluindo `id,codigo,descricao,template_nome,apelido`, mais `blocos_ciclo.values_list('dia_ciclo','hora_inicio','hora_fim').order_by('dia_ciclo','hora_inicio','hora_fim')`. Selecionar IDs de grupos com mais de uma escala. Para todos os pares pessoa/data da janela, contar os de `vinculos_dos_dias(pares)` cujo `tipo_escala_id` integra esses grupos. `app/escala/models.py:103-268,1130-1136,1801-1823`, `app/escala/alimentacao.py:352-360`.
- **3040:** A contagem de usuários afetados por aparência ou quebra de layout [nao verificado]. Sonda mínima de navegador a 375, 1366 e 1920 px, pelos casos e portas citados. Teto novo [nao verificado]. Nenhum dos ajustes de tela autoriza gravação de escala, vínculo, competência exportada ou migration. `CLAUDE.md:193-196`.

## Fecho

| BACKLOG do anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 3019 | DIETA a/b | JA FAZ | Wrapper e selo vigentes | `bin/codex_pergunta.sh:970` |
| 3020 | 1 | JA FAZ | Validação e lista ao DP | `app/docs/BACKLOG.md:3024` |
| 3020 | 2 | JA FAZ | Princípio incorporado | `CLAUDE.md:179` |
| 3021 | ENTRADA, inclusive 6 | JA FAZ | Perguntas e revisão escritas | `CLAUDE.md:255-291` |
| 3022 | Effort | FECHAR | Divergência sem dano medido | `bin/codex_pergunta.sh:1159` |
| 3023 | 1 | JA FAZ | Sonda medida | `app/docs/RELATO.md:9202` |
| 3023 | 2 | FECHAR | Comparativo sem resultado comprovado | `app/docs/BACKLOG.md:3022` |
| 3023 | 3 | JA FAZ | Conferente medido | `app/docs/RELATO.md:9299` |
| 3024 | Update | JA FAZ | Versão em uso, saldo de rito | `app/docs/RELATO.md:653` |
| 3025 | Intervalo | JA FAZ | Guarda pousada | `app/escala/models.py:653` |
| 3028 | Performance | JA FAZ | Relógio controlado | `app/core/tests/test_selo_performance.py:375` |
| 3029 | Smoke | JA FAZ | Prazo corrigido | `app/core/tests/test_smoke_feriado_chromium_encerramento.py:66` |
| 3034 | 1 | FECHAR | Vencimento já destinado ao DP pela manhã | `app/docs/CORTES.md:4237` |
| 3034 | 2 | FECHAR | Complemento futuro, dano não medido | `app/docs/BACKLOG.md:3033` |
| 3034 | 3 | FATIA DE livro dos toques | Texto em arquivo comum, demais sobras registradas | `app/ponto/views.py:2873` |
| 3035 | Import | OBRA | Selo cego reprovou um trem | `bin/import_tardio_contra_o_ar.py:64` |
| 3036 | Mapa | ESPERA PALAVRA | ESMERIL liberada somente para receita | `app/docs/CORTES.md:5147` |
| 3039 | GPS | ESPERA PALAVRA | Revisão automática separada e registrada | `app/docs/CORTES.md:4156` |
| 3040 | 1 Calendário | ESPERA PALAVRA | Corte exige autorização individual | `app/docs/CORTES.md:4180` |
| 3040 | 2 Plano | JA FAZ | Dois passos no ar | `app/docs/BACKLOG.md:3040` |
| 3040 | 3 Cartões | ESPERA PALAVRA | Tela registrada | `app/docs/BACKLOG.md:3045` |
| 3040 | 4 Ausências | ESPERA PALAVRA | Unificação registrada | `app/docs/CORTES.md:4590` |
| 3040 | 5 Relatórios | ESPERA PALAVRA | Espera três validações | `app/docs/BACKLOG.md:3141` |
| 3040 | 6 Regularizar | ESPERA PALAVRA | Espera cadeia e aval | `app/docs/BACKLOG.md:1326` |
| 3040 | 7 Colaborador | ESPERA PALAVRA | Quatro defeitos, autorização pendente | `app/docs/BACKLOG.md:2747` |
| 3040 | 8 Emojis | JA FAZ | Lista entregue, cura por tela autorizada | `app/docs/BACKLOG.md:3047` |
| 3043 | Anexo | ESPERA PALAVRA | Registro expresso sem construir | `app/docs/CORTES.md:4241` |
| 3044 | Escala repetida | ESPERA PALAVRA | Medir igualdade integral primeiro | `app/docs/CORTES.md:4197` |

## Pedido do construtor — IMPORT-TARDIO-PREMISSA-DO-TOPO

**CASO-DE-ORIGEM** — 30/12/2026, c56u, 10:40, 48 conferências verdes apesar da incompatibilidade entre disco e memória. Detectar a classe que deixou escapar. `app/docs/RELATO.md:30833-30836`.
**ARQUIVOS** — `bin/import_tardio_contra_o_ar.py`, `bin/tests/test_import_tardio_contra_o_ar.sh`.
**decisoes** — Corrigir a análise e a premissa de import de topo alcançado por carregamento tardio. Preservar o caso histórico. Pouso próprio pela L-105. `app/docs/LEIS.md:133-135`.
**RED** — Em cópia, módulo novo carregado tarde importa no topo símbolo ausente do módulo já carregado. Exigir vermelho. Hoje `_tardios()` só coleta imports internos a funções. `bin/import_tardio_contra_o_ar.py:64-81`.
**leitores** — Selo de host e montagem de comboio. `bin/tests/test_import_tardio_contra_o_ar.sh:23-44`, `app/docs/CORTES.md:4123`.
**escritores** — Checador emite diagnóstico e código de retorno. `bin/import_tardio_contra_o_ar.py:215-222`.
**perguntas de lei (número)** — Zero novas. L-005, L-105, L-107, L-123. `app/docs/LEIS.md:63,133-146`.
**PROIBIDO** — Alterar produto, deploy, regra de pouso, lista de exceções, motor, competência, escala, vínculo ou migration. [nao verificado]
**TETO** — Uma volta proposta. RED, mutantes e verificador antes do pouso. Se exceder, aplicar ENTRADA-DE-OBRA (5). `CLAUDE.md:277-283`. [nao verificado]

## 01/01 23:22 · sessao b6fca3b61ee1 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: quatro pontos de interpolação relatados [nao verificado] | proximo: revisar o escape contextual e os testes de segurança | onde: app/templates/ponto/fila_justificativas.html:68 [nao verificado]

- **A.** Verificar a codificação do parâmetro `status` antes de inseri-lo em JavaScript. [nao verificado]
- **B.** Verificar o tratamento de nomes nas três telas indicadas e substituir inserções de texto em `innerHTML` por `textContent`, quando aplicável. [nao verificado]
- Para valores estruturados em JavaScript, considerar `json_script`. [nao verificado]

A leitura do repositório não foi realizada. Permissões, entradas de dados, ocorrências adicionais, testes existentes e critérios de ENTRADA-DE-OBRA permanecem [nao verificado]. [nao verificado]

_3262 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
