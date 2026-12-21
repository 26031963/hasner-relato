# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 11:35** · publicado em **21/12/2026 11:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 11:35 · sessao d1bae1bd6901 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval com as correcoes de redacao e despachar ga4/gb2 na vez | onde: app/docs/RELATO.md:2

**Aval conferido, sem bloqueio de lei.** A opção (a) responde integralmente ao PAREI das 11:23. A exceção de teto é válida exclusivamente para ga4 e gb2. (`app/docs/RELATO.md:2`, `app/docs/CORTES.md:927-928,931`)

### 1. ga4

Confere. A PK 72 deve aparecer uma única vez em 21/11, conforme o julgamento registrado. Os 88 segundos superam o piso de 60 segundos. Preservam-se os demais selos de C2/C3, conforme L-002, L-085 e L-110. (`app/docs/RELATO.md:1420,1428`, `app/ponto/turnos.py:124-138,3105-3114`, `app/ponto/management/commands/detectar_par_relampago.py:13`, `app/docs/LEIS.md:60,119,138`)

### 2. gb2 — classificação conferida

| Família | Classificação | Evidência |
|---|---|---|
| calculador_regras | FORMA | `app/ponto/tests/test_calculador_regras.py:171,187` |
| o140_furo_lavrado | FORMA | `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` |
| porta_do_export | FORMA | `app/folha/tests/test_porta_do_export.py:502-512` |
| feriado_um_juiz | FORMA | `app/ponto/tests/test_feriado_um_juiz.py:916-934` |
| ramo2b_c2u_export | ASSERÇÃO | `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` |

**4 FORMA + 1 ASSERÇÃO**, conforme x_2 e o registro das 11:23. (`app/docs/RELATO.md:1428`)

### 3. Trava do gb2

Confere. A proibição de dia desconhecido reter TXT ou derrubar mensal está expressa no MOTOR-14-VOLTA, que mantém as demais condições do DIA-POR-CLASSE. O texto integral deste último está [nao verificado]. (`app/docs/CORTES.md:928`)

A necessidade da trava é demonstrável pelo código. A testemunha de HE chama `_dia_de` e sua eventual recusa pode alcançar `medir`. Uma exceção na lavratura motor provoca rollback da transação que inclui o mensal. (`app/folha/porta_export.py:346,586-591`, `app/ponto/services/fechamento.py:1100-1105,1487-1491`)

Para certificar o gb2, medir os três contadores exigidos pelo aval nas competências 11 e 12, empresas 2, 3 e 4. Mensais derrubados e pessoas retiradas do TXT devem ser zero. Resultados da sombra [nao verificado].

### 4. Correções de redacão e contagem

- Especificar **cinco famílias de fixtures**, das quais quatro exigem adequação do insumo e uma exige correção da expectativa. (`app/docs/RELATO.md:1428`)
- Distinguir os cinco arquivos de produção do gb dos três sítios J cuja baixa foi projetada para esse grupo. (`app/docs/RELATO.md:1272,1377`)
- Atualizar as referências do RELATO em x_2: 1180 → 1183, 1285 → 1287, 1334 → 1337, 1365 → 1368 e 1374 → 1377. (`app/docs/RELATO.md:1183,1287,1337,1368,1377`)
- Os cinco chamadores diretos de D2 do gb2 conferem. A sexta referência corresponde à adequação de um mock. (`app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`)

### 5. Destino

Registrar o aval, manter gd e cl1 seguindo e respeitar a vez da NOTURNO e da INTERVALO. Se ga4 ou gb2 esgotarem a última volta, aplicar o item (4) e nomear o saldo J. (`app/docs/RELATO.md:1-2`, `app/docs/CORTES.md:927-928`)

Certificação das cópias, mutantes, DIFF, opus final, pouso e J efetivo permanecem [nao verificado]. [nao verificado]

## 21/12 11:30 · sessao 47fbe38d1972 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: executar DIFF na sombra das comps 11 e 12 e conferir N12 | onde: app/ponto/motor_calculo_v2.py:1338

O blob do motor da cópia é `2c6116374cc5e590b5617481d1837c72bf5a8237`, correspondente à base do delta x_1. A sonda reconstrói o motor e5c integralmente em memória mediante o patch embutido e exige o hash de destino `61ac2eb96`. `x_1_delta_motor_e5.patch:3`

A pontualidade diária é capturada dentro da apuração mensal, inclusive após o crédito de atraso no próprio dia. `app/ponto/services/fechamento.py:1164-1165,1265-1271`

O veredito considera alterações individuais nas duas competências e o bloqueante sintético N12. A contagem `pessoas_outras` considera exclusivamente PKs da sombra, sem duplicar pessoas presentes nas duas competências. A execução e os resultados estão [nao verificado].

```python
import datetime as dt
import hashlib
import inspect
import json
import logging
import re
import sys

from collections import defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from decimal import Decimal
from pathlib import Path
from types import ModuleType

sys.dont_write_bytecode = True

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.models import TipoEscala
from folha.export import (
    _rubricas_map,
    datas_falta,
    eventos_do_fechamento_da_competencia,
)
from ponto import motor_calculo_v2 as motor
from ponto.services import fechamento as servico
from ponto.services.credito_parcial import abater_no_proprio_dia
from ponto.services.dia_pago import _dia_de


ANO = 2026
MESES = (11, 12)
BASE = "2c6116374cc5e590b5617481d1837c72bf5a8237"
ALVO = "61ac2eb96"

# x_1_delta_motor_e5.patch, integral.
DELTA = r"""@@ -236,8 +236,9 @@ class PeriodoCalculo:
     # meia-noite, a cauda DEPOIS do marco de saida CONTA no trabalhado e no noturno -- ela ja esta DENTRO de
     # `minutos_trabalhados` -- e a L-097 so CLASSIFICA a HE dela. A base do excedente e da dobra e o trecho
     # ate o marco, liquido da pausa nesse trecho. Com os dois campos em `None`, a base e `minutos_trabalhados`.
-    # `MotorBase._escrever_base_da_he` grava minutos e instante juntos. O leitor dos minutos e
-    # `_trabalhado_da_base_da_he`. O oraculo recorta os segmentos pelo instante em `segmentos_do_motor`.
+    # V2 (CORTES.md:766): a entrada também pode ser recuperada. `entrada_da_base_da_he` conserva
+    # o marco de entrada nesse caso. `_escrever_base_da_he` grava a medida e as pontas juntas;
+    # `_trabalhado_da_base_da_he` lê a medida e `segmentos_do_motor` lê as pontas.
     # Historia da retirada do ganho noturno: docs/LAPIDES.md#lap-74 (L-111).
     minutos_base_da_he: Optional[float] = None
     saida_da_base_da_he: Optional[datetime.datetime] = None
@@ -260,10 +261,12 @@ class PeriodoCalculo:
     # col81 25/09, 59,8 min numa jornada de 5h20.
     intra_descontada: float = 0.0
     alertas: List[str] = field(default_factory=list)
+    entrada_da_base_da_he: Optional[datetime.datetime] = None

     def __post_init__(self):
-        # L-007: o construtor valida os dois campos pela porta de escrita.
-        MotorBase._escrever_base_da_he(self, self.minutos_base_da_he, self.saida_da_base_da_he)
+        # L-007: o construtor valida a base da HE pela porta de escrita.
+        MotorBase._escrever_base_da_he(self, self.minutos_base_da_he, self.saida_da_base_da_he,
+                                     self.entrada_da_base_da_he)

     @property
     def horas_trabalhadas(self) -> float:
@@ -1137,7 +1140,8 @@ class MotorBase:
         # leitores da base (`_trabalhado_da_base_da_he`, `segmentos_do_motor`): campo ausente = par sem cauda.
         _fim_base = getattr(periodo, 'saida_da_base_da_he', None)
         not_50, not_100 = he_noturna(
-            entrada=periodo.entrada, saida=periodo.saida if _fim_base is None else _fim_base,
+            entrada=getattr(periodo, 'entrada_da_base_da_he', None) or periodo.entrada,
+            saida=periodo.saida if _fim_base is None else _fim_base,
             extra_50_min=periodo.minutos_extra_50, extra_100_min=periodo.minutos_extra_100,
             prorrogacao=self.prorrogacao_noturna_pos5h,
             intervalos=periodo.intervalos_do_motor)
@@ -1656,10 +1660,14 @@ class MotorBase:
         periodo.minutos_fora_janela = float(periodo.minutos_fora_janela or 0) + _m
         # RAMO2-B c2: a base da HE volta a `None` (= le o trabalhado, que agora e zero), nunca fica com o numero velho.
         self._escrever_base_da_he(periodo, None, None)
-        for _f in ('minutos_trabalhados', 'minutos_noturnos_relogio',
-                   'minutos_noturnos_legais', 'minutos_extra',
+        # NOTURNO-FOLGA-E-ENTRADA-1712-1505 (CORTES.md:755): a FT deve o adicional
+        # já medido, seja a HE pendente ou recusada. Feriado isolado conserva o bloqueio.
+        _zerar: tuple[str, ...] = ('minutos_trabalhados', 'minutos_extra',
                    'minutos_extra_50', 'minutos_extra_100', 'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
-                   'minutos_extra_100_noturna', 'minutos_intrajornada_indenizada'):
+                   'minutos_extra_100_noturna', 'minutos_intrajornada_indenizada')
+        if not _por_folga:
+            _zerar += ('minutos_noturnos_relogio', 'minutos_noturnos_legais')
+        for _f in _zerar:
             setattr(periodo, _f, 0.0)
         # A TESTEMUNHA LE O MESMO PAR (L-099, LEI-AKITA 2): o oraculo (`alimentacao.py::segmentos_do_motor`) monta os
         # segmentos de `efetivo_entrada/efetivo_saida`, nao de `minutos_*` -- MEDIDO na sombra: ele pagava o dia que
@@ -1941,16 +1949,20 @@ class MotorBase:
         if _passou_teto:
             self._acusa_cadastro_x_realidade(
                 j['dia'], 'saida fora da janela de HE', saida, j['hf'], fora)
-        from escala.servico_jornada import turno_cruza_meia_noite
-        if (com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
-                and turno_cruza_meia_noite(j['hi'], j['hf'])):
+        if self._pontas_do_turno_que_cruza_no_trabalhado(j, com_base_da_he):
             return saida, 0.0, marco
         return marco, fora, marco

-    def _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False):
+    def _pontas_do_turno_que_cruza_no_trabalhado(self, janela, com_base_da_he):
+        from escala.servico_jornada import turno_cruza_meia_noite
+        return (com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+                and turno_cruza_meia_noite(janela['hi'], janela['hf']))
+
+    def _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False, com_entrada_da_base=False):
         """As DUAS pontas que contam, com UMA leitura de cadastro e UM julgamento da L-084. -> (e, s, fe, fs)

-        Com `com_base_da_he=True` -> (e, s, fe, fs, s_he). A ARIDADE e decidida SO pela opcao (RAMO2-B c2x): o
+        Com `com_base_da_he=True` -> (e, s, fe, fs, s_he). Com `com_entrada_da_base=True`,
+        acrescenta-se e_he (V2, CORTES.md:766). A ARIDADE e decidida SO pela opcao (RAMO2-B c2x): o
         chamador que nao pede (o Partido, com o corpo do main) recebe os quatro valores do main e a saida no marco.
         `s_he` e ate onde a base da HE le (RAMO2-B, `_saida_efetiva`): `== s` fora do turno que cruza com cauda; no
         que cruza, o marco -- e a cauda so entra com a opcao E a flag `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` da
@@ -1963,33 +1975,42 @@ class MotorBase:
         que o corte de 28/09 18:5x pediu para poder decidir.
         """
         j = self._janela_do_dia(entrada, saida)
-        e, fe = self._entrada_efetiva(entrada, saida, _j=j)
+        e_he, fe = self._entrada_efetiva(entrada, saida, _j=j)
+        e = e_he
+        # V2: a mesma autorização da cauda alcança a entrada; a base conserva o recorte.
+        if fe and self._pontas_do_turno_que_cruza_no_trabalhado(j, com_base_da_he):
+            e, fe = entrada, 0.0
         s, fs, s_he = self._saida_efetiva(entrada, saida, _j=j, com_base_da_he=com_base_da_he)
         if not com_base_da_he:
             return e, s, fe, fs
         if s is not None and s_he != s:
             # o marco fica DENTRO do par efetivo: par todo depois do marco = base vazia (`s_he = e`), todo cauda.
             s_he = min(max(s_he, e), s)
+        if com_entrada_da_base:
+            return e, s, fe, fs, s_he, e_he
         return e, s, fe, fs, s_he

     @staticmethod
-    def _escrever_base_da_he(periodo, base_min, saida_da_base):
-        """Porta unica dos minutos e do instante da base da HE (LEI-AKITA 7).
+    def _escrever_base_da_he(periodo, base_min, saida_da_base, entrada_da_base=None):
+        """Porta única da medida e das pontas da base da HE (LEI-AKITA 7).

-        Os dois ficam em `None` no par sem cauda. Ambos sao preenchidos para o par com cauda.
-        A porta rejeita com `ValueError` um campo isolado antes de gravar.
+        Medida e saída são preenchidas juntas quando a base difere do par integral. A entrada
+        é preenchida quando difere da entrada efetiva. A porta rejeita campos isolados.
         """
-        if (base_min is None) != (saida_da_base is None):
+        if (base_min is None) != (saida_da_base is None) or (base_min is None and entrada_da_base is not None):
             raise ValueError('base da HE: minutos e instante vao juntos, recebido %r' % ((base_min, saida_da_base),))
         periodo.minutos_base_da_he = None if base_min is None else float(base_min)
         periodo.saida_da_base_da_he = saida_da_base
+        periodo.entrada_da_base_da_he = entrada_da_base

-    def _gravar_base_da_he(self, periodo, base_min, s, s_he):
-        """Entrega a porta a medida liquida do chamador e o marco do par com cauda."""
-        if s_he is None or s_he == s:
+    def _gravar_base_da_he(self, periodo, base_min, e, s, e_he, s_he):
+        """Carimba a base líquida e as pontas recortadas, inclusive quando só a entrada foi recuperada."""
+        if s_he is None or (s_he == s and e_he == e):
             self._escrever_base_da_he(periodo, None, None)
             return
-        self._escrever_base_da_he(periodo, base_min, s_he)
+        # Par inteiro antes do marco: a base é vazia, ancorada dentro do par efetivo.
+        entrada_da_base = min(e_he, s_he) if e_he != e else None
+        self._escrever_base_da_he(periodo, base_min, s_he, entrada_da_base)

     def _escrever_dobra_do_dia(self, periodos):
         """Grava a dobra do feriado nos pares de UM dia, sem o suprimido. -> minutos de HE 100 do dia
@@ -2657,6 +2678,7 @@ class MotorBase:
         self._dia_turno_juiz_calc = _dia_turno_juiz
         self._l084_do_dia_acusado = set()
         _dia_jornada_por_periodo = {}
+        _ft_bloqueadas_vistas: set[tuple] = set()
         for entrada, saida in periodos:
             entrada_local = localizar(entrada)
             _par = (entrada_local, localizar(saida))
@@ -2739,10 +2761,19 @@ class MotorBase:
             # `localizar(entrada)`, e e por essa chave que a janela pergunta -- assim `data_jornada` (cauda
             # herdada da 29/07, turno que cruza a meia-noite) nao se reconstroi num segundo lugar.
             self._folga_do_par[localizar(entrada)] = bool(folga_do_vinculo or folga_pelo_dia)
+            # RELATO.md:13125, col200 30/10: o mesmo par cru na mesma jornada só paga uma FT.
+            # O portão alcança a parcela cujo noturno foi preservado pelo bloqueio da L-097.
+            chave_ft = (data_jornada, _par)
+            if self._folga_do_par[entrada_local] and chave_ft in _ft_bloqueadas_vistas:
+                continue
             periodo = self.calcular_periodo(
                 entrada, saida, intervalos_por_entrada.get(entrada, ()), dia_jornada=data_jornada)
             _dia_jornada_por_periodo[id(periodo)] = data_jornada
             self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)
+            if (self._folga_do_par[entrada_local] and saida is not None
+                    and periodo.efetivo_entrada == periodo.efetivo_saida
+                    and periodo.minutos_noturnos_legais > 0):
+                _ft_bloqueadas_vistas.add(chave_ft)

             # CELULA F1 sitio 1 (14/09): o dia e de folga pelo VINCULO -- quem responde e
             # EscalaColaborador.eh_dia_trabalho (a celula do dia; sem celula, a fase declarada
@@ -3050,30 +3081,30 @@ class Motor12x36(MotorBase):
         # JANELA DE HE, AS DUAS PONTAS (L-097 + BLOQUEIO TOTAL, aval Ronald 30/09 15:1x): a entrada que
         # CONTA pode ser o MARCO de entrada e a saida que CONTA pode ser o MARCO de saida -- e ai duracao,
         # noturnas, excedente e pontualidade seguem sozinhos, sem um segundo lugar onde descontar nada.
-        e, s, _min_fora_janela, _min_fora_saida, _s_he = self._janela_do_par(
-            localizar(entrada), localizar(saida), com_base_da_he=True)
-        # RAMO2-B: a cauda do turno que cruza conta no trabalhado e no noturno (`s` e a batida); a base da HE --
-        # excedente, dobra -- e o trecho ate o marco `_s_he`, MEDIDO (c2), e a pausa sai da metade onde ela cai.
-        duracao = (_s_he - e).total_seconds() / 60
+        e, s, _min_fora_janela, _min_fora_saida, _s_he, _e_he = self._janela_do_par(
+            localizar(entrada), localizar(saida), com_base_da_he=True, com_entrada_da_base=True)
+        # V2 (CORTES.md:766): as duas pontas podem contar no trabalhado e no noturno. Excedente,
+        # dobra e intervalo indenizado leem o trecho recortado da base da HE.
+        duracao = (_s_he - _e_he).total_seconds() / 60
         _liq = (s - e).total_seconds() / 60    # o trabalhado INTEGRAL, com a cauda -- medido, nunca base + cauda
-        # O272: o intervalo conta so a parte dentro da janela -- UM recorte, antes do carimbo,
-        # para que soma, carimbo e noturno leiam o MESMO par.
-        intervalos = self._intervalos_na_janela(e, s, intervalos)
+        # O272 e V2 (CORTES.md:766): a pausa conserva o recorte anterior à recuperação da entrada.
+        # O mesmo recorte alimenta desconto, carimbo, noturno e releitura.
+        intervalos = self._intervalos_na_janela(_e_he, s, intervalos)
         self._carimbar_segmento(periodo, e, s, intervalos)
-        _itv_base = intervalos if _s_he == s else self._intervalos_na_janela(e, _s_he, intervalos)
+        _base_integral = _e_he == e and _s_he == s
+        _itv_base = intervalos if _base_integral else self._intervalos_na_janela(_e_he, _s_he, intervalos)
         # Intrajornada — se turno > 6h (360min), obrigatória
-        # RAMO2-B c2m (L-032 + L-097 emenda (b)): o gatilho que tira a pausa julgada do trabalhado e o par INTEGRAL
-        # `_liq` -- com a cauda --, e a pausa sai da metade onde cai: a da base tambem da base. Sem cauda `_liq` e
-        # `duracao` sao o mesmo numero e nada se move; com cauda curta a base de 350 nao esconde a pausa da cauda.
-        if _liq > 360:
+        # RAMO2-B c2m (L-032 + L-097 emenda (b)) + V2: o gatilho inclui a cauda, desde a entrada
+        # da base. A entrada recuperada aumenta o trabalhado e o noturno, sem acionar o desconto.
+        if (s - _e_he).total_seconds() / 60 > 360:
             # Art.71 §4 CLT (pos Reforma 13.467/2017): indeniza somente
             # o periodo suprimido da intrajornada minima.
             # Fix 16/05/2026: calcula intra real e indeniza so o que faltou.
             intra_real = self._intra_real(intervalos)
-            _intra_base = intra_real if _s_he == s else self._intra_real(_itv_base)
+            _intra_base = intra_real if _base_integral else self._intra_real(_itv_base)
             suprimido = 0
             if duracao > 360:   # o minimo do Art.71 se mede na BASE (c2f); sem cauda, base == integral
-                _minimo = self._intra_minima(e, duracao)
+                _minimo = self._intra_minima(_e_he, duracao)
                 # RAMO2-B c2f (aval RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600, L-032 + L-031 + L-097 emendada): o gozo que
                 # abate o minimo do Art.71 e a pausa DENTRO da base; a pausa da cauda nao e o intervalo, so reduz o
                 # trabalhado.
@@ -3091,7 +3122,7 @@ class Motor12x36(MotorBase):
                 )
                 periodo.minutos_intrajornada_indenizada = suprimido
         periodo.minutos_trabalhados = max(0, _liq)
-        self._gravar_base_da_he(periodo, max(0, duracao), s, _s_he)
+        self._gravar_base_da_he(periodo, max(0, duracao), e, s, _e_he, _s_he)
         # o minuto que a janela tirou nao desaparece: ele viaja para o teto da L-093
         periodo.minutos_fora_janela = float(_min_fora_janela or 0) + float(_min_fora_saida or 0)
         # Noturnas
@@ -3143,12 +3174,12 @@ class Motor12x36(MotorBase):
             # outra regra: e a recusa de declarar hora extra sem saber qual era a jornada. O contrario
             # (limite 0) transformaria o dia inteiro em HE por falta de cadastro, que e o erro mais
             # caro possivel para quem recebe.
-            _prev_dia = self._jornada_do_dia(e)
+            _prev_dia = self._jornada_do_dia(_e_he)
             if not _prev_dia:
                 self._dias_sem_previsto += 1
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
             # limite, senao a mesma hora sai como HE e como intra.
-            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
+            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], _e_he)
                                if _prev_dia else duracao)
             # A6-CURA / bug A (aval Ronald 19/09): Art. 58 par.1 CLT + Sumula 366 tambem no 12x36 -- variacao de ate
             # 10 min no dia nao e extraordinaria; passou do teto, conta INTEGRAL. Mesmo teto (TOLERANCIA_HE_MIN_DIA) que o [nao verificado]
@@ -3506,11 +3537,11 @@ class MotorComercial(MotorBase):
         # JANELA DE HE, AS DUAS PONTAS (L-097 + BLOQUEIO TOTAL, aval Ronald 30/09 15:1x): a entrada que
         # CONTA pode ser o MARCO de entrada e a saida que CONTA pode ser o MARCO de saida -- e ai duracao,
         # noturnas, excedente e pontualidade seguem sozinhos, sem um segundo lugar onde descontar nada.
-        e, s, _min_fora_janela, _min_fora_saida, _s_he = self._janela_do_par(
-            localizar(entrada), localizar(saida), com_base_da_he=True)
-        # RAMO2-B: a cauda do turno que cruza conta no trabalhado e no noturno (`s` e a batida); a base da HE --
-        # trecho ate o marco `_s_he`, MEDIDO (c2), e a pausa sai da metade onde ela cai.
-        duracao = (_s_he - e).total_seconds() / 60
+        e, s, _min_fora_janela, _min_fora_saida, _s_he, _e_he = self._janela_do_par(
+            localizar(entrada), localizar(saida), com_base_da_he=True, com_entrada_da_base=True)
+        # V2 (CORTES.md:766): as duas pontas podem contar no trabalhado e no noturno. Excedente,
+        # dobra e intervalo indenizado leem o trecho recortado da base da HE.
+        duracao = (_s_he - _e_he).total_seconds() / 60
         _liq = (s - e).total_seconds() / 60    # o trabalhado INTEGRAL, com a cauda -- medido, nunca base + cauda
         # desconta intrajornada registrada
         # BUG 100 (09/09) -- ARMADILHA DA TROCA. O guard era
@@ -3520,24 +3551,25 @@ class MotorComercial(MotorBase):
         # exatamente no caso que a Sumula 437 existe para punir -- quem nao
         # gozou intervalo NENHUM. A pergunta nunca foi "ha batidas?": e'
         # "a jornada passou de 4h?". [nao verificado]
-        # O272: o intervalo conta so a parte dentro da janela -- UM recorte, antes do carimbo,
-        # para que soma, carimbo e noturno leiam o MESMO par.
-        intervalos = self._intervalos_na_janela(e, s, intervalos)
+        # O272 e V2 (CORTES.md:766): a pausa conserva o recorte anterior à recuperação da entrada.
+        # O mesmo recorte alimenta desconto, carimbo, noturno e releitura.
+        intervalos = self._intervalos_na_janela(_e_he, s, intervalos)
  

[truncado em 20000 de 46304 caracteres]

## 21/12 11:28 · sessao 506e0f54f830 · LOTE-CONHECE-A-IRMA · construtor · origem=Code

RESUMO: verde | proximo: Code executar HTTP, módulos completos, Ruff e conferir mutante | onde: app/chamados/services/materializacao.py:151

**Cura entregue.** A identidade compartilhada exige instantes distintos, inclusive quando os tipos são complementares. A irmã S às 13h mantém a volta E às 13h em B. (`materializacao.py:140–151,251–252`, `validacao.py:1388–1391`)

### RED na base

Base `76c601c8a3ba254611109ec3fb99a72f362352ad`.

Comando executado antes da cura, carregando a classe de testes em memória através da AST, sem banco. [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import ast
import datetime
import unittest
from pathlib import Path
from types import SimpleNamespace
from unittest.mock import patch

arquivo = 'chamados/tests/test_fila_validar_lote.py'
arvore = ast.parse(Path(arquivo).read_text())
classe = next(n for n in arvore.body
              if isinstance(n, ast.ClassDef)
              and n.name == 'LoteIrmaMemoriaTest')
ambiente = dict(
    __name__='chamados.tests.test_fila_validar_lote',
    datetime=datetime, MemoryTestCase=unittest.TestCase,
    SimpleNamespace=SimpleNamespace, patch=patch,
    DatabaseError=type('DatabaseError', (Exception,), {}),
)
exec(compile(ast.Module(body=[classe], type_ignores=[]),
             arquivo, 'exec'), ambiente)
suite = unittest.TestSuite([ [nao verificado]
    ambiente[classe.name]('test_RED_lote_recusa_irma_no_instante_do_plantio')
])
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

Saída relevante do RED (`test_fila_validar_lote.py:212`):

```text
AssertionError: Expected 'mock' to not have been called.
Called 1 times.

Ran 1 test
FAILED (failures=1)
```

### Controle e mutante

- **Controle:** 7 testes em memória, todos verdes. [nao verificado]
- **Mutante:** uma falha, precisamente no RED novo. Os outros seis testes permaneceram verdes. (`test_fila_validar_lote.py:78,115,125,139,191,216`, `test_bug_par_projetado.py:56`) [nao verificado]

Mutante reproduzível em `materializacao.py:150–151`:

```diff
-            and (tipos is None or set(tipos) == {'S', 'E'})
-            and (instantes is None or instantes[0] != instantes[1]))
+            and (tipos is None or set(tipos) == {'S', 'E'}))
```

O teste HTTP está escrito em `test_fila_validar_lote.py:577–594`. Sua execução, os módulos Django completos e o Ruff estão pendentes [nao verificado]. O ambiente não dispõe de `django.contrib` nem de Ruff. [nao verificado]

### LEI-AKITA

LEI-AKITA: origem=app/chamados/services/validacao.py:1388+app/chamados/services/materializacao.py:140, testemunha=app/ponto/registro_batida.py:199–201, RED=app/chamados/tests/test_fila_validar_lote.py:191,577, quem-mais-le=validacao.py:1224,1245,1441+views_cobrar.py:306,371,384+core/views_ia.py:140+api/views_mensageria.py:560+materializacao.py:168,251, juizes novos=0, padrao=juiz unico (GLOSSARIO.md:12).

**Handback:** três arquivos modificados, `git diff --check` verde. O HEAD permanece na base por força da proibição de commit do wrapper. A homologação cabe ao Code e ao Opus. [nao verificado]

## 21/12 11:27 · sessao 7eb35ecfd283 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: opus final | onde: app/folha/export.py:519

### 1. Autoridade única e baixa da dívida

**Reclassificação honesta.** A implementação distingue corretamente as duas perguntas.

- Presença física em férias pela data local da batida apurável, recortada pela competência. (`app/folha/export.py:509-521`)
- Dia do turno pelo mapa de PKs de `dia_das_batidas`, cuja carga usa `batidas_apuraveis`. (`app/folha/export.py:529-530`, `app/ponto/turnos.py:3050-3054`, `app/ponto/turnos.py:3158`)

A baixa de **30 para 29 J** corresponde à reclassificação de um único sítio. O contrato continua fiscalizando sua identidade e a catraca lexical mantém sua ocorrência B1. (`app/ponto/tests/test_contract_no_batida_date.py:244,409,431-437`, `app/core/tests/test_medida_turno_do_par.py:272,521-553`)

### 2. Testemunhas e mutantes

As testemunhas executam o classificador que efetivamente decide a entrada no TXT e a montagem das portas do Retrato, com fontes sintéticas e resposta do juiz injetada. (`app/folha/tests/test_ferias_com_batida.py:156-216`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-92`, `app/folha/export.py:828-845`)

| Mutante | Motivo da morte |
|---|---|
| M_turno | Perde a retenção pela presença física do dia 07/11 e na competência de dezembro. `test_retrato_portas_ferias_com_batida.py:82`, `test_ferias_com_batida.py:214` |
| M_cruas | Retém indevidamente a saída retratada. `test_ferias_com_batida.py:197-204` |
| M_recorte | Inclui as duas datas físicas em cada competência. `test_ferias_com_batida.py:211-215` |
| M_mapa | Publica a data civil como dia do turno, contrariando a asserção do endereço julgado. `test_ferias_com_batida.py:216`, `test_retrato_portas_ferias_com_batida.py:84` |
| M_date | A entrada local de 20/11 às 23h50 passa para 21/11 em UTC, perdendo a retenção em novembro. `test_ferias_com_batida.py:132-137,214`, `app/config/settings/base.py:94-96` |

Os cinco vermelhos registrados são coerentes com essas falhas. O ponto exato de cada asserção falhada e a identidade textual dos mutantes executados [nao verificado]. (`x_4_placar.txt:2-6`)

O RED por M_turno satisfaz o caso adversarial previsto em D7, diante da implementação já correta descrita em D8. (`x_4_placar.txt:2`, `app/folha/export.py:517-530`)

### 3. Afrouxamento e regressão

Nenhuma asserção anterior foi afrouxada no diff fornecido. Os controles existentes permanecem e os novos exigem status, motivo, datas civis, dias julgados e destinos das portas. (`app/folha/tests/test_ferias_com_batida.py:79-111,197-216`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-92`)

- Controle N: 753 testes, OK. (`x_4_placar.txt:1`) [nao verificado]
- Volta: 21.160 testes, zero vermelhos, zero fora da catraca, Ruff zero. (`x_5_volta.txt:1`) [nao verificado]

### 4. Dinheiro, competência exportada e gravação

O diff de produção altera exclusivamente comentários. A decisão de retenção, a seleção da competência e a publicação dos dias conservam a mesma lógica. Nenhuma alteração econômica ou de gravação decorre desse diff. (`app/folha/export.py:501-533,1001-1012`)

Impacto medido nas competências 10/11/12, identidade Git independente da cópia e opus final [nao verificado].

**Veredito:** nenhum achado bloqueante pelo PRINCÍPIO. Segue ao opus final, obrigatório pelo rito de mão única. (`CLAUDE.md:159-174`)

## 21/12 11:25 · sessao afbc67d73502 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: achado | proximo: RED em banco de teste | onde: app/folha/views.py:162

# 1. CENSO

## Voltas de `gerar_dominio_txt`

São **10 retornos explícitos**, sendo seis por `resposta_acao`, dois redirects diretos e duas respostas HTTP próprias. (`app/folha/views.py:127-320`)

| Situação | Retorno | Empresa, mês e ano levados hoje |
|---|---|---|
| Sem permissão | `app/folha/views.py:129` | Dashboard, sem parâmetros. |
| Método diferente de POST | `app/folha/views.py:131` | Exportar, sem parâmetros. |
| Entrada inválida | `app/folha/views.py:142-143` | Exportar, sem parâmetros. |
| Porta recusou ou disparou conferência | `app/folha/views.py:162` | Exportar, sem parâmetros. **Defeito de origem.** |
| Integração Domínio inválida | `app/folha/views.py:171` | Exportar, sem parâmetros. |
| Nenhum fechamento calculado | `app/folha/views.py:196` | Empresa e competência na mensagem, ausentes da URL. |
| Todos retidos por HE | `app/folha/views.py:271-274` | HTML com lista e link de retorno à exportação sem parâmetros. |
| Nenhum evento a exportar | `app/folha/views.py:275` | Exportar, sem parâmetros. |
| Layout inválido | `app/folha/views.py:281` | Exportar, sem parâmetros. |
| TXT gerado | `app/folha/views.py:320` | Download com nome canônico da empresa e competência, registro da tripla e eventuais avisos por cookie. (`app/folha/export.py:534-548`, `app/folha/views.py:298-319`) |

Nas seis chamadas de `resposta_acao`, um POST comum recebe redirect 302 com mensagem. Um POST HTMX recebe 204 com `HX-Trigger` de toast. Nenhuma delas transporta explicitamente o recorte para uma nova leitura da tela. (`app/core/respostas.py:167-178`)

Há ainda duas saídas implícitas a considerar no RED adversarial, a autenticação obrigatória e o 404 por empresa inexistente. (`app/folha/views.py:125`, `app/folha/views.py:145`)

A perda do recorte está demonstrada pelo código. `_seletores_folha` lê empresa, mês e ano do GET. Sem empresa selecionada válida, toma mês e ano do calendário. (`app/folha/views.py:88-113`)

## As duas telas

| Tela | Entrada e POST atual |
|---|---|
| Folha de Pagamento | `app/templates/folha/index.html:87` contém o formulário POST direto. O botão tem rótulo fixo `Gerar TXT` em `app/templates/folha/index.html:132-135`. |
| Exportar Domínio | `app/templates/folha/exportar.html:30-57` carrega a prévia por HTMX. O formulário POST é produzido por `app/folha/views.py:464-472`, com os três campos ocultos e rótulo fixo de geração. |

O índice também recebe o formulário da prévia, portanto pode apresentar dois botões de geração. (`app/templates/folha/index.html:86-99`, `app/folha/views.py:464-472`)

Ambas já sabem restaurar o recorte vindo do GET e carregar automaticamente a prévia quando existe empresa selecionada. (`app/folha/views.py:122`, `app/folha/views.py:490-493`, `app/templates/folha/index.html:97`, `app/templates/folha/exportar.html:30`)

## Autoridade e atualização automática

**O leitor de estado já existe.** (`app/folha/urls.py:25`)

- Modelo `MetricaSnapshot`, identificado por `chave`, `escopo`, `escopo_id` e `data_ref`, com `valor` e `detalhe` JSON. (`app/inteligencia/models.py:81-105`)
- Pedido `porta_export_pedido:AAAA-MM`, com `detalhe.estado` e `detalhe.tentativa`. Carimbo `porta_export_leitores:AAAA-MM`, com resultado em `valor` e identidade da tentativa. (`app/folha/porta_export.py:18`, `app/folha/porta_export.py:924`, `app/folha/porta_export.py:938-946`, `app/folha/porta_export.py:1095-1111`, `app/folha/porta_export.py:795-800`)
- Autoridade `estado_da_porta(empresa, mes, ano)`, que devolve `codigo`, `carimbo` e `pedido`. Os estados publicados são `sem_medicao`, `em_conferencia`, `falha`, `divergente` e `pronta`. (`app/folha/porta_export.py:1367-1407`)
- `abrir_a_porta` consulta essa autoridade, dispara a conferência quando cabível e devolve a resposta de `conferir`. (`app/folha/porta_export.py:1448-1462`)
- A prévia já inclui `bloco_do_estado`, que consulta a mesma autoridade. (`app/folha/views.py:397-398`, `app/folha/porta_export.py:1420-1433`)
- A rota GET `folha:estado_da_porta` já devolve esse bloco com a tripla informada. O template atual faz polling a cada cinco segundos enquanto em conferência. (`app/folha/views.py:323-337`, `app/templates/folha/_estado_da_porta.html:1`)

A lacuna é atualizar também o botão quando a autoridade muda de estado. Hoje o polling substitui somente o bloco informativo, enquanto os botões permanecem com seus rótulos fixos. (`app/templates/folha/_estado_da_porta.html:1`, `app/templates/folha/index.html:134`, `app/folha/views.py:471`)

## Testes existentes que leem as voltas [nao verificado]

| Volta ou contrato | Testes existentes | [nao verificado]
|---|---|
| Entrada inválida | `app/folha/tests/test_post_sanitizado_folha.py:19-26` — mês inválido, ausência de dados e empresa inválida, exigindo ausência de 5xx. |
| Conferência disparada | `app/folha/tests/test_porta_sem_beco.py:69-90` — argumentos do job, estado e mensagem. |
| Recusa enquanto conferindo | `app/folha/tests/test_porta_sem_beco.py:92-97`, `app/folha/tests/test_porta_sem_beco.py:278-284` — 302, ausência de attachment e de exportação. |
| Recusa sob trava concorrente | `app/ponto/tests/test_revisar_par_relampago.py:460-464` — 302, mensagem e ausência de exportação. |
| Nenhum evento/código fora do catálogo | `app/folha/tests/test_integracao.py:154-171` — ausência do código indevido no `HX-Trigger`. |
| Todos retidos por HE | `app/folha/tests/test_he_retem_so_o_colab.py:312-322` — mensagem, lista, link para decidir HE e ausência de TXT. |
| Segundo clique gera | `app/folha/tests/test_porta_sem_beco.py:385-404` — primeiro POST, execução do job, segundo POST com attachment. Usa competência 05/2026. |
| Geração válida | `app/folha/tests/test_integracao.py:211-228`, `app/folha/tests/test_integracao.py:289-293`, `app/folha/tests/test_he_retem_so_o_colab.py:137-147`. |
| Conteúdo e attachment | `app/folha/tests/test_inventario_folha.py:121-130`, `app/folha/tests/test_sm1_monster_export.py:136-139`, `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:175-185`. |

Cobertura específica da tela já disponível:

- Cinco estados e horário real da conclusão, prévia contendo polling, GET sem escrita e encerramento do polling ao concluir. (`app/folha/tests/test_porta_estado_na_tela.py:33-89`)
- Seleção restaurada e trio do formulário POST. (`app/folha/tests/test_volta_do_fechamento.py:111-147`, `app/folha/tests/test_volta_do_fechamento.py:196-217`)
- Chegada às duas telas, recorte, formulário e respostas atrasadas de HTMX, com infraestrutura Chromium. (`app/folha/tests/test_fechamento_para_folha.py:58-124`, `app/folha/tests/test_fechamento_para_folha.py:136-205`, `app/folha/tests/test_fechamento_para_folha.py:324-379`)

Testes específicos do destino das recusas por integração, ausência de fechamento e layout, assim como o percurso completo do caso de origem pelas duas telas, [nao verificado]. [nao verificado]

# 2. ENTRADA-DE-OBRA-1112-1620

**(1) JÁ FAZ?** Parcialmente. A conferência, publicação do estado e polling existem. Falta conservar a seleção na volta e atualizar o comando disponível ao DP. (`app/folha/views.py:162`, `app/folha/porta_export.py:1428-1433`, `app/templates/folha/_estado_da_porta.html:1`)

**(2) QUANTO AFETA?** Empresa 4, competências 11 e 12, dois cliques, duas conferências verdes, zero TXT, zero colaboradores e zero minutos alterados, conforme `x_1_aval.txt` fornecido. [nao verificado]

**(3) CABE NA ORIGEM?** Sim. Corrigir as respostas da view e a apresentação dos estados nas telas existentes. A origem da perda é a URL sem parâmetros. A autoridade, a rota GET e a infraestrutura de atualização já estão disponíveis. (`app/folha/views.py:162`, `app/folha/views.py:88-113`, `app/folha/urls.py:25`)

**Veredito:** saída simples na origem, pela fatia exclusivamente de tela já avalizada. A entrada não justifica mecanismo novo nem obra de cálculo. (`CLAUDE.md:233-238`)

# 3. BRIEF DO CONSTRUTOR CODEX

PAPEL: construir

OBRA: PORTA-MEDE-A-QUE-VAI-SAIR — fatia 1/2.

AVAL: TXT-TELA-NAO-PERDE-A-EMPRESA-2112-1120, conforme anexo fornecido. [nao verificado]

ARQUIVOS: app/folha/views.py app/templates/folha/index.html app/templates/folha/exportar.html app/templates/folha/_estado_da_porta.html app/folha/tests/test_porta_sem_beco.py app/folha/tests/test_porta_estado_na_tela.py app/folha/tests/test_fechamento_para_folha.py app/folha/tests/test_volta_do_fechamento.py app/folha/tests/test_he_retem_so_o_colab.py

TAREFA:

- Preservar a tripla válida do POST em todas as voltas, inclusive a recusa com lista de HE. Reutilizar as telas e seletores existentes. Conservar as guardas de autenticação, permissão e entrada inválida. (`app/folha/views.py:88-145`, `app/folha/views.py:271-275`)
- Ler `estado_da_porta` para apresentar a ação correspondente. Sem medição ou falha, conferir. Em conferência, indicar espera. Divergente, apresentar recusa. Pronta, oferecer gerar respeitando as guardas existentes. (`app/folha/porta_export.py:1367-1407`, `app/folha/porta_export.py:1448-1462`)
- Atualizar texto e botão pela rota GET existente, inclusive após a conclusão, preservando o recorte e evitando respostas atrasadas de outra competência. Reutilizar o polling. (`app/folha/urls.py:25`, `app/templates/folha/_estado_da_porta.html:1`, `app/folha/tests/test_fechamento_para_folha.py:324-379`)
- Preservar download, avisos, lista de retidos e trilha do ato de gerar. (`app/folha/views.py:271-274`, `app/folha/views.py:287-320`)

**RED pelo caso de origem**

Em banco de teste, reproduzir empresa 4 com competências 11/2026 e 12/2026, calendário em 21/12/2026. Exercitar ambas as telas. Caso proveniente do aval. [nao verificado] [nao verificado]

1. Selecionar a empresa e competência. Botão indica conferir.
2. Primeiro clique humano. Conferência registrada, nenhum attachment, nenhuma `ExportacaoDominio`.
3. Seguir a volta real e conferir empresa, mês e ano selecionados.
4. Executar o job pelo caminho existente, concluindo em zero.
5. Exercitar o polling da tela. Estado pronto e botão gerar aparecem para a mesma tripla.
6. Antes do segundo clique, confirmar zero TXT gerado.
7. Segundo clique humano. Receber o attachment e verificar o registro da empresa e competência solicitadas.

Reaproveitar o ensaio de dois cliques em `app/folha/tests/test_porta_sem_beco.py:385-404`, a autoridade real de `app/folha/porta_export.py:1367-1407` e a infraestrutura Chromium de `app/folha/tests/test_fechamento_para_folha.py:58-124`.

Cobrir também as demais voltas do censo, POST comum e HTMX, lista de HE, falha, divergência e troca de empresa/competência durante polling. (`app/core/respostas.py:167-178`, `app/folha/tests/test_he_retem_so_o_colab.py:312-322`, `app/folha/tests/test_porta_estado_na_tela.py:33-89`)

**Mutante**

- Restaurar o redirect sem parâmetros de `app/folha/views.py:162`. O RED deve detectar a perda da seleção.
- Remover a atualização automática ou manter o rótulo fixo. O RED deve detectar ausência do botão correto após a conferência. (`app/templates/folha/_estado_da_porta.html:1`, `app/folha/views.py:471`)
- Disparar POST automaticamente ao receber estado pronto. O RED deve detectar TXT antes do segundo clique humano. (`app/folha/tests/test_porta_sem_beco.py:385-404`)

leitores:
- app/folha/views.py:88 — seletores das duas telas.
- app/folha/views.py:158 — resposta da porta no POST.
- app/folha/views.py:323 — GET de estado.
- app/folha/views.py:398 — estado na prévia.
- app/folha/porta_export.py:1367 — autoridade do estado.
- app/templates/folha/_estado_da_porta.html:1 — polling.
- app/templates/folha/index.html:87 — formulário direto.
- app/folha/views.py:466 — formulário da prévia.

escritores:
- app/folha/porta_export.py:1095 — pedido da conferência.
- app/folha/porta_export.py:1038 — transição de estado.
- app/folha/porta_export.py:784 — carimbo da medição.
- app/folha/porta_export.py:1257 — conclusão da tentativa.
- app/folha/models.py:174 — registro do TXT.
- app/folha/views.py:291 — auditoria da geração.

decisoes:
- D0 PROIBIDO do aval: mudar quando a porta abre; tocar `app/folha/porta_export.py` enquanto o grupo (b) da DIA-DA-BATIDA-JUIZ-UNICO nao pousar; tela ou rota nova; gerar TXT real em producao para testar. [nao verificado]
- D1 Reutilizar a autoridade e os seletores existentes. (`app/folha/porta_export.py:1367`, `app/folha/views.py:88`)
- D2 Polling somente de leitura. Geração mediante segundo clique humano, conforme aval. (`app/folha/views.py:323-337`)
- D3 A medição adicional da competência anterior pertence à fatia 2/2. (`app/docs/BACKLOG.md:2537`)

leis lidas: LEI-AKITA 1, 2, 4, 5, 7, 8, 9 e 10 (`CLAUDE.md:11-34`); L-123 (`CLAUDE.md:61-66`); ENTRADA-DE-OBRA (`CLAUDE.md:233-238`); padrão Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

perguntas de lei: 0

PRONTO: RED evidenciado, verde e mutantes mortos, censo no RELATO, opus final e pouso próprio, com apetite de duas voltas de verificador. Conferência em produção somente pela abertura da tela. Conforme aval fornecido. [nao verificado] [nao verificado]

# 4. LEITURA À PARTE — INVALIDAR TXT POR ENGANO

## ENTRADA-DE-OBRA

**(1) JÁ FAZ?** A tela Reabrir período não resolve a invalidação do TXT. Ela exige motivo, chama a porta de reabertura, desativa `PeriodoFechado`, reabre a fila e devolve fechamentos aprovados para aberto. (`app/templates/ponto/fechamento.html:238-246`, `app/ponto/views.py:1546-1574`, `app/ponto/services/fechamento.py:1791-1811`)

O escritor de invalidação já existe. `ExportacaoDominio.invalidar` exige motivo, grava data, eventual substituta e auditoria com ator e antes/depois. Preserva conteúdo e hash. O chamador de produção localizado é o comando `regerar_txt_dominio`. (`app/folha/models.py:143-171`, `app/folha/management/commands/regerar_txt_dominio.py:123-129`)

**(2) QUANTO AFETA?** O anexo não fornece ocorrências de TXT gerado por engano, colaboradores afetados ou dinheiro exportado incorretamente. [nao verificado]

**(3) CABE NA ORIGEM?** A eventual ação humana cabe no histórico existente, reutilizando o escritor de invalidação, motivo obrigatório, permissão administrativa e trilha. Hoje o histórico oferece baixar cópia e PDF. (`app/templates/folha/historico_exportacoes.html:26-33`, `app/folha/models.py:143-171`)

Há um leitor que precisaria ser considerado nessa eventual obra. O histórico marca vigente pelo registro mais recente, enquanto `competencia_entregue` já exclui o vigente invalidado. Revogar sem substituta pode deixar a tela oferecendo como vigente um arquivo que o juiz considera revogado. (`app/folha/models.py:203-225`, `app/folha/export.py:700-706`, `app/templates/folha/historico_exportacoes.html:24-28`)

## Lei que responde

- **L-092:** preservação do gravado na competência exportada, com as alterações posteriores da L-113. (`app/docs/LEIS.md:127`)
- **L-113:** preserva a versão anterior e a trilha. A guarda especial subsiste nas competências cadastradas na `GUARDA_COMPETENCIA`. (`app/docs/LEIS.md:160-161`)
- **O99:** correção provada com TXT anterior invalidado pela porta e preservado. Registra o tratamento de competência não paga/não importada e a diferença encaminhada ao DP após pagamento. (`app/docs/BACKLOG.md:1435`)
- **LEI-AKITA 7:** escritor único, motivo, ator e antes/depois. (`CLAUDE.md:26-28`)

**Saída para o RELATO:** escritor existente, ação humana ausente nas telas examinadas, impacto não medido. Registrar o achado sem abrir obra nova, pela ENTRADA-DE-OBRA. (`CLAUDE.md:233-238`)

Nenhum arquivo criado, editado ou apagado. Nenhum teste executado nesta leitura. [nao verificado]

## 21/12 11:24 · sessao 6d6ab75b3730 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: registrar aval e despachar fatia 1/2 na primeira vaga prevista | onde: app/folha/views.py:162

## 1. Conferência do aval

**Aval confere, com ajuste de redação em “TODA volta”.**

- O desdobramento em duas fatias respeita o escopo literal do corte Ronald. A obra já está registrada no BACKLOG. [CLAUDE.md:31](CLAUDE.md:31), [CLAUDE.md:207](CLAUDE.md:207), [app/docs/BACKLOG.md:2537](app/docs/BACKLOG.md:2537).
- A fatia 2/2 preserva o aval de 28/11: medir também a competência anterior enquanto estiver sem TXT vigente, usando a autoridade existente. O `--rollout` atualmente seleciona somente a competência corrente. [app/docs/PROMPTS.md:3238](app/docs/PROMPTS.md:3238), [app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:80](app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:80).
- **934 s conferidos**, equivalentes a 15 min e 34 s, para `selo_leitores_no_mesmo_numero`. O custo adicional da fatia 2/2 permanece [nao verificado]. [app/config/crons_duracao.json:87](app/config/crons_duracao.json:87).
- A fatia 1/2 tem defeito funcional demonstrável no código, corte explícito e apetite definido de duas voltas. Cabe na obra existente, considerando as emendas à ENTRADA-DE-OBRA. [app/folha/views.py:162](app/folha/views.py:162), [app/docs/CORTES.md:868](app/docs/CORTES.md:868), [app/docs/CORTES.md:927](app/docs/CORTES.md:927).

Contagem do anexo coerente internamente. Empresa 4, competências 11 e 12, dois cliques, duas conferências verdes, zero TXT, zero colaboradores e zero minutos de diferença reportada. Fonte: `x_1_aval.txt:3-4`. Confirmação independente em produção [nao verificado].

## 2. Defeito confirmado

`gerar_dominio_txt` chama `abrir_a_porta` e, quando recebe a mensagem de bloqueio, retorna para `folha:exportar` sem parâmetros. O destino explícito é preservado por `resposta_acao`. [app/folha/views.py:155](app/folha/views.py:155), [app/folha/views.py:162](app/folha/views.py:162), [app/core/respostas.py:175](app/core/respostas.py:175).

Sem os parâmetros GET, `_seletores_folha` deixa a empresa sem seleção e assume mês e ano do calendário. A causa descrita no aval está confirmada. [app/folha/views.py:88](app/folha/views.py:88).

Já existem rota de estado e atualização a cada cinco segundos durante a conferência. A fatia pode aproveitar essa infraestrutura. [app/folha/urls.py:25](app/folha/urls.py:25), [app/templates/folha/_estado_da_porta.html:1](app/templates/folha/_estado_da_porta.html:1).

## 3. As duas telas

| Tela | Origem do POST |
|---|---|
| `folha:index` | [app/templates/folha/index.html:87](app/templates/folha/index.html:87) |
| `folha:exportar` | Formulário produzido pela prévia carregada em [app/templates/folha/exportar.html:30](app/templates/folha/exportar.html:30) e montado em [app/folha/views.py:464](app/folha/views.py:464). |

A prévia também é carregada no index. Portanto, há duas telas e dois sítios produtores de formulário a conferir. [app/templates/folha/index.html:96](app/templates/folha/index.html:96), [app/folha/views.py:466](app/folha/views.py:466).

## 4. Censo das voltas

São **10 retornos explícitos** em `gerar_dominio_txt`, oito dos quais apontam para a exportação.

| Situação | Linha |
|---|---|
| Sem permissão | [views.py:129](app/folha/views.py:129) |
| Método diferente de POST | [views.py:131](app/folha/views.py:131) |
| Competência ou empresa inválida | [views.py:142](app/folha/views.py:142) |
| Conferência bloqueia | [views.py:162](app/folha/views.py:162) |
| Integração inválida | [views.py:171](app/folha/views.py:171) |
| Sem fechamento | [views.py:196](app/folha/views.py:196) |
| Todos retidos por HE, com link de volta | [views.py:274](app/folha/views.py:274) |
| Sem eventos | [views.py:275](app/folha/views.py:275) |
| Layout inválido | [views.py:281](app/folha/views.py:281) |
| Download do TXT | [views.py:320](app/folha/views.py:320) |

**Redação a corrigir:** toda volta à exportação com empresa e competência válidas deve preservar o trio. As recusas de acesso e entradas inválidas seguem suas guardas. O sucesso entrega o arquivo por download. [app/folha/views.py:128](app/folha/views.py:128), [app/folha/views.py:138](app/folha/views.py:138), [app/folha/views.py:304](app/folha/views.py:304).

Testes existentes relevantes para o RED e a regressão: [nao verificado]

- Clique, disparo e retorno da conferência — [test_porta_sem_beco.py:69](app/folha/tests/test_porta_sem_beco.py:69).
- Segundo clique com TXT — [test_porta_sem_beco.py:393](app/folha/tests/test_porta_sem_beco.py:393).
- Seletores das duas telas — [test_volta_do_fechamento.py:125](app/folha/tests/test_volta_do_fechamento.py:125).
- Atualização automática do estado — [test_porta_estado_na_tela.py:54](app/folha/tests/test_porta_estado_na_tela.py:54).
- Retenção integral por HE — [test_he_retem_so_o_colab.py:312](app/folha/tests/test_he_retem_so_o_colab.py:312).
- POST inválido — [test_post_sanitizado_folha.py:19](app/folha/tests/test_post_sanitizado_folha.py:19).

Execução dos testes [nao verificado]. [nao verificado]

## 5. Invalidação de TXT — leitura à parte

**Reabrir período não resolve.** A ação desativa a tranca, registra motivo e autoria, devolve chamados à fila e fechamentos ao estado aberto. [app/ponto/services/fechamento.py:1791](app/ponto/services/fechamento.py:1791).

A invalidação tem escritor único, motivo obrigatório, data, autoria na trilha e preservação do conteúdo e hash. O chamador de produção encontrado é `regerar_txt_dominio`, que substitui o TXT anterior. [app/folha/models.py:143](app/folha/models.py:143), [app/folha/management/commands/regerar_txt_dominio.py:127](app/folha/management/commands/regerar_txt_dominio.py:127).

Falta expor uma ação administrativa autorizada que invoque esse escritor com motivo e usuário. Há também um detalhe a resolver nessa eventual ação: o histórico filtra pelo registro mais recente, enquanto `competencia_entregue` considera a invalidação sem substituta. [app/folha/urls.py:20](app/folha/urls.py:20), [app/folha/models.py:192](app/folha/models.py:192), [app/folha/export.py:703](app/folha/export.py:703).

A lei responde:

- **L-092:** proteção da competência exportada, conforme suas emendas. [app/docs/LEIS.md:127](app/docs/LEIS.md:127).
- **L-113:** permite correção conforme a guarda, preservando TXT anterior, trilha e aviso ao DP. [app/docs/LEIS.md:160](app/docs/LEIS.md:160), [app/docs/LEIS.md:161](app/docs/LEIS.md:161).
- **O99:** estabelece substituição com hash e invalidação pela porta, preservando o anterior. [app/docs/BACKLOG.md:1435](app/docs/BACKLOG.md:1435).

**DECIDIDO PELA LEI ENTRADA-DE-OBRA: registrar a leitura no RELATO, sem abrir obra de invalidação.** O anexo não apresenta caso real de TXT emitido por engano [nao verificado]. Aplica-se a saída existente e a avaliação de impacto. [CLAUDE.md:233](CLAUDE.md:233), [app/docs/CORTES.md:927](app/docs/CORTES.md:927).

## 21/12 11:23 · sessao 302192aa7bde · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: achado | proximo: aviso e lista ao DP | onde: app/folha/models.py:143

### (a) Reabrir período resolve?

**Não.** A reabertura exige permissão e motivo, registra a auditoria, desativa a tranca e devolve os fechamentos aprovados ao estado aberto. A `ExportacaoDominio` permanece intacta. (`app/ponto/views.py:1546-1574`, `app/ponto/services/fechamento.py:1791-1811`)

A competência continua exportada enquanto houver TXT vigente válido, conforme o juiz `competencia_entregue`. (`app/ponto/services/fechamento.py:1894-1903`, `app/folha/export.py:700-706`)

### (b) O que falta para invalidar pela tela?

- Já existe o escritor único `invalidar`, com motivo obrigatório, data, autoria, antes/depois e preservação do conteúdo e hash. (`app/folha/models.py:143-171`)
- Falta expor a ação ao administrador autorizado. O histórico oferece apenas download e PDF. O comando `regerar_txt_dominio` invalida o anterior quando registra um substituto. (`app/templates/folha/historico_exportacoes.html:26-32`, `app/folha/management/commands/regerar_txt_dominio.py:118-129`)
- Para cumprir integralmente a LEI-AKITA 7, falta garantir autoria obrigatória e atomicidade entre invalidação e auditoria. Hoje `por=None` é aceito e uma falha na auditoria pode ser engolida. (`CLAUDE.md:26-28`, `app/folha/models.py:143-170`, `app/core/observ.py:94-110`)
- Há outro achado de código. O juiz da competência reconhece a revogação sem substituta, mas o histórico ainda classificaria esse arquivo como vigente e ofereceria seu download. (`app/folha/export.py:703-706`, `app/folha/models.py:203-226`, `app/folha/views.py:578-605`)

### (c) Qual lei responde?

- **L-092 — NÃO RESPONDE à invalidação.** “COMPETENCIA EXPORTADA NAO MUDA O GRAVADO”. Disciplina o gravado, com alcance posteriormente restringido às competências guardadas. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:161`)
- **L-113 — RESPONDE à substituição.** “Se o export ficou diferente, refaz.” Preserva a versão anterior e a trilha. A autorização para revogação isolada pelo administrador permanece sem definição expressa nessa lei. (`app/docs/LEIS.md:160`)
- **O99 — RESPONDE à invalidação com substituição.** “TXT novo com hash, anterior invalidado pela porta e nunca apagado”. Prevê correção comprovada antes do pagamento/importação e encaminhamento da diferença ao DP depois do pagamento. (`app/docs/BACKLOG.md:1435`)

A semântica da revogação sem substituta já está implementada no juiz K6, que passa a considerar a competência não entregue. (`app/folha/export.py:668-706`)

### (d) ENTRADA-DE-OBRA — três perguntas

1. **Já faz?** A substituição com invalidação existe. A revogação isolada tem suporte no modelo, faltando a ação humana pela tela. (`app/folha/models.py:143-171`, `app/folha/urls.py:20-36`)
2. **Quanto afeta?** O caso de origem registra dois cliques, zero TXT e zero colaboradores afetados (anexo fornecido `x_1_aval.txt:3-4`). Impacto específico de TXT gerado por engano: **[nao verificado]**.
3. **Cabe na origem?** Aviso e lista ao DP permitem tratar a ocorrência operacional, verificando se houve importação ou pagamento. A alteração efetiva de vigência exige o escritor existente. (`CLAUDE.md:175-180`, `app/docs/BACKLOG.md:1435`, `app/folha/models.py:143-171`)

**DECIDIDO PELA LEI ENTRADA-DE-OBRA-1112-1620: saída simples, aviso e lista ao DP | contestável.** Falta impacto comprovado para abrir obra. (`CLAUDE.md:233-238`)

**Histórico total:** TXT gerados [nao verificado]. TXT invalidados [nao verificado].



## 21/12 11:22 · sessao aef9f42817d6 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: construtor na primeira vaga livre, sobre a e5c, com brief corrigido | onde: app/docs/RELATO.md:1409

**AVAL CONFERIDO — INTERVALO-CONSTROI-JA-2112-1120.** Verde para construção, com as correções de redação abaixo. O `!` explícito e o corte Ronald satisfazem as condições de autorização do motor. `CLAUDE.md:119,189-192,208-211` [nao verificado]

### 1. Conferência da lei viva

- **O49, L-031 e L-032:** conferem. Pausa não batida, marca False, desconta o cadastrado, sem indenização nem HE decorrente da pausa. Marca True preserva a indenização do suprimido. `app/docs/BACKLOG.md:1513` · `app/docs/LEIS.md:79-82`
- **Adendo da O54:** preservar o dia pagável quando falta somente a batida do intervalo, com a pergunta aberta sem bloquear a folha. `app/docs/BACKLOG.md:1522`
- **Revogações:** o corte atual supera expressamente a opção A de 19/12, a espera de trilha do E3-METADE e a proibição de leitura da flag da O60, nos limites desta fatia. `app/docs/CORTES.md:823` · `app/docs/PROMPTS.md:38` · `app/docs/BACKLOG.md:1545` · `CLAUDE.md:208-211`
- **L-110:** RED pela regra, DIFF e comparação com holerite como impacto. Confere. `app/docs/LEIS.md:138`

### 2. Correções de redação

1. **Batida a menor.** O 2207 está corretamente citado. Escrever que o comportamento vigente fica preservado nesta fatia. A divergência preexistente da tolerância de 10 minutos perante a L-031 complemento continua fora deste escopo, conforme a conferência anterior. `app/docs/PROMPTS.md:3704` · `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3084` · `app/docs/RELATO.md:1394`
2. **Brief x_2.** Substituir a abertura sobre a main após o pouso da NOTURNO pela construção imediata sobre `34becde3f`, cópia e5c. A dependência entre as duas obras permanece no pouso. A base está confirmada documentalmente em `app/docs/RELATO.md:1409`.
3. **Escala marcada.** A preservação minuto a minuto deve ser aferida contra a base e5c para isolar o efeito desta fatia. `app/docs/RELATO.md:1409-1410` · `app/docs/LEIS.md:138`
4. **Sonda.** A origem dos números históricos é a parte B de x_3, conforme o anexo fornecido. A atribuição a x_1 no texto de x_2 está incorreta. [nao verificado]

### 3. Base e contagens

A volta_e5c está registrada como verde às 11:09, sobre `34becde3f`, com 21.170 testes contabilizados, 104 skipped, 28 xfail e zero vermelhos. `app/docs/RELATO.md:1415`

A identidade Git da cópia e o resultado original da execução estão [nao verificado].

| Medida | Conferência |
|---|---|
| 165 pessoas, 369 h, 159 com pausa fixa | Coincide com x_3. [nao verificado] |
| 116 marcadas pagas pelo DP, 74 sem diferença | Coincide com x_3. [nao verificado] |
| Cerca de 24 não marcadas pagas pelo DP | Coincide com x_3. [nao verificado] |
| Quantas das 165 zeram, três casos escolhidos e impacto da comp. 12 | [nao verificado] |

Os REDs te#187 e te#177 correspondem aos casos de origem da O49. `app/docs/BACKLOG.md:1513`

### 4. Cuidados obrigatórios do brief

- Preservar a invariante HE/intra ajustando trabalhado e base da HE conjuntamente com a indenização. `app/ponto/motor_calculo_v2.py:2018-2056,3093-3094`
- Garantir coerência do desconto com o noturno e os segmentos consumidos pelo cálculo. A projeção de x_2 precisa dessa conferência antes de servir como DIFF conclusivo. `app/ponto/motor_calculo_v2.py:2087-2123,1114-1125` · `app/ponto/calculador/alimentacao.py:37-79`
- Excluir SDF e competências exportadas do ato de escrita, com reversão capturada antes do recálculo. `app/docs/LEIS.md:81,144` · `CLAUDE.md:189-192`

**PROIBIDO:** nenhum conflito impeditivo identificado no aval, considerando as correções acima e seu escopo literal. `CLAUDE.md:29-32,119,162-174,189-192`

**DECISÃO:** seguir para construção. A aprovação do pouso permanece condicionada ao PRONTO da fatia. `CLAUDE.md:162-174` [nao verificado]

## 21/12 11:19 · sessao 5638acabb877 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: lacuna no casamento nominal, impacto mensal medido | proximo: corrigir o casamento por nome completo e repetir o contraste das 165 | onde: sonda.py (saída):2,6

As referências `sonda.py (saída):N` correspondem à numeração do dado fornecido, começando pelo JSON `esquema` na linha 1.

## 1. Conferência da execução

- A execução terminou com `FIM ok` e zero bytes incidentais suprimidos. `sonda.py (saída):12,13`
- Foram comparadas 654 pessoas na comp. 11 e 603 na comp. 12, com universo idêntico entre as passadas de cada competência. `sonda.py (saída):4,9`

O casamento com o gabarito apresentou o seguinte resultado. `sonda.py (saída):2`

| Situação | Quantidade |
|---|---:|
| Linhas DP da rubrica 243 | 150 |
| Casadas | 0 |
| Raspadas, segundo a execução | 0 |
| Ambíguas | 0 |
| Inexistentes | 150 |
| Cruzamento completo | Não |

O anexo disponível contém nomes mascarados, inclusive na rubrica 243. A causa da falha no casamento da execução original permanece [nao verificado]. `x_1_gabarito_comp11.csv:6`

## 2. Impacto mensal por rubrica

Valores em horas decimais. Fonte mensal declarada em `fechamento.py:648`, `export.py:388` e `export.py:1154`. Totais conferidos pela soma dos valores individuais fornecidos em `sonda.py (saída):3,4,8,9`.

| Comp. | Rubrica | Antes | Depois | Delta |
|---|---|---:|---:|---:|
| 11 | 243 | 2.338,86 | 1.874,28 | −464,58 |
| 11 | HE | 1.563,04 | 1.560,87 | −2,17 |
| 11 | Intrajornada | 2.343,51 | 1.878,93 | −464,58 |
| 12 | 243 | 2.270,95 | 1.828,10 | −442,85 |
| 12 | HE | 428,03 | 428,03 | 0 |
| 12 | Intrajornada | 2.278,55 | 1.835,70 | −442,85 |
| **11 + 12** | **243** | **4.609,81** | **3.702,38** | **−907,43** |
| **11 + 12** | **HE** | **1.991,07** | **1.988,90** | **−2,17** |
| **11 + 12** | **Intrajornada** | **4.622,06** | **3.714,63** | **−907,43** |

Houve alteração mensal em 132 pessoas na comp. 11 e 131 na comp. 12. Nenhuma pessoa teve aumento de HE. Na comp. 11, as reduções de HE ocorreram em col502 (17,41 → 16,41) e col829 (4,67 → 3,50). `sonda.py (saída):3,4,8,9`

## 3. Contraste das 165 pessoas

**A coorte histórica de 165 pessoas ficou sem reconstrução.** O cruzamento nominal falhou integralmente. `sonda.py (saída):2,6`

Para o universo observável de pessoas exclusivamente em escala N, com 243 positiva antes, obtive os seguintes valores. `sonda.py (saída):3,6`

| Resultado | Pessoas | Horas 243 antes | Horas 243 depois |
|---|---:|---:|---:|
| Zeraram | 73 | 257,70 | 0 |
| Permaneceram positivas | 114 | 360,40 | 189,52 |
| **Total de candidatos N** | **187** | **618,10** | **189,52** |

Das 114 remanescentes, 51 tiveram redução parcial e 63 conservaram o saldo. A redução total nos 187 candidatos foi de 428,58 h. `sonda.py (saída):3,6`

### Motivos dos 114 candidatos remanescentes

Contagem por código com saldo intrajornada final positivo. Uma pessoa pode apresentar mais de um motivo. `sonda.py (saída):3,10`

| Código | Motivo | Pessoas |
|---:|---|---:|
| 1 | Pausa batida | 68 |
| 11 | Pausa batida ou curta | 4 |
| 2 | Pendente múltiplos turnos ou sem turno | 28 |
| 6 | Pendente pausa fora da janela | 4 |
| 9 | Pendente ATA | 21 |
| 12 | Pendente duração sem posição na base | 3 |
| 13 | Pendente sem célula do vínculo | 1 |
| 5 | Folga trabalhada | 13 |
| 7 | Sem pausa cadastrada | 1 |

São 70 pessoas distintas com motivo de pausa batida ou curta e 52 com algum dos motivos pendentes acima. A distinção exata entre batida a menor e outras ocorrências de pausa batida, assim como o efeito de SDF, permanece [nao verificado]. `sonda.py (saída):3,10,11`

## 4. Escala MARCADA

| Medida | Comp. 11 | Comp. 12 |
|---|---:|---:|
| Pessoas exclusivamente marcadas | 161 | 170 |
| Pessoas marcadas com alteração mensal | **0** | **0** |
| Dias marcados com período observado | 2.126 | 2.076 |
| Dias marcados alterados | **0** | **0** |

**Zero alteração nos 4.202 dias marcados observados.** A cobertura diária declarada compreende períodos finais observados e partição FT. `sonda.py (saída):4,9,11`

## 5. Lista ao DP

**0 pessoas identificadas, lista incompleta.** As 150 linhas DP da rubrica 243 ficaram sem casamento nominal. Os nomes e as horas correspondentes das pessoas em escala N que receberam 243 pelo DP permanecem [nao verificado]. `sonda.py (saída):2,5`

## 6. Três candidatos a caso-de-origem

Os três zeraram 15 h de 243 e 15 h de intrajornada na comp. 11, mantendo HE em zero. `sonda.py (saída):3,7`

| Pessoa | Dia | Entrada | Saída | Característica observada |
|---|---|---|---|---|
| col154 | 01/11/2026 | 19:03:21 | 02/11 06:56:07 | Pré-assinalado fixo, 60 min |
| col424 | 02/11/2026 | 06:29:13 | 18:28:04 | Pré-assinalado por duração, 60 min |
| col511 | 02/11/2026 | 19:00:32 | 03/11 07:01:40 | Pré-assinalado fixo, 60 min |

Nos três dias exemplificados, a intrajornada no hook era de 60 minutos. O desconto aplicado à pausa e à base da HE foi de 60 minutos, resultando em intrajornada final zero. `sonda.py (saída):7` [nao verificado]

O cadastro integral, as demais batidas brutas e o pertencimento à coorte histórica das 165 permanecem [nao verificado].

## 7. Demonstrativo individual completo, em formato compacto

Cada número de pessoa representa o sufixo de `colNN`. Um valor isolado significa o mesmo valor antes e depois. `a>b` significa antes → depois. Para cada rubrica, as pessoas presentes no respectivo bloco mensal e ausentes da relação abaixo têm 0 → 0. `sonda.py (saída):1,3,8`

### Comp. 11 — rubrica 243

`sonda.py (saída):3`

```text
0.17: 246 920 1044
0.18: 28 1001
0.19: 205
0.2: 384 967
0.21: 572
0.24: 255 1042
0.26: 723
0.29: 726 961
0.3: 1037
0.34: 992 1015
0.36: 885
0.4: 69
0.45: 371
0.46: 941
0.5: 881
0.53: 248
0.56: 516
0.61: 406
0.71: 203
0.75: 51
0.8: 918
0.83: 238
0.84: 87
0.93: 923
0.95: 898
1: 79 116 168 204 239 277 278 373 549 587 592 735 741
   749 784 787 827 935 964 998 1008 1012 1014 1018
   1020 1026 1036
1.02: 165
1.16: 529
1.19: 296
1.2: 878
1.22: 1035
1.28: 909
1.31: 919
1.37: 884
1.47: 89
1.56: 266
1.6: 985
1.79: 282
2: 428 1013 1031 1048
2.36: 256
2.48: 369
3: 29 450 1019
3.8: 826
4: 137 1011 1041
4.1: 82
5: 114 207 348
6: 134 347 389 821 1010
7: 332 1028
7.22: 999
8: 61 141 150 1021
8.32: 252
9: 101 254 978 1017
10: 63 97 159 639 866
11: 294 496 932
12: 335 454 566 989
13: 80 100 170 364 407 948
14: 92 94 115 190 198 276 281 290 300 342 455 456
    473 558 658 750 872 979
15: 49 50 56 70 123 125 131 139 157 166 195 237 249
    251 253 284 351 360 396 398 411 414 523 552 556
    557 570 579 626 668 673 719 737 835 854 887 891
    965 971 982
16: 27 62 78 84 169 173 197 280 341 394 425 464
    475 478 482 551 625 654 747 860 871 956 972 974
20: 129 451
22: 155

1>0: 40 67 98 152 174 193 218 219 224 235 259 272
     362 467 469 472 476 503 618 648 707 820 836
     844 848 852 910 924 940 960 1007
1.19>0.19: 631
1.2>0: 507
1.2>0.2: 908 1046
1.27>0.27: 217
1.49>0.49: 243
1.53>0.53: 857
1.54>0.37: 1024
1.9>0.9: 930
2>0: 151 220 355 438 515 833 838 850 874 902 913 975 1039
2>1: 130 769
2.15>0.95: 712
2.18>1.01: 493
2.22>1.22: 444
2.24>1.24: 877
2.98>1.98: 822
3>0: 247 363 439 564 864 944 953 1000
3>1: 32
3>2: 320 583 599 911
3.02>0.35: 118
3.04>2.04: 788
3.22>0.22: 171
3.44>2.44: 634
3.5>0: 1022
3.5>0.5: 876
4>0: 202 879 947 1038
4>1: 331 521 945 993
4>3: 567
4.5>2.5: 869
4.63>3.63: 841
4.73>0.73: 736
4.8>0.8: 382
5>0: 146 983
5>1: 949
5>2: 446
5>4: 60 1023
5.55>1.55: 334
6>0: 859 925 1002
7>6: 110
7.29>1.29: 962
8>0: 85 365
8>1: 346 622
8>2: 670
8>7: 263
8.22>3.72: 996
9>3: 934
10>0: 610
10>2: 830
10.5>2.33: 829
11>1: 416
12>9: 888
13>0: 969
13>3: 340
13>8: 442
13.53>12.53: 988
14>0: 976
14>1: 399
15>0: 154 424 511 739 952
16>3: 287
17>1: 112
17>5: 922
```

### Comp. 11 — HE

`sonda.py (saída):3`

```text
0.19: 1022  | 0.93: 69    | 2.31: 655
3.12: 924   | 3.63: 950   | 3.79: 564
4.02: 985   | 4.09: 43    | 4.2: 206
5.01: 215   | 5.96: 444 1020
6.65: 569   | 6.67: 174   | 6.79: 522
6.88: 617   | 6.94: 81 819
6.98: 242   | 6.99: 917 1046
7: 1044     | 7.02: 549   | 7.04: 362
7.08: 583   | 7.2: 220    | 7.29: 1036
7.31: 468   | 7.32: 349 990
7.33: 310   | 7.38: 1023  | 7.4: 749
7.76: 967   | 7.91: 1000  | 8.09: 784
8.28: 735   | 8.51: 592   | 8.8: 1063
9.11: 263   | 9.98: 622   | 10.28: 191
10.93: 60   | 11.03: 371  | 11.52: 107
11.63: 618  | 12.29: 903  | 13.17: 631
13.5: 259   | 13.56: 243  | 13.57: 944
13.62: 297  | 13.67: 491  | 13.81: 962
13.83: 415  | 13.85: 235  | 13.89: 217
13.91: 369  | 13.97: 992  | 13.98: 598
13.99: 212  | 14: 600 968
14.03: 814  | 14.04: 727  | 14.07: 911
14.1: 933   | 14.13: 327  | 14.25: 1026
14.35: 390  | 14.41: 825  | 14.42: 577
14.43: 392  | 14.48: 575  | 14.51: 919
14.53: 961  | 14.57: 1001 | 14.59: 1024
14.62: 214  | 14.65: 529  | 14.68: 204
14.8: 205   | 14.85: 476  | 15.11: 826
15.29: 82   | 15.91: 899  | 15.99: 879
16.19: 207  | 16.84: 469  | 17.88: 224
17.99: 200  | 18.33: 789  | 19.05: 87
19.78: 788  | 19.87: 996  | 20.06: 988
20.09: 446  | 20.3: 114   | 20.55: 301
20.6: 89    | 20.61: 648  | 20.7: 278
20.71: 245  | 20.76: 849  | 20.82: 384
21: 218 474 | 21.06: 587 991
21.15: 822  | 21.2: 203   | 21.57: 382
22.13: 865  | 23.2: 922   | 31.74: 346
32.65: 610  | 33.09: 923

4.67>3.5: 829
17.41>16.41: 502
```

### Comp. 11 — intrajornada

Reproduz os valores individuais da 243 acima, com duas exceções. `sonda.py (saída):3`

| Pessoa | Antes | Depois |
|---|---:|---:|
| col709 | 1,65 | 1,65 |
| col868 | 3,00 | 3,00 |

### Comp. 12 — rubrica 243

`sonda.py (saída):8`

```text
0.17: 345 435 444
0.18: 200 1050
0.19: 726 784
0.21: 874
0.22: 109
0.3: 415
0.32: 892
0.34: 600 885
0.36: 283
0.4: 51
0.43: 67 841
0.47: 371
0.48: 43
0.53: 205
0.54: 598
0.56: 1063
0.58: 1099
0.63: 631 898
0.71: 1046
0.78: 406
0.79: 87
0.85: 1042
0.87: 822
0.9: 877
0.99: 238
1: 99 206 369 428 490 838 861 911 968 1013 1055 1075
1.06: 493
1.17: 1024
1.19: 562
1.2: 82 592
1.21: 1070
1.23: 1008
1.25: 282
1.27: 116
1.32: 881
1.53: 1018
1.55: 529
1.67: 879
1.7: 202
1.89: 1035
2: 114 450 532 707 827 919 1052 1093 1094
2.05: 256
2.22: 950
2.6: 985
2.71: 89
2.76: 826
3: 60 254 737 979 986 990 1012
3.81: 634
4: 207 932 1017
4.12: 988
4.24: 869
5: 61 80 134 253 1080 1088 1092
6: 125 455
7: 159 626 1071
8: 556 1068
9: 335 347 451 468
9.95: 137
10: 169 290
11: 29 50 92 94 101 340 414 425 673 872 1066
12: 56 78 396 398 658 891 971 978 1059
13: 27 115 168 280 294 300 341 364 456 478 496
    566 570 639 747 887 948 974 989
13.75: 549
14: 62 84 97 110 139 141 170 173 190 197 198 249
    276 281 351 360 407 464 475 482 551 552 579 654
    668 835 888 972 1019 1041 1048 1054
15: 49 70 100 123 150 157 166 195 237 251 284 342
    394 411 523 557 625 719 750 854 866 871 965
    982 1010 1021 1028
16.04: 252
22: 129 155

1>0: 32 59 63 85 106 130 193 196 204 215 241 303
     310 355 384 452 515 612 648 845 876 899 903
     930 935 1000 1003 1031 1053 1069 1078 1089
     1106 1108 1112
1.19>0.19: 947
1.2>0: 712
1.39>0.39: 1040
1.56>0.56: 217
2>0: 108 392 438 439 446 466 618 735 902 953 1005 1036 1098
2>1: 220 349 908
2.19>1.19: 962
2.21>1.21: 1032
2.27>0.27: 165
2.27>1.27: 243
2.4>0: 376
2.71>1.71: 246
3>0: 171 235 259 416 583 833 834 913 1038 1051
3>1: 55 152 469 521 567 787 1061
3>2: 334 844 995
3.2>0.2: 983
3.51>2.34: 266
3.75>0: 1067
4>0: 76 516 622 934 960
4>1: 218
4>2: 502
4.45>0.95: 999
5>0: 146
5>1: 1044
5>2: 287
5>4: 956
5.21>2.21: 788
6>0: 39
6.19>4.19: 670
6.69>5.69: 382
6.95>0.95: 1057
7>2: 331
8>0: 40
8>5: 346
8>7: 348
8.18>5.51: 118
8.45>0.95: 996
8.59>5.09: 1060
9.33>1.17: 1074
9.33>2.33: 829
10>0: 511 608
10>6: 610
10.87>0.87: 857
11>0: 365
11>1: 830
11.17>1.17: 112
13>0: 739 1002
13>12: 442 454
14>0: 859 952
14>6: 860
14.2>3.2: 922
15>0: 154 424 976
15>2: 399
17>10: 131
20.89>19.89: 263
```

### Comp. 12 — HE

`sonda.py (saída):8`

```text
0.26: 468  | 0.31: 217  | 0.36: 865
0.47: 988  | 0.7: 1060  | 0.81: 69
1.01: 200  | 1.66: 822 879
1.82: 950  | 1.85: 1074 | 2.04: 968
2.09: 469  | 2.29: 1050 | 2.48: 877
2.62: 489  | 2.93: 833  | 3.14: 243
3.95: 43   | 3.98: 307  | 4.04: 849
4.05: 985  | 4.14: 735  | 4.63: 444
5: 1055    | 5.01: 263  | 5.02: 207
5.22: 107  | 5.86: 1053 | 6: 504 1020
6.17: 618  | 6.63: 587  | 6.97: 81
7: 218     | 7.04: 114  | 7.14: 961
7.2: 155   | 7.25: 622 749
7.27: 89   | 7.29: 446  | 7.31: 529
7.34: 204 990 996 1001
7.36: 789  | 7.39: 349  | 7.43: 205
7.44: 1024 | 7.46: 384  | 7.48: 82
7.53: 220  | 7.61: 911  | 7.63: 962
7.92: 131  | 8.01: 903  | 8.04: 1084
8.07: 1047 | 8.09: 358  | 8.12: 826
8.51: 922  | 8.63: 958  | 8.69: 999
8.92: 899  | 9: 857     | 9.17: 221
9.33: 592  | 11.54: 1036
33.38: 923
```

### Comp. 12 — intrajornada

Reproduz os valores individuais da 243 acima, com duas exceções. `sonda.py (saída):8`

| Pessoa | Antes | Depois |
|---|---:|---:|
| col642 | 3,60 | 3,60 |
| col868 | 4,00 | 4,00 |

## 8. Cobertura e pendências

A sonda cobriu a comparação mensal de 654 pessoas na comp. 11 e 603 na comp. 12, com os totais individuais conciliados. Dessas, 266 e 241, respectivamente, apresentam zero nas três rubricas em ambas as passadas. `sonda.py (saída):3,4,8,9`

Ficaram pendentes:

- Reconstrução da coorte histórica das 165 pessoas e suas 369 h.
- Casamento das 150 linhas do DP e identificação da lista de escalas N.
- Confirmação dos três casos-de-origem dentro da coorte histórica.
- Cobertura específica de SDF e noturno.

Essas quatro pendências permanecem [nao verificado], conforme `sonda.py (saída):2,5,6,7,11`.

**Resultado da sonda:** redução de 907,43 h na rubrica 243 nas duas competências, sem aumento individual de HE e com zero alteração nos dias marcados observados. O contraste específico com o DP continua pendente. `sonda.py (saída):2,4,6,9,11`

## 21/12 11:17 · sessao abad7fed4d47 · LOTE-CONHECE-A-IRMA · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 2 | proximo: RED do reuso pela chave exata | onde: app/ponto/registro_batida.py:199

### 1. B1 da l1 — fecha o caso do flip

- A irmã invertida passa para B. O executor reclassifica inclusive sob a trava compartilhada com o flip. (`validacao.py:1224,1245,1389`, `ponto/services/flip_batida.py:22–25`)
- O teste HTTP usa as portas reais, confirma a inversão e exige a preservação do elo original. O teste em memória exige também que a ação de validação jamais seja chamada. (`test_fila_validar_lote.py:525–547,139–189`) [nao verificado]
- Controle com 98 testes verdes, RED com quatro falhas e mutante morto pelas mesmas quatro testemunhas, incluindo a porta HTTP. Os tracebacks individuais estão [nao verificado]. (`x_4_placar.txt:1–3`) [nao verificado]

### 2. Identidade e leitores — conformes

Os cinco critérios de identidade são compartilhados. A eleição da irmã conserva suas condições de elegibilidade. O par projetado já exigia tipos complementares na l1. (`materializacao.py:140–171,250`, anexo `x_8`)

O slot fornece o tipo derivado pelo próprio materializador. Uma irmã com tipo vazio ou igual ao slot passa para B, independentemente de ter sofrido flip. Um par S/S já era recusado pelo escritor do par. A ocorrência desses casos no acervo está [nao verificado]. (`juizes.py:428–435`, `ponto/models.py:29`, `materializacao.py:150,250`)

Proposta, contador, prévia, chat, mensageria e executor recebem a mesma classificação. (`validacao.py:1224,1245,1440`, `views_cobrar.py:306,371,384`, `core/views_ia.py:140`, `api/views_mensageria.py:560`)

### 3. Testes e regressão — conformes [nao verificado]

Nenhuma asserção preexistente afrouxada no delta da l2. O teste de falha da consulta continua exigindo a própria instância da exceção. (`x_8`, `test_fila_validar_lote.py:320–336`) [nao verificado]

A inteira registra **21.170 testes, OK**, 104 skips e 28 falhas esperadas, no SHA solicitado. (`x_5_volta.txt:19–21,30–39`) [nao verificado]

### 4. Bloqueio residual — reúso com tipos complementares no mesmo instante

Contraexemplo estático para a porta real, com os demais requisitos satisfeitos. Irmã S gravada às 13h, volta E declarada às 13h e nenhuma vizinha E nas 12 horas de cada lado.

1. A l2 admite A pela identidade e pelos tipos complementares. (`validacao.py:1385–1391`)
2. A guarda de paridade exclui batidas exatamente no instante do plantio. (`materializacao.py:116–120`)
3. `registrar_batida` devolve a irmã existente pela chave colaborador/instante, mesmo com tipo oposto, antes de julgar a colisão. (`ponto/registro_batida.py:195–201`)
4. O materializador pode transferir o elo à volta. O juiz final aceita o vínculo pela janela temporal, sem exigir igualdade de tipo. (`materializacao.py:1756–1760`, `juizes.py:262–287,812–816`)

A base recusava esse item no lote. A reprodução HTTP desse contraexemplo e sua ocorrência no acervo estão [nao verificado]. A dúvida concreta de integridade bloqueia pelo PRINCIPIO. (`CLAUDE.md:162–167`)

**Dinheiro e exportada:** K6 permanece aplicado antes da escrita e reconferido depois do ato. Impacto monetário efetivo [nao verificado]. (`validacao.py:810–813,876–879`) [nao verificado]

### 5. Saldo e contador

- Fila 1 — classificação paralela do CLI. (`management/commands/validar_classe_a.py:41,127–130`)
- Fila 2 — `_situacao_da_irma` escolhe a primeira por PK sem conferir a instância da pausa. (`materializacao.py:309–320`)

**B2:** o contador de multiplicidade física pode conservar sua regra. Se também mede irmãs únicas liberáveis, precisa incorporar a exigência de tipos complementares da l2. Sua implementação e medida na sombra estão [nao verificado]. (`validacao.py:1385–1389`, `app/docs/BACKLOG.md:2942`)

## 21/12 11:17 · sessao 49067e3229f0 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 0 | proximo: conferir a pontualidade do par inteiro antes do marco pela porta mensal | onde: app/ponto/motor_calculo_v2.py:1338

## 1. Invariante da pausa — conforme

O delta e5c preserva o recorte anterior à recuperação da entrada, inclusive nos gatilhos de 360 e 240 minutos. A base da HE e o cálculo da indenização continuam usando `_e_he`. `motor_calculo_v2.py:3092-3125,3556-3583`.

- Entrada atrasada: `_e_he == e`, portanto o recorte permanece equivalente. `janela_he.py:107-139`.
- Turno sem cauda: a recuperação exclusiva da entrada conserva a base da HE. `motor_calculo_v2.py:2005-2013`.
- Partido: permanece com quatro retornos e seu próprio recorte. `motor_calculo_v2.py:3229-3239`.

Uma pausa inteiramente anterior ao marco será excluída do desconto e do carimbo. Isso preserva a pausa anteriormente descontada, conforme a decisão expressa da conferência x_7, inclusive no caso parcialmente sobreposto de 18:50–19:20. `test_ramo2b_c2h_saida.py:270-293`.

Não identifiquei alteração da pausa fora da classe da entrada recuperada. `motor_calculo_v2.py:1978-1985,3092,3556`.

## 2. As oito expectativas e os seis ERROR — conformes

| Caso | Subtestes | Trabalhado antigo → novo | Pausa preservada | Referência |
|---|---:|---:|---:|---|
| Duas pontas | 1 | 666 → 675 | 60 | `test_janela_he_saida.py:88` |
| Só entrada | 1 | 660 → 669 | 60 | `test_janela_he_saida.py:106` |
| Pausa colada e segmentos | 4 | 780 → 800 | 20 | `test_ramo2b_c2h_saida.py:248,272` |
| Releitura até 00h20 | 1 | 320 → 340 | 0 | `test_ramo2b_c2u_escopo.py:47` |
| Releitura até 07h20 | 1 | 720 → 740 | 20 | `test_ramo2b_c2u_escopo.py:51` |

As contas escritas coincidem com a tabela da conferência. A precedência cronológica da escrita dos comentários [nao verificado].

O mock ganhou exclusivamente o sexto elemento. As asserções permanecem intactas no delta x_8. `test_ramo2b_c2_base_da_he.py:492-543`.

## 3. RED, mutantes e testemunhas — conformes

O RED chama `calcular_periodo` dos dois motores reais, verifica trabalhado, noturno, base, pausa, indenização e HE, além dos segmentos e da releitura. `test_ramo2b_c2u_escopo.py:75-113`.

Segundo o placar fornecido:

- Controle: 325 testes, verde. `x_5_placar.txt:1`. [nao verificado]
- RED: oito falhas, duas do teste limítrofe. `x_5_placar.txt:2`. [nao verificado]
- MUT_360 e MUT_240: ambos mortos pelo teste limítrofe. `x_5_placar.txt:3-4`. [nao verificado]

As três testemunhas estão intactas no delta e5c. `test_o280_bateria_da_lei.py:5491`, `test_he100_dia_sem_previsto.py:370`, `test_ramo2b_turno_que_cruza.py:326`.

## 4. Bloqueante — possível movimento na saída antecipada

O próprio caso alterado do N12 oferece o contraexemplo: escala 19:00–07:00, previsto 660 minutos, batidas 17:30–18:30. `test_o280_bateria_da_lei.py:1171,5058-5063`.

Pela leitura do motor, considerando dia previsto e sem abono:

| Medida em minutos | Base fe01d16da | e5c |
|---|---:|---:|
| Trabalhado | 0 | 60 |
| Fora da janela | 90 | 0 |
| Trabalhado + fora | 90 | 60 |
| Teto da saída antecipada | 570 | 600 |

A diferença nasce porque o trabalhado antigo era limitado a zero, enquanto os minutos fora da janela correspondiam à distância integral até o marco. A recuperação passa a contar os 60 minutos efetivamente compreendidos no par. `motor_calculo_v2.py:3124-3127,1338-1345`; diff x_1.

**A conta indica possível aumento de 30 minutos no desconto de saída antecipada**, campo gravado pelo fechamento e consumido pela exportação. `fechamento.py:1269,1417`; `folha/export.py:464`.

A execução comparativa desse contraexemplo [nao verificado]. O bloqueio decorre da dúvida material sobre dinheiro fora do alcance autorizado, conforme `CLAUDE.md:162-167` e `CORTES.md:766`.

## 5. Demais portões

- Os gatilhos modificados pela e5c estão dentro do `!`. `CORTES.md:755,766`; `motor_calculo_v2.py:3092-3099,3556-3562`.
- A inteira retornou verde, com 21.170 testes, 104 pulados e 28 falhas esperadas. `x_6_volta.txt:19-21`. [nao verificado]
- Alteração efetiva de competência exportada, impacto nominal em produção e Ruff [nao verificado].

O bloqueio acima independe do DIFF das competências 11 e 12. Sua confirmação cabe à sessão pela porta mensal, respeitando o limite de voltas do aval x_4.

## 21/12 11:17 · sessao ccd1ad903484 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: registrar as decisoes de lei e o teto de voltas, guardar os briefs ga4/gb2 | onde: app/docs/LEIS.md:60

## 1. Grupo (a) — PK 72

**DECIDIDO PELA LEI L-002, L-085 e L-110: publicar a PK 72 em 21/11, conforme o juiz do dia | contestavel** (`app/docs/LEIS.md:60,119,138`).

- O par de 88 segundos supera o piso de 60 segundos. O julgamento relatado em x_2 é válido segundo o predicado vigente. (`app/ponto/turnos.py:124-138`)
- A autoridade atribui cada batida ao turno que a reclama. A marca sem reclamante conserva o dia em que aconteceu. (`app/ponto/turnos.py:3027-3036,3105-3114`)
- A célula soberana determina o previsto e os marcos congelados. A atribuição da ocorrência pertence ao juiz do turno. (`app/docs/LEIS.md:71`, `CLAUDE.md:125-133`)
- D3 protege os testes que exprimem a regra. A expectativa civil de C3 deve ser corrigida para cumprir a L-110 e o objetivo explícito da obra. A publicação da PK 72, identificada uma única vez, deve continuar sendo exigida. (`app/docs/CORTES.md:793,931`, `app/escala/tests/test_razao_sobra_fonte.py:151-161` conforme x_1/x_2)

**Teto — ga3 já excedeu o vigente.** DIA-POR-CLASSE estabelece uma volta por fatia, reafirmada pelo MOTOR-14-VOLTA. RESPOSTAS-DA-MANHA concede uma segunda volta especificamente à cl1. A ga3 é a terceira construção do grupo (a). (`app/docs/RELATO.md:1180,1285,1334,1365`, `app/docs/CORTES.md:928,931`)

Pelo APETITE, cabe reduzir ao saldo certificável dentro do teto ou encerrar a fatia com a dívida remanescente. Uma quarta volta exige corte expresso. (`app/docs/CORTES.md:927-928`)

O texto integral de DIA-POR-CLASSE está [nao verificado]. Seu teto está registrado em `app/docs/RELATO.md:1180` e reafirmado em `app/docs/CORTES.md:928`.

## 2. Grupo (b) — classificação das incompatibilidades

| Fixture | Classificação | Correção |
|---|---|---|
| `app/ponto/tests/test_calculador_regras.py:171,187` | FORMA | Entregar o terceiro elemento `d0` nos pares fechado e aberto. Preservar minutos e paridade. |
| `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` | FORMA | Entregar o mapa por identidade dos períodos. Preservar todas as asserções sobre `furo_apurado`. |
| `app/folha/tests/test_porta_do_export.py:502-512` | FORMA | Entregar `dia_da_jornada` para ambos os períodos. A ausência de mapa exercitada pelo teste é a da régua, cujo contador está em `app/ponto/services/dia_pago.py:371-388`. |
| `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` | ASSERCAO | A expectativa exige expressamente a derivação civil. Aplicar a decisão abaixo. |
| `app/ponto/tests/test_feriado_um_juiz.py:916-934` | FORMA | Fornecer `contadores={}`, conforme a forma dos insumos produzidos em `app/ponto/calculador/alimentacao.py:57-82`. |

**DECIDIDO PELA LEI L-001, L-002 e L-110: recusar a atribuição civil do período sem resposta do juiz e declarar cobertura incompleta | contestavel** (`app/docs/LEIS.md:59-60,138`).

Em `test_ramo2b_c2u_export.py:22-34`, substituir a expectativa civil por uma testemunha de cobertura incompleta. Acrescentar o controle com mapa completo e preservar a aferição do teto de HE pelo dia atribuído. (`app/folha/porta_export.py:319-371`)

### Controle de a91a5e5eb

**Cai por inspeção do diff fornecido.** Há três recusas determinísticas nos insumos antigos.

- Pares de dois elementos levantam `ValueError` em `app/ponto/calculador/nucleo.py:115-120` de x_4.
- Períodos sem mapa levantam `RecusaDeProcedencia` em `app/ponto/services/dia_pago.py:112-119` de x_4.
- Insumos sem `contadores` levantam `KeyError` em `app/ponto/calculador/alimentacao.py:441` de x_4.

A chamada da testemunha de HE também propaga a recusa ao `medir`, cuja chamada a `he_acima_do_teto_por_dia` está em `app/folha/porta_export.py:586-591`.

Há um limite adicional a conferir antes da certificação. A recusa da lavratura motor provoca rollback do mensal pelo caminho existente (`app/ponto/services/fechamento.py:1487-1491`). O corte proíbe que dia desconhecido retenha TXT ou derrube mensal (`app/docs/CORTES.md:928`). O efeito real em produção está [nao verificado].

O commit a91a5e5eb consta no `app/docs/RELATO.md:1374`. A execução do controle e a identidade dos bytes desse commit estão [nao verificado]. A cópia fornecida ainda contém as derivações anteriores ao patch (`app/ponto/calculador/nucleo.py:141`, `app/ponto/services/dia_pago.py:132`).

## 3. Rascunhos dos briefs

### ga4 — wt 074844

Base 93dbb0120 com a cura não commitada de x_1. Rascunho condicionado à resolução do teto. (`app/docs/RELATO.md:1334`, `app/docs/CORTES.md:927-928`; HEAD atual [nao verificado])

**ARQUIVOS:**

- `app/escala/utils.py`
- `app/escala/tests/test_razao_sobra_fonte.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

**DECISOES**

- D1. Conservar a cura B1 de x_1, validando as sobras alinhadas e livres pelo mesmo mapa de identidades. (`app/ponto/turnos.py:3027-3036`)
- D2. Corrigir C3 exclusivamente quanto à linha de publicação da PK 72. Exigir sua presença única em 21/11, com a razão correspondente. Preservar os demais selos de C2/C3. (`app/escala/tests/test_razao_sobra_fonte.py:151-161`, x_1)
- D3. Entregar os três mutantes isolados, M_disputa, M_sobra e M_reconc, com as testemunhas de x_2. Catracas somente descem. (`app/docs/CORTES.md:796,931`)
- D4. Certificar pela porta da grade, avulso e lote, e pelos módulos DN de x_3. O DIFF das competências 10–12 pertence à junção. (`app/escala/utils.py:2488`, `app/docs/RELATO.md:1365`)

**leitores:**

- Grade e razões da sobra, `app/escala/utils.py:1028-1058,2234-2235,2488`.
- Cobertura parcial, `app/escala/utils.py:1372-1374,2002-2003`.
- Cartório, `app/ponto/services/cartorio.py:818,1629`.
- Disputa e vigia, `app/chamados/services/disputa_emissao.py:786-812`, `app/ponto/services/vigia_pareador_celula.py:84-113`.

**escritores:**

- Mapa do dia julgado por PK, `app/ponto/turnos.py:3105-3114,3226`.
- Publicação da sobra, `app/escala/utils.py:1904,1983-1986`, com substituição pelo caminho de x_1.

**RED**

- B1, PK 83: publicação única em 21/11 pela porta de produção.
- C3, PK 72: igualdade entre dia julgado e dia publicado, nos dois modos de alimentação. [nao verificado]

Ambos os REDs estão relatados em x_2 (`app/escala/tests/test_razao_sobra_fonte.py:86-125,151-161`). Certificação final [nao verificado].

### gb2 — wt 074846

Base a91a5e5eb, registrada em `app/docs/RELATO.md:1374`. Rascunho para eventual segunda volta, sujeito ao mesmo teto (`app/docs/CORTES.md:928`).

**ARQUIVOS:**

- `app/ponto/tests/test_calculador_regras.py`
- `app/ponto/tests/test_o140_furo_lavrado.py`
- `app/folha/tests/test_porta_do_export.py`
- `app/ponto/tests/test_ramo2b_c2u_export.py`
- `app/ponto/tests/test_feriado_um_juiz.py`
- `app/chamados/tests/test_o66_classe_c_memoria.py`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py`
- `app/ponto/tests/test_ausencia_ata_dispensa.py`
- `app/ponto/tests/test_e4b_c5_sem_banco.py`
- `app/folha/porta_export.py`, se necessária a correção da propagação da recusa pela porta existente.

**DECISOES**

- D1. Corrigir as quatro famílias FORMA da tabela, preservando suas asserções. Corrigir C2U pela decisão de lei acima. (`app/docs/LEIS.md:60,138`)
- D2. Adequar os cinco chamadores à assinatura sem `Batida` de x_4 e alimentar o mock do juiz existente. (`app/chamados/tests/test_o66_classe_c_memoria.py:177`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:185`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:141`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:201`, `app/ponto/tests/test_ausencia_ata_dispensa.py:162`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`)
- D3. Preservar a primeira PK apurável em ordem cronológica como autoridade do piso de adesão, inclusive quando seu dia supera o menor dia do mapa. (`app/ponto/turnos.py:3017,3158-3160,3187,3113`)
- D4. Conferir a recusa pela porta completa. Usar o caminho existente de cobertura não medida com motivo. Eventual falha do mensal deve bloquear a certificação do grupo e ser registrada na junção. (`app/folha/porta_export.py:586-591,623-625`, `app/ponto/services/fechamento.py:1487-1491`, `app/docs/CORTES.md:928`)
- D5. Executar N e NM de x_5, com os cinco mutantes isolados e testemunhas comportamentais. Preservar as baixas das catracas de x_4. (`app/docs/CORTES.md:796,931`)

**leitores:**

- Piso de adesão do cartório, `app/ponto/services/cartorio.py:1437,1749`.
- Alimentação e núcleo, `app/ponto/calculador/alimentacao.py:87-102,518-524`, `app/ponto/calculador/nucleo.py:119-141`.
- Lavratura e testemunhas, `app/ponto/services/dia_pago.py:198,250,262,276`, `app/folha/porta_export.py:108,346`.
- Calendário, `app/colaboradores/services/calendario.py:414`.

**escritores:**

- Dia julgado da batida, `app/ponto/turnos.py:3105-3114`.
- Mapa do período, `app/ponto/motor_calculo_v2.py:3011`.
- Composição e entrega à lavratura, `app/ponto/services/fechamento.py:124,1466,1523`.
- Persistência do DiaPago, `app/ponto/services/dia_pago.py:394-395`.

**RED**

Conservar os REDs de x_4 para período sem dia, recusa sem substituição da lavratura, cobertura incompleta do oráculo e piso do cartório. Acrescentar o RED C2U contra a derivação civil e certificar a cobertura incompleta pela porta. (`app/ponto/tests/test_ramo2b_c2u_export.py:22-34`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:64-103` conforme x_4)

**Perguntas de lei: 0.** A pendência é de autorização para exceder o teto de construção. (`app/docs/CORTES.md:927-928,931`, `CLAUDE.md:193-202`)

## 21/12 10:55 · sessao 97d6bf62199b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: lacuna | proximo: rodar a sonda compactada com os nomes integrais do gabarito | onde: x_2_gabarito_comp11.csv:6

O x_2 fornecido contém nomes raspados. Embuti as linhas da rubrica 243 com as respectivas horas e preservei a exigência de casamento exclusivo pelo nome completo (`x_2_gabarito_comp11.csv:1-6`, `app/colaboradores/models.py:320`).

Com esse literal raspado, o cruzamento das 165 pessoas permanece **[nao verificado]**. A sonda declara essa lacuna e completa as duas competências. Com os nomes integrais no literal, calcula o cruzamento automaticamente.

A medição diária da marcada observa também o resultado posterior à recomposição das HE (`app/ponto/motor_calculo_v2.py:3617`). O contrafactual permanece o do x_1. Execução e volume efetivo na sombra [nao verificado].

Porta `bin/sonda_leitura.sh --sombra <arquivo.py>` (`bin/sonda_leitura.sh:5`).

```python
import inspect
import json
import logging
import textwrap
import traceback
import unicodedata
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from core import regua_cct
from escala.models import CelulaDia
from folha.export import (
    _rubricas_map,
    eventos_do_fechamento_da_competencia,
)
from ponto import motor_calculo_v2 as motor
from ponto.calculador import regras
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso


ANO = 2026
MESES = (11, 12)
AGORA = timezone.now()
LIMITE_BYTES = 110000
NV = "[nao verificado]"

# x_2_gabarito_comp11.csv, exclusivamente rubrica 243.
# Formato: nome completo;horas DP.
# Cada separador | distingue uma linha original.
# Substituir os nomes raspados pelos nomes integrais do x_2.
# Nenhuma matricula ou codigo de empregado participa do casamento.
RECORTE_11 = {
    "g3": """
        [nome];4 | [nome];15 | [nome];16
    """,
    "jsp": """
        [nome];15 | [nome];4 | [nome];10 | [nome];16 |
        [nome];10 | [nome];12 | [nome];15 | [nome];16 |
        [nome];13 | [nome];16 |
        [nome];16 | [nome];15 | [nome];15 | [nome];15 |
        [nome];13 | [nome];9 | [nome] [nome] [nome];15 |
        [nome];8 | [nome];6 | [nome];17 |
        [nome];15 | [nome];16 | [nome];15 | [nome];25 |
        [nome];16 | [nome];6 | [nome];15 | [nome];8 |
        [nome];8 | [nome];15 |
        [nome];25 | [nome];15 | [nome];6 | [nome];10 |
        [nome] SIMIAO [nome];15 | [nome];1 |
        [nome];16 | [nome];13 | [nome];16
    """,
    "ja": """
        [nome];10 | [nome];15 | [nome];15 | [nome];16 |
        [nome];3 | [nome];16 | [nome];14 | [nome];15 |
        [nome];16 | [nome];10 |
        [nome] [nome] DE [nome];16 | [nome];16 |
        [nome];15 | [nome];15 | [nome];15 | [nome];16 |
        [nome];3 | [nome];15 | [nome];18 | [nome];5 |
        [nome];4 | [nome];16 | [nome];15 | [nome];15 |
        [nome];16 | [nome];13 | [nome];13 | [nome];12 |
        [nome];16 | [nome];15 |
        [nome];15 | [nome];14 | [nome];14 | [nome];16 |
        [nome];1 | [nome];14 | [nome];18 |
        [nome] MENDONCA DOS [nome];10 | [nome];7 |
        [nome];16 |
        [nome];14 | [nome];15 | [nome];12 | [nome];16 |
        [nome];16 | [nome];12 | [nome];16 | [nome];16 |
        [nome];15 | [nome];15 |
        [nome];9 | [nome];3 | [nome];16 | [nome];13 |
        [nome];15 | [nome];16 | [nome];10 | [nome];10 |
        [nome];15 | [nome];15 |
        [nome];14 | [nome];15 | [nome];16 | [nome];15 |
        [nome];15 | [nome];16 | [nome] [nome] [nome];16 |
        [nome];16 | [nome];15 | [nome];15 |
        [nome];14 | [nome];10 | [nome];12 |
        [nome] [nome] DOS [nome];16 | [nome];15 |
        [nome];15 | [nome];16 | [nome];13 | [nome];14 |
        [nome];16 |
        [nome];18 | [nome];14 | [nome];16 | [nome];15 |
        [nome];15 | [nome];14 | [nome];16 | [nome];15 |
        [nome];15 | [nome];10 |
        [nome];15 | [nome];9 | [nome];16 | [nome];15 |
        [nome];15 | [nome];15 | [nome];64 | [nome];16 |
        [nome];15 | [nome];15 |
        [nome];7 | [nome];16 | [nome];16 | [nome];15 |
        [nome];15 | [nome];8 | [nome];15 | [nome];14
    """,
}

# Mesmo alcance do x_1.
SDF_FORA = None

EVENTOS_HE = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
)

RUBRICAS = ("243", "HE", "intrajornada")

CAMPOS_PERIODO = (
    "minutos_trabalhados",
    "minutos_base_da_he",
    "minutos_intrajornada_indenizada",
    "intra_descontada",
    "minutos_extra",
    "minutos_extra_50",
    "minutos_extra_100",
    "minutos_extra_100_feriado",
    "minutos_extra_50_noturna",
    "minutos_extra_100_noturna",
    "minutos_noturnos_relogio",
    "minutos_noturnos_legais",
    "minutos_atraso",
    "minutos_saida_antecipada",
    "minutos_fora_janela",
)

mes_atual = None
fase = None

saida_json = []
mapas = {}
codigo_motivo = {}

marcas = defaultdict(set)
motivos = defaultdict(Counter)
saldos = defaultdict(Counter)

# Memoria da sonda. Somente os casos selecionados e as
# alteracoes em dias marcados saem no JSON.
diario = defaultdict(list)
evidencias = defaultdict(list)

projecoes = {}
metadados = {}
observados = set()


def emitir(tipo, **dados):
    saida_json.append({"tipo": tipo, **dados})


def pessoa(cid):
    return f"col{cid}"


def numero(v):
    v = round(float(v), 6)
    return int(v) if v.is_integer() else v


def horas(v):
    return numero(round(float(v), 2))


def normalizar(nome):
    texto = unicodedata.normalize("NFKD", nome.upper())
    texto = "".join(
        c for c in texto if not unicodedata.combining(c)
    )
    return " ".join(texto.split())


def ler_gabarito():
    # app/colaboradores/models.py:319-321
    indice = defaultdict(list)

    for cid, nome, empresa_id in (
        Colaborador.objects.values_list(
            "pk", "nome", "empresa_id"
        ).iterator()
    ):
        indice[normalizar(nome)].append((cid, empresa_id))

    dp = Counter()
    empresas_dp = defaultdict(set)

    completos = set()
    casados = set()

    linhas = 0
    linhas_casadas = 0
    raspadas = 0
    ambiguas = 0
    inexistentes = 0

    for empresa, texto in RECORTE_11.items():
        for linha in texto.split("|"):
            if not linha.strip():
                continue

            nome, referencia = linha.rsplit(";", 1)
            nome = normalizar(nome)
            valor = horas(referencia.strip().replace(",", "."))

            linhas += 1

            if not nome or "[NOME]" in nome:
                raspadas += 1
                continue

            completos.add(nome)
            candidatos = indice.get(nome, [])

            if not candidatos:
                inexistentes += 1
                continue

            if len(candidatos) != 1:
                ambiguas += 1
                continue

            cid, empresa_id = candidatos[0]
            dp[cid] += valor
            empresas_dp[empresa].add(empresa_id)

            linhas_casadas += 1
            casados.add(nome)

    # Escopo das empresas identificadas pelo casamento nominal.
    escopo = set().union(*empresas_dp.values()) if empresas_dp else set()

    empresas_identificadas = all(
        len(empresas_dp.get(empresa, ())) == 1
        for empresa in RECORTE_11
    )

    completo = (
        linhas > 0
        and linhas_casadas == linhas
        and empresas_identificadas
    )

    emitir(
        "casamento_gabarito_11",
        linhas_243=linhas,
        linhas_casadas=linhas_casadas,
        linhas_nao_casadas=linhas - linhas_casadas,
        linhas_com_nome_raspado=raspadas,
        linhas_nome_ambiguo=ambiguas,
        linhas_nome_inexistente=inexistentes,
        nomes_completos_distintos=len(completos),
        nomes_completos_casados=len(casados),
        nomes_completos_nao_casados=len(completos - casados),
        nomes_distintos_das_linhas_raspadas=NV if raspadas else 0,
        cruzamento_completo=completo,
    )

    return dp, escopo, completo


def minutos(a, z):
    return max(0.0, (z - a).total_seconds() / 60)


def decidir(m, entrada, saida, intervalos, dia, e, s, base):
    # app/ponto/motor_calculo_v2.py:2742-2744
    ec = getattr(m, "_ec", None)

    if ec is None or dia is None:
        return "pendente_sem_vinculo_ou_dia", 0, 0

    te = ec.tipo_escala

    if te.intervalo_indenizavel:
        return "marcada", 0, 0

    if SDF_FORA is not None and te.pk in SDF_FORA:
        return "sdf_fora", 0, 0

    if intervalos:
        return "pausa_batida", 0, 0

    if getattr(m, "_folga_do_par", {}).get(
        motor.localizar(entrada)
    ):
        return "folga_trabalhada", 0, 0

    turnos = [
        t for t in getattr(m, "_turnos_juiz_calc", ())
        if t.data_turno == dia
    ]

    if any(
        intervalos_do_turno(t) or pausas_abaixo_do_piso(t)
        for t in turnos
    ):
        return "pausa_batida_ou_curta", 0, 0

    if len(turnos) != 1:
        return "pendente_multiplos_turnos_ou_sem_turno", 0, 0

    cels = getattr(m, "celulas_alimentadas", None)
    if cels is None:
        return "pendente_sem_carga_celula", 0, 0

    cel = cels.get((ec.colaborador_id, dia))
    if cel is None or cel.escala_geradora_id != ec.pk:
        return "pendente_sem_celula_do_vinculo", 0, 0

    resposta = periodos_do_dia(cel, te)
    pausa = resposta.get("intervalo") or {}

    if pausa.get("fonte") == "batido":
        return "pausa_batida", 0, 0

    if (
        resposta.get("desalinhado")
        or resposta.get("em_aberto")
        or resposta.get("nao_sei")
        or resposta.get("orfas")
        or not resposta.get("entrada")
        or not resposta.get("saida")
    ):
        return "pendente_ata", 0, 0

    def minuto(dt):
        return motor.localizar(dt).replace(second=0, microsecond=0)

    if (
        minuto(resposta["entrada"]) != minuto(entrada)
        or minuto(resposta["saida"]) != minuto(saida)
    ):
        return "pendente_par_divergente", 0, 0

    # app/escala/models.py:1313-1355
    ps = ec.pausas_do_dia(dia, celulas=cels)
    dna = cel.dna or {}

    if ps:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=ps
        )

        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=cels)
        lampadas = montar_lampadas(dia, hi, hf, pausas=ps)

        if not lampadas:
            return "pendente_marcos", 0, 0

        instantes = {
            item["chave"]: motor.localizar(
                datetime.fromisoformat(item["instante"])
            )
            for item in lampadas
        }

        janelas = []
        for chave_a, chave_z in CelulaDia.PARES_PAUSA_DNA:
            if chave_a in instantes and chave_z in instantes:
                janelas.append((
                    instantes[chave_a], instantes[chave_z]
                ))

        if (
            not janelas
            or any(a < e or z > s or z <= a for a, z in janelas)
            or abs(sum(minutos(a, z) for a, z in janelas) - cad) > 0.01
        ):
            return "pendente_pausa_fora_da_janela", 0, 0

        desconto_base = sum(
            minutos(max(a, e), min(z, base))
            for a, z in janelas
        )
        return "pre_assinalado_fixo", cad, desconto_base

    if dna.get("intervalo_livre") is True:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=None
        )

        if not cad:
            return "sem_pausa_cadastrada", 0, 0

        if base != s or cad > minutos(e, s):
            return "pendente_duracao_sem_posicao_na_base", 0, 0

        return "pre_assinalado_duracao", cad, cad

    if dna.get("intervalo_livre") is None:
        return "pendente_dna_sem_modo", 0, 0

    return "sem_pausa_cadastrada", 0, 0


def projetar(
    m, p, entrada, saida, intervalos_brutos, dia,
    e, s, base, duracao, liquido,
):
    intra_antes = p.minutos_intrajornada_indenizada

    motivo, desconto, desconto_base = decidir(
        m, entrada, saida, intervalos_brutos,
        dia, e, s, base,
    )

    if desconto and (
        desconto > liquido or desconto_base > duracao
    ):
        motivo = "pendente_desconto_maior_que_par"
        desconto = desconto_base = 0

    projecoes[id(p)] = (
        p, motivo, intra_antes, desconto, desconto_base
    )

    if desconto:
        # Mesmo ponto de escrita e aritmetica do x_1.
        # app/ponto/motor_calculo_v2.py:3093-3094,3550-3551
        p.minutos_intrajornada_indenizada = 0.0
        p.intra_descontada = float(desconto)
        duracao -= desconto_base
        liquido -= desconto

    return duracao, liquido


def metodo_projetado(cls):
    fonte = textwrap.dedent(
        inspect.getsource(cls.calcular_periodo)
    )

    recorte = (
        "    intervalos = "
        "self._intervalos_na_janela(e, s, intervalos)"
    )
    escrita = "    periodo.minutos_trabalhados = max(0, _liq)"

    if fonte.count(recorte) != 1 or fonte.count(escrita) != 1:
        raise RuntimeError("sitio_de_projecao_divergente")

    fonte = fonte.replace(
        recorte,
        "    intervalos_brutos = tuple(intervalos or ())\n"
        + recorte,
    )

    fonte = fonte.replace(
        escrita,
        "    duracao, _liq = projetar("
        "self, periodo, entrada, saida, intervalos_brutos, "
        "dia_jornada, e, s, _s_he, duracao, _liq)\n"
        + escrita,
    )

    ns = dict(vars(motor))
    ns["projetar"] = projetar

    exec(compile(fonte, "<sonda-intervalo>", "exec"), ns)
    return ns["calcular_periodo"]


fabrica_original = regua_cct.get_motor_cct
particionar_original = regras.particionar_ft


def fabrica_observada(colaborador, competencia, **kwargs):
    te = kwargs.get("tipo_escala")
    marca = getattr(te, "intervalo_indenizavel", None)

    marcas[(mes_atual, fase, colaborador.pk)].add(marca)

    m = fabrica_original(colaborador, competencia, **kwargs)
    calcular_original = m.calcular_mes

    # O resultado retornado ja incorpora o processamento mensal
    # do motor concreto.
    # app/ponto/motor_calculo_v2.py:3211-3256,3602-3680
    def calcular_observado(*args, **kw):
        r = calcular_original(*args, **kw)

        for p in r.periodos + r.periodos_ft:
            if isinstance(m, motor.MotorTurnoPartido):
                fallback = "ramo_partido"
            elif p.turno_aberto:
                fallback = "turno_aberto"
            else:
                fallback = "sem_hook"

            metadados[id(p)] = (p, marca, fallback)

        return r

    m.calcular_mes = calcular_observado
    return m


def particionar_observado(
    colab, resultado, contexto_por_periodo, certa_cache, *,
    competencia=None,
):
    # O mensal chama esta particao depois de compor as fatias.
    # app/ponto/services/fechamento.py:1216-1246
    particao = particionar_original(
        colab, resultado, contexto_por_periodo, certa_cache,
        competencia=competencia,
    )

    if competencia != (ANO, mes_atual):
        return particao

    observados.add((mes_atual, fase, colab.pk))

    certa, feriado, comum = particao

    classificacao = {
        id(p): ("normal",)
        for p in resultado.periodos
    }

    classificacao.update({
        id(p): ("ft_certa",)
        for p in certa
    })

    classificacao.update({
        id(p): ("ft_sem_escala",)
        for p in comum
    })

    classificacao.update({
        id(f.periodo): (
            "ft_feriado",
            f.minutos_noturnos,
            f.minutos_noturnos_legais,
        )
        for f in feriado
    })

    chave = (mes_atual, colab.pk)

    for p in resultado.periodos + resultado.periodos_ft:
        meta = metadados.get(id(p))
        if not meta or meta[0] is not p:
            raise RuntimeError("periodo_sem_identidade_da_fatia")

        _, marca, fallback = meta

        # app/ponto/motor_calculo_v2.py:3011-3012
        dia = resultado.dia_da_jornada[id(p)]

        # Confronto por periodo e dia efetivo da jornada,
        # incluindo classificacao de folga e minutos finais.
        assinatura = (
            p.entrada,
            p.saida,
            classificacao[id(p)],
            tuple(getattr(p, nome) for nome in CAMPOS_PERIODO),
        )

        diario[
            (mes_atual, fase, colab.pk, dia, marca)
        ].append(assinatura)

        if fase != "depois":
            continue

        registro = projecoes.get(id(p))

        if registro and registro[0] is p:
            _, motivo, intra_antes, desconto, desconto_base = registro
        else:
            motivo = "marcada" if marca is True else fallback
            intra_antes = None
            desconto = desconto_base = 0

        motivos[chave][motivo] += 1

        saldo = float(p.minutos_intrajornada_indenizada or 0)
        if saldo > 0:
            saldos[chave][motivo] += saldo

        if desconto:
            evidencias[chave].append({
                "dia": dia,
                "motivo": motivo,
                "entrada": p.entrada,
                "saida": p.saida,
                "intra_no_hook_antes_min": intra_antes,
                "desconto_min": desconto,
                "desconto_base_HE_min": desconto_base,
                "intra_final_min": saldo,
            })

    # As referencias consumidas pertencem ao colaborador deste
    # fechamento. A proxima fatia monta objetos novos.
    projecoes.clear()
    metadados.clear()

    return particao


def apurar(mes):
    # app/ponto/services/fechamento.py:648-674
    return recalcular_fechamento_mes(
        mes,
        ANO,
        somente_leitura=True,
        retornar_objeto=True,
        calcular_devido=True,
        propagar_falha=True,
        agora=AGORA,
    )


def valores(f):
    empresa = f.colaborador.empresa

    if empresa.pk not in mapas:
        mapas[empresa.pk] = _rubricas_map(empresa)

    # app/folha/export.py:388,1154
    rubricas = mapas[empresa.pk]
    eventos = dict(eventos_do_fechamento_da_competencia(f))

    total_243 = 0.0

    for nome, valor in eventos.items():
        rub = rubricas.get(nome)
        codigo = rub.codigo_fopag.lstrip("0") if rub else None

        if codigo == "243":
            total_243 += valor

    linha = [
        horas(total_243),
        horas(sum(eventos.get(k, 0) for k in EVENTOS_HE)),
        horas(f.horas_intra_indenizada),
    ]

    return linha, {
        k: horas(v) for k, v in eventos.items()
    }


def marca_pessoa(mes, cid):
    a = marcas[(mes, "antes", cid)]
    d = marcas[(mes, "depois", cid)]

    if a == d == {True}:
        return "M"

    if a == d == {False}:
        return "N"

    if not (a | d) or a | d == {None}:
        return "?"

    return "X"


def codigo(nome):
    if nome not in codigo_motivo:
        codigo_motivo[nome] = len(codigo_motivo)
    return codigo_motivo[nome]


def motivos_compactos(mes, cid):
    chave = (mes, cid)

    return [
        [
            codigo(nome),
            contagem,
            numero(saldos[chave].get(nome, 0)),
        ]
        for nome, contagem in sorted(motivos[chave].items())
    ]


def assinatura_dia(mes, rodada, cid, dia, marca):
    return sorted(
        diario.get((mes, rodada, cid, dia, marca), ()),
        key=repr,
    )


def verificar_marcadas(mes):
    chaves = {
        (cid, dia)
        for m, _, cid, dia, marca in diario
        if m == mes and marca is True
    }

    alteradas = []

    for cid, dia in sorted(chaves):
        a = assinatura_dia(mes, "antes", cid, dia, True)
        d = assinatura_dia(mes, "depois", cid, dia, True)

        if a != d:
            alteracao = {
                "pessoa": pessoa(cid),
                "dia": dia,
                "antes": a,
                "depois": d,
            }
            alteradas.append(alteracao)

    if alteradas:

[truncado em 20000 de 31882 caracteres]

## 21/12 10:46 · sessao b3f5e31830e7 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: comp 11 com 185 pessoas identificadas, redução de 80,67 h na 243 e 19 pessoas exclusivamente não marcadas zerando a rubrica | comp 12 e cruzamento com DP [nao verificado] | proximo: obter saída integral e x_1 | onde: DADO_RASPADO:1-186

**Referência:** `DADO_RASPADO:N` designa a linha JSON fornecida na mensagem, numerada a partir do registro de col27. A linha 186 está truncada.

## 1. Totais antes e depois

| Rubrica | Comp. 11 antes | Comp. 11 depois | Delta |
|---|---:|---:|---:|
| 243 | 776,46 h | 695,79 h | −80,67 h |
| HE | 407,66 h | 407,66 h | 0 |
| Intrajornada | 776,46 h | 695,79 h | −80,67 h |

Fonte dos totais das 185 pessoas identificadas: DADO_RASPADO:1-185.

A linha truncada apresenta ainda 16 → 3 h de 243 e intrajornada, com HE zero. Sua inclusão elevaria os totais dos registros disponíveis para 792,46 → 698,79 h, redução de 93,67 h. Identidade da pessoa [nao verificado]. DADO_RASPADO:186.

### Por pessoa — comp. 11

Valores em horas decimais. Cada pessoa agrupada possui os mesmos valores nas rubricas indicadas.

| Pessoa(s) | 243 e intrajornada, cada uma | HE antes → depois | Linha do DADO_RASPADO |
|---|---:|---:|---|
| col27, col62, col78, col84, col169, col173, col197, col280 | 16 → 16 | 0 → 0 | 1,23,31,37,98,101,115,181 |
| col28 | 0,18 → 0,18 | 0 → 0 | 2 |
| col29 | 3 → 3 | 0 → 0 | 3 |
| col32 | 3 → 1 | 0 → 0 | 5 |
| col40, col67, col98, col152, col193, col219, col272 | 1 → 0 | 0 → 0 | 10,26,47,88,111,134,176 |
| col43 | 0 → 0 | 4,09 → 4,09 | 12 |
| col49, col50, col56, col70, col123, col125, col131, col139, col157, col166, col195, col237, col249, col251, col253, col284 | 15 → 15 | 0 → 0 | 14,15,19,28,67,68,73,78,91,96,113,146,156,158,160,185 |
| col51 | 0,75 → 0,75 | 0 → 0 | 16 |
| col60 | 5 → 4 | 10,93 → 10,93 | 21 |
| col61, col141, col150 | 8 → 8 | 0 → 0 | 22,79,86 |
| col63, col97, col159 | 10 → 10 | 0 → 0 | 24,46,92 |
| col69 | 0,40 → 0,40 | 0,93 → 0,93 | 27 |
| col79, col116, col168, col239, col277 | 1 → 1 | 0 → 0 | 32,61,97,148,179 |
| col80, col100, col170 | 13 → 13 | 0 → 0 | 33,49,99 |
| col81 | 0 → 0 | 6,94 → 6,94 | 34 |
| col82 | 4,10 → 4,10 | 15,29 → 15,29 | 35 |
| col85 | 8 → 0 | 0 → 0 | 38 |
| col87 | 0,84 → 0,84 | 19,05 → 19,05 | 39 |
| col89 | 1,47 → 1,47 | 20,60 → 20,60 | 40 |
| col92, col94, col115, col190, col198, col276, col281 | 14 → 14 | 0 → 0 | 42,44,60,108,116,178,182 |
| col101, col254 | 9 → 9 | 0 → 0 | 50,161 |
| col107 | 0 → 0 | 11,52 → 11,52 | 52 |
| col110 | 7 → 6 | 0 → 0 | 55 |
| col112 | 17 → 1 | 0 → 0 | 57 |
| col114 | 5 → 5 | 20,30 → 20,30 | 59 |
| col118 | 3,02 → 0,35 | 0 → 0 | 63 |
| col129 | 20 → 20 | 0 → 0 | 71 |
| col130 | 2 → 1 | 0 → 0 | 72 |
| col134 | 6 → 6 | 0 → 0 | 75 |
| col137 | 4 → 4 | 0 → 0 | 77 |
| col146 | 5 → 0 | 0 → 0 | 83 |
| col151 | 2 → 0 | 0 → 0 | 87 |
| col154 | 15 → 0 | 0 → 0 | 89 |
| col155 | 22 → 22 | 0 → 0 | 90 |
| col165 | 1,02 → 1,02 | 0 → 0 | 95 |
| col171 | 3,22 → 0,22 | 0 → 0 | 100 |
| col174 | 1 → 0 | 6,67 → 6,67 | 102 |
| col191 | 0 → 0 | 10,28 → 10,28 | 109 |
| col200 | 0 → 0 | 17,99 → 17,99 | 118 |
| col202 | 4 → 0 | 0 → 0 | 119 |
| col203 | 0,71 → 0,71 | 21,20 → 21,20 | 120 |
| col204 | 1 → 1 | 14,68 → 14,68 | 121 |
| col205 | 0,19 → 0,19 | 14,80 → 14,80 | 122 |
| col206 | 0 → 0 | 4,20 → 4,20 | 123 |
| col207 | 5 → 5 | 16,19 → 16,19 | 124 |
| col212 | 0 → 0 | 13,99 → 13,99 | 128 |
| col214 | 0 → 0 | 14,62 → 14,62 | 129 |
| col215 | 0 → 0 | 5,01 → 5,01 | 130 |
| col217 | 1,27 → 0,27 | 13,89 → 13,89 | 132 |
| col218 | 1 → 0 | 21 → 21 | 133 |
| col220 | 2 → 0 | 7,20 → 7,20 | 135 |
| col224 | 1 → 0 | 17,88 → 17,88 | 138 |
| col235 | 1 → 0 | 13,85 → 13,85 | 144 |
| col238 | 0,83 → 0,83 | 0 → 0 | 147 |
| col242 | 0 → 0 | 6,98 → 6,98 | 150 |
| col243 | 1,49 → 0,49 | 13,56 → 13,56 | 151 |
| col245 | 0 → 0 | 20,71 → 20,71 | 152 |
| col246 | 0,17 → 0,17 | 0 → 0 | 153 |
| col247 | 3 → 0 | 0 → 0 | 154 |
| col248 | 0,53 → 0,53 | 0 → 0 | 155 |
| col252 | 8,32 → 8,32 | 0 → 0 | 159 |
| col255 | 0,24 → 0,24 | 0 → 0 | 162 |
| col256 | 2,36 → 2,36 | 0 → 0 | 163 |
| col259 | 1 → 0 | 13,50 → 13,50 | 166 |
| col263 | 8 → 7 | 9,11 → 9,11 | 168 |
| col266 | 1,56 → 1,56 | 0 → 0 | 170 |
| col278 | 1 → 1 | 20,70 → 20,70 | 180 |
| col282 | 1,79 → 1,79 | 0 → 0 | 183 |

**As outras 72 pessoas têm zero nas três rubricas, antes e depois** (DADO_RASPADO:1-185):

- col30, col33, col37, col38, col39, col42, col44, col53, col55, col59, col66, col75, col76, col83, col90, col93, col95, col99.
- col106, col108, col109, col111, col113, col117, col119, col120, col121, col127, col128, col133, col136, col142, col144, col145, col148, col149.
- col161, col163, col177, col181, col186, col188, col189, col192, col194, col196, col199, col209, col210, col211, col216, col221, col222, col225.
- col226, col227, col231, col234, col236, col241, col250, col257, col258, col262, col265, col267, col268, col269, col270, col271, col274, col283.

**Comp. 12:** valores individuais e totais [nao verificado].

## 2. Escala exclusivamente não marcada

| Indicador | Pessoas |
|---|---:|
| Com `marcas=[false]` | 120 |
| Com 243 positiva antes | 46 |
| Zeraram a 243 | **19** |
| Mantiveram 243 positiva | 27 |
| Já possuíam 243 zero | 74 |

DADO_RASPADO:1-185.

Nesse grupo, a 243 passa de **125,68 para 47,01 h**, redução de 78,67 h. A HE permanece em 382,11 h. DADO_RASPADO:1-185.

Zeraram col40, col67, col85, col98, col146, col151, col152, col154, col174, col193, col202, col218, col219, col220, col224, col235, col247, col259 e col272. DADO_RASPADO:10,26,38,47,83,87,88,89,102,111,119,133,134,135,138,144,154,166,176.

### Motivos das 27 pessoas com saldo

| Motivo registrado | Pessoas | Saldo | Referência |
|---|---|---:|---|
| `pausa_batida` | col28, col69, col87, col89, col118, col165, col171, col203, col205, col217, col238, col243, col246, col248, col256, col266 | 11,59 h | DADO_RASPADO:2,27,39,40,63,95,100,120,122,132,147,151,153,155,163,170 |
| `pausa_batida_ou_curta` e `pausa_batida` | col252 | 8,32 h | DADO_RASPADO:159 |
| Geometria pendente, múltiplos turnos ou ausência de turno | col32, col112, col263, col278 | 10 h | DADO_RASPADO:5,57,168,180 |
| Pausa fora da janela | col204 | 1 h | DADO_RASPADO:121 |
| Geometria pendente e pausa batida | col82 | 4,10 h | DADO_RASPADO:35 |
| `pendente_ata` | col130, col277 | 2 h | DADO_RASPADO:72,179 |
| `pendente_ata` e `folga_trabalhada` | col114 | 5 h | DADO_RASPADO:59 |
| `folga_trabalhada` | col207 | 5 h | DADO_RASPADO:124 |
| **Total** | **27** | **47,01 h** | DADO_RASPADO:1-185 |

A atribuição específica a batida a menor ou SDF permanece [nao verificado].

A pertinência dessas 46 pessoas ao universo das aproximadamente 165 com 243 exclusivamente do nosso lado depende do cruzamento com x_1 [nao verificado].

## 3. Escala marcada

- **0 de 60 pessoas** com `marcas=[true]` tiveram alteração nos totais mensais das três rubricas. DADO_RASPADO:1-185.
- **0 de 750 registros diários explicitamente datados** com motivo `marcada` receberam desconto. DADO_RASPADO:1-185.
- São 819 ocorrências do motivo `marcada` contabilizadas, incluindo 69 sem detalhamento diário. DADO_RASPADO:1-185.
- Duas das quatro pessoas com marcação mista tiveram redução de 1 h em dias classificados como `pre_assinalado_fixo`, col60 em 13/11 e col110 em 31/10. DADO_RASPADO:21,55.

A invariância diária integral, incluindo HE, permanece [nao verificado].

## 4. Lista ao DP

O anexo x_1 e o vínculo entre os nomes completos e os pseudônimos estão indisponíveis no dado recebido. A lista nominal, as horas DP e o cruzamento por nome completo ficam [nao verificado].

## 5. Três candidatos a casos de origem

| Pessoa | Dia | Evidência da sonda | Batidas e cadastro |
|---|---|---|---|
| col154 | 22/10 | `pre_assinalado_fixo`, desconto de 60 min, mês 15 → 0 h | [nao verificado] |
| col85 | 21/10 | `pre_assinalado_duracao`, desconto de 60 min, mês 8 → 0 h | [nao verificado] |
| col112 | 19/11 | `pendente_multiplos_turnos_ou_sem_turno`, 60 min preservados, mês 17 → 1 h | [nao verificado] |

DADO_RASPADO:89,38,57.

Pertencimento das três pessoas às 165 divergências DP [nao verificado].

## 6. Cobertura e lacunas

- **185 pessoas identificadas na comp. 11**, mais um registro truncado sem identificação. DADO_RASPADO:1-186.
- Há divergências entre detalhamento diário e agregado. Col171 apresenta quatro descontos de 60 minutos, porém redução mensal de 3 h. DADO_RASPADO:100. Causa [nao verificado].
- Saída completa da comp. 12, encerramento da execução, cobertura efetiva das aproximadamente 165 divergências e eventual erro de execução [nao verificado].

**Aval B(1) parcial.** Os resultados observados sustentam redução da 243 no trecho disponível. O fechamento do universo e o aval integral permanecem [nao verificado].

## 21/12 10:40 · sessao 7d1cdd71049b · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes, módulos e Ruff | onde: app/ponto/tests/test_ramo2b_c2u_escopo.py:75

**Cura construída nos cinco arquivos autorizados.** A certificação permanece pendente por ausência do Django e do Ruff no ambiente.

### 6 ERROR

Mock corrigido de cinco para seis elementos, preservando todas as asserções. Conferência estática confirmou que essa foi a única alteração no arquivo. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`

### 8 FAIL

As contas foram escritas nos testes antes da alteração das expectativas. Todas coincidem com D4 e com o corte `app/docs/CORTES.md:766`.

Valores em minutos. T = trabalhado, N = noturno de relógio, B = base da HE, P = pausa descontada, I = indenização.

| Teste e referência | Conta pela regra | Antigo → novo | [nao verificado]
|---|---|---|
| Duas pontas — `test_janela_he_saida.py:82` | T = 735−60, N=360, B=660, P=60, I=0, HE=0 | 666 → 675 |
| Só entrada — `test_janela_he_saida.py:103` | T = 729−60, N=360, B=660, P=60, I=0, HE=0 | 660 → 669 |
| Pausa colada 12x36 — `test_ramo2b_c2h_saida.py:247` | T = 820−20, N=420, B=700, P=20, I=40, HE=0 | 780 → 800 |
| Pausa colada Comercial — `test_ramo2b_c2h_saida.py:247` | Mesma conta, HE avulsa=180 e HE na releitura=0 | 780 → 800 |
| Segmentos 12x36 — `test_ramo2b_c2h_saida.py:269` | T=800, N=420, B=700, P=20, I=40, HE=0 | 780 → 800 |
| Segmentos Comercial — `test_ramo2b_c2h_saida.py:269` | T=800, N=420, B=700, P=20, I=40, HE avulsa=180 e releitura=0 | 780 → 800 |
| Releitura 00h20 — `test_ramo2b_c2u_escopo.py:44` | T=340, N=140, B=300, P=0, I=0, HE=0 | 320 → 340 |
| Releitura 07h20 — `test_ramo2b_c2u_escopo.py:44` | T=760−20, N=560, B=700, P=20, I=40, HE=0 | 720 → 740 |

### Cura do motor

O recorte da pausa e seus gatilhos passam a usar a entrada da base da HE, conservando a cauda de saída. As mudanças estão restritas aos dois ramos autorizados. `app/ponto/motor_calculo_v2.py:3092`, `:3099`, `:3556`, `:3562`.

### RED limítrofe

Novo teste em `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`.

| Regime | Entrada no marco | Entrada recuperada | Pausa | HE |
|---|---:|---:|---:|---:|
| 12x36 | 360 | 361 | 0 | 0 |
| Comercial | 240 | 241 | 0 | 0 |

O teste exige também o minuto adicional de noturno, a base preservada e a coerência dos segmentos e da releitura. [nao verificado]

**Mutante D1 para a sessão executar**

```diff
- if (s - _e_he).total_seconds() / 60 > 360:
+ if _liq > 360:

- if (s - _e_he).total_seconds() / 60 > 240:
+ if _liq > 240:
```

Falha esperada com o mutante: desconto indevido dos 20 minutos de pausa, reduzindo o trabalhado para 341 e 221 minutos, respectivamente. Morte efetiva do mutante [nao verificado].

### Verificação

Comando tentado antes e depois da cura:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_ramo2b_c2u_escopo.EscopoDaCaudaTest.test_RED_entrada_recuperada_nao_aciona_gatilho_da_pausa \
  --settings=config.settings_test --noinput
```

Ambas as tentativas terminaram com código 1:

```text
ModuleNotFoundError: No module named 'django.core'
```

- Sintaxe Python dos cinco arquivos e `git diff --check` passaram.
- RED/verde e os sete módulos solicitados [nao verificado]. [nao verificado]
- Ruff indisponível (`No module named ruff`).
- As três testemunhas permanecem intactas, conforme o diff. `test_o280_bateria_da_lei.py:5491`, `test_he100_dia_sem_previsto.py:370`, `test_ramo2b_turno_que_cruza.py:326`.

### Handback

`LEI-AKITA: origem=motor_calculo_v2.py:3092,3556, testemunha=CORTES.md:766, RED=test_ramo2b_c2u_escopo.py:75, quem-mais-le=alimentacao.py:35,42; periodo.py:747; regras.py:394,440; porta_export.py:353, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (GLOSSARIO.md:11)`

HEAD conferido: `efe868a4f92fc0885335db609f0e847554061fd6`.

O diff está na cópia. O commit fica a cargo da sessão, conforme a proibição expressa de `git commit` nas regras do wrapper. [nao verificado]

## 21/12 10:39 · sessao b7bc71791c81 · RESOLVER-F1 · construtor · origem=Code

**RESOLVER-F1, fatia 2/2 — construção entregue na cópia.** Os sete arquivos autorizados foram modificados.

**HEAD:** `323acadc3097cd7c9d423fcc21eed32a49d96352`. A regra expressa do wrapper proíbe o commit pelo construtor.

### Cura

- Ambas as passagens do pareador recebem o histórico com as batidas ensaiadas, preservando as ocorrências exteriores à janela. (`app/escala/utils.py:1458-1468,1622,2074`)
- A ponta faltante é calculada pela duração cadastrada e pela ocorrência casada pela grade. (`app/ponto/services/veredito_celula.py:428-474`)
- O automático conserva sua alimentação anterior. A medição dos flips fica com a sessão. (`app/ponto/services/flip_auto.py:310-327`)
- `dia_perfeito` conserva as exigências de ausência de órfãs, marcos completos e tipos compatíveis. (`app/ponto/services/simular_dia.py:12-24`)

### REDs entregues

| Caso | Resultado exigido pelo teste | Sítio | [nao verificado]
|---|---|---|
| 09/12 | 14:00 S e 15:00 E | `test_veredito_view.py:379` |
| 13/12 | 14:01 E | `test_veredito_view.py:384` |
| Espelhado | 13:40 S | `test_veredito_view.py:391` |
| Histórico exterior | Preservação e exclusão de retratada | `test_veredito_view.py:399` |
| Órfã | Recusa sem alteração das batidas | `test_veredito_view.py:424` |
| Tipo incompatível | Recusa sem alteração das batidas | `test_veredito_view.py:436` |

Os casos positivos conferem identidade das reais, aprovação das novas, julgamento final e idempotência. (`app/ponto/tests/test_veredito_view.py:330-377`)

### Execução e bloqueio

**Comando executado contra a base, antes da cura**

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_veredito_view.VereditoPausaViewTest \
  --settings=config.settings_test
```

Saída, rc 1, em `app/manage.py:11`

```text
ModuleNotFoundError: No module named 'django.core'
```

Os quatro módulos solicitados foram chamados após a cura e encontraram o mesmo bloqueio. RED e GREEN pela porta permanecem [nao verificado].

O diagnóstico isolado das funções reais apresentou os seguintes resultados (`app/ponto/turnos.py:1177`, `app/escala/utils.py:617`, `app/ponto/services/simular_dia.py:12`).

| Caso | Alimentação gravada | Alimentação ensaiada |
|---|---|---|
| 09/12 | Recusa, duas órfãs | Perfeito |
| 13/12 | Recusa, uma órfã | Perfeito |
| Espelhado | Recusa, uma órfã | Perfeito |

A projeção `com_flips` apresentou `AttributeError` por ausência de `colaborador_id` na base e passou após a cura. (`app/ponto/tests/test_flip_auto.py:8`, `app/ponto/services/simular_dia.py:27-35`)

- **AST:** passou nos sete arquivos. [nao verificado]
- **`git diff --check`:** rc 0.
- **Ruff:** indisponível no ambiente, `ruff: command not found`.

### Mutantes para a sessão

Cada alteração abaixo é independente. A morte dos mutantes permanece [nao verificado].

| Sítio | Diff do mutante | Testemunha |
|---|---|---|
| `escala/utils.py:1622` | `- batidas_exibicao=historico_ensaio` → `+ batidas_exibicao=None` | 09/12 e 13/12 |
| `escala/utils.py:2074` | Mesma substituição no parecer final | Conferência do turno candidato, `test_veredito_view.py:366-373` |
| `veredito_celula.py:454` | `- alvo = vb.timestamp ...` → `+ alvo = dt` | 13/12 |
| `veredito_celula.py:451` | `- vb = ocupantes.get(viz_idx)` → `+ vb = min(base, key=lambda b: abs(b.timestamp - abs_mk[viz_idx][1]))` | Espelhado |
| `simular_dia.py:13` | `- or dd.get('orfas')` | Recusa de órfã |
| `simular_dia.py:22-23` | Remover a recusa por tipo incompatível | Recusa de tipo |
| `escala/utils.py:1465-1466` | Substituir a consulta exterior por `historico_ensaio = []` | Conservação do histórico |
| `veredito_celula.py:458` | Substituir `pk=-(idx + 1)` por `pk=-1` | Identidade das duas sintéticas |
| `simular_dia.py:33-35` | Remover os metadados acrescentados ao stand-in | RED de `com_flips` |

### LEI-AKITA

```text
LEI-AKITA: origem=escala/utils.py:1602,1622,2074, testemunha=ponto/turnos.py:1864,3229, RED=test_veredito_view.py:379,384,391,399,424,436 e test_flip_auto.py:8, quem-mais-le=Resolver, fila e cron flip_automatico, calendario, PDF, fechamento, espelho, mapa_divergencia, juizes novos=0, padrao=juiz unico
```

Padrão registrado em `app/docs/GLOSSARIO.md:12`. Medida de sombra, certificação pelo Code e opus final pendentes [nao verificado].

## 21/12 10:33 · sessao 654019bb0922 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: aplicar as correcoes abaixo e abrir somente a e5c | onde: app/docs/CORTES.md:766

### 1. Conferência do aval

- **O ! existe e cobre a volta.** PROMPTS.md:2838 autoriza o motor e CORTES.md:755, item (3), alcança a recuperação da entrada e seus efeitos comprovados sobre a pausa.
- A segunda volta está expressamente autorizada pelo corte Ronald, registrado em PROMPTS.md:4170 e BACKLOG.md:2146.
- Corrigir `RELATO:1` para `app/docs/RELATO.md:3`, onde consta o PAREI das 10:15, respondido às 10:35.

### 2. Contagem dos vermelhos

| Classe | Quantidade | Evidência |
|---|---:|---|
| ERROR de mock | 6 | test_ramo2b_c2_base_da_he.py:492-543 |
| FAIL de entrada | 2 | test_janela_he_saida.py:82-104 |
| FAIL de pausa e segmentos | 4 | test_ramo2b_c2h_saida.py:247-283 |
| FAIL de releitura | 2 | test_ramo2b_c2u_escopo.py:38-58 |
| **Total** | **14** | app/docs/RELATO.md:3 |

### 3. Correção material da autópsia

A expressão «o menor ajuste dos 14 vermelhos está nos testes» precisa respeitar integralmente o item (2) de x_1. Cinco dos oito FAIL receberiam, pela proposta de x_2, expectativas com pausa descontada aumentada de 20 para 30 minutos. Isso contraria a invariante expressa do novo aval. `app/docs/CORTES.md:766`; `app/docs/LEIS.md:138`.

Pela conta que preserva a pausa anterior:

| Caso | Trabalhado | Pausa descontada |
|---|---:|---:|
| Entrada 18h51, duas pontas | 675 | 60 |
| Entrada 18h51, sem cauda | 669 | 60 |
| Pausa colada, 12x36 e Comercial | 800 | 20 |
| Releitura até 00h20 | 340 | 0 |
| Releitura até 07h20 | 740 | 20 |

Contas derivadas das batidas e expectativas em `test_janela_he_saida.py:82-104`, `test_ramo2b_c2h_saida.py:228-283` e `test_ramo2b_c2u_escopo.py:38-58`. Execução na e5c [nao verificado].

**Redação corrigida para o construtor:** se a recuperação da entrada mudar HE **ou pausa descontada**, corrigir o efeito no motor, dentro do mesmo !, preservando também a coerência dos segmentos e da releitura. Os gatilhos limítrofes de 360 e 240 minutos existem. `app/ponto/motor_calculo_v2.py:3053-3093,3509-3549`.

### 4. Testemunhas

As três testemunhas nomeadas em x_1 coincidem com x_2. A presença e integridade das novas fixtures na e5b [nao verificado]. A cópia disponível contém a geometria anterior e ainda usa cinco retornos em `_janela_do_par`. `app/ponto/motor_calculo_v2.py:1950-1973`.

### 5. Portão

Mantidos o DIFF das competências 11 e 12 antes do opus, a emenda da L-097 no pouso, o rito completo e a intangibilidade das exportadas. `app/docs/CORTES.md:755,766`; `CLAUDE.md:159-176`.

Resultado da inteira, mutantes, impacto efetivo por rubrica, col200 em produção e contagem da lista da competência 12 [nao verificado].

**Aval verde com as correções acima.** Uma única e5c. Se voltar vermelha, aplica-se a opção (b), conforme `app/docs/PROMPTS.md:4170`.

## 21/12 10:25 · sessao 2c7ef77cad94 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir o contrafactual na sombra antes do construtor | onde: app/ponto/motor_calculo_v2.py:925

## 1. Onde entra a regra

A main ainda ignora expressamente `TipoEscala.intervalo_indenizavel`. O corte da E3 que deixou a flag sem leitor financeiro está documentado no próprio motor. `app/ponto/motor_calculo_v2.py:913-948`

| Etapa | Sítio atual |
|---|---|
| Cadastro da marca | `app/escala/models.py:107` |
| Leitura da pausa cadastrada | `app/ponto/juiz_batida.py:136-188` |
| Juiz entrega minutos, fonte, pausas batidas e marca | `app/ponto/juiz_batida.py:374-440` |
| Mínimo de intervalo devido | `app/ponto/motor_calculo_v2.py:2058-2084` |
| Apuração da indenização, família 12x36 | `app/ponto/motor_calculo_v2.py:3068-3094` |
| Apuração da indenização, família comercial | `app/ponto/motor_calculo_v2.py:3530-3551` |
| Apuração dos gaps do turno partido | `app/ponto/motor_calculo_v2.py:3253-3297` |
| Proteção contra duplicação HE/intra | `app/ponto/motor_calculo_v2.py:2018-2056` |
| Soma mensal | `app/ponto/motor_calculo_v2.py:384-391` |
| Escrita mensal | `app/ponto/services/fechamento.py:1271` |
| Evento exportável de intrajornada e resolução da rubrica | `app/folha/export.py:462,1154-1161` |

### Sítio único proposto

Em `MotorBase`, junto de `_intra_minima`, concentrar a decisão financeira sobre os minutos de pausa cadastrada sem batida. Os dois ramos contínuos consomem essa decisão antes de escrever o trabalhado, a base da HE e a indenização. `app/ponto/motor_calculo_v2.py:2058,3080-3094,3533-3551`

| Pausa | Marca | Resposta |
|---|---|---|
| Cadastrada, sem batida completa | True | Apuração vigente |
| Cadastrada, sem batida completa | False | Descontar o cadastrado, indenização zero |
| Batida a menor | Ambas | Apuração vigente do suprimido |
| Integralmente batida | Ambas | Desconto do intervalo gozado |

Fonte da decisão: `app/docs/BACKLOG.md:1513,2937`, `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:3703`.

Dois cuidados de implementação:

- Usar o vínculo do dia da jornada e a pausa que aquele dia declara, inclusive DNA congelado e overrides. `app/ponto/services/fechamento.py:961-994`, `app/escala/models.py:1313-1355`
- Identificar a existência da pausa batida antes do recorte da janela efetiva. Uma pausa real recortada a zero continua tendo origem batida. `app/ponto/motor_calculo_v2.py:2098-2142,3061-3063`

**Invariante BUG-HE-INTRA-DOBRADA.** Exemplo de turno com 720 minutos brutos e previsto líquido de 660:

| Apuração | Trabalhado | Indenização | Limite HE | HE |
|---|---:|---:|---:|---:|
| Vigente | 720 | 60 | 720 | 0 |
| Pré-assinalado | 660 | 0 | 660 | 0 |
| Apenas zerar a indenização | 720 | 0 | 660 | 60 |

A última linha reproduziria o defeito. A proteção existente devolve ao limite somente a parcela indenizada que o previsto descontou. `app/ponto/motor_calculo_v2.py:2038-2056`

A duração sem horário fixo exige atenção porque o leitor do previsto trabalha pelos marcos do dia. `app/escala/utils.py:2383-2399`

## 2. Sonda de leitura

### Medida disponível

Os números abaixo são os informados no anexo `x_1_aval.txt`, parte B. [nao verificado]

| Indicador — comp. 11 | Valor |
|---|---:|
| Pessoas com 243 apenas no nosso lado, em escala não marcada | 165 |
| Horas correspondentes | 369 h |
| Pessoas com pausa de horário fixo dentro das 165 | 159 |
| Pessoas pagas pelo DP em escala marcada | 116 |
| Pessoas sem diferença apontada | 74 |
| Pessoas pagas pelo DP em escala não marcada | ~24 |

**Lacunas da medida:**

- Quantas das 165 teriam a rubrica zerada. [nao verificado]
- Identidades das aproximadamente 24 da lista ao DP. [nao verificado]
- Identidades dos três casos de origem. [nao verificado]
- Valores individuais e totais da competência 12. [nao verificado]

O dado fornecido não contém essas linhas individuais. A sonda abaixo admite o recorte original raspado como entrada e produz as listas quando ele estiver disponível. [nao verificado]

### Script integral

A porta utilizada deriva o mensal em memória, inclusive em competências guardadas, com `somente_leitura=True` e `calcular_devido=True`. `app/ponto/services/fechamento.py:648-676`

O contrafactual injeta temporariamente uma única decisão financeira nos dois métodos do motor da cópia. Casos com geometria insuficiente ficam identificados como pendentes da projeção. O script foi elaborado por leitura estática e sua execução está [nao verificado].

Execução prevista: `bin/sonda_leitura.sh --sombra <arquivo.py>`. `bin/sonda_leitura.sh:4-5,226-240`

```python
import inspect
import json
import textwrap
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from core import regua_cct
from escala.models import CelulaDia
from folha.export import (
    _rubricas_map,
    eventos_do_fechamento_da_competencia,
)
from ponto import motor_calculo_v2 as motor
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso


ANO = 2026
MESES = (11, 12)

# Preencher com o recorte original do CONTRASTE-COMP11.
# PK -> (marca, horas_243_nosso_lado, horas_243_DP).
# None significa que o anexo individual não foi fornecido.
RECORTE_11 = None

# Identificadores de escalas SDF confirmados no recorte, se disponíveis.
# None mantém a cobertura SDF da projeção como não verificada.
SDF_FORA = None

EVENTOS_HE = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
)
EVENTO_INTRA = "intrajornada_diurna"

AGORA = timezone.now()
mes_atual = None
motivos = defaultdict(Counter)
dias = defaultdict(list)
marcas = defaultdict(set)
mapas = {}


def emitir(tipo, **dados):
    print(json.dumps(
        {"tipo": tipo, **dados},
        ensure_ascii=False,
        default=str,
        sort_keys=True,
    ))


def minutos(a, z):
    return max(0.0, (z - a).total_seconds() / 60)


def registrar(m, dia, motivo, intra_antes, desconto=0):
    cid = getattr(m, "_colab_do_calculo", None)
    motivos[(mes_atual, cid)][motivo] += 1
    dias[(mes_atual, cid)].append({
        "dia": dia,
        "motivo": motivo,
        "intra_antes_min": intra_antes,
        "desconto_min": desconto,
    })


def decidir(m, entrada, saida, intervalos, dia, e, s, base):
    # app/ponto/motor_calculo_v2.py:2742-2744
    # O dia vem do laço mensal e o vínculo vem da fatia.
    ec = getattr(m, "_ec", None)
    if ec is None or dia is None:
        return "pendente_sem_vinculo_ou_dia", 0, 0

    te = ec.tipo_escala
    if te.intervalo_indenizavel:
        return "marcada", 0, 0

    if SDF_FORA is not None and te.pk in SDF_FORA:
        return "sdf_fora", 0, 0

    if intervalos:
        return "pausa_batida", 0, 0

    if getattr(m, "_folga_do_par", {}).get(
        motor.localizar(entrada)
    ):
        return "folga_trabalhada", 0, 0

    # Reutiliza as respostas do juiz que já alimentam o motor.
    turnos = [
        t for t in getattr(m, "_turnos_juiz_calc", ())
        if t.data_turno == dia
    ]

    if any(
        intervalos_do_turno(t) or pausas_abaixo_do_piso(t)
        for t in turnos
    ):
        return "pausa_batida_ou_curta", 0, 0

    if len(turnos) != 1:
        return "pendente_multiplos_turnos_ou_sem_turno", 0, 0

    cels = getattr(m, "celulas_alimentadas", None)
    if cels is None:
        return "pendente_sem_carga_celula", 0, 0

    cel = cels.get((ec.colaborador_id, dia))
    if cel is None or cel.escala_geradora_id != ec.pk:
        return "pendente_sem_celula_do_vinculo", 0, 0

    resposta = periodos_do_dia(cel, te)
    pausa = resposta.get("intervalo") or {}

    if pausa.get("fonte") == "batido":
        return "pausa_batida", 0, 0

    if (
        resposta.get("desalinhado")
        or resposta.get("em_aberto")
        or resposta.get("nao_sei")
        or resposta.get("orfas")
        or not resposta.get("entrada")
        or not resposta.get("saida")
    ):
        return "pendente_ata", 0, 0

    def minuto(dt):
        return motor.localizar(dt).replace(second=0, microsecond=0)

    if (
        minuto(resposta["entrada"]) != minuto(entrada)
        or minuto(resposta["saida"]) != minuto(saida)
    ):
        return "pendente_par_divergente", 0, 0

    # app/escala/models.py:1313-1355
    ps = ec.pausas_do_dia(dia, celulas=cels)
    dna = cel.dna or {}

    if ps:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=ps
        )

        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=cels)
        lampadas = montar_lampadas(dia, hi, hf, pausas=ps)
        if not lampadas:
            return "pendente_marcos", 0, 0

        instantes = {
            item["chave"]: motor.localizar(
                datetime.fromisoformat(item["instante"])
            )
            for item in lampadas
        }

        janelas = []
        for chave_a, chave_z in CelulaDia.PARES_PAUSA_DNA:
            if chave_a in instantes and chave_z in instantes:
                janelas.append((
                    instantes[chave_a], instantes[chave_z]
                ))

        if (
            not janelas
            or any(a < e or z > s or z <= a for a, z in janelas)
            or abs(sum(minutos(a, z) for a, z in janelas) - cad) > 0.01
        ):
            return "pendente_pausa_fora_da_janela", 0, 0

        desconto_base = sum(
            minutos(max(a, e), min(z, base))
            for a, z in janelas
        )
        return "pre_assinalado_fixo", cad, desconto_base

    if dna.get("intervalo_livre") is True:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=None
        )
        if not cad:
            return "sem_pausa_cadastrada", 0, 0

        if base != s or cad > minutos(e, s):
            return "pendente_duracao_sem_posicao_na_base", 0, 0

        return "pre_assinalado_duracao", cad, cad

    if dna.get("intervalo_livre") is None:
        return "pendente_dna_sem_modo", 0, 0

    return "sem_pausa_cadastrada", 0, 0


def projetar(
    m, p, entrada, saida, intervalos_brutos, dia,
    e, s, base, duracao, liquido,
):
    intra_antes = p.minutos_intrajornada_indenizada
    motivo, desconto, desconto_base = decidir(
        m, entrada, saida, intervalos_brutos,
        dia, e, s, base,
    )

    if desconto and (
        desconto > liquido or desconto_base > duracao
    ):
        motivo = "pendente_desconto_maior_que_par"
        desconto = desconto_base = 0

    registrar(m, dia, motivo, intra_antes, desconto)

    if desconto:
        # Desconto e zeramento antes da escrita da base de HE.
        # app/ponto/motor_calculo_v2.py:3093-3094,3550-3551
        p.minutos_intrajornada_indenizada = 0.0
        p.intra_descontada = float(desconto)
        duracao -= desconto_base
        liquido -= desconto

    return duracao, liquido


def metodo_projetado(cls):
    fonte = textwrap.dedent(
        inspect.getsource(cls.calcular_periodo)
    )

    recorte = (
        "    intervalos = "
        "self._intervalos_na_janela(e, s, intervalos)"
    )
    escrita = "    periodo.minutos_trabalhados = max(0, _liq)"

    # Falhar explicitamente se o código da cópia mudar.
    assert fonte.count(recorte) == 1, cls.__name__
    assert fonte.count(escrita) == 1, cls.__name__

    fonte = fonte.replace(
        recorte,
        "    intervalos_brutos = tuple(intervalos or ())\n"
        + recorte,
    )

    fonte = fonte.replace(
        escrita,
        "    duracao, _liq = projetar("
        "self, periodo, entrada, saida, intervalos_brutos, "
        "dia_jornada, e, s, _s_he, duracao, _liq)\n"
        + escrita,
    )

    ns = dict(vars(motor))
    ns["projetar"] = projetar
    exec(compile(fonte, "<sonda-intervalo>", "exec"), ns)
    return ns["calcular_periodo"]


fabrica_original = regua_cct.get_motor_cct


def fabrica_observada(colaborador, competencia, **kwargs):
    te = kwargs.get("tipo_escala")
    marcas[(mes_atual, colaborador.pk)].add(
        getattr(te, "intervalo_indenizavel", None)
    )

    m = fabrica_original(colaborador, competencia, **kwargs)

    if isinstance(m, motor.MotorTurnoPartido):
        motivos[
            (mes_atual, colaborador.pk)
        ]["ramo_partido"] += 1

    return m


def apurar(mes):
    return recalcular_fechamento_mes(
        mes,
        ANO,
        somente_leitura=True,
        retornar_objeto=True,
        calcular_devido=True,
        propagar_falha=True,
        agora=AGORA,
    )


def valores(f):
    empresa = f.colaborador.empresa
    if empresa.pk not in mapas:
        mapas[empresa.pk] = _rubricas_map(empresa)

    rubricas = mapas[empresa.pk]
    eventos = dict(eventos_do_fechamento_da_competencia(f))

    linha = {
        "243": 0.0,
        "HE": round(sum(eventos.get(k, 0) for k in EVENTOS_HE), 2),
        "intrajornada": round(float(f.horas_intra_indenizada), 2),
    }

    for nome, valor in eventos.items():
        rub = rubricas.get(nome)
        codigo = rub.codigo_fopag.lstrip("0") if rub else None

        if codigo == "243":
            linha["243"] += valor

        if nome in EVENTOS_HE or nome in (
            EVENTO_INTRA, "folga_trabalhada_diurna"
        ):
            chave = f"{nome}/{codigo or 'sem_rubrica'}"
            linha[chave] = valor

    return (
        {k: round(v, 2) for k, v in linha.items()},
        {k: round(v, 2) for k, v in eventos.items()},
    )


def medir(mes):
    global mes_atual
    mes_atual = mes

    with patch.object(
        regua_cct, "get_motor_cct", fabrica_observada
    ):
        antes = apurar(mes)

        with ExitStack() as stack:
            for cls in (motor.Motor12x36, motor.MotorComercial):
                stack.enter_context(patch.object(
                    cls, "calcular_periodo", metodo_projetado(cls)
                ))
            depois = apurar(mes)

    resultado = {}
    totais_a = Counter()
    totais_d = Counter()
    marcadas_alteradas = []

    for cid in sorted(set(antes) | set(depois)):
        if cid not in antes or cid not in depois:
            emitir(
                "universo_divergente",
                mes=mes, pessoa=f"col{cid}",
            )
            continue

        a, todos_a = valores(antes[cid])
        d, todos_d = valores(depois[cid])

        delta = {
            k: round(d.get(k, 0) - a.get(k, 0), 2)
            for k in sorted(set(a) | set(d))
        }

        chave = (mes, cid)
        if marcas[chave] == {True} and todos_a != todos_d:
            marcadas_alteradas.append(f"col{cid}")

        totais_a.update(a)
        totais_d.update(d)
        resultado[cid] = (a, d)

        emitir(
            "pessoa",
            mes=mes,
            pessoa=f"col{cid}",
            marcas=list(marcas[chave]),
            antes=a,
            depois=d,
            delta=delta,
            motivos=dict(motivos[chave]),
            dias=dias[chave] if a["243"] or d["243"] else [],
        )

    emitir(
        "total_competencia",
        mes=mes,
        pessoas_comparadas=len(resultado),
        antes=dict(totais_a),
        depois=dict(totais_d),
        marcadas_alteradas=marcadas_alteradas,
    )

    return resultado


def contraste_11(resultado):
    if RECORTE_11 is None:
        emitir(
            "lacuna_contraste_11",
            esperado_coorte=165,
            esperado_dp_nao_marcadas="aprox. 24",
            zeram="[nao verificado]",
            lista_dp="[nao verificado]",
            casos_origem="[nao verificado]",
        )
        return

    coorte = {
        cid for cid, (marca, nosso, dp) in RECORTE_11.items()
        if marca is False and nosso > 0 and dp == 0
    }

    lista_dp = [
        {"pessoa": f"col{cid}", "dp_243_h": dp}
        for cid, (marca, nosso, dp) in RECORTE_11.items()
        if marca is False and dp > 0
    ]

    zeram = []
    sobram = []
    indisponiveis = []

    for cid in sorted(coorte):
        if cid not in resultado:
            indisponiveis.append(f"col{cid}")
            continue

        a, d = resultado[cid]
        detalhe = {
            "pessoa": f"col{cid}",
            "243_antes": a["243"],
            "243_depois": d["243"],
            "HE_antes": a["HE"],
            "HE_depois": d["HE"],
            "motivos": dict(motivos[(11, cid)]),
        }

        if a["243"] <= 0:
            indisponiveis.append(detalhe)
        elif d["243"] == 0:
            zeram.append(detalhe)
        else:
            sobram.append(detalhe)

    # Escolhe os 3 maiores valores zerados, com desempate por ID.
    casos = sorted(
        zeram,
        key=lambda x: (-x["243_antes"], x["pessoa"]),
    )[:3]

    emitir(
        "contraste_11",
        universo_original=len(coorte),
        zeram_na_projecao=len(zeram),
        sobram=sobram,
        indisponiveis=indisponiveis,
        lista_dp=lista_dp,
        casos_origem=casos,
    )


# Mesma fotografia do banco para ambas as passadas.
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ READ ONLY"
        )

    resultados = {mes: medir(mes) for mes in MESES}
    contraste_11(resultados[11])

emitir(
    "cobertura",
    sdf=(
        "[nao verificado]" if SDF_FORA is None
        else sorted(SDF_FORA)
    ),
    noturno="fora da conclusao desta projecao",
    pendencias={
        f"{mes}/col{cid}": dict(contagem)
        for (mes, cid), contagem in motivos.items()
        if any(k.startswith("pendente") for k in contagem)
    },
)
```

A sonda mede valores mensais apurados e mapeados nas rubricas. A emissão efetiva do TXT passa também pelo filtro de situação e pela classificação do export. `app/folha/export.py:802-850`

Os motivos dos resíduos ficam disponíveis por pessoa e dia. Batida curta, marca verdadeira em outra fatia, ausência de cadastro naquele dia e cobertura insuficiente são categorias a conferir. A distribuição real entre elas permanece [nao verificado].

A projeção deixa explícita a lacuna de posicionamento da pausa por duração quando existe cauda do turno. Os leitores de noturno e de segmentos trabalham com janelas temporais. `app/ponto/motor_calculo_v2.py:1950-1973,1089-1143`

## 3. REDs pela regra

| Caso | Entrada | Esperado |
|---|---|---|
| te#187, fixo, False, 13/08 | E06:56, S13:15, S15:57 | HE 0, intra 0 |
| te#187, fixo, False, 18/08 | E06:52, S13:30, S15:50 | HE 0, intra 0 |
| te#177, duração 60, True | Turno integral sem par de pausa | Intra 60 min |
| Duração 60, False | Turno integral sem par de pausa | HE 0, intra 0, desconto 60 min |
| Batida a menor, ambas as flags | 60 cadastrados, 20 batidos | Intra 40 min |
| Cruza meia-noite, False | E19:00 D, S07:00 D+1, pausa 01:00–02:00 | HE 0, intra 0 |
| Cruza meia-noite, True | Mesmo turno | HE 0, intra 60 min |
| Excedente real, False | Jornada de 12h com pausa de 60, saída uma hora além | HE 60 min, intra 0 |

Fontes dos casos: `app/docs/BACKLOG.md:1513`, `app/ponto/tests/test_juiz_batida.py:71-103`, `app/ponto/tests/test_intervalo_universal.py:53-68`, `app/ponto/tests/test_noturno_desconta_intervalo.py:27-61`, `app/ponto/tests/test_he_intra_dobrada.py:77-104`, `app/docs/LEIS.md:80`.

Os REDs financeiros devem passar pelo `get_motor_cct(...).calcular_mes(...)`, com vínculo e célula do dia. Sem esses insumos, o teste pode obter HE zero por ausência de previsto. `app/ponto/tests/test_he_intra_dobrada.py:53-75`

Dois selos existentes precisam acompanhar o corte:

- `test_intervalo_universal.py:60-65` ainda exige 60 minutos indenizados para False.
- `test_e3_metade_intervalo_cadastrado.py:156-179` exige que o motor ignore a flag. Substituir essa expectativa pela regra autorizada, preservando o teste do leitor do cadastro em `:181-200`. [nao verificado]

A execução dos REDs 

[truncado em 20000 de 22823 caracteres]

## 21/12 10:25 · sessao 1b7f111c8bde · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado | proximo: REDs pela porta e medida antes/depois na sombra | onde: app/escala/utils.py:1585

**RESOLVER-F1 — fatia 2/2.** O aval está registrado em `app/docs/PROMPTS.md:4169` e `app/docs/BACKLOG.md:2573`. O censo da NOTURNO mencionado no aval já consta como RESPONDIDA em `app/docs/RELATO.md:3`.

## 1. Sítio da origem

### Caminho da recusa

| Etapa | Sítio |
|---|---|
| POST Resolver dia, opção Trabalhou | `app/templates/ponto/partials/_veredito_dia.html:47`, `app/ponto/urls.py:58` |
| Despachante do ato | `app/ponto/views.py:3611-3625` |
| Ensaio das reais, flips e preenchimentos | `app/ponto/services/veredito_celula.py:388-466` |
| Juiz do ensaio, `grade_dia` e `dia_perfeito` | `app/ponto/services/simular_dia.py:5-23` |
| Montagem da grade | `app/escala/utils.py:2488-2507` |
| **Origem do defeito** | **`app/escala/utils.py:1585-1607`** |

A grade recebe as batidas ensaiadas em `locs_brutas`. Entretanto, `_parear` chama `turnos_do_colab`, que recarrega as batidas apuráveis persistidas. Na cópia, esse julgamento sobre o banco é o equivalente funcional ao turno gravado mencionado no aval. `TurnoMaterializado` é produzido por esse mesmo pareamento. (`app/escala/utils.py:1458,1585-1607`, `app/ponto/turnos.py:1864-1879,3140-3165`, `app/ponto/nucleo.py:40-63`.)

O defeito se completa assim.

- O turno fechado do banco fornece os papéis das batidas ao alinhamento dos marcos. (`app/escala/utils.py:1740-1748,1853-1856`.)
- `_papeis_do_turno` enumera as ocorrências daquele turno. `_match_marcos` marca como consumidas as ocorrências reconhecidas. (`app/escala/utils.py:450-487,628-659`.)
- As batidas acrescentadas pelo ensaio podem ficar sem consumo e aparecer como órfãs na grade. (`app/escala/utils.py:1967-1987`.)
- `dia_perfeito` recusa órfãs, marcos faltantes e tipos incompatíveis. O Resolver então devolve a recusa de dia ambíguo. (`app/ponto/services/simular_dia.py:11-23`, `app/ponto/services/veredito_celula.py:469-471`.)

### Juiz único

A correção deve alimentar o mesmo juiz do turno com as batidas do ensaio. Há uma alimentação em memória existente, `batidas_exibicao`, em `_carregar_dias_das_batidas`. Ela chega ao corpo puro `_turnos_do_colab_puro`. (`app/ponto/turnos.py:3140-3154,1885-1905,3220-3225`.)

As duas chamadas de `_parear` precisam receber essa alimentação, inclusive a que utiliza a ata recém-ensaiada. (`app/escala/utils.py:1605,2031-2053`.)

É necessário conservar o histórico exterior à janela ensaiada, substituir as versões das batidas dentro dela e distinguir as ocorrências sintéticas. Hoje os stand-ins dos flips e preenchimentos possuem uma representação parcial da batida. (`app/ponto/services/simular_dia.py:26-33`, `app/ponto/services/veredito_celula.py:451`, `app/ponto/turnos.py:3151-3154,3186-3191`.)

### Ponta faltante da pausa

A autoridade dos marcos já existe em `_marcos_do_dia`, com DNA da célula e vínculo vigente como fallback. A duração da pausa única já é obtida pela diferença dos marcos absolutos. (`app/ponto/services/veredito_celula.py:23-72,413-419`.)

A ordem atual tenta o template antes do vizinho. Além disso, procura o vizinho por proximidade, sem exigir o papel correto da batida. (`app/ponto/services/veredito_celula.py:443-460`.)

A decisão do aval fica assim, aplicada ao preenchimento existente. [nao verificado]

- Duas pontas ausentes → marcos cadastrados.
- Volta ausente → timestamp da saída real da pausa + duração cadastrada.
- Saída ausente → timestamp da volta real da pausa − duração cadastrada.

O ocupante deve sair do casamento já efetuado pela grade, que conserva as ocorrências concretas do alinhamento. (`app/escala/utils.py:608-614,654,698-699`.) Isso permite cumprir o caso de 13/12 com volta às 14:01, conforme o aval. (`app/docs/BACKLOG.md:2573`.)

## 2. Censo de leitores e escritores

| Consumidor | Efeito da cura |
|---|---|
| `veredito_celula` | Passa a julgar efetivamente os candidatos ensaiados. `app/ponto/services/veredito_celula.py:398-466` |
| `flip_auto.avaliar_fila` | Compartilha `grade_dia`, `dia_perfeito` e `com_flips`. Podem mudar os vereditos antes/depois do flip. `app/ponto/services/flip_auto.py:258-327` |
| Fila humana de flip | Consome `avaliar_fila`, mostra os humanos e conta os automáticos. `app/ponto/views.py:3544-3555` |
| `flip_automatico` | Consome a mesma avaliação. Expande todos os flips aprovados de cada item. `app/ponto/management/commands/flip_automatico.py:21-53` |
| Cron das 07:49 | Executa `flip_automatico --competencia --apply`. Seu alcance de escrita precisa ser medido. `app/config/crons.py:756` |

O cron possui ainda sua tentativa existente `etiquetas_pela_celula`, quando o primeiro julgamento responde humano. A comparação deve alcançar o resultado final de `avaliar_fila`, inclusive essa tentativa. (`app/ponto/services/flip_auto.py:310-327`.)

**Escritores existentes**

- `flip_tipo`, escritor da alteração E/S. (`app/ponto/services/flip_batida.py:1-60`.)
- `registrar_batida`, chamado para materializar cada marca vencedora com aprovação humana e indicação de intervalo. (`app/ponto/services/veredito_celula.py:491-501`.)
- `recompute_turnos`, recomposição de `TurnoMaterializado`. (`app/ponto/nucleo.py:40-63`.)
- Fechamento de perguntas, chamados, veredito da célula e trilha do ato. (`app/ponto/services/veredito_celula.py:211-245,526-537`.)
- Ocorrências do flip automático nos chamados e aviso ao DP. (`app/ponto/management/commands/flip_automatico.py:72-91`.)

O contrato genérico `grade_espelho_janela` também é consumido pelo calendário, PDF, fechamento, espelho e mapa de divergências. A alimentação ensaiada deve ser explícita, preservando o contrato das consultas de fatos reais. (`app/colaboradores/services/calendario.py:442-449`, `app/relatorios/pdf_espelho.py:276-285`, `app/ponto/services/fechamento.py:588-607`, `app/ponto/services/espelho.py:508-513`, `app/ponto/management/commands/mapa_divergencia.py:35-41`.)

## 3. REDs pela porta

**Fixture mínima comum**

Usar `TestCase` com empresa, colaborador, vínculo, escala fixa 06:00–18:00, pausa 14:00–15:00, célula de trabalho com DNA, competência sem tranca e admin autorizado. Escolher um ciclo sintético que seja de trabalho nas duas datas. O ciclo efetivo de col502 é [nao verificado].

A base para a fixture está em `app/ponto/tests/test_veredito_celula.py:19-44`. O padrão do POST com verificação do toast está em `app/ponto/tests/test_veredito_view.py:60-74`.

Antes de cada POST, persistir as batidas reais, recompor o turno e assegurar que existe `TurnoMaterializado` fechado com as bordas externas correspondentes. (`app/ponto/tests/test_nucleo_recompute.py:58-68`.)

| RED | Batidas iniciais | Resultado obrigatório |
|---|---|---|
| col502 — 09/12 | 06:00 E, 18:02 S | 06:00 E, **14:00 S, 15:00 E**, 18:02 S |
| col502 — 13/12 | 06:01 E, 13:01 S, 18:11 S | 06:01 E, 13:01 S, **14:01 E**, 18:11 S |

Casos e resultados determinados pelo aval fornecido e registrados em `app/docs/BACKLOG.md:2573`. Execução dos REDs [nao verificado].

Nos dois testes, chamar individualmente `reverse('ponto:veredito_celula')` com `colab`, `data`, `veredito='trabalhou'`, `motivo` e `HTTP_HX_REQUEST='true'`. [nao verificado]

Asserções obrigatórias.

- Toast de sucesso e veredito humano lavrado. (`app/ponto/views.py:3629-3638`, `app/ponto/services/veredito_celula.py:235-236`.)
- Exatamente duas novas batidas no primeiro caso e uma no segundo.
- Identidade, horário e tipo das reais preservados.
- Novas batidas manuais, aprovadas pelo admin e marcadas como intervalo. (`app/ponto/services/veredito_celula.py:483-501`.)
- Segundo POST idempotente. (`app/ponto/services/veredito_celula.py:351-352`, `app/ponto/tests/test_veredito_celula.py:51-62`.)

Para o segundo RED, afirmar explicitamente a ausência da volta às 15:00. Ambos devem usar a grade e o pareador reais.

## 4. BRIEF do construtor Codex

**OBRA** RESOLVER-F1, fatia 2/2, aval RESOLVER-E-INTERVALO-2112-1025, parte A. (`app/docs/BACKLOG.md:2573`.)

**ARQUIVOS:**

- `app/ponto/services/simular_dia.py:5-33`
- `app/escala/utils.py:1585-1607,2031-2053`
- `app/ponto/turnos.py:1864-1905,3140-3225`
- `app/ponto/services/veredito_celula.py:413-471`
- `app/ponto/services/flip_auto.py:258-327` — alcance do consumidor automático.
- `app/ponto/tests/test_veredito_view.py:60-74` — REDs pela porta.
- `app/ponto/tests/test_flip_auto.py:3-22` — regressão do julgamento automático.

**DECISÕES**

1. Corrigir a alimentação do juiz existente nas duas passagens de `_parear`. (`app/escala/utils.py:1605,2053`.)
2. Reutilizar a geometria de `_turnos_do_colab_puro` com as ocorrências do ensaio identificáveis e ordenadas. Preservar a autoridade do universo apurável. (`app/ponto/turnos.py:1885-1905,2992-3024`.)
3. Completar a ponta faltante a partir da batida real e duração do cadastro. Preservar o preenchimento pelos marcos quando ambas faltarem. (`app/ponto/services/veredito_celula.py:413-460`.)
4. Conservar a exigência de dia perfeito e a recusa honesta de candidato incoerente. (`app/ponto/services/simular_dia.py:11-23`.)
5. Escrever somente pelo despachante e escritores censados acima. (`app/ponto/services/veredito_celula.py:483-537`.)
6. Medir os leitores e o conjunto de flips automáticos antes e depois. O aumento de candidatos automáticos fica fora do corte e em lista, conforme o aval fornecido [nao verificado em execução].

**RED e mutantes**

| Mutante a matar | Prova exigida |
|---|---|
| Repor as batidas do banco no pareamento inicial | RED 09/12 e 13/12 |
| Repor as batidas do banco no parecer final | Conferência da geometria e das ocorrências do candidato vencedor |
| Tentar template antes da ponta real | RED 13/12 exigindo 14:01 |
| Escolher qualquer vizinho próximo | Caso espelhado com saída de pausa faltante e preservação das bordas |
| Aceitar órfãs ou tipos incompatíveis | Caso negativo pela porta, sem escrita |
| Aumentar o conjunto de flips automáticos | Comparação dos pares `(batida_id, tipo_destino)` na sombra |

Os pontos de mutação correspondem a `app/escala/utils.py:1585-1607,2053`, `app/ponto/services/veredito_celula.py:443-471`, `app/ponto/services/simular_dia.py:11-23` e `app/ponto/services/flip_auto.py:310-327`. Efetividade dos mutantes [nao verificado].

**PROIBIDOS do aval**

- Porta, juiz ou escritor novo. (`app/docs/LEIS.md:60,65`.)
- Gravação em lote dos 373 dias.
- Ampliação da escrita do cron.
- Tocar `app/ponto/motor_calculo_v2.py` nesta parte A. O aval libera o motor na parte B. (`app/docs/PROMPTS.md:4169`.)

**PRONTO** — REDs, três voltas de verificador no máximo, medida na sombra, opus final, pouso e conferência dos dois casos pela tela. (`app/docs/BACKLOG.md:2573` e aval fornecido.)

## 5. Medida na sombra

A referência fornecida é de **373 dias, 123 pessoas, competência 12**. A relação individual dos 373 pares `(colaborador, dia)` e o filtro exato da sonda original são [nao verificado]. A contagem está registrada em `app/docs/PROMPTS.md:4169`.

A proposta abaixo mede o próprio ensaio do despachante, interceptando os escritores exclusivamente no processo da sonda. Os pontos de interceptação correspondem a `app/ponto/services/veredito_celula.py:371-374,483-501`. A dispensa da trava física permite a leitura pela credencial `leitor`, preservando as consultas de negócio. (`app/chamados/services/trava_do_colaborador.py:92-116`, `bin/sonda_leitura.sh:142,178-179`.)

**Sonda Python proposta, não executada** [nao verificado].

```python
from collections import Counter
from datetime import datetime
from unittest.mock import patch
import json

from django.utils import timezone
from chamados.models import PerguntaDisputa
from chamados.services import trava_do_colaborador as trava
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import contexto_calendario
from ponto.janelas import janela_atual, janela_fechamento
from ponto.services import simular_dia, veredito_celula as vc
from ponto.services.flip_auto import avaliar_fila

AGORA = timezone.make_aware(datetime(2026, 12, 21, 10, 25))

# Preencher com as chaves da coorte original quando disponíveis.
ALVO = None
ORIGEM = {(502, "2026-12-09"), (502, "2026-12-13")}
PARTE = (63, "2026-12-01")


def emitir(**dados):
    print(json.dumps(dados, default=str, ensure_ascii=False))


class FimDoEnsaio(BaseException):
    pass


def sondar(colab, dia):
    plano, grades = [], []
    grade_original = simular_dia.grade_dia

    def grade(*args, **kwargs):
        marcos, dd = grade_original(*args, **kwargs)
        grades.append({
            "orfas": dd.get("orfas"),
            "faltantes": [
                m for m, c in zip(marcos, dd.get("celulas", []))
                if c and c.get("missing")
            ],
        })
        return marcos, dd

    def flip(batida, **kwargs):
        tipo = "S" if batida.tipo == "E" else "E"
        plano.append(("flip", batida.pk, tipo))
        return True, ""

    def materializar(colab, ts, tipo, origem, **kwargs):
        plano.append(("nova", timezone.localtime(ts).isoformat(),
                      tipo, kwargs.get("is_intervalo")))
        return object(), None

    def terminar(*args, **kwargs):
        raise FimDoEnsaio()

    with (
        patch.object(timezone, "now", return_value=AGORA),
        patch.object(PerguntaDisputa, "trava_do_colaborador"),
        patch.object(trava, "exigir_colaboradores_travados"),
        patch.object(simular_dia, "grade_dia", side_effect=grade),
        patch("ponto.services.flip_batida.flip_tipo", side_effect=flip),
        patch("ponto.registro_batida.registrar_batida",
              side_effect=materializar),
        patch("ponto.nucleo.recompute_turnos", side_effect=terminar),
    ):
        try:
            r = vc.veredito_celula(
                colaborador=colab, data=dia,
                veredito="trabalhou", autor=None,
                motivo="sonda de leitura",
            )
        except FimDoEnsaio:
            return {"resolve_ensaio": True, "plano": plano,
                    "grades": grades}
        return {"resolve_ensaio": False, "erros": r["erros"],
                "grades": grades}


coorte = set()

for c in Colaborador.objects.select_related("empresa").iterator():
    ctx = contexto_calendario(
        c, {"modo": "competencia", "mes": "12", "ano": "2026"},
        agora=AGORA,
    )
    for d in ctx["dias"]:
        dia = d["data"]
        chave = (c.pk, dia.isoformat())
        bs = sorted(d["batidas"], key=lambda b: b.timestamp)
        _, _, pausas = vc._marcos_do_dia(c, dia)
        forma = "".join(b.tipo for b in bs)

        # Recorte exploratório das figuras de origem.
        candidato = (
            d["resolver_dia_oferecido"] is True
            and bool(pausas)
            and forma in ("ES", "ESS", "EES")
        )
        pertence = candidato if ALVO is None else chave in ALVO
        if pertence:
            coorte.add(chave)

        if pertence or chave in ORIGEM or chave == PARTE:
            emitir(
                classe="resolver", col=c.pk, dia=dia,
                coorte=pertence, botao=d["resolver_dia_oferecido"],
                batidas=[(timezone.localtime(b.timestamp), b.tipo)
                         for b in bs],
                pausas=pausas, resultado=sondar(c, dia),
            )

emitir(classe="censo", dias=len(coorte),
       pessoas=len({cid for cid, _ in coorte}))

# Mesma janela que flip_automatico --competencia.
hoje = timezone.localdate(AGORA)
empresas = list(Empresa.objects.filter(ativa=True))
ini = min(janela_atual(hoje, e)[0] for e in empresas)
ini12 = min(janela_fechamento(12, 2026, e)[0] for e in empresas)

for classe, inicio in (("cron", ini), ("varredura_comp12", ini12)):
    itens, placar = avaliar_fila(
        (hoje - inicio).days + 1, agora=AGORA
    )
    propostas = Counter()
    for it in itens:
        if it["veredito"] == "auto":
            for bid, tipo in it["flips"] or [(it["bid"], it["para"])]:
                propostas[(bid, tipo)] += 1
                emitir(classe=classe, col=it["cid"],
                       dia=it["dia"], bid=bid, tipo=tipo,
                       motivo=it["motivo"])
    emitir(classe=classe, placar=dict(placar),
           pares_distintos=len(propostas),
           tentativas=sum(propostas.values()))
```

O recorte exploratório usa a própria oferta da tela e as figuras de duas ou três batidas. A janela por competência e as batidas apresentadas vêm de `app/colaboradores/services/calendario.py:293-316,437-440,852,899-901`. A correspondência desse filtro com os 373 dias originais precisa ser conferida [nao verificado].

**Roteiro de execução futura**

1. Usar a mesma restauração da sombra, o mesmo relógio e a mesma lista de pessoas/dias para as duas árvores. `SONDA_ARVORE` permite mudar o código mantendo o banco de leitura. (`bin/sonda_leitura.sh:227-240`.)
2. Executar `bin/sonda_leitura.sh --sombra <sonda.py>` na base e na candidata.
3. Conferir a coorte original de 373/123. Se divergir, publicar o alcance encontrado e obter as chaves da sonda original.
4. Cruzar cada par antes/depois, contabilizar os que passam a resolver e listar os restantes por motivo, com órfãs e marcos faltantes.
5. Comparar os conjuntos e multiplicidades de `(bid, tipo)` automáticos, inclusive substituições de candidatos com contagem total igual. O command expande todos os flips do item. (`app/ponto/management/commands/flip_automatico.py:38-50`.)
6. Publicar os novos candidatos automáticos em lista. A aceitação final pelo escritor depende também de suas guardas de competência e retratação, cuja execução permanece [nao verificado]. (`app/ponto/services/flip_batida.py:29-46`.)

| Medida | Antes | Depois |
|---|---:|---:|
| Dias da coorte fornecida | 373 | [nao verificado] |
| Pessoas da coorte | 123 | [nao verificado] |
| Dias que passam a resolver | — | [nao verificado] |
| Dias restantes e motivos | [nao verificado] | [nao verificado] |
| Flips automáticos adicionais | — | [nao verificado] |

Nesta leitura, nenhum comando de sombra foi executado. O próprio wrapper escreve seus arquivos auxiliares de credencial e trilha. (`bin/sonda_leitura.sh:51-52,126-136,246-249`.)

## 6. MEDIDA À PARTE — pausa batida longe do cadastro

**80 dias, 16 pessoas**, incluindo col63 em 01/12, com quatro batidas em ordem e Resolver recusado, conforme o dado fornecido. (`app/docs/PROMPTS.md:4169`.)

A **L-032 responde quando a pausa está dentro do envelope de 90 minutos**, mesmo deslocada do horário cadastrado. Ela determina seu reconhecimento como intervalo. (`app/docs/LEIS.md:82`.)

Existe também o tratamento **PAUSA-DESLOCADA**, no juiz `parear_turnos`, para pausas fora do horário, mediante distância das bordas, volta em até três horas e saída posterior que comprova continuidade. (`app/ponto/turnos.py:1464-1487`.) O teste F7d exemplifica uma pausa real às 14:40–15:10 com cadastro de 12:00–13:00. (`app/ponto/tests/test_o280_bateria_da_lei.py:3815-3848`.)

A porta humana que deve aceitar o dia reconhecido como completo é o próprio **Resolver dia → Trabalhou**, pela ramificação que aceita a grade perfeita sem acrescentar batidas. (`app/ponto/services/veredito_celula.py:398-407`.)

Se existir pergunta viva de horário, a F1A permite validá-la reutilizando uma batida apurável existente. Essa porta encerra a pendência correspondente. (`app/ponto/services/veredito_celula.py:268-316`, `app/chamados/services/materializacao.py:1565-1581`.)

**Lacuna específica de col63:** faltam os quatro horários, DNA, papéis do turno, sobras e perguntas vivas. A porta que efetivamente consegue resolver esse caso e seu enquadramento no envelope da L-032 são [nao verificado]. A leitura dos 80 dias deve conferir esses dados antes de concluir se há falha no reconhecimento da pausa deslocada ou pendência de outra natureza, conforme a L-099. (`app/docs/LEIS.md:124`.)

A medida fica na parte A como investigação de leitura, conforme `app/docs/PROMPTS.md:4169`. Nenhum arquivo foi criado, editado ou apagado.

## 21/12 10:22 · sessao 6d1dff39e9f5 · - · - · origem=Ronald (tmux)

- A sonda deve usar `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True, propagar_falha=True, agora=...)`. Essa porta deriva o mensal com o motor e mantém a leitura nas competências guardadas. `app/ponto/services/fechamento.py:648-676`.
- A comparação deve usar `eventos_do_fechamento_da_competencia` e `_rubricas_map`, pois a correspondência intrajornada → 243 pode variar por empresa. `app/folha/export.py:388-397`, `:453-462`, `:1154-1161`.
- A base de HE precisa sofrer o mesmo desconto preassinalado simultaneamente ao zeramento da indenização. Alterar somente a indenização recoloca o intervalo no excedente. `app/ponto/motor_calculo_v2.py:2018-2056`, `:3080-3094`, `:3533-3551`.
- O ensaio pode injetar a mesma política temporariamente nos dois métodos de cálculo por período das famílias contínuas, usando `patch.object` e deixando as contas posteriores originais. Os casos ambíguos precisam constar como pendentes da projeção. [nao verificado]
- O wrapper seleciona a sombra, executa Python no schema `juliani` sob a role leitora e aceita uma árvore alternativa de código. `bin/sonda_leitura.sh:64-94`, `:226-240`.
- Os IDs das 165 pessoas, das aproximadamente 24 pagas pelo DP e seus valores individuais estão ausentes do dado fornecido. A proporção que zerará e os três casos individuais permanecem [nao verificado].

_6165 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
