# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 09:07** · publicado em **18/12/2026 09:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 09:07 · sessao 7d79d4796003 · O156 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executa suite real e confere RED/mutantes | onde: app/manage.py:11

## O156 — cura entregue

D1 a D6 implementadas nos cinco arquivos autorizados.

- Total da coluna calculado pela soma dos minutos inteiros exibidos diariamente. `app/relatorios/pdf_espelho.py:327,618,699`
- Parcela de folga trabalhada, incluindo folga-feriado, derivada na origem e publicada pelo espelho. `app/ponto/services/dia_pago.py:913,953`, `app/ponto/services/espelho.py:804,851`
- Travessões contribuem zero. Tabela vazia conserva sua apresentação. `app/relatorios/pdf_espelho.py:617,695`
- Badge Trabalhadas preservado. `app/relatorios/pdf_espelho.py:448`

## RED e verificação local

| Caso | Resultado esperado | Referência |
|---|---|---|
| col37, 09/2026 | Badge 153h56, total 153h58 | `test_janela_exata.py:80` |
| Normal 10h + folga 3h30 | Total 13h30, folga 3h30 | `test_pdf_linha_do_dia_e_o_pago.py:191` |
| Folga-feriado | Total 15h45, folga 5h45 | `test_pdf_linha_do_dia_e_o_pago.py:207` |
| Dois dias de 0,006h | 0h01 por dia, total 0h02 | `test_pdf_linha_do_dia_e_o_pago.py:225` |

Em execução suplementar da montagem e das derivações reais, com bordas de ORM e ReportLab simuladas em memória, os quatro casos falharam na base e passaram com a cura. Os quatro mutantes produziram falhas de asserção. Certificação pela suíte real [nao verificado]. [nao verificado]

- `_h` apresentou resultados idênticos à base em 60.018 comparações. `app/relatorios/pdf_espelho.py:339`
- `pago_do_dia` apresentou resultados idênticos à base em 20.003 comparações. A ordem original das somas foi preservada. `app/ponto/services/dia_pago.py:913,953`

## Mutantes c1

### c1_total_horas_cruas

Derrubado pelos casos col37 e 0,006h na execução suplementar. `test_janela_exata.py:80`, `test_pdf_linha_do_dia_e_o_pago.py:225`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -618,1 +618,1 @@
-            total_min += _minutos_inteiros(_pago_h)
+            total_min += _pago_h
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', _minutos_inteiros(total_min))]
```

### c1_total_badge

Derrubado pelos quatro casos na execução suplementar. `test_janela_exata.py:80`, `test_pdf_linha_do_dia_e_o_pago.py:191,207,225`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', _minutos_inteiros(r['total_trabalhadas']))]
```

### c1_folga_sem_feriado

Derrubado pelo caso da folga-feriado na execução suplementar. `test_pdf_linha_do_dia_e_o_pago.py:207`

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -804,1 +804,1 @@
-            _folga_paga_h = round(folga_paga_do_dia(_linha_paga), 2)
+            _folga_paga_h = round(float(_linha_paga.horas_folga_trabalhada or 0), 2)
```

### c1_folga_dupla

Derrubado pelos dois casos de folga na execução suplementar. `test_pdf_linha_do_dia_e_o_pago.py:191,207`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', total_min + folga_min)]
```

## Pendência de execução

A suíte `relatorios.tests` e os 11 módulos consumidores de ponto foram solicitados ao runner, mas faltou `django.core` na máquina. `app/manage.py:11`

Na execução direta dos testes sem banco, 15 passaram e um foi impedido pela ausência de Django. A bateria `test_razao_sobra_c11_sem_banco` também apresentou erros por dependências ausentes. Certificação integral [nao verificado]. [nao verificado]

## Entrega ao Code

Os dois commits ficam pendentes, conforme a proibição expressa de `git commit` ao construtor. [nao verificado]

**OBRA: O156**

**LEI-AKITA:** origem=`app/ponto/services/dia_pago.py:913`, testemunha=`app/relatorios/pdf_espelho.py:618`, RED=`app/relatorios/tests/test_janela_exata.py:80`, juízes novos=0, padrão=Single Source of Truth.

## 18/12 09:01 · sessao 18784fcae098 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar suíte Django e certificar RED e mutantes | onde: app/manage.py:11

## c63 — INTERVALO-PRE-ASSINALADO-CONTRATO

Cura entregue nos dois arquivos autorizados. AST válido e 109 testes verdes em ensaio em memória, com infraestrutura simulada. Certificação oficial [nao verificado]. [nao verificado]

### Decisões executadas

| Decisão | Resultado | Evidência |
|---|---|---|
| D1 | Entrada gravada S recebe o dia julgado pela autoridade alimentada pela ata. | `motor_calculo_v2.py:579-592` |
| D2 | C1 e c62 passam. | `test_intervalo_pre_assinalado.py:182-233` |
| D3 | Turnos curtos sem alcance da janela têm devido, desconto, suprimido e indenização zero. | `test_intervalo_pre_assinalado.py:416-441` |
| D4 | 180 minutos trabalhados, desconto e indenização zero. O RED adicional detecta o devido indevido de 60. | `test_intervalo_pre_assinalado.py:423-436` |
| D5 | Déficits 40 e 10 preservados nas duas flags. Caso 15 preservado. | `test_intervalo_pre_assinalado.py:554-625` |
| D6 | Jornada integral com HE zero e excedente efetivo de 30 minutos conferidos no motor e no leitor. | `test_intervalo_pre_assinalado.py:146-154` |
| D7 | Interseção parcial de 30 minutos preservada. | `test_intervalo_pre_assinalado.py:726-743` |

**Precedência em D1.** As E conservam o dia publicado por `_dia_do_turno`. Para a entrada S, vale `Turno.data_turno` da autoridade que montou o período com os papéis da ata. A complementação ocorre no mapa existente, antes da conversão dos turnos em períodos. `motor_calculo_v2.py:554-592,970-980,2733-2741` [nao verificado]

A variante de divergência entre os dias dos dois juízos utiliza um dublê da resposta anterior. A montagem efetiva e a leitura da ata são reais. `test_intervalo_pre_assinalado.py:124-154`

### RED-CERTO

| Execução em memória | Resultado |
|---|---|
| Motor anterior + REDs finais | 11 falhas por asserção |
| Cura | 33 testes do contrato verdes | [nao verificado]
| Controles complementares | 76 testes verdes | [nao verificado]
| `c63_mapa_so_E` | 6 falhas por asserção |
| `c63_indeniza_turno_curto` | 5 falhas por asserção |

`test_intervalo_pre_assinalado.py:100-180,416-441`

A lavra foi executada com persistência simulada e publicou o dia da véspera, 7 horas trabalhadas e indenização zero. A integração adicional com fechamento, motor e calculador está preparada, com execução Django [nao verificado]. `test_intervalo_pre_assinalado.py:156-180,775-856`

### Mutante `c63_mapa_so_E`

Remove a publicação das entradas reconhecidas pela ata. Retornam 720/0/0/60 em vez de 660/60/0/0 e desaparece o período pertencente à véspera. `test_intervalo_pre_assinalado.py:146,168`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -576,18 +576,6 @@
     # S->E sao intrajornada e o motor jogava fora a resposta para re-parear as
     # batidas cruas sozinho, sem borda e sem piso.
     turnos = turnos_via_autoridade(motor, batidas)
-    # A entrada que a ata reconheceu pode estar gravada S. Publique a resposta
-    # do Turno no mapa único, antes de o adaptador perder data_turno e de a ata
-    # poder trocar o par. As E continuam com o dia do juiz de turno.
-    mapa = getattr(motor, '_dia_juiz_para_marco', None)
-    if mapa is not None:
-        recusadas = getattr(turnos, 'atas_recusadas', ())
-        for turno in turnos:
-            entrada = turno.entrada
-            if (entrada is not None and turno.data_turno is not None
-                    and turno.data_turno not in recusadas
-                    and (getattr(entrada, 'tipo', '') or '').upper()[:1] != 'E'):
-                mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)
     trio = periodos_de_turnos(turnos)
     return _periodos_pelo_marco(motor, batidas, trio)
```

Os três caminhos solicitados em D1 utilizam o mesmo ramo de publicação e falham com esse mutante. `test_intervalo_pre_assinalado.py:100-154`

### Mutante `c63_indeniza_turno_curto`

Restaura a guarda restrita à duração declarada. Os quatro casos True voltam a indenizar 60 minutos. `test_intervalo_pre_assinalado.py:416-436`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2148,8 +2148,7 @@
                            for _, _, janela, _ in pares]
         # L-031/L-032: até 4 h efetivas sem pausa batida, a duração declarada
         # ou a janela fixa inteiramente fora dos pares não geram pausa devida.
-        dia_curto_sem_batida = (not tem_batida and sum(segundos_por_par) <= 240 * 60
-                                and (por_duracao or (janelas and not any(janelas_por_par))))
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
         saldo_sem_horario = cadastrado if descontar_cadastro and por_duracao else 0
         medidas = []
```

### Censo para o DIFF na sombra

| Leitor | Onde |
|---|---|
| Substituição pela ata | `motor_calculo_v2.py:745-750` |
| Janela L-097 | `motor_calculo_v2.py:1702-1730` |
| L-084 | `motor_calculo_v2.py:1752-1789,2381` |
| Competência e herança | `motor_calculo_v2.py:2809-2868` |
| Folga trabalhada | `motor_calculo_v2.py:2884-2895` |
| Feriado | `motor_calculo_v2.py:3263,3624` |
| Cauda R3 | `motor_calculo_v2.py:2949-2956` |
| DSR e pontualidade | `motor_calculo_v2.py:3063,3123-3128,3178-3203` |
| HE Partido | `motor_calculo_v2.py:3388-3399` |
| HE Comercial, banco e DSR | `motor_calculo_v2.py:3684-3690,3806-3867` |
| Lavra | `motor_calculo_v2.py:3202`, `dia_pago.py:198-208` |

Variação numérica na frota [nao verificado].

### Módulos e impedimento

A execução oficial dos módulos identificáveis no x_3 foi tentada, além de `test_o68b_papel_da_ata_no_motor`. Bloqueio por ausência de `django.core`. `app/manage.py:11`

Em memória passaram:

- `test_intervalo_pre_assinalado`, 33 testes simples. [nao verificado]
- `test_e3_metade_intervalo_cadastrado`, 10.
- `test_motor_pareia_pelo_dna`, 4.
- `test_feriado_um_juiz`, 11 selecionados.
- `test_ramo2_heranca_vao`, 6 selecionados.
- `test_composicao_de_fatias_e_total`, 11.
- `test_o68b_papel_da_ata_no_motor`, 34.

Bateria O280, integração Django, módulos restantes do conjunto de 13 citado no anexo e conferência independente do hash [nao verificado].

### Entrega ao Code

Arquivos preparados:

- [test_intervalo_pre_assinalado.py](ponto/tests/test_intervalo_pre_assinalado.py)
- [motor_calculo_v2.py](ponto/motor_calculo_v2.py)

Os commits ficam reservados ao Code, conforme a proibição expressa do brief. [nao verificado]

Corpo preparado para a cura:

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=Turno.entrada e Turno.data_turno,
testemunha=_dia_turno_juiz e DiaPago,
RED=c63, juizes novos=0, padrao=juiz unico
```

Certificação Code e Opus [nao verificado].

## 18/12 08:55 · sessao fa8067cbf558 · O156 · leitura · origem=Code

RESUMO: achado | proximo: RED do total exibido no PDF e sonda da causa c | onde: app/relatorios/pdf_espelho.py:677

## 1. ENTRADA-DE-OBRA

1. **Já faz?** Não. O PDF imprime a coluna diária e o badge, mas sua tabela termina sem linha própria de total. `app/relatorios/pdf_espelho.py:438,677-731`
2. **Quanto afeta?** Comp. 10: 388/697 colaboradores, 11.640 dias nos cartões divergentes. Comp. 11: 345/653 colaboradores, 10.695 dias nos cartões divergentes. `x_2_medida.txt:1-4`
3. **Cabe na origem?** Sim. A apresentação diária e a construção da tabela pertencem ao PDF, exatamente o sítio indicado pelo corte. `app/relatorios/pdf_espelho.py:327-338,674-677`, `app/docs/BACKLOG.md:1605`, `CLAUDE.md:233-238`

## 2. Causa c na competência 10

**A diferença está entre duas fontes anteriores ao desenho do cartão.**

| Parcela | Fonte |
|---|---|
| Coluna Trabalhado | `DiaPago` por intervalo de datas → `pago_do_dia` → `pago_h` → `_h`. `app/ponto/services/dia_pago.py:879-944`, `app/ponto/services/espelho.py:836-843` |
| Badge Trabalhadas | `_ler_folha` → `fechamento_lido` → `_totais_do_fechamento`. `app/relatorios/cartao_pela_celula.py:55-70,105-109` |

Pela decomposição da sonda, quando a fonte é folha ou lavratura, **c = minutos das horas normais lavradas dos dias impressos − minutos do badge**. As parcelas de arredondamento e folga trabalhada já foram descontadas. `x_3_regra_da_sonda.md:82-98`

| Competência | Causa a | Causa b | Causa c |
|---|---:|---:|---:|
| 10/2026 | 202 colabs / 487 min | 0 | 186 colabs / 11.115 min |
| 11/2026 | 265 colabs / 496 min | 33 colabs / 26.518 min | 47 colabs / 47 min |

Minutos em valor absoluto, conforme `x_2_medida.txt:1,3`.

**Atenção à competência exportada.** A indicação `fonte=folha` da sonda também ocorre quando `fechamento_lido` deriva o fechamento online. A guarda vigente na cópia contém a competência 09. A retirada da guarda da 10 está registrada no código. `app/ponto/services/fechamento.py:39-53,767-781,2135-2143`

O corte de 17/12 determina que as competências 10 e 11 seguem a L-113. O estado de entrega de cada empresa no instante da sonda é [nao verificado]. `app/docs/CORTES.md:714`

**Dona:** a divergência de origem pertence à família BUG-LINHA-X-BADGE/O219. O contador da exportada tem tratamento próprio, atribuído à O269. A causa material dos 186 colaboradores atuais permanece [nao verificado]. `app/docs/BACKLOG.md:1374,1687`, `app/folha/porta_export.py:506-524,729-754`

### Sonda de leitura que decide

Para cada colaborador cuja causa é c, na mesma janela e com o mesmo `agora` de x₂:

1. Consultar entrega e guarda pelos juízes existentes. `app/ponto/services/fechamento.py:1833-1875`, `app/folha/export.py:668-705`
2. Colher o `FechamentoMensal` gravado, o objeto devolvido por `fechamento_lido` e o badge efetivamente coletado pelo PDF. `app/ponto/services/fechamento.py:2135-2143`, `app/relatorios/pdf_espelho.py:314-323`
3. Comparar a soma normal dos `DiaPago` dos dias impressos com `soma_da_competencia`, incluindo identificação de tipos, datas, competências, versões, `lavrado_em` e `derivado_em`. `app/ponto/services/dia_pago.py:583-603,879-904`, `app/ponto/models.py:379-385,469`
4. Cruzar o resultado com `linha_x_badge` e `regua_das_linhas`, preservando a diferença entre a comparação normal de x₃ e a comparação combinada normal+folga daquele contador. `app/folha/porta_export.py:247-293`

Se divergir o recorte, investigar a seleção das linhas. Se divergir a lavratura do fechamento online, investigar a origem da lavratura. Se a diferença decorrer do gravado legitimamente protegido, conservar os dois números conforme a guarda. A atribuição final segue L-099 e o corte FOLHA-ESTRATIFICA. `app/docs/LEIS.md:124,161`, `app/docs/CORTES.md:713`

A O156 pode fechar sua soma independentemente desse diagnóstico. Seu corte preserva coluna, badge e dinheiro. `app/docs/BACKLOG.md:1605`

## 3. Censo de escritores e leitores

### Escritores e projeções

| Sítio | Responsabilidade |
|---|---|
| `app/ponto/services/dia_pago.py:160,913-944` | Lavratura e derivação do pago diário. |
| `app/ponto/services/espelho.py:54-100,477` | Total do motor no fallback, incluindo folga. |
| `app/ponto/services/espelho.py:836-844` | Projeção `pago_h` diária. |
| `app/ponto/services/espelho.py:939-941,1299-1360` | Total do relógio, resumo, saldo e publicação da autoridade da folha. |
| `app/relatorios/cartao_pela_celula.py:73-115,146-201,377-392` | Totais do fechamento ou lavratura, aplicação ao resumo e saldo. |
| `app/relatorios/pdf_espelho.py:198-240,250-251,282-323` | Resumo e seleção dos dias que efetivamente entram no PDF. |
| `app/relatorios/pdf_espelho.py:438,604,677` | Desenho do badge e da última coluna. |

### Leitores

| Leitor | Referência |
|---|---|
| PDF por competência, informacional e rescisão | `app/relatorios/pdf_espelho.py:739-816` |
| Emissão avulsa, serviço e lote | `app/relatorios/services.py:51-72,101-110,263-282`, `app/relatorios/lote_espelho.py:206` |
| Tela do espelho | `app/ponto/views.py:157-164,219`, `app/templates/ponto/espelho.html:39-55,290-314` |
| Espelho do app | `app/api/views.py:1410,1422,1629` |
| Ficha do colaborador | `app/colaboradores/services/ficha.py:200-210` |
| Detalhamento diário | `app/relatorios/services.py:139-184` |
| Rescisão | `app/folha/services/rescisao.py:104,124`, `app/templates/folha/_rescisao_posicao.html:30`, `app/folha/views_rescisao.py:100` |
| TXT | `app/folha/export.py:419-464,802-846` |
| Comparação cartão x TXT | `app/relatorios/cartao_pela_celula.py:204-266` |

O TXT lê as rubricas do fechamento e os eventos próprios de exportação. A folga trabalhada possui rubrica própria. `app/folha/export.py:419-464,802-846`

### Testes e selos consumidores [nao verificado]

- Janela, total histórico e RED col37. `app/relatorios/tests/test_janela_exata.py:33-82`
- Coluna paga, folga e travessão. `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:85-129,163-186`, `app/relatorios/tests/test_pdf_realizado_do_dia.py:105-145`
- Totais, decomposição, fallback, lavratura parcial e fonte. `app/relatorios/tests/test_cartao_auditavel.py:64-96`, `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:215-264,379-395`, `app/relatorios/tests/test_cartao_pela_celula.py:53-109,191-234`, `app/relatorios/tests/test_lavratura_parcial.py:27-105`
- Leitores da folga e fonte publicada. `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:82-93`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42-53,83-118`
- Tela, app, ficha e rescisão. `app/core/tests/test_espelho_tela_le_a_folha.py:73,107,121`, `app/ponto/tests/test_e5_topo_soma_das_linhas.py:27-82`, `app/api/tests/test_bug139_espelho_app_mesma_fonte.py:103-117`, `app/colaboradores/tests/test_ficha_fonte_dos_totais.py:94-97`, `app/folha/tests/test_rescisao.py:228,259,478,699`
- Contadores `linha_x_badge`, `tela_x_pdf`, `topo_x_coluna`, `cartao_x_txt`. `app/folha/porta_export.py:253-284,547-564,693-754`
- Comandos de confronto. `app/relatorios/management/commands/diff_pdf_x_espelho.py:76-108`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:76-104`, `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:48-75`
- Selo e placar R4. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:138-166`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:37,56-61`, `app/core/placar_estrutural.py:214-231`

**Lacuna importante:** os nomes `cartao_x_fechamento_total` e `cartao_rodape_x_fechamento` aparecem no registro histórico e no teste de referência. Implementação executável desses dois contadores [nao verificado]. `cortes.alarme.pausado:13-14`, `app/relatorios/tests/test_janela_exata.py:5`

### Fonte única do minuto inteiro

A autoridade da hora paga é `pago_do_dia`. A conversão para o minuto exibido está em `_h`. A função compartilhada que entrega o inteiro para a coluna e para o novo total ainda precisa nascer da extração dessa conversão. `app/ponto/services/dia_pago.py:913-944`, `app/relatorios/pdf_espelho.py:327-338`

Preservar a projeção atual de `pago_h`, que já usa duas casas decimais. Arredondar diretamente o bruto pode alterar o minuto hoje impresso. Exemplo sintético, `0,006h` resulta em `0h01` pelo caminho atual e em zero minuto pelo arredondamento direto. `app/ponto/services/espelho.py:842-843`, `app/relatorios/pdf_espelho.py:327-338`

## 4. Contrato e RED

| Item | Contrato |
|---|---|
| Fonte | Os valores diários efetivamente desenhados pelo PDF. `app/relatorios/pdf_espelho.py:604,677` |
| Unidade | Minuto inteiro por dia, acumulado em inteiro e formatado ao final. `app/docs/CORTES.md:386`, `app/docs/BACKLOG.md:1605` |
| Universo | Todos os dias integrantes da tabela, na janela da competência ou do período solicitado, limitados a ontem. `app/relatorios/pdf_espelho.py:196,250-251,314-323` |
| Folga | Parcelas lavradas de folga trabalhada e folga-feriado que compõem o pago diário. `app/ponto/services/dia_pago.py:913-944` |
| Exclusões | Dias fora do período, linhas de ajuste, versões alternativas, ausência de lavratura e travessões. `app/ponto/services/dia_pago.py:879-944` |

A linha de folga deve mostrar sua parcela, já contida no total Trabalhado. A decisão técnica proposta é somar seus minutos diários pela mesma conversão de apresentação, sem incorporar ao seu valor os resíduos a e c. `app/docs/BACKLOG.md:1605`, `app/ponto/services/dia_pago.py:940-944`

### Casos RED

| Caso | Badge preservado | Novo total esperado |
|---|---:|---:|
| col37, 09/2026, referência x₁ | 153h56 | **153h58** (9.238 min) |
| col32, 10/2026, causa a | 148h49 | **148h50** (8.930 min) |
| col43, 10/2026, causa c | 184h04 | **188h01** (11.281 min) |
| Colaborador sintético, causa b, normal 10h + folga 3h30 | 10h00 | **13h30** (810 min), linha folga **3h30** |
| Dia sem lavratura | Conforme fonte vigente | Travessão preservado e zero contribuição à soma |

Referências respectivas: `app/relatorios/tests/test_janela_exata.py:33-82`, `x_2_medida.txt:7,12`, `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:204-232`, `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:180-186`.

O anexo identifica 33 colaboradores de causa b, mas não individualiza nenhum deles. Um colNN real para esse RED está [nao verificado]. `x_2_medida.txt:3,15-24`

O RED de col37 deve exercitar a construção real do PDF. O teste existente apenas conserva números históricos em uma constante. `app/relatorios/tests/test_janela_exata.py:33-82`

**Invariantes de preservação exigidos pelo corte**

- Coluna e demais rubricas impressas com os mesmos valores.
- Badge Trabalhadas com a mesma autoridade e valor.
- TXT, `DiaPago`, `FechamentoMensal` e rubricas monetárias preservados.

`app/docs/PENDENTES_RONALD.json:68`, `app/docs/BACKLOG.md:1605`, `app/docs/LEIS.md:115`

O selo novo `cartao_total_x_linhas` deve exigir igualdade exata em minutos. A igualdade histórica badge/fechamento conserva sua própria verificação. Obrigar o novo total da coluna a igualar o fechamento contrariaria o corte posterior da opção (c). `app/docs/CORTES.md:379,386`, `app/docs/PENDENTES_RONALD.json:68`

## 5. Arquivos e cruzamentos

Recorte proposto para o construtor:

| Arquivo | Mudança |
|---|---|
| `app/relatorios/pdf_espelho.py:327-338,674-731` | Conversão única de apresentação, total e linha de folga. |
| `app/relatorios/tests/test_janela_exata.py:63-82` | RED pela nova regra. |
| `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:100-129,163-186` | Casos de folga, equivalência da coluna e ausência. |

**Mão dupla**, pela classificação do recorte PDF + testes de relatório. A inclusão de `ponto/services/espelho.py` ou de caminho da família célula mudaria a classificação para mão única. `bin/mao_unica.py:23-34,200-238`

| Obra vizinha | Cruzamento |
|---|---|
| INTERVALO | A montante, pela apuração de pausas. `app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:702,708` |
| MOTOR | A montante, por turno, pareamento e lavratura. `app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704,710` |
| O317 | A montante, por regeneração, evento e materialização. `app/docs/BACKLOG.md:1809`, `app/docs/CORTES.md:701` |
| DESLIGADO | A montante, por vínculo e regeneração de células. O PDF também é usado pela rescisão. `app/docs/BACKLOG.md:1509-1512,1604`, `app/folha/views_rescisao.py:100` |

O recorte proposto evita cruzamento direto com os arquivos nomeados nessas quatro obras. Os diffs efetivos concorrentes estão [nao verificado].

## 6. Perguntas de lei

**0.** A opção (c) resolve a escolha de apresentação. L-002 e L-095 determinam a leitura da autoridade existente. L-004 delimita o escopo. L-099 e L-113 resolvem a atribuição da divergência de origem e o tratamento da guarda. `app/docs/PENDENTES_RONALD.json:68`, `app/docs/LEIS.md:60,62,115,124,160-161`

A identificação dos 186 colaboradores de causa c e de um caso individual b depende da sonda de leitura descrita acima [nao verificado].

**LEI-AKITA:** origem=`pdf_espelho.py:327-338,677`, testemunha=`dia_pago.py:913-944`, RED=`test_janela_exata.py:70-82`, quem-mais-le=censo da seção 3, juízes novos=0, padrão=Single Source of Truth. `CLAUDE.md:59-65`, `app/docs/PLANO-PADROES.md:49`

## 18/12 08:53 · sessao 02fe1b887d01 · - · - · origem=Ronald (tmux)

Censo concluído e transmitido ao agente principal. O PDF atual tem badge de trabalhadas e coluna diária, sem linha de total no rodapé. `app/relatorios/pdf_espelho.py:438,557-559,674-729`.

A origem do valor exibido é `pago_do_dia`, projetado em `pago_h` e formatado por `_h`. A conversão inteira diária ainda precisa ser compartilhada entre coluna e novo total. `app/ponto/services/dia_pago.py:913-944`, `app/ponto/services/espelho.py:836-843`, `app/relatorios/pdf_espelho.py:327-338`.

A divergência monetária da competência exportada possui contador próprio e pertence à O269. Sua atribuição individual aos 186 colaboradores exige a sonda proposta. `app/folha/porta_export.py:506-524,729-754`.

## 18/12 08:52 · sessao 94d5ebac36d3 · - · - · origem=Ronald (tmux)

**Leis e escopo**

- Entrada de obra aprovada pelos três critérios de `CLAUDE.md:233-238`. O PDF ainda imprime badge e coluna de fontes distintas, sem total próprio na tabela (`app/relatorios/pdf_espelho.py:438,677-731`). Impacto informado superior a dez colaboradores. A origem é o próprio PDF (`app/docs/BACKLOG.md:1605`).
- DECIDIDO PELA LEI L-002 e pelo corte literal da O156. O novo total soma os minutos exibidos, e a apresentação do badge conserva seu significado (`app/docs/LEIS.md:60`, `app/docs/PENDENTES_RONALD.json:68`).
- Comp. 10 sem guarda na cópia. O código registra a retirada da guarda da competência 10, paga manualmente e sem TXT (`app/ponto/services/fechamento.py:39-53`). O corte posterior declara 10/11 recalculáveis pela L-113 e preserva a guarda da 09 (`app/docs/CORTES.md:714`). A entrega atual deve ser confirmada por `marcos_da_competencia()['exportada']` (`app/ponto/services/fechamento.py:1833-1875`).
- A causa c entre a lavratura e o fechamento online precisa ser estratificada antes de receber dona. A O219/BUG-LINHA-X-BADGE teve cura histórica dessa família (`app/docs/BACKLOG.md:1374,1687`), insuficiente para atribuir os resíduos atuais. A regra vigente destina o que chegou ao TXT ao DP, cadastro ao admin e motor à obra responsável (`app/docs/CORTES.md:713`, `app/docs/LEIS.md:124,160`).

**Arquivos e mãos**

- Recorte mínimo em `app/relatorios/pdf_espelho.py` e `app/relatorios/tests/test_janela_exata.py` = mão dupla, confirmado pela execução de `bin/mao_unica.py:200-238`.
- Incluir `app/ponto/services/espelho.py` = mão única. Caminhos contendo `celula`, mesmo sob `relatorios/`, também são classificados como mão única (`bin/mao_unica.py:23-34,200-238`).
- INTERVALO altera apuração de pausa/motor (`app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:702,708`).
- MOTOR altera pareamento, atribuição do dia e DiaPago (`app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704,710`).
- O317 altera materialização, regeneração e evento da batida (`app/docs/BACKLOG.md:1809`, `app/docs/CORTES.md:701`).
- DESLIGADO altera vínculo e geração/regeneração de células, condicionando O155 (`app/docs/BACKLOG.md:1509-1512,1604`).

O recorte mínimo do PDF evita cruzamento com os arquivos nomeados nessas obras. As quatro podem alterar os insumos consumidos pelo cartão. Os diffs efetivos dos construtores concorrentes estão [nao verificado].

**Perguntas de lei** — 0. L-002, L-004, L-095, L-099, L-092 e L-113, juntamente com o corte da O156, disciplinam a apresentação, a preservação do gravado e a atribuição por causa (`app/docs/LEIS.md:60,62,115,124,127,160`, `app/docs/PENDENTES_RONALD.json:68`). O resíduo da causa c exige diagnóstico de dados e encaixe técnico, conforme `CLAUDE.md:199-202`.

## 18/12 08:52 · sessao d51a3195afa2 · - · - · origem=Ronald (tmux)

- **Causa c** — para fonte `folha`, a expressão de x₃ equivale à diferença, em minutos, entre a soma das horas normais lavradas dos dias exibidos e o badge. A coluna lê `DiaPago` versão `motor`, tipo dia, por intervalo de datas, incluindo folga certa e folga-feriado. O badge lê `fechamento_lido`. `app/ponto/services/dia_pago.py:879-944`, `app/relatorios/cartao_pela_celula.py:55-70,105-109`.

- **Competência 10** — `fechamento_lido` devolve o gravado nas competências guardadas e deriva as demais pelos fatos. A guarda vigente contém setembro. A lápide de outubro documenta pagamento manual sem TXT em 25/11. A presença de `fonte=folha` não comprova exportação nem leitura do gravado. Situação atual de exportação [nao verificado]. `app/ponto/services/fechamento.py:22-52,767-781,2135-2143`.

- **Dona da diferença** — `BUG-LINHA-X-BADGE` já mede divergência entre lavratura e badge, com contador independente na exportada. A lavratura histórica da exportada pode preservar rubricas monetárias de outra idade, porque o retrato copia grade e ajustes. A causa material dos 186 colaboradores exige sonda. `app/folha/porta_export.py:247-293,458-529,735-757`, `app/ponto/services/dia_pago.py:440-476,496-535`.

- **Sonda** — para os 186 casos c, consultar o K6 por empresa, a guarda, o mensal gravado, o objeto de `fechamento_lido`, a soma da competência e a soma dos dias efetivamente impressos. Comparar normais, folga, folga-feriado, versões, carimbos e pertencimento à competência. Reusar `linha_x_badge` e `regua_das_linhas`, observando que comparam um par diferente de c. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1833-1855,2135-2143`, `app/ponto/services/dia_pago.py:583-603`, `app/folha/porta_export.py:258-293`, `app/ponto/models.py:379-385,469`.

- **Fonte única proposta** — projeção de minuto inteiro para a apresentação em `pdf_espelho.py`, preservando exatamente a equivalência de `_h(pago_h)` e reutilizada na coluna e na soma. Hoje `pago_h` é arredondado a duas casas, seguido do arredondamento para minuto dentro de `_h`. Arredondar diretamente o bruto pode mover números da coluna. `app/ponto/services/espelho.py:836-843`, `app/relatorios/pdf_espelho.py:327-338,604,677`.

- **Rodapé** — a tabela termina no laço de dias e segue para a legenda. O total histórico é o badge. `app/relatorios/pdf_espelho.py:438,674-731`, `app/docs/BACKLOG.md:1491,1605`.

- **RED b** — nenhum colNN individual de causa b no anexo [nao verificado]. A fixture existente traz normal zero e folga 3h30, com coluna 3h30 e relógio 12h20. Para um cartão de um dia com essa configuração, badge normal `—`, soma exibida 3h30 e linha folga trabalhada 3h30. `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:101-128`, `app/relatorios/pdf_espelho.py:327-338`.

- **Questão residual** — se a folga for apresentada como parcela aditiva do total, falta definir o tratamento do resíduo de arredondamento em dia que mistura trabalho normal e folga. A soma arredondada das parcelas pode diferir do minuto total exibido. O corte estabelece preservar a coluna, mas não define a atribuição do resíduo. `app/docs/BACKLOG.md:1605`, `app/ponto/services/dia_pago.py:940-944`.

## 18/12 08:41 · sessao fec00b3650d4 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: sondar a procedencia dos 22 alvos, curar a origem do mapa na c63 e decidir o alcance parcial | onde: app/ponto/motor_calculo_v2.py:2783

## 1. Origem da perda do dia julgado

**ACHADO: o mapa é construído antes de o motor concluir quais são os períodos efetivamente apuráveis. As duas operações recebem alimentações diferentes.** `app/ponto/motor_calculo_v2.py:944-971,505-559,2717-2727`.

### Caminho da carga até a pausa

1. O fechamento carrega `batidas_apuraveis`, excluindo as retratadas. `app/ponto/services/fechamento.py:833-844`, `app/ponto/turnos.py:2992-3024`.

2. `apurar_por_fatia` recorta as batidas pela vigência, pelo dono da célula e pelas bordas da fatia. Alimenta os papéis da ata e chama `motor.calcular_mes`. `app/ponto/services/fechamento.py:294-418`.

3. `_turnos_do_juiz` chama `turnos_de_batidas`, que pareia cópias, marca ecos de flush e utiliza os marcos do template e do DNA. Essa chamada ocorre sem `papel_por_minuto`. `app/ponto/motor_calculo_v2.py:944-959`, `app/ponto/turnos.py:1526-1544`.

4. `_dia_do_turno` constrói o mapa:

   ```python
   out.setdefault(localizar(b.timestamp), t.data_turno)
   ```

   Só entram batidas de **tipo gravado E**, pertencentes a turnos com entrada e dia definidos. A chave conserva segundos e microssegundos. `app/ponto/motor_calculo_v2.py:73-79,961-971`.

5. `montar_periodos` passa por `turnos_via_autoridade`, desta vez com os papéis da ata. Em seguida, `_periodos_pelo_marco` pode substituir os períodos pelo par reconhecido em `periodos_do_dia`. O adaptador recebe `Turno.data_turno`, mas entrega os pares como instantes de entrada e saída. `app/ponto/motor_calculo_v2.py:505-584,666-742,3211-3221,3584-3586`, `app/ponto/adaptador_motor.py:36-75`.

6. O laço procura `localizar(entrada)` no mapa anterior. `chave_da_pausa` exige simultaneamente a presença dessa chave e a procedência julgada da atribuição. Se falhar, entrega `(None, entrada_local)` à apuração da pausa. `app/ponto/motor_calculo_v2.py:2783-2830,2884-2885,2943-2948`.

### Causas permitidas pelo código

| Causa candidata | O que precisa ocorrer nos dados | Onde |
|---|---|---|
| **Papel invertido pela ata** | Batida gravada S reconhecida como entrada do período efetivo. O mapa publica apenas E gravadas. | `motor_calculo_v2.py:554-559,961-971`; `turnos.py:1390-1410` |
| **Entrada consumida pelo primeiro pareamento** | E absorvida como intervalo ou eco quando inexiste turno corrente, reaproveitada como entrada pelo caminho efetivo. | `turnos.py:1369-1408,1526-1544` |
| **Par substituído pela ata** | Ata explica as batidas, ambas as pontas reais são encontradas, e sua entrada não consta no mapa anterior. | `motor_calculo_v2.py:649-742` |
| **Herança de procedência civil** | A chave existe, porém o par herda o dia de um par anterior cuja origem era civil. | `motor_calculo_v2.py:2783-2828` |
| **Virada de vínculo** | Os dois juízos de borda confirmam o dia do par, mas sua entrada continua ausente do mapa da fatia. | `fechamento.py:343-394`; `motor_calculo_v2.py:2811-2828` |
| **Cauda R3** | A autoridade reconhece um trecho posicional cuja entrada não foi publicada no mapa. | `motor_calculo_v2.py:2919-2941` | [nao verificado]

**Hipóteses que exigem evidência adicional:**

- **Portaria ou retratação:** a exibição admite batidas retratadas. A carga do fechamento as exclui. Uma inclusão regularizada válida participa normalmente do lote. A procedência da marcação só explica o furo se provocar uma das divergências acima. `app/ponto/models.py:12-72`, `app/ponto/turnos.py:2992-3024`.
- **Edição:** teria de produzir divergência de papel, geometria ou identidade da ponta efetivamente aceita. A edição concreta nos 22 alvos está [nao verificado].
- **Arredondamento:** a ata usa o minuto para localizar a batida original. As duas pontas precisam corresponder a batidas reais para a substituição ser aceita. Havendo colisão de minuto, é necessário verificar qual instante foi selecionado. `app/ponto/motor_calculo_v2.py:641-695`.
- **Par fechado somente pelo motor:** a divergência de fechamento, isoladamente, é insuficiente. O mapa também publica E pertencentes a turnos abertos. A entrada precisa estar ausente ou ter sua procedência rejeitada. `app/ponto/motor_calculo_v2.py:961-971,2783-2828`.

### Limitação do x_1

O `x_4` guarda as chamadas pela chave `(competência, colab_id, str(dia))`. Todas as ocorrências `None` daquele colaborador na competência são recuperadas para cada data procurada. Isso explica a repetição do trecho 13→14 nos cinco alvos do pk922 e do trecho do dia 20 nos dois alvos do pk446. `x_4_sonda.txt:26-37,47-51`, `x_1_rastro.txt:14-26,38-44`.

O dado fornecido registra 22 dias-alvo e 17 colaboradores, com aproximadamente 143 minutos de HE50 nos três casos B. A entrada exata causadora de cada ocorrência e sua causa individual permanecem [nao verificado]. `x_1_rastro.txt:1-60`.

## 2. Por que a lavra encontra a data

A lavra recebe outra representação da atribuição, produzida pelo próprio laço.

- O motor resolve `data_jornada` pelo mapa, pela herança, pela confirmação da virada ou pela degradação para a data civil. `app/ponto/motor_calculo_v2.py:2795-2830`.
- Publica essa data em `_dia_jornada_por_periodo[id(periodo)]` e em `resultado.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:2959,3188`.
- O fechamento compõe os mapas das fatias e entrega o resultado à lavra. `app/ponto/services/fechamento.py:431-440,1435-1451`.
- `_dia_de` lê o mapa pelo identificador do período e `lavrar` escreve `DiaPago.data`. `app/ponto/services/dia_pago.py:109-131,198,250,262,276,377`.

A data lavrada pode, portanto, existir mesmo quando sua procedência julgada está ausente. A presença da célula nesse dia não basta para autorizar o cadastro da pausa. `app/ponto/motor_calculo_v2.py:2061-2105,2783-2830`.

**C1 e c62 continuam corretas.** Seus testes exigem ausência de desconto cadastral quando o dia está efetivamente sem julgamento ou resulta de herança civil. A falha investigada está na alimentação anterior à chave, quando uma resposta válida já existe e ainda precisa chegar ao mapa. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`, `app/ponto/motor_calculo_v2.py:734-742,961-971`.

## 3. Cura mínima na origem

A cura depende do ramo confirmado pela sonda.

1. **Entrada reconhecida com tipo gravado S:** publicar também a própria `Turno.entrada.timestamp` quando a autoridade a reconheceu, preservando as E internas que outros leitores utilizam. `app/ponto/motor_calculo_v2.py:961-971,2919-2941`.

2. **Divergência de alimentação:** aproveitar o papel da ata já presente no ato do fechamento. `papel_por_minuto_da_ata` tem caminho para devolver a alimentação do ato. `app/ponto/services/fechamento.py:397-413`, `app/ponto/turnos.py:1583-1591`.

3. **Par substituído pela ata:** publicar sua entrada real e o dia da célula no mapa existente no mesmo ato que aceita o par. `app/ponto/motor_calculo_v2.py:666-742`.

4. **Par emitido pela geometria:** transportar o `data_turno` que a autoridade já entregou ao adaptador, aproveitando o mapa existente. Diante de dois dias julgados divergentes, é necessário estabelecer qual resposta tem autoridade. `app/ponto/adaptador_motor.py:36-75`, `app/ponto/motor_calculo_v2.py:944-971`.

5. **Virada ou R3:** se confirmados, transportar a procedência da resposta já obtida pelo ramo que reconhece o par. `app/ponto/motor_calculo_v2.py:2811-2828,2919-2941`.

### Arquivos candidatos

- `app/ponto/motor_calculo_v2.py:505-584,734-742,944-971`.
- `app/ponto/adaptador_motor.py:36-75`, se o adaptador estiver descartando a resposta necessária.
- `app/ponto/turnos.py:1526-1544`, se a divergência estiver na alimentação do juiz.
- `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134,648-705`.

O conjunto mínimo definitivo depende do resultado da sonda [nao verificado].

### Outros leitores atingidos

| Leitor | Possível efeito da correção |
|---|---|
| Filtro de substituição pela ata | Seleção do período a substituir. `app/ponto/motor_calculo_v2.py:734-739` |
| Janela L-097 | Marcos efetivos e base da HE. `app/ponto/motor_calculo_v2.py:1690-1721` |
| L-084 | Cadastro × realidade e diagnóstico diário. `app/ponto/motor_calculo_v2.py:1743-1785,2367` |
| Feriado, folga e competência | Atribuição do par ao dia. `app/ponto/motor_calculo_v2.py:2795-2874,3249,3610` |
| DSR e pontualidade | Agrupamento diário e semanal. `app/ponto/motor_calculo_v2.py:3049,3109,3164-3189` |
| HE comercial e partido | Agregação pelo dia da jornada. `app/ponto/motor_calculo_v2.py:3385,3676` |
| Lavra | Data e valores publicados por período. `app/ponto/services/fechamento.py:1451`, `app/ponto/services/dia_pago.py:198` |

O DIFF desses leitores deve integrar a conferência da c63. Sua variação numérica concreta está [nao verificado].

## 4. Sonda de procedência

A sonda abaixo utiliza `pares_atribuidos` e `trechos_abertos_por_dia` para correlacionar a chamada `None` com o dia realmente atribuído pelo motor. Captura também a geometria anterior à substituição pela ata, os carimbos das batidas e a rejeição por herança civil. `app/ponto/motor_calculo_v2.py:2783-2830,2884-2885,2940-2948`.

Utiliza o mesmo insumo e a mesma proteção de leitura do x_4. Código proposto, execução [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import json
from bisect import bisect_left
from unittest.mock import patch
from django.conf import settings
from django.db import connection, transaction
import ponto.motor_calculo_v2 as m
from ponto.services import dia_pago
from ponto.services.fechamento import recalcular_fechamento_mes

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

with open('/sombra/intervalo_naovistos.json') as arq:
    alvo = {(s[1], s[2], s[3]) for s in json.load(arq)}

real_i = m.MotorBase._intervalos_da_jornada
real_g = m.turnos_via_autoridade
real_p = m._periodos_pelo_marco
real_mes = m.MotorBase.calcular_mes
loc = m.localizar
vistos, geo, pares_antes = set(), {}, {}
mes = [None]

def par(e, s):
    return loc(e), loc(s)

def bat(b):
    if b is None:
        return None
    campos = (
        'pk', 'timestamp', 'tipo', 'origem', 'tipo_registro',
        'is_intervalo', 'retratada_em', '_intra_dur',
        '_eco_flush', '_papel_ata',
    )
    return {k: getattr(b, k, None) for k in campos}

def turnos_com_ponta(turnos, e):
    return [
        [t.data_turno, bat(t.entrada), bat(t.saida),
         [bat(b) for b in t.batidas]]
        for t in turnos or ()
        if any(loc(b.timestamp) == e for b in t.batidas)
    ]

def g(self, batidas):
    r = real_g(self, batidas)
    geo[id(self)] = r
    return r

def p(self, batidas, trio):
    pares_antes[id(self)] = {par(e, s) for e, s in trio[0]}
    return real_p(self, batidas, trio)

def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    r = real_i(self, dia, pares, reconhecidos, escala,
               vinculo, pausas_posicionais)
    if dia is not None:
        return r

    f = sys._getframe(1)
    while f and f.f_code is not real_mes.__code__:
        f = f.f_back
    if f is None:
        return r

    l = f.f_locals
    atribuidos = {
        par(e, s): d for e, s, d, *_ in l['pares_atribuidos']
    }
    for d, trechos in l['trechos_abertos_por_dia'].items():
        for e, s, *_ in trechos:
            atribuidos.setdefault(par(e, s), d)

    cid = getattr(vinculo, 'colaborador_id', None)
    cid = cid or self._colab_do_calculo
    mapa = l['_dia_turno_juiz']
    chaves = sorted(mapa)
    juiz = l['_turnos_juiz']
    finais = {par(e, s) for e, s in l['periodos']}

    for (entrada, saida, *_), medida in zip(pares, r):
        e, s = par(entrada, saida)
        k = (mes[0], cid, str(atribuidos.get((e, s))))
        if k not in alvo:
            continue

        vistos.add(k)
        n = bisect_left(chaves, e)
        jb = [b for b in getattr(juiz, 'batidas', ())
              if loc(b.timestamp) == e]
        jt = turnos_com_ponta(juiz, e)
        causas = []

        if e in l['entradas_com_dia_civil']:
            causas.append('procedencia civil')
        if e not in mapa:
            causas.append('chave ausente')
        if jb and all(b.tipo != 'E' for b in jb):
            causas.append('tipo gravado diferente de E')
        if jb and not jt:
            causas.append('batida fora dos turnos do juiz')
        if jt and all(t[1] is None for t in jt):
            causas.append('somente turno sem entrada')
        if not jb:
            causas.append('instante ausente no lote do juiz')

        fonte = 'R3'
        if (e, s) in finais:
            fonte = ('geometria compativel'
                     if (e, s) in pares_antes.get(id(self), set())
                     else 'substituicao pela ata')

        print(json.dumps(dict(
            alvo=k, vinculo=getattr(vinculo, 'pk', None),
            fatia=[l['data_ini'], l['data_fim']],
            par=[e, s], chave=e, dia_mapa=mapa.get(e),
            vizinhas=[(q, mapa[q])
                      for q in chaves[max(0, n-2):n+3]],
            causa=causas, fonte_par=fonte,
            batidas_juiz=[bat(b) for b in jb],
            turno_juiz=jt,
            turno_motor=turnos_com_ponta(geo.get(id(self)), e),
            desconto=medida.desconto,
            indenizacao=medida.indenizado,
        ), default=str))
    return r

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute('SET TRANSACTION READ ONLY')
    with (
        patch.object(m, 'turnos_via_autoridade', g),
        patch.object(m, '_periodos_pelo_marco', p),
        patch.object(m.MotorBase, '_intervalos_da_jornada', i),
        patch.object(dia_pago, 'lavrar', lambda *a, **k: 0),
    ):
        for mes[0] in (10, 11):
            ids = sorted({cid for mm, cid, _ in alvo
                          if mm == mes[0]})
            recalcular_fechamento_mes(
                mes[0], 2026, colaborador_ids=ids,
                somente_leitura=True, retornar_objeto=True,
                propagar_falha=True,
            )

print('FIM alvo=%d vistos=%d faltam=%s' %
      (len(alvo), len(vistos), sorted(alvo - vistos)))
```

O fechamento da investigação exige que a sonda encontre os 22 dias e identifique quantos pares sem procedência pertencem a cada um. A quantidade de pares distintos está [nao verificado].

## 5. Flag True e jornada de até quatro horas

O gabarito do dia interrompido sem pausa batida, até 240 minutos, sem oportunidade de gozo da pausa devida, é **indenização zero**. O piso é zero inclusive nas quatro horas exatas, e a L-031 indeniza somente o suprimido. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`, `app/escala/models.py:6-20`.

| Classe A/True | Dias | Gabarito sob essas condições |
|---|---:|---|
| Entrou depois | 1 | I = 0 |
| Entrou no meio | 1 | I = 0, se não houve oportunidade de gozar a pausa devida |
| Saiu antes | 3 | I = 0 |
| Sem par fechado | 1 | I = 0 |

`x_2_classes.txt:2-8`, `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`.

**Ressalva do sexto dia:** o corte trata expressamente a duração sem horário e a impossibilidade de gozo. Para a entrada no meio da janela fixa, sua aplicação pressupõe que a fração alcançada não tornou exigível uma pausa contratual. O bruto efetivo, a ausência de pausa batida e essa oportunidade concreta estão [nao verificado].

Na c62, `dia_curto_sem_batida` está limitado a `por_duracao`. A janela fixa pode, portanto, gerar devido de 60 minutos e indenização, mesmo num par de duração reduzida. `app/ponto/motor_calculo_v2.py:2033-2059,2133-2140,2165-2176`.

Pela premissa fornecida de zero dias True com janela inteira contida nas quatro horas, aquela hipótese do x_3 encontra-se sem caso na amostra. Há uma limitação no recorte fornecido: as classes exibidas somam 232 dias, enquanto o cabeçalho informa 259 vistos. Os 27 restantes estão [nao verificado]. `x_2_classes.txt:1-24`.

## 6. Pausa parcialmente alcançada, flag False

**LACUNA quanto à quantidade descontável. DECIDIDO PELA LEI L-031 + L-032 quanto à proibição de a própria pausa gerar HE.** `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

### Candidatas examinadas

| Regra | Resposta e limite |
|---|---|
| L-032 | Determina o desconto cadastrado. A ressalva posterior do corte de turno curto deixa indeterminado quanto descontar quando a oportunidade foi parcial. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:708` |
| INTERVALO-PRE-ASSINALADO-CONTRATO-V2 | Manda deduzir o cadastrado. Carece de definição sobre alcance parcial. `app/docs/PROMPTS.md:2901`, `app/docs/BACKLOG.md:2903` |
| L031-E-PARADAS | Reafirma False sem HE e sem indenização para pausa não batida. Carece de regra quantitativa para interseção parcial. `app/docs/PROMPTS.md:3419` |
| O49 | Dedução do intervalo cadastrado faltante. A ressalva de impossibilidade do corte posterior continua exigindo interpretação. `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:708` |
| L-031 complemento | Determina o déficit da pausa efetivamente batida, inclusive com flag False. A hipótese é distinta da pausa apenas pré-assinalada e parcialmente alcançada. `app/docs/LEIS.md:80` |
| ORACULO-E6-R1-NOTURNO-L032-0712-1040 | Determina o horário em que posicionar a pausa. Carece de regra para a quantidade quando só parte da janela foi alcançada. `app/docs/PROMPTS.md:3629` |
| L-020, L-093, L-097 e L-131 | Disciplinam a origem do cadastro, a pontualidade, as pontas de HE e o destinatário da indenização, respectivamente. `app/docs/LEIS.md:71,113,117,154` |
| INTERVALO-LEIS-1-4-2611 | Registra quatro leis respondidas. Seus conteúdos literais estão [nao verificado]. `app/docs/PROMPTS.md:3026` |

### Consequência para HE

A c62 desconta a interseção com a janela. `_limite_com_suprimido` recompõe o limite pelo suprimido indenizado, limitado ao intervalo já descontado do previsto. Com flag False e ausência de indenização, pode aparecer uma diferença de HE decorrente da assimetria entre previsto e realizado. `app/ponto/motor_calculo_v2.py:1992-2031,2150-2176`.

A lei veda atribuir HE à própria pausa. A classificação da fração não descontada como pausa ou trabalho efetivo exige a decisão de alcance ainda ausente. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

O teste atual fixa uma interseção de 30 minutos diante de uma janela de 75. Esse é o comportamento escolhido na c62, com gabarito parcial ainda pendente de decisão de lei. `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`.

## 7. Contrato c63 — cláusulas decididas

### D1. A pausa recebe o dia da entrada efetivamente julgada

**RED:** pelo caminho real de montagem dos períodos, uma entrada reconhecida pela ata, gravada como S, deve receber o dia julgado. Com janela integralmente alcançada de 60 minutos e flag False, descontar 60, indenizar zero e excluir a HE atribuível à pausa. Conferir a publicação do mesmo dia na lavra. `app/ponto/motor_calculo_v2.py:505-584,734-742,961-971`, `app/docs/LEIS.md:79-82`.

Acrescentar a variante de geometria, virada ou R3 que a sonda confirmar [nao verificado].

### D2. Ausência genuína de julgamento

**RED:** conservar as duas entradas sem dia julgado como apurações independentes. Conservar também a rejeição da herança de origem civil. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

### D3. Turno curto sem pausa exigível

**RED:** flag True, janela 12h–13h, turno de 34, 180 ou 240 minutos encerrado antes das 12h, sem pausa batida. Devido, desconto, suprimido e indenização iguais a zero. Incluir entrada depois da pausa e dia sem par fechado, sem gerar indenização fictícia. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

### D4. Flag False sem alcance da pausa

**RED:** 08h–11h, janela 12h–13h. Trabalhado 180, desconto zero, indenização zero. Preservar a dedução integral quando toda a pausa está alcançada e é aplicável. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.


[truncado em 20000 de 22393 caracteres]

## 18/12 08:39 · sessao edc289a1ecc8 · CASO-DE-ORIGEM-1812-0825 · leitura · origem=Code

RESUMO: achado | proximo: completar os casos sem pessoa/dia/competencia e incorporar as linhas nas obras donas | onde: app/docs/BACKLOG.md:2903

As competências inferidas seguem a janela de 21 a 20 da L-026. O eventual corte diferente cadastrado por empresa é [nao verificado]. Os laudos originais referenciados em `logs/` não estão disponíveis para conferência independente [nao verificado]. (app/docs/LEIS.md:77; app/ponto/janelas.py:63)

## Obras vivas prioritárias

- INTERVALO-PRE-ASSINALADO-CONTRATO — CASO-DE-ORIGEM: col868, 14/11/2026, comp 11; col934, 15/11/2026, comp 11 -> intervalo cadastrado pré-assinalado sem batidas de pausa: deduzir os 60 min, zero intrajornada indenizada e zero HE decorrente dessa ausência de marcação. Existência de pausa efetivamente batida nesses dois dias [nao verificado]. L-031, L-032 e corte V2. (app/docs/RELATO-ARQUIVO.md:48548; app/docs/BACKLOG.md:2903; app/docs/LEIS.md:79-82)

- MOTOR-LE-O-TURNO — CASO-DE-ORIGEM: col129 e col155, domingos de 25/10 a 29/11/2026, comps 11 e 12 -> entrada 17:30 pertence à jornada do domingo, com saída na segunda-feira. As quatro horas anteriores ao marco chegam à Gestão de HE. Teto previsto + 4h gera aviso, limite de 26h permanece. Dez ocorrências registradas, distribuição individual por domingo [nao verificado]. L-085 e corte TETO-VIRA-AVISO-1712-1805. (app/docs/CORTES.md:707,710,714; app/docs/LEIS.md:119)

- O317 — CASO-DE-ORIGEM: col516, 22/10/2026, comp 11 -> duas perguntas validadas sem plantio da célula 137166 entram pela porta oficial com hora já validada, trilha e uma única lavratura da competência após o ato. L-007 e corte O306-PASSIVO. (app/docs/RELATO-ARQUIVO.md:49571; app/docs/BACKLOG.md:1809; app/docs/PROMPTS.md:1260; app/docs/LEIS.md:65)

- DESLIGADO-PORTA-DO-CHAMADO — CASO-DE-ORIGEM: [caso nao escrito] faltam dias e identificação individual dos 31 chamados dos quatro desligados da comp 11 -> portas consultam `esta_desligado`, perguntas sem veredito encerram pelo desligamento com trilha, S89 permanece informativo ao DP. Corte DESLIGADO-PORTA-DO-CHAMADO-2711-1655. (app/docs/BACKLOG.md:2351,2365; app/docs/PROMPTS.md:3163)

- PREVISTO-ZERADO-SEM-GUARDA — CASO-DE-ORIGEM: col612 e col935, ato de 04/12/2026, comp 09 -> edição do vínculo preserva os carimbos do fechamento guardado. Escrita excepcional pela REGEN autorizada, com trilha. L-092, L-113 e corte RESPOSTA-09-0512-2305. (app/docs/BACKLOG.md:1533; app/docs/PROMPTS.md:3554; app/docs/LEIS.md:127,161)

- UI-SETAS-CLASSE — CASO-DE-ORIGEM: [caso nao escrito] laudo de tela de 21/11, itens UI-01 a UI-08, UI-12 e UI-13. Faltam pessoa, dia do fato e competência -> Up respeita a hierarquia, Back retorna à origem pelo mecanismo de voltar. Corte UI-SETAS-2111-1520. (app/docs/BACKLOG.md:3380; app/docs/PROMPTS.md:2743,2747)

- PORTA-DO-EXPORT-SEM-BECO — CASO-DE-ORIGEM: [caso nao escrito] recusa do TXT da comp 11 em 17/11 por ausência de carimbo diário; faltam pessoas e dias nominais -> medir em segundo plano no clique, publicar estado e resultado por empresa/competência. HE pendente retém somente o colaborador correspondente. L-097 e cortes RESPOSTAS-1711-1005 e HE-RETEM-SO-O-COLAB-1712-1445. (app/docs/RELATO-ARQUIVO.md:45296; app/docs/BACKLOG.md:2513; app/docs/CORTES.md:620,703; app/docs/LEIS.md:117)

- O122-ETAPA-2 — nao nasceu de caso. Origem no plano de reformulação da tela de escalas, com filtro universal pelo universo de vínculos vigentes. (app/docs/BACKLOG.md:1916; app/docs/PROMPTS.md:1524; app/docs/LEIS.md:60)

- COMPETENCIA-PAGA-UM-JUIZ — nao nasceu de caso individual. Origem no corte de autoridade única para competência entregue, incluindo pagamento fora do sistema. (app/docs/BACKLOG.md:2531; app/docs/CORTES.md:606; app/docs/LEIS.md:60,161)

- VAO-DA-JORNADA-JUIZ — nao nasceu de caso. Origem no censo do derivador de dia da jornada pelo vão de seis horas. (app/docs/BACKLOG.md:2397; app/docs/PROMPTS.md:3545,3609)

- EC141-JORNADA-42H-1012-1110 — nao nasceu de caso. Origem no corte de vigência da jornada de 42h desde 16/12/2026, abrangendo os dias 16 a 20 da comp 12. (app/docs/BACKLOG.md:2011; app/docs/PROMPTS.md:3651,3751)

- RECALCULO-APAGA-APROVACAO — CASO-DE-ORIGEM: [caso nao escrito] defeito B8 do encerramento da PAR, faltam pessoa, dia e competência -> recálculo concorrente preserva a aprovação humana e atualiza os números de sua responsabilidade. L-007 e corte PAR-ENCERRA-1712-1430. (app/docs/BACKLOG.md:3346; app/docs/CORTES.md:701; app/docs/LEIS.md:65)

- NOTURNO-NAO-APURADO — CASO-DE-ORIGEM: col174, 11/11/2026, comp 11 -> pares fechados de turno aberto recebem o adicional noturno correspondente ao mesmo trabalho reconhecido, pela régua cadastrada. Valor exato devido [nao verificado]. L-035 e corte NOTURNO-NAO-APURADO-MOTOR-2311-1620. (app/docs/RELATO.md:10759,10761; app/docs/PROMPTS.md:2836; app/docs/LEIS.md:85)

## Demais obras abertas com caso identificado

- LAUDO-[nome]-COL94-1610 — CASO-DE-ORIGEM: col94, 16/10/2026, comp 10 -> batida #129417 exerce o papel de saída pelo juiz do par. Pergunta viva permanece alcançável mesmo com disputa encerrada. Escolha entre 18:54 e 19:01 exige decisão humana. L-002 e L-007. (app/docs/BACKLOG.md:874; app/docs/CORTES.md:473-474; app/docs/LEIS.md:60,65)

- COBPARC-ATA-DEFASADA-09 — CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 -> 660 min devidos contra 599 do código; diferença de ESTRUTURA encaminhada ao DP, respeitada a guarda da 09. L-099 e L-092. (app/docs/BACKLOG.md:928,1369; app/docs/LEIS.md:124,127)

- MOTOR-PASSA-O-TURNO-A-VOLTA — CASO-DE-ORIGEM: col911, 06/10/2026, comp 10 -> volta do intervalo julgada no contexto do turno inteiro, pela L-084. (app/docs/BACKLOG.md:951; app/docs/LEIS.md:118)

- O261-COMPLEMENTO-[nome] — CASO-DE-ORIGEM: col292, 21/09/2026, comp 10 -> perguntas #34412 e #51322 alcançáveis pelo canal correspondente e materialização com resposta e veredito. L-007 e L-120. (app/docs/BACKLOG.md:954; app/docs/LEIS.md:65,143)

- COBPARC-FILA-H10-COL926 — CASO-DE-ORIGEM: col926, 03/09/2026, comp 09 -> divergência de BATIDA entregue à Pauta DP. L-099 e L-092. (app/docs/BACKLOG.md:1007; app/docs/LEIS.md:124,127)

- O261-V-FASE-NA-LISTA — CASO-DE-ORIGEM: col451, 23/10/2026, comp 11 -> fase deslocada em 12x36 é CADASTRO, encaminhada à lista do administrador. L-099. (app/docs/BACKLOG.md:1153; app/docs/PROMPTS.md:1658; app/docs/LEIS.md:124)

- DONO-NAO-VE-FASE-DESLOCADA — CASO-DE-ORIGEM: col451, 21/10, 25/10 e 27/10/2026, comp 11 -> classificar os dias como CADASTRO pela fase deslocada. L-099. (app/docs/BACKLOG.md:1155; app/docs/LEIS.md:124)

- FOLGA-TRABALHADA-RESOLVE — CASO-DE-ORIGEM: col502, 10/10/2026, comp 10 -> chamado #35892 resolvido pela decisão humana com marcas pares ordenadas E/S, trilha e recusa motivada se quantidade ímpar. L-007. (app/docs/BACKLOG.md:1156; app/docs/LEIS.md:65)

- COL309-09-RECALCULO-DEPOIS-DO-ADMIN — CASO-DE-ORIGEM: col309, 23/08, 04/09, 06/09 e 11/09/2026, comp 09 -> administrador decide os quatro dias pela tela; fechamento recalculado pela porta autorizada. L-092 e aval 30/10. (app/docs/BACKLOG.md:1183; app/docs/LEIS.md:127,161)

- PORTAO-DE-FATURAMENTO — CASO-DE-ORIGEM: col204, 29/09/2026, comp 10 -> administrador tem porta para declarar o turno autorizado da tarde e resolver a retenção. L-120. (app/docs/BACKLOG.md:1219; app/docs/LEIS.md:143)

- GRUPO-1-DATA-SAIDA-ESPERADA — CASO-DE-ORIGEM: col949, 13/10 e 14/10/2026, comp 10 -> saída esperada pelo vínculo do dia, considerando a troca do noturno para o diurno. L-002. (app/docs/BACKLOG.md:1220; app/docs/LEIS.md:60)

- [nome]-NOTURNO-DIA-CIVIL — CASO-DE-ORIGEM: col960, 30/09/2026, comp 10 -> entrada #116594 pertence à jornada iniciada em 30/09; plantio indevido em folga encaminhado ao administrador para retratação. L-085 e L-099. (app/docs/BACKLOG.md:1222; app/docs/LEIS.md:119,124)

- GATE10-ESTRUTURA-EM-4-RUBRICAS-DA-10 — CASO-DE-ORIGEM: col79, 29/09/2026, comp 10 -> divergência de 4,25h na rubrica 8069, dono ESTRUTURA. Resultado líquido definitivo [nao verificado]. L-099. (app/docs/BACKLOG.md:1241; app/docs/LEIS.md:124)

- VIGENCIA-SOBREPOSTA-COL515 — CASO-DE-ORIGEM: col515, 22/08 a 01/09/2026, comp 09 -> preservar histórico dos vínculos inativos e recusar reativação que crie sobreposição. Corte de 20/11. (app/docs/BACKLOG.md:1261; app/docs/PROMPTS.md:2698)

- COL882-O-PROXIMO-COL515 — CASO-DE-ORIGEM: col502, 21 a 25/08/2026, comp 09 -> lacuna de vigência encaminhada ao cadastro para decisão sobre qual vínculo cobre os cinco dias. L-099. (app/docs/BACKLOG.md:1301; app/docs/LEIS.md:124)

- DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO — CASO-DE-ORIGEM: col900, 01/09/2026, comp 09 -> disputa #4418 com zero perguntas vivas deve ser encerrada pela porta. L-007. (app/docs/BACKLOG.md:1297; app/docs/LEIS.md:65)

- CHAMADO-NASCE-EM-EXPORTADA — CASO-DE-ORIGEM: col900, 01/09/2026, comp 09 -> chamado #27308 deve obedecer à autoridade de competência entregue e à guarda vigente. Destino individual definitivo depende da regra aplicável à abertura. (app/docs/BACKLOG.md:1296; app/docs/LEIS.md:160-161)

- BO-354 — CASO-DE-ORIGEM: col354, 23 a 25/09/2026, comp 10 -> perguntas P36049/P36550 indevidas diante dos quatro marcos atendidos; P35636 deve cobrar o marco de volta faltante. L-087. (app/docs/BACKLOG.md:1320; app/docs/LEIS.md:184)

- PAR-NAO-ADJACENTE — CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 -> conservar o par externo reconhecido pelo juiz, 660 min, absorvendo o interno conforme LEI-PAR-ANINHADO. (app/docs/BACKLOG.md:1369)

- O105 — CASO-DE-ORIGEM: col881, 02/09/2026, comp 09 -> TXT reproduz o valor da fonte gravada autorizada; divergência entre uma falta e meia falta encaminhada para apuração pelo DP. L-002 e L-092. (app/docs/BACKLOG.md:1423; app/docs/LEIS.md:60,127)

- PREVISTO-EM-DUAS-[nome] — CASO-DE-ORIGEM: col221, 01/10/2026, comp 10 -> previsto de 660 min pela autoridade do cadastro, realizado parcial de 139 min, mantida a distinção entre essas grandezas. L-002 e L-093. (app/docs/BACKLOG.md:1453; app/docs/LEIS.md:60,113)

- FOLGA-TRABALHADA-TRES-NUMEROS — CASO-DE-ORIGEM: col882, 21, 23, 25, 27, 29/09 e 01/10/2026, comp 10 -> confirmar a vigência e a fase antes de classificar os plantões como folga trabalhada. Dono CADASTRO. L-099. (app/docs/BACKLOG.md:1459; app/docs/LEIS.md:124)

- LOTE-1-PENDENTES — CASO-DE-ORIGEM: col935, 05 e 06/09/2026, comp 09 -> batidas anteriores à admissão e 9,11h noturnas apresentadas ao DP para decisão. L-099. (app/docs/BACKLOG.md:1456; app/docs/LEIS.md:124)

- O50-COMPLEMENTO-LAUDO-1311 — CASO-DE-ORIGEM: col373, desligamento 31/10/2026, comp 11 -> cessar previsão após fim do vínculo, preservar último turno trabalhado e marcas anteriores. L-021 e corte LEI-DESLIGADO-NAO-TRAVA. (app/docs/BACKLOG.md:1512,740; app/docs/LEIS.md:72)

- O51b — CASO-DE-ORIGEM: col39, 24/08/2026, comp 09 -> coluna de saída antecipada lê o valor da autoridade da folha. RED original de 300 min deixou de reproduzir; valor atual do dia [nao verificado]. L-002. (app/docs/BACKLOG.md:1551; app/docs/RELATO-ARQUIVO.md:6850-6854; app/docs/LEIS.md:60)

- O88 — CASO-DE-ORIGEM: col599, 02, 04, 06 e 08/09/2026, comp 09 -> reconhecer os pares completos e encaminhar o horário integralmente deslocado ao Cadastro x Realidade. L-084. (app/docs/BACKLOG.md:1564; app/docs/LEIS.md:118)

- O172 — CASO-DE-ORIGEM: col369, 26 e 27/09/2026, comp 10 -> identidade da impressão dos insumos distingue os dois dias ou tem a exceção expressamente fundamentada. Corte da obra e L-002. (app/docs/BACKLOG.md:1623; app/docs/LEIS.md:60)

- O229 — CASO-DE-ORIGEM: col51, 24/09/2026, comp 10; col204, 29/09/2026, comp 10 -> as pontas de saída de 116 e 130 min chegam à lista correspondente da Gestão de HE. L-097. (app/docs/BACKLOG.md:1662; app/docs/LEIS.md:117)

- O215 — CASO-DE-ORIGEM: col382, 20/09/2026, comp 09 -> jornada de 389 min pertence ao dia de início e a diferença pago/devido chega à Pauta DP. L-085 e L-092. (app/docs/BACKLOG.md:1663; app/docs/LEIS.md:119,127)

- O270 — CASO-DE-ORIGEM: col881, 23/08/2026, comp 09; col123, 08/09/2026, comp 09; col138, 10/09/2026, comp 09 -> indenizar o suprimido devido na jornada efetiva superior a 4h e até 6h, observada a convenção cadastrada. Valor individual [nao verificado]. CLT art. 71 e corte de 13/10. (app/docs/BACKLOG.md:1752)

- O276 — CASO-DE-ORIGEM: col243, 24/08/2026, comp 09; col556, 14/09/2026, comp 09; col945, 12/09/2026, comp 09 -> julgar os pares longos pelo juiz do turno e pelo corte vigente de 26h, com aviso de duração acima do teto e decisão sobre HE. Corte TETO-VIRA-AVISO-1712-1805. (app/docs/BACKLOG.md:1758; app/docs/CORTES.md:710)

- CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES — CASO-DE-ORIGEM: col518, 21/07/2026, comp 08 -> com plantio zero, separar a variação causada pela regeneração e relavratura. L-003. (app/docs/BACKLOG.md:1825; app/docs/RELATO-ARQUIVO.md:43954; app/docs/LEIS.md:61)

- BO-CARTAO-ESTRELA-X-REALIZADO — CASO-DE-ORIGEM: col1128, 29/08/2026, comp 09 -> saída de 06:32 integrante do par reconhecido e realizado de 9h03 representados coerentemente. L-037 e L-038. (app/docs/BACKLOG.md:1826; app/docs/LEIS.md:87-88)

- BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 — CASO-DE-ORIGEM: col1128, 29/08/2026, comp 09 -> estrela de órfã corrigida na fonte do pareamento; noturno pela régua CLT aplicável à jornada. L-035 e L-002. (app/docs/BACKLOG.md:1832; app/docs/LEIS.md:60,85)

- FALTA-EM-FOLGA-VIRA-NUNCA-BATEU — CASO-DE-ORIGEM: col268, 12/08/2026, comp 08 -> folga sem jornada exigível; lançamento incompatível encaminhado ao cadastro, sem acusação de nunca bateu por esse motivo. L-088 e L-099. (app/docs/BACKLOG.md:1873; app/docs/LEIS.md:122,124)

- O249-RETRATADOR-NO-DIA-IMPERFEITO — CASO-DE-ORIGEM: col112, 13/10/2026, comp 10; col962, 25/09/2026, comp 10 -> pares de 23s e 14s julgados pelo predicado de par-relâmpago, com retratação pela porta se comprovada a condição. L-030 e L-007. (app/docs/BACKLOG.md:1890; app/docs/LEIS.md:65,78)

- LOTE-VAZA-ENTRE-COLABS — CASO-DE-ORIGEM: col922, 21/09/2026, comp 10 -> lavratura em lote igual à individual, com os 7,86h reconhecidos pela autoridade. L-002. (app/docs/BACKLOG.md:1907; app/docs/LEIS.md:60)

- EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO — CASO-DE-ORIGEM: col868, 06/10/2026, comp 10; 24/10/2026, comp 11 -> chamados #29292 e #34548 julgados pelo marco da jornada que lhes pertence, reconhecendo batidas existentes. L-085 e L-061. (app/docs/BACKLOG.md:1914; app/docs/LEIS.md:97,119)

- ATA-X-TURNO-PAUSA — CASO-DE-ORIGEM: col841, 20/10/2026, comp 10 -> reconhecer pausa efetiva de 21:44 a 22:41 e realizado de 681 min conforme juiz do turno. L-002 e L-032. (app/docs/BACKLOG.md:1930; app/docs/LEIS.md:60,82)

- V-FASE-FILA-DONO-DEPENDE-DA-JANELA — CASO-DE-ORIGEM: col451, 10/10/2026, comp 10 -> dono CADASTRO permanece estável quando a janela de consulta avança. L-099. (app/docs/BACKLOG.md:1973,1976; app/docs/LEIS.md:124)

- V-FASE-DONO-AS-OF — CASO-DE-ORIGEM: col451, 10/10/2026, comp 10 -> CADASTRO pela última lavra que cobriu aquele dia, com nova lavra se o fato mudar. Corte de 30/10. (app/docs/BACKLOG.md:1976)

- CL14-FERIADO — CASO-DE-ORIGEM: col968, 02 e 15/11/2026; col334, 02/11/2026; col1036, 20/11/2026, comp 11 -> distinguir feriado trabalhado devido de cadastro incorreto pelo vínculo e posto vigentes. L-086 e L-099. Dono individual definitivo [nao verificado]. (app/docs/BACKLOG.md:2118; app/docs/LEIS.md:124)

- MOTOR-LE-O-TURNO-DIA-DO-PAR — CASO-DE-ORIGEM: col922, 29/10/2026, comp 11; col1010, 05/11/2026, comp 11 -> atribuir os pares ao dia do turno, preservar marcações originais e encaminhar a divergência nominal de HE ao DP. L-085 e corte R1-NOTURNO-LEIS-1-2-V3-2611. (app/docs/BACKLOG.md:2132,2317; app/docs/LEIS.md:119)

- A4-FILA-TEXTO — CASO-DE-ORIGEM: col82, 25/11/2026, comp 12; col631, 04/06/2026, comp 06 -> texto “Atestado (Aguardando decisão do DP)” vindo da autoridade do dia decidido. L-002. (app/docs/BACKLOG.md:2146; app/docs/LEIS.md:60)

- RAZAO-CASO-COL306 — CASO-DE-ORIGEM: col306, 24/11/2026, comp 12 pela janela padrão -> 474 min realizados, marco de saída dispensado; sobra de 15:54 com razão de início de ausência parcial. Corte RAZAO-CASO-COL306-2611. (app/docs/BACKLOG.md:2245; app/docs/PROMPTS.md:3009)

- SAIDA-MADRUGADA-VESPERA-DSTL1-7 — CASO-DE-ORIGEM: col130, 30/10/2026; col227, 03/11/2026; col250, 07/11/2026, comp 11 -> saída da madrugada pertence ao turno da véspera; motor e DiaPago leem o mesmo par. L-085. (app/docs/BACKLOG.md:2264; app/docs/LEIS.md:119)

- FOLHA-JULGA-DIA-ORFAO-COL741 — CASO-DE-ORIGEM: col741, 15/11/2026, comp 11 -> reconhecer os 718 min apurados sob a mesma autoridade e encaminhar a ausência de vínculo ao cadastro. L-002 e L-099. (app/docs/BACKLOG.md:2266; app/docs/LEIS.md:60,124)

- COL451-VIGIA-X-ATO-DO-DIA — CASO-DE-ORIGEM: col451, 21, 25 e 27/10/2026, comp 11 -> vigia e ato do dia apresentam a mesma porta e o mesmo dono. L-002 e L-099. (app/docs/BACKLOG.md:2308; app/docs/LEIS.md:60,124)

- FURO-COM-ABONO-NO-MESMO-DIA — CASO-DE-ORIGEM: col298, 31/10/2026, comp 11 -> cobertura ABONA explica o período aprovado; acusação de furo somente sobre marco efetivamente descoberto. L-039 e L-002. (app/docs/BACKLOG.md:2310; app/docs/LEIS.md:60,89)

- FIM-DE-SEMANA-JA-OS-7-E-O-296 — CASO-DE-ORIGEM: col296, 10/11/2026, comp 11 -> chamado #38343 indevido deixa de reter a folha pela porta existente. L-120. (app/docs/BACKLOG.md:2349; app/docs/LEIS.md:143)

- JUSTIFICATIVA-PAGA-O-PERIODO — CASO-DE-ORIGEM: col789, 11/10/2026, comp 10 -> justificativa aprovada complementa o trabalhado até o previsto; falta integral e perda de DSR indevidas. Complemento HJ-093: col1004, 27/10/2026, comp 11, pergunta respondida sem veredito segue viva. Corte COBERTURA-ABONO-DO-PERIODO e O168. (app/docs/BACKLOG.md:2534,809; app/docs/CORTES.md:591)

- V2-I2-COL270-DONO — CASO-DE-ORIGEM: col270, 27/09/2026, comp 10 -> confirmar causa dos 420 min adicionais de previsto pela autoridade e pelo dono antes do apply. L-099. (app/docs/BACKLOG.md:2537; app/docs/LEIS.md:124)

- E3-COL962-C6-X-LAMPADA — CASO-DE-ORIGEM: col962, 25/10/2026, comp 11 -> pergunta de intervalo saída com quatro marcos acesos julgada pelo lastro da lâmpada. L-002 e L-099. (app/docs/BACKLOG.md:2578; app/docs/RELATO-ARQUIVO.md:46947-46948; app/docs/LEIS.md:60,124)

- INTERMITENTE-SEM-CONVOCACAO — CASO-DE-ORIGEM: col348, 11/10/2026, comp 10 -> célula representa o dia efetivamente convocado; par reconhecido de 665 min. Rubricas devidas [nao verificado]. CLT art. 452-A e L-020. (app/docs/BACKLOG.md:2582,2785; app/docs/LEIS.md:71)

- RAIZ-DA-DISPUTA — CASO-DE-ORIGEM: col407, 22/10 a 03/11/2026, comp 11 -> disputa #7279 e chamado #33492 seguem o agregado e seus juízes; pergunta viva exige canal alcançável. L-007 e L-120. (app/docs/BACKLOG.md:2605,3426; app/docs/RELATO-ARQUIVO.md:49354; app/docs/LEIS.md:65,143)

- REGULARIZAR-TRAVA-PELO-DIA — CASO-DE-ORIGEM: col999, 29/10/2026, comp 11 -> disputa #7445 do dia 22/10 não impede regularização do dia 29/10. L-120. (app/docs/BACKLOG.md:2606; app/docs/LEIS.md:143)

- DECLARADO-X-GRAVADO-PASSIVO-11 — CASO-DE-ORIGEM: col707, 27/10/2026, comp 11 -> correção da hora declarada pela porta com trilha, DIFF e autorização. Horas exatas [nao verificado]. (app/docs/BACKLOG.md:2613; app/docs/RELATO.md:10647,10663; app/docs/CORTES.md:680)

- ABSOLVIDA-PELA-FOLGA — CASO-DE-ORIGEM: col999, 28/10/2026, comp 11 -> pergunta #51407 da saída pertence à jornada de 28/10, julgada pela célula correspondente. L-085. (app/docs/BACKLOG.md:2725; app/docs/LEIS.md:119)

- BO-0611-07-E4B-COBRE — CASO-DE-ORIGEM: col836, 14/10/2026, comp 10 -> residual do O261 recebe canal alcançável pela L-120. (app/docs/BACKLOG.md:2728; app/docs/RELATO-ARQUIVO.md:46989; app/docs/LEIS.md:143)

- PERGUNTA-VIVA-COM-CELULA-ABSOLVEU — CASO-DE-ORIGEM: col237, 07/11/2026, comp 11 -> pergunta #54831 julgada pelo fato e pelo estado da célula, com decisão humana quando houver resposta sem veredito. L-002 e L-007. (app/docs/BACKLOG.md:2753; app/docs/LEIS.md:60,65)

- O10-TROCA-DE-PLANTAO-ENTRA, complemento DIA-CONVOCADO — CASO-DE-ORIGEM: col945, 02/11/2026, comp 

[truncado em 20000 de 48137 caracteres]

## 18/12 08:38 · sessao bc2275ba4f7a · - · - · origem=Ronald (tmux)

**Origem comprovada.** Há dois caminhos de alimentação do pareador. A chave da pausa usa o mapa produzido antes da montagem dos períodos, enquanto os períodos efetivamente pagos podem incorporar respostas posteriores da ata. `app/ponto/motor_calculo_v2.py:944-970,505-559,586-740,2717-2727,2783-2944`.

- O fechamento carrega batidas apuráveis, excluindo retratadas, recorta pela vigência e passa o lote à fatia. `app/ponto/services/fechamento.py:833-844,252-254,294-394,397-418`.
- `_turnos_do_juiz` usa `turnos_de_batidas`, que marca ecos e pareia sem o papel da ata. `_dia_do_turno` publica somente batidas gravadas com tipo E pertencentes a turnos com entrada e dia. A chave é o timestamp cru localizado. `app/ponto/turnos.py:1526-1544`, `app/ponto/motor_calculo_v2.py:944-970`.
- `turnos_via_autoridade` fornece papel da ata, parâmetros do motor e DNA pela extensão das batidas. `_periodos_pelo_marco` ainda pode substituir os pares pela resposta de `periodos_do_dia`, recuperando as marcas reais. `app/ponto/motor_calculo_v2.py:505-559,641-740`.
- Assim, uma S gravada reconhecida como entrada pela ata fica fora do mapa. Uma E consumida pelo juiz como intervalo ou eco quando nenhum turno está aberto também pode ficar fora. A simples divergência quanto ao fechamento do turno é insuficiente, pois o mapa inclui as E de turnos abertos. `app/ponto/motor_calculo_v2.py:961-970`, `app/ponto/turnos.py:1369-1408`.
- A rejeição também pode ocorrer com a chave presente, quando o par herda data de origem civil. A virada pode estabelecer origem julgada, mas a pausa ainda exige chave própria. `app/ponto/motor_calculo_v2.py:2783-2830`.
- Retratadas ficam fora da carga. Inclusão ou edição somente constituem causas indiretas quando mudam alguma condição acima. O instante arredondado da ata serve para buscar a marca real e as duas pontas precisam ser encontradas. `app/ponto/turnos.py:2993-3024`, `app/ponto/motor_calculo_v2.py:649-695`.

**Lavra.** O período recebe `data_jornada` do laço, que admite atribuição civil, herança e virada. Essa data é publicada em `resultado.dia_da_jornada[id(periodo)]`, composta entre fatias e passada à lavra. `app/ponto/motor_calculo_v2.py:2795-2830,2959,3188`, `app/ponto/services/fechamento.py:124,435,1435-1451`. A lavra consulta o mapa e escreve `data=d`. `app/ponto/services/dia_pago.py:109-131,198,250,262,276,377`. A existência da data não comprova procedência julgada. Os testes c1 e c62 protegem justamente essa diferença. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

**Cura proposta.** Publicar a resposta julgada do par no mapa existente na mesma operação que aceita a resposta da ata. Alimentar a porta do juiz pelo papel já disponível em `atas_no_ato`, sem consulta adicional, e publicar a entrada reconhecida mesmo se seu tipo gravado for S. Tratar a prova da virada e a entrada posicional R3 no ramo produtor, caso a sonda confirme essas causas. `app/ponto/motor_calculo_v2.py:666-740,944-970,2811-2828,2919-2941`, `app/ponto/turnos.py:1583-1591`, `app/ponto/services/fechamento.py:397-413`. A causa concreta de cada alvo permanece [nao verificado].

Os leitores potencialmente afetados incluem filtro de substituição da ata, janela de HE L-097, L-084 diária, acusação Cadastro x Realidade, feriado, folga, competência, DSR, pontualidade, HE diária e lavra. `app/ponto/motor_calculo_v2.py:734-739,1013-1028,1693-1785,2181,2367,2795-2874,3049,3109,3164-3189,3249,3385,3610,3676`.

**Limitação da sonda anterior.** O x4 agrupa todas as chamadas sem dia por competência e colaborador. Consequentemente, o mesmo par aparece repetidamente sob diferentes datas-alvo, como pk922. A sonda seguinte precisa associar cada chamada sem dia à `data_jornada` efetivamente atribuída em `pares_atribuidos` ou `trechos_abertos_por_dia`, registrar `entradas_com_dia_civil` e comparar os turnos produzidos pelos dois caminhos. `app/ponto/motor_calculo_v2.py:2829-2830,2884-2885,2940-2944`. A correspondência individual dos 22 alvos permanece [nao verificado].

## 18/12 08:38 · sessao e76d341399d1 · - · - · origem=Ronald (tmux)

## Cura na origem

A cópia contém as decisões c1 e c62, expressamente testadas em `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

O mapa nasce de turnos pareados sem a alimentação dos papéis da ata, enquanto o motor monta seus períodos por meio da autoridade alimentada com esses papéis. O adaptador recebe `Turno.data_turno`, mas entrega apenas os instantes dos pares. A substituição pelo juiz da ata também entrega o par sem publicar seu dia no mapa. `app/ponto/motor_calculo_v2.py:505-561,734-745,944-971`, `app/ponto/adaptador_motor.py:36-75`.

A cura deve publicar no mapa existente a procedência da entrada efetivamente julgada:

- Para os pares emitidos pelo adaptador, transportar o `data_turno` já declarado pela autoridade. `app/ponto/adaptador_motor.py:36-75`.
- Para os pares substituídos pelo juiz da ata, publicar a entrada real e o dia da célula conjuntamente à substituição. `app/ponto/motor_calculo_v2.py:642-697,734-745`.
- Preservar as entradas internas julgadas, utilizadas inclusive na cauda R3, e a guarda contra procedência civil de c62. `app/ponto/motor_calculo_v2.py:965-971,2783-2787,2924-2941`.

Arquivos candidatos são `motor_calculo_v2.py`, `adaptador_motor.py` e `tests/test_intervalo_pre_assinalado.py`. A necessidade de tocar o adaptador depende da causa observada pela sonda [nao verificado].

A correção repercute potencialmente no filtro pelo marco, janela de HE, L-084 individual e do dia, feriado, atribuição à competência, classificação da folga, DSR e diagnóstico cadastro × realidade. `app/ponto/motor_calculo_v2.py:734-737,1013-1028,1693-1760,2367,2795-2830,2879-2961,3040-3054,3249,3610`.

## Contrato c63

1. **Procedência julgada da entrada.** RED pelo caminho real de montagem dos períodos, com a ata atribuindo papel E a uma batida gravada S. A data julgada deve chegar à pausa, descontando os 60 minutos integralmente alcançados, com zero HE atribuível à própria pausa. Conferir o mesmo dia no motor e DiaPago. `app/ponto/motor_calculo_v2.py:505-561,642-697,944-971`, `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_intervalo_pre_assinalado.py:648-705`.

2. **Ausência genuína de dia julgado.** Preservar c1 e c62, incluindo a herança de data civil que não autoriza cadastro. Os respectivos testes já são as guardas. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

3. **Turno curto sem oportunidade de pausa.** RED com pausa fixa 12–13, flag True, turno de 34, 180 ou 240 minutos terminado antes das 12, resultado devido/desconto/indenização zero. Repetir com flag False e início após a pausa. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.

4. **Pausa realmente batida.** Preservar os déficits 60/20→40 e 30/20→10 em ambas as flags e a distribuição 0/0/30 após o último vão. `app/docs/LEIS.md:80,154`, `app/ponto/tests/test_intervalo_pre_assinalado.py:427-444,480-500`.

5. **Pausa parcialmente alcançada.** A proporcionalidade permanece dependente de decisão de alcance. O teste atual impõe desconto de 30 para janela de 75 com cruzamento de 30, em `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`. A L-032 e o corte de turno curto estabelecem as duas restrições, sem resolver expressamente essa geometria. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:708`.

Não há mudança numérica determinada nos testes c1/c62. A integralidade de pausa False inclusive em jornada curta está testada em `app/ponto/tests/test_intervalo_pre_assinalado.py:267-281`. Acrescentar REDs de procedência e turno curto com janela fixa. O caso parcial de `:599-616` continua sujeito à lacuna, sem substituir seu gabarito por um desconto integral sem decisão. Nenhum teste executado [nao verificado].

## 18/12 08:38 · sessao 3aa0899951ee · - · - · origem=Ronald (tmux)

## 5. Flag True e turno curto

O gabarito é **indenização zero** para dia interrompido em até 240 minutos, sem pausa batida e sem oportunidade de gozar a pausa cadastrada. O piso é zero, inclusive aos 240 minutos, e a flag indeniza somente o suprimido. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

| Classe A/True | Dias | Gabarito sob essas condições |
|---|---:|---|
| Entrou depois | 1 | I = 0 |
| Entrou no meio | 1 | I = 0, se somente alcançou fração sem oportunidade de gozo da pausa devida |
| Saiu antes | 3 | I = 0 |
| Sem par fechado | 1 | I = 0 |

Fonte das quantidades: anexo x_2. A ausência de pausa batida, o bruto efetivo e a indenização individual dos seis dias estão [nao verificado]. O histograma `desc` informa desconto, não indenização.

A ausência de casos com a janela inteira dentro das quatro horas é informada pelo usuário. As classes exibidas somam 232 dias, ante `vistos=259`, portanto o anexo isolado não demonstra exaustividade.

A c62 protege apenas a duração sem horário no predicado `dia_curto_sem_batida`, calcula o devido para janela fixa e pode indenizar 60 minutos pelo cadastro mesmo em turno curto. `app/ponto/motor_calculo_v2.py:2033-2059,2139-2140,2165-2176`.

## 6. Pausa parcialmente alcançada

**LACUNA quanto ao quantum do desconto sem batida. DECIDIDO PELA LEI L-031 e L-032 quanto à vedação de produzir HE pela própria pausa.** Cada candidata:

- L-032 e O49 exigem deduzir a pausa cadastrada. O corte posterior ressalva a impossibilidade de gozo, sem definir o efeito quantitativo da oportunidade parcial. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:708`.
- V2 e L031-E-PARADAS reafirmam desconto cadastrado, flag False sem HE e indenização. A geometria parcial não é especificada. `app/docs/PROMPTS.md:2901,3419`, `app/docs/BACKLOG.md:2903`.
- L-031 complemento responde à **pausa batida a menor**, cujo déficit independe da flag. `app/docs/LEIS.md:80`.
- L-031 SDF responde à remuneração fixa específica da escala. `app/docs/LEIS.md:81`.
- ORACULO-E6-R1-NOTURNO-L032-0712-1040 posiciona a pausa não batida no horário cadastrado, sem definir desconto diante de interseção parcial. `app/docs/PROMPTS.md:3629`.
- L-020 fixa a origem cadastral, L-093 limita pontualidade, L-097 disciplina HE das pontas e L-131 atribui o período destinatário da indenização. Nenhuma define proporcionalidade da pausa. `app/docs/LEIS.md:71,113,117,154`.
- INTERVALO-LEIS-1-4-2611 registra resposta às quatro leis, cujos conteúdos literais estão [nao verificado]. `app/docs/PROMPTS.md:3026`.

O teste atual que cristaliza a escolha da c62 é `test_comercial_desconta_so_a_intersecao_com_a_janela`, com desconto 30 de uma pausa de 75. Seu gabarito parcial requer decisão específica antes de uma alteração. `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`.

## REDs decididos

- Acrescentar turno curto fixo/True sem pausa batida e sem oportunidade de gozo, incluindo saída anterior, entrada posterior e fronteira de 240 minutos. Preservar duração sem horário e janela fixa integral/False. `app/docs/CORTES.md:708`, `app/ponto/tests/test_intervalo_pre_assinalado.py:267-314`.
- Preservar déficit de pausa efetivamente batida nas duas flags, pelo cadastrado e sem tolerância. `app/docs/LEIS.md:80`, `app/ponto/tests/test_intervalo_pre_assinalado.py:427-444`.
- Verificar separadamente que o componente atribuível à pausa pre-assinalada nunca aparece em HE, preservando excedente efetivo. O mecanismo atual recompõe o limite exclusivamente quando existe intra indenizada. `app/docs/LEIS.md:79,82`, `app/ponto/motor_calculo_v2.py:1992-2031`.
- Preservar atribuição do déficit ao sucessor do último vão reconhecido, incluindo I = 0/0/30 do caso 15. `app/docs/LEIS.md:154`, `app/ponto/motor_calculo_v2.py:2169-2176`.

Nenhum arquivo criado, alterado ou apagado.

## 18/12 08:34 · sessao 993b7cffe26a · O156 · leitura · origem=Code

RESUMO: achado | proximo: medir as quatro competencias na sombra | onde: app/docs/BACKLOG.md:1605

**A entrada da O156 continua pendente.** A medida histórica é de 325/520 colaboradores, com 1.757,97 h de divergência. O impacto atual está [nao verificado]. `CLAUDE.md:233-239`, `app/docs/BACKLOG.md:1605`.

Três detalhes da sonda:

- O rodapé físico do PDF contém dados de auditoria. O total historicamente chamado de rodapé corresponde ao badge Trabalhadas. A saída explicita ambos. `app/relatorios/pdf_base.py:65-89`, `app/relatorios/pdf_espelho.py:438`, `app/relatorios/tests/test_janela_exata.py:40`.
- O universo será o da competência inteira, pela função oficial do fechamento, incluindo os colaboradores retidos no TXT. `app/ponto/services/fechamento.py:505-566`.
- O coletor já teve custo registrado de 599 consultas por colaborador. Estimativa operacional de 1–3 segundos por colaborador [nao verificado]. Recomendo executar uma competência por vez, alterando `MESES`. `app/relatorios/lote_espelho.py:9-12`.

**Proteção:** o script exige settings, servidor, banco e schema da sombra, além de transação PostgreSQL `READ ONLY`. A própria infraestrutura `--rodar` grava seus logs e importa a lavra na sombra antes de executar o script. `app/config/settings/sombra.py:29-62`, `bin/sombra.sh:149-167`, `bin/sombra.sh:619-628`.

Script para `logs/sombra/o156_medida.py`, acionado por `bin/sombra.sh --rodar o156_medida.py`. `AMOSTRA = 0` é válida e mede somente o tamanho do universo. O script está [nao verificado] em execução.

```python
import sys

sys.dont_write_bytecode = True

import logging
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from math import fsum
from time import monotonic

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

ANO = 2026
MESES = (9, 10, 11, 12)
AMOSTRA = None          # None = universo inteiro; 0 = somente universo
TETO_SEGUNDOS = 900    # por competencia; None = sem teto entre colabs

# Recusa antes de qualquer consulta ORM.
# app/config/settings/sombra.py:29-62
if (
    settings.SETTINGS_MODULE != "config.settings.sombra"
    or not getattr(settings, "HASNER_SOMBRA", False)
    or connection.settings_dict["NAME"] != "sombra"
    or connection.settings_dict["HOST"] != "sombra_db"
    or connection.schema_name != "juliani"
    or set(settings.DATABASES) != {"default"}
    or connection.in_atomic_block
):
    raise SystemExit("RECUSA: fora da sombra juliani")

# Guardar exclusivamente a saida numerica da sonda.
# O fechamento pode registrar excecao contendo nome:
# app/ponto/services/fechamento.py:1539-1548
SAIDA = sys.stdout
falhas = set()


class Mudo:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


class CapturaFalhas(logging.Handler):
    def emit(self, registro):
        if registro.levelno >= logging.ERROR or registro.exc_info:
            falhas.add("falha_registrada")


captura = CapturaFalhas()

# Handlers originais incluem arquivos:
# app/config/settings/saas.py:119-183
raiz = logging.getLogger()
raiz.handlers[:] = [captura]

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True

logging.lastResort = captura


def emitir(texto):
    print(texto, file=SAIDA, flush=True)


def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        falhas.add(type(exc).__name__)
        raise


def minutos_impresso(texto):
    # Decodifica a string efetivamente formatada pelo PDF.
    # app/relatorios/pdf_espelho.py:327-338
    if texto == "—":
        return 0
    horas, _, minutos = texto.partition("h")
    return int(horas) * 60 + int(minutos or 0)


def hm(minutos):
    sinal = "-" if minutos < 0 else ""
    h, m = divmod(abs(minutos), 60)
    return f"{sinal}{h}h{m:02d}"


def medir(colab, mes, agora):
    from relatorios.pdf_espelho import (
        _coletar_dados_espelho_mes,
        _h,
    )
    from ponto.services.dia_pago import pago_do_dia

    # Exatamente o coletor chamado pelo PDF por competencia.
    # app/relatorios/pdf_espelho.py:314-323, 800
    dados = _coletar_dados_espelho_mes(
        colab, mes, ANO, agora=agora
    )

    resumo = dados["resumo"]
    dias = dados["dias"]

    # Badge Trabalhadas.
    # app/relatorios/pdf_espelho.py:438
    badge = minutos_impresso(_h(resumo["total_trabalhadas"]))

    fonte = resumo.get("fonte_dos_totais")
    fonte_normal = fonte in ("folha", "lavratura")

    exibido = 0
    pagos = []
    normais = []
    dias_arred = set()
    dias_folga = set()
    dias_traco = 0

    for dia in dias:
        data = dia["data"]

        # Valor e formatador reais da ultima coluna do PDF.
        # app/relatorios/pdf_espelho.py:604, 674-677
        valor = dia["pago_h"]
        impresso = minutos_impresso(_h(valor))
        exibido += impresso

        # A mesma linha lavrada que alimentou a projecao.
        # app/ponto/services/espelho.py:836-843
        linha = dia["dia_pago"]

        # Derivacao real do pago, anterior ao arredondamento.
        # app/ponto/services/dia_pago.py:913-944
        bruto = pago_do_dia(linha)

        if bruto is None:
            dias_traco += 1
            if valor is not None:
                raise ValueError("projecao_incoerente")
            continue

        if valor is None:
            raise ValueError("projecao_incoerente")

        pagos.append(bruto)
        normais.append(float(linha.horas_trabalhadas or 0))

        if abs(impresso - bruto * 60) > 1e-7:
            dias_arred.add(data)

        # Le os campos que identificam as parcelas de folga.
        # app/ponto/services/dia_pago.py:940-944
        if (
            linha.horas_folga_trabalhada
            or (linha.detalhe or {}).get("folga_feriado_min")
        ):
            dias_folga.add(data)

    agregado = minutos_impresso(_h(fsum(pagos)))
    normal = minutos_impresso(_h(fsum(normais)))

    # Decomposicao do delta de apresentacao, em minutos.
    # A inclui as duas etapas atuais de arredondamento.
    # app/ponto/services/espelho.py:842-843
    # app/relatorios/pdf_espelho.py:327-338
    a = exibido - agregado

    # B: badge de folha/lavratura publica a parcela normal.
    # app/relatorios/cartao_pela_celula.py:105-109, 146-166
    # No fallback, o motor inclui folga trabalhada:
    # app/ponto/services/espelho.py:96-100
    b = agregado - normal if fonte_normal else 0

    delta = exibido - badge
    c = delta - a - b

    if delta == 0:
        causa = "igual"
    elif c:
        causa = "c"
    elif b:
        causa = "b"
    else:
        causa = "a"

    dias_identificados = (
        (dias_arred if a else set())
        | (dias_folga if b else set())
    )

    return {
        "exibido": exibido,
        "badge": badge,
        "delta": delta,
        "a": a,
        "b": b,
        "c": c,
        "causa": causa,
        "dias": len(dias),
        "dias_a": len(dias_arred) if a else 0,
        "dias_b": len(dias_folga) if b else 0,
        "dias_identificados": len(dias_identificados),
        "dias_traco": dias_traco,
        "fonte": {
            "folha": "folha",
            "lavratura": "lavratura",
            "sem apuracao ainda": "motor",
        }.get(fonte, "outra"),
    }


def caso(comp, cid, resultado, pertence):
    r = resultado

    # Referencia historica:
    # app/relatorios/tests/test_janela_exata.py:33-44
    ref = (
        " historico=153h58/153h56"
        if comp == "09/2026" and cid == 37 else ""
    )

    emitir(
        f"CASO {comp} col{cid}"
        f" universo={int(pertence)}"
        f" coluna={hm(r['exibido'])}"
        f" rodape_historico={hm(r['badge'])}"
        f" rodape_pdf=NA badge={hm(r['badge'])}"
        f" delta={r['delta']:+d}"
        f" causa={r['causa']}"
        f" a={r['a']:+d} b={r['b']:+d} c={r['c']:+d}"
        f" dias_a={r['dias_a']} dias_b={r['dias_b']}"
        f" dias_traco={r['dias_traco']}"
        f" fonte={r['fonte']}{ref}"
    )


def competencia(mes, agora, limite_casos):
    from colaboradores.models import Colaborador
    from ponto.services.fechamento import universo_da_competencia

    comp = f"{mes:02d}/{ANO}"
    inicio = monotonic()
    cont = Counter()
    erros = []
    casos = 0
    referencia_feita = False

    with transaction.atomic():
        with connection.cursor() as cursor:
            # Guarda no proprio PostgreSQL.
            # Precedente: bin/sombra.sh:256-260
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ"
            )
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '20s'")
            cursor.execute("""
                SELECT current_database(),
                       current_schema(),
                       current_setting('transaction_read_only')
            """)
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise SystemExit("RECUSA: banco/schema/transacao")

        # Universo oficial, sem filtro por entrada no TXT.
        # app/ponto/services/fechamento.py:505-566
        falhas.clear()
        with connection.execute_wrapper(vigiar_sql):
            ids = list(
                universo_da_competencia(mes, ANO)
                .order_by("pk")
                .values_list("pk", flat=True)
            )

        if falhas or connection.needs_rollback:
            raise RuntimeError("falha_universo")

        universo = len(ids)

        # Prioriza o RED historico, inclusive em amostra pequena.
        if mes == 9 and 37 in ids:
            ids.remove(37)
            ids.insert(0, 37)

        alvos = [(cid, True) for cid in ids[:AMOSTRA]]

        # Se saiu do universo, ainda mede a referencia separadamente.
        if mes == 9 and 37 not in ids and AMOSTRA != 0:
            alvos.insert(0, (37, False))

        inicio_medicao = monotonic()

        for cid, pertence in alvos:
            if (
                TETO_SEGUNDOS is not None
                and monotonic() - inicio >= TETO_SEGUNDOS
            ):
                break

            if pertence:
                cont["tentados"] += 1

            falhas.clear()

            try:
                # Savepoint individual. Falha nao invalida os demais.
                with transaction.atomic():
                    with connection.execute_wrapper(vigiar_sql):
                        colab = (
                            Colaborador.objects
                            .select_related("empresa", "posto")
                            .get(pk=cid)
                        )
                        r = medir(colab, mes, agora)

                        if falhas or connection.needs_rollback:
                            raise RuntimeError("falha_interna")

            except Exception as exc:
                tipo = type(exc).__name__
                erros.append((cid, tipo, pertence))

                if pertence:
                    cont["erros"] += 1

                continue

            if pertence:
                cont["medidos"] += 1

                if r["delta"]:
                    cont["divergentes"] += 1
                    cont["causa_" + r["causa"]] += 1
                    cont["dias_cartoes_div"] += r["dias"]
                    cont["dias_a"] += r["dias_a"]
                    cont["dias_b"] += r["dias_b"]
                    cont["dias_identificados"] += (
                        r["dias_identificados"]
                    )
                    cont["dias_traco_div"] += r["dias_traco"]

                    for k in ("a", "b", "c"):
                        cont[k] += r[k]
                        cont[k + "_abs"] += abs(r[k])

                    cont["delta"] += r["delta"]
                    cont["delta_abs"] += abs(r["delta"])

            referencia = mes == 9 and cid == 37

            if referencia or (r["delta"] and casos < limite_casos):
                caso(comp, cid, r, pertence)
                casos += 1

                if referencia:
                    referencia_feita = True

        # Encerra a fotografia de leitura com rollback explicito.
        transaction.set_rollback(True)

    if mes == 9 and not referencia_feita:
        emitir(
            "REF 09/2026 col37 historico=153h58/153h56"
            " medicao_atual=NA"
        )

    pendentes = universo - cont["tentados"]
    elapsed = monotonic() - inicio
    tempo_medio = (
        (monotonic() - inicio_medicao) / cont["tentados"]
        if cont["tentados"] else 0
    )

    completa = pendentes == 0 and not cont["erros"]

    emitir(
        f"COMP {comp}"
        f" universo={universo}"
        f" medidos={cont['medidos']}"
        f" pendentes={pendentes}"
        f" divergentes={cont['divergentes']}"
        f" colabs_a={cont['causa_a']}"
        f" colabs_b={cont['causa_b']}"
        f" colabs_c={cont['causa_c']}"
        f" min_a={cont['a']:+d}/{cont['a_abs']}"
        f" min_b={cont['b']:+d}/{cont['b_abs']}"
        f" min_c={cont['c']:+d}/{cont['c_abs']}"
        f" delta={cont['delta']:+d}/{cont['delta_abs']}"
        f" dias_cartoes_div={cont['dias_cartoes_div']}"
        f" dias_a={cont['dias_a']}"
        f" dias_b={cont['dias_b']}"
        f" dias_identificados={cont['dias_identificados']}"
        f" dias_traco_div={cont['dias_traco_div']}"
        f" dias_c=NA"
        f" tempo_s={elapsed:.2f}"
        f" s_por_colab={tempo_medio:.3f}"
        f" completa={int(completa)}"
    )

    detalhes = ",".join(
        f"col{cid}/{tipo}/universo={int(pertence)}"
        for cid, tipo, pertence in erros
    )

    emitir(
        f"ERROS {comp} total={len(erros)}"
        f" no_universo={cont['erros']}"
        f" casos={detalhes or '-'}"
    )


def principal():
    agora = timezone.now()

    emitir(f"O156 agora={agora.isoformat()}")

    # Distribui ate 20 casos pelas competencias selecionadas.
    limite = 20 // len(MESES)

    for mes in MESES:
        try:
            competencia(mes, agora, limite)
        except Exception as exc:
            emitir(
                f"COMP {mes:02d}/{ANO}"
                " universo=NA completa=0"
            )
            emitir(
                f"ERROS {mes:02d}/{ANO}"
                f" competencia={type(exc).__name__}"
            )


with redirect_stdout(Mudo()), redirect_stderr(Mudo()):
    principal()
```

**Leitura da saída**

- `a` — diferença provocada pelo arredondamento individual dos valores pagos. `app/ponto/services/espelho.py:842-843`, `app/relatorios/pdf_espelho.py:327-338`.
- `b` — parcela de folga trabalhada e folga-feriado ausente do badge cuja fonte é folha ou lavratura. `app/ponto/services/dia_pago.py:944`, `app/relatorios/cartao_pela_celula.py:105-109,164-166`.
- `c` — diferença residual entre as autoridades, após descontar as parcelas anteriores. Sua atribuição a dias específicos permanece [nao verificado].

Os campos `min_a`, `min_b`, `min_c` apresentam minutos **líquidos/absolutos**, evitando que diferenças de sinais opostos escondam impacto. `dias_identificados` conta a união dos dias-colaborador com evidência de arredondamento ou folga nos cartões divergentes. [nao verificado — execução da sonda].

Para considerar medida integralmente a entrada da O156, são necessárias as quatro competências com `completa=1`, `ERROS=0` e cobertura atual confirmada pelo `--cobre`. `CLAUDE.md:233-239`, `app/core/sombra_cobertura.py:32-52`.

## 18/12 08:33 · sessao 37e4a167c4ba · - · - · origem=Ronald (tmux)

Outras abertas no trecho final do BACKLOG, com casos concretos:

- MOTOR-PAGA-DIA-DE-TURNO-ABERTO-COMO-DIA-CHEIO — CASO-DE-ORIGEM: col882, 19/10/2026, 10/2026 -> remunerar somente os pares provados do turno aberto, pela BUG-144, sem fabricar saída. Valor devido [nao verificado]. BACKLOG:3308.
- LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA — CASO-DE-ORIGEM: col882, 20/10/2026, 10/2026 -> projeção mensal atualizada pela autoridade única. Causa da omissão do cron [nao verificado]. BACKLOG:3309; LEIS:60,65.
- CASO-07-10-VALIDADA-13H42-X-ESPELHO-15H00 — [caso nao escrito] falta colNNN. Dia 07/10 no ID, competência 10 pela L-026. Validar e materializar pela porta com trilha, resultado visível coerente com a validação. BACKLOG:3310; LEIS:65,77.
- REABRIR-QUESTIONARIO-DESTRUTIVO — [caso nao escrito] faltam pessoa, dia e competência do relato de 20/10. Preservar respostas e cobrar somente a pendente com trilha. BACKLOG:3311; LEIS:65.
- PORTA-DE-[nome]-LE-A-TRANCA — [caso nao escrito] col51, col37 e col43, 58 perguntas nascidas meses depois do fato; faltam dias e competências. Emissão consulta o juiz da tranca antes de nascer. BACKLOG:3405.
- JORNADA-FORA-DA-ESCALA — [caso nao escrito] cadastro de teste 5x2, 15/11/2026, falta colNNN. Regra em decisão. BACKLOG:3446; LEIS:140. [nao verificado]

IDs encerrados adicionais — BEST-EFFORT-DA-PORTA-ENGOLE-DIVERGENCIA-DE-MARCO (3320), AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO (3334), O143-SALDO (3339), PAR-PELO-TURNO (3340–3343), ANCORA-GUARDA-E-DIA-FILA (3350), BUG-CADASTRO-NAO-ALCANCA-O-FUTURO-RESIDUO (3411).

## 18/12 08:33 · sessao d41d932386dd · - · - · origem=Ronald (tmux)

Concluída a leitura das sete obras prioritárias e da faixa 2405–2969. Enviei as linhas de origem, lacunas e exclusões ao agente principal, com referências aos registros e leis.

Principais recuperações adicionais:

- E3-COL962-C6-X-LAMPADA, col962 em 25/10, comp. 11 (RELATO-ARQUIVO.md:46947).
- BO-0611-07-E4B-COBRE, col836 em 14/10, comp. 10 (RELATO-ARQUIVO.md:46989).
- JUSTIFICATIVA-PAGA-O-PERIODO, col789 em 11/10, comp. 10 (BACKLOG.md:2534, CORTES.md:591).

Nenhum arquivo alterado.

## 18/12 08:33 · sessao 83b1bc6aa14e · - · - · origem=Ronald (tmux)

Concluída a leitura do recorte x_1, linhas 740–1286, com os casos, as lacunas e os IDs encerrados enviados para consolidação.

O dia informado no caso col298, #5209 × #5210, coincide com a data do aval. O período efetivo das ausências permanece [nao verificado] (app/docs/CORTES.md:514).

O HJ-093 foi decidido e encaminhado à JUSTIFICATIVA-PAGA-O-PERIODO (app/docs/BACKLOG.md:809,2534).

Nenhum arquivo foi alterado.

## 18/12 08:30 · sessao f2bc08d49606 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: curar as clausulas decididas, sondar a chegada à pausa e fechar a lacuna do desconto parcial | onde: app/docs/CORTES.md:708

## 0. Caso de origem

O corte `CASO-DE-ORIGEM-1812-0825` não consta da cópia disponível. A identificação exata da pessoa, do dia e da competência que motivaram a abertura da obra permanece [nao verificado].

O antecedente nominal comprovável é **col638, 13/08 e 18/08/2026**, escala 187, intervalo fixo de 90 minutos, flag False. O gabarito histórico é 451 e 448 minutos trabalhados, respectivamente, com zero HE e zero indenização. Competência individual [nao verificado]. `app/ponto/tests/test_juiz_batida.py:4-12,35-41,81-104`, `app/docs/BACKLOG.md:1507`.

A c62 tende a corrigir esse antecedente quando a janela cadastrada está integralmente dentro do par efetivo. A melhora individual na sombra permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**Sonda necessária:** recuperar o caso nomeado no corte, ler o DNA do dia, vínculo, flag, pausa cadastrada, batidas reconhecidas, pares efetivos e comparar trabalhado, HE50, HE100, intra e pontualidade antes/depois, pela função real. `app/docs/LEIS.md:79-82,113,154`, `app/docs/BACKLOG.md:2903`.

## 1. Flag True, até 4 h, intervalo com horário

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710 + L-031: indenização zero quando o dia foi interrompido antes de chegar à pausa.** O piso legal é zero e nenhuma pausa exigível naquele dia foi suprimida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

**LACUNA residual:** pausa contratual com horário efetivamente alcançado dentro das quatro horas.

- L-031 manda indenizar somente o suprimido, mas não determina expressamente o devido nesse caso.
- O complemento da L-031 estabelece o devido cadastrado para pausa **batida a menor**.
- O corte de 17/12 responde expressamente à pausa sem horário e protege o dia interrompido que não chegou à pausa.

`app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:708`.

**Motor:** a cópia anterior não indenizava esses pares curtos. A c62 restringe `dia_curto_sem_batida` à duração sem horário e pode calcular 60 minutos devidos mesmo com apenas 34 minutos trabalhados. `app/ponto/motor_calculo_v2.py:3068-3089,3530-3556` (cópia), `app/ponto/motor_calculo_v2.py:2033-2041,2123-2176` (x_2).

O anexo registra seis dias, dois colaboradores e 360 minutos acrescidos em intra. A possibilidade concreta de gozar a pausa nesses dias está [nao verificado]. `x_1_laudo_e1.md:14-22`.

**Cura mínima e RED:** garantir devido e indenização zero nos dias interrompidos antes da pausa, incluindo 34, 180 e exatamente 240 minutos, com cadastro fixo e flag True. Preservar o cálculo do déficit quando houve pausa batida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`.

## 2. Pausa cadastrada fora do par ou parcialmente dentro dele

**DECIDIDO PELA LEI L-032: a parcela correspondente à pausa cadastrada nunca pode gerar HE por si mesma.** O excedente efetivo continua sendo apurado. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:1507`, `app/ponto/motor_calculo_v2.py:2018-2056`.

### (a) O dia alcançou a pausa

**DECIDIDO PELA LEI L-032: descontar o cadastro integral quando a pausa era aplicável e havia possibilidade de gozá-la**, mesmo sem batida completa. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:708`.

**LACUNA:** quando o par começa depois da janela ou alcança somente parte dela, a geometria por si só não estabelece essa possibilidade.

- L-032 determina o desconto cadastrado, mas não define proporcionalidade.
- O corte de turno curto proíbe descontar a pausa impossível de gozar, mas não define a oportunidade parcial.
- L-093 limita a pontualidade, sem arbitrar a duração descontável.
- L-131 estabelece o destinatário do déficit, sem arbitrar a duração descontável.

`app/docs/LEIS.md:82,113,154`, `app/docs/CORTES.md:708`.

A c62 escolhe exclusivamente a interseção. Para intervalo cadastrado de 60 minutos e interseção de 30, desconta 30. Com intra zero, `_limite_com_suprimido` deixa de recompor o limite, permitindo HE indevida. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2), `app/ponto/motor_calculo_v2.py:2018-2056` (cópia).

### (b) A pessoa saiu antes da pausa

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710: não descontar a pausa que a pessoa não teve como tirar.** `app/docs/CORTES.md:708`.

A c62 já devolve interseção zero nesse caso. A eventual indenização da flag True segue a exigibilidade do intervalo naquele dia, conforme a resposta 1. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**RED:** entrada 08h, saída 11h, pausa 12h–13h, flag False: 180 minutos trabalhados, zero desconto de intervalo e zero indenização. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`.

### (c) Dois pares com pausa no vão

**DECIDIDO PELA LEI L-031 + L-032 + L-131: quando o juiz reconhece o vão como pausa, contabilizar o gozo uma única vez e lançar eventual déficit no período sucessor ao último vão reconhecido.** `app/docs/LEIS.md:79-82,154`.

A c62 já utiliza os vãos reconhecidos para calcular o gozo e atribuir a indenização. A pausa situada em um vão que o juiz não reconheceu exige estabelecer sua natureza [nao verificado]. `app/ponto/motor_calculo_v2.py:2123-2176` (x_2).

**REDs:**

- 08–12 e 13–17, devido 60, vão reconhecido de 60: trabalhado 480, indenização zero.
- 08–12 e 12:20–16:20, devido 60, vão reconhecido de 20: trabalhado 480, indenização 40 no segundo período.
- Caso 15 da matriz: indenização distribuída em `0/0/30`.

`app/docs/LEIS.md:79-82,154`.

### Cura mínima de B2

Aplicar a regra da pausa no dia julgado, pelo escritor existente, conciliando desconto, previsto e realizado. O recorte geométrico existente continua necessário para pausas efetivamente batidas. `app/ponto/motor_calculo_v2.py:2098-2120,2018-2056`, `app/docs/LEIS.md:82`.

O anexo relata sete dias com aumento de HE50, 299 minutos, e 23 dias com desconto parcial, 897 minutos. A classificação individual entre pausa alcançada, saída precoce, vão e ausência de declaração permanece [nao verificado]. `x_1_laudo_e1.md:27-36`.

## 3. Flag False, até 4 h, pausa com horário

**DECIDIDO PELA LEI L-032 + INTERVALO-TURNO-CURTO-1712-1710:** se o dia terminou antes da pausa, conta inteiro. Se alcançou a pausa cadastrada e pôde gozá-la, desconta o cadastro. A oportunidade parcial permanece na lacuna da pergunta 2(a). `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

A c62 desconta a interseção independentemente das quatro horas quando existe horário fixo. O corte de quatro horas foi implementado exclusivamente para duração sem horário. `app/ponto/motor_calculo_v2.py:2123-2150` (x_2).

**REDs:**

- 09–13, pausa 13–14: 240 minutos.
- 09–13, pausa 10–11 aplicável: 180 minutos.
- Ambos com flag False e indenização zero.

`app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.

## Fecho pela LEI-PELO-CODEX

A política da flag e do desconto cadastrado está decidida pelo V2 e pelo L031-E-PARADAS-0312-1150. `app/docs/PROMPTS.md:2901,3419`, `app/docs/BACKLOG.md:2903`.

O registro INTERVALO-LEIS-1-4-2611 confirma que as quatro perguntas foram respondidas, mas suas respostas literais estão [nao verificado]. `app/docs/PROMPTS.md:3026`.

Restam duas escolhas de alcance para decisão humana:

- Pausa fixa alcançada em jornada de até quatro horas com flag True: devido zero ou devido contratual. Dos seis dias apontados, quantos pertencem a essa hipótese [nao verificado].
- Pausa fixa parcialmente alcançada: desconto integral ou proporcional, preservada a proibição de HE decorrente da própria pausa. Custo individual de cada opção [nao verificado].

`app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`, `app/docs/PROMPTS.md:3719`.

Nenhum arquivo criado, editado ou apagado.

## 18/12 08:29 · sessao 67568ee3632d · ORDEM-VIVA-1712-1320 · leitura · origem=Code

RESUMO: achado | proximo: medir a entrada da O156 | onde: app/docs/BACKLOG.md:1605

**Uma candidata de produto com arquivos livres, mas nenhuma com entrada integralmente comprovada pelo dado recebido.** A O156 tem corte anterior e defeito ainda identificável. Falta confirmar o impacto atual exigido pela regra de entrada. `CLAUDE.md:233-239`.

## O156 — CARTÃO SOMA O EXIBIDO

1. **JÁ FAZ?** Parcialmente. A coluna Trabalhado inclui trabalho normal, folga trabalhada e folga-feriado. O badge Trabalhadas lê somente a parcela normal. A apresentação ainda arredonda cada linha separadamente. `app/ponto/services/dia_pago.py:944`, `app/relatorios/cartao_pela_celula.py:105`, `app/relatorios/pdf_espelho.py:438`, `app/relatorios/pdf_espelho.py:677`.

2. **QUANTO AFETA?** Medida registrada de 325/520 colaboradores, com diferença de 1.757,97 horas. Impacto atual [nao verificado]. `app/docs/BACKLOG.md:1605`.

3. **CABE NA ORIGEM?** Sim. Publicar os minutos de apresentação e sua soma na projeção do espelho, usando `pago_do_dia`, conforme o corte existente. `app/ponto/services/espelho.py:842`, `app/docs/PROMPTS.md:667`.

4. **ARQUIVOS:** `app/ponto/services/espelho.py`, `app/relatorios/pdf_espelho.py`, `app/relatorios/services.py` e `app/relatorios/tests/test_pdf_realizado_do_dia.py`. Nenhuma coincidência pelo x_2 recebido. Estado vivo das raias [nao verificado].

5. **! OU LEI NOVA?** Dispensáveis para o escopo de apresentação já autorizado. A condição de preservar os números existentes exige conferência antes da construção. `app/docs/BACKLOG.md:1605`, `app/docs/LEIS.md:67`.

6. **CENSO dos valores de apresentação envolvidos:**

Escritores da projeção:

- app/ponto/services/dia_pago.py:944 — composição do pago diário.
- app/ponto/services/espelho.py:842 — publicação de `pago_h`.
- app/ponto/services/espelho.py:940 — soma do relógio.
- app/relatorios/cartao_pela_celula.py:105 — total da folha.
- app/relatorios/cartao_pela_celula.py:165 — parcela de folga trabalhada.

Leitores:

- app/relatorios/pdf_espelho.py:438
- app/relatorios/pdf_espelho.py:677
- app/relatorios/services.py:167
- app/templates/ponto/espelho.html:50
- app/ponto/management/commands/e6_oraculo.py:266
- app/folha/porta_export.py:254
- app/folha/porta_export.py:557
- app/folha/porta_export.py:572

Consumidores do coletor:

- app/folha/services/rescisao.py:104
- app/relatorios/management/commands/cartao_x_txt_divergentes.py:63
- app/relatorios/management/commands/pdf_x_espelho_divergentes.py:73
- app/relatorios/management/commands/diff_pdf_x_espelho.py:75

Censo textual dos sítios identificados. Consumidores dinâmicos externos à cópia [nao verificado].

**RED pela regra**, derivados do corte `app/docs/CORTES.md:386` e de `app/docs/PROMPTS.md:667`:

- Dois dias de 1h01 exibidos devem totalizar 2h02.
- 8h normais, 2h de folga e 1h de folga-feriado devem totalizar 11h exibidas, preservando a classificação das parcelas.
- Dia sem lavratura sustentada conserva o traço. `app/ponto/services/dia_pago.py:935-938`.
- Conferir arredondamento único, igualdade entre PDF e drill e preservação dos números gravados. `app/relatorios/tests/test_pdf_realizado_do_dia.py:126`.

## Candidatas anteriores descartadas

| Obra | Motivo |
|---|---|
| HJ-091-REJEITADA-SOBREVIVE-A-JANELA | 18 candidatos, zero sequências comprovadas. Exclusão ainda ignora o estado. `app/docs/BACKLOG.md:743`, `app/ponto/services/ausencia.py:1641` |
| RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | Informação incompleta, mas a origem consta no x_2. `app/ponto/services/ausencia.py:573` |
| COPIAR-TIPO-PERDE-HORARIO | Defeito persiste, zero perdas comprovadas nas 11 cópias. `app/escala/services/cadastro_tipo.py:391`, `app/docs/BACKLOG.md:828` |
| COBPARC-FILA-V8-PARCIAL-JUSTIF | Defeito persiste, impacto [nao verificado]. `app/escala/utils.py:1331`, `app/ponto/supra_juiz.py:419` |
| E3-GRADE-SUBTIPO-FOLGA | Subtipo ainda achatado, impacto [nao verificado]. `app/escala/utils.py:1342`, `app/ponto/status_dia.py:141` |

**JA FEITAS — baixáveis:** LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1341`) · RC1-3-FRACAO-14, texto (`app/templates/ferias/agendar.html:10`) · LANCAR-AUSENCIA-AFASTA-DESLIGADO (`app/ponto/views.py:2637`) · TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA (`app/escala/views_wizard.py:108`) · UI-EDITOR-CAL-REPETIR-CONFIRMA (`app/templates/escala/folga_calendario_editar.html:124`) · BUG-PAR-F6-EXPORTADO (`app/ponto/janelas.py:102`) · UI-VINCULO-MOSTRA-O-CALENDARIO (`app/colaboradores/views.py:311`) · AUSENCIA-EFEITO-PELO-ESTADO (`app/ponto/views.py:2420`) · TERMOMETRO-GRAVA-SEM-TRILHA (`app/colaboradores/services/vinculo.py:1094`) · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`) · E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176`) · GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001`) · FASE-12X36-SEM-PAPEL-DA-ATA (`app/ponto/management/commands/censo_fase_12x36.py:180`) · API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/views.py:3109`) · O101 (`app/colaboradores/views.py:208`) · O12 (`app/relatorios/pdf_espelho.py:256`) · O13 (`app/ponto/services/espelho.py:483`) · O14 (`app/api/views.py:1418`) · O22 (`app/ponto/services/ausencia.py:1480`) · O25 (`app/ponto/services/espelho.py:45`) · O108 (`app/ponto/services/espelho.py:1165`) · O154 (`app/escala/views.py:241`) · O169 (`app/ponto/services/cluster_espurio.py:78`) · UI-PILULAS-QUEBRAM-LINHA (`app/templates/colaboradores/partials/_calendario_grade.html:84`).

**Decisão:** reservar a O156 como próxima candidata. Liberar o construtor após confirmar a medida de entrada. `CLAUDE.md:233-239`.

## 18/12 08:29 · sessao 0c76f7499af6 · CASO-DE-ORIGEM-1812-0825 · verificador · origem=Code

RESUMO: verde | proximo: Codex leitura das obras abertas de BO e DEPENDENCIA-PUXA para a frase da petrea | onde: CLAUDE.md:303 [nao verificado]

## 1. Compatibilidade com a lei viva

O corte complementa a LEI-AKITA 13, que já exige escrever o caso com a resposta pela regra antes do código. É autorizado pela L-117 por ser corte literal do Ronald. `CLAUDE.md:39-45`, `app/docs/LEIS.md:140`.

A ressalva é a L-114, que reserva à bateria pela regra a certificação do cálculo. A sonda específica do caso na sombra pode ser exigida como portão adicional de conduta, preservando a certificação pela bateria e pelas propriedades fixas. `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`.

A ordem passa a ser:

1. **PRONTO** — escrever o `CASO-DE-ORIGEM` com pessoa, dia, competência e resultado esperado pela regra, antes da construção. Nas obras abertas de BO, preencher agora por Codex leitura e listar no RELATO. `x_1_aval.txt:1` (anexo), `CLAUDE.md:39-45`.
2. **LACO (c)** — começar pela sonda do caso na sombra, medir se melhorou, medir QUANTO AFETA e então decidir entre continuar, reduzir ou redesenhar. Sem melhora, voltar ao caso antes de outra volta. `CLAUDE.md:212-221`, `app/docs/CORTES.md:706`.
3. **PERGUNTA DE DESENHO** — começar pela mesma sonda e depois formular a pergunta com números no topo do RELATO. `.claude/skills/paradas-e-avais/SKILL.md:20-28`, `x_1_aval.txt:1` (anexo).
4. **Opus final** — inteira verde primeiro. O opus começa pela sonda e prossegue com a conferência exigida. `.claude/skills/cura-e-selos/SKILL.md:50-57`, `x_1_aval.txt:1` (anexo).

## 2. Quem constrói a frase hoje

**O construtor designado é o Codex, mas a construção precisa esperar o pouso da PETREA-CODEX-1212-0945.** A VIGÊNCIA determina expressamente essa dependência. O opus confere pelo rito de mão única, com opus final completo e APROVA-DIFF. `CLAUDE.md:297-305`. [nao verificado]

A recusa ainda existe nesta cópia:

- `bin/codex_pergunta.sh:285` — `CLAUDE.md` consta em `PROIBIDOS`, tag `p_claudemd`.
- `bin/codex_pergunta.sh:355-366` — o inventário retorna rc 3 diante de caminho proibido.
- `bin/codex_pergunta.sh:1133-1139` — o wrapper recusa a volta.
- `app/docs/BACKLOG.md:2966` — a fatia do wrapper continua registrada como aberta.

Aplica-se `DEPENDENCIA-PUXA` à escrita da frase. O levantamento das obras abertas de BO pode andar imediatamente, conforme o aval. `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_1_aval.txt:1` (anexo).

**Selos envolvidos**

| Selo | Risco |
|---|---|
| `bin/tests/test_claude_md_regras_preservadas.sh` | Vermelho se desaparecer nome ou linha de lei congelada. Atualizar as referências existentes no mesmo commit da nova regra. Linhas 10-11, 116-128. |
| `bin/tests/test_lei_akita.sh` | Vermelho se a seção deixar de ter 13 itens numerados ou perder a linha de conduta. Linhas 44-47. |
| Teto de tamanho | Há registro da meta de 45.500 bytes em `app/docs/BACKLOG.md:3383`. O selo de tamanho vigente é [nao verificado]. O ODOMETRO-DE-REGRAS consta como encerrado em `app/docs/BACKLOG.md:967`. |

Resultado de execução dos selos [nao verificado].

## 3. Frase proposta

Inserir **depois de `CLAUDE.md:45`**, dentro do item 13, antes do bloco L-110 literal para a troca de motor.

> Toda obra nascida de BO, laudo ou caso concreto tem no PRONTO a linha `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`, portao ate o pouso. O LACO (c), toda PERGUNTA DE DESENHO e todo opus final comecam pela sonda do caso de origem na sombra: melhorou? Se nao melhorou, a obra se afastou do problema e, antes de mais uma volta, volta-se ao caso. [nao verificado]

Fonte da redação — `x_1_aval.txt:1` (anexo).

## 4. Skills

Nenhuma das três exige duplicar a frase.

- **cura-e-selos** já remete ao LACO e ao PRINCIPIO. `.claude/skills/cura-e-selos/SKILL.md:50-57`.
- **paradas-e-avais** disciplina o registro e a liberação da pergunta de desenho. `.claude/skills/paradas-e-avais/SKILL.md:20-39`.
- **fila-e-dossie** disciplina a abertura do dossiê e seus pré-requisitos. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

O CLAUDE.md e as skills constituem um único texto de lei, cuja regra é atualizada onde mora. `CLAUDE.md:312-315`.

**Pronto efetivo:** frase pousada e casos registrados nas obras abertas de BO [nao verificado], conforme `x_1_aval.txt:1` (anexo).

Conferência somente em leitura. Uma janela de leitura do selo de regras preservadas excedeu o limite solicitado, alcançando 153 linhas.

## 18/12 08:25 · sessao 1dede19fa1bf · - · - · origem=Ronald (tmux)

Na faixa 924–1249, nenhuma obra de produto demonstrou simultaneamente defeito atual, impacto suficiente e liberdade de arquivos, conforme CLAUDE.md:233-239.

- **COBPARC-FILA-V8-PARCIAL-JUSTIF** — defeito presente, arquivos livres, impacto [nao verificado]. A cobertura impede o ramo da justificativa em `app/escala/utils.py:1331-1387`, e `app/ponto/supra_juiz.py:419-424` mantém a cobrança do restante.
- **E3-GRADE-SUBTIPO-FOLGA** — defeito presente, impacto [nao verificado]. `app/escala/utils.py:1342-1344` achata a ausência, `app/ponto/status_dia.py:141-142` devolve ausência, embora `app/ponto/precedencia.py:62-63` classifique ambos os subtipos como folga.

**JA FEITAS:** JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`, `app/core/admin.py:59-65`); E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176-212`); V-FASE-AS-OF-UNIVERSO (`app/ponto/management/commands/censo_fase_12x36.py:109-111`); FASE-12X36-SEM-PAPEL-DA-ATA (`app/escala/services/fase_12x36.py:68-75`, `app/ponto/management/commands/censo_fase_12x36.py:180`); GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001-1004`, `app/escala/servico_jornada.py:508-509`); API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/urls.py:83`, `app/api/views.py:3109-3117`).

## 18/12 08:25 · sessao 0b7a6d0da3bc · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: obter ! complementar para B e D | onde: CLAUDE.md:189-192

## 1. Alcance do aval

O trecho decisivo do aval é **“HE de jornada longa nasce pendente pela janela da HE (motor_calculo_v2.py:1748 e :1927, janela_he.py:173)”**. (`x_1_aval_literal.txt:1`)

| Sítio da t10 | Autorizado? | Fundamento |
|---|---|---|
| B — `janela_he.py:375` | **Não** | O aval nomeia `janela_he.py:173`. |
| D — Comercial `motor_calculo_v2.py:3636` | **Não** | O aval nomeia `:1748` e `:1927`. |
| D — Comercial `motor_calculo_v2.py:3712` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3263` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3440` | **Não** | Mesma delimitação literal. |

A LEI-AKITA 9 determina alcance literal. A PARADA 2 exige `!` para intervenção no motor e regra de negócio fora do pedido. (`CLAUDE.md:31-32`, `:119`, `:189-192`)

A expressão “(B) proibida” do aval refere-se à opção apresentada ao Ronald. O caso de teste B tem sua própria questão contratual. (`x_1_aval_literal.txt:1`, `x_2_diff_t10.txt`, teste `test_B_saida_desligada`) [nao verificado]

## 2. B — Saída desligada

**A ausência de pendência é o contrato escrito do cadastro.**

- O cadastro prevê ativação independente da janela de saída. (`app/colaboradores/models.py:94-107`)
- O leitor da célula atribuída e `pontas_do_relato` respeitam a saída desligada. (`app/ponto/janela_he.py:252-253`, `:284`, `:343-344`, `:368-369`)
- O teste existente exige ausência de pendência de saída quando desligada. (`app/ponto/tests/test_janela_he_saida.py:377-384`)

A L-097 estabelece que nenhuma HE nasce sozinha e corrige o padrão cadastral para piso zero e saída ligada. Registra expressamente o problema histórico dos 9 minutos de antecipação somados aos 6 de prorrogação. A janela continua sendo cadastro por empresa. (`app/docs/LEIS.md:117`)

A t10 cria uma incompatibilidade entre cálculo e publicação.

| Minutos | Caso B da t10 |
|---|---:|
| Trabalhados | 780 |
| Base da HE | 660 |
| HE paga | 0 |
| Pendência publicada | 0 | [nao verificado]
| **Excedente indisponível para decisão** | **120** |

Fonte: `x_3_r_construtor_t10.md:11`.

**Sim, os 120 minutos somem da vista do admin como HE decidível.** O trabalhado permanece registrado. O aviso CADASTRO x REALIDADE é insuficiente para alimentar os consumidores da pendência. (`app/ponto/services/espelho.py:746-762`, `:810`, `app/folha/porta_export.py:543-556`)

Também perdem essa informação:

- Retrato lavrado da HE pendente e Gestão de HE. (`app/ponto/services/he_pendente_lavrado.py:71`, `:96-115`, `app/ponto/services/gestao_he.py:9`)
- Contador `he_pendente`, classificação dos dias acima do limite sem decisão e portão do export, conforme seu cadastro. (`app/folha/porta_export.py:190-201`, `:556`, `:717-727`, `:781-788`, `:894-905`)

O x_5 informa zero minutos simulados pela causa janela desligada. A incidência efetiva dessa regressão na frota permanece [nao verificado].

## 3. D — Agregação diária do Comercial

**Sim. O Comercial compara a soma das bases dos dois pares com o previsto de um único dia.** (`app/ponto/motor_calculo_v2.py:3625`, `:3676-3701`)

A herança já atribui os dois pares ao dia 16. A candidata corrige a data consultada para autorização, mas cada par continua recebendo sua própria base de jornada. A classificação mensal recalcula a HE sobre a soma. (`app/ponto/motor_calculo_v2.py:2663-2691`, `:2742-2744`, `:3619-3633`)

Na fixture do x_3:

| Operação | Minutos |
|---|---:|
| Base do primeiro par | 480 |
| Base do segundo par | 480 |
| Soma das bases | 960 |
| Limite diário | 480 |
| **HE paga indevidamente** | **480** |

A divisão resultante é 120 HE50 e 360 HE100. (`x_3_r_construtor_t10.md:12`, `app/ponto/motor_calculo_v2.py:3701-3715`)

**Col879 passa pelo Comercial?** [nao verificado]. O x_5 descreve 480 + 1.287 = 1.767 minutos trabalhados, enquanto a fixture tem 1.707. O dado fornecido omite o `tipo_base` e a classe efetivamente instanciada. A fábrica determina o motor pelo cadastro e pela geometria. (`x_1_sonda.jsonl:1`, conforme x_5 fornecido, `app/ponto/motor_calculo_v2.py:3928-3994`)

### Cura mínima

A origem da duplicação está no acumulador diário e na comparação com o limite único, respectivamente `:3636` e `:3712` da t10 (`:3625` e `:3701` na cópia).

Com janela vigente e sem autorização do dia pago, a contribuição da base herdada deve consumir somente o saldo disponível da jornada diária. No exemplo, a primeira base já consumiu os 480 minutos. O saldo para a segunda é zero. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)

A cura precisa publicar também os 480 minutos excluídos adicionalmente. A pendência total da fixture passa de 747 para 1.227 minutos. Deve manter coerentes os minutos e o instante da base, pois existem leitores além das rubricas mensais, inclusive o banco de horas. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3734-3747`)

**Muda dias sem par herdado?** O predicado restrito à diferença entre dia do juiz e dia pago exclui esses dias da intervenção direta. Reflexos em totais semanais, DSR e banco precisam ser conferidos [nao verificado].

O Partido exige conferência própria, pois soma trabalhado integral e tem ramo semanal que também consome essa soma. (`app/ponto/motor_calculo_v2.py:3252`, `:3429`, `:3446-3476`)

## 4. D cabe integralmente nos sítios autorizados?

**Não**, preservando os contratos atuais.

A janela classifica cada par contra seus marcos. A duplicação nasce posteriormente, quando o Comercial agrega as bases pelo dia remunerado. (`app/ponto/motor_calculo_v2.py:1715-1737`, `:3625`, `:3701`)

Três alterações aparentemente pequenas seriam insuficientes:

- Trocar o marco geométrico pelo dia pago violaria a L-097, que fixa o marco no dia do turno do juiz. (`app/docs/LEIS.md:117`)
- Zerar toda base herdada poderia excluir minutos necessários para completar uma jornada cujo primeiro par foi parcial. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)
- Acumular a jornada dentro do clipador duplicaria o cálculo diário existente. (`CLAUDE.md:11-16`)

É necessário ampliar o `!` para alcançar a agregação na origem. (`CLAUDE.md:189-192`)

## 5. A, C, E e F podem pousar sozinhos?

**Não há fundamento para liberar o pouso parcial da t10.** [nao verificado]

O diff compartilhado cria a regressão demonstrada em B. Retira 120 minutos da HE paga sem disponibilizá-los para decisão. D continua pagando 480 minutos na fixture mensal. (`x_3_r_construtor_t10.md:11-12`)

Mesmo restaurando especificamente a guarda da saída desligada, há um contraexemplo de C a conferir:

- Marco às 23h50, saída às 01h30, janela ligada, teto cadastrado de 180 minutos. A cauda tem 100 minutos, abaixo do teto de jornada longa.
- A candidata recorta a base, preserva o trabalhado e pode deixar de emitir o relato necessário à publicação caso a célula de saída esteja fora do raio da grade.

Isso decorre do predicado de aviso da t10 e da exigência de uma célula ou relato para publicar a pendência. (`x_2_diff_t10.txt`, `motor_calculo_v2.py:1950-1957` da candidata, `app/escala/utils.py:660-668`, `:692-696`, `app/ponto/janela_he.py:279-280`, `:355-369`). Execução desse contraexemplo e sua incidência na frota [nao verificado].

O diagnóstico verde de A, C, E e F isoladamente não satisfaz o portão de pouso. O princípio bloqueia regressão criada pela volta, dinheiro errado e dúvida pendente. (`CLAUDE.md:162-174`) [nao verificado]

## 6. Pergunta ao Ronald

Ronald, B e D exigem ampliação do !. (`CLAUDE.md:189-192`)  
Opção 1 — Autoriza mudar o contrato da saída desligada, seus leitores e as agregações Comercial/Partido? Custo de novos REDs, censo e medição de impacto.  
Opção 2 — Mantém o aval literal e estaciona a t10 sem pouso? Custo de adiar a cura dos casos pendentes. [nao verificado]

---

**Conferência:** referências da cópia lida, com os deslocamentos da t10 identificados quando pertinentes. Hash Git da cópia, inteira, impacto em produção e competências exportadas [nao verificado].

_4136 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
