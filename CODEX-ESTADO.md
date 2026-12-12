# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 13:38** · publicado em **12/12/2026 13:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 13:38 · sessao c822cffff601 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir a suíte e os REDs, depois opus verificar | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

A cura da p37 está gravada na cópia. Passaram 61 testes em memória no recorte P1, P14, P17, P18, P30, P36 e escopo da cauda. Na bateria de eventos, passaram 46 de 47. O caso restante exige `django.db.transaction`, indisponível nesta cópia. A suíte de 910 testes, a lavra com banco e o DIFF em sombra estão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p36.py:12` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:32` · `app/ponto/tests/test_juiz_unico_eventos.py:465`

### 1. `FolgaDia` na bateria de eventos

**Regra.** A L-085 atribui a madrugada à jornada de início. Sem célula, o vínculo do dia consulta a previsão com as folgas carregadas. A carga cobre o mês inteiro para preservar a informação de que existe foto de folgas naquele mês. `app/docs/LEIS.md:117` · `app/escala/models.py:1080` · `app/escala/alimentacao.py:83`

**Causa de teste.** O `setUp` instala em `sys.modules` um `escala.models` sem `FolgaDia`. O import tardio encontra esse módulo quando o histórico tem vínculo e precisa carregar folgas. Reproduzi o erro com a bateria isolada. A porta real importa a classe publicada pelo modelo. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/tests/test_juiz_unico_eventos.py:154` · `app/ponto/turnos.py:3343` · `app/escala/alimentacao.py:93` · `app/escala/models.py:1593`

**Cura e leitores.** Completei o dublê de ORM com `FolgaDia`. O juiz continua usando a carga real de folgas sobre esse dublê. A mesma carga histórica atende a consulta singular, a carga em lote e o painel. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/turnos.py:1959` · `app/ponto/turnos.py:3473` · `app/core/services/painel_op.py:285`

### 2. Vigência nos dublês de P1 e P14

**Regra.** Para declarar a previsão da véspera, o vínculo precisa cobrir o dia e responder que há trabalho. A L-085 atribui o par à jornada assim declarada. `app/docs/LEIS.md:117` · `app/escala/alimentacao.py:213` · `app/ponto/motor_calculo_v2.py:1003`

**Causa de teste e cura.** `vinculo_janela` fornecia o predicado de trabalho sem os campos de vigência exigidos pela porta. O dublê agora declara `data_inicio`, `data_fim` e `ativa`, com início configurável para os casos de borda. A fixture é lida pelo C9 de P1, pelo feriado e pela extra declarada de P14 e pelas três portas de P17. `app/ponto/tests/test_par_pelo_turno_p1.py:42` · `app/ponto/tests/test_par_pelo_turno_p1.py:312` · `app/ponto/tests/test_par_pelo_turno_p14.py:164` · `app/ponto/tests/test_par_pelo_turno_p14.py:201` · `app/ponto/tests/test_par_pelo_turno_p17.py:42`

### 3. Pausa de 60 minutos

**Regra.** L-031, L-032 e art. 71, com o aval do comboio, dão ao cadastro a pré-assinalação e reservam à flag a indenização do suprimido. A tabela usa um par de **720 min brutos**, intervalo devido de **60 min**, janela inteira dentro do par quando declarada e pausa batida de **45 min** quando presente. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `x_comboio.txt:1` · `app/ponto/juiz_batida.py:152` · `app/ponto/motor_calculo_v2.py:2128`

| Cadastro | Pausa batida | Flag | Trabalhado | Desconto | Indenização | Janela publicada | [nao verificado]
|---|---|---|---:|---:|---:|---|
| Janela ou só duração | 45 min | Desligada | 675 | 45 | 0 | Pausa batida |
| Janela ou só duração | 45 min | Ligada | 675 | 45 | 15 | Pausa batida |
| Janela | Ausente | Desligada | 660 | 60 | 0 | Janela cadastrada, recortada ao par |
| Só duração | Ausente | Desligada | 660 | 60 | 0 | Vazia |
| Janela ou só duração | Ausente | Ligada | 720 | 0 | 60 | Vazia |

No Partido em dois blocos, os 45 min já estão entre os períodos. A soma trabalhada é 675, com zero de desconto adicional nos períodos. `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_par_pelo_turno_p36.py:93`

**Causa e cura.** A produção da p36 tratava a própria batida como permissão para indenizar. `_publicar_intervalo` agora lê a flag uma vez para decidir a indenização. P18 preserva os 30 min batidos e exige indenização de 0 ou 30 pela flag. P30 agora exige **660 trabalhados, 60 descontados, janela vazia e zero indenizado** no cadastro só por duração. A releitura, o oráculo e a lavra leem os valores publicados. `app/ponto/motor_calculo_v2.py:2135` · `app/ponto/tests/test_par_pelo_turno_p18.py:15` · `app/ponto/tests/test_par_pelo_turno_p30.py:37` · `app/ponto/calculador/periodo.py:746` · `app/ponto/calculador/alimentacao.py:631` · `app/ponto/services/dia_pago.py:217`

**O280.** Em D12F, declarei 60 min e liguei a flag para preservar a prova do art. 58 §1 e da L-093 com presença integral. A1 dá **680/40** de trabalhado/atraso. A4 dá **600/120** de trabalhado/antecipada. A6 e A7 dão **730/0** e **731/11** de trabalhado/HE, com 60 min na intra. No B-I27f, a flag desligada dá **1.440 − 60 = 1.380** e **1.440 − 30 − 60 = 1.350** trabalhados. A saída permanece ancorada no dia seguinte, com antecipada zero. Reproduzi essas contas em memória pelo motor e pela releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:1199` · `app/ponto/tests/test_o280_bateria_da_lei.py:4110` · `app/ponto/tests/test_o280_bateria_da_lei.py:5392` · `app/ponto/tests/test_o280_bateria_da_lei.py:5430` · `app/ponto/tests/test_o280_bateria_da_lei.py:5450`

### 4. P17 e C9 nas três portas

**Regra.** A L-020 preserva a célula sem bordas. O C9 confronta o vão com o teto do dia julgado. `None` na porta direta consulta o template. `{}` e mapa que só declara o dia seguinte deixam o dia julgado sem bordas. Com vínculo e dia previsto sem célula, as três portas recebem os marcos desse dia. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:116` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1580`

**Causa de teste e cura.** Atualizei os gabaritos de P17. O par mantém **540 min**. O C9 de **540 contra 480** aparece quando há bordas do próprio dia. Conferi mensal, motor e lista, incluindo o mapa das PKs. A lista de teto lê o carimbo do turno. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/ponto/tests/test_par_pelo_turno_p17.py:42` · `app/ponto/tests/test_par_pelo_turno_p17.py:79` · `app/ponto/services/teto_na_lista.py:53`

### 5. Retratação, mudança de dono, feriado e selo do Partido

- **Retratação e mudança de dono.** A leitura do evento usa os dias julgados e agenda a união das competências. Em `f4p_retratar_duas_copias`, o `ImportError` era absorvido antes do `on_commit`. Completar `FolgaDia` restaurou a prova de um agendamento e do primeiro carimbo. Em `r5b_mudanca_do_dono`, os marcos e a previsão ausentes do dublê também impediam julgar a véspera. O dublê completo fez voltar a prova das duas competências. `app/docs/LEIS.md:117` · `app/ponto/registro_batida.py:244` · `app/ponto/registro_batida.py:254` · `app/ponto/tests/test_juiz_unico_eventos.py:279` · `app/ponto/tests/test_juiz_unico_eventos.py:803` · `app/ponto/tests/test_juiz_unico_eventos.py:874`
- **Virada de vínculo.** Com dublês fiéis, apareceu a causa de produção. O mapa compartilhado fazia o pareamento de um vínculo usar a previsão gerada pelo vizinho. A cura entrega os marcos previstos sem célula somente ao segmento que os declarou. O DNA histórico segue compartilhado. O histórico singular, o lote e o julgamento anterior/posterior do evento leem esse pareamento. `app/ponto/turnos.py:2028` · `app/ponto/turnos.py:2070` · `app/ponto/turnos.py:3353` · `app/ponto/turnos.py:3378`
- **Feriado 6x1.** Pela L-032 e L-097, **600 − 60 = 540 min**, ou **9 h de HE100 de feriado**. A duração sem horário deixa a faixa noturna de **22:00–07:00** com **9 h de HE100 noturna** e **540 ÷ 52,5 = 10,29 h noturnas legais** pela L-035. A divergência era do gabarito de 10 h. Reproduzi os números pela partição e pela dobra em memória. O teste cobra o mensal e as duas lavras. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:83` · `app/docs/LEIS.md:115` · `app/ponto/calculador/regras.py:410` · `app/ponto/services/fechamento.py:1214` · `app/ponto/tests/test_feriado_um_juiz_porta.py:363`
- **Selo do Partido.** Pela L-032 e L-085, a p36 levou ao publicador o par de pausa reconhecido pelo juiz, o vão sem gozo e o dia julgado, inclusive após a meia-noite. No C9, passou a aplicar o desconto devolvido pelo publicador. Revisei esse delta antes de regravar o hash de `MotorTurnoPartido` de `b13937c0…` para `d4fa6907…`. O hash de `MotorTurnoPartidoNoturno` conferiu com o anterior. Os consumidores são a releitura e a lavra do período publicado. `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:73` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/dia_pago.py:217`

### Mutantes aplicáveis na raiz da cópia

Os dois patches passaram em `git apply --check`. O primeiro reproduziu cinco falhas de asserção de eventos, incluindo perda da dupla reivindicação e de uma competência na exclusão. O segundo fez os quatro subcasos com flag desligada receberem **15** em vez de **0**. O corpo da p36 também reproduziu os quatro REDs de P18, com **30** em vez de **0**. `app/ponto/tests/test_juiz_unico_eventos.py:296` · `app/ponto/tests/test_juiz_unico_eventos.py:439` · `app/ponto/tests/test_par_pelo_turno_p36.py:93` · `app/ponto/tests/test_par_pelo_turno_p18.py:15`

**Previsão atravessa a vigência vizinha.** `app/ponto/turnos.py:2070`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2069,3 +2069,4 @@
             # O DNA histórico é compartilhado. A previsão sem célula pertence a este segmento.
-            _mpd_seg = marcos | previstos
+            _mpd_seg = marcos | {dia: bordas for *_, previsao in segmentos
+                                 for dia, bordas in previsao.items()}
         # o segmento recebe a mesma alimentacao do caminho de antes: papel meio-alimentado seria
```

**Batida passa a autorizar indenização.** `app/ponto/motor_calculo_v2.py:2157`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2155,5 +2155,5 @@
             if suprimido > TOLERANCIA_INTRA_MIN:
                 periodo.intra_suprimida = suprimido
-                if indenizavel is True:
+                if indenizavel is True or pausa_batida:
                     periodo.minutos_intrajornada_indenizada = suprimido
                     periodo.alertas.append(
```

O vermelho reservado é o do DSR. Pelo anexo p36, o teste cobra **2 h**, a implementação entrega **4 h**, e o previsto consumido uma vez por jornada daria **6 h**. Conferi que a asserção e o corpo de `Motor12x36.calcular_periodo` são idênticos aos da base. `app/ponto/tests/test_ramo2_heranca_vao.py:515` · `app/ponto/motor_calculo_v2.py:3274` · `app/docs/LEIS.md:117`

## 12/12 13:33 · sessao ab257555c985 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: medir o impacto na sombra e pedir ! próprio para a cura | onde: app/ponto/motor_calculo_v2.py:3275

### 1. O que muda com o cadastro real

Seja `D` o dia julgado da jornada, e `P(d)` o previsto líquido devolvido pelo cadastro para a data `d`. Se a entrada efetiva do primeiro par cai em `D` e a da cauda cai em `D+1`, a **main** consulta `P(D)` e `P(D+1)`. A **368259ae1** consulta `P(D)` nos dois pares. A mudança está na **linha 3275**, de `_jornada_do_dia(e)` para `_jornada_do_dia(dia_par)`. A linha 3279 também passa o dia julgado ao ajuste da pausa suprimida, mas ainda recebe `[periodo]` e desconta o limite em cada par. O cache evita consultar o cadastro duas vezes, mas devolve o previsto inteiro a cada chamada. [main motor_calculo_v2.py:1399](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:1399) · [main motor_calculo_v2.py:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [app/ponto/motor_calculo_v2.py:1449](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1449) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275) · [app/escala/utils.py:2418](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2418)

Para **dois pares de 240 min na base da HE**, sem ajuste de pausa, com `P(D)=120` e `P(D+1)=0` porque o cadastro declara folga, a conta é esta. O reflexo usa o recorte do anexo, com um dia trabalhado, um repouso e direito ao DSR. Os valores reais de `P`, a base após a janela e o pagamento em produção estão **[nao verificado]**. [app/escala/utils.py:2427](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2427) · [main motor_calculo_v2.py:2929](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:2929) · [app/ponto/motor_calculo_v2.py:3058](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3058) · [app/docs/LEIS.md:115](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:115)

| Apuração | Previsto lido, 1º e 2º par | HE por par e total | Reflexo |
|---|---:|---:|---:|
| Main `6d4b3f393` | 120, 0 min | 120 + 0 = **120 min** | **2 h** |
| Árvore `368259ae1` | 120, 120 min | 120 + 120 = **240 min** | **4 h** |
| Lei viva, com a base integral do recorte | 120 min consumidos na jornada | 120 + 240 = **360 min** | **6 h** |

Na main, `P(D+1)=0` faz o ramo usar a própria duração como limite e gerar zero HE na cauda. Se a entrada efetiva da cauda já caía em `D` na main, ela já lia `P(D)`. Nas duas árvores, o DSR soma a HE já apurada e conta **um** dia trabalhado para os dois pares. Pela L-085 e pelo corte `V3-HE-ANCORA`, o previsto se cumpre nos primeiros 120 min trabalhados e o excesso segue a ordem cronológica. A L-097 decide quais minutos entram na base da HE. [main motor_calculo_v2.py:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [app/ponto/motor_calculo_v2.py:3064](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3064) · [app/docs/LEIS.md:117](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:117) · [app/ponto/calculador/periodo.py:126](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/periodo.py:126) · [app/docs/RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142)

As **2 h do teste da main** vinham de outro cenário, com o mock devolvendo `240/120`. O teste da cópia passou a exigir duas consultas a `D`, ambas com `120`, e ainda contém a asserção de `2 h`. A execução do teste está **[nao verificado]**. [main test_ramo2_heranca_vao.py:490](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:490) · [app/ponto/tests/test_ramo2_heranca_vao.py:501](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/tests/test_ramo2_heranca_vao.py:501)

### 2. Já faz depois?

**No caminho que alimenta o mensal e a lavra `motor`, não.** O fechamento soma HE50 e HE100 dos períodos e copia o reflexo do motor. A autorização grava a decisão da janela e dispara o recálculo pelo mesmo caminho. A lavra agrupa as HE prontas por dia da jornada e grava o previsto da grade em campo próprio. Esse previsto diário gravado não volta para a conta da HE. [app/ponto/services/fechamento.py:1199](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1199) · [app/ponto/services/fechamento.py:1359](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1359) · [app/ponto/portas/he.py:249](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/portas/he.py:249) · [app/ponto/services/dia_pago.py:204](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/dia_pago.py:204) · [app/ponto/services/dia_pago.py:323](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/dia_pago.py:323)

**A lavra `oraculo` já calcula HE comum por dia.** Ela fornece uma base diária e um previsto a `regras.do_dia`, que subtrai esse limite uma vez. Grava na versão `oraculo` e recebe o reflexo do DSR que veio do mensal. [app/ponto/calculador/alimentacao.py:634](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/alimentacao.py:634) · [app/ponto/calculador/regras.py:877](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/regras.py:877) · [app/ponto/services/fechamento.py:1499](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1499)

### 3. Predicado e sonda de leitura

Conte chaves distintas **`(colaborador_id, dia_da_jornada)`** com **exatamente dois pares fechados distintos por `(entrada, saída)`**, apurados pelo `Motor12x36` ou `Motor12x36ComEscala` em fatia de ciclo cadastrado `12x36`, e com **`_previsto_do_dia(dia_da_jornada) > 0`**. Conte os colaboradores distintos dessas chaves. A sonda também devolve `>= 2` e o subconjunto de exatamente dois pares comuns, sem C9, folga trabalhada ou dobra. São contagens de exposição. Um dia só tem diferença de HE se a conta por par e a conta diária divergirem depois da janela, da pausa e da tolerância. Total em produção **[nao verificado]**. [app/ponto/services/fechamento.py:414](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:414) · [app/ponto/motor_calculo_v2.py:2876](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:2876) · [app/ponto/motor_calculo_v2.py:3140](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3140) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275)

Cole no shell Django da sombra da `368259ae1`, fora de uma transação aberta. A chamada usa o fechamento real em memória e observa o retorno das suas fatias. `_previsto_do_dia` usa o mesmo cache e o mesmo `minutos_previstos_do_dia` do motor. Usei 11/2026 como recorte inicial por ser a competência do ensaio do comboio. A sintaxe foi conferida. A execução contra o banco está **[nao verificado]**. [app/ponto/services/fechamento.py:638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:638) · [app/ponto/services/fechamento.py:731](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:731) · [app/ponto/motor_calculo_v2.py:1454](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1454) · [app/docs/PROMPTS.md:3638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3638)

```python
import sys
from collections import defaultdict

from django.db import connection, transaction
from ponto.motor_calculo_v2 import Motor12x36, Motor12x36ComEscala, MotorBase
from ponto.services.fechamento import apurar_por_fatia, recalcular_fechamento_mes


def sondar(mes, ano, empresa_id=None):
    pares_por_dia = defaultdict(dict)
    codigo_mes = MotorBase.calcular_mes.__code__
    codigo_fatia = apurar_por_fatia.__code__

    def observar(frame, evento, resultado):
        if evento != "return" or frame.f_code is not codigo_mes or resultado is None:
            return
        if frame.f_back.f_code is not codigo_fatia:
            return
        motor = frame.f_locals["self"]
        escala = frame.f_locals["escala"]
        if type(motor) not in (Motor12x36, Motor12x36ComEscala):
            return
        if getattr(escala, "tipo_ciclo", None) != "12x36":
            return
        for p in resultado.periodos + resultado.periodos_ft:
            dia = resultado.dia_da_jornada.get(id(p))
            if dia is not None and p.saida is not None and not p.turno_aberto:
                pares_por_dia[resultado.colaborador_id, dia][p.entrada, p.saida] = (motor, p)

    pelo_menos_dois, exatamente_dois, dois_comuns = set(), set(), set()
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
        anterior = sys.getprofile()
        try:
            sys.setprofile(observar)
            recalcular_fechamento_mes(
                mes, ano, empresa_id=empresa_id, somente_leitura=True,
                lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
            )
        finally:
            sys.setprofile(anterior)
        for chave, pares in pares_por_dia.items():
            if len(pares) < 2:
                continue
            dia = chave[1]
            motores = {motor for motor, _ in pares.values()}
            previstos = {motor._previsto_do_dia(dia) for motor in motores}
            if any(p is None or p <= 0 for p in previstos):
                continue
            pelo_menos_dois.add(chave)
            if len(pares) == 2:
                exatamente_dois.add(chave)
                if all(not p.folga_trabalhada and p.c9 is None and
                       not m._feriado_dobra_no_dia(dia) for m, p in pares.values()):
                    dois_comuns.add(chave)
    return {
        nome: {"colabs": len({cid for cid, _ in dias}), "dias_colab": len(dias)}
        for nome, dias in [
            ("exatamente_2", exatamente_dois), ("pelo_menos_2", pelo_menos_dois),
            ("exatamente_2_comuns", dois_comuns),
        ]
    }


print(sondar(11, 2026))
```

### 4. Cabe na origem?

**Sim, na apuração de HE do motor.** Validação de cadastro corrige vínculo, dia de trabalho, marcos ou pausa quando esses dados estão errados. Com cadastro válido, o defeito é descontar o mesmo limite em dois pares fechados da mesma jornada. Um aviso expõe o caso. A cura usa o dia que o juiz já publicou, aplica o limite e a tolerância uma vez e atribui o excesso aos trechos em ordem cronológica. [app/escala/utils.py:2418](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2418) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275) · [app/docs/LEIS.md:59](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:59) · [app/docs/RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142)

### 5. O aval cobre?

**A cura exige `!` próprio.** O `COMBOIO-PELA-REGRA-1012-2130` diz “`motor_calculo_v2.py` LIVRE dentro do escopo de cada obra, sem lista de linhas”. A PAR cobre pareamento, C9 e o tratamento da cauda na janela. Consumir o previsto uma vez muda a apuração da HE comum do 12x36. A liberação por escopo preserva a exigência de aval explícito para essa mudança no motor. [anexo fornecido `x_comboio.txt:1`] · [app/docs/PROMPTS.md:2852](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2852) · [app/docs/PROMPTS.md:3667](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3667) · [CLAUDE.md:119](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/CLAUDE.md:119) · [CLAUDE.md:170](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/CLAUDE.md:170)

Se a PAR pousar sem a cura, **fica impedido dar por corrigida a HE e o reflexo no DSR dessa classe**. Se o DIFF da sombra mostrar movimento fora do escopo, o aval manda devolver a divergência ao chat antes do pouso. Se a divergência atingir a competência 11, fica pendente homologar os valores afetados do TXT. A trava automática por HE pendente tem predicado próprio, e seu disparo neste caso está **[nao verificado]**. [anexo fornecido `x_comboio.txt:1`] · [app/docs/PROMPTS.md:3102](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3102) · [app/docs/PROMPTS.md:3638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3638) · [app/folha/porta_export.py:896](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/folha/porta_export.py:896)

## 12/12 13:32 · sessao 28667bf0ead0 · CODEX-ESTADO-VIGIA-CAI · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a ordem da trava, os falsos sucessos e o selo antes do pouso | onde: bin/codex_estado.sh:62

### 1. Causa da queda e sequências que ainda falham

O diff corrige o mecanismo descrito no brief para chamadas seriais normais. Antes, uma escrita sem resposta final nova saía sem atualizar `ultimo_push`. A próxima chamada podia sair imediatamente de novo. Agora a saída sob a trava atualiza `ultima_execucao`, inclusive com hash igual. Isso reduz a frequência das partidas seguintes quando o carimbo é gravado e a espera funciona. A sequência de cinco execuções em seis segundos e a queda desde 29/10 são relatos do brief. A confirmação independente na VM e os limites efetivos ficam [nao verificado]. `x_brief.md:3`, `bin/codex_estado.sh:62–75`, `bin/hasner-codex-estado.path:9–11`, `bin/hasner-codex-estado.service:6–9`

- **Rajada e limite de partidas.** O systemd já iniciou o `oneshot` quando o script chega ao `sleep`. Uma partida logo após a anterior ainda é possível. O ganho vem de manter essa segunda chamada ocupada antes que outra partida seja necessária. Com carimbo ausente, ilegível ou perdido, relógio adiantado ou `sleep` interrompido, a proteção pode falhar. Se as tentativas consumirem a cota efetiva, a próxima ativação pode ser recusada e o vigia pode cair como no relato. A contagem e o `Result` de cada unit na VM ficam [nao verificado]. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:59–69`, `bin/hasner-codex-estado.service:6–9`, `x_brief.md:3`
- **Trava ocupada.** Se o `relato.sh` mantiver o mesmo lock por mais de 600 s depois que o evento pedir a trava, o evento sai `1` antes de instalar o `EXIT`. A `.service` pode falhar e o carimbo fica antigo. Se a `.path` pedir outra ativação, aplica-se o limite efetivo. `bin/relato.sh:31`, `bin/codex_estado.sh:62–69`, `bin/hasner-codex-estado.path:9–11`
- **Gerador falha.** Erro de leitura ou linha não JSON completa faz o gerador retornar `3`. O evento converte a falha em `1`, conserva o remoto se falhar nessa etapa e grava `ultima_execucao` pelo `EXIT`. Uma entrada ruim persistente pode tornar a `.service` a falhar mesmo com o espaçamento funcionando. O erro, por si, é uma falha do serviço. A queda da `.path` por cota depende das próximas ativações. `bin/gerar_codex_estado.py:77–95`, `bin/gerar_codex_estado.py:169–177`, `bin/codex_estado.sh:67–79`

### 2. Quem lê, quem escreve e o que fica publicado [nao verificado]

| Arquivo, trava ou carimbo | Leitor e escritor na cópia |
|---|---|
| `ultima_execucao`, `ultimo_push` | Só o caminho de evento lê `ultima_execucao` e só o `EXIT` sob a trava o escreve. `ultimo_push` perdeu a leitura e a escrita do diff. Um arquivo antigo pode continuar no disco. `--gerar` sai antes dos dois. `bin/codex_estado.sh:54–69`, `bin/codex_estado.sh:86–89`, `x_diff.patch:18–22`, `x_diff.patch:37–42` |
| `relato.lock` | Evento e `relato.sh` abrem o arquivo no FD 9, e `flock` arbitra a posse. Compartilham o caminho padrão. O evento permite `CODEX_ESTADO_DIR` e o relato usa o caminho fixo sob `RAIZ`. `--gerar` chamado diretamente depende da trava do chamador. Caminhos efetivos na VM [nao verificado]. `bin/codex_estado.sh:13–19`, `bin/codex_estado.sh:54–67`, `bin/relato.sh:31`, `bin/relato.sh:167` |
| `dia.conf` e diretórios do dia | `apontar` cria os diretórios, lê e pode sobrescrever o drop-in antes da trava. O systemd consome os `PathModified` ao carregar a configuração. O selo lê o drop-in sintético. `bin/codex_estado.sh:41–51`, `bin/hasner-codex-estado.path:2–11`, `bin/tests/test_codex_estado_evento.sh:102–106` |
| `bruto.md`, `nomes.json`, `ultimo_bruto` | O gerador escreve o bruto e o evento lê seu hash. `relato_nomes.sh` fornece a lista, ou o evento usa `CODEX_NOMES`. O raspador lê a lista. O evento lê `ultimo_bruto` e o atualiza em dois ramos, índice sem mudança ou push bem-sucedido. A rede usa sua própria lista e sai antes desse estado. `bin/codex_estado.sh:24–38`, `bin/codex_estado.sh:72–88`, `bin/relato_nomes.sh:16–25`, `bin/raspar_publico.py:19–21`, `bin/relato.sh:34–36`, `bin/relato.sh:167` |
| `CODEX-ESTADO.md`, Git e `publicado em` | O gerador escreve a hora de renderização. O raspador escreve a versão temporária. A função comum lê o destino para comparar hashes, exclui esse carimbo e copia o resultado. O evento e o relato podem fazer commit e push para `origin`. `bin/gerar_codex_estado.py:138–140`, `bin/gerar_codex_estado.py:169–177`, `bin/raspar_publico.py:28–40`, `bin/codex_estado.sh:21–38`, `bin/codex_estado.sh:81–89`, `bin/relato.sh:247–262` |

- **Duas chamadas simultâneas.** Com a mesma trava, ambas podem ler o mesmo carimbo antigo e decidir a mesma espera **antes** de se serializarem. A segunda entra sem recalcular. Se a primeira publicou e o bruto continua igual, a segunda sai sem novo push. Se o bruto mudou de novo, pode haver outro push logo em seguida. As duas também podem tentar atualizar `dia.conf` fora da trava. `bin/codex_estado.sh:41–51`, `bin/codex_estado.sh:59–89`
- **Processo morto no meio.** Com `SIGKILL`, o `EXIT` fica por executar. Podem sobrar temporários e carimbo antigo. Se a morte ocorre durante `cp`, a cópia local pode ficar parcial. Entre commit e push, o commit pode ficar só local. Durante o push, o resultado remoto depende de até onde ele chegou. Depois de o remoto aceitar o push, a versão pode estar publicada com os carimbos ainda antigos. `bin/codex_estado.sh:24–38`, `bin/codex_estado.sh:66–89`
- **Evento durante a espera.** Se a resposta final completa estiver legível na primeira varredura, ela entra na rodada. Se chegar entre as duas varreduras, a segunda pode incluí-la no arquivo enquanto `ultimo_bruto` recebe o hash da primeira. Se o primeiro hash já bateu e o script saiu, ou se a resposta chegou depois da segunda leitura, ela fica para uma nova ativação ou para a rede do relato. O redisparo efetivo da `.path` nesse caso fica [nao verificado]. `bin/codex_estado.sh:24–26`, `bin/codex_estado.sh:62–88`, `bin/gerar_codex_estado.py:77–95`, `bin/relato.sh:159–167`, `bin/hasner-relato.timer:4–7`

### 3. O que o selo prova

O RED anexado registra `cura=0 base=1 mutante=1 vizinho=0`. A nova asserção mede pelo relógio da máquina o tempo total da segunda invocação, com limiar de 2.000 ms para `MIN_S=3`. Com a cura desfeita, CPU, I/O ou atraso de escalonamento podem gastar esses 2 s e dar verde. Sob carga, a cura também pode dar vermelho: se a segunda chamada só ler o relógio depois de expirar a espera e terminar antes dos 2.000 ms medidos, por exemplo após um salto do relógio, ou se a medição externa recuar. Os retornos das chamadas desse bloco são descartados, então duas falhas sem commit também podem satisfazer o teste quando a segunda demora. O bloco opcional de systemd dispara um `echo` numa unit transitória. A taxa de partidas das units desta obra fica [nao verificado]. `x_red.txt:1`, `bin/tests/test_codex_estado_evento.sh:54–57`, `bin/tests/test_codex_estado_evento.sh:93–118`, `bin/codex_estado.sh:62–69`

A prova que falta é controlar `date` e observar o argumento de `sleep`, cobrando também `rc=0` nas duas chamadas e zero commits novos. Rodei `bash -n` no script e nos dois selos e conferi a aritmética da espera em memória. A reexecução dos selos completos, a causa exata dos dois REDs e a comparação independente com `main` ficam [nao verificado]. `bin/codex_estado.sh:62–64`, `bin/tests/test_codex_estado_evento.sh:12`, `bin/tests/test_codex_estado_evento.sh:93–100`, `bin/tests/test_codex_estado.sh:90–96`, `x_red.txt:1`

### 4. `rc 0` sem publicar

- **`git add` falha com índice limpo.** O script segue, o `diff --cached` vê o índice sem mudança, o ramo grava `ultimo_bruto` e sai `0`. O remoto continua antigo e as próximas chamadas com o mesmo hash podem pular a publicação. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:74–89`
- **Push falha e a próxima chamada mascara a pendência.** A primeira sai `1`, mas deixa o commit local. Com o mesmo conteúdo na próxima chamada, a função pode pular a cópia e o índice já coincide com o `HEAD` local. O evento grava `ultimo_bruto` e sai `0` sem repetir o push. `bin/codex_estado.sh:33–38`, `bin/codex_estado.sh:74–89`
- **Vigia e carimbo falham sem mudar o sucesso.** `apontar` descarta os erros de `daemon-reload` e `restart`. Se gravou `dia.conf`, a próxima chamada com o mesmo conteúdo pula ambos. A falha de escrita no `EXIT` preserva um `exit 0` já escolhido. E o status do `sleep` ou do cálculo de `H` fica sem tratamento. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:21–22`, `bin/codex_estado.sh:45–51`, `bin/codex_estado.sh:62–75`, `bin/codex_estado.sh:82–89`

### 5. Classes de reprovação

- **Segundo juiz e segundo escritor.** Há uma fórmula de espera e um ponto de escrita de `ultima_execucao`. A decisão de que algo «publicado já era igual» consulta só o índice local. Evento e rede escrevem no destino pela mesma função, com exclusão mútua quando usam o mesmo lock. `dia.conf` fica fora dessa proteção. `bin/codex_estado.sh:33–51`, `bin/codex_estado.sh:62–88`, `bin/relato.sh:31`, `bin/relato.sh:167`
- **Relógio fora da borda e derivação paralela.** A decisão lê o relógio antes da trava e grava na saída. `apontar` calcula hoje e amanhã em duas leituras, que podem cair de lados diferentes da meia-noite. O hash bruto e o documento raspado vêm de duas execuções do gerador, com novas leituras das sessões e do relógio em cada uma. `bin/codex_estado.sh:24–26`, `bin/codex_estado.sh:41–49`, `bin/codex_estado.sh:62–79`, `bin/gerar_codex_estado.py:162–177`
- **Selo sem mordida e ordem de trava.** A prova anexada tem um RED observado, mas a asserção aceita atraso alheio à regra. A ordem atual serializa a publicação depois de decidir a espera com um carimbo potencialmente obsoleto. `x_red.txt:1`, `bin/tests/test_codex_estado_evento.sh:93–100`, `bin/codex_estado.sh:62–79`
- **Pouso antes do pré-requisito e campo com dois significados.** A pista pede tratar achados procedentes antes do opus final. A autoria do selo, a aprovação final e o pouso ficam [nao verificado]. `ultima_execucao` significa saída do evento depois de adquirir a trava, inclusive com erro. `ultimo_bruto` pode significar tanto «push confirmado» quanto «índice local limpo». `app/docs/PISTA.md:106–116`, `x_brief.md:8`, `bin/codex_estado.sh:62–75`, `bin/codex_estado.sh:82–89`

### 6. Primeiro efeito real depois do pouso [nao verificado]

1. **Conferir a versão viva antes de rearmar.** Na VM, usar `git -C /home/ronald/saas-hasner rev-parse HEAD` e `systemctl --user cat hasner-codex-estado.path hasner-codex-estado.service`. Conferir os bytes de `bin/codex_estado.sh` contra o commit aprovado, o `ExecStart` e o `dia.conf` efetivo para hoje e amanhã. O pouso do instrumento tem rito próprio. A revisão viva e os drop-ins efetivos ficam [nao verificado]. `app/docs/LEIS.md:131`, `bin/hasner-codex-estado.service:6–11`, `bin/hasner-codex-estado.path:2–11`, `bin/codex_estado.sh:41–51`
2. **Rearmar na sessão de usuário.** Em ordem, `systemctl --user daemon-reload`, `systemctl --user reset-failed hasner-codex-estado.service hasner-codex-estado.path` e `systemctl --user start hasner-codex-estado.path`. Se o drop-in precisar ser preparado, rodar `systemctl --user start hasner-codex-estado.service` uma vez e registrar esse disparo manual separadamente. Usar `systemctl --user show` para conferir `ActiveState`, `SubState`, `Result`, `ExecMainStatus` e os limites efetivos. O alvo para o vigia é `active (waiting)`, com o `oneshot` concluindo com sucesso. `bin/codex_estado.sh:41–51`, `bin/hasner-codex-estado.path:9–14`, `bin/hasner-codex-estado.service:6–11`, `bin/recursos.sh:198–212`
3. **Medir pelo evento e pelo remoto.** Depois do rearme, registrar as partidas durante uma rajada sem resposta final e verificar vigia ativo e zero novos commits do documento. Em seguida, registrar a hora de uma resposta final nova e a primeira confirmação no `origin`. Usar `git -C /home/ronald/hasner-relato log -1 --format='%H %cI %s' -- CODEX-ESTADO.md` para identificar o commit de evento e `git -C /home/ronald/hasner-relato ls-remote origin <ref-publicada>` para confirmar que chegou ao remoto. Registrar intervalo entre partidas, latência da resposta até a confirmação remota, SHA e presença da resposta raspada. O commit da rodada de cinco minutos tem outra origem. Todas as medidas reais ficam [nao verificado]. `bin/codex_estado.sh:62–89`, `bin/relato.sh:247–262`, `bin/hasner-relato.timer:4–7`

## 12/12 13:31 · sessao 3ab27b515aa0 · LIMPEZA-3-DISCO-1212-1318 · censo · origem=Code

RESUMO: bloqueia 4 | proximo: fechar o plano seco com prova de uso, de restauração, de leitores e de publicação no RELATO | onde: bin/retencao_disco.py:520

O aval das 13:18 substitui o das 09:35. A ordem agora é **já**, com lista e tamanho por item no RELATO antes do apply e `df` antes e depois. Os quatro bloqueios são a prova por cópia, a cobertura dos leitores de sessões, a identidade dos volumes Docker e a falta de uma trava que exija o seco publicado. Usei o censo anterior para o inventário de cópias, escritores e corridas. Esta leitura ficou restrita à cópia do código e aos anexos. `limpeza_3_disco_1212_1318.txt:1`, `censo_0935.md:1`, `bin/retencao_disco.py:535`, `bin/relato.sh:48`.

## 1. Contrato de elegibilidade de `wt-*`

A porta combina **pousada OU fechada OU (sem agente E sem job E último commit há mais de 72 h)** com os vetos e a guarda. Processo vivo, Codex vivo, job ativo ou vínculo com componente da ORDEM VIVA conservam a cópia. Se um ramo de elegibilidade se prova, ele basta para essa parte da decisão. Qualquer veto ou guarda indispensável que fique desconhecido conserva a cópia. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:4`.

| Condição | Função existente e resposta na falta de prova |
|---|---|
| **Pousada** | `rc_sem_colher.pousos(raiz_viva)` lê o último evento de pouso, repouso ou revert por obra no histórico do `HEAD` da viva. Falha Git levanta. ID ausente fica fora do mapa e o juiz só reconhece o primeiro ID do assunto. Sem prova atribuível àquela obra, esse ramo fica desconhecido. `rc_sem_colher.encerradas()` agrega o estado de `PROXIMO.md` ao pouso para o universo que recebe. `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:431`, `bin/rc_sem_colher.py:448`. |
| **Fechada** | `hook_stop_fila1._item_fechado(celulas)`, com a linha identificada por `rc_sem_colher._linhas_obras()`. Linha curta dá `False`. ID ausente, linha ambígua ou fonte ilegível deixam o ramo desconhecido. `_fim_no_proximo()` devolve `None` sem declaração reconhecida. `bin/hook_stop_fila1.py:157`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:701`. |
| **Sem agente** | `raias_estado._declaradas()` e `ler()` dão o vínculo declarado por basename. Pasta ausente vira mapa vazio e `.agente` ilegível é pulado. `disjuntor.agentes_sem_entrega()` dá IDs pendentes ou `None` para **um** transcript. `medir_b1()` vê cópias citadas e pode devolver `disparo=False` por falta de leitura. Silêncio ou cobertura incompleta deixam a condição desconhecida. `bin/raias_estado.py:51`, `bin/raias_estado.py:93`, `bin/raias_estado.py:125`, `bin/disjuntor.py:494`, `bin/disjuntor.py:541`. |
| **Sem job** | `rc_sem_colher.jobs_vivos()` cobre o `argv` local que cita `logs/<OBRA>`. `ps` com erro levanta, e `pwdx` pode perder o processo. `suite.sh::_rp_estima` consulta `estado` de pista e pista3, falha em host ou resposta ilegível e agrega fila e execução. `_rp_executa` registra host, ID e SHA da foto. É preciso cruzar local e remoto pelo pedido e pela cópia, incluindo foto suja com SHA diferente do HEAD. Fonte ou correlação faltando conserva. `bin/rc_sem_colher.py:465`, `bin/suite.sh:496`, `bin/suite.sh:631`, `bin/suite.sh:665`. |
| **Último commit há mais de 72 h** | `raias_estado.ler()` usa a consulta Git `_git()` e `%ct`, mas só calcula idade arredondada para `main..HEAD` quando há commit à frente. `idade_h=None`, erro ou saída vazia ficam desconhecidos. Reusar a consulta Git sobre o HEAD da própria cópia e comparar o timestamp em segundos com `72 × 3600`. Juiz existente que já responda a esse corte para toda cópia: [nao verificado]. `bin/raias_estado.py:42`, `bin/raias_estado.py:97`, `bin/raias_estado.py:117`, `limpeza_3_disco_1212_1318.txt:1`. |
| **Processo vivo** | `retencao_disco.argv_e_cwd_vivos()`, `alguem_dentro()` e `inodes_abertos()` cobrem argv, cwd e FDs visíveis. `_saida_tolerante()` descarta erro e pode devolver vazio ou saída parcial. `_prova_pid()` distingue PID ilegível, reciclado e morto para uma identidade conhecida. Ocorrência positiva veta. Varredura incompleta ou identidade inconclusiva conserva. `bin/retencao_disco.py:103`, `bin/retencao_disco.py:111`, `bin/retencao_disco.py:126`, `bin/retencao_disco.py:293`, `bin/hook_stop_fila1.py:715`. |
| **Codex vivo** | `retencao_disco.ler_chamadas()` dá `None` sem cobertura ou `abertos` por hash12 e PID. `rc_sem_colher._lease_viva()` sonda vaga por obra, mas dá `False` também com a meta-trava ocupada. Para a worktree, usar a lease do inode que `codex_admissao` realmente segura. Trilha desconhecida, meta ocupada, vínculo ambíguo ou lease inacessível conservam. `bin/retencao_disco.py:152`, `bin/rc_sem_colher.py:747`, `bin/codex_admissao.py:179`, `bin/codex_admissao.py:219`, `bin/codex_admissao.py:265`. |
| **ORDEM VIVA** | `hook_stop_fila1._linha_da_ordem_viva()` dá `ok`, `parado`, `ausente` ou `sem-marcador`. Reusar `rc_sem_colher.defeito_raias()`/`frescor_raias()` e `raias()` sobre o BACKLOG da viva. O veto inclui o ID da ordem e suas obras integrantes, mesmo fora da cabeça da raia. Na cópia, `ORDEM-VIVA-1012-1105` inclui PAR, INTERVALO e FOLHA. **Achado:** `raias()` corta por vírgula inclusive dentro das notas de INSTRUMENTO. Entrada ambígua, carimbo não conferido ou ponteiro sem `ok` conservam. Leitor canônico que já devolva todos os integrantes normalizados: [nao verificado]. `bin/hook_stop_fila1.py:247`, `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:828`, `bin/rc_sem_colher.py:862`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1996`. |

**Reuso.** Importar os módulos irmãos pelo `bin/`, como já fazem `rc_sem_colher.py` e `disco_estado.py`, e passar a raiz viva explicitamente. Usar `disjuntor._obra_do_caminho()` no universo que ele cobre, com os vínculos explícitos de `.agente`, JSON de vaga e registros do censo anterior para os demais casos. `None` desse reconhecedor significa vínculo sem prova. Para pista, reaproveitar a consulta existente por uma entrada de leitura, sem carregar `suite.sh` como biblioteca com execução de topo. A retenção compõe os resultados e conserva o desconhecido. Onde a autoridade hoje mistura “livre” e “não consegui ler”, a resposta precisa vir da autoridade, sem duplicar o juiz. `bin/rc_sem_colher.py:149`, `bin/disco_estado.py:268`, `bin/disjuntor.py:3158`, `bin/disjuntor.py:3203`, `bin/raias_estado.py:125`, `bin/codex_pergunta.sh:1087`, `bin/suite.sh:161`, `bin/suite.sh:496`.

## 2. Contagem das cópias

| Resultado | Linhas e tamanho |
|---|---|
| **Elegíveis confirmadas** | **Pousada 0 / 0 GB. Fechada 0 / 0 GB. Sem agente, sem job e commit >72 h 0 / 0 GB.** A prova de ausência de uso falta para os três ramos. Exemplo com fecho e vínculo documentados na cópia: `wt-codex-expiracao-da-aberta-copia-antiga-214840`, que ainda fica pela guarda de uso. `copias.tsv:1`, `app/docs/RELATO.md:161`, `app/docs/BACKLOG.md:1226`, `limpeza_3_disco_1212_1318.txt:1`. |
| **Veto de caminho** | **15 / 1,237 GB** pela expressão global vigente: 10 `cron-nao-cabe-sombra`, 4 `intervalo-diff` e 1 `sombra-virada`. `copias.tsv:1`, `bin/retencao_disco.py:35`, `bin/retencao_disco.py:79`, `bin/retencao_disco.py:87`. |
| **Veto pela ORDEM VIVA na cópia do código** | **Pelo menos 49 / 4,130 GB** com nome no formato do wrapper e vínculo reconhecível no BACKLOG da cópia. PAR 20, INTERVALO 5, FOLHA 8, ATELA 8, CUSTO-TURNOS 2, SAÍDA-NOTURNA 2 e uma de cada em ACORDA, CADEIA, COMPETÊNCIA e CURA-DE-FASE. São **pelo menos 64 / 5,367 GB** com os vetos de caminho acima, sem sobreposição entre esses dois grupos. Outros nomes, vínculos explícitos e o ponteiro efetivo em prod às 13:15: [nao verificado]. `copias.tsv:1`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1996`, `bin/disjuntor.py:3203`, `bin/codex_pergunta.sh:643`. |
| **Retidas por falta de prova** | **Todo o universo medido de 737 `wt-*` fica nesta rodada de evidência**, incluindo os vetos acima. A transcrição que consegui somar cobre 736 linhas. Nela, 565 têm idade informada `>72 h` e somam 45,077 GB, 145 têm `≤72 h` e somam 18,898 GB, e 26 trazem `-` e somam 1,589 GB. São subtotais conferidos, com `KB` interpretado como KiB. O fechamento exato da diferença de uma linha por faixa e tamanho fica [nao verificado]. `limpeza_3_disco_1212_1318.txt:1`, `copias.tsv:1`, `bin/retencao_disco.py:97`. |
| **Sem vínculo com obra** | Total real [nao verificado]. As **26 linhas sem registro Git** têm HEAD e idade de commit ausentes. Esse campo mede registro e o vínculo pode estar no nome, no `.agente`, na vaga ou em documentação. `copias.tsv:1`, `bin/disjuntor.py:3203`, `bin/raias_estado.py:125`, `bin/codex_pergunta.sh:1087`. |

A sonda permite aplicar o corte à **coluna** de idade e testar a expressão de caminho. Ela deixa sem prova, por linha, pouso ou fecho, agente, job local/remoto, processo, Codex, vínculo completo com a ordem e guardas de remoção. `no_main`, idade da pasta e contagens de modificados/novos servem à triagem e ao rescaldo. `copias.tsv:1`, `bin/rc_sem_colher.py:431`, `bin/retencao_disco.py:126`, `bin/codex_pergunta.sh:314`.

## 3. Guarda antes de remover

1. **Travar e identificar.** Abrir o diretório canônico, tomar `flock` exclusivo não bloqueante **no mesmo inode** da lease da worktree e manter o descritor até conferir o resultado final. Confirmar inode, Git comum, registro, HEAD, branch e vetos dentro da guarda. Conferir montagens e binds pelo host, namespaces relevantes e montagens declaradas em containers. `--one-file-system` sozinho deixa passar bind no mesmo dispositivo. A trava da worktree cobre o wrapper. Exclusão equivalente para pouso, suíte, pista e outros usuários do caminho: [nao verificado]. Falta de cobertura conserva. `bin/codex_admissao.py:93`, `bin/codex_admissao.py:179`, `bin/codex_admissao.py:219`, `bin/codex_pergunta.sh:654`, `bin/codex_pergunta.sh:1134`, `bin/suite.sh:887`, `bin/retencao_disco.py:319`, `censo_0935.md:1`.
2. **Guardar a foto inteira.** Criar `refs/rescaldo/<data>/<wt>` com criação exclusiva e verificar que resolve ao HEAD medido. Em `logs/rescaldo/`, guardar patch binário em duas camadas, **HEAD → índice** e **índice → disco**. Guardar o índice e suas dependências quando o patch não expressar estágios, flags ou estado especial. Inventariar e arquivar novos e ignorados relevantes com conteúdo, pathname, tipo, modo, symlinks e diretórios vazios pertinentes, sem seguir links ou mounts. Ignorado de valor desconhecido entra na guarda ou a cópia fica. Registrar branch, ponta, identidade da origem e checksums. Tratar material de operação Git em curso e pontas exclusivas fora do HEAD como guarda adicional ou veto. Manter o material bruto privado. `limpeza_3_disco_1212_1318.txt:1`, `bin/codex_pergunta.sh:306`, `bin/codex_pergunta.sh:314`, `bin/suite.sh:607`, `app/docs/RELATO-ARQUIVO.md:48582`, `bin/relato.sh:226`.
3. **Provar a volta e lidar com colisão.** Recriar em destino isolado a partir da ref, restaurar o índice e o disco, repor os extras e comparar HEAD, índice, estados Git, tipos, modos e hashes com o manifesto. Colisão de ref ou de arquivo só permite retomar se a identidade e a guarda anterior conferirem integralmente. Divergência, guarda parcial ou restauração falha conservam a cópia e os artefatos existentes. O precedente verificou ref e tar e registrou o caminho de volta. Prova desta obra: [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48582`, `app/docs/RELATO-ARQUIVO.md:48584`, `bin/retencao_disco.py:312`, `bin/retencao_disco.py:459`.
4. **Respeitar `.recusa`.** Inventário recusado tem ordem própria de descarte sob lease livre e veta copiar ou commitar o conteúdo. A retenção fica fora desse descarte e conserva a cópia. `LEASE_PERDIDA` veda copiar, commitar **e remover**, mesmo se outra sondagem posterior parecer livre. Estado de recusa que não se consegue apurar conserva. `bin/codex_pergunta.sh:1127`, `bin/codex_pergunta.sh:1138`, `limpeza_3_disco_1212_1318.txt:1`.
5. **Baixar worktree, depois branch.** Após a guarda conferida e a releitura dos vetos, usar a baixa Git para registrada e conferir que sumiram o diretório e o registro. Para branch, guardar e verificar também a ponta que será apagada. Só apagar após a baixa completa, com a ponta ainda igual à guardada e a lista atual de **todas** as worktrees confirmando nenhum outro checkout. `main` fica sempre. Arquivo de root que impeça completar, permissão desconhecida ou mount conservam o alvo sem escalada automática. Se já houve baixa Git com resto em disco, registrar **parcial**, preservar a guarda e manter a branch. Há precedente desse resto em `.ruff_cache`. `limpeza_3_disco_1212_1318.txt:1`, `bin/codex_pergunta.sh:654`, `bin/codex_pergunta.sh:1138`, `bin/arvore_do_push.sh:69`, `app/docs/RELATO-ARQUIVO.md:48584`.

## 4. `codex_ws`

**Quantas liberam após a baixa: [nao verificado].** Os 32 G são ocupação agregada. A sonda não traz inventário `codex_ws/<sha>`, trilha `chamadas.log`, mtime, processos nem igualdade blob a blob. Um SHA que fique como HEAD de qualquer outra worktree continua preso. A regra atual também conserva diretório que contém worktree registrada, hash jamais visto ou usado há até 48 h, uso recente de **qualquer** obra ligada ao hash12, `ini` aberto com PID vivo, trilha sem cobertura, mtime recente, uso em argv/cwd/FD e divergência da árvore Git. Na ação ainda há a guarda de `.rm.<sha>`, releitura da trilha e conferência do conteúdo. O produtor relê a lista Git pós-baixa e aplica o mesmo critério vigente. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:152`, `bin/retencao_disco.py:196`, `bin/retencao_disco.py:207`, `bin/retencao_disco.py:240`, `bin/retencao_disco.py:263`, `bin/retencao_disco.py:301`.

## 5. Leitores de sessões

| Leitor | Janela, leitura de `.jsonl` com mais de 7 dias e efeito de `.gz` ou saída |
|---|---|
| `gerar_codex_estado.respostas()` e publicação por `codex_estado.sh`, inclusive via RELATO | Varre e abre todo `*.jsonl` recursivo. **Sim.** As 24 h só rotulam histórico e o corte de 20 respostas é posterior à leitura. As duas ações somem com finais, contagem de omitidas e, se faltarem recentes, a última resposta. Também retiram da leitura a validação JSON daquele arquivo. `bin/gerar_codex_estado.py:77`, `bin/gerar_codex_estado.py:132`, `bin/codex_estado.sh:24`, `bin/codex_estado.sh:70`, `bin/relato.sh:159`. |
| `codex_limite_estado.ler_semanal()` via ESTADO | Até os 40 `*.jsonl` mais recentes por mtime, sem corte temporal. **Pode.** As duas ações podem trocar ou apagar a última foto de `rate_limits`, `plan_type` e os limites exibidos. `bin/codex_limite_estado.py:99`, `bin/codex_limite_estado.py:222`, `bin/gerar_estado.py:277`. |
| `codex_limite_estado.leituras_semanais()` e `orcamento_do_dia()` via disjuntor | A primeira usa mtime e timestamp desde o corte dado. **Pode** se o corte for antigo. O chamador do orçamento usa a meia-noite local do dia, portanto **não** abre arquivo com mtime de mais de 7 dias nessa via. As duas ações retiram leituras do arquivo em janelas que o incluam. Sem leitura ou reset válido, o orçamento devolve `None`. `bin/codex_limite_estado.py:131`, `bin/codex_limite_estado.py:165`, `bin/disjuntor.py:4466`. |
| `codex_limite_estado.tokens_por_papel()` via disjuntor | Dia solicitado, corrente no disjuntor, pelo `thread_id` da chamada. **Pode**, pois seleciona nome e ID sem filtrar mtime. As duas ações retiram o total de tokens da sessão do papel correspondente. `bin/codex_limite_estado.py:185`, `bin/disjuntor.py:4458`. |
| `hasner-codex-estado.path` e `codex_estado.sh::apontar()` | Observam metadados da raiz e dos diretórios de hoje e amanhã. **Não abrem JSONL.** A mudança de arquivo em data antiga não é um gatilho recursivo garantido. A releitura seguinte do gerador segue a regra acima. `bin/hasner-codex-estado.path:2`, `bin/hasner-codex-estado.path:10`, `bin/codex_estado.sh:41`. |
| `vercota` | No gráfico, o Codex abre arquivos da janela de 12 h por padrão mais 4 h e o arredondamento para a meia hora. `H` é configurável. Sem pontos, vasculha os 8 mais recentes sem corte de idade. **Pode**, por solicitação longa ou pelo fallback. `.gz` ou saída pode retirar pontos, última foto e previsão de reset. `--tabela` termina antes do ramo Codex. O ramo Claude lê `~/.claude/projects` por janela e calibração, sem usar `/tmp/claude-1001`. `vercota.txt:9`, `vercota.txt:36`, `vercota.txt:42`, `vercota.txt:108`, `vercota.txt:130`, `vercota.txt:148`, `vercota.txt:344`. |
| `veraval` | Usa `~/.claude/projects/**/*.jsonl`, janela padrão 6 h configurável, mtime e timestamp. **Pode** abrir transcript dessa outra raiz com mais de 7 dias se `H` for ampliado. O teto de 60 min é por aval, após a leitura. Comprimir ou tirar um transcript daquela raiz perde avais e turnos. Os dois alvos desta obra ficam fora de seu glob. `veraval.txt:6`, `veraval.txt:18`, `veraval.txt:27`, `veraval.txt:43`. |
| `retencao_disco` e `disco_estado` | `medir_codex_sessions()` conta `.jsonl` com mtime >7 dias. `medir_tmp_code()` conta `*/*/tasks/*.output` >24 h. **Não abrem conteúdo JSONL.** `.gz` ou saída reduz as respectivas contagens. O `du` de `disco_estado` mede as árvores sem corte de idade e reflete o espaço restante. `bin/retencao_disco.py:330`, `bin/retencao_disco.py:343`, `bin/disco_estado.py:160`. |
| `selo_espera_por_processo.sh` | Lê scripts `*.sh` no scratchpad selecionado por `ESTEIRA_SCRATCH` ou pelo glob de sessões, **sem janela** e sem abrir `.jsonl`. Comprimir scripts ou retirar a pasta enfraquece o selo. Sem pasta ele ainda conta `bin/` e informa `scratch=nao_achado`. `bin/selo_espera_por_processo.sh:50`, `bin/selo_espera_por_processo.sh:58`, `bin/selo_espera_por_processo.sh:67`. |

**Decisão por classe.** Manter os `.jsonl` do Codex nesta versão. Os **10.125 arquivos e 9.393.526.300 bytes** antigos são universo medido, não economia autorizada. Compressão passa a ser opção quando descoberta e leitura de `.gz` preservarem as janelas, ordenação e saídas de todos os consumidores, inclusive `vercota`. Retomada de sessão pelo cliente externo: [nao verificado]. No tmp, manter scripts cobertos pelo selo e material citado ou único. `.output`, cache e temporário comprovadamente descartáveis podem sair após prova da sessão e do arquivo. Material antigo cuja leitura e restauração forem comprovadas pode ser comprimido com conferência de integridade. Para os itens concretos da sonda, essa classificação e a cobertura de consumidores fora da cópia são [nao verificado]. `tmp_sessoes.txt:1`, `bin/gerar_codex_estado.py:80`, `bin/codex_limite_estado.py:104`, `vercota.txt:132`, `bin/selo_espera_por_processo.sh:50`, `bin/retencao_disco.py:435`.

## 6. `/tmp/claude-1001`

A prova proposta exige uma sessão individual identificada sob a raiz canônica e uma varredura completa que encontre o **arquivo mais novo** com mtime estritamente superior a 168 h de idade. Conferir cada processo relevante por `cwd`, FD por caminho e inode, e argv resolvido no contexto do processo. Conferir aliases, montagens e identidade do PID. Repetir imediatamente antes da ação, com exclusão ou outra garantia contra novo uso durante a remoção. Erro de leitura, montagem, mtime futuro, arquivo novo, candidato vazio sem idade demonstrável ou processo encontrado conservam. Os helpers atuais dão sinais positivos, mas o modo tolerante perde erros. A exclusão comum com o produtor da sessão é [nao verificado]. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:103`, `bin/retencao_disco.py:111`, `bin/retencao_disco.py:126`, `bin/retencao_disco.py:293`, `bin/hook_stop_fila1.py:727`.

**Nunca sai pela regra de sessão:** raiz `/tmp/claude-1001`, agrupadores compartilhados como `s/` e `-home-ronald-saas-hasner/`, alvo vivo ou desconhecido, symlink, mount e caminho protegido ou fora da raiz. Scripts que o selo lê e material referenciado ficam enquanto o leitor depender do caminho. O anexo tem um agrupador e uma entrada com `-56363 h`, e entradas grandes com 0–27 h. As quatro entradas antigas no formato UUID sob o projeto somam 95.328 KiB e ainda precisam da prova de uso e conteúdo. Saí

[truncado em 20000 de 30563 caracteres]

## 12/12 13:30 · sessao 2cf4dc1d7bf7 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: delimitar quem constrói e explicitar onde o APROVA-DIFF já é exigido | onde: CLAUDE.md:296-303

## 1. Cláusula contra os dois cortes

A p2 cura a entrega indevida dos selos exclusivos apontada na p1. Restam dois bloqueios de redação. **Autoria:** a frase “fora da petrea […] o Codex constroi” abrange `crons.py` e `models/`, que a própria cláusula mantém com o opus. A frase “o que ele recusa o opus constroi” também abrange recusas do inventário que o disjuntor não atribui ao opus. **Porta:** “a PORTA do item 2 e conduta” generaliza a transição. O recibo já é exigido para merges que tocam `bin/`, inclusive para este diff por causa do `.ref`. (`CLAUDE.md:293-303`, `CLAUDE.md:271-276`, `bin/codex_pergunta.sh:283-291`, `bin/disjuntor.py:3893-3900`, `bin/disjuntor.py:2447-2460`)

| Trecho | Comparação com os cortes |
|---|---|
| `CLAUDE.md:115,285-288` | Acrescenta contexto editorial e mantém a definição de 0045: JUIZ-FECHADA mais três tags. Os cortes mudam autoria e vigência. O juiz e as tags citados conferem. (`x_cortes.txt:1-2`, `bin/codex_pergunta.sh:285-303`) |
| `CLAUDE.md:289-293` | Equivale aos cortes quanto à autoria: dez itens e seus selos, `CLAUDE.md` e `.claude/` passam ao Codex para obras abertas depois de 0950. As exclusões ficam no rito antigo. O tratamento dos selos mistos explicita “os selos deles”. DIETA-CODEX e HOOK-STOP-9G ficam no rito antigo. `crons.py` e `models/` são uma explicitação do CODEX 2. (`x_cortes.txt:1-2`, `CLAUDE.md:271-276`) |
| `CLAUDE.md:294-295` | Equivale a 0945: todo diff que toca a pétrea exige mão única, opus final completo e `APROVA-DIFF` antes do merge. Alterar JUIZ-FECHADA ou PROIBIDOS exige esse rito. (`x_cortes.txt:1`) |
| `CLAUDE.md:296-299` | Mantém a vigência do instrumento após o pouso e acrescenta uma descrição da guarda atual. Falta enunciar o outro marco literalmente: a **reescrita do CLAUDE.md entra já**, sem esperar o comboio. O ajuste do selo segue como entrega de 0945, fora deste diff textual. (`x_cortes.txt:1-2`, `diff.patch:1`, `bin/tests/test_wrapper2_lista_fechada.sh:65-98`) |
| `CLAUDE.md:300-303` | Preserva a homologação por evidência em mão dupla e estende às duas skills a remissão de autoria. A generalização “o Codex constroi” conflita com as exceções do CODEX 2. “Opus final completo so em MAO UNICA” já vinha do texto anterior, mas continua em tensão com o recibo de `bin/` comum e com as exigências expressas para concorrência, schema e multi-tenant. (`diff.patch:1`, `CLAUDE.md:163-166,271-276`, `bin/disjuntor.py:2447-2459`) |

**Autoria para obras abertas depois de 0950, com a guarda nova em vigor.** Até o pouso da mudança, a cópia ainda recusa ao Codex a pétrea inteira. Obras abertas antes seguem o rito antigo. “Opus” na tabela indica a responsabilidade do rito. Para `CLAUDE.md` isolado, a guarda atual admite a atuação da sessão, enquanto o subagente construtor não abre por esse caminho. (`x_cortes.txt:1-2`, `CLAUDE.md:289-299`, `bin/disjuntor.py:3893-3900`, `bin/tests/test_agente_no_modelo.sh:171-175`, `app/docs/RELATO.md:7866`)

| Caminho ou grupo | Pela cláusula | Pelos cortes | Fonte |
|---|---|---|---|
| `bin/codex_pergunta.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/disjuntor.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/hook_stop_fila1.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/deploy.sh` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `bin/pista_certifica.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/mao_unica.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/raspar_publico.py` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `bin/commit_msg.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/hooks.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/pre-push.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/codex_admissao.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/codex_vagas.conf` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| Selos que nomeiam exclusivamente um ou ambos os excluídos | Opus | Opus, pois ficaram fora da entrega | `CLAUDE.md:291`, `x_cortes.txt:1` |
| Selos que nomeiam só itens entregues | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| Selos mistos | Codex | Codex, pela leitura de “os selos deles” | `CLAUDE.md:291-292`, `x_cortes.txt:1` |
| `CLAUDE.md` e `.claude/` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `.git*` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `app/config/crons.py` e pacote `models/` | Opus pela regra específica. A frase geral diz Codex. | Opus pelo CODEX 2, sem transferência nos cortes | `CLAUDE.md:271-276,293,300`, `x_cortes.txt:1-2` |

Executei `fechada()` sobre o texto dos selos da cópia, em memória. São **10 exclusivos dos excluídos, 45 exclusivos dos entregues e 4 mistos**. Os 10 coincidem com o laudo. Os mistos são `test_codex_pergunta.sh`, `test_codex_sonda.sh`, `test_orcamento_contexto.sh` e `test_wrapper2_lista_fechada.sh`. No wrapper de construção, a classificação considera também o texto da base. (`bin/codex_pergunta.sh:297-302,347-350`, `x_laudo_p1.md:5`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_sonda.sh:2`, `bin/tests/test_orcamento_contexto.sh:20`, `bin/tests/test_wrapper2_lista_fechada.sh:3-4`)

## 2. Pontos do laudo da p1

| Ponto | Estado na p2 |
|---|---|
| **1. Selos exclusivos** | **Curado.** A exclusão está expressa. Recalculei em memória o multiconjunto do selo e obtive correspondência exata com as **857** entradas do `.ref`. O diff fornecido troca 12 linhas de lei por 20 na p2. (`x_laudo_p1.md:5`, `CLAUDE.md:289-292`, `bin/tests/test_claude_md_regras_preservadas.sh:116-129`, `bin/tests/claude_md_linhas.ref:857`) |
| **2. Lápide 78** | **Fora deste diff; pendência confirmada.** A lápide guarda recortes da edição anterior. Faltam o texto integral substituído e a formulação de vigência por volta que o laudo pede. (`x_laudo_p1.md:8`, `app/docs/LAPIDES.md:922-950`, `CLAUDE.md:285,308-311`) |
| **3. Porta de merge** | **Aberto em parte.** A p2 passou a declarar a diferença entre conduta e instrumento. Falta dizer que `APROVA-DIFF` já é exigido por `bin/` e `migrations/`, mesmo quando o juiz dá mão dupla. (`x_laudo_p1.md:9`, `CLAUDE.md:296-299`, `bin/disjuntor.py:2378-2390,2460`) |
| **4. Mensagem de pouso** | **Fora deste diff.** O laudo relata integral sem `r.rc`, vizinhos com `rc 1` e autoria imprecisa. Mensagem e resultados da p2: [nao verificado]. (`x_laudo_p1.md:10`) | [nao verificado]
| **5. Lançador** | **Fora deste diff.** O laudo relata que o lançador aceitava `rc` com `so_base.txt` não vazio sem comparar os nomes. Correção do lançador: [nao verificado]. (`x_laudo_p1.md:11`) |
| **6. Digest** | **Fora deste diff.** O código confirma `HEAD` como padrão e aceita base explícita. `c060081f4` é a base indicada no laudo para isolar a p1. O digest real e o efeito de SELO-SO e DIETA: [nao verificado]. (`x_laudo_p1.md:2,12`, `bin/disjuntor.py:2471-2483,4813-4817`) |

Integral, suíte, selos executados e log do RED da p2: [nao verificado]. O recálculo do `.ref` e as chamadas isoladas aos juízes foram em memória. (`x_laudo_p1.md:14`, `bin/tests/test_claude_md_regras_preservadas.sh:122-138`)

## 3. O que a cópia confirma sobre a guarda

- **`codex_pergunta.sh`:** o mesmo inventário roda no pré-check, na revalidação e no fim da volta. Recusa no pré-check ou na revalidação sai com **rc 2**. Recusa pelo inventário final sai com **rc 3**. A referência a `#G:py_iso_fim, rc 3` confere para o fim. (`bin/codex_pergunta.sh:189,736-743,1039-1046,1123-1146`)
- **`disjuntor.py`:** executa o bloco JUIZ-FECHADA do wrapper. `agente_nega` ainda abre pela lista antiga e pelas tags de `models/`, `crons.py`, `.claude/` e `.git*`, com um caminho elegível no `ARQUIVOS:`. `p_claudemd` fica fora dessa abertura. Para selos, o hook lê o arquivo existente na raiz que consulta. O wrapper lê a cópia de trabalho e a base. (`bin/disjuntor.py:3893-3900,3990-4013,4078-4099`, `bin/codex_pergunta.sh:347-357`)
- **`mao_unica.py`:** executei o juiz sobre os dois caminhos da p2 e ele retornou **mão dupla**. A frase sobre “a petrea isolada” é ampla: o juiz ainda pode dar mão única por um termo no caminho, como `export` em `.claude/skills/dinheiro-e-exportacao/SKILL.md`, ou por exclusão de arquivo que ele classifica como usado em produção. (`bin/mao_unica.py:22-30,190-237`)
- **`commit_msg.sh`:** no commit de merge, chama a aprovação do diff guardado **antes** da classificação de mão. Um merge só de `CLAUDE.md`, `.claude/` ou `.git*` dispensa recibo quando nenhum caminho aciona `GUARDADO_RE`. O diff fornecido contém `bin/tests/claude_md_linhas.ref`, então já exige recibo para a árvore que for ao merge. Instalação dos hooks, pouso e comportamento em produção: [nao verificado]. (`bin/commit_msg.sh:29-42`, `bin/disjuntor.py:2375-2390,2460-2483,2532-2558`, `diff.patch:1`)

## 4. Leitores e dependências

- **Texto de trabalho.** `RAIAS 3` ainda descreve a abertura antiga. O CODEX 2 e as duas skills recebem uma substituição expressa **de autoria**. Permanecem a descrição da guarda atual e a instrução da skill que limita a escrita a `app/` e `bin/`. A futura escrita em `CLAUDE.md` e `.claude/` depende também dessa fronteira de execução. (`CLAUDE.md:234-241,271-276,301-303`, `.claude/skills/codex-e-agentes/SKILL.md:23-43`, `.claude/skills/cura-e-selos/SKILL.md:49-51`, `bin/codex_pergunta.sh:1068-1079`)
- **Selos.** `test_agente_no_modelo.sh` extrai RAIAS 3 e CODEX 2 e cobra a forma antiga. `test_wrapper2_lista_fechada.sh` ainda cobra a recusa dos itens que serão entregues e a abertura do opus. Ambos continuam alinhados à guarda desta cópia. O selo de preservação cobra nomes, existência da lápide e hashes de linhas. A correspondência do `.ref` comprova o texto, enquanto a fidelidade ao corte depende da comparação literal. (`bin/tests/test_agente_no_modelo.sh:330-349,366-381`, `bin/tests/test_wrapper2_lista_fechada.sh:65-98`, `bin/tests/test_claude_md_regras_preservadas.sh:66-76,116-129`)
- **Hooks e publicação.** `PreToolUse` chama o disjuntor, que consulta o wrapper. O hook de mensagem delega ao disjuntor no merge e ao selo da LEI-AKITA, que lê `CLAUDE.md`. O agente final escreve o recibo, e o `relato.sh` leva o `CLAUDE.md` para publicação pela raspagem. A redação nova já pode chegar a leitores do documento enquanto a guarda da cópia ainda aplica a distribuição antiga. (`.claude/settings.json:62-70`, `bin/disjuntor.py:3990-4013,4273-4275`, `bin/commit_msg.sh:33-44`, `bin/tests/test_lei_akita.sh:30-47`, `.claude/agents/verificador.md:7-12`, `bin/relato.sh:213-215,241-246`)

## 5. Regra viva retirada

O diff fornecido não demonstra supressão de outra regra viva sem corte. O veto absoluto à mudança da lista vira veto **sem o rito**, por 0945. A vigência por volta desde 04/12 cede, para a transferência de autoria, ao critério de **obra aberta depois** de 0950, com rito antigo para as anteriores. A omissão concreta é de **registro histórico na lápide**. O problema vivo é a contradição de autoria remanescente em `CLAUDE.md:299-300`. (`diff.patch:1`, `x_cortes.txt:1-2`, `CLAUDE.md:289-303,308-311`, `app/docs/LAPIDES.md:922-950`)

## 6. Classe CODEX item 6 da rejeição da p1

**[nao verificado] para o bloqueio 1.** A p1 registra `CLASSE-REPROVACAO: ACHADO` e cita “Selos exclusivos dos dois excluidos seguem fechados”. O trecho mostra que a ressalva aparece numa conferência citada pelo opus. Para atribuir **(b)**, faltam a resposta Codex e o descarte da triagem. Para **(a)** ou **(e)**, falta a pergunta. O opus viu o problema na p1, portanto o laudo também não sustenta **(d)**. **(c)** cabe à verificação da execução de RED e suíte, não ao erro de escopo textual que reprovou a p1. (`x_laudo_p1.md:1-5,14`, `.claude/skills/cura-e-selos/SKILL.md:52-60`, `.claude/agents/verificador.md:19-22`)

## 12/12 13:30 · sessao 749ce00d08e0 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: excluir recusas do rescaldo da fatia e preparar o dry-run por item | onde: bin/codex_pergunta.sh:1138

**1. Dos dois bloqueios anteriores, um foi resolvido no texto.** O item 4 limita os volumes Docker a inventário. A poda fica restrita ao build cache no recorte vigente de 168 h. O outro bloqueio continua no `apply`: o corrigido exige prova de elegibilidade, ausência de uso e rescaldo recuperável por candidata, além do dry-run no RELATO. O anexo traz totais, e a prova por candidata fica `[nao verificado]`. O censo e o seco podem seguir. (x_conferencia_v1.md:3, aval_corrigido.md:3,5,11,13, limpeza_3_disco_1212_1318.txt:1, bin/retencao_disco.py:32–37,67–71)

**2. Escopo do original.** A leitura conforme à lei mantém os recortes de 72 h e sete dias, as guardas de atividade e ORDEM VIVA e a regra existente de `codex_ws`. A retirada da remoção de volumes tem fundamento escrito. Nos itens 2 e 3, vale explicitar o resultado devido quando a prova fecha: remover o archive elegível pela regra vigente e comprimir ou remover o item de sessão ou temporário depois da conferência dos leitores. “Reavaliar” e “considerar”, isoladamente, deixam essas ações implícitas. A sonda informa 74% às 13:15. A passagem acima de 74% segue `[nao verificado]`. (limpeza_3_disco_1212_1318.txt:1, aval_corrigido.md:3,5,7,9,11, bin/retencao_disco.py:35–37,207–237,302–325)

**3. Há um bloqueio de redação no item 1.** A ordem geral de copiar para `/tmp` e resguardar todo o material conflita com o rito da `.recusa` por inventário, que proíbe copiar ou commitar material da worktree e reserva o descarte ao comando da própria `.recusa` sob `flock`. `LEASE_PERDIDA` manda preservar a worktree e veda copiar ou usar o conteúdo. A lei escrita resolve: excluir esses casos do rescaldo automático da fatia e deixar a recusa de inventário no rito próprio. A guarda nominal de `wt-vigia-tmux-132928`, o pouso separado e a retomada das interrompidas seguem pelos cortes vigentes. O `PROIBIDO` vale para todos os produtores. (aval_corrigido.md:5,11, .claude/skills/paradas-e-avais/SKILL.md:47–51, .claude/skills/codex-e-agentes/SKILL.md:41–55, bin/codex_pergunta.sh:1127–1138, app/docs/CORTES.md:389,648, app/docs/LEIS.md:131,140,147, bin/retencao_disco.py:35–42)

**4. Dá para construir o censo e o seco com o aval e a lei escrita. Para liberar o `apply`, falta fechar o seguinte.** (aval_corrigido.md:3,5–13, CLAUDE.md:184–217)

- **Decisão técnica, Code.** Vincular cada cópia, branch e sessão à obra quando houver prova. Usar os juízes existentes para fechamento, pouso e ORDEM VIVA. Para a via das 72 h, provar a janela inteira sem agente, job local ou de pista e commit. A idade de `main..HEAD` e a falta de declaração da raia cobrem só parte disso. Conferir sob as travas cabíveis se a ponta da branch e o material local, inclusive novos e ignorados, são recuperáveis. Candidata inconclusiva fica. (aval_corrigido.md:5, bin/hook_stop_fila1.py:157–176,242–285, bin/rc_sem_colher.py:431–484,679–688, bin/raias_estado.py:89–135, bin/suite.sh:496–513,659–679, bin/codex_pergunta.sh:314–329)
- **Decisão técnica, Code.** Conferir leitores e provar fim de uso antes de agir sobre sessões e temporários. Renomear `.jsonl` para `.gz` já tira o arquivo de dois leitores conhecidos, e há um selo que lê scripts de scratchpad. A implementação de `vercota` e `veraval` fica `[nao verificado]`. Fechar também o inventário Docker por item e fazer o `apply`, inclusive o automático, exigir a prova registrada no RELATO. Hoje o seco do cache devolve zero itens e bytes, os volumes entram só em contagem e `relato.sh` já chama `--aplicar --carimbo --quieto`. (aval_corrigido.md:9–13, bin/gerar_codex_estado.py:77–104, bin/codex_limite_estado.py:99–104,131–144,185–203, bin/selo_espera_por_processo.sh:50–65, bin/retencao_disco.py:494–503,569–587, bin/relato.sh:41–50)
- **Lei escrita e Ronald.** A lei já decide os vetos e o rito de recusa. Cabe ao Code decidir o encaixe técnico, respeitando a fila e as dependências. Ronald só precisa decidir se houver mudança de lei, como abrir exceção para volumes soltos, ou ato que exija `!`. Se incidir o AVAL-CONFERIDO, a abertura do construtor exige reconferência verde com recibo do wrapper ou dispensa literal. A incidência e o recibo desta obra ficam `[nao verificado]`. (CLAUDE.md:180–217, app/docs/LEIS.md:138, .claude/skills/paradas-e-avais/SKILL.md:40–46, bin/retencao_disco.py:35–37, bin/disjuntor.py:3273–3287)

As referências aos anexos usam a numeração do texto colado. A identidade Git da cópia com o hash informado e o efeito real em disco ficam `[nao verificado]`.

## 12/12 13:22 · sessao 4634f6e22fd8 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: registrar dry-run por item e preservar volumes Docker | onde: bin/retencao_disco.py:35

O item 1 das 13:18 resolve a autorização de descarte permanente de `wt-*` que faltava às 09:35. Restam dois bloqueios para o `apply` do texto integral: a lei vigente veda apagar volumes Docker, e o anexo não demonstra elegibilidade, ausência de uso e rescaldo recuperável por candidata. O censo pode seguir. (`limpeza_3_disco_1212_1318.txt:1`, `r.md:1`, `CLAUDE.md:184–202`, `bin/retencao_disco.py:32–42,207–237,554–587`)

## 1. O que já roda e o que o ESTADO conta

- **A retenção** remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis com mais de 14 dias e, se houver tempo na passada, poda build cache Docker com `until=168h`. A lista de worktrees registradas protege archives. `wt-*`, worktrees e branches estão fora das ações de remoção atuais. O `relato.sh` já chama a retenção com `--aplicar --carimbo --quieto`. (`bin/retencao_disco.py:67–71,196–237,391–413,535–547,569–587,628–642`, `bin/relato.sh:41–50`)
- **Só medidos:** saídas `tasks/*.output` do Code com mais de 24 h, sessões Codex `.jsonl` com mais de sete dias, bytes de `.esteira` e quantidade de volumes `dangling`. O modo seco do cache Docker registra `seco-prune` com zero itens e zero bytes. A lista com tamanho por item pedida no aval ainda falta para Docker. (`bin/retencao_disco.py:330–355,494–503,539–541,569–587`)
- **O ESTADO de disco** lê a fotografia gravada pelo RELATO. Ela agrupa ocupação de diretórios pelo prefixo `wt-`, compara os dispositivos de `/` e do Postgres e publica os totais da última passada, sem caminhos. O Docker entra com tamanho agregado por categoria. Os órfãos entram só em quantidade. **O ESTADO de raias** conta `SEM AGENTE` quando há commit à frente de `main` e falta declaração. Sujas com zero commits à frente e sem declaração aparecem à parte. A idade publicada é `>6 h` desde o último commit em `main..HEAD`. Esses leitores não produzem o censo de 737 pastas, 722 worktrees, 552 branches ou o recorte de 72 h. (`bin/disco_estado.py:107–144,236–264,284–335`, `bin/gerar_estado.py:216–230,321–322`, `bin/raias_estado.py:39,73–135,157–160`)
- **A sonda das 13:15 declara** 737 `wt-*`, 722 worktrees, 552 branches, `codex_ws` 32 G, `~/.codex` 20 G, `/tmp/claude-1001` 16 G, logs 8,6 G, 44 volumes soltos com 2,3 G, 3,1 G de cache recuperável e disco a 74% no mesmo dispositivo do Postgres. São valores do anexo. O total elegível, o ganho líquido, a confirmação do dispositivo e uma leitura estritamente acima de 74% ficam `[nao verificado]`. O vigia arredonda o `df` para cima e usa 75% para AVISO e 85% para `PAREI: ! DISCO`. (`limpeza_3_disco_1212_1318.txt:1`, `bin/disco_estado.py:44–45,63–68,82–102,258–264`)

## 2. Lei vigente e efeito do aval

| Ponto | O que vale |
|---|---|
| **Worktree comum e branch** | O item 1 dá o corte para as candidatas que ele descreve. Os rescaldos anteriores registram censos e um lote de 64 descartes com refs e tars. A rotina manda copiar para `/tmp` antes de remover, e o corte nominal mantém `wt-vigia-tmux-132928` intocada. O novo aval convive com essas guardas. Ref de `HEAD` e patch precisam ser conferidos contra a ponta da branch e todo o material local, incluindo arquivos novos ou ignorados que o patch não represente. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `app/docs/BACKLOG.md:3317–3319`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329`, `bin/suite.sh:607–633`) |
| **Recusa e lease** | Na recusa de inventário, o Code segue a `.recusa`: `flock -n <wt> git -C <vivo> worktree remove --force <wt>`, sem copiar nem commitar material da worktree. É a trava do diretório que o titular passa ao executor. Em `rc 3 LEASE_PERDIDA`, preserva a worktree e deixa o conteúdo sem uso. O corte do item 1 não substitui nenhum desses ritos. (`.claude/skills/codex-e-agentes/SKILL.md:41–55`, `bin/codex_admissao.py:265–268,289–296`, `bin/codex_pergunta.sh:1122–1138`) |
| **`codex_ws`** | O item 2 confirma a regra existente. Cair uma worktree retira um veto, se já não houver outra com o mesmo `HEAD` ou dentro do archive. Ainda valem as 48 h de uso do hash, das obras associadas e do `mtime`, a cobertura da trilha, o hash conhecido e as guardas de PID e processo. Para o archive normal, o `apply` confere os blobs, renomeia para `.rm.<sha>`, relê a trilha e checa `/proc`. O resto `.rm.<sha>` tem ramo próprio e exige que o conteúdo restante pertença ao mesmo commit. O seco atual só lista candidatos. Para as cópias atingidas por este aval, o veto de ORDEM VIVA precisa ser conferido à parte da janela de uso. (`bin/retencao_disco.py:140–237,240–325,554–563`) |
| **Guarda global e Docker** | O `PROIBIDO` protege reversão, DIFF, HOMOLOGA, prova, dump, sombra, media, symlinks, caminhos fora da raiz do produtor, banco e `app/media`. A exceção do archive se limita ao material reproduzível pelo Git. A regra diz **“Volume docker nunca”**. O item 4 pede uma exceção, mas o texto substitui o aval das 09:35 e identifica como corte o descarte do item 1. Pela lei de escopo, volumes ficam em inventário. O build cache já tem ação própria. O `apply` compartilha `logs/disco/disco.lock` com a gravação da fotografia, sob `flock -n -E 75`. (`CLAUDE.md:31,195–217`, `bin/retencao_disco.py:6–42,569–587,613–642`, `bin/disco_estado.py:461–474`) |
| **Sessões e temporários** | O item 3 pede ação condicionada à conferência dos leitores. `gerar_codex_estado.respostas()` e `codex_limite_estado.ler_semanal()`, `leituras_semanais()` e `tokens_por_papel()` selecionam `.jsonl`. Gzip simples e remoção tiram o arquivo desses leitores. Há também um selo que lê scripts dos scratchpads. O produtor atual declara faltar prova de fim de sessão ou agente do Code. `vercota` é citado no BACKLOG. A implementação de `vercota` e `veraval` fica `[nao verificado]`. O registro anterior `VIGIA-LISTA-ESPACO` usa outro recorte, `>24 h` sem dono vivo, e menciona hardlinks. Nesta fatia valem `/tmp/claude-1001`, `>7 dias` e a regra de archive do item 2. (`bin/retencao_disco.py:19–23,330–355`, `bin/gerar_codex_estado.py:77–104,132–159`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`, `app/docs/BACKLOG.md:2428,2517`) |

## 3. Juízes e lacunas

| Condição | Juiz disponível e limite |
|---|---|
| **Obra pousada ou fechada** | `hook_stop_fila1._item_fechado()` julga a linha de OBRAS. `rc_sem_colher.pousos()` lê `POUSO`/`RE-POUSO` e reversões no Git. `encerradas()` combina esse fato com `_fim_no_proximo()` e considera trabalho posterior. Todos precisam de vínculo com a obra. A declaração da raia, `_obra_do_caminho()` e `_tree_da_obra()` dão vínculos parciais. Falta atribuição confiável para toda cópia. (`bin/hook_stop_fila1.py:60–67,157–176`, `bin/rc_sem_colher.py:413–457`, `bin/raias_estado.py:89–130`, `bin/disjuntor.py:1500–1542,3203–3226`) |
| **Agente e 72 h** | `raias_estado._declaradas()` e `ler()` respondem pela declaração. `disjuntor.agentes_sem_entrega()` reconhece agentes de fundo sem notificação de fim no transcript de uma sessão. Falta um veredito por cópia sobre agente real e ausência contínua de agente, job e commit por mais de 72 h. A idade de `main..HEAD` cobre só o recorte do ESTADO. (`bin/raia_agente.sh:2–15,40–59,70–77`, `bin/raias_estado.py:89–135`, `bin/disjuntor.py:494–510`) |
| **Job de pista** | `rc_sem_colher.jobs_vivos()` identifica processo local ligado a `logs/<OBRA>`. `suite.sh::_rp_estima` lê fila e execução no host, e `_rp_executa` publica host, job e SHA. O SHA pode ser a foto da cópia suja ou um `HEAD` compartilhado. Falta prova de ausência de job nas pistas por cópia. (`bin/rc_sem_colher.py:109–114,465–484`, `bin/suite.sh:496–513,607–637,659–679`) |
| **Codex vivo** | Para construtor, vale o `flock` do kernel no diretório. `_lease_viva()` consulta a vaga por obra, mas também devolve `False` quando a meta-trava está ocupada. Para archive, `ler_chamadas()`, `pid_vivo()`, `argv_e_cwd_vivos()` e `alguem_dentro()` cobrem a trilha e os processos locais legíveis. Falta prova equivalente para toda sessão antiga. (`bin/codex_admissao.py:265–268,289–296`, `bin/rc_sem_colher.py:735–763`, `bin/retencao_disco.py:103–135,152–181,293–318`, `bin/codex_limite_estado.py:92–96`) |
| **ORDEM VIVA** | `_linha_da_ordem_viva()` e `_item_da_ordem_viva()` julgam o topo pelo marcador. `rc_sem_colher.raias()` lê os IDs das raias e `defeito_raias()` confere o bloco. Aplicar o veto a uma cópia ou sessão ainda exige provar o vínculo com o ID. (`.claude/skills/fila-e-dossie/SKILL.md:25–29`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/rc_sem_colher.py:679–688,828–872`) |

## 4. Perguntas que só Ronald pode responder

**Zero perguntas em aberto pelo critério pedido.** O corte do item 1 responde pelo descarte permanente das candidatas. Para volumes, a regra escrita já dá a resposta aplicável: preservar. Só haveria decisão exclusiva do Ronald para **mudar** essa regra e autorizar a subclasse de volumes soltos. Falta de prova por item vai para o censo. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:32–37`, `CLAUDE.md:184–217`)

A L-117 rege o corte literal. L-105/L-107 e `RAIA-VERDE-POUSA` regem o pouso. L-119 protege a retomada das interrompidas. L-126 e a skill do Codex regem a construção em cópia e a lease. A rotina pré-aprovada rege a cópia antes da remoção. `VIGIA-CONGELA` protege uma worktree nominal, e o BACKLOG registra a retenção e os lotes de rescaldo. Nenhuma dessas regras abre exceção de volume. A prioridade é respondida pelo topo do BACKLOG, e o encaixe por dependência é decisão técnica. (`app/docs/LEIS.md:131,133,138,140,147`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`, `app/docs/CORTES.md:389,648`, `app/docs/BACKLOG.md:8–9,1996,2300,3317–3319`)

## 5. ENTRADA-DE-OBRA

- **Já faz?** Em parte. A origem já mede disco, remove archives elegíveis e poda cache de build. O delta é julgar e resguardar worktrees e branches, conferir leitores para a ação sobre sessões e temporários e registrar a prova por item antes do primeiro `apply` da fatia. (`bin/retencao_disco.py:520–587`, `bin/relato.sh:41–50`)
- **Quanto afeta?** A unidade desta fatia de infraestrutura é itens elegíveis, bytes líquidos recuperados e `df` antes/depois. Os totais da sonda são ocupação declarada. Elegibilidade e efeito líquido ficam `[nao verificado]`. (`CLAUDE.md:224–229`, `bin/retencao_disco.py:506–517,554–587`)
- **Cabe na origem?** Sim, como complemento do VIGIA-DISCO em `bin/retencao_disco.py`, com o ESTADO lendo a fotografia e o RELATO publicando o primeiro efeito real. A fila escrita prioriza PAR+INTERVALO e FOLHA-ONLINE até o pouso e destina a primeira vaga liberada à CADEIA-DO-CONTRATO-20. O censo pode começar já. O pouso do instrumento é próprio. (`CLAUDE.md:11–15`, `app/docs/BACKLOG.md:1996,2300`, `app/docs/LEIS.md:131`, `bin/gerar_estado.py:321–322`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

## Aval corrigido

> **LIMPEZA-3-DISCO-1212-1318.** Substitui integralmente o aval das 09:35. Complemento do VIGIA-DISCO em `bin/retencao_disco.py`, por produtor. A sonda das 13:15 informa 74%. A passagem acima de 74% fica `[nao verificado]`. Começar o censo e o seco já, respeitar a prioridade da ORDEM VIVA e pousar o instrumento em separado. (`limpeza_3_disco_1212_1318.txt:1`, `app/docs/BACKLOG.md:8–9,1996,2300`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45,63–68`)
>
> **1.** Corte para retirar `wt-*`, worktrees e suas branches vinculadas quando a obra estiver comprovadamente pousada ou fechada, ou quando estiverem comprovadas mais de 72 h sem agente, job e commit. Antes da remoção, copiar para `/tmp`, guardar o `HEAD` em `refs/rescaldo/<data>/<wt>` e o patch em `logs/rescaldo/`, e provar que a ponta da branch e todo o material local são recuperáveis. Respeitar o `flock` da worktree, a `.recusa`, `LEASE_PERDIDA` e a guarda nominal de `wt-vigia-tmux-132928`. Preservar cópia com uso vivo, vínculo com ORDEM VIVA ou prova inconclusiva. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329,1122–1138`)
>
> **2.** Reavaliar pela regra de 48 h os archives de `codex_ws` que perderem a proteção de uma worktree removida. Aplicar todas as guardas do produtor e conferir o veto de ORDEM VIVA. (`bin/retencao_disco.py:152–237,263–325`, `bin/hook_stop_fila1.py:242–285`)
>
> **3.** Em `~/.codex/sessions` e `/tmp/claude-1001`, considerar compressão ou remoção só acima de sete dias, depois de conferir `gerar_codex_estado`, `codex_limite_estado`, `vercota`, `veraval` e os leitores do item. Preservar o que estiver em uso, protegido, vinculado à ORDEM VIVA ou sem prova suficiente de que a ação preserva as leituras. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:19–37,330–355`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`)
>
> **4.** Listar build cache e volumes soltos com tamanho por item. Aplicar a poda do build cache no recorte vigente de 168 h. Volumes ficam só em inventário, inclusive os de produção, `sombra_db` e `juliani_db_test`. Respeitar o `PROIBIDO` da retenção. (`bin/retencao_disco.py:32–42,67–71,494–503,569–587`, `bin/sombra_db.sh:45–46`, `bin/db_teste.sh:21–24`)
>
> **Pronto.** Registrar a lista e o tamanho por item do dry-run no RELATO antes do primeiro `apply` da fatia, inclusive pelo chamador automático. Aplicar sob as travas cabíveis e publicar o primeiro efeito real com hora e `df` antes/depois. A fila segue. PAREI só em lei ou `!`. (`bin/relato.sh:41–50`, `bin/retencao_disco.py:520–587,613–642`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `CLAUDE.md:184–194,222–223`)

## 12/12 13:21 · sessao e2ca375202f4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda RED-CERTO no ORM e a suíte, depois opus verifica | onde: app/ponto/tests/test_folha_online_defasagem.py:191

A c86 restaura `publicacao=frota is not None or em_unidade`. A lavra comum grava `False` e continua emitindo o evento no mesmo `atomic` da célula. A consulta de publicações da mesma foto exige `True`. Uma lavra comum esgotada continua no filtro de mortos pelo estado da baixa e pelo teto de tentativas. Registros já gravados com `True` continuam sendo lidos como publicações. A presença desses registros em produção é **[nao verificado]**. [app/ponto/portas/celula.py:1321](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/portas/celula.py:1321) · [app/chamados/reconciliador.py:88](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:88) · [app/chamados/reconciliador.py:1596](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1596)

### Testes do item 1 [nao verificado]

| Teste | O que afirmava na c84 | O que afirma na c86 | [nao verificado]
|---|---|---|
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | O evento da lavra após o recompute trazia `True`. | Traz `False`, identifica a foto gravada e a passagem do consumidor fecha o chamado. [app/chamados/tests/test_c20_juiz3_outbox.py:286](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_c20_juiz3_outbox.py:286) |
| `test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha` | O evento da limpeza do julgamento futuro trazia `True`. | Traz `False`, com a mesma verificação da limpeza, da trilha e da identidade da foto. [app/ponto/tests/test_cadastro_futuro_c5.py:150](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:150) |
| `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` | As duas emissões sobre células relidas pediam `True`. | Ambas pedem `False`. O mensal continua sendo escrito para as duas competências. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277) |
| `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` | A emissão isolada pedia `True`. | Pede `False` sobre a célula relida e agenda o mensal pelo ID, sem ler a FK. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298) |
| `test_RED_publicacao_esgotada_mantem_a_mesma_foto_pendente_com_diagnostico` | A origem comum esgotada mantinha o chamado aberto e debitava o próximo evento com `origem=<pk> esgotada`. | Migrou para `test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto`. O novo evento da mesma foto baixa sem débito, o chamado resolve, o erro original permanece, `filtro_evento_morto()` encontra a origem e `reconciliar_chamados --alarme` sai com código 2. [app/ponto/tests/test_folha_online_defasagem.py:191](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:191) |

A retenção de frota segue coberta pelo caso em que A fica pendente com diagnóstico causal enquanto B entrega sem débito. O caso em memória de publicação esgotada também passou. [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571) · [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199) [nao verificado]

### Caminhos dos casos do anexo

O `x_falhas_c84.txt` lista **16 métodos distintos além da catraca**, com duas ordens no mesmo teste de folga. A correspondência exata com o recorte de 14 é **[nao verificado]**, então o mapa cobre os 16. O caminho comum é `_publicacoes_da_foto` excluir a lavra comum com `False`. Fora da unidade, `_origens_admitidas` aceita o conjunto vazio. Os resultados no ORM e as asserções exatas que falharam em F1/F2 são **[nao verificado]**. [app/chamados/reconciliador.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:72) [nao verificado]

| Caso do anexo | Caminho esperado |
|---|---|
| C6 da folga sem adesão | O julgamento mantém o estoque. A chamada explícita de `reconciliar_chamados_colab` passa pelo E2, que carimba a pergunta `celula_absolveu` e preserva o chamado-pai do caso. [app/ponto/tests/test_x1_folga_sem_adesao.py:378](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_x1_folga_sem_adesao.py:378) |
| F1 em `CoreJanelaDesligadaTest`, `CoreJanelaLigadaTest`, `UiJanelaDesligadaTest` e `UiJanelaLigadaTest` | Os quatro POSTs no dia de trabalho chegam à porta da batida. O `post_save` já lê o julgamento fresco no reconciliador e a publicação comum deixa de barrar E2 e o fecho por CSF quando esses ramos são alcançados. A bateria confere as respostas, o admin e a apuração com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715) · [app/ponto/signals.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/signals.py:233) · [app/chamados/reconciliador.py:2243](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2243) |
| F2 nas mesmas quatro classes | O mesmo fluxo síncrono recebe a foto do dia de folga. A admissão deixa E2 e CSF aplicarem suas guardas; a bateria compara as saídas de folga com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725) · [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` | O orquestrador chama E2 antes da via de órfãs. E2 materializa a pergunta com assinatura `celula_absolveu`. [app/chamados/tests/test_o261_lavra_le_a_lampada.py:172](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_lavra_le_a_lampada.py:172) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_IRMA_com_o_turno_VENCIDO_retrata_como_sempre` | O retratador de chamados lê o turno vencido, admite a foto comum e conta uma retratação. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87) · [app/chamados/reconciliador.py:1292](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1292) |
| `celula_TRABALHOU_do_admin_retrata_o_chamado` | O retratador admite a lavra administrativa `trabalhou` e resolve o chamado com base na célula, com a premissa do núcleo ainda viva na fixture. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72) |
| `com_o_turno_VENCIDO_o_carimbo_segue_como_sempre` | A chamada direta do E2 aceita a foto do fato encerrado e grava um `celula_absolveu`. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70) · [app/chamados/reconciliador.py:845](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:845) |
| Folga com pergunta do novo, nas ordens `(1, 2)` e `(2, 1)` | Cartório grava e chama E2 antes dos fechos adiados. O carimbo e o fechamento da disputa habilitam o gate do C8. O novo sobrevive e o dedup fecha o velho nas duas ordens. [app/ponto/tests/test_fechar3_troca_escala_gate.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_fechar3_troca_escala_gate.py:233) · [app/ponto/services/cartorio.py:1054](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:1054) · [app/ponto/services/cartorio.py:2068](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:2068) |
| `o_chamado_diz_por_que_caiu` | A retratação admitida grava a nota `CELULA SOBERANA` com `trabalhou` e a data. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83) · [app/chamados/reconciliador.py:1301](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1301) |
| Resposta T2 já validada | A batida aprovada em T3 dá passagem ao E2 síncrono, que carimba antes da validação. A passagem da ausência conserva a resposta, a via e o autor. [app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272) |

A catraca é da c85. Conferida em memória, acusa `?eventos_pendentes` na c84 e retorna zero na c86, onde `eventos_pendentes(travar=True)` ancora a trava em `EventoCelula`. [app/chamados/tests/test_e1_v7_catracas.py:387](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e1_v7_catracas.py:387) · [app/chamados/reconciliador.py:1586](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1586)

### RED e mutantes

**72 testes passaram sem banco.** Três asserções restauradas falharam na base e com M1 porque receberam `True` em vez de `False`. Em memória, M1 também reteve o novo evento, M2 retirou a origem do contador e M3 manteve a contagem impressa com saída 0. Os três blocos passaram em `git apply --check` na raiz. A execução Django/ORM dos REDs e da suíte é **[nao verificado]**. [app/ponto/tests/test_cadastro_futuro_c5.py:162](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:162) · [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295) · [app/ponto/tests/test_folha_online_defasagem.py:209](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:209) [nao verificado]

**M1** restaura o veto da lavra comum. O RED deve falhar na baixa do novo evento, com `origem=<pk> esgotada`. [app/ponto/tests/test_folha_online_defasagem.py:210](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:210)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1338,7 +1338,7 @@
             em_unidade = frota is None and unidade_da_lavra(cel.colaborador_id, using) is not None
             # Um save parcial pode deixar na instância campos de uma foto anterior.
             gravada = type(cel).objects.using(using).get(pk=cel.pk)
-            origem = emitir_evento_celula(gravada, publicacao=frota is not None or em_unidade)
+            origem = emitir_evento_celula(gravada, publicacao=True)
         if entrega_mensal:
             if frota is not None:
                 frota.dias.add(cel.data)
```

**M2** restringe os mortos a publicações `True`. O RED deve encontrar `[]` quando espera o PK da origem comum. [app/ponto/tests/test_folha_online_defasagem.py:218](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:218)

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1596,7 +1596,8 @@
 def filtro_evento_morto():
     """Evento sem baixa que esgotou as tentativas do outbox."""
     from django.db.models import Q
-    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO)
+    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO,
+             pedido_recalculo__politica_lavra__publicacao=True)
 
 
 def eventos_mortos():
```

**M3** retira os mortos da soma do alarme. O RED deve falhar porque o comando deixa de lançar `SystemExit(2)` quando a origem esgotada é o único resíduo. [app/ponto/tests/test_folha_online_defasagem.py:222](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:222)

```diff
--- a/app/chamados/management/commands/reconciliar_chamados.py
+++ b/app/chamados/management/commands/reconciliar_chamados.py
@@ -139,7 +139,7 @@
                           f'{orfas}')
         self.stdout.write(f'juiz da premissa falhou: {erros} chamado(s) (esperado 0)')
 
-        soma = len(mortos) + perg + rej + abs_sem_ev + ev_mortos + erros + len(provas_pendentes)
+        soma = len(mortos) + perg + rej + abs_sem_ev + erros + len(provas_pendentes)
         if soma and opts['alarme']:
             self.stderr.write(
                 f'ALARME reconciliar_chamados: {soma} residuo(s) que nenhum evento alcancou (premissa morta '
```

Labels para o Code, a partir de `app/`. O primeiro é o RED dos três mutantes; os demais cobrem as expectativas da lavra comum e a retenção da frota.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest.test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto \
  chamados.tests.test_c20_juiz3_outbox.ConsumidorJulgaAPremissa.test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo \
  ponto.tests.test_cadastro_futuro_c5.C5Test.test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk \
  ponto.tests.test_folha_online_defasagem_c27_fila.TestConsumidorC27.test_RED_origem_esgotada_da_mesma_foto_impede_baixa_sem_efeito \
  ponto.tests.test_folha_online_defasagem_c27_fila.RetryPorLavraORMTest.test_RED_origem_esgotada_de_a_deixa_b_entregar_sem_debito
```

## 12/12 13:21 · sessao 958de0be0ae8 · - · - · origem=Ronald (tmux)

- A retenção remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis e poda build cache acima de sete dias no `apply`, se houver tempo. Worktrees, branches e volumes ficam fora dos produtores de remoção. O `dry-run` atual lista candidatos de arquivo com bytes ocupados, mas só registra `seco-prune` para Docker. A contagem de volumes usa `dangling=true` e registra zero no campo de bytes. (`bin/retencao_disco.py:494–503`, `bin/retencao_disco.py:535–587`)
- O ESTADO lê a fotografia do disco. Ela agrupa `wt-*` pelo nome da pasta e agrega os tamanhos por categoria. O censo de raias calcula `SEM AGENTE` pela ausência de declaração entre raias com commits à frente de `main` e conta separadamente idade superior a 6 h do commit mais recente desse intervalo. Os totais de 737 cópias, 722 worktrees e 552 branches são dados declarados no anexo, com confirmação independente `[nao verificado]`. A leitura declarada é 74%, enquanto a justificativa diz que passou de 74%. O arredondamento é para cima e o vigia mantém 75% para AVISO e 85% para `PAREI`. (`bin/disco_estado.py:44–45`, `bin/disco_estado.py:63–68`, `bin/disco_estado.py:92–124`, `bin/disco_estado.py:160–187`, `bin/raias_estado.py:39`, `bin/raias_estado.py:73–135`, `bin/gerar_estado.py:216–230`, `bin/gerar_estado.py:321–322`)
- Em `~/.codex/sessions`, `gerar_codex_estado.respostas()` lê somente `.jsonl`. `montar()` conserva histórico entre as 20 respostas exibidas e rotula as de mais de 24 h. `codex_limite_estado.ler_semanal()` lê os 40 JSONL mais recentes sem piso de idade e os leitores de orçamento e tokens também filtram `.jsonl`. Comprimir ou apagar a fonte pode sumir com dados desses leitores. O vínculo de sessão Codex com obra só existe para chamadas do wrapper com `fim` e `thread_id`. `vercota` aparece em `app/docs/BACKLOG.md:2517`. Implementação e dependências de `vercota` e `veraval` `[nao verificado]`. (`bin/gerar_codex_estado.py:43–45`, `bin/gerar_codex_estado.py:77–104`, `bin/gerar_codex_estado.py:132–159`, `bin/codex_limite_estado.py:92–124`, `bin/codex_limite_estado.py:131–213`)
- Em `/tmp/claude-<uid>`, a retenção mede apenas saídas de tarefa com `mtime` superior a 24 h. O código registra que falta evento de término da sessão ou agente, e o selo de espera também lê arquivos `.sh` dos scratchpads. O BACKLOG tem autorização anterior para >24 h sem dono vivo, mas o recorte desta obra é >7 dias e depende de prova de encerramento e dos leitores. (`bin/retencao_disco.py:19–23`, `bin/retencao_disco.py:330–355`, `bin/retencao_disco.py:539–541`, `bin/selo_espera_por_processo.sh:50–65`, `.claude/settings.json:2–73`, `app/docs/BACKLOG.md:2428`)
- A regra anterior prescreve literalmente `Volume docker nunca`. O rito trata aval de chat sobre escopo como hipótese, salvo `corte Ronald` ou `!`. A indicação de corte no pedido cobre o item 1, e a substituição nominal cobre 09:35. Portanto volumes seguem só medidos. Uma pergunta de lei não cabe aqui porque o escrito já responde. Sombra e teste ainda têm volumes persistentes identificados no código, inclusive se os containers estiverem ausentes. (`CLAUDE.md:184–202`, `bin/retencao_disco.py:32–37`, `bin/retencao_disco.py:494–503`, `app/docs/PROMPTS.md:3051`, `bin/sombra_db.sh:40–46`, `bin/sombra_db.sh:86–94`, `bin/db_teste.sh:21–24`)
- A saída da worktree só permite recandidatar o archive. O plano avalia os sinais da trilha de 48 h, e a igualdade ao Git se prova na ação. A atividade de obra calculada pela trilha e o veto de ORDEM VIVA do novo aval são verificações distintas. O `apply` automático usa `--quieto`, descarta a saída e já guarda `df` antes/depois para `/` na trilha. A lista detalhada e a publicação do primeiro efeito desta alteração ainda exigem o rito pedido. (`bin/retencao_disco.py:152–237`, `bin/retencao_disco.py:301–325`, `bin/retencao_disco.py:506–527`, `bin/retencao_disco.py:584–587`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

## 12/12 13:20 · sessao a065a49f4b42 · - · - · origem=Ronald (tmux)

Os juízes atuais respondem por partes. A elegibilidade de cada `wt-*` para descarte automático continua `[nao verificado]`.

- **Obra pousada ou fechada.** `hook_stop_fila1._item_fechado()` julga a linha canônica do bloco OBRAS. `rc_sem_colher.pousos()` lê eventos de pouso e reversão no HEAD. `encerradas()` combina esses eventos com `_fim_no_proximo()` para datar o encerramento. Trabalho posterior a um pouso parcial continua contando. (`bin/hook_stop_fila1.py:60–66,157–176`, `bin/rc_sem_colher.py:101–108,413–457,701–726`)
- **Agente e idade.** `raias_estado._declaradas()` e `ler()` checam declaração por nome de raia, que `raia_agente.sh` abre e baixa. O medidor omite worktrees limpas sem declaração nem commits à frente e mede a idade de `main..HEAD`. Ele não prova ausência de processo ou 72 h sem commit para o universo inteiro. (`bin/raia_agente.sh:2–15,40–59,70–77`, `bin/raias_estado.py:39–48,51–135`)
- **Job de pista.** `rc_sem_colher.jobs_vivos()` vê processos locais que citam a pasta da obra na árvore viva. `suite.sh::_rp_estima` lê a fila remota por host e `_rp_executa` publica host, job e SHA. O SHA pode ser a foto de uma cópia suja ou o mesmo HEAD usado por várias cópias. O conjunto não prova ausência de job por worktree. (`bin/rc_sem_colher.py:65–68,109–114,465–484`, `bin/suite.sh:496–513,551–553,607–637,659–679`)
- **Codex vivo.** O `flock` do inode da worktree é a autoridade do construtor. `_lease_viva()` testa a vaga por obra e também devolve `False` quando a meta-trava está ocupada. `codex_vagas_estado.ler()` publica trilha, sem responder por ocupação. Para o archive de leitura, `ler_chamadas()` cruza `ini`/`fim` e PID, e `argv_e_cwd_vivos()`/`alguem_dentro()` consultam processos legíveis. (`bin/codex_admissao.py:179–208,265–268,289–296`, `bin/rc_sem_colher.py:735–763`, `bin/codex_vagas_estado.py:22–59`, `bin/retencao_disco.py:111–135,152–181,293–318`)
- **ORDEM VIVA e vínculo.** `_linha_da_ordem_viva()` e `_item_da_ordem_viva()` respondem pelo topo. Há vínculos positivos parciais entre obra e cópia na declaração de raia, no JSON de vaga, em `_obra_do_caminho()` para nomes inequívocos da fila 1 viva, e em `_tree_da_obra()` para uma árvore Git com identidade `OBRA:` inequívoca. Nenhuma dessas fontes resolve a atribuição de todas as cópias, em especial as de obra fechada sem declaração. (`app/docs/BACKLOG.md:8–9`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `bin/hook_stop_fila1.py:242–285`, `bin/raias_estado.py:89–130`, `bin/codex_pergunta.sh:423,744–750`, `bin/disjuntor.py:1500–1542,3158–3169,3203–3226`)

A fila registrada prioriza PAR+INTERVALO junto de FOLHA-ONLINE até o pouso e reserva a primeira vaga liberada à CADEIA-DO-CONTRATO-20. A VIGIA-LISTA-ESPACO tem recorte anterior de `/tmp/claude-*` acima de 24 h sem dono vivo, `codex_ws` por hardlink e `du` completo. O aval das 13:18 limita sua própria intervenção a `/tmp/claude-1001` acima de sete dias e à regra atual do archive, com substituição expressa do aval das 09:35. (`app/docs/BACKLOG.md:1996,2300,2428`, `bin/retencao_disco.py:6–23,330–355`, anexo `limpeza_3_disco_1212_1318.txt:1`)

## 12/12 13:20 · sessao ffc086e7d9f1 · - · - · origem=Ronald (tmux)

- O item 1 resolve o bloqueio antigo de autorização para descarte permanente, dentro das condições do próprio item. Permanecem a rotina de cópia prévia para `/tmp`, a guarda nominal de `wt-vigia-tmux-132928`, o descarte por `.recusa` com `flock` e a ordem de conservar a worktree em `LEASE_PERDIDA`. O rescaldo deve permitir recuperar todo material local antes da remoção. Ref de `HEAD` e patch, sem conferência, não demonstram cobertura de arquivos novos e ignorados. (`CLAUDE.md:29–34,184–202`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `app/docs/BACKLOG.md:3317–3319`, `bin/codex_pergunta.sh:317,1122–1138`)
- O item 2 usa a regra que já existe. Remover uma worktree só elimina um veto. A janela de 48 h, cobertura da trilha, hash conhecido, obras chamadas, PID, demais worktrees, estado da cópia e reconferência continuam valendo. O produtor não consulta ORDEM VIVA. (`bin/retencao_disco.py:152–237,293–325`)
- O item 3 acrescenta ação a dois produtores que hoje apenas medem. `gerar_codex_estado.py` e `codex_limite_estado.py` filtram `.jsonl`, portanto gzip simples faz o histórico sumir feed. `vercota` aparece no BACKLOG, mas sua implementação e a de `veraval` ficam `[nao verificado]`. O BACKLOG já tem a ação aberta `VIGIA-LISTA-ESPACO` para `/tmp/claude-*` acima de 24 h sem dono vivo. O recorte de sete dias vale nesta fatia. Há precedente escrito de perda de logs ao atravessar symlink na pasta do Code. (`bin/retencao_disco.py:19–23,330–354,539–541`, `bin/gerar_codex_estado.py:80`, `bin/codex_limite_estado.py:101–104,140–145,196–203`, `app/docs/BACKLOG.md:2010,2335,2428`)
- O item 4 coincide com o produtor de build cache no recorte de 168 h. Volumes órfãos são apenas contados e a regra vigente diz “Volume docker nunca”. Como o corte identificado é o item 1, a correção é manter os volumes e listar os candidatos, preservando produção, `sombra_db` e `juliani_db_test`. A lei escrita responde ao que fazer agora, então são zero perguntas obrigatórias no aval corrigido. Só Ronald pode abrir uma exceção nova para efetivamente remover essa subclasse. A L-117 determina quem pode fazer o corte, a L-126 rege o construtor, a L-119 rege retomada de obra, L-105/L-107 e o corte RAIA-VERDE-POUSA regem pouso, e os rescaldos do BACKLOG autorizam lotes anteriores. Essas regras não abrem a exceção de volumes. (`bin/retencao_disco.py:32–37,494–503,569–587`, `CLAUDE.md:180–217`, `app/docs/LEIS.md:131,133,138,140,147`, `app/docs/CORTES.md:389`, `app/docs/BACKLOG.md:2300,3317–3319`, `.claude/skills/infra-operacional/SKILL.md:14–16`)
- `JA` comporta dossiê e dry-run. Prioridade vigente na cópia para comboio PAR + INTERVALO e FOLHA-ONLINE até o pouso, mantendo instrumento em pouso próprio. Aferição nova `>74%` e o pouso real não foram provados pelo anexo. O vigia usa `df` arredondado para cima, 75% para aviso e 85% para `! DISCO`. A passada atual já roda automaticamente com `--aplicar`, carimbo e quieto. Dry-run por item registrado antes do primeiro apply e primeiro efeito em produção no RELATO são necessários para a fatia. (`app/docs/BACKLOG.md:8–9,1996`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45,63–68,92–102`, `bin/relato.sh:41–50`, `bin/retencao_disco.py:554–587,628–642`, `.claude/skills/fila-e-dossie/SKILL.md:32–36`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)
- Entrada de obra. Complemento da retenção VIGIA-DISCO na origem `bin/retencao_disco.py`, com atuação nova nos produtores pertinentes. A unidade de impacto em infra é número de itens elegíveis, bytes recuperáveis e variação de `df`. O anexo dá ocupação, ainda sem censo de elegibilidade ou efeito real `[nao verificado]`. (`CLAUDE.md:11–15,224–229`, `.claude/skills/paradas-e-avais/SKILL.md:40–45`, `app/docs/BACKLOG.md:2300`, `bin/retencao_disco.py:520–587`)

## 12/12 13:19 · sessao ebd54e445eec · FANTASMAS-CRONICOS-1212-1312 · sonda · origem=Code

RESUMO: achado | proximo: apurar por chamado as guardas de fechamento nas duas obras registradas | onde: app/docs/BACKLOG.md:2345, app/docs/BACKLOG.md:1690

| pergunta | reconciliar_fantasmas | fechar_chamados_ausencia | onde |
|---|---|---|---|
| **O que o vigia encontrou?** | **91** `turno_aberto/saida_pendente`: 35 `aberto`, 56 `em_analise`. Os 91 têm dia estruturado e passaram pelo teste de premissa morta do vigia. Na sonda, 56 têm zero perguntas vivas, 26 têm uma e 9 têm duas. O vigia também contou 228 legítimos e zero `skip`. | **10** `ausencia_colab`: 8 `aberto`, 2 `em_analise`. Subcategorias do chamado: 6 `atestado`, 2 `atestado_inss`, 1 `falta`, 1 `troca_de_plantao`. As Ausências vinculadas estão **7 aprovadas** (4 declarações, 2 atestados, 1 troca) e **3 rejeitadas** (2 atestados, 1 falta). Nove chamados têm zero perguntas vivas e um tem uma. São avisos persistentes ao DP, vinculados por `ausencia_id`. | Sonda fornecida, JSON:1. `app/ponto/management/commands/reconciliar_fantasmas.py:154`, `:168`, `:230`. `app/ponto/services/ausencia.py:783`, `:851`. |
| **Desde quando? Quantos por mês civil?** | **Fato / criação, em 2026:** ago **1/1**, set **1/1**, out **7/6**, nov **47/48**, dez **35/35**. O mais antigo tem fato em **21/08** e criação em **22/08**. Há estoque antigo e entradas recentes, até **11/12**. Dos 91, 75 foram criados no dia do fato e 16 no dia seguinte. | **Fato / criação, em 2026:** out **2/1**, nov **7/8**, dez **1/1**. O mais antigo tem fato e criação em **30/10**. Há estoque de outubro e novembro e uma entrada nova em **03/12**. A data em que cada Ausência foi decidida é [nao verificado]. | Sonda fornecida, JSON:1. São contagens dos chamados ainda vivos na foto. O total de nascimentos de cada mês é [nao verificado]. |
| **O alarme ficou constante?** | A série fornecida vai de **3 a 91**, começa em **4** e termina em **91 → 89 → 91**. Há crescimento com recuos. O enunciado informa `exit 2` em três rodadas de **26/10** e em todas desde **27/10**. A cronologia no `placar.jsonl` é [nao verificado]. | A sequência fornecida é **1 → 3 → 6 → 7 → 9 → 10 → 9 → 10**. O enunciado informa `exit 2` desde **03/11**. A cronologia no `placar.jsonl` é [nao verificado]. | `x_serie_dos_vigias.txt:9` para fantasmas e `:1` para ausências. `x_aval.txt:1` registra a leitura de 91/10. Os comandos retornam 2 com candidatos em `app/ponto/management/commands/reconciliar_fantasmas.py:312` e `app/ponto/management/commands/fechar_chamados_ausencia.py:35`. |
| **Admin — lista, Central, badge e contador** | Os 91 têm módulo e estado elegíveis para a lista padrão da Central. Ela aplica os filtros de busca, urgência, colaborador, empresa e praça, e tira Arquivados e Histórico da lista padrão. **Validar** recebe resposta creditada ainda sem validação, **Cobrar** recebe pergunta creditada à espera do colaborador, **Decidir** recebe o acionável sem esses créditos. O badge principal soma **Validar + Decidir**. O contador de ativos e o secundário de registrados usam a fila `aberto/em_analise`, excluindo `silenciado_ate` no futuro. Contagem efetiva por leitor ou verbo [nao verificado]. | Os 10 passam pelos mesmos filtros de módulo e estado na Central. O aviso pode continuar na fila de chamados mesmo com o fato decidido. Em **Ausências**, o filtro **Pendente** lê `aguardando_documento/aguardando_decisao`, então as dez Ausências da sonda ficam fora desse filtro. Contagem efetiva no badge da Central [nao verificado]. | `app/chamados/views.py:722`, `:902`. `app/chamados/services/painel.py:96`, `:188`, `:212`, `:300`. `app/chamados/services/verbos.py:22`, `:46`. `app/chamados/catalogo/natureza.py:41`. `app/chamados/services/raiox.py:150`. `app/core/context_processors.py:79`, `:131`. `app/core/management/commands/lavrar_badge_navbar.py:63`. `app/ponto/views.py:2327`. |
| **Espelho e painel Turnos Abertos** | O espelho do gestor pode pôr o link do chamado num **marco faltante**, se o chamado vivo estiver ligado pela FK à célula da janela. O resumo de turnos abertos vem da folha ou do juiz do dia. Já **Turnos Abertos** lista quem tem turno aberto pelo juiz naquele instante e só então anexa o `turno_aberto` vivo mais recente por colaborador. Um fantasma pode virar esse link se houver outro turno aberto do mesmo colaborador. Quantos aparecem [nao verificado]. | O espelho do gestor usa a mesma regra de FK, janela, estado vivo e marco faltante, sem filtro de módulo nesse link. O painel **Turnos Abertos** pede `modulo_origem='turno_aberto'`, que exclui `ausencia_colab`. Quantos têm link no espelho [nao verificado]. | `app/ponto/views.py:157`, `:381`. `app/ponto/services/espelho.py:607`, `:697`, `:1342`. `app/escala/utils.py:1147`, `:1193`. `app/templates/ponto/espelho.html:247`. |
| **Colaborador — app, PWA e badge** | O chamado próprio pode aparecer no app/PWA se foi **criado na competência corrente da empresa** ou se recebe pergunta candidata por `q_vivas()`. Nos dois ramos, `silenciado_ate` tem de ser nulo. O módulo passa pelo filtro de internos. O app só exibe perguntas selecionadas pelo C6 e, no cartão, de disputa aberta. Seu badge prioriza perguntas sem resposta e depois conta chamados vivos com nota do DP não lida. O badge da navbar web usa `qs_na_fila` por colaborador. Quantos dos 91 aparecem ou contam [nao verificado]. | O módulo passa pelo mesmo filtro do app/PWA. Uma pergunta contada na sonda ainda passa pelo C6 para ser exibida. O botão **Anexar comprovante** requer Ausência aberta e sem documento, portanto fica fora para as dez Ausências decididas da sonda. Quantos aparecem ou contam nos badges [nao verificado]. | `app/chamados/services/janela_colab.py:30`, `:49`. `app/chamados/views.py:560`. `app/api/views.py:986`, `:1021`. `app/chamados/services/pergunta_no_app.py:45`, `:106`, `:121`. `app/core/context_processors.py:185`. |
| **Segura dinheiro, TXT ou entrada?** | A entrada web consulta **batidas apuráveis sem saída**, de **14 h a menos de 96 h**, e a existência de regularização pendente. O chamado de bloqueio registra o resultado desse teste. Na folha, `turnos_abertos` vem dos períodos apurados. Para o TXT, um `turno_aberto` vivo **pode participar indiretamente** do veredito da célula como cobrança indevida, se ainda protesta. O export usa os vereditos da célula e também pode reter por `sem_celula`. Trava de entrada, retenção e valor por caso [nao verificado]. | A folha lê a **Ausência aprovada** e seu efeito na competência. As três rejeitadas ficam fora da cobertura de folha. `ausencia_colab` fica fora dos módulos de batida que protestam no cartório. O efeito ou aviso de uma Ausência ao bater vem do registro da Ausência. O chamado remanescente não é um bloqueio de entrada. Efeito em dinheiro ou retenção dos dez por caso [nao verificado]. | `app/ponto/services/triagem_batida.py:17`, `:205`. `app/ponto/views.py:294`. `app/ponto/utils_turno_orfao.py:28`. `app/ponto/services/fechamento.py:849`, `:891`, `:1244`. `app/ponto/turnos.py:2614`. `app/ponto/services/aviso_da_batida.py:1`. `app/chamados/catalogo/furo_modulos.py:15`. `app/ponto/services/cartorio.py:133`, `:1713`, `:2181`. `app/folha/export.py:1084`, `:1330`, `:1419`, `:1439`. |
| **Por onde o evento deveria fechar?** | O `post_save` de Batida passa pelo núcleo e pelo cartório antes de `reconciliar_chamados_colab`. Este trata perguntas absolvidas e órfãs antes de testar os chamados vivos do colaborador. A janela do turno é **dia do fato e véspera**, com veto posicional e recorte pela **entrada do chamado**. O limite de **36 h** é da busca de `processar_alertas_turno`. O outbox também consome a premissa morta quando o recompute detecta que um turno aberto desapareceu do recorte e há célula para emitir. | O `post_save` de Ausência ignora `raw`. Depois do cartório, `_consumidor_ausencia` agenda o trabalho em `on_commit`. Devolver respostas absorvidas tem seu próprio bloco. No bloco seguinte, o consumidor primeiro reconcilia o silêncio das cobranças e depois fecha os avisos vivos com aquele `ausencia_id`. O `post_delete` reconcilia o silêncio sem chamar o fecho do aviso. `fechar_chamado_da_ausencia` exige Ausência existente fora de `ABERTAS` e sucesso de `ch.reconciliar()` para passar a `resolvido`. | `app/ponto/signals.py:45`, `:158`, `:233`, `:277`. `app/chamados/reconciliador.py:84`, `:119`, `:284`, `:1680`, `:1739`. `app/ponto/nucleo.py:61`, `:90`. `app/ponto/management/commands/processar_alertas_turno.py:50`. `app/ponto/services/ausencia.py:832`, `:912`. |
| **Por que ficaram vivos? Quantos por motivo?** | Os **91** têm premissa morta pelo vigia na foto. O diagnóstico auxiliar distribui **38 completos, 40 barrados pela morfologia do diagnóstico, 8 sem abertura, 3 incompletos e 2 sem escala ativa**. Esses números descrevem a leitura auxiliar. O fecho real pode recusar por dia ainda furado sem outra cobrança que o assuma, resposta sem veredito, justificativa alheia pendente ou pergunta viva em competência aberta sem destino válido para reatar. Na retratação cercada, se o ato for gravar pergunta em competência entregue ou de dia indecidível, o ato é desfeito. **35** têm pergunta viva na sonda, mas quantos ela de fato segurou, quantos caíram em cada guarda ou quantos ficaram sem evento ou com erro [nao verificado]. O arquivo histórico liga **#28571** a duas entradas que o núcleo pareou como turno fechado. A causa de ele seguir vivo hoje é [nao verificado]. | Os **10** passam pela condição de Ausência decidida. **Zero** estão pendentes ou sem Ausência encontrada. O emissor usa `categoria='ausencia'`, que aciona a guarda de furo pelo mapa legado. As **3 rejeitadas** não ganham cobertura pela própria Ausência, e a guarda ainda precisa ler o dia e eventual outra cobrança. **1** tem pergunta viva na sonda. Quantos foram efetivamente barrados pelo dia ou pela pergunta [nao verificado]. Se a reconciliação do silêncio lançar exceção, o bloco termina antes do fecho. Também há caminho de criação em que o aviso é aberto depois do `save` da Ausência. Quantos ficaram sem callback, chegaram depois do evento ou sofreram exceção [nao verificado]. | Sonda fornecida, JSON:1. `app/ponto/management/commands/reconciliar_fantasmas.py:180`, `:230`. `app/docs/RELATO-ARQUIVO.md:49535`. `app/chamados/reconciliador.py:442`, `:562`, `:1817`. `app/chamados/models.py:401`, `:437`, `:784`, `:1311`, `:4450`. `app/chamados/services/fio.py:1704`. `app/ponto/services/ausencia.py:805`, `:839`, `:856`. `app/ponto/signals.py:286`. `app/api/views.py:1777`, `:1813`. |
| **Qual obra registrada é dona?** | **`FDS-S1-C3-PREMISSA-MORTA`**, registrada como **Estrutura sem vez**. É a linha que já nomeia o resíduo de `turno_aberto` vivo com premissa morta no `recompute_turnos`. Os 48 da medição anterior são de outro recorte. A interseção por ID com os 91 é [nao verificado]. `C20-JUIZ-3` está fechada e pôs o evento no ar. `TURNO-ABERTO-CLASSE-3011-1455` está registrada sem vez para a classe **com saída** e o DIFF/apply de dinheiro da comp. 11. `TURNO-ABERTO-UM-EMISSOR` tem o item 3 no ar, item 4 parado em lei e itens 1/2/5/6 em diagnóstico. `CASA-CHAMADO-C3` registra 4/7 no ar e remete fantasmas a `SETE-CRONS-SEM-LEI-ESCRITA`, cujo plano de 25/10 ainda dizia para manter o juiz e diagnosticar os dois casos. A **`RAIA-DO-CONTRATO-20`** pôs a conversão em vigia no ar em 26/10. | **`VARREDURA-VIRA-EVENTO-24-CRONS`**, classe **B**, fatia **1a**. A obra geral está em curso no BACKLOG. A fatia que moveu `reavaliar_ausencias_lancadas` e `fechar_chamados_ausencia` para o evento está registrada **no ar** desde 23/10, `6f189ffc`. | `app/docs/BACKLOG.md:1690`, `:1698`, `:1868`, `:1948`, `:2172`, `:2241`, `:2345`. `app/docs/CORTES.md:436`. `app/docs/PROMPTS.md:1350`, `:1352`, `:3175`. `app/docs/RELATO-ARQUIVO.md:49930`, `:51191`. |
| **DRY-RUN foi decisão?** | **Sim.** A agenda de 15 em 15 min usa `--alarme`, que desativa a escrita mesmo com `--apply` presente. O corte inicial de 22/10 condicionava retirar o `--apply` a zero na sombra. A ordem de 23/10 passou fantasmas à classe B. A raia de 26/10 registrou o pouso como vigia com `--apply` manual ainda disponível. A prova de zero para esse pouso é [nao verificado]. | **Sim.** A classe B entregou o fecho ao evento da Ausência. A agenda de 30 em 30 min usa `--alarme`, cujo ramo retorna ou sai com 2 antes de `--apply`. O marco registra zero na sombra da cura. | `app/docs/LEIS.md:94`. `app/docs/PROMPTS.md:1320`, `:1350`. `app/docs/RELATO-ARQUIVO.md:49930`, `:51191`, `:51197`. `app/config/crons.py:392`, `:397`, `:2104`, `:2126`. `app/ponto/management/commands/reconciliar_fantasmas.py:141`. `app/ponto/management/commands/fechar_chamados_ausencia.py:35`. |
| **Quantos o `--apply` fecharia? O que a lei impede?** | Com `--alarme`, **zero escritas de fecho**. Em apply manual sobre esta foto, **até 91 candidatos**. Fechamentos efetivos [nao verificado]. O candidato é contado antes das guardas. O fallback pode resolver perguntas ou disputas sem fechar o chamado, e a recusa por competência entregue veta também o fallback. A **L-060** impede repor escrita na rotina do vigia. A cerca do escritor protege as perguntas efetivamente atingidas. Para ato de frota com efeito financeiro, valem o DIFF prévio da **L-113**, a trilha, a preservação do TXT anterior e as condições da **L-009/L-082**. | Com `--alarme`, **zero escritas de fecho**. Em apply manual sobre esta foto, **até 10 candidatos**. Fechamentos efetivos [nao verificado]. O apply chama a mesma porta do evento e só soma quem passou pela transição. **L-060** mantém a agenda em alarme. A decisão da Ausência habilita a tentativa, e a guarda do chamado continua valendo. Qualquer efeito financeiro ou de frota segue as mesmas leis. | `app/ponto/management/commands/reconciliar_fantasmas.py:149`, `:247`, `:266`, `:282`. `app/ponto/management/commands/fechar_chamados_ausencia.py:24`. `app/ponto/services/ausencia.py:832`, `:868`. `app/docs/PROMPTS.md:2465`. `app/docs/LEIS.md:67`, `:94`, `:109`, `:155`, `:156`. |

## 12/12 13:19 · sessao 35f51be507ec · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda o selo e o opus verifica o RED | onde: bin/codex_estado.sh:62

O diff da cópia altera apenas `bin/codex_estado.sh`. A espera usa `ultima_execucao`, gravado uma vez na saída do evento, inclusive quando o hash bruto é igual. A espera única continua antes do lock compartilhado. O modo `--gerar` sai antes do bloco de evento. `bin/codex_estado.sh:54–75`, `bin/relato.sh:31`

No ensaio em memória, com `MIN_S=30` e dois eventos sem resposta nova separados por 1 segundo, a cura pediu uma única espera de 29 segundos. A base e o mutante pediram zero esperas e falham nesse critério. `bash -n` e `git diff --check` passaram. O selo completo fica com Code e opus. `bin/codex_estado.sh:62–75`, `bin/tests/test_codex_estado_evento.sh:85` [nao verificado]

O mutante volta a ler `ultimo_push` e só grava o horário após um push bem-sucedido. O bloco abaixo passou em `git apply --check` sobre a cópia com a cura. `bin/codex_estado.sh:62`, `bin/codex_estado.sh:69`, `bin/codex_estado.sh:87`

```diff
diff --git a/bin/codex_estado.sh b/bin/codex_estado.sh
--- a/bin/codex_estado.sh
+++ b/bin/codex_estado.sh
@@ -59,14 +59,14 @@
 mkdir -p "$EST" || exit 1
 EST=$(cd "$EST" && pwd) || exit 1
 apontar
-ult=$(cat "$EST/ultima_execucao" 2>/dev/null || echo 0)
+ult=$(cat "$EST/ultimo_push" 2>/dev/null || echo 0)
 falta=$(( ult + MIN_S - $(date +%s) ))
 [ "$falta" -gt 0 ] && sleep "$falta"       # debounce: uma espera, e o que chegou nesse meio tempo entra junto
 
 exec 9>"$EST/relato.lock"
 flock -w 600 9 || { echo "codex_estado: lock ocupado ha mais de 10 min"; exit 1; }
 T=""
-trap '[ -z "$T" ] || rm -rf "${T:?}"; date +%s > "$EST/ultima_execucao"' EXIT
+trap '[ -z "$T" ] || rm -rf "${T:?}"' EXIT
 [ -d "$DEST/.git" ] || { echo "codex_estado: $DEST nao e um repo git"; exit 1; }
 
 T="$(mktemp -d)" || exit 1
@@ -85,5 +85,5 @@
 fi
 git commit -q -m "codex-estado $(date '+%d/%m %H:%M') -- CODEX-ESTADO (evento, sem nome/CPF)" -- CODEX-ESTADO.md || exit 1 [nao verificado]
 git push -q origin HEAD || exit 1 [nao verificado]
-echo "$H" > "$EST/ultimo_bruto"
+date +%s > "$EST/ultimo_push"; echo "$H" > "$EST/ultimo_bruto"
 echo "codex_estado: publicado em $(git log --oneline -1 | cut -c1-9)" [nao verificado]
```

## 12/12 13:13 · sessao cd82a8e024aa · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar o desconto duplicado do previsto em obra própria | onde: app/ponto/motor_calculo_v2.py:3275

**DECIDIDO PELA LEI L-085 + CLT art. 59 + Lei 605/49 e Súmula 172:** no recorte do teste, são **360 min de HE** (`240 + 240 − 120`) e **6 h de reflexo no DSR** (`6 h ÷ 1 dia trabalhado × 1 repouso`). O previsto se consome **uma vez por jornada**. A L-085 atribui a madrugada ao dia de início, inclusive para o DSR. A regra de excesso compara o total com o previsto do dia. Pelo critério cronológico do corte `V3-HE-ANCORA`, os primeiros 120 min do primeiro par cumprem o previsto. Sobram **120 min de HE no primeiro par e 240 min no último**. [LEIS.md:117](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:117) · [periodo.py:126](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/periodo.py:126) · [RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142) · [motor_calculo_v2.py:3053](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3053)

O corte `RAMO2-LEI-A-0303-0755` confirma a unidade no caso de feriado com dois pares e vão inferior a 6 h. O `RAMO2 (b)` mantém a cauda no trabalhado e deixa sua classificação como HE sujeita à janela da L-097. Os **360 min e 6 h** valem para a base integral do caso apresentado. Autorização, habitualidade e valor efetivamente pago em produção ficam **[nao verificado]**. A L-094 trata das condições para mudança de dinheiro em deploy. [CORTES.md:658](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/CORTES.md:658) · [PROMPTS.md:2846](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2846) · [LEIS.md:112](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:112)

**De onde vieram as 2 h.** Na main `6d4b3f393`, o mock respondia pelo instante da entrada: **240 min no primeiro par e 120 min na cauda**. O motor da época chamava `_jornada_do_dia(e)` dentro de cada par. Daí `(240 − 240) + (240 − 120) = 120 min`, que davam **2 h de reflexo**. O teste media se o DSR usava o dia herdado para somar as extras e contar os dias trabalhados, com a HE produzida pelo motor da época. A trilha aponta para o corte `HERANCA-CLASSE-LE-O-JUIZ-2911-2320`, na c11 `ae91c1ff2`. O commit exato que introduziu a asserção fica **[nao verificado]**. [Teste na main:490](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:490) · [Motor na main:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [PROMPTS.md:3328](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3328) · [RELATO-ARQUIVO.md:58104](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:58104)

**Caminho de produção.** Sim, o ramo é alcançável quando o pareador entrega dois períodos fechados, a cauda herda o dia e ambos entram no cálculo normal do 12x36. O fechamento passa vínculo e colaborador ao motor. O mock atual é fiel à **chave por dia** e fixa os **120 min** sem consultar o cadastro real. O juiz de produção lê e memoriza o previsto do dia. Quem o desconta pela segunda vez é `Motor12x36.calcular_periodo`, chamado uma vez para cada par. Ele faz `(240 − 120) × 2 = 240 min`, e o DSR recebe **4 h** com divisor de um dia. O anexo reproduz o teste. Ocorrência e frequência desse caminho em produção ficam **[nao verificado]**. [fechamento.py:414](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:414) · [motor_calculo_v2.py:2811](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:2811) · [Teste atual:509](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/tests/test_ramo2_heranca_vao.py:509) · [motor_calculo_v2.py:1449](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1449) · [motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275)

**Escopo.** A asserção de 2 h e o desconto por par já estavam na main `6d4b3f393`. O uso do dia herdado na consulta ao previsto expôs a duplicação. A correção da HE diária do 12x36 cabe em **obra própria**, pois o aval da PAR cobre pareamento, C9 e tratamento da cauda na janela. O teste da herança deve acompanhar a correção da origem do número. [Teste na main:498](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:498) · [Motor na main:3151](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3151) · [PROMPTS.md:2852](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2852) · [PROMPTS.md:3667](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3667)

## 12/12 13:13 · sessao d3ae037265d3 · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde 1 | proximo: Code rodar o selo completo | onde: bin/tests/test_codex_estado_evento.sh:93

Na cópia, `CODEX_MIN_S` conta do fim da última execução por evento. A espera ocorre uma vez, sob o lock existente. O timestamp é gravado num único ponto, inclusive quando o evento termina sem resposta nova. [bin/codex_estado.sh:62](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:62)

O bloco 6b rodou isolado. Ficou vermelho na base (`rc=1`), verde com a correção (`rc=0`) e vermelho com o mutante (`rc=1`). Com o relógio fixo, as duas execuções retornaram «sem resposta final nova». Na base e no mutante, a segunda pediu zero esperas. Com a correção, pediu uma espera de 3 s. [bin/tests/test_codex_estado_evento.sh:93](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:93) [nao verificado]

O selo vizinho passou. A checagem isolada de `--gerar` confirmou que o hash igual preserva o arquivo e que o modo sai antes de criar estado de evento. [bin/tests/test_codex_estado.sh:122](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado.sh:122) · [bin/codex_estado.sh:33](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:33) · [bin/codex_estado.sh:54](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:54) [nao verificado]

O selo completo ficou [nao verificado]. A preparação executa `git commit` e `git push` no repositório sintético. Este é o comando para o Code rodar a partir da raiz da cópia. [bin/tests/test_codex_estado_evento.sh:49](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:49) [nao verificado]

```bash
TMPDIR="$PWD/bin" PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_codex_estado_evento.sh
```

O mutante volta a ler `ultimo_push` e só atualiza o timestamp após `git push` bem-sucedido. O diff abaixo foi aplicado com `git apply` para o RED e revertido na cópia. [bin/codex_estado.sh:65](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:65) · [bin/codex_estado.sh:91](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:91) [nao verificado]

```diff
--- a/bin/codex_estado.sh
+++ b/bin/codex_estado.sh
@@ -62,13 +62,12 @@
 exec 9>"$EST/relato.lock"
 flock -w 600 9 || { echo "codex_estado: lock ocupado ha mais de 10 min"; exit 1; }
 
-ult=$(cat "$EST/ultima_execucao" 2>/dev/null || echo 0)
+ult=$(cat "$EST/ultimo_push" 2>/dev/null || echo 0)
 falta=$(( ult + MIN_S - $(date +%s) ))
 [ "$falta" -gt 0 ] && sleep "$falta"       # debounce: uma espera, e o que chegou nesse meio tempo entra junto
 
 T=
 trap '
-  date +%s > "$EST/ultima_execucao"
   if [ -n "$T" ]; then rm -rf "${T:?}"; fi
 ' EXIT
 [ -d "$DEST/.git" ] || { echo "codex_estado: $DEST nao e um repo git"; exit 1; }
@@ -89,5 +88,6 @@
 fi
 git commit -q -m "codex-estado $(date '+%d/%m %H:%M') -- CODEX-ESTADO (evento, sem nome/CPF)" -- CODEX-ESTADO.md || exit 1 [nao verificado]
 git push -q origin HEAD || exit 1 [nao verificado]
+date +%s > "$EST/ultimo_push"
 echo "$H" > "$EST/ultimo_bruto"
 echo "codex_estado: publicado em $(git log --oneline -1 | cut -c1-9)" [nao verificado]
```

## 12/12 13:13 · sessao 495aedc5c1f4 · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: achado | proximo: Code roda o recorte de 26, o Ruff e os quatro mutantes | onde: app/folha/tests/test_retrato_destinos_no_core.py:62

Na c1, `super().setUp()` abria o relógio de `FatosE3` em `AGORA`. Em seguida, `enterContext` abria o relógio de `AGORA + 3 dias` e agendava seu fechamento em `doCleanups`. O `tearDown` da base rodava primeiro e retirava da pilha o relógio interno. Depois, o cleanup tentava restaurar o relógio externo pela instância interna, que não tinha `fake_names`, conforme o traceback fornecido. (`app/chamados/tests/e3_fixtures.py:13`, `74dc9492a:app/folha/tests/test_retrato_destinos_no_core.py:38`)

Na c2, a ordem é **abre base → abre caso → prepara e executa o caso → fecha caso → fecha base**. Cada método usa `@freeze_time(agora)` com `agora = AGORA + timedelta(days=3)`. O lambda também passou a capturar `porta=porta` por iteração. O diff ficou restrito a esse arquivo de teste, com os mesmos oito casos e as mesmas asserções. (`app/folha/tests/test_retrato_destinos_no_core.py:32`, `:62`, `:93`, `:139`, `:230`)

**Labels do recorte**

- `folha.tests.test_retrato_destinos_no_core` — 8 casos. Os dois afetados são `LavraESondaNoCoreTest.test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` e `LavraESondaNoCoreTest.test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta`. (`app/folha/tests/test_retrato_destinos_no_core.py:63`, `:94`, `:139`)
- `folha.tests.test_os6_botao_do_dia_c2` — 18 casos em memória, todos passaram com `unittest`. Sintaxe e `git diff --check` também passaram. Os oito casos Django, o Ruff e a execução dos mutantes ficam **[nao verificado]**. (`app/folha/tests/test_os6_botao_do_dia_c2.py:1`, `app/folha/tests/test_retrato_destinos_no_core.py:31`, `app/ruff.toml:5`)

**Os quatro mutantes seguem válidos por leitura**

1. **Repor `href` na publicação.** `test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` deve falhar quando o publicador tentar resolver `chamados` no core. O teste de classe também exige a ausência de `href`. (`app/chamados/services/tarefa_do_dia.py:908`, `app/config/urls_core.py:4`, `app/folha/tests/test_retrato_destinos_no_core.py:80`, `:150`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -911,4 +911,5 @@
       endereco = dict(destino, args=list(destino.get('args', ())), consulta=consulta,
                       data=str(dia) if dia is not None else None)
       endereco.pop('href', None)
   +    endereco['href'] = _href_do_endereco(endereco)
       return endereco
   ```

2. **Ignorar o `href` antigo.** `test_RED_endereco_com_href_lavrado_e_lido_sem_resolver_a_rota` deve falhar ao tentar resolver a rota no core em vez de devolver o endereço gravado. (`app/chamados/services/tarefa_do_dia.py:1154`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `:172`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1154,5 +1154,2 @@
    def _href_do_endereco(destino):
   -    if 'href' in destino:
   -        return destino['href']
   -
       from urllib.parse import urlencode
   ```

3. **Retirar a consulta da chave.** `test_RED_chave_iguala_formatos_e_distingue_a_consulta` deve falhar no `assertNotEqual`, pois as duas consultas passam a gerar a mesma chave. (`app/chamados/services/tarefa_do_dia.py:1181`, `app/folha/tests/test_retrato_destinos_no_core.py:213`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1180,3 +1180,2 @@
       args = tuple(str(valor) for valor in destino.get('args', ()))
   -    consulta = tuple(sorted((str(chave), str(valor)) for chave, valor in destino.get('consulta', {}).items()))
   -    return str(data) if data is not None else None, str(destino['rota']), args, consulta
   +    return str(data) if data is not None else None, str(destino['rota']), args
   ```

4. **Fazer a sonda materializar botões.** `test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta` deve falhar ao resolver a rota do botão da Central durante a chamada da sonda no core. (`app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1049`, `:1059`, `app/folha/tests/test_retrato_destinos_no_core.py:107`, `:112`)

   ```diff
   --- a/app/folha/management/commands/sondar_botoes_do_retrato.py
   +++ b/app/folha/management/commands/sondar_botoes_do_retrato.py
   @@ -69,3 +69,3 @@
                   _, dias = portas_e_dias_da_linha(linha, colab=colab, agora=agora,
   -                                                 usuario=usuario, pode_abrir=pode_abrir, somente_estados=True)
   +                                                 usuario=usuario, pode_abrir=pode_abrir)
                   dias_lidos.update({(cid, data): dia for data, dia in dias.items()})
   ```

**Reversão da c1 após nova lavra.** Ao processar um destino gravado no formato novo, o leitor anterior pode levantar `KeyError: 'href'` na deduplicação ou na montagem do botão, porque ambos acessavam a chave diretamente. Efeito deduzido do código da cópia. (`app/chamados/services/tarefa_do_dia.py:913`, `74dc9492a^:app/chamados/services/tarefa_do_dia.py:1157`, `:1168`)

## 12/12 13:10 · sessao 58ab4a3f4522 · MAPA-LIGADO-1212-1306 · censo · origem=Code

RESUMO: bloqueia 2 | proximo: validar a inteira com coverage nas duas pistas e conferir o diff da PAR sobre a main | onde: bin/pista_certifica.sh:88, bin/suite_impacto.py:101

Os dois bloqueios do aceite literal são a ligação da inteira instrumentada ao protocolo de pouso, incluindo a entrega do mapa, e o recorte da PAR enquanto seu diff contiver templates. O gerador atual passa uma opção que o certificador recusa. Um mapa fresco resolve a ausência do arquivo, mas a regra de template ainda devolve `INTEIRA`. [bin/suite_impacto_mapa.py:476](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto_mapa.py:476) · [bin/pista_certifica.sh:88](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/pista_certifica.sh:88) · [bin/suite_impacto.py:93](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto.py:93)

### 1. Caminho da inteira de pouso [nao verificado]

- **Pouso de raia.** A sessão chama o `bin/suite.sh` da própria candidata, com `--dir` e `--motivo "pouso <OBRA>"`. A porta exige cópia limpa, publica `refs/pista/<sha>`, pede o job com todas as `LABELS` e colhe `espera` e `log` no host que aceitou. Vaga imediata prioriza `pista3`, depois `pista` (pista 2, srv-glpi). Com ambas cheias, vence a menor estimativa até 1.800 s, ou o `--espera` menor. A conta usa duas vagas por host. `--parallel` aceita 1–8. Vermelho de teste sai 1. A rota do pouso recusa com 71 quando fica sem pista, e só tenta o outro host nas classes de infra previstas. `bin/suite.sh:367–390, :496–547, :551–606, :636–669, :790–827`, `app/docs/PROMPTS.md:2811`.
- **Executor e recursos.** O runner padrão de `config.settings.ci` é `RunnerComQuarentena`. O cliente remoto envia SHA, labels e paralelo explícito quando informado. Cpuset, limite de memória, trava interna, paralelo padrão e teto de execução de cada lançador remoto estão **[nao verificado]**. As duas vagas e o teto de fila são do roteador. Na VM, o caminho comum usa Docker com cpuset `4-7`, quota de 4 CPUs, `2g` por container, paralelo padrão 4 e `flock` em `/tmp/juliani_db_test.lock`, com espera padrão de 3.600 s. Essa espera limita a aquisição da trava. `bin/suite.sh:191–205, :589–606, :665–669, :887–896`, `app/config/settings/ci.py:40`, `bin/recursos.sh:40–41, :61–81`, `bin/trava_teste.sh:21–42`.
- **Integrador, esteira e timers.** O timer do integrador dispara a cada 5 min. O integrador pega `/tmp/integrador.lock`, a trava de raia, `/tmp/cadeia.lock` e `/tmp/regua.lock`. A inteira do lote passa por `regua.sh --force`, no Docker da VM, com CI, paralelo 4 e `trava_teste.sh`. O `pre-push` tem execução própria sob a mesma trava e reaproveita o carimbo quando a árvore confere. `bin/esteira.sh` lê o estado. O timer da esteira chama o vigia de fila, e os timers de teto ajustam as vagas das cadeias. O desligamento do integrador tem unidade separada. Ativação efetiva dessas unidades **[nao verificado]**. `bin/hasner-integrador.timer:6`, `bin/integrador.sh:9–10, :31–52`, `bin/trava.sh:57–70`, `app/core/integrador_lote.py:367–381, :637–640`, `bin/regua.sh:165–179`, `bin/pre-push.sh:52–74, :142–145, :184–198`, `bin/esteira.sh:2–19`, `bin/hasner-esteira.service:15`, `bin/esteira_teto.sh:36–53`, `bin/hasner-integrador-off.service:8–9`.
- **Ponto de ligação.** O gerador entra no comando que o lançador executa dentro do job de pouso, no lugar do `manage.py test` comum. Ele já executa todas as labels com `coverage`, registra o inventário pós-quarentena pelo `RunnerComMapa`, exige `HASNER_SHA` e aceita `--motivo "pre-opus <OBRA>"`. Seu `timeout` de 7.200 s, com 30 s até `KILL`, cobre o subprocesso da suíte. A combinação e a gravação vêm depois. A receita da imagem instala `coverage==7.15.0`. A presença nas imagens efetivamente usadas pelas duas pistas está **[nao verificado]**. A igualdade de camadas dá a prova por job quando a imagem de referência tiver o pacote confirmado. `bin/suite_impacto_mapa.py:449–527`, `bin/suite_impacto_runner.py:5–14`, `app/requirements.txt:12`, `app/Dockerfile:37–38`, `bin/pista_certifica.sh:48–52`.
- **Veredito.** O contrato atual lê log e recibo do mesmo job, camadas, SHA, todas as labels, `Found − QUARENTENA-PODADO = Ran`, rc e `oom=0`. A ligação direta do gerador falha porque o teste imprime o argv real e `--testrunner` fica fora da lista aceita. O menor ajuste é selecionar `RunnerComMapa` no CI pelo ambiente de descoberta que o gerador já fornece e manter o argv aceito. Uma falha de geração após o Django verde precisa aparecer como falha do mapa, com o resultado dos testes identificável. `app/core/tests/test_ambiente_do_run.py:30–56`, `app/config/settings/ci.py:40`, `bin/pista_certifica.sh:48–114`, `bin/suite_impacto_mapa.py:472–505`, `bin/suite.sh:790–805`.

### 2. SHA da candidata e SHA pousado

`decidir()` primeiro valida o TSV `impacto-v6`, a cobertura e a idade de 0 a 86.400 s, inclusive. Depois exige uma candidata Git limpa, resolve o SHA exato do cabeçalho e roda `git diff --name-status -z --find-renames <mapa> <HEAD> --`. **Nesta cópia, ele verifica existência do commit, sem testar ancestralidade.** Um SHA de ramo divergente disponível chega à classificação pelo diff. O aval pede ancestralidade. Para cumprir isso sem alterar o leitor, publique o SHA pousado na `main` e confirme que a candidata seguinte contém esse commit. `x_aval.txt:1` (anexo), `bin/suite_impacto.py:18–71, :187–217`.

A pista mede e registra o SHA da candidata. Se o merge pousado tiver **a mesma árvore**, o publicador pode trocar somente o SHA do cabeçalho pelo SHA do merge, preservando a idade e os registros medidos. A prova de pista continua vinculada ao SHA executado. Com árvore diferente, recomponha a candidata sobre a `main` e certifique a árvore que de fato vai pousar. Se a diferença só for descoberta depois, o artefato fica inelegível para promoção. `bin/suite_impacto_mapa.py:437–445, :449–459, :501–505`, `bin/pista_certifica.sh:54–56`, `.claude/skills/raias-e-pouso/SKILL.md:41–48`.

### 3. Publicação

Hoje, o gerador só grava no destino que recebe, e `suite.sh` só recolhe log e recibo. Um transporte remoto de TSV já disponível está **[nao verificado]**. No desenho proposto, o coletor existente traz o artefato do mesmo `host/job/SHA` certificado para um temporário. O **lançador de pouso existente** promove esse artefato depois do merge e do deploy bem-sucedido, dentro da serialização da árvore. Confere o `HEAD` da `main`, a árvore certificada, o cabeçalho e a idade, grava um temporário no diretório final com leitura para o usuário da volta e faz `os.replace` para `logs/suite_impacto/mapa.tsv`. Isso mantém a sequência merge → commit → deploy. `bin/suite.sh:680–690, :758–797`, `bin/suite_impacto_mapa.py:437–445`, `bin/trava.sh:57–70`, `app/docs/MODO-CHAT-CODEX.md:60–68`.

Uma volta já lendo recebe o arquivo antigo inteiro ou o novo inteiro. A seleção feita vale para aquela volta. Em dois pousos seguidos, cada promoção exige o `HEAD` correspondente, de modo que uma coleta atrasada do primeiro não substitui o mapa do segundo. Em comboio com uma só certificação, só é elegível o commit cuja árvore corresponde àquela prova. Inteira vermelha, deploy revertido ou mapa inválido preservam o último mapa válido, que expira pela regra normal. `bin/suite_impacto.py:34–45, :267–289`, `bin/suite.sh:790–805`, `.claude/skills/raias-e-pouso/SKILL.md:41–48, :62–65`.

### 4. Validade e geração noturna

**Se os pousos bastam para manter 24 h no mês: [nao verificado].** O anexo dá 36 ocorrências de `INTEIRA <-`, mas não traz a série de horários dos pousos verdes. O RELATO registra, por exemplo, dois merges no mesmo pouso às 17:20. Isso prova o agrupamento, não o maior intervalo do mês. Para fechar a conta, cruze os merges `first-parent` com o fim das inteiras verdes e calcule a idade do mapa que estaria disponível no início de cada volta. A idade nasce na geração, antes da publicação. `x_aval.txt:1` (anexo), `app/docs/RELATO.md:628`, `bin/suite_impacto_estado.py:38–44`, `bin/suite_impacto_mapa.py:504`.

Se a série mostrar lacuna, o cron existente é `vigia_arvore.sh`, de hora em hora no `:05`, inclusive às `00:05`. O menor uso é substituir a corrida que ele já faria quando o mapa estiver perto de vencer e o retrato for comprovadamente o `HEAD` da `main`. Hoje ele pode usar `rsync` da árvore viva ou cair no retrato do último commit. Só o retrato com identidade comprovada serve para publicação. Reaproveitado na VM, o custo é o acréscimo de tempo com coverage enquanto ocupa a mesma trava, com paralelo 2 e banco próprio. Pela rota remota, ocupa uma vaga pelo tempo da corrida instrumentada. O orçamento declarado do vigia é de 3.300 s, sujeito à medida versionada. A duração adicional e a instalação efetiva do cron estão **[nao verificado]**. `app/config/crons.py:112–139, :159–160, :292–296`, `bin/vigia_arvore.sh:24–25, :36–59, :71–88`, `bin/suite.sh:514–546`.

### 5. Leitores a partir de uma worktree

- `volta_intermediaria.sh` chama o `suite.sh` da **raiz do script invocado** e passa a worktree como candidata. `suite.sh --volta` chama `vizinhos_da_volta.py` dessa mesma raiz. O seletor usa `SUITE_IMPACTO_MAPA` quando fornecido. Por padrão, resolve `logs/suite_impacto/mapa.tsv` ao lado do seu próprio `bin/`. Chamando a porta da `main` com `--dir <wt>`, a PAR acha o mapa da `main`. Chamando a porta de dentro da `wt`, procura nos `logs/` da `wt`. `bin/volta_intermediaria.sh:12–21, :37–49`, `bin/suite.sh:37, :255–277`, `bin/vizinhos_da_volta.py:27–39`.
- `suite_impacto_estado.py` lê `logs/suites.log`, `logs/suite_impacto/janelas.tsv` e os merges de `main`, todos pela raiz recebida. `gerar_estado.py` repassa a raiz que `relato.sh` lhe dá. Esse par mostra a métrica de inteiras por pouso. O mapa é lido pelo seletor da volta. `bin/suite_impacto_estado.py:14–60`, `bin/gerar_estado.py:321–324`, `bin/relato.sh:22, :53`.
- Há uma volta real da PAR registrada com mapa ausente e selo de host vermelho. Mesmo com mapa elegível, o selo pode encerrar a volta antes do Django. O RELATO registra a falha de `crontab -l` dentro do `bwrap`. O resultado desse selo na próxima volta **[nao verificado]**. `app/docs/RELATO.md:345, :1378`, `bin/suite_impacto.py:272–289`, `bin/suite_impacto_host.sh:36–55`, `bin/tests/test_alarme_vigia_a_sessao.sh:31–37`.

### 6. PAR-PELO-TURNO

Com o mapa ausente, a primeira razão é `mapa ausente ou ilegível`. Com mapa válido e commit disponível, **o diff com templates informado no enunciado devolve `INTEIRA` por `template`**, salvo se uma classe impeditiva aparecer antes na ordem do diff. A base informada, `983d7c874b56`, e o inventário exato do delta da `wt` estão **[nao verificado]** por Git nesta cópia. Traga a `main` para a candidata e confira que ela contém o SHA publicado. Isso retira do diff mudanças da `main` já incorporadas. Templates próprios que restarem continuam pedindo inteira, assim como `bin/`, migrations, settings, fixtures, `conftest`, Python novo/apagado/renomeado e alterações sem cobertura rastreável. A próxima volta só pode provar redução se o seu diff real passar por essas guardas. `bin/suite_impacto.py:34–45, :93–124, :187–217, :231–263`, `bin/tests/test_suite_impacto.py:746`.

### 7. Custo de coverage

**Sobrecusto da inteira instrumentada: [nao verificado].** Há registro histórico de **1.471 s** para uma geração vermelha com 12.731 testes. A comum citada no mesmo registro rodou outro SHA e 13.521 testes. Os ~22 min do aval são referência da volta inteira. Para medir o delta, faça um A/B de diagnóstico fora do ato de pouso, no mesmo SHA, host, imagem, banco de teste, labels, paralelo e carga comparável. Compare duração de execução e de fila separadamente, pico de memória, OOM, `Found`, podados, `Ran`, rc e tempo total até o TSV. O gerador já emite `MAPA: tempo_s=`. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `x_aval.txt:1` (anexo), `bin/suite_impacto_mapa.py:453–505`, `bin/suite.sh:374–376`.

### 8. Estado da obra mãe

O seletor, o gerador, os selos e o leitor do ESTADO existem. O efeito que ficou faltando foi o **mapa publicado, o recorte real e a medição operacional antes × depois**. O aval registra três gerações de 30/10, nenhum `mapa.tsv` e 36 voltas `INTEIRA <-`. O RELATO registra a falta de escritor operacional de `logs/suites.log`. O anexo da mãe para no c17, com c16 vermelho pelos 15 `CronNaoCabe`, seis bloqueios do verificador e aceite pendente. O RELATO continua até c22 e registra o congelamento por `CORRIGE-NOITE-0512-1050`. Isso documenta por que a rodada de recibos parou. Um motivo escrito específico para o gerador ter ficado sem chamador está **[nao verificado]**. `x_aval.txt:1` e `x_proximo_mae.txt:1–5` (anexos), `app/docs/RELATO.md:2500–2504, :2741–2749, :2836–2837`, `app/docs/PROMPTS.md:3515, :3529`.

### 9. Colisões e lista fechada

- **CRON-NAO-CABE** tem colisão demonstrada no verde da inteira. O RELATO distingue a prorrogação da marca `CRON-15`, pousada como `9fff11652` com prazo até 12/12 às 23:59, da cura de origem, ainda pendente no registro citado. O estado no ar depois desse registro está **[nao verificado]**. `app/docs/RELATO.md:1357–1358, :2746`.
- **PETREA-CODEX.** `pista_certifica.sh`, `deploy.sh`, `pre-push.sh` e `codex_pergunta.sh` estão entre os 12 da lista fechada. A regra alcança os selos de `bin/tests/` que nomeiam esses arquivos, além das restrições a `CLAUDE.md`, `.claude/` e `.git*`. `suite.sh` e os módulos do mapa são `bin/` comum. `app/config/crons.py` também é barrado pelo inventário do Codex. O desenho cabe no lançador de pouso, no coletor e no gerador existentes, com a alternativa noturna no script que o cron já chama. `CLAUDE.md:284–293`, `bin/codex_pergunta.sh:293–302, :895`.
- **SELO-SO-QUANDO-MUDA, DIETA-CODEX e LIMPEZA-1/2.** Deltas e estado em voo **[nao verificado]**. Os pontos concretos para cruzar são a chamada dos selos de host, a raiz usada pela cópia do Codex e a retenção do TSV e dos temporários por job. A lei de raia pede confronto por arquivo em comum. `bin/suite_impacto.py:275–282`, `bin/codex_pergunta.sh:33–40`, `bin/vizinhos_da_volta.py:27–33`, `.claude/skills/raias-e-pouso/SKILL.md:36–38`.

### 10. Menor desenho e RED

1. Ligue o gerador como a única inteira dentro do job existente. Prove nas duas rotas aceitas que o runner efetivo é `RunnerComMapa`, que a contagem pós-quarentena bate e que o certificador atual dá rc 0. Recolha o TSV pelo mesmo job e promova-o no lançador existente após o pouso confirmado. Reserve o vigia horário para lacuna demonstrada. `bin/suite_impacto_runner.py:5–14`, `bin/suite_impacto_mapa.py:476–505`, `bin/pista_certifica.sh:73–114`, `app/config/crons.py:292–296`.
2. Faça **RED-CERTO por regra** na porta real, com falha pela asserção esperada na base e mutante morto. Cubra execução única, certificação do argv, recusa de job/SHA/árvore trocados, vermelho que preserva o mapa anterior, leitura durante a troca e chegada tardia do primeiro de dois pousos. No leitor existente, prove recorte de uma mudança Python coberta e `INTEIRA` para template e mapa vencido. `app/docs/PROMPTS.md:3224–3225`, `bin/pista_certifica.sh:73–114`, `bin/suite_impacto.py:34–45, :93–124, :199–264`, `bin/tests/test_suite_impacto.py:729–747`.
3. Registre no RELATO o primeiro efeito real com SHA publicado, idade, motivo da seleção, `Ran` e `tempo_s` antes × depois. Para a PAR, o aceite de recorte depende de um delta real elegível. Enquanto houver template no delta, o resultado correto é `INTEIRA`, mesmo com o mapa publicado. `bin/suite_impacto.py:101–102, :263–289`, `bin/volta_intermediaria.sh:53–73`, `x_aval.txt:1` (anexo).

**Perguntas de lei — nenhuma.** O aval e as regras escritas já determinam a árvore que precisa de prova, a validade e a queda para `INTEIRA`. O censo foi só por leitura. A execução nas pistas e o aceite real da PAR seguem **[nao verificado]**. `x_aval.txt:1` (anexo), `.claude/skills/raias-e-pouso/SKILL.md:41–48`, `bin/suite_impacto.py:34–45, :93–124`.

## 12/12 13:09 · sessao 5e636c864527 · RELATO-ENXUTO-1212-1305 · censo · origem=Code

RESUMO: achado 4 | proximo: adaptar leitores e provar a virada antes de mover o diário | onde: bin/rc_sem_colher.py:891

Os quatro achados são marcas históricas que somem do juiz, linhas cujo dia não está gravado, escritores com travas diferentes e um timer que hoje commita no repositório **público**. A cópia tem 8.523 linhas e 2.810.176 bytes no `RELATO.md`. A sonda de 12/12 tem 10.531 linhas e 3.304.725 bytes, com 5.833 linhas de diário e 4.002 com `colhido` ou `superado`. São duas bases de comparação. [bin/rc_sem_colher.py:891] [bin/colher_rc.py:96] [bin/colher_rc.py:146] [app/core/esteira_vigia.py:843] [bin/relato.sh:243] [app/docs/RELATO.md:8523] [x_medida.txt:1–3] [nao verificado]

## 1. Leitores

### Não muda ao mover o diário, preservados o topo e suas âncoras

| Leitor | O que efetivamente lê |
|---|---|
| **`hook_stop_fila1`** | A faixa inicial de censo, as duas primeiras linhas úteis e, para estacionar obras, o bloco inteiro. O bloco termina na primeira `## ` ou num `# RELATO` após uma linha útil. `- HH:MM` **não** termina o bloco. O juiz ignora `RESPONDIDA por` e casa o ID inteiro nas travas de `!` e `lei:`. [bin/hook_stop_fila1.py:518–569] [bin/hook_stop_fila1.py:1755–1777] |
| **`disjuntor`, B3 e censo** | B3 lê o arquivo inteiro duas vezes para conferir bytes, inode, tamanho e mtime, mas decide pela janela e pelo bloco do topo. O censo relê só a faixa. **A exceção são as respostas de desenho ainda elegíveis para soltar o B3**, tratadas abaixo. [bin/disjuntor.py:1224–1245] [bin/disjuntor.py:1121–1139] [bin/disjuntor.py:354–357] |
| **`alarme_sessao_ociosa`, `handoff_sessao`, `disco_estado`** | O alarme delega ao Stop as travas vigentes e o censo. Handoff usa o mesmo bloco, filtra `PAREI`/`lei:`/`!:` e imprime até quatro linhas, mais o disco à parte. Disco procura `AVISO:`/`PAREI: ! DISCO-VIGIA` pelo regex próprio dentro do bloco e preserva a janela de duas linhas. [bin/alarme_sessao_ociosa.py:134–147] [bin/handoff_sessao.sh:94–125] [bin/disco_estado.py:378] [bin/disco_estado.py:413–446] |
| **`esteira_vigia`, `gerar_cortes`, `deploy_agendado`** | Leem para editar. O vigia ancora em `## ALARMES DA ESTEIRA` e recria a seção na primeira `## ` quando preciso. Cortes troca o bloco entre os dois marcadores `SEUS-CORTES`, com aviso e reinserção antes da primeira `## ` se eles sumirem. Deploy agendado usa `## DEPLOYS AGENDADOS`, com alternativa `## NO AR HOJE` ou fim do arquivo. Preservar as âncoras mantém a inserção. A tabela de cortes é registro vivo. [app/core/esteira_vigia.py:899–916] [bin/gerar_cortes.py:114–136] [bin/deploy_agendado.sh:31–46] | [nao verificado]
| **`gerar_estado` e `eval/`** | Para os pontos em questão, `gerar_estado` lê a trilha do disjuntor e a foto de disco. A menção ao RELATO na saída é texto do painel. O `eval/noturno.py` escreve seu próprio `runs/relatorio_<data>.md`. Outro leitor de RELATO em `eval/` **[nao verificado]**. [bin/gerar_estado.py:227] [bin/gerar_estado.py:295–322] [bin/disjuntor.py:4402–4426] [eval/noturno.py:108–115] |
| **`.claude/` e selos de estrutura** | O `Stop`, `PreToolUse` e `PreCompact` chegam aos leitores acima. `SessionStart` imprime o handoff. `test_cortes_registrados` exige o marcador no arquivo vivo. `test_no_relato_tem_secao_pinada`, `test_disco_estado`, `test_handoff_sessao` e `test_parei_estaciona_so_a_obra` exercitam estrutura ou cópias de teste. [‎.claude/settings.json:3–68] [bin/tests/test_cortes_registrados.sh:18] [app/core/tests/test_no_relato_tem_secao_pinada.py:44–89] [bin/tests/test_disco_estado.sh:492–537] [bin/tests/test_handoff_sessao.sh] [bin/tests/test_parei_estaciona_so_a_obra.sh:275–302] | [nao verificado]

### Precisa ler o histórico e perde cobertura se a rotação vier primeiro

| Leitor | Forma e quebra esperada |
|---|---|
| **`rc_sem_colher` e `colher_rc`** | O juiz varre o texto inteiro com regex ancorada em `- HH:MM colhido\|superado OBRA caminho.rc (HH:MM…)`. Para obra, a chave é **obra, caminho, hora do mtime do RC**. Para recibo de aval, o juiz agrega **aval e hora**, inclusive a forma `avais/<AVAL>/`. Sem a marca de ontem, pode emitir `RC SEM COLHER` para um RC ainda vivo, ou deixar de emitir `RC SEM PROXIMA`. `colher_rc` usa as mesmas marcas para evitar repetir a colheita ou aceitar outro tipo para a chave. `OCIOSA` e `ESPERANDO` continuam a usar só o topo vivo. [bin/rc_sem_colher.py:155–215] [bin/rc_sem_colher.py:487–529] [bin/rc_sem_colher.py:576–601] [bin/rc_sem_colher.py:766–808] [bin/colher_rc.py:86–133] |
| **`disjuntor`, despacho e resposta B3** | `_despacho_excecao` varre o arquivo inteiro, sem filtro de data, por `DESPACHO <obra>:` com `sonnet` e `rc 75` ou falha do Codex. Se a linha migrar, a exceção passa a ser negada como se o despacho faltasse. B3 é diferente. Lê respostas **no topo**, casa obra, hash e aval posterior ao disparo e à última reprovação, e exige que a pergunta não siga aberta. Arquivar uma resposta ainda elegível pode manter a obra travada. Reabrir todo o histórico ao B3 pode ressuscitar uma resposta velha. [bin/disjuntor.py:3931–3932] [bin/disjuntor.py:4034–4066] [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:1268–1295] |
| **Prova de ato no Stop, no commit e em `relato.sh`** | O checador percorre cada arquivo fornecido. Busca verbo de ato em título ou negrito e `PROVA:` na própria linha ou nas seis seguintes, com exceções da base histórica. Stop verifica a árvore, `relato_prova_no_commit.sh` extrai só `:app/docs/RELATO.md` do índice, e o publicador verifica o vivo e `RELATORIOS-PLANO.md`. Um arquivo diário novo fica fora dessas entradas e pode passar calado. Separar título e prova também pode criar uma recusa indevida. Instalação do `pre-commit` vivo **[nao verificado]**. [bin/relato_afirma_com_prova.py:30–50] [bin/relato_afirma_com_prova.py:80–118] [bin/hook_stop_fila1.py:1828–1862] [bin/relato_prova_no_commit.sh:3–12] [bin/relato.sh:69–76] | [nao verificado]
| **`relato.sh`, raspador e selo público** | A publicação copia e raspa o `RELATO.md` inteiro. Se retido, raspa a versão já publicada. O diário retirado deixa de aparecer no espelho se os novos caminhos não entrarem na publicação. O selo de privacidade lê tudo que `git ls-files` listar no público, por arquivo. Ele detecta vazamento no que chegou, mas não detecta um dia omitido da publicação. O gist de `deploy_agendado` também recebe apenas o arquivo vivo. [bin/relato.sh:154–156] [bin/relato.sh:226–261] [bin/raspar_publico.py:19–40] [bin/tests/test_publicacao_sem_nome.sh:58–76] [bin/deploy_agendado.sh:46] | [nao verificado]
| **Selos de registro e de data** | `Fatia2RegistroTest` e o teste de contrato vizinho buscam nomes no arquivo inteiro. `test_relato_guarda_pedido_de_patch.sh` descobre leitores por AST e busca os tokens no vivo. A rotação anterior já deixou a Fatia 2 vermelha. Também pode passar pelo motivo errado se os nomes sobrarem em prosa avulsa, como em `RELATO.md:1002`, sem o registro que o selo quer guardar. `test_hora_da_secao_nao_e_futura.sh` usa `git blame`, regex `^## DD/MM HH:M[x0-9]` e `author-time` em São Paulo. Perde os títulos movidos e falha se enxergar zero. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:1002] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–55] [bin/tests/test_hora_da_secao_nao_e_futura.sh:74–77] | [nao verificado]

**`verordem`, `vercode`, `verpouso`, `vercota`.** A cópia menciona `verordem` como saída de fila, `vercode` como saída operacional, `verpouso` na regra de efeito e `vercota` nas medidas. Essas menções não demonstram abertura do RELATO. Para `vercodex`, `rito estado` prepara a consulta ao juiz e a chamada ao comando, e o próprio juiz documenta a delegação do executável externo. O contrato efetivo dos quatro executáveis, inclusive eventual leitura direta por fora do juiz, fica **[nao verificado]**. [app/docs/RELATO.md:3345] [app/docs/PROMPTS.md:3489] [.claude/skills/raias-e-pouso/SKILL.md:67–72] [app/docs/RELATO.md:3968] [bin/rito.py:86–91] [bin/rc_sem_colher.py:5–7] [nao verificado]

**`RELATO-ARQUIVO.md`.** Há remissão documental para a auditoria das leis e há registros legados de teste nele. A tentativa de helper `registro_relato.py` aparece no diário de uma worktree. Na cópia, os testes efetivos continuam abrindo só o vivo. Leitor executável direto do arquivo legado **[nao verificado]**. [app/docs/LEIS.md:33–39] [app/docs/RELATO-ARQUIVO.md:30890] [app/docs/RELATO.md:737–740] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–261] [nao verificado]

## 2. Escritores, travas e dia

| Escritor | Escrita, trava e origem do dia | Commits diretos no RELATO privado | [nao verificado]
|---|---|---:|
| **Sessão/edição manual** | Escreve declarações, diário, marcos e arquiva pela regra. A edição manual está fora do `flock` do vigia. Uma linha só com `HH:MM` depende da evidência de quando foi escrita. [CLAUDE.md:265–282] [.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/core/esteira_vigia.py:838–844] | Quantidade **[nao verificado]** |
| **`esteira_vigia` e delegados** | `no_relato` insere no alto de ALARMES. `no_topo` insere na faixa de censo. Ambos regravam por temporário único e `os.replace`, sob `flock` exclusivo no diretório `app/docs`, até 40 tentativas de 50 ms. Vigia da árvore e esteira passam `DD/MM HH:MM`. O fabricante tem duas chamadas sem carimbo na linha. O escritor comum não acrescenta data. [app/core/esteira_vigia.py:846–931] [app/core/esteira_vigia.py:1576–1588] [bin/vigia_arvore.sh:166–183] [bin/esteira.sh:93–99] [bin/fabricante.sh:43–44] [bin/fabricante.sh:112–113] | **0** nas portas citadas |
| **`disjuntor`** | Negativa insere em ALARMES com `DD/MM HH:MM:SS` do evento. `PAREI: censo-…` vai à faixa, sem data na linha. Rearme B3 substitui a declaração por `RESPONDIDA` com dia/mês e hora **da resposta**, preserva o texto anterior e toma a trava do RELATO antes da do estado. [bin/disjuntor.py:309–328] [bin/disjuntor.py:338–357] [bin/disjuntor.py:2117–2149] [bin/disjuntor.py:2181–2197] | **0** nesses caminhos |
| **`colher_rc` via CLI ou `rito colheita`** | Regrava o arquivo e insere uma marca após a única âncora literal `# RELATO — esteira saas-hasner`, depois de publicar `PROXIMO.md`. Usa `logs/acorda/lanca.lock`, checagem de versão, temporário e `os.replace`. O `HH:MM` externo vem do argumento. O interno casa com o mtime do RC. O dia da colheita fica fora do formato. Essa trava não é o `flock` do diretório, e a checagem de versão não torna atômico o intervalo entre conferir e substituir. [bin/rito.py:41–47] [bin/colher_rc.py:66–83] [bin/colher_rc.py:86–168] | **0** |
| **`disco_estado --gravar`** | Substitui ou retira a linha viva do disco. Usa a trava e a gravação do vigia, sob a trava externa de disco. A foto tem instante da medição, mas o texto do topo não carrega data. [bin/disco_estado.py:345–358] [bin/disco_estado.py:389–446] [bin/disco_estado.py:461–474] | **0** |
| **`gerar_cortes` e `deploy_agendado`** | Ambos leem e regravam por `open(..., 'w')` fora da trava comum. Cortes usa `quando` de cada registro. Deploy insere uma linha por fatia com `date '+%d/%m %H:%M'` e atualiza o gist. O ano não consta nesse carimbo. [bin/gerar_cortes.py:74–94] [bin/gerar_cortes.py:114–152] [bin/deploy_agendado.sh:31–46] [bin/deploy_agendado.sh:68–77] | **0** nessas escritas | [nao verificado]
| **`relato.sh` e `raspar_publico.py`** | Raspam e regravam o espelho, com `logs/codex_estado/relato.lock`. `relato.sh` também aciona o escritor de disco. A data na mensagem de commit é a da publicação. [bin/relato.sh:21–36] [bin/relato.sh:48–53] [bin/raspar_publico.py:23–40] [bin/relato.sh:243–262] | **0** no privado. **0 ou 1** commit público por execução |

Para recuperar o dia antigo, use data explícita com ano comprovado, seção datada quando ela realmente delimita o registro, ou introdução da linha no histórico Git quando a evidência distinguir escrita de publicação tardia. Na cópia, há diário já na linha 191, o cabeçalho `# RELATO` só na 6529 e a primeira `## ` na 6531. Um corte por posição ou por virada de `HH:MM` atribuiria dias sem base. `_instante_da_marca` estima um instante para a régua de 15 minutos a partir do RC. Isso não prova a data da escrita. Para o que continuar indatável, proponho um bloco **SEM DATA COMPROVADA** no arquivo legado, preservando texto, ordem e multiplicidade. Recuperação individual via Git vivo **[nao verificado]**. [app/docs/RELATO.md:191] [app/docs/RELATO.md:6529–6531] [bin/rc_sem_colher.py:533–544] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–50] [x_medida.txt:2–7]

## 3. Commits e o ponto único [nao verificado]

O aval registra **1.640 commits em 12 dias** e **86% dos commits do mês só de docs**. Os oito pares da sonda somam **1.642 commits que tocam `RELATO.md`**. Autoria, divisão por escritor, diferença de dois commits e classificação dos dias ausentes **[nao verificado]**. Um `git commit` visto no handoff prova um exemplo da sessão, não uma série por autor. [x_aval.txt:1] [x_medida.txt:8] [app/docs/HANDOFF-SESSAO.md:5–7] [nao verificado]

O ponto existente para fechar o lote é **`bin/relato.sh`**, já chamado a cada cinco minutos. Para cumprir o item 3 também no privado, a escolha proposta é apurar o lote do RELATO nesse ponto, **antes** de `cd "$DEST"`, depois de fechar e conferir a foto sob a trava de escrita. Um marco/pouso pode absorver o lote primeiro. O timer commita apenas o delta restante dos caminhos declarados do relato e deixa o lote pendente se houver merge em curso. Os produtores só gravam. O ponto público existente continua com seu próprio diff e commit. A L-106 e a instrução genérica de “commit na hora” precisam registrar a exceção estrita do lote RELATO autorizada neste aval. [bin/hasner-relato.timer:4–8] [bin/hasner-relato.service:12–19] [bin/relato.sh:243–262] [app/docs/LEIS.md:132] [CLAUDE.md:281–282] [x_aval.txt:1]

## 4. Regra e arquivo legado

Trocar a frase dos **três dias** tanto na skill quanto na **L-109**. O texto novo deve dizer que o `RELATO.md` guarda o topo vivo e o dia civil corrente. Dias anteriores e registros respondidos vão para `app/docs/relato/AAAA-MM-DD.md` quando o dia estiver comprovado. `PAREI`/`lei:`/`PERGUNTA` sem resposta há mais de sete dias entram **uma vez** numa lista numerada para Ronald, com identidade estável e preservação das travas ainda vigentes. Marcos mantêm o teto de 25 linhas e a prova junto do ato. O `RELATO-ARQUIVO.md` permanece como acervo legado, inclusive a auditoria das leis e a guarda excepcional do material indatável. [‎.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/docs/LEIS.md:33–39] [app/docs/LEIS.md:135] [app/docs/LEIS.md:152] [x_aval.txt:1]

## 5. Colisões e despacho

| Obra | Colisão apurável |
|---|---|
| **DIETA-CODEX** | O aval a inclui na espera dos pousos. Há precedente de dieta cruzando `RELATO.md`, `RELATO-ARQUIVO.md` e selos. O diff em voo dessa obra **[nao verificado]**. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] |
| **SELO-SO-QUANDO-MUDA** | Está na espera do aval. O diff exato **[nao verificado]**. A obra documentada `SELO-LE-O-RELATO-ROTACIONADO` tem sobreposição demonstrada com o teste da Fatia 2, a guarda de patch e o helper pretendido. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:737–740] | [nao verificado]
| **PETREA-CODEX** | O aval manda aguardar PETREA. A regra disponível aponta para `CLAUDE.md`, `codex_pergunta.sh` e `disjuntor.py`. O diff em voo sob o nome PETREA-CODEX **[nao verificado]**. [x_aval.txt:1] [CLAUDE.md:284–294] [bin/disjuntor.py:3990–4003] |
| **CRON-NAO-CABE** | Há trilha de `app/config/crons.py` para Opus e de `bin/crons_duracao.py` e selos para Codex. O timer do relato já tem unidade própria. Colisão no publicador ou na unidade desse timer **[nao verificado]**. [app/docs/BACKLOG.md:875–878] [app/docs/RELATO.md:8060–8066] [bin/hasner-relato.service:12–19] |
| **HOOK-STOP-9G** | Sobreposição em `bin/hook_stop_fila1.py` e `bin/disjuntor.py`, além do registro de configuração duplicada de Stop. A cura em voo tem escopo de leitura de transcript. O encaixe do RELATO deve partir da árvore pousada. [app/docs/PROMPTS.md:3661–3663] [app/docs/RELATO.md:1236–1238] [.claude/skills/raias-e-pouso/SKILL.md:36–48] |
| **CRON-MORTO-APARECE**, **LIMPEZA-1**, **LIMPEZA-2** | Arquivos em voo, respectivos diffs e estado de pouso **[nao verificado]**. | [nao verificado]

**Opus** constrói alterações em `hook_stop_fila1.py`, `disjuntor.py`, `raspar_publico.py` se tocado, `.claude/`, `.git*`, `CLAUDE.md` e nos selos de `bin/tests/` cujo texto nomeia arquivo ou módulo da lista fechada. A regra é aplicada ao texto da base e da worktree. `app/config/crons.py` também é barrado ao Codex e segue com Opus. **Codex construtor** pega o restante permitido, incluindo `rc_sem_colher.py`, `colher_rc.py`, `relato.sh`, `relato_afirma_com_prova.py`, `relato_prova_no_commit.sh`, `esteira_vigia.py` e testes fora da guarda. Aplicar o teste de arquivo em comum após os pousos do aval, com `PROMPTS` e `BACKLOG` fora do diff desta fatia. [bin/codex_pergunta.sh:273–303] [bin/codex_pergunta.sh:347–357] [CLAUDE.md:284–294] [.claude/skills/raias-e-pouso/SKILL.md:36–48] [x_aval.txt:1]

## 6. Menor desenho e prova

1. **Pousar primeiro a leitura compatível.** Na cópia, `linhas_do_topo` centraliza o **topo** e `marcas_datadas` centraliza o **parse das marcas**. O ponto único de **leitura do histórico** ainda não está ligado. Reaproveitar o desenho de `registro_relato.py` num módulo existente e acessível aos leitores, com três entradas físicas conhecidas pelo mesmo leitor: vivo, dias e legado. Cada consumidor conserva seu recorte. RC usa `mtime`, caminho, hora e o dia comprovado quando houver. B3 consulta só a resposta elegível da obra, mantendo fotografia, consumo e ordem temporal. Topo, censo, `PAREI` e `ESPERANDO` continuam vindo do vivo. [bin/hook_stop_fila1.py:518–569] [bin/rc_sem_colher.py:190–215] [bin/rc_sem_colher.py:891–907] [bin/disjuntor.py:1175–1192] [app/docs/RELATO.md:737–740]
2. **Unificar a escrita antes da virada.** Reusar o `flock` de `app/docs` nos caminhos hoje laterais, inclusive colheita, cortes, deploy agendado e a escrita da sessão. Manter a ordem de travas já exigida pelo B3 e definir ordem única para a composição com `lanca.lock`. Gravar o dia civil de São Paulo no momento da escrita, pelos cabeçalhos/arquivos datados, preservando o `HH:MM` e a gramática V6. Em cada rotação, preparar e validar a foto de origem e os destinos sob a mesma trava. Repetir após falha sem duplicar linhas. Só depois ativar rotação e lote pelo timer existente. [app/core/esteira_vigia.py:850–866] [bin/colher_rc.py:146–168] [bin/disjuntor.py:2138–2149] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–29] [bin/hasner-relato.service:12–19] [x_aval.txt:1] [nao verificado]
3. **Rodar os REDs por consumidor antes de mover o vivo.**
   - **RC, recibos e colheita.** Às `00:10`, RC de ontem `23:50`, marca `colhido` às `23:55` só no arquivo de ontem, sem arquivo posterior que esconda o defeito. Exigir ausência de `RC SEM COLHER`. Tirar a marca deve fazê-lo reaparecer. Exercitar `superado`, recibo de aval, `SEM PROXIMA`, repetição de `colher_rc` e RC refeito com mesmo caminho e hora em outro dia. Erro de leitura da pasta deve aparecer como erro de evidência. [bin/rc_sem_colher.py:487–544] [bin/rc_sem_colher.py:576–601] [bin/colher_rc.py:96–133]
   - **Despacho e B3.** Despacho válido só no dia anterior mantém o resultado. Obra ou causa errada continua negada. Resposta B3 elegível movida mantém o resultado e resposta já fotografada, consumida ou anterior à reprovação continua sem soltar. [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:4034–4066]
   - **Prova, registro, data e publicação.** Ato novo sem `PROVA` só num dia movido precisa morder no Stop, no índice e na publicação. O par íntegro precisa passar. Pedido da Fatia 2 só no histórico passa, e os mesmos tokens em seção alheia falham. Título futuro só no dia movido continua sendo acusado pela dat

[truncado em 20000 de 21475 caracteres]

## 12/12 13:04 · sessao 01a5e7edb38a · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code valida RED, mutantes e suíte da cópia e encaminha ao opus | onde: app/docs/LEIS.md:147

Implementei a c28 nos seis arquivos autorizados. Com dia explícito, o juiz soma as pausas daquele dia, inclusive na virada. Fixo sem pausa vale zero e modo duração lê `intervalo_duracao_min`. A guarda usa esse juiz e mede a jornada bruta pelas pontas de `marcos_do_dia`. Julga os dias trabalháveis e inclui `Padrão` uma vez quando usado. Em 12x36 e 24x48, considera que qualquer dia da semana pode receber um plantão. `app/ponto/juiz_batida.py:136` · `app/escala/models.py:599`

O quadro exibe o cadastro semanal ilegível como erro do tipo. A dispensa por `intervalo_indenizavel` continua restrita ao piso de 60, com o corte `INTERVALO-ABAIXO-SIMPLES-1112-1615` citado na guarda. As fixtures da c14 ficaram nos valores da base da volta. `app/escala/models.py:584` · `app/escala/models.py:610` · `app/relatorios/pendencias.py:143` · `app/escala/tests/test_hpd_art71.py:23` · `app/escala/tests/test_intervalo_modo_hpd.py:19` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:16`

### Leitores com dia

- **Guarda de `TipoEscala`** é a única chamada de produção que agora passa dia ao juiz público. Na segunda fixa do teste, ela recebe 15 min do HPD, o save recusa e o quadro exibe `Seg, 15, 60`. `app/escala/models.py:633` · `app/escala/tests/test_hpd_art71.py:28` · `app/escala/tests/test_hpd_art71.py:38`
- **`periodos_do_dia`, no DNA livre**, passa `celula.data` à leitura histórica do template, extraída do corpo da base. O teste mantém 90 min na sexta e 60 min no sábado, mesmo com HPD de 15 min no sábado. A chamada pública sem dia também usa esse corpo histórico, com a mesma consulta, valor e fonte. `app/ponto/juiz_batida.py:143` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231`

A sonda em memória passou nos **33 casos** com a cura. Contra a base, a matriz datada falhou nas respostas esperadas e a regressão sem dia passou. A sonda usou os corpos do código com substitutos para Django e persistência. A suíte Django da cópia, a certificação do Code, o opus final e o efeito em produção ficam **[nao verificado]**. O Python local falhou ao importar `django.core`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `app/manage.py:10` · `app/docs/LEIS.md:147`

### Mutantes

Os quatro patches passaram em `git apply --check` na raiz da cópia. Cada um derrubou os testes indicados na sonda em memória. `app/ponto/juiz_batida.py:151` · `app/escala/models.py:599` · `app/escala/models.py:633`

**1. Aceitar a lista datada só quando há mais de um par.** Morre `test_save_recusa_override_de_9h_com_15min_de_pausa`. A segunda volta a receber 60 min e o save deixa de levantar `ValidationError`. O RED contra a base aparece no teste direto do juiz, pois a guarda antiga já recusava esse caso com a própria conta. `app/escala/tests/test_hpd_art71.py:28` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -151,6 +151,8 @@
     pausas = tipo_escala.pausas_do_dia(dia) or ()
     total = sum(((fim.hour * 60 + fim.minute) - (inicio.hour * 60 + inicio.minute)) % 1440
                 for inicio, fim in pausas)
+    if len(pausas) <= 1:
+        return _intervalo_do_template(tipo_escala, dia)
     if total:
         return total, 'janela declarada'
     return 0, 'sem intervalo declarado'
```

**2. Omitir o dia na guarda.** Morre `test_guarda_julga_a_segunda_em_dois_weekdays_do_relogio`. Com o relógio na segunda, o quadro mostra `Seg, 30, 60` e um `Padrão` indevido. Na quinta, a linha some. `app/escala/tests/test_hpd_art71.py:118`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -630,7 +630,7 @@
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(self)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**3. Julgar todos os HPDs e sempre incluir `Padrão`.** Morrem `test_save_personalizada_usa_duracao_ou_janela_do_hpd`, pela recusa indevida do padrão de 13 h, e `test_guarda_valida_a_forma_e_so_julga_o_piso_do_hpd_trabalhavel`, pela ocorrência indevida na folga de terça. `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:132`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -597,40 +597,31 @@
             raise ValidationError(mensagem)
 
     def _intervalos_para_validar(self, incluir_padrao):
-        from django.core.exceptions import ValidationError
+        from copy import copy
         from ponto.juiz_batida import intervalo_cadastrado
 
         self._validar_forma_horarios_por_dia()
         segunda = datetime.date(2026, 12, 7)
         datas = []
-        data_padrao = None
         for dia in range(7):
             data = segunda + datetime.timedelta(days=dia)
-            try:
-                trabalha = self.eh_dia_trabalho(data)
-            except ValueError as erro:
-                raise ValidationError(
-                    'Escala semanal: dias_trabalho_semana inválido (%r). Use 0=Seg..6=Dom.'
-                    % self.dias_trabalho_semana
-                ) from erro
-            # Em 12x36/24x48 a fase é do vínculo. Qualquer weekday pode receber um plantão.
-            if trabalha is False or (trabalha is None and self.tipo_ciclo not in self.CICLICOS):
-                continue
             if self._override_do_dia(data):
                 datas.append((str(dia), data))
-            elif incluir_padrao and data_padrao is None:
-                data_padrao = data
-        if data_padrao is not None:
-            datas.append((None, data_padrao))
+        if incluir_padrao:
+            datas.append((None, segunda))
 
         for dia, data in datas:
-            hi, hf, _, _ = self.marcos_do_dia(data)
+            tipo = self
+            if dia is None:
+                tipo = copy(self)
+                tipo.horarios_por_dia = None
+            hi, hf, _, _ = tipo.marcos_do_dia(data)
             if not (hi and hf):
                 continue
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(tipo, data)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**4. Herdar a janela escalar quando o override fixo fica vazio.** Morre `test_save_fixo_sem_pausa_aceita_4h_e_recusa_5h_mesmo_se_indenizavel`. O turno de 5 h herda 60 min e passa indevidamente no save. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:75`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -153,6 +153,8 @@
                 for inicio, fim in pausas)
     if total:
         return total, 'janela declarada'
+    if not pausas:
+        return _intervalo_do_template(tipo_escala, dia)
     return 0, 'sem intervalo declarado'
 
 
```

## 12/12 13:00 · sessao a53ca349b0a8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir se a origem comum esgotada deve impedir a entrega da mesma foto | onde: app/chamados/reconciliador.py:1824

### 1. Quando a absolvição é síncrona

**Há um corte para a batida que acende todos os marcos da cobrança.** O **O261-E-F1-LAMPADA-COBRADO** manda `lavrar → E2 → reconciliar` no próprio julgamento. O teste `F1EventoLampadaTest.test_RED_evento_marcos_acendem_e_o_chamado_fecha_sem_terminal_com_viva` cita esse corte e exige que `registrar_batida` já devolva o chamado fechado, sem escrita terminal com pergunta viva. O teste verifica a vitalidade pelo C6. A asserção literal de `celula_absolveu` no retorno da batida está no teste da batida aprovada, antes de `validar_pergunta`. `app/docs/PROMPTS.md:1691` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:434` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:486` · `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283`

**Para toda lavra comum, nenhuma regra localizada fixa os dois efeitos no mesmo ato.** A O261 e a LEI-AKITA 2 fixam a autoridade e a precedência da célula. O teste `test_MORDE_a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` cita essa lei e chama o reconciliador depois de montar a célula já lavrada. O selo do item 6c também chama o retratador separadamente. Já o selo JUIZ-VARREDURA-3 cita a seção 4a e o O-OUTBOX e exige `celula_absolveu` depois do consumo. Assim, o “na hora” da 4a tem um caso síncrono explícito e um caminho pelo consumidor igualmente explícito. `app/docs/PROMPTS.md:1184` · `app/docs/LEIS.md:60` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11` · `app/chamados/tests/test_o261_lavra_le_a_lampada.py:172` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:1` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:68` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:3` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158`

### 2. O que a lei exige do diagnóstico

**Nenhuma lei localizada exige identificar a origem esgotada da lavra comum no erro do evento seguinte ou submetê-la à unidade.** O O-OUTBOX exige o `INSERT` no mesmo `atomic` da lavra e consumo idempotente. A L-060 exige vigia e alarme, e a L-061 manda o consumidor ler a célula. A exigência específica vem do **item 1 da c84**. Seu RED vai além de visibilidade. Ele exige que o evento seguinte da mesma foto fique pendente, receba `origem=<pk> esgotada` e deixe o chamado aberto. O C20 cita 4a e O-OUTBOX, mas verifica o fecho após `_consumir()`. O `True` literal é a asserção acrescentada no diff da c84. `app/docs/CORTES.md:491` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/chamados/tests/test_c20_juiz3_outbox.py:3` · `app/chamados/tests/test_c20_juiz3_outbox.py:286`

### 3. Menor desenho

**Para reação síncrona e visibilidade operacional, os dados atuais bastam.** Restaurar `publicacao=frota is not None or em_unidade` na porta e usar `filtro_evento_morto()` para o diagnóstico da fila. O comando já mostra o total. Se precisar identificar a linha, o mesmo comando pode mostrar ID, célula, dia e erro como **evento esgotado**. A admissão e a retenção causal da fila seguem lendo `True`. Ampliar esse filtro de retenção para todo evento da mesma foto daria poder de veto também aos despertares do recompute e das perguntas. `app/ponto/portas/celula.py:1332` · `app/chamados/reconciliador.py:88` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/nucleo.py:97` · `app/chamados/models.py:3897`

**Para preservar também o veto causal da c84, os valores já gravados são insuficientes.** A lavra comum e a frota padrão podem gravar o mesmo JSON para a mesma foto, com `True`, `estrito=False` e `despachar=True`. O hash identifica a foto, e `origem_lavra` só aparece num pedido financeiro derivado. Liberar todo `True` fora da unidade alcançaria a frota e poderia encaminhar o efeito à entrega financeira que exige unidade. `app/escala/models.py:1872` · `app/ponto/portas/celula.py:135` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1225` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:127`

Se o veto causal for escolhido, o menor desenho exato **para eventos novos** é um terceiro valor na chave existente `politica_lavra.publicacao`. A porta já conhece `frota` e `em_unidade` ao escrever. Fora da unidade, `_origens_da_celula` leria só `True`. Dentro dela, a admissão e o diagnóstico do lote leriam `True` e o valor da lavra comum. `_vinculo_da_lavra` passaria a aceitar o novo valor. O custo é alterar o contrato do JSON, conferir a passagem das origens para o efeito financeiro e tratar conservadoramente os `True` antigos, cuja proveniência é ambígua. `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:127` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

### 4. Desfazer só o item 1

Perde-se o nexo `origem=<pk> esgotada` no próximo evento da mesma foto e o veto que impedia esse evento de produzir efeitos. A origem continua gravada com seu erro próprio, entra no contador de mortos e pode disparar o alarme. A publicação de frota mantém a retenção já coberta por teste. Essa redução abandona a exigência local da c84 e é compatível com o contrato escrito do O-OUTBOX. Frequência, pessoas afetadas e efeito no gravado em produção **[nao verificado]**. `app/ponto/portas/celula.py:1321` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/reconciliar_chamados.py:130` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571` · `app/docs/CORTES.md:502`

### 5. Veredito

**LACUNA REAL** sobre dar à origem comum esgotada poder de veto sobre a mesma foto. A **O261, a 4a e o Teto Temporal** fixam quem decide, a ordem no caso da batida e quando o fato está apto. O **O-OUTBOX** fixa a gravação e a entrega do evento. O **E4B-RECALCULO-FORA-DA-TRAVA**, substituído pelo **PACOTE-0612-1205**, trata do recálculo da regeneração. O desenho da **FOLHA** fixa guarda de competência e horizonte. **MENOS E MAIS** orienta o escopo, e a **L-117** disciplina a decisão em aberto. Nenhum deles prescreve esse veto. `app/docs/PROMPTS.md:1184` · `app/docs/PROMPTS.md:1691` · `.claude/skills/ponto-e-escala/SKILL.md:12` · `app/docs/CORTES.md:502` · `app/docs/PROMPTS.md:3572` · `app/docs/PROMPTS.md:3574` · `app/docs/PROMPTS.md:3630` · `app/docs/BACKLOG.md:2589` · `app/docs/CORTES.md:628` · `app/docs/LEIS.md:138`

- **Visibilidade pela fila.** Desfazer o item 1 é a menor opção. O custo é perder o diagnóstico causal e a retenção específica da lavra comum. `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824`
- **Visibilidade com retenção causal.** Distinguir as novas lavras comuns na chave existente preserva o veto no consumo e permite a reação síncrona fora dele. O custo é revisar os leitores do JSON e conviver com a ambiguidade dos eventos antigos. `app/ponto/portas/celula.py:1184` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

Execução da suíte e comportamento das opções no ORM **[nao verificado]**. [nao verificado]

_12737 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
