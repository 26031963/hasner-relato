# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 16:34** · publicado em **01/01/2027 16:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 16:34 · sessao 6365cd2abff9 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/core/tests/test_configuracoes_no_modelo.py:29

Construção concluída na cópia. Conferência estática realizada. Certificação da suíte [nao verificado]. [nao verificado]

### Entrega

| Requisito | Implementação |
|---|---|
| H-1 | Título da casa em `app/templates/core/config/hub.html:5`. |
| H-2 | Quatro quadros `hx-card` com `hx-card-title`, na ordem pedida. `hub.html:11,25,33,65`. |
| H-3 | Quatro SVGs decorativos com `aria-hidden="true"`. `hub.html:11,25,33,65`. |
| H-4 | Os 21 itens possíveis, endereços, condições e comentários conferidos contra o HEAD. `hub.html:13-70`. |
| H-5 | Grade responsiva com mínimo de 280px e CSS restrito à capa. `app/static/css/hasner-ponto.css:442-444`. |
| H-6 | Índice pula de 10 para 12. Capítulo 11 retirado integralmente. `app/templates/core/manual.html:56-57,303-305`. |
| H-7 | Delimitador do teste alterado para `s12`. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160`. |
| H-8 | Matriz de direitos, Manual e 12 combinações de navegador previstas. `app/core/tests/test_configuracoes_no_modelo.py:16-49`. |

O navegador foi parametrizado com o superusuário para alcançar os 21 itens. As demais contas são verificadas pela matriz de respostas Django (`test_configuracoes_no_modelo.py:30-46`).

### Teto

| Arquivo | Linhas de entrada |
|---|---:|
| `hub.html:5` | 14 |
| `hasner-ponto.css:441` | 4 |
| `manual.html:57` | 0 |
| **Produto** | **18/40** |
| `test_configuracoes_no_modelo.py:1` | 49 |
| `test_rotulo_do_estado_nos_leitores.py:160` | 1 |
| **Testes** | **50/50** | [nao verificado]

Maior linha adicionada: 236 colunas. AST dos dois arquivos Python conferida.

### Oito defeitos para plantar

Todos os testes abaixo pertencem a `test_configuracoes_no_modelo.py`. [nao verificado]

| # | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `<h1>Configurações</h1>` → `<h1 style="font-size:16px">Configurações</h1>` (`hub.html:5`) | `test_hub_direitos_e_modelo:18` |
| 2 | Primeiro `class="hx-card"` → `class="card"` (`hub.html:10`) | `test_hub_direitos_e_modelo:19` |
| 3 | `href="#icon-building"` → `href="#icon-calendar"` (`hub.html:11`) | `test_hub_direitos_e_modelo:20` |
| 4 | `class="hx-btn justify-start">Feriados` → `class="hx-btn justify-start" style="font-size:14px">Feriados` (`hub.html:27`) | `test_hub_direitos_e_modelo:24` |
| 5 | `min(280px, 100%)` → `min(400px, 100%)` (`hasner-ponto.css:442`) | `test_hub_direitos_e_modelo:22` |
| 6 | `{% if contas_setores %}` → `{% if request.user.is_authenticated %}` (`hub.html:14`) | `test_hub_direitos_e_modelo:37` |
| 7 | `{% if request.GET.app == '1' %}?app=1{% endif %}` → `?app=1` (`hub.html:14`) | `test_hub_direitos_e_modelo:37` |
| 8 | Reinserir `<h2 id="s11">11. Importação AEJ</h2>` imediatamente antes do capítulo 12 (`manual.html:305`) | `test_manual_sem_11:49` |

### Provas pendentes

- RED anterior à cura, morte dos oito mutantes, suíte e testes leitores [nao verificado]. [nao verificado]
- Navegador nas duas cascas, cliques e fotos de antes/depois [nao verificado].
- Validação final pelo Code e verificador [nao verificado].

Perguntas de lei: **0**.

## 01/01 16:34 · sessao 13531c04a95f · ENTRADA-LOTE46-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; respeitar as esperas e as obras donas | onde: app/docs/CORTES.md:3691–3712

### Critério da entrada

- Menos de 10 pessoas, sem dinheiro errado exportado, leva à saída existente. Dependência de juiz em obra leva à dona. Toda construção exige teto. `CLAUDE.md:255–283`.
- Dezembro e janeiro não foram medidos. O anexo foi fornecido no pedido, mas seu arquivo e a pasta `logs/` não estão na cópia. [nao verificado]
- Nas consultas abaixo, repetir para `(m,a)=(12,2026),(1,2027)`, por empresa `e`, usando `ini,fim=janela_fechamento(m,a,e)`. Para um conjunto `S` de pares colaborador/dia, contar `len({c for c,d in S}),len(S)`. `app/ponto/janelas.py:66–70`. 
- Teto de nova construção de todos os itens abaixo: **zero voltas**. Motor v2, alteração de vínculo, escala, exportada ou migration dependem de autorização. `CLAUDE.md:190–195`; `app/docs/CORTES.md:1208`.

### Leitura dos 18 registros

**1959(a) — Recuperação no DIFF.** Vivo. Recupera o dia pelo juiz, mas o resumo omite quantas recuperações ocorreram. Exemplo sintético: um par recuperado, contador de recuperação ausente; deveria mostrar 1. [nao medido]. Cruza O280 em `app/ponto/management/commands/diff_calculador.py:253–339,625`. Sonda: para o universo da competência, obter `aut=autoridade_do_periodo(c,ini,fim,competencia=(a,m))`, `D=dia_das_batidas(c,ini,fim)`; reproduzir o mapa por `id(p)` das linhas 253–293 e contar os pares com entrada ausente desse mapa e dia único recuperável em `D`. Campos `Batida.pk,timestamp` em `app/ponto/models.py:27–29`. Saldo diagnóstico da O280.

**1959(b) — Autópsia do piso.** Ainda agrupa pelo intervalo entre marcas e atribui tudo ao primeiro dia. Exemplo sintético: 02/12 19h–03/12 07h e 03/12 12h–17h produzem um bloco de 1.020 min; jornadas distintas dariam 720 e 300 min. `app/ponto/management/commands/e6_piso_autopsia.py:77–106`; L-085, `app/docs/LEIS.md:119`. Sonda: `Batida.objects.filter(colaborador=c,retratada_em__isnull=True,timestamp__date__range=(ini,fim))`, incluindo as bordas da janela usadas pela autópsia, comparar os dias das entradas do bloco com `dia_das_batidas`. [nao medido]. Sem dano demonstrado, fechar a entrada.

**1960 — Hora offline.** Fechada em 23/12. O campo aninhado conserva a recepção; exemplo sintético de batida às 07h, recebida às 08h: campo 08h, resposta efetiva 07h, correta. `app/api/views.py:651,770–822`; `app/api/views_core.py:634–652`. Consulta `DisputaSupervisao.objects.filter(contexto__saida_sem_entrada__has_key='hora_tentativa')`, comparar `contexto['ultima_batida']['timestamp']`, `recebida_em` e `hora_tentativa`, agrupando pelo dia do juiz do ID da batida. `app/chamados/models.py:1987–2005`. Retratos anteriores podem ter sido sobrescritos. `app/chamados/services/disputa_emissao.py:593–619`. Cruza livro dos toques e ESMERIL-V2 nas duas views da API. [nao medido]

**1961 — S148 no chão.** Ainda erra perante L-030. Caso de teste de 07/12, 20:59:30 E e 21:00 S, UTC: responde `ignorada_intervalo`, conserva uma marca; a regra determina guardar o toque. `app/ponto/tests/test_bater_colisao_oposto.py:37–51`; `app/ponto/registro_batida.py:219–227`; `app/docs/LEIS.md:78`. A tentativa recusada não vira `Batida`; consulta histórica exata impossível pelo modelo. Sonda mínima: contar respostas `ignorada_intervalo` por pessoa/dia que formariam par, pela função real. [nao medido]. Cruza AEJ/livro e ESMERIL-V2 em `app/api/views.py:694–708`. O corte de 31/12 autoriza dossiê e textos, guarda a construção até nova palavra. **Ronald autoriza tratar os toques opostos no livro e rever S148 após medir o volume?** `app/docs/CORTES.md:4950–4969`.

**1962 — Selo do RELATO.** Absorvido pela VERMELHO-DE-BASE-0612-2210. Continua frágil: procura nomes no RELATO vivo, inclusive em relatos das próprias falhas. Em 06/12 19:22, uma falha em 19.755 testes. `app/docs/RELATO.md:7519,9376–9378`; `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–262`. L-109 manda rotacionar em três dias, `app/docs/LEIS.md:137`. Cura na dona, leitura estável dos dois registros, sem skip. Sonda de instrumento: censo dos testes leitores de RELATO e reprodução com pedido arquivado; pessoas/dias de produção não são unidade desse selo. Selos atuais [nao verificado].

**1963 — 14 sítios C.1.** Pousou em 1bed50241, 87→73; saldo C.1 zero. `app/docs/BACKLOG.md:1963`. As sete decisões permanecem: dia da tentativa, recusa de dia disputado, veto observado, presença apurável, intermitente sem âncora, pendente legado ao humano e ambos os lados pelo turno. `app/docs/CORTES.md:1022`. Em 07/12, 542 noturnas sem erro, `app/docs/RELATO.md:8023`. Caminhos provados por `app/api/tests/test_dia_batida_c1.py:42–100` e `app/ponto/tests/test_dia_batida_c1.py:117–253`. Consulta única dos 14 sítios [nao verificado]; sonda por sítio, comparando a saída com `dia_das_batidas`, sobre `Batida` da competência. Cruza livro/ESMERIL nas views da API e juiz da O280 em `app/ponto/turnos.py:3170`. Não reabrir.

**1964 — Entrada da saída.** Lista ao DP em 13/12, seis justificativas, três pessoas da empresa 2, zero competência entregue. `app/docs/RELATO.md:11961`. A aprovação ainda pode informar saída registrada sem criar marca. O correto seria não afirmar a criação inexistente. Horário real [nao verificado]. Consulta `Justificativa.objects.filter(colaborador__empresa=e,data_turno__range=(ini,fim),status__in=('pendente','aprovada'),saida_informada__isnull=False,batida_entrada__isnull=True,batida_gerada__isnull=True).values_list('colaborador_id','data_turno','status')`. `app/ponto/models.py:141–176`; `app/ponto/services/justificativa.py:385,423–488`. Cruza o livro em `app/ponto/views.py:1828–1855`. Mantém lista ao DP.

**1968 — HE100 dos 32.** Fechada em 26/10. Intermitentes, 47 dias/494,3 h, horas normais corretas; os demais, 124 dias/1.181,6 h, receberam destino na 1969. `app/docs/BACKLOG.md:1968`; `app/ponto/motor_calculo_v2.py:2903–2949`. Consulta `q=DiaPago.objects.filter(ano=a,mes=m,versao='motor',tipo='dia',minutos_previstos=0,horas_trabalhadas__gt=0)`; conferir zero pelo `minutos_previstos_do_dia`, estratificar por `escala_vigente`, tipo intermitente e `eh_dia_trabalho`. `app/ponto/models.py:320–358`; `app/escala/utils.py:2428–2467`. Cruza motor novo em `app/ponto/calculador/regras.py:491–525`.

**1969 — Folga da célula.** Cadastro, encerrada 27/10. Exemplo de teste: 01/10, 06h30–12h, 330 min normais, zero HE pendente, correto sem escala certa. `app/ponto/tests/test_he100_dia_sem_previsto.py:49–63,134–150`. Medidos 88 dias 12x36, 36 dias 6x1 e 415,6 h noturnas. `app/docs/BACKLOG.md:1969`. Consulta `q.filter(detalhe__folga_sem_escala_min__gt=0)` da 1968, confirmando `escala_certa_no_dia` falsa. `app/ponto/models.py:383`; `app/ponto/services/dia_pago.py:265–273`. Cabe em Cadastro x Realidade, `app/escala/urls.py:14–19`. Cruza `app/ponto/calculador/regras.py:503–510`; L-099, `app/docs/LEIS.md:124`.

**1972 — Dia da demissão.** Fechada: em 26/10, 16/16 vínculos fechavam em D e todo D de trabalho tinha DiaPago. O defeito de setembro não se repetiu. `app/docs/BACKLOG.md:1972`. Consulta: selecionar `Colaborador.objects.filter(data_demissao__range=(ini,fim),empresa=e)`; executar `recalcular_fechamento_mes(m,a,empresa_id=e.pk,colaborador_ids=ids,somente_leitura=True,lavrar_dias_pagos=False,coletar_furos=furos,calcular_devido=True)`; contar `(cid,d)` em `furos` com `d==data_demissao` e sem `DiaPago` motor/dia correspondente. `app/colaboradores/models.py:327`; `app/ponto/services/fechamento.py:654–700`; `app/ponto/services/dia_pago.py:299–302`. Separar cadastro e batida. Setembro continua guardado, `app/docs/BACKLOG.md:3424`.

**1973 — Esmeril.** Pousado 01632417. O censo atual vê literais de teto, inclusive os que estavam fora dos seis; existe censo BATIDA e placar de famílias. Em 26/10, 13 literais, 5/7 famílias, zero órfão BATIDA. `app/docs/RELATO-ARQUIVO.md:50008`; `bin/esmeril_turno_censo.py:228–262`, `bin/esmeril_batida_censo.py:268–274`, `bin/esmeril_familias.py:35–58`. Sonda pelos censos AST existentes. Consulta de pessoas/dias não se aplica ao instrumento.

**1977 — Quem acha o bug.** Pousado. Trailer inválido, como `gerente`, é recusado no teste; placar lê o Git e pre-push valida. `bin/tests/test_achado_por.sh:30–50`; `bin/pre-push.sh:17–19`; `bin/placar_code.sh:280–284`. Semente de 26/10, admin 1/4, `app/docs/RELATO-ARQUIVO.md:50004–50008`. Sonda `bin/achado_por.py::contar(commits(...))` por intervalo mensal, `bin/achado_por.py:44–55,78–85`. A unidade é commit, sem correspondência demonstrada com pessoas/dias.

**1978 — ID repetido.** Já curado pela PISTA-PESO, embora a linha antiga diga aberta. Em 19/12, 04:54:27, a volta leu os 24 testes do recorte `1219045427_9ecc7769`; quatro falsos verdes em 30 dias, zero pouso. `app/docs/RELATO.md:6386`. Hoje `pede` avança o segundo sob trava até o ID estar livre em ativos e arquivo. `bin/pista.sh:149–175`; selo `bin/tests/test_pista_admissao.sh:807–832`. Instalação em 24/12, `app/docs/CORTES.md:1767`; fechada 26/12, `app/docs/BACKLOG.md:2966`. Sonda por recibos de jobs, sem modelo de pessoas/dias.

**1980 — Turno de 21h.** Pousado em 26/10. Col879, 17/10 08h–18/10 05h27, 1.287 min brutos, 1.227 pagos antes; o selo espera zero pares fechados por marca errada. `app/ponto/tests/test_h_portao_teto_do_dia.py:6–35`. Frota antiga: 17 turnos acima de 14h. `app/docs/BACKLOG.md:1980`. Lei posterior transforma previsto+4h em aviso; v3 já faz, legado ainda corta. `app/ponto/calculador/dia_e_pares.py:38–54`; `app/ponto/turnos.py:1492–1517`; `app/docs/CORTES.md:3194`. Consulta `carga_dia_e_pares(ids,ini,fim,empresa=e)`, contar `(cid,d)` nas pendências `previsto mais 4h excedido` e comparar os pares legados. Saldo da O280, congelado até palavra própria. `app/docs/CORTES.md:3701,3750`. **Ronald mantém o saldo na bateria O280 até a troca do motor?**

**1981 — Retrato HE anterior.** Pousado a51b5dd4. Hoje o cron inclui a competência atual e a anterior enquanto não entregue. Em 26/10, 12h55–13h03, apareceram 229 dias e 54 pendências antes escondidos. `app/docs/BACKLOG.md:1981`; `app/ponto/management/commands/lavrar_he_pendente.py:32–42`; `app/ponto/services/he_pendente_lavrado.py:330–346`.

**1982 — Foto x vivo.** Fechada em 26/10 21h5x, zero fotos paradas em quatro empresas. O selo compara relógios: 20/10 06h39 contra 26/10 07h00 dá 1; fotos 07h00/07h03 dão 0. `app/ponto/tests/test_foto_x_vivo.py:40–55`; `app/ponto/services/he_pendente_lavrado.py:349–372`. Consulta para 1981 e 1982: `L.ler(e,m,a)` contra `L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,*janela_fechamento(m,a,e)))`; comparar estado e minutos por `(colab,data)` em `colabs[].dias[]`, somente competência não entregue. `app/inteligencia/models.py:81–96`; `app/ponto/services/he_pendente_lavrado.py:98–218`. Divergência atual [nao verificado].

**1983 — Import tardio instável.** Absorvida em 18/12 pela SELOS-DE-HOST-VERMELHOS-NO-MAIN. Duas ocorrências em 26/10, 10:1x e 13:5x, vermelho no laço e verde isolado. `app/docs/BACKLOG.md:1983`; `app/docs/CORTES.md:1094`. O selo ainda verifica a referência no ar, `bin/tests/test_import_tardio_contra_o_ar.sh:23–41`. Sonda: comparar referência e resultado por execução nos dois modos. Instabilidade atual [nao verificado]. Instrumento sem consulta de pessoas/dias.

**1985 — Dono lê a tela.** Pousado. Col980, 08/10 17h44 E, 09/10 06h E/18h S: BATIDA no dia 8, sem órfã no dia 9. `app/ponto/tests/test_dono_le_a_tela.py:7–11,53–63`. Em 26/10 ESTRUTURA 88→39, 49 passaram a BATIDA. `app/docs/BACKLOG.md:1985`. Consulta `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem CSV; estratificar dias divergentes pelo dono BATIDA e `batida_fora_de_turno`. `app/ponto/management/commands/e6_oraculo.py:100–115,216–231,323–346`. Lista ao admin pela L-099. A retirada do oráculo está guardada, `app/docs/BACKLOG.md:2981`.

**1986 — CxR com dia.** Pousado. Teste: 07/10 22h–08/10 06h, previsto 07h–19h; antes acusação sem dia, agora acusa 07/10 e pontualidade zero. CxR 631→770, tela e fechamento zero. `app/ponto/tests/test_l084_acusa_com_dia.py:7–34`; `app/docs/BACKLOG.md:1986`. Consulta `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e)`; para cada pessoa obter `espelho_do_colab(c,hoje,ini,fim,agora=agora)['resultado'].dias_cadastro_x_realidade`, contar pares pela chave `dia` e separar acusações sem dia. `app/ponto/models.py:410–415`; `app/ponto/services/espelho.py:1293–1306`. Cruzamento O280/motor, `app/ponto/motor_calculo_v2.py:2414–2430`. L-084, `app/docs/LEIS.md:118`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1959 | Recuperação DIFF | FATIA DE O280 | Mesmo instrumento da obra dona | `diff_calculador.py:281–302,625` |
| 1959 | Autópsia | FECHAR | Dano em produção não demonstrado | `e6_piso_autopsia.py:77–106` |
| 1960 | Hora offline | FECHAR | Resposta efetiva correta | `app/api/views.py:813–822` |
| 1961 | S148 | ESPERA PALAVRA | Medida pendente e livro fiscal guardado | `app/docs/CORTES.md:4950–4969` |
| 1962 | Selo rotacionado | FATIA DE VERMELHO-DE-BASE | Dona registrada | `app/docs/RELATO.md:9376–9378` |
| 1963 | Sete decisões/14 sítios | JA FAZ | Saldo C.1 zerado | `app/docs/BACKLOG.md:1963` |
| 1964 | Entrada da saída | LISTA AO DP | Três pessoas, nenhuma entregue | `app/docs/RELATO.md:11961` |
| 1968 | Intermitente | JA FAZ | Convocação paga normalmente | `app/docs/BACKLOG.md:1968` |
| 1968 | Demais escalas | LISTA AO DP | Absorvido pela 1969 | `app/docs/BACKLOG.md:1969` |
| 1969 | Folga | LISTA AO DP | Cadastro explica o resultado | `app/docs/LEIS.md:124` |
| 1972 | Demissão | FECHAR | Defeito não reproduzido | `app/docs/BACKLOG.md:1972` |
| 1973 | TURNO | JA FAZ | Censo de literais existente | `bin/esmeril_turno_censo.py:228` |
| 1973 | BATIDA | JA FAZ | Família esmerilhada | `bin/esmeril_batida_censo.py:268` |
| 1973 | Placar | JA FAZ | Contador implementado | `bin/esmeril_familias.py:35` |
| 1977 | Trailer, selo, placar, semente | JA FAZ | Instrumento pousado | `bin/achado_por.py:67–85`; `app/docs/BACKLOG.md:1977` |
| 1978 | ID | JA FAZ | Colisão evitada na origem | `bin/pista.sh:149–161` |
| 1980 | Turno 21h | JA FAZ | Caso original coberto pelo selo | `test_h_portao_teto_do_dia.py:30–35` |
| 1980 | Teto na lei posterior | ESPERA PALAVRA | Saldo guardado para troca do motor | `app/docs/CORTES.md:3750` |
| 1981 | Retrato anterior | JA FAZ | Cron inclui a anterior aberta | `he_pendente_lavrado.py:330–346` |
| 1982 | Foto x vivo | FECHAR | Invariante medida em zero | `app/docs/BACKLOG.md:1982` |
| 1983 | Import tardio | FECHAR | Absorvida pela dona dos selos | `app/docs/BACKLOG.md:1983` |
| 1985 | Dono | JA FAZ | Lê órfã efetivamente apurável | `e6_oraculo.py:100–115` |
| 1986 | CxR | JA FAZ | Acusação contém dia | `motor_calculo_v2.py:2414–2430` |

**Nenhuma OBRA independente abre neste lote.** As fatias seguem suas donas e as esperas seguem os cortes vigentes. `CLAUDE.md:255–283`; `app/docs/CORTES.md:3750,4965–4969`.

## 01/01 16:32 · sessao 3f9f48a98693 · - · - · origem=Ronald (tmux)

- 1959. Dois defeitos nos instrumentos ainda presentes. FATIA DE O280 para o DIFF, autópsia sem medida e sem dano comprovado. `diff_calculador.py:253–339,625`, `e6_piso_autopsia.py:70–106`.
- 1960. FECHAR. Campo aninhado ainda usa recebimento, resposta usa instante da marca. `api/views.py:651,770–778,813–829`. Medir somente contextos preservados, pois são sobrescritos em `chamados/services/disputa_emissao.py:593–619`.
- 1961. ESPERA PALAVRA. O teste de 07/12 demonstra recusa da saída 30 segundos após entrada. `ponto/tests/test_bater_colisao_oposto.py:37–51`. L-030 contrariada, volume [nao medido]. O livro fiscal espera autorização `CORTES.md:4950–4969`.
- 1962. FATIA DE VERMELHO-DE-BASE-0612-2210, dona registrada em `BACKLOG.md:2983`. Defeito de contrato persiste. O teste procura nomes no relato vivo, inclusive referências incidentais às próprias falhas. `ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–262`, `RELATO.md:7634,7793,8164`.
- 1963. JA FAZ. Pouso 1bed50241, 542 noturnas sem erro em 07/12. `RELATO.md:8023`, `CORTES.md:1022`.
- 1964. LISTA AO DP. 13/12, seis justificativas pendentes de três pessoas, nenhuma entregue. `RELATO.md:11961`. A aprovação individual ainda pode informar saída registrada sem criá-la. `ponto/services/justificativa.py:385,423–446,488`.

Consultas e ressalvas específicas das seis linhas encaminhadas à sessão principal.

## 01/01 16:32 · sessao 92cb3e52642e · O280 · leitura · origem=Code

RESUMO: confirma 4 de 4 | faltam 4 na classe | conserto 15 linhas de produto e 35 de teste | recomenda conta sobre os totais | proximo: AVISO com o numero | onde: app/ponto/calculador/pontualidade.py:73

### Os quatro bloqueios

1. **Confirmado.** 6,999999 ÷ 7 = 0,999999857143 segundo adicional noturno. Com seis casas, vira 1 na comparação. A semana devolve excedente positivo onde deveria devolver zero. `noturno.py:77; ajustes_semanais.py:80,87; pontualidade.py:73`.
2. **Confirmado.** Trabalho de 28.798,8 s, atraso e antecipada de 0,6 s cada. A variação absoluta soma 721,2 s, recusando a tolerância. O resíduo fecha antes de as duas parcelas desaparecerem. Resultado: identidade perde 1,2 s, descoberto zero e furo falso. `pontualidade.py:183–200; lavratura_dia.py:89–100`.
3. **Confirmado.** Duas noites de 0,6 s somam 1,2 s. A condição atual apaga ambas separadamente. Deve produzir a causa PR000573 e deixar o ajuste semanal indeterminado. `ajustes_semanais.py:60–62,84–85`.
4. **Confirmado.** No S6 modificado, crédito de 0,5 s e trabalho indeterminado. Abono sai `None` pela igualdade literal. Pela conta, deve sair zero. `test_v3_lavratura_dia.py:96; lavratura_dia.py:65–87`.

Os quatro são possíveis com a porta real. O PWA usa `timezone.now()` e grava o instante no `DateTimeField`, sem truncamento. A frequência efetiva de microssegundos e dos quatro casos é [nao verificado]. `triagem_batida.py:645,721–722; registro_batida.py:231; models.py:28`.

### Outros quatro pontos da classe

5. **Rateio semanal.** Cinco jornadas de 504 min. Na quinta e sexta, grade 12:36–22:00, pausa 16–17. Quinta bate `12:36 16:06 17:06 22:00:01` (HE recusada, janela desativada). Sexta bate `12:36:01 16:06 17:06 22:00:01` (autorizada). Excedente de 9/7 s. O primeiro trecho consome 8/7 s e o laço perde 1/7 s restante. `ajustes_semanais.py:87–97`.
6. **Tolerado e resto.** Grade 08:00:00.600000–17:00, pausa 12–13. Batidas `08:00:01.200000 12:00 13:00 17:00`. Previsto 480 min, tolerado 0,6 s e resto 0,6 s. Ambos desaparecem. O cadastro sem célula admite esses instantes pelo modelo. Ocorrência efetiva [nao verificado]. `lavratura_dia.py:94–96; escala/models.py:106,394–413,1392–1399`.
7. **Conflito de falta.** Grade 08–09, batidas `06:00 08:00:00.600000`, janela ativa, HE recusada, falta integral. O corte da entrada deixa trabalho de 0,6 s. A comparação literal acende conflito. Pela regra, falta de 60 min sem conflito. `pausa_janela.py:113–129; lavratura_dia.py:72–74`.
8. **Extra.** Mesmas batidas, sem falta, HE sem decisão. Trabalho de 0,6 s e pendência de HE. A comparação literal deixa extra indeterminada; a comparação do total do trabalho deve devolver zero, conservando a pendência no detalhe. `lavratura_dia.py:88,108; he_diaria.py:129–152`.

**Conferência restante:** `pontualidade.py:104–112,183,190–205` contém sinais de instantes, limite individual, recortes e rateio aritmético. `lavratura_dia.py:21–22` usa interseções para atribuir destino; previsto, falta e devido são valores cadastrados. `ajustes_semanais.py:23,47,87,99` contém divisor, carga cadastrada e totais já tratados. `cadastro.py:72–90`, `dia_e_pares.py:43–71,109–132` e `escala_certa.py:30–45` operam com cadastro, instantes, identidades e contagens. Nenhum outro ponto confirmado nesses seis arquivos.

### Conserto literal

Três bloqueios têm troca isolada de uma linha cada (1, 3 e 4); o segundo requer composição conjunta, inclusive com o achado 6. Proposta consolidada abaixo, com contagem de linhas que entram a partir desta cópia.

- `pontualidade.py:73` hoje `round(abs(total-limite)*60, 6) < 1`. Nova linha:
  `def sobra(total, limite=0, *, minimo=1): return 0 if round(abs(total-limite)*60, 7) < minimo else total-limite`
- `ajustes_semanais.py:60` hoje `any(sobra(diarios[d].noturno_relogio_min or 0) for d in dias if d in diarios)`. Nova linha:
  `noite_sem_cadastro = any(d in pr000573 for d in dias) and sobra(sum(diarios[d].noturno_relogio_min or 0 for d in dias if d in diarios))`
- `lavratura_dia.py:87` hoje termina em `0 if credito == 0 else None`. Nova linha:
  `abono = (None if conflito else saldo) if integral else min(disponivel, credito) if None not in (disponivel, credito) else (0 if credito is not None and not sobra(credito) else None)`
- `lavratura_dia.py:90` hoje limpa quatro parcelas individualmente. Retirar essa linha e substituir a linha 96, que limpa tolerado e resto, pelas cinco abaixo.

```python
        resto = None if residuo is None else residuo-tolerado
        parcelas = (atraso, antecipada, abono, extra, tolerado, resto)
        limpas = tuple(v and sobra(v) for v in parcelas)
        if not sobra(sum(abs((v or 0)-(l or 0)) for v,l in zip(parcelas,limpas))):
            atraso, antecipada, abono, extra, tolerado, resto = limpas
```

- `lavratura_dia.py:72` trocar `trabalho != 0` por `(trabalho is None or sobra(trabalho))`.
- `lavratura_dia.py:88` trocar `trabalho == 0` por `trabalho is not None and not sobra(trabalho)`.
- `lavratura_dia.py:98` trocar `resto < 0` por `sobra(resto) < 0`.
- `lavratura_dia.py:100` trocar `descoberto != 0` por `descoberto is None or sobra(descoberto)`.
- `lavratura_dia.py:101` trocar a condição `tolerado` por `sobra(tolerado)`.
- `ajustes_semanais.py:88` trocar `falta = max(0,bruto-pago-tolerado)` por `falta = max(0,sobra(bruto-pago-tolerado))`.
- `ajustes_semanais.py:92` trocar `if not sobra(falta):` por `if not sobra(falta,minimo=1e-7):`.

**15 linhas entram.** A limpeza conjunta preserva as parcelas quando a perda acumulada alcança um segundo. As decisões de descoberto e identidade continuam pela conta.

**Precisão:** em 12.480 min, um ULP vale aproximadamente 1,09 × 10⁻¹⁰ s. Sete casas dão resolução de 0,1 microssegundo, distinguindo inclusive o 1/7 de microssegundo real produzido pela hora reduzida. Oito casas também servem. Seis falham no achado 1. Limite para acumulações arbitrárias [nao verificado]. `pontualidade.py:73; noturno.py:77`.

### Cortar na origem

Duas linhas de produto. `dia_e_pares.py:24` acrescentaria `.replace(microsecond=0)` à conversão UTC. `dia_e_pares.py:104` passaria `ultima_batida` igualmente truncada, quando existente, para manter coerência com `turnos.py:1157–1170`.

Cada ponta perderia menos de 1 s. Mantido o pareamento, cada par ganha ou perde menos de 1 s físico, ou 8/7 s legais. Jornada de dois pares, menos de 2 s físicos; semana de cinco jornadas, menos de 10 s físicos. O pareamento também pode mudar junto ao limite de duração. `dia_e_pares.py:56–66; noturno.py:77`.

**A classe permanece mesmo com segundos inteiros.** O achado 5 demonstra isso: a hora de 52m30s produz frações de segundo legal. Recomendo conservar os instantes e limpar os totais, conforme o aval fornecido, item (1). `ajustes_semanais.py:92–97`.

O motor atual trunca segundos para o realizado e para a chave da ata, recuperando depois o instante bruto para dinheiro. `turnos.py:602–603,725–768; motor_calculo_v2.py:654–673,2098`. O espelho apresenta HH:MM (`pdf_espelho.py:589`). A exigência literal da Portaria 671 sobre truncamento é [nao verificado].

### Testes faltantes [nao verificado]

Proposta de **35 linhas**, incluindo o carimbo, distribuídas nas rotinas existentes.

| Caso | Resposta esperada | Linhas |
|---|---|---:|
| Achado 1, sexta deslocada em 6,999999 e 7 s | Excedente 0 e 1 s | 4 |
| Achado 2, duas pontas de 0,6 s | Ambas preservadas, descoberto 0, sem furo | 4 |
| Achado 3, duas noites de 0,6 s | Causa PR000573 integral | 4 |
| Achado 4, S6 com declaração 08–08:01 | Trabalho `None`, abono 0 | 3 |
| Achado 5, quinta e sexta acima | Dois trechos, autorizada 9/7 s | 6 |
| Achado 6, grade fracionária e variante com entrada atrasada 0,6 s, pausa `12:06 13:06:00.600000` | Preservar as duas parcelas de 0,6 s em cada composição | 6 |
| Achados 7 e 8, janela de entrada | Falta 60 sem conflito; extra 0 | 6 |
| Fronteira em 12.480 min, ±0,999999 s e ±1 s | 0, 0, +1, −1 | 1 |
| Carimbo | Causa completa | 1 |

Encaixes em `test_v3_ajustes_semanais.py:39–62` e `test_v3_lavratura_dia.py:129–139`. Devem derrubar os oito defeitos descritos. Execução, RED, mutantes e numstat efetivo [nao verificado].

**Carimbo exato**, `test_v3_ajustes_semanais.py:156`:

```python
                self.assertEqual(sem.causa, None if fechado else f'{dom}: dia não encerrado, {dom}: {conta(r,c[dom],dom)[dom].nao_decide}')
```

O número para o AVISO é 15/35 adicionais propostos. Contagem acumulada contra as refs guardadas e confirmação do hash [nao verificado]. Os anexos foram lidos do texto fornecido. As leituras auxiliares de `he_diaria.py` e `pausa_janela.py` ultrapassaram a janela de 120 linhas. Nenhum arquivo alterado.

## 01/01 16:31 · sessao e3ae187b89d9 · - · - · origem=Ronald (tmux)

- **1980 — JA FAZ, com saldo da lei nova.** Pousado em 26/10. Caso col879, 17/10 08:00–18/10 05:27, 1.287 min brutos, 1.227 pagos antes. Legado hoje separa pelo teto de 780 min. O selo confirma zero pares fechados. `app/ponto/tests/test_h_portao_teto_do_dia.py:6-10,30-35`. Lei posterior deixa previsto+4h como aviso, implementado no v3, mas ainda corta no legado. `app/docs/CORTES.md:1042,3178,3194`; `app/ponto/turnos.py:1492-1517`; `app/ponto/calculador/dia_e_pares.py:38-54`. Tipo errado exclui o caso de julgamento de código. `app/docs/CORTES.md:3700`. Saldo fica na O280/DIA congelada até palavra própria, teto zero. `app/docs/CORTES.md:3701,3750`. Sonda v3: contar `(cid,dia)` únicos retornados por `carga_dia_e_pares` com pendência `previsto mais 4h excedido`, comparar pares com `turnos_do_colab`. `app/ponto/calculador/dia_e_pares.py:73-100`. Produção atual [nao verificado].
- **1981 — JA FAZ.** Pousado, cron lavra atual e anterior não entregue. 26/10 12:55–13:03, +229 dias/+54 pendências. `app/docs/BACKLOG.md:1981`; `app/ponto/management/commands/lavrar_he_pendente.py:32-42`; `app/ponto/services/he_pendente_lavrado.py:330-346`.
- **1982 — FECHAR.** Vigia compara carimbo das fotos, 20/10 06:39 contra 26/10 07:00 dá 1, duas no mesmo ato dão 0. Medido 0/4 às 21:5x de 26/10. `app/ponto/tests/test_foto_x_vivo.py:40-55`; `app/docs/BACKLOG.md:1982`; `app/ponto/services/he_pendente_lavrado.py:349-372`. Sonda de ambos, por empresa/competência não entregue: `L.ler(e,m,a)` contra `L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,*janela_fechamento(m,a,e)))`; agrupar diferenças de estado/minutos por `(colab,data)` nos respectivos `colabs[].dias[]`. Modelos `app/inteligencia/models.py:81-96`, `app/colaboradores/models.py:44,323`. Sem obra, teto zero.
- **1983 — FECHAR.** Absorvida 18/12. Duas ocorrências em 26/10, 10:1x e 13:5x. Selo ainda lê ambiente e força commit anterior para testar que acusa. `app/docs/BACKLOG.md:1983,1209`; `bin/tests/test_import_tardio_contra_o_ar.sh:23-41`; `bin/import_tardio_contra_o_ar.py:46-50`. L-107 `app/docs/LEIS.md:135`. Instrumento, sem pessoas/dias mensuráveis diretamente. Frequência atual [nao verificado].
- **1985 — JA FAZ.** Caso col980, 08/10 17:44 E e 09/10 06:00 E/18:00 S: dia 8 BATIDA com órfã real, dia 9 sem órfã. Retratada não prova BATIDA. ESTRUTURA 88→39, 49 para BATIDA em 26/10. `app/ponto/tests/test_dono_le_a_tela.py:7-11,53-63`; `app/ponto/management/commands/e6_oraculo.py:100-115,216-231`; `app/docs/BACKLOG.md:1985`. Consulta `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027` sem CSV, estratificar divergências pares com `_ins.dono(d)=='BATIDA'` e `batida_fora_de_turno(c,d,_ins.turnos())`. `app/ponto/management/commands/e6_oraculo.py:323-346,443-458`; `app/ponto/models.py:410-415`. Oráculo guardado para retirada. `app/docs/BACKLOG.md:2981`.
- **1986 — JA FAZ.** 07/10 22:00–08/10 06:00, previsto 07:00–19:00, pontualidade (0,0), acusação antes sem dia e agora 07/10. CxR com dia 631→770, tela e fechamento zero. `app/ponto/tests/test_l084_acusa_com_dia.py:7-9,25-34`; `app/ponto/motor_calculo_v2.py:2414-2430`; `app/docs/BACKLOG.md:1986`; lei `app/docs/LEIS.md:118`. Sonda por `FechamentoMensal(mes,ano,colaborador__empresa)` lê `espelho_do_colab(c,hoje,ini,fim,agora=agora)['resultado'].dias_cadastro_x_realidade`; contar pares únicos colaborador/dia na janela e acusações sem dia à parte. `app/ponto/models.py:410-415`; `app/ponto/services/espelho.py:1293-1306`; `app/ponto/management/commands/e6_oraculo.py:176-185`. Teto zero, alteração de motor exigiria !; saldo motor abrangido pela O280. `app/docs/CORTES.md:3750`.

Não houve execução de suíte, consulta de produção ou gravação. Impacto em dezembro/janeiro permanece [nao medido]. [nao verificado]

## 01/01 16:31 · sessao d6b3d3fe2854 · - · - · origem=Ronald (tmux)

- **1968 — JA FAZ / LISTA AO DP.** Intermitente segue período normal e folga sem escala certa entra nas trabalhadas. Medidos 47 dias/494,3 h e 124 dias/1.181,6 h em 26/10. `motor_calculo_v2.py:2903–2949`, `calcular/regras.py:491–525`, `BACKLOG.md:1968`.
- **1969 — LISTA AO DP.** O juiz da célula concorda com o motor. Adicional depende da escala certa, com exceção do feriado. `escala/models.py:1339–1368`, `escala/services/escala_certa.py:19–51`, `ponto/calculador/regras.py:390–397`, `escala/urls.py:14`.
- **1972 — FECHAR.** Outubro teve 16/16 vínculos fechados em D e nenhum dia de trabalho sem DiaPago. A lavra garante linha aos furos afirmáveis. `BACKLOG.md:1972`, `ponto/services/dia_pago.py:299–302`, `escala/services/leitor_celula.py:39–75`.
- **1973 — JA FAZ.** Censo de literais, família batida e contador por família pousados. `bin/esmeril_turno_censo.py:228–262`, `bin/esmeril_batida_censo.py:49`, `bin/esmeril_familias.py:35–58`.
- **1977 — JA FAZ.** Trailer validado, contador lido do Git e selo no pre-push. `bin/achado_por.py:59–85`, `bin/pre-push.sh:17–19`, `bin/placar_code.sh:280–284`.
- **1978 — JA FAZ.** PISTA-PESO absorveu a colisão. O pedido avança o segundo sob trava enquanto o ID existir, inclusive no arquivo histórico. Instalada nas duas pistas em 24/12 e fechada em 26/12. `bin/pista.sh:149–175`, `bin/tests/test_pista_admissao.sh:807–832`, `CORTES.md:1767`, `BACKLOG.md:2966`.

Consultas propostas, campos conferidos e detalhes dos casos foram enviados ao agente principal. Dados atuais de produção [nao verificado]. Nenhuma obra independente abre entre os seis itens.

## 01/01 16:24 · sessao 75d4b5e7189b · ENTRADA-LOTE45-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/CORTES.md:3750

O anexo foi lido pelo texto fornecido. Não existe `x_1_linhas.md` na cópia, nem metadata Git para conferir o HASH [nao verificado].
**Régua:** menos de 10 pessoas e nenhum dinheiro exportado errado → lista ou aviso. Motor v2, apply financeiro, escala, vínculo e migration exigem aval próprio. CLAUDE.md:123,164,255-283; app/docs/LEIS.md:67,124.

**Sondas propostas, somente leitura.** Executar separadamente para `(m,a)=(12,2026),(1,2027)`. Para cada colaborador `c`, `(i,f)=janela_fechamento(m,a,c.empresa)`. `N(S)=(len({cid for cid,d in S}),len(set(S)))`, pessoas e dias-pessoa distintos. Considerar fatos existentes até 01/01. app/ponto/janelas.py:22-70.
Convenções ORM: `P=DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor')`; `K=CelulaDia.objects.filter(colaborador=c,data__range=(i,f))`; `T=TurnoMaterializado.objects.filter(colaborador=c,data_turno__range=(i,f))`. Modelos conferidos em app/ponto/models.py:320-354,1254-1262; app/escala/models.py:1978-1983. Resultados dessas consultas [nao medido].

### Conferência das 17 linhas

- **1930 — Abono.** Pousado 27/10. Col841, 10/10, desconto indevido de 7,32 h → zero; horário [nao verificado]. 11 dias, oito pessoas, 45,37 h; prova posterior sem diferenças. Motor zera pontualidade no abono integral. Sonda `N({(p.colaborador_id,p.data) for p in P.filter(horas_saida_antecipada__gt=0) if p.data in dias_com_ausencia_inteira_do_periodo(p.colaborador,p.data,p.data)})`, somar minutos descontados. O280 compartilha a regra; fatia 8 ainda guarda caso equivalente. Teto novo zero. app/docs/BACKLOG.md:1930,1785; app/ponto/motor_calculo_v2.py:1259-1279; app/ponto/turnos.py:2946-2963.
- **1932 — Oráculo (i)/(ii).** Corrigidos: teste da folga única passa de recusa a 5,5 h; dia bloqueado passa de recusa a zero declarado. Horário real [nao verificado]. Os 79 restantes de 27/10 são universo. Sonda `N(P.filter(~Exists(DiaPago.objects.filter(ano=a,mes=m,colaborador_id=OuterRef('colaborador_id'),versao='oraculo'))).values_list('colaborador_id','data'))`; também contar mensais sem linha oráculo pelo mesmo antijoin em `FechamentoMensal`. Causa da ausência [nao verificado]. O280 compartilha `calculador/alimentacao.py` e `services/fechamento.py`. app/ponto/tests/test_he100_dia_sem_previsto.py:270-285; app/ponto/services/dia_pago.py:331-340; app/docs/BACKLOG.md:1932.
- **1932 — Saldo.** APOSENTA-ORACULO congelada em 29/12, até nova palavra. Teto zero. **Ronald, autoriza retomar a liquidação da recusa restante do oráculo?** app/docs/BACKLOG.md:2981; app/docs/CORTES.md:3750.
- **1935 — Relâmpago.** Arquivado SEM PROVA em 18/12. Declaração 20 s, teto efetivo 30 s no arquivo gerado em 12/12. Duração bruta atual [nao medido]. Sonda por vínculo ativo, `pares_relampago(c,f,(f-i).days)` e `varrer_pares_embutidos(c,f,(f-i).days,agora=agora)`, medir tempo e contar somente pares aceitos por `par_completo` e `classificar_par_novo(...,aplicar=False,agora=agora)`. Teto zero. app/docs/BACKLOG.md:1935; app/config/crons.py:142,155-169; app/config/crons_duracao.json:21,127; app/ponto/management/commands/detectar_par_relampago.py:221-275.
- **1937 — Memos.** O defeito de tratamento permanece: exceção → `r=None`, desaparecem A1/A6. Ocorrências reais de memo ausente em 17/12: 0/555. Dia/hora de falha [nao verificado]. Sonda, para cada `c` com `K` existente, `ec=vinculo_do_dia_carregado(c.pk,f)` e `memos_ausentes(get_motor_cct(c,i,tipo_escala=ec.tipo_escala))`; contar pessoas e dias de `K` expostos. Fecha entrada. Cruza O280 em `calculador/nucleo.py`. app/docs/BACKLOG.md:1937; app/ponto/services/esmeril_espelho.py:185-225; app/ponto/calculador/nucleo.py:414-466.
- **1938 — E1/E2.** Batida aciona reconciliador; regeneração aciona reavaliação e rejunção no `on_commit`. E2 pousou 28/10, ambos viraram VIGIA em novembro. Medida 24 h dos cinco fechadores [nao verificado]. Sondas `N({(ch.colaborador_id,d) for ch,d in feriado_reavaliar.espurios(feriado_reavaliar.universo()) if i<=d<=f})` e `N({(ch.colaborador_id,cel.data) for c in Colaborador.objects.all() for ch,cel in _candidatos(c) if i<=cel.data<=f})` da rejunção; recortar chamados sem evento pendente para o vigia. Teto zero. app/docs/BACKLOG.md:1938; app/ponto/signals.py:245-255; app/ponto/portas/celula.py:616-659; app/chamados/services/feriado_reavaliar.py:15-40; app/chamados/rejuncao.py:50-95; app/config/crons.py:2229-2249.
- **1939 — Revisão por posto.** Ainda conserva acusação após correção de coordenada: só compara posto. Em 17/12 às 05:02, 2/80 já estavam na régua. Horários individuais [nao verificado]. Sonda atual `{cid for cid in colabs_em_revisao() if not vinculo_diverge(Colaborador.objects.get(pk=cid))}`; dias de fotografia `N({(int(cid),s.data_ref) for s in MetricaSnapshot.objects.filter(chave='vinculo_divergente',escopo='frota',data_ref__range=(i,f)) for cid in s.detalhe.get('por_colab',{})})`. A régua histórica exata não é recuperável pela fotografia atual. Fecha pela lavra semanal, teto zero. app/docs/BACKLOG.md:1939; app/ponto/services/vinculo_na_lista.py:140-155; app/ponto/services/geofence.py:36-67; app/inteligencia/models.py:81-96; app/config/crons.py:672.
- **1940 — Turno vizinho.** MORTA, 18/12. Col868, escala 19–07, chamado #29292 de 06/10, 173 trocas em sete dias. Hoje o marco S07 é ancorado no dia seguinte pela cadeia do turno. Sonda `ChamadoColaborador.objects.filter(modulo_origem='batida_ausente',status_local__in=VIVOS)`; confrontar `contexto_json['marcos_faltantes']` com `_marcos_do_furo_parcial(c,ch.celula,d,EscalaColaborador)['marcos']`, `d=dia_do_fato(ch,estruturado=True)`. Contar divergências por dia, confirmar turno vizinho pelo juiz. Teto zero. app/docs/BACKLOG.md:1940; app/ponto/services/cartorio.py:2287-2351; app/chamados/models.py:50-85; app/chamados/juizes.py:92-143.
- **1941 — Par completo.** FEITA, 18/12. Teste 20/07: E08:00 e S17:00 pertencem a dois turnos distintos (08:00–08:01 e 16:59–17:00); antigo verdadeiro, correto falso. Sonda, para `ts=turnos_do_colab(c,i,f)`, `enc=dias_encerrados(c,i,f,agora,turnos=ts)`: contar pares de `pares_relampago` antes aceitos por pertinência ao mesmo dia e hoje recusados por `preparar_par_completo_da_janela(ts,enc)(e,s)`. Teto zero. app/ponto/turnos.py:2297-2327; app/ponto/tests/test_revisar_par_relampago.py:850-862; app/docs/BACKLOG.md:1941.
- **1942 — O122.** Etapa 2 pousada 18/12, cinco pessoas e cinco tipos mudaram em 17/12. Etapas 3/4 autorizadas às 15:12 de 30/12, ambas no ar em 31/12 às 10:15/10:18: 426 escalas, 204 em uso, 577 pessoas. Falta clique final. Sonda por dia `N({(p['colab'].pk,d) for ps in _pessoas_por_tipo(admin,_filtro_tipos({}),d)[0].values() for p in ps})`, acumulando os dias da competência. Cruza aparência em `app/templates/escala/tipos_lista.html` e `app/escala/views.py`. Uma volta por etapa já autorizada, sem migration. app/docs/BACKLOG.md:1942,3040; app/docs/CORTES.md:4181-4208; app/escala/views.py:243-284,441-548.
- **1943 — Sete achados.** Continuam definidos, busca estática não encontrou chamador produtivo: `vigia_ausencia._empresa_do_dp`, `ausencia.contadores_do_dp`, `exige_data_final`; `datas_abonadas`, `lavrar_verde_para_teste`, `marco_da_competencia`, `retratos_desatualizados`. Dívida L-111 no marco de cada família. Dano/pessoas/dias [nao verificado], nenhuma consulta de negócio aplicável a função sem uso. Teto novo zero; O280 cruza `fechamento.py`. app/ponto/services/vigia_ausencia.py:284; app/ponto/services/ausencia.py:1379; app/ponto/catalogo/ausencias.py:208; app/folha/export.py:262; app/folha/porta_export.py:883; app/ponto/services/fechamento.py:1951; app/folha/retrato_folha.py:1747; app/docs/LEIS.md:139; app/docs/CORTES.md:748,3750.
- **1943 — HAIKU/base.** Três ferramentas de uso humano ficam. Base do censo ainda declara 6, pedido era 5; impacto em pessoa/dia [nao medido]. Nenhuma obra independente. app/folha/haiku_export.py:88,144; app/folha/fora_da_folha.py:327; bin/esmeril_celula_censo_de_hoje.txt:5; app/docs/BACKLOG.md:1943.
- **1944 — C2 sem prazo.** União com chamados vivos continua; fechamento por evento GPS válido. Em 17/12, seis chamados/seis pessoas; horário/dia individual [nao verificado]. Sonda `ChamadoColaborador.objects.filter(subcategoria='vinculo_divergente',status_local__in=VIVOS).exclude(colaborador_id__in=colabs_em_revisao())`; contar pessoas distintas e `N` com `dia_do_fato(ch,estruturado=True)`, separar dias nulos. DP confere itinerância/posto pela porta existente. Teto zero. app/docs/BACKLOG.md:1944; app/ponto/services/geofence.py:70-83; app/chamados/reconciliador.py:296-300; app/ponto/management/commands/reconciliar_vinculo.py:31-58.
- **1946 — Col33.** 03/10, célula 120035, FURO_PARCIAL → CONCORDE; #28365 resolvido. Pouso 27/10, 13 pessoas, 18 células, zero dinheiro. Horário e restante da frota [nao verificado]. Sonda exata existente `z=censo(m,a)` de `vigia_pareador_celula`; `N({(cid,d) for cid,d,borda,hh in z['casos']})`, publicar também `cego`. Porta do cartório já existe. Teto zero. app/docs/BACKLOG.md:1946; app/ponto/services/cartorio.py:2423; app/ponto/services/vigia_pareador_celula.py:42-119.
- **1947 — Selfie.** FEITA, 18/12. Teste 14/11, 08:00 e 18:00: retro abre duas perguntas, upload responde apenas o episódio correto. Antes não casava o retro. Sonda `PerguntaDisputa.objects.filter(motivo='foto_ausente',disputa__fechada_em__isnull=True,batida_origem__isnull=False).filter(Q(batida_origem__foto_batida__isnull=False)|(~Q(batida_origem__foto='')&Q(batida_origem__foto__isnull=False)))`; contar perguntas vivas por `(colaborador_id,data_evento)`, legado sem episódio ao admin. Cruza livro/ESMERIL-V2 em `app/api/views.py` e `views_core.py`. Teto zero. app/ponto/management/commands/marcar_foto_ausente_retro.py:91-100; app/api/foto_recebida.py:38-50,102-114; app/ponto/models.py:83,1077-1083; app/chamados/models.py:3037-3077; app/docs/BACKLOG.md:1947.
- **1949 — Falta maior que previsto.** 24/10: 27 dias/18 pessoas. Arquivada SEM PROVA, 18/12; falta declarada e falta apurada têm fontes diferentes. Novo caso estrutural [nao verificado]. Sonda `N({(p.colaborador_id,p.data) for p in P if (k:=CelulaDia.objects.filter(colaborador_id=p.colaborador_id,data=p.data).first()) and 'minutos_previstos' in (k.ata or {}) and 60*p.horas_falta>k.ata['minutos_previstos']})`, somar excedente e conferir `minutos_de_falta_por_dia`. L-099 decide dono; O280 cruza motor/fechamento. Teto zero. app/docs/BACKLOG.md:1949; app/folha/export.py:196-213; app/ponto/services/fechamento.py:1183-1187; app/escala/models.py:2074-2077; app/docs/CORTES.md:1094.

### Autoridade do dia e seus saldos

- **1951 — Parte 1 já pousada.** Entrada anterior ao marco no turno que cruza conta trabalhado, HE continua classificada. Parte 2 guardada: 573 dias, 78 só pausa. Caso col1102, 20/12, 18:57–01:01 e 02:01–06:51, paga 60 min de pausa, certo zero de pausa paga e 655 trabalhados. Sombra de 29/12 às 02:50: 40/46 fecham com cadastro/tipo; quatro pessoas/240 min restantes, duas/120 min na 12. Atribuição individual aos lugares J [nao verificado]. app/docs/BACKLOG.md:1951; app/docs/LEIS.md:117; app/docs/CORTES.md:3691-3707,3746-3756.
- **1951 (a)/(b).** Os 14 lugares do motor e três do fechamento permanecem no teste. Destino O280 na troca, com v2 intocado até ela. Sonda comum: `A=autoridade_do_periodo(c,i,f)`; `M=dia_das_batidas(c,i,f)`; comparar `A.resultado.dia_da_jornada[id(p)]` de cada período normal/FT com `M[b.pk]` da entrada de timestamp único em `A.batidas`; contar dias/pessoas divergentes e minutos por classe. Ambiguidades separadas. app/ponto/tests/test_contract_no_batida_date.py:298-309,334-339; app/ponto/services/espelho.py:997-1018,1251-1288; app/docs/CORTES.md:3750,3926-3939.
- **1951 (c).** Seis lugares, cinco funções: propositor ainda escolhe civil (`app/ponto/propositor.py:341-369`); oráculo tem ramo civil (`app/ponto/calculador/nucleo.py:220`); sobra da grade civil (`app/escala/utils.py:1995-2012`); primeira entrada e duas ocorrências da cobrança na virada tratadas abaixo. Sonda universo `N({(c.pk,M[b.pk]) for b in Batida.objects.filter(colaborador=c,pk__in=M,retratada_em__isnull=True) if timezone.localdate(b.timestamp)!=M[b.pk] and i<=M[b.pk]<=f})`. Cruzamento O280/Pirâmide/AEJ pelo juiz do dia; app/core/juizes.py:2771-2800; app/docs/CORTES.md:4965.
- **1951 (c), sondas específicas.** Propositor: comparar `dia_posicional_completo(c,d)` com existência de turno fechado em `T` para cada `d` de `K`. Oráculo: comparar `minutos_do_oraculo(ts)` e `minutos_do_oraculo(ts,pares=insumos_do_calculador(c,A.resultado,i,f,celulas=A.celulas)['pares'])`, contar datas de minutos diferentes. Grade: em `montar_grade_prevista_periodo_por_turno`, confrontar órfãs com `M` por instante único. São divergências candidatas, sem prova individual de dano. app/ponto/propositor.py:341-369; app/ponto/calculador/nucleo.py:42-140,220; app/ponto/calculador/alimentacao.py:350-365; app/escala/utils.py:1995-2012.
- **1952 (1)/(6).** Falha de vínculo ainda codificada: teste 20/11, 22–02 e 21/11, 06–11, espera 540 min no dia 20; L-132 manda 240 e 300 em dias diferentes. Sonda `A.resultado.periodos+periodos_ft`: selecionar pares posteriores à troca cujo `vinculo_do_dia_carregado(c.pk,localdate(p.entrada))` difere do vínculo do dia publicado; contar dias/pessoas, minutos desses períodos. Universo a classificar, impacto real [nao medido]. Cruza O280, `motor_calculo_v2.py:981-997`; ! próprio. app/ponto/tests/test_ramo2_heranca_vao.py:438-466; app/docs/LEIS.md:155; app/docs/CORTES.md:1368-1374.
- **1952 (2).** Espelho do esmeril ainda monta motor sem última batida; folha fornece `_ultima_batida`. Sonda comparar A1/A6 de `assinaturas_do_colab(c,i,f)` com os mesmos limiares sobre `A.resultado.periodos`, dia por `M`; contar diferença simétrica de dias. Divergência monetária [nao verificado]. Cruza O280 por motor/fechamento. app/ponto/services/esmeril_espelho.py:191-225; app/ponto/services/fechamento.py:345-348,870-872.
- **1952 (3).** Saída dupla inferior a três minutos pode servir de fato posterior. 22/12: zero em 654 pessoas. Sonda `batidas_apuraveis(c,...)` ordenadas por timestamp, pares consecutivos S/S com `0<(s2.timestamp-s1.timestamp).total_seconds()<180`, contar pelo dia de `M[s1.pk]` os candidatos. O fechamento pela última marca permanece em app/ponto/turnos.py:1155-1175; app/docs/BACKLOG.md:1952.
- **1952 (4).** Intra indenizada na transição aberto→fechado, sem caso no DIFF. Sonda `N(P.filter(horas_intra_indenizada__gt=0).values_list('colaborador_id','data'))` intersectada aos turnos fechados de `T`; transição histórica não é distinguível no `EventoCelula`, que recebe vários fatos. Defeito [nao verificado]. app/ponto/models.py:342,1254-1262; app/escala/models.py:2145-2167; app/ponto/nucleo.py:90-99.
- **1952 (5).** `compara.py` ausente na cópia [nao verificado]. DIFF atual compara rubricas e limiar 0,02 h; inconsistência mensal existe. Sonda `FechamentoMensal.objects.filter(ano=a,mes=m,inconsistencias__gt=0)`; contar pessoas, dias de cada inconsistência [nao verificado], pois o campo é mensal. app/ponto/management/commands/diff_calculador.py:604-618; app/ponto/models.py:474.
- **1953 (1).** Primeira entrada confirmada ainda pode levar dia civil à guarda. Sonda `PerguntaDisputa.objects.filter(tipo_resposta='data_hora',validada_em__isnull=False)`: `ts=instante_da_resposta_data_hora(p,[])`, comparar `_dia_do_plantio(p,ts)` e `dia_do_turno_da_batida(p.colaborador,tentativa=(ts,'E'))`; medir diferença das respostas de `competencia_fechada` com ambos. Número/dia real [nao medido]. app/chamados/services/materializacao.py:636-655,1864-1884; app/ponto/janelas.py:87-112; app/chamados/models.py:3037-3077.
- **1953 (2).** Docstring de adesão vencida; cartório já lê o juiz e publica o piso pela primeira PK apurável. Sonda comparar `ids_com_adesao()` com pessoas cujo `dia_das_batidas(c,None,None)` é não vazio; contar divergências e primeiro dia conhecido na competência. Dano atual [nao verificado]. app/ponto/services/adesao.py:1-49; app/ponto/services/cartorio.py:1436-1440.
- **1953 (3).** Regularização externa ainda chama sem `fato_de_chao=False`; o padrão pode dispensar F6. `acoes_chamado` e lote de justificativa já passam pela guarda. Sonda `Batida.objects.filter(origem__in=('reg_externa','excecao_autorizada','manual'),retratada_em__isnull=True)`; comparar resposta atual de `competencia_fechada` pelo juiz de cada PK. Guarda vigente no ato original [nao verificado]. Cruza livro em `ponto/views.py`. app/chamados/services/regularizacao_ext.py:61-83; app/chamados/services/acoes_chamado.py:98; app/ponto/views.py:1835; app/ponto/registro_batida.py:207-215.
- **1953 (4).** Cartório ainda carrega histórico inteiro. Sonda só leitura: cronometrar `dia_das_batidas(c,None,None)`, contar PKs e dias distintos na competência, registrar duração por pessoa. Custo atual e ganho do reaproveitamento [nao medido]. app/ponto/services/cartorio.py:1436-1440; app/ponto/turnos.py:3170-3200; app/docs/CORTES.md:1712.
- **1953 (5), 1951(c) cobrança.** A função de órfão ainda usa dias civis das duas bordas; serviço de jornada usa `t.data_turno` e `+1`. Sonda comparar, em turnos fechados que cruzam com duração ≤26 h, pertinência civil e pertinência pelo dia do juiz. Contar divergências por pessoa/dia e conferir chamados vivos. Dano específico [nao medido]. app/chamados/services/disputa_emissao.py:787-821; app/escala/servico_jornada.py:220-261.
- **1953 C/piso.** `recompute_turnos` reaproveita turnos recebidos, caso contrário consulta juiz; a porta de lavra recusa período sem dia. Sonda comparar `T` e `turnos_do_colab(c,i,f)` pelas chaves `(data_turno,entrada_id,saida_id)` e contar períodos de `A.resultado` sem `dia_da_jornada`. Os cinco itens do laudo C [nao verificado]. app/ponto/nucleo.py:40-86; app/ponto/services/dia_pago.py:108-118; app/docs/BACKLOG.md:1953.
- **Corte dos saldos 1951–1953.** DIA-FECHA-PELO-CADASTRO de 29/12 congela sem prazo, até nova palavra; soltou parte 1, conta única, lista DP e AVISO. ESMERIL-V2-DISPARO mantém 19/20, desloca 17 J para O280 e conserva seis esperando. Teto atual dos saldos zero, sem migration. **Ronald, autoriza reabrir os seis J e os saldos do último dia, da guarda e do piso, com medidas próprias antes de construir?** app/docs/CORTES.md:3691-3707,3746-3756.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1930 | P7.1 | JA FAZ | Abono integral zera desconto. | app/ponto/motor_calculo_v2.py:1259 |
| 1932 | i | JA FAZ | Folga única lavrada. | app/ponto/tests/test_he100_dia_sem_previsto.py:270 |
| 1932 | ii | JA FAZ | Dia bloqueado lavrado com zero. | app/ponto/tests/test_he100_dia_sem_previsto.py:279 |
| 1932 | restante | ESPERA PALAVRA | Oráculo congelado, recusa restante sem medida. | app/docs/CORTES.md:3750 |
| 1935 | duração | FECHAR | Teto atualizado, sem caso real novo. | app/config/crons.py:169 |
| 1937 | memos | FECHAR | Zero falta de memo em 555 pessoas. | app/docs/BACKLOG.md:1937 |
| 1938 | E1 | JA FAZ | Batida aciona reconciliador. | app/ponto/signals.py:253 |
| 1938 | E2 | JA FAZ | Regeneração aciona reavaliação e rejunção. | app/ponto/portas/celula.py:653 |
| 1939 | C2 | FECHAR | Duas pessoas, lavra semanal resolve. | app/docs/BACKLOG.md:1939 |
| 1940 | emissor | FECHAR | Arquivada MORTA. | app/docs/BACKLOG.md:1940 |
| 1941 | rota A | JA FAZ | Exige mesmo turno encerrado. | app/ponto/turnos.py:2298 |
| 1942 | etapa 2 | JA FAZ | Filtro pela autoridade do vínculo. | app/escala/views.py:243 |
| 1942 | etapas 3/4 | JA FAZ | Dois passos pousados, clique final pendente. | app/docs/BACKLOG.md:3040 |
| 1943 | ausência, três sítios | FECHAR | Baixa L-111 no marco da família. | app/docs/LEIS.md:139 |
| 1943 | folha, quatro sítios | FECHAR | Dívida L-111, sem dano demonstrado. | app/docs/BACKLOG.md:1943 |
| 1943 | HAIKU/base | FECHAR | Uso humano declarado, base sem impacto provado. | app/docs/BACKLOG.md:1943 |
| 1944 | C2 | LISTA AO DP | Seis pessoas, conferir itinerância e posto. | app/docs/BACKLOG.md:1944

[truncado em 20000 de 22027 caracteres]

## 01/01 16:23 · sessao 97aa70e446a0 · AEJ-GERADOR · leitura · origem=Code

RESUMO: mesma classe sim | B1 fecha nao | B2 bloqueio | recomenda opção 1 | proximo: guardar com AVISO | onde: CLAUDE.md:169-171

### 1. Mesma classe

- **B1 — Sim.** Antes, “a confirmação ainda pode virar duas linhas”. Agora, “a confirmação ainda pode fazer um toque sumir”. Ambos erram a identificação do mesmo toque. `x_2_leitura_anterior.md:5`, `x_1_leitura_agora.md:5`.
- **B2 — Sim.** Antes, “a hora da batida mudou”. Agora, “a resposta e a batida ainda podem mudar”. Permanece a interferência do livro nas decisões temporais. `x_2_leitura_anterior.md:9`, `x_1_leitura_agora.md:10`.

### 2. Conserto ensaiado

- **10:00, 10:04, 10:06 — fecha.** Reutiliza a batida às 10:04 e abre outra linha às 10:06. O teste acrescentado cobre também 10:05 e 10:08. Execução [nao verificado]. `x_4_conserto_ensaiado.patch:63-75`. [nao verificado]
- **As duas frestas de milésimos — fecham.** A decisão de escrever passa a usar a própria consulta da repetida, inclusive no limite dos cinco minutos. `x_4_conserto_ensaiado.patch:24-34`, `app/ponto/turnos.py:3150-3156`.
- **Duas abas.** Compartilham uma única pendência e nenhum identificador de confirmação. Podem consumir a pendência uma da outra. Reprodução concorrente [nao verificado]. `app/ponto/views.py:345-348`, `app/templates/ponto/triagem/turno_confirmar.html:8-17`.
- **Oposto colado.** A pendência é consumida, a função devolve `ignorada_intervalo` e escapa antes de guardar o identificador. O próximo reenvio pode ganhar segunda linha. `app/ponto/services/triagem_batida.py:515-516,736-743`, `x_4_conserto_ensaiado.patch:41-42`.
- **Retratação pelo admin.** A batida confirmada desaparece da consulta apurável e o reenvio ganha linha. Existe porta de retratação. Ocorrência real [nao verificado]. `app/ponto/views.py:3550-3559`, `app/ponto/turnos.py:3150-3156`.
- **Reaproveitamento.** `registrar_batida` pode devolver batida futura próxima, retratada ou de outro tipo que a primeira consulta não encontrou. O identificador salvo pode nunca coincidir com a repetida. `app/ponto/registro_batida.py:187-202`.
- **Saída.** Continua ganhando linha própria. Se vier com `confirmar`, consome a pendência da entrada. O teste cobre esse caso, mas seu produtor real [nao verificado]. `app/ponto/views.py:274-276`, `app/ponto/services/triagem_batida.py:515-516`, `app/ponto/tests/test_livro_da_marcacao.py:181-194`.
- **Hora.** O INSERT tardio preserva o `agora` já colhido, mas registra uma chegada posterior à verdadeira e acrescenta demora ao `criado_em`. `app/ponto/services/triagem_batida.py:645,723-724`, `app/ponto/livro_marcacao.py:27-36`, `app/ponto/models.py:84`.
- **Vigia.** Para batida nova, o INSERT ainda precede sua criação. Para batida reaproveitada, a chegada tardia pode ficar depois da criação e impedir o casamento por chegada. `app/ponto/livro_marcacao.py:69-81`.
- **Virada do dia.** A janela de cinco minutos atravessa corretamente a meia-noite. A sessão dura 18 horas, o identificador ensaiado não vence e uma confirmação tardia pode ultrapassar as 14 horas do vigia. `app/config/settings/prod.py:49`, `x_4_conserto_ensaiado.patch:20,32-33`, `app/ponto/livro_marcacao.py:64-75`.

### 3. B2 — prova e consultas

A sonda mediu **mediana de 1,44 ms**, pior caso de 8,76 ms e zero acima de 20 ms em 915 toques. `x_5_tempo.txt:1-3`.

Contagem estática mínima de consultas anteriores aos relógios, excluindo o livro:

| Leitura | API core | API views | Navegador |
|---|---:|---:|---:|
| Dia do afastamento | 0 | 0 | 0 |
| Relógio do turno órfão | 1 | 1 | — |
| Relógio da substituição expirada | 3 | 3 | — |
| Dia das férias | 4–5 | 4–5 | — |
| Primeiro `agora` compensado | ≥5 | ≥5 | 2–3 |
| `agora` do ramo quente | — | — | ≥9 |
| Dia do aviso, após nova batida ao vivo | ≥17 + INSERT da batida | ≥17 + INSERT da batida | Dia já fornecido |

- Nas APIs, contam afastamento, batidas do órfão, escalas, ordens, posto e férias. Pendente, colisão de escalas e assinatura acrescentam consultas. `app/ponto/turnos.py:2991-2998`, `app/ponto/utils_turno_orfao.py:22-58`, `app/chamados/detector_anomalias.py:29-118`, `app/api/views_core.py:83,445,508`, `app/api/views.py:173,467,530`.
- No navegador, somam-se vínculo do dia, batidas, turno aberto e tipo sugerido. `app/ponto/services/triagem_batida.py:56-128,148-210,645`, `app/escala/alimentacao.py:309-315`, `app/ponto/turnos.py:2387-2389,2685-2698`.
- Antes do aviso, as APIs ainda consultam repetida, sequência, substituição, autoridade de tipo e registro. `app/api/views_core.py:542-709,811`, `app/api/views.py:564-727,828`, `app/ponto/registro_batida.py:187-227`.
- A contagem parte da pessoa identificada. Carregamento da pessoa, autenticação, consultas condicionais e total efetivo em produção [nao verificado]. `app/api/views_core.py:395-401`, `app/api/views.py:417-423`, `app/ponto/views.py:265-272`.

**A resposta na borda já dependia da demora anterior ao livro.** Entretanto, produtores reais alcançam esses relógios e o livro acrescenta demora antes deles. A reprodução real da divergência [nao verificado]. Também não foi demonstrada a ausência de produtor. Pela letra do PRINCÍPIO, a dúvida ainda bloqueia. `app/templates/ponto/bater_ponto_v2.html:386-399`, `app/static/pwa.js:153-175`, `CLAUDE.md:169-171`.

### 4. Gravar depois da resposta

Colher a chegada na entrada e escrever em `finally` retiraria o INSERT do caminho das decisões temporais, desde que a leitura do corpo conservasse sua ordem original. Porém, viola o nascimento anterior à recusa. Se o processo morrer, perde-se o toque, inclusive aqueles que jamais produziriam batida. O vigia pode acusar a falta quando houver batida correspondente. Considerando as demais correções de B1, estimo **245 linhas de produto e 385 de teste** [nao verificado]. É pior diante do aval vigente. `x_3_aval.txt:5,8-9`, `app/ponto/livro_marcacao.py:69-96`.

### 5. AVISO ao Ronald

1. **Recomendada.** Guardar a peça e pedir novo aval para concluir B1 mantendo a escrita antecipada e resolver a prova de B2. O ensaio x_4 sozinho chega a aproximadamente **207/332**. Com as correções restantes, orçamento estimado de **240/370** [nao verificado]. `x_1_leitura_agora.md:35`, `x_4_conserto_ensaiado.patch:1-92`.
2. Autorizar expressamente a escrita posterior à resposta, aceitando a perda possível por morte do processo. Estimativa **245/385** [nao verificado]. Exige alteração do aval. `x_3_aval.txt:5,15`.

As duas voltas acabaram. Cabe guardar com AVISO. `x_3_aval.txt:15`.

**6. Perguntas de lei: zero.** O aval e o PRINCÍPIO respondem. `CLAUDE.md:169-171,203-207`.

## 01/01 16:22 · sessao 523fba884793 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED da peça 1 | onde: app/templates/chamados/detalhe_local.html:9

**Leitura da cópia.** O aval foi fornecido no anexo textual. O arquivo `x_1_aval.txt` e os metadados Git não estão disponíveis na cópia [nao verificado]. Nenhuma alteração realizada.

## a) Modelo da casa

Nesta leitura, `T` significa `app/templates/chamados/detalhe_local.html` e `CSS` significa `app/static/css/hasner-ponto.css`.

| Elemento | Aplicação |
|---|---|
| Título | `<h1>` sem estilo próprio, 18px, peso 600. CSS:298. |
| Linha inferior | `<p>` como na ficha do colaborador, app/templates/colaboradores/detalhe.html:10-15, CSS:301. |
| Moldura | `.hx-card`, CSS:433-440. |
| Título de quadro | `<h2 class="hx-card-title">`, app/templates/colaboradores/detalhe.html:36. A medida efetiva vem de `h2`, CSS:299. |
| Situação | `.badge.badge-ok`, `.badge.badge-warn`, `.badge.badge-muted`. Para resolvido, marca azul local usando `--hx-primary-bg` e `--hx-primary-text`. CSS:9,518-530. |
| Urgência | `.badge.badge-danger` e `.badge.badge-warn`. CSS:528-529. |
| Atenção | Faixa `border-left:3px solid` com token de perigo ou atenção. Exemplo em T:344. |
| Botão azul | `.hx-btn.hx-btn-primary`, CSS:352-398. |
| Botão vermelho | Acrescentar `.hx-btn-danger` com escopo exclusivo desta tela. CSS:378-398. |
| Campo e lista | `.hx-campo-filtro` nos inputs e selects compactos. Textarea segue a regra da casa e ocupa a largura disponível. CSS:308-348. |
| Linha do tempo | Preservar traço, pontos e ordem. Extrair somente a geometria repetida para CSS local. T:90-123. |
| Visualização | `.hx-alert.hx-alert-info`, CSS:533-536. |

A ficha já segue o modelo. Postos ainda apresenta título com estilo próprio nesta cópia, app/templates/colaboradores/postos.html:25. Suas marcas de situação são o exemplo em app/templates/colaboradores/partials/_postos_tabela.html:31-32. `.hx-card-title` e `.hx-input` possuem definição em hasner-ui.css:500,1391, arquivo que as duas bases não carregam. CSS:7, app/templates/base.html:17, app/templates/base_app.html:17.

**Ícones.** Usar `<svg width="14" height="14" role="img" aria-label="…"><title>…</title><use href="#icon-…"/></svg>`. O sprite está em app/templates/includes/icons.html, incluído por base.html:93 e base_app.html:85. Lei L10, app/docs/LEIS-UI.md:121-154.

- 👁 `icon-lock` (118), 👤 `icon-user` (24), 🚨 `icon-emergency` (14), ⚡ `icon-bolt` (20).
- 🏢 `icon-building` (77), 🤖 `icon-robot` (106), 📋 `icon-clipboard` (35), 📅 `icon-calendar` (65).
- ✅ `icon-check-circle` (9), ❌ `icon-x-circle` (95), ⚠️ `icon-warning` (3), 🔥 `icon-warning` (3).
- 🔧 `icon-settings` (90), ↻ `icon-refresh` (176), 📎 `icon-file` (171), ✏️ `icon-edit` (166), 💬 `icon-message` (47). Referências ao mesmo sprite. Preservar conteúdo gravado das atualizações, T:116.

## b) Quadros, na ordem atual

Gestor é staff ou membro de `dp_rh`, `gestor`, `admin_ti`. `pode_agir` depende do departamento dono, com exceção para gestor geral e legado sem departamento. app/chamados/views.py:44-73, app/chamados/utils.py:40-80.

| Quadro e condição literal | Quem vê e o que NÃO pode sumir |
|---|---|
| Cabeçalho, sempre. T:11-72 | Todos. Voltar, mensagens, título, número, área, categoria, origem, situação com `title`, urgência, datas, autor da resposta. Nome sob `is_gestor`. Troca sob `chamado.celula_id`. Link do titular sob `chamado.aguarda_resposta_do_titular`. Reordenar título e metadados. |
| `chamado.descricao`. T:75-80 | Todos. Descrição inteira e quebras de linha. |
| Atualizações, sempre, com ramo `followups`. T:83-131 | Todos. Contagem, linha do tempo, autoria dos três tipos, usuário, data, conteúdo, PDF e mensagem vazia. |
| `chamado.categoria == "escala_aceite" and not is_gestor and chamado.status_local == "aberto"`. T:134-156 | Titular comum. Descrição, instrução, confirmar e recusar. |
| `chamado.categoria == "agenda_aceite" and not is_gestor and chamado.status_local == "aberto"`. T:157-199 | Titular comum. Datas, blocos de horário, folgas, descrição e duas decisões. |
| `chamado.modulo_origem == "ausencia_colab"`. T:202-222 | Todos. Subcategoria, presença/ausência de comprovante, link e explicação de onde valida. |
| `is_gestor and chamado.modulo_origem == "batida_fora_horario" and chamado.status_local == "aberto"` seguido de `chamado.contexto_json.motivo_anuencia`. T:225-253 | Gestores. Tipo, horário, motivo, aprovação se `pode_agir`, texto de restrição caso contrário. |
| `is_gestor and chamado.subcategoria == "gps_fora_geofence" or chamado.modulo_origem == "gps_fora_geofence" or chamado.modulo_origem == "gps_ausente"`. T:255-274 | Gestores pelo primeiro ramo, todos pelos outros dois. Relatório incluído intacto. Atos sob `pode_agir and chamado.status_local != "resolvido" and chamado.status_local != "fechado"`. Recusar somente se origem `gps_fora_geofence`. |
| `is_gestor and disputa_aberta`. T:277-340 | Gestores. Número, abertura, motivos, perguntas e evidências. Sob `todas_validadas`, regularização conforme `pode_agir`. `elif disputa_aberta.chamado_id == chamado.pk`, aviso de validações pendentes. Reabrir sob `pode_agir and chamado.disputa_obj and perguntas_disputa`. |
| `is_gestor and pode_agir and chamado.colaborador and chamado.status_local != "fechado"`. T:343-372 | Gestor autorizado. Seleção de mês/ano, anexar e explicação do PDF auditável. |
| `chamado.status_local != "fechado" or is_gestor and pode_agir`. T:375-417 | Titular e gestores. Gestor sem ação recebe aviso. Outros recebem formulário, gestor recebe seletor de situação e motivo de reabertura quando resolvido ou fechado. Ramo externo conserva aviso de chamado fechado. |

## c) Atos e contratos

POST sem `action` usa a própria URL `/chamados/local/<id>/`. Todos conservam CSRF e o `contexto_volta` onde existente. app/chamados/urls.py:16, T:142-410.

| Campo e valor | Confirmação, endereço e aparência |
|---|---|
| `acao=aceitar_escala` | `onclick="return (hxConfirmSubmit(this, 'Confirmar a nova escala?'));"` Azul. T:144-146. |
| `acao=recusar_escala` | `hxConfirmSubmit(this, 'Recusar a nova escala? Sua escala volta a como estava antes.')` Vermelho. T:150-152. |
| `acao=aceitar_agenda` | `hxConfirmSubmit(this, 'Aceitar a agenda proposta?\n\nEla passa a valer a partir das datas indicadas.')` Azul. T:181-186. |
| `acao=recusar_agenda` | `hxConfirmSubmit(this, 'Recusar a agenda proposta?\n\nA supervisao sera notificada e podera propor outra.')` Vermelho. T:190-195. |
| Abrir ausência | GET `chamados:ir_para_ausencia`, azul, sem confirmação. Registra ciência e redireciona conforme direito. T:214, app/chamados/views.py:1749-1774. |
| `acao=aprovar_excecao` | Azul, sem confirmação ou `onclick`. T:237-242. O POST exige também `_pode_aprovar`, app/chamados/views.py:479. |
| `resolucao` + `acao=autorizar_geofence` | Azul, sem confirmação. T:263-266. |
| `resolucao` + `acao=autorizar_geofence_advertir` | **Vermelho**, sem confirmação. T:267. |
| `resolucao` + `acao=recusar_geofence` | **Vermelho**, sem confirmação. Motivo obrigatório no servidor, T:268, app/chamados/services/acoes_chamado.py:393-395. |
| `acao=regularizar_disputa`, `resolucao` obrigatório | Azul, sem confirmação. T:298-308. |
| `disputa_anunciada`, `corrigiveis_anunciadas` | POST `chamados:reabrir_disputa_supervisao`. Azul. Se `n`, `onclick="return hxConfirmSubmit(this, this.form.dataset.confirmar, this.form.dataset.confirmarVerbo);"` T:325-335. |
| `mes`, `ano` | POST `relatorios:anexar_espelho_chamado`, azul, sem confirmação. T:348-366, app/relatorios/urls.py:25-26. |
| `conteudo`, `novo_status`, `motivo_reabertura` | POST explícito `chamados:detalhe_local`, azul, sem confirmação. T:385-409. Preservar opções `em_analise`, `resolvido`, `fechado`, `aberto` e manter atual. |

`hxConfirmSubmit` lê o formulário ancestral, argumentos de confirmação e atributos próprios. Nenhum dos cinco `onclick` depende do texto, cor ou classe do botão. app/templates/core/_dialogo.html:237-256. Reabrir usa a confirmação de `_confirmacao_reabrir_disputa.html:1`, inclusive o verbo e a quantidade guardada.

**Recusar:** três botões próprios ficam vermelhos. A recusa da pergunta (`acao=recusar_pergunta`, `pergunta_id`, `recusa_motivo`, botão Rejeitar) pertence ao cartão incluído e conserva sua aparência e POST HTMX. Também conservar `validar_pergunta`, `confirmar_implausivel`, `motivo_implausivel` e a confirmação especial. app/templates/chamados/partials/_pergunta_card.html:81-137.

Trocar permanece com `onclick="abrirDrawer(...)"`, direitos de editar escalas e ausências. app/templates/ponto/partials/_troca_de_plantao_botao.html:3. PDF continua pelo partial, T:117-120.

**Regra proposta:** `#chamado-aberto button[type="submit"].hx-btn-danger` com `background:var(--hx-danger)!important` e `border-color:var(--hx-danger-text)!important`. Repetir o seletor com `:hover` para a cor de hover. O ID na raiz T:9 e a classe exclusiva nos quatro botões vencem CSS:378-398 sem selecionar botão dos três includes.

## d) Botões apagados

- Exceção: texto **Aprovar exceção (restrito a {{ area_label }})**. Colocar formulário inteiro dentro de `pode_agir`. T:235-250.
- Disputa: texto **Regularizar (restrito a {{ area_label }})**. Colocar dentro de `pode_agir` o formulário inteiro, incluindo rótulo, campo `resolucao` obrigatório e ocultos. T:295-314.

Assim a restrição permanece visível sem controle inútil, conforme app/docs/LEIS-UI.md:39-54.

## e) Competência do espelho

Entrar em `montar_contexto_detalhe`, após calcular `pode_agir` uma vez. Apenas quando o quadro do espelho aparece, chamar `janela_atual(timezone.localdate(), chamado.colaborador.empresa_id)[1]`. O fim da janela fornece `.month` e `.year`. app/chamados/services/acoes_chamado.py:564-578, app/ponto/janelas.py:22-75.

O fuso é `America/Sao_Paulo`, app/config/settings/base.py:95. Custo previsto de uma consulta adicional à empresa, pela função `corte_da_empresa`, que aceita PK ou objeto. O colaborador já é lido no contexto atual. app/ponto/janelas.py:48-63, app/chamados/services/acoes_chamado.py:578. Contagem real [nao verificado].

Sem pessoa, o quadro já fica oculto. Sem empresa, manter o quadro e usar corte padrão 21 da própria função. Ambas as FKs são obrigatórias no modelo normal, app/chamados/models.py:52, app/colaboradores/models.py:323. Render de instância excepcional sem vínculo [nao verificado].

Selecionar cada opção com `{% if espelho_mes == 1 %}selected{% endif %}` e assim por diante, substituir `value="2026"` por `{{ espelho_ano }}`. Remover o laço vazio de T:353. Manter `min="2024" max="2030"`. T:352-363. O POST continua lendo os dois números e gerando o mesmo PDF, app/relatorios/views.py:1029-1074.

## f) Disputa

- T:279 → `Disputa #{{ disputa_aberta.pk }}`.
- T:285 → `A disputa nao para o calculo nem o fechamento do mes.`
- T:307 → `Regularizar disputa`.

S117 confirma cálculo e fechamento independentemente da disputa, app/ponto/models.py:497-508. Nenhum assert direto exigindo a frase antiga foi localizado [nao verificado quanto à exaustividade]. A fixture histórica contém os três textos, app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:298,304,326, e deve permanecer histórica.

## g) Colaborador e celular

Titular comum vê os próprios chamados, inclusive antigos, excluídos módulos internos. Pode comentar, responder aceites e abrir Meu Atendimento. Vê ausência e os dois ramos de georreferenciamento cuja condição independe de `is_gestor`. Preservar essa precedência, mesmo que os atos administrativos sejam julgados separadamente no POST. app/chamados/views.py:417-419,525-530,602-611, app/chamados/services/janela_colab.py:49-53, T:134-274,375-417.

A 390px, cabeçalho deve quebrar, formulários lado a lado precisam de `flex-wrap` e `min-width:0`. Textareas com `width:100%;box-sizing:border-box`, seleção mês/ano quebrando naturalmente, textos longos sem extrapolar a moldura. T:29,44,141,178,265,349,389, CSS:557-561.

## h) Testes e contratos existentes [nao verificado]

**Único acoplamento de classe que precisa mudar identificado:** app/api/tests/test_rotulo_da_espera_no_app.py:82-97, `_rotulo_do_detalhe`, usado por R1–R9. A regex exige exatamente `class="hx-badge"`. Ajustar para identificar o marcador de situação com classe adicional, mantendo cardinalidade, texto e paridade API.

**Provas de HTML que devem continuar verdes sem mudar expectativa:**

- app/chamados/tests/test_rotulo_do_estado_um_nome.py:99-101,402-447 — `test_detalhes_mostram_a_pendencia_e_a_porta_so_para_o_titular`, span, título, rótulo e link.
- app/chamados/tests/test_bo_rotulo_encerrado.py:108-143,404-464 — ordem das opções, textos, compilação e mutantes de JS.
- app/chamados/tests/test_slice1b_ui.py:55-70 — `test_GET_detalhe_mostra_box_implausivel` e `test_GET_detalhe_plausivel_sem_box`.
- app/chamados/tests/test_ui_resposta_diz_o_que_e.py:205-282,343-373 — frases, rótulos, cartão atual e confirmação de reabrir. Preservar.
- app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:88-155,282-307 — formulário no corpo, contagem anunciada, perguntas, condição de regularizar. `test_e4d_contrato_rota_b_deploy.py:167-191` prova HTML legado.
- app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:155-159,198-214 — template, recusa e envelopes. `test_e4c_f5_82c3c_cartao_misto.py:735-739` exige ordem das perguntas.
- app/chamados/tests/test_implausivel_exige_motivo.py:419-435 — cartão e motivo obrigatório. `test_pergunta_chegou_e_viu.py:129-143,228-254` — linha de chegada e custo diferencial da consulta.
- app/chamados/tests/test_chamado_interno_colab.py:310-360,405-500,558-581 — título, notas, titularidade e leitura. `test_chamado_interno_fatia2.py:372-402` — igualdade das notas.
- app/colaboradores/tests/test_volta_calendario_chamado.py:85-117,169-181 — origem, competência, Voltar e `app=1`.
- app/chamados/tests/test_geofence_volta_no_fio.py:278-286 — mesmo relatório nos dois lugares. app/core/tests/test_smoke_chromium_fio_geofence.py:206-282 — grafo de includes e raiz `base.html`.
- **Pasta ponto:** app/ponto/tests/test_bo0611_05_templates_geo.py:111,152-204, relatório e GPS nas cascas. app/ponto/tests/test_o10d_troca_na_tela.py:585-602, botão e endereço da troca. Ambos intactos.

**Selos de texto:** `test_ui_fatia0.py:6-8` proíbe ação órfã de âncora. `test_selo_painel_oferece_cobrar.py:211-232` cobra include da confirmação. `test_ui_resposta_diz_o_que_e.py:243-250` proíbe aritmética no template. Manter comentário `ETAPA6_TEMPLATE_DONE`, T:6. Leitor específico desse marcador [nao verificado]. Censo da porta em app/core/juizes.py:1084.

**Gravação e dados, intactos:** app/chamados/tests/test_selo_acoes_orfas.py:51-93, test_guard_s116_detalhe_local.py:57-159, test_validar_materializa_wiring.py:51, test_validar_pergunta_listada.py:145-163, test_validacao_implausivel.py:85-114, test_views.py:333-356, test_paridade_fio_modal_f8.py:115-136, test_agenda_aceite_recusa.py:74-143, test_origem_mensagem_dp.py:126-140,175-193, test_geofence_volta_no_fio.py:306-318. **Pasta folha:** app/folha/tests/test_consumidores_competencia_paga.py:516-548, aceite e célula da competência. PDF, app/relatorios/tests/test_relatorios.py:82-108.

## i) Duas cascas

`saas_ui` serve `/chamados/` por `config.urls`. `saas_core` tem apenas saúde e API em `config.urls_core`. app/config/settings/saas.py:76-77, app/config/urls.py:30, app/config/urls_core.py:4-7.

A tela estende literalmente `base.html`, T:1. A base web possui navbar, a base app possui espaçador e ambas carregam mesmo CSS, sprite, diálogo e gaveta. app/templates/base.html:17,93,113,395-406, base_app.html:17,85-95,145-154. `?app=1` ou POST `app=1` entra em `modo_app`, app/core/utils.py:84-92. O Voltar some quando `request.GET.app` existe, app/templates/core/_voltar.html:6.

## j) RED para o construtor

Novo `test_chamado_no_modelo.py`, duas classes sobre `Cena`, app/chamados/tests/test_resolver.py:35-75.

- `ChamadoNoModeloPaginaTest`: matriz de titular, gestor autorizado, gestor de outra área e gestor geral, incluindo legado sem departamento. Cobrir todos os predicados de **b**, status encerrados, ambos os ramos do relatório, disputa própria/alheia, perguntas validadas/pendentes e ambos os avisos restritos.
- Competência em duas empresas de corte 21, dias 20 e 21 de janeiro de 2027. Repetir com segunda empresa de corte 25, que ainda deve mostrar 01/2027 no dia 21. Testar seleção manual, PDF e hash num chamado sem disputa. app/ponto/janelas.py:36-75, app/relatorios/views.py:1060-1074.
- `ChamadoNoModeloNavegadorTest`: molde exato em app/colaboradores/tests/test_ficha_no_modelo.py:48-67, `FichaNoModeloTest`, com `NavegadorComPortas` e `com_entrada_chromium`. Reusar a substituição de raiz para ensaiar `base.html` e `base_app.html`, preservando a raiz real da tela.
- 1920×950 e 1366×650, supervisão valida pergunta e responde. 390×844 (altura proposta), titular comenta e aceita/recusa escala e agenda em casos separados. Mouse e teclado, foco visível, scroll até o último botão, sem transbordamento.
- Conferir cada quadro e conta da matriz no navegador, cores efetivas, ícones resolvidos e contratos dos formulários. Comparar gravação dos atos pelos mesmos serviços, app/chamados/services/acoes_chamado.py:75-238,241-304,380-479, app/chamados/services/acoes_disputa.py:171-210.

## k) Teto e doze defeitos

Estimativa de linhas que entram, ainda sem diff [nao verificado]. T: 137, CSS: 23, `acoes_chamado.py`: 12, total **172/175**. Teste de página: 58, navegador: 76, ajuste do teste API: 4, total **138/140**. [nao verificado]

Se apertar, cortar CSS redundante, reaproveitar classes e aproveitar as fixtures existentes. Remover duplicação de asserts já protegidos pelos selos. Preservar todos os itens do Pronto. Teto e volta adicional, anexo x_1_aval.txt:22-25.

| Defeitos a plantar | RED que deve cair |
|---|---|
| 1. Metadados acima do h1, 2. quadro fora da ordem, 3. emoji fixo | Navegador, modelo e ordem. |
| 4. Recusar escala azul, 5. Autorizar com advertência azul, 6. vermelho vazando no cartão | Navegador, cores computadas e escopo. |
| 7. Alterar precedência do GPS, 8. deixar textarea obrigatório sem botão, 9. esconder pergunta ou PDF | Página, matriz de visibilidade e estrutura. |
| 10. Mês civil em 21/01, 11. ignorar corte da empresa | Página, competência por empresa. |
| 12. Trocar `acao` do aceite ou perder confirmação | Navegador, POST capturado e fotografia da gravação. |

## l) Somente registro

Irmã GLPI em `/chamados/<ticket_id>/`, `app/chamados/urls.py:13`. Gestor ou titular autorizado abre a página, conforme app/chamados/views.py:275-325. Links em app/templates/chamados/partials/tabela_chamados.html:46, fio_colaborador.html:291 e partials/modal_fio.html:724. Aberturas nos últimos sete dias [nao verificado].

Portas que recusam POST diante de disputa aberta:

- Transferir posto, app/colaboradores/views.py:1656-1657.
- Conta bancária, app/colaboradores/views.py:1915-1916.
- Lançar e cancelar benefício, app/colaboradores/views.py:2081-2082,2189-2190.
- Holerite avulso, app/holerite/views.py:1114-1115.

Todas usam a frase `Colaborador em disputa #<id>. Aguarde regularizacao da supervisao.` app/colaboradores/mixins.py:288-309.

## m) Perguntas de lei

**0.** O aval autoriza a aparência e as duas correções, com limites expressos. Aplicam-se L4, L10, L12 e L13, app/docs/LEIS-UI.md:39,121,203,216. O dossiê deixa decisões técnicas contestáveis para o construtor, conforme CLAUDE.md:197-219. Leitura final Opus se o diff alcançar pasta ponto ou folha, inclusive teste, anexo x_1_aval.txt:21.

## 01/01 16:22 · sessao e61e489d0636 · - · - · origem=Ronald (tmux)

- **1940 — FECHAR.** Arquivada como morta em 18/12, `BACKLOG.md:1940`. A cobrança parcial agora ancora marcos na cadeia do turno e descarta marcos alheios, `app/ponto/services/cartorio.py:2287–2351`. Caso histórico col868 19–07, #29292, 173 trocas em sete dias. Incidência atual [nao medido].
- **1941 — JA FAZ.** Dois PKs no mesmo turno encerrado, `app/ponto/turnos.py:2297–2327`. Detector consulta essa autoridade, `app/ponto/management/commands/detectar_par_relampago.py:240–246`. Teste de 20/07 com duas jornadas distintas, `app/ponto/tests/test_revisar_par_relampago.py:850–862`. Incidência atual [nao medido].
- **1942 — JA FAZ.** Etapa 2 fechada em 18/12, cinco pessoas e cinco tipos mudaram de contagem, `BACKLOG.md:1942`. Etapas 3 e 4 autorizadas pelo novo corte `CORTES.md:4182–4208`, ambas no ar em 31/12, `BACKLOG.md:3040`. Pendência de clique final. Filtro, contagem, gaveta e PDF leem a mesma população, `app/escala/views.py:243–280,441–548`.
- **1943 — FECHAR entrada independente, dívida L-111 no marco familiar.** Sete definições continuam intactas, sem chamadores estáticos de produção localizados. Ausência `app/ponto/services/vigia_ausencia.py:284`, `app/ponto/services/ausencia.py:1379`, `app/ponto/catalogo/ausencias.py:208`. Folha `app/folha/export.py:262`, `app/folha/porta_export.py:883`, `app/ponto/services/fechamento.py:1951`, `app/folha/retrato_folha.py:1747`. Esta última família cruza O280 e ESMERIL-V2 pelo fechamento, `CORTES.md:3750,4266`. Dívida de limpeza pela L-111, `LEIS.md:139`, e `BACKLOG.md:1943`. Ferramentas humanas preservadas, `app/folha/haiku_export.py:88,144`, `app/folha/fora_da_folha.py:327`.
- **1944 — LISTA AO DP.** Seis pessoas e seis chamados vivos em 17/12, `BACKLOG.md:1944`. A união da C8 com os chamados vivos ainda existe, `app/ponto/services/geofence.py:70–83`. A retratação por evento usa a régua GPS, `app/chamados/reconciliador.py:296–300`. O cron continua vigia, `app/ponto/management/commands/reconciliar_vinculo.py:31–58`.
- **1946 — JA FAZ universo A.** Rejulgamento em 27/10, 13 pessoas, 18 células, zero dinheiro, chamado #28365 resolvido, `BACKLOG.md:1946`. O censo de incidência restante existe e somente lê, `app/ponto/services/vigia_pareador_celula.py:42–119`.
- **1947 — JA FAZ.** Retro transmite `ultima_batida.id`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:91–100`. Upload busca pelo episódio gravado, `app/api/foto_recebida.py:38–50,102–114`. Legado sem episódio cabe ao admin. Ambas as portas API são compartilhadas com o livro/ESMERIL, `app/api/views.py:869`, `app/api/views_core.py:842`.
- **1949 — FECHAR.** Arquivada sem prova, `BACKLOG.md:1949`, reabre com caso real pela entrada, `CORTES.md:1094`. Em 24/10, 27 dias de 18 pessoas. Falta prevista e decidida seguem fontes diferentes, `app/ponto/motor_calculo_v2.py:3080–3086`, `app/folha/export.py:99–125,196–213`, `app/ponto/services/fechamento.py:1183–1187`. Compare `DiaPago.horas_falta*60` com `CelulaDia.ata['minutos_previstos']`, modelos `app/ponto/models.py:320–354`, `app/escala/models.py:2074–2077`. Classifique pela L-099. Incidência atual [nao medido].

As sondas detalhadas foram encaminhadas ao agente principal. Nenhuma obra independente abre entre estes oito itens.

## 01/01 16:20 · sessao dec494a1371d · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED da peça 2 | onde: app/templates/core/config/hub.html:5

O aval foi conferido pelo anexo fornecido. O arquivo `x_1_aval.txt` não está materializado na cópia. Testes executados e estado de produção [nao verificado]. [nao verificado]

### a) O modelo da capa

- Título: `<h1>Configurações</h1>`, sem estilo próprio. Letra 18px, peso 600, cor `--hp-text`. `app/static/css/hasner-ponto.css:298`.
- Moldura: `.hx-card`. Título de quadro: `<h2 class="hx-card-title">`, seguindo a ficha do colaborador. `app/static/css/hasner-ponto.css:433-440`, `app/templates/colaboradores/detalhe.html:35-36`.
- Ícones: `icon-building`, `icon-calendar`, `icon-clipboard`, `icon-settings`, respectivamente. SVG com `use`, `title` e `currentColor`. `app/templates/includes/icons.html:35,65,77,90`; `app/docs/LEIS-UI.md:121-135`.
- Itens: manter `hx-btn justify-start`, letra 12,5px, peso 600, família herdada, padding 6px 14px. A altura resulta da mesma regra CSS. `app/static/css/hasner-ponto.css:352-369`.
- Atenção: as duas cascas carregam `hasner-ponto.css`. O seletor `.hx-card-title` está em `hasner-ui.css:500`, enquanto o `h2` recebe a regra efetiva de 15px da casa. `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/css/hasner-ponto.css:299`.
- Saem os estilos manuais do título, padding dos quatro cartões, caixa alta, espaçamento de letras, cores e emojis. Preservar a grade responsiva e a disposição vertical dos itens com CSS restrito à capa. `app/templates/core/config/hub.html:5-12,24-26,32-34,64-66`.

### b) Direitos e itens — inclui o inventário pedido em g)

Entrada `/configuracoes/` exige autenticação e `ver_configuracoes`, equivalente a `rbac_gerir_usuarios`. `app/core/urls.py:51`, `app/core/views_config.py:32-38`, `app/colaboradores/mixins.py:333`.

Os três controles da capa são:

- **Contas e setores:** `tem_acao(user)` sem argumentos, verdadeiro para superusuário ativo. `app/core/views_config.py:37`, `app/colaboradores/mixins.py:348-367`.
- **Auditoria:** `perfil == 'admin_ti' or request.user.is_superuser`. A view e os processadores de contexto não fornecem `perfil`. Na porta atual, somente o superusuário vê o item. `app/templates/core/config/hub.html:17-19`, `app/core/views_config.py:37-38`, `app/config/settings/base.py:78-86`, `app/templates/base.html:196-207`.
- **Rubricas:** `tem_acao(user, 'editar_folha')`, direito nativo `rbac_editar_folha`. `app/core/views_config.py:38`, `app/colaboradores/mixins.py:348-367`.

Colaborador, supervisor, DP/RH, gestor regional e TI sem superusuário seguem a mesma regra por permissão. Sem `gerir_usuarios`, voltam ao dashboard. Com ela, veem 18 itens, ou 19 com `editar_folha`. Superusuário ativo vê 21. A semeadura de DP e TI concede ambos os direitos, a de supervisão não. Permissões reais de produção [nao verificado]. `app/colaboradores/mixins.py:348-367,394-439`; `app/templates/core/config/hub.html:13-70`.

**Inventário na ordem atual.** Nenhum destino consta na lista formal de telas aprovadas (`app/docs/LEIS-UI.md:216-222`). A situação visual abaixo é pela leitura do respectivo template.

**Organização** (`app/templates/core/config/hub.html:13-19`)

1. Usuários & Grupos — `/configuracoes/usuarios-ad/` — parcial, botões com letra manual. `app/core/urls.py:103`, `app/templates/core/config/usuarios_ad.html:7-8`.
2. Contas e setores — `/configuracoes/contas-setores/` — condicional; parcial, título `hx-title`. Manter `?app=1` se recebido. `app/core/urls.py:52`, `app/templates/core/config/contas_setores.html:44`, `app/templates/core/config/hub.html:14`.
3. Passe livre (isenção de jornada) — `/colaboradores/passe-livre/` — fora, título h4. `app/colaboradores/urls.py:20`, `app/templates/colaboradores/passe_livre.html:6,17-27`.
4. Supervisão de campo — `/gestao-de-campo/?aba=supervisores` — parcial, título próprio. `app/core/urls.py:58`, `app/templates/core/painel_campo.html:9-11`.
5. Auditoria do sistema — `/auditoria/` — condicional; título manual. `app/core/urls.py:43`, `app/templates/core/log_auditoria.html:9`.

**Calendário** (`app/templates/core/config/hub.html:27`)

6. Feriados — `/configuracoes/feriados/` — parcial, h1 e tabela da casa, medidas manuais. `app/core/urls.py:73`, `app/templates/core/config/feriados.html:7,27,32`.

**Pessoal & Folha** (`app/templates/core/config/hub.html:35-59`)

7. Sindicatos — `/configuracoes/sindicatos/` — parcial. `app/core/urls.py:78`, `app/templates/core/config/sindicatos.html:7-11`.
8. Aplicação de convenção — `/configuracoes/aplicacoes-convencao/` — parcial. `app/core/urls.py:82`, `app/templates/core/config/aplicacoes.html:7-8,75`.
9. Carga semanal — `/configuracoes/carga-semanal/` — somente se a rota resolver; parcial. `app/core/urls.py:85`, `app/templates/core/config/hub.html:47-50`, `app/templates/core/config/carga_semanal.html:7-12`.
10. Tipos de Escala — `/escala/tipos/` — título próprio. `app/escala/urls.py:12`, `app/templates/escala/tipos_lista.html:10,15`.
11. Tipos de Ausência — `/ponto/tipos-ausencia/` — título manual. `app/ponto/urls.py:87`, `app/templates/ponto/tipos_ausencia.html:23-29`.
12. Motivos de Retratação — `/ponto/motivos-retratacao/` — título manual. `app/ponto/urls.py:93`, `app/templates/ponto/motivos_retratacao.html:11,17,32`.
13. Plano de Folgas — `/escala/plano-folgas/` — título h4 manual. `app/escala/urls.py:8`, `app/templates/escala/plano_folgas.html:7,43,56`.
14. Calendários de Folga — `/escala/folgas/` — título e botão manuais. `app/escala/urls.py:36`, `app/templates/escala/folga_calendarios_lista.html:7-9`.
15. Benefícios — `/colaboradores/beneficios/` — título manual. `app/colaboradores/urls.py:78`, `app/templates/colaboradores/beneficios_lista.html:6-10`.
16. Rubricas — `/folha/rubricas/` — condicional; quadro e botões próprios. `app/folha/urls.py:25`, `app/templates/folha/rubricas_quadro.html:8,31,35,64`.
17. Configurar VA — `/colaboradores/configuracao-va/` — parcial, título manual. `app/colaboradores/urls.py:90`, `app/templates/colaboradores/configuracao_va.html:6,12`.

**Sistema** (`app/templates/core/config/hub.html:67-70`)

18. Parâmetros — `/configuracoes/parametros/` — parcial. `app/core/urls.py:91`, `app/templates/core/config/parametros.html:6,10,26`.
19. Saúde do sistema — `/configuracoes/saude/` — cartões manuais. `app/core/urls.py:92`, `app/templates/core/config/saude.html:6,9-10,25`.
20. QR Code App — `/qrcode-app/` — título com emoji. `app/core/urls.py:113`, `app/templates/core/qrcode_empresa.html:6`.
21. Admin Django — `/admin/` — administração nativa. Modelo visual [nao verificado]. `app/config/urls.py:26`.

### c) Manual

- Apagar exclusivamente `app/templates/core/manual.html:57,306-310`. Preservar o `{% endwith %}` da linha 304.
- Os capítulos 12, 13 e 14 conservam números e âncoras literais. `app/templates/core/manual.html:58-60,311,342,361`.
- O script percorre os links existentes do índice e procura o ID correspondente. A retirada do par não exige mudar JavaScript. Não existe busca própria no Manual. `app/templates/core/manual.html:393-410`.
- Nenhum link externo para `#s11` encontrado na cópia. O único consumidor adicional encontrado é o teste de rótulos. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160`.
- A rota antiga de importação ainda responde HTTP 410. Sua retirada pertence à outra obra. O glossário AEJ permanece. `app/ponto/urls.py:10`, `app/ponto/views.py:61-75`, `app/templates/core/manual.html:365`.

### d) Provas existentes

- `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:155-175` — trocar somente o delimitador final `s11` por `s12` na linha 160. Preservar estados, verbos e espera.
- `app/core/tests/test_carga_semanal.py:354-371` — presença, endereço, classes do botão e ausência quando a rota não existe. Verde sem alteração se as classes forem mantidas.
- `app/core/tests/test_supervisao_campo.py:406-426` — sequência dos links e destino da Supervisão; manter.
- `app/core/tests/test_contas_setores_tela.py:127-151`, `app/core/tests/test_contas_setores_sombra.py:243-260` — direitos e localização da porta; manter.
- Em **ponto**, `app/ponto/tests/test_perfil_apuracao_lapide.py:25-27` proíbe reintroduzir Perfis de Apuração. Em **folha**, `app/folha/tests/test_gestao_atalhos.py:60-70,125-166,192-227` confere Rubricas, menu e destinos de volta. Executar ambos sem editar.
- Contratos globais: lápide multilinha (`app/holerite/tests/test_contract_lapide_nao_vaza.py:47-92`), palavras proibidas inclusive em comentários (`app/pautas/tests/test_contract_vocabulario.py:17-47`), compilação (`app/core/tests/test_todo_template_compila.py:34-60`).
- A guarda de medida varre ambos os templates, mas cobre as classes de pílulas, não os botões destes itens. `app/core/tests/test_pilula_uma_medida.py:16-66`.

### e) REDs para o construtor

- Matriz real: anônimo, inativo, conta comum sem/com `gerir_usuarios`, sem/com `editar_folha`, staff, TI sem superusuário e superusuário. Cobrar a lista ordenada completa e os endereços, pelas regras de `app/core/views_config.py:32-38`.
- Renderização isolada: combinar os três controles visuais, inclusive `perfil=admin_ti`, e conferir presença e ausência de cada item. Carga semanal com e sem resolução da rota. `app/templates/core/config/hub.html:14-19,47-50,58`.
- Navegador: duas cascas × 1920×950, 1366×650 e 390px de largura × mouse/teclado. Conferir quatro quadros, h1, molduras, SVGs, igualdade de letra e altura dos itens, foco visível, ordem de Tab, destinos e rolagem até o último item.
- Molde exato: classe `FichaNoModeloTest`, `app/colaboradores/tests/test_ficha_no_modelo.py:48-67`. A capa e o Manual têm pai literal `base.html`; usar a substituição de pai somente na prova, como faz a ficha na linha 56.
- Para 390px, reutilizar a abordagem móvel de `ListaNoModeloTest`, `app/colaboradores/tests/test_lista_no_modelo.py:73-87`.
- Manual: comprovar os pares índice/âncora 1–10 e 12–14, ausência do capítulo 11, destino dos cliques e marcação ativa do índice. `app/templates/core/manual.html:47-60,393-410`.

### f) Teto e seis defeitos plantados

Previsão de linhas novas ou substituídas, sujeita à conferência do diff [nao verificado].

- `app/templates/core/config/hub.html`: 15; `app/static/css/hasner-ponto.css`: 4; `app/templates/core/manual.html`: 0, seis exclusões. **Produto: 19/40.**
- Novo `app/core/tests/test_configuracoes_no_modelo.py`: 48, sendo 20 de direitos, 8 de Manual e 20 de navegador. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py`: 1. **Teste: 49/50.**

Selos novos propostos e respectivos plantios [nao verificado].

1. Restaurar h1 de 16px → `test_hub_modelo`.
2. Restaurar emoji em um quadro → `test_hub_modelo`.
3. Introduzir altura ou letra diferente em um item → `test_hub_modelo`.
4. Exibir Contas e setores a uma conta comum → `test_hub_direitos`.
5. Retirar `?app=1` do endereço → `test_hub_direitos`.
6. Apagar somente o índice do capítulo 11, deixando seu corpo → `test_manual_sem_11`.

### g) Frases do Manual para a fila

- `manual.html:81` — Django 4.2. A dependência atual é 5.2.14. `app/requirements.txt:13`.
- `manual.html:85-91` — RBAC de cinco níveis. Hoje competências acumulam-se por setor e permissões. `app/colaboradores/mixins.py:128-177,348-367`.
- `manual.html:121,328` — posto sem GPS acusa todas as batidas e desabilitar geofence por posto móvel. O cálculo exige coordenadas e raio inválido recebe o padrão. `app/ponto/services/geofence.py:258-295`.
- `manual.html:131-132` — Perfis de Apuração. As portas foram retiradas. `app/ponto/views.py:3176-3180`.
- `manual.html:142` — selfie obrigatória. A batida PWA sem foto nasce e abre disputa. `app/api/tests/test_api_bater_pwa.py:64`, `app/api/views_core.py:805-815`.
- `manual.html:152` — aba Espelho de Ponto na ficha. Hoje aparece Calendário de Ponto. `app/templates/colaboradores/detalhe.html:172-185`.
- `manual.html:156-159` — aprovação sempre gera batida, tipos antigos e aprovação individual. Há aprovação sem gerar batida, outros tipos e ações em lote. `app/ponto/services/justificativa.py:423-450`, `app/templates/ponto/justificativa_form.html:41-56`, `app/ponto/urls.py:42-43`.
- `manual.html:189-195` — códigos fixos das rubricas. O mapa admite configuração por empresa. `app/folha/export.py:1231-1238`.
- `manual.html:202,268,279` — emergência sempre no topo. O resumo ordena por ação e antiguidade antes da urgência. `app/chamados/services/painel.py:515-518`.
- `manual.html:210` — responder sempre retira da fila. É possível manter o status. `app/templates/chamados/detalhe_local.html:393-398`.
- `manual.html:219,224` — batida retida por horário ou acesso bloqueado. Hoje nasce com sinalização para revisão. `app/ponto/services/triagem_batida.py:122-125,497-506`.
- **Peça 1:** `manual.html:208,219,275-282` ensina emojis e promete marcas visualmente idênticas. O aval troca ícones e marcas do chamado. `app/templates/chamados/detalhe_local.html:47-66,225-248,378`.
- **Peça 1:** `manual.html:220` ensina botão vermelho de regularização. Hoje o CSS resulta em azul; o aval muda o nome para Regularizar disputa. `app/templates/chamados/detalhe_local.html:306-307`, `app/static/css/hasner-ponto.css:379-394`.
- **Peça 2:** `manual.html:57,306-309` ensina a importação descontinuada. `app/ponto/views.py:61-75`. A definição do glossário na linha 365 fica.

### h) Perguntas de lei: 0

A autorização de aparência satisfaz L13. O teto e o rito estão expressos no aval fornecido. `app/docs/LEIS-UI.md:216-227`, `CLAUDE.md:162-179,205-234,255-282`. Se o diff tocar pasta `ponto` ou `folha`, exige também leitura final Opus com APROVA-DIFF.

## 01/01 16:20 · sessao 36c72654b137 · - · - · origem=Ronald (tmux)

| BACKLOG | Saída | Motivo e prova |
|---|---|---|
| 1930 | JA FAZ | Abono integral zera pontualidade. `app/ponto/motor_calculo_v2.py:1259`, `app/ponto/turnos.py:2946`. |
| 1932 i–ii | JA FAZ | Folga autorizada e dia bloqueado têm testes próprios. `app/ponto/tests/test_he100_dia_sem_previsto.py:270`, `:279`. |
| 1932 restante | ESPERA PALAVRA | Universo de 79 pessoas sem defeito quantificado. `app/docs/BACKLOG.md:1932`, `app/docs/CORTES.md:3750`. |
| 1935 | FECHAR | Teto efetivo de 30 segundos substitui declaração de 20. `app/config/crons_duracao.json:21`, `app/config/crons.py:169`. |
| 1937 | FECHAR | Exceção ainda suprimida, porém 0/555 pessoas sem memo em 17/12. `app/docs/BACKLOG.md:1937`, `app/ponto/services/esmeril_espelho.py:195`. |
| 1938 E1/E2 | JA FAZ | Batida e regeneração acionam reconciliação. `app/ponto/signals.py:253`, `app/ponto/portas/celula.py:653`. |
| 1939 | FECHAR | 2/80 em 17/12, lavra semanal, abaixo do piso. `app/docs/BACKLOG.md:1939`, `app/config/crons.py:672`, `CLAUDE.md:265`. |

Consultas, ressalvas sobre as medidas e referências complementares encaminhadas ao agente principal. Nenhuma construção independente abre nestes seis registros.

## 01/01 16:19 · sessao 4944945fd5e3 · - · - · origem=Ronald (tmux)

1951 permanece congelada. Todos os 23 lugares J continuam inscritos no teste e no código. A troca dos 14 do motor e três do fechamento pertence à O280. Os seis restantes esperam nova palavra do Ronald, sem prazo determinado. A dívida conserva o placar 19/20. `app/ponto/tests/test_contract_no_batida_date.py:173`, `app/docs/CORTES.md:3701`, `app/docs/CORTES.md:3750`.

A medida registrada de 29/12 às 02:50 resolveu 40 de 46 dias mediante cadastro ou tipo de marca. Quatro pessoas totalizaram 240 minutos de pausa paga indevidamente, sendo duas pessoas e 120 minutos na competência 12. Col1102, 20/12, 18:57–01:01 e 02:01–06:51, recebe hoje 60 minutos de pausa que efetivamente fez. O correto é zero de pausa paga e 655 minutos trabalhados. A atribuição desse dano a cada lugar J é [nao verificado]. `app/docs/CORTES.md:3747-3749`.

As sondas apenas propostas, as referências específicas de cada local e as dependências foram encaminhadas ao agente principal. Nenhuma consulta de produção ou escrita foi executada.

## 01/01 16:18 · sessao df5dc227cb6e · - · - · origem=Ronald (tmux)

- Manual: apagar `app/templates/core/manual.html:57,306-310`. Preservar `endwith` :304, índices e títulos de 12–14 :58-60,311,342,361. Script de índice genérico :393-410, sem dependência do s11. Nenhum outro link encontrado para `#s11`. Rota permanece em `app/core/urls.py:38`.
- Ajustar delimitador s11 → s12 em `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160`.
- Peça 1 envelhece os exemplos visuais do Manual :208,219,275-282 e instrução do botão vermelho :220. A peça 2 elimina a instrução operacional :306-309, já incompatível com HTTP 410 em `app/ponto/views.py:61-75`. Glossário :365 permanece.
- Demais contradições comprovadas e respectivas referências encaminhadas ao responsável pela consolidação.

## 01/01 16:17 · sessao 799a17860db9 · - · - · origem=Ronald (tmux)

- Ajuste obrigatório em `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160`: delimitar o capítulo 10 por `s12`. Preservar todas as verificações de estados e verbos (:161–175).
- Preservar `hx-btn justify-start`, pois a carga semanal exige o HTML exato e a supervisão usa ambas as classes para localizar seus destinos (`app/core/tests/test_carga_semanal.py:354–371`, `app/core/tests/test_supervisao_campo.py:406–426`).
- Direitos de Contas e setores e Rubricas já têm provas (`app/core/tests/test_contas_setores_tela.py:127–151`, `app/core/tests/test_contas_setores_sombra.py:243–260`, `app/folha/tests/test_gestao_atalhos.py:60–70,149–166`). O Manual também serve de veículo para provar menu e navegação da folha (:125–142,192–227).
- A lápide de PerfilApuracao proíbe seu retorno ao hub (`app/ponto/tests/test_perfil_apuracao_lapide.py:25–27`). As provas em `ponto` e `folha` podem permanecer intactas.
- Contratos globais vigiam comentários multilinha (`app/holerite/tests/test_contract_lapide_nao_vaza.py:47–92`), vocabulário inclusive em comentários (`app/pautas/tests/test_contract_vocabulario.py:17–47`), letra e medidas das pílulas (`app/core/tests/test_pilula_uma_medida.py:16–66`) e compilação (`app/core/tests/test_todo_template_compila.py:34–60`).
- Molde de navegador `app/colaboradores/tests/test_ficha_no_modelo.py:48–67`, classe `FichaNoModeloTest`, com ambas dimensões desktop e ambas cascas, mouse e teclado. Acrescentar largura 390 conforme o mesmo padrão. Larguras móveis já existem em `app/colaboradores/tests/test_lista_no_modelo.py:76–87`.
- Os dois templates estendem `base.html` literalmente. O molde da ficha força `base_app.html` apenas na prova (:55–67). Preservar esse precedente para o Manual, cujo aval exige somente retirar o capítulo; a escolha de casca em produção tem autoridade em `app/core/context_processors.py:200–216`.
- REDs sugeridos: título fora da medida, quadro sem classe/ícone, botão fora da medida, direito invertido, destino alterado ou `app=1` perdido, capítulo removido parcialmente ou renumerado. Provas novas propostas, execução [nao verificado].

## 01/01 16:17 · sessao b241951bc81f · - · - · origem=Ronald (tmux)

A capa exige `ver_configuracoes`, equivalente a `rbac_gerir_usuarios`. Conta ativa comum autorizada vê 18 itens, ou 19 com `editar_folha`. Superusuário ativo vê 21. `is_staff` e o perfil cadastrado não concedem acesso por si. `app/core/views_config.py:33-38`, `app/colaboradores/mixins.py:333,348-367`.

O contexto efetivo não fornece `perfil`. Auditoria, na rota atual, aparece somente para superusuário. O teste de renderização isolada pode cobrir a condição explícita `perfil == 'admin_ti'`. `app/templates/core/config/hub.html:17-19`, `app/config/settings/base.py:78-86`, `app/templates/base.html:196-207,330`.

Carga semanal permanece condicionada à resolução do endereço. Existe teste para presença e ausência da rota. `app/core/tests/test_carga_semanal.py:354-371`.

Inventário completo das 21 portas, referências e situação visual enviado ao pai. Nenhuma está na lista formal de telas aprovadas. `app/docs/LEIS-UI.md:216-222`.

## 01/01 16:16 · sessao 1c7ed5a3cbaf · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie das duas pecas | onde: app/docs/LEIS-UI.md:216

**a) Conferência por peça**

- Peça 1 — Chamado aberto. Segue. A mudança de aparência foi expressamente autorizada e o teto recebeu emenda própria. (x_1_aval.txt:1,18,22, anexo; app/docs/LEIS-UI.md:203).
- Peça 2 — Configurações e Manual. Segue independentemente da primeira. Cumpre o encaminhamento do bloco anterior. (app/docs/CORTES.md:5133; x_1_aval.txt:13-15, anexo).

**b) LEIS-UI**

- H1, moldura e título de quadro seguem o modelo da casa. (app/docs/LEIS-UI.md:224; app/static/css/hasner-ponto.css:298; app/static/css/hasner-ui.css:467,500).
- Faixa colorida e botões vermelhos estão autorizados pelo aval. Confirmada a regra azul com `!important`. (app/static/css/hasner-ponto.css:378; app/docs/LEIS-UI.md:203).
- Ícone SVG obrigatório pela L10 e retirada dos botões desabilitados pela L4. (app/docs/LEIS-UI.md:39,121).

**c) Disputa**

- A frase nova é verdadeira. O `save` perdeu a trava da disputa e o recálculo inclui essas pessoas, chama o motor e grava o fechamento. (app/ponto/models.py:497-509; app/ponto/services/fechamento.py:820,1007,1404).
- Observação 1. Ainda há bloqueio de POST em transferência de posto, conta bancária, lançamento e cancelamento de benefício e holerite avulso. Cabe no SO REGISTRAR. (app/colaboradores/mixins.py:288-309; app/colaboradores/views.py:1656,1915,2081,2189; app/holerite/views.py:1114).
- Observação 2. Um teste antigo ainda exige que a pessoa seja pulada, contrariando o contrato posterior. (app/ponto/tests/test_fechamento_escritor_guardas.py:79; app/ponto/tests/test_fechamento_escopo_competencia.py:73). Execução [nao verificado].

**d) Competência**

- Com corte 21, confirma-se 01/2027 em 20/01 e 02/2027 em 21/01. Passar `empresa_id` custa uma consulta; passar a empresa já carregada custa zero. (app/ponto/janelas.py:23-75).
- Reutilizar `competencia_de_hoje`, que usa `timezone.localdate()` e devolve mês e ano pelo fim da janela. (app/ponto/services/gestao_he.py:466-485).
- Observação 3. O corte efetivo da empresa 2 em produção está [nao verificado]. O cadastro tem default 21. (app/colaboradores/models.py:46).
- Observação 4. A importação AEJ já responde HTTP 410, embora o endereço ainda exista nesta cópia. A retirada do capítulo está correta. (app/ponto/views.py:61-74; app/ponto/urls.py:10).

**e) Vez, teto e rito**

- Vez correta pelo corte literal. Não segura comboio montado. (CLAUDE.md:208-215; app/docs/CORTES.md:5136).
- Teto correto, com uma única volta adicional de 20/30 e guarda com AVISO se insuficiente. Os bloqueios são os do próprio aval. (x_1_aval.txt:22, anexo; app/docs/CORTES.md:5138).
- Rito compatível, incluindo volta intermediária, suite certificada, prova nas duas cascas e leitura Opus quando tocar caminho de mão única. (CLAUDE.md:150-154,163-178; .claude/skills/suite-e-pistas/SKILL.md:47; .claude/skills/front-ui/SKILL.md:15-16).
- Observação 5. A regra geral do B3 também admite liberação por Opus independente em reprovação classificada ACHADO. A sessão pode reservar a liberação ao Ronald. (.claude/skills/paradas-e-avais/SKILL.md:20-31).
- Observação 6. Estado do Livro às 16:07, ficha no ar, c75, P2A e contagem de acessos em produção [nao verificado]. Os anexos foram consultados pelo texto fornecido.

## 01/01 16:15 · sessao fde5d6d71d77 · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: AVISO ao dono com as quatro testemunhas | onde: app/ponto/calculador/pontualidade.py:73

**Bloqueios**

1. **A conta aceita menos de um segundo.** Semana de 2.520 min, cinco jornadas de 504 min. Na sexta, desloque entrada e saída em 6,999999 s, terminando às 22:00:06.999999. Trabalho físico igual, adicional noturno legal de 6,999999/7 = 0,999999857 s. `sobra` devolve esse excedente em vez de zero. `noturno.py:77; ajustes_semanais.py:80,87; pontualidade.py:73`.

2. **Um dia perde 1,2 segundo.** Grade 08:00–17:00, intervalo 12–13. Batidas 08:00:00.600000, 12:06, 13:06, 16:59:59.400000. Tolerância recusada, atraso e antecipada de 0,6 s cada. O resíduo é calculado antes de ambos virarem zero. Resultado: faltam 1,2 s na composição, descoberto zero e furo falso. `pontualidade.py:183–200; lavratura_dia.py:89–100`.

3. **A semana perde a causa PR000573.** Duas jornadas terminando às 22:00:00.600000 somam 1,2 s noturnos. A condição semanal aplica `sobra` separadamente aos dias e apaga a causa. `ajustes_semanais.py:60–62`.

4. **Meio segundo muda a resposta do abono.** Repita o caso S6 sem justificativa integral, entrando às 08:00:00.500000 e saindo às 15:00, com declaração parcial das 08:00 às 08:01. Trabalho indeterminado, cobertura de 0,5 s. A comparação `credito == 0` devolve abono indeterminado onde a conta única reconheceria zero. `test_v3_lavratura_dia.py:96; pontualidade.py:189–190; lavratura_dia.py:65–87`.

A porta PWA aceita instantes com microssegundos e os grava integralmente. `app/ponto/services/triagem_batida.py:645,721–722; app/ponto/registro_batida.py:231`. Reprodução integral no banco [nao verificado].

**Demais conferências**

- A conta isolada passou nos limites 20 e 12.480, nos dois sentidos: 0,999999 s vira zero, 1 s conta e a diferença devolvida conserva a precisão original. `pontualidade.py:73`. [nao verificado]
- A guarda individual de cinco minutos está correta. O teto e o rateio merecem a correção do bloqueio 2: um desconto dividido em duas parcelas inferiores a um segundo pode perder seu total. `pontualidade.py:183,196–200`.
- Saldo, resto, tolerado, excedente e parada do laço absorvem 1e-14 min e meio segundo. `lavratura_dia.py:60,96; ajustes_semanais.py:87,92,99`.
- Cadastro opera com durations cadastradas inteiras, escala certa com contagens e dia e pares com instantes. As demais comparações desses arquivos não exigem a conta única. `cadastro.py:72–90; escala_certa.py:30–45; dia_e_pares.py:82–132`.
- Domingo às 05:30: a saída das 06:00 fica fora, o turno permanece aberto e seu pagamento conhecido fica zero. Um dia completo de hoje ainda contribui para `ja_pago_conhecido`, embora continue marcado como não encerrado. `dia_e_pares.py:82–90,129; ajustes_semanais.py:66–85`.
- A prova diária contém 62 divisões distintas de 600 s, todas dentro do teto individual, e exige a saída da tolerância com 602 s. A semanal contém 24 divisões e confere o excedente de 2 s. Um teste separado confere também o trecho autorizado de 2 s. `test_v3_lavratura_dia.py:129–139; test_v3_ajustes_semanais.py:45–62`. [nao verificado]

**Placar**

Os 13 defeitos constam como pegos no anexo, com testemunhas compatíveis com seus nomes. `x_5_placar.txt:5–17` (anexo).

- x1, x4, x5 e x12: fronteiras e precisão. `test_v3_lavratura_dia.py:129–139; test_v3_ajustes_semanais.py:39–57`.
- x2, x3, x10 e x11: excedente, laço, pendência e noite. `test_v3_ajustes_semanais.py:39–62,127–128`.
- x6, x7, x9, x13 e x14: composição, saldo, valores limpos, HE pendente e almoço. `test_v3_lavratura_dia.py:63–119`.

Código literal dos mutantes, execução e motivo exato de cada falha [nao verificado]. Os quatro bloqueios acima escapam às testemunhas apresentadas.

**Fila**

1. Fatia 7, comparações próprias da composição noturna. `noturno.py:73,107`.
2. Fatia 8, cortes, cotas e pendência próprios. `he_diaria.py:28,45,50,130,132,143,152`.
3. Achado 2 confirmado: uma causa suplementar indevida ou a perda da causa do turno aberto escaparia à conferência. Substituir a linha 156 por `self.assertEqual(sem.causa, None if fechado else f'{dom}: dia não encerrado, {dom}: {conta(r,c[dom],dom)[dom].nao_decide}')`. `test_v3_ajustes_semanais.py:156`.
4. Sumiu a exigência da causa `previsto mais 4h excedido`. `test_v3_lavratura_dia.py:146`.
5. Gabarito do feriado mudou de `extra=None` para 540. A origem da divergência anterior permanece [nao verificado]. `test_v3_lavratura_dia.py:93`.
6. Pendência indeterminada pode passar pelo `or 0` como zero. `lavratura_dia.py:88`.
7. Três linhas longas apontadas pelo construtor. `test_v3_lavratura_dia.py:34,93,146`.

**Teto e Proibido**

Pelo x_2 raspado, produto 5+6+2 = **13/13**, testes 22+14 = **36/36**. O x_1 não apresenta alteração nos arquivos proibidos ou abertura das fatias seguintes. Conferência pelo hash, igualdade do dinheiro e repetição da bateria sobre a main atual [nao verificado]. [nao verificado]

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

_3044 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
