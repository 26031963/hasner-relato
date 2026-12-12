# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 07:14** · publicado em **12/12/2026 07:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 07:14 · sessao b069e13d691c · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para decidir o tratamento dos 60 min sem origem comprovada | onde: app/ponto/motor_calculo_v2.py:3069

1. **Intervalo cadastrado.** `intervalo_cadastrado(tipo_escala, dia=None)` existe, recebe o dia do turno e consulta `pausas_do_dia`. O registro o identifica como leitor único do cadastro. O veto já tem `dia_jornada`, então pode chamar `intervalo_cadastrado(self.escala, dia=dia_jornada)` com a assinatura atual, sem `get_default()` no motor. Ajustar a assinatura ou o retorno para expor informações do cadastro seria alterar o leitor existente. `app/ponto/juiz_batida.py:109`, `app/ponto/juiz_batida.py:132`, `app/core/juizes.py:1214`, `app/ponto/motor_calculo_v2.py:3063`

   **A leitura atual é insuficiente para o veto.** Ela usa diretamente as pausas do dia quando há mais de uma e, nos demais casos, cai nos campos gerais. Tanto o `60` informado no cadastro quanto o `60` do default chegam ao leitor como `(60, 'duracao declarada')`. O motor hoje trata ambos como sem lastro. Uma troca direta pela resposta do leitor trataria ambos como declarados. A existência de um dado que distinga a origem dos dois valores para registros já gravados ficou [nao verificado]. `app/ponto/juiz_batida.py:135`, `app/ponto/juiz_batida.py:142`, `app/ponto/juiz_batida.py:150`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/models.py:110`, `app/escala/models.py:790`, `app/ponto/motor_calculo_v2.py:3069`

2. **Origem do piso.** `git show` confirmou que a base `0cf69a849` chama `_intra_minima` diretamente e que `dee0fb5ec` contém o veto. O veto nasceu na própria PAR, na **c21** (`a43124a94`), e a comparação com `get_default()` entrou na **c25** (`7f7bd7510`). A c29 é a cópia conferida. A premissa de que a cura cabe na PAR confere. `0cf69a849:app/ponto/motor_calculo_v2.py:3075`, `a43124a94:app/ponto/motor_calculo_v2.py:3095`, `7f7bd7510:app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:3062`, `x_aval.txt:1`

3. **Escritores de `PeriodoCalculo.c9`.** Encontrei duas atribuições ao campo. O motor lê o sinal antes de `calcular_periodo` e o grava no retorno, antes de encaminhar o objeto para `periodos` ou `periodos_ft`. `publicar_c9_nos_periodos` percorre as duas listas depois do cálculo e grava novamente o sinal obtido dos mesmos turnos do juiz. `_mk` produz o sinal em `Turno.c9`. O `None` da dataclass é o estado inicial de `PeriodoCalculo.c9`. `app/ponto/motor_calculo_v2.py:212`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/motor_calculo_v2.py:2758`, `app/ponto/turnos.py:250`, `app/ponto/turnos.py:375`, `app/ponto/services/fechamento.py:413`

   **O motor é o escritor natural.** Ele já tem o sinal quando calcula o par. O fechamento pode retirar a republicação e entregar os períodos aos consumidores que já usam `ler_c9(periodo)`. Isso reutiliza o leitor e o estado inicial existentes, sem criar constante ou default. O auxiliar de teste também chama o publicador depois do motor. `app/ponto/motor_calculo_v2.py:2633`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/services/fechamento.py:420`, `app/ponto/turnos.py:214`, `app/ponto/calculador/alimentacao.py:100`, `app/ponto/calculador/regras.py:408`, `app/ponto/tests/test_motor_he_c9.py:39`

4. **DIFF na sombra.** `bin/sombra.sh --cobre INI FIM` existe e confere a janela pelo carimbo. `bin/simular_folha.sh par` faz duas fotos sob a mesma trava, exige cobertura em cada foto e compara os resultados. O laudo fornecido registra DIFF de c2/c3. DIFF da c29 e cobertura atual da sombra ficaram [nao verificado]. `bin/sombra.sh:219`, `bin/sombra.sh:596`, `bin/simular_folha.sh:68`, `bin/simular_folha.sh:91`, `x_final_laudo_c29.md:3`

5. **Proibidos.** O `get_default()` no motor é o ponto que contraria o aval na cópia. A comparação Git com a base mostra que a alteração em `fechamento.py` está na publicação de C9, fora da definição de `GUARDA_COMPETENCIA`. A integridade dos dados das competências guardadas ficou [nao verificado]. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:419`, `x_final_laudo_c29.md:3`

**Veredito: DIVERGE no item 1.** A chamada com o dia é viável. A cura do veto ainda depende de definir como tratar os 60 minutos cuja origem o leitor atual não distingue. `app/ponto/juiz_batida.py:150`, `app/ponto/motor_calculo_v2.py:3069`, `x_aval.txt:1`

## 12/12 07:01 · sessao 706d263890b7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: x_avais.txt:2-6

# PAR-PELO-TURNO — CONFERE-NOITE-1112-0020

**Base da conferência.** Usei o LEIS vivo, que acrescenta as duas linhas da L-031 antes da L-032. A numeração abaixo considera essas inserções. `x_leis_vivo.md:79-83` · `app/docs/LEIS.md:79-81`

A identificação independente do hash pelo Git ficou [nao verificado]. Os resultados da c36 são atribuídos ao laudo anexado, sem reprodução das sondas. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

## 1. COMBOIO-ESCOPO-1112-0015

### CONFERE — substituição e autoria das regras

O 0015 substitui integralmente o 2335 e declara a INTERVALO escritora única das regras de intervalo. A L-007 exige «UM ESCRITOR POR ESTADO». O aval anterior TRES-ESCONDIDAS também atribui o desconto à INTERVALO. `x_avais.txt:1-3` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3651`

O recebimento efetivo dos textos pelos verificadores c44 e pelo construtor ficou [nao verificado].

### DIVERGENCIA 1 — item (a) × invariante (c) do 2130

- **0015:** «batida a menor pela L-031 complemento», com supressão sem tolerância. `x_avais.txt:2`
- **2130:** «indenizacao SO pela flag intervalo_indenizavel». `x_avais.txt:6`
- **L-031 complemento:** «qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO». `x_leis_vivo.md:80`

Com cadastro de 60, pausa de 59 e flag `False`, o complemento dá **1 minuto**. A leitura irrestrita da invariante (c) dá **zero**. O 0015 declara permanecer dentro das quatro invariantes. `x_avais.txt:1,4,6`

### DIVERGENCIA 2 — item (a) × cálculo da cópia

A lei citada existe e confirma literalmente «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia». `x_avais.txt:2` · `x_leis_vivo.md:80`

| Cadastro / batido | L-031 complemento | Cópia, com piso de 60 |
|---|---:|---:|
| 30 / 20 | 10 | 40 |
| 60 / 51 | 9 | 0 |
| 60 / 59 | 1 | 0 |

A cópia usa `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))` e `TOLERANCIA_INTRA_MIN = 10`. O calculador também conserva piso e tolerância. `app/ponto/motor_calculo_v2.py:69,2082-2084,3080-3085,3286-3290,3540-3542` · `app/ponto/calculador/regras.py:824-829,856-865`

É diferença expressamente reconhecida pelo complemento como trabalho da INTERVALO. `x_leis_vivo.md:80`

### DIVERGENCIA 3 — cadastro de 30/60 × outros valores declarados

O aval e o complemento enumeram **30 ou 60 minutos**. O próprio aval menciona um esperado de **600/0/90** transferido para a INTERVALO. `x_avais.txt:2-3` · `x_leis_vivo.md:80`

A cópia reconhece **90 minutos** de janela cadastrada e admite precedência de perfil com **45 minutos**. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56-59,105-113` · `app/ponto/motor_calculo_v2.py:961-968,2082-2084`

**Ambiguidade:** o texto da batida a menor não declara o tratamento dos cadastros fora de 30/60. Na fixture com template 60 e override 90, a c36 registrou **600/0/60**. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8,21`

### DIVERGENCIA 4 — item (b) × leitura da flag e pergunta

A L-031 existe e confirma «`True` = indeniza so o suprimido; `False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA». `x_avais.txt:2` · `x_leis_vivo.md:79`

A mesma linha registra que a leitura foi adiada até cadastro com trilha. O motor declara que não lê a flag, e o teste estrutural exige essa ausência. `x_leis_vivo.md:79` · `app/ponto/motor_calculo_v2.py:925-930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156-178`

Há ainda duas respostas distintas quanto à pergunta. A pausa fixa incompleta produz pergunta, enquanto o ramo de duração livre declara «Nao vira `perguntas`». O teste exige **70 minutos cadastrados e zero perguntas**. `app/ponto/juiz_batida.py:390-409` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:75-88`

A existência da trilha exigida para os cadastros de produção ficou [nao verificado].

### CONFERE — item (c), SDF

A L-031 (SDF) existe e determina «0 min de intrajornada indenizada», batida ou não, mediante cadastro da escala. Sem cadastro, a regra não entra. A L-006 exige cadastro com nome e leitor. `x_avais.txt:2` · `x_leis_vivo.md:64,81`

A origem registrada da linha ainda menciona o 2335 substituído, mas seu conteúdo coincide com o 0015. `x_leis_vivo.md:81` · `x_avais.txt:1-2`

Cadastro SDF vigente, lista de pessoas e incidência efetiva da CCT por empresa [nao verificado].

### DIVERGENCIA 5 — item (d) × L-033

- **Aval:** «pendencia ou cadastro ausente [...] vira "nao sei" visivel no dia e a porta do export barra com a lista». `x_avais.txt:2`
- **L-033:** «FURO SO DE INTERVALO NAO TRAVA A FOLHA», com entrada e saída batidas e pergunta aberta sem bloquear. `x_leis_vivo.md:83`
- **Código:** a retenção reconhece a exceção de `FURO_PARCIAL` exclusivamente de pausa. `app/folha/export.py:1238-1247,1295-1299`

A c36 relata o caso 12×36, **720 trabalhados**, cadastro 60, flag `False`, dia julgado e ausência de ata de intervalo. A pendência levou HE e intra a `nao_decide`. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13`

**Ambiguidade:** o item (d) não delimita se a pergunta do item (b) integra a pendência que barra a exportação. `x_avais.txt:2`

### DIVERGENCIA 6 — item (d) × referência `folha/views.py:182`

A referência existe. As linhas 182–183 chamam `_recalc` com `somente_leitura=True, retornar_objeto=True`. `app/folha/views.py:182-183`

Entretanto, o aval associa essa referência à garantia de que cadastro ausente «nunca tira o colab do mensal nem do TXT». A porta pode barrar a geração antes da leitura, e a classificação posterior decide quem entra. `x_avais.txt:2` · `app/folha/views.py:136-140,187-191`

Com trabalhado zero, pelo menos duas batidas apuráveis e nenhum previsto na competência, existe a classificação `status = 'fora'`, `motivo = 'cadastro_zero'`. Também existe exclusão por `furo_espelho`. `app/folha/export.py:1018,1040,1058-1089`

**Ambiguidade:** a referência não demonstra a garantia universal do aval nem distingue ausência de cadastro de intervalo da ausência de cadastro de jornada. `x_avais.txt:2` · `app/folha/export.py:1075-1086`

### CONFERE — piso do par interno curto

O piso geométrico é **15 minutos**. O caso `S01:00/E01:02` está literalmente no teste, com **60 minutos indenizados**, em contraposição aos 58 do cálculo antigo. `x_avais.txt:2` · `app/ponto/turnos.py:478-482,525-529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81-99`

A execução e o alcance da AUDITA-252 ficaram [nao verificado].

### DIVERGENCIA 7 — escopo da PAR × contrato V6 e resultado c36

O 0015 determina que todo intervalo volte à base na PAR e diz que «A PAR fica so com dia do par, falta/DSR [...] pendencia no partido e publicacao sem veredito». `x_avais.txt:3`

O contrato V6 conserva também o pareamento das antecipações e prorrogações, separador por classe, substituição do corte previsto + 4 h pela C9, limite de 26 h, Gestão de HE, 29 casos e negativos. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:2852` · `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:97-98,106-115`

**Ambiguidade:** o «só» não explicita se restringe os ajustes desta volta ou redefine a entrega inteira da PAR. `x_avais.txt:3` · `x_backlog_linha.txt:1`

O laudo c36 registra efeitos de intervalo ainda presentes na PAR, incompatíveis com a ordem de retorno à base.

| Caso | Base → c36 | Evidência |
|---|---:|---|
| Partido, HE100 de feriado | 720 → 660 min | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` |
| Partido, HE semanal | 360 → 60 min | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` |
| Pausa na cauda | 60 → 40 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10` |
| Comercial agregado | 0 → 20 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10` |
| Dois vãos de 5 min | 120 → 60 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:11` |

O desconto da pausa para essa obra também diverge da atribuição expressa à INTERVALO no item 3 do TRES-ESCONDIDAS. `app/docs/PROMPTS.md:3651` · `x_avais.txt:2-3`

### DIVERGENCIA 8 — pendência no partido × célula soberana

O aval mantém «pendencia no partido» na PAR, enquanto reserva as regras de intervalo à INTERVALO. `x_avais.txt:2-3`

A L-020 declara «dia + marcos sao DADO com DNA congelado». O leitor do vínculo devolve `()` quando existe célula sem marcos de pausa. Outro teste exige **zero** para o dia fixo sem pausa, mesmo havendo **60** no cadastro geral. `x_leis_vivo.md:71` · `app/escala/models.py:1193-1219` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105-116`

O laudo c36 relata que o partido, com vínculo do dia sem pausa e template 12h–14h15, descontou **135 minutos** e publicou **585 trabalhados**. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15`

**Ambiguidade:** «pendência no partido» não identifica quais ausências de informação constituem pendência e quais correspondem à declaração soberana de dia sem pausa. `x_avais.txt:3` · `app/ponto/juiz_batida.py:412-419`

### CONFERE — reais, Domínio e integração

A proibição de mexer na base em reais coincide com a L-031 complemento. A cópia publica `horas_intra_indenizada` e entrega `intrajornada_diurna` em horas. `x_avais.txt:4` · `x_leis_vivo.md:80` · `app/ponto/services/fechamento.py:1243` · `app/folha/export.py:462`

O caso integrado **60/59 → 1** coincide com a fórmula do complemento. Sua execução e a tabela do verif_c44 item 10 ficaram [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:80`

## 2. COMBOIO-PELA-REGRA-1012-2130

### CONFERE — autorização do motor e invariante (a)

O `! motor_calculo_v2.py LIVRE dentro do escopo de cada obra` satisfaz a exigência de aval explícito. A emenda da L-126 retirou o motor dos caminhos proibidos ao construtor. `x_avais.txt:6` · `CLAUDE.md:119` · `x_leis_vivo.md:149`

«Nenhum juiz novo» coincide com a L-002, a L-011 e a autoridade registrada para a pergunta do turno da batida. `x_avais.txt:6` · `x_leis_vivo.md:60,69` · `app/core/juizes.py:216`

### DIVERGENCIA 9 — invariante (b) × data civil na cópia

O aval proíbe «nenhuma data civil como fallback» e declara «sem dia julgado = "nao sei"». A L-085 atribui a jornada ao dia de início, inclusive para DSR e feriado. `x_avais.txt:6` · `x_leis_vivo.md:119`

A cópia conserva três caminhos contrários.

| Sítio | Texto do código |
|---|---|
| Filtro da ata | `_dmap.get(localizar(e), localizar(e).date())` — `app/ponto/motor_calculo_v2.py:730-735` |
| Dia do par avulso | `return (_dia_t or _ent.date()), _dia_t` — `app/ponto/motor_calculo_v2.py:1047-1054` |
| Cálculo mensal | `_dia_turno_juiz.get(entrada_local, entrada_local.date())` — `app/ponto/motor_calculo_v2.py:2660-2663` |

O laudo c36 confirma que o filtro civil pode eliminar o par **06h00–06h30** antes da publicação da pendência. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`

### DIVERGENCIA 10 — invariantes (a)/(b) × atribuição posicional e herança

A PAR exige o julgamento pelas duas pontas. O 2130 proíbe juiz novo e dia presumido. `x_avais.txt:3,6`

A L-115 declara a última batida como saída posicional depois de pausa fechada. Seu texto não declara um novo dia para o par formado. `x_leis_vivo.md:155` · `app/ponto/turnos.py:621-625,680-687`

No exemplo `08E 12S 13E 17E`, o laudo c36 registra dois abertos, **13h e 17h**, mas o R3 publica `(13h,17h): D`. Na cópia, o caminho correspondente calcula o crédito e o atribui ao aberto. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:5` · `app/ponto/motor_calculo_v2.py:2811-2822,2835-2848`

Há ainda diferenças de limite e atribuição na herança.

- O corte RAMO2 declara «intervalo menor que 6 h entre pares = mesma jornada» no feriado. `x_cortes_obra.txt:658`
- A cópia usa `0 <= _gap_h <= 6` e admite `data_jornada = _prev_dj`. `app/ponto/motor_calculo_v2.py:2665-2691`
- O laudo relata o segundo par **D+1 08h–12h** julgado em D+1 e contabilizado em D. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`

**Ambiguidade:** o aval não individualiza o alcance da herança diante do dia já publicado para as duas pontas. O limite de exatamente **6 h** também difere entre corte e código. `x_avais.txt:3,6` · `x_cortes_obra.txt:658` · `app/ponto/motor_calculo_v2.py:2667`

### CONFERE — falta, DSR e saída órfã

A L-088 distingue falta de furo em aberto. A L-085 vincula o DSR ao dia da jornada. A cópia calcula falta pelo previsto dos dias obrigatórios sem trabalho e sem justificativa. `x_leis_vivo.md:119,122` · `app/ponto/motor_calculo_v2.py:2870-2874,2888-2912`

O laudo c36 registra o contraexemplo da c35 fechado, com **11 h de falta e um DSR perdido**. A saída órfã é anomalia fora dos períodos no adaptador da cópia. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3` · `app/ponto/adaptador_motor.py:60-70`

O «não sei» da atribuição de dia também é distinto do zero declarado no fechamento para dia sem turno pareado, matéria específica das L-102 e L-103. `x_leis_vivo.md:130-131` · `app/escala/utils.py:2210-2216`

### CONFERE — parte da invariante (c)

A L-032 manda que «o intervalo CADASTRADO sempre sai da jornada». O art. 58 §1º aparece na cópia como referência de tolerância de marcação **5/10**, separada da intrajornada. A regra de tolerância pelo cadastro também proíbe à TOLERANCIA mexer em `TOLERANCIA_INTRA_MIN`. `x_leis_vivo.md:82` · `app/ponto/motor_calculo_v2.py:52-69` · `app/docs/PROMPTS.md:3635`

A restrição da indenização exclusivamente à flag corresponde à **DIVERGENCIA 1**. A confirmação externa do texto legal e da CCT ficou [nao verificado].

### CONFERE — escritor único da C9

O requisito de um escritor para `PeriodoCalculo.c9` coincide com a L-007. O dossiê identifica o escritor da geometria e o caminho de lavratura da C9. `x_avais.txt:6` · `x_leis_vivo.md:65` · `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:77`

Na cópia, `PeriodoCalculo` ainda não declara `c9`. O carimbo de separação pelo teto e a lavratura existente estão em outros sítios. `app/ponto/motor_calculo_v2.py:207-266` · `app/ponto/turnos.py:185-195` · `app/ponto/services/teto_na_lista.py:68,110-117`

O escritor único de `PeriodoCalculo.c9` é confirmado pelo laudo c36, sem confirmação independente nessa versão. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

### CONFERE — GUARDA_COMPETENCIA e DINHEIRO

A proibição de tocar a guarda coincide com a L-113 × DINHEIRO 2. A única chave declarada na cópia é **(9, 2026)**, condicionada à exportação da empresa. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39-53,1866-1878`

O dossiê conserva a instrução de Pauta DP sem regravar exportada. A lei viva distingue a exportada guardada da exportada sem guarda, cujo recálculo genérico permanece previsto. O V6 proíbe tocar exportada nesta obra. `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:117` · `x_leis_vivo.md:157-158` · `app/docs/PROMPTS.md:2852`

Nenhum dos dois avais contém autorização expressa de apply em competência guardada. `x_avais.txt:1-6`

### CONFERE — invariante (d), ordem e pronto

DIFF na sombra e Opus final antes do pouso coincidem com o contrato de mão única. A TOLERANCIA permanece depois do comboio. `x_avais.txt:4,6` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:149` · `app/docs/PROMPTS.md:3635`

O 0015 nomeia DIFF da competência **11**, empresas **2, 3 e 4**, mais lista SDF. O registro anterior da INTERVALO nomeia **10/11/12** e reversão SHA. A dispensa expressa das demais competências ou da reversão ficou [nao verificado]. `x_avais.txt:4` · `app/docs/PROMPTS.md:3419`

A L-114 distingue certificado pela bateria de impacto pelo DIFF. O contrato da PAR mantém **29 casos**, negativos e antes × depois. `x_leis_vivo.md:156` · `x_backlog_linha.txt:1`

---

**Fechamento: 10 DIVERGENCIAS.** Os pontos de conflito estão nas regras de intervalo, na abrangência da pendência, na referência do TXT, na delimitação da PAR e na autoridade do dia do par. `x_avais.txt:1-6` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3-15`

Produção, prova integral dos 29 casos, DIFF integrado, cadastro SDF, Opus final e ordem efetiva de pouso [nao verificado]. `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:8` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23` [nao verificado]

Entrega exclusivamente nesta resposta, respeitando a restrição de somente leitura. Nenhum `r.md` foi criado.

## 12/12 06:55 · sessao 9110f09e85ae · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: app/docs/LEIS.md:79

## Aval 1 — COMBOIO-ESCOPO-1112-0015

1. **DIVERGÊNCIA — intervalo batido a menor.** O aval define suprimido como devido menos batido, sem tolerância. A LEIS viva também diz isso em L-031 (complemento), mas o BACKLOG vigente da obra INTERVALO diz “batido curto = como hoje”; o código mantém tolerância de 10 minutos. [x_avais.txt:2] [app/docs/LEIS.md:80] [app/docs/BACKLOG.md:2863] [app/ponto/motor_calculo_v2.py:68-69] [app/ponto/motor_calculo_v2.py:3080-3086]

2. **DIVERGÊNCIA — testes e bloqueios de intervalo atribuídos à PAR.** O aval manda retirar da PAR os casos de intervalo. O relatório de verificação c36 ainda registra como bloqueios da PAR deltas de intervalo batido, desconto no partido e pendência de intervalo. Isso também conflita com o próprio escopo do aval, que deixa a PAR apenas com pendência no partido e publicação sem veredito. [x_avais.txt:2] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:2-3] [nao verificado]

3. **DIVERGÊNCIA — referências de código do relatório c36.** O relatório c36 atribui `dia_julgado` e atribuição posicional ao motor e cita `app/ponto/motor_calculo_v2.py:2878,3105,3311`. Na cópia, 2878 está no cálculo de DSR, enquanto 3105 está no tratamento de intrajornada; essas linhas não sustentam, por si, a afirmação de atribuição posicional do dia do par. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:1-2] [app/ponto/motor_calculo_v2.py:2878] [app/ponto/motor_calculo_v2.py:3105]

4. **DIVERGÊNCIA — estado “verde” versus bloqueios.** O BACKLOG declara c36 verde, mas o relatório c36 anexo declara três bloqueios. Os dois registros não concordam sobre o estado da mesma volta. [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:1] [nao verificado]

## Aval 2 — COMBOIO-PELA-REGRA-1012-2130

1. **DIVERGÊNCIA — alcance de L-031.** O aval diz que cadastro decide o desconto da pausa pré-assinalada e que indenização depende somente da flag. L-031 viva distingue pausa batida a menor, indenizada pelo suprimido independentemente da flag, de intervalo não batido, decidido pela flag; o aval 1 também preserva essa distinção e a regra SDF. [x_avais.txt:3] [app/docs/LEIS.md:79-80] [x_avais.txt:2]

2. **DIVERGÊNCIA — regra de tolerância no código.** O aval apresenta L-031, L-032 e CLT art. 58, §1º como invariantes para a PAR. A cópia ainda aplica tolerância de 10 minutos ao suprimido nos ramos de cálculo; isso não corresponde à regra de batida curta sem tolerância descrita no complemento vivo de L-031. [x_avais.txt:3] [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:3080-3086] [app/ponto/motor_calculo_v2.py:3286-3292]

3. **CONFERE — forma de construção e invariantes gerais.** “Nenhum juiz novo”, nenhum default fora do juiz, nenhum fallback por data civil e um escritor para `PeriodoCalculo.c9` são coerentes com o contrato do dossiê, que exige dia julgado, instante e escritor único; o dossiê identifica `PeriodoCalculo.c9` em um ponto escritor. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_dossie_d1.md:4,6]

**Limite da conferência:** os arquivos anexos `x_avais.txt`, `x_backlog_linha.txt` e `x_logs_PAR-PELO-TURNO_verif_c36_r.md` não existem como arquivos locais nesta cópia; as citações desses anexos apontam para o material fornecido na solicitação. A confirmação independente do hash e do estado Git está [nao verificado].

## 12/12 06:54 · sessao ccad3814ff06 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver as divergencias para conferencia | onde: x_avais.txt:2

Não gravei `r.md`: a instrução de somente leitura impede criar o arquivo. A conferência segue abaixo. A identidade Git da cópia com o hash informado está [nao verificado]: a cópia não contém metadados Git acessíveis. O `x_leis_vivo.md` foi conferido pelo texto fornecido; ele contém dois itens L-031 que não aparecem no LEIS da cópia em [app/docs/LEIS.md:79](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/docs/LEIS.md:79). A numeração das linhas dos anexos é a do texto fornecido.

1. **DIVERGÊNCIA — bloqueio de exportação por pendência.** O aval de escopo diz que “pendencia ou cadastro ausente” vira “nao sei” e que “a porta do export barra com a lista” (`x_avais.txt:2`). A L-033 diz que, com entrada e saída batidas e faltando somente batida de intervalo, o dia é “PAGAVEL” e a pergunta segue aberta “sem bloquear” (`x_leis_vivo.md:84`). A abrangência de “pendencia” inclui ou exclui esse furo específico: o aval não distingue os casos. [não verificado]

2. **DIVERGÊNCIA — alcance da flag na pausa batida a menor.** O aval 2130 diz “indenizacao SO pela flag intervalo_indenizavel” (`x_avais.txt:6`). O aval de escopo manda aplicar o complemento da L-031 à pausa batida a menor (`x_avais.txt:2`); esse complemento diz que a pausa curta indeniza o suprimido “qualquer que seja” a flag, que decide “so o intervalo NAO BATIDO” (`x_leis_vivo.md:81`). Os dois textos não delimitam igualmente a aplicação da flag.

3. **DIVERGÊNCIA — referência para mensal e TXT.** O aval associa a afirmação de que pendência ou cadastro ausente nunca tira o colaborador do mensal nem do TXT a `folha/views.py:182` (`x_avais.txt:2`). Na cópia, [app/folha/views.py:182](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:182) inicia uma chamada de recálculo em leitura; a classificação aparece em [app/folha/views.py:187](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:187), e os IDs que entram são selecionados pelo status em [app/folha/views.py:191](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:191). A linha citada não demonstra a regra afirmada.

**Aval COMBOIO-ESCOPO-1112-0015**

- **CONFERE — batida a menor.** Cadastro de 30 ou 60 minutos, suprimido igual ao devido menos o batido e ausência de tolerância correspondem ao complemento da L-031 (`x_avais.txt:2`; `x_leis_vivo.md:81`).
- **CONFERE — intervalo não batido.** `True` indeniza o suprimido; `False` significa pré-assinalado, sem indenização, com pergunta pela batida faltante. A L-031 contém essas cláusulas e também diz “sem HE” para `False` (`x_avais.txt:2`; `x_leis_vivo.md:79`).
- **CONFERE — SDF.** Zero minuto indenizado, reconhecimento por cadastro e adiamento quando não há cadastro correspondem à L-031 SDF (`x_avais.txt:2`; `x_leis_vivo.md:82`).
- **CONFERE — divisão de escopo.** O aval tira da PAR as regras e testes de intervalo e os atribui à INTERVALO; preserva na PAR o dia do par, falta/DSR, pendência no partido e publicação sem veredito (`x_avais.txt:3`). A linha viva do backlog registra o V6, os 29 casos, negativos e comparação em sombra (`x_backlog_linha.txt:1`). [nao verificado]
- **CONFERE — piso curto.** O aval explicita que `S01:00/E01:02` continua valendo 60, não 58 (`x_avais.txt:2`). A origem integral de AUDITA-252 e uma prova independente desse exemplo estão [não verificado].
- **Ambíguo [não verificado].** “Esperado 600/0/90” aparece sem identificação dos três campos e da fixture; o verificador c36 registra, em outra fixture descrita, `600 trabalhados, 0 descontados e 60 indenizados` (`x_avais.txt:3`; `x_logs_PAR-PELO-TURNO_verif_c36_r.md:7`). A equivalência entre os cenários está [não verificado].
- **CONFERE — fechamento declarado.** O aval exige verificador sem bloqueio em cada obra, merge integrado, DIFF de sombra por empresa 2, 3 e 4, lista SDF e opus final (`x_avais.txt:4`). A L-114 exige bateria de cenários pela regra e distingue certificado de DIFF de impacto (`x_leis_vivo.md:156`). A aprovação efetiva, o DIFF e o opus final estão [não verificado].

**Aval COMBOIO-PELA-REGRA-1012-2130**

- **CONFERE — juiz e escritor únicos.** O aval proíbe juiz novo e exige um escritor para `PeriodoCalculo.c9` (`x_avais.txt:6`). A L-002 exige que os leitores usem a mesma autoridade; a L-007 exige um escritor canônico por estado (`x_leis_vivo.md:60`; `x_leis_vivo.md:65`). O verificador c36 relata um escritor de C9, porém a identidade dos commits daquela comparação está [não verificado] (`x_logs_PAR-PELO-TURNO_verif_c36_r.md:25`). [nao verificado]
- **CONFERE — dia não julgado.** “Nenhuma data civil como fallback” e “sem dia julgado = nao sei” estão expressos no aval (`x_avais.txt:6`). A L-085 atribui a jornada ao dia de início, inclusive para DSR (`x_leis_vivo.md:119`). O relatório c36 descreve atribuição posicional e efeitos de data civil ainda presentes na implementação examinada; isso é achado sobre a construção, não uma contradição textual do aval (`x_logs_PAR-PELO-TURNO_verif_c36_r.md:5`).
- **CONFERE — L-031 e L-032, com a divergência 2 acima.** A L-031 decide o não batido pela flag; a L-032 diz que o intervalo cadastrado sai da jornada (`x_leis_vivo.md:79`; `x_leis_vivo.md:83`). O texto legal da CLT art. 58 § 1º citado pelo aval não foi fornecido e está [não verificado] (`x_avais.txt:6`).
- **CONFERE — GUARDA_COMPETENCIA e dinheiro.** O aval proíbe tocar a guarda e pede DIFF em sombra e opus final antes do pouso (`x_avais.txt:6`). A L-113 × DINHEIRO 2 distingue competências com linha na guarda das demais e exige DIFF publicado antes de ato de frota (`x_leis_vivo.md:158`). A declaração da guarda no código da cópia está em [app/ponto/services/fechamento.py:39](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/services/fechamento.py:39); o estado de produção está [não verificado].
- **CONFERE — teto V6 na cópia.** O contrato V6 manda que previsto + 4 h deixe de cortar, mantenha C9 e preserve o limite de 26 h (`x_backlog_linha.txt:1`). O código da cópia ainda documenta o teto previsto + 4 h em [app/ponto/turnos.py:73](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/turnos.py:73); isso descreve a base anterior à cura, não uma contradição do aval.
- **Ambíguo [não verificado] — teto e cadastro.** O corte V2 diz que, até resposta do DP para o cadastro “maior jornada continua real”, o teto previsto + 4 h segue (`x_cortes_obra.txt:645`). O V6 manda que esse teto deixe de cortar (`x_backlog_linha.txt:1`). O material fornecido não contém o texto integral da cadeia entre V2, V5 e V6 que permita concluir se essa cláusula V2 foi substituída; a relação de vigência está [não verificado].

A soberania da célula permanece escrita na L-020 (`x_leis_vivo.md:71`). Nenhum dos dois avais, por seu texto, autoriza reescrever seu DNA; a conformidade da implementação c36 com essa lei permanece [não verificado].

## 12/12 06:53 · sessao 30b2a084913b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 13 | proximo: devolver os achados ao chat antes da próxima volta do construtor | onde: x_avais.txt:2

A conferência usa `x_leis_vivo.md` como lei vigente. A cópia veio sem metadados Git, então a identidade do hash informado e a da c36 ficaram [nao verificado]. Os resultados da c36 abaixo são os das sondas fornecidas no anexo. [x_leis_vivo.md:80] [x_leis_vivo.md:81] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## COMBOIO-ESCOPO-1112-0015

1. **CONFERE — substituição e escritor único.** O aval substitui o 2335 inteiro, inclui a PAR e dá à INTERVALO as regras de pausa batida, não batida, SDF e piso. A divisão é compatível com a L-002, «TESTEMUNHA LE, NAO RECALCULA», e a L-007, «UM ESCRITOR POR ESTADO». O envio do texto ao construtor e ao verificador, e a versão recebida pelo `verif_c44`, estão [nao verificado]. [x_avais.txt:1] [x_avais.txt:2] [x_avais.txt:3] [x_leis_vivo.md:60] [x_leis_vivo.md:65]

2. **CONFERE — item (a), pausa batida a menor.** O complemento da L-031 existe no LEIS vivo e diz «O DEVIDO e o do CADASTRO» e «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia». No caso de 60 devidos e 59 batidos, a regra dá 1 min. A cópia ainda zera saldo de até 10 min e usa `max(cadastro, piso)` no ramo legado. A aplicação da regra nova pertence à INTERVALO, conforme o próprio aval. [x_avais.txt:2] [x_avais.txt:3] [x_avais.txt:4] [x_leis_vivo.md:80] [app/ponto/motor_calculo_v2.py:2084] [app/ponto/motor_calculo_v2.py:3084]

3. **DIVERGENCIA 1 — item (a), unidade de “batido” nos pares abaixo do piso.** O mesmo aval manda subtrair o «batido» e fixa `S01:00/E01:02` em 60 indenizados, em vez de 58. O complemento da L-031 usa «BATIDO» sem explicitar o piso. O código filtra pares internos abaixo de 15 min do intervalo reconhecido. A ambiguidade está em qual valor entra no operando `batido` dos demais casos de borda. A execução da AUDITA-252 está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:80] [app/ponto/turnos.py:482] [app/ponto/turnos.py:527]

4. **DIVERGENCIA 2 — item (a), alcance de “30 ou 60”.** O aval usa «devido = cadastro (30 ou 60)» para o comboio. O complemento associa esses números à CCT citada, e a L-034 faz o regime cadastrado da empresa prevalecer. A cópia contempla cadastro superior a 60 e o c36 traz fixture com override de 90. Fica ambíguo se «30 ou 60» descreve os casos da CCT do complemento ou limita todo cadastro processado pelo comboio. A incidência da CCT por empresa está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:80] [x_leis_vivo.md:84] [app/ponto/motor_calculo_v2.py:2068] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]

5. **CONFERE — item (b), regra da pausa não batida.** A L-031 diz «`True` = indeniza so o suprimido» e «`False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA». A L-032 diz «o intervalo CADASTRADO sempre sai da jornada». A retirada da proibição anterior está expressa no 0015, e o BACKLOG da cópia atribui esse desconto à INTERVALO. [x_avais.txt:1] [x_avais.txt:2] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/BACKLOG.md:2863] [app/docs/PROMPTS.md:3651]

6. **DIVERGENCIA 3 — item (b), `False` cadastrado e `False` por default.** O 0015 trata `False` como decisão do cadastro e manda expor cadastro ausente. O 2130(b) veda «default fora do juiz». O LEIS vivo ainda registra o adiamento da leitura até haver cadastro com trilha, e o campo da cópia nasce com `default=False`. Fica sem critério explícito nesses avais como distinguir a escolha declarada do valor herdado. [x_avais.txt:2] [x_avais.txt:6] [x_leis_vivo.md:79] [app/escala/models.py:108] [app/ponto/motor_calculo_v2.py:925]

7. **CONFERE — item (c), SDF.** A L-031 (SDF) diz «o motor gera 0 min de intrajornada indenizada para ela, batida ou nao» e «sem esse cadastro a regra nao entra». O aval reproduz as condições de parcela fixa, cadastro e fatia seguinte. O texto original da cláusula 25, o cadastro vigente e a lista SDF estão [nao verificado]. [x_avais.txt:2] [x_avais.txt:4] [x_leis_vivo.md:81]

8. **DIVERGENCIA 4 — item (d), referência à porta do TXT.** O aval cita `folha/views.py:182` para «nunca tira o colab do mensal nem do TXT» e «a porta do export barra com a lista». Na cópia, a linha 182 chama o recálculo em leitura. A classificação vem na linha 187, a seleção de quem entra na 191 e a recusa do arquivo nas linhas 133–140. A referência citada identifica a carga, enquanto a garantia do aval envolve decisões posteriores. [x_avais.txt:2] [app/folha/views.py:133] [app/folha/views.py:140] [app/folha/views.py:182] [app/folha/views.py:187] [app/folha/views.py:191]

9. **DIVERGENCIA 5 — item (d), pendência que barra versus furo pagável.** O item diz genericamente que a pendência fica visível e «a porta do export barra com a lista». A L-033 diz que, com entrada e saída e só a marca de intervalo faltando, o dia «e PAGAVEL» e a pergunta segue «sem bloquear». A cópia tem essa isenção no leitor de retenção. Na c36, a sonda de 12x36 com dia julgado, `False` e sem ata de intervalo relata pendência que leva as rubricas a `nao_decide`. A fronteira entre pendência de cálculo e pergunta de intervalo fica ambígua no aval. O efeito final no TXT da c36 está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:83] [app/folha/export.py:1373] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

10. **DIVERGENCIA 6 — devolução dos intervalos à base na PAR.** O 0015 manda devolver «devido, tolerancia da pausa, nao batido, piso» à base e tirar os casos dos testes da PAR. A c36 ainda registra, no partido, **720 → 660 min de HE100** em feriado e **360 → 60 min de HE semanal**. Registra também saldo de pausa de **40 → 0 min** na sonda de cauda e **120 → 60 min** de indenização no caso de pares internos de 5 min. Os testes citados pelo verificador ainda fixam parte desses resultados de intervalo na PAR. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:21] [nao verificado]

11. **DIVERGENCIA 7 — pausa no partido contra a célula do dia.** O 0015 reserva as regras de pausa à INTERVALO. A L-020 diz «dia + marcos sao DADO com DNA congelado» e a L-061 manda o consumidor ler a célula/ata. A c36 relata um partido em que o vínculo do dia declara pausa vazia e o ramo mensal usa a janela do template para descontar **135 min**. O leitor de cadastro da cópia distingue a consulta com dia da consulta que retorna o padrão. [x_avais.txt:2] [x_leis_vivo.md:71] [x_leis_vivo.md:97] [app/ponto/juiz_batida.py:145] [app/ponto/juiz_batida.py:149] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15]

12. **DIVERGENCIA 8 — ordem de merge, DIFF e Opus.** O 0015 põe «merge integrado do comboio» antes do DIFF e do Opus. O 2130(d) exige ambos antes do pouso, e a L-107 exige merge e recarga no mesmo ato na árvore viva, com a opção de integrar primeiro em cópia. Fica ambíguo a qual árvore se refere o «merge integrado». A tabela de sobreposição do c44, o DIFF da competência 11 por empresa e o Opus final estão [nao verificado]. [x_avais.txt:4] [x_avais.txt:6] [x_leis_vivo.md:135] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

13. **CONFERE — base, Domínio e provas da obra.** A proibição sobre base em reais é compatível com o complemento, que deixa «o valor em reais» ao Domínio. O laudo identifica mudança de **2 h para 1 h** na entrada de intrajornada entregue ao Domínio, com exportador igual ao da base. Valor pago em reais [nao verificado]. O BACKLOG exige 29 casos, negativos e sombra, e a L-114 exige a bateria pela regra como certificado. A execução completa dessas provas está [nao verificado]. [x_avais.txt:4] [x_leis_vivo.md:80] [x_leis_vivo.md:156] [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## COMBOIO-PELA-REGRA-1012-2130

14. **CONFERE — liberação do motor dentro do escopo.** O BACKLOG vivo registra «motor livre no escopo, 4 invariantes». A emenda da L-126 retirou o motor da lista de proibições do Codex construtor. O V6 conserva o separador por classe, usa previsto + 4 h para C9, mantém 26 h como limite e veda porta nova. A referência histórica `turnos.py:66-82/1430` aponta para a família do teto na cópia, cujo cálculo está na linha 89 e cujo corte principal começa na linha 1430. O V2 de CORTES foi sucedido pela cadeia que o BACKLOG encerra no V6. O teor integral dos dois avais 2110/2120 substituídos está [nao verificado]. [x_avais.txt:6] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2829] [app/docs/PROMPTS.md:2852] [x_cortes_obra.txt:645] [app/ponto/turnos.py:73] [app/ponto/turnos.py:89] [app/ponto/turnos.py:1430] [x_leis_vivo.md:149]

15. **DIVERGENCIA 9 — invariante (a), publicação posicional de dia pelo motor.** O 2130 exige «nenhum juiz novo» e dia julgado. A L-115 dá à posição a decisão sobre a **saída**, e a L-002 exige a mesma autoridade nos leitores. Na sonda da c36, o juiz publicou `08–12`, `13–aberto` e `17–aberto`. O R3 acrescentou `(13h,17h): D` ao mapa de pares julgados. A base já creditava 240 min no aberto. O delta relatado é a atribuição de dia à dupla. [x_avais.txt:6] [x_leis_vivo.md:60] [x_leis_vivo.md:155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]

16. **DIVERGENCIA 10 — invariante (b), data civil ainda decide.** O 2130 diz «nenhuma data civil como fallback». A cópia usa `_ent.date()` na ausência de dia julgado e `entrada_local.date()` como default no laço mensal. Na c36, a sonda relata que o filtro por data civil da ata elimina o par `06h00–06h30` sem mapa antes que ele receba a anomalia de dia pendente. O laudo identifica esse filtro como herdado. [x_avais.txt:6] [app/ponto/motor_calculo_v2.py:1054] [app/ponto/motor_calculo_v2.py:2663] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]

17. **DIVERGENCIA 11 — invariante (b), herança que muda o dia publicado.** O 2130 exige dia julgado. Na sonda com `D 19h–D+1 07h` e `D+1 08h–12h`, o juiz publica `D+1` para o segundo par e o motor contabiliza em `D`. A cópia tem o ramo geral de herança de até 6 h. O corte RAMO2 escreve «no dia de feriado, a heranca vence a borda» para vão **menor que 6 h**. A fronteira do 2130 com a herança legada fora desse recorte fica ambígua. [x_avais.txt:6] [x_cortes_obra.txt:658] [app/ponto/motor_calculo_v2.py:2667] [app/ponto/motor_calculo_v2.py:2691] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [nao verificado]

18. **DIVERGENCIA 12 — invariante (b), “não sei” no par e zero declarado no fechamento.** O aval diz «sem dia julgado = “nao sei”». A L-102 dá a palavra «Sem turno pareado» aos leitores no recorte com ata, e a L-103 manda o fechamento escrever «ZERO por decisao» no seu recorte sem turno pareado. O aval deixa ambíguo se o `nao sei` pertence só ao dia do par ou se também muda o valor no fechamento. A c36 documenta que o par curto sem dia fica pendente e conserva 11 h de falta e um DSR perdido no dia obrigatório. [x_avais.txt:6] [x_leis_vivo.md:130] [x_leis_vivo.md:131] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3]

19. **DIVERGENCIA 13 — invariante (c), alcance de “indenização SÓ pela flag”.** A L-031 restringe a flag ao intervalo não batido. O complemento diz que a pausa batida a menor indeniza «qualquer que seja `TipoEscala.intervalo_indenizavel`». O 0015 expressa essa distinção em seus itens (a) e (b), enquanto a frase do 2130(c) deixa a restrição sem qualificador. A L-032 confirma o desconto do cadastrado na pré-assinalação. A referência interna ao art. 58 § 1º trata de variação de marcações, e o texto legal original está [nao verificado]. [x_avais.txt:2] [x_avais.txt:6] [x_leis_vivo.md:79] [x_leis_vivo.md:80] [x_leis_vivo.md:82] [app/ponto/motor_calculo_v2.py:48] [app/ponto/motor_calculo_v2.py:58]

20. **CONFERE — escritor de C9, guarda e rito de dinheiro.** `PeriodoCalculo.c9` com um escritor é compatível com a L-007, e o laudo da c36 registra um escritor. A proibição de mexer na `GUARDA_COMPETENCIA` é compatível com a L-113 × DINHEIRO 2. A cópia lista apenas 09/2026, e o laudo registra a mesma declaração nas três árvores comparadas. O 2130(d) exige DIFF e Opus antes do pouso. A L-113 exige DIFF de impacto publicado antes de ato de frota e aviso ao DP com os dois valores quando uma exportada mudar fora da guarda. O aval condiciona o pouso da TOLERANCIA ao comboio e manda devolver divergência de invariante ao chat. A ordem executada, o DIFF, eventual ato de dinheiro e o Opus estão [nao verificado]. [x_avais.txt:6] [x_leis_vivo.md:65] [x_leis_vivo.md:157] [x_leis_vivo.md:158] [app/ponto/services/fechamento.py:39] [app/ponto/services/fechamento.py:53] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

## 12/12 06:50 · sessao 6762a2a1cb56 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 13 | proximo: devolver os achados ao chat antes da proxima volta | onde: x_avais.txt:2

**CONFERE-NOITE-1112-0020 · PAR-PELO-TURNO.** Entrego o conteúdo de `r.md` nesta resposta em respeito à regra de somente leitura. Usei `x_leis_vivo.md` para a redação vigente e conferi as referências de código na cópia disponível. Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, código da c36 `2dd48c5e9`, suíte, DIFF de sombra e produção [nao verificado]. Os resultados atribuídos à c36 abaixo vêm do laudo anexo. `x_backlog_linha.txt:1` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

## COMBOIO-ESCOPO-1112-0015

- **CONFERE — (a), batida a menor.** A L‑031 (complemento) diz “O DEVIDO e o do CADASTRO (30 min […] ou 60 min). SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia” e manda indenizar a pausa batida a menor qualquer que seja a flag, com adicional de 50%. Com 60 devidos e 59 batidos, o suprimido é **1 min**. A cópia ainda usa `max(cadastro, piso)` e zera suprimidos de até 10 min. Esses são os comportamentos anteriores à cura que o aval atribui à INTERVALO. A tabela do `verif_c44` item 10 e o inteiro teor da CCT [nao verificado]. `x_avais.txt:2–4` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2077–2084` · `app/ponto/motor_calculo_v2.py:3074–3092`
- **CONFERE — (b), polaridade da flag.** A L‑031 diz “`True` = indeniza so o suprimido” e “`False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA”. A L‑032 diz que “o intervalo CADASTRADO sempre sai da jornada”. O 0015 substitui expressamente o 2335 inteiro. A ressalva do laudo c36 que ainda atribui ao 2335 a reserva do não batido fica sem força para definir o escopo atual. `x_avais.txt:1–3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8`
- **DIVERGÊNCIA 1 — (a)/(b), contrato V2 da INTERVALO.** O registro do V2 manda “dia sem batida de intervalo = deduz o cadastrado, intra 0, sem cobranca” e “batido curto = como hoje”. O 0015 manda pergunta com `False`, indenização do suprimido com `True` e, para pausa batida a menor, devido cadastrado sem tolerância. A substituição expressa do 0015 nomeia o 2335. A atualização dessas cláusulas no registro do V2 [nao verificado]. `x_avais.txt:1–2` · `app/docs/BACKLOG.md:2863`
- **DIVERGÊNCIA 2 — (b), flag declarada e default indistinguíveis.** O aval faz `False` decidir o pré-assinalado. O estado vivo da L‑031 registra leitura “adiada ate virar cadastro com trilha”. Na cópia, o campo nasce com `default=False` e a ata usa `getattr(..., False)`. O 0015 deixa em aberto como distinguir um `False` declarado de um `False` herdado ou de uma flag ausente, distinção que muda indenização e pergunta. `x_avais.txt:2` · `x_leis_vivo.md:79` · `app/escala/models.py:106–110` · `app/ponto/juiz_batida.py:425–431`
- **CONFERE — (c), SDF e piso do par interno curto.** A L‑031 (SDF) diz “0 min de intrajornada indenizada […] batida ou nao” e exige cadastro com nome e leitor, em fatia posterior. Para `S01:00/E01:02`, a cópia exclui do gozo pares abaixo de **15 min** e documenta o caso de **60 em vez de 58**. O serviço de piso declara papel de leitura. O cadastro SDF efetivo, a CCT aplicável por empresa e a identificação do serviço com o rótulo `AUDITA-252` [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:64` · `x_leis_vivo.md:81` · `app/ponto/turnos.py:482` · `app/ponto/turnos.py:516–529` · `app/ponto/motor_calculo_v2.py:2145–2159` · `app/ponto/services/piso_intervalo.py:1–14`
- **DIVERGÊNCIA 3 — (d), trava de export para pendência de pausa.** O 0015 diz “pendencia ou cadastro ausente […] a porta do export barra com a lista”. A L‑033 diz que o dia com entrada e saída batidas e só a pausa faltando é “PAGAVEL” e que a pergunta segue “sem bloquear”. A cópia aplica a isenção em `nao_retem_pela_pausa`. O aval deixa em aberto se a ordem de barrar inclui essa pergunta ou somente uma pendência que impeça decidir o pagamento. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1284–1299` · `app/folha/export.py:1368–1375`
- **DIVERGÊNCIA 4 — (d), alcance da referência `folha/views.py:182`.** O aval cita a linha para “nunca tira o colab do mensal nem do TXT”. A linha faz recálculo **somente leitura**. O portão é chamado em `:133–140`, a classificação vem em `:185–188`, e a cópia pode excluir a linha por `cadastro_zero` ou `furo_espelho`. A referência comprova de onde a view obtém a apuração. A permanência no mensal e no universo elegível do TXT é uma exigência do aval que essa linha, sozinha, deixa sem prova. `x_avais.txt:2` · `app/folha/views.py:133–140` · `app/folha/views.py:181–188` · `app/folha/export.py:1075–1089` · `app/folha/export.py:819–833`
- **DIVERGÊNCIA 5 — PAR, alcance do recorte e dos testes.** “Esses casos saem dos testes dela” e “A PAR fica so com” admitem retirar provas que o V6 ainda exige. O V6 manda conservar o separador pausa × jornada por classe, publicar C9 acima de previsto + 4 h, manter o corte de 26 h e provar os **29 casos** com papéis e negativos, pelas portas existentes. Fica ambíguo quais casos de intervalo saem quando o mesmo cenário prova um papel de batida, a geometria ou C9. O corte de cadastro de teto do V2 é histórico na cadeia V2 → V3 → V6. `x_avais.txt:3` · `x_backlog_linha.txt:1` · `x_cortes_obra.txt:645` · `app/docs/PROMPTS.md:2829` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:73–89` · `app/ponto/turnos.py:1430–1460`
- **DIVERGÊNCIA 6 — PAR c36, pausa não batida e célula soberana.** O 0015 devolve o não batido à base na PAR. O laudo c36 registra no Partido **720 → 660 min** trabalhados e de HE100 em feriado e **360 → 60 min** de HE semanal. Registra ainda **135 min** descontados pelo template quando a célula do dia declara pausa vazia. O desconto foi autorizado para a **INTERVALO** no TRES‑ESCONDIDAS item 3. Na cópia, o juiz distingue expressamente “dia sem pausa no dna”. `x_avais.txt:2–3` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15` · `app/docs/PROMPTS.md:3651` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:407–419`
- **DIVERGÊNCIA 7 — PAR c36, pausa batida, devido e piso.** O 0015 manda devolver esses resultados à base. O laudo c36 registra indenização **60 → 40** na pausa da cauda, **40 → 0** ao passar de 20 a 51 min abatidos e **120 → 60** com dois vãos de 5 min, embora ambos continuem valendo zero gozo. Registra ainda **0 → 20 min** no comercial agregado e **40 → 0** ao trocar o dia consultado para o devido. A cópia confirma que a indenização usa o gozo dentro da base e que a saída do Domínio lê `horas_intra_indenizada`. Base em reais e pagamento do Domínio [nao verificado]. `x_avais.txt:2–4` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10–11` · `app/docs/PROMPTS.md:3071` · `app/ponto/motor_calculo_v2.py:3074–3092` · `app/folha/export.py:453–462`
- **DIVERGÊNCIA 8 — PAR c36, publicação sem veredito e pendência em excesso.** O aval põe na PAR a pendência no Partido e a publicação sem veredito. No 12×36 com **dia julgado**, **720 min trabalhados**, **660 previstos**, flag `False` e sem ata de intervalo, o laudo diz que a c36 põe a intra e a HE em zero e leva ambas a `nao_decide`. Na base da sonda eram **60 min de intra e 60 min de HE**. A pendência de intervalo passa a suspender a HE de um par com dia já julgado. A L‑033 mantém pagável o furo só de pausa e a L‑097 rege a pendência de HE. O controle do Partido de **180 min de HE100** voltou a publicar, segundo o mesmo laudo. `x_avais.txt:3` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13` · `x_leis_vivo.md:83` · `x_leis_vivo.md:117`
- **DIVERGÊNCIA 9 — ordem de integração, DIFF e Opus.** O 0015 escreve “merge integrado […] → DIFF sombra […] → opus final”. O 2130 exige DIFF e Opus antes do pouso. A L‑126 põe o Opus antes do pouso pelo Code e a L‑107 liga o merge na árvore viva ao deploy no mesmo ato. “Merge integrado” fica ambíguo entre integração em cópia e merge de pouso. O DIFF por empresa **2, 3 e 4** e a lista SDF são entregas do aval. A bateria dos 29 casos segue como prova do V6 e o DIFF mede impacto pela L‑114. `x_avais.txt:4` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:135` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` [nao verificado]

## COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — liberação do motor por escopo.** O `!` explícito satisfaz a exigência para tocar o motor. O 2130 limita a permissão às três obras e substitui nominalmente os itens 1, 2 e 4 do 2110 e o 2120. O backlog vivo também registra a troca de lista de linhas por quatro invariantes. Inteiro teor dos dois textos substituídos e entrega do texto correto ao `verif_c44` [nao verificado]. `x_avais.txt:1` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `CLAUDE.md:118–119` · `x_leis_vivo.md:62`
- **DIVERGÊNCIA 10 — (a)/(b), segundo sítio publicando dia de par.** O 2130 diz “nenhum juiz novo” e “sem dia julgado = ‘nao sei’”. Na sonda c36, o juiz publicou `08–12`, `13–aberto` e `17–aberto`, e o motor publicou `(13h,17h): D` no mapa dos pares julgados. A L‑115 autoriza a saída posicional depois da pausa fechada. A cópia mostra o uso da borda para crédito do realizado. O acréscimo descrito pelo laudo é a publicação do **dia da dupla** pelo motor quando o juiz do par não publicou essa dupla. `x_avais.txt:6` · `x_leis_vivo.md:60` · `x_leis_vivo.md:69` · `x_leis_vivo.md:97` · `x_leis_vivo.md:155` · `app/ponto/motor_calculo_v2.py:2810–2839` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:5`
- **DIVERGÊNCIA 11 — (b), data civil no filtro e na apuração.** O 2130 veda a data civil como fallback. A cópia ainda usa `localizar(e).date()` no filtro da ata e `entrada_local.date()` na atribuição mensal quando falta chave. Na c36, o laudo registra que **06h00–06h30** sem mapa some diante da ata válida **08h00–17h00** do mesmo dia civil, antes de acusar pendência. O controle sem mapa para **08h00–08h30** e **07h00–07h15** preservou **11 h de falta e um DSR perdido**. A L‑103 trata do zero declarado no realizado do dia sem turno, enquanto a L‑085 trata do dia da jornada e a L‑088 exige o previsto daquele dia para a falta. `x_avais.txt:3` · `x_avais.txt:6` · `app/ponto/motor_calculo_v2.py:727–735` · `app/ponto/motor_calculo_v2.py:2659–2667` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122` · `x_leis_vivo.md:131` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–6`
- **DIVERGÊNCIA 12 — (a)/(b), precedência entre o dia das duas pontas e a herança.** O 0015 remete ao julgamento das duas pontas sob o 2130(a)/(b). O corte RAMO2‑LEI‑A manda, **no feriado**, herdar a jornada com vão **menor que 6 h**. Na cópia, o motor pode reatribuir a data com `0 <= vão <= 6 h`. O laudo dá o caso `D 19h–D+1 07h` e `D+1 08h–12h`, com o segundo par julgado em `D+1` e contabilizado em `D`. Os textos deixam em aberto o alcance da herança quando as duas pontas já têm outro dia julgado fora do recorte explícito do feriado, inclusive na igualdade de 6 h. `x_avais.txt:3` · `x_avais.txt:6` · `x_cortes_obra.txt:658` · `app/ponto/motor_calculo_v2.py:2629–2638` · `app/ponto/motor_calculo_v2.py:2665–2691` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`
- **DIVERGÊNCIA 13 — (c), “indenizacao SO pela flag”.** A frase sem qualificação do 2130 contraria a L‑031 (complemento) e o 0015(a), que mandam indenizar a **pausa batida a menor** “qualquer que seja `TipoEscala.intervalo_indenizavel`”. A L‑031 original circunscreve a flag ao **não batido**, e a L‑032 atribui o desconto ao intervalo cadastrado. A remissão ao art. 58 §1 está registrada para tolerância de **atraso e HE**, com regra **5/10** na ausência de valor do sindicato e vedação expressa de mexer na tolerância de intra naquela obra. O texto legal externo [nao verificado]. `x_avais.txt:2` · `x_avais.txt:6` · `x_leis_vivo.md:79–82` · `app/docs/PROMPTS.md:3635`
- **CONFERE — (d), C9, GUARDA e restrições de pouso.** O laudo c36 registra **um escritor** de `PeriodoCalculo.c9` e a mesma guarda nas três cópias examinadas pelo verificador. Na cópia disponível, a lista C9 lê o carimbo do pareador e tem sua própria lavra por `MetricaSnapshot`. A `GUARDA_COMPETENCIA` tem a linha **09/2026** e o código consulta exportação vigente para determinar as empresas guardadas. O 2130 veda tocar a guarda e mantém TOLERÂNCIA atrás do comboio, conforme a fila registrada. O DIFF em sombra e o Opus são exigências expressas do comboio. Aplicação de DINHEIRO à comp 11 depende do estado efetivo da competência [nao verificado]. “Segue a fila” e “PAREI so em lei ou !” conferem com a conduta escrita. `x_avais.txt:4` · `x_avais.txt:6` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23` · `x_leis_vivo.md:65` · `x_leis_vivo.md:140` · `x_leis_vivo.md:157–158` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:110–116` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/services/fechamento.py:1866–1878` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `app/docs/BACKLOG.md:1834` · `CLAUDE.md:168–176`

## 12/12 06:45 · sessao d5d31eabd6b4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: PAREI, devolver ao chat a referência da regra (d) antes da próxima volta do construtor | onde: x_avais.txt:3

# PAR-PELO-TURNO — conferência do aval 0115

**Uma divergência da classe AVAL.** As oito divergências do 0105 receberam tratamento no novo texto. A regra (d) introduziu uma referência incorreta ao identificar a função de montagem do TXT. [x_avais.txt:1–4] [x_confere_0105_r.md:7–21] [app/folha/views.py:231–237]

## 1. Divergência do AVAL

### D1 — Regra (d), função identificada como porta do export

O 0115 declara literalmente “a porta do export (classificar_export/montar_linhas) NAO muda no comboio”. [x_avais.txt:3]

| Referência | Conferência na cópia |
|---|---|
| `classificar_export` | **CONFERE.** “Fatia 1 - veredito read-only do export Dominio, por colaborador.” A view consome esse veredito. [app/folha/export.py:869–878] [app/folha/views.py:184–188] |
| `montar_linhas` | **DIVERGE.** A função existe em `retrato_folha.py`. Sua descrição é “o universo da competencia, uma linha por pessoa”. O lavrador do retrato a chama. [app/folha/retrato_folha.py:1175–1185] [app/folha/management/commands/lavrar_retrato_folha.py:62–68] |
| Montagem efetiva do TXT | A função chama-se `montar_linhas_export`. Sua descrição diz “AUTORIDADE UNICA das linhas do TXT”. A view importa e chama essa função. [app/folha/export.py:795–799] [app/folha/views.py:231–237] |

A referência do aval nomeia uma função real de outra finalidade. Fica ambíguo para o construtor qual dos dois sítios está abrangido pela proibição literal de mudança. A L-004 estabelece “ESCOPO DO AVAL E LITERAL”. [x_avais.txt:3] [x_leis_vivo.md:62]

**A proibição de criar colaborador sumido por exceção ou `continue` confere.** O erro de referência acima é o único achado contado. A ocorrência específica da c44 está [nao verificado]. [x_avais.txt:2–3] [app/ponto/services/fechamento.py:1529–1537]

## 2. Conferência item por item

| Item | Veredito e fundamento |
|---|---|
| Hierarquia e escopo | **CONFERE.** O 0115 substitui o 0105 inteiro. O BACKLOG registra o 2130 com motor livre no escopo. O V6 mantém antecipação e prorrogação na mesma jornada, separador por classe, previsto + 4 h como C9, limite de 26 h e nenhuma porta nova. O corte V2 anterior já distinguia jornada de HE automática. [x_avais.txt:1–2] [x_backlog_linha.txt:1] [x_cortes_obra.txt:645] [app/docs/PROMPTS.md:2852] [CLAUDE.md:119] |
| 2130(a), juiz único | **CONFERE.** A L-002 exige a mesma autoridade. A L-087 determina que “o papel (E/S) sai da ata contra o DNA congelado”. A L-115 atribui a saída pela posição depois de pausa fechada. O 0115 explicita juiz único na PAR. [x_avais.txt:1,4] [x_leis_vivo.md:60,121,155] [x_confere_0105_r.md:11] |
| 2130(b), dia do par | **CONFERE.** A L-085 estabelece “A JORNADA PERTENCE AO DIA DE INICIO”, inclusive para feriado e DSR. O 0115 determina “motor le o D+1 do juiz” e “sem data civil”. A L-115 decide o papel da última batida. A publicação independente do dia pelo R3 fica como trabalho do construtor. [x_avais.txt:4] [x_leis_vivo.md:119,155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5–6] |
| Herança de jornada | **CONFERE quanto à autoridade.** O corte RAMO2 determina “intervalo menor que 6 h entre pares = mesma jornada” no feriado. Os cortes posteriores identificam o dono do predicado geral, preservam a borda inclusiva na extração e reservam as 6 h exatas para fatia própria. O 0115 manda o motor consumir o dia do juiz. A natureza de feriado da sonda c36 está [nao verificado]. [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481,3497–3498,3579,3609] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| Falta, DSR e órfã | **CONFERE.** A L-088 diz “falta e dia previsto sem trabalho e sem justificativa”. A L-085 inclui o DSR. A c36 documenta 11 h de falta e um DSR perdido no caso sem par julgado, mantendo a órfã fora dos pares. [x_avais.txt:4] [x_leis_vivo.md:119,122] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3,20] [app/ponto/adaptador_motor.py:60–70] |
| Pendência no partido e publicação | **CONFERE pela L-097 emendada.** A lei distingue a classificação da HE, a cauda trabalhada, a folga comum pendente e o feriado com escala certa, que “paga direto pelo ciclo”. Também distingue consulta vazia `{}` de consulta ausente `None`. A remissão expressa do 0115 delimita a publicação sem decisão de HE, preservando a exigência de dia julgado. [x_avais.txt:4] [x_leis_vivo.md:117] [app/ponto/motor_calculo_v2.py:1643–1654] [app/ponto/calculador/regras.py:370–376] |
| Intervalo fora da PAR | **CONFERE.** O texto geral “intervalo volta a base” abrange os três deltas nomeados e os demais deltas de intervalo documentados na c36. A L-031 complemento atribui expressamente a cura à INTERVALO-PRE-ASSINALADO-CONTRATO. [x_avais.txt:3–5] [x_leis_vivo.md:80] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11,15,21] |
| INTERVALO (a) | **CONFERE.** A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. `intervalo_cadastrado` efetivamente consulta a lista `tipo_escala.pausas_do_dia(...)`. O 0115 remete à lista para julgamento individual. [x_avais.txt:3] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:136–168] |
| INTERVALO (b) | **CONFERE pelo conjunto do contrato.** A L-031 registra “leitura da flag adiada”. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. O V2 explicita “deduz o cadastrado, intra 0”. O corte do miolo estabelece “sem resposta ou recusada [...] indeniza”. O corte das 11:15 inclui a duração padrão de 60 min sem janela fixa. A L-020 protege o DNA congelado. [x_avais.txt:3] [x_leis_vivo.md:71,79,82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] [app/docs/PROMPTS.md:3651] |
| INTERVALO (c), SDF | **CONFERE.** A lei viva manda gerar “0 min de intrajornada indenizada para ela, batida ou nao” e exige cadastro com nome e leitor. O uso do nome no aval fica limitado à lista de homologação. Cadastro efetivamente vigente [nao verificado]. [x_avais.txt:3] [x_leis_vivo.md:81] |
| INTERVALO (d), retenção | **CONFERE no conteúdo, com a D1 na referência.** A L-033 mantém pagável o dia com E/S e furo exclusivo de pausa. A cópia tem a isenção de retenção e decisões individuais de exclusão por outros motivos. O 0115 preserva a porta existente. [x_avais.txt:3] [x_leis_vivo.md:83] [app/folha/export.py:1075–1089,1270–1299,1368–1375] [app/folha/porta_export.py:530–537] |
| O316 e piso curto | **CONFERE.** O316 item 4 diz “par de 0 ou 1 min e marco sobrando, nao par”. A constante é 60 s e o predicado usa `<=`. O piso de gozo é 15 min. O teste com S01:00/E01:02 exige 60 min indenizados naquele caso. [x_avais.txt:3] [app/docs/PROMPTS.md:1259] [app/ponto/management/commands/detectar_par_relampago.py:13] [app/ponto/turnos.py:124–138,478–482,525–529] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| 2130(c), tolerância e C9 | **CONFERE no recorte comum.** A L-031 complemento afasta tolerância da pausa curta. A L-095 preserva o valor lavrado. O corte de tolerância exclui `TOLERANCIA_INTRA_MIN`. O C9 vem do juiz do turno, com escritor único. [x_avais.txt:5] [x_leis_vivo.md:65,80,115] [app/docs/PROMPTS.md:3635,3658,3667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] |
| 2130(d), exportada e dinheiro | **CONFERE no recorte da PAR.** O V6 proíbe exportada nesta obra. A L-113 × DINHEIRO 2 identifica a guarda de 09/2026, confirmada na cópia. O ESPELHO-ONLINE determina lista ao DP no ato e “sem TXT de reposicao”. A opção `--motivo-exportada` existe e sua ajuda diz “Sem ela, competencia exportada recusa”. A execução dessa recusa ainda é trabalho do construtor da FOLHA. [x_avais.txt:6] [x_leis_vivo.md:157–158] [app/docs/PROMPTS.md:2852] [app/docs/CORTES.md:663] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132] |
| “Pronto em cada uma” | **CONFERE.** A L-114 atribui à bateria a certificação e ao DIFF a medição de impacto. O 0115 ordena bateria verde → verificador sem bloqueio → DIFF sombra da comp 11 por empresa 2, 3 e 4 → Opus final. Permanecem os 29 casos, papéis das batidas, negativos e antes × depois exigidos pelo V6. [x_avais.txt:8] [x_leis_vivo.md:149,156] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [CLAUDE.md:153–159] | [nao verificado]
| INSTRUMENTO e fila | **CONFERE.** A L-105 estabelece “produto pousa primeiro, instrumento em pouso proprio”. A parada por lei ou `!` preserva a continuidade das demais obras. [x_avais.txt:7–8] [x_leis_vivo.md:133,140] [CLAUDE.md:168–177] | [nao verificado]

O texto integral autônomo dos quatro invariantes do 2130 está [nao verificado]. A conferência acima alcança os trechos reproduzidos na conferência anterior, o BACKLOG e o laudo c36. [x_backlog_linha.txt:1] [x_confere_0105_r.md:9–15,27–34] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–6,19–23]

## 3. Destino das oito divergências do 0105

| Nº anterior | Situação no 0115 |
|---|---|
| **1. Universo do TXT e bloqueio do lote** | **RESOLVIDO** por “a porta do export [...] NAO muda no comboio” e “nao pode criar colab sumido por excecao ou continue”. A nova referência incorreta é a D1 desta conferência. [x_confere_0105_r.md:7] [x_avais.txt:3] |
| **2. Publicação sem veredito** | **RESOLVIDO** por “publicacao sem veredito pela L-097”. A lei escrita distingue HE pendente, feriado elegível e consulta efetivamente realizada. O bloqueio excessivo da c36 fica com o construtor. [x_confere_0105_r.md:9] [x_avais.txt:4] [x_leis_vivo.md:117] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] |
| **3. Dia publicado pelo R3** | **RESOLVIDO** por “dia do par (L-085, L-115, juiz unico)”. A atribuição feita pelo R3 na c36 é trabalho do construtor. [x_confere_0105_r.md:11] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] | [nao verificado]
| **4. Data civil antes da pendência** | **RESOLVIDO** pela expressão “sem data civil” agora dentro da própria PAR. A eliminação do fallback herdado é trabalho do construtor. [x_confere_0105_r.md:13] [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735,2660–2664] |
| **5. Herança de dia fora do juiz** | **RESOLVIDO** por “motor le o D+1 do juiz”. A reatribuição observada na c36 é trabalho do construtor. A borda exata de 6 h continua identificada em fatia própria. [x_confere_0105_r.md:15] [x_avais.txt:4] [app/docs/TICKETS.md:1205–1206] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| **6. Leitor de intervalo** | **RESOLVIDO** por “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le”. A lista existe. A agregação e a queda nos campos gerais são comportamentos da cópia a tratar na INTERVALO. [x_confere_0105_r.md:17] [x_avais.txt:3] [app/ponto/juiz_batida.py:153–180] [app/escala/models.py:298–308,1177–1219] |
| **7. Fundamento do zero indenizado** | **RESOLVIDO** pela separação expressa entre flag adiada, ausência integral e uma ponta batida. O zero consta literalmente do contrato V2. A L-032 isolada fundamenta o desconto. [x_confere_0105_r.md:19] [x_avais.txt:3] [x_leis_vivo.md:79,82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] |
| **8. TOLERANCIA 07** | **RESOLVIDO** por “diferenca > 0 no DIFF = PAREI com numero”. O corte 529 contém literalmente “diferenca > 0 = PAREI com numero”. [x_confere_0105_r.md:21] [x_avais.txt:5] [app/docs/CORTES.md:529] |

## 4. Trabalho do construtor — fora da contagem

### PAR

- **Fecho e C9.** A cópia ainda usa previsto + 4 h para separar pares nos três caminhos de fecho, e o publicador lê pares separados pelo teto. [app/ponto/turnos.py:1070–1078,1161–1168,1437–1463] [app/ponto/services/teto_na_lista.py:68] [nao verificado]
- **R3.** A c36 publica `(13h,17h): D` para a dupla que o juiz devolveu em dois abertos. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]
- **Filtro da ata.** A data civil ainda pode eliminar o par sem mapa antes da pendência. [app/ponto/motor_calculo_v2.py:727–735] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **Laço mensal.** A cópia usa `entrada_local.date()` na ausência de dia do juiz. [app/ponto/motor_calculo_v2.py:2660–2664]
- **Herança.** O motor reatribui o dia anterior pelo vão de até 6 h, inclusive no caso em que a c36 registra D+1 pelo juiz. [app/ponto/motor_calculo_v2.py:2665–2691] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **Intervalo no partido.** Retorno à base dos deltas 720→660 e 360→60 documentados no laudo. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]
- **Pausa batida e cauda.** Retorno à base dos deltas 60→40, 40→0 e da agregação comercial 0→20. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10]
- **Piso e Domínio.** Retorno à base do delta 120→60 min e da entrada de 2 h→1 h. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11]
- **Célula sem pausa.** A c36 descontou 135 min pelo template em dia cujo vínculo não declarou pausa. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15] [app/escala/models.py:1213–1219]
- **Pendência excessiva.** O 12×36 com dia julgado e furo exclusivo de intervalo perdeu as duas rubricas de 60 min na c36. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] [x_leis_vivo.md:83]
- **Regra (d).** O fechamento contém captura por colaborador seguida de `continue` quando `propagar_falha` está desligado. O efeito específico da c44 está [nao verificado]. [app/ponto/services/fechamento.py:627–632,1529–1537]

### Outras obras, somente nas interfaces conferidas

- **INTERVALO.** O leitor ainda soma múltiplas janelas e consulta campos gerais nos demais casos. [app/ponto/juiz_batida.py:159–180]
- **INTERVALO.** A cópia mantém `max(cadastro, piso)` e tolerância de 10 min na indenização. [app/ponto/motor_calculo_v2.py:66–69,2077–2084,3080–3092]
- **FOLHA.** O comando aceita motivo vazio, omite o argumento na chamada e o serviço admite a trilha `'(sem motivo declarado)'`. [app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132] [app/ponto/services/fechamento.py:728–739]

## 5. Limites da conferência

- O índice da cópia passa da L-031 diretamente à L-032. Os verbetes complemento e SDF constam do índice vivo fornecido, utilizado nesta conferência. [app/docs/LEIS.md:79–81] [x_leis_vivo.md:79–83]
- Identidade Git independente do hash `effbd15e44a89011d33a5620407b7ad195525e00`, conteúdo da c37 e evidência específica da c44 [nao verificado].
- Matriz individual dos 29 casos, negativos completos, suíte, DIFF sombra da competência 11 por empresa e Opus final [nao verificado]. [x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:8] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

**Veredito final: PAREI na classe AVAL, com um achado, restrito à identificação da função na regra (d).** [x_avais.txt:2–3] [app/folha/retrato_folha.py:1175–1185] [app/folha/views.py:231–237]

## 12/12 06:41 · sessao 4e6e2b6d5cd6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver as divergências da classe AVAL antes da próxima volta | onde: x_avais.txt:2

## Divergências da classe AVAL

1. **PENDÊNCIA E PUBLICAÇÃO NO PAR.** O aval manda manter “pendência no partido e publicação sem veredito pela L-097”, mas não identifica qual veredito pode faltar nem qual pendência segura a rubrica. A L-097 descreve a janela de HE e seu bloqueio, mas não especifica essa relação para cada publicação da PAR. **Segue ambíguo para o construtor.** [x_avais.txt:3] [x_leis_vivo.md:117] [x_confere_0105_r.md:23]

2. **ZERO INDENIZADO NO INTERVALO NÃO BATIDO.** O aval atribui à L-032 o resultado “0 indenizado”, mas essa lei diz que o intervalo cadastrado sai da jornada; não declara esse resultado. A L-031 diz que, para intervalo não batido, a flag decide entre indenizar o suprimido ou não indenizar. Como o aval adia a leitura da flag e não limita o “0 indenizado” ao caso `False`, seu alcance contradiz a L-031 ou fica ambíguo. [x_avais.txt:2] [x_leis_vivo.md:79–82] [x_confere_0105_r.md:41]

3. **INTERVALOS MÚLTIPLOS.** O aval diz que cada pausa será julgada pela lista que `intervalo_cadastrado` já lê, sem juiz novo, mas não esclarece como julgar cada pausa quando essa função soma as durações das janelas cadastradas. O código soma as janelas quando há mais de uma. Fica sem especificação se a unidade de avaliação é cada pausa ou o total cadastrado. [x_avais.txt:2] [app/ponto/juiz_batida.py:153–168] [x_confere_0105_r.md:15]

## Itens comuns

- **Hierarquia:** confere; o aval declara LEIS.md vivo acima do corte e do dossiê/BACKLOG/brief. [x_avais.txt:1] [x_backlog_linha.txt:1]
- **Invariantes do 2130:** o texto integral do 2130 e a identidade Git da cópia estão [nao verificado]. O aval afirma que conserva quatro invariantes, mas a conferência independente do texto integral não é possível com o material fornecido. [x_avais.txt:1] [x_confere_0105_r.md:12]
- **Regra (d):** o aval determina que a porta do export não mude e proíbe criar colaborador ausente por `exception` ou `continue`. Isso resolve a ambiguidade anterior sobre a introdução de exceções na porta, embora a porta da cópia ainda classifique linhas como `fora` por `cadastro_zero` e `furo_espelho`; esse estado do código é trabalho do construtor. [x_avais.txt:2] [app/folha/export.py:1075–1089] [x_confere_0105_r.md:17]
- **“Pronto em cada uma”:** confere com a sequência descrita no aval: bateria pela regra, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 e Opus final. A execução desses passos está [nao verificado]. [x_avais.txt:7]

## Divergências da conferência anterior

| Nº anterior | Situação no aval atual |
|---|---|
| 1 · Export e universo do TXT | **RESOLVIDO pelo aval:** “a porta do export [...] NÃO muda” e “o comboio não pode criar colab sumido por exceção ou continue”. A aplicação efetiva segue como trabalho do construtor. [x_avais.txt:2] [x_confere_0105_r.md:15–17] |
| 2 · Publicação sem veredito | **SEGUE ABERTO:** o aval repete “publicação sem veredito pela L-097”, sem indicar qual veredito pode faltar nem qual pendência segura a rubrica. [x_avais.txt:3] [x_confere_0105_r.md:23] |
| 3 · Dia publicado pelo R3 | **RESOLVIDO pelo aval:** “fica com dia do par (L-085, L-115, juiz único: motor lê o D+1 do juiz)”. [x_avais.txt:3] [x_confere_0105_r.md:33] | [nao verificado]
| 4 · Data civil no filtro da ata | **RESOLVIDO pelo aval:** o item PAR diz “sem data civil” e TOLERÂNCIA 04 repete a regra. A correção efetiva no filtro continua como trabalho do construtor. [x_avais.txt:3–4] [x_confere_0105_r.md:35] |
| 5 · Herança de dia fora do juiz | **RESOLVIDO pelo aval quanto ao dia publicado:** determina que o motor leia o D+1 do juiz. A mudança geral do limite de seis horas não é determinada por esse trecho; o corte citado atribui a regra geral à obra RAMO2-HERANCA-VAO. [x_avais.txt:3] [x_cortes_obra.txt:658] [x_confere_0105_r.md:37] | [nao verificado]
| 6 · Leitor do intervalo e contrato | **SEGUE ABERTO:** o aval aponta a lista lida por `intervalo_cadastrado`, mas não especifica como a avaliação separada de cada pausa convive com a soma das janelas múltiplas feita pela função. [x_avais.txt:2] [app/ponto/juiz_batida.py:153–168] [x_confere_0105_r.md:39] |
| 7 · Zero indenizado para intervalo não batido | **SEGUE ABERTO:** o aval atribui o zero à L-032 e não restringe o caso à flag `False`; a L-031 mantém a flag como decisiva para intervalo não batido. [x_avais.txt:2] [x_leis_vivo.md:79–82] [x_confere_0105_r.md:41] |
| 8 · TOLERÂNCIA 07 e corte 529 | **RESOLVIDO pelo aval:** agora diz literalmente “diferença > 0 no DIFF = PAREI com número”, conforme o critério do corte 529. [x_avais.txt:4] [x_cortes_obra.txt:529] [x_confere_0105_r.md:43] |

## Trabalho do construtor

- Corrigir o filtro herdado da ata para não usar data civil como fallback. [app/ponto/motor_calculo_v2.py:727–735]
- Implementar no código a regra de dia do par indicada pelo aval. [app/ponto/motor_calculo_v2.py:2659–2691]
- Implementar as regras de intervalo e verificar seus efeitos no cálculo. [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3075–3092]
- Verificar a aplicação da regra do export na cópia. [app/folha/export.py:1075–1089] [app/folha/export.py:1322–1338]
- Bateria, verificador, DIFF sombra e Opus final: execução e resultados [nao verificado]. [x_avais.txt:7]

## 12/12 06:39 · sessao 1480cfc76ae8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver os dois pontos do aval ao chat antes da próxima volta | onde: x_avais.txt:2,5

A conferência encontrou **duas divergências da classe AVAL**: uma contradição com o LEIS.md vivo e uma referência de função que não corresponde ao nome na cópia. As diferenças de implementação e os resultados da c36 estão separados como trabalho do construtor e não entram na contagem. A identidade Git do hash informado está [nao verificado]: a cópia disponível não contém metadados Git. [x_avais.txt:1–2] [x_leis_vivo.md:158] [app/folha/export.py:795]

## Divergências do aval

1. **FOLHA — TXT de reposição contraria a hierarquia declarada.** O aval determina, para exportada fora da guarda, “sem TXT de reposição” pelo ESPELHO-ONLINE. O corte citado de fato diz isso, mas a **L-113 × DINHEIRO 2 do LEIS.md vivo** diz que, fora da guarda, “o TXT novo substitui e o anterior fica guardado”. O próprio aval estabelece LEIS.md vivo acima de corte; portanto, não é possível dar precedência ao corte apenas por ser posterior. O tratamento do TXT fica contraditório para o construtor. [x_avais.txt:1,5] [x_leis_vivo.md:158] [app/docs/CORTES.md:663]

2. **Regra (d) — nome da função de montagem.** O aval identifica a porta como `classificar_export/montar_linhas`; na cópia, existem `classificar_export` e **`montar_linhas_export`**. Assim, a referência literal `montar_linhas` não confere com a função da cópia. A intenção de preservar a porta está expressa, mas a identificação do sítio precisa ser corrigida no aval. [x_avais.txt:2] [app/folha/export.py:795] [app/folha/export.py:869]

## Conferência dos itens comuns e da PAR

- **Hierarquia e invariantes do 2130:** a hierarquia está expressa e o BACKLOG registra motor livre **no escopo**; o V6 mantém separador por classe, C9, limite de 26 horas e ausência de porta nova. O texto autônomo integral do 2130 está [nao verificado]; a conferência dos quatro invariantes usa o aval e as transcrições das conferências fornecidas. [x_avais.txt:1] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_confere_0105_r.md:15]

- **Dia do par e publicação:** L-085 atribui a jornada pelo início; L-115 trata a última batida após pausa fechada como saída posicional; L-097 distingue a decisão de HE e permite pagamento direto do feriado pelo ciclo com escala certa. O aval mantém o dia no juiz e a publicação pela L-097. A existência de dia julgado e a decisão de HE são perguntas distintas; a atribuição de dia pelo R3 na c36 é trabalho do construtor, listado abaixo. [x_avais.txt:3] [x_leis_vivo.md:117] [x_leis_vivo.md:119] [x_leis_vivo.md:155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]

- **Regra (d), universo da exportação:** o novo texto mantém a porta existente e proíbe que exceção ou `continue` criem colaborador sumido; deixou de impor a antiga trava genérica para todo dia sem julgamento. A classificação atual ainda pode colocar pessoas fora por motivos existentes: sua adequação à ordem de não criar novos sumiços é trabalho do construtor. A referência ao nome da função é a divergência 2. [x_avais.txt:2] [x_confere_0105_r.md:11] [app/folha/export.py:869]

- **Intervalo:** a L-031 complementar efetivamente estabelece devido pelo cadastro e suprimido sem tolerância; o aval manda julgar cada pausa pela lista já lida pelo leitor existente. A L-032 fundamenta o desconto do cadastrado. O aval declara **zero indenizado para o não batido** enquanto a flag está adiada e distingue expressamente o caso de uma ponta só, preservando a pergunta e a indenização sem resposta ou com recusa. A L-032, por si, diz o desconto, não o fundamento de zero indenizado; o zero é determinação expressa do próprio aval. A leitura da lista e o respeito ao DNA são trabalho de implementação. [x_avais.txt:2] [x_leis_vivo.md:79] [x_leis_vivo.md:80] [x_leis_vivo.md:82] [app/docs/CORTES.md:424]

- **SDF e piso:** a referência à L-031 SDF confere: a regra exige cadastro com nome e leitor, não identificação pelo nome textual; o aval limita o uso do nome à lista de homologação. O piso geométrico de 15 minutos existe, e o teste citado para o par de dois minutos espera 60 minutos indenizados. A aplicação integrada e o cadastro SDF vigente estão [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:81] [app/ponto/turnos.py:478] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80] [nao verificado]

- **O316 e eco:** a cópia registra os pares de zero e 60 segundos na regra do par curto; dois minutos estão acima desse limite e abaixo do piso de gozo de 15 minutos. O resultado integrado na próxima volta está [nao verificado]. [x_avais.txt:2] [app/ponto/turnos.py:109] [app/ponto/turnos.py:478]

- **TOLERANCIA 07:** a referência agora confere literalmente: o corte 529 manda `diferenca > 0 = PAREI com numero`; o aval retirou a exceção anterior para diferença explicada. A L-093 também existe e limita a soma de atraso e saída antecipada ao previsto menos o trabalhado. O caso concreto de quatro minutos está [nao verificado] nos dados fornecidos. [x_avais.txt:4] [app/docs/CORTES.md:529] [x_leis_vivo.md:113]

- **FOLHA e flag:** a guarda só de 09/2026 e o caminho genérico fora dela constam da L-113 × DINHEIRO 2. O comando possui `--motivo-exportada`, e sua ajuda realmente anuncia recusa sem motivo; na implementação lida, porém, motivo vazio é omitido na chamada e o serviço admite a trilha “sem motivo declarado”. A exigência de recusa está expressa no aval; fazê-la valer é trabalho do construtor. O conflito sobre TXT é a divergência 1. [x_avais.txt:5] [x_leis_vivo.md:158] [app/ponto/management/commands/recalcular_fechamento.py:87] [app/ponto/management/commands/recalcular_fechamento.py:127] [app/ponto/services/fechamento.py:739]

- **Pronto e instrumento:** a L-114 distingue bateria como certificado e DIFF como impacto. O aval acrescenta a sequência bateria verde → verificador sem bloqueio → DIFF sombra da competência 11 por empresa 2, 3 e 4 → Opus final; o V6 conserva os 29 casos e negativos. A L-105 exige pouso próprio para instrumento depois do produto. Resultados desses portões estão [nao verificado]. [x_avais.txt:6–7] [x_leis_vivo.md:133] [x_leis_vivo.md:156] [app/docs/PROMPTS.md:2852] [nao verificado]

## As oito divergências da conferência 0105

| Nº | Situação nesta conferência |
|---|---|
| **1 — regra (d), universo e trava** | **RESOLVIDO no aval:** “a porta do export ... NAO muda” e o comboio não pode criar colaborador sumido por exceção ou `continue`; a antiga ordem ambígua de migrar dias para trava do lote não foi repetida. O nome `montar_linhas` gera a nova divergência 2 acima. [x_avais.txt:2] [x_confere_0105_r.md:11] |
| **2 — publicação sem veredito** | **RESOLVIDO no aval:** “dia do par ... juiz unico” e “publicacao sem veredito pela L-097” distinguem o dia do par da decisão de HE; a própria L-097 contém a exceção do feriado pelo ciclo com escala certa. Os comportamentos da c36 são trabalho do construtor. [x_avais.txt:3] [x_leis_vivo.md:117] [x_confere_0105_r.md:13] |
| **3 — dia publicado pelo R3** | **RESOLVIDO no aval:** “motor le o D+1 do juiz” e “juiz unico” dão a autoridade do dia; a publicação posicional observada na c36 é trabalho do construtor. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [x_confere_0105_r.md:15] | [nao verificado]
| **4 — data civil no filtro da ata** | **RESOLVIDO no aval:** “PAR ... sem data civil” alcança a obra inteira, inclusive o filtro herdado; retirar o fallback observado é trabalho do construtor. [x_avais.txt:3] [app/ponto/motor_calculo_v2.py:727] [x_confere_0105_r.md:17] |
| **5 — herança de dia fora do juiz** | **RESOLVIDO no aval quanto à autoridade:** “motor le o D+1 do juiz” determina o resultado da PAR. A regra geral do vão e a borda de seis horas têm dono e fatia já escritos; a convivência na implementação é trabalho do construtor, sem transformar a dívida em divergência do texto. [x_avais.txt:3] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] [x_confere_0105_r.md:19] |
| **6 — leitor de intervalos** | **RESOLVIDO no aval quanto à leitura pretendida:** “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le”, sem juiz novo, substitui a instrução de usar o resultado agregado do leitor. A lista efetiva, os overrides e o respeito à célula ainda exigem implementação; o comportamento para DNA sem chave pelo corte das 11:15, além do desconto declarado nesse corte, está [nao verificado]. [x_avais.txt:2] [app/ponto/juiz_batida.py:153] [app/escala/models.py:1200] [app/docs/PROMPTS.md:3651] |
| **7 — zero indenizado no não batido** | **RESOLVIDO no aval como determinação:** o texto declara zero para o não batido e explicita que uma ponta só segue o corte do miolo, com indenização sem resposta ou com recusa. A L-032 sustenta o desconto; ela não diz, sozinha, que o indenizado é zero. [x_avais.txt:2] [x_leis_vivo.md:82] [app/docs/CORTES.md:424] [x_confere_0105_r.md:23] |
| **8 — corte 529** | **RESOLVIDO:** “corte 529 LITERAL: diferenca > 0 no DIFF = PAREI com numero” coincide com o corte. [x_avais.txt:4] [app/docs/CORTES.md:529] [x_confere_0105_r.md:25] |

## Trabalho do construtor — não contado como divergência

- Fazer o motor consumir o dia publicado pelo juiz, sem atribuição posicional própria no R3. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [nao verificado]
- Retirar a influência da data civil no filtro antes da pendência, conforme a ordem da PAR. [app/ponto/motor_calculo_v2.py:727]
- Integrar a leitura do dia do juiz com a regra de vão que tem dono próprio. [app/docs/PROMPTS.md:3609]
- Restaurar os deltas de intervalo fora da PAR, inclusive os valores apontados pelo aval. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]
- Julgar as pausas individualmente pela lista indicada e respeitar o DNA da célula. [app/ponto/juiz_batida.py:153] [app/escala/models.py:1200]
- Aplicar a regra de não batido e a distinção de uma ponta só. [x_avais.txt:2] [app/docs/CORTES.md:424]
- Preservar a porta de exportação e impedir sumiço criado por exceção ou `continue`. [x_avais.txt:2] [app/folha/export.py:869]
- Fazer a exigência de motivo vazio recusado valer no caminho genérico de exportada. [x_avais.txt:5] [app/ponto/management/commands/recalcular_fechamento.py:127]
- Executar a bateria, o verificador, o DIFF por empresa e o Opus final na sequência declarada. [x_avais.txt:7]

## 12/12 06:37 · sessao 5df65b61d2ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver os achados do aval ao chat antes da próxima volta do construtor | onde: x_avais.txt:3

## Divergências da classe AVAL

1. **Regra (d) — referência à função errada.** `classificar_export` é o classificador chamado na geração do TXT. A montagem é de `folha.export.montar_linhas_export`. `montar_linhas` existe em `folha.retrato_folha` e monta o retrato. A porta que libera a geração é `folha.porta_export.abrir_a_porta`. A ordem de preservar a porta é clara, mas o par de nomes do aval aponta para dois fluxos diferentes. [x_avais.txt:3] [app/folha/views.py:133–136] [app/folha/views.py:185–188] [app/folha/views.py:231–237] [app/folha/retrato_folha.py:1175–1183]

2. **PAR — “pendencia no partido e publicacao sem veredito pela L-097”.** A L-097 distingue a pendência de autorização de HE, que segura a rubrica e trava o export nas condições da lei, do feriado trabalhado com escala certa, que paga direto pelo ciclo. O 2130(b), conforme transcrito na conferência anterior, ainda distingue a ausência de dia julgado, cujo resultado é “não sei”. A frase do 0115 deixa em aberto qual veredito pode faltar, o que se publica nesse estado e a qual dessas situações se refere a pendência no partido. O laudo mostra saídas distintas para o feriado de 180 min e para pares sem cadastro de 240 e 300 min. [x_avais.txt:4] [x_leis_vivo.md:117] [x_confere_0105_r.md:9] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

3. **INTERVALO (a)/(b) — a lista citada é do template; o dia pode ter DNA próprio.** “A mesma lista que `intervalo_cadastrado` ja le” identifica `TipoEscala.pausas_do_dia`. Essa lista contém as janelas do template e seus overrides. `EscalaColaborador.pausas_do_dia` consulta o DNA congelado e pode devolver vazio mesmo com pausa no template. O 0115 esclarece que se lê a lista, eliminando a dúvida entre usar as janelas e usar a soma devolvida por `intervalo_cadastrado`. Resta a escolha da fonte quando o template e a célula divergem. A L-020 dá soberania à célula, e o corte das 11:15 confirma o desconto da duração cadastrada, inclusive o default de 60, sem dizer como distinguir zero declarado de DNA sem chave. [x_avais.txt:3] [x_leis_vivo.md:71] [x_leis_vivo.md:80] [app/docs/PROMPTS.md:3651] [app/ponto/juiz_batida.py:136–180] [app/escala/models.py:281–308] [app/escala/models.py:1177–1219]

4. **INTERVALO (b) — a L-032 sustenta o desconto; a remissão deixa sem fundamento o zero indenizado.** O 0115 agora diz expressamente que uma ponta batida segue a pergunta e que, sem resposta ou com recusa, há indenização. Isso fecha o alcance do corte do miolo. Para a ausência total de batidas da pausa, a sequência “flag segue adiada → L-032 desconta o cadastrado, 0 indenizado” ainda atribui o zero a uma lei que disciplina o desconto. A L-031 vincula o zero ao ramo `False` e registra o adiamento da leitura da flag. O aval prescreve o zero, mas a lei indicada para esse resultado continua sem dizê-lo. [x_avais.txt:3] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/CORTES.md:424]

5. **FOLHA — “sem TXT de reposicao” colide com a precedência escrita no próprio aval.** A L-113 × DINHEIRO 2 no vivo confirma a guarda só para 09/2026, o caminho genérico fora dela e o aviso ao DP. Para essa mesma exportada fora da guarda, diz literalmente “o TXT novo substitui”. O ESPELHO-ONLINE posterior diz “sem TXT de reposicao”, e a orientação operacional estende esse corte à exportada fora da guarda. O 0115 adota o corte, embora sua primeira linha ponha o LEIS.md vivo acima dele. A conferência do 0105 aceitou o corte pela data. Pela hierarquia literal do 0115, a incompatibilidade permanece no texto. [x_avais.txt:1] [x_avais.txt:6] [x_leis_vivo.md:158] [app/docs/CORTES.md:663] [.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33]

## Conferência dos demais itens

| Item | Conferência |
|---|---|
| **Hierarquia, escopo e 2130(a)** | **CONFERE** quanto ao aval explícito para o motor dentro do escopo registrado e à autoridade única. O V6 mantém o separador por classe e as portas existentes, desloca previsto + 4 h para C9 e conserva o limite de 26 h. No 0115, a L-115 dá o papel posicional à última batida depois de pausa fechada, e o dia vem do juiz pela L-085. O texto integral autônomo do 2130 está [nao verificado]. [x_avais.txt:1–4] [x_backlog_linha.txt:1] [x_confere_0105_r.md:25] [CLAUDE.md:119] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:119] [x_leis_vivo.md:155] |
| **2130(b) e PAR** | **CONFERE** quanto a “sem data civil”, leitura de D+1 do juiz, preservação de falta/DSR e devolução dos deltas de intervalo à base. A L-085 inclui DSR no dia da jornada, e a L-088 usa o previsto do dia para a falta. A ressalva de publicação é o achado 2. A ordem de preservar a base no noturno da pausa por duração é expressa. [x_avais.txt:3–4] [x_leis_vivo.md:119] [x_leis_vivo.md:122] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–11] |
| **2130(c), TOLERÂNCIA 01, 03–06, 08 e 11–13** | **CONFERE** a separação entre tolerância de marcação e pausa, o alinhamento pelo juiz, “não sei” restrito ao pendente, a preservação da lavra pela L-095, o C9 do juiz sem campo novo e a volta do teto de HE por pausa à base. A L-093 dá o teto `previsto − trabalhado` para a soma de atraso e saída antecipada. Os **4 min** dependem da fixture, e a linha antiga de 13 está [nao verificado]. [x_avais.txt:5] [x_leis_vivo.md:80] [x_leis_vivo.md:113] [x_leis_vivo.md:115] [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3635] |
| **TOLERÂNCIA 07** | **CONFERE.** O corte 529 diz literalmente “diferenca > 0 = PAREI com numero” no DIFF sombra da comp 11. A explicação no chat vem depois da parada. [x_avais.txt:5] [app/docs/CORTES.md:529] |
| **2130(d), regra (d), piso e SDF** | **CONFERE** a preservação dos critérios vigentes do export e a proibição de fazer um colaborador sumir por exceção ou `continue`, com a ressalva da função no achado 1. A L-033 mantém pagável o dia com E/S e furo só de intervalo. O316 item 4 registra o marco sobrando de 0 ou 1 min, implementado com o limiar de 60 s. O teste do caso `S01:00/E01:02` exige 60 min indenizados, e o piso de gozo é 15 min. O nome da escala pode identificar a lista de homologação SDF. O reconhecimento pelo motor exige cadastro com leitor, conforme a linha 81. O resultado da c44 e o cadastro SDF real estão [nao verificado]. [x_avais.txt:3] [x_leis_vivo.md:81] [x_leis_vivo.md:83] [app/folha/export.py:1368–1375] [app/docs/BACKLOG.md:1787] [app/ponto/turnos.py:124–138] [app/ponto/turnos.py:478–482] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| **FOLHA, onde toca a PAR** | **CONFERE** a exclusão de exportada do escopo da PAR, a guarda de 09/2026 e a existência da flag com a ajuda citada. O comportamento sem motivo na cópia é trabalho do construtor. A ressalva textual sobre o TXT é o achado 5. O brief, a vez efetiva e o resultado da c27 estão [nao verificado]. [x_avais.txt:6] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:158] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88] |
| **“Pronto em cada uma”, ORÁCULO e INSTRUMENTO** | **CONFERE.** Bateria pela regra verde → verificador sem bloqueio → DIFF sombra comp 11 por empresa **2, 3 e 4** → Opus final. A L-114 dá à bateria a certificação e ao DIFF a medição do impacto. O V6 acrescenta os 29 casos, papéis das batidas, negativos e antes × depois na sombra. A L-105 põe o instrumento em pouso próprio após o produto. As leis citadas para ORÁCULO existem. A correspondência individual dos itens 3–5 está [nao verificado]. A parada é da obra; a fila segue. [x_avais.txt:7–8] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:71] [x_leis_vivo.md:82–84] [x_leis_vivo.md:119–121] [x_leis_vivo.md:133] [x_leis_vivo.md:155–156] [CLAUDE.md:168] | [nao verificado]

## As oito divergências do 0105

| Nº | Situação no 0115 |
|---|---|
| **1 · Universo do TXT e trava do lote** | **RESOLVIDO** quanto à regra pelo trecho “a porta do export [...] NAO muda no comboio” e pela vedação a sumiço por exceção ou `continue`. O 0115 retira a ordem de mover exclusões individuais para a trava do lote. **SEGUE ABERTO** o nome da montagem, achado 1. [x_avais.txt:3] [app/folha/export.py:819–827] [app/folha/porta_export.py:530–537] |
| **2 · Publicação sem veredito** | **SEGUE ABERTO.** O trecho “publicacao sem veredito pela L-097” conserva a ambiguidade do achado 2. [x_avais.txt:4] [x_leis_vivo.md:117] |
| **3 · Dia publicado pelo R3** | **RESOLVIDO** pelo trecho “fica com dia do par” e pela exigência de “juiz unico”. Publicar dia para a dupla na c36 é trabalho do construtor. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] | [nao verificado]
| **4 · Data civil no filtro da ata** | **RESOLVIDO** pelo “sem data civil” na própria cláusula PAR. O filtro herdado é trabalho do construtor. [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] |
| **5 · Herança de 6 h** | **RESOLVIDO** para o caso da sonda pelo trecho “motor le o D+1 do juiz”. A regra geral da herança já tem dono na VAO-DA-JORNADA-JUIZ, com a borda de 6 h exatas em fatia própria. A aplicação na cópia é trabalho do construtor. [x_avais.txt:4] [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] |
| **6 · Leitor do intervalo** | **SEGUE ABERTO** quanto a template versus DNA. “Cada pausa do dia julgada pela mesma lista” esclarece o julgamento individual, com a lacuna do achado 3. [x_avais.txt:3] [app/ponto/juiz_batida.py:153–168] [app/escala/models.py:1184–1219] |
| **7 · Fundamento do zero indenizado** | **SEGUE ABERTO** quanto à remissão à L-032, achado 4. **RESOLVIDO** quanto ao caso de uma ponta pelo trecho “sem resposta ou recusada indeniza”. [x_avais.txt:3] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/CORTES.md:424] |
| **8 · Corte 529** | **RESOLVIDO** pelo trecho “diferenca > 0 no DIFF = PAREI com numero”. [x_avais.txt:5] [app/docs/CORTES.md:529] |

## Trabalho do construtor

- **PAR, R3:** retirar a publicação de dia para a dupla que o juiz deixou aberta, conforme o caso da c36. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]
- **PAR, data civil:** retirar a atribuição substituta do filtro da ata e do laço mensal nos casos sem dia julgado. [app/ponto/motor_calculo_v2.py:727–735] [app/ponto/motor_calculo_v2.py:2659–2667]
- **Herança:** respeitar o D+1 publicado no caso da sonda e observar o escopo já atribuído à VAO-DA-JORNADA-JUIZ para a regra geral. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [app/ponto/motor_calculo_v2.py:2663–2691] [app/docs/PROMPTS.md:3609] [nao verificado]
- **PAR, intervalo:** recompor os valores da base nos deltas da c36, inclusive os efeitos sobre a cauda e o partido. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11]
- **PAR, pendência em excesso:** conferir o 12×36 com dia julgado e furo só de pausa, que a c36 levou a `nao_decide`. [x_leis_vivo.md:83] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]
- **PAR, C9:** o fecho ainda usa previsto + 4 h para separar, e `teto_na_lista` lê o carimbo dessa separação. [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1438–1460] [app/ponto/services/teto_na_lista.py:68]
- **INTERVALO:** aplicar o devido cadastrado e remover o teto mínimo e a tolerância legados do cálculo da pausa batida a menor. [x_leis_vivo.md:80] [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3075–3092]
- **FOLHA, motivo obrigatório:** a ajuda anuncia recusa, o comando omite o argumento quando vazio e o serviço registra “sem motivo declarado” e prossegue para a guarda. A recusa pedida pelo 0115 ainda precisa de efeito no caminho genérico. [x_avais.txt:6] [app/ponto/management/commands/recalcular_fechamento.py:87–88] [app/ponto/management/commands/recalcular_fechamento.py:127–132] [app/ponto/services/fechamento.py:728–749]

Identidade Git do hash, árvore efetiva das voltas c37 e c44, conjunto integral dos 29 casos, bateria, DIFF sombra por empresa e Opus final [nao verificado].

## 12/12 06:34 · sessao f5306c3e053a · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver os cinco achados ao chat antes da próxima volta do construtor | onde: x_avais.txt:3–6

Conferi o `CONFERE-RESPOSTAS-1112-0115` em somente leitura e entrego o `r.md` no chat. Usei o `x_leis_vivo.md` para a lei vigente e a árvore fornecida para conferir o código. A identidade Git do hash, os bytes da c37, o laudo da c44 e os resultados dos portões estão [nao verificado]. [x_avais.txt:1–8] [x_backlog_linha.txt:1]

## Divergências do AVAL

1. **Regra (d) — a função citada pertence ao Retrato.** O aval chama `classificar_export/montar_linhas` de “porta do export”. A view do TXT chama `abrir_a_porta`, classifica com `classificar_export` e monta o arquivo com `montar_linhas_export`. O símbolo literal `montar_linhas` existe em `retrato_folha.py` e monta uma linha por pessoa para o Retrato. A ordem de preservar a porta e impedir novos sumiços por exceção ou `continue` é clara. A referência nominal alcança outra função. [x_avais.txt:3] [app/folha/views.py:133–140] [app/folha/views.py:185–188] [app/folha/views.py:231–237] [app/folha/export.py:795–803] [app/folha/retrato_folha.py:1175–1187]

2. **PAR — “pendencia no partido e publicacao sem veredito” ainda deixa o veredito indeterminado.** A L-097 manda classificar a HE de ponta como pendente, preserva o trabalhado e o noturno da cauda e manda pagar direto pelo ciclo o feriado com escala certa. O 2130(b), na transcrição anterior, diz “sem dia julgado = ‘nao sei’”. O contrato da PAR também registra a cauda do turno que vira com trabalhado integral, zero HE automática e pendência na Gestão mesmo em dia de dobra. O 0115 nomeia o juiz do dia, mas a cláusula de publicação ainda deixa ao construtor decidir se “sem veredito” significa falta da decisão de HE, falta de dia julgado ou falta de decisão da pausa, e qual publicação a pendência do partido segura. [x_avais.txt:4] [x_leis_vivo.md:117] [x_confere_0105_r.md:9–11] [app/docs/PROMPTS.md:3667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

3. **INTERVALO (a) — a lista nomeada é do template.** O 0115 passou a mandar julgar cada pausa pela lista de entrada, o que resolve a leitura pelo total devolvido por `intervalo_cadastrado`. A lista que a função efetivamente lê é `TipoEscala.pausas_do_dia`, que consulta o template e seus overrides. A L-020 torna soberano o DNA congelado da célula, e a cópia tem leitores das pausas desse DNA em `EscalaColaborador.pausas_do_dia` e `periodos_do_dia`. Quando a célula declara uma pausa diferente da lista atual do template, o texto de (a) ainda aponta para a lista errada, inclusive para pausas com valor positivo. [x_avais.txt:3] [x_leis_vivo.md:71] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:136–180] [app/ponto/juiz_batida.py:253–263] [app/escala/models.py:298–308] [app/escala/models.py:1177–1219] [nao verificado]

4. **INTERVALO (b) — a remissão “zero declarado e DNA sem chave” não determina o caso legado.** A L-020 estabelece a soberania da célula. O corte das 11:15 manda descontar `intervalo_duracao_min`, inclusive o padrão de 60, e a pausa declarada sem janela fixa. Nenhum dos dois define o desconto quando falta a chave `intervalo_livre`. A cópia distingue `dna sem modo de intervalo` de `dia sem pausa no dna`. O corte 530 trata de outra chave e outra saída, `dna.marcos` nulo no **previsto**. A remissão do 0115 deixa em aberto qual tratamento vale para o desconto do DNA legado. [x_avais.txt:3] [x_leis_vivo.md:71] [app/docs/PROMPTS.md:3651] [app/docs/CORTES.md:530] [app/ponto/juiz_batida.py:399–419] [app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105–130]

5. **FOLHA e hierarquia — há dois comandos escritos para o TXT da exportada fora da guarda.** O 0115 manda “sem TXT de reposicao”, conforme `ESPELHO-ONLINE`. O verbete vivo que o próprio aval cita diz “o TXT novo substitui e o anterior fica guardado”. Ambos sustentam o aviso ao DP e o caminho genérico fora da guarda. Para o TXT, o 0115 adota o corte e ao mesmo tempo declara `LEIS.md vivo > corte`. A divergência é entre os textos aplicáveis ao mesmo caminho. [x_avais.txt:1] [x_avais.txt:6] [x_leis_vivo.md:157–158] [app/docs/CORTES.md:663]

## Conferência dos demais itens

| Item | Veredito |
|---|---|
| Hierarquia, escopo e PAR V6 | **CONFERE**, com a colisão do TXT registrada acima. A autorização do 2130 registrada no BACKLOG libera o motor **no escopo**, como exige a zona inviolável. O V6 mantém antecipação e prorrogação na mesma jornada, separador por classe, previsto + 4 h como C9, limite de 26 h e as portas existentes. O dossiê confirma esses requisitos. O literal integral autônomo do 2130 está [nao verificado]. [x_avais.txt:1–2] [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:12] [app/docs/PROMPTS.md:2852] [CLAUDE.md:119] |
| 2130(a)/(b) — juiz, dia, falta e DSR | **CONFERE** quanto à origem do dia e à frequência. A L-085 fixa o início da jornada, inclusive para o DSR. A L-115 dá à última batida o papel de saída após pausa fechada. “Juiz unico: motor le o D+1 do juiz” e “sem data civil” dão a regra para R3 e para o filtro. A falta continua pelo dia obrigatório. O zero declarado do fechamento pela L-103 tem objeto próprio. [x_avais.txt:4] [x_confere_0105_r.md:11–15] [x_leis_vivo.md:119–122] [x_leis_vivo.md:131] [x_leis_vivo.md:155] |
| 2130(c) — intervalo, tolerância e C9 | **CONFERE** para a fórmula `devido − batido`, sem tolerância, e para o adiamento da flag. O contrato V2 de INTERVALO dá desconto do cadastrado e intra zero no dia sem batida de pausa. Para uma ponta só, o corte do miolo manda perguntar e indenizar se a resposta faltar ou for recusada. O C9 vem do juiz, com leitor existente em `teto_na_lista`. A L-095 preserva o lavrado, e a L-093 limita a soma da pontualidade ao tempo que faltou. O gabarito de **4 min** e a referência do item 13 no brief de TOLERANCIA estão [nao verificado]. [x_avais.txt:3–5] [x_leis_vivo.md:79–82] [x_leis_vivo.md:113] [x_leis_vivo.md:115] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] [app/docs/PROMPTS.md:3667] [app/ponto/services/teto_na_lista.py:68] |
| SDF e piso | **CONFERE** no recorte escrito. A linha 81 exige cadastro para reconhecer SDF e fixa zero indenizado, com ou sem batida. O aval permite o nome na lista de homologação. O316 item 4 registra 0 ou 1 min como marco sobrando. A cópia usa 60 s para o eco, 15 min para o gozo e tem teste que exige 60 min indenizados no caso `S01:00/E01:02`. [x_avais.txt:3] [x_leis_vivo.md:81] [app/docs/PROMPTS.md:1259] [app/ponto/turnos.py:92–109] [app/ponto/turnos.py:478–482] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| 2130(d) — retenção, guarda e motivo | **CONFERE** quanto a preservar o critério da porta, à guarda exclusiva de 09/2026 e à existência da flag. A L-033 mantém pagável o furo só de pausa com E/S batidas. A ajuda de `--motivo-exportada` diz expressamente que sem o motivo a exportada recusa. A recusa efetiva fica no trabalho abaixo. O V6 veda exportada à PAR. O brief refeito e os bytes da c27 estão [nao verificado]. [x_avais.txt:3] [x_avais.txt:6] [x_leis_vivo.md:83] [x_leis_vivo.md:158] [app/docs/PROMPTS.md:2852] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88] |
| TOLERANCIA 07 | **CONFERE.** O corte 529 manda DIFF na sombra da comp 11 e diz literalmente “diferenca > 0 = PAREI com numero”. O 0115 retirou a exceção para diferença explicada por lei. [x_avais.txt:5] [app/docs/CORTES.md:529] |
| “Pronto em cada uma” e INSTRUMENTO | **CONFERE.** A L-114 dá à bateria pela regra a certificação e ao DIFF a medição de impacto. O 0115 ordena bateria verde → verificador sem bloqueio → DIFF sombra comp 11 por empresa 2, 3 e 4 → Opus final. O V6 exige os 29 casos com papel das batidas, negativos e antes × depois. A L-105 manda produto primeiro e instrumento em pouso próprio. A L-087 dá o papel à ata contra o DNA, e a L-034 dá precedência ao regime da empresa. O enunciado integral dos itens 3–5 do ORÁCULO está [nao verificado]. [x_avais.txt:7–8] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:84] [x_leis_vivo.md:121] [x_leis_vivo.md:133] [x_leis_vivo.md:156] | [nao verificado]

## Os oito achados do 0105

| Nº | Situação no 0115 |
|---|---|
| 1 | **RESOLVIDO** quanto ao universo e à trava do lote por “a porta do export [...] NAO muda” e pela vedação de **criar** colab sumido. A referência a `montar_linhas` é a divergência nominal nº 1 desta conferência. [x_confere_0105_r.md:7] [x_avais.txt:3] |
| 2 | **SEGUE ABERTO.** “Publicacao sem veredito pela L-097” ainda deixa indeterminado qual veredito pode faltar. Divergência nº 2. [x_confere_0105_r.md:9] [x_avais.txt:4] [x_leis_vivo.md:117] |
| 3 | **RESOLVIDO** como texto por “fica com dia do par” e “juiz unico: motor le o D+1 do juiz”. A publicação do dia pelo R3 relatada na c36 é trabalho do construtor. [x_confere_0105_r.md:11] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] |
| 4 | **RESOLVIDO** como texto por “sem data civil”, agora escrito na PAR. O filtro herdado é trabalho do construtor. [x_confere_0105_r.md:13] [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] |
| 5 | **RESOLVIDO** como texto por “motor le o D+1 do juiz”. A reatribuição herdada tem dono escrito em `VAO-DA-JORNADA-JUIZ`. A borda exata tem fatia própria. [x_confere_0105_r.md:15] [x_avais.txt:4] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] |
| 6 | **SEGUE ABERTO** quanto à fonte. “Cada pausa do dia julgada pela mesma lista” retira o agregado como gabarito, mas ainda nomeia a lista do template. Divergência nº 3. [x_confere_0105_r.md:17] [x_avais.txt:3] [app/ponto/juiz_batida.py:153–168] [x_leis_vivo.md:71] |
| 7 | **RESOLVIDO** quanto ao alcance do zero e da indenização. O 0115 separa “nao batido [...] 0 indenizado” de “uma ponta so batida [...] sem resposta ou recusada indeniza”. O V2 da INTERVALO fundamenta o zero integralmente sem batida, a L-032 fundamenta o desconto e o corte do miolo fundamenta a segunda figura. A remissão ao DNA legado é a divergência nº 4 desta conferência. [x_confere_0105_r.md:19] [x_avais.txt:3] [x_leis_vivo.md:82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] |
| 8 | **RESOLVIDO** por “diferenca > 0 no DIFF = PAREI com numero”, literal do corte 529. [x_confere_0105_r.md:21] [x_avais.txt:5] [app/docs/CORTES.md:529] |

## Trabalho do construtor

- **PAR — R3.** A c36 publicou dia para a dupla `13–17` sem veredito do par. Os 240 min no aberto já eram creditados na base. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [app/ponto/motor_calculo_v2.py:2800–2858]
- **PAR — filtro da ata.** A cópia ainda usa data civil como valor de ausência, e a c36 eliminou o par `06h00–06h30` antes da pendência. [app/ponto/motor_calculo_v2.py:727–735] [app/ponto/motor_calculo_v2.py:2659–2667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **VAO-DA-JORNADA-JUIZ — herança.** A c36 contabilizou em D o segundo par julgado D+1. A distinção entre a herança geral `<= 6 h` e o corte de feriado `< 6 h` tem dono e fatia escritos. Feriado nessa sonda [nao verificado]. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [app/ponto/motor_calculo_v2.py:2666–2691] [x_cortes_obra.txt:658] [app/docs/TICKETS.md:1205–1206]
- **PAR — retorno do intervalo à base.** O laudo registra os deltas em trabalhado, HE semanal, pausa batida e cauda, além do caso de piso `120→60` e do desconto de 135 min com célula sem pausa. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–15]
- **PAR — pendência em excesso.** A c36 levou rubricas a `nao_decide` no 12×36 com dia julgado e furo só de intervalo, classe que a L-033 mantém pagável. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] [x_leis_vivo.md:83]
- **PAR — teto e C9.** A cópia ainda corta pelo previsto + 4 h no fecho principal. O contrato V6 manda publicar C9 nesse limiar e manter o limite de 26 h. [app/ponto/turnos.py:1426–1436] [app/ponto/services/teto_na_lista.py:68] [app/docs/PROMPTS.md:2852]
- **INTERVALO — fórmula e flag.** A cópia ainda usa `max(cadastro, piso)` e tolerância no suprimido. A leitura da flag continua adiada. [app/ponto/motor_calculo_v2.py:925–935] [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3073–3092] [x_leis_vivo.md:79–80]
- **FOLHA — motivo e aviso.** O comando segue para o serviço com motivo vazio, e o serviço registra “sem motivo declarado”. O caminho de Pauta DP já compara antes e depois quando o gravado exportado muda. [app/ponto/management/commands/recalcular_fechamento.py:127–132] [app/ponto/services/fechamento.py:728–739] [app/ponto/services/fechamento.py:613–624] [app/ponto/services/fechamento.py:1521–1526]

## 12/12 06:30 · sessao cb96c334106b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 8 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: x_avais.txt:3

# PAR-PELO-TURNO — CONFERE-RESPOSTAS-1112-0105

**Resultado: 8 DIVERGENCIAS, sendo 6 achados anteriores que seguem abertos e 2 adicionais.** A conferência distingue a decisão escrita no aval, a implementação da cópia e os resultados documentados da c36. [x_avais.txt:1–7] [x_confere_noite_r.md:9–45] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:1–23]

## 1. Conferência do aval

### Hierarquia e escopo — CONFERE

O 0105 declara literalmente “LEIS.md vivo > dossie/BACKLOG; corte mais novo > mais velho”. Preserva os quatro invariantes do 2130 e substitui integralmente o 0015. A L-004 exige escopo literal e a L-110 estabelece a regra como referência dos números. O BACKLOG registra a autorização de motor livre dentro do escopo. [x_avais.txt:1] [x_leis_vivo.md:62,138] [x_backlog_linha.txt:1] [CLAUDE.md:119]

A íntegra original do 2130 está [nao verificado]. A conferência dos quatro invariantes utiliza os trechos reproduzidos na conferência anterior. [x_confere_noite_r.md:29–45]

### INTERVALO — fronteira com a PAR

**(a) Cadastro, 30/60 e tolerância — CONFERE.** O complemento da L-031 escreve “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. O 0105 esclarece que 30/60 são valores da CCT e não filtro. A cópia documenta cadastro de 90 minutos e ainda contém o máximo entre cadastro e piso e a tolerância de 10 minutos. A alteração pertence à INTERVALO. [x_avais.txt:2–3] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:136–155] [app/ponto/motor_calculo_v2.py:69,2082–2084,3080–3092]

**DIVERGENCIA 1 — leitor existente e overrides.**

- Aval: “pelo leitor existente (overrides inclusive [...] ). Cada pausa cadastrada e julgada sozinha”. [x_avais.txt:2]
- Código: `intervalo_cadastrado` utiliza as pausas do dia para calcular o total quando `len(_pausas_cad) > 1`. Com uma pausa, consulta `hora_inicio_intervalo` e `hora_fim_intervalo` do template e depois `intervalo_duracao_min`. Com várias, devolve a soma. [app/ponto/juiz_batida.py:156–180]
- O próprio cadastro estabelece “OVERRIDE MANDA SOZINHO”. O vínculo lê o DNA e devolve `()` quando a célula existente não declara pausa. A L-020 protege esse DNA. [app/escala/models.py:298–308,1193–1219] [x_leis_vivo.md:71]

O leitor citado não entrega integralmente o comportamento atribuído a ele. A c36 também registrou 135 minutos descontados pelo template diante de vínculo sem pausa. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15]

**(b) Adiamento da flag — CONFERE quanto à decisão.** A L-031 registra literalmente “leitura da flag adiada ate virar cadastro com trilha”. O campo `TipoEscala.intervalo_indenizavel` existe. O motor documenta que não o lê. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. O 0105 retira expressamente o “True indeniza” do 0015. [x_avais.txt:2] [x_leis_vivo.md:79,82] [app/escala/models.py:108] [app/ponto/motor_calculo_v2.py:925–935]

**DIVERGENCIA 2 — referência literal LEIS.md:195.**

- Aval: “SEGUE ADIADA ate virar cadastro com trilha (LEIS.md:195, L-031 PELA-METADE)”. [x_avais.txt:2]
- LEIS vivo, linha 195: “o cadastro TipoEscala.intervalo_indenizavel decidir; False = sem indenizacao”. O adiamento está escrito na linha 79, no estado da L-031. [x_leis_vivo.md:195,79]

A regra existe. A linha indicada não contém o adiamento atribuído a ela. [x_leis_vivo.md:79,195]

**Pergunta e miolo — CONFERE.** O corte determina uma pergunta originada na lâmpada apagada, preservando a exceção da pausa deslizante. A L-033 mantém a pergunta aberta sem bloquear. O código distingue ausência de batida completa e intervalo livre. A decisão financeira posterior do 0105 está expressa separadamente. [x_avais.txt:2] [app/docs/CORTES.md:424] [x_leis_vivo.md:83] [app/ponto/juiz_batida.py:390–409]

**(c) SDF — CONFERE.** A L-031 SDF manda gerar zero minuto indenizado, com ou sem batida, mediante cadastro da escala com nome e leitor. O aval separa a lista de homologação do reconhecimento pelo motor. Cadastro vigente e lista da competência 11 [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:64,81] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

**Piso do par curto — CONFERE.** O piso geométrico é 15 minutos. Existe teste literal com `E19:00 S01:00 E01:02 S02:01 S07:01`, cadastro de 60 e asserção de 60 minutos indenizados. Sua execução nesta cópia está [nao verificado]. [x_avais.txt:2] [app/ponto/turnos.py:478–482] [app/ponto/tests/test_bug100_intra_da_autoridade.py:50–56,80–99] [nao verificado]

### Regra comum (d) e universo do TXT

**Exceção da L-033 — CONFERE.** O 0105 escreve “dia com E/S batidas e furo SO de intervalo e pagavel [...] e nao barra”. A L-033 contém essa ressalva. O exportador possui `_furo_so_da_pausa` e `nao_retem_pela_pausa`, que consultam o julgamento da célula. [x_avais.txt:2] [x_leis_vivo.md:83] [app/folha/export.py:1238–1242,1274–1281,1299]

**DIVERGENCIA 3 — dia sem julgamento e exclusão individual do TXT.**

- Aval: “dia sem julgamento nunca tira o colab do mensal nem do TXT; vira ‘nao sei’ e a porta do export barra com a lista”. [x_avais.txt:2–3]
- Código: célula passada com `veredito is None`, `trabalha is not None` e fora da exceção de demissão recebe retenção `sem_celula`. `classificar_export` devolve `status='fora'` por `furo_espelho`. O laço de conferência do export pula os itens que não entram. [app/folha/export.py:1422–1434,1441–1445,1084–1089] [app/folha/porta_export.py:530–532]

A referência incorreta a `views.py:182` saiu. Entretanto, permanece a diferença entre ausência de dia julgado para o par e ausência de veredito da célula. Também existe exclusão própria por `cadastro_zero`. O texto não delimita quais dessas situações alcança. [x_avais.txt:3] [app/folha/views.py:133–140,181–188] [app/folha/export.py:1062–1089]

A L-103 ainda determina “DIA SEM TURNO PAREADO VALE ZERO DECLARADO”, implementado com `realizado_sem_turno`. Esse estado conhecido também precisa ser distinguido da ausência de julgamento mencionada no aval. [x_leis_vivo.md:131] [app/escala/utils.py:2210–2216]

### PAR — devolução do intervalo e publicação

**Divisão de responsabilidade — CONFERE.** A INTERVALO fica como escritora das regras de intervalo. A PAR conserva dia do par, falta/DSR, pendência no partido e publicação. O V6 mantém os separadores por classe, previsto + 4 h como C9, limite de 26 h e nenhuma porta nova. [x_avais.txt:2–3] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:65]

**DIVERGENCIA 4 — atribuição dos deltas da c36.**

| Aval 0105 | Laudo c36 |
|---|---|
| 720 → 660 HE100 feriado | CONFERE, partido. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8] |
| 360 → 60 HE semanal | CONFERE, partido. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8] |
| “40→0 do partido” | O laudo associa 40 → 0 à pausa na cauda e à troca da data consultada. O caso explicitamente documentado dos dois vãos de 5 minutos no partido é **120 → 60**. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10–11] |

A atribuição literal de 40 → 0 ao partido está [nao verificado]. O laudo ainda registra 60 → 40 na cauda, 0 → 20 no comercial agregado, 135 descontados pelo template e gabaritos de intervalo nos testes da PAR. A ordem “tudo de intervalo volta a base” abrange esses efeitos, mas sua reversão efetiva está [nao verificado]. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10–11,15,21] [nao verificado]

**DIVERGENCIA 5 — “pendencia no partido e publicacao sem veredito”.**

- Aval: mantém essas duas expressões, sem identificar o veredito de cada rubrica. [x_avais.txt:3]
- L-097: “feriado trabalhado e lei, paga direto pelo ciclo, nao entra no filtro de autorizar HE”, nas condições da emenda. A decisão da HE de ponta tem tratamento próprio. [x_leis_vivo.md:117]
- Laudo: 180 minutos de HE100 publicados na folga de feriado, 240 minutos sem cadastro sem pendência e 300 com pendência. O piso da cópia dá zero até 240 e 15 acima de 240 até 360. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13,20] [app/escala/models.py:6–21] [nao verificado]

O aval não identifica se a pendência mencionada decorre da ausência de dia, da decisão de HE ou do cadastro de intervalo, nem qual publicação cada ausência impede. A partição da folga já consulta o dia publicado pelo motor e a certeza da escala. [x_avais.txt:2–3] [app/ponto/calculador/regras.py:370–376,398–414] [app/ponto/motor_calculo_v2.py:1637–1654] [nao verificado]

### Invariantes do 2130

**DIVERGENCIA 6 — (a)/(b), atribuição de dia pelo R3.**

- Invariantes preservados: “nenhum juiz novo” e “sem dia julgado = ‘nao sei’”. [x_avais.txt:1] [x_confere_noite_r.md:33]
- Autoridade registrada: “a que turno (data_turno) pertence a batida?” pertence a `ponto/turnos.py::turnos_do_colab`. A L-115 determina a saída posicional após pausa fechada. [app/core/juizes.py:216] [x_leis_vivo.md:119,155]
- Na c36, `08E 12S 13E 17E` produziu `08–12`, `13–aberto` e `17–aberto` no juiz. O R3 publicou `(13h,17h): D`. Os 240 minutos já eram creditados na base. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]

Na cópia, `_borda_posicional` devolve turno, última batida e pausa. O mapa dos pares fechados exige entrada e saída. O 0105 não trata a diferença entre reconhecer a saída posicional e publicar o dia da nova dupla. [app/ponto/turnos.py:621–625,687] [app/ponto/motor_calculo_v2.py:2630–2636,2811–2822] [x_avais.txt:3]

**DIVERGENCIA 7 — (b), data civil no filtro da ata.**

- Invariante: vedação de data civil como fallback. O 0105 também registra “sem mapa = ‘nao sei’” na TOLERANCIA. [x_confere_noite_r.md:35] [x_avais.txt:1,4]
- Código: `_dmap.get(localizar(e), localizar(e).date())` e o equivalente para intervalos. O cálculo mensal também utiliza `_dia_turno_juiz.get(entrada_local, entrada_local.date())`. [app/ponto/motor_calculo_v2.py:727–735,2660–2663]
- A c36 eliminou o par sem mapa 06h–06h30 diante da ata 08h–17h antes da anomalia de dia pendente. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]

O 0105 preserva o invariante e não registra uma exceção para esse filtro herdado. [x_avais.txt:1–4]

**DIVERGENCIA 8 — (a)/(b), herança geral e fronteira das 6 h.**

- Corte RAMO2: “no dia de feriado [...] intervalo menor que 6 h entre pares = mesma jornada”. [x_cortes_obra.txt:658] [app/docs/CORTES.md:658]
- Código: `if 0 <= _gap_h <= 6`, com reatribuição `data_jornada = _prev_dj` e guardas de cobertura e virada. [app/ponto/motor_calculo_v2.py:2665–2691]
- Aval de 04/12: a regra inclusiva é da `MotorBase`, e 6 h exatas pertencem a uma fatia própria. O de 06/12 estabelece “PROIBIDO: mexer no :2691 nesta fatia”, atribuindo o sítio à VAO-DA-JORNADA-JUIZ. [app/docs/PROMPTS.md:3481,3609] [app/docs/TICKETS.md:1205–1206]

A c36 mantém o segundo par `D+1 08h–12h` em D, embora o juiz publique D+1. O feriado desse exemplo está [nao verificado]. O 0105 conserva o juiz único e o escopo “dia do par”, sem mencionar a divisão anterior de responsabilidade sobre essa reatribuição. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [x_avais.txt:1,3] [app/docs/BACKLOG.md:2379,2510]

**Falta, DSR e órfã — CONFERE na contraprova disponível.** A L-085 atribui a jornada ao dia de início, inclusive DSR. A L-088 atribui à falta o previsto daquele dia. A c36 preservou 11 h de falta e um DSR perdido nas condições ensaiadas. A saída realmente órfã permaneceu fora dos pares. [x_leis_vivo.md:119,122] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3] [app/ponto/adaptador_motor.py:60–70]

**(c) Flag e desconto — CONFERE pela hierarquia.** O 0105 delimita expressamente o alcance da flag ao não batido, adia sua leitura e dá prevalência à L-031 complemento. A SDF conserva a exceção própria. A L-032 fundamenta o desconto cadastrado. A tolerância de marcação e HE está separada da tolerância de intrajornada. [x_avais.txt:2,4] [x_leis_vivo.md:79–82] [app/docs/PROMPTS.md:3635]

**(d) C9 e escritor único — CONFERE no contrato e no laudo.** O V6 converte previsto + 4 h em fato para C9 e conserva 26 h. O QUATRO exige C9 pelo juiz do turno, e o DOIS-BANG-V3 preserva o banco semanal sem C9 e a pendência da cauda. A c36 registra um escritor de `PeriodoCalculo.c9`. [app/docs/PROMPTS.md:2852,3658,3667] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

A cópia-base possui `MotorBase.calcular_mes`, mas a declaração de `PeriodoCalculo` não contém `c9`. O publicador `teto_na_lista` ainda lê pares separados pelo teto e grava `MetricaSnapshot`. A escrita descrita para a c36 tem como evidência o laudo anexado. [app/ponto/motor_calculo_v2.py:208–262,2518] [app/ponto/services/teto_na_lista.py:68,110–117] [app/ponto/turnos.py:1453–1461] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

### GUARDA_COMPETENCIA, DINHEIRO e ESPELHO-ONLINE — CONFERE

A L-113 × DINHEIRO 2 registra “hoje 09 de 2026”. A declaração contém apenas `(9, 2026)`. O caminho de escrita consulta a guarda e o comando de recálculo aceita `--motivo-exportada`. [x_leis_vivo.md:158] [app/ponto/services/fechamento.py:39–53,747–749] [app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132]

O corte posterior ESPELHO-ONLINE estabelece “Medir impacto ANTES do pouso nao e portao”, com lista ao DP no ato e sem TXT de reposição. O texto consolidado estende essa premissa à exportada fora da guarda. A PAR continua sujeita à proibição específica de tocar exportada do V6. [x_avais.txt:5] [app/docs/CORTES.md:663] [.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39] [app/docs/PROMPTS.md:2852] [nao verificado]

### Pronto em cada uma — CONFERE

O 0105 determina “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. A expressão anterior “merge integrado” saiu. A L-105 separa instrumento e produto e a L-107 vincula merge e recarga. O B3 de mão única segura o merge da obra. [x_avais.txt:6–7] [x_leis_vivo.md:133,135] [.claude/skills/paradas-e-avais/SKILL.md:20–30]

Permanecem os 29 casos com papel de cada batida, os negativos e o antes × depois do V6. A L-114 distingue certificado pela bateria e impacto pelo DIFF. A L-126 conserva o Opus final de mão única. A parada somente da obra e a continuidade da fila conferem com a regra de autonomia. [x_backlog_linha.txt:1] [x_leis_vivo.md:149,156] [CLAUDE.md:168] [x_avais.txt:7]

## 2. Cada achado da conferência anterior

| Nº anterior | Situação | Fundamentação |
|---|---|---|
| 1. Alcance de 30/60 | **RESOLVIDO** | “30/60 sao os valores da CCT, nao filtro”. A deficiência do leitor é a divergência adicional 1. [x_confere_noite_r.md:9] [x_avais.txt:2] |
| 2. Bloqueio por furo só de intervalo | **RESOLVIDO** | “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. A implementação posterior está [nao verificado]. [x_confere_noite_r.md:15] [x_avais.txt:2] |
| 3. Referência e universo do TXT | **SEGUE ABERTO** | “sem citar linha” elimina a referência errada. Permanece o alcance de “dia sem julgamento” diante das exclusões individuais. [x_confere_noite_r.md:17] [x_avais.txt:2–3] [app/folha/export.py:1084–1089,1433–1434] |
| 4. Intervalo ainda alterado na PAR | **SEGUE ABERTO** | “tudo de intervalo volta a base” fecha a responsabilidade. A atribuição de 40 → 0 ao partido diverge do detalhamento disponível e a c36 ainda contém os demais deltas. [x_confere_noite_r.md:21] [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11,15,21] |
| 5. Publicação sem veredito | **SEGUE ABERTO** | O 0105 conserva a expressão sem distinguir as pendências dos casos de 180, 240 e 300 minutos. [x_confere_noite_r.md:23] [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] |
| 6. Ordem do merge | **RESOLVIDO** | O 0015 foi substituído integralmente. A sequência nova termina no Opus final e não manda fazer merge antes do DIFF. [x_confere_noite_r.md:25] [x_avais.txt:1,7] |
| 7. R3 publica dia | **SEGUE ABERTO** | A saída posicional possui lei. A publicação de `(13h,17h): D` pelo R3 permanece no laudo. [x_confere_noite_r.md:33] [x_leis_vivo.md:155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] |
| 8. Data civil no filtro | **SEGUE ABERTO** | O fallback continua na cópia, com efeito documentado no par 06h–06h30. [x_confere_noite_r.md:35] [app/ponto/motor_calculo_v2.py:732–735] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| 9. Herança de dia | **SEGUE ABERTO** | O 0105 não explicita o alcance dos invariantes sobre a reatribuição já destinada à VAO-DA-JORNADA-JUIZ e a fronteira inclusiva. [x_confere_noite_r.md:37] [x_avais.txt:1,3] [app/docs/PROMPTS.md:3481,3609] |
| 10. Indenização só pela flag | **RESOLVIDO** | “flag so no nao batido (L-031 complemento vence o ‘so pela flag’ do 2130)”, com leitura adiada e SDF preservada. [x_confere_noite_r.md:41] [x_avais.txt:2,4] |

## 3. Limites da conferência

A identidade Git do hash `effbd15e44a89011d33a5620407b7ad195525e00`, a árvore posterior à c36, os resultados integrais dos 29 casos, a suíte completa, o DIFF por empresa, o impacto em produção e o Opus final estão [nao verificado].

Os números da c36 são os do laudo fornecido, que declara sondas em memória com substitutos da infraestrutura Django. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

**Resultado final: achado 8.** Devolução ao chat antes da próxima volta da PAR, conforme o rito do próprio aval. [x_avais.txt:7]

## 12/12 06:25 · sessao a2a2258ae337 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 8 | proximo: devolver divergências e itens ainda abertos ao chat, antes da próxima volta | onde: x_avais.txt:2

## Conferência do aval

**DIVERGÊNCIA — referência à L-031.** O aval aponta `LEIS.md:195` como L-031 PELA-METADE. Na cópia, essa linha é a pendência da L-033; a L-031 está na linha 79 e aparece como PELA-METADE na linha 193. O conteúdo atribuído à L-031 — a flag decide apenas a pausa não batida — existe, mas a referência indicada não o sustenta. [x_avais.txt:2] [app/docs/LEIS.md:79] [app/docs/LEIS.md:193–195]

**CONFERE — L-031 complemento, L-032 e L-033.** A cópia diz que a pausa cadastrada sai da jornada e registra que a falta da batida de intervalo não deve travar a folha. O aval separa pausa batida a menor de pausa não batida e declara pagável o dia com entrada e saída batidas cujo único furo é de intervalo. Isso corresponde ao texto dessas leis. [x_avais.txt:2] [app/docs/LEIS.md:79–81] [app/folha/export.py:1238–1253] A afirmação do aval sobre o efeito na folha é regra declarada; sua implementação integral segue [não verificado].

**CONFERE — hierarquia declarada.** O aval coloca LEIS vivo acima de dossiê/BACKLOG e corte mais novo acima de corte mais velho. A cópia traz essa hierarquia expressamente; não encontrei no material fornecido texto que a contradiga. [x_avais.txt:1] A verificação de todos os cortes e avais anteriores mencionados, além dos trechos fornecidos, está [não verificado].

**DIVERGÊNCIA — exportada fora da guarda.** O aval diz que essa via segue o caminho genérico “sem [...] TXT de reposição” e manda a lista ao DP no ato. A lei viva L-113 x DINHEIRO 2 diz que, fora da guarda, o TXT novo substitui o anterior, que fica guardado, e exige DIFF de impacto publicado antes do ato. A dispensa de TXT de reposição contradiz diretamente a lei; a ordem “no ato” também não confirma o DIFF prévio exigido. [x_avais.txt:5] [app/docs/LEIS.md:156] [nao verificado]

**CONFERE — L-105 e o oráculo.** O aval trata o oráculo como instrumento, com pouso próprio fora do pacote e depois do comboio, em linha com a regra da L-105 de instrumento em pouso próprio. O estado real do pouso está [não verificado]. [x_avais.txt:5] [app/docs/LEIS.md:153] [nao verificado]

**2130(a)/(b), atribuição do dia, data civil e herança — SEGUE ABERTO.** O aval mantém “dia do par” e deixa o trabalho da PAR no escopo descrito, mas não explica como a atribuição posicional do R3 respeita a exigência de dia julgado, nem resolve o fallback por data civil no filtro da ata ou a herança geral e sua fronteira de 6 horas. Essas são as questões dos achados anteriores 7, 8 e 9; não há trecho do aval que as feche. [x_avais.txt:3] [x_avais.txt:7] [x_confere_noite_r.md:7–9] Os textos de lei e corte relevantes constam na cópia, mas a aplicação exata a esses casos permanece [não verificado]. [app/docs/LEIS.md:153] [app/docs/CORTES.md:658]

**2130(d) e dinheiro — CONFERE, com a divergência acima.** A regra geral do aval para dia sem julgamento — manter o colaborador no mensal e no TXT, marcar “não sei” e barrar o export com lista — é explícita. A via de exportada fora da guarda, contudo, diverge da L-113 x DINHEIRO 2 como apontado acima. [x_avais.txt:2] [x_avais.txt:5] [app/docs/LEIS.md:155–156]

**Invariantes de juiz e escritor único — [não verificado].** O material fornecido não traz o texto integral dos quatro invariantes do 2130 nem evidência suficiente para conferir cada função/escritor citados contra a cópia. A referência do aval a `MotorBase.calcular_mes` como escritor único e o estado de `GUARDA_COMPETENCIA` foram reportados no laudo anterior, não revalidados aqui. [x_avais.txt:7] [x_confere_noite_r.md:10] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## Achados anteriores

1. **30/60 versus outras durações — RESOLVIDO.** O aval esclarece que o devido vem do cadastro existente, inclusive overrides, e que 30/60 são valores da CCT, não filtro de duração. [x_avais.txt:2] [x_confere_noite_r.md:1]
2. **Furo só de intervalo bloqueando folha — RESOLVIDO.** O aval ressalva expressamente que o dia com E/S batidas e furo só de intervalo é pagável e não bloqueia. [x_avais.txt:2] [x_confere_noite_r.md:2]
3. **Referência de código e alcance de cadastro ausente — SEGUE ABERTO EM PARTE.** O aval determina que dia sem julgamento fica no mensal/TXT e que o export barra com lista; não delimita se “cadastro ausente” abrange vínculo, escala ou previsto com veredito próprio. A parte ambígua do achado anterior não foi resolvida. [x_avais.txt:2] [x_confere_noite_r.md:3]
4. **Intervalo ainda alterando a PAR — RESOLVIDO NO CONTRATO.** O aval manda voltar à base todos os efeitos de intervalo e retirar esses casos dos testes da PAR. Se a cópia já cumpre isso, está [não verificado]. [x_avais.txt:3] [x_confere_noite_r.md:4] [nao verificado]
5. **Publicação sem veredito e pendência de HE — SEGUE ABERTO.** O aval mantém “publicação sem veredito”, sem dizer qual veredito pode faltar ou qual pendência impede a publicação. [x_avais.txt:3] [x_confere_noite_r.md:5]
6. **Ordem do merge — SEGUE ABERTO.** O trecho do aval sobre pouso próprio refere-se ao oráculo/instrumento; não especifica se “merge integrado” é montagem de árvore candidata ou merge na árvore de destino. [x_avais.txt:5] [x_confere_noite_r.md:6] [nao verificado]
7. **Atribuição posicional do dia pelo R3 — SEGUE ABERTO.** O aval não resolve o conflito descrito acima com o requisito de dia julgado. [x_avais.txt:3,7] [x_confere_noite_r.md:7]
8. **Fallback por data civil — SEGUE ABERTO.** O aval não revoga nem delimita o fallback apontado na conferência anterior. [x_avais.txt:7] [x_confere_noite_r.md:8]
9. **Herança geral e fronteira de 6 h — SEGUE ABERTO.** O aval não delimita a regra de herança para além do corte específico citado na conferência anterior. [x_avais.txt:7] [x_confere_noite_r.md:9]
10. **“Indenização só pela flag” — RESOLVIDO.** O aval restringe a flag ao intervalo não batido e diz que a L-031 complemento vence a leitura anterior do 2130. [x_avais.txt:2,7] [x_confere_noite_r.md:10]

A identidade Git do hash indicado não foi confirmada: a consulta local de Git falhou porque o diretório não é reconhecido como repositório. [não verificado]

## 12/12 06:23 · sessao a1733b4ccda1 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: devolver as divergencias ao chat antes da proxima volta da PAR | onde: x_avais.txt:3

A conferência encontrou **seis pontos abertos**: cinco da conferência anterior e uma referência ao corte 529 que não diz o que o aval atribui a ele. O novo aval manda devolver divergências ao chat sem executar e parar apenas a obra afetada. [x_avais.txt:7]

A cópia foi examinada somente por leitura. Ela não contém metadados Git; portanto, sua identidade com o hash informado está **[nao verificado]**. Os resultados da c36 abaixo são os registrados no laudo fornecido, não uma execução desta conferência. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## Divergências

1. **DIVERGENCIA — universo do mensal e do TXT; achado anterior 3 segue aberto.** O novo aval diz que “dia sem julgamento nunca tira o colab do mensal nem do TXT”, mas também que “a porta do export barra com a lista”; a PAR recebe essa regra “sem citar linha”. [x_avais.txt:2] [x_avais.txt:3] O código atual classifica como `fora` casos de `cadastro_zero` e `furo_espelho`. [app/folha/export.py:1062] [app/folha/export.py:1075] [app/folha/export.py:1084] O aval corrige a referência anterior a `views.py:182`, mas não delimita como a regra se combina com esses vereditos já existentes nem o significado de permanecer “no TXT” quando a porta barra a emissão. [x_avais.txt:3] [app/folha/views.py:183]

2. **DIVERGENCIA — publicação sem veredito e pendência; achado anterior 5 segue aberto.** A PAR conserva “pendencia no partido e publicacao sem veredito”, sem identificar o veredito ou a pendência em cada caso. [x_avais.txt:3] A L-097 distingue a decisão de HE e a exceção de feriado trabalhado com escala certa; o laudo registra 180 min de HE100 em feriado e, sem cadastro, 240 min sem pendência contra 300 min pendentes. [x_leis_vivo.md:117] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] O texto ainda deixa ao construtor a decisão sobre quais desses fatos podem ser publicados. [nao verificado]

3. **DIVERGENCIA — R3 publica dia fora do juiz; achado anterior 7 segue aberto.** O aval mantém os quatro invariantes do 2130 e conserva para a PAR o “dia do par”. [x_avais.txt:1] [x_avais.txt:3] A conferência anterior registra o invariante “nenhum juiz novo” e o requisito de dia julgado; na sonda, o R3 formou `13–17` e publicou o dia para a dupla, enquanto o juiz havia publicado dois turnos abertos. [x_confere_noite_r.md:35] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] A L-115 dá papel de saída posicional à última batida após pausa fechada, mas o novo aval não esclarece essa publicação de **dia** pelo R3. [x_leis_vivo.md:155] [x_avais.txt:3] [nao verificado]

4. **DIVERGENCIA — fallback civil na PAR; achado anterior 8 segue aberto.** O 2130 veda data civil como fallback, conforme registrado na conferência anterior. [x_confere_noite_r.md:37] A cópia usa `localizar(e).date()` quando falta a chave no mapa; o laudo registra que isso eliminou um par sem mapa antes da anomalia de dia pendente. [app/ponto/motor_calculo_v2.py:730] [app/ponto/motor_calculo_v2.py:733] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] O novo texto diz “sem data civil (sem mapa = ‘nao sei’)” no item **TOLERANCIA 04**, sem dizer se a cura do filtro herdado integra a PAR. [x_avais.txt:4]

5. **DIVERGENCIA — herança geral e fronteira de 6 horas; achado anterior 9 segue aberto.** O corte RAMO2 determina, **no feriado**, herança para intervalo **menor que 6 h**. [x_cortes_obra.txt:658] A cópia admite `_gap_h <= 6` e pode reatribuir o dia sob guardas próprias; a sonda registra um segundo par julgado em D+1, mas contabilizado em D nas três cópias. [app/ponto/motor_calculo_v2.py:2663] [app/ponto/motor_calculo_v2.py:2667] [app/ponto/motor_calculo_v2.py:2690] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] O novo aval mantém os invariantes, mas não delimita a herança geral nem a fronteira exata. [x_avais.txt:1]

6. **DIVERGENCIA — referência ao corte 529.** O aval diz: “DIFF sombra: diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. [x_avais.txt:4] O corte indicado na cópia, `RESPOSTAS-COERENCIA-1.4`, trata de `aplicar_tolerancia` e diz “DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. [app/docs/CORTES.md:529] A distinção entre diferença explicada e não explicada não consta nesse texto citado; a existência de outro corte que a estabeleça está **[nao verificado]**.

## Demais achados anteriores

- **1 — RESOLVIDO pelo aval.** O trecho “30/60 sao os valores da CCT, nao filtro” e “devido = o cadastrado do dia pelo leitor existente (overrides inclusive)” elimina a restrição ambígua para cadastros de outras durações. [x_avais.txt:2] O leitor existente documenta inclusive duração cadastrada de 90 minutos e consulta as pausas do dia. [app/ponto/juiz_batida.py:136] [app/ponto/juiz_batida.py:141] [app/ponto/juiz_batida.py:153]

- **2 — RESOLVIDO pelo aval.** O trecho “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra” explicita a exceção que faltava. [x_avais.txt:2] A L-033 diz que esse dia é pagável e que a pergunta segue aberta sem bloquear. [x_leis_vivo.md:83]

- **4 — RESOLVIDO quanto à ordem dada; execução [nao verificado].** O aval manda voltar à base “tudo de intervalo”, nomeia os deltas 720→660, 360→60 e 40→0, e retira os casos de intervalo dos testes da PAR. [x_avais.txt:3] O laudo também aponta outros efeitos e testes de intervalo na c36; a devolução efetiva à base ainda não foi demonstrada. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:21] [nao verificado]

- **6 — RESOLVIDO quanto à redação anterior.** O novo aval substitui integralmente o 0015 e não repete o “merge integrado” antes do DIFF; preserva os invariantes do 2130 e ordena verificador, DIFF sombra e Opus final. [x_avais.txt:1] [x_avais.txt:7] A execução dessa sequência está **[nao verificado]**.

- **10 — RESOLVIDO pela hierarquia declarada.** O aval restringe a flag ao intervalo não batido e diz que o complemento L-031 vence a expressão “so pela flag” do 2130. [x_avais.txt:4] A L-031 complemento determina indenização da pausa batida a menor independentemente da flag; a L-031 SDF determina zero para escala reconhecida por cadastro. [x_leis_vivo.md:80] [x_leis_vivo.md:81]

## Conferência dos demais itens comuns e referências

- **CONFERE — hierarquia e intervalo.** O aval declara `LEIS.md vivo > dossie/BACKLOG` e corte mais novo acima do mais velho. [x_avais.txt:1] O complemento L-031 diz que o devido é o cadastrado e que o suprimido é devido menos batido, sem tolerância; portanto, o trecho do dossiê que previa zero cede pela hierarquia declarada. [x_leis_vivo.md:80] A leitura da flag está adiada até cadastro com trilha, e a L-032 manda descontar o intervalo cadastrado. [x_leis_vivo.md:79] [x_leis_vivo.md:82] A referência específica `LEIS.md:195` para esse adiamento está **[nao verificado]**; o próprio texto da L-031 na linha 79 contém a emenda. [x_leis_vivo.md:79]

- **CONFERE — SDF e pergunta de intervalo.** A L-031 SDF exige reconhecimento por cadastro com nome e leitor, nunca por nome de texto; o aval reserva o uso do nome à lista de homologação. [x_leis_vivo.md:81] [x_avais.txt:2] A L-033 mantém aberta a pergunta no caso protegido. [x_leis_vivo.md:83] O cadastro SDF vigente e o resultado da lista de homologação estão **[nao verificado]**.

- **CONFERE — separador, juiz e escritor como limites declarados.** O V6 conserva o separador por classe, mantém 26 h e proíbe porta nova; a L-020 protege o DNA da célula, e a L-007 exige um escritor por estado. [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:71] [x_leis_vivo.md:58] A conformidade da próxima implementação com esses limites está **[nao verificado]**.

- **CONFERE — guarda e caminho de exportada fora dela, pela precedência do corte mais novo.** A guarda da cópia contém 09/2026, e o comando possui `--motivo-exportada`. [app/ponto/services/fechamento.py:39] [app/ponto/management/commands/recalcular_fechamento.py:87] O verbete L-113 × DINHEIRO 2 descreve DIFF prévio e substituição de TXT para exportada fora da guarda; o corte posterior ESPELHO-ONLINE dispensa impacto prévio como portão e manda lista ao DP sem TXT de reposição. [x_leis_vivo.md:158] [app/docs/CORTES.md:663] O próprio aval adota esse corte mais novo para esse caminho. [x_avais.txt:5]

- **CONFERE — Oráculo como instrumento e pronto.** A L-105 exige pouso próprio de instrumento depois do produto; o aval preserva essa separação. [x_leis_vivo.md:133] [x_avais.txt:6] A sequência “verificador sem bloqueio → DIFF sombra comp 11 por empresa → Opus final” está expressa no aval; o V6 continua exigindo os 29 casos, negativos e antes × depois na sombra. [x_avais.txt:7] [app/docs/PROMPTS.md:2852] O cumprimento desses portões está **[nao verificado]**. [nao verificado]

O caso literal `S01:00/E01:02 → 60`, a regra de cada pausa julgada isoladamente e a integralidade dos invariantes do 2130, além dos trechos reproduzidos na conferência anterior, estão **[nao verificado]**. [x_avais.txt:1] [x_avais.txt:2] [x_confere_noite_r.md:21]

## 12/12 06:21 · sessao c739028e8e92 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 7 | proximo: devolver ao chat os 7 achados antes da próxima volta da PAR | onde: x_avais.txt:3

Conferi o `CONFERE-RESPOSTAS-1112-0105` para a PAR-PELO-TURNO e os itens comuns. Dos dez achados anteriores, cinco foram resolvidos pelo texto e cinco seguem abertos. Há duas divergências adicionais de referência. A conferência usa `x_leis_vivo.md` como o LEIS vivo indicado no pedido. Na cópia, `app/docs/LEIS.md:79–82` ainda traz a sequência anterior, sem as duas entradas novas da L-031. A entrega segue nesta resposta, sem gravar `r.md`. Identidade Git do hash, conteúdo integral do 2130 e execução da próxima volta [nao verificado]. [x_avais.txt:1–7] [x_confere_noite_r.md:1] [x_leis_vivo.md:79–83] [app/docs/LEIS.md:79–82]

## DIVERGENCIA

1. **Regra (d) — o alcance de “dia sem julgamento” segue aberto, achado anterior 3.** O aval manda preservar o colaborador no mensal e no universo do TXT e barrar o lote com a lista. A referência anterior a `views.py:182` saiu. O mensal da cópia já inclui o colaborador apesar de disputa, mas o TXT ainda distingue a porta do lote da classificação individual, que pode pôr o colaborador `fora` por `cadastro_zero` ou `furo_espelho`. O retentor também distingue ausência de célula ou veredito de ausência de vínculo e das isenções. A L-103 dá zero declarado ao caso específico de dia sem turno pareado. Falta delimitar se “dia sem julgamento” é só o par sem dia no mapa da PAR ou também a ausência de decisão da célula e quais desses casos passam da exclusão individual ao bloqueio do lote. [x_avais.txt:2–3] [app/ponto/services/fechamento.py:785–788] [app/folha/views.py:133–140] [app/folha/views.py:181–188] [app/folha/views.py:226–237] [app/folha/export.py:1062–1089] [app/folha/export.py:1302–1309] [app/folha/export.py:1419–1435] [app/docs/LEIS.md:129]

2. **PAR — “publicação sem veredito” segue ambígua, achado anterior 5.** O aval mantém literalmente “pendencia no partido e publicacao sem veredito”. O 2130(b), conforme o trecho transcrito, exige “não sei” sem dia julgado. A L-097 trata separadamente a decisão de HE, a retenção por HE pendente e o feriado que paga direto pelo ciclo. A c36 publicou 180 min de HE100 no feriado e registrou 240 min sem pendência e 300 min com pendência no caso sem cadastro. A ressalva da L-033 resolve o furo só de intervalo. Continua sem indicação qual veredito pode faltar para cada publicação da PAR. [x_avais.txt:2–3] [x_confere_noite_r.md:7] [app/docs/LEIS.md:81] [app/docs/LEIS.md:115] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

3. **2130(a)/(b) — publicação de dia pelo R3 segue aberta, achado anterior 7.** “Nenhum juiz novo” e “sem dia julgado = não sei” continuam valendo. Na sonda `08E 12S 13E 17E`, o juiz publicou `08–12`, `13–aberto` e `17–aberto`, e a c36 acrescentou `(13h,17h): D` ao mapa de pares julgados. Na cópia disponível, o R3 já credita o trecho no período aberto. A L-115 decide o papel posicional da saída depois da pausa fechada. O aval mantém “dia do par” e “publicação sem veredito” sem esclarecer a publicação adicional do dia pelo R3 que o laudo apontou. [x_avais.txt:1–3] [x_confere_noite_r.md:7] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [app/docs/LEIS.md:153] [app/ponto/motor_calculo_v2.py:2811–2824] [app/ponto/motor_calculo_v2.py:2835–2858]

4. **2130(b) — data civil ainda elimina par sem mapa, achado anterior 8.** O 2130 veda o recurso à data civil, e o item 04 repete “sem data civil (sem mapa = ‘nao sei’)”. O filtro da ata na cópia ainda usa `localizar(e).date()` quando falta a chave no mapa. Na c36, a ata de 08h–17h eliminou o par 06h–06h30 antes que ele pudesse aparecer como pendente. O texto confirma a regra, mas a eliminação pelo filtro segue aberta na evidência disponível. [x_avais.txt:1] [x_avais.txt:4] [x_confere_noite_r.md:7] [app/ponto/motor_calculo_v2.py:727–735] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]

5. **2130(a)/(b) — compatibilidade com a herança de dia segue aberta, achado anterior 9.** O corte RAMO2 manda herdar no feriado com vão **menor que 6 h**. O motor aplica a herança geral com `0 <= _gap_h <= 6` e pode substituir o dia vindo do juiz. O corte de 06/12 reserva esse ramo à VAO-DA-JORNADA-JUIZ, e o de 04/12 conserva a borda inclusiva na transferência de autoridade, com as 6 h exatas em fatia própria. Dono e fronteira têm decisão escrita. O 0105 mantém ao mesmo tempo o “dia do par” e os invariantes do 2130, sem explicitar como a PAR certifica o caso em que o juiz publica D+1 e a herança reservada a outra obra ainda contabiliza em D. A condição de feriado na sonda [nao verificado]. [x_avais.txt:1–3] [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497–3498] [app/docs/PROMPTS.md:3609] [app/ponto/motor_calculo_v2.py:2660–2691] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]

6. **INTERVALO(a) — o leitor existente não entrega todos os overrides nem os valores por pausa.** O aval pede “o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada e julgada sozinha”. Na cópia, `intervalo_cadastrado` usa o retorno de `pausas_do_dia` para somar duas ou mais pausas. Com zero ou uma, consulta os campos do template. A leitura por vínculo, por sua vez, preserva a pausa vazia do DNA da célula. A fórmula da L-031 complemento confere, mas a remissão ao leitor deixa ambígua a fonte do valor devido quando um override muda uma única pausa ou quando o DNA do dia diverge do template. O laudo da c36 registra 135 min descontados do template com vínculo do dia sem pausa. Este achado toca a fronteira com a PAR porque o aval reserva o cálculo de intervalo à INTERVALO. [x_avais.txt:2–3] [x_leis_vivo.md:71] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:150–180] [app/escala/models.py:298–308] [app/escala/models.py:1193–1219] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15]

7. **DIFF — o corte 529 não contém a distinção citada no item 07.** O aval diz “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI”. O `RESPOSTAS-COERENCIA-1.4` diz “diferenca > 0 = PAREI com numero”. A ordem mais nova enuncia a distinção. A divergência é atribuí-la à fonte citada, que exige DIFF na sombra da comp 11 e não faz essa distinção. [x_avais.txt:4] [x_avais.txt:7] [app/docs/CORTES.md:529]

## CONFERE

- **Hierarquia, autorização e escopo da PAR.** A linha viva registra o 2130 como autorização de motor dentro do escopo, compatível com a exigência de aval explícito. O V6 mantém antecipação e prorrogação na mesma jornada, separador por classe, previsto + 4 h como limiar da C9, limite de 26 h e portas existentes. O 0105 manda devolver à base as mudanças de intervalo e retirar seus casos dos testes da PAR. O dossiê e os cortes anteriores continuam aplicáveis no que o texto preserva. [x_avais.txt:1–3] [x_backlog_linha.txt:1] [x_cortes_obra.txt:645] [app/docs/PROMPTS.md:2852] [app/docs/BACKLOG.md:2150] [CLAUDE.md:31–32] [CLAUDE.md:118–121] [nao verificado]
- **INTERVALO(a), (b), (c) e piso curto.** A L-031 complemento manda usar o devido cadastrado, subtrair o gozo reconhecido sem tolerância e aplicar a regra à pausa batida a menor qualquer que seja a flag. A leitura da flag segue adiada no estado da L-031. O desconto do não batido vem da L-032, e a pergunta segue pelo corte do miolo, que distingue a lâmpada apagada da pausa livre. A L-031 SDF prevê zero indenizado com reconhecimento por cadastro. O uso do nome na lista de homologação é leitura. O teste da cópia traz `S01:00/E01:02` e espera 60 min indenizados. Execução do teste e cadastro SDF vigente [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:79–83] [x_leis_vivo.md:195] [app/docs/CORTES.md:424] [app/docs/PROMPTS.md:3651] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] [nao verificado]
- **Regra (d), exceção da L-033, falta e DSR.** A lei diz literalmente que o dia com entrada e saída batidas e só a batida de intervalo faltando é “PAGAVEL” e que a pergunta “segue aberta sem bloquear”. A exceção já está no retentor da cópia. A c36 ainda levou intra e HE a `nao_decide` nesse cenário. Na contraprova de dia sem julgamento, a c36 preservou 11 h de falta e um DSR perdido, e a saída realmente órfã ficou fora dos pares. [x_avais.txt:2–3] [x_leis_vivo.md:83] [app/docs/LEIS.md:81] [app/docs/LEIS.md:120] [app/folha/export.py:1274–1281] [app/folha/export.py:1295–1299] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]
- **2130(c)/(d), tolerância e C9.** A precedência explícita da L-031 complemento resolve “indenização só pela flag”. Os itens comuns preservam uma autoridade para alinhamento e dia, e indicam “não sei” quando a resposta do juiz falta. A C9 vem do juiz do turno, como já determinava o corte QUATRO. A cópia lê o carimbo do juiz em `teto_na_lista` e tem uma lavra de snapshot. O escritor de `PeriodoCalculo.c9` em `MotorBase.calcular_mes` consta do laudo da c36. A cópia aberta tem o método, sem esse campo na declaração de `PeriodoCalculo`. Presença do campo na árvore que a TOLERÂNCIA receberá [nao verificado]. [x_avais.txt:1] [x_avais.txt:4] [x_leis_vivo.md:79–80] [app/docs/PROMPTS.md:3658] [app/docs/PROMPTS.md:3667] [app/ponto/motor_calculo_v2.py:208–288] [app/ponto/motor_calculo_v2.py:2518] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:110–116] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]
- **GUARDA e DINHEIRO.** `LEIS.md:158` confere pela numeração do anexo vivo, com a regra em `app/docs/LEIS.md:156` na cópia. `GUARDA_COMPETENCIA` contém somente `(9, 2026)`. Para a exportada fora da guarda, ESPELHO-ONLINE é o corte mais novo e sustenta recálculo pelo caminho genérico, lista ao DP no ato, sem DIFF como condição de apply e sem TXT de reposição. `--motivo-exportada` existe no comando genérico e passa o motivo à trilha. O serviço publica Pauta DP quando o gravado da exportada muda. Isso é compatível com a vedação do V6 de atuar em exportada pela PAR. Estado de exportação por empresa e entrega de lista ao DP [nao verificado]. [x_avais.txt:5] [x_leis_vivo.md:158] [app/docs/LEIS.md:155–156] [app/docs/CORTES.md:663] [.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39] [app/ponto/services/fechamento.py:39–53] [app/ponto/services/fechamento.py:613–624] [app/ponto/services/fechamento.py:1521–1526] [app/ponto/management/commands/recalcular_fechamento.py:87] [app/ponto/management/commands/recalcular_fechamento.py:127–133] [app/docs/PROMPTS.md:2852]
- **“Pronto em cada uma” e pouso.** A ordem escrita é verificador sem bloqueio, DIFF sombra da comp 11 para as empresas 2, 3 e 4, depois Opus final. O V6 conserva os 29 casos, o papel de cada batida, os negativos e a comparação na sombra. A L-114 exige a bateria pela regra e define o DIFF como medida de impacto. A L-105 manda produto primeiro e instrumento em pouso próprio. A ordem é compatível com o B3 e a L-107. Execução dos 29 casos, DIFF, Opus final e pouso [nao verificado]. [x_avais.txt:6–7] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:131] [app/docs/LEIS.md:133] [app/docs/LEIS.md:154] [.claude/skills/paradas-e-avais/SKILL.md:20–31] [nao verificado]

## Fechamento dos dez achados anteriores

| Nº | Situação frente ao 0105 |
|---|---|
| 1 | **RESOLVIDO.** “30/60 sao os valores da CCT, nao filtro”. A limitação anterior saiu. A divergência 6 é sobre o leitor do cadastro, uma questão distinta. [x_avais.txt:2] [x_leis_vivo.md:80] |
| 2 | **RESOLVIDO.** “dia com E/S batidas e furo SO de intervalo e pagavel [...] e nao barra”. A ressalva antes ausente está escrita. [x_avais.txt:2] [x_leis_vivo.md:83] |
| 3 | **SEGUE ABERTO.** A citação de `views.py:182` saiu. O alcance do bloqueio diante das classificações individuais segue aberto na divergência 1. [x_avais.txt:2–3] [app/folha/export.py:1062–1089] |
| 4 | **RESOLVIDO pelo aval.** “tudo de intervalo volta a base” e “casos de intervalo saem dos testes dela”. A ordem inclui os deltas de 720→660, 360→60 e 40→0. A c36 documenta esses efeitos e outros deltas de intervalo. A reversão em c37 [nao verificado]. [x_avais.txt:3] [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11] | [nao verificado]
| 5 | **SEGUE ABERTO.** “publicacao sem veredito” foi reiterado sem identificar o veredito. Divergência 2. [x_avais.txt:3] [app/docs/LEIS.md:115] |
| 6 | **RESOLVIDO.** Saiu o “merge integrado” antes das verificações. A sequência passou a ser “verificador sem bloqueio -> DIFF sombra [...] -> opus final”, com o B3 aplicado ao merge da obra. [x_avais.txt:7] [app/docs/LEIS.md:133] [.claude/skills/paradas-e-avais/SKILL.md:20–31] | [nao verificado]
| 7 | **SEGUE ABERTO.** A nova publicação do dia pelo R3 continua sem resposta específica no aval. Divergência 3. [x_avais.txt:1–3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] |
| 8 | **SEGUE ABERTO.** “Sem data civil” reafirma o requisito. O filtro herdado ainda elimina o par sem mapa na sonda. Divergência 4. [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| 9 | **SEGUE ABERTO** quanto à convivência entre o 2130 e o efeito herdado no resultado da PAR. Os cortes anteriores já dão dono ao ramo geral e à fronteira. Divergência 5. [x_avais.txt:1–3] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3609] |
| 10 | **RESOLVIDO.** “L-031 complemento vence o ‘so pela flag’ do 2130” e a leitura da flag “SEGUE ADIADA”. Pausa batida a menor segue o complemento, e SDF segue o verbete próprio. [x_avais.txt:2] [x_avais.txt:4] [x_leis_vivo.md:79–81] |

## 12/12 06:20 · sessao 6b4b631b02b7 · - · - · origem=Ronald (tmux)

**Dinheiro e GUARDA — CONFERE no mérito.** O corte ESPELHO-ONLINE, posterior à redação de L-113 × DINHEIRO 2, prevê recalcular a exportada fora da guarda, sem DIFF como portão nem TXT de reposição, com Pauta DP no ato. A cópia declara apenas 09/2026. O comando aceita `--motivo-exportada`, repassa o motivo ao escritor e o serviço publica a mudança na mesma transação. A referência literal `LEIS.md:158` não confere na cópia, onde a declaração está em `:156`. [x_avais.txt:5] [app/docs/CORTES.md:663] [.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39] [app/docs/LEIS.md:155–158] [app/ponto/services/fechamento.py:39–53] [app/ponto/services/fechamento.py:613–624] [app/ponto/services/fechamento.py:1159] [app/ponto/services/fechamento.py:1521–1526] [app/ponto/management/commands/recalcular_fechamento.py:87] [app/ponto/management/commands/recalcular_fechamento.py:127–133]

**Achado 6 — RESOLVIDO pelo aval.** “Verificador sem bloqueio → DIFF sombra comp 11 por empresa (2, 3, 4) → opus final” substitui o rito que admitia merge antes da certificação. L-107 e B3 preservam o portão do merge. A bateria do V6 conserva os 29 casos, negativos e antes × depois em sombra, com DIFF como medida de impacto pela L-114. Execução desses portões [nao verificado]. [x_avais.txt:7] [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:133] [app/docs/LEIS.md:154] [.claude/skills/paradas-e-avais/SKILL.md:20–30]

**Achado 3 — a citação antiga foi retirada e o universo segue aberto.** O juiz ainda pode excluir por `cadastro_zero` ou `furo_espelho`. A medição do portão pula quem o juiz exclui. O 0105 determina preservar o colaborador e barrar o lote com lista, mas “dia sem julgamento” ainda pode alcançar casos que já têm exclusão de cadastro, conforme a leitura do termo. [x_avais.txt:2–3] [app/folha/views.py:133–140] [app/folha/views.py:182–191] [app/folha/export.py:1075–1089] [app/folha/porta_export.py:530–536]

**Achado 9 — 0105 conserva invariantes sem enfrentar expressamente a herança, mas o corte vivo define o dono.** O corte de 06/12 reserva `:2691` para VAO-DA-JORNADA-JUIZ e proíbe tocar o sítio na fatia da PAR. O corte anterior distingue `<6 h` no feriado e `<=6 h` na regra geral, preservando a inclusão provisoriamente e remetendo a fronteira exata ao ticket próprio. [x_avais.txt:1] [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497–3498] [app/docs/PROMPTS.md:3609] [app/ponto/motor_calculo_v2.py:2663–2691]

**TOL 06 e 07.** `MotorBase.calcular_mes` existe na cópia, que ainda expõe o C9 legado via carimbo de separação do juiz e lavra de lista. A publicação de `PeriodoCalculo.c9` por um escritor é evidência do laudo c36. O corte 529 existe e diz “diferenca > 0 = PAREI com numero”. A permissão de continuar com diferença amparada por lei vem do 0105, que é mais novo. [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:2518] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:110–114] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [app/docs/CORTES.md:529]

## 12/12 06:20 · sessao 459567514ff1 · - · - · origem=Ronald (tmux)

- **Anterior 4 — RESOLVIDO pelo aval.** “Tudo de intervalo volta a base” e os casos saem dos testes da PAR. A c36 ainda registra 720→660 de HE100, 360→60 de HE semanal, 40→0 de indenização e outros deltas. A reversão na próxima candidata está [nao verificado]. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11] [nao verificado]
- **Anterior 5 — SEGUE ABERTO.** “Pendencia no partido e publicacao sem veredito” continua sem nomear o veredito dispensado. A L-097 exige decisão para HE pendente e admite pagamento direto de feriado elegível pelo ciclo. A c36 traz 180 min de HE100, 240 min sem pendência e 300 min com pendência. [x_avais.txt:3] [app/docs/LEIS.md:115] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]
- **Anterior 7 — SEGUE ABERTO.** A L-115 dá papel de saída pela posição. Na c36, o R3 também publicou o dia de `13h–17h` no mapa de pares, embora o juiz devolvesse as duas entradas abertas. A cópia local comprova o crédito legado sem essa atribuição explícita. [x_avais.txt:1] [app/docs/LEIS.md:153] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [app/ponto/motor_calculo_v2.py:2802–2847]
- **Anterior 8 — SEGUE ABERTO.** O aval explicita “sem data civil” em TOLERÂNCIA 04 e reafirma o 2130. A cópia ainda usa `localizar(e).date()` quando falta chave no filtro da ata, e a c36 eliminou `06h–06h30` antes da pendência. Há também um corte anterior que manda o filtro ler o dia da jornada. [x_avais.txt:1] [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] [app/docs/PROMPTS.md:1491] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **Anterior 9 — SEGUE ABERTO quanto à compatibilidade na PAR.** O corte de 04/12 já atribui a regra geral `0 <= _gap_h <= 6` ao ticket ACHADO-MOTORBASE-VAO-6H e reserva os 360 minutos exatos a uma fatia sem vez. O corte de feriado usa `< 6 h`. O aval novo reafirma o juiz único sem dizer como o ramo geral, que sobrescreve o dia julgado, se encaixa nesse invariante. [x_avais.txt:1] [app/docs/CORTES.md:658] [app/docs/PROMPTS.md:3481] [app/docs/TICKETS.md:1205] [app/ponto/motor_calculo_v2.py:2663–2691]
- **Piso curto — CONFERE.** O teste existente dá cadastro 60, contém `S01:00/E01:02` e espera 60 indenizados. A autoridade mantém a marca geométrica e exclui do gozo o par abaixo de 15 min. Execução [nao verificado]. [app/ponto/tests/test_bug100_intra_da_autoridade.py:55] [app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99] [app/ponto/turnos.py:501–529] [nao verificado]
- **C9 — CONFERE como contrato.** O corte exige leitura a partir do juiz em todos os leitores. A cópia lê o carimbo do pareador em `teto_na_lista` e lavra o snapshot nessa porta. O escritor `PeriodoCalculo.c9` foi observado pelo laudo da c36, em outra cópia. [app/docs/PROMPTS.md:3658] [app/docs/PROMPTS.md:3667] [app/ponto/turnos.py:172–195] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:110–116] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]
- **Remissão de TOLERÂNCIA 07 — DIVERGENCIA.** O aval atribui ao corte 529 seguir com diferença explicada. O corte 529 diz literalmente “diferenca > 0 = PAREI com numero”. [x_avais.txt:4] [app/docs/CORTES.md:529]

## 12/12 06:20 · sessao 3a1541b53da3 · - · - · origem=Ronald (tmux)

**Anteriores 1, 2 e 10 — RESOLVIDOS pelo aval.** O 0105 esclarece que 30/60 são valores da CCT, preserva a exceção pagável do furo só de intervalo e faz a L-031 complemento prevalecer sobre “só pela flag”. A leitura da flag continua adiada. A c36 ainda contradiz a exceção da L-033 na sonda com dia julgado. [x_avais.txt:2–4] [x_leis_vivo.md:79–83] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

**Anterior 3 — SEGUE ABERTO no alcance.** A referência incorreta a `views.py:182` saiu. “Dia sem julgamento” pode ser o par da PAR sem dia no mapa ou alcançar também a falta de veredito, célula, vínculo ou previsto. Hoje o mensal e o TXT têm critérios distintos. A view chama a porta do lote em `:136`, recalcula e classifica em `:182–188`, e a inclusão individual ainda pode sair por `cadastro_zero` ou `furo_espelho`. A falta de vínculo impede a retenção por falta de célula, e desligados e isentos são dispensados da retenção pelo veredito. O aval deixa a incidência dessas exclusões em aberto. [x_avais.txt:2–3] [app/ponto/services/fechamento.py:785–788] [app/folha/views.py:133–140] [app/folha/views.py:181–188] [app/folha/views.py:226–237] [app/folha/export.py:1062–1089] [app/folha/export.py:1322–1337] [app/folha/export.py:1419–1435] [app/docs/CORTES.md:525]

**DIVERGENCIA no leitor citado para INTERVALO.** O aval diz “pelo leitor existente (overrides inclusive)” e “Cada pausa cadastrada e julgada sozinha”. `intervalo_cadastrado` só usa a lista diária quando contém mais de uma pausa, devolve o total e, com zero ou uma, recorre aos campos de template. `TipoEscala.pausas_do_dia` reconhece o override e `EscalaColaborador.pausas_do_dia` obedece ao DNA congelado. A implementação atual do leitor citado não prova a promessa sobre a duração individual ou a precedência do dia. [x_avais.txt:2] [app/ponto/juiz_batida.py:136–180] [app/escala/models.py:281–308] [app/escala/models.py:1177–1219] [app/docs/LEIS.md:71]

**CONFERE no piso curto e na pergunta.** O teste-fonte usa literalmente S01:00/E01:02 e exige 60 min indenizados. A L-033 conserva a pergunta e o corte do miolo a vincula à lâmpada do DNA, com exclusão expressa da pausa livre. Execução do teste e comportamento do novo comboio [nao verificado]. [app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99] [x_leis_vivo.md:83] [app/docs/CORTES.md:424] [nao verificado]

**DIVERGENCIA na remissão TOLERÂNCIA 07.** O aval deixa seguir a diferença explicada por lei e remete ao corte 529. O corte diz literalmente “diferenca > 0 = PAREI com numero”, sem essa distinção. [x_avais.txt:4] [app/docs/CORTES.md:529]

## 12/12 06:18 · sessao f947ebff9fb9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver os achados ao chat antes da próxima volta do construtor | onde: x_avais.txt:2

**CONFERE-RESPOSTAS-1112-0105 · PAR-PELO-TURNO.** Seis achados anteriores seguem abertos e cinco divergências são desta conferência. Cada achado entra uma vez no total. A leitura usou o LEIS vivo anexado e o código da cópia. A identidade Git do hash, o resultado da c37, o DIFF da competência 11 e o Opus final estão [nao verificado]. `x_avais.txt:1–7` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1`

### Os dez achados anteriores

| Nº | Veredito | Conferência |
|---|---|---|
| **1** | **CONFERE · RESOLVIDO** | O aval diz “30/60 sao os valores da CCT, nao filtro” e manda ler o cadastro do dia, inclusive overrides. A L-031 complemento diz “O DEVIDO e o do CADASTRO”. A duração de 90 min cabe nessa regra. A capacidade do leitor citado de entregar o valor por pausa é o achado **12**. `x_confere_noite_r.md:9` · `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:136–155` |
| **2** | **CONFERE · RESOLVIDO** | O aval passou a dizer “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. A L-033 diz “PAGAVEL” e mantém a pergunta aberta “sem bloquear”. A cópia tem a isenção na retenção da folha. A sonda da c36 ainda mostrou `nao_decide` nas rubricas de intra e HE, o que deixa a execução da correção [nao verificado]. `x_confere_noite_r.md:15` · `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1368–1375` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13` |
| **3** | **DIVERGENCIA · SEGUE ABERTO** | O aval retirou a referência errada a `views.py:182`, mas “nunca tira o colab do mensal nem do TXT” e “Universo do TXT pela regra (d)” deixam indefinido se a garantia se refere ao universo **avaliado pela porta** ou à **inclusão individual**. A porta do lote roda em `views.py:136`. Depois, `classificar_export` ainda devolve `fora` por `cadastro_zero` ou `furo_espelho`, inclusive quando falta veredito da célula. O aval também não delimita como “a porta do export barra” interage com o corte que diz que desligado “NAO retem a folha em NENHUM dia”. `x_confere_noite_r.md:17` · `x_avais.txt:2–3` · `app/folha/views.py:133–140` · `app/folha/views.py:181–188` · `app/folha/export.py:1075–1089` · `app/folha/export.py:1421–1434` · `app/docs/CORTES.md:525` |
| **4** | **DIVERGENCIA · SEGUE ABERTO** | O aval manda “tudo de intervalo volta a base” e retira esses casos dos testes da PAR. O último verificador fornecido ainda registra **720→660 min de HE100**, **360→60 min de HE semanal**, **40→0 min** na pausa da cauda e **120→60 min** nos dois vãos curtos. Também registra **135 min descontados** pelo template com o vínculo do dia sem pausa, onde a L-020 dá precedência ao DNA da célula. O escopo escrito **CONFERE**. A reversão no código e a retirada dos gabaritos na c37 estão [nao verificado]. `x_confere_noite_r.md:21` · `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:21` · `x_backlog_linha.txt:1` | [nao verificado]
| **5** | **DIVERGENCIA · SEGUE ABERTO** | “Pendencia no partido e publicacao sem veredito” continua sem nomear o veredito. O 2130(b) exige “nao sei” sem dia julgado. A L-097 exige decisão de HE onde a janela se aplica e permite pagar feriado diretamente pelo ciclo com escala certa. O contrato da PAR ainda manda registrar a pendência da **cauda do turno que vira**, inclusive em dia de dobra, com **0 HE automática**. A c36 publicou **180 min de HE100** na folga de feriado e tratou de forma diferente os pares sem cadastro de **240** e **300 min**. O texto deixa em aberto qual publicação a frase autoriza nesses casos. `x_confere_noite_r.md:23` · `x_avais.txt:3` · `x_leis_vivo.md:117` · `app/docs/PROMPTS.md:3667` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13` |
| **6** | **CONFERE · RESOLVIDO** | Saiu “merge integrado do comboio” antes do DIFF. A sequência agora é “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. O 2130(d) mantém DIFF e Opus antes do pouso, e o B3 de mão única condiciona o merge à árvore aprovada. `x_confere_noite_r.md:25` · `x_confere_noite_r.md:45` · `x_avais.txt:7` · `app/docs/LEIS.md:133` · `.claude/skills/paradas-e-avais/SKILL.md:20–30` |
| **7** | **DIVERGENCIA · SEGUE ABERTO** | O 2130(a)/(b) exige “nenhum juiz novo” e “sem dia julgado = ‘nao sei’”. Na c36, o juiz devolveu `08–12`, `13–aberto` e `17–aberto` para `08E 12S 13E 17E`, e o R3 publicou o dia da dupla `13–17`. A cópia contém o crédito posicional herdado. O laudo atribui à c36 a publicação do dia da dupla e à base o crédito dos **240 min**. A L-115 dá o papel da última saída após pausa fechada. A publicação pelo juiz do par segue sem comprovação. `x_confere_noite_r.md:33` · `x_avais.txt:1–3` · `x_leis_vivo.md:155` · `app/ponto/turnos.py:621–644` · `app/ponto/motor_calculo_v2.py:2810–2841` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:5` |
| **8** | **DIVERGENCIA · SEGUE ABERTO** | “Sem data civil (sem mapa = ‘nao sei’)” confere com o 2130(b). Na cópia, o filtro da ata usa `localizar(e).date()` quando falta a chave no mapa. O laço mensal também usa `entrada_local.date()` nessa condição. Na c36, o filtro eliminou `06h–06h30` sem mapa antes de aparecer a pendência. A frase confirma o critério e o caminho de código ainda diverge. `x_confere_noite_r.md:35` · `x_avais.txt:1,4` · `app/ponto/motor_calculo_v2.py:727–735` · `app/ponto/motor_calculo_v2.py:2660–2667` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6` |
| **9** | **DIVERGENCIA · SEGUE ABERTO** | O corte RAMO2 diz “menor que 6 h” no feriado. O motor usa `0 <= _gap_h <= 6` e pode reatribuir o dia ao par anterior. Na sonda, o juiz deu **D+1** ao par `08h–12h` e o motor contou em **D**. Há dono escrito para o sítio `:2691` e para a fronteira de **6 h exatas**. O aval mantém “dia do par” na PAR e o 2130(a)/(b), mas deixa em aberto como a verificação do comboio trata a herança que continua nesse sítio. Feriado na sonda [nao verificado]. `x_confere_noite_r.md:37` · `x_avais.txt:1,3` · `x_cortes_obra.txt:658` · `app/ponto/motor_calculo_v2.py:2660–2691` · `app/docs/PROMPTS.md:3497` · `app/docs/PROMPTS.md:3609` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6` |
| **10** | **CONFERE · RESOLVIDO** | O aval explicita “L-031 complemento vence o ‘so pela flag’ do 2130”. O complemento manda indenizar a pausa batida a menor “qualquer que seja” a flag. A flag se refere à pausa sem batida e sua leitura segue adiada. O verbete SDF prevê zero quando o cadastro reconhece a escala. `x_confere_noite_r.md:41` · `x_avais.txt:2,4` · `x_leis_vivo.md:79–81` |

### Divergências desta conferência

**11. DIVERGENCIA — endereço da suspensão da flag.** O aval cita “LEIS.md:195, L-031 PELA-METADE” para “leitura da flag SEGUE ADIADA ate virar cadastro com trilha”. A linha 195 do anexo registra a dívida do leitor. A frase literal “leitura da flag adiada ate virar cadastro com trilha” está na L-031 da linha **79**, também na árvore de trabalho. A regra substantiva **CONFERE**. O motor declara que a flag fica fora do cálculo e `periodos_do_dia` ainda a entrega como `indenizavel`. `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:195` · `app/docs/LEIS.md:79` · `app/ponto/motor_calculo_v2.py:925–935` · `app/ponto/juiz_batida.py:430`

**12. DIVERGENCIA — o leitor de intervalo citado pela conferência anterior não entrega o contrato por pausa.** O aval combina “pelo leitor existente (overrides inclusive)” com “Cada pausa cadastrada e julgada sozinha”. Na cópia, `intervalo_cadastrado` soma duas ou mais pausas num total. Com uma única pausa na lista do dia, o fluxo segue para os horários e a duração do template. O leitor do vínculo, `EscalaColaborador.pausas_do_dia`, devolve as pausas do DNA separadamente e pode devolver vazio com célula existente. A referência deixa em aberto qual saída alimenta o julgamento individual. Essa diferença alcança a célula soberana, como mostra o desconto de **135 min** da c36. `x_avais.txt:2` · `x_confere_noite_r.md:9` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:156–180` · `app/escala/models.py:1177–1219` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15`

**13. DIVERGENCIA — C9 e o escritor citado.** “C9 lido do juiz do turno” **CONFERE** com o V6 e o QUATRO, que diz “o motor le o juiz”. Já “sem campo novo […] escritor unico `MotorBase.calcular_mes`” tem lastro no laudo da c36 para **`PeriodoCalculo.c9`**, mas a classe na cópia não declara esse campo. Nela, o juiz carimba a separação em `turnos.py`, `teto_na_lista` lê esse fato e `lavrar` escreve o `MetricaSnapshot`. O aval não identifica qual estado o motor deve escrever, diante da diferença entre as duas representações. `x_avais.txt:4` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:208–266` · `app/ponto/turnos.py:185–196` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:110–116` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

**14. DIVERGENCIA — o corte 529 diz outro critério para o DIFF.** O aval diz “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. O corte 529 existe e diz “diferenca > 0 = PAREI com numero”. A precedência do aval recente permite ler seu critério como posterior, mas a remissão ao corte como fonte desse critério continua incorreta. `x_avais.txt:1,4` · `app/docs/CORTES.md:529` · `app/docs/PROMPTS.md:3635`

**15. DIVERGENCIA — endereço da `GUARDA_COMPETENCIA`.** O aval diz “so 09 e guardada, LEIS.md:158”. A remissão no anexo cai na **L-112**. A regra está em **L-113 x DINHEIRO 2**, na linha **156** da árvore, e o código contém apenas `(9, 2026)` na guarda. A afirmação sobre o conteúdo da guarda **CONFERE**. `x_avais.txt:5` · `x_leis_vivo.md:158–159` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39–53`

### Demais itens do aval

- **CONFERE — hierarquia, escopo e invariantes (a)/(b) do 2130.** O aval substitui expressamente os três textos nomeados e retém os quatro invariantes. O BACKLOG anexado registra motor livre dentro do escopo. Juiz único, DNA soberano e escritor único estão escritos na L-002, L-020 e L-007. A PAR conserva no V6 a jornada única para antecipação/prorrogação, o separador por classe, o limite de **26 h**, C9 no lugar do corte por previsto + 4 h e nenhuma porta nova. A contraprova da c36 preservou **11 h de falta e um DSR perdido** no dia obrigatório sem par julgado. Os textos integrais dos avais substituídos e do 2130 estão [nao verificado]. `x_avais.txt:1–3` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:31–39` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:120` · `CLAUDE.md:119` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3`
- **CONFERE — invariante (c), intervalo e pergunta.** A L-032 manda descontar o cadastrado. O TRES-ESCONDIDAS item 3 inclui duração declarada sem janela fixa. A L-033 e o corte do miolo preservam a pergunta devida ao colaborador, com o corte prevendo pausa livre sem pergunta. No par `S01:00/E01:02`, a cópia documenta a própria figura e aplica o piso de **15 min** ao gozo. Com **60 min devidos** e zero de gozo reconhecido, o saldo de **60 min** segue a regra. O verbete SDF exige reconhecimento por cadastro, previsto para a fatia seguinte ao pouso, e a lista de homologação é leitura. Cadastro SDF vigente, CCT por empresa e lista da competência 11 [nao verificado]. `x_avais.txt:2,4` · `x_leis_vivo.md:80–83` · `app/docs/CORTES.md:424` · `app/docs/CORTES.md:529` · `app/docs/PROMPTS.md:3651` · `app/ponto/turnos.py:503–529`
- **CONFERE — TOLERANCIA 01/03/04/05 como condições do aval.** A flag se refere ao caso sem batida e sua leitura fica adiada. Um só alinhamento, pelo juiz do turno, é compatível com a autoridade única. Para o dia do par, ausência de mapa ou resposta pede “nao sei”. O alcance disso no código segue nos achados **7–9**. O corte de TOLERANCIA preserva `TOLERANCIA_INTRA_MIN` fora dessa obra. `x_avais.txt:2,4` · `x_leis_vivo.md:60` · `x_leis_vivo.md:79–80` · `x_leis_vivo.md:119` · `app/docs/PROMPTS.md:3635`
- **CONFERE — invariante (d), dinheiro e FOLHA.** O V6 veda exportada à PAR. Fora da guarda, o ESPELHO-ONLINE posterior prevê recalcular pelo caminho genérico, com lista ao DP no ato, sem DIFF como trava do apply e sem TXT de reposição. Isso confere pela precedência sobre o texto de novembro que previa DIFF antecipado e TXT substituto. `--motivo-exportada` existe, chega a `recalcular_fechamento_mes` e o serviço publica Pauta DP quando detecta mudança em exportada. A proteção da guardada segue no serviço. O dossiê específico da FOLHA e o resultado da c27 estão [nao verificado]. `x_avais.txt:5` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:613–624` · `app/ponto/services/fechamento.py:747–749` · `app/ponto/services/fechamento.py:1521–1526`
- **CONFERE — ORACULO, pronto e parada.** A L-105 prevê pouso próprio do instrumento, depois do produto, como manda o aval. Na PAR, a sequência de verificação, DIFF comp 11 por empresa e Opus convive com os **29 casos**, o papel de cada batida e os negativos do V6. A L-114 dá à bateria o papel de certificar e ao DIFF o de medir impacto. Devolver divergência ao chat e parar só a obra é compatível com a regra de parada da fila. A colheita de `verif_c24`, os 29 casos completos e o cumprimento dos portões estão [nao verificado]. `x_avais.txt:6–7` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:131` · `app/docs/LEIS.md:154` · `CLAUDE.md:168–175`

## 12/12 06:13 · sessao 4a7ef697981f · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: conferir o alcance das 26 h e a ordem do pouso | onde: x_avais.txt:1 [nao verificado]

# ORACULO-E6-43-DEFEITOS — CONFERÊNCIA DE AVAL

**Aval examinado:** ORACULO-RETOMA-1012-2345. Um aval recebido, sem referência literal a L-NNN ou endereço de código. `x_avais.txt:1`

**Base:** cópia identificada como `effbd15e44a89011d33a5620407b7ad195525e00`. Correspondência independente do hash com a árvore [nao verificado].

## 1. DIVERGENCIAS

### D1 — Item 4 do laudo c8. Alcance do envelope de 26 h

- **Aval:** «envelope de 26 h sem lei». `x_avais.txt:1`
- **RELATO:** «(4) envelope 26 h ampliado sem lei». `app/docs/RELATO.md:49`
- **Cortes escritos:** «R1-H-PORTAO-DE-26H = !» e «a L-084 vence na forma dela (as duas pontas > 3 h)». `app/docs/PROMPTS.md:1484,1486`
- **Contrato PAR:** «teto previsto+4h [...] deixa de cortar -> C9 teto_na_lista; 26h segue cortando». `app/docs/PROMPTS.md:2852`
- **Código:** `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600`. O teto ordinário usa jornada prevista mais 4 h, com retorno ao envelope sem bordas válidas ou nas duas pontas da L-084. `app/ponto/turnos.py:73–89,390,1432–1453`
- **Testes:** sem jornada declarada, o par de 25 h fecha. Com jornada declarada de 9 h, o par de 21h27 permanece aberto no caso documentado. `app/ponto/tests/test_h_portao_teto_do_dia.py:32–47`

**DIVERGENCIA de alcance.** O aval omite «ampliado», presente no registro da reprovação. Existem cortes escritos para as 26 h. Fica ambíguo se a conferência questiona a existência do envelope ou sua ampliação na candidata. Alcance efetivo da ampliação na c22m [nao verificado]. `x_avais.txt:1` · `app/docs/RELATO.md:49` · `app/docs/PROMPTS.md:1484,1486,2852`

### D2 — Pouso no comboio ou depois dele [nao verificado]

- **Aval:** «Proibido: pousar antes do comboio PAR+INTERVALO+TOLERANCIA». `x_avais.txt:1`
- **BACKLOG vivo:** «pouso so no comboio PAR+INTERVALO+TOLERANCIA». `x_backlog_linha.txt:1` [nao verificado]
- **Brief:** «Mão única e pouso após PAR+INTERVALO+TOLERÂNCIA». `x_brief_c23.md:25` [nao verificado]
- **Classificação da obra:** INSTRUMENTO. `app/docs/GRADE-MESTRA.md:303` · `x_logs_ORACULO-E6-43-DEFEITOS_dossie_c1_r.md:5`
- **L-105 viva:** «INSTRUMENTO [...] nao entra no mesmo pacote de pouso que PRODUTO -- produto pousa primeiro, instrumento em pouso proprio». `x_leis_vivo.md:133` [nao verificado]
- **PISTA:** «Instrumento segue em pouso proprio (L-105)». `app/docs/PISTA.md:38`

**DIVERGENCIA de sequência.** A proibição de antecipação admite as duas leituras documentadas. O BACKLOG determina inclusão no comboio e o brief determina pouso posterior. A distinção altera o pacote de integração. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_brief_c23.md:25` · `x_leis_vivo.md:133` [nao verificado]

## 2. Demais itens do aval

| Item | Veredito | Conferência |
|---|---|---|
| Inteira c22m verde às 22:00 | CONFERE | BACKLOG registra `97008b0c2` e inteira verde às 22:00. RC original [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` |
| PROXIMO parado na c16 | CONFERE | RELATO registra a retomada da c16 em PROXIMO. Permanência desse conteúdo até 23:45 [nao verificado]. `x_avais.txt:1` · `app/docs/RELATO.md:1572` |
| Atualizar PROXIMO e PAREI | CONFERE | PARADA item 1 prevê atualização do estado no topo. L-116 preserva a linha PAREI e proíbe reescrever seção de marco já escrita. `x_avais.txt:1` · `CLAUDE.md:168–169` · `x_leis_vivo.md:154` |
| Verificador Codex sobre c22m | CONFERE | Lançamento registrado às 23:33. A revisão é obrigatória em mão única. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `CLAUDE.md:154–160` |
| DIFF sombra comp. 11 | CONFERE | L-008 autoriza «rodar DIFF». L-114 define o DIFF como impacto, «nunca e prova». O instrumento chama o escritor real em somente leitura. `x_avais.txt:1` · `x_leis_vivo.md:66,156` · `app/ponto/services/diff_frota.py:21,85–88` |
| Opus final novo | CONFERE | L-126 determina «TODA obra construida pelo Codex passa pelo opus final do Claude». A c8 recebeu REPROVA DESENHO sobre `6f20cebb6`. `x_avais.txt:1` · `x_leis_vivo.md:149` · `app/docs/RELATO.md:1036` |
| Item 1 — guarda `len(mi)>2` | CONFERE | Existem as duas guardas. O segundo intervalo acrescenta dois elementos à tupla. O RELATO registra o caso 780 → 0 min. Reprodução na c22m [nao verificado]. `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:515–522,977–984` · `app/ponto/turnos.py:1518–1523` · `app/docs/RELATO.md:49` |
| Item 6 — teste ajustado | CONFERE | RELATO registra «testes ajustados desfeitos». L-110 determina «A REFERENCIA DE UM NUMERO E A REGRA, NAO O CODIGO QUE EXISTE». Identidade do teste, intenção e alteração na c22m [nao verificado]. `x_avais.txt:1` · `app/docs/RELATO.md:1036` · `x_leis_vivo.md:138` |
| Item 5 — respondido por TUDO-ANDA | CONFERE | O brief também registra o item como respondido. O texto integral de TUDO-ANDA-1012-1745 e o conteúdo literal da resposta [nao verificado]. `x_avais.txt:1` · `x_brief_c23.md:25` |
| Mão única | CONFERE | A classificação alcança alterações em `ponto/`. `x_avais.txt:1` · `CLAUDE.md:154–160` · `bin/mao_unica.py:23,220–234` |
| Pronto da retomada | CONFERE | O aval define PROXIMO vivo e verificador lançado. O lançamento consta no BACKLOG. Atualização efetiva do PROXIMO [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` |
| Segue a fila, PAREI só em lei ou `!` | CONFERE | PARADA itens 1–3 estaciona a obra dependente e mantém a esteira. B3 conserva condições próprias para liberar o merge. `x_avais.txt:1` · `CLAUDE.md:168–179` · `bin/disjuntor.py:2668–2672` |

## 3. Conferência transversal

| Regra | Veredito | Evidência |
|---|---|---|
| Escopo literal | CONFERE | L-004 «ESCOPO DO AVAL E LITERAL». O aval manda conferir o motor, sem conceder alteração nele. `x_leis_vivo.md:62` · `x_avais.txt:1` · `CLAUDE.md:170–173` |
| Célula soberana | CONFERE | L-020 «dia + marcos sao DADO com DNA congelado». O aval não determina regeneração ou alteração do DNA. `x_leis_vivo.md:71` · `x_avais.txt:1` |
| Juiz único | CONFERE | L-002 «TESTEMUNHA LE, NAO RECALCULA». A autoridade de pertencimento é `turnos_do_colab`. O aval não cria autoridade de produto. Implementação independente da candidata [nao verificado]. `x_leis_vivo.md:60` · `app/core/juizes.py:215–216` · `x_avais.txt:1` |
| Escritor único | CONFERE | L-007 «campo de estado tem 1 escritor canonico + tripwire». O aval não introduz escrita de estado de negócio. `x_leis_vivo.md:65` · `x_avais.txt:1` |
| Competência | CONFERE | L-090 determina janela pela empresa. O E6 da cópia chama `janela_fechamento`. `x_leis_vivo.md:125` · `app/ponto/management/commands/e6_oraculo.py:303–305` · `app/ponto/janelas.py:66–69` |
| GUARDA_COMPETENCIA e DINHEIRO | CONFERE | A guarda contém `(9, 2026)`. O aval pede medição da 11, sem apply. Estado de exportação real da 11 [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53` |
| Contrato de instrumento | CONFERE | O contrato registra 2.400 s, tabela, CSV, `rc_sombra`, diferença zero e quatro REDs. O aval não revoga esses requisitos. Cumprimento na candidata [nao verificado]. `app/docs/RELATO.md:707` · `x_avais.txt:1` |
| Série histórica R1 | CONFERE | A pergunta histórica do dossiê recebeu decisão anterior de comparação na mesma versão. O brief a preserva. `x_logs_ORACULO-E6-43-DEFEITOS_dossie_c1_r.md:67` · `app/docs/PROMPTS.md:3609` · `x_brief_c23.md:24` |

## 4. Limites da conferência

- O congelamento anterior consta no QUATRO-1012-1247 e no RELATO. O aval posterior declara resposta ao item 5. A baixa efetiva da pergunta de desenho e a liberação do B3 permanecem [nao verificado]. `app/docs/PROMPTS.md:3658` · `app/docs/RELATO.md:1,24,1255` · `x_avais.txt:1` · `bin/disjuntor.py:1952–1964`
- O brief situa os `except` do E6 nas linhas 308 e 323. Na cópia estão em 311 e 317. A correspondência entre a cópia e a árvore usada pelo brief permanece [nao verificado]. `x_brief_c23.md:15` · `app/ponto/management/commands/e6_oraculo.py:308–319`
- O anexo `x_cortes_obra.txt` veio vazio. Outro aval vigente integral da mesma obra [nao verificado]. `x_avais.txt:1`
- O último estado fornecido é c24 verde, `a7bff1cf9`, com `verif_c24` rodando, depois de dois bloqueios na c22m e três na c23. Resultado da verificação c24, DIFF e opus final [nao verificado]. `x_backlog_linha.txt:1`

**Total: 1 aval conferido, 2 DIVERGENCIAS.** D1 — alcance das 26 h. D2 — posição do pouso no comboio. `x_avais.txt:1` · `app/docs/RELATO.md:49` · `x_backlog_linha.txt:1` · `x_brief_c23.md:25`

_12551 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
