# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 08:58** · publicado em **23/12/2026 08:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 08:58 · sessao 2a22c1549ad7 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/escala/models.py:370

### 1. Obrigação real

A validação recusa `comercial` em duas situações:

- Qualquer ciclo com início posterior ao fim.
- Ciclos `12x36` e `24x48`, independentemente do horário.

O modelo admite outras bases, inclusive `12x36` para ciclos 5x2/6x1. O wizard permite escolhê-las na criação sem pai. Na edição e criação sob pai, o canônico fica travado. `app/escala/models.py:158-174,370-381` · `app/templates/escala/wizard_tipo_escala.html:25-61`

### 2. Sonda

A candidata segue o mapeamento geométrico já existente: contínuo noturno → `12x36`, contínuo diurno → `comercial`, partido → `turno_partido`. `app/ponto/management/commands/diff_reclassificar_partido.py:12-18` · `app/ponto/motor_calculo_v2.py:4139-4144`

OBRIGADO significa candidata recusada com base original válida. As pessoas são as do anexo x₁ (54 tipos, 36 pessoas). A validação é o `full_clean()` usado pelo modelo. `app/escala/models.py:934-935`. Execução [nao verificado].

```python
from collections import Counter, defaultdict
from django.core.exceptions import ValidationError
from escala.models import TipoEscala
from escala.servico_jornada import (
    eh_turno_partido_do_tipo, turno_cruza_meia_noite,
)

ids = [
    189,194,198,226,259,272,292,318,328,398,401,409,413,426,
    428,440,446,467,468,473,475,479,482,495,499,500,510,513,
    514,515,522,523,524,533,534,535,536,538,539,549,552,557,
    558,563,570,571,576,579,591,592,598,600,613,614,
]
pessoas = {
    189:[81,522,819], 194:[118], 198:[129,155], 328:[857],
    398:[922,992], 401:[879], 409:[245,988], 482:[235],
    499:[256,257,266,493,1042], 500:[131], 510:[598],
    513:[648], 515:[218], 522:[382], 523:[474], 524:[491],
    536:[923], 552:[369], 558:[212], 563:[1105], 576:[297],
    591:[220,489], 592:[200], 598:[217], 614:[415,788],
}
P = "BASE_PARTIDA_DESENHO_CONTINUO"
N = "BASE_NAO_PARTIDA_DESENHO_PARTIDO"
cont = Counter()
afetados = defaultdict(set)
erros = Counter()

for pk in ids:
    sentido = N if pk in (194, 539) else P
    cols = {f"col{n:03d}" for n in pessoas.get(pk, [])}
    try:
        t = TipoEscala.objects.get(pk=pk)
        base, ciclo = t.tipo_base, t.tipo_ciclo
        hi, hf = t.hora_inicio, t.hora_fim
        partido = eh_turno_partido_do_tipo(t)
        if (base.startswith("turno_partido") != (sentido == P)
                or partido != (sentido == N)):
            raise ValueError("Divergencia com x_1")

        a, b = t.hora_inicio_intervalo, t.hora_fim_intervalo
        vao = ((b.hour*60+b.minute)-(a.hour*60+a.minute)) % 1440 \
            if a and b else "-"
        candidata = "turno_partido" if partido else (
            "12x36" if turno_cruza_meia_noite(hi, hf) else "comercial"
        )
        t.tipo_base = candidata
        try:
            t.full_clean()
        except ValidationError:
            t.tipo_base = base
            t.full_clean()
            classe = "OBRIGADO"
        else:
            classe = "EVITAVEL"
        finally:
            t.tipo_base = base

        print("TIPO", pk, classe, base, ciclo, hi or "-", hf or "-",
              vao, "pessoas", ",".join(sorted(cols)) or "-")
    except Exception as exc:
        classe = "ERRO"
        nome = type(exc).__name__
        erros[nome] += 1
        print("ERRO", nome, "tipo", pk, "contagem", erros[nome])

    for s in (sentido, "TOTAL"):
        cont[classe, s] += 1
        afetados[classe, s].update(cols)

for classe in ("OBRIGADO", "EVITAVEL", "ERRO"):
    for s in (P, N, "TOTAL"):
        print("RESUMO", classe, s, "tipos", cont[classe, s],
              "pessoas", len(afetados[classe, s]))
for nome, quantidade in sorted(erros.items()):
    print("RESUMO ERRO", nome, quantidade)
print("FIM")
```

### 3. Minutos da folha

- **Partido gravado, contínuo desenhado:** com início e fim declarados, o motor já corrige o roteamento pela geometria. `app/ponto/motor_calculo_v2.py:4111-4143`
- **Contínuo gravado, partido desenhado:** pode alterar minutos. A fábrica mantém a classe indicada pela base, mudando o tratamento das pausas e o acesso ao juiz da ata. `app/ponto/motor_calculo_v2.py:4144,835-837,3310-3311,616-629`

A base também influencia a jornada na criação e o padrão de feriado de novos vínculos. `app/escala/services/cadastro_tipo.py:285-301` · `app/escala/models.py:1041-1064`

Minutos efetivamente afetados nos 54 tipos [nao verificado].

### 4. Corte da obra

- **Abaixo de 10 pessoas**, sem dinheiro errado já exportado, lista ao DP, correção cadastral ou aviso.
- **A partir de 10**, segue o rito vigente. Aviso simples cabe quando resolve.

O corte numérico determina a redução de escopo. A escolha entre aviso e lista depende de qual saída resolve o caso. `CLAUDE.md:179-183,250-272`

## 23/12 08:57 · sessao 745bb6fcf838 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar B1 e verificador avaliar D-2 | onde: app/colaboradores/services/calendario.py:733

**B1 corrigido.** As duas leituras de justificativas compartilham o tratamento de exceção existente. `app/escala/utils.py:1323-1331`.

**RED-CERTO**

- BASE: `FAILED (failures=1)` por asserção, na falha da leitura com carga. `app/ponto/tests/test_resolver_f1a.py:112`.
- Cópia: `Ran 45 tests — OK`, incluindo o controle da justificativa aprovada. `app/ponto/tests/test_resolver_f1a.py:63-113`.
- Mutante: `FAILED (failures=1)`, pela mesma asserção. `app/ponto/tests/test_resolver_f1a.py:112`.
- Ruff: [nao verificado]. Módulo indisponível nesta máquina.

**D-2 — achado fora do arquivo autorizado.** A foto histórica de folgas passou a ser carregada antes do `try` do calendário. No caso sem vínculo ativo, mas com vínculo histórico, a leitura anteriormente ocorria dentro de `fatos_do_periodo`. Uma falha pode escapar sem o registro previsto pelo tratamento original, que já propagava a exceção. `app/colaboradores/services/calendario.py:733,753,759-763`, `app/ponto/precedencia.py:380-397`. Incidência real [nao verificado]. PAREI nesse achado conforme D-2.

LEI-AKITA: origem=app/escala/utils.py:1323, testemunha=app/ponto/turnos.py:3443, RED=app/ponto/tests/test_resolver_f1a.py:63, quem-mais-le=app/escala/utils.py:856,1104,2038, juizes novos=0, padrao=Identity Map

CASO-DE-ORIGEM: col926, comp 12/2026 → abertura abaixo de 3 s com as mesmas ofertas [nao verificado].

**Mutante M1**

Recoloca a leitura pela carga fora do tratamento. Morto por `ResolverJustificativaGradeTest.test_RED_justificativa_com_carga_tem_a_mesma_grade_inclusive_na_falha`, pela asserção da linha 112. Aplicabilidade conferida com `git apply --check`.

```diff
diff --git a/app/escala/utils.py b/app/escala/utils.py
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1320,15 +1320,17 @@ def _marcar_ausencias(colab, dias_out, ref, dias, deslocamentos=None, direcoes_d
                         _parte(a, parciais=parciais), linha[0] if linha else None)
     # Justificativa aprovada (esqueci_saida etc) ABONA o dia: limpa o furo
     # (missing/orfa) sem mudar o tipo_dia. Marco o dia como justificado.
-    try:
-        if carga is None:
+    if carga is not None:
+        just_dias = carga.justificativas_aprovadas(colab)
+    else:
+        just_dias = set()
+        try:
             from ponto.models import Justificativa
             jq = Justificativa.objects.filter(colaborador=colab, status='aprovada',
                                               data_turno__gte=ini, data_turno__lte=ref)
-        just_dias = (set(jq.values_list('data_turno', flat=True)) if carga is None
-                     else carga.justificativas_aprovadas(colab))
-    except Exception:
-        just_dias = set()
+            just_dias = set(jq.values_list('data_turno', flat=True))
+        except Exception:
+            just_dias = set()
     if not cobertura and not just_dias:
         return
     for i, dia in enumerate(dias_out):
```

Certificação pelo Code e opus verificador pendente [nao verificado].

## 23/12 08:55 · sessao 17f5f54ae580 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: verde | proximo: volta de retirada autorizada, respeitada a vaga | onde: app/docs/RELATO.md:14

## 1. Compatibilidade com a lei viva — verde [nao verificado]

- **CORTE-LU2-06-PAGA:** “CADASTRO pela tela [...] com trilha e desfazivel pela mesma tela”. A redução preserva essas exigências. `app/docs/CORTES.md:707`.
- **GUARDA-10-B:** “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. Preservar o comportamento do dia e da HE respeita expressamente esse corte. `app/docs/PROMPTS.md:2967`.
- **L-113:** “o sistema calcula o que tem”. A retirada das travas introduzidas pela marca preserva essa autorização. `app/docs/LEIS.md:160`.
- **K9:** “predicado = competencia_entregue OU holerite publicado”. R1 restitui precisamente o predicado autorizado. `app/docs/CORTES.md:551`.
- **L-001 e L-002:** “a cura vai no sitio que e a FONTE” e “TESTEMUNHA LE, NAO RECALCULA”. O recorte conserva as autoridades existentes para cada pergunta. `app/docs/LEIS.md:59-60`.

O próprio registro do aval delimita expressamente a redução: “dia e hora extra seguem como na main”. `app/docs/LEIS.md:647`.

## 2. Fidelidade do brief — verde [nao verificado]

As quatro divergências anteriores estão fechadas no texto do brief.

| Divergência | Trecho decisivo |
|---|---|
| x_5 — cartório e HE | R2: “volta a perguntar ao K6”. Restitui a composição consultada por ambos. `app/ponto/services/cartorio.py:1431`, `app/ponto/portas/he.py:397`. |
| x_5 — materialização | R3: “recusa por exportada e por holerite publicado”. Retira o veto decorrente da marca. `app/ponto/management/commands/materializar_turnos.py:37-48`. |
| x_5 — abandono | R3 restitui o arquivo inteiro. A guarda original consulta `competencia_entregue`. `app/ponto/management/commands/marcar_abandono_provisorio.py:99-104`. |
| x_6 — tarefa administrativa | R2: “tarefa_do_dia.py volta inteiro ao 9298e0799”. Preserva as ações condicionadas por `exportada`. `app/chamados/services/tarefa_do_dia.py:285-290,376-383,626-639`. |

### Consumidores do marco

- `marcos_da_competencia` mantém campos distintos para `exportada` e `paga`. Os consumidores de `empresas_exportadas_no_escopo` recebem exclusivamente `['exportada']`, cuja autoridade é K6. `app/ponto/services/fechamento.py:1902,1923-1927`.
- `materializar_turnos` apresenta o veto efetivo pelo campo `paga`. A exceção R3/R4 cobre esse consumidor. `app/ponto/management/commands/materializar_turnos.py:38-48`.
- `pre_fechamento` consome `marco` e `violacoes` para relatório e contador. A escrita da pauta antecede essa leitura. `app/folha/management/commands/pre_fechamento.py:58-77`.
- A cobrança em massa filtra os destinatários antes do envio. A escrita subsequente registra a ocorrência de cobrança. `app/chamados/views_cobrar.py:95-97,124-130`.

A lista fechada e a restituição integral dos demais arquivos eliminam, no desenho do brief, os caminhos introduzidos pela marca que originaram B1–B4. `x_3_brief.md:9,19-22`.

### Fila

- O custo excede os quatro arquivos anunciados. A ampliação quantitativa decorre da retirada das integrações anteriores. `app/docs/RELATO.md:14`, `x_3_brief.md:11`.
- Os controles por holerite precisam respeitar o alcance original de cada consumidor. A recusa automática de HE e a lavratura do retrato anterior consultam K6. `app/ponto/portas/he.py:397`, `app/ponto/services/he_pendente_lavrado.py:339-346`.
- Permanece a obrigação específica do **CORTE-RESSUSCITAR-TEM-DONO** de lista textual ao DP para perguntas ressuscitadas de competência paga. O próprio corte atribui sua construção às fatias F5/F6. A redução da K1 não quita essa obrigação. `app/docs/CORTES.md:724`, `app/docs/BACKLOG.md:2250`.

## 3. Teto e vagas — verde [nao verificado]

- **Apetite:** “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. A opção escolhida autoriza literalmente uma volta de retirada e uma leitura. `CLAUDE.md:280-281`, `app/docs/RELATO.md:14`.
- **CODEX-SO-CONSTROI-V2:** “construir; conferir aval; o verificador de volta”. O opus final continua exigível no rito de pouso. `app/docs/CORTES.md:1111-1116`.
- **PARALELO-ABRE-NO-COMBOIO:** “FABRICA e PRODUTO juntas, uma vaga cada”. A emenda posterior permite abrir Codex durante a primeira rodada de bateria de host. `app/docs/PROMPTS.md:4199`, `app/docs/CORTES.md:1411`.
- **ORDEM-VIVA:** permanece a precedência da cadeia de instrumentos quando houver passo andável. `app/docs/CORTES.md:893`. Disponibilidade efetiva da vaga [nao verificado].

**Limite da conferência:** a cópia disponível contém os predicados anteriores à K1. `app/folha/export.py:733-744`, `app/chamados/services/vigia_fio.py:853-861`. A equivalência byte a byte com os commits citados, os leitores efetivos do K10 na BASE, a execução dos REDs e a eliminação efetiva dos quatro defeitos ficam [nao verificado].

Nenhum arquivo alterado.

## 23/12 08:50 · sessao b9c7181bd013 · O121 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | fila 2 | proximo: preservar tratamento de excecao e medir frota | onde: app/escala/utils.py:1323

1. **Sem carga — conferido.** O escritor, flip humano, cartório, espelho, PDF e flip automático conservam seus caminhos anteriores. `app/ponto/services/veredito_celula.py:548`, `app/ponto/services/flip_batida.py:31`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/espelho.py:512`, `app/relatorios/pdf_espelho.py:280`, `app/ponto/services/flip_auto.py:312`. Só o calendário ativa `_ensaio`. Os demais construtores usam o argumento padrão, inclusive app, D4, suprajuiz, painel, furos, cadastro, previsto, fábrica, tarefa e carga da vida. `app/ponto/turnos.py:3327`, `app/colaboradores/services/calendario.py:442`, `app/chamados/services/tarefa_do_dia.py:566`, `app/chamados/services/carga_pergunta_viva.py:82`.

2. **Com carga — B1 bloqueia.**
   - Vínculos e geradoras conservam vigência, precedência e ordenação. A unicidade de `(colaborador, data_inicio)` elimina empate nessa ordenação. `app/ponto/turnos.py:3400-3417`, `app/escala/alimentacao.py:145-158`, `app/escala/models.py:1150-1151`.
   - Células, DNA e reserva de 60 dias conservam os recortes. Foto de folgas inclui a véspera e meses inteiros. Folgas lançadas mantêm o carregador da pessoa, ordenado por PK. Cobertura mantém `para='folha'`, recorte inclusivo e catálogo fresco. `app/ponto/turnos.py:3337-3348,3419-3441`, `app/escala/utils.py:1308-1315,1574-1576,1630-1637`.
   - **Regressão:** falha na consulta de justificativas antes resultava em conjunto vazio. Com carga, a exceção propaga até a abertura do calendário. Incidência real [nao verificado]. Bloqueia pela mudança de comportamento introduzida nesta volta. `app/escala/utils.py:1323-1333`, `app/ponto/turnos.py:3443-3449`, `CLAUDE.md:167-171`.

3. **Mistura — nenhum vazamento identificado.** Cada recorte cria um dicionário, a célula ensaiada recebe cópia e ata própria, a foto usa `frozenset` e os overlays modificam as linhas da grade. Os ecos são reinicializados em cada julgamento. `app/ponto/turnos.py:3386,365`, `app/escala/utils.py:1247-1257,1340-1390,2075-2093`, `app/escala/alimentacao.py:104`.

4. **Instante — preservado.** Histórico apurável integral no ensaio, substituição em `[D,D+2)`, corte inclusivo na apresentação e retratada excluída da apuração. `app/colaboradores/services/calendario.py:439-446`, `app/ponto/services/veredito_celula.py:403-410`, `app/escala/utils.py:1466-1481`.

5. **Custo — F1, fila de medida.** A janela histórica é carregada mesmo sem candidato. Cada `celulas_de` percorre o mapa inteiro em memória. Pode pesar para vínculos antigos apesar da redução de SQL. Custo de col278, quantidade efetiva de grades e economia líquida [nao verificado]. `app/ponto/turnos.py:3336-3355,3386`, `app/colaboradores/services/calendario.py:442,191-195`.

6. **L-111 — conferido.** `fatos_do_periodo` conserva seu carregador interno. A grade usa o mesmo carregador pela carga. As duas fotos e as duas leituras de folgas lançadas são constantes no percurso testado. M7 e M8 demonstram crescimento quando se retira o reúso. `app/ponto/precedencia.py:333-353`, `app/ponto/turnos.py:3419-3430`, `app/ponto/services/espelho.py:396,1128`, `x_5_placar.txt:9-10`.

7. **Testes — F2, fila de qualidade.** Há provas de comportamento e de forma. M2 produz três `KeyError` por deficiência dos dublês, mas também falha corretamente pela perda da batida posterior. M10 verifica assinatura. As duas telas comparam o contexto por igualdade Python, na própria cópia, retirando somente a carga do simulador. A igualdade contra a base e dos atributos transitórios permanece [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:890,949`, `app/core/tests/test_selo_performance.py:529-582`, `x_5_placar.txt:4,12,51-63`.

8. **Dinheiro — nenhum novo caminho de gravação identificado.** O ensaio permanece em memória e o POST reconfere sob trava. O teste da virada compara Batida, CelulaDia, FechamentoMensal e DiaPago antes e depois da recusa. `app/ponto/services/veredito_celula.py:466-470,514-617`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:118-122,789-795`.

9. **Pouso.** Sanar B1. Controle de 408 testes verde conforme `x_5_placar.txt:1`. Suite integral, paridade base–cópia na sombra e cumprimento do teto de 3 segundos [nao verificado]. Esses portões seguem obrigatórios. `CLAUDE.md:167-179`. [nao verificado]

Revisão exclusivamente de leitura. Nenhum arquivo alterado.

## 23/12 08:49 · sessao eebc11b5795d · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, suite, mutantes e sombra, seguido do opus verificador | onde: app/chamados/services/disputa_emissao.py:258

## Entrega

- Releitura única da ocupação quando há mais de um chamado compatível. A segunda leitura reutiliza a mesma consulta. `app/chamados/services/disputa_emissao.py:248–261`
- Reconstrução dos candidatos na ordem original, reutilizando os dias já perguntados. O desempate recebe os candidatos finais. `app/chamados/services/disputa_emissao.py:212–268`
- Tetos de duas, uma e zero consultas de ocupação cobertos pelos selos. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:90,180,199`

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:258, testemunha=app/chamados/juizes.py:90 e :2443, RED=app/chamados/tests/test_selo_mapa_motivos_do_dia.py:108 e :128, quem-mais-le=app/chamados/reconciliador.py:2022 e app/chamados/services/disputa_emissao.py:461 e :463, juizes novos=0, padrao=Identity Map

## REDs

Escritos antes da alteração do derivador, com datas fixas e chamada ao juiz real.

| Caso | Asserção | Falha esperada na BASE |
|---|---|---|
| R1 — segundo ocupado durante a leitura | `(None, None)` | `(segundo, dia)` |
| R2 — segundo liberado durante a leitura | `(segundo, dia)` | `(None, None)` |
| Mesmo dia, primeiro livre e segundo ocupado | `(primeiro, dia)` | Verde | [nao verificado]

Respectivamente, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:126,149,153–161`. Execução na BASE [nao verificado].

R2 também exige uma única chamada ao juiz de dia para cada chamado. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:150`

## Mutantes

Os onze patches passaram individualmente por `git apply --check` e análise sintática. A morte pela suíte permanece [nao verificado]. Cada patch parte da cópia corrigida. [nao verificado]

### M1 — Voltar ao `exists()` por candidato

Selo que deve matar — `test_MORDE_oito_chamados_duas_consultas_de_ocupacao`, asserção do teto de duas consultas em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:90`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -200,25 +200,9 @@
         or ctx.get('data')
     cands = []
-    vivos = {
-        ch.pk: ch for ch in ChamadoColaborador.objects.filter(
-            colaborador=disputa.colaborador,
-            status_local__in=VIVOS,
-        ).exclude(categoria='disputa_supervisao')
-    }
-    ocupados = None
-    compativeis = []
-    dias = {}
-
-    def considerar(ch):
-        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
-        if ch.pk not in dias:
-            _dia_ch = dia_do_fato(ch)
-            dias[ch.pk] = _dia_ch.isoformat() if _dia_ch else None
-        dt_ch = dias[ch.pk]
-        if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
-            return
-        cands.append((ch, dt_ch))
-
-    for ch in vivos.values():
+    vivos = ChamadoColaborador.objects.filter(
+        colaborador=disputa.colaborador,
+        status_local__in=VIVOS,
+    ).exclude(categoria='disputa_supervisao')
+    for ch in vivos:
         cat = (ch.categoria or '').lower().strip()
         sub = (ch.subcategoria or '').lower().strip()
@@ -244,25 +228,14 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
-        # So na primeira passagem que casa com o motivo, usando os IDs ja
-        # carregados. A ocupacao e local a esta derivacao.
-        compativeis.append(ch)
-        if ocupados is None:
-            consulta_ocupacao = PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True)
-            ocupados = set(consulta_ocupacao)
-        if ch.pk in ocupados:
+        if PerguntaDisputa.objects.filter(
+                chamado_destino=ch, motivo=motivo,
+                materializada_em__isnull=True).exists():
             continue
-        considerar(ch)
-    if len(compativeis) > 1:
-        # A emissao pode ocupar ou liberar outro chamado durante a leitura dos
-        # dias. Reexecute a consulta uma vez (.all() descarta o cache do QS).
-        ocupados_agora = set(consulta_ocupacao.all())
-        if ocupados_agora != ocupados:
-            cands.clear()
-            for ch in compativeis:
-                if ch.pk not in ocupados_agora:
-                    considerar(ch)
+        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
+        _dia_ch = dia_do_fato(ch)
+        dt_ch = _dia_ch.isoformat() if _dia_ch else None
+        if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
+            continue
+        cands.append((ch, dt_ch))
     if len(cands) > 1:
         cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
```

### M2 — Retirar o filtro de motivo

Selo que deve matar — `test_MORDE_pendente_de_OUTRO_motivo_nao_tranca_a_porta`, asserção do destino em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:234`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -249,5 +249,5 @@
         if ocupados is None:
             consulta_ocupacao = PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
+                chamado_destino_id__in=vivos.keys(),
                 materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True)
```

### M3 — Retirar o filtro de carimbo nulo

Selo que deve matar — `test_MORDE_pendente_MATERIALIZADA_do_mesmo_motivo_nao_barra`, asserção do destino em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:258`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -250,5 +250,4 @@
             consulta_ocupacao = PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True)
             ocupados = set(consulta_ocupacao)
```

### M4 — Filtrar também pela disputa

Selo que deve matar — `test_MORDE_pendente_do_MESMO_motivo_SEGUE_barrando`, `assertIsNone` em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:245`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -250,5 +250,5 @@
             consulta_ocupacao = PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
+                materializada_em__isnull=True, disputa=disputa,
             ).order_by().values_list('chamado_destino_id', flat=True)
             ocupados = set(consulta_ocupacao)
```

### M5 — Ler a ocupação antes do motivo

Selo que deve matar — `test_MORDE_batida_espuria_NAO_responde_por_orfao_14h`, asserção de zero consultas em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:199`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -206,5 +206,9 @@
         ).exclude(categoria='disputa_supervisao')
     }
-    ocupados = None
+    consulta_ocupacao = PerguntaDisputa.objects.filter(
+        chamado_destino_id__in=vivos.keys(), motivo=motivo,
+        materializada_em__isnull=True,
+    ).order_by().values_list('chamado_destino_id', flat=True)
+    ocupados = set(consulta_ocupacao)
     compativeis = []
     dias = {}
@@ -247,10 +251,4 @@
         # carregados. A ocupacao e local a esta derivacao.
         compativeis.append(ch)
-        if ocupados is None:
-            consulta_ocupacao = PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True)
-            ocupados = set(consulta_ocupacao)
         if ch.pk in ocupados:
             continue
```

### M6 — Perguntar o dia antes da ocupação

Selo que deve matar — `test_MORDE_dia_so_depois_do_motivo_e_da_ocupacao`, `assert_not_called` em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:304`.

O selo agora envolve o juiz real na primeira derivação, para que o mutante falhe pela asserção. Na segunda derivação continua exigindo a propagação da exceção. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:300–312`

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -247,4 +247,6 @@
         # carregados. A ocupacao e local a esta derivacao.
         compativeis.append(ch)
+        _dia_ch = dia_do_fato(ch)
+        dias[ch.pk] = _dia_ch.isoformat() if _dia_ch else None
         if ocupados is None:
             consulta_ocupacao = PerguntaDisputa.objects.filter(
```

### M7 — Escolher o primeiro candidato

Selo que deve matar — `test_MORDE_sem_turno_aberto_segue_None`, `assertIsNone` em `app/chamados/tests/test_selo_desempate_destino.py:116`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -266,5 +266,5 @@
                     considerar(ch)
     if len(cands) > 1:
-        cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
+        cands = cands[:1]
     if len(cands) != 1:
         if len(cands) > 1:
```

### M8 — Tirar a releitura

Selos que devem matar — R1 e R2, asserções dos pares em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:126,149`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -256,13 +256,4 @@
             continue
         considerar(ch)
-    if len(compativeis) > 1:
-        # A emissao pode ocupar ou liberar outro chamado durante a leitura dos
-        # dias. Reexecute a consulta uma vez (.all() descarta o cache do QS).
-        ocupados_agora = set(consulta_ocupacao.all())
-        if ocupados_agora != ocupados:
-            cands.clear()
-            for ch in compativeis:
-                if ch.pk not in ocupados_agora:
-                    considerar(ch)
     if len(cands) > 1:
         cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
```

### M9 — Reler sem refazer os candidatos

Selos que devem matar — R1 e R2, asserções dos pares em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:126,149`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -259,10 +259,5 @@
         # A emissao pode ocupar ou liberar outro chamado durante a leitura dos
         # dias. Reexecute a consulta uma vez (.all() descarta o cache do QS).
-        ocupados_agora = set(consulta_ocupacao.all())
-        if ocupados_agora != ocupados:
-            cands.clear()
-            for ch in compativeis:
-                if ch.pk not in ocupados_agora:
-                    considerar(ch)
+        set(consulta_ocupacao.all())
     if len(cands) > 1:
         cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
```

### M10 — Retirar os ocupados sem recuperar os liberados

Selo que deve matar — R2, asserção do par `(segundo, dia)` em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:149`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -261,8 +261,5 @@
         ocupados_agora = set(consulta_ocupacao.all())
         if ocupados_agora != ocupados:
-            cands.clear()
-            for ch in compativeis:
-                if ch.pk not in ocupados_agora:
-                    considerar(ch)
+            cands[:] = [(ch, dt_ch) for ch, dt_ch in cands if ch.pk not in ocupados_agora]
     if len(cands) > 1:
         cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
```

### M11 — Reler com um único chamado compatível

Selo que deve matar — `test_MORDE_chamado_de_turno_responde_pelo_intervalo_do_mesmo_dia`, asserção de exatamente uma consulta em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -256,5 +256,5 @@
             continue
         considerar(ch)
-    if len(compativeis) > 1:
+    if compativeis:
         # A emissao pode ocupar ou liberar outro chamado durante a leitura dos
         # dias. Reexecute a consulta uma vez (.all() descarta o cache do QS).
```

## Estado do PRONTO

- Sintaxe Python e `git diff --check` conferidos nos dois arquivos autorizados.
- Pelo dado fornecido, com ocupação estável, o custo adicional máximo previsto é de 810 consultas, preservando uma economia de 7.173 consultas. A economia efetiva na sombra e a identidade dos resultados estão [nao verificado].
- RED executado, suíte verde, morte dos onze mutantes, volta e verificador com bloqueia 0 [nao verificado]. [nao verificado]

A construção está entregue para certificação pelo Code e pelo opus verificador.

## 23/12 08:49 · sessao 3e50cf383c26 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver brief por divergencia de escopo | onde: app/chamados/services/tarefa_do_dia.py:635

## 1. Aval perante a lei viva — verde [nao verificado]

- **CORTE-LU2-06-PAGA:** “o sistema passa a trata-la como paga”. A opção (a) preserva cadastro pela tela, trilha e desfazimento. O sentido de paga foi delimitado pelo novo aval. `app/docs/CORTES.md:706`, `app/docs/RELATO.md:14`.
- **GUARDA-10-B:** “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. A retirada das travas introduzidas pela marca respeita esse corte. `app/docs/PROMPTS.md:2967`.
- **L-113:** “o sistema calcula o que tem”. A redução respeita a autorização de recalcular. `app/docs/LEIS.md:160`.
- **K9:** “predicado = competencia_entregue OU holerite publicado”. R1 restabelece precisamente o predicado autorizado. `app/docs/CORTES.md:551`.
- **L-001 e L-002:** “a cura vai no sitio que e a FONTE” e “testemunha le, nao recalcula”. A redução respeita ambas ao preservar as autoridades existentes para cada pergunta. `app/docs/LEIS.md:59-60`.

Nenhuma contradição do aval com as leis lidas foi identificada.

## 2. Fidelidade do brief — vermelho

**As três divergências do x_5 estão fechadas no texto novo.**

| Divergência anterior | Decisão que a fecha |
|---|---|
| Cartório e HE pela composição compartilhada | R2 determina “volta a perguntar ao K6”. O cartório e a porta de HE herdam essa resposta. `app/ponto/services/cartorio.py:1431`, `app/ponto/portas/he.py:397`. |
| Veto na materialização de turnos | R3 preserva as recusas por exportação e holerite publicado. R4 exige conferir consumidores do marco. `app/ponto/management/commands/materializar_turnos.py:37-48`. |
| Abandono provisório | R3 determina a restituição do código anterior, cuja guarda consulta `competencia_entregue`. `app/ponto/management/commands/marcar_abandono_provisorio.py:99-104`. |

**Sobrou uma divergência em `tarefa_do_dia.py`.** O x_3 autoriza esse leitor como cobrança e R5 conserva a cobrança existente. O contrato anterior inclui expressamente a leitura de competência desse serviço. `x_3_brief.md:9,23`, `x_4_contrato_k1.md:29`.

O caminho identificado na cópia é:

- `_ler_exportadas` consulta K6 e alimenta `_exportadas`. `app/chamados/services/tarefa_do_dia.py:626-639,678-681`.
- `expor_admin` executa literalmente `if exportada or not p.viva_c6: return`. `app/chamados/services/tarefa_do_dia.py:285-290`.
- A mesma resposta condiciona a oferta de `VALIDAR, ADMIN` para célula com fato em ausência. `app/chamados/services/tarefa_do_dia.py:376-383`.

Conservar K10 nesse caminho permite à marca suprimir ações administrativas sobre o dia, contrariando “dia e hora extra seguem como hoje”. `app/docs/RELATO.md:14`. A substituição efetiva de K6 por K10 na BASE citada pelo brief está [nao verificado].

### Fila

- Os 16 arquivos enumerados, além dos testes, excedem a estimativa de quatro arquivos. A diferença de quantidade, isoladamente, não amplia a regra funcional. `x_3_brief.md:11`, `app/docs/RELATO.md:14`.
- O texto dos CONTROLES generaliza a proteção por holerite. A recusa automática de HE e a lavratura do retrato anterior consultam K6. A expressão “como na main” é a delimitação correta desses controles. `app/ponto/portas/he.py:397-410`, `app/ponto/services/he_pendente_lavrado.py:339-346`.

## 3. Teto e vagas — verde [nao verificado]

- **Teto:** “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. A resposta literal autoriza uma última volta de retirada e uma leitura. `CLAUDE.md:277-283`, `app/docs/RELATO.md:14`.
- **Papéis:** “construir; conferir aval; o verificador de volta” pertencem ao Codex. O opus final permanece exigível pelo rito de pouso. `app/docs/CORTES.md:1110-1116`.
- **Vagas:** permanece a precedência da cadeia de instrumentos e a distribuição entre fábrica e produto, observada a emenda posterior sobre baterias de host. `app/docs/CORTES.md:891-892,1408-1411`, `app/docs/PROMPTS.md:4199`. Disponibilidade efetiva de vaga [nao verificado].

**Limite:** a cópia disponível apresenta os predicados anteriores à K1 em `app/folha/export.py:733-742` e `app/chamados/services/vigia_fio.py:853-861`. Equivalência com os commits citados, execução dos testes e eliminação efetiva dos quatro defeitos [nao verificado].

Nenhum arquivo alterado. Houve sobreposição pontual de janelas na leitura.

## 23/12 08:47 · sessao 97a08c016618 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/docs/BACKLOG.md:3003

Conteúdo para `r.md`. As contagens atuais e a execução dos dois roteiros na sombra estão [nao verificado].

## 1. Cadastro

A sonda usa o juiz do piso, a projeção da lista do DP, o juiz do desenho e a porta real de aceite da folga. Interrompe o aceite antes da gravação. `app/escala/models.py:355-359,830-835,936` · `app/relatorios/pendencias.py:138` · `app/escala/servico_jornada.py:159` · `app/chamados/services/limbo_folgas.py:66-87`

```python
import logging
import signal
from collections import Counter, defaultdict
from unittest.mock import patch

from django.db.models import Model, Q
from django.core.exceptions import ValidationError
from django.utils import timezone

from escala.models import TipoEscala, EscalaColaborador
from escala.alimentacao import q_vinculo_cobre_a_data
from escala.servico_jornada import eh_turno_partido_do_tipo
from relatorios.pendencias import _intervalos_a_conferir
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import COBRANCA
from chamados.services.limbo_folgas import aceitar_sugestao
from ponto.models import Justificativa

logging.disable(logging.CRITICAL)


class Prazo(BaseException):
    pass


class FimAntesDeGravar(BaseException):
    pass


def alarme(*args):
    raise Prazo()


tipos = {}
vinculos = defaultdict(list)
violacoes = {}
categorias = defaultdict(set)
pedidos = Counter()
solicitantes = defaultdict(set)

erros = Counter()
total = {}
respondidos = Counter()

classes = (
    "PISO", "DIA_REAL", "SO_ENVELOPE", "ESCALAR_INDETERMINADO",
    "PISO_15", "PISO_60", "PISO15_OMITIDO_INTEIRO",
    "PISO15_OMITIDO_PARCIAL", "INDENIZAVEL",
    "COPIA_CANDIDATA", "ORIGEM_CANDIDATA", "SEM_EMPRESA",
    "BASE_PARTIDA_DESENHO_CONTINUO",
    "BASE_NAO_PARTIDA_DESENHO_PARTIDO",
    "ACEITE_FOLGA_RECUSA_PISO",
    "ACEITE_FOLGA_OUTRA_RECUSA",
    "ACEITE_FOLGA_PASSA_VALIDACAO",
    "TROCA_ACEITE",
    "PEDIDO_ASSOCIADO_SEM_PROVA",
)

for classe in classes:
    categorias[classe] = set()


def col(cid):
    return f"col{cid:03d}"


def pessoas(tid):
    return sorted({cid for cid, _ in vinculos[tid]})


def erro(etapa, exc, tid=None, cid=None):
    nome = type(exc).__name__
    erros[etapa, nome] += 1
    print("ERRO", nome, "contagem=1", "etapa", etapa,
          "tipo", tid if tid is not None else "-",
          col(cid) if cid is not None else "-")


def emitir(classe, tid, *dados):
    categorias[classe].add(tid)
    print(classe, "tipo", tid,
          "vinculos", len(vinculos[tid]),
          "pessoas", ",".join(map(col, pessoas(tid))) or "-",
          *dados)


def emitir_pedido(classe, tid, cid):
    pedidos[classe] += 1
    solicitantes[classe].add(cid)
    emitir(classe, tid, "solicitante", col(cid))


def classe_da_recusa(tipo, ocorrencias):
    # models.py:676-703,713-720,758-835
    if tipo.tipo_ciclo != TipoEscala.CICLO_PERSONALIZADO:
        return "DIA_REAL"

    if any(dia is not None for dia, _, _ in ocorrencias):
        return "DIA_REAL"

    dias = list(tipo._horarios_para_validar())
    bruto = tipo._jornada_bruta_cadastro(
        tipo.hora_inicio, tipo.hora_fim
    )

    if dias and bruto not in {jornada for _, jornada, _ in dias}:
        return "SO_ENVELOPE"

    return "ESCALAR_INDETERMINADO"


def testar_aceite(chamado):
    # limbo_folgas.py:66-87; cadastro_tipo.py:143-309.
    # models.py:355-359,595-607,897-936.
    # O save real valida e encontra a sentinela no super().save().
    juiz = TipoEscala._validar_intervalo_piso_legal
    recusou_piso = False

    def observar_piso(self, *args, **kwargs):
        nonlocal recusou_piso
        try:
            return juiz(self, *args, **kwargs)
        except ValidationError:
            recusou_piso = True
            raise

    def interromper(*args, **kwargs):
        raise FimAntesDeGravar()

    with patch.object(Model, "save", interromper), \
         patch.object(TipoEscala, "_validar_intervalo_piso_legal",
                      observar_piso):
        try:
            aceitou, _ = aceitar_sugestao(chamado, None)
        except FimAntesDeGravar:
            return "ACEITE_FOLGA_PASSA_VALIDACAO"

    if aceitou:
        raise RuntimeError()

    return ("ACEITE_FOLGA_RECUSA_PISO" if recusou_piso
            else "ACEITE_FOLGA_OUTRA_RECUSA")


def medir():
    # Universo de vigência: escala/alimentacao.py:227-238.
    hoje = timezone.localdate()
    tipos.update({
        t.pk: t for t in TipoEscala.objects.order_by("pk")
    })

    for tid, cid, empresa in (
        EscalaColaborador.objects
        .filter(q_vinculo_cobre_a_data(hoje))
        .values_list("tipo_escala_id", "colaborador_id",
                     "colaborador__empresa_id")
    ):
        vinculos[tid].append((cid, empresa))

    for etapa in ("PISO", "CLASSE", "LISTA_DP", "AVISO", "COPIAS"):
        total[etapa] = len(tipos)

    # Itens 2, 4, 5 e 7.
    for tid, t in tipos.items():
        try:
            vs = list(t.violacoes_intervalo_piso_legal())
            violacoes[tid] = vs
            if vs:
                emitir("PISO", tid, vs)
                for piso in sorted({p for _, _, p in vs}):
                    emitir(f"PISO_{piso}", tid)
            respondidos["PISO"] += 1
        except Exception as exc:
            erro("PISO", exc, tid)

        if tid in violacoes:
            try:
                if violacoes[tid]:
                    emitir(classe_da_recusa(t, violacoes[tid]), tid)
                respondidos["CLASSE"] += 1
            except Exception as exc:
                erro("CLASSE", exc, tid)

            try:
                # relatorios/pendencias.py:138-148
                lista = _intervalos_a_conferir(t)
                if any(p == 15 for _, _, p in violacoes[tid]):
                    emitir(
                        "PISO15_OMITIDO_PARCIAL" if lista
                        else "PISO15_OMITIDO_INTEIRO",
                        tid
                    )
                respondidos["LISTA_DP"] += 1
            except Exception as exc:
                erro("LISTA_DP", exc, tid)

        if t.intervalo_indenizavel:
            emitir("INDENIZAVEL", tid)

        try:
            # x_3: escala/servico_jornada.py:159-164.
            partido = eh_turno_partido_do_tipo(t)
            base_partida = (
                t.tipo_base == TipoEscala.TIPO_BASE_TURNO_PARTIDO
            )
            if base_partida and not partido:
                emitir("BASE_PARTIDA_DESENHO_CONTINUO", tid)
            elif partido and not base_partida:
                emitir("BASE_NAO_PARTIDA_DESENHO_PARTIDO", tid)
            respondidos["AVISO"] += 1
        except Exception as exc:
            erro("AVISO", exc, tid)

    # Cópias candidatas: cadastro_tipo.py:391-413.
    # Empresa inferida pelo vínculo vigente; pk maior como proxy de ordem.
    empresas = {
        tid: {eid for _, eid in vinculos[tid] if eid is not None}
        for tid in tipos
    }
    campos = (
        "hora_inicio", "hora_fim",
        "hora_inicio_intervalo", "hora_fim_intervalo",
        "hora_inicio_intervalo2", "hora_fim_intervalo2",
        "noturno", "tipo_base", "tipo_ciclo",
        "folga_dia_semana", "dias_trabalho_semana",
        "minutos_jornada", "template_pai_id",
    )
    assinaturas = {
        tid: tuple(getattr(t, campo) for campo in campos)
        for tid, t in tipos.items()
    }

    for tid, t in tipos.items():
        try:
            if not empresas[tid]:
                emitir("SEM_EMPRESA", tid)
            else:
                for oid, origem in tipos.items():
                    if (
                        oid >= tid
                        or origem.tipo_base != t.tipo_base
                        or origem.intervalo_indenizavel
                        == t.intervalo_indenizavel
                        or not empresas[tid] & empresas[oid]
                    ):
                        continue

                    categorias["ORIGEM_CANDIDATA"].add(oid)
                    pedidos["PARES_COPIA"] += 1

                    emitir(
                        "COPIA_CANDIDATA", tid,
                        "origem_candidata", oid,
                        "flag_origem", int(origem.intervalo_indenizavel),
                        "flag_copia", int(t.intervalo_indenizavel),
                        "campos_copiados_iguais",
                        int(assinaturas[tid] == assinaturas[oid]),
                        "pessoas_origem",
                        ",".join(map(col, pessoas(oid))) or "-"
                    )

            respondidos["COPIAS"] += 1
        except Exception as exc:
            erro("COPIAS", exc, tid)

    por_pessoa = defaultdict(set)
    for tid, linhas in vinculos.items():
        for cid, _ in linhas:
            por_pessoa[cid].add(tid)

    # Pedidos em cobrança: chamados/catalogo/motor.py:24-29.
    # Folga fixa: limbo_folgas.py:66-87.
    # Confirmação de troca: colaboradores/services/vinculo.py:432-456.
    # Pedidos genéricos: chamados/classificador.py:39-48.
    chamados = list(
        ChamadoColaborador.objects.filter(
            Q(modulo_origem="sem_previsao_escala",
              subcategoria="folga_nao_definida")
            | Q(categoria="escala_aceite")
            | Q(categoria="Escala",
                subcategoria__in=("Folga", "Troca de turno")),
            status_local__in=COBRANCA,
        )
    )

    total["CHAMADOS"] = len(chamados)

    for ch in chamados:
        cid = ch.colaborador_id
        tid = None
        try:
            ctx = ch.contexto_json or {}

            if ch.modulo_origem == "sem_previsao_escala":
                tid = int(ctx["tipo_escala_id"])
                vs = violacoes[tid]
                sug = ctx.get("sugestao") or {}

                if vs and sug.get("classe") == "fixa" and sug.get("dias"):
                    emitir_pedido(testar_aceite(ch), tid, cid)
                elif vs:
                    pedidos["LIMBO_SEM_SUGESTAO_ACEITAVEL"] += 1

            elif ch.categoria == "escala_aceite":
                tid = int(ctx["template_id"])
                if violacoes[tid]:
                    # O SIM confirma o vínculo já alterado.
                    # chamados/services/acoes_chamado.py:129-156.
                    emitir_pedido("TROCA_ACEITE", tid, cid)

            else:
                for tid in sorted(por_pessoa[cid]):
                    if violacoes[tid]:
                        emitir_pedido("PEDIDO_ASSOCIADO_SEM_PROVA",
                                      tid, cid)

            respondidos["CHAMADOS"] += 1
        except Exception as exc:
            erro("CHAMADOS", exc, tid, cid)

    # Autorizações pendentes de folga trabalhada/troca.
    # api/views.py:1984-1985; ponto/services/justificativa.py:357-454.
    justificativas = list(
        Justificativa.objects.filter(
            status="pendente",
            tipo__in=("folga_trabalhada", "troca_turno")
        ).values_list("colaborador_id", flat=True)
    )
    total["JUSTIFICATIVAS"] = len(justificativas)

    for cid in justificativas:
        tid = None
        try:
            for tid in sorted(por_pessoa[cid]):
                if violacoes[tid]:
                    emitir_pedido("PEDIDO_ASSOCIADO_SEM_PROVA",
                                  tid, cid)
            respondidos["JUSTIFICATIVAS"] += 1
        except Exception as exc:
            erro("JUSTIFICATIVAS", exc, tid, cid)


signal.signal(signal.SIGALRM, alarme)
signal.alarm(870)

try:
    medir()
except Prazo as exc:
    erro("PRAZO", exc)
except Exception as exc:
    erro("SONDA", exc)
finally:
    signal.alarm(0)

print("RESUMO UNIVERSO tipos_lidos", len(tipos),
      "vinculos_lidos", sum(map(len, vinculos.values())),
      "pessoas_lidas", len({
          cid for linhas in vinculos.values() for cid, _ in linhas
      }))

for classe, ids in categorias.items():
    print("RESUMO", classe,
          "tipos_observados", len(ids),
          "vinculos_observados", sum(len(vinculos[t]) for t in ids),
          "pessoas_vinculadas", len({
              cid for t in ids for cid, _ in vinculos[t]
          }),
          "pedidos_associados", pedidos[classe],
          "solicitantes", len(solicitantes[classe]))

print("RESUMO PARES_COPIA", pedidos["PARES_COPIA"])
print("RESUMO LIMBO_SEM_SUGESTAO_ACEITAVEL",
      pedidos["LIMBO_SEM_SUGESTAO_ACEITAVEL"])

for etapa in ("PISO", "CLASSE", "LISTA_DP", "AVISO",
              "COPIAS", "CHAMADOS", "JUSTIFICATIVAS"):
    n = total.get(etapa)
    print("RESUMO COBERTURA", etapa,
          "universo", n if n is not None else "[nao verificado]",
          "respondidos", respondidos[etapa],
          "sem_resposta",
          n - respondidos[etapa] if n is not None
          else "[nao verificado]")

for (etapa, classe), n in sorted(erros.items()):
    print("RESUMO ERRO", classe, etapa, "contagem", n)

print("FIM")
```

**Limites da medida**

- `SO_ENVELOPE` exige recusa escalar da personalizada cuja duração inexiste nos dias cadastrados. A coincidência de durações sem identificação do dia fica em `ESCALAR_INDETERMINADO`. `app/escala/models.py:758-835`
- A cópia histórica carece de referência direta à origem e data de criação no modelo. O critério usa empresa inferida pelos vínculos vigentes e ordem de pk. Cópias sem vínculo vigente, importações, alteração posterior da flag e múltiplas origens possíveis deixam a perda efetiva [nao verificado]. `app/escala/models.py:23-239` · `app/escala/services/cadastro_tipo.py:391-413`
- `ACEITE_FOLGA_RECUSA_PISO` comprova a recusa atual. A confirmação de troca segue outra porta. Os pedidos genéricos associados têm recusa pelo piso [nao verificado]. `app/chamados/services/limbo_folgas.py:76-87` · `app/chamados/services/acoes_chamado.py:129-156`

## 2. Folha

A direção da comparação é **cadastro menos histórico**. A segunda passagem fornece ao consumidor do histórico o intervalo obtido pelo ramo cadastro do próprio juiz. A projeção diária real é interrompida na fronteira anterior à persistência, com as linhas já calculadas em memória. `app/ponto/juiz_batida.py:136-185` · `app/ponto/motor_calculo_v2.py:2129-2155` · `app/ponto/services/fechamento.py:1470-1506` · `app/ponto/services/dia_pago.py:356-383`

```python
import logging
import signal
from collections import Counter, defaultdict
from datetime import timedelta
from inspect import currentframe
from math import isfinite
from unittest.mock import patch

from django.db import transaction
from django.utils import timezone

from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto.services import fechamento as f
from ponto.services import dia_pago as dp
from ponto import juiz_batida as j
from ponto.motor_calculo_v2 import MotorBase
from folha.export import competencia_entregue

logging.disable(logging.CRITICAL)


class Prazo(BaseException):
    pass


class FimAntesDaLavratura(BaseException):
    pass


class FronteiraInesperada(BaseException):
    pass


def alarme(*args):
    raise Prazo()


agora = timezone.now()
intervalo = j.intervalo_cadastrado
minimo = MotorBase._intra_minima
forma = f._forma_da_leitura

S = {m: Counter() for m in (12, 11)}
erros = Counter()
universos = defaultdict(set)
divergentes = defaultdict(set)
afetados = defaultdict(set)
sem_resposta = defaultdict(set)
entregas = {}
divergencias = {}
ramos = defaultdict(set)
saidas = {}
mensais = {}

impacto_dia = defaultdict(Counter)
impacto_mes = defaultdict(Counter)

campos_mes = (
    "horas_trabalhadas", "horas_noturnas", "horas_extras",
    "horas_extras_50", "horas_extras_50_noturna",
    "horas_extras_100", "horas_extras_100_feriado",
    "horas_extras_100_noturna", "horas_folga_trabalhada",
    "horas_atraso", "horas_saida_antecipada", "horas_falta",
    "horas_intra_indenizada", "horas_reflexo_dsr",
    "saldo_banco_horas",
)


def col(cid):
    return f"col{cid:03d}"


def erro(m, etapa, exc, n=1, cid=None):
    classe = type(exc).__name__
    erros[m, etapa, classe] += n
    print("ERRO", classe, "contagem", n, "comp", m,
          "etapa", etapa, col(cid) if cid is not None else "-")


def numero(valor, fator=1):
    if valor is None:
        return None
    x = float(valor) * fator
    if not isfinite(x):
        raise ValueError()
    return x


def projetar_dias(L, mensal):
    # Mesmos argumentos da lavratura motor em fechamento.py:1470-1506.
    # dia_pago.py:356-383: captura anterior ao atomic/delete/bulk_create.
    novas = []

    def fronteira(*args, **kwargs):
        quadro = currentframe().f_back
        if (
            quadro.f_code is not dp.lavrar.__code__
            or "novas" not in quadro.f_locals
        ):
            raise FronteiraInesperada()

        novas.extend(quadro.f_locals["novas"])
        raise FimAntesDaLavratura()

    r = L["resultado"]

    try:
        with patch.object(transaction, "atomic", fronteira):
            dp.lavrar(
                L["colab"], L["mes"], L["ano"],
                periodos=r.periodos,
                ft_certa=L["_ft_certa"],
                ft_feriado=L["_ft_feriado"],
                ft_sem_escala=L["_ft_sem_escala"],
                orfaos_por_dia=L["_orfaos_por_dia"],
                faltas_por_dia=L["_faltas_por_dia"],
                atraso_por_dia=L["_atrasos_dia"],
                credito_por_dia=L["_creditos_dia"],
                reflexo_dsr=mensal.horas_reflexo_dsr,
                banco=mensal.saldo_banco_horas,
                abono_por_dia=L["_abono_dia"],
                previsto_por_dia=L["_prev_dia_m"],
                realizado_por_dia=L["_real_dia_m"],
                dia_da_jornada=r.dia_da_jornada,
                furos_do_motor=L["_furos_afirmaveis"],
                versao="motor",
                versao_motor=L["_carimbo_regua"],
                regua_por_dia=L["_regua_por_dia"],
                evento_origem="backfill",
            )
    except FimAntesDaLavratura:
        pass
    else:
        raise RuntimeError()

    linhas = {}

    for linha in novas:
        if linha.tipo != linha.TIPO_DIA:
            continue

        valores = {}
        for campo in dp.CAMPOS_DIA:
            # dia_pago.py:33-41; fechamento.py:1371-1378.
            if campo in (
                "minutos_previstos",
                "minutos_realizados",
                "minutos_abonados",
            ) and getattr(mensal, campo, None) is None:
                valores[campo] = None
            else:
                valores[campo] = numero(
                    getattr(linha, campo),
                    60 if campo.startswith("horas_") else 1
                )

        linhas[linha.data] = valores

    return linhas


def medir_folha(m, emp, cid, alternativo):
    alvo = {
        d: v for (mm, cc, d), v in divergencias.items()
        if mm == m and cc == cid
    }

    def vigia(te, dia=None, *, cadastro=False, pausas=()):
        valor = intervalo(te, dia, cadastro=cadastro, pausas=pausas)

        # juiz_batida.py:375,417; motor_calculo_v2.py:940,1198,2205.
        L = currentframe().f_back.f_locals
        cel = L.get("celula")
        ec = getattr(L.get("self"), "_ec", None)
        dono = (getattr(cel, "colaborador_id", None)
                or getattr(ec, "colaborador_id", None))
        d = dia or getattr(cel, "data", None)
        v = alvo.get(d)

        if v is None or dono != cid or te.pk != v[0]:
            return valor

        ramo = ("cadastro" if cadastro else
                ("historico_dia" if dia is not None
                 else "historico_sem_dia"))

        if not alternativo:
            ramos[m, cid, d].add((ramo, valor[0]))

        if not alternativo or cadastro:
            return valor

        esperado = v[3] if dia is not None else v[2]
        if valor[0] != esperado:
            ramos[m, cid, d].add(("origem_indeterminada", valor[0]))
            return valor

        return intervalo(te, d, cadastro=True, pausas=v[5])

    def troca_minimo(self, quando, bruto_

[truncado em 20000 de 33214 caracteres]

## 23/12 08:45 · sessao 594dca9a89d1 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver brief por divergencia de escopo | onde: app/ponto/services/cartorio.py:1431

O aval (a) é compatível com as leis vivas. O brief, porém, conserva caminhos pelos quais a marca pode continuar interferindo no dia e na HE, contrariando a própria regra declarada em `x_3_brief.md:14`.

## 1. Compatibilidade com cortes e leis — verde [nao verificado]

- **CORTE-LU2-06-PAGA:** “o sistema passa a trata-la como paga”. O corte exige cadastro pela tela, trilha e desfazimento. A redução preserva essas exigências. `app/docs/CORTES.md:706`.
- **GUARDA-10-B:** “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. `app/docs/PROMPTS.md:2967`.
- **L-113:** “o sistema calcula o que tem”. `app/docs/LEIS.md:160`.
- **K9:** “predicado = competencia_entregue OU holerite publicado”. A retirada da marca restabelece precisamente o predicado autorizado. `app/docs/CORTES.md:551`.
- **L-001 e L-002:** “cura vai no sitio que e a FONTE” e “testemunha le, nao recalcula”. A redução respeita ambas, desde que os consumidores consultem a autoridade correspondente à sua pergunta. `app/docs/LEIS.md:59-60`, `CLAUDE.md:11-16`.

## 2. Fidelidade do brief — vermelho

A opção escolhida diz literalmente “dia e hora extra seguem como hoje”. `app/docs/RELATO.md:14`.

Há três divergências entre o brief, o contrato anterior e os caminhos existentes na cópia.

| Item | Divergência |
|---|---|
| R2 e R3 | A K1 manda a composição de `vigia_fio` consultar K10. Na cópia, essa mesma composição é consumida pela ponta pequena, pela porta de HE e pelo cartório, que pula o rejulgamento da célula quando recebe verdadeiro. `x_4_contrato_k1.md:15`, `app/chamados/services/vigia_fio.py:853-861`, `app/ponto/services/ponta_pequena.py:58`, `app/ponto/portas/he.py:397`, `app/ponto/services/cartorio.py:1431,1677-1681`. |
| R3 — marco visual | `materializar_turnos` consome o marco `paga` como veto à materialização. A K1 prevê expressamente K10 nesse leitor. Conservar essa integração alcança uma escrita além da cobrança. `x_4_contrato_k1.md:16`, `app/ponto/management/commands/materializar_turnos.py:37-48`. |
| R3 — abandono | O leitor de competência entregue antecede a gravação da falta. Se migrado ao K10 conforme a regra original da K1, conservar o abandono preserva um veto produzido pela marca. `x_4_contrato_k1.md:11`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99-104`. |

O primeiro ponto é decisivo. Restaurar os dois consumidores de HE à chamada existente na cópia, mantendo a composição da espinha prevista na K1, ainda permite que a marca afete a HE e a célula.

**Fila:** R4 e R5 incluem correções de prosa e testes. O brief autoriza 16 arquivos diante dos quatro anunciados no aval. Isso, por si só, não constitui bloqueio funcional. `x_3_brief.md:7,20-21`, `app/docs/RELATO.md:14`.

A implementação efetiva da K1, a equivalência com o commit `9298e0799` e a eliminação dos quatro defeitos ficam [nao verificado].

## 3. Teto e vagas — verde [nao verificado]

- **Apetite:** “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. O aval autoriza expressamente uma última volta de retirada. `CLAUDE.md:277-283`, `app/docs/RELATO.md:14`.
- **CODEX-SO-CONSTROI-V2:** “construir; conferir aval; o verificador de volta”. Os papéis solicitados são permitidos. O opus final continua sujeito ao rito vigente. `app/docs/CORTES.md:1110-1116`.
- **Vagas:** “FABRICA e PRODUTO juntas, uma vaga cada”, respeitada a precedência da cadeia de instrumentos. `app/docs/PROMPTS.md:4199`, `app/docs/CORTES.md:892,1469-1470`. Disponibilidade efetiva da vaga [nao verificado].

**Limite da conferência:** somente os anexos fornecidos e o código disponível. Houve sobreposição de janelas de leitura ao recuperar saídas truncadas [nao verificado].

## 23/12 08:43 · sessao 29b726ee3be1 · - · - · origem=Ronald (tmux)

Todos os argumentos da projeção diária estão disponíveis antes da captura em `_forma_da_leitura`. `app/ponto/services/fechamento.py:1019,1046,1108,1113,1159,1182,1245,1283,1284,1339,1395`

A opção `lavrar_dias_pagos` deve permanecer `False`, pois ativa o caminho de escrita quando verdadeira. `app/ponto/services/fechamento.py:755`

A função `rubricas_do_dia` lê os campos da linha diária projetada, com horas e `minutos_extra` em minutos. `app/ponto/services/dia_pago.py:994-1021`

## 23/12 08:41 · sessao 29b726ee3be1 · - · - · origem=Ronald (tmux)

Roteiro integrado enviado em três partes. O fechamento real pode comparar os mensais e os períodos calculados pelo motor, enquanto a chamada de `rubricas_por_dia()` mede as rubricas do oráculo com os mesmos insumos da folha. `app/ponto/services/fechamento.py:1389,1525`

A atribuição do histórico sem dia ocorre no consumo de `_intra_minima()`. `app/ponto/motor_calculo_v2.py:2129,3214,3424,3681`

A comparação das rubricas finais entregues por dia, incluindo a partição da folga e o crédito de atraso, permanece [nao verificado] quando se utiliza apenas `ResultadoMes`. `app/ponto/services/fechamento.py:1242,1282`

Nenhum roteiro executado em produção. [nao verificado]

## 23/12 08:41 · sessao 6537f1070fcc · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | decisao: b | proximo: corrigir a leitura quando não houver trava do colaborador | onde: app/chamados/services/disputa_emissao.py:235

**1. Travas**

- **Batida pelo app:** nenhuma obrigatória. As transações anteriores do cartório terminam antes do reconciliador, salvo transação externa. `app/ponto/registro_batida.py:229–232` · `app/ponto/signals.py:245–254` · `app/ponto/services/cartorio.py:2507–2532`
- **Emissão:** Colaborador, adquirido antes da derivação. `app/chamados/services/disputa_emissao.py:712–779`
- **Fecho:** o reatamento disparado por `on_commit` já perdeu as travas do encerramento. `app/chamados/signals.py:383–403`
- PostgreSQL, sem isolamento explicitamente configurado. READ COMMITTED por padrão. Isolamento efetivo em produção [nao verificado]. `app/config/settings/prod.py:9–18`

**2. Entrelaçamentos**

- **Batida × emissão:** piora. A batida lê a ocupação em lote. Enquanto examina o primeiro candidato, de outro dia, a emissão pendura Q no segundo, sem dia, e confirma. A cópia ainda escolhe o segundo para P. A base já o encontraria ocupado. P e Q podem ter dias distintos, evitando colisão de identidade. A costura aceita destino sem dia e não reconfere ocupação. `app/chamados/services/disputa_emissao.py:235–247,474–487` · `app/chamados/models.py:4434–4447` · `app/chamados/juizes.py:2582–2597` · `app/chamados/services/fio.py:1270–1314`
- **Batida × batida:** podem correr juntas. A ordem concreta em que duas perguntas distintas alcançam essa mesma brecha, considerando o laço de órfãs, [nao verificado]. `app/chamados/reconciliador.py:1987–2023`
- **Batida × fecho:** piora possível. O fecho automático pode transferir uma pergunta para outro chamado vivo durante a derivação. A base consultaria novamente sua ocupação ao chegar ao candidato. A cópia conserva a leitura anterior. A duplicação pode alcançar identidades preexistentes do legado, fora da restrição parcial. `app/chamados/models.py:426–497,2996–3002,4434–4447`

A janela adicional vai da consulta do primeiro candidato compatível até o ponto em que a base consultaria o candidato posterior, incluindo os `dia_do_fato` intermediários. Duração em segundos [nao verificado]. `app/chamados/services/disputa_emissao.py:235–247`

**3. Efeito**

Duas perguntas ainda vivas podem aparecer no mesmo cartão. Fecho errado, perda de minutos ou dinheiro [nao verificado]. `app/api/views.py:1133–1155` · `app/chamados/services/materializacao.py:1473–1515,1592–1637`

**4. Decisão b**

Menor correção que preserva a leitura da base nos caminhos concorrentes: usar o lote quando o colaborador constar em `colaboradores_travados()` e manter o `exists()` original nos demais casos. Reconferir somente o escolhido deixaria passar a divergência inversa, de ocupado para livre. `app/chamados/services/trava_do_colaborador.py:55–62` · `app/chamados/services/disputa_emissao.py:235–249`

Pelo dado fornecido, a economia de 7.041 corresponde a 7.851 − 810. A consulta individual nas derivações sem trava consome parte dessa economia. O PRONTO de consultas permanece [nao verificado].

- **RED:** durante `dia_do_fato` do primeiro candidato, ocupar o segundo e exigir que seja excluído. Repetir liberando o segundo. Exercitar o teto de uma consulta com a trava existente adquirida.
- **Mutante:** tornar novamente incondicional a leitura em lote. `app/chamados/services/disputa_emissao.py:235–243`

**5. Caso faltante**

Dois chamados compatíveis do mesmo dia D. A, mais recente, livre. B, ocupado por pergunta pendente de `intervalo_saida` em outra disputa. Derivar `intervalo_saida` para D deve devolver **`(A, D)`**. `app/chamados/models.py:120` · `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:131–165`

## 23/12 08:40 · sessao 652aafc6406b · - · - · origem=Ronald (tmux)

- Emissão segura o Colaborador antes de derivar e escrever a pergunta, no mesmo `atomic`. A trava é `SELECT FOR NO KEY UPDATE`. `app/chamados/services/disputa_emissao.py:712–779`, `app/chamados/models.py:3301–3306`.
- Fecho automático também pode aumentar a ocupação de outro chamado vivo por reatamento. `app/chamados/models.py:426–447,462–497`. O fecho humano recusa perguntas vivas. `app/chamados/models.py:180–203`.
- As cascatas do cartório sob trava de Colaborador adiam lavras que exigem Empresa até depois do commit. `app/ponto/services/cartorio.py:2448–2475,2533–2537`.
- Contraexemplo proposto: primeiro candidato compatível ocupado, segundo sem dia livre, duas perguntas do mesmo motivo em dias distintos. A emissão ocupa o segundo entre a primeira e a segunda leitura da base. A cópia conserva a fotografia livre. A identidade por dia admite perguntas distintas. `app/chamados/models.py:3424–3439,3674–3685,4434–4446`. Viabilidade final depende da validação do candidato sem dia na costura, [nao verificado] neste recorte.
- Ante a concorrência comprovada, manter consultas individuais quando o Colaborador não estiver travado preserva o comportamento original. O custo agregado desse ramo não consta do dado fornecido [nao verificado].

## 23/12 08:40 · sessao 0b1ab274e755 · - · - · origem=Ronald (tmux)

- Duas perguntas pendentes do mesmo motivo em dias diferentes têm identidades distintas e podem apontar ao mesmo chamado sem dia. A restrição inclui `data_evento`, e `resolvedora_valida` admite destino sem data declarada. `app/chamados/models.py:4434–4447`, `app/chamados/juizes.py:2582–2597`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:201–211`.
- Se ambas permanecerem vivas, aparecem individualmente no mesmo cartão, por PK. O fecho e o plantio têm guardas próprias. Dano em minutos ou dinheiro [nao verificado]. `app/api/views.py:1013–1020,1133–1155`, `app/chamados/models.py:462–497`, `app/chamados/services/materializacao.py:1592–1637`.
- Teste faltante. Dois chamados compatíveis do mesmo dia D, A mais recente e livre, B ocupado por pergunta pendente de `intervalo_saida` em outra disputa. O par esperado é `(A, D)`. `app/chamados/models.py:120`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:131–165`.

## 23/12 08:39 · sessao c780f03ab5a8 · - · - · origem=Ronald (tmux)

Cadastro verificado na cópia, com roteiro e referências encaminhados ao agente principal. A origem e a data de criação de tipos copiados permanecem [nao verificado]. `app/escala/services/cadastro_tipo.py:391-413`

## 23/12 08:39 · sessao c91af789d9d2 · - · - · origem=Ronald (tmux)

- **Batida pelo app:** nenhuma trava de Empresa ou Colaborador é obrigatória na derivação. `registrar_batida` usa apenas um contexto local, e o reconciliador roda sincronamente no `post_save`. `app/api/views.py:392-394,659-673`; `app/ponto/registro_batida.py:29-38,229-232`; `app/ponto/signals.py:245-254`.
- O cartório anterior pode travar Empresa → Colaborador, mas libera ambas ao sair da transação da lavra em autocommit. Com transação externa, permanecem até seu commit. `app/ponto/services/cartorio.py:1072-1100,2442-2447,2507-2532`.
- **Fecho:** o callback de reatamento roda após o commit que encerrou o filho, portanto sem as travas desse encerramento. `app/chamados/signals.py:383-403`.
- **Isolamento:** PostgreSQL conforme configuração, sem isolamento explicitamente configurado. READ COMMITTED é o padrão esperado. Isolamento efetivo em produção [nao verificado]. `app/config/settings/prod.py:9-18`; `app/config/settings/saas.py:83-92`.

## 23/12 08:38 · sessao e7836f1f88ca · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/folha/export.py:388

### Roteiro

A geração atual utiliza o fechamento em memória, passa pela classificação e monta o TXT. Outubro ainda aplica a regra de feriado pelo vínculo do fim da janela. Novembro introduz a classificação mensal por fatia. `app/folha/views.py:203-210,254-260`; `app/folha/export.py:383-397,1192-1197`.

```python
import logging
from datetime import timedelta
from decimal import Decimal
from collections import defaultdict

from django.db import connection
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo,
    vinculo_cobre_a_data, vinculo_do_dia,
)
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes
from folha.export import (
    competencia_entregue, hash_do_txt, partes_da_linha,
    validar_layout_dominio, montar_linhas_export, classificar_export,
    eventos_do_fechamento, montar_linha_10, montar_bloco_falta,
    datas_falta, codigo_no_sistema_dominio, STATUS_NO_TXT,
    _rubricas_map,
)
from folha.services.vigia_txt import _desmontar
from folha.porta_export import estado_da_porta


def codigo_interno(codigo):
    # app/folha/export.py:843; app/colaboradores/services/cadastro.py:53
    codigo = (codigo or "").strip()
    if not codigo_dominio_e_numerico(codigo) or len(codigo) > 10:
        return None
    return codigo.zfill(10)


def perfil(linhas, codigo, mes):
    # app/folha/export.py:224-255,266-307
    # app/folha/services/vigia_txt.py:53-95
    if validar_layout_dominio(linhas):
        raise ValueError("layout")
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("registro")
        if p["reg"] == "10" and p["competencia"] != f"2026{mes:02d}":
            raise ValueError("competencia")

    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        raise ValueError("desmontagem")

    return {
        rub: (valor, tuple(sorted(datas.get((mat, rub), ()))))
        for (mat, rub), valor in valores.items()
        if mat == codigo
    }


def vinculos(c, ini, fim):
    # app/escala/alimentacao.py:165-188,213-224,281-298
    celulas = celulas_do_periodo([c.pk], ini, fim)
    escalas = escalas_do_periodo(
        c.pk, ini, fim,
        mais=[cel.escala_geradora_id for cel in celulas.values()],
    )
    cobertos = set()
    sobrepostos = []

    dia = ini
    while dia <= fim:
        candidatos = [e for e in escalas if vinculo_cobre_a_data(e, dia)]
        cobertos.update(e.pk for e in candidatos)
        if len(candidatos) > 1:
            dono = vinculo_do_dia(c.pk, dia, escalas, celulas)
            sobrepostos.append((
                dia, sorted(e.pk for e in candidatos),
                dono.pk if dono else None,
            ))
        dia += timedelta(days=1)

    for e in sorted(escalas, key=lambda e: e.pk):
        print(
            "VINCULO", e.pk, e.data_inicio, e.data_fim,
            "ativa=", e.ativa,
            "ciclo=", e.tipo_escala.tipo_ciclo,
            "cobre_janela=", e.pk in cobertos,
        )

    for dia, candidatos, dono in sobrepostos:
        print("SOBREPOSICAO", dia, candidatos, "vale=", dono)

    print("DIAS_SOBREPOSTOS", len(sobrepostos))


def potencial(mensal, codigo, mapa, incluir_faltas):
    # Leitura dos campos mensais antes da supressao do emissor.
    # app/folha/export.py:34-45,419-475,1156-1163
    empresa = mensal.colaborador.empresa
    sistema = codigo_no_sistema_dominio(empresa)
    comp = f"{mensal.ano:04d}{mensal.mes:02d}"
    linhas = []

    for evento, valor in eventos_do_fechamento(mensal):
        if not valor:
            continue
        rub = mapa.get(evento)
        if rub is None:
            raise LookupError("rubrica sem cadastro")
        linhas.append(montar_linha_10(
            codigo, comp, rub.codigo_fopag.zfill(4),
            rub.tipo, valor, sistema,
        ))

    # As datas de falta sao lidas das decisoes da janela.
    # app/folha/export.py:169-185,215-221
    if incluir_faltas:
        faltas = datas_falta(
            mensal.colaborador, empresa, mensal.mes, mensal.ano,
        )
        if faltas:
            rub = mapa["falta_diurna"]
            linhas.extend(montar_bloco_falta(
                codigo, comp, faltas, sistema,
                rub.codigo_fopag, rub.tipo,
            ))

    return perfil(linhas, codigo, mensal.mes)


def diferente(a, b):
    return {
        rub for rub in a.keys() | b.keys()
        if a.get(rub) != b.get(rub)
    }


def lista(rubricas):
    return ",".join(sorted(rubricas)) or "0"


def formato(dados, rub, tipo):
    if dados is None:
        return "[nao verificado]"
    if rub not in dados:
        return "0 (sem linha)"
    valor, datas = dados[rub]
    if tipo == "horas":
        return f"{Decimal(valor) / 100:.2f}h"
    if tipo == "dias":
        return f"{valor}d datas={','.join(datas) or '-'}"
    raise ValueError("unidade")


def rodar(mes):
    comp = f"{mes:02d}/2026"
    entregue = "[nao verificado]"

    try:
        c = Colaborador.objects.select_related("empresa").get(pk=859)
        empresa = c.empresa
        agora = timezone.now()

        # app/folha/export.py:670-708; app/folha/models.py:75-86
        reg = competencia_entregue(empresa.pk, mes, 2026, registro=True)
        entregue = "sim" if reg is not None else "nao"
        print("COMP", comp, "empresa=", empresa.pk,
              "regime=", empresa.regime_trabalhista,
              "entregue=", entregue,
              "data=", reg.gerado_em.isoformat() if reg else "-")

        ini, fim = janela_fechamento(mes, 2026, empresa)
        print("JANELA", ini, fim)
        vinculos(c, ini, fim)

        codigo = codigo_interno(c.codigo_dominio)
        codigos = Colaborador.objects.filter(
            empresa_id=empresa.pk,
        ).values_list("codigo_dominio", flat=True)

        if codigo is None or sum(
            codigo_interno(x) == codigo for x in codigos
        ) != 1:
            raise ValueError("identificacao ambigua")

        vigente = None
        if reg is not None:
            if hash_do_txt(reg.conteudo) != reg.hash_sha256:
                raise ValueError("hash")
            linhas = reg.conteudo.splitlines()
            if len(linhas) != reg.total_linhas:
                raise ValueError("quantidade de linhas")
            vigente = perfil(linhas, codigo, mes)
            print("LINHAS_COL859_ENTREGUE", bool(vigente))

        mapa = _rubricas_map(empresa)
        tipos = defaultdict(set)
        for r in mapa.values():
            tipos[r.codigo_fopag.zfill(4)].add(r.tipo)

        # app/ponto/models.py:403-432,490
        gravado = FechamentoMensal.objects.filter(
            colaborador=c, mes=mes, ano=2026,
        ).first()
        pg = None
        if gravado is None:
            print("GRAVADO ERRO DoesNotExist")
        else:
            pg = potencial(gravado, codigo, mapa, False)
            print("GRAVADO", "status=", gravado.status,
                  "falta_h=", gravado.horas_falta,
                  "dsr_h=", gravado.horas_reflexo_dsr)

        # Caminho real da geracao, incluindo o universo da empresa.
        # app/folha/views.py:179-210,254-260
        # app/folha/porta_export.py:1377-1417
        abertos = dict(FechamentoMensal.objects.filter(
            colaborador__empresa=empresa, mes=mes, ano=2026,
            status__in=STATUS_NO_TXT,
        ).values_list("colaborador_id", "turnos_abertos"))

        print("PORTA_EMPRESA",
              estado_da_porta(empresa, mes, 2026)["codigo"],
              "tem_mensais_para_gerar=", bool(abertos))

        fechs = list(recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            somente_leitura=True, retornar_objeto=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).values())

        itens = classificar_export(
            empresa, mes, 2026, fechamentos=fechs,
            abertos_gravados=abertos,
        )
        item = next(
            (i for i in itens if i["colaborador_id"] == c.pk), None,
        )
        print("CLASSIFICACAO_HOJE",
              item["status"] if item else "fora_universo",
              item["motivo"] if item else "-")

        linhas, _ = montar_linhas_export(
            empresa, mes, 2026, itens=itens, fechamentos=fechs,
        )
        hoje = perfil(linhas, codigo, mes)

        # Escritor canonico em leitura, passando por apurar_por_fatia.
        # app/ponto/services/fechamento.py:654-679,1007-1011,1389-1395
        devido = recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            colaborador_ids=[c.pk], somente_leitura=True,
            retornar_objeto=True, calcular_devido=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).get(c.pk)

        if devido is None:
            raise LookupError("sem apuracao por fatia")

        pf = potencial(devido, codigo, mapa, True)
        print("FATIA", "falta_h=", devido.horas_falta,
              "dsr_h=", devido.horas_reflexo_dsr)

        # Braco B do roteiro de 17/12, pela porta real do TXT.
        # app/folha/export.py:804-859
        linhas_b, _ = montar_linhas_export(
            empresa, mes, 2026, fechamentos=[devido],
        )
        txt_b = perfil(linhas_b, codigo, mes)

        rubricas = (
            set(vigente or {}) | set(pg or {}) |
            set(hoje) | set(pf) | set(txt_b)
        )

        rub_falta = mapa.get("falta_diurna")
        cod_falta = rub_falta.codigo_fopag.zfill(4) if rub_falta else None

        print("RUBRICA | ENTREGUE | GRAVADO | HOJE | FATIA(apurado / TXT_B)")
        for rub in sorted(rubricas):
            if len(tipos[rub]) != 1:
                raise ValueError("unidade desconhecida ou ambigua")
            tipo = next(iter(tipos[rub]))

            g = formato(pg, rub, tipo)
            if rub == cod_falta and gravado is not None:
                g = f"{gravado.horas_falta}h (datas [nao verificado])"

            print(
                rub, "|", formato(vigente, rub, tipo),
                "|", g,
                "|", formato(hoje, rub, tipo),
                "|", formato(pf, rub, tipo),
                "/", formato(txt_b, rub, tipo),
            )

        referencia = vigente if reg is not None else hoje
        print("REFERENCIA", "entregue" if reg is not None else "hoje")
        print("DIF_X_FATIA_APURADA", lista(diferente(referencia, pf)))
        print("DIF_X_TXT_B", lista(diferente(referencia, txt_b)))

        dif = diferente(referencia, pf) | diferente(referencia, txt_b)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes={lista(dif)}")

    except Exception as exc:
        classe = type(exc).__name__
        print("ERRO", classe)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes=ERRO {classe}")


# bin/sonda_leitura.sh:225-241
# Evita mensagens internas com identificacao nominal.
logging.disable(logging.CRITICAL)
try:
    if connection.schema_name != "juliani":
        raise RuntimeError("tenant")
    for mes in (10, 11):
        rodar(mes)
except Exception as exc:
    print("ERRO", type(exc).__name__)
finally:
    print("FIM")
```

### Competência paga fora do sistema

O CORTE-LU2-06-PAGA declara que **outubro de 2026 das empresas 2, 3 e 4 foi pago fora do sistema**. A pertinência de col859 depende do `empresa` impresso pela sonda. `app/docs/CORTES.md:706`.

### Qual coluna vale pela regra

A referência de cálculo é a **apuração por fatia**, aplicando o regime CLT/CCT cadastrado e o vínculo que responde por cada dia, conforme L-034, L-035 e L-110. Na sobreposição, vale a geradora da célula dentro da sua vigência. Sem geradora, aplica-se a precedência existente dos vínculos elegíveis. `app/docs/LEIS.md:84-85,138`; `app/escala/alimentacao.py:281-298`; `app/ponto/services/fechamento.py:977-1011`.

A coluna FATIA mostra também o TXT B para expor eventual diferença introduzida pelo emissor histórico. Em outubro, até esse TXT pode suprimir feriado pelo ciclo do fim da janela. A rubrica juridicamente devida no caso concreto depende dos fatos e da régua aplicável. `app/folha/export.py:388-397,419-440`; `app/ponto/tests/test_feriado_um_juiz.py:757-776`. Resultado concreto de col859 [nao verificado].

### Desfechos

| Resultado | Decisão |
|---|---|
| Sem TXT entregue | Se confirmado abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:263-271`. |
| Empresa 2, 3 ou 4, outubro | Conferir com o pagamento externo pelo DP. `app/docs/CORTES.md:706`; `app/ponto/services/fechamento.py:46-49`. |
| TXT entregue e concordante com o devido | Sem dinheiro exportado errado e abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:268-271`. |
| TXT entregue com rubrica comprovadamente indevida | A exceção monetária exige prosseguir pelo rito da entrada. Pauta DP com os valores e `!` antes de tocar o gravado exportado ou o vínculo. `CLAUDE.md:193-196,250-253`; `app/docs/LEIS.md:127,160`. |
| Erro ou comparação inconclusiva | Completar a medida da pergunta (2). `CLAUDE.md:263-269`. |

O anexo x_2 compara duas simulações. A existência de TXT vigente, a alteração efetivamente entregue, a eventual quitação incorreta e os valores de outubro e novembro permanecem [nao verificado].

Roteiro entregue em texto, conforme a restrição de somente leitura. Execução na sombra [nao verificado].

## 23/12 08:37 · sessao fb2de3d5ddd5 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: verde | proximo: rodar | onde: app/chamados/services/disputa_emissao.py:170

```python
import datetime as dt
import io
import logging
import signal
import sys
from contextlib import redirect_stdout, redirect_stderr
from itertools import zip_longest

from django.db import connection

from chamados.models import DisputaSupervisao, PerguntaDisputa
from chamados.catalogo.query import pergunta_para_motivo, texto_pergunta_com_data
from chamados.services.disputa_emissao import (
    _derivar_chamado_destino,
    _data_furo_da_grade,
    MOTIVOS_DATADOS_SET,
    MOTIVOS_DO_DIA_SEM_FECHAR,
    MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET,
)
from ponto.models import Batida
from ponto.turnos import dia_do_turno_da_batida

necessarios = MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET
motivos = sorted(
    necessarios
    | ((MOTIVOS_DATADOS_SET - necessarios) & set(MOTIVOS_DO_DIA_SEM_FECHAR))
)
vias_excluidas = (
    *PerguntaDisputa.VIAS_FORA_DO_FATO,
    PerguntaDisputa.VIA_DESLIGAMENTO,
)

saida = sys.stdout
cont = dict(derivacoes=0, com_destino=0, consultas=0, erros=0)
grupos = dict(orfas=0, vivas=0, encerradas=0)
encerradas = [0, 0]
erros_preparo = 0


class Teto(BaseException):
    pass


def alarme(*args):
    raise Teto()


def emitir(linha):
    print(linha, file=saida, flush=True)


def data_iso(valor):
    return valor.isoformat() if valor is not None else "-"


def registrar_erro(disputa, motivo, exc):
    cont["erros"] += 1
    emitir(f"ERRO p{disputa.pk} {motivo} {type(exc).__name__}")


def parse_data(valor):
    try:
        return dt.date.fromisoformat(str(valor)[:10]) if valor else None
    except Exception:
        return None


def preparar_emissao(disputa, motivo):
    # disputa_emissao.py:333-437
    if pergunta_para_motivo(motivo) is None:
        return False, None

    ctx = disputa.contexto or {}
    dia = None
    texto = texto_pergunta_com_data(motivo, ctx)
    if texto is None:
        grade = _data_furo_da_grade(disputa)
        if grade:
            temporario = dict(ctx)
            temporario[motivo] = {
                **(ctx.get(motivo) or {}),
                "data": grade,
            }
            texto = texto_pergunta_com_data(motivo, temporario)
            dia = parse_data(grade)
        if texto is None:
            return False, None

    if dia is None:
        dia = parse_data((ctx.get(motivo) or {}).get("data"))

    if dia is None:
        bid = (ctx.get("ultima_batida") or {}).get("id")
        if bid:
            batida = Batida.objects.filter(
                pk=bid, colaborador=disputa.colaborador
            ).first()
            dia = dia_do_turno_da_batida(disputa.colaborador, batida)

    # Deduplicacao anterior a chamada do ramo de intervalo.
    if motivo in MOTIVOS_DATADOS_SET and motivo not in necessarios:
        if dia is None:
            return False, None
        if PerguntaDisputa.objects.filter(
            disputa=disputa, motivo=motivo,
            data_evento=dia, conversa=False,
        ).exclude(via_resolucao__in=vias_excluidas).exists():
            return False, None

    return True, dia


def derivar(disputa, motivo, dia, grupo):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        return execute(sql, params, many, context)

    cont["derivacoes"] += 1
    grupos[grupo] += 1

    try:
        with connection.execute_wrapper(contar):
            chamado, data_devolvida = _derivar_chamado_destino(
                disputa, motivo, data_pergunta=dia
            )

        destino = chamado.pk if chamado is not None else "-"
        cont["com_destino"] += int(chamado is not None)
        emitir(
            f"DEST p{disputa.pk} {motivo} {data_iso(dia)} "
            f"-> {destino} {data_iso(data_devolvida)} "
            f"consultas={consultas}"
        )
    except (Exception, Teto) as exc:
        registrar_erro(disputa, motivo, exc)
        if isinstance(exc, Teto):
            raise
    finally:
        cont["consultas"] += consultas


def sondar_emissao(disputa, grupo):
    global erros_preparo

    for motivo in motivos:
        try:
            passa, dia = preparar_emissao(disputa, motivo)
        except (Exception, Teto) as exc:
            erros_preparo += 1
            registrar_erro(disputa, motivo, exc)
            if isinstance(exc, Teto):
                raise
            continue

        if passa:
            derivar(disputa, motivo, dia, grupo)


def rodar():
    # Limite por comando SQL, exclusivamente nesta sessao.
    with connection.cursor() as cursor:
        cursor.execute("SET statement_timeout = '20s'")

    orfas = PerguntaDisputa.objects.filter(
        chamado_destino__isnull=True,
        materializada_em__isnull=True,
    ).select_related(
        "disputa__colaborador", "disputa__chamado"
    ).order_by("pk")

    for p in orfas.iterator(chunk_size=100):
        derivar(p.disputa, p.motivo, p.data_evento, "orfas")

    disputas = DisputaSupervisao.objects.select_related(
        "colaborador", "chamado"
    ).order_by("pk")

    vivas = disputas.filter(fechada_em__isnull=True)
    for d in vivas.iterator(chunk_size=100):
        sondar_emissao(d, "vivas")

    if cont["derivacoes"] < 300:
        novembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 11, 1),
            fechada_em__date__lt=dt.date(2026, 12, 1),
        )
        dezembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 12, 1),
            fechada_em__date__lt=dt.date(2027, 1, 1),
        )
        for par in zip_longest(
            novembro.iterator(chunk_size=100),
            dezembro.iterator(chunk_size=100),
        ):
            for mes, disputa in enumerate(par):
                if disputa is not None:
                    encerradas[mes] += 1
                    sondar_emissao(disputa, "encerradas")
            if cont["derivacoes"] >= 300:
                break


logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, alarme)
signal.alarm(870)

try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        rodar()
except (Exception, Teto) as exc:
    emitir(f"INCOMPLETO {type(exc).__name__}")
finally:
    signal.alarm(0)
    emitir(
        f"UNIVERSO orfas={grupos['orfas']} "
        f"emissao_vivas={grupos['vivas']} "
        f"encerradas_11={encerradas[0]} "
        f"encerradas_12={encerradas[1]} "
        f"derivacoes_encerradas={grupos['encerradas']} "
        f"erros_preparo={erros_preparo}"
    )
    emitir(
        f"RESUMO derivacoes={cont['derivacoes']} "
        f"com_destino={cont['com_destino']} "
        f"consultas={cont['consultas']} erros={cont['erros']}"
    )
    emitir("FIM")
```

**Fundamento no código**

- Órfãs selecionadas pelos dois campos nulos solicitados. A data passada é `p.data_evento`, exatamente como no reatamento. `app/chamados/models.py:4303` e `app/chamados/reconciliador.py:2022`.
- Disputa viva significa `fechada_em IS NULL`. `app/chamados/models.py:2079`.
- Os cinco motivos possíveis da emissão são `orfao_14h`, `saida_sem_entrada`, `ancora_ausente`, `intervalo_saida` e `intervalo_volta`. O roteiro considera os cinco por disputa, aplicando as guardas anteriores às duas chamadas. `app/chamados/models.py:4617`, `app/chamados/models.py:4660` e `app/chamados/services/disputa_emissao.py:416-437`.
- A data reproduz `_data_fallback`, incluindo a consulta à grade, o contexto do motivo e o dia do turno da última batida. Usa o contexto persistido disponível na disputa. O envelope de uma futura emissão é [nao verificado]. `app/chamados/services/disputa_emissao.py:323-326` e `app/chamados/services/disputa_emissao.py:365-413`.
- A medição usa `execute_wrapper`, abrangendo exclusivamente as consultas executadas dentro do derivador real. `app/pautas/tests/test_atomicidade_contador.py:33`.
- O complemento histórico alterna novembro e dezembro, por PK, até atingir 300 derivações ou esgotar o período. Critério adotado para a sonda. Campo de encerramento em `app/chamados/models.py:1991`.

**Aceite:** comparar todas as linhas `DEST` das duas execuções, desconsiderando apenas `consultas=`, exigindo universos iguais, zero erros e ausência de `INCOMPLETO`. Equivalência, volumes efetivos e duração real [nao verificado].

Conteúdo de `r.md` entregue nesta resposta, sob a regra de leitura exclusiva.

## 23/12 08:36 · sessao ea8ba8bea74d · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: verificar concorrencia e concluir sombra/volta | onde: app/chamados/services/disputa_emissao.py:235

1. **Mesma resposta — verde com dados estáveis.** Os filtros permanecem equivalentes. Destinos nulos não entram, destinos repetidos são absorvidos pelo conjunto e o dicionário preserva a ordem de inserção. A consulta dos chamados não tem junção multiplicadora. O desempate, o aviso e o dia devolvido permanecem iguais. `app/chamados/services/disputa_emissao.py:195–266` · `app/chamados/models.py:120`

2. **Instante da leitura — verde sequencialmente.** O juiz do dia percorre caminhos de leitura. Nenhuma gravação de pergunta foi encontrada dentro da derivação. A ocupação renasce a cada chamada, e a emissão grava a primeira pergunta antes da próxima iteração. `app/chamados/juizes.py:51–174` · `app/chamados/services/disputa_emissao.py:208–243,341,479–506`

3. **Concorrência — BLOQUEIA.** A janela de desatualização cresceu para os candidatos posteriores ao primeiro compatível. A emissão principal trava o colaborador antes de derivar. Já o reatamento pela batida deriva antes da trava da costura. Os índices únicos protegem identidades de marco e episódio, sem garantir unicidade por destino e motivo pendente. A costura relê a pergunta e o estado do chamado, sem reconferir essa ocupação. `app/chamados/services/disputa_emissao.py:712–779` · `app/chamados/reconciliador.py:1987–2023,2133` · `app/chamados/services/fio.py:1262–1273,1308–1314` · `app/chamados/models.py:4434–4447`. Duplicação efetiva em produção [nao verificado].

4. **Quem mais lê — verde.** Reatamento e emissão continuam recebendo o par. Dependência externa da quantidade antiga de consultas [nao verificado]. `app/chamados/reconciliador.py:2022` · `app/chamados/services/disputa_emissao.py:442–445`

5. **Testes — fila 1.** M6 morre pelo motivo certo, pois antecipa uma exceção que a guarda evitava. P5 também falha pelo destino indevido, independentemente do dublê. O contraexemplo faltante combina dois chamados compatíveis, primeiro livre e segundo ocupado, exigindo o par exato. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69–88,110–119,213–230` · `x_5_placar.txt:8,14`

6. **Dinheiro.** O diff introduz somente leitura. A costura existente grava a pergunta e acorda células. Divergência financeira ou em competência exportada decorrente da concorrência [nao verificado]. `app/chamados/services/disputa_emissao.py:235–241` · `app/chamados/services/fio.py:1342–1354`

7. **Pouso — BLOQUEIA pelo PRONTO pendente.** RED correto, 273 testes de controle verdes e 12 mutantes mortos (`x_5_placar.txt:1–14`). Falta confirmar a volta, resolver a dúvida concorrente e comprovar na sombra resultados idênticos com pelo menos 7.041 consultas a menos [nao verificado]. `CLAUDE.md:166–177` [nao verificado]

## 23/12 08:34 · sessao dd7a3f1407a0 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: medir e fechar contrato de cadastro | onde: app/docs/BACKLOG.md:3003

A INTERVALO-PRE-ASSINALADO-CONTRATO fechou em 23/12. `app/docs/BACKLOG.md:2955`  
A identificação Git da cópia como main está [nao verificado].

### Entrada de obra

| Item | Ainda existe? | Quem sente e efeito | Saída 7b | Cruzamento |
|---|---|---|---|---|
| 1. Dia 0/00 | Sim. `app/escala/models.py:705` | Cadastro. 0/407 tipos com colisão na medida anterior. Sem dinheiro errado. `app/docs/RELATO.md:8988` | Nada agora. | Entrada da célula. |
| 2. Personalizada | Sim. `app/escala/models.py:781` | Tela/DP. Recusa jornada fictícia. Pessoas [nao verificado]. | Validação pelo horário real do dia. | Modelo hospeda juiz da célula. `app/core/juizes.py:192` |
| 3. Minutos divergentes | Sim. `app/ponto/juiz_batida.py:153-185` | Folha. Pode alterar indenização. Pessoas e valores [nao verificado]. `app/docs/RELATO.md:6829` | Caso na bateria v3 e medida. | `app/ponto/turnos.py:1583`. DIA-DA-BATIDA-JUIZ-UNICO, `app/docs/BACKLOG.md:1943`. |
| 4. Legado impede edição | Sim. `app/escala/models.py:356`, `app/chamados/services/limbo_folgas.py:76-87` | DP. Impede aceite. Dois colabs ligados a tipo irregular na medida anterior. Edições recusadas [nao verificado]. `app/docs/RELATO.md:6466,8268` | Lista ao DP e correção cadastral. | Aceite também consta na O121 F2. `app/docs/BACKLOG.md:1415` |
| 5. Lista só piso 60 | Sim. `app/relatorios/pendencias.py:138` | DP. Omissão na lista, sem escrita financeira direta. Pessoas [nao verificado]. | Lista ao DP. Escopo de 60 deliberado. `app/docs/RELATO.md:9400` | Validação existente. |
| 6. Ajuste automático | Sim. `app/escala/management/commands/ajustar_escalas_auto.py:95` | DP. Recusa interrompe lote; ajustes anteriores podem permanecer aplicados. Pessoas [nao verificado]. | Lista ao DP pelo DRY. | Derivação e regeneração da célula. `app/escala/services/escala_auto_executor.py:101-114` |
| 7. Cópia perde indenizável | Sim. `app/escala/services/cadastro_tipo.py:391-413` | Cadastro e folha. Pode alterar dinheiro futuro. Pessoas [nao verificado]. `app/docs/LEIS.md:79` | Preservar a escolha na origem. | Entrada do juiz da ata. `app/ponto/juiz_batida.py:438` |
| 8. ERROR como prova | Histórico confirmado. Erro atual [nao verificado]. `app/docs/RELATO.md:6747` | Certificação. Efeito no produto [nao verificado]. | Nada próprio. RED pela regra. `CLAUDE.md:169-176` | [nao verificado] |
| 9. Smoke de 1 s | Sim. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:78,145` | Teste. Sem efeito financeiro. | Nada. Saldo já aceito. `app/docs/BACKLOG.md:3005` | Instrumento. |
| x₂. Aviso da base | Ausente. `app/escala/services/cadastro_tipo.py:302-309` | Tela/DP. 36/242 tipos, 41 colabs nas comps 10/11. Efeito financeiro [nao verificado]. `app/docs/RELATO.md:9135` | Aviso que permite salvar. `app/docs/RELATO.md:15305` | Juiz existente `app/escala/servico_jornada.py:159`. |

### 1. Fatia escolhida — cadastro (2, 7 e x₂)

| Arquivo | Regra e RED | Mutante |
|---|---|---|
| `app/escala/models.py:758-835` | Personalizada seg. 06–10, ter. 15–19, pausa zero: aceita. Dia real acima de 6 h com pausa 59: recusa. | Restaurar piso sobre envelope fictício ou dispensar piso do HPD. |
| `app/escala/services/cadastro_tipo.py:391-413` | Cópia preserva `True` e `False`, inclusive indenizável com pausa inferior a 60. | Omitir a flag. |
| `app/escala/views_wizard.py:110-126` | Avisar divergência nos dois sentidos pelo juiz existente. Vão 120/121, concordância, noturno legítimo e legado. | Omitir aviso, inverter comparação ou recusar noturno legítimo. |

**Teto proposto:** uma fatia, duas voltas. Mão única por `models.py`. `bin/mao_unica.py:31-34`. Sem necessidade de editar os três arquivos da O121 pelo recorte acima.

### 2. Medida antes do construtor

- **Cadastro:** todos os tipos e vínculos vigentes, `TipoEscala.violacoes_intervalo_piso_legal()` e `piso_intervalo_art71()`. Contar falsas recusas da personalizada, legado e piso 15. `app/escala/models.py:6,830`, `app/escala/alimentacao.py:227`.
- **Ajustes e cópias:** `dry_da_frota()`, propostas automáticas e tipos indenizáveis vinculados. A cópia histórica não registra diretamente o original. Perda efetiva [nao verificado]. `app/escala/services/escala_auto.py:163`, `app/escala/services/cadastro_tipo.py:406`.
- **Dinheiro:** universo inteiro das comps 12 e 11, por `universo_da_competencia()`, `janela_fechamento()`, `intervalo_cadastrado()` e `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Colabs, dias, minutos por rubrica e competência. `app/ponto/services/fechamento.py:511,654`, `app/ponto/janelas.py:66`, `app/ponto/juiz_batida.py:136`. Aplicar o limite da entrada. `CLAUDE.md:262-276`.

### 3. Lei

**Nenhuma pergunta nova.** L-031 decide a flag, L-032 a autoridade do intervalo cadastrado e L-091 a geometria. A saída simples já está decidida pela MENOS-E-MAIS. `app/docs/LEIS.md:79,82,126`, `CLAUDE.md:179-183`.

## 23/12 08:33 · sessao c2d617b9da6c · - · - · origem=Ronald (tmux)

| Item | Estado e efeito | Saída e cruzamento |
|---|---|---|
| 0/00 | Existe. Aceita chaves não canônicas. Medida de 0/407 tipos com duplicidade, POST artesanal, sem dinheiro errado. `app/escala/models.py:676–711`, `app/docs/RELATO.md:8988`. | Validação na origem, dispensável como obra isolada. |
| Personalizada | Existe. Menor entrada e maior saída produzem jornada escalar fictícia e recusa indevida. Pessoas [nao verificado]. `app/escala/services/cadastro_tipo.py:63–71,208–221`, `app/escala/models.py:781–789,998–1003`. | Validação pelo HPD real. A mesma cura beneficia a lista DP (`models.py:830–835`). |
| Minutos divergentes | Existe. Uma pausa HPD cai indevidamente no escalar/duração. Pode alterar indenização. Pessoas e dinheiro exportado [nao verificado]. `app/ponto/juiz_batida.py:153–185`, `app/ponto/motor_calculo_v2.py:940–956,2155,3214–3232`. | Caso na bateria v3 e medida. Eventual fatia da DIA, que recebeu os sítios do motor (`BACKLOG.md:1943`). |
| Legado recusando edição | Existe. `full_clean` barra save, aceite devolve recusa ao DP. Dois colaboradores com tipo irregular anteriormente medidos, quantidade de edições impedidas [nao verificado]. `app/escala/models.py:356–360,934–935`, `app/chamados/services/limbo_folgas.py:76–87`, `app/docs/RELATO.md:6466,8268`. | Lista DP e correção do cadastro. O121 F2 também trata aceite de folga (`BACKLOG.md:1415`). |

**RED sugerido para personalizada:** HPD segunda 06–10, terça 15–19, duração zero deve salvar. Dia realmente superior a seis horas, pausa 59, deve recusar. Padrão regular e plantão integral conservam validação. Mutante restaura piso sobre envelope fictício. `cadastro_tipo.py:63–71,208–221`, `models.py:758–835`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:282–321`.

O aviso x2 deve permitir salvar, conforme decisão expressa em `app/docs/RELATO.md:15305`.

**Sonda:** universo completo de tipos com vínculos, competências 12 e 11 via `universo_da_competencia` e `janela_fechamento`, comparar pausas do vínculo com `intervalo_cadastrado`; derivar rubricas por `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)`. `app/ponto/services/fechamento.py:511,654–684`, `app/ponto/janelas.py:66`, `app/escala/alimentacao.py:240`.

L-032 já resolve a autoridade do cadastro e o aval registrado determina que, com dia, sejam lidas as pausas daquele dia. Nenhuma pergunta de lei necessária para esses quatro itens. `app/docs/LEIS.md:82`, `app/docs/RELATO.md:8015`.

_6761 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
