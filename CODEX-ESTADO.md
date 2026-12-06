# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 12:27** · publicado em **06/12/2026 12:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 12:27 · sessao a256dd7e780e · ORDEM-VIVA-0612-1210 · leitura · origem=Code

RESUMO: achado | proximo: ATELA-PERGUNTA-PROPRIA-SEM-PAR, FERIADO-L097-HERANCA-D1 | onde: app/docs/BACKLOG.md:2237  
leis lidas: LEI-AKITA (`CLAUDE.md:8–59`), PARADA E AUTONOMIA (`CLAUDE.md:162–184`), VAGA-NUNCA-OCIOSA e DOSSIE-ANTES-DO-CONSTRUTOR (`.claude/skills/fila-e-dossie/SKILL.md:15–35`), arquivo em comum (`.claude/skills/raias-e-pouso/SKILL.md:36–38`), L-097 e L-117 (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:138`).

A GRADE agrupa obras por balde e não dá uma ordem global de despacho. Usei a ordem do bloco OBRAS, incluindo as obras que o registro anterior da ordem já identificava como penduradas. O diretório `logs/GRADE-MESTRA/` consultado continha subdiretórios vazios. `app/docs/GRADE-MESTRA.md:8–9` `bin/placar_grade.py:464–489` `app/docs/BACKLOG.md:717` `app/docs/BACKLOG.md:1982–1983` [nao verificado]

| Obra | Passo Codex e trava | Sítios e cruzamento |
|---|---|---|
| **ATELA-PERGUNTA-PROPRIA-SEM-PAR** · `app/docs/BACKLOG.md:2237` | **Censo** da emissão de pergunta para dia sem par. `travada por: nada`. Os dois pousos de produto exigidos pelo corte já ocorreram. `app/docs/RELATO.md:131` `app/docs/RELATO.md:483` `app/docs/RELATO.md:3402` | `app/chamados/services/disputa_emissao.py:736` e `app/chamados/services/disputa_emissao.py:1194`. **Cruza: não**, para o sítio indicado. `app/docs/BACKLOG.md:2237` |
| **FERIADO-L097-HERANCA-D1** · `app/docs/BACKLOG.md:2296` | **Dossiê** de mão única. `travada por: nada` para o dossiê. O `!` da v2 já existe e a FERIADO-L097-MOTOR está no ar. A construção cabe ao Opus. `app/docs/PROMPTS.md:3186–3187` `app/docs/BACKLOG.md:2295–2296` `.claude/skills/fila-e-dossie/SKILL.md:31–35` | `app/ponto/motor_calculo_v2.py:2666` e `app/ponto/calculador/regras.py:410–432`. **Cruza: não**. `app/docs/BACKLOG.md:2296` |
| **SAIDA-NOTURNA-NO-DIA-CERTO** · `app/docs/BACKLOG.md:2540` | **Construtor** para D1–D3, com dossiê pronto e DIA já pousada. `travada por: pre-requisito` se o despacho considerar a árvore inteira da E4B. `logs/SAIDA-NOTURNA-NO-DIA-CERTO/DOSSIE/r.md:1` `app/docs/RELATO.md:131` `app/docs/RELATO.md:404` | `app/chamados/juizes.py:1029`, `app/chamados/services/materializacao.py:1826` e os demais sítios do dossiê. **Cruza: sim** com a árvore `fb2114e3a` da E4B em `app/chamados/juizes.py` e `app/chamados/models.py`. **Série.** `logs/SAIDA-NOTURNA-NO-DIA-CERTO/DOSSIE/r.md:50` `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1` |
| **PERGUNTA-DUPLICATA-1110** · `app/docs/BACKLOG.md:2611` | **Construtor** para D8 e os seis REDs, com dossiê pronto. FIO-DUP e E4C-F5-82 pousaram e a lei de mérito foi respondida. `travada por: pre-requisito` pela árvore inteira da E4B. `logs/PERGUNTA-DUPLICATA-1110/PROXIMO.md:2–5` `app/docs/RELATO.md:804` `app/docs/RELATO.md:2013` | `app/chamados/services/fio.py:1554`, `app/chamados/services/fio.py:1592` e `app/chamados/models.py:2882`. **Cruza: sim** com a árvore `fb2114e3a` da E4B em `app/chamados/models.py`. **Série.** `logs/PERGUNTA-DUPLICATA-1110/DOSSIE/r.md:104` `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1` |

**Confirmei duas aberturas.** A SAIDA e a DUPLICATA passam pelo recorte declarado da *volta* c42, mas ficam em série quando se confere a árvore da obra em voo. Também pulei `FOLGA-TRAB-COMERCIAL-PREVISTO-0`, cuja bateria de escala cruza `b1578ee5d` em `app/ponto/tests/test_inventario_escala.py:327`, `COMPETENCIA-PAGA-UM-JUIZ`, que cruza E4B e REGEN em `fechamento.py`, e `[nome]-NA-IMPRESSAO`, que cruza BECO em `cartorio.py`. Uma terceira e uma quarta abertura sem sobreposição ficam [nao verificado]. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1–7` `app/docs/BACKLOG.md:2317` `app/docs/BACKLOG.md:2463` `app/docs/BACKLOG.md:2826` `app/docs/RELATO.md:402` `app/docs/RELATO.md:430`

O diff direto `30ed57d31 22ebe5c66` retornou 169 arquivos. Para atribuir arquivos à EXPIRACAO, usei o delta desde o ancestral comum, que retornou 16 arquivos fora de `app/docs/`, coerente com os 14 limpos e os dois em fusão registrados no RELATO. `app/docs/RELATO.md:401–403`

## 06/12 12:22 · sessao 273396f5ad9f · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda a suite e confere o RED e os mutantes | onde: app/ponto/turnos.py:2263
leis lidas: LEI-AKITA 1, 2, 5, 9, 10 e 11 (`CLAUDE.md:11`), L-111, L-126 e L-128 (`app/docs/LEIS.md:137,147,150`), RED-CERTO (`app/docs/PROMPTS.md:3224–3225,3258,3265`), RAZAO-1 e RAZAO-2 (`app/docs/CORTES.md:658–659`).

Recompus os **16 arquivos**. Apliquei os 14 limpos pelos trechos do anexo e fundi os dois conflitantes. Usei a cópia anterior como fonte dos conteúdos cujos hashes batem com os do anexo, inclusive para recuperar as fixtures raspadas. Em `core/juizes.py` e no censo de vínculos, apliquei os trechos do anexo sobre o conteúdo de `main`, incluindo os registros da RAZAO-DA-SOBRA já presentes. A checagem de escrita encontrou só os 16 arquivos e zero marcadores nos editados. `app/core/juizes.py:221,787,1343`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:241,354,407`.

### Resolução por bloco

| Bloco | Lado e motivo |
|---|---|
| 1. Janela e carga da presença | **Fusão.** Entraram a janela de três dias, as meias-noites locais e a carga do painel da EXPIRACAO. A janela aceita o dia civil fornecido por `main`. `app/ponto/turnos.py:2209–2242` |
| 2. `_turno_aberto_calc` | **Fusão.** Ficou o `hoje` obrigatório de `main`. Entraram os limites por instante e o encaminhamento de `presenca`. `app/ponto/turnos.py:2245–2260` |
| 3. `_turno_aberto_puro`, janela e corte | **Fusão.** O miolo recebe o `hoje` calculado na entrada, usa a janela da EXPIRACAO e conserva o corte estrito `timestamp < ate` da sequência. `app/ponto/turnos.py:2263–2283,2461–2463` |
| 4. `_turno_aberto_puro`, veredito | **EXPIRACAO sobre o pareamento de `main`.** A ata alimenta um pareamento, que chega a `turno_aberto_vivo`. A saída solta no HF noturno exato encerra apenas a presença. A atribuição histórica conserva `t < hf`. `app/ponto/turnos.py:308,1971–2001,2309–2329` |
| 5. `turno_aberto_de` | **Fusão.** Ficou o argumento `hoje=` de `main`, usado por `folha_manda`. Entraram a consulta de desligamento e o modo presença. `app/ponto/turnos.py:2332–2351`, `app/relatorios/cartao_pela_celula.py:447–452` |
| 6. `turnos_abertos_de`, candidatos e células | **EXPIRACAO.** O lote aceita células e batidas fornecidas, conserva a resposta `None` para desligados e agrupa as células por colaborador. `app/ponto/turnos.py:2354,2378–2416` |
| 7. `turnos_abertos_de`, veredito em lote | **Fusão.** Entraram os limites civis da EXPIRACAO para cargas próprias e fornecidas. Ficaram a porta do vínculo e o repasse de `hoje` ao mesmo miolo usado pela consulta singular. `app/ponto/turnos.py:2424–2451` |
| Censo de dia em `test_medida_turno_do_par` | **Fusão.** Entrou `janela_do_turno_aberto`, onde ficou a derivação civil. Saiu a entrada do painel, que passou a consultar essa janela. Ficaram as classificações de `main`. `app/core/tests/test_medida_turno_do_par.py:355,397–404,454,466`, `app/core/services/painel_op.py:51–54` |

A pergunta por dia descontada a sobra conserva o juiz de `main`, chamado pela publicação do espelho e pelo fechamento mensal. A pergunta por presença agora passa pelas portas singular e plural da mesma autoridade. `app/ponto/juiz_dia_aberto.py:12–23`, `app/ponto/services/espelho.py:356–360`, `app/ponto/services/fechamento.py:1240–1241`, `app/ponto/turnos.py:2351,2449–2450`.

### Quem mais lê

| Teste | Leitura | [nao verificado]
|---|---|
| `test_contract_juiz_expiracao` | Varre a fonte por AST e protege `expiracao_da_aberta` contra cópias da regra de prazo. `app/ponto/tests/test_contract_juiz_expiracao.py:9,164–182` |
| `test_expiracao_aberta_leitores` | Exercita as portas singular e plural, incluindo lote próprio e fornecido. Cobre o dashboard, o supervisor, a TV, o painel operacional, o situacional e a tela de abertos. Também confere a borda histórica no HF. `app/core/tests/test_expiracao_aberta_leitores.py:45,68,135–169,171–177,194–257,259–280` |
| `test_medida_turno_do_par` | Lê a árvore por AST e confere a classificação da janela civil e a saída do painel da lista. `app/core/tests/test_medida_turno_do_par.py:466,510–515,652–654` |
| `test_tempo_aberto_pelo_juiz` | Usa a entrada retornada pela porta singular como referência para o tempo exibido no dashboard. `app/core/tests/test_tempo_aberto_pelo_juiz.py:103–141`, `app/core/views.py:117–133,1147–1148` |
| RAZAO-DA-SOBRA | O C11 dobra `turno_aberto_de` nos casos de calendário/PDF e exercita, com código real, a carga histórica preservada. O selo do gravado vigia `turnos_abertos_de` como fonte de reapuração nos leitores mensais. A regressão da rescisão observa `hoje` chegando a `_turno_aberto_calc` e `_turno_aberto_puro` e verifica a virada da meia-noite. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:119–166,275,402,429,543`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:37,48–53,68`, `app/folha/tests/test_rescisao.py:407–444` |

### Verificação e RED-CERTO

- O compilador de `py_compile` passou nos dois arquivos. Executei a lógica do módulo com a escrita interceptada para cumprir a proibição de `.pyc`. Os 62 testes estruturais passaram com `SimpleTestCase` substituído por `unittest.TestCase`. No recorte da RAZAO executado em memória, 57 passaram e dois pararam por falta de `django.template`. A suíte Django e a certificação seguem **[nao verificado]**. `app/ponto/turnos.py:2209`, `app/core/tests/test_medida_turno_do_par.py:652`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:739,749`.
- **Mutantes observados em memória.** Desligar a guarda de presença deixa a saída solta viva no HF exato. Trocar `< hf` por `<= hf` move para a véspera a entrada histórica no HF. Ignorar o `hoje` injetado inclui a batida após a meia-noite. Reintroduzir uma cópia de `dt_fim_previsto + 4h` derruba o selo AST. Omitir `janela_do_turno_aberto` de `CLASSIFICAR` derruba a catraca. `app/ponto/turnos.py:308,2254,2318–2328`, `app/folha/tests/test_rescisao.py:433–444`, `app/ponto/tests/test_contract_juiz_expiracao.py:164–166`, `app/core/tests/test_medida_turno_do_par.py:466,652–654`.
- **Mutantes de integração para o Code conferir.** Voltar os leitores ao estoque ou ao pré-filtro de 24/26 h perde a jornada de 27/30 h. Retirar a guarda de desligamento inclui o desligado. Retirar os insumos fornecidos provoca uma segunda carga. Incluir a meia-noite final no lote admite a batida do dia seguinte. Usar a última `E` para exibir o tempo troca a entrada do turno pela marca do intervalo. Remover a entrada futura da carga de exibição ou contá-la como atividade civil derruba o caso do painel. A execução desses mutantes na suíte Django está **[nao verificado]**. `app/core/tests/test_expiracao_aberta_leitores.py:30–80,157–185,239–280`, `app/core/tests/test_tempo_aberto_pelo_juiz.py:103–129`.

## 06/12 12:05 · sessao dca05ff25894 · PACOTE-0612-1205 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: conferir o diff da c82 e acertar a referência e o registro da fila 1210 | onde: app/docs/RELATO.md:417, app/docs/BACKLOG.md:1981
leis lidas: LEI-AKITA 2, 7 e 9 (CLAUDE.md:14, CLAUDE.md:26, CLAUDE.md:31), PARADAS 3, 4 e 5 (CLAUDE.md:174, .claude/skills/paradas-e-avais/SKILL.md:20, .claude/skills/paradas-e-avais/SKILL.md:35), DINHEIRO 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20), ORDEM VIVA (.claude/skills/fila-e-dossie/SKILL.md:25) e precedência do corte mais novo no caso documentado (app/docs/PISTA.md:10).
item 1: executa -- como aval nominal do Ronald para `9ceb99b3a334`, tree do commit `50873b65d`. O c2z12 **APROVA** o merge-tree `c9a599852`, com zero diferenças fora de `app/docs/` e digest conferido. A soltura automática esbarrou na falta de `OBRA:` nos commits. O DESENHO cabe ao Ronald. Nesta cópia, o leitor recusa a linha do topo porque a referência ao laudo em `logs/` está indisponível. Soltura efetiva [nao verificado] (ui_arvore.txt:1, ui_laudo_c2z12.md:1, app/docs/RELATO.md:2, app/docs/RELATO.md:8, bin/disjuntor.py:804).
item 2: executa -- como aval nominal do Ronald para `d55026ffb088`, tree de `22ebe5c66` e a mesma que o c8 **APROVA**. O c8 implementa a opção (c), com a borda do `hf` só na presença. A reprovação era do c6. Nesta cópia, a linha do topo também referencia um laudo indisponível em `logs/`. Soltura efetiva [nao verificado] (exp_arvore.txt:1, exp_laudo_c8.md:1, app/docs/PROMPTS.md:3570, app/docs/RELATO.md:3, app/docs/RELATO.md:433, bin/disjuntor.py:804).
item 3: executa -- como decisão técnica de construção. O c31 pede cura do recálculo barrado na regen sob `atomic` externo, com cobrança viva e competência 09 na GUARDA. O desenho das 12:08 atende ao objetivo no papel: outbox durável processa fora do `atomic` da regen, veto deixa trilha e a trava de Empresa fica fora de toda regen. O item 2 trata de quem decide a reescrita, matéria da PARADA 3 já respondida pelo aval 0020: a porta perde o pré-filtro e o juiz único decide. O c31 também cobra RED com banco, hash PRE/POS e reversão da 09, e anota `quem-mais-le` da cobertura. Implementação, inteira verde e opus final NOVO dessa cura [nao verificado] (e4b_laudo_c31.md:3, app/docs/RELATO.md:1, app/docs/RELATO.md:23, app/docs/PROMPTS.md:3559).
item 4: nao executa -- `a4f99a66f` é o commit, com tree `a08274f10`, reprovada pelo c82. O laudo aponta regras antigas que **sobraram** em export/retenção do fechamento. O DESENHO autoriza K9, cartório e supra_juiz pelo T4.2 e manda export e fechamento para a fatia 3. O diff integral da c82 está [nao verificado]. Se incluir alteração de export, o pouso viola o aval. O RELATO registra a repetição da prova na c82, com zero escrita em fechada, o que não comprova a lista de arquivos (beco_laudo_c82.md:4, app/docs/RELATO.md:4, app/docs/RELATO.md:408, app/docs/RELATO.md:417, app/docs/BACKLOG.md:1529).
item 5: executa -- fechar sem pouso é coerente com o c1. O diff reprovado introduz veto de B3 em mão dupla, que já passa com aviso no código da cópia. A obra já consta como fechada sem pouso (delta_laudo_c1.md:1, bin/disjuntor.py:2163, app/docs/BACKLOG.md:1520).
item 6: nao executa -- há contradição nas referências. O 1210 diz que a 1155 segue valendo, embora o 1205 a tenha substituído inteira, e aponta para a 0145, já substituída pela 1200 e registrada como superada pela 1205. O 1210 é a instrução mais nova para a fila, seguindo o precedente escrito de “mais novo vence”. Uma regra geral fora do caso documentado em PISTA está [nao verificado]. A fila literal tem o mesmo conteúdo nos dois avais, salvo o ID. Na cópia, o marcador e as RAIAS ainda são 1205. Todas as obras nomeadas têm registro, incluindo BECO como `O66` e ACORDA F2 na linha de `ACORDA-NA-PORTA`. Faltam as entradas de ordem `ORDEM-VIVA-0612-1200` e `ORDEM-VIVA-0612-1210`. O hook exige a entrada no bloco OBRAS para aceitar o marcador (aval_1210.txt:1, app/docs/PROMPTS.md:3573, app/docs/PROMPTS.md:3574, app/docs/PISTA.md:12, app/docs/BACKLOG.md:8, app/docs/BACKLOG.md:716, app/docs/BACKLOG.md:1528, app/docs/BACKLOG.md:1981, app/docs/BACKLOG.md:2474, app/docs/BACKLOG.md:2840, bin/hook_stop_fila1.py:265).
item 7: nao executa -- as referências a acertar são a atribuição da tree `9ceb99b3a334` ao laudo da UI, o uso de `a4f99a66f` como tree do BECO e a cadeia 1155/0145 do 1210. O c31 às 03:48 confere. O `~03:50` é o registro do handback, e o RELATO já aponta o c41 das 08:06 como reprovação posterior pelo mesmo problema. A EXPIRAÇÃO bate em laudo e tree. A cópia não contém `.git` para confirmar o hash ou repetir os diffs [nao verificado] (app/docs/RELATO.md:2, app/docs/RELATO.md:417, app/docs/RELATO.md:484, app/docs/RELATO.md:563, e4b_laudo_c31.md:2, exp_arvore.txt:1, exp_laudo_c8.md:1, aval_1210.txt:1).

## 06/12 11:31 · sessao 9fcd4adc8985 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: consolidar 26 candidatos de dispensa e 0 escritas genericas no recorte 09–10 | onde: app/ponto/services/cartorio.py:1488

leis lidas:

- **T4.2 / O66.** `fora_na_borda` e `pos_demissao_cura` dispensam a falta de batida. `pos_demissao_dp` mantém a falta exigível. O cartório passa essa decisão ao classificador. `FURO_COM_COBRANCA_MORTA` e `FURO_SEM_COBRANCA` são protestos que cobram. `FURO_PRE_ADOCAO` é isento. `app/escala/services/leitor_celula.py:15–31`, `app/ponto/services/cartorio.py:1586–1597`, `app/ponto/services/furos_sem_cobranca.py:35`, `app/ponto/supra_juiz.py:47–49`.
- **K9 / L-092 / REGEN.** K9 fecha por TXT vigente válido ou holerite do colaborador em lote publicado. Para as classes fora do vínculo, os dois ramos do cartório dão `continue` antes da lavra. **0 das mudanças listadas chega à escrita pelo caminho genérico**, inclusive na entrada de uma única célula, que também pula o carimbo de precedência após o veto. A guarda é específica desse recorte. A porta formal `regenerar_em_exportada` abre a guarda de regeneração com `apesar_da_lavra=motivo`. `app/folha/export.py:693–733`, `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1487–1489`, `:2197–2209`, `app/docs/LEIS.md:125`, `app/ponto/portas/regen_exportada.py:117–123`, `:180–191`. Identidade Git da cópia com `a4f99a66f` [nao verificado].

Pareei **1.470/1.470** chaves em 2026-09 e **345/345** em 2026-10, com **0 duplicatas e 0 chaves exclusivas** em cada competência. Todas as tuplas mudam porque `fato` sai de `-` em todo o recorte. O delta bruto de veredito é **187 `- → nunca_bateu`**, todos partindo de `SEM_RESPOSTA`. O total de 450 fora deste recorte [nao verificado]. As referências aos anexos numeram as linhas `CEL` a partir de 1. `main.cel:1–1815`, `obra.cel:1–1815`.

| `(veredito, protesto, fato)` main → obra | 2026-09 | 2026-10 |
|---|---:|---:|
| `(-, SEM_RESPOSTA, -) → (nunca_bateu, K9_FECHADA, fora_na_borda)` | 2 | 0 |
| `(-, SEM_RESPOSTA, -) → (nunca_bateu, K9_FECHADA, pos_demissao_cura)` | 185 | 0 |
| `(concorde, SEM_PROTESTO, -) → (concorde, SEM_PROTESTO, dentro)` | 98 | 52 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, fora_na_borda)` | 110 | 59 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, pos_demissao_cura)` | 947 | 201 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, pos_demissao_dp)` | 93 | 18 |
| `(fato_em_ausencia, FATO_EM_AUSENCIA, -) → (fato_em_ausencia, FATO_EM_AUSENCIA, dentro)` | 2 | 0 |
| `(fato_sem_previsao, FATO_SEM_PREVISAO, -) → (fato_sem_previsao, FATO_SEM_PREVISAO, dentro)` | 5 | 0 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, fora_na_borda)` | 16 | 9 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, pos_demissao_cura)` | 0 | 1 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, pos_demissao_dp)` | 3 | 0 |
| `(furo, FURO_PARCIAL, -) → (furo, FURO_PARCIAL, dentro)` | 3 | 1 |
| `(furo, BATIDA_ORFA_FORA_TOLERANCIA+FURO_PARCIAL, -) → (furo, BATIDA_ORFA_FORA_TOLERANCIA+FURO_PARCIAL, dentro)` | 0 | 1 |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -) → (indefinida, K9_FECHADA, fora_na_borda)` | 5 | 2 |
| `(indefinida, PARCIAL_SEM_PERIODO, -) → (indefinida, PARCIAL_SEM_PERIODO, dentro)` | 1 | 0 |
| `(justificado, ADMIN, -) → (justificado, ADMIN, dentro)` | 0 | 1 |
| **Total pareado** (`main.cel:1–1815`, `obra.cel:1–1815`) | **1.470** | **345** |

**Correção dos 47 para 09–10.** São **26 candidatos de dispensa pela regra**: `FURO_COM_COBRANCA_MORTA` **25 na borda + 1 pós-demissão cura** (16 em setembro e 10 em outubro), `FURO_PRE_ADOCAO` **0**, `FURO_SEM_COBRANCA` **0**, `furo → concorde` **0 observado**. Há **29** trocas brutas de protesto de cobrança para `K9_FECHADA`, incluindo **3** `pos_demissao_dp`, em que a falta continua exigível. Os outros **7** `K9_FECHADA` com protesto anterior `PREVISTO_COM_DIA_INDEFINIDO` são de cadastro e mantêm `indefinida` no anexo. O veredito que sairia de um rejulgamento sem K9 [nao verificado]. `main.cel:1–1815`, `obra.cel:1–1815`, `app/escala/services/leitor_celula.py:22–27`, `app/ponto/supra_juiz.py:38–49`, `:350–388`.

**Células com troca de protesto de cobrança.** Em cada linha, `n` referencia `main.cel:n` e `obra.cel:n`. Todas têm `furo` antes e depois, com `FURO_COM_COBRANCA_MORTA → K9_FECHADA`. A lista mostra a transição de `fato`.

```text
2 2026-09 403 2026-09-10 - → fora_na_borda       n=281
2 2026-09 430 2026-09-09 - → fora_na_borda       n=323
2 2026-09 460 2026-09-10 - → fora_na_borda       n=369
2 2026-09 492 2026-09-09 - → fora_na_borda       n=411
2 2026-09 555 2026-09-10 - → fora_na_borda       n=472
2 2026-09 651 2026-09-06 - → fora_na_borda       n=641
2 2026-09 659 2026-09-09 - → fora_na_borda       n=656
2 2026-09 669 2026-09-20 - → fora_na_borda       n=668
2 2026-09 703 2026-09-01 - → fora_na_borda       n=669
2 2026-09 906 2026-09-18 - → fora_na_borda       n=1137
3 2026-09 91  2026-09-13 - → fora_na_borda       n=1483
3 2026-09 122 2026-08-26 - → fora_na_borda       n=1491
3 2026-09 515 2026-08-22 - → fora_na_borda       n=1591
3 2026-09 515 2026-08-24 - → fora_na_borda       n=1593
3 2026-09 515 2026-08-26 - → fora_na_borda       n=1595
3 2026-09 515 2026-08-28 - → fora_na_borda       n=1597
4 2026-09 510 2026-08-28 - → pos_demissao_dp    n=1792
4 2026-09 510 2026-09-15 - → pos_demissao_dp    n=1810
4 2026-09 510 2026-09-16 - → pos_demissao_dp    n=1811
2 2026-10 228 2026-10-15 - → fora_na_borda       n=1198
2 2026-10 325 2026-10-15 - → fora_na_borda       n=1204
2 2026-10 370 2026-10-19 - → fora_na_borda       n=1230
2 2026-10 576 2026-10-13 - → fora_na_borda       n=1265
2 2026-10 863 2026-10-16 - → fora_na_borda       n=1333
2 2026-10 951 2026-10-17 - → fora_na_borda       n=1388
2 2026-10 970 2026-10-18 - → fora_na_borda       n=1411
2 2026-10 970 2026-10-20 - → pos_demissao_cura  n=1413
3 2026-10 643 2026-10-09 - → fora_na_borda       n=1694
3 2026-10 946 2026-10-10 - → fora_na_borda       n=1742
```

## 06/12 11:30 · sessao b8ef8ed9d322 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado | proximo: corrigir o censo de 08 no laudo | onde: obra.cel:966  
leis lidas: K9/K6, L-052, L-092, REGEN-EM-EXPORTADA e T4.2-RETENCAO-LE-O-PROTESTO. `app/folha/export.py:702`, `app/docs/LEIS.md:93`, `app/docs/LEIS.md:125`, `app/ponto/portas/regen_exportada.py:93`, `app/ponto/supra_juiz.py:29`.

Pareamento de **2026-08** por `(emp, comp, colab, dia)` **1.009/1.009**, sem duplicatas nem chaves órfãs. As 1.009 tuplas mudam, incluindo 143 cujo único delta é `fato: - → dentro`. O artefato `SEM_RESPOSTA → nunca_bateu` soma **263** em 08. `main.cel:1–1009`, `obra.cel:1–1009`.  
**31 candidatas nas quatro classes pedidas, frente às 47 do laudo.** São **17 `FURO_COM_COBRANCA_MORTA`** (7 `fora_na_borda`, 10 `pos_demissao_dp`), **12 `FURO_PRE_ADOCAO`** e **2 `FURO_SEM_COBRANCA`** (todas `fora_na_borda`), **0 `furo → concorde`** e **0 candidatas `pos_demissao_cura`**. A regra de vínculo dispensa falta de batida em 21 dessas chaves, e pré-adoção já isenta de cobrança. Os 10 casos `pos_demissao_dp` ficam depois do corte de data do informativo de rescisão. O resultado de um rejulgamento sem a K9 e a exibição efetiva ao DP são [nao verificado]. `main.cel:1–1009`, `obra.cel:1–1009`, `app/escala/services/leitor_celula.py:21–27`, `app/ponto/services/furos_sem_cobranca.py:35`, `app/ponto/supra_juiz.py:47–49`, `app/folha/export.py:1374–1385`.  
**0 dessas mudanças são gravadas pelo caminho genérico do Cartório.** K9 consulta a competência da célula, fechada por exportação vigente ou holerite publicado do próprio colaborador. Para `fora_vinculo`, o `continue` vem antes da lavra, tanto no ramo sem adesão quanto no principal. `K9_FECHADA` é a marca do bloqueio no anexo. A retificação de exportada segue pela porta REGEN. Execução em produção [nao verificado]. `app/folha/export.py:693–733`, `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1486–1489`, `:1986–2014`, `app/ponto/portas/regen_exportada.py:113–123`, `:180–191`.

| Comp. | Tupla main → obra (`veredito, protesto, fato`) | N | Exemplo nos dois anexos |
|---|---|---:|---|
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, fora_na_borda` | 311 | `main.cel:1`, `obra.cel:1` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, pos_demissao_cura` | 179 | `main.cel:65`, `obra.cel:65` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, pos_demissao_dp` | 66 | `main.cel:607`, `obra.cel:607` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, SEM_PROTESTO, dentro` | 137 | `main.cel:2`, `obra.cel:2` |
| 2026-08 | `-, SEM_RESPOSTA, - → nunca_bateu, K9_FECHADA, pos_demissao_cura` | 258 | `main.cel:79`, `obra.cel:79` |
| 2026-08 | `-, SEM_RESPOSTA, - → nunca_bateu, K9_FECHADA, fora_na_borda` | 5 | `main.cel:159`, `obra.cel:159` |
| 2026-08 | `furo, FURO_COM_COBRANCA_MORTA, - → furo, K9_FECHADA, fora_na_borda` | 7 | `main.cel:64`, `obra.cel:64` |
| 2026-08 | `furo, FURO_COM_COBRANCA_MORTA, - → furo, K9_FECHADA, pos_demissao_dp` | 10 | `main.cel:966`, `obra.cel:966` |
| 2026-08 | `furo, FURO_PRE_ADOCAO, - → furo, K9_FECHADA, fora_na_borda` | 12 | `main.cel:635`, `obra.cel:635` |
| 2026-08 | `furo, FURO_SEM_COBRANCA, - → furo, K9_FECHADA, fora_na_borda` | 2 | `main.cel:169`, `obra.cel:169` |
| 2026-08 | `furo, FURO_PARCIAL, - → furo, FURO_PARCIAL, dentro` | 1 | `main.cel:902`, `obra.cel:902` |
| 2026-08 | `indefinida, PREVISTO_COM_DIA_INDEFINIDO, - → indefinida, K9_FECHADA, fora_na_borda` | 10 | `main.cel:38`, `obra.cel:38` |
| 2026-08 | `indefinida, PREVISTO_COM_DIA_INDEFINIDO, - → indefinida, PREVISTO_COM_DIA_INDEFINIDO, dentro` | 3 | `main.cel:596`, `obra.cel:596` |
| 2026-08 | `fato_sem_previsao, FATO_SEM_PREVISAO, - → fato_sem_previsao, K9_FECHADA, fora_na_borda` | 1 | `main.cel:911`, `obra.cel:911` |
| 2026-08 | `faltou, ADMIN, - → faltou, ADMIN, dentro` | 2 | `main.cel:873`, `obra.cel:873` |
| 2026-08 | `trabalhou, ADMIN, - → trabalhou, K9_FECHADA, pos_demissao_dp` | 5 | `main.cel:979`, `obra.cel:979` |

**31 candidatas por chave.** Em todas, o veredito é `furo → furo` e o fato é `- →` a classe indicada na última coluna. `main.cel:64–981`, `obra.cel:64–981`.
```text
2 2026-08 223 2026-08-06 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:64 obra.cel:64
2 2026-08 448 2026-08-07 FURO_SEM_COBRANCA       → K9_FECHADA fora_na_borda    main.cel:169 obra.cel:169
2 2026-08 630 2026-08-05 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:312 obra.cel:312
2 2026-08 728 2026-08-08 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:375 obra.cel:375
2 2026-08 831 2026-08-17 FURO_SEM_COBRANCA       → K9_FECHADA fora_na_borda    main.cel:581 obra.cel:581
2 2026-08 858 2026-08-20 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:629 obra.cel:629
2 2026-08 866 2026-07-23 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:635 obra.cel:635
2 2026-08 866 2026-08-04 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:647 obra.cel:647
2 2026-08 891 2026-07-21 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:833 obra.cel:833
2 2026-08 891 2026-07-23 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:835 obra.cel:835
2 2026-08 891 2026-07-25 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:837 obra.cel:837
2 2026-08 891 2026-07-27 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:839 obra.cel:839
2 2026-08 891 2026-07-29 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:841 obra.cel:841
2 2026-08 891 2026-07-31 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:843 obra.cel:843
2 2026-08 891 2026-08-02 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:845 obra.cel:845
2 2026-08 891 2026-08-04 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:847 obra.cel:847
2 2026-08 891 2026-08-06 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:849 obra.cel:849
2 2026-08 891 2026-08-08 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:851 obra.cel:851
2 2026-08 891 2026-08-10 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:853 obra.cel:853
3 2026-08 172 2026-08-12 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:892 obra.cel:892
4 2026-08 31  2026-08-19 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:933 obra.cel:933
4 2026-08 510 2026-07-21 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:966 obra.cel:966
4 2026-08 510 2026-07-22 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:967 obra.cel:967
4 2026-08 510 2026-07-23 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:968 obra.cel:968
4 2026-08 510 2026-07-24 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:969 obra.cel:969
4 2026-08 510 2026-07-27 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:972 obra.cel:972
4 2026-08 510 2026-07-28 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:973 obra.cel:973
4 2026-08 510 2026-07-29 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:974 obra.cel:974
4 2026-08 510 2026-07-30 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:975 obra.cel:975
4 2026-08 510 2026-07-31 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:976 obra.cel:976
4 2026-08 510 2026-08-05 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:981 obra.cel:981
```

## 06/12 11:25 · sessao 0078d4ba0cd3 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: completar o anexo raspado a partir da linha cortada | onde: obra.wrapper:964

leis lidas: K9 fecha a célula por TXT vigente da empresa ou holerite publicado do colaborador (`app/folha/export.py:693–699`, `:722–733`). A L-092 registra a proteção do gravado e a porta REGEN. A L-113 altera a regra de recálculo (`app/docs/LEIS.md:125`, `:155`).

| Tupla `(veredito, protesto, fato)` main → obra | 2026-08 | 2026-09 | 2026-10 |
|---|---:|---:|---:|
| `(concorde, SEM_PROTESTO, -)` → `(concorde, SEM_PROTESTO, dentro)` | 98 | 16 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, fora_na_borda)` | 275 | 16 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, pos_demissao_cura)` | 170 | 58 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, pos_demissao_dp)` | 19 | 0 | — |
| `(-, SEM_RESPOSTA, -)` → `(nunca_bateu, K9_FECHADA, fora_na_borda)` | 5 | 0 | — |
| `(-, SEM_RESPOSTA, -)` → `(nunca_bateu, K9_FECHADA, pos_demissao_cura)` | 258 | 13 | — |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -)` → `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, dentro)` | 1 | 0 | — |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -)` → `(indefinida, K9_FECHADA, fora_na_borda)` | 9 | 0 | — |
| `(furo, FURO_COM_COBRANCA_MORTA, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 5 | 0 | — |
| `(furo, FURO_PRE_ADOCAO, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 12 | 0 | — |
| `(furo, FURO_SEM_COBRANCA, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 2 | 0 | — |
| **Chaves pareadas / universo declarado** | **854 / 1.009** | **103 / 1.470** | **0 / 345** |

Contagens só das linhas completas pareadas por `(emp, comp, colab, dia)`. O zero vale para o trecho pareado. `—` indica [nao verificado]. Das 450 mudanças brutas informadas, o trecho confirma 276 saídas de `SEM_RESPOSTA` para `nunca_bateu`. As 174 restantes ficam [nao verificado]. `main.wrapper:7–1239`, `:3281–3286` · `obra.wrapper:7–964`.

**DP.** O trecho confirma **19 candidatos** nas classes pedidas, todos `fora_na_borda`: 5 `FURO_COM_COBRANCA_MORTA`, 12 `FURO_PRE_ADOCAO` e 2 `FURO_SEM_COBRANCA`. Foram observados 0 `furo → concorde` e 0 candidatos `pos_demissao_cura` nesse trecho. O total de **47** do laudo fica [nao verificado]. Os 9 `indefinida → indefinida` com troca de protesto são casos de cadastro. `obra.wrapper:44–859` · `app/escala/services/leitor_celula.py:25–27` · `app/ponto/supra_juiz.py:347–385`.

**Escrita genérica.** **0 para as células fechadas que o Cartório classifica fora do vínculo**, inclusive com `forcar=True`. A guarda roda com a ata do ato, antes da lavra, tanto no ramo sem adesão quanto no normal, e o contador da guarda também impede a escrita de precedência. Isso cobre `fora_na_borda` e `pos_demissao_cura`; células `dentro` seguem pelo julgamento normal. A retificação da exportada passa pela REGEN com motivo explícito. `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1483–1489`, `:2208–2210` · `app/escala/services/leitor_celula.py:15–27` · `app/ponto/portas/regen_exportada.py:117–123`, `:180–191`.

**Células candidatas pareadas** — `emp comp colab dia antes→depois`. Em cada linha, `furo` permanece, o fato passa de `-` a `fora_na_borda` e a seta mostra o protesto. As referências são `main.wrapper` e `obra.wrapper`.

```text
2 2026-08 223 2026-08-06 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:70 obra.wrapper:70
2 2026-08 630 2026-08-05 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:441 obra.wrapper:318
2 2026-08 728 2026-08-08 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:520 obra.wrapper:381
2 2026-08 858 2026-08-20 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:898 obra.wrapper:635
2 2026-08 866 2026-08-04 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:916 obra.wrapper:653
2 2026-08 866 2026-07-23 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:904 obra.wrapper:641
2 2026-08 891 2026-07-21 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1102 obra.wrapper:839
2 2026-08 891 2026-07-23 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1104 obra.wrapper:841
2 2026-08 891 2026-07-25 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1106 obra.wrapper:843
2 2026-08 891 2026-07-27 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1108 obra.wrapper:845
2 2026-08 891 2026-07-29 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1110 obra.wrapper:847
2 2026-08 891 2026-07-31 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1112 obra.wrapper:849
2 2026-08 891 2026-08-02 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1114 obra.wrapper:851
2 2026-08 891 2026-08-04 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1116 obra.wrapper:853
2 2026-08 891 2026-08-06 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1118 obra.wrapper:855
2 2026-08 891 2026-08-08 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1120 obra.wrapper:857
2 2026-08 891 2026-08-10 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1122 obra.wrapper:859
2 2026-08 448 2026-08-07 FURO_SEM_COBRANCA→K9_FECHADA main.wrapper:246 obra.wrapper:175
2 2026-08 831 2026-08-17 FURO_SEM_COBRANCA→K9_FECHADA main.wrapper:850 obra.wrapper:587
```

## 06/12 10:35 · sessao c3de6969b5db · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os seis alvos com Django | onde: app/manage.py:11

leis lidas:

- O aval TRES-DA-MANHA-0612-0905, item 3, faz do T4.2 `_fora` o «juiz unico do “dia fora do vinculo”» e manda K9, dispensa O66 e supra perguntar a ele. A regra incorporada diz «a demissao manda, lida pelo juiz esta_desligado». Esse juiz lê a situação gravada. A data cadastrada, sozinha, deixa o colaborador ativo. `app/docs/PROMPTS.md:3570`, `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:524`, `app/colaboradores/services/desligamento.py:25`
- LEI-AKITA 2/5/9/11, GRADE-SEM-VÍNCULO (b), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO. `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`, `app/docs/PROMPTS.md:1437`, `app/docs/BACKLOG.md:733`, `app/docs/BACKLOG.md:734`

| RED da inteira_c81 | Falhava na base `219043aa4`? | Classe e cura |
|---|---|---|
| 1. E2 `test_demitido_na_vespera_sem_fato_nao_deve_nada` | **Não, no recorte.** A data bastava para a grade responder `fora_vinculo`. A tarefa devolvia `('fora_vinculo', (False, []))`. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/chamados/services/tarefa_do_dia.py:227` | **Mudança autorizada da premissa.** A fixture grava o desligamento efetivado. Continua exigindo `fora_vinculo`, sem dúvida e sem perguntas. `app/chamados/tests/test_e2_tarefa_do_dia.py:559` |
| 2. HX `test_fora_vinculo_nao_e_nao_sei` | **Não, no recorte.** O leitor antigo devolvia `('fora_vinculo', [])` com a data da fixture. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/chamados/services/declaracao_texto.py:104` | **Mudança autorizada da premissa.** A fixture grava a situação `desligado`. O selo continua distinguindo `fora_vinculo` de `sem_celula`. `app/chamados/tests/test_hx_ata_nao_sabe.py:71` |
| 3. Grade alimentada | **Não, no recorte.** A grade da base devolvia `['fora_vinculo', 'fora_vinculo', 'trabalho']`. `219043aa4:app/escala/services/leitor_celula.py:470` | **Mudança autorizada da premissa.** A fixture passa de ativo com data cadastrada a desligado. Continuam valendo a sequência, a igualdade entre as duas leituras e a ausência de consultas a célula e escala no caminho alimentado. `app/escala/tests/test_grade_alimentada.py:20`, `app/escala/tests/test_grade_alimentada.py:45` |
| 4. FND `test_MORDE_dia_apos_a_demissao_nao_acusa` | **Não, no recorte.** E1 comparava só a data e suprimia `PREVISTO_COM_DIA_INDEFINIDO`. `219043aa4:app/ponto/supra_juiz.py:206` | **Mudança autorizada da premissa.** A fixture efetiva o desligamento e continua exigindo ausência da acusação. E1 lê a classe pós-demissão do T4.2. `app/ponto/tests/test_fnd_pergunta_a_juiza.py:233`, `app/ponto/supra_juiz.py:204` |
| 5. O48 `test_fora_do_vinculo_INTEIRO_e_RESPOSTA_zero_nunca_silencio` | **Não, no recorte que falhou.** A grade da base respondia `fora_vinculo` em toda a janela. O mensal exclui esses dias do filtro de silêncio e soma zero dias e zero minutos previstos. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/ponto/services/fechamento.py:1279` | **Mudança autorizada da premissa.** Fixei o desligamento no primeiro dia da janela, sem fato. Assim o colaborador pertence ao universo mensal e a janela inteira exercita `fora_vinculo`. As três asserções seguem intactas. `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:185`, `app/ponto/services/fechamento.py:550`, `app/escala/services/leitor_celula.py:60` |
| 6. O219 `test_a_regra_vem_do_helper_unico_e_nao_de_conta_propria` | **Não.** Executei o selo AST sobre o fonte da base. Os dois ramos chamavam `_regra_do_dia` em `regra=`. `219043aa4:app/ponto/services/cartorio.py:1332`, `219043aa4:app/ponto/services/cartorio.py:1479`, `app/ponto/tests/test_o219_versao_da_regra.py:234` | **Regressão da c81 no contrato AST.** O ramo normal volta a passar a chamada direta. Ata e impressão usam o mesmo cache por dia. O selo ficou intacto. `app/ponto/services/cartorio.py:1294`, `app/ponto/services/cartorio.py:1482`, `app/ponto/services/cartorio.py:1511` |

**Hunks.** Cinco fixtures registram a história do aval junto à mudança de cadastro. No Cartório, o único hunk de produção recoloca `_regra_do_dia(data)` na preparação da ata e em `regra=`. K9 e a dispensa O66 continuam lendo a mesma classe, assim como o supra. `app/chamados/tests/test_e2_tarefa_do_dia.py:561`, `app/chamados/tests/test_hx_ata_nao_sabe.py:72`, `app/escala/tests/test_grade_alimentada.py:20`, `app/ponto/tests/test_fnd_pergunta_a_juiza.py:234`, `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:194`, `app/ponto/services/cartorio.py:1482`, `app/ponto/services/cartorio.py:1487`, `app/ponto/services/cartorio.py:1511`, `app/ponto/supra_juiz.py:210`

**RED e mutantes.** Os seis REDs constam do anexo `falhas_c81.txt` fornecido. Os recortes em memória executaram os caminhos da base e da c81 com a premissa original, e os da cópia com a premissa corrigida. Forçar `esta_desligado` a falso no ramo pós-demissão fez os cinco recortes divergirem de novo e derrubou o selo de cura em aberta. Forçá-lo a verdadeiro derrubou o caso complementar do ativo com data cadastrada. No O219, repor a variável local `regra` e passá-la em `regra=` fez o selo falhar novamente com `ast.Name`. `app/escala/services/leitor_celula.py:45`, `app/chamados/tests/test_o66_classe_c_memoria.py:189`, `app/chamados/tests/test_o66_classe_c_memoria.py:295`, `app/ponto/tests/test_o219_versao_da_regra.py:234`

**Execução.** Os 15 testes O66 em memória passaram, inclusive o congelamento K9, e `git diff --check` passou. O comando dos seis alvos na cópia parou em `ModuleNotFoundError: django.core`, antes da coleta. Execução Django na base e na cópia, certificação do Code e do opus, DINHEIRO 1 e lista de candidatas fechadas ao pouso [nao verificado]. `app/chamados/tests/test_o66_classe_c_memoria.py:40`, `app/chamados/tests/test_o66_classe_c_memoria.py:379`, `app/manage.py:11`, `app/docs/PROMPTS.md:3570`

MSG:
```text
BECO-FIO-FECHADO-CELULA-ABERTA c82: alinhar as fixtures ao desligamento efetivado e restaurar o selo O219
LEI-AKITA: origem=app/ponto/services/cartorio.py:1482, testemunha=T4.2 em app/escala/services/leitor_celula.py:38 e helper de versão em app/ponto/services/cartorio.py:1294, RED=seis falhas do anexo falhas_c81.txt, quem-mais-le=K9 e O66 em app/ponto/services/cartorio.py:1487 / E1 em app/ponto/supra_juiz.py:210 / tarefa em app/chamados/services/tarefa_do_dia.py:696 / declaração em app/chamados/services/declaracao_texto.py:104 / folha em app/folha/export.py:338, juizes novos=0, padrao=juiz unico
```

## 06/12 10:28 · sessao 694cdc30e147 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar com Django e mypy e encaminhar ao Opus | onde: app/ponto/services/espelho.py:1306

leis lidas: LEI-AKITA, origem e RED primeiro (`CLAUDE.md:11`, `CLAUDE.md:22`), L-126 e rito RED-CERTO (`app/docs/LEIS.md:147`, `.claude/skills/codex-e-agentes/SKILL.md:21`), L-037 e L-038 (`app/docs/LEIS.md:85`, `app/docs/LEIS.md:86`) e Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

**Cura na origem, opção (a).** A c2z10 (`dfcc081aa`) tipou `resumo` como um dicionário de valores heterogêneos. Os casts dizem ao mypy que as três chaves usadas nas subtrações são numéricas. Uma anotação local `: float` sozinha ainda deixaria o lado direito com o tipo da união. O import local preserva o mesmo `cast`, que devolve o próprio valor, inclusive `None`. (`app/ponto/services/espelho.py:1282`, `app/ponto/services/espelho.py:1311`, `app/ponto/services/espelho.py:1322`, `/usr/lib/python3.12/typing.py:2154`)

A opção (b) faria os testes passarem ao fornecer o global em cada ambiente. Os dois carregadores compilam apenas as funções selecionadas, com os nomes fornecidos pelo chamador. O import local resolve a dependência no próprio corpo extraído e dispensa alterações nos carregadores. (`app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:228`, `app/ponto/tests/test_feriado_l097_c11.py:21`, `app/ponto/tests/test_feriado_l097_c11.py:236`)

**Hunk** — `app/ponto/services/espelho.py:1306`, `:1311` e `:1322`. A worktree tem só esse arquivo alterado e o HEAD segue em `d9f49781d`.

```diff
+    from typing import cast
+
-    total_noturnas = typing.cast(float, resumo['total_noturnas'])
-    noturnas_relogio = typing.cast(float, resumo['noturnas_relogio'])
+    total_noturnas = cast(float, resumo['total_noturnas'])
+    noturnas_relogio = cast(float, resumo['noturnas_relogio'])
-        resumo['saldo'] = typing.cast(float, resumo['total_trabalhadas']) - horas_previstas
+        resumo['saldo'] = cast(float, resumo['total_trabalhadas']) - horas_previstas
```

**RED** — `d9f49781d:app/ponto/services/espelho.py:1309` reproduziu `NameError: name 'typing' is not defined` nos dois carregadores.

**Mutante** — Recoloquei `typing.cast` em memória, um total de cada vez. `total_noturnas` e `noturnas_relogio` devolveram o `NameError` nos dois carregadores. `total_trabalhadas` devolveu o mesmo erro no ramo `periodo_exato` exercitado por RAZAO-DA-SOBRA. (`app/ponto/services/espelho.py:1311`, `app/ponto/services/espelho.py:1312`, `app/ponto/services/espelho.py:1322`)

**Prova na worktree**

- `test_feriado_l097_c11.py` — 9 passaram na execução direta. (`app/ponto/tests/test_feriado_l097_c11.py:236`)
- `test_razao_sobra_c11_sem_banco.py` — a execução direta encontrou 37 erros de dependência do Django. Com dublês em memória para os imports do ORM e o fuso, 31 de 33 passaram. Os dois de HTML ficaram bloqueados pela ausência de `django.template`. (`app/chamados/veredito_lavrado.py:90`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:718`)
- `test_pdf_nao_calcula.py` — a execução direta parou no import de `django.test`. Os cinco testes passaram com `unittest.TestCase` no lugar de `SimpleTestCase`, em memória. (`app/relatorios/tests/test_pdf_nao_calcula.py:28`, `app/relatorios/tests/test_pdf_nao_calcula.py:89`)
- O Python local também não tem mypy. O contrato de tipagem e a suite inteira com o ambiente oficial ficam [nao verificado] para o Code. (`app/requirements.txt:36`, `app/core/tests/test_contract_mypy.py:19`)

MSG:
```text
UI-RESCISAO c2z12 — resolver os casts no corpo do espelho

LEI-AKITA: origem=app/ponto/services/espelho.py:1306, testemunha=app/ponto/services/espelho.py:464, RED=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:228 e app/ponto/tests/test_feriado_l097_c11.py:273, quem-mais-le=app/ponto/views.py:162 e app/api/views.py:1322 e app/relatorios/pdf_espelho.py:244, juizes novos=0, padrao=Single Source of Truth
```

## 06/12 09:59 · sessao 37c1536fec91 · UI-RESCISAO · construtor · origem=Code

RESUMO: verde 0 | proximo: certificação pelo Code e revisão pelo Opus | onde: app/relatorios/tests/test_pdf_nao_calcula.py:47
leis lidas: L-002 e L-126 (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:147`), O9 e a regra de encolhimento (`app/relatorios/tests/test_pdf_nao_calcula.py:4`, `app/relatorios/tests/test_pdf_nao_calcula.py:45`), RED-CERTO e os dois avais (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`).

**Hunk** — `app/relatorios/tests/test_pdf_nao_calcula.py:47` e `app/relatorios/tests/test_pdf_nao_calcula.py:55`

```diff
-    ('pdf_espelho.py', 'minutos_previstos_do_dia'): 1,
+# 06/12, UI-RESCISAO: o PDF passou a ler as horas previstas do resumo do espelho (espelho.py:1315 -> pdf_espelho.py:244). [nao verificado]
```

**RED (c2z9)** — Reproduzi `entrada PODRE na divida` para `pdf_espelho.py / minutos_previstos_do_dia`. A c2z9 já fazia o PDF ler o resumo do espelho, e a dívida ainda registrava a chamada removida. Com o hunk, os cinco casos do selo passaram em `unittest.TestCase`, usado no lugar de `SimpleTestCase` porque `django.test` estava indisponível no Python local. Suite integral [nao verificado]. `app/ponto/services/espelho.py:1315`, `app/relatorios/pdf_espelho.py:244`, `app/relatorios/tests/test_pdf_nao_calcula.py:89`, `app/relatorios/tests/test_pdf_nao_calcula.py:109`.

**Mutantes** — Recolocar a entrada em `DIVIDA` em memória reproduziu o RED. Restaurar em memória o import e a soma local com `minutos_previstos_do_dia` no PDF, com a dívida já reduzida, derrubou o selo com `CALCULO NOVO`. `app/relatorios/tests/test_pdf_nao_calcula.py:47`, `app/relatorios/tests/test_pdf_nao_calcula.py:96`, `app/relatorios/tests/test_pdf_nao_calcula.py:109`, `app/relatorios/pdf_espelho.py:247` na base `e97c187b4`.

**Diagrama** — O `ARQUITETURA.mmd` bate byte a byte com a saída do gerador em memória. Pode ficar como está. `app/docs/ARQUITETURA.mmd:1`, `app/core/management/commands/gerar_diagrama.py:911`.

MSG:
```text
UI-RESCISAO c2z10+c2z11 — tipar os totais do espelho, atualizar o mapa e reduzir a dívida do PDF
LEI-AKITA: origem=app/ponto/services/espelho.py:1282 e app/ponto/services/espelho.py:1315 e app/docs/MAPA.md:239, testemunha=app/relatorios/cartao_pela_celula.py:383 e app/relatorios/pdf_espelho.py:244 e app/core/management/commands/gerar_diagrama.py:841, RED=app/core/tests/test_contract_mypy.py:23 e app/core/tests/test_selo_diagrama_do_codigo.py:46 e app/core/tests/test_selo_diagrama_do_codigo.py:98 e app/relatorios/tests/test_pdf_nao_calcula.py:96 e app/relatorios/tests/test_pdf_nao_calcula.py:109, quem-mais-le=app/ponto/views.py:164 e app/api/views.py:1359, juizes novos=0, padrao=Single Source of Truth
```

## 06/12 09:55 · sessao eb9f6736d6d2 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a exclusão da entrada obsoleta do selo PDF | onde: app/relatorios/tests/test_pdf_nao_calcula.py:49

leis lidas: LEI-AKITA e escopo literal (`CLAUDE.md:8`, `CLAUDE.md:31`), L-126 (`app/docs/LEIS.md:147`), L-037 e L-038 (`app/docs/LEIS.md:85`), RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`) e padrão `fitness function / selo` (`app/docs/PLANO-PADROES.md:57`).

- **Tipagem.** `app/ponto/services/espelho.py:1282` tipa o resumo com números, indicadores, texto, listas de datas, relatos e `None`. `app/ponto/services/espelho.py:1342` tipa o dicionário que recebe os totais da folha. O RED da c2z9 foi o contrato acusar três erros em `app/core/tests/test_contract_mypy.py:23`. **Mutante:** retirar as duas anotações e restaurar a inferência da c2z9. A sintaxe e a publicação com insumos simulados passaram. Mypy [nao verificado].
- **Diagrama e mapa.** `app/docs/MAPA.md:239` passou de **198/173** para **200 portas / 175 sem trilha** pelas duas rotas POST da rescisão (`app/folha/urls.py:10`, `app/folha/urls.py:14`). `app/docs/ARQUITETURA.mmd:1` coincidiu byte a byte com a saída estática do gerador. Os dois REDs da c2z9 apontavam divergência do mapa (`app/core/tests/test_selo_diagrama_do_codigo.py:46`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`). **Mutante:** restaurar `198/173`, o que reproduziu ambas as falhas na checagem em memória com o censo de rotas calculado por diferença. Execução canônica com Django [nao verificado].
- **Dívida do PDF.** A chamada a `minutos_previstos_do_dia` caiu de **1 para 0** no PDF. O espelho publica as horas previstas em `app/ponto/services/espelho.py:1315` e o PDF lê o resumo em `app/relatorios/pdf_espelho.py:244`. O RED de `app/relatorios/tests/test_pdf_nao_calcula.py:109` é a entrada obsoleta da linha 49. A exclusão passou nos cinco casos em memória. **Mutante:** recolocar `('pdf_espelho.py', 'minutos_previstos_do_dia'): 1`, o que reproduziu o RED por entrada podre. A edição na cópia depende do aval porque o arquivo está fora da lista do brief (`CLAUDE.md:31`).

Recorte para a sessão (`bin/suite.sh:226`):

```sh
--only "core.tests.test_contract_mypy core.tests.test_selo_diagrama_do_codigo relatorios.tests.test_pdf_nao_calcula relatorios.tests.test_lavratura_parcial folha.tests.test_rescisao"
```

MSG:
```text
UI-RESCISAO c2z10 — tipar os totais do espelho e atualizar o mapa

LEI-AKITA: origem=app/ponto/services/espelho.py:1282 e app/docs/MAPA.md:239, testemunha=app/relatorios/cartao_pela_celula.py:383 e app/core/management/commands/gerar_diagrama.py:841, RED=app/core/tests/test_contract_mypy.py:23 e app/core/tests/test_selo_diagrama_do_codigo.py:46 e app/core/tests/test_selo_diagrama_do_codigo.py:98, quem-mais-le=app/ponto/views.py:164 e app/api/views.py:1359 e app/relatorios/pdf_espelho.py:244, juizes novos=0, padrao=fitness function / selo
```

## 06/12 09:42 · sessao 7119da5476bf · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c8 usa `Turno.data_turno` fornecido pelo pareador e o `hf` dos marcos já carregados. No ensaio em memória, o `hf` exato fechou a presença, e `hf ± 1s` e `hf ± 1µs` ficaram abertos no singular e em lote. [ponto/turnos.py:2325](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2325)

Os 54 testes estáticos passaram no recorte sem Django. `derivacoes_de_dia` voltou a **71**, e o registro por sítio ficou sem diferenças. O mutante que restaura `data_local(entrada)` volta a 72 e reintroduz o sítio. [r.md:11](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:11) [nao verificado]

O RED novo cobre a consulta no dia seguinte. Ele falha ao trocar `turno.data_turno` por `hoje` ou ao apagar o bloco de presença, pois a marca solta volta a aparecer como turno aberto. [ponto/tests/test_colabs_em_turno_stored.py:204](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_colabs_em_turno_stored.py:204)

O `r.md` reúne os rótulos `--only`, os mutantes e o bloco `MSG:` com a linha LEI-AKITA. Execução Django com banco e certificação pelo Code e pelo opus [nao verificado]. [r.md:15](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15)

## 06/12 09:34 · sessao 15c2298afe00 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a mesma sonda nas duas arvores e comparar o veredito por chave CEL | onde: app/docs/PROMPTS.md:3570

- **Fechamento nas duas pernas.** A c81 chama `folha.export.competencia_fechada_para_celula` com a competência do fim de `ponto.janelas.janela_atual` e o ID do colaborador. `fontes=True` devolve `exportacao`, `holerite` ou ambas. O relato registra que esse juiz já havia pousado em 24/10, por isso a sonda procura a mesma API na base. O código exato de `219043aa4` está [nao verificado]. Se a API divergir, a sonda registra `SEM-RESPOSTA` para as células afetadas. `app/ponto/services/cartorio.py:1216` · `app/ponto/janelas.py:72` · `app/folha/export.py:661` · `app/folha/export.py:702` · `app/docs/RELATO.md:10275`
- **Universo comum.** O recorte cadastral inclui toda `CelulaDia` anterior à admissão, no dia da demissão ou posterior a ela. Situação, batidas e ata ficam como insumos do julgamento. Na c81, a sonda observa a classe que `_fora` devolve ao próprio cartório com a ata da passagem. O mesmo juiz alimenta E1. O hash usa as chaves das células fechadas, inclusive as que tiverem erro de julgamento. `app/colaboradores/models.py:321` · `app/escala/models.py:1846` · `app/escala/services/leitor_celula.py:38` · `app/ponto/services/cartorio.py:1353` · `app/ponto/services/cartorio.py:1481` · `app/ponto/supra_juiz.py:155` · `app/ponto/supra_juiz.py:204`
- **Veredito.** A entrada pública é `cartorio.julgar_celula`, com `apply_=False` e `forcar=True`. A sonda observa o retorno da porta `veredito_que_a_lavra_escreve`, que incorpora a decisão do admin e o `cobrado` calculado pelo cartório. Quando K9 declara bloqueio, o veredito efetivo é o que a célula já guarda. No ramo sem adesão, o modo de leitura pode devolver apenas o contador. Esse caso sai como `SEM-RESPOSTA`. A medida cobre a passagem de leitura, e o fluxo aplicado pode ter outras passagens após reconciliar ou emitir. `app/ponto/services/cartorio.py:2163` · `app/ponto/services/cartorio.py:1227` · `app/ponto/services/cartorio.py:1371` · `app/ponto/services/cartorio.py:1601` · `app/ponto/services/cartorio.py:1631` · `app/ponto/portas/celula.py:1070` · `app/ponto/services/cartorio.py:1083` · `app/ponto/services/cartorio.py:1091`
- **Conferência do A/B.** Use o mesmo `md5` de `lavra_de_prod=OK` no terminal e confira o mesmo `universo_sha256`, `TOTAL` e contagens nas duas pernas. Nas linhas `CEL`, a chave está nos campos 2 a 5 e a troca de veredito está no campo 6. O relógio do juiz foi fixado no instante do aval para as duas pernas. O wrapper inicializa Django em `juliani`, importa a lavra na sombra antes da sonda e grava o `.out`. A transação `READ ONLY` cobre a sonda. Execução em sombra, lista de produção e DINHEIRO 1 estão [nao verificado]. `bin/sombra.sh:136` · `bin/sombra.sh:182` · `bin/sombra.sh:615` · `app/chamados/management/commands/medir_ramo_slot_celula.py:264` · `app/docs/PROMPTS.md:3570`

```python
# lista_fechadas.py — TRES-DA-MANHA-0612-0905, item 3 (app/docs/PROMPTS.md:3570).
# Entrada: tenant_command shell --schema=juliani, via bin/sombra.sh:615.
# O wrapper emite lavra_de_prod=OK antes do processo da sonda (bin/sombra.sh:164).
import io
import json
import logging
import sys
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from functools import lru_cache
from hashlib import sha256
from inspect import signature
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.db.models import F, Q
from freezegun import freeze_time

AGORA = datetime.fromisoformat("2026-12-06T09:05:00-03:00")
OPCOES = dict(agora=AGORA, apply_=False, forcar=True)
FONTES_K9 = ("exportacao", "holerite")
BLOQUEIO_K9 = "lavras_o66_bloqueadas_competencia_fechada"


class FimLeitura(Exception):
    pass


def json_estavel(valor):
    return json.dumps(valor, sort_keys=True, separators=(",", ":"))


def aceita(funcao, *args, **kwargs):
    if not callable(funcao):
        return False
    try:
        signature(funcao).bind(*args, **kwargs)
    except (TypeError, ValueError):
        return False
    return True


def consultar(funcao, *args, **kwargs):
    """Isola a falha SQL e conserva na saída só o tipo do erro."""
    tipos = set()
    saida, avisos = io.StringIO(), io.StringIO()

    def registrar(_logger, registro):
        if registro.exc_info and registro.exc_info[0] is not None:
            tipos.add(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            tipos.add("ErroRegistrado")

    resultado = None
    try:
        with transaction.atomic(), patch.object(logging.Logger, "callHandlers", registrar):
            with redirect_stdout(saida), redirect_stderr(avisos):
                resultado = funcao(*args, **kwargs)
    except Exception as exc:
        tipos.add(type(exc).__name__)
    if saida.getvalue() or avisos.getvalue():
        tipos.add("SaidaInterna")
    return resultado, sorted(tipos)


def observar_julgamento(julgar, cel, corpo, porta, fora, tipo_classe):
    # Observação de retorno do juiz real, como em
    # app/chamados/tests/test_cortes_f2_f9_m18.py:55.
    par = codigo_vinculo = None
    classe = "-"

    def observar(frame, evento, retorno):
        nonlocal par, codigo_vinculo, classe
        if evento != "return" or frame.f_back is None or frame.f_back.f_code is not corpo:
            return
        if frame.f_code is porta:
            par = retorno
        elif fora is not None and frame.f_code is fora and callable(retorno):
            codigo_vinculo = retorno.__code__
        elif frame.f_code is codigo_vinculo and isinstance(retorno, tipo_classe):
            classe = retorno.value

    anterior = sys.getprofile()
    sys.setprofile(observar)
    try:
        out = julgar(cel.colaborador, cel.data, **OPCOES)
    finally:
        sys.setprofile(anterior)

    if out is None:
        return "-", "-", classe, "cartorio_sem_retorno"
    if out.get(BLOQUEIO_K9):
        return cel.veredito or "sem_veredito", "K9_FECHADA", classe, None
    if par is None:
        motivo = "sem_adesao_sem_veredito_em_leitura" if out.get("nunca_bateu") else "sem_par_de_lavra"
        return "-", "-", classe, motivo

    veredito, via = par
    codigos = (out.get("cods") or {}).get(cel.data, ())
    motivo = "ADMIN" if via == "admin" else "+".join(sorted(set(codigos))) or "SEM_PROTESTO"
    return veredito or "sem_veredito", motivo, classe, None


def medir(banco, schema):
    from chamados.models import ChamadoColaborador
    from escala.models import CelulaDia
    from escala.services import leitor_celula
    from folha import export
    from ponto import janelas
    from ponto.portas import celula as porta_celula
    from ponto.services import cartorio

    def contagens():
        return {
            "CelulaDia": CelulaDia.objects.count(),
            "ata": CelulaDia.objects.filter(ata__isnull=False).exclude(ata=None).count(),
            "chamado": ChamadoColaborador.objects.count(),
        }

    janela = getattr(janelas, "janela_atual", None)
    fecha = getattr(export, "competencia_fechada_para_celula", None)
    julgar = getattr(cartorio, "julgar_celula", None)
    corpo = getattr(getattr(cartorio, "_julgar_colab_corpo", None), "__code__", None)
    porta = getattr(getattr(porta_celula, "veredito_que_a_lavra_escreve", None), "__code__", None)
    classe_tipo = getattr(leitor_celula, "ClasseVinculo", None)
    fora = getattr(getattr(leitor_celula, "_fora", None), "__code__", None) if classe_tipo else None

    tem_janela = aceita(janela, AGORA.date(), None)
    tem_fecha = aceita(fecha, 1, 11, 2026, colaborador_id=1, fontes=True)
    tem_julgar = aceita(julgar, None, AGORA.date(), **OPCOES) and corpo is not None
    arvore = "obra" if fora is not None else "base"
    print(
        f"API {arvore}: "
        f"{'ponto.janelas.janela_atual' if tem_janela else 'janela_indisponivel'} "
        f"{'folha.export.competencia_fechada_para_celula(fontes=True)' if tem_fecha else 'fechamento_indisponivel'} "
        f"{'cartorio.julgar_celula(apply_=False,forcar=True)' if tem_julgar else 'cartorio_indisponivel'} "
        f"{'porta.veredito_que_a_lavra_escreve' if porta else 'par_de_lavra_indisponivel'} "
        f"{'leitor_celula._fora' if fora else 'classe_indisponivel'}"
    )
    print(f"SONDA banco={banco} schema={schema} agora={AGORA.isoformat()}")
    antes = contagens()
    print("CONTAGENS antes=" + json_estavel(antes))

    @lru_cache(maxsize=None)
    def janela_lida(dia, empresa):
        return consultar(janela, dia, empresa)

    @lru_cache(maxsize=None)
    def fontes_lidas(empresa_id, mes, ano, colaborador_id):
        return consultar(fecha, empresa_id, mes, ano, colaborador_id=colaborador_id, fontes=True)

    candidatos = (
        CelulaDia.objects.filter(
            Q(data__lt=F("colaborador__data_admissao"))
            | Q(data__gte=F("colaborador__data_demissao"))
        )
        .select_related("colaborador__empresa")
        .defer("dna", "ata")
        .order_by("colaborador__empresa_id", "colaborador_id", "data")
    )
    fechado, pendencias = [], []
    cadastro = abertas = 0
    for cel in candidatos.iterator(chunk_size=1000):
        cadastro += 1
        col = cel.colaborador
        comp = "-"
        erros = []
        falta = None
        if not tem_janela:
            falta = "janela_indisponivel"
        else:
            janela_do_dia, erros = janela_lida(cel.data, col.empresa)
            if not erros:
                fim = janela_do_dia[1]
                comp = f"{fim.year:04d}-{fim.month:02d}"

        chave = (col.empresa_id, comp, col.pk, cel.data.isoformat())
        if not erros and falta is None:
            if not tem_fecha:
                falta = "juiz_fechamento_indisponivel"
            else:
                fontes, erros = fontes_lidas(col.empresa_id, fim.month, fim.year, col.pk)
                if not erros:
                    if not isinstance(fontes, (list, tuple)) or any(f not in FONTES_K9 for f in fontes):
                        falta = "retorno_fontes_incompativel"
                    elif fontes:
                        fechado.append((chave, cel, "+".join(sorted(set(fontes)))))
                        continue
                    else:
                        abertas += 1
                        continue
        pendencias.append((chave, falta, erros))

    n_erros = n_sem_resposta = 0
    for chave, falta, erros in sorted(pendencias):
        if erros:
            n_erros += 1
            print("ERRO", *chave, "+".join(erros))
        else:
            n_sem_resposta += 1
            print("SEM-RESPOSTA", falta, *chave)

    por_comp, erros_comp, sem_comp = Counter(), Counter(), Counter()
    universo_hash = sha256()
    for chave, cel, fonte in sorted(fechado, key=lambda item: item[0]):
        comp = chave[1]
        por_comp[comp] += 1
        universo_hash.update((" ".join(map(str, chave)) + "\n").encode("ascii"))
        if tem_julgar:
            resposta, erros = consultar(observar_julgamento, julgar, cel, corpo, porta, fora, classe_tipo)
        else:
            resposta, erros = ("-", "-", "-", "cartorio_indisponivel"), []

        if erros:
            n_erros += 1
            erros_comp[comp] += 1
            print("CEL", *chave, "-", "ERRO", "-", fonte)
            print("ERRO", *chave, "+".join(erros))
            continue
        veredito, motivo, classe, falta = resposta
        print("CEL", *chave, veredito, motivo if falta is None else "SEM_RESPOSTA", classe, fonte)
        if falta is not None:
            n_sem_resposta += 1
            sem_comp[comp] += 1
            print("SEM-RESPOSTA", falta, *chave)

    for comp in sorted(por_comp):
        ano, mes = map(int, comp.split("-"))
        print("JSONDUMP " + json_estavel({
            "banco": banco, "schema": schema, "ano": ano, "mes": mes,
            "universo": por_comp[comp], "erros": erros_comp[comp],
            "sem_resposta": sem_comp[comp],
        }))
    depois = contagens()
    print("CONTAGENS depois=" + json_estavel(depois))
    if antes != depois:
        raise RuntimeError("contagens divergentes")
    print(
        f"COBERTURA cadastro={cadastro} abertas={abertas} "
        f"fechamento_indeterminado={len(pendencias)} erros={n_erros} "
        f"sem_resposta={n_sem_resposta} universo_sha256={universo_hash.hexdigest()}"
    )
    print(f"TOTAL universo={len(fechado)} por_comp={json_estavel(dict(por_comp))}")


try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema, settings.SETTINGS_MODULE) != ("sombra", "juliani", "config.settings.sombra"):
            raise RuntimeError("alvo da sonda divergente")
        with freeze_time(AGORA):
            medir(banco, schema)
        raise FimLeitura
except FimLeitura:
    print("FIM-DA-SONDA")
except Exception as exc:
    print("ERRO SONDA", type(exc).__name__)
    raise SystemExit(1) from None
```

## 06/12 09:29 · sessao 8524b79a77c1 · UI-RESCISAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO, mutantes e suite | onde: app/ponto/services/espelho.py:1336

### Hunks

- O espelho repassa à folha `lavratura_parcial` e o dia civil recebido do cartão. As horas previstas e o saldo chegam ao PDF pelo resumo do espelho. O caminho visual conserva a distinção entre dia civil e teto de exibição. app/ponto/services/espelho.py:1305, app/ponto/services/espelho.py:1336.
- A posição e a prévia da rescisão recebem os totais publicados pelo espelho. O PDF mostra `Faltas decididas` e `Abonos` com os dias e as horas disponíveis. A falta de publicação omite o contador. O selo da main e a chamada que ele verifica para o cartão comum foram preservados. app/folha/services/rescisao.py:104, app/relatorios/pdf_espelho.py:217, app/relatorios/pdf_espelho.py:237, app/relatorios/pdf_espelho.py:454, app/relatorios/tests/test_falta_um_significado.py:163.

### RED e mutantes

| Caso | RED na base `e97c187b4` | Mutante |
|---|---|---|
| Competência pedida na rescisão | O ensaio local retornou 73 h da competência em vez de 7,25 h da janela. | Remover `lavratura_parcial=lavratura_parcial` no espelho reproduziu `73 != 7.25`. Remover `hoje` no mesmo repasse fez o conversor ser chamado mesmo com a data injetada. app/relatorios/tests/test_lavratura_parcial.py:73, app/ponto/services/espelho.py:1336. |
| Horas e fonte da posição e da prévia | A base não aciona a lavratura parcial. O RED esperado é faltar a publicação do recorte efetivo ou o rótulo `sem lavratura` quando há fechamento sem linha diária. | Remover `lavratura_parcial` no espelho. app/folha/tests/test_rescisao.py:215, app/folha/tests/test_rescisao.py:233, app/folha/tests/test_rescisao.py:248, app/folha/tests/test_rescisao.py:668. Execução com banco [nao verificado]. |
| Falta decidida, furo e abono | A base não imprime `0 dia(s) Faltas decididas` com `1 dia(s) / 2,00 h Abonos`, nem imprime a falta decidida de 3,50 h separada do furo. | Remover o repasse de `lavratura_parcial` ou restaurar a leitura dos contadores do motor no PDF. app/folha/tests/test_rescisao.py:287, app/folha/tests/test_rescisao.py:322, app/relatorios/pdf_espelho.py:454. Execução com banco [nao verificado]. |
| Ausências sem publicação | A base entrega valores numéricos no resumo quando a folha fica silenciosa. O teste exige `None` nos quatro campos e ausência dos rótulos. | Restaurar os zeros iniciais do resumo da rescisão. app/folha/tests/test_rescisao.py:353, app/relatorios/pdf_espelho.py:217. Execução com banco [nao verificado]. |
| Dia civil na posição, no avulso e no lote por período livre | O RED esperado é a segunda conversão na posição e no avulso, e uma conversão extra por emissão no lote. O teste do lote atravessa a meia-noite com dois colaboradores. | Remover `hoje` no repasse espelho → folha. app/folha/tests/test_rescisao.py:407, app/folha/tests/test_rescisao.py:549, app/folha/tests/test_rescisao.py:563, app/relatorios/cartao_pela_celula.py:318. Execução com banco [nao verificado]. |
| PDF volta a chamar a folha diretamente | O selo da main já passa na base. | Reintroduzir `_folha_manda(` no coletor do PDF. O selo rejeitou o mutante em memória. app/relatorios/tests/test_falta_um_significado.py:163. |

Passaram 17 casos locais sem banco e os seis de lavratura parcial com dublês de dependências. No C11, 31 casos passaram e dois ficaram bloqueados pelo import de `django.template`. A certificação da suíte e do RED-CERTO fica com Code e opus. app/ponto/tests/test_razao_sobra_porta_pdf.py:174, app/relatorios/tests/test_lavratura_parcial.py:11, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:717, app/docs/LEIS.md:147.

### `--only` para a sessão

Recorte focal e apps dependentes, conforme bin/suite.sh:223 e bin/regua.sh:23.

```sh
--only "folha.tests.test_rescisao folha.tests.test_rescisao_periodo relatorios.tests.test_lavratura_parcial relatorios.tests.test_falta_um_significado relatorios.tests.test_ramo2_c15_pdf relatorios.tests.test_cartao_pela_celula relatorios.tests.test_fonte_dos_totais_tem_leitor relatorios.tests.test_selo_job_lote_espelho ponto.tests.test_razao_sobra_c11_sem_banco ponto.tests.test_razao_sobra_porta_pdf ponto.tests.test_razao_sobra_leitores core.tests.test_espelho_tela_le_a_folha core.tests.test_smoke_clique_rescisao"
--only "api chamados colaboradores core escala folha inteligencia ponto relatorios"
```

```text
MSG:
UI-RESCISAO c2z9 — publicar o recorte e o dia civil pelo espelho

LEI-AKITA: origem=app/ponto/services/espelho.py:1336, testemunha=app/relatorios/cartao_pela_celula.py:332 e app/ponto/services/dia_pago.py:798, RED=app/relatorios/tests/test_lavratura_parcial.py:73 e app/folha/tests/test_rescisao.py:353 e app/folha/tests/test_rescisao.py:560 e app/folha/tests/test_rescisao.py:588, quem-mais-le=app/folha/services/rescisao.py:104 e app/relatorios/pdf_espelho.py:237 e app/ponto/views.py:162, juizes novos=0, padrao=fonte unica
```

## 06/12 09:24 · sessao bf1376166bed · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

Cura c81 implementada na cópia. O T4.2 distingue CURA de DP e é consultado por K9, pela dispensa O66 e pelo supra-juiz. K9 preserva a lavra fechada nas duas classes, inclusive com batida no dia. Em aberta, DP segue sem dispensa O66. A recomposição preserva a RAZAO-DA-SOBRA. [Código do T4.2](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/escala/services/leitor_celula.py:38) · [Recomposição e censo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:4)

**RED e testes.** A base deu `FAILED (failures=18)` na matriz. A rodada local em memória deu `Ran 71 tests` / `OK`. Os três mutantes pedidos falharam por asserção e foram revertidos. [Matriz RED](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:11) · [Vereditos](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:42) [nao verificado]

- **A** devolveu a K9 o predicado próprio de data, estado e batida. A lavra DP fechada perdeu a proteção. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:399)
- **B** fez a dispensa ignorar a classe DP. O caso com batida distante virou `concorde`. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:272)
- **C** fez o supra ler D diretamente. E1 calou para o ativo com demissão cadastrada. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:299)

**Pouso bloqueado.** A rodada com `config.settings.ci` parou no import de `django.core`, antes de executar `test_o66_cartorio_desligado`. DINHEIRO 1 e a lista de células fechadas de produção candidatas a `furo → concorde` estão **[nao verificado]**. [Bloqueios](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:66) · [Selo LEI-AKITA](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/msg_c81.txt:1) [nao verificado]

## 06/12 09:21 · sessao 5ae682ac44da · B3-POR-DELTA · censo · origem=Code

RESUMO: achado | proximo: opus construtor prova GRADE e recomposicao nos selos existentes | onde: bin/disjuntor.py:2163

LEITORES:

- **Porta do commit.** `commit_msg.sh` detecta `MERGE_HEAD`, obtém a árvore efetiva do índice com `git write-tree` e passa a mensagem limpa e a árvore a `--merge-obra`. Qualquer retorno diferente de zero recusa o commit. O PreToolUse também recusa pedido explícito de fast-forward e exige que a varredura tenha gravado as reprovações do transcript antes do commit. `bin/commit_msg.sh:19–41` `bin/disjuntor.py:3938–3949` `bin/disjuntor.py:3354–3369`
- **Decisão do merge.** `merge_obra` lê `OBRA:`, consulta `aprovacao_do_guardado` e classifica a união de `HEAD...MERGE_HEAD` com `HEAD → árvore do índice`, incluindo a resolução. `mao_unica` também consulta os registros de juízes da casa e da candidata. Hoje a mão dupla retorna `0` com aviso antes de ler o B3. A mão única consulta `estado_b3`, compara a árvore efetiva com `arvore_solta`, relê histórico e `reps_solta`, aplica `_solta_vale` e, quando há amarra ou várias obras, confere conjuntamente se os registros mudaram. `bin/disjuntor.py:2151–2220` `bin/disjuntor.py:1829–1868` `bin/mao_unica.py:165–187` `bin/mao_unica.py:220–278`
- **Fontes do B3.** `_reprovacoes_finais` lê papel, obra e handbacks do transcript da sessão. `_veredito_e_obra` lê abertura, veredito e ocorrências de reprovação. `_selo_do_handback` extrai modelo, horário, classe e `arvore=`. `decide_b3` consome esses selos, a triagem Codex e o topo do RELATO. `_candidata_solta` consulta `DESENHO` respondido quando aplicável e `_prova_solta` chama `_solta_vale`. PreToolUse varre nas bordas de Git, Codex verificador e Agent final. O commit-msg chega ao estado sem transcript. `bin/disjuntor.py:456–460` `bin/disjuntor.py:681–746` `bin/disjuntor.py:964–1038` `bin/disjuntor.py:1115–1158` `bin/disjuntor.py:1410–1448` `bin/disjuntor.py:1538–1586` `bin/disjuntor.py:1671–1688` `bin/disjuntor.py:1731–1790` `bin/disjuntor.py:2174` `bin/disjuntor.py:3364–3398`
- **Recibo guardado.** `_aprovacoes_da_obra` lê `APROVA-DIFF` em arquivos regulares de `logs/<OBRA>/final/`; `aprovacao_do_guardado` exige digest correspondente para cada obra declarada quando o efeito toca `bin/` ou `migrations/`. O digest cobre `HEAD → índice` fora de `app/docs/`. A escolha é por correspondência do digest, sem ordenação temporal. `bin/disjuntor.py:2235–2255` `bin/disjuntor.py:2286–2332`
- **Stop, colheita e handoff.** O Stop chama `julga_b3` com transcript e publica avisos de parada e `NAO SEI`. `rc_sem_colher.py` lê a faixa e a primeira linha do topo para reconhecer `PAREI` da obra, inclusive `B3 <OBRA>`, ao calcular `OBRA OCIOSA`. `handoff_sessao.sh` lê o topo e exibe os vereditos do Stop para item em curso e devolução de turno. A decisão do commit fica em `merge_obra`. `bin/hook_stop_fila1.py:1625–1636` `bin/hook_stop_fila1.py:1851–1866` `bin/rc_sem_colher.py:551–567` `bin/rc_sem_colher.py:634–651` `bin/handoff_sessao.sh:101–153` `bin/commit_msg.sh:33–41`
- **Selos.** `test_disjuntor.sh` cobre estado e merge real. `test_mao_unica.sh` cobre classificação, porta e índice alternativo. `test_b3_solta_sozinho.sh` cobre handbacks, soltura, histórico e releitura concorrente. `test_wrapper2_lista_fechada.sh` cobre `APROVA-DIFF`, inclusive por obra e pelo caminho resolvido. `test_hook_stop_borda.sh` e `test_rc_sem_colher.sh` leem os efeitos de aviso e `PAREI`. `test_hook_mensagem_em_toda_copia.sh` cobre a delegação ao commit-msg e `test_codex_pergunta.sh` cobre a fronteira de `final/`. `bin/tests/test_disjuntor.sh:1279–1363` `bin/tests/test_mao_unica.sh:128–203` `bin/tests/test_b3_solta_sozinho.sh:65–140` `bin/tests/test_b3_solta_sozinho.sh:923–980` `bin/tests/test_wrapper2_lista_fechada.sh:101–205` `bin/tests/test_hook_stop_borda.sh:244–266` `bin/tests/test_rc_sem_colher.sh:569–574` `bin/tests/test_hook_mensagem_em_toda_copia.sh:24–52` `bin/tests/test_codex_pergunta.sh:505`

ESCRITORES:

- **Estado e disparo.** `_com_estado` lê e grava `disjuntor_estado.json` por troca atômica sob `flock`. Em `decide_b3`, a migração inicial arquiva contagens antigas, a varredura registra reprovações, histórico e completude, a triagem recalcula `codex`, e o limiar arma `disparado`. `_fotografa` grava instante e a fotografia do topo. `_anota_sem_obra` mantém a observação de finais sem obra. `bin/disjuntor.py:136` `bin/disjuntor.py:358–409` `bin/disjuntor.py:1046–1093` `bin/disjuntor.py:1583–1645` `bin/disjuntor.py:1692–1719` `bin/disjuntor.py:3734–3755`
- **Soltura automática e manual.** `decide_b3` prova a candidata fora da trava e, na segunda transação, arquiva as pendências, baixa `disparado` e grava `arvore_solta`, `reps_solta` e o selo consumido. O `DESENHO` literal do Ronald é consumido pelo mesmo escritor e limpa as amarras. `--rearma-b3` arquiva pendências, limpa a amarra e marca o `PAREI` como `RESPONDIDA` depois de gravar o estado. `LIBERA`, `DISJUNTOR` e `REARMA` saem pela trilha existente. `bin/disjuntor.py:1646–1719` `bin/disjuntor.py:1882–1974` `bin/disjuntor.py:3950–3953` `.claude/skills/paradas-e-avais/SKILL.md:20–31`
- **Fontes de aprovação e triagem.** O opus final independente entrega o `SubagentHandback` com `APROVADO` e `ERRO-BOBO … arvore=`. O harness grava o transcript; a implementação do gravador do harness está [nao verificado]. O contrato atribui ao opus final o `APROVA-DIFF` em `final/`; o RELATO também registra colheita de laudo pela sessão. Para Codex, o wrapper grava o sidecar `.id`, `--triagem` acrescenta o veredito e o contador, e `--triagem-nasce-vazia` inicializa a trilha vazia e alinha o contador. `.claude/agents/verificador.md:18–21` `bin/disjuntor.py:456–460` `bin/disjuntor.py:729–745` `bin/disjuntor.py:2231` `.claude/skills/codex-e-agentes/SKILL.md:28–33` `app/docs/RELATO.md:108` `bin/codex_pergunta.sh:1170–1181` `bin/disjuntor.py:1355–1405` `bin/disjuntor.py:1452–1480`
- **Escritas dos selos.** As fixtures geram `.jsonl` e `.meta.json` de handback, plantam JSON de estado ou forçam `PARADA`, e escrevem recibos em `final/`. São as entradas de teste para a mesma porta. `bin/tests/test_b3_solta_sozinho.sh:56–89` `bin/tests/test_disjuntor.sh:345` `bin/tests/test_mao_unica.sh:153–173` `bin/tests/test_wrapper2_lista_fechada.sh:121–142`

DECISOES:

1. **Encaixe no ramo existente.** Substituir o passe incondicional em `if not unica`, logo depois de `mao_unica(...)`. Para cada `OBRA:` sujeita ao B3, julgar a evidência de delta no próprio `merge_obra`, com a árvore do commit e releitura conjunta do estado após a prova Git. Obra armada sem aprovação aplicável retorna `3`. Prova inconclusiva retorna `4`. Dados ilegíveis seguem a classificação atual. `APROVA-DIFF` continua antes dessa decisão. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:2151–2220` `bin/mao_unica.py:220–237`
2. **Fixar o delta aprovado.** Na varredura existente, vincular o handback à obra e à composição identificável, com `M0` para o commit da main usado na leitura, `T0` para a ponta da obra e `X` para a árvore aprovada. Usar `merge-base(M0,T0) → T0` para identificar os caminhos da obra e `M0 → X` para provar o efeito aprovado, incluindo edições da composição atribuíveis à obra. Ler caminhos com `-z --no-renames` e comparar conteúdo, modos, adições e exclusões. No pouso, conferir `HEAD...MERGE_HEAD` e `HEAD → índice` para detectar efeito novo ou sem atribuição. Em comboio, cada obra precisa de vínculo com a sua parte do efeito. O estado atual grava o tree e o vínculo por `%T` e `OBRA:`, sem identificar a base aprovada. Uma amarra legada por tree, sozinha, deixa a prova de delta inconclusiva. `bin/selo_proporcao.py:141–157` `bin/mao_unica.py:240–278` `bin/disjuntor.py:1322–1334` `bin/disjuntor.py:1646–1659` `bin/disjuntor.py:2243–2255`
3. **Provar a recomposição.** Com `M1 = HEAD` do pouso, usar `git merge-tree` para verificar conflitos da composição e obter a recomposição esperada do efeito aprovado sobre `M1`. Para reaplicar uma composição que já inclui edição de resolução, usar o commit aprovado de árvore `X` quando o vínculo com `M0` estiver provado. Comparar o efeito previsto com `M1 → árvore efetiva do índice`, cobrindo também caminhos novos. Arquivo comum com auto-merge limpo e efeito conferido mantém a soltura, inclusive quando o blob combinado difere de `X`. Conflito novo em caminho da obra exige novo opus sobre a composição resolvida. A comparação direta `X → árvore efetiva` restrita aos caminhos da obra cobre o caso registrado de avanço disjunto. `app/docs/PROMPTS.md:3557` `app/docs/PROMPTS.md:3569` `app/docs/RELATO.md:6` `bin/tests/test_wrapper2_lista_fechada.sh:111` `bin/mao_unica.py:261–278`
4. **Escolher pelo relógio do handback.** No ramo de delta, usar papel, modelo, abertura e entrega registrados pelo harness para provar opus final novo e independente. Ordenar os vereditos da obra pelo horário da entrega. Só a aprovação mais recente aplicável ao delta autoriza o pouso, com abertura e entrega posteriores à reprovação relevante e ao aval de `DESENHO`, quando aplicável. Reprovação posterior barra e laudo mais antigo deixa de servir como alternativa ao mais novo. Empate contraditório ou relógio ilegível deixa a prova inconclusiva. Hoje `sorted(selos)` ordena IDs e `_prova_solta` aceita a primeira prova válida, embora já exista corte temporal para as reprovações ativas. Persistir identidade, horários e prova da composição pelo escritor e pela trava existentes. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:681–745` `bin/disjuntor.py:1709–1727` `bin/disjuntor.py:1744–1790`
5. **Preservar a mão única.** Manter `_solta_vale`, `_reprovada_veta`, `_difere_da_solta`, as amarras por árvore e a exigência de opus a cada recomposição na mão única. Gravar a evidência de delta no estado da obra de modo que ela só libere pelo ramo de mão dupla. Em GRADE, a reprovação histórica na mesma árvore deixa de vetar a aprovação posterior em mão dupla. O vínculo obra–composição continua exigido. O RELATO registra também uma falha de vínculo de GRADE, que precisa de controle próprio na fixture. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:131` `app/docs/RELATO.md:557` `bin/disjuntor.py:1203–1215` `bin/disjuntor.py:1259–1289` `bin/disjuntor.py:2183–2219`
6. **Fechar a medida pelo RELATO.** Usar a trilha existente e os registros de soltura literal para identificar obra, mão do merge e origem da liberação em 24 h. O contador atual agrega `LIBERA` por `desenho` e `erro-bobo`, sem distinguir a mão nem contar `REARMA` nessa soma. O aceite pede zero liberação manual de mão dupla. Janela observada, execução dos selos e confirmação do hash Git da cópia [nao verificado]. `app/docs/PROMPTS.md:3557` `app/docs/PROMPTS.md:3569` `bin/disjuntor.py:1965` `bin/disjuntor.py:3525–3558`

RED propostos

| cadastro | ato | resposta da regra |
| --- | --- | --- |
| (a) Mão dupla armada, opus novo aprova o delta em `M0`. | Outra obra pousa fora dos caminhos aprovados. Repor o merge em `M1`, com árvore global diferente. | Solta, `rc 0`. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:6` `bin/tests/test_disjuntor.sh:1344–1363` |
| (b) Mão dupla com delta aprovado. | Main altera o mesmo trecho de arquivo da obra. Resolver e tentar o commit com a aprovação anterior. | Barra, `rc 3`. Controle positivo: novo opus aprova a composição resolvida e ela solta. `app/docs/PROMPTS.md:3557` `bin/tests/test_mao_unica.sh:141–144` `bin/tests/test_b3_solta_sozinho.sh:404–412` |
| (c) Mão única por caminho em `app/ponto/`, soltura por árvore. | Main avança fora da obra e muda a árvore efetiva fora de `app/docs/`. | Barra, `rc 3`. Controle com a árvore aprovada passa. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:2183–2193` `bin/tests/test_b3_solta_sozinho.sh:379–412` |
| (d) Mão dupla com aprovação válida, seguida por reprovação mais nova do mesmo delta. IDs em ordem inversa à entrega. | Varrer pelo PreToolUse e chamar o commit-msg. | Barra, `rc 3`. Com duas aprovações e IDs invertidos, conferir a identidade da mais nova na prova gravada. `bin/disjuntor.py:1758–1790` `bin/disjuntor.py:3364–3369` `bin/tests/test_b3_solta_sozinho.sh:130–140` |
| (e) GRADE `5ca94a81`, caso modelado em mão dupla com vínculo comprovado e recibo guardado válido quando exigido. | Reprovar e depois aprovar a mesma árvore com opus final novo e independente. | Solta, `rc 0`. Controle com vínculo inválido recusa. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:557` `bin/tests/test_b3_solta_sozinho.sh:291–302` `bin/tests/test_wrapper2_lista_fechada.sh:121–142` |
| (f) Mão dupla armada sem aprovação. | Tentar merge real com `OBRA:` válida. | Barra, `rc 3`. Atualizar as expectativas atuais de passe com aviso. `bin/disjuntor.py:2163–2178` `bin/tests/test_disjuntor.sh:1360–1362` `bin/tests/test_mao_unica.sh:170–177` |
| (g) Mão dupla com delta aprovado e arquivo comum. | Main altera outro trecho do arquivo, o Git recompõe limpo e o índice recebe exatamente o resultado previsto. Em segunda tentativa, editar o índice além do previsto. | Primeiro solta. A edição extra barra. `app/docs/PROMPTS.md:3557` `bin/mao_unica.py:261–278` `bin/tests/test_mao_unica.sh:187–203` |

**Mutantes sugeridos.** Restaurar o passe antecipado mata (b), (d) e (f). Vetar qualquer arquivo comum mata (g). Ignorar o conflito mata (b). Comparar árvore global mata (a) e (g). Julgar só a árvore prevista e ignorar o índice mata o negativo de (g). Escolher por ID ou ignorar reprovação posterior mata os controles de (d). Reaplicar o veto histórico por árvore à mão dupla mata (e). Deixar a prova de delta liberar mão única mata (c). Retirar a releitura sob trava deve cair com reprovação intercalada entre a prova e a decisão final. `bin/disjuntor.py:2163–2219` `bin/disjuntor.py:1758–1790` `bin/tests/test_mao_unica.sh:270–277` `bin/tests/test_b3_solta_sozinho.sh:953–979` `bin/tests/test_b3_solta_sozinho.sh:1742–1749`

perguntas de lei: 0

## 06/12 09:14 · sessao 88d7a3058c84 · UI-RESCISAO · construtor · origem=Code

Recompus os hunks compatíveis em 7 dos 8 arquivos, preservando o juiz da RAZÃO-DA-SOBRA como fonte dos dias em aberto. O [r.md](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:1) registra o destino de cada hunk, os rótulos `--only` e o bloco `MSG:`.

**Dois bloqueios** ficaram no serviço do espelho, fora dos oito arquivos: encaminhar a lavratura parcial para a posição e o PDF, e repassar à folha o dia civil já calculado na borda. Mantive a leitura publicada pela main nesses pontos. [Bloqueios e trechos dos dois lados](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:5) [nao verificado]

Passaram 17 testes locais. O mutante que apaga a leitura de `fonte_dos_totais` no template falhou na igualdade do censo. Os mutantes que retiram `hoje` da grade de isenção e do turno vivo estão descritos no relatório. A execução com Django e banco segue [nao verificado]. [RED-CERTO e checagem local](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:50) [nao verificado]

## 06/12 09:14 · sessao 090925e0c8c8 · B3-POR-DELTA · leitura · origem=Code

RESUMO: achado | proximo: opus construtor prova GRADE e recomposicao nos selos existentes | onde: bin/disjuntor.py:2163  
leis lidas: LEI-AKITA 5/9 (CLAUDE.md:22 e :31), 7b e cláusula pétrea (CLAUDE.md:152 e :239), PARADA 4 (.claude/skills/paradas-e-avais/SKILL.md:19), B3-POR-EFEITO (app/docs/PROMPTS.md:3439), B3-POR-DELTA e SOLTA-POS-JANELA (app/docs/PROMPTS.md:3557 e :3569), recibo APROVA-DIFF (.claude/skills/codex-e-agentes/SKILL.md:28).

### 1. Como o B3 decide hoje

1. `commit_msg.sh` obtém a árvore **do índice** com `git write-tree`. Se existe `MERGE_HEAD`, chama `--merge-obra` com a mensagem limpa e essa árvore. Qualquer retorno diferente de zero recusa o commit. `merge_obra` valida `OBRA:` e o recibo guardado antes de classificar o merge. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:3938–3949`, `bin/disjuntor.py:2151–2162`.
2. **A mão dupla retorna `0` com aviso antes de consultar o estado do B3**, inclusive para obra armada. A mão única lê o estado de cada obra: `PARADA` dá `3`, `NAO_SEI` dá `4`. Para uma obra livre com `arvore_solta`, `_difere_da_solta` faz `git diff-tree -r -z --no-renames --name-only` entre a árvore aprovada e a árvore efetiva do índice, exclui `app/docs/` e recusa diferença com `3` ou leitura inconclusiva com `4`. `bin/disjuntor.py:2163–2193`, `bin/disjuntor.py:1203–1215`, `bin/tests/test_disjuntor.sh:1357–1362`.
3. Se a comparação passa, o merge revalida o histórico, o alcance `reps_solta` e `_solta_vale`. Esse predicado veta árvore equivalente a uma reprovada e prova o vínculo das árvores com a obra via `git log --all`. Havendo amarra ou várias obras, o merge faz nova leitura conjunta sob trava e recusa se alguma parou ou mudou de registro. A liberação manual por `DESENHO` limpa a amarra. `bin/disjuntor.py:2194–2220`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1322–1334`, `bin/disjuntor.py:1671–1687`.

**Como a aprovação chega ali.** `_aprovacao_que_solta` é o nome citado no comentário. O caminho executado é `_selo_do_handback` → `_candidata_solta` → `_prova_solta`. O leitor extrai `APROVADO` e `ERRO-BOBO … arvore=`, usando modelo e horário do transcript. A candidatura exige opus final independente, aberto e entregue depois da última reprovação ativa e, quando aplicável, da resposta de `DESENHO`. Hoje percorre IDs ordenados e aceita a primeira prova válida. A prova roda fora da trava e a segunda transação grava `arvore_solta` e `reps_solta` se a candidata continuar válida. A varredura com transcript ocorre no PreToolUse e no Stop. O hook de commit lê o estado sem transcript. `bin/disjuntor.py:681–745`, `bin/disjuntor.py:1646–1674`, `bin/disjuntor.py:1709–1727`, `bin/disjuntor.py:1744–1790`, `bin/disjuntor.py:2174`, `bin/disjuntor.py:3364–3369`, `bin/hook_stop_fila1.py:1627`.

### 2. Qual diff classifica a mão

`mao_unica(caminhos_do_merge(...), arvore=...)` recebe a união de **`HEAD...MERGE_HEAD`** (base comum → ponta da raia) e **`HEAD → árvore do índice`** (efeito efetivo, incluindo resolução). A leitura usa `--name-status -z --no-renames`, então renomeação entra como exclusão e adição. O classificador também consulta a união dos registros de juízes da casa e da árvore candidata. Diff ou registro ilegível cai em mão única. `bin/disjuntor.py:2159–2162`, `bin/mao_unica.py:165–187`, `bin/mao_unica.py:220–278`.

### 3. Delta e menor ponto de encaixe

O B3 ainda não tem um delta aprovado por obra. Já existem dois insumos: a primeira perna de `caminhos_do_merge` dá os caminhos desde a base comum, e `selo_proporcao.py` explicita o intervalo `merge-base(main, head) → head` e extrai os caminhos com `--name-only -z`. Para o **delta que pousa**, o encaixe é reutilizar a leitura `main → árvore efetiva` em `merge_obra`, logo após o classificador, e usar a transição existente de `decide_b3` para conservar a evidência que o hook consome. Alterar só o comparador deixaria o atalho de mão dupla e o veto prévio da mesma árvore. `bin/mao_unica.py:261–278`, `bin/selo_proporcao.py:141–157`, `bin/disjuntor.py:1646–1659`, `bin/disjuntor.py:1787–1790`, `bin/disjuntor.py:2161–2186`.

Para operacionalizar, sejam `M0` o commit da main usado na aprovação, `X` a árvore aprovada, `M1` o `HEAD` do pouso e `Y` o `write-tree` atual. A proposta é fixar os caminhos da obra na aprovação e comparar **`M0 → X` com `M1 → Y`** nesses caminhos, conferindo conteúdo e modos e detectando caminhos novos no delta efetivo. Hoje o estado guarda `X`, e o vínculo por árvore lê `%T` e a mensagem, sem identificar `M0`. A base precisa vir da composição aprovada identificável. O filtro de `app/docs/` existente é explícito na comparação por árvore e no recibo. O aval de 09:00 pede a comparação restrita aos caminhos da obra. `bin/disjuntor.py:1203–1215`, `bin/disjuntor.py:1325–1334`, `bin/disjuntor.py:1652–1659`, `bin/mao_unica.py:261–278`, `app/docs/PROMPTS.md:3569`.

### 4. Como detectar a recomposição

- `git merge-tree --write-tree M1 <ponta-da-raia>` já é usado para obter a árvore prevista. Um auto-merge limpo pode ter arquivo em comum. Para o caso **(b)**, confira a interseção entre os caminhos da obra e `diff --name-only -z M0 M1`: qualquer caminho comum exige novo opus, mesmo com auto-merge limpo. `bin/tests/test_wrapper2_lista_fechada.sh:111`, `app/docs/RELATO-ARQUIVO.md:433`, `app/docs/PROMPTS.md:3557 e :3569`.
- Confira também a árvore **efetiva**: `diff-tree X Y` restrito aos caminhos da obra deve vir vazio, como na conferência pós-JANELA. Isso captura edição na resolução que a árvore prevista deixaria passar. Sem base ou árvore verificável, a prova fica inconclusiva. `app/docs/PROMPTS.md:3569`, `app/docs/RELATO.md:6`, `bin/mao_unica.py:266–277`, `bin/disjuntor.py:2183–2189`.

### 5. Selos e REDs mínimos

- **Mudar as expectativas do atalho.** `b3_codex` usa o hook real e exige passe com aviso para mão dupla armada. `casos_merge` força `PARADA` e exige o mesmo, inclusive no mutante do aviso. Atualizar essas expectativas para a obra armada sem aprovação válida e preservar os controles de classificação e índice. `bin/tests/test_disjuntor.sh:1344–1363`, `bin/tests/test_mao_unica.sh:128–148`, `bin/tests/test_mao_unica.sh:153–180`, `bin/tests/test_mao_unica.sh:270–277`.
- **(a)** Mão dupla, opus novo aprova `X`, main avança fora dos caminhos da obra, `Y ≠ X` e o merge solta. Para o verde ter valor, parear com **(b)**: main altera outro trecho de um arquivo da obra, Git recompõe limpo e B3 barra. Hoje o atalho pode deixar ambos passarem. **(c)** Repetir (a) com `app/ponto/` e exigir recusa pela diferença de árvore fora de docs. Esse é controle do comportamento atual. `app/docs/PROMPTS.md:3569`, `bin/disjuntor.py:2163–2193`, `bin/tests/test_b3_solta_sozinho.sh:379–412`.
- **(d)** Mesmo delta, aprovação válida e depois reprovação mais nova: varrer pelo PreToolUse e exigir recusa real no merge. Ordenar IDs ao contrário dos timestamps para que o teste detecte escolha por ID. Cobrir também **GRADE** no sentido inverso: reprovação antiga e aprovação independente mais nova sobre a mesma árvore soltam em mão dupla. Isolar o veto histórico do problema adicional de vínculo relatado em GRADE. Preservar os controles de mesma árvore, docs e reprovação posterior do selo atual. `bin/disjuntor.py:1761–1790`, `bin/disjuntor.py:3364–3369`, `bin/tests/test_b3_solta_sozinho.sh:130–140`, `bin/tests/test_b3_solta_sozinho.sh:291–302`, `bin/tests/test_b3_solta_sozinho.sh:459–466`, `app/docs/RELATO.md:553`, `app/docs/BACKLOG.md:1519`.

### 6. APROVA-DIFF

O recibo usa a árvore do merge para calcular **o SHA-256 do diff `HEAD → árvore do índice`**, excluindo `app/docs/`. Havendo `bin/` ou `migrations/` no diff coberto, exige um recibo correspondente de cada `OBRA:`. Um avanço da main fora do diff que pousa pode preservar o digest mesmo com outro OID de árvore. O leitor aceita qualquer recibo correspondente e não ordena laudos por data. `bin/disjuntor.py:2235–2255`, `bin/disjuntor.py:2286–2332`.

O aval cobre a **soltura do B3 em mão dupla** e mantém mão única por árvore. Ele não altera gatilho, cálculo, cobertura ou exigência de `APROVA-DIFF`. A guarda do recibo roda antes do B3 e os casos de recibo ausente, divergente, por obra e por caminho resolvido seguem como controles. `app/docs/PROMPTS.md:3557 e :3569`, `bin/disjuntor.py:2151–2162`, `bin/tests/test_wrapper2_lista_fechada.sh:101–205`.

Hash Git da cópia e resultados de execução dos selos [nao verificado].

## 06/12 09:13 · sessao efe3d668f4fc · - · - · origem=Ronald (tmux)

- Hoje o `commit_msg` passa ao B3 a árvore que o índice vai gravar. O B3 valida `OBRA` e `APROVA-DIFF` antes de classificar. Mão dupla sai `rc 0` com aviso, sem consultar o estado. Mão única consulta todas as obras, recusa `PARADA` ou `NAO_SEI` e, havendo `arvore_solta`, compara a árvore aprovada com a staged fora de `app/docs/`. Depois re-prova histórico e vínculo e relê os registros sob a trava. `bin/commit_msg.sh:20-41`, `bin/disjuntor.py:2151-2220`, `bin/disjuntor.py:1203-1215`.
- A varredura do Stop ou PreToolUse lê o transcript. `_selo_do_handback` extrai o veredito, os tempos, o modelo e `ERRO-BOBO … arvore=…`. `_candidata_solta` exige outro opus final aberto e entregue depois da última reprovação ou aval de resposta. `_prova_solta` usa o primeiro candidato que passa, em ordem de ID e sem ordenar entregas por data. A prova por árvore e o veto da reprovada equivalente precedem a gravação de `arvore_solta` e `reps_solta`. `_aprovacao_que_solta` é nome residual em comentário. O commit lê estado sem transcript. `bin/hook_stop_fila1.py:1627`, `bin/disjuntor.py:3364-3369`, `bin/disjuntor.py:681-746`, `bin/disjuntor.py:1731-1790`, `bin/disjuntor.py:1278-1289`, `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1673`, `bin/disjuntor.py:2174`.
- O conjunto de caminhos da obra já existe como primeira perna de `caminhos_do_merge`, `HEAD...MERGE_HEAD`, equivalente a base comum → ponta da obra. A segunda perna, `HEAD → árvore staged`, acrescenta caminhos de resolução ao classificador. O registro de juízes da casa é unido ao da candidata. Há definição explícita do intervalo em `selo_proporcao`. O B3 atual persiste árvore e alcance das reprovações, sem persistir a main de origem ou o delta. `bin/mao_unica.py:165-187`, `bin/mao_unica.py:220-278`, `bin/selo_proporcao.py:141-157`, `bin/disjuntor.py:1657-1659`.
- Para o construtor, os pontos existentes são seleção/gravação em `_candidata_solta` e `decide_b3`, e validação no ramo mão dupla de `merge_obra`. O crivo de (b) é a interseção dos caminhos da obra com os caminhos alterados da main usada no laudo até `HEAD`, distinguindo toque de conflito efetivo. `git merge-tree --write-tree` já aparece nos selos como composição. A comparação da árvore aprovada com a staged restrita aos caminhos da obra é a conferência literal do reforço, inclusive para resolução manual. Uma árvore isolada gravada hoje não identifica a main de origem. `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1731-1777`, `bin/disjuntor.py:2159-2166`, `bin/tests/test_wrapper2_lista_fechada.sh:111`, `app/docs/PROMPTS.md:3569`.
- Trocar os controles que esperam passe com aviso de mão dupla armada em `bin/tests/test_disjuntor.sh:1354-1363` e `bin/tests/test_mao_unica.sh:153-176`. Manter os controles de mão única para árvore diferente, índice e exclusão de `app/docs/`, mais a releitura de reprovação durante a prova. Acrescentar mão dupla por porta real para main disjunta, main tocando caminho da obra e reprovação posterior. GRADE é caso adicional com a mesma árvore aprovada após reprovação, e seu relato também acusa commit sem `OBRA`. `bin/tests/test_b3_solta_sozinho.sh:291-302`, `bin/tests/test_b3_solta_sozinho.sh:379-412`, `bin/tests/test_b3_solta_sozinho.sh:1060-1072`, `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:553`.
- `APROVA-DIFF` cobre o diff `HEAD → árvore staged`, com SHA-256 de metadados e caminhos crus de todo o diff fora de `app/docs/` se houver `bin/` ou `migrations/`. Uma main nova fora desse diff pode preservar o digest. O recibo aceita qualquer digest coincidente por obra, sem ordenar laudos por data. Os avais mudam a soltura do B3 para mão dupla e preservam a de mão única por árvore. O recibo segue seu contrato próprio. `bin/disjuntor.py:2154-2156`, `bin/disjuntor.py:2235-2255`, `bin/disjuntor.py:2286-2343`, `app/docs/PROMPTS.md:3557`, `app/docs/PROMPTS.md:3569`.

## 06/12 09:13 · sessao e5efb8cbb249 · - · - · origem=Ronald (tmux)

- **Delta existente.** `bin/mao_unica.py:240-278` lê `git diff -z --no-renames --name-status HEAD...MERGE_HEAD`, da base comum até a ponta da raia, e une com `HEAD → árvore do índice`, que inclui resoluções. `bin/selo_proporcao.py:142-157` usa explicitamente `merge-base(main, head)` e o diff de caminhos dessa base até `head`. O B3 guarda a árvore aprovada e o alcance das reprovações, sem a base da aprovação. Seu vínculo de árvore por `git log --all` não usa os pais do commit. `bin/disjuntor.py:1322-1334`, `bin/disjuntor.py:1652-1659`.

- **Menor encaixe.** A ramificação de mão dupla em `merge_obra` já tem o classificador, as pontas do merge e a árvore real. A soltura no escritor também precisa acomodar a aprovação posterior na mesma árvore, pois `_solta_vale` hoje veta qualquer árvore equivalente a uma reprovada. `bin/disjuntor.py:1259-1289`, `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1780-1790`, `bin/disjuntor.py:2159-2166`.

- **Recomposição.** Seja `M0` a main comprovada na aprovação, `X` a árvore aprovada, `M1` o `HEAD` do pouso, `Y` a árvore do índice e `W` os caminhos do diff `M0 → X`. Compare o delta de `M0 → X` com `M1 → Y` e exija que `paths(M0 → M1) ∩ W` seja vazio para o caso solicitado de toque no mesmo arquivo. A conferência documentada de RAZÃO/UI foi `diff-tree X Y` restrito aos caminhos da obra, vazio. `git merge-tree` pode devolver merge limpo com alteração no mesmo arquivo. Um conflito ainda aberto já impede o `write-tree`. `app/docs/PROMPTS.md:3569`, `app/docs/RELATO.md:6`, `app/docs/RELATO-ARQUIVO.md:433`, `bin/commit_msg.sh:19-20`, `bin/tests/test_wrapper2_lista_fechada.sh:111`.

- **Cronologia.** A candidatura hoje compara os horários de abertura e aprovação com a última reprovação ativa, mas percorre agentes por ID. O hook de commit julga o estado com transcript `None`. O RED da reprovação mais nova precisa ingressar pelo fluxo que grava o handback antes do merge. `bin/disjuntor.py:456-460`, `bin/disjuntor.py:1139-1142`, `bin/disjuntor.py:1596-1621`, `bin/disjuntor.py:1758-1789`, `bin/disjuntor.py:2174`.

- **Recibo.** `APROVA-DIFF` cobra o SHA-256 do diff bruto inteiro `HEAD → árvore efetiva` fora de `app/docs/` quando há `bin/` ou migrations. Uma mudança da árvore global pode preservar o recibo quando esse diff continua idêntico. A porta do recibo antecede o classificador. Os dois avais tratam da soltura B3 e o de 00:15 preserva o contrato anterior B3-POR-EFEITO. `bin/disjuntor.py:2154-2162`, `bin/disjuntor.py:2243-2255`, `bin/disjuntor.py:2313-2329`, `app/docs/PROMPTS.md:3557`, `app/docs/PROMPTS.md:3569`, `app/docs/BACKLOG.md:1519`.

- **Leituras de referência.** LEI-AKITA e princípio 7b em `CLAUDE.md:8-57` e `CLAUDE.md:147-164`, PARADA item 4 em `.claude/skills/paradas-e-avais/SKILL.md:19-34`, L-126 em `app/docs/LEIS.md:147`. Hash do instantâneo e execução dos selos [nao verificado].

## 06/12 09:13 · sessao 5865614f54ad · - · - · origem=Ronald (tmux)

- `b3_codex` integra o `commit_msg.sh` em merge real. Hoje o caso de mão dupla armada sem laudo exige passagem e aviso. É essa expectativa que muda. A recusa de mão única serve de controle. [bin/tests/test_disjuntor.sh:1344](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_disjuntor.sh:1344)
- `casos_merge` força `PARADA` e espera rc 0 para mão dupla. Atualizar essa expectativa e o mutante do aviso. Preservar as provas do diff de três pontos, da resolução no índice alternativo e de diff ilegível. [bin/tests/test_mao_unica.sh:128](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:128) [bin/tests/test_mao_unica.sh:170](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:170) [bin/tests/test_mao_unica.sh:187](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:187) [bin/tests/test_mao_unica.sh:277](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:277)
- A fixture de `test_b3_solta_sozinho.sh` cria `MERGE_HEAD` sintético sem base comum e cai em mão única por diff ilegível. Usar o grafo real de `b3_codex` para os casos de mão dupla. Manter os controles de vínculo à árvore, comparação do índice e veto a laudo do mesmo agente. [bin/tests/test_b3_solta_sozinho.sh:105](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:105) [bin/mao_unica.py:261](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/mao_unica.py:261) [bin/tests/test_b3_solta_sozinho.sh:291](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:291) [bin/tests/test_b3_solta_sozinho.sh:379](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:379)
- Casos do novo fluxo: (a) após reprovação e aprovação independente em X, `main` muda outro caminho e o merge volta rc 0 com árvore diferente, (b) edição da `main` em outro trecho do mesmo arquivo produz merge textual limpo, mas B3 barra, (c) o arranjo de (a) em `app/ponto/` preserva rc 3, (d) o PreToolUse grava reprovação mais nova e o merge barra sem novo APROVA. O bypass atual faria (a) passar sem exercer a soltura, por isso parear com (b)/(d). Acrescentar o caso GRADE de reprovação e aprovação independente na mesma árvore. [app/docs/PROMPTS.md:3557](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/app/docs/PROMPTS.md:3557) [app/docs/PROMPTS.md:3569](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/app/docs/PROMPTS.md:3569) [bin/disjuntor.py:2163](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/disjuntor.py:2163) [bin/tests/test_disjuntor.sh:454](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_disjuntor.sh:454)
- Os selos do APROVA-DIFF cobrem digest certo e errado, ausência, obra distinta, recibo por obra, exclusão de `app/docs/`, bytes dos nomes, identidade com cauda e `final/` resolvido. São controles da porta anterior ao B3. [bin/tests/test_wrapper2_lista_fechada.sh:101](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:101) [bin/tests/test_wrapper2_lista_fechada.sh:135](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:135) [bin/tests/test_wrapper2_lista_fechada.sh:176](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:176) [bin/disjuntor.py:2154](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/disjuntor.py:2154)

_10897 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
