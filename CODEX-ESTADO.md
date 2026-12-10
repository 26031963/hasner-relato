# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 11:25** · publicado em **10/12/2026 11:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 11:25 · sessao 5351bfd4060c · - · - · origem=Ronald (tmux)

O mapa verificou dois usos diretos de 44 h no motor. O `MotorComercial` usa 2.640 minutos no banco semanal, com proporção baseada nos dias de trabalho do vínculo. Seu limite de HE é diário e vem dos marcos. O `MotorTurnoPartido` usa 2.640 minutos quando recebe `semanal_44`. A fábrica usada pelo fechamento resolve `relogio` ou `legais`, e o censo textual só achou quem passa `semanal_44` explicitamente nos testes. `app/ponto/motor_calculo_v2.py:3405-3476,3493,3676-3749`, `app/core/regua_cct.py:39-54,374-379,428-459`, `app/docs/RELATO-ARQUIVO.md:32159`.

Banco, HE semanal e DSR usam seg–dom. O fechamento monta um motor por fatia de vigência, resolve a régua pelo primeiro dia da fatia e soma os DSRs e bancos parciais. Cortar o vínculo no dia 16 pode contar a mesma semana duas vezes para DSR e comparar cada trecho contra 2.640 no ramo de HE semanal. A instância que calcula banco também pode consultar dias fora da sua vigência. `app/ponto/motor_calculo_v2.py:2875-2949,3446-3476,3725-3749,3758-3798`, `app/ponto/services/fechamento.py:120-124,278-284,413-433,935-952`, `app/escala/models.py:1080-1107`.

O previsto mensal do 12x36 soma os minutos previstos na grade, incluindo dias de trabalho e de ausência. O previsto diário vem dos marcos e das pausas do vínculo. A HE é calculada pelo previsto do plantão. Quinze plantões de 12 h com uma hora de pausa somam 165 h líquidas, enquanto dezesseis somam 176 h. A alternância dá média semanal bruta de 42 h em duas semanas, mas 48 h e 36 h por semana seg–dom. A cl. 38-d de Londrina só comprova a duração da hora noturna do 12x36. A cl. 3 citada fixa pisos para a jornada legal. Um divisor salarial próprio [nao verificado]. `app/ponto/services/fechamento.py:1253-1265,1288-1309,1328-1331`, `app/escala/utils.py:2397-2415,2432,2446-2461`, `app/escala/models.py:1282-1306`, `app/ponto/motor_calculo_v2.py:3134-3167`, `app/core/regua_cct.py:127-149`.

O DSR usa faltas nos dias obrigatórios e, nas semanas elegíveis, divide HE sem dobra de feriado pelos dias trabalhados e multiplica pelos dias restantes no recorte. Comercial recalcula o reflexo depois de apurar HE. Partido fecha o DSR no `super()` antes de gravar HE e retorna sem nova passada. O TXT importa HE e adicional e deixa o reflexo para o Domínio. A falta decidida no fechamento vem de `Ausencia.minutos`, preenchido a partir do previsto quando a falta aprovada ainda tem zero. A exportação rateia o total registrado igualmente pelos dias do registro para a lavra e envia contagem e datas na 8792. `app/ponto/motor_calculo_v2.py:2859-2949,3189-3220,3438-3481,3751-3798`, `app/folha/export.py:113-143,215-220,467-474`, `app/ponto/models.py:881-900`, `app/ponto/services/fechamento.py:1123-1138,1242`.

O divisor 220 é texto e padrão de configuração arquivada, com leitura de exibição e recusa do POST. A ocorrência 440 em teste é o resultado de marcos cadastrados com 500 minutos brutos e 60 de pausa. `app/core/views_config.py:458-466,482-507`, `app/core/configuracao_efeito.py:39-51`, `app/templates/core/manual.html:127,131,356`, `app/templates/core/glossario.html:95,107,129`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:61-76,242-244`.

O Natal pertence à competência 01/2027 com corte dia 21. Seu dia é o início resolvido do plantão, o 12x36 simples admite HE normal do próprio plantão, e a dobra convencional depende do campo cadastrado. No ramo `semanal_44`, a soma exclui a data sempre que `eh_feriado` responde verdadeiro. O corte sobre tolerância semanal já foi registrado por dia antes da reconciliação e o código ainda usa `10×dias`. `app/ponto/janelas.py:22-45,48-75`, `app/core/views_config.py:122`, `app/ponto/motor_calculo_v2.py:1017-1037,3134-3167,3454-3465`, `app/core/regua_cct.py:473-479`, `app/docs/RELATO.md:1128-1130`.

## 10/12 11:24 · sessao a4681836119e · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado | proximo: encaminhar o tipo 471 para revisão cadastral pelo admin [nao verificado] | onde: app/docs/PROMPTS.md:3651

Tabela **TIPOS** da saída raspada fornecida para 10/12/2026. Reexecução na sombra [nao verificado].

| tipo_pk | codigo | descricao | inicio_fim | span_min | trabalho_com_60_min | horarios_por_dia_preenchido | colabs_vigentes |
|---:|---|---|---|---:|---:|---|---:|
| 471 | `72` | busines2 | 07:30-13:30 | 360 | 300 | `false` | 1 |

**Totais da saída fornecida:** `n_tipos = 1`, `n_colabs = 1` [nao verificado].

Universo solicitado: tipos com vínculo vigente em 10/12/2026 e `intervalo_duracao_min = 60`. Campos em `app/escala/models.py:875` e `app/escala/models.py:110`.  
Recorte solicitado: sem janela fixa nem intervalo declarado em `horarios_por_dia`, com `span_min − 60 ≤ 360 min` [nao verificado].  
Limite: `horarios_por_dia_preenchido` só marca se o campo está preenchido. O conteúdo de cada dia fica sem leitura [nao verificado].

## 10/12 11:24 · sessao 7d7f1d355e58 · - · - · origem=Ronald (tmux)

- O divisor 220 aparece como parâmetro arquivado e em textos da interface. A tela lê `ParametroSistema.valor` ou exibe 220, recusa POST e informa que o Domínio aplica o divisor. O glossário também cita 180 para 36 h e 220 h no piso de Londrina de 2025. [app/core/views_config.py:458–507; app/core/configuracao_efeito.py:41–61; app/templates/core/manual.html:127–131,356–357; app/templates/core/glossario.html:94–108,127–130]
- O TXT emite quantidades de HE, feriado, adicional noturno e falta parcial. O Domínio calcula o reflexo de DSR a partir de HE e adicional noturno. A falta integral 8792 usa quantidade de dias e suas datas, a partir das ausências decididas. O sistema grava contagem de semanas DSR e horas de reflexo, estas também na linha de ajuste do `DiaPago`. [app/folha/export.py:169–185,215–221,453–475,836–848; app/ponto/services/fechamento.py:1346–1349; app/ponto/services/dia_pago.py:381–387; app/docs/FILA.md:53–58]
- O previsto da competência soma minutos dos dias de trabalho e ausência da grade soberana. `Motor12x36` calcula HE por plantão e herda a apuração de `MotorBase`; um divisor mensal de 220 no 12x36 ficou [nao verificado]. Com corte 21, 30 dias e alternância sem exceções, a competência 12 tem 15 plantões. Se forem 720 min brutos com 60 min de pausa por plantão, são 180 h brutas e 165 h líquidas. Em dezembro civil há 15 ou 16 plantões conforme a fase, ou 165/176 h líquidas nesse exemplo. [app/ponto/janelas.py:22–33; app/escala/models.py:824–829,948–954; app/folha/export.py:1203–1235; app/ponto/motor_calculo_v2.py:3024–3189]
- A CCT de Londrina PR000251/2026, com vigência de 01/02/2026 a 31/01/2028, dá hora noturna de 60 min no 12x36 e preserva o adicional de 20%. O lastro também menciona piso para jornada legal na cláusula 3 e janela 22h–05h na cláusula 10. Jornada semanal ou divisor convencional próprio e precedência sobre a EC ficaram [nao verificado]. A CCT é escolhida por regime da empresa, `AplicacaoConvencao`, praça do vínculo e vigência do sindicato. [app/core/regua_cct.py:127–150,231–275,321–380; .claude/skills/cct-vigilantes-londrina/SKILL.md:11–37]
- `semanal_44` é opção do motor e é consumida apenas pelo turno partido. O piso usa `relogio` e a CCT resolvida força `legais`. Chamadores explícitos encontrados são de teste. A fábrica produtiva escolhe a régua na data inicial da fatia. Cortar uma semana em duas fatias sem nova composição pode repetir a contagem do mesmo DSR, pois cada fatia apura semana e o mensal soma os contadores. [app/core/regua_cct.py:39–54,374–380,428–459; app/ponto/motor_calculo_v2.py:841–847,2875–2949,3405–3409,3446–3476; app/ponto/tests/test_regua_excedente.py:75–105; app/ponto/services/fechamento.py:120–124,341–348,409–433,935–951]
- Com corte 21, 25/12 fica em 01/2027. A bateria fixa Natal no plantão 12x36 previsto sem cláusula de dobra com 660 min previstos e trabalhados, sem dobra. A jornada iniciada em 24/12 pertence à véspera pela L-085. A possibilidade de cláusula convencional de 420 min de dobra pelas horas civis de 25/12 já está em aberto no CMP-07. [app/ponto/janelas.py:22–45,48–69; app/folha/tests/test_inventario_competencia.py:270–303; app/docs/LEIS.md:117–118; app/docs/FILA.md:31–33]
- O texto do parecer C8 ficou [nao verificado]. A menção ligada a esta obra aparece no aval e no backlog. [app/docs/PROMPTS.md:3650; app/docs/BACKLOG.md:1997]

## 10/12 11:24 · sessao 084e6c273111 · - · - · origem=Ronald (tmux)

- A referência semanal nasce em duas constantes do motor. `44 * 60` alimenta o banco comercial e `2640.0` o ramo explícito de HE semanal do turno partido. O piso usa `relogio`, a CCT ativa injeta `legais` e a busca de chamadores produtivos não encontrou quem passe `semanal_44`. `app/ponto/motor_calculo_v2.py:3405-3409,3446-3476,3493,3717-3749` `app/core/regua_cct.py:40,374-379,428-459`
- `TipoEscala` guarda marcos e minutos diários. Wizard, admin, cópia e derivação escrevem o template. `EscalaColaborador` guarda vigência e FK e pode trocar o template na data. A célula geradora válida e a vigência alimentam o juiz diário. Sindicato guarda vigência convencional. Empresa guarda regime e já tem um exemplo de vigência de outra política em `janela_he_desde`. Candidatas para a referência são a política trabalhista vigente para o geral, o vínculo para o contratual e a aplicação da CCT para exceção comprovada. `app/escala/models.py:49-56,135-144,198-211,871-877` `app/escala/services/cadastro_tipo.py:271-309,376-407,425-448` `app/colaboradores/services/vinculo.py:53-55,261-301,972-989,1110-1124` `app/escala/alimentacao.py:240-298` `app/core/models.py:34-74,119-170` `app/colaboradores/models.py:117-122,146-157`
- O previsto mensal 12x36 soma os minutos dos dias de trabalho e ausência da grade. O divisor 220 da configuração é somente leitura e o Domínio valoriza as referências exportadas. A CCT localizada trata da duração da hora noturna 12x36 e do adicional. Divisor convencional superior permanece [nao verificado]. `app/ponto/services/fechamento.py:1251-1265,1288-1294,1328-1331` `app/folha/export.py:1147-1152,1167-1173,1203-1234` `app/core/views_config.py:458-466,483-507` `app/core/configuracao_efeito.py:41-60` `app/core/regua_cct.py:129-150` `app/docs/RELATO.md:3954`
- O desenho da sonda usa transação `READ ONLY`, a autoridade de vínculo em lote, o seletor `get_motor_cct` e conjuntos de pessoas na memória para imprimir apenas contagens. Dezembro civil e competência 12 são recortes distintos. Com corte 21, o Natal entra na competência 01/2027. `bin/sonda_leitura.sh:235-240` `app/config/settings/sombra.py:29,47-60` `app/escala/alimentacao.py:346-370` `app/ponto/services/fechamento.py:935-952` `app/ponto/janelas.py:22-45,48-69`
- A volta C8 documenta o achado FOL-14, aviso ao DP e preservação do TXT anterior. O parecer integral permanece [nao verificado]. `app/docs/FILA.md:11,22` `app/docs/RELATO.md:7869,7873`

## 10/12 10:52 · sessao 385bdacad02a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A cura c20 está na cópia. `turno_do_chamado_aberto` usa o juiz C8 para comparar os dois carimbos até o segundo. O teste com `entrada_timestamp` sem fuso e com `T` falhou em `9c0c3ed31` por premissa morta e passou com a cura. Remover a troca de `T` por espaço do C8 reproduziu a mesma falha. [reconciliador.py:145](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/reconciliador.py:145) · [r.md:20](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:20)

No `--apply`, restaurei o critério de `5aae4ee0c`: um turno aberto na janela preserva o chamado. A exigência de dia estruturado segue pelo corte C.1(6), coberta pelo teste de `pendentes` em texto. O mutante que volta a exigir o turno exato chamou a retratação quando só a véspera estava aberta. [reconciliar_fantasmas.py:230](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/management/commands/reconciliar_fantasmas.py:230) · [r.md:5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5) · [r.md:21](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:21)

**56 testes sem banco passaram.** O censo registra `_veredito_premissa` e o auditor A4t como chamadores diretos no código de produção. A inteira e o efeito em produção ficam **[nao verificado]**. [Censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:9) · [Rodada local](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:25) [nao verificado]

O commit fica com o Code pela restrição do construtor. A mensagem com `OBRA` e `LEI-AKITA` está pronta. [Mensagem de commit](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:37) [nao verificado]

## 10/12 10:47 · sessao 9055bb9c7a01 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A cura está na cópia. **81 testes locais sem banco passaram.** Os dois REDs da Parte B falharam antes da cura. A tabela dos 19 vermelhos em escopo está no relatório, com a regra e a mudança de cada classe. [r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1) · [c11-provas.txt:188](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/c11-provas.txt:188) [nao verificado]

- **Parte A.** As 19 expectativas estavam corretas. O evento agora vence o carimbo quando a relavra retorna zero. Os dublês de C7, revisão de batida e TXT foram ajustados aos contratos atuais. [r.md:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5)
- **Parte B.** O feriado usa a praça do vínculo no dia e a empresa selecionada, inclusive em competências antigas, sob a guarda existente. Datas futuras seguem pela porta das células. `invalidar_previsto` alcança toda competência liberada e usa a atualização em lote que trava as chaves da guarda. [r.md:20](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:20)

**Mutantes em memória.** Invalidar só em caso de exceção conservou o carimbo antigo. Remover a checagem da empresa levou o feriado a duas competências da empresa de destino. Aceitar qualquer município incluiu quatro apurações fora da praça. Inverter o teste da guarda permitiu a escrita simulada em 09/2026. Reintroduzir o horizonte conservou o previsto de 08/2026. [r.md:25](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:25) [nao verificado]

**Dois bloqueios de entrega.** Executei `bin/suite.sh --dir <wt> --only <rótulos> --seco`. O recorte real depende de rede ou Docker e banco, vedados pelo brief. O resultado dos módulos Django e a certificação pelo Code e pelo Opus ficam [nao verificado]. Os commits estão pendentes pela proibição de gravar o Git, com a mensagem `OBRA` e `LEI-AKITA` preparada. [Comando e log](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/c11-provas.txt:198) · [Mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:41)

## 10/12 10:38 · sessao 3fca588fd6de · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Corrigi o achado 2 da c24. `estado_da_lampada` agora devolve `None` por padrão quando falta `acesa`. Na ata sintética, `periodos_do_dia` e `marcos_apagados` reproduziram a leitura padrão do `main`. O censo dos 49 chamadores, com os modos antes e depois, está em [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:25).

O export e a pergunta sem par usam o modo lavrado. O export já veta a liberação quando há `batida_sem_par` ou `nao_sei`. A pergunta lê o marcador gravado ou o estado lavrado da ponta nominal. [folha/export.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/folha/export.py:1274) [ponto/services/lastro.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165)

Os dois REDs falharam por asserção em `00df5477b` e passaram na cura. Cada mutante forçou `somente_lavrado=False` no respectivo leitor: ao compor os papéis de `periodos_do_dia` e ao ler a lâmpada em `marcos_apagados`. Ambos reproduziram as falhas esperadas. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:15)

Passaram 48 testes locais. A execução padrão dos testes que dependem de Django ficou limitada pela ausência de `django.test` e `django.db`. A suite integral, a certificação e a `sonda_d3` ficam [nao verificado]. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:19) [nao verificado]

## 10/12 09:41 · sessao 90768ddec20b · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: verde | proximo: volta e verificador da c23 (00df5477b) | onde: logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642

### 1. Falhas por log

O lançador rodou `--only ponto` nas cinco cópias. Cada execução retornou `rc=1`. O `rc=0` em `r.rc` registra o fim do laço. [lanca.sh:3](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/lanca.sh:3) · [lanca.sh:5](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/lanca.sh:5) · [parcial.txt:1](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/parcial.txt:1)

| Log | Falhas |
|---|---|
| `base` (3) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2612), [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2632), [`Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2652). |
| `cura` (1) | [`Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2617). |
| `m1656` (2) | [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2617) e [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2638). |
| `m1743` (5) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2617), `LavraRazaoSobraTest.test_v2_contadores_conservam_o_universo` em três falhas ([subteste `atas_sem_razao=1`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2653), [subteste `atas_sem_razao=2`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2675) e [asserção final das atas legadas](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2697)), mais [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2724). |
| `migual` (3) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2617), [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2653) e [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2689). |

### 2. Falha de base

A falha comum é **`Fatia2RegistroTest`, coberta pelo VERMELHO-DE-BASE**. A mesma asserção acusa a ausência de `limite_decisao_rotulo` no `RELATO` nas duas cópias. O `Bug86` de `ponto.tests.test_a2_precedencia` foi o vermelho de relógio identificado no `red_c9`. O `red_c10` registra zero falhas desse teste. [base.log:2672](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2672) · [cura.log:2637](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2637) · [VERMELHO-DE-BASE/PROXIMO.md:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/PROXIMO.md:5) · [tri_red_c9/r.md:25](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/tri_red_c9/r.md:25)

### 3. RED da ATELA

- **Base e cura.** Os dois métodos falham na base pelo motivo certo. Ambos esperam uma chamada a `classificar_dia` e recebem zero, porque a base pula pela impressão em dia antes de chegar ao supra. O `TypeError` de preparo da rodada anterior foi superado. Os dois métodos passam na cura, cuja única falha é Fatia2. [base.log:2629](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2629) · [base.log:2649](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2649) · [cartorio.py da base:1560](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base/app/ponto/services/cartorio.py:1560) · [tri_red_c9/r.md:5](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/tri_red_c9/r.md:5) · [cura.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642)
- **`m1656` morre pelo motivo certo.** Ao desativar o pulo anterior ao supra, o caso nominal faz uma chamada a `classificar_dia` quando esperava zero. [cartorio.py de m1656:1656](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656/app/ponto/services/cartorio.py:1656) · [m1656.log:2634](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2634)
- **`m1743` morre pelo motivo certo.** Sem o pulo posterior ao supra, o caso de marcos iguais retorna `(pulados, julgadas) = (0, 1)` quando esperava `(1, 0)`. As três falhas de `razao_sobra_lavra` são o efeito esperado da mesma guarda desativada. O horizonte conta zero onde esperava uma e duas atas, e as atas legadas são relavradas. [cartorio.py de m1743:1743](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743/app/ponto/services/cartorio.py:1743) · [m1743.log:2643](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2643) · [m1743.log:2672](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2672) · [m1743.log:2694](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2694) · [m1743.log:2720](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2720)
- **`migual` morre pelo motivo certo nos dois métodos.** Ao trocar a igualdade de `batida_sem_par` por `True`, o mutante pula quando o marco mudou entre as atas. Ambos obtêm `(1, 0)` e esperavam rejulgar, `(0, 1)`. A falha adicional no nominal era prevista na c23. [cartorio.py de migual:1744](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual/app/ponto/services/cartorio.py:1744) · [migual.log:2643](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2643) · [migual.log:2679](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2679) · [construtor_c23/r.md:18](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/construtor_c23/r.md:18)

### 4. Encaminhamento

**Sim. A c23 pode seguir para a volta e para o verificador.** O `red_c10` fecha o item ORM do handback. A medida de dinheiro da `sonda_d3` continua registrada como pendência de aval para fechar a obra. [PROXIMO.md:95](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/PROXIMO.md:95) · [cura.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642) · [handback_verificador.md:7](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:7) · [handback_verificador.md:6](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:6)

## 10/12 09:39 · sessao fa3f2efd87c0 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Retirei os seis congelamentos da c10. A comparação estática confirmou que o Bug86 da c8 e os arquivos da c11 foram preservados. A worktree ficou sem commit, com o relato e a linha `LEI-AKITA` em `app/r.md`. [app/r.md:5](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/r.md:5)

O mutante remove os seis decoradores de classe e seus congelamentos internos, mantendo o relógio próprio do Bug86. Na triagem, os 40 testes passaram em cada rodada de 10/12, 13/12 e 21/12, com zero RED demonstrados para a c10. [tri_red_c13/r.md:13](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c13/r.md:13)

A execução da suite nesta árvore ficou a cargo da sessão [nao verificado]. [app/r.md:17](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/r.md:17) [nao verificado]

## 10/12 09:33 · sessao 972d5adb772c · VERMELHO-DE-BASE-0612-2210 · leitura · origem=Code

RESUMO: achado 1 | proximo: retirar os seis congelamentos do diff da c10 e rodar nova inteira | onde: logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:37

**1. O relógio pegou nas três datas pedidas.** O lançador rodou só `ponto.tests.test_a2_precedencia` em cada cópia. As linhas `RELOGIO` confirmam o instante no setup e no corpo do teste. [lanca.sh:3](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/lanca.sh:3)

| Cópia | Instante efetivo | Data local | Evidência |
|---|---|---|---|
| `d1012` | `2026-12-10T12:00:00+00:00` | `2026-12-10` | [d1012.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:5) |
| `d1312` | `2026-12-13T12:00:00+00:00` | `2026-12-13` | [d1312.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:5) |
| `d2112` | `2026-12-21T12:00:00+00:00` | `2026-12-21` | [d2112.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:5) |

O Bug86 manteve o congelamento próprio da c8 nas três rodadas, com gravação em **06/12 às 12h UTC** e leitura em **20/12 às 12h UTC**. [d1012.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:18) · [d1012.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:20) · [d1312.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:18) · [d1312.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:20) · [d2112.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:18) · [d2112.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:20)

**2. As seis classes ficaram verdes nas três datas medidas, antes dos congelamentos de `25af67f83`.** Na base instrumentada `63d60c953`, cada rodada registrou `Ran 40` e `OK`. O placar é **0 de 6 classes com RED demonstrado** para justificar a c10. Outras datas [nao verificado]. [handback_verificador.md:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:5) · [tri_red_c12/r.md:11](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:11) · [d1012.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:65) · [d1312.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:65) · [d2112.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:65)

**3. O FAIL da ATELA se explica pelo relógio solto na fixture antiga do Bug86.** A rodada `--only ponto` usou `3f999cba7` mais o teste da ATELA, com a fixture anterior à c8. Ela gravava as batidas de 09/12 antes de congelar a leitura em 20/12. Em 10/12, o `post_save` podia acionar o cartório e lavrar `ok` antes da primeira asserção, que esperava `sem_certidao`. Foi essa a divergência registrada. A c8 passou a gravar em 06/12, quando o dia 09/12 ainda era futuro. O mesmo label isolado em `828717693` segue [nao verificado]. [tri_red_c12/r.md:15](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:15) · [tri_red_c12/r.md:17](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:17) · [base.log:2684](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2684)

## 10/12 09:27 · sessao 5e7a29c2eb3e · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: verde | proximo: decidir o item 1 | onde: app/docs/RELATO.md:5

```json
{
  "total": {
    "tipos_vivos": 39,
    "tipos_com_60": 36,
    "colabs_vigentes": 186,
    "dias_previstos": 2806,
    "minutos_mes": 166605,
    "minutos_mes_com_60": 164040
  },
  "por_empresa": [
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 138, "dias_previstos": 2123, "minutos_mes": 126030, "minutos_mes_com_60": 125580},
    {"colabs_vigentes": 45, "dias_previstos": 638, "minutos_mes": 37875, "minutos_mes_com_60": 35760},
    {"colabs_vigentes": 3, "dias_previstos": 45, "minutos_mes": 2700, "minutos_mes_com_60": 2700},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0}
  ]
}
```

Universo: tipos de escala vivos com duração de intervalo e sem janela fixa, quantos têm 60 min e quantos colaboradores têm vínculo vigente. Agregados da saída raspada fornecida (bin/codex_pergunta.sh:910). Critério exato de vigência [nao verificado].  
Mês: `dias_previstos` conta dias de trabalho previstos por colaborador. `minutos_mes` soma os minutos de intervalo nesses dias e `minutos_mes_com_60` soma a parcela dos intervalos de 60 min. Competência e fórmula exata da sonda [nao verificado].  
“Duração declarada” é o valor de `TipoEscala.intervalo_duracao_min` que o código lê na ausência de janela aplicável. O campo tem padrão de 60 min (app/ponto/juiz_batida.py:118, app/ponto/juiz_batida.py:150, app/escala/models.py:110).

## 10/12 09:18 · sessao 571749a9424c · PAR-PELO-TURNO · construtor · origem=Code

Implementei a c16 na cópia. O motor e o calculador consultam o carimbo do pareador por `ler_c9`. O censo por grep e AST encontrou **0 sítios que avaliam C9 por conta própria**. A linha `2691` da base foi conferida byte a byte. [Predicado e censo](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:5)

**RED-CERTO.** A c15 apresentou 19 falhas de asserção na bateria de 56 testes. Na cópia editada, passaram os 56, mais 4 controles da classe 19 e 19 do selo L-086, em memória com substitutos de Django. Os 14 mutantes falharam por asserção. [Resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:15) [nao verificado]

- **Motor:** esvaziar o índice, retirar a guarda da ata, retirar a saída antecipada do 12x36, admitir C9 na HE diária ou semanal do Partido e retirar as proteções do Comercial na dobra avulsa, no excedente avulso ou no recálculo mensal. [Mutantes do motor](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:23)
- **Publicação e calculador:** omitir o carimbo, ignorá-lo nos segmentos, na dobra, na partição mista ou na promoção da folga em feriado, e restaurar o leitor c14 que julga pelo próprio DNA. No teste novo da partição mista, a remoção da guarda elevou cada rubrica de HE100 de 1 h para 16 h. [Mutantes do calculador](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:31) [nao verificado]

A suíte oficial retornou **rc 1** na importação de `django.core`, antes dos testes. O comando completo está no relato. Django real, produção e competências exportadas ficam **[nao verificado]**. [Comando e resultado](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:42) [nao verificado]

O commit ficou pendente pela proibição inicial do brief e porque os metadados do worktree ficam fora das raízes autorizadas. `OBRA: PAR-PELO-TURNO` e a linha `LEI-AKITA` completa estão no relato para a sessão colher. [Entrega](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:55) [nao verificado]

## 10/12 09:16 · sessao 87752d700d52 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Implementei a L-032 na cópia. O espelho e o contador de bordas agora usam todas as janelas fixas do vínculo do dia no mesmo cálculo de realizado que a grade usa. [Espelho](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/services/espelho.py:253) · [Bordas](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/services/bordas_realizado.py:76) · [Grade](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/escala/utils.py:2179)

| Caso | Base → cura |
|---|---:|
| 08h–18h, duas pausas, só a primeira batida | 540 → **480 min** |
| 12h30–18h, pausa cadastrada de 12h a 13h | 330 → **300 min** |
| 07h–17h, duas pausas fixas, realizado / janela | 570/30 → **510/90 min** |

Os três casos falharam na base pelos valores acima e passaram com a cura. O mutante que passa só `[:1]` das janelas derrubou os dois casos com duas pausas. O mutante que descarta janelas iniciadas antes da entrada derrubou o caso das 12h30. Os controles de bordas também falharam com seus mutantes. Ao todo, **25 testes passaram em memória**. [Resultados e mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:13) [nao verificado]

O comando dos módulos retornou `rc 1` na importação por ausência de Django. Suíte e certificação pelo Code e pelo Opus [nao verificado]. O patch ficou sem commit por causa da proibição explícita do brief. A linha LEI-AKITA completa está no relatório. [Comando e pendências](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:34) [nao verificado]

## 10/12 09:14 · sessao 352b70dd1945 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Retirei `erro_entrada_da_saida` da cópia de trabalho. A aprovação avulsa e a aprovação em lote voltaram ao texto da base, como confirma o diff contra `5aae4ee0c`. [r.md:5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5)

Removi `test_RED_dp_recusa_saida_sem_entrada_apuravel` e registrei o motivo na linha `DIA-ERRO-ENTRADA-DA-SAIDA`. O teste passou com o código do c18 e falhou nas quatro combinações quando retirei a função e suas chamadas e restaurei a condição original da aprovação avulsa. [r.md:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:9) [r.md:15](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:15) [nao verificado]

Os 8 testes do recorte de justificativas passaram. Na seleção ampla, 326 passaram e 28 deram erro por dependências ausentes. A suíte Django/PostgreSQL ficou pendente. [r.md:15](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:15) [r.md:27](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:27) [nao verificado]

Segui a proibição explícita de commit. O `HEAD` segue em `f9de8ef70`, então a prova vale para o diff da cópia de trabalho. A mensagem com `OBRA` e `LEI-AKITA` está no relatório. [r.md:14](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:14) [r.md:31](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:31)

## 10/12 09:12 · sessao 2a78dddd0fc6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar os módulos ORM, depois opus verificador | onde: app/r.md:32

A cura c10 está no diff da cópia. No censo AST dos caminhos mensais e consumidores pedidos, os vetos paralelos passaram de **4 para 0**. O censo amplo também registra os três gates de admissão A07. [Censo e referências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12)

**135 testes sem banco passaram.** Os mutantes observados retiraram a GUARDA, restauraram o veto por K6 ou status, apagaram o DIFF prévio, retiraram a classificação ou o filtro de status da Pauta, suprimiram a Pauta mensal nas folgas, recolocaram a invalidação incondicional ou os dois disparos de férias e retiraram o filtro de empresa da foto E4B. O selo E4B ficou em **77 asserts**. [REDs e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18) · [Comandos e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:30) [nao verificado]

A execução de integração parou na importação do Django. ORM, suíte inteira, DIFF de impacto em sombra e produção [nao verificado]. O commit ficou pendente pela proibição expressa no brief. O corpo com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:69). [nao verificado]

## 10/12 09:09 · sessao 5f6064467f8b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde 0 | proximo: executar a sonda na sombra | onde: app/config/settings/sombra.py:49

```python
import json

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

if (connection.settings_dict["NAME"], connection.settings_dict["HOST"]) != (
    "sombra", "sombra_db"
):
    raise SystemExit(2)

with schema_context("juliani"), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    from colaboradores.models import Empresa
    from escala.alimentacao import (
        escalas_do_periodo_por_colab,
        q_vinculo_cobre_a_data,
        vinculo_do_dia,
    )
    from escala.models import CelulaDia, EscalaColaborador, TipoEscala
    from ponto.janelas import janela_atual
    from ponto.juiz_batida import intervalo_cadastrado

    hoje = timezone.localdate()
    vinculos_hoje = EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(hoje))
    tipos_em_uso = TipoEscala.objects.filter(
        pk__in=vinculos_hoje.order_by().values("tipo_escala_id"),
        intervalo_duracao_min__gt=0,
    )
    duracao_por_tipo = {
        tipo.pk: tipo.intervalo_duracao_min
        for tipo in tipos_em_uso
        if not tipo.pausas_cadastradas() and not tipo._hpd_declara_intervalo()
    }
    vinculos_alvo = vinculos_hoje.filter(tipo_escala_id__in=duracao_por_tipo)

    por_empresa = []
    colabs_total = set()
    for empresa in Empresa.objects.only("dia_inicio_competencia").order_by("pk"):
        inicio, fim = janela_atual(hoje, empresa)
        colabs = set(
            vinculos_alvo.filter(colaborador__empresa=empresa)
            .order_by()
            .values_list("colaborador_id", flat=True)
            .distinct()
        )
        colabs_total.update(colabs)

        celulas = {
            (celula.colaborador_id, celula.data): celula
            for celula in CelulaDia.objects.filter(
                colaborador_id__in=colabs, data__range=(inicio, fim), trabalha=True
            ).only("colaborador", "data", "escala_geradora", "dna").order_by()
        }
        vinculos = escalas_do_periodo_por_colab(
            colabs, inicio, fim,
            mais={celula.escala_geradora_id for celula in celulas.values()},
        )

        dias_previstos = minutos_mes = minutos_mes_com_60 = 0
        for (colab, dia), celula in celulas.items():
            vinculo = vinculo_do_dia(colab, dia, vinculos.get(colab, ()), celulas=celulas)
            if vinculo is None or vinculo.tipo_escala_id not in duracao_por_tipo:
                continue
            pausas = tuple(
                (inicio_pausa, fim_pausa)
                for inicio_pausa, fim_pausa in vinculo.pausas_do_dia(dia, celulas=celulas)
                if inicio_pausa != fim_pausa
            )
            minutos, fonte = intervalo_cadastrado(
                vinculo.tipo_escala, dna=celula.dna or {}, pausas=pausas
            )
            if fonte == "duracao declarada":
                dias_previstos += 1
                minutos_mes += minutos
                if minutos == 60:
                    minutos_mes_com_60 += minutos

        por_empresa.append({
            "colabs_vigentes": len(colabs),
            "dias_previstos": dias_previstos,
            "minutos_mes": minutos_mes,
            "minutos_mes_com_60": minutos_mes_com_60,
        })

resultado = {
    "total": {
        "tipos_vivos": len(duracao_por_tipo),
        "tipos_com_60": sum(minutos == 60 for minutos in duracao_por_tipo.values()),
        "colabs_vigentes": len(colabs_total),
        "dias_previstos": sum(linha["dias_previstos"] for linha in por_empresa),
        "minutos_mes": sum(linha["minutos_mes"] for linha in por_empresa),
        "minutos_mes_com_60": sum(linha["minutos_mes_com_60"] for linha in por_empresa),
    },
    "por_empresa": por_empresa,
}
print(json.dumps(resultado, indent=2))
```

- `tipos_vivos` conta tipos com duração positiva, sem par fixo completo nos campos do modelo ou em `horarios_por_dia`, e com pelo menos um vínculo que cobre a data da coleta. `app/escala/models.py:110`, `app/escala/models.py:233`, `app/escala/models.py:262`, `app/escala/models.py:871`, `app/escala/alimentacao.py:227`.
- `tipos_com_60` conta, desse conjunto, os tipos com 60 gravado. O default e o preenchimento explícito com 60 produzem o mesmo valor. `app/escala/models.py:110`, `app/escala/services/cadastro_tipo.py:240`.
- `colabs_vigentes` conta pessoas distintas com vínculo que cobre hoje e aponta para um desses tipos. Cada posição em `por_empresa` representa uma empresa, agrupada pelo vínculo do colaborador com a empresa. `app/escala/alimentacao.py:227`, `app/colaboradores/models.py:321`.
- `dias_previstos` conta células gravadas com `trabalha=True` desses colaboradores na janela corrente de cada empresa, quando o vínculo do dia aponta para um tipo do conjunto e o leitor escolhe a duração. `app/ponto/janelas.py:72`, `app/escala/models.py:1696`, `app/escala/alimentacao.py:281`, `app/ponto/juiz_batida.py:127`.
- `minutos_mes` soma um intervalo cadastrado por dia contado. `minutos_mes_com_60` soma a parcela dos dias em que o leitor devolve 60 por duração. O motor consulta esse leitor com o DNA e as pausas do dia. Valores da sonda [nao verificado]. `app/ponto/juiz_batida.py:144`, `app/ponto/motor_calculo_v2.py:2134`.

## 10/12 08:46 · sessao 4ea0c0c81f38 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: unificar os vetos e proteger os carimbos nas portas de escrita | onde: app/ponto/services/fechamento.py:2362

| Ponto | Veredito | Prova |
|---|---|---|
| C6.1 — Save de escala alterava carimbos da guardada | **Curado na origem para esse caminho.** | `invalidar_previsto` filtra pelo horizonte e consulta a guarda antes do `UPDATE`. O RED compara os dois carimbos e inclui outubro guardado na fixture, de modo que o piso sozinho não esconda a perda do veto. Retirei o veto em memória e o teste falhou. `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:1942-1959`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83` |
| C6.2 — Vetos fora do juiz | **Não curado. Bloqueio 1.** | O ajuste de batida e o E4B DRY/apply migraram. A revisão do par ainda pula o mensal pelo K6, mesmo fora da guarda. O teste existente entrega 07/2026 e exige recálculo só em 08/2026. A restauração usa só a chave do mês e veta 09 até para empresa sem TXT. O diagnóstico de passivo também aceita `status='exportado'` como prova de exportação. `app/ponto/janelas.py:87-98`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402`, `app/ponto/services/fechamento.py:2354-2365`, `app/ponto/tests/test_revisar_par_relampago.py:820-829`, `app/ponto/services/fechamento.py:1663-1664`, `app/ponto/tests/test_feriado_guarda_c11n.py:197-206`, `app/chamados/management/commands/medir_passivo_slot_celula.py:125-157` |
| C6.3 — DIFF prévio da frota | **Não curado. Bloqueio 2.** | Regime, régua, convenção, feriado e template partem da escrita do cadastro para a propagação, sem etapa de publicação prévia nesses caminhos. A Pauta do mensal sai depois da lavra. A L-113 mantém a publicação antes do ato de frota. Publicação externa para esta árvore [nao verificado]. `app/docs/LEIS.md:155-156`, `app/colaboradores/services/estrutura.py:19-31`, `app/core/views_config.py:325-332`, `app/core/services/aplicacao_convencao.py:123-141,164-167`, `app/core/signals.py:29-58`, `app/escala/services/cadastro_tipo.py:308-330`, `app/ponto/services/fechamento.py:1510-1515` |
| C6.4 — Primeiro número da Pauta | **Curado na origem no escritor mensal. Contrato ainda incompleto. Bloqueio 3.** | O primeiro número agora vem do TXT vigente. Reverter a origem em memória fez o RED receber `10 → 12` onde exigia `8 → 12`. Para o segundo número, a Pauta compartilha as rubricas, mas pula a classificação e o filtro de status da montagem. Com as duas funções reais e dublês, obtive `0150: pago 8 → devido 12` e zero linhas no TXT para um mensal `exportado`. A porta de folgas ainda suprime a Pauta mensal e publica seus próprios valores do gravado. `app/folha/export.py:808-842,869-890`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-183`, `app/escala/folgas.py:834-849` |
| C6.5 — Duas lavras iguais | **Não curado nas entradas por evento. Bloqueio 4.** | A lavra direta passou a conservar a linha mensal e os IDs de `DiaPago`, com testes por estado. No caminho `invalidar=True`, o evento zera `derivado_em` e adianta `atualizado_em`. A relavratura então grava porque encontrou `derivado_em=None`, mesmo com os mesmos valores. A rotina de férias pode agendar a remoção e a criação separadamente para a mesma competência. `app/ponto/services/fechamento.py:1394-1404,2003-2009,2205-2212`, `app/ponto/services/dia_pago.py:393-403`, `app/ponto/services/ausencia.py:1409-1413`, `app/ponto/tests/test_razao_sobra_fechamento.py:185-200`, `app/ponto/tests/test_folha_online_defasagem_c7.py:134-142` |
| C4p.1 — Veto genérico da exportada sem guarda | **Curado na origem do escritor genérico.** | O veto pede chave na guarda e TXT vigente. O teste de regime exige mudança de `8` para `10,29` em 11/2026 entregue e igualdade da linha inteira em 09/2026 guardada. Os vetos residuais estão no bloqueio 1. `app/ponto/services/fechamento.py:780-782,862-864,1855-1867`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-176` |
| C4p.2 — ContextVar contaminava os escritores e o E4B | **Curado na origem dos caminhos denunciados.** | O efeito de um dia volta tipado à cerca e delega ao escritor mensal. O teste exercita setembro aberto, novembro entregue e setembro guardado, com comparação do valor e dos carimbos da guardada no dublê. `app/ponto/services/fechamento.py:2234-2238,2302-2313`, `app/chamados/services/foto_e4b.py:77-83`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:175-202,228-243` |
| C4p.3 — Cadastro da empresa reabria qualquer ano | **Curado na origem para regime, régua e convenção.** | O helper usa `versao_para` no fim da janela e exige a versão de cobertura parcial, cujo horizonte é 10/2026. O teste conserva 09/2025, 08/2026 e 09/2026 e move 10/2026. O feriado tem outro caminho, detalhado abaixo. `app/ponto/services/fechamento.py:2244-2265`, `app/ponto/services/cartorio.py:159-165`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:270-280` |
| C4p.4 — Avisos de custo | **Curado na instrumentação.** | Os números históricos voltaram ao código e há medição de duração na invalidação, regeneração e lavra por evento. O callback continua em `on_commit`. Latência desta árvore em produção [nao verificado]. `app/ponto/services/fechamento.py:1968-1974,2012-2015,2218-2238`, `app/escala/services/cadastro_tipo.py:352-364` |
| C4p.5 — LEI-AKITA do commit | **Não curado na evidência entregue.** | A conformidade do selo dos 77 asserts é verificável na cópia. O objeto Git, a mensagem e o preenchimento dos campos do commit [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:35-47,89-100`, `CLAUDE.md:58-64` |
| C4p.6 — DIFF publicado antes do ato | **Não curado. Mesmo bloqueio 2.** | O medidor de ensaio existe em separado. As portas de cadastro acima entram na escrita sem passar por ele ou publicar o resultado previamente. `app/docs/LEIS.md:155-156`, `app/ponto/services/diff_frota.py:58-96`, `app/core/views_config.py:325-332`, `app/core/signals.py:37-58` |
| Novo — Escritas genéricas nos carimbos da guardada | **Bloqueio 5.** | Reabrir colaborador ou reavaliar vazios limpa aprovação. Reabrir período trancado também muda `atualizado_em`. Gerar TXT pode aprovar uma linha ainda aberta em empresa já guardada. Esses caminhos selecionam por status ou tranca e chegam à escrita sem consultar a guarda. `app/ponto/views.py:1443-1455,1473-1484,1570-1575`, `app/ponto/services/fechamento.py:1578-1609,1743-1746`, `app/folha/views.py:215-221` |
| Novo — Prontidão confunde foto com frescor | **Bloqueio 6.** | Confirmado o desalinhamento apontado no c9b. Um save pode conservar o carimbo pelo horizonte e `prontidao` continua aceitando sua presença como prova de frescor. A L-124 permite conservar a foto histórica. Em memória, a função real deu **50% e 8 h** com o carimbo e **100% e 4 h** com a grade viva. Na guardada com carimbo nulo ela também consulta a grade viva. O RED c7 verifica o escritor dos carimbos e deixa esse leitor fora. `app/docs/LEIS.md:145`, `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1208-1213,1238-1276`, `app/ponto/services/fechamento_lista.py:83-90`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83` |
| Novo — RED da foto E4B deixa passar perda de isolamento | **Bloqueio 7.** | Removi em memória só o filtro de empresa da Pauta na foto. O RED passou. A fixture tem outro colaborador, mas todas as pautas têm a mesma empresa. `app/chamados/services/foto_e4b.py:305-314`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460-464,516-525` |

LEI-AKITA: origem=escritores do mensal e dos carimbos (`app/ponto/services/fechamento.py:1394-1404,1942-1959,2362`), testemunha=guarda consultando K6 (`app/ponto/services/fechamento.py:1855-1867`), RED=veto E4B morde e retirada do filtro de empresa sobrevive (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/tests/test_e4b_c4v7_memoria.py:516-525`), quem-mais-le=revisão, prontidão, porta TXT e foto E4B (`app/ponto/services/fechamento.py:2362`, `app/folha/export.py:1208`, `app/folha/porta_export.py:400-406`, `app/chamados/services/foto_e4b.py:157-174`), juizes novos=0 registrados no patch (`app/core/juizes.py:80-81,323`), padrao=juiz unico e CQRS com projecoes reconstruiveis (`app/docs/GLOSSARIO.md:12,25`).

### Guarda e TXT

- A proteção do escritor genérico tem prova de estado. O ORM compara a foto de `FechamentoMensal` e `DiaPago` após o atestado. O teste de frota conserva a entregue e altera a aberta no mesmo mês. O teste do consumidor de relavratura conserva o gravado e cobra a trilha do veto. O cron `gerar_celulas` chega ao mesmo escritor por evento. Execução integral desse cron com foto antes/depois [nao verificado]. `app/ponto/tests/test_folha_online_defasagem.py:395-421`, `app/ponto/tests/test_feriado_guarda_c11n.py:110-135`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`, `app/config/crons.py:394,426`, `app/ponto/portas/celula.py:976-985,1067`, `app/chamados/reconciliador.py:1641-1654`
- No E4B, DRY e apply consultam a guarda na entrada, sob a trava, na cerca e antes do commit. A foto lê o mensal e o diário. A escrita do efeito passa pelo escritor mensal. Ao retirar em memória o veto sob a trava, o teste c9 viu setembro entrar no replanejamento e falhou na lista esperada vazia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402,503-516,539-546,576-586`, `app/chamados/services/foto_e4b.py:77-83,302-303`, `app/ponto/services/fechamento.py:2302-2313`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`
- **Há uma REGEN nominal autorizada para 09/2026.** A porta consulta a guarda e o escritor altera `previsto_em` e `atualizado_em` no universo literal do aval. O teste ORM exige exatamente a troca desses dois campos. As escritas genéricas de aprovação e reabertura do bloqueio 5 têm outra origem. `app/docs/PROMPTS.md:3562`, `app/ponto/portas/regen_exportada.py:140-177`, `app/ponto/services/fechamento.py:1613-1630`, `app/ponto/tests/test_regen_previsto_exato_orm.py:59-81`
- K6 responde pelo TXT vigente. A porta de export ainda usa essa resposta como proteção do gravado de **toda** entregue. Ela suprime o vigia de furo e manda divergência mensal para `dif_dp_congelada` até fora da guarda. Esse é outro consumidor do bloqueio 1. A substituição do TXT ocorre na reemissão. O registro novo assume a vigência e o comando pode vincular o anterior ao sucessor, preservando conteúdo e hash. A relavratura mensal por evento publica a Pauta. `app/folha/export.py:663-700`, `app/folha/porta_export.py:400-406,483-493,511-526`, `app/folha/views.py:264-269`, `app/folha/models.py:134-149,158-162,174-188`, `app/folha/management/commands/regerar_txt_dominio.py:118-129`, `app/ponto/services/fechamento.py:1510-1515`

### Horizonte e carimbos

`prontidao` lê `previsto_em`. `projecoes_vencidas` lê `derivado_em` nulo. O vigia do retrato compara `atualizado_em` com a hora da lavra. A invalidação do mensal zera `derivado_em` e adianta `atualizado_em`, deixando `previsto_em` para a relavratura. O save de escala zera `previsto_em` e adianta `atualizado_em`, mantendo `derivado_em`. `app/folha/export.py:1208-1213`, `app/ponto/services/fechamento.py:1942-1959,2003-2009,2047-2055,1360-1404`, `app/folha/retrato_folha.py:1432-1445`

| Sítio | Corte L-124 e efeito |
|---|---|
| Regime, régua sindical e criar/reativar/desativar aplicação de convenção | **Sim.** Entram no mesmo helper de cadastro. Invalidam `derivado_em` antes da relavra. `app/colaboradores/services/estrutura.py:31`, `app/core/views_config.py:332`, `app/core/services/aplicacao_convencao.py:102,129,141,167`, `app/ponto/services/fechamento.py:2244-2265` |
| Save/delete de vínculo de escala | **Sim**, na invalidação de `previsto_em`. A regeneração de células do vínculo tem recorte próprio. `app/escala/signals.py:73,125,137-146`, `app/ponto/services/fechamento.py:1942-1959` |
| Feriado criado, editado ou excluído | **Não.** O helper seleciona hoje/passado, margem da janela e local do vínculo, e invalida `derivado_em`. Executei o corpo real com dublês e ele agendou 08/2025. As datas futuras usam a regeneração de células. A L-124 autoriza fato novo em qualquer competência, e o código usa a mesma rota para edição e exclusão de cadastro pretérito. Aval que equipare todas essas retificações a fato novo [nao verificado]. `app/core/signals.py:29-58`, `app/ponto/services/fechamento.py:2268-2299`, `app/ponto/services/cadastro_futuro.py:63-89`, `app/docs/LEIS.md:145` |
| Wizard de template, regeneração de futuras, reparo de vínculo e sonda de custo | **Não.** O wizard usa da janela anterior até hoje e as futuras geradas. O reparo usa seu intervalo. O contexto agrupa os dias tocados e invalida `derivado_em`. O admin do template usa a regeneração futura sem essa invalidação explícita. A sonda só conta. `app/escala/services/cadastro_tipo.py:325-330,349-389`, `app/ponto/portas/celula.py:115-135,595-612`, `app/scripts/medir_custo_frota_razao.py:55-59` |
| Ausências e férias, decisão/saída/lote de justificativas, desfazer retratação | **Não.** Usam os dias/trechos do fato e invalidam `derivado_em`. Decisão de ausência invalida no ato e relavra depois. Desfazer retratação relavra no ato. `app/ponto/services/ausencia.py:155-197,600,672,997,1129,1382,1411-1413,1473,1518,1751,1766`, `app/ponto/services/justificativa.py:212,503`, `app/ponto/views.py:1864`, `app/ponto/registro_batida.py:243-252,358-376`, `app/ponto/services/fechamento.py:2227-2238` |
| Batidas ordinárias e exclusão, HE, folga/validação, lavra e regen de célula, cron, fila da regen e E4B | **Não.** Recalculam pelo dia do fato, sem zerar previamente os carimbos. A revisão do par também usa o dia, com o veto paralelo já apontado. `app/ponto/registro_batida.py:251,407,434`, `app/ponto/portas/he.py:250,549`, `app/chamados/services/validacao.py:642,823`, `app/ponto/portas/celula.py:558,985,1067,1135`, `app/colaboradores/services/vinculo.py:1048,1151`, `app/chamados/reconciliador.py:1648`, `app/ponto/services/fechamento.py:2310-2313,2360-2365` |
| Recálculo explícito por competência, incluindo comandos de ensaio | **Não.** O botão, o comando de recálculo e os chamadores abaixo entregam a competência ao mensal sem invalidação prévia. `app/ponto/views.py:1284`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/management/commands/aplicar_janela_he_total.py:145`, `app/folha/management/commands/simular_folha.py:123`, `app/ponto/management/commands/folga_que_sumiu.py:70`, `app/ponto/management/commands/desvio_o68b.py:94`, `app/ponto/management/commands/plano_b_no_dinheiro.py:110`, `app/ponto/management/commands/diff_reclassificar_partido.py:194,256`, `app/ponto/management/commands/aplicar_09_corte_b.py:230`, `app/ponto/management/commands/celula_veredito_velho.py:176`, `app/ponto/management/commands/medir_p95_juiz_unico.py:62`, `app/ponto/services/fechamento.py:569-584` |
| Folgas corrigidas, REGEN, DIFF e backfills de `DiaPago` | **Sem piso geral da L-124.** Folgas/REGEN entregam a competência alvo. DIFF lê em memória. Os comandos de `DiaPago` podem lavrar o diário sem zerar carimbos do mensal, sujeitos à guarda do escritor. `app/escala/folgas.py:789,834-844`, `app/ponto/portas/regen_exportada.py:269-276`, `app/ponto/services/diff_frota.py:84-89`, `app/ponto/management/commands/diff_calculador.py:141`, `app/ponto/management/commands/lavrar_dias_pagos.py:104-125`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/services/fechamento.py:752-753,780-782,862-864` |

### REDs e integridade da evidência

- Rodei **54 testes sem banco**, verdes. As mutações em memória derrubaram o veto da escala por carimbo, o pago por valor, a lavra direta por `atualizado_em` e o E4B por replanejamento indevido. O teste de `DiaPago` cobra IDs, foto inteira e mudança de valor quando a entrada muda. O selo de 77 conta AST, e o teste do memo entre cartões cobra identidade de objeto. Esses dois selos cobrem forma e reaproveitamento, respectivamente. `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83,134-142`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-200`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:40-47,89-100`, `app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:89-100`
- No patch de produção fornecido, `core/juizes.py` muda o comentário de F6 e mantém o registro. O patch não lista o motor nem acrescenta `fallback` ou `por enquanto`. Há ocorrências dessas palavras no código da cópia, incluindo a prontidão. Achei um `expectedFailure` nos testes listados. Sua antiguidade, a ausência de novos skips no diff completo dos testes e a identidade Git da cópia [nao verificado]. `app/core/juizes.py:80-81,323`, `app/ponto/services/fechamento.py:142`, `app/folha/export.py:1255`, `app/ponto/tests/test_h12h06b_rederivar_minutos.py:388-395`
- A inteira de 19.785 com `Fatia2RegistroTest` como única falha é o resultado informado. Execução integral, efeito em produção, publicação externa do DIFF e importação no Domínio [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246`

## 10/12 08:45 · sessao c50f9c7a22f2 · - · - · origem=Ronald (tmux)

**Reprova o juiz único.** A revisão da batida remove a retratação e chama `recalcular_na_revisao`, que exclui a competência usando apenas K6. O teste existente fixa esse veto em 07/2026, fora da guarda. O painel de certificação da folha também trata qualquer entrega como congelada e retira divergências monetárias da comparação principal. Já a sonda C10 rotula `exportada` pelo TXT **ou** pelo status mensal. `app/ponto/registro_batida.py:403-408`, `app/ponto/services/fechamento.py:2342-2365`, `app/ponto/tests/test_revisar_par_relampago.py:820-829`, `app/folha/porta_export.py:400-406,483-526`, `app/chamados/management/commands/medir_passivo_slot_celula.py:134,155-157,170-174`

- **F6 e E4B curados na origem.** O chokepoint chama a guarda pelo dia, e dry/apply usam a mesma decisão para entrada, replanejamento e cerca. O retrato E4B capta o mensal e seus carimbos. O efeito mensal chama o escritor central. `app/ponto/janelas.py:87-96`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402,503-516,538-546,576-590`, `app/chamados/services/foto_e4b.py:77-83,157-174,302-303`, `app/ponto/services/fechamento.py:2301-2311`
- **Restauração deriva veto pela chave.** A porta recusa setembro mesmo quando a empresa não tem TXT. O teste existente afirma esse resultado. `app/ponto/services/fechamento.py:1663-1664,1855-1867`, `app/ponto/tests/test_feriado_guarda_c11n.py:197-206`
- **Guardada ainda tem escritores de carimbo.** Reabrir colaborador limpa aprovação pelo status, reabrir período limpa aprovação e renova `atualizado_em`, e a exportação pode aprovar um mensal ainda aberto. Esses caminhos não consultam a guarda. A REGEN nominal muda `previsto_em` e `atualizado_em` como exceção autorizada e testada. Ocorrência dos caminhos genéricos em produção [nao verificado]. `app/ponto/views.py:1473-1484,1570-1575`, `app/ponto/services/fechamento.py:1604-1609,1743-1746`, `app/folha/views.py:215-221`, `app/ponto/services/fechamento.py:1578-1587,1617-1630`, `app/docs/PROMPTS.md:3562`, `app/ponto/tests/test_regen_previsto_exato_orm.py:59-81`
- **Os recálculos genéricos examinados protegem setembro.** O escritor verifica a guarda antes de escrever e reconfirma sob a trava quando necessário. O atestado conserva a foto mensal e diária inteira, a relavratura de vínculo conserva o gravado em duas passagens, e a alteração de regime conserva a linha inteira de setembro. O cron `gerar_celulas` converge ao escritor canônico. Execução integral do cron com antes/depois da guardada [nao verificado]. `app/ponto/services/fechamento.py:1112-1144`, `app/ponto/tests/test_folha_online_defasagem.py:114-118,395-421`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99-123`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`, `app/config/crons.py:426`, `app/ponto/portas/celula.py:976-985,1066-1067`
- **Prontidão usa carimbo histórico como sinal de frescor.** A função real retornou 50% e 8h numa simulação de 08/2026 com carimbo preservado e grade atual de 4h. Com carimbo nulo, retornou 100% e 4h. Para uma guardada com carimbo nulo, o mesmo ramo lê grade viva sem consultar a guarda. `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1208-1243,1258-1276`, `app/ponto/services/fechamento_lista.py:83-90`
- **RED c9 confirmado e lacuna na foto confirmada.** Desligar em memória o veto antes do replanejamento fez `[]` divergir de `[(7, 03/09/2026)]`. Retirar o filtro de empresa da Pauta deixou passar o RED da foto, cuja fixture usa a mesma empresa para todas as pautas. Rodei 39 casos sem banco das quatro suítes de c7, E4B e razão da sobra, todos verdes. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/services/foto_e4b.py:309`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460-464,516-525`, `app/ponto/tests/test_folha_online_defasagem_c7.py:17`, `app/ponto/tests/test_razao_sobra_fechamento.py:167`
- **Idempotência parcial.** A prova de duas lavras diretas idênticas conserva o mensal, mas o evento com `invalidar=True` zera `derivado_em` antes da relavra e força nova gravação do carimbo, mesmo com valores iguais. `app/ponto/tests/test_razao_sobra_fechamento.py:185-200`, `app/ponto/services/fechamento.py:1394-1404,2003-2009,2199-2209`

## 10/12 08:44 · sessao 748391bf3c51 · - · - · origem=Ronald (tmux)

Os REDs de comportamento selecionados passaram em 41 execuções sem banco. As mutações em memória derrubaram as asserções de carimbo, veto, valor da Pauta, identidade de `DiaPago` e decisão do E4B. O teste da foto continuou verde depois de remover o filtro de empresa, pois todas as Pautas da fixture usam a empresa 2. `app/ponto/tests/test_folha_online_defasagem_c7.py:39`, `app/ponto/tests/test_razao_sobra_fechamento.py:168`, `app/chamados/tests/test_e4_backfill_porta_c3.py:258`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460`, `app/chamados/tests/test_e4b_c4v7_memoria.py:516`, `app/chamados/services/foto_e4b.py:309`

- **Idempotência parcial.** O teste chama o escritor direto. As portas com `invalidar=True` zeram `derivado_em` e avançam `atualizado_em` antes de chamar o mesmo escritor, que grava quando encontra `derivado_em=None`, mesmo com os valores iguais. `app/ponto/tests/test_razao_sobra_fechamento.py:158`, `app/ponto/tests/test_razao_sobra_fechamento.py:185`, `app/ponto/services/fechamento.py:2003`, `app/ponto/services/fechamento.py:2205`, `app/ponto/services/fechamento.py:1394`
- **Prontidão aceita o carimbo preservado.** O sinal chama a invalidação, que deixa carimbos fora do horizonte. O leitor aceita `previsto_em` preenchido e usa o denominador gravado. O teste novo para no carimbo e os testes de prontidão criam o mensal sem ele. `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1942`, `app/folha/export.py:1208`, `app/folha/export.py:1241`, `app/ponto/tests/test_folha_online_defasagem_c7.py:80`, `app/folha/tests/test_prontidao.py:40`
- **Pauta lê o pago do TXT, mas diverge da reemissão no devido.** Com as duas funções reais e dublês de dados, um mensal `exportado` ou um `aprovado` classificado `fora` gera Pauta com `8 → 12` e nenhuma linha no TXT. O controle `aprovado`/`entra` emite 12. Ocorrência em produção [nao verificado]. `app/folha/export.py:794`, `app/folha/export.py:813`, `app/folha/export.py:869`, `app/ponto/tests/test_razao_sobra_fechamento.py:168`
- **Selo estrutural.** A função real contou 77 asserts no c4v7 e 89 no porta_c3. Adicionar `assert True` deu 78 e retirar `self.assertGreater(corte, 0)` deu 76. O teste movido cobre a lista de replanejamento. A origem Git e a execução integral em Django ficam [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:32`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:41`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:89`, `app/chamados/tests/test_e4b_c4v7_memoria.py:391`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177`
- **Itens de higiene.** O trecho fornecido de `core/juizes.py` altera comentário. O diff de produção não lista `motor_calculo_v2.py` nem acréscimo de `fallback` ou `por enquanto`. Nos 44 caminhos de testes listados, a busca encontrou `@unittest.expectedFailure` na reversão da falta. A antiguidade da anotação fica [nao verificado]. `app/core/juizes.py:80`, `app/ponto/services/fechamento.py:142`, `app/folha/export.py:1255`, `app/ponto/tests/test_h12h06b_rederivar_minutos.py:388`

## 10/12 08:44 · sessao 468dc98b4b93 · - · - · origem=Ronald (tmux)

O feriado não corta pelo horizonte da L-124. Usei o corpo real com dublês sem banco. Com hoje em 07/12/2026, ele agendou 08/2025 e 10/2026 com `invalidar=True` e deixou 01/2027 fora. A criação, edição e exclusão entram pelo mesmo caminho. A L-124 permite rejulgar fato novo no passado, e o código aplica esse alcance também a retificações e exclusões do cadastro. `app/ponto/services/fechamento.py:2268-2299`, `app/core/signals.py:29-58`, `app/docs/LEIS.md:145`

`invalidar_previsto` aplica o horizonte de 10/2026 e consulta a guarda. O leitor de prontidão continua tomando `previsto_em` preenchido como prova de frescor. Com a função real e dublês, um mensal de agosto com 480 minutos previstos e 240 realizados informou 50% e 8h, sem consultar a grade que indicava 240/240. Com carimbo nulo, a função consultou a grade e informou 100% e 4h, inclusive para setembro. O teste c7 verifica os carimbos escritos, sem exercer a prontidão. `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1188-1276`, `app/ponto/services/fechamento_lista.py:83-90`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83`

Regime, régua, convenção e invalidação por save de escala aplicam o piso. O template, o feriado, o cron, a fila de relavratura, os atos de dia e o recálculo explícito usam seus recortes de datas e competências. Os detalhes de cada chamador foram enviados ao agente principal. A invalidação de `derivado_em` alimenta `projecoes_vencidas`. Os avanços de `atualizado_em` afetam o vigia do retrato. O leitor de prontidão consulta `previsto_em`. `app/ponto/services/fechamento.py:1993-2009`, `app/ponto/services/fechamento.py:2024-2055`, `app/ponto/services/fechamento.py:2244-2299`, `app/folha/retrato_folha.py:1433-1445`, `app/folha/export.py:1208`

Há veto residual em `recalcular_na_revisao`. Ele pula o escritor pela entrega K6 para qualquer competência. `app/ponto/services/fechamento.py:2354-2365`, `app/ponto/services/par_relampago_na_lista.py:190-203`, `app/ponto/registro_batida.py:407`

O primeiro número da Pauta agora vem do TXT vigente e o RED verifica 8 → 10 → 12. O devido ainda pode divergir do TXT que seria emitido, pois o comparador não aplica a elegibilidade da mesma montagem. As lavras diretas repetidas preservam carimbos e IDs nos testes, e uma repetição que entre por `invalidar=True` ainda zera `derivado_em`, forçando a renovação do carimbo na relavratura. `app/folha/export.py:808-842`, `app/folha/export.py:869-886`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-200`, `app/ponto/tests/test_folha_online_defasagem_c7.py:134-142`, `app/ponto/services/fechamento.py:1394-1404`, `app/ponto/services/fechamento.py:2205-2212`

Os quatro módulos sem banco executados passaram, 26 casos. Suíte inteira, produção e identidade Git da cópia [nao verificado]. [nao verificado]

_11327 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
