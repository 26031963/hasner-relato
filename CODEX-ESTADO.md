# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 11:56** · publicado em **18/12/2026 11:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 11:56 · sessao 922e51d805df · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar a excecao de HE da c68 e alimentar a pausa pelo julgamento diario da L-084 | onde: app/ponto/motor_calculo_v2.py:2186

## A. Conferência do aval INTERVALO-PERGUNTA-A-L084-1812-1145

| Referência | Conferência independente |
|---|---|
| L-084 | Correta. Exige ambas as pontas estritamente acima de 3 h dos marcos. `app/docs/LEIS.md:118` |
| Juiz único | Existe no sítio indicado. `app/ponto/motor_calculo_v2.py:2186` |
| Janela de HE | As chamadas existentes julgam o par e o dia, respectivamente. `app/ponto/motor_calculo_v2.py:1749,1790` |
| L-097 | O dia L-084 fica dispensado do recorte da janela. `app/docs/LEIS.md:117-118` |
| L-031 e complemento | Cadastro decide a pausa não batida. Pausa batida a menor indeniza sem tolerância pela regra geral. `app/docs/LEIS.md:79-81` |
| L-032 | Fundamenta o desconto cadastral nos dias descritos pelo cadastro. `app/docs/LEIS.md:82` |
| L-131 | Déficit diário atribuído ao período após o último vão reconhecido. `app/docs/LEIS.md:154` |
| L-099 | Cadastro inconsistente vai à lista do admin. `app/docs/LEIS.md:124` |
| ATA-X-TURNO-PAUSA | A referência existe e a obra está interrompida. `app/docs/BACKLOG.md:1930` |
| CLAUDE.md | Juiz único, escopo literal, RED, aval explícito do motor e proteção das exportadas conferem. `CLAUDE.md:12-43,119,162-180,189-212` |
| CORTES.md | Confirma o escopo sem PAR e o tratamento do turno curto. `app/docs/CORTES.md:702,708` |

**Sem DIVERGE no aval novo.** O corte literal estabelece a preservação do resultado da MAIN como exceção para o dia L-084, inclusive quanto à indenização. Sua aplicação prevalece dentro desse alcance. `x_1:item 1`, `CLAUDE.md:208-212`

**Sim, x_1 supera x_6 item 2 somente nos dias L-084.** Nos demais dias permanece o desconto da parcela alcançada e a regra normal de HE. `x_1:itens 1-2`, `x_6:item 2`

A confirmação independente do hash Git, o registro dos avais de 18/12 em CORTES.md e os números produtivos de col1023 estão [nao verificado].

## B. Complementos ao x_9

As fórmulas dos quatro motores conferem, com duas ressalvas:

- **Partido:** quando as batidas adjacentes pertencem ao mesmo turno, mas o vão não consta dos intervalos reconhecidos, a MAIN usa `gap_min = 0` e pode indenizar o mínimo integral. `app/ponto/motor_calculo_v2.py:3271-3297`
- O mínimo antigo consulta o previsto pela data de `e` no Comercial e 12x36, ou pela saída anterior no Partido. Trocar essa alimentação pelo dia atribuído pode alterar o resultado que x_1 manda preservar. `app/ponto/motor_calculo_v2.py:1399,3074,3286,3540`

## C. Complementos ao encaixe

Há dois pontos adicionais indispensáveis.

- **A publicação precisa sair do julgamento diário.** O ramo individual da janela apenas contabiliza a dispensa. A pontualidade pode eliminar o marco de saída por proximidade à pausa, impedindo a acusação posterior. Isso alcança justamente a geometria do exemplo col1023. `app/ponto/motor_calculo_v2.py:1749-1758,2426-2429`
- Separar a alimentação dos operandos da vigência da janela, reaproveitando o julgamento de `:1769-1814`. Entregar seu resultado à preparação dos pares e à apuração diária. Usar `_l084_do_dia_acusado` para publicar uma vez e impedir nova acusação pela pontualidade. O contador `_janela_fora_por_l084` continua contando os dias efetivamente dispensados da janela. `app/ponto/motor_calculo_v2.py:1792-1814,2241-2257,2556,2658`

Atenção a `chave_da_pausa`. Sua guarda atual pode perder um dia legitimamente herdado quando a entrada não consta originalmente do mapa. A resposta deve acompanhar `origem_julgada` e chegar também ao crédito R3. `x_2:motor_calculo_v2.py:2861-2867,2894-2908,3006-3028`

## D. Complemento ao descarte da c68

O descarte e a preservação enumerados em x_9 conferem.

A cura D9 da precedência tem alcance específico. A chave do par é publicada quando `_dmap.get(ent) == dia`. A família das entradas E com dia geométrico divergente permanece na fila descrita pelo x_4. `x_3:motor_calculo_v2.py:745-760`, `x_4:FILA item 1` [nao verificado]

A reivindicação exclusiva permanece necessária, com a substituição da comparação de distância pela chamada ao juiz existente. `x_3:turnos.py:1808-1823`, `app/escala/utils.py:636-642`

## E. Correção de precisão

O contraexemplo do x_9 confirma **+90 min de HE50 paga** dentro da janela efetiva após o desconto parcial. `app/ponto/motor_calculo_v2.py:3691-3715`, `x_2:motor_calculo_v2.py:2188-2240`

Os 60 min indicados como pendentes são seguramente `minutos_fora_janela` no motor. A publicação no espelho depende da atribuição das células e das guardas do relato. A pendência efetivamente publicada nesse cadastro legado está [nao verificado]. `app/ponto/janela_he.py:192-201,278-398`

A L-099 determina o destino do cadastro inválido. `app/docs/LEIS.md:124`

## F. Complementos ao censo

**leitores:**

- Medição e DIFF — `app/core/medida_leitor_do_dia.py:53`, `app/ponto/management/commands/diff_calculador.py:254`, `app/ponto/management/commands/diff_janela_he.py:70`, `app/ponto/management/commands/diff_reclassificar_partido.py:223`.
- Lista administrativa — `app/escala/services/cadastro_realidade.py:447-450`.

**escritores:**

- Apuração própria das rubricas no calculador — `app/ponto/calculador/regras.py:829-830,862-867`. Na obra passa a consumir os valores apurados pelo motor. `x_2:regras.py:775-797,850-860`.
- Composição efetiva da lista CxR — `app/ponto/services/fechamento.py:423`.

## G. Complementos aos REDs

| Caso | Asserção adicional em minutos |
|---|---|
| Pares partidos, figura col577 do x_9 | Comercial: trabalhado 438, desconto 0, devido 0, suprimido 0, indenizado 0. Os dois trechos de 267 e 171 minutos ficam abaixo do gatilho de indenização da MAIN. `app/ponto/motor_calculo_v2.py:2801-2855,3530-3551` |
| Janela desligada | Exigir uma publicação de L-084 em CxR, inclusive quando a própria pontualidade deixa de ter marco de saída. `app/ponto/motor_calculo_v2.py:1720-1722,2426-2429`, `x_1:item 1` |
| Partido com vão não reconhecido dentro do mesmo turno | Com mínimo 60, confirmar indenização 60 pela fórmula antiga quando `gap_min = 0`. `app/ponto/motor_calculo_v2.py:3271-3297` |

Pronto produtivo, partição dos 15 dias/814 minutos, impacto por competência e execução dos REDs [nao verificado].

perguntas de lei: 0

## 18/12 11:56 · sessao 7b26f7dbdf86 · O317 · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: resolver as pendencias da D10 e submeter a construcao ao Code | onde: app/colaboradores/management/commands/corrigir_escala_retroativa.py:164

**O317 f2 — construção parcial entregue na cópia.**

Base conferida em `2d9c78993194191002b7be336356ada980aa37c3`.

### Construção

- Consulta e publicação da cobertura incorporadas ao escritor mensal, sob a trava do colaborador. `app/ponto/services/fechamento.py:798,1023,1761`
- Contexto transacional com sentinelas sujeitas ao rollback e propagação pelos callbacks. `app/ponto/services/efeito_mensal.py:43,90,99,127`
- Prova ampliada para batidas, células, ausências, HE, vínculos, CCT, calendário e gravado. `app/ponto/services/fechamento.py:636,701,713`
- Integração da REGEN, dos efeitos de célula, do julgamento adiado e do E4B. `app/ponto/portas/regen_exportada.py:281` · `app/ponto/portas/celula.py:631,817` · `app/ponto/services/cartorio.py:2437` · `app/chamados/services/foto_e4b.py:73`
- Retirada do transporte anterior pela instância do colaborador, com adaptação do teste de obrigatoriedade do relógio da REGEN. `app/ponto/registro_batida.py:254` · `app/chamados/tests/test_dia_batida_c1.py:109`

### Bloqueios

| Item | Pendência |
|---|---|
| D10 — correção retroativa | O command carece de atomic externo envolvendo regeneração e reconciliação. Está fora dos arquivos autorizados. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164,231,238,243` |
| D10 — ausência | O callback de ausência também pode desencadear julgamento e perder o contexto. Seu produtor está fora dos arquivos autorizados. `app/ponto/signals.py:289,311` |
| R32 | A base Obriga `--sem-recalculo` no apply. Construí o teste pelos julgamentos efetivamente despachados pelo command. `app/ponto/management/commands/celula_veredito_velho.py:119` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1304` |
| R37 | Falta montar o julgamento realmente adiado que conserve os insumos e produza outro despacho financeiro. [nao verificado] |
| D6 | Falta cobrir o pedido durável emitido depois da lavra direta equivalente. `app/ponto/services/fechamento.py:738,1760` |
| D7 | Falta garantir a exclusão de todos os ensaios revertidos que chamam o escritor com colaborador nomeado. `app/ponto/services/fechamento.py:760` |

A completude transitiva da prova dos insumos e a igualdade financeira sob concorrência continuam [nao verificado].

### Matriz de testes [nao verificado]

Todos os resultados comportamentais, RED e mutantes estão **[nao verificado]**. Os testes estão preparados para execução pelo Code. [nao verificado]

| Casos | Local em `app/chamados/tests/test_o317_b1_lavra_unica.py` |
|---|---:|
| R14, R20 | 751 |
| R15–R18 | 763, 782, 793, 803 |
| R19 — três formatos sintéticos do x_5 | 822 |
| R21–R23 | 960, 999, 857 |
| R24 | 870, 1157 |
| R25–R27 | 1282, 1177, 882 |
| R28–R29 | 1014, 610 |
| R30–R35 | 1192, 1038, 1304, 899, 1051, 1071 |
| R36, R38 | 1216, 1121 |
| Savepoint, rollback externo, autocommit e callbacks encadeados | 918, 240, 952, 929, 936 |
| E4B recusado após fotografia e concorrência | 1138, 1237 |
| Ajuste automático, desfazer, feriado e município | 1318, 1344, 1363 |

A comparação posterior usa o próprio escritor financeiro e os valores mensais e diários gravados. `app/chamados/tests/test_o317_b1_lavra_unica.py:736,745`

O bloco inicial de RED foi escrito antes da cura. Os casos complementares foram acrescentados durante a construção. A execução do RED-CERTO permanece pendente.

### Verificação estática

- AST dos 13 arquivos alterados passou. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Os sete patches abaixo passaram em `git apply --check` contra a cópia construída.

Certificação da suíte e morte dos mutantes pelo Code [nao verificado]. As contagens finais dos três pares do x_5 em produção também estão [nao verificado]. [nao verificado]

## Mutantes f2

**f2_d1_escritor_sem_consulta** — R14, linha 751. Suprime a consulta central da cobertura em competência aberta.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1020,7 +1020,7 @@
         if ato is not None:
             # Em competência guardada a cobertura só pode ser usada depois
             # de percorrer o portão e suas verificações de precedência.
-            if (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
+            if False and (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
                 _entregar_cobertura(ato, colab, mes, ano, prova, _agora_da_passada, lavras_completas, pautas_dp)
                 continue
             entrada_lavra = _fotografar_insumos_da_lavra(colab, mes, ano, agora=_agora_da_passada)
```

**f2_d2_callback_sem_contexto** — teste de callback encadeado, linha 929. Retira a propagação do contexto. [nao verificado]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2473,7 +2473,7 @@
                     colaborador_id, dia, campo, motivo, _e)
 
     try:
-        callback = contexto.envolver(_rodar)
+        callback = _rodar
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
         else:
```

**f2_d3_publicacao_sem_savepoint** — teste de savepoint revertido, linha 918. Torna a publicação imediata, escapando ao rollback. [nao verificado]

```diff
diff --git a/app/ponto/services/efeito_mensal.py b/app/ponto/services/efeito_mensal.py
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -97,7 +97,7 @@
         return self.confirmadas.get(chave)
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk):
         self._registrar(_PedidoDoAto(pk))
```

**f2_d4_prova_ignora_insumos** — R16, R34 e R35, linhas 782, 1051 e 1071. Aceita a prova sem conferir os insumos atuais.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -717,8 +717,7 @@
         return False
     try:
         with transaction.atomic():
-            return (insumos['entrada'] == _insumos_da_lavra(colab, mes, ano, agora=timezone.now())
-                    and insumos['gravado'] == _gravado_da_lavra(colab, mes, ano))
+            return True
     except Exception:
         logger.exception('prova da lavra não pôde ser conferida colab=%s %02d/%s', colab.pk, mes, ano)
         return False
```

**f2_d5_publica_grade_incompleta** — R33, linha 899. Permite publicação após falha da grade.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1743,9 +1743,7 @@
                 pauta_lavrada = {'mes': mes, 'ano': ano, 'pauta_id': pauta.pk} if pauta is not None else None
                 if pauta_lavrada is not None and pautas_dp is not None:
                     pautas_dp.append(pauta_lavrada)
-                if (not somente_leitura and not falhou_oraculo
-                        and all(getattr(fechamento, campo) is not None for campo in
-                                ('minutos_previstos', 'minutos_abonados', 'minutos_realizados'))):
+                if not somente_leitura and not falhou_oraculo:
                     completa = {'janela': [_data_ini.isoformat(), _data_fim.isoformat()],
                                 'feriados': _feriados_da_lavra((_data_ini, _data_fim), _feriados_lote)}
                     prova_completa = (entrada_lavra is not None
```

**f2_d6_perde_efeitos** — R24 e R28, linhas 870 e 1014. Retira a baixa durável e perde o `apos_lavra` da solicitação coberta.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -750,7 +750,6 @@
 
 
 def _entregar_cobertura(ato, colab, mes, ano, prova, agora, lavras_completas, pautas_dp):
-    _baixar_pedidos_da_lavra(ato, colab, mes, ano, agora)
     if lavras_completas is not None:
         lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = prova
     if pautas_dp is not None and prova['pauta'] is not None and prova['pauta'] not in pautas_dp:
@@ -1757,7 +1756,6 @@
                     if prova_completa:
                         completa.update(entrada=entrada_lavra, gravado=_gravado_da_lavra(colab, mes, ano),
                                         pauta=pauta_lavrada)
-                        _baixar_pedidos_da_lavra(ato, colab, mes, ano, _agora_da_passada)
                         ato.publicar(chave_lavra, completa)
                     if lavras_completas is not None and (ato is None or prova_completa):
                         lavras_completas[chave_lavra] = completa
@@ -2429,7 +2427,7 @@
         if not coberto and barrados.get(colaborador.pk) != 'competencia_entregue':
             raise RuntimeError('evento %s sem lavra: colab=%s competencia=%02d/%s veto=%s'
                                % (motivo, colaborador.pk, _m, _a, barrados.get(colaborador.pk)))
-        if apos_lavra is not None and coberto:
+        if apos_lavra is not None and lavrados:
             apos_lavra(colaborador, _m, _a)
         _log.getLogger(__name__).info(
             'fechamento por evento: colab=%s competencia=%02d/%s motivo=%s',
```

**f2_d7_mapa_entre_atos** — R17, linha 793. Compartilha confirmações entre atos independentes.

```diff
diff --git a/app/ponto/services/efeito_mensal.py b/app/ponto/services/efeito_mensal.py
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -68,8 +68,9 @@
 
 
 class ContextoDaLavra:
+    confirmadas = {}
+
     def __init__(self):
-        self.confirmadas = {}
         self.pedidos = set()
 
     @contextmanager
```

**Estado da entrega:** diff disponível na cópia, base preservada. PRONTO da O317 f2 pendente. A sessão do Code deverá estabelecer os RED por asserção, a morte individual dos mutantes e a igualdade financeira.

## 18/12 11:52 · sessao b471e5dc6d1d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda na sombra | onde: app/ponto/turnos.py:1453

```python
# MOTOR-LE-O-TURNO 1/N — sonda do criterio (iii).
# Executar pelo shell Django da sombra, sobre a main 797365f92 [nao verificado].
import datetime as dt
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, nullcontext
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from ponto import turnos as T, janela_he as J, janelas
from ponto.models import Batida, DecisaoHE
from ponto.motor_calculo_v2 import MotorBase as M
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as H
from ponto.services.veredito_celula import _marcos_do_dia

D = dt.date
ORIGEM = {
    (129, D(2026, m, d))
    for m, d in [(10, 25), (11, 1), (11, 2), (11, 8), (11, 15), (11, 29)]
} | {
    (155, D(2026, m, d))
    for m, d in [(10, 25), (11, 1), (11, 15), (11, 22), (11, 29)]
}
CONTROLES = {
    (879, D(2026, 10, 16)),
    (924, D(2026, 9, 21)),
    (934, D(2026, 10, 16)),
    (988, D(2026, 10, 29)),
    (451, D(2026, 10, 23)),
}

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
TETO = T._teto_da_jornada
APURAR = F.apurar_por_fatia
DOBRA = DP.dobra_da_folga_feriado
JPAR = M._janela_do_par
falhas = []
linhas = []

def emitir(rotulo, obj):
    print(rotulo, json.dumps(obj, default=lambda v: v.isoformat(),
                             ensure_ascii=True, sort_keys=True))

def local(b):
    return timezone.localtime(b.timestamp)

def chave(p):
    return p['entrada'].pk, p['saida'].pk

def sem_teto():
    # Mesmo patch de x_1; preserva o envelope entregue pelo chamador.
    # app/ponto/turnos.py:73, :1440
    return patch.object(T, '_teto_da_jornada', lambda m, c: (c, False))

def competencia(d, emp):
    fim = janelas.janela_atual(d, emp)[1]
    return fim.year, fim.month

def censo():
    # Universo da C9, por janela da empresa e identidade das batidas.
    # app/ponto/services/teto_na_lista.py:39
    # app/ponto/janelas.py:66
    # turnos_do_colab(colab, ini, fim, celulas=None, *, ..., ate=None)
    # app/ponto/turnos.py:1864
    grupos = defaultdict(list)
    nominais = ORIGEM | CONTROLES

    for emp in Empresa.objects.all().order_by('pk'):
        ini = janelas.janela_fechamento(10, 2026, emp)[0]
        fim = min(janelas.janela_fechamento(12, 2026, emp)[1], HOJE)
        lo, hi = T.janela_com_pad(ini, fim)
        ids = set(Batida.objects.filter(
            colaborador__empresa_id=emp.pk,
            timestamp__gte=timezone.make_aware(dt.datetime.combine(lo, dt.time.min)),
            timestamp__lt=timezone.make_aware(
                dt.datetime.combine(hi + dt.timedelta(days=1), dt.time.min)),
            timestamp__lte=AGORA,
        ).order_by().values_list('colaborador_id', flat=True))

        ids.update(Colaborador._base_manager.filter(
            empresa_id=emp.pk,
            pk__in={cid for cid, _ in nominais},
        ).values_list('pk', flat=True))

        for cid in sorted(ids):
            ds = {d for c, d in nominais if c == cid}
            dc = {d for c, d in CONTROLES if c == cid}
            a, z = min({ini} | ds), max({fim} | ds)
            try:
                with transaction.atomic():
                    ts = T.turnos_do_colab(cid, a, z, ate=AGORA)
                    pares = {}
                    # pares_separados_pelo_teto(turnos)
                    # app/ponto/turnos.py:190
                    for p in T.pares_separados_pelo_teto(ts):
                        d = p['data_turno']
                        ano, mes = competencia(d, emp)
                        if (ano == 2026 and mes in (10, 11, 12)) or d in ds:
                            p['separado'] = True
                            pares[chave(p)] = p

                    if dc:
                        with sem_teto():
                            ts2 = T.turnos_do_colab(cid, a, z, ate=AGORA)

                        # Controles do laudo podem ter outro pareamento.
                        # Ler os pares efetivamente entregues pelos dois cenarios.
                        for t in [*ts, *ts2]:
                            if (t.data_turno not in dc or
                                    t.entrada is None or t.saida is None):
                                continue
                            k = (t.entrada.pk, t.saida.pk)
                            pares.setdefault(k, dict(
                                data_turno=t.data_turno,
                                entrada=t.entrada, saida=t.saida,
                                separado=False,
                            ))

                    for p in pares.values():
                        grupos[(cid, *competencia(p['data_turno'], emp))].append(p)

                    for d in dc - {p['data_turno'] for p in pares.values()}:
                        # Controle nominal sem par identificavel no dia.
                        grupos[(cid, *competencia(d, emp))].append(dict(
                            data_turno=d, entrada=None, saida=None,
                            separado=False,
                        ))
            except Exception as exc:
                falhas.append([cid, 'censo', type(exc).__name__])

    return grupos

def geometria(c, p):
    d = p['data_turno']
    e, s = local(p['entrada']), local(p['saida'])

    # Autoridade usada pela fila de flip.
    # _marcos_do_dia(colaborador, data)
    # app/ponto/services/veredito_celula.py:23
    _, mk_flip, _ = _marcos_do_dia(c, d)

    # Nos separados, ler os marcos exatamente carimbados pelo pareador.
    # app/ponto/turnos.py:172, :190
    mk = (p['saida']._separada_pelo_teto[1]
          if p['separado'] else mk_flip)
    hi, hf = (mk or (None, None))[:2]

    teto, do_dia = TETO(mk, T.ENVELOPE_FECHO_SEGUNDOS)
    vao = (s - e).total_seconds()
    # marco_no_dia(instante, hora, dia=None)
    # marco_de_saida(saida, hi, hf, entrada, dia=None)
    # app/ponto/janela_he.py:20, :41
    me = J.marco_no_dia(e, hi, d)
    ms = J.marco_de_saida(s, hi, hf, e, dia=d)

    # perto_do_marco(marco, instante, tol_min=RAIO_DO_MARCO_MIN)
    # app/escala/regua_defesa.py:387, :437
    perto = perto_do_marco(ms, s)
    ancorado = bool(ms and abs((s - ms).total_seconds()) <=
                    RAIO_DO_MARCO_MIN * 60)
    vao_no_marco = (s - me).total_seconds() if me else None
    cabe = bool(do_dia and vao_no_marco is not None and
                0 <= vao_no_marco <= teto)
    ii = bool(do_dia and vao > teto and me and e < me
              and perto and ancorado and cabe)

    # decidir_tipo_estrito(marcos, ts_local, tipo_gravado, ...)
    # tipo_por_marcos(marcos, ts_local, tipo_cliente, tol_min=30)
    # app/ponto/turnos.py:2485, :2512
    tipos = []
    for b in (p['entrada'], p['saida']):
        tipos.append(dict(
            gravado=b.tipo,
            estrito=T.decidir_tipo_estrito(mk_flip, local(b), b.tipo),
            por_marcos=T.tipo_por_marcos(mk_flip, local(b), b.tipo),
        ))
    coerente = ([v['estrito'] for v in tipos] == ['E', 'S']
                if mk_flip else None)

    return dict(
        marcos=dict(carimbo_ou_cadastro=mk, flip=mk_flip,
                    entrada=me, saida=ms),
        teto=dict(minutos=teto / 60, do_dia=do_dia),
        vao=vao / 60,
        geometria=dict(perto_do_marco=perto, ancorado=ancorado,
                       vao_com_entrada_no_marco_min=(
                           vao_no_marco / 60 if vao_no_marco is not None else None),
                       cabe=cabe),
        ii=ii,
        decidir_tipo_estrito=dict(
            entrada=tipos[0], saida=tipos[1],
            coerente_com_par=coerente,
            sem_flip=all(v['gravado'] == v['estrito'] for v in tipos),
        ),
    )

def calcular(cid, ano, mes, pares, relaxar):
    alvo = {
        (local(p['entrada']), local(p['saida']))
        for p in pares if p['entrada'] is not None
    }
    apuracoes, dobras = [], []
    vistos = defaultdict(list)

    # apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas,
    #                 montar_motor, *, competencia=None, ...)
    # app/ponto/services/fechamento.py:167, :991
    def apurar(*a, **kw):
        r = APURAR(*a, **kw)
        if a[0].pk == cid and kw.get('competencia') == (ano, mes):
            apuracoes.append(r)
        return r

    # dobra_da_folga_feriado(ft_feriado, dia_da_jornada=None)
    # app/ponto/services/dia_pago.py:139
    def dobra(*a, **kw):
        r = DOBRA(*a, **kw)
        dobras.extend(r)
        return r

    # Observar os retornos REAIS, inclusive a linha exata do None.
    # _janela_do_dia(self, entrada, saida=None) :1677
    # _entrada_efetiva(self, entrada, saida=None, _j=Ellipsis) :1860
    # _saida_efetiva(self, entrada, saida, _j=Ellipsis,
    #               *, com_base_da_he=False) :1900
    # _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False) :1950
    # Todas em app/ponto/motor_calculo_v2.py.
    codigos = {
        M._janela_do_dia.__code__: 'janela',
        M._empresa_da_janela_do_dia.__code__: 'empresa',
        M._entrada_efetiva.__code__: 'entrada_efetiva',
        M._saida_efetiva.__code__: 'saida_efetiva',
    }
    motivos = {
        1708: 'entrada ausente',
        1714: 'folga',
        1722: 'empresa/janela/vigencia',
        1725: 'sem leitor de marcos',
        1729: 'falha do leitor de marcos',
        1733: 'sem hi',
        1758: 'L-084 do par',
        1813: 'L-084 do dia',
    }

    def observar(self, entrada, saida=None, *, com_base_da_he=False):
        k = (entrada, saida)
        if k not in alvo or not relaxar:
            return JPAR(self, entrada, saida,
                        com_base_da_he=com_base_da_he)

        rastro = {}

        def trace(frame, event, arg):
            nome = codigos.get(frame.f_code)
            if nome is None:
                return None
            if event == 'return':
                rastro[nome] = dict(linha=frame.f_lineno,
                                    retorno=arg if nome != 'empresa' else None)
            return trace

        anterior = sys.gettrace()
        sys.settrace(trace)
        try:
            r = JPAR(self, entrada, saida,
                     com_base_da_he=com_base_da_he)
        finally:
            sys.settrace(anterior)

        j = rastro['janela']['retorno']
        linha = rastro['janela']['linha']
        motivo = motivos.get(linha, '[nao verificado]') if j is None else None

        if linha == 1722:
            emp = getattr(self, '_empresa_da_janela', None)
            if emp is None:
                motivo = 'empresa ausente ou erro de leitura'
            elif not emp.janela_he_ativa:
                motivo = 'janela desligada'
            else:
                motivo = 'sem vigencia no dia'

        base_saida = r[4] if com_base_da_he else r[1]
        leitura = dict(
            motor=type(self).__name__,
            dia_juiz=self._dia_do_turno_do_par(entrada)[1],
            janela=j,
            motivo_none=motivo,
            linha_janela=linha,
            entrada_efetiva=rastro['entrada_efetiva']['retorno'],
            saida_efetiva=rastro['saida_efetiva']['retorno'],
            minutos_fora_antes=r[2],
            minutos_fora_depois=r[3],
            saida_base_he=base_saida,
            minutos_depois_fora_base_he=(
                (saida - base_saida).total_seconds() / 60),
            autorizado=j['autorizado'] if j else None,
            decisoes_lidas=(getattr(self, '_he_decisoes', None) is not None),
        )
        if leitura not in vistos[k]:
            vistos[k].append(leitura)
        return r

    # Cada passagem recebe nova carga ORM e novos motores.
    # app/ponto/services/fechamento.py:961, :977
    with ExitStack() as stack:
        stack.enter_context(sem_teto() if relaxar else nullcontext())
        with patch.object(F, 'apurar_por_fatia', apurar), \
                patch.object(DP, 'dobra_da_folga_feriado', dobra), \
                patch.object(M, '_janela_do_par', observar):

            # recalcular_fechamento_mes(mes, ano, ..., somente_leitura,
            #                           retornar_objeto, *, propagar_falha,
            #                           calcular_devido, agora, ...)
            # app/ponto/services/fechamento.py:648
            mensal = F.recalcular_fechamento_mes(
                mes, ano, colaborador_ids=[cid],
                somente_leitura=True, lavrar_dias_pagos=False,
                retornar_objeto=True, propagar_falha=True,
                calcular_devido=True, agora=AGORA,
            )

        if cid not in mensal or len(apuracoes) != 1:
            raise RuntimeError('apuracao ausente ou ambigua')

        r = apuracoes[0].resultado
        he = defaultdict(lambda: dict(
            he50=0.0, he100=0.0, he100_feriado=0.0))
        periodos = defaultdict(list)

        # Mesmas rubricas e mesmo dia do juiz consumidos pelo mensal/DiaPago.
        # app/ponto/services/fechamento.py:1217, :1231
        # app/ponto/services/dia_pago.py:109, :204
        for p in r.periodos:
            d = DP._dia_de(p, r.dia_da_jornada)
            he[d]['he50'] += p.minutos_extra_50 or 0
            he[d]['he100'] += p.minutos_extra_100 or 0
            he[d]['he100_feriado'] += p.minutos_extra_100_feriado or 0

        ids_ft = {id(p) for p in r.periodos_ft}
        for f, minutos, _ in dobras:
            if id(f.periodo) in ids_ft:
                d = DP._dia_de(f.periodo, r.dia_da_jornada)
                he[d]['he100'] += minutos
                he[d]['he100_feriado'] += minutos

        for p in r.periodos + r.periodos_ft:
            if p.entrada is not None and p.saida is not None:
                periodos[(p.entrada, p.saida)].append(
                    r.dia_da_jornada.get(id(p)))

        for campo, rubrica in (
            ('horas_extras_50', 'he50'),
            ('horas_extras_100', 'he100'),
            ('horas_extras_100_feriado', 'he100_feriado'),
        ):
            total = round(sum(v[rubrica] for v in he.values()) / 60, 2)
            if total != round(float(getattr(mensal[cid], campo) or 0), 2):
                falhas.append([cid, ano, mes, relaxar,
                               'soma_diaria_diverge_mensal', rubrica])

        pendentes = {}
        if relaxar:
            # Leitor da pendencia que alimenta a Gestao de HE.
            # dias_na_janela(colaborador, ini, fim, ano, agora)
            # _linha_do_colaborador(colaborador, dias_na_competencia, decisoes)
            # app/ponto/services/he_pendente_lavrado.py:76, :98
            c = Colaborador._base_manager.get(pk=cid)
            ini, fim = janelas.janela_fechamento(mes, ano, c.empresa)
            decisoes = {
                (cid, q.data): q
                for q in DecisaoHE.objects.vigentes().filter(
                    colaborador_id=cid, data__range=(ini, fim))
            }
            dias = H.dias_na_janela(c, ini, fim, ano, AGORA)
            retrato = H._linha_do_colaborador(c, dias, decisoes)
            # Projetar exclusivamente os campos sem identificacao pessoal.
            por_data = {D.fromisoformat(v['data']): v
                        for v in (retrato or {}).get('dias', [])}
            for d, _ in dias:
                decisao = decisoes.get((cid, d))
                estado = getattr(decisao, 'estado', None) or 'sem_decisao'
                v = por_data.get(d, {})
                minutos = v.get('minutos', 0)
                pendentes[d] = dict(
                    estado=estado, minutos_fora=minutos,
                    minutos_sem_decisao=(
                        minutos if estado == 'sem_decisao' else 0),
                    pontas=v.get('pontas', []),
                )

    return he, vistos, periodos, pendentes

def criterio_i(obs, pend, e, s, d):
    # Predicado de auditoria de x_3 B, lendo o recorte e a pendencia.
    # app/ponto/janela_he.py:78, :86, :107, :150
    # app/ponto/motor_calculo_v2.py:1885, :1935, :1947
    if obs is None:
        return None
    j = obs['janela']
    if j is None or obs['autorizado']:
        return False
    if not obs['decisoes_lidas'] or pend is None:
        return None
    if j['dia'] != d or j['marco_saida'] is None:
        return False

    antes = obs['minutos_fora_antes']
    sobra_depois = J.minutos_fora_da_extra(
        J.minutos_apos_o_marco(s, j['marco_saida']),
        j['extra_depois'],
    )
    exige_recorte_saida = not J.dentro_da_janela(sobra_depois, j['piso'])
    limite_saida = j['marco_saida'] + dt.timedelta(minutes=j['extra_depois'])
    protege_saida = (
        not exige_recorte_saida or
        (j['saida_ativa'] and obs['saida_base_he'] <= limite_saida)
    )

    def publicada(instante, sentido): [nao verificado]
        return any(x['sentido'] == sentido and
                   x['hora'] == instante.strftime('%H:%M') and
                   x['minutos'] > 0 for x in pend['pontas'])

    return bool(
        antes > 0 and obs['entrada_efetiva'][0] > e
        and protege_saida
        and pend['estado'] == 'sem_decisao'
        and publicada(e, 'antes') [nao verificado]
        and (not exige_recorte_saida or publicada(s, 'depois')) [nao verificado]
    )

def medir_grupo(cid, ano, mes, pares):
    com = sem = obs = periodos = pend = None
    try:
        with transaction.atomic():
            com, _, _, _ = calcular(cid, ano, mes, pares, False)
        with transaction.atomic():
            sem, obs, periodos, pend = calcular(cid, ano, mes, pares, True)
    except Exception as exc:
        falhas.append([cid, ano, mes, 'calculo', type(exc).__name__])

    for p in pares:
        d = p['data_turno']
        e, s = (local(p['entrada']), local(p['saida'])
                ) if p['entrada'] is not None else (None, None)
        k = (e, s)
        observacoes = obs.get(k, []) if obs is not None else []
        o = observacoes[0] if len(observacoes) == 1 else None
        dias_motor = periodos.get(k, []) if periodos is not None else []
        pendencia = pend.get(d) if pend is not None else None

        linha = dict(
            comp=f'{mes:02d}/{ano}',
            colab=cid, dia=d, entrada=e, saida=s,
            origem=(cid, d) in ORIGEM and p['separado'],
            controle=(cid, d) in CONTROLES,
            separado_pelo_teto=p['separado'],
            marcos=None, teto=None, vao=None, ii=None,
            decidir_tipo_estrito=None,
            janela=observacoes or '[nao verificado]',
            motor=o['motor'] if o else '[nao verificado]',
            dias_motor_sem_teto=dias_motor,
            he_com_teto=dict(com[d]) if com is not None else None,
            he_sem_teto=dict(sem[d]) if sem is not None else None,
            pendente_sem_teto=pendencia,
            unidade_he='minutos',
            i=None, iii=None,
        )

        if e is None:
            falhas.append([cid, str(d), 'controle_sem_par_identificado'])
        else:
            try:
                with transaction.atomic():
                    c = Colaborador._base_manager.get(pk=cid)
                    linha.update(geometria(c, p))

                    # Outra autoridade: papel publicado pela ata. [nao verificado]
                    # papel_por_minuto_da_ata(colab, ini, fim, ...)
                    # _papel_da_ata(b, papel_por_minuto)
                    # app/ponto/turnos.py:1562, :873
                    a, z = T.janela_com_pad(d, d)
                    papeis = T.papel_por_minuto_da_ata(cid, a, z)
                    linha['papel_ata'] = [
                        T._papel_da_ata(b, papeis)
                        for b in (p['entrada'], p['saida'])
                    ]

                if len(dias_motor) != 1 or dias_motor[0] != d:
                    falhas.append([cid, str(d), 'par_ou_dia_diverge_no_motor'])
                elif

[truncado em 20000 de 24806 caracteres]

## 18/12 11:50 · sessao 35758809a22f · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar a excecao de HE da c68, ligar a pausa ao juiz da L-084 e medir o impacto restante | onde: app/ponto/motor_calculo_v2.py:2186

## A. Conferência do aval

O aval x_1 confere com a lei viva dentro do seu alcance. A c68 ainda precisa de correção para realizá-lo.

| Referência | Conferência |
|---|---|
| L-084 | Correta. As duas pontas precisam estar a mais de 3 h dos respectivos marcos. `app/docs/LEIS.md:118` |
| Juiz único | Existe exatamente no sítio citado. `app/ponto/motor_calculo_v2.py:2186` |
| Leitor da janela | A chamada existe na linha 1749. O segundo sítio, indispensável para o dia de pares partidos, está na linha 1790. `app/ponto/motor_calculo_v2.py:1749-1790` |
| ATA-X-TURNO-PAUSA | Referência correta. Obra registrada e interrompida. `app/docs/BACKLOG.md:1930` |
| L-031 e L-032 | Regem a indenização e o desconto da pausa. O corte literal x_1 estabelece a exceção para o dia L-084. `app/docs/LEIS.md:79-82`, `x_1:item 1` |
| L-097 | Preserva a disciplina da HE pela janela, ressalvado o dia L-084. `app/docs/LEIS.md:117-118` |
| L-131 | Continua regendo a atribuição do déficit após o último vão reconhecido na apuração normal. `app/docs/LEIS.md:154` |
| L-099 | A divergência cadastral segue para a lista do admin. `app/docs/LEIS.md:124` |
| CLAUDE | O aval respeita origem, juiz único, escopo literal, RED e proteção das exportadas. `CLAUDE.md:11-39,118,162-180,199-201` |
| CORTES | A remontagem sem PAR e a regra do turno curto estão registradas. `app/docs/CORTES.md:702,708` |

**Sem DIVERGE de lei aberta no aval.** A expressão «vale o resultado da main» determina expressamente o comportamento excepcional do dia L-084, inclusive onde a fórmula antiga difere da L-031 complemento. Fora desse dia, continua valendo a apuração nova. `x_1:item 1`, `app/docs/LEIS.md:80,118`, `CLAUDE.md:210-212`

**Sim, x_1 supera x_6 item 2 somente nos dias L-084.** O recorte da pausa parcialmente alcançada continua devido nos demais dias. `x_1:itens 1-2`, `x_6:item 2`

O registro independente dos avais de 18/12 no CORTES.md, a identidade Git da cópia e a confirmação produtiva dos números de col1023 estão [nao verificado]. Os avais foram conferidos pelo texto fornecido.

## B. MAIN hoje — fórmula que deve ser preservada

Definições em minutos:

- `B` = duração bruta do par efetivo.
- `G` = soma dos intervalos reconhecidos, recortados ao par.
- `M` = mínimo do perfil, quando existente. Caso contrário, `max(cadastro nominal, piso_art71(previsto ou int(B)))`.
- `T(x)` = zero quando `x <= 10`, e `x` integral acima de 10.

Em dia L-084, a janela devolve as pontas reais e a base da HE coincide com o par integral. `app/ponto/motor_calculo_v2.py:1749-1758,1790-1814,1930-1933,2079-2084,2098-2158,69`

| Motor | Sem pausa batida | Com pausa batida |
|---|---|---|
| 12x36 | Desconto 0. Se `B > 360`, devido `M`, suprimido e indenizado `T(M)`. Senão, ambos zero. | Desconto `G` se `B > 360`. Devido `M` sob o mesmo gatilho. Suprimido e indenizado `T(max(0,M-G))`. |
| Comercial | Desconto 0. Se `B > 360`, devido `M`, suprimido e indenizado `T(M)`. | Desconto `G` se `B > 240`. Só calcula devido e déficit se `B-G > 360`. Indenização `T(max(0,M-G))`. |
| Partido | Desconto cadastral 0. Par único, indenização 0. | Trabalhado é a soma dos pares fechados. Para cada vão entre pares do mesmo turno, aplica `M` sobre a soma trabalhada do dia e indeniza `T(max(0,M-gap))` no sucessor. |
| Intermitente | Herda a fórmula do 12x36. | Herda a fórmula do 12x36. |

Fontes: `app/ponto/motor_calculo_v2.py:3053-3094,3198-3208,3253-3297,3509-3551,3868-3884`.

Ressalvas importantes:

- No Partido, `intra_descontada` permanece zero. O vão já está ausente da soma dos pares. A main pode indenizar mais de um vão elegível, pois o laço calcula o déficit por vão. `app/ponto/motor_calculo_v2.py:3198-3208,3257-3297`
- A main não possui campos persistidos em `PeriodoCalculo` para devido e suprimido. São resultados intermediários das fórmulas. `app/ponto/motor_calculo_v2.py:244-263,3074-3092`
- O Intermitente normalmente carece dos marcos necessários para caracterizar L-084. Sua fórmula herdada precisa ser preservada quando aplicável. `app/ponto/motor_calculo_v2.py:1723-1749,3868-3884`
- A flag `intervalo_indenizavel` não decide a indenização na main. Portanto, simplesmente zerar o desconto cadastral na c68, mantendo seu `_deficit_intervalo`, **não reproduz a main**. `app/ponto/motor_calculo_v2.py:911-950,3080-3092`, `x_2:motor_calculo_v2.py:2084-2090`

A HE normal continua usando o limite acrescido de `min(indenizado, intervalo já descontado do previsto)`. `app/ponto/motor_calculo_v2.py:2038-2056,3151,3429,3701`

## C. Menor encaixe no juiz existente

A publicação de `l084` pelo dicionário da janela da c68 é insuficiente. A main pode sair antes de julgar a L-084 quando a empresa tem a janela desligada. A c68 acrescenta ainda dependência da janela de saída. `app/ponto/motor_calculo_v2.py:1544-1567,1720-1722`, `x_2:motor_calculo_v2.py:1753-1755`

Proponho:

1. Extrair a alimentação do julgamento diário que já existe em `:1769-1814`. Usar o dia atribuído, os marcos originais e as bordas reconhecidas pelo juiz de turno. A única comparação continua sendo `_cadastro_nao_descreve(_de_b, _ds_b)`. `app/ponto/motor_calculo_v2.py:1769-1814,2186-2202`
2. Na montagem em duas passagens da obra, terminar a atribuição do dia antes de preparar a janela e a pausa. Transportar o resultado diário para ambas pelo agrupamento existente em `pares_por_dia`. O dia integralmente aceito pela ata tem precedência. `x_2:motor_calculo_v2.py:2852-2908,2954-2961,3020-3028`, `x_4:bloqueio 1`
3. A janela lê esse resultado antes de aplicar sua própria vigência. A pausa lê a mesma resposta, inclusive com ambas as flags de janela desligadas. O julgamento de um par isolado atualmente existente na janela continua distinto da classificação do dia para a pausa. Há controle explícito dessa distinção na main. `app/ponto/motor_calculo_v2.py:1749-1790`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:95-109`
4. Dia L-084 entra na fórmula da seção B dentro de `_intervalos_da_jornada`. Isso inclui desarmar o desconto pre-assinalado e preservar os gatilhos, o mínimo e a tolerância antigos. A c68 precisa também reproduzir a indenização por vão do Partido nessa exceção. `x_2:motor_calculo_v2.py:2166-2252`, `app/ponto/motor_calculo_v2.py:3067-3094,3253-3297,3530-3551`
5. Reutilizar `_l084_do_dia_acusado` para a publicação única do dia, inclusive na passagem de `aplicar_tolerancia`. A segunda leitura da janela em `Motor12x36ComEscala` pode ler `periodo.efetivo_entrada`, já carimbada. `app/ponto/motor_calculo_v2.py:1797-1814,2094-2096,2241-2257,2658,3845-3855`

**Falta saída.** A borda posicional reconhecida pela L-115 vale como saída do dia. Sem essa borda e sem saída final, o dia permanece aberto. Um fechamento intermediário usado no crédito R3 não prova, sozinho, a L-084 do dia. `app/docs/LEIS.md:158`, `app/ponto/motor_calculo_v2.py:1765-1790,2801-2855`

Sítios do motor que o encaixe exige:

- MAIN `:1677-1814`, `:2241-2257`, `:2656-2658`, `:3845-3855`.
- Obra `x_2:2133`, `:2166-2252`, `:2254-2274`, `:2954-3028`, `:3070-3116`.

O crédito R3 merece atenção adicional. A main transporta trabalhado, fora da janela e base da HE. A c68 transporta também os campos da pausa. É necessário preservar a resposta monetária da main no dia L-084. `x_2:motor_calculo_v2.py:3068-3116`

## D. O que sai e o que fica da c68

### Sai de x_3

| Trecho da candidata | Destino |
|---|---|
| `motor_calculo_v2.py:1691,1739-1755,1768-1812,1835-1842` | Retirar a publicação de `l084` condicionada à janela e à saída ativa. |
| `motor_calculo_v2.py:1875,1927` | Retirar os desvios dos clipadores associados à nova publicação. |
| `motor_calculo_v2.py:1949-1968,2133-2140` | A injeção de `_j` e o sexto elemento da janela perdem sua finalidade original. O encaixe diário pode aproveitar a preparação comum. |
| `motor_calculo_v2.py:2142-2150` | Retirar `_fim_da_base_liquida`. |
| `motor_calculo_v2.py:2166-2169` | A localização antecipada das janelas fica redundante com a retirada da comparação especial, pois `_intervalos_na_janela` já localiza ambos os extremos. |
| `motor_calculo_v2.py:2194,2207-2232,2271` | Retirar o sexto elemento, o cálculo `trabalhado-previsto`, a alteração do fim da base e a acusação especial de pausa parcial. |
| `janela_he.py:342-345,370-418` | Retirar a substituição da ponta geométrica, a chave especial de deduplicação e a exceção de publicação por sentido. |
| `services/espelho.py:760-764` | Restaurar a concatenação normal do relato. |
| `tests/test_intervalo_pre_assinalado.py:1150-1249` | Substituir os dois testes de pausa parcial L-084 pelos gabaritos do aval novo. |

Fontes dos trechos: `x_3_delta_c64_c68.patch`, `app/ponto/motor_calculo_v2.py:2135-2142`, `x_1:item 1`.

### Fica de x_3

- **D9, precedência da ata.** A chave temporária do par integralmente aceito, seu consumo após a montagem e a guarda contra a herança indevida. Corrigem o primeiro bloqueio da c64. `x_3:motor_calculo_v2.py:745-760,2798-2803,2894-2908`, `x_4:bloqueio 1`
- **D9, exclusividade da reivindicação.** A recusa da segunda ata precisa ocorrer mesmo quando a L-084 impede a emissão dos papéis. Ficam `reivindicadas`, a ordem das guardas e a propagação por `atas_recusadas`. `x_3:turnos.py:1708-1724,1738-1743,1808-1823`, `x_4:bloqueio 2`
- Ficam os dois REDs correspondentes à precedência e à reivindicação. `x_3:test_intervalo_pre_assinalado.py:1082-1149`

**Alcance do PROIBIDO.** As duas curas D9 sustentam o dia que a pausa precisa ler e já pertencem à obra avalizada. Entretanto, a comparação `all(_x > _MB.CADASTRO_NAO_DESCREVE_MIN ...)` deslocada pela c68 ainda constitui uma regra própria de distância fora do método. Deve chamar o método existente, pela forma já empregada na main: `_MB._cadastro_nao_descreve(_MB, *_dd)`, com a guarda das duas distâncias. `x_7:invariantes`, `x_1:PROIBIDO`, `x_3:turnos.py:1818-1823`, `app/escala/utils.py:636-642`

## E. Fora da L-084 — contraexemplo

**O recorte restante resolve o desconto na janela efetiva. A HE resultante ainda merece conferência.** Existe contraexemplo estático em que a HE paga sem decisão aumenta. `x_2:motor_calculo_v2.py:2188-2207,2233-2240`, `app/ponto/motor_calculo_v2.py:3691-3706`

Caso sintético de cadastro legado, Comercial, janela ativa, piso zero, sem autorização ou extra declarada:

- Marcos 08:00–16:00.
- Pausa fixa 15:30–17:30, flag falsa.
- Batidas 08:00 E, 17:00 S.
- Previsto `480-120 = 360`.
- L-084 falsa, distâncias 0 e 60.
- A janela efetiva termina às 16:00.

A função de previsto subtrai a duração declarada da pausa. Existe validação cadastral contra pausa fora do turno. A presença desse cadastro na frota está [nao verificado]. `app/escala/utils.py:2466-2480`, `app/escala/models.py:625-671`

| Rubrica em minutos | Main | Obra após retirar x_3 especial |
|---|---:|---:|
| Presença na janela efetiva | 480 | 480 |
| Desconto da pausa | 0 | 30 |
| Trabalhado | 480 | 450 |
| Devido | 120 | 120 |
| Indenizado | 120 | 0 |
| Limite de HE | 480 | 360 |
| HE50 paga | 0 | **90** |
| Pendente geométrica | 60 | 60 |

Dedução de `app/ponto/motor_calculo_v2.py:1935-1949,2038-2056,3530-3551,3691-3706`, `x_2:motor_calculo_v2.py:2084-2090,2188-2207,2233-2240`, `app/ponto/janela_he.py:192-198,278-309`.

A pausa alcança 90 minutos da presença real, dos quais 60 já estão fora da janela efetiva. O desconto de 30 evita descontar esses 60 novamente. O excedente de 90 dentro da base nasce pago pelo limite diário, enquanto os 60 da ponta seguem pendentes. Portanto, **retirar o bloco especial da c68 não garante que toda sobra líquida nasça pendente**. Mesmas referências acima.

O caso deve entrar na sombra solicitada por x_6, com o número de HE paga e a lista dos cadastros cuja pausa ultrapassa a escala. A L-099 dá o destino dos cadastros inconsistentes. Alterar a classificação geral da HE exigiria novo `!` de motor, caso se prove necessário. `app/docs/LEIS.md:117,124`, `CLAUDE.md:199-201`, `x_1:PROIBIDO`, `x_6:item 2`.

## F. Censo

**leitores:**

- Motor, limite da HE e dobra — `app/ponto/motor_calculo_v2.py:2009,2038`; total mensal `:391`.
- Calculador, segmentos e rubricas — `app/ponto/calculador/alimentacao.py:35,149,555`; `app/ponto/calculador/regras.py:825-867`; novos campos em `x_2:alimentacao.py:95-106,546-592`, `x_2:regras.py:775-797`.
- DiaPago, fechamento, espelho e exportação — `app/ponto/services/dia_pago.py:155,210,240`, `app/ponto/services/fechamento.py:1271`, `app/ponto/services/espelho.py:106`, `app/folha/porta_export.py:351,361`, `app/folha/export.py:462`, `app/relatorios/pdf_espelho.py:540`.
- Cadastro x Realidade e pendência — `app/ponto/services/fechamento.py:120-121`, `app/ponto/services/espelho.py:760-762,1310-1313`, `app/ponto/janela_he.py:313`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/management/commands/e6_oraculo.py:170`, `app/ponto/services/he_pendente_lavrado.py:73`, `app/folha/porta_export.py:190-202`.

**escritores:**

- Main, desconto e indenização — `app/ponto/motor_calculo_v2.py:3083-3092,3291-3293,3537-3549`; zeramento por dia sem previsto `:1662`.
- Releitura legada — `app/ponto/calculador/periodo.py:770-771`; na obra, passa a ler a apuração já publicada. `x_2:periodo.py:744-769`
- Obra, apuração e escrita dos novos campos — `x_2:motor_calculo_v2.py:2166-2274`; transporte R3 `:3083-3093`.
- Cadastro x Realidade — `app/ponto/motor_calculo_v2.py:1806-1813,1854-1856,2244-2257,2536,3013`; composição de fatias `app/ponto/services/fechamento.py:120-121`.

## G. REDs pela regra

Casos sintéticos, em minutos, para passagem pela porta real. Considero dias normais de trabalho, sem feriado, com pausa reconhecida pela autoridade quando batida. Execução dos testes [nao verificado]. [nao verificado]

| Caso | Marcos, pausa e batidas | Resposta esperada |
|---|---|---|
| L-084, pausa em parte | 14:40–23:00, pausa 18–19. E10:00:06 S18:22:06 | Desconto 0, trabalhado 502, devido 60, suprimido 60, indenizado 60, HE 0, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3706` |
| L-084, pausa inteira alcançada | Mesmos marcos. E10 S19 | Desconto 0, trabalhado 540, devido 60, indenizado 60, HE50 40, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3715` |
| L-084, pares partidos | 07–15:20, pausa 13–14. E12:34 S17:01 E18:00 E20:51 | Trabalhado `267+171=438`, sem desconto cadastral nem corte da janela, HE 0, CxR uma vez. A última E é borda posicional reconhecida. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:61-67,158-164`, `app/docs/LEIS.md:158` |
| Uma ponta longe, desconta | 07–19, pausa 14–15. E11 S19 | L-084 falsa, desconto 60, trabalhado 420, devido 60, indenizado 0, atraso 240. `app/docs/LEIS.md:82,113,118`, `x_2:motor_calculo_v2.py:2188-2240` |
| Janela desligada | Repetir o primeiro caso com janela geral desligada e, em outra rodada, somente saída desligada | Mesmos 502/0/60 de trabalhado/desconto/indenizado, HE 0, pendente 0, CxR uma vez. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:1544-1567,2186-2202` |
| Fora da L-084, pausa em parte | 08–17, pausa 12–13. E08 S12:30 | Desconto 30, trabalhado 240, devido 60, suprimido e indenizado 0, HE 0. `x_6:item 2`, `x_2:motor_calculo_v2.py:2188-2240` |
| Pausa batida em dia L-084 | 14:40–23:00, pausa cadastrada 18–19. E10 S14:30 E15:20 S18:30, pausa reconhecida de 50 | Desconto 50, trabalhado 460, devido 60. Déficit bruto 10, suprimido e indenizado da main zerados pela tolerância. HE50 20, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3715` |
| Falta saída | 14:40–23:00, pausa 18–19. Somente E10 | Turno aberto, trabalhado 0, desconto 0, nenhuma L-084 afirmada. `app/ponto/motor_calculo_v2.py:1765-1786,3501-3506` |

Acrescentar ao RED o contraexemplo da seção E, os dois D9 preservados e a repetição do cálculo no mesmo motor. A publicação única do CxR precisa ser afirmada por igualdade a 1. `x_3:test_intervalo_pre_assinalado.py:1082-1149`, `app/ponto/motor_calculo_v2.py:1797-1814`, `CLAUDE.md:22-28,39-43`

**Antes do pouso:** particionar os 15 dias/814 minutos entre L-084 e demais dias, medir os colaboradores e minutos das competências 10/11/12 e conferir a guarda das exportadas. A partição e o impacto efetivo estão [nao verificado]. `x_1:item 2`, `app/ponto/services/fechamento.py:1106-1130`

**perguntas de lei: 0**



## 18/12 11:50 · sessao 99078cef9a0b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda na sombra | onde: app/ponto/motor_calculo_v2.py:2186

```python
import collections
import io
import json
import logging
import math
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from ponto import janela_he
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import dia_pago, fechamento

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('transacao preexistente')

ANO = 2026
MESES = (10, 11, 12)

# Assinaturas na arvore com x_4:
# app/ponto/motor_calculo_v2.py:2089 e :2166.
real_c = MotorBase._cadastro_intervalo_da_jornada
real_i = MotorBase._intervalos_da_jornada

# Assinaturas na main:
# app/ponto/motor_calculo_v2.py:2518
# app/ponto/services/fechamento.py:167
real_m = MotorBase.calcular_mes
real_a = fechamento.apurar_por_fatia

cad = {}
estado = {}
falhas = []
totais = collections.defaultdict(
    lambda: {'dias': 0, 'colabs': set(), 'minutos': []}
)
universo = vistos = 0


class FalhaSonda(Exception):
    pass


def iso(x):
    return x.isoformat() if x is not None else None


def c(self, dia, escala, vinculo):
    r = real_c(self, dia, escala, vinculo)
    cad[id(self)] = r
    return r


def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    cad.pop(id(self), None)
    try:
        r = real_i(
            self, dia, pares, reconhecidos,
            escala, vinculo, pausas_posicionais
        )
        mi, fonte, jan, flag = cad[id(self)]
    finally:
        cad.pop(id(self), None)

    # x_4, app/ponto/motor_calculo_v2.py:2179, :2189, :2209:
    # sem_batida positivo exige ausencia de pausa batida,
    # incluindo vaos reconhecidos e pausas posicionais.
    desconto = math.fsum(m.sem_batida for m in r)
    if fonte != 'janela declarada' or desconto <= 0:
        return r

    cid = getattr(vinculo, 'colaborador_id', None) or self._colab_do_calculo
    if cid != estado['cid']:
        raise FalhaSonda('identidade_divergente')

    # x_4, app/ponto/motor_calculo_v2.py:2954:
    # p[0] e p[1] sao as pontas reais; p[2] contem a janela.
    reais = sorted(
        (localizar(p[0]), localizar(p[1])) for p in pares
    )
    entrada = min(e for e, s in reais)
    saida = max(s for e, s in reais)

    # app/ponto/motor_calculo_v2.py:1039, :1723, :2543 (main).
    dia_marcos, dia_juiz = self._dia_do_turno_do_par(entrada)
    data = dia if dia is not None else dia_marcos

    linha = {
        'comp': estado['comp'],
        'colab': cid,
        'data': iso(data),
        'motor': type(self).__name__,
        'marcos': [],
        'pares_reais': [[iso(e), iso(s)] for e, s in reais],
        'pausa': [[iso(localizar(a)), iso(localizar(z))]
                  for a, z in jan],
        'fonte': fonte,
        'minutos_cadastro': mi,
        'desconto_em_parte': desconto,
        'dist_entrada': None,
        'dist_saida': None,
        'l084': None,
        'motivo_null': None,
    }

    if dia != dia_marcos and dia is not None:
        linha['motivo_null'] = 'dia_da_pausa_diverge_do_dia_dos_marcos'
    else:
        try:
            md = getattr(self, '_marcos_do_dia_fn', None)
            marcos = tuple(md(dia_marcos) or ()) if callable(md) else ()
            linha['marcos'] = [iso(m) for m in marcos]

            if len(marcos) < 2 or marcos[0] is None or marcos[1] is None:
                linha['motivo_null'] = 'marcos_de_entrada_ou_saida_indisponiveis'
            else:
                hi, hf = marcos[:2]

                # Mesmas assinaturas e sinais de _janela_do_dia.
                # app/ponto/janela_he.py:41 e :64
                # app/ponto/motor_calculo_v2.py:1735-1749 (main).
                ms = janela_he.marco_de_saida(
                    saida, hi, hf, entrada, dia_juiz
                )
                if ms is None:
                    linha['motivo_null'] = 'marco_saida_indisponivel'
                else:
                    de = -janela_he.minutos_ate_o_marco(
                        entrada, hi, dia_juiz
                    )
                    ds = (ms - saida).total_seconds() / 60

                    linha['dist_entrada'] = de
                    linha['dist_saida'] = ds

                    # Juiz unico.
                    # app/ponto/motor_calculo_v2.py:2186 (main).
                    linha['l084'] = self._cadastro_nao_descreve(de, ds)
        except Exception as exc:
            linha['motivo_null'] = 'falha_classificacao_' + type(exc).__name__

    estado['linhas'].append(linha)
    return r


def a(colab, ini, fim, batidas, escalas, *args, **kwargs):
    # app/ponto/services/fechamento.py:991, :1032-1036.
    estado['em_fatia'] = True
    try:
        ap = real_a(colab, ini, fim, batidas, escalas, *args, **kwargs)
    finally:
        estado['em_fatia'] = False

    estado['orfaos'] = {
        timezone.localtime(b.timestamp).date()
        for b in batidas if getattr(b, 'timestamp', None) is not None
    } if escalas else set()

    estado['orfaos'] = {
        d for d in estado['orfaos']
        if ini <= d <= fim and d not in ap.dias_cobertos
    }
    return ap


def m(self, batidas, data_ini, data_fim, tipo_escala=None,
      escala_colaborador=None, colaborador_id=None):
    inicio = len(estado['linhas'])
    resultado = real_m(
        self, batidas, data_ini, data_fim,
        tipo_escala, escala_colaborador, colaborador_id
    )

    if not estado['em_fatia']:
        # A passada orfa tambem calcula vizinhos.
        # O fechamento aproveita somente os dias-alvo orfaos.
        # app/ponto/services/fechamento.py:1065-1080.
        novas = estado['linhas'][inicio:]
        del estado['linhas'][inicio:]

        descontos = collections.defaultdict(list)
        for p in resultado.periodos + resultado.periodos_ft:
            if localizar(p.entrada).date() in estado['orfaos']:
                d = resultado.dia_da_jornada[id(p)]
                descontos[iso(d)].append(p.intra_descontada_sem_batida)

        for linha in novas:
            aproveitado = math.fsum(descontos.get(linha['data'], ()))
            if aproveitado > 0:
                if not math.isclose(
                    aproveitado, linha['desconto_em_parte'],
                    rel_tol=0, abs_tol=1e-8
                ):
                    raise FalhaSonda('rateio_orfao_divergente')
                estado['linhas'].append(linha)

    return resultado


def emitir(prefixo, objeto):
    print(prefixo + ' ' + json.dumps(objeto, allow_nan=False))


agora = timezone.now()
nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ')
            cur.execute('SET TRANSACTION READ ONLY')
            cur.execute('SHOW transaction_read_only')
            if cur.fetchone()[0] != 'on':
                raise RuntimeError('transacao sem READ ONLY')

        with (
            patch.object(MotorBase, '_cadastro_intervalo_da_jornada', c),
            patch.object(MotorBase, '_intervalos_da_jornada', i),
            patch.object(MotorBase, 'calcular_mes', m),
            patch.object(fechamento, 'apurar_por_fatia', a),
            patch.object(dia_pago, 'lavrar', lambda *a, **k: 0),
        ):
            for comp in MESES:
                # Autoridade do universo do fechamento.
                # app/ponto/services/fechamento.py:505 e :750.
                ids = list(
                    fechamento.universo_da_competencia(comp, ANO)
                    .order_by('pk').values_list('pk', flat=True)
                )
                universo += len(ids)

                for cid in ids:
                    estado.clear()
                    estado.update(
                        comp=comp, cid=cid, linhas=[],
                        em_fatia=False, orfaos=set()
                    )
                    cad.clear()

                    try:
                        # Savepoint por colaborador, inclusive para erro SQL.
                        with transaction.atomic():
                            with redirect_stdout(io.StringIO()), \
                                 redirect_stderr(io.StringIO()):
                                # app/ponto/services/fechamento.py:648.
                                ret = fechamento.recalcular_fechamento_mes(
                                    comp, ANO,
                                    colaborador_ids=[cid],
                                    somente_leitura=True,
                                    lavrar_dias_pagos=False,
                                    retornar_objeto=True,
                                    propagar_falha=True,
                                    calcular_devido=True,
                                    agora=agora,
                                )

                            if cid not in ret:
                                raise FalhaSonda('sem_retorno_do_fechamento')

                            por_dia = {}
                            for linha in estado['linhas']:
                                d = linha['data']
                                anterior = por_dia.get(d)
                                if anterior is not None and anterior != linha:
                                    raise FalhaSonda(
                                        'apuracoes_divergentes_no_mesmo_dia_' + d
                                    )
                                por_dia[d] = linha

                            # Comparacao sobre a soma sem arredondamento.
                            selecionadas = [
                                linha for _, linha in sorted(por_dia.items())
                                if 0 < linha['desconto_em_parte']
                                < linha['minutos_cadastro']
                            ]

                    except Exception as exc:
                        falhas.append({
                            'comp': comp,
                            'colab': cid,
                            'motivo': str(exc) if isinstance(exc, FalhaSonda)
                            else type(exc).__name__,
                        })
                        continue

                    vistos += 1
                    for linha in selecionadas:
                        emitir('DIA', linha)
                        t = totais[comp, linha['l084']]
                        t['dias'] += 1
                        t['colabs'].add(cid)
                        t['minutos'].append(linha['desconto_em_parte'])

    for comp in MESES:
        for l084 in (True, False, None):
            t = totais[comp, l084]
            emitir('TOTAL', {
                'comp': comp,
                'l084': l084,
                'dias': t['dias'],
                'colabs': len(t['colabs']),
                'minutos_descontados': math.fsum(t['minutos']),
            })

    print(
        f'FIM universo={universo} vistos={vistos} '
        f'falhas={json.dumps(falhas, ensure_ascii=True)}'
    )
finally:
    logging.disable(nivel_log)
```

**Limites**

- `universo` e `vistos` contam colaborador-competência, utilizando a seleção oficial. app/ponto/services/fechamento.py:505.
- `calcular_devido=True` permite a derivação em memória em todo o universo. app/ponto/services/fechamento.py:669.
- O desconto parcial é medido pela soma de `sem_batida` da jornada. app/ponto/motor_calculo_v2.py:2166 (x_4).
- Apurações divergentes do mesmo dia são registradas em `falhas`.
- Execução, cobertura efetiva e quantitativos da sombra [nao verificado].
- Uma janela de leitura excedeu a dieta combinada. app/ponto/motor_calculo_v2.py:1677.

## 18/12 11:42 · sessao f70792981e38 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: medir o criterio (iii) na sombra antes de abrir a construcao da 1/N | onde: app/ponto/turnos.py:1453

## A. Conferência do aval

**Aval compatível com a lei viva como redução de escopo.** O corte Ronald pode reduzir a construção e guardar as demais fatias. A regra de negócio da V6 continua vigente. `CLAUDE.md:170`, `CLAUDE.md:210`, `app/docs/PROMPTS.md:2852`.

| Referência | Conferência |
|---|---|
| `app/ponto/turnos.py:1453` | Correta. É a comparação que separa o par quando sua duração ultrapassa o teto. |
| 732 min | Correto. Marcos 21:30–05:42 dão 492 + 240 min. `app/ponto/turnos.py:85`. |
| 11 pares | O anexo x_7 contém seis de col129 e cinco de col155. Conferência independente em produção [nao verificado]. |
| 2.404 min | Correto pelo raspado, à precisão dos horários apresentados. São 1.198 de col129 e 1.206 de col155 nos dez domingos. Com 02/11, são 2.643 min. Duração exata em segundos [nao verificado]. |
| `motor_calculo_v2.py:1748` | Existe. O julgamento da L-084 está na linha seguinte, `app/ponto/motor_calculo_v2.py:1749`. |
| `motor_calculo_v2.py:1927` | Existe. A devolução da saída crua com janela desligada começa em `app/ponto/motor_calculo_v2.py:1928`. |
| `janela_he.py:173` | Mesmo sentido, deslocamento de linha. A exceção da saída após a virada está em `app/ponto/janela_he.py:184`. |
| `BACKLOG.md:2538` | Correto. Contém o escopo amplo da MOTOR-LE-O-TURNO. |
| DOIS-DAS-OITO, col988, 472 min | Constam do aval fornecido. Confirmação independente na cópia [nao verificado]. |

A autorização específica anterior para alterar os três sítios do motor está [nao verificado]. Os sítios existem, mas o aval TETO-VIRA-AVISO proibia alteração do motor. A zona inviolável continua exigindo autorização explícita, nos limites da respectiva obra. `app/docs/CORTES.md:710`, `CLAUDE.md:119`, `CLAUDE.md:191`.

**Conferência do PRONTO e do PROIBIDO**

- Fechar o par válido e levar o excesso à conferência cumpre a V6. O corte de 26 h permanece. `app/docs/PROMPTS.md:2852`.
- A antecipação pendente de decisão cumpre a L-097, respeitadas a vigência, a extra declarada e as exceções que a própria lei contém. A dobra legal de feriado deve ser identificada separadamente na medida do dinheiro. `app/docs/LEIS.md:117`.
- Encaminhar os demais pares cortados à lista do admin é compatível com a L-099. O dono continua vindo do juiz existente. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:53`.
- A proibição de tocar exportada é válida como limite desta construção. A competência 11 permanece sujeita ao aval COMP11-SEM-TRAVA para eventos ordinários. A guarda da 09 está presente. `app/docs/CORTES.md:714`, `app/ponto/services/fechamento.py:39`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:31`.
- A medição precisa incluir também a comp 12, onde estão cinco pares do universo anterior. O PRONTO de frota nas comps 10 e 11 permite completar a medida na 12. O corte de estratificação exige testar a causa no universo inteiro e na competência anterior. `app/docs/CORTES.md:710`, `app/docs/CORTES.md:713`.

As referências aos avais anteriores HJ026, TETO-VIRA-AVISO e COMP11 conferem, com deslocamento de linhas para `app/docs/CORTES.md:707`, `app/docs/CORTES.md:710` e `app/docs/CORTES.md:714`.

## B. Critério técnico

**Nenhum dos três predicados está demonstrado como separador exato dos 11 pares pelos dados fornecidos.** Col451 é o contraexemplo geométrico decisivo. Sua saída coincide com o marco e toda a extensão da jornada decorre da entrada antecipada. A janela existente admite antecipações arbitrariamente grandes, quando vigente e aplicável. `app/ponto/janela_he.py:127`, `app/ponto/turnos.py:1453`.

### (i) Excesso pendente pela janela existente

O predicado deve ler:

- Vigência e ativação da empresa em `MotorBase._empresa_da_janela_do_dia`. `app/ponto/motor_calculo_v2.py:1544`.
- Folga, marcos, L-084 do par e L-084 do dia em `MotorBase._janela_do_dia`. `app/ponto/motor_calculo_v2.py:1677`.
- Extra declarada pela escala do dia e decisão vigente. `app/escala/models.py:1357`, `app/ponto/motor_calculo_v2.py:1830`, `app/ponto/models.py:1315`.
- Piso, teto da entrada e ativação e teto da saída. `app/ponto/motor_calculo_v2.py:1833`.
- Resultado efetivo de `entrada_efetiva` e `saida_efetiva`. `app/ponto/janela_he.py:107`, `app/ponto/janela_he.py:150`.
- Turno previsto que cruza meia-noite e classe efetivamente escolhida pelo motor. `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:3928`.

É possível reutilizar os cálculos puros da janela. A aplicabilidade completa, entretanto, pertence hoje ao motor. Reescrever suas guardas dentro do pareador duplicaria o julgamento da L-097 e da L-084. `CLAUDE.md:14`, `app/ponto/motor_calculo_v2.py:1677`.

### (ii) Excesso atribuível à entrada antecipada

A formulação geométrica mais favorável aos casos de origem é:

1. A saída pertence ao marco de saída da jornada iniciada em D.
2. A saída está próxima desse marco pelo raio existente.
3. Com a entrada deslocada para seu marco, o par cabe no teto do dia.

Há funções existentes para essas três leituras, respectivamente `marco_de_saida`, `perto_do_marco` e `_teto_da_jornada`. `app/ponto/janela_he.py:41`, `app/escala/regua_defesa.py:437`, `app/ponto/turnos.py:73`.

A proximidade utiliza o raio existente de 90 min. É indispensável ancorar primeiro o marco no dia da jornada, pois `perto_do_marco` mede distância circular pela hora do dia. `app/escala/regua_defesa.py:387`, `app/escala/regua_defesa.py:390`, `app/docs/LEIS.md:119`.

Se a expressão «excesso todo da entrada» exigir que a entrada, sozinha, ultrapasse os 240 min adicionais, apenas quatro dos onze passam pelos horários apresentados. Os demais precisam também da prorrogação para ultrapassar o teto. A redação estrita perderia casos do PRONTO. `app/ponto/turnos.py:85`, anexo x_7 [nao verificado].

### (iii) Combinação de (i) e (ii)

É a interseção dos dois predicados. Exige simultaneamente a geometria da antecipação e a proteção efetiva da janela nas pontas. É a mais restritiva. `app/ponto/janela_he.py:107`, `app/ponto/janela_he.py:150`, `app/ponto/turnos.py:73`.

### Resultado nos 11 pares

AP significa antecipação. PR significa prorrogação. Os números abaixo vêm dos horários apresentados em x_7, com precisão de minuto. A configuração real da janela e as decisões de HE estão [nao verificado].

| Colab | Dia | AP | PR | (i) | (ii) | (iii) |
|---|---|---:|---:|---|---|---|
| 129 | 25/10 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 01/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 02/11 | 239 | 48 | Condicional | Sim | Condicional |
| 129 | 08/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 15/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 29/11 | 238 | 50 | Condicional | Sim | Condicional |
| 155 | 25/10 | 242 | 47 | Condicional | Sim | Condicional |
| 155 | 01/11 | 241 | 49 | Condicional | Sim | Condicional |
| 155 | 15/11 | 241 | 50 | Condicional | Sim | Condicional |
| 155 | 22/11 | 240 | 46 | Condicional | Sim | Condicional |
| 155 | 29/11 | 242 | 47 | Condicional | Sim | Condicional |

Nos onze, o turno previsto cruza meia-noite e a L-084 do par não incide. A saída está entre 46 e 50 min do marco. A aprovação de (i) depende ainda dos insumos efetivos da janela e do dia completo. `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:1749`, `app/ponto/motor_calculo_v2.py:1769`.

### Resultado nos controles reais

| Colab | (i) | (ii) | (iii) |
|---|---|---|---|
| 879 | [nao verificado] | Sim, na geometria do RED existente | [nao verificado] |
| 451 | [nao verificado] | **Sim, falso positivo** | [nao verificado] |
| 924 | [nao verificado] | [nao verificado] | [nao verificado] |
| 934 | [nao verificado] | [nao verificado] | [nao verificado] |
| 988 | Não, se confirmado MotorComercial | [nao verificado] | Não, sob a mesma condição |

- **Col879:** o RED registra entrada 08:00 contra 20:00 e saída 05:27 contra 05:00. A geometria de (ii) aceita essas pontas, embora a entrada tenha sido identificada como botão errado. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`.
- **Col451:** entrada 06:52 contra 19:00 equivale a 728 min antecipados. A saída está exatamente no marco 07:00. Mesmo com janela vigente, piso zero e ausência de extra declarada, a função existente recortaria a entrada e aprovaria a hipótese de (i). Seus insumos reais estão [nao verificado]. `app/ponto/janela_he.py:127`, anexo x_7.
- **Col924 e col934:** o B1 fornece diferenças de rubricas, sem as batidas, os marcos e o estado da janela necessários à classificação individual [nao verificado].
- **Col988:** o aval o associa à fatia Comercial. A classe efetivamente selecionada em 29/10 está [nao verificado]. A escolha da classe é da fábrica existente. `app/ponto/motor_calculo_v2.py:3928`.

A função `decidir_tipo_estrito` também merece leitura na sonda. Ela reconheceria a proximidade da entrada de col451 com um marco de saída, mas tem contrato próprio de inversão de tipo e depende dos demais marcos. Seu resultado não autoriza reclassificar automaticamente a batida durante o fecho. `app/ponto/turnos.py:2485`, `app/ponto/services/flip_auto.py:307`.

### Recomendação

**Recomendo (iii) como hipótese técnica da 1/N, sujeita à certificação da causa na sombra.** O caso col451 precisa obrigatoriamente ser discriminado por resposta de autoridade existente. Se também satisfizer (iii), o predicado estará reprovado como delimitador desta fatia. `app/docs/CORTES.md:713`, `CLAUDE.md:26`.

A leitura das funções existentes dentro do juiz atual é permitida. Inventar limite máximo de antecipação, modificar papel da batida ou atribuir nova autoridade à janela para decidir a existência do par exigiria corte. `CLAUDE.md:70`, `CLAUDE.md:193`, `.claude/skills/paradas-e-avais/SKILL.md:62`.

**Não há base para entregar ao construtor um filtro certificado agora.** Faltam os resultados reais de aplicabilidade da janela para os 16 casos, especialmente col451. [nao verificado].

## C. Motor

**Motor intocado quanto ao cálculo da HE.** O fechamento do par já permite alcançar o caminho existente que recorta a entrada e classifica seus minutos. `app/ponto/motor_calculo_v2.py:3053`.

O caminho completo é:

1. `parear_turnos` aceita as bordas e forma o turno. `app/ponto/turnos.py:1500`.
2. `turnos_via_autoridade` lê o pareador. `app/ponto/motor_calculo_v2.py:551`.
3. `periodos_de_turnos` converte o par em período para apuração. `app/ponto/motor_calculo_v2.py:578`.
4. `calcular_periodo` consulta `_janela_do_par`. `app/ponto/motor_calculo_v2.py:3053`.
5. `_janela_do_dia` consulta cadastro, L-084, extra declarada e decisão vigente. `app/ponto/motor_calculo_v2.py:1677`.
6. `_entrada_efetiva` consulta `janela_he.entrada_efetiva`, que desloca a entrada para o limite autorizado quando a antecipação excede o piso. `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/janela_he.py:127`.
7. O período calcula a base da HE a partir das pontas efetivas. A antecipação recortada fica fora dessa base. `app/ponto/motor_calculo_v2.py:3058`, `app/ponto/motor_calculo_v2.py:3103`.
8. A antecipação acima do teto publica `chegada fora da janela de HE`. `app/ponto/motor_calculo_v2.py:1895`.
9. O espelho obtém a pendência pelo marco atribuído ou pelo relato do motor, inclusive quando a célula continua `missing`. `app/ponto/services/espelho.py:746`, `app/ponto/services/espelho.py:760`.
10. A lavra atribui `sem_decisao` e publica o retrato consumido pela Gestão de HE. `app/ponto/services/he_pendente_lavrado.py:104`, `app/ponto/services/he_pendente_lavrado.py:238`, `app/ponto/views.py:943`.

### Limite técnico do encaixe

O predicado geométrico (ii) cabe no pareador atual, que recebe batidas, marcos e papéis. As funções de geometria podem ser importadas localmente e executadas sem banco. `app/ponto/turnos.py:1177`, `app/ponto/janela_he.py:41`, `app/escala/regua_defesa.py:437`.

Já (i) e (iii) precisam de contexto que as portas atuais não entregam ao pareador:

- `turnos_do_colab` carrega células, vínculos e DNA em lote, mas não alimenta o pareador com o julgamento da janela. `app/ponto/turnos.py:3224`.
- `turnos_via_autoridade` entrega parâmetros geométricos e papéis. `app/ponto/motor_calculo_v2.py:551`.
- `_turnos_do_juiz` também chega ao pareador sem esse contexto. `app/ponto/motor_calculo_v2.py:985`.
- O julgamento completo da janela depende dos turnos e da folga apurada posteriormente. `app/ponto/motor_calculo_v2.py:1769`, `app/ponto/motor_calculo_v2.py:2740`.

Portanto, **a implementação fiel de (iii), no encaixe atual, exigiria ampliar a alimentação das portas do motor em :551 e :985, ou demonstrar outro encaixe pela autoridade existente**. A autorização desses sítios está [nao verificado]. Chamar `_janela_do_dia` mediante uma instância improvisada do motor dentro de `parear_turnos` quebraria o contrato puro do pareador. `app/ponto/turnos.py:1177`, `CLAUDE.md:14`.

Não há necessidade demonstrada de alterar :1749, :1928 ou `janela_he.py:184` para os onze casos. O bloqueio atual é a comprovação e alimentação do critério.

## D. Volta da t9

| Arquivo e função | Destino |
|---|---|
| `app/ponto/turnos.py:1453` — `parear_turnos` | Único fecho a afrouxar nesta fatia, após certificação do predicado. Preservar os ramos de pausa e par degenerado. |
| `app/ponto/turnos.py:172` — carimbo | Aproveitar a ideia do carimbo de excesso da t9. Carimbar a decisão efetivamente tomada no ramo, com marcos e teto já consultados. |
| `app/ponto/turnos.py:190` — leitor | Ler tanto separados quanto fechados com aviso, validando o resultado final e deduplicando pelas identidades das duas batidas. |
| `app/ponto/turnos.py:1014` — O68b | Voltar à main, inclusive guarda de duração e saída posicional L-115. |
| `app/ponto/turnos.py:1091` — O95 | Voltar à main, inclusive guarda de duração e fato posterior. |
| `app/ponto/turnos.py:1245` — `_vespera` | Voltar à main, inclusive ocupação da véspera. |
| `app/ponto/turnos.py:1356` — absorção | Preservar a main. Retirar a alteração da t9 que transporta recusas da absorção aos pós-passes. |
| `app/ponto/turnos.py:1507` — pós-passes | Voltar às chamadas da main. A revisão generalizada da cascata fica nas fatias seguintes. |
| `app/ponto/services/teto_na_lista.py:39` — `medir` | Aproveitar a adaptação da lavra para o aviso, incluindo os dois estados possíveis. |
| `app/ponto/services/teto_na_lista.py:110` — `lavrar` | Conservar escritor, chave e idempotência. |
| `app/escala/services/cadastro_realidade.py:431` — `_teto_do_dia` | Aproveitar os textos da t9 com situação por item. |
| `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — `handle` | Adaptar o resumo ao universo misto. |
| `app/config/crons.py:558` | Atualizar comentário conforme o novo leitor. |

O patch x_4 usa `pares_fechados=True` no snapshot inteiro. Isso é insuficiente para a 1/N, que exige as duas situações simultaneamente. O formato precisa indicar por item **par separado** ou **jornada fechada, conferir excesso**. A chave histórica fica e snapshots anteriores conservam seu sentido. `app/ponto/services/teto_na_lista.py:25`, `app/escala/services/cadastro_realidade.py:431`, anexo x_4.

A lista deve mostrar os pares que continuam cortados e os onze fechados com aviso, mantendo dono, vínculo e horário cadastrado ao lado do real. O leitor único do carimbo deve impedir a duplicação do mesmo par. Esse comportamento ainda precisa de RED, pois o leitor atual exige entrada aberta e saída órfã. `app/ponto/turnos.py:190`, `app/ponto/services/teto_na_lista.py:81`.

## E. Censo fechado para o brief

### leitores:

- `app/ponto/turnos.py:190` — leitor do carimbo.
- `app/ponto/turnos.py:237` — teto da véspera.
- `app/ponto/turnos.py:1071` — teto O68b.
- `app/ponto/turnos.py:1162` — teto O95.
- `app/ponto/turnos.py:1544` — pareamento de batidas carregadas.
- `app/ponto/turnos.py:1958` — pareamento por segmentos.
- `app/ponto/turnos.py:2310` — turno aberto vivo.
- `app/ponto/services/teto_na_lista.py:68` — C9.
- `app/escala/services/cadastro_realidade.py:431` — lista do admin.
- `app/chamados/services/vigia_fio.py:197` — fio do admin.
- `app/ponto/motor_calculo_v2.py:551` — pareamento do motor.
- `app/ponto/motor_calculo_v2.py:985` — turnos do juiz no motor.
- `app/ponto/adaptador_motor.py:36` — conversão em períodos.
- `app/escala/utils.py:2050` — grade.
- `app/ponto/services/espelho.py:630` — espelho.
- `app/ponto/services/he_pendente_lavrado.py:101` — pendências de HE.
- `app/ponto/services/gestao_he.py:256` — Gestão de HE.
- `app/folha/export.py:1136` — retenção do colaborador por HE.
- `app/ponto/nucleo.py:40` — materialização dos turnos.
- `app/ponto/utils_turno_orfao.py:31` — órfãos.
- `app/escala/regua_defesa.py:153` — régua.
- `app/ponto/services/diagnostico_escala.py:143` — diagnóstico.
- `app/ponto/services/piso_intervalo.py:48` — intervalo.
- `app/ponto/services/lastro.py:317` — lastro.
- `app/ponto/management/commands/reconciliar_fantasmas.py:96` — reconciliação.
- `app/escala/services/semana_do_posto.py:120` — semana.
- `app/escala/services/propositor.py:117` — proposta.
- `app/escala/services/propositor.py:152` — pares fechados da proposta.
- `app/escala/services/meio_periodo.py:168` — meio período.
- `app/chamados/services/fila_por_causa.py:197` — fila.

### escritores:

- `app/ponto/turnos.py:172` — carimbo em memória.
- `app/ponto/turnos.py:1453` — decisão do fecho em fluxo.
- `app/ponto/turnos.py:1080` — fecho O68b.
- `app/ponto/turnos.py:1168` — fecho O95.
- `app/ponto/services/teto_na_lista.py:113` — snapshot C9.
- `app/ponto/nucleo.py:63` — turnos materializados.
- `app/ponto/services/he_pendente_lavrado.py:238` — retrato da HE.
- `app/ponto/services/dia_pago.py:395` — DiaPago.
- `app/ponto/services/fechamento.py:648` — fechamento mensal.
- `app/ponto/services/fechamento.py:2210` — recálculo por evento.

O censo contém os leitores diretos do pareador e do carimbo encontrados por busca, além dos destinos principais de apuração, publicação e escrita. A prova de integração de todos os consumidores transitivos está [nao verificado].

### Testes que afirmam o corte atual [nao verificado]

| Arquivo | Tratamento na 1/N |
|---|---|
| `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` | Inverter o caso de origem com os insumos necessários à nova condição. |
| `app/ponto/tests/test_col129_par_separado_pelo_teto.py:92` | Preservar a saída esquecida. |
| `app/ponto/tests/test_col129_teto_vira_lista.py:71` | Ampliar para a lista mista, preservando contador e dono. |
| `app/ponto/tests/test_h_portao_teto_do_dia.py:32` | Preservar col879 cortado. |
| `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:133` | Preservar. |
| `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:111` | Preservar. |
| `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:286` | Preservar. |
| `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65` | Preservar a atribuição da véspera. |
| `app/ponto/tests/test_o280_bateria_da_lei.py:2291` | Preservar A6. |
| `app/ponto/tests/test_o280_bateria_da_lei.py:2321` | Preservar A6b. |
| `app/core/tests/test_medida_turno_do_par.py:251` | Preservar a catraca do juiz. |

O arquivo `test_teto_vira_aviso.py` da candidata não integra a cópia fornecida. Seu conteúdo executável está [nao verificado]. Aproveitar os casos da t9 que correspondam ao escopo reduzido, conforme x_5.

## F. Casos RED

### Origem

Os onze casos da tabela B devem exercitar as portas reais e afirmar:

- Um par fechado em D, com as marcas originais.
- Um aviso C9 com teto 732 e duração do par.
- Ausência da falsa falta de entrada.
- Pendência de HE nas pontas excedentes, conforme a fixture com janela vigente, piso zero, saída ativa, extra declarada zero e ausência de decisão.
- Zero HE automática **pelos minutos excedentes**, respeitando as rubricas legais do dia.

`app/ponto/turnos.py:1453`, `app/ponto/janela_he.py:107`, `app/ponto/services/espelho.py:760`, `app/docs/LEIS.md:117`.

Em 01–02/11, col129 deve cont

[truncado em 20000 de 22512 caracteres]

## 18/12 11:31 · sessao f698704b2bcb · O317 · verificador · origem=Code

RESUMO: verde | proximo: construir a fatia 2/2, RED primeiro | onde: app/ponto/services/fechamento.py:648

## 1. Conferência do aval

**Referência procedente, com deslocamento de linha.**

- `app/ponto/portas/celula.py:1546` → linha viva **1577**, dentro de `salvar_e_emitir`, definida na linha 1557. Continua agendando `recalcular_por_evento` com motivo `lavra da célula`, sem transmitir `lavras_regen`.
- O mapa chega pelo evento da batida e pela REGEN, que publica a chave após o retrato. O sentido apontado pelo aval permanece correto. `app/ponto/registro_batida.py:267-277` e `app/ponto/portas/regen_exportada.py:286-307`.

**Os números do aval conferem com o laudo.**

| Par | Main | Fatia 1/2 |
|---|---:|---:|
| col224 | 3 | 2 |
| col831 | 4 | 3 |
| col865 | 4 | 2 |
| Outros 9 pares | 2 a 4 | 1 |
| 2 pares sob GUARDA | 0 | 0 |

Fonte: `x_3_laudo_e2.md:14-23`.

Dos 12 pares que lavram, nove ficaram em uma lavra. Os 14 pares com plantio conservaram os valores mensais e diários. O impacto zero confere dentro do universo medido. `x_3_laudo_e2.md:16-23,40`.

Impacto na frota inteira e pilha exata dos agendamentos adicionais [nao verificado].

## 2. Censo dos produtores

**Os quatro produtores anteriormente omitidos entraram no censo complementar e no brief.**

| Produtor | Referência viva | Cobertura por D1 |
|---|---|---|
| Ajuste automático de escala e desfazimento | `app/escala/services/escala_auto_executor.py:107,147` | Sim, pela regeneração |
| Correção retroativa | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231,238,243` | Sim, pela regeneração e pelo julgamento |
| Trabalho em feriado e município do posto | `app/colaboradores/services/vinculo.py:943,949,992,996` | Sim, inclusive despacho diferido em `app/ponto/portas/celula.py:615` |
| Pedido financeiro durável ordinário | `app/ponto/portas/celula.py:407-420` | Sim, pelo consumidor em `app/chamados/reconciliador.py:1651` |

Todos constam em `x_6_brief_f2.md:20-24`. A centralização está determinada em `x_6_brief_f2.md:28`.

**Resultado do censo combinado: nenhum produtor adicional de recálculo mensal identificado fora das famílias relacionadas.** Os caminhos síncronos, diferidos e duráveis convergem em `app/ponto/services/fechamento.py:648,2231,2266,2307,2360`.

Dois sítios indiretos merecem referência explícita dentro das famílias já censadas:

- `app/colaboradores/services/vinculo.py:358` — regeneração pelo alias `_regen`, no ato de vínculo já enumerado no x_5 pelas linhas 364 e 373.
- `app/ponto/services/veredito_celula.py:517` — geração de célula durante veredito administrativo, alcançando o agendamento de `app/ponto/portas/celula.py:1493`.

Ambos passam pelo ponto central de D1.

A busca de escritas mensais também encontrou operações de restauração e aplicação direta de campos em `bin/restore_relavratura_10_2026.py:81`, `bin/restore_o263_comp10.py:50` e `app/ponto/management/commands/aplicar_09_he_intra.py:147`. Pertencem à classe de restauração excluída da supressão no dossiê, cujo contrato está em `app/ponto/services/fechamento.py:1710-1727`.

Despachos dinâmicos externos [nao verificado].

## 3. Compatibilidade com a lei viva

**Nenhuma divergência de lei identificada.**

- **Escritor único:** D1 centraliza consulta e publicação na autoridade canônica, conforme `CLAUDE.md:26-28`, `app/docs/LEIS.md:65` e `app/docs/GLOSSARIO.md:12`.
- **PRONTO:** uma lavra por pessoa e competência, dentro do mesmo ato e com insumos equivalentes. Quando os fatos mudam, D4 exige nova apreciação, respeitando a L-113. `app/docs/LEIS.md:160-161` e `x_6_brief_f2.md:31`.
- **PROIBIDO:** preservar os valores e o alcance das escritas já autorizadas é compatível com a literalidade do aval e a proteção da GUARDA. `CLAUDE.md:31-32,189-192`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.
- **Censo e certificação:** a volta integral da classe, com RED primeiro, atende ao `CLAUDE.md:22-23,171-174` e à `.claude/skills/cura-e-selos/SKILL.md:19`.
- **Escopo do corte:** a destinação da B1 à O317 e a proibição de aplicar o passivo ou mexer no gravado exportado constam em `app/docs/CORTES.md:701`. A liberação específica da 1/2 segue a regra de B3 da `.claude/skills/paradas-e-avais/SKILL.md:20-31`.

## 4. Fecho

O aval está coerente com o código, os números fornecidos e a lei viva. O censo permite abrir a construção pelo escritor mensal em `app/ponto/services/fechamento.py:648`.

Ressalva documental: o brief atribui confirmação da pilha ao x_5, que contém o censo mecânico. A pilha efetiva permanece [nao verificado].

Identidade Git da cópia, execução dos RED, suite inteira da 2/2 e resultado financeiro da futura cura [nao verificado]. [nao verificado]

## 18/12 11:26 · sessao c41afc3807dc · O317 · verificador · origem=Code

RESUMO: vermelho | proximo: complementar o censo e o brief da 2/2 | onde: .claude/skills/fila-e-dossie/SKILL.md:34

O aval é compatível com a lei viva. O bloqueio está no censo declarado fechado pelo dossiê, que omite produtores operacionais da lavra mensal. A lei exige seu fechamento antes do construtor. `.claude/skills/cura-e-selos/SKILL.md:19`

## 1. Conferência do aval — verde [nao verificado]

**Referência atualizada:** `app/ponto/portas/celula.py:1546` corresponde hoje à função `salvar_e_emitir`, definida na linha 1557, com o agendamento da lavra mensal na linha **1577**. A chamada continua sem repassar `lavras_regen`. O sentido do aval permanece correto.

A causa descrita pelo laudo também permanece possível pelo código. `_cartorio_post_save_chamado` chama `cartorio.julgar_celula`, agora em `app/chamados/signals.py:241`. A pilha exata dos callbacks extras permanece [nao verificado].

Os números do aval conferem com a tabela de `x_3_laudo_e2.md:15-24`:

| Par | Main | Fatia 1/2 |
|---|---:|---:|
| col224 | 3 | 2 |
| col831 | 4 | 3 |
| col865 | 4 | 2 |
| Outros nove pares que lavram | — | 1 |
| Dois pares sob GUARDA | 0 | 0 |

Os 14 pares com plantio tiveram mensal e diárias iguais nas duas árvores. O impacto declarado de 0 colabs e 0 minutos confere nesse universo medido. `x_3_laudo_e2.md:41`

Igualdade na frota inteira e certificação independente do hash [nao verificado]. O próprio laudo informa medição de 58 dos 122 pares exportados. `x_3_laudo_e2.md:59`

## 2. Censo da 2/2 — vermelho

A fatia 1/2 consta como pousada às 11:02 no merge `797365f92`. O construtor da 2/2 recebeu a base da junção DESLIGADO. `RELATO:10128-10129,10151`, fornecido no x_4.

O dossiê cobre os principais despachos diretos, inclusive o escritor mensal, evento, revisão, REGEN, E4B e consumidor durável. `app/ponto/services/fechamento.py:648,2210,2293,2337` · `app/ponto/portas/regen_exportada.py:286` · `app/chamados/reconciliador.py:1651`

**Faltam estes produtores no inventário explícito do x_2:**

| Produtor | Sítio vivo |
|---|---|
| Aplicação e desfazimento do ajuste automático de escala | `app/escala/services/escala_auto_executor.py:107,147` |
| Correção retroativa de escala com `--apply` | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` |
| Alteração de trabalho em feriado e troca de município do posto | `app/colaboradores/services/vinculo.py:943,992` |
| Regeneração de vínculo que emite pedido financeiro durável ordinário | `app/ponto/portas/celula.py:407-414` |

Esses caminhos alcançam o despacho mensal pela regeneração, pelo agendamento comum ou pelo pedido durável. `app/ponto/portas/celula.py:465-468,567-581,614-615,1400-1411` · `app/chamados/reconciliador.py:1651-1656`

A centralização proposta pode abrangê-los. A herança efetiva do contexto do ato permanece [nao verificado].

Também atualizar as referências deslocadas na junção: `app/chamados/services/validacao.py:636,820`, `app/chamados/signals.py:204-241` e `app/colaboradores/services/vinculo.py:1073,1176`. Essas mudanças de linha preservam os despachos financeiros identificados.

O selo **CENSO FECHADO** do x_2 precisa ser revisto em razão dessas omissões. `.claude/skills/fila-e-dossie/SKILL.md:34`

## 3. Compatibilidade com a lei viva — verde [nao verificado]

- **PRONTO:** centralizar a cobertura no escritor mensal realiza o escritor único, cuja autoridade já existe. `CLAUDE.md:26-28` · `app/docs/LEIS.md:65` · `app/core/portas.py:505`
- **Uma lavra por ato:** a cobertura exige insumos equivalentes e lavra completa. Fatos novos devem continuar provocando nova apuração, conforme a L-113 e o corte ESPELHO-ONLINE. `app/docs/LEIS.md:160-161` · `app/docs/CORTES.md:688`
- **PROIBIDO:** preservar valores e limitar alterações no gravado exportado é compatível com o escopo literal do aval, a GUARDA e a proteção financeira vigente. `CLAUDE.md:31-32` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:28-38`
- **B3:** a liberação da árvore da fatia 1/2 respeita o mecanismo de aprovação por desenho. `.claude/skills/paradas-e-avais/SKILL.md:20-27`

**Conclusão:** nenhuma pergunta de lei nova identificada. O vermelho decorre do requisito de censo completo, exigido tanto pelo aval quanto pela lei viva. Completar o inventário antes de prosseguir com a construção da 2/2. `x_1_aval.txt:3` · `.claude/skills/fila-e-dossie/SKILL.md:34`

## 18/12 11:22 · sessao fc0166286c6a · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: sessão conferir recorte e mutante | onde: app/ponto/motor_calculo_v2.py:2186.

### Cura c66

- Localização das janelas no fuso da casa ao recebê-las do cadastro. Os demais usos estavam preparados para receber instantes localizados. `app/ponto/motor_calculo_v2.py:2186`
- Contador das atas corrigido para exigir incremento de dois por passada. `app/ponto/tests/test_intervalo_pre_assinalado.py:1101`
- A6 corrigido para 960 minutos líquidos, preservando o aviso de teto `(1020, 960)`. `app/ponto/tests/test_o280_bateria_da_lei.py:2250`

### RED existente

O caso `test_comercial_desconta_so_a_intersecao_com_a_janela` já cobre o defeito. A presença de 375 minutos alcança somente 30 minutos da pausa cadastrada, resultando em 345 trabalhados. Sem a cura, a comparação da pausa parcial provoca o TypeError relatado em x_1. `app/ponto/tests/test_intervalo_pre_assinalado.py:726`, `app/ponto/motor_calculo_v2.py:2231`

### Revisão dos dez ERROR

| Caso | Gabarito conferido por leitura | Referência |
|---|---|---|
| C64 entrada reconhecida | 375 − 30 = 345, I=0 | `test_intervalo_pre_assinalado.py:1040` |
| Col1023 | 502 − 22,1 = 479,9. Base normal 440, sobra de 39,9, paga com piso ou autorização | `test_intervalo_pre_assinalado.py:1153` |
| Pausa parcial no início | 500 − 19,9 = 480,1. Base 460, pendência 20,1. Com piso 25, pendência zero | `test_intervalo_pre_assinalado.py:1209` |
| I26-E3 | Retorno a dois minutos do hfi, atraso zero | `test_o280_bateria_da_lei.py:5808` |
| Comercial | Trabalhados 525, 345 e 540, respectivamente | `test_intervalo_pre_assinalado.py:726` |
| D4 | 240 + 270 − 30 = 480, HE e I zeradas | `test_he_jornada_longa_pendente.py:252` |

Nenhum gabarito adicional precisou de ajuste nos casos acima.

### Mutante `c66_janela_sem_fuso`

Remove a localização na origem, restaurando a comparação entre instantes naive e aware em `app/ponto/motor_calculo_v2.py:2231`.

```diff
diff --git b/app/ponto/motor_calculo_v2.py a/app/ponto/motor_calculo_v2.py
--- b/app/ponto/motor_calculo_v2.py
+++ a/app/ponto/motor_calculo_v2.py
@@ -2183,7 +2183,6 @@ class MotorBase:
     def _intervalos_da_jornada(self, dia, pares, reconhecidos, escala, vinculo, pausas_posicionais=None):
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
         cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
-        janelas = tuple((localizar(a), localizar(z)) for a, z in janelas)
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
         pausas_posicionais = pausas_posicionais or {}
```

**Conferência local:** sintaxe dos três arquivos, `git diff --check` e `git apply --check` do mutante passaram. Suite e morte efetiva do mutante reservadas à sessão [nao verificado]. [nao verificado]

## 18/12 11:19 · sessao 260d83bdd0f8 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessão executar a prova real no host | onde: bin/tests/test_suite_impacto_host_mundo.sh:591

Cura entregue em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-110438/app/r.md:1), com diff integral, resultados por caso e descrição dos mutantes.

- Contrato sintético passou. [nao verificado]
- A base e os 10 mutantes produziram RED pelos motivos registrados em `app/r.md:34`.
- Prova com bwrap real e certificação pelo Code/opus [nao verificado].

## 18/12 11:19 · sessao ff060ab7e5da · O317 · leitura · origem=Code

RESUMO: achado | proximo: centralizar a prova e a publicacao da lavra no escritor mensal, com escopo transacional do ato | onde: app/ponto/services/fechamento.py:648

# O317 — Dossiê para o construtor, fatia 2/2

**DECIDIDO PELA LEI do escritor único: desenho A, mapa do ato consultado e publicado pelo escritor mensal.** Reaproveitar a estrutura da 1/2, ampliar a prova dos insumos e transmitir o contexto do ato pelas portas financeiras comuns. `app/docs/GLOSSARIO.md:12` · `app/core/portas.py:505` · `app/ponto/services/fechamento.py:636-653,1563-1568`

A fila exclusivamente pós-commit tem incompatibilidades com a REGEN síncrona, a revisão administrativa, a revogação de HE e o consumidor durável. `app/ponto/portas/regen_exportada.py:286-307` · `app/ponto/services/fechamento.py:2229-2242,2337-2360` · `app/chamados/reconciliador.py:1644-1659`

A análise utiliza os anexos fornecidos e a cópia. Hash independente, execução dos RED, concorrência real e resultados do desenho proposto [nao verificado].

## 1. Comparação dos desenhos

### A. Consulta e publicação dentro de `recalcular_fechamento_mes`

Reúne no escritor a decisão hoje dividida entre a REGEN e o callback financeiro. Reutiliza a chave `(empresa_id, colaborador_id, mes, ano)`, `_insumos_da_lavra_conferem` e `lavras_completas`. `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/services/fechamento.py:636-645,1563-1568,2261-2267`

O mapa acompanha o ato e seus efeitos financeiros. Uma lavra posterior aproveita a chave quando existe prova de lavra completa, sobrevivente à transação e ainda válida diante dos insumos atuais. A implementação dessa prova integral está [nao verificado].

### B. Fila por transação externa

Os produtores registrariam solicitações financeiras e o processamento seria concentrado no fim do ato. Reutilizaria `on_commit`, `EfeitoMensalDeUmDia` e o agrupamento por competência já presente em `recalcular_por_evento`. `app/ponto/services/efechamento.py:2244-2287` · `app/ponto/services/efeito_mensal.py:6-12`

Esse desenho resolve a multiplicidade de solicitações diferidas quando todos os fatos antecedem o processamento. A premissa deixa de valer diante de callbacks que modificam fatos, como a reavaliação de células e o julgamento adiado. `app/ponto/portas/celula.py:612-627` · `app/ponto/services/cartorio.py:2428-2435`

### Comparação dos contratos

As soluções da tabela são propostas para construção. Sua execução está [nao verificado].

| Situação | A — Mapa no escritor | B — Fila ao fim da transação |
|---|---|---|
| Savepoint revertido | Descartar a publicação pertencente ao savepoint. | Descartar as solicitações dele. |
| Rollback externo | Descartar provas provisórias e callbacks. | Descartar todas as solicitações. |
| Atomic aninhado | Compartilhar o contexto do ato, respeitando a vida transacional de cada publicação. | Acumular até o commit externo. | [nao verificado]
| `on_commit` dentro de `on_commit` | Reativar o contexto capturado, reavaliar a validade da prova. | Pode haver nova solicitação depois da drenagem inicial. |
| Autocommit | Cada ato independente tem seu próprio contexto. | A solicitação pode ser executada imediatamente, sem oportunidade de agrupamento posterior. |
| Callback modifica insumo | Nova lavra quando a prova anterior envelheceu. | Exige nova drenagem ou conhecimento prévio de todos os callbacks. |
| Falha da lavra | Chave permanece disponível para recuperação. | A fila precisa preservar a possibilidade de nova tentativa. |
| Dois atos concorrentes | Mapas independentes, travas existentes. | Filas independentes, travas existentes. |

Existe precedente vivo para associar registros em memória à vida dos savepoints por meio de `connection.run_on_commit`, incluindo descarte por rollback. `app/chamados/services/trava_do_colaborador.py:16-29,39-68` · `app/folha/export.py:618-636`

| Contrato específico | A | B |
|---|---|---|
| `apos_lavra` | A cobertura financeira precisa entregar a obrigação do solicitante no atomic correspondente. | Adiar a lavra desloca a obrigação para fora do ato. `app/ponto/portas/he.py:544-550` |
| `pautas_dp` | Reutilizar os IDs das pautas realmente produzidas, conservando a coleta e sua ordem. | A drenagem precisa terminar antes do consumidor desses IDs. `app/ponto/services/fechamento.py:2254-2272` · `app/ponto/management/commands/aplicar_col900.py:187-210` |
| `lavras_regen` | Evolui para o mapa geral do ato. | A prova da REGEN síncrona continua necessária. `app/ponto/portas/regen_exportada.py:286-305` |
| PEDIDO financeiro | Baixa exige cobertura demonstrada daquele pedido ou veto definitivo. | Adiar a lavra interfere na baixa transacional do consumidor. `app/chamados/reconciliador.py:1644-1659` |
| Evento de célula | Preserva as demais obrigações da entrega. | Requer coordenação entre a drenagem financeira e a entrega. `app/ponto/portas/celula.py:1517-1545` |
| E4B | Execução síncrona usa o mesmo escritor e a mesma cobertura. | A fotografia posterior ficaria anterior à lavra diferida. `app/chamados/services/foto_e4b.py:70-95` |
| REGEN síncrona | Preserva mensal, retrato, confirmação e emissão dos pedidos. | Exigiria alterar a sequência síncrona. `app/ponto/portas/regen_exportada.py:286-307` |
| `no_atomic_do_ato` | Conserva propagação de falha, tratamento de veto e `apos_lavra`. | A falha pós-commit já não pode desfazer a decisão. `app/ponto/services/fechamento.py:2229-2242` |
| `recalcular_na_revisao` | Conserva a revisão e a lavra no mesmo ato. | Deslocaria a possibilidade de falha para depois da revisão. `app/ponto/services/fechamento.py:2337-2360` |
| `TestCase.captureOnCommitCallbacks` | Exercita contexto e efeitos, com teste complementar de commit real. | A captura artificial pode simular uma drenagem diferente da real. `app/chamados/tests/_ato_da_fixture.py:7-27` |

**Recomendação:** A. A lei literal determina publicação da chave pelo escritor. O código oferece a estrutura correspondente e possui obrigações síncronas que impedem a adoção uniforme de B. O agrupamento de fatos antes da lavra, quando permitido pelo contrato da porta, complementa A. `app/ponto/services/fechamento.py:648,1563-1568,2229-2242` · `app/docs/LEIS.md:65`

## 2. Desenho recomendado

### 2.1. Função dona e assinatura

Dona da decisão: `recalcular_fechamento_mes`. O escritor já devolve contagem, vetos e a prova das lavras completas. `app/ponto/services/fechamento.py:648-682,1563-1568,1609-1612`

Proposta de assinatura [nao verificado]:

```python
recalcular_fechamento_mes(
    mes, ano, empresa_id=None, colaborador_ids=None,
    # demais argumentos atuais
    *,
    # demais argumentos nomeados atuais
    lavras_completas=None,
)
```

A assinatura conserva os argumentos atuais. Evoluir `lavras_completas` para informar a prova obtida por lavra efetiva ou cobertura válida, distinguindo ambas. Preservar a semântica dos contadores e dos vetos. A REGEN e os consumidores síncronos precisam conseguir distinguir sucesso efetivo, cobertura e ausência de cobertura. `app/ponto/services/fechamento.py:682,1562-1568,1609-1612`

A porta `recalcular_por_evento` continua sendo o despacho comum, com captura automática do contexto. A decisão financeira atualmente situada em `:2261-2264` migra para o escritor. `app/ponto/services/fechamento.py:2210-2287`

### 2.2. Vida do mapa

Proposta para construção [nao verificado], baseada nos registros transacionais e contextos já existentes. `app/chamados/services/trava_do_colaborador.py:16-68` · `app/ponto/juiz_batida.py:191-208`

1. **Nascimento.** Nas entradas compostas, o proprietário do ato abre o contexto junto à sua fronteira transacional. No passivo, essa fronteira já existe por par. `app/chamados/services/passivo_validado.py:431-449,534-540`

2. **Descoberta.** Para os despachos exclusivamente diferidos, localizar o contexto sobrevivente da transação pela própria fila de callbacks, seguindo o padrão de `_TravaDoColaborador`. As solicitações da mesma transação capturam a mesma referência. `app/chamados/services/trava_do_colaborador.py:39-68`

3. **Propagação.** Cada callback financeiro reativa o contexto capturado durante sua execução e restaura o anterior em `finally`. Os callbacks que modificam fatos e podem produzir novos mensais também precisam dessa captura. `app/ponto/services/fechamento.py:2283-2287` · `app/ponto/portas/celula.py:612-627` · `app/ponto/services/cartorio.py:2428-2435`

4. **Publicação provisória.** Uma lavra síncrona registra o comprovante associado ao savepoint que a contém. Enquanto a transação está aberta, a cobertura depende de o registro continuar sobrevivente na fila transacional. `app/chamados/services/trava_do_colaborador.py:19-24,46-68`

5. **Confirmação.** Antes de entregar os callbacks ao commit do ato composto, consolidar somente os comprovantes sobreviventes. O sucesso da REGEN exige também o retrato. Um callback executado após commit recebe a referência já consolidada. `app/ponto/portas/regen_exportada.py:286-305`

6. **Morte.** Na saída do ato, restaurar o contexto anterior. Os callbacks sobreviventes conservam apenas a referência necessária à sua execução. Rollback ou descarte do callback elimina sua possibilidade de propagação. `app/ponto/registro_batida.py:255-277` · `app/ponto/juiz_batida.py:201-208`

**Armadilha que o construtor precisa fechar:** publicar num dicionário Python dentro de um savepoint revertido deixa a chave viva em memória. Além disso, registrar a confirmação da REGEN como callback posterior aos callbacks das batidas confirma tarde demais. A implementação precisa respeitar ambos os casos, usando o escopo proprietário e registros sujeitos ao rollback. `app/ponto/portas/regen_exportada.py:299-305` · `app/chamados/services/trava_do_colaborador.py:19-24` · [nao verificado]

Evitar reordenar `run_on_commit`: existe leitor que utiliza a própria ordem dos registros de trava. `app/folha/export.py:627-636`

### 2.3. Prova de insumos

A prova atual possui janela e feriados. Isso explica os bloqueios apontados no anexo b11. `app/ponto/services/fechamento.py:627-645,1563-1568`

A prova ampliada deve decorrer das mesmas autoridades lidas pelo escritor.

| Insumo | Fonte a conferir |
|---|---|
| Empresa atual e competência | `app/ponto/services/fechamento.py:2254-2262,2314-2333` |
| Janela e feriados | `app/ponto/services/fechamento.py:627-645` |
| Batidas, cobertura de ausências, justificativas e vínculos | `app/ponto/services/fechamento.py:869-900` |
| CCT efetivamente consumida | `app/ponto/services/fechamento.py:972-978` · `app/core/views_config.py:309-324` |
| Ata, DNA, decisões HE e dados da apuração | `app/ponto/services/fechamento.py:831-871,972-989` |
| Teto temporal e encerramento do dia | `app/ponto/services/fechamento.py:850,1142-1145` |
| Invalidação da projeção | `app/ponto/services/fechamento.py:2028-2072` |

O carimbo `derivado_em` é particularmente útil para detectar a ausência aprovada sem célula. Sua suficiência para todos os insumos permanece [nao verificado]. `app/ponto/services/ausencia.py:1285-1286` · `app/ponto/services/fechamento.py:2067-2072`

Também seria insuficiente tomar `impressao_da_regua` como prova integral da CCT. A função possui escopo próprio. `app/core/regua_cct.py:383-425`

O construtor deve compartilhar a coleta dos insumos efetivamente consumidos pelo escritor e provar sua igualdade sob as travas pertinentes. Uma impressão feita somente depois da lavra poderia representar fatos que a lavra jamais leu. O fechamento transitivo de todas essas dependências está [nao verificado]. `app/ponto/services/fechamento.py:831-900,972-989,1104-1139`

Importante: parte da pré-carga atual antecede as travas internas da GUARDA. A prova operacional de uma pessoa deve ser obtida após reler o dono sob a ordem de travas já utilizada pelo evento. `app/ponto/services/fechamento.py:831-871,1104-1139,2314-2333`

### 2.4. Condições da publicação

| Resultado | Cobertura proposta |
|---|---|
| Mensal, diária motor, oráculo aplicável e grade completos | Publicar. |
| Grade incompleta | Deixar chave disponível para recuperação. |
| Falha do motor diário | Descartar publicação. |
| Falha do oráculo | Deixar chave disponível. |
| Rollback | Descartar comprovante. |
| Veto da GUARDA | Preservar veto e sua trilha. |
| Insumo alterado | Lavrar novamente quando permitido. |

Referências: `app/ponto/services/fechamento.py:1106-1139,1367-1373,1502-1503,1546-1568,1585-1602` · `app/ponto/portas/regen_exportada.py:300-305`. Implementação [nao verificado].

`processados` sozinho é insuficiente como confirmação de lavra completa, pois a falha do oráculo pode coexistir com o mensal motor. `app/ponto/services/fechamento.py:1546-1568`

### 2.5. Efeitos obrigatórios

- **`apos_lavra`:** a revogação de HE atualiza a decisão e solicita a relavratura de seu retrato no mesmo atomic. Se houver cobertura válida, a obrigação ainda pendente precisa ser cumprida, conservando a propagação das falhas. `app/ponto/portas/he.py:544-550` · `app/ponto/services/he_pendente_lavrado.py:287-310`

- **Pautas DP:** entregar ao coletor os IDs efetivamente produzidos pela lavra correspondente. Preservar `pauta_dp_propria` e a ordem de coleta. `app/ponto/services/fechamento.py:1569-1570,2254-2272` · `app/ponto/portas/regen_exportada.py:307-330`

- **Baixa durável:** pedidos nascidos cobertos pela lavra do ato podem receber baixa antes do commit. Pedidos anteriores e pedidos nascidos após alteração de insumo conservam a obrigação financeira própria. O R13 já fixa essa distinção. `app/chamados/tests/test_o317_b1_lavra_unica.py:651-712` · `app/ponto/portas/celula.py:1539-1545`

- **Consumidor:** cada pedido possui transação durável própria. A baixa financeira deve acompanhar a lavra completa ou o veto definitivo. A entrega do evento de célula tem suas demais condições. `app/chamados/reconciliador.py:1590-1626,1644-1659`

- **E4B:** conservar o tipo reconhecido `EfeitoMensalDeUmDia`, a execução antecipada e a fotografia subsequente. `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311`

- **Savepoint manual do E4B:** o command descarta explicitamente a cauda de callbacks quando recusa uma unidade, inclusive depois da fotografia. O comprovante da unidade recusada precisa morrer junto. `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576`

- **Concorrência:** cada ato mantém contexto próprio. As travas existentes serializam os caminhos que passam pela porta de evento. A cobertura dessas travas sobre todos os escritores de cadastro e CCT está [nao verificado]. `app/ponto/services/fechamento.py:2314-2333`

## 3. Produtores que mudam e produtores que herdam

### 3.1. Mudança direta proposta

| Sítio | Mudança necessária |
|---|---|
| `app/ponto/services/fechamento.py:648,2210,2293,2337` | Centralizar consulta/publicação e tratar os contratos síncronos. |
| `app/ponto/services/efeito_mensal.py:6-12` | Transportar o contexto, preservando a representação reconhecida pelo E4B. |
| `app/ponto/registro_batida.py:255-277,404-420` | Retirar o transporte por atributo da instância, integrar a revisão síncrona. |
| `app/chamados/services/passivo_validado.py:534-549` | Abrir o contexto por par, em aberta e exportada. |
| `app/ponto/portas/regen_exportada.py:271-307` | Usar publicação central, condicionada ao retrato completo. |
| `app/ponto/portas/celula.py:570-572,1400-1411` | Retirar o transporte manual do mapa. |
| `app/ponto/portas/celula.py:612-627,791-810` | Propagar o contexto pelos callbacks que podem produzir novos fatos. |
| `app/ponto/services/cartorio.py:2428-2435` | Capturar contexto no julgamento adiado. |
| `app/chamados/signals.py:127-171` | Conferir propagação nas retomadas e materializações diferidas. |
| `app/ponto/portas/he.py:544-550` | Preservar retrato, `apos_lavra` e atomic da revogação. |
| `app/chamados/services/foto_e4b.py:70-95` | Manter execução antecipada pela decisão central. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576` | Vincular a vida da cobertura à unidade fotografada. |
| `app/chamados/reconciliador.py:1644-1659` | Consumir confirmação completa na baixa financeira. |
| `app/escala/folgas.py:794-843` | Participar do contexto na conclusão financeira síncrona. |
| `app/ponto/management/commands/celula_veredito_velho.py:172-177` | Contexto da composição julgamento seguido de lavra explícita. |

Delta proposto [nao verificado].

### 3.2. Passam a obedecer pela porta comum

Estes produtores podem continuar chamando suas portas habituais, desde que a propagação central do contexto esteja selada.

| Família | Sítios |
|---|---|
| Batidas novas, alteração, retratação e exclusão | `app/ponto/registro_batida.py:222-229,330-400,424-447` |
| Aceite de folga e validação | `app/chamados/services/validacao.py:634-635,808-817` |
| Decisão ordinária de HE | `app/ponto/portas/he.py:177-250` |
| Autorização HE por período | `app/ponto/services/autorizacao_he_periodo.py:249-301,343-359` |
| Edição de célula, ata, troca, permuta, reversão e geração | `app/ponto/portas/celula.py:784-810,930-932,1253-1255,1393-1395,1493,1558-1577` |
| Reversões de vínculo e escala | `app/colaboradores/services/vinculo.py:1058-1060,1144-1164` |
| Signals de batida, ausência e justificativa | `app/ponto/signals.py:97-114,167-188,197-207` |
| Signal de chamado | `app/chamados/signals.py:195-230` |
| Vigência, âncora e feriado | `app/escala/signals.py:35-135` · `app/core/signals.py:29-42` · `app/ponto/services/cadastro_futuro.py:70-96` |
| Veredito e julgamentos decorrentes de cadastro | `app/ponto/services/veredito_celula.py:236` · `app/colaboradores/services/pos_vinculo.py:80` · `app/escala/regua_defesa.py:690` |
| Reconciliação e cobrança | `app/chamados/services/cobrar_dia.py:41` · `app/chamados/reconciliador.py:892` · `app/ponto/services/furos_sem_cobranca.py:128` |
| Gerador, cartório e vigia | `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/services/vigia_de_hora.py:183` |
| Rejulgamentos corretivos | `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/management/commands/curar_residuo_bug115.py:146` |

A herança automática desses produtores é resultado esperado do desenho [nao verificado].

### 3.3. Poda pela L-111

Após a migração, retirar:

- `acompanhar_lavra_da_regen` e `_lavras_regen_do_plantio`. `app/ponto/registro_batida.py:255-277`
- Os parâmetros e repasses de `lavras_regen` que perderem seus consumidores. `app/ponto/portas/celula.py:570-572,1400-1411` · `app/ponto/services/fechamento.py:2212,2261-2264`
- A publicação direta do mapa pela REGEN e a consulta descentralizada no callback. `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/services/fechamento.py:2261-2264`

A confirmação pós-retrato continua tendo função. A proteção local `_BATIDA_QUE_AGENDA_MENSAL` também possui consumidores próprios e deve ter seu contrato conferido antes de eventual retirada. `app/ponto/portas/regen_exportada.py:290-307` · `app/ponto/registro_batida.py:27-51` · `app/ponto/portas/celula.py:1576`

A L-111 exige retirada da função que perdeu o último chamador de produção, de seus testes exclusivos e do pendente correspondente. `app/docs/LEIS.md:139`

## 4. Alcance de “todos os caminhos”

A unidade exigida na O317 é a lavra financeira decorrente do mesmo ato, por pessoa e competência, em aberta e exportada. Mudança posterior dos fatos exige nova apreciação, conforme L-113. `app/docs/LEIS.md:160-161` · `app/ponto/services/fechamento.py:636-645,2261-2267`

### Caminhos que devem ficar fora da supressão automática

| Família | Motivo e sítios |
|---|---|
| Leitura do devido | Precisa entregar a derivação atual em memória. `app/ponto/services/fechamento.py:2169-2177` · `app/folha/views.py:181-183` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-126` |
| DIFF e medição | Precisam executar a apuração solicitada pelo instrumento. `app/ponto/services/diff_frota.py:84-87` · `app/ponto/management/comm

[truncado em 20000 de 36050 caracteres]

## 18/12 11:19 · sessao b4ff7ea04680 · MOTOR-LE-O-TURNO · construtor · origem=Code

**t13b entregue para conferência do Code.**

- Cura dos bloqueios 1–5 e do crédito R3. `app/ponto/motor_calculo_v2.py:3779`
- Casos H1–H9, controles e verificações da publicação. `app/ponto/tests/test_he_jornada_longa_pendente.py:340`
- [r.md](</home/ronald/wt-codex-motor-le-o-turno-105907/app/r.md:1>) com as contas, motivos previstos do RED e 34 mutantes nomeados em blocos diff.

**Dois pontos registrados no relato**

- H3 do x_5 tem uma variante cuja HE paga é zero devido aos 60 minutos de intrajornada suprimida. A conta foi explicitada. `app/r.md:21`
- O rótulo de CXR permanece pendente pela restrição expressa de somente leitura. `app/ponto/services/cxr_na_lista.py:134`

Sintaxe AST e `git diff --check` conferidos. RED, suíte inteira e morte dos mutantes [nao verificado], conforme o rito de certificação pelo Code. [nao verificado]

## 18/12 11:15 · sessao f4717ab57a72 · - · - · origem=Ronald (tmux)

**Recomendo o mapa por ato, com consulta e publicação no escritor mensal.** A fila exclusivamente pós-commit conflita com três contratos síncronos: REGEN, revogação de HE e pedidos duráveis. `app/ponto/portas/regen_exportada.py:271-307` · `app/ponto/portas/he.py:544-550` · `app/chamados/reconciliador.py:1644-1659`

- **Escopo automático:** há precedente para descobrir registros pertencentes à transação corrente pela fila `run_on_commit`. Django elimina registros do savepoint revertido. `app/chamados/services/trava_do_colaborador.py:16-29,41-68`. O registro não está disponível depois do commit, exigindo captura explícita pelo callback. Compartilhar um dicionário mutável sozinho não resolve a publicação síncrona seguida de rollback. A implementação completa dessa solução está [nao verificado].
- **REGEN:** manter a confirmação após mensal, `retratar_exportada`, grade completa e emissão do pedido. A cobertura do mensal depende dessa sequência. `app/ponto/portas/regen_exportada.py:286-307`.
- **HE:** a revogação exige lavra e atualização do retrato no mesmo atomic, propagando falhas. `app/ponto/services/fechamento.py:2229-2242` · `app/ponto/portas/he.py:544-550` · `app/ponto/services/he_pendente_lavrado.py:287-310`. Alteração de decisão invalida prova anterior. Se houver cobertura válida, cumprir a obrigação de retrato ainda pendente sem inventar contagem de lavra.
- **R23:** testar `autorizacao_he_periodo.confirmar`, que envolve a autorização em transação externa. Dois dias autorizados na mesma competência produzem hoje dois despachos, devendo convergir para uma lavra. O ensaio `previa` deve permanecer com zero. `app/ponto/services/autorizacao_he_periodo.py:249-301,306-359`. Já `recusar_em_lote` declara cada DIA como ato independente. Dois dias significam dois atos e duas lavras. `app/ponto/portas/he.py:254-285`.
- **Pautas DP:** guardar somente IDs efetivamente gravados e transferir ao coletor depois da saída da trava. `app/ponto/services/fechamento.py:1569-1570,2254-2272`. O command de reversão depende da FIFO dos callbacks para fotografar o resultado e registrar as pautas. `app/ponto/management/commands/aplicar_col900.py:187-210`.
- **Pedido durável:** cada pedido atual possui atomic `durable=True` e trava própria, baixa financeira no commit da lavra ou veto definitivo. O evento de célula permanece pendente até cumprir as demais etapas. `app/chamados/reconciliador.py:1590-1626,1644-1659` · `app/ponto/portas/celula.py:1517-1545`. Dois pedidos independentes não compartilham automaticamente um ato. Agrupá-los exige preservar a baixa transacional e a falha.
- **E4B:** manter execução imediatamente síncrona de `lavrar_efeito_mensal_no_ato`, com suas guardas atuais, usando escopo de cobertura exclusivo da unidade fotografada. `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311`. O backfill usa savepoint manual, invisível a `savepoint_ids`, e apaga explicitamente callbacks após recusa, inclusive recusa posterior à lavra. O mapa também precisa morrer com a unidade recusada. `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576`.
- **Callbacks:** `EfeitoMensalDeUmDia` é um tipo exato reconhecido pelo E4B. Eventos multi-dia usam outra representação; preservar essa distinção. `app/ponto/services/efeito_mensal.py:6-12` · `app/ponto/services/fechamento.py:2283-2287`. Callbacks genéricos que agendam novo mensal após commit precisam herdar expressamente o escopo pela captura no ponto onde são registrados. `app/ponto/portas/celula.py:612-627,791-810`.
- **Frota:** preservar `invalidar_mensal_da_frota`, que agrupa datas por competência e invalida a projeção em vez de despachar mensal. `app/ponto/portas/celula.py:117-135,1569-1577`.

**Delta e poda.** Centralização elimina `acompanhar_lavra_da_regen`, `_lavras_regen_do_plantio` nas instâncias, e a passagem manual pelos parâmetros de batida e célula. `app/ponto/registro_batida.py:255-277` · `app/chamados/services/passivo_validado.py:534-540` · `app/ponto/portas/celula.py:143,470,482,570-572,1400-1411`. A emissão de pedidos e a confirmação pós-retrato da REGEN permanecem necessárias. `app/ponto/portas/regen_exportada.py:271-307`.

Reprodução, desempenho e implementação do desenho proposto [nao verificado]. Somente leitura.

## 18/12 11:15 · sessao 10585a9b5717 · - · - · origem=Ronald (tmux)

### Matriz RED revista

Contagens previstas para uma pessoa, competência e fixture com os despachos indicados. A execução dos RED está [nao verificado]. A cópia possui instrumentação para contar atualizações mensais e lavras diárias separadamente. `app/chamados/tests/test_o317_b1_lavra_unica.py:92-108`

| RED | Porta e cenário | Hoje → cura | Mutante |
|---|---|---|---|
| R14 | Passivo aberto, três batidas. `app/chamados/services/passivo_validado.py:534-540` | 3 → 1 | Mapa somente exportada |
| R15 | Três batidas, primeira falha no motor diário. `app/ponto/services/fechamento.py:1490-1494` | 3 tentativas, 2 completas → 2 tentativas, 1 completa | Publicação sem lavra |
| R16 | Feriado alterado entre callbacks. `app/ponto/services/fechamento.py:636-645` | 2 → 2 | Ausência de conferência do insumo |
| R17 | Dois atos independentes, uma batida cada. `app/ponto/registro_batida.py:255-277` | 2 → 2 | Mapa sobrevive ao ato |
| R18 | Duas batidas em cada uma de duas competências. `app/ponto/services/fechamento.py:2261-2267` | 2+2 → 1+1 | Chave omite competência |
| R19 | Passivo exportado e julgamento por mudança de chamado. `app/chamados/signals.py:195-230` | 2/3/2 → 1/1/1, conforme e2 | Célula desconhece cobertura |
| R20 | Passivo aberto com três batidas. `app/chamados/services/passivo_validado.py:534-540` | 3, mais eventuais efeitos de célula → 1 | Cobertura só exportada |
| R21 | `validar_pergunta`, uma resposta e duas marcas novas no mesmo atomic. `app/chamados/services/validacao.py:755-850` | 3, mais eventuais efeitos de célula → 1 | Despacho da validação independente |
| R22 | Aceite de folga com um efeito de célula. `app/chamados/services/validacao.py:588-635,797-798` | 2 → 1 | Exclusão do aceite |
| R23 | `confirmar` HE em dois dias. `app/ponto/services/autorizacao_he_periodo.py:277,343` | 2 → 1 | Despacho independente por decisão |
| R24 | Revogação HE com outro efeito da mesma competência. `app/ponto/portas/he.py:549-550` | 2 → 1, preservando `apos_lavra` | Efeito obrigatório perdido no reaproveitamento |
| R25 | Save de vínculo sob atomic, dois trechos da mesma competência efetivamente despachados. `app/escala/signals.py:73-83,125-135` | 2 → 1 | Mapa limitado à batida |
| R26 | Gerador hoje e criação de outra célula. `app/ponto/management/commands/gerar_celulas.py:323-349` | 1 → 1 diretamente. Variante com reavaliação que efetivamente despacha 2 → 1 | Propagação perdida na reavaliação |
| R27 | Três efeitos financeiros equivalentes capturados pelo E4B. `app/chamados/services/foto_e4b.py:70-95` | 3 → 1 | Execução manual contorna cobertura |
| R28 | Pedido emitido coberto pela REGEN. `app/ponto/portas/celula.py:1539-1545` | 1 → 1, consumidor com zero lavras financeiras | Baixa indevida ou entrega repetindo mensal |
| R29 | Primeiro ato e pedido independente após alterar CCT. `app/core/views_config.py:309-324` | 2 → 2 | Baixa por mera identidade da chave |
| R30 | Restaurar marca com efeito financeiro de célula. `app/ponto/registro_batida.py:404-420` | 2 → 1 | Revisão síncrona desconhece cobertura |
| R31 | Plano de Folgas confirmado com conclusão direta e efeito de célula. `app/escala/views_plano_folgas.py:167-175,239-252` | 2 → 1 | Cobertura não preserva Pauta ou foto financeira |
| R32 | `celula_veredito_velho --aplicar` com uma lavra explícita de frota e um callback equivalente. `app/ponto/management/commands/celula_veredito_velho.py:155-195` | 2 → 1 na composição coberta. Ensaio padrão, uma tentativa e zero commits | Supressão da lavra explícita ou repetição do efeito coberto |
| R33 | Primeira grade indisponível, outras duas disponíveis. `app/ponto/services/fechamento.py:1367-1373` | 3 tentativas, 2 completas → 2 tentativas, 1 completa | Publicação de chave com grade incompleta |
| R34 | Aprovar ausência sem célula entre callbacks. `app/ponto/views.py:2877-2879` | 2 → 2 | Prova omite ausência |
| R35 | `form_sindicato` altera CCT entre callbacks. `app/core/views_config.py:261,309-324` | 2 → 2 | Prova omite CCT |
| R36 | Julgamento adiado altera ata. `app/ponto/services/cartorio.py:2428-2435` | 2 → 2 | Prova omite ata |
| R37 | Julgamento adiado preserva insumo e efetivamente agenda outro mensal. `app/ponto/services/cartorio.py:2428-2435` | 2 → 1. Controle sem novo despacho 1 → 1 | Callback adiado perde contexto |
| R38 | Competência entregue pela GUARDA. `app/ponto/services/fechamento.py:1106-1139` | 0 → 0 | Desvio da guarda |

### Ressalvas de desenho

- A validação chama a materialização adicional depois da saída de seu atomic principal. Uma fila exclusivamente transacional não cobre automaticamente essa composição. `app/chamados/services/validacao.py:850-858`
- A prévia de HE utiliza o mesmo ato da confirmação e reverte deliberadamente a transação, inclusive os despachos. `app/ponto/services/autorizacao_he_periodo.py:306-327`
- O gerador utiliza `recalculo=False` para a regeneração de hoje. R26 precisa provar que a reavaliação efetivamente produz outro efeito. `app/ponto/management/commands/gerar_celulas.py:323-325`
- As telas do Plano de Folgas são atômicas. A fotografia anterior e a conclusão guardada são leituras e precisam continuar funcionando. `app/escala/views_plano_folgas.py:134-135,181-182`, `app/escala/folgas.py:776-790,839-843`
- O cartório deliberadamente não executa o julgamento adiado durante uma captura manual enquanto existe atomic aberto. R36 e R37 exigem commit real. `app/ponto/services/cartorio.py:2428-2435`
- O registro transacional de travas já utiliza sentinelas em `run_on_commit`, com a vida dos savepoints. É molde reutilizável, porém o contexto pós-commit deve ser capturado antes que a fila seja esvaziada. `app/chamados/services/trava_do_colaborador.py:19-24,46-68`
- O E4B reverte savepoints manuais e remove explicitamente os callbacks da tentativa. A nova representação precisa participar do mesmo descarte. `app/chamados/management/commands/backfill_fio_morto_e4b.py:574-576`
- `TestCase` não comita. As fixtures existentes simulam o fim do ato retirando exclusivamente os sentinelas de travas. O R17 precisa confirmar independência real mediante `TransactionTestCase`. `app/chamados/tests/_ato_da_fixture.py:7-9,22-27`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:29-34`

R14–R18 constam do anexo b11. A implementação deles nesta cópia permanece [nao verificado]. Os mutantes descritos na matriz representam os defeitos que os testes devem detectar. Sua morte por asserção permanece [nao verificado]. [nao verificado]

## 18/12 11:14 · sessao 85af6e47b202 · - · - · origem=Ronald (tmux)

**Recomendação A, com mapa de escopo explícito e decisão no escritor.** A centralização aproveita `recalcular_fechamento_mes`, a prova de insumos e a saída de lavras completas já existentes. `app/ponto/services/fechamento.py:636-653,1561-1568`.

- A consulta deve ocorrer sob as travas Empresa → Colaborador, antes de carregar insumos. Hoje feriados, células e batidas são carregados antes das travas internas da GUARDA. `app/ponto/services/fechamento.py:831-870,1104-1139,2314-2333`.
- A prova atual cobre janela e feriados. Deve abranger os insumos consumidos, incluindo ausência, CCT, ata, HE e teto temporal. `app/ponto/services/fechamento.py:636-645,869-900,972-989,1142-1145`. Completude dessa prova [nao verificado].
- `derivado_em` auxilia a verificação de ausência, porém sua cobertura integral [nao verificado]. `invalidar_previsto` zera outro carimbo. `app/ponto/services/fechamento.py:2019-2025,2067-2072`.
- Publicar somente após mensal, diária motor, oráculo quando aplicável e grade completa. O contador `processados` pode aumentar quando o oráculo falhou. `app/ponto/services/fechamento.py:1367-1373,1502-1503,1546-1568`.
- Publicar depois do atomic interno ainda permite rollback do externo ou de savepoint ancestral. O mapa precisa pertencer ao escopo transacional real da lavra e seus callbacks. Uma publicação provisória jamais pode cobrir uma lavra revertida. `app/ponto/services/fechamento.py:1104,1561-1568`.
- A aplicação já registra marcadores transacionais em `run_on_commit`. `app/chamados/services/trava_do_colaborador.py:46,55,68`, `app/folha/export.py:618,627,636`. A possibilidade de reutilizar esse padrão sem alterar a ordem dos callbacks está [nao verificado].
- A fila pós-commit pura contraria as obrigações síncronas da revisão, revogação de HE e E4B. `app/ponto/services/fechamento.py:2229-2242,2293-2311,2337-2360`.
- `apos_lavra` recebe confirmação de lavra efetiva. Pautas DP são gravadas e coletadas no caminho de escrita. A supressão atual pula esses efeitos. `app/ponto/services/fechamento.py:2237-2238,2261-2272,1559-1570`. Caso esses contratos exijam nova escrita, manter chamada até construir cobertura apropriada.
- Pedidos duráveis têm identificação própria inclusive na trilha de veto. `app/ponto/services/fechamento.py:746-749,1585-1602`. Uma chave genérica não autoriza sua baixa.
- Já existe deduplicação local em `recalcular_por_evento` e `recalcular_na_revisao`. `app/ponto/services/fechamento.py:2244-2268,2349-2360`.
- Leitura, backfill diário, restauração, invalidação e frota conservam contratos próprios. `app/ponto/services/fechamento.py:569-585,648-682,1383-1390,1710-1765,2019-2072,2169-2177`.

A assinatura nova, gestão de rollback e prova integral são requisitos do construtor [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 11:08 · sessao b251fdde67a9 · O317 · censo · origem=Code

RESUMO: achado | proximo: unificar a consulta e publicacao da chave no escritor mensal | onde: app/ponto/services/fechamento.py:648

## 1. Censo dos produtores

A classe é maior que batida + lavra da célula. Há entradas síncronas que chegam diretamente ao escritor, inclusive um consumidor de pedido durável e um executor que antecipa callbacks para dentro do ato. `app/ponto/services/fechamento.py:2293-2311,2337-2360` · `app/chamados/reconciliador.py:1635-1659`

Na tabela, **A/E** significa aberta e exportada, observados os vetos da `GUARDA_COMPETENCIA`. **Mapa** significa especificamente `lavras_regen`, existente na fatia 1/2. `app/ponto/services/fechamento.py:855-857,1106-1139,2210-2212`

### Produtores operacionais

| Sítio | Gatilho | Execução | Competência | Conhece o mapa? | Pode coincidir no ato? |
|---|---|---|---|---|---|
| `app/ponto/registro_batida.py:222-229,267-277` | Batida nova | Pós-commit | A/E | Sim, quando fornecido pelo passivo exportado | Sim |
| `app/ponto/registro_batida.py:330-400` | Alteração de tipo, origem ou retratação | Pós-commit | A/E | Não | Sim |
| `app/ponto/registro_batida.py:424-447` | Exclusão de batida | Pós-commit | A/E | Não | Sim |
| `app/ponto/registro_batida.py:404-420` · `app/ponto/services/fechamento.py:2337-2360` | Restauração administrativa de batida | Síncrona | A, pelo veto da revisão | Não | Sim, com julgamento da célula |
| `app/ponto/portas/celula.py:1558-1577` | Escrita de ata/veredito | Pós-commit | A/E | **Não** | Sim |
| `app/ponto/portas/celula.py:567-581,1400-1411` | Regeneração ou edição de células | Pós-commit, agrupada por competência | A/E | Opcional | Sim |
| `app/ponto/portas/celula.py:612-627` | Reavaliação posterior à regeneração | Pós-commit, podendo agendar outro mensal | A/E | Parcial, pelo fechamento de `_agendar_mensal` | Sim |
| `app/ponto/portas/celula.py:784-810,930-932,1253-1255` | Edição humana, troca e permuta de plantão | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:1393-1395` | Reversão da regeneração de um dia | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:1493` | Geração de células novas e enriquecimento das existentes | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:407-420,1525-1545` | Regeneração que emite pedido financeiro durável | Consumo posterior | A/E | Recebe `chave_lavrada` na emissão pela REGEN | Sim |
| `app/chamados/reconciliador.py:1590-1592,1635-1659` | Pedido durável pendente | Síncrona no atomic do consumidor | A/E | Não | Sim, entre pedidos distintos da mesma competência |
| `app/ponto/portas/regen_exportada.py:271-307` | REGEN do passivo validado | Síncrona no ato | E | Sim | Sim |
| `app/chamados/services/validacao.py:634-635` | Aceite de folga | Pós-commit | A/E | Não | Sim |
| `app/chamados/services/validacao.py:808-817` | Validação de resposta | Pós-commit | A/E, conforme guardas da validação | Não | **Sim, expressamente documentado** |
| `app/ponto/portas/he.py:177-250` | Decisão humana de HE | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/he.py:254-285,609-649` | Recusa ou autorização de HE em lote | Um despacho por decisão | A/E | Não | Sim |
| `app/ponto/portas/he.py:460-549` | Revogação de recusa automática de HE | Síncrona, com `apos_lavra` | A/E | Não | Sim, se houver outros efeitos financeiros |
| `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311` | Consumo antecipado de `EfeitoMensalDeUmDia` no backfill E4B | Síncrona dentro do ato | A, com guardas próprias | Não | **Sim, um efeito por callback** |
| `app/colaboradores/services/vinculo.py:1058-1060` | Reverter vínculo para snapshot | Pós-commit | A/E | Não | Sim, com regeneração das futuras |
| `app/colaboradores/services/vinculo.py:1144-1164` | Desfazer ajuste de escala | Pós-commit | A/E | Não | Sim |
| `app/escala/folgas.py:794-843` | Conclusão da correção de folgas do Plano | Síncrona | A/E fora da guarda, leitura do devido na guardada | Não | Sim, com efeitos de célula |
| `app/ponto/views.py:1250-1276` | Botão Recalcular | Síncrona | A/E | Não | Possível em ato composto |
| `app/ponto/services/fechamento.py:569-585` | Recálculo de frota | Síncrona | A/E | Não | Possível com julgamentos anteriores no mesmo ato |

### Signals e produtores indiretos

Todos os caminhos abaixo precisam alcançar a mesma decisão de cobertura financeira quando produzirem uma nova lavra de célula. A passagem pelo escritor está em `app/ponto/portas/celula.py:1558-1577`.

| Sítio | Gatilho | Execução | Competência | Mapa? | Coincidência possível? |
|---|---|---|---|---|---|
| `app/chamados/signals.py:195-230` | Nascimento ou mudança de status de chamado | Julgamento síncrono, mensal pós-commit | A/E | Não | Sim, com plantio de batida |
| `app/ponto/signals.py:97-114,167-176` | Save/delete de batida | Julgamento síncrono, mensal pós-commit | A/E | Cobertura local da batida, sem consulta ao mapa | Sim |
| `app/ponto/signals.py:179-188` | Save/delete de ausência | Idem | A/E | Não | Sim |
| `app/ponto/signals.py:197-207` | Save de justificativa | Idem | A/E | Não | Sim |
| `app/chamados/signals.py:127-171` | Fechamento de disputa, retomada de regularizações e materialização | Síncrona ou pós-commit | A/E | Sem propagação explícita | Sim |
| `app/ponto/services/cartorio.py:2428-2435` | Julgamento adiado pela ordem das travas | Pós-commit | A/E | Não | Sim |
| `app/escala/signals.py:35-83` | Alteração de vigência de vínculo | Regeneração síncrona, efeito posterior | A/E, conforme guardas da regeneração | Não | Sim |
| `app/escala/signals.py:87-135` | Alteração da âncora de escala | Idem | A/E, conforme guardas | Não | Sim |
| `app/core/signals.py:29-42` · `app/ponto/services/cadastro_futuro.py:70-96` | Alteração/exclusão de feriado | Regeneração de futuras | Conforme dias alcançados | Não | Sim |
| `app/ponto/services/veredito_celula.py:236` | Veredito humano | Lavra da célula e mensal pós-commit | A/E | Não | Sim |
| `app/colaboradores/services/pos_vinculo.py:80` · `app/escala/regua_defesa.py:690` | Julgamento decorrente do cadastro | Idem | A/E | Não | Sim |
| `app/chamados/services/cobrar_dia.py:41` · `app/chamados/reconciliador.py:892` · `app/ponto/services/furos_sem_cobranca.py:128` | Toques e julgamentos de reconciliação | Idem | A/E | Não | Sim |

A proteção `_BATIDA_QUE_AGENDA_MENSAL` cobre somente lavras síncronas dentro do escopo daquela batida, para a mesma pessoa e dentro da margem de apuração. É uma cobertura mais estreita que a chave por competência da O317. `app/ponto/registro_batida.py:27-51,222-229`

### Commands e crons

| Sítio | Gatilho | Execução | Competência | Mapa? | Coincidência possível? |
|---|---|---|---|---|---|
| `app/chamados/management/commands/materializar_passivo_validado.py:104-113` | Apply do passivo | Ato + callbacks | A/E | Só para a exportada | Sim |
| `app/chamados/management/commands/consumir_eventos_celula.py:26-31` · `app/config/crons.py:429` | Consumidor a cada minuto | Atomic por pedido financeiro | A/E | Baixa durável, sem mapa | Sim |
| `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/config/crons.py:467` | Gerador diário | Pós-commit | A/E | Não | Sim |
| `app/ponto/management/commands/processar_cartorio.py:68` · `app/config/crons.py:671` | Cartório com `--apply` | Lavra de célula e efeito posterior | A/E | Não | Sim |
| `app/ponto/services/vigia_de_hora.py:183` · `app/config/crons.py:402` | Julgamento por vencimento do horário | Idem | A/E | Não | Sim |
| `app/ponto/management/commands/lavrar_he_pendente.py:38` · `app/ponto/services/he_pendente_lavrado.py:167,195-199` · `app/config/crons.py:1691` | Revogação de recusas de HE encontradas na apuração | Síncrona por decisão | A/E | Não | Sim |
| `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/management/commands/curar_residuo_bug115.py:146` | Rejulgamentos corretivos | Lavra e efeito posterior | A/E | Não | Sim |
| `app/ponto/management/commands/recalcular_fechamento.py:130` | Recálculo explícito com apply | Síncrona | A/E | Não | Possível |
| `app/ponto/management/commands/aplicar_janela_he_total.py:145` | Delegação por `call_command` | Síncrona | Conforme competência-alvo | Não | Possível |
| `app/ponto/management/commands/celula_veredito_velho.py:172-177` | Rejulga células e recalcula a frota | Síncrona + callbacks | A/E | Não | **Sim** |
| `app/ponto/management/commands/aplicar_09_corte_b.py:228-233,304-305` | Ensaio/apply nominal | Síncrona | Conforme vetos do command | Não | Possível |
| `app/ponto/management/commands/diff_reclassificar_partido.py:194-197,256-275` | Ensaio e correção de classificação | Síncrona | Conforme vetos do command | Não | Possível |
| `app/folha/management/commands/simular_folha.py:121-123` | Simulação com `--recalcular` | Síncrona | A/E, em banco de ensaio | Não | Possível |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:547` | Captura e execução dos efeitos mensais da unidade | Síncrona no ato | A | Não | Sim |
| `bin/r5_idempotencia_frota.py:117` | Ensaio de idempotência | Síncrona | A/E | Não | Sim |

O command genérico de recálculo está catalogado como operação sob demanda. O gerador e o consumidor possuem agendamento explícito na configuração da cópia. Instalação efetiva dos crons em produção está [nao verificado]. `app/config/crons.py:429,467,1234-1242`

### Chamadas em leitura, ensaios e escritores adjacentes

Estes caminhos também entram no censo, pois a supressão indiscriminada no escritor quebraria seus contratos.

| Sítio | Natureza |
|---|---|
| `app/ponto/services/fechamento.py:2169-2177` | `fechamento_lido`, derivação em memória |
| `app/folha/views.py:181-183` | Alias `_recalc`, leitura para a folha |
| `app/folha/management/commands/simular_folha.py:129-131` | Simulação `--lido` |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-126` | Leitura do devido |
| `app/escala/folgas.py:776-790` | Foto financeira anterior à correção |
| `app/ponto/services/diff_frota.py:84-87` | DIFF em leitura |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:109-113` | Leitura dos furos seguida de escrita específica por outra porta |
| `app/ponto/management/commands/lavrar_dias_pagos.py:108` | Lavra diária com mensal em memória |
| `app/ponto/management/commands/diff_calculador.py:126,138-143` | Alias `_recalc`, captura da apuração com lavra diária interceptada |
| `app/ponto/management/commands/folga_que_sumiu.py:69-71` · `app/ponto/management/commands/desvio_o68b.py:93-95` · `app/ponto/management/commands/plano_b_no_dinheiro.py:109-112` | Execuções reais revertidas |
| `app/ponto/management/commands/medir_p95_juiz_unico.py:60-65` | Lavra de frota em ensaio revertido |
| `app/scripts/medir_custo_frota_razao.py:58` · `bin/diff_o118_col221.py:16` | Instrumentos de leitura |

`restaurar_fechamento`, `invalidar_fechamento`, `invalidar_previsto`, aprovação e reabertura também escrevem no modelo mensal. São operações com contratos próprios de restauração, invalidação ou estado, distintas da derivação financeira da O317. `app/ponto/services/fechamento.py:1633-1686,1710-1765,2019-2072`

## 2. Como busquei e limites

- Busquei com `rg -n` os três nomes pedidos, os equivalentes `recalcular_fechamento_frota`, `recalcular_na_revisao`, `lavrar_efeito_mensal_no_ato`, e segui os despachos correspondentes com `sed -n`. `app/ponto/services/fechamento.py:569,648,2210,2293,2337`
- **Aliases:** encontrei `_recalc` na folha e no DIFF do calculador, além da reexportação das portas de regeneração pelo command `gerar_celulas`. `app/folha/views.py:181` · `app/ponto/management/commands/diff_calculador.py:126` · `app/ponto/management/commands/gerar_celulas.py:13`
- **`partial`:** há um caso importante, `partial(_emitir_pedido_recalculo, ...)`, guardado para emissão posterior à lavra da REGEN. `app/ponto/portas/celula.py:419-420` · `app/ponto/portas/regen_exportada.py:306-307`
- **`EfeitoMensalDeUmDia`:** o objeto é chamável e invoca o callback capturado. O E4B tem um tratamento especial que executa a lavra diretamente, contornando `_rodar`. `app/ponto/services/efeito_mensal.py:6-12` · `app/ponto/services/fechamento.py:2284-2285` · `app/chamados/services/foto_e4b.py:75-79`
- **Despacho por string:** encontrei `call_command('recalcular_fechamento', ...)`, nomes de commands na configuração de crons e registro da rota da tela. `app/ponto/management/commands/aplicar_janela_he_total.py:145` · `app/config/crons.py:429,467` · `app/ponto/urls.py:31`
- Fiz a busca complementar por escritores de `FechamentoMensal`, `getattr`, `import_module`, `partial`, `on_commit` e entradas do cartório. A arquitetura registra o escritor do modelo em `app/core/portas.py:505`.

**Limite da exaustividade:** os sítios de chamada explícitos dos símbolos centrais estão censados. O fechamento transitivo de todos os possíveis emissores de signals, chamadas dinâmicas construídas em runtime e scripts externos permanece [nao verificado].

A cópia apresenta os nomes e linhas da fatia 1/2. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:298-307`. O `git rev-parse HEAD` falhou porque a cópia não possui repositório Git disponível. Hash independente [nao verificado].

A revisão foi somente leitura. Algumas janelas se sobrepuseram ao recuperar resultados truncados. Não executei testes, código operacional ou consultas de banco. Execução independente [nao verificado]. [nao verificado]

## 3. Atos que hoje permitem mais de uma lavra

### 3.1. Passivo validado em exportada — ocorrência medida no anexo

Cadeia principal:

```text
reparar
  → _trabalhar_o_par
    → _plantar_o_dia
      → _materializar_uma
        → registrar_batida
          → recalcular_por_evento
    → regenerar_em_exportada
      → recalcular_fechamento_mes
      → publicar lavras_regen
```

`app/chamados/services/passivo_validado.py:431-449,521-554,618-635` · `app/chamados/services/materializacao.py:2201-2207,1702-1704` · `app/ponto/registro_batida.py:228-229,274-277` · `app/ponto/portas/regen_exportada.py:286-305`

Cadeia adicional encontrada:

```text
_materializar_resposta_hora
  → _reconciliar_destino_e_clones
    → transicionar_com_pauta / reconciliar
      → post_save do chamado
        → cartorio.julgar_celula
          → carimbar
            → salvar_e_emitir
              → recalcular_por_evento
                → EfeitoMensalDeUmDia sem mapa
```

`app/chamados/services/materializacao.py:1791,1879,1447-1486` · `app/chamados/signals.py:195-230` · `app/ponto/services/cartorio.py:2212,2482-2485` · `app/ponto/portas/celula.py:1837,1573-1577` · `app/ponto/services/fechamento.py:2284-2285`

O fechamento dos chamados ocorre depois da chamada à porta da batida. A proteção local da batida já saiu de escopo quando esse julgamento acontece. Portanto, existe uma cadeia concreta capaz de produzir o callback extra. A atribuição dessa cadeia aos três pares medidos permanece [nao verificado], conforme a limitação da própria sonda do `laudo_e2.md`.

| Par medido no anexo | Main | Fatia 1/2 | Esperado na 2/2, com insumos iguais |
|---|---:|---:|---:|
| col224 08/2026 | 3 | 2 | 1 |
| col831 08/2026 | 4 | 3 | 1 |
| col865 08/2026 | 4 | 2 | 1 |

Contagens fornecidas no `laudo_e2.md`. Reprodução independente [nao verificado]. O sítio capaz de explicar as sobras é `app/ponto/portas/celula.py:1577`.

### 3.2. Validação de resposta que planta batida

A validação agenda seu próprio mensal antes da materialização. A materialização de hora chama `registrar_batida`, que agenda outro. Com duas marcas novas na mesma competência, podem existir três despachos, além dos relacionados à célula. `app/chamados/services/validacao.py:801-831` · `app/chamados/services/materializacao.py:1702-1704,1989` · `app/ponto/registro_batida.py:276-277`

**Esperado:** uma lavra completa para a competência após todos os fatos do ato. Ocorrência em produção [nao verificado].

### 3.3. Outros atos com multiplicidade possível, demonstrável pelo código

| Ato | Cadeia |
|---|---|
| Passivo aberto | N batidas → N callbacks, pois o mapa nasce somente no ramo exportado. `app/chamados/services/passivo_validado.py:534-540` · `app/ponto/services/fechamento.py:2261-2287` |
| Autorização de HE por período | N decisões → N despachos mensais no ato confirmado. `app/ponto/services/autorizacao_he_periodo.py:277,343` · `app/ponto/portas/he.py:621-649,250` |
| Recusa de HE em lote | N decisões individuais, cada uma com sua transação e despacho. `app/ponto/portas/he.py:177-178,250,283-285` |
| Correção de vigência/âncora | Regeneração do passado e das futuras, inclusive dentro do mesmo save. `app/escala/signals.py:73-83,125-135` |
| Gerador diário | Regeneração de hoje + criação/enriquecimento de células. `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/ponto/portas/celula.py:1493,612-615` |
| Restauração de batida | `anotar` dispara signals da célula e `recalcular_na_revisao` lavra dentro do ato. `app/ponto/registro_batida.py:377-380,417-420` · `app/ponto/signals.py:167-171` |
| Correção de folgas | Edições/regenerações → conclusão financeira síncrona → possíveis julgamentos posteriores. `app/escala/folgas.py:387-418,839-843` · `app/ponto/portas/celula.py:612-627` |
| E4B | N efeitos mensais → N chamadas diretas de `lavrar_efeito_mensal_no_ato`. `app/chamados/services/foto_e4b.py:70-81` |
| Pedidos duráveis | Dois pedidos pendentes para a mesma competência → duas chamadas, uma por evento. `app/chamados/reconciliador.py:1590-1592,1644-1656` |
| Rejulgar frota e recalcular | Cartório de células → escritor de frota → callbacks das células. `app/ponto/management/commands/celula_veredito_velho.py:172-177` |

As contagens efetivas desses cenários em produção estão [nao verificado].

## 4. Ponto único de consulta e publicação

**O dono deve ser `recalcular_fechamento_mes`, na unidade pessoa/competência.** Concentrar a decisão apenas em `recalcular_por_evento` deixaria de fora a REGEN, a revisão, o E4B, o consumidor durável e os chamadores síncronos. `app/ponto/services/fechamento.py:648,2231,2266,2307,2360` · `app/ponto/portas/regen_exportada.py:286` · `app/chamados/reconciliador.py:1651`

### Desenho proposto para a 2/2

1. Reutilizar o mapa do ato, sua chave `(empresa_id, colaborador_id, mes, ano)` e a restauração de contexto existente. Os produtores devem receber a mesma referência, inclusive quando recebem apenas o ID da pessoa. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/portas/celula.py:1577`

2. Reunir a decisão de reaproveitamento em `fechamento.py`, sob as travas pertinentes e após reler a pessoa, antes da apuração e escrita. O mecanismo existente é `_insumos_da_lavra_conferem`, atualmente usado no callback. `app/ponto/services/fechamento.py:636-645,2253-2267,2314-2333`

3. Reutilizar `lavras_completas` como saída da lavra efetiva. A publicação deve exigir sucesso mensal, diário motor, oráculo e grade completa. A REGEN entrega sua confirmação depois do retrato, usando a mesma decisão central de publicação. `app/ponto/services/fechamento.py:1490-1494,1545-1568` · `app/ponto/portas/regen_exportada.py:286-305`

4. Agrupar as mutações financeiras de um ato antes da lavra definitiva, quando o contrato daquele ato permite. Isso importa nos lotes de HE e no E4B, em que hoje há uma execução por unidade. `app/ponto/portas/he.py:283-285,621-649` · `app/chamados/services/foto_e4b.py:70-81`

### Quando a chave envelhece

A prova atual contém somente janela e feriados. Ela precisa representar os insumos efetivamente lidos pelo escritor. `app/ponto/services/fechamento.py:636-645,1563-1568`

| Mudança posterior à lavra | Consequência |
|---|---|
| Empresa ou janela | Reavaliar a chave e a competência. `app/ponto/services/fechamento.py:2254-2262,2314-2333` |
| Feriados | Invalidar a cobertura existente. `app/ponto/services/fechamento.py:627-645` |
| Batidas, ausência, justificativa, vínculo, ata, DNA ou HE | Invalidar se mudou a entrada financeira consumida. `

[truncado em 20000 de 28210 caracteres]

## 18/12 11:08 · sessao 4cbdd65e86ea · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**c65 construída na cópia autorizada.**

O [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-105123/app/r.md:1) contém os testes separados da cura, os gabaritos D2/D4 e 21 mutantes, incluindo perda do dia julgado, herança indevida, duplicação da pendência, piso, pausa e autorização. [nao verificado]

Todos os mutantes passaram em `git apply --check`. A análise sintática dos 12 arquivos Python passou. [r.md:39](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-105123/app/r.md:39) [nao verificado]

Django não foi executado. RED efetivo, morte dos mutantes, suíte e impacto na frota permanecem [nao verificado]. [nao verificado]

Próximo passo da sessão: RED-CERTO, conferência dos mutantes e opus final.

## 18/12 10:51 · sessao ecf8cbe41a0c · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: corrigir os contraexemplos, rodar RED na base e inteira na candidata | onde: app/ponto/motor_calculo_v2.py:1947

**VERMELHO para o pouso da t11.** A cópia contém as alterações do x_1 nos sítios examinados. O SHA e a identidade integral do diff estão [nao verificado], pois a cópia não contém `.git`. [nao verificado]

O portão exige regressão curada, suíte verde e impacto conferido. CLAUDE.md:162-174. [nao verificado]

Para as referências abaixo:

- **M** = `app/ponto/motor_calculo_v2.py`
- **J** = `app/ponto/janela_he.py`
- **T** = `app/ponto/tests/test_he_jornada_longa_pendente.py`

## 1. Escopo dos dois avais

Os dois sítios de agregação do Comercial foram alcançados pelo ! complementar. A publicação do saldo é consequência direta da obrigação de torná-lo pendente. M:3644-3652, M:3728-3763, J:382-410.

A extrapolação funcional do aval original está nestas linhas:

| Linha | Extrapolação |
|---|---|
| M:1719-1724 | Troca de vigência também para pares de duração ordinária. |
| M:1840 | Troca da autorização consumida igualmente pelo clipador de entrada. |
| M:1944-1947 | Deslocamento do marco de qualquer par L-084, independentemente da duração da jornada. |
| M:1963-1966 | Preservação e publicação pelo simples fato de ser L-084, mesmo sem jornada longa. |
| M:3072 | Propagação do dia pago para Plantão e Intermitente por herança ou reutilização do método. M:3893-3896, M:3930-3939. |

**Partido e PartidoNoturno:** equivalência aritmética com a base no caminho examinado. Continuam pedindo quatro valores. `com_cauda` fica falso, e L-084 devolve as pontas reais. O acumulador novo pertence ao Comercial. A classe PartidoNoturno herda o Partido diretamente. M:1937-1941, M:1986-1987, M:3216-3217, M:3644-3763, M:3921-3928.

Há mudança interna de consultas em dias L-084 que anteriormente retornavam antes de carregar decisões e extra declarada. M:1764-1765, M:1821-1841.

Equivalência monetária integral dessas classes [nao verificado].

## 2. Saldo do Comercial

### O que fecha na leitura estática

| Figura | Resultado esperado | Referência |
|---|---|---|
| Dois turnos de 480 min | Base 480, paga 0, pendência 480 | T:210-220 |
| Segundo turno usa saldo | Base 480, paga 0, pendência 300 | T:222-230 |
| Suprimido de 60 min | Base 540, paga 0, pendência 330 | T:232-240 |
| Autorização do dia pago | Base ordinária 480, paga 480 | T:242-248 |
| Vários períodos do primeiro turno conhecido | Preserva HE diária de 30 min | T:250-258 |
| Saída desligada | Preserva pagamento da base | T:138-148 |

A ordem de produção é cronológica, pois os períodos são ordenados pela entrada antes do laço mensal. M:770, M:2678, M:2796.

Com três ou mais turnos conhecidos, os posteriores consomem sucessivamente o saldo. O recorte percorre as pausas carimbadas que o motor descontou e grava conjuntamente minutos e instante. M:3740-3762.

A recusa segue o mesmo cálculo da ausência de autorização. A vigência controla a entrada no ramo. A dobra de feriado sai antes do recorte agregado. O banco lê a soma admitida e o DSR lê as rubricas recalculadas. M:1544-1566, M:3672-3694, M:3731-3735, M:3796-3811, M:3843-3856.

### Bloqueio 1 — Entrada sem turno identificado permite HE crua

O `None` serve simultaneamente como ausência de identidade e como primeiro turno ainda indefinido. M:3736-3745.

Contraexemplo aritmético com limite de 480 minutos:

| Período | Identidade no mapa | Base admitida |
|---|---|---:|
| Primeiro | `None` | 480 |
| Segundo | T2 | 480 |
| **Total** | | **960** |

T2 passa a ser considerado primeiro turno. O resultado paga 480 minutos que deveriam consumir saldo zero. M:3740-3763, M:3770-3779.

**Porta de produção alcançável.** O mapa usa o tipo gravado das batidas, enquanto a autoridade da ata pode fornecer uma entrada cujo tipo gravado era `S`. A substituição dos períodos pela ata ocorre depois da construção do mapa. M:987-997, M:650-668, M:730-735, M:2617-2625.

Reprodução executada [nao verificado].

### Bloqueio 2 — HE remanescente atribuída a período com base zero

O saldo pode zerar integralmente a base do último período, mas a HE legítima remanescente do primeiro continua sendo atribuída a `ultimo`. M:3671, M:3756-3779.

Contraexemplo calculado pelas regras do código:

- Comercial 14h–23h, pausa 18h–19h, extra declarada de 30 min.
- Primeiro turno 14h–23h30, base 510 min.
- Segundo turno 04h–05h30 do dia seguinte, herdado pelo intervalo de 4h30.
- A base do segundo fica zero. Os 30 minutos pagos pertencem ao primeiro, mas são atribuídos ao segundo.

J:85-104, M:2685-2707, M:3744-3779.

O split noturno recebe o instante da base vazia do segundo período e perde os 30 minutos de HE noturna do primeiro. O oráculo também recebe a ponta com HE positiva e base vazia. M:399-429, M:1127-1147, `app/ponto/calculador/alimentacao.py:121-124`.

**Porta de produção**, pelo Comercial mensal. Reprodução executada [nao verificado].

## 3. L-084 com saída ativa

### Bloqueio 3 — Marco deslocado inventa pendência em jornada ordinária

A preservação das pontas reais continua funcionando. A dispensa de pontualidade também conserva seu juiz anterior. M:1880-1881, M:1967-1968, M:2262-2275.

Entretanto, o deslocamento do marco ocorre antes de qualquer exigência de jornada longa. M:1944-1947, M:1956-1964.

Contraexemplo sintético:

| Dado | Valor |
|---|---:|
| Cadastro | 07h–19h |
| Jornada líquida prevista | 660 min |
| Entrada real | 02h |
| Saída real | 15h |
| Pausa batida | 12h30–14h30 |
| Trabalhado líquido | 660 min |
| Marco deslocado pela t11 | 14h |
| Base líquida da HE na t11 | 630 min |
| Minutos publicados pelo relato | 60 min | [nao verificado]

As duas pontas distam mais de três horas dos marcos. O par dura 13 horas, abaixo do teto de 16 horas. Na base, a L-084 deixa os 660 minutos trabalhados integralmente admitidos, sem HE. Na t11, 30 minutos líquidos são excluídos da base e o relato acusa 60 minutos brutos. M:2204-2220, M:1944-1966, M:3074-3109, `app/ponto/turnos.py:73-90`, x_1_delta_t11.patch.

**Porta de produção**, pelo cálculo do período com pausa reconhecida pela autoridade. A reprodução integral com o pareador [nao verificado].

A pausa pré-assinalada contratual também fica sem resposta adequada. O marco deslocado usa a duração bruta das bordas, e a base somente desconta as janelas de intervalo recebidas. O juiz fornece minutos cadastrados mesmo sem batidas completas, mas o adaptador exige os instantes reais para alimentar as pausas. M:1947, M:737-769, M:3087-3100, `app/ponto/juiz_batida.py:397-440`.

**Fila 1:** INTERVALO-PRE-ASSINALADO-CONTRATO, conforme x_3 item 2. A regressão do marco deslocado pertence à t11 e continua bloqueando esta obra.

## 4. Dia pago e leitores

### Bloqueio 4 — Duas datas continuam decidindo e publicando pendências

A autorização principal e a vigência passaram a usar `dia_pago`, assim como o relato de saída. A acusação de entrada ainda usa o dia geométrico. M:1719-1724, M:1840, M:1900-1902, M:1965-1966.

Além disso, `Motor12x36ComEscala` consulta novamente `_entrada_efetiva` sem transmitir `dia_jornada`. Uma entrada pode ser autorizada pelo dia pago na primeira consulta e recusada pelo dia geométrico na segunda. M:3908-3918.

O espelho calcula a pendência geométrica usando a grade e a extra declarada da data exibida. A publicação pelo relato utiliza o dia pago. Isso permite que a mesma cauda apareça em datas diferentes ou que o dia pago perca a parcela geométrica. J:298-318, `app/ponto/services/espelho.py:740-762`.

**Porta de produção.** A fábrica instancia `Motor12x36ComEscala` para a escala 12x36 com início declarado. M:4012-4013. Reprodução executada [nao verificado].

| Leitor | Veredicto |
|---|---|
| Espelho | Pode divergir da data e da quantidade julgadas pelo motor. `espelho.py:740-762` |
| Cadastro x Realidade | Lê a data publicada e deduplica o item integral. Pode atribuir ao vínculo do dia pago um marco originário de outro dia. `cxr_na_lista.py:79-108` | [nao verificado]
| Retrato lavrado | Soma todas as pontas recebidas do espelho. `he_pendente_lavrado.py:71,99-115` |
| Gestão de HE | Lê o retrato e a decisão pela data da linha. `gestao_he.py:299-314,426` |
| Export | Recebe a quantidade do espelho. Deduplica a retenção por colaborador e dia, mas herda eventual duplicação ou omissão dos minutos. `app/folha/porta_export.py:190-243,556` |

Os caminhos do retrato e da gestão estão em `app/ponto/services/`.

## 5. C2 e publicação das parcelas

### Bloqueio 5 — A base é recortada mesmo quando a pendência não chega ao leitor

Para o C2, a conta do motor fecha em 580 trabalhados, 480 de base, zero pagos e 100 de cauda. O relato é emitido mesmo abaixo do teto de 180 minutos. T:168-175, M:1963-1968.

| Estado da grade | Publicação |
|---|---:|
| Célula `missing`, marco 23h50 | 100 uma vez |
| Célula atribuída com `delta=100` | 100 pela grade |
| Ponta correspondente já marcada | Zero adicional pelo relato |
| Nenhuma célula (`[]`) | **Zero** |
| Outra ponta `depois` já marcada | Pode suprimir a parcela de 100 |

J:298-318, J:355-410.

A célula atribuída é uma figura efetivamente produzível. O alinhamento por papel pode atribuir a saída ao último marco mesmo fora do raio de 90 minutos. `app/escala/utils.py:581-582,643-659`.

A grade vazia também tem produtor na porta do espelho. `app/ponto/services/espelho.py:695-712`.

Existe ainda perda potencial em três turnos com duas caudas geométricas distintas no mesmo dia pago. O saldo agregado tem identidade por período, enquanto a publicação geométrica mantém apenas uma ponta por sentido. J:382-409.

**Porta de produção.** Reprodução executada e incidência em colaboradores reais [nao verificado].

É uma regressão relevante na conservação dos minutos. A identidade de base admitida + HE paga + pendência deve fechar com o trabalhado líquido preservado. O teste verifica essa propriedade nas fixtures, mas o leitor pode devolver uma quantidade diferente. T:199-208. [nao verificado]

## 6. RED, mutantes e PRONTO

### Bloqueio 6 — O portão de prova permanece aberto

O x_9 informa candidata `rc=1`, 1.009 testes, erros de compatibilidade das simulações antigas e um módulo ausente. A ausência de `l084` nesses dicionários está confirmada na cópia. M:1880, `app/ponto/tests/test_ramo2b_c2h_saida.py:83-88,240-245`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:446-456`.

**Reprodução somente em memória** para os `KeyError` apresentados. O produtor normal da janela fornece a chave. M:1835-1841.

A correção anunciada para a t12 e o RED efetivamente executado sem a cura estão [nao verificado].

Os casos novos têm asserções numéricas capazes de distinguir vários erros da regra, mas usam respostas do pareador, pausas e células fabricadas. T:45-71, T:84-100. O x_9 não demonstra a morte na base.

### Ramos sem mutante específico entre os 23 apresentados

| Lacuna | Onde |
|---|---|
| Primeiro período sem identidade e período posterior sem identidade | M:3740-3743 |
| Ordem dos turnos e terceiro turno | M:3738-3761 |
| Vários períodos do segundo turno | M:3743-3761 |
| HE remanescente atribuída ao último período de base zero | M:3756, M:3770 |
| L-084 sem jornada longa com pausa atravessando o marco deslocado | M:1944-1947 |
| Relato bruto discrepante da cauda líquida | M:1965-1966, M:3087-3109 |
| Recusa explícita e vigência do saldo mensal | M:3731-3735 |
| Segunda leitura da autorização no 12x36ComEscala | M:3913-3914 |
| C2 com grade vazia ou outra ponta do mesmo sentido | J:384-392 |
| Propagação de data a Plantão e Intermitente | M:3072, M:3895-3896, M:3930-3939 |
| Feriado mensal Comercial e reflexo no DSR | M:3672-3694, M:3843-3856 |

Os 23 mutantes antigos da t9 e a execução efetiva dos 46 mutantes estão [nao verificado].

O impacto fornecido é de quatro colaboradores no x_4 item 3 e um colaborador no x_3 item 1. Impacto consolidado da t11, sobreposição entre esses universos, competências exportadas e publicação efetiva das pendências [nao verificado].

## 7. Rótulos, comentários e docstrings

- M:1850-1858 — afirma que `cadastrado` é o marco cru. O saldo publica `fim_base`, um instante calculado. M:3757-3759.
- M:2211-2215 — ainda afirma que a L-084 retira o dia da janela. A t11 mantém o julgamento da HE com saída ativa. M:1764-1765.
- M:2574 — descreve o contador como dias retirados da janela. Agora também contém dias sujeitos à classificação de saída. M:1755-1765.
- J:151, J:168-178 — a assinatura admite quatro valores, mas a descrição principal continua apresentando o retorno de três como contrato geral.
- J:321 — o texto sobre célula inexistente induz erro. A ausência completa de célula impede a tradução geométrica. J:387-389.
- `app/ponto/services/cxr_na_lista.py:134` — o rótulo de real distante do cadastrado também passou a abranger o saldo contra uma base calculada.

Esses textos devem acompanhar a correção dos bloqueios correspondentes. CLAUDE.md:29-30, CLAUDE.md:169.

**Parecer final:** manter a t11 fora do pouso. Há contraexemplos envolvendo dinheiro, conservação dos minutos e publicação na data remunerada, além do PRONTO pendente. CLAUDE.md:162-174. [nao verificado]

## 18/12 10:49 · sessao b895780e39be · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: medir a frota e fechar os REDs da c65 sobre a t11 | onde: app/ponto/motor_calculo_v2.py:745

## 1. D9 — produtores nas portas de produção

### Bloqueio 1 — a herança desfaz o dia publicado pela ata [nao verificado]

**Fato lido**

O caminho de produção existe.

- Entrada pelo cartório unitário, pelo processamento em lote e pelos sinais de ponto. `app/ponto/services/cartorio.py:2397,2477-2484`, `app/ponto/management/commands/processar_cartorio.py:61-69`, `app/ponto/signals.py:98-114`.
- O cartório monta a grade, produz a ata e a entrega ao escritor existente. `app/ponto/services/cartorio.py:1352-1370,1606-1610,2183,2212`.
- A grade padrão processa os dias em ordem cronológica reversa. O envelope de 90 minutos pertence ao turno inteiro. `app/escala/utils.py:1534-1540,666-705`.
- A c64 publica o dia da entrada reconhecida pela ata e depois permite que a herança altere esse dia. `app/ponto/motor_calculo_v2.py:745-755,2816-2847`.

**Dedução pela porta real**

Uma variante do contraexemplo de x_1 evita o empate entre marcos das 01h00. Use intervalo por duração, deixando somente as duas bordas na grade.

| Dia | Cadastro | Registro |
|---|---|---|
| D−1 | 19h–07h | 19h E, 01h10 S |
| D | 03h–08h | 02h S, 07h S |

A grade de D consome as últimas duas batidas. A batida de 01h10 fica fora do envelope de D, que começa às 01h30, e pode ocupar a saída de D−1. As duas atas passam a guarda L-084. O vão posterior de 50 minutos permite a herança que desfaz D. `app/escala/utils.py:617-705,1788-1851`, `app/ponto/turnos.py:1710-1715`, `app/ponto/motor_calculo_v2.py:2816-2847`.

**Veredito: bloqueia.** Há caminho estático pela grade de produção. Execução do contraexemplo e incidência na frota [nao verificado]. `CLAUDE.md:163-170`.

### Bloqueio 2 — a segunda ata toma a entrada aceita

**Fato lido**

- A grade padrão compartilha `consumed` dentro da montagem. `app/escala/utils.py:1534-1540`.
- A grade legacy continua acessível por configuração e monta segmentos de vínculo com envelopes sobrepostos e consumo independente. `app/config/settings/base.py:166`, `app/escala/utils.py:1096-1119,2245-2252`.
- A guarda L-084 pode impedir a emissão dos papéis antes da recusa por reivindicação duplicada. `app/ponto/turnos.py:1710-1715,1813-1820`.
- O leitor direto da ata pode aceitar esse período e alterar a chave já publicada. `app/ponto/juiz_batida.py:398-400`, `app/ponto/motor_calculo_v2.py:693-755`.

**Dedução pela porta configurável**

Considere dois vínculos contíguos, ambas as batidas gravadas S e somente duas bordas cadastradas por turno.

| Ata | Cadastro | Batidas reivindicadas | Distâncias |
|---|---|---|---|
| D−1 | 23h–10h | 04h, 08h de D | 300, 120 min |
| D | 00h–12h | 04h, 08h de D | 240, 240 min |

Os segmentos independentes podem produzir as duas atas. A reconstrução das luzes identifica os mesmos instantes reais. A primeira emite papéis. A segunda cai na L-084 antes da guarda de colisão, mas pode passar pelas guardas do período direto. `app/escala/utils.py:1096-1119`, `app/ponto/juiz_batida.py:89-105`, `app/ponto/turnos.py:1710-1715`, `app/ponto/motor_calculo_v2.py:730-755`.

**Veredito: bloqueia.** Existe produtor configurável. A configuração efetiva em produção e a execução da figura estão [nao verificado]. Tampouco está demonstrada a exclusão de colisões entre atas lavradas em rodadas distintas pela porta unitária. `CLAUDE.md:163-170`.

## 2. Cura mínima do D9

| Figura | Cura na origem |
|---|---|
| Herança desfaz a ata | Transportar o dia do par integralmente aceito pelo mapa existente. A herança só decide o pertencimento quando a ata não resolveu aquele par. `app/ponto/motor_calculo_v2.py:745-755,2804-2847`. |
| Segunda ata toma a primeira | Fazer a exclusividade da reivindicação incidir no aceite integral da ata, antes da decisão de emitir papéis pela L-084. Reutilizar `atas_recusadas` e as guardas de aceite existentes. `app/ponto/turnos.py:1710-1715,1813-1820`, `app/ponto/juiz_batida.py:398-400`, `app/ponto/motor_calculo_v2.py:693-737`. |

**DECIDIDO PELA LEI L-002, L-007, L-020, L-085 e L-087:** a ata integralmente aceita responde pelo par reconhecido, com os instantes reais da batida. A precedência da primeira reivindicação já existe no juiz. O mesmo aceite precisa alcançar os consumidores. `app/docs/LEIS.md:60,65,71,119,121`, `app/ponto/turnos.py:1813-1820`.

A cura tem duas guardas importantes.

- Uma ata que passa pelo aceite integral pode continuar válida quando a emissão dos papéis se cala. Vincular o aceite à existência do papel quebraria novamente o mapa vazio. `app/ponto/motor_calculo_v2.py:693-755`, `app/ponto/tests/test_intervalo_pre_assinalado.py:982-1005`.
- A herança legítima da t11 continua valendo para os pares sem atribuição definitiva pela ata. Usar `origem_julgada` indistintamente bloquearia também a herança geométrica autorizada. `app/ponto/motor_calculo_v2.py:2816-2847`, `x_3_delta_t11.patch`, teste `test_D_comercial_mensal_linha_herdada_sem_he`.

### Retirar D9 cumpre o PRONTO?

**Não.** Deixa pelo menos estes casos abertos, ambos com preparação pela grade e pelo cartório reais.

| Caso | Resposta exigida |
|---|---|
| Entrada S reconhecida em D, geometria na véspera | Um período, 360 brutos, 300 trabalhados, 60 descontados, I=0, HE=0, lavra em D com 5 horas. `app/ponto/tests/test_intervalo_pre_assinalado.py:938-980`. |
| Entrada S reconhecida com mapa vazio | Um período, 480 trabalhados, 60 descontados, I=0, mapa e jornada em D. `app/ponto/tests/test_intervalo_pre_assinalado.py:982-1005`. |

Esses casos pertencem à INTERVALO porque o cadastro da pausa depende do dia julgado. Retirar a publicação pode deixar a pausa sem origem, contrariando o aval COMBOIO-PELA-REGRA e a bateria obrigatória. `app/ponto/motor_calculo_v2.py:2804-2809`, `app/docs/PROMPTS.md:3700`, `app/docs/LEIS.md:159`.

## 3. Col1023 — composição com a t11

**Fato fornecido:** x_2 registra 39,8769 e 39,9003 minutos de HE50 na c64. Na main, HE50 zero nas duas datas. Configuração efetiva da janela, decisões administrativas e gravado de produção [nao verificado]. `x_2_pendencia_c64.md`, itens 1 e 4.

### A t11 ainda deixa o caso aberto

A t11 mantém a janela ativa no dia L-084, preserva as pontas reais, desloca o marco pela duração bruta cadastrada e publica a sobra antes de conhecer o desconto da pausa. `x_3_delta_t11.patch`, hunk `@@ -1932,37 +1934,53`.

Para col1023, o marco deslocado por 500 minutos alcança praticamente toda a presença. A pausa parcial descontada pela c64 deixa aproximadamente 479,9 minutos líquidos dentro dessa base. A HE reaparece na soma diária do Comercial. `app/ponto/motor_calculo_v2.py:2167-2181,3618-3623,3747-3786`.

### Cura e endereços na t11

Os endereços da t11 abaixo foram reconstruídos pelos hunks fornecidos. A árvore t11 independente está [nao verificado].

| Sítio | Intervenção |
|---|---|
| `motor_calculo_v2.py:1935-1941` | Preservar as guardas de autorização, saída ativa, L-084 e feriado. |
| `motor_calculo_v2.py:1943-1955` | Concluir o marco da L-084 depois de adquirir a medida da pausa parcial. |
| `motor_calculo_v2.py:1963-1969` | Publicar o excedente líquido no relato existente. |
| `motor_calculo_v2.py:1971-1987` | Transportar o julgamento já realizado e o dia pago pela preparação do par. |
| `motor_calculo_v2.py:1994-2011` | Gravar base e instante pela porta existente. |
| `motor_calculo_v2.py:3747-3755` | Reaproveitar a caminhada pelos intervalos já apurados. |
| `janela_he.py:379-411` | Traduzir o excedente já julgado para pendência, inclusive quando há ponta geométrica correspondente. |

Referência dos sítios t11: `x_3_delta_t11.patch`, hunks `+1934,53`, `+3725,42` e `+379,33`. A preparação da pausa que entra da c64 está em `app/ponto/motor_calculo_v2.py:2122,2138-2223`.

**Dedução:** no ramo L-084 com pausa fixa pré-assinalada parcialmente alcançada, usar:

```text
W = presença efetiva − desconto da pausa alcançada
N = jornada líquida cadastrada
F = minutos_fora_da_extra(W − N, extra_depois)
```

Aplicar o piso existente a F. Quando houver excedente pendente, a base fica `W − F`, e seu instante é obtido percorrendo os intervalos já apurados. Entregar essa mesma medida ao escritor da base e ao relato. `app/ponto/janela_he.py:70-105`, `app/ponto/motor_calculo_v2.py:1965-1983,2167-2181`, `x_3_delta_t11.patch`, hunk `+3725,42`.

| Data | Trabalhado | Base HE | HE50 paga | Pendente publicado | [nao verificado]
|---|---:|---:|---:|---:|
| 06/11 | 479,8769 | 440 | 0 | 40 |
| 12/11 | 479,9003 | 440 | 0 | 40 |

Gabarito deduzido do `x_2_pendencia_c64.md`, item 2, e do aval `x_4_aval_0900.txt:3`, com saída ativa, sem autorização, sem extra declarada e excedente acima do piso.

A testemunha deve usar a medida líquida da ponta correspondente. A parcela do segundo turno introduzida pela t11 é aditiva. A correção de uma mesma ponta substitui a medida geométrica correspondente, inclusive quando o resultado líquido for zero. `app/ponto/janela_he.py:286-310`, `app/ponto/services/espelho.py:746-762`, `x_3_delta_t11.patch`, hunk `+379,33`.

### Cabe no aval sem novo `!`?

**Sim, para a consequência estrita da pausa parcial.** O item 2 manda descontar somente o pedaço alcançado e submeter o excedente à L-097. A reforma geral do classificador L-084 continuaria exigindo ampliação do aval. `x_4_aval_0900.txt:3`, `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:689`, `CLAUDE.md:189-192`.

Há uma divergência no próprio dado fornecido. X_2 descreve marcos cadastrados 14h40–23h00. X_4 menciona escala até 18h20. Qual desses horários é o `hf` efetivo do DNA de col1023 está [nao verificado]. A sonda precisa distinguir pausa parcialmente alcançada pela presença de pausa cadastrada que ultrapassa o fim da escala.

### Outro caso que muda por tabela

O caso t11 `test_D2_saldo_inclui_suprimido_do_limite_unico` muda pela apuração diária da pausa da INTERVALO.

| Medida | t11 | Gabarito deduzido c65 |
|---|---:|---:|
| Trabalhado | 870 | 870 |
| Intra indenizada | 60 | 0 |
| Base do segundo turno | 150 | 90 |
| Base diária | 540 | 480 |
| HE paga | 0 | 0 |
| Pendente | 330 | 390 |

A pausa batida de 60 do segundo par satisfaz o devido diário único. Dedução pela L-031 e pela apuração agrupada da c64. `app/docs/LEIS.md:79-82`, `app/ponto/motor_calculo_v2.py:2149-2197`, `x_3_delta_t11.patch`, teste D2.

Há também um controle a revisar na fixture t11 D4. O vão de 30 minutos foi montado sem carimbo de pausa reconhecida. Com esse insumo, a c64 pode descontar 30 minutos alcançados da janela cadastrada, chegando a 480 trabalhados e HE zero. Se o vão for reconhecido como pausa batida, o gabarito passa a 510 trabalhados, I=30 e HE=0. Dedução estática. `app/ponto/turnos.py:485-530,781-825`, `app/ponto/motor_calculo_v2.py:2149-2186`, `app/docs/LEIS.md:80`.

## 4. Conflitos x_5 × x_3

### Sobreposição textual

| Base comum | x_3, t11 | x_5, c64 | Precedência |
|---|---|---|---|
| Motor12x36, linhas 3050–3057 | Hunk `-3051,+3069`, passa `dia_jornada` | Hunk `-3050,+3249`, substitui a leitura e o cálculo da pausa | Apuração diária da c64, transportando `dia_jornada` da t11. L-031, L-032 e L-097. `app/docs/LEIS.md:79-82,117`. |
| MotorComercial, linhas 3506–3513 | Hunk `-3507,+3525`, mesma passagem | Hunk `-3506,+3615`, mesma substituição | Idem, incluindo a preparação da janela antes do cálculo. `app/ponto/motor_calculo_v2.py:2122,2904,3618-3623`. |

### Conflitos semânticos da composição

- A passagem de `dia_jornada` deve alcançar `_janela_para_intervalo`, inclusive cálculo avulso, laço mensal e crédito R3. `app/ponto/motor_calculo_v2.py:2122,2203,2904,2959`, `x_3_delta_t11.patch`, hunk `+1971`.
- Prevalece o saldo único do Comercial da t11, alimentado pela base líquida da c64. A caminhada do marco precisa considerar também a duração sem posição já apurada. `x_4_aval_0900.txt:2`, `x_3_delta_t11.patch`, hunk `+3725,42`, `app/ponto/motor_calculo_v2.py:2174-2180,2211-2213`.
- A identidade de turno no hunk `+3639,15` da t11 precisa acolher entradas S reconhecidas pela ata. A L-087 dá precedência ao papel reconhecido. `app/docs/LEIS.md:121`, `app/ponto/motor_calculo_v2.py:583-590,748-755`.

## 5. Sonda de leitura

Proposta para `bin/sombra.sh --rodar sonda_d9.py`, apontando `SOMBRA_ARVORE` para o `app` da c64. O wrapper executa scripts de `logs/sombra` no schema indicado pelo próprio instrumento. `bin/sombra.sh:613-628`.

A sonda usa a porta real de fechamento em memória, inclusive para competências guardadas, observando as linhas de aceite, herança e apuração por rastreamento Python. Cada figura conta pessoas distintas e pares pessoa-dia distintos. O dia de D9 é o da ata afetada. `app/ponto/services/fechamento.py:627-655,505-566`, `app/ponto/motor_calculo_v2.py:737,1743,2192,2848,3780`.

Inclui ainda o censo cadastral independente solicitado no aval. A relação nominal dos 45 colaboradores não consta do dado fornecido [nao verificado].

```python sonda_d9.py
import json
import sys
import logging
import io

from pathlib import Path
from datetime import timedelta
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from ponto import motor_calculo_v2 as mc
from ponto.models import DecisaoHE
from ponto.janelas import janela_fechamento
from ponto.janela_he import dentro_da_janela, marco_de_saida
from ponto.juiz_batida import cadastro_intervalo_do_dia, _time
from ponto.services.fechamento import (
    universo_da_competencia, recalcular_fechamento_mes,
)

FIGURAS = (
    "d9_1", "d9_1_amplo", "d9_2",
    "col1023", "col1023_familia",
    "cadastro_pausa_alem_escala", "cadastro_indisponivel",
)


def emit(**obj):
    print("JSONDUMP " + json.dumps(
        obj, default=str, ensure_ascii=False
    ), flush=True)


def contagens(hits):
    return {
        k: {
            "pessoas": len({cid for cid, d in hits[k]}),
            "dias": len(hits[k]),
        }
        for k in FIGURAS
    }


def erro_seguro(exc):
    causas = []
    while exc is not None:
        locais = []
        tb = exc.__traceback__
        while tb is not None:
            locais.append((
                Path(tb.tb_frame.f_code.co_filename).name,
                tb.tb_lineno,
            ))
            tb = tb.tb_next
        causas.append({
            "classe": type(exc).__name__,
            "locais": locais,
        })
        exc = exc.__cause__
    return causas


def censo_cadastro(cid, ini, fim, hit):
    # escala/alimentacao.py:54-79,165-182,240-306
    cels = celulas_do_periodo([cid], ini, fim)
    ecs = escalas_do_periodo(
        cid, ini, fim,
        mais={
            c.escala_geradora_id for c in cels.values()
            if c.escala_geradora_id
        },
    )

    d = ini
    while d <= fim:
        cel = cels.get((cid, d))
        ec = vinculo_do_dia(
            cid, d, ecs, celulas=cels,
            para_dna=bool(cel and cel.escala_geradora_id),
        )
        trabalha = (
            cel.trabalha if cel is not None
            else ec is not None
            and ec.eh_dia_trabalho(d, celulas=cels)
        )

        if trabalha:
            te = getattr(ec, "tipo_escala", None)
            _, fonte, pausas, _ = cadastro_intervalo_do_dia(
                te, d, celula=cel, vinculo=ec,
                posicionar=True, exigir_tipo=False,
            )
            if fonte in (
                "sem cadastro", "tipo do DNA indisponivel"
            ):
                hit("cadastro_indisponivel", d)

            if pausas:
                if cel is not None:
                    marcos = (cel.dna or {}).get("marcos") or {}
                    hi = _time(marcos.get("hi"))
                    hf = _time(marcos.get("hf"))
                else:
                    hi, hf, *_ = te.marcos_do_dia(d)

                marco = marco_de_saida(
                    mc.localizar(pausas[-1][1]),
                    hi, hf, mc.localizar(pausas[0][0]), d,
                )
                if marco is None:
                    hit("cadastro_indisponivel", d)
                elif any(
                    mc.localizar(z) > marco for _, z in pausas
                ):
                    hit("cadastro_pausa_alem_escala", d)
        d += timedelta(days=1)


def scan(cid, ini, fim, mes):
    hits = defaultdict(set)
    aceitas = defaultdict(dict)
    deslocadas = {}
    parciais = {}
    candidatas = []
    eventos = set()
    motores = set()

    def hit(k, d):
        if d is not None and ini <= d <= fim:
            hits[k].add((cid, d))

    def trace(f, ev, arg):
        x = f.f_locals
        n = f.f_lineno
        nome = f.f_code.co_name

        if ev == "exception":
            eventos.add((
                Path(f.f_code.co_filename).name,
                n, arg[0].__name__,
            ))

        if ev != "line":
            return trace

        if not f.f_code.co_filename.endswith(
            "/motor_calculo_v2.py"
        ):
            return trace

        # Aceite integral, depois de todas as guardas.
        # motor_calculo_v2.py:693-755
        if n == 737 and nome == "_periodos_pelo_marco":
            m, d, e, s = (
                x["motor"], x["dia"], x["ent"], x["sai"]
            )
            mapa = getattr(m, "_dia_juiz_para_marco", None)
            if mapa is None:
                return trace

            b = x["por_minuto"][
                e.replace(second=0, microsecond=0)
            ]
            nao_e = (
                (getattr(b, "tipo", "") or "").upper()[:1] != "E"
            )
            anteriores = aceitas[m]

            for (a, z), (dia_anterior, _) in anteriores.items():
                if (
                    nao_e and a == e
                    and dia_anterior != d
                    and mapa.get(e) == dia_anterior
                    and (a, z) in x["periodos"]
                ):
                    hit("d9_2", d)

            anteriores[(e, s)] = (d, nao_e)

        # Dia final depois da herança.
        # motor_calculo_v2.py:2804-2855
        elif n == 2848 and nome == "calcular_mes":
            m, par = x["self"], x["_par"]
            atual = aceitas[m].get(par)

            if (
                atual and atual[1]
                and atual[0] != x["data_jornada"]
                and x["_prev_fim"] is not None
            ):
                gap = (
                    par[0] - x["_prev_fim"]
                ).total_seconds() / 3600

                if (
                    0 <= gap <= 6
                    and x["data_jornada"] == x["_prev_dj"]
                ):
                    hit("d9_1_amplo", atual[0])
                    anterior = aceitas[m].get(x["_prev_par"])
                    if anterior and anterior[0] != atual[0]:
                        hit("d9_1", atual[0])

        # L-084 pelas próprias pontas, com saída ativa.
        # motor_calculo_v2.py:1734-1747
        elif n == 1743 and nome == "_janela_do_dia":
            if x["_emp"].janela_he_saida_ativa:
                deslocadas[
                    (x["self"], x["entrada"], x["saida"])
                ] = x["dia"]

        # Medida de pausa efetivamente decidida pela c64.
        # motor_calculo_v2.py:2138-2196
        elif n == 2192 and nome == "_intervalos_da_jornada":
            if (
                x["fonte"] == "janela declarada"
                and not x["tem_batida"]
                and not x["indenizavel"]
            ):
                janelas = [
                    (mc.localizar(a), mc.localizar(z))
                    for a, z in x["janelas"]
                ]

                for (a, z, j, _), med in zip(
                    x["pares"], x["medidas"]
                ):
                    key = (
                        x["self"], mc.localizar(a),
                        mc.localizar(z),
                    )
                    if (
                        key in deslocadas
                    

[truncado em 20000 de 33851 caracteres]

## 18/12 10:48 · sessao 6a479edc503f · MOTOR-LE-O-TURNO · construtor · origem=Code

**t12 entregue.**

- Corrigidas as três simulações para reproduzir as 13 chaves do retorno real, incluindo `l084=False` e `dia_pago` igual ao dia. (`app/ponto/tests/test_ramo2b_c2h_saida.py:83,241`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:448`)
- AST conferida. Todas as asserções, valores esperados e casos foram preservados. (`app/r.md:32-34`)
- Mutantes previstos: retirar `l084` provoca `KeyError` na linha 1880 do motor. Retirar `dia_pago` provoca `KeyError` na linha 1939. Os testes existentes cobrem ambos os caminhos. (`app/r.md:25-28`)

Relato completo em [r.md](/home/ronald/wt-codex-motor-le-o-turno-104529/app/r.md:1).

Suite, RED e morte dos mutantes [nao verificado]. Certificação a cargo do Code e opus. [nao verificado]

_4191 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
