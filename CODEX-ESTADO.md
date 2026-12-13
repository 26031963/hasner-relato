# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 03:52** · publicado em **13/12/2026 03:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 03:52 · sessao c22080d5c138 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: vermelho | proximo: Code certificar os REDs e opus verificar | onde: bin/tests/test_esmeril_celula_censo.sh:98

Célula e Turno agora copiam por conteúdo o Python de produção, o Python fora de produção e os textos nas extensões importadas de cada instrumento. Os três selos comparam o relatório inteiro antes do plantio e mostram até 20 linhas do diff se houver divergência. Em Chamado, a única mudança foi essa comparação, pois o instrumento já lê apenas Python de produção. `bin/tests/test_esmeril_celula_censo.sh:66` · `bin/tests/test_esmeril_turno_censo.sh:98` · `bin/tests/test_esmeril_chamado_censo.sh:90` · `bin/esmeril_chamado_censo.py:169` · `bin/esmeril_chamado_censo.py:201`

### Saída dos mutantes

Rodei os pares em uma árvore mínima temporária. As saídas abaixo são os trechos que identificam cada resultado. [nao verificado]

| Mutante | L6b, `rc=0` | Candidata, `rc=1` | Onde |
|---|---|---|---|
| Célula conta menção em `bin/tests/*.sh` como chamador do sítio plantado | `MORDE (1 -> 2)` | `esperava exatamente 2, veio '1'` | `bin/tests/test_esmeril_celula_censo.sh:115` |
| Turno conta a mesma espécie de menção | `MORDE (1 -> 3)` | `esperava exatamente 3, veio '2'`. O literal ainda deu `MORDE (0 -> 1)` | `bin/tests/test_esmeril_turno_censo.sh:147` |
| Célula omite `.sh` da cópia | `MORDE (1 -> 2)` | `saida do censo da copia difere da raiz`. O diff perde `bin/tests/referencia_l6c.sh` | `bin/tests/test_esmeril_celula_censo.sh:98` |
| Turno omite `.sh` da cópia | `MORDE (1 -> 3)` | Mesma divergência antes do plantio e mesma referência ausente | `bin/tests/test_esmeril_turno_censo.sh:123` |
| Célula omite testes Python da cópia | `MORDE (1 -> 2)` | Diff antes do plantio, `fora de producao` cai de `2` para `0 []` | `bin/tests/test_esmeril_celula_censo.sh:98` |
| Turno omite testes Python da cópia | `MORDE (1 -> 3)` | Diff antes do plantio, `fora de producao` cai de `2` para `0 []` | `bin/tests/test_esmeril_turno_censo.sh:123` |
| Chamado ganha uma linha em branco no início da cópia de `chamados/models.py` | `MORDE (1 -> 2)` e `MORDE (0 -> 2)` | Diff antes do plantio, a escrita muda da linha `3` para `4` com os contadores iguais | `bin/tests/test_esmeril_chamado_censo.sh:90` |

### Base registrada e tempos

Na réplica temporária, o relatório inicial de cada censo foi idêntico ao da raiz de trabalho. Os três selos chegaram à mordida e retornaram `1` pela dívida registrada.

| Selo | Dívida registrada | Mordida | Tempo |
|---|---|---|---:|
| Célula | Sem chamador `6 → 7` | `7 → 8` | 45,30 s · `bin/tests/test_esmeril_celula_censo.sh:38` · `bin/tests/test_esmeril_celula_censo.sh:122` |
| Turno | Sem chamador `3 → 5` | Sítios `5 → 7`, teto `12 → 13` | 51,28 s · `bin/tests/test_esmeril_turno_censo.sh:51` · `bin/tests/test_esmeril_turno_censo.sh:155` · `bin/tests/test_esmeril_turno_censo.sh:163` |
| Chamado | Sem dono `0 → 2`, escritores fora da porta `0 → 2` | Sítios `2 → 3`, escritas `2 → 4` | 20,64 s · `bin/tests/test_esmeril_chamado_censo.sh:40` · `bin/tests/test_esmeril_chamado_censo.sh:51` · `bin/tests/test_esmeril_chamado_censo.sh:120` · `bin/tests/test_esmeril_chamado_censo.sh:131` |

## 13/12 03:50 · sessao 582fe6e6e2c5 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: redesenhar a prova com uma matriz de distancias fixas no Git real | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:189

**DECIDIDO PELA LEI LEI-AKITA 5, 6 e 8 e PARADA 3(c): redesenhar a prova | contestavel.** Os dois laudos mantêm um bloqueio no mesmo selo. A l7d repôs o par de `14:35`, mas o futuro de `+115 min` deixa passar o mutante do laudo que ignora adiantamentos no mesmo dia a partir de `116 min`. O próximo RED deve confrontar esse mutante no `julga` real. O contrato de nascimento exige passado verde e futuro vermelho em Git real. `CLAUDE.md:22` · `CLAUDE.md:24` · `CLAUDE.md:29` · `CLAUDE.md:212` · `x_laudo_l7c.md:1` · `x_laudo_l7d.md:3` · `app/docs/RELATO-ARQUIVO.md:50735`

### 1. Faixas exatas

Seja `u` o algarismo das unidades do minuto da geração, de `0` a `9`. Os comandos deslocam o relógio em `±120 min` e trocam esse algarismo por `x`. O juiz lê `x` como zero, recuando mais `u` minutos. Com geração, autoria e referência no mesmo instante em `:00`, a distância assinada `título − referência` é `−120−u` no passado e `+120−u` no futuro. `x_selo_main.txt:42` · `x_selo_main.txt:44` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:64`

| Sentido | No mesmo dia | Na virada de dia, dentro do mesmo ano |
|---|---:|---:|
| Passado, verde | `−129` a `−120 min` | `−129` a `−120 min`, inclusive na troca de mês. `x_selo_main.txt:44` · `x_selo_main.txt:64` · `x_selo_main.txt:68` | [nao verificado]
| Futuro, vermelho | `+111` a `+120 min` | `+111` a `+120 min`, inclusive na troca de mês. `x_selo_main.txt:44` · `x_selo_main.txt:63` · `x_selo_main.txt:72` |

**Segundos e atraso entre leituras.** Com referência `s` segundos dentro do minuto da geração, subtrai-se `s/60` das duas distâncias assinadas. Para `s=00…59`, o passado vai de `−129 min 59 s` a `−120 min`, e o futuro de `+110 min 01 s` a `+120 min`, em passos de um segundo. Na execução original, cada `date` precede seu commit e `julga` lê o host separadamente. Para a distância efetiva, subtrai-se todo o tempo entre o início do minuto da geração e `min(autoria, host)`. O código deixa esse intervalo sem limite explícito. Os intervalos das rodadas reais ficam [nao verificado]. `x_selo_main.txt:31` · `x_selo_main.txt:35` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:71` [nao verificado]

**Virada de ano.** O `date` gera o `DD/MM` certo, mas o juiz encaixa esse dia no ano da autoria. Com geração e referência sincronizadas em `:00`, se `A` é a duração em minutos do ano da autoria, o futuro de `31/12 → 01/01` vira `+111−A` a `+120−A`, e o passado de `01/01 → 31/12` vira `A−129` a `A−120`. Os sinais se invertem e o próprio fixture pode sair vermelho. `x_selo_main.txt:44` · `x_selo_main.txt:50` · `x_selo_main.txt:63` · `x_selo_main.txt:68` · `x_selo_main.txt:72`

### 2. Matriz mínima

São **40 julgamentos** para as quatro classes pedidas, com dez distâncias inteiras por classe. Um mutante pode falhar só em `+117 min` no mesmo dia, por exemplo. O mesmo raciocínio vale para qualquer distância omitida e para o passado, onde o mutante faria um título legítimo sair vermelho. Para cobrir também o mutante que distingue a virada dentro do mês da troca de mês, a tabela final separa essas duas viradas e soma **60 julgamentos** em `:00`. `x_selo_main.txt:44` · `x_selo_main.txt:50` · `x_selo_main.txt:63` · `x_selo_main.txt:72` · `x_laudo_l7d.md:3`

Cada linha abaixo representa dez casos fixos, um por `u=0…9`. As datas são de 2026, com offset literal `−03:00`, `m=30+u` e `ss=00` na matriz de minutos. Para estender a mesma garantia a mutantes que distingam qualquer faixa de segundos, usar `ss=00…59` e subtrair `ss/60` da última coluna. Isso dá **3.600 julgamentos** nas seis classes, pois uma faixa pode conter um único segundo. A garantia é sobre distância em cada classe da tabela. `x_selo_main.txt:35` · `x_selo_main.txt:44` · `x_selo_main.txt:63` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:153` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:175`

| Autoria | Host | Título | Veredito | Distância em min, com `ss=00` |
|---|---|---|---|---:|
| `24/10 14:m:ss` | `24/10 14:m:ss` | `## 24/10 12:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `x_selo_main.txt:64` · `x_selo_main.txt:68` | [nao verificado]
| `24/10 14:m:ss` | `24/10 14:m:ss` | `## 24/10 16:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `x_selo_main.txt:63` · `x_selo_main.txt:72` |
| `24/10 00:m:ss` | `24/10 00:m:ss` | `## 23/10 22:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `x_selo_main.txt:47` · `x_selo_main.txt:64` | [nao verificado]
| `24/10 22:m:ss` | `24/10 22:m:ss` | `## 25/10 00:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `x_selo_main.txt:63` · `x_selo_main.txt:72` |
| `01/11 01:m:ss` | `01/11 01:m:ss` | `## 31/10 23:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:192` |
| `31/10 23:m:ss` | `31/10 23:m:ss` | `## 01/11 01:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:190` |

Cada caso deve gravar seu título num commit-raiz, para que a repetição do mesmo texto com outra autoria não herde a autoria pelo `blame`. Conferir um julgável por caso e, no vermelho, a acusação do título exato. Preservar as provas das três formas, dos rascunhos, do teto do host e do percurso inteiro do RELATO. `bin/tests/test_hora_da_secao_nao_e_futura.sh:172` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:195` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:238` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:265`

### 3. Outras dimensões do relógio

| Dimensão | Decisão |
|---|---|
| **Hora do dia, dia e mês** | **Entram.** A main podia gerar `00:xx`, virar o dia em ambos os sentidos e trocar de mês. A l7d já tem a troca de mês em 31/10–01/11. A tabela acrescenta meia-noite dentro do mês e um passado verde cujo título é anterior ao marco inicial, mas cuja autoria já está dentro do recorte. Isso pega, por exemplo, um juiz que descarte horas `00:xx` ou aplique o marco à data do título. Mutações restritas a outras horas ou datas ficam fora da garantia da tabela. `x_selo_main.txt:30` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:64` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` · `CLAUDE.md:22` |
| **Segundos** | **Entram.** A l7d fixa `:00`. Um mutante que ignore futuros estritamente abaixo de `111 min` passa pela matriz inteira de minutos na faixa longa, mas a main podia expô-lo com `u=9` e `ss>00`. O correspondente no passado é acusar títulos a mais de `129 min`. São falhas do mesmo par que a fatia precisa preservar. `x_selo_main.txt:35` · `x_selo_main.txt:44` · `x_selo_main.txt:50` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:132` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:153` · `CLAUDE.md:24` |
| **Ano e calendário** | **Fila para inferência de ano ou de dia implícito.** A virada de ano expõe um defeito preexistente do fixture. A forma explícita ainda usa o ano da autoria, e `HH:MM` usa o dia da autoria. Inferir que o autor quis o ano ou o dia seguinte mudaria esse contrato. O caso com data explícita dentro do mesmo ano entra na matriz. Adiantamento efetivo dos dois títulos reais [nao verificado]. `x_selo_main.txt:44` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:78` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:96` · `x_laudo_l7d.md:15` · `CLAUDE.md:31` |
| **Separação entre geração, autoria e host** | **Entra pela injeção de relógio e pelas provas do teto do host que a l7d já tem.** A main tinha duas gerações separadas, dois commits e leituras independentes do host. A prova longa fixa autoria e host juntos. Os casos próprios em que os dois divergem exercitam `min(autoria, host)` e a data da autoria. Atrasos de execução observados e mudança efetiva de offset [nao verificado]. `x_selo_main.txt:31` · `x_selo_main.txt:63` · `x_selo_main.txt:72` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:91` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:265` · `app/docs/PLANO-PADROES.md:101` |

A tabela deriva da leitura do gerador e da comparação dos instantes. O RED do mutante e o GREEN da matriz proposta em Git real ficam [nao verificado]. `x_laudo_l7d.md:3` · `CLAUDE.md:29`

## 13/12 03:49 · sessao d63627504791 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: passo 1 | onde: x_contrato_v3.md:31,36,88,95

**passo 1 livre.** A L-132 resolve C04 e C05. C38 preserva as duas réguas de vão da cópia, e C23b usa o corte específico do feriado sem troca. Os três bloqueios restantes estão na herança C9 em dia comum, na recusa da dobra C9 e na consistência da partição com seus casos. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/docs/PROMPTS.md:3481` · `app/ponto/motor_calculo_v2.py:2756` · `x_contrato_v3.md:131`

## 1. Os quatro bloqueios da v2

| Bloqueio | Reconferência |
|---|---|
| **2. D6(b), herança C9** | **Fechou para feriado e troca. Continua aberto para o isolamento bilateral do C9 em dia comum.** O RAMO2 manda herdar com vão `<6 h` em feriado, sem exceção expressa para C9. A L-132 posterior e específica separa a jornada quando a troca é confirmada. Para o dia comum, a L-085 dá o dia de início da jornada e o QUATRO dá o pareamento ao juiz. A exclusão da herança **nos dois sentidos** aparece no despacho contestável e na cópia. O literal de 23:01 (F) continua [nao verificado]. `app/docs/CORTES.md:658` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:3658` · `x_decidido_c14.txt:3796` · `app/ponto/motor_calculo_v2.py:2788` |
| **3. D6(c), dobra C9** | **O `sim` tem uma leitura coerente. A regra geral para o `não` continua aberta.** O texto específico posterior retém a HE automática e mantém o banco durante a conferência. A leitura da v3 é que o `sim` libera a ponta e a base paga pelo ciclo. O teste autoriza **300** e lavra **540** de HE100. A frase universal «com `não`, BH inteiro» deixa de fora a recusa vigente em folga-feriado, que o corte manda segurar e cujo teste cobra **T0/HE0**. Revogação expressa dessa recusa pelo aval do C9 [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3251,3618,3634,3667` · `app/ponto/tests/test_feriado_um_juiz_porta.py:738,782` · `x_contrato_v3.md:36` |
| **6. Partição e publicação** | **Fechou para C17 e C35. Restam duas contradições.** Em C13, `G=1.379` após o `não` conflita com `pendente=0` em D1b e com a definição de G na seção 2. Em C21, o `sim` eleva T de 301 para 371, incluindo 60 antes do marco. D1 classifica o trecho anterior ao marco como recorte no dia comum. Com esse papel, P1 só permite **311 T** após liberar os 10 posteriores. `x_contrato_v3.md:7,17,51,57,88,95` |
| **7. Subcasos e controles RED** | **Fechou no contrato.** C26 exige limites por família e gabarito independente. C30 especifica as três etapas. C36 tem uma pergunta rastreável na cópia. C38 distingue o ramo geral do especial isolado pela cobertura. **D6(e) confere:** o 0115 nomeia classificação e montagem, o registro identifica `montar_linhas_export`, e o 0740 repete a expressão sem ampliar expressamente seu alcance. A testemunha `medir` pode passar a ler os limites publicados. Execução dos REDs [nao verificado]. `x_avais_2207_0015_0115.txt:8` · `app/docs/RELATO.md:1665,1667` · `app/docs/PROMPTS.md:3727` · `CLAUDE.md:14` · `app/folha/export.py:795,869` · `x_contrato_v3.md:102,111,121,123` |

## 2. Contas dos casos

| Caso | Resultado |
|---|---|
| **C07** | `540 − 60 = 480 T`. O fragmento `08–10` contém **120** já dentro do par e recebe **0** de crédito adicional por P7. Contador **+0** na confirmação do mesmo par e **+1** na substituição. A cópia incrementa antes de comparar as pontas, ponto do RED. `x_contrato_v3.md:63,77` · `app/ponto/motor_calculo_v2.py:759` |
| **C12** | `15–16 = 60 T` nas duas lavras. `19–07 = 720` brutos. A marca interna das 06:50 entra na contagem que veta `X` mesmo quando a vizinha já reivindicou aquela luz. O teste localizado verifica `23S → Si` com a vizinha de uma borda. O T líquido e a igualdade do par nas duas variantes completas, aceita e recusada por colisão, ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215` · `app/ponto/turnos.py:1852,1918,1951` · `x_contrato_v3.md:85` |
| **C17** | Bloqueado: `540 = 540 R bruto`, **T0**, desconto aplicado **0**, `540 − 60 = 480` liberáveis e **G480**. Partido: `540 = 240 B + 10 de vão sem gozo + 290 fora do marco`, **T530/G290**, com o vão já excluído da ponta. O teste equivalente da cópia cobra **530** trabalhados e **290** autorizáveis. `x_contrato_v3.md:12,15,91` · `app/ponto/tests/test_par_pelo_turno_p1.py:521` |
| **C23** | `690 = 360 B + 30 de cauda antes + 240 de cauda depois + 60 de pausa`. **T630**, medida da ponta **270**. Retido sem decisão: **HE0/BH630/G270**. Com `sim`: **HE100 630/BH0/G0**, dos quais **270** vêm da ponta e **360** da base paga pelo ciclo. Com `não`, **G0** pela baixa da ponta. Manter **T630/BH630** exige que o caso siga retido e fique fora do bloqueio da recusa em folga-feriado. Esse enquadramento da fixture está [nao verificado]. `x_contrato_v3.md:17,36,59,98` · `app/docs/PROMPTS.md:3251,3618,3634` · `app/ponto/tests/test_feriado_um_juiz_porta.py:753,806` |
| **C23b** | `5 h = 300 min < 360`. Sem troca confirmada, o segundo par herda **D**, mesmo com C9 no primeiro. Cada par conserva seus minutos. A fixture do contrato dá o vão e o dia esperado. Duração dos dois pares [nao verificado]. `x_contrato_v3.md:31,99` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2783` |
| **C26** | Comum **20** acima do próprio teto continua **20** acima, apesar da folga de `100 − 80 = 20` no C9. `101 − 100 = 1` acima no C9. Comercial: `(250 + 360) − 480 = 130 HE`, com **660** de previsto. Controles: **240** HE semanal, **480** para 480 trabalhados na folga-feriado e `105 × 8/7 = 120` legais no Partido. A cópia ainda soma a margem C9 ao teto comum. Inflar pago e limite juntos exige o gabarito independente do C26. `x_contrato_v3.md:53,102` · `app/folha/porta_export.py:348,374,605` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:61` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168` · `app/docs/LEIS.md:85` |
| **C30** | (a) `08–09 = 60` preservados na geometria, **0 atribuídos a dia**, rótulo `não sei` e nenhum novo veredito de falta ou DSR. (b) Falha no previsto e (c) falha na decisão de HE têm a mesma exigência de P8: colaborador presente no lote, no fechamento e na foto candidata ao TXT, com o dia rotulado. A emissão física segue a classificação e a existência de evento exportável. Na cópia há descarte do par sem dia e captura de exceção por colaborador. `x_contrato_v3.md:64,111` · `app/ponto/motor_calculo_v2.py:2750,2993` · `app/ponto/services/fechamento.py:1544` · `app/folha/views.py:182,237` · `app/folha/export.py:821,831` |
| **C35** | Pendente: `600 = 480 B + 120 R bruto`, `120 − 60 = 60` liberáveis, **G60** e **60 riscados**. Com `sim`: `600 = 480 B + 60 cauda + 60 pausa`, **T540/G0**. A diferença de T é exatamente a medida publicada. `x_contrato_v3.md:15,51,59,119` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61` |
| **C36** | `06:59:10→19:01:18 = 722 min 08 s` e `18:48:36→06:51:30 = 722 min 54 s`, ambos com desconto **0**. Pela leitura estática do detector sobre as atas das fixtures, sai **um marco por dia**: volta `E 15:00` em 23/11 e ida `S 01:00` em 16/11, no D+1 da jornada de 15/11. Emissão efetiva da pergunta e paridade com a `main` [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:25,65` · `app/ponto/management/commands/detectar_intervalo_ausente.py:67,81` · `app/escala/utils.py:961` |
| **C38** | Nos vãos **359:59 / 360:00 / 360:01**, dia comum sem cobertura dá **herda / herda / separa**. Com **D feriado** e a cobertura barrando o ramo geral, dá **herda / separa / separa**. Em 360:00, a guarda `<6 h` falha e o `<=6 h` geral ainda pode herdar onde a cobertura não o impede. O selo geral atual usa `0/21600/21601` segundos. `x_contrato_v3.md:123,127` · `app/ponto/motor_calculo_v2.py:2759,2764,2783` · `app/ponto/tests/test_ramo2_heranca_vao.py:387` |

## 3. Censo do passo 1 na cópia

| Papel | Sítios atuais |
|---|---|
| **Origem do dia julgado** | `turnos._data_do_turno` e `_mk` escrevem `Turno.data_turno`. `parear_turnos` pode reatribuir o dia na geometria julgada. `MotorBase._turnos_do_juiz` alimenta `turnos_de_batidas`. O dia das marcas e a materialização também leem o juiz. `app/ponto/turnos.py:218,282,1482,1626,3243` · `app/ponto/motor_calculo_v2.py:1052` · `app/ponto/nucleo.py:40` |
| **Origem e transporte da troca** | `vinculo_do_dia` resolve cada dono. `apurar_por_fatia` carrega véspera e dia, exige vínculos distintos, consulta o juiz para os dois vínculos com as mesmas marcas e guarda as respostas por borda. `_leitura_do_corte_da_virada` injeta `_turnos_na_virada`. As duas entradas dessa composição são fechamento e autoridade do espelho. `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:155,267,350,374,384,412,980` · `app/ponto/services/espelho.py:1205` |
| **Confirmação e publicação do dia apurado** | `MotorBase.calcular_mes` é o leitor da injeção. Exige as mesmas duas pontas de cada par nos dois juízos e os dias D/D+1. A precedência atual dá D ao feriado antes de ler a confirmação. O dia escolhido seleciona o parecer de `antes/depois`, recorta a fatia, alimenta `_dia_turno_juiz_calc` e publica `ResultadoMes.dia_da_jornada`. O fechamento mescla os mapas das fatias. `app/ponto/motor_calculo_v2.py:2721,2773,2783,2793,2820,2849,2863,3134` · `app/ponto/services/fechamento.py:446` |
| **Leitores do motor** | Janela, pontualidade, intervalo e dobra leem o dia do par. O mensal usa o dia para folga, retenção C9, aberto, presença, falta e DSR. Partido e Comercial usam a publicação para agrupar HE, feriado, semana, banco e reflexos. `app/ponto/motor_calculo_v2.py:1118,1831,2355,2401,2839,2862,2927,2995,3055,3193,3400,3522,3608,3673,3754,3871,3896,3921` |
| **Leitores operacionais e testemunhas** | Espelho agrupa turnos e soma por dia. Calendário, PDF e API leem essa apuração. Gestão lê as pontas e recortes por dia. `DiaPago` agrupa e lavra por esse mapa. A porta lê o dia para jornada fora da competência e teto de HE. A composição de rubricas alimenta o TXT. `app/ponto/services/espelho.py:84,348,483,506` · `app/colaboradores/services/calendario.py:677` · `app/relatorios/pdf_espelho.py:174` · `app/api/views.py:1446` · `app/ponto/janela_he.py:197,213` · `app/ponto/services/he_pendente_lavrado.py:73` · `app/ponto/services/dia_pago.py:109,148,205,257,269,283` · `app/ponto/services/fechamento.py:1218,1456,1513` · `app/folha/porta_export.py:106,348,607` · `app/folha/export.py:836` |
| **Leitores do oráculo e do comparador** | Segmentos, marcos, pontualidade, partição de folga trabalhada, rubricas por dia, releitura e DIFF consomem o mapa. `app/ponto/calculador/alimentacao.py:88,219,265,386,560,570` · `app/ponto/calculador/regras.py:413` · `app/ponto/calculador/periodo.py:595` · `app/ponto/management/commands/diff_calculador.py:214` |

**Testes e valores** [nao verificado]

- **Inversão direta:** `test_par_pelo_turno_p1.py:435` comprova os dois juízos com a cauda em D+1 e, para o vão de **5 h**, ainda cobra **480/0**. Passa a **240/240**. O subcaso de **6 h** já cobra **240/240**. `app/ponto/tests/test_par_pelo_turno_p1.py:435`
- **Integração de feriado:** o teste de `6x1→12x36` com feriado em D cobra **8 h HE100** e os dois pares em D. Sob confirmação, o gabarito é **4 h HE100** em D e o outro par no vínculo novo em D+1. A confirmação efetiva nessa fixture de banco e o efeito nas variantes de ciclo e praça ficam [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1766,1921,1967,1974,1979,1984,1991` · `app/docs/LEIS.md:155`
- **Outros gabaritos com a cauda em D:** os testes de competência, Comercial/Partido, banco/reflexo e resumo ainda têm figuras de **540/0** ou **9 h/0**. Na variante com troca confirmada, a atribuição é **240/300** ou **4 h/5 h**. A confirmação de cada variação desses testes e os novos totais de banco e reflexo ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p1.py:369,384` · `app/ponto/tests/test_ramo2_heranca_vao.py:447,463,519,548,553,749,835`
- **Controles já escritos:** separação **240/240** quando os dois pares caem no mesmo dia civil, separação **240/300** com DNA parcial e sem nova falta ou perda de DSR, par único de **660** em D apesar da troca na volta da pausa, e saídas divergentes preservando a herança. O controle de 6 h já cobre a régua geral. Selo específico do cruzamento **C9 × feriado × vão de 5 h** [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:387,434,574,887` · `app/ponto/tests/test_par_pelo_turno_p1.py:396,419` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1377`

A conferência foi estática. Houve sobreposição curta de recortes em `app/ponto/tests/test_par_pelo_turno_he_c14.py:37`. Hash Git da cópia, comparação com a `main`, execução de testes, banco, logs e TXT emitido [nao verificado].

## 13/12 03:45 · sessao f478d036dc30 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus | onde: bin/tests/test_leitores_de_chave.sh:111

O caso (j) voltou a vetar todo `orfas.[]` nas linhas 177–181 de `materializacao.py`, em `producao` e `lacunas`. A checagem da lambda `_h_ok` continua ativa e lê o fonte com `utf-8-sig`, como o censo. O hash do instrumento coincide com o da base. `bin/tests/test_leitores_de_chave.sh:94` · `bin/tests/test_leitores_de_chave.sh:111` · `bin/tests/test_leitores_de_chave.sh:115` · `bin/leitores_de_chave.py:762`

**RED pareado no recorte do caso (j)**

| Prova | l5b | l5c | Contraprova na l5c |
|---|---:|---:|---|
| `orfas.[].hora` na linha 179 em `producao` | `rc=0` | `rc=1` | Retirar o filtro restaurado e sua asserção volta a aceitar o registro. `bin/tests/test_leitores_de_chave.sh:111` |
| Mesmo registro em `lacunas` | `rc=0` | `rc=1` | A mesma retirada volta a aceitar o registro. `bin/tests/test_leitores_de_chave.sh:118` |
| Fonte com BOM UTF-8 | `rc=1` | `rc=0` | Repor `utf-8` na sonda faz `ast.parse` rejeitar `U+FEFF`. O JSON do censo ficou idêntico byte a byte. `bin/tests/test_leitores_de_chave.sh:94` · `bin/leitores_de_chave.py:762` |

As contraprovas anteriores continuaram caindo no ponto esperado. Foram repetidos o retorno `1` seletivo na consulta por `orfas`, as quatro remoções de `PARAMS`, a contaminação da lambda, as 12 redireções numéricas e as alterações dos dois argvs do placar. O selo completo também passou pelos mutantes de parâmetro, função e `RETURNS`. `bin/tests/test_leitores_de_chave.sh:52` · `bin/tests/test_leitores_de_chave.sh:75` · `bin/tests/test_leitores_de_chave.sh:115` · `bin/tests/test_leitores_de_chave.sh:150` · `bin/tests/test_leitores_de_chave.sh:203` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:561` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:588`

| Raiz | Tempo do selo | CPU somada | Retorno |
|---|---:|---:|---:|
| Gravável | 163,41 s | 135,50 s | `0` |
| Somente leitura via Landlock | 157,08 s | 133,38 s | `0` |

As duas rodadas ficaram abaixo do teto de 300 s e do alvo de 150 s de CPU. `bin/suite_impacto_host.sh:13` · `bin/tests/test_leitores_de_chave.sh:345`

O `git status --porcelain=v1 --untracked-files=all` mostrou a raiz limpa inicialmente e listou apenas ` M bin/tests/test_leitores_de_chave.sh` antes e depois das rodadas. Os temporários foram removidos e o `HEAD` segue em `d780e1de0e78f83f9f62760df2d4fe23c6092d03`. `bin/tests/test_leitores_de_chave.sh:111`

## 13/12 03:45 · sessao a6fd8b20abc6 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: cobrir de 116 a 120 minutos de adiantamento no Git real com relógio fixo | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:189

**Bloqueio. A prova de adiantamento longo recuperou 115 minutos, mas perdeu parte da faixa que a main exercitava.** Um mutante em `julga` que ignore futuros **no mesmo dia** a partir de 116 minutos passa por toda a bateria da candidata e preserva o verde pareado. O maior avanço no mesmo dia é `16:30` contra `14:35`, de 115 minutos. Na main, com geração e autoria às `14:31`, o mesmo `16:3x` fica 119 minutos à frente e a asserção exige vermelho. O contraexemplo foi conferido pela comparação dos instantes. A execução desse mutante em Git real fica [nao verificado]. `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:63` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:72` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:107` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:189` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:245` · `x_provas.txt:11`

**O caso exato do laudo anterior está curado.** O Git real agora exige passado para `12:3x` e futuro para `16:3x` às `14:35`, com contagem e acusação conferidas. O selo mantém a forma legada, o menor instante entre autoria e relógio e o percurso do `RELATO` inteiro. A contagem passou a exigir data válida e referência desde o marco. Zero julgáveis dá vermelho. `x_laudo_anterior.md:3` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:39` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:91` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:119` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230`

**A prova pareada bate com a causa.** A main saiu `rc=1` com zero títulos vistos. Seu padrão exigia `DD/MM` logo após `##`. Os dois títulos da cópia usam data entre parênteses e hora no início. A candidata reconhece ambos e saiu `rc=0`, com dois julgáveis e zero futuros. O retorno bruto do `git blame` da base fica [nao verificado]. `x_provas.txt:1` · `x_provas.txt:5` · `x_provas.txt:11` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:25` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:37` · `app/docs/RELATO.md:10282` · `app/docs/RELATO.md:10389`

**FILA — mutante de recorte.** O `-L 10282,10282` declarado cai já no primeiro fixture curto, por pedir linha inexistente. O fixture longo cobre a perda silenciosa por outro caminho. Ele exige dois julgáveis e a acusação do futuro na linha 10389, mesmo quando um recorte até 10282 devolve um título válido. Os demais mutantes relatados têm asserções que exercitam a regra alterada. `x_entrega.md:5` · `x_entrega.md:13` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:195` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230`

**Escrita, relógio e falhas.** As escritas explícitas da prova ficam no `mktemp` e o `trap` remove `${T:?}`. Os casos usam instantes fixos, com uma leitura do relógio na chamada viva. Falha de preparo, Git ausente e `blame` com retorno de erro saem vermelho. **FILA:** falha do `rm` no `trap` pode preservar o verde, como na main. A entrega relata verde sob Landlock. A execução em `bwrap` e o `git status` bruto ficam [nao verificado]. `bin/tests/test_hora_da_secao_nao_e_futura.sh:18` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:53` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:149` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:163` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:286` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:60` · `x_entrega.md:15`

**FILA — viradas com os títulos reais.** `11:59 FUJ-FECHA` passaria se entrasse às `23:59` de 30/11 ou 31/12 anunciando as `11:59` do dia seguinte. O selo usa o dia da autoria. O `25/11 13:58` entre parênteses cairia com autoria em 31/10 do mesmo ano, mas passaria com autoria em 31/12 se a intenção fosse novembro do ano seguinte. O ano também vem da autoria, como já ocorria na main para a forma legada. Adiantamento efetivo desses títulos fica [nao verificado]. `app/docs/RELATO.md:10282` · `app/docs/RELATO.md:10389` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:78` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:96` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:42`

## 13/12 03:41 · sessao cffd6108fb0f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar o universo da mordida e fechar a prova pareada | onde: bin/tests/test_esmeril_celula_censo.sh:65

### Bloqueios

1. **Célula e Turno perderam parte do universo na fase que morde.** A raiz lê Python fora de produção e referências em `.sh`, `.html`, `.js` e outros textos. A cópia recebe apenas o Python enumerado por `producao()` e os dois instrumentos. Igualar os contadores antes do plantio deixa essa diferença passar. **Mutante que a main pegaria:** somar como chamador de produção uma menção em `bin/tests/*.sh` a um candidato do módulo extra. O próprio selo da main contém o nome que planta. Com a árvore gravável, o mutante faria o sítio deixar de contar como órfão e a main falharia na mordida. Na candidata, o `.sh` fica fora da cópia e o mutante ainda dá `MORDE`. É um contraexemplo por leitura do código. `07659dc8a:bin/tests/test_esmeril_celula_censo.sh:53` · `bin/esmeril_celula_censo.py:168` · `bin/esmeril_celula_censo.py:176` · `bin/esmeril_celula_censo.py:194` · `bin/esmeril_turno_censo.py:276` · `bin/esmeril_turno_censo.py:284` · `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_celula_censo.sh:95` · `bin/tests/test_esmeril_turno_censo.sh:97`
2. **A prova pareada continua incompleta.** O anexo agora mostra as causas dos seis vermelhos da base. C16 e Pouso falham no `mktemp`, os três esmeris falham no plantio e Espera soma a varredura do `bin/` à do `scratch`. O relato, porém, descreve `chmod -R a-w` e contagens `8/7` em Espera. A prova anexa registra `Read-only file system` e `9/8`. Qual execução corresponde a cada ambiente, a rodada gravável e o `git status` antes/depois de cada rodada ficam [nao verificado]. `x_pedido.md:31` · `x_entrega.md:7` · `x_entrega.md:16` · `x_entrega.md:30` · `x_provas.txt:5` · `x_provas.txt:23` · `x_provas.txt:51` · `x_provas.txt:78` · `x_provas.txt:108` · `x_provas.txt:127` · `bin/selo_espera_por_processo.sh:42` · `bin/selo_espera_por_processo.sh:63`

### Selos e laudo anterior

- **Bloqueio anterior 1, curado.** Os três plantios ficam no temporário, onde a cópia recebe o conteúdo dos arquivos e recusa um nome ocupado antes de escrever. O `-h` do `tar` anterior já seguia o link na leitura, como relata D1. A guarda nova resolve a colisão pelo nome. **Bloqueio anterior 2, curado para o caso `app/media` e para a atribuição do delta.** Os censos medem a mesma cópia antes e depois, exigem delta exato e conferem os nomes plantados. O universo omitido de Célula e Turno é o bloqueio 1 deste laudo. `x_laudo_anterior.md:5` · `x_laudo_anterior.md:7` · `x_entrega.md:20` · `bin/esmeril_comum.py:29` · `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_celula_censo.sh:75` · `bin/tests/test_esmeril_chamado_censo.sh:86` · `bin/tests/test_esmeril_chamado_censo.sh:112` · `bin/tests/test_esmeril_turno_censo.sh:107` · `bin/tests/test_esmeril_turno_censo.sh:134`
- **Bloqueio anterior 3, curado no código de C16, pendente na prova.** C16 e Pouso preservam os casos positivos, rodam os bytes do `suite.sh` julgado e usam a data fixa da pista. O `cmp` de C16 agora reprova o retorno do `sed` dentro do selo. Nos diagnósticos apresentados, D1 morre pela colisão, D2 pela divergência antes do plantio, D3 pelo delta ausente e D5 pelos bytes diferentes. Os mutantes registrados de C16 e Pouso passam pelo filtro do motivo esperado. Em `reescreve_recibo_vermelho`, o `cmp` do dublê barra o recibo alterado antes do juiz. `x_laudo_anterior.md:9` · `x_entrega.md:20` · `x_entrega.md:23` · `bin/tests/test_suite_pista_c16.sh:67` · `bin/tests/test_suite_pista_c16.sh:82` · `bin/tests/test_suite_pista_c16.sh:256` · `bin/tests/test_suite_pista_c16.sh:300` · `bin/tests/test_suite_pouso_na_pista.sh:133` · `bin/tests/test_suite_pouso_na_pista.sh:890` · `bin/tests/test_suite_pouso_na_pista.sh:1009`
- **Espera** preserva a contagem, o nome do arquivo de código, a exclusão do comentário e o retorno esperado. Repete o par no `scratch` e em um `bin/` mínimo. A régua ainda chama o censo do `bin/` inteiro. Os seis selos usam temporários com limpeza protegida. Nos três esmeris, falha do instrumento antes ou depois do plantio reprova. Efeitos fora do temporário durante as rodadas anexadas ficam [nao verificado]. `bin/tests/test_selo_espera_processo_morde.sh:14` · `bin/tests/test_selo_espera_processo_morde.sh:23` · `bin/regua.sh:70` · `bin/tests/test_suite_pista_c16.sh:8` · `bin/tests/test_suite_pouso_na_pista.sh:8` · `bin/tests/test_esmeril_celula_censo.sh:78` · `bin/tests/test_esmeril_celula_censo.sh:92` · `bin/tests/test_esmeril_chamado_censo.sh:89` · `bin/tests/test_esmeril_chamado_censo.sh:107` · `bin/tests/test_esmeril_turno_censo.sh:110` · `bin/tests/test_esmeril_turno_censo.sh:129`

### Fila

- **Dívida dos esmeris.** A prova da candidata mostra as mordidas passando. Os censos estáticos confirmaram Célula `6→7`, Turno `3→5` e Chamado `0→2` sem dono. As duas atribuições de Chamado vêm da troca em memória e da restauração no `finally` de `_vivas_entre`. São dívida do classificador de escritas persistentes. Os dois sítios sem dono sustentam o vermelho de Chamado por si. `x_provas.txt:61` · `x_provas.txt:90` · `x_provas.txt:121` · `bin/esmeril_celula_censo_de_hoje.txt:5` · `bin/esmeril_turno_censo_de_hoje.txt:5` · `bin/esmeril_chamado_censo_de_hoje.txt:29` · `app/chamados/models.py:383` · `app/chamados/models.py:398` · `app/chamados/services/validacao.py:210` · `app/chamados/juizes.py:2830`
- **Falha herdada em Espera.** O auxiliar Python pode retornar `1` e o instrumento prosseguir. Como os dois plantios são `.sh`, o selo pode passar com essa parte da varredura inoperante. `bin/selo_espera_por_processo.sh:45` · `bin/tests/test_selo_espera_processo_morde.sh:24`

## 13/12 03:38 · sessao 49304ea42ec3 · PUSH-DISPUTA-SEM-PERGUNTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda na sombra e construir os RED da varredura e do repasse | onde: app/chamados/services/disputa_emissao.py:684-702,1323-1335

## 1. ENTRADA-DE-OBRA

**(a) Já faz?** O código confirma o convite sem pergunta. No nascimento, `criar_ou_atualizar_disputa` chama o gerador, descarta o retorno e pede o push. Na disputa existente, também descarta o retorno da rodada principal e da cauda de entradas pendentes. Basta `novos` para pedir o push. O remetente usa o primeiro motivo para montar “Toque para responder” e tenta Web Push e FCM. Entrega ao aparelho [nao verificado]. `app/chamados/services/disputa_emissao.py:684-702,1923-1945`

Além dos caminhos que devolvem lista vazia, há um caso em que a lista vem **preenchida e nenhuma pergunta nasceu**. A porta pode devolver uma pergunta canônica de outra disputa, inclusive fechada, com `_criada=False`. O gerador acrescenta essa pergunta ao retorno. `app/chamados/models.py:3305-3320,3529-3541` `app/chamados/services/disputa_emissao.py:449-481`

| Caminho real | Como chega ao convite |
|---|---|
| API e kernel core, `api_bater_ponto` | A saída sem entrada e o ramo da segunda entrada podem enviar `orfao_14h` com o contexto sob `saida_sem_entrada` ou `entrada_sem_saida`. O texto de `orfao_14h` exige data. Sem a data na chave esperada e sem dia de trabalho fornecido pela grade, o gerador pula o motivo. A fixture de saída retroativa sem escala já chega à abertura da disputa. O teste existente de ponta a ponta para o push vazio [nao verificado]. `app/api/views.py:627-651,738-760` `app/api/views_core.py:616-640,727-749` `app/chamados/catalogo/perguntas.py:48-53` `app/chamados/services/disputa_emissao.py:47-91,354-376` `app/api/tests/test_api_bater_ponto.py:197-232` |
| PWA, `triagem_batida` | Envia `saida_sem_entrada` só depois de obter o dia da batida gravada. Esse caminho pode ficar sem pergunta nova por deduplicação ou reuso canônico do mesmo fato. O cenário de data ausente da API tem outra entrada. `app/ponto/views.py:368` `app/ponto/services/triagem_batida.py:645-654,720-741` `app/chamados/services/disputa_emissao.py:420-430,454-481` `app/chamados/models.py:3305-3320` |
| Cron `marcar_foto_ausente_retro --apply`, 08:25 | Revarre três dias e envia `foto_ausente` com o ID da batida. Se a foto segue ausente depois de fechada a disputa anterior e a pergunta daquele episódio continua canônica, a revarredura pode abrir outra disputa, receber a pergunta antiga da porta e chegar ao push com zero filhas na nova disputa. `app/config/crons.py:734` `app/ponto/management/commands/marcar_foto_ausente_retro.py:43-77,93-103` `app/chamados/models.py:3305-3320,3541` `app/chamados/services/disputa_emissao.py:480-481,684-687` |
| Repasse de órfãos, por cron ou ação manual | É outro chamador do mesmo remetente. Sem ata, o repasse pode abrir uma disputa com zero perguntas, acender o aviso e conservar a disputa aberta. Com `notificar_repasse` ligado, chega ao push. A fixture existente comprova a disputa aberta e vazia com `notificar=False`. Os crons usam o padrão `True`: `detectar_ausencias` e `processar_alertas_turno` a cada 5 minutos, `processar_alertas_avancados` a cada 30. `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1315-1335` `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61` `app/ponto/management/commands/detectar_ausencias.py:816` `app/ponto/management/commands/processar_alertas_turno.py:385` `app/ponto/management/commands/processar_alertas_avancados.py:159` `app/config/crons.py:398-400` |
| Sinal, cartório e consumo de eventos | A fábrica chega ao emissor pela célula julgada, sob `push_disputa_silenciado`. O backfill também ativa esse silêncio. São caminhos reais de emissão de pergunta com o transporte calado pelo contexto. `app/ponto/signals.py:105,162-192` `app/chamados/signals.py:230` `app/ponto/services/cartorio.py:1171` `app/chamados/reconciliador.py:1608` `app/chamados/services/fabrica_da_celula.py:165-174,218-219,288-301` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467` |

**Já existe guarda?** Sim. A cobrança usa a pendência real do app e recusa lista vazia. O chamador da recobrança exige pergunta viva e sem resposta. No repasse, o fecho pelo C7 retorna antes do push quando o julgamento conclui que nada falta. A falta de ata só acende o aviso e pode passar pelo envio. A varredura tem o silêncio contextual e os filtros de transporte por usuário, assinatura e token. O alerta diário das 08:50 tem outro texto, “Procure a supervisao”, e deduplica por dia. `app/chamados/services/cobranca.py:45-48,140-157` `app/chamados/views.py:1438-1456` `app/chamados/services/disputa_emissao.py:1323-1335,1901-1922` `app/chamados/push_utils.py:20-26,114-118` `app/chamados/fcm_utils.py:101-106` `app/ponto/management/commands/alertar_disputas_pendentes.py:34-64` `app/config/crons.py:800`

**(b) Quanto afeta?** Há registro histórico de 11 disputas sem pergunta no levantamento S127. O total atual e a quantidade de pushes efetivamente entregues [nao verificado]. A trilha `disputa_aberta` registra o nascimento com origem. `pergunta_emitida` registra o nascimento real da pergunta. A agregação não produz a mesma trilha, o emissor descarta os retornos dos transportes e o sucesso FCM registra tipo e ID da mensagem sem ID da disputa. `app/chamados/tests/test_disputa_s127.py:4-5,53-56` `app/chamados/services/disputa_emissao.py:545-581,608-617,1933-1943` `app/chamados/models.py:3553-3564` `app/chamados/fcm_utils.py:85-87`

A sonda mede dois recortes. A fotografia conta disputas abertas sem linha, sem pendência própria e sem pendência própria com canal configurado, além de colaboradores sem pendência alguma. A coorte conta aberturas auditadas da API, PWA e cron da selfie sem lavra de pergunta na janela. Escolhi 60 segundos como janela inicial configurável. Uma lavra tardia ou de outro ato na mesma disputa afeta essa aproximação. A coorte cobre nascimentos auditados pela porta da varredura. O repasse entra na fotografia. `app/chamados/services/pergunta_no_app.py:45-79,106-118` `app/core/canal.py:12-30` `app/chamados/services/disputa_emissao.py:608-617,1161-1166` `app/chamados/models.py:3553-3564`

**Sonda completa**, para passar por stdin a `python3 -B - --schema <schema> --desde <AAAA-MM-DD> --sistema-id <id>`, a partir de `app/`. Usa as funções reais de leitura, a guarda SQL existente e uma transação PostgreSQL somente leitura. Desativa a criação de diretório e os handlers de arquivo do bootstrap. A sintaxe foi conferida. Execução no banco e contagens [nao verificado]. `app/scripts/medir_custo_frota_razao.py:28-45` `app/config/settings/sombra.py:47-60` `app/config/settings/saas.py:117-139,160-164` `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117` `app/chamados/juizes.py:1354-1364,1422-1424`

```python
import argparse
import json
import logging
import os
import re
import sys
from collections import Counter
from datetime import date, datetime, time, timedelta
from unittest.mock import patch

ORIGENS = {"api_bater_ponto", "pwa_bater_ponto", "cron_foto_ausente"}
RE_ORIGEM = re.compile(r"\borigem=(\S+)\s+chamado=")
RE_DISPUTA = re.compile(r"\bdisputa=(\d+)\s+celula=")


def medir(args):
    import django
    from django.conf import settings

    os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
    with patch("os.makedirs"):
        settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from django.contrib.auth.models import User
    from django.db import connection, transaction
    from django.db.models import Exists, OuterRef
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from chamados.juizes import tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import DisputaSupervisao, PerguntaDisputa
    from chamados.services.pergunta_no_app import consulta_do_app
    from core.canal import canal_de_push, com_webpush
    from core.models import LogAuditoria

    db = connection.settings_dict
    if (db["NAME"], db["HOST"]) != ("sombra", "sombra_db"):
        raise RuntimeError("Banco fora da sombra")

    fotografia = Counter(disputas_abertas=0, disputas_sem_linha=0,
                         disputas_sem_pendente_propria=0,
                         disputas_sem_pendente_propria_com_canal=0)
    por_origem = {
        origem: Counter(aberturas_auditadas=0, sem_lavra_na_janela=0)
        for origem in ORIGENS
    }
    janela = timedelta(seconds=args.janela_segundos)
    with schema_context(args.schema), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        with connection.execute_wrapper(somente_leitura):
            if not User.objects.filter(pk=args.sistema_id, username="sistema").exists():
                raise RuntimeError("ID de sistema ausente ou incorreto")
            agora = timezone.now()
            desde = timezone.make_aware(datetime.combine(args.desde, time.min))
            corte = agora - janela
            trilha = LogAuditoria.objects.filter(criado_em__range=(desde, agora))
            aberturas = {}
            for did, ts, desc in trilha.filter(
                modelo="DisputaSupervisao", acao="disputa_aberta"
            ).values_list("objeto_id", "criado_em", "descricao").iterator():
                origem = RE_ORIGEM.search(desc)
                if did is not None and ts <= corte and origem and origem[1] in ORIGENS:
                    aberturas[did] = (ts, origem[1])

            com_lavra = set()
            for ts, desc in trilha.filter(
                modelo="PerguntaDisputa", acao="pergunta_emitida"
            ).values_list("criado_em", "descricao").iterator():
                ref = RE_DISPUTA.search(desc)
                ato = aberturas.get(int(ref[1])) if ref else None
                if ato and ato[0] <= ts <= ato[0] + janela:
                    com_lavra.add(int(ref[1]))
            for did, (_, origem) in aberturas.items():
                grupo = por_origem[origem]
                grupo["aberturas_auditadas"] += 1
                grupo["sem_lavra_na_janela"] += int(did not in com_lavra)

            filhas = PerguntaDisputa.objects.filter(disputa_id=OuterRef("pk"))
            abertas = list(DisputaSupervisao.objects.filter(fechada_em__isnull=True)
                           .annotate(tem_linha=Exists(filhas)).select_related("colaborador"))
            colabs = {d.colaborador_id: d.colaborador for d in abertas}
            web = com_webpush(list(colabs))
            with tranca_em_lote(sistema_pk=args.sistema_id):
                pendentes = {
                    cid: {p.disputa_id for p in consulta_do_app(c, agora=agora)["pendentes"]}
                    for cid, c in colabs.items()
                }
            fotografia["colaboradores_com_disputa_aberta"] = len(colabs)
            sem_pendente = set()
            for disputa in abertas:
                ids = pendentes[disputa.colaborador_id]
                sem_da_disputa = disputa.pk not in ids
                fotografia["disputas_abertas"] += 1
                fotografia["disputas_sem_linha"] += int(not disputa.tem_linha)
                fotografia["disputas_sem_pendente_propria"] += int(sem_da_disputa)
                fotografia["disputas_sem_pendente_propria_com_canal"] += int(
                    sem_da_disputa and canal_de_push(disputa.colaborador, web)
                )
                if not ids:
                    sem_pendente.add(disputa.colaborador_id)
            fotografia["colaboradores_sem_pendente_alguma"] = len(sem_pendente)
    return {"estoque": dict(fotografia), "aberturas_por_origem": dict(por_origem),
            "janela_segundos": args.janela_segundos}


def main():
    sys.dont_write_bytecode = True
    parser = argparse.ArgumentParser()
    parser.add_argument("--schema", required=True)
    parser.add_argument("--desde", type=date.fromisoformat, required=True)
    parser.add_argument("--sistema-id", type=int, required=True)
    parser.add_argument("--janela-segundos", type=int, default=60)
    args = parser.parse_args()
    if args.janela_segundos < 1:
        parser.error("a janela precisa ser positiva")
    try:
        resultado = medir(args)
    except Exception:
        raise SystemExit("Sonda interrompida. Detalhes individuais suprimidos.") from None
    print(json.dumps(resultado, sort_keys=True))


if __name__ == "__main__":
    main()
```

**(c) Cabe na origem?** Sim, como cura de código no emissor. A entrada pode estar válida e ainda encontrar uma pergunta canônica anterior, ou o repasse pode ter razão para aguardar a ata. O aviso de falta de data já existe. A decisão que falta é condicionar o convite ao que a pessoa pode responder. `app/chamados/services/disputa_emissao.py:354-376,684-702,1315-1335` `app/chamados/models.py:3305-3320` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

## 2. MAPA

- **Origem → gravação → transporte.** Batida, cron ou repasse entrega motivo e contexto. O emissor abre ou agrega a disputa e tenta abrir a pergunta pela porta datada ou de conversa. Em seguida o remetente manda `/meu-atendimento/` como URL Web Push. O FCM recebe título, corpo e `tipo='disputa'`. `app/chamados/services/disputa_emissao.py:531-581,602-618,441-481,1933-1943` `app/chamados/fcm_utils.py:73-81,101-106`
- **Toque no PWA.** O service worker ignora a URL do payload e foca a primeira janela encontrada ou abre `/`, o dashboard. A rota web declarada do atendimento é `/chamados/meu-atendimento/`. O destino do toque no APK [nao verificado]. `app/static/sw.js:102-108` `app/core/urls.py:17,24` `app/config/urls.py:28` `app/chamados/urls.py:17`
- **O que a pessoa vê.** No atendimento web, um chamado visível pode mostrar assunto, status e conversa, sem formulário de questionário para aquela disputa. Se a lista da aba Pendências inteira estiver vazia, aparece “Nenhuma pendência. O sistema não está pedindo nada de você.” Uma pendência de outro chamado ou uma ação separada para declarar hora pode aparecer. Na API, quando o colaborador inteiro está sem pendências, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615` `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229` `app/templates/chamados/meu_atendimento.html:116-128` `app/api/views.py:2485-2487,2542-2557`
- **Padrão.** A porta aplica a decisão usando a fonte única de pendência do app, que já combina C6 e o juiz de resposta da L-130. Os RED selam a consequência observável no transporte. `app/docs/GLOSSARIO.md:12,14-15,26,33` `app/docs/PLANO-PADROES.md:44-49` `app/chamados/services/pergunta_no_app.py:45-79,106-118`

## 3. CENSO FECHADO

Chamadas diretas de produção das funções do desenho na árvore entregue. Os valores novos ficam em memória no ato. O desenho preserva as assinaturas existentes para quem usa os retornos atuais e acrescenta um coletor opcional de nascimentos. `app/chamados/services/disputa_emissao.py:258-305,449-481,649-703`

- **`criar_ou_atualizar_disputa`** — definição em `app/chamados/services/disputa_emissao.py:649`. Chamadas em `app/api/views.py:758`, `app/api/views_core.py:747`, `app/ponto/services/triagem_batida.py:731`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`, `app/chamados/services/fabrica_da_celula.py:172`. Reexport em `app/chamados/models.py:5417`.
- **`gerar_perguntas_disputa` e `perguntar_entradas_pendentes`** — definições em `app/chamados/services/disputa_emissao.py:258,301`. O gerador é chamado em `app/chamados/services/disputa_emissao.py:295,685,697`, `app/chamados/services/fabrica_da_celula.py:174` e `app/chamados/management/commands/smoke_chamados.py:103`. A cauda é chamada em `app/chamados/services/disputa_emissao.py:700,1315`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **`criar_disputa_a_partir_de_chamados_orfaos`** — definição em `app/chamados/services/disputa_emissao.py:1046`. Chamadas em `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/detectar_ausencias.py:816,828`. **`criar_disputa_ancora_de_chamado`** — definição em `app/chamados/services/disputa_emissao.py:1347`, chamada em `app/chamados/services/acoes_disputa.py:196`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **Remetente e silêncio.** `_enviar_push_disputa_colab` tem quatro chamadas de produção no próprio arquivo e um reexport. `_PUSH_SILENCIADO` e `_PUSH_PREVISTOS` são escritos e restaurados pelo contexto e lidos pelo remetente. Os consumidores de produção do contexto são a fábrica e o backfill. `app/chamados/services/disputa_emissao.py:31,686,702,1335,1426,1897-1922` `app/chamados/models.py:5417` `app/chamados/services/fabrica_da_celula.py:218` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`
- **Valores e campos.** `_abrir_ou_agregar_disputa` calcula `nascida` e `novos`, e a varredura os consome. As portas `abrir` e `abrir_conversa` devolvem `_criada` ao gerador. A porta do modelo continua gravando o vínculo da pergunta e a consulta do app continua lendo o vínculo e o estado. O coletor proposto recebe `(pk, motivo)` apenas no nascimento real do gerador e da sua cauda. A porta de convite consome esses valores. O desenho altera zero campos persistidos. `app/chamados/services/disputa_emissao.py:545-581,602-618,449-481,674-702` `app/chamados/models.py:2933-2939,3305-3332,3541-3564` `app/chamados/services/pergunta_no_app.py:53-79,106-118`
- **Leitor canônico reutilizado.** `consulta_do_app` já é chamada pela API, aviso de texto, cobrança e projeção do app. `particao_do_app` também é lida pela tarefa do dia. A nova leitura proposta fica no emissor. `app/api/views.py:989,2485` `app/chamados/services/aviso_pendencia.py:9` `app/chamados/services/cobranca.py:48` `app/chamados/services/pergunta_no_app.py:79,106-118,133` `app/chamados/services/tarefa_do_dia.py:672-673`

## 4. DESENHO NA ORIGEM E RED

Na varredura, coletar só os IDs que a porta devolveu com `_criada=True`, incluindo os da cauda quando ela roda. Para disputa nova, considerar os motivos da entrada. Para disputa já aberta, manter a cadência de `novos`. A porta de convite intersecta os candidatos com as pendências reais da própria disputa e usa um motivo dessa interseção no texto. No repasse, escolhi manter a cadência de `notificar_repasse` e exigir pendência da própria disputa entre os motivos anunciados. Na âncora, a candidata é a conversa que acabou de abrir. Assim o repasse sem ata continua aberto, com seu aviso interno e sem convite quando o app está vazio. `app/chamados/services/disputa_emissao.py:295-298,449-481,684-702,1131,1315-1335,1414-1426,1926-1937` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

Na varredura, manter o agrupamento e as duas etapas de pergunta sob a mesma transação e a ordem de trava existente. Isso cobre a corrida em que uma chamada ganha `novos` e outra ganha o nascimento da pergunta. Para envio real, publicar depois do commit e reler a pendência candidata antes do transporte. Para silêncio ou coleta de previstos, resolver no contexto do ato, antes de ele restaurar o `ContextVar`. Essa escolha preserva a prévia do backfill e cobre rollback de uma transação externa. `app/chamados/services/disputa_emissao.py:531-547,677-702,1901-1922` `app/chamados/models.py:3375-3380` `app/chamados/management/commands/backfill_fio_morto_e4b.py:455-491`

Casos propostos. Nos RED de transporte, observar Web Push e FCM com dublês e exercitar as portas reais de emissão e leitura. Resultado da execução dos RED e dos mutantes [nao verificado]. `app/chamados/services/disputa_emissao.py:1933-1943`

| RED ou controle | Fixture e asserto | Mutante que mata |
|---|---|---|
| 

[truncado em 20000 de 24660 caracteres]

## 13/12 03:37 · sessao 4d121bc17796 · CARD-SEM-DIA-OFERECE-FORMULARIO · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra e fixar os REDs de HTML e API | onde: app/chamados/services/fio.py:624

## 1. Entrada de obra

**Já faz?** A porta já recusa a declaração quando o juiz do dia devolve `None`. O card ainda oferece os formulários nessa situação. O fio inicializa `em_regularizacao_pela_supervisao=False`, pula o chamado sem dia e deixa o template cair no ramo com “Enviar hora” e, quando há opções de escape, “Enviar motivo”. Para entradas válidas, as duas portas devolvem `sem_data` com a mesma mensagem. O teste existente, apesar do nome, só verifica que o flag do O318 fica falso. Ele não renderiza o card nem chama a porta nesse caso. `app/chamados/services/fio.py:515`, `app/chamados/services/fio.py:624`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:397`, `app/templates/chamados/partials/_card_atendimento.html:406`, `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:321`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`

**Quanto afeta?** A sombra de 18/10 registrou **680 de 2.890 cards de furo sem pergunta viva**, ou **23,5%**. O número atual e a renderização em produção ficam [nao verificado]. `app/docs/BACKLOG.md:1809`, `app/chamados/services/declaracao_texto.py:564`

| Superfície | O que a árvore serve |
|---|---|
| **Meu Atendimento e PWA** | O colaborador pode ver o chamado sem dia na lista principal. O recorte usa `criado_em` na competência da empresa, com exceção para destinos de pergunta viva, exclui silenciados e módulos internos. `VIVOS` inclui `aberto`, `em_analise` e `registrado`. O formulário genérico do furo exige `aberto` ou `em_analise`, sem ticket GLPI e sem pergunta viva acionável. As abas Pendências e Solicitações incluem o mesmo partial. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:49`, `app/chamados/views.py:560`, `app/chamados/views.py:607`, `app/chamados/services/fio.py:535`, `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/base_app.html:8` |
| **Consulta de arquivados e antigos** | Tem rota e lista próprias, com link para o detalhe. O card de declaração do Meu Atendimento não é incluído nessa lista. `app/chamados/views_arquivar.py:185`, `app/templates/chamados/partials/_meus_arquivados.html:27` |
| **API e app nativo** | `GET /api/chamados/v2/` usa a mesma janela e inclui o chamado sem dia. Para ele, devolve marcos `[]`, marco único `null` e regularização `false`. `pode_responder` continua verdadeiro inclusive para `registrado`, pois significa apenas que o chamado não está encerrado. O POST dessa API anexa texto. A declaração de hora vai pela rota `/chamados/local/<id>/responder/`. A v1 retorna `410`. O botão nos binários iOS e Android atuais fica [nao verificado]. `app/api/views.py:868`, `app/api/views.py:955`, `app/api/views.py:966`, `app/api/views.py:994`, `app/api/views.py:1043`, `app/api/views.py:1089`, `app/api/views.py:1123`, `app/api/views.py:1147`, `app/chamados/urls.py:45` |
| **Admin, DP e gestor** | O fio completo e o modal reaproveitam `montar_chamados_fio` sem o recorte da janela. Renderizam templates próprios. O modal oferece “Aplicar … e validar” a partir de `propostas_texto`, e o leitor já retorna `[]` se o dia não for derivável. `app/chamados/views.py:660`, `app/chamados/views.py:677`, `app/chamados/views.py:698`, `app/chamados/views.py:870`, `app/chamados/views.py:890`, `app/chamados/views.py:928`, `app/chamados/services/fio.py:704`, `app/chamados/services/declaracao_texto.py:622`, `app/templates/chamados/partials/modal_fio.html:128` |

**Cabe na origem?** Cabe na origem da **decisão de oferecer o formulário**, em `declaracao_texto.py`. A validação já existe. A frase e a orientação também já existem: “Chamado sem dia; fale com a supervisao.” Hoje aparecem como erro depois do POST. A cura é disponibilizar a mesma recusa antes do envio e suprimir as duas ações que dependem de dia. Um botão ou link de contato específico para esse caso fica [nao verificado]. Para emissão, há caminhos que já gravam `data_turno` e há acervo sem dia registrado no catálogo. Validar a emissão pode prevenir casos novos de um emissor identificado, mas não corrige o card do acervo. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/views.py:1066`, `app/chamados/views.py:1090`, `app/templates/chamados/meu_atendimento.html:415`, `app/templates/chamados/meu_atendimento.html:443`, `app/ponto/management/commands/detectar_ausencias.py:703`, `app/ponto/management/commands/processar_alertas_turno.py:335`, `app/chamados/catalogo/modulos.py:18`, `app/docs/LEIS-UI.md:39`

### Sonda de contagem

A sonda mede o acervo por status, o formulário que o HTML realmente renderiza e os registros que o GET realmente entrega. Para reproduzir o recorte histórico, compare `acervo_sem_dia_e_sem_pergunta_viva` com `acervo_sem_pergunta_viva`. Para exposição na tela, compare `html_sem_dia_oferece_hora` com `html_oferece_hora`. Ela testa as portas reais somente em chamados que o juiz já classificou como sem dia. O único efeito substituído é `nota.marcar_lidas`, pois o GET faz um `UPDATE`. A configuração aponta para o banco lateral `sombra`, schema `juliani`, e a transação é somente leitura. Sintaxe conferida. Execução contra o banco e contagens atuais [nao verificado]. `app/chamados/services/fio.py:448`, `app/chamados/juizes.py:90`, `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/api/views.py:1015`, `app/chamados/services/nota.py:126`, `app/config/settings/sombra.py:7`, `app/config/settings/sombra.py:28`

A partir de `app/`, passe o bloco abaixo pela entrada padrão de `python3 -B -`. A saída contém só contagens e, em caso de falha, o tipo da exceção.

```python
import json
import logging
import os
import sys
from collections import Counter
from unittest.mock import patch

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"


def medir():
    import django
    from django.conf import settings

    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction
    from django.template.loader import render_to_string
    from django_tenants.utils import schema_context
    from rest_framework.test import APIRequestFactory, force_authenticate

    from api.views import api_chamados_v2
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dia_do_fato
    from chamados.models import ChamadoColaborador
    from chamados.services import declaracao_texto as decl, nota
    from chamados.services.fio import montar_chamados_fio
    from colaboradores.models import Colaborador

    if connection.vendor != "postgresql" or connection.settings_dict["NAME"] != "sombra":
        raise RuntimeError("A sonda requer PostgreSQL no banco sombra.")

    totais = {status: Counter() for status in VIVOS}
    pessoas = Counter()
    rf = APIRequestFactory()

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        universo = ChamadoColaborador.objects.filter(
            modulo_origem__in=CALADOS_POR_ISENCAO, status_local__in=VIVOS
        )
        ids = universo.order_by().values_list("colaborador_id", flat=True).distinct()
        colabs = Colaborador.objects.filter(pk__in=ids).select_related("empresa", "usuario")
        escapes = decl.escapes_disponiveis()

        for colab in colabs.iterator(chunk_size=100):
            pessoas["com_furo_vivo_no_acervo"] += 1
            acervo = {
                ch.pk: ch for ch in montar_chamados_fio(colab)
                if ch.eh_furo and ch.status_local in VIVOS
            }
            sem_dia = {pk for pk, ch in acervo.items() if dia_do_fato(ch) is None}
            for pk, ch in acervo.items():
                n = totais[ch.status_local]
                n["acervo_furo_vivo"] += 1
                n["acervo_sem_dia"] += pk in sem_dia
                n["acervo_sem_pergunta_viva"] += not ch.tem_pergunta_viva
                n["acervo_sem_dia_e_sem_pergunta_viva"] += (
                    pk in sem_dia and not ch.tem_pergunta_viva
                )

            user = colab.usuario
            if user is None or not user.is_active:
                pessoas["sem_usuario_ativo"] += 1
                continue

            html_afetados = set()
            for ch in montar_chamados_fio(colab, so_janela=True):
                if ch.pk not in acervo:
                    continue
                n = totais[ch.status_local]
                n["html_lista_furo_vivo"] += 1
                n["html_lista_sem_dia"] += ch.pk in sem_dia
                html = render_to_string("chamados/partials/_card_atendimento.html", {
                    "chamado": ch, "escapes_colab": escapes,
                    "cor_disputas_map": {}, "csrf_token": "NOTPROVIDED",
                })
                oferece_hora = 'class="form-declara-hora"' in html
                oferece_escape = 'class="form-escape"' in html
                n["html_oferece_hora"] += oferece_hora
                n["html_sem_dia_oferece_hora"] += ch.pk in sem_dia and oferece_hora
                n["html_sem_dia_oferece_escape"] += ch.pk in sem_dia and oferece_escape
                if ch.pk in sem_dia and oferece_hora:
                    html_afetados.add(ch.pk)
                    r = decl.declarar_hora_colab(ch, "08:03", "esqueci", user)
                    n["porta_hora_confirma_sem_data"] += r["estado"] == "sem_data"
                if ch.pk in sem_dia and oferece_escape and escapes:
                    r = decl.declarar_nao_trabalhou(ch, escapes[0][0], user)
                    n["porta_escape_confirma_sem_data"] += r["estado"] == "sem_data"

            pessoas["html_com_form_hora_sem_dia"] += bool(html_afetados)
            req = rf.get("/api/chamados/v2/")
            force_authenticate(req, user=user)
            with patch.object(nota, "marcar_lidas", return_value=0):
                resp = api_chamados_v2(req)
            if resp.status_code != 200:
                raise RuntimeError("GET v2 sem sucesso.")

            itens = resp.data["chamados"]
            pessoas["api_com_furo_vivo_sem_dia"] += any(item["id"] in sem_dia for item in itens)
            for item in itens:
                pk = item["id"]
                if pk not in acervo:
                    continue
                n = totais[acervo[pk].status_local]
                n["api_lista_furo_vivo"] += 1
                n["api_lista_sem_dia"] += pk in sem_dia
                n["api_sem_dia_pode_responder"] += pk in sem_dia and item["pode_responder"]
                recusa = item.get("recusa_declaracao_furo") or {}
                n["api_sem_dia_sem_sinal_sem_data"] += (
                    pk in sem_dia and recusa.get("estado") != "sem_data"
                )
                n["api_tambem_no_html_com_form_hora_sem_dia"] += pk in html_afetados

    return {"por_status": totais, "colaboradores": pessoas}


if __name__ == "__main__":
    logging.disable(logging.CRITICAL)
    try:
        print(json.dumps(medir(), ensure_ascii=False, sort_keys=True, indent=2))
    except Exception as exc:
        print("sonda interrompida: " + type(exc).__name__, file=sys.stderr)
        sys.exit(1)
```

## 2. Mapa curto

- **Emissão → chamado.** O emissor grava módulo e contexto, e `ChamadoColaborador.abrir` pode ligar a célula a partir do dia forte. Na leitura, `dia_do_fato` tenta célula, data de catálogo ou `data_turno`, batida identificada, disputa de origem e, por último, os carimbos legados do contexto. `criado_em` serve à janela da lista. `app/ponto/management/commands/detectar_ausencias.py:703`, `app/chamados/models.py:1025`, `app/chamados/models.py:1291`, `app/chamados/juizes.py:59`, `app/chamados/juizes.py:90`, `app/chamados/juizes.py:148`, `app/chamados/services/janela_colab.py:67`
- **Chamado → porta e projeção → tela.** As duas portas leem o juiz do dia. O lote já devolve `dia_por_chamado` inclusive com `None`. Fio e API descartam esse `None` antes da projeção por marco, que também devolve `[]` quando chamada isoladamente. A lista vazia perde a distinção entre dia ausente, sem ata e dia sem faltantes. Esse é o ponto em que a recusa deixa de chegar à tela. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:489`, `app/chamados/services/declaracao_texto.py:599`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`
- **Padrão.** Juiz único para o dia e para a recusa, evitando a derivação paralela. A casca consome o resultado e aplica L4, “botão só existe se age”. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:26`, `app/docs/LEIS-UI.md:39`

## 3. Censo fechado da fatia proposta

O censo cobre os acessos diretos de produção na árvore entregue. `recusa_declaracao_furo` é o nome proposto para o dado de apresentação. Os consumidores dos binários nativos ficam [nao verificado]. `app/api/views.py:1043`, `app/api/views.py:1147`

| Campo ou função | Quem produz ou escreve | Quem lê ou chama |
|---|---|---|
| Resultado `sem_data` das duas portas | `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:308` | POST em `app/chamados/views.py:1066` e `app/chamados/views.py:1090`. O JS lê o erro em `app/templates/chamados/meu_atendimento.html:415` e `app/templates/chamados/meu_atendimento.html:443`. |
| `dia_por_chamado` do lote | `app/chamados/services/declaracao_texto.py:583`, `app/chamados/services/declaracao_texto.py:599` | `app/chamados/services/fio.py:624`, `app/api/views.py:1061`. A cura consumiria o valor também quando for `None`. |
| `montar_chamados_fio` | `app/chamados/services/fio.py:448` | Meu Atendimento `app/chamados/views.py:570`, fio gestor `app/chamados/views.py:678`, modal completo `app/chamados/views.py:890`, modal parcial `app/chamados/services/fio.py:704`. |
| `api_chamados_v2` | `app/api/views.py:955` | Rota `app/api/urls.py:73`. Há teste do contrato O318 em `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235`. |
| `recusa_declaracao_furo` proposto | A decisão sairia da guarda compartilhada em `app/chamados/services/declaracao_texto.py:200`. Os dois pontos de projeção seriam `app/chamados/services/fio.py:624` e `app/api/views.py:1061`, com serialização em `app/api/views.py:1147`. | O partial leria a mensagem em `app/templates/chamados/partials/_card_atendimento.html:222`. Os incluidores são `app/templates/chamados/meu_atendimento.html:127` e `app/templates/chamados/meu_atendimento.html:144`. |

A fatia trabalha com um dado transitório. Os campos persistidos `contexto_json`, `celula`, `modulo_origem`, `status_local` e `ticket_id_glpi` ficam fora da edição proposta. O resultado de `sem_data` também fica fora de `pode_responder`, que atende ao contrato geral do chamado na API. `app/chamados/models.py:52`, `app/chamados/models.py:59`, `app/api/views.py:966`, `app/api/views.py:1123`

## 4. Desenho na origem e REDs

Extrair em `declaracao_texto.py` o retorno antecipado comum das duas portas. A guarda recebe o dia já resolvido e devolve a recusa existente para `None`. Fio e API usam essa guarda com o valor do lote **antes** do `continue`. O partial ganha um ramo para exibir `msg` sem os dois formulários, dentro das guardas atuais de status, GLPI, furo e pergunta viva. `validada_sem_registro` mantém a frase própria do O318. A revalidação da hora sob trava continua no ponto atual. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:359`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`, `app/templates/chamados/partials/_card_atendimento.html:213`

| Caso proposto | Fixture e asserto | Mutante que deve morrer |
|---|---|---|
| `test_RED_sem_dia_exibe_recusa_e_retira_os_dois_formularios` | Furo `aberto` da janela, sem GLPI, sem pergunta viva e sem nenhum degrau de data. Fazer os dois POSTs válidos como dono, com toque na hora. Ambos dão `400/sem_data` com a mesma frase. Renderizar pelo fio e exigir a frase e ausência de `form-declara-hora` e `form-escape`. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:97`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`, `app/chamados/views.py:1042` | Manter o `continue` antes da recusa, mostrar só um aviso com formulário ou esconder só a hora. |
| `test_RED_api_v2_publica_a_recusa_da_porta` | Mesmo chamado no GET autenticado, com um segundo furo datado. Exigir que os dois IDs cheguem, que só o primeiro carregue o mesmo `estado` e `msg` do POST e que seu `pode_responder` continue verdadeiro. `app/api/views.py:994`, `app/api/views.py:1061`, `app/api/views.py:1123` | Curar apenas HTML, retirar o chamado da lista ou derrubar `pode_responder` como atalho. |
| `test_MORDE_sem_data_turno_com_dia_derivavel_mantem_formulario` | Furo sem a chave `data_turno`, com uma célula ligada e marco gravável. Repetir com o último degrau válido em `entrada_timestamp`. Exigir dia real, ausência da recusa no card e formulário presente. `app/chamados/juizes.py:102`, `app/chamados/juizes.py:148`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:64` | Testar ausência da chave JSON ou de `celula_id` na casca. |
| `test_MORDE_dia_sem_ata_ou_sem_faltantes_nao_vira_sem_data` | Dias deriváveis com `sem_celula` e com projeção vazia por falta de marcos. Exigir ausência da nova recusa. No primeiro, manter o formulário e o retorno `indeterminado`. No segundo, preservar o comportamento coberto pelo O318. `app/chamados/services/declaracao_texto.py:348`, `app/chamados/services/declaracao_texto.py:523`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:180` | Tratar `[]` como ausência de dia ou ligar o sinal de falta de ata durante a leitura. |
| `test_MORDE_pergunta_viva_e_carimbo_conservam_as_acoes_proprias` | Para a pergunta viva, usar disputa de outro chamado do mesmo colaborador com destino no card sem dia. Exigir o formulário da pergunta e ausência de declaração genérica. Para o carimbo, usar o caso de marco validado sem registro e o dia misto, e exigir respectivamente a frase O318 e o formulário do marco ainda gravável. `app/chamados/services/fio.py:493`, `app/chamados/services/fio.py:539`, `app/templates/chamados/partials/_card_atendimento.html:78`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:108`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:165` | Pôr a recusa acima da pergunta viva, reutilizar a frase do carimbo ou esconder o dia misto inteiro. |

Contraexemplos de borda para o primeiro RED: repetir com `em_analise`, que tem o mesmo formulário. Em `registrado` e em card com GLPI, exigir ausência do formulário e do novo aviso da declaração. Em chamado silenciado ou fora da janela sem pergunta, exigir ausência da lista principal. Em chamado comum, preservar o formulário de texto. REDs e mutantes descritos, execução [nao verificado]. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:61`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:429`

## 5. Arquivos e cruzamento

- **Fatia proposta.** `app/chamados/services/declaracao_texto.py:190` para a recusa comum, `app/chamados/services/fio.py:624` e `app/api/views.py:1061` para a projeção, `app/templates/chamados/partials/_card_atendimento.html:222` para a renderização e `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201` p

[truncado em 20000 de 21492 caracteres]

## 13/12 03:37 · sessao 92b6c9c8ba4e · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certifica o RED-CERTO e opus verifica | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:186

Os seis casos entraram em Git real. Os quatro commits temporários usam os mesmos segundos de autoria e committer, derivados de instantes literais com offset `-03:00`. `julga` ficou intacta e a chamada viva faz uma leitura do relógio. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51`, `:152`, `:172`, `:186`, `:216`, `:286`

| Mutante executado em memória | Caso que deu RED |
|---|---|
| Aceitar avanço de pelo menos uma hora no mesmo dia | `futuro longo no mesmo dia` aceitou `16:3x`, 115 min à frente. `bin/tests/test_hora_da_secao_nao_e_futura.sh:189` |
| Acusar passado de mais de uma hora | `passado longo no mesmo dia` acusou `12:3x`, 125 min antes. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` |
| Usar o mês da autoria no título | `futuro na virada do mes` aceitou `01/11`. Isolado, `passado na virada do mes` perdeu o título `31/10` ao tentar montá-lo como 31 de novembro. `bin/tests/test_hora_da_secao_nao_e_futura.sh:190`, `:192` |
| Trocar o fuso do juiz para UTC | `futuro longo no mesmo dia` aceitou `16:3x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33`, `:189` |
| Pular rascunhos legados | `rascunho legado pontual` contou um título em vez de dois. Isolado, `rascunho legado futuro` perdeu a acusação de `14:4x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:217`, `:221` |

Os mutantes de l7b/l7c descritos nos anexos também caíram. Usar a hora da autoria inverteu os vereditos de `13:36` e `15:34` nas três formas e nos dois dias. Limitar o blame à linha 10282 falhou no primeiro caso curto. Recortar até 10282 em relatos longos deixou um julgável e perdeu a acusação da linha 10389. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188`, `:229`, `:238`

O RELATO saiu `rc=0`, com **2 julgáveis e 0 futuros**, em **11,193 s** com a árvore gravável e **14,141 s** com escrita na árvore bloqueada por Landlock e uma pasta temporária isolada. O kernel recusou o namespace do `bwrap`. O `git status --porcelain` foi idêntico antes e depois da execução gravável, com apenas o selo modificado. Nenhum arquivo de prova ficou na cópia. `app/docs/RELATO.md:10282`, `:10389`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:18`, `:286`

## 13/12 03:34 · sessao 26ba37059c26 · - · - · origem=Ronald (tmux)

- No PWA, o toque fecha a notificação e foca a primeira janela disponível ou abre `/`, que é o dashboard. A URL `/meu-atendimento/` enviada no WebPush é ignorada pelo worker. A rota declarada para o atendimento é `/chamados/meu-atendimento/`. O FCM recebe `tipo='disputa'`, título e corpo, sem URL explícita nesse fluxo. Navegação no APK [nao verificado]. `app/static/sw.js:102-108`, `app/core/urls.py:17,24`, `app/config/urls.py:28`, `app/chamados/urls.py:17`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:73-81`.
- No atendimento web, o chamado visível conserva assunto, status e conversa, mas o questionário depende de `perguntas_disputa` e o formulário de `p.viva`. A aba Pendências exibe «Nenhuma pendência. O sistema não está pedindo nada de você.» apenas quando a lista de chamados está vazia. Um chamado de furo pode oferecer separadamente a declaração de hora. Na API, sem nenhuma pendência do colaborador, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615`, `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229`, `app/templates/chamados/meu_atendimento.html:116-128`, `app/api/views.py:2485-2487,2542-2557`.
- A guarda compartilhada `push_disputa_silenciado` é contextual e cobre a fábrica e o backfill. A cobrança por colaborador recusa zero pendências pelo leitor do app. A rota de recobrança também exige pergunta sem resposta e viva. A porta de repasse pode fechar pelo C7 antes do envio, mas a falta de ata conserva a disputa e ainda alcança o envio se `notificar_repasse` estiver ativo. Nenhuma dessas guardas verifica a pendência nas duas chamadas da varredura. `app/chamados/services/disputa_emissao.py:685-702,1315-1336,1901-1922`, `app/chamados/services/fabrica_da_celula.py:218`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/cobranca.py:45-48,140-157`, `app/chamados/views.py:1438-1456`.
- Para medir, `consulta_do_app` aplica C6 e L-130 e diferencia pendente de histórico. A sonda deve semear `tranca_em_lote` com o ID do usuário de sistema lido por `SELECT`, pois a resolução padrão usa `get_or_create`. O instrumento existente `diff_e3_sombra` já oferece a guarda de SQL e o padrão de semeadura. A fotografia mede pendências atuais e alcance configurado, pois o emissor descarta recibos e o sucesso FCM não inclui ID da disputa. `app/chamados/services/pergunta_no_app.py:45-79,106-118`, `app/chamados/juizes.py:1354-1364,1422-1424`, `app/core/utils.py:17`, `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:85-87`.
- Um retorno não vazio da geração não basta para decidir envio. A função recebe `(p, _criada)` e acrescenta `p` mesmo quando `_criada` é falso. Um teste com pergunta devolvida pela porta e sem pendência real mata o mutante de usar `bool(retorno)`. O padrão aplicável é uma fonte única para pendência, seguindo C6 e L-130. `app/chamados/services/disputa_emissao.py:446-481`, `app/chamados/services/pergunta_no_app.py:70-79,106-118`, `app/docs/PLANO-PADROES.md:44-49`.

## 13/12 03:34 · sessao 698354c660a0 · - · - · origem=Ronald (tmux)

- **API e kernel core:** `api_bater_ponto` registra a saída retroativa sem entrada como motivo `orfao_14h`, mas grava a data em `saida_sem_entrada`. O ramo da segunda entrada registra o mesmo motivo com contexto `entrada_sem_saida`. A pergunta depende de contexto próprio ou de fallback pela grade com `tipo_dia='trabalho'`. Sem isso, a geração retorna vazia e a disputa nova chama o push. O caso retroativo sem escala já tem fixture que confirma a entrada no ramo. Para testar só o `orfao_14h`, fornecer selfie válida. `app/api/views.py:627-651`, `app/api/views.py:738-760`, `app/api/views_core.py:616-640`, `app/api/views_core.py:727-749`, `app/chamados/services/disputa_emissao.py:47-91`, `app/chamados/services/disputa_emissao.py:349-375`, `app/chamados/services/disputa_emissao.py:684-687`, `app/api/tests/test_api_bater_ponto.py:197-232`.

- **PWA e cron da selfie:** PWA chama com `saida_sem_entrada` e dia de turno resolvido. O cron `marcar_foto_ausente_retro --apply` chama com `foto_ausente` e identidade da batida, revarrendo três dias. Uma pergunta canônica já existente em disputa fechada pode ser reutilizada sem nenhum filho na disputa nova. O gerador inclui o retorno mesmo com `_criada=False`. Fixture do cron: rodada cria pergunta datada, admin carimba e fecha, segunda rodada mantém candidata sem foto e reaproveita a canônica na disputa antiga. `app/ponto/services/triagem_batida.py:724-741`, `app/config/crons.py:734`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:45`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:61-74`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:93-103`, `app/chamados/models.py:2910`, `app/chamados/models.py:3305-3310`, `app/chamados/models.py:3543`, `app/chamados/services/disputa_emissao.py:481`, `app/ponto/tests/test_bug126_selfie_invisivel.py:65-78`.

- **Repasse de órfãos:** com ata ausente, o repasse mantém a disputa aberta, acende o aviso e ainda alcança o mesmo push se `notificar_repasse`. Ele fecha e retorna antes do push se `pode_fechar` e não houve abstenção. Os crons `detectar_ausencias`, `processar_alertas_turno` e `processar_alertas_avancados` chegam ao repasse com notificação padrão. A fixture de ausência de ata já confirma disputa aberta com zero perguntas e usa `notificar=False`. `app/chamados/services/disputa_emissao.py:1046`, `app/chamados/services/disputa_emissao.py:1131`, `app/chamados/services/disputa_emissao.py:1219-1222`, `app/chamados/services/disputa_emissao.py:1254-1257`, `app/chamados/services/disputa_emissao.py:1285-1288`, `app/chamados/services/disputa_emissao.py:1315-1335`, `app/ponto/management/commands/detectar_ausencias.py:816`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/config/crons.py:398-400`, `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:51-61`, `app/chamados/tests/test_hx_disputa_muda.py:44-50`.

- **Sinais e silenciamento:** `fabrica_da_celula.perguntar`, quinto chamador de produção de `criar_ou_atualizar_disputa`, só é chamado sob silenciamento. Julgamento do cartório por sinais passa por essa fábrica, assim como o backfill. O silêncio é um `ContextVar`, inclusive para coleta de pushes previstos. Se o envio for agendado para depois do commit, a condição e o coletor precisam ser capturados no contexto do ato. `app/chamados/services/fabrica_da_celula.py:165-174`, `app/chamados/services/fabrica_da_celula.py:218-219`, `app/ponto/services/cartorio.py:1171`, `app/ponto/signals.py:105`, `app/ponto/signals.py:162-192`, `app/chamados/signals.py:230`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/disputa_emissao.py:1901-1922`.

- **Impacto:** a trilha grava origem do nascimento, e os retornos do Web Push e do FCM são descartados. O estoque atual pode medir vazias, sem pendente da própria disputa e sem pendente de todo o colaborador pela `consulta_do_app`. Entrega histórica e toque ficam [nao verificado]. Os sete casos de `batida_fora_escala_grave` no backlog pertencem à medida da disputa vazia, não à medida de push entregue. `app/chamados/services/disputa_emissao.py:608-615`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/services/pergunta_no_app.py:70-79`, `app/chamados/services/pergunta_no_app.py:106-118`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:2586`.

## 13/12 03:33 · sessao d133c719a860 · - · - · origem=Ronald (tmux)

- O erro de usar a lista retornada como prova de nascimento é verificável. `gerar_perguntas_disputa` acrescenta a pergunta mesmo com `_criada=False`, e `PerguntaDisputa.abrir` pode devolver uma pergunta de outra disputa. A cura pode transportar separadamente os nascimentos reais das duas etapas, preservar os retornos atuais e cruzar os IDs com `consulta_do_app`, que já determina o que está pendente. `app/chamados/services/disputa_emissao.py:295,449-481,684-702`; `app/chamados/models.py:3305-3320,3529,3541`; `app/chamados/services/pergunta_no_app.py:70-79,106-118`.
- O repasse sem ata é outro caminho para o mesmo texto. O teste existente comprova disputa aberta e zero perguntas com `notificar=False`. Com o default `True`, o ramo sem ata acende o alerta, conserva a disputa e alcança a chamada de push. `detectar_ausencias` chama o repasse pelo default. Na âncora, a conversa é aberta antes de avisar. `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61`; `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1323-1335,1414-1426`; `app/ponto/management/commands/detectar_ausencias.py:804-816`.
- A sonda de estoque pode chamar `consulta_do_app`, `com_webpush` e `canal_de_push`. `disputa_aberta` registra origem/motivos só no nascimento e `pergunta_emitida` só na inserção. O log FCM não correlaciona com ID de disputa e o Web Push retorna contagens que o emissor descarta. Alcance de entrega histórico [nao verificado]. `app/chamados/services/pergunta_no_app.py:70-79`; `app/core/canal.py:12-30`; `app/chamados/services/disputa_emissao.py:608-617,1933-1943`; `app/chamados/models.py:3546-3564`; `app/chamados/fcm_utils.py:85-86`; `app/chamados/push_utils.py:59-61`.
- Single Writer Principle e Fitness Functions sustentam, respectivamente, a decisão no emissor e o teste de comportamento. Ausência de motivo em `auditar_disputas` significa outra coisa e os detalhes incluem nomes. `app/docs/GLOSSARIO.md:12,14-15,26`; `app/docs/PLANO-PADROES.md:61-67`; `app/chamados/management/commands/auditar_disputas.py:172-197,211-224`.
- `app/chamados/models.py` é a interseção nominal documentada entre SAÍDA e ATOMICIDADE. Uma cura confinada a `app/chamados/services/disputa_emissao.py` e seu teste específico evita a coincidência nos arquivos registrados. Diff integral de SAÍDA c36 e do comboio ATOMICIDADE [nao verificado]. `app/docs/RELATO.md:1881,1993,2015,2058,2524-2527,3690,3862`; `app/docs/BACKLOG.md:2659`.
- Fiz uma seleção `sed` de 159 linhas na prova da porta, acima da dieta solicitada. [nao verificado]

## 13/12 03:33 · sessao 894b93690498 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar a cobertura do caso (j), alinhar a leitura do fonte ao censo e repetir a prova pareada | onde: bin/tests/test_leitores_de_chave.sh:94

**Bloqueios**

1. **Leitores perdeu parte da asserção de `materializacao.py`.** A main rejeitava qualquer registro `orfas.[]` nas linhas 177–181, em `producao` ou `lacunas`. A l5b exige a função `_plantio_preenche_furo_na_data` e uma posição da lambda `_h_ok`, hoje nas linhas 468–469. Contraprova por leitura: se o instrumento emitir um `orfas.[].hora` espúrio em `materializacao.py:179` e preservar o restante da saída, a asserção da main acusa e a nova deixa passar. A âncora nova cobre o sítio atual da lambda, mas o veto anterior saiu. `bin/tests/test_leitores_de_chave.sh:66` (main, diff anexado) · `bin/tests/test_leitores_de_chave.sh:92–116` · `app/chamados/services/materializacao.py:175–181,468–469` · `x_pedido.md:25`
2. **Leitores introduziu um falso vermelho para fonte Python com BOM UTF‑8.** O censo abre o fonte com `utf-8-sig`. A sonda nova abre o mesmo arquivo com `utf-8` e entrega o BOM ao `ast.parse`, que rejeita o texto. Confirmei a diferença em memória. Nesse cenário o censo aceita o fonte e o selo cai em (j) pelo código de retorno da sonda, antes de julgar a contaminação. `bin/leitores_de_chave.py:754–764` · `bin/tests/test_leitores_de_chave.sh:94,109–116`

**Três bloqueios anteriores**

- **Placar — curado na causa.** A prova da main nomeia o `sed` de BSO e o `-E` do `/bin/grep`. A candidata autoriza os dois argvs exatos e barra as quatro formas de redireção para arquivos numéricos antes do `eval`. O relato registra as 12 recusas. Continuam as três combinações de lastro e retido, a conferência do `TOTAL`, o argv de dry-run e os dois termos do rótulo. `x_provas.txt:2–9` · `x_entrega.md:7` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:499–500,561–566,588–603,654–666`
- **Consulta por `orfas` — curada na causa.** A main ainda declarava `_orfas_da_ata`, cujo lugar no leitor atual é `sobras_da_ata`. O código explica o `rc=2` por declaração sem sítio. O recorte da prova da main mostra o erro posterior de JSON vazio. A l5b corrige as declarações e volta a exigir `rc=0`, leitor e escritor na consulta por chave, além do `--todas`. O mutante que devolve 1 só nessa consulta cai em (a), conforme o relato. A execução direta da **l5 mutada** deu `124`. O `0` da l5 veio do replay de 26 respostas, portanto o verde integral dessa execução fica [nao verificado]. `bin/leitores_de_chave.py:73–84,684–696,825–829` · `app/escala/services/leitor_celula.py:247–267` · `bin/tests/test_leitores_de_chave.sh:52–82` · `x_provas.txt:24–29` · `x_entrega.md:8`
- **Teto — atendido nas rodadas relatadas.** Em cópia sem escrita, leitores levou 246,54 s e placar 2,24 s. Em raiz gravável, 198,38 s e 3,14 s. Leitores somou 137,84 s de CPU, abaixo do alvo de 150 s. Na l5b, (j) relê a mesma saída de (a), (k) guarda o `rc` da consulta que produziu o JSON, e (f)/(f2) partem do mesmo controle positivo com restauração entre os mutantes. As cópias de (f)/(f2)/(k)/(l) caíram para cinco arquivos e preservam os sítios declarados e as asserções locais. A perda de cobertura que encontrei em (j) está no filtro do resultado. `x_entrega.md:3,13–31` · `x_provas.txt:41–42` · `bin/suite_impacto_host.sh:13` · `bin/tests/test_leitores_de_chave.sh:67–116,137–184,192–221` · `bin/leitores_de_chave.py:65–102`

**Fila**

- Em (f)/(f2), cada mutante exige `rc=2`, diagnóstico exato de parâmetro ou função e stdout vazio. Em (k), exige-se a lacuna `RETURNS` com `rc=0` e a perda da semente. Em (l), segue a fragilidade da main de aceitar o JSON com as duas lacunas sem conferir o `rc` dessa consulta. As saídas individuais dos demais mutantes relatados ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:152–184,208–221` · `x_entrega.md:9`
- As escritas e limpezas explícitas usam temporários. Em leitores, a data só mede duração. O placar já avaliava atribuições e `TOTAL` fora do censo, já podia ignorar uma falha do censo que deixasse a marca `CENSO`, e já lia a data em indicadores fora do `TOTAL`. BSO e escritas por cron têm fallbacks fora das asserções de lastro. O `git status` antes e depois consta no relato. A saída bruta e qualquer efeito em produção ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:35–49,341` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:65–67,594–604,632–656` · `bin/placar_code.sh:197–211,382–384,546–550` · `x_entrega.md:3`

## 13/12 03:33 · sessao af65564a4417 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: fechar D6(b/c), corrigir o registro e completar os REDs antes de construir | onde: app/docs/PROMPTS.md:3618, app/ponto/motor_calculo_v2.py:1757, app/folha/porta_export.py:348

## 1. Os sete bloqueios da v1

| Bloqueio | Reconferência |
|---|---|
| **1. Par único na troca — fechou para C05** | D6(a) tem texto. A L-132 dá **240 em D** para o próprio par `22–02` que contém a troca. A L-085 dá o dia de início da jornada julgada. O corte discutia o destino do **segundo** par. Para C05, a conta é 240 em D e 0 em D+1, com D vindo do juiz. `app/docs/LEIS.md:119,155` · `app/docs/RELATO.md:67` · `x_decidido_c14.txt:3795` |
| **2. Herança C9 entre comuns — aberto** | D6(b) tem fonte para o dia inicial e para a origem do C9. A interrupção da herança nos dois sentidos aparece na cópia e no teste. O literal de `12/12 23:01 (F)` fica [nao verificado]. A redação universal também deixa em aberto C9 × feriado. O corte de feriado manda herdar com vão `<6 h`, e a cópia aplica esse ramo antes da trava C9. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:3674` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2783` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257` · `x_decidido_c14.txt:3796` |
| **3. Alcance do `sim` na dobra C9 — aberto** | D6(c) tem fonte para a dobra pelo ciclo e para tirar dela o indenizado. Os cortes posteriores e específicos exigem **sinal de conferência, zero HE automática e banco preservado durante a retenção**. O V3 exige pendência da cauda também na dobra. Pagar automaticamente durante a retenção contrariaria esses textos. O `sim` liberar **todo o par**, inclusive a base fora da ponta, é comportamento da cópia. Texto com esse alcance [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:2956,3618,3634,3667` · `app/ponto/motor_calculo_v2.py:1650` · `x_decidido_c14.txt:3797` |
| **4. Borda do desconto em C21 — fechou** | A nova fixture tem 361 min brutos dentro da janela e 431 com `sim`. Ambos passam pelo `>360` da régua existente. O resultado passa de 301 para 371, liberando os 70 publicados. `x_contrato_v2.md:76` · `app/ponto/motor_calculo_v2.py:3194` |
| **5. Intermitente em C32 — fechou como controle de escopo** | D6(d) tem corte específico, `intermitente=main`, com 720 trabalhados e 540 noturnos de relógio na figura. O V3 é posterior e fala da cauda que vira, sem nomear o Intermitente. A L-097 remete o regime aos cortes vigentes. Revogação expressa da exceção [nao verificado]. `app/docs/PROMPTS.md:3160,3667` · `app/docs/RELATO.md:6259` · `app/docs/LEIS.md:117` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:217` |
| **6. Partição e publicação — aberto** | D1b resolve a distinção entre base geométrica e HE automática retida. Persistem conflitos em C17, C23 e C35, além do vão sem gozo do Partido e da baixa da ponta depois do `sim`. `x_contrato_v2.md:7,10,43,70,73,79,97` · `app/ponto/motor_calculo_v2.py:1659,1757,3348` |
| **7. Subcasos e controles RED — aberto** | A v2 nomeia os subcasos. Ainda faltam a prova do teto por família e seu alcance na porta em C26, o resultado verificável de C30 em cada etapa do TXT, a pergunta de C36 e duas fixtures que realmente distingam as bordas de C38. `x_contrato_v2.md:82,90,98,99` · `app/folha/porta_export.py:348,605` · `app/folha/views.py:182,234` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:65` · `app/ponto/motor_calculo_v2.py:2759` |

## 2. Contas refeitas

Valores em minutos. `BH` na tabela é contribuição **antes da meta semanal**. O saldo mensal da cópia aplica a meta proporcional e converte para horas. `app/ponto/motor_calculo_v2.py:3857,3880`

| Caso | Conta e resultado da reconferência |
|---|---|
| **C04** | `20–00=240`, `05–09=240`, vão 300. Troca confirmada dá **240/240** em D/D+1. Mesmo vínculo no feriado dá **480/0**. Com `05–10`, dá **540/0**. A cópia testa o feriado antes da troca. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2773` |
| **C06b** | `359+60=419`. No envelope, `478−59=419`, com vizinho separado de 120. Na outra figura, `07–13−15=345` e `07–16−60=480`. Creditar **480 uma vez** exige identificar se o envelope é o registro pago ou se os blocos o compõem. O teste de montagem chega a entregar ambos e não prova sozinho o mensal. `app/ponto/tests/test_par_pelo_turno_he_c16.py:82` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111` |
| **C07** | `07–12=300`, `13–16=180`, total **480**, pausa **60**. `08–10` isolado dá **120**. Fixar qual par o juiz confirmou e cobrar contador `+0` na confirmação idêntica e `+1` na troca efetiva. A injeção do selo localizado é `07–13` com pausa 15, distinta da injeção escrita em C07. `x_contrato_v2.md:61` · `app/docs/LEIS.md:158` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111` · `app/ponto/motor_calculo_v2.py:759` |
| **C12** | O controle `15–16` dá **60**; a luz isolada deixa o dia aberto. Na figura `19/23/06:50/07`, cobrar `23S` como `Si` nas variantes com vizinha aceita e recusada por colisão. O selo localizado cobre a vizinha às 06:50. Total fechado e resultado da variante com colisão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215` · `app/ponto/turnos.py:1852,1918,1951` |
| **C16** | Envelope **800**. Duas pausas dão `B=720−60=660`, `G=80−20=60`, `T=720`, `R=0`. Só a de 20 dá `B720/T780/G60/R0`. P1 fecha nos dois. O RED de autorização precisa manter T e conferir o consumo da mesma ponta. `app/ponto/motor_calculo_v2.py:3183` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:46` |
| **C21** | `431=60+301+60+10`. Sem decisão, `T301/R70/G70`; com `sim`, `431−60=371`. A diferença em T é 70. Fixar também o previsto e a rubrica esperada para provar P3 até a HE. `x_contrato_v2.md:76` · `app/ponto/motor_calculo_v2.py:2062,3194` |
| **C23** | `690−60=630 T`. Dentro do marco, `420−60=360`; depois, `240`; antes, `30`. **D1/P1/P3 não fecham juntos.** Se os 30 forem recorte, T600. Se entrarem na base, B390 e sobra G240 pela partição. Para publicar T630 e G270, os 30 anteriores precisam constar como trabalhados e elegíveis à ponta. Com a leitura de D6(c), `sim` dá HE100 630, BH0 e G0, liberando **360 além da ponta**. Alcance escrito do `sim` [nao verificado]. `x_contrato_v2.md:7,43,79` · `app/ponto/motor_calculo_v2.py:1650,2015,3187` |
| **C25** | `540+300=840 T`. Com os 60 indenizados já julgados e sob a leitura de dobra integral, `HE100=840−60=780` e `BH=840−780−60=0`. Na cópia, a compensação do indenizado fica no ramo comum. O C9 entra com T840 e sai com HE780, deixando **60** no cálculo antes da meta. `app/docs/PROMPTS.md:2956` · `app/ponto/motor_calculo_v2.py:3760,3777,3870` |
| **C26** | Comercial `250+360=610`, previsto `720−60=660`, limite de jornada aplicável 480, então **130 HE**. No negativo, comum `20/0` e C9 `80/100` devem acusar **20**. A cópia compara `100` pagos com teto agregado `100` e deixa passar. Há selo de **240 HE semanal**. Tetos do Partido em minutos legais e da folga-feriado precisam de gabaritos com a rubrica e a unidade explícitas. `app/ponto/tests/test_ramo2b_c2u_escopo.py:61` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168` · `app/folha/porta_export.py:348,605` |
| **C27** | Curto `255−60=195`; longo `765−245=520`, com `245=60+185`. IDs distintos preservam as duas respostas candidatas. P7 impede creditar os dois sobrepostos. Lista vazia dá pausa zero; chave ausente dá `não sei`. A cópia ainda permite empréstimo pela entrada e guarda por ela o vão do Partido. `app/ponto/tests/test_par_pelo_turno_he_c18.py:173` · `app/ponto/motor_calculo_v2.py:2679,2853` |
| **C28** | `22:00→23:00+1=1.500 T`. Sem prorrogação, `120+300+60=480` noturnos de relógio. Com prorrogação, a união dá **1.500**, e a soma atual dá **1.560**, violando P2. Com fator `8/7`, os legais são `3.840/7` e `12.000/7`, respectivamente. `app/ponto/motor_calculo_v2.py:100,169,1171` · `app/docs/LEIS.md:85` |
| **C29** | Motor `420−60=360 T`, devido 90, desconto 60, `90−60=30` indenizados. No caminho legado em que a sombra testa `360>360`, a indenização é 0. A cópia também tem alimentação que injeta os 30 do motor na sombra. O número da `main` exata fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2148,3194` · `app/ponto/calculador/alimentacao.py:619` · `app/ponto/calculador/regras.py:859` |
| **C30** | `08–09=60` preservados no par, **0 atribuídos a dia**. Precisa publicar `não sei` sem criar novo veredito de falta/DSR. Nas falhas de previsto e de decisão, cobrar a presença no lote, no fechamento e na foto candidata à exportação. Linha física no TXT depende da liberação existente e de evento exportável. O `continue` atual pode tirar o colaborador da apuração. `app/ponto/motor_calculo_v2.py:2750,2993,3016` · `app/ponto/services/fechamento.py:1544` · `app/folha/views.py:182,234` · `app/folha/export.py:831` |
| **C31** | `240+990+360=1.590`. Vãos **240 e 270**. Na atribuição escrita, competências 10/11 recebem **240/1.350**. Se todos herdarem, **1.590/0**. A aritmética fecha. A autoridade do isolamento bilateral continua no bloqueio 2. `x_decidido_c14.txt:3796` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257` · `app/ponto/motor_calculo_v2.py:2783` |
| **C32** | `750=720+30`; o controle da cópia confirma **T720/R30/N540 de relógio**. `app/ponto/tests/test_par_pelo_turno_he_c14.py:217` |
| **C33** | `29,5 s→0` por ponta, então **0+0=0**. Agregar os segundos antes daria `59 s→1`. Falta provar que a autorização consome a publicação inteira, pois o ramo C9 ainda acumula a duração líquida antes de pagar. `app/ponto/janela_he.py:192` · `app/ponto/motor_calculo_v2.py:1662,1677` |
| **C34 / C35** | C34 `270=240+30`, **T240/R30**. C35, sem `sim`, **T480**, campo `minutos_fora_janela` **120 brutos**, riscado e G **60 líquidos**. Com `sim`, `600−60=540 T`. D1 põe os 60 da pausa dentro do recorte bruto quando ela ficou fora do trecho descontado. O contrato precisa dizer quais leitores recebem 120 e quais recebem 60. `app/ponto/tests/test_par_pelo_turno_he_c14.py:167` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61` |
| **C36** | `06:59:10→19:01:18=722 min 08 s`; `18:48:36→06:51:30=722 min 54 s`. Os selos localizados conferem envelope, desconto zero e ausência de anomalia no resultado do motor. A pergunta correspondente nessas duas fixtures fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:65` · `app/docs/LEIS.md:82,122,158` |
| **C37 / C38** | C37 **T480** nas duas versões. Comp. 11, `480−120=360 HE`, sendo 120 HE50 e 240 HE100. Comp. 10, `2×(240−120)=240 HE50`. C38 tem `<=360` no geral e `<360` no preferencial de feriado. Em 360 o especial falha e o geral ainda pode herdar. Fixar 359:59, 360:00 e 360:01 com uma variante que isole o especial e outra que exercite o geral. `app/docs/PROMPTS.md:3481,3840` · `app/ponto/tests/test_he_12x36_por_jornada.py:201` · `app/ponto/tests/test_ramo2_heranca_vao.py:387` · `app/ponto/motor_calculo_v2.py:2759` |

**C17 continua sendo o contraexemplo mínimo.** Bloqueado, o envelope tem 540, a pausa julgada tem 60, o desconto publicado é 0 e T é 0. Com os papéis de D1, os 540 ficam em recorte. Para chegar a G480, a cópia guarda a medida liberável antes de zerar o desconto. O contrato precisa representar essa medida. No Partido há outra exclusão: `540−10=530 T` com vão sem gozo e desconto de pausa zero. A ponta é 290. Classificar os 10 como recorte elegível produziria 300. `x_contrato_v2.md:7,10,43,73` · `app/ponto/motor_calculo_v2.py:1659,1757,3348` · `app/ponto/tests/test_par_pelo_turno_p1.py:521`

## 3. O que falta publicar

**D1 e D1b são insuficientes para a seção 2.** Um escritor pode fazer as projeções usando as réguas existentes, desde que a publicação transporte os dados abaixo. `x_contrato_v2.md:7,10,28` · `app/ponto/motor_calculo_v2.py:1637,2056,3183`

- **Identidade, atribuição e cobertura.** IDs das duas marcas, dia julgado ou ausência de resposta, vínculo aplicável, relação entre envelope e blocos e estado de cada consulta. Distinguir zero confirmado, consulta vazia, consulta ausente e falha. Falta e DSR precisam consumir a cobertura confirmada do dia e da semana. `app/ponto/adaptador_motor.py:72` · `app/ponto/motor_calculo_v2.py:1443,1614,2664,2933,2993,3888`
- **Medidas da janela e decisão.** Segundos por trecho, pausa julgada e descontos efetivos, exclusão por vão sem gozo, recorte bruto e líquido, identidade de cada ponta e inteiro publicado. Guardar a ponta que fundamentou a decisão e a pendência ainda ativa, inclusive a ciência da recusa. Isso dá sentido a G0 após `sim` mesmo com cauda trabalhada. `app/ponto/motor_calculo_v2.py:1637,1686,2015,2056,3348` · `app/ponto/janela_he.py:192`
- **Noturno e banco.** Publicar o resultado da união noturna com a régua aplicável, em relógio e legal. Publicar HE paga, a parcela **efetivamente retirada da dobra de cada par** e a contribuição ao banco antes da meta. A seção 2 atribui o indenizado ao mesmo par, mas a dobra vigente transfere sobra entre pares. Na figura documentada, bases `(320,240)` viram HE `(300,240)` por 20 de indenizado do **segundo** par abatidos do **primeiro**. Também é preciso distinguir a base de HE de 235 da contribuição de 244 do C01. `app/docs/LEIS.md:85` · `app/docs/RELATO.md:110,5750` · `app/ponto/motor_calculo_v2.py:824,1171,3870`
- **Rubrica paga e limite verificável.** Publicar por família, unidade e horizonte, com limite derivado dos insumos julgados. O mutante que infla pagamento e teto juntos exige prova independente. O TXT é montado e registrado depois da avaliação. C26 exige mudar a testemunha atual, que soma margem C9 ao teto comum. O 0115 nomeia classificação e montagem no literal fornecido. O corte posterior 0740 proíbe mudar “a porta do export”. A autorização para alterar `medir` sob esse corte fica [nao verificado]. `x_contrato_v2.md:37,82` · `app/docs/PROMPTS.md:3717,3727` · `app/folha/porta_export.py:319,605` · `app/folha/views.py:234`
- **Detalhe operacional do oráculo.** Entregar as publicações ao detalhe. Hoje a alimentação reconstrói segmentos e base e a regra relê o noturno. Preservar a via independente de ensaio e o controle de intervalo de C29. `app/ponto/calculador/alimentacao.py:42,144,528,612` · `app/ponto/calculador/regras.py:749,790` · `app/ponto/calculador/periodo.py:537`

## 4. Ordem de construção

O passo 0 é fechar os quatro bloqueios acima. Depois, cada passo abaixo é um corte executável, com migração do escritor e de seus consumidores no mesmo commit. As funções citadas usam as linhas atuais. Os verdes são metas de cada entrega, com execução [nao verificado]. `app/docs/LEIS.md:138,139` · `x_contrato_v2.md:106`

| Passo | Funções que mudam, retiradas e casos-alvo |
|---|---|
| **1. Dia na troca de vínculo** | `fechamento.apurar_por_fatia:167` e `MotorBase.calcular_mes:2581` passam a transportar e ler as confirmações existentes do juiz para a troca. Sai a precedência do feriado sobre a troca confirmada. **C04/C05**, com controle **C38**. `app/ponto/services/fechamento.py:155,350` · `app/ponto/motor_calculo_v2.py:2773` |
| **2. Identidade e crédito único** | `periodos_de_turnos:37`, `_periodos_via_autoridade:600`, `_periodos_pelo_marco:621`, `_turnos_do_juiz:1052` e `calcular_mes:2581` transportam IDs, aceite e partes do par. Migram `_dia_do_turno_do_par:1118` e `_janela_do_dia:1792`. Saem as chaves de reserva por entrada e a deduplicação por instante. **C06/C06b/C07/C09/C11/C12/C20/C27/C31/C36**, após fechar D6(b). `app/ponto/adaptador_motor.py:37` · `app/ponto/motor_calculo_v2.py:600,621,1052,1118,1792,2853,2936` |
| **3. Escrita da partição, aberto e bloqueado** | Migrar `_entrada_efetiva:1919`, `_saida_efetiva:1960`, `_janela_do_par:2015`, os `calcular_periodo` em `3170/3332/3641` e os delegadores em `3968/3982`. `_dia_sem_previsto_fora_da_janela:1696` e `calcular_mes:2581` consomem a mesma publicação. Saem `_gravar_base_da_he:2095` e as remedições do aberto e de `trabalho_liquido` em `_publicar_pontas_e_recortes:2056`. **C08/C10/C14–C17/C21/C22/C29/C32/C34/C35**. `app/ponto/motor_calculo_v2.py:1696,1919,1960,2015,2056,2095,2950,3170,3332,3641,3968,3982` |
| **4. Rubricas, noturno e banco** | Migrar `minutos_noturnos:100`, `_escrever_noturnas:1182`, `_aplicar_he_noturna:1195`, `_reter_he_do_c9:1637`, `_escrever_dobra_do_dia:2102`, faixas 12×36 `3266/3283/3300` e mensais Partido/Comercial `3372/3737`. Saem a remedição de ponta C9 e a reconstrução de duração da rubrica onde seus trechos já estão publicados. **C01–C03/C13/C23–C25/C28/C33/C37**, após fechar D6(c). `app/ponto/motor_calculo_v2.py:100,1182,1195,1637,2102,3266,3283,3300,3372,3737` |
| **5. Publicar com veredito ausente** | Migrar `_previsto_do_dia:1443`, `_carregar_decisoes_he:1614`, os mensais Base/Comercial, `apurar_por_fatia:167`, `recalcular_fechamento_mes:638` e `dia_pago.lavrar:167`. Saem o descarte do par sem dia e a queda da linha por essas falhas de consulta. **C30(a/b/c)** até a foto do TXT, com o dia já lavrado como controle. `app/ponto/motor_calculo_v2.py:1443,1614,2750,2993,3888` · `app/ponto/services/fechamento.py:167,638,1544` · `app/ponto/services/dia_pago.py:167` |
| **6. Leitores, testemunha e retirada final** | Migrar `pendencias_dos_pares_por_dia:197`, `recortes_da_janela_por_dia:213`, `espelho.montar_dias:462`, `alimentacao.segmentos_do_motor:42`, `rubricas_por_dia:428` e `regras.do_dia:689`. Se o alcance escrito permitir, `medir:383` e `he_acima_do_teto_por_dia:319` passam a comparar rubrica e limite publicados por família. Saem a ocorrência paralela do bloqueado, a remedição operacional do oráculo e `_trabalhado_da_base_da_he:307` junto com a migração dos últimos leitores. **C18/C19/C26**, C30 na rota e P4/P5 em todos os leitores. `app/ponto/janela_he.py:197,213` · `app/ponto/services/espelho.py:462` · `app/ponto/calculador/alimentacao.py:42,428` · `app/ponto/calculador/regras.py:689` · `app/ponto/calculador/periodo.py:764` · `app/ponto/motor_calculo_v2.py:307` · `app/folha/porta_export.py:319,383` |

**Em duas horas, cabe um passo de construção**, como estimativa [nao verificado], depois do passo 0. Cortaria após **C04/C05 e o controle C38** no recorte, antes de mudar identidade e formato do período. A verificação da obra inteira contra a `main`, mutantes, DIFF de impacto e opus final ficam no portão do contrato. `app/ponto/motor_calculo_v2.py:2759` · `x_contrato_v2.md:3,106`

A conferência foi estática e em leitura. Houve sobreposição em alguns recortes e uma janela auxiliar passou de 120 linhas. Hash Git, árvore exata da `main`, testes executados, banco, logs e emissão real do TXT ficam [nao verificado]. [nao verificado]

## 13/12 03:32 · sessao 364cafe126f8 · - · - · origem=Ronald (tmux)

**Bloqueio de desenho.** D1 e D1b ainda não sustentam os gabaritos de C17, C23 e do vão sem gozo que C27 precisa preservar. C35 exige identificar qual medida de recorte será publicada. `x_contrato_v2.md:8–14,32–43,70,76,82–83,96` · `app/ponto/motor_calculo_v2.py:1757–1783,3347–3360` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74`

- **C17.** O bloqueio põe T e desconto em 0. D1 então classifica os 540 minutos como recorte e P3 produz G540. O gabarito é G480 porque a régua de liberação exclui os 60 da pausa julgada. A cópia mede o liberável antes de zerar o desconto. `app/ponto/motor_calculo_v2.py:1757–1783`
- **C23.** `690−60=630 T`, `420−60=360` dentro dos marcos, `30+240=270 G`. O C9 conta os 30 antes do marco em T. D1 obriga a pô-los na base, se forem trabalhados, ou em recorte, caso em que T cai a 600. Com os 30 na base e cauda 240, P3 produz G240. A exceção de dobra de D6(c) cobre a diferença pós-`sim` entre G270 e HE100 630. Falta representar o trecho trabalhado antes do marco com elegibilidade para Gestão. `app/ponto/motor_calculo_v2.py:1645–1669,3650–3685` · `x_decidido_c14.txt:3797`
- **Partido.** A cópia tem par 20–05 com envelope 540, vão abaixo do piso de 10, pausa gozada e desconto iguais a 0, T530 e G/HE autorizado 290. D1 só pode pôr os 10 em recorte, que P3 somaria à ponta, ou em pausa, que contrariaria a separação de desconto do intervalo. É preciso registrar a exclusão neutra e deixar o juiz existente nomear o vão. `app/ponto/tests/test_par_pelo_turno_p1.py:521–547` · `app/ponto/tests/test_par_pelo_turno_p25.py:51–70` · `app/ponto/turnos.py:488–512`
- **C35.** Cópia T480 sem `sim`, T540 com `sim`, `minutos_fora_janela` bruto 120 e G/riscado líquidos 60. D1 pode representar 120 como recorte com pausa descontada 0 enquanto o dia está recortado, mas isso requer publicação independente dos 60 liberáveis e distinção entre o recorte bruto e o riscado. A autorização também exige separar a medida da ponta do estado ativo ou consumido, inclusive em C16 e C33. `app/ponto/tests/test_par_pelo_turno_he_c18.py:46–74` · `app/ponto/janela_he.py:192–237` · `app/ponto/motor_calculo_v2.py:1663–1680`

**Contas e controles.**

| Caso | Recontagem |
|---|---|
| C04 | Troca confirmada `240/240`; mesmo vínculo e vão 300, `240+240=480` ou `240+300=540` em D. A cópia testa feriado antes da troca. `app/ponto/motor_calculo_v2.py:2759–2789` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:244–255` |
| C06b | Envelope `478−59=419`, por `359+60`; vizinho 120. Exigir dois caminhos e `480` uma vez na injeção envelope+blocos. A injeção 345 é `07–13−15`, e o selo atual permite os dois candidatos no montador quando o par do juiz pertence a outra data. `app/ponto/tests/test_par_pelo_turno_he_c16.py:82–110` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111–137` |
| C07 | `07–12 + 13–16=480`, pausa 60, envelope 540. O fragmento 08–10 vale 120 se escolhido. Fixar resposta do juiz e testar contador `+0` na confirmação e `+1` na substituição. A fixture atual usa 07–13, não 08–10. `app/ponto/tests/test_par_pelo_turno_he_c14.py:111–137` |
| C12 | `15–16=60` duas vezes, dia aberto. A figura 19/23/06:50/07 cobra Si com vizinha aceita e em colisão, conservando a marca interna pré-veto. O teste atual só fornece vizinha 06:50 sem colisão. Total fechado da segunda figura [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18–40` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215–222` · `app/ponto/turnos.py:1852–1856,1918–1925,1947–1954` |
| C16 | Envelope 800, base `720−60=660`, cauda `80−20=60`, T720, R0; só a segunda pausa B720/T780/G60. `app/ponto/motor_calculo_v2.py:3183–3208` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:46–59` |
| C21 | `431=60+301+60+10`; sem decisão B/T301, R/G70; autorizado T371, liberação 70. Brutos da régua `361` e `431`, ambos acima de 360. Fixar previsto e rubrica para também testar HE. `app/ponto/motor_calculo_v2.py:2062–2078,3189–3205` |
| C25 | T840, HE100 `840−60=780`, BH `840−780−60=0` antes da meta. A cópia deixa 60: o abatimento por dobra exclui C9 e o saldo soma T do C9. `app/docs/PROMPTS.md:2956` · `app/ponto/motor_calculo_v2.py:1650–1654,3759–3790,3870–3879` |
| C26 | `250+360=610`, previsto `720−60=660`, limite comercial 480 da figura, HE130. Negativo passa na cópia pois soma 20 comum +80 C9 e compara ao limite agregado 100; as rubricas exigem limites independentes. Folga-feriado de `periodos_ft` nem chega hoje a essa testemunha. Partido legal, semanal 240 e folga-feriado requerem valores/insumos de fixture; mutante pago+teto exige testemunha a partir de insumos julgados. `app/ponto/tests/test_ramo2b_c2u_escopo.py:61–71` · `app/folha/porta_export.py:347–379,605–609` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168–182` |
| C27 | Candidato curto `255−60=195`, longo `765−245=520`, com `245=60+185`. Publicar 60 e 245 como pausas dos candidatos, sem crédito sobreposto. Vazio zero, chave ausente `não sei`; falta especificar os IDs e um vão do Partido mensurável. `app/ponto/tests/test_par_pelo_turno_he_c18.py:173–211` · `app/ponto/motor_calculo_v2.py:2664–2683` |
| C28 | `1500 T`; janela normal `120+300+60=480 N`; prorrogada, união 1500, enquanto a soma da cópia pode dar 1560. Legais com fator `8/7`, se aplicável, `3840/7` e `12000/7`. `app/docs/LEIS.md:85` · `app/ponto/motor_calculo_v2.py:100–136,169–214,1157–1193` |
| C29 | T360, devido90, desconto60 e indenizada30. A via de sombra sem publicação obtém 0 se `_trab_he=360`, pois `360>360` é falso; cópia injeta `intra_publicada` e obtém 30. Valor da árvore exata da `main` [nao verificado]. `app/ponto/motor_calculo_v2.py:3189–3204` · `app/ponto/calculador/alimentacao.py:619–629` · `app/ponto/calculador/regras.py:859–870` |
| C30 | Par de 60, nenhum crédito em dia e rótulo `não sei`; cópia o descarta depois da anomalia. Falha de previsto e de decisão devem manter o colaborador no conjunto que a porta classifica, inclusive linha para o colaborador elegível; falta e DSR não podem sair de ausência de autoridade. `app/ponto/motor_calculo_v2.py:2746–2756,2993–3035` · `app/ponto/services/fechamento.py:1544–1552` · `app/folha/views.py:182–188,226–237` |
| C31 | `240/990/360`, vãos `240/270`, competências `240/1350` contra `1590/0` na herança integral. Selo da cópia usa outras datas. Literal do item F [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:257–273` · `app/ponto/motor_calculo_v2.py:2788` · `x_decidido_c14.txt:3796` |
| C32 | Envelope `750=720+30`, controle da cópia T720/R30/N540. `app/ponto/tests/test_par_pelo_turno_he_c14.py:217–224` |
| C33 | `29,5 s→0` por ponta, `59 s→1` em agregado. Exigir também autorização pelo inteiro de cada ponta, porque o C9 atual acumula duração fracionária autorizada. `app/ponto/janela_he.py:192–205` · `app/ponto/motor_calculo_v2.py:1663–1680` |
| C34 | T240/R30 pelo controle da cópia. `app/ponto/tests/test_par_pelo_turno_he_c14.py:167–173` |
| C36 | `06:59:10→19:01:18=722m08s`; `18:48:36→06:51:30=722m54s`. O selo confere envelope e T, não a pergunta nessas figuras. `app/ponto/tests/test_par_pelo_turno_he_c16.py:42–66` · `app/docs/LEIS.md:82,122,158` |
| C37 | T480 em ambas as versões. Comp. 11 `120 HE50+240 HE100=360`; comp. 10 `2×120 HE50=240`. Fixar dia julgado, previsto e cortes conforme o selo. `app/ponto/tests/test_he_12x36_por_jornada.py:201–210` · `app/docs/PROMPTS.md:3839–3840` |
| C38 | Janela geral aceita `<=360` e ramo feriado especial usa `<360`. Aos 360 o ramo geral ainda pode herdar. Para distinguir os dois, explicitar a guarda que impede herança geral e testar `359:59/360:00/360:01`. `app/ponto/motor_calculo_v2.py:2759–2789` · `app/docs/PROMPTS.md:3481,3497` |

## 13/12 03:31 · sessao fba3523f974f · - · - · origem=Ronald (tmux)

**D1/D1b ainda não bastam para publicar a seção 2.** Faltam estes dados e definições no registro:

- Identidade e elegibilidade por ponta, trecho e rubrica. G histórico publicado e G ainda pendente são medidas distintas depois do `sim`. É preciso ligar os minutos inteiros arredondados por ponta à decisão e preservar os segundos da partição. O Partido também tem vão sem gozo que sai de T sem virar pausa julgada nem recorte elegível. No bloqueado de C17, P1 e desconto zero produzem R geométrico 540, enquanto G líquido é 480. Em C35 o campo bruto da cópia preserva 120, enquanto a projeção do recorte líquido dá 60. `app/ponto/motor_calculo_v2.py:1637–1694,1757–1783,2056–2081,3332–3360` · `app/ponto/janela_he.py:192–237` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74,113–133`
- Regra noturna aplicada, interseção em união e minutos de relógio e legais, inclusive a incidência das rubricas. A alimentação ainda reconstrói T e B, e o oráculo recebe N pronto apenas no C9. Migrar a projeção com as publicações e preservar a releitura independente da sombra para o controle C29. `app/ponto/calculador/alimentacao.py:144–184,528–555,612–631` · `app/ponto/calculador/regras.py:689–758,790–792` · `app/ponto/calculador/periodo.py:537,764`
- Minutos efetivamente abatidos da dobra, alocados aos pares consumidos pela regra do dia, além de HE paga e escopo/base da meta semanal. A indenização de um par pode reduzir HE no outro. O caso registrado tem bases 320 e 240, indenização 20 no segundo e HE 300 e 240. A expressão “indenizado do mesmo par” imputaria o abatimento ao par errado. No C25, a cópia inclui T do C9 e seus 780 pagos, mas a compensação da dobra mora no ramo que exclui C9, deixando 60 na base do saldo. `app/docs/PROMPTS.md:2956` · `app/docs/RELATO.md:5750` · `app/ponto/motor_calculo_v2.py:824–862,3755–3778,3789–3790,3867–3886`
- Limite e quantidade a emitir por família, unidade e horizonte, com a origem do limite observável sem ler a quantidade paga. A testemunha hoje soma teto comum e C9, usa tolerância de 1 e não recebe `periodos_ft`. C26 negativo com comum 20 de teto 0 e C9 80 de teto 100 passaria: total 100, teto 100. O positivo comercial fecha com base 610 e régua 480, logo HE 130 apesar do previsto 660. O mutante do C18 altera `minutos_extra`, campo diferente dos componentes `_50` e `_100` que chegam no TXT. A troca envolve `medir` e `he_acima_do_teto_por_dia`; o alcance do veto posterior a mudar a porta sobre essa troca da testemunha fica [nao verificado]. `app/folha/porta_export.py:319–379,602–610` · `app/ponto/calculador/nucleo.py:367–397` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:61–71` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:140–171` · `app/folha/export.py:437–462` · `app/docs/PROMPTS.md:3717,3727`
- Procedência do desconhecido e cobertura de apuração preservada. Diferenciar consulta vazia, ausência de consulta e falha na leitura. Preservar o fato sem lhe atribuir dia por data civil; guardar indicação de quais decisões de dia e semana continuam pendentes. A cópia perde a geometria no `continue` do motor, pode concluir falta/DSR a partir do conjunto incompleto e pode perder todo o colaborador no `except ... continue` do fechamento. O TXT pode preservar o colaborador no universo e todos os eventos conhecidos, mas a linha física exige evento emitível: montagem percorre candidaturas e descarta valores zero, e a porta ainda pode barrar o arquivo inteiro. `app/ponto/motor_calculo_v2.py:1443–1494,1614–1635,2750–2755,2993–3049,3888–3935` · `app/ponto/services/fechamento.py:427–435,1370–1376,1544–1552` · `app/folha/export.py:821–850,1439–1445` · `app/folha/views.py:133–140,182–188,234–268`

**Pontos de migração.** `segmentos_do_motor:42`, `rubricas_por_dia:428`, `do_dia:689`; `pendencias_dos_pares_por_dia:197`, `recortes_da_janela_por_dia:213`, `minutos_fora_do_dia:57`; `apurar_por_fatia:167`, `recalcular_fechamento_mes:638`, `lavrar:167`; `he_acima_do_teto_por_dia:319`, `medir:383`. O registro do TXT continua depois da montagem, por `ExportacaoDominio.registrar:174`, com o fechamento alimentando o formato. Retirar `_gravar_base_da_he:2095` e `_trabalhado_da_base_da_he:307` no passo que migrar o último usuário, incluindo `calculador.periodo.reler:537,764` e a testemunha. Manter `_dia_do_turno_do_par:1118` enquanto houver chamadores. `app/ponto/calculador/alimentacao.py:42,428` · `app/ponto/calculador/regras.py:689` · `app/ponto/janela_he.py:197,213` · `app/ponto/services/he_pendente_lavrado.py:57` · `app/ponto/services/fechamento.py:167,638` · `app/ponto/services/dia_pago.py:167` · `app/folha/porta_export.py:319,383` · `app/folha/models.py:174` · `app/ponto/motor_calculo_v2.py:307,1118,2095` · `app/docs/LEIS.md:139`

## 13/12 03:30 · sessao 5110e9773d00 · - · - · origem=Ronald (tmux)

Fecharam os bloqueios 1, 4 e 5. Continuam abertos 2, 3, 6 e 7. O fechamento do 1 vale para C05, o do 4 para a nova borda de C21 e o do 5 para a preservação de C32. `app/docs/LEIS.md:119,155` · `app/ponto/motor_calculo_v2.py:3189–3205` · `app/docs/PROMPTS.md:3160` · `app/docs/RELATO.md:6259` · `x_contrato_v2.md`, C05/C21/C32 [nao verificado como arquivo local].

- **D6(a).** A L-132 fixa 240 em D para o par 22–02 na própria figura de troca, e a L-085 fixa o dia de início para a jornada julgada. A pergunta respondida era o destino do segundo par. `app/docs/LEIS.md:119,155` · `app/docs/RELATO.md:67`
- **D6(b).** A L-085 fixa o dia inicial e o corte fixa quem julga o C9. O isolamento bilateral dos comuns na figura C31 está implementado e tem fixture. O literal do item `(F)` fica [nao verificado]. No cruzamento com feriado, o código testa herança antes de consultar C9, e o corte de herança não contém exceção expressa para C9. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:3579,3658,3674` · `app/ponto/motor_calculo_v2.py:2783–2789` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257–273` · `x_decidido_c14.txt:3796`
- **D6(c).** A dobra pelo ciclo e o desconto do indenizado têm fonte. Os cortes posteriores para C9 exigem sinal de conferência, zero HE automática e banco preservado durante a retenção. O V3 exige zero HE automática na cauda inclusive em dobra. O código paga o par inteiro com `sim`; o alcance exato desse ato na regra escrita fica [nao verificado]. As diferenças entre ponta e liberação integral são 360 em C23, 240 em C24 e 480 em C25 com ponta de 300. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:2956,3618,3634,3667` · `app/ponto/motor_calculo_v2.py:1650–1654`
- **D6(d).** O corte nomeia Intermitente e fixa a preservação `T720/N540`. O V3 posterior fala da cauda que vira, e a própria L-097 remete Intermitente aos cortes vigentes. Revogação específica [nao verificado]. `app/docs/PROMPTS.md:3160,3667` · `app/docs/RELATO.md:6259` · `app/docs/LEIS.md:117` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:217–224`

Contraexemplos do registro. C17 tem 540 brutos com 480 liberáveis, T0 e desconto aplicado 0. D1 põe os 60 não descontados em recorte e P3 passa a pedir G540. C23 precisa computar 30 antes do marco em T630 e em G270, enquanto D1b exige base e cauda pelo marco. C35 conserva R120 bruto e recorte/ponta 60 líquidos, dois conceitos que a v2 tenta publicar sob um único recorte. C38 precisa de dois controles concretos: em 360, o ramo especial `<6` falha, mas o geral `<=6` ainda pode herdar. `app/ponto/motor_calculo_v2.py:1757–1783,2015–2081,2759–2789` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74,113–133` · `app/docs/PROMPTS.md:3481`

C30 deve cobrar a linha na foto usada pela porta e no arquivo quando a porta liberar a emissão. O aval 0015 também prevê barrar a emissão com lista. C26 ainda precisa de limite independente da HE lançada por família. A testemunha atual soma margem do C9 ao teto comum e permite mascarar 20 de comum com 20 de sobra do C9. O 0115 nomeia classificação e montagem como estáveis, enquanto o 0740 usa “porta do export” sem essa delimitação. `app/folha/views.py:182–188,234–268` · `app/folha/porta_export.py:348–379` · `app/docs/PROMPTS.md:3714,3717,3727`

## 13/12 03:30 · sessao 1f4d86a7f422 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c46 com causa e cura para cada um dos 13 vermelhos. [app/r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:5)

A reabertura lê a resposta composta uma vez. O seletor e o Vigia usam `q_respondida_com_texto()` para determinar quais terminais podem ser reabertos. Na matriz sem banco, o terminal com instante só na trilha ficou em `sem_resposta`, e o total do Vigia permaneceu em 6. [Juiz](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/juizes.py:2005) · [Vigia](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/services/vigia_fio.py:876) · [Asserções](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/tests/test_saida_noturna_c45_sem_banco.py:243)

- **RED na base:** a asserção de leitura única falhou. Reintroduzir a pergunta crua na cura também fez o selo falhar. [RED](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:24)
- **Mutantes:** retirar o predicado do seletor ou substituí-lo no Vigia pelo predicado de materialização fez a respectiva asserção receber `[1, 2, 4]` em vez de `[1, 2]`. [Mutante do seletor](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/mutantes_c46/corrigiveis_sem_coluna.patch:5) · [Mutante do Vigia](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/mutantes_c46/vigia_sem_coluna.patch:10)

Passaram 43 testes diretos sem banco e 8 por AST. A execução normal dos três módulos que importam Django, o runner paralelo, o Ruff fixado em 0.16.4 e a suíte inteira ficaram [nao verificado]. [Execução local](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:28) [nao verificado]

## 13/12 03:29 · sessao fa29edb8fb0a · SELOS-LENTOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar o veredito do executor, o cancelamento e a prova sem porta | onde: bin/tests/test_b3_solta_sozinho.sh:2053

## Os cinco bloqueios do laudo

1. **D3 continua aberto.** No `n_vagas`, `_caso` já marca rc 7 como `EXECUTOR`, e `_muta` rejeita essa marca e falhas de gravação da tabela. Ainda sobra um caminho: se a limpeza falhar no `git update-ref`, `_limpa_vagas` devolve rc não zero sem marcar `PREPARO`. `_muta` descarta esse rc e pode gravar `MORTO` se o caso já imprimiu a falha esperada. No censo, a reabertura de descritores ganhou um canal próprio de erro, mas `_familia` ainda aceita rc inesperado depois de qualquer `_falha`, e `_mutante` decide pela presença de uma linha `FALHA`. `bin/tests/test_codex_n_vagas.sh:44-47`, `:102-111`, `:303-306`, `:1377-1386`, `bin/tests/test_censo_antes_da_vaga.sh:302-319`, `:1977`, `:2024-2032`

2. **D4 continua aberto.** Os testes de `mktemp` barram caminho vazio, e o `finally` preserva o rc quando a limpeza devolve erro. O guarda ainda sinaliza PIDs numéricos coletados antes do `kill`, que podem ter sido reutilizados, e pode esperar indefinidamente por descendente em estado ininterruptível ou por `chmod`/`rm`. Um `KILL` antes de iniciar o primeiro guarda ainda deixa a fila sem quem a remova. `bin/tests/test_b3_solta_sozinho.sh:49-62`, `:84-112`, `bin/tests/test_censo_antes_da_vaga.sh:84-123`, `bin/tests/test_codex_n_vagas.sh:31-39`, `:1442-1509`

3. **D1 fechou na origem do transporte.** Cada canal grava o pedido em arquivo e sinaliza com um byte. O forno confere a estrutura e o próximo contador. Com até sete pedidos pendentes no fluxo declarado, o tamanho do pedido deixou de ocupar o FIFO. Resposta ausente, com senha errada ou com texto `EXECUTOR` derruba o lote. `bin/tests/test_censo_antes_da_vaga.sh:259-280`, `:330-349`, `:1626-1630`

4. **O bloqueio dos FIFOs continua aberto no cancelamento.** O vigia exige atividade no FIFO alvo além de `wait_for_partner`, mas os dois sinais podem vir de processos diferentes. Na saída de erro, ele chama `familia()` de novo, sem proteção nem prazo. Se a varredura continuar falhando ou um descendente continuar vivo após `SIGKILL`, o vigia pode sair sem soltar a chamada ou ficar preso na limpeza. `_roda` roda em primeiro plano, e `_fim_vigia` só é chamado depois. A `main` tinha uma ponta de soltura com prazo próprio. `bin/tests/test_codex_n_vagas.sh:320-381`, `:600-603`, `:754-761`, `main:bin/tests/test_codex_n_vagas.sh:505-508`, `:663-665`

5. **A prova de duração de `health_prazo` voltou.** Uma recusa tardia agora falha mesmo se o `curl` falso tiver sido interrompido. `health`, `trilha` e `registro` recuperam os limites `<9`, `<15` e `<15` sobre `_roda`. A `main` media até depois das validações da recusa. Já o `<8` de `fecho_meta` é uma asserção nova e inclui a montagem da contenção. Os quatro limites podem dar vermelho por carga com a lógica correta, inclusive por atraso no `git worktree add` dentro de `_roda`. A frequência desse vermelho é [nao verificado]. `bin/tests/test_codex_n_vagas.sh:226-247`, `:477-481`, `:600-603`, `:758-761`, `:773-788`, `main:bin/tests/test_codex_n_vagas.sh:383-386`, `:505-508`, `:663-665`, `:675-689`

## Quarto bloqueio — `_SEM_PORTA` admite morte sem execução

**Sim, em pelo menos dois mutantes.** Se o Python do mutante falhar antes de chamar `D.mensagem_b3` ou `AL._tem_parei`, a substituição de comando pode produzir saída vazia. Os dois casos descartam o rc do Python e convertem a saída vazia em passo `1`, exatamente o passo cobrado por `recado-sessao-escreve` e `alarme-le-respondida`. O shim deixa essas chamadas sem rastro e `_SEM_PORTA` autoriza o vazio. O executor registra a morte e o pai recebe zero falhas para a unidade. Em `c_inc_le_so_o_novo`, as três sondas checam execução separadamente e devolvem passos `1`, `2` ou `3`. O passo esperado `5` vem da asserção sobre as leituras. `bin/tests/test_b3_solta_sozinho.sh:497-511`, `:691-713`, `:1730-1755`, `:1892`, `:1927`, `:1952-1958`, `:2020-2056`, `:2117`, `:2215`, `:2233`, `:145-149`, `:121-132`

## Veredito do pai e FILA

- **Lote morto ou resultado ausente.** Os três pais rejeitam rc de lote diferente de `3` e resultado ausente ou de outra unidade. Os falsos verdes acima chegam por outro caminho: a unidade publica o ID certo com zero falhas depois de um julgamento incompleto. `bin/tests/test_b3_solta_sozinho.sh:114-126`, `bin/tests/test_censo_antes_da_vaga.sh:125-139`, `bin/tests/test_codex_n_vagas.sh:1511-1532`
- **Trap do `n_vagas`.** Sim, pode prender o selo até o teto externo. O `EXIT` manda TERM aos PIDs registrados e faz `wait` sem prazo sobre todos os jobs, antes de fechar o fd 5. Um job que continue vivo segura a saída do lote e, por consequência, o guarda e o pai. O `wait` sem prazo já existia na `main`. Ocorrência nos recortes [nao verificado]. `bin/tests/test_codex_n_vagas.sh:34-39`, `:1467-1476`, `:1511-1514`, `main:bin/tests/test_codex_n_vagas.sh:32-37`, `bin/suite_impacto_host.sh:13`
- **Reconhecimento da falha no `n_vagas`.** A busca por `FALHA: $esperada` aceita uma substring em qualquer linha. Um diagnóstico que reproduza esse texto pode satisfazer a busca. O mesmo critério já existia na `main`. `bin/tests/test_codex_n_vagas.sh:1380-1386`, `main:bin/tests/test_codex_n_vagas.sh:1291-1293`

## 13/12 03:28 · sessao e26b7591c529 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir Famílias e o uso de TMPDIR, depois provar os sete selos com a raiz gravável | onde: bin/tests/test_esmeril_familias.sh:41

**Bloqueios**

1. **Famílias pode dar verde com um numerador falso.** Se a raiz julgada estiver em um caminho como `/tmp/host[ci]/copia`, o glob do contador pode ignorar os cinco censos existentes e devolver `0/7`. Na cópia em `/tmp`, a família inválida é rejeitada, mas plantar `batida`, que já estava entre as cinco, devolve `5/7`. O selo aceita `5 > 0` e imprime `OK` para o `0/7` da raiz. Na main, a planta inválida ficava na própria raiz e o selo reprovava quando o contador a ignorava. Confirmei as contagens em memória. Execução integral desse cenário [nao verificado]. `bin/esmeril_familias.py:35`, `bin/tests/test_esmeril_familias.sh:16`, `bin/tests/test_esmeril_familias.sh:26`, `bin/tests/test_esmeril_familias.sh:41`, `x_diff.txt` (Famílias na main, linhas 21–32).
2. **Os sete selos ainda não mordem com qualquer `TMPDIR`.** Trava vencida e Famílias ignoram a variável. Os outros cinco saem antes da mordida se ela apontar para um diretório inexistente. Com um diretório existente e gravável que contenha `:`, os dois de Sombra também quebram. Bloco perde o `python` falso na busca por `PATH` e Captura perde o leitor copiado na busca por `PYTHONPATH`. Na main, Vazio e os dois de Sombra criavam as provas sob a raiz e eram independentes desse valor de `TMPDIR`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:7`, `bin/tests/test_esmeril_familias.sh:21`, `bin/tests/test_selo_nao_nasce_vazio.sh:57`, `bin/tests/test_esmeril_batida_censo.sh:19`, `bin/tests/test_esmeril_vinculo_censo.sh:20`, `bin/tests/test_sombra_bloco_falhou_rc.sh:10`, `bin/tests/test_sombra_bloco_falhou_rc.sh:39`, `bin/tests/test_sombra_captura_teste.sh:10`, `bin/sombra.sh:281`, `x_provas.txt:24`, `x_provas.txt:35`, `x_provas.txt:46`.
3. **A prova de antes e depois com a raiz gravável continua parcial.** Os sete pares de `git status --porcelain` agora estão anexados, mas as execuções correspondentes pararam no `mktemp`, antes das mordidas. A entrega relata seis verdes com redirecionamento na raiz gravável e Trava vencida verde numa cópia separada. O antes e depois de execuções completas dos sete com a raiz gravável permanece [nao verificado]. `x_pedido.md:28`, `x_entrega.md:5`, `x_entrega.md:35`. [nao verificado]

**Conferência dos selos e da volta anterior**

- Os sete pares mostram `1 → 0` na jaula. Os vermelhos da main batem com a causa declarada: criação de temporário ou plantio de arquivo sob a árvore somente leitura. Os sete blobs locais coincidem com os da candidata na prova. Trava vencida conserva os casos e a comparação de retorno e saída. Vazio conserva os dois globs e a checagem de `def test`. Sombra conserva os casos de erro, divergência, sucesso e publicação. Batida e Vínculo conservam as comparações reais e copiam os `.py` selecionados por `producao()` para as mordidas. Famílias perde a equivalência entre a medição real e a da cópia no cenário do bloqueio 1. `x_provas.txt:1`, `x_provas.txt:19`, `x_provas.txt:27`, `x_provas.txt:38`, `x_provas.txt:49`, `x_provas.txt:61`, `x_provas.txt:75`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:154`, `bin/tests/test_selo_nao_nasce_vazio.sh:25`, `bin/tests/test_sombra_bloco_falhou_rc.sh:50`, `bin/tests/test_sombra_captura_teste.sh:44`, `bin/tests/test_esmeril_batida_censo.sh:80`, `bin/tests/test_esmeril_vinculo_censo.sh:56`.
- Dos quatro bloqueios anteriores, **o seletor de Sombra foi restaurado** e a falta do instrumento passou a dar erro nomeado. **O falso vermelho de `job-vivo` por espaço ou `=` no `TMPDIR` foi curado** pelo modelo fixo em `/tmp`. **Os dois falsos vermelhos relatados em Famílias foram curados** pelo modelo fixo e pelo `nullglob`, com prova de `0 → 1` quando há zero censos. **A comprovação na raiz gravável ficou parcial**, conforme o bloqueio 3. `bin/tests/test_sombra_bloco_falhou_rc.sh:5`, `bin/tests/test_sombra_captura_teste.sh:5`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:7`, `bin/rc_sem_colher.py:187`, `bin/tests/test_esmeril_familias.sh:21`, `bin/tests/test_esmeril_familias.sh:25`, `x_entrega.md:13`, `x_entrega.md:17`, `x_entrega.md:20`, `x_entrega.md:21`.
- **Mutante que escapa pela troca de raiz.** Em `esmeril_familias.py`, condicionar a rejeição de uma família inválida à ausência de `bin/placar_code.sh` faria a main reprovar o selo: o placar existe ao lado da planta e o contador aceitaria o inválido. A candidata passaria: o placar fica fora da cópia e a validação só seria exercitada ali. É um contraexemplo por leitura do código. Execução integral [nao verificado]. `bin/esmeril_familias.py:49`, `bin/placar_code.sh:277`, `bin/tests/test_esmeril_familias.sh:20`, `bin/tests/test_esmeril_familias.sh:23`, `bin/tests/test_esmeril_familias.sh:32`.
- Os mutantes de Sombra falham pela função ou pelo arquivo ausente. Os três de Trava vencida só imprimem `MORTO` quando obtêm o retorno e a saída errados esperados. A causa exata da falha dos mutantes externos herdados de Batida e Vínculo, além da saída relatada, fica [nao verificado]. Nos caminhos padrão revisados, as escritas e remoções das provas ficam dentro dos temporários. A data do bloco é fixada no ensaio e Trava vencida usa idades relativas. `x_entrega.md:13`, `x_entrega.md:31`, `x_entrega.md:32`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:192`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:113`, `bin/tests/test_sombra_bloco_falhou_rc.sh:35`, `bin/tests/test_sombra_bloco_falhou_rc.sh:55`, `bin/tests/test_sombra_captura_teste.sh:67`, `bin/tests/test_selo_nao_nasce_vazio.sh:60`.
- **FILA, comportamento herdado da main.** A primeira mordida de Famílias aceita qualquer falha e a segunda pode ser omitida. As mordidas de Batida e Vínculo podem aceitar contagens emitidas antes de um erro. Vínculo sai verde antes de plantar quando a contagem encolhe. Batida planta uma leitura crua sem exigir que o contador de leituras aumente. `x_laudo_anterior.md:14`, `bin/tests/test_esmeril_familias.sh:31`, `bin/tests/test_esmeril_familias.sh:38`, `bin/tests/test_esmeril_batida_censo.sh:94`, `bin/tests/test_esmeril_batida_censo.sh:101`, `bin/tests/test_esmeril_batida_censo.sh:114`, `bin/tests/test_esmeril_vinculo_censo.sh:36`, `bin/tests/test_esmeril_vinculo_censo.sh:69`.

_2749 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
