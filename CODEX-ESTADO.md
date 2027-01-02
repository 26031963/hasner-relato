# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 07:07** · publicado em **02/01/2027 07:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 07:07 · sessao 4894948dbdc5 · ENTRADA-LOTE92-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3130-3148

O anexo físico não estava disponível. Usei o conteúdo fornecido e localizei as dez linhas pelos nomes no BACKLOG da cópia. A identidade Git do commit ficou [nao verificado]. [nao verificado]

**Regra comum:** abaixo de 10 pessoas, sem dinheiro exportado errado, cabe lista ao DP ou aviso. Dependência de juiz em obra vira fatia da dona. Sem teto, não abre. [CLAUDE.md:255-283; app/docs/LEIS.md:124; app/docs/CORTES.md:1208]

**Sondas propostas, nenhuma executada:** para dezembro e janeiro, usar respectivamente os intervalos civis `[01/12/2026,01/01/2027)` e `[01/01/2027,01/02/2027)`. Para fatos de folha, selecionar pela competência retornada por `competencia_do_fato(colaborador,dia)`. [app/ponto/services/fechamento.py:2015-2022]
A função de contagem usada abaixo é `C(S) = (len({p for p,d in S}), len({d for p,d in S}), len(set(S)))`, correspondendo a pessoas, datas distintas e pessoa-dias.

### 3129 — TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA

- **JA FAZ.** Pousada 27/12 às 15:30. No teste de 23/12, B muda 13:00 para 13:15 e A tenta salvar o nome pela tela velha. A recebe recusa e 13:15 permanece. O wizard envia a marca e o escritor compara sob trava. POST legado sem marca ainda é admitido, com produtor real [nao verificado]. Impacto [nao medido]. Teto adicional zero, dado de escala exige `!`. [app/docs/BACKLOG.md:3124; app/escala/views_wizard.py:134-141; app/escala/services/cadastro_tipo.py:370-405; app/escala/tests/test_wizard_views.py:188-255]
- Sonda de exposição, pois a recusa não deixa histórico próprio: `C(CelulaDia.objects.filter(data__gte=a,data__lt=b,escala_geradora__isnull=False).values_list('colaborador_id','data'))`. Mede universo, não conflitos. [app/escala/models.py:1978-1992]

### 3136 — EVENTO-PRESO-PELA-CONVERSA

- **Principal — JA FAZ.** Pousado 28/12 às 23:48. Fila de 699 para 162, classe medida de 494 eventos/10 pessoas. O teste de 03/12 às 23h e 04/12 às 15h cobre retenção pelo relógio, baixa e reemissão após decisão. Teto de uma volta consumido. Cruza PILHA-DA-BATIDA. [app/docs/BACKLOG.md:3130; app/chamados/reconciliador.py:1837-1846; app/chamados/models.py:4050-4088; app/chamados/tests/test_evento_preso_pela_conversa.py:13-45]
- **Vigia — FECHAR.** `absolvidos_sem_evento` ainda pode acusar falta de evento quando a conversa justifica sua baixa. Caso individual, dia e hora [nao verificado]. Se medido, pertence à PIRAMIDE/PILHA, pelos juízes de turno e conversa. Teto novo zero. [app/chamados/reconciliador.py:1298-1307,1604-1614; app/ponto/supra_juiz.py:719-815]
- **Cobrança órfã — LISTA AO DP.** Em 28/12, uma pessoa com 120 eventos, o mais antigo com 21 dias. A retenção pela cobrança continua prevista. Existe fila própria. [app/docs/BACKLOG.md:3130; app/ponto/supra_juiz.py:679-716; app/escala/services/regeneracao.py:158-198]
- **Teste origem própria + destino cruzado — FECHAR.** Existem testes dos dois ramos isolados. Dano da combinação [nao medido]. Sem volta exclusiva. [app/chamados/tests/test_evento_preso_pela_conversa.py:111-151] [nao verificado]
- Sonda do vigia: `from chamados import reconciliador as r` e `from ponto.supra_juiz import perguntas_que_seguram_csf`. `C({(ch.colaborador_id,x[0]) for ch in r._chamados_de_turno_vivos().iterator() if (x:=r._absolvido_pela_celula(ch)) and a<=x[0]<b and not r.eventos_pendentes().filter(celula_id=x[1].pk).exists() and perguntas_que_seguram_csf(ch)})`. [app/chamados/reconciliador.py:1321-1339,1604-1614]
- Sonda das órfãs: `C({(x['colaborador_id'],x['data_turno']) for x in fila_de_orfas() if a<=x['data_turno']<b})`, usando `escala.services.regeneracao.fila_de_orfas`. Eventos por par: `r.eventos_pendentes().filter(colaborador_id=p,data=d).count()`. Histórico das baixas antigas [nao medido]. [app/escala/models.py:2158-2167; app/chamados/reconciliador.py:1540-1542]

### 3137 — HORA-ESCRITA-LE-O-MES

- **Principal — JA FAZ.** Em 28/12 às 15:22, pouso com zero oferta viva errada. Antes, 283 notas/133 pessoas, quatro ofertas em três chamados. `24/12: 07:00` era 12:07, agora é 07:00. Cruza CENTRAL-F5 e PIRAMIDE. Teto consumido. [app/docs/BACKLOG.md:3131; app/chamados/services/declaracao_texto.py:30-41,166-173,680-683; app/chamados/juizes.py:92-144]
- **Duas batidas gravadas — LISTA AO DP.** Saídas às 12:08, entradas declaradas às 08:00, registros 188125 e 188126. Dia exato e situação atual [nao verificado]. A porta de retratação humana existe. Exportada exige `!`. [app/docs/BACKLOG.md:3131; app/ponto/views.py:3545-3554; CLAUDE.md:194-196]
- **Algarismos arábico-índicos — FECHAR.** Ainda possível pela porta. Exemplo sintético de 24/12, `٠٧:٠٠` pode resultar em 12:07 em vez de 07:00. Em 28/12, zero ocorrência em 21.808 mensagens. [app/chamados/services/declaracao_texto.py:168-173,330,460-466; app/chamados/services/disputa_emissao.py:1616-1634; app/docs/CORTES.md:3278; app/docs/BACKLOG.md:3131]
- **Duas saídas no turno — LISTA AO DP.** Continua escolhendo pela proximidade. Exemplo sintético, saídas previstas às 12:00 e 17:00, declaração 16:50 pode escolher a segunda quando a intenção era a primeira. Medidos cinco de 77 em 28/12, dois abertos de agosto, competência 09/2026 entregue, com guarda de recusa. Caso dezembro/janeiro [nao verificado]. [app/chamados/services/declaracao_texto.py:155-164,680-696; app/docs/BACKLOG.md:3131]
- Sonda das notas: `Q=FollowupChamado.objects.filter(autor_tipo='colaborador',conteudo__startswith='[Declaracao de horario]').select_related('chamado__colaborador')`. Usar `dia_do_fato(f.chamado)` e `dt=chamados.services.declaracao_texto`. Para cada nota, normalizar dígitos com `unicodedata.decimal`, comparar `dt._RE_NOTA_DECLARACAO.fullmatch(texto_normalizado)['hora']` com `dt.extrair_hora(f.conteudo)`. Contar os pares divergentes por `C`. Separar as notas com dígitos normalizados. [app/chamados/models.py:1892-1910; app/chamados/services/declaracao_texto.py:25-41,168-173]
- Sonda das duas saídas: para cada nota canônica, obter `dt._marcos_faltantes(f.chamado.colaborador,dia_do_fato(f.chamado).isoformat())[1]`, selecionar marcos do tipo e dia da nota, contar pares quando há mais de um candidato e `_casar_hora` devolve marco. Mede ambiguidade, intenção [nao verificado]. [app/chamados/services/declaracao_texto.py:91-164,680-685]
- Conferência dos registros conhecidos: `Batida.objects.filter(pk__in=(188125,188126)).values('colaborador_id','timestamp','tipo','retratada_em','pergunta_origem__data_evento')`. Para a classe inteira, cruzar notas divergentes de entrada com batidas `tipo='S'`, origem no mesmo chamado e dia, hora igual à leitura antiga. [app/ponto/models.py:27-70; app/chamados/models.py:3051-3076,4337]

### 3140 — FOLHA-FOTO-MAIS-VEZES

- **JA FAZ, absorvida por RETRATO-POR-EVENTO.** Corte de 29/12 registrava sem construir. Liberada em 30/12, pousada 31/12 às 05:01. Caso de origem: foto 07:57, resolução 09:20 deve aparecer até 09:35. Consumidor a cada cinco minutos, atualiza linhas afetadas. Teto de duas voltas mais terceira curta já autorizado. Cruzamento PILHA-DA-BATIDA. Conferência de duração e atraso prevista para 03/01, resultado [nao verificado]. [app/docs/CORTES.md:3848,4311-4327,4560; app/docs/BACKLOG.md:2848; app/folha/management/commands/lavrar_retrato_folha.py:72-136]
- Sonda: `RetratoFolha.objects.filter(mes=m,ano=y).select_related('empresa')`. Comparar `f.linhas` com `montar_linhas(f.empresa,m,y,agora=t,hoje=timezone.localdate(t))`, indexando por `colab` e comparando `status,motivo,datas`. Contar pessoas divergentes e `C` sobre a união das datas divergentes. Medir tempo com `monotonic()`. Histórico de atraso perdido entre fotografias [nao medido]. [app/folha/models.py:449-465; app/folha/retrato_folha.py:1436-1530]

### 3146 — PERGUNTA-CHEGOU-E-VIU-DEPOIS

- **Cinco estados — ESPERA PALAVRA.** O texto e as horas já aparecem na Gestão de campo e Resolver. O sinal consolidado falta. Corte de 25/12 às 21:30 manda registrar sem construir, sem prazo de soltura. Cruzamento GESTAO-DE-CAMPO-CELULAR e CENTRAL-F5/supervisor escolhido. Impacto específico [nao medido]. **Ronald autoriza construir agora os cinco estados por pessoa?** [app/docs/CORTES.md:2175-2186; app/core/views_gestao_campo.py:189-201; app/templates/chamados/resolver.html:126]
- **Selo de produtores — FECHAR.** Continua cego à chamada pelo módulo importado. Nenhum produtor real conhecido no registro de 25/12. Dano [nao medido]. Sonda mínima estática, sem pessoa-dia associável. [app/chamados/tests/test_pergunta_chegou_e_viu.py:492-506; app/docs/BACKLOG.md:3140]
- **Disputa fechada — JA FAZ.** A API inclui a pergunta viva no histórico, fora das pendentes, e registra chegada apenas para pendentes. A porta do admin já permite resolver. Tela Android [nao verificado]. Cruza PIRAMIDE e vigia do AEJ. [app/chamados/services/pergunta_no_app.py:119-132; app/api/views.py:2504-2506,2568; app/chamados/services/vigia_fio.py:754-776]
- **Linha órfã — FECHAR.** A corrida de exclusão continua possível entre leitura e inserção. Modelo sem restrição de FK. Nenhum produtor real conhecido, nenhuma tela mostra. Dia/hora/número [nao verificado]. [app/chamados/services/pergunta_no_aparelho.py:47-52; app/chamados/models.py:5641; app/docs/BACKLOG.md:3140]
- **Impasse no UPDATE — FECHAR.** Continua sem ordem explícita. Possível erro no log, resposta preservada. Incidência [nao medido]. Teto adicional zero para os três resíduos, migration/FK exige `!` e novo aval. [app/chamados/services/pergunta_no_aparelho.py:34-38,55-56; app/docs/CORTES.md:2254-2263]
- Sonda dos estados: `Q=PerguntaDisputa.objects.filter(disputa__colaborador__empresa=e,data_evento__range=janela_fechamento(m,y,e),conversa=False)`. `V=perguntas_vivas_em_lote(Q,agora=t)`, `P={p.pk for p in particao_do_app(V)['pendentes']}`, `A=PerguntaNoAparelho.objects.in_bulk([p.pk for p in Q],field_name='pergunta_id')`. Classificar por `DecisaoPergunta.composta(p).validada_em`, `pergunta_respondida(...)`, presença em `P`, `A` e `A[p.pk].viu_em`. Contar `C({(p.colaborador_id,p.data_evento) ...})` por classe. Pendente sem chegada exige definição do sinal. [app/chamados/models.py:3030-3063,5184-5197,5637-5643; app/ponto/janelas.py:66; app/chamados/juizes.py:1772,2722-2737]
- Disputa fechada: nos mesmos `V`, contar pares com `p.disputa.fechada_em is not None`, `espera_o_texto_do_colaborador(p)`, `p.pk not in P` e `p.pk not in A`. Órfãs: `PerguntaNoAparelho.objects.filter(chegou_em__year=y,chegou_em__month=m).exclude(pergunta_id__in=PerguntaDisputa.objects.values('pk')).count()`. Pessoa-dia da órfã irrecuperável. Impasse exige log de erro, sem coluna correspondente no modelo. [app/chamados/services/fio.py:266-279; app/chamados/models.py:5641-5643]

### 3150 — HOLERITE-EMPRESA-HISTORICA-SEM-CADASTRO

- **FECHAR.** Em 29/12, duas das sete empresas sem pessoas cadastradas e zero dos 1.699 holerites nelas. O trecho citado na linha 85-91 não existe nesta cópia, cuja porta termina na linha 50. A guarda do titular existe na porta própria. A proteção dos arquivos pertence à ESCOPO-POR-BASE, fato de produção atual [nao verificado]. Teto novo zero. [app/docs/BACKLOG.md:3144; app/core/media_protegida.py:8-50; app/holerite/views.py:1209-1221; app/docs/CORTES.md:3799]
- Sonda: `Holerite.objects.filter(competencia_mes=m,competencia_ano=y,empresa_folha__isnull=False).exclude(empresa_folha_id__in=Colaborador.objects.values('empresa_id'))`. Contar documentos e `C` pelos pares `colaborador_id` e data civil de `publicado_em`. Dia trabalhado não é campo do documento. [app/holerite/models.py:103-123; app/colaboradores/models.py:323]

### 3152–3154 — CONTAS

Corte CONTAS-POR-SETOR-E-ALIAS de 29/12 manda registrar os três pedidos sem construir. Não fixa prazo de soltura. As peças A/B pousaram em 30/12 às 13:14 e a virada depende do sim do Ronald. O universo informado era de 32 contas, sem impacto em minutos de folha, em 29/12 às 16:50. Teto autorizado para estes três pedidos: zero. [app/docs/CORTES.md:3952,3968,3971-3974; app/docs/BACKLOG.md:2961; app/docs/LEIS.md:876]

- **3152 — ESPERA PALAVRA.** Já existe revogação de sessões, mas a tela oferece último acesso, e Encerrar refere-se à cobertura. Exemplo de uma sessão aberta que deveria aparecer e poder ser encerrada [nao verificado]. Cruza ESCOPO-POR-BASE, em `views_contas_setores.py`. **Ronald autoriza mostrar sessões ativas e oferecer Encerrar?** [app/core/views.py:35-47; app/core/views_contas_setores.py:123-132,520-525; app/core/credenciais.py:386-389]
- **3153 — ESPERA PALAVRA.** Login atual verifica senha e condições da conta, sem o segundo fator pedido no caminho lido. Entrada concreta de integral em dezembro/janeiro [nao verificado]. **Ronald autoriza o segundo fator exclusivamente nas contas integrais?** [app/api/login_helpers.py:137-173; app/core/views_contas_setores.py:273; app/docs/CORTES.md:3968]
- **3154 — ESPERA PALAVRA.** `RevisaoContas` guarda contador de concorrência. Data de revisão periódica e autor não estão nesse modelo. Incidência de revisão vencida [nao medido]. **Ronald autoriza o registro da conferência a cada 90 dias?** [app/colaboradores/models.py:819-825; app/docs/CORTES.md:3968]
- Sonda comum: `E=core.views_contas_setores._equipe().filter(is_active=True)` e `L=LogAuditoria.objects.filter(modelo='User',acao='login',usuario_id=F('objeto_id'),usuario_id__in=E.values('pk'),criado_em__date__gte=a,criado_em__date__lt=b)`. Contar contas/dias. Para pessoas, resolver a ligação no instante do acesso por `LigacaoConta.objects.filter(usuario_id=log.usuario_id,inicio__lte=log.criado_em).filter(Q(fim__isnull=True)|Q(fim__gt=log.criado_em))`. Contar `C` pelos colaboradores ligados. Para integrais, restringir E a `is_superuser=True`. Histórico de mudança de perfil [nao verificado]. [app/core/models.py:349-379; app/colaboradores/models.py:672-697; app/core/views_contas_setores.py:123-132]
- Sessões atuais podem ser contadas por `Session.objects.filter(expire_date__gte=t)`, decodificando o identificador do usuário como faz a porta existente. Sessões passadas e revisão de 90 dias não são recuperáveis por essa consulta. Para os dois pedidos, a sonda de acessos acima mede apenas exposição. [app/core/views.py:35-47; app/colaboradores/models.py:819-825]

### 3606 — CENTRAL-ABRE-FILA

- **Arquivado contado como Registro — FECHAR.** Ainda possível pelo filtro direto. Exemplo sintético: um arquivado resulta em Registro 1, em vez de Arquivado 1. Porta normal de Arquivados abre gaveta própria. Dano real [nao medido]. [app/chamados/services/painel.py:350-361,488-509; app/templates/chamados/painel_gestao.html:364-367]
- **Duas leituras — FECHAR.** Exemplo sintético de 31/12 às 12:00, encerramento às 12:00:01 pode deixar pílula 1 e lista 0 até a atualização seguinte de 120 segundos. Ocorrência real [nao medido]. Se comprovada, fatia da CENTRAL-F5. [app/chamados/services/painel.py:251,258-259,331-349,490-497; app/templates/chamados/painel_gestao.html:324-325]
- **Bytes, rolagem e altura — FECHAR como entrada independente.** São três lacunas de prova. Contextos fixos, medição do fim da lista e altura sem todas as variações. Dano real [nao medido]. Ficam na fila da CENTRAL-F5, conforme corte vigente até 03/01 às 21h, sem abrir volta exclusiva. [app/chamados/tests/test_central_filtro.py:16-59,121-139; app/docs/CORTES.md:4936-4940]
- Sonda dos dois primeiros: `B=montar_qs_filtrado(leve=True).filter(status_local__in=COBRANCA)` e `P=particionar_verbos(qs_vivos(_base=B))['mapa']`. Consultar `ChamadoColaborador` por IDs de P cujo verbo é `arquivado` e estado em `COBRANCA`; depois consultar IDs cujo verbo é `validar`, `decidir` ou `cobrar` e estado já em `TERMINAIS`. Contar `C` pela data de `criado_em`. A segunda consulta mede a corrida naquela passada. Para os três testes, sonda mínima no navegador com os contextos reais, `scrollHeight`, `innerHeight` e altura a 1920/1366. [app/chamados/models.py:52-105; app/chamados/services/verbos.py:30-62; app/chamados/tests/test_central_filtro.py:128-156]

### Fecho

| Linha anexo | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 3129 | Tela velha | JA FAZ | Marca protege alteração concorrente | app/docs/BACKLOG.md:3124 |
| 3136 | Baixa do evento | JA FAZ | Pousada, fila caiu | app/docs/BACKLOG.md:3130 |
| 3136 | Vigia | FECHAR | Falso positivo possível, sem medida | app/chamados/reconciliador.py:1604 |
| 3136 | Órfã | LISTA AO DP | Uma pessoa, fila existente | app/escala/services/regeneracao.py:158 |
| 3136 | Teste combinado | FECHAR | Dano sem prova | app/chamados/tests/test_evento_preso_pela_conversa.py:111 |
| 3137 | Leitura da hora | JA FAZ | Nota inteira reconhecida | app/chamados/services/declaracao_texto.py:30 |
| 3137 | Batidas erradas | LISTA AO DP | Dois registros indevidos | app/docs/BACKLOG.md:3131 |
| 3137 | Unicode | FECHAR | Zero ocorrências medidas | app/docs/BACKLOG.md:3131 |
| 3137 | Duas saídas | LISTA AO DP | Casos abertos em competência entregue | app/docs/BACKLOG.md:3131 |
| 3140 | Foto | JA FAZ | Absorvida pelo retrato por evento | app/docs/BACKLOG.md:2848 |
| 3146 | Cinco estados | ESPERA PALAVRA | Registro sem construção | app/docs/CORTES.md:2186 |
| 3146 | Selo | FECHAR | Produtor real sem prova | app/docs/BACKLOG.md:3140 |
| 3146 | Disputa fechada | JA FAZ | Histórico e porta do admin | app/api/views.py:2504 |
| 3146 | Órfã | FECHAR | Sem produtor conhecido | app/docs/BACKLOG.md:3140 |
| 3146 | Impasse | FECHAR | Incidência sem medida | app/chamados/services/pergunta_no_aparelho.py:55 |
| 3150 | Holerite | FECHAR | Zero documentos atingidos | app/docs/BACKLOG.md:3144 |
| 3152 | Sessões | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3153 | Segundo fator | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3154 | Revisão periódica | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3606 | Arquivado | FECHAR | Sem caso medido | app/chamados/services/painel.py:509 |
| 3606 | Corrida | FECHAR | Sem ocorrência medida | app/chamados/services/painel.py:490 |
| 3606 | Bytes | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:16 |
| 3606 | Rolagem | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:128 |
| 3606 | Altura | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:135 |

**Nenhuma obra independente abre.** Os casos medidos cabem nas portas existentes, os demais carecem de prova ou aguardam a palavra do Ronald. Nenhum pedido de construtor autorizado. [CLAUDE.md:260-283; app/docs/CORTES.md:2186,3968,4936-4940]

## 02/01 07:06 · sessao 72d04d8662f5 · ENTRADA-LOTE90-0201 · leitura · origem=Code

RESUMO: achado | proximo: E4B-MUTANTES-ANCORA-VELHA, reancorar os dois mutantes | onde: app/chamados/tests/e4b_c7_mutantes.py:249

O arquivo x_1_linhas.md não estava na pasta. Usei o anexo fornecido; a confirmação independente do hash ficou [nao verificado].
**Regra comum:** medir pela fonte, separar cadastro de estrutura, incorporar à dona existente e limitar o teto. Encerramentos têm teto zero. CLAUDE.md:193,255-283; app/docs/LEIS.md:59-61,124.
**Sondas propostas, não executadas:** para cada `(m,a)` em `[(12,2026),(1,2027)]`, contar pessoas distintas e pares pessoa/dia dentro de `janela_fechamento(m,a,colaborador.empresa)`, respeitando o corte da empresa. Chamarei essa contagem de `N(pares)`. app/ponto/janelas.py:62-70; app/colaboradores/models.py:323. Exemplos abaixo são hipotéticos, salvo os números históricos do anexo.

### Leitura das dez linhas

**2413 — Premissa morta.** Continua registrada, sem construção autorizada. Comp 11: 54/1.740 chamados vivos, 48 de turno aberto em 31 pessoas, seis de filhos vivos. Fora: 20+4+1. app/docs/BACKLOG.md:2412.
- Turno: 02/12, 18h, último turno encerrado sem célula pode deixar uma cobrança aberta, quando deveria deixar zero. Emissão condicionada à transição e à célula. app/ponto/nucleo.py:40-97.
- Filhos: 03/12, 09h, último filho encerrado por caminho sem o sinal pode deixar um pai aberto, quando deveria deixar zero. app/chamados/signals.py:386-403. Incidência atual [nao medido].
- Ambos têm a porta comum; cruzam PIRAMIDE e VARREDURA-VIRA-EVENTO. Sonda: `ChamadoColaborador.objects.filter(status_local__in=VIVOS).exclude(colaborador_id__in=eventos_pendentes().values('colaborador_id'))`; selecionar `fato_da_classe(ch.modulo_origem,ch.subcategoria)` em `('turno_aberto','filhos_vivos')`, reproduzir os vetos do vigia e contar `N((ch.colaborador_id,dia_do_fato(ch,fortes=True)))`. app/chamados/management/commands/reconciliar_chamados.py:60-110; app/chamados/models.py:41-83.
- **ESPERA PALAVRA.** Nota Ronald de 27/11 20:50, somente registro. Literal em CORTES.md e prazo de soltura [nao verificado]. Autoriza medir e corrigir os dois ganchos em uma volta cada? app/docs/BACKLOG.md:1725,2412.

**2540 — Rótulos C11.** Pousado. O ícone lê o veredito que já considera cobertura, rejeição, folga e feriado. Cruza PILULA, calendário e precedência. app/ponto/services/dia_decidido.py:400-432; app/ponto/services/espelho.py:317-347; app/colaboradores/services/calendario.py:967-1004.
- 19/11 10:3x: Folga→Feriado 928 (832 sem batida); None→Folga 358 (356 com batida); None→Feriado 38; Folga→None 105. Erros zero em 56.362 dias. Pessoas [nao medido]. app/docs/BACKLOG.md:2535.
- Exemplos: 25/12 07h, um feriado recebe Feriado; 22/12 08h, uma folga julgada recebe Folga; 25/12 08h, feriado sem marca recebe Feriado; 23/12 17h, um dia julgado trabalhado fica sem ícone de folga. Todos correspondem à regra atual. app/ponto/services/dia_decidido.py:207-218,400-432.
- Sonda: para cada pessoa e janela, `espelho_do_colab(c,timezone.localdate(agora),ini,fim,agora=agora,periodo_exato=True)['dias']`; `N((c.pk,d['data']))` quando `(d['classe_dia'] or {}).get('tipo') != (d['veredito_dia'] if d['veredito_dia'] in ('folga','feriado') else None)`. app/ponto/services/espelho.py:1293-1329,1422-1425.

**2548 — Mutantes.** Dois defeitos vivos na bateria. Às 09h de 02/01, em execução hipotética, cada âncora teria zero ocorrências; o esperado é uma. A execução termina em ValueError antes da prova. app/chamados/tests/e4b_c7_mutantes.py:42,231-256,347-370.
- Cartório passou a ler `_ata_agora.ata`; outbox passou a consultar perguntas. Em 20/12, 55/55 mutantes com âncora morreram. Segundo achado de 28/12. A perda da certificação é demonstrável pelo código. app/ponto/services/cartorio.py:2204-2209; app/chamados/reconciliador.py:1842-1845; app/docs/BACKLOG.md:2543.
- Sonda mínima: contar ocorrências das duas âncoras nas fontes carregadas por `fontes_mutadas`. Incidência pessoa/dia inaplicável à bateria. O50 fechada pelo corte de 23/12, liberando o arquivo. Teto uma volta, sem arquivo produtivo compartilhado ou `!`. app/docs/CORTES.md:1612-1617.

**2636 — Raiz da disputa.** F0 e F1 prontos como levantamento, absorvidos na RAIZ. Em 11/11 02:31, três sítios em duas funções e três eleitores divergentes. Pessoas/dias [nao medido]. app/docs/BACKLOG.md:2631,2656.
- F1: 04/12 08h, motivo novo com duas disputas encerradas em 01/12 e 03/12 pode criar uma terceira; a regra manda reabrir a segunda. O eleitor administrativo já escolhe a mais recente, mas a emissão segue outro caminho. app/chamados/services/fio.py:199-211; app/chamados/services/disputa_emissao.py:580-645; app/docs/CORTES.md:983.
- F2: uma emissão às 08h pode deixar uma disputa aberta com zero perguntas. Sonda `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__isnull=True)`; contar pelo colaborador e `dia_do_fato(d.chamado,fortes=True)`. app/chamados/services/disputa_emissao.py:365-389,773-787; app/chamados/models.py:1961-2009.
- F1, exposição potencial: `PerguntaDisputa.objects.filter(disputa__fechada_em__isnull=False,chamado_destino__isnull=False).values('chamado_destino_id','colaborador_id','data_evento','disputa_id')`; agrupar chamados com pelo menos duas disputas distintas e aplicar N. Ocorrência de motivo novo [nao verificado]. app/chamados/models.py:3030-3077.
- **ESPERA PALAVRA**, cruza PIRAMIDE e CENTRAL pelo fio. Cortes de 14/11 e 20/11 mandam registrar; soltura após F5 e aval próprio. Autoriza construir F1 com a matriz conferida, teto proposto de uma volta? app/docs/CORTES.md:923,983.

**2670 — Relavra de dez pessoas da comp 11.** Fechada. Em 25/11 10:07, oito movimentaram valores, duas já tinham sido relavradas às 09:25; repetição 10/10 sem movimento. A comp 09/10 ficou com hash igual. app/docs/BACKLOG.md:2665.
- Hoje a porta real recalcula o mensal e lavra o dia no mesmo caminho. Exemplo: 22/12 15h, grade com 480 minutos realizados deve refletir 480 no mensal e no dia pago. Divergência atual [nao medido]. Cruza O280 e fechamento; nova aplicação dependeria do aval de dinheiro aplicável. app/ponto/services/fechamento.py:1339-1364,1461-1507; app/docs/CORTES.md:1522-1530.
- Sonda mensal: `R=recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)`; comparar `minutos_previstos,minutos_realizados` de R com `FechamentoMensal.objects.filter(mes=m,ano=a)`, por `colaborador_id`. app/ponto/services/fechamento.py:654-680; app/ponto/models.py:455-472.
- Sonda diária: para cada `pk,x` em `R.items()`, `ab,pr,re=por_dia_da_grade(grade_do_fechamento(x))`; contar N dos `DiaPago.objects.filter(colaborador_id=pk,mes=m,ano=a,versao='motor',tipo='dia')` com previsto ou realizado divergente de `pr.get(d.data,0)` ou `re.get(d.data,0)`. A atribuição à classe histórica exclusiva permanece [nao verificado]. app/ponto/models.py:341-378; app/ponto/services/dia_pago.py:386-417; app/folha/export.py:390-400.

**2774 — BO C6.** Itens 1, 2 e 4 pousados em 20/12, com API, PDF, SLA e manual lendo a fonte. Exemplo: 22/12 09h, um chamado `em_analise` aparece como Em apuração. Correspondência individual dos três achados originais [nao verificado]. app/docs/BACKLOG.md:2769; app/chamados/services/verbos.py:114-119; app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-172.
- Item 3, alcance zero: fecha. Descrição específica e consulta correspondente [nao verificado]. Item 5, guarda de Reabrir pousada 20/12 05:49; 720 logins potencialmente alcançavam a porta, zero usos gravados em 179. Às 09h de 22/12, uma tentativa sem autorização recebe recusa, conforme a regra. app/docs/BACKLOG.md:2769; app/chamados/views.py:1614-1619.
- Sonda de ocorrências gravadas: `FollowupChamado.objects.filter(conteudo__startswith='[Reabertura do questionario - ').select_related('chamado')`; N por chamado.colaborador_id e data local de criado_em. Acesso sem registro [nao verificado]. app/chamados/models.py:1892-1909; app/chamados/views.py:1692. Cruza supervisor/CENTRAL.

**2775 — BO RF2.** Obra fechada em 21/12. Permanecem resíduos sem medida atual. Teto zero nas saídas simples. app/docs/BACKLOG.md:2770.
- (1) Estado desconhecido ainda vira Encerrado. Exemplo 22/12 10h, um estado inválido deveria aparecer desconhecido. Sonda `C.objects.exclude(status_local__in=[k for k,_ in C.STATUS_CHOICES])`, sendo C `ChamadoColaborador`; N pelo juiz do fato. FECHAR sem caso comprovado. app/chamados/services/verbos.py:162-167; app/chamados/models.py:42-67.
- (2) SLA ainda omite de quem espera resposta. Exemplo 22/12 12h, última resposta DP em 21/12 10h: 26h, faltando nomear a resposta. Sonda `FollowupChamado.objects.filter(autor_tipo='sistema',conteudo__startswith='⚠️ SLA estourado — sem resposta há')`, N por chamado.colaborador_id e data local de criado_em. app/chamados/management/commands/alertar_chamados_sla.py:42-50; app/chamados/models.py:1892-1909.
- (3), (6), (7), (8) Associação individual, exemplo e consulta [nao verificado]. Manual e textos residuais existem; nenhum dano fornecido. app/templates/core/manual.html:203-208; app/templates/chamados/detalhe_local.html:392.
- (4) Seletor oferece movimentos recusados. Em 22/12 10h, um gestor comum vê Reabrir onde a porta recusa; deveria omitir. Sonda potencial `N((c.colaborador_id,dia_do_fato(c)) for c in C.objects.all() if any(not c.pode_transicionar(s,perfil='dp')[0] for s in ('em_analise','resolvido','fechado','aberto')))`. Exposição efetiva [nao medido]. Cruza CENTRAL/supervisor; só retomaria pela dona. app/templates/chamados/detalhe_local.html:367-375; app/chamados/models.py:134-140.
- (5) Já faz. 380 pessoas, 3.687 chamados históricos. Em 22/12 10h, uma pergunta aguardando titular aparece como Falta a sua resposta. Sonda por pessoa: `foto={}; qs=chamados_visiveis_colab(c,hoje=H,fotografia=foto)`; N de `(p.colaborador_id,p.data_evento)` das perguntas de `foto['perguntas_do_fio'].get(ch.pk,())` com `pergunta_viva(p,hoje=H)` e `espera_o_texto_do_colaborador(p)`. Mede classe exposta; divergência atual [nao verificado]. app/api/views.py:1119-1148; app/chamados/services/fio.py:252-279; app/chamados/models.py:3038-3061.
- (9) Dois relógios persistem. Em 31/12 23:59:59→01/01 00h, um silêncio vencido entre consultas pode entrar na segunda foto; deveria valer o primeiro instante. Sonda: diferença simétrica dos PKs de `qs_na_fila(agora=t1)` e `qs_na_fila(agora=t2)`, N pelo juiz do fato. Instantes reais [nao verificado]. app/chamados/management/commands/alertar_chamados_sla.py:25-29; app/chamados/services/painel.py:162-194.
- Corte 21/12 07:45 soltou RF2, opção b, texto pela projeção, uma volta e opus; cumprida. app/docs/CORTES.md:1212.

**2820 — O169.** Idade já não fecha cluster. Exemplo 01/12 08h02/08h04, duas órfãs e assinatura viva: em 17/12 o chamado continua vivo corretamente. O contador mede encerramento sem lastro, não identifica idade; mutante de idade existe. app/ponto/services/cluster_espurio.py:45-151; app/ponto/tests/test_o169_legado_encerrado_por_idade.py:222-225.
- Legado: três medidos em 10/11 09h17, dez legado e quatro admin excluídos. Porta de reabertura existe; v5 registrado como pousado. Ramo trancado ainda retorna PAROU_SEM_PORTA. Resíduo trancado atual [nao verificado]. Corte TRES-ITENS literal [nao verificado]. app/docs/BACKLOG.md:2815; app/docs/CORTES.md:877; app/docs/RELATO-ARQUIVO.md:46806; app/ponto/services/cluster_espurio.py:229-305.
- Sonda: `C.objects.filter(pk__in=contador_cluster_encerrado_sem_lastro()['pks'])`, N por `dia_do_fato(ch,fortes=True)`, estratificando `ch._dia_em_competencia_trancada()`. Cruzamento PIRAMIDE. Eventual escrita em exportada exige `!`. app/ponto/services/cluster_espurio.py:90-151; CLAUDE.md:193-196.

**2835 — Sombra.** Erro ainda possível: espera da trava de 31/12 23h59 até 01/01 00h01, carimbo 20261231 e base 2027-01-01; cobertura pode recusar uma base que deveria aceitar. Sonda mínima com esses relógios e `cobre(carimbo,ini,fim,hoje=date(2027,1,1))`. Incidência [nao medido]; sem modelo de espera da trava. app/core/sombra_cobertura.py:32-45; bin/sombra.sh:83,199,427,573.
- Absorvida em SOMBRA-CARIMBO-MENTE, aguarda SONDA-SEM-GRANT; uma volta proposta. Observar moratória de ferramenta até sua soltura. app/docs/BACKLOG.md:2825,2829,3445; app/docs/CORTES.md:5157.

**2916 — TIPO V5.** Dois helpers ainda consultam relógio próprio. Em 20/12 23h59→21/12 00h01, um caso exclusivo da comp 12 pode resultar zero pela troca de janela; deveria permanecer um. Incidência [nao medido]. app/ponto/management/commands/tripwire_celulas.py:85,249,362,380,391.
- Sonda por empresa e competência: `P=set(Colaborador.objects.filter(empresa=e).values_list('pk',flat=True)); i,f=janela_fechamento(m,a,e)`; N de `{(p,d) for p,d,*_ in fn(i,f)[0] if p in P}` para cada `fn` em `(medir_pausa_faltando,medir_sobra_com_tipo_trocado)`. app/ponto/management/commands/tripwire_celulas.py:70-115,201-300.
- Vigia: turno 20/12 22h→21/12 06h10, uma saída órfã lavrada na ata do dia 20 pode ser perdida pela busca civil. O produtor usa as duas atribuições. Sonda: `V=set(censo(m,a)['casos'])`; confrontar cada borda posicionável de `turnos_do_colab(c,i,f)` com `sobras_da_ata` das células dos dias vizinhos, consultadas por `CelulaDia.objects.filter(colaborador=c,data__range=(i-um,f+um))`, casar `batida_id`, contar N das bordas ausentes de V. Legado sem ID [nao verificado]. app/ponto/services/vigia_pareador_celula.py:76-116; app/escala/services/leitor_celula.py:254-278; app/escala/utils.py:1986-2012.
- **ESPERA PALAVRA**, dívida DIA/PIRAMIDE, turno. Cortes congelam a sobra na grade. Autoriza medir e corrigir o vigia junto à dívida da sobra, em uma volta? app/docs/BACKLOG.md:2899; app/docs/CORTES.md:3691-3700,3750.

### Fecho

| Linha anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2413 | Turno | ESPERA PALAVRA | Registro sem construção | app/docs/BACKLOG.md:2412 |
| 2413 | Filhos | ESPERA PALAVRA | Mesmo corte | app/docs/BACKLOG.md:2412 |
| 2540 | Folga→Feriado | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | None→Folga | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | None→Feriado | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | Folga→None | JA FAZ | Ícone retirado pelo veredito | app/ponto/services/dia_decidido.py:207 |
| 2548 | Cartório | OBRA | Âncora inválida interrompe a prova | app/chamados/tests/e4b_c7_mutantes.py:249 |
| 2548 | Outbox | OBRA | Segunda âncora inválida | app/chamados/tests/e4b_c7_mutantes.py:231 |
| 2636 | F0 | FATIA DE RAIZ | Levantamento já incorporado | app/docs/BACKLOG.md:2656 |
| 2636 | F1 | ESPERA PALAVRA | Aval próprio após F5 | app/docs/CORTES.md:983 |
| 2636 | F2 | ESPERA PALAVRA | Cópia estacionada | app/docs/CORTES.md:923 |
| 2670 | Relavra | JA FAZ | Aplicação encerrada e repetição zerada | app/docs/BACKLOG.md:2665 |
| 2774 | 1 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 2 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 3 | FECHAR | Alcance zero | app/docs/BACKLOG.md:2769 |
| 2774 | 4 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 5 | JA FAZ | Guarda presente | app/chamados/views.py:1614 |
| 2775 | 1 | FECHAR | Sem caso medido | app/chamados/services/verbos.py:166 |
| 2775 | 2 | FECHAR | Aviso simples, alcance desconhecido | app/chamados/management/commands/alertar_chamados_sla.py:42 |
| 2775 | 3 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 4 | FECHAR | Exposição real não medida | app/templates/chamados/detalhe_local.html:367 |
| 2775 | 5 | JA FAZ | Espera do titular na API | app/api/views.py:1148 |
| 2775 | 6 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 7 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 8 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 9 | FECHAR | Incidência não medida | app/chamados/services/painel.py:192 |
| 2820 | Idade e contador | JA FAZ | Lastro governa fechamento | app/ponto/services/cluster_espurio.py:90 |
| 2820 | Legado | JA FAZ | Porta presente, sem resíduo comprovado | app/ponto/services/cluster_espurio.py:229 |
| 2835 | Relógio | FATIA DE SOMBRA-CARIMBO-MENTE | Mesmos arquivos e causa | app/docs/BACKLOG.md:2829 |
| 2916 | Relógio 1 | FECHAR | Nenhuma incidência demonstrada | app/ponto/management/commands/tripwire_celulas.py:85 |
| 2916 | Relógio 2 | FECHAR | Nenhuma incidência demonstrada | app/ponto/management/commands/tripwire_celulas.py:249 |
| 2916 | Dia civil | ESPERA PALAVRA | Dívida da sobra congelada | app/docs/CORTES.md:3750 |

### Pedido do construtor — E4B-MUTANTES-ANCORA-VELHA

**CASO-DE-ORIGEM** — 20/12 e 28/12, dois mutantes com âncora obsoleta. app/docs/BACKLOG.md:2543.
**ARQUIVOS** — app/chamados/tests/e4b_c7_mutantes.py.
**decisoes** — Reancorar ambos na fonte atual, preservando a intenção de cada mutação. app/ponto/services/cartorio.py:2204; app/chamados/reconciliador.py:1842.
**RED** — Prova selecionada exige uma ocorrência por âncora; hoje encontra zero e lança ValueError. Depois, controles verdes e mutantes mortos. app/chamados/tests/e4b_c7_mutantes.py:347-370.
**leitores** — Executor dos mutantes. app/chamados/tests/e4b_c7_mutantes.py:339-383.
**escritores** — Nenhum produtivo. app/chamados/tests/e4b_c7_mutantes.py:249.
**perguntas de lei** — 0. Lei da origem e da prova existente. app/docs/LEIS.md:59-61.
**PROIBIDO** — Alterar produto, enfraquecer a asserção, suprimir mutantes ou tocar dinheiro, escala e vínculo. CLAUDE.md:193-196.
**TETO** — Uma volta proposta. CLAUDE.md:277-282.

## 02/01 07:06 · sessao c8bd231281f9 · ENTRADA-LOTE91-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3099

O anexo está no pedido. Na cópia, as dez linhas recuaram cinco posições. A confirmação independente do hash ficou [nao verificado].

**Regra comum:** nenhuma entrada independente passou pelas cinco perguntas. Teto de novas obras: 0 voltas. Alterações em motor, competência exportada, escala ou vínculo exigem `!`. Fato de cadastro segue ao DP. CLAUDE.md:202-205,255-283; app/docs/LEIS.md:124.

**Medidas e sondas somente leitura** — para cada `(a,m)` em `[(2026,12),(2027,1)]`, `J(c)=janela_fechamento(m,a,c.empresa)` e `N(P)=(len({p for p,d in P}),len(set(P)))`, sendo P os pares pessoa/dia. app/ponto/janelas.py:66-70. Resultados atuais [nao medido].
- **3085:** 26/12, 21:39: zero internos expostos; contador corrigido em 40 pessoas. Antes, 410 pessoas alcançavam internos. Sonda `N({(c.pk,d) for c in Colaborador.objects.filter(usuario__isnull=False) for d in chamados_do_colab(c).filter(modulo_origem__in=MODULOS_INTERNOS,criado_em__date__range=J(c)).dates('criado_em','day')})`. Conta exposição atual pelo leitor real. app/docs/BACKLOG.md:3080; app/docs/CORTES.md:2418; app/chamados/services/janela_colab.py:49; app/chamados/models.py:52-82.
- **3086:** 25/12, 15:23, texto correto em 57/57 pessoas. Caso do corte: entrada 06h, saída 12h, botão **Volta do intervalo**; entrada 06h, toque 06h05, pergunta antes de enviar. Avisos de 45 perguntas mostra 20, 40, 45. Sonda `N({(c.pk,d) for c in Colaborador.objects.all() for d in Batida.objects.filter(colaborador=c,canal='pwa',timestamp__date__range=J(c)).dates('timestamp','day')})`. Para Avisos, `consulta_do_app(c)['pendentes']`, recortando `data_evento` por J(c). Exposição, cliques históricos [nao verificado]. app/docs/CORTES.md:2066-2075; app/ponto/models.py:27-53; app/chamados/models.py:3051-3061.
- **3104:** em 25/12, 315 Decidir sem ação e 156 esperando colaborador. Em 30/12, 08:46, chamado 40541 com 33 batidas, 24 dentro. Sonda `q=qs_vivos(); v=particionar_verbos(q)['mapa']; D=dias_do_fato(q); N({(c.colaborador_id,D[c.pk]) for c in q if v[c.pk]=='decidir' and D.get(c.pk) and (competencia_do_chamado(c).ano,competencia_do_chamado(c).mes)==(a,m) and tarefa_do_dia(c.colaborador,D[c.pk],agora)['fio']==r})`, separando `r='nada'` e `r='colab'`. app/docs/CORTES.md:2130,4084; app/chamados/services/verbos.py:30; app/chamados/juizes.py:197,2678.
- **3104/3105:** `N(CasoResolverLavrado.objects.filter(competencia_ano=a,competencia_mes=m,folha_paga=False,motivo=r,dia__isnull=False).values_list('colaborador_id','dia'))` para cada motivo. Conferir HE pela função `itens_sem_decisao(e,m,a,limite=e.limite_decisao_he_min,so_acima=True,leitura_curta=True)`, que devolve pessoa:data:minutos. Em 25/12: 875 consultas/0,6s, 1.587 dias HE; GPS 224 pessoas/9s; perguntas 5s, lista 23–25s. Tempos atuais [nao medido]. app/chamados/models.py:5652-5676; app/ponto/services/gestao_he.py:412-465; app/docs/BACKLOG.md:3100.
- **3107/3108:** 581 pessoas em 25/12, 18:41; 52/52 recortes conferidos. Sonda `N({(x['colab'],d) for R in RetratoFolha.objects.filter(ano=a,mes=m).values_list('linhas',flat=True) for x in R for d in x.get('datas',[])})`. Rescisões: `N(ExportacaoRescisaoParticipante.objects.filter(ano=a,mes=m,substituido_por__isnull=True).values_list('colaborador_id','data_demissao'))`. Prazo, tipo de aviso e falha visual [nao medido]. app/docs/CORTES.md:2139; app/docs/BACKLOG.md:3101; app/folha/models.py:270-285,389-455.
- **3113/3114:** 553 pessoas, 216 postos, 25/12, 19:28. Por dia civil `d` dos meses pedidos, formar P com `LigacaoConta.objects.filter(especie='campo',inicio__date__lte=d).filter(Q(fim__isnull=True)|Q(fim__date__gt=d)).values_list('colaborador_id',flat=True)` e aplicar N(P). Mede contas expostas; gestos, foco e avisos perdidos [nao medido]. app/docs/CORTES.md:2157; app/colaboradores/models.py:672-685.
- **3121/3123:** três suítes derrubadas em 27/12 pelo item 18; demais falhas individuais em produção [nao verificado]. Sonda de exposição Situacional `N(CelulaDia.objects.filter(data__year=a,data__month=m).values_list('colaborador_id','data'))`. Para Férias, `N(Ausencia.objects.filter(data__year=a,data__month=m,agendamento_ferias__isnull=False).values_list('colaborador_id','data'))`. Falha de navegador exige reprodução controlada; contagem histórica de gestos [nao verificado]. app/docs/BACKLOG.md:3116,3118; app/escala/models.py:1978-1982; app/ponto/models.py:774-781,827.
- **Cortes pendentes:** as esperas abaixo são sem data de liberação. O prazo de 26/12, 18:58, era a dispensa de rito. Limpeza da Central exige outra palavra; F4 já permite medir e corrigir velocidade dentro de uma volta. app/docs/CORTES.md:2146-2147,2168-2169,3801,3912-3913,4055. Exemplos datados de erro **hoje**, além das medidas históricas acima, [nao verificado].

| Linha do anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 3085 | Sigilo e GET | JA FAZ | Universo exclui internos; GET monta mensagens antes do carimbo. | app/chamados/services/janela_colab.py:49; app/chamados/views_arquivar.py:219; app/chamados/views.py:418; app/api/views.py:1126,1188; app/docs/BACKLOG.md:3077,3080 |
| 3086 | Botão, última batida, pergunta, Avisos | JA FAZ | Quatro entregas pousadas; pergunta não bloqueia pela L-030. | app/core/views.py:255; app/ponto/services/tela_de_bater.py:17-52; app/templates/ponto/bater_ponto_v2.html:350-382; app/chamados/views.py:683; app/docs/LEIS.md:78 |
| 3104 | GPS individual | ESPERA PALAVRA | Hoje recusa uma e aceita restantes. Autoriza decisão individual? | app/chamados/services/acoes_chamado.py:398-428; app/docs/CORTES.md:4084-4085 |
| 3104 | Etapa 2, botões | JA FAZ | Gaveta utiliza portas existentes de resolução. | app/chamados/services/resolver_caso.py:450-495 |
| 3104 | 315 Decidir sem ação | ESPERA PALAVRA | Autoriza tratar divergências confirmadas na Pirâmide dos Juízes? | app/chamados/juizes.py:197; app/docs/CORTES.md:2130 |
| 3104 | 156 esperando colaborador | ESPERA PALAVRA | Autoriza alinhar Decidir ao juiz onde a divergência persistir? | app/chamados/services/tarefa_do_dia.py:1317; app/docs/CORTES.md:2130 |
| 3104 | Mais, seleção, cobrança, trilha | JA FAZ | Absorvidos pela F5 e pela lista. | app/docs/BACKLOG.md:3125; app/docs/CORTES.md:3062-3070 |
| 3104 | GPS ausente | ESPERA PALAVRA | Autoriza completar a porta de decisão antes da troca? | app/chamados/catalogo/natureza.py:72-76; app/docs/CORTES.md:2370 |
| 3104 | Cobrar duas vezes | JA FAZ | Reserva sob trava impede envio duplicado. | app/chamados/views_cobrar.py:65-151 |
| 3104 | Etapa 3(a) | JA FAZ | Pílula Resolver abre pela Central com contexto. | app/templates/chamados/painel_gestao.html:594-615 |
| 3104 | Etapa 3(b) | JA FAZ | Folha abre caso da pessoa na Resolver. | app/templates/folha/_gestao_lista.html:35 |
| 3104 | Etapa 3(c) | ESPERA PALAVRA | Botão saiu. Autoriza retirar rota antiga na limpeza? | app/chamados/urls.py:28; app/docs/CORTES.md:4873-4884 |
| 3104 | Etapa 3(d) | ESPERA PALAVRA | Equipe abre Histórico. Autoriza sete dias e contagem por assunto? | app/core/atos_de_gestao.py:703-745; app/docs/CORTES.md:4884 |
| 3104 | Etapa 3(e) | ESPERA PALAVRA | Autoriza pousar a permissão da Resolver após seu teste? | app/docs/CORTES.md:3908-3920 |
| 3104 | Responder robusto e aviso | FECHAR | Callback pode falhar após commit; ocorrência real não medida. | app/chamados/services/fio.py:1298-1311,1351 |
| 3104 | Ordem das travas | FECHAR | Ordem divergente; bloqueio real não medido. Reabertura exige `!`. | app/escala/services/propositor.py:730-767; app/colaboradores/services/vinculo.py:510-520; app/ponto/portas/celula.py:275-301 |
| 3104 | HE, minutos e motivo da saída | ESPERA PALAVRA | Autoriza reler minutos sob trava e informar a causa? | app/chamados/services/resolver_he.py:101-165; app/docs/CORTES.md:2585-2593 |
| 3104 | Teste de sigilo pela gaveta | FECHAR | Guarda existente e testada pelo fio; dano não demonstrado. | app/chamados/services/fio.py:1298-1300; app/docs/BACKLOG.md:3099 |
| 3104 | Símbolos de espera | ESPERA PALAVRA | Autoriza símbolo da Resolver e da gaveta comum? | app/templates/core/_drawer_generico.html:29; app/docs/CORTES.md:2719 |
| 3104 | Limpeza, itens 1–4 do mapa | ESPERA PALAVRA | Autoriza construir a limpeza na ordem registrada? | app/docs/CORTES.md:3912-3913,4055 |
| 3105 | 1 | JA FAZ | F4 usa leitura curta da HE, evitando cadastro individual. | app/ponto/services/gestao_he.py:448-465 |
| 3105 | 2 | FATIA DE CENTRAL-DE-ACAO-LISTA-F4 | História GPS ainda custa; cruza geofence e juiz do dia. | app/ponto/services/geofence.py:344-401; app/chamados/juizes.py:197-235 |
| 3105 | 3 | FATIA DE CENTRAL-DE-ACAO-LISTA-F4 | Tabela absorveu leitura; medir velocidade restante dentro do teto. | app/chamados/services/resolver_lavrado.py:122-150; app/docs/CORTES.md:3801 |
| 3105 | 4 | JA FAZ | Preserva posto e praça escolhidos sem casos. | app/chamados/services/resolver.py:117-150 |
| 3105 | 5 | JA FAZ | Texto diz distância do posto; teste com 405 metros. | app/chamados/services/resolver_caso.py:198; app/chamados/tests/test_resolver_decide.py:623 |
| 3105 | 6 | JA FAZ | HE sem leitura recebe indicação própria. | app/chamados/views_resolver.py:230-303 |
| 3105 | 7 | JA FAZ | Teste verifica a dica Aberto em. | app/chamados/tests/test_resolver.py:573-577 |
| 3105 | 8 | JA FAZ | Indicador de espera e data sem envio por dígito. | app/templates/chamados/_js_resolver.html:120-139,228-243 |
| 3105 | 9 | JA FAZ | Finalmente desfaz a marca de folha paga. | app/chamados/tests/test_resolver.py:264-269 |
| 3107 | Desligar, prévia, TXT | JA FAZ | Rescisão pousou parcialmente pela UI-RESCISAO-V2 em 30/12. | app/docs/BACKLOG.md:1546; app/folha/views_rescisao.py:197-223 |
| 3107 | Prazo e tipo de aviso | ESPERA PALAVRA | Autoriza prazo do artigo 477 e tipo de aviso? | app/docs/CORTES.md:3804 |
| 3107 | Fechar e reabrir mês | ESPERA PALAVRA | Autoriza incluir fechamento e reabertura mensal? | app/docs/CORTES.md:3093 |
| 3107 | Conferência contra mês anterior | ESPERA PALAVRA | Autoriza conferência geral contra a competência anterior? | app/docs/CORTES.md:2147 |
| 3107 | Troca no menu | JA FAZ | Folha tornou-se o caminho do menu em 29/12. | app/docs/BACKLOG.md:3132; app/templates/base.html:140-145 |
| 3108 | 1 | JA FAZ | PDF absorveu o vocabulário da Folha. | app/folha/views_retrato.py:446-476 |
| 3108 | 2 | JA FAZ | Filtro Dias agora fica visível e removível. | app/templates/folha/_gestao_barra.html:8 |
| 3108 | 3 | JA FAZ | Barra responsiva comprovada por teste de 500px. Cruza PÍLULA. | app/templates/core/_barra_gestao.html:64-68; app/folha/tests/test_smoke_gestao_folha.py:1127-1154 |
| 3113 | Gestão pelo endereço antigo | ESPERA PALAVRA | Autoriza liberar os quadros administrativos pelo celular? | app/core/views_supervisao_campo.py:95-98; app/docs/CORTES.md:2168,4008 |
| 3114 | 1 | JA FAZ | Releitura concorrente protegida; falha residual sem dano medido. | app/templates/core/partials/_supervisores_script.html:246-265,732-737 |
| 3114 | 2 | FECHAR | Busca exclui desligados; falta de teste sem dano. | app/core/views_supervisao_campo.py:211-225 |
| 3114 | 3 | JA FAZ | Arraste de pessoa inelegível desabilitado. | app/templates/core/partials/_supervisores_script.html:506-519 |
| 3114 | 4 | FECHAR | Fluxo de inclusão mudou; perda de foco não medida. | app/templates/core/partials/_supervisores_script.html:417-425,464-468 |
| 3114 | 5 | JA FAZ | Barra preserva app=1. | app/core/views_painel_campo.py:36-65 |
| 3114 | 6 | FECHAR | Duplicação sem dano; cruza gaveta do posto da PÍLULA. | app/templates/colaboradores/partials/_gaveta_posto_script.html:14-23 |
| 3114 | 7 | JA FAZ | Gaveta fecha quando supervisor desaparece. | app/core/views_painel_campo.py:163-170 |
| 3114 | 8 | JA FAZ | Seletor antigo substituído por habilitação com confirmação. | app/templates/core/partials/_supervisores_script.html:407-413 |
| 3114 | 9 | FECHAR | Supervisor já habilitado fica fora da busca de inclusão. | app/core/views_supervisao_campo.py:211-225 |
| 3114 | 10 | FECHAR | Data da ligação não exibida; dano não demonstrado. | app/templates/core/partials/_supervisor_gaveta.html:4 |
| 3114 | 11 | JA FAZ | Arraste de texto externo ignorado. | app/templates/core/partials/_supervisores_script.html:506-545 |
| 3114 | 12 | JA FAZ | Fluxo antigo substituído por confirmação de habilitação. | app/templates/core/partials/_supervisores_script.html:407-425 |
| 3114 | 13 | FECHAR | Releitura ainda pode fechar inclusão; ocorrência real não medida. | app/templates/core/partials/_supervisores_script.html:271-288,732-737 |
| 3121 | 1 | FECHAR | Outra forma de chamada admitida; caso concreto atual não provado. | app/core/tests/test_selo_smoke_processo.py:1478-1483 |
| 3121 | 2 | FECHAR | Distinção HTTP/carga incompleta; sem dano de produto. | app/pautas/tests/test_smoke_clique_pauta_escrever.py:48-66,158-164 |
| 3121 | 3 | FECHAR | Resposta artificial limitada a GET e recursos fixos. | app/core/tests/smoke_feriado_chromium.js:300-335 |
| 3121 | 4 | FECHAR | Teste já distingue grupos de erros; saldo sem dano. | app/core/tests/test_smoke_chromium.py:188-198 |
| 3121 | 5 | JA FAZ | Navegador lançado tarde recolhido. | app/core/tests/smoke_processo.py:20-60,158-176 |
| 3121 | 6 | FECHAR | Esperas internas presentes; falha concreta não provada. | app/escala/tests/test_smoke_clique_wizard_preview.py:82-91 |
| 3121 | 7 | FECHAR | JavaScript fora do censo; sem dano provado. | app/core/tests/test_selo_smoke_processo.py:1478-1483 |
| 3121 | 8 | FECHAR | Testes de troca existentes; saldo específico não demonstrado. | app/core/tests/test_smoke_feriado_chromium_encerramento.py:554-588 |
| 3121 | 9 | FECHAR | Comentários antigos sem efeito demonstrado. | app/core/tests/smoke_feriado_chromium.js:141-143 |
| 3121 | 10 | FECHAR | Ordem distinta de sinais sem falha real demonstrada. | app/core/tests/smoke_feriado_chromium.js:276-283 |
| 3121 | 11 | FECHAR | Contexto conferido; versão ultrapassada sem ocorrência demonstrada. | app/core/tests/smoke_feriado_chromium.js:83-101 |
| 3121 | 12 | FECHAR | Teste retém busca, sem provar chegada; dano não demonstrado. | app/pautas/tests/test_smoke_clique_pauta_escrever.py:202-204 |
| 3121 | 13 | FECHAR | Testa resultado final, falta etapa intermediária; sem dano. | app/escala/tests/test_smoke_clique_wizard_preview.py:205-210 |
| 3121 | 14 | FECHAR | Identidade do episódio c12 [nao verificado]. | app/docs/BACKLOG.md:3116 |
| 3121 | 15 | FECHAR | Janela curta permanece; falha concreta não demonstrada. | app/core/tests/smoke_feriado_chromium.js:64,149 |
| 3121 | 16 | FECHAR | Três testes citados, identidades [nao verificado]. | app/docs/BACKLOG.md:3116 |
| 3121 | 17 | FECHAR | Cadastro sujo em teste; dano de produção não demonstrado. | app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:309 |
| 3121 | 18 | JA FAZ | Teto proporcional, encerramento ampliado e resultado serializável. | app/core/tests/smoke_processo.py:138-151; app/core/runner_quarentena.py:70-95 |
| 3121 | 19 | FATIA DE PILULA-UMA-MEDIDA | Anexo registra cura c78; cópia conserva caminho anterior. | app/core/tests/test_smoke_supervisao_campo.py:141-162; app/colaboradores/tests/test_ficha_no_modelo.py:64 |
| 3123 | 1 | FECHAR | Órfão sujeito à L-111; retirada cruza gaveta protegida da PÍLULA. | app/templates/core/_drawer_generico.html:139-146; app/docs/LEIS.md:139; app/docs/CORTES.md:5134-5140 |
| 3123 | 2 | JA FAZ | Paginação Situacional e segunda troca de Férias têm testes. | app/core/tests/test_modelo_da_casa.py:132-157; app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:235-300 |
| 3123 | 3 | FECHAR | Contagem fixa de imagens permanece; dano não demonstrado. | app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:229-233 |
| 3123 | 4 | FECHAR | Comentário ultrapassado sem efeito na execução. | app/templates/ponto/partials/_troca_de_plantao.html:3 |

Nenhuma obra independente abre. Portanto, nenhum pedido de construtor. CLAUDE.md:255-283.

## 02/01 07:06 · sessao f95b24cb4b87 · ENTRADA-LOTE89-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3074

O erro de autoria na remarcação de férias permanece, mas já tem saída pela lista ao DP. Nenhuma entrada demonstrou condições para abrir obra independente. `app/docs/BACKLOG.md:3074`, `CLAUDE.md:261-283`.

**Base da leitura:** a linha 2653 do anexo passou para 2648. O arquivo `x_1_linhas.md` e os logs citados não estão disponíveis na cópia [nao verificado]. Usei o anexo recebido e os registros versionados. [nao verificado]

**Sondas comuns:** nas consultas abaixo, `S(P)` conta, para cada competência, `len(P)` pares distintos `(colaborador_id,data)` e `len({c for c,d in P})` pessoas distintas. A competência é determinada pelo fim de `janela_atual(d,colaborador.empresa)`, para 12/2026 e 01/2027. Janeiro é medido até 02/01. Campos e juiz em `app/colaboradores/models.py:46,285`, `app/ponto/janelas.py:66-75`. Resultados atuais [nao medido], inclusive a prova de falsos positivos e negativos exigida por `CLAUDE.md:263-269`.

### Leitura das dez linhas

**2012 — V-FASE-FILA-FIO-ADMIN-SEM-PORTA.** JA FAZ. Fechada em 17/12. C10 oferece o Plano de Folgas do vínculo daquele dia mesmo antes do piso. O vigia lê o dono publicado pela lista. Caso de teste 17/10/2026, 07:00–19:00, hoje aparece a porta que faltava. `app/escala/services/cadastro_realidade.py:1176-1183`, `app/chamados/services/vigia_fio.py:204-210`, `app/escala/tests/test_o261_v_fase_na_lista.py:210-245`.
B. Por empresa e competência, chamar `lista(empresas=[e.pk],hoje=h,agora=instante)` com `h=min(fim_da_competencia,hoje)`. `S({(v['colab_id'],date.fromisoformat(x['data'][:10])) for _,ls in dados['postos'] for v in ls for x in v['assinaturas'] if x['codigo']=='C10' and not x['aplicavel'] and x['dono_do_dia']=='CADASTRO' and not x.get('url_folga')})`. A lista tem horizonte próprio, portanto o passado integral [nao verificado]. Cruza CENTRAL-F5 e PIRÂMIDE. Teto 0. `app/escala/services/cadastro_realidade.py:475-488,918-921,1212-1214`.

**2105 — LASTRO-PARTE-2.** JA FAZ. Fechada 24/11, 09:14. O evento fecha pelo marco e o cron somente vigia. Medida de 05/11, 11:3x: zero escapes, cinco retidos, 31 notas, 28 no laço #29292. Casos #35623/#33126/#36045, dias e horas [nao verificado]. `app/docs/BACKLOG.md:2105`, `app/ponto/services/lastro.py:448-524`, `app/config/crons.py:806-807`. L-060/L-061, `app/docs/LEIS.md:96-97`.
B. `r=lastro.julgar(); S({(ch.colaborador_id,d) for ch,marca,d in lastro.com_lastro_sem_evento(r)})`. Contar retidos separadamente com `r['retido_pelo_fechamento']`. Mede sobreviventes atuais da fila. Histórico dos já encerrados [nao verificado]. Cruza PIRÂMIDE em `app/chamados/reconciliador.py:1799-1803`. Teto 0.

**2106 — LASTRO-PARTE-2-FILA-OPUS.** Pouso parcial em 17/12, 22:24. A situação atual de cada achado segue abaixo. `app/docs/BACKLOG.md:2106`, `app/docs/RELATO.md:16359`.

- Hora: FECHAR. `or hora` permanece, mas 00:00 é texto não vazio. A suspeita de col194 foi descartada em 06/11. Nenhum erro demonstrado. `app/ponto/services/lastro.py:398`, `app/escala/utils.py:327`, `app/docs/BACKLOG.md:2107`.
- Isenção: FECHAR. A contagem do cartório diverge do status, mas o juiz devolve absolvição antes de usar essa contagem. Dano [nao medido]. `app/ponto/services/cartorio.py:1700-1703`, `app/ponto/services/status_dia.py:184-191`, `app/ponto/supra_juiz.py:271-274`.
- Leitores da lâmpada: JA FAZ. Isenção às 07:00, `bateu=False`, `acendeu_por=isencao`, `marcou_as=None`. Medida de 17/12, 07:55, 1.268 dias de 234 pessoas. `app/ponto/services/lastro.py:401-405`, `app/ponto/services/dia_do_colab.py:42`, `app/ponto/services/diagnostico_escala.py:162`, `app/docs/RELATO.md:15341`.
- `batida_ausente`: JA FAZ. O signal de nascimento emite evento quando há lastro. Absorvida pela C20-FIO-MUDO em 17/12. Teste das duas portas com marco 07:00 e ata estável. `app/chamados/signals.py:206-234`, `app/ponto/tests/test_o_outbox_celula.py:410-451`, `app/docs/BACKLOG.md:2305`.
- Comentários e docstring: FECHAR. A referência antiga deslocou-se. Sem alteração de comportamento demonstrada. `app/ponto/services/lastro.py:401-405`, `app/ponto/signals.py:190-199`.
- F1–F6, V7/D1: identidade de cada achado nos laudos [nao verificado]. Sem dano demonstrado, fechar a entrada independente. `app/docs/RELATO.md:16345-16359`, `CLAUDE.md:258-275`.
B. `S({(c.colaborador_id,c.data) for c in CelulaDia.objects.all() for l in (c.ata or {}).get('lampadas',[]) if (l.get('isencao') or l.get('dispensada')) and leitura_da_lampada(l)['bateu']})`. Para hora, sondar lâmpada acesa sem `luz`, isenção ou dispensa. Para evento, repetir sonda 2105 filtrando `ch.modulo_origem=='batida_ausente'`. Campo `ata` e chave do dia em `app/escala/models.py:1975-1982,2070`. A ausência histórica do evento não prova omissão, pois há descarte de processados. `app/chamados/reconciliador.py:1740`.
Cruza AEJ-GERADOR e PIRÂMIDE, especialmente `chamados/models.py`, `ponto/supra_juiz.py` e `chamados/reconciliador.py`. Teto 0. Achado estrutural novo fica registrado conforme CONGELA-O-20, vigente desde 11/11, até corte ou prova numérica de quebra de contrato ou fio morto. `app/docs/CORTES.md:877`.

**2108 — PEP-REENTRADA.** JA FAZ. No ar 06/11, 11:4x, suíte histórica 13.816 OK. O materializador mantém sinal de voo no atomic, carimba uma vez e a emissão respeita o sinal. Teste de 26/05/2026, 07:00, matrícula fictícia 86431, um carimbo de declaração. `app/docs/BACKLOG.md:2108`, `app/chamados/services/materializacao.py:2120-2130,2256,2314`, `app/chamados/services/disputa_emissao.py:2338-2343,2459-2463`, `app/chamados/tests/test_pep_reentrada.py:107-159`.
B. `S({(p.colaborador_id,p.data_evento) for p,classe,_ in classificar() if classe!='com_registro' and p.materializada_em is not None})`. É sonda do passivo suspeito, pois a reentrada transitória não é recuperável do estado final. `app/chamados/services/vigia_carimbo.py:82-127`, `app/chamados/models.py:3030-3073,4345-4352`. Cruza PIRÂMIDE e materialização. Teto 0. Fila posterior fechada em 11/12. `app/docs/BACKLOG.md:2109`.

**2110 — OTIMIZA-3-LOADER.** ESPERA PALAVRA. Encerrada sem pouso em 07/11, 11:2x. O caminho dinâmico ainda existe. A reprovação 2/2 registrou falso zero para `find_spec` e `import_module` via argumento. Medida por sítios de código, sem pessoas ou dias mensuráveis. `bin/gerar_estado.py:141-146`, `app/core/espelho_verdade.py:200-229`, `app/docs/BACKLOG.md:2110`. Consulta de produção não aplicável. Teto de duas voltas consumido. Reabre somente por corte, sem data estipulada. Literal em `app/docs/PROMPTS.md:1893` e `app/docs/RELATO-ARQUIVO.md:47422`. Registro específico no CORTES.md [nao verificado].
**Pergunta ao Ronald:** autoriza reabrir OTIMIZA-3-LOADER após o encerramento das duas voltas?

**2139 — C20-O169.** JA FAZ. Fechada 05/11. L-125, cluster conserva assinatura mesmo depois de 15 dias. Fecha quando perde o lastro próprio. Data, hora e número do chamado real [nao verificado]. Em 17/12 havia quatro vivos e zero sem fato. `app/docs/LEIS.md:148`, `app/ponto/services/cluster_espurio.py:15-79`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74-85`, `app/docs/BACKLOG.md:2141`.
B. `S({(c.colaborador_id,dia_do_fato(c,fortes=True)) for c in ChamadoColaborador.objects.filter(pk__in=contador_cluster_encerrado_sem_lastro()['pks'])})`. `app/ponto/services/cluster_espurio.py:90-149`, `app/chamados/models.py:59-78`, `app/chamados/juizes.py:92`. Cruza PIRÂMIDE. Teto 0.

**2144 — F-346.** Remarcar já passa pelo escritor único e limpa as ausências pela origem. No ar 05/11, 23:4x. Col168, 20/10, agendamento 109, ficou para lista do admin. Hora [nao verificado]. `app/docs/BACKLOG.md:2144`, `app/ferias/services.py:711-763`, `app/ponto/services/ausencia.py:1735-1754`.

- Corrida: mesmo agendamento protegido por trava. Entre períodos, zero sobreposições em 109 pessoas medidas. FECHAR o restante. `app/ferias/services.py:636-659`, `app/docs/RELATO.md:7036`.
- Órfãs: contador existe. Em 13/12, 54 pessoas/59 dias sem origem válida e duas pessoas/cinco dias sem ausência aprovada. LISTA AO DP. `app/ferias/services.py:135-165`, `app/docs/BACKLOG.md:767`.
- Veto 500: JA FAZ. A porta devolve erro de negócio. `app/ferias/views.py:749-752`.
- Autoria: ainda erra. Remarca em nome de quem agendou quando o correto é quem remarcou. 33 registros, fechamento como obra em 26/12, 15:53. Dias, horários e agendamentos individuais [nao verificado]. LISTA AO DP. Reabre por medida superior a dez pessoas. `app/docs/BACKLOG.md:3074`, `app/ponto/services/ausencia.py:1669-1675`.
- Relógio, confirmação herdada e selo AST parcial: FECHAR. A remarcação recebe o dia da borda. Preservar confirmação é deliberado no escritor. Dano atual dos três achados [nao medido]. `app/ferias/services.py:719-748`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118,203-229`.
B. `r=ferias_espelho_x_agendamento(); S(set(Ausencia.objects.filter(pk__in=r['ferias_ausencia_sem_agendamento']).values_list('colaborador_id','data'))); M=dict(AgendamentoFerias.objects.values_list('pk','periodo_aquisitivo__colaborador_id')); S({(M[g],d) for g,d in r['ferias_dia_sem_ausencia']})`. Para sobreposição, buscar `AgendamentoFerias.objects.filter(status__in=STATUS_QUE_ESPELHAM).values_list('periodo_aquisitivo__colaborador_id','data_inicio','data_fim','pk')` e contar a interseção de datas de pares distintos da mesma pessoa. `app/ferias/models.py:311-330`, `app/ponto/models.py:774-827`.
B. Autoria, candidatos: `_com_agendamento(LogAuditoria.objects.all()).filter(agendamento__isnull=False,do_agendamento=False)` e cruzar agendamento com colaborador e dia registrado. O autor real ausente da trilha é irrecuperável por essa consulta. `app/core/atos_de_gestao.py:559-574`, `app/core/models.py:359-371`. Histórico de 500 e relógio [nao verificado].
Cruza PIRÂMIDE (`ferias/models.py` e `ponto/precedencia.py`), GESTÃO-DE-CAMPO no painel de atos. Corte da volta do painel vedou alterar a escrita de férias, `app/docs/CORTES.md:1991-1995`. Teto 0. Gravar retroativamente dinheiro exportado exigiria !.

**2148 — LEI-H12H06-B-A.** Complemento JA FAZ. Atestado de 720 minutos é dia inteiro, crédito parcial zero. O teste de 07/10/2026, jornada 08:00–17:00, conserva o DSR. O limite de parcial é 479 minutos. `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:7-17,147-175`, `app/ponto/turnos.py:2807-2825`, `app/ponto/services/fechamento.py:941-953`.
Apply comp11 FECHAR. Em 06/11, 20:01:02, 28 aplicadas, duas rejeitadas após dry, segunda rodada zero. Col444 em 24/10, falta #5198, passou de 720 a 420 minutos. Horário do dia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48636-48645`.
Comp08 LISTA AO DP. Faixa DSR autorizada 07/08/10/11 = 0/7/12/3. Pauta08 pousou, com seis entregues e uma não entregue. A execução da pauta ficou suspensa pelas três diferenças de previsto. Entrega posterior [nao verificado]. `app/docs/BACKLOG.md:2148-2149`, `app/docs/RELATO-ARQUIVO.md:47585-47587,59814`.
B. Para cada `c` em `universo_da_competencia(m,a)`, obter `cobertura_ausencia_periodo(c,ini,fim,para='folha')`. Contar com `S` os pares cujo registro vencedor satisfaz `a.tipo in Ausencia.TIPOS_PAGOS and a.minutos>0 and not cobre_parte_do_dia(a)`. Essa é a classe do predicado antigo, já curado. Para falta legada, comparar `Ausencia.objects.filter(tipo='falta',status='aprovada')` com a soma de `minutos_previstos_do_dia` nos dias de cada registro. `app/ponto/models.py:691-723,781-799,909-929`, `app/ponto/turnos.py:3001-3086`, `app/escala/utils.py:2428`.
Cruza PIRÂMIDE (`turnos.py`, `fechamento.py`) e O280 (`calculador/pontualidade.py:34`). Teto 0. O ! antigo era específico da faixa autorizada. L-113/L-124 e nova alteração de exportada exigem !. `app/docs/LEIS.md:147,160-161`, `app/docs/PROMPTS.md:1896`, `CLAUDE.md:194-198`.

**2199 — GUARDA-10-B.** JA FAZ. Só a competência 09/2026 permanece na guarda. A 10 tinha zero exportações. Em 25/11, 21:04, foram recalculados 147 mensais, 144 coincidentes com o DIFF. A lista de 155 linhas foi registrada. `app/ponto/services/fechamento.py:39-67,1956-1967`, `app/docs/BACKLOG.md:2199`, `app/docs/RELATO.md:18243`.
B. Para cada competência, `g=empresas_com_competencia_guardada(m,a); S(set(DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa_id__in=g).values_list('colaborador_id','data')))`. Para lista externa, utilizar `competencias_ja_pagas(triplas,fontes=True)` e selecionar `paga_fora_do_sistema`. O número pago manualmente não é armazenado nesse cadastro. Consulta exata do DIFF contra pagamento externo [nao verificado]. `app/ponto/models.py:340-350`, `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:30-63`.
LISTA AO DP para diferenças externas. O aval manda usar o DIFF existente e não inventar o pago. Cruza PIRÂMIDE K6/K10 e fechamento. Teto 0, eventual toque na guarda ou gravado exportado exige !. `app/docs/PROMPTS.md:2967,2970`, `app/docs/CORTES.md:938,1020`, `app/docs/LEIS.md:161`.

**2653 (atual 2648) — E4B-SCA-25.** JA FAZ. Pousada 06/12, 15:50. Caso histórico col246, 01/11, 25 colab-dia medidos em 13/11, horários [nao verificado]. Teste #36424: 10:04, 15:04, 16:06, 22:08, chamado em análise passa a resolvido pelo sistema, uma nota mesmo com replay. `app/docs/RELATO.md:7370`, `app/ponto/tests/test_o_outbox_celula.py:808-934`.
Contrato CSF, helper das folgas e pedido durável de recálculo estão pousados. O juiz lê lavra, marco, relógio e conversa. Regen registra pedido e baixa ou veto explícito. `app/ponto/supra_juiz.py:679-716,808-819`, `app/ponto/portas/celula.py:1751-1792`, `app/chamados/reconciliador.py:1690-1770,1775-1850`.
B. `S(set(CelulaDia.objects.filter(chamados__in=qs_na_fila(agora=agora).filter(modulo_origem__in=FURO_MODULES),veredito='cobranca_indevida').values_list('colaborador_id','data')))`. Conferir também chamados sem FK de célula pelo juiz `dia_do_fato`. Sonda de regen: `S(set(EventoCelula.objects.filter(pedido_recalculo__isnull=False,recalculado_em__isnull=True).values_list('colaborador_id','data')))`, contando pedidos pendentes por competência. `app/chamados/services/painel.py:162,191`, `app/chamados/models.py:65-67`, `app/escala/models.py:2065-2069,2158-2166`. Sonda A2 original [nao verificado].
Cruza PIRÂMIDE (`core/juizes.py:320`, `ponto/turnos.py`, `fechamento.py`) e AEJ. Teto 0. O contrato foi liberado e pousado, inclusive a vedação de trava geral de empresa. Nova intervenção em escala, vínculo ou exportada exige !. `app/docs/CORTES.md:879-880`, `app/docs/PROMPTS.md:3549,3574,3591`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2012 | C10 | JA FAZ | Porta alcançável pelo vínculo do dia | `app/escala/services/cadastro_realidade.py:1176` |
| 2105 | Fecho pelo marco | JA FAZ | Evento fecha e cron vigia | `app/ponto/services/lastro.py:448` |
| 2106 | Hora | FECHAR | Nenhum escritor produz o defeito | `app/docs/BACKLOG.md:2107` |
| 2106 | Isenção | FECHAR | Juiz absolve antes da contagem | `app/ponto/supra_juiz.py:271` |
| 2106 | Leitores | JA FAZ | Leem a lâmpada comum | `app/ponto/services/lastro.py:401` |
| 2106 | Evento | JA FAZ | Signal específico na abertura | `app/chamados/signals.py:218` |
| 2106 | Comentários e docstring | FECHAR | Dano sem prova | `app/ponto/signals.py:190` |
| 2106 | F1–F6, V7/D1 | FECHAR | Laudos indisponíveis, dano sem prova | `app/docs/BACKLOG.md:2106` |
| 2108 | Reentrada | JA FAZ | Materializador carimba uma vez | `app/chamados/services/materializacao.py:2314` |
| 2110 | 1a/1b | ESPERA PALAVRA | Reprovação consumiu teto | `app/docs/BACKLOG.md:2110` |
| 2110 | 1c/3/4 | ESPERA PALAVRA | Reabertura depende de Ronald | `app/docs/RELATO-ARQUIVO.md:47422` |
| 2139 | Idade do cluster | JA FAZ | Lastro decide o fecho | `app/ponto/services/cluster_espurio.py:55` |
| 2144 | Remarcar | JA FAZ | Escritor único limpa a origem | `app/ferias/services.py:758` |
| 2144 | Corrida | FECHAR | Trava existente, residual sem caso provado | `app/docs/RELATO.md:7036` |
| 2144 | Órfãs | LISTA AO DP | Contador e passivo identificáveis | `app/ferias/services.py:135` |
| 2144 | Veto 500 | JA FAZ | Validação devolvida à porta | `app/ferias/views.py:749` |
| 2144 | Autoria | LISTA AO DP | 33 registros, obra fechada | `app/docs/BACKLOG.md:3074` |
| 2144 | Relógio | FECHAR | Dia fornecido pela borda | `app/ferias/services.py:719` |
| 2144 | Confirmação | FECHAR | Preservação deliberada | `app/ferias/services.py:743` |
| 2144 | Selo AST | FECHAR | Dano sem prova | `app/ferias/test_remarcar_limpa_janela_f346.py:203` |
| 2148 | Complemento | JA FAZ | Leitores perguntam ao juiz parcial | `app/ponto/services/fechamento.py:941` |
| 2148 | Apply comp11 | FECHAR | Aplicação e segunda rodada concluídas | `app/docs/RELATO-ARQUIVO.md:48636` |
| 2148 | Pauta comp08 | LISTA AO DP | Porta existe, conciliação pendente | `app/docs/BACKLOG.md:2149` |
| 2199 | Guarda comp10 | JA FAZ | Guarda retirada e mensal recalculado | `app/ponto/services/fechamento.py:39` |
| 2199 | Pago fora | LISTA AO DP | DIFF existente, pagamento externo desconhecido | `app/docs/PROMPTS.md:2970` |
| 2653 | SC-A e contrato CSF | JA FAZ | Juiz encerra cobrança indevida | `app/ponto/supra_juiz.py:679` |
| 2653 | NameError | JA FAZ | Helper presente na porta | `app/ponto/portas/celula.py:1774` |
| 2653 | Regen | JA FAZ | Pedido explícito com baixa ou veto | `app/chamados/reconciliador.py:1744` |

**Nenhuma obra abre para o construtor.** As curas comprovadas já pousaram, os passivos identificados têm saída existente e a OTIMIZA-3 depende da palavra do Ronald. `CLAUDE.md:258-283`, `app/docs/BACKLOG.md:2110,3074`.

## 02/01 07:04 · sessao ca91716a854f · - · - · origem=Ronald (tmux)

- **3129 — JA FAZ.** A edição com marca antiga recebe recusa e preserva 13:15, conforme teste escrito para 23/12/2026. Caminho `app/escala/views_wizard.py:104,134-141` → `app/escala/services/cadastro_tipo.py:370-405`. Pouso 27/12 15:30, `app/docs/BACKLOG.md:3124`. Impacto real [nao medido]. A recusa não deixa trilha persistida.
- **3136 — JA FAZ.** Baixa quando só conversa segura e decisão reemite. Teste de 03/12 23h e 04/12 15h em `app/chamados/tests/test_evento_preso_pela_conversa.py:13-45`. Pendente caiu de 699 para 162 em 28/12, `app/docs/BACKLOG.md:3130`.
- **3136 — vigia.** Ainda pode acusar impropriamente. `app/chamados/reconciliador.py:1604-1614` omite guarda de conversa lida em `:1298-1307`. Impacto [nao medido]. FECHAR até caso medido; se houver, FATIA DE PIRAMIDE-DOS-JUIZES/PILHA-DA-BATIDA.
- **3136 — órfã.** LISTA AO DP existente, `app/escala/services/regeneracao.py:158-198`. 120 eventos de uma pessoa, 21 dias de idade em 28/12, `app/docs/BACKLOG.md:3130`.
- **3136 — teste combinado.** FECHAR. Testes isolados cobrem origem própria e destino cruzado, `app/chamados/tests/test_evento_preso_pela_conversa.py:111-151`. Dano da combinação [nao verificado].
- **3137 — JA FAZ.** Nota 24/12 07:00 hoje lida 07:00, antes 12:07. `app/chamados/services/declaracao_texto.py:30-41,166-173,680-683`. 283 notas/133 pessoas, quatro ofertas/três chamados e duas batidas erradas, zero oferta viva errada após pouso de 28/12, `app/docs/BACKLOG.md:3131`.
- **3137 — duas batidas erradas.** LISTA AO DP. Saída 12:08 indevida, entrada declarada 08:00, IDs 188125/188126. Porta existente `app/ponto/views.py:3545-3554`; eventual competência exportada exige `!` conforme `CLAUDE.md:194-196`.
- **3137 — Unicode.** FECHAR, 0/21.808 mensagens em 28/12 (`app/docs/BACKLOG.md:3131`). Exemplo sintético 24/12, `٠٧:٠٠` pode ser interpretado 12:07; `app/chamados/services/declaracao_texto.py:30-41,168-173,330,460-466`, `app/chamados/services/disputa_emissao.py:1616-1634`. Corte `app/docs/CORTES.md:3278`.
- **3137 — duas saídas.** LISTA AO DP. Cinco de 77 ofertas de 28/12, duas abertas de agosto em competência entregue 09/2026, `app/docs/BACKLOG.md:3131`. Ainda escolhe pela distância entre marcos do mesmo tipo e dia, `app/chamados/services/declaracao_texto.py:155-164,680-696`. Caso real dezembro/janeiro [nao verificado].

Sondas exatas, modelos conferidos e referências enviadas ao agente principal. Nenhuma consulta executada contra produção.

## 02/01 07:04 · sessao cb8f3af30898 · - · - · origem=Ronald (tmux)

- **2548 — OBRA, 1 volta.** O50 fechada pelo corte de 23/12, `app/docs/CORTES.md:1612–1617`. Ambas as âncoras continuam quebradas em `app/chamados/tests/e4b_c7_mutantes.py:42,231–256`. A execução lança ValueError antes de verificar o mutante, `:347–370`. Dano comprovado na bateria, sem incidência de produto mensurável.
- **2835 — FATIA DE SOMBRA-CARIMBO-MENTE.** A dona já inclui múltiplos relógios e aguarda SONDA-SEM-GRANT, `app/docs/BACKLOG.md:2829`. Defeito persiste em `bin/sombra.sh:83,199,427,573` e `app/core/sombra_cobertura.py:32–45`. Incidência [nao medido]. Teto proposto de 1 volta.
- **2916 — relógios dos dois helpers: FECHAR.** Permanecem os defaults independentes, `app/ponto/management/commands/tripwire_celulas.py:85,249,362,380,391`. Incidência [nao medido].
- **2916 — vigia: ESPERA PALAVRA.** Duplicado em `app/docs/BACKLOG.md:2899`. Vigia consulta data civil, `app/ponto/services/vigia_pareador_celula.py:111–115`, embora o produtor atribua sobras tanto por turno quanto por data civil, `app/escala/utils.py:1929,1986–2012`. A dívida da sobra da DIA permanece congelada pelo corte `app/docs/CORTES.md:3750`. Libera medir e corrigir o vigia junto à dívida da sobra na grade?

Consultas, exemplos e contrato do construtor enviados ao agente principal.

## 02/01 07:04 · sessao 76be2c8404f3 · - · - · origem=Ronald (tmux)

**3121 → BACKLOG.md:3116.** Os itens 5 e 18 já têm cura no código. O item 19 aparece como cura ainda destinada ao c78 no anexo, mas a cópia conserva o caminho anterior. Os demais não justificam obra independente pela ENTRADA-DE-OBRA, CLAUDE.md:255-283.

**3123 → BACKLOG.md:3118.** Os dois testes pedidos no item 2 já existem. O código órfão do item 1 permanece em `_drawer_generico.html:139-146`, sujeito à L-111. Os itens 3 e 4 continuam presentes sem dano demonstrado. `app/core/tests/test_modelo_da_casa.py:132-157`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:229-300`, `app/docs/LEIS.md:139`.

As classificações individuais, referências, medidas e consultas de exposição foram entregues ao agente principal. Nenhuma suíte executada e nenhum arquivo alterado. [nao verificado]

## 02/01 07:04 · sessao f3568745361f · - · - · origem=Ronald (tmux)

- 2012 — **JA FAZ**. Porta do Plano de Folgas do vínculo do dia confirmada em `app/escala/services/cadastro_realidade.py:1176-1183`, com teste em `app/escala/tests/test_o261_v_fase_na_lista.py:210-245`.
- 2105 — **JA FAZ**. Fecho pelo evento, cron exclusivamente vigia. `app/ponto/services/lastro.py:448-524`, `app/config/crons.py:806-807`.
- 2106 — **JA FAZ** para leitores e nascimento de `batida_ausente`. O receiver explícito em `app/chamados/signals.py:218-234` cobre essa emissão, com teste em `app/ponto/tests/test_o_outbox_celula.py:410-451`. **FECHAR** o fallback de hora, a diferença de contagem da isenção sem dano demonstrado e os comentários. Laudos F1–F6/V7/D1 indisponíveis [nao verificado]. `app/docs/BACKLOG.md:2106-2107`, `app/docs/RELATO.md:16345-16359`.
- 2108 — **JA FAZ**. ContextVar no atomic, guarda dos dois laços e do fecho, materializador como escritor único. `app/chamados/services/materializacao.py:2120-2130`, `:2256`, `:2314`; `app/chamados/services/disputa_emissao.py:2338-2343`, `:2418-2419`, `:2459-2463`.

Nenhuma obra independente recomendada. As sondas exatas e suas limitações foram encaminhadas ao agente principal. Medidas atuais de produção [nao medido]. Nenhuma escrita ou suíte executada. [nao verificado]

## 02/01 07:04 · sessao 3a87c8344baf · - · - · origem=Ronald (tmux)

- **3104 (BACKLOG atual:3099)**: botões, cobrança única, Mais, trilha, porta da Folha, quadro Equipe e retirada visual do Raio-X já implementados. Permanecem guardados a decisão GPS individual, limpeza das rotas/botões, ampliação da permissão da Resolver, histórico de sete dias e melhorias de HE. Cortes CORTES.md:2585–2593, 3905–3920, 4055, 4085, 4873–4884.
- **3105 (BACKLOG atual:3100)**: itens 4–9 absorvidos pela lista em 27/12, confirmados pelo código. Item 1 já usa leitura curta para listar HE. Itens 2–3 pertencem à velocidade da CENTRAL-DE-ACAO-LISTA-F4 e dependem de nova medida. CORTES.md:2309–2311, 2738, 3801.
- Nenhuma obra independente abre pelas duas linhas. Evidências detalhadas, consultas propostas e perguntas de autorização encaminhadas ao agente principal. Produção atual [nao verificado].

## 02/01 07:04 · sessao 004530f0a705 · - · - · origem=Ronald (tmux)

- **3107** — Desligar, prévia, TXT e troca no menu já pousaram. Aviso trabalhado/indenizado, prazo, conferência anterior e fechar/reabrir mês seguem registrados e dependem de nova palavra. `app/docs/CORTES.md:2147,3093,3804`; `app/docs/BACKLOG.md:1546,3104,3132`; `app/folha/views_rescisao.py:197`.
- **3108, itens 1–3** — JA FAZ, respectivamente PDF com vocabulário da Folha, filtro Dias removível e barra responsiva. `app/folha/views_retrato.py:446`; `app/templates/folha/_gestao_barra.html:8`; `app/folha/tests/test_smoke_gestao_folha.py:1127`.
- **3113** — ESPERA PALAVRA. O endereço antigo preserva a casca, mas liberar administração no celular continua registrado sem data de liberação. `app/core/views_supervisao_campo.py:95`; `app/docs/CORTES.md:2168,4008`.
- **3114** — JA FAZ 1, 3, 5, 7, 8, 11 e 12 quanto aos fluxos originais. FECHAR 2, 4, 6, 9, 10 e 13 por ausência de dano demonstrado. Evidências individuais e consultas foram enviadas à coordenação.
- Exposição registrada de 581 pessoas na Folha, 25/12 18:41, e 553 pessoas em 216 postos, 25/12 19:28, ambas sem minutos alterados. `app/docs/CORTES.md:2139,2157`. Erros individuais em produção, horário e quantidade [nao verificado]. Nenhuma obra independente demonstrada.

## 02/01 07:03 · sessao 1049ba3ebeeb · - · - · origem=Ronald (tmux)

2413 — **ESPERA PALAVRA**. Os dois eventos existem, mas ainda há caminhos condicionais sem emissão ou sinal. A restrição de construção permanece registrada; sua liberação não foi localizada. `app/docs/BACKLOG.md:2412`, `app/ponto/nucleo.py:64`, `app/chamados/signals.py:386`.

2636 — **ESPERA PALAVRA**. F0/F1 pertence à RAIZ-DA-DISPUTA. A eleição automática ainda diverge da regra da disputa encerrada mais recente. O construtor exige aval próprio após F5. `app/docs/CORTES.md:923`, `app/docs/CORTES.md:983`, `app/chamados/services/disputa_emissao.py:580`.

2820 — **JA FAZ**. A idade deixou de determinar o fechamento, o contador e o mutante existem, e o legado não trancado tem porta de reabertura. Eventual legado trancado continua condicionado à autorização `!`, com dano atual [nao verificado]. `app/ponto/services/cluster_espurio.py:55`, `app/ponto/services/cluster_espurio.py:90`, `app/ponto/services/cluster_espurio.py:229`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:222`.

Consultas propostas, exemplos e referências complementares entregues ao agente principal. Nenhuma consulta de produção foi executada.

## 02/01 07:03 · sessao 29495d14cc22 · - · - · origem=Ronald (tmux)

- **3140 — JA FAZ.** Absorvida por RETRATO-POR-EVENTO, no ar em 31/12 05:01. O consumidor refaz as linhas afetadas a cada cinco minutos e informa a duração. A conferência de produção está marcada para 03/01. [BACKLOG.md:2848] [consumir_eventos_celula.py:40] [lavrar_retrato_folha.py:72] [CORTES.md:4327]
- **3146.1 — ESPERA PALAVRA.** O sinal colorido permanece registrado sem autorização de construção. Ronald autoriza os cinco estados por pessoa agora? [CORTES.md:2186]
- **3146.2 — FECHAR.** O selo não reconhece chamadas pelo módulo. Dano em produção [nao verificado]. [test_pergunta_chegou_e_viu.py:492]
- **3146.3 — JA FAZ.** A pergunta de disputa fechada aparece no histórico da API e pode ser resolvida pelo admin sem reabertura. A chegada permanece registrada somente para pendentes. [api/views.py:2504] [api/views.py:2568] [vigia_fio.py:754]
- **3146.4 — FECHAR.** A corrida de exclusão pode criar registro órfão. Nenhum produtor conhecido pela linha do BACKLOG. [pergunta_no_aparelho.py:47] [models.py:5641] [BACKLOG.md:3140]
- **3146.5 — FECHAR.** A atualização concorrente permanece sem ordem explícita. Erros são registrados sem alterar a resposta. Incidência [nao medido]. [pergunta_no_aparelho.py:34] [pergunta_no_aparelho.py:55]

Sondas, cortes e referências detalhadas já encaminhados ao agente principal.

## 02/01 07:03 · sessao b5b196ca35c0 · - · - · origem=Ronald (tmux)

Linha 3606 do anexo corresponde a `app/docs/BACKLOG.md:3600` nesta cópia. As peças da Central pousaram em 31/12 e 01/01 (`BACKLOG.md:3125`).

| Item | Saída | Evidência |
|---|---|---|
| Arquivado contado como registro | FECHAR | Defeito acessível pelo filtro direto, sem caso medido. `painel.py:350,497,509`. A porta normal abre a gaveta (`painel_gestao.html:364-367`). |
| Pílula e lista em duas leituras | FECHAR | Corrida possível, sem dano medido. `painel.py:251,258,490-497`. Reabre como fatia da Central se medida. |
| Bytes dos contextos reais | FECHAR | Prova complementar na fila da dona. `test_central_filtro.py:16,57-59`. |
| Rolagem extra | FECHAR | Medição complementar. `test_central_filtro.py:128`. |
| Altura nas variações | FECHAR | Medição complementar. `test_central_filtro.py:121,135-139`. |

Exemplos sintéticos em 31/12, 12h, um chamado arquivado aparece como Registro 1 quando deveria ser Arquivado 1. Um encerramento às 12h00min01s entre leituras deixa pílula 1 e lista 0 até a atualização de 120s. Produção [nao verificado] (`painel.py:497,509`, `painel_gestao.html:324-325`). Demais itens, defeito visual [nao verificado].

Sondas de leitura propostas, sem executar:

```python
from chamados.models import ChamadoColaborador as Ch
from chamados.services.painel import montar_qs_filtrado, qs_vivos
from chamados.services.verbos import particionar_verbos
from chamados.catalogo.motor import COBRANCA, TERMINAIS
from django.db.models.functions import TruncDate

b = montar_qs_filtrado(leve=True).filter(status_local__in=COBRANCA)
p = particionar_verbos(qs_vivos(_base=b))['mapa']
q1 = Ch.objects.filter(pk__in=[i for i,v in p.items() if v=='arquivado'],
                       status_local__in=COBRANCA)
q2 = Ch.objects.filter(pk__in=[i for i,v in p.items() if v in ('validar','decidir','cobrar')],
                       status_local__in=TERMINAIS)
for q in (q1,q2):
    for a,m in ((2026,12),(2027,1)):
        s=q.filter(criado_em__year=a,criado_em__month=m).order_by()
        print(a,m,s.values('colaborador_id').distinct().count(),
              s.annotate(d=TruncDate('criado_em')).values('colaborador_id','d').distinct().count())
```

Campos conferidos em `chamados/models.py:52,67,82,105`. Juiz `services/verbos.py:30-62`, leitor sem escrita `services/raiox.py:138-142`. Conta candidatos atuais por data de criação e corrida observada na passada. Ocorrência histórica e exposição real [nao verificado]. As três lacunas de teste exigem renderização dos contextos reais e medição no navegador, sem contagem histórica por pessoa/dia comprovável.

Cruzamento com CENTRAL-DE-ACAO-LISTA-F5. Teto da peça 2 originalmente duas voltas, depois terceira exclusivamente de teste (`CORTES.md:4625,4915-4922`). Teste mais frouxo e prova complementar ficam na fila até 03/01 às 21h, sem abrir volta exclusiva (`CORTES.md:4936-4940`). Nenhum item exige alteração de motor, competência, vínculo, escala ou migration (`CORTES.md:4538-4539,4943`). Nenhuma obra independente abre (`CLAUDE.md:260-282`). [nao verificado]

## 02/01 07:03 · sessao 37aa08217659 · - · - · origem=Ronald (tmux)

- **2540 (quatro transições) JA FAZ.** A2 decide folga/feriado, cobertura e rejeição precedem, e o ícone lê o veredito `ponto/services/dia_decidido.py:400-432`, `ponto/services/espelho.py:317-347`. Remedição 19/11 10:3x: 928, 358, 38, 105 mudanças, 0 erros/56.362 dias. Exemplo sintético 25/12 00h, um dia feriado: Feriado = Feriado. Cruza PILULA e precedência/turnos. Zero voltas.
- **2774 (1,2,4) JA FAZ**, merge f14753762; API, PDF, SLA, manual têm testes de leitura da fonte `chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-172`. **(3) FECHAR**, alcance zero, localização [nao verificado]. **(5) JA FAZ**, 720 logins, zero usos registrados em 179; guarda atual `chamados/views.py:1614-1619`, registro da reabertura :1692. Zero voltas.
- **2775 (1) FECHAR**, fallback desconhecido ainda Encerrado `chamados/services/verbos.py:162-167`. Exemplo sintético 22/12 10h, estado inválido: Encerrado → estado desconhecido; [nao medido].
- **(2) FECHAR**, SLA diz “sem resposta há 26h” sem indicar DP, em caso sintético às 12h de 22/12, última resposta às 10h de 21/12; `chamados/services/sla.py:17-25`, `chamados/management/commands/alertar_chamados_sla.py:42-50`; aviso simples, [nao medido].
- **(3,6,7,8) FECHAR**, locais individuais [nao verificado]. Manual usa vocabulário `templates/core/manual.html:203-208,247-257`; texto cru residual “Este chamado está fechado” `templates/chamados/detalhe_local.html:392`; associação ao número [nao verificado].
- **(4) FATIA CENTRAL/supervisor se medida provar alcance**, entrada independente fecha hoje. Seletor oferece destino recusado `templates/chamados/detalhe_local.html:367-375`, `chamados/catalogo/motor.py:100-108,147-155`. Exemplo sintético 22/12 10h, chamado resolvido, gestor comum: oferta Reabrir → omitir destino recusado; [nao medido].
- **(5) JA FAZ**, 380 pessoas/3.687 chamados históricos, API `api/views.py:1119-1120,1148`, `chamados/services/fio.py:252-279`; pendente passa a “Falta a sua resposta”. Corte `docs/CORTES.md:1212` soltou opção b, aceita janela de uma leitura, teto 1 e opus, pousado 21/12.
- **(9) FECHAR**. Dois relógios persistem: `alertar_chamados_sla.py:25,29` e `chamados/services/painel.py:162,192-194`. Exemplo sintético, 31/12 23:59:59 → 01/01 00h, um silêncio vencendo entre leituras: entra na fila da segunda foto, deveria respeitar primeira. [nao medido].
- Sondas, por competência `ponto.janelas.janela_fechamento(m,a,c.empresa)` (21/11–20/12 e 21/12–20/01 no corte 21; truncar observação em 02/01), `ponto/janelas.py:22-33,49-70`. Agregar conjuntos distintos de colaboradores e pares colaborador/dia.
- C11: `espelho_do_colab(c,timezone.localdate(agora),ini,fim,agora=agora,periodo_exato=True)['dias']` (`espelho.py:1293-1329,1422-1425`), contar `(c.pk,d['data'])` quando `(d['classe_dia'] or {}).get('tipo') != (d['veredito_dia'] if d['veredito_dia'] in ('folga','feriado') else None)`.
- Chamados: `C=ChamadoColaborador`, data `c.celula.data if c.celula_id else timezone.localdate(c.criado_em)` (`chamados/models.py:51,65-83`, `escala/models.py:1978-1982`). Item 1: `C.objects.exclude(status_local__in=[k for k,_ in C.STATUS_CHOICES])`; item 4: `c.pode_transicionar(s,perfil='dp')[0]` falso para destino oferecido (model:134-140).
- SLA/reabertura: `FollowupChamado.objects.filter(autor_tipo='sistema',conteudo__startswith='⚠️ SLA estourado — sem resposta há')` ou `conteudo__startswith='[Reabertura do questionario - '`, agrupar chamado.colaborador_id e data de criado_em (`models.py:1892-1909`). Item 9: `C.objects.filter(status_local__in=COBRANCA,silenciado_ate__gt=t1,silenciado_ate__lte=t2)`.
- RF2.5: `foto={}; qs=chamados_visiveis_colab(c,hoje=H,fotografia=foto)`; por chamado, perguntas de `foto['perguntas_do_fio'].get(ch.pk,())`, contar `p.colaborador_id,p.data_evento` quando `pergunta_viva(p,hoje=H)` e `espera_o_texto_do_colaborador(p)` (`chamados/models.py:3038-3061`, `services/janela_colab.py:96-108`, `services/fio.py:252-279`). Mede classe exposta, divergência histórica [nao verificado].

Nenhuma obra independente abre. Todos os itens dispensam `!`; eventual correção de seletor cruza a Central/supervisor e integra a dona.

## 02/01 07:03 · sessao e53cc39c2479 · - · - · origem=Ronald (tmux)

2653 — E4B-SCA-25: **JA FAZ**, teto 0 voltas. Pousada em 06/12, 15:50, dd003c450, deploy OK (app/docs/RELATO.md:7370). A linha atual é app/docs/BACKLOG.md:2648.

Caso histórico: col246, 01/11, 25 colab-dia na classe em 13/11. Horário real [nao verificado]. O teste sintético reproduz chamado 36424, célula 136215, batidas 10:04, 15:04, 16:06, 22:08. O consumidor passa de `em_analise` para `resolvido/sistema`, sem duplicar nota no replay (app/ponto/tests/test_o_outbox_celula.py:808–934). Produção atual [nao medido].

Correção pelo consumidor e juiz CSF, incluindo guardas de lavra, marco, relógio, regeneração e conversa (app/chamados/reconciliador.py:1775–1850, app/ponto/supra_juiz.py:679–716,808–819). Regen deixa pedido explícito e baixa financeiramente ou registra veto (app/ponto/portas/celula.py:1751–1780, app/chamados/reconciliador.py:1744–1770). Cruza PIRÂMIDE (app/core/juizes.py:320), fechamento e vínculo; migration existente app/escala/migrations/0045_eventocelula_pedido_recalculo.py:7. Nenhuma construção nova indicada.

Cortes O168-JUIZ-CSF e O168-JUIZ-DO-VEREDITO vigentes (app/docs/CORTES.md:879–880). Contrato único substituiu desenho anterior em 05/12; PACOTE-0612 autorizou decisão técnica e vedou trava geral de empresa. Ronald soltou a árvore em 06/12 às 15:50 (app/docs/PROMPTS.md:3549,3574,3591). Espera palavra específica posterior [nao verificado].

Sonda estrita SC-A, leitura apenas: `CelulaDia.objects.filter(chamados__in=qs_na_fila(agora=a).filter(modulo_origem__in=FURO_MODULES),veredito='cobranca_indevida').select_related('colaborador__empresa').distinct()`. Para cada célula, `fim=janela_atual(c.data,c.colaborador.empresa)[1]`; acumular distintos `(colaborador_id,data)` por `(fim.year,fim.month)` nos dois períodos pedidos. Contar IDs e pares. Campos conferidos em app/chamados/models.py:65–67 e app/escala/models.py:1982,2069; fila app/chamados/services/painel.py:162,191; conceito de lâmpada acesa app/chamados/services/vigia_fio.py:318–368; janela app/ponto/janelas.py:72. Sonda A2 original [nao verificado].

## 02/01 07:03 · sessao d638a6e51bba · - · - · origem=Ronald (tmux)

**2110 — ESPERA PALAVRA.** Encerrada sem pouso em 07/11, teto de duas voltas consumido. A chamada dinâmica permanece em `bin/gerar_estado.py:141-146`. A reabertura depende do Ronald. Pergunta: autoriza reabrir OTIMIZA-3-LOADER? `app/docs/BACKLOG.md:2110`, `app/docs/PROMPTS.md:1893`, `app/docs/RELATO-ARQUIVO.md:47422`. Corte específico em CORTES.md [nao verificado].

**2139 — JA FAZ.** L-125 aplicada em `app/ponto/services/cluster_espurio.py:15-79`. Com 15 dias e assinatura presente, preserva o chamado. Sem assinatura medida, fecha. Testes em `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74-85`. Medida de 17/12: quatro vivos, nenhum sem fato medido. `app/docs/BACKLOG.md:2141`. Sonda pelo `contador_cluster_encerrado_sem_lastro()['pks']`, agrupando colaboradores e dias pelo juiz `dia_do_fato`. `app/ponto/services/cluster_espurio.py:90-149`, `app/chamados/juizes.py:92`.

**2144 — JA FAZ**, com pendências classificadas abaixo. Pousada em 05/11. A porta remarca pelo escritor único, com trava, limpeza pela origem e veto traduzido em erro. `app/docs/BACKLOG.md:2144`, `app/ferias/views.py:741-756`, `app/ferias/services.py:711-763`.

| Pendência 2144 | Saída | Prova |
|---|---|---|
| Concorrência no mesmo agendamento | JA FAZ | `app/ferias/services.py:636-659` |
| Concorrência entre períodos | FECHAR | Zero sobreposições em 109 pessoas. `app/docs/RELATO.md:7036` |
| Órfãs | LISTA AO DP | Contador existente, 54 pessoas/59 dias e 2 pessoas/5 dias em 13/12. `app/docs/BACKLOG.md:767` |
| Veto 500 | JA FAZ | `app/ferias/views.py:749-752` |
| Remarcação sem trilha | LISTA AO DP | 33 registros, fechada em 26/12. `app/docs/BACKLOG.md:3074` |
| Relógio misto | FECHAR | Remarcação recebe dia da borda. `app/ferias/services.py:719-747` |
| Confirmação herdada | FECHAR | Preservação deliberada. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118` |
| Selo AST | FECHAR | Selo parcial, dano [nao medido]. `app/ferias/test_remarcar_limpa_janela_f346.py:203-229` |

Sonda das órfãs validada pelo formato real de `ferias_espelho_x_agendamento()` em `app/ferias/services.py:135-165`. O primeiro resultado contém PKs de `Ausencia`; o segundo contém pares de PK de agendamento e data. Nenhuma das três entradas abre obra independente.

## 02/01 07:00 · sessao cbb34ca7f12e · IMPORT-TARDIO-PREMISSA-DO-TOPO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: seguir para pouso | onde: bin/import_tardio_contra_o_ar.py:208

**1. O bloqueio fechou nos dois sentidos.**

- Falso verde: o fecho conserva os imports internos do módulo velho, alcançando a tela que ele ainda pode carregar. `bin/import_tardio_contra_o_ar.py:208`.
- Falso vermelho: o corpo novo de um módulo já carregado fica fora do julgamento daquele servidor. `bin/import_tardio_contra_o_ar.py:213-216`.
- Os dois defeitos plantados foram rejeitados respectivamente pelos casos i e j. `x_3_defeitos.txt:4-5`.

**2. Cada servidor usa o corpo certo.**

- `b` fecha os imports de topo do commit no ar, separadamente por URL. `bin/import_tardio_contra_o_ar.py:206-207`.
- Em `t`, a união de dicionários dá precedência ao corpo velho dos módulos de `b`. Os demais recebem topo e corpo novos. A subtração de `b` deixa somente os módulos lidos tarde. `bin/import_tardio_contra_o_ar.py:208`.
- `boot` e `tarde` guardam os pares por servidor. O julgamento exige `m in t` naquele mesmo par. Um módulo pode, portanto, ter corpo velho na UI e novo no core. `bin/import_tardio_contra_o_ar.py:209-218`.

**3. Regressão em caso real.**

- Procurei nas portas de upload de foto e de disputa. Não encontrei resposta errada nova demonstrável. `app/api/views_core.py:842`, `app/api/views.py:869`, `app/chamados/views_disputa_admin.py:11`.
- Das 38 peças fornecidas, duas foram acusadas e 36 ficaram verdes. As duas acusações foram consideradas corretas no dado fornecido. `x_5_pecas.txt:1-38`.
- A equivalência da corrida sem argumento é compatível com o código e com a medição informada. `bin/import_tardio_contra_o_ar.py:231-246`. Comparação executada nesta cópia [nao verificado].

**4. Os casos novos do selo.**

- g: prova que o topo novo não altera o fecho da subida. `bin/tests/test_import_tardio_contra_o_ar.sh:73-74`.
- h: prova a recusa quando nenhum fecho de subida existe. `bin/tests/test_import_tardio_contra_o_ar.sh:79`.
- i: prova que a aresta interna velha continua alcançando a tela, mesmo apagada do disco novo. `bin/tests/test_import_tardio_contra_o_ar.sh:75-76`.
- j: prova que o import interno novo do módulo carregado não é julgado. `bin/tests/test_import_tardio_contra_o_ar.sh:77`.
- k: exercita tanto o caminho relativo até a tela quanto o import relativo que deve ser acusado. `bin/tests/test_import_tardio_contra_o_ar.sh:53,78`.

Os cinco defeitos correspondentes foram rejeitados, e ambas as curas passaram. `x_3_defeitos.txt:2-6,11-13`.

**5. Tetos e mensagem.**

- Instrumento: **90/90** linhas acrescentadas pelo diff fornecido. `x_1_diff.txt:13`.
- Selo: **36/45** linhas acrescentadas. `bin/tests/test_import_tardio_contra_o_ar.sh:44-79`.
- A comparação direta contra `f600735826` ficou [nao verificado]. A cópia não contém histórico Git.
- A mensagem descreve a mudança implementada. Os 48 verdes históricos continuam [nao verificado]. A acusação da peça 2 consta em `x_5_pecas.txt:2`.

**Fila — 1 item**

- Acrescentar um caso com o mesmo módulo tendo corpos internos diferentes nos dois servidores. O caso d prova a separação pelo topo, enquanto i e j provam a conservação do corpo velho. `bin/tests/test_import_tardio_contra_o_ar.sh:68-77`.

Limite da conferência: solicitei por engano uma janela de 149 linhas, cuja saída foi truncada. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 06:56 · sessao 06a61b607157 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: concluir a prova na pista | onde: app/chamados/tests/test_fila_por_causa.py:97

**1. Bloqueio fechado.** As quatro filhas herdam o relógio congelado. As duas classes independentes consultam apenas constantes. Nenhuma classe mantém leitura da hora real. (`app/chamados/tests/test_fila_por_causa.py:44-119,132,182,209,248`)

**2. Preparação preservada.** Nenhuma das quatro filhas sobrescreve `setUpTestData`, `setUpClass`, `setUp` ou `tearDown`. (`app/chamados/tests/test_fila_por_causa.py:132-326`)

**3. As provas mantêm seu sentido.**

- Partição exclusiva: o vínculo cobre os sete dias da semana desde 2020, inclusive as datas de 07 a 10/08/2026. (`app/chamados/tests/_vinculo_do_dia.py:15-26`, `app/chamados/tests/test_fila_por_causa.py:134-179`)
- Feriados: o nacional alcança, Curitiba fica de fora e Londrina alcança. A comparação continua sendo feita pelo município do vínculo. (`app/chamados/tests/test_fila_por_causa.py:182-206`, `app/core/feriados.py:57-67`)
- Toques: 10, 11 e 12/08 pertencem à mesma semana. 03/08 pertence à anterior. Permanecem as exigências de três chamados para um toque e dois chamados para dois toques. (`app/chamados/tests/test_fila_por_causa.py:221-241`, `app/chamados/services/fila_por_causa.py:312-318`)

**4. Mensagem correta.** Descreve a hora fixa na gaveta, o congelamento na base das quatro classes e a retirada da lista. (`app/core/tests/test_smoke_gaveta_do_posto.py:101`, `app/chamados/tests/test_fila_por_causa.py:97`, `app/core/tests/testes_sem_relogio.txt:78-79`)

Resultado da execução na pista [nao verificado].

## 02/01 06:53 · sessao d74c80f9d945 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: conferir freezegun e rodar na pista | onde: app/chamados/tests/test_fila_por_causa.py:97

- **J-1.** Decorador transferido para `_Base`, com uma linha adicionada e uma removida. Teto respeitado. (`app/chamados/tests/test_fila_por_causa.py:97,248`)
- **J-2.** O feriado usa `self.DIA`, os toques usam semanas derivadas dessa data e o lote usa datas fixas. Nenhum ajuste adicional necessário pela leitura. (`app/chamados/tests/test_fila_por_causa.py:186,225,235,249-250`)
- **J-3.** `FormaDaParticaoTest` e `GavetaDeSobraTest` consultam apenas constantes. (`app/chamados/tests/test_fila_por_causa.py:44-94`)

**RED por leitura:** na BASE, três subclasses herdavam a preparação com relógio real. O mutante é devolver o decorador à classe do lote, restaurando essa falha. (`app/chamados/tests/test_fila_por_causa.py:119,132,182,209,248`)

O freezegun está declarado em `app/requirements.txt:43`, mas não foi localizado no ambiente Python disponível. A implementação de `setUpClass` e `tearDownClass` permanece [nao verificado].

Diff entregue na cópia. Suíte e banco não executados. Sem commit. [nao verificado]

## 02/01 06:50 · sessao 5ec0a8562495 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: congelar o relógio da classe _Base | onde: app/chamados/tests/test_fila_por_causa.py:118

**1. Gaveta do posto — correta.**

- A classe congela em 02/01/2027 às 12h UTC. `hora(8)` corresponde a 23/12/2026 às 8h de Brasília. A ligação já está vigente no instante congelado. (`app/core/tests/test_smoke_gaveta_do_posto.py:91`, `app/chamados/tests/test_resolver.py:43`, `app/core/tests/test_painel_campo.py:34-40`).
- A conta é criada sem fim de vigência e continua habilitando Ana a receber o posto. (`app/colaboradores/tests/test_ligacao_conta.py:35-42`, `app/colaboradores/services/estrutura.py:441-444,465-484`).
- A prova mantém as duas portas, duas cascas, teclado, celular, leitor, identificação da supervisora e 30 avisos. Nenhum caso foi retirado. (`app/core/tests/test_smoke_gaveta_do_posto.py:63-85,121-134`).

**2. Selo — verde pela regra implementada.** [nao verificado]

- Varredura estática de 2.858 arquivos. Encontrei 422 nomes soltos e 422 na lista, com diferença vazia nos dois sentidos. (`app/core/tests/test_selo_teste_sem_relogio.py:24-74`).

**3. Retirada prematura — bloqueia.**

- O único nome retirado foi `test_fila_por_causa.py`. O selo aceita a retirada porque qualquer ocorrência de `freeze_time` dispensa o arquivo inteiro. (`app/core/tests/testes_sem_relogio.txt:77-79`, `app/core/tests/test_selo_teste_sem_relogio.py:28-35`).
- Entretanto, `_Base` ainda chama `timezone.localdate()` sem congelamento. Três classes herdam essa preparação. Somente `ParticaoEmLoteTest` está decorada com `freeze_time`. (`app/chamados/tests/test_fila_por_causa.py:97-118,131,181,208,247-248`).
- A retirada satisfaz o varredor, mas contraria a regra declarada da lista. (`app/core/tests/testes_sem_relogio.txt:1-3`).

**4. Mensagem do commit — fila 1.** [nao verificado]

- A afirmação de que a fila por causa parou de ler a hora real precisa ser corrigida. (`x_1_diff.txt:9`, `app/chamados/tests/test_fila_por_causa.py:118`).

Resultado da execução na pista [nao verificado]. Sem contá-lo como falta.

_3497 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
