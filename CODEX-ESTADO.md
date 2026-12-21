# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 10:03** · publicado em **21/12/2026 10:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 10:03 · sessao 692ea0687fa6 · - · - · origem=Ronald (tmux)

### Reconciliação nominal das 35 fichas

P0 registrou 4.344 candidatos, 1.031 faces b e 124 fichas relativas a dinheiro, com 51 recálculos em 34 fichas. HL31 completa as 35. A lista nominal foi conferida na P2, mas seu conteúdo integral nesta cópia permanece [nao verificado]. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`; `app/docs/RELATO.md:4293,4302,4321,3736`.

| Ficha | Evidência anterior | Reconciliação |
|---|---|---|
| FE05 | Violação registrada na P3. `app/docs/RELATO.md:1068` | Conferência atual pelo agente principal |
| HL31 | Divergência CSV/gaveta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:51-52` | Conferência atual pelo agente principal |
| FE07 | Coordenada deslocada, registrada na P2. `app/docs/RELATO.md:3736` | Lacuna de pergunta, função e coordenada atual [nao verificado] |
| NK28 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| CO45 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| 30 posições restantes | Lote nominal de 35 registrado em `app/docs/RELATO.md:3736` | Identidades e situação individual [nao verificado] |

NE2 aparece expressamente no corte vigente. Seu vínculo com qualquer posição das 35 permanece [nao verificado]. `app/docs/CORTES.md:918`.

### Evolução registrada da P3

- P3a registrou 101/103 perguntas classificadas, 26 arestas e três passivos, FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060`.
- P3d registrou 175 arestas, zero ciclos e uma aresta proibida no passivo, após seguir auxiliares. `app/docs/RELATO.md:1750`.
- JP4 ainda consta em volta. `app/docs/RELATO.md:3,1326`.

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta e condição | Prova e destino |
|---|---|---|---|---|---|---|---|
| D4 | Qual o status do dia? | 2, composição | Status lavrado, encerramento, turno, natureza A2 | `lavrar_veredito` | Calendário, espelho, painel e API | 2→0/1/2, conforme pergunta inteira ou composição distinta | `app/ponto/status_dia.py:17-25,219,272,282-299,308,324-325`; `app/ponto/turnos.py:3358-3378`; `app/core/juizes.py:203-207,888,910`; `app/core/services/painel_op.py:308`; `app/api/views.py:1467`. Identidade com alguma das 35 e aresta exata do passivo [nao verificado]. Incorporar após P3. |

O mapa disponível registra autoridades por pergunta. `app/docs/MAPA-JUIZES.md:1,58`. Correspondência nominal com o inventário externo P0/P2 [nao verificado]. O fechamento das quatro camadas permanece condicionado à reconciliação e à extração dos achados da P3 pelo corte vigente. `app/docs/CORTES.md:918-920`.

## 21/12 10:02 · sessao f385bcaf5f87 · - · - · origem=Ronald (tmux)

O contrato do registro está estabelecido em `app/docs/CORTES.md:769` e `app/docs/RELATO.md:13433,13443-13447`. Sua implementação a16, esquema e API permanecem **[nao verificado]** na cópia.

Desde a leitura anterior, houve redesenho para retirar o registro do caminho do executor, preservando o RC e acrescentando garantias de identidade do recibo, posse da trava da sombra e árvore executada. `app/docs/RELATO.md:3717,1787,1800-1815`.

Pontos de integração comprovados:

- Executor e RC bruto: `bin/codex_admissao.py:148-176,288-306`.
- Motivo, recibo e trilha legados: `bin/codex_pergunta.sh:522-535,569-599,874-890`.
- Veredito da volta: `bin/volta_intermediaria.sh:68-109`.
- Julgamento dos selos: `bin/suite_impacto_host.sh:16-67`.
- Porta e posse da trava da sombra: `bin/sombra.sh:571-596,618-628` e `bin/sombra_trava.sh:21-39`.

O despacho futuro depende do registro terminado com veredito único, causa e evidência. RC bruto sem decisão da porta nunca fornece verde. Falha do registro preserva o RC original e conta como descoberta. `app/docs/CORTES.md:769`; `app/docs/RELATO.md:13433,13443-13447`.

A a16c foi documentada em espera de julgamento e retomada da volta. Pouso e resultado final **[nao verificado]**. `app/docs/RELATO.md:1251,1364,2170-2172`.

## 21/12 10:02 · sessao 8a7a55e32058 · - · - · origem=Ronald (tmux)

- Juiz das obras estacionadas: `bin/hook_stop_fila1.py:1732-1777`. Consome RELATO e universo de obras andáveis, retorna travas `!` e `lei` por ID inteiro. O mapa vazio também significa leitura ausente. O orquestrador deverá preservar essa distinção.
- Juízes existentes: prova de espera e censo (`bin/hook_stop_fila1.py:867-907,965-1020`), B3 (`bin/hook_stop_fila1.py:1687-1725`, `bin/commit_msg.sh:31-51`), B4 e orçamento (`bin/hook_stop_fila1.py:1871-1892`), pétrea e vagas (`bin/codex_pergunta.sh:322-358,618-623,729,745-770`).
- Despacho remoto: ID aceito permanece válido mesmo com RC SSH adverso. A coleta exige recibo do mesmo job, SHA e evidência consistente. RED de retomada deverá demonstrar ausência de novo pedido após aceite. `bin/suite.sh:669-678,688-748`.
- Bateria antecipada: `bin/suite.sh:269-274` executa seleção e bateria antes da trava da suite em `:888-896`. A volta final possui caminho semelhante em `bin/volta_intermediaria.sh:74-82`. RED pertence ao isolamento da volta, exigindo exclusividade desde o primeiro selo de host. O histórico registra bateria fora da vez e espera segurando trava em `app/docs/RELATO.md:1332-1340`.
- RC: o executor preserva o RC do processo por arquivo temporário e espera integral. `bin/suite.sh:907-943`. RC remoto 3/75 pode ser traduzido para 1. `bin/suite.sh:391`. Causa e evidência devem acompanhar o RC bruto.
- Dependência: a cópia mantém `flock -w` em `bin/trava_teste.sh:35-42`; o comboio com t3 está registrado em `app/docs/RELATO.md:1355`. Pouso atual e conjunto efetivo de arquivos em conflito [nao verificado].

Nenhuma pergunta de lei nova identificada nesses trechos. Estado de produção e execução dos REDs [nao verificado].

## 21/12 10:02 · sessao a3d1a34ebce4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

## Handback — VOLTA 3, BLOQUEADA

**BASE / HEAD:** `93dbb012052292daed8153787a307b055886691f`. SHA final do wrapper [nao verificado].

A cura B1 foi construída e passou em memória pela porta de produção da grade. Porém, a testemunha da PK 72 revelou uma contradição entre D7 e uma asserção existente protegida por D3. (`app/escala/utils.py:1961-1990`, `app/escala/tests/test_razao_sobra_fonte.py:86-162`)

### 1. B1 — RED e cura

As sobras alinhadas e livres agora consultam o mesmo mapa julgado por identidade para determinar a linha de publicação. (`app/escala/utils.py:1965-1990`)

Comando reproduzível em memória, executando a porta real `grade_espelho_janela` com a alimentação da fixture. (`app/escala/tests/test_razao_sobra_fonte.py:243-276`)

```bash
BASE=1 PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import datetime as dt
import os
import subprocess
import unittest
from types import SimpleNamespace
from chamados.tests.e4_catracas import FONTES_MUTADAS
from ponto.tests.dia_batida_c1_apoio import arvore, executar

if os.environ.get('BASE'):
    FONTES_MUTADAS['escala/utils.py'] = subprocess.check_output(
        ['git', 'show',
         '93dbb012052292daed8153787a307b055886691f:app/escala/utils.py'],
        text=True)

arquivo = 'escala/tests/test_razao_sobra_fonte.py'
ns = {'dt': dt, 'SimpleNamespace': SimpleNamespace,
      'MemoryTestCase': unittest.TestCase}
executar(arquivo, [no for no in arvore(arquivo).body
                  if getattr(no, 'name', '') == 'DiaDaSobraTest'], ns)
suite = unittest.TestSuite([ [nao verificado]
    ns['DiaDaSobraTest'](
        'test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado')
])
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

**RED na base**, avulso e em lote. (`app/escala/tests/test_razao_sobra_fonte.py:119`)

```text
AssertionError: Lists differ: [] != ['07:20']
Ran 1 test
FAILED (failures=2)
```

**Verde na cura**, mesmo comando sem `BASE=1`. (`app/escala/tests/test_razao_sobra_fonte.py:86-125`)

```text
Ran 1 test in 0.398s
OK
```

O mutante específico desse RED restaura a publicação das sobras alinhadas pela data do envelope, conforme a implementação da base.

### 2. Bloqueio comprovado — PK 72

O julgamento real da fixture existente respondeu:

| Dia julgado | PKs | Estado |
|---|---|---|
| 20/11 | 71 | Aberto |
| 21/11 | 72, 73 | Fechado |

A segunda jornada tem duração de 88 segundos. O piso vigente para recusar o par é de 60 segundos. (`app/ponto/turnos.py:106-138`, `app/ponto/management/commands/detectar_par_relampago.py:13`)

Acrescentei a comparação pedida entre o dia julgado da PK 72 e sua publicação. Na base ela resultou em duas falhas. (`app/escala/tests/test_razao_sobra_fonte.py:156`)

```text
AssertionError: Lists differ: ['2026-11-20'] != ['2026-11-21']
```

Na cura, essa comparação passa e a asserção antiga falha. (`app/escala/tests/test_razao_sobra_fonte.py:158`)

```text
AssertionError: Lists differ: ['06:54'] != []
```

**D7 exige 21/11, enquanto C3 exige 20/11.** A asserção antiga foi preservada conforme D3. A resolução dessa divergência exige um corte.

### 3. B2 — patches isolados

Os três patches abaixo foram gerados contra o conteúdo final da cópia. Execução dos mutantes reservada ao recorte da sessão [nao verificado].

**M_disputa** — restaura as datas civis como critério da cobrança.

Testemunha indicada para matá-lo: `DiaDaCobrancaTest.test_entrada_atrasada_e_saida_na_madrugada_resolvem_so_o_plantao`. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -801,6 +801,7 @@
     # o par E22:00 -> S00:30(almoco) como "cross-meia-noite resolvido" num
     # noturno SEM saida real ⇒ chamado_orfao_e_regularizavel devolvia False e
     # o orfao legitimo nunca virava pergunta de regularizacao.
+    from django.utils import timezone as _tz
     from ponto.turnos import _limites_civis_do_turno_aberto, turnos_do_colab
     turnos = turnos_do_colab(colaborador, dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
     if saida_sem_entrada:
@@ -816,8 +817,9 @@
             continue
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
-        if t.cross_meianoite and (t.data_turno == dref
-                                 or (saida_sem_entrada and inicio <= t.saida.timestamp < fim)):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if de != ds and dref in (de, ds):
             return True
     return False
 
```

**M_sobra** — restaura a escolha civil da linha.

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, especialmente as PKs 51 e 53. (`app/escala/tests/test_razao_sobra_fonte.py:164-220`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1965,15 +1965,9 @@
     _idx_por_data = {ref - datetime.timedelta(days=_i): _i for _i in range(dias)}
     _sobras = [(loc, True) for loc in _sobras_alinhadas]
     _sobras.extend((loc, False) for loc, ocupado in zip(locs, consumed) if not ocupado)
-    _dias_das_marcas = {}
-    if _sobras:
-        from ponto.turnos import dia_das_batidas
-
-        _dias_das_marcas = dia_das_batidas(colab, _ini_al, ref, batidas_apresentadas=[loc[3] for loc, _ in _sobras],
-                                         dias_julgados=_dias_julgados)
     _sobras_por_linha = {d: [] for d in _idx_por_data}
     for _loc, _alinhada in _sobras:
-        _dia_sobra = _dias_das_marcas[identidade_batida(_loc[3])]
+        _dia_sobra = _loc[0].date()
         _idx = _idx_por_data.get(_dia_sobra)
         if _idx is None:
             continue
```

**M_reconc** — restaura a procura da linha da sobra pela posição da ponta e pela virada, substituindo a procura por identidade.

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`. O subcaso E21h/S08h monta somente D, com saída fora do envelope. O mutante procurará a saída em D+1, que está fora da janela, deixando a ponta apagada. (`app/escala/tests/test_razao_sobra_fonte.py:222-241`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -2100,7 +2100,6 @@
     # cai no `tipo`. Convergente, nao oscilante: selo `test_a_ata_CURADA_mantem_o_par_fechado`.
     # ------------------------------------------------------------------
     from ponto.motor_calculo_v2 import MotorBase as _MB_rec
-    _linha_da_sobra = {identidade_batida(loc[3]): d for d, sobras in _sobras_por_linha.items() for loc in sobras}
     for _t in _turnos_juiz:
         # (a) o turno esta FECHADO pelo JUIZ, com as duas bordas.
         if _t.aberto or _t.entrada is None or _t.saida is None or _t.data_turno is None:
@@ -2112,6 +2111,9 @@
         if _ixt is None or len(_ptas) < 2:
             continue
         _cl_t = dias_out[_ixt].get('celulas') or []
+        _ix_s = _ixt
+        if getattr(_t, 'cross_meianoite', False):
+            _ix_s = _idx_por_data.get(_t.data_turno + datetime.timedelta(days=1))
         _abs_t = _abs_por_data.get(_t.data_turno) or []
         _bordas = [(_ptas[0], _t.entrada), (_ptas[-1], _t.saida)]
         # (d) CADASTRO QUE NAO DESCREVE O DIA FICA EXATAMENTE COMO ESTA -- L-084, as DUAS pontas a
@@ -2134,9 +2136,8 @@
             _inst_t = timezone.localtime(_batida_t.timestamp)
             if _slot_t >= len(_cl_t):
                 continue
+            _ix_orf = _ixt if _i_borda == 0 else _ix_s
             _id_t = identidade_batida(_batida_t)
-            _dia_orf = _linha_da_sobra.get(_id_t)
-            _ix_orf = _idx_por_data.get(_dia_orf)
             if _ix_orf is None or not dias_out[_ix_orf]['orfas']:
                 continue
             # (b) a celula da ponta esta MISSING -- celula com batida real fica INTACTA.
@@ -2146,6 +2147,7 @@
             # (c) a borda esta DECLARADA orfa daquele dia -- so se move o que a grade jogou fora;
             # nunca se fabrica batida (`ponto/registro_batida.py` segue o chokepoint unico).
             _hhmm_t = _inst_t.strftime('%H:%M')
+            _dia_orf = _t.data_turno + datetime.timedelta(days=_ixt - _ix_orf)
             _lista_orf = _sobras_por_linha[_dia_orf]
             _ocorrencia = next((loc for loc in _lista_orf if identidade_batida(loc[3]) == _id_t), None)
             if _ocorrencia is None:
```

### 4. Placar local

| Recorte executado | Resultado |
|---|---|
| B1 | 1 verde (`app/escala/tests/test_razao_sobra_fonte.py:86`) |
| C3 | 2 falhas de subcaso pela PK 72 (`app/escala/tests/test_razao_sobra_fonte.py:158`) |
| Reivindicação e reconciliação | Verde (`app/escala/tests/test_razao_sobra_fonte.py:164`) |
| C1 | 10 verdes (`app/escala/tests/test_dia_batida_c1.py:18`) |
| Disputa e vigia em memória | 4 verdes (`app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/ponto/tests/test_vigia_pareador_celula.py:17`) |
| Catraca de datas | 11 verdes (`app/ponto/tests/test_contract_no_batida_date.py:426`) |
| Catraca de derivações | 43 verdes (`app/core/tests/test_medida_turno_do_par.py:465`) |

As catracas conservaram seus registros. O recorte da grade também retornou `([], [])` na comparação de sítios registrados. (`app/ponto/tests/test_contract_no_batida_date.py:228-239`, `app/core/tests/test_medida_turno_do_par.py:133-134`)

A execução integral dos módulos Django ficou [nao verificado]. A tentativa retornou `ModuleNotFoundError: No module named 'django.test'`. Ruff retornou `No module named ruff` e permanece [nao verificado].

### 5. Censo e linha para o commit [nao verificado]

- Escritor da autoridade por identidade — `app/ponto/turnos.py:3116-3133`.
- Leitores da sobra na grade e cobertura parcial — `app/escala/utils.py:1053-1058,1372-1374,2003-2006`.
- Lavra — `app/ponto/services/cartorio.py:1629,2206`.
- Campos diários do fechamento — `app/ponto/services/dia_pago.py:399-428`.

```text
LEI-AKITA: origem=escala/utils.py::montar_grade_prevista_periodo_por_turno, testemunha=ponto/turnos.py::dia_das_batidas, RED=test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado, quem-mais-le=grade/cobertura parcial/cartorio/dia_pago, juizes novos=0, padrao=Single Source of Truth
```

Padrão registrado em `app/docs/GLOSSARIO.md:11`.

**Conclusão:** B1 demonstrado, B2 entregue para execução isolada. A volta permanece bloqueada pela incompatibilidade comprovada entre D7 e a testemunha C3 da PK 72. (`app/escala/tests/test_razao_sobra_fonte.py:151-161`)

## 21/12 10:02 · sessao a321bd184a36 · - · - · origem=Ronald (tmux)

**ACORDA e RC SEM COLHER**

- ACORDA recebe plano publicado pela porta do construtor, valida SHA e caminhos, encontra o primeiro passo pendente e encadeia operações mecânicas autorizadas. `bin/acorda.py:12-14,44-105`.
- Admissão reutiliza dial da main, titular da lease e porta pétrea. A passagem serializa despachos e grava `SHA_PLANO`, `RESERVADO` e `LANCADO` com sincronização em disco. `bin/acorda.py:109-113,116-192,215-245`.
- RC SEM COLHER consulta planos, trilha, recibos, RELATO, BACKLOG e processos. A identidade atual depende de caminho e mtime, com janela de 24 horas e pendência de 180 segundos desde a publicação do plano. `bin/rc_sem_colher.py:76-86,229-276,287-410,465-501,874-926`.

**RED para a próxima etapa**

| Caso | Exigência e evidência |
|---|---|
| Duplicação | Queda depois de entregar GO, antes de LANCADO, seguida de republicação após expirar a reserva. Recuperar a identidade do executor sem repetir o despacho. `bin/acorda.py:195-212,242-245`; `bin/rc_sem_colher.py:358-369,399-404`. |
| Causa ausente | RC sem veredito durável e causa comprovada deve chegar à sessão. A seleção atual lê o primeiro token do RC. `bin/acorda.py:81-105`; `bin/rc_sem_colher.py:487-501`. |
| RC órfão | Recibo preexistente sem identidade válida não autoriza salto na cadeia. `bin/acorda.py:98-105`. |
| Retomada | Conservar tentativas distintas mesmo com caminhos iguais. Hoje o histórico bloqueia caminhos independentemente do mtime, enquanto a colheita reconhece recibos mais novos. `bin/rc_sem_colher.py:365-368,386-398`. |
| Vaga disponível | Consultar admissão existente e despachar o passo elegível, inclusive após envelhecer o plano. Hoje o plano acima de 180 segundos retorna à sessão. `bin/acorda.py:233-245`; `bin/rc_sem_colher.py:399-404`. |

Selos existentes cobrem concorrência entre duas passagens, queda imediatamente antes do GO, encadeamento e devolução à sessão. `bin/tests/test_acorda.sh:155-162,217-270,723-811`. Há cobertura de RC refeito, trilha incompleta, pendência vencida e falha anterior a sucesso consumido. `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`. Execução dos selos e ocorrência em produção [nao verificado].

## 21/12 10:00 · sessao 290a63367f2a · LOTE-CONHECE-A-IRMA · construtor · origem=Code

RESUMO: achado | proximo: rodar RED HTTP, ruff e recorte na sessao | onde: app/chamados/tests/test_fila_validar_lote.py:525

**B1 — cura construída na cópia.** A identidade compartilhada passa a exigir tipos complementares quando informados. O lote consulta o tipo físico atual da batida e o tipo do slot fornecido pelo próprio materializador. (`app/chamados/services/materializacao.py:140–150,250`, `app/chamados/services/validacao.py:1389`)

### RED e mutante

| Execução em memória | Resultado |
|---|---|
| Base `f008a7439` | 5 testes, 3 falhas |
| Cura | 5 testes, OK | [nao verificado]
| Mutante | 5 testes, 3 falhas | [nao verificado]

As testemunhas estão em `app/chamados/tests/test_fila_validar_lote.py:78,115,139`. A prova em memória executa os corpos reais da view, do flip e do lote, com persistência simulada.

Saída do RED pela porta em memória:

```text
AssertionError: Expected 'mock' to not have been called.
Called 1 times.
Ran 5 tests
FAILED (failures=3)
```

**Mutante para a sessão**, em `app/chamados/services/materializacao.py:150`:

```diff
- and (tipos is None or set(tipos) == {'S', 'E'}))
+ )
```

A reprodução HTTP integral foi escrita antes da cura e exige a preservação do elo no caso 12h45 → 13h. (`app/chamados/tests/test_fila_validar_lote.py:525–547`)

### Pendências de execução

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_fila_validar_lote \
  chamados.tests.test_bug_par_projetado \
  --settings=config.settings.ci
```

Resultado: `ModuleNotFoundError: No module named 'django.core'` (`app/manage.py:11`). RED e verde HTTP integrais [nao verificado].

Ruff indisponível no ambiente. Sintaxe Python dos quatro arquivos e `git diff --check` passaram.

### LEI-AKITA

`LEI-AKITA: origem=app/chamados/services/validacao.py:1389, testemunha=app/chamados/services/materializacao.py:140,250+app/chamados/juizes.py:428, RED=app/chamados/tests/test_fila_validar_lote.py:139,525, quem-mais-le=app/chamados/services/validacao.py:1224,1245,1440+app/chamados/views_cobrar.py:306,371,384+app/core/views_ia.py:140+app/api/views_mensageria.py:560+app/chamados/services/materializacao.py:167,2334, juizes novos=0, padrao=juiz unico`

Escritores conferidos em `app/chamados/services/materializacao.py:1756–1760`, `app/ponto/registro_batida.py:330` e `app/ponto/services/flip_batida.py:46–53`.

**HEAD:** `f008a743986487407bf27feb80de0dab56788511`. Novo SHA pendente da sessão, conforme a proibição expressa de commit pelo construtor.

Perguntas de lei: 0.

## 21/12 10:00 · sessao 2077b56648d7 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: abrir as leituras do orquestrador e do censo das camadas 0 e 3 | onde: app/docs/CORTES.md:776

## 1. Conferência do aval

**Verde para a conduta, com as correções de redação abaixo.** O corte Ronald autoriza a mudança de prioridade e de escopo, respeitados os portões existentes. `CLAUDE.md:207-225`, `app/docs/LEIS.md:140`.

A cópia permite conferir o código e os registros documentais. A leitura direta dos `logs/<OBRA>/PROXIMO.md`, dos laudos e do `RUNNER.md` está **[nao verificado]**, assim como o estado posterior ao último registro do RELATO.

| Ponto | Conferência e redação corrigida |
|---|---|
| Vagas | Duas vagas, conforme `bin/codex_vagas.conf:1` e `app/docs/CORTES.md:811`. O empréstimo temporário é compatível com a exigência de brief fechado e pré-requisito pousado. `.claude/skills/fila-e-dossie/SKILL.md:16-21`. |
| Raias | O marcador ainda contém somente INSTRUMENTO, PRODUTO e PAREI. A raia PRODUTO reproduz a ordem do 0815. Falta inscrever ESPINHA e FABRICA pelo corte novo. `app/docs/BACKLOG.md:9`. |
| Pousos | O pacote de instrumentos pode seguir pelo corte específico, com árvore certificada, bateria, opus final e APROVA-DIFF. `.claude/skills/raias-e-pouso/SKILL.md:41-49`, `CLAUDE.md:301-303`. |
| Ordem da VM | Depois do comboio, PROVA-POR-ENTRADA → runner → PIRAMIDE → VINCULO → PISTA-PESO. Respeitar a volta_a16c e a volta_jp4 que já estavam autorizadas a terminar. `app/docs/RELATO.md:1335,1346`, anexo `x_1_aval.txt`, item (3). |
| Numeração do runner | O mapa escrito anteriormente chama o orquestrador de **etapa 3**. O corte das 10:00 chama-o de etapa 2. Corrigir a redação para identificar a etapa pelo nome e pelo corte RUNNER-ORQUESTRADOR-1812-1345, imediatamente após o registro do job. Reconciliar a numeração no RUNNER.md. `app/docs/CORTES.md:776,799`. |
| Referência do 0930 | O molde vigente é COMBOIO-POUSA-JA-**V2**-1312-1306. A referência da bateria antecipada é `bin/suite.sh:269-274,888`. Ambas as correções já constam de `app/docs/RELATO.md:1339` e `app/docs/PROMPTS.md:3880`. |

A contagem de 10 pousos em 24 horas e sua distribuição por pista permanecem **[nao verificado]**.

### A lei da PIRAMIDE

**Sim. Deve ser marcada RESPONDIDA.**

- `app/docs/RELATO.md:503` contém a abertura antiga da P1, após o fechamento da P0 com 1.031 faces b.
- `app/docs/RELATO.md:90` identifica expressamente a pergunta de camada e registra a resposta pela opção B.
- `app/docs/CORTES.md:379,876-880` contém o corte que autoriza a leitura direta da autoridade do fato, com composição declarada, sem ciclo e sem recálculo.
- A referência `RELATO:499` do aval 0930 está desatualizada. Essa linha contém uma parada do motor, enquanto a entrada antiga da PIRAMIDE está na 503.

Redação corrigida para a linha 503:

> RESPONDIDA por PIRAMIDE-P1-OPCAO-B-1912-1945 (opção B, CORTES.md:379,876). P1 fechada pela camada aberta. Lote da P4 atualizado pelo PIRAMIDE-LOTE-POR-CAMADA-V3-2012-1525.

É necessário o literal `RESPONDIDA por`, pois o juiz de estacionamento exclui as linhas com essa marca. `bin/hook_stop_fila1.py:1744,1762`.

## 2. Estado da FABRICA

| Obra ou fatia | Estado registrado | Próximo passo e dependência |
|---|---|---|
| **Comboio** — SELOS-LENTOS, ENTRADA-DE-OBRA e ESMERIL t3 | cb1 montado às 09:49, commit `1cb984406`. Três laudos finais APROVADO, digest `eca31fcf`. `app/docs/RELATO.md:1355-1357`. | Terminar inteira e host, colher e pousar. Esperado pela PROVA-POR-ENTRADA. Pouso ainda **[nao verificado]**. |
| **PROVA-POR-ENTRADA-2112-0845** | Fatia da ESMERIL construída em `wt-codex-esmeril-da-fabrica-084849`, commit `02c97484d`, sete arquivos, 15 mutantes novos e 168 históricos preservados. `app/docs/RELATO.md:1315,1331`. | Relançar `volta_p1` → `verif_p1` depois do comboio. Ambas foram paradas ainda na fila por corte às 09:28. Depois, junção, inteira, opus final, APROVA-DIFF e pouso. `app/docs/RELATO.md:1335-1338`. |
| **Runner / ESMERIL-DA-FABRICA** | Fatia registro do job, candidata a16c `1dd5b7446`. A a16 redesenhou o registro para sair do caminho do job. A a16c acrescentou a guarda dos três `rmdir`. `app/docs/RELATO.md:1784,1841,2167-2169`. | `volta_a16c` → `verif_a16c` → rito de pouso. A volta anterior caiu por infraestrutura. O orquestrador espera o registro pousar. `app/docs/RELATO.md:1251,1346`, `app/docs/CORTES.md:346,776-778`. |
| **PIRAMIDE-DOS-JUIZES** | P0, P1 e P2 fechadas. P3 construída, jp4 `a032ea33c` recomposta sobre `72b4c4691`. A volta caiu por teto de selo de host e foi relançada. `app/docs/BACKLOG.md:2408`, `app/docs/RELATO.md:679,1326`. | Terminar `volta_jp4`, colher os três verificadores e seguir ao pouso. P4 espera o censo completo por camada. `app/docs/CORTES.md:385,918-921`. |

A `volta_a16c` é, portanto, o teste do **registro do job**. A t3 do comboio trata da trava da VM por chegada. `app/docs/RELATO.md:1784,2169,1355`.

**Quem espera pelo orquestrador:** o residual da ACORDA-FATIA2 e da CUSTO-DE-COORDENACAO, já destinado à ESMERIL. `app/docs/BACKLOG.md:2415,2991`. Depois vêm as etapas de isolamento. `app/docs/CORTES.md:799`.

Nenhuma das quatro frentes acima tem construção nova comprovadamente pronta para ocupar vaga agora. Seus passos imediatos são teste, verificação, pouso ou leitura. `app/docs/RELATO.md:1331,1335,1346,1355-1357`, `app/docs/CORTES.md:778,918`.

## 3. Briefs de LEITURA do item (4)

### A. ESMERIL-DA-FABRICA — orquestrador

**PAPEL** `Codex leitura, somente leitura`.

**Onde está o mapa:** `logs/ESMERIL-DA-FABRICA/mapa_runner/r.md` e `logs/ESMERIL-DA-FABRICA/RUNNER.md`, conforme `app/docs/RELATO.md:13395` e `app/docs/CORTES.md:798-802`. O mapa de sete etapas registrado em CORTES é:

1. Registro do job, fatia a.
2. Registro na pétrea, fatia b.
3. Orquestrador.
4. Isolamento da volta.
5. Isolamento da inteira.
6. Desligamento dos leitores X.
7. Política nos juízes.

`app/docs/CORTES.md:799`. O quadro atual e sua eventual renumeração estão **[nao verificado]**.

Já existe uma leitura dos contratos 3, 4 e 5, em `logs/ESMERIL-DA-FABRICA/contratos_345_1/r.md`. Reaproveitar e atualizar esse trabalho. `app/docs/RELATO.md:3714`.

**DECISOES herdadas**

- Registro durável, declaração imutável, escritor único e veredito escrito uma vez, com causa e evidência. `app/docs/CORTES.md:769`.
- Orquestrador lê o registro, despacha o próximo passo e acorda a sessão quando houver decisão dela. Prioridade anterior ao isolamento. `app/docs/CORTES.md:775-777`.
- Política de pétrea, B3, cota e vagas permanece nos juízes existentes. Construção somente depois do registro pousar. `app/docs/CORTES.md:778`.
- A falha do registro preserva o rc do job. O redesenho a16 retira o registro do caminho do executor. `app/docs/RELATO.md:13442,1784`.
- O caso de bateria antecipada entra como RED do isolamento da volta, conforme anexo `x_2_aval_0930.txt`, item (7).

**Leitores e escritores conhecidos**

| Sítio | Papel a conferir |
|---|---|
| `bin/acorda.py:93-115,195-247` | Escolha do passo, lançamento e escrita da trilha de disparos. |
| `bin/rc_sem_colher.py:465-501` | Leitura de processos vivos e de rc/mtime para reconhecer colheita. |
| `bin/hook_stop_fila1.py:1732-1774` | Juiz das obras estacionadas. |
| `bin/suite.sh:269-274,888` | Portas de execução de teste e bateria. |
| `app/docs/RELATO.md:13440-13444` | Contrato dos chamadores do registro: suite, volta, ACORDA, sombra, selos e entrada executa. |

**Entrega pedida:** mapa dos leitores e escritores, contrato de entrada e saída, transições e casos RED de despacho duplicado, causa ausente, RC órfão, retomada e vaga livre com passo pronto. Fechar dependências de arquivos e perguntas de lei pelo rito do dossiê. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

**PRONTO da construção futura:** comparação nas mesmas janelas dos 276 turnos e 1,208 ponto de cota, com zero passo parado quando há vaga disponível. `app/docs/CORTES.md:777`.

### B. PIRAMIDE-DOS-JUIZES — censo das camadas 0 e 3

**PAPEL** `Codex leitura, somente leitura`.

**Onde está o contrato:** `app/docs/CORTES.md:918-921` manda complementar os achados da guarda com as perguntas e consumidores que ela não cobre. A matriz e o novo lote estão em `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:27-44,61-68`.

**DECISOES herdadas**

- Unidade do censo = pergunta respondida e sua função. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:25`.
- Camada 0 = fato cru. Camada 3 = consumidor. Leitura direta permitida nas condições da matriz. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-11,30-44`.
- Censo inclui recálculos fora dos dois padrões nominais da guarda, inclusive NE2. `app/docs/CORTES.md:918`.
- Reconciliar obrigatoriamente as 35 fichas anteriores, com evidência de permanência, saída ou lacuna. A P4 recebe toda violação comprovada, da base para cima, uma pergunta por vez. `app/docs/CORTES.md:918-921`.

**Leitores e escritores conhecidos para iniciar a leitura**

- Fato `Batida`, autoridade de apuração `batidas_apuraveis` e consumidores de marcação que leem o cru por lei. `app/ponto/models.py:12`, `app/ponto/turnos.py:2992-3024`.
- Fato holerite publicado e composição com competência entregue. `app/folha/export.py:709-741`.
- Juiz `pode_agendar` e o template que reproduz seu predicado. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`.
- CSV de holerites, que aplica igualdade de estado, e filtro universal da gaveta. `app/holerite/views.py:397,434,1070-1079`.

O inventário completo dos escritores de fatos ainda é **[nao verificado]**.

**Entrega pedida:** tabela com ficha, pergunta, camada, fonte, escritor, leitores, aresta, condição da matriz, prova e destino. Contar violações comprovadas nas camadas 0 e 3 e publicar lacunas separadamente. Quando a P3 pousar, incorporar seus achados, deduplicar e fechar os totais das quatro camadas antes da P4. `app/docs/CORTES.md:918-921`.

## 4. Vagas

**A vaga 2 continua emprestada à LOTE agora.**

- Vaga 1: `construtor_ga3`, DIA.
- Vaga 2: `construtor_l2`, LOTE.

Ambas registradas em `app/docs/RELATO.md:1360-1361`.

A próxima candidata prevista para construção na FABRICA é **ESMERIL-DA-FABRICA, orquestrador**, assim que o registro do job pousar e o contrato estiver fechado. Se surgir antes um bloqueio comprovado que exija nova volta de construção da PROVA, do registro ou da P3, a vaga será devolvida à respectiva obra no término da volta l2. `app/docs/CORTES.md:776-778`, `.claude/skills/fila-e-dossie/SKILL.md:16-21`, anexo `x_1_aval.txt`, item (2).

O primeiro brief de construção efetivamente liberado permanece **[nao verificado]**. As duas leituras propostas já podem ser preparadas pelo item (4).

## 5. Miudezas que ficam na fila do pacote

| Registro | Conteúdo elegível |
|---|---|
| BO-ROTULO-GLPI-SELETOR-MORTO | Seletor cuja escolha é ignorada. `app/docs/BACKLOG.md:2736`. |
| BO-ROTULO-REABRIR-RECUSADO / REABRIR-SO-NO-DETALHE | Oferta de ação recusada e coerência dos controles. `app/docs/BACKLOG.md:2737,2858`. |
| BO-ROTULO-FILA-DA-FORMA | Residuais de apresentação e controles. `app/docs/BACKLOG.md:2742`. |
| BO-ROTULO-FILA-DO-VERIF-RF2 | Residuais de comentário, rótulo, SLA, manual e textos crus. A fatia RF2 já pousou. `app/docs/BACKLOG.md:2740`, `app/docs/RELATO.md:1353`. |
| BO-ROTULO-FILA-DO-LAUDO-J1 | Texto duplicado e apresentação de contagens. A rd5b já pousou. `app/docs/RELATO.md:1144`. |
| UI-PILULA-HE-CENTRAL-SALDO | Residuais de exibição, título, competência e área de toque. `app/docs/BACKLOG.md:2298-2299`. |
| UI-FRESCOR-SOME-EMPRESA-SEM-RETRATO | Aviso de ausência de retrato, registrado sem alcance medido. `app/docs/BACKLOG.md:2661`. |
| UI-03-SETA-OFFLINE | Ajuste de navegação. `app/docs/BACKLOG.md:3413`. |
| UI-ESCALA-REQUADRO e UI-ESCALA-REQUADRO-ESPELHO | Requadro, faixa e legenda visual, sujeitos aos portões POS-20 já inscritos. `app/docs/BACKLOG.md:3453-3454`. |
| HJ-068 | Apresentação do fio lateral e histórico. `app/docs/BACKLOG.md:3465`. |
| SAIDA-C58-ROTULO-ESTOQUE-ANTIGO | Correção de texto da medição. `app/docs/BACKLOG.md:3495`. |
| JA12-FILA-DOS-LAUDOS, item 1 | Rótulo «Sem escala». `app/docs/BACKLOG.md:3504`. |
| AVISO-12X36-CLAUSULA-LIGADA | Aviso na origem do cadastro. `app/docs/BACKLOG.md:3388`. |

Há registros mistos que exigem classificação por achado. BO-ROTULO-RF2-FILA-DO-VERIF-I5 inclui abertura de chamado errado, e AVISO-ABONO-FILA-DO-VERIF-G2 inclui lote bloqueado apresentado como sucesso. O enquadramento desses achados na exceção grave do item (5) está **[nao verificado]**. `app/docs/BACKLOG.md:2516,2931`.

O pacote aguarda comboio, DIA grupo (a) e NOTURNO, conforme anexo `x_1_aval.txt`, item (5). A enumeração exaustiva das miudezas ainda vivas nos PROXIMO está **[nao verificado]**.

**Conclusão:** o aval está apto a seguir com as correções de redação apontadas. O despacho imediato da FABRICA é de leitura paralela ao teste, com construção do orquestrador condicionada ao pouso do registro do job. `app/docs/CORTES.md:776-778,918-921`.

## 21/12 09:45 · sessao d47c84f9f383 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 0 | proximo: fechar B1–B3 antes do pouso | onde: app/escala/utils.py:1967-1981

## 1. C2 — confere

O pareamento continua vindo de `turnos_do_colab`. A janela civil identifica a possível saída do chamado legado. O fechamento, as bordas e o dia do turno são lidos do juiz existente. (`app/chamados/services/disputa_emissao.py:804-824`)

- Plantão fechado com ambas as batidas na madrugada resolve a cobrança de D. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)
- Saída genuinamente órfã conserva a cobrança, inclusive quando existe outro plantão fechado na virada. (`app/chamados/services/disputa_emissao.py:810-813`, `app/chamados/tests/test_cross_meianoite_nucleo.py:78-85`)
- O guard legado permanece válido pela regra. A entrada anterior e a saída da madrugada pertencem ao mesmo turno fechado. (`app/chamados/tests/test_guard_cross_meianoite.py:37-42`)

Muda a elegibilidade para perguntas de regularização nos caminhos de emissão de disputa. A quantidade e a identidade dos colaboradores afetados em produção ficam [nao verificado]. (`app/chamados/services/disputa_emissao.py:897-903,1201,1228`)

## 2. C3 — B1, bloqueante

**A reconciliação por identidade está correta. A determinação do dia da sobra ainda tem dois caminhos.**

- Sobra livre lê `dia_das_batidas`. (`app/escala/utils.py:1981`)
- Sobra alinhada recebe o dia da régua, determinado pelo envelope de candidatos. Pode inclusive dispensar completamente a leitura do mapa julgado. (`app/escala/utils.py:665-704,1902,1967-1977`)

Isso deixa aberta uma divergência com D7, que exige conservar o dia respondido pelo juiz para a marca sem reclamante. A autoridade declara expressamente essa regra. (`app/ponto/turnos.py:3033-3036`)

**Contraexemplo para fechar a dúvida:** plantão 19h–07h, E19h/S07h e uma S07h20 marcada como intervalo, na folga seguinte. O pareador pode deixá-la sem reclamante, enquanto o envelope da régua anterior pode consumi-la como sobra de D. A execução desse cenário pela porta de produção fica [nao verificado]. (`app/ponto/turnos.py:1376-1382,3116-3133`, `app/escala/utils.py:665-704`)

A ponta-fim do caso existente fica correta pela guarda do raio de atribuição. A espúria 06:54 permanece na linha do plantão e a saída 06:55 ocupa a ponta. A prova acrescentada, porém, não compara o dia julgado da PK 72 com a linha publicada. (`app/escala/utils.py:1807-1813`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246`, `app/escala/tests/test_razao_sobra_fonte.py:86-118`)

A reconciliação efetivamente melhora. Localiza a ocorrência pela identidade, retira uma única sobra e ocupa a ponta do dia julgado, inclusive quando ambas as bordas acontecem na madrugada. (`app/escala/utils.py:2112-2162,2193-2196`)

**Bloqueio pela dúvida estrutural no próprio recorte**, conforme `CLAUDE.md:162-167`.

## 3. C1 — confere

O fatiamento executa a inicialização real de `_sobras_alinhadas` e alcança toda a conservação antes dos overlays. As asserções existentes de horas, sobra, PK e âncora foram preservadas. (`app/escala/tests/test_dia_batida_c1.py:136-152,242-253`)

## 4. Autoridade e catracas

| Sítio | Veredito |
|---|---|
| Disputa | Lê o turno julgado. `app/chamados/services/disputa_emissao.py:804-824` |
| Grade | Lê o mapa nas sobras livres. Ressalva B1 nas alinhadas. `app/escala/utils.py:1967-1981` |
| Vigia | Lê a ata de `t.data_turno`. `app/ponto/services/vigia_pareador_celula.py:87-101` |
| Mapa por PK | Um escritor em `_dia_das_batidas_puro`, com publicação avulsa e em lote. `app/ponto/turnos.py:1880-1886,3116-3133,3384-3396` |
| Universo apurável | Histórico carregado por `batidas_apuraveis`; cartório também usa essa porta. `app/ponto/turnos.py:3179-3187`, `app/ponto/services/cartorio.py:1384-1388` |

A baixa registrada confere. **J 30 → 27**, sendo 14 no motor e 13 fora dele. Derivações **47 → 46**, B1 **44 → 43**. A ressalva é semântica, conforme B1. (`app/ponto/tests/test_contract_no_batida_date.py:239-340,391-406`, `app/core/tests/test_medida_turno_do_par.py:133-134`)

## 5. Placar e mutantes — B2, bloqueante

O dado fornecido registra controle verde de 356 testes, RED com 14 falhas, RED2 com sete falhas e inteira de **21.163 testes, zero vermelhos, Ruff zero**. Os cinco mutantes aplicados morreram pelas testemunhas esperadas. (`x_4_placar.txt:1-8`, `x_5_volta.txt:1`) [nao verificado]

| Mutante ausente da pista ga2 | RED2 substitui? |
|---|---|
| M_disputa | Parcialmente. Testa a cura do legado, mas falta isolar a restauração do critério civil. `app/chamados/tests/test_cross_meianoite_nucleo.py:59-112` |
| M_sobra | Cobre o sintoma da redistribuição indevida. Falta discriminar diretamente o destino civil da sobra. `app/escala/tests/test_razao_sobra_fonte.py:86-118` |
| M_reconc | Insuficiente. RED2 não registra falha nas provas específicas de reconciliação das duas pontas. `app/escala/tests/test_razao_sobra_fonte.py:180-197`, `x_4_placar.txt:3` |

O construtor informa a morte dos mutantes em memória. A aplicação isolada dos três patches atualizados sobre o hash final fica [nao verificado]. A entrega é obrigatória pelo rito de mão única. (`CLAUDE.md:171-174`)

## 6. Dinheiro e regressões — B3, bloqueante

Existe caminho de impacto na apuração. As sobras alimentam a cobertura parcial e a ata usada pelo pareador, cujo realizado chega à lavra e aos campos diários do fechamento. (`app/escala/utils.py:2012-2065,2202-2226`, `app/ponto/services/cartorio.py:1629,2206`, `app/ponto/services/dia_pago.py:399-428`)

Os casos de 12x36, plantão, madrugada e parcial estão verdes conforme a inteira fornecida. Alterações efetivas de valores, colaboradores afetados e impacto nas competências 10, 11 e 12 ficam [nao verificado]. O DIFF de impacto exigido por D3 permanece pendente. (`app/docs/LEIS.md:159`)

Regressão fora do recorte detectada pela inteira fornecida: **zero**. (`x_5_volta.txt:1`)

**Conclusão:** C1 e C2 conferem. A volta 2 recuperou os cinco vermelhos. O pouso fica condicionado à dúvida de autoridade da sobra alinhada, aos três mutantes atualizados e à medição obrigatória de impacto. (`CLAUDE.md:162-174`) [nao verificado]

## 21/12 09:45 · sessao ddde9707828a · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: fecha | proximo: lista ao DP dos 4 colabs, sem construtor | onde: app/colaboradores/services/vinculo.py:883-893.

## 1. A f4b corrigiu os dois defeitos?

**Sim, ambos.**

- A contagem `sem_batida_apos_carimbo` passou a usar diretamente `relacao_carimbo == "depois"`. Resultado de 214 células em quatro colaboradores. `x_1_roteiro_f4b.md:895-946`, `x_2_corrida_sem_celula.txt:582`. [nao verificado]
- A seleção do ato passou a exigir correspondência com o episódio histórico corrente, respeitando reativações e exigindo uma única trilha qualificada. `x_1_roteiro_f4b.md:350-423`. [nao verificado]

A sonda procurou as chaves no lugar correto. O escritor atual grava `efetivado_em` e `historico_vinculo_id` em `valor_depois`, pelo mesmo modelo e ação consultados pela f4b. `app/colaboradores/services/desligamento.py:260-266`, `app/core/observ.py:137-152`.

**A ausência está no dado estruturado das trilhas observadas.** Exemplos concretos:

| Colab PK | HISTORICO PK | TRILHA PK | Duas chaves |
|---:|---:|---:|---|
| 955 | 2009 | 597832 | Ausentes |
| 393 | 2426 | 790004 | Ausentes |
| 970 | 2386 | 776805 | Ausentes |
| 510 | 2661 | 939659 | Ausentes |
| 41 | 2925 | 1034470 | Ausentes |

Fontes: `x_2_corrida_sem_celula.txt:5-7,80-83,150-153,533-539`.

O caso 651 reforça o diagnóstico. Sete históricos e sete trilhas candidatas, todas sem as duas chaves. Trocar a última candidata por outra continuaria sem identificar o ato estruturado. `x_2_corrida_sem_celula.txt:16-22,86-92`.

Confirmados os totais do x_3, incluindo as 5.091 cronologias indeterminadas. A primeira trilha de edição nula também decorre de a sonda consultar edições somente para células de origem `editada`. Todas estavam registradas como `gerada`. `x_3_celulas_agregadas.txt:6-20`, `x_1_roteiro_f4b.md:803-811`.

## 2. As 214 células

| Colab PK | Empresa PK | Comp. 12/2026 | Comp. 01/2027 | Trabalha | Folga | Total |
|---:|---:|---:|---:|---:|---:|---:|
| 393 | 2 | 30 | 31 | 31 | 30 | 61 |
| 970 | 2 | 30 | 31 | 31 | 30 | 61 |
| 510 | 4 | 30 | 31 | 42 | 19 | 61 |
| 41 | 4 | 0 | 31 | 26 | 5 | 31 |
| **Total** | **2 empresas** | **90** | **124** | **130** | **84** | **214** |

Fonte: `x_2_corrida_sem_celula.txt:574-582`.

Todas as 214 estão:

- Sem batida própria.
- Com competência aberta e `universo_folha=False`.
- Com origem `gerada`.
- Nascidas antes do pouso informado da 2/4. [nao verificado]
- Classificadas em 122 `pos_demissao_cura` e 92 `pos_demissao_dp`.

Fonte: `x_2_corrida_sem_celula.txt:580-582`.

São nascimentos posteriores ao carimbo cadastral e também aos históricos não agendados correspondentes. `gerada_em` é o carimbo de criação da célula. Tanto o gerador quanto o regenerador podem criar uma célula ausente. `app/escala/models.py:1860-1867`, `app/ponto/portas/celula.py:345-357,1467-1473`.

A efetivação estruturada, o instante do commit e o escritor exclusivo desses nascimentos permanecem **[nao verificado]**. [nao verificado]

A explicação cadastral observável é esta:

| Colab PK | Vínculo PK | Demissão | Início do vínculo |
|---:|---:|---|---|
| 393 | 340 | 13/05/2026 | 21/07/2026 |
| 970 | 1444 | 18/10/2026 | 20/10/2026 |
| 510 | 737 | 06/02/2026 | 22/05/2026 |
| 41 | 720 | 12/11/2023 | 21/05/2026 |

Os quatro vínculos estão atualmente ativos, sem fim e cobrindo os 214 dias. A vigência ao nascer permanece [nao verificado]. `x_2_corrida_sem_celula.txt:574-577`.

## 3. ENTRADA-DE-OBRA

- **JÁ FAZ?** Parcialmente. O T4.2 trata os dias posteriores à demissão na leitura. O gerador continua criando pela vigência do vínculo, sem consultar a condição pós-demissão ou a batida própria antes do nascimento. `app/escala/services/leitor_celula.py:39-67,524-528`, `app/ponto/portas/celula.py:1453-1473`.
- **QUANTO AFETA?** Quatro colaboradores e 214 dias no estrato posterior ao carimbo. Zero desses dias em competência atualmente exportada. Valor monetário efetivamente errado [nao verificado]. As 5.091 células representam o estoque posterior à data de demissão, cuja cronologia do ato continua indeterminada. `x_2_corrida_sem_celula.txt:582`, `x_3_celulas_agregadas.txt:2-21`.
- **CABE NA ORIGEM?** Sim. A porta de desligamento recusa encerrar vínculos cujo início seja posterior à demissão, classificando expressamente esses casos como cadastro a resolver. A porta de vínculo também já veta novos vínculos de desligados. `app/colaboradores/services/vinculo.py:120-127,650,693-699,883-893`.

**DECISÃO — fechar a fatia 4/4 sem construtor**, encaminhando os quatro vínculos ao DP. O impacto observado cabe no limite de `CLAUDE.md:233-238`, reforçado por `app/docs/CORTES.md:757,927`.

**LACO.** A terceira corrida ampla não se justifica. Caso seja indispensável aprofundar a cronologia, o conserto mínimo é medir separadamente o nascimento frente ao `HistoricoVinculo.criado_em` não agendado e procurar a ligação estruturada pelo PK do histórico, como faz `app/colaboradores/views.py:320-325`. A efetivação exata permanecerá [nao verificado] enquanto faltar sua evidência original.

A identidade entre o roteiro raspado x_1 e o executável x_4, cujo hash foi informado no cabeçalho de `x_2_corrida_sem_celula.txt:1`, permanece [nao verificado].

## 21/12 09:43 · sessao 056a16861ca0 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: curado | proximo: Code rodar módulo na pista | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5534

**Causa confirmada pela fonte: defeito do teste.** [nao verificado]

- `lavrar()` usa `versao='motor'` por padrão. `app/ponto/services/dia_pago.py:164`
- Cada lavratura constrói novas instâncias e, numa transação, apaga as linhas anteriores e executa `bulk_create()`. A substituição com novo PK faz parte do desenho do escritor. `app/ponto/services/dia_pago.py:377,393-395`
- A chave utilizada na correção corresponde à restrição de unicidade do modelo. `app/ponto/models.py:391`

## Diff entregue

`app/ponto/tests/test_o280_bateria_da_lei.py:5534`

```diff
- linha.refresh_from_db()
+ linha = DiaPago.objects.get(colaborador=self.c['D12'], mes=10, ano=2026, data=d, versao='motor')
```

A asserção de `horas_noturnas` permanece integral, com `places=4`, na linha 5535.

## Censo e RED

- Único `refresh_from_db()` introduzido no diff da e5: o corrigido na linha 5534.
- Os outros dois encontrados nos cinco módulos referem-se a objetos distintos. `app/ponto/tests/test_o280_bateria_da_lei.py:1989`, `app/ponto/tests/test_he100_dia_sem_previsto.py:103`.
- O contrato existente de lavrar duas vezes exige substituição sem duplicação de linhas. `app/ponto/tests/test_dia_pago_soma.py:159-166`.
- **Mutante da e5b:** restaurar `linha.refresh_from_db()`. O anexo x_1 evidencia o ERROR `DiaPago.DoesNotExist` nessa linha.
- **Mutante da regra e5:** remover o portão do par duplicado em `app/ponto/calculador/periodo.py:739-745`. A asserção do contador em `app/ponto/tests/test_o280_bateria_da_lei.py:5530` deve falhar. Execução isolada desse mutante [nao verificado].

## Suite real [nao verificado]

Sintaxe e `git diff --check` passaram. Django real [nao verificado]. O wrapper proíbe banco, Docker e rede, e o Python local não dispõe de `django.core` (`app/manage.py:11`).

Comando para a sessão, após o commit: [nao verificado]

```bash
bash ../bin/suite.sh \
  --dir /home/ronald/wt-codex-noturno-nao-apurado-082411 \
  --only "ponto.tests.test_o280_bateria_da_lei" \
  --parallel 1
```

Porta canônica: `bin/suite.sh:26,226-232,895-896`.

**LEI-AKITA:** origem=app/ponto/tests/test_o280_bateria_da_lei.py:5534, testemunha=app/ponto/services/dia_pago.py:393-395, RED=anexo x_1, quem-mais-le=app/ponto/tests/test_dia_pago_soma.py:173, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

Diff de uma linha entregue na cópia, sem commit. HEAD permanece `908e0c76478a897c7c35d01158a2dce478af8401`. Certificação pelo Code e opus pendente.

## 21/12 09:42 · sessao 2a90a8ef8679 · LOTE-CONHECE-A-IRMA · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 2 | proximo: RED do reuso pela porta e contador na sombra | onde: app/chamados/services/materializacao.py:1755

### 1. Classificação — conforme

- Zero batidas próximas permite A. Uma única batida permite A somente pelo elo da irmã. Duas ou mais ocorrências físicas mantêm B, inclusive quando compartilham o mesmo elo. (`app/chamados/services/validacao.py:1385–1389`)
- O universo exclui retratadas e usa limites inclusivos de ±60 minutos sobre `slot.ts`, inclusive na madrugada seguinte. (`app/ponto/turnos.py:3017–3024`, `app/chamados/services/validacao.py:1380–1386`)
- Envelope, AM/PM e resposta vigente continuam exigidos. (`app/chamados/services/validacao.py:1367–1382`)

### 2. Autoridade — conforme no recorte

A identidade é compartilhada pelos cinco critérios exigidos. A eleição conserva suas condições de elegibilidade e o inventário das candidatas para a trava. (`app/chamados/services/materializacao.py:140–171`, `:216`, `:2333`)

Todos os leitores solicitados consomem o classificador:

| Leitor | Evidência |
|---|---|
| Fila | `app/chamados/services/validacao.py:1438` |
| Proposta, contador e prévia | `app/chamados/views_cobrar.py:306`, `:371`, `:384` |
| Chat | `app/core/views_ia.py:140` |
| Classe da mensageria | `app/api/views_mensageria.py:560` |

**Fila de saldo, dois achados preexistentes:**

- O CLI possui classificação paralela, inclusive no `--apply`. Usa tolerância de cinco minutos e confirmação afirmativa, sem consultar o conflito do lote. (`app/chamados/management/commands/validar_classe_a.py:41`, `:125–130`, `app/chamados/juizes.py:2127–2136`, `:2255`)
- `_situacao_da_irma`, do contador BUG-PAR-103, deriva separadamente a irmã, escolhendo a primeira por PK sem conferir o sufixo da pausa. (`app/chamados/services/materializacao.py:308–320`, `:369`)

Ambos antecedem a cura e seguem para o ESMERIL conforme o PRINCIPIO. (`CLAUDE.md:168–170`, `x_1_diff.patch`)

### 3. Trava e paridade — preservadas

- A classificação é repetida após adquirir a trava do colaborador e reler a pergunta. (`app/chamados/services/validacao.py:1235–1248`)
- A guarda de paridade continua recusando o plantio quando a vizinha ofende e inexiste preenchimento legítimo de furo. (`app/chamados/services/materializacao.py:1595–1598`, `:1630–1679`)
- A consulta de conflito propaga `DatabaseError`. O teste conserva a verificação da própria instância da exceção. (`app/chamados/services/validacao.py:1385–1389`, `app/chamados/tests/test_fila_validar_lote.py:264–280`)
- Há capturas preexistentes na derivação da grade e no recálculo, com registro da falha. (`app/chamados/services/materializacao.py:575–581`, `app/chamados/services/validacao.py:851–858`)

### 4. RED e regressão — conformes

O placar fornecido registra:

- Controle: **96 testes, OK**. (`x_4_placar.txt:1`) [nao verificado]
- RED: **13 falhas**. (`x_4_placar.txt:2`)
- Inteira: **21.168 testes, OK**, 104 skips e 28 falhas esperadas, no hash solicitado. (`x_5_volta.txt:19–21`, `:30`) [nao verificado]

Das 13 falhas, 12 correspondem às testemunhas da cura. A outra corresponde ao teste de infraestrutura cujo mock foi adaptado de `.exists()` para a nova consulta. A confirmação dos tracebacks individuais está [nao verificado]. [nao verificado]

O teste vizinho de propagação preservou a asserção da exceção e acrescentou conferências da consulta efetivamente utilizada. Nenhuma asserção preexistente foi afrouxada no diff fornecido. (`app/chamados/tests/test_fila_validar_lote.py:274–280`, `:322–325`)

### 5. Bloqueios

**B1 — dúvida concreta de perda do elo da irmã por reúso.**

A porta de produção permite inverter o tipo de uma batida preservando seu `pergunta_origem`. (`app/ponto/views.py:3482–3489`, `app/ponto/services/flip_batida.py:46–53`)

Considere uma saída às 12h45, vinculada à irmã, posteriormente invertida para E, e uma volta declarada às 13h:

- A l1 admite A pela identidade do elo. (`app/chamados/services/validacao.py:1387`)
- O escritor pode reutilizar essa E dentro de ±20 minutos, passando diretamente pelo ramo de reúso. (`app/chamados/juizes.py:241–253`, `app/chamados/services/materializacao.py:1578–1596`)
- O escritor transfere o elo à pergunta da volta. O juiz posterior aceita o vínculo dentro da janela. (`app/chamados/services/materializacao.py:1755–1759`, `app/chamados/juizes.py:262–284`, `:812–816`)

A base recusava esse item no lote. A reprodução integral pela porta e sua ocorrência no acervo estão [nao verificado]. O caminho identificado justifica bloquear por dúvida de integridade até a prova exigida pelo PRINCIPIO. (`CLAUDE.md:162–167`)

**B2 — portão obrigatório pendente.**

O contador de irmã ambígua na sombra é exigido pelo contrato. Sua execução está [nao verificado]. (`app/docs/BACKLOG.md:2942`)

**Dinheiro e exportadas:** permanecem as guardas K6 e do escritor da batida. Impacto monetário das 50 perguntas e regressão efetiva em produção estão [nao verificado]. (`app/chamados/services/validacao.py:214–228`, `:876–879`, `app/ponto/registro_batida.py:200–223`)

O próximo passo é reproduzir B1 pela porta real, exigindo a preservação do elo da irmã, e colher o contador obrigatório da sombra. (`CLAUDE.md:162–167`, `app/docs/BACKLOG.md:2942`)

## 21/12 09:40 · sessao 2ea48b0e950d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o na_vez e reconferir antes da bateria do comboio | onde: x_2:14-39

## 1. Reconferência dos seis defeitos

| Defeito do laudo anterior | Veredito | Evidência e contraexemplo |
|---|---|---|
| (1) Largada sem trava | **CURADO EM PARTE** | O esgotamento agora retorna 75 antes de largar. Porém, se o chamador já tiver o fd 7 aberto em outro arquivo e a abertura da trava falhar, o `flock` poderá adquirir o arquivo errado e produzir `ok=1`. `x_2:25-32` |
| (2) Espera ilimitada | **CURADO EM PARTE** | O `while` interno desapareceu, mas 2.880 esperas de 600 segundos pelo flock podem somar 480 horas. Além disso, o `flock 8` da fila continua sem limite. `x_2:15,22-27` |
| (3) FD vazado | **CURADO EM PARTE** | A falha normal do flock fecha o fd 7. Entretanto, uma interrupção que devolva o controle ao shell chamador antes da limpeza pode deixar o descritor aberto. Falta tratamento de sinais. `x_2:18,25-39` |
| (4) Corrida com lançador direto | **NAO CURADO** | Um lançador direto pode entrar durante o próprio `sleep 1` que precede a largada. O invasor detectado gera somente registro, permitindo inclusive retorno 0. Isso ocorreu no teste isolado. `x_2:26,31-35,39`, `x_4:9,18` | [nao verificado]
| (5) Soltura prematura em relançamento | **CURADO EM PARTE** | O marcador antigo com mtime de uma hora atrás foi corretamente ignorado. Porém, qualquer acréscimo àquele arquivo, preservando a linha `SELOS HOST: velho`, renova seu mtime e autoriza a soltura durante a nova bateria. `x_2:31,37`, `x_4:25` |
| (6) Starvation | **CURADO EM PARTE** | A fila ordena os participantes cooperantes, mas uma senha órfã cujo PID permaneça vivo pode bloquear todos os seguintes. Também falta aplicar a precedência vigente das obras. `x_2:13-24`, `app/docs/CORTES.md:926` |

## 2. Defeitos novos

- **Fila:** `flock 8` é bloqueante e seu resultado é ignorado. Uma falha na aquisição permite continuar a alteração da fila sem exclusão mútua. `x_2:15-18,22`
- **Poda:** `$$` identifica o shell original, inclusive quando a função é executada em subshell. Se esse subshell morrer e o shell original continuar vivo, sua senha permanece na frente. Reutilização de PID também pode preservar senha órfã. `x_2:16,21`
- **Limpeza:** `exec 7>&- 2>/dev/null` fecha o fd 7 e redireciona permanentemente o stderr do shell chamador. Além disso, `_na_vez_sai $q ""` termina com status 1 porque o último teste recebe uma string vazia. `x_2:18,37` [nao verificado]
- **Ancestralidade:** um descendente próprio reparentado pode ser classificado como INVASOR. Uma bateria alheia que comece e termine entre duas sondagens pode escapar completamente da denúncia. `x_2:19,35,38`
- **Marcador:** `-nt` verifica a data do arquivo inteiro. Uma escrita posterior pode validar conteúdo antigo. A referência temporal também é criada antes do `sleep 1`, e o sucesso de `mktemp` e `touch` não é conferido. `x_2:21,31,37`

## 3. O comando ainda pode largar sem a trava?

**SIM.** Há caminho por falha da abertura do arquivo da trava com fd 7 previamente aberto em outro arquivo. O fluxo normal de esgotamento foi corrigido. Na largada nominal, o shell supervisor conserva o flock e o filho fecha sua cópia do fd 7 expressamente. `x_2:25-32`

## 4. Atendimento ao corte de Ronald

**Denunciar o invasor é insuficiente.** O próprio teste comprova que houve INVASOR e a tentativa A terminou com rc 0. `x_4:7-9,17-19` [nao verificado]

Dentro do `na_vez`, falta conferir a aquisição válida da trava, repetir a checagem imediatamente antes da largada e incorporar a invasão ao veredito, conservando a trava até o término efetivo da bateria própria. `x_2:25-39`

A garantia global exige também que todos os lançadores da sessão obedeçam à mesma trava. Um lançador direto continua capaz de executar a bateria antes da trava interna da suite. `bin/suite.sh:269-274,888`, `bin/suite_impacto.py:302-303`

O teste isolado demonstrou a sequência A, B, C, a denúncia do invasor e a fila vazia ao final. A exclusão mútua global na VM permanece [nao verificado]. `x_4:6-25` [nao verificado]

**Aval da reconferência: VERMELHO.** `x_2:14-39`

## 21/12 09:26 · sessao 5e9d3792ad74 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o na_vez e enquadrar os lancadores de volta na mesma trava | onde: x_3_vm_so_minha_depois.sh:6-10

## 1. Conferência do aval

- **Item (1) confere pelos registros.** A base da in6 é `0d12b213d`, a da t3 é `86c488ede`, e a O50 pousou em `b62eb68f7` às 08:38. A in2 perdeu o pouso mesmo com 142 selos verdes. A in3 foi superada pela mudança da main. `app/docs/RELATO.md:1256,1181,1304,1237,1243`. A guarda específica do lançador `pouso_in6` permanece [nao verificado].
- **Item (2) confere.** Rearme do B3 da RF2 registrado às 09:15:11, com verificador limpo e opus aprovado. `app/docs/RELATO.md:3`.
- **Item (3) confere**, com três integrantes obrigatórios e um quarto condicional. O opus final deve cobrir integralmente os diffs das obras na árvore combinada, com APROVA-DIFF. `x_1_aval.txt:4`, `CLAUDE.md:301`, `.claude/skills/raias-e-pouso/SKILL.md:42-45`.
- **Item (4) precisa atualizar a referência.** O COMBOIO-POUSA-JA-1312-1300 foi substituído pelo COMBOIO-POUSA-JA-V2-1312-1306. O prazo de 90 minutos é autorização específica do aval atual. `app/docs/BACKLOG.md:3360-3361`, `x_1_aval.txt:5`.
- **Item (5) precisa corrigir a referência técnica.** `bin/suite.sh:269` corresponde ao ramo com motivo final. A volta intermediária comum passa por `bin/suite.sh:271-274`, `bin/vizinhos_da_volta.py:27-33` e `bin/suite_impacto.py:289-307`. Ambos antecedem a aquisição da trava em `bin/suite.sh:888`.
- **PIRÂMIDE.** A linha 499 registra a abertura histórica da P1. A opção B foi posteriormente decidida, autorizando a camada aberta. A contagem de 1.031 faces confere com 658 + 25 + 348. `app/docs/RELATO.md:499`, `app/docs/CORTES.md:876,919`.
- **Etapa 4 do runner confere.** É precisamente o isolamento da volta. `app/docs/CORTES.md:799`.

Redações corrigidas:

> (4) No molde do COMBOIO-POUSA-JA-V2-1312-1306, com a reserva de 90 minutos deste aval. `app/docs/BACKLOG.md:3360`, `x_1_aval.txt:5`.

> (5) A bateria da volta do meio roda antes da trava da suite, pelo seletor de impacto ou pelo ramo de motivo final. `bin/suite.sh:269-274,888`, `bin/suite_impacto.py:302-303`.

> A regra da camada aberta da PIRAMIDE-DOS-JUIZES segue vigente pela opção B. `app/docs/CORTES.md:876,919`.

## 2. Conferência da correção da sessão

**x_2 confirma a dedução do aval.** Primeiro adquire o flock, depois espera até aproximadamente 30 minutos pela carga abaixo de 6 e pela ausência dos processos procurados. Esgotadas as tentativas, larga mesmo sem essas condições. `x_2_vm_so_minha_antes.sh:4-8`.

**x_3 corrige a ordem da espera e o limite de carga**, reutilizando o lançador existente. Entretanto, ainda tem defeitos que impedem o verde. `x_3_vm_so_minha_depois.sh:6-13`. [nao verificado]

| Defeito | Evidência |
|---|---|
| Largada sem trava | Esgotadas as 2.880 tentativas, sai do `for` e lança o comando com fd 7 fechado. `x_3:6-13` |
| Espera ilimitada | O `while` interno pode esperar indefinidamente. `x_3:7` |
| FD vazado | Falha do `flock` retorna 75 sem fechar o fd 7 no shell chamador. `x_3:8` |
| Corrida com lançador direto | Outra bateria pode começar entre a última consulta `pgrep` e a largada. `x_3:9-13` |
| Soltura prematura em relançamento | Um `.porque` antigo pode conter o marcador de término enquanto a nova volta ainda executa ruff. `x_3:16`, `bin/volta_intermediaria.sh:60-71` |
| Starvation | O flock não garante a ordem de chegada nem a precedência da obra. `x_3:6-10`, `app/docs/CORTES.md:926` |

Correção mínima no próprio `na_vez` existente — confirmar aquisição válida antes de largar, retornar 75 ao esgotar a espera, fechar o fd em todas as saídas e usar marcadores da tentativa corrente. A sessão deve respeitar a precedência expressa no item (7). `x_1_aval.txt:6,8`, `x_3_vm_so_minha_depois.sh:6-17`.

## 3. Lançadores fora da vez

| Volta | Situação comprovável |
|---|---|
| PIRÂMIDE `volta_jp4` | Bateria fora da vez declarada no aval. Queda por selo de host registrada. `x_1_aval.txt:1`, `app/docs/RELATO.md:1322`. |
| ESMERIL `volta_a16c` | Bateria de host confirmada e relançamento previsto na vez. `app/docs/RELATO.md:1247,1309`. |
| VÍNCULO `volta_pr7` | Bateria acionada por `app/docs/MAPA.md`. Uso anterior de `na_vez` registrado. `app/docs/RELATO.md:1197,1199`. |
| PISTA-PESO `volta_c12e` | Bateria confirmada, derivada de lançador que usa `na_vez`. `app/docs/RELATO.md:1129,1248,1316`. |
| DIA `volta_ga2`, LOTE `volta_l1`, NOTURNO `volta_e5` | Despachos registrados. Diff completo e presença da trava [nao verificado]. `app/docs/RELATO.md:1310,1315,1325`. |

O censo exato dos lançadores atualmente sem `na_vez` permanece [nao verificado], pois seus conteúdos não constam nos anexos.

**Regra para toda nova largada:** se o seletor de host indicar execução pelo diff ou pelos caminhos ignorados no escopo, ou se houver motivo final, a sessão lança pela `na_vez` corrigida, com carga de 1 minuto abaixo de 8, soltando a trava ao término da bateria. A jp4 em andamento termina conforme autorizado. `bin/suite_impacto.py:199-217`, `bin/suite.sh:266-274`, `x_1_aval.txt:6,9`.

## 4. Linha para o brief

> UMA-BATERIA-2112-0930: construtor Codex entrega sem rodar na VM a bateria de host nem os selos inteiros `test_censo_antes_da_vaga.sh`, `test_b3_solta_sozinho.sh`, `test_codex_n_vagas.sh` e `test_hook_stop_borda.sh`; a sessão roda na vez. (`x_1_aval.txt:7`)

## 21/12 09:22 · sessao ceefa5ce84b0 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

## MÉTODO

- **Universo e estoque:** preservar as quatro competências da x_2, usando `janela_fechamento`, `celulas_do_periodo` e `dia_posterior_ao_desligamento`. Campos cadastrais `empresa_id`, `situacao`, `data_admissao` e `data_demissao`. (app/ponto/janelas.py:66-69; app/escala/alimentacao.py:54-81; app/escala/services/leitor_celula.py:39-46; app/colaboradores/models.py:321-325)
- **Nascimento e proveniência:** ler `data`, `trabalha`, `origem`, `escala_geradora_id`, `gerada_em`, `regenerada_em`, `editada_em` e a primeira trilha de edição. (app/escala/models.py:1838-1891; app/ponto/portas/celula.py:345-357,648-655,748-769)
- **Batidas, O66 e folha:** chamar `CargaDaJanela.dia_das_batidas`, `_fora`, `universo_da_competencia` e `marcos_da_competencia`. (app/ponto/turnos.py:3380-3383; app/escala/services/leitor_celula.py:49-67; app/ponto/services/fechamento.py:505-566,1880-1906)
- **Carimbo cadastral:** emitir todas as trilhas candidatas `editar/Colaborador`, com os campos estruturados solicitados. A comparação cadastral usa a última candidata compatível com a demissão corrente, respeitada eventual reativação. (app/core/models.py:296-307; app/chamados/services/trilha_reabertura.py:57-64)
- **Ato efetivado:** localizar o último episódio do `HistoricoVinculo` por `criado_em, pk`, excluindo agendamentos. Exigir correspondência de colaborador, demissão, `historico_vinculo_id` e coerência temporal entre efetivação, histórico, auditoria e eventual reativação. Sem candidata comprovada e única, a cronologia permanece indeterminada. (app/colaboradores/services/desligamento.py:191-205,260-266,315-339; app/colaboradores/models.py:570-589)
- **CABE NA ORIGEM:** para os quatro PKs informados, ler `EscalaColaborador.data_inicio`, `data_fim`, `ativa` e `colaborador_id` pela FK `escala_geradora`. Consultar `vinculo_cobre_a_data` e comparar início com demissão. A vigência histórica ao nascer permanece [nao verificado]. (app/escala/models.py:1007-1013,1850-1854; app/escala/alimentacao.py:197-224; app/colaboradores/services/vinculo.py:666-679,883-893)
- **Execução:** preservar as travas PROD, role leitor, schema `juliani` e transação `REPEATABLE READ, READ ONLY`. Falhas de consulta são identificadas e encerram a sonda com código diferente de zero. (bin/sonda_leitura.sh:39-59,235-240; x_2 fornecido)

Execução do roteiro sucessor em PROD e conferência do hash da cópia [nao verificado].

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — f4, refazer sonda.

Sucessor de x_2_sonda_f4.py conforme secao 5 de x_1_confere_f4.md.

ENTRADA-DE-OBRA: CLAUDE.md:233-238.
LEI-AKITA 8: CLAUDE.md:29-30.
Contrato: app/docs/CORTES.md:887-894.

Executar pelo bin/sonda_leitura.sh, em PROD, role leitor.

TRILHA: todas as candidatas cadastrais.
HISTORICO: episodios de desligamento, agendamento e reativacao.
EPISODIO: evidencia usada na selecao do ato corrente.
CELULA: estoque sobrevivente e cronologia.
CONTAGEM: medidas independentes de carimbo cadastral e ato.
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, timedelta
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import (
    Colaborador,
    Empresa,
    HistoricoVinculo,
)
from colaboradores.services.desligamento import (
    MARCA_AGENDAMENTO,
    esta_desligado,
)
from core.models import LogAuditoria
from escala.alimentacao import (
    celulas_do_periodo,
    vinculo_cobre_a_data,
)
from escala.services.leitor_celula import (
    _fora,
    dia_posterior_ao_desligamento,
)
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela


NV = "[nao verificado]"

[nome] = {
    "empresa": "app/colaboradores/models.py:40-46",
    "cadastro": "app/colaboradores/models.py:283-325",
    "posterior": "app/escala/services/leitor_celula.py:39-46",
    "o66": "app/escala/services/leitor_celula.py:49-67",
    "celulas": "app/escala/alimentacao.py:54-81",
    "criacao": "app/escala/models.py:1838-1891",
    "gerador": "app/ponto/portas/celula.py:1415-1473",
    "command": "app/ponto/management/commands/gerar_celulas.py:349",
    "regenerador": "app/ponto/portas/celula.py:345-357",
    "edicao": "app/ponto/portas/celula.py:742-769",
    "estado_edicao": "app/ponto/portas/celula.py:648-655",
    "desligado": "app/colaboradores/services/desligamento.py:27-46",
    "agendamento": "app/colaboradores/services/desligamento.py:191-205",
    "efetivacao": "app/colaboradores/services/desligamento.py:230-266",
    "reativacao": "app/colaboradores/services/desligamento.py:315-339",
    "historico": "app/colaboradores/models.py:548-589",
    "escritor_historico": (
        "app/colaboradores/services/historico_vinculo.py:20-27"
    ),
    "trilha": "app/core/models.py:296-307",
    "leitura_efetivacao": (
        "app/chamados/services/trilha_reabertura.py:57-64"
    ),
    "ligacao_historico": "app/colaboradores/views.py:315-325",
    "vinculo": "app/escala/models.py:1007-1013,1850-1854",
    "cobertura": "app/escala/alimentacao.py:197-224",
    "fechar_vinculo": (
        "app/colaboradores/services/vinculo.py:650,666-679,883-893"
    ),
    "batidas": "app/ponto/turnos.py:3295-3330,3380-3383",
    "janela": "app/ponto/janelas.py:66-69",
    "folha": "app/ponto/services/fechamento.py:505-566",
    "marcos": "app/ponto/services/fechamento.py:1880-1906",
    "travas": "bin/sonda_leitura.sh:39-59,235-240",
    "entrada": "CLAUDE.md:233-238",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

# PKs informados em x_1_confere_f4.md, secao 2.
ALVOS_ORIGEM = frozenset((393, 970, 510, 41))

SITUACOES = dict(Colaborador.SITUACAO_CHOICES)

POUSO_INICIO = datetime(
    2026, 12, 21, 8, 38,
    tzinfo=ZoneInfo("America/Sao_Paulo"),
)
POUSO_FIM = POUSO_INICIO + timedelta(minutes=1)

REGISTROS = []


def emitir(prefixo, dados):
    print(
        prefixo + json.dumps(
            dados,
            ensure_ascii=False,
            allow_nan=False,
        ),
        flush=True,
    )


def medir(ref, alvo, funcao):
    # Savepoint e isolamento da saida dos leitores.
    # Uma falha encerra a medicao, com alvo, fonte e tipo da excecao.
    # O texto livre da excecao pode conter dados pessoais.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        emitir("FALHA ", {
            **ref,
            "alvo": alvo,
            "fonte": [nome][alvo],
            "excecao": type(exc).__name__,
            "medicao_incompleta": True,
            "resultado": NV,
        })
        raise SystemExit(1) from None


def iso(valor):
    return valor.isoformat() if valor is not None else None


def interpretar_instante(valor):
    # Mesmo contrato temporal de trilha_reabertura.py:57-64.
    if valor is None:
        return None, "nulo"

    if isinstance(valor, str):
        try:
            valor = parse_datetime(valor)
        except ValueError:
            return None, "invalido"

    if not isinstance(valor, datetime):
        return None, "invalido"

    if not timezone.is_aware(valor):
        return None, "sem_timezone"

    return valor, "valido"


def instante(valor):
    return interpretar_instante(valor)[0]


def data_json(valor):
    if valor is None:
        return None, "nula"

    if not isinstance(valor, str):
        return None, "invalida"

    try:
        return date.fromisoformat(valor).isoformat(), "valida"
    except ValueError:
        return None, "invalida"


def comparar(a, b):
    if a is None or b is None:
        return NV

    if a < b:
        return "antes"

    if a > b:
        return "depois"

    return "igual"


def ler_trilhas(ids):
    # Universo de candidatas da x_2.
    # app/chamados/services/trilha_reabertura.py:57-64.
    return list(
        LogAuditoria.objects.filter(
            esta_desligado(
                filtro=True,
                relacao="valor_depois",
            ),
            modelo="Colaborador",
            acao="editar",
            objeto_id__in=ids,
        ).order_by("criado_em", "pk").values(
            "pk",
            "objeto_id",
            "criado_em",
            "valor_antes__situacao",
            "valor_depois",
        )
    )


def ler_historicos(ids):
    # O HistoricoVinculo tambem registra a intencao agendada.
    # Usar a marca declarada pelo escritor.
    # desligamento.py:24,191-205,260-266,315-339.
    return list(
        HistoricoVinculo.objects.filter(
            colaborador_id__in=ids,
            motivo__in=("desligamento", "reativacao"),
        ).annotate(
            agendado=Q(
                motivo="desligamento",
                obs__startswith=MARCA_AGENDAMENTO,
            ),
        ).order_by("criado_em", "pk").values(
            "pk",
            "colaborador_id",
            "data",
            "motivo",
            "criado_em",
            "agendado",
        )
    )


def normalizar_trilha(linha):
    depois = linha["valor_depois"]

    if not isinstance(depois, dict):
        raise ValueError(
            "estrutura inesperada de valor_depois"
        )

    efetivado, estado_efetivado = interpretar_instante(
        depois.get("efetivado_em")
    )

    if "efetivado_em" not in depois:
        estado_efetivado = "chave_ausente"

    demissao, estado_demissao = data_json(
        depois.get("data_demissao")
    )

    historico_id = depois.get("historico_vinculo_id")

    if "historico_vinculo_id" not in depois:
        estado_historico = "chave_ausente"
    elif historico_id is None:
        estado_historico = "nulo"
    elif type(historico_id) is int and historico_id > 0:
        estado_historico = "valido"
    else:
        estado_historico = "invalido"
        historico_id = None

    antes = linha["valor_antes__situacao"]

    if not isinstance(antes, str) or antes not in SITUACOES:
        antes = None if antes is None else NV

    return {
        "colab_pk": linha["objeto_id"],
        "trilha_pk": linha["pk"],
        "carimbo": instante(linha["criado_em"]),
        "situacao_antes": antes,
        "data_demissao": demissao,
        "estado_data_demissao": estado_demissao,
        "tem_efetivado_em": "efetivado_em" in depois,
        "efetivado_em": efetivado,
        "estado_efetivado_em": estado_efetivado,
        "historico_vinculo_id": historico_id,
        "estado_historico_vinculo_id": estado_historico,
    }


def depois_da_reativacao(momento, reativacao):
    if momento is None:
        return False

    if reativacao is None:
        return True

    volta = instante(reativacao["criado_em"])

    return volta is not None and momento > volta


def escolher_carimbo_cadastral(pessoa, trilhas, reativacao):
    # Medida cadastral da x_2, com a borda da reativacao.
    # A ultima candidata precisa concordar com o cadastro.
    # A efetivacao nao participa desta medida.
    if not trilhas:
        return None

    ultima = trilhas[-1]

    if (
        ultima["data_demissao"] != iso(pessoa.data_demissao)
        or not depois_da_reativacao(
            ultima["carimbo"], reativacao,
        )
    ):
        return None

    return ultima


def escolher_ato(pessoa, episodio, reativacao, trilhas):
    # Identidade estruturada escrita em desligamento.py:260-266.
    # A reativacao encerra o episodio anterior:
    # desligamento.py:315-339.
    if (
        not esta_desligado(pessoa)
        or pessoa.data_demissao is None
    ):
        return None, "cadastro_sem_desligamento_corrente"

    if episodio is None:
        return None, "historico_ausente"

    if episodio["motivo"] != "desligamento":
        return None, "ultimo_episodio_reativacao"

    if episodio["data"] != pessoa.data_demissao:
        return None, "historico_diverge_da_demissao_corrente"

    carimbo_historico = instante(episodio["criado_em"])

    if not depois_da_reativacao(
        carimbo_historico, reativacao,
    ):
        return None, "ordem_do_historico_indeterminada"

    vinculadas = [
        t for t in trilhas
        if t["historico_vinculo_id"] == episodio["pk"]
    ]

    if not vinculadas:
        return None, "trilha_do_historico_ausente"

    qualificadas = []

    for trilha in vinculadas:
        efetivado = trilha["efetivado_em"]
        carimbo = trilha["carimbo"]
        antes = trilha["situacao_antes"]

        if trilha["data_demissao"] != iso(episodio["data"]):
            continue

        # O ato parte de situacao anterior nao desligada.
        # desligamento.py:57-62,96,263.
        if antes not in SITUACOES:
            continue

        if esta_desligado(lote={pessoa.pk: antes}):
            continue

        if not depois_da_reativacao(
            efetivado, reativacao,
        ):
            continue

        if carimbo is None:
            continue

        # O instante do ato precede a criacao do historico,
        # que precede a trilha de auditoria.
        if not efetivado <= carimbo_historico <= carimbo:
            continue

        qualificadas.append(trilha)

    if not qualificadas:
        return None, "trilha_vinculada_sem_prova_temporal"

    if len(qualificadas) != 1:
        return None, "multiplas_trilhas_qualificadas"

    return qualificadas[0], "ato_comprovado"


def carregar_eventos(pessoas, ids, cache, ref):
    # Uma emissao por colaborador no snapshot.
    # O cache permanece valido em REPEATABLE READ.
    faltantes = sorted(set(ids) - set(cache))

    if not faltantes:
        return

    historicos = medir(
        ref, "historico",
        lambda: ler_historicos(faltantes),
    )
    linhas = medir(
        ref, "trilha",
        lambda: ler_trilhas(faltantes),
    )

    historicos_por_colab = defaultdict(list)
    trilhas_por_colab = defaultdict(list)

    for h in historicos:
        cid = h["colaborador_id"]
        historicos_por_colab[cid].append(h)

        emitir("HISTORICO ", {
            "empresa_pk": pessoas[cid].empresa_id,
            "colab_pk": cid,
            "historico_vinculo_id": h["pk"],
            "motivo_evento": h["motivo"],
            "data": iso(h["data"]),
            "criado_em": iso(instante(h["criado_em"])),
            "agendado": bool(h["agendado"]),
        })

    # Emitir TODAS as candidatas antes de selecionar qualquer ato.
    # A saida contem exclusivamente os campos estruturados.
    for linha in linhas:
        trilha = normalizar_trilha(linha)
        cid = trilha["colab_pk"]
        trilhas_por_colab[cid].append(trilha)

        emitir("TRILHA ", {
            "empresa_pk": pessoas[cid].empresa_id,
            **trilha,
            "carimbo": iso(trilha["carimbo"]),
            "efetivado_em": iso(trilha["efetivado_em"]),
        })

    for cid in faltantes:
        pessoa = pessoas[cid]
        historicos_colab = historicos_por_colab[cid]
        trilhas = trilhas_por_colab[cid]

        # Ordem de registro, pois a data de demissao pode ser
        # retroativa. Agendamento nao consuma desligamento.
        episodios = [
            h for h in historicos_colab
            if not h["agendado"]
        ]

        reativacoes = [
            h for h in episodios
            if h["motivo"] == "reativacao"
        ]

        episodio = episodios[-1] if episodios else None
        reativacao = (
            reativacoes[-1] if reativacoes else None
        )

        cadastral = escolher_carimbo_cadastral(
            pessoa, trilhas, reativacao,
        )

        ato, prova = escolher_ato(
            pessoa, episodio, reativacao, trilhas,
        )

        cache[cid] = {
            "cadastral": cadastral,
            "ato": ato,
            "prova": prova,
        }

        emitir("EPISODIO ", {
            "empresa_pk": pessoa.empresa_id,
            "colab_pk": cid,
            "data_demissao": iso(pessoa.data_demissao),
            "n_trilhas_candidatas": len(trilhas),
            "n_historicos": len(historicos_colab),
            "ultimo_episodio_historico_pk": (
                episodio["pk"] if episodio else None
            ),
            "ultimo_episodio_motivo": (
                episodio["motivo"] if episodio else None
            ),
            "ultimo_episodio_data": (
                iso(episodio["data"]) if episodio else None
            ),
            "ultima_reativacao_historico_pk": (
                reativacao["pk"] if reativacao else None
            ),
            "ultima_reativacao_em": (
                iso(instante(reativacao["criado_em"]))
                if reativacao else None
            ),
            "trilha_cadastral_pk": (
                cadastral["trilha_pk"] if cadastral else None
            ),
            "trilha_ato_pk": (
                ato["trilha_pk"] if ato else None
            ),
            "historico_vinculo_id_do_ato": (
                ato["historico_vinculo_id"] if ato else None
            ),
            "efetivado_em": (
                iso(ato["efetivado_em"]) if ato else None
            ),
            "prova_do_ato": prova if ato else NV,
            "criterio_selecao": prova,
        })


def ler_primeiras_edicoes(ids):
    primeiras = {}

    linhas = LogAuditoria.objects.filter(
        modelo="CelulaDia",
        acao="editar_dia",
        objeto_id__in=ids,
    ).order_by("criado_em", "pk").values(
        "pk",
        "objeto_id",
        "criado_em",
        "valor_antes",
        "valor_depois__origem",
    )

    for linha in linhas:
        primeiras.setdefault(linha["objeto_id"], linha)

    return primeiras


def cronologia(celula, evento):
    nascimento = instante(celula.gerada_em)

    cadastral = evento["cadastral"]
    ato = evento["ato"]

    carimbo_cadastral = (
        cadastral["carimbo"] if cadastral else None
    )
    carimbo_ato = ato["carimbo"] if ato else None
    efetivacao = ato["efetivado_em"] if ato else None

    relacao = NV

    # A cronologia qualificada usa exclusivamente a trilha
    # estruturada correspondente ao episodio corrente.
    if nascimento is not None and ato is not None:
        if nascimento < efetivacao:
            relacao = "antes_da_efetivacao"
        elif nascimento > carimbo_ato:
            relacao = "depois_do_carimbo"
        else:
            relacao = "intervalo_do_ato"

    pos_pouso = NV

    if nascimento is not None:
        if nascimento < POUSO_INICIO:
            pos_pouso = "antes"
        elif nascimento >= POUSO_FIM:
            pos_pouso = "depois"
        else:
            pos_pouso = "minuto_do_pouso"

    return {
        "gerada_em": iso(nascimento),

        # Referencia cadastral independente.
        "trilha_desligamento_em": iso(carimbo_cadastral),
        "trilha_desligamento_pk": (
            cadastral["trilha_pk"] if cadastral else None
        ),
        "relacao_carimbo": comparar(
            nascimento, carimbo_cadastral,
        ),

        # Referencia do ato comprovado.
        "trilha_ato_pk": (
            ato["trilha_pk"] if ato else None
        ),
        "trilha_ato_em": iso(carimbo_ato),
        "historico_vinculo_id_do_ato": (
            ato["historico_vinculo_id"] if ato else None
        ),
        "efetivado_em": iso(efetivacao),
        "relacao_efetivado_em": comparar(
            nascimento, efetivacao,
        ),
        "relacao_carimbo_ato": comparar(
            nascimento, carimbo_ato,
        ),
        "cronologia_nascimento": relacao,
        "criterio_selecao_ato": evento["prova"],
        "pouso_2_4": pos_pouso,
    }


def proveniencia(celula, primeira):
    # app/escala/models.py:1848-1867.
    # app/ponto/portas/celula.py:345-357,742-769.
   

[truncado em 20000 de 35818 caracteres]

## 21/12 09:15 · sessao c3bf1386339c · ESMERIL-DA-FABRICA · construtor · origem=Code

**RESUMO: construção entregue nos sete arquivos do brief. Certificação integral pendente.**

### Cura

- A ocasião intermediária chega exclusivamente ao censo, preservando o isolamento e o teto de 420 s. (bin/suite_impacto.py:303, bin/suite_impacto_host.sh:49,234)
- O porteiro exige ancestralidade na main, recibos integrais vinculados à mesma árvore e igualdade dos bytes das entradas, incluindo dependências tardias. (bin/tests/test_censo_antes_da_vaga.sh:167,254,311)
- As 168 declarações históricas foram preservadas. As oito famílias de origem e as oito de controle continuam obrigatórias. Os mutantes cobertos recebem recibo próprio e o SHA da prova sai no log. (bin/tests/test_censo_antes_da_vaga.sh:341,2819)

### Resultados locais

| Teste | Resultado observado | [nao verificado]
|---|---|
| Porteiro | RC 3 diagnóstico, `falhas=0`, 15 mutantes novos produziram vermelho por asserção. [Log](</tmp/tmp.JEbZSwbssB/porteiro-final.log:17>) |
| Impacto | 88 testes, RC 0. [Log](</tmp/tmp.JEbZSwbssB/suite-impacto.log:3>) | [nao verificado]
| Volta intermediária | RC 0. [Log](</tmp/tmp.JEbZSwbssB/volta-rc.log:41>) |
| Motivo | 44/44 itens, RC 0. [Log](</tmp/tmp.JEbZSwbssB/suite-motivo.log:1>) | [nao verificado]
| Host mundo | Contrato do executor passou. A prova real de montagem foi bloqueada pelo kernel. [Log](</tmp/tmp.JEbZSwbssB/mundo.log:2>) | [nao verificado]
| Censo integral | Duas tentativas encerradas pelo teto de 420 s, RC 124. [Log final](</tmp/tmp.JEbZSwbssB/censo-integral-final.log:17>) |

O ajuste final de busca antecipada do blob do selo foi submetido novamente ao teste isolado do porteiro. A execução histórica integral dessa última revisão permanece [nao verificado]. [nao verificado]

### RED e mutantes

Os mutantes exercitam as seguintes retiradas de regra.

- Dispensar sempre, executar sempre e ignorar diferenças na entrada direta, no import tardio e no escritor. (bin/tests/test_censo_antes_da_vaga.sh:587-597)
- Aceitar Git com RC de falha, ignorar módulo novo e escolher certificado mais antigo. (bin/tests/test_censo_antes_da_vaga.sh:599-604)
- Aceitar ausência de host integral, motivo final ou commit fora da main. (bin/tests/test_censo_antes_da_vaga.sh:606-613)
- Aceitar recibo falso, contar cobertos como executados, trocar o SHA publicado e omitir uma família. (bin/tests/test_censo_antes_da_vaga.sh:620-666)
- Perder a indicação intermediária, repassá-la a outro selo ou suprimir a publicação da prova. (bin/tests/test_suite_impacto.py:710)

O teste de encaminhamento também produziu RC 1 por asserção contra os três arquivos de execução da base. [nao verificado]

### Prova e fechamento

O RELATO identifica o pouso `72b4c4691` e a bateria de host da ABONO. A cópia disponibilizada carece dos recibos brutos necessários para estabelecer a identidade da árvore certificada. O SHA certificado mais recente permanece **[nao verificado]**. (app/docs/RELATO.md:661-662)

A certificação pelo Code, opus final, APROVA-DIFF, pouso, efeito antes/depois e julgamento das voltas a16c/pr7 permanecem [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=bin/tests/test_censo_antes_da_vaga.sh::_mutante e bin/suite_impacto_host.sh::selos_host, testemunha=PROVA-POR-ENTRADA-2112-0845 e Git da main certificada, RED=igual-dispensa/diferente-executa/indisponivel-executa, quem-mais-le=censo do brief, juizes novos=0, padrao=Architecture Conformance Test (armadilha: selar a FORMA e nao o SIGNIFICADO).

## 21/12 09:14 · sessao 553b49faa4bd · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: refazer sonda | proximo: distinguir carimbo cadastral de ato efetivado e medir novamente | onde: x_1_sonda_f4.py:130-151,465-482

## 1. Contradição das contagens

`relacao_carimbo="depois"` significa literalmente **`gerada_em > trilha_desligamento_em`**. A célula nasceu depois do carimbo da trilha selecionada. (x_1_sonda_f4.py:175-185,188-203,238)

A contagem usa duas condições diferentes.

| Condição | Células sem batida | Fonte |
|---|---:|---|
| `relacao_carimbo == "depois"` | 214 | x_3_celulas_depois.txt:1-214 |
| `cronologia_nascimento == "depois_do_carimbo"` | 0 | x_1_sonda_f4.py:465-482 |
| Cronologia indeterminada | 5.061 | x_2_resumo_f4.txt:64 |

A segunda condição exige também `efetivado_em` válido e anterior ou igual ao carimbo. Como a efetivação veio nula, a cronologia permaneceu indeterminada. (x_1_sonda_f4.py:205-218)

**Há um defeito de nomenclatura na contagem e uma lacuna na medição da efetivação.** O zero agregado não demonstra ausência de nascimentos posteriores ao desligamento. (x_1_sonda_f4.py:207-218,465-482)

## 2. As 214 células

São quatro colaboradores, distribuídos em duas empresas.

| Empresa PK | Colab PK | 2026-12 | 2027-01 | Total | `trabalha=True` | `False` | Fonte x_3, linhas |
|---:|---:|---:|---:|---:|---:|---:|---|
| 2 | 393 | 30 | 31 | 61 | 31 | 30 | 1-30, 61-91 |
| 2 | 970 | 30 | 31 | 61 | 31 | 30 | 31-60, 92-122 |
| 4 | 510 | 30 | 31 | 61 | 42 | 19 | 123-152, 184-214 |
| 4 | 41 | 0 | 31 | 31 | 26 | 5 | 153-183 |
| **Total** | **4** | **90** | **124** | **214** | **130** | **84** | 1-214 |

Nas 214 células, os demais estratos são uniformes. (x_3_celulas_depois.txt:1-214)

| Atributo | Resultado |
|---|---|
| Entrega | 214 abertas, zero exportadas |
| Universo folha | 214 fora |
| Batida própria | Zero |
| Origem | 214 `gerada` |
| Escritor | 214 `gerador_ou_regenerador` |
| `regenerada_em` / `editada_em` | Todos nulos |
| Classe O66 | 122 `pos_demissao_cura`, 92 `pos_demissao_dp` |

A classe DP considera a existência de batida posterior à demissão no conjunto do colaborador. Por isso pode aparecer em células individualmente sem batida. (app/escala/services/leitor_celula.py:49-66)

### Cronologia

Diferenças aproximadas entre nascimento e carimbo, calculadas pelos horários do anexo.

| Colab PK | Trilha PK | Geração de 21/11 | Geração de 21/12 | Fonte x_3, linhas |
|---:|---:|---:|---:|---|
| 393 | 790004 | +22d 22h | +52d 22h | 1-30, 61-91 |
| 970 | 776805 | +24d 21h | +54d 21h | 31-60, 92-122 |
| 510 | 939659 | +8d 15h | +38d 15h | 123-152, 184-214 |
| 41 | 1034470 | — | +19d 20h | 153-183 |

Mediana aproximada de **24,9 dias**. Os nascimentos concentram-se às 08:50 UTC, em 21/11 e 21/12, com intervalos de milissegundos entre células consecutivas. (x_3_celulas_depois.txt:1-214)

### Diagnóstico do escritor

- `gerada_em` é `auto_now_add=True`. Os horários representam nascimento das células sobreviventes. (app/escala/models.py:1860-1867)
- O gerador e o regenerador conseguem criar células ausentes com `origem='gerada'`. (app/ponto/portas/celula.py:1467-1473,345-346)
- A regeneração de célula existente grava `regenerada_em`. A edição humana grava `editada_em` e `origem='editada'`. (app/ponto/portas/celula.py:349-357,748-758)

O padrão é fortemente compatível com geração automática em lote. A atribuição exclusiva ao comando `gerar_celulas` e o nascimento após ato comprovadamente efetivado continuam [nao verificado].

As 124 células de 21/12 nasceram aproximadamente às **05:50 de Brasília**, antes do pouso informado de 08:38. (x_3_celulas_depois.txt:61-122,153-214; x_1_sonda_f4.py:77-82) [nao verificado]

## 3. Por que `efetivado_em` está nulo

O roteiro consulta o lugar correto. `_efetivar` grava `efetivado_em` diretamente no JSON `LogAuditoria.valor_depois`, acompanhado de `historico_vinculo_id`. (app/colaboradores/services/desligamento.py:260-266; app/core/models.py:300-301)

O leitor existente também consulta essa chave e aceita somente um instante com timezone. (app/chamados/services/trilha_reabertura.py:57-64)

A fragilidade está na **seleção da última trilha**. O roteiro aceita qualquer edição de colaborador cujo estado posterior seja desligado e sobrescreve a anterior. A correspondência da data de demissão é verificada posteriormente. (x_1_sonda_f4.py:130-151,193-203)

Consequentemente, os nulos podem representar chave ausente, valor inválido ou seleção de uma edição posterior que omitiu a chave. Qual dessas causas ocorreu em produção permanece [nao verificado].

O carimbo `criado_em` da trilha tem significado próprio. O instante da efetivação é capturado antes da execução do ato, dentro da transação. (app/core/models.py:307; app/colaboradores/services/desligamento.py:156-185)

## 4. ENTRADA-DE-OBRA

| Pergunta | Resposta | Fonte |
|---|---|---|
| **JÁ FAZ?** | Parcialmente. T4.2 classifica a leitura. O gerador ainda cria pela vigência do vínculo, sem guarda de desligamento e batida própria. | app/escala/services/leitor_celula.py:39-66; app/ponto/portas/celula.py:1453-1473 |
| **QUANTO AFETA?** | 4 colabs, 214 colab-dias candidatos, 130 com `trabalha=True`, zero em competências atualmente exportadas. | x_3_celulas_depois.txt:1-214 |
| **Dinheiro errado exportado** | Nenhum demonstrado. Valor monetário efetivo [nao verificado]. | x_3_celulas_depois.txt:1-214 |
| **CABE NA ORIGEM?** | Possivelmente cadastro. A porta de desligamento deixa vínculos com início posterior à demissão para resolução cadastral. A vigência dos quatro vínculos geradores ao nascer [nao verificado]. | app/colaboradores/services/vinculo.py:883-893,666-679 |

A lista candidata ao DP contém os PKs **393, 970, 510 e 41**. (x_3_celulas_depois.txt:1-214)

Esse estrato, isoladamente, fica abaixo do limite de dez colaboradores da ENTRADA-DE-OBRA. Entretanto, as outras 4.847 células anteriores à última trilha podem ter nascido depois de uma efetivação anterior. A cronologia delas permanece indeterminada. (CLAUDE.md:233-238; x_1_sonda_f4.py:148-151,205-218)

**Decisão da fatia 4/4: refazer a sonda antes de encerrar ou abrir construtor.** A obrigação de impedir o nascimento sem batida já está escrita no contrato. (app/docs/CORTES.md:888,893)

## 5. Conserto mínimo do roteiro

Primeiro, corrigir a contagem, preservando a medida qualificada pelo ato e tornando visível a cronologia desconhecida. (x_1_sonda_f4.py:454-513)

```diff
     apos_carimbo = [
         r for r in sem_batida
+        if r["relacao_carimbo"] == "depois"
+    ]
+
+    apos_carimbo_ato = [
+        r for r in sem_batida
         if r["cronologia_nascimento"] == "depois_do_carimbo"
     ]

@@
         "sem_batida_apos_carimbo": resumir(apos_carimbo),
+        "sem_batida_apos_carimbo_ato": resumir(apos_carimbo_ato),
+        "por_relacao_carimbo": estratificar(
+            sem_batida, ("relacao_carimbo",),
+        ),
+        "cronologia_incompleta": any(
+            r["cronologia_nascimento"] == NV for r in sem_batida
+        ),
```

Segundo, recuperar a evidência necessária para identificar o ato, emitindo os campos estruturados das trilhas candidatas antes de sobrescrevê-las. (x_1_sonda_f4.py:134-151; app/colaboradores/services/desligamento.py:262-266)

```diff
         "valor_depois__efetivado_em",
+        "valor_depois",
+        "valor_antes__situacao",
     )

     for linha in linhas:
+        depois = linha["valor_depois"] or {}
+        emitir("TRILHA ", {
+            "colab_pk": linha["objeto_id"],
+            "trilha_pk": linha["pk"],
+            "carimbo": iso(linha["criado_em"]),
+            "situacao_antes": linha["valor_antes__situacao"],
+            "data_demissao": depois.get("data_demissao"),
+            "tem_efetivado_em": "efetivado_em" in depois,
+            "efetivado_em": iso(instante(depois.get("efetivado_em"))),
+            "historico_vinculo_id": depois.get("historico_vinculo_id"),
+        })
         ultimas[linha["objeto_id"]] = linha
```

Na nova leitura, associar o ato estruturado ao `HistoricoVinculo` do episódio corrente, considerando eventuais reativações. A ausência de comprovação conserva a cronologia indeterminada. (app/colaboradores/services/desligamento.py:260-266,315-339; app/colaboradores/models.py:570-584)

O diff é apenas proposto, com execução [nao verificado]. Nenhum arquivo alterado.

## 21/12 09:07 · sessao 56ea92d31a97 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

## DIA-DA-BATIDA-JUIZ-UNICO — grupo (a), volta 2

Correção construída em [cinco arquivos autorizados](escala/utils.py). Certificação integral pendente.

| Regressão | Correção |
|---|---|
| C1 | Fatiamento AST ajustado, com as asserções preservadas. `escala/tests/test_dia_batida_c1.py:136-152` |
| C2 | Saída legada já pareada deixa de ser regularizável, preservando a cobrança da saída genuinamente órfã. `chamados/services/disputa_emissao.py:786-826` |
| C3 e os dois vermelhos adicionais | A sobra alinhada conserva sua linha e a reconciliação procura a ocorrência por identidade. `escala/utils.py:1960-2001,2112-2149` |

## RED e controles

Execução local em memória, com os corpos reais das funções e injeção da fonte da base pelo `FONTES_MUTADAS` (`chamados/tests/e4_catracas.py:6-9`).

| Prova | Resultado |
|---|---|
| RED original sobre `5a7e7f6c6` | 4 testes, 11 falhas de asserção |
| RED das duas novas provas sobre `fff4262de` | 2 testes, 3 falhas, 0 erros |
| Cura em memória de disputa, grade e vigia | 6 testes, **OK** | [nao verificado]
| C1 — módulo completo | 10 testes, **OK** | [nao verificado]
| Duas catracas em memória | 54 testes, **OK** | [nao verificado]

Referências dos RED: `chamados/tests/test_cross_meianoite_nucleo.py:59-116`, `escala/tests/test_razao_sobra_fonte.py:86-198`, `ponto/tests/test_vigia_pareador_celula.py:18-45`.

A reprodução em memória da fixture da parcial retornou `['23:45']`, identidade da S correta e `periodo_parcial='fora'`. `ponto/tests/test_parcial_borda_v2_direcao.py:215-268`.

## Mutantes

Os 11 mutantes executados em memória morreram por falhas de asserção.

- **M_disputa** — restaura as datas civis.
- **M_grade** — devolve a sobra livre à linha civil.
- **M_sobra** — desloca a sobra alinhada para a data civil.
- **M_reconc** — procura a saída na linha seguinte.
- **M_vigia** — restaura o leitor da base.
- **M_mapa** — descarta a projeção por PK.
- **M_lote / M_avulsa** — omitem a entrega do mapa pelo julgamento.
- **M_C2** — remove o reconhecimento da saída legada.
- **M_C2_controle** — remove a proteção da saída genuinamente órfã.
- **M_C3** — restaura a redistribuição indevida das sobras alinhadas de `fff4262de`.

Sítios dos mutantes em `chamados/services/disputa_emissao.py:804-824`, `escala/utils.py:1968-2001,2112-2149`, `ponto/turnos.py:1883-1886,3116-3133,3384-3396` e `ponto/services/vigia_pareador_celula.py`.

A baixa de três J permanece (`ponto/tests/test_contract_no_batida_date.py:405-406`).

## Execução pendente

```text
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest escala.tests.test_dia_batida_c1
Ran 10 tests — OK

ruff check <cinco Python alterados>
ruff: command not found

PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings_test <módulos do brief e regressões>
ModuleNotFoundError: No module named 'django.core'
```

Recorte Django, Ruff, DIFF das competências e opus final [nao verificado]. Os cinco arquivos compilam e `git diff --check` passou. [nao verificado]

## Entrega ao wrapper

**Base:** `fff4262de11ec98dbc3a8189e9086976c9ed8eaa`

**Hash do diff:** `a57b851aabe9094f4229ae2c5b5f87000a20c119`

Commit novo e respectivo SHA [nao verificado]. A escrita do commit está vedada nas regras do wrapper deste despacho. [nao verificado]

```text
LEI-AKITA: origem=disputa_emissao.py:786 e escala/utils.py:1960, testemunha=turnos.py:2214 e mapa por identidade da sobra, RED=test_fabrica_distingue_saida_legada_fechada_da_saida_orfa_do_dia e test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua, quem-mais-le=pergunta_no_app.py:176 e cartorio.py:818,1388, juizes novos=0, padrao=juiz unico / escritor unico
```

**Perguntas de lei: 0.**

## 21/12 09:07 · sessao 6d7255856ab4 · - · - · origem=Ronald (tmux)

RESUMO: lista+roteiro | proximo: corrida f4 por bin/sonda_leitura.sh | onde: app/ponto/portas/celula.py:1415-1473

## 1. Lista ao DP — fatia 3/4

A projeção x_2 fornecida cobre integralmente a empresa 2, com **138 dias positivos e 80.220 minutos**. Faltam as linhas individuais da empresa 4, que responde pelos outros 184 dias e 78.370 minutos. (`x_2_dias_previsto_positivo.txt:2-140`, `x_1_leitura_f3.md:46-48`.)

| Colab PK | Empresa PK | Primeiro positivo | Último positivo | Dias | Minutos | Classe O66 | Passado/hoje/futuro | Universo folha | Fonte x_2 |
|---:|---:|---|---|---:|---:|---|---|---|---|
| 305 | 2 | 21/09/26 | 20/10/26 | 30 | 12.600 | pos_demissao_cura | 30/0/0 | 0/30 | 2-31 |
| 393 | 2 | 22/09/26 | 20/01/27 | 61 | 36.600 | pos_demissao_cura | 45/1/15 | 0/61 | 32-46,49-63,79-93,109-124 |
| 970 | 2 | 20/10/26 | 20/01/27 | 47 | 31.020 | pos_demissao_cura | 31/1/15 | 1/47, em 20/10 | 48,64-78,94-108,125-140 |

**Saldo sem identificação individual:** empresa 4, dois colaboradores, classe `pos_demissao_dp`, 184 dias, 78.370 minutos, sendo 136 dias passados, dois hoje e 46 futuros. Ambos fora do universo mensal da folha nos dias positivos. PKs e datas extremas individuais [nao verificado]. (`x_1_leitura_f3.md:34-38,46-48,96-98`, `x_2_dias_previsto_positivo.txt:2-140`.)

### Faltas decididas — 10/2026

| Colab PK | Empresa PK | Dia | Falta decidida | Previsto atual | Competência | Fonte |
|---:|---:|---|---:|---:|---|---|
| 954 | 2 | 05/10/2026 | 440 min | 0 min | Paga | x_2:47; x_1:85 |
| [nao verificado] | 4 | [nao verificado] | 420 min | Positivo | Aberta | x_1:84 |

As referências aos anexos nesta resposta numeram o texto colado a partir de sua primeira linha.

### Encaminhamento ao DP

> Conferir, pelos PKs informados, a situação cadastral, a data da demissão e as datas de início e fim dos vínculos de escala, inclusive vínculos futuros. Conferir as duas faltas decididas preservando a lavratura e o passivo da O66. (`app/colaboradores/models.py:323-325`, `app/escala/models.py:1007-1013`, `app/docs/CORTES.md:888-893`.)

- **Tela do colaborador:** `/colaboradores/<pk>/editar/`. (`app/config/urls.py:26`, `app/colaboradores/urls.py:50`, `app/templates/colaboradores/editar.html:269-294`.)
- **Painel do vínculo:** `/colaboradores/vincular/<pk>/painel/`. (`app/colaboradores/urls.py:12`, `app/colaboradores/views.py:269-335`.)
- **Porta de correção do encerramento:** `encerrar_vinculo(ec, data_fim, autor=..., motivo=...)`, pelo responsável autorizado, com validação e trilha. A ação de desvincular disponível na tela fixa o encerramento em hoje. Tela específica para corrigir retroativamente apenas `data_fim` [nao verificado]. (`app/colaboradores/services/vinculo.py:854-880`, `app/escala/views.py:490-514`.)

Para completar a lista ao DP, faltam as linhas DIA da empresa 4 na projeção x_2. [nao verificado]

## 2. A fatia 4/4 já pode fechar?

**Ainda não.** A ENTRADA-DE-OBRA exige a incidência medida da classe que se pretende corrigir. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:757,927`.)

O estoque posterior sem batida própria é calculável com os números existentes. (`x_1_leitura_f3.md:20-24,129`.)

| Competência | Células posteriores | Dias com batida própria e célula | Células sem batida própria |
|---|---:|---:|---:|
| 10/2026 | 1.666 | 21 | 1.645 |
| 11/2026 | 1.773 | 8 | 1.765 |
| 12/2026 | 1.330 | 1 | 1.329 |
| 01/2027 | 322 | 0 | 322 |
| **Total** | **5.091** | **30** | **5.061** |

Fonte: `x_1_leitura_f3.md:20-24,129`.

A cronologia de nascimento dessas 5.061 células, sua relação com a gravação do desligamento e com o pouso da 2/4 estão [nao verificado]. [nao verificado]

### Constatações para o método f4

- **Nascimento:** `CelulaDia.gerada_em`, campo `DateTimeField(auto_now_add=True)`. (`app/escala/models.py:1860`.)
- **Escritor:** o comando `gerar_celulas` chama `gerar_celulas_periodo`, que cria a célula com `origem='gerada'`. A guarda exige cobertura do vínculo. O predicado T4.2 ainda não é chamado nesse nascimento, permitindo a criação quando o vínculo cadastral indevidamente cobre o dia posterior. (`app/ponto/management/commands/gerar_celulas.py:337-357`, `app/ponto/portas/celula.py:1415-1473`, `app/escala/alimentacao.py:213-224`.)
- **Origem:** geração e regeneração gravam igualmente `origem='gerada'`. A edição pode criar uma célula ou alterar a origem de uma existente. A identificação de criação pela edição usa a trilha `editar_dia` com `valor_antes=None`. O escritor automático exato permanece [nao verificado] quando os dois caminhos são indistinguíveis. (`app/ponto/portas/celula.py:343-348,648-655,742-772,1467-1473`.)
- **Gravação do desligamento:** a trilha estrita registra `efetivado_em`, anterior à escrita, e `historico_vinculo_id`, cujo `HistoricoVinculo.criado_em` é posterior à escrita. O intervalo entre esses carimbos fica indeterminado. (`app/colaboradores/services/desligamento.py:184,230-266`, `app/colaboradores/models.py:584`.)
- **Batida própria:** o dia é atribuído pela mesma autoridade consumida pela O143. O corte adicional no instante da criação usa as batidas atualmente apuráveis até aquele horário. A situação histórica de aprovação das batidas e os nascimentos de células posteriormente excluídas estão [nao verificado]. (`app/ponto/turnos.py:2992-3024,3380-3383`, `app/escala/services/previsto_cego.py:150-170`.)

## 3. Roteiro Python completo — f4

Para execução pelo `bin/sonda_leitura.sh <arquivo.py>`, em PROD. O roteiro consulta as tabelas persistidas de histórico e auditoria, emprega as travas do x_3 e emite somente identificadores, datas, classificações e contagens. (`bin/sonda_leitura.sh:4,38-58,235-240`, `app/core/models.py:285-308`.)

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — medida_f4.

LEI-AKITA 8: CLAUDE.md:29-30.
ENTRADA-DE-OBRA: CLAUDE.md:233-238.
Pouso 2/4: app/docs/RELATO.md:1300.

Mede células existentes de dia posterior ao desligamento
efetivado, com e sem batida própria atribuída pelo juiz.

Distingue estoque anterior, nascimento posterior à gravação
do desligamento e nascimento posterior ao pouso da 2/4. [nao verificado]

Não reconstrói células excluídas nem o estado histórico de
aprovação das batidas: [nao verificado].

Execução em PROD: [nao verificado].
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import (
    Colaborador,
    Empresa,
    HistoricoVinculo,
)
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import (
    celulas_do_periodo,
    folgas_do_periodo,
)
from escala.services.leitor_celula import (
    dia_posterior_ao_desligamento,
)
from escala.utils import minutos_previstos_do_dia
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela


[nome] = {
    "posterior": "app/escala/services/leitor_celula.py:39-46",
    "desligado": "app/colaboradores/services/desligamento.py:27-54",
    "janela": "app/ponto/janelas.py:54-69",
    "celulas": "app/escala/alimentacao.py:54-80",
    "criacao": "app/escala/models.py:1860",
    "unicidade": "app/escala/models.py:1991-1998",
    "origem_atual": "app/escala/models.py:1848-1849",
    "gerador": "app/ponto/portas/celula.py:1415-1473",
    "regenerador": "app/ponto/portas/celula.py:343-348",
    "edicao": "app/ponto/portas/celula.py:648-655,742-772",
    "guarda_vigencia": "app/escala/alimentacao.py:213-224",
    "comando_gerador": (
        "app/ponto/management/commands/gerar_celulas.py:337-357"
    ),
    "trilha_desligamento": (
        "app/colaboradores/services/desligamento.py:184,230-266"
    ),
    "leitor_trilha": (
        "app/chamados/services/trilha_reabertura.py:45-65"
    ),
    "historico": "app/colaboradores/models.py:548-589",
    "auditoria": "app/core/models.py:285-308",
    "batida": "app/ponto/turnos.py:3295-3318,3380-3383",
    "batida_limite": "app/ponto/turnos.py:2992-3024",
    "o143": "app/escala/services/previsto_cego.py:150-170",
    "previsto": "app/escala/utils.py:2395-2436",
    "universo": "app/ponto/services/fechamento.py:505-565",
    "marcos": "app/ponto/services/fechamento.py:1880-1905",
    "entrega": "app/folha/export.py:668-692",
    "pouso": "app/docs/RELATO.md:1300", [nao verificado]
    "fuso": "app/config/settings/base.py:94-96",
    "travas": "bin/sonda_leitura.sh:38-58,235-240",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

CRONOLOGIAS = (
    "antes_da_gravacao",
    "depois_da_gravacao",
    "intervalo_indeterminado",
    "sem_trilha_validada",
)

POUSO = ( [nao verificado]
    "antes",
    "minuto_indeterminado",
    "depois",
    "indeterminado",
)

ORIGENS = (
    "editada_com_trilha_de_nascimento",
    "gerar_celulas_ou_regenerar",
    "indeterminada",
)

REGISTROS = []
FALHAS = defaultdict(Counter)


def emitir(prefixo, dados):
    print(
        prefixo + json.dumps(
            dados,
            ensure_ascii=False,
            allow_nan=False,
        ),
        flush=True,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura e supressão de saída incidental.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        FALHAS[ref["competencia"]][alvo] += 1
        emitir("NAO_MEDIU ", {
            **ref,
            "alvo": alvo,
            "excecao": type(exc).__name__,
            "fonte": [nome][alvo],
            "resultado": "[nao verificado]",
        })
        return None


def iso(valor):
    return valor.isoformat() if valor is not None else None


def datas(ini, fim):
    return [
        ini + timedelta(days=i)
        for i in range((fim - ini).days + 1)
    ]


def aware(valor):
    return valor is not None and timezone.is_aware(valor)


def trilha_desligamento(pessoa):
    # Mesmo predicado e seleção cronológica do leitor existente.
    # app/chamados/services/trilha_reabertura.py:45-65
    evento = (
        LogAuditoria.objects.filter(
            esta_desligado(
                filtro=True,
                relacao="valor_depois",
            ),
            modelo="Colaborador",
            objeto_id=pessoa.pk,
            acao="editar",
        )
        .order_by("-criado_em", "-pk")
        .values("pk", "criado_em", "valor_depois")
        .first()
    )

    if evento is None:
        return {"estado": "sem_evento"}

    depois = evento["valor_depois"] or {}

    # Validação do evento contra o cadastro atual.
    if depois.get("data_demissao") != iso(pessoa.data_demissao):
        return {"estado": "evento_diverge_do_cadastro"}

    texto = depois.get("efetivado_em")
    inicio = parse_datetime(texto) if isinstance(texto, str) else None
    historico_pk = depois.get("historico_vinculo_id")

    if not aware(inicio) or not historico_pk:
        return {"estado": "evento_incompleto"}

    historico = (
        HistoricoVinculo.objects.filter(
            pk=historico_pk,
            colaborador_id=pessoa.pk,
            data=pessoa.data_demissao,
            motivo="desligamento",
        )
        .values("pk", "criado_em")
        .first()
    )

    if historico is None:
        return {"estado": "historico_ausente"}

    fim = historico["criado_em"]
    auditoria = evento["criado_em"]

    if not (
        aware(fim)
        and aware(auditoria)
        and inicio <= fim <= auditoria
    ):
        return {"estado": "cronologia_inconsistente"}

    return {
        "estado": "validada",
        "efetivado_em": inicio,
        "historico_criado_em": fim,
        "auditoria_criada_em": auditoria,
        "historico_pk": historico["pk"],
        "auditoria_pk": evento["pk"],
    }


def momento_desligamento(criacao, trilha):
    # Os limites circundam o save cadastral.
    # app/colaboradores/services/desligamento.py:184,230-266
    if not aware(criacao) or trilha.get("estado") != "validada":
        return "sem_trilha_validada"

    if criacao < trilha["efetivado_em"]:
        return "antes_da_gravacao"

    if criacao > trilha["historico_criado_em"]:
        return "depois_da_gravacao"

    return "intervalo_indeterminado"


def momento_pouso(criacao, inicio, fim):
    # RELATO:1300 informa o minuto 08:38.
    if not aware(criacao):
        return "indeterminado"

    if criacao < inicio:
        return "antes"

    if criacao >= fim:
        return "depois"

    return "minuto_indeterminado"


def primeiras_edicoes(celulas):
    eventos = (
        LogAuditoria.objects.filter(
            modelo="CelulaDia",
            acao="editar_dia",
            objeto_id__in=[c.pk for c in celulas],
        )
        .order_by("objeto_id", "criado_em", "pk")
        .values(
            "objeto_id",
            "valor_antes",
            "valor_depois",
        )
    )

    primeiras = {}

    for evento in eventos:
        primeiras.setdefault(evento["objeto_id"], evento)

    return primeiras


def origem_nascimento(celula, edicoes):
    # A primeira edição distingue nascimento de alteração.
    # app/ponto/portas/celula.py:742-772
    if edicoes is None:
        return "indeterminada"

    evento = edicoes.get(celula.pk)

    if evento is None:
        if celula.origem == "gerada":
            return "gerar_celulas_ou_regenerar"

        return "indeterminada"

    antes = evento["valor_antes"]
    depois = evento["valor_depois"] or {}

    if antes is None and depois.get("origem") == "editada":
        return "editada_com_trilha_de_nascimento"

    if isinstance(antes, dict) and antes.get("origem") == "gerada":
        return "gerar_celulas_ou_regenerar"

    return "indeterminada"


def estrato_batida(contagem):
    if contagem is None:
        return "indeterminada"

    return "propria" if contagem > 0 else "sem_batida"


def medir_batidas(carga, pessoa, ate):
    return Counter(
        carga.dia_das_batidas(
            pessoa,
            ate=ate,
        ).values()
    )


def medir_cortes_de_criacao(carga, pessoa, posteriores, agora):
    # A mesma autoridade, com corte temporal adicional.
    por_instante = {}
    por_dia = {}

    for dia, celula in posteriores:
        instante = celula.gerada_em

        if not aware(instante) or instante > agora:
            por_dia[dia] = None
            continue

        if instante not in por_instante:
            por_instante[instante] = medir_batidas(
                carga, pessoa, instante,
            )

        por_dia[dia] = por_instante[instante].get(dia, 0)

    return por_dia


def medir_previsto(pessoa, ini, fim, posteriores, celulas):
    escalas = list(
        pessoa.escalas.select_related("tipo_escala")
    )

    folgas = folgas_do_periodo(
        [e.pk for e in escalas], ini, fim,
    )

    return {
        dia: minutos_previstos_do_dia(
            pessoa,
            dia,
            celulas=celulas,
            folgas=folgas,
            escalas=escalas,
        )
        for dia, _ in posteriores
    }


def sondar(
    pessoa, comp, ini, fim, entrega, universo,
    agora, pouso_ini, pouso_fim,
):
    ref = {
        "empresa_pk": pessoa.empresa_id,
        "colab_pk": pessoa.pk,
        "competencia": comp,
    }

    dias = tentar(
        ref,
        "posterior",
        lambda: {
            d for d in datas(ini, fim)
            if dia_posterior_ao_desligamento(pessoa, d)
        },
    )

    if not dias:
        return

    celulas = tentar(
        ref,
        "celulas",
        lambda: celulas_do_periodo([pessoa.pk], ini, fim),
    )

    if celulas is None:
        return

    posteriores = sorted(
        (dia, celula)
        for (colab_pk, dia), celula in celulas.items()
        if colab_pk == pessoa.pk and dia in dias
    )

    if not posteriores:
        return

    carga = tentar(
        ref,
        "batida",
        lambda: CargaDaJanela([pessoa], ini, fim),
    )

    atuais = cortes = None

    if carga is not None:
        atuais = tentar(
            ref,
            "batida",
            lambda: medir_batidas(carga, pessoa, agora),
        )

        cortes = tentar(
            ref,
            "batida_limite",
            lambda: medir_cortes_de_criacao(
                carga, pessoa, posteriores, agora,
            ),
        )

    trilha = tentar(
        ref,
        "trilha_desligamento",
        lambda: trilha_desligamento(pessoa),
    )

    if trilha is None:
        trilha = {"estado": "falha_da_leitura"}

    edicoes = tentar(
        ref,
        "edicao",
        lambda: primeiras_edicoes(
            [celula for _, celula in posteriores]
        ),
    )

    previsto = tentar(
        ref,
        "previsto",
        lambda: medir_previsto(
            pessoa, ini, fim, posteriores, celulas,
        ),
    )

    for dia, celula in posteriores:
        antes_agora = (
            atuais.get(dia, 0)
            if atuais is not None else None
        )

        antes_criacao = (
            cortes.get(dia)
            if cortes is not None else None
        )

        criacao = celula.gerada_em

        linha = {
            **ref,
            "dia": iso(dia),
            "celula_pk": celula.pk,
            "data_demissao": iso(pessoa.data_demissao),
            "gerada_em": iso(criacao),
            "trabalha": celula.trabalha,
            "origem_atual": (
                celula.origem
                if celula.origem in ("gerada", "editada")
                else "outra"
            ),
            "origem_nascimento": origem_nascimento(
                celula, edicoes,
            ),
            "batidas_proprias": antes_agora,
            "batida": estrato_batida(antes_agora),
            "batidas_ate_geracao": antes_criacao,
            "batida_ate_geracao": estrato_batida(antes_criacao),
            "estado_trilha": trilha["estado"],
            "efetivado_em": iso(trilha.get("efetivado_em")),
            "historico_criado_em": iso(
                trilha.get("historico_criado_em")
            ),
            "auditoria_criada_em": iso(
                trilha.get("auditoria_criada_em")
            ),
            "historico_pk": trilha.get("historico_pk"),
            "auditoria_pk": trilha.get("auditoria_pk"),
            "momento_desligamento": momento_desligamento(
                criacao, trilha,
            ),
            "momento_pouso": momento_pouso(
                criacao, pouso_ini, pouso_fim,
            ),
            "previsto_min": (
                previsto[dia]
                if previsto is not None else None
            ),
            "entrega": entrega,
            "universo_folha": (
                pessoa.pk in universo
                if universo is not None else None
            ),
        }

        REGISTROS.append(linha)
        emitir("CELULA ", linha)


def resumir(linhas):
    valores = [
        r["previsto_min"]
        for r in linhas
        if r["previsto_min"] is not None
    ]

    return {
        "celulas": len({r["celula_pk"] for r in linhas}),
        "colabs": len({r["colab_pk"] for r in linhas}),
        "dias_colab": len({
            (r["colab_pk"], r["dia"]) for r in linhas
        }),
        "trabalha": sum(r["trabalha"] is True for r in linhas),
        "folga": sum(r["trabalha"] is False for r in linhas),
        "previsto_min_conhecido": sum(valores),
        "celulas_sem_medida_previsto": len(linhas) - len(valores),
    }


def por(linhas, campo, rotulos):
    return {
        rotulo: resumir([
            r for r in linhas if r[campo] == rotulo
        ])
        for rotulo in rotulos
    }


def estratificar(linhas):
    campos = (
        "

[truncado em 20000 de 29359 caracteres]

## 21/12 09:06 · sessao b3529b612d9d · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: lista+roteiro | proximo: DP recebe lista e PROD roda f4 | onde: app/ponto/portas/celula.py:1467-1473

## 1. Lista ao DP — fatia 3/4

Os números abaixo abrangem exclusivamente os dias de previsto positivo. As referências a x_2 contam o cabeçalho do anexo como linha 1.

| colab_pk | empresa_pk | Primeiro dia | Último dia | Dias | Minutos | classe_o66 | Passado/hoje/futuro | Universo folha | Fonte |
|---:|---:|---|---|---:|---:|---|---|---|---|
| 305 | 2 | 21/09/26 | 20/10/26 | 30 | 12.600 | pos_demissao_cura | 30/0/0 | Não | x_2:2-31 |
| 393 | 2 | 22/09/26 | 20/01/27 | 61 | 36.600 | pos_demissao_cura | 45/1/15 | Não | x_2:32-46,49-63,79-93,109-124 |
| 970 | 2 | 20/10/26 | 20/01/27 | 47 | 31.020 | pos_demissao_cura | 31/1/15 | Sim, 1 dia/660 min | x_2:48,64-78,94-108,125-140 |
| 41 | 4 | 21/09/26 | 20/01/27 | 100 | 43.090 | pos_demissao_dp | 74/1/25 | Não | x_2:141-165,187-211,233-256,277-302 |
| 510 | 4 | 21/09/26 | 20/01/27 | 84 | 35.280 | pos_demissao_dp | 62/1/21 | Não | x_2:166-186,212-232,257-276,303-324 |
| **Total** | | | | **322** | **158.590** | | **242/4/76** | **1 dia/660 min** | x_2:2-324 |

### Duas faltas decididas — competência 10/2026

| colab_pk | empresa_pk | Dia | Falta decidida (min) | Previsto atual (min) | Universo folha | Marco | Fonte |
|---:|---:|---|---:|---:|---|---|---|
| 954 | 2 | 05/10/26 | 440 | 0 | Sim | Paga | x_2:47; x_1:53,59 |
| 510 | 4 | 08/10/26 | 420 | 420 | Não | Aberta | x_2:179; x_1:53,59 |

### Texto para o DP

> Conferir pelos PKs acima a data de desligamento efetivado e as vigências das escalas cadastradas. Verificar vínculos que ainda cobrem dias posteriores à demissão, inclusive vínculos cadastrados para começar depois dela. Conferir também as duas faltas decididas de outubro, preservando as decisões existentes.

Autoridades cadastrais em `app/colaboradores/models.py:323-325`, `app/escala/models.py:1007-1013` e `app/colaboradores/services/vinculo.py:883-893`.

**Portas existentes**

- Consultar **Editar Colaborador**, por PK. A tela apresenta o desligamento e a respectiva data. `app/colaboradores/urls.py:50-53`, `app/templates/colaboradores/editar.html:269-285`.
- Encaminhar a correção de vigência remanescente pela porta `encerrar_vinculo`, que valida a data de fim e grava antes/depois. `app/colaboradores/services/vinculo.py:854-880`.
- Para vínculos futuros que nunca vigoraram, existe a porta `absorver_vigencias_posteriores`. A aplicabilidade aos cinco casos depende da conferência cadastral. `app/colaboradores/services/vinculo.py:784-851`.
- As ocorrências com batida própria dispõem do encaminhamento C14 existente. `app/escala/services/previsto_cego.py:150-170`.

**Fatia 3/4 encerrada sem construtor**, conforme a medida anterior e a ENTRADA-DE-OBRA. `CLAUDE.md:233-238`, x_1:35,46-57.

## 2. Método da sonda f4

### Autoridades e limites da medição

| Pergunta | Autoridade | Fonte |
|---|---|---|
| Quando nasceu a célula? | `CelulaDia.gerada_em`, campo `auto_now_add` preservado durante regenerações | `app/escala/models.py:1860-1875` |
| O dia é posterior ao desligamento efetivado? | `dia_posterior_ao_desligamento` | `app/escala/services/leitor_celula.py:39-46` |
| Tem batida própria atribuída ao dia? | `CargaDaJanela.dia_das_batidas` | `app/ponto/turnos.py:3380-3383` |
| Quando ocorreu a efetivação? | `LogAuditoria.valor_depois.efetivado_em` e `criado_em` | `app/colaboradores/services/desligamento.py:260-266`, `app/core/models.py:307` |
| Qual foi a origem? | `CelulaDia.origem` e trilha `editar_dia` | `app/escala/models.py:1848-1849`, `app/ponto/portas/celula.py:742-769` |

**A guarda T4.2 ainda não corta o nascimento no gerador.** O comando `gerar_celulas` chama `gerar_celulas_periodo`. A porta consulta a vigência da escala e cria a célula ausente sem consultar o predicado T4.2 ou a batida própria. `app/ponto/management/commands/gerar_celulas.py:349`, `app/ponto/portas/celula.py:1415-1473`.

Há três ressalvas relevantes.

- `origem='gerada'` é compartilhada pelo gerador e pela regeneração de vínculo. A atribuição exclusiva ao comando `gerar_celulas` está [nao verificado]. `app/ponto/portas/celula.py:345-346,1468-1473`.
- Uma célula editada pode ter nascido automaticamente. A primeira trilha `editar_dia`, com `valor_antes=None`, identifica o nascimento pela edição humana. `app/ponto/portas/celula.py:648-655,742-769`.
- A sonda mede nascimentos das células ainda existentes, com ausência de batida pela apuração corrente. Células posteriormente apagadas e a situação histórica exata das batidas no instante do nascimento estão [nao verificado]. `app/escala/alimentacao.py:54-81`, `app/ponto/turnos.py:2992-3024,3158-3163,3380-3383`.

O instante `efetivado_em` antecede a escrita do cadastro, e o carimbo da auditoria sucede a cascata. A sonda apresenta ambos e identifica o intervalo do próprio ato como indeterminado. O instante exato do commit está [nao verificado]. `app/colaboradores/services/desligamento.py:156-185,230-266`.

### Roteiro Python completo

Entregue em texto para execução posterior pelo `bin/sonda_leitura.sh`, com as travas do x_3. Execução em PROD [nao verificado].

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — f4.

ENTRADA-DE-OBRA: CLAUDE.md:233-238.
Contrato: app/docs/CORTES.md:887-894.
LEI-AKITA 8: CLAUDE.md:29-30.

Medida de nascimentos sobreviventes em dias posteriores ao
desligamento efetivado, sem batida própria na apuração corrente.

Execução exclusivamente leitora, pelo bin/sonda_leitura.sh.
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import celulas_do_periodo
from escala.services.leitor_celula import (
    _fora,
    dia_posterior_ao_desligamento,
)
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela


NV = "[nao verificado]"

[nome] = {
    "posterior": "app/escala/services/leitor_celula.py:39-46",
    "o66": "app/escala/services/leitor_celula.py:49-67",
    "celulas": "app/escala/alimentacao.py:54-81",
    "criacao": "app/escala/models.py:1860-1875",
    "origem": "app/escala/models.py:1848-1854",
    "gerador": "app/ponto/portas/celula.py:1415-1473",
    "command": "app/ponto/management/commands/gerar_celulas.py:349",
    "regenerador": "app/ponto/portas/celula.py:345-346",
    "edicao": "app/ponto/portas/celula.py:742-769",
    "estado_edicao": "app/ponto/portas/celula.py:648-655",
    "desligado": "app/colaboradores/services/desligamento.py:27-46",
    "efetivacao": "app/colaboradores/services/desligamento.py:230-266",
    "leitura_efetivacao": "app/chamados/services/trilha_reabertura.py:45-64",
    "trilha": "app/core/models.py:296-307",
    "batidas": "app/ponto/turnos.py:3380-3383",
    "janela": "app/ponto/janelas.py:66-69",
    "folha": "app/ponto/services/fechamento.py:505-566",
    "marcos": "app/ponto/services/fechamento.py:1880-1906",
    "travas": "bin/sonda_leitura.sh:39-59,235-240",
    "entrada": "CLAUDE.md:233-238",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

# Marco informado no enunciado. Segundos do pouso: NV. [nao verificado]
POUSO_INICIO = datetime(
    2026, 12, 21, 8, 38,
    tzinfo=ZoneInfo("America/Sao_Paulo"),
)
POUSO_FIM = POUSO_INICIO + timedelta(minutes=1)

REGISTROS = []
FALHAS = Counter()


def emitir(prefixo, dados):
    print(
        prefixo + json.dumps(
            dados, ensure_ascii=False, allow_nan=False,
        ),
        flush=True,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura. Mesmo padrão de proteção do x_3.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        FALHAS[alvo] += 1
        emitir("NAO_MEDIU ", {
            **ref,
            "alvo": alvo,
            "fonte": [nome][alvo],
            "excecao": type(exc).__name__,
            "resultado": NV,
        })
        return None


def instante(valor):
    if isinstance(valor, str):
        valor = parse_datetime(valor)

    if isinstance(valor, datetime) and timezone.is_aware(valor):
        return valor

    return None


def iso(valor):
    return valor.isoformat() if valor is not None else None


def ler_efetivacoes(ids):
    # Mesma autoridade e ordenação do leitor existente:
    # chamados/services/trilha_reabertura.py:45-64.
    ultimas = {}

    linhas = LogAuditoria.objects.filter(
        esta_desligado(filtro=True, relacao="valor_depois"),
        modelo="Colaborador",
        acao="editar",
        objeto_id__in=ids,
    ).order_by("criado_em", "pk").values(
        "pk",
        "objeto_id",
        "criado_em",
        "valor_depois__data_demissao",
        "valor_depois__efetivado_em",
    )

    for linha in linhas:
        ultimas[linha["objeto_id"]] = linha

    return ultimas


def ler_primeiras_edicoes(ids):
    primeiras = {}

    linhas = LogAuditoria.objects.filter(
        modelo="CelulaDia",
        acao="editar_dia",
        objeto_id__in=ids,
    ).order_by("criado_em", "pk").values(
        "pk",
        "objeto_id",
        "criado_em",
        "valor_antes",
        "valor_depois__origem",
    )

    for linha in linhas:
        primeiras.setdefault(linha["objeto_id"], linha)

    return primeiras


def comparar(a, b):
    if a is None or b is None:
        return NV

    if a < b:
        return "antes"

    if a > b:
        return "depois"

    return "igual"


def cronologia(celula, pessoa, evento):
    nascimento = instante(celula.gerada_em)
    efetivacao = carimbo = None
    trilha_pk = None

    # Associação ao desligamento que consta no cadastro corrente.
    if (
        evento is not None
        and evento["valor_depois__data_demissao"]
        == pessoa.data_demissao.isoformat()
    ):
        efetivacao = instante(
            evento["valor_depois__efetivado_em"]
        )
        carimbo = instante(evento["criado_em"])
        trilha_pk = evento["pk"]

    relacao = NV

    if (
        nascimento is not None
        and efetivacao is not None
        and carimbo is not None
        and efetivacao <= carimbo
    ):
        if nascimento < efetivacao:
            relacao = "antes_da_efetivacao"
        elif nascimento > carimbo:
            relacao = "depois_do_carimbo"
        else:
            relacao = "intervalo_do_ato"

    pos_pouso = NV

    if nascimento is not None:
        if nascimento < POUSO_INICIO:
            pos_pouso = "antes"
        elif nascimento >= POUSO_FIM:
            pos_pouso = "depois"
        else:
            pos_pouso = "minuto_do_pouso"

    return {
        "gerada_em": iso(nascimento),
        "efetivado_em": iso(efetivacao),
        "trilha_desligamento_em": iso(carimbo),
        "trilha_desligamento_pk": trilha_pk,
        "relacao_efetivado_em": comparar(
            nascimento, efetivacao,
        ),
        "relacao_carimbo": comparar(nascimento, carimbo),
        "cronologia_nascimento": relacao,
        "pouso_2_4": pos_pouso,
    }


def proveniencia(celula, primeira):
    # origem é estado registrado no modelo.
    origem = (
        celula.origem
        if celula.origem in ("gerada", "editada")
        else "outra"
    )

    escritor = NV

    if origem == "gerada":
        escritor = "gerador_ou_regenerador"

    if (
        origem == "editada"
        and primeira is not None
        and primeira["valor_depois__origem"] == "editada"
        and primeira["criado_em"] >= celula.gerada_em
    ):
        antes = primeira["valor_antes"]

        if antes is None:
            escritor = "editar_dia"
        elif isinstance(antes, dict):
            if antes.get("origem") == "gerada":
                escritor = "gerador_ou_regenerador"

    return {
        "origem_registrada": origem,
        "escritor_nascimento": escritor,
        "primeira_trilha_edicao_pk": (
            primeira["pk"] if primeira is not None else None
        ),
        "editada_em": iso(celula.editada_em),
        "regenerada_em": iso(celula.regenerada_em),
    }


def medir_batidas(pessoa, ini, fim, agora):
    # Mesma autoridade da f3 e da C14.
    carga = CargaDaJanela([pessoa], ini, fim)
    return Counter(
        carga.dia_das_batidas(pessoa, ate=agora).values()
    )


def medir_o66(pessoa, celulas):
    juiz = _fora(pessoa)
    return {
        c.data: str(juiz(c.data, None))
        for c in celulas
    }


def sondar_empresa(empresa, pessoas, ano, mes, agora):
    comp = f"{ano:04d}-{mes:02d}"
    ref = {
        "empresa_pk": empresa.pk,
        "competencia": comp,
    }

    ini, fim = janela_fechamento(mes, ano, empresa)

    marcos = tentar(
        ref, "marcos",
        lambda: marcos_da_competencia(empresa.pk, mes, ano),
    )

    if marcos is None:
        entrega = NV
    elif marcos["exportada"]:
        entrega = "exportada"
    elif marcos["marco"] == "aberta":
        entrega = "aberta"
    else:
        entrega = "nao_exportada_outro_marco"

    universo = tentar(
        ref, "folha",
        lambda: set(
            universo_da_competencia(
                mes, ano, empresa_id=empresa.pk,
            ).values_list("pk", flat=True)
        ),
    )

    emitir("JANELA ", {
        **ref,
        "inicio": iso(ini),
        "fim": iso(fim),
        "entrega": entrega,
        "marco": marcos["marco"] if marcos is not None else NV,
    })

    celulas = tentar(
        ref, "celulas",
        lambda: celulas_do_periodo(list(pessoas), ini, fim),
    )

    if celulas is None:
        return

    posteriores = defaultdict(list)

    for (cid, dia), celula in celulas.items():
        if dia_posterior_ao_desligamento(pessoas[cid], dia):
            posteriores[cid].append(celula)

    if not posteriores:
        return

    efetivacoes = tentar(
        ref, "efetivacao",
        lambda: ler_efetivacoes(list(posteriores)),
    )

    edicoes = tentar(
        ref, "edicao",
        lambda: ler_primeiras_edicoes([
            c.pk
            for grupo in posteriores.values()
            for c in grupo
            if c.origem == "editada"
        ]),
    )

    for cid, grupo in sorted(posteriores.items()):
        pessoa = pessoas[cid]
        ref_colab = {**ref, "colab_pk": cid}

        batidas = tentar(
            ref_colab, "batidas",
            lambda: medir_batidas(pessoa, ini, fim, agora),
        )

        o66 = tentar(
            ref_colab, "o66",
            lambda: medir_o66(pessoa, grupo),
        )

        evento = (
            efetivacoes.get(cid)
            if efetivacoes is not None else None
        )

        for celula in sorted(grupo, key=lambda c: c.data):
            dia = celula.data

            n_batidas = (
                batidas.get(dia, 0)
                if batidas is not None else None
            )

            if n_batidas is None:
                batida = "indeterminada"
            elif n_batidas:
                batida = "propria"
            else:
                batida = "sem_batida"

            primeira = (
                edicoes.get(celula.pk)
                if edicoes is not None else None
            )

            linha = {
                **ref_colab,
                "celula_pk": celula.pk,
                "dia": iso(dia),
                "data_demissao": iso(pessoa.data_demissao),
                "trabalha": celula.trabalha,
                "escala_geradora_pk": celula.escala_geradora_id,
                "batidas_proprias": n_batidas,
                "batida_estrato": batida,
                "classe_o66": o66[dia] if o66 is not None else NV,
                "entrega": entrega,
                "universo_folha": (
                    cid in universo if universo is not None else NV
                ),
                **cronologia(celula, pessoa, evento),
                **proveniencia(celula, primeira),
            }

            REGISTROS.append(linha)
            emitir("CELULA ", linha)


def resumir(linhas):
    return {
        "celulas": len(linhas),
        "colabs": len({r["colab_pk"] for r in linhas}),
    }


def estratificar(linhas, campos):
    grupos = defaultdict(list)

    for linha in linhas:
        chave = tuple(linha[campo] for campo in campos)
        grupos[chave].append(linha)

    return [
        {
            **dict(zip(campos, chave)),
            **resumir(grupo),
        }
        for chave, grupo in grupos.items()
    ]


def contagens(linhas):
    sem_batida = [
        r for r in linhas
        if r["batida_estrato"] == "sem_batida"
    ]

    apos_efetivacao = [
        r for r in sem_batida
        if r["relacao_efetivado_em"] == "depois"
    ]

    apos_carimbo = [
        r for r in sem_batida
        if r["cronologia_nascimento"] == "depois_do_carimbo"
    ]

    return {
        "estoque_posterior": resumir(linhas),
        "com_batida": resumir([
            r for r in linhas
            if r["batida_estrato"] == "propria"
        ]),
        "batida_indeterminada": resumir([
            r for r in linhas
            if r["batida_estrato"] == "indeterminada"
        ]),
        "sem_batida": resumir(sem_batida),
        "sem_batida_apos_efetivado_em": resumir(apos_efetivacao),
        "sem_batida_apos_carimbo": resumir(apos_carimbo),
        "sem_batida_apos_pouso": resumir([
            r for r in sem_batida
            if r["pouso_2_4"] == "depois"
        ]),
        "sem_batida_apos_carimbo_e_pouso": resumir([
            r for r in apos_carimbo
            if r["pouso_2_4"] == "depois"
        ]),
        "por_cronologia": estratificar(
            sem_batida, ("cronologia_nascimento",),
        ),
        "por_origem": estratificar(
            sem_batida, ("origem_registrada",),
        ),
        "por_escritor": estratificar(
            sem_batida, ("escritor_nascimento",),
        ),
        "gerar_celulas_exclusivo": NV,
        "por_pouso": estratificar(
            sem_batida, ("pouso_2_4",),
        ),
        "estratos": estratificar(sem_batida, (
            "empresa_pk",
            "cronologia_nascimento",
            "pouso_2_4",
            "origem_registrada",
            "escritor_nascimento",
            "classe_o66",
            "trabalha",
            "entrega",
            "universo_folha",
        )),
    }


def executar():
    banco = connection.settings_dict

    if (
        getattr(settings, "HASNER_SOMBRA", False)
        or banco["HOST"] != "saas_db"
        or banco["NAME"] != "saas_hasner"
        or banco["USER"] != "leitor"
        or connection.vendor != "postgresql"
        or connection.schema_name != "juliani"
        or connection.in_atomic_block
    ):
        raise SystemExit("trava da producao/leitor")

    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ, READ ONLY"
        )

        cursor.execute(
            "SELECT current_database(), current_user, session_user, "
            "current_setting('transaction_read_only')"
        )

        if cursor.fetchone() != (
            "saas_hasner", "leitor", "leitor", "on",
        ):
            raise SystemExit("trava SQL da producao/leitor")

        agora = timezone.localtime()

        emitir("METODO ", {
            "executado_em": iso(agora),
            "competencias": [
                f"{a:04d}-{m:02d}"
                for a, m in COMPETENCIAS
            ],
            "campo_nascimento": "CelulaDia.g

[truncado em 20000 de 23812 caracteres]

## 21/12 09:02 · sessao a52c68fdb000 · - · - · origem=Ronald (tmux)

- Nascimento da célula medido por `CelulaDia.gerada_em`, campo `auto_now_add=True` preservado nas reescritas. `app/escala/models.py:1860-1875`. Unicidade colaborador/data em `app/escala/models.py:1991-1998`.
- Escritores de nascimento: `gerar_celulas_periodo` em `app/ponto/portas/celula.py:1460-1473`, regeneração em `:343-348` e edição humana em `:749-758`. Ambos os escritores automáticos gravam `origem='gerada'`, impossibilitando atribuição individual ao cron pelo campo. Edição também altera a origem de células preexistentes.
- Para identificar nascimento humano, consultar a primeira trilha `LogAuditoria(acao='editar_dia', modelo='CelulaDia', objeto_id=cel.pk)`. `valor_antes=None` demonstra criação, enquanto um estado anterior com origem gerada demonstra edição posterior. A gravação da trilha é obrigatória. `app/ponto/portas/celula.py:648-655,742-772`.
- T4.2 julga o cadastro em `app/escala/services/leitor_celula.py:39-46`. O escritor exige cobertura da vigência, sem consultar T4.2 diretamente. `app/ponto/portas/celula.py:1460-1473`, `app/escala/alimentacao.py:213-224`.
- A efetivação cadastral possui trilha estrita com `valor_depois['efetivado_em']` e `historico_vinculo_id`. `app/colaboradores/services/desligamento.py:230-232,260-266`. A leitura existente dessa trilha usa `esta_desligado(filtro=True, relacao='valor_depois')` e o último evento por colaborador. `app/chamados/services/trilha_reabertura.py:45-65`.
- O intervalo entre `efetivado_em` e o `LogAuditoria.criado_em` abrange a gravação, sem identificar seu instante exato. Cronologia interna a esse intervalo [nao verificado]. `app/colaboradores/services/desligamento.py:156-184,230-266`, `app/core/models.py:307`.

_6122 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
