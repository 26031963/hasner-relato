# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 16:15** · publicado em **01/01/2027 16:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 16:15 · sessao 35dd37deee84 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir rolagem da Folha e devolução do foco | onde: app/static/css/hasner-ponto.css:413

**Bloqueios**

1. **Folha cheia:** O bloco O que fazer pode trazer um parágrafo por dia da competência. Com 31 dias, pode ultrapassar a altura disponível. O cabeçalho não encolhe e a gaveta esconde o excesso. Antes, a gaveta inteira rolava. Abas e informações podem ficar inacessíveis. `app/templates/folha/_retrato_o_que_fazer.html:91-95`, `app/templates/colaboradores/partials/painel_colaborador.html:9`, `app/static/css/hasner-ponto.css:413-419`. Reprodução no navegador [nao verificado].
2. **Foco dentro de Postos:** o botão Abrir é destruído quando seu conteúdo é substituído pela ficha. Ao fechar, a condição `isConnected` impede devolver-lhe o foco e G-4 fica incompleto. `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/core/_drawer_generico.html:17,28,109`.

**Portas e preservação**

- Colaboradores e Postos usam endereço iniciado por `/colaboradores/`, produzido pelo mesmo chamador. `app/templates/core/_drawer_generico.html:128-147`.
- Benefícios usa endereço literal compatível. `app/templates/colaboradores/beneficios_lista.html:86`.
- As quatro portas da Folha usam a rota correta, inclusive Raio-X com a competência. `app/templates/folha/_gestao_lista.html:36`, `_gestao_colunas.html:18`, `_retrato_lista.html:61`, `_retrato_raiox.html:68-70`.
- Central abre a ficha completa dos chamados. `app/templates/chamados/painel_gestao.html:463-468`.
- Gestão de campo e Supervisores usam suas próprias rotas. `app/core/urls.py:58-60`, `app/templates/core/partials/_supervisores_script.html:578-585`.
- GPS monta o mapa diretamente. Escala abre o detalhe cadastral. `app/static/js/geo-colab-map.js:28-51`, `app/templates/escala/_quem_usa.html:12`.
- Posto, Vincular e as outras gavetas conservam seus títulos e molduras. `app/templates/core/_drawer_generico.html:15-21,39-45`.
- Existe o caminho antigo de hospedagem fora da gaveta, mas nenhum hospedeiro ativo foi localizado. `app/templates/core/_drawer_generico.html:138-146`. Uso em produção [nao verificado].
- Nome inteiro no cabeçalho, matrícula, CPF, cargo, foto e contador preservados. `app/templates/colaboradores/partials/_cabecalho_drawer.html:17-43`.
- A volta continua identificando a mesma pessoa e reabrindo Espelho. `app/templates/core/_posicao_volta.html:147-151`, `app/templates/core/_drawer_generico.html:148-154`.
- Os leitores de título da Gestão de campo, Supervisores e Escala tratam de outras gavetas. `app/core/tests/test_smoke_painel_campo.py:109`, `app/core/tests/test_smoke_supervisao_campo.py:1038`, `app/templates/escala/tipos_lista.html:105-110`.
- Reativar mantém condição, confirmação, POST, CSRF e proteção de cadastro. `app/templates/colaboradores/partials/painel_colaborador.html:23-29`, `app/colaboradores/views.py:1707-1722`.
- Empresa, posto, revisão, praça, escala, vigência, admissão, situação e senha permanecem. `app/templates/colaboradores/partials/painel_colaborador.html:74-120`.
- Login, onboarding, instalação, data de instalação e último acesso conservam expressões e cores. `app/templates/colaboradores/partials/painel_colaborador.html:124-164`, `app/static/css/hasner-ponto.css:443-450,556-558`.
- Perfil, Editar e Vincular mantêm os destinos. `app/templates/colaboradores/partials/painel_colaborador.html:11-22`.
- As quatro abas passaram nas duas alturas desktop fornecidas. X, Esc e fundo devolvem o foco na lista. `app/colaboradores/tests/test_gaveta_da_ficha.py:54-68,115`.
- Nenhuma colisão das novas classes localizada. `app/static/css/hasner-ponto.css:435-453`.

**Fila**

1. Lista vazia, sem paginação e paginação inteira no celular ainda sem prova geométrica. `app/colaboradores/tests/test_lista_no_modelo.py:31-35`.
2. A caixa de mensagens integra o conteúdo rolável, antes da lista de mensagens. Visibilidade com mensagens extensas [nao verificado]. `app/templates/colaboradores/partials/painel_colaborador.html:185-211`.
3. Rolagem das quatro abas no celular [nao verificado]. Há tratamento responsivo em `app/static/css/hasner-ponto.css:455-458`.
4. GPS testado sem coordenadas, deixando o mapa real sem prova nessa troca. `app/colaboradores/tests/test_gaveta_da_ficha.py:69-73`.
5. Escala vigente e Status APP positivo merecem prova com resposta real da view. O teste injeta dados positivos no HTML. `app/colaboradores/tests/test_gaveta_da_ficha.py:45,109-110`.
6. As seis contagens de consultas são impressas, sem comparação automática com a BASE. `app/colaboradores/tests/test_gaveta_da_ficha.py:105-108`. Igualdade numérica [nao verificado].

**Placar, teto e Proibido**

- Os 18 defeitos plantados foram registrados como pegos pelo teste certo. `x_6_placar_inteiro.txt:12-29`. As mensagens individuais das falhas [nao verificado]. [nao verificado]
- Foram registrados 1.032 testes, com o vermelho de `cura_nav0` e as repetições verdes fornecidas. `x_6_placar_inteiro.txt:1-11`, `x_5_placar.txt:1-3`. [nao verificado]
- Pelo patch fornecido, produto 120 − 12 linhas movidas = **108/110**; testes **130/130**. Conferência independente contra Git [nao verificado]. [nao verificado]
- Nenhuma alteração de view, rota, gravação, migration ou cabeçalho comum consta no patch fornecido. `app/colaboradores/views.py:1158,1711`.
- RED anterior, fotografias e leitura final APROVA-DIFF [nao verificado].

## 01/01 16:08 · sessao 5b56d28a8cf6 · ENTRADA-LOTE44-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/escala/management/commands/termometro_regua.py:35

O resíduo confirmado é o `ativa=True` do termômetro. O dano decorrente dele em produção permanece [nao verificado]. A catraca ainda prevê esse leitor em app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:41.

### Critério comum aos 20 itens

- Impacto em 12/2026 e 01/2027: **[nao medido]**. Banco, logs originais e hash Git indisponíveis [nao verificado]. As medidas abaixo são históricas, registradas na cópia.
- Teto de construção para todas as entradas: **zero voltas**. Nenhuma reuniu prova para nova obra. Motor v2, exportada, alteração de escala/vínculo e migration exigem autorização específica. CLAUDE.md:123,259-283; app/docs/CORTES.md:1208.
- Consultas propostas, sem execução: para `(mes,ano)` em `[(12,2026),(1,2027)]`, usar `i,f=janela_fechamento(mes,ano,colaborador.empresa)` e limitar `f` a hoje. Contar `len(S)` dias-colab e `len({c for c,d in S})` pessoas, sendo `S` o conjunto de pares distintos da competência. app/ponto/janelas.py:22-66.
- Para as sondas, `C=ChamadoColaborador.objects.all()`, com dia pelo juiz `dia_do_fato(ch,fortes=True)`; `Q=PerguntaDisputa.objects.filter(data_evento__isnull=False,conversa=False)`; `G=CelulaDia.objects.filter(data__range=(i,f))`. Dias sem identidade ficam à parte. app/chamados/models.py:52-83,3051-3077; app/chamados/juizes.py:92,373; app/escala/models.py:1978-1992.

### Leitura e sondas por item

**1902 — PERGUNTA-RESPONDIDA-E-MARCO-ACESO.** Pousada. Fixture de 15/10: resposta 19:02, luz 19:00, diferença 2 min, morre; resposta 19:06, diferença 6 min, permanece viva para o admin. Código concorda com a regra. Sombra 25/10: 670→654 vivas. app/chamados/tests/test_pergunta_respondida_e_marco_aceso.py:20,57-63; app/chamados/juizes.py:1537-1658; app/docs/BACKLOG.md:1902.
- Sonda: em `Q`, `r=DecisaoPergunta.composta(p)`; selecionar `pergunta_respondida(r) and _resposta_concorda_com_a_luz(p,r.resposta_colab) is True and pergunta_viva(p)`. Contar por `_dia_de_turno_da_pergunta(p)`. app/chamados/models.py:5184; app/chamados/juizes.py:373,1537,1772.

**1906 — CASA-CHAMADO-C3.** Seis dos sete crons atendidos. Termômetro conserva `ativa=True`; tem regime diário de PRAZO autorizado em 27/10. Em 25/10: 7/1.908 turnos mudaram de vínculo, 38/3.712 no vigia sem mudança de saída. Hora e caso individual [nao verificado]. app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:27-42; app/docs/RELATO-ARQUIVO.md:50370-50377; app/docs/CORTES.md:801.
- Sonda: em `G`, comparar `getattr(escala_vigente(x.colaborador_id,x.data),'pk',None)` com `EscalaColaborador.objects.filter(colaborador_id=x.colaborador_id,ativa=True).order_by('pk').values_list('pk',flat=True).first()`. Mede divergência de vínculo, não dano no escore. app/escala/servico_jornada.py:15; app/escala/models.py:1130-1143.

**1907 — CASA-ESCALA-E4.** Arquivada FEITA. Juíza única e C6 administrativo. Fixture 21–30/09, 08:00–17:00, vínculo desativado sem fim: preserva os dez DNA, como devido. Medida de 25/10: 22 vínculos, 18 pessoas, 143 células; limbo 46/46 iguais. app/escala/alimentacao.py:205-246; app/escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:52-63; app/docs/RELATO-ARQUIVO.md:50304-50311.
- Sonda: `G.filter(escala_geradora__ativa=False,escala_geradora__data_fim__isnull=True).values_list('colaborador_id','data').distinct()`. Cadastro irregular já cabe na lista C6. app/escala/services/cadastro_realidade.py:355-370.

**1909 — PAR-RELAMPAGO-PELO-TURNO.** Pousada 27/10. Detector pergunta `par_completo`, que considera o turno encerrado. Medida 25/10: zero escritas em sete dias, 40 em 30 dias. Pessoas, dias e horário do caso [nao medido]. app/ponto/management/commands/detectar_par_relampago.py:238-258; app/ponto/turnos.py:2280-2340; app/docs/BACKLOG.md:1909.
- Sonda: `pares_relampago(c,f,(f-i).days)` e `varrer_pares_embutidos(c,f,(f-i).days,janela=janela,agora=agora)`, com `janela=par_completo_da_janela(c,i,f,agora=agora)`; aplicar `par_completo(...,com_dia=True)` aos pares. Contar o dia devolvido pelo juiz. app/ponto/management/commands/detectar_par_relampago.py:238-258.

**1911 — TERMOMETRO-VIRA-LISTA.** Arquivada FEITA. Em 25/10, chamado #16329 alternava com escore 73/80%; a saída correta é C7. Cura das 21h: 58→66 pessoas na lista, zero avisos antigos vivos. Sombra original: 111+14 pares de troca. app/escala/services/regua_na_lista.py:6-62; app/escala/services/cadastro_realidade.py:374-388; app/docs/RELATO-ARQUIVO.md:50230-50235.
- Sonda: `C.filter(modulo_origem='regua_suspeita',status_local__in=['aberto','em_analise'],criado_em__date__range=(i,f))`. Histórico da lista: pares `(int(c),s.data_ref)` para chaves de `s.detalhe['por_colab']` em `MetricaSnapshot.objects.filter(chave='termometro_regua',escopo='frota',data_ref__range=(i,f))`. app/chamados/models.py:52-84; app/inteligencia/models.py:81-96.

**1912 — FECHADOR-POR-BATIDA.** Pousada. Fixture 20/10: E 07:02 não resolve cobrança da S 17:00. Lâmpada é a autoridade comum do cron e API. Em 26/10, 1 de 67 reaberto. app/ponto/tests/test_detectar_fecha_so_com_marco_aceso.py:72-118; app/ponto/services/entrada_sincronizada.py:19-36; app/docs/BACKLOG.md:1912.
- Sonda: em `C.filter(modulo_origem='batida_ausente',via_encerramento='sistema',resolvido_em__isnull=False)`, selecionar `marcos_acesos_do_dia(ch,d) is False and not houve_fato_novo(ch.colaborador_id,d,ch.resolvido_em)`. São candidatos a fechamento indevido. app/ponto/services/lastro.py:215-237; app/ponto/services/cartorio.py:387-410.

**1913 — REABRIR-PREMISSA-DO-MARCO.** MORTA. Fixture 15/10: E 08:01 acesa, S 17:00 apagada; renasce uma cobrança pela S, corretamente. A proposta impediria cobrar a saída. Em 26/10: 1/251 chamados na forma do achado; 107/1.111 pares eram reaberturas legítimas. app/chamados/tests/test_reabrir_pergunta_o_marco.py:57-72; app/docs/RELATO-ARQUIVO.md:50181-50187.
- Sonda: chamados encerrados de furo com `marcos_acesos_do_dia(ch,d) is True` e `ch.recusa_da_reabertura()[0] is None`; conferir marco novo antes de atribuir erro. app/chamados/models.py:1424-1469.

**1914 — CONTADOR-DE-ESCRITA-POR-CRON.** Arquivada FEITA. Em 26/10 às 09:14: 1.528 escritas em sete dias; #28571 regravado 385 vezes. Atualmente a relação de juízes por varredura está vazia. app/chamados/services/vigia_loop.py:71-100; app/config/crons.py:2196-2260; app/docs/RELATO-ARQUIVO.md:50053-50067.
- Sonda: `escritas_por_cron(dias=(f-i).days+1,agora=fim_do_dia,crons=nomes_dos_12_crons)` da tabela histórica citada. Para pessoas/dias usar `LogAuditoria.objects.filter(ator__in=atores,modelo='ChamadoColaborador',criado_em__date__range=(i,f)).values_list('objeto_id','criado_em__date')`, juntando `objeto_id` ao chamado. Escritas sem trilha ou sem pessoa identificável [nao verificado]. app/core/models.py:349-372.

**1915 — BUILDER-POR-POSTO.** Arquivada FEITA. Em 26/10 às 10:16: 180 grupos, soma 560, total geral 560. Filtro múltiplo, PDF com totais e primeira coluna Posto no CSV agrupado. app/relatorios/views.py:1414-1429,1476-1559; app/docs/RELATO-ARQUIVO.md:50071-50075.
- Sonda do universo atual: `Colaborador.objects.filter(situacao='ativo',posto_id__in=postos).values_list('pk',flat=True).distinct()`. O relatório não tem recorte temporal. Pessoas e dias de uso incorreto por competência [nao verificado]. app/colaboradores/models.py:324-327; app/relatorios/views.py:1495-1535.

**1916 — O249.** Absorvida pela PAR-RELAMPAGO-A-LISTA-DO-ADMIN. Col112 13/10, par de 23 s; col962 25/09, 14 s. A lei posterior manda preservar as marcas e entregar a decisão ao admin. Estoque de 25/11: 20 casos abertos, 51 exportados para Pauta DP. app/docs/BACKLOG.md:1916,2706; app/ponto/services/par_relampago_na_lista.py:225-259.
- Sonda: `{(s['colab_id'],s['dia']) for s in pendentes(agora=agora) if competencia_do_fato(Colaborador.objects.get(pk=s['colab_id']),s['dia'])==(mes,ano)}`. Conta sinais atuais da lista. app/ponto/services/par_relampago_na_lista.py:369-405; app/ponto/services/fechamento.py:2015-2022.

**1918 — ADMIN-RESOLVE-FLAP.** Curada pela 1921. Em 26/10, #34127 às 11:40:23.676 dizia resolvido na trilha e permanecia em análise no banco. Correto: estados coincidentes. Causa: reentrada no escritor; 207/18.744 chamados medidos inicialmente. app/docs/RELATO-ARQUIVO.md:49953-49959,50012; app/chamados/models.py:312-335.
- Sonda: `C.filter(pk__in=trilha_x_banco()['chamados'])`, por dia do fato; para laços, usar os chamados de `trocas_de_estado_em_loop(horas=24,agora=agora)`. app/chamados/services/vigia_loop.py:19-65,102-129.

**1919 — ATA-X-TURNO.** Fechada 26/10. Col33 03/10, saída 08:59 no dia seguinte: antes órfã, correto acender saída da jornada iniciada dia 03. Sombra inicial: 593 dias/154 pessoas; cura da saída alterou 46 células de dez pessoas, seis saíram da retenção. app/escala/utils.py:2137-2227; app/docs/BACKLOG.md:1919; app/docs/RELATO-ARQUIVO.md:50000; L-115, app/docs/LEIS.md:158.
- Sonda: para cada `x` de `G`, comparar lâmpada `hf/S` de `x.ata` com ata nova de `ata_do_dia` sobre grade recomposta por `montar_grade_prevista_periodo`, usando `batidas_apuraveis` e `turnos_do_colab(c,i,f,ate=agora)`. Contar saída de turno fechado apagada na gravada e acesa na nova. app/ponto/services/cartorio.py:770,1377-1403; app/ponto/marcos.py:32-45.

**1920 — ATA-X-TURNO-ENTRADA.** Fechada. Col288 04/10, E 13:41 contra 11:00: 161 min de atraso, entrada deve acender como atrasada. Cura da sombra: 12 dias/dez pessoas, minutos idênticos. Mesma sonda 1919 com lâmpada `hi/E`. app/escala/utils.py:524-659; app/docs/BACKLOG.md:1920; L-084, app/docs/LEIS.md:118.

**1921 — CONTRATO-19-DE-VOLTA.** Fechada em 26/10 às 21h. Mesmo caso #34127. Trilha passou a anteceder o save dentro do atomic; legado 210→0, contratos 19/20. Usar a sonda `trilha_x_banco` de 1918. app/chamados/models.py:312-335; app/docs/BACKLOG.md:1921.

**1922 — FECHAR-PERGUNTA-A-PREMISSA.** Pousada. Fechar/reabrir compartilham `para='folha'`; dedup preserva a cobrança sobrevivente. Medida 27/10: 335 fechamentos recusáveis, 65 com irmã viva, 270 sem. FIO-LE-O-JUIZ também pousou. A renomeação pendente segue sem dano demonstrado. app/chamados/models.py:696-741,811-855,1457-1458; app/docs/RELATO-ARQUIVO.md:49911; app/docs/BACKLOG.md:944,1922.
- Sonda: em chamados vivos de furo, `not ch._gate_premissa_do_fechamento(registrar=False)` conta recusas; `ch.reconciliaria()` consulta o fechamento completo. app/chamados/models.py:713-741,811-855.

**1923 — R1-A-i-FILTRO-DATA-CIVIL.** Fechada. Col218 15/10, cauda 16/10 03:15–05:00: 105 min pertencem ao turno de 15/10. Mapa do juiz agora antecede `montar_periodos`. DIFF 26/10: somente col922, antecipada 5,92→2,54 h. app/ponto/motor_calculo_v2.py:739-745,2765-2781; app/docs/RELATO-ARQUIVO.md:49997-50003; L-085, app/docs/LEIS.md:119.
- Sonda: `R=autoridade_do_periodo(c,i,f,competencia=(mes,ano)).resultado`; procurar turno fechado com entrada civil diferente de `t.data_turno`, `t.data_turno in R.datas_falta` e período correspondente ausente em `R.periodos+R.periodos_ft`, pela chave `R.dia_da_jornada[id(p)]`. app/ponto/services/espelho.py:1057; app/ponto/motor_calculo_v2.py:208-214,301-329.

**1924 — S-ORFA-EM-ABERTO.** Pousada. Col37 05/10: S órfã 02:00, par 03:00–07:01, 241 min; faltou E 19:00, portanto EM ABERTO com os mesmos minutos. Medida 26/10: 74 dias/47 pessoas, nenhuma retenção adicional. app/ponto/turnos.py:241-253; app/ponto/services/dia_decidido.py:347-356; app/docs/RELATO-ARQUIVO.md:49449; app/docs/BACKLOG.md:1924.
- Sonda: `datas_saida_orfa(turnos_do_colab(c,i,f,ate=agora),i,f)`, confrontadas com `resumo_abertos_do_periodo` e decisões humanas. app/ponto/services/espelho.py:393-410.

**1925 — COL174-FECHA-AO-NASCER.** Duas metades fechadas. #34869, 25/10 21:15:16, nasceu e fechou no mesmo segundo, apesar de três marcos apagados. Frequência 19–25/10: 9–18/dia; em 26/10, zero. Segunda metade resolvida pela 1926. app/docs/BACKLOG.md:1925; app/ponto/management/commands/detectar_ausencias.py:406-410,845-883.
- Sonda: `C.filter(modulo_origem='batida_ausente',via_encerramento='sistema').annotate(a=TruncSecond('criado_em'),b=TruncSecond('resolvido_em')).filter(a=F('b'))`. Campos confirmados em app/chamados/models.py:52-83.

**1926 — CELULA-CONCORDE-NO-MEIO-DO-TURNO.** Fechada. Col174 25/10, turno 21:00–05:00, célula 131144 concorde às 02:27; correto rejulgar após 05:00. Encerramento passou a integrar a impressão. Em 27/10 houve rejulgamento de 18 células/13 pessoas; saldo das 12 inicialmente citadas [nao verificado]. app/ponto/services/cartorio.py:504-544,1654-1667; app/docs/BACKLOG.md:1926,1946.
- Sonda: `G.filter(veredito='concorde',veredito_via='cartorio',ata__n_missing__gt=0,julgada_em__isnull=False)` onde `not dia_encerrado(c,x.data,agora=x.julgada_em)` e `dia_encerrado(c,x.data,agora=agora)`. app/escala/models.py:2042,2069-2077; app/ponto/turnos.py:2135-2180.

**1927 — DIAPAGO-ATRAS-DA-RETRATACAO.** Pousada. Col43 26/09, retratação em 26/10 às 11:22, DiaPago ainda 4 h. Relavra pela porta corrigiu para zero; fechamento 188,07→184,07 h. Um dia afetado entre 16 examinados. app/ponto/registro_batida.py:399-409; app/docs/RELATO-ARQUIVO.md:49990-49995.
- Sonda: para `b` em `Batida.objects.filter(retratada_em__isnull=False)`, obter dias de `julgar_evento_da_batida(b,reapresentar=True).dias`; selecionar `DiaPago.objects.filter(colaborador_id=b.colaborador_id,mes=mes,ano=ano,data=d,tipo='dia',lavrado_em__lt=b.retratada_em)`. app/ponto/turnos.py:3382-3421; app/ponto/models.py:72,320-327,385.

### Cruzamentos e cortes

- 1902, 1906–1907, 1909, 1913, 1919–1920, 1922–1926 compartilham autoridades declaradas da PIRÂMIDE em `app/core/juizes.py:218-253,302,1345,2506-2642`. A 1912 cruza diretamente livro dos toques e ESMERIL-V2 em `app/api/views.py:803` e livro em `app/api/views_core.py:786`. A 1916 usa a porta administrativa em `app/ponto/views.py:3570`.
- A 1923 toca a autoridade do motor v2. O280 recebe as dívidas dos 14 sítios do motor e três do fechamento. O restante da DIA fica sem vez até nova palavra do Ronald. Pergunta, caso surja resíduo comprovado: **Autoriza retomar esse sítio da DIA fora do O280?** app/docs/CORTES.md:3691-3709,3750-3756.
- REGISTRO-LIMPO arquiva as feitas, absorvidas e mortas; item sem prova retorna somente com caso real pela entrada. Nenhum construtor de código liberado pelo corte. app/docs/CORTES.md:1094.
- Cruzamento direto dos demais itens com arquivos guardados de aparência, HAIKU e AEJ [nao verificado]. O AEJ continua exigindo outra palavra do Ronald para construção. app/docs/CORTES.md:4950-4967.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1902 | Resposta e luz | JA FAZ | Concordância mata pergunta | app/chamados/juizes.py:1658 |
| 1906 | Seis crons | JA FAZ | Migrações presentes | app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:27 |
| 1906 | Termômetro | FECHAR | Resíduo sem dano atual provado | app/docs/CORTES.md:801 |
| 1907 | Juíza e cadastro | JA FAZ | Vigência única e lista C6 | app/escala/alimentacao.py:205 |
| 1909 | Par completo | JA FAZ | Pergunta ao turno encerrado | app/ponto/turnos.py:2280 |
| 1911 | Régua | JA FAZ | Lista C7 lê escore | app/escala/services/cadastro_realidade.py:374 |
| 1912 | Fechador | JA FAZ | Lâmpada compartilhada | app/ponto/services/entrada_sincronizada.py:34 |
| 1913 | Reabertura por marco | FECHAR | Proposta impediria cobrança legítima | app/docs/RELATO-ARQUIVO.md:50181 |
| 1914 | Contador | JA FAZ | Instrumento pousado | app/chamados/services/vigia_loop.py:71 |
| 1915 | Builder | JA FAZ | Filtro e agrupamento presentes | app/relatorios/views.py:1512 |
| 1916 | Retratador | LISTA AO DP | Absorvida pela lista administrativa e Pauta DP | app/docs/BACKLOG.md:2706 |
| 1918 | Flap admin | JA FAZ | Causa curada na 1921 | app/chamados/models.py:312 |
| 1919 | Ata e saída | JA FAZ | Saída pertence ao turno | app/escala/utils.py:2137 |
| 1920 | Ata e entrada | JA FAZ | Entrada distante recebe julgamento do turno | app/escala/utils.py:524 |
| 1921 | Contrato 19 | JA FAZ | Trilha e banco reconciliados | app/docs/BACKLOG.md:1921 |
| 1922 | Premissa | JA FAZ | Guarda comum aos dois atos | app/chamados/models.py:811 |
| 1923 | Data civil | JA FAZ | Filtro pelo dia da jornada | app/ponto/motor_calculo_v2.py:739 |
| 1924 | Saída órfã | JA FAZ | Dia em aberto | app/ponto/services/dia_decidido.py:347 |
| 1925 | Nasce e fecha | JA FAZ | Fechador corrigido | app/docs/BACKLOG.md:1925 |
| 1926 | Célula concorde | JA FAZ | Encerramento integra impressão | app/ponto/services/cartorio.py:504 |
| 1927 | DiaPago | JA FAZ | Retratação dispara relavra | app/ponto/registro_batida.py:399 |

**Nenhuma obra independente abre.** As sondas são o próximo instrumento de verificação quando houver dados disponíveis. A abertura depende de caso real e impacto demonstrado. CLAUDE.md:259-283.

## 01/01 16:07 · sessao e2812d3bc0bd · SMOKE-CONTAS-SETORES-INTERMITENTE · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: sessão testar o mutante isolado | onde: app/core/tests/test_smoke_contas_setores.py:360

1. Lista que nunca termina continua reprovando por prazo. A espera exige a ausência de `htmx-request` no filtro. (`app/core/tests/test_smoke_contas_setores.py:344-360`)
   - Gravação sem pedido da lista era uma lacuna preexistente deste roteiro. A outra sonda exige expressamente a atualização da lista. (`app/core/tests/test_smoke_contas_setores.py:284-293`)
   - O clique durante a gravação das praças permanece exercitado, inclusive a conferência do aviso. (`app/core/tests/test_smoke_contas_setores.py:383-384`)

2. Primeira página: o filtro inexiste, portanto o novo seletor não altera os usos diretos de `acao`. (`app/templates/core/config/contas_setores.html:49-63`)
   - Segunda página: os usos diretos seguem as esperas, exceto a concorrência intencional das praças, executada no mesmo trecho síncrono. (`app/core/tests/test_smoke_contas_setores.py:381-390`)

3. As três gravações aguardam a lista parar antes da próxima gravação ou do veredito positivo. O pedido nasce no filtro pela atualização enfileirada em `queueMicrotask`. (`app/core/tests/test_smoke_contas_setores.py:385-391`, `app/templates/core/config/contas_setores.html:108-111`, `:173-180`)

4. Nenhuma conferência retirada. Console continua exigindo `[]` e o prazo permanece compartilhado entre as páginas. (`x_1_peca.patch:5`, `app/core/tests/test_smoke_contas_setores.py:343-349`, `:505-522`)

Placar fornecido: 8/8 rodadas verdes com a troca, 3 falhas em 6 sem ela. (`x_4_placar.txt:2-17`)
Mutante isolado e causa individual das falhas [nao verificado].

## 01/01 16:07 · sessao 58c77701515f · ENTRADA-LOTE43-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255-283

**Entrada ENTRADA-LOTE43-0101**

As 19 linhas estão em `app/docs/BACKLOG.md:1862-1899`. O hash da cópia, o arquivo separado do anexo e o estado atual de produção ficaram [nao verificado].

A régua de entrada exige impacto medido, saída simples quando disponível e respeito à obra dona. Abaixo de 10 pessoas, sem dinheiro errado exportado, cabe lista ao DP. CLAUDE.md:264-282; app/docs/CORTES.md:1208; app/docs/LEIS.md:124.

**Sondas somente leitura**

Para cada `(a,m)` em `((2026,12),(2027,1))`, usar:

- `D = DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor')`; `F = FechamentoMensal.objects.filter(ano=a,mes=m)`; `O = DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='oraculo')`. app/ponto/models.py:320-379,403-490.
- Por empresa `e`, `(ini,fim)=janela_fechamento(m,a,e)`; `K=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim))`. app/ponto/janelas.py:66; app/escala/models.py:1978-1993.
- `N(q) = (q.values('colaborador_id').distinct().count(), q.values('colaborador_id','data').distinct().count())`. Para conjuntos de pares, contar pessoas distintas e tamanho do conjunto. Todos os resultados de 12/2026 e 01/2027 estão [nao medido].

**Exame das linhas**

**1862 — RESIDUO-PREMIG.** Continua registrado. Censo de 19/10 encontrou 64 arquivos, 28 fora dos diretórios auxiliares. Nenhum dano em folha provado. Sonda `rg --files --hidden --no-ignore -g '*.premig*'`; pessoas/dias não se aplicam. Teto zero; apagar exige !. Ronald, autoriza a exclusão dos 64 arquivos após conferir seus caminhos? app/docs/BACKLOG.md:1862; CLAUDE.md:193.

**1863 — LAVRA-REGUA-VAZIA.** Fechada em 18/12. Os 25 dias da 09 da emp2 tinham carimbo vazio, medidos em 19/10. Hoje o leitor informa explicitamente “sem carimbo de régua”. Sonda `N(D.filter(versao_motor=''))`. Dia e horário individuais [nao verificado]. Saída Pauta DP; teto zero, exportada protegida. app/folha/porta_export.py:288-318; app/ponto/models.py:379; app/docs/CORTES.md:1094.

**1864 — REVERSAO-DA-10.** Absorvida pela REV1, pousada em 21 e 24/12. O instrumento antigo ainda omite quatro campos; o substituto serializa campos concretos por tipo e restaura pela porta. Exemplo: motivo novo sobre número antigo após restauração seria incorreto. Dia/horário de reversão malsucedida [nao verificado]. Medida 19/10: 26 de 37 campos guardados.
Sonda de exposição `N(D.filter(colaborador_id__in=F.filter(Q(motivos_espelho__isnull=False)|Q(causa_espelho__isnull=False)|Q(previsto_em__isnull=False)|Q(derivado_em__isnull=False)).values('colaborador_id')))`. Restauração efetiva exige foto anterior para medir dano. Teto zero; uso da porta existente. app/docs/BACKLOG.md:1788,1864; bin/snapshot_o263_comp10.py:79-106; bin/restore_o263_comp10.py:122-156; app/docs/CORTES.md:1479.

**1865 — APLICACAO-CONVENCAO-SEM-VIGENCIA.** Viva. (1) faltam datas próprias; (2) cadastro parcial; (3) p5h vai ao DP; (4) abrangência vai ao DP; (5)-(6) detalhamento das medidas [nao verificado]. Hoje desativar a aplicação altera a seleção para uma data passada. Exemplo hipotético: 31/12, 22h–05h, 420 minutos, seleção antiga pode desaparecer após troca em 01/01. app/core/models.py:146-166; app/core/regua_cct.py:240-278; app/docs/PROMPTS.md:1291.
Sonda `G=D.exclude(versao_motor='').values('colaborador__empresa_id').annotate(n=Count('versao_motor',distinct=True)).filter(n__gt=1)`; `N(D.filter(colaborador__empresa_id__in=G.values('colaborador__empresa_id')))`. Mede impressões distintas, sujeitas também a diferenças legítimas de ciclo.
Trava de lei registrada: Ronald, a troca válida no meio da competência deve valer por trechos desde a data declarada? Sem construtor até resposta. Migration exige !; teto ainda [nao verificado]. Corte literal equivalente no CORTES.md [nao verificado]. app/docs/RELATO.md:17810; app/docs/BACKLOG.md:1854,1865.

**1868 — ABRANGENCIA.** Viva como lista ao DP. Em 19/10, 272/446 em conflito territorial, três bombeiros, 26 no RS, quatro com cargo utilizável. Em 11/12, 271/560 com hora de 60 minutos, 188/402 em Londrina/região. Exemplo condicional: 22h–05h, 420 minutos, sistema 7h, PR000687 cl.8 exige 8h. Faltam três PDFs. app/docs/LEIS.md:965,1059,1068.
Sonda de Londrina: `N(D.filter(horas_noturnas__gt=0,versao_motor__contains='|hr=1|',colaborador__posto__municipio__nome='Londrina',colaborador__posto__municipio__uf='PR'))`. Posto atual é aproximação histórica; o enquadramento completo depende dos municípios, cargos e vínculo do dia. Teto zero. app/colaboradores/models.py:220-262,1121-1124; app/core/regua_cct.py:463-492.

**1869 — PERCENTUAL NOTURNO.** Campo sem consumidor monetário confirmado no aplicativo. O TXT transmite horas. Exemplo hipotético: oito horas noturnas sob CCT de 30%, cadastro possui 30%, pagamento efetivo no Domínio [nao verificado]. Sonda de exposição `{(d.colaborador_id,d.data) for d in D.filter(horas_noturnas__gt=0) if regua_para(d.colaborador,d.data,incluir_carga=False)['adicional_noturno_pct']!=20}`. Sem dano provado, fechar; teto zero. app/core/regua_cct.py:442; app/folha/export.py:507-522; app/docs/LEIS.md:978.

**1870 — JANELA NOTURNA.** Constante 22h–05h permanece. Exemplo hipotético: CCT com início às 21h, trabalho 21h–22h, sistema zero minuto noturno, regra hipotética 60. Instrumento aplicável e ocorrência [nao verificado]. Sonda `N(D.filter(horas_noturnas__gt=0))` dá universo pago; sem janela alternativa cadastrável, não há contagem exata do erro. Cruza O280 em `app/ponto/calculador/regras.py:35`. Ronald, autoriza cadastrar início e fim do noturno por convenção? Espera ! do motor; zero voltas liberadas. app/ponto/motor_calculo_v2.py:44-45,82-116; app/docs/RELATO.md:19440-19445.

**1875 — PRONTIDAO.** Viva como pendência documental. Catálogo existe; evento e regra específicos da prontidão não estão definidos. Três bombeiros medidos em 19/10; minutos de prontidão e cláusula 54 [nao verificado]. Sonda `N(K.filter(trabalha=True,colaborador__cargo__icontains='bombeiro',escala_geradora__posto__lotacao_minima=1))`. Lotação mínima não prova profissional sozinho. Lista DP, zero voltas; eventual implementação cruza O280, exige cadastro/migration. app/folha/models.py:17-67,366; app/colaboradores/models.py:262; app/docs/LEIS.md:965; app/docs/CORTES.md:4641.

**1878 — SUPRA-JUIZ.** Feita. Caso de teste: 15/06, entrada 19h, previsão até 16/06 às 07h; às 06h de 16/06, antigo encerrado=1, atual=0. Correto. Contador permanece 1 pela exceção sem vínculo. Sonda de exposição `{(k.colaborador_id,k.data) for k in K.filter(trabalha=True) if not dia_encerrado(k.colaborador,k.data,agora=timezone.make_aware(datetime.combine(k.data+timedelta(days=1),time(0,1))))}`. Teto zero. app/ponto/tests/test_c1_dias_encerrados.py:48-51; app/ponto/supra_juiz.py:330-335,535; app/config/crons.py:2163-2182; app/docs/CORTES.md:758.

**1879 — LAPIDE O197.** Feita. Prosa corrigida e juiz registrado. Exemplo e sonda de exposição da 1878; dano próprio [nao medido]. Cruzamento com PIRAMIDE em `app/core/juizes.py:234-247`; zero voltas. app/core/placar_estrutural.py:543-548.

**1880 — O323.** Feita. Tela permite desmarcar p5h, preserva valor quando não alterado e registra auditoria. Em 19/10, zero logs Sindicato entre 9.979. Sonda `N(D.filter(horas_noturnas__gt=0,versao_motor__contains='|p5h=0|'))`; para alterações, `LogAuditoria.objects.filter(modelo='Sindicato',criado_em__date__range=(ini,fim))`, comparar `valor_antes` e `valor_depois`. Dia/horário de pagamento incorreto [nao verificado]. Teto zero. app/core/views_config.py:256-260,304-341; app/templates/core/config/sindicato_form.html:98; app/core/models.py:349-372.

**1881 — CENSO PRATICA.** Lista DP/jurídico. Jornada comum CLT de teste 18/09 18h–19/09 06h: prática declarada sem extensão conta 420 minutos noturnos, regra conta 480; 12x36 CLT conta 420. [nao verificado]
Sonda: para cada `c` da empresa, percorrer `turnos_do_colab(c,ini,fim)` fechados; calcular `minutos_noturnos(t.entrada.timestamp,t.saida.timestamp,p)-minutos_noturnos_dos_intervalos(t.entrada.timestamp,t.saida.timestamp,intervalos_do_turno(t),p)` com `p=True` e `False`. Contar pares com diferença por `t.data_turno` e confrontar `D.horas_noturnas`; é exposição pela pausa batida. Devido completo e hipóteses Bombeiros/RS [nao verificado]. Corte 19/10 21h preserva regra, exige aprovação para folha paga; CORTES.md:1033 manda medir antes de construir. Zero voltas. app/docs/LEIS.md:85; app/docs/PROMPTS.md:1294; app/ponto/tests/test_prorrogacao_pos5h_por_cadastro.py:105-112.

**1883 — O325.** Feita. Em 22/10, 601/607 fechamentos vencidos da 09 na sombra. Hoje escritor recarimba, vigia identifica vencidos e invalidador protege a competência guardada. Sonda `q=projecoes_vencidas_qs(m,a)`; contar pessoas em `q` e `N(D.filter(colaborador_id__in=q.values('colaborador_id')))`. Dias são os das pessoas expostas; vencimento é mensal. Teto zero. app/ponto/services/fechamento.py:1403,1453,2177-2250; app/docs/LEIS.md:160-161.

**1885 — O327.** Lei de ancoramento já respondida; recusa legítima por falta de insumo permanece. Cobertura histórica 501/608; 107 recusados em 22/10. Comp11: complemento fechado, 95/95 sem perda estrutural em 26/11. Sonda `N(D.exclude(Exists(O.filter(colaborador_id=OuterRef('colaborador_id'),data=OuterRef('data')))))`. Ausência de lavra é piso, causa ainda requer classificação. Cobertura atual [nao medido]. Fica na O280, arquivos `calculador/alimentacao.py` e `calculador/regras.py`, teto da fatia 7, três voltas. app/ponto/services/dia_pago.py:326-340; app/ponto/calculador/regras.py:955-972; app/docs/BACKLOG.md:1886; app/docs/CORTES.md:4648.

**1887 — HE 500.** Feita. Porta transacional e bloqueio de linha presentes. 71 decisões, dez negativas e zero ERROR, de 22/10 a 16/11. Exemplo de teste: recusar 30 minutos grava ciência. Sonda `N(DecisaoHE.objects.filter(colaborador__empresa=e,data__range=(ini,fim),estado='nao',origem='admin',revogada_em__isnull=True))`. Erros HTTP dependem de log [nao verificado]. Cruzava `app/ponto/views.py:509`, livro dos toques; nenhuma alteração necessária. Teto zero. app/ponto/portas/he.py:177-235; app/ponto/models.py:1357-1394.

**1889 — V3 RESTO DOS 38.** Fechada por absorção em 18/12. (a) Sete de 15 casos verdes, B17 = 660+0; datas e horários restantes [nao verificado]. (b) Prova fechamento/export pertence à bateria. (c) Pontualidade e intervalo pertencem às fatias 5 e 6 da O280.
Sonda de universo `N(D.filter(Q(horas_atraso__gt=0)|Q(horas_saida_antecipada__gt=0)|Q(horas_intra_indenizada__gt=0)))`; impacto incorreto exige comparação pela regra. Cruzamento `app/ponto/tests/test_o280_bateria_da_lei.py`. Corte de 31/12 libera construção após aprovação das fatias 3/4; tetos 3/2/3 voltas nas fatias 5/6/7. app/docs/BACKLOG.md:1889; app/docs/CORTES.md:4635-4649.

**1890 — RETIFICACAO DA 10.**
- (1) **8069:** 9/9 abaixo no desconto. Gate ainda suprime entrada quando atraso ≥180 minutos e não há marco de intervalo. A regra L-084 manda descontar ponta realmente atrasada. Caso histórico de 29/09: 0 contra 255 minutos do instrumento; horários absolutos [nao verificado]. Ronald, confirma que o gate deve ceder quando a entrada for reconhecida como cabeça do turno? Espera palavra sobre predicado. app/ponto/motor_calculo_v2.py:2547-2572; app/docs/BACKLOG.md:1255; app/docs/LEIS.md:118.
- (2) **243:** 20/20 acima, 75 dias/13 pessoas em 22/10. Regra atual: pausa devida 60, batida 20, indeniza 40 minutos; até 10 minutos suprimidos, zero. Código atual segue essa conta. Ronald, autoriza reexaminar as 20 diferenças pela L-031 vigente para eventual retificação? Espera palavra e ! da exportada. app/ponto/motor_calculo_v2.py:3252-3269; app/docs/LEIS.md:80; app/docs/CORTES.md:1241.
- (3) **BATIDA:** 13 dias/10 pessoas, lista ao DP. Sete linhas da 243 sem dia, cinco pessoas sem dono. Sonda das rubricas: cruzar `D` e `O` por `(colaborador_id,data)`, contar diferenças de `rubrica_atraso_parcial(horas_atraso,horas_saida_antecipada)` e `horas_intra_indenizada`, classificando pela regra. Divergência sozinha não prova erro. Teto zero liberado, cruzamento O280. app/docs/BACKLOG.md:1890; app/folha/export.py:461-476; app/folha/models.py:182-211.

**1893 — JUIZ POSICAO.** Pousada 25/10; 0/72 chamados alterados. Exemplo hipotético: 04/12 08h, distância 130m, raio 100m, precisão 150m; juiz dá sinal ruim. Sonda `reavaliar_chamados_geofence(ChamadoColaborador.objects.filter(colaborador__empresa=e,subcategoria='gps_fora_geofence',status_local__in=VIVOS),aplicar=False)`; expandir `ocorrencias_do_chamado(ch.contexto_json)`, consultar `Batida.objects.filter(pk=pk)` e contar pessoa/data local dentro da janela. Legado sem batida identificável [nao verificado]. Teto zero. app/ponto/services/geofence.py:95-123,409-447; app/docs/CORTES.md:789.

**1899 — FALTA EM FOLGA.** Feita para horizonte atual pela E3-X1, fechada 13/12. Exemplo original col268 12/08, folga+falta dava nunca_bateu. Hoje folga com falta integral e zero batidas fica concorde. Em 25/10 havia 2.525 folgas nunca_bateu/40 pessoas; subconjunto com falta [nao medido].
Sonda `{(k.colaborador_id,k.data) for k in K.filter(trabalha=False,veredito='nunca_bateu') if (x:=ausencia_cobre(k.colaborador,k.data,para='cobranca')) and x.status=='aprovada' and x.tipo=='falta' and not cobre_parte_do_dia(x)}`. Teto zero; passado exportado protegido. app/docs/BACKLOG.md:2625; app/ponto/services/cartorio.py:1480-1546; app/ponto/services/vigia_ausencia_veredito.py:31-60; app/docs/LEIS.md:123.

**Fecho**

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1862 | Premig | ESPERA ! | Exclusão depende de Ronald | CLAUDE.md:193 |
| 1863 | Carimbo | FECHAR | Arquivada sem dano provado | app/docs/BACKLOG.md:1863 |
| 1864 | Reversão | JA FAZ | REV1 fornece reversão tipada | app/docs/BACKLOG.md:1788 |
| 1865 | 1. Vigência | ESPERA PALAVRA | Corte temporal ainda indefinido | app/docs/RELATO.md:17810 |
| 1865 | 2–6. Instrumentos e cadastro | LISTA AO DP | Enquadramento e evidências documentais | app/docs/PROMPTS.md:1291 |
| 1868 | Abrangência | LISTA AO DP | Enquadramento depende do DP | app/docs/LEIS.md:1068 |
| 1869 | Percentual | FECHAR | Dano monetário sem prova | app/folha/export.py:521 |
| 1870 | Janela | ESPERA ! | Motor protegido e alcance desconhecido | app/docs/RELATO.md:19440 |
| 1875 | Prontidão | LISTA AO DP | Cláusula e condições ausentes | app/docs/LEIS.md:965 |
| 1878 | Supra-juiz | JA FAZ | Usa encerramento real | app/ponto/supra_juiz.py:330 |
| 1879 | Lápide | FECHAR | Prosa corrigida | app/core/placar_estrutural.py:543 |
| 1880 | O323 | JA FAZ | Tela e trilha presentes | app/core/views_config.py:341 |
| 1881 | Censo noturno | LISTA AO DP | Medição determinada pelo corte | app/docs/PROMPTS.md:1294 |
| 1883 | O325 | JA FAZ | Escritor e vigia presentes | app/ponto/services/fechamento.py:2201 |
| 1885 | O327 | FATIA DE O280 | Cobertura e proveniência na dona | app/ponto/calculador/regras.py:955 |
| 1887 | HE 500 | JA FAZ | Transação na porta | app/ponto/portas/he.py:177 |
| 1889 | a. Casos | FATIA DE O280 | Bateria absorveu | app/docs/BACKLOG.md:1889 |
| 1889 | b. Leitores | FATIA DE O280 | Mesma bateria | app/docs/BACKLOG.md:1889 |
| 1889 | c. Dimensões | FATIA DE O280 | Fatias autorizadas | app/docs/CORTES.md:4641 |
| 1890 | 1. 8069 | ESPERA PALAVRA | Predicado reservado a Ronald | app/docs/BACKLOG.md:1255 |
| 1890 | 2. 243 | ESPERA PALAVRA | Retificação depende de autorização | app/docs/BACKLOG.md:1890 |
| 1890 | 3. Batida | LISTA AO DP | Dono do dado | app/docs/LEIS.md:124 |
| 1893 | Geofence | JA FAZ | Cron chama juiz | app/ponto/services/geofence.py:441 |
| 1899 | Folga com falta | JA FAZ | Folga prevalece | app/docs/BACKLOG.md:2625 |

**Nenhuma obra independente abre.** As pendências de construção pertencem a obra guardada, exigem palavra ou !, ou carecem de medida que satisfaça a ENTRADA-DE-OBRA. CLAUDE.md:255-283.

## 01/01 16:07 · sessao 232cc204ab1f · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 11 | proximo: guardar a peça com AVISO | onde: app/ponto/services/triagem_batida.py:645

### Bloqueios da última volta

- **B1 — A confirmação ainda pode fazer um toque sumir.** A marca nasce antes da consulta que pode reutilizar uma batida anterior. Exemplo: confirmação às 10:04 reutiliza entrada das 10:00, mas protege reenvios até 10:09. Um reenvio às 10:06 pode criar nova batida sem linha correspondente no livro. `app/ponto/services/triagem_batida.py:645-691,723`, `app/ponto/views.py:275`.
- Outra fresta: reenvio recebido imediatamente antes do vencimento, com triagem terminando depois dele. A visão pula o livro e o ramo quente já encontra a janela vencida. No limite inverso, a marca usa `>` e a consulta da repetida inclui o limite. `app/ponto/views.py:275`, `app/ponto/turnos.py:3150-3156`.
- Produtor real: formulário de confirmação acessível pelo navegador, com `confirmar=sim` e sem identificador do pedido. Dano por ocorrência: uma linha faltante ou excedente. Frequência [nao verificado]. `app/templates/core/dashboard2.html:110`, `app/templates/ponto/triagem/turno_confirmar.html:8-17`.
- Duas abas que carreguem a sessão ainda pendente pulam o livro. Cada confirmação pode estabelecer prazo próprio, mesmo reutilizando a batida da outra. A corrida efetiva [nao verificado]. A saída confirmada seguida de entrada passou na pista. `app/ponto/services/triagem_batida.py:646-691`, `app/ponto/tests/test_livro_da_marcacao.py:181-202`.

- **B2 — A resposta e a batida ainda podem mudar.** As quatro capturas principais descontam corretamente o tempo do livro, e o caso de corpo e assinatura lentos passou. `app/api/views_core.py:508`, `app/api/views.py:530`, `app/ponto/services/triagem_batida.py:128,645`, `app/ponto/tests/test_livro_da_marcacao.py:139-152`.
- Entretanto, o detector consulta o relógio real para turno órfão, substituição expirada e férias. A resposta usa esses resultados. O desconto posterior não corrige essas decisões. `app/chamados/detector_anomalias.py:29-118`, `app/ponto/utils_turno_orfao.py:22-45`, `app/ponto/utils.py:95`, `app/api/views_core.py:759-824`.
- Contraexemplo concreto: uma batida cuja resposta anterior sairia antes da meia-noite pode consultar as ausências do dia seguinte por causa do livro, alterando `aviso`. No formulário, o afastamento também pode alterar justificativa e aprovação antes da leitura compensada. `app/ponto/services/aviso_da_batida.py:68-92`, `app/ponto/services/triagem_batida.py:53-125,714-733`.
- Produtores reais: botão online com selfie, fila offline do PWA e formulário tradicional. Dano possível por ocorrência: uma resposta com aviso diferente ou uma batida com revisão diferente. Quantidade de pessoas e minutos [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:386-399`, `app/static/pwa.js:153-175`, `app/templates/ponto/triagem/apto.html:86-88`.
- `registrar_batida` consulta duplicidade pelo timestamp recebido. `criado_em`, porém, continua automático e incorpora a demora. Alteração de dedup diretamente por `criado_em` [nao verificado]. `app/ponto/registro_batida.py:187-202,227`, `app/ponto/models.py:84`.

### O que fechou

- **B3:** zero numérico e textual agora têm a mesma representação. O teste passou e matou d30. `app/ponto/livro_marcacao.py:32-35`, `app/ponto/tests/test_livro_da_marcacao.py:126-128`, `x_5_placar.txt:36` (anexo).
- Férias, desligado, situação inválida, repetido, oposto colado, reenvio ISO/epoch e duas chegadas sem hora passaram. `app/ponto/tests/test_livro_da_marcacao.py:85-137`.
- UPDATE, DELETE e TRUNCATE recusados nos casos previstos. INSERT quebrado preservou batida e resposta nas três portas. `app/ponto/tests/test_livro_da_marcacao.py:204-253`.
- Placar fornecido: 716 testes nas cinco curas, um pulado. Os 32 defeitos plantados foram apanhados, incluindo paridade. `x_5_placar.txt:1-37` (anexo). [nao verificado]

### Fila

- **F1 — Portas anteriores e sessão perdida.** Portão de plataforma e página velha ficam para a parte 3, pelo corte informado. JWT revogado pode recusar antes da função. Limites internos poupam as rotas críticas. Porta aposentada retorna 410. Confirmação velha com CSRF novo por produtor real [nao verificado]. `app/api/credencial.py:190-202`, `app/core/service_class.py:16-70`, `app/ponto/views.py:439-449`, `app/core/views.py:63,90`.
- **F2 — Chaves.** Fusos, Z e frações equivalentes convergem pela hora interpretada. Toques reais com relógio parado podem colidir. Lógico, lista e número decimal passam pela mesma conversão textual. Produtor desses formatos e concorrência executada [nao verificado]. `app/api/hora_do_aparelho.py:99-121`, `app/ponto/livro_marcacao.py:32-39`, `app/ponto/models.py:132-138`.
- **F3 — Corpo, foto e contexto.** JSON malfeito preservou 400/403. JSON não dicionário continua sujeito ao `.get` original. Multipart usa os mesmos dados e arquivos. A chave nova chega ao contexto de renderização, sem consumidor encontrado nos templates ou JSON. Corpo cortado, tamanho e igualdade integral da foto [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:161-171`, `app/api/views_core.py:429-435`, `app/ponto/views.py:276,382-384`.
- **F4 — Transação externa.** O atomic interno isola a falha do INSERT, mas eventual reversão externa também desfaz o toque. Transação externa nessas portas em produção [nao verificado]. `app/ponto/livro_marcacao.py:38-39`.
- **F5 — Imutabilidade e manutenção.** IDs inteiros evitam cascata por exclusão de pessoa ou empresa. `bulk_update` alcança o gatilho. Reverter a migration remove a tabela. Rotina real de mesclagem afetada e restauração completa [nao verificado]. `app/ponto/models.py:120-138`, `app/ponto/migrations/0084_livro_da_marcacao.py:14-55`, `bin/sombra.sh:350-359`.
- **F6 — Falha e custo.** Três consultas comprovadas. O INSERT concorrente pode aguardar a chave única. Tabela ausente, duração da trava e percentual acima de 20 ms [nao verificado]. A falha usa o ERROR oficial de erro engolido. `app/ponto/tests/test_livro_da_marcacao.py:204-223,255-267`, `app/core/observ.py:73-91`.
- **F7 — Contagens.** Um toque pode explicar várias batidas, ocultando faltas. Confirmação acima de 14 horas pode acusar falta aparente. Motivos consultam cadastro atual. Custo com 30 mil batidas [nao verificado]. `app/ponto/livro_marcacao.py:65-96`.
- **F8 — Dados pessoais.** Guarda IDs internos, hora e canal. Texto arbitrário no campo de hora e exceção integral no ERROR podem carregar dados pessoais. Ocorrência real [nao verificado]. `app/ponto/livro_marcacao.py:28-36`, `app/core/observ.py:73-91`.
- **F9 — Subida e volta.** Migration precede HUP. Processos antigos podem receber toques durante a transição. Reverter somente o código conserva a tabela. Ensaio de subida e volta [nao verificado]. `bin/deploy.sh:295,338`, `app/ponto/migrations/0084_livro_da_marcacao.py:14-37`.
- **F10 — Vigia.** Primeira meia-noite local comprovada. Integração futura ao carimbo conforme instrução. O ESTADO compara cada contador com o esperado. Primeiro dia inteiro e aviso de sete dias [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:310-317`, `app/chamados/management/commands/vigiar_fio_morto.py:288-307`, `bin/fio_estado.py:125-126`.
- **F11 — Teto e proibidos.** Soma das adições do anexo: produto 200/200, testes 318/320. Nenhum arquivo proibido aparece na peça. Maior linha informada de 190 colunas. Numstat contra o pai [nao verificado], pois a cópia não contém metadados Git. `x_1_peca.patch:1`, `x_2_construtor.md:5-14` (anexos). [nao verificado]

Produção, banco, logs e reprodução temporal dos dois bloqueios [nao verificado].

## 01/01 16:07 · sessao 1192dde4ae34 · AEJ-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: enviar consulta ao Ministério | onde: x_3_leiaute_afd.txt:231-240

As referências seguem a numeração das linhas dos anexos colados. Versão oficial compilada e correspondência com os arquivos locais [não verificado].

## 1. O que o texto oficial já responde

- **Algoritmo:** “O registro do tipo ‘7’ deve utilizar o padrão SHA-256”. Leiaute AFD, p. 2, item 9, x_3_leiaute_afd.txt:39-40.
- **Campos, ordem e tamanhos:**

| Campo, conforme o leiaute | Posições | Tamanho |
|---|---|---:|
| “NSR” | 001–009 | 9 |
| “Tipo do registro” (`7`) | 010 | 1 |
| “Data e hora da marcação de ponto” | 011–034 | 24 |
| “CPF do empregado” | 035–046 | 12 |
| “Data e hora de gravação do registro” | 047–070 | 24 |
| “Identificador do coletor da marcação” | 071–072 | 2 |
| Marcação on-line (`0`) ou off-line (`1`) | 073 | 1 |
| “Código hash” resultante | 074–137 | 64 |

Fonte da tabela e ordem do cálculo: leiaute AFD, pp. 4–5, x_3_leiaute_afd.txt:210-240.

- **Código anterior:** o cálculo inclui o “código hash (SHA-256) do registro anterior, caso exista”. Na primeira marcação sem antecessor, essa informação é inexistente. x_3_leiaute_afd.txt:240.
- **Codificação do arquivo:** “codificado no padrão ASCII da norma ISO 8859-1”, com final de linha nos caracteres 13 e 10. x_3_leiaute_afd.txt:7-9.
- **Data e hora:** “AAAA-MM-ddThh:mm:00ZZZZZ”, com “segundos (fixos com valor ‘00’)” e fuso com sinal seguido de quatro dígitos. x_3_leiaute_afd.txt:19-28.
- **Preenchimento:** “O preenchimento dos campos deve se iniciar pela esquerda e posições não utilizadas devem ser preenchidas com espaço.” x_3_leiaute_afd.txt:29-30.
- **CPF:** são expressamente permitidos “Alinhamento com zero à esquerda” e “Alinhamento com espaço à direita”. Pergunta oficial 50, x_4_perguntas_oficiais.txt:102-105.
- **NSR:** “Cada estabelecimento terá sua própria sequência de NSR”. Anexo IX, item 6, x_6_portaria_2022.txt:73; pergunta oficial 41, x_4_perguntas_oficiais.txt:84-85.
- **Fusos:** o Anexo IX distingue o “fuso horário da marcação” do “fuso horário da gravação do registro”. x_6_portaria_2022.txt:72.

## 2. O que falta esclarecer

| Dúvida | Leituras possíveis | Fonte |
|---|---|---|
| Caixa das letras | Hexadecimal minúsculo, maiúsculo ou ambos aceitos. | x_3_leiaute_afd.txt:229-240 |
| Codificação do cálculo | ISO-8859-1, UTF-8 ou outra representação dos dados. ISO-8859-1 e UTF-8 produzem bytes idênticos para os caracteres previstos na proposta. | x_3_leiaute_afd.txt:7,231-240 |
| Montagem dos campos | Campos completos do AFD concatenados, valores sem preenchimento ou valores com delimitadores. | x_3_leiaute_afd.txt:29-30,231-240 |
| Código anterior | Último tipo 7, último registro de qualquer tipo ou ausência de antecessor quando o registro imediatamente anterior não possuir SHA-256. | x_3_leiaute_afd.txt:31-37,229-240 |
| Representação do código anterior | Texto hexadecimal de 64 caracteres ou resultado binário de 32 bytes. | x_3_leiaute_afd.txt:229-240 |
| Abrangência do encadeamento | Uma cadeia por estabelecimento ou uma cadeia geral do REP-P. | x_6_portaria_2022.txt:73 |
| Horários no cálculo | Usar os horários tal como escritos no AFD ou os valores originais com maior precisão ou normalizados para outro fuso. | x_3_leiaute_afd.txt:19-28,235-237 |
| Primeira marcação | Omitir integralmente o código anterior ou representar sua ausência com preenchimento convencional. | x_3_leiaute_afd.txt:240 |

Há ainda uma confirmação importante sobre a continuidade da cadeia entre diferentes períodos de exportação do AFD. A geração fracionada é permitida e os registros armazenados são imutáveis. x_4_perguntas_oficiais.txt:80-81; x_6_portaria_2022.txt:74,91.

## 3. Pergunta pronta para envio

```text
Prezados,

Estamos desenvolvendo um registrador eletrônico de ponto via programa (REP-P) e solicitamos esclarecimentos sobre o cálculo SHA-256 do registro tipo 7 do AFD.

1. Entendemos que o código deve ser representado por 64 caracteres hexadecimais minúsculos. Está correto?
2. Entendemos que os dados devem ser codificados em ISO-8859-1 antes do cálculo. Está correto?
3. Entendemos que os campos devem ser unidos exatamente como aparecem no AFD, incluindo seu preenchimento, sem separadores nem quebra de linha. Está correto?
4. Entendemos que o código anterior deve ser o da última marcação tipo 7, em ordem de NSR, mesmo quando houver registros de outros tipos entre as marcações. Está correto?
5. Entendemos que o código anterior entra no cálculo como texto hexadecimal de 64 caracteres. Está correto?
6. Entendemos que cada estabelecimento possui sua própria cadeia de códigos, preservada entre diferentes exportações do AFD. Está correto?
7. Entendemos que os horários entram no cálculo com segundos iguais a 00, sem arredondamento do minuto, preservando os respectivos fusos da marcação e da gravação. Está correto?
8. Entendemos que na primeira marcação nenhum caractere é acrescentado a título de código anterior. Está correto?

Solicitamos, por gentileza, um exemplo oficial de marcação de teste, contendo todos os campos, a sequência exata de caracteres utilizada no cálculo e o código SHA-256 resultante. [nao verificado]

Agradecemos a orientação.
```

Base da consulta: x_3_leiaute_afd.txt:7-30,210-240; x_6_portaria_2022.txt:72-74,91.

## 4. Proposta provisória para o programa

| Ponto | O que se adota | Por quê | Se a resposta for outra |
|---|---|---|---|
| Campos e ordem | P2-7 integralmente | x_3_leiaute_afd.txt:210-240 | Ajustar a montagem |
| Caixa | Hexadecimal minúsculo | Complemento de P2-8, x_2_contrato.md:38 | Alterar a representação |
| Codificação | ISO-8859-1 | x_3_leiaute_afd.txt:7 | Alterar a conversão em bytes |
| Preenchimento | Campos completos, CPF com zero à esquerda, NSR alinhado à esquerda com espaços restantes | x_3_leiaute_afd.txt:29-30; x_4_perguntas_oficiais.txt:102-105 | Alterar a formatação |
| Separadores | Nenhum, inclusive sem quebra de linha | Proposta P2-8, x_2_contrato.md:38 | Alterar a concatenação |
| Antecessor | Último tipo 7 do estabelecimento, pelo NSR | P2-9, x_2_contrato.md:40 | Alterar a busca do antecessor |
| Primeira marcação | Código anterior omitido | x_3_leiaute_afd.txt:240 | Acrescentar preenchimento definido |
| Horários | Segundos `00`, respectivos fusos | x_3_leiaute_afd.txt:19-28; x_6_portaria_2022.txt:72 | Alterar a representação temporal |

**Divergência:** os exemplos do contrato preenchem o NSR com zeros à esquerda. Proponho seguir o preenchimento geral do leiaute com espaços à direita, cuja exceção expressa para CPF consta da pergunta 50. x_2_contrato.md:125-130; x_3_leiaute_afd.txt:29-30; x_4_perguntas_oficiais.txt:102-105.

Manter o marco zero desligado até a resolução das condições previstas no aval. Centralizar a regra do hash em um único lugar. x_1_aval.txt:8,11.

## 5. Canal oficial

Canal específico para encaminhamento da consulta ao Ministério [não verificado].

## 01/01 16:06 · sessao 3c8ee0a933b0 · - · - · origem=Ronald (tmux)

- **1902, 1912, 1918, 1921, 1922, 1925:** JA FAZ. Curas verificadas em `app/chamados/juizes.py:1658`, `app/ponto/services/entrada_sincronizada.py:34`, `app/chamados/models.py:329`, `:738` e `app/ponto/management/commands/detectar_ausencias.py:406`.
- **1913:** FECHAR. Achado descartado porque impediria cobrar o novo marco. `app/docs/RELATO-ARQUIVO.md:50181`, `app/chamados/models.py:1368`.
- **1906:** Seis migrações resolvidas. Termômetro mantém `ativa=True` como rotina diária de prazo. Dano atual [nao verificado]. `app/escala/management/commands/termometro_regua.py:35`, `app/docs/CORTES.md:801`.

Nenhuma obra independente demonstrada neste conjunto. Incidência em dezembro/janeiro [nao verificado]. Sondas, modelos, medidas históricas e cruzamentos enviados à consolidação.

## 01/01 16:06 · sessao 63ae0bb0456a · - · - · origem=Ronald (tmux)

- **1885 — FATIA O280.** Ancoramento respondido em 02/10, implementado por período. Cobertura histórica publicada: 501/608. A cobertura atual está [nao medida]. `app/docs/PROMPTS.md:344`, `app/docs/RELATO-ARQUIVO.md:52184`, `app/ponto/calculador/regras.py:955`.
- **1887 — JA FAZ.** Porta sob transação, testes específicos de recusa e autorização. `app/ponto/portas/he.py:186`, `app/ponto/tests/test_atomicidade_porta_he.py:44`.
- **1889 — FATIA O280.** Bateria absorvida. Fatias de pontualidade, pausa e noturno com tetos de 3, 2 e 3 voltas. `app/docs/BACKLOG.md:1786`, `app/docs/CORTES.md:4636-4650`.
- **1890.1 — ESPERA PALAVRA.** O gate dos 180 minutos ainda zera entrada tardia sem marca de intervalo. Ronald precisa decidir o predicado quando a saída confirma o turno. `app/ponto/motor_calculo_v2.py:2547`, `app/docs/RELATO-ARQUIVO.md:51444-51456`.
- **1890.2 — ESPERA PALAVRA.** Regra vigente determina indenização do suprimido, mas retificação espera seu aval expresso. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:1330`.
- **1890.3 — LISTA AO DP.** 13 dias de 10 colaboradores classificados BATIDA na medida histórica. `app/docs/BACKLOG.md:1890`.
- **1893 — JA FAZ.** Comando consulta o juiz único da posição, sem cálculo próprio. `app/ponto/services/geofence.py:418-447`.
- **1899 — JA FAZ.** Desde competência 11/2026, folga mantém veredito derivado pelo juiz de dia sem trabalho. `app/ponto/services/cartorio.py:310`, `:1495`, `:1537`, `app/docs/BACKLOG.md:2625`.

Consultas e referências adicionais enviadas ao agente principal. Nenhum arquivo alterado, teste executado ou dado de produção consultado. [nao verificado]

## 01/01 16:06 · sessao 936c93b1707e · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os achados, RED e mutantes | onde: app/ponto/tests/test_v3_lavratura_dia.py:34

**Troca aplicada integralmente.** Os cinco hashes dos arquivos resultantes coincidem com os do `x_1_troca.patch`. Nenhuma alteração adicional. AST válido nos cinco arquivos e `git diff --check HEAD` sem erros. [nao verificado]

### Teto

| Arquivo | Linhas inseridas |
|---|---:|
| `ajustes_semanais.py` | 5 |
| `lavratura_dia.py` | 6 |
| `pontualidade.py` | 2 |
| **Produto** | **13/13** |
| `test_v3_ajustes_semanais.py` | 22 |
| `test_v3_lavratura_dia.py` | 14 |
| **Testes** | **36/36** | [nao verificado]

### Achados

1. O anexo contém três linhas acima de 200 colunas, com 244, 306 e 206 caracteres. Preservei o anexo literalmente, conforme pedido. `app/ponto/tests/test_v3_lavratura_dia.py:34,93,146`.
2. A conferência da causa da semana aberta passou a aceitar qualquer sufixo após a primeira causa. Discordo desse afrouxamento. `app/ponto/tests/test_v3_ajustes_semanais.py:156`.
3. O arredondamento a seis casas pode fazer 0,9999998 segundo contar como um segundo. A ocorrência desse valor em uma apuração completa permanece [nao verificado]. `app/ponto/calculador/pontualidade.py:73`.

### Decisões

- **D-1.** Uma função `sobra`, compartilhada pelos três arquivos. `app/ponto/calculador/pontualidade.py:73`.
- **D-2.** Tolerância diária, excedente semanal, laço, pendência, saldo, abono, extra e resto usam a mesma conta. `pontualidade.py:183`, `ajustes_semanais.py:60,87,92,99`, `lavratura_dia.py:60,88,90,96`.
- **D-3.** O corte temporal já existente exclui batidas futuras. O teste passa a exigir zero de valor conhecido no domingo aberto. `app/ponto/calculador/dia_e_pares.py:82,90`, `app/ponto/tests/test_v3_ajustes_semanais.py:155–157`.
- **D-4.** As batidas preservam seus instantes. O arredondamento da função atua na comparação. Leitores para a fila em `noturno.py:73,107` e `he_diaria.py:132`.

### Censo das comparações

Caminhos abaixo relativos a `app/ponto/calculador/`.

| Local | Comparação | Tratamento |
|---|---|---|
| `pontualidade.py:89,104,106` | Variação por marco | Não precisa. Marcação individual. |
| `pontualidade.py:138,144` | Duração de par e intervalo | Não precisa. Limites temporais próprios. |
| `pontualidade.py:170,196,203` | Teto de desconto | Limitação aritmética exata da L-093. |
| `pontualidade.py:174,194` | Previsto e duração cadastrada | Não precisa. Condições cadastrais. |
| `pontualidade.py:183` | Tolerância por marca | Não precisa. Limite individual. |
| `pontualidade.py:183` | Tolerância acumulada | Passa pela conta. |
| `pontualidade.py:190,197–200` | Cobertura e rateio do teto | Limitação aritmética exata, com limpeza posterior na lavratura. |
| `ajustes_semanais.py:24` | Noturno para fator de conversão | Não precisa. Proteção da divisão. |
| `ajustes_semanais.py:47` | Média da carga cadastrada | Não precisa. Formação do limite. |
| `ajustes_semanais.py:60` | Noturno sem cadastro | Passa pela conta. |
| `ajustes_semanais.py:87` | Excedente semanal | Passa pela conta. |
| `ajustes_semanais.py:88,92` | Saldo após parcelas pagas | Passa pela conta no laço. |
| `ajustes_semanais.py:94` | Tamanho do trecho | Não precisa. Limitação da parcela física. |
| `ajustes_semanais.py:99` | Pendência semanal | Passa pela conta. |
| `lavratura_dia.py:21–22` | Interseção de períodos | Não precisa. Atribuição temporal. |
| `lavratura_dia.py:57` | Pausa devida | Não precisa. Obrigação cadastrada. |
| `lavratura_dia.py:60,83,97` | Saldo | Passa pela conta. |
| `lavratura_dia.py:72,81,88,100,106` | Existência de previsto, trabalho ou falta | Condições factuais da composição. |
| `lavratura_dia.py:86–90` | Disponível, abono, atraso, antecipada e extra | Passa pela conta na linha 90. |
| `lavratura_dia.py:88` | HE pendente | Passa pela conta. |
| `lavratura_dia.py:92,95` | Sinal do resíduo | Seleção aritmética da tolerância. |
| `lavratura_dia.py:96–101` | Tolerado, resto, descoberto e furo | Passa pela conta. |

### RED-CERTO

| Testemunha | Mutante a aplicar pela sessão |
|---|---|
| `test_v3_lavratura_dia.py:129–139` | Restaurar `sum(magnitudes) <= td` ou retirar a limpeza de `sobra`. |
| `test_v3_ajustes_semanais.py:51–62` | Restaurar o corte antigo do excedente, do laço ou do noturno sem cadastro, individualmente. |
| `test_v3_ajustes_semanais.py:127–128` | Restaurar `if pendente:`. |
| `test_v3_ajustes_semanais.py:131–157` | Retirar o corte das batidas em `agora`. |

A primeira asserção do RED diário na BASE também pode falhar pela ausência da função `sobra`. O Code deve conferir separadamente o RED comportamental com a função presente e a regra retirada. `app/ponto/tests/test_v3_lavratura_dia.py:130`.

Suíte, RED executado, mutantes mortos e prova do dinheiro: [nao verificado]. A certificação permanece com a sessão e o opus final. [nao verificado]

**Perguntas de lei: 0.**

## 01/01 16:06 · sessao f9b08b16dc41 · AEJ-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: incorporar P3-20 e os casos ao contrato | onde: app/static/pwa.js:107-169

## 1. O caso pela regra

Horários locais, supondo servidor na hora legal, diferença previamente calculada e ausência de colisão com outra batida.

| Celular no toque às 08:00 | Diferença calculada | Navegador guarda | Servidor grava hoje | Deve gravar |
|---|---:|---|---|---|
| Adiantado, 08:07 | −420.000 ms | 08:00 corrigida, 08:07 crua | 08:07 | 08:00 |
| Atrasado, 07:53 | +420.000 ms | 08:00 corrigida, 07:53 crua | 07:53 | 08:00 |

Fonte: app/static/pwa.js:83-119,163; app/api/hora_do_aparelho.py:141-153.

- Às 09:30, o navegador envia somente a hora crua. Ambas as batidas cabem na janela de 48 horas. A correção calculada fica na fila local. app/static/pwa.js:146-176.
- Pela regra proposta, ficam registrados a hora corrigida 08:00, a hora crua, a diferença aplicada e a chegada às 09:30. Aval fornecido, item 8; app/ponto/models.py:80-82.
- **Diferença com mais de 30 minutos:** tenta consultar o servidor novamente. Sem rede, reaproveita a diferença antiga, mesmo vencida. Se o relógio continuar estável, a conta ainda produz 08:00. app/static/pwa.js:83-109.
- **Diferença nunca calculada:** usa zero. Guarda 08:07 como corrigida e crua, no primeiro exemplo. Hoje grava 08:07. A hora verdadeira permanece [nao verificado]. app/static/pwa.js:95-119.
- **Hora mudada à mão:** se o celular adiantado sete minutos for acertado antes do toque, a diferença antiga de −420.000 ms produzirá 07:53 indevidamente. O servidor hoje recebe 08:00. A correção antiga precisa ser sinalizada como inconfiável. app/static/pwa.js:100-116.
- Atualmente a tela de confirmação também mostra a hora crua do celular. app/templates/ponto/bater_ponto_v2.html:417-420.

## 2. O que precisa voltar a ir

- **Envio:** `timestamp_dispositivo`, `timestamp_gap_ms` e hora corrigida, esta última podendo recuperar o campo antigo `timestamp_real`. Preservar também o instante do cálculo da diferença, fuso, condição offline e identificador do toque. app/static/pwa.js:91-119,160-169; app/ponto/tests/test_batida_offline.py:49-57.
- **Servidor:** nas duas APIs, validar a diferença e calcular a hora efetiva a partir da crua. Hoje ambas passam somente `timestamp_dispositivo` à função de horário. app/api/views_core.py:510-513; app/api/views.py:532-535.
- **Banco:** já existem `timestamp_dispositivo`, `timestamp_gap_ms` e `sincronizado_em`, todos opcionais. As APIs atualmente gravam apenas o primeiro. `sincronizado_em` deve receber a primeira chegada ao servidor. app/ponto/models.py:80-85; app/api/views_core.py:662-675; app/api/views.py:679-692.

**Histórico encontrado:**

- Os três campos nasceram na migration datada de **10/04/2026**. app/ponto/migrations/0009_offline_campos_batida.py:1-32.
- A antiga porta `/ponto/batida-offline/` foi aposentada na S108.8. O código legado foi removido na F8-3C, com histórico indicado até `e9d252c`. Hoje retorna HTTP 410. app/ponto/views.py:432-443.
- O escritor da hora crua voltou na O204, em **08/10/2026**, commit `d2cf6606`. app/docs/RELATO-ARQUIVO.md:31913-31925.
- A tela de pendências ainda lê os três campos. O painel lê a diferença. O ping geográfico também recebe a diferença e gera alerta. app/templates/ponto/batidas_offline_pendentes.html:71-93; app/core/views.py:1040; app/api/views_core.py:863-902.
- Executei `git log -S` para os três campos. A cópia não contém o repositório Git. Data e commit exatos da retirada do escritor antigo [nao verificado]. [nao verificado]

## 3. Riscos e limites existentes

- **Diferença enorme ou inventada:** a casa já sinaliza `|gap| > 300.000 ms` (cinco minutos). É alerta, portanto os sete minutos do exemplo exigem conferência, mesmo quando a correção estiver certa. app/api/views_core.py:893-902; app/templates/ponto/batidas_offline_pendentes.html:79-82.
- **Futuro:** hoje qualquer hora posterior à chegada é substituída pela hora do servidor. Até três minutos de diferença, a trilha de descarte é suprimida. app/api/hora_do_aparelho.py:63-67,141-153.
- **Mais de 48 horas:** hoje grava a chegada. Pelo aval, a hora original confiável deve permanecer no registro fiscal, cabendo ao DP decidir o efeito na folha. app/api/hora_do_aparelho.py:141-153; aval fornecido, item 1.
- **Repetido:** a API procura batida do mesmo tipo até cinco minutos antes ou depois da hora efetiva. A porta de gravação também possui proteção de 60 segundos e de instante idêntico. app/api/views_core.py:531-545; app/ponto/registro_batida.py:187-203.
- **Tipo oposto:** janela de 60 ou 300 segundos, conforme a escala, com exceção quando a batida corresponde ao próprio marco. Pode resultar em `ignorada_intervalo`. app/ponto/registro_batida.py:55-80,136-154,218-225; app/api/views_core.py:676-690.
- **Identidade:** a fila possui uma chave local autoincrementada que não acompanha o envio. A parte 3 precisa de identificador persistente, criado antes da primeira tentativa e reutilizado em todo reenvio. app/static/pwa.js:53-54,160-173.

## 4. Android

- Sim, há evidência de envio de `timestamp_dispositivo` e `device_id`. O servidor classifica como APK pela presença de `device_id` e grava a hora recebida. app/ponto/registro_batida.py:83-91; app/api/views.py:679-692.
- A sonda encontrou hora do aparelho nas **51.236 de 51.236 batidas APK**.
- O histórico documenta envio em epoch de milissegundos. app/docs/BACKLOG.md:1678.
- Se o Android calcula ou aplica uma diferença antes de enviar, e se o horário recebido corresponde ao relógio cru em todos os casos, [nao medido].

## 5. Números desde 27/10/2026

Fonte das duas tabelas: sonda fornecida, até 01/01/2027 às 16:03. Conferência independente em produção [nao verificado]. Cada célula contém batidas/pessoas.

| Canal | Total | Chegou entre 3 min e 48h | Mais de 48h | Hora do aparelho no futuro |
|---|---:|---:|---:|---:|
| APK | 51.236/538 | 1.267/237 | 9/9 | 5.379/241 |
| PWA | 5.482/65 | 4/3 | 0/0 | 0/0 |
| Sem canal | 235/170 | 3/1 | 0/0 | 20/13 |

São **1.274 batidas** recebidas com atraso entre três minutos e 48 horas, outras **9** acima de 48 horas e **5.399** com hora do aparelho no futuro. O total de pessoas distintas entre grupos não foi medido.

**Diferença entre chegada e hora do aparelho, em segundos:**

| Canal | Amostra | P1 | P5 | Mediana | P95 | P99 |
|---|---:|---:|---:|---:|---:|---:|
| APK | 49.960 | −52,5 | −0,5 | 0,7 | 3,4 | 40,2 |
| PWA | 7 | 0,9 | 0,9 | 15,2 | 33,1 | 33,1 |
| Sem canal | 205 | −0,8 | −0,1 | 0,6 | 2,1 | 16,7 |

A diferença inclui o tempo de transmissão. A condição realmente offline e o erro absoluto do relógio nas batidas atrasadas estão [nao medido]. Das 5.482 batidas PWA, 5.471 sequer possuem hora do aparelho na sonda.

## 6. Texto para colar no contrato

**P3-20.** O navegador preserva, no instante do toque, a hora crua, o fuso, a diferença calculada em relação ao servidor, o momento desse cálculo, a condição offline e a identidade única do toque. Na reconexão, envia esses dados e a hora corrigida. O servidor confere a correção, sinaliza diferenças suspeitas, vencidas ou incompatíveis com mudança do relógio e guarda a melhor hora sustentada pela evidência, junto da crua e da primeira chegada. Sem evidência suficiente, preserva o toque para conferência. A correção confiável permanece fiscalmente válida após 48 horas, conforme P3-6. O reenvio conserva a mesma identidade e o mesmo NSR. Aval fornecido, itens 1 e 8; app/static/pwa.js:83-173; app/ponto/models.py:80-82. Proposta de construção [nao verificado].

| Caso | Entrada → resposta |
|---|---|
| 13 | Celular 08:07, diferença confiável −420.000 ms, chegada 09:30 → marcação 08:00, crua 08:07, gravação 09:30, alerta de diferença. P3-20. |
| 14 | Celular 07:53, diferença confiável +420.000 ms → marcação 08:00, crua 07:53, alerta de diferença. P3-20. |
| 15 | Diferença vencida, sem rede → preservar diferença e idade; corrigir somente com evidência de continuidade. P3-20. |
| 16 | Diferença nunca calculada → preservar hora crua e indicar correção desconhecida. P3-20. |
| 17 | Relógio alterado após cálculo → sinalizar diferença inconfiável e preservar o toque. P3-20. |
| 18 | Diferença inventada ou hora corrigida no futuro → conferência, com dados originais preservados. P3-7,20. |
| 19 | Hora corrigida confiável recebida após 72 horas → hora fiscal original preservada; DP decide efeito na folha. P3-6,20. |
| 20 | Dois toques distintos que colidem na apuração → dois registros fiscais, com identidades próprias. P2-11. |
| 21 | Reenvio do mesmo toque, inclusive após 48 horas → recuperar o NSR original. P3-15,20. |

Casos propostos, execução [nao verificado]. Leitura encerrada sem criar, editar ou apagar arquivos.

## 01/01 16:05 · sessao 6a8122bd1a3a · - · - · origem=Ronald (tmux)

Todas as linhas investigadas têm correção registrada e caminho correspondente no código. O249 foi absorvida pela lista do admin. Nenhuma recorrência em dezembro ou janeiro foi comprovada. CORTES.md:3691-3709,3750-3756 congela novas alterações do juiz e motor até autorização do Ronald. Consultas e evidências específicas encaminhadas ao agente principal.

## 01/01 16:05 · sessao 72739d55b5df · - · - · origem=Ronald (tmux)

- **1906 — JA FAZ (6 crons), FECHAR resíduo do termômetro.** A catraca confirma seis migrações. Termômetro mantém `ativa=True`, embora consulte a vigência no universo de colaboradores. Erro atual e dano [nao verificado]. Corte de prazo preserva o cron diário. `app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:27-42`, `app/escala/management/commands/termometro_regua.py:35`, `app/docs/CORTES.md:801`.
- **1907 — JA FAZ.** Juíza única, C6 na lista administrativa e recusa de regeneração sem vigência. Em 25/10, 22 vínculos, 18 pessoas, 143 células preservadas. `app/escala/alimentacao.py:205-246`, `app/ponto/portas/celula.py:184-200`, `app/docs/RELATO-ARQUIVO.md:50304-50311`.
- **1911 — JA FAZ.** C7 lê a lavra sem estado de chamado. Em 25/10, correção de 58 para 66 colaboradores na lista e zero avisos antigos vivos. `app/escala/services/regua_na_lista.py:41-62`, `app/docs/RELATO-ARQUIVO.md:50230-50235`.
- **1914 — JA FAZ.** Contador, placar e verificador presentes. Atual cadastro de juízes por varredura está vazio. Em 26/10, 09:14, foram medidas 1.528 escritas em sete dias. `app/chamados/services/vigia_loop.py:71-100`, `app/config/crons.py:2196-2260`, `app/docs/RELATO-ARQUIVO.md:50053-50067`.
- **1915 — JA FAZ.** Filtro múltiplo, agrupamento em memória, coluna Posto primeiro no CSV agrupado e totais no PDF. Em 26/10, 10:16, 560 registros em 180 grupos, totais iguais. Não há período no relatório. `app/relatorios/views.py:1495-1559`, `app/docs/RELATO-ARQUIVO.md:50071-50075`.

Consultas, campos confirmados, referências complementares e ressalvas encaminhados ao agente principal. Nenhuma construção indicada nestes itens, teto zero. `CLAUDE.md:259-283`.

## 01/01 16:05 · sessao fe070d02471d · - · - · origem=Ronald (tmux)

- **1875 — LISTA AO DP.** Regra não cadastrada, PDF e impacto ausentes. Consulta candidata por cargo, posto de lotação mínima 1 e células de trabalho. Não demonstra prontidão devida. `app/docs/LEIS.md:965`, `app/folha/models.py:17-67`, `app/escala/models.py:1978-1993`.
- **1878 — JA FAZ.** Em 15/06/2026, entrada às 19h, às 06h do dia 16 o turno continua aberto. Teto antigo respondia encerrado=1, atual=0. A exceção por data civil sem vínculo está autorizada. `app/ponto/tests/test_c1_dias_encerrados.py:48-51`, `app/ponto/tests/test_juiz_dia_encerrado.py:33`, `app/config/crons.py:2163-2167`.
- **1879 — FECHAR.** Lápide corrigida, juiz registrado. `app/core/placar_estrutural.py:543-548`, `app/core/juizes.py:234-247`.
- **1880 — JA FAZ.** Checkbox, gravação e auditoria presentes, provas de desmarcar e preservar. `app/core/views_config.py:304-341`, `app/templates/core/config/sindicato_form.html:98`, `app/core/tests/test_smoke_clique_sindicato_p5h.py:141-161`.
- **1881 — LISTA AO DP.** Corte literal 19/10, 21h determina medição, preserva regra e exige aprovação para alterar folha paga. Jornada comum CLT 18/09 18h–19/09 06h: sem extensão 420 min, com extensão 480 min. `app/docs/PROMPTS.md:1294`, `app/ponto/tests/test_prorrogacao_pos5h_por_cadastro.py:105-112`.
- **1883 — JA FAZ.** Escritor recarimba derivação, vigia conta projeções vencidas e invalidador respeita competência guardada. `app/ponto/services/fechamento.py:1403,1453,2177-2185,2201-2250`, `app/docs/LEIS.md:160-161`.

Consultas e ressalvas detalhadas enviadas ao agente principal. Produção atual [nao verificado].

## 01/01 16:04 · sessao 0585da2b23a9 · - · - · origem=Ronald (tmux)

- 1862 — **ESPERA !**. 64 arquivos, 28 fora dos diretórios auxiliares, em 19/10. Sem caso financeiro. Apagar exige ! (app/docs/BACKLOG.md:1862; app/docs/LEIS.md:67).
- 1863 — **FECHAR**. Arquivada 18/12, sem prova de dano. O leitor distingue ausência de carimbo explicitamente. Consulta `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',versao_motor='')` (app/docs/BACKLOG.md:1863; app/folha/porta_export.py:289–318; app/ponto/models.py:379; app/docs/CORTES.md:1094).
- 1864 — **JA FAZ**. REV1-REVERSAO-11-12 absorveu o defeito, pousada 21 e 24/12. Script novo inclui campos concretos tipados e restaura pela porta, com prova de ida e volta. O script antigo ainda tem deficiência (app/docs/BACKLOG.md:1788; bin/snapshot_o263_comp10.py:79–106; bin/restore_o263_comp10.py:18–37,122–156; app/ponto/tests/test_reversao_mensal.py:39–45,212–231; bin/snapshot_relavratura_10_2026.py:23–40).
- 1865 — **ESPERA PALAVRA**. Aplicação continua sem vigência própria. Pergunta pendente: a mudança válida no meio da competência passa a valer por trechos desde a data declarada? Exige ! de migration. Teto em voltas [nao verificado] (app/core/models.py:146–166; app/core/regua_cct.py:240–278; app/docs/RELATO.md:17810).
- 1868 — **LISTA AO DP**. 272/446 em conflito territorial, 3 bombeiros, 26 RS em 19/10. Em 11/12, 271/560 com hora de 60 min, 188/402 Londrina/região. PR000687 cl.8 exige 420 min reais equivalentes a 8h e cadastro pode dar 7h. Faltam três PDFs (app/docs/LEIS.md:965,1012,1068; app/docs/RELATO.md:12687; app/docs/BACKLOG.md:1868).
- 1869 — **FECHAR**, podendo reabrir pela medida de dano. Percentual cadastrado sem consumidor, TXT entrega horas, efetivo em dinheiro [nao verificado]. Consulta de exposição usa `regua_para(d.colaborador,d.data,incluir_carga=False)['adicional_noturno_pct']!=20` para `DiaPago` com `horas_noturnas__gt=0` (app/core/regua_cct.py:78–95,442; app/folha/export.py:507–522).
- 1870 — **ESPERA !**. Você autoriza que o administrador cadastre o horário noturno de cada convenção? A faixa fixa 22h–05h permanece, inclusive no motor novo que chama o atual. CCT alternativa com faixa distinta [nao verificado] (app/docs/RELATO.md:19440–19445; app/ponto/motor_calculo_v2.py:44–45,79–116; app/ponto/calculador/regras.py:35, app/ponto/calculador/periodo.py:487–509).

Consultas adicionais e ressalvas sobre as medidas encaminhadas ao agente principal. Nenhuma consulta de produção executada.

## 01/01 16:02 · sessao 3a72ea8cc8ae · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: construtor da juncao 9/10 | onde: app/docs/CORTES.md:5005

**a) Conferência do aval**

- **(0) Verde.** A volta conjunta de 17/38 linhas está expressamente autorizada. Permanecem a prova pela regra e o B3. `app/docs/CORTES.md:5005-5009`; anexo x_1.
- **(1) Verde.** A composição mensal em memória respeita a autoridade única. Tetos 205/200 e 145/80, duas voltas cada. `CLAUDE.md:14-16,39-45`; anexo x_1. [nao verificado]
- **(2) Verde.** Banco de horas fora, dúvidas explícitas e campos administrativos excluídos. `app/docs/CORTES.md:4998`; `app/ponto/models.py:374-375`.
- **(3) Verde.** Média mensal da 12x36 e descanso antigo do horista continuam pendentes. `app/docs/CORTES.md:4989,4997-4999`.
- **(4) Verde.** Reutilizar a comparação única autorizada no anexo x_5. Implementação guardada [nao verificado]. [nao verificado]
- **(5) Verde.** Papéis recebem a resposta candidata em teste. Tetos 75/50 e 75/150, uma volta cada, mais 20 linhas de teste autorizadas. `app/docs/LEIS.md:115`; anexo x_1.
- **(6) Verde.** Medida de impacto por rubrica e dono, com repetição final expressamente autorizada se houver erro do candidato. `app/docs/LEIS.md:124,138`.
- **(7) Verde.** AVISO final e preparação da 13, cuja abertura continua dependendo de autorização. `CLAUDE.md:39-59,189-193`; anexo x_1. [nao verificado]

**b) Rito**

A sequência proposta confere, inclusive o encadeamento antes do pouso e a guarda dos onze testes caso 9/10 parem. `app/docs/CORTES.md:3935,5005-5009`; anexo x_1, VEZ.

Observações:

1. Os anexos não estão como arquivos na cópia. Usei os textos fornecidos. A árvore guardada, as 17/38 linhas, os 385 testes e os 14 mutantes [nao verificado]. [nao verificado]
2. Antes de cada verificador, cabe a volta intermediária. Mutantes na cadeia que abre o opus final. Conferência registrada pelo escritor do recibo, quando exigível. `CLAUDE.md:150-155`; `app/docs/CORTES.md:1041`; `bin/disjuntor.py:3395-3414`.
3. Continua obrigatória a medida de desempenho da batida e do recálculo individual. A suite e a bateria certificam a árvore do comboio. `app/docs/CORTES.md:3934,3244`; `.claude/skills/raias-e-pouso/SKILL.md:41-49`.
4. O AVISO anterior das 64 regras, 26 itens e medida semanal permanece devido. O recibo externo do holerite e as contagens destinadas ao jurídico [nao verificado]. `app/docs/CORTES.md:5007`.
5. **A competência do caso de origem exige cuidado.** O juiz atual limita o corte a 2–28. Corte 1 em 02/2027 devolve 02/01–01/02. O caso civil expressamente autorizado pode usar a janela fornecida em memória. A integração deve provar também a janela oficial, sem alterar seu juiz. `app/ponto/janelas.py:22-34,48-70`; `app/ponto/tests/test_periodo_apuracao.py:43-44`.

**c) As onze contas da A4**

1. Comum: 20 × (240 + 264) = **10.080 min**, quatro semanas com descanso devido. `app/docs/CORTES.md:4989,5001`.
2. **Origem correta.** 17 × 504 + 3 × 624 = **10.440 trabalhados**. As três saídas acrescentam 120 cada. Autorizada 120 pagos, recusada zero de HE, indecisa 120 pendentes. Na semana, 2.880 − 2.520 = 360 excedentes brutos. Nenhuma duplicação dos 120 já pagos. Reflexo = 120 ÷ 6 = **20 min**. `app/docs/LEIS.md:117`; `app/docs/CORTES.md:4989,5001`.
3. Falta e abono: 17 × 504 + 384 = 8.952. Falta 504, abono 504 + 60 = 564, atraso 60. Soma 10.080. Perde um descanso. `app/docs/LEIS.md:113,122-123`; `app/docs/CORTES.md:4997`.
4. 12x36: 14 × (300 + 360) = 9.240. CLT dobra zero. Com cláusula expressa, dobra 660 e reflexo dessa dobra zero. `app/docs/LEIS.md:120`; `app/core/regua_cct.py:505-508`; `app/docs/CORTES.md:3883`.
5. Noturno: 20 × (240 + 180) = 8.400 de relógio. 8.400 × 8/7 = 9.600 legais, com a jornada declarada do exemplo. `app/docs/LEIS.md:85`; `app/docs/CORTES.md:4991`.
6. Fronteira: março 23 × 504 + 120 = 11.712. Abril 22 × 504 = 11.088. Reflexo 20 atribuído ao domingo 04/04, nos intervalos civis fornecidos. `app/docs/CORTES.md:4989`.
7. Admissão/desligamento: dez dias × 504 = 5.040. `app/folha/export.py:1506-1510`.
8. Troca: 5.040 + 4.620 = 9.660 previstos. Plantão incompleto perde 60 + 120 = 180. Trabalho 9.480. `app/docs/LEIS.md:113`; `app/ponto/calculador/cadastro.py:27-90`.
9. Isento: zero eventos de ponto, prontidão não aplicável. `app/folha/export.py:495-497,1287-1292`.
10. Dúvida: 19 × 504 + 240 = 9.816 conhecidos. Restam 264 em dúvida. `app/docs/CORTES.md:4992`; `app/docs/LEIS.md:122`.
11. Órfão entre vínculos: acréscimo de 120 trabalhados, sem adicional presumido. `app/ponto/services/fechamento.py:1022-1042`.

As onze contas fecham nos intervalos e cadastros descritos. A ressalva de integração é a observação 5.

**d) Entradas e composição que faltam na cópia**

- Porta mensal em memória e composição diária nova. Hoje o DIFF imprime respostas parciais. `app/ponto/management/commands/diff_calculador.py:69-99`.
- Uso do universo oficial e semanas completas nas bordas. Hoje a rota V3 seleciona colaboradores diretamente e usa somente a janela mensal. `app/ponto/services/fechamento.py:511-572`; `app/ponto/management/commands/diff_calculador.py:73-86`.
- Carregador de fatos por jornada, inclusive classificação normal/folga e ajuste individual. Os parâmetros existem, mas o DIFF ainda não os fornece. `app/ponto/calculador/intrajornada.py:7,62-85`; `app/ponto/management/commands/diff_calculador.py:89-96`.
- Trabalho conhecido dos órfãos, separado das rubricas indeterminadas. A composição atual do noturno perde a resposta na presença de causas. `app/ponto/calculador/noturno.py:55-70`; `app/ponto/services/fechamento.py:1022-1042`.
- Para 11b, composição das anomalias, dias incertos, causas e procedência. O juiz de retenção existente precisa receber os fatos carregados, pois hoje ignora a grade recebida e consulta novamente. `app/ponto/services/fechamento.py:1291-1388`; `app/folha/export.py:1524-1533,1574-1580`; `app/core/regua_cct.py:463`.

São entregas da própria 11. As portas anteriores de cadastro, pares e créditos já existem. `app/ponto/calculador/cadastro.py:27`; `app/ponto/calculador/dia_e_pares.py:17,73`; `app/ponto/calculador/pontualidade.py:20`.

**e) Selo da porta única**

Proposta usando o nome técnico `fechar_mes_v3`, ainda a definir pela sessão. Alterações em `app/ponto/tests/test_s5b_porta_unica.py`:

- Após linha 30, declarar `PORTA_MES = os.path.join(RAIZ, 'ponto/calculador/fechamento.py')`.
- Na linha 58, localizar `fechar_mes_v3` em `PORTA_MES`, mantendo a exigência das duas cargas. Acrescentar a exigência de que `_dia_e_pares_v3` chame `fechar_mes_v3`.
- Na linha 68, acrescentar ao conjunto `portas`:

```python
portas |= {'fechar_mes_v3', 'carga_dia_e_pares', 'cadastro_dos_dias'}
```

- Substituir a seleção das linhas 80–83 por:

```python
ramos = {
    DIFF: ('_dia_e_pares_v3', {'fechar_mes_v3'}),
    PORTA_MES: ('fechar_mes_v3', portas - {'he_diaria', 'fechar_mes_v3'}),
    noturno: ('noturno_dos_julgados', {'he_diaria'}),
}
```

- Usar essa seleção com as mesmas asserções das linhas 84–85. Transferir a conferência de `classificacao` das linhas 86–88 para `PORTA_MES`. Preservar a varredura residual e por apelidos das linhas 89–98, acrescentando os nomes finais das portas 9/10 ao conjunto.
- Preservar integralmente as conferências da porta antiga, linhas 100–205. Acrescentar defeitos plantados de chamada direta às parcelas pelo DIFF e de chamada da porta mensal por leitor de produção. `app/ponto/tests/test_s5b_porta_unica.py:79-98,683-705`.

## 01/01 16:01 · sessao 3ee647ba6df1 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir P2A com o livro no ar | onde: CLAUDE.md:175 [nao verificado]

## A. Conferência dos oito itens

1. **Verde.** As seis escolhas cabem no corte de Ronald. As escolhas 3, 5 e 6 ficam em papel até a parte 3. CLAUDE.md:28-29. [nao verificado]
2. **Verde.** P2A autorizada, com escritor único, tabela fiscal imutável e numeração por CNPJ. CLAUDE.md:23-25. [nao verificado]
3. **Verde.** P2B autorizada após P2A. Responsável sem CPF recebe indicação de ausência, conforme determinação expressa do aval. [nao verificado] [nao verificado]
4. **Verde.** Marco desligado, sem interface de ativação, por determinação expressa que excepciona a regra geral de cadastro. CLAUDE.md:36-37. [nao verificado]
5. **Verde.** Preservar a batida mesmo com falha fiscal respeita a zona inviolável. CLAUDE.md:125-126. [nao verificado]
6. **Verde.** CPF na tabela fiscal autorizado expressamente, com obrigação de mascaramento na sombra. bin/sombra_regras_pessoais.py:1-8.
7. **Verde.** Código centralizado, com representação provisória expressamente autorizada. CLAUDE.md:34-35. [nao verificado]
8. **Verde.** A perda da correção do relógio no envio offline está confirmada. app/static/pwa.js:107-119,160-169.

**O1.** O dossiê anterior consta da cópia. Os avais de 01/01 e os cinco anexos foram conferidos pelo texto fornecido. Seu registro no repositório e o pouso do livro estão [nao verificado]. app/docs/CORTES.md:4950.

## B. Rito

Correto quanto aos tetos, duas voltas, sequência das fatias e construção pelo Codex. `models.py` comum é permitido. CLAUDE.md:329-333.

**O2.** Completar o rito com:

- Volta intermediária antes do verificador. CLAUDE.md:151-154.
- Mutantes na cadeia que abre o opus final. app/docs/CORTES.md:1041.
- Suite inteira verde, opus final, APROVA-DIFF do diff efetivo e deploy pela porta existente. .claude/skills/cura-e-selos/SKILL.md:50-57, .claude/skills/codex-e-agentes/SKILL.md:28-32.
- Linha LEI-AKITA no commit, com padrão existente. CLAUDE.md:62-69. [nao verificado]
- Preservar as precedências de telas novas e dos construtores já abertos, conforme VEZ do aval fornecido. Estado atual da fila [nao verificado].

**O3.** Campo do marco com valor nulo e `editable=False`. O admin de Empresa permite editar campos comuns. Provar o limite de uma consulta adicional com o marco desligado. app/colaboradores/admin.py:20-36.

## C. Tabela fiscal e máscara

**O4.** O menor desenho é manter o gatilho fiscal fechado em produção e prever a exceção exclusiva da máscara no banco de ensaio. A flag Python `BANCO_DE_ENSAIO`, sozinha, é insuficiente para uma guarda SQL. app/ponto/registro_batida.py:480-493.

- Conferir a flag, o banco efetivamente conectado (`current_database() = 'sombra'`) e o destino de ensaio. Já existe precedente da dupla conferência. bin/sombra_mascara.py:32-39.
- Restringir a exceção SQL aos campos pessoais, durante a transação da máscara, com marcador local específico. Preservar a recusa de UPDATE em produção mesmo com marcador presente. Proposta técnica [nao verificado].
- Inventariar CPF e nome, aplicar máscara determinística e conferir valores mascarados no selo. bin/sombra_regras_pessoais.py:190-194, bin/sombra_selo_pessoal.py:23-34.
- Para testar a cadeia, gerar registros sintéticos depois da máscara, pois a troca do CPF altera os bytes do SHA. Anexo x_2, P2-7 [nao verificado].
- O gatilho de TRUNCATE do livro não está na cópia. Sua implementação está [nao verificado].

**O5.** Cuidado com o erro engolido. O registrador atual imprime a exceção e o traceback, que podem trazer CPF em detalhes de erro do banco. Registrar código de falha sanitizado e testar o sigilo. app/core/observ.py:73-92.

## D. Trava por CNPJ e transações

**O6.** Proposta de encaixe, a provar na P2A [nao verificado].

- Primeiro preservar a linha do livro. Depois, em transação fiscal própria e curta, obter a trava por schema e CNPJ normalizado, conferir reenvio, ler último NSR, calcular SHA e inserir. Precedente de trava em app/core/services/carga_semanal.py:35-40.
- Usar tentativa de aquisição sem bloqueio, com prazo total curto para eventuais novas tentativas e comandos SQL. Esgotado o prazo, registrar a falha e deixar a batida seguir.
- Capturar a exceção fora do `atomic()` fiscal, para que o rollback não contamine a transação seguinte.
- O NSR deve estar confirmado antes do julgamento da batida. Se a transação posterior da batida desfizer sua escrita, o registro fiscal permanece.
- Se houver uma transação externa envolvendo ambos, sair do savepoint não confirma nada. Seu rollback desfaz também o NSR, sem consumir número. Provar essa fronteira nas três portas. app/api/views_core.py:392, app/api/views.py:414, app/ponto/views.py:264.
- Medir a concorrência real, inclusive dois sucessos simultâneos e falha sob contenção. Resultado de latência [nao verificado].

## E. Casos corrigidos da P2A

Anexo x_2, seção 3, ajustado à ausência dos registros cadastrais da P2B [nao verificado].

| Caso | Resposta esperada |
|---|---|
| 4 | Dois postos do mesmo CNPJ batem simultaneamente → NSR 1 e 2. |
| 5 | Outro CNPJ faz o primeiro toque → NSR 1 próprio. |
| 6 | Reenvio do NSR 2 → conserva NSR 2. |
| 7 | Novo toque do mesmo tipo → NSR 3. |
| 8 | Toque oposto colado, recusado → NSR 4. |
| 9 | Trabalhador em férias → NSR 5, mantendo a recusa. |
| 10 | Falha antes da confirmação → nenhum número consumido; próximo NSR 6. |
| 15 | Toque anterior ao marco → livro, sem NSR. |

**O7.** O escritor anexado usa `bulk_create(ignore_conflicts=True)` e devolve duração. A P2A precisa recuperar a identidade da linha realmente gravada, inclusive no reenvio, preservando a regra de cada chegada sem hora. O número recuperado fica interno, mantendo a resposta da batida. Anexo x_5 [nao verificado].

## F. Censo para o construtor

- Livro: escritor único `registra_toque`, chamado pelas duas APIs e pelo navegador, conforme anexo x_5. Implementação integrada [nao verificado]. Portas na cópia: app/api/views_core.py:392, app/api/views.py:414, app/ponto/views.py:264.
- Empresa: criação, alteração e normalização. app/colaboradores/services/estrutura.py:81-111. Admin de Empresa admite exclusão sujeita às proteções dos relacionamentos. app/colaboradores/admin.py:21-44, app/colaboradores/models.py:222,323.
- Colaborador: admin somente leitura, inclusive exclusão. app/colaboradores/admin.py:73, app/core/admin.py:66-79. Desligamento e transferência em app/colaboradores/services/desligamento.py:229, app/colaboradores/views.py:1587,1679.
- Fusão ou exclusão física por instrumentos externos [nao verificado]. Preservar identificadores históricos e impedir cascata sobre o livro fiscal.
- Cópia de ensaio: `bin/sombra.sh` restaura os dumps e chama máscara e selo. bin/sombra.sh:329-350,391-401. O incremental também chama ambos, mas usa relação própria de tabelas. bin/sombra.sh:202-207, bin/sombra_incremental.sh:34-37.
- Declarar entidades e respectivos escritores em `FAMILIA_DE` e `PORTAS`, com contrato que morde. app/core/portas.py:13-16,40-44,108-115.
- Inscrever módulos novos com `@bolha`, `@entra`, `@sai`, `@invariante`. app/core/tests/test_selo_mapa_contrato.py:44-52.
- Livro e escritor fiscal são portas de gravação. Juiz novo exige corte literal. CLAUDE.md:73-76.
- Contratos que varrem fonte devem usar o leitor canônico. app/core/tests/test_o20_contrato_julga_codigo.py:204-208.

**O8.** A PWA guarda o horário corrigido e a diferença, mas transmite apenas a hora crua. app/static/pwa.js:109-119,163-169. Pessoas afetadas desde 27/10/2026 e comportamento do Android **não medidos** [nao verificado]. A pergunta ao Ministério deve fechar a codificação, caixa hexadecimal, registro antecessor e precisão dos segundos, conforme P2-7 a P2-9 do anexo [nao verificado].

## 01/01 16:01 · sessao c8823006495e · ENTRADA-LOTE44-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada [nao verificado] | onde: BACKLOG.md:1902-1927

A leitura do código e da lei viva permanece pendente. Não há base verificada para emitir o julgamento dos 20 itens, formular consultas de produção ou autorizar uma obra construtora. [nao verificado]

## 01/01 15:59 · sessao b5e3727a6023 · SMOKE-CONTAS-SETORES-INTERMITENTE · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar o RED e o mutante | onde: app/core/tests/test_smoke_contas_setores.py:360

Concordo com a troca. `atualizarLista()` usa o formulário do filtro como origem do pedido HTMX (`app/templates/core/config/contas_setores.html:111`).

Apliquei exatamente o anexo. Diff de **+2/−1 no teste**, zero no produto, nenhuma conferência alterada (`app/core/tests/test_smoke_contas_setores.py:359`).

Não identifiquei outro ponto sujeito à mesma corrida na lista. As três gravações aguardam `acao`, inclusive antes do encerramento. A concorrência intencional permanece preservada (`app/core/tests/test_smoke_contas_setores.py:383–391`).

**Mutante:** retirar `#filtro-contas-setores.htmx-request` do seletor da linha 360, restaurando a corrida original.

RED e execução do mutante pela sessão [não verificado].

## 01/01 15:59 · sessao d78b68627665 · ENTRADA-LOTE42-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/core/services/aplicacao_convencao.py:51

As 23 linhas conferem com `app/docs/BACKLOG.md`. O arquivo avulso `x_1_linhas.md` não está na cópia, por isso usei o anexo da mensagem. Hash Git e estado atual da produção [nao verificado].

**Critério de entrada.** Abaixo de dez colaboradores, sem dinheiro exportado errado, cabe saída simples. Toda construção exige teto. Instrumentos têm pouso próprio. `CLAUDE.md:255-283`, `app/docs/LEIS.md:60-61,133,140`. Nos itens encerrados, teto de construção zero. Novo ato sobre motor, exportada ou dado de escala/vínculo exige `!`. `CLAUDE.md:123,193-195`.

## Leitura dos 23 registros

- **1693 — O243.** ESPERA PALAVRA. O corte ESMERIL-V2-DISPARO-2912-0330 mantém expressamente a O243 parada e o estrutural em 19/20. O censo dos 30 testes individuais mais lentos continua [nao medido]. SELOS-LENTOS mede selos de host, outro universo. Em 01/01, 148/149 selos levaram até 200s. Cruzamento com livro dos toques, motor novo e PIRAMIDE-DOS-JUIZES conforme a família. Pergunta: **Autoriza liberar somente a medição da O243?** `app/docs/CORTES.md:3746-3754`, `app/docs/BACKLOG.md:1550,1693`, `app/docs/LEIS.md:138-140`.
- **O243(a–d).** (a) Em 18/10, 210 dias, 559 perguntas pela FK contra 542 pelo fio. Ainda existem as duas travessias, com usos distintos; dano atual [nao verificado]. (b) Em 23/10, 16 residuais: 12 DP, 3 batida/porta, 1 cadastro. O vigia já classifica. (c) Os 25 sem pai têm lista de cadastro; os 30 curados sem rejulgamento dependem de prova atual. (d) `disputa_so_de_falta` foi eliminada pela L-111. Consultas abaixo. `app/docs/BACKLOG.md:1271,1693`, `app/ponto/services/cartorio.py:1644-1659`, `app/chamados/services/vigia_fio.py:438-469`, `app/escala/services/cadastro_realidade.py:575-608`, `app/chamados/juizes.py:2935-2938`.
- **1701 — O250.** Instrumento já construído na cópia. Declaração pelo escritor e leitura pelo gerador. Em 11/10 17:3x, 30 cópias/raias, 9 raias reais, 7 sem agente e 6 velhas. Pouso atual [nao verificado]. Cabe pouso próprio, sem nova construção ou `!`. `bin/raia_agente.sh:47-78`, `bin/raias_estado.py:89-135`, `bin/gerar_estado.py:197-211`.
- **1784 — O279.** Ainda há defeito estrutural no religador. Em 15/10, 03:00–09:22, os 37 ticks disseram parada legítima, embora a sessão precisasse retomar. O corte LIMPEZA-2-ALARME-1212-0850 retirou justamente a autoridade proposta em outubro. Hoje a ocorrência [nao verificado]. **Ronald quer manter a O279 após a retirada daquele alarme?** Espera palavra, sem teto liberado. `bin/keepalive.sh:3-9`, `app/docs/BACKLOG.md:1784`, `app/docs/CORTES.md:1029`.
- **1795 — O286.** Fechada. A sombra usa PostgreSQL próprio. Em 15/10, 9/10→0/10 conexões no banco cliente e CPU 22–54%→0–2,77%. Estado atual dos containers [nao verificado]. Instrumento de infraestrutura encerrado. `bin/sombra.sh:72-74,350`, `app/config/settings/sombra.py:47-51`, `app/docs/BACKLOG.md:1795`.
- **1799 — O290.** Feita em 16/10 03:0x. Antes apresentava 13 de 24 medidas. Hoje deriva as chaves e preserva os motivos de ausência de medição. Instrumento encerrado, sem alteração de dinheiro. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:298-320,349-357`, `app/docs/BACKLOG.md:1799`.
- **1800 — O291.** Fechada em 16/10. O ensaio de 01:07–01:37:27 executou 75 comandos; a documentação antiga dizia 64. Hoje a duração e o início são derivados. Instrumento encerrado. `app/config/crons.py:156-160,276,403`, `app/docs/BACKLOG.md:1800`.
- **1804 — O295.** No ar desde 16/10 14:1x. O selo antigo dizia zero nomes às 13:38:26; o novo acusou o vazamento às 14:02:51 e passou após republicação às 14:05:26. Máscara e conferência compartilham o predicado, e o selo lê os arquivos rastreados. A decisão de 17/10 mantém a história publicada. `bin/nome_no_texto.py:96-114,169-215`, `bin/raspar_publico.py:30-37`, `bin/tests/test_publicacao_sem_nome.sh:62-78`, `app/docs/PROMPTS.md:1250`.
- **1805 — O296.** Aberta. Em 16/10 havia dez comentários com identificação, nove fora da zona protegida e um no motor. Hoje [nao medido]. Cabe substituição textual nos nove durante os marcos respectivos. O décimo exige `!` nominal. Cruza o motor protegido. **Autoriza retirar a identificação também do comentário em `motor_calculo_v2.py`?** `app/docs/BACKLOG.md:1805`, `app/docs/RELATO.md:19611-19617`, `CLAUDE.md:123`.
- **1814 — O305.** Ainda há referência quebrada em `periodo.py:680`, apontando para o antigo offset 1604. A função está em 2039. `intervalo_cadastrado` está em 518-519 e as chamadas do teto em 3184,3658,3995. Dano de execução zero segundo o registro de 17/10. Corrigir referência por nome no próximo marco da O280, teto proposto de uma volta, sem tocar a zona protegida sem `!`. `app/ponto/calculador/periodo.py:518-519,680`, `app/ponto/motor_calculo_v2.py:2039,3184,3658,3995`, `app/docs/LEIS.md:134`.
- **1815 — O306.** No ar desde 18/10. Em 17/10 23:2x, sete respostas do col1805/#32179 reapareciam. A porta atual valida o marco e devolve sucesso após o recibo. Foram 85 entradas e 21 saídas na cura. Saldo encaminhado à O317/DP; integração específica com Haiku e smoke atual [nao verificado]. Cruza `app/api/views.py` e livro dos toques pelo vigia. `app/chamados/juizes.py:643-669`, `app/api/views.py:2627-2639`, `app/docs/BACKLOG.md:1815,1835`.
- **1816 — O307.** No ar desde 18/10 03:3x. Em 17/10, o pedido repetido criou job 6 após o 5 terminar. Isso é permitido pelo contrato O284. Hoje o rodapé informa a criação de novo caderno quando o anterior terminou. `app/relatorios/lote_espelho.py:87-116`, `app/templates/relatorios/_lote_espelho_progresso.html:71-81`, `app/docs/BACKLOG.md:1793,1816`.
- **1817 — O308.** No ar desde 13/12 10:57; às 11:00, 15/15 vínculos corretos. Origem de 17/10: tela mostrava 17/10, vínculo 18/10. Hoje o gravado e a proposta de alteração aparecem separadamente. Cruza aparência/VINCULAR-UI em `_fase_12x36.html`. Alteração de vínculo exigiria `!`. `app/colaboradores/views_fase.py:48-53,124-129`, `app/templates/colaboradores/partials/_fase_12x36.html:8-18`, `app/docs/LEIS.md:162`.
- **1818 — O309.** Aviso correto no ar desde 18/10 03:3x. O juiz aplica piso no empate de nível e a tela explica a regra. Enquadramento Vigilantes/SINEEPRES segue ao DP, inclusive a exclusão territorial de Londrina e de atividade de vigilância da PR000573/2026. Efeito financeiro atual [nao medido]. `app/templates/core/config/aplicacoes.html:36-49`, `app/core/regua_cct.py:252-293`, `app/docs/LEIS.md:1012,1059`.
- **1819 — O310.** Ambas as partes resolvidas. Em 17/10, o bloco sumia na aba Espelho. Hoje está antes das abas; Raio-X da Folha pousou em 19/10 12:48. A retirada de dezembro foi do Raio-X da Central. Cruza PILULA-UMA-MEDIDA em `painel_colaborador.html`. `app/templates/colaboradores/partials/painel_colaborador.html:26,51`, `app/docs/BACKLOG.md:1828`, `app/folha/urls.py:46`, `app/docs/LEIS.md:905`, `app/docs/CORTES.md:5032-5046`.
- **1820 — O311.** Fechada sem prova em 18/12. Em 17/10 23:2x, #32184 tinha ida e volta aprovadas. FCM possui envio, mas recebimento nativo e cobrança efetiva [nao verificado]. REGISTRO-LIMPO-1812-1830 permite retorno somente com caso real. `app/chamados/services/disputa_emissao.py:2065-2090`, `app/chamados/fcm_utils.py:90-113`, `app/docs/CORTES.md:1094`.
- **1822 — O313.** Fechada. Em 13/10, O261 foi interrompida às 15:37; quatro dias depois ainda não havia voltado. Hoje o medidor integrado ao ESTADO alarma pelo prazo de 24h. Instrumento L-119. `bin/interrompidas_estado.py:86-137`, `bin/gerar_estado.py:212-232`, `app/docs/LEIS.md:142`.
- **1829 — L7-AJUDA.** A prosa continua no template. Sem dano demonstrado desde 18/10, [nao medido]. A caixa existente responde ao usuário. A mudança cruzaria O280 em `core/regua_cct.py`. Fecha sem refatoração. `app/templates/core/config/aplicacoes.html:36-49`, `app/docs/LEIS-UI.md:77-85`, `app/docs/BACKLOG.md:1829,3597`.
- **1830 — EMPATES-SEM-VIGENCIA.** **Ainda erra no código.** Exemplo sintético em 01/01: duas aplicações ativas de mesmo nível, uma vencida e uma vigente. Tela acusa 1 empate/piso legal; juiz seleciona 1 CCT vigente. Pessoa e horário reais [nao verificado]. Saída simples pelo contador; cruza O280 em `core/regua_cct.py`. LATERAIS-SEGUNDA-LEVA-1611, de 16/11, exige censo e decisão da referência. Texto literal no CORTES [nao verificado]. **Usamos a competência selecionada como referência da vigência?** Teto proposto de uma volta após resposta, sem alteração financeira. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:277-293`, `app/core/views_config.py:377-389`, `app/docs/BACKLOG.md:1830`, `app/docs/PROMPTS.md:2410`.
- **1837 — O318-DIA-MISTO.** Feita, arquivada em 18/12. No #27329, 29/09, oferecia 08:00 já validada e omitia 12:00, 13:00 e 17:00 aceitas. Hoje projeta cada marco com a guarda real. Cruza livro/ESMERIL-V2 em `app/api/views.py:1083-1104`. `app/chamados/services/declaracao_texto.py:468-545`, `app/chamados/services/fio.py:797-800`, `app/docs/BACKLOG.md:1837`.
- **1842 — A2.** Fechada em 16/11 sem construir. Unidade carimba, lote preserva a chave que pode envelhecer. Medição histórica: 3.656/124.774 tinham a chave, com zero leitor de produção registrado. Reabre se nascer leitor. Corte LATERAIS-SEGUNDA-LEVA-1611 registrado em `PROMPTS.md`; literal no CORTES [nao verificado]. `app/ponto/portas/celula.py:103-115,2072-2078`, `app/ponto/services/cartorio.py:2398-2421`, `app/docs/BACKLOG.md:1842`.
- **1843 — CARD-SEM-DIA.** Defeito latente. Sem dia derivável, oferece Enviar hora e a porta responde `sem_data`; correto seria aviso da impossibilidade. Em 13/12, zero de 3.550 chamados. Hoje [nao medido]. Fecha pela medida disponível. Cruza a projeção consumida pela API. `app/chamados/services/declaracao_texto.py:338-341,502-508,537-547`, `app/docs/BACKLOG.md:1843`.
- **1844 — API-CHAMADOS-V2.** Fechada sem construir em 13/12 20:40. A API já consulta perguntas vivas e a porta recusa pergunta morta com 404/400. Cliente [nao medido]. Arquivo comum com livro e ESMERIL-V2, `app/api/views.py`. `app/chamados/services/pergunta_no_app.py:72-92`, `app/api/views.py:1027-1041,2609-2639`.
- **1861 — EXCECAO-IMPORT-TARDIO.** A necessidade histórica de uma exceção em 19/10 foi superada pela saída existente de dois pousos da P14, em 21/12. O verificador permanece. Novo bloqueio dessa classe [nao verificado]. Instrumento encerrável. `app/docs/BACKLOG.md:1153,1861`, `app/docs/CORTES.md:2501-2514`, `bin/import_tardio_contra_o_ar.py:150-213`.

## Sondas somente leitura — 12/2026 e 01/2027

Nenhuma executada. Resultados atuais [nao medido]. Contar para cada `(m,a)` em `[(12,2026),(1,2027)]`, usando `cf = ponto.services.fechamento.competencia_do_fato`. Para cada conjunto de pares `(c,d)` de colaborador e dia, filtrar `d is not None and cf(c,d)==(m,a) and d<=hoje`; contar IDs distintos e pares distintos. `app/ponto/services/fechamento.py:2015-2024`.

| Item | Consulta ou sonda mínima |
|---|---|
| O243(a) | Por `CelulaDia`, comparar conjuntos de `PerguntaDisputa.objects.filter(celula=cel)` e `.filter(chamado_destino__celula=cel)`, aplicando `pergunta_viva(p)` aos dois. Contar pares divergentes. `app/chamados/models.py:3037-3044,4337-4342` |
| O243(b) | `r=vigia_fio.censo(limite=CelulaDia.objects.count()); CelulaDia.objects.filter(pk__in=r['celulas_do_fio_morto'])`. Contar por classe de `r['classes_do_fio_morto']`. `app/chamados/services/vigia_fio.py:296-303,438-469` |
| O243(c) | `beco_em_lote([(e,*janela_fechamento(m,a,e)) for e in Empresa.objects.filter(ativa=True)],hoje,agora=agora)`; selecionar retornos com `perguntas` e sem `pai_limbo`. Para os 30, selecionar células `veredito='indefinida',protestos__contains=['PREVISTO_COM_DIA_INDEFINIDO']` e testar `not cadastro_do_dia_carregado(cel.colaborador_id,cel.data,agora=agora)['folga_nao_definida']`. Esta última é sonda de candidatos. `app/escala/services/cadastro_realidade.py:501-608`, `app/ponto/supra_juiz.py:195-212`, `app/escala/models.py:2066-2075` |
| O306 | `[(p.colaborador,p.celula.data if p.celula_id else p.data_evento) for p,k,_ in vigia_carimbo.classificar() if k!='com_registro']`. Separar por `k`. Sucesso exibido sem gravação exige trilha do cliente. `app/chamados/services/vigia_carimbo.py:82-128` |
| O308/O309/1830 | Universo comum `CelulaDia.objects.select_related('colaborador__empresa').filter(data__range=(ini,fim))`, com `janela_fechamento(m,a,e)` por empresa. Para cada célula, `v=vinculo_do_dia_carregado(cel.colaborador_id,cel.data)`. `app/escala/alimentacao.py:309-337`, `app/escala/models.py:1974-1988`, `app/ponto/janelas.py:66-69` |
| O308 | No universo acima, selecionar `v and v.tipo_escala.tipo_ciclo in CICLOS_COM_FASE`. Mede alcance. Cliques históricos [nao verificado]. `app/escala/models.py:1130-1135`, `app/escala/services/fase_na_tela.py:20` |
| O309 DP | No mesmo universo, `s,mot=_aplicacao_vigente(e,v.posto.praca_id if v else None,cel.data)`; selecionar regime CCT e `s.cct_registro_mte=='PR000573/2026'`. Separar por praça/cargo para conferência do DP. `app/core/models.py:37-46,148-166`, `app/colaboradores/models.py:323-329` |
| 1830 | `G=empates()`; para cada célula de regime CCT e chave `k` em `{(e.pk,praca_id),(e.pk,None)}` presente em G, selecionar `_aplicacao_vigente(e,praca_id,cel.data,aplicacoes=G[k])[1] != ('empate:praca' if k[1] else 'empate:empresa')`. Mede pessoas/dias alcançados pelo falso alerta. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:252-293` |
| O310 | `R=RetratoFolha.objects.filter(mes=m,ano=a)`; para `r in R`, ler `linhas_do_retrato(r)`, contar `l['colab']` distintos e pares `(l['colab'],d)` para `d in l.get('datas') or []`. Mede alcance, não visualizações do defeito. `app/folha/models.py:389-456`, `app/folha/retrato_folha.py:137-150` |
| O311 | Por colaborador, `consulta_do_app(c)['pendentes']`, contando dia da célula ou `data_evento`. Separar `bool(c.fcm_token)`. Recebimento nativo [nao verificado]. `app/chamados/services/pergunta_no_app.py:76-92`, `app/colaboradores/models.py:356` |
| O318 e 1843 | Por colaborador, `montar_chamados_fio(c)`, selecionar `ch.status_local in ('aberto','em_analise') and not ch.ticket_id_glpi and ch.eh_furo and not ch.tem_pergunta_viva`. Para O318, `{x['aceita'] for x in ch.marcos_projetados}=={True,False}`. Para 1843, `dia_do_fato(ch) is None`. Neste último, só data de criação é contável; dia do fato desconhecido. `app/chamados/services/fio.py:695-719,797-800` |
| A2 | `CelulaDia.objects.filter(ata__has_key='precedencia')`. Contar estoque de pessoas/dias; dano não demonstrado. `app/escala/models.py:2077`, `app/ponto/portas/celula.py:2072-2078` |
| 1844 | Por colaborador, `f={}; list(chamados_visiveis_colab(c,fotografia=f))`; selecionar perguntas de `f['consulta']['pendentes']+f['consulta']['historico']` de disputa aberta com `not pergunta_viva(p)`. Contar pessoas/dias. `app/api/views.py:1027-1041` |
| O290/O307 | O290: `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa')`, última foto por `escopo_id`, ler motivos em `detalhe`. O307: `LoteEspelho.objects.filter(mes=m,ano=a).values('chave','estado','criado_em','concluido_em','alvo')`. Pessoas/dias efetivamente afetados não são recuperáveis desses campos. `app/inteligencia/models.py:81-95`, `app/relatorios/models.py:113-143` |
| O295/O296 | Repetir o predicado sobre publicação e comentários Python com `Colaborador.objects.values_list('nome',flat=True)`, retornando somente localização e contagem. Dia de folha inaplicável. `app/colaboradores/models.py:322`, `bin/nome_no_texto.py:198-215` |

Para os demais instrumentos e problemas exclusivamente textuais, contagem de pessoas/dias de folha é inaplicável. A medida pertinente é duração, ocorrência ou sítio documental, conforme cada registro acima.

## Fecho

| Linha | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 1693 | O243 geral/(a) | ESPERA PALAVRA | Corte mantém parada; duas travessias exigem censo. | app/docs/CORTES.md:3750-3751 |
| 1693 | O243(b) | LISTA AO DP | Vigia já distingue os destinos. | app/chamados/services/vigia_fio.py:438 |
| 1693 | O243(c) | ESPERA PALAVRA | Cadastro tem lista; rejulgamento exige prova atual. | app/docs/BACKLOG.md:1693 |
| 1693 | O243(d) | FECHAR | Juiz órfão eliminado. | app/chamados/juizes.py:2935 |
| 1701 | O250 | JA FAZ | Instrumento presente; falta comprovar pouso. | bin/gerar_estado.py:197 |
| 1784 | O279 | ESPERA PALAVRA | Autoridade proposta foi retirada. | app/docs/CORTES.md:1029 |
| 1795 | O286 | FECHAR | Sombra separada do banco cliente. | bin/sombra.sh:72 |
| 1799 | O290 | JA FAZ | Contadores incluem motivos de ausência de medição. | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:309 |
| 1800 | O291 | FECHAR | Duração derivada. | app/config/crons.py:276 |
| 1804 | O295 | FECHAR | Predicado compartilhado e selo presentes. | bin/raspar_publico.py:31 |
| 1805 | O296 | ESPERA ! | Décimo comentário está na zona protegida. | CLAUDE.md:123 |
| 1814 | O305 | FATIA DE O280 | Referência documental ainda envelhecida. | app/ponto/calculador/periodo.py:680 |
| 1815 | O306 | JA FAZ | Porta valida; passivo tem destino próprio. | app/api/views.py:2627 |
| 1816 | O307 | JA FAZ | Rodapé concorda com deduplicação. | app/templates/relatorios/_lote_espelho_progresso.html:71 |
| 1817 | O308 | JA FAZ | Tela apresenta o vínculo gravado. | app/colaboradores/views_fase.py:124 |
| 1818 | O309 aviso | JA FAZ | Aviso permanente presente. | app/templates/core/config/aplicacoes.html:36 |
| 1818 | O309 enquadramento | LISTA AO DP | Enquadramento depende da categoria e território. | app/docs/LEIS.md:1012 |
| 1819 | O310 | JA FAZ | Bloco e Raio-X entregues. | app/docs/BACKLOG.md:1828 |
| 1820 | O311 | FECHAR | Sem novo caso real comprovado. | app/docs/CORTES.md:1094 |
| 1822 | O313 | FECHAR | Medidor integrado ao ESTADO. | bin/gerar_estado.py:218 |
| 1829 | L7-AJUDA | FECHAR | Ajuda existente; dano não demonstrado. | app/docs/BACKLOG.md:1829 |
| 1830 | EMPATES-SEM-VIGENCIA | ESPERA PALAVRA | Falta decidir referência temporal do contador. | app/docs/BACKLOG.md:1830 |
| 1837 | O318-DIA-MISTO | JA FAZ | Projeção distingue cada marco. | app/chamados/services/declaracao_texto.py:468 |
| 1842 | A2 | FECHAR | Chave sem leitor de produção demonstrado. | app/docs/BACKLOG.md:1842 |
| 1843 | CARD-SEM-DIA | FECHAR | Última medida registrou zero casos. | app/docs/BACKLOG.md:1843 |
| 1844 | API-CHAMADOS-V2 | JA FAZ | Vitalidade consultada pela API. | app/api/views.py:1027 |
| 1861 | EXCECAO-IMPORT-TARDIO | FECHAR | Dois pousos resolveram a dependência. | app/docs/BACKLOG.md:1153 |

**Nenhum pedido de construtor abre neste lote.** O erro de empate permanece condicionado à palavra do Ronald e ao censo. `app/docs/BACKLOG.md:1830`, `CLAUDE.md:259-283`.

## 01/01 15:58 · sessao 4b0b64a5eb1f · ENTRADA-LOTE41-0101 · leitura · origem=Code

RESUMO: achado | proximo: O285, corrigir a passagem de --lido | onde: bin/simular_folha.sh:73

O arquivo `x_1_linhas.md` não existe na cópia. Usei o anexo da mensagem e as linhas correspondentes do `app/docs/BACKLOG.md`. O hash do checkout e o estado efetivo de produção são [nao verificado].

**Régua da entrada** — Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou cadastro. Alterações no v2, exportada, escala, vínculo e migration exigem autorização. CLAUDE.md:164,194-196,255-283.

**Sondas comuns, exclusivamente propostas para leitura**

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, use `U=universo_da_competencia(m,a)`, `J(c)=janela_fechamento(m,a,c.empresa)`, `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')`, `F=FechamentoMensal.objects.filter(mes=m,ano=a)`. Conte cada conjunto `S` de pares pessoa-dia por `len({c for c,d in S}),len(S)`. app/ponto/services/fechamento.py:511-574; app/ponto/janelas.py:66; app/ponto/models.py:318-352,410-484.
- `E(c)=espelho_do_colab(c,timezone.localdate(),*J(c),agora=timezone.now(),periodo_exato=True)`. Para o motor novo, carregue cadastro, pares julgados e créditos pela sequência de `diff_calculador.py:69-98`. Separe respostas indeterminadas. app/ponto/services/espelho.py:1293,1425; app/ponto/management/commands/diff_calculador.py:69-98.
- Nenhuma sonda foi executada. Incidência atual em 12/2026 e 01/2027 [nao medido]. Exemplos abaixo identificados como sintéticos demonstram a regra pela leitura.

**Exame das 23 linhas**

- **1690 — O231.** Já faz. Hoje o comando é vigia e usa um único quadro. A divergência de 09/10, `(a)=0` quando fechava 6, perdeu a causa original. Sonda `S={(ch.colaborador_id,d) for ch,_,d in com_lastro_sem_evento(julgar()) if J(ch.colaborador)[0]<=d<=J(ch.colaborador)[1]}`. Teto 0. app/ponto/management/commands/fechar_cobranca_com_lastro.py:40-78; app/ponto/services/lastro.py:512-524.
- **1774 — O269.** Viva, setembro guardado. (1) O número pago ainda tem leitor de `DiaPago`; (2) `retratar_exportada` existe e tem chamadores; (3) quatro diferenças exigidas [nao medido]; (4) Pauta DP já existe. Sonda `q1_vigente_x_gravado()['linhas']`, filtrada por `mes,ano`, contando `diff['matriculas_com_valor_movido']` por empresa. Dia apenas quando consta em `datas_por_chave`; rubrica mensal não permite repartir por dia. O269 exige `!`, cruza O280 no fechamento. app/ponto/services/autorizacao_he_periodo.py:150; app/ponto/services/dia_pago.py:478-527; app/folha/services/vigia_txt.py:187-192,207-267; app/docs/LEIS.md:161.
- **1775 — O270.** Erro ainda possível no v2. Exemplo sintético 02/12, 07h–12h, intervalo indenizável de 15 min, pausa zero: v2 dá 0, regra dá 15 min. O280 fatia 6 já implementa o piso. Medida 13/10: 15 dias/4 pessoas; CCT [nao verificado]. Sonda `intrajornada_dos_julgados`, selecionando partes `240<trabalho<=360`, indenização devida e diferença contra `60*D.horas_intra_indenizada`. Cadastro de 60 min vai ao admin. Teto da fatia existente, troca com `!`. app/ponto/motor_calculo_v2.py:3712-3732; app/ponto/calculador/intrajornada.py:25-96; app/docs/CORTES.md:4823.
- **1780 — O275.** Corte posterior de 20/11 restringe aos ciclos semanais; plantão conserva precedência. O vínculo já tem `trabalha_em_feriado`. Feriado fora do ciclo permanece folga, mesmo com flag ligada. Sonda, por `cadastro_dos_dias`, `S={(cid,d) for (cid,d),c in C.items() if c.ciclo in ('6x1','5x2','semanal') and d in c.feriados and c.vinculo and c.vinculo.feriado_vira_folga(d)}`. Conta cadastro existente, erro atual [nao verificado]. **Espera palavra:** autoriza abrir O275 após conferir a cobertura de FERIADO-POR-POSTO? Registro até aval próprio. Migration/vínculo exigem `!`. app/docs/CORTES.md:981; app/escala/models.py:1155-1184,1538-1695.
- **1791 — O282.1.** Aprovação sobreviver ao recálculo é regra P2, carimbo do ato. Sonda `F.filter(status='aprovado',derivado_em__gt=F_expr('aprovado_em'))`, usando `F_expr=django.db.models.F`; conta pessoas e datas de derivação, sem provar erro monetário. Teto 0. app/ponto/services/fechamento.py:1406-1430.
- **1791 — O282.2.** Já faz pela restauração C13. Exemplo sintético: batida de 12/12 às 08h retratada volta à apuração pela decisão humana. Sonda `pendentes(agora=timezone.now())`, competência `[m,a]`, ramo histórico, verbo `restaurar`; contar `colab_id,dia`. Teto 0. app/ponto/services/par_relampago_na_lista.py:369-405,510-539.
- **1791 — O282.3.** Ainda existem dois postos para o mesmo alerta. Origem usa posto da batida, revisão usa posto atual. Sonda `AlertaGeofence.objects.filter(obsoleto_em__isnull=True,batida__isnull=False)` e separar `a.batida.posto_para_calculo!=a.colaborador.posto`; confirmar pelo juiz `classificar_posicao` e dia do turno. Dano atual [nao medido]. **Espera palavra:** autoriza a revisão automática dos alertas e do tipo pelo juiz existente? Corte 30/12 deixa essa peça registrada; cruza GPS. app/ponto/services/geofence.py:95,258; app/ponto/models.py:232-274; app/docs/CORTES.md:4156.
- **1794 — O285.** Erro confirmado pela leitura: `foto` injeta `--recalcular`; `par` chama duas fotos. O command já responde `--lido` sem gravar. Em outubro, medir destruía a fotografia gravada da sombra. Sonda de pessoas/dias em produção inaplicável: instrumento exclusivamente de ensaio. Sem arquivo comum com as obras informadas. Teto proposto 1 volta. bin/simular_folha.sh:66-98; app/folha/management/commands/simular_folha.py:95-131.
- **1796 — O287.** (1) Catálogo × lei; (2) casos independentes; (3) censo de leitores. Todos absorvidos pela O280 no corte de 29/12. Há teste de cobertura da matriz e bateria de fronteira. Zero item aberto ainda [nao verificado]. Sonda de código por regra/caso/chamador, sem atribuição pessoa-dia. Teto do mapa: duas leituras e uma conferência. Troca somente com `!`. app/docs/CORTES.md:3800; app/ponto/tests/test_o280_bateria_da_lei.py:1138-1145.
- **1801 — O292.** Já faz. RED de 16/10 acusava 16 divergências para 4 reais; hoje parcelas têm identidade própria. Sonda `cartao_x_txt_divergentes --mes M --ano A --ids`, conta colaboradores; divergência de rubrica mensal sem dia [nao verificado]. Teto 0. app/folha/porta_export.py:721,787-789; app/relatorios/management/commands/cartao_x_txt_divergentes.py:20-24,68-76.
- **1802 — O293.** Persiste omissão das parcelas no snapshot, porém 17/12 comprovou soma certa e somente 100 carimbos antigos. Fecha sem obra. Sonda `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa').exclude(detalhe__has_keys=['falhas_proprias','falhas_da_competencia'])`; unidade empresa/data de carimbo, sem pessoa-dia. app/folha/porta_export.py:793-830,948; app/inteligencia/models.py:81-104; app/docs/BACKLOG.md:1802.
- **1803 — O294.** Setembro: 16/10 às 13h04, duas matrículas trocaram 0270→0243; 17/12 às 04h47, TXT vigente 1 linha contra 13 calculadas, sem aquela troca. Quem moveu [nao verificado]. Sonda Q1 de O269. Lista ao DP pela L-113, alteração da 09 somente com `!`. Teto 0. app/docs/BACKLOG.md:1803; app/docs/LEIS.md:160-161.
- **1809 — O300.** Parcialmente curada no v2 e absorvida na alimentação do motor novo. Outubro: 48/144 consultas, 24 dos marcos, 10→248 no reler; alimentado, zero em 28 dias. Sonda mínima `CaptureQueriesContext` sobre o carregamento real por competência, registrar pessoas/dias processados e consultas; impacto monetário histórico zero. FATIA O280, sem cache ou volta independente. app/ponto/motor_calculo_v2.py:1087-1098,2243; app/ponto/calculador/cadastro.py:27-84.
- **1813 — O304.** Alimentação antiga ainda emite cópias; fatia 5 nova já deduplica. Outubro: um par col382, encoberto pelo invertido; zero caso manifesto. Sonda `Counter((p.entrada,p.saida,E(c)['resultado'].dia_da_jornada[id(p)]) for p in periodos_do_resultado(E(c)['resultado']) if p.saida is not None)`; selecionar repetição e conferir atraso/antecipada. FATIA O280, bateria. app/ponto/calculador/alimentacao.py:258-346; app/ponto/calculador/pontualidade.py:86-99.
- **1824 — O315.** Já faz, arquivada. Em outubro, 34 casos, incluindo 7 P, 17 C e 1 N. P diz Em aberto, N fica sem número, C conserva realizado e encaminha cadastro. Sonda `S={(c.pk,d['data']) for c in U for d in E(c)['dias'] if d['veredito_dia'] in (EM_ABERTO,SEM_TURNO_PAREADO)}`, separar cadastro pelo resultado real. Teto 0. app/ponto/services/dia_decidido.py:218-244; app/docs/LEIS.md:130-131; app/relatorios/tests/test_palavra_do_dia.py:369-402.
- **1825 — O316.1/2.** I14 já faz: parâmetro restrito à escala partida. I17: teto fixo 20 superado pelo cadastro, vazio 5/10; exemplo do teste, quatro pontas de 10 min perdoavam 40 min. Motor novo já usa soma das magnitudes e limite diário. Sonda `pontualidade_dos_julgados` por dia, comparar `atraso,antecipada` com `60*(horas_atraso,horas_saida_antecipada)` de D, estratificar pela tolerância cadastrada. app/core/regua_cct.py:98-119; app/ponto/calculador/pontualidade.py:148-152; app/docs/CORTES.md:4640.
- **1825 — O316.3/4/5.** I16b: corte de 17/12 transforma previsto+4h em aviso. Exemplo sintético 08h→01h, previsto 12h: geometria antiga fica aberta, nova admite os 1.020 min brutos, sujeitos à janela HE. Sonda `R[cid].pendencias` com `previsto mais 4h excedido`, conferir aberto antigo. B13/B14: par até 60s já recusado; 17/09 col468, 1→926 min. Sonda `pares_relampago(c,fim,(fim-ini).days)`, `0<=(s.timestamp-e.timestamp).total_seconds()<=60`. B21: abono integral já não duplica trabalho; `D.filter(horas_trabalhadas__gt=0,minutos_abonados__gt=0)` são candidatos, conferir apenas previsto descoberto. app/docs/CORTES.md:1042,784; app/ponto/calculador/dia_e_pares.py:37-45; app/ponto/turnos.py:124-138,1487-1515; app/ponto/motor_calculo_v2.py:3073.
- **1826 — O140.** Absorvida. Composição agora agrega faltas e abonos de todas as fatias. Teste: duas faltas/15,33h e três abonos/23,33h. Sonda conjunta com 1848 abaixo. Teto 0. app/ponto/services/fechamento.py:120-128,430-445; app/ponto/tests/test_composicao_de_fatias_e_total.py:71-99.
- **1827 — CARIMBO-POR-ORIGEM.** Ainda erra na reabertura. Exemplo sintético 12/12 às 10h: carimbo anterior de 11/12 às 09h permanece. Medida 18/10: 23 modelos, 105 sítios, 98 cegos à AST. Sonda `LogAuditoria.objects.filter(modelo='FechamentoMensal',acao='reabrir_fech_colab',objeto_id=f.pk)` para cada `f` em F; contar pessoa/data do ato onde `f.atualizado_em<l.criado_em`. Limite inferior, pois toque posterior apaga evidência. Cruza O280 no fechamento e potencialmente livro dos toques e vários modelos; censo fechado falta. **Espera palavra:** libera o desenho do carimbo na origem após ESPELHO-VERDADE? app/ponto/services/fechamento.py:1690-1701; app/ponto/models.py:484; app/core/models.py:349-375; app/docs/CORTES.md:3701; app/docs/PROMPTS.md:2410.
- **1838 — RÉGUA DO PERÍODO.** Encerrada 23/12 sem novo pouso. Em 19/10, 41/609 divergiam no ciclo, TXT zero; 17/12, comp12 zero. Espelho apura por fatia, vigia ainda consulta vínculo do fim. Sonda por `CelulaDia` na janela J usando `vinculo_do_dia_carregado(c.pk,d)` versus vínculo no fim, confirmar A1/A6 por `assinaturas_do_colab(c,*J(c))`. Lista ao DP/admin. Teto 0. app/ponto/services/espelho.py:1257; app/ponto/services/esmeril_espelho.py:181-225; app/ponto/management/commands/vigiar_motor_autoridade.py:47-57; app/docs/BACKLOG.md:1838.
- **1839 — TELA MENOR.** Já faz. Em 19/10, 9 pessoas/269,57h; maior caso 33,30h contra 122,84h. Sonda `S={(c.pk,d['data']) for c in U for d in E(c)['dias'] if (p:=D.filter(colaborador=c,data=d['data']).first()) and d.get('pago_h') is not None and round(d['pago_h'],2)!=round(pago_do_dia(p),2)}`; confirmar causa pelo fechamento lido. Teto 0. app/ponto/services/fechamento.py:1264-1270; app/ponto/services/espelho.py:1402-1408; app/ponto/services/dia_pago.py:964.
- **1846 — O320.** Já faz: 19/10, 36 dias discordantes tinham zero marcos faltantes. Pauta DP por dono, zero chamado ao colaborador nesse caminho. Sonda `Command().apurar(m,a,None,timezone.localdate(),agora=timezone.now())` de `pautas_discordantes`; contar `colaborador_id,data` com dono CADASTRO/BATIDA. Teto 0. app/ponto/management/commands/pautas_discordantes.py:54-120; app/ponto/services/pautas_dos_discordantes.py:147-219.
- **1847 — O322.** Duas metades já fazem: exclui afastado nos dois portões e C4 lista ausência sem registro. Medida 19/10, 2 dias/1 pessoa. Exemplo de teste 12/10, 08h–18h, pausa 12h–13h: afastado, zero chamados. Sonda `CelulaDia.objects.filter(veredito='furo')`, janela J, aplicar predicados da C4 `afastado_na_batida` e `cobertura_ausencia_periodo(...,para='cobranca')`. Teto 0. app/ponto/services/cartorio.py:1582-1604,2092-2172; app/escala/services/cadastro_realidade.py:700-755.
- **1848 — FURO APURADO.** Origem curada; dado antigo pode permanecer. Em 19/10, 20.378 False e zero True; 17/12, comp10 zero divergência, 09 com 14 dias/3 pessoas. Sonda `furos={}; recalcular_fechamento_mes(m,a,somente_leitura=True,coletar_furos=furos)`; comparar conjunto `{(cid,d) for cid,ds in furos.items() for d in ds}` com `D.filter(furo_apurado=True).values_list('colaborador_id','data')`, separar NULL. Instrumento existente só corrige NULL. Setembro espera `!`; cruza O280/ESMERIL-V2 no fechamento. app/ponto/services/dia_pago.py:709-739; app/ponto/services/fechamento.py:801-818; app/docs/BACKLOG.md:1951,1967.
- **1852 — BO ESTRELA.** Fechada sem prova atual. Caso original 29/08: escala 21h30–05h42, saída *06h32 com 9h03 somadas, outra pessoa sem estrela. (a,d) Sonda `CelulaDia` em J, `sobras_da_ata(e.ata or {})` com realizado positivo, confirmar pelos pares; (b) comparar os carimbos do retrato e célula; (c) régua pela empresa e vigência. Impacto atual [nao medido]. Volta somente com caso real. app/relatorios/cartao_pela_celula.py:277-295; app/relatorios/pdf_espelho.py:592-620; app/docs/CORTES.md:1094.
- **1853 — GRAVADO NÃO CARIMBA RÉGUA.** Falta ainda campo próprio no mensal. Em 19/10 às 12h3x, 17/17 sem lavra nomeável. Sonda `F.annotate(tem=Exists(D.filter(colaborador_id=OuterRef('colaborador_id')))).filter(tem=False)` conta pessoas; `D.filter(versao_motor='').values_list('colaborador_id','data').distinct()` conta linhas sem impressão. Dias do mensal sem lavra [nao verificado]. Pauta DP já contorna. Cruza O280, eventual migration exige `!`. **Espera palavra:** libera carimbar a régua no próprio ato da lavra mensal? app/ponto/models.py:379,403-484; app/folha/porta_export.py:288-319; app/docs/CORTES.md:3701.

**Fecho**

| BACKLOG | Item | Saída | Motivo | Fonte |
|---:|---|---|---|---|
| 1690 | O231 | JA FAZ | Uma medição | app/ponto/management/commands/fechar_cobranca_com_lastro.py:44 |
| 1774 | O269.1 | ESPERA ! | Leitor do pago ainda usa DiaPago | app/ponto/services/autorizacao_he_periodo.py:150 |
| 1774 | O269.2 | ESPERA ! | Retrato permanece | app/ponto/services/dia_pago.py:478 |
| 1774 | O269.3 | ESPERA ! | Quatro números pendentes | app/docs/BACKLOG.md:1774 |
| 1774 | O269.4 | LISTA AO DP | Saída de retificação existente | app/ponto/services/autorizacao_he_periodo.py:144 |
| 1775 | O270 | FATIA DE O280 | Piso curto incorporado à fatia 6 | app/ponto/calculador/intrajornada.py:25 |
| 1780 | O275 | ESPERA PALAVRA | Corte exige aval próprio | app/docs/CORTES.md:981 |
| 1791 | O282.1 | JA FAZ | Aprovação é trilha | app/ponto/services/fechamento.py:1406 |
| 1791 | O282.2 | JA FAZ | Restauração C13 | app/ponto/services/par_relampago_na_lista.py:510 |
| 1791 | O282.3 | ESPERA PALAVRA | Revisão automática reservada | app/docs/CORTES.md:4156 |
| 1794 | O285 | OBRA | Script força escrita durante medição | bin/simular_folha.sh:73 |
| 1796 | O287.1 | FATIA DE O280 | Mapa incorpora catálogo | app/docs/CORTES.md:3800 |
| 1796 | O287.2 | FATIA DE O280 | Bateria pela regra | app/ponto/tests/test_o280_bateria_da_lei.py:1138 |
| 1796 | O287.3 | FATIA DE O280 | Censo integra troca | app/docs/CORTES.md:3800 |
| 1801 | O292 | JA FAZ | Parcelas separadas | app/folha/porta_export.py:787 |
| 1802 | O293 | FECHAR | Sem dano demonstrado | app/docs/BACKLOG.md:1802 |
| 1803 | O294 | LISTA AO DP | Divergência de competência guardada | app/docs/LEIS.md:161 |
| 1809 | O300 | FATIA DE O280 | Alimentação nova em lote | app/ponto/calculador/cadastro.py:27 |
| 1813 | O304 | FATIA DE O280 | Deduplicação já no motor novo | app/ponto/calculador/pontualidade.py:86 |
| 1824 | O315 | JA FAZ | Classes respeitadas | app/ponto/services/dia_decidido.py:218 |
| 1825 | O316.1 | JA FAZ | TP restrito | app/core/regua_cct.py:98 |
| 1825 | O316.2 | FATIA DE O280 | Tolerância diária cadastrada | app/ponto/calculador/pontualidade.py:148 |
| 1825 | O316.3 | FATIA DE O280 | Excesso virou aviso | app/docs/CORTES.md:1042 |
| 1825 | O316.4 | JA FAZ | Par degenerado recusado | app/ponto/turnos.py:124 |
| 1825 | O316.5 | JA FAZ | Abono sem duplicação | app/ponto/motor_calculo_v2.py:3073 |
| 1826 | O140 | JA FAZ | Composição integral | app/ponto/services/fechamento.py:430 |
| 1827 | Carimbo | ESPERA PALAVRA | Desenho registrado, censo falta | app/docs/CORTES.md:3701 |
| 1838 | Régua | LISTA AO DP | Saldo sem impacto no TXT | app/docs/BACKLOG.md:1838 |
| 1839 | Tela menor | JA FAZ | Autoridade comum | app/ponto/services/espelho.py:1402 |
| 1846 | O320 | JA FAZ | Pauta por dono | app/ponto/services/pautas_dos_discordantes.py:147 |
| 1847 | O322.a | JA FAZ | Portões excluem afastado | app/ponto/services/cartorio.py:2092 |
| 1847 | O322.b | JA FAZ | C4 existente | app/escala/services/cadastro_realidade.py:700 |
| 1848 | Furo | ESPERA ! | Saldo conhecido em setembro | app/docs/BACKLOG.md:1848 |
| 1852 | BO a–d | FECHAR | Só reabre com caso real | app/docs/CORTES.md:1094 |
| 1853 | Régua gravada | ESPERA PALAVRA | Carimbo aguarda desenho | app/docs/CORTES.md:3701 |

**Pedido do construtor — O285**

- CASO-DE-ORIGEM — Em 15/10, medir duas árvores sobrescrevia o gravado da sombra. app/docs/BACKLOG.md:1794.
- ARQUIVOS — `bin/simular_folha.sh`, teste host específico. Command existente como referência. app/folha/management/commands/simular_folha.py:95.
- decisoes — Aceitar `--lido` ou `--recalcular` em `foto/par`, mutuamente exclusivos, preservando o padrão atual e `--antes`. bin/simular_folha.sh:66-98.
- RED — Teste com container substituído, `par --lido` encaminha duas vezes `--lido`. Hoje encaminha duas vezes `--recalcular`. bin/simular_folha.sh:73,97-98.
- leitores — `comparar` e chamadores atuais. bin/simular_folha.sh:79-100.
- escritores — Os próprios escritores de JSON e da trava. bin/simular_folha.sh:73-77.
- perguntas de lei (número) — 0. L-105 e L-117. A moratória FOCO teve baixa registrada em 13/12 às 14h45, embora cortes posteriores ainda mencionem exceções. app/docs/RELATO.md:11054; app/docs/CORTES.md:5157.
- PROIBIDO — Segundo encanamento, juiz novo, motor, migration, produção ou deploy. app/docs/BACKLOG.md:1794.
- TETO — Proposta de uma volta, pouso próprio de instrumento. Provar mesmo DIFF_FOLHA entre os pares e carimbo gravado intacto após `--lido`. app/docs/LEIS.md:133; app/docs/BACKLOG.md:1794.

_3026 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
