# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 00:10** · publicado em **22/12/2026 00:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 00:10 · sessao f8d68256c4a3 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar a revisao C13 | onde: app/ponto/services/par_relampago_na_lista.py:305

## Porta migrada

Revisão de par relâmpago, incluindo oferta, POST, trilha e relavra da restauração.

- Manter, ratificar e restaurar continuam disponíveis após o TXT. Os três fechos são consultados pela composição existente, inclusive nas empresas de origem e atual. `app/ponto/services/par_relampago_na_lista.py:327`
- A restauração relavra a célula e o mensal da pessoa dentro do atomic. Uma recusa posterior ao save desfaz o ato. `app/ponto/services/fechamento.py:2394`, `app/ponto/services/par_relampago_na_lista.py:529`
- O controle do detector automático permanece por K6. `app/ponto/services/par_relampago_na_lista.py:251`

## Portas pendentes por D15

| Porta | Selo que exige passagem em período trancado |
|---|---|
| Central, inclusive aceite avulso de folga | `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68` |
| Vínculo | `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:252` |
| Cobrança humana | `app/chamados/tests/test_cobrar_dia.py:45` |
| Aprovação de justificativa | `app/ponto/tests/test_justificativa_caracterizacao.py:90` |
| Saída retroativa | `app/ponto/tests/test_materializar_saida_caracterizacao.py:120` |

D9 e D10 preservados. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:479`

## RED e verificação

- Caso de origem e controles da t6 preservados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:139`, `:368`, `:453`
- Em memória, o recálculo contra a base retornou somente agosto, falhando na asserção que exige julho e agosto. A versão alterada passou. `app/ponto/tests/test_revisar_par_relampago.py:989`
- 120 testes sem banco passaram nos dois recortes executados. [nao verificado]
- A execução ampliada encontrou ausência de `django.db` em `app/ponto/tests/test_juiz_unico_eventos.py:468`.
- Os 13 mutantes abaixo produziram falhas de asserção em ensaios locais em memória. Certificação RED-CERTO pelo Code, suíte integrada e aprovação do opus [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/par_relampago_na_lista.py:305, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_revisar_par_relampago.py:338, quem-mais-le=app/escala/services/cadastro_realidade.py:416 e app/ponto/registro_batida.py:419, juizes novos=0, padrao=Single Writer Principle

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_competencia_lavrada \
  escala.tests.test_foto_folga_continua \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco \
  ponto.tests.test_revisar_par_relampago \
  ponto.tests.test_juiz_unico_eventos \
  ponto.tests.test_feriado_um_juiz \
  ponto.tests.test_lavrar_estoque_par_relampago \
  ponto.tests.test_par_relampago_v3
```

## Mutantes novos

### M46 — Retirar a autorização da oferta

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:338`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -396,5 +396,5 @@
         trilha = trilhas.get(sinal.get('trilha_pk'))
         verbos, rotulo, dia = verbos_do_sinal(colab, empresa_fato, sinal, marcas, sinal['data_ref'], trilha,
-                                              agora=agora, ato_humano=True)
+                                              agora=agora, ato_humano=False)
         if verbos is not None:
             # PAR-C7-RESPOSTAS-2611: (1) o fecho publica o destino Pauta DP; (2) sem dia vivo, o dia mostrado e o
```

### M47 — Retirar a autorização do POST

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:338`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -453,5 +453,5 @@
         trilha = trilhas_do_cron().filter(pk=item['trilha_pk'], objeto_id=item['batida_pks'][0]).first()
     verbos, rotulo, dia = verbos_do_sinal(colab, empresa_fato, item, batidas, dia_lavrado, trilha,
-                                          agora=agora, ato_humano=True)
+                                          agora=agora, ato_humano=False)
     if not verbos or verbo not in verbos:
         return rotulo or ENTREGUE, None
```

### M48 — Ignorar os três fechos

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:360`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -338,5 +338,5 @@
         for comp in dict.fromkeys(competencias):
             motivo = motivo_que_barra_ato_humano(colab, dia, lavrada=comp)
-            if motivo:
+            if False:
                 return motivo
         return ''
```

### M49 — Retirar a proteção da empresa de origem

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -323,5 +323,5 @@
         return None, erro, None
     eh_historico = item['ramo'] == 'historica'
-    empresas = (colab.empresa,) if colab.empresa_id == empresa_fato.pk else (empresa_fato, colab.empresa)
+    empresas = (colab.empresa,)

     def impedimento(dia, *, ate=None, lavrada=None):
@@ -334,5 +334,5 @@
         competencias = [(empresa.pk, comp) for empresa in empresas
                         for comp in competencias_do_intervalo(dia, ate if ate is not None else dia, empresa)]
-        if lavrada is not None:
+        if False:
             competencias.insert(0, (lavrada[0], tuple(lavrada[1])))
         for comp in dict.fromkeys(competencias):
```

### M50 — Ignorar o fecho no recorte da restauração

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:407`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -362,5 +362,5 @@
     ini, fim = janela_recompute_batida(min(dias), max(dias))
     veto = impedimento(ini, ate=fim)
-    if veto:
+    if False:
         return [VERBO_RATIFICAR], veto, dia
     return [VERBO_RATIFICAR, VERBO_RESTAURAR], '', dia
```

### M51 — Perder o encaminhamento à Pauta DP

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:915`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -402,3 +402,3 @@
             yield dict(sinal, verbos=verbos, rotulo=rotulo, dia=dia if dia is not None else sinal['data_ref'],
                        dia_lavrado=dia is None,
-                       encaminhamento=DESTINO_PAUTA_DP if not verbos and rotulo != COMPETENCIA_MUDOU else None)
+                       encaminhamento=DESTINO_PAUTA_DP if rotulo == ENTREGUE else None)
```

### M52 — Pular o mensal da competência entregue

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2403,5 +2403,5 @@
     for dia in dias:
         competencia = competencia_do_fato(atual, dia)
-        if competencia in feitas:
+        if competencia in feitas or competencia_exportada(empresas, dia):
             continue
         feitas.add(competencia)
```

### M53 — Conservar a célula anterior à restauração

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:257`, `:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2399,5 +2399,5 @@
         if competencia_exportada(empresas, dia):
             from ponto.services.cartorio import julgar_celula
-            julgar_celula(atual, dia, apply_=True, forcar=True, ato_humano=True)
+            pass
     feitas = set()
     for dia in dias:
```

### M54 — Retirar o retrato da competência entregue

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2407,6 +2407,5 @@
         feitas.add(competencia)
         if competencia_exportada(empresas, dia):
-            recalcular_por_evento(atual, dia, motivo='Batida restaurada após revisão da retratação do cron.',
-                                  ato_humano=True, no_atomic_do_ato=True)
+            recalcular_fechamento_mes(*competencia, colaborador_ids=[atual.pk], propagar_falha=True)
         else:
             recalcular_fechamento_mes(*competencia, colaborador_ids=[atual.pk], propagar_falha=True)
```

### M55 — Retirar a reconferência do recorte efetivo

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:211`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2393,5 +2393,5 @@
             comp = competencias_do_intervalo(dia, dia, empresa)[0]
             veto = motivo_que_barra_ato_humano(atual, dia, lavrada=(empresa.pk, comp))
-            if veto:
+            if False:
                 from ponto.services.par_relampago_na_lista import RevisaoBarrada
                 raise RevisaoBarrada(veto)
```

### M56 — Retirar o rollback da restauração recusada

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:211`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -528,5 +528,4 @@
                          empresas_da_revisao={empresa_fato.pk, colab.empresa_id}, dias_do_fato=(dia_turno,))
     except RevisaoBarrada as erro:
-        transaction.set_rollback(True)
         return False, str(erro)
     if not _decisoes().filter(modelo='Batida', acao=RESTAURAR, objeto_id=batida.pk,
```

### M57 — Ignorar a competência lavrada na composição

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2014,5 +2014,5 @@
     from folha.export import competencia_fechada_para_celula

-    if lavrada is None:
+    if True:
         mes, ano = competencia_do_fato(colaborador, dia)
         empresa_id = colaborador.empresa_id
```

### M58 — Retirar a proteção da empresa atual

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -323,5 +323,5 @@
         return None, erro, None
     eh_historico = item['ramo'] == 'historica'
-    empresas = (colab.empresa,) if colab.empresa_id == empresa_fato.pk else (empresa_fato, colab.empresa)
+    empresas = (empresa_fato,)

     def impedimento(dia, *, ate=None, lavrada=None):
```

**Pendências de certificação:** suíte integrada, caso de origem, sombra dos 959 dias, mutantes pelo Code e opus final [nao verificado]. [nao verificado]

## 22/12 00:05 · sessao 003d2dfc81fb · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: injetar DIV e ENTRA e executar a sonda | onde: app/folha/export.py:845

## 1. Rubrica 8792

A 8792 sai efetivamente no TXT quando configurada como `falta_diurna`. O registro 10 contém a quantidade de dias e os registros 11 discriminam as datas. A autoridade é a ausência aprovada cujo tipo desconta, conforme o catálogo vigente. `app/folha/export.py:169`, `app/folha/export.py:215`, `app/folha/export.py:845`.

Há uma diferença de universo importante. A x_1 percorre os fechamentos mensais, enquanto o emissor aplica também `ENTRA` e o filtro de status. `x_1_sonda_contraste.py:79`, `app/folha/export.py:799`, `app/folha/export.py:824`.

## 2. Unidades

| Rubrica | TXT | Holerite |
|---|---|---|
| 0025 | Horas decimais, com redução noturna ou hora cheia conforme a régua | [nao verificado] |
| 0150 | Horas decimais, HE 50% | [nao verificado] |
| 0200 | Horas decimais, HE 100%, feriado e folga trabalhada conforme mapeamento | [nao verificado] |
| 0243 | Horas decimais de intervalo indenizado | [nao verificado] |
| 8069 | Horas decimais de atraso e saída antecipada | [nao verificado] |
| 8792 | Dias | [nao verificado] |
| 0284, 0251, 0286 | Dependente do cadastro da rubrica | [nao verificado] |

Fontes das unidades e eventos: `app/folha/export.py:34`, `app/folha/export.py:400`, `app/folha/export.py:451`, `app/folha/pdf_export.py:34`, `app/ponto/motor_calculo_v2.py:1111`.

O formato de x_8 contém somente a referência numérica mensal. A unidade e o período efetivamente utilizados pelo DP estão [nao verificado].

## 3. Causas a investigar

| Rubrica | Regra e evidência disponível |
|---|---|
| 25 | Pausa descontada do noturno, redução e prorrogação conforme L-035 e L-036. O caso 868 tem excesso localizado de 1,0781 h em 16/11, sujeito à confirmação da lavratura atual. `app/docs/LEIS.md:85`, `app/docs/LEIS.md:86`, `x_saida_sonda.jsonl:29` |
| 150 | Excedente de jornada e autorização de HE. Zero divergências no agregado fornecido. `app/docs/LEIS.md:117`, `x_2_agregado.txt:3` |
| 200 | Folga trabalhada, feriado, segunda faixa de HE e decisão administrativa. A composição individual está [nao verificado]. `app/folha/export.py:455`, `app/docs/LEIS.md:120`, `app/ponto/calculador/regras.py:888` |
| 243 | Pausa efetivamente batida, cadastro do intervalo e tolerância de 10 min. Os candidatos G03 de x_7 perderam a condição de defeito pelo aval posterior. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949` |
| 8069 | Cobrança indevida da pausa nos dias confirmados de x_5. Atrasos reais exigem confronto dos marcos externos com as batidas e aplicação do teto de pontualidade. `app/docs/BACKLOG.md:1774`, `app/docs/LEIS.md:113`, `app/ponto/calculador/regras.py:177` |
| 8792 | Falta decidida pelo DP. Há também uma condição verificável pela L-089, quando a data descontada pertence a uma folga efetivamente cadastrada. `app/folha/export.py:169`, `app/docs/LEIS.md:89`, `app/docs/LEIS.md:123` |
| 284, 251, 286 | Dez pares exclusivamente no Domínio. O lançamento avulso é a causa informada no enunciado. `x_2_agregado.txt:8`, `x_2_agregado.txt:9`, `x_2_agregado.txt:10` |

O universo esperado de x_2 é **292 DIV**, **142 iguais** e **15 registros sem correspondência**, considerando todas as rubricas. Os registros `SEM_PAR` carecem de identificador individual. `x_2_agregado.txt:2` a `x_2_agregado.txt:14`.

## 4. Conteúdo de `r.md`

Entrego o conteúdo abaixo para preservar a restrição de somente leitura. A fatia usa índice de zero a `n-1`. O resíduo é calculado sempre como Hasner menos Domínio. A sonda conserva todos os pares recebidos, inclusive os que estiverem fora de `ENTRA`.

A execução em PROD, o tempo de 60 segundos e a cobertura da lavratura atual estão [nao verificado]. A carga histórica do pareador pode exigir a divisão em fatias. `app/ponto/turnos.py:3140`.

```python
DIV_TXT = """__DIV__"""
ENTRA = set()
FATIA = (0, 1)

import json
import re
from collections import Counter, defaultdict
from datetime import date, datetime, time
from decimal import Decimal

from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    _feriado_no_mensal,
    _rubricas_map,
    datas_no_periodo,
    eventos_do_fechamento_da_competencia,
    janela_competencia,
    montar_linha_10,
    partes_da_linha,
)
from folha.pdf_export import _fmt
from ponto.calculador.regras import (
    do_dia,
    noturnas_do_dia,
    pontualidade_do_dia,
)
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.janela_he import marco_de_saida, marco_no_dia
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.models import DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import TOLERANCIA_INTRA_MIN
from ponto.services.cxr_na_lista import cxr_lavrado
from ponto.turnos import (
    CargaDaJanela,
    ausencias_vigentes,
    batidas_apuraveis,
    intervalos_do_turno,
    janela_com_pad,
    pausas_abaixo_do_piso,
)

ANO, MES, COMP = 2026, 11, "202611"
RUBRICAS = {25, 150, 200, 243, 8069, 8792, 284, 251, 286}
AVULSAS = {284, 251, 286}
TIPOS = {"dif", "so_dominio", "so_hasner"}

ZERO = Decimal("0")
EPS = Decimal("0.01")
N60 = Decimal("60")
NV = "[nao verificado]"

LEIS = {
    25: "L-035,L-036,L-087 app/docs/LEIS.md:85,86,121",
    150: "L-097 app/docs/LEIS.md:117",
    200: "L-086,L-097 app/docs/LEIS.md:120,117",
    243: "L-031 app/docs/LEIS.md:79,80",
    8069: "L-084,L-093 app/docs/LEIS.md:118,113",
    8792: "L-039,L-088,L-089 app/docs/LEIS.md:89,122,123",
}

EVENTOS_TXT = {
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
    "falta_diurna",
}

# Somente parte 1 do x_5, dias confirmados.
# id, data, atraso lancado, antecipada lancada, excesso em minutos.
# x_5_diferencas_conhecidas_8069.md:28-84
# app/docs/BACKLOG.md:1774
X5_TXT = """
87 25/10 23.94 0 4.66
87 27/10 0 68.71 58.33
87 30/10 0 60.62 60.62
87 31/10 0 63.85 63.85
87 09/11 0 33.31 33.31
87 15/11 0 12.82 4.74
255 25/10 28.02 0 0.19
255 31/10 40.58 0 10.05
282 18/11 14.71 0 2.37
327 10/11 0 55.01 6.58
327 15/11 50.40 0 50.40
522 21/10 0 14.91 13.96
522 22/10 0 14.94 14.94
522 24/10 0 14.89 14.89
522 25/10 0 14.93 7.71
522 26/10 0 14.93 14.93
522 27/10 0 14.93 14.93
522 28/10 0 14.93 14.93
522 29/10 0 14.93 14.93
522 31/10 0 14.94 14.94
522 01/11 0 14.93 14.93
522 02/11 0 14.93 14.93
522 03/11 0 14.93 14.70
522 05/11 0 14.87 14.87
522 07/11 0 14.84 14.84
522 08/11 0 14.89 12.93
522 09/11 0 14.93 10.02
522 10/11 0 8.98 8.98
522 11/11 0 14.93 14.93
522 12/11 0 14.90 11.53
522 14/11 0 14.31 14.31
522 16/11 0 14.94 14.71
522 17/11 0 14.91 12.69
522 18/11 0 14.94 12.87
522 19/11 0 14.92 14.92
819 23/10 66.41 0 0.93
865 22/10 17.24 0 15.91
865 19/11 14.76 0 14.76
885 28/10 139.60 0 4.49
885 29/10 24.13 0 1.62
885 06/11 22.89 0 1.97
885 16/11 28.32 0 5.62
885 17/11 23.70 0 4.32
885 18/11 21.59 49.39 0.67
932 23/10 42.69 0 42.69
932 25/10 79.14 0 60.00
933 21/10 54.31 0 54.31
933 22/10 59.53 0 58.06
933 04/11 58.45 0 58.45
933 06/11 96.46 0 11.64
933 08/11 44.07 0 0.81
933 11/11 57.51 0 57.51
933 12/11 48.67 0 48.67
933 17/11 51.69 0 4.97
933 19/11 60.05 0 60.00
933 20/11 53.53 0 3.18
934 03/11 17.16 0 6.74
"""


def D(valor):
    return Decimal(str(valor or 0))


def numero(valor):
    if valor is None:
        return NV
    return format(D(valor), ".6f").rstrip("0").rstrip(".") or "0"


def q(valor):
    return json.dumps(valor, ensure_ascii=False, separators=(",", ":"))


def seguro(valor):
    # Somente campos enumerados/codigos; nunca texto livre de cadastro.
    texto = str(valor or "")
    return texto if re.fullmatch(r"[a-zA-Z0-9_?.|=-]{1,64}", texto) else NV


def emitir(tipo, **campos):
    print(tipo, " ".join(
        f"{chave}={valor}" for chave, valor in campos.items()
    ))


def ler_x5():
    dados = {}
    for linha in X5_TXT.strip().splitlines():
        cid, dia_mes, atraso, antecipada, excesso = linha.split()
        dia, mes = map(int, dia_mes.split("/"))
        dados[int(cid), date(ANO, mes, dia)] = (
            D(atraso), D(antecipada), D(excesso),
        )
    return dados


X5 = ler_x5()


def ler_entrada():
    if DIV_TXT.strip() == "__DIV__":
        raise SystemExit("ERRO DIV nao injetado")

    div, iguais, sem_par = {}, set(), Counter()
    for n, linha in enumerate(DIV_TXT.splitlines(), 1):
        partes = linha.split()
        if not partes:
            continue
        tag = partes[0]
        if tag not in {"DIV", "IGUAL", "SEM_PAR"}:
            continue

        try:
            campos = dict(p.split("=", 1) for p in partes[1:])
            if len(campos) != len(partes) - 1:
                raise ValueError()

            if tag == "SEM_PAR":
                emp = campos["empresa"]
                if emp not in {"ja", "jsp", "g3"}:
                    raise ValueError()
                sem_par[emp] += int(campos["n"])
                continue

            r, cid = int(campos["rubrica"]), int(campos["colab_id"])
            par = (r, cid)
            if r not in RUBRICAS or cid <= 0:
                raise ValueError()
            if par in div or par in iguais:
                raise ValueError()

            if tag == "IGUAL":
                if not Decimal(campos["valor"]).is_finite():
                    raise ValueError()
                iguais.add(par)
                continue

            dom = Decimal(campos["dom"])
            has = Decimal(campos["has"])
            tipo = campos["tipo"]
            if (
                tipo not in TIPOS
                or not dom.is_finite()
                or not has.is_finite()
                or (tipo == "so_hasner" and dom != 0)
                or (tipo == "so_dominio" and has != 0)
            ):
                raise ValueError()

            div[par] = (dom, has, tipo)

        except (KeyError, ValueError, ArithmeticError):
            raise SystemExit(f"ERRO entrada_invalida linha={n}") from None

    if not div and not iguais:
        raise SystemExit("ERRO nenhuma linha DIV ou IGUAL")

    k, n = FATIA
    if not 0 <= k < n:
        raise SystemExit("ERRO FATIA invalida")

    return div, iguais, sem_par


# app/folha/export.py:34,224; app/folha/pdf_export.py:34
# Representacao em memoria, com identificadores ficticios.
def referencia_txt(rubrica, valor):
    linha = montar_linha_10(
        "0", COMP, rubrica.codigo_fopag, rubrica.tipo,
        float(valor), "0",
    )
    partes = partes_da_linha(linha)
    return D(_fmt(partes["valor"], rubrica.tipo).split()[0].replace(",", "."))


# app/folha/export.py:388,419,1154
def eventos(obj, feriado):
    if obj is None:
        return {}
    return {
        ev: D(v) for ev, v in eventos_do_fechamento_da_competencia(
            obj, feriado_no_mensal=feriado,
        ) if v
    }


def eventos_da_rubrica(ev, rubrica, mapa):
    return {
        nome: valor for nome, valor in ev.items()
        if nome in mapa and int(mapa[nome].codigo_fopag) == rubrica
    }


def total_txt(ev, rubrica, mapa):
    return sum((
        referencia_txt(mapa[nome], valor)
        for nome, valor in eventos_da_rubrica(ev, rubrica, mapa).items()
    ), ZERO)


def segundos_min(inicio, fim):
    return D((fim - inicio).total_seconds()) / N60


def local(instante):
    return timezone.localtime(instante)


def minuto_local(instante):
    return local(instante).replace(second=0, microsecond=0, tzinfo=None)


# app/ponto/turnos.py:3295,2992,1848
# app/escala/services/leitor_celula.py:494
# app/ponto/models.py:286
# app/folha/export.py:63,146,169
def carregar(ids):
    colabs = Colaborador._base_manager.select_related("empresa").in_bulk(ids)

    mensais = {}
    for f in FechamentoMensal.objects.filter(
        colaborador_id__in=colabs, ano=ANO, mes=MES,
    ).order_by():
        f.colaborador = colabs[f.colaborador_id]
        mensais[f.colaborador_id] = f

    lavras = defaultdict(dict)
    for l in DiaPago.objects.filter(
        colaborador_id__in=colabs, ano=ANO, mes=MES, versao="motor",
    ).order_by():
        l.colaborador = colabs[l.colaborador_id]
        if l.tipo == DiaPago.TIPO_DIA:
            lavras[l.colaborador_id][l.data] = l

    config = {}
    janelas = defaultdict(list)
    for c in colabs.values():
        emp = c.empresa_id
        if emp not in config:
            config[emp] = (
                _rubricas_map(c.empresa),
                _feriado_no_mensal(MES, ANO, emp),
                janela_competencia(c.empresa, MES, ANO),
            )
        janelas[config[emp][2]].append(c)

    descontam = set(descontam_vigentes())
    lista_cxr = cxr_lavrado()
    contextos = {}

    for (ini, fim), membros in janelas.items():
        cids = [c.pk for c in membros]
        carga = CargaDaJanela(membros, ini, fim)

        pad_ini, pad_fim = janela_com_pad(ini, fim)
        lo = timezone.make_aware(datetime.combine(pad_ini, time.min))
        hi = timezone.make_aware(datetime.combine(pad_fim, time.max))

        batidas = defaultdict(list)
        for b in batidas_apuraveis(None, lo, hi).filter(
            colaborador_id__in=cids,
        ).order_by("colaborador_id", "timestamp", "pk"):
            batidas[b.colaborador_id].append(b)

        ausencias = defaultdict(lambda: defaultdict(list))
        for a in ausencias_vigentes(ini, fim).filter(
            colaborador_id__in=cids, status="aprovada",
        ).order_by("data", "pk"):
            for dia in datas_no_periodo(a, ini, fim):
                ausencias[a.colaborador_id][dia].append(a)

        # app/ponto/models.py:1301,1322
        decisoes = {
            (h.colaborador_id, h.data): h
            for h in DecisaoHE.objects.vigentes().filter(
                colaborador_id__in=cids, data__range=(ini, fim),
            )
        }

        for c in membros:
            cid = c.pk
            mapa, feriado, _ = config[c.empresa_id]
            cels = carga.celulas_de(cid, ini, fim)
            vinculos = carga.vinculos_de(cid)
            grade = grade_da_celula(
                c, ini, fim,
                celulas={d: cel for (_, d), cel in cels.items()},
                escalas=vinculos,
            )

            turnos_dia = defaultdict(list)
            todas = {b.pk: b for b in batidas[cid]}
            for t in carga.turnos(c):
                if ini <= t.data_turno <= fim:
                    turnos_dia[t.data_turno].append(t)
                    todas.update((b.pk, b) for b in t.batidas)

            dias_batidas = carga.dia_das_batidas(c)
            batidas_dia = defaultdict(list)
            for pk, b in todas.items():
                d = dias_batidas.get(pk)
                if d is not None and ini <= d <= fim:
                    batidas_dia[d].append(b)

            cxr = lista_cxr(cid, ini)
            dias = {}
            ev_mes = eventos(mensais.get(cid), feriado)

            for g in grade["dias"]:
                d = g["data"]
                linha = lavras[cid].get(d)
                cel = cels.get((cid, d))
                ec = carga.vinculo(c, d)
                aus = ausencias[cid][d]
                faltas = [a for a in aus if a.tipo in descontam]

                # Reutiliza o mesmo projetor do export.
                # Na comp 11 o feriado ja esta classificado no gravado.
                ev = eventos(linha, True) if feriado else {}
                if faltas:
                    ev["falta_diurna"] = D(len(faltas))
                    if cid in mensais:
                        ev_mes["falta_diurna"] = (
                            ev_mes.get("falta_diurna", ZERO)
                            + D(len(faltas))
                        )

                dias[d] = {
                    "c": c,
                    "d": d,
                    "g": g,
                    "cel": cel,
                    "ec": ec,
                    "linha": linha,
                    "aus": aus,
                    "faltas": faltas,
                    "he": decisoes.get((cid, d)),
                    "cxr": None if cxr is None else d.isoformat() in cxr,
                    "batidas": sorted(
                        batidas_dia[d],
                        key=lambda b: (b.timestamp, b.pk),
                    ),
                    "turnos": turnos_dia[d],
                    "vinculos": {e.pk: e for e in vinculos},
                    "ev": ev,
                }

            contextos[cid] = {
                "dias": dias,
                "mensal": mensais.get(cid),
                "mapa": mapa,
                "ev_mes": ev_mes,
                "janela": (ini, fim),
                "feriado": feriado,
            }

    return colabs, contextos


# app/escala/models.py:1831
# app/ponto/juiz_batida.py:136,225
# app/ponto/turnos.py:485,532
def geometria(x):
    if "geo" in x:
        return x["geo"]

    geo = None
    x["geo"] = None

    cel, ec, g = x["cel"], x["ec"], x["g"]
    linha, bs, ts = x["linha"], x["batidas"], x["turnos"]

    if (
        not cel or not ec or not linha
        or cel.trabalha is not True
        or g["tipo_dia"] != "trabalho"
        or g.get("veredito") != "concorde"
        or g.get("orfas") or g.get("sem_ancora")
        or x["aus"] or x["he"]
        or len(ts) != 1
        or ec.tipo_escala.tipo_ciclo == "intermitente"
        or x["c"].isento_ponto
    ):
        return None

    t = ts[0]
    if t.aberto or not t.entrada or not t.saida:
        return None

    if {b.pk for b in bs} != {b.pk for b in t.batidas}:
        return None

    j = periodos_do_dia(
        cel, ec.tipo_escala, vinculos_por_id=x["vinculos"],
    )
    if j["em_aberto"] or j["desalinhado"] or j["orfas"] or j["nao_sei"]:
        return None

    e, s = local(t.entrada.timestamp), local(t.saida.timestamp)
    if (
        minuto_local(t.entrada.timestamp) != j["entrada"]
        or minuto_local(t.saida.timestamp) != j["saida"]
    ):
        return None

    pausas = [(local(a), local(z)) for a, z in intervalos_do_turno(t)]
    if pausas_abaixo_do_piso(t):
        return None

    # Confere a concordancia entre a ata e os instantes apuraveis.
    pausas_ata = (j["intervalo"] or {}).get("pausas", [])
    if [
        (minuto_local(a), minuto_local(z)) for a, z in pausas
    ] != list(pausas_ata):
        return None

    if len(bs) != 2 + 2 * len(pausas):
        return None

    dna = cel.dna or {}
    m = dna.get("marcos") or {}
    if not m.get("hi") or not m.get("hf"):
        return None

    hi, hf = time.fromisoformat(m["hi"]), time.fromisoformat(m["hf"])
    ps = tuple(
        (time.fromisoformat(m[a]), time.fromisoformat(m[z]))
        for a, z in CelulaDia.PARES_PAUSA_DNA
        if m.get(a) and m.get(z)
    )
    if not ps and dna.get("intervalo_livre") is None:
        return None

    cad, fonte = intervalo_cadastrado(
        ec.tipo_escala, x["d"], cadastro=True,
        pausas=ps if ps else (None if dna.get("intervalo_livre") else ()),
    )

    gozado = sum((segundos_min(a, z) for a, z in pausas), ZERO)
    trabalhado = segundos_min(e, s) - gozado

    # app/ponto/janela_he.py:20,42
    me = marco_no_dia(e, hi, dia=x["d"])
    ms = marco_de_saida(s, hi, hf, e, dia=x["d"])

    geo = {
        "e": e, "s": s, "me": me, "ms": ms,
        "pausas": pausas, "gozado": gozado,
        "cad": D(cad), "fonte_cad": fonte,
        "prev": g["minutos_previstos"],
        "trabalhado": trabalhado,
        "marcos_pausa": ps,
    }
    x["geo"] = geo
    return geo


def fato(classe, causa, devido, impacto, regra):
    return {
        "classe": classe, "causa": causa,
        "devido": devido, "impacto": impacto, "regra": regra,
    }


# app/ponto/calculador/regras.py:66
# app/core/regua_cct.py:396
# x_saida_sonda.jsonl:27-34
def contraprova_868(x, v):
    if (
        x["c"].pk != 868
        or x["d"] != date(2026, 11, 16)
        or abs(v - D(8)) > E

[truncado em 20000 de 37293 caracteres]

## 21/12 23:58 · sessao c00fac51a82a · - · - · origem=Ronald (tmux)

- A memória diária gravada está em `DiaPago`, distinguindo `versao='motor'`, dia e ajuste mensal. O leitor `rubricas_do_dia` fornece os campos que a tela e o papel usam. `app/ponto/models.py:286`, `app/ponto/services/dia_pago.py:1007`.
- `CargaDaJanela` fornece as células, os vínculos, os turnos, o mapa de batidas por jornada e a ausência aprovada em lote. A grade deve ser lida com `grade_da_celula`, alimentada pelo dicionário de células e pela lista inteira de vínculos. `app/ponto/turnos.py:3295`, `app/escala/services/leitor_celula.py:494`.
- `periodos_do_dia`, `intervalos_do_turno` e `pausas_abaixo_do_piso` permitem verificar bordas e pausas sem executar o motor mensal. `app/ponto/juiz_batida.py:225`, `app/ponto/turnos.py:485`, `app/ponto/turnos.py:532`.
- Para cálculo independente do noturno, `noturnas_do_dia` reutiliza as funções reais do motor e recebe os parâmetros históricos da régua registrados em `DiaPago.versao_motor`. A janela de HE e demais condições devem ser demonstradas. `app/ponto/calculador/regras.py:66`, `app/core/regua_cct.py:403`.
- O aval vivo confirma a tolerância de 10 minutos. A leitura posterior ainda registra zero defeito de indenização entre os 13 dias acima de 10 minutos examinados. `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949`.
- As frações de tempo e a adequação do custo para 319 pessoas dependem do histórico carregado. Execução e desempenho em PROD [nao verificado]. `app/ponto/turnos.py:3140`.

## 21/12 23:58 · sessao c1aa80407ce8 · - · - · origem=Ronald (tmux)

- **0025**. A referência é a janela noturna, a prorrogação e a hora legal definida pelo regime vigente. `noturnas_do_dia()` aplica as funções reais e retorna minutos de relógio e legais. O carimbo `DiaPago.versao_motor` informa os flags utilizados na lavratura. `app/docs/LEIS.md:84-86`, `app/ponto/calculador/regras.py:66`, `app/core/regua_cct.py:396`.
- **0150/0200**. Verificar excedente, decisões de HE, partição de folga trabalhada e feriados. A segunda faixa do excedente é acima de 120 minutos. `app/docs/LEIS.md:117-120`, `app/ponto/calculador/regras.py:888-931`.
- **0243**. A tolerância de 10 minutos é conhecida e reafirmada. Acima dela, indeniza-se integralmente o suprimido pela L-031, mediante cadastro e pausa reconhecida. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:934`, `app/ponto/motor_calculo_v2.py:69`, `app/ponto/turnos.py:485`.
- **8069**. A pontualidade utiliza os marcos externos e está limitada pelo tempo efetivamente faltante. Os 57 dias da parte 1 de x5 possuem causa conhecida registrada no BACKLOG. `app/docs/LEIS.md:113,118`, `app/ponto/calculador/regras.py:177`, `app/docs/BACKLOG.md:1774`.
- **8792**. Falta decidida e furo representam estados distintos. A lavratura das horas de falta não constitui a contagem de dias do TXT. `app/docs/LEIS.md:89,122-123`, `app/ponto/models.py:361-375`.
- **Período divergente**. Uma soma mensal coincidente em janela alternativa é indício. A janela efetivamente utilizada pelo DP permanece [nao verificado].

As assinaturas e critérios de uso das funções puras foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 21/12 23:58 · sessao 0eb7459d2451 · - · - · origem=Ronald (tmux)

- **8792 efetivamente sai no TXT** por `montar_linhas_export`, mediante `datas_falta` e `montar_bloco_falta`. O registro 10 conta dias, seguido de um registro 11 por data de falta aprovada. `app/folha/export.py:845-857`, `app/folha/export.py:169-185`, `app/folha/export.py:215-222`.
- **Unidades.** 150, 200, 243 e 8069 são horas centesimais. A 25 também usa horas centesimais, mas representa horas noturnas legais, cujo fator depende da régua CCT. A 8792 usa dias inteiros. A unidade efetiva das referências do holerite está [nao verificado]. `app/folha/export.py:34-44`, `app/folha/pdf_export.py:34-40`, `app/ponto/motor_calculo_v2.py:1090-1113`, `app/core/regua_cct.py:428-474`.
- **Carga em lote das faltas.** Usar `ausencias_vigentes(ini,fim).filter(colaborador_id__in=ids,status='aprovada',tipo__in=descontam_vigentes())`, expandindo cada ausência com `datas_no_periodo(a,ini,fim)` e preservando dias repetidos. `app/ponto/turnos.py:3474-3495`, `app/folha/export.py:63-93`, `app/folha/export.py:146-162`, `app/ponto/catalogo/ausencias.py:336-338`.
- **Memória diária.** `eventos_do_fechamento(diapago)` aceita os campos do DiaPago. Na competência 11, o ramo de feriado classificado permite a chamada pura. Somar os dias sem arredondá-los individualmente e conferir contra a emissão mensal arredondada por evento. `app/ponto/models.py:321-344`, `app/folha/export.py:388-397`, `app/folha/export.py:419-475`, `app/ponto/services/fechamento.py:39-54`.
- **Universo.** A x_1 inclui todos os fechamentos mensais encontrados. O export usa adicionalmente `STATUS_NO_TXT=('aberto','aprovado')` e `entra_set`. Os 292 pares DIV do agregado fornecido precisam permanecer contabilizados, identificando sua participação no TXT. A x_1 também informa 15 linhas sem correspondência de cadastro, sem IDs para a memória individual. `app/folha/export.py:799`, `app/folha/export.py:824-857`, anexos x_1 e x_2.
- **G03/G04.** A decisão posterior à medição x_7 confirma a tolerância de 10 minutos e os retira da conta de defeitos. `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949`.

## 21/12 23:58 · sessao b8fa4f8054cf · O121 · leitura · origem=Code

RESUMO: verde | proximo: preservar os dois selos O44 e limitar a abertura da O121 à recusa por entrega | onde: app/docs/BACKLOG.md:1413

## 1. Lei viva, em ordem cronológica

| Data | Corte e texto literal |
|---|---|
| 25/09/2026, 10:0x | **O44 (a)** — “arquivado = unico silencio”; **(b)** — “toque do admin num (colab, dia) desarquiva so os itens daquele (colab, dia)”; **(c)** — “nada tranca”. `app/docs/BACKLOG.md:1510` |
| 25/09, 10:3x | **Grupo C** — “sem aviso = SEM FRONTEIRA”; “Dia exportado segue EDITAVEL, celula soberana, folha/TXT recalcula online.” `app/docs/CORTES.md:446` |
| 25/09, 10:3x | **Passivo** — permanece “INTOCADO como historia”; nenhuma pergunta nova nasce com a via `competencia_trancada`. `app/docs/CORTES.md:447` |
| 30/09, ~19:2x e ~19:3x | **O100** — “correcao provada em QUALQUER competencia, a qualquer momento”, sem trava e sem aviso de tela. Gerar novamente substitui o TXT vigente, preservando os anteriores. `app/docs/BACKLOG.md:1436` |
| 05/10, 12:2x | **Ratificação da O44**, incluindo expressamente o caso de cobrar dia em competência **TRANCADA**, validar e recalcular. `app/docs/BACKLOG.md:1510` |
| 07/10, 19:xx | **L-113** — “O sistema calcula o que tem”; “Se o export ficou diferente, refaz.” Revoga a recusa de recálculo em exportada e a guarda de regeneração como trava. `app/docs/LEIS.md:160` |
| 25/11, 13:4x | **L-113 x DINHEIRO 2** — “A L-113 VENCE FORA DA GUARDA”. Preserva o gravado das competências protegidas pela `GUARDA_COMPETENCIA`. `app/docs/LEIS.md:161` |
| 21/12, 11:40 | **O121** — “! so do gravado da pessoa tocada pelo ato do admin em mes com TXT gerado e nao trancado”. `app/docs/BACKLOG.md:1413` |

O censo original da O44 distingue ainda nove recusas que morrem, quatro consumidores que viram arquivo, três leitores da fronteira do exportado e seis de exibição. A baixa registra nove sítios do grupo A retirados e dois mantidos. `app/docs/BACKLOG.md:1510`

**Relação entre os cortes:** a O121 convive com a O44 nas portas legadas e delimita a autorização nova de escrita do gravado. O aval de 21/12 restringe essa autorização aos meses não trancados. A revogação das permissões anteriores da O44 nessas duas portas careceria de corte específico. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

## 2. A O121 manda endurecer?

**A abertura autorizada é a da recusa causada pelo TXT.** O aval restringe o novo efeito financeiro e o D2 do brief dirige a composição dos três fechos ao *leitor migrado*. `app/docs/BACKLOG.md:1413`, dado fornecido `x_2_brief_t1.md`, D2.

Existe uma distinção decisiva entre as entradas das duas ações:

| Entrada | Contrato vigente |
|---|---|
| Aprovação pela tela legada | Passa com `PeriodoFechado`, conforme selo O44. `app/ponto/views.py:1918`, `app/ponto/tests/test_justificativa_caracterizacao.py:90` |
| Materialização pela tela legada | Passa com `PeriodoFechado`, conforme selo O44. `app/ponto/views.py:3367`, `app/ponto/tests/test_materializar_saida_caracterizacao.py:120` |
| As mesmas ações pelo Resolver dia | Recusam dia trancado por corte próprio de **03/12/2026, 13:25**. `app/docs/CORTES.md:738`, `app/ponto/services/veredito_celula.py:269`, `app/ponto/tests/test_resolver_f1a.py:709` |

Há, porém, uma recusa indireta relevante nas portas legadas. Gerar TXT pode carimbar o fechamento como aprovado, e `registrar_batida` recusa fechamento aprovado ou exportado pelo F6. `app/folha/views.py:241`, `app/ponto/registro_batida.py:208`, `app/ponto/janelas.py:87`

Portanto, cabe abrir essa recusa quando decorrer da geração do TXT e completar célula e mensal pelo caminho autorizado, respeitando os três fechos na autorização nova. Os dois selos de passagem pela tranca continuam cobrando o contrato legado. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

## 3. Endurecimentos encontrados na cópia t1–t6

`motivo_que_barra_ato_humano` consulta diretamente a tranca viva, o holerite da pessoa e a guarda. Seu predicado de tranca é `PeriodoFechado` com `reaberto_em` nulo. `app/ponto/services/fechamento.py:2007`, `app/ponto/services/fechamento.py:1832`

| Porta | Antes → comportamento da cópia | Selo |
|---|---|---|
| Validar pergunta e materializar resposta | O44 permitia o toque trancado. Com `ato_humano=True`, a composição recusa antes da validação ou materialização. `app/chamados/services/validacao.py:817`, `app/chamados/services/materializacao.py:888` | O44 `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68`; O121 `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:453` |
| Declarar folga | A recusa por entrega ganhou consulta incondicional aos três fechos, inclusive com `ato_humano=False`. `app/ponto/services/declarar_dia.py:109` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:325` |
| Vincular calendário de folga | A oferta e a confirmação passam a vetar competências atingidas pela tranca. `app/escala/folgas.py:133`, `app/colaboradores/services/vinculo.py:510` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169` |
| Feriado vira trabalho | Guarda anterior de lavra K9, composta por TXT e holerite, passa aos três fechos na edição humana. `app/folha/export.py:709`, `app/ponto/portas/celula.py:767`, `app/colaboradores/services/calendario.py:845` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:322` |
| Cartório e regeneração da célula | A relavra explicitamente humana passa a recusar pela tranca. `app/ponto/services/cartorio.py:1108`, `app/ponto/portas/celula.py:283` | O44 `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:331`; O121 `app/ponto/tests/test_contract_competencia_lavrada.py:123` |
| Recálculo por evento | Quando declarado humano e em competência entregue, passa a consultar os três fechos. `app/ponto/services/fechamento.py:2245` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:453` |

A recusa no Resolver já tinha autorização própria anterior à O121. A expansão para os demais caminhos merece confronto com seus contratos anteriores, especialmente a declaração de folga que consulta a composição mesmo com `ato_humano=False`. `app/docs/CORTES.md:738`, `app/ponto/services/declarar_dia.py:109`

A atribuição de cada mudança especificamente a t1, t2, ... t6 e a execução dos respectivos selos estão [nao verificado].

## 4. Decisão para D15

**Preservar as duas caracterizações O44 e concluir a migração da recusa por TXT com a relavra da célula e do mensal da pessoa.** A autorização nova deve respeitar tranca, holerite próprio publicado e guarda. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

O próprio código já distingue os chamadores legados dos chamadores do Resolver nas duas ações. `app/ponto/services/justificativa.py:378`, `:708`

**Perguntas de lei necessárias para D15: zero.** A lei escrita responde pelo alcance do corte. Inverter indiscriminadamente os dois selos exigiria uma nova decisão de Ronald ampliando esse alcance. `app/docs/BACKLOG.md:1413`, `app/docs/LEIS.md:140`

## 21/12 23:51 · sessao 91dc8d2b0dab · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: registrar a ressalva de cobertura do DIFF e seguir ao opus final | onde: app/ponto/management/commands/diff_calculador.py:273

**1. Núcleo e catracas — aprovado.**

O ramo dos pares exige o terceiro elemento preenchido e usa exclusivamente `str(_dia_do_par)` para agrupar a jornada. A data civil permanece no contador `brutas` e no ramo por sequência. (`app/ponto/calculador/nucleo.py:112-120`, `:220`)

A baixa das catracas é honesta. Sai uma ocorrência J e uma ocorrência B1, permanecendo a função no B1. Os mecanismos de comparação exata continuam intactos. (`app/ponto/tests/test_contract_no_batida_date.py:254`, `:430`; `app/core/tests/test_medida_turno_do_par.py:273`, `:547-553`)

**2. Chamadores e destino da recusa — aprovado, com ressalva.**

| Chamador | Comportamento |
|---|---|
| `fechamento.py:1500-1546` | Recusa registrada com colaborador, competência e motivo. Incrementa contador próprio. O savepoint preserva o mensal e a lavratura motor. |
| `diff_calculador.py:448-460` | A exceção, quando levantada, escapa do comando. A chamada está fora do `try` encerrado na linha 348. |
| `alimentacao.py:524,528` | Soma os pares integrais e a base da HE após a guarda de cobertura. |
| `e6_oraculo.py:163` | Usa o ramo por sequência. |
| `periodo.py:350` | Usa segmentos com dia explícito, no caminho de ensaio documentado em `periodo.py:537-542`. |

**Fila 1 — alcance da guarda no DIFF.** Existe um caminho anterior à guarda que exclui períodos normais sem dia recuperável e constrói `_resultado_medida` com os períodos restantes. Assim, a guarda pode receber cobertura aparentemente completa enquanto a comparação é parcial. A perda é declarada pelos contadores `periodos_motor_sem_dia` e `minutos_trabalhados_motor_sem_dia`, impressos no resumo. Trata-se de comportamento preexistente, inclusive coberto por teste. (`app/ponto/management/commands/diff_calculador.py:267-299`, `:586`; `app/ponto/tests/test_instrumentos_dia_do_turno.py:150-167`)

**3. Restaurações e dívida — aprovado.**

Os três arquivos estão ausentes do diff ORIGEM..entrega fornecido em x_1. A identidade byte a byte foi declarada em x_2. A comparação independente dos blobs está [nao verificado], pois a cópia disponível não contém o repositório Git.

A dívida nomeada corresponde aos sítios existentes:

- Lavratura com atribuição civil residual (`app/ponto/services/dia_pago.py:132`).
- Testemunhas de soma diária e teto de HE dependentes dessa atribuição (`app/folha/porta_export.py:108`, `:346`).
- Adesão pela primeira batida apurável em data civil (`app/ponto/services/cartorio.py:1435-1437`).
- Ramo por sequência e crédito parcial (`app/ponto/calculador/nucleo.py:220`; `app/ponto/services/credito_parcial.py:73`).

**4. Testes e mutantes — aprovado.** [nao verificado]

- `test_calculador_regras.py:171-190` — acrescenta o dia às fixtures, preservando as asserções.
- `test_feriado_um_juiz.py:917-938` — acrescenta o contador vazio à fixture, preservando as três combinações e respectivas asserções.
- `test_e6_oraculo_julga_impar.py:151-214` — substitui a antiga aceitação de entrada incompleta pela recusa exigida em D3. Preserva os controles de 667 minutos, 60 de pausa e jornada aberta.

O placar x_4 coincide com as falhas esperadas:

| Mutante | Falhas | Motivo |
|---|---:|---|
| Civil | 2 | Dia do plantão e dia ímpar incorretos (`test_e6_oraculo_julga_impar.py:151`, `:207`) |
| Sem dia | 2 | Ausência da recusa esperada (`:172`, `:182`) |
| Alimentação | 1 | Ausência de `RecusaDeProcedencia` (`:188`) |

Os nomes das falhas conferem. Tracebacks individuais [nao verificado]. Os anexos registram 1.026 testes verdes no recorte e 21.158 na volta inteira. [nao verificado]

**5. Dinheiro, exportada e silêncio — nenhum bloqueador demonstrado.**

O motor atribui o dia antes de inserir o período nas listas normal e FT. A composição das fatias preserva as identidades e mescla os mapas. Não localizei produtor real de período sem dia nesse caminho. (`app/ponto/motor_calculo_v2.py:2744-2778`, `:3011`; `app/ponto/services/fechamento.py:421-438`)

Um contraexemplo condicional adicional seria o DIFF receber dois períodos, perder o dia de um deles e comparar somente o outro. A limitação é contabilizada, conforme o achado da fila 1. Ocorrência real [nao verificado]. (`app/ponto/management/commands/diff_calculador.py:267-299`, `:586`)

A recusa do oráculo deixa de certificar a lavra completa e registra o motivo. Havendo lavra anterior do oráculo, ela pode permanecer desatualizada com a falha declarada. (`app/ponto/services/fechamento.py:1505-1555`; `app/ponto/services/dia_pago.py:394`)

Impacto efetivo em dinheiro, competência exportada ou dados de produção [nao verificado].

**Juízo final:** nenhum achado satisfaz o critério de bloqueio demonstrado pelo PRINCÍPIO. A ressalva fica na fila, conforme o tratamento do saldo previsto em `CLAUDE.md:163-171`.

## 21/12 23:51 · sessao c8d2a8c9dede · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte D14 e ampliar ARQUIVOS para D15 | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:252

## D14 — Nove vermelhos

| Teste | Correção | [nao verificado]
|---|---|
| `gera_valida_define_folga` | Furo de ponta e jornada efetivamente divergente. |
| `gera_valida_declara_folga` | Mesma fixture corrigida. |
| `gera_valida_vincula_calendario` | Mesma fixture, relógio congelado desde o setUp. |
| `tranca_recusa_validacao` | Pergunta respondida com outros marcos pendentes. |
| `holerite_proprio_recusa_validacao` | Mesma correção de oferta. |
| `guarda_recusa_validacao` | Mesma correção de oferta. |
| `calendario_recusa_os_tres_fechos` | Reutilização da linha `PeriodoFechado`. |
| `MORDE_a_assinatura` | Defaults fechados, condição disjuntiva, veto e trilha exigidos. |
| `gerar_foto_folgas_so_e_chamado` | Allowlist atualizada e escritor interno selado. |

Referências: `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:27`, `:45`, `:221`, `:252`, `:453`, `app/ponto/tests/test_contract_competencia_lavrada.py:123`, `app/escala/tests/test_foto_folga_continua.py:264`.

As asserções de retenção passaram a exigir também o motivo `furo_espelho`. Histórico do TXT, segundo TXT e controles negativos continuam cobrados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:280`, `:299`, `:476`.

## Verificação

- 118 testes sem banco passaram. [nao verificado]
- Quatro verificações estruturais passaram em memória.
- Seis testes da grade encontraram ausência de `django.template`. `app/ponto/tests/test_resolver_f1a_grade.py:25`.
- Sete cenários integrados corrigidos, RED-CERTO e certificação pelo Code [nao verificado].

## D15 — Bloqueio de escopo

Nenhuma porta nova migrada. A primeira porta possui dois selos fora de ARQUIVOS que exigem aprovação e materialização de saída com período trancado. Precisam acompanhar a inversão da lei:

- `app/ponto/tests/test_justificativa_caracterizacao.py:90`
- `app/ponto/tests/test_materializar_saida_caracterizacao.py:120`

Pendentes também Central, vínculo, revisão de par relâmpago e cobrança humana. `app/chamados/services/acoes_disputa.py:19`, `app/colaboradores/services/vinculo.py:199`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/chamados/services/cobrar_dia.py:16`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_competencia_lavrada \
  escala.tests.test_foto_folga_continua \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco
```

**Mutantes novos:** nenhum. Nenhuma porta de produção alterada nesta volta.

LEI-AKITA: origem=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:252, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:280, quem-mais-le=app/ponto/portas/celula.py:251, juizes novos=0, padrao=Single Writer Principle

## 21/12 23:35 · sessao 8255596a55ec · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 4 | proximo: executar sonda na comp 11/2026 | onde: app/ponto/motor_calculo_v2.py:2019-2055

A sonda compara a contribuição diária gravada ao TXT, confere sua soma contra o mensal e resolve os códigos das rubricas pelo cadastro de cada empresa. (`app/ponto/services/dia_pago.py:635-653`; `app/folha/export.py:437-462,1154-1161`)

A diferença é **lançado − devido**. Quantidades em produção [nao verificado].

```python
import logging
from collections import Counter, defaultdict
from datetime import date, timedelta
from unittest.mock import patch
from django.db import connection, transaction
from django.utils import timezone
from core.constants import isento_ponto
from core.feriados import feriados_do_colab
from escala.alimentacao import folgas_do_periodo
from escala.utils import minutos_previstos_do_dia, intervalo_declarado_do_dia
from folha.export import _rubricas_map
from ponto.janelas import janela_fechamento
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.calculador.periodo import Regua
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import (get_motor, MotorComercial, Motor12x36,
    Motor12x36ComEscala, TOLERANCIA_INTRA_MIN, TOLERANCIA_HE_MIN_DIA)
from ponto.turnos import CargaDaJanela, intervalos_do_turno, pausas_abaixo_do_piso, _pks_do_turno
PARTE, PARTES = 1, 1
DATA_LAVRA, EPS = date(2026, 12, 21), 0.000001
DEFEITOS = ("F06", "G03", "G04", "Q06")
EVENTOS = ("hora_extra_diurna", "hora_extra_100_diurna", "intrajornada_diurna")
CAMPOS = ("horas_extras_50", "horas_extras_100", "horas_intra_indenizada")
avaliados, candidatos, duvidas = Counter(), Counter(), Counter()
pessoas, dias, saldos = defaultdict(set), Counter(), Counter()
class Duvida(Exception): pass
def minentre(a, b): return (b - a).total_seconds() / 60
def minuto(t): return timezone.localtime(t).replace(second=0, microsecond=0)
def igual(a, b): return abs(a-b) < EPS
def carimbo(t): return t is not None and timezone.localdate(t) == DATA_LAVRA
def he(t, limite):
    h = max(0, t-limite)
    h = h if h > TOLERANCIA_HE_MIN_DIA else 0
    return min(h, 120), max(0, h-120)
def log_seguro(logger, registro):
    if registro.levelno >= logging.ERROR: raise RuntimeError("log_interno")
def avaliar(c, d, carga, cels, ecs, folgas, feriados, ts, pks, dp):
    if not ts and not pks: return []
    if not ts or any(t.entrada is None for t in ts): raise Duvida("sem_par")
    if any(t.aberto or t.saida is None for t in ts): raise Duvida("aberto")
    if len(ts) != 1: raise Duvida("partido")
    t = ts[0]
    # Autoridade das batidas: ponto/turnos.py:485-548,2160,3342-3390.
    its = intervalos_do_turno(t)
    if set(pks) != set(_pks_do_turno(t)) or len(pks) != 2+2*len(its):
        raise Duvida("sem_par")
    if pausas_abaixo_do_piso(t): raise Duvida("pausa_abaixo_piso")
    cel, ec = carga.celula(c.pk, d), carga.vinculo(c, d)
    if not cel or not ec or not (cel.dna or {}).get("marcos"): raise Duvida("cadastro")
    te = ec.tipo_escala
    # Ata e DNA: ponto/juiz_batida.py:225,344-442; escala/models.py:1245-1355.
    ata = periodos_do_dia(cel, te)
    e, s = t.entrada.timestamp, t.saida.timestamp
    if not ata["desalinhado"]:
        if ata["em_aberto"]: raise Duvida("aberto")
        if (minuto(e), minuto(s)) != (minuto(ata["entrada"]), minuto(ata["saida"])):
            raise Duvida("ata_divergente")
        if {(minuto(a), minuto(b)) for a,b in its} != set(ata["intervalo"]["pausas"]):
            raise Duvida("ata_divergente")
    fixas = ec.pausas_do_dia(d, celulas=cels)
    modo = cel.dna.get("intervalo_livre")
    if not fixas and modo is None: raise Duvida("modo_indeterminado")
    duracao = modo is True and not fixas
    cad, _ = intervalo_cadastrado(te, d, cadastro=True, pausas=None if duracao else fixas)
    # Previsto e pausa devida: escala/utils.py:2395-2485;
    # ponto/calculador/periodo.py:185-208; juiz_batida.py:136-157.
    prev = minutos_previstos_do_dia(c, d, celulas=cels, folgas=folgas, escalas=ecs)
    if not prev: raise Duvida("folga_ou_sem_previsto")
    bruto = minentre(e, s)
    gozo = sum(minentre(a,b) for a,b in its)
    trab = bruto-gozo
    devido = Regua(previsto_min=prev, intra_cadastrada_min=cad).minimo_de_intervalo(bruto)
    supr = max(0, devido-gozo)
    marca = bool(te.intervalo_indenizavel)  # escala/models.py:107
    if marca and len(fixas) == 2 and not its and bruto > 360: defeito = "F06"
    elif its and 0 < supr <= TOLERANCIA_INTRA_MIN: defeito = "G04" if marca else "G03"
    elif marca and duracao and cad == 15 and not its and 240 < bruto <= 360 and 240 < prev <= 360:
        defeito = "Q06"
    else: return []
    motor = type(get_motor(te))  # motor_calculo_v2.py:4008-4088
    emp = c.empresa
    if (motor not in (Motor12x36, Motor12x36ComEscala, MotorComercial) or d in feriados
        or (emp.janela_he_ativa and emp.janela_he_desde and d >= emp.janela_he_desde)):
        raise Duvida("fora_matriz_ordinaria")
    if dp is None or not igual(dp.horas_trabalhadas*60, trab):
        raise Duvida("lavra_ou_geometria_divergente")
    lanc = [getattr(dp, campo)*60 for campo in CAMPOS]
    if dp.horas_extras_100_feriado: raise Duvida("feriado_gravado")
    fixo = cad if fixas else 0
    primeira = intervalo_declarado_do_dia(c, d, celulas=cels, folgas=folgas, escalas=ecs)
    # Matriz F06: devolver TODAS as pausas retiradas do previsto.
    # G03/G04/Q06: indenizar devido-gozo, sem tolerancia (LEIS.md:79-82).
    corretas = he(trab, prev + min(supr, fixo))
    if defeito == "F06":
        if not igual(lanc[2], supr): raise Duvida("intra_divergente")
        hi, hf, _, _ = ec.marcos_do_dia(d, celulas=cels)
        if minuto(e).date() != d or (motor is MotorComercial and hf <= hi):
            raise Duvida("limite_fora_matriz")
        base = prev + fixo-primeira if motor is MotorComercial else prev
        antigas = he(trab, base + min(supr, primeira))
        if not any(all(igual(a,b) for a,b in zip(lanc[:2], v)) for v in (antigas, corretas)):
            raise Duvida("he_sem_assinatura")
        valores = list(zip(EVENTOS[:2], lanc[:2], corretas))
    else:
        if defeito != "Q06" and (bruto <= 360 or motor is MotorComercial and trab <= 360):
            raise Duvida("outra_porta_intra")
        if not (igual(lanc[2], 0) or igual(lanc[2], supr)):
            raise Duvida("intra_sem_assinatura")
        valores = [(EVENTOS[2], lanc[2], supr)]
    candidatos[defeito] += 1
    return [(defeito, ev, a, b) for ev,a,b in valores if not igual(a,b)]

with patch.object(logging.Logger, "callHandlers", log_seguro), transaction.atomic(durable=True):
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    frota = [(f, *janela_fechamento(11, 2026, f.colaborador.empresa))
             for f in FechamentoMensal.objects.filter(ano=2026, mes=11)
             .select_related("colaborador__empresa").order_by("colaborador_id")]
    parte = frota[PARTE-1::PARTES]
    print("UNIVERSO", len(frota), sum((z-a).days+1 for _,a,z in frota),
          "PARTE", PARTE, PARTES, len(parte), sum((z-a).days+1 for _,a,z in parte))
    for f, ini, fim in parte:
        c, feitos, erros = f.colaborador, 0, 0
        try:
            with transaction.atomic():
                rows = list(DiaPago.objects.filter(colaborador=c, ano=2026, mes=11, versao="motor"))
                if not rows or not carimbo(f.derivado_em) or any(not carimbo(r.lavrado_em) or r.evento_origem!="recalcular_fechamento_mes" for r in rows):
                    raise Duvida("lavra_21_12")
                if any(abs(sum(getattr(r,k) for r in rows)-float(getattr(f,k))) > .005000001 for k in CAMPOS):
                    raise Duvida("mensal_diverge")
                if isento_ponto(c): raise Duvida("isento")
                dp = {r.data:r for r in rows if r.tipo == DiaPago.TIPO_DIA}
                carga = CargaDaJanela([c], ini, fim)
                ecs, cels = carga.vinculos_de(c.pk), carga.celulas_de(c.pk, ini, fim)
                folgas = folgas_do_periodo([ec.pk for ec in ecs], ini, fim)
                feriados = feriados_do_colab(c, ini, fim, vinculos=ecs, celulas=cels)
                turnos, marcas = defaultdict(list), defaultdict(list)
                for t in carga.turnos(c): turnos[t.data_turno].append(t)
                for pk,d in carga.dia_das_batidas(c).items(): marcas[d].append(pk)
                rubricas = _rubricas_map(c.empresa)
                for i in range((fim-ini).days+1):
                    d = ini + timedelta(days=i)
                    try:
                        ach = avaliar(c,d,carga,cels,ecs,folgas,feriados,turnos[d],marcas[d],dp.get(d))
                        if any(ev not in rubricas or rubricas[ev].tipo!="horas" for _,ev,_,_ in ach): raise Duvida("rubrica")
                        avaliados.update(DEFEITOS)
                        for def_,ev,a,b in ach:
                            cod = rubricas[ev].codigo_fopag.zfill(4)
                            print(c.pk,d,def_,cod,round(a,4),round(b,4),f"{a-b:+.4f}")
                            pessoas[def_].add(c.pk)
                            saldos[def_,cod,"mais" if a>b else "menos"] += a-b
                        dias.update({x[0] for x in ach})
                    except Duvida as exc: duvidas[str(exc)] += 1
                    feitos += 1
        except Duvida as exc: duvidas[str(exc)] += (fim-ini).days+1-feitos
        except Exception:
            erros += 1
            duvidas["erro"] += (fim-ini).days+1-feitos
        print("ERROS", c.pk, erros)
for def_ in DEFEITOS:
    print("RESULTADO", def_, "avaliados", avaliados[def_], "candidatos", candidatos[def_],
          "pessoas", len(pessoas[def_]), "dias", dias[def_],
          "minutos", {f"{cod}/{s}":round(v,4) for (dd,cod,s),v in saldos.items() if dd==def_})
print("DUVIDAS", dict(duvidas))
print("RESULTADO UNIAO", len(set().union(*pessoas.values())))
```

**Alcance.** F06 mede HE50 e HE100. G03, G04 e Q06 medem a intrajornada indenizada. Eventuais repercussões adicionais de G03/G04 sobre HE, efeitos no banco de horas e a elegibilidade final ao TXT ficam [nao verificado].

Dias abertos, sem par, partidos, com geometria divergente ou fora das condições ordinárias da matriz entram em `DUVIDAS`. (`app/ponto/turnos.py:43,485-548`; `app/ponto/motor_calculo_v2.py:3122-3225,3581-3612`)

Execução, duração e disponibilidade histórica dos cadastros [nao verificado]. Se necessário, usar `PARTES=10`, variando `PARTE` de 1 a 10. As pessoas são distribuídas em partes disjuntas.

## 21/12 23:35 · sessao 806ccffb0429 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir o Resolver e ampliar ARQUIVOS para a Central | onde: app/chamados/services/fio.py:463

## D12 — Resolver

Migrados os cinco atos avulsos restantes.

- Corrigir horário — `app/chamados/services/acoes_disputa.py:464`.
- Devolver horário — `app/ponto/services/veredito_celula.py:323`.
- Encerrar silêncio — `app/ponto/services/veredito_celula.py:315`.
- Aprovar justificativa — `app/ponto/services/justificativa.py:377`.
- Materializar saída retroativa — `app/ponto/services/justificativa.py:714`.

Os atos consultam a composição dos três fechos e utilizam a relavra existente da célula e do mensal. A saída overnight também consulta a competência do instante físico. `app/ponto/services/veredito_celula.py:269`, `:275`, `app/ponto/services/justificativa.py:379`, `:716`.

## RED e contraexemplos

Cinco testes novos executados em memória contra a base. Todos falharam por asserção, inclusive pela recusa indevida **Competência do dia do turno entregue**. `app/ponto/tests/test_resolver_f1a.py:420`, `:423`, `:426`, `:455`, `:475`.

- Recorte final sem banco: 134 testes passaram. [nao verificado]
- Doze mutantes novos executados em memória, todos com falhas de asserção.
- Certificação RED-CERTO pelo Code, suíte integrada, gravado real e sombra dos 959 dias permanecem [nao verificado]. [nao verificado]

O selo de origem permanece em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:134`.

## Portas pendentes

Parei na fronteira da Central. A oferta do fio consulta a testemunha sem declarar o contexto humano, em arquivo fora de ARQUIVOS. `app/chamados/services/fio.py:463`.

- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Vínculo. `app/colaboradores/services/vinculo.py:199`.
- Revisão de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:323`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:16`.

A oferta existente do Resolver continua sendo a validação de horário. As outras cinco ações possuem entrada POST no despachante. `app/templates/ponto/partials/_veredito_dia.html:14`, `app/ponto/views.py:3596`.

As entradas próprias de aprovação de justificativa e saída retroativa ainda precisam de migração integral, incluindo sua oferta. `app/ponto/views.py:1918`, `:3367`, `app/templates/ponto/partials/painel_justificativa.html:51`.

D9 e D10 conservados. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:473`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_justificativa_caracterizacao \
  ponto.tests.test_justificativa_encerra_origem \
  ponto.tests.test_materializar_saida_caracterizacao \
  ponto.tests.test_site_saida_retroativa_chokepoint \
  ponto.tests.test_f9a2_erro_pos_escrita \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  ponto.tests.test_o198_falta_em_dia_sem_jornada \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco
```

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:269, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_resolver_f1a.py:420, quem-mais-le=app/chamados/services/acoes_disputa.py:367 e app/ponto/views.py:1918 e :3367, juizes novos=0, padrao=Single Writer Principle

## Mutantes novos

### M34 — Restaurar a recusa por TXT nas cinco ações

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`, `:423`, `:426`, `:455`, `:475`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -272,4 +272,7 @@
         if motivo:
             return False, motivo
+
+        if acao != 'validar_hora' and competencia_entregue(empresa_id, janela_atual(data, colaborador.empresa)[1].month, janela_atual(data, colaborador.empresa)[1].year):
+            return False, 'Competência do dia do turno entregue.'

         def concluir_ato(ok, msg, motivo):
```

### M35 — Perder a autorização na correção de horário

Mordida em `app/ponto/tests/test_resolver_f1a.py:426`.

```diff
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -462,5 +462,5 @@
         escopo = {'somente_pergunta': True} if pergunta_id is not None else {}
         if ato_humano:
-            escopo['ato_humano'] = True
+            escopo['ato_humano'] = False
         r = validar_pergunta(perg.pk, request.user, disputa=perg.disputa,
                              request=request, resposta_esperada=hora, cartao_esperado=cartao_esperado, **escopo)
```

### M36 — Devolver a resposta sem relavrar

Mordida em `app/ponto/tests/test_resolver_f1a.py:455`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -321,5 +321,5 @@
                     resultado = recusar_pergunta(p.pk, request.user, request.POST.get('recusa_motivo'),
                                                  disputa=p.disputa, request=request, cartao_esperado=cartao)
-                    return concluir_ato(resultado['ok'], resultado['msg'], 'resposta devolvida #%s' % p.pk)
+                    return resultado['ok'], resultado['msg']
                 from chamados.services.acoes_disputa import acao_corrigir_resposta

```

### M37 — Encerrar silêncio sem relavrar

Mordida em `app/ponto/tests/test_resolver_f1a.py:475`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -313,5 +313,5 @@
                 if chamado_id:
                     nota.anexar_ocorrencia(chamado_id, trilha, tipo='dia_decidido_pelo_admin', autor_user=request.user)
-                return concluir_ato(True, 'Pergunta encerrada pelo supervisor.', 'silêncio encerrado #%s' % p.pk)
+                return True, 'Pergunta encerrada pelo supervisor.'
             if acao in ('corrigir_hora', 'devolver_hora'):
                 cartao = chamado_que_lista(p)
```

### M38 — Retirar a autorização da aprovação

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -354,5 +354,5 @@
             if j.saida_informada is None:
                 return False, 'A justificativa não contém saída informada.'
-            ok, _, msg = aprovar_justificativa_dp(request, j.pk, ato_humano=True)
+            ok, _, msg = aprovar_justificativa_dp(request, j.pk, ato_humano=False)
             if not ok:
                 transaction.set_rollback(True)
```

### M39 — Retirar a autorização da saída retroativa

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -368,5 +368,5 @@
         instante = timezone.make_aware(datetime.datetime.combine(data, datetime.time.fromisoformat(hora)))
         instante = _ajustar_saida_overnight(colaborador, data, instante, 'S')
-        ok, _, msg, _ = materializar_saida_dp(request, j.pk, instante, motivo, ato_humano=True)
+        ok, _, msg, _ = materializar_saida_dp(request, j.pk, instante, motivo, ato_humano=False)
         if not ok:
             transaction.set_rollback(True)
```

### M40 — Aprovar saída sem consultar a competência civil

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -378,6 +378,5 @@
                 if ato_humano:
                     from ponto.services.fechamento import motivo_que_barra_ato_humano
-                    veto = (motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
-                            or motivo_que_barra_ato_humano(j.colaborador, ts_saida))
+                    veto = motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
                     if veto:
                         return (False, None, veto)
```

### M41 — Materializar saída sem consultar a competência civil

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -715,6 +715,5 @@
         if ato_humano:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto = (motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
-                    or motivo_que_barra_ato_humano(j.colaborador, ts_saida))
+            veto = motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
             if veto:
                 return (False, None, veto, 'form')
```

### M42 — Autorizar aprovação por default

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -321,5 +321,5 @@


-def aprovar_justificativa_dp(request, jid, *, ato_humano=False):
+def aprovar_justificativa_dp(request, jid, *, ato_humano=True):
     """DP aprova justificativa e cria batida de saida (chokepoint S148)."""
     from django.utils import timezone as tz
```

### M43 — Autorizar saída retroativa por default

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -686,5 +686,5 @@


-def materializar_saida_dp(request, jid, ts_saida, motivo, *, ato_humano=False):
+def materializar_saida_dp(request, jid, ts_saida, motivo, *, ato_humano=True):
     """F8-3B: juiz+executor de materializar_saida_retroativa (move literal).
     Contrato selado: test_materializar_saida_caracterizacao (9) +
```

### M44 — Conservar a célula anterior ao ato

Mordida nos cinco testes novos. `app/ponto/tests/test_resolver_f1a.py:335`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -279,5 +279,5 @@
             _, fim = janela_atual(data, colaborador.empresa)
             entregue = competencia_entregue(colaborador.empresa_id, fim.month, fim.year)
-            if entregue or acao == 'validar_hora':
+            if acao == 'validar_hora':
                 from ponto.services.cartorio import julgar_celula
                 julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
```

### M45 — Conservar o mensal anterior ao ato

Mordida nos cinco testes novos. `app/ponto/tests/test_resolver_f1a.py:338`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -282,5 +282,5 @@
                 from ponto.services.cartorio import julgar_celula
                 julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
-            if entregue:
+            if entregue and acao == 'validar_hora':
                 from ponto.services.fechamento import recalcular_por_evento
                 recalcular_por_evento(colaborador, data, motivo=motivo, ato_humano=True)
```

Certificação dos mutantes pelo Code e aprovação do opus [nao verificado].

## 21/12 23:33 · sessao abeaf089785a · - · - · origem=Ronald (tmux)

- A lavra diária preserva horas completas em `FloatField`, sem arredondamento diário. Mensal usa decimal de duas casas. Reconciliação `abs(soma_diaria - mensal) <= 0.005000001` horas. `app/ponto/models.py:331-342,417-433`, `app/ponto/services/dia_pago.py:23-25,635-653`.
- O ajuste mensal contém exclusivamente DSR e banco de horas. `app/ponto/services/dia_pago.py:382-389`.
- TXT resolve rubricas por `_rubricas_map(empresa)`, priorizando cadastro da empresa. Eventos `hora_extra_diurna`, `hora_extra_100_diurna`, `intrajornada_diurna`. Usar `codigo_fopag.zfill(4)` e conferir `tipo == 'horas'`. `app/folha/export.py:437-462,843-850,1154-1161`, `app/folha/models.py:46-49`.
- HE ordinária é relógio, inclusive noturna. Após tolerância de 10 min, HE50 recebe até 120 min e HE100 recebe o excedente. Valores noturnos são subconjuntos sem rubrica adicional. `app/ponto/motor_calculo_v2.py:3122,3219-3233,3581,3783-3794`, `app/folha/export.py:442-456`.
- Para 21/12, conferir `timezone.localdate(f.derivado_em)` e `timezone.localdate(d.lavrado_em)`, mais `d.evento_origem == 'recalcular_fechamento_mes'`. `app/ponto/models.py:381-385,469`, `app/ponto/services/fechamento.py:1434,1486`.
- Banco comercial responde inversamente à alteração da HE, mas não é rubrica do TXT. `app/ponto/motor_calculo_v2.py:3797-3829`, `app/folha/export.py:455-471`.

Contagens em produção [nao verificado].

## 21/12 23:32 · sessao e153eb8ab86d · - · - · origem=Ronald (tmux)

- `janela_fechamento(mes, ano, colab.empresa)` — `app/ponto/janelas.py:66-69`.
- `celulas_do_periodo([cid], ini, fim)` e `vinculo_do_dia(cid, dia, escalas, celulas=cels)` — `app/escala/alimentacao.py:54-81,240-298`. Carregar todos os vínculos com `select_related('tipo_escala')`.
- `ec.eh_dia_trabalho(dia, celulas=cels, folgas=folgas)`, `ec.marcos_do_dia(...)`, `ec.pausas_do_dia(...)` — `app/escala/models.py:1216-1243,1245-1280,1313-1355`.
- Marca `ec.tipo_escala.intervalo_indenizavel` — `app/escala/models.py:107`.
- `intervalo_cadastrado(te, dia, cadastro=True, pausas=pausas)` — `app/ponto/juiz_batida.py:136-157`. Passar `pausas=None` quando DNA confirmar duração (`intervalo_livre is True`). Modalidade antiga indeterminada exige dúvida — `app/ponto/juiz_batida.py:407-424`.
- `minutos_previstos_do_dia(colab,dia,celulas=cels,folgas=folgas,escalas=escalas)` — `app/escala/utils.py:2395-2485`.
- `Regua(previsto_min=prev,intra_cadastrada_min=cad).minimo_de_intervalo(bruto)` — `app/ponto/calculador/periodo.py:185-206`.
- F06, devolver ao limite `min(suprimido, total das duas pausas)` e calcular excesso `max(0,T-limite)` com tolerância diária de dez minutos. A divergência antiga devolve somente a primeira pausa — `app/ponto/motor_calculo_v2.py:2019-2055,3784-3794`; `app/escala/utils.py:2362-2394,2456-2485`.
- Feriados por `feriados_do_colab(colab,ini,fim,vinculos=escalas,celulas=cels)` — `app/core/feriados.py:135-168`. Vigência da janela HE — `app/ponto/motor_calculo_v2.py:1545-1569`.

Quantidade em produção e desempenho da sonda [nao verificado].

## 21/12 23:32 · sessao d94c316bd007 · - · - · origem=Ronald (tmux)

Use `CargaDaJanela` para consultar em lote células, vínculos, turnos e atribuição das batidas ao dia da jornada. (`app/ponto/turnos.py:3295-3390`)

Para o gozo, use `intervalos_do_turno` e `pausas_abaixo_do_piso`. O primeiro reconhece intervalos efetivos de pelo menos 15 minutos. (`app/ponto/turnos.py:485-548`)

Classifique como dúvida os turnos abertos, órfãos, partidos e os dias cuja ata completa diverge da geometria. Compare as luzes da ata por minuto local e quantifique a duração pelos timestamps reais. (`app/ponto/turnos.py:43,241-249,2160-2161`; `app/ponto/motor_calculo_v2.py:634-776`)

O filtro de feriados pode usar `feriados_do_colab`, considerando o município do vínculo histórico. (`app/core/feriados.py:135-168`)

## 21/12 23:31 · sessao e969a5f076f7 · O121 · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir 7 cenários de teste e 2 catracas | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:29

**Diagnóstico: 7 (T), 2 (C), nenhum (P) demonstrado pelos nove vermelhos.** A execução após as correções permanece [nao verificado].

## 1. Os três `test_gera_valida_*` — (T)

| Teste | Causa comum | [nao verificado]
|---|---|
| `define_folga_e_gera_outra_foto` | Fixture incompatível com a retenção esperada. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135` |
| `declara_folga_e_gera_outra_foto` | Mesma fixture. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:140` |
| `vincula_calendario_e_gera_outra_foto` | Mesma fixture, com problema adicional de relógio. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:144` |

O x_1 registra os três colaboradores como `entra`. Os testes falharam antes de gerar o primeiro TXT. A classificação inicial exige duas retenções que o cenário montado não produz. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:247-249`.

### Pessoa `hora`

- Tem entrada às 14h, retorno do intervalo às 19h e saída às 23h. Falta exclusivamente a saída para intervalo. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:43`.
- A L-033 libera a folha quando as pontas estão acesas e o único protesto é `FURO_PARCIAL` de pausa. Portanto, esse cenário permite `entra`, com `motivo=None`. `app/folha/export.py:958-959`, `:1322-1329`, `:1347`, `:1420-1423`.
- **Correção mínima proposta:** montar um furo real de ponta, com outra pergunta legítima ainda sem resposta no mesmo dia. Por exemplo, registrar inicialmente apenas a saída das 23h, deixar a fábrica emitir os marcos faltantes e responder à pergunta `saida_sem_entrada`, instância `inicio`, com 14h. A retenção esperada passa a ser `furo_espelho`. Depois da validação, as pausas podem continuar pendentes pela L-033. O intervalo fixo declarado permite calcular os 480 minutos esperados. `app/chamados/services/declaracao_texto.py:43-47`, `app/chamados/services/fabrica_da_celula.py:68-74`, `app/folha/export.py:1096-1101`, `app/ponto/turnos.py:690-699`. Resultado integrado dessa fixture [nao verificado].

### Pessoa `folga`

- Tem as quatro batidas completas de uma jornada normal. A ausência de folga cadastrada mantém o 6x1 ligado por padrão. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:44`, `app/escala/models.py:1388-1397`.
- O protesto `PREVISTO_COM_DIA_INDEFINIDO` por falta de folga pertence ao ramo do dia previsto sem batida. O cenário apresentado tem jornada realizada e marcos completos. `app/ponto/supra_juiz.py:394-441`, `:498-508`.
- **Correção mínima proposta:** produzir uma divergência real que desapareça quando aquele dia virar folga. Por exemplo, cadastro de quatro horas com oito horas efetivamente trabalhadas, produzindo `REALIZADO_INFLADO`, veredito `discordante` e motivo de exportação `furo_espelho`. `app/ponto/supra_juiz.py:101`, `:581-584`, `app/escala/models.py:1769-1774`, `app/folha/export.py:1096-1101`.
- **Falta ainda um dia normal trabalhado na competência.** Atualmente admissão, vínculo e única célula começam em 20/11. Depois de transformar esse único dia em folga trabalhada remunerada, `horas_trabalhadas` pode zerar, embora `horas_folga_trabalhada` seja positiva. A porta então encontra batidas com previsto mensal zero e retém por `cadastro_zero`. Acrescentar um dia anterior regularmente trabalhado e julgado na fixture dos três casos positivos. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:69-88`, `app/ponto/services/fechamento.py:1243-1251`, `app/folha/export.py:1030-1095`. Execução dessa correção [nao verificado].

Preservar o cenário específico do teste de lote que depende de 19/11 anteceder a admissão. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:374-380`.

**Relógio do calendário:** o `setUp` registra a resposta em 21/12, mas a variante recua para 30/11. A leitura temporal descarta respostas posteriores ao instante consultado. Congelar 30/11 desde a preparação dessa variante. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:27-59`, `:144`, `app/chamados/juizes.py:1583-1587`.

## 2. Os três `*_recusa_validacao_e_conserva_fatos` — (T)

| Teste | Asserção vermelha na cópia atual | [nao verificado]
|---|---|
| `tranca_recusa_validacao_e_conserva_fatos` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:421` |
| `holerite_proprio_recusa_validacao_e_conserva_fatos` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:428` |
| `guarda_recusa_validacao_e_conserva_fatos` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:438` |

A lista `[]` contém os PKs das perguntas para as quais o calendário oferece efetivamente a ação `validar_hora`. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:117-122`.

O cenário prepara uma pergunta respondida. O calendário registra perguntas vivas respondidas em `_perg_viva` e as ainda sem resposta em `_perg_aberta`. A primeira condição impede o último recurso e a segunda habilita o Resolver. Com apenas a pergunta respondida, ambas as vias de oferta ficam fechadas. `_ligar_resolver_f1a` deixa o dia fora de `ofertados`. `app/colaboradores/services/calendario.py:603-614`, `:178-183`, `:96-104`, `:147-159`.

Esse comportamento tem selo próprio para a pergunta viva respondida. A autorização individual da O121 já chega à consulta da tarefa e ao estado de aplicação. `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:61-63`, `app/colaboradores/services/calendario.py:126`, `:162`.

**Correção mínima:** usar a fixture de furo com pergunta respondida e outra pergunta viva legitimamente aberta, conforme item 1. Manter as asserções de presença antes do fecho, ausência depois dele, recusa do POST e conservação integral dos fatos. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:419-452`.

A existência de uma regressão da oferta causada especificamente pela geração do TXT está [nao verificado].

## 3. `test_calendario_recusa_os_tres_fechos_inclusive_o_padrao_do_template` — (T)

O próprio teste cria `PeriodoFechado(2, 11, 2026)` na linha 196, reabre a linha nas linhas 198-199 e tenta criar outra com a mesma chave na linha 216. A unicidade é permanente por empresa, mês e ano. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:196-216`, `app/ponto/models.py:985`.

**Correção mínima:** reutilizar `periodo`, limpando `reaberto_em` para a segunda tranca. O escritor de produção já demonstra essa semântica de reutilização. `app/ponto/services/fechamento.py:1767-1778`.

## 4. `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` — (C)

A proteção continua presente:

- Os defaults são `apesar_da_lavra=''` e `ato_humano=False`. `app/ponto/portas/celula.py:140-143`.
- A condição passou a ser `if apesar_da_lavra or ato_humano:`. O ramo ordinário continua consultando as competências lavradas e pulando os dias protegidos. `app/ponto/portas/celula.py:251-254`, `:354-358`.
- O ato individual exige um único dia dentro do atomic e confere novamente tranca, holerite próprio e GUARDA_COMPETENCIA sob as travas. `app/ponto/portas/celula.py:177-179`, `:270-285`, `app/ponto/services/fechamento.py:2007-2022`.
- A abertura histórica conserva a frase e o motivo na trilha. `app/ponto/portas/celula.py:462-476`.

**Correção mínima:** atualizar a catraca para exigir a condição disjuntiva exata, os dois defaults fechados, o veto do ato individual e a trilha histórica. A asserção textual antiga está em `app/ponto/tests/test_contract_competencia_lavrada.py:128-133`.

## 5. `test_gerar_foto_folgas_so_e_chamado_nos_sitios_declarados` — (C)

A view passou a delegar a `trocar_calendario_de_folga`. A nova porta já chama a derivação única `datas_que_o_calendario_manda` e o escritor `_gerar_foto_folgas_no_ato`. `app/colaboradores/views.py:243-248`, `app/colaboradores/services/vinculo.py:508-526`.

**Correção mínima:**

- Retirar `colaboradores/views.py` da allowlist de `gerar_foto_folgas`, cuja chamada direta desapareceu. `app/escala/tests/test_foto_folga_continua.py:253-279`.
- Selar também as chamadas ao escritor interno, nos sítios efetivos `app/escala/folgas.py:232`, `:780` e `app/colaboradores/services/vinculo.py:526`.
- Conservar a igualdade entre sítios declarados e encontrados e a exclusividade da derivação existente. `app/escala/tests/test_foto_folga_continua.py:271-298`.

## ARQUIVOS para o construtor

| Arquivo | Alteração |
|---|---|
| `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py` | Sete vermelhos (T), fixture, relógio e reutilização de `PeriodoFechado`. |
| `app/ponto/tests/test_contract_competencia_lavrada.py:123` | Catraca da abertura da lavra. |
| `app/escala/tests/test_foto_folga_continua.py:253` | Allowlist e cobertura do escritor interno. |

Confirmação dos nove verdes e dos mutantes após essas correções [nao verificado].

## 21/12 23:21 · sessao b66e04ea994d · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code verificar D14 e autorizar o escritor de justificativas para D12 | onde: app/ponto/services/justificativa.py:379

## D14 — Entregue

- Os dois defaults passam a `ato_humano=False`. `app/ponto/services/declarar_dia.py:135`, `:163`.
- A prévia e a confirmação do chat declaram explicitamente o ato avulso. Um lote reduzido a um dia durante a prévia conserva a proteção K6. `app/core/views_ia.py:743`, `:760`, `:793`.
- A intenção de declarar falta conserva seu caminho anterior. `app/ponto/services/declarar_dia.py:184`, `:239`.

## RED e verificação

Três novos testes, com relógio congelado: [nao verificado]

- Prévia sem autorização explícita recusa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:351`.
- Escritor sem autorização explícita recusa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:362`.
- Lote reduzido a um dia conserva K6 na confirmação. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:374`.

O caso de origem permanece no selo existente. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:134`, `:137`, `:142`.

Reproduzida em memória a passagem indevida dos defaults da base. Após a cura, seis verificações comportamentais passaram, incluindo a intenção de falta. Os cinco mutantes abaixo produziram falhas de asserção em memória.

O recorte de 110 testes sem banco passou. A certificação integrada, o RED-CERTO pelo Code e a sombra permanecem [nao verificado]. [nao verificado]

## D12 — Impedimento de escopo

Parei após D14, conforme a exigência de entregar portas inteiras.

Os escritores de aprovação de justificativa e saída retroativa ainda chegam à guarda F6. Para completar os demais atos do Resolver, é necessário incluir `app/ponto/services/justificativa.py` em ARQUIVOS. `app/ponto/services/justificativa.py:379`, `:708`, `app/ponto/registro_batida.py:203`, `app/ponto/janelas.py:102`.

Portas pendentes:

- Demais ações do Resolver. `app/ponto/services/veredito_celula.py:261`.
- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Vínculo. `app/colaboradores/services/vinculo.py:199`.
- Revisão de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:323`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:16`.

D9 e D10 conservam o alcance de troca, permuta e Plano de Folgas. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:473`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  ponto.tests.test_o198_falta_em_dia_sem_jornada \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

LEI-AKITA: origem=app/core/views_ia.py:743, testemunha=app/ponto/services/declarar_dia.py:112, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:351, quem-mais-le=app/chamados/services/validacao.py:582 e :598, juizes novos=0, padrao=Single Writer Principle

## Mutantes novos — D14

### M29 — Restaurar default permissivo da prévia

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:351`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -135,3 +135,3 @@
-def checar_declaracao(*, colaborador, dias, tipo, ato_humano=False):
+def checar_declaracao(*, colaborador, dias, tipo, ato_humano=True):
     """O DRY-RUN. Nao escreve nada. -> {'ok', 'aceitos', 'recusados', 'erros'}

```

### M30 — Restaurar default permissivo do escritor

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:362`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -163,3 +163,3 @@
-def declarar_dia(*, colaborador, dias, tipo, autor, request=None, ato_humano=False):
+def declarar_dia(*, colaborador, dias, tipo, autor, request=None, ato_humano=True):
     """A ESCRITA do lote. -> {'ok', 'feitos', 'recusados', 'acoes', 'erros'}

```

### M31 — Retirar autorização da prévia humana

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:137`.

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -744,3 +744,3 @@
     d = juiz_de(estado['intencao'])(colaborador=colab, dias=lidos['dias'],
-                                    tipo=tipo, ato_humano=ato_humano)
+                                    tipo=tipo, ato_humano=False)
     fora = ' '.join('%s ficou de fora (%s).' % (rotulo_do_dia(dia), motivo)
```

### M32 — Retirar autorização da confirmação humana

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:137`.

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -791,4 +791,4 @@
     r = escritor_de(acao)(colaborador=colab, dias=dias, tipo=tipo,
                           autor=request.user, request=request,
-                          ato_humano=proposta.get('ato_humano', False))
+                          ato_humano=False)
     quem = request.user.get_full_name() or request.user.username
```

### M33 — Promover lote filtrado a ato avulso

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:374`.

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -791,4 +791,4 @@
     r = escritor_de(acao)(colaborador=colab, dias=dias, tipo=tipo,
                           autor=request.user, request=request,
-                          ato_humano=proposta.get('ato_humano', False))
+                          ato_humano=True)
     quem = request.user.get_full_name() or request.user.username
```

A execução integrada dos cinco mutantes permanece [nao verificado].

## 21/12 23:14 · sessao f17a0bb14b35 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: Code roda recorte e mutantes; resolver D14 | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142

## D11 — Recorte vermelho

- A duplicação da pergunta decorre do `post_save` do chamado, que aciona o julgamento e a fábrica de perguntas. O teste passou a buscar a pergunta efetivamente emitida pelo sistema. `app/chamados/signals.py:203`, `app/ponto/services/cartorio.py:1177`, `app/chamados/services/fabrica_da_celula.py:165`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:53`.
- Materialização passou a consultar `competencia_do_fato` para conferir a competência civil do instante, preservando a proteção da virada overnight. `app/chamados/services/materializacao.py:938`.
- Os dois selos estruturais do recorte passaram localmente com `SimpleTestCase` dublado por `unittest.TestCase`. Seus registros continuam válidos. `app/ponto/tests/test_contract_no_batida_date.py:431`, `app/core/tests/test_medida_turno_do_par.py:616`.

## D12 — Calendário

Construção da porta inteira, da oferta ao efeito mensal.

- A oferta calcula os dias afetados pela escolha, incluindo a opção padrão do template. `app/escala/folgas.py:102`, `app/colaboradores/views.py:315`, `app/templates/colaboradores/partials/painel_vinculo.html:207`.
- A confirmação repete a leitura sob as travas da empresa e do colaborador. A foto e a relavra participam do mesmo atomic. `app/colaboradores/services/vinculo.py:478`.
- Os dias afetados passam pela porta existente da célula. O efeito mensal é agrupado por competência da pessoa. `app/colaboradores/services/vinculo.py:528`.
- A extensão futura conserva a proteção da lavra. `app/escala/folgas.py:732`.
- O caso de origem ganhou a variante pelo calendário e controles dos três fechos, inclusive no POST da opção padrão e na gravação de foto sem necessidade de reescrever a célula. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142`, `:164`.

A execução integrada com banco permanece [nao verificado].

## D14 — Chamadores e impedimento

| Chamador | Contexto |
|---|---|
| `app/core/views_ia.py:741` | Prévia humana do chat |
| `app/core/views_ia.py:787` | Confirmação humana do chat |
| `app/chamados/services/validacao.py:582` | Prévia do aceite de pergunta, com parâmetro explícito |
| `app/chamados/services/validacao.py:598` | Escrita do aceite, com parâmetro explícito |
| `app/ponto/services/declarar_dia.py:174` | Rechecagem pelo escritor, com parâmetro explícito |

A localização dos serviços utilizados pelo chat está em `app/core/intake.py:78` e `:92`.

**D14 permanece pendente.** Os defaults continuam `True` em `app/ponto/services/declarar_dia.py:135` e `:163`. Para torná-los `False` preservando a confirmação humana da t2, é necessário declarar explicitamente o ato nas duas chamadas de `app/core/views_ia.py`, arquivo fora de ARQUIVOS. Solicitei autorização para esse alcance.

## Verificação local

- 110 testes sem banco passaram no recorte de Resolver, tarefa, cadastro futuro, BUG-PAR e saída noturna. `app/ponto/tests/test_resolver_f1a.py:463`, `app/chamados/tests/test_e3_c8b_sem_banco.py:479`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:461`, `app/chamados/tests/test_bug_par_sem_banco.py:41`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:132`.
- 54 testes estruturais passaram com `SimpleTestCase` dublado. `app/ponto/tests/test_contract_no_batida_date.py:430`, `app/core/tests/test_medida_turno_do_par.py:473`.
- O ensaio local do mutante M23 em memória produziu a falha de asserção esperada, `aplicavel != bloqueada_competencia`. `app/ponto/tests/test_resolver_f1a.py:492`.
- O ensaio em memória do calendário conferiu a seleção de dias, os três vetos, a sequência foto, célula, mensal e trilha. `app/escala/folgas.py:102`, `app/colaboradores/services/vinculo.py:478`.

Recorte integrado, mutantes completos, certificação RED-CERTO, manifesto dos 959 dias e zero escrita automática na sombra permanecem [nao verificado].

## Portas restantes

- Demais ações do Resolver. `app/ponto/services/veredito_celula.py:263`.
- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Vínculo. `app/colaboradores/services/vinculo.py:199`.
- Revisão de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:323`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:16`.

D9 e D10 conservam o alcance anterior de troca, permuta e Plano de Folgas. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:465`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  escala.tests.test_f3_beco1_cadastro_entrou \
  escala.tests.test_folga_alcanca_o_dia \
  escala.tests.test_foto_folga_continua \
  escala.tests.test_escala_nao_descreve_c5_sem_banco \
  escala.tests.test_porta_escala \
  colaboradores.tests.test_vincular_folga_view \
  colaboradores.tests.test_ui_vinculo_mostra_calendario \
  colaboradores.tests.test_trilha_do_vinculo \
  ponto.tests.test_cadastro_futuro_sem_banco \
  ponto.tests.test_hx_regen_nao_toca_exportado \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_resolver_f1a \
  chamados.tests.test_e3_c8b_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  chamados.tests.test_bug_par_volta \
  chamados.tests.test_bug_par_projetado \
  chamados.tests.test_e4c_f5_c4_red \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

LEI-AKITA: origem=app/colaboradores/views.py:220, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142, quem-mais-le=app/escala/folgas.py:102 e app/colaboradores/views.py:315, juizes novos=0, padrao=Single Writer Principle

## Mutantes isolados sobre a cópia entregue

A mordida indicada é a esperada para o Code, com execução integral [nao verificado].

### M1 — Recolocar K6 no Resolver

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -274,5 +274,5 @@
             if motivo:
                 return False, motivo
-        elif colaborador.empresa_id is not None:
+        if colaborador.empresa_id is not None:
             _, fim = janela_atual(data, colaborador.empresa)
             if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M2 — Conservar K6 na validação avulsa

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -815,5 +815,5 @@
             return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
         # A guarda K6 das metades de intervalo usa o dia da principal.
-        _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
+        _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
```

### M3 — Conservar K6 na materialização

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -2155,5 +2155,5 @@

     # A metade de intervalo em competência entregue fica como estava antes de qualquer carimbo.
-    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True, ato_humano=ato_humano)
+    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True)
     if _entregue:
         erros.append('Pergunta #%s: %s' % (p.pk, _entregue))
```

### M4 — Ocultar Validar após o TXT

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -124,5 +124,5 @@
             opcao['motivo'] = 'Aguardando resposta do colaborador.'
         else:
-            aplicacao = estado_aplicacao_pergunta(p.disputa, p, ato_humano=True) or {}
+            aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
             valida = any(a['acao'] == VALIDAR and a['de'] == ADMIN for a in marco['acoes'])
             aplicavel = aplicacao.get('estado') in ('aplicavel', 'ja_satisfeita')
```

### M5 — Conservar K6 na carga humana da tarefa

Mordida esperada em `app/chamados/tests/test_e3_c8b_sem_banco.py:479`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -610,5 +610,5 @@

         def _ler_exportadas(self, pares):
-            if self._ato_humano:
+            if False:
                 from ponto.services.fechamento import motivo_que_barra_ato_humano
                 return {(c.pk, dia) for c, dia in pares if motivo_que_barra_ato_humano(c, dia)}
```

### M6 — Conservar F6 no escritor da batida humana

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -1717,5 +1717,5 @@
             # A opção controla exclusivamente F6 no escritor da batida. O ato
             # individual já conferiu os três fechos também no dia civil acima.
-            fato_de_chao=ato_humano,
+            fato_de_chao=False,
             data_turno=_dia_de_turno_da_pergunta(p),
             aprovada=True,
```

### M7 — Suprimir julgamento da célula após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -328,5 +328,4 @@
             if ato_humano and resultado['ok']:
                 from ponto.services.cartorio import julgar_celula
-                julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
                 _, fim = janela_atual(data, colaborador.empresa)
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M8 — Suprimir efeito mensal da validação

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -332,6 +332,5 @@
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
                     from ponto.services.fechamento import recalcular_por_evento
-                    recalcular_por_evento(colaborador, data, motivo='resposta validada #%s' % p.pk,
-                                          ato_humano=True)
+                    pass
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
         if acao not in ('aprovar_justificativa', 'materializar_saida'):
```

### M9 — Suprimir retrato de DiaPago

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2253,5 +2253,4 @@
             from ponto.services.dia_pago import retratar_exportada
             no_atomic_do_ato = True
-            apos_lavra = retratar_exportada

     if no_atomic_do_ato:
```

### M10 — Dispensar tranca

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:291`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2015,5 +2015,5 @@
     empresa_id = colaborador.empresa_id
     if competencia_trancada(empresa_id, mes, ano):
-        return 'Competência %02d/%s trancada.' % (mes, ano)
+        return ''
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
```

### M11 — Dispensar holerite próprio

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:297`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2017,5 +2017,5 @@
         return 'Competência %02d/%s trancada.' % (mes, ano)
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
-        return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
+        return ''
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
         return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
```

### M12 — Dispensar GUARDA_COMPETENCIA

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:307`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2019,5 +2019,5 @@
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
-        return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
+        return ''
     return ''

```

### M13 — Recolocar guarda antiga na edição do feriado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:224`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3702,5 +3702,5 @@
     barrados = []
     r = editar_dia(colab, data, True, autor=request.user, motivo='feriado vira dia de trabalho: %s' % motivo,
-                   barrados=barrados, agora=agora, so_se_folga=True, ato_humano=True)
+                   barrados=barrados, agora=agora, so_se_folga=True)
     if r == 'editada':
         return resposta_acao(request, tipo='sucesso', volta_padrao=volta_padrao,
```

### M14 — Oferecer feriado barrado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:322`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -843,5 +843,5 @@
         if feriado_em_folga:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto_feriado = motivo_que_barra_ato_humano(colaborador, data)
+            veto_feriado = ''
         dias.append({
             'data': data,
```

### M15 — Conservar célula antiga após declaração avulsa de folga

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:137`.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -364,5 +364,5 @@
             n = regenerar_celulas_vinculo(
                 ec, desde, desde, autor=autor, motivo=_motivo, hoje=hoje,
-                barrados=barrados, rejulgar=(desde,), estender_horizonte=False, ato_humano=True)
+                barrados=barrados, rejulgar=(desde,), estender_horizonte=False)
             if barrados:
                 raise ValueError('; '.join(b['texto'] for b in barrados))
```

### M16 — Suprimir efeito mensal da folga avulsa

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:239`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -485,5 +485,5 @@
     # (`editar_dia`), num sitio so (`_o_chao_do_dia_mudou`, logo abaixo desta funcao).
     _o_chao_do_dia_mudou(ec.colaborador, _tocadas, hoje=hoje,
-                         recalculo=recalculo and not recalculo_no_outbox, julgados=julgados,
+                         recalculo=recalculo and not recalculo_no_outbox and not ato_humano, julgados=julgados,
                          apos_julgar=apos_julgar, ja_julgados=_dias_julgados,
                          recalculo_no_outbox=recalculo_no_outbox,
```

### M17 — Liberar lote de declarações

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:334`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -112,5 +112,5 @@
         if veto:
             return veto
-        if not ato_humano:
+        if False:
             mes, ano = competencia_do_fato(colaborador, data)
             if competencia_entregue(colaborador.empresa_id, mes, ano):
```

### M18 — Liberar K6 no lote e passivo do intervalo

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463` e `app/chamados/tests/test_bug_par_volta.py:582`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -883,5 +883,5 @@
     # CORTE-BUG-PAR-FORA163: K6 usa o DIA DO FATO, nunca o instante overnight (`competencia_do_fato`).
     for p in perguntas:
-        if ato_humano and p is not None:
+        if p is not None:
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
```

### M19 — Autor basta para regenerar exportada

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:334`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -249,5 +249,5 @@
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra or ato_humano:
+    if apesar_da_lavra or ato_humano or autor is not None:
         _exp = []
     else:
```

### M20 — Estender o ato ao dia seguinte

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:314`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -178,4 +178,6 @@
                        or not transaction.get_connection().in_atomic_block):
         raise ValueError('A relavra avulsa exige o único dia do ato, no atomic do escritor.')
+    if ato_humano:
+        ate += datetime.timedelta(days=1)
     # VINCULO SEM VIGENCIA DECLARADA NAO SE REGENERA (E4-REGENERAR-VINCULO-SEM-VIGENCIA = (b), aval Ronald
     # 25/10 17:2x). Desativado SEM `data_fim` nao diz ate quando valeu; regenera-lo pela vigencia da juiza
```

### M21 — Sobrescrever primeiro TXT

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:246`.

```diff
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -180,4 +180,5 @@
         # do TXT (consulta futura / regerar copia identica). reexportacao=True
         # marca as geradas apos a primeira da competencia.
+        cls.objects.filter(empresa=empresa, mes=mes, ano=ano).update(conteudo=conteudo, hash_sha256=hash_novo)
         obj = cls.objects.create(
             empresa=empresa, mes=mes, ano=ano,
```

### M22 — Estender autorização avulsa ao aceite compartilhado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:351`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -813,5 +813,5 @@
         # O199: o aceite de folga decide o dia pela porta própria.
         if _e_aceite_de_folga(perg):
-            return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
+            return _aceitar_a_folga(perg, autor, request, ato_humano=True)
         # A guarda K6 das metades de intervalo usa o dia da principal.
         _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
```

### M23 — Dispensar competência civil do plantio overnight

Falha de asserção reproduzida em memória em `app/ponto/tests/test_resolver_f1a.py:492`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -940,6 +940,4 @@
             # por competencia_do_fato, inclusive na virada da janela.
             _msg = motivo_que_barra_ato_humano(colaborador, dia_turno)
-            if not _msg and competencia_do_instante(colaborador, t) != competencia_do_instante(colaborador, dia_turno):
-                _msg = motivo_que_barra_ato_humano(colaborador, t)
         else:
             _msg = competencia_fechada(colaborador, t, data_turno=_dia_de_turno_da_pergunta(p))
```

### M24 — Oferecer calendário barrado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:164`.

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -315,5 +315,5 @@
         planos = alcance_calendarios_de_folga(escala_ativa,

[truncado em 20000 de 23359 caracteres]

## 21/12 22:58 · sessao 8261d0153212 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: sessao executar a sonda apos o recalculo | onde: app/ponto/services/fechamento.py:991

## Critério e segurança da leitura

- **Competência:** `janela_fechamento`, respeitando o corte de cada empresa. `app/ponto/janelas.py:21-69`
- **Universo:** pares colaborador-competência de `FechamentoMensal`, conforme a frota do anexo x_1. `app/ponto/models.py:403-490`
- **Carimbo:** sua presença delimita o universo histórico do laudo. A duração é calculada pelo DNA, pelas batidas e pelo recorte efetivo recebido na entrada da decisão. `app/ponto/motor_calculo_v2.py:2087-2148`
- **Dia das batidas:** `dia_das_batidas`, pela autoridade do turno. `app/ponto/turnos.py:3027-3052`
- **Rubricas gravadas:** leitura direta do `DiaPago` versão `motor`. `app/ponto/services/dia_pago.py:198-299,373-396`

**Pode rodar em PROD por leitura pura.** A sonda utiliza a alimentação real do fechamento e interrompe deliberadamente sua execução depois da apuração das fatias, em memória. A chamada também recebe `somente_leitura=True` e `lavrar_dias_pagos=False`. A escrita do mensal e a lavratura estão em etapas posteriores. `app/ponto/services/fechamento.py:746,991-994,1371-1385,1441-1486`

A execução efetiva em PROD e a reprodução numérica dos oito dias estão [nao verificado].

## Sonda — quatro partes, um único script

```python
# PARTE 1/4 — Configuração, identificação e saída.

import json
import logging
import math
import traceback
from collections import defaultdict
from datetime import date, timedelta
from pathlib import Path
from unittest.mock import patch
from functools import wraps

from django.db import connection, transaction
from django.utils import timezone

from escala.models import CelulaDia, EscalaColaborador
from ponto import juiz_batida
from ponto.janelas import janela_fechamento
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import fechamento
from ponto.turnos import (
    TETO_PAUSA_SEGUNDOS,
    batidas_apuraveis,
    dia_das_batidas,
    turnos_do_colab,
)

ANO = 2026
MESES = (11, 12)
SEIS_HORAS = timedelta(hours=6)
UM_MINUTO = timedelta(minutes=1)

# Os oito dias do anexo x_2, pela competência indicada no laudo.
LAUDO = {
    11: {
        (174, date(2026, 11, 14)),
        (220, date(2026, 11, 10)),
        (220, date(2026, 11, 12)),
        (820, date(2026, 11, 3)),
    },
    12: {
        (474, date(2026, 12, 17)),
        (727, date(2026, 11, 25)),
        (922, date(2026, 12, 15)),
        (220, date(2026, 12, 19)),
    },
}

resumo = {
    mes: {
        "pares": 0,
        "pares_apurados": 0,
        "carimbados": set(),
        "achados": set(),
        "erros": 0,
    }
    for mes in MESES
}

contexto = {}
erros = 0
excecoes_vistas = []


class ErroSonda(RuntimeError):
    pass


class FimCaptura(Exception):
    pass


def emitir(**registro):
    print(
        "JSONDUMP " + json.dumps(
            registro, sort_keys=True, allow_nan=False
        ),
        flush=True,
    )


def erro(exc=None, *, origem=None):
    global erros

    if exc is not None:
        if any(exc is anterior for anterior in excecoes_vistas):
            return
        excecoes_vistas.append(exc)

    erros += 1
    mes = contexto.get("comp")
    if mes in resumo:
        resumo[mes]["erros"] += 1

    quadros = traceback.extract_tb(exc.__traceback__) if exc else []
    quadro = quadros[-1] if quadros else None

    emitir(
        tipo="erro",
        **contexto,
        origem=origem,
        classe=type(exc).__name__ if exc else "LogError",
        arquivo=Path(quadro.filename).name if quadro else None,
        linha=quadro.lineno if quadro else None,
        mensagem=str(exc) if isinstance(exc, ErroSonda) else None,
    )


def vigiar(fn):
    @wraps(fn)
    def chamada(*args, **kwargs):
        try:
            return fn(*args, **kwargs)
        except Exception as exc:
            erro(exc, origem=fn.__qualname__)
            raise
    return chamada


def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        erro(exc, origem="SQL")
        raise


def log_sanitizado(logger, registro):
    # Registra falhas internas sem publicar mensagens nominais.
    origem = f"{registro.module}:{registro.lineno}"
    if registro.levelno >= logging.ERROR:
        exc = registro.exc_info[1] if registro.exc_info else None
        erro(exc, origem=origem)
    elif registro.levelno >= logging.WARNING:
        emitir(tipo="aviso", **contexto, origem=origem)


def instante(dt):
    return localizar(dt).isoformat() if dt is not None else None


def minuto_local(dt):
    return localizar(dt).replace(second=0, microsecond=0)


def minutos(a, z):
    return (localizar(z) - localizar(a)).total_seconds() / 60


def batida_json(b, mapa):
    dia = mapa.get(b.pk)
    return {
        "batida_id": b.pk,
        "tipo": b.tipo,
        "hora_local": instante(b.timestamp),
        "dia_turno": dia.isoformat() if dia else None,
    }


# PARTE 2/4 — Captura da apuração real, exclusivamente em memória.

def apurar(mes, cid, agora):
    original_apurar = fechamento.apurar_por_fatia
    original_pausa = MotorBase._pausa_pre_assinalada

    captura = {}
    chamadas = {}

    def observar_pausa(motor, periodo, intervalos, dia, e, s):
        # Conserva os argumentos da decisão antes da publicação.
        # motor_calculo_v2.py:3120-3128,3580-3595
        chamadas[id(periodo)] = (
            periodo, dia, localizar(e), localizar(s), motor._ec
        )
        return original_pausa(motor, periodo, intervalos, dia, e, s)

    def observar_apuracao(colab, ini, fim, *args, **kwargs):
        apuracao = original_apurar(colab, ini, fim, *args, **kwargs)
        captura.update(
            colab=colab,
            ini=ini,
            fim=fim,
            resultado=apuracao.resultado,
        )
        # fechamento.py:991-994
        raise FimCaptura()

    with (
        patch.object(
            MotorBase, "_pausa_pre_assinalada", observar_pausa
        ),
        patch.object(
            fechamento, "apurar_por_fatia", observar_apuracao
        ),
    ):
        try:
            fechamento.recalcular_fechamento_mes(
                mes, ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=agora,
            )
        except FimCaptura:
            pass

    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("apuracao ausente")

    colab = captura["colab"]
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)

    if (ini, fim) != (captura["ini"], captura["fim"]):
        raise ErroSonda("janela diverge da apuracao")

    resultado = captura["resultado"]
    dias = defaultdict(list)

    for p in resultado.periodos + resultado.periodos_ft:
        # Exclusivamente presença do carimbo para o censo.
        # motor_calculo_v2.py:2147
        if p.pausa_pre_assinalada_min is None:
            continue

        dia = resultado.dia_da_jornada[id(p)]
        if not ini <= dia <= fim:
            raise ErroSonda("carimbo fora da competencia")

        chamada = chamadas[id(p)]
        if chamada[1] != dia:
            raise ErroSonda("dia do carimbo diverge da jornada")

        dias[dia].append(chamada)

    return colab, ini, fim, dias


# PARTE 3/4 — Batidas, pausa independente e dinheiro lavrado.

def marca_da_ata(colab, dt):
    alvo = minuto_local(dt)
    marcas = [
        b for b in batidas_apuraveis(
            colab, alvo, alvo + UM_MINUTO
        )
        if minuto_local(b.timestamp) == alvo
    ]
    if len(marcas) != 1:
        raise ErroSonda("luz da ata sem batida apuravel unica")
    return marcas[0]


def identificar(colab, dia):
    cel = CelulaDia.objects.select_related(
        "escala_geradora__tipo_escala"
    ).get(colaborador_id=colab.pk, data=dia)

    ec = cel.escala_geradora
    if ec is None:
        raise ErroSonda("dia carimbado sem geradora")

    # As bordas vêm da ata, com data e hora local.
    # juiz_batida.py:225-236,344-360
    ata = juiz_batida.periodos_do_dia(
        cel, ec.tipo_escala, com_intervalo=False
    )

    if (
        ata["desalinhado"]
        or ata["em_aberto"]
        or not ata["entrada"]
        or not ata["saida"]
    ):
        raise ErroSonda("ata sem bordas validas")

    saida_real = marca_da_ata(colab, ata["saida"])
    s = localizar(saida_real.timestamp)

    # A própria marca da saída fica excluída.
    # A busca atravessa meia-noite e fronteira de competência.
    posteriores = [
        b for b in batidas_apuraveis(
            colab, s, s + SEIS_HORAS
        ).order_by("timestamp", "pk")
        if localizar(b.timestamp) > s
    ]

    if not posteriores:
        return None

    return cel, ec, ata, saida_real, posteriores


def geometria(colab, dia, dados, chamadas, ini, fim):
    cel, ec, ata, saida_real, posteriores = dados
    entrada_real = marca_da_ata(colab, ata["entrada"])
    s = localizar(saida_real.timestamp)

    # Autoridade do vínculo sobre o DNA da célula.
    # escala/models.py:1245-1285,1313-1355
    cels = {(colab.pk, dia): cel}
    dna = cel.dna or {}

    if not dna.get("marcos"):
        raise ErroSonda("carimbado sem marcos no DNA")

    hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=cels)
    pausas = ec.pausas_do_dia(dia, celulas=cels)

    if not hi or not hf or not pausas:
        raise ErroSonda("pausa fixa ausente do DNA")

    # A data dos marcos, inclusive os da madrugada,
    # vem da função real do gerador.
    # gerar_celulas.py:36-70
    luzes = montar_lampadas(dia, hi, hf, pausas=pausas)
    marcos = {
        luz["chave"]: localizar(
            __import__("datetime").datetime.fromisoformat(
                luz["instante"]
            )
        )
        for luz in luzes
    }

    janelas = [
        (marcos[a], marcos[z])
        for a, z in CelulaDia.PARES_PAUSA_DNA
        if a in marcos and z in marcos
    ]

    if (
        len(janelas) != len(pausas)
        or any(a >= z for a, z in janelas)
        or any(z > a for (_, z), (a, _) in zip(janelas, janelas[1:]))
    ):
        raise ErroSonda("geometria invalida da pausa do DNA")

    cadastrado = sum(minutos(a, z) for a, z in janelas)

    # Interseção aritmética das janelas do DNA com as pontas
    # efetivas recebidas pela decisão, para cada par carimbado.
    # motor_calculo_v2.py:2145-2148,2197-2208,3136-3152,3601-3608
    tirou = 0.0
    recortes = []

    for _, _, e, z, ec_do_par in chamadas:
        if ec_do_par is None or ec_do_par.pk != ec.pk:
            raise ErroSonda("vinculo do par diverge da celula")

        desconto = sum(
            max(0.0, minutos(max(a, e), min(b, z)))
            for a, b in janelas
        )
        tirou += desconto
        recortes.append({
            "entrada_efetiva": instante(e),
            "saida_efetiva": instante(z),
            "desconto_min": desconto,
        })

    mapa = dia_das_batidas(colab, ini, fim + timedelta(days=2))
    pks_dia = [pk for pk, d in mapa.items() if d == dia]

    batidas_dia = list(
        batidas_apuraveis(colab)
        .filter(pk__in=pks_dia)
        .order_by("timestamp", "pk")
    )

    # Vão até a primeira marca e até a entrada de outro
    # trecho reconhecido pelo juiz, inclusive com tipos trocados.
    turnos = turnos_do_colab(
        colab, dia, dia + timedelta(days=2)
    )

    entradas = sorted(
        localizar(t.entrada.timestamp)
        for t in turnos
        if t.entrada is not None
        and s < localizar(t.entrada.timestamp) <= s + SEIS_HORAS
    )

    vao_primeira = minutos(s, posteriores[0].timestamp)
    vao_trecho = minutos(s, entradas[0]) if entradas else None

    return {
        "entrada_real_da_ata": instante(entrada_real.timestamp),
        "batidas_dia": [batida_json(b, mapa) for b in batidas_dia],
        "batidas_ate_6h_depois": [
            batida_json(b, mapa) for b in posteriores
        ],
        "pausa_cadastrada": [
            {"inicio": instante(a), "fim": instante(z)}
            for a, z in janelas
        ],
        "pausa_cadastrada_min": cadastrado,
        "pausa_cadastrada_tirou_min": tirou,
        "recortes": recortes,
        "vao_ate_primeira_batida_min": vao_primeira,
        "primeira_batida_dentro_teto": (
            vao_primeira * 60 <= TETO_PAUSA_SEGUNDOS
        ),
        "vao_entre_trechos_min": vao_trecho,
        "vao_entre_trechos_dentro_teto": (
            vao_trecho * 60 <= TETO_PAUSA_SEGUNDOS
            if vao_trecho is not None else None
        ),
        "teto_pausa_min": TETO_PAUSA_SEGUNDOS / 60,
    }


def dinheiro(cid, mes, dia):
    # Leitura do que ficou gravado depois do recálculo.
    # ponto/models.py:312-340,374-383
    linha = DiaPago.objects.get(
        colaborador_id=cid,
        mes=mes,
        ano=ANO,
        data=dia,
        tipo=DiaPago.TIPO_DIA,
        versao="motor",
    )

    campos = {
        "trabalhado": "horas_trabalhadas",
        "adicional_noturno": "horas_noturnas",
        "atraso": "horas_atraso",
        "saida_antecipada": "horas_saida_antecipada",
        "intra": "horas_intra_indenizada",
    }

    valores = {}

    for nome, campo in campos.items():
        valor = float(getattr(linha, campo)) * 60
        if not math.isfinite(valor):
            raise ErroSonda("rubrica nao finita")
        valores[nome] = valor

    return {
        "motor_gravado_min": valores,
        "lavrado_em": instante(linha.lavrado_em),
    }


# PARTE 4/4 — Transação, frota e consolidação.

def executar():
    if not connection.get_autocommit():
        raise ErroSonda("sessao precisa iniciar em autocommit")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SHOW transaction_read_only")
            if cursor.fetchone()[0] != "on":
                raise ErroSonda("transacao nao esta READ ONLY")

            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()

        agora = timezone.now()

        frota = list(
            FechamentoMensal.objects.filter(
                ano=ANO, mes__in=MESES
            ).order_by("colaborador_id", "mes")
            .values_list("colaborador_id", "mes")
        )

        emitir(
            tipo="inicio",
            banco=banco,
            schema=schema,
            ano=ANO,
            meses=MESES,
            agora=instante(agora),
            pares=len(frota),
            leitura="READ ONLY",
        )

        if not frota:
            raise ErroSonda("frota vazia")

        for cid, mes in frota:
            contexto.clear()
            contexto.update(
                id=cid, comp=mes, etapa="apuracao"
            )
            r = resumo[mes]
            r["pares"] += 1

            try:
                with transaction.atomic():
                    colab, ini, fim, dias = apurar(mes, cid, agora)
            except Exception as exc:
                erro(exc)
                continue

            r["pares_apurados"] += 1
            r["carimbados"].update((cid, d) for d in dias)

            for dia, chamadas in sorted(dias.items()):
                contexto.update(
                    dia=dia.isoformat(), etapa="identificacao"
                )

                try:
                    with transaction.atomic():
                        dados = identificar(colab, dia)
                except Exception as exc:
                    erro(exc)
                    continue

                if dados is None:
                    continue

                chave = (cid, dia)
                r["achados"].add(chave)

                registro = {
                    "tipo": "dia",
                    "id": cid,
                    "comp": mes,
                    "dia": dia.isoformat(),
                    "saida_ata": instante(dados[2]["saida"]),
                    "saida_real_da_ata": instante(dados[3].timestamp),
                    "novo": chave not in LAUDO[mes],
                    "geometria": "[nao verificado]",
                    "lavra": "[nao verificado]",
                }

                contexto["etapa"] = "geometria"
                try:
                    with transaction.atomic():
                        registro["geometria"] = geometria(
                            colab, dia, dados, chamadas, ini, fim
                        )
                except Exception as exc:
                    erro(exc)

                contexto["etapa"] = "DiaPago"
                try:
                    with transaction.atomic():
                        registro["lavra"] = dinheiro(cid, mes, dia)
                except Exception as exc:
                    erro(exc)

                emitir(**registro)

        transaction.set_rollback(True)


def lista_dias(chaves):
    return [
        {"id": cid, "dia": dia.isoformat()}
        for cid, dia in sorted(chaves)
    ]


try:
    with (
        patch.object(logging.Logger, "callHandlers", log_sanitizado),
        patch.object(
            juiz_batida,
            "periodos_do_dia",
            vigiar(juiz_batida.periodos_do_dia),
        ),
        patch.object(
            EscalaColaborador,
            "marcos_do_dia",
            vigiar(EscalaColaborador.marcos_do_dia),
        ),
        patch.object(
            EscalaColaborador,
            "pausas_do_dia",
            vigiar(EscalaColaborador.pausas_do_dia),
        ),
        connection.execute_wrapper(vigiar_sql),
    ):
        executar()
except Exception as exc:
    erro(exc, origem="fatal")
finally:
    contexto.clear()
    final = {}

    for mes, r in resumo.items():
        achados = r["achados"]
        pessoas = {cid for cid, _ in achados}

        final[mes] = {
            "pares": r["pares"],
            "pares_apurados": r["pares_apurados"],
            "dias_carimbados": len(r["carimbados"]),
            "dias": len(achados),
            "pessoas_distintas": len(pessoas),
            "dias_novos": lista_dias(achados - LAUDO[mes]),
            "dias_do_laudo_nao_encontrados": lista_dias(
                LAUDO[mes] - achados
            ),
            "mais_de_10_pessoas": len(pessoas) > 10,
            "erros": r["erros"],
        }

    emitir(
        tipo="resumo",
        por_competencia=final,
        dias=sum(s["dias"] for s in final.values()),
        dias_carimbados=sum(
            s["dias_carimbados"] for s in final.values()
        ),
        parei_comp11=final[11]["mais_de_10_pessoas"],
        erros=erros,
    )

    print(f"FIM-DA-SONDA erros={erros}", flush=True)

if erros:
    raise SystemExit(2)
```

## Leitura do resultado

- `dias_carimbados` é o denominador correspondente aos 950 do laudo. Sua igualdade depois do recálculo está [nao verificado].
- `dias_novos` identifica os acréscimos à lista do DP por competência, conforme o item (4) do anexo x_3. [nao verificado]
- O vão até a primeira batida aparece mesmo quando o juiz ainda não reconhece um segundo trecho. O teto vem da constante de 3 horas da casa. `app/ponto/turnos.py:389,1864-1881`
- A comparação de seis horas usa o instante da batida real que acendeu a saída da ata, cuja resolução é de um minuto. A implementação exata desse limite na sonda anterior está [nao verificado]. `app/ponto/juiz_batida.py:89-120`

**Decisão operacional conforme x_3:** acrescentar os novos dias da competência 11 à lista do DP. Acima de dez pessoas distintas nessa competência, **PAREI !** com os números. O resultado de PROD permanece [nao verificado].

Sonda entregue como texto para `r.md`, respeitando a restrição de somente leitura.

## 21/12 22:56 · sessao 9dd04fc0a5dc · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: liberar borda1 para a juncao cb1 conforme o aval | onde: bin/tests/test_hook_stop_borda.sh:659-670

**Bloqueia 0.** O bloqueio 1 do laudo anterior foi sanado dentro do escopo autorizado. (`CLAUDE.md:166-173`, `bin/tests/test_hook_stop_borda.sh:657-670`)

**1. Morte indevida dos dois mutantes**

- Atraso antes da primeira abertura deixa zero registros. Durante a primeira leitura, deixa apenas um. Ambos reprovam. (`bin/tests/test_hook_stop_borda.sh:634-639,659-661`)
- Recibo ausente, irregular ou com conteúdo diferente das duas linhas exatas reprova. (`bin/tests/test_hook_stop_borda.sh:659-661`)
- Recibo de outra execução ou rodada fica isolado pela pasta individual dentro de uma raiz temporária nova. (`bin/tests/test_hook_stop_borda.sh:609,675,888-896,947-956`)
- O escritor do FIFO roda em Bash. A sonda está nos três interpretadores Python do painel. (`bin/tests/test_hook_stop_borda.sh:229-233,630-641`)
- Cada chamada ao leitor realiza uma única abertura do BACKLOG. (`bin/hook_stop_fila1.py:203-229`)

**2. Fidelidade da sonda**

O evento de auditoria corresponde à chamada real de `open` sobre o caminho do BACKLOG. O recibo é gravado e fechado antes da abertura bloqueante. Isso permite registrar a segunda tentativa mesmo quando o FIFO prende o painel. (`bin/tests/test_hook_stop_borda.sh:627-641`)

As duas costuras continuam retirando exclusivamente o argumento `_back`, provocando a releitura pelo juiz original. (`bin/tests/test_hook_stop_borda.sh:722-725`, `bin/hook_stop_fila1.py:370-380`)

**3. Falhas concomitantes e vermelho falso**

Qualquer FALHA adicional na saída do caso reprova pela comparação integral. Na execução correta do mutante preso no FIFO, as três mensagens são determinísticas, pois o painel só publica o arquivo ao terminar seus blocos. (`bin/tests/test_hook_stop_borda.sh:233-240,662-668`, `bin/handoff_sessao.sh:345-355`)

O conteúdo interno de `$A/out` está [nao verificado].

**4. Preservação do escopo**

- 18 casos, 18 controles e 46 mutantes preservados. (`bin/tests/test_hook_stop_borda.sh:691-800`, `x_1_delta.patch:1-4`)
- Esperas e teto de 300 segundos preservados. (`bin/tests/test_hook_stop_borda.sh:233,693-695`, `bin/suite_impacto_host.sh:18-48`)
- O delta fornecido toca exclusivamente o executor em `test_hook_stop_borda.sh`. Os três arquivos protegidos estão fora do delta. (`x_1_delta.patch:1-4`)

A comparação independente dos commits completos está [nao verificado], pois a cópia está sem metadados Git. [nao verificado]

**5. Outros 44 mutantes**

Os argumentos originais continuam individualmente entre aspas. Os dois novos argumentos são consumidos separadamente pelo Python. Com `handoff=0`, permanecem a substituição única, a compilação e a gravação anteriores. (`bin/tests/test_hook_stop_borda.sh:609-644,659-670`)

**Provas fornecidas**

| Execução | Resultado |
|---|---|
| Antes, com atraso | rc 0 |
| Depois, com atraso | rc 2 |
| Depois, sem atraso e com controle | rc 0 |

(`x_4_provas.txt:1-40`, `x_5_arnes.txt:11-18`)

A fila anterior dos 58 Stops com retorno ignorado segue destinada ao BACKLOG pelo aval, fora desta cura. (`bin/tests/test_hook_stop_borda.sh:60-61`, `x_3_aval.txt:8`)

Entrada efetiva no cb1 e registro no RELATO [nao verificado].

## 21/12 22:53 · sessao f381924f32d5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: registrar DESENHO e chamar opus final novo da b1 | onde: CLAUDE.md:208-210 [nao verificado]

## 1. LEI — alcance do corte

**O corte literal do Ronald basta.** O PRINCIPIO bloqueia dinheiro errado e regressão da volta. Ronald reconhece expressamente ambos e autoriza a exceção para a b1 `220d058f6`. A autoridade dessa decisão está na PARADA 3 e na L-117. (CLAUDE.md:162-167, CLAUDE.md:208-210, app/docs/LEIS.md:140, x_1_aval.txt:1-2)

O corte tem limites:

- Aceita exclusivamente o bloqueio 1 do laudo. Outro bloqueio continua sujeito ao PRINCIPIO. (x_1_aval.txt:4)
- Substitui o item (3) de x_2 e de x_3 neste caso. A pergunta da L-093 sobre o dia misto permanece aberta no BACKLOG. (x_1_aval.txt:1, app/docs/BACKLOG.md:2943)
- A cura exige novo `!`, RED nos dois dias provados e pouso antes do TXT da comp 12. (x_1_aval.txt:7, CLAUDE.md:189-192) [nao verificado]
- A resposta de desenho é coerente com a L-085, que atribui a jornada ao dia de início, e com a L-031/L-032 sobre o intervalo. (app/docs/LEIS.md:80, app/docs/LEIS.md:82, app/docs/LEIS.md:119)

## 2. Lista do DP — conferência dos números

Os oito dias do laudo estão contemplados no item (3). (x_1_aval.txt:5, x_4_laudo_b1.md:23-24, x_4_laudo_b1.md:38-42)

| Comp. | Colab | Dia | Conferência |
|---|---|---|---|
| 11 | col174 | 14/11 | 68,6 min de AN a menos, além de 60 min de trabalho |
| 11 | col220 | 10/11 | Conferir |
| 11 | col220 | 12/11 | 58,4 min de saída antecipada |
| 11 | col820 | 03/11 | Conferir |
| 12 | col474 | 17/12 | 60 min de trabalho a menos |
| 12 | col727 | 25/11 | Conferir |
| 12 | col922 | 15/12 | Conferir |
| 12 | col220 | 19/12 | Conferir |

Fontes: x_4_laudo_b1.md:23-42 e x_1_aval.txt:5.

**Dois ajustes de precisão no registro:**

- Os 58,4 min pertencem especificamente a 12/11. O valor de 10/11 está [nao verificado]. (x_4_laudo_b1.md:40-41)
- A competência 12 para 25/11 é compatível com a janela de apuração de 21 a 20. O corte efetivo de cada empresa está [nao verificado]. (app/ponto/janelas.py:22-33, app/ponto/janelas.py:48-69)

**Rubrica 0025 confirmada.** O export associa `adicional_noturno` a `fech.horas_noturnas`, identifica a rubrica 25 e completa o código com quatro dígitos. O cadastro efetivo da empresa em produção está [nao verificado]. (app/folha/export.py:447, app/folha/export.py:461, app/folha/export.py:849, app/folha/export.py:1154-1160)

## 3. Ordem de execução

A sequência é compatível com a lei viva, observadas as seguintes condições:

- Registrar o DESENHO e marcar a pergunta RESPONDIDA. A linha proposta tem o formato aceito pelo B3. (.claude/skills/paradas-e-avais/SKILL.md:20-39, bin/disjuntor.py:1122-1145)
- Inteira certificada da b1, opus final novo aprovando a árvore, pouso da b1 e REV1 pelos seus respectivos portões. (.claude/skills/cura-e-selos/SKILL.md:50-57)
- Recálculo pelas condições vigentes de DINHEIRO. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20-39)
- Repetir a contagem pela regra, incluir dias novos na lista da comp 11, parar acima de dez pessoas e citar as duas listas no PODE-EMITIR. (x_1_aval.txt:6, x_1_aval.txt:10, app/docs/BACKLOG.md:1774)

## 4. Divergência de LEI restante

**Nenhuma no texto do aval.** A exceção é literal, delimitada e acompanhada de destino obrigatório para a cura. (CLAUDE.md:31-32, CLAUDE.md:208-210, x_1_aval.txt:1-10)

**Encaixe técnico pendente:** atualizar o BACKLOG com a cura do motor, preservando o saldo do calculador e a pergunta da L-093. (app/docs/BACKLOG.md:2943, x_1_aval.txt:7)

Os 26 pares colaborador-mês sem fechamento, a certificação efetiva da inteira, o resultado do novo opus e a contagem pós-recálculo permanecem [nao verificado].

## 21/12 22:53 · sessao dd255037cc20 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: Code executa RED, recorte e mutantes | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135

## Entrega t2

**Folga genérica avulsa pelo chat construída**, da oferta à confirmação, com relavra da célula e do mensal no ato. A autorização alcança somente o dia declarado e utiliza a composição existente dos três fechos. `app/ponto/services/declarar_dia.py:98`, `app/escala/folgas.py:300`, `app/ponto/portas/celula.py:271`

O caso de origem possui agora duas variantes pelas views existentes, Plano de Folgas e declaração genérica. Ambas exigem a inclusão das pessoas no segundo TXT e a integridade do primeiro. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:132`, `:135`, `:167`

### RED e controles

- A folga genérica deve relavrar célula, mensal e DiaPago antes dos callbacks. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:149`
- Tranca, holerite publicado e guarda, inclusive quando surgem entre prévia e confirmação. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:212`, `:218`, `:228`
- Proteção do horizonte automático, lote e aceite sem autorização avulsa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:235`, `:255`, `:272`

Os 65 testes locais sem banco passaram. O ensaio adicional das funções extraídas da BASE e da cópia, com I/O dublado, reproduziu a diferença na relavra e nas recusas. `app/ponto/tests/test_resolver_f1a.py:460`, `app/chamados/tests/test_e3_c8b_sem_banco.py:480`, `app/escala/folgas.py:300`

A execução dos REDs com banco, dos mutantes, a identidade dos 959 dias e a certificação do Code permanecem [nao verificado].

### Portas pendentes

Pare na primeira porta concluída, conforme D12.

- Calendário. A opção padrão e o botão de confirmação estão incondicionais em template fora de ARQUIVOS. Completar oferta e escrita exige resolver esse alcance. `app/templates/colaboradores/partials/painel_vinculo.html:200`, `app/colaboradores/views.py:220`
- Demais ações do Resolver. `app/ponto/services/veredito_celula.py:263`
- Central, inclusive aceite avulso de folga. A entrada compartilhada precisa declarar explicitamente o ato. `app/chamados/services/acoes_disputa.py:19`
- Vínculo, revisão de par relâmpago e cobrança humana. `app/colaboradores/services/vinculo.py:199`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/ponto/services/cartorio.py:1430`

Troca, permuta e a autorização histórica do Plano de Folgas seguem o recorte D9/D10. `app/ponto/portas/celula.py:862`, `app/escala/folgas.py:409`

## Comando do recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  escala.tests.test_f3_beco1_cadastro_entrou \
  escala.tests.test_folga_alcanca_o_dia \
  ponto.tests.test_hx_regen_nao_toca_exportado \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_resolver_f1a \
  chamados.tests.test_e3_c8b_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  chamados.tests.test_bug_par_volta \
  chamados.tests.test_bug_par_projetado \
  chamados.tests.test_e4c_f5_c4_red \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

LEI-AKITA: origem=app/ponto/services/declarar_dia.py:195, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135, quem-mais-le=app/escala/folgas.py:263 e app/chamados/services/validacao.py:516, juizes novos=0, padrao=Single Writer Principle

## Mutantes isolados — t1 e t2

Cada bloco é um diff independente sobre a cópia entregue. A mordida indicada é a esperada, pendente da execução pelo Code.

### M1 — Recolocar K6 no Resolver

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -274,5 +274,5 @@
             if motivo:
                 return False, motivo
-        elif colaborador.empresa_id is not None:
+        if colaborador.empresa_id is not None:
             _, fim = janela_atual(data, colaborador.empresa)
             if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M2 — Conservar veto K6 na validação

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -815,5 +815,5 @@
             return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
         # A guarda K6 das metades de intervalo usa o dia da principal.
-        _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
+        _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
```

### M3 — Liberar validação e barrar materialização

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -2155,5 +2155,5 @@
 
     # A metade de intervalo em competência entregue fica como estava antes de qualquer carimbo.
-    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True, ato_humano=ato_humano)
+    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True)
     if _entregue:
         erros.append('Pergunta #%s: %s' % (p.pk, _entregue))
```

### M4 — Ocultar Validar depois do TXT

Mordida esperada na oferta em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -124,5 +124,5 @@
             opcao['motivo'] = 'Aguardando resposta do colaborador.'
         else:
-            aplicacao = estado_aplicacao_pergunta(p.disputa, p, ato_humano=True) or {}
+            aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
             valida = any(a['acao'] == VALIDAR and a['de'] == ADMIN for a in marco['acoes'])
             aplicavel = aplicacao.get('estado') in ('aplicavel', 'ja_satisfeita')
```

### M5 — Conservar K6 na carga da tarefa humana

Mordida esperada em `app/chamados/tests/test_e3_c8b_sem_banco.py:480`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -610,5 +610,5 @@
 
         def _ler_exportadas(self, pares):
-            if self._ato_humano:
+            if False:
                 from ponto.services.fechamento import motivo_que_barra_ato_humano
                 return {(c.pk, dia) for c, dia in pares if motivo_que_barra_ato_humano(c, dia)}
```

### M6 — Conservar F6 no escritor de batida

Mordida esperada no contrato da chamada do escritor em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -1717,5 +1717,5 @@
             # A opção controla exclusivamente F6 no escritor da batida. O ato
             # individual já conferiu os três fechos também no dia civil acima.
-            fato_de_chao=ato_humano,
+            fato_de_chao=False,
             data_turno=_dia_de_turno_da_pergunta(p),
             aprovada=True,
```

### M7 — Suprimir julgamento da célula após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -328,5 +328,4 @@
             if ato_humano and resultado['ok']:
                 from ponto.services.cartorio import julgar_celula
-                julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
                 _, fim = janela_atual(data, colaborador.empresa)
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M8 — Suprimir mensal após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -332,6 +332,5 @@
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
                     from ponto.services.fechamento import recalcular_por_evento
-                    recalcular_por_evento(colaborador, data, motivo='resposta validada #%s' % p.pk,
-                                          ato_humano=True)
+                    pass
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
         if acao not in ('aprovar_justificativa', 'materializar_saida'):
```

### M9 — Suprimir retrato do DiaPago

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2253,5 +2253,4 @@
             from ponto.services.dia_pago import retratar_exportada
             no_atomic_do_ato = True
-            apos_lavra = retratar_exportada
 
     if no_atomic_do_ato:
```

### M10 — Dispensar tranca

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:212`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2015,5 +2015,5 @@
     empresa_id = colaborador.empresa_id
     if competencia_trancada(empresa_id, mes, ano):
-        return 'Competência %02d/%s trancada.' % (mes, ano)
+        return ''
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
```

### M11 — Dispensar holerite próprio

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:218`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2017,5 +2017,5 @@
         return 'Competência %02d/%s trancada.' % (mes, ano)
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
-        return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
+        return ''
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
         return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
```

### M12 — Dispensar GUARDA_COMPETENCIA

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:228`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2019,5 +2019,5 @@
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
-        return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
+        return ''
     return ''
 
```

### M13 — Recolocar a guarda antiga na escrita do feriado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:224`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3702,5 +3702,5 @@
     barrados = []
     r = editar_dia(colab, data, True, autor=request.user, motivo='feriado vira dia de trabalho: %s' % motivo,
-                   barrados=barrados, agora=agora, so_se_folga=True, ato_humano=True)
+                   barrados=barrados, agora=agora, so_se_folga=True)
     if r == 'editada':
         return resposta_acao(request, tipo='sucesso', volta_padrao=volta_padrao,
```

### M14 — Oferecer o feriado quando barrado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:322`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -843,5 +843,5 @@
         if feriado_em_folga:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto_feriado = motivo_que_barra_ato_humano(colaborador, data)
+            veto_feriado = ""
         dias.append({
             'data': data,
```

### M15 — Conservar a barreira da célula após declarar folga

Mordida esperada no caso de origem em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135`.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -308,5 +308,5 @@
             n = regenerar_celulas_vinculo(
                 ec, desde, desde, autor=autor, motivo=_motivo, hoje=hoje,
-                barrados=barrados, rejulgar=(desde,), estender_horizonte=False, ato_humano=True)
+                barrados=barrados, rejulgar=(desde,), estender_horizonte=False)
             if barrados:
                 raise ValueError('; '.join(b['texto'] for b in barrados))
```

### M16 — Suprimir efeito mensal da relavra da folga

Mordida esperada nas asserções anteriores aos callbacks em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:149`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -485,5 +485,5 @@
     # (`editar_dia`), num sitio so (`_o_chao_do_dia_mudou`, logo abaixo desta funcao).
     _o_chao_do_dia_mudou(ec.colaborador, _tocadas, hoje=hoje,
-                         recalculo=recalculo and not recalculo_no_outbox, julgados=julgados,
+                         recalculo=recalculo and not recalculo_no_outbox and not ato_humano, julgados=julgados,
                          apos_julgar=apos_julgar, ja_julgados=_dias_julgados,
                          recalculo_no_outbox=recalculo_no_outbox,
```

### M17 — Liberar lote de declarações

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:255`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -112,5 +112,5 @@
         if veto:
             return veto
-        if not ato_humano:
+        if False:
             mes, ano = competencia_do_fato(colaborador, data)
             if competencia_entregue(colaborador.empresa_id, mes, ano):
```

### M18 — Liberar K6 no lote e passivo do intervalo

Mordida esperada no controle do lote em `app/ponto/tests/test_resolver_f1a.py:460` e no passivo em `app/chamados/tests/test_bug_par_volta.py:582`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -883,5 +883,5 @@
     # CORTE-BUG-PAR-FORA163: K6 usa o DIA DO FATO, nunca o instante overnight (`competencia_do_fato`).
     for p in perguntas:
-        if ato_humano and p is not None:
+        if p is not None:
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
```

### M19 — Admitir autor como autorização para regenerar exportada

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:255` e `app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -249,5 +249,5 @@
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra or ato_humano:
+    if apesar_da_lavra or ato_humano or autor is not None:
         _exp = []
     else:
```

### M20 — Estender autorização ao dia seguinte

Mordida esperada na comparação da célula vizinha em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:235`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -178,4 +178,6 @@
                        or not transaction.get_connection().in_atomic_block):
         raise ValueError('A relavra avulsa exige o único dia do ato, no atomic do escritor.')
+    if ato_humano:
+        ate += datetime.timedelta(days=1)
     # VINCULO SEM VIGENCIA DECLARADA NAO SE REGENERA (E4-REGENERAR-VINCULO-SEM-VIGENCIA = (b), aval Ronald
     # 25/10 17:2x). Desativado SEM `data_fim` nao diz ate quando valeu; regenera-lo pela vigencia da juiza
```

### M21 — Sobrescrever a fotografia anterior

Mordida esperada na comparação do PK, conteúdo e hash em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:167`.

```diff
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -180,4 +180,5 @@
         # do TXT (consulta futura / regerar copia identica). reexportacao=True
         # marca as geradas apos a primeira da competencia.
+        cls.objects.filter(empresa=empresa, mes=mes, ano=ano).update(conteudo=conteudo, hash_sha256=hash_novo)
         obj = cls.objects.create(
             empresa=empresa, mes=mes, ano=ano,
```

### M22 — Estender a autorização avulsa ao aceite compartilhado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:272`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -813,5 +813,5 @@
         # O199: o aceite de folga decide o dia pela porta própria.
         if _e_aceite_de_folga(perg):
-            return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
+            return _aceitar_a_folga(perg, autor, request, ato_humano=True)
         # A guarda K6 das metades de intervalo usa o dia da principal.
         _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
```

A mutação dos integrantes nominais das listas fechadas 163, 75 e 84 depende dos manifestos de produção, ausentes do dado fornecido. [nao verificado]

_6328 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
