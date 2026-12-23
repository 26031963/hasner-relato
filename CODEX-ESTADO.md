# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 07:47** · publicado em **23/12/2026 07:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 07:47 · sessao 87888f8bab16 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: verificador executar REDs, mutantes e conferir sobreposicao | onde: app/ponto/services/fechamento.py:284

### Entrega

- Recorte da apuração aplicado nas duas lavras. `app/ponto/services/espelho.py:1319`, `app/ponto/services/he_pendente_lavrado.py:87`, `app/ponto/services/cxr_na_lista.py:79`.
- R1, R2 e os seis controles escritos em [test_lavra_da_noite_so_a_competencia.py](ponto/tests/test_lavra_da_noite_so_a_competencia.py:144).
- Sintaxe dos quatro arquivos e aplicabilidade dos sete patches conferidas localmente. Execução dos testes [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=espelho.py:1319, testemunha=autoridade_do_periodo:1034, RED=R1/R2, quem-mais-le=admin, app, PDF, folha e relavra individual, juizes novos=0, padrao=Single Source of Truth.

### D-3, D-4 e D-5

**D-3.** A carga histórica conserva vínculos, células, batidas, feriados, efeitos de ausência e folgas. O builder também conserva seu início de carga. O contexto da FT continua associado ao motor da respectiva fatia. `app/ponto/services/espelho.py:509,1086-1138,1199-1226`, `app/ponto/services/fechamento.py:425-426`.

**Achado pendente:** `_julgados` depende do intervalo da fatia. Uma sobreposição com célula apenas antes da competência pode mudar a cobertura dos dias internos sem célula quando a janela encolhe. A confirmação executada desse caso e sua ocorrência na frota estão [nao verificado]. A resolução reside em arquivo fora do escopo desta construção. `app/ponto/services/fechamento.py:284-335`.

O diff reutiliza as consultas existentes. A contagem efetiva por pessoa, inclusive a recuperação do vínculo na nova borda, está [nao verificado]. `app/ponto/services/fechamento.py:268-278`.

**D-4.** A leitura indica que a régua CCT alcança as rubricas de excedente, noturno e dobra. A pendência integral lê minutos trabalhados, enquanto CXR lê as pontas e marcos. `app/core/regua_cct.py:459-478`, `app/ponto/motor_calculo_v2.py:1726-1746,1810-1883,3231-3239,3543-3569`. Prova executada [nao verificado].

**D-5.** A publicação sem dia continua entrando em `sem_dia`. O contador `fora_da_competencia` pode diminuir pela redução das publicações históricas recebidas, conforme esperado. `app/ponto/services/cxr_na_lista.py:85-111,128-129`.

### Mutantes

| Mutante | Asserção que deve matá-lo |
|---|---|
| M1 — opção ignorada | R1, início das lavras, teste:157 | [nao verificado]
| M2 — default verdadeiro | R1, piso da tela, teste:157 | [nao verificado]
| M3 — perda da foto anterior | R2, 240 minutos e sentido `dia`, teste:172 | [nao verificado]
| M4 — início em D+1 | R1, início da competência, teste:157 | [nao verificado]
| M5 — `periodo_exato` | C5, presença do último dia, teste:244 | [nao verificado]
| M6 — encolhimento dos vínculos | C3, carga do vínculo encerrado, teste:220-221 | [nao verificado]
| M7 — descarte sem dia | C8, total e `sem_dia`, teste:260-262 | [nao verificado]

Morte de cada mutante por execução [nao verificado]. Os patches abaixo passaram em `git apply --check` sobre a cópia construída.

**M1**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1316,9 +1316,6 @@
         vis_ini, vis_fim = apur_ini, ate_ontem(apur_fim, hoje=hoje)
     else:
         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
-        if inicio_na_competencia:
-            carga['inicio_carga'] = vis_ini
-            vis_ini = apur_ini
     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim, **carga)
     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
```

**M2**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1273,7 +1273,7 @@

 def espelho_do_colab(colaborador, hoje: 'datetime.date', apur_ini, apur_fim, *, ano=None,
                      modo_gestor=False, agora, periodo_exato=False, lavratura_parcial: bool = False,
-                     inicio_na_competencia=False):
+                     inicio_na_competencia=True):
     """BUG 139 (14/09): FONTE UNICA do espelho -- a tela do admin e o app do colaborador leem daqui.

     Antes o app montava o proprio motor sobre o MES CIVIL inteiro com a escala do vinculo ATIVO, e contava
```

**M3**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1131,7 +1131,7 @@
     # recebia -- `regua_para` julgava pelo ciclo DESCONHECIDO. Nenhum deles perde resposta.
     esc = vinculo_do_dia(colaborador.pk, fim, _escalas, celulas=_celulas)
     tipo_escala = esc.tipo_escala if esc else None
-    _folgas = _folgas_per([_e.pk for _e in _escalas], inicio_carga, fim)
+    _folgas = _folgas_per([_e.pk for _e in _escalas], ini, fim)
     _ef_aus = _efeitos_aus(colaborador, inicio_carga, fim)
     inicio_previsto = max(inicio_carga, ini - _dt.timedelta(days=1))
     _previstas = _prev_per(_escalas, inicio_previsto, fim, celulas=_celulas, folgas=_folgas,
```

**M4**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1318,7 +1318,7 @@
         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
         if inicio_na_competencia:
             carga['inicio_carga'] = vis_ini
-            vis_ini = apur_ini
+            vis_ini = apur_ini + datetime.timedelta(days=1)
     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim, **carga)
     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
```

**M5**

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -84,5 +84,5 @@
     no evento (`minutos_fora_por_dia`). Dois filtros da mesma janela divergem no dia em que um deles mudar."""
     from ponto.services.espelho import espelho_do_colab
     esp = espelho_do_colab(colaborador, fim, ini, fim, ano=ano, agora=agora,
-                           inicio_na_competencia=True)
+                           periodo_exato=True)
     return [(dd, d) for d in (esp.get('dias') or []) for dd in (data_do_dia(d),) if dd is not None and ini <= dd <= fim]
--- a/app/ponto/services/cxr_na_lista.py
+++ b/app/ponto/services/cxr_na_lista.py
@@ -76,7 +76,7 @@
                 try:
                     c = Colaborador._base_manager.select_related('empresa').get(pk=pk)
                     esp = espelho_do_colab(c, hoje, ini, fim, agora=agora,
-                                           inicio_na_competencia=True)
+                                           periodo_exato=True)
                     publicados = getattr(esp.get('resultado'), 'dias_cadastro_x_realidade', None) or [] [nao verificado]
                     ins = None
                     for x in publicados: [nao verificado]
```

**M6**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1117,7 +1117,7 @@
     # O VINCULO DO DIA PODE ESTAR FORA DA JANELA e a celula o nomeia (O69, 26/09): aqui as celulas ja
     # estao carregadas ANTES, entao a geradora entra pela PORTA (`mais=`) -- e nao pelo remendo que o
     # PDF ainda carrega por ter a ordem invertida (lapide em `pdf_espelho.py:304-318`).
-    _escalas = sorted(_esc_per(colaborador.pk, inicio_carga, fim,
+    _escalas = sorted(_esc_per(colaborador.pk, ini, fim,
                                mais={g for g in (getattr(c, 'escala_geradora_id', None)
                                                  for c in _celulas.values()) if g}),
                       key=lambda _e: _e.data_inicio)
```

**M7**

```diff
--- a/app/ponto/services/cxr_na_lista.py
+++ b/app/ponto/services/cxr_na_lista.py
@@ -85,6 +85,8 @@
                         it = {'colab': pk, 'empresa': emp.pk, 'competencia': comp, 'data': None, 'ec': None,
                               'template_id': None, 'dono': None}
                         it.update({k: _txt(x.get(k)) for k in _CAMPOS_DO_MOTOR if x.get(k) is not None})
+                        if x.get('dia') is None:
+                            continue
                         if x.get('dia') is not None:
                             d = x['dia'] if isinstance(x['dia'], datetime.date) else \
                                 datetime.date.fromisoformat(str(x['dia'])[:10])
```

### Portão pendente

RED na BASE, controles, suíte inteira, mutantes executados, censo, igualdade integral das duas lavras, ganho de tempo e opus final [nao verificado]. [nao verificado]

**Pouso depende da conferência do achado D-3 pelo verificador.** `app/ponto/services/fechamento.py:284-335`.

## 23/12 07:34 · sessao b1d977c16f6c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: resolver D-5 | onde: app/ponto/services/cxr_na_lista.py:84

### D-5 — condição de parada

O recorte elimina publicações históricas sem dia exigidas pelo brief.

- O motor pode publicar `dia=None` quando a entrada não consta do mapa do juiz. `app/ponto/motor_calculo_v2.py:2385`
- A janela menor impede a apuração dos períodos anteriores, antes mesmo de calcular sua pontualidade. `app/ponto/motor_calculo_v2.py:2848`
- A lavra atual conserva itens sem dia, inclusive na contagem. O selo exige essa publicação. `app/ponto/services/cxr_na_lista.py:84-110,127` e `app/ponto/tests/test_cxr_tela_le_o_motor.py:208-218`

Preservar as folgas e os vínculos é insuficiente para recuperar essa publicação histórica. A existência de ocorrências concretas na frota está [nao verificado].

O contador `fora_da_competencia` pode diminuir, conforme esperado. `app/ponto/services/cxr_na_lista.py:95-97`

### D-3 — alimentação

- **Vínculos e folgas.** Exigem a carga histórica, inclusive as células que nomeiam vínculos geradores. `app/ponto/services/espelho.py:1108-1131,1223-1253`
- **Células.** Podem afetar a atribuição na borda pela alimentação da geometria. `app/ponto/services/fechamento.py:355-389`
- **Ausências e feriados.** A cobertura é resolvida por data. `app/ponto/turnos.py:2872-2926` e `app/core/feriados.py:135-169`
- **Contexto da folga trabalhada.** Associado ao período e ao motor da respectiva fatia. `app/ponto/services/fechamento.py:425-426`

Equivalência integral [nao verificado].

### D-4 — régua CCT

Nenhuma dependência direta dos parâmetros convencionais foi encontrada nos campos-alvo. Os minutos trabalhados são registrados antes da conversão noturna. `app/core/regua_cct.py:459-478` e `app/ponto/motor_calculo_v2.py:3231-3239,3691-3696`

Resultado executado [nao verificado].

### Encerramento

**LEI-AKITA** — juízes novos=0, padrão=Single Source of Truth. `app/ponto/services/cxr_na_lista.py:8-20`

Quem mais lê — espelho admin, app, PDF, folha e relavra individual. `app/ponto/views.py:164`, `app/api/views.py:1314`, `app/relatorios/pdf_espelho.py:240`, `app/folha/porta_export.py:545`, `app/ponto/services/he_pendente_lavrado.py:300`

Construção interrompida pelo portão D-5. Cópia limpa conforme `git status --short`.

Pendentes cura, REDs, controles, patches dos sete mutantes, suíte, censo, igualdade da frota e verificação final [nao verificado]. [nao verificado]

## 23/12 07:32 · sessao e97642c0c7af · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: vermelho | proximo: pergunta ao Ronald | onde: CLAUDE.md:280

## 1. MESMA CLASSE? SIM.

- **x_1, B1/B3:** “cadastro e encerrar o fio sem corrigir a célula” e “regeneração usa a resposta antiga”. `app/ponto/services/declarar_dia.py:217-240`, `app/ponto/portas/celula.py:251-375`.
- **x_3, §6:** “Mesmo quando a regeneração encontra a entrega e barra a célula, a declaração contabiliza o dia como feito”. `app/ponto/services/declarar_dia.py:182-194`.
- **x_4, bloqueio 1:** “A inversão do aceite é herdada.” `app/ponto/portas/celula.py:285-297`.

A classe reincidente é a integração entre cadastro, proteção da célula e escritores concorrentes. `CLAUDE.md:221-225`.

## 2. Julgamento dos bloqueios

| Bloqueio | Origem, contrato e consequência | Ordem operacional |
|---|---|---|
| **B1 — bloqueia** | Nasce na K1 mesmo sem concorrência. K6 recusaria pelo literal `Declare a folga avulsa`. Com marca, o aceite comum chega a `feitos.append(dia)`, grava folga e fecha pergunta com célula divergente. Fora do saldo K1-6. `app/ponto/services/declarar_dia.py:114-117,191,223-240`, `app/chamados/services/validacao.py:597-612`. | Gestor valida pelo cartão. Fila vazia é insuficiente. Evitar o aceite comum durante toda a marca evita esse caminho. `app/chamados/views.py:515-534`. |
| **B2 — bloqueia** | Nasce na K1. O TXT tinha `LOCK TABLE ... IN SHARE MODE`. A marca escreve outra tabela. O consumidor pode gravar `DecisaoHE.NAO` depois da marca. A própria porta declara `nao move dinheiro`. HE está fora da enumeração K1-6. `app/ponto/portas/he.py:336-340,389-410`, `app/folha/services/competencia_paga.py:128-140`. | Esvaziar a fila e garantir ausência de novos consumidores durante os três POSTs elimina a corrida. `app/chamados/reconciliador.py:1713-1718`. Garantia operacional [nao verificado]. |
| **B3 — herdado, saldo K1-6** | Mesma janela do TXT descrita em x_3 §6. `_exp` antecede a transação. Pode mudar `trabalha`, DNA e geradora. A nova marca amplia o alcance dessa corrida. `app/ponto/portas/celula.py:251-300,354-375`. | Marcar sem regeneração, edição ou reversão concorrente. Alteração de vigência também dispara regeneração. `app/escala/signals.py:57-75`. Sem comprovar essa ordem, a dúvida bloqueia o pouso integral. `CLAUDE.md:171`. |
| **B4 — bloqueia** | Seria possível com TXT invalidado sem substituto, mas o produtor localizado fornece substituto. A K1 introduz o desfazimento ordinário pela tela. Perde-se a oportunidade de decisão automática de HE. `app/folha/management/commands/regerar_txt_dominio.py:127`, `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1732`. Fora de K1-6. | Só dispara ao desfazer. Outubro já está fora do vigia de hoje/ontem. A decisão manual pela Gestão HE pode recuperar o caso, havendo retrato. `app/ponto/services/vigia_de_hora.py:23-32`, `app/ponto/views.py:556-623`. |

O contrato é literal: “As travas do publicador, do fechamento, da reata e da regeneracao ficam de fora”. `x_6_contrato_k1.md`, K1-6. [nao verificado]

Ocorrência efetiva de B1–B4 e dinheiro errado atribuível a eles [nao verificado].

## 3. QUANTO AFETA

O dado fornecido registra 965 chamados vivos, 499 em cobrança e 116 pessoas. Esses totais medem o caso de origem da K1. Colabs, dias e minutos específicos de B1/B4 [nao verificado].

Sonda para `bin/sonda_leitura.sh`, comparando 09 e 10, com minutos previstos para B1 e minutos efetivamente fora da janela para B4. `app/escala/utils.py:2427-2478`, `app/ponto/services/ponta_pequena.py:39-85`, `bin/sonda_leitura.sh:4-5`.

```python
from collections import defaultdict
from datetime import timedelta
from django.apps import apps
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Empresa, Colaborador
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.juizes import pergunta_respondida
from chamados.services.fio import chamado_que_lista
from chamados.services.validacao import _e_aceite_de_folga
from chamados.reconciliador import eventos_pendentes, filtro_evento_morto
from escala.models import CelulaDia, EventoCelula
from escala.utils import minutos_previstos_do_dia
from folha.export import janela_competencia, competencia_entregue
from holerite.models import Holerite
from ponto.services.declarar_dia import checar_declaracao
from ponto.services.ponta_pequena import motivo_de_nao_decidir, minutos_do_dia
from ponto.portas.he import acima_do_limite
from ponto.turnos import dia_encerrado

def imprimir(rotulo, pares):
    ids = {cid for cid, d in pares}
    print(rotulo, len(ids), len(pares), sum(pares.values()),
          ",".join(f"col{cid:03d}" for cid in sorted(ids)))

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    agora = timezone.now()
    hoje = timezone.localdate()
    Marca = apps.all_models["folha"].get("competenciapagaforadosistema")
    tem_marca = Marca and Marca._meta.db_table in connection.introspection.table_names()

    for e in Empresa.objects.filter(pk__in=(2, 3, 4)):
        for mes in (9, 10):
            tri = (e.pk, mes, 2026)
            ini, fim = janela_competencia(e, mes, 2026)
            txt = bool(competencia_entregue(*tri))
            qs = PerguntaDisputa.objects.filter(
                disputa__colaborador__empresa=e,
                disputa__fechada_em__isnull=True,
                data_evento__range=(ini, fim))
            cols = Colaborador.objects.filter(empresa=e).select_related("empresa")
            marcas = list(Marca.objects.filter(
                empresa=e, mes=mes, ano=2026)) if tem_marca else []
            print("UNIVERSO", tri, ini, fim, "perguntas", qs.count(),
                  "colabs", cols.count(), "TXT", txt,
                  "marcas", len(marcas) if tem_marca else "sem_tabela")

            g, cache = defaultdict(dict), {}
            for p in qs.iterator():
                c, d = p.disputa.colaborador, p.data_evento
                l = DecisaoPergunta.composta(p)
                if (l.validada_em or p.encerrada_no_desligamento()
                    or not chamado_que_lista(p) or not pergunta_respondida(l)
                    or not _e_aceite_de_folga(p)):
                    continue
                if not checar_declaracao(
                    colaborador=c, dias=[d], tipo="folga")["aceitos"]:
                    continue
                if txt or Holerite.objects.filter(
                    colaborador=c, competencia_mes=mes,
                    competencia_ano=2026, lote__publicado_em__isnull=False).exists():
                    continue
                cel = CelulaDia.objects.filter(colaborador=c, data=d).first()
                if cel is None or (cel.origem == "gerada" and cel.trabalha):
                    g["B1_candidato"][c.pk, d] = minutos_previstos_do_dia(c, d)

            for c in cols.iterator():
                for d in CelulaDia.objects.filter(
                    colaborador=c, data__range=(ini, fim),
                    veredito__isnull=False).values_list("data", flat=True):
                    if motivo_de_nao_decidir(c, d, agora, memo={tri: txt}):
                        continue
                    m = minutos_do_dia(c, d, agora, cache=cache)
                    if m <= 0 or acima_do_limite(m, e.limite_decisao_he_min):
                        continue
                    k = (c.pk, d)
                    g["B4_elegivel"][k] = m
                    if eventos_pendentes().filter(colaborador=c, data=d).exists():
                        continue
                    g["B4_sem_pendente"][k] = m
                    if d < hoje - timedelta(days=1):
                        g["B4_fora_horizonte"][k] = m
                    u = EventoCelula.objects.filter(
                        colaborador=c, data=d).exclude(
                            filtro_evento_morto()).order_by("-criado_em").first()
                    if u and u.processado_em and dia_encerrado(c, d, agora=u.criado_em):
                        g["B4_vigia_dispensa"][k] = m
                        if any(x.marcado_em <= u.processado_em and
                               (not x.desfeito_em or u.processado_em < x.desfeito_em)
                               for x in marcas):
                            g["B4_baixa_na_marca"][k] = m
            for rotulo in ("B1_candidato", "B4_elegivel", "B4_sem_pendente",
                           "B4_fora_horizonte", "B4_vigia_dispensa",
                           "B4_baixa_na_marca"):
                imprimir(rotulo, g[rotulo])
```

São candidatos contrafactuais. A retenção de eventos é de sete dias. Causalidade histórica, falsos positivos e negativos e execução da sonda [nao verificado]. `app/chamados/reconciliador.py:1543,1740`.

## 4. DECISÃO — PERGUNTA AO RONALD

O teto acabou. `x_6_contrato_k1.md`, APETITE. Encerrar com lista ao DP deixa sem cumprimento o literal “cadastro pela tela [...] desfazivel pela mesma tela”. `app/docs/CORTES.md:702`. Reduzir exige dispensar parte das decisões K1-2 e K1-5.

**Ronald, qual das duas opções vale?**

- **A — reduzir ao cadastro e à cobrança.** Ficam modelo, admin, K10, espinha de cobrança e marco pago. Saem a marca da proteção K9, do enumerador de células e da recusa automática de HE. Benefício esperado de 499 chamados e 116 pessoas, com três marcas. Exige certificar o recorte e autorizar a redução do contrato. `app/folha/export.py:733-744`, `app/ponto/management/commands/gerar_celulas.py:170-190`, `app/ponto/services/ponta_pequena.py:58-64`, `app/ponto/portas/he.py:396`.
- **B — autorizar uma segunda construção e um verificador**, para cumprir a K1 integral. Mesmo benefício de cobrança, mais as quatro correções abaixo. Impacto adicional [nao verificado].

| Correção mínima | RED | Mutante |
|---|---|---|
| B1 — `_recusa_do_dia` consultar K10 na declaração comum. `declarar_dia.py:114-117`. | POST recusado integralmente, folga/célula/pergunta intactas. | Restituir K6. |
| B2 — `recusar_ponta_pequena` estender a serialização existente à tabela da marca. `he.py:389-396`. | Marca e recusa concorrentes, em duas conexões. | Retirar a proteção da marca. |
| B3 — serializar antes de consultar K9 nas três portas. `celula.py:251-300,738-760,1393-1416`. | Marca vence, célula intacta. | Reutilizar a resposta anterior. |
| B4 — `desfazer` restaurar o sinal elegível pela porta existente. `competencia_paga.py:149-164`, `celula.py:1554`. | Evento baixado durante marca, desfazimento e decisão única. | Suprimir a reemissão. |

Todas essas curas exigem autorização para outra construção. `CLAUDE.md:231-233,277-283`. Certificação concorrente das soluções [nao verificado].

## 5. Órfãos próprios da K1

Confirmadas as seis sobras de x_2 §6, com os respectivos literais:

- `empresas_exportadas_no_escopo` — `app/chamados/views_cobrar.py:96`.
- `competencia_entregue, K6` — `app/chamados/services/fio.py:1733-1734`.
- `K6 ate 2 leituras` — `app/chamados/services/tarefa_do_dia.py:549`.
- `anterior enquanto nao exportada` e `juiz K6` — `app/ponto/management/commands/recusar_ponta_pequena.py:34,55`.
- `JUIZ (K6` — `app/ponto/management/commands/gerar_celulas.py:155,209`.
- `esta competencia foi exportada?` — `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:11-12`.

Outras referências antigas a corrigir em `app/chamados/management/commands/backfill_fio_morto_e4b.py:27`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:12` e `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:388`.

São sobras de prosa. Outros órfãos efetivos pela L-111 [nao verificado]. `app/docs/LEIS.md:139`.

Nenhum arquivo alterado. Houve um desvio da dieta na leitura delegada de `app/chamados/services/validacao.py:511-644`.

## 23/12 07:31 · sessao c6e88a0b2c48 · - · - · origem=Ronald (tmux)

- **B2:** nasce na K1. O TXT estava serializado por `LOCK TABLE ... IN SHARE MODE`, mas a marca é gravada em outra tabela (`app/ponto/portas/he.py:389-410`, `app/folha/services/competencia_paga.py:128-140`). O consumidor real pode gravar recusa depois da marca. Perde-se a regra de parar o automatismo, sem mudança de dinheiro por essa recusa (`app/ponto/portas/he.py:336-340`). Fila vazia mais ausência de novos eventos durante a marcação evita a corrida. K1-6 não inclui a porta de HE (x_6, decisões). Bloqueia pela regressão (`CLAUDE.md:166-170`).

- **B4:** o defeito abstrato existiria na invalidação de TXT sem substituição, mas o único chamador produtivo localizado sempre fornece substituto (`app/folha/models.py:173-200`, `app/folha/management/commands/regerar_txt_dominio.py:127`). Desfazer pela tela introduz caminho produtivo novo, sem recuperar os eventos baixados (`app/folha/admin.py:49-56`, `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1732`). Perde-se uma oportunidade de recusa automática, não dinheiro. Outubro está fora do horizonte hoje/ontem (`app/ponto/services/vigia_de_hora.py:23-32`). Não desfazer evita o disparo, mas a reversibilidade é obrigatória (`app/docs/CORTES.md:702`). A recusa manual pela Gestão HE é possível se existir retrato (`app/ponto/views.py:556-623,900-960`). K1-6 não abrange desfazimento (x_6, decisões). Bloqueia pela regressão.

- **Medida:** sonda B4 remetida ao coordenador, usando a competência real, a elegibilidade do consumidor, minutos reais e eventos retidos (`app/ponto/services/ponta_pequena.py:39-85`). Retenção de sete dias limita a atribuição histórica (`app/chamados/reconciliador.py:1543,1740`). Magnitude real [nao verificado].

- As curas concorrentes e a recuperação de evento demandariam nova construção e verificação comportamental, fora do teto consumido (`CLAUDE.md:231-233`, x_6, APETITE). Nenhum arquivo alterado.

## 23/12 07:31 · sessao 4a00dcf85dd6 · - · - · origem=Ronald (tmux)

**Órfãos:** os seis apontamentos de x_2 foram confirmados literalmente, incluindo uma segunda referência indevida ao K6 em `app/ponto/management/commands/gerar_celulas.py:209`. Outras referências desatualizadas estão em `app/chamados/management/commands/backfill_fio_morto_e4b.py:27`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:12` e `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:388`.

São sobras de documentação. As funções novas possuem chamadores. Outros órfãos efetivos pela L-111 [nao verificado]. `app/docs/LEIS.md:139`, `app/folha/services/competencia_paga.py:30,52,65,123-162`, `app/folha/admin.py:52-54`.

Sonda B1 entregue ao agente principal, utilizando a janela real, resposta composta, declaração seca e minutos previstos. Incidência e minutos [nao verificado].

Nenhum arquivo criado, editado ou apagado. Uma janela de leitura excedeu a dieta sem justificativa prévia, `app/chamados/services/validacao.py:511-644`.

## 23/12 07:31 · sessao e2eae5117295 · - · - · origem=Ronald (tmux)

**B1 — bloqueia.** A mesma classe de meia-escrita de x_3 §6, agora possível sem corrida. O TXT vigente é recusado em `app/ponto/services/declarar_dia.py:114-117`, mas a marca ativa bloqueia a célula pelo K9 (`app/ponto/portas/celula.py:354-358`). A declaração aceita os impedimentos e conta `feitos.append(dia)` (`app/ponto/services/declarar_dia.py:182-194`), fechando fio e pergunta (`:235-240`, `app/chamados/services/validacao.py:597-612`). A porta contratava literalmente “As tres partes sao UM ato” (`app/escala/folgas.py:503-509`). A produção alcança essa sequência pelo POST do gestor (`app/chamados/views.py:515-534`). Desfazer a marca não restaura a pergunta nem a célula, e repetir o aceite encontra uma folga pronta (`app/folha/services/competencia_paga.py:155-164`, `app/chamados/services/validacao.py:557-581`). Incidência [nao verificado].

Menor cura em `_recusa_do_dia`, `app/ponto/services/declarar_dia.py:114-117`, consultar K10 na declaração comum, preservando ato humano. RED marca sem TXT e aceite pelo POST recusado integralmente. Mutante restitui K6. Arquivo fora do contrato x_6, portanto exige outra construção autorizada.

**B3 — corrida herdada, ampliada pela K1.** x_3 §6 já documentava leitura anterior à entrega e escrita posterior com a resposta antiga. `_exp` antecede o atomic, e a aquisição condicional de Empresa não o reconfirma (`app/ponto/portas/celula.py:251-300`). Alterar vigência dispara regeneração (`app/escala/signals.py:57-75`), podendo reescrever trabalha, DNA e geradora (`app/ponto/portas/celula.py:354-375`). Edição e reversão têm janelas equivalentes (`:738-760`, `:1393-1416`). Está no saldo expresso K1-6. Marcar sem escritores concorrentes elimina esse intercalamento específico. Fila vazia isoladamente não garante isso. Ocorrências e efeitos financeiros [nao verificado].

Se exigida a cura, antecipar a serialização Empresa → Colaborador à consulta K9 nas três portas e conservar a trava até a escrita. RED concorrente em que marca vence e célula permanece intacta. Mutante mantém `_exp` anterior. Trabalho fora do teto e do escopo escrito, sujeito ao PRINCIPIO (`CLAUDE.md:166-178`).

## 23/12 07:26 · sessao 872ead200c10 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir os quatro bloqueios, medir na sombra e rodar a suite certificada | onde: app/ponto/services/declarar_dia.py:217

## 1. Regra e confronto dos leitores

Pelo CORTE-LU2-06-PAGA, a marca representa pagamento por empresa e competência. Pela GUARDA-10-B, a 10 continua recalculável e a 09 conserva sua proteção. `app/docs/CORTES.md:702`, `app/docs/PROMPTS.md:2967`.

| Leitor | Regra exigida | Resultado encontrado |
|---|---|---|
| Cobrança em massa | Excluir paga, identificar motivo e destino DP. | Conforme. `app/chamados/views_cobrar.py:100-128` |
| Cobrança individual | Mesma exclusão, preservando autorização e throttle. | Conforme. `app/chamados/views_cobrar.py:24-65` |
| Vigia do fio | Passivo pago pertence ao DP. | Destino correto, rótulo incorreto. `app/chamados/services/vigia_fio.py:827-835` |
| Tarefa do dia | Veto na extensão automática, preservando as tarefas do colaborador. | Conforme. `app/chamados/services/tarefa_do_dia.py:612-686` |
| Cartório | Respeitar as fronteiras existentes, agora alimentadas pelo K10/K9. | Conforme no caminho ordinário travado. `app/ponto/services/cartorio.py:1083-1099,1313-1330,1426-1434` |
| Célula | K9 protege a competência paga ou com holerite próprio publicado. | Proteção incompleta nas escritas e corridas descritas abaixo. `app/ponto/portas/celula.py:251-254,738-760` |
| Gerador | Incluir marca ativa nas janelas protegidas. | Enumerador conforme, aplicação incompleta. `app/ponto/management/commands/gerar_celulas.py:170-190` |
| HE | Excluir anterior paga, corrente paga da Central e vetar recusa automática. | Leitura conforme, escrita e desfazimento incompletos. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/gestao_he.py:477-480`, `app/ponto/portas/he.py:370-410` |
| Abandono | Vetar somente o alcance adicional. | Conforme, sob trava de Empresa. `app/ponto/management/commands/marcar_abandono_provisorio.py:77-105` |
| Pautas | Encaminhar ao DP, identificando a fonte verdadeira. | Parcial. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-151`, `app/chamados/services/fabrica_da_celula.py:270-286` |
| Marcos | `paga` pelo K10, `exportada` pelo K6, holerite como evidência independente. | Conforme. `app/ponto/services/fechamento.py:1920-1937` |

## 2. BLOQUEIOS

### B1 — Aceite de folga pode gravar cadastro e encerrar o fio sem corrigir a célula

**Produtor real:** validação pelo cartão do chamado. `app/chamados/views.py:515-534`.

A sequência possível, com marca ativa e sem TXT, é a seguinte.

1. A validação comum chama `validar_pergunta` sem `ato_humano=True`. `app/chamados/services/acoes_disputa.py:27-31`.
2. A guarda de declaração da folga consulta exclusivamente K6 e permite a operação. `app/ponto/services/declarar_dia.py:108-127`.
3. A porta grava `FolgaDia`. `app/escala/folgas.py:526-536`.
4. A regeneração consulta K9 e pula a célula paga. `app/ponto/portas/celula.py:251-254,354-358`.
5. A declaração aceita os impedimentos como informação, fecha o fio e pode retornar sucesso. A validação fecha também a pergunta. `app/ponto/services/declarar_dia.py:179-194,221-240`, `app/chamados/services/validacao.py:597-612`.

**BLOQUEIA.** A marca introduz uma combinação nova de foto cadastrada, célula preservada e pergunta encerrada. A mesma operação precisa decidir integralmente o dia ou recusar integralmente o ato. Valor monetário afetado e quantidade de casos em produção [nao verificado].

### B2 — A recusa automática de HE pode atravessar a marcação

**Produtor real:** consumidor de eventos de célula, executado a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1713-1718`.

A porta automática toma a trava de Empresa somente nas competências integrantes da `GUARDA_COMPETENCIA`. A 10 está fora dessa guarda. `app/ponto/portas/he.py:151-167`, `app/ponto/services/fechamento.py:39-53`.

Na 10, portanto:

- A HE trava o colaborador, consulta K10 e encontra competência aberta. `app/ponto/portas/he.py:370-396`.
- O admin pode adquirir a trava de Empresa e concluir a marcação. `app/folha/services/competencia_paga.py:128-140`.
- A HE prossegue e grava `DecisaoHE.NAO`. A trava SHARE utilizada protege `ExportacaoDominio`, enquanto a marca é escrita em outra tabela. `app/ponto/portas/he.py:389-410`.

**BLOQUEIA.** Existe uma ordem de execução em que a decisão automática é gravada depois da marcação concluída. O consumidor já possui a trava de colaborador, portanto a correção deve respeitar a ordem Empresa → Colaborador. Ocorrência efetiva e diferença monetária [nao verificado].

### B3 — A proteção K9 da regeneração pode vencer antes da escrita

**Produtor real:** regeneração disparada pela alteração da vigência do vínculo. `app/escala/signals.py:57-75`.

A porta calcula `_exp` antes do seu bloco transacional. A aquisição posterior de Empresa, quando necessária por cobrança, não reconfirma esse conjunto. `app/ponto/portas/celula.py:251-254,270-300`.

Se a marca for concluída nesse intervalo, a regeneração usa a resposta antiga e pode alterar `trabalha`, DNA e geradora de uma célula agora protegida por K9. `app/ponto/portas/celula.py:354-375`.

A edição e a reversão têm a mesma janela entre consultar a proteção e escrever. `app/ponto/portas/celula.py:738-760,1393-1416`.

**BLOQUEIA.** A nova proteção da competência paga admite escrita posterior à conclusão do cadastro. Colaboradores atingidos em produção [nao verificado].

### B4 — Desfazer a marca pode deixar HE elegível sem evento para decidir

**Produtores reais:** consumidor de eventos e vigia de hora. `app/config/crons.py:402,429`.

Com a marca ativa, o consumidor encontra `MOTIVO_PAGA`, pula a decisão e posteriormente baixa o evento como processado. `app/ponto/services/ponta_pequena.py:58-64,99-102`, `app/chamados/reconciliador.py:1717-1718,1731-1732`.

Ao desfazer, o K10 volta a responder aberta, porém a porta de desfazimento apenas inativa a marca e grava auditoria. `app/folha/services/competencia_paga.py:149-164`.

O vigia considera também eventos já processados como eventos que não morreram. Se o evento anterior nasceu depois do encerramento do dia, dispensa nova emissão. `app/chamados/reconciliador.py:1585-1588`, `app/ponto/services/vigia_de_hora.py:108-125`.

**BLOQUEIA.** O desfazimento pode reabrir a competência sem restaurar a oportunidade de decisão automática já consumida. A recuperação depende de outro evento ou da evolução do horizonte do vigia. Casos reais [nao verificado].

## 3. FILA

1. **F1 — Pagamento externo identificado como exportação.** A fábrica de perguntas passou a encaminhar limbo pago ao DP, mas escreve a pauta com o título `LIMBO EM COMPETENCIA EXPORTADA` e afirma que a competência foi entregue. O vigia também soma a marca em `exportada`. Produtores reais em `app/chamados/services/fabrica_da_celula.py:216-218,250,281-286`, `app/chamados/management/commands/vigiar_fio_morto.py:234-235`.

2. **F2 — Leitores residuais de competência aberta.** A11, previsto cego e esmeril continuam tratando a marca externa como competência aberta. A foto E4B usa K10 no alcance diário e K6 no mensal. São respostas divergentes na medida, sem efeito financeiro incorreto demonstrado. `app/escala/services/cadastro_realidade.py:679-688`, `app/escala/services/previsto_cego.py:141-149`, `app/ponto/services/esmeril_espelho.py:38-54`, `app/chamados/services/foto_e4b.py:240-256`.

3. **F3 — Diferença devido × pago externo da 10 sem demonstração de destino.** O comando existente de comparação exclui precisamente a competência marcada sem TXT. O corte exige a lista ao DP. A existência de outro produtor dessa lista e dos valores efetivamente pagos fora [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`, `app/docs/PROMPTS.md:2967`.

4. **F4 — Autorização do K10 pendente de registro literal em CORTES.** O juiz está registrado e autorizado em PROMPTS. A frase literal está ausente de CORTES na cópia consultada, enquanto o selo a procura naquele arquivo. `app/core/juizes.py:364-365`, `app/docs/PROMPTS.md:2328`, `bin/tests/test_juiz_novo_tem_corte.sh:37-44`.

5. **F5 — Cobrança concorrente com marcação.** A seleção consulta K10, mas o push posterior utiliza o conjunto anteriormente calculado, sem reconferência. Uma marca concluída nesse intervalo pode deixar passar cobrança. `app/chamados/views_cobrar.py:36-63,98-146`. Ocorrência em produção [nao verificado].

## 4. Competência sem marca

Encontrei as seguintes diferenças deliberadas na volta, mesmo sem marca ativa.

| Caso | Antes → depois | Avaliação |
|---|---|---|
| TXT vigente, cobrança individual | Podia cobrar → exclui. | Exigido pelo portão comum. `app/chamados/views_cobrar.py:34-41` |
| TXT vigente sem holerite | `paga=False` → `paga=True`. | Exigido pelo novo marco. `app/ponto/services/fechamento.py:1926-1937` |
| Holerite publicado sem TXT | `paga=True` → `paga=False`, K9 continua protegido. | Exigido pela distinção das autoridades. `app/folha/export.py:733-744` |
| Corrente exportada, C11 | Reata passa a excluir, lista administrativa permanece incluindo. | Conforme. `app/escala/services/cadastro_realidade.py:644-650,1122-1123` |
| Pauta de folga exportada | Identificação por nome passa a conter PK. | Conforme. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121-127` |

No estado estável, o K6 conserva a eleição pelo maior `(gerado_em, pk)` e exclui o último TXT invalidado. K10 individual e em lote delegam a mesma resposta ao K6. `app/folha/models.py:233-265`, `app/folha/export.py:694-708`, `app/folha/services/competencia_paga.py:30-44,65-90`.

Equivalência integral de respostas na frota sem marca [nao verificado].

## 5. Competência marcada sem TXT — escritores e batida de chão

- A marca e seu desfazimento escrevem o cadastro e a auditoria estrita. `app/folha/services/competencia_paga.py:128-163`.
- A tela e o histórico de exportação continuam dependendo do registro real do TXT. O gerador de TXT usa a própria porta de registro de exportação. `app/folha/views.py:298-302,382-383`.
- A batida de chão segue pelo chokepoint com `autoridade_humana=False`, ficando fora da guarda F6 e chegando ao `create`. `app/ponto/services/triagem_batida.py:713-727`, `app/ponto/registro_batida.py:204-237`.
- O gerador geral ainda admite criar célula ausente ou enriquecer DNA nulo no passado. Esses ramos preexistentes não consultam K9. A existência de dias nesses estados nas competências a cadastrar [nao verificado]. `app/ponto/portas/celula.py:1518-1534`.

A afirmação falsa de entrega encontrada na Pauta DP e os escritores problemáticos estão enumerados em F1 e B1–B4.

## 6. Censo dos leitores diretos que permanecem no K6

Considerando marca ativa e ausência de TXT:

| Sítio | Consequência |
|---|---|
| `app/folha/export.py:771,1123` | Sem TXT vigente para comparação ou matrículas efetivamente entregues. Correto. |
| `app/folha/views.py:383` | Sem registro de exportação. Correto. |
| `app/folha/services/ranking_he.py:89-91` | Ranking permanece parcial. Leitura de lavra. |
| `app/ponto/services/fechamento.py:1664,1770,2349,2446` | Mantém os caminhos de aprovação, restauração, recálculo e efeito mensal aplicáveis à competência sem TXT. |
| `app/ponto/services/veredito_celula.py:292,586,661` | Conserva tratamento específico dos atos humanos que atingem TXT. |
| `app/ponto/services/justificativa.py:341` | Sem relavra especial vinculada ao TXT na saída. |
| `app/ponto/services/flip_batida.py:103-108` | Sem relavra especial por entrega. |
| `app/ponto/services/declarar_dia.py:116` | Permite declaração comum de folga. **B1.** |
| `app/escala/folgas.py:460` | Permite alcance automático posterior, sujeito à guarda K9 da regeneração. |
| `app/escala/folgas.py:863,890-900` | Foto futura pode ser sincronizada; regeneração continua sujeita a K9. Efeito em competências autorizadas [nao verificado]. |
| `app/escala/folgas.py:957,1044-1063` | DIFF sem TXT e recálculo on-line. |
| `app/ponto/services/par_relampago_na_lista.py:202-208` | Marca não configura entrega. Preserva a fronteira específica do TXT. |
| `app/chamados/services/materializacao.py:885,1746` | Preserva BUG-PAR e condição específica de dispensa de F6. |
| `app/chamados/services/passivo_validado.py:144,443-449` | Usa caminho de plantio sem exportação. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532` | Marca não entra na classificação de exportação. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:130` | Sem registro TXT para medir seu hash. |
| `app/chamados/services/foto_e4b.py:256` | Alcance mensal continua K6, embora o alcance diário tenha migrado. **F2.** |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:35-45` | Mantém a fronteira TXT do selo. |
| `app/escala/services/cadastro_realidade.py:681`, `app/escala/services/previsto_cego.py:143`, `app/ponto/services/esmeril_espelho.py:50` | Continuam incluindo a marcada no universo aberto. **F2.** |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-119` | Exclui a marcada da pauta comparativa. **F3.** |

A migração indiscriminada desses K6 quebraria a distinção exigida pela GUARDA-10-B e pelo BUG-PAR. `app/docs/PROMPTS.md:2967`, `app/chamados/services/materializacao.py:872-885`.

## 7. Corrida e guarda financeira

| Operação | Resultado |
|---|---|
| Marcar × desfazer | Ambas serializam pela mesma Empresa. Desfazimento relê o registro indicado. `app/folha/services/competencia_paga.py:128-133,149-159` |
| Marcar × cartório | Caminho ordinário do cartório toma Empresa antes do colaborador. O ramo de ordem inversa admite lavra ordinária sob trava do colaborador. `app/ponto/services/cartorio.py:1063-1099,2453-2475` |
| Marcar × HE automática | Falta serialização na 10. **B2.** `app/ponto/portas/he.py:151-167,370-410` |
| Marcar × nascimento de TXT pela tela | Ambos tomam a trava de Empresa antes da escrita. `app/folha/views.py:125-127,162-164,298-301`, `app/folha/services/competencia_paga.py:128` |
| Desfazer durante consumo de evento | Retorno do predicado é reversível. O efeito da baixa do evento exige correção. **B4.** `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1731-1732` |

**09:** a guarda ainda exige exportação vigente. Uma marca isolada não satisfaz `marcos['exportada']`. A escrita do mensal reconfirma a guarda. `app/ponto/services/fechamento.py:39-53,1902,1926,1959-1963,1124-1148`.

**10:** permanece fora da guarda, inclusive quando marcada. O recálculo continua permitido. `app/ponto/services/fechamento.py:46-53,1959-1963`.

Integridade efetiva do gravado e hashes da 09 [nao verificado].

## 8. Migration 0014 e admin

**Migration**

- A volta para 0013 preserva fisicamente a tabela e o histórico. A reaplicação confere colunas, índice único parcial e três chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A unicidade ativa é garantida no banco por `(empresa, mes, ano)` condicionado a `ativo=True`. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A operação cria tabela nova, com referências à Empresa e ao usuário. Bloqueios efetivos das tabelas referenciadas e duração em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.

**Admin**

- Inclusão e alteração ficam sob as permissões do ModelAdmin. A alteração exige marca ativa. `app/folha/admin.py:12-14,34-35`.
- O motivo é obrigatório no formulário e validado novamente pelo serviço. `app/folha/admin.py:8-9,49-54`, `app/folha/services/competencia_paga.py:124-127,146-148`.
- Exclusão pela tela é recusada. Empresa, mês, ano, autoria e demais campos históricos ficam somente para leitura na alteração. `app/folha/admin.py:19-38`.
- Um admin com permissão global de alteração pode desfazer marca criada por outro responsável. A autorização específica por empresa ou autoria [nao verificado]. `app/folha/admin.py:27-35,49-56`.
- Ambos os atos efetivos têm autoria, motivo, antes/depois e auditoria estrita no mesmo atomic. `app/folha/services/competencia_paga.py:128-164`.

## 9. Próximo

Corrigir B1–B4. Na medida da sombra, verificar os conjuntos antes, depois e após desfazer, incluindo a diferença contra os 1.134 chamados e 620 colaboradores e a integridade da 09. `app/docs/CORTES.md:702`.

A sombra e a suíte certificada permanecem pendentes, conforme o dado fornecido. Ocorrências e magnitudes dos quatro bloqueios em produção [nao verificado]. [nao verificado]

Revisão exclusivamente por leitura. O hash Git da cópia [nao verificado], pois o diretório fornecido não contém metadados Git acessíveis. Nenhum arquivo criado, alterado ou apagado.

## 23/12 07:26 · sessao 15909582aad5 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval F-H-B, manter os 7 sitios J e conferir a medida do ensaio | onde: app/docs/CORTES.md:1212

## 1. Encerramento das causas F, H e B

**Verde.** O DIA-POR-CAUSA-V3 substituiu expressamente o OBJETIVO e o PRONTO do DIVIDA-A-ZERO e preservou o «teto de 1 volta (construcao que estourar encerra com lista e volta ao chat, sem segunda volta)». (app/docs/CORTES.md:1212)

- **F:** encerrar sem pouso é compatível com o PRINCIPIO, que determina «suite verde antes de todo pouso». A proposta apresentou 15 vermelhos na inteira. (CLAUDE.md:175, x_2_perguntas_do_topo.txt:1) [nao verificado]
- **H:** encerrar com lista ao DP e registrar a volta adicional dos dois lugares como saldo respeita o teto. (CLAUDE.md:277-284, x_1_aval.txt:2)
- **B:** a decisão de não abrir está expressamente reservada ao Ronald: «A decisao de abrir a B e o alcance do ! sao meus, depois de ler». (app/docs/CORTES.md:1442)

O saldo sem vaga até 26/12 18:58 respeita as respostas literais. Há precedente na própria DIA de saldo registrado «sem vaga agora». (x_1_aval.txt:1-2, app/docs/CORTES.md:1476)

### Catraca

Os sete lugares permanecem **J**, conforme o proibido literal «baixar J sem a cura no ar; afrouxar a catraca». (app/docs/CORTES.md:1226)

| Causa | Lugares preservados | Registro na catraca |
|---|---:|---|
| B | 4 | app/ponto/tests/test_contract_no_batida_date.py:298-300,306 |
| F | 1 | app/ponto/tests/test_contract_no_batida_date.py:238 |
| H | 2 | app/ponto/tests/test_contract_no_batida_date.py:173-174 |

**Fila:** a redação do PRONTO do V3 ainda menciona «de 29 ate os 3 que saem». Os sete lugares agora encerrados continuam como dívida estrutural, com a célula turno/marcos vermelha. (app/docs/CORTES.md:1228, app/core/contratos_estruturais.py:225-231)

## 2. Volta 2 do ensaio

**Pode abrir, condicionada à medida da volta 1.** O aval registrado estabelece «a 1a volta so mede e encerra se o ganho for menor que 15 min por noite». (app/docs/LEIS.md:641)

A origem do desperdício está identificada nos seguintes pontos:

- HE: `dias_na_janela` chama o espelho e depois conserva somente `ini <= dd <= fim`. (app/ponto/services/he_pendente_lavrado.py:76-87)
- CXR: `medir` chama o mesmo espelho, lê `dias_cadastro_x_realidade` e descarta os itens fora da competência. (app/ponto/services/cxr_na_lista.py:75-95)
- Espelho: a janela padrão é `vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje`. (app/ponto/services/espelho.py:1307)

**Relação com F e B**

| Causa | Código | Dependência encontrada |
|---|---|---|
| F | app/escala/utils.py:1994 | Destino da sobra na grade. O espelho consome essa grade pelo caminho de app/ponto/services/espelho.py:509-512. |
| B | app/ponto/motor_calculo_v2.py:993-1003,635,743-744,2798 | Mapa do dia e reservas civis. O espelho consome a apuração do motor por app/ponto/services/espelho.py:1231-1250. |

As lavras já executam sobre esses leitores existentes. A cura de F ou B não é pré-requisito expresso do aval do ensaio, cujo resultado exigido é preservar as duas lavras «iguais linha a linha». (app/docs/PENDENTES_RONALD.json:3285, x_3_ensaio.txt:1252)

O ganho efetivo da volta 1, o diff pretendido para a volta 2 e a identidade das lavras antes e depois estão **[nao verificado]**.

**BLOQUEIA: 0 divergências identificadas.** Permanecem os portões de verificação e a condição de ganho mínimo do aval. (CLAUDE.md:166-177, app/docs/LEIS.md:641)

## 23/12 07:26 · sessao 583003d31caf · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e o teto | onde: app/docs/CORTES.md:814

## 1. Retirada do registro automático da sombra — VERDE [nao verificado]

A resposta literal do Ronald, «opcao (a), teto de uma volta», acolhe a opção A da pergunta apresentada na seção 5 do LAÇO (`x_1_aval.txt:1`, `x_2_laco.md`, seção 5).

O corte original exigia:

> «todo job da esteira ganha registro proprio e duravel»

A opção A emenda expressamente essa abrangência, aceitando os descobertos, as perdas sem rastro e a redução do universo dos PRONTOS 1 e 2. A exceção à moratória de ferramenta permanece aplicável à fatia (`app/docs/CORTES.md:814`).

Três pontos conferidos:

- **E1 SOMBRA.** A exigência anterior era «comando que deixa descendente em segundo plano perde o registro». A aceitação expressa das perdas nas chamadas excluídas resolve essa obrigação contratual (`app/docs/CORTES.md:1327`).
- **Cobertura do ensaio.** Continua exigido «ensaio de HOJE dos comandos que a fatia TOCA». A retirada da instrumentação do registro é compatível com a conservação dos comandos e das provas operacionais (`app/docs/CORTES.md:615,814`).
- **Medida honesta.** Continua valendo «ZERO NUMERO SEM MEDICAO NA FONTE». A chamada herdada retorna antes de escrever a trilha de espera, justificando declarar sua quantidade indeterminada (`app/docs/LEIS.md:61`, `bin/sombra_trava.sh:22-31`).

Não identifiquei divergência impeditiva no escopo autorizado (`CLAUDE.md:162-183`, `app/docs/CORTES.md:814`).

## 2. Última volta e construtor — VERDE [nao verificado]

O teto de uma volta, seguido de encerramento se houver nova reprovação de código, está de acordo com a ENTRADA-DE-OBRA:

> «Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar pela saida do item (3)»

`CLAUDE.md:277-281`.

**Codex pode ser o construtor.** A regra determina que:

> «`bin/` comum e migration sao do Codex construtor»

`CLAUDE.md:330-332`.

Os oito arquivos de produção da tabela estão fora dos itens proibidos e da lista fechada do wrapper (`bin/codex_pergunta.sh:317-356`). O selo `bin/tests/test_registro_job.sh` também é admissível em princípio, sujeito à guarda de conteúdo residual da base e da cópia. O selo está ausente da cópia disponível, portanto sua classificação definitiva está [nao verificado].

O pouso continua sujeito ao opus final e ao recibo `APROVA-DIFF`, conforme `.claude/skills/codex-e-agentes/SKILL.md:28-31`.

## 3. Construtor da fatia b — condição preservada

O FATIA-B-CONSTROI-JA determina:

> «Abre quando a a16c, ja com a cura do E1, tiver volta e verificador verdes, sem esperar a inteira, a leitura final nem o pouso dela.» [nao verificado]

`app/docs/CORTES.md:1341`.

A referência ao E1 passa a ser lida conforme a exclusão autorizada. A abertura continua dependendo da volta e do verificador verdes da fatia a reduzida. Seu teto permanece em duas voltas de código e a ordem de pouso permanece a → b → orquestrador (`app/docs/CORTES.md:1341-1345`).

A prova de espera atual procura um processo vivo do wrapper, da raiz, obra, UID e papel correspondentes. Sua função é independente dos registros individuais da sombra (`bin/hook_stop_fila1.py:867-908`).

Se a fatia a encerrar sem cumprir a condição de abertura, o construtor da b permanece travado (`app/docs/CORTES.md:1341-1344`).

## Fila

- A tabela da seção 5 contém dez linhas e nove arquivos distintos, pois `bin/registro_job.py` aparece duas vezes (`x_2_laco.md`, seção 5).
- As referências do LAÇO ao corte original em `app/docs/CORTES.md:803` correspondem, nesta cópia, à linha `814`.
- Código candidato do registro, resultados dos REDs, mutantes, disponibilidade de vaga e efeito em produção [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 23/12 07:25 · sessao cd1c83fe0225 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: fechar os selos, executar smoke nas duas cascas, medida na sombra e suite certificada | onde: app/core/juizes.py:365

## 1. Testes antigos [nao verificado]

**FILA 1 — Divergência entre o diagnóstico do backfill e sua porta de escrita.**

O `backfill_decisoes_pergunta` mantém consultas diretas ao K6 para classificar o acervo, enquanto a porta `aplicar` consulta o veto que agora lê K10. Com somente a marca externa, as classificações podem divergir. Os testes que simulam simultaneamente K6 e K10 escondem essa diferença. A porta continua vetando a escrita. `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532,286`, `app/chamados/tests/test_e1_v5_portas_backfill.py:281,294`.

**FILA 2 — Duas asserções antigas perderam capacidade de detectar regressões.**

- O teste da Central usa o mesmo `Mock` para K6 e K10. Continua contando consultas, mas aceita um leitor que volte exclusivamente ao K6. Os novos testes de integração compensam parcialmente essa lacuna. `app/chamados/tests/test_atalho_he_na_central.py:137-142,202`, `app/folha/tests/test_consumidores_competencia_paga.py:160`.
- O teste do holerite não publicado e da outra empresa ainda verifica `paga=False`. A antiga evidência passou para `holerite_publicado`. Faltam as respectivas asserções negativas nesse campo, que é consumido pelo backfill de turnos. `app/ponto/tests/test_marco_da_competencia.py:103,113`, `app/ponto/management/commands/materializar_turnos.py:41`.

Os testes de BUG-PAR preservam o K6 real nos casos correspondentes. A fixture que verifica entrega concorrente também conserva as asserções de ausência de escrita e preservação integral dos dados. `app/chamados/tests/test_bug_par_volta.py:505-506,579-589`, `app/chamados/tests/test_e4_backfill.py:263-282`.

## 2. Tetos de consulta

| Selo | Antes | Depois | Veredito |
|---|---:|---:|---|
| Central HE, sem TXT | 6 | 6 | Igual |
| Central HE, corrente entregue | 5 | 5 | Igual |
| Central HE, anterior revogada | 6 | 6 | Igual |
| Tarefa em lote, `test_e3_c8b_sem_banco` | 2 | 2 | Igual |

Base fornecida em x_3. Tetos atuais em `app/chamados/tests/test_atalho_he_na_central.py:298-316` e `app/chamados/tests/test_e3_c8b_sem_banco.py:556-574`.

O custo do lote mudou de composição. A leitura de marcas substitui a segunda leitura do acervo TXT. O K6 individual também utiliza o acervo completo já consultado. `app/folha/services/competencia_paga.py:73-86`, `app/folha/export.py:702-704`.

Os dois selos gerais mantêm seus mecanismos de teto. Nenhuma alteração deles consta em x_3. `app/ponto/tests/test_selo_chokepoint_escrita.py:348-354`, `app/core/tests/test_selo_performance.py:363-369`. Comparação independente com a árvore base [nao verificado].

## 3. Equivalência do K10 individual e em lote

O `Exists` de TXT funciona como condição para consultar o K6. A atribuição da fonte `exportacao` exige resposta positiva do K6. `app/folha/services/competencia_paga.py:33-44`.

| Entrada | Individual | Lote |
|---|---|---|
| Empresa inexistente | `False` / `None` | `False` / `None` |
| Empresa `None` | `False` / `None` | `False` / `None` |
| Objeto Empresa | Normaliza pelo PK | Normaliza pelo PK |
| Mês e ano numéricos em texto | Converte para `int` | Converte para `int` |

Equivalência por leitura de código, considerando o acervo estável e as chaves estrangeiras válidas. `app/folha/services/competencia_paga.py:30-44,65-95`, `app/folha/models.py:78,107`.

**FILA 3 — Cobertura incompleta das entradas.** O teste individual versus lote contém empresa inexistente, TXT revogado e marca inativa. Faltam exercícios explícitos com empresa `None`, objeto Empresa e mês/ano em texto nas duas APIs. `app/folha/tests/test_competencia_ja_paga.py:125-155,344-350`.

## 4. RED e mutantes

**FILA 4 — Certificação comportamental parcial.**

Pelos resultados de x_5, os seguintes mutantes encontram testemunhas coerentes com a alteração injetada. A linha exata de cada falha e o respectivo traceback permanecem [nao verificado].

| Mutante | Testemunha correspondente |
|---|---|
| M1, `Exists` substitui K6 | `test_competencia_ja_paga.py:112,283` |
| M2, ignora marca individual | `test_competencia_ja_paga.py:198` |
| M3, consulta K6 desnecessariamente | `test_competencia_ja_paga.py:125` |
| M4, marca inativa no individual | `test_competencia_ja_paga.py:217,283` |
| M5, marca inativa no lote | `test_competencia_ja_paga.py:308` |
| M6, ignora marca no lote | `test_competencia_ja_paga.py:308` |
| M7, perde idempotência | `test_competencia_ja_paga.py:217,366` |
| M8, apaga histórico | `test_competencia_ja_paga.py:500` |
| M9, K9 ignora marca | `test_competencia_ja_paga.py:198` |
| M10, enumerador omite marca | `test_competencia_ja_paga.py:230` |
| M11, cobrança individual | `test_consumidores_competencia_paga.py:679` |
| M12, barra individual sem data | `app/chamados/tests/test_e5_cobrar.py:34` |
| M13, motivo incorreto | `test_consumidores_competencia_paga.py:639-665` |
| M14, espinha permanece K6 | `test_consumidores_competencia_paga.py:692-730` |
| M15, tarefa permanece K6 | `test_consumidores_competencia_paga.py:730-744` |
| M16, anterior paga entra | `test_consumidores_competencia_paga.py:149` |
| M17, corrente paga na Central | `test_consumidores_competencia_paga.py:160` |
| M18, leitura da ponta pequena | `test_consumidores_competencia_paga.py:188` |
| M19, escrita da ponta pequena | `test_consumidores_competencia_paga.py:208` |
| M20, abandono | `test_consumidores_competencia_paga.py:301` |
| M21, reata da corrente paga | `test_consumidores_competencia_paga.py:381` |
| M22, Pauta DP | `test_consumidores_competencia_paga.py:337` |
| M23, marco paga | `app/ponto/tests/test_marco_da_competencia.py:84` |
| M24, violações históricas | `app/ponto/tests/test_marco_da_competencia.py:71,96` |
| M25, materialização | `test_consumidores_competencia_paga.py:588` |

Os arquivos `test_competencia_ja_paga.py` e `test_consumidores_competencia_paga.py` ficam em `app/folha/tests/`.

Ressalvas:

- M7 morreu por `IntegrityError`, conforme x_5. A restrição física protege o cadastro, mas a asserção comportamental da idempotência ficou interrompida. `app/folha/models.py:94-99`.
- M8 apresenta 24 erros e uma falha no teste de preservação histórica. A falha específica é pertinente. A causa dos 24 erros [nao verificado]. [nao verificado]
- M12 foi corrigido na segunda rodada, passando a alcançar o teste da cobrança individual legítima. `app/chamados/tests/test_e5_cobrar.py:34`.
- O RED da base ainda apresenta um `ERROR` no cartão misto, evidenciado em x_5. O teste contém um patch direto do módulo introduzido nesta obra. A causa exata do erro [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:337`.
- Os REDs que começam por `_modelo` demonstram ausência da entidade na base. Sua falha inicial não exercita a regra subsequente. `app/folha/tests/test_competencia_ja_paga.py:54-58`.

Os mutantes fornecidos não demonstram cobertura específica da concorrência com marcação/desfazimento, da perda isolada de cada dimensão da tripla, da auditoria fora do atomic, do veto indevido ao recálculo da 10 ou da montagem da prévia no navegador. Há testes de controle para parte desses contratos. `app/folha/tests/test_competencia_ja_paga.py:198-215,436-450`, `app/folha/tests/test_competencia_paga_lote2.py:101-115`.

## 5. Prévia da cobrança

**FILA 5 — Smoke de clique pendente.**

- **Escape:** a lista chega ao DOM por `textContent`, inclusive nomes e demais campos da resposta JSON. `app/templates/chamados/painel_gestao.html:69-75`, `app/templates/core/_dialogo.html:190`.
- **500 excluídos:** serão enumerados os 500 chamados, identificados por PK, colaborador, empresa, competência, dia, origem, motivo e destino. O texto tem altura máxima de `60vh` e rolagem vertical. `app/templates/chamados/painel_gestao.html:39,69-75`.
- **Zero excluídos:** aparece a confirmação habitual, sem o bloco adicional de exclusões. `app/templates/chamados/painel_gestao.html:74-75`.
- **Celular:** há viewport, quebra de texto e largura limitada do modal. Funcionamento efetivo da rolagem e acesso aos botões em tela pequena [nao verificado]. `app/templates/base.html:6`, `app/templates/core/_dialogo.html:113-135`.
- **Cascas:** os dois templates base incluem o mesmo diálogo. Existe selo do grafo de includes. `app/templates/base.html:405`, `app/templates/base_app.html:145`, `app/core/tests/test_selo_modal_nao_nasce_vazio.py:115`.
- **Smoke:** a skill front-ui exige prova de clique nas duas cascas. O `node_check.sh` deixa expressamente os scripts inline fora da verificação. `.claude/skills/front-ui/SKILL.md:15-17`, `bin/node_check.sh:17-21`. Execução do smoke [nao verificado].

## 6. Órfãos e L-111

**FILA 6 — Referências à regra antiga remanescentes.**

| Sítio | Sobra |
|---|---|
| `app/chamados/views_cobrar.py:96` | Comentário atribui a cobrança a `empresas_exportadas_no_escopo`. |
| `app/chamados/services/fio.py:1733-1734` | Docstring do veto ainda termina no K6. |
| `app/chamados/services/tarefa_do_dia.py:549` | Descreve custo do K6 onde o lote consulta K10. |
| `app/ponto/management/commands/recusar_ponta_pequena.py:34,55` | Ajuda e comentário descrevem a anterior não exportada e o K6. |
| `app/ponto/management/commands/gerar_celulas.py:155` | Identifica K6 onde o juiz consultado é K9. |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:11-12` | Docstring aponta para a autoridade anterior da cobrança. |

`empresas_exportadas_no_escopo` tem leitores reais e deve permanecer, inclusive na guarda financeira. `app/ponto/services/fechamento.py:766,1963`.

O parâmetro histórico `apesar_da_lavra` continua tendo consumidores e efeito nas portas existentes. Sua preservação é coerente com a retirada da normalização geral do recorte. `app/ponto/portas/celula.py:251,738,1393`, `app/ponto/portas/regen_exportada.py:280`.

## 7. Registro e selos

**FILA 7 — Registro formal incompleto para o pouso.** [nao verificado]

- K10 está registrado na família fechamento. K9 declara sua composição com K10. `app/core/juizes.py:358-365`.
- A autorização literal existe em `app/docs/PROMPTS.md:2328`. Falta a frase correspondente em CORTES, cobrada pela L-011 e pelo selo de host. `app/docs/LEIS.md:69`, `bin/tests/test_juiz_novo_tem_corte.sh:33-41`.
- `MAPA-JUIZES.md` conserva a descrição antiga de K9 e contabiliza nove juízes de fechamento. O selo exige a presença da autoridade nova. `app/docs/MAPA-JUIZES.md:128,197`, `bin/tests/test_mapa_juizes.sh:53`.
- O mapa geral e o diagrama já apresentam K10. `app/docs/MAPA.md:216`, `app/docs/ARQUITETURA.mmd:356-358`.

## 8. Classes de reprovação anteriores

| Classe | Resultado da leitura |
|---|---|
| Segundo juiz | Ambas as modalidades do K10 delegam o TXT ao K6. `app/folha/services/competencia_paga.py:40,85` |
| Derivação paralela | Divergência diagnóstica identificada na fila 1. |
| Selo sem mordida | Lacunas identificadas nas filas 2 e 4. |
| Fallback | Empresa inexistente tem retorno explícito. `app/folha/services/competencia_paga.py:37-38` |
| Except que engole | K10 propaga falhas. O consumidor do outbox registra a falha e conserva o evento pendente. `app/folha/services/competencia_paga.py:23-44`, `app/chamados/reconciliador.py:1719-1727` |
| Memo entre transações | A HE reutiliza memo no lote e a porta relê K10 quando efetivamente tenta escrever. A atualidade de uma resposta positiva durante desfazimento concorrente permanece [nao verificado]. `app/ponto/services/ponta_pequena.py:95-110`, `app/ponto/portas/he.py:396` |

**Conclusão:** nesta parte da verificação, os sete achados ficam em fila. A ocorrência em produção e a preservação efetiva dos hashes continuam [nao verificado]. A medida na sombra e a suite certificada permanecem como próximos passos do corte. `app/docs/CORTES.md:702`.

Nenhum arquivo foi criado, editado ou apagado.

## 23/12 07:21 · sessao 6f169559b3c5 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: rodar a remedição individual de 11/2026 a 01/2027 | onde: CLAUDE.md:263-272

## 1. Conferência da sonda

A leitura dos **73 dias e 42 colaboradores** confere. São 76 dias com quantidade par de batidas fora da ordem, dos quais três têm decisão humana. `x_2_resultado.txt:1-6`

| Competência | Dias sem decisão humana | Colaboradores |
|---|---:|---:|
| 08/2026 | 24 | 14 |
| 09/2026 | 17 | 12 |
| 10/2026 | 16 | 12 |
| 11/2026 | 8 | 6 |
| 12/2026 | 8 | 7 |

Fonte: `x_2_resultado.txt:1-5`, contando as linhas JSON do anexo.

### Significado dos campos

| Campo | Significado |
|---|---|
| `batidas` | Batidas apuráveis, excluídas as retratadas. Pendentes de DP contam. `app/ponto/turnos.py:2997-3030` |
| `folga` | A grade plural classificou o dia como `folga`. `app/escala/utils.py:2520-2543` |
| `folga_grade_dia` | A mesma comparação, usando a grade isolada do dia. `app/ponto/services/simular_dia.py:5-9` |
| `par_fora_ordem` | Quantidade par cuja sequência cronológica diverge de E,S,E,S, conforme a classificação do anexo x₁. |
| `lavrado` | Existe valor em `CelulaDia.veredito`. `app/escala/models.py:1928-1933`, anexo x₁, `classificar`. |
| `humano` | Existe `veredito_via='admin'` na célula. `app/ponto/catalogo/vereditos.py:3-17` |
| `oferecido` | O juiz ofereceu Resolver dia. `app/colaboradores/services/calendario.py:94-104` |
| `entregue` | Existe TXT vigente para a competência. `app/folha/export.py:670-709` |
| `fechada` | A guarda F6 encontrou mensal aprovado ou exportado. `app/ponto/janelas.py:87-113` |
| `trancada` | A guarda de acervo cala a pergunta daquele dia. `app/chamados/juizes.py:1092-1111` |
| `protegida` | Pelo menos uma das três guardas anteriores respondeu positivamente, conforme a composição do anexo x₁. |
| `_atual`, `_historica` | Consultas respectivamente pela empresa atual e pela empresa do vínculo histórico do dia. `app/escala/alimentacao.py:301-326` |
| `_indeterminado` | A sonda não obteve resposta conclusiva para aquele estado, conforme a função `algum` do anexo x₁. |
| `vinculo_ausente` | O carregador não encontrou vínculo para pelo menos uma das datas consultadas. `app/escala/alimentacao.py:301-326` |
| `empresa_divergente` | A empresa histórica difere da atual, conforme `guardas` do anexo x₁. |
| `inversao_intocavel` | A alternância exigiria modificar batida manual, de disputa retroativa ou aprovada. `app/ponto/services/veredito_celula.py:20,428-434` |

**Duas ressalvas sobre a leitura de x₁.**

- Os 73 dias têm lavra e ausência de decisão via admin. A via literal de cada lavra automática permanece [nao verificado], pois x₁ não a emite. `app/ponto/catalogo/vereditos.py:16-17`
- Em x₁, a memória das guardas usa empresa e competência como chave. A tranca também depende do dia e do toque humano posterior. Portanto, essa agregação merece reconferência por dia. `app/chamados/juizes.py:1092-1111`

Em agosto, os 25 dias da classe foram declarados protegidos pela sonda. Em setembro, os 17 foram declarados entregues. Em outubro, o corte confirma pagamento externo das empresas 2, 3 e 4, porém x₂ não identifica a empresa dos 16 dias-alvo. A exclusão integral desses 16 por pagamento permanece [nao verificado]. `x_2_resultado.txt:1-3`, `app/docs/CORTES.md:702`

### O caso col502, 10/10, chamado #35892

**A conclusão de que hoje existe um botão Trabalhou acionável não está demonstrada.**

`oferecido=1` comprova a oferta de Resolver dia. A sonda chamou `contexto_calendario` sem habilitar `com_resolver_f1a`, cujo valor padrão é `False`. O ensaio específico de Trabalhou ocorre posteriormente. `app/colaboradores/services/calendario.py:365,999-1007`

A interface ainda verifica a permissão do admin, a tranca e o impedimento específico de Trabalhou. `app/colaboradores/views.py:2145-2158`, `app/templates/colaboradores/partials/_calendario_grade.html:151-160`, `app/templates/ponto/partials/_veredito_dia.html:51-55`

Os dois campos `folga=0` e `folga_grade_dia=0` confirmam que o caso está fora da classificação de folga. O valor literal de `tipo_dia` permanece [nao verificado]. `x_2_resultado.txt:7`

Admitindo a natureza de trabalho informada na pergunta, `simular_trabalhou` pode:

- Retornar sem inversões nem novas batidas, se a grade já estiver perfeita. `app/ponto/services/veredito_celula.py:413-416`
- Propor inversões autorizadas pela geometria dos marcos e eventuais preenchimentos. Somente aceita o candidato que produz dia perfeito. `app/ponto/services/veredito_celula.py:428-491`
- Recusar se nenhum candidato tornar o dia coerente. `app/ponto/services/veredito_celula.py:485-489`

O simulador usa `decidir_tipo_estrito`, que exige proximidade ao marco oposto e distância do marco próprio. A mera quantidade par não determina a inversão. `app/ponto/turnos.py:2490-2516`

**Qual dessas três respostas ocorre concretamente em col502?** [nao verificado]. Faltam horários, marcos e a resposta do simulador.

Há ainda uma incompatibilidade no aceite da obra. O aval determina alternância por ordem em folga, preserva o dia de trabalho e exige col502 como caso de aceite. Hoje esse caso não aparece na classe de folga medida. `app/docs/BACKLOG.md:1165`, `app/docs/PROMPTS.md:1666`, `x_2_resultado.txt:7`

## 2. Script completo

O roteiro conserva o universo, a classificação e o mecanismo de hipótese de x₁. Usa competências pelo corte da empresa, inclusive a virada do ano. Os minutos diários vêm de `minutos_realizados`, produzido pela autoridade `realizado_do_dia`. O mensal é recalculado em memória, inclusive quando ainda não existe fechamento gravado. `app/ponto/janelas.py:21-75`, `app/escala/utils.py:2230-2249`, `app/ponto/services/fechamento.py:654-682`

A hipótese ordena conjuntamente os dias-alvo de cada colaborador nas três competências. Por isso, `rubricas_mes_conjunto` é a diferença mensal desse conjunto, repetida nas linhas dos respectivos dias. As quantidades são minutos de rubrica, conforme os eventos-horas da exportação. `app/folha/export.py:388-398,452-476,1156-1164`

O script também identifica vetos observáveis por dia. A contagem exata de pessoas curáveis pelo contrato dependerá dessas respostas. A execução do roteiro permanece [nao verificado].

```python
import datetime as dt
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.models import ChamadoColaborador
from chamados.juizes import dia_do_fato, dia_da_pergunta_trancado
from core.observ import engolidos
from escala import utils as escala_utils
from escala.models import CelulaDia
from escala.alimentacao import vinculo_do_dia_carregado
from folha.export import (
    competencia_entregue,
    competencia_fechada_para_celula,
    eventos_do_fechamento_da_competencia,
    _rubricas_map,
)
from ponto import turnos
from ponto.catalogo.vereditos import datas_com_decisao_humana
from ponto.janelas import (
    janela_atual,
    janela_fechamento,
    competencia_fechada,
    limites_das_batidas_da_apuracao,
)
from ponto.models import Batida
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.services.simular_dia import grade_dia
from ponto.services.veredito_celula import (
    ORIGENS_INTOCAVEIS,
    _marcos_do_dia,
    simular_trabalhou,
)


def medir():
    comps = ((11, 2026), (12, 2026), (1, 2027))
    um = dt.timedelta(days=1)
    caso_id = 502
    caso_dia = dt.date(2026, 10, 10)
    caso_ref = 35892
    saida = sys.stdout
    contexto = {}
    erros_log = Counter()
    excecoes_internas = Counter()
    pessoas = set()
    pessoas_dia = set()
    pessoas_mes = set()
    pessoas_sem_veto = set()
    dias_comp = Counter()
    pessoas_comp = defaultdict(set)
    n_dias = 0
    agora = None

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_log[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_log['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(
            json.dumps(
                {'registro': registro, **campos},
                ensure_ascii=False,
                allow_nan=False,
            ),
            file=saida,
            flush=True,
        )

    codigos_rastreados = {
        recalcular_fechamento_mes.__code__,
        escala_utils._marcar_isencao.__code__,
        escala_utils._marcar_ausencias.__code__,
    }

    def trace_local(frame, evento, arg):
        if evento == 'exception':
            classe = arg[0]
            if not issubclass(classe, (StopIteration, GeneratorExit)):
                excecoes_internas[classe.__name__] += 1
        return trace_local

    def trace_global(frame, evento, arg):
        if evento == 'call' and frame.f_code in codigos_rastreados:
            frame.f_trace_lines = False
            return trace_local
        return None

    def ler(etapa, funcao):
        contexto['etapa'] = etapa
        antes = (
            engolidos()['total'],
            sum(erros_log.values()),
            sum(excecoes_internas.values()),
        )

        resposta = funcao()

        depois = (
            engolidos()['total'],
            sum(erros_log.values()),
            sum(excecoes_internas.values()),
        )

        if depois != antes or connection.needs_rollback:
            raise RuntimeError('LeituraIndeterminada')

        return resposta

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    def competencia(c, dia):
        fim = janela_atual(dia, c.empresa)[1]
        return fim.month, fim.year

    def chave_comp(comp):
        m, a = comp
        return f'{a:04d}-{m:02d}'

    def numero(valor):
        if valor is None:
            raise RuntimeError('MinutosIndeterminados')
        v = Decimal(str(valor))
        if not v.is_finite():
            raise ValueError('NumeroInvalido')
        return v.quantize(Decimal('0.0001'))

    def minutos_horas(valor):
        return numero(Decimal(str(valor)) * Decimal(60))

    def montar(c, ini, fim):
        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(c.pk, [])

        if set(mapa) - {b.pk for b in historico}:
            raise RuntimeError('MapaSemBatida')

        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )

        grade = escala_utils.grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )['dias']

        if len(grade) != (fim - ini).days + 1:
            raise RuntimeError('GradeIncompleta')

        return mapa, historico, grade

    def alvos(c, ini, fim, mapa, historico, grade):
        humanas = datas_com_decisao_humana(
            CelulaDia.objects.filter(
                colaborador=c, data__range=(ini, fim),
            )
        )
        grupos = defaultdict(list)

        for b in historico:
            d = mapa.get(b.pk)
            if d is not None and competencia(c, d) in comps:
                if not ini <= d <= fim:
                    raise RuntimeError('DiaForaDaJanela')
                grupos[d].append(b)

        resultado = []

        for d, bs in sorted(grupos.items()):
            bs.sort(key=lambda b: (b.timestamp, b.pk))
            dd = grade[(fim - d).days]

            if not dd.get('tipo_dia'):
                raise RuntimeError('NaturezaIndeterminada')

            if dd['tipo_dia'] != 'folga' or d in humanas:
                continue
            if len(bs) % 2:
                continue

            tipos = ['E' if i % 2 == 0 else 'S'
                     for i in range(len(bs))]
            alteracoes = {
                b.pk: (tipo, b.timestamp)
                for b, tipo in zip(bs, tipos)
                if b.tipo != tipo
            }

            if not alteracoes:
                continue

            resultado.append({
                'dia': d,
                'comp': competencia(c, d),
                'bs': bs,
                'tipos': tipos,
                'alteracoes': alteracoes,
            })

        return resultado

    def guardas(c, row):
        d = row['dia']
        bs = row['bs']

        intocavel = any(
            b.pk in row['alteracoes']
            and (
                b.origem in ORIGENS_INTOCAVEIS
                or b.aprovada_por_id is not None
            )
            for b in bs
        )

        estados = {
            'entregue': False,
            'fechada': False,
            'trancada': False,
            'paga_pelo_corte': False,
            'protecao_da_celula': False,
            'vinculo_ausente': False,
            'empresa_divergente': False,
            'inversao_intocavel': intocavel,
        }

        datas = {d}
        datas.update(timezone.localdate(b.timestamp) for b in bs)

        for dia in sorted(datas):
            empresas = {c.empresa_id: c.empresa}
            v = vinculo_do_dia_carregado(c.pk, dia)

            if v is None:
                estados['vinculo_ausente'] = True
            else:
                empresa_h = v.posto.empresa
                empresas[empresa_h.pk] = empresa_h
                estados['empresa_divergente'] |= (
                    empresa_h.pk != c.empresa_id
                )

            for eid, empresa in empresas.items():
                cc = copy(c)
                cc.empresa = empresa
                m, a = competencia(cc, dia)

                ts = timezone.make_aware(
                    dt.datetime.combine(dia, dt.time(12))
                )

                estados['entregue'] |= bool(
                    competencia_entregue(eid, m, a)
                )
                estados['fechada'] |= bool(
                    competencia_fechada(cc, ts, data_turno=dia)
                )
                estados['trancada'] |= bool(
                    dia_da_pergunta_trancado(
                        colaborador=cc, dia=dia,
                    )
                )
                estados['protecao_da_celula'] |= bool(
                    competencia_fechada_para_celula(
                        eid, m, a, c.pk,
                    )
                )
                estados['paga_pelo_corte'] |= (
                    (m, a) == (10, 2026) and eid in (2, 3, 4)
                )

        estados['sem_veto_medido'] = not any(estados.values())
        return estados

    @contextmanager
    def hipotese(cid, alteracoes):
        real = turnos.batidas_apuraveis
        recebidas = set()
        cargas_motor = defaultdict(set)
        limites_motor = {}

        def bap(colab, ini=None, fim=None, *, batidas=None):
            resposta = real(colab, ini, fim, batidas=batidas)
            carga_motor = (
                getattr(colab, 'pk', colab) == cid
                and (ini, fim) in limites_motor
            )

            def converter(b):
                if b.pk not in alteracoes:
                    return b

                recebidas.add(b.pk)

                if carga_motor:
                    cargas_motor[limites_motor[ini, fim]].add(b.pk)

                novo = alteracoes[b.pk][0]

                # Preserva identidade quando o objeto ja foi retipado.
                if b.tipo == novo:
                    return b

                copia = copy(b)
                copia.tipo = novo
                return copia

            if batidas is not None:
                return [converter(b) for b in resposta]

            class Copiadas(resposta._iterable_class):
                def __iter__(self):
                    for b in super().__iter__():
                        yield converter(b)

            resposta._iterable_class = Copiadas
            return resposta

        with patch.object(turnos, 'batidas_apuraveis', bap):
            yield recebidas, cargas_motor, limites_motor

    def calcular(c, comp, mapa_rubricas):
        m, a = comp
        f = recalcular_fechamento_mes(
            m, a,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        ).get(c.pk)

        if f is None:
            raise RuntimeError('FechamentoSemResposta')

        if any(
            getattr(f, campo) is None
            for campo in (
                'minutos_previstos',
                'minutos_realizados',
                'minutos_abonados',
            )
        ):
            raise RuntimeError('GradeMensalIndeterminada')

        vetor = defaultdict(Decimal)

        for evento, horas in eventos_do_fechamento_da_competencia(f):
            if not horas:
                continue

            rub = mapa_rubricas.get(evento)
            if rub is None or rub.tipo != 'horas':
                raise RuntimeError('RubricaNaoMensuravel')

            codigo = rub.codigo_fopag
            if not codigo.isascii() or not codigo.isdigit():
                raise RuntimeError('CodigoRubricaInvalido')

            vetor[int(codigo)] += minutos_horas(horas)

        return dict(vetor), minutos_horas(f.horas_trabalhadas)

    def diferencas(atual, ordenado):
        zero = Decimal(0)
        return [
            {
                'codigo': k,
                'min_atual': float(atual.get(k, zero)),
                'min_ordenado': float(ordenado.get(k, zero)),
                'delta_min': float(
                    ordenado.get(k, zero) - atual.get(k, zero)
                ),
            }
            for k in sorted(set(atual) | set(ordenado))
            if atual.get(k, zero) != ordenado.get(k, zero)
        ]

    def medir_caso():
        c = Colaborador.objects.select_related('empresa').get(pk=caso_id)
        ch = ChamadoColaborador.objects.get(pk=caso_ref)

        if (
            ch.colaborador_id != caso_id
            or dia_do_fato(ch, fortes=True) != caso_dia
        ):
            raise RuntimeError('ReferenciaDivergente')

        ini, fim = janela_atual(caso_dia, c.empresa)
        mapa, historico, grade = montar(c, ini, fim)
        bs = sorted(
            (b for b in historico if mapa.get(b.pk) == caso_dia),
            key=lambda b: (b.timestamp, b.pk),
        )

        bs_isolada = list(
            Batida.objects.filter(
                colaborador=c,
                timestamp__gte=instante(caso_dia),
                timestamp__lt=instante(caso_dia + 2 * um),
            ).order_by('timestamp', 'pk')
        )
        _, isolada = grade_dia(c, bs_isolada, caso_dia, agora=agora)

        cal = contexto_calendario(
            c,
            {
                'modo': 'custom',
                'data_ini': caso_dia.isoformat(),
                'data_fim': caso_dia.isoformat(),
                'mes': str(caso_dia.month),
                'ano': str(caso_dia.year),
            },
            agora=agora,
            com_resolver_f1a=True,
        )
        dd = next(d for d in cal['dias'] if d['data'] == caso_dia)

        _, marcos, pausas = _marcos_do_dia(c, caso_dia)
        flips, novas, erro = simular_trabalhou(
            c, caso_dia, marcos, pausas, agora=agora,
        )

        if erro:
            resultado = 'recusa'
        elif flips or novas:
            resultado = 'propoe_alteracoes'
        else:

[truncado em 20000 de 34219 caracteres]

## 23/12 07:18 · sessao 740ed30c1a72 · - · - · origem=Ronald (tmux)

- O recorte de competências deve usar `janela_fechamento(mes, ano, empresa)` e `janela_atual(data, empresa)`, inclusive dezembro/janeiro. `app/ponto/janelas.py:21-42,66-75`.
- Para os minutos do dia, montar a grade viva com `CargaDaJanela` nova em cada hipótese e ler `minutos_realizados`. A autoridade é `realizado_do_dia`. `app/escala/utils.py:2230-2249`, `app/ponto/turnos.py:690-778`.
- O mensal em memória usa `recalcular_fechamento_mes` com `somente_leitura=True`, `calcular_devido=True`, `retornar_objeto=True`, `lavrar_dias_pagos=False` e `propagar_falha=True`. `app/ponto/services/fechamento.py:654-682,752-757,1385-1391`.
- Conservar a comparação de x_1 por `eventos_do_fechamento_da_competencia` e `_rubricas_map`, sem exigir mensal gravado. `app/folha/export.py:388-398,1156-1164`.
- A hipótese deve preservar identidade dos objetos já retipados, pois o intermitente filtra por `id(b)`. `app/escala/utils.py:1550-1553`.
- Conferir contador de engolidos, logs com exceção e exceções internas da montagem, incluindo as duas capturas silenciosas. `app/core/observ.py:60-86`, `app/escala/utils.py:949-964,1319-1326`, `app/ponto/services/fechamento.py:1355-1374`.
- Os resultados de janeiro e os totais individuais permanecem [nao verificado].

## 23/12 07:17 · sessao 9cf9b96e2ce2 · - · - · origem=Ronald (tmux)

- `oferecido=1` comprova que o juiz ofereceu **Resolver dia**. A disponibilidade de **Trabalhou** depende do ensaio adicional, ausente da chamada de x₁. [app/colaboradores/services/calendario.py:365], [app/colaboradores/services/calendario.py:999], [app/templates/ponto/partials/_veredito_dia.html:51].
- `simular_trabalhou` retorna vazio quando o dia já está perfeito, ensaia inversões autorizadas pelos marcos e eventuais preenchimentos, ou recusa se nenhum candidato produzir dia perfeito. A alternância E/S por posição não é seu algoritmo. [app/ponto/services/veredito_celula.py:388], [app/ponto/turnos.py:2490].
- O resultado concreto para col502 depende dos horários, marcos e grade resultante. [nao verificado].
- O contrato propõe alternância por ordem em folga e preserva o comportamento dos dias de trabalho. Col502, pelo resultado fornecido, é dia de trabalho. O critério de aceite precisa ser reconferido. [app/docs/BACKLOG.md:1165], [app/docs/PROMPTS.md:1666], [x_2_resultado.txt:7].
- Para os minutos diários, a grade publica `minutos_realizados` pela autoridade `realizado_do_dia`, inclusive em folga. [app/escala/utils.py:2233], [app/ponto/turnos.py:757].

## 23/12 07:17 · sessao 8960b4777414 · - · - · origem=Ronald (tmux)

**Conclusão da lei:** destinar os meses entregues ao DP e medir novamente o alcance da cura antes de abrir o construtor. [app/docs/CORTES.md:809] [app/docs/PROMPTS.md:4160]

- **ENTRADA, item 1:** cadastro ou decisão humana com cálculo correto dispensa obra. O erro financeiro da classe precisa ser demonstrado. `CLAUDE.md:260-263`
- **Item 2:** exige pessoas, dias e minutos pela função real. A redução exige simultaneamente menos de 10 colaboradores e ausência de dinheiro errado já exportado. `CLAUDE.md:263-269`
- **Item 3:** se a lista ao DP ou a porta existente resolver o problema, esse é o destino. `CLAUDE.md:270-272`
- **FOLHA-ESTRATIFICA:** exige filtro causal, FP=FN=0 no universo da competência, controle anterior sem ajuste. O que foi ao TXT vai ao DP, cadastro ao admin e motor à sua obra dona. `app/docs/CORTES.md:809`
- **NOTURNO-CONTADOR:** exige remedição no dia de abrir o construtor e manda fechar com lista ao DP abaixo do limite, satisfeita a condição financeira. `app/docs/PROMPTS.md:4160`

No anexo x₂, 11 e 12 somam 16 dias, em 7 a 13 pessoas distintas. Janeiro e a união exata estão [nao verificado]. As diferenças em horas trabalhadas das competências entregues não comprovam, isoladamente, dinheiro incorreto no TXT, cujas rubricas não foram apresentadas para 08 e 09. [nao verificado]

As três regras deixam em aberto se dinheiro errado já exportado exclusivamente fora do alcance contratual impede o fechamento de uma obra com menos de 10 pessoas curáveis. Se essa condição for confirmada, cabe pergunta ao Ronald, com duas opções e custos:

- Contar o alcance curável, encaminhar o histórico ao DP e fechar abaixo do limite.
- Considerar também o erro financeiro histórico para manter a obra, arcando com construção sem recuperação desse histórico.

O rito de lacuna está em `CLAUDE.md:197-206,233-236`. O corte de outubro comprova o pagamento externo das empresas 2, 3 e 4, mas os IDs de empresa dos 16 dias-alvo de outubro e a efetivação do cadastro estão [nao verificado]. `app/docs/CORTES.md:702`

## 23/12 07:14 · sessao d6307a42f5cb · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: fechar a serializacao na dona do fechamento e abrir o construtor da folga trabalhada | onde: app/ponto/services/fechamento.py:1646

**DECIDIDO PELA LEI L-001/L-002/L-007 e ENTRADA-DE-OBRA item (4): conservar a ação avulsa, aproveitar as entregas das donas e resolver o saldo de serialização na origem | contestavel.** `CLAUDE.md:274-281`.

## 1. Conferência das entradas das donas

| Entrada | O que x_1 supôs | O que existe nesta cópia |
|---|---|---|
| `competencia_ja_paga` | Autoridade comum ainda contratada. | **Mudou.** K10 existe e responde por TXT vigente ou marca ativa de pagamento externo, distinguindo as fontes. `app/folha/services/competencia_paga.py:23-44`. |
| `tripla_da_competencia` | Competência pela janela da empresa. | **Existe.** Obtém mês e ano pelo fim da janela que contém o dia informado. `app/folha/services/competencia_paga.py:47-52`. |
| K9 | Entrega ou holerite publicado. | **Mudou.** Consome K10 e holerite publicado da própria pessoa. `app/folha/export.py:711-742`. |
| Trava de Empresa | Entrada comum para serializar os atos. | **Igual na origem, ampliada nos consumidores.** `travar_entrega` usa atomicidade e `no_key`; marcar e desfazer pagamento externo tomam essa trava. `app/folha/export.py:601-666`, `app/folha/services/competencia_paga.py:120-163`. |
| Aprovação individual | Compartilharia a serialização do Resolver. | **Ainda falta.** Consulta K6 antes do atomic e atualiza o mensal sem tomar Empresa e Colaborador. `app/ponto/services/fechamento.py:1658-1685`. |
| Aprovação coletiva | Compartilharia a mesma serialização. | **Ainda falta.** Atualização direta do queryset. `app/ponto/services/fechamento.py:1646-1655`. |
| Trancar período | Compartilharia a serialização. | **Ainda falta.** `get_or_create` e gravação sem a trava comum. `app/ponto/services/fechamento.py:1784-1818`. |
| `resolver_dia_oferecido` | Juiz existente receberia a oferta nova. | **Mudou parcialmente.** A preparação do Resolver passou a consultar guardas, simulador e impedimentos. O predicado continua booleano e exclui o status `folga_trabalhada`. `app/colaboradores/services/calendario.py:94-104,142-229`. |
| `veredito_celula` | Entrada atômica resultante da DIA. | **Mudou.** Recebe `ato_humano`, trava Empresa → Colaborador, relê empresa, simula sob trava e desfaz o ato humano diante das falhas previstas. `app/ponto/services/veredito_celula.py:514-558,610-634,642-673`. |
| `simular_trabalhou` | Receberia a nova ação de folga. | **Ainda falta.** Continua recusando natureza diferente de trabalho. Já utiliza a grade efetiva. `app/ponto/services/veredito_celula.py:388-414`. |
| `flip_tipo` | Escritor único com autor e motivo. | **Mudou.** Recebe `ato_humano` e `dias_de_turno`, trava Empresa → Colaborador → Batida, verifica atribuição, proteção e empresa relida. O veto de manual/aprovada continua sendo responsabilidade do chamador. `app/ponto/services/flip_batida.py:10-108`, `app/ponto/services/veredito_celula.py:431-436`. |
| Dia da batida | Mapa de PKs pelo juiz, incluindo órfãs. | **Existe.** `dia_das_batidas` incorpora órfãs pelo dia civil; `batidas_apuraveis` exclui retratadas. `app/ponto/turnos.py:2997-3068`. |
| Geometria dos vizinhos | Autoridade para comparar antes/depois. | **Existe parcialmente.** `julgar_evento_da_batida` compara reclamantes, atribuições e assinaturas para o evento de uma PK. O histórico e o simulador em memória permitem conferir a ordenação inteira. `app/ponto/turnos.py:3154-3246,3260-3307`, `app/ponto/services/simular_dia.py:27-35`. |
| `pautas.services.escrever` | Escritor existente com encaminhamento reaproveitável. | **Igual.** Escritor atômico. A deduplicação pertence ao chamador, com precedente de cabeça por âncora e marcador. `app/pautas/services.py:175-212`, `app/chamados/services/fabrica_da_celula.py:253-287`. |

### Destino dos cinco bloqueios de x_1

| Bloqueio | Situação depois das donas |
|---|---|
| **B1 — ordem das travas** | **Parcialmente resolvido.** Resolver e declaração avulsa tomam Empresa antes do Colaborador. A validação legada já chega com Colaborador travado, e a declaração dispõe de ramo que dispensa Empresa nessa condição. A inversão residual efetivamente alcançável está [nao verificado]. `app/ponto/services/veredito_celula.py:515-528`, `app/ponto/services/declarar_dia.py:197-219`, `app/chamados/services/validacao.py:589-597`. |
| **B2 — aprovação e tranca concorrentes** | **Aberto.** K10 serializa a marca de pagamento externo, mas aprovação individual, coletiva e tranca ainda apresentam as lacunas acima. A concorrência da tranca e da publicação de holerite já consta como saldo da O121-F2. `app/ponto/services/fechamento.py:1646-1685,1784-1818`, `app/docs/BACKLOG.md:1415`. |
| **B3 — FolgaDia × célula editada** | **Autoridade pronta.** A grade efetiva já respeita o calendário do vínculo e a folga da pessoa. Falta oferecer e executar a ação nova nessa mesma natureza. `app/escala/utils.py:1228-1253`, `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:52-94`. |
| **B4 — universos de paridade** | **Entrada pronta, consumo pendente.** O mapa por PK existe e inclui órfãs. A lista de batidas exibidas e `batidas_do_dia_turno` ainda têm universo insuficiente para essa paridade. `app/ponto/turnos.py:3041-3068,3442-3469`, `app/colaboradores/services/calendario.py:533-536`. |
| **B5 — promessa do lote** | **Aberto.** A view recebe `datas` ou `data` e identifica ato humano por quantidade igual a um. Um lote de uma data satisfaz essa condição. `app/ponto/views.py:3590,3634-3636`. |

**Achado adicional:** a REABERTURA passou a permitir determinados atos humanos em competência com TXT vigente. `motivo_que_barra_ato_humano` inclusive dispensa F6 em determinadas condições e não veta expressamente a fonte `paga_fora_do_sistema`. A folga trabalhada precisa da recusa específica de K10 prevista no contrato e no escopo desta solicitação. `app/ponto/services/fechamento.py:2043-2110`, `app/docs/CORTES.md:989-998`.

## 2. Algo já foi feito?

| Entrega | O que aproveita a FOLGA-TRABALHADA |
|---|---|
| **D** | Identificação de vínculo e dia de órfãs. Ainda há três lugares residuais na catraca; a saída registrada foi lista ao DP. `app/ponto/tests/test_contract_no_batida_date.py:332-337`, `app/docs/BACKLOG.md:1943`. |
| **E** | Guarda F6 pelo dia julgado e pelo civil, incluindo as duas pontas da jornada. `app/ponto/janelas.py:87-111`, `app/ponto/tests/test_dia_causa_e_guarda.py:58-116`. |
| **G** | Piso de adesão obtido pelo primeiro dia julgado das PKs apuráveis. `app/ponto/services/cartorio.py:1436-1446`. |
| **C** | Crédito parcial e DiaPago passam a consumir o dia publicado pelo motor. Já cobre jornada noturna que termina na folga, jornada partida e virada de competência. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-123`, `app/ponto/tests/test_dia_causa_c.py:164-212`. |
| **K1** | Identifica competência paga fora do sistema com fonte, tripla e escritor próprio. `app/folha/services/competencia_paga.py:23-52,120-163`. |
| **REABERTURA** | Resolve parte importante da atomicidade e das guardas do Resolver humano. `app/ponto/services/veredito_celula.py:514-673`, `app/ponto/tests/test_resolver_f1a.py:1008-1047`. |

### Casos do contrato cuja implementação muda

- **Virada da meia-noite ou da competência:** usar as respostas já entregues por C e E. Sai a necessidade de construir outra atribuição de jornada. `app/ponto/tests/test_dia_causa_c.py:164-212`, `app/ponto/janelas.py:87-111`.
- **FolgaDia válida sobre célula editada:** reutilizar a natureza efetiva já certificada. `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:70-94`.
- **Competência paga fora:** passa a ter resposta concreta pelo K10, condicionada à existência da marca ativa. `app/folha/services/competencia_paga.py:23-52`.
- **Segundo flip ou lavratura falha:** aproveitar a infraestrutura transacional do ato humano. Continua necessário um RED específico da ordenação em folga. `app/ponto/services/veredito_celula.py:632-653`.
- **Par já ordenado:** o fio existente suporta lavratura sem alterações de batida no trabalho. A extensão para folga continua pendente. `app/ponto/services/veredito_celula.py:412-415,642-653`.

**A regra central permanece pendente:** alternar tipos das marcas de folga pelo ato humano explícito, inclusive o caso E,S,S,E. `app/ponto/services/veredito_celula.py:388-414`, `app/docs/BACKLOG.md:1165`.

### Medida de 23/12

O universo informado é de **73 dias e 42 pessoas**. A parte A da sonda não consta no trecho de x_3 fornecido, portanto sua recontagem e estratificação individual estão [nao verificado].

O efeito incremental da ordenação continua presente na parte B:

| Competência | Delta trabalhado (min) | Delta absoluto (min) | Pessoas com delta | Entregues com delta |
|---|---:|---:|---:|---:|
| 08/2026 | +6.867,0 | 6.987,0 | 10 | 8 |
| 09/2026 | +3.798,6 | 3.798,6 | 7 | 7 |
| 10/2026 | +2.351,4 | 3.637,8 | 7 | 0 |
| 11/2026 | +481,8 | 601,8 | 2 | 0 |
| 12/2026 | +1.117,8 | 1.217,4 | 3 | 0 |

Fonte: `x_3_medida_2312.txt:8-12`, numeração do trecho fornecido.

Há três `FechamentoSemResposta`, que permanecem indeterminados. `x_3_medida_2312.txt:13`.

Quais dos 73 dias foram beneficiados individualmente pelas entregas das donas, a situação atual de col502 e a quantidade de pessoas ainda elegíveis depois de excluir competências protegidas estão [nao verificado].

## 3. Arquivos em comum

Os dois comandos Git retornaram `Not a git repository`.

- `7a1db4bf6..HEAD` — arquivos em comum com K1 [nao verificado].
- `de250d410..HEAD` — arquivos em comum com a causa C [nao verificado].

A dependência comum comprovada pelo código atual é `app/ponto/services/fechamento.py`, que contém o caminho de lavratura utilizado pela causa C e as consultas de proteção consumidas pelo Resolver. `app/ponto/services/fechamento.py:1249,1283,1486,2069-2074`.

## 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

**Conservar a obra, enxugar o desenho e fechar a entrada pendente.** A medida informada supera o piso de dez pessoas e apresenta diferenças em competências entregues. O ato necessário continua ausente do Resolver. `x_3_medida_2312.txt:8-12`, `CLAUDE.md:259-281`, `app/ponto/services/veredito_celula.py:388-414`.

O registro da obra ainda determina que ela espere as donas. A serialização encontrada na cópia justifica manter essa condição de entrada. `app/docs/BACKLOG.md:1165,1415`.

**O que sai do desenho de x_1:**

- Uma nova infraestrutura de atomicidade. Consumir a entrada existente do Resolver humano. `app/ponto/services/veredito_celula.py:514-673`.
- Um novo pareador ou juiz de geometria. Consumir o histórico, simulador e atribuição das batidas existentes. `app/ponto/turnos.py:3154-3307`, `app/ponto/services/simular_dia.py:27-35`.
- Uma nova composição genérica de competência protegida. Consultar K10 e as guardas existentes no ato específico. `app/folha/services/competencia_paga.py:23-52`, `app/ponto/services/fechamento.py:2043-2110`.
- Uma nova fila de Pautas ou cálculo hipotético de folha para a recusa. Usar a Pauta existente, com deduplicação e números disponíveis pelas autoridades existentes. `CLAUDE.md:179-183`, `app/pautas/services.py:113-123,175-212`.
- A reconciliação ampla de cadastro depois do novo ato. Aproveitar o fio do próprio dia e o recálculo das competências afetadas. `app/ponto/services/veredito_celula.py:183-260`, `app/ponto/services/fechamento.py:2318-2381`.

**O que permanece indispensável:** oferta explícita, paridade pelo universo apurável, ordenação pelo escritor existente, proteção dos vizinhos, lavratura humana e recusa avulsa em competência protegida. `app/docs/PROMPTS.md:1666`, `app/docs/BACKLOG.md:1165`.

**Teto escolhido:** uma volta da FOLGA-TRABALHADA-RESOLVE, composta de uma construção e um verificador. A correção da serialização pertence à dona já identificada. Esgotado o teto, reduzir ao que puder ser certificado ou encerrar com a lista ao DP, indicando o saldo do golden. `CLAUDE.md:278-281`, `app/docs/BACKLOG.md:1415`.

## 5. Brief do construtor

```markdown
PAPEL: construir
OBRA: FOLGA-TRABALHADA-RESOLVE, fatia 1/1, ação humana exclusivamente avulsa.
APETITE: 1 volta (1 construção e 1 verificador). Estourou, encerra com a lista do que falta, conforme CLAUDE.md:278-281.
BASE: @BASE@
COPIA: @COPIA@

ENTRADA: consumir a base resultante da DIA, REABERTURA e K1.
Antes de abrir este construtor, conferir a serialização da aprovação individual,
coletiva e tranca na dona do fechamento (app/ponto/services/fechamento.py:1646-1685,1784-1818).
Concorrência de tranca/holerite já é saldo O121-F2 (app/docs/BACKLOG.md:1415).
Sem prova dessa entrada, devolver o bloqueio à dona, pela ENTRADA-DE-OBRA (4).
Não curar genericamente o fechamento nesta fatia.

CASO-DE-ORIGEM: col502, 10/10/2026, chamado #35892 -> em um clique
humano, ordenar as batidas apuráveis E,S,E,S e lavrar trabalhou,
obedecidas as guardas de jurisdição.
Fonte: app/docs/BACKLOG.md:1165.
Estado individual atual, empresa e proteção pelo K10 [nao verificado].
Se estiver protegido, a resposta do clique é recusa com destino DP.
Não desproteger a competência para produzir um smoke verde. [nao verificado]

ARQUIVOS: app/ponto/services/veredito_celula.py
app/colaboradores/services/calendario.py
app/ponto/views.py
app/templates/ponto/partials/_veredito_dia.html
app/templates/colaboradores/partials/_calendario_grade.html
app/ponto/tests/test_folga_trabalhada_resolve.py

O último arquivo nasce. Arquivo que não precisar mudar, não mude.
Precisou de outro, liste no r.md com arquivo:linha e o motivo.

A REGRA, antes do código: Resolver dia em folga efetiva com quantidade par
positiva de batidas apuráveis oferece "Trabalhou — as batidas valem na ordem".
As marcas são ordenadas cronologicamente e recebem E,S,E,S...
pelo escritor flip_tipo. Impossibilidade de completar o ato implica recusa
integral. A lavratura usa o veredito trabalhou já existente.
Fonte: app/docs/PROMPTS.md:1666; app/docs/BACKLOG.md:1165.

ORDEM DE ENTREGA

1. REDs do novo comportamento, pelas portas reais.
2. Ato avulso no Resolver, consumindo as entradas das donas.
3. Oferta comum ao calendário e consulta plural, texto e exclusão do lote.
4. Encaminhamento DP pelo escritor existente.
5. Certificação, mutantes, censo e caso de origem.

decisoes:

- FT-1. Natureza pela grade efetiva, inclusive FolgaDia válida sobre
  célula editada. Reutilizar simular_dia.grade_dia, a precedência A2 e D4.
  Fonte: app/ponto/services/veredito_celula.py:406-414;
  app/escala/utils.py:1228-1253; app/ponto/status_dia.py:113-158.

- FT-2. Oferta e POST usam o mesmo universo de PKs apuráveis atribuído
  ao dia por dia_das_batidas. Inclui órfãs do juiz, exclui retratadas,
  preserva o universo cru de exibição. Quantidade zero ou ímpar recusa.
  Fonte: app/ponto/turnos.py:2997-3068;
  app/docs/LEIS.md:76.

- FT-3. Usar identificador explícito da ação avulsa, mantendo
  veredito='trabalhou' na lavratura. Recusar a ação nova se o POST contiver
  datas de lote, inclusive uma única data e a combinação data + datas.
  Fonte: app/ponto/views.py:3590,3634-3636;
  app/templates/ponto/partials/_veredito_lote_barra.html:3-13.

- FT-4. Consumir a atomicidade do Resolver humano, ordem Empresa →
  Colaborador → Batida, releitura da empresa, vínculo, natureza e competência.
  Tripla pela janela da empresa e pelo dia julgado.
  Fonte: app/ponto/services/veredito_celula.py:514-558;
  app/ponto/services/flip_batida.py:10-50;
  app/folha/services/competencia_paga.py:47-52.

- FT-5. Para a ação nova, competência entregue, paga externamente,
  mensal aprovado/exportado, tranca ou holerite pessoal publicado [nao verificado]
  impedem a correção. Consumir K10, F6, C20, K9 e a guarda existente.
  Conferir todas as competências afetadas. Esse recorte preserva
  a exportada e a política geral da REABERTURA.
  Fonte: app/folha/services/competencia_paga.py:23-52;
  app/folha/export.py:711-742; app/ponto/janelas.py:87-111;
  app/chamados/juizes.py:1092-1107;
  app/ponto/services/fechamento.py:2043-2110.

- FT-6. Para cada marca divergente, consumir flip_tipo com autor admin
  e motivo literal "folga trabalhada: tipos pela ordem, decisao do admin".
  Marca manual, disputa_s84_retro ou aprovada que precisaria inverter
  implica recusa integral. Preservar PK, horário e marca retratada.
  Fonte: app/docs/BACKLOG.md:1165;
  app/ponto/services/veredito_celula.py:431-436;
  app/ponto/services/flip_batida.py:10-108.

- FT-7. Simular o conjunto completo pelo histórico e juiz existentes.
  Conferir a atribuição por PK, reclamantes e assinaturas dos turnos
  estranhos ao dia. Revalidar depois dos flips sob trava.
  Mudança alheia implica rollback. Os minutos dos vizinhos são controle
  pelo realizado existente. Fazer o ensaio completo no ato.
  Fonte: app/ponto/services/simular_dia.py:27-35;
  app/ponto/turnos.py:690-755,3154-3307.

- FT-8. Flips, fechamento do fio, lavratura e efeitos financeiros
  autorizados devem completar a mesma unidade atômica. Consumir o rabo
  síncrono recalcular_por_evento, no_atomic_do_ato=True, propagando
  falha e respeitando barrados. O evento posterior sozinho não certifica
  a atomicidade financeira da ação.
  Fonte: app/ponto/services/veredito_celula.py:632-673;
  app/ponto/services/fechamento.py:2318-2434.

- FT-9. Se o par já estiver em ordem e faltar decisão humana, lavrar
  sem flip. Se a decisão já existir e o fato estiver resolvido,
  repetição não duplica flips, ata, trilha do ato ou efeito financeiro.
  Fonte: app/ponto/portas/celula.py:1753-1788.

- FT-10. Recusa financeira explica empresa, competência e proteção.
  Encaminhar ao DP por pautas.services.escrever, com âncora pessoa/dia,
  motivo e tripla. Reutilizar o padrão de deduplicação existente sob
  trava do Colaborador. Incluir gravado/devido quando disponíveis,
  identificando números indeterminados. Nada de cifra inventada.
  A recusa anterior às alterações retorna normalmente para confirmar
  a Pauta. Se constatada durante o ato, desfazer primeiro o savepoint
  das alterações, depois escrever a Pauta sob as mesmas travas.
  Fonte: app/pautas/services.py:113-123,175-212;
  app/chamados/services/fabrica_da_celula.py:253-287.

- FT-11. A oferta da folga deve alcançar a grade, o atalho corrente
  e a consulta plural pelo juiz existente. Impedimento explica a recusa
  e o encaminhamento, sem reabilitar as outras opções protegidas.
  Retirar a nova ação da seleção coletiva.
  Fonte: app/colaboradores/services/calendario.py:94-104,142-229,258-333;
  app/templates/colaboradores/partials/_calendario_grade.html:151-160;
  app/templates/ponto/partials/_veredito_dia.html:54-59.

- FT-12. Preservar os comportamentos do Resolver de trabalho, faltou,
  justificado e F1A. A ação nova resolve o dia julgado e seus efeitos
  autorizados, sem disparar reconciliação ampla de vínculo fora do ato.
  Fonte: app/ponto/views.py:3604-3659;
  app/ponto/services/veredito_celula.py:183-260,388-491.

leitores:
app/colaboradores/services/calendario.py:94-104,142-229,258-333,999-1002;
app/chamados/services/tarefa_do_dia.py:767-773;
app/templates/colaboradores/partials/_calendario_grade.html:151-160;
app/templates/ponto/partials/_veredito_dia.html:47-59;
app/templates/ponto/partials/_veredito_lote_barra.html:3-13;
app/ponto/views.py:3590,3634-3636;
app/ponto/services/declarar_dia.py:244-245;
app/ponto/turnos.py:2997-3068,3154-3307;
app/folha/services/competencia_paga.py:23-52;
app/folha/export.py:711-742;
app/ponto/services/fechamento.py:2043-2110.

escritores:
app/ponto/services/veredito_celula.py:514-673 (ato e fio);
app/ponto/services/flip_batida.py:10-108 (tipo da batida);
app/ponto/portas/celula.py:1697-1792 (lavratura);
app/ponto/services/fechamento.py:2318-2381 (efeitos financeiros);
app/pautas/services.py:175-212 (encaminhamento);
app/folha/services/competencia_paga.py:120-163 (marca paga, consumida);
app/ponto/services/fechamento.py:1646-1685,1784-1818
(aprovação e tranca, entradas da dona a certificar).

RED — respos

[truncado em 20000 de 26878 caracteres]

## 23/12 07:09 · sessao 4bf78c9c7a89 · - · - · origem=Ronald (tmux)

**DIA/REABERTURA — conferência concluída.**

- **B3:** a natureza efetiva já vem da grade compartilhada. A folga válida prevalece sobre `CelulaDia.trabalha=True`, conforme `app/escala/utils.py:1228-1253` e `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:52-94`. Falta incorporar essa resposta à oferta e à execução da nova ação.
- **B4:** existe mapa por PK com as órfãs e exclusão das retratadas. A lista atualmente exibida ainda deriva dos turnos. `app/ponto/turnos.py:2997-3068`, `app/colaboradores/services/calendario.py:533-536`.
- **Atomicidade:** o Resolver humano já dispõe de trava da Empresa, releitura do colaborador, guardas e rollback. Deve-se aproveitar essa entrada. `app/ponto/services/veredito_celula.py:514-532,610-673`.
- **Geometria:** o juiz já recebe histórico em memória, e o julgamento de salvamento identifica outras PKs reassociadas e assinaturas alteradas. Falta provar a preservação dos dias vizinhos pelo conjunto de flips. `app/ponto/turnos.py:3154-3246,3260-3307`.
- **B5:** um lote com apenas uma data atualmente recebe `ato_humano=True`. A ação nova precisa distinguir explicitamente POST avulso de coletivo. `app/ponto/views.py:3590,3634-3636`.
- **Causas D/E/G/C:** C corrige os consumidores do mapa financeiro, E corrige guardas e normalizações, G adota o dia publicado pelo juiz no piso de adesão e D mantém três lugares J. Nenhuma implementa a alternância de tipos em folga. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-145`, `app/ponto/services/cartorio.py:1436-1440`, `app/ponto/tests/test_contract_no_batida_date.py:321-341`.

A quantidade de ocorrências da medida que essas entregas efetivamente resolveriam está [nao verificado]. A ação de folga permanece necessária, conforme `app/ponto/services/veredito_celula.py:388-414` e `app/docs/BACKLOG.md:1165`.

Encaminhei ao agente principal as referências completas, escritores, leitores e ajustes dos casos RED.

## 23/12 07:09 · sessao a73dae0f70fd · - · - · origem=Ronald (tmux)

- K10 e tripla da competência existem. K10 responde TXT vigente ou marca externa ativa, com fonte distinta. A tripla vem do fim da janela da empresa. Marcar e desfazer adquirem a trava Empresa e fazem auditoria estrita. `app/folha/services/competencia_paga.py:23-52,120-163`.
- K9 mudou para K10 mais holerite publicado da própria pessoa. A composição da REABERTURA permite TXT vigente fora das guardas e não possui veto explícito para pagamento externo. `app/folha/export.py:711-742`, `app/ponto/services/fechamento.py:2043-2110`.
- B1 parcialmente resolvido. Resolver avulso e declaração avulsa adquirem Empresa antes do Colaborador e releem a empresa. A declaração legada pode receber Colaborador já travado e pular Empresa. `app/ponto/services/veredito_celula.py:515-528`, `app/ponto/services/declarar_dia.py:197-219`, `app/chamados/services/validacao.py:589-597`.
- B2 permanece aberto. Aprovação coletiva atualiza diretamente, aprovação individual usa K6 antes do atomic e atualização condicional, tranca usa `get_or_create` sem trava Empresa. `app/ponto/services/fechamento.py:1646-1685,1784-1818`. Trancar/publicar holerite durante ato administrativo já é saldo da O121-F2. `app/docs/BACKLOG.md:1415`.
- `pautas.services.escrever` permanece escritor único e atômico, sem deduplicação própria. Reutilizar o padrão de cabeça por âncora e marcador sob trava do Colaborador. Recusa encaminhada deve retornar normalmente para preservar o commit da Pauta. `app/pautas/services.py:175-212`, `app/chamados/services/fabrica_da_celula.py:253-287`.
- Rabo financeiro síncrono existe, mas o Resolver atual só o aciona explicitamente para TXT entregue. Na competência aberta, a correção deve consumir a entrada síncrona existente para cumprir a atomicidade contratada. `app/ponto/services/veredito_celula.py:636-677`, `app/ponto/services/fechamento.py:2318-2381`.
- O corte posterior de 21/12 autoriza o ato individual em competência com TXT vigente não trancada, fora da guarda e sem holerite pessoal publicado. A recusa absoluta de exportada do contrato antigo não representa a regra geral atual. O recorte específico solicitado pelo usuário preserva a exportada. `app/docs/CORTES.md:989-998`, `app/docs/LEIS.md:160-161`.

## 23/12 07:08 · sessao c4a26e2e73c0 · - · - · origem=Ronald (tmux)

- Git, ambos os intervalos solicitados retornaram `Not a git repository`. Arquivos em comum por diff [nao verificado].
- Causa D conserva três lugares J na catraca. O uso civil ainda aparece em `app/ponto/services/fechamento.py:255-257,1094`. Encerramento com lista ao DP registrado em `app/docs/BACKLOG.md:1943`.
- Causa E separa dia julgado e civil para a proteção F6, com testes próprios das duas pontas. `app/ponto/janelas.py:87-111`, `app/ponto/tests/test_dia_causa_e_guarda.py:58-116`. Permanecem saldos registrados em `app/docs/BACKLOG.md:1945`.
- Causa G obtém adesão pela primeira PK apurável julgada. `app/ponto/services/cartorio.py:1436-1446`.
- Causa C transporta o dia publicado pelo motor ao crédito e à lavratura, incluindo jornadas noturnas que terminam na folga, jornadas partidas e virada de competência. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-123`, `app/ponto/tests/test_dia_causa_c.py:164-212`.
- Nenhuma dessas causas implementa o ato avulso de ordenação de tipos requerido pelo caso golden. `app/docs/CORTES.md:1203-1214`, `app/docs/BACKLOG.md:1165`. Correção individual dos 73 dias [nao verificado].
- A referência atual do golden, do motivo literal e da ordem do ato é `app/docs/BACKLOG.md:1165`, corroborada por `app/docs/PROMPTS.md:1666`.

## 23/12 06:59 · sessao e21848efc77b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: executar a sonda de comparacao da comp 11 | onde: bin/sonda_leitura.sh:235

## 1. Quem recalcula a competência 11

O cron é o `processar_cartorio --apply`, com três disparos diários.

| Hora | Empresa |
|---|---:|
| 06:27 | 2 |
| 07:10 | 3 |
| 07:22 | 4 |

A fila está correta quanto às 07:22, que correspondem ao último disparo. `app/config/crons.py:668-671`, `app/docs/CRONS.md:72`.

O command seleciona colaboradores distintos da empresa indicada com `CelulaDia.data < hoje`, sem filtro de situação ou competência. O cartório rejulga células cujo insumo tenha mudado. A alteração do veredito ou da ata pode disparar o recálculo mensal da pessoa por evento. `app/ponto/management/commands/processar_cartorio.py:47-71`, `app/ponto/services/cartorio.py:1657-1694`, `app/ponto/portas/celula.py:1608-1628`.

### Um fato posterior importante

A documentação da cópia registra dois atos depois do pouso original. [nao verificado]

- Às 17:30 de 22/12, regravação da comp 11 para col043, col282, col522, col924, col932 e col934. `app/docs/RELATO.md:1452`.
- Às 19:12, regravação da comp 11 nas quatro empresas, com 657 processados, 10 pessoas modificadas e 43 fechamentos zerados criados. O corte posterior emendou expressamente a restrição do pouso original. `app/docs/RELATO.md:1412`, `app/docs/CORTES.md:1286-1295`.

A execução efetiva desses atos e o estado atual do banco são [nao verificado]. Portanto, a diferença encontrada pela sonda pode incluir recálculos deliberados posteriores ao pouso. [nao verificado]

## 2. Script para a sessão

O script recebe `MES=11`, `FOTO_B64` e `SNAPSHOT_B64` previamente definidos pela sessão. Usa `snap.estado()` para ler os dois modelos, como em x_1 e x_2. `bin/snapshot_o263_comp10.py:97-108`.

A classificação emprega os seguintes critérios:

- **TETO** — redução exclusivamente nas duas rubricas da 8069, sustentada pelos dias modificados e pelo cadastro de pausa por duração. `app/ponto/motor_calculo_v2.py:1155-1203`.
- **FATO NOVO** — carimbo posterior à foto em cada dia com diferença material. `app/ponto/models.py:27-84,813-829,1352-1400`, `app/escala/models.py:1861-1896`.
- **SEM CAUSA** — diferenças restantes, incluindo pessoas com dias cuja explicação está incompleta.

Os campos ignorados são os de x_3. Os carimbos de procedência do DiaPago continuam sendo comparados e exibidos. Textos livres são representados por hashes para evitar exposição de identificação pessoal. `app/ponto/models.py:379-384,457-481`.

```python
# A sessão define previamente:
# MES = 11
# FOTO_B64 = ...
# SNAPSHOT_B64 = ...

import base64
import datetime as dt
import hashlib
import json
import types
from collections import Counter, defaultdict
from decimal import Decimal
from zoneinfo import ZoneInfo

from django.db import connection, transaction
from django.db.models import Q

from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal,
)
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import dias_da_ausencia, julgar_evento_da_batida

ANO = 2026

# IGN literal de x_3.
IGN = {
    "derivado_em", "previsto_em", "atualizado_em",
    "calculado_em", "lavrado_em", "criado_em", "id",
}
ALVO = {"horas_atraso", "horas_saida_antecipada"}
PROVENIENCIA = {"versao_motor", "versao_dna", "evento_origem"}
CHAVES = {"colaborador_id", "mes", "ano", "data", "tipo", "versao"}
GRUPOS = ("TETO", "FATO NOVO", "SEM CAUSA")
SEM_LINHA = object()
ZERO = Decimal("0")


def exigir(condicao, mensagem):
    if not condicao:
        raise ValueError(mensagem)


def col(cid):
    return f"col{cid:03d}"


def campo_de_hora(campo):
    return campo.startswith("horas_") or campo == "saldo_banco_horas"


def campo_de_tempo(campo):
    return campo_de_hora(campo) or campo.startswith("minutos_")


def minutos(campo, valor):
    if valor is SEM_LINHA or valor is None:
        return None
    numero = Decimal(str(valor))
    exigir(numero.is_finite(), "numero nao finito")
    return numero * 60 if campo_de_hora(campo) else numero


def mostrar_valor(campo, valor):
    if valor is SEM_LINHA:
        return "SEM_LINHA"
    if valor is None:
        return "NULL"
    if campo_de_tempo(campo):
        return f"{minutos(campo, valor):f} min"
    if campo == "linha":
        return valor
    if isinstance(valor, (int, float, bool)):
        return str(valor)
    # Texto livre e JSON podem conter identificação.
    conteudo = json.dumps(valor, sort_keys=True, ensure_ascii=False)
    return "sha256=" + hashlib.sha256(conteudo.encode()).hexdigest()


def mostrar_diff(prefixo, mudancas):
    for campo, (antes, depois) in sorted(mudancas.items()):
        print(
            prefixo, campo,
            mostrar_valor(campo, antes), "->",
            mostrar_valor(campo, depois),
        )


def diff(antes, depois):
    if antes is None and depois is None:
        return {}

    resultado = {}
    if antes is None or depois is None:
        resultado["linha"] = (
            "ausente" if antes is None else "presente",
            "ausente" if depois is None else "presente",
        )

    campos = set(antes or {}) | set(depois or {})
    for campo in sorted(campos - IGN - CHAVES):
        a = SEM_LINHA if antes is None else antes[campo]
        b = SEM_LINHA if depois is None else depois[campo]
        if a != b:
            resultado[campo] = (a, b)
    return resultado


def indexar(registros, modelo, ids, diarios=False):
    excluidos = snap.DP_EXCLUIDOS if diarios else ()
    campos = {
        f.attname for f in snap.campos_concretos(modelo, excluidos)
    }
    resultado = defaultdict(dict) if diarios else {}

    for linha in registros:
        exigir(set(linha) == campos, "campos da foto divergem do modelo")
        cid = linha["colaborador_id"]
        exigir(cid in ids, "linha fora do alvo")
        exigir(
            (linha["mes"], linha["ano"]) == (MES, ANO),
            "linha fora da competencia",
        )

        if diarios:
            exigir(linha["versao"] in snap.VERSOES_DP, "versao inesperada")
            dia = dt.date.fromisoformat(linha["data"]) if linha["data"] else None
            tipo = linha["tipo"]
            exigir(
                (dia is None and tipo == DiaPago.TIPO_AJUSTE)
                or (dia is not None and tipo == DiaPago.TIPO_DIA),
                "data/tipo DiaPago inconsistente",
            )
            chave = (dia, linha["versao"], tipo)
            exigir(chave not in resultado[cid], "DiaPago duplicado")
            resultado[cid][chave] = linha
        else:
            exigir(cid not in resultado, "FechamentoMensal duplicado")
            resultado[cid] = linha

    return resultado


def so_teto(mudancas):
    if not mudancas or set(mudancas) - ALVO:
        return False

    for campo, (antes, depois) in mudancas.items():
        a = minutos(campo, antes)
        b = minutos(campo, depois)
        if a is None or b is None or b >= a:
            return False
    return True


# Cadastro usado pelo teto.
# motor_calculo_v2.py:1183-1203
# juiz_batida.py:136-160
# escala/alimentacao.py:240-330
def pausa_cadastrada(cid, dia):
    cel = CelulaDia.objects.filter(
        colaborador_id=cid, data=dia
    ).first()
    ec = vinculo_do_dia_carregado(cid, dia)

    if cel is None or ec is None:
        return 0, "sem celula/vinculo"

    dna = cel.dna
    if (
        not isinstance(dna, dict)
        or not dna.get("marcos")
        or dna.get("intervalo_livre") is not True
        or cel.trabalha is not True
        or cel.escala_geradora_id not in (None, ec.pk)
    ):
        return 0, "DNA inelegivel"

    if ec.pausas_do_dia(dia, celulas={(cid, dia): cel}):
        return 0, "janela fixa"

    duracao, fonte = intervalo_cadastrado(
        ec.tipo_escala, dia, cadastro=True, pausas=None
    )
    if fonte == "duracao declarada" and duracao > 0:
        return duracao, fonte
    return 0, fonte


def recentes(qs, campos):
    filtro = Q()
    for campo in campos:
        filtro |= Q(**{
            campo + "__gt": foto_em,
            campo + "__lte": leitura_em,
        })
    return qs.filter(filtro)


def carimbos(objeto, campos):
    return [
        (campo, getattr(objeto, campo))
        for campo in campos
        if getattr(objeto, campo) is not None
        and foto_em < getattr(objeto, campo) <= leitura_em
    ]


def fatos_nos_dias(cid, dias):
    fatos = defaultdict(set)
    if not dias:
        return fatos

    def registrar(tipo, objeto, campos, datas):
        for dia in dias.intersection(datas):
            for campo, carimbo in carimbos(objeto, campos):
                fatos[dia].add(
                    (tipo, objeto.pk, campo, carimbo.isoformat())
                )

    # ponto/models.py:1352-1400
    campos = ("decidida_em", "atualizada_em", "revogada_em")
    qs = DecisaoHE.objects.filter(colaborador_id=cid, data__in=dias)
    for decisao in recentes(qs, campos):
        registrar("DecisaoHE", decisao, campos, {decisao.data})

    # ponto/models.py:27-84; ponto/turnos.py:3260-3290
    campos = (
        "criado_em", "retratada_em",
        "aprovada_em", "sincronizado_em",
    )
    qs = Batida.objects.filter(colaborador_id=cid)
    for batida in recentes(qs, campos):
        nomes = {campo for campo, _ in carimbos(batida, campos)}

        if "retratada_em" in nomes:
            julgamento = julgar_evento_da_batida(
                batida, reapresentar=True
            )
        elif nomes & {"criado_em", "aprovada_em", "sincronizado_em"}:
            julgamento = julgar_evento_da_batida(
                batida, anterior=None
            )
        else:
            julgamento = julgar_evento_da_batida(batida)

        registrar("Batida", batida, campos, set(julgamento.dias))

    # ponto/models.py:748-829; ponto/turnos.py:2927-2943
    campos = ("criado_em", "atualizado_em", "aprovada_em")
    qs = Ausencia.objects.filter(
        colaborador_id=cid, data__lte=max(dias)
    )
    for ausencia in recentes(qs, campos):
        cobertura = dias_da_ausencia(
            ausencia.tipo, ausencia.data, ausencia.data_fim,
            min(dias), max(dias),
        )
        registrar("Ausencia", ausencia, campos, set(cobertura))

    # escala/models.py:1861-1896
    campos = ("editada_em", "regenerada_em")
    qs = CelulaDia.objects.filter(colaborador_id=cid, data__in=dias)
    for celula in recentes(qs, campos):
        registrar("CelulaDia", celula, campos, {celula.data})

    return fatos


exigir(MES == 11, "esta sonda exige MES=11")

foto = json.loads(base64.b64decode(FOTO_B64, validate=True))
snap = types.ModuleType("snapshot_o263_comp10")
exec(
    compile(
        base64.b64decode(SNAPSHOT_B64, validate=True),
        "snapshot_o263_comp10.py",
        "exec",
    ),
    snap.__dict__,
)

exigir(foto["formato"] == snap.FORMATO == 2, "formato incorreto")
exigir(foto["competencia"] == "11/2026", "foto de outra competencia")

foto_em = dt.datetime.fromisoformat(foto["gerado_em"])
exigir(foto_em.utcoffset() is not None, "foto sem fuso horario")
local = foto_em.astimezone(ZoneInfo("America/Sao_Paulo"))
exigir(
    (local.year, local.month, local.day, local.hour, local.minute)
    == (2026, 12, 22, 7, 22),
    "foto diferente da solicitada",
)

alvo = {
    r["colaborador_id"]: r["empresa_id"]
    for r in foto["alvo"]
}
exigir(alvo and len(alvo) == len(foto["alvo"]), "alvo invalido")

ids_foto = set(alvo)
n_grupo = Counter()
queda_8069 = defaultdict(lambda: ZERO)
queda_por_campo = defaultdict(lambda: defaultdict(lambda: ZERO))
sem_par_fm = Counter()
sem_delta = Counter()

mudadas_fm = 0
somente_dia = 0
somente_proveniencia = 0

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )
        cur.execute(
            "SELECT current_database(), current_schema(), "
            "transaction_timestamp()"
        )
        banco, tenant, leitura_em = cur.fetchone()

    exigir(
        (banco, tenant) == ("saas_hasner", "juliani")
        == (foto["banco"], foto["tenant"]),
        "ambiente diferente da foto",
    )
    exigir(foto_em < leitura_em, "foto posterior a leitura")

    universo = universo_da_competencia(MES, ANO, foto["empresa"])
    atual = dict(universo.order_by("pk").values_list("pk", "empresa_id"))

    ids_atual = set(atual)
    ids_leitura = ids_foto | ids_atual

    # Mesmo instrumento da foto. Ambas as versões de DiaPago.
    fm, dp = snap.estado(MES, ANO, sorted(ids_leitura))

    A = indexar(foto["fechamento_mensal"], FechamentoMensal, ids_foto)
    B = indexar(fm, FechamentoMensal, ids_leitura)
    DA = indexar(foto["dia_pago"], DiaPago, ids_foto, diarios=True)
    DB = indexar(dp, DiaPago, ids_leitura, diarios=True)

    sem_antes = ids_foto - set(A)
    sem_agora = ids_atual - set(B)

    exigir(
        sem_antes == set(foto["sem_linha_hoje"]),
        "sem_linha_hoje inconsistente",
    )

    entraram = ids_atual - ids_foto
    sairam = ids_foto - ids_atual
    comuns = ids_foto & ids_atual
    trocaram_empresa = {
        cid for cid in comuns if alvo[cid] != atual[cid]
    }

    print("FOTO", foto_em.isoformat(), "LEITURA", leitura_em.isoformat())
    print("UNIVERSO antes", len(ids_foto), "depois", len(ids_atual))
    print("FM antes", len(A), "depois", len(B))

    for cid in sorted(entraram):
        print("ENTROU", col(cid), "SEM_BASE_NA_FOTO",
              "FM_ATUAL", "sim" if cid in B else "nao")

    for cid in sorted(sairam):
        print("SAIU", col(cid), "FM_ATUAL",
              "sim" if cid in B else "nao")

    for cid in sorted(trocaram_empresa):
        print("TROCOU_EMPRESA", col(cid), alvo[cid], "->", atual[cid])

    for cid in sorted(sem_antes):
        print("SEM_FM_ANTES", col(cid))

    for cid in sorted(sem_agora | (ids_foto - set(B))):
        print("SEM_FM_AGORA", col(cid))

    for cid in sorted(ids_foto):
        antes, depois = A.get(cid), B.get(cid)
        mensal = diff(antes, depois)

        dias_antes = DA.get(cid, {})
        dias_depois = DB.get(cid, {})
        diarios = {}
        materiais = {}

        chaves = set(dias_antes) | set(dias_depois)
        for chave in sorted(
            chaves, key=lambda k: (k[0] or dt.date.min, k[1], k[2])
        ):
            mudancas = diff(
                dias_antes.get(chave), dias_depois.get(chave)
            )
            if mudancas:
                diarios[chave] = mudancas
                material = {
                    k: v for k, v in mudancas.items()
                    if k not in PROVENIENCIA
                }
                if material:
                    materiais[chave] = material

        if mensal:
            mudadas_fm += 1
        elif materiais:
            somente_dia += 1
        elif diarios:
            somente_proveniencia += 1
            print("SO_PROVENIENCIA", col(cid), "linhas", len(diarios))
            continue
        else:
            continue

        datas = {chave[0] for chave in materiais if chave[0] is not None}
        fatos = fatos_nos_dias(cid, datas)
        grupos_dia = {}
        pausas = {}

        for chave, mudancas in materiais.items():
            dia, versao, tipo = chave

            if dia is not None and fatos.get(dia):
                grupo = "FATO NOVO"
            elif dia is not None and so_teto(mudancas):
                pausa, fonte = pausa_cadastrada(cid, dia)
                pausas[chave] = (pausa, fonte)
                grupo = "TETO" if pausa > 0 else "SEM CAUSA"
            else:
                grupo = "SEM CAUSA"

            grupos_dia[chave] = grupo

        # Classificação da pessoa. Todos os dias materiais
        # precisam sustentar a classificação escolhida.
        grupos_encontrados = set(grupos_dia.values())

        if grupos_encontrados == {"FATO NOVO"}:
            grupo = "FATO NOVO"
        elif grupos_encontrados == {"TETO"} and so_teto(mensal):
            grupo = "TETO"
        else:
            grupo = "SEM CAUSA"

        n_grupo[grupo] += 1

        print("PESSOA", col(cid), grupo)
        mostrar_diff("  MES", mensal)

        for chave, mudancas in diarios.items():
            dia, versao, tipo = chave
            print(
                "  DIA", dia.isoformat() if dia else "AJUSTE_MES",
                versao, tipo,
                grupos_dia.get(chave, "SO_PROVENIENCIA"),
            )
            mostrar_diff("    DP", mudancas)

            if chave in pausas:
                duracao, fonte = pausas[chave]
                print("    PAUSA_CADASTRADA", duracao, "min", fonte)

            for fato in sorted(fatos.get(dia, ())):
                print("    FATO", *fato)

        # Totais pelo FM. Nunca somar motor e oráculo.
        if antes is None or depois is None:
            sem_par_fm[grupo] += 1
            continue

        for campo, (a, b) in mensal.items():
            if not campo_de_tempo(campo):
                continue
            ma, mb = minutos(campo, a), minutos(campo, b)
            if ma is None or mb is None:
                sem_delta[grupo] += 1
                continue

            queda = ma - mb
            queda_por_campo[grupo][campo] += queda

            if campo in ALVO:
                queda_8069[grupo] += queda

for grupo in GRUPOS:
    print(
        "GRUPO", grupo,
        "pessoas", n_grupo[grupo],
        "queda_8069_min", f"{queda_8069[grupo]:.2f}",
        "sem_par_FM", sem_par_fm[grupo],
        "campos_sem_delta", sem_delta[grupo],
    )
    for campo, queda in sorted(queda_por_campo[grupo].items()):
        print("  QUEDA_MIN", campo, f"{queda:.2f}")

print(
    "FIM 11",
    f"mudadas={mudadas_fm}",
    f"somente_dia={somente_dia}",
    f"somente_proveniencia={somente_proveniencia}",
    f"TETO_pessoas={n_grupo['TETO']}",
    f"TETO_min={queda_8069['TETO']:.2f}",
    f"FATO_NOVO_pessoas={n_grupo['FATO NOVO']}",
    f"FATO_NOVO_min={queda_8069['FATO NOVO']:.2f}",
    f"SEM_CAUSA_pessoas={n_grupo['SEM CAUSA']}",
    f"SEM_CAUSA_min={queda_8069['SEM CAUSA']:.2f}",
    f"comparadas={len(ids_foto)}",
    f"pares_FM={len(set(A) & set(B) & ids_foto)}",
    f"entrou={len(entraram)}",
    f"saiu={len(sairam)}",
    f"trocou_empresa={len(trocaram_empresa)}",
    f"sem_FM_antes={len(sem_antes)}",
    f"sem_FM_agora={len(sem_agora)}",
    f"sem_par_FM={sum(sem_par_fm.values())}",
)
```

**Leitura dos totais:** minutos positivos representam redução, negativos representam aumento. A linha `FIM 11` totaliza a 8069 pelo mensal, enquanto `QUEDA_MIN` discrimina as demais rubricas. `comparadas` é o número de pessoas da foto confrontadas com o estado atual. Quem entrou depois aparece sem base histórica. A estrutura decorre das rubricas e versões dos dois modelos. `app/ponto/models.py:315-356,417-473`.

O grupo TETO identifica a assinatura solicitada. A prova causal completa exigiria também confirmar turno único fechado, pausa efetivamente batida e desconto correspondente. Exclusões físicas de insumos e estados cadastrais anteriores à foto ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:1163-1182`, `app/escala/models.py:1861-1889`.

Execução e resultado da sonda em produção [nao verificado].

## 3. Quando levar ao DP

| Resultado da sonda | Decisão |
|---|---|
| Zero mudanças materiais no FM e DiaPago, universo igual, nenhuma alteração de existência de linha | Nada a levar ao DP |
| TETO com mudança de rubrica | Lista ao DP com antes e depois |
| FATO NOVO com mudança de rubrica | Lista ao DP com o fato identificado |
| SEM CAUSA | Lista ao DP, com causa pendente de apuração |
| Entrada, saída ou alteração de existência de linha | Lista para conferência do DP |

A L-113 prevê aviso ao DP quando o gravado entregue muda. O corte específico da competência 11 determina atualizar a lista da homologação com os novos minutos. `app/docs/LEIS.md:161`, `app/docs/RE

[truncado em 20000 de 20407 caracteres]

## 23/12 06:55 · sessao 037490d5573b · - · - · origem=Ronald (tmux)

- Cron diário `processar_cartorio --apply` às 06:27, 07:10 e 07:22, respectivamente para empresas 2, 3 e 4. A expressão “cartório das 07:22” corresponde ao último disparo. `app/config/crons.py:17,668-671` e `app/docs/CRONS.md:72`.
- Seleciona colaboradores distintos com células anteriores a hoje, da empresa indicada, sem filtro de situação ou competência. `app/ponto/management/commands/processar_cartorio.py:25-29,47-71`.
- O julgamento verifica a impressão dos insumos e pula células em dia, respeitando as guardas. A lavra da célula que altera veredito ou ata aciona o fechamento por evento da competência a que pertence seu dia. `app/ponto/services/cartorio.py:1657-1694,2209-2241`, `app/ponto/portas/celula.py:1551,1608-1628,1868-1889`, `app/ponto/services/fechamento.py:1993-2000,2374-2387,2401-2406`.
- A competência 11 não consta da guarda. O comando mensal `recalcular_fechamento` não tem cron próprio. `app/ponto/services/fechamento.py:39-53`, `app/config/crons.py:1239-1249`.
- A execução efetiva em produção e os colaboradores recalculados são [nao verificado].
- Conforme decisão fornecida em x_4, qualquer mudança segue à lista ao DP. Os grupos qualificam a diferença para essa lista. [nao verificado] quanto à localização da decisão em arquivo do repositório.

_6716 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
