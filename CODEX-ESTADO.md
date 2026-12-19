# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:08** · publicado em **19/12/2026 02:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:08 · sessao d57e7bb20d31 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code validar RED-CERTO, DIFF na sombra e opus final | onde: app/ponto/motor_calculo_v2.py:1803

## Entrega

- Os dois ramos da L-084 compartilham o publicador, com o dia do juiz e a causa `l084_do_dia`. `app/ponto/motor_calculo_v2.py:1803`, `:1843`, `:1871`.
- A publicação aguarda a pontualidade, inclusive a Zona 5 do turno partido. A posição original é preservada e cada dia recebe, no máximo, uma linha da janela. `app/ponto/motor_calculo_v2.py:1887`, `:3210`, `:3652`.
- Sem dia do juiz, o cálculo avulso conserva a recusa da janela e seu contador, sem publicar uma data civil em CADASTRO x REALIDADE. `app/ponto/motor_calculo_v2.py:1873`.
- A asserção do col1023 exige exatamente `[(dia, -280.0, 280.0)]`. `conferir_main` permanece intacto. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231`, `:260`.

A sintaxe dos três arquivos, o `git diff --check` e a aplicabilidade dos cinco mutantes foram conferidos. A certificação da suíte, dos REDs e do DIFF na sombra permanece pendente do Code [nao verificado]. [nao verificado]

**LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_janela_do_dia (primeiro ramo L-084), testemunha=_cadastro_nao_descreve ja julgado, RED=test_col1023_duas_datas, quem-mais-le=cxr_na_lista, espelho, janela_he, e6_oraculo, juizes novos=0, padrao=juiz unico**

## REDs esperados na base

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_col1023_duas_datas` | Lista vazia nas duas datas. `test_intervalo_nucleo_motor_f2.py:260` |
| `test_precedencia_da_pontualidade_e_janela_desligada` | Falta a publicação da janela quando a pontualidade suprime o marco de saída. `test_l084_acusa_com_dia.py:65` |
| `test_dois_pares_recusados_publicam_uma_vez_no_dia` | Os dois pares recusados pelo primeiro ramo deixam a lista vazia. `test_l084_acusa_com_dia.py:85` |
| `test_dia_do_juiz_na_madrugada_e_chamador_sem_mapa` | Falta a linha correspondente à jornada da véspera. `test_l084_acusa_com_dia.py:112` |
| `test_uma_ponta_so_longe_e_relato_sem_pendencia_de_he` | Falta a linha nova que será entregue ao leitor `pontas_do_relato`. `test_l084_acusa_com_dia.py:137` |

Os controles de pontualidade, janela desligada, ponta única e cálculo avulso estão incluídos nesses testes. Resultados de execução [nao verificado]. [nao verificado]

## Mutantes RED-CERTO

Cada bloco aplica independentemente sobre a entrega.

**M1 — Sem publicação do primeiro ramo.** Deve morrer `test_col1023_duas_datas` (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1800,8 +1800,6 @@
                         self._janela_fora_por_l084.append(dia)
                 except AttributeError:
                     self._janela_fora_por_l084 = [dia]
-                self._registrar_l084_da_janela(_dia_t, entrada, saida, _marco(entrada, hi, _dia_t),
-                                              m_saida, _dist_e, _dist_s)
                 return None
         # BO-B causa (b) -- A L-084 E DO DIA, NAO DO PAR (`!` Ronald 23/10 13:0x, LITERAL: "corte na janela
         # da escala em dia L-084"). O teste de cima julga as pontas DESTE par, e no dia de pares partidos o [nao verificado]
```

**M2 — Sem guarda da pontualidade.** Deve morrer `test_precedencia_da_pontualidade_e_janela_desligada` pela publicação excedente (`app/ponto/tests/test_l084_acusa_com_dia.py:65`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1892,8 +1892,6 @@
                              if 'causa' not in linha and 'delta_entrada_min' in linha}
         inseridos = 0
         for posicao, linha in self._l084_do_dia_pendentes:
-            if linha['dia'] in dias_pontualidade:
-                continue
             self._cadastro_x_realidade.insert(posicao + inseridos, linha)
             inseridos += 1
         self._l084_do_dia_pendentes.clear()
```

**M3 — Sem unicidade por dia.** Deve morrer `test_dois_pares_recusados_publicam_uma_vez_no_dia` pela duplicação (`app/ponto/tests/test_l084_acusa_com_dia.py:85`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1875,8 +1875,6 @@
         pendentes = getattr(self, '_l084_do_dia_pendentes', None)
         if pendentes is None:
             pendentes = self._l084_do_dia_pendentes = []
-        if any(linha['dia'] == dia for _, linha in pendentes):
-            return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
             'dia': dia, 'causa': 'l084_do_dia',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
```

**M4 — Dia civil no lugar do dia do juiz.** Deve morrer `test_dia_do_juiz_na_madrugada_e_chamador_sem_mapa` pela atribuição a D+1 (`app/ponto/tests/test_l084_acusa_com_dia.py:112`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1878,7 +1878,7 @@
         if any(linha['dia'] == dia for _, linha in pendentes):
             return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
-            'dia': dia, 'causa': 'l084_do_dia',
+            'dia': entrada.date(), 'causa': 'l084_do_dia',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
             'saida_real': saida.isoformat(), 'saida_cadastrada': marco_saida.isoformat(),
             'delta_entrada_min': round(de, 1), 'delta_saida_min': round(ds, 1),
```

**M5 — Causa contendo `janela de HE`.** Deve morrer `test_uma_ponta_so_longe_e_relato_sem_pendencia_de_he` pela asserção da causa (`app/ponto/tests/test_l084_acusa_com_dia.py:137`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1878,7 +1878,7 @@
         if any(linha['dia'] == dia for _, linha in pendentes):
             return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
-            'dia': dia, 'causa': 'l084_do_dia',
+            'dia': dia, 'causa': 'l084_do_dia janela de HE',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
             'saida_real': saida.isoformat(), 'saida_cadastrada': marco_saida.isoformat(),
             'delta_entrada_min': round(de, 1), 'delta_saida_min': round(ds, 1),
```

## Vizinhanca e sonda

A asserção de `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:431` continua coerente com a regra. Nos casos da fixture, a saída fica a menos de 180 minutos do marco. A condição das duas pontas permanece intacta em `app/ponto/motor_calculo_v2.py:2293`. Execução [nao verificado].

Podem ganhar uma linha os colaboradores com janela vigente, dia identificado pelo juiz e recusa pela L-084 cujos dias ainda não tenham a publicação correspondente pela pontualidade ou pelo segundo ramo existente. `app/ponto/motor_calculo_v2.py:1764`, `:1794`, `:1887`.

A sonda na sombra deve conferir

- Col1023 em 06/11 e 12/11, incluindo igualdade financeira com a main. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260`.
- Contagem por colaborador e dia das linhas novas, dos dias já publicados pela pontualidade e das duplicações. `app/ponto/motor_calculo_v2.py:1871`, `:1887`.
- Alterações de dono, repetições e linhas fora da competência. `app/ponto/management/commands/e6_oraculo.py:110`, `app/ponto/services/cxr_na_lista.py:127`.
- Ausência de novas pendências de HE decorrentes da linha L-084. `app/ponto/janela_he.py:347`.
- Os 15 dias e 814 minutos mencionados no aval, com DIFF das competências 10, 11 e 12. `app/docs/PROMPTS.md:3996`.

Resultados da sombra [nao verificado].

## 19/12 02:07 · sessao adc045a243a5 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir escopo da n1l, curar a perda entre segmentos e medir a frota | onde: app/ponto/turnos.py:1984-2004

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestavel.** Reduzir a intervenção corretiva da n1l, preservando a classe autorizada pelo Ronald. A cura localizada é B2. B1 e B3 exigem a medida financeira antes do pouso. `CLAUDE.md:162-179`, `app/docs/CORTES.md:710`, `x_6_aval_1320.txt:2-4`.

A comparação com a main usa o lado anterior do patch x_4. A cópia não contém metadados Git para conferir a identidade integral das duas árvores. [nao verificado]

## 1. B1 — Herança financeira de seis horas

O laudo x_1 precisa de uma distinção.

| Caso | Main | Candidata |
|---|---|---|
| Entrada às 09:01, 241 min depois do fecho anterior | Período aberto, já atribuído financeiramente a D | Período fechado, com minutos atribuídos a D |
| Predecessor pendente, vão de 180 min | Predecessor aberto, `_prev_fim=None` | Predecessor materializado, habilitando a herança de D |

`app/ponto/adaptador_motor.py:71-81`, `app/ponto/motor_calculo_v2.py:2660-2707,3044-3049`, `app/ponto/turnos.py:1527-1547`.

No primeiro caso, a atribuição financeira é herdada da main. O fechamento introduz a consequência monetária. No segundo, a obra pode efetivamente mudar o dia financeiro.

A janela continua consultando o dia do turno pela entrada crua. Portanto, pode ler uma autorização de D+1 enquanto o cálculo atribui o período a D. `app/ponto/motor_calculo_v2.py:1039-1054,1825-1837,2690-2691`.

**Existe caminho de produção.** O motor recebe os períodos do pareador e aplica essa herança. A ocorrência das duas novas geometrias na frota da n1k está [nao verificado]. `app/ponto/motor_calculo_v2.py:551-579,2665-2707`.

### O que x_8 efetivamente mede

| Pares | Vão anterior informado |
|---|---:|
| 14 de 129 e 155 | 653–662 min |
| 1 de 174 e 3 de 450/451 | Sem fecho anterior demonstrado no raspado |
| 1 de 879 | 180 min |

`x_8_medida_19_pares.txt:5-107`.

Dos 18 pares que D1 permite fechar, **zero apresenta vão anterior demonstrado de até 360 minutos**. O único caso demonstrado nessa faixa é 879, que D1 conserva separado. `x_8_medida_19_pares.txt:102-107`, `app/ponto/turnos.py:1458-1466`.

**O aval x_5 alcança o mecanismo de B1.** Ronald mandou expressamente a herança de seis horas com autorização no dia seguinte para a bateria da v3. Também determinou preservar o resultado de 879 e pousar a fatia sem tocar o motor. `x_5_aval_2320.txt:1`.

A extensão dessa dispensa a uma regressão financeira adicional depende da sonda. O aval tem escopo literal e a dúvida bloqueia. `CLAUDE.md:31-32,162-167`.

## 2. B2 — Par desaparece entre vínculos

**Procede. É regressão da obra.**

`turnos_do_colab` julga o histórico e delega o pareamento por segmento a `_turnos_do_colab_puro`. `app/ponto/turnos.py:1907-1922,3263-3275`.

Contraexemplo de x_1:

- Vínculo A termina em D, vínculo B começa em D+1.
- Marcos 21:30–05:42.
- E em D às 23:00, S em D+2 às 00:30.
- Vão de 1.530 min, teto de 732 min.

`app/ponto/turnos.py:85-89,1244-1253,1441-1466`.

| Segmento | Main representada por x_4 | Candidata |
|---|---|---|
| A | Entrada aberta em D | Entrada aberta em D |
| B | Saída órfã pertencente a D+1, aproveitada na lista final | Par fechado em D, descartado pelo filtro de pertença do segmento B |

`app/ponto/turnos.py:300-316,1984-2004,1543-1547`.

A saída deixa de aparecer nos turnos e o leitor C9 perde o par. `app/ponto/turnos.py:195-221`.

### Cura mínima na origem

Em `app/ponto/turnos.py::_turnos_do_colab_puro`, ampliar a borda superior da carga do segmento para alcançar as 26 horas existentes, contadas da meia-noite seguinte a `seg_fim`. Para o segmento A do exemplo, o limite passa de D+2 00:00 para D+2 02:00.

Usar `ENVELOPE_FECHO_SEGUNDOS`, preservando o filtro por `data_turno`. A carga histórica já contém as batidas. `app/ponto/turnos.py:390,1984-2004,3201-3208,3263-3268`.

**RED pela porta ORM**, em `app/ponto/tests/test_o142_turno_invariante_na_janela.py`:

- Caso acima com dois vínculos reais e DNA, sem ata interveniente.
- Um único turno fechado em D, ambas as PKs presentes uma vez, C9 de 1.530/732 min.
- Mesmo resultado na consulta estreita e na ampla.
- Controles de 1.560 min e 1.561 min, preservando a separação acima das 26 horas.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:182-199`, `app/ponto/turnos.py:1445-1452,1984-2004`.

O teste F existente exercita cópias de um turno fechado e deixa descoberta a carga de dois segmentos. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:104-113`.

Aplica-se literalmente o PRINCÍPIO: **“Bloqueia o achado que [...] corrompe ou mistura dado em silencio”** e **“Bloqueiam a regressao criada pela volta”**. A quantidade na frota mede impacto. A reprodução pela porta real certifica a cura. `CLAUDE.md:162-167`.

## 3. B3 — HE nova sem decisão

**X_9 responde parcialmente à ausência de produtor.**

- Quarto N9, L-084, incluindo as pontas do dia inteiro em 18 pares: zero ocorrência demonstrada no censo da n1i. `x_9_prova_sem_produtor.md:4-8`.
- Os três N9 de configuração da janela continuam sem prova de ausência no material fornecido. A janela pode estar desligada, sem vigência ou com a saída desligada. `app/colaboradores/models.py:58-75,101-120`, `app/ponto/motor_calculo_v2.py:1562-1567,1928-1948`.
- O censo declara 92.365 dias-colaborador lidos pelo pareador e 10.019 dias sem fatia julgada pelo motor. A recontagem da n1k está [nao verificado]. `x_9_prova_sem_produtor.md:2-3`.

O que falta medir são a vigência efetiva, as duas pontas da janela, piso, extra declarada, previsto líquido, decisão vigente **do dia financeiro** e HE efetivamente calculada, em ambas as árvores. `app/ponto/motor_calculo_v2.py:1544-1592,1746-1790,1825-1837,3146-3165`.

O PRONTO de frota é:

\[
\sum_{\text{colaborador,dia}}
\max(0,\ residual_{\text{candidata}}-residual_{\text{main}})=0
\]

Onde o residual é HE50 + HE100 − HE100 de feriado devido pelo ciclo, nos dias sem autorização vigente. A dobra integra HE100 e sai uma única vez. `app/ponto/motor_calculo_v2.py:345-357`, `app/docs/LEIS.md:117`, `x_6_aval_1320.txt:3`.

**O DIFF mensal sozinho é insuficiente.** O instrumento atual parte de colaboradores com `FechamentoMensal` gravado e agrega diferenças por colaborador e rubrica. Ele permite compensações entre dias e carece da chave da decisão. `app/ponto/services/diff_frota.py:61-88,101-119`.

## 4. Sonda única para a sombra

As três contagens exigem a **main efetivamente implantada**, indicada como `c4a379f9b` no anexo, e a candidata n1k. Depois da cura, repetir contra a n1l. Identidade das árvores [nao verificado]. `x_9_prova_sem_produtor.md:9`.

A sonda abaixo reutiliza o cálculo do escritor em modo de leitura e as três colunas GRAVADO/HOJE/NOVO do DIFF existente. Observa os resultados reais de `apurar_por_fatia`, inclusive sua cobertura, sem substituir a função ou inventar julgamento. `app/ponto/services/diff_frota.py:7-22`, `app/ponto/services/fechamento.py:438-444,648-676,991-998`.

Para B2, conta tanto as assinaturas desaparecidas quanto aquelas que perderam efetivamente uma PK no resultado histórico. Isso distingue a materialização autorizada da perda de dado. `app/ponto/turnos.py:1543-1547,3316-3320`.

**Execução futura**, com a mesma fotografia estável da sombra, credenciais do leitor já provisionadas e as duas árvores disponíveis. A sonda não foi executada. [nao verificado]

```python
# sonda.py
# python -B sonda.py /main/app /n1k/app 2026-12-19T02:00:00-03:00

import json
import logging
import os
import subprocess
import sys
from collections import defaultdict
from datetime import date, datetime, timedelta
from pathlib import Path
from unittest.mock import patch

ALVO = ("2026-10", "2026-11", "2026-12")
JANELAS = ("2026-09", *ALVO, "2027-01")
UM = timedelta(days=1)


def dias(ini, fim):
    while ini <= fim:
        yield ini
        ini += UM


def coletar(arvore, instante):
    # Processo separado por árvore. Sem arquivos de log ou bytecode.
    sys.dont_write_bytecode = True
    os.chdir(arvore)
    sys.path.insert(0, os.getcwd())
    os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"

    import django
    from django.conf import settings

    settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador, Empresa
    from escala.alimentacao import (
        celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
    )
    from ponto.calculador.nucleo import periodos_do_resultado
    from ponto.janelas import janela_fechamento
    from ponto.models import FechamentoMensal
    from ponto.motor_calculo_v2 import localizar
    from ponto.services import fechamento
    from ponto.services.diff_frota import num
    from ponto.services.gestao_he import estado_por_dia, estado_do_dia
    from ponto.turnos import (
        batidas_apuraveis, turnos_do_colab, pares_separados_pelo_teto,
    )

    agora = datetime.fromisoformat(instante)
    assert agora.tzinfo is not None
    dados = {}

    campos_he = (
        "horas_extras_50",
        "horas_extras_100",
        "horas_extras_100_feriado",
    )

    def rubricas(linha):
        if linha is None:
            return None
        return [60 * num(linha[c]) for c in campos_he]

    def pk(b):
        return b.pk if b is not None else 0

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cur.execute(
                "SELECT current_database(), current_schema(), current_user"
            )
            assert cur.fetchone() == ("sombra", "juliani", "leitor")

        for emp in Empresa.objects.all().order_by("pk"):
            ids = list(
                Colaborador._base_manager.filter(empresa_id=emp.pk)
                .order_by("pk").values_list("pk", flat=True)
            )
            marcas = {}

            for cid in ids:
                ts = turnos_do_colab(cid, None, None)
                avisos = [
                    [str(p["data_turno"]), p["entrada"].pk,
                     p["saida"].pk, p["vao_min"]]
                    for p in pares_separados_pelo_teto(ts)
                    if p.get("situacao") == "fechado_com_aviso"
                ]

                dados[str(cid)] = {
                    "empresa": emp.pk,
                    "turnos": [
                        [str(t.data_turno), pk(t.entrada), pk(t.saida),
                         [b.pk for b in t.batidas], int(t.aberto)]
                        for t in ts
                    ],
                    "avisos": avisos,
                    "comp": {},
                }

                # Identidade real. Timestamp usado só internamente.
                por_instante = defaultdict(set)
                for b in batidas_apuraveis(cid).only("pk", "timestamp"):
                    por_instante[localizar(b.timestamp)].add(b.pk)
                marcas[cid] = por_instante

            for comp in JANELAS:
                ano, mes = map(int, comp.split("-"))
                ini, fim = janela_fechamento(mes, ano, emp)
                universo = set(
                    fechamento.universo_da_competencia(mes, ano, emp.pk)
                    .values_list("pk", flat=True)
                )
                vivos = estado_por_dia(universo, ini, fim)
                apuracoes = {}
                apurar_real = fechamento.apurar_por_fatia

                def observar(colab, *args, **kwargs):
                    ap = apurar_real(colab, *args, **kwargs)
                    apuracoes[colab.pk] = ap
                    return ap

                with patch.object(fechamento, "apurar_por_fatia", new=observar):
                    calculado = fechamento.recalcular_fechamento_mes(
                        mes, ano, empresa_id=emp.pk,
                        colaborador_ids=sorted(universo),
                        somente_leitura=True, lavrar_dias_pagos=False,
                        calcular_devido=True, propagar_falha=True,
                        agora=agora,
                    ) if universo else {}

                gravado = {
                    x["colaborador_id"]: rubricas(x)
                    for x in FechamentoMensal.objects.filter(
                        mes=mes, ano=ano, colaborador__empresa_id=emp.pk
                    ).values("colaborador_id", *campos_he)
                }

                for cid in ids:
                    lo, hi = ini - 2 * UM, fim + 2 * UM
                    celulas = celulas_do_periodo([cid], lo, hi)
                    escalas = escalas_do_periodo(
                        cid, lo, hi,
                        mais={c.escala_geradora_id for c in celulas.values()
                              if c.escala_geradora_id},
                    )
                    donos = {
                        d: vinculo_do_dia(cid, d, escalas, celulas=celulas)
                        for d in dias(lo, hi)
                    }
                    vinculos = sorted({v.pk for v in donos.values() if v})
                    vinculos_estritos = sorted({
                        v.pk for d, v in donos.items() if ini <= d <= fim and v
                    })

                    ap = apuracoes.get(cid)
                    linha = calculado.get(cid)
                    snap = {
                        "ini": str(ini), "fim": str(fim),
                        "vinculos": vinculos,
                        "vinculos_estritos": vinculos_estritos,
                        "universo": int(cid in universo),
                        "lido": int(ap is not None and linha is not None),
                        "sem_fatia": [],
                        "periodos": [],
                        "he": {},
                        "gravado": gravado.get(cid),
                        "calculado": rubricas(linha),
                    }
                    dados[str(cid)]["comp"][comp] = snap

                    if ap is None or linha is None:
                        continue

                    snap["sem_fatia"] = [
                        str(d) for d in dias(ini, fim)
                        if d not in ap.dias_cobertos
                    ]
                    r = ap.resultado

                    def identidade(ts):
                        if ts is None:
                            return 0
                        encontrados = marcas[cid].get(localizar(ts), set())
                        return next(iter(encontrados)) if len(encontrados) == 1 else -1

                    for p in periodos_do_resultado(r):
                        d = r.dia_da_jornada[id(p)]
                        snap["periodos"].append([
                            identidade(p.entrada), identidade(p.saida),
                            str(d), p.minutos_trabalhados,
                        ])

                    # Só períodos que alimentam HE50/HE100 da folha.
                    for p in periodos_do_resultado(r, ft=False):
                        d = r.dia_da_jornada[id(p)]
                        assert ini <= d <= fim
                        estado = estado_do_dia(vivos, cid, d)
                        if estado == "autorizado":
                            continue
                        residual = (
                            p.minutos_extra_50 + p.minutos_extra_100
                            - p.minutos_extra_100_feriado
                        )
                        linha_dia = snap["he"].setdefault(str(d), [0.0, 0.0])
                        indice = 0 if estado == "sem_decisao" else 1
                        linha_dia[indice] += residual

    return dados


def assinatura(t):
    d, e, s, internas, aberto = t
    return d, e, s, tuple(internas), aberto


def mapa_periodos(colab):
    out = defaultdict(list)
    for comp in colab["comp"].values():
        for p in comp["periodos"]:
            out[p[0]].append(p)
    return out


def comparar(main, nova):
    assert main.keys() == nova.keys()
    saida = {comp: defaultdict(list) for comp in ALVO}

    for chave, n in nova.items():
        cid = int(chave)
        m = main[chave]
        emp = n["empresa"]
        assert emp == m["empresa"]

        mp, np = mapa_periodos(m), mapa_periodos(n)
        formas_n = {assinatura(t) for t in n["turnos"]}
        pks_n = {b for t in n["turnos"] for b in t[3]}
        entradas_aviso = {a[1] for a in n["avisos"]}

        for comp in ALVO:
            a, b = m["comp"][comp], n["comp"][comp]
            assert (a["ini"], a["fim"], a["universo"]) == (
                b["ini"], b["fim"], b["universo"]
            )

            out = saida[comp]
            ini, fim = b["ini"], b["fim"]

            # A: comparação do dia financeiro pela mesma entrada,
            # inclusive quando o período da main ficou aberto.
            for d, e, s, vao in n["avisos"]:
                if not ini <= d <= fim:
                    continue

                anterior = mp.get(e, [])
                atual = [p for p in np.get(e, []) if p[1] == s]

                if len(anterior) != 1 or len(atual) != 1:
                    out["a_lacuna"].append([emp, cid, d, e, s, vao])
                    continue

                velho, novo = anterior[0], atual[0]
                linha = [emp, cid, e, s, d, velho[2], novo[2],
                         velho[3], novo[3]]

                if velho[2] != novo[2]:
                    out["a"].append(linha)
                if novo[2] != d:
                    out["a_dia_financeiro_diverge_c9"].append(linha)

            # Efeito indireto nos demais períodos, inclusive os diurnos.
            for e in mp.keys() & np.keys():
                if e <= 0 or e in entradas_aviso:
                    continue
                if len(mp[e]) != 1 or len(np[e]) != 1:
                    continue
                velho, novo = mp[e][0], np[e][0]
                if ini <= velho[2] <= fim and velho[2] != novo[2]:
                    out["a_outros"].append([
                        emp, cid, e, velho[2], novo[2], velho[3], novo[3],
                    ])

            # B: assinaturas ausentes e perda efetiva na lista inteira.
            # O pad inclui a troca de vínculo na borda da competência.
            if len(a["vinculos"]) > 1:
                for t in m["turnos"]:
                    d, e, s, internas, aberto = t
                    if not ini <= d <= fim or assinatura(t) in formas_n:
                        continue
                    perdidas = sorted(set(internas) - pks_n)
                    linha = [emp, cid, d, e, s, perdidas,
                             int(len(a["vinculos_estritos"]) > 1)]
                    out["b_assinaturas"].append(linha)
                    if perdidas:
                        out["b_perda"].append(linha)

            if not a["universo"]:
                continue
            if not a["lido"] or not b["lido"]:
                out["financeiro_lacuna"].append([emp, cid, ini, fim])
                continue

            for lado, foto in enumerate((a, b)):
                for d in foto["sem_fatia"]:
                    out["sem_fatia"].append([lado, emp, cid, d])

            # C: delta positivo diário, sem compensação entre dias.
            for d in dias(date.fromisoformat(ini), date.fromisoformat(fim)):
                d = str(d)
                antes = a["he"].get(d, [0.0, 0.0])
                depois = b["he"].get(d, [0.0, 0.0])
                delta = [max(0, n - v) for v, n in zip(antes, depois)]
                if any(delta):
                    out["c"].append([emp, cid, d, antes, depois, delta])

            # Três colunas do DIFF existente, em minutos.
            if a["calculado"] != b["calculado"]:
                out["diff_he"].append([
                    emp, cid, ini, fim,
                    a["gravado"], a["calculado"], b["calculad

[truncado em 20000 de 28216 caracteres]

## 19/12 02:06 · sessao 3bf3e461aa0b · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir por causa | onde: app/docs/CORTES.md:724

**Critério aplicado.** ESTRUTURA, CADASTRO e BATIDA pela L-099 (`app/docs/LEIS.md:124`). Nenhum laudo do lote comprova a medida causal integral em duas competências. Os AVISOS decorrem da primeira pergunta da ENTRADA-DE-OBRA, quando o comportamento correto ou a escolha declarada têm prova no código (`CLAUDE.md:233-238`). Os números de produção permanecem [nao verificado]. A quarta pergunta está incorporada à coluna *cabe na origem* (`app/docs/PROMPTS.md:3906`).

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2293 | ESMERIL-SEM-POLITICA | **ESTRUTURA.** Parcialmente. Prazo vencido retorna à fila, mas a partição mantém HISTORICO. Parâmetros de data continuam sem consumo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, alimentar o mesmo relógio e eliminar parâmetros órfãos. Clock Injection e fonte única. | MEDIR | ESMERIL-V2 | `app/chamados/services/verbos.py:30-62`, `painel.py:158-190,324-331`, `juizes_do_dia.py:75-100`; `app/docs/BACKLOG.md:1932,2293` |
| 1371 | O261-E-F2-FILA-V2 | **ESTRUTURA.** Selos do caso, alcance e recuperação em memória presentes. Resta rótulo incorreto na fixture. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, corrigir rótulo no teste existente. Fitness function. | AVISO | O261-E-CELULA-20-UM-DONO | `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:12,197-198,266-284`; `test_o261e_f2_fila.py:184-238`; `app/chamados/models.py:3861-3864,3932-3945`; `app/docs/BACKLOG.md:1032,1371` |
| 2758 | E4A2-SELO-6G-SUBSTRING | **ESTRUTURA.** Contador real deduplica e imprime inteiro. O teste ainda aceita substring. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, igualdade do contador no selo existente. Fitness function. | AVISO | FIO-E0-V4-E4A-2 | `app/chamados/tests/test_selo_emissor_fio_mudo.py:272`; `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126,192-201`; `app/docs/BACKLOG.md:2593,2758` |
| 2201 | MAPA-TRAVAS | **ESTRUTURA.** Ordem inversa Colaborador × CelulaDia permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Na ordem de aquisição das travas das portas existentes. Padrão de ordenação consistente. | MEDIR | MAPA-TRAVAS | `app/colaboradores/services/vinculo.py:1053-1073`; `app/ponto/services/cadastro_futuro.py:52-66`; `app/ponto/portas/celula.py:267-279,726-737` |
| 2701 | FDS-FILA-OPUS-FINAL | **ESTRUTURA.** Permissão corrigida, endereços modernos separados e compatibilidade histórica intencional. Persiste a leitura repetida do mesmo campo de protestos. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reaproveitar a leitura na carga existente. Projeção reconstruível. | AVISO | FDS-FERIAS-COM-BATIDA-PORTA | `app/colaboradores/views.py:994-1002`; `app/folha/portas_retencao.py:14-21,123-126,328-355,397-403`; `app/folha/tests/test_os6_fio_unico_sem_banco.py:587-597`, `test_retrato_porta_pelo_motivo.py:491-524`; `app/docs/BACKLOG.md:2361` |
| 2964 | CRON-FILA-DO-LAUDO-C26 | **ESTRUTURA.** Falha de carimbo pode retornar zero, janela fixa e divergências na interpretação da agenda permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Na captura do retorno e no leitor da agenda existentes. Shadow mode. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `bin/sombra.sh:526-542`; `bin/trava.sh:25-37`; `app/config/crons.py:241,385-387,801-803`; `app/core/management/commands/pipeline_placar.py:19-37`; `app/docs/BACKLOG.md:879,2964` |
| 2292 | ESMERIL-V2-PLACAR-DADO-GERADO | **ESTRUTURA.** Papel de testemunha declarado, valores históricos continuam literais no código. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, projeção reconstruível para os dados do placar. | AVISO | ESMERIL-V2 | `app/core/espelho_verdade.py:24-33,61,94,181,200-219`; `app/docs/BACKLOG.md:2292` |
| 2703 | WRAPPER-FILA-POS-POUSO | **ESTRUTURA.** Extensões e agente misto são escolhas declaradas. Guarda sensível à caixa e ausência de hooks persistem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na guarda existente. Peça de mercado específica [nao verificado]. | MEDIR | ESMERIL-DA-FABRICA, runner | `bin/codex_pergunta.sh:329,345-356,414-416`; `CLAUDE.md:245-248`; `app/docs/BACKLOG.md:2703,2965` |
| 2754 | PLACAR-A5-RC2-SEM-ALARME | **ESTRUTURA.** ALARME individual pode coexistir com A5 OK. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, agregar a severidade no placar existente. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `app/core/management/commands/pipeline_placar.py:63-84,132-150,171-176` |
| 2747 | O169-RC2-ENGOLIDO | **ESTRUTURA.** Separação entre cron morto e alarme de negócio é intencional. Falta agregação do segundo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mesma origem de 2754. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `app/core/services/crons_quebrados.py:1-7,16,24-48`; `app/core/management/commands/pipeline_placar.py:132-150` |
| 2774 | SOMBRA-HOJE-NA-BORDA | **ESTRUTURA.** Hoje capturado antes da trava e leitor com fallback temporal. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, data capturada após trava e propagada. Clock Injection. | MEDIR | RELOGIO-FORA-DA-BORDA | `bin/sombra.sh:83,425-431,573-586`; `app/core/sombra_cobertura.py:32-49`; `app/docs/BACKLOG.md:2636,2774` |
| 2210 | QUARENTENA-VENCIDA | **ESTRUTURA.** Prazo declarado e três entradas permanecem na lista. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, cumprir a quarentena com prazo e usar vigia existente. | AVISO | QUARENTENA-VENCIDA | `app/core/testes_em_quarentena.txt:1-8`; `app/core/esteira_vigia.py:1127,1298` |
| 2679 | AMBIENTE-ROTULOS | **ESTRUTURA.** Dois leitores de argumentos permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, argparse do Django e comparação dos rótulos no certificador. Fonte única. | MEDIR | AMBIENTE-ROTULOS | `app/core/tests/test_ambiente_do_run.py:30-40,56`; `bin/pista_certifica.sh:80-106` |
| 2283 | SELO-SEM-RELOGIO-JULGA-ARQUIVO | **ESTRUTURA.** Qualquer `freeze_time` encontrado libera o arquivo inteiro. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, verificar o escopo real do congelamento no selo existente. AST e Clock Injection. | MEDIR | ESMERIL-V2 | `app/core/tests/test_selo_teste_sem_relogio.py:28-35,58` |
| 1835 | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | **ESTRUTURA.** A recusa direta está implementada. A exceção restrita pedida continua ausente. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso operacional no contrato de deploy. Peça específica de mercado [nao verificado]. | AVISO | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | `bin/tests/test_import_tardio_contra_o_ar.sh:23-30`; `bin/import_tardio_contra_o_ar.py:150`; `app/docs/BACKLOG.md:1835` |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | **ESTRUTURA.** Obrigação da medida já declarada. Série integral [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, preencher a medida no pouso. Postmortem existente. | AVISO | POSTMORTEM-POR-OBRA-SUMIU | `.claude/skills/cura-e-selos/SKILL.md:58-64`; `app/docs/RELATO.md:9331` |
| 2676 | PARCIAL-BORDA-FILA-OPUS | **ESTRUTURA.** Execução utiliza o juiz da cobertura parcial. Comentários e mapa conservam referência imprecisa. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, correção documental no próximo toque. Fonte única. | AVISO | PARCIAL-BORDA-SEMIABERTA | `app/escala/utils.py:1294,1305-1313,1355-1365`; `app/chamados/juizes.py:494-504`; `app/docs/JUIZES.md:75-77`; `app/docs/BACKLOG.md:2148` |
| 2811 | F-346-FILA-OPUS | **ESTRUTURA.** Concorrência e tratamento do ValidationError corrigidos. Confirmação herdada, trilha e relógio permanecem. Acervo órfão é subcausa CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro órfão à lista do admin pelo dry-run existente. Demais resíduos na remarcação. Clock Injection. | MEDIR | F-346 | `app/ferias/services.py:261,381,636-658,703,711-748`; `app/ferias/views.py:741-757`; `app/ponto/services/ausencia.py:1730-1771,1825-1855`; `app/docs/BACKLOG.md:2104` |
| 1732 | O137-8932-ENTERRAR | **ESTRUTURA.** Cadeia órfã continua definida, com referências externas nos testes. L-111 determina sua retirada. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, esmeril da família existente. Fonte única. | AVISO | O137 / ESMERIL | `app/folha/export.py:165,193-205`; `app/ponto/catalogo/ausencias.py:290`; `app/docs/LEIS.md:139`; `app/docs/BACKLOG.md:1732` |
| 2634 | R3-RETRATOS-DESATUALIZADOS-ORFAO | **ESTRUTURA.** Contador órfão permanece, sustentado por testes. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mesma aplicação da L-111. | AVISO | R3 / ESMERIL | `app/folha/retrato_folha.py:1450-1495,1512-1519`; `app/folha/tests/test_frescor_do_retrato.py:122`; `app/chamados/tests/test_e3_r3_c15_sem_banco.py:112,205`; `app/docs/LEIS.md:139` |
| 2636 | RELOGIO-FORA-DA-BORDA | **ESTRUTURA.** Regra declarada, porém os fallbacks de relógio internos permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, propagar o instante da borda. Clock Injection. | MEDIR | RELOGIO-FORA-DA-BORDA / POS-20 | `app/folha/retrato_folha.py:1330`; `app/folha/export.py:1432-1439`; `app/docs/LEIS.md:152`; `app/docs/BACKLOG.md:2636` |
| 1695 | RETRATO-PDF-HORA-DA-GERACAO | **ESTRUTURA.** Retrato fornece hora da lavra, PDF apresenta hora da emissão. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso usando o carimbo existente da lavra. Fonte única. | MEDIR | UI-FECHAMENTO | `app/folha/views_retrato.py:205-212,397-400,429-439,477`; `app/relatorios/pdf_base.py:145,151`; `app/docs/BACKLOG.md:1695` |
| 1834 | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | **ESTRUTURA.** Empacotador paralelo permanece, apesar do canônico disponível. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, migrar o chamador para `partir_em_pautas`. Peça já existente. | MEDIR | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | `app/pautas/management/commands/pauta_dia_em_aberto.py:46-61,98,106`; `app/pautas/services.py:126-169,208` |
| 2761 | PAUTA-SEM-TURNO-PREFIXO-RESERVADO | **ESTRUTURA.** Texto humano pode colidir com a identidade da pauta automática. A ausência genuína de turno é CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reservar prefixo na porta humana existente. Validação no escritor. | MEDIR | Registro congelado. Dona ativa [nao verificado] | `app/pautas/views.py:72-82`; `app/pautas/services.py:176-208`; `app/chamados/services/fabrica_da_celula.py:307-355`; `app/docs/BACKLOG.md:2761-2762` |
| 1783 | O300 | **ESTRUTURA.** Feriado e marcos parcialmente alimentados. Régua da v3 ainda consulta sem receber a janela. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, passar dados já alimentados. Identity Map. | MEDIR | O280 | `app/ponto/motor_calculo_v2.py:1076-1087`; `app/escala/alimentacao.py:24-53`; `app/ponto/calculador/periodo.py:510-517,537`; `app/docs/BACKLOG.md:1762,1783` |
| 1788 | O305 | **ESTRUTURA.** Juiz existe, comentário aponta para offset obsoleto. Divergência exclusivamente documental. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, referência pelo nome da função no próximo toque. L-106. | AVISO | O280 / docs-no-marco | `app/ponto/calculador/periodo.py:663`; `app/ponto/motor_calculo_v2.py:1950-1968`; `app/docs/LEIS.md:134`; `app/docs/BACKLOG.md:1788` |

Os padrões de fonte única, projeção reconstruível, fitness functions, Clock Injection e Identity Map estão declarados na própria cópia (`app/docs/GLOSSARIO.md:11,14,20,25,31`).

**Medidas anteriores aproveitáveis**

- **1783:** laudo de 16/10 registra 48/144 queries de feriado, 24 de marcos e crescimento de 10 para 248 queries na v3, além da equivalência de resultado no ensaio. Mede desempenho, sem estratificação integral de colaboradores em competências consecutivas (`app/docs/BACKLOG.md:1783`).
- **1834:** medida de 17/12 da dívida correlata encontrou 1.581 pautas, nenhuma com 500 caracteres e nenhuma acima de 490. Falta o recorte causal do empacotador paralelo (`app/docs/BACKLOG.md:1833`).
- **2964:** orçamento até 08:38:33, placar às 08:40 e aproximadamente 1.700 linhas/dia registrados no laudo C26 (`app/docs/BACKLOG.md:2964`). Impacto na folha [nao verificado].

**Causas compartilhadas e donas**

- **2747 + 2754:** mesma omissão na agregação de alarmes de negócio. Dona CRON-NAO-CABE-SOMBRA-87-MIN, pelo residual PLACAR-A5-RC2-SEM-ALARME (`app/core/services/crons_quebrados.py:46`; `app/core/management/commands/pipeline_placar.py:132-176`).
- **2293 + 2774 + 2636 + resíduo temporal de 2811:** relógio resolvido em mais de um sítio. Dona transversal RELOGIO-FORA-DA-BORDA. Cada obra mantém seus demais resíduos (`app/docs/BACKLOG.md:2636`; `app/docs/LEIS.md:152`).
- **1732 + 2634 + parâmetros órfãos de 2293:** sobrevivência de funções ou parâmetros sem consumo de produção. Dona transversal ESMERIL-V2, pela L-111 (`app/docs/LEIS.md:139`; `app/docs/BACKLOG.md:1932,2293,2634`).

**Sondas necessárias, consolidadas por universo**

Regra comum às sondas de domínio, usar todas as empresas e `universo_da_competencia` (`app/ponto/services/fechamento.py:505`), competências 12/2026 e 11/2026, incluindo cada exportada potencialmente alcançada e sua anterior. Contar colaboradores distintos, dias e minutos por rubrica. Validar filtro causal contra o resultado do juiz no universo inteiro, exigindo FP=FN=0 e repetição sem ajuste. Conferir TXT vigente por `competencia_entregue` e `txt_vigente_x_gravado` (`app/folha/export.py:668,743`), com comparação causal dos valores devidos pela autoridade real (`app/docs/CORTES.md:724`).

1. **Chamados, retenções, retrato e pautas — 2293, 1695, 1834, 2761.** Leitura em produção de `particionar_verbos` (`app/chamados/services/verbos.py:30`), `porta_alcancavel_do_dia` (`app/chamados/juizes.py:1951`), `classificar_export` (`app/folha/export.py:879`), `frescor_dos_retratos` (`app/folha/retrato_folha.py:1450`), `passivo_da_competencia` (`app/ponto/services/dias_em_aberto.py:77`) e `pauta_cadastro_existente` (`app/chamados/services/fabrica_da_celula.py:333`), filtrando respectivamente prazo vencido, lavra anterior à alteração, perda no empacotamento e colisão de prefixo. Contar diferenças reais de veredito e seus minutos.

2. **Motor e operações concorrentes — 2201, 2811, 2636, 1783.** Na sombra, executar as portas reais de vínculo/célula, remarcação e apuração, filtrando ordem inversa das travas, confirmação herdada, virada do relógio e insumo de régua ausente. Comparar resultados de `recalcular_fechamento_mes` e `apurar_por_fatia` (`app/ponto/services/fechamento.py:648,167`), contando rollback, colaboradores, queries e deltas de rubricas. Ocorrências históricas sem evidência contemporânea [nao verificado].

3. **Cadastro de férias — subcausa de 2811.** Em produção, somente leitura com `vincular_ausencias_ferias(aplicar=False)` (`app/ponto/services/ausencia.py:1825-1855`), filtrando férias sem vínculo e classificando pelo motivo em `:1730-1771`. Cruzar com `cobertura_ausencia_periodo` (`app/ponto/turnos.py:2867-2890`). Acervo de causa CADASTRO à lista do admin, qualquer que seja o número (`app/docs/LEIS.md:124`).

4. **Crons e sombra — 2964, 2754, 2747, 2774.** Leitura das corridas registradas, quando disponíveis, durante todos os dias das competências atual e anterior, por `pipeline_placar.placar` (`app/core/management/commands/pipeline_placar.py:112`) e `cobre` (`app/core/sombra_cobertura.py:32`). Filtrar rc 2 com A5 OK, carimbo ausente apesar de retorno zero e travessia da meia-noite. Correlacionar com `contador_cluster_encerrado_sem_lastro` (`app/ponto/services/cluster_espurio.py:90-175`). Reproduzir falhas na sombra. Minutos de folha atribuíveis às ocorrências [nao verificado].

5. **Certificação e guarda — 2703, 2679, 2283.** Na sombra, confrontar todos os caminhos admitidos pelo wrapper e os rótulos realmente executados pelo certificador, usando `bin/codex_pergunta.sh:329-356`, `bin/pista_certifica.sh:80-106` e `le_relogio_solto` (`app/core/tests/test_selo_teste_sem_relogio.py:32`). Contar falsas admissões, falsas recusas e falsos verdes. Correspondência histórica com colaboradores ou minutos de folha [nao verificado].

**Total por destino**

- CURADA — 0
- AVISO — 11
- LISTA AO DP — 0
- FATIA DA OBRA DONA — 0
- MEDIR — 15

**Total: 26/26 dívidas** (`app/docs/BACKLOG.md`, linhas da tabela). O subpassivo CADASTRO de 2811 segue para o admin, sem duplicar a contagem da dívida principal.

Hash Git da cópia [nao verificado], pois faltam os metadados do repositório. Leitura realizada sem alteração de arquivos.

## 19/12 02:05 · sessao 4eaa449d6c61 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir por causa e competencia | onde: app/docs/CORTES.md:724

As 26 dívidas têm causa **ESTRUTURA** nos respectivos sítios de código. Onde existe cadastro insuficiente como antecedente, aplica-se a lista do admin pela L-099 (`app/docs/LEIS.md:124`).

As exceções declaradas e curas parciais estão identificadas. O destino segue o critério literal **sem número = MEDIR**. Nenhuma das medidas históricas apresentadas satisfaz integralmente `app/docs/CORTES.md:724`.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2654 | E4C-D04-D05 | ESTRUTURA. Parcial. D05 conserva estado público e exigibilidade. D04 ainda conta perguntas carimbadas em vez de atos humanos. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças Expand-Contract e registro de atos. | MEDIR | E4C | `app/api/views.py:2532`; `app/chamados/services/tarefa_do_dia.py:522-536`; `app/chamados/services/painel.py:261-275`; `app/chamados/models.py:4815-4852`. S1. |
| 2607 | EM-DISPUTA-TRES-DERIVACOES | ESTRUTURA. Persistem critérios distintos por anomalia, disputa aberta e perguntas. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Single Source of Truth. | MEDIR | RAIZ-DA-DISPUTA | `app/api/views_core.py:738-750`; `app/api/views.py:750-762,1320,2576`; `app/chamados/services/pergunta_no_app.py:45-79`. Smoke nativo [nao verificado]. S3. |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | ESTRUTURA. Sítio original anonimizado. Outro comentário nominal permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, anonimização do comentário na origem. Detector existente. | MEDIR | NOME-EM-COMENTARIO-DE-CODIGO | `app/chamados/juizes.py:149-163`; `app/core/regua_cct.py:348`; `bin/nome_no_texto.py:69,197-220`. S5. |
| 2738 | E4A2-RELOGIO-FIO-VIVO | ESTRUTURA. C6 aceita instante injetado, mas há chamada sem instante e leitura interna do relógio. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Clock Injection, L-128. | MEDIR | RELOGIO-INJETADO | `app/chamados/juizes.py:654-666,974-1008,1745-1758`; `app/chamados/services/disputa_emissao.py:1544-1581`; `app/docs/BACKLOG.md:1215`. S1. |
| 2633 | R3-DIFF-SOMBRA-SEM-ACAO | ESTRUTURA. DIFF omite a ação da porta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na projeção do DIFF existente. Peça específica n/a, instrumento. | MEDIR | E3-RESTO-R3 | `app/chamados/management/commands/diff_e3_sombra.py:46-78,127-154`. S2. |
| 2260 | C20-FIO-MUDO-FILA-OPUS | ESTRUTURA. Parcial. Migração já tem transação, trava e conferência. Relógio próprio permanece. Segurança integral da corrida e adoção [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Escritor único, ordem de travas e Clock Injection. | MEDIR | C20-FIO-MUDO, fechada em 17/12; relógio em RELOGIO-INJETADO | `app/chamados/models.py:426-503`; `app/chamados/services/fio.py:2582-2651`; `app/chamados/services/disputa_emissao.py:134-160`; `app/chamados/management/commands/disparar_perguntas_competencia.py:134-150`; `app/docs/BACKLOG.md:2258,1215`. S1/S4. |
| 2755 | PLACAR-FABRICA-UNIDADE | ESTRUTURA. Unidade mista já declarada no comando; rótulo do placar continua incompleto. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso textual no placar. | MEDIR | FIO-E0-V4-E4A-2, fechada | `app/chamados/management/commands/disparar_perguntas_competencia.py:186-216`; `bin/placar_code.sh:382-384`; `app/docs/BACKLOG.md:2593`. S2. |
| 2757 | E4A2-LIMBO-EXPORTADO-COMO-ALVO | ESTRUTURA. Contador inclui motivo cujo escritor encaminha à Pauta DP. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no contador, lendo a classificação existente `limbo_vai_a_pauta`. Peça fonte única. | MEDIR | FIO-E0-V4-E4A-2/C20-FIO-MUDO, fechadas | `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126`; `app/chamados/services/fabrica_da_celula.py:216-249`; `app/docs/BACKLOG.md:2258,2593`. S2. |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | ESTRUTURA. Ensaio continua sem braço de controle. A porta atual condiciona a regeneração ao plantio. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça ensaio pareado, usando as funções reais já existentes. | MEDIR | O317 | `app/chamados/management/commands/materializar_passivo_validado.py:49-115`; `app/chamados/services/passivo_validado.py:521-556`; `app/ponto/portas/regen_exportada.py:279-297`. S6. |
| 2276 | CLASSE-D-FILA-OPUS-2411 | ESTRUTURA. Leitura privada e universos distintos persistem. C11/C12 capturam falhas; corte temporal da lista incompleto. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro de empresa já existe. Leitores devem usar essa autoridade. Peça fonte única. | MEDIR | CLASSE-D / EMPRESAS-EM-OPERACAO-LE-CADASTRO | `app/colaboradores/models.py:45`; `app/config/crons.py:17`; `app/chamados/management/commands/vigiar_fio_morto.py:81`; `app/escala/services/cadastro_realidade.py:1034-1047,1244-1253`; `app/docs/BACKLOG.md:2529`. S1/S2. |
| 2259 | C20-FIO-MUDO-FILA-CODEX | ESTRUTURA. Reabertura já atômica. Dois produtores de reapontamento estão expressamente declarados e compartilham a persistência. Divergência residual [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças escritor único e transação atômica, parcialmente atendidas. | MEDIR | FIO-E0-V4-E1-FILA | `app/chamados/models.py:1466-1468,3658-3666`; `app/chamados/services/fio.py:1093-1124`; `app/docs/BACKLOG.md:2557`. S4. |
| 2587 | FIO-E0-V4-FATO-A03 | ESTRUTURA. Escolha declarada. Reabertura administrativa segue fonte lida e trilha existente enquanto aguarda fato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre a exceção vigente. Peças registro imutável e Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/models.py:2629-2669`; `app/docs/PROMPTS.md:2034`; `app/docs/BACKLOG.md:2587`. S1. |
| 2589 | FIO-E0-V4-FATO-A06 | ESTRUTURA. Escolha declarada. Carimbo de identidade admite decisão própria opcional. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre a exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/models.py:3949-3983`; `app/chamados/services/fio.py:1854-1872`; `app/docs/PROMPTS.md:2034`. S1. |
| 2677 | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | ESTRUTURA. Ordem de travas declarada e porta comum existente. Chamadores ainda compõem aquisições. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Lock Ordering já adotada. | MEDIR | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | `app/chamados/models.py:3230-3239`; `app/chamados/reconciliador.py:732-748,1347-1361`; `app/ponto/services/veredito_celula.py:193-205`; `app/docs/PROMPTS.md:2891`. S4. |
| 2566 | E1-FILA-V2-2-RESIDUOS | ESTRUTURA. Contrato de retorno `None` admite caminho que grava complemento. Custo SQL [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças escritor único e transação atômica. | MEDIR | FIO-E0-V4-E1-FILA | `app/chamados/services/disputa_emissao.py:1078-1136,1189-1193,1218-1221`; `app/docs/BACKLOG.md:2566`. S4. |
| 2737 | E4A1-C6-X-PASSADO-SEM-TURNO | ESTRUTURA. Saída antecipada antecede o desfazer; C6 pode conservar pergunta antiga viva. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro do turno cabe ao admin. Coerência do desfazer cabe à fábrica. Peça fonte única. | MEDIR | CONTRACT E4b/E4c | `app/chamados/services/fabrica_da_celula.py:203-211`; `app/chamados/juizes.py:1688-1691`; `app/docs/BACKLOG.md:2737`. S2. |
| 2763 | PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO | ESTRUTURA. Ausência da pauta pode ficar silenciosa; contador soma pautas vivas. | [nao verificado] | [nao verificado] | [nao verificado] | Validar vínculo/turno no cadastro. Contar pauta faltante na saída existente. Peça fonte única. | MEDIR | MODO-COMUM-PASSADO-SEM-TURNO, fechada | `app/chamados/services/fabrica_da_celula.py:35-61,236-247,333-367`; `app/docs/BACKLOG.md:2736`. S2. |
| 2216 | REABERTURA-QUE-A-PORTA-RECUSA | ESTRUTURA. Formulário visível em situação sem alvo reabrível pela porta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, exibir formulário conforme a eleição existente da porta. Peça fonte única. | MEDIR | REABERTURA-QUE-A-PORTA-RECUSA, após F5 | `app/chamados/services/fio.py:185-200,241-267,495-514`; `app/templates/chamados/partials/modal_fio.html:424-431`. S1. |
| 2217 | EXPLICADOR-EM-LOTE | ESTRUTURA. Carga externa em lote parcialmente curada. Ainda há passagem de carga ausente e recarga por disputa. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Batch Loading, aproveitando a carga existente. | MEDIR | EXPLICADOR-EM-LOTE | `app/chamados/services/fio.py:320-340,485-491,571-572`; `app/chamados/services/explicador.py:164-166`. S1. |
| 1718 | Q-VIVAS-LEITORES-SEM-JUIZ | ESTRUTURA. Escritor e cobrança já passam pelo C6. Janela conserva pré-filtro e raio-X tem confirmação opcional. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça fonte única, C6 existente. | MEDIR | VIVA-DELEGA-AO-JUIZ | `app/ponto/services/veredito_celula.py:204-218`; `app/chamados/services/cobranca.py:237-242`; `app/chamados/services/janela_colab.py:61-71`; `app/chamados/services/raiox.py:121-125`; `app/docs/BACKLOG.md:1715`. S1. |
| 1370 | O261-E-F2-FILA | ESTRUTURA. Curados tratamento da recusa, restauração em memória e parte da identidade. Restam relógio próprio, trava e avaliação C6 repetida. Léxico do teste [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Clock Injection, escritor único e atomicidade. | MEDIR | O261-E-F2; relógio em RELOGIO-INJETADO | `app/chamados/services/materializacao.py:1216-1223`; `app/chamados/models.py:3119,3801-3935,3976,4119`; `app/chamados/reconciliador.py:403`. S1/S4. |
| 2590 | FIO-E0-V4-FATO-A17 | ESTRUTURA. Escolha declarada. Pendência técnica deriva dos insumos enquanto aguarda ato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/services/materializacao.py:968-1009,2193-2211`; `app/docs/PROMPTS.md:2034`. S1. |
| 2591 | FIO-E0-V4-FATO-A18 | ESTRUTURA. Escolha declarada. Recusa técnica conserva motivo e nota enquanto aguarda ato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/services/materializacao.py:1907-1952`; `app/docs/PROMPTS.md:2034`. S1. |
| 2572 | E4B-D2-ANCORA-RAIOX | ESTRUTURA. Raio-X prefere destino vivo; fio devolve destino independentemente desse estado. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça fonte única da âncora. | MEDIR | E4B-D2 | `app/chamados/services/raiox.py:167-175`; `app/chamados/services/fio.py:98-117`. S1. |
| 2218 | E4C-F5-SILENCIO-ADMIN | ESTRUTURA. Regra exige ADMIN para ressuscitada na aberta. Tarefa conserva silêncio sem ação. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça máquina de estados e registro de atos. | MEDIR | E4C-F5-SILENCIO-ADMIN | `app/docs/CORTES.md:634`; `app/chamados/services/tarefa_do_dia.py:193-194,409-415`; `app/chamados/models.py:4948-4952`. S1. |
| 2727 | PREVIEW-REOFERECE-RECUSADA | ESTRUTURA. Prévia recompõe classe A; execução reclassifica e devolve recusas, sem exclusão causal na próxima prévia. | [nao verificado] | [nao verificado] | [nao verificado] | Na prévia existente, pela classificação real. Peça de mercado específica [nao verificado]. | MEDIR | LOTE-VALIDAR-VIRA-JOB, encerrada sem dona ativa | `app/chamados/services/validacao.py:1144-1225,1308-1345,1382-1408`; `app/docs/BACKLOG.md:2294`. S4. |

### Medidas históricas aproveitáveis como casos de origem

- **1807** — um sítio medido em 18/10. Censo nominal integral [nao verificado]. `app/docs/BACKLOG.md:1807`.
- **1825** — DIFF de 19/10 nas sete exportadas. Nos quatro pares fora de 09, 17 colaboradores perderam 333,70 h de adicional noturno e oito ganharam 236,87 h. São deltas do ato inteiro, com atribuição causal à relavratura [nao verificado]. `app/docs/BACKLOG.md:1825`.
- **2737** — sonda1.r, 09/11 às 21:53, registrou zero ocorrências de `PASSADO_SEM_TURNO_nao_desfaz`, com dois casos na aberta e 187 na exportada examinados. Repetição na competência anterior [nao verificado]. `app/docs/BACKLOG.md:2737`.
- **2216** — 119 cartões incompatíveis com a porta, sonda c3c. Colaboradores distintos e competência [nao verificado]. `app/docs/BACKLOG.md:2216`.
- **1718** — 160 perguntas generosas nas competências 10 e 11, 2.963 na frota, achado de 23/10. Impacto dos leitores e escritores efetivamente divergentes [nao verificado]. `app/docs/BACKLOG.md:1718`.
- **2218** — quatro perguntas no caderno de 20/11. Censo da frota [nao verificado]. `app/docs/BACKLOG.md:2218`.
- **2727** — 29 referências reoferecidas onze vezes em 30/10, 40 quatro vezes entre 03 e 06/11, 59/59 em 11/11 às 09:20. Medida causal por colaborador e competência [nao verificado]. `app/docs/BACKLOG.md:2727`.

### Causas compartilhadas

- **2738, 2260 e 1370**, parcela do relógio. Dona transversal RELOGIO-INJETADO. `app/docs/BACKLOG.md:1215`.
- **2587, 2589, 2590 e 2591**, ausência de fato próprio com projeção por fonte lida expressamente autorizada. Dona FIO-E0-V4-E4-ESCRITORES, após E4d. `app/docs/BACKLOG.md:2583,2587-2591`.
- **2737 e 2763**, saída antecipada no passado sem turno. Dona do ramo MODO-COMUM-PASSADO-SEM-TURNO; o desfazer de 2737 está registrado no CONTRACT. `app/chamados/services/fabrica_da_celula.py:203-211`; `app/docs/BACKLOG.md:2736-2737`.
- **2260 e 2259**, parcela do reapontamento e da costura. Dona da persistência comum FIO-E0-V4-E1-FILA. `app/chamados/services/fio.py:1093-1124,2582-2651`; `app/docs/BACKLOG.md:2557`.

### Sondas necessárias

Regra comum para todas as sondas de competência: universo integral por empresa, com `janela_fechamento` (`app/ponto/janelas.py:66`) e competência do fato (`app/chamados/juizes.py:2689`). Filtro por atributo causal, confrontado com a saída da função real, FP e FN zerados, repetição na competência anterior sem ajuste. Contar colaboradores distintos, casos, dias e minutos por rubrica. Para qualquer efeito financeiro, usar na sombra `recalcular_fechamento_mes` com `somente_leitura=True` e `calcular_devido=True`, confrontando a rubrica causal com o TXT vigente pelas funções existentes (`app/ponto/services/fechamento.py:648-679`; `app/folha/export.py:668,743`; `app/ponto/services/diff_frota.py:45`). `app/docs/CORTES.md:724`.

- **S1 — Chamados, disputas, perguntas e decisões.** Leitura em prod, universo integral inclusive fechadas e sem container. C6 (`app/chamados/juizes.py:974,1745`), painel (`app/chamados/services/painel.py:198`), fio (`app/chamados/services/fio.py:448`), explicador (`app/chamados/services/explicador.py:151`), raio-X (`app/chamados/services/raiox.py:65`), tarefa (`app/chamados/services/tarefa_do_dia.py:504`) e materialização (`app/chamados/services/materializacao.py:968`): contar validações repetidas, divergência de relógio, atos próprios ausentes, formulários recusáveis, recargas, perguntas mortas que alteram saída, âncoras divergentes e ressuscitadas sem ADMIN. Para CLASSE-D, incluir universo do carimbo (`app/chamados/services/vigia_carimbo.py:130-145`).
- **S2 — Células, fábrica e vigia.** Leitura em prod de toda a competência, incluindo dia sem célula e empresa fora de operação como controle. `vencidos_no_instante`, `pauta_cadastro_existente` e `motivos_que_o_evento_deixou` (`app/chamados/services/fabrica_da_celula.py:35,236,333`), `contador_fio_mudo` (`app/chamados/management/commands/disparar_perguntas_competencia.py:77`), `q_carimbo_desfazivel` (`app/chamados/services/relavra_via.py:171`) e `censo/censo_alcance` (`app/chamados/services/vigia_fio.py:296,524`). Contar alvos indevidos, perguntas, pautas, passado sem turno com carimbo vivo ou sem pauta, divergências do universo operacional e erros C11/C12. Na sombra, conferir ação bruta das portas contra o DIFF existente (`app/chamados/management/commands/diff_e3_sombra.py:46-78`).
- **S3 — Batidas por canal.** Sombra, universo integral das batidas da competência e anterior. Reproduzir `api_bater_ponto` (`app/api/views_core.py:378`; `app/api/views.py:395`), confrontando `colaborador_em_disputa` (`app/chamados/services/disputa_emissao.py:39`) e `perguntas_do_app` (`app/chamados/services/pergunta_no_app.py:45`). Estratos SEM e COM pergunta viva, contando respostas divergentes, confirmações e colaboradores. Smoke do app compilado [nao verificado].
- **S4 — Escritores sobre o universo de S1/S2.** Sombra, reexecução e concorrência das portas `_plano_pergunta_viva`, `reabrir`, `trava_na_ordem`, `carimbar` (`app/chamados/models.py:426,1468,3239,3801`), `migrar_resolvedoras_vivas` (`app/chamados/services/fio.py:2582`), `criar_disputa_a_partir_de_chamados_orfaos` (`app/chamados/services/disputa_emissao.py:1128`), `validar_lote_classe_a` e `fila_validar_classificada` (`app/chamados/services/validacao.py:1144,1382`). Contar corrida, escrita com retorno `None`, divergência de ordem, C6 repetido, tempo SQL e referência recusada que retorna sem mudança causal.
- **S5 — Comentários e docstrings.** Leitura de `app/**/*.py`, pela função existente `universo` e `achados` (`bin/nome_no_texto.py:69,197-220`), com universo nominal autorizado em leitura. Contar sítios e pessoas distintas anonimizadas, conferindo FP/FN. Unidade de medida desta dívida é exposição em código (`app/docs/BACKLOG.md:1807`).
- **S6 — Passivo validado.** Sombra. Universo integral das competências do ensaio e respectivas anteriores. Comparar, sob rollback, o ato existente de `materializar_passivo_validado` (`app/chamados/management/commands/materializar_passivo_validado.py:49-115`) com controle de plantio zero pela porta `regenerar_em_exportada` (`app/ponto/portas/regen_exportada.py:186,279-297`). Contar colaboradores e minutos decorrentes exclusivamente da relavratura, do plantio e do efeito total, confrontando o TXT vigente.

### Total por destino

- CURADA — **0**
- AVISO — **0**
- LISTA AO DP — **0**
- FATIA DA OBRA DONA — **0**
- MEDIR — **26**

**Total: 26/26 dívidas.** A ausência de medida causal válida impede fechar o destino definitivo destas linhas, conforme `app/docs/CORTES.md:724` e `CLAUDE.md:233-240`.

## 19/12 02:03 · sessao 07bb767a4cd5 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite | onde: app/ponto/tests/test_pisos_adesao_f5.py:196

## 1. Cura e diff por arquivo

| Arquivo | Diff | Alteração |
|---|---:|---|
| `emitir_furo_retroativo.py:60-65` | +2/-2 | Piso extraído do próprio mapa histórico. |
| `supra_juiz.py:110-115` | +2/-4 | Piso e contagem extraídos do mesmo mapa. |
| `reconciliar_grade.py:104-107` | +4/-5 | Uma carga histórica em lote para todos os colaboradores selecionados. |
| `test_pisos_adesao_f5.py:89-339` | +126/-10 | Sete casos de corrida, dois de universo F20 e um controle da primeira PK. |

As asserções existentes foram preservadas. O observador do lote passou a acompanhar o retorno da autoridade utilizada pela produção. `app/ponto/tests/test_pisos_adesao_f5.py:307-339`.

### D1 — Contraexemplo confirmado

Uma S de intervalo às 00h01, seguida de E às 00h02 e S às 07h50, produz este mapa histórico, reproduzido em memória pelo juiz real.

| PK | Dia julgado |
|---|---|
| 3 | 21/11 |
| 1 | 20/11 |
| 2 | 20/11 |

A primeira PK apurável tem dia **21/11**, enquanto o menor dia é **20/11**. A marca de intervalo sem turno conserva o dia civil. O par posterior pertence à véspera. `app/ponto/turnos.py:319-331,1333-1383,3105-3114`.

Por isso, os três comandos utilizam a primeira resposta do mapa, cuja ordem é estabelecida pela carga `(timestamp, pk)` e preservada pela projeção. `app/ponto/turnos.py:3162-3163,3187,3105-3114`.

### D2 — Lote

`reconciliar_grade` entrega todos os colaboradores selecionados à carga histórica. Quem possui marca viva recebe o piso daquela carga. A ausência de histórico mantém o piso ausente. `app/ponto/management/commands/reconciliar_grade.py:104-115`.

## 2. RED-CERTO

A interposição utiliza `patch.object(..., wraps=interpor)`.

- Nos classificadores, a alteração ocorre depois da resposta histórica e antes da seleção da primeira PK existente na base. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`.
- Na grade, ocorre imediatamente antes da carga histórica, quando a base já selecionou as primeiras PKs. `app/ponto/tests/test_pisos_adesao_f5.py:239-276`.
- F20 inclui retratada dentro do pad e primeira viva fora dele. `app/ponto/tests/test_pisos_adesao_f5.py:278-290`.

Execução dos REDs com banco e morte efetiva dos mutantes [nao verificado].

## 3. Mutantes de produção

Os oito blocos abaixo passaram individualmente por `git apply --check` contra a cópia construída. A certificação comportamental cabe ao Code.

### M1 — Reintroduzir a segunda consulta no emissor

Testes que devem matar o mutante: [nao verificado]

- `test_RED_B1_furo_gravada_entre_leituras`
- `test_RED_B1_furo_retratada_entre_leituras`

A primeira PK recém-gravada fica ausente do mapa, ou a primeira marca retratada desaparece da consulta posterior. O piso esperado D+2 perde-se. `app/ponto/tests/test_pisos_adesao_f5.py:196-231`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -62,7 +62,8 @@
             if not contagem_por_dia:
                 continue
             # O mapa histórico preserva a ordem (timestamp, pk) das marcas apuráveis.
-            adesao = next(iter(dias_por_batida.values()))
+            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            adesao = dias_por_batida.get(_p.pk) if _p else None
             # T4.2-LEITOR (01/09): pergunta a CELULA. Enquanto montasse a grade,
             # este passe perguntava com uma fonte e o cartorio respondia com
             # outra — a mesma discordancia que o T6.1 curou no supra_juiz.
```

### M2 — Reintroduzir a segunda consulta no supra-juiz

Testes que devem matar o mutante: [nao verificado]

- `test_RED_B1_supra_gravada_entre_leituras`
- `test_RED_B1_supra_retratada_entre_leituras`

O teste exige o piso D+2 e a classificação real `FURO_PRE_ADOCAO`. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -112,7 +112,8 @@
             if not contagem_por_dia:
                 continue
             # A primeira marca apurável vem do mesmo histórico da contagem, em ordem (timestamp, pk).
-            adesao = next(iter(dias_por_batida.values()))
+            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            adesao = dias_por_batida.get(_p.pk) if _p else None
             # CASA-CHAMADO-C1 (lei 25/10 15:1x (a)): "o dia acabou?" e a juiza do dia encerrado, pela janela.
             from ponto.turnos import dias_encerrados
             _enc = dias_encerrados(c, ini, fim, agora=agora, motivos=True)
```

### M3 — Separar novamente identidade e julgamento na grade

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_RED_B1_grade_gravada_entre_leituras` | Piso antigo D+2 produz duas pré-adesões. Esperada uma. |
| `test_RED_B1_grade_primeira_viva_gravada_entre_leituras` | Seleção inicial vazia perde a primeira viva de D+1. |
| `test_RED_B1_grade_retratada_entre_leituras` | PK retratada perde a resposta, apesar da S viva em D+2. Esperadas duas pré-adesões. |

`app/ponto/tests/test_pisos_adesao_f5.py:255-276`.

```diff
--- a/app/ponto/management/commands/reconciliar_grade.py
+++ b/app/ponto/management/commands/reconciliar_grade.py
@@ -101,10 +101,11 @@
         if o['limit']:
             colabs = colabs[:o['limit']]
         colabs = list(colabs)
-        from ponto.turnos import _carregar_dias_das_batidas
-        historicos = _carregar_dias_das_batidas([c.pk for c in colabs])
-        # Cada mapa histórico preserva a ordem (timestamp, pk) da mesma carga apurável.
-        piso = {cid: next(iter(dias.values())) for cid, (_, dias) in historicos.items() if dias}
+        from ponto.turnos import batidas_apuraveis, dias_das_batidas_identificadas
+        primeiras = list(batidas_apuraveis(None).filter(colaborador_id__in=[c.pk for c in colabs])
+                         .order_by('colaborador_id', 'timestamp', 'pk').distinct('colaborador_id'))
+        dias_por_batida = dias_das_batidas_identificadas(primeiras)
+        piso = {b.colaborador_id: dias_por_batida.get(b.pk) for b in primeiras}
 
         self.stdout.write('[%s] reconciliar_grade  empresa=%s  janela %s..%s  universo=%d'
                           % ('APPLY' if apply else 'SHADOW', emps, win0, ref, len(batted)))
```

### M4 — F20 no supra-juiz

Teste `test_RED_F20_supra_retratada_no_pad_primeira_viva_fora`. A consulta crua admite o colaborador indevidamente. `app/ponto/tests/test_pisos_adesao_f5.py:278-283`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -104,7 +104,8 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        from ponto.models import Batida
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
```

### M5 — F20 no emissor

Teste adicional `test_RED_F20_furo_retratada_no_pad_primeira_viva_fora`, pela mesma regra do universo. `app/ponto/tests/test_pisos_adesao_f5.py:285-290`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -54,7 +54,8 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        from ponto.models import Batida
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
```

### M6 — Menor dia no emissor

Teste `test_controle_piso_primeira_pk_com_dia_maior_que_o_minimo`. O piso esperado D+1 vira D. `app/ponto/tests/test_pisos_adesao_f5.py:292-304`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -62,7 +62,7 @@
             if not contagem_por_dia:
                 continue
             # O mapa histórico preserva a ordem (timestamp, pk) das marcas apuráveis.
-            adesao = next(iter(dias_por_batida.values()))
+            adesao = min(dias_por_batida.values())
             # T4.2-LEITOR (01/09): pergunta a CELULA. Enquanto montasse a grade,
             # este passe perguntava com uma fonte e o cartorio respondia com
             # outra — a mesma discordancia que o T6.1 curou no supra_juiz.
```

### M7 — Menor dia no supra-juiz

Mesmo controle, no subteste do supra-juiz. `app/ponto/tests/test_pisos_adesao_f5.py:301-304`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -112,7 +112,7 @@
             if not contagem_por_dia:
                 continue
             # A primeira marca apurável vem do mesmo histórico da contagem, em ordem (timestamp, pk).
-            adesao = next(iter(dias_por_batida.values()))
+            adesao = min(dias_por_batida.values())
             # CASA-CHAMADO-C1 (lei 25/10 15:1x (a)): "o dia acabou?" e a juiza do dia encerrado, pela janela.
             from ponto.turnos import dias_encerrados
             _enc = dias_encerrados(c, ini, fim, agora=agora, motivos=True)
```

### M8 — Menor dia na grade

Mesmo controle. A pré-adesão de D desaparece. `app/ponto/tests/test_pisos_adesao_f5.py:305`.

```diff
--- a/app/ponto/management/commands/reconciliar_grade.py
+++ b/app/ponto/management/commands/reconciliar_grade.py
@@ -104,7 +104,7 @@
         from ponto.turnos import _carregar_dias_das_batidas
         historicos = _carregar_dias_das_batidas([c.pk for c in colabs])
         # Cada mapa histórico preserva a ordem (timestamp, pk) da mesma carga apurável.
-        piso = {cid: next(iter(dias.values())) for cid, (_, dias) in historicos.items() if dias}
+        piso = {cid: min(dias.values()) for cid, (_, dias) in historicos.items() if dias}
 
         self.stdout.write('[%s] reconciliar_grade  empresa=%s  janela %s..%s  universo=%d'
                           % ('APPLY' if apply else 'SHADOW', emps, win0, ref, len(batted)))
```

Os controles F20 e de primeira PK protegem regras existentes na base. Seu RED é esperado sob os respectivos mutantes. `app/ponto/tests/test_pisos_adesao_f5.py:278-305`.

## 4. Catracas

Medição pelas funções reais, antes e depois da alteração.

| Medida | Antes | Depois |
|---|---:|---:|
| J | 30 | 30 |
| P | 83 | 83 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações de dia | 47 | 47 |
| A1 | 6 | 6 |
| A2 | 15 | 15 |
| B1 | 44 | 44 |
| B2 | 165 | 165 |
| Composição | 54 | 54 |

Identidades, multiplicidades, composição e `CLASSIFICAR` iguais. Diferenças de sítios vazias. `app/ponto/tests/test_contract_no_batida_date.py:430-437`, `app/core/medida_turno_do_par.py:335-453`.

## 5. Verificação

**129 testes sem banco passaram**, distribuídos pelos seguintes selos. [nao verificado]

- `app/ponto/tests/test_e4b_c5_sem_banco.py:153`
- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:318`
- `app/ponto/tests/test_os6_lastro_sem_banco.py:24`
- `app/ponto/tests/test_dia_batida_leitores_c10.py:16`
- `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:19`

Os três arquivos de dublês previstos no brief dispensaram alterações.

Suíte Django, REDs com banco, morte comportamental dos mutantes e impacto financeiro [nao verificado]. [nao verificado]

## 6. LEI-AKITA

- Origem: os três comandos de piso.
- Testemunha: `app/ponto/turnos.py:3027-3061`.
- Consumidor: `app/ponto/supra_juiz.py:314,385-420`.
- Juízes novos: **0**.
- Padrão: Single Source of Truth.

**Perguntas de lei: 0.**

## 19/12 02:03 · sessao 6627bb0dfa46 · - · - · origem=Ronald (tmux)

| BACKLOG | Causa | Resultado | Obra dona | Prova |
|---|---|---|---|---|
| 2293 | ESTRUTURA | MEDIR. Prazo vencido retorna à fila, mas permanece oculto pela partição. Fonte única e Clock Injection. | ESMERIL-V2 | verbos.py:48-51; painel.py:190,324-331; tarefa_do_dia.py:833; PROMPTS.md:1918 |
| 1371 | ESTRUTURA | AVISO. Selos, recuperação em memória e autor cobertos. Resta rótulo impreciso. | O261-E | test_o261e_f2_ramo_e_i20.py:12,197-198,266; test_o261e_f2_fila.py:184-234; models.py:3861-3864,3932-3945 |
| 2758 | ESTRUTURA | AVISO. Substring no teste. Contador real deduplica os alvos. Fitness function. | FIO-E0-V4-E4A-2 | test_selo_emissor_fio_mudo.py:272; disparar_perguntas_competencia.py:77-126,200-201 | [nao verificado]
| 2201 | ESTRUTURA | MEDIR. Ordem inversa das travas permanece. | MAPA-TRAVAS | vinculo.py:1053-1073; cadastro_futuro.py:52-66; celula.py:267-279,726-737; BACKLOG.md:2829 |
| 2701 | ESTRUTURA | AVISO. Permissão curada, compatibilidade histórica intencional, repetição da leitura de protestos permanece. Projeção reconstruível. | FDS-FERIAS-COM-BATIDA-PORTA | views.py:994-1002; portas_retencao.py:14-21,123-126,397-403; test_os6_fio_unico_sem_banco.py:587-597; test_retrato_porta_pelo_motivo.py:491-524 |
| 2964 | ESTRUTURA | MEDIR. Falha de carimbo admite retorno zero, janela fixa e margem estreita. Shadow mode. | CRON-NAO-CABE-SOMBRA-87-MIN | sombra.sh:526,529-542; trava.sh:25-37; crons.py:241,385-387,801-803; pipeline_placar.py:19-37 |
| 2292 | ESTRUTURA | AVISO. Papel de medida explicitamente declarado. Projeção reconstruível. | ESMERIL-V2 | espelho_verdade.py:24-33,61,94,181,200-219 |
| 2703 | ESTRUTURA | AVISO. Guarda textual parcial; extensão e agente misto são escolhas expressas. Instrumento. | ESMERIL-DA-FABRICA | codex_pergunta.sh:329,345-356,414-416; CLAUDE.md:245-248; BACKLOG.md:2703,2965-2966 |
| 2754 | ESTRUTURA | MEDIR. Alarme de negócio visível individualmente e omitido na agregação. | CRON-NAO-CABE-SOMBRA-87-MIN | pipeline_placar.py:63-84,132-150,171-176; crons_quebrados.py:1-7,46 |

Números de produção, minutos e exportações incorretas [nao verificado]. Sondas e referências detalhadas encaminhadas à consolidação.

## 19/12 02:02 · sessao cb0dce89aee4 · - · - · origem=Ronald (tmux)

- **1732 — AVISO / ESMERIL–O137.** ESTRUTURA, cadeia órfã permanece em `app/folha/export.py:165,193–205` e `app/ponto/catalogo/ausencias.py:290`. Referências externas restritas aos testes. L-111 exige exclusão (`LEIS.md:139`). Fonte única (`GLOSSARIO.md:11`). Sem incidência funcional direta na cópia. Produção [nao verificado].
- **2634 — AVISO / R3–ESMERIL.** ESTRUTURA, contador órfão `app/folha/retrato_folha.py:1512–1519` lê `frescor_dos_retratos:1450`. Referências externas restritas aos testes (`test_frescor_do_retrato.py:122`, `test_e3_r3_c15_sem_banco.py:112,205`). Mesma causa e tratamento de 1732. Produção [nao verificado].
- **2636 — MEDIR / POS-20.** ESTRUTURA, `app/folha/retrato_folha.py:1330` aceita relógio ausente, `app/folha/export.py:1432–1439` resolve internamente. Clock Injection declarado em `LEIS.md:152`. Sonda somente leitura compara os resultados de `_dias_sem_decisao` com instante único e relógio cruzando a meia-noite, no universo das competências 12 e 11, contando colaboradores, dias, minutos e divergências exportadas. Produção [nao verificado].
- **1695 — AVISO / UI-FECHAMENTO.** ESTRUTURA de apresentação. Recorte já fornece hora da lavra e frescor (`app/folha/views_retrato.py:205–212`), PDF usa recorte (`:397–400`) e imprime hora da emissão (`app/relatorios/pdf_base.py:145,151`). Cabe aviso usando o carimbo existente. Fonte única `GLOSSARIO.md:11`. Se exigida medida, comparar `frescor_dos_retratos:1450` e `classificar_export:879` com linhas do retrato, competências 12 e 11, por causa do fechamento posterior à lavra. Produção [nao verificado].
- **1834 — MEDIR / fila registrada em BACKLOG:1834.** ESTRUTURA, empacotador duplicado (`app/pautas/management/commands/pauta_dia_em_aberto.py:46–61`), existe `partir_em_pautas` (`app/pautas/services.py:126–169`), escritor corta em `:208`. Origem no chamador. Sonda somente leitura aplica `passivo_da_competencia` (`app/ponto/services/dias_em_aberto.py:77–134`) e compara textos produzidos, perdas por classe/colaborador e minutos, competências 12 e 11. A medida de 17/12 em `BACKLOG.md:1833` encontrou 1.581 pautas, nenhuma com ≥490 caracteres, mas não satisfaz o recorte causal requerido.
- **2761 — MEDIR / registro congelado BACKLOG:2761.** ESTRUTURA, colisão de identidade por texto aceito em `app/pautas/views.py:72–82`, `app/pautas/services.py:176–208`, reconhecido por prefixo em `app/chamados/services/fabrica_da_celula.py:307–333`. Cabe reservar prefixo na porta humana, validação no escritor (`PLANO-PADROES.md:49`). Sonda somente leitura `_pautas_cadastro`, `pauta_cadastro_existente` e `contador_cadastro_sem_turno` (`:314,333,355`) por autoria humana/prefixo, todas pautas e colaboradores das competências 12 e 11. Dona ativa [nao verificado], pois a irmã está encerrada sem dona (`BACKLOG.md:2762`).
- **1783 — MEDIR / O280.** ESTRUTURA de alimentação, parcialmente resolvida. `eh_feriado` responde pelo conjunto injetado (`app/ponto/motor_calculo_v2.py:1076–1087`); marcos usam Identity Map (`app/escala/alimentacao.py:24–53`, `app/escala/models.py:1245–1280`). `regua_do_dia` ainda consulta sem janela (`app/ponto/calculador/periodo.py:510–517`). Cabe passar insumos já carregados. Sombra com `recalcular_fechamento_mes` (`app/ponto/services/fechamento.py:648`), `apurar_por_fatia:167` e `reler` (`periodo.py:537`), universo das competências 12 e 11, comparar queries por pilha e diferenças por colaborador/rubrica/minutos, exportadas somente leitura. O laudo de 16/10 (`BACKLOG.md:1783`) mede queries e declara equivalência de resultado, insuficiente para quantificar afetação causal integral.
- **1788 — AVISO / O280, docs-no-marco.** ESTRUTURA documental. Comentário em `app/ponto/calculador/periodo.py:663` cita offset obsoleto. Função atual `app/ponto/motor_calculo_v2.py:1950–1968`. Referência por símbolo declarada em `BACKLOG.md:1788`; L-106 em `LEIS.md:134`. Sem incidência de execução do comentário. Produção [nao verificado].

## 19/12 02:02 · sessao 49f5e845303a · - · - · origem=Ronald (tmux)

Todos os oito itens têm causa **ESTRUTURA** pelos sítios abaixo e pela classificação de `app/docs/LEIS.md:124`. Impacto em colaboradores, minutos por competência e exportações erradas permanece [nao verificado].

| BACKLOG | Resultado | Prova e destino |
|---|---|---|
| 2217 | Parcialmente curada | Carga externa em lote existe, mas `app/chamados/services/fio.py:485-491,571-572` ainda permite recarga em `app/chamados/services/explicador.py:164-166`. MEDIR, dona EXPLICADOR-EM-LOTE. Peça batch loading. |
| 1718 | Parcialmente curada | Escritor já consulta C6 em `app/ponto/services/veredito_celula.py:204-218`, cobrança em `app/chamados/services/cobranca.py:237-242`. Janela permanece generosa em `app/chamados/services/janela_colab.py:61-71`, raio-X possui confirmação opcional em `app/chamados/services/raiox.py:121-125`. MEDIR, dona VIVA-DELEGA-AO-JUIZ (`app/docs/BACKLOG.md:1715`). Peça SSOT. |
| 1370 | Parcialmente curada | Recusa tratada em `app/chamados/services/materializacao.py:1216-1223`, restauração em `app/chamados/models.py:3928-3935`, catálogo único em `app/chamados/models.py:3119`. Restam relógio próprio (`app/chamados/models.py:3976,4119`) e C6 duplicado (`app/chamados/reconciliador.py:403`, `app/chamados/models.py:3903`). MEDIR, dona O261-E-F2. Peças Clock Injection e escritor único. |
| 2590 | Escolha declarada | Pendência técnica pelo derivador (`app/chamados/services/materializacao.py:968-1009,2193-2211`). AVISO, exceção A17 expressamente vigente (`app/docs/PROMPTS.md:2034`). Dona FIO-E0-V4-E4-ESCRITORES, após E4d. Peça Expand-Contract. |
| 2591 | Escolha declarada | Recusa técnica por motivo e nota (`app/chamados/services/materializacao.py:1907-1952`). AVISO, exceção A18 expressamente vigente (`app/docs/PROMPTS.md:2034`). Mesma dona e peça de 2590. |
| 2572 | Critérios distintos | `app/chamados/services/fio.py:117` usa destino ou pai, `app/chamados/services/raiox.py:167-175` prefere destino vivo. MEDIR divergência efetiva de crédito, dona E4b-D2 conforme `app/docs/BACKLOG.md:2572`. Peça SSOT. |
| 2218 | Pendente | `app/docs/CORTES.md:634` exige admin em competência aberta. `app/chamados/services/tarefa_do_dia.py:193-194,409-415` conserva silêncio sem ação. MEDIR, dona E4C-F5-SILENCIO-ADMIN (`app/docs/BACKLOG.md:2218`). Peças máquina de estados e log imutável. |
| 2727 | Pendente | Prévia pela classe A e POST reclassificado não guardam exclusão da recusa anterior (`app/chamados/services/validacao.py:1144-1225,1382-1408`). MEDIR. Dona nominal LOTE-VALIDAR-VIRA-JOB encerrada em `app/docs/BACKLOG.md:2294`. Padrão específico [nao verificado]. |

Validação cadastral não resolve essas divergências de implementação, conforme os sítios de cada linha. As contagens históricas de perguntas e referências em `app/docs/BACKLOG.md:1718,2218,2727` não satisfazem a estratificação exigida em `app/docs/CORTES.md:724`.

Sondas e referências completas enviadas ao agente principal. Total sugerido de seis MEDIR e dois AVISO por exceção declarada (`app/docs/PROMPTS.md:2034`).

## 19/12 02:02 · sessao bc770617e105 · - · - · origem=Ronald (tmux)

9 dívidas examinadas, com provas e sondas encaminhadas ao agente principal.

- **2259:** reabertura atômica e dois escritores expressamente declarados, compartilhando a persistência. `app/chamados/models.py:1466–1468,3658–3666`, `app/chamados/services/fio.py:1093–1124`.
- **2587, 2589, 2677:** escolhas expressamente declaradas em `app/docs/PROMPTS.md:2034,2891`. Destino AVISO, sujeito à interpretação do requisito de medida.
- **2276, 2566, 2737, 2763, 2216:** MEDIR. Evidência estrutural atual nos respectivos sítios do código, impacto financeiro [nao verificado].
- **2737 e 2763:** consolidar a sonda de células passadas sem turno, distinguindo carimbo sem lastro e ausência de pauta. `app/chamados/services/fabrica_da_celula.py:203–211,333–367`, `app/chamados/services/relavra_via.py:171–188`.

Nenhuma medida histórica fornecida para estes nove itens demonstra integralmente a estratificação exigida em `app/docs/CORTES.md:724`.

## 19/12 02:02 · sessao 6ea1ee207caa · - · - · origem=Ronald (tmux)

As nove dívidas são ESTRUTURA nos sítios examinados. A exceção é o passivo de origem das férias, cujo cadastro sem vínculo segue para o DP, conforme `app/ponto/services/ausencia.py:1699–1705`.

- **2747 + 2754** — mesma causa na agregação de alarmes. Dona PLACAR-A5-RC2-SEM-ALARME. AVISO operacional.
- **2774** — relógio da sombra duplicado. AVISO operacional. Dona RELOGIO-FORA-DA-BORDA.
- **2210** — três entradas de quarentena persistem. AVISO operacional, dona própria.
- **2679** — dois interpretadores de argumentos. AVISO operacional, dona própria.
- **2283** — selo aceita congelamento por arquivo. AVISO operacional, dona ESMERIL-V2.
- **1835** — exceção restrita ainda ausente do selo. AVISO operacional, dona própria.
- **2478** — obrigação de medida por pouso permanece. AVISO operacional, dona própria. [nao verificado]
- **2676** — inconsistência documental, sem mudança de execução. AVISO, dona PARCIAL-BORDA-SEMIABERTA.
- **2811** — concorrência e tratamento de ValidationError já curados. Confirmação herdada e falta de trilha persistem. MEDIR, dona F-346. `app/ferias/services.py:636–658,711–748`, `app/ferias/views.py:741–757`.

Colaboradores, minutos e competências exportadas erradas [nao verificado] para todas. As sondas e referências individuais foram transmitidas ao agente principal.

## 19/12 02:02 · sessao 6c029ba74eb9 · - · - · origem=Ronald (tmux)

Nove dívidas examinadas e encaminhadas ao agente principal com os sítios atuais, classificação causal, peças existentes, donas e sondas propostas. Nenhum arquivo alterado.

Os números históricos de BACKLOG:1825 medem o ato completo. A atribuição causal da relavratura permanece [nao verificado], conforme o retorno condicionado ao plantio em `app/chamados/services/passivo_validado.py:521-556`.

A unidade mista do placar já está declarada em `app/chamados/management/commands/disparar_perguntas_competencia.py:212-216`. O rótulo pode ser corrigido diretamente em `bin/placar_code.sh:382-384`.

## 19/12 02:00 · sessao cb2bf5f8cfbe · - · - · origem=Ronald (tmux)

A sonda deve comparar **main c4a379f9b e candidata n1k**, usando a mesma fotografia da sombra e o universo integral de `universo_da_competencia`, por empresa e competência. A identidade das árvores permanece [nao verificado]. `app/ponto/services/fechamento.py:505-566`, `app/ponto/janelas.py:66-69`.

- **A:** confrontar as entradas pelos PKs das batidas, associadas aos timestamps dos períodos, e ler `resultado.dia_da_jornada`. A main pode atribuir D ao período aberto das 09:01, mesmo sem pagar minutos. A candidata passa a pagar no mesmo D. Portanto é necessário informar também os fechamentos com aviso cujo dia financeiro diverge do dia declarado e os pares seguintes cujo dia financeiro mudou. `app/ponto/adaptador_motor.py:71-81`, `app/ponto/motor_calculo_v2.py:2663-2707,2742-2744`.
- **B:** obter todos os turnos históricos por `turnos_do_colab(c,None,None)` e usar as assinaturas de `julgar_evento_da_batida`. Contar separadamente os turnos desaparecidos que perderam PKs e aqueles legitimamente consumidos pelo fechamento autorizado. A união histórica dos PKs evita que um deslocamento entre competências pareça perda. `app/ponto/turnos.py:1907-1922,3263-3275,3316-3320`.
- **C:** calcular HE50 + HE100 − HE100_feriado por dia financeiro, somente entre períodos que integram as rubricas pagas, cruzando decisões vigentes. Somar os aumentos positivos diários sem compensação por reduções de outros dias. A dobra promovida de folga-feriado fica excluída por construção. `app/ponto/motor_calculo_v2.py:345-357`, `app/ponto/services/gestao_he.py:69-95`, `app/ponto/services/fechamento.py:1216-1238`.

`autoridade_do_periodo(c,ini,fim,competencia=(2026,mes))` fornece os períodos e seus dias com a alimentação real da folha. Seu ramo sem escala exige identificação de lacunas de cobertura. `app/ponto/services/espelho.py:1029,1220-1255`.

A forma de DIFF existente contém as três colunas GRAVADO, HOJE e NOVO, mas `medir` aceita mutações e restringe o universo aos fechamentos gravados. Reutilizar o cálculo somente leitura e a comparação das três colunas, com `propagar_falha=True` e `lavrar_dias_pagos=False`. `app/ponto/services/diff_frota.py:7-12,21-22,61-88`, `app/ponto/services/fechamento.py:648-676`.

A execução futura pode usar duas cópias montadas para leitura conforme `bin/sonda_leitura.sh:229-240`, com usuário leitor previamente provisionado e transação `READ ONLY`, conforme `bin/sombra.sh:244-260`. A sonda e os números da candidata atual continuam [nao verificado]. Nenhuma execução Django ou alteração de arquivo foi realizada.

## 19/12 02:00 · sessao c649395034ad · - · - · origem=Ronald (tmux)

**B3 permanece pendente de medida financeira.**

- O anexo x_9 comprova a ausência do quarto N9 nas geometrias medidas, inclusive pelas pontas do dia inteiro. A cobertura é de 92.365 dias-colaborador pelo pareador, mas há 10.019 dias sem fatia julgada pelo motor. A equivalência declarada alcança n1i, e a recontagem da n1k está [nao verificado]. `x_9_prova_sem_produtor.md:1-6`.
- Os outros três N9 continuam alcançáveis pelas configurações admitidas em produção. Falta medir ativação, vigência, ponta de saída, piso, extra declarada, previsto e decisão viva no dia financeiro. `app/colaboradores/models.py:58-75,101-120`, `app/ponto/motor_calculo_v2.py:1509-1592,1825-1948,3147-3162`.
- O residual diário deve ser `HE50 + HE100 − HE100_feriado` quando inexiste autorização vigente daquele dia. A autorização é por dia e `minutos_na_decisao` é fotografia, não limite. `app/ponto/models.py:1322-1358`, `app/ponto/services/gestao_he.py:69-108`.
- Calcular pela autoridade real, `autoridade_do_periodo(colab, ini, fim, competencia=(2026, mes))`, usando `periodos_do_resultado(resultado, ft=False)` para HE paga e `resultado.dia_da_jornada[id(p)]`. As folgas promovidas a feriado acrescentam valores iguais a HE100 e HE100_feriado, cancelando-se no residual. `app/ponto/services/espelho.py:1029-1254`, `app/ponto/calculador/nucleo.py:367`, `app/ponto/services/fechamento.py:1217-1238`.
- Somar somente os aumentos positivos do residual por colaborador e dia, sem compensá-los por reduções em outros dias. O limite de pouso é zero, conforme `x_6_aval_1320.txt:3`. [nao verificado]
- O DIFF mensal atual parte do gravado, omite colaboradores sem `FechamentoMensal` e agrega por colaborador e rubrica. Precisa ser acompanhado da medida diária e da cobertura real das fatias. `app/ponto/services/diff_frota.py:61-88,101-119`, `app/ponto/services/fechamento.py:438-444`.

Nenhum arquivo foi alterado e nenhuma sonda foi executada.

## 19/12 02:00 · sessao 68b08f86b82f · - · - · origem=Ronald (tmux)

**B1.** A herança de 241 minutos do caso 09:01 já ocorre na main perante a entrada aberta. A candidata fecha o período e passa a calcular minutos no dia financeiro anteriormente herdado. A decisão continua indexada pelo dia D+1 do pareador. `app/ponto/adaptador_motor.py:71-81`, `app/ponto/motor_calculo_v2.py:1039-1054,1719,1837,2663-2693,3044-3049`.

A variante do predecessor pendente cria uma regressão de pertença: a main tem `_prev_fim=None`; a candidata materializa a saída anterior e habilita a herança de 180 minutos. Há caminho de produção sem ata. `app/ponto/turnos.py:1458-1480,1527-1547`, `app/ponto/motor_calculo_v2.py:551-579,619-624,659-686,2707`.

Nenhum dos 18 pares modificados apresenta vão comprovado de até seis horas no raspado. O único caso mostrado é 879, com 180 minutos, preservado pelo D1. `x_8_medida_19_pares.txt`, `app/ponto/turnos.py:1458-1466`. A ausência de outras ocorrências na candidata atual está [nao verificado].

**B2.** A perda é regressão criada pela obra. A cura mínima consiste em ampliar a carga superior do segmento em `_turnos_do_colab_puro` para cobrir o envelope existente de 26 horas após a última meia-noite do segmento, conservando o filtro por `data_turno`. O histórico já carrega todas as batidas. `app/ponto/turnos.py:390,1984-2006,3201-3268`.

RED ORM com vínculo A terminando em D, B começando em D+1, E D 23:00 e S D+2 00:30, DNA 21:30–05:42, sem ata. Exigir um turno D com ambas as PKs, uma C9 de 1.530/732 minutos, nenhuma ponta perdida ou duplicada. Mutante restaura o limite D+2 00:00. O teste F atual exercita somente cópias de instâncias. `app/ponto/turnos.py:73-89,292-316,1984-2006`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:104-114`.

A perda silenciosa bloqueia independentemente da contagem da frota. `CLAUDE.md:162-167`. A ocorrência na frota e execução dos REDs estão [nao verificado].

## 19/12 01:59 · sessao 0eeb7c282d2d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: medir por causa e encaminhar cadastro ao admin | onde: app/docs/CORTES.md:724

Peneira pela L-099, pela ENTRADA-DE-OBRA e pela FOLHA-ESTRATIFICA (`app/docs/LEIS.md:124`, `CLAUDE.md:233`, `app/docs/CORTES.md:724`). As medidas históricas abaixo não comprovam integralmente a estratificação exigida. Hash da cópia [nao verificado].

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2079 | V3-ALIMENTACAO-VAZIA — ESTRUTURA | Parcial. Inclui dias bloqueados pelo motor, mas ainda recusa alimentação vazia. | [nao verificado] | [nao verificado] | [nao verificado] | Na autoridade dos dias. Peça padrão: Single Source of Truth. | MEDIR | V3 | `app/ponto/calculador/alimentacao.py:533-545`, `app/ponto/services/dia_pago.py:344-353`, `app/ponto/services/fechamento.py:1545-1555` |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA — ESTRUTURA | Não. A flag corrente é aplicada à janela histórica. | [nao verificado] | [nao verificado] | [nao verificado] | Na autoridade `isento_ponto`, pela vigência da trilha existente. Peça padrão: vigência temporal. | MEDIR | MODO-COMUM | `app/core/constants.py:13-18`, `app/ponto/services/cartorio.py:1390-1393`, `app/colaboradores/views.py:181-194` |
| 2135 | REG-EXTERNA-FATO-DE-CHAO — ESTRUTURA | Parcial. Materializa, porém a natureza institucional do ato fica implícita. A L-113 permite recalcular fora da guarda. | [nao verificado]. Em 25/11, comp. 11: 0 regularizações/itens. Estoque: 2, comps. 08/09, pela `sonda_leitura` (`BACKLOG.md:2135`). | [nao verificado] | Duas exportadas no estoque. Erro no TXT [nao verificado]. | Na porta institucional, respeitando a materialização autorizada e a guarda. Peça padrão: Policy Enforcement Point. | MEDIR | REG-EXTERNA-FATO-DE-CHAO / REGEN-EM-EXPORTADA | `app/chamados/services/regularizacao_ext.py:67-72`, `app/ponto/registro_batida.py:203-210`, `app/ponto/services/fechamento.py:613-624`, `app/docs/LEIS.md:161` |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B — ESTRUTURA | Parcial. Grade já lê recortes do motor. Permanecem fallback civil e assimetria das pontas. | [nao verificado]. Recorte da entrada antecipada: 9 na comp. 11 (`CORTES.md:726`). | 862 min nesse recorte, sonda de 17/12. Total da dívida [nao verificado]. | [nao verificado] | Na autoridade do turno e nos leitores existentes. Peça padrão: juiz único. | MEDIR | MOTOR-LE-O-TURNO / NOTURNO-NAO-APURADO | `app/ponto/services/espelho.py:746-762`, `app/ponto/motor_calculo_v2.py:1885-1898`, `:2663`, `app/core/juizes.py:367-371`, `app/docs/BACKLOG.md:2538` |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA — ESTRUTURA | Não. Recorta o período, mas o split pode ler a saída bruta. | [nao verificado] | Caso de 27/11: 0 contra 25,7 min (`BACKLOG.md:2139`). Frota/competência [nao verificado]. | [nao verificado] | Na entrada do juiz de HE noturna, usando as pontas efetivas. Peça padrão: fonte única. | MEDIR | MOTOR-LE-O-TURNO, B-SPLIT | `app/ponto/motor_calculo_v2.py:1127-1144`, `:3190-3208`, `app/ponto/calculador/alimentacao.py:118-125`, `app/docs/BACKLOG.md:2538` |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES — ESTRUTURA | Não. Apura intra dentro do par e pode ignorar a pausa gozada entre pares. RED permanece. | [nao verificado] | Caso de teste: 60 contra 0. Impacto por competência [nao verificado]. | [nao verificado] | No cálculo de intervalo da jornada. Peça padrão: autoridade única do intervalo. | MEDIR | INTERVALO | `app/ponto/motor_calculo_v2.py:3072-3092`, `app/ponto/tests/test_o280_bateria_da_lei.py:1655-1677`, `app/docs/PROMPTS.md:2956` |
| 2151 | E1-PREVISAO-24H — CADASTRO | Parcial. Valida o template, mas falta o veredito completo da previsão inválida na célula. | [nao verificado] | [nao verificado] | [nao verificado] | Sim. Validação dos marcos na entrada do TipoEscala e lista do admin. Peça padrão: validação de invariantes. | LISTA AO DP (admin) | O54 E1 | `app/escala/models.py:645-669`, `:1911-1919`, `app/docs/PROMPTS.md:2960`, `app/docs/BACKLOG.md:2151` |
| 2155 | E1-INTERMITENTE-PAR-LONGO — ESTRUTURA | O envelope de 26 h existe e está declarado. Obrigação específica de cortar em 24 h [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso de jornada longa é compatível com o corte vigente. Peça padrão: limite de duração existente. | MEDIR | E1 | `app/ponto/turnos.py:73-89`, `:390`, `:1440-1459`, `app/ponto/motor_calculo_v2.py:3868-3883`, `app/docs/CORTES.md:721` |
| 2163 | MESA-VALIDA-SEM-BATIDA — ESTRUTURA | Não. Pode devolver sucesso sem comprovar a materialização correspondente. | [nao verificado]. Três ocorrências citadas em 25/11 (`BACKLOG.md:2163`). | [nao verificado] | [nao verificado] | Na própria porta de validação/materialização. Peça padrão: máquina de estados e verificação da pós-condição. | MEDIR | ESCRITOR-UNICO-DE-CHAMADO | `app/chamados/services/validacao.py:862-886`, `:909-913`, `app/chamados/services/materializacao.py:968-994`, `app/docs/BACKLOG.md:848` |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA — ESTRUTURA | Não. O POST verifica outras condições, mas omite o predicado da oferta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na porta existente, conferindo a oferta. Peça padrão: validação de pré-condição. | MEDIR | RESOLVER-PASSA-NA-FRENTE | `app/ponto/views.py:3651-3659`, `app/ponto/services/veredito_celula.py:372-385`, `app/colaboradores/services/calendario.py:96-104`, `app/docs/BACKLOG.md:2169` |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA — ESTRUTURA | Não. A pausa do template pode absorver saída em dia cujo DNA não contém pausa. | Comp. 11: 3 colabs/3 dias, recorte de 442 colabs e 5.089 dias, S0b de 27/11 (`BACKLOG.md:2358`). Frota integral [nao verificado]. | [nao verificado] | [nao verificado] | No pareador, respeitando o DNA do dia. Peça padrão: fonte única. | MEDIR | MOTOR-LE-O-TURNO, candidata pelo escopo. Dona formal [nao verificado]. | `app/ponto/turnos.py:1217-1225`, `:1363-1382`, `app/ponto/tests/test_inventario_escala.py:424-448`, `app/docs/BACKLOG.md:2538` |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 — ESTRUTURA | ESC-12 persiste. AUS-03 já encaminhada ao DP. CMP-14 conserva cálculo semanal após desligamento. | AUS-03: 9 colabs/20 dias, sombra de 13/12 (`BACKLOG.md:2359`). ESC-12/CMP-14 integrais [nao verificado]. | ESC-12: caso de 240 min. Totais [nao verificado]. | [nao verificado] | Pareador pelo DNA, precedência folga/ausência e vigência antes do DSR. Peças padrão: fonte única e validação de vigência. | MEDIR | ESC-12: mesma candidata da 2358. AUS-03: lista DP. CMP-14: dona [nao verificado]. | `app/docs/FILA.md:19`, `:21`, `:24`, `app/escala/utils.py:1274-1284`, `app/ponto/motor_calculo_v2.py:3756-3780`, `app/folha/tests/test_inventario_competencia.py:556-581` |
| 2410 | RELAVRA-11-DOS-50 — ESTRUTURA | Parcial. Foto mensal existente. Falta a cobertura de DiaPago e a reversão demonstrada na porta desta cópia. | 47 autorizados para apply condicionado (`BACKLOG.md:2410`). Apply e afetados atuais [nao verificado]. | Abono 52.146→168.246 registrado no laudo. Delta causal atual [nao verificado]. | [nao verificado] | Na foto da própria relavratura. Peça padrão: snapshot e rollback. | MEDIR | O196 / RELAVRA-11-DOS-50 | `app/ponto/management/commands/recalcular_fechamento.py:57-72`, `:130-151`, `app/ponto/services/dia_pago.py:394-395`, `app/docs/BACKLOG.md:1647`, `app/docs/RELATO-ARQUIVO.md:45766`, `:45777` |
| 2416 | E4D-CONTRATO-ATO-FUTURO — ESTRUTURA | Parcial. Compensação temporal declarada, leitores com horizontes diferentes e criação sem PK admitida. | [nao verificado]. Zero atos futuros na sombra de 22/11 (`BACKLOG.md:2416`). | [nao verificado] | [nao verificado] | Na porta do ato, conforme a decisão sobre admitir ato futuro [nao verificado]. Peça padrão: Clock Injection. | MEDIR | E4D-PROJECAO-UM-ESCRITOR | `app/chamados/models.py:4954-4957`, `:5023-5051`, `:5227-5258`, `app/chamados/services/tarefa_do_dia.py:415`, `app/docs/BACKLOG.md:2414` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA — ESTRUTURA | Não. Invalida previsto de todas as competências do colaborador. A exportação pode voltar à grade viva. | 6 FM da comp. 10, sombra de 21/11 (`BACKLOG.md:2475`). Colabs estratificados [nao verificado]. | [nao verificado] | Alteração gravada na sombra. TXT errado [nao verificado]. | Na invalidação existente, respeitando a guarda. Peça padrão: invalidação de snapshot. | MEDIR | COMPETENCIA-PAGA-UM-JUIZ | `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:2019-2025`, `app/folha/export.py:1218-1224`, `:1266-1284`, `app/docs/LEIS.md:161` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA — ESTRUTURA | Não. Carimbo de hoje e tentativa concluída podem autorizar a porta após alteração dos insumos. | [nao verificado] | [nao verificado] | [nao verificado] | Na própria porta de exportação. Peça padrão: invalidação de cache e conferência de frescor. | MEDIR | PORTA-MEDE-A-QUE-VAI-SAIR / PORTA-DO-EXPORT-SEM-BECO | `app/folha/porta_export.py:784-822`, `:1367-1407`, `:1448-1463`, `app/docs/BACKLOG.md:2514` |
| 2536 | V2-I2-FILA — ESTRUTURA, com parcela CADASTRO | Parcial. Testemunhas da porta já leem o dia da autoridade e a dobra possui escritor comum. Split cru/efetivo e esmeril pela entrada civil persistem. Feriado em dobra do 12x36 é cadastro. | 92 colabs/184 falhas no laudo de 06–07/11 (`BACKLOG.md:2536`). Classe causal integral [nao verificado]. | Dois exemplos de divergência em outubro (`BACKLOG.md:2536`). Total [nao verificado]. | [nao verificado] | Nos leitores dos juízes existentes. Cadastro `feriado_em_dobra` ao admin. Peça padrão: juiz e escritor únicos. | MEDIR | MOTOR-LE-O-TURNO, fatia DIA/B-SPLIT | `app/folha/porta_export.py:100-108`, `:555-561`, `app/ponto/motor_calculo_v2.py:1127-1144`, `:3383-3397`, `:3646-3666`, `app/ponto/services/esmeril_espelho.py:181-188`, `app/docs/BACKLOG.md:2538` |
| 2596 | E4B-FILA-OPUS-C14 — ESTRUTURA | Parcial. A recusa contempla carga exportada/limbo, a Pauta ancora na pergunta e o backfill usa data civil. Selo admite lacuna na associação do ato. | [nao verificado] | [nao verificado] | [nao verificado] | No juiz do dia e na porta de transição existentes. Peça padrão: escritor único e transação atômica. | MEDIR | FIO-E0-V4-E4B | `app/chamados/services/disputa_emissao.py:2111-2143`, `:2299-2304`, `app/chamados/services/fecho_runtime.py:118-146`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:266-283`, `app/chamados/tests/e4b_c12_ast.py:255` |

**Mesmas causas**

- **2139 + parcela B-SPLIT da 2536:** pontas brutas contra efetivas. Dona MOTOR-LE-O-TURNO (`app/docs/BACKLOG.md:2538`).
- **2137 + parcela DIA da 2536:** pertencimento do período pela data civil em vez do dia da jornada. Dona MOTOR-LE-O-TURNO (`app/docs/BACKLOG.md:2132`, `:2538`).
- **2358 + ESC-12 da 2405:** mesma absorção da saída pela pausa do template. MOTOR-LE-O-TURNO é candidata pelo escopo do pareador. Atribuição formal [nao verificado] (`app/docs/BACKLOG.md:2405`, `:2538`).
- **2079:** mesma classe da ORACULO-RECUSA-LINHA-SO-FOLGA, dona V3 (`app/docs/BACKLOG.md:1906`).
- **2410:** a lacuna da foto de DiaPago já pertence à O196 (`app/docs/BACKLOG.md:1647`).
- **2475:** mesma invalidação sem recorte das linhas ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO e FERIADO-PREVISTO-EM-SEM-RECORTE (`app/docs/BACKLOG.md:1511`, `:2236`).

**Sondas necessárias**

Todas com filtro exclusivamente causal, universo integral, FP=0, FN=0 e repetição sem ajuste na competência anterior. Contar colaboradores distintos, dias e minutos por rubrica e competência. A comparação com o TXT deve usar a autoridade `txt_vigente_x_gravado`, conferindo os insumos vigentes quando ocorreu a exportação (`app/docs/CORTES.md:724`, `app/folha/export.py:743`). Resultado das sondas [nao verificado].

**S1 — Grade, motor, lavratura e exportação.** Uma passagem pelo `universo_da_competencia` e pelos FM gravados de todas as empresas, comps. 12/11, 11/10 e períodos históricos apontados com suas anteriores. Motor e operações de escrita exclusivamente na sombra (`app/ponto/services/fechamento.py:505`, `:648`, `app/ponto/services/espelho.py:1029`).

- **2079:** `rubricas_por_dia` vazio seguido de recusa real da porta. Contar recusas, DiaPago ausente/antigo e diferenças de rubricas (`app/ponto/calculador/alimentacao.py:533-545`, `app/ponto/services/dia_pago.py:344-353`).
- **2137 e 2536:** comparar o dia produzido pelo juiz do turno com o mapa do motor, esmeril e testemunhas. Filtrar divergência efetiva de dia, recorte L-084, dobra e rubricas. Contar também falhas de lavratura e verificar os resíduos restantes da fila (`app/ponto/motor_calculo_v2.py:987-998`, `:2663`, `app/ponto/services/esmeril_espelho.py:181-188`).
- **2139 e 2536:** pares com HE positiva e pontas efetivas diferentes das brutas, cujo split diverge. Medir HE noturna pela função real `he_noturna` (`app/ponto/motor_calculo_v2.py:430`, `:1127-1144`, `app/ponto/calculador/alimentacao.py:118-125`).
- **2141:** 12x36 com pausa gozada entre pares da mesma jornada e intra apurada inferior à pausa devida. Medir diferença de intra e dobra (`app/ponto/motor_calculo_v2.py:3072-3092`).
- **2151:** todos os tipos e células vigentes, marcos invertidos ou jornada prevista superior a 24 h. Conferir `TipoEscala.clean` e `derivar_veredito`, listar cadastro inválido e medir o efeito nas comps. 06–12 (`app/escala/models.py:645-669`, `:1782`).
- **2155:** todos os pares intermitentes, contar separadamente duração entre 24 e 26 h e pares acima do teto efetivamente admitidos. A primeira faixa tem cobertura pela escolha vigente de 26 h (`app/ponto/turnos.py:1440-1459`, `app/docs/CORTES.md:721`).
- **2358 e 2405:** ESC-12 com DNA sem pausa e saída absorvida pelo template. AUS-03 com folga transformada em ausência. CMP-14 com semana posterior ao desligamento produzindo DSR positivo (`app/ponto/turnos.py:1363-1382`, `app/escala/utils.py:1274-1284`, `app/ponto/motor_calculo_v2.py:3756-3780`).
- **2410:** executar a relavratura em transação desfeita, comparando a foto real, FM e ambas as versões de DiaPago antes e depois. Contar colaboradores/dias alterados sem cobertura da foto, diferenças de minutos e identidade do TXT, comps. 11/10 (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `app/ponto/services/dia_pago.py:394-395`).
- **2475 e 2512:** confrontar alteração causal dos insumos após snapshot/carimbo com `prontidao`, `estado_da_porta` e nova medição real. Contar FM invalidados, liberações indevidas e diferenças de rubricas, inclusive comps. 10/09 (`app/folha/export.py:1202`, `app/ponto/services/fechamento.py:2019`, `app/folha/porta_export.py:374`, `:1367`).

**S2 — Trilhas, chamados, atos e materialização.** Universo de todos os dias-colab, regularizações, perguntas e atos das competências 12/11, 11/10 e 09/08, acrescentando 08/07 e 06/05 para o estoque histórico informado. Consultas em leitura na produção. Reexecução de atos e cálculo somente na sombra.

- **2091:** confrontar a vigência reconstruível de `LogAuditoria` com `isento_ponto` atual e o resultado de `classificar_dia`. Contar mudanças de veredito/cobrança e minutos. Trilha insuficiente fica indeterminada (`app/core/models.py:285-307`, `app/ponto/supra_juiz.py:227-246`).
- **2135:** regularizações confirmadas e itens materializados, existência da Batida, natureza institucional inferida, competência entregue e guarda. Conferir Pauta e simular materialização pela porta real. Incluir o estoque lateral de 27 itens sem batida registrado em 25/11 (`app/docs/BACKLOG.md:2135`, `app/chamados/services/regularizacao_ext.py:37`, `app/ponto/janelas.py:87-104`).
- **2163 e 2170:** reconstituir o estado anterior ao ato, comparar a resposta de validar com a prova de Batida e a aceitação do Resolver com a oferta real. Contar sucessos sem aplicação, encerramentos indevidos e POSTs aceitos sem oferta (`app/chamados/services/validacao.py:705`, `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`).
- **2416 e 2596:** `DecisaoPergunta.leitura` com os horizontes reais, `tarefa_do_dia` e `reabrir_credor_de_pergunta_viva(executar=False)`. Filtrar atos futuros com divergência, data civil diferente do dia do turno, recusas e Pautas com competência divergente. Conferir também os chamadores do selo AST (`app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:1264`, `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/tests/e4b_c12_ast.py:255`).

**Total por destino**

- CURADA: 0
- AVISO: 0
- LISTA AO DP: 1 (cadastro, lista do admin)
- FATIA DA OBRA DONA: 0
- MEDIR: 17
- **Total: 18 dívidas**

O total corresponde às 18 linhas da tabela. A 2155 permanece em MEDIR pela exigência de número, embora o teto vigente esteja declarado. A AUS-03 conserva o encaminhamento já registrado ao DP (`app/docs/CORTES.md:721`, `app/docs/BACKLOG.md:2359`).

## 19/12 01:59 · sessao fcd336a7cf0d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: MEDIR por estratificação causal | onde: app/docs/CORTES.md:724

As 18 dívidas têm correspondência no BACKLOG. Nenhuma medida localizada satisfaz integralmente o critério de estratificação vigente. A classificação abaixo considera a causa da dívida, conforme `app/docs/LEIS.md:124`, e a quarta pergunta da entrada de obra, conforme `app/docs/PROMPTS.md:3906`.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | **ESTRUTURA.** Não. A condição do vínculo ainda prevalece sobre a célula editada. | [nao verificado] | [nao verificado] | [nao verificado] | Edição válida. Cabe migrar o leitor para a célula soberana. Peça padrão: fonte única. | MEDIR | O10-TROCA-DE-PLANTAO-ENTRA | `app/ponto/precedencia.py:358-383`, `app/ponto/portas/celula.py:750-758`, `app/docs/BACKLOG.md:2785` |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | **ESTRUTURA.** Não. Tipo desconhecido ainda recebe `atestado`. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, parcialmente. Validar catálogo na porta existente e aplicar a recusa nomeada já declarada. Peça padrão: conjunto fechado de valores. | MEDIR | LASTRO | `app/ponto/precedencia.py:52-79`, `app/ponto/views_tipos_ausencia.py:57-97`, `app/docs/PROMPTS.md:2126`, `app/docs/BACKLOG.md:2254` |
| 2830 | FAIXA-NO-CADASTRO | **ESTRUTURA.** Não. Cadastro continua sem faixa e o mapa permanece fixo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, pelo campo de cadastro já deliberado. Peça padrão: fonte única e escolhas fechadas. | MEDIR | LASTRO, etapa FAIXA-NO-CADASTRO | `app/ponto/models.py:567-615`, `app/ponto/precedencia.py:52-79`, `app/docs/BACKLOG.md:2830` |
| 1706 | CARIMBO-SEM-VIGENCIA | **ESTRUTURA.** Não. A impressão considera a classe do vínculo trabalhista, mas omite a vigência da escala. | [nao verificado] | [nao verificado] | [nao verificado] | Uma alteração válida de vigência pode deixar o carimbo vencido. Peça padrão: bitemporal e projeção reconstruível. | MEDIR | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 | `app/ponto/services/cartorio.py:500-514,584-587,1631-1658`, `app/escala/services/leitor_celula.py:38-63`, `app/docs/BACKLOG.md:1703` |
| 2699 | B5-F4-DONA-DO-PROTESTO | **ESTRUTURA.** Não. A impressão omite a identidade da cobertura e o backfill pode trocar a FK sem rejulgar. | [nao verificado] | [nao verificado] | [nao verificado] | A troca pode ser legítima. Cabe na porta existente. Peça padrão: escritor único e reprocessamento. | MEDIR | B5 F4 | `app/ponto/services/cartorio.py:500-514`, `app/ponto/portas/celula.py:1856-1876`, `app/docs/BACKLOG.md:2699` |
| 2844 | TIPO-ATA-12-CHAVES-B | **ESTRUTURA.** Parcial. Ainda existem chaves que guardam horas de fatos sem instante. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe no escritor da ata. Peça padrão: tipo soma e Expand-Contract, já deliberados. | MEDIR | TIPO-NA-FONTE | `app/ponto/services/cartorio.py:744-780`, `app/docs/GLOSSARIO.md:19,34`, `app/docs/BACKLOG.md:2844` |
| 2700 | GUARDA-09-TODO-ESCRITOR | **ESTRUTURA.** Parcial. `retratar_exportada` consulta a guarda. A apuração histórica de furo ainda grava por outra porta. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe aplicar a guarda existente nas portas da classe, considerando a exceção histórica declarada. Peça padrão: Policy Enforcement Point. | MEDIR | GUARDA-09-TODO-ESCRITOR | `app/ponto/services/dia_pago.py:480-490,636-647,684-719`, `app/docs/BACKLOG.md:2700` |
| 2799 | H12H06-B-FILA-OPUS | **ESTRUTURA residual.** Teto temporal e invalidação do fim já tratados. Predicado repetido permanece. Divergência efetiva [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe conferir a projeção e o escritor existente. Peça padrão: CQRS. | MEDIR | LEI-H12H06-B-A | `app/ponto/services/ausencia.py:181-232,1929-1943`, `app/ponto/services/efeito_ausencia.py:48,55`, `app/ponto/services/credito_parcial.py:30`, `app/ponto/services/fechamento.py:931`, `app/docs/BACKLOG.md:2108` |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | **ESTRUTURA.** A folha contempla horas órfãs de vínculo parcial pela regra declarada da O85. O espelho apura as fatias cobertas. A ausência do vínculo, isoladamente, é CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro insuficiente vai ao admin. A divergência entre leitores pertence à projeção. Peça padrão: fonte única. | MEDIR | TELA-MENOR-QUE-O-GRAVADO | `app/ponto/services/fechamento.py:1007-1084`, `app/ponto/services/espelho.py:1220-1226`, `app/docs/BACKLOG.md:1813` |
| 2241 | PONTA-ACHADOS-OPUS-V4 | **ESTRUTURA.** Limite atual aplicado ao evento antigo; candidato à emissão exige dia trabalhado; retorno 2 ainda existe. Concorrência exige medida. A documentação do evento não morto continua divergente. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso na alteração do limite pode resolver parte cadastral. Emissão, consumo e concorrência pertencem ao fluxo existente. Peça padrão: Timeout/Deadline Event. | MEDIR | PONTA-PEQUENA-NA-BORDA | `app/ponto/services/ponta_pequena.py:12,83-117`, `app/ponto/services/vigia_de_hora.py:23-32,88-125`, `app/ponto/management/commands/recusar_ponta_pequena.py:66-77,128-129`, `app/chamados/reconciliador.py:1545-1637` |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | **ESTRUTURA.** Reabertura continua alcançável por `on_commit`, materialização e escritor da pergunta sem consulta à K6 nesses trechos. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe nas portas existentes. Peça padrão: Policy Enforcement Point. | MEDIR | K6-SITIOS-FORA-DO-CARTORIO | `app/ponto/signals.py:289-311`, `app/chamados/services/materializacao.py:1375-1397`, `app/chamados/models.py:2672-2691`, `app/docs/PROMPTS.md:3035` |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | **ESTRUTURA.** A view consulta o colaborador sem restringi-lo a `empresas_visiveis`. O drawer apresenta a mesma lacuna. Alcance efetivo [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, validação de escopo nas próprias views. Peça padrão: Policy Enforcement Point. | MEDIR | [nome]-FERIADO-PELA-TELA | `app/ponto/views.py:3702-3736`, `app/colaboradores/views.py:3105-3111`, `app/colaboradores/queries.py:78-87`, `app/docs/BACKLOG.md:2175` |
| 1549 | O67b | **ESTRUTURA residual.** Item 6 parcialmente curado pela O156. Composição distinta do badge tem escolha declarada. Restam divergências efetivas, HE (7), atribuição de jornada (8) e rótulo do efeito do atestado (9). | [nao verificado] | [nao verificado] | [nao verificado] | Cabe nos leitores e na tradução do efeito real. Peça padrão: projeção única. | MEDIR | O67b, família E3/O65; O156 para o rodapé | `app/relatorios/pdf_espelho.py:448,467,615-620,696-706`, `app/relatorios/cartao_pela_celula.py:89-106`, `app/ponto/services/dia_decidido.py:398-407,485`, `app/docs/BACKLOG.md:1549,1605` |
| 2782 | PWA-FILA-OFFLINE-400 | **ESTRUTURA.** IndexedDB já guarda batidas offline. HTTP 400 apaga a pendência; HTTP 5xx online na v2 pode encerrar sem enfileirar. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, nas duas rotinas existentes de envio e sincronização. Peça padrão: fila durável e desfecho visível. | MEDIR | PWA-FILA-OFFLINE / PWA-SYNC-NAO-DIZ-STATUS | `app/static/pwa.js:107-125,166-175`, `app/templates/ponto/bater_ponto_v2.html:366-381`, `app/docs/BACKLOG.md:2298,2629,2782` |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | **ESTRUTURA.** Online libera sem câmera; offline pode retirar o botão que possibilita registrar a batida. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na admissibilidade das cascas existentes. Peça padrão: escritor único, conforme L-030. | MEDIR | BO-0611-05-RESTO-DA-CLASSE | `app/templates/ponto/triagem/apto.html:159-163,252-256,280`, `app/ponto/registro_batida.py:110`, `app/docs/LEIS.md:78`, `app/docs/BACKLOG.md:2691-2692` |
| 2718 | TRIAGEM-OFFLINE-FILA | **ESTRUTURA.** Sincronização omite precisão, gap e instante corrigido. O texto de selfie obrigatória persiste. Onboarding já possui alternativa de captura. Dependência alegada da foto online em `pwa.js` [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no transporte e na admissibilidade existentes. Peça padrão: fila durável e escritor único. | MEDIR | BO-0611-05-RESTO-DA-CLASSE / PWA-FILA-OFFLINE | `app/static/pwa.js:114-117,145-158`, `app/templates/ponto/triagem/apto.html:124,228-255`, `app/templates/core/onboarding.html:152-181` |
| 1930 | ATA-X-TURNO-PAUSA | **ESTRUTURA.** Alinhamento ainda pode retirar batida de marco ocupado pelo papel atribuído. A classe L-084 está deliberada. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe no leitor da resposta do juiz de turno. Cadastro divergente já tem aviso próprio. Peça padrão: fonte única. | MEDIR | ATA-X-TURNO-PAUSA | `app/escala/utils.py:599-605,645`, `app/ponto/juiz_batida.py:225`, `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/BACKLOG.md:1930` |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | **ESTRUTURA.** Restam leitores que selecionam pelo ativo de hoje. `regen_exportada` já consulta a cobertura declarada. | [nao verificado] | [nao verificado] | [nao verificado] | Validação de vigência resolve a parte CADASTRO. Os leitores remanescentes precisam consultar a juíza existente. Peça padrão: fonte única e bitemporal. | MEDIR | O137-ESCALA | `app/ponto/services/espelho.py:46,213`, `app/ponto/services/faltas_de_hoje.py:35`, `app/ponto/turnos.py:2552,2571`, `app/ponto/portas/regen_exportada.py:226-250`, `app/api/views.py:577-584,661` |

### Causas compartilhadas

| Dívidas | Causa comum | Dona |
|---|---|---|
| 2254 e 2830 | Descompasso entre catálogo de ausências e mapa de precedência. | LASTRO, com a etapa posterior FAIXA-NO-CADASTRO. `app/ponto/precedencia.py:52-79`, `app/docs/BACKLOG.md:2254,2830` |
| 1706 e 2699 | Impressão de insumos incompleta, permitindo conservar julgamento de insumo anterior. | CONTRATOS-RESTANTES para vigência; B5 F4 para identidade da cobertura. `app/ponto/services/cartorio.py:500-514,1631-1658` |
| 2700 e 1522 | Escritores fora da aplicação da K6, com escopos registrados distintos. | GUARDA-09-TODO-ESCRITOR e K6-SITIOS-FORA-DO-CARTORIO, respectivamente. `app/docs/BACKLOG.md:1522,2700` |
| 2692 e 2718 | Admissibilidade divergente entre as cascas. | BO-0611-05-RESTO-DA-CLASSE. `app/docs/BACKLOG.md:2691-2692` |
| 2782 e 2718 | Perda de informação no fluxo de transporte offline. | PWA-FILA-OFFLINE e o complemento PWA-SYNC-NAO-DIZ-STATUS. `app/static/pwa.js:114-175`, `app/docs/BACKLOG.md:2298,2629` |

A falta de vínculo, a ausência parcial sem período e a escala que não descreve a realidade pertencem à lista do admin quando classificadas como CADASTRO pelo juiz existente. As dívidas estruturais correspondentes são as divergências dos leitores ou escritores. `app/ponto/management/commands/e6_oraculo.py:53-108`, `app/ponto/supra_juiz.py:435-441`, `app/docs/LEIS.md:124`.

### Medidas anteriores aproveitáveis como histórico

- **2193.** Pré-desenho de 19/11 registrou zero células editadas na classe e dois sítios leitores. Falta comprovação pela estratificação atual. `app/docs/BACKLOG.md:2785`.
- **2266.** O caso registrado em 18/11 aponta 718 minutos em um dia órfão. O laudo de 19/10 da obra dona, com 269,57 horas em nove colaboradores, corresponde integralmente a folga trabalhada sem escala certa. `app/docs/BACKLOG.md:2263,2266,1813`.
- **1930.** Sombra de 27/10, 122 dias-colaborador e 40 colaboradores. O próprio registro invalida o DIFF de 08/11 como impacto. `app/docs/BACKLOG.md:1930`.
- **1549.** O156 registra em 18/12 smoke de 48 cartões das competências 09 e 11, com zero divergências de rodapé, além do contador histórico `cartao_x_fechamento_total` de 325/520. `app/docs/BACKLOG.md:1605`.
- **2782.** PWA-FILA-OFFLINE registra na competência 11 zero de 876 batidas PWA com atraso superior a uma hora. A obra PWA-SYNC-NAO-DIZ-STATUS encerrou em 13/12 com quatro colaboradores medidos na sombra. `app/docs/BACKLOG.md:2298,2629`.

A validade desses números para as causas específicas desta peneira permanece [nao verificado], conforme `app/docs/CORTES.md:724`.

### Sondas necessárias

**Régua comum.** Competências de 2026, janela real por empresa (`app/ponto/janelas.py:66`), universo integral do escritor (`app/ponto/services/fechamento.py:505`), filtro por atributo causal e validação contra a função real no universo inteiro, com FP=0 e FN=0, repetida na competência anterior. Contar colaboradores distintos, dias e minutos divergentes por rubrica. Para dinheiro, usar `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True)` na sombra e confrontar o TXT vigente por `competencia_entregue`, `montar_linhas_export` e `diff_de_linhas`. `app/docs/CORTES.md:724`, `app/ponto/services/fechamento.py:648-673`, `app/folha/export.py:668,802`, `app/folha/services/vigia_txt.py:120`. Atribuir divergência à causa antes de declarar exportação errada, conforme `app/docs/LEIS.md:160`.

**S1 — Uma carga da frota mensal, células, atas, vínculos, ausências e batidas**, com os seguintes filtros sobre o mesmo universo:

- **2193, 2254, 2830 — 12/11.** `fatos_do_periodo` e `faixa_de` (`app/ponto/precedencia.py:259,76`): célula editada para trabalho em feriado ainda classificada como feriado; tipos ativos e efetivamente incidentes fora do mapa de faixas. Contar tipos, dias, colaboradores e efeitos divergentes. Leitura; efeito monetário pelo recálculo na sombra, condicionado à faixa declarada.
- **1706, 2699, 2844 — 12/11; também 10/09 para vigência.** `impressao_insumos`, `julgar_colab` e `julgar_celula` (`app/ponto/services/cartorio.py:500,1006,2397`): vigência alterada após lavra, identidade de cobertura alterada com impressão igual, chave de fato sem instante válido. Contar carimbos indevidamente conservados, protestos, chaves, colaboradores e minutos. Leitura de estoque e trilha; relavra normal e forçada na sombra. Histórico insuficiente de alterações fica [nao verificado].
- **2799 — 06/05, 12/11 e competências futuras carimbadas com suas anteriores.** `recalcular_fechamento_mes` e o juiz da cobertura parcial (`app/ponto/services/fechamento.py:648`, `app/ponto/turnos.py:2673-2689`): derivação futura indevida, ausência com fim rederivado, divergência efetiva do predicado pago/parcial e universo ausente do retorno. Contar linhas futuras, colaboradores omitidos, dias e minutos. Sombra.
- **2266 — 11/10 e 12/11.** Motor do fechamento e autoridade do espelho (`app/ponto/services/fechamento.py:1045-1084`, `app/ponto/services/espelho.py:1029,1220`): batida em dia descoberto dentro de janela com vínculo parcial. Comparar minutos falados e pagos e classificar pelo dono real. Sombra.
- **1549, 1930 — 09/08, 10/09 e 12/11.** `_coletar_dados_espelho`, `_build_story`, `dia_das_batidas`, `periodos_do_dia` e `_alinhar_por_papel` (`app/relatorios/pdf_espelho.py:176,363`, `app/ponto/turnos.py:3027`, `app/ponto/juiz_batida.py:225`, `app/escala/utils.py:524,599`): divergência efetiva de mesma rubrica descontada a composição declarada; HE e batida atribuídas ao dia divergente do juiz; pausa fechada desalojada; rótulo de abono incompatível com efeito real. Contar cartões, furos espúrios, colaboradores e minutos por classe. Sombra.
- **1941 — 10/09 e 12/11.** `vinculo_do_dia` confrontado com `piso_visual`, `resumo_escala`, `faltas_de_hoje_sem_cobranca` e `proximo_tipo_de` (`app/escala/alimentacao.py:240`, `app/ponto/services/espelho.py:17,204`, `app/ponto/services/faltas_de_hoje.py:14`, `app/ponto/turnos.py:2538`): ativo de hoje diferente do vínculo válido com resposta efetivamente divergente. Contar sítios, dias, colaboradores, tipos e minutos alterados. Leitura dos leitores; motor e TXT na sombra.
- **2241 — 11/10 e 12/11.** `motivo_de_nao_decidir`, `minutos_do_dia`, `decidir_dias` e a porta `recusar_ponta_pequena` (`app/ponto/services/ponta_pequena.py:39,65,83`, `app/ponto/portas/he.py:317`): mudança do limite após emissão, folga com batida sem evento, evento não morto e falhas transitórias. Contar eventos, colaboradores, dias e minutos; leitura do estoque, consumo e concorrência na sombra.

**S2 — K6, universo integral de atos sobre competências entregues — 2700 e 1522.** Comp. 09/08 para a guarda específica; demais entregues e respectivas anteriores para reabertura. `competencia_entregue` e `empresas_com_competencia_guardada` (`app/folha/export.py:668`, `app/ponto/services/fechamento.py:1932`), confrontadas com `apurar_furo_da_exportada` e materialização (`app/ponto/services/dia_pago.py:684`, `app/chamados/services/materializacao.py:1375`). Filtrar atos posteriores à entrega que efetivamente ultrapassaram a guarda aplicável; contar atas, reaberturas, colaboradores e minutos/rubricas afetados. Leitura da trilha; portas de escrita somente na sombra.

**S3 — Escopo das views — 2195.** Comp. 11/10 e 12/11, todas as empresas, colaboradores, permissões e portas irmãs. Comparar decisões das views com `empresas_visiveis` (`app/ponto/views.py:3702`, `app/colaboradores/views.py:3105`, `app/colaboradores/queries.py:78`). Filtrar atos aceitos fora do escopo; contar acessos, colaboradores, dias alterados e eventual impacto em minutos. Leitura da trilha disponível; chamadas mutantes na sombra.

**S4 — Uma sonda das tentativas de captura e envio nas duas cascas PWA — 2782, 2692, 2718.** Comp. 11/10 e 12/11. Fluxos reais `registrarBatidaOffline`, `sincronizarBatidas`, `v2Confirmar`, `handleBatida`, `abrirCameraOffline` e porta da API (`app/static/pwa.js:107,126`, `app/templates/ponto/bater_ponto_v2.html:351`, `app/templates/ponto/triagem/apto.html:210,242`, `app/api/views.py:395,661`). Filtrar 400 descartado, 5xx sem fila, câmera falha com botão morto e metadados presentes na captura omitidos no envio. Contar tentativas, perdas, duplicatas, colaboradores e minutos pelo escritor mensal. Leitura do estoque de batidas e replay na sombra. Tentativas perdidas antes do POST ou apagadas da fila carecem de testemunha completa; incidência histórica e FP/FN zero permanecem [nao verificado]. `app/static/pwa.js:166-175`, `app/ponto/models.py:60-84`.

### Total por destino

| Destino | Dívidas |
|---|---:|
| CURADA | 0 |
| AVISO | 0 |
| LISTA AO DP | 0 |
| FATIA DA OBRA DONA | 0 |
| MEDIR | **18** |
| **Total** | **18** |

Fechamento pelo critério de `app/docs/CORTES.md:724` e pelas 18 linhas do lote entre `app/docs/BACKLOG.md:1522-2844`. Há subitens já curados ou declarados, identificados na tabela. A medida residual de cada dívida continua pendente.

## 19/12 01:57 · sessao 268a2a785e00 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: publicar a recusa L-084 e executar o RED | onde: app/ponto/motor_calculo_v2.py:1794

## 1. Caminho exato

**A hipótese se confirma. A main contém a mesma omissão**, por comparação estática com a cópia `4ea9994d6e272b6169e201bd7d62ab7453954866`. (`motor_calculo_v2.py:1791-1803`; main:1746-1758).

O caminho nas duas datas é:

1. O teste usa a família 12x36, previsto de 440 minutos e janela ativa. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:22-42,260-267`).
2. `_cadastro_nao_descreve` reconhece as duas pontas a 280 minutos dos respectivos marcos, acima do corte de 180 minutos. (`app/ponto/motor_calculo_v2.py:1791-1794,2289-2292`).
3. O primeiro ramo registra o dia em `_janela_fora_por_l084` e retorna `None`. A publicação existente no segundo ramo fica inalcançada. (`app/ponto/motor_calculo_v2.py:1799-1803,1835-1858`).
4. `_julgar_pontualidade` encontra a saída às 18:20, a 20 minutos do início da pausa e a 280 minutos da saída cadastrada. A guarda elimina `hora_prev_saida`. (`app/ponto/motor_calculo_v2.py:2515-2520`).
5. `aplicar_tolerancia` recebe `_de=-280` e `_ds=None`. O predicado L-084 falha, os descontos ficam zerados e a lista permanece vazia. (`app/ponto/motor_calculo_v2.py:2313-2353,2560,2626,3192`).

Na main, esses mesmos passos estão em `app/ponto/motor_calculo_v2.py:1746-1758,2184-2202,2223-2263,2425-2430,2470,3013`.

A obra passou a transportar o marcador L-084 ao juiz para conservar a valoração financeira. O carimbo `l084_publicada` lê `_janela_fora_por_l084`, independentemente da publicação efetiva na lista. (`app/ponto/motor_calculo_v2.py:2146,2991`; `app/ponto/juiz_batida.py:860-861`).

Execução da main [nao verificado].

## 2. Lei escrita

| Dispositivo | Texto literal relevante |
|---|---|
| L-084 | “o dia vai para **CADASTRO x REALIDADE** com o horario real ao lado do cadastrado” — `app/docs/LEIS.md:118` |
| L-040 | “uma so lista de ‘o cadastro diz uma coisa e o ponto mostra outra’” — `app/docs/LEIS.md:90` |
| L-097 | “Fora do teto (>60 min) o dia conta do marco **e** entra na lista CADASTRO x REALIDADE.” — `app/docs/LEIS.md:117` |

**Há ainda um corte específico para este caso**, posterior ao aval x_3, registrado em `app/docs/PROMPTS.md:3996`:

> INTERVALO-PERGUNTA-A-L084-1812-1145 [...] vale o resultado da main e o dia vai a CADASTRO x REALIDADE; col1023 06/11 e 12/11 iguais a main

O corte posterior da refatoração mantém expressamente os casos L-084 e col1023 no contrato da INTERVALO. (`app/docs/CORTES.md:767`).

Portanto, a publicação é uma entrega expressamente exigida pela lei e pelo aval da obra. (`app/docs/LEIS.md:118`; `app/docs/PROMPTS.md:3996`).

## 3. Dinheiro e admin

**Dinheiro.** A ausência da publicação não altera diretamente a valoração deste caso. A janela preserva as batidas e a base da HE fica `None`. (`app/ponto/motor_calculo_v2.py:1920-1922,1972-1974,2032-2037`).

| Campo | Resultado esperado nas duas datas |
|---|---:|
| Trabalhado | 500 min |
| Intrajornada indenizada | 60 min |
| HE50 | 0 min |
| Noturno | 0 min |

Os valores são cobrados por `conferir_main`, que passa antes da falha registrada no x_1. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231-267`). O cálculo financeiro efetivo de produção permanece [nao verificado].

**Admin.** A omissão deixa muda a C12:

- A lavra extrai exclusivamente os itens publicados em `resultado.dias_cadastro_x_realidade`. (`app/ponto/services/cxr_na_lista.py:78-99`).
- A tela formata essa lavra como C12. (`app/escala/services/cadastro_realidade.py:447-469`).
- C9 e C10 têm predicados próprios. As assinaturas A são agregadas por colaborador, sem identificação do dia. (`app/escala/services/cadastro_realidade.py:431-445,473-489,1141-1148`).
- `pontas_do_relato` depende de publicação existente da janela de HE. (`app/ponto/janela_he.py:343-372`).

Nenhuma dessas portas recupera obrigatoriamente o dia omitido pela L-084. A ocorrência de outra classe independente nas duas datas está [nao verificado].

Há também possível repercussão no dono da divergência, pois o oráculo utiliza a presença em CxR para distinguir CADASTRO de ESTRUTURA. (`app/ponto/management/commands/e6_oraculo.py:99-111,163-172`).

## 4. ENTRADA-DE-OBRA

**(1) Já faz?** O motor reconhece a L-084 e possui um publicador para ela, mas o primeiro ramo retorna antes de publicar. (`app/ponto/motor_calculo_v2.py:1794-1803,1835-1858`).

**(2) Quanto afeta?** Dois dias de um caso reproduzido no teste. O número de colaboradores e dias afetados na frota permanece [nao verificado]. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-267`).

### Sonda proposta, sem execução

Usa a mesma porta da lavra C12, captura todas as instâncias reais do motor e conta a diferença de conjuntos. Isso é necessário porque a autoridade devolve em `.motor` somente a última fatia. (`app/ponto/services/cxr_na_lista.py:62-99`; `app/ponto/services/espelho.py:1051,1169,1221-1256,1300`).

```python
import datetime as dt
from collections import Counter
from unittest.mock import patch

from django.conf import settings
from django.db import connection
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core import regua_cct
from ponto.janelas import janela_fechamento
from ponto.models import Batida
from ponto.services.espelho import espelho_do_colab

assert settings.SETTINGS_MODULE == "config.settings.sombra"
assert connection.schema_name == "juliani"

with connection.cursor() as cursor:
    cursor.execute("SHOW transaction_read_only")
    assert cursor.fetchone()[0] == "on"

agora = timezone.now()
hoje = timezone.localtime(agora).date()
fabrica = regua_cct.get_motor_cct
falhas = Counter()

for mes in (10, 11, 12):
    recusados = set()
    omitidos = set()
    universo = set()

    for emp in Empresa.objects.all().order_by("pk"):
        ini, fim = janela_fechamento(mes, 2026, emp)

        lo = timezone.make_aware(
            dt.datetime.combine(ini, dt.time.min)
        )
        hi = timezone.make_aware(
            dt.datetime.combine(
                fim + dt.timedelta(days=1), dt.time.min
            )
        )

        ids = set(Batida.objects.filter(
            timestamp__gte=lo,
            timestamp__lt=hi,
            colaborador__empresa_id=emp.pk,
        ).order_by().values_list("colaborador_id", flat=True))

        universo.update(ids)

        for pk in sorted(ids):
            motores = []

            def registrar(*args, **kwargs):
                motor = fabrica(*args, **kwargs)
                motores.append(motor)
                return motor

            try:
                c = Colaborador._base_manager.select_related(
                    "empresa"
                ).get(pk=pk)

                with patch.object(
                    regua_cct, "get_motor_cct",
                    side_effect=registrar,
                ):
                    r = espelho_do_colab(
                        c, hoje, ini, fim, agora=agora
                    )["resultado"]

                fora = {
                    d
                    for motor in motores
                    for d in getattr(
                        motor, "_janela_fora_por_l084", ()
                    )
                    if d is not None and ini <= d <= fim
                }

                publicados = { [nao verificado]
                    item.get("dia")
                    for item in r.dias_cadastro_x_realidade
                }

                recusados.update((pk, d) for d in fora)
                omitidos.update((pk, d) for d in fora - publicados) [nao verificado]

            except Exception as exc:
                falhas[(mes, type(exc).__name__)] += 1

        pares = {(pk, d) for pk, d in omitidos if pk in ids}

        print(mes, emp.pk,
              "colabs", len({pk for pk, d in pares}),
              "dias", len(pares))

    print(mes, "universo", len(universo))
    print(mes, "L084", len({pk for pk, d in recusados}),
          len(recusados))
    print(mes, "omitidos", len({pk for pk, d in omitidos}),
          len(omitidos))

print("falhas", dict(falhas))
assert not falhas, "Medicao incompleta"
```

Porta prevista para execução futura:

```bash
SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>
```

A porta seleciona o banco sombra e utiliza a role de leitura. (`bin/sonda_leitura.sh:42,94,226-240`). Resultado da sonda [nao verificado].

**(3) Cabe na origem?** Sim. O primeiro ramo pode reutilizar a publicação e a deduplicação existentes para a L-084. A solução pertence à entrega já aprovada, sem abertura de outra obra. (`app/ponto/motor_calculo_v2.py:1794-1803,1841-1858`; `app/docs/PROMPTS.md:3996`; `CLAUDE.md:233-237`).

## 5. Alcance do aval

**Sim, para esta publicação.**

O COMBOIO-PELA-REGRA libera o motor dentro do escopo de cada obra. O corte de 18/12 inclui literalmente a publicação das duas datas do col1023. (`app/docs/PROMPTS.md:3700,3996`).

As quatro invariantes são atendíveis:

- **(a)** Reutilizar a decisão L-084 já tomada. (`app/ponto/motor_calculo_v2.py:1794`).
- **(b)** Publicar pelo dia do juiz, `_dia_t`. (`app/ponto/motor_calculo_v2.py:1058-1059,1764`).
- **(c)** Conservar a apuração financeira cobrada pelo teste e a regra vigente da L-031. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231-266`; `app/docs/PROMPTS.md:3704,3715`).
- **(d)** DIFF na sombra e opus final continuam obrigatórios. (`app/docs/CORTES.md:767`).

A autorização abrange esta publicação. A HE por jornada permanece fora do escopo literal da INTERVALO. (`CLAUDE.md:31-32`; `app/docs/CORTES.md:713`).

## 6. DECISÃO

**(b) A obra publica o dia no motor. DECIDIDO PELA LEI L-084 e pelo corte INTERVALO-PERGUNTA-A-L084-1812-1145.** (`app/docs/LEIS.md:118`; `app/docs/PROMPTS.md:3996`).

Reutilizar o publicador do segundo ramo, com deduplicação por dia diante das chamadas repetidas da janela e da publicação pela pontualidade. (`app/ponto/motor_calculo_v2.py:1841-1858,2331-2348,2750,3968-3969`).

Substituir a asserção de `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267` por:

```python
self.assertEqual(
    [
        (x["dia"], x["delta_entrada_min"], x["delta_saida_min"])
        for x in r.dias_cadastro_x_realidade
    ],
    [(dia, -280.0, 280.0)],
)
```

**Mutante:** retirar somente a publicação da primeira recusa, conservando `_janela_fora_por_l084` e o `return None`. O mutante reproduz a lista vazia do x_1 e deve derrubar a asserção após passar por `conferir_main`. (`app/ponto/motor_calculo_v2.py:1794-1803`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:266-267`). Execução do mutante [nao verificado].

Nenhuma pergunta de lei necessária. (`CLAUDE.md:193-203`).

Leitura somente, sem alteração de arquivos. Registro dois desvios da dieta de leitura, nas janelas `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:45-186` e `app/escala/services/cadastro_realidade.py:1-140`, que excederam o limite aproximado sem justificativa prévia.

## 19/12 01:57 · sessao b9afce7b2963 · - · - · origem=Ronald (tmux)

As seis entradas são ESTRUTURA, com destino MEDIR (LEIS.md:124, CORTES.md:724).

- 2079 — V3-ALIMENTACAO-VAZIA. Correção parcial dos dias bloqueados em `ponto/calculador/alimentacao.py:533-545`, mas permanece a recusa em `ponto/services/dia_pago.py:344-353`. Mesma causa do BACKLOG:1906, dona V3.
- 2091 — MODO-COMUM-PASSE-LIVRE-PELO-DIA. Flag atual em `core/constants.py:13-18` e `ponto/services/cartorio.py:1390-1391`, apesar da trilha temporal existente em `colaboradores/views.py:181-194`. Dona MODO-COMUM.
- 2135 — REG-EXTERNA-FATO-DE-CHAO. Inferência indevida em `ponto/registro_batida.py:203-210`, embora a porta de recálculo por evento e aviso já existam (`ponto/services/fechamento.py:2210`, `:613-624`). A lei permite materializar inclusive em exportada, respeitando a guarda (LEIS.md:161). Medição histórica no BACKLOG:2135, insuficiente para concluir impacto financeiro.
- 2137 — NOTURNO-A-ACHADOS-OPUS-V10B. Grade já lê recortes do motor (`ponto/services/espelho.py:746-762`), resta fallback civil (`ponto/motor_calculo_v2.py:2663`) e assimetria (`:1885-1898`, `:1937-1948`). Donas MOTOR-LE-O-TURNO e NOTURNO-NAO-APURADO, BACKLOG:2538 e CORTES.md:726.
- 2139 — PARTIDO-HE-NOTURNA-SAIDA-BRUTA. Split com ponta bruta (`ponto/motor_calculo_v2.py:1138-1143`) apesar de recorte efetivo (`:3190-3208`). Mesma causa do B-SPLIT da 2536, dona MOTOR-LE-O-TURNO, BACKLOG:2538.
- 2141 — INTERVALO-12X36-PAUSA-ENTRE-PARES. Intra julgada dentro do par (`ponto/motor_calculo_v2.py:3072-3092`), teste de regra ainda `expectedFailure` (`ponto/tests/test_o280_bateria_da_lei.py:1665-1677`). Dona INTERVALO, BACKLOG:2141.

As sondas consolidadas e padrões existentes foram encaminhados ao agente principal.

## 19/12 01:56 · sessao 665fb4e930b9 · - · - · origem=Ronald (tmux)

Seis dívidas verificadas. Todas têm causa ESTRUTURA e destino MEDIR, pois não há medida atual que satisfaça a FOLHA-ESTRATIFICA (app/docs/LEIS.md:124, app/docs/CORTES.md:724).

- **1549** — O67b. Rodapé curado pela O156; composição do badge declarada. Restam medir divergências reais de rubricas, HE, dia da jornada e efeito visual do atestado (app/docs/BACKLOG.md:1549,1605; app/relatorios/pdf_espelho.py:448,615–620,696–706; app/ponto/services/dia_decidido.py:398–407).
- **2782** — PWA-FILA-OFFLINE-400. Perdas possíveis por descarte de HTTP 400 e ausência de enfileiramento após HTTP 5xx (app/static/pwa.js:166–175; app/templates/ponto/bater_ponto_v2.html:366–381).
- **2692** — TRIAGEM-OFFLINE-SEM-CAMERA. Admissibilidade incoerente entre online e offline; dona BO-0611-05-RESTO-DA-CLASSE (app/templates/ponto/triagem/apto.html:159–163,252–256; app/docs/BACKLOG.md:2691–2692).
- **2718** — TRIAGEM-OFFLINE-FILA. Transporte omite precisão e instante corrigido; câmera do onboarding já tem alternativa. Dependência alegada da foto online em pwa.js [nao verificado] (app/static/pwa.js:114–117,145–158; app/templates/core/onboarding.html:152–181; app/templates/ponto/triagem/apto.html:228–235).
- **1930** — ATA-X-TURNO-PAUSA. Alinhamento pode remover marco ocupado segundo papel atribuído. Laudo histórico de 40 colaboradores e 122 dias, sem estratificação válida (app/escala/utils.py:599–605; app/docs/BACKLOG.md:1930).
- **1941** — VINCULO-DE-HOJE-FORA-DO-CENSO. Os leitores do vínculo ativo sobrevivem; regen_exportada já consulta cobertura declarada. Dona O137-ESCALA (app/ponto/services/espelho.py:46,213; app/ponto/services/faltas_de_hoje.py:35; app/ponto/turnos.py:2552,2571; app/ponto/portas/regen_exportada.py:226–250; app/docs/BACKLOG.md:1587,1941).

Sondas e provas detalhadas encaminhadas à consolidação. Colaboradores, minutos e exportação errada atuais permanecem [nao verificado].

## 19/12 01:56 · sessao 4dc123bdd58e · - · - · origem=Ronald (tmux)

Seis dívidas verificadas no código, todas com destino **MEDIR**. Os quantitativos de colaboradores, minutos e exportações erradas permanecem [nao verificado], conforme o critério de estratificação em `app/docs/CORTES.md:724`.

- **2700 e 1522** — ESTRUTURA, mesma família de contorno da K6, com escopos próprios registrados em `app/docs/BACKLOG.md:2700,1522`.
- **2799** — ESTRUTURA residual. A invalidação da projeção futura e a escrita do fim já foram corrigidas em `app/ponto/services/ausencia.py:181-232,1929-1943`.
- **2266** — ESTRUTURA na divergência dos leitores. CADASTRO quando falta vínculo. Dona TELA-MENOR-QUE-O-GRAVADO, `app/docs/BACKLOG.md:1813`.
- **2241** — ESTRUTURA na temporalidade e emissão dos eventos. `app/ponto/services/ponta_pequena.py:83-117`, `app/ponto/services/vigia_de_hora.py:23-32,88-125`.
- **2195** — ESTRUTURA na aplicação da validação de escopo das views. `app/ponto/views.py:3702-3736`, `app/colaboradores/views.py:3105-3111`.

Provas, sondas agrupáveis e padrões de mercado foram encaminhados ao agente principal.

_4696 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
