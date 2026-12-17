# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 19:05** · publicado em **17/12/2026 19:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 19:05 · sessao 83d75e5032d8 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO integrado e a suíte Django da cópia | onde: app/ponto/tests/test_teto_vira_aviso.py:153

A cura está na cópia sobre `21d230c64dffc61d92b26975bf6021d61c1352cc`. Os três fechos usam a mesma guarda de 26 h. O teto diário gera aviso depois de a borda ser aceita. O leitor usa o resultado final e deduplica pelas duas PKs. Guardei no carimbo também a duração já medida no fecho, para a lavra só converter a unidade. `app/ponto/turnos.py:172`, `app/ponto/turnos.py:186`, `app/ponto/turnos.py:380`, `app/ponto/turnos.py:1072`, `app/ponto/turnos.py:1165`, `app/ponto/turnos.py:1476`

A lavra conserva a chave `par_separado_pelo_teto` e o formato dos itens. O marcador `pares_fechados` fica no retrato e permite à tela preservar a redação histórica de par separado. A lista continua encaminhando pelo dono lavrado pelo juiz. Conferi em memória o texto, os minutos e o dono nos dois formatos. A ajuda do comando de lavra ainda descreve a regra antiga. `app/ponto/services/teto_na_lista.py:13`, `app/ponto/services/teto_na_lista.py:72`, `app/ponto/services/teto_na_lista.py:88`, `app/escala/services/cadastro_realidade.py:426`, `app/escala/services/cadastro_realidade.py:1090`, `app/ponto/management/commands/lavrar_teto_do_dia.py:20`

**Verificação local.** Com adaptação dos imports do Django, rodei 63 testes de pareamento e contrato na cópia, 11 controles na base e 43 testes da catraca estrutural. Os oito casos de mudança exercitados na base falharam por asserção. Cada um dos oito mutantes abaixo provocou a falha indicada e passou em `git apply --check`. A execução integrada dos domingos, do feriado, da lavra e da bateria A6/A6b fica [nao verificado]. O ambiente não oferece `django.test`. A suíte, o aceite do Code e a verificação do opus ficam [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:38`, `app/ponto/tests/test_teto_vira_aviso.py:106`, `app/core/tests/test_medida_turno_do_par.py:510`

### Dez domingos

O **antes** vem do raspado x_3 §6. O **depois** é a expectativa da fixture, com teto de **732 min**. Cada linha cobra as duas pontas do par, a presença da entrada no espelho e as duas pontas pendentes na Gestão, com estado `sem_decisao` e zero HE automática. A fixture explicita vigência, saída ativa, piso zero, extra declarada zero e ausência de decisão. Execução integrada e efeito financeiro de produção [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:15`, `app/ponto/tests/test_teto_vira_aviso.py:113`, `app/ponto/tests/test_teto_vira_aviso.py:163`

| Caso no raspado x_3 §6 | Antes | Depois esperado na fixture |
|---|---|---|
| col129 · 25/10 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 01/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 08/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 15/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 29/11 · 17:32 → 06:32 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 238 + 50 min |
| col155 · 25/10 · 17:28 → 06:29 | Entrada aberta e saída órfã | Par de 781 min com aviso, pendência 242 + 47 min |
| col155 · 01/11 · 17:29 → 06:31 | Entrada aberta e saída órfã | Par de 782 min com aviso, pendência 241 + 49 min |
| col155 · 15/11 · 17:29 → 06:32 | Entrada aberta e saída órfã | Par de 783 min com aviso, pendência 241 + 50 min |
| col155 · 22/11 · 17:30 → 06:28 | Entrada aberta e saída órfã | Par de 778 min com aviso, pendência 240 + 46 min |
| col155 · 29/11 · 17:28 → 06:29 | Entrada aberta e saída órfã | Par de 781 min com aviso, pendência 242 + 47 min |

### Inversões do aval TETO-VIRA-AVISO-1712-1805

| Caso | Antes | Depois |
|---|---|---|
| col879, com o papel das batidas declarado na fixture | Candidata de 1.287 min recusada | Fecha com aviso sobre 780 min. Papel da entrada em produção [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:23` |
| Col129 A | Par de 780 min separado | Fecha com aviso sobre 732 min. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36` |
| Col129 E | Par de 918 min separado, com registro no C9 | Fecha com aviso sobre 780 min. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:69` |
| Col129 F | Entrada aberta e órfã reconhecidas entre instâncias | Um aviso para o par fechado mesmo com cópias das duas pontas. A prova de troca real de vínculo fica [nao verificado]. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84`, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| L-115 no O68b | Candidata posicional recusada pelo teto de 720 min | Fecha com aviso de 752 min. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249` |
| Pino A6 | Esperava turno aberto e zero trabalhado | Cobra par fechado de 1.020 min, aviso sobre 960 min e 1.020 min trabalhados. A execução pelo motor fica [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:2248` |
| Cadastro x Realidade | Mostrava o par separado | Mostra a jornada fechada para conferência. O cadastro corrigido continua tirando a linha. Os testes de dono BATIDA agora têm uma entrada realmente sem saída. Execução Django [nao verificado]. `app/ponto/tests/test_col129_teto_vira_lista.py:71`, `app/ponto/tests/test_col129_teto_vira_lista.py:211`, `app/ponto/tests/test_col129_teto_vira_lista.py:250` |

Os demais REDs de mudança cobrem o cadastro de 23 h que antes admitia 26 h + 1 min, a pausa deslocada que agora carimba só a saída aceita e o O95 que fecha a candidata de 750 min sobre teto de 720 min após a batida posterior. O feriado sintético é previsto na escala e cobra aviso, pendência visível e zero HE automática pelas pontas [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:49`, `app/ponto/tests/test_teto_vira_aviso.py:81`, `app/ponto/tests/test_teto_vira_aviso.py:93`, `app/ponto/tests/test_teto_vira_aviso.py:211`

Os controles passaram na base e na cópia em memória. Incluem 26 h exatas e 26 h + 1 min sem marcos, saída esquecida seguida de nova entrada, plantão 12×36 com pausa na madrugada, L-084, par dentro do teto e recusas da absorção. A lista nominal por colab, dia e valor para o DP antes do pouso fica [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:39`, `app/ponto/tests/test_teto_vira_aviso.py:57`, `app/ponto/tests/test_teto_vira_aviso.py:67`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:77`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:96`, `app/docs/PROMPTS.md:3975`

### Mutantes

**1. Teto diário volta a cortar no fluxo.** Falha na geometria da pausa deslocada. Um par simples pode ser recuperado pelo O68b, por isso a pausa é a prova desse sítio. `app/ponto/tests/test_teto_vira_aviso.py:87`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1432,5 +1432,7 @@
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                marcos_do_fecho = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
+                if (_excede_envelope_de_fecho(dur_s)
+                        or dur_s > _teto_s_da_jornada(marcos_do_fecho, ENVELOPE_FECHO_SEGUNDOS)):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
```

**2. Teto diário volta a cortar no O68b.** Falha no fecho da candidata posicional. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:253`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1070,5 +1070,5 @@
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or (dur_s > teto_s):
             i += 1
             continue
```

**3. Teto diário volta a cortar no O95.** Falha no fecho da pausa sem volta após o fato posterior. `app/ponto/tests/test_teto_vira_aviso.py:99`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,5 +1163,5 @@
             out.append(t)
             continue
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             out.append(t)
             continue
```

**4. Remove o corte de 26 h.** Falha nas duas recusas de 26 h + 1 min. `app/ponto/tests/test_teto_vira_aviso.py:46`, `app/ponto/tests/test_teto_vira_aviso.py:53`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -379,5 +379,5 @@
 
 def _excede_envelope_de_fecho(dur_s):
-    return dur_s > ENVELOPE_FECHO_SEGUNDOS
+    return False
 
 
```

**5. Carimba antes de aceitar a borda.** Falha porque a ida ao intervalo recebe o carimbo. `app/ponto/tests/test_teto_vira_aviso.py:89`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1432,4 +1432,8 @@
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
+                marcos = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
+                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
+                if do_dia:
+                    _declara_excesso_do_teto(cur["entrada"], b, marcos, teto_s, dur_s)
                 if _excede_envelope_de_fecho(dur_s):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
@@ -1471,8 +1475,4 @@
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     continue
-                marcos = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
-                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
-                if do_dia:
-                    _declara_excesso_do_teto(cur["entrada"], b, marcos, teto_s, dur_s)
                 cur["batidas"].append(b)
                 turnos.append(_mk(cur, b, _vespera(cur), cont_max_s))
```

**6. Leitor volta a exigir turno aberto.** Falha na contagem do aviso do col129. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:42`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -192,5 +192,5 @@
     out, vistos = [], set()
     for t in turnos:
-        if t.aberto or t.entrada is None or t.saida is None:
+        if not t.aberto or t.entrada is None or t.saida is None:
             continue
         carimbo = getattr(t.saida, '_excesso_do_teto', None)
```

**7. Publica aviso em L-084.** Falha porque o par com as duas pontas distantes passa a aparecer na lista. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:61`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -173,11 +173,4 @@
     """Registra na saída do par aceito os marcos e o teto usados pelo juiz."""
     if dur_s <= teto_s:
-        return
-    from ponto.motor_calculo_v2 import MotorBase
-
-    # L-084: o cadastro não descreve o dia quando as duas pontas se afastam.
-    limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
-    if (_dist_marco(entrada.timestamp, [marcos[0]]) > limite
-            and _dist_marco(saida.timestamp, [marcos[1]]) > limite):
         return
     saida._excesso_do_teto = (entrada, marcos, teto_s, dur_s)
```

**8. Deduplica por instância.** Falha porque as cópias do mesmo par passam a produzir dois avisos. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:94`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -199,7 +199,8 @@
         entrada, marcos, teto_s, vao_s = carimbo
         par = (_k(t.entrada), _k(t.saida))
-        if _k(entrada) != par[0] or par in vistos:
+        instancias = (id(t.entrada), id(t.saida))
+        if _k(entrada) != par[0] or instancias in vistos:
             continue
-        vistos.add(par)
+        vistos.add(instancias)
         out.append({'data_turno': t.data_turno, 'entrada': t.entrada, 'saida': t.saida,
                     'hi': marcos[0], 'hf': marcos[1],
```

## 17/12 18:58 · sessao 7e1e4d7deb86 · FOLHA-ESTRATIFICA-1712-1845 · censo · origem=Code

RESUMO: outubro 161 afetados, novembro 0 e dezembro 4; falsos positivos por filtro [nao verificado] | proximo: rodar o roteiro na sombra | onde: app/docs/RELATO.md:9418

- **Batida criada, retratada ou reapresentada e ajuste manual.** `Batida.criado_em` e `retratada_em` datam os atos. A auditoria da batida cobre mudanças de `retratada_em`, inclusive quando a reapresentação limpa o campo. `origem='manual'` identifica o ajuste feito por batida. Commit do escritor [nao verificado]. app/ponto/models.py:12, app/ponto/models.py:69, app/ponto/services/retratar_humano.py:200
- **Célula gerada, regenerada ou editada.** `gerada_em`, `regenerada_em` e `editada_em` datam os atos. `regeneracoes`, `dna_anterior` e `dna` permitem comparar a última regeneração. O roteiro testa separadamente a mudança de escala no DNA e a mudança no desenho do intervalo. O histórico completo do contrato do intervalo no template fica [nao verificado]. O admin permite datar a edição do template, e o DNA só congela parte do contrato. Isso impede atribuir toda mudança de duração ou indenização a uma edição datada do contrato. Commit dos escritores [nao verificado]. app/escala/models.py:1836, app/escala/models.py:1857, app/escala/admin.py:19, app/escala/services/cadastro_tipo.py:304, app/ponto/management/commands/gerar_celulas.py:73
- **Abono, ausência e decisão de HE.** Justificativa tem `aprovada_em`. Ausência tem `criado_em`, `aprovada_em` e `atualizado_em`. Decisão de HE tem `decidida_em`, `atualizada_em` e `revogada_em`. O último toque em ausência é um filtro candidato e pode incluir edição sem efeito no cálculo. Commits dos escritores [nao verificado]. app/ponto/models.py:164, app/ponto/models.py:820, app/ponto/models.py:1368, app/ponto/models.py:1386
- **Escala, vínculo e ajuste automático.** `HistoricoVinculo.criado_em` data o ato, e a vigência recorta seu alcance. A auditoria de `EscalaColaborador` complementa o histórico. O ajuste automático e seu desfazimento têm marcas próprias. Para restauração direta do mensal, a porta pode limpar `derivado_em`; a atribuição desse ajuste pelo carimbo da linha fica [nao verificado]. `DiaPago` também chama de ajuste a linha mensal de DSR e banco, que tem valor e carimbo de lavratura, sem dia próprio. Commits dos escritores [nao verificado]. app/colaboradores/models.py:548, app/colaboradores/services/vinculo.py:348, app/escala/services/escala_auto_executor.py:20, app/ponto/services/fechamento.py:1679, app/ponto/services/dia_pago.py:382
- **Feriado alterado.** A trilha da tela guarda data do ato e alcance antes e depois. O filtro pergunta ao juiz de alcance se a alteração inclui ou exclui a pessoa na janela. A importação nacional usa `get_or_create` sem a mesma trilha por ato, e o modelo tem a data do feriado. A data de cadastro por essa via fica [nao verificado], o que impede medir seu filtro temporal de forma completa. Commit dos escritores [nao verificado]. app/core/views_config.py:75, app/core/views_config.py:144, app/core/views_config.py:194, app/core/feriados.py:57, app/core/models.py:5
- **Rubrica do Domínio.** O cadastro atual entra na projeção do TXT. O modelo e a porta de vincular ou desvincular carecem de carimbo histórico próprio. A alteração de rubrica depois da derivação fica [nao verificado], o que impede imprimi-la como filtro temporal avaliado. Commit dos escritores [nao verificado]. app/folha/models.py:46, app/folha/rubricas.py:17, app/folha/export.py:1109
- **Regras com pouso registrado.** `0d1e5ddf5`, em 25/11 às 06:3x, mudou a âncora da janela de HE para o dia do turno. O atributo é a entrada de um turno noturno ou que cruza a meia-noite em dia civil diferente do dia julgado. `b81fa076e`, registrado no ar em 29/11 às 21:01, alcança trabalho em folga no feriado sob a janela de HE. `54f9b267e`, registrado no ar em 04/12 às 20:25, fornece a candidata de feriado herdado pelo dia do turno. `60b7c7c0a`, deploy em 05/12 às 11:40:41, alcança a cauda após o marco de saída de turno que cruza, no 12x36 e no Comercial. O roteiro considera a exposição quando nenhuma mudança de insumo foi observada nas fontes lidas. Para pousos com hora aproximada, conta separadamente os carimbos na faixa de incerteza. app/docs/RELATO.md:10229, app/ponto/motor_calculo_v2.py:1715, app/docs/RELATO-ARQUIVO.md:57955, app/docs/RELATO-ARQUIVO.md:57960, app/ponto/motor_calculo_v2.py:1643, app/docs/RELATO.md:3184, app/docs/RELATO.md:14896, app/docs/RELATO.md:7113, app/ponto/motor_calculo_v2.py:829, app/ponto/motor_calculo_v2.py:1900
- **Intervalo sem horário e jornada curta.** O roteiro conta esses atributos para comparar falsos positivos e falsos negativos. O pouso `149a38f6d`, em 13/12 às 09:53, foi da validação de cadastro. Para a regra de folha de até quatro horas sem pausa batida, o registro de 17/12 ainda aponta construção. Um pouso dessa regra anterior ao instante fixo fica [nao verificado]. app/escala/models.py:6, app/docs/BACKLOG.md:2947, app/docs/BACKLOG.md:2902, app/docs/RELATO.md:9293
- **Dia e validação.** O roteiro confronta `DiaPago` com as leituras reais dos três campos da grade e de `horas_falta`, quando as somas fecham com os mensais. Para as demais rubricas, o recálculo em leitura entrega o mensal e a distribuição diária passa pelo escritor de `DiaPago`. A localização diária dessas diferenças fica [nao verificado]. A competência 09 usa os mesmos filtros, e os números de controle e a duração efetiva dependem da execução na sombra [nao verificado]. O limite do roteiro é de 95 minutos, com limite adicional por comando SQL. app/ponto/services/fechamento.py:1129, app/ponto/services/fechamento.py:1293, app/ponto/services/fechamento.py:1356, app/ponto/services/fechamento.py:1417, app/ponto/services/dia_pago.py:382, bin/sonda_leitura.sh:5

```python
import io
import json
import logging
import signal
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, timedelta
from decimal import Decimal
from itertools import combinations
from types import SimpleNamespace

sys.dont_write_bytecode = True

ANO = 2026
MESES = (9, 10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
ZERO = Decimal(0)
EPS_DIA = Decimal("0.000001")
ESPERADO = {10: 161, 11: 0, 12: 4}

FILTROS_DADOS = (
    "batida_criada", "batida_retratada_ou_reapresentada", "ajuste_manual_de_batida",
    "celula_gerada", "celula_regenerada", "celula_editada",
    "escala_mudou_no_dna", "contrato_intervalo_mudou_no_dna",
    "justificativa_aprovada", "ausencia_lancada_decidida_ou_editada",
    "decisao_he_alterada", "vinculo_alterado", "ajuste_automatico_de_escala",
    "template_editado_no_admin", "feriado_alterou_alcance",
)

# app/docs/RELATO.md:10229, app/docs/RELATO-ARQUIVO.md:57955,
# app/docs/RELATO-ARQUIVO.md:57960, app/docs/RELATO.md:14896,
# app/docs/RELATO.md:14983, app/docs/RELATO.md:7113
POUSOS = {
    "janela_he_ancorada_no_dia_do_turno": (
        "2026-11-25T06:30:00-03:00", "2026-11-25T06:40:00-03:00", "0d1e5ddf5"
    ),
    "liberacao_l097_da_folga_no_feriado": (
        "2026-11-29T20:30:00-03:00", "2026-11-29T21:02:00-03:00", "b81fa076e"
    ),
    "feriado_herdado_pelo_dia_do_turno": (
        "2026-12-04T19:33:00-03:00", "2026-12-04T20:26:00-03:00", "54f9b267e"
    ),
    "cauda_do_turno_que_cruza_na_janela_he": (
        "2026-12-05T11:40:41-03:00", "2026-12-05T11:40:41-03:00", "60b7c7c0a"
    ),
}
FILTROS = FILTROS_DADOS + tuple(POUSOS)

FONTES_INCOMPLETAS = (
    "contrato_intervalo_historico_completo_do_template",
    "rubrica_data_da_alteracao",
    "feriado_data_de_importacao_sem_trilha",
    "restauracao_direta_do_mensal_data_da_derivacao_original",
)


class PrazoDaSonda(BaseException):
    pass


class DescartarSaida(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Leituras:
    def __init__(self, transacao):
        self.transacao = transacao
        self.falhas = defaultdict(Counter)
        self.incerto = set()

    def falhou(self, fonte, exc, pessoas=()):
        self.falhas[fonte][type(exc).__name__] += 1
        self.incerto.update(pessoas)

    def obter(self, fonte, consulta, padrao, pessoas=()):
        try:
            with self.transacao.atomic():
                return consulta()
        except Exception as exc:
            self.falhou(fonte, exc, pessoas)
            return padrao


def decimal(valor):
    return None if valor is None else Decimal(str(valor))


def publicada(somas): [nao verificado]
    return {campo: float(round(valor, 6)) for campo, valor in sorted(somas.items())}


def dias_de(ini, fim):
    return (ini + timedelta(days=n) for n in range((fim - ini).days + 1))


def data_auditada(valor):
    return date.fromisoformat(valor) if valor and valor != "None" else None


def contrato_no_dna(dna):
    marcos = dna.get("marcos") or {}
    return (dna.get("intervalo_livre"), *(marcos.get(k) for k in
             ("hii", "hfi", "hii2", "hfi2")))


def depois(instante, lavra):
    return bool(instante and lavra and lavra < instante <= AGORA)


def por_pessoa(linhas, chave="colaborador_id"):
    grupos = defaultdict(list)
    for linha in linhas:
        grupos[getattr(linha, chave)].append(linha)
    return grupos


def juntar_evidencias(mes, gravados, leituras):
    from django.contrib.admin.models import CHANGE, LogEntry
    from django.db.models import Q
    from django.utils import timezone
    from colaboradores.models import HistoricoVinculo
    from core.feriados import alcanca, lugar_do_vinculo
    from core.models import Feriado, LogAuditoria
    from escala.alimentacao import vinculo_do_dia
    from escala.models import CelulaDia, EscalaColaborador
    from escala.services.escala_auto_executor import MARCA, MARCA_DESFEITO
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.janela_he import marco_de_saida, saida_efetiva
    from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
    from ponto.models import Ausencia, Batida, DecisaoHE, Justificativa
    from ponto.motor_calculo_v2 import CICLOS_FERIADO_SIMPLES
    from ponto.turnos import _carregar_dias_das_batidas, intervalos_do_turno

    fatos = defaultdict(set)
    atributos = defaultdict(set)
    janelas = {
        cid: janela_fechamento(mes, ANO, f.colaborador.empresa)
        for cid, f in gravados.items()
    }
    if not janelas:
        return fatos, atributos, janelas

    ids = set(janelas)
    ini = min(i for i, _ in janelas.values())
    fim = max(f for _, f in janelas.values())
    inicio_bat, fim_bat = limites_das_batidas_da_apuracao(ini, fim)
    lavras = {cid: f.derivado_em for cid, f in gravados.items()}
    desde = min((v for v in lavras.values() if v and v <= AGORA), default=AGORA)

    def lista(fonte, qs):
        return leituras.obter(fonte, lambda: list(qs.order_by()), [], ids)

    def marcar(cid, instante, nome):
        if depois(instante, lavras[cid]):
            fatos[cid].add(nome)

    batidas = lista("batida_carimbos", Batida.objects.filter(
        colaborador_id__in=ids, timestamp__range=(inicio_bat, fim_bat)
    ).only("colaborador_id", "timestamp", "origem", "criado_em", "retratada_em"))
    batida_por_pk = {}
    for b in batidas:
        cid = b.colaborador_id
        a, z = janelas[cid]
        ba, bz = limites_das_batidas_da_apuracao(a, z)
        if not ba <= b.timestamp <= bz:
            continue
        batida_por_pk[b.pk] = b
        marcar(cid, b.criado_em, "batida_criada")
        marcar(cid, b.retratada_em, "batida_retratada_ou_reapresentada")
        if b.origem == "manual":
            marcar(cid, b.criado_em, "ajuste_manual_de_batida")

    celulas = {(c.colaborador_id, c.data): c for c in lista(
        "celula_carimbos_e_dna", CelulaDia.objects.filter(
            colaborador_id__in=ids, data__range=(ini, fim)
        ).only("colaborador_id", "data", "escala_geradora_id", "trabalha", "dna",
               "dna_anterior", "regeneracoes", "gerada_em", "regenerada_em", "editada_em")
    )}
    for (cid, d), c in celulas.items():
        a, z = janelas[cid]
        if not a <= d <= z:
            continue
        marcar(cid, c.gerada_em, "celula_gerada")
        marcar(cid, c.editada_em, "celula_editada")
        marcar(cid, c.regenerada_em, "celula_regenerada")
        if not (c.regeneracoes and depois(c.regenerada_em, lavras[cid])):
            continue
        if not isinstance(c.dna_anterior, dict) or not isinstance(c.dna, dict):
            atributos[cid].add("regeneracao_sem_par_de_dna")
            continue
        if c.dna_anterior.get("tipo_escala_id") != c.dna.get("tipo_escala_id"):
            fatos[cid].add("escala_mudou_no_dna")
        if contrato_no_dna(c.dna_anterior) != contrato_no_dna(c.dna):
            fatos[cid].add("contrato_intervalo_mudou_no_dna")

    for j in lista("justificativa_aprovada_em", Justificativa.objects.filter(
        colaborador_id__in=ids, data_turno__range=(ini, fim), aprovada_em__gt=desde
    ).only("colaborador_id", "data_turno", "aprovada_em")):
        cid = j.colaborador_id
        a, z = janelas[cid]
        if a <= j.data_turno <= z:
            marcar(cid, j.aprovada_em, "justificativa_aprovada")

    ausencias = Ausencia.objects.filter(colaborador_id__in=ids, data__lte=fim).filter(
        Q(data__gte=ini) | Q(data_fim__gte=ini)
        | Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)
    ).filter(Q(criado_em__gt=desde) | Q(aprovada_em__gt=desde) | Q(atualizado_em__gt=desde))
    for aus in lista("ausencia_carimbos", ausencias.only(
        "colaborador_id", "data", "data_fim", "tipo", "criado_em", "aprovada_em", "atualizado_em"
    )):
        cid = aus.colaborador_id
        a, z = janelas[cid]
        ultimo = aus.data_fim
        if ultimo is None:
            ultimo = z if aus.tipo in Ausencia.TIPOS_EM_ABERTO else aus.data
        if aus.data <= z and ultimo >= a:
            for instante in (aus.criado_em, aus.aprovada_em, aus.atualizado_em):
                marcar(cid, instante, "ausencia_lancada_decidida_ou_editada")

    decisoes = {}
    for he in lista("decisao_he_carimbos", DecisaoHE.objects.filter(
        colaborador_id__in=ids, data__range=(ini, fim)
    ).only("colaborador_id", "data", "estado", "origem", "decidida_em",
           "atualizada_em", "revogada_em")):
        cid = he.colaborador_id
        a, z = janelas[cid]
        if a <= he.data <= z:
            if he.revogada_em is None or (he.origem == DecisaoHE.ORIGEM_SISTEMA
                                          and he.estado == DecisaoHE.NAO):
                decisoes[cid, he.data] = he.estado
            for instante in (he.decidida_em, he.atualizada_em, he.revogada_em):
                marcar(cid, instante, "decisao_he_alterada")

    historicos = HistoricoVinculo.objects.filter(
        colaborador_id__in=ids, criado_em__gt=desde,
        tipo__in=("posto", "escala", "ancora", "folgas", "vinculo"),
    ).only("colaborador_id", "data", "vigencia_ini", "vigencia_fim", "criado_em", "obs")
    for hist in lista("historico_vinculo", historicos):
        cid = hist.colaborador_id
        a, z = janelas[cid]
        if (hist.vigencia_ini or hist.data) <= z and (hist.vigencia_fim or z) >= a:
            marcar(cid, hist.criado_em, "vinculo_alterado")
            if (hist.obs or "").startswith((MARCA, MARCA_DESFEITO)):
                marcar(cid, hist.criado_em, "ajuste_automatico_de_escala")

    vinculos = lista("vinculo_e_template", EscalaColaborador.objects.filter(
        colaborador_id__in=ids
    ).select_related("tipo_escala", "posto__municipio"))
    vinculo_por_pk = {e.pk: e for e in vinculos}
    por_colab = por_pessoa(vinculos)
    templates = defaultdict(list)
    for e in vinculos:
        templates[str(e.tipo_escala_id)].append(e)

    auditoria = LogAuditoria.objects.filter(criado_em__gt=desde, criado_em__lte=AGORA)
    auditoria = auditoria.filter(
        Q(modelo="Batida", objeto_id__in=batida_por_pk)
        | Q(modelo="EscalaColaborador", objeto_id__in=vinculo_por_pk)
        | Q(modelo="Feriado", acao__in=("criar", "editar", "excluir"))
    ).only("modelo", "objeto_id", "acao", "criado_em", "valor_antes", "valor_depois")
    feriados_auditados = defaultdict(list)
    campos_vinculo = {
        "tipo_escala", "posto", "ativa", "data_inicio", "data_fim",
        "data_ancora_colaborador", "origem_ancora", "folga_calendario",
        "trabalha_em_feriado",
    }
    for log in lista("auditoria_batida_vinculo_feriado", auditoria):
        antes, agora = log.valor_antes or {}, log.valor_depois or {}
        try:
            if log.modelo == "Batida":
                if ("retratada_em" in antes.keys() | agora.keys()
                        and antes.get("retratada_em") != agora.get("retratada_em")):
                    b = batida_por_pk[log.objeto_id]
                    marcar(b.colaborador_id, log.criado_em, "batida_retratada_ou_reapresentada")
            elif log.modelo == "EscalaColaborador":
                e = vinculo_por_pk[log.objeto_id]
                cid = e.colaborador_id
                a, z = janelas[cid]
                mudou = any(antes.get(k) != agora.get(k) for k in campos_vinculo)
                if mudou and log.acao != "regenerar_celulas_vinculo":
                    for foto in (antes, agora):
                        inicio = data_auditada(foto.get("data_inicio")) or e.data_inicio
                        final = (data_auditada(foto["data_fim"]) if "data_fim" in foto
                                 else e.data_fim)
                        if inicio <= z and (final is None or final >= a):
                            marcar(cid, log.criado_em, "vinculo_alterado")
            else:
                fotos = {}
                for lado, foto in (("antes", antes), ("depois", agora)):
                    if foto:
                        fotos[lado] = (
                            data_auditada(foto["data"]),
                            SimpleNamespace(abrangencia=foto["abrangencia"],
                                            uf=foto.get("uf"), municipio=foto.get("municipio")),
                        )
                datas = {d for d, _ in fotos.values() if d is not None}
                if not datas:
                    raise ValueError("feriado sem foto datada")
                for d in datas:
                    feriados_auditados[d].append((log.criado_em, fotos))
        except Exception as exc:
            leituras.falhou("auditoria_" + log.modelo, exc, ids)

    for log in lista("template_log_admin", LogEntry.objects.filter(
        content_type__app_label="escala", content_type__model="tipoescala",
        action_flag=CHANGE, action_time__gt=desde, action_time__lte=AGORA,
        object_id__in=templates,
    ).only("object_id", "action_time")):
        for e in templates[log.object_id]:
            cid = e.colaborador_id
            a, z = janelas[cid]
            if e.data_inicio <= z and (e.data_fim is None or e.data_fim >= a):
                marcar(cid, log.action_time, "template_editado_no_admin")

    feriados = defaultdict(list)
    for f in lista("feriado_cadastro_atual", Feriado.objects.filter(data__range=(ini, fim))):
        feriados[f.data].append(f)

    for cid, (a, z) in janelas.items():
        if lavras[cid] is None:
            atributos[cid].add("derivado_em_ausente")
        elif lavras[cid] > AGORA:
            atributos[cid].add("derivado_em_posterior_ao_corte")
        for nome in FONTES_INCOMPLETAS:
            atributos[cid].add(nome)
        try:
            for d in dias_de(a, z):
                if d not in feriados_auditados:
                    continue
                lugar = lugar_do_vinculo(vinculo_do_dia(cid, d, por_colab[cid], celulas))
                for instante, fotos in feriados_auditados[d]:
                    alcance = {
                        lado for lado, (data_f, feriado) in fotos.items()
                        if data_f == d and alcanca(feriado, lugar)
                

[truncado em 20000 de 39341 caracteres]

## 17/12 18:52 · sessao 592f0bd6b5b0 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir os REDs integrados | onde: app/core/respostas.py:116

1. **Juiz.** Com `recusar_fragmento`, o padrão também passa pela checagem do último `partial`. Um valor preenchido cai em `/`. Um valor vazio preserva o padrão. O teste também cobra o resultado sem a opção. Em execução isolada do método de teste, a base e o mutante falharam em quatro subcasos e a cópia passou. `app/core/respostas.py:115` `app/core/tests/test_destino_volta.py:47`
2. **Folha e Exportar.** O teste da Folha confere o trio dos seletores dentro do formulário POST. O teste da Prévia, partindo de cada tela, confere os três ocultos do mini-formulário. A comparação por contagem acusa campos ausentes ou duplicados. Com a view e a asserção executadas em memória, a Prévia passou e o mutante falhou pela ausência de `('mes', '9')`. `app/folha/tests/test_volta_do_fechamento.py:116` `app/folha/tests/test_volta_do_fechamento.py:125` `app/folha/tests/test_volta_do_fechamento.py:195`
3. **Histórico, Inteligência e Retrato.** Cada percurso já tem a asserção correspondente. Os quatro mutantes abaixo isolam Histórico, alerta, tabela e barra OOB. A execução integrada desses REDs fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:237` `app/core/tests/test_setas_voltar_origem.py:267` `app/core/tests/test_setas_voltar_origem.py:271` `app/folha/tests/test_volta_do_fechamento.py:164`
4. **Reescolha.** O teste existente de Chromium agora reescolhe a empresa depois de limpar e alterar o período. Cobra a ida com empresa e `07/2024`, a competência aberta e a volta limpa para Folha. A execução no Chromium fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:207` `app/core/tests/test_setas_voltar_origem.py:217` `app/core/tests/test_setas_voltar_origem.py:226`
5. **Escopo.** A única alteração de produção está no retorno do juiz. O arquivo `holerite/tests/test_holerite_destino_volta.py` está ausente na cópia. Os testes existentes de volta do Holerite ficam em `app/core/tests/test_setas_voltar_origem.py:326` e `app/core/tests/test_setas_voltar_origem.py:372`. A suíte Django fica [nao verificado]. `app/core/respostas.py:116`

### Mutantes

Os seis blocos passaram em `git apply --check` na raiz da cópia.

**1. Juiz.** Remove a recusa de fragmento do padrão. `test_juiz_recusa_fragmento_tambem_no_padrao` falhou no `assertEqual` que cobra `/` e recebeu `/padrao/?partial=0`. `app/core/tests/test_destino_volta.py:57`

```diff
--- a/app/core/respostas.py
+++ b/app/core/respostas.py
@@ -115,4 +115,3 @@
     if recusar_fragmento and _parametros_url(query_final).get('partial', [''])[-1]:
-        return padrao if (_destino_permitido(request, padrao)
-                         and not _parametros_url(urlsplit(padrao).query).get('partial', [''])[-1]) else '/'
+        return padrao if _destino_permitido(request, padrao) else '/'
     if sem_mescla:
```

**2. Folha e Exportar.** Remove o mês oculto da Prévia. Em `test_previa_da_folha_e_do_exportar_volta_a_cada_pai`, a asserção do trio cobrou `('mes', '9')` e encontrou zero ocorrências na execução isolada. `app/folha/tests/test_volta_do_fechamento.py:122` `app/folha/tests/test_volta_do_fechamento.py:204`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -421,3 +421,2 @@
         partes.append('<input type="hidden" name="empresa" value="' + str(empresa.pk) + '">')
-        partes.append('<input type="hidden" name="mes" value="' + str(mes) + '">')
         partes.append('<input type="hidden" name="ano" value="' + str(ano) + '">')
```

**3. Histórico.** Faz o perfil com edição voltar à Folha. Em `test_historico_volta_a_uma_tela_que_o_perfil_pode_abrir`, a asserção esperada para o RED é `assertTemplateUsed(volta, template)`, com `folha/exportar.html` no subcaso com edição. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:242` `app/core/tests/test_setas_voltar_origem.py:254`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -540,3 +540,3 @@
     from django.shortcuts import render
-    rota_volta, rotulo_volta = ('folha:exportar', 'Exportar') if tem_acao(
+    rota_volta, rotulo_volta = ('folha:index', 'Exportar') if tem_acao(
         request.user, 'editar_folha',
```

**3. Inteligência, alerta.** Retira a origem do link **Ver perfil**. Em `test_alerta_e_tabela_de_inteligencia_voltam_com_os_filtros`, o subcaso `ida='alerta'` cobra `assertEqual(voltas, [destino])` com a URL filtrada da Inteligência. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:267` `app/core/tests/test_setas_voltar_origem.py:287`

```diff
--- a/app/templates/inteligencia/index.html
+++ b/app/templates/inteligencia/index.html
@@ -61,3 +61,3 @@
       {% if a.colaborador %}
-      <a href="{% next_para 'colaboradores:detalhe' a.colaborador.id %}" style="font-size:10px;color:#0078d4;text-decoration:none;white-space:nowrap;">Ver perfil</a>
+      <a href="{% url 'colaboradores:detalhe' a.colaborador.id %}" style="font-size:10px;color:#0078d4;text-decoration:none;white-space:nowrap;">Ver perfil</a>
       {% endif %}
```

**3. Inteligência, tabela.** Retira a origem da URL usada para montar o link da linha. No mesmo teste, o subcaso `ida='tabela'` cobra `assertEqual(voltas, [destino])` com a URL filtrada. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:271` `app/core/tests/test_setas_voltar_origem.py:287`

```diff
--- a/app/templates/inteligencia/index.html
+++ b/app/templates/inteligencia/index.html
@@ -252,3 +252,3 @@
 <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
-{% next_para 'colaboradores:detalhe' 0 as detalhe_tabela_url %}
+{% url 'colaboradores:detalhe' 0 as detalhe_tabela_url %}
 <script>
```

**3. Retrato, barra OOB.** Esvazia a origem na inclusão do fragmento. O Fechamento passa a exibir **Painel de Gestão**. Em `test_barra_trocada_volta_com_o_recorte_novo_e_todas_as_empresas`, a asserção esperada para o RED é `assertEqual(len(hrefs), 1)` ao procurar **Voltar**. [nao verificado] `app/templates/ponto/fechamento.html:6` `app/folha/tests/test_volta_do_fechamento.py:89` `app/folha/tests/test_volta_do_fechamento.py:164`

```diff
--- a/app/templates/folha/_retrato_parcial.html
+++ b/app/templates/folha/_retrato_parcial.html
@@ -7,3 +7,3 @@
 {% include "folha/_retrato_lista.html" %}
-{% include "folha/_retrato_barra.html" with oob=1 %}
+{% include "folha/_retrato_barra.html" with oob=1 origem_fechamento="" %}
 {% include "core/_filtro_estados.html" with fu=fu oob=1 %}
```

## 17/12 18:51 · sessao b3f6a00b1652 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: corrigir x_7 e abrir o construtor do teto | onde: app/docs/PROMPTS.md:3979 (recorte x_6), app/ponto/turnos.py:1453

**1. O aval confere com a lei vigente.** No recorte vivo, `RELATO.md:3` é a pergunta das 18:09, respondida pela emenda às 18:44. A pergunta das 17:30 citada no aval original está na linha **4**. A cópia termina em `PROMPTS.md:3978` e ainda mostra a pergunta da 11 pendente. O registro da resposta em `PROMPTS.md:3979` vem de x_6. A confirmação do hash Git da cópia fica [nao verificado]. `app/docs/RELATO.md:3`, `app/docs/RELATO.md:4`, `app/docs/PROMPTS.md:3975`, `app/docs/PROMPTS.md:3979` (x_6).

A V6 substitui o corte diário da opção (c) pelo C9 do par válido. Seguem o corte de 26 h, os separadores Base 3 h, Partido 0 e Plantão 8 h, e a precedência da pausa da ata. A regra vale nos meses abertos. A 10 e a 11 recalculam por evento pela L-113, que conserva a versão anterior do TXT e prevê aviso ao DP quando o gravado exportado muda. O corte posterior da NOTURNO disciplina a valoração da ponta antecipada na obra dele. A estratificação posterior disciplina como medir impacto. Ambos são compatíveis com o aval do pareamento. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:709`, `app/docs/CORTES.md:710`, `x_1_aval_novo.txt:1`.

**2. Os dois motivos do vermelho estão respondidos.** O C9 está definido pela V6 citada no aval. A construção precisa mudar seu contrato porque hoje `pares_separados_pelo_teto` exige entrada aberta e saída órfã. O sítio `turnos.py:1453` confere para o fecho em fluxo, e os pós-passes também consultam o teto. Quanto ao segundo motivo, a emenda retira o veto à 11, inclusive por evento, e dispensa trava nova. `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1453`, `app/ponto/services/teto_na_lista.py:68`, `x_1_aval_novo.txt:1`.

**3. A 09 segue protegida por evento.** Para empresas com TXT vigente na 09/2026, batida e decisão de HE chegam ao escritor mensal, que barra a relavra de `FechamentoMensal` e `DiaPago`. O retrato avulso de `DiaPago` consulta a mesma guarda. Há um teste existente que cobra o veto por evento. Ata e turno materializado têm escritores próprios. `app/folha/export.py:668`, `app/ponto/registro_batida.py:261`, `app/ponto/portas/he.py:250`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:719`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:2195`, `app/ponto/services/dia_pago.py:485`, `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192`, `app/ponto/portas/celula.py:1531`, `app/ponto/nucleo.py:90`.

**4. O brief mantém o motor fora do diff e adota o juiz único. Corrigir antes do despacho.** `x_7_brief_construtor.md:4`, `x_7_brief_construtor.md:31`, `x_7_brief_construtor.md:33`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:156`, `CLAUDE.md:119`.

- **Anexos e métodos.** Corrigir para x_2 aval original, x_1 emenda, x_3 laudo vermelho, x_4 dossiê e tabela dos dez domingos, x_5 laudo anterior. Nos pós-passes, `1071` é O68b, que usa a saída posicional da L-115, e `1162` é O95. `x_7_brief_construtor.md:6`, `x_7_brief_construtor.md:22`, `x_7_brief_construtor.md:40`, `app/ponto/turnos.py:1052`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`.
- **Duração e papel.** Escrever que 26 h exatas passam **pela guarda de duração**. Preservar o `cont_max_s` dos pós-passes sem teto declarado, os pisos e as condições de aceitação das bordas. No col879, provar o efeito do teto com papel válido na fixture e manter a decisão sobre a `E` suspeita no juiz e na conferência existentes. `app/ponto/turnos.py:979`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1356`, `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/docs/LEIS.md:156`.
- **C9 e histórico.** A chave e o formato podem continuar legíveis. A troca de texto precisa preservar o sentido dos snapshots antigos, que registram par separado. Nos novos, provar um aviso por par aceito no resultado final, inclusive na troca de vínculo, e manter o dono vindo do juiz para encaminhar CADASTRO e BATIDA ao admin. `app/ponto/services/teto_na_lista.py:25`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/teto_na_lista.py:86`, `app/ponto/turnos.py:1949`, `app/escala/services/cadastro_realidade.py:439`, `app/docs/LEIS.md:124`.
- **Provas e pouso.** Cobrar pela porta real três resultados distintos nos domingos: par com C9, falsa falta removida no espelho e pendência visível na Gestão com zero HE automática pelas pontas na fixture. Declarar janela vigente, saída ativa, piso, extra declarada e ausência de decisão. Incluir o feriado como conferência na Gestão com zero HE automática pelo excesso. Se a prova exigir alteração no motor, cabe `PAREI !` com linha e efeito. Só os REDs da mudança precisam falhar na base. Os controles preservados precisam passar. Explicitar a lista por colab, dia e valor ao DP e seu registro no RELATO antes do pouso de mão única. `x_7_brief_construtor.md:32`, `x_7_brief_construtor.md:42`, `app/ponto/services/espelho.py:741`, `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1927`, `app/docs/PROMPTS.md:3619`, `app/docs/CORTES.md:707`, `CLAUDE.md:159`, `CLAUDE.md:189`.

Os **2.404 min** são antecipação bruta dos dez domingos de dois colabs. Os **13/13/5 pares** em **9/7/3 colabs** são as contagens por competência na sombra. Cadastro e decisões de HE desses dias, efeito por rubrica, uso da folha pelo DP e execução dos REDs ficam [nao verificado]. `app/docs/RELATO.md:4`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:707`.

## 17/12 18:46 · sessao 4164f554f3a3 · TETO-VIRA-AVISO-1712-1805 · verificador · origem=Code

RESUMO: verde | proximo: abrir o construtor com o x_4 corrigido | onde: app/docs/PROMPTS.md:2852, app/docs/LEIS.md:161

1. **Texto corrigido.** A V6 substitui o veto de `previsto + 4 h` da opção (c) pelo C9 do par válido. Continuam o corte de 26 h, os separadores por classe e a pausa da ata. Pela L-084, duas pontas a mais de 3 h dos marcos indicam cadastro que não descreve o dia. Pela L-115, a última batida depois de pausa fechada pode ser saída pela posição. Pela L-099, o juiz existente dá o dono, CADASTRO e BATIDA vão ao admin e só ESTRUTURA vira cura. A lista de impacto por colab e dia vai ao DP antes do pouso, conforme o aval desta fatia. A cura usa as portas existentes, fica fora do motor e segue o rito de mão única. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:158`, `app/docs/LEIS.md:159`, `CLAUDE.md:118`, `CLAUDE.md:159`, `x_2_aval_teto.txt:1`

2. **Os dois motivos do vermelho estão respondidos.** O C9 fica explícito no contrato. A implementação precisa levar a `teto_na_lista` o excesso do **par fechado**, pois o leitor atual consome a separação em entrada aberta e saída órfã. O x_1 resolve a proteção da 11, inclusive a cláusula de veto por evento que ainda aparece no x_2. **Correção literal do x_4:** “A regra vale para os meses abertos. As competências 10 e 11 recalculam por evento pela L-113, sem trava nova. A 09 segue a guarda vigente da L-092.” `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/teto_na_lista.py:101`, `x_1_aval_novo.txt:1`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`

3. **A 09 tem guarda para a relavra dos valores.** Nas empresas com TXT vigente, o escritor comum veta `FechamentoMensal` e `DiaPago`, inclusive por evento e na lavra avulsa de `DiaPago`. O retrato avulso também consulta a guarda. A 09 pode ser comparada em memória com `calcular_devido=True`. `app/folha/export.py:668`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:650`, `app/ponto/services/fechamento.py:719`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:1085`, `app/ponto/services/fechamento.py:2195`, `app/ponto/services/dia_pago.py:485`

   **A guarda tem alcance financeiro.** Ata e materializado têm escritores próprios. Há também um caminho que leva a geometria da 09 a um campo gravado: o backfill O140 colhe o furo e pode preencher `DiaPago.furo_apurado` onde está nulo, com carimbo e sem mover rubricas. É um ato avulso sob `!`, já presente na cópia e fora da cura desta fatia. O defeito B7 da Pauta da 09, que compara o pago consigo mesmo, também é preexistente e já tem dona. `app/ponto/portas/celula.py:1531`, `app/ponto/nucleo.py:61`, `app/ponto/services/fechamento.py:781`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/services/dia_pago.py:710`, `app/config/crons.py:925`, `app/docs/CORTES.md:695`

4. **Pode abrir.** No x_4, aplique a correção acima e nomeie o padrão **juiz único**. **DECIDIDO PELA LEI L-133:** o juiz atual decide o papel da batida e usa a conferência existente quando deixa o dia aberto. O C9 sinaliza duração, e a apuração vigente classifica HE. A lei de feriado manda levar o excesso à Gestão como sinal de conferência, com zero HE automática pelo excesso. A janela depende do cadastro, então o aviso sozinho não comprova esse resultado. Se a prova pela porta real exigir mudança no motor para cumprir o aval, cabe `PAREI !` com a linha e o efeito. Isso não impede abrir a construção do recorte avalizado. `.claude/skills/fila-e-dossie/SKILL.md:34`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:2852`, `app/docs/PROMPTS.md:3619`, `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1927`, `CLAUDE.md:189`, `x_1_aval_novo.txt:1`

REDs executados, cadastro de HE dos dias, impacto financeiro por rubrica, integridade dos gravados e dos TXT em produção e hash Git da cópia [nao verificado].

## 17/12 18:45 · sessao 299886140cfc · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: validar também o padrão final sem `partial` e completar os REDs por percurso | onde: app/core/respostas.py:115, app/folha/tests/test_volta_do_fechamento.py:101

## BLOQUEIO

1. **A recusa de fragmento pode devolver o próprio fragmento pelo padrão.** O juiz verifica a query efetiva depois da mescla, inclusive no caminho sem mescla. Se o último `partial` tiver valor, devolve `padrao` após validar apenas host e caminho. Um padrão interno com `partial` preenchido passa por essa segunda validação e sai inteiro na resposta. A falha é do contrato novo do juiz. O visualizador usa `/` como padrão e depois escolhe Meus ou Matriz, então os casos do Holerite apontados na s7 estão curados. `app/core/respostas.py:80`, `app/core/respostas.py:90`, `app/core/respostas.py:114`, `app/holerite/views.py:1350`
2. **Falta a prova de regressão exigida no x_4.** O teste da Folha e do Exportar termina nos seletores renderizados. Falta capturar o trio que o formulário enviaria, inclusive os ocultos do mini-formulário da Prévia. O x_9 também deixa sem RED isolado a perda da volta no Histórico, em cada saída da Inteligência e na barra OOB do Retrato. As asserções existem. A falha pelo motivo certo, com o patch do mutante e a asserção que caiu, fica [nao verificado]. `CLAUDE.md:22`, `app/folha/tests/test_volta_do_fechamento.py:101`, `app/templates/folha/index.html:76`, `app/folha/views.py:415`, `app/core/tests/test_setas_voltar_origem.py:236`, `app/core/tests/test_setas_voltar_origem.py:256`, `app/folha/tests/test_volta_do_fechamento.py:136`

## Redução, Folha e TXT

**Os três bloqueios do x_5 sumiram nos percursos relatados.** Limpar a empresa deixa a ida sem recorte. Um GET com metade do período deixa os seletores nos valores civis. A busca do Holerite recusa `partial` efetivo preenchido, venha da URL ou de `filtros`. A ressalva é o padrão genérico do bloqueio 1. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/folha/views.py:92`, `app/folha/views.py:444`, `app/core/respostas.py:100`, `app/core/tests/test_setas_voltar_origem.py:371`

**A redução retirou a pré-seleção e seus leitores.** Saíram `_selecao_competencia`, o import de `urlencode` da view, o contexto `empresa_id` das duas telas, `periodo_escolhido`, o atributo do botão e a reescrita JS do envelope. `origem_fechamento` tem escritor e leitor no Retrato. O `empresa_id` ainda conferido em teste pertence ao Fechamento. Prévia e Raio-X enviam o trio na ida e conservam a URL do pai na volta. Se essa URL já contiver o trio, ele continua na URL e os seletores o ignoram. O teste de volta inválida confirma essa distinção. `app/folha/views.py:86`, `app/folha/views.py:365`, `app/folha/views.py:433`, `app/folha/views.py:692`, `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`, `app/folha/tests/test_volta_do_fechamento.py:202`, `app/folha/tests/test_volta_do_fechamento.py:238`

**Folha e Exportar têm os mesmos valores iniciais da main do x_1** para GET vazio, só empresa, mês ou ano solto, par completo com ou sem empresa e empresa inválida. A empresa começa em branco e mês e ano vêm do relógio civil. A diferença de borda é que cada view lê o relógio uma vez, evitando combinar mês e ano de instantes distintos. Para o mesmo POST, seguem a leitura dos três campos, a recusa de campo ausente ou inválido, o 404 para empresa inexistente com par válido e o portão para um trio válido. Geração efetiva em produção [nao verificado]. `app/folha/views.py:86`, `app/folha/views.py:104`, `app/folha/views.py:132`, `app/folha/views.py:444`, `app/templates/folha/exportar.html:26`, `app/templates/folha/index.html:83`, `app/folha/tests/test_volta_do_fechamento.py:101`

### Folha → Fechamento → Folha

A tabela considera 25/12/2026 e o clique normal no atalho. `E` é uma empresa visível. Toda ida leva um envelope com destino `/folha/`. A seta reabre a Folha com empresa em branco e `12/2026`. Reabrir o Fechamento sem escolher empresa usa `01/2027`. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/templates/ponto/fechamento.html:6`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`, `app/core/tests/test_setas_voltar_origem.py:137`

| Entrada ou ação na Folha | Ida sem JS | Ida com JS | Volta |
|---|---|---|---|
| GET vazio, só empresa, período pela metade, par completo ou empresa inválida, sem tocar nos seletores | Sem trio, `01/2027` | Sem trio, `01/2027` | `/folha/` limpa. `app/templates/folha/index.html:17`, `app/core/tests/test_setas_voltar_origem.py:149`, `app/folha/tests/test_volta_do_fechamento.py:101` |
| Escolhe E na tela | Sem trio, `01/2027` | E + `12/2026` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:212` |
| Com E, troca o par para `08/2025` | Sem trio, `01/2027` | E + `08/2025` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:215` |
| Limpa E, mesmo com período alterado | Sem trio, `01/2027` | Sem trio, `01/2027` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:216` |
| Reescolhe E na mesma página, com `07/2024` ainda nos campos | Sem trio, `01/2027` | E + `07/2024`, por leitura do código | `/folha/` limpa. A sequência de reescolha no Chromium fica [nao verificado]. `app/templates/folha/index.html:25`, `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:212` |

## Juiz e Holerite

- **Chamadas sem a opção preservam o resultado da main.** O retorno cedo tem a mesma condição e o caminho com mescla usa a mesma precedência, codificação e âncora. A checagem nova usa o último valor de `partial`. Vazio mantém a página inteira, `0` pede fragmento, e a ocorrência final decide em valores repetidos. `app/core/respostas.py:73`, `app/core/respostas.py:93`, `app/core/respostas.py:98`, `app/core/respostas.py:114`, `app/holerite/views.py:1136`
- **Destino externo direto é recusado.** A validação aceita caminho interno ou URL absoluta do host da requisição, com HTTPS quando a requisição é segura. O juiz comum aceita a própria rota e pode produzir autorretorno interno. No Holerite, o mapa exclui o caminho do visualizador. Laço automático nos percursos fornecidos [nao verificado]. `app/core/respostas.py:51`, `app/core/tests/test_destino_volta.py:35`, `app/core/tests/test_destino_volta.py:56`, `app/holerite/views.py:1345`
- **Os perfis admitidos conseguem abrir o destino recebido.** Titular sem `ver_folha` recebe Meus. Gestor com `ver_folha` pode abrir Matriz e Busca inteira, inclusive sem `editar_folha`. Com cadastro próprio, também pode abrir Meus. Se a origem for recusada, documento próprio volta a Meus e documento alheio vai à Matriz. Sem titularidade nem `ver_folha`, a guarda devolve 404 antes da seta. A busca inteira conserva sua URL. Busca parcial e célula levam a página pai, com Matriz como padrão. O teste do app segue a seta com sessão simulada e confere a casca. Aparelho real [nao verificado]. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1340`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:11`, `app/core/tests/test_setas_voltar_origem.py:420`

## Mutantes e leis de UI

- O x_9 relata **3.439 testes verdes e 24 mutantes vermelhos**. Os nomes das falhas são compatíveis com as asserções sobre recorte no `href`, pré-seleção por GET, `partial` antes da mescla, readmissão de Exportar, trio copiado na volta, perda da origem do Retrato inteiro, segundo atalho, `_blank` na célula e chaves duplicadas. `m23` e `m24` retiram a renovação de sessão dos dois testes de dezembro. Eles exercitam a preparação do teste, e o motivo HTTP exato da falha fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:110`, `app/core/tests/test_setas_voltar_origem.py:149`, `app/core/tests/test_setas_voltar_origem.py:207`, `app/core/tests/test_setas_voltar_origem.py:336`, `app/core/tests/test_setas_voltar_origem.py:371`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:361`
- Além dos REDs do bloqueio 2, faltou exercitar **padrão interno com `partial`**, reescolha depois de limpar e perda da origem **só** no OOB. O teste dos valores civis é caracterização da main e deve passar nela. O selo de includes planta um literal ausente, e o leitor PDF planta `_blank` num `href` condicional. A asserção estrutural do O48 ficou mais estreita ao trocar rota literal por rótulo na casca. O teste renderizado compensa no HTML completo e o `m20` acusa a duplicata. No parcial, segue a prova de presença e rota, sem a mesma contagem global. `app/core/respostas.py:115`, `app/core/tests/test_setas_voltar_origem.py:48`, `app/core/tests/test_setas_voltar_origem.py:212`, `app/holerite/tests/test_selo_ha_download_attachment.py:77`, `app/folha/tests/test_volta_do_fechamento.py:101`, `app/folha/tests/test_volta_do_fechamento.py:136`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:211`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:361`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374`
- O juiz de URL continua único. O JS escreve somente o trio da ida, o Retrato compartilha `qs_do_recorte` com PDF e Raio-X, e o relógio é lido na borda das views. A Busca repete o predicado de `partial` na view e no template para escolher a origem, um ponto de L2 sem divergência demonstrada entre esses dois leitores. Os PDFs tocados preservam o componente de L9. `app/core/juizes.py:764`, `app/templates/folha/index.html:38`, `app/folha/views_retrato.py:321`, `app/folha/views.py:92`, `app/folha/views.py:444`, `app/ponto/views.py:1120`, `app/docs/LEIS-UI.md:23`, `app/holerite/views.py:1136`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:148`

## FILA

1. **Pai ausente.** Sem `Referer` válido, Prévia e Raio-X usam Folha, e busca parcial e célula usam Matriz. O teste da Prévia confirma a queda mesmo com `HX-Current-URL`. `app/core/respostas.py:82`, `app/folha/tests/test_volta_do_fechamento.py:154`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/templates/holerite/_busca_resultado.html:9`, `app/templates/holerite/_celula_lista.html:11`
2. **Filtrar no Fechamento perde a origem.** O formulário GET envia competência e empresa. As setas de competência herdam o envelope. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:48`
3. **Exportação legada e L4.** Gerar TXT e o atalho Exportar continuam visíveis para quem só consulta. Exportar volta para Rubricas e seu link de Histórico está depois do bloco de conteúdo. A Prévia ainda tem seu próprio trio no mini-formulário. `app/docs/LEIS-UI.md:39`, `app/folha/views.py:89`, `app/folha/views.py:105`, `app/folha/views.py:415`, `app/templates/folha/index.html:120`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`, `app/templates/folha/exportar.html:59`
4. **Inteligência.** Permanecem a interpolação de células no HTML, o fim de período montado com `hoje` e a permissão separada para abrir o Detalhe. `app/templates/inteligencia/index.html:255`, `app/templates/inteligencia/index.html:315`, `app/inteligencia/views.py:28`, `app/colaboradores/views.py:502`
5. **Estado e apresentação do Holerite.** A seta recompõe a página e seus filtros. Busca da Matriz e drawer são fragmentos próprios. O PDF de Meus e os emojis legados continuam como pendências de L9/L10. `app/holerite/views.py:62`, `app/holerite/views.py:503`, `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`, `app/docs/LEIS-UI.md:95`, `app/docs/LEIS-UI.md:120`
6. **K8.** A leitura civil inicial permanece e o pendente voltou a apontar para o `render` de Exportar. Escolher só a empresa na tela envia o par civil exibido, como na main do x_1. `app/core/juizes.py:837`, `app/folha/views.py:92`, `app/templates/folha/index.html:38`

Os hashes dos arquivos conferidos coincidem com os identificadores de conteúdo dos diffs fornecidos. A cópia está sem metadados Git. A identidade do commit `3dc4b4472edd2504573090ec1c8367d7ecaacfea`, o vínculo do verde a esse commit e a execução independente da suíte ficam [nao verificado].

## 17/12 18:45 · sessao bd6c45781cdf · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: verde | proximo: Code roda a inteira | onde: app/ponto/tests/test_atela_pergunta_sem_par.py:329

Acrescentei `motivo: 'furo_espelho'` ao dublê com `status: 'fora'`. O cenário tem uma batida sem par, e esse é o motivo que o juiz real publica para pendência no espelho. O diff altera só a linha do dublê e preserva as asserções e o código de produção. [Dublê](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/ponto/tests/test_atela_pergunta_sem_par.py:329) · [Juiz](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/export.py:1098)

- Os 32 testes do módulo passaram. O RED de x_2 foi reproduzido antes da correção. O mutante em memória removeu apenas `motivo` do dublê e reproduziu `KeyError: 'motivo'` no subteste da prévia. [Teste](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/ponto/tests/test_atela_pergunta_sem_par.py:316) · [Leitura da chave](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/previa.py:105) [nao verificado]
- Na busca pelos testes que chegam a `montar_previa`, o outro dublê encontrado já fornece `motivo: None`, coerente com `status: 'entra'`. [Outro dublê](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/chamados/tests/test_e4c_f5_voltaB_lotes.py:80) · [Contrato](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/export.py:958) [nao verificado]

Suíte inteira após a correção [nao verificado]. [nao verificado]

## 17/12 18:31 · sessao b11114286f6a · NOTURNO-NAO-APURADO · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra como leitor | onde: app/ponto/motor_calculo_v2.py:1965

```python
# Em app/, no ambiente da sombra com as credenciais de leitor já carregadas,
# passe este bloco por stdin a python -B -. Ele entra em manage.py shell.
# app/config/settings/sombra.py:47, bin/sonda_leitura.sh:42, app/manage.py:7
import csv
import io
import logging
import os
import sys
from collections import defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from datetime import date
from math import fsum
from unittest.mock import patch

ANO, MESES = 2026, (10, 11, 12)

# Pares colaborador/data do anexo x_3_jornadas.txt:7.
X3 = {
    (pk, date.fromisoformat("2026-" + dia))
    for pk, datas in {
        297: "10-22 10-23 11-05 11-06 11-13 11-17",
        343: "10-21 10-22",
        382: "10-25 10-26 10-27 10-28 11-02 11-03 11-04 11-08 11-09 11-11 11-15 11-16 11-18",
        491: "10-21 10-23 10-24 10-26 10-27 10-28 10-30 10-31 11-01 11-02 11-03 11-04 "
             "11-06 11-07 11-08 11-09 11-10 11-13 11-14 11-16 11-17 11-18 11-20",
        601: "11-06 11-08 11-10 11-12 11-14 11-16 11-18 11-20",
        865: "10-27 11-17",
        923: "10-30 11-01 11-02 11-04 11-05 11-06 11-07 11-08 11-09 11-11 11-12 "
             "11-13 11-14 11-15 11-16 11-18 11-19 11-20",
        934: "11-09 11-13 11-15 11-19",
        992: "11-01 11-05 11-06 11-07 11-10 11-11 11-12 11-13 11-14 11-15 11-17 11-18 11-19 11-20",
    }.items()
    for dia in datas.split()
}


class AmbienteIncorreto(RuntimeError):
    pass


class ApuracaoInconsistente(RuntimeError):
    pass


class FalhaInterceptada(BaseException):
    pass


def sql_sem_engolir(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as erro:
        raise FalhaInterceptada() from erro


def apurar(mes, universo, agora, excluir_entrada):
    from ponto import motor_calculo_v2 as motor
    from ponto.services import credito_parcial, fechamento

    compor = fechamento.apurar_por_fatia
    janela = motor.MotorBase._janela_do_par
    teto = motor.MotorBase._aplicar_teto_pontualidade
    fotos = {}
    periodos = None
    chamadas = []

    def ler_janela(self, *args, **kwargs):
        valores = janela(self, *args, **kwargs)
        if chamadas:
            chamadas[-1].append(tuple(float(m or 0) for m in valores[2:4]))
        return valores

    def observar_periodo(original):
        def calcular(self, *args, **kwargs):
            if periodos is None:
                return original(self, *args, **kwargs)
            pontas = []
            chamadas.append(pontas)
            try:
                p = original(self, *args, **kwargs)
            finally:
                chamadas.pop()
            if p.saida is not None:
                if len(pontas) != 1 or float(p.minutos_fora_janela or 0) != sum(pontas[0]):
                    raise ApuracaoInconsistente()
                periodos[id(p)] = (p, *pontas[0])
            return p
        return calcular

    def aplicar_teto(self, resultado, dia_por_periodo):
        if not excluir_entrada or periodos is None:
            return teto(self, resultado, dia_por_periodo)
        restaurar = []
        try:
            for p in resultado.periodos or ():
                if p.turno_aberto or p.saida is None or id(p) not in dia_por_periodo:
                    continue
                registro = periodos.get(id(p))
                if registro is None or registro[0] is not p:
                    raise ApuracaoInconsistente()
                _, entrada, saida = registro
                if entrada:
                    fora = p.minutos_fora_janela
                    restaurar.append((p, fora))
                    # Preserva a saída e o eventual acréscimo de app/ponto/motor_calculo_v2.py:1656.
                    p.minutos_fora_janela = saida + (fora - (entrada + saida))
            return teto(self, resultado, dia_por_periodo)
        finally:
            for p, fora in restaurar:
                p.minutos_fora_janela = fora

    def fotografar(colab, ini, fim, *args, **kwargs):
        nonlocal periodos
        if (kwargs.get("competencia") != (ANO, mes)
                or not kwargs.get("carregar_bordas_da_geometria")):
            return compor(colab, ini, fim, *args, **kwargs)
        if colab.pk in fotos or periodos is not None:
            raise ApuracaoInconsistente()
        periodos = {}
        try:
            ap = compor(colab, ini, fim, *args, **kwargs)
            r = ap.resultado
            pontualidade = defaultdict(lambda: (0.0, 0.0))
            geometria = []
            for p in r.periodos:
                dia = r.dia_da_jornada[id(p)]
                if not ini <= dia <= fim:
                    raise ApuracaoInconsistente()
                a, s = pontualidade[dia]
                pontualidade[dia] = (
                    a + (p.minutos_atraso or 0),
                    s + (p.minutos_saida_antecipada or 0),
                )
                geometria.append((dia, p.entrada, p.saida, p.turno_aberto,
                                  p.minutos_trabalhados, p.minutos_fora_janela))
            fotos[colab.pk] = (
                (ini, fim, geometria),
                dict(pontualidade),
                credito_parcial.atraso_por_dia(r.periodos),
            )
            return ap
        finally:
            periodos = None

    with ExitStack() as pilha:
        for classe in (motor.Motor12x36, motor.MotorTurnoPartido, motor.MotorComercial):
            pilha.enter_context(patch.object(
                classe, "calcular_periodo", observar_periodo(classe.calcular_periodo)))
        pilha.enter_context(patch.object(motor.MotorBase, "_janela_do_par", ler_janela))
        pilha.enter_context(patch.object(motor.MotorBase, "_aplicar_teto_pontualidade", aplicar_teto))
        pilha.enter_context(patch.object(fechamento, "apurar_por_fatia", fotografar))
        mensais = fechamento.recalcular_fechamento_mes(
            mes, ANO, somente_leitura=True, lavrar_dias_pagos=False,
            calcular_devido=True, propagar_falha=True, agora=agora,
        )
    if set(fotos) != universo or set(mensais) != universo:
        raise ApuracaoInconsistente()
    return fotos


def variacao(depois, antes):
    delta = depois - antes
    return delta if abs(delta) > 1e-9 else 0.0


def juntar(mes, antes, depois, grupos):
    from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.services.credito_parcial import abater_no_proprio_dia, creditos_por_dia

    for pk, (base, pont0, atraso0) in antes.items():
        cenario, pont1, atraso1 = depois[pk]
        if base != cenario:
            raise ApuracaoInconsistente()
        deltas = {"motor_jornada": {}, "liquido_data_fechamento": {}}
        for dia in pont0.keys() | pont1.keys():
            a0, s0 = pont0.get(dia, (0, 0))
            a1, s1 = pont1.get(dia, (0, 0))
            a, s = variacao(a1, a0), variacao(s1, s0)
            if a or s:
                deltas["motor_jornada"][dia] = (a, s)
            if s:
                deltas["liquido_data_fechamento"][dia] = (0, s)

        mudou_atraso = [
            dia for dia in atraso0.keys() | atraso1.keys()
            if variacao(atraso1.get(dia, 0), atraso0.get(dia, 0))
        ]
        if mudou_atraso:
            creditos = creditos_por_dia(pk, *base[:2])
            liquido = deltas["liquido_data_fechamento"]
            for dia in mudou_atraso:
                mapa0 = {dia: atraso0[dia]} if atraso0.get(dia) else {}
                mapa1 = {dia: atraso1[dia]} if atraso1.get(dia) else {}
                a0, _ = abater_no_proprio_dia(mapa0, creditos)
                a1, _ = abater_no_proprio_dia(mapa1, creditos)
                a = variacao(a1, a0)
                _, s = liquido.get(dia, (0, 0))
                if a or s:
                    liquido[dia] = (a, s)

        datas = deltas["motor_jornada"].keys() | deltas["liquido_data_fechamento"].keys()
        if not datas:
            continue
        ini, fim = min(datas), max(datas)
        celulas = celulas_do_periodo([pk], ini, fim)
        geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
        escalas = escalas_do_periodo(pk, ini, fim, mais=geradoras)
        turnos = {}
        for dia in datas:
            esc = vinculo_do_dia(pk, dia, escalas, celulas=celulas)
            if not esc or esc.eh_dia_trabalho(dia, celulas=celulas) is not True:
                turnos[dia] = "sem_marcos"
                continue
            hi, hf = esc.marcos_do_dia(dia, celulas=celulas)[:2]
            if hi is None or hf is None:
                turnos[dia] = "sem_marcos"
            else:
                turnos[dia] = "cruza" if turno_cruza_meia_noite(hi, hf) else "nao_cruza"

        for etapa, alteracoes in deltas.items():
            for dia, (a, s) in alteracoes.items():
                recortes = ("todos", "x_3") if (pk, dia) in X3 else ("todos",)
                for recorte in recortes:
                    for turno in ("total", turnos[dia]):
                        grupos[mes, etapa, turno, recorte].append((pk, a, s))


def csv_final(grupos):
    arquivo = io.StringIO()
    w = csv.writer(arquivo, lineterminator="\n")
    w.writerow(("comp", "etapa", "turno_previsto", "recorte",
                "pessoas_atraso", "dias_atraso", "delta_atraso_min",
                "pessoas_saida", "dias_saida", "delta_saida_min",
                "pessoas_qualquer", "dias_qualquer"))
    for mes in MESES:
        for etapa in ("motor_jornada", "liquido_data_fechamento"):
            for turno in ("total", "cruza", "nao_cruza", "sem_marcos"):
                for recorte in ("todos", "x_3"):
                    linhas = grupos[mes, etapa, turno, recorte]
                    atrasos = [(pk, a) for pk, a, _ in linhas if a]
                    saidas = [(pk, s) for pk, _, s in linhas if s]
                    w.writerow((
                        f"{mes:02d}/{ANO}", etapa, turno, recorte,
                        len({pk for pk, _ in atrasos}), len(atrasos),
                        f"{fsum(a for _, a in atrasos):.8f}",
                        len({pk for pk, _ in saidas}), len(saidas),
                        f"{fsum(s for _, s in saidas):.8f}",
                        len({pk for pk, _, _ in linhas}), len(linhas),
                    ))
    return arquivo.getvalue()


def censo():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context
    from ponto.services import fechamento

    cfg = connection.settings_dict
    if (cfg["NAME"], cfg["HOST"], cfg["USER"]) != ("sombra", "sombra_db", "leitor"):
        raise AmbienteIncorreto()
    grupos = defaultdict(list)
    with (schema_context("juliani"), connection.execute_wrapper(sql_sem_engolir),
          transaction.atomic(durable=True)):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user, session_user, "
                           "current_setting('transaction_read_only')")
            if cursor.fetchone() != ("sombra", "juliani", "leitor", "leitor", "on"):
                raise AmbienteIncorreto()
        agora = timezone.now()
        for mes in MESES:
            universo = set(fechamento.universo_da_competencia(mes, ANO).values_list("pk", flat=True))
            antes = apurar(mes, universo, agora, False)
            depois = apurar(mes, universo, agora, True)
            juntar(mes, antes, depois, grupos)
    return csv_final(grupos)


def executar_no_shell():
    global saida_do_shell
    saida_do_shell = censo()


def iniciar():
    sys.dont_write_bytecode = True
    from django.apps import apps

    if apps.ready:
        return censo()

    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.sombra")
    if os.environ["DJANGO_SETTINGS_MODULE"] != "config.settings.sombra":
        raise AmbienteIncorreto()

    # Evita a criação do diretório e a abertura dos logs no arranque.
    # app/config/settings/saas.py:118, app/config/settings/saas.py:138
    makedirs = os.makedirs

    def mkdir_sem_log(path, *args, **kwargs):
        if os.fspath(path) != "/app/logs":
            return makedirs(path, *args, **kwargs)

    from django.conf import settings
    with patch.object(os, "makedirs", mkdir_sem_log):
        settings.LOGGING_CONFIG = None

    import manage
    comando = "from __main__ import executar_no_shell; executar_no_shell()"
    with patch.object(sys, "argv", ["manage.py", "shell", "--command", comando]):
        manage.main()
    return saida_do_shell


def main():
    def recolher_log(self, registro):
        if registro.exc_info and registro.exc_info[1] is not None:
            raise FalhaInterceptada() from registro.exc_info[1]

    try:
        with (patch.object(logging.Logger, "handle", recolher_log),
              redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO())):
            texto = iniciar()
    except (Exception, FalhaInterceptada, SystemExit, KeyboardInterrupt) as erro:
        while erro.__cause__ is not None:
            erro = erro.__cause__
        print(type(erro).__name__, file=sys.stderr)
        raise SystemExit(1) from None
    sys.stdout.write(texto)


main()
```

- `motor_jornada` responde quantas pessoas e dias-colaborador mudam em cada rubrica e em qualquer uma delas. Os deltas são cenário menos atual, em minutos. A sonda lê `fe` separado de `fs` no retorno de `_janela_do_par`, retira só a sobra barrada da entrada em cada chamada do teto e conta uma vez após a composição. A parcial com horário passa pelo próprio teto. `app/ponto/motor_calculo_v2.py:1965`, `app/ponto/motor_calculo_v2.py:1274`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/services/fechamento.py:435`
- `liquido_data_fechamento` inclui o crédito da parcial sem horário. Nessa etapa, o atraso segue a data civil da entrada usada pelo fechamento, que pode cair em D+1. `x_3` cruza o colaborador e a data de cada etapa com os pares do anexo. `sem_marcos` indica que faltou um turno previsto classificável. `app/ponto/services/credito_parcial.py:35`, `app/ponto/services/credito_parcial.py:73`, `app/ponto/services/fechamento.py:1234`, `app/escala/servico_jornada.py:104`, `x_3_jornadas.txt:7`
- O cenário aplica a exclusão em todos os turnos do universo de cada competência. A execução na sombra, os totais de impacto e qualquer efeito em `DiaPago`, TXT ou pagamento seguem [nao verificado]. `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:627`

## 17/12 18:30 · sessao 6a4589dfa614 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

Corrigi o dublê da c4. Cada combinação de colaborador, mês e ano tem uma linha própria, e o teste original continua exigindo `2`. [Dublê](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/ponto/tests/test_feriado_um_juiz.py:290) · [Asserção original](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/ponto/tests/test_feriado_um_juiz.py:646) [nao verificado]

Na sonda isolada, o teste novo passou e confirmou que usar o PK de outra pessoa retorna `0` e preserva a linha. O teste falhou na c3 e matou dois mutantes: fixar a chave na primeira linha e omitir a identidade ao chamar o filtro. [Prova e RED-CERTO em r.md](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/r.md:5) [nao verificado]

O `x_1` e a suíte na c4 ficam [nao verificado]. A execução direta parou ao importar `django.conf`. [r.md](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/r.md:9) [nao verificado]

## 17/12 18:30 · sessao 3f00f79bbdf3 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · censo · origem=Code

RESUMO: achado | proximo: rodar o censo na sombra | onde: app/folha/export.py:802

```python
import io
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from decimal import Decimal

sys.dont_write_bytecode = True

ANO = 2026
MESES = (10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
CENTESIMO_EM_MINUTOS = Decimal("0.6")


def numero(valor):
    return None if valor is None else Decimal(str(valor))


def lado(delta):
    return "gravado_maior" if delta > 0 else "calculo_maior"


def ordem(instante, gerado):
    if instante is None:
        return "sem_carimbo"
    return "antes" if instante < gerado else "depois" if instante > gerado else "igual"


def acumulador():
    return defaultdict(lambda: (set(), set(), Counter()))


def contar(grupos, grupo, pessoa, matricula=None, **minutos):
    pessoas, sem_vinculo, somas = grupos[grupo]
    if pessoa is not None:
        pessoas.add(pessoa)
    elif matricula is not None:
        sem_vinculo.add(matricula)
    somas.update(minutos)


def publicar(grupos):
    return {
        grupo: dict(pessoas=len(pessoas), matriculas_sem_vinculo_unico=len(sem_vinculo), **somas)
        for grupo, (pessoas, sem_vinculo, somas) in grupos.items()
    }


def por_empresa(fechamentos):
    grupos = defaultdict(dict)
    for cid, fech in fechamentos.items():
        grupos[fech.colaborador.empresa_id][cid] = fech
    return grupos


def medir_empresa(empresa, mes, gravados, calculados, matriculas, fx, vigia, campos, fatores):
    vigente = fx.competencia_entregue(empresa.pk, mes, ANO, registro=True)
    comuns = gravados.keys() & calculados.keys()
    so_gravado = gravados.keys() - calculados.keys()
    so_calculo = calculados.keys() - gravados.keys()

    com_minuto = nulos = 0
    campos_com_delta, carimbos = defaultdict(acumulador), defaultdict(acumulador)
    apenas_trabalhadas = Counter(menos_de_1=0, igual_a_1=0, mais_de_1=0)
    for cid in comuns:
        gravado, calculado = gravados[cid], calculados[cid]
        alterados = set()
        deltas = {}
        for campo in campos:
            g = numero(getattr(gravado, campo))
            c = numero(getattr(calculado, campo))
            if g == c:
                continue
            alterados.add(campo)
            if campo in fatores:
                if g is None or c is None:
                    nulos += 1
                else:
                    delta = (g - c) * fatores[campo]
                    deltas[campo] = delta
                    contar(campos_com_delta[campo], lado(delta), cid, minutos=delta)
        if deltas:
            com_minuto += 1
            if vigente is not None:
                minutos = sum(map(abs, deltas.values()))
                for campo in ("derivado_em", "atualizado_em"):
                    contar(carimbos[campo], ordem(getattr(gravado, campo), vigente.gerado_em),
                           cid, minutos_absolutos_por_campo=minutos)
        if mes == 10 and alterados == {"horas_trabalhadas"} and deltas:
            delta = abs(deltas["horas_trabalhadas"])
            faixa = "menos_de_1" if delta < 1 else "mais_de_1" if delta > 1 else "igual_a_1"
            apenas_trabalhadas[faixa] += 1

    mapa = fx._rubricas_map(empresa)
    tipos = defaultdict(set)
    for rubrica in mapa.values():
        tipos[rubrica.codigo_fopag.zfill(4)].add(rubrica.tipo)

    por_rubrica_txt = defaultdict(acumulador)
    exclusivo_mapeado = {}
    feriado = fx._feriado_no_mensal(mes, ANO, empresa.pk) if so_gravado or so_calculo else None
    for nome, ids, fechamentos in (
        ("so_gravado", so_gravado, gravados), ("so_calculo", so_calculo, calculados)
    ):
        grupos = acumulador()
        for cid in ids:
            por_codigo = Counter()
            for evento, horas in fx.eventos_do_fechamento_da_competencia(
                fechamentos[cid], feriado_no_mensal=feriado
            ):
                rubrica = mapa.get(evento)
                if rubrica is not None and rubrica.tipo == "horas":
                    codigo = rubrica.codigo_fopag.zfill(4)
                    if len(codigo) != 4 or not codigo.isascii() or not codigo.isdigit():
                        raise ValueError("Código de rubrica inválido")
                    por_codigo[codigo] += numero(horas) * 60
            for codigo, minutos in por_codigo.items():
                minutos = round(minutos, 4)
                if minutos:
                    contar(grupos, codigo, cid, minutos=minutos)
        exclusivo_mapeado[nome] = publicar(grupos)

    def montar(fechamentos):
        if not fechamentos:
            return []
        objetos = list(fechamentos.values())
        itens = fx.classificar_export(
            empresa, mes, ANO, fechamentos=objetos,
            abertos_gravados={cid: f.turnos_abertos for cid, f in gravados.items()},
        )
        linhas, _ = fx.montar_linhas_export(empresa, mes, ANO, itens=itens, fechamentos=objetos)
        if fx.validar_layout_dominio(linhas):
            raise ValueError("Layout da projeção inválido")
        return linhas

    def pessoa_da_matricula(matricula):
        candidatos = matriculas.get(matricula, ())
        return next(iter(candidatos)) if len(candidatos) == 1 else None

    linhas_g, linhas_c = montar(gravados), montar(calculados)
    conteudo_g = fx.conteudo_do_txt(linhas_g)
    for item in vigia.diff_de_linhas(conteudo_g, linhas_c)["por_chave"]:
        mat, codigo = item["matricula"], item["rubrica"]
        delta = item["valor_vigente"] - item["valor_hoje"]
        cid = pessoa_da_matricula(mat)
        minutos = {"minutos": delta * CENTESIMO_EM_MINUTOS} if tipos[codigo] == {"horas"} else {}
        contar(por_rubrica_txt[codigo], lado(delta), cid, mat, **minutos)

    exclusivo_montado = {}
    for nome, ids, linhas in (
        ("so_gravado", so_gravado, linhas_g), ("so_calculo", so_calculo, linhas_c)
    ):
        grupos = acumulador()
        for mat, rubricas in fx.agregar_export_dominio(linhas).items():
            cid = pessoa_da_matricula(mat)
            if cid not in ids:
                continue
            for codigo, valor in rubricas.items():
                if valor and tipos[codigo] == {"horas"}:
                    contar(grupos, codigo, cid, minutos=valor * CENTESIMO_EM_MINUTOS)
        exclusivo_montado[nome] = publicar(grupos)

    txt_com_copia = 0
    por_concordancia = defaultdict(acumulador)
    if vigente is not None:
        copia = vigente.conteudo
        if copia or (vigente.total_linhas == 0 and vigente.hash_sha256 == fx.hash_do_txt("")):
            linhas_txt = copia.splitlines()
            if (len(linhas_txt) != vigente.total_linhas
                    or fx.validar_layout_dominio(linhas_txt)
                    or (vigente.hash_sha256 and fx.hash_do_txt(copia) != vigente.hash_sha256)):
                raise ValueError("Cópia do vigente inconsistente")
            txt_com_copia = 1
            valores = []
            for linhas in (linhas_txt, linhas_g, linhas_c):
                totais, _, desconhecidas, datas_sem_dono = vigia._desmontar(linhas)
                if desconhecidas or datas_sem_dono:
                    raise ValueError("Linha sem interpretação")
                valores.append(totais)
            txt, g, c = valores
            for chave in txt.keys() | g.keys() | c.keys():
                mat, codigo = chave
                vg, vc = g[chave], c[chave]
                vt = txt.get(chave)
                if vt is None:
                    classe = "sem_linha_no_vigente"
                elif vt == vg == vc:
                    classe = "bate_ambos"
                elif vt == vg:
                    classe = "bate_gravado"
                elif vt == vc:
                    classe = "bate_calculo"
                else:
                    classe = "bate_nenhum"
                minutos = {}
                if tipos[codigo] == {"horas"}:
                    minutos = {
                        "minutos_gravado": vg * CENTESIMO_EM_MINUTOS,
                        "minutos_calculo": vc * CENTESIMO_EM_MINUTOS,
                    }
                    if vt is not None:
                        minutos["minutos_txt"] = vt * CENTESIMO_EM_MINUTOS
                cid = pessoa_da_matricula(mat)
                for grupo in (codigo, "todas_as_rubricas"):
                    contar(por_concordancia[grupo], classe, cid, mat, **minutos)

    resultado = {
        "txt_vigente": int(vigente is not None),
        "pessoas_com_minuto_diferente": com_minuto,
        "pessoas_com_minuto_diferente_e_txt_vigente": com_minuto if vigente else 0,
        "campos_com_minuto_incomparavel": nulos,
        "campos_com_delta": {campo: publicar(g) for campo, g in campos_com_delta.items()},
        "rubricas_txt_delta": {codigo: publicar(g) for codigo, g in por_rubrica_txt.items()},
        "carimbos_vs_txt": {campo: publicar(g) for campo, g in carimbos.items()},
        "txt_com_copia_comparavel": txt_com_copia,
        "valores_vs_txt_vigente": {codigo: publicar(g) for codigo, g in por_concordancia.items()},
        "so_gravado": len(so_gravado),
        "so_calculo": len(so_calculo),
        "exclusivos_minutos_por_rubrica_mapeada": exclusivo_mapeado,
        "exclusivos_minutos_por_rubrica_montada": exclusivo_montado,
    }
    if mes == 10:
        resultado["so_horas_trabalhadas"] = dict(apenas_trabalhadas)
    return resultado


def censo():
    from django.db import connection, connections, transaction

    banco = connection.settings_dict
    if (set(connections) != {"default"} or connection.vendor != "postgresql"
            or (banco["NAME"], banco["HOST"], banco["USER"]) != ("sombra", "sombra_db", "leitor")
            or not connection.get_autocommit() or connection.in_atomic_block):
        raise RuntimeError("Conexão fora da configuração da sonda")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
            cursor.execute("SELECT current_database(), session_user, current_user, "
                           "current_setting('transaction_read_only')")
            if cursor.fetchone() != ("sombra", "leitor", "leitor", "on"):
                raise RuntimeError("Banco, usuário ou transação inesperados")
        connection.set_schema("juliani")
        with connection.cursor() as cursor:
            cursor.execute("SELECT current_schema()")
            if cursor.fetchone() != ("juliani",):
                raise RuntimeError("Schema inesperado")

        from colaboradores.models import Colaborador, Empresa
        from folha import export as fx
        from folha.services import vigia_txt
        from ponto.management.commands.aplicar_09_corte_b import CAMPOS
        from ponto.models import FechamentoMensal
        from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

        campos = tuple(c for c in CAMPOS if c not in {"mes", "ano"})
        fatores = {
            c: 1 if c.startswith("minutos_") else 60
            for c in campos if c.startswith(("minutos_", "horas_")) or c == "saldo_banco_horas"
        }
        empresas = list(Empresa.objects.order_by("pk"))
        matriculas = defaultdict(lambda: defaultdict(set))
        for cid, emp, codigo in Colaborador.objects.values_list("pk", "empresa_id", "codigo_dominio"):
            if codigo and codigo.strip():
                matriculas[emp][codigo.strip().zfill(10)].add(cid)

        saida = {}
        for mes in MESES:
            gravados = {
                f.colaborador_id: f for f in FechamentoMensal.objects
                .filter(mes=mes, ano=ANO).select_related("colaborador__empresa")
            }
            universo = set(universo_da_competencia(mes, ANO).values_list("pk", flat=True))
            calculados = recalcular_fechamento_mes(
                mes, ANO, somente_leitura=True, calcular_devido=True,
                retornar_objeto=True, propagar_falha=True, agora=AGORA,
            )
            if calculados.keys() != universo:
                raise RuntimeError("Apuração incompleta")
            por_empresa_g, por_empresa_c = por_empresa(gravados), por_empresa(calculados)
            linhas = {
                empresa.pk: medir_empresa(
                    empresa, mes, por_empresa_g[empresa.pk], por_empresa_c[empresa.pk],
                    matriculas[empresa.pk], fx, vigia_txt, campos, fatores,
                )
                for empresa in empresas
            }
            totais = {
                campo: sum(l[campo] for l in linhas.values()) for campo in (
                    "txt_vigente", "pessoas_com_minuto_diferente",
                    "pessoas_com_minuto_diferente_e_txt_vigente", "so_gravado", "so_calculo",
                )
            }
            if mes == 10:
                totais["so_horas_trabalhadas"] = {
                    faixa: sum(l["so_horas_trabalhadas"][faixa] for l in linhas.values())
                    for faixa in ("menos_de_1", "igual_a_1", "mais_de_1")
                }
            saida[f"{ANO}-{mes:02d}"] = {"total": totais, "empresas": linhas}
        return json.dumps(saida, default=str, sort_keys=True)


try:
    nivel_anterior = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            saida = censo()
    finally:
        logging.disable(nivel_anterior)
except (Exception, SystemExit, KeyboardInterrupt) as erro:
    tipos = [type(erro).__name__]
    causa = erro.__cause__
    while causa is not None:
        tipos.append(type(causa).__name__)
        causa = causa.__cause__
    raise SystemExit("ABORTADO (" + " / ".join(tipos) + ")") from None

print(saida)
```

1. **Vigência.** O anexo mediu **161 / 0 / 4** pessoas com diferença de minuto ou hora nos dois lados, em 10 / 11 / 12. Em 11, o cruzamento entre essas pessoas e empresas com TXT vigente é zero pelo próprio total. A vigência por empresa e o cruzamento em 10 e 12 ficam [nao verificado]. `x_2_saida.txt:4` · `x_2_saida.txt:22` · `x_2_saida.txt:25` · `app/folha/export.py:668`
2. **Rubricas.** O comparador que a porta chama serve em leitura para cartão × gravado. Para este censo, sua tolerância de 0,02 h, o recorte de quem entra e a falta de leitura do arquivo histórico deixam casos de fora. O script usa o montador e o comparador de linhas do sistema. O sinal é **gravado − cálculo**. O código liga adicional noturno, intra, HE 100% e atraso mais saída antecipada aos eventos do TXT. Os códigos efetivos e os totais por empresa dependem da tabela ativa [nao verificado]. `app/folha/porta_export.py:703` · `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50` · `app/relatorios/cartao_pela_celula.py:237` · `app/folha/export.py:437` · `app/folha/export.py:455` · `app/folha/export.py:1109` · `app/folha/services/vigia_txt.py:120`
3. **Data e conteúdo.** `carimbos_vs_txt` cruza a geração do vigente com a derivação e com o último toque do gravado. `valores_vs_txt_vigente` mede igualdade dos valores por rubrica, com minutos somente para códigos identificados como horas na tabela atual. A igualdade usa o vínculo único por matrícula no cadastro da empresa e deixa a identidade histórica e o pagamento [nao verificado]. Datas, conteúdo e concordâncias por empresa [nao verificado]. `app/ponto/models.py:459` · `app/ponto/models.py:484` · `app/folha/models.py:80` · `app/folha/export.py:224` · `app/folha/services/vigia_txt.py:98`
4. **Exclusivos.** O anexo mostra **31/41**, **11/36** e **15/8** só no gravado/só no cálculo, respectivamente. Os dois contadores novos medem os eventos em horas mapeados pela tabela e os minutos que passam pela montagem. Totais por rubrica e empresa [nao verificado]. `x_2_saida.txt:4` · `x_2_saida.txt:22` · `x_2_saida.txt:25` · `app/folha/export.py:388` · `app/folha/export.py:825`
5. **Comp. 10.** Das **142** pessoas com `horas_trabalhadas` diferente, o anexo não permite isolar quem mudou só nesse campo nem contar as faixas de 1 minuto [nao verificado]. O script testa exclusividade em todos os `CAMPOS` e usa o instante da apuração anexada. `x_2_saida.txt:3` · `x_2_saida.txt:16` · `app/ponto/management/commands/aplicar_09_corte_b.py:71`

Validação com dados em memória. Execução na sombra [nao verificado]. Houve sobreposição nas janelas de leitura do parser e do carimbo. `app/folha/export.py:224` · `app/ponto/services/fechamento.py:1369`

## 17/12 18:28 · sessao 08fb459b4549 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Implementei a c7. Os detalhes local e GLPI usam `eh_solicitacao` para abrir a aba do cartão e rolar até ele. Quando a URL traz `aba`, ela tem precedência sobre a posição salva, que pode ser restaurada no próximo acesso sem `aba`. [views.py](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-181958/app/chamados/views.py:213) [meu_atendimento.html](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-181958/app/templates/chamados/meu_atendimento.html:197)

O teste cobre os quatro cruzamentos entre detalhe local ou GLPI e Pendências ou Solicitações, com a abertura de solicitações desligada para a empresa. [test_rotulo_do_estado_um_nome.py](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-181958/app/chamados/tests/test_rotulo_do_estado_um_nome.py:402) [nao verificado]

O [r.md](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-181958/app/r.md:1) registra o RED dos recortes e os quatro mutantes, todos conferidos com `git apply --check`. A execução integral do RED e da suíte Django/Node fica para o Code [nao verificado]. [nao verificado]

## 17/12 18:22 · sessao e13cf22fd495 · ENTRADA-IGUAL-SAIDA-1712-1820 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a entrada recuperada é exceção ao teto da L-093 | onde: app/docs/PROMPTS.md:14

**1. Alcance da entrada.** O aval fecha a pergunta do item 3 do laudo 1505. A entrada acompanha o ramo de saída que está na cópia: só 12x36 e Comercial com **turno previsto** que cruza a meia-noite, com Partido fora. A L-097 ainda manda contar a entrada a partir do marco, justamente o trecho que o corte 1505 manda emendar no pouso. A redação ampla da emenda de **saída** na L-097 não estende por si só o alcance da **entrada**. Os 9 colaboradores e 862 minutos são declarados no aval. A igualdade entre os dois alcances da sonda fica [nao verificado]. `x_aval.txt:1`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:692`, `app/docs/PROMPTS.md:3052`, `app/docs/PROMPTS.md:3087`, `app/ponto/motor_calculo_v2.py:1945`

O vermelho é pelo **teto**, cujo corte de 01/10 manda contar o trabalhado real **antes da janela**, inclusive minutos bloqueados como HE. O 1820 manda excluir justamente a contribuição da antecipação ao teto. Isso muda o resultado mesmo com as batidas cruas e sem dupla contagem. A vedação de compensação da L-097 sustenta preservar o julgamento das pontas. Para excluir o minuto também do teto, a emenda precisa explicitar a exceção ao corte de 01/10. `x_aval.txt:1`, `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`, `app/ponto/tests/test_l093_trabalhado_real.py:52`

**2. Alcance do `!` do 1505.** O item (3) cobre o recorte e os sítios em que se prova o mesmo efeito. O limite é a propagação direta da entrada de trabalho separada da entrada da HE. `app/docs/CORTES.md:692`, `CLAUDE.md:119`, `CLAUDE.md:189`

| Sítio | Veredito |
|---|---|
| `janela_he.entrada_efetiva` e `MotorBase._entrada_efetiva` | **Coberto.** A primeira é a âncora literal. A segunda entrega seu marco e sua sobra ao motor e mantém o aviso de teto de cadastro. `app/docs/CORTES.md:692`, `app/ponto/janela_he.py:107`, `app/ponto/motor_calculo_v2.py:1885` |
| `_janela_do_par` e o predicado hoje em `_saida_efetiva` | **Coberto** para compartilhar o alcance e entregar as duas geometrias. O par já lê a janela uma vez e compõe as duas pontas. `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965` |
| Contas do **12x36** e do **Comercial** | **Cobertas.** Hoje cada uma usa o mesmo `e` no trabalho e na base. Separar essas entradas exige ajustar duração, interseção da pausa e carimbo que alimenta o noturno. `app/ponto/motor_calculo_v2.py:3053`, `app/ponto/motor_calculo_v2.py:3094`, `app/ponto/motor_calculo_v2.py:3509`, `app/ponto/motor_calculo_v2.py:3551` |
| Porta da base, `_gravar_base_da_he` e `_escrever_base_da_he` | **Coberta.** Hoje só materializa uma base distinta quando muda a saída. Uma entrada distinta também precisa publicar a base pela mesma porta. `app/ponto/motor_calculo_v2.py:242`, `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:1987` |
| Leitores diretos da base | **Cobertos** para consumir o mesmo fato. O leitor numérico, a dobra e a soma diária/semanal já recebem os minutos pela base. O split noturno, os segmentos e as pontas do oráculo, a releitura por período e o transporte do crédito de par fechado para o aberto precisam respeitar o novo limite inicial onde leem a geometria. `app/ponto/motor_calculo_v2.py:281`, `app/ponto/motor_calculo_v2.py:1138`, `app/ponto/motor_calculo_v2.py:2002`, `app/ponto/motor_calculo_v2.py:2841`, `app/ponto/motor_calculo_v2.py:3625`, `app/ponto/calculador/alimentacao.py:123`, `app/ponto/calculador/alimentacao.py:169`, `app/ponto/calculador/periodo.py:759` |
| Alterar a regra do teto, o pareamento/D+1 ou a política de pausa | **Fora** da cláusula de mesmo efeito. O teto é uma conta distinta. Dia/pareamento e política da pausa têm donos próprios. `app/docs/CORTES.md:689`, `app/docs/CORTES.md:692`, `app/docs/BACKLOG.md:2537`, `app/docs/BACKLOG.md:2900`, `app/ponto/motor_calculo_v2.py:1334` |

**3. Menor cura.** Usar um único predicado com `com_base_da_he`, a flag de classe e `turno_cruza_meia_noite(hi, hf)`, sobre a janela já resolvida em `_janela_do_par`. Aproveitar o limite que `_entrada_efetiva` já calcula como início da base. Quando o predicado vale e há recorte, a batida vira a entrada de trabalho. A base é a interseção do par efetivo com os dois limites de HE, vazia se eles se encontram ou se invertem. Trabalho e noturno leem o par efetivo, cada faixa desconta só a pausa julgada que a intercepta, e a porta existente publica os minutos e as pontas da base. Piso, extra declarada, autorização e aviso de cadastro seguem pela régua que já os resolve. A pendência continua visível pelo mesmo caminho da saída preservada, independente do riscado. `app/escala/servico_jornada.py:104`, `app/ponto/janela_he.py:126`, `app/ponto/janela_he.py:244`, `app/ponto/janela_he.py:309`, `app/ponto/motor_calculo_v2.py:1875`, `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965`, `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:3061`

Partido chama sem `com_base_da_he`. Plantão reaproveita o cálculo do 12x36 e Intermitente o herda, ambos com a flag desligada. Os três seguem pelo recorte que já usam. `app/ponto/motor_calculo_v2.py:3198`, `app/ponto/motor_calculo_v2.py:3809`, `app/ponto/motor_calculo_v2.py:3833`, `app/ponto/motor_calculo_v2.py:3868`, `app/ponto/motor_calculo_v2.py:3877`

**4. Pontualidade.** Hoje `entrada` e `saida` cruas entram na tolerância contra os marcos. O `e` efetivo também entra antes, na consulta do dia dos marcos e no teste de distância à entrada prevista. A cura deve deixar o julgamento de atraso e antecipada nas batidas cruas e nos marcos da jornada, sem alimentar essas decisões com a nova entrada de trabalho ou com a entrada da base da HE. `app/ponto/motor_calculo_v2.py:2306`, `app/ponto/motor_calculo_v2.py:2350`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3851`

Hoje o teto lê `_previsto_do_dia`, soma `minutos_atraso` e `minutos_saida_antecipada` e limita o total a `max(0, previsto − Σ(trabalhados + fora_janela))`, com rateio proporcional. Pela instrução do 1820, `minutos_trabalhados` ganha a antecipação líquida, `minutos_fora_janela` deixa de somar esse trecho recuperado, e **o insumo de trabalho do teto também precisa excluir essa antecipação líquida**, inclusive no oráculo que chama o mesmo teto. Só transferir os minutos de um campo ao outro preserva a compensação que já existe. Exemplo deduzido do código, sem pausa: previsto 23h–05h, batidas 22h30–04h30. Hoje são `330 + 30`, teto zero. A mera transferência dá `360 + 0`, também zero. Pela exceção pedida, o teto lê 330 e permite os 30 minutos de saída antecipada. Esse é o RED que distingue as duas regras. `app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1318`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/calculador/alimentacao.py:596`, `app/ponto/calculador/regras.py:281`

**5. Comp 11.** O CORTES registra a 11 como já paga em 03/12. O 1505 prescreve o TXT pelo fluxo vigente e uma lista de diferenças ao DP. A exportação vigente da 11 por empresa fica [nao verificado]. O código resolve isso por `competencia_entregue`, a partir do TXT vigente de cada empresa. `app/docs/CORTES.md:673`, `app/docs/CORTES.md:692`, `app/folha/export.py:668`

Depois do pouso, o botão e o comando de recálculo chegam ao escritor mensal. Batida, célula e decisão de HE também chegam a ele por `recalcular_por_evento`, inclusive em competência passada. A emissão ou reemissão do TXT reapura em memória e registra a exportação pela sua própria porta. `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/registro_batida.py:261`, `app/ponto/portas/celula.py:1396`, `app/ponto/portas/he.py:250`, `app/ponto/services/fechamento.py:2195`, `app/folha/views.py:181`, `app/folha/views.py:266`

Existe mecanismo para proteger o **gravado** por todas essas entradas no escritor: `GUARDA_COMPETENCIA` combinada com exportação vigente. A tabela só contém **09/2026**. Para a 11, o fluxo genérico apenas registra a passagem por exportada e segue pela L-113. O horizonte de `versao_para` é reaproveitável para manter a regra anterior na 11 pelo dia julgado, mas hoje não seleciona a regra da janela de HE. Horizonte preserva a régua. A guarda é que veta a escrita. Antes do pouso, a proteção exigida pelo aval precisa ser demonstrada no evento e no caminho do TXT. `app/docs/LEIS.md:147`, `app/docs/LEIS.md:161`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:720`, `app/ponto/services/fechamento.py:747`, `app/ponto/services/cartorio.py:284`, `app/ponto/motor_calculo_v2.py:1564`

**6. Construção e pouso.** A INTERVALO é dona da pausa julgada que alimenta o laço mensal, as contas do par e a releitura. Seu escopo foi refeito sem a PAR e o construtor espera a medida da 11, incluindo o controle 540/0/540. A MOTOR-LE-O-TURNO é dona do par e do dia julgado, incluindo D+1. Seu escopo também foi refeito sem a PAR. O BACKLOG corrige a frase do item (5) do 1505: a PAR encerrou sem pouso e deixou de travá-la. O sítio `:2691` pertence à VAO-DA-JORNADA-JUIZ. `app/docs/CORTES.md:688`, `app/docs/CORTES.md:689`, `app/docs/BACKLOG.md:2900`, `app/docs/BACKLOG.md:2537`, `app/docs/PROMPTS.md:3609`, `app/ponto/motor_calculo_v2.py:2742`, `app/ponto/calculador/periodo.py:751`

A ordem escrita põe **INTERVALO antes de MOTOR-LE-O-TURNO** e deixa a fatia 1820 sem posição expressa entre elas. O encaixe técnico que proponho é **INTERVALO → entrada do NOTURNO → MOTOR-LE-O-TURNO** para os diffs que se sobrepõem. Construir a entrada sobre a pausa já assentada, depois da decisão sobre o teto, e reconferir a MOTOR sobre essa base. Leitura e RED podem adiantar enquanto isso. O `!` anterior de `2663–2690` tinha condição expressa de pouso do comboio e precisa ser conferido no escopo reapontado antes de editar esse trecho. Cada pouso da mão única passa por verificador e opus final. `app/docs/BACKLOG.md:9`, `app/docs/CORTES.md:689`, `app/docs/PROMPTS.md:3787`, `CLAUDE.md:159`, `CLAUDE.md:171`, `CLAUDE.md:208`

## 17/12 18:20 · sessao 9118b2052441 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suíte, o RED e os mutantes no PostgreSQL | onde: app/ponto/services/fechamento.py:1390

Diff pronto na cópia. O recálculo em competência aberta filtra por PK, colaborador, mês e ano. Se o `UPDATE` afetar uma quantidade diferente de uma linha, o `RuntimeError` sai do `atomic` antes da lavra do `DiaPago` e antes de somar o colaborador. O tratamento existente registra o erro e segue para o próximo colaborador. Com `propagar_falha=True`, ele relança a falha com o erro original como causa. `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1421` · `app/ponto/services/fechamento.py:1435` · `app/ponto/services/fechamento.py:1534` · `app/ponto/services/fechamento.py:1539`

A aprovação individual em competência aberta usa a identidade da linha julgada pela view. `linha.get()` recusa com `DoesNotExist` se a identidade sumiu. Se a linha ainda corresponde e já foi aprovada, vale o `ValueError` existente. Os ramos da entregue e da 09 guardada seguem pelos pontos anteriores. `app/ponto/views.py:1504` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1079` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1617` · `app/ponto/services/fechamento.py:1624`

Passaram 15 testes dos módulos `test_razao_sobra_fechamento` e `test_razao_sobra_c15n_sem_banco`. O dublê devolveu zero sem gravar para divergência em cada um dos quatro campos da identidade. A sintaxe, o `git diff --check` e o `git apply --check` dos cinco blocos passaram. Os módulos C11 sem banco e feriado encontraram imports do Django ausentes. A execução dos casos PostgreSQL, do RED e dos mutantes fica [nao verificado]. `app/ponto/tests/test_razao_sobra_fechamento.py:17` · `app/ponto/tests/test_razao_sobra_fechamento.py:161` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:54` · `app/requirements.txt:13`

### (R) Serviço da main `763d2aefc`, com os testes da entrega

Primeiras falhas esperadas pela leitura do código [nao verificado em execução].

| Caso | Asserção esperada |
|---|---|
| C2 | A comparação final do carimbo cai porque o `save()` do recálculo devolve o status aberto e apaga a aprovação confirmada. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:214` |
| C3 | A comparação final do carimbo e da observação cai porque o `save()` repõe a foto anterior ao lote. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:232` |
| C4 | A comparação final da linha derivada cai porque o `save()` da aprovação repõe as cifras e os carimbos da foto anterior ao recálculo. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:251` |
| C9 | O toast traz um processado após a exclusão. A asserção exige zero. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:327` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` |
| C10 | O toast traz um processado após a troca de competência. A asserção exige zero. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:331` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` |
| C11 | `assertRaises(FechamentoMensal.DoesNotExist)` cai porque a aprovação antiga salva a instância que a view leu. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348` |

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
@@ -1372,9 +1372,9 @@
                     # P2 posologia (04/08): status='aprovado' e carimbo AUTOMATICO
                     # do Gerar TXT (lei-gestao 31/07), nao decisao humana — carimbo
                     # e trilha, nunca trava de recalculo. Persiste os campos
-                    # CALCULADOS via update(), inclusive mensal lido aberto em
-                    # competencia sem TXT vigente. Status, carimbo de aprovacao
-                    # e observacao pertencem aos atos que os escrevem.
+                    # CALCULADOS via update() (escritor canonico; nao passa pelo
+                    # save() do model, cuja trava segue protegendo edicao manual);
+                    # status/aprovado_por/aprovado_em intocados. _P2_UPDATE_CARIMBO
                     # `atualizado_em` VAI NA MAO, e esta linha nasceu de um diagnostico ERRADO meu (01/10): o
                     # campo e `auto_now=True`, e `auto_now` **NAO dispara em `queryset.update()`** -- so no
                     # `save()`. Como este e o escritor CANONICO dos numeros, o carimbo ficava parado enquanto as
@@ -1383,11 +1383,7 @@
                     # justamente o gravado, por aqui. Carimbo que nao acompanha a escrita nao e carimbo: e uma
                     # afirmacao falsa com cara de prova, e e a mesma familia do `editada_em` da celula, que a
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
-                    competencia_aberta = colab.empresa_id not in _exportadas
-                    identidade = {'pk': fechamento.pk}
-                    if competencia_aberta:
-                        identidade.update(colaborador_id=colab.pk, mes=mes, ano=ano)
-                    alterados = FechamentoMensal.objects.filter(**identidade).update(
+                    FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
                         horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
@@ -1416,13 +1412,8 @@
                         motivos_espelho=fechamento.motivos_espelho,
                         causa_espelho=fechamento.causa_espelho,
                         previsto_em=fechamento.previsto_em,
-                        derivado_em=timezone.now(),      # O48 passo 6: carimbo da lavra mensal
+                        derivado_em=timezone.now(),      # O48 passo 6: o mesmo carimbo, no outro escritor
                     )
-                    if competencia_aberta and alterados != 1:
-                        raise RuntimeError(
-                            f'FechamentoMensal pk={fechamento.pk} de colab={colab.pk} '
-                            f'em {mes:02d}/{ano}: esperado 1 mensal atualizado, retornou {alterados}'
-                        )
                 if grava:
                     # `lavrar_dias_pagos=True` COM `somente_leitura=True` e o backfill da obra: nao encosta no
                     # `FechamentoMensal` e lavra so o `DiaPago`. O nome diz o que acontece, que e o contrario
@@ -1609,34 +1600,12 @@
 
 
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(
-        pk=fechamento.pk, colaborador_id=fechamento.colaborador_id,
-        mes=fechamento.mes, ano=fechamento.ano,
-    )
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
 
 def reabrir_lote(qs):
```

### (a) Descartar a contagem do recálculo

C9 e C10 devem cair na asserção do toast. O `UPDATE` afeta zero linhas e o recálculo segue até somar um processado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` · `app/ponto/services/fechamento.py:1534` [nao verificado em execução]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1387,7 +1387,7 @@
                     identidade = {'pk': fechamento.pk}
                     if competencia_aberta:
                         identidade.update(colaborador_id=colab.pk, mes=mes, ano=ano)
-                    alterados = FechamentoMensal.objects.filter(**identidade).update(
+                    FechamentoMensal.objects.filter(**identidade).update(
                         atualizado_em=timezone.now(),
                         horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
@@ -1418,11 +1418,6 @@
                         previsto_em=fechamento.previsto_em,
                         derivado_em=timezone.now(),      # O48 passo 6: carimbo da lavra mensal
                     )
-                    if competencia_aberta and alterados != 1:
-                        raise RuntimeError(
-                            f'FechamentoMensal pk={fechamento.pk} de colab={colab.pk} '
-                            f'em {mes:02d}/{ano}: esperado 1 mensal atualizado, retornou {alterados}'
-                        )
                 if grava:
                     # `lavrar_dias_pagos=True` COM `somente_leitura=True` e o backfill da obra: nao encosta no
                     # `FechamentoMensal` e lavra so o `DiaPago`. O nome diz o que acontece, que e o contrario
```

### (b) Filtrar o recálculo só pela PK

C10 deve cair na asserção do toast. O `UPDATE` casa com a linha movida para novembro e o recálculo soma um processado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:331` [nao verificado em execução]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1384,10 +1384,7 @@
                     # afirmacao falsa com cara de prova, e e a mesma familia do `editada_em` da celula, que a
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     competencia_aberta = colab.empresa_id not in _exportadas
-                    identidade = {'pk': fechamento.pk}
-                    if competencia_aberta:
-                        identidade.update(colaborador_id=colab.pk, mes=mes, ano=ano)
-                    alterados = FechamentoMensal.objects.filter(**identidade).update(
+                    alterados = FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
                         horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
```

### (c) Filtrar a aprovação só pela PK

C11 deve cair no `assertRaises(FechamentoMensal.DoesNotExist)` porque a aprovação carimba a linha movida. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348` [nao verificado em execução]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1621,10 +1621,7 @@
         fechamento.save()
         return fechamento
 
-    linha = FechamentoMensal.objects.filter(
-        pk=fechamento.pk, colaborador_id=fechamento.colaborador_id,
-        mes=fechamento.mes, ano=fechamento.ano,
-    )
+    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
```

### (d) Retirar `previsto_em` do `UPDATE`

C4 deve cair no `assertNotEqual` de `previsto_em` porque o recálculo conserva o carimbo antigo da fixture. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:73` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248` [nao verificado em execução]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1415,7 +1415,6 @@
                         minutos_realizados=fechamento.minutos_realizados,
                         motivos_espelho=fechamento.motivos_espelho,
                         causa_espelho=fechamento.causa_espelho,
-                        previsto_em=fechamento.previsto_em,
                         derivado_em=timezone.now(),      # O48 passo 6: carimbo da lavra mensal
                     )
                     if competencia_aberta and alterados != 1:
```

## 17/12 18:18 · sessao e362d967400d · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: abrir a aba certa pelo link dos dois detalhes e testar o formulário visível no navegador | onde: app/templates/chamados/detalhe_local.html:57

## BLOQUEIO

**C5.1 fechou.** A pílula do titular usa `aguarda_o_colaborador` sobre as perguntas do próprio cartão. Uma pergunta viva sem texto mantém **Falta a sua resposta**, mesmo com outra já respondida. A pergunta segue o destino, ou o pai quando não tem destino. O pai fica sem a pílula quando a pergunta pertence a outro cartão. Um destino silenciado sai da lista. Uma pergunta morta pode aparecer no histórico do cartão, sem formulário e sem pílula de pendência. `app/chamados/services/fio.py:98` `app/chamados/services/fio.py:226` `app/chamados/services/fio.py:344` `app/chamados/services/fio.py:494` `app/chamados/services/fio.py:602` `app/chamados/services/janela_colab.py:70` `app/templates/chamados/partials/_card_atendimento.html:75` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:247` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:264`

**C5.2 fechou a presença do link, mas a chegada ao formulário ainda bloqueia.** Os dois GETs verificam titular, visibilidade e pergunta no cartão. Quando o sinal acende, **Responder em Meu Atendimento** abre a URL sem `aba`. Em uma sessão sem posição salva, a página abre **Justificativas** e deixa o formulário oculto em **Pendências** ou **Solicitações**. A pessoa precisa descobrir e abrir a aba. O teste segue o link por GET e acha o formulário no HTML, inclusive quando ele está oculto. A aba inicial já existia na main. O CTA dos dois detalhes entrou no diff da obra. `app/chamados/views.py:212` `app/chamados/views.py:272` `app/chamados/views.py:565` `app/templates/chamados/detalhe.html:50` `app/templates/chamados/detalhe_local.html:57` `app/templates/chamados/meu_atendimento.html:80` `app/templates/chamados/meu_atendimento.html:116` `app/templates/chamados/meu_atendimento.html:133` `app/templates/chamados/meu_atendimento.html:197` `app/static/css/hasner-ui.css:1372` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:309` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:320` `x_1_diff.patch:1`

**Quanto afeta.** As portas são `GET /chamados/local/<id>/` e `GET /chamados/<ticket_id>/`, para o titular cujo detalhe exibe o CTA. O script conta chamados e pessoas elegíveis por porta e no total, no esquema em que for executado. Usa a visibilidade e o juiz da c6 e considera a precedência da rota local e a seleção do registro GLPI. Volume real, cliques e estado da sessão em produção [nao verificado]. Execução do script [nao verificado]. `app/config/urls.py:28` `app/chamados/urls.py:12` `app/chamados/urls.py:15` `app/chamados/views.py:37` `app/chamados/views.py:212` `app/chamados/views.py:225` `app/chamados/views.py:260` `app/colaboradores/models.py:351`

```python
# No shell Django do esquema a contar. Somente leituras.
from chamados.models import ChamadoColaborador
from chamados.services.fio import aguarda_o_colaborador, carga_dos_cartoes_do_fio
from chamados.services.janela_colab import chamados_visiveis_colab
from chamados.views import _is_gestor
from colaboradores.models import Colaborador

chamados = {"local": set(), "glpi": set()}
pessoas = {"local": set(), "glpi": set()}

titulares = Colaborador.objects.filter(usuario__is_active=True).select_related(
    "usuario", "empresa"
)
for titular in titulares.iterator(chunk_size=200):
    if _is_gestor(titular.usuario):
        continue
    visiveis = list(chamados_visiveis_colab(titular).values_list("pk", "ticket_id_glpi"))
    if not visiveis:
        continue
    _, perguntas, *_ = carga_dos_cartoes_do_fio(
        titular.pk, [pk for pk, _ in visiveis]
    )
    for pk, ticket in visiveis:
        if not aguarda_o_colaborador(perguntas.get(pk, ())):
            continue
        porta = "local" if ticket is None else "glpi"
        if porta == "glpi":
            if ChamadoColaborador.objects.filter(pk=ticket, ticket_id_glpi__isnull=True).exists():
                continue
            registro = ChamadoColaborador.objects.filter(
                colaborador=titular, ticket_id_glpi=ticket
            ).first()
            if registro is None or registro.pk != pk:
                continue
        chamados[porta].add(pk)
        pessoas[porta].add(titular.pk)

for porta in chamados:
    print(porta, "chamados", len(chamados[porta]), "pessoas", len(pessoas[porta]))
print("total", "chamados", len(set.union(*chamados.values())),
      "pessoas", len(set.union(*pessoas.values())))
```

## Estado, leitores e telas

| Fonte | Escrita, leitura e significado |
|---|---|
| `status_local` | `abrir` e `criar` gravam o nascimento. `transicionar` chega a `_gravar_estado`; a atribuição temporária do juiz volta no `finally`. O motor, a fila, o histórico e a API leem o código persistido. O carimbo `resolvido_em` acompanha a transição terminal e é limpo na volta à vida. `app/chamados/models.py:65` `app/chamados/models.py:141` `app/chamados/models.py:242` `app/chamados/models.py:247` `app/chamados/models.py:383` `app/chamados/models.py:398` `app/chamados/models.py:1005` `app/chamados/models.py:1162` `app/chamados/services/painel.py:155` `app/relatorios/views.py:800` `app/api/views.py:1113` |
| `ESPERA_COLAB` e `ESTADO_TITLE` | `verbos.py` declara os mapas. `rotulo_para_pessoa` lê os dois e dá precedência à pergunta pendente, com tooltip próprio. `rotulo_de_registro` põe o desfecho terminal no texto. A fila e o seletor de movimento também leem `ESTADO_TITLE`, com texto visível próprio. Estado persistido, desfecho e ação esperada são informações distintas. `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/chamados/services/verbos.py:140` `app/chamados/services/verbos.py:149` `app/chamados/services/verbos.py:162` `app/chamados/services/verbos.py:170` |
| `status` do histórico | O seletor envia o código por GET. Os quatro valores continuam filtrando por igualdade, em conjunto com os demais campos. Opção e linha usam o mesmo rótulo: **Com o DP**, **Em apuracao**, **Encerrado · Resolvido** e **Encerrado · Fechado**. `app/chamados/catalogo/motor.py:29` `app/chamados/templatetags/chamados_tags.py:83` `app/chamados/templatetags/chamados_tags.py:89` `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:122` `app/relatorios/views.py:767` `app/relatorios/views.py:797` |

- **Titular e gestor.** Meu Atendimento monta os cartões para o colaborador vinculado ao login. Os dois detalhes também atendem ao gestor, para quem o sinal pessoal fica falso. Ele vê a descrição do estado, como **Com o DP** em aberto, e a fila de gestão lhe dá o verbo operacional. Para o titular, um destino terminal ainda visível com pergunta viva e sem texto conserva a pendência. Respondida a última pergunta, volta o rótulo do estado. `app/chamados/views.py:212` `app/chamados/views.py:233` `app/chamados/views.py:374` `app/chamados/views.py:575` `app/chamados/services/verbos.py:149` `app/chamados/services/verbos.py:162` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:258` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:272` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:336`
- **Cartão e fila.** Para a mesma pergunta conversacional, podem dar respostas diferentes. A fila credita o destino vivo no seu conjunto, senão o pai, e prioriza **Validar** quando já chegou uma resposta. O cartão lista no destino indicado, ou no pai sem destino, e pergunta se ainda falta texto ali. Assim, a fila pode creditar o pai de um destino cancelado enquanto o formulário está no destino. Um destino vivo silenciado pode continuar no universo de crédito da fila e ficar fora de Meu Atendimento. `app/chamados/services/raiox.py:150` `app/chamados/services/raiox.py:166` `app/chamados/catalogo/natureza.py:41` `app/chamados/services/verbos.py:30` `app/chamados/services/fio.py:98` `app/chamados/services/janela_colab.py:70`
- **Consultas e templates.** O cartão lê a lista já carregada com prefetch das decisões. O selo compara a contagem de consultas em um e cinco cartões. O detalhe consulta visibilidade e carrega as perguntas no GET da tela. O cartão é incluído nas duas abas e carrega sua biblioteca localmente. Histórico, justificativa e detalhes também carregam `chamados_tags` e fecham o `with` no próprio arquivo. A ação do cartão e a pílula compartilham o juiz de vitalidade, conforme L2. A ajuda da pílula sai da fonte comum, conforme L7. O clique do detalhe fica com a lacuna de L4 descrita acima. Os botões PDF usam o partial da L9. `app/chamados/services/fio.py:284` `app/chamados/services/fio.py:602` `app/chamados/models.py:4136` `app/chamados/views.py:218` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:197` `app/templates/chamados/meu_atendimento.html:127` `app/templates/chamados/meu_atendimento.html:144` `app/templates/chamados/partials/_card_atendimento.html:4` `app/templates/chamados/detalhe.html:4` `app/templates/chamados/detalhe_local.html:4` `app/templates/chamados/detalhe_local.html:118` `app/templates/relatorios/historico_chamados.html:2` `app/templates/relatorios/historico_chamados.html:80` `app/templates/ponto/partials/painel_justificativa.html:1` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:39` `app/docs/LEIS-UI.md:77`

**Histórico, justificativa e pauta tardia seguem corretos no recorte da c6.** Quem tem `ver_relatorios` ou `ver_justificativas` vê **Encerrado · Resolvido / Fechado / Cancelado / Superado** no registro. O histórico usa **Encerrado em** quando há carimbo. A pauta vai ao DP por `escrever`, com a mesma fonte de texto, a âncora do chamado e o marcador `[RESPOSTA-TARDIA]`. A aba e o contador usam destinatário e estado da pauta. O Copiloto apresenta o corpo como texto. Os dedupes e regex encontrados usam outros marcadores. O selo antigo cobra a âncora e `RESPOSTA-TARDIA`. Leitor que dependa da expressão antiga [nao verificado]. `app/relatorios/views.py:750` `app/ponto/views.py:1741` `app/templates/relatorios/historico_chamados.html:122` `app/templates/relatorios/historico_chamados.html:130` `app/templates/ponto/partials/painel_justificativa.html:79` `app/chamados/services/resposta_tardia.py:64` `app/pautas/services.py:203` `app/pautas/services.py:327` `app/pautas/views.py:33` `app/templates/core/_copiloto.html:406` `app/pautas/semanal.py:199` `app/chamados/services/fabrica_da_celula.py:326` `app/chamados/tests/test_resposta_tardia.py:66`

## Selos e classes de regressão

O anexo registra **100 testes verdes** e **nove mutantes com falhas**. Pela leitura, M01 perde a pílula no caso misto, M02 perde o formulário do destino, M03 acende a pílula para pergunta morta, M04 e M05 retiram o link de cada detalhe, M06 o vaza ao gestor, M07 acende a pendência no detalhe silenciado, M08 erra o tooltip e M09 quebra a igualdade de consultas. O anexo traz os nomes dos testes e as contagens. A asserção exata de cada falha e o RED executado diretamente sobre a c5 ficam [nao verificado]. `x_9_red.txt:1` `x_9_red.txt:2` `x_9_red.txt:7` `x_9_red.txt:12` `x_9_red.txt:14` `x_9_red.txt:16` `x_9_red.txt:18` `x_9_red.txt:21` `x_9_red.txt:24` `x_9_red.txt:32` [nao verificado]

- O falso injeta pílula e vitalidade separadamente e usa `tipo_resposta='texto'`, fora do catálogo. O ORM cobre pergunta real de escolha e POST no caso misto. O destino cancelado é montado por `update`, e o GET GLPI simula indisponibilidade. O selo da pauta para na chamada de `escrever`. Nos testes antigos localizados, **Fechado** é exigido no tooltip de movimento e `RESPOSTA-TARDIA` no corpo. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:55` `app/chamados/catalogo/respostas.py:20` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:145` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:180` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:240` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:272` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:299` `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_resposta_tardia.py:68`
- O selo ainda aceita um link cujo formulário fica oculto. O mutante que falta preserva link, HTTP 200 e formulário no HTML, mas impede a ativação da aba certa. O teste precisa clicar e verificar visibilidade para **Pendências** e **Solicitações**. Também falta exercitar por HTTP o conjunto retornado pelos quatro filtros e por um valor fora do seletor. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:106` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:309` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:320` `app/chamados/views.py:628` `app/templates/chamados/meu_atendimento.html:197`
- O achado da c6 é de ação visível no navegador e de selo que só alcança o HTML. O sinal pessoal é um atributo em memória, com o juiz reaproveitado. A escrita de estado continua no modelo, a de pauta passa por `escrever`, e o parâmetro homônimo com sentido de recorte continua na gestão. `app/chamados/services/fio.py:226` `app/chamados/services/fio.py:603` `app/chamados/views.py:212` `app/chamados/models.py:242` `app/chamados/services/resposta_tardia.py:66` `app/chamados/services/painel.py:302`

## FILA

1. **API e app.** `/api/chamados/v2/` expõe o código em `status`. Seu mapa próprio mostra **Aberto**, **Resolvido**, **Fechado** e tem a chave `em_atendimento`. Para `em_analise`, `registrado`, `cancelado` e `superado`, `status_display` devolve o código cru. A mensageria também transmite códigos em `status_local`, `situacao` e `estado`. O que a pessoa vê no APK ou no consumidor da mensageria [nao verificado]. `app/api/urls.py:73` `app/api/views.py:1113` `app/api/views_mensageria.py:430` `app/api/views_mensageria.py:1101` `app/api/views_mensageria.py:2182` `app/chamados/services/historico.py:158`
2. **PDF e L6.** Quem tem `ver_relatorios` vê o código cru na linha do PDF. HTML e PDF continuam aplicando o filtro em funções distintas. `app/relatorios/views.py:800` `app/relatorios/views.py:933` `app/relatorios/views.py:975` `app/relatorios/pdf_chamados.py:116` `app/docs/LEIS-UI.md:68`
3. **URL fora do seletor.** Com colaborador encontrado, `cancelado`, `superado` e `registrado` filtram por igualdade. Um valor arbitrário consulta o literal e retorna vazio quando não há correspondência. Sem opção selecionada, o navegador apresenta **Todos** e o próximo envio, inclusive o do PDF, pode limpar o recorte. Na gestão, `status=historico` é um recorte. `app/relatorios/views.py:767` `app/relatorios/views.py:799` `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:80` `app/chamados/services/painel.py:302`
4. **Vocabulário legado visível.** Titular e gestor ainda veem **Resolvido em** nos detalhes quando há carimbo e **Este chamado está fechado** no ramo `fechado`. O manual ensina nomes antigos no seletor de movimento. O SLA escreve **chamado aberto há** no fio. Os emojis desses trechos já infringiam L10. A tabela GLPI mostra o estado remoto por mapa próprio. No JS da fila, o código local serve ao filtro e a célula visível usa o verbo. Nos pushes conferidos, o corpo vem do assunto, da mensagem ou do motivo da disputa. Outros e-mails, pushes ou JS que imprimam o estado local [nao verificado]. `app/templates/chamados/detalhe.html:61` `app/templates/chamados/detalhe.html:153` `app/templates/chamados/detalhe_local.html:68` `app/templates/chamados/detalhe_local.html:411` `app/templates/core/manual.html:207` `app/chamados/management/commands/alertar_chamados_sla.py:44` `app/docs/LEIS-UI.md:120` `app/chamados/glpi_client.py:126` `app/templates/chamados/partials/tabela_chamados.html:43` `app/templates/chamados/painel_gestao.html:392` `app/templates/chamados/partials/_lista_chamados.html:80` `app/chamados/services/acoes_chamado.py:309` `app/chamados/services/disputa_emissao.py:1924`
5. **Modal de gestão.** Além do GET de gestão, o POST HTMX recusado pode devolver o mesmo fragmento com contexto administrativo. O fragmento lê a espera pelo estado. Incidência em produção [nao verificado]. `app/chamados/views.py:885` `app/chamados/views.py:1417` `app/chamados/views.py:1428` `app/templates/chamados/partials/modal_fio.html:103`

Os onze hashes de conteúdo da cópia coincidem com o diff fornecido. Identidade do commit `b6d898db6fc3d881ef552416932c841412ffc1cd` [nao verificado]. Uma janela inicial de leitura do fio teve 141 linhas e excedeu o limite pedido. `x_1_diff.patch:1` `app/chamados/services/fio.py:212`

## 17/12 18:18 · sessao a569b2e027e9 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval e medir antes de decidir o encerramento | onde: app/docs/CORTES.md:696

## 1. Aval contra a lei e os cortes anteriores

- **O item 3 omite uma condição.** A ENTRADA-DE-OBRA e o LACO-MEDE-IMPACTO exigem menos de 10 colaboradores **e** nenhum dinheiro já exportado errado. A sonda mensal não verifica o TXT vigente nem o que foi entregue. **Correção literal:** “Menos de 10 colaboradores em cada competência **e nenhum dinheiro já exportado errado**: reduzir a lista ao DP ou aviso. Se a condição não fechar, PAROU com o número.” A aplicação imediata vem do corte nominal de x_1. A regra geral ainda consta como aguardando pouso. [CLAUDE.md:31] [CLAUDE.md:209] [CLAUDE.md:233] [app/docs/CORTES.md:696] [x_1_aval.txt:1] [x_3_roteiro.py:24] [nao verificado]

- **L-099, L-002, L-095, L-096 e L-114.** O corte pode encerrar a **candidata** sem pouso. A medida não certifica a coerência dos leitores nem cumpre a promessa da obra. **Correção literal:** “CADASTRO e BATIDA vão à lista do DP. Cada achado de ESTRUTURA fica com cenário na bateria ou linha identificada na lista do admin, com dono. Encerrada sem pouso, sem certificação da entrega.” Isso preserva a autoridade comum dos leitores, a lavratura diária e o critério de certificação de uma troca estrutural. [app/docs/LEIS.md:60] [app/docs/LEIS.md:115] [app/docs/LEIS.md:116] [app/docs/LEIS.md:124] [app/docs/LEIS.md:159] [CLAUDE.md:162] [nao verificado]

- **Avais anteriores.** O `REAPONTA-SEM-PAR-1712-1435`, item 5, manda seguir a cadeia c95. O item 1 de x_1 muda essa ordem para a volta em questão. **Correção literal:** “Substitui o item 5 do REAPONTA quanto à continuidade da cadeia. Qualquer aplicação futura do passivo segue aguardando O317/B1.” `FOLHA-SEM-MOTOR-1112-0830` mantém o motor fora e destina o defeito de feriado ao dono registrado. `DESENHO-FOLHA-E-DIA-0712-1205` disciplina a guarda, o horizonte e eventual pouso. `FECHAMENTO-ONLINE` e `ESPELHO-ONLINE-0312-1810` preservam a obrigação de atualização do número. A medida de triagem de x_1 é compatível com esses cortes. O veto de x_1 à escrita em exportada vale para este ato. A regra geral fora da guarda é a L-113. O endereço da obra na cópia é **BACKLOG:2617**. [app/docs/CORTES.md:340] [app/docs/CORTES.md:678] [app/docs/CORTES.md:691] [app/docs/CORTES.md:692] [app/docs/PROMPTS.md:3631] [app/docs/PROMPTS.md:3753] [app/docs/LEIS.md:161] [app/docs/BACKLOG.md:2613] [app/docs/BACKLOG.md:2617] [x_1_aval.txt:1] [nao verificado]

## 2. O que a porta do TXT cobre

- **A premissa é verdadeira para um recorte.** O botão faz POST em `gerar_txt`. A view consulta um carimbo verde **do dia, da empresa, da competência e da tentativa vigente**. Sem medida ou após falha, pode disparar o job em segundo plano. O clique usa o resultado do carimbo e, quando libera, faz uma leitura nova para classificar e montar o TXT. Essa montagem usa os objetos do recálculo, com a proteção da competência guardada e com `turnos_abertos` gravado para o carimbo de aprovação. Uma alteração depois da medição pode ficar fora do carimbo do dia. [app/folha/views.py:127] [app/folha/views.py:181] [app/folha/views.py:212] [app/folha/views.py:237] [app/folha/views.py:412] [app/folha/urls.py:21] [app/folha/porta_export.py:1393] [app/folha/porta_export.py:1456] [app/ponto/services/fechamento.py:766] [nao verificado]

- **O que recusa.** `cartao_x_txt` compara o resumo do cartão com o **mensal gravado**, por colaborador elegível segundo a classificação que lê o gravado. Compara totais mensais de HE 50%, 100% e feriado, noturno, intra, faltas em dias, total de extras quando aplicável e atraso somado à saída antecipada. As tolerâncias são `0,02 h` e `0,5 dia` para faltas. O colaborador sem mensal fica fora da comparação. Uma divergência nesse contador de competência inteira barra a porta da empresa. Também barram tela × PDF, topo × soma da coluna, uso do builder, HE acima do teto de sobreposição com intra e HE acima do limite sem decisão quando o cadastro liga a trava. `calendario_x_espelho` ainda entra na fórmula, mas a lista fica vazia nesta versão. A emenda que manda reter só o colaborador por HE consta em construção. [app/relatorios/management/commands/cartao_x_txt_divergentes.py:49] [app/relatorios/cartao_pela_celula.py:237] [app/relatorios/cartao_pela_celula.py:254] [app/folha/export.py:898] [app/folha/porta_export.py:557] [app/folha/porta_export.py:654] [app/folha/porta_export.py:723] [app/folha/porta_export.py:799] [app/folha/porta_export.py:1274] [app/docs/CORTES.md:693]

- **O que fica no diagnóstico.** Mensal × soma de `DiaPago`, por campo e colaborador, e espelho × `DiaPago`, por **dia e colaborador**, ficam fora da recusa. A comparação diária de `porta_export.py:61` mede horas trabalhadas pagas, com tolerância de `0,02 h`, no universo que entra no TXT. Também ficam fora da recusa linha × badge, ausência de lavratura, casos não medidos, diferenças congeladas e dias em aberto. **Correção literal da premissa:** “O botão exige carimbo diário. A recusa cobre diferenças nas rubricas mensais comparadas entre cartão e gravado, no universo elegível. A defasagem diária é diagnóstica.” [app/folha/porta_export.py:61] [app/folha/porta_export.py:106] [app/folha/porta_export.py:514] [app/folha/porta_export.py:683] [app/folha/porta_export.py:723]

- **TXT fora da porta.** `regerar_txt_dominio` monta pelo mensal gravado, valida o layout e grava o arquivo sem chamar a porta. Com `--aplicar`, pode registrar o substituto e invalidar o anterior. `materializar_passivo_validado` também escreve um TXT parcial para conferência, sem registrá-lo como vigente. O botão de histórico baixa o conteúdo já registrado. Uso desses caminhos em produção neste caso [nao verificado]. [app/folha/management/commands/regerar_txt_dominio.py:90] [app/folha/management/commands/regerar_txt_dominio.py:104] [app/folha/management/commands/regerar_txt_dominio.py:123] [app/folha/export.py:830] [app/chamados/management/commands/materializar_passivo_validado.py:293] [app/folha/views.py:538]

## 3. Quem já lê o gravado antes do export

| Leitor | Dependência na cópia |
|---|---|
| Painéis | O painel lateral do fechamento exige o `pk` gravado e lê os números online. O dashboard do supervisor recebe os mensais gravados. O preview da folha também parte da classificação pelo gravado. [app/ponto/views.py:1012] [app/core/views.py:418] [app/ponto/janelas.py:107] [app/folha/views.py:318] [app/folha/fora_da_folha.py:151] |
| Espelho e cartão/PDF | O pago e as rubricas do dia leem `DiaPago`. No resumo da competência, as rubricas vêm do fechamento online quando há mensal, e `turnos_abertos` vem do gravado. Sem mensal, o resumo pode usar a lavratura diária. Zero turnos gravados pode limpar a indicação diária de aberto. [app/ponto/services/espelho.py:462] [app/ponto/services/espelho.py:842] [app/ponto/services/espelho.py:1359] [app/relatorios/cartao_pela_celula.py:49] [app/relatorios/cartao_pela_celula.py:366] [app/relatorios/cartao_pela_celula.py:394] [app/relatorios/pdf_espelho.py:603] |
| Lista do mensal e aprovação | A lista e sua paginação leem o mensal gravado para números, prontidão e travas. A aprovação em lote julga as linhas gravadas. A individual julga o fechamento lido e carimba a linha gravada com `save()` inteiro. [app/ponto/views.py:1102] [app/ponto/views.py:1158] [app/ponto/services/fechamento_lista.py:77] [app/ponto/views.py:1294] [app/ponto/views.py:1320] [app/ponto/views.py:1504] [app/ponto/views.py:1529] [app/ponto/services/fechamento.py:1602] |
| Relatórios | Horas por mês, CSV e inconsistências leem `FechamentoMensal`. O extrato parcial soma o `DiaPago` gravado no intervalo. [app/relatorios/views.py:63] [app/relatorios/views.py:74] [app/relatorios/views.py:135] [app/relatorios/views.py:145] [app/relatorios/views.py:547] |

## 4. O que fica travado no BACKLOG

- **Direta:** `PREVISTO-ZERADO-SEM-GUARDA` espera **FOLHA-ONLINE certificada** e `DESLIGADO-PORTA-DO-CHAMADO`. A atribuição do save inteiro à `RECALCULO-APAGA-APROVACAO` já foi resolvida. **Em cadeia:** `COMPETENCIA-PAGA-UM-JUIZ` segue a FOLHA e a PREVISTO. Dela dependem `SAIDA-NOTURNA-D3-COMPETENCIA-PAGA` e o apply de `E4B-NOS-24`. A própria linha da COMPETENCIA registra ainda a JUSTIFICATIVA e E4B 18–19 como entregas que ela destrava. Encerrar a candidata não satisfaz a certificação exigida. [app/docs/BACKLOG.md:1532] [app/docs/BACKLOG.md:2530] [app/docs/BACKLOG.md:3327] [app/docs/BACKLOG.md:2410] [app/docs/BACKLOG.md:3343] [app/docs/CORTES.md:692]

- **O317/B1 é pré-requisito do passivo da FOLHA**, na direção inversa. `BATERIA-DINHEIRO` tem fila própria. O **fim do estrutural** exige FOLHA-ONLINE como parâmetro separado. A mera ordem das raias não prova outras dependências. [app/docs/BACKLOG.md:1808] [app/docs/BACKLOG.md:2009] [app/docs/BACKLOG.md:2086] [app/docs/BACKLOG.md:2617] [app/docs/CORTES.md:672]

## 5. O roteiro x_3

- **Mede o mensal de 10, 11 e 12, em leitura.** Compara os campos de `CAMPOS` do `FechamentoMensal` com o recálculo real, inclusive o devido em memória onde a guarda se aplicaria. Confere o universo, conta cada colaborador uma vez e soma deltas absolutos por campo em minutos. Confere banco, host e schema e impõe `REPEATABLE READ READ ONLY`. **Ajuste literal para “transação desfeita”:** marcar `transaction.set_rollback(True)` depois da coleta, dentro de `atomic`. Como fornecido, o caminho de sucesso encerra normalmente a transação somente leitura. O aval também precisa apontar explicitamente para x_3, pois o roteiro de x_2 lista **09, 10 e 11**. Execução e resultados [nao verificado]. [x_1_aval.txt:1] [x_2_quanto_c95.md:13] [x_3_roteiro.py:24] [x_3_roteiro.py:75] [app/ponto/services/fechamento.py:650] [app/ponto/services/fechamento.py:720] [app/ponto/services/fechamento.py:2097]

- **Onde o número engana.** Linha presente de um lado só entra no número de colaboradores sem entrar nos minutos. Nulo divergente entra na contagem de `colabs_com_minuto_ou_hora` mesmo sem delta calculável. Contagens de turnos, dias e inconsistências entram no limiar. Totais e subrubricas se sobrepõem, diferenças entre dias podem se cancelar antes da soma mensal, e `DiaPago`, texto e causas ficam fora. O resultado não identifica os casos para a lista do DP nem prova erro no TXT entregue. Os **417/602** históricos incluem mensal **ou** diário, com **133** só de texto ou inconsistência. Os **349/610** são da relavra posterior. Nenhum dos dois é uma base comparável ao contador de x_3. [x_3_roteiro.py:38] [x_3_roteiro.py:64] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [app/ponto/services/fechamento.py:1188] [app/docs/RELATO.md:10032] [app/docs/RELATO.md:10037]

- **Comp 12 aberta.** `Max(atualizado_em)` de todo 2026 é o último toque de uma linha, inclusive por aprovação individual, e não a data da captura da sombra nem um instante comum de lavra. O recálculo usa os insumos do snapshot para a janela de cada empresa, com margem de batidas na borda, e usa aquele `agora` para decidir furos e abertos. Isso pode misturar movimentação normal de uma competência aberta, diferença de recorte temporal e atraso real do escritor. Publique a 12 como parcial, com o instante da captura, o instante do recálculo e a janela por empresa. Volume atribuível à defasagem e dinheiro já exportado errado [nao verificado]. [x_3_roteiro.py:88] [app/ponto/models.py:484] [app/ponto/services/fechamento.py:842] [app/ponto/services/fechamento.py:1116] [app/ponto/services/fechamento.py:1246] [app/ponto/services/fechamento.py:1602] [app/ponto/janelas.py:66]

**Lacuna para o chat.** Qual entrega passa a satisfazer **“FOLHA-ONLINE certificada”** se a candidata encerrar sem pouso? Os cortes dão o limiar de triagem e a exigência de certificação, mas não designam a entrega substituta. **A)** Encerrar a candidata, registrar os donos e reescrever as travas com as entregas que as substituem. Custo: reescopo e certificação antes de baixar cada trava. **B)** Manter a obra estacionada, sem construtor novo, até a medida válida e a verificação do exportado, preservando as travas atuais. Custo: as entregas dependentes continuam aguardando. [CLAUDE.md:219] [app/docs/CORTES.md:672] [app/docs/CORTES.md:692] [app/docs/CORTES.md:696] [app/docs/BACKLOG.md:1532] [nao verificado]

A conferência foi estática. Na leitura, excedi a janela de ~120 linhas em trechos da view e da porta e reli alguns trechos. [app/folha/views.py:105] [app/folha/porta_export.py:654]

## 17/12 18:17 · sessao f72d440d43a6 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo opus verificador | onde: app/ponto/services/fechamento.py:240

Cada dia da janela passa por `vinculo_do_dia`. A fatia recebe os dias atribuídos ao seu vínculo, respeita o piso da operação e é pulada se ficar vazia. Dias sem dono ficam fora de `dias_cobertos`, e o pad continua disponível para o pareamento da virada. [fechamento.py](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526/app/ponto/services/fechamento.py:240)

A chamada a `calcular_mes` ficou no apurador. O Esmeril fornece o contexto que traduz a exceção dessa chamada e registra o `WARNING` com PK, janela e classe da causa. Falhas de montagem, carga de borda, preparação de ata e composição propagam. O teste de `fim+1` confirma a exceção original depois de três ocorrências de A1 na primeira fatia e zero chamadas a `gravar_lavra`. O controle de falha do motor preserva A5. [fechamento.py:352](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526/app/ponto/services/fechamento.py:352) · [esmeril_espelho.py:213](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526/app/ponto/services/esmeril_espelho.py:213) · [test_esmeril_regua_por_dia.py:339](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526/app/ponto/tests/test_esmeril_regua_por_dia.py:339) · [teste da borda:377](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526/app/ponto/tests/test_esmeril_regua_por_dia.py:377) [nao verificado]

**Diff da cópia**

```bash
git diff HEAD -- ponto/services/fechamento.py ponto/services/esmeril_espelho.py ponto/tests/test_esmeril_regua_por_dia.py
```

**Verificação local.** Passaram 33 testes de comportamento e 25 selos no ensaio em memória, com dublês de infraestrutura porque o Django estava indisponível. Os três REDs da cura falharam na base `ee8dc671`: quatro pares na sobreposição, períodos atribuídos a geradora ausente ou vencida, e `OSError` engolido na borda. Os cinco diffs abaixo passaram em `git apply --check` e derrubaram os casos indicados no ensaio. Suite nativa com Django, efeitos em registros e alcance em produção [nao verificado]. `app/requirements.txt:13`, `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `:189`, `:377`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:67`, `app/ponto/tests/test_ramo2_heranca_vao.py:424`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:230`

### Mutantes da matriz

**1. Sobreposição.** Restaurar a faixa inteira em cada fatia devolve quatro pares de 540 min. O teste exige dois pares e 1.080 min no PK mais recente, com A6 ausente. `app/ponto/tests/test_esmeril_regua_por_dia.py:172`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -279,6 +279,7 @@
 
     for esc in escalas:
-        _dias_da_fatia = {d for d, pk in _dono_do_dia.items()
-                          if pk == esc.pk and d >= DATA_INICIO_OPERACAO}
+        primeiro = max(ini, esc.data_inicio, DATA_INICIO_OPERACAO)
+        ultimo = min(fim, esc.data_fim or fim)
+        _dias_da_fatia = {primeiro + i * um_dia for i in range((ultimo - primeiro).days + 1)}
         if not _dias_da_fatia:
             continue
```

**2. Geradora.** Refazer a consulta como se a célula estivesse ausente preenche o `None` da geradora vencida ou ausente da carga. O teste cobra períodos, PK e cobertura. Os ensaios isolados de escolher sempre o mais recente e de ignorar a geradora válida também derrubaram o teste. `app/ponto/tests/test_esmeril_regua_por_dia.py:189`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -240,4 +240,6 @@
     while dia <= fim:
         dono = vinculo_do_dia(colab.id, dia, escalas, celulas=celulas)
+        if dono is None:
+            dono = vinculo_do_dia(colab.id, dia, escalas, celulas={})
         if dono is not None:
             _dono_do_dia[dia] = dono.pk
```

**3. Pad.** Promover as geradoras do pad à lista de fatias derruba o controle negativo. Desligar somente a consulta local, em ensaio isolado, devolve dois pares na primeira janela e zero na segunda. O positivo exige um par de 240 min por janela, com PK, jornada e pontas corretos. `app/ponto/tests/test_esmeril_regua_por_dia.py:266`, `:279`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -193,5 +193,5 @@
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
 
-    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
+    geradoras = {cel.escala_geradora_id for cel in celulas_da_geometria.values() if cel.escala_geradora_id}
     escalas = sorted(escalas_do_periodo(c.pk, ini, fim, mais=geradoras), key=lambda esc: esc.data_inicio)
     if escalas:
@@ -220,5 +220,5 @@
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
-                                       carregar_bordas_da_geometria=True,
+                                       carregar_bordas_da_geometria=False,
                                        contexto_do_calculo=traduzir_falha_do_calculo)
         except _FalhaNoCalculoDoEsmeril as erro:
```

**4. Falha de carga.** Restaurar a captura ampla engole o `OSError` em `fim+1` e deixa a coleta seguir até a publicação. Cai o teste que exige a exceção original antes da lavra. O controle de `calcular_mes` cobra um único `WARNING` com PK, janela e classe, além da preservação de A5. `app/ponto/tests/test_esmeril_regua_por_dia.py:377`, `:339`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -222,10 +222,10 @@
                                        carregar_bordas_da_geometria=True,
                                        contexto_do_calculo=traduzir_falha_do_calculo)
-        except _FalhaNoCalculoDoEsmeril as erro:
+        except Exception as erro:
             import logging
 
             logging.getLogger('ponto').warning(
                 'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
-                c.pk, ini, fim, type(erro.__cause__).__name__,
+                c.pk, ini, fim, type(erro.__cause__ or erro).__name__,
             )
         else:
```

**5. Feriado municipal.** Retirar os feriados do motor mantém os dois períodos e muda a dobra esperada de `[240, 0]` para `[0, 0]`. Os controles cobriram também o buraco, os 660 min da pausa na virada, a CCT na data inicial da fatia, a classe intermitente e a consulta de folgas sob demanda. `app/ponto/tests/test_esmeril_regua_por_dia.py:299`, `:257`, `:247`, `:236`, `:428`, `:317`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -204,5 +204,5 @@
 
         def montar_motor(esc, fatia_ini, _fatia_fim):
-            motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
+            motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=())
             exige_memos(motor)
             motor.celulas_alimentadas = celulas_da_geometria
```

### Censo dos leitores

| Leitor | Efeito no valor |
|---|---|
| **Fechamento**, chamada em `app/ponto/services/fechamento.py:922`. Lê cobertura em `:929` e `:965`, períodos normais em `:1195`, `:1385`, `:1448`, os dois conjuntos em `:1204` e o contexto de FT em `:1155`. | `periodos` e `periodos_ft` podem mudar em sobreposição ou dia sem dono. `dias_cobertos` exclui os dias sem dono, que vão para o caminho de órfãos quando há batidas e candidatos. |
| **Espelho**, chamada em `app/ponto/services/espelho.py:1214`. Propaga o resultado em `:1217` e consome os dois conjuntos em `:82`, `:84`, `:364` e `:374`. | A apuração consultada pode mudar nos mesmos casos. A apresentação de abertos e a consulta da tela passam pelo resultado em `:394` e `:1292`. |
| **Esmeril**, chamada em `app/ponto/services/esmeril_espelho.py:220` e leitura de `periodos` por A1/A6 em `:232`. A5 lê as órfãs da ata em `:159` e `:177`. | A1 e A6 podem mudar com a atribuição dos períodos. A5 conserva sua fonte e sobrevive à falha de cálculo. A falha externa interrompe a coleta antes de `:372`. |
| **`donos_dos_turnos`**, consulta local em `app/ponto/services/fechamento.py:265`, `:269`, `:278`, usada no pareamento em `:309`. | A resposta por data e carga segue pelo mesmo juiz. As fatias que rodam podem mudar as chaves consultadas. O mapa é local ao apurador. |
| **Consumidores da autoridade do espelho**, em `app/ponto/services/autorizacao_he_periodo.py:96`, `app/folha/porta_export.py:77`, `app/ponto/management/commands/diff_calculador.py:148`, `app/ponto/management/commands/aplicar_09_he_intra.py:87` e `app/ponto/management/commands/diff_janela_he.py:59`. | Recebem a apuração recalculada pela mesma porta. Valores de execuções desses consumidores [nao verificado]. |
| **Consumidores do Esmeril**, em `app/ponto/services/esmeril_espelho.py:247` e `:278`, `app/api/views_mensageria.py:1810` e `:1825`, `mensageria/nucleo/ferramentas.py:1051` e `:1058`, `app/escala/views.py:507`, `app/escala/services/cadastro_realidade.py:1060` e `app/chamados/services/validacao.py:1349`. | Pessoa e frota podem receber A1/A6 diferentes quando recalculadas. Tela, PDF e prévia leem a lavra publicada. `so_escala` sai antes de A1/A6 em `app/ponto/services/esmeril_espelho.py:135`, pela chamada de `app/escala/services/escala_certa.py:42`. |

**Chamadas e inspeções de teste encontradas no grep** [nao verificado]

- `app/ponto/tests/test_esmeril_regua_por_dia.py:86`, `:185`, `:210`, `:295` registram o composto, os períodos e a cobertura dos casos da c6. `app/ponto/tests/test_composicao_de_fatias_e_total.py:86`, `:104`, `:127`, `:165`, `:197`, `:284` exercitam composição e recorte, com cobertura lida em `:172` e `:201`. Os controles executados preservaram os valores esperados.
- `app/ponto/tests/test_ramo2_heranca_vao.py:142`, `:160`, `:183`, `:248`, `:334`, `:392`, `:417`, `:522`, `:743`, `:758`, `:837`, `:841`, `:937`, `:958`, `:977` chamam o apurador nos cenários de virada, anomalia e períodos. Os sete controles selecionados conservaram os valores esperados. Execução integral do módulo [nao verificado].
- `app/ponto/tests/test_premarcacao_sem_marcos.py:71`, `:271`, `app/ponto/tests/test_ramo2b_c2u_export.py:16`, `app/ponto/tests/test_feriado_um_juiz.py:1055`, `:1115`, `:1199` e os interceptadores de `app/ponto/tests/test_feriado_um_juiz_porta.py:410`, `:1084`, `:1185` consomem a apuração ou seus períodos. Valores nessas execuções [nao verificado].
- `app/ponto/tests/test_razao_sobra_fechamento.py:107`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:271` e `app/ponto/tests/test_feriado_um_juiz.py:107`, `:345` substituem a porta por dublês com dados próprios. `app/ponto/tests/feriado_um_juiz_mutantes.py:854`, `:857` redireciona para a apuração real. `app/ponto/tests/test_he_pendente_identity_map.py:140` lê períodos via espelho. Execução destes casos [nao verificado].

## 17/12 18:13 · sessao ec3390d53cab · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: construir pela apuração compartilhada após o pouso da INTERVALO | onde: app/ponto/services/fechamento.py:167

PAPEL: construir — mão única, com a resposta de cada RED escrita antes do código. `app/docs/PROMPTS.md:3651,3733` · `CLAUDE.md:39–49,168–174`  
OBRA: EC141-JORNADA-42H-1012-1110 — competência 12/2026, janela de 21/11 a 20/12 para corte 21. `app/docs/PROMPTS.md:3651,3751` · `app/ponto/janelas.py:22–33,66–69`  
BASE: `b2ebe59fafd2736fb4f4f0851cac31cb1db51c36`, informada como INTERVALO c56, com x_1 `0f3397aab25442ce59bf35dd87713fd1a49eabac` no mesmo pouso do cálculo. A cópia traz `_aplicar_intervalo` nos três motores. SHA Git, pouso da INTERVALO e aplicação de x_1 [nao verificado]. A fila registra que a PAR encerrou sem pouso e deixou de travar a obra. `app/ponto/motor_calculo_v2.py:2161,3193,3302,3559` · `app/docs/BACKLOG.md:2009–2010,2901`  
ARQUIVOS: lista fechada da fatia de cálculo, sobre x_1. `app/docs/PROMPTS.md:3651,3733` · `app/ponto/services/fechamento.py:167,965`

- `app/core/regua_cct.py` — consumir o leitor de x_1 por dia da jornada e admitir o posto efetivo quando a prova do trecho o exigir. `app/core/regua_cct.py:297,328–339` · `app/ponto/models.py:84–103`
- `app/ponto/motor_calculo_v2.py` — fechar as referências semanal e mensal e publicar a classificação com o dia da jornada. `app/ponto/motor_calculo_v2.py:3151,3250–3269,3496–3526,3745–3762`
- `app/ponto/services/fechamento.py` — alimentar e compor a apuração comum, proteger a escrita e usar a lavra existente. `app/ponto/services/fechamento.py:167,413–440,935–968,1417–1451`
- `app/ponto/services/espelho.py` — levar o contexto da competência à autoridade compartilhada, inclusive quando o recorte visual for maior. `app/ponto/services/espelho.py:1212–1219,1285–1294,1351–1362`
- `app/folha/views.py` — na entrega da fatia, conferir K6 sob a trava existente antes de apurar ou emitir. `app/folha/views.py:103–105,133–140,181–187,264–269`
- `app/ponto/tests/test_ec141_competencia_12.py` — arquivo proposto para os REDs e as provas pelas portas reais. `CLAUDE.md:39–49,173–174`

## CENSO FECHADO

**leitores:**

- **Entrada única dos três ciclos:** `ponto.services.fechamento.apurar_por_fatia`. Hoje ela monta um motor por fatia de vínculo, chama `motor.calcular_mes` e compõe o resultado. É ali que entra a carga por dia e se fecha o residual **uma vez após reunir as fatias**. As duas montagens hoje perguntam a régua em `fatia_ini`. A mesma escala pode atravessar duas vigências de carga. Nesta cópia, `2.640` está no ramo semanal do partido e no banco do comercial. O 12×36 tem HE diária e ainda precisa da referência mensal. `app/ponto/services/fechamento.py:167,278–284,340–348,413–440,935–968` · `app/ponto/services/espelho.py:1150–1165,1212–1219` · `app/ponto/motor_calculo_v2.py:3250–3269,3496–3526,3543,3745–3762`
- **Mensal e espelho/PDF:** o painel lê `fechamento_lido`, que chama o fechamento em memória. A lista lê `FechamentoMensal` gravado. O espelho chega à função comum por `autoridade_do_periodo`. Os totais do cartão passam por `folha_manda` e `fechamento_lido`. `app/ponto/views.py:1005–1015,1158–1163` · `app/ponto/services/fechamento.py:2104–2112` · `app/ponto/services/espelho.py:1212–1219,1291–1294,1351–1362` · `app/relatorios/cartao_pela_celula.py:55–69` · `app/relatorios/pdf_espelho.py:180,289–292`
- **Lavra, Gestão de HE e TXT:** `dia_pago.lavrar` recebe os períodos classificados e o mapa de dia da jornada. A Gestão lê a HE lavrada em `DiaPago` e usa o espelho para as pontas pendentes. O residual semanal admitido dentro dos marcos pode mudar a HE lavrada com **zero** minutos novos de ponta pendente. O TXT lê o mensal em memória, passa por `classificar_export` e monta eventos em horas pela rubrica cadastrada. `app/ponto/services/fechamento.py:1425–1451` · `app/ponto/services/dia_pago.py:197–208,768–799` · `app/ponto/services/gestao_he.py:262–279` · `app/ponto/services/he_pendente_lavrado.py:58–96` · `app/folha/views.py:181–188,234–237` · `app/folha/export.py:825–855`

**escritores:**

- O cadastro e sua trilha vêm de x_1. O motor classifica os minutos. `recalcular_fechamento_mes` grava `FechamentoMensal` e chama `dia_pago.lavrar` na mesma transação. A porta da folha registra o TXT entregue em `ExportacaoDominio`, com conteúdo e SHA-256. `x_1_cadastro.patch` (`app/core/services/carga_semanal.py:50–93` no patch) · `app/ponto/services/fechamento.py:1071–1078,1356–1428,1464–1467` · `app/ponto/services/dia_pago.py:184–185,367–395` · `app/folha/views.py:264–269` · `app/folha/models.py:75–102`

**DECISOES:**

1. **Vigência pelo cadastro.** Alimentar uma vez por dia da jornada, inclusive repousos, com `carga_semanal_min`, `repousos_semana` e `carga_fonte`. Posto vigente vence geral. Para PA3, usar o posto efetivo comprovado de cada trecho e o menor limite diário documentado para o mesmo vínculo e dia. A carga semanal tem efeito também com o switch de CCT desligado. **Proibido `if` de data da EC141 no motor em qualquer desenho.** A data da jornada consulta a vigência. A janela da competência delimita o ato. `x_1_cadastro.patch` (`app/core/regua_cct.py:299–310,353–365` no patch) · `app/core/regua_cct.py:449–458` · `app/docs/PROMPTS.md:3651,3680,3733` · `app/ponto/models.py:84–103`
2. **Cadastro de carga ausente.** `None` deixa indeterminado o teto dependente e o efeito de repouso correspondente. Publicar o dia, posto e `carga_fonte` da lacuna para o DP. Preservar batidas, minutos admitidos, previsto e rubricas já decididas por fundamento independente. Reter a parcela dependente na apuração definitiva enquanto faltar o cadastro. São **zero minutos novos autorizados por essa regra**, com o **devido indeterminado**. `x_1_cadastro.patch` (`app/core/regua_cct.py:299–310` no patch) · `app/docs/LEIS.md:64,115,124`
3. **Um residual semanal nos ciclos semanais.** Compor segunda a domingo e usar a carga vigente em cada dia, com precisão até a apresentação. Aplicar o teto aos minutos admitidos depois de pausa e janela, descontando a HE diária já reconhecida na base e respeitando a partição da folga e da dobra. Atribuir pela cláusula aplicável e, no silêncio dela, à última faixa elegível, pelo percentual devido. Substituir o ramo fixo do partido e sua segunda tolerância sobre minutos já admitidos. `app/docs/PROMPTS.md:3651,3653,3680` · `app/docs/LEIS.md:79–82,115,117,119` · `app/ponto/motor_calculo_v2.py:284–288,3496–3526` · `app/ponto/calculador/regras.py:398–431`
4. **12×36 válida.** A semana serve ao controle. Preservar a HE diária da prorrogação admitida e apurar o residual mensal pela vigência e pelos dias de vínculo. Aplicar o piso condicionado de PA1 quando instrumento e grade comprovarem a projeção exigida. Aplicar o abono de gala/nojo ao teto de PA14, com trabalho computado pelas batidas. Liquidar na comp 12 a parcela já determinada até o corte. `app/docs/PROMPTS.md:3653,3680,3751` · `app/ponto/motor_calculo_v2.py:3250–3269` · `app/escala/utils.py:2391–2440` · `app/ponto/services/efeito_ausencia.py:10–30`
5. **Banco pelo título.** No comercial, usar grade pactuada ou teto proporcional conforme o título válido. Sem título comprovado, o cálculo novo deixa de constituir débito. Na 12×36, folga adicional exige cláusula expressa e prazo para o excedente estrutural. A prorrogação real, o saldo vencido e o saldo de rescisão seguem a destinação de PA7. Os campos de compensação da cópia servem à triagem. `app/docs/PROMPTS.md:3653,3680` · `app/core/regua_cct.py:72–89` · `app/ponto/motor_calculo_v2.py:3738–3762`
6. **Repouso e fatos do dia.** Ler repousos separadamente da carga, por vigência e pelos títulos aplicáveis. Compor o DSR uma vez por semana e preservar o efeito da falta decidida, os minutos positivos já decididos, a elegibilidade no vínculo parcial e o furo pela autoridade existente. Folga trabalhada vai à partição canônica. O reflexo do ponto é indicador interno. `app/docs/PROMPTS.md:3170,3680` · `app/docs/LEIS.md:89,115,119,122` · `app/ponto/motor_calculo_v2.py:3004–3088,3768–3811` · `app/ponto/services/fechamento.py:447–465,1123–1138,1195–1218,1439–1451` · `app/folha/export.py:467–475`
7. **Exportada, inclusive fora da guarda.** A fatia exclui do apply, da relavra, da regeneração e da emissão toda tripla entregue pelo **K6**. Usar o juiz `competencia_entregue` antes de apurar para escrita e conferir sob `travar_entrega` antes de gravar ou emitir. A cópia, por si, **permite** recálculo genérico em exportada fora da guarda e a guarda lista **09/2026**. Portanto, **09, 10 e 11 ficam fora do lote desta obra**, e uma 12 já entregue também fica de fora. Preservar `FechamentoMensal`, `DiaPago`, o registro vigente, conteúdo e hash do TXT. Diferença eventualmente solicitada vai à Pauta DP com **entregue** e **devido em memória**. Chamar de pago exige prova, aqui [nao verificado]. `app/ponto/services/fechamento.py:39–53,720–783,1077–1104,1844–1846` · `app/ponto/portas/regen_exportada.py:264–279` · `app/folha/export.py:650–705` · `app/folha/models.py:75–102` · `app/docs/LEIS.md:127,160–161` · `app/docs/PROMPTS.md:3651,3733,3751`
8. **PA9 e PA10.** O TXT segue em horas. O DP troca **Horas mês para 210**, com data de 16/12/2026, antes de calcular dezembro no Domínio. O aval aceita o efeito do divisor 210 sobre a HE de 1–15/12. A jornada que começa em 20/12 pertence à 12, inclusive a cauda em 21/12. O saldo que só se conhece depois do dia 20 entra **uma vez** na folha seguinte, identificado como **origem dezembro**, sem TXT de reposição. `app/docs/PROMPTS.md:3751` · `app/docs/LEIS.md:77,119` · `app/folha/export.py:34–45,843–855`

**perguntas de lei: 0.** PA9 e PA10 têm aval literal. PA15 fecha em **0 min de dobra convencional** para a PR000251/2026, conforme a leitura de x_3 das cláusulas 10, p. 5, e 38, p. 17. A cláusula 25, pp. 11–12, é do SDF. A liquidação do primeiro DSR do horista pertence à folha. A quantidade de pessoas com lastro de posto, banco ou diferimento é evidência de cadastro [nao verificado]. `app/docs/BACKLOG.md:2010` · `app/docs/PROMPTS.md:3170,3680,3733,3751` · `app/docs/LEIS.md:598,608,618` · `app/folha/export.py:467–475`

## RED

Casos sintéticos. `E` é entrada e `S` é saída. As respostas são em minutos, salvo as contagens explícitas de repouso, furo e evento. Certificar pela regra e pelas portas reais. `CLAUDE.md:39–49` · `app/docs/LEIS.md:138,159`

| Caso | Cadastro e batidas | Resposta da regra |
|---|---|---|
| **Semana mista, 14–20/12** | Comercial 5×2, mesma escala, carga geral `2.640/1` em 14–15 e `2.520/2` em 16–20. Dias 14 e 15 `E08 S12 E13 S17:48`. Dias 16 a 18, `E08 S12 E13 S17:24`. Fim de semana de repouso. Todos os minutos admitidos, HE diária zero. | **2.568** de base, teto **17.880/7**, **96/7 de HE50 semanal uma vez**, atribuídos a 18/12 no silêncio do instrumento. **14** na apresentação inteira. Repetir com troca de vínculo em 16/12 e as mesmas condições para provar a composição entre fatias. `app/docs/PROMPTS.md:3651,3653,3680` · `app/ponto/services/fechamento.py:413–440` |
| **Semana só de 44 h** | Geral `2.640/1`, 7–13/12. Seis dias `E08 S12 E13 S16:20`, domingo de repouso, marcos cumpridos. | **2.640** admitidos, teto **2.640**, **0 HE**, **1 repouso**. `app/docs/PROMPTS.md:3651` · `app/ponto/motor_calculo_v2.py:3496–3515` |
| **Semana só de 42 h** | Fixture com `2.520/2` vigente nos sete dias de 14–20/12. Cinco dias `E08 S12 E13 S17:24`, sábado e domingo de repouso. | **2.520** admitidos, teto **2.520**, **0 HE**, **2 repousos**. A fixture desloca a vigência para provar a leitura do cadastro. `app/docs/PROMPTS.md:3651` · `x_1_cadastro.patch` (`app/core/regua_cct.py:299–310` no patch) |
| **Posto com regra própria** | Posto público documentado a `2.640`, com segundo repouso vigente na virada. Em 14–20/12, seis dias `E08 S12 E13 S16:20` e um repouso fruído. Controle PA3 no dia 16: posto A, limite `528`, `E08 S12:18`; posto B, limite `504`, `E13:18 S17:36`. | PA2: **2.640** admitidos, teto **2.640**, **0 HE de carga** e **1 repouso faltante**. PA3: **516** admitidos e **12 HE diária**. Enquadramento real [nao verificado]. `app/docs/PROMPTS.md:3653,3680` · `app/ponto/models.py:84–103` · `app/ponto/motor_calculo_v2.py:3028–3038,3714–3728` |
| **Dia sem cadastro de carga** | No misto, dia 16 sem linha de posto ou geral, com marcos conhecidos e `E08 S12 E13 S17:24`. | **504 trabalhados**, **504 previstos**, **0 HE diária** pela grade. Teto e residual semanal **indeterminados**. **0 min novos** liberados pelo componente pendente. `x_1_cadastro.patch` (`app/core/regua_cct.py:299–310` no patch) · `app/escala/utils.py:2391–2440` · `app/docs/LEIS.md:64,124` |
| **12×36** | Válida, marcos `E07 S12 E13 S20`. Três plantões nos marcos e um `S21` com a prorrogação admitida. Residual mensal zero neste controle. Para PA1, fixture de 30 dias a 42 h com projeção comprovada de 15 plantões de 720, oito plantões batidos nesses mesmos marcos em 15 dias de vínculo. | Primeiro controle: **2.940** computados, **60 HE diária**, **0 HE semanal autônoma**. PA1: **5.760** computados e **0 HE mensal** com piso comprovado. Sem a condição, referência **5.400** e **360 HE mensal**. `app/docs/PROMPTS.md:3653,3680` · `app/ponto/motor_calculo_v2.py:3250–3269` · `app/escala/utils.py:2391–2440` |
| **Partido** | Mesma vigência do misto, dois pares por dia conforme os marcos. Dias 14 e 15 `E06 S10 E14 S18:48`; 16 a 18 `E06 S10 E14 S18:24`. Fixture de régua semanal, sem feriado e com HE diária zero. | **2.568** admitidos, **96/7 HE50** no último trecho elegível de 18/12, uma vez. O vão entre pares conserva o tratamento da c56. `app/docs/PROMPTS.md:3651,3680` · `app/ponto/motor_calculo_v2.py:3302,3455–3459,3496–3526` |
| **Comercial com banco** | Grade pactuada de **2.568** e as batidas do misto, com `E08:09` em 14 e 15 e demais marcos cumpridos. Executar com título de grade, de teto proporcional e sem título comprovado. | **2.550** admitidos, **0 HE paga**. Banco de **−18** pelo título de grade ou **−30/7** pelo título de teto. Sem título, **0 débito novo**. `app/docs/PROMPTS.md:3653,3680` · `app/core/regua_cct.py:72–79` · `app/ponto/motor_calculo_v2.py:3738–3762` |
| **Admissão no meio da semana** | Horista admitido sábado 19/12, `E08 S12`. Domingo é repouso e vem sem batidas. | **240** trabalhados, **1 repouso elegível**, **0 min** de falta, desconto ou HE semanal, **0 evento DSR** no TXT. `app/docs/PROMPTS.md:3170,3680` · `app/escala/alimentacao.py:281–298` · `app/folha/export.py:467–475` |
| **Desligamento no meio da semana** | Fim do vínculo na quarta, 16/12. Grade `E08 S12` dias 14–16. Batidas iguais à grade em 14–15 e `E08 S13` em 16, com 60 admitidos. Célula antiga em 17, sem batidas. | **780** trabalhados até 16/12, **60 HE diária**, **0 HE semanal adicional**. Em 17, **0 min exigíveis** e **0 min** de falta. `app/docs/PROMPTS.md:3551,3680` · `app/escala/alimentacao.py:281–298` · `app/ponto/services/fechamento.py:278–284,553–566` |
| **Semana com folga trabalhada** | Semana sintética a 42 h com **2.520** em dias normais, escala certa. Repouso não compensado, `E08 S12 E13 S17`, com 60 dos minutos também candidatos à HE diária. | **480 em dobro** pela rubrica de folga trabalhada do caso, **0 dos 60 repetidos**, **0 HE semanal** por essa folga. Controle de DSR: **60 HE autônoma**, cinco dias trabalhados e dois repousos dão **24** de reflexo interno e **0 evento DSR** no TXT. `app/docs/PROMPTS.md:3170,3680` · `app/ponto/calculador/regras.py:398–431` · `app/ponto/motor_calculo_v2.py:3793–3808` · `app/folha/export.py:453–475` |
| **Ausência abonada** | Controle PA14 de regime especial, 30 dias a 42 h, gala/nojo aprovado com zero batidas no dia. Pares fechados dos demais dias somam **10.560**, com HE diária zero. Controle PA13: 16/12 sem batidas, falta decidida de **528** com previsto de **504**. | PA14: referência **10.440**, **120 HE mensal**, **0 trabalho fictício** no abono. PA13: **528** lavrados e **1 dia** de falta na 8792 quando mapeada, datado de 16/12. `app/docs/PROMPTS.md:3680` · `app/ponto/services/efeito_ausencia.py:10–30` · `app/ponto/services/fechamento.py:1123–1138` · `app/folha/export.py:125–143,169–185,851–855` |
| **Batida incompleta** | Dia 16 previsto de **504**, sem ausência decidida, só `E08`, sem par fechado, após o juiz confirmar o encerramento do dia. | **504 previstos**, **0 trabalhados**, **0 HE nova**, **0 falta decidida ou desconto** e **1 furo** publicado. `app/docs/LEIS.md:89,122` · `app/ponto/motor_calculo_v2.py:2985–2997` · `app/ponto/services/fechamento.py:447–465,1439–1451` |
| **Corte e exportada** | Plantão sem pausa neste controle, `20/12 E19 → 21/12 S07`. Em outro caso, tripla já entregue pelo K6 com **0 HE** no TXT e batidas do misto. Repetir para 09, 10 e 11 entregues. | Plantão: **720 na 12**, **0 repetidos na 01**. Entregue: **0 min alterados no gravado**, **0 relavras**, **0 TXT novo**, mesmo conteúdo e hash. Para o controle de 12 entregue, Pauta DP de **0 entregue**, **96/7 devidos** em memória, **+14** na apresentação inteira. `app/docs/PROMPTS.md:3651,3733,3751` · `app/docs/LEIS.md:119,127` · `app/folha/export.py:668–705` |

## LIMITES

O apply alcança só a **12/2026 ainda aberta**, pela janela da empresa. Usar os juízes existentes de vínculo, grade, pausa, admissão, ausência e dia da jornada. Preservar L-031/L-032, tolerância eficaz, tratamento do SDF e valoração no Domínio. PA2, PA3, PA7 e PA12 entram onde o lastro da 12 provar incidência. Falta de lastro fica explícita, sem declarar universo zero nem presumir exceção. `app/docs/PROMPTS.md:3651,3680,3733,3751` · `app/docs/LEIS.md:64,77,79–82,117,119,124` · `app/escala/alimentacao.py:240–298`

**Depois de 20/12:**

- **A partir de 21/12/2026, na primeira apuração da 01/2027:** processar fatos de jornadas iniciadas em 21/12 ou depois e o saldo de dezembro que só então ficar determinável. Para o controle de dezembro civil com **12.000 min** computados, o teto geral é **79.920/7 min** e o saldo é **4.080/7 min**. Levar uma vez para a 01, com origem dezembro, e conferir a emissão única até o fechamento de **20/01/2027**, para corte 21. Este saldo civil depende dos fatos posteriores ao corte. `app/docs/PROMPTS.md:3751` · `app/ponto/janelas.py:22–33,66–69`
- **Em 24/12/2026, no início do plantão do controle PA15:** passa a fazer falta o RED de Natal na comp 01. PR000251/2026 e `24 E19 S21 E22 → 25 S07` dão **660 líquidos na jornada de 24/12**, **0 de dobra** e **420 de base noturna**. `app/docs/LEIS.md:119,598,608,618` · `app/docs/BACKLOG.md:2010` · `app/ponto/janelas.py:22–33` · `app/folha/export.py:453–461`
- **Em 16/12/2027:** passa a fazer falta a certificação da fase de **2.400 min**. A vigência já vem em x_1. A janela da 12/2026 exige as fases de **2.640** e **2.520 min**. `x_1_cadastro.patch` (mensagem do commit `0f3397aab25442ce59bf35dd87713fd1a49eabac`) · `app/docs/PROMPTS.md:3651`

## ENTREGA

**Medida na sombra antes do pouso.** Para cada `colNN` do `universo_da_competencia(12, 2026)` com fechamento já apurado, comparar no mesmo retrato **gravado**, **recalculado c56** e **recalculado com x_1 + cálculo**, pela porta real com `somente_leitura=True` e `lavrar_dias_pagos=False`. Registrar empresa, dia ou semana de origem, rubrica, os três valores em minutos, `novo − c56` como efeito da obra e `novo − gravado` como efeito de aplicar. Por linha, registrar causa e fonte, por exemplo teto misto, residual mensal, repouso, título de banco ou lacuna cadastral. Testar o TXT em memória pela classificação e pelo mapa de rubricas. Publicar cobertura das batidas, pessoas que sobem e descem, retidos, minutos por rubrica e divergências com dono. `app/ponto/services/fechamento.py:505–566,720,1187–1218,1347–1362` · `app/ponto/services/diff_frota.py:45–49,84–88,101–115` · `app/folha/export.py:825–855` · `CLAUDE.md:39–49`

**O que pode mudar:** HE semanal ou mensal por faixa e percentual, HE que aparece no espelho e na lavra, saldo de banco com título e indicador interno de DSR. O mesmo controle misto mostra **+96/7 min de HE50**, ou **0,23 h** no TXT se a pesso

[truncado em 20000 de 22605 caracteres]

## 17/12 18:13 · sessao 685d07750723 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suite, depois opus verificar | onde: app/pautas/tests/test_pauta_pago_x_devido_exportada.py:211

A Pauta ganha uma filha antes das rubricas quando o previsto pago é positivo e o previsto devido é zero. A filha usa o realizado e a contagem de dias do mesmo cálculo. O dry, a escrita, a reversão e a comparação com a Pauta existente usam a lista completa. Atualizei o aviso de divergência para mencionar as filhas, pois uma Pauta antiga pode ter os mesmos números e só diferir no texto. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:169)

Na execução em memória, a base falhou por falta da filha em **a** e **d** e por falta da frase em **b**. A cura passou nos quatro casos, e `git apply --check` aceitou os quatro mutantes. A execução dos testes por `call_command` e da suíte fica **[nao verificado]**. O Python da cópia falhou ao importar `django.core` e a configuração da suíte usa PostgreSQL. [Testes](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:211) · [Configuração da suíte](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/config/settings_test.py:4) [nao verificado]

### Diff da entrega

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -166,8 +166,21 @@ class Command(BaseCommand):
             ancora = '%s:%04d-%02d' % (c.empresa_id, ano, mes)
             chave = _chave(c, mes, ano)
             cab = _cabeca(c, mes, ano, len(ln['campos']))
-            itens = _ps.itens_pago_x_devido(ln['pago'], ln['devido'], campos=ln['campos'])
-            filhas = _ps.partir_em_pautas(itens, prefixo='%s > ' % chave)
+            pago, devido = ln['pago'], ln['devido']
+            prefixo = '%s > ' % chave
+            itens = _ps.itens_pago_x_devido(pago, devido, campos=ln['campos'])
+            filhas = _ps.partir_em_pautas(itens, prefixo=prefixo)
+            if devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
+                realizados = devido.get('minutos_realizados')
+                texto_realizado = ('sem resposta para minutos realizados' if realizados is None
+                                   else f'{realizados} minutos realizados')
+                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
+                        f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
+                        'Os dois valores seguem para conciliacao com o Dominio.')
+                dias = devido.get('dias_previstos') or 0
+                if dias > 0:
+                    nota += f' {dias} dia(s) consta(m) como previsto(s), com 0 minutos.'
+                filhas = _ps.partir_em_pautas([nota], prefixo=prefixo) + filhas
             self.stdout.write('col%s: %d campo(s) diferem, %d filha(s)' % (pk, len(ln['campos']), len(filhas)))
             self.stdout.write('  CABECA: %s' % cab)
             for f in filhas:
@@ -237,7 +250,7 @@ class Command(BaseCommand):
                                                     texto__startswith=chave + ' ').first()
 
     def _diz_existente(self, ja, filhas, chave):
-        """A pauta do fato ja existe: nao se escreve outra -- mas, se os numeros de HOJE nao sao os dela, DIZ. -> 0|1
+        """A pauta do fato ja existe. Avisa quando as filhas de hoje diferem das gravadas. -> 0|1
 
         As filhas sao as respostas da cabeca COM o prefixo da chave (a resposta do DP no mesmo fio nao entra).
         """
@@ -246,7 +259,7 @@ class Command(BaseCommand):
         diverge = velhas != list(filhas)
         self.stdout.write('  pauta #%s ja existe (%s; idempotente)%s' % (
             ja.pk, 'feita' if ja.feito_em else 'viva',
-            ' -- ATENCAO: os numeros de HOJE diferem dos dela; --reverter e escrever de novo e ato do DP'
+            ' -- ATENCAO: as filhas de HOJE diferem das gravadas; --reverter e escrever de novo e ato do DP'
             if diverge else ''))
         return 1 if diverge else 0
 
diff --git a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
--- a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
+++ b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
@@ -208,6 +208,114 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         cabeca = pautas.get(pai__isnull=True)
         self.assertTrue(pautas.filter(pai=cabeca, texto__contains='minutos_previstos: pago 60 -> devido 0').exists())
 
+    def test_RED_o_zero_da_janela_em_folga_vai_antes_dos_numeros_no_dry_e_na_escrita(self):
+        from escala.models import CelulaDia
+        from folha.export import grade_do_fechamento, janela_competencia
+        from ponto.models import FechamentoMensal
+        from ponto.services.fechamento import recalcular_fechamento_mes
+
+        ini, fim = janela_competencia(self.emp, 9, 2026)
+        dia = datetime.date(2026, 9, 5)
+        CelulaDia.objects.bulk_create([
+            CelulaDia(colaborador=self.muda, data=ini + datetime.timedelta(days=i), trabalha=False)
+            for i in range((fim - ini).days + 1)
+        ])
+        trabalho = {'tipo_dia': 'trabalho', 'minutos_previstos': 60, 'minutos_realizados': 60}
+        celula = CelulaDia.objects.filter(colaborador=self.muda, data=dia)
+        celula.update(trabalha=True, ata=trabalho)
+        recalcular_fechamento_mes(9, 2026, colaborador_ids=[self.muda.pk], propagar_falha=True)
+        mensal = FechamentoMensal.objects.get(colaborador=self.muda, mes=9, ano=2026)
+        self.assertEqual(mensal.minutos_previstos, 60)
+        self._exporta(self.emp, mes=9)
+        celula.update(trabalha=False, ata=None)
+        grade = grade_do_fechamento(mensal)['dias']
+        self.assertEqual(len(grade), (fim - ini).days + 1)
+        self.assertEqual({d['tipo_dia'] for d in grade}, {'folga'})
+
+        # Os dois controles tambem tem diferenca, para exercitar a montagem das filhas.
+        CelulaDia.objects.create(colaborador=self.igual, data=dia, trabalha=True,
+                                 ata={**trabalho, 'minutos_previstos': 30, 'minutos_realizados': 0})
+        self._celula_de_folga(self.sem_fm, mes=9)
+        FechamentoMensal.objects.create(colaborador=self.igual, mes=9, ano=2026, minutos_previstos=60)
+        FechamentoMensal.objects.create(colaborador=self.sem_fm, mes=9, ano=2026, minutos_previstos=0,
+                                        horas_reflexo_dsr=123)
+
+        nota = ('09/2026 entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
+                '0 minutos previstos e 0 minutos realizados. A causa esta em conferencia. '
+                'Os dois valores seguem para conciliacao com o Dominio.')
+        ids = self._ids(self.muda, self.igual, self.sem_fm)
+        dry = self._roda('--colabs', ids, '--dry', mes=9)
+        self.assertEqual(dry.count(nota), 1)
+        self.assertFalse(self._pautas(mes=9).exists())
+        with tempfile.TemporaryDirectory() as tmp:
+            rev, escrita = self._escreve(tmp, colabs=ids, mes=9)
+            pautas = self._pautas(mes=9).order_by('pk')
+            filhas = list(pautas.filter(pai__isnull=False).values_list('texto', flat=True))
+            self.assertEqual(filhas[0], f'{MARCA} col{self.muda.pk} 2026-09 > {nota}')
+            self.assertIn('minutos_previstos: pago 60 -> devido 0', ' '.join(filhas[1:]))
+            self.assertIn('minutos_previstos: pago 60 -> devido 30', ' '.join(filhas[1:]))
+            self.assertIn('horas_reflexo_dsr: pago 123 -> devido 0', ' '.join(filhas[1:]))
+            self.assertEqual(sum('Gravado da folha preservado.' in f for f in filhas), 1)
+            for saida in (dry, escrita):
+                self.assertIn('sem_movimento=0 com_diferenca=3 sem_devido=0', saida)
+                self.assertEqual([l.removeprefix('  FILHA : ') for l in saida.splitlines()
+                                  if l.startswith('  FILHA : ')], filhas)
+            with open(rev, encoding='utf-8') as f:
+                self.assertEqual(json.load(f)['pautas'], list(pautas.values_list('pk', flat=True)))
+            self._roda('--reverter', rev)
+        self.assertFalse(self._pautas(mes=9).exists())
+
+    def test_RED_a_ausencia_prevista_com_zero_minutos_e_contada_na_filha(self):
+        from escala.models import CelulaDia
+        from ponto.models import FechamentoMensal
+
+        CelulaDia.objects.create(colaborador=self.muda, data=datetime.date(2026, 9, 5), trabalha=True,
+                                 ata={'tipo_dia': 'ausencia', 'minutos_previstos': 0})
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+
+        with tempfile.TemporaryDirectory() as tmp:
+            _rev, _saida = self._escreve(tmp, colabs=self._ids(self.muda), mes=9)
+        filha = self._pautas(mes=9).filter(pai__isnull=False).order_by('pk').first()
+        self.assertIn('1 dia(s) consta(m) como previsto(s), com 0 minutos.', filha.texto)
+
+    def test_RED_a_segunda_rodada_compara_a_filha_de_texto_com_a_pauta_gravada(self):
+        from pautas.services import cancelar
+        from ponto.models import FechamentoMensal
+        from ponto.services.fechamento import recalcular_fechamento_mes
+
+        self._celula_de_folga(self.muda, mes=9)
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+        ids = self._ids(self.muda)
+
+        def devido_sem_resposta_no_realizado(*args, **kwargs):
+            devido = recalcular_fechamento_mes(*args, **kwargs)
+            devido[self.muda.pk]['minutos_realizados'] = None
+            return devido
+
+        with tempfile.TemporaryDirectory() as tmp:
+            self._escreve(tmp, colabs=ids, mes=9)
+            pautas = self._pautas(mes=9).order_by('pk')
+            pks = list(pautas.values_list('pk', flat=True))
+            _rev, segunda = self._escreve(tmp, 'rev2.json', colabs=ids, mes=9)
+            self.assertIn('ja existe', segunda)
+            self.assertIn('ja_existia=1 ja_divergente=0 escritas=0', segunda)
+            self.assertEqual(list(pautas.values_list('pk', flat=True)), pks)
+
+            filha = pautas.filter(pai__isnull=False).first()
+            self.assertIn('Gravado da folha preservado.', filha.texto)
+            with mock.patch('ponto.services.fechamento.recalcular_fechamento_mes',
+                            side_effect=devido_sem_resposta_no_realizado):
+                dry = self._roda('--colabs', ids, '--dry', mes=9)
+            self.assertIn('0 minutos previstos e sem resposta para minutos realizados.', dry)
+            self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', dry)
+
+            cancelar(filha, filha.autor_user)
+            _rev, antiga = self._escreve(tmp, 'rev3.json', colabs=ids, mes=9)
+            self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', antiga)
+            self.assertEqual(list(pautas.values_list('pk', flat=True)), [pk for pk in pks if pk != filha.pk])
+
     def test_RED_a_pauta_leva_os_dois_numeros_pela_autoridade(self):
         with tempfile.TemporaryDirectory() as tmp:
             _rev, saida = self._escreve(tmp)
```

### Mutantes independentes sobre a cura

**1. Sem a filha.** Cai **a** pela falta da nota no dry, **b** pela falta da frase dos dias e **d** pela falta da nota gravada. [Asserções](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:248)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -180,7 +180,6 @@
                 dias = devido.get('dias_previstos') or 0
                 if dias > 0:
                     nota += f' {dias} dia(s) consta(m) como previsto(s), com 0 minutos.'
-                filhas = _ps.partir_em_pautas([nota], prefixo=prefixo) + filhas
             self.stdout.write('col%s: %d campo(s) diferem, %d filha(s)' % (pk, len(ln['campos']), len(filhas)))
             self.stdout.write('  CABECA: %s' % cab)
             for f in filhas:
```

**2. Filha sempre.** Cai **c** porque os controles com devido positivo ou pago zero também ganham a filha. [Asserção](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:258)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -170,7 +170,7 @@
             prefixo = '%s > ' % chave
             itens = _ps.itens_pago_x_devido(pago, devido, campos=ln['campos'])
             filhas = _ps.partir_em_pautas(itens, prefixo=prefixo)
-            if devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
+            if True:
                 realizados = devido.get('minutos_realizados')
                 texto_realizado = ('sem resposta para minutos realizados' if realizados is None
                                    else f'{realizados} minutos realizados')
```

**3. Sem a frase dos dias.** Cai **b** porque a filha perde a contagem de um dia previsto. [Asserção](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:280)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -177,9 +177,6 @@
                 nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
                         f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
                         'Os dois valores seguem para conciliacao com o Dominio.')
-                dias = devido.get('dias_previstos') or 0
-                if dias > 0:
-                    nota += f' {dias} dia(s) consta(m) como previsto(s), com 0 minutos.'
                 filhas = _ps.partir_em_pautas([nota], prefixo=prefixo) + filhas
             self.stdout.write('col%s: %d campo(s) diferem, %d filha(s)' % (pk, len(ln['campos']), len(filhas)))
             self.stdout.write('  CABECA: %s' % cab)
```

**4. Filha só no dry.** Cai **a** na comparação da primeira filha gravada. Também caem **b** e **d** pela falta do texto gravado. [Asserção](/home/ronald/wt-codex-pauta-09-terceiro-lado-180602/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:254)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -170,7 +170,7 @@
             prefixo = '%s > ' % chave
             itens = _ps.itens_pago_x_devido(pago, devido, campos=ln['campos'])
             filhas = _ps.partir_em_pautas(itens, prefixo=prefixo)
-            if devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
+            if dry and devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
                 realizados = devido.get('minutos_realizados')
                 texto_realizado = ('sem resposta para minutos realizados' if realizados is None
                                    else f'{realizados} minutos realizados')
```

## 17/12 18:12 · sessao 63023058cec6 · RECALCULO-APAGA-APROVACAO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: exigir uma linha mensal da competencia antes de lavrar DiaPago e comprovar os REDs na base | onde: app/ponto/services/fechamento.py:1386

### Bloqueios

1. **O recálculo pode confirmar a diária sem confirmar o mensal.** O `UPDATE` filtra só pela PK e descarta a contagem. Se a linha sumir depois do `get_or_create`, o código segue para a lavra do `DiaPago` e soma um processado. Se a mesma PK passar para outra competência, o `UPDATE` ainda casa e pode gravar as cifras do mês antigo nela, enquanto a diária usa `colab, mes, ano` do ato original. A aprovação individual também pode carimbar uma PK que mudou de competência. No caminho novo do recálculo, a escrita precisa conferir a PK e a chave da competência e exigir uma linha afetada antes da lavra. A aprovação já distingue ausência com `linha.get()` e segunda aprovação com `ValueError`, mas ainda precisa conferir a identidade que a view julgou. Há rotas de exclusão na árvore. Uma mudança efetiva de mês ou ano em produção fica [nao verificado]. `app/ponto/models.py:490` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1426` · `app/ponto/services/fechamento.py:1525` · `app/ponto/services/fechamento.py:1615` · `app/ponto/views.py:1504` · `bin/restore_o263_comp10.py:52`

2. **Falta a prova de C2–C4 na base, nas asserções pedidas.** O brief exige os três REDs na base. O x_9 relata 134 testes com `rc=0` na candidata e relata falhas nos casos esperados dos mutantes. Ele traz nomes e contagens, sem a execução identificada na base nem os tracebacks que mostram onde cada teste caiu. A prova estática aponta para a comparação final do carimbo em C2, do carimbo com observação em C3 e das cifras em C4. A execução nesses pontos na base fica [nao verificado]. `x_3_brief.md:25` · `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:5` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

### Conferência do código

- **Ordem dos commits sem TXT vigente, com a mesma linha.** O recálculo grava cifras, derivação e `atualizado_em`. A aprovação individual grava status, autor, instante e `atualizado_em`, com a condição de estado no próprio `UPDATE`. Lote e TXT só carimbam linhas ainda abertas, e só o lote fornece observação. A reabertura individual e a de vazios limpam os três campos do carimbo. A de período também escreve `atualizado_em`. Assim, a ordem dos commits pode mudar o carimbo final conforme o ato, enquanto cifras, derivação e observação ficam restritas aos seus escritores. `atualizado_em` é compartilhado. O TXT monta as rubricas a partir do lido e registra o arquivo por sua própria porta. `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1590` · `app/ponto/services/fechamento.py:1617` · `app/ponto/services/fechamento.py:1630` · `app/ponto/services/fechamento.py:1640` · `app/ponto/services/fechamento.py:1774` · `app/ponto/views.py:1386` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:237` · `app/folha/views.py:263`

- **Cobertura campo a campo.** A lista contém `horas_trabalhadas`, `horas_noturnas`, `horas_extras`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta` e `horas_intra_indenizada`. Também contém `turnos_abertos`, `inconsistencias`, `semanas_dsr_ok`, `semanas_dsr_perdido`, `horas_reflexo_dsr`, `saldo_banco_horas`, `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados`, `minutos_realizados`, `motivos_espelho`, `causa_espelho`, `previsto_em`, `derivado_em` e `atualizado_em`. São 28 campos de cálculo ou derivação e o carimbo de toque. A identidade, `criado_em`, status, autor, instante da aprovação e observação ficam fora da escrita. `app/ponto/models.py:411` · `app/ponto/models.py:417` · `app/ponto/models.py:437` · `app/ponto/models.py:459` · `app/ponto/models.py:476` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1415`

- **Criação e transação.** A linha nova nasce aberta, com a chave única, os defaults e `criado_em`. O mesmo `atomic` inclui sua atualização calculada e a lavra diária. Uma falha da lavra `motor` marca rollback do conjunto. A conclusão com o mensal completo depende de uma linha mensal efetivamente atualizada, conforme o bloqueio 1. `app/ponto/models.py:415` · `app/ponto/models.py:483` · `app/ponto/models.py:490` · `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1462`

- **Entregue e guarda.** Com a vigência estável, `_exportadas` usa K6 e preserva o ramo anterior da empresa entregue, inclusive com `pauta_dp_propria=True`, que suprime o aviso próprio do recálculo. Na 09 guardada, a entrega é checada antes da escrita e reconfirmada sob a trava da empresa quando a trava é adquirida ali. A saída precede o mensal e as diárias. Fora da guarda, o recálculo de uma exportada continua podendo relavrar o gravado pelo caminho anterior. C8 compara a linha mensal inteira e as diárias da 09. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:728` · `app/ponto/services/fechamento.py:1085` · `app/ponto/services/fechamento.py:1100` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/fechamento.py:1864` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:296`

- **Censo dos `save()` do mensal.** Na operação, ficam os integrais de recálculo aberto e aprovação individual no ramo entregue, e o parcial da reabertura. Os dois scripts de restauração gravam `VALOR` por `update_fields`, com rubricas e campos calculados do snapshot. Os `save()` diretos restantes encontrados são de testes. O `get_or_create` segue como entrada indireta de criação. `app/ponto/services/fechamento.py:1165` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1612` · `app/ponto/services/fechamento.py:1640` · `bin/restore_o263_comp10.py:50` · `bin/restore_relavratura_10_2026.py:81` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/ponto/tests/test_ferias_dia21.py:154` · `app/ponto/tests/test_disputa_sinaliza.py:115` · `app/ponto/tests/test_retrato_exportada.py:231` · `app/folha/tests/test_isento_cargo_export.py:67` · `app/folha/tests/test_isento_cargo_export.py:74` · `app/folha/tests/test_cadastro_zero_com_batida.py:157` · `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:436`

- **Contrato e efeitos do `save()`.** A view descarta o retorno e usa só o nome do colaborador da instância recebida. Os testes chamadores consultam o banco pelo marco ou por `refresh_from_db()`. A aprovação individual termina na resposta, e as trilhas de reabertura e TXT têm chamadas próprias. O `save()` do modelo checava a dupla aprovação e chamava `super().save()`, sem `full_clean()` próprio. Os dois `UPDATE`s repõem explicitamente `atualizado_em`, e a criação preserva `auto_now_add`. A busca estática não encontrou receptor de `pre_save` ou `post_save` do mensal nem histórico ligado a esse `save()`. Receptores ou gatilhos instalados no ambiente ficam [nao verificado]. `app/ponto/views.py:1477` · `app/ponto/views.py:1539` · `app/folha/views.py:223` · `app/ponto/tests/test_marco_da_competencia.py:41` · `app/folha/tests/test_porta_folha.py:63` · `app/ponto/models.py:483` · `app/ponto/models.py:497` · `app/ponto/apps.py:7` · `app/ponto/services/fechamento.py:1387` · `app/ponto/services/fechamento.py:1617`

### Fila

1. **Corridas já existentes no caminho entregue.** Os `save()` integrais preservados ainda podem devolver cifras, observação ou carimbo antigos. A trava do mensal no recálculo com aviso serializa aquela escrita, mas há caminho de Pauta própria sem essa trava. Fora da guarda, `_exportadas` é uma consulta anterior à escrita. Um TXT pode confirmar entre os dois pontos e o recálculo ainda publicar cifras sem entrar no caminho de Pauta da exportada. `x_1_diff.txt:5` · `app/ponto/services/fechamento.py:731` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/fechamento.py:1608` · `app/folha/views.py:263` · `app/chamados/services/passivo_validado.py:535`

2. **Decisões e contagens entre leitura e escrita.** Uma reabertura individual atrasada pode limpar um carimbo posterior se houve outra reabertura e nova aprovação no intervalo. O `save(update_fields=...)` restringe as colunas, mas não compara a aprovação que a view leu. Lote e TXT também calculam a contagem usada na resposta ou trilha antes do `UPDATE` condicionado. `app/ponto/views.py:1384` · `app/ponto/views.py:1465` · `app/ponto/services/fechamento.py:1640` · `app/folha/views.py:219`

3. **Dois recálculos serializam a publicação, com a apuração já em mãos.** Para a mesma linha válida, o `UPDATE` mensal vem antes da substituição da diária `motor`, e a trava da escrita fica até o commit. Duas passadas bem-sucedidas deixam o par mensal e diária `motor` da última escrita. A apuração começa antes desse ponto, então uma leitura mais antiga ainda pode publicar por último. O oráculo tem savepoint próprio e pode conservar a versão anterior em caso de falha. C1–C8 não intercalam dois recálculos reais. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1426` · `app/ponto/services/fechamento.py:1468` · `app/ponto/services/fechamento.py:1510` · `app/ponto/services/dia_pago.py:393` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:178`

4. **Limites da prova de concorrência e dos mutantes.** C2–C5 interceptam depois da leitura real, exigem dois PIDs PostgreSQL e liberam o atrasado após a resposta, a consulta de conferência e a checagem de autocommit do primeiro. C1, C6, C7 e C8 são controles de criação, volta, veto e guarda. O x_9 registra os grupos esperados de falhas para os mutantes. As barreiras têm 30 s, o lock 8 s e o SQL 20 s, mas `wait()` e o encerramento do executor não têm prazo global. Sob carga com `--parallel`, uma espera pode estourar ou um worker preso fora dessas proteções pode segurar a suíte. Execução com `--parallel` fica [nao verificado]. Omitir `previsto_em` é um mutante que pode passar em C1–C8, pois C4 fotografa o valor só depois do recálculo e cobra sua preservação pela aprovação. Omitir a checagem de zero linhas também passa pelas fixtures atuais. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:118` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:163` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:194` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:237` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:268` · `app/config/settings/ci.py:14` · `x_9_red.txt:2`

**Dublês da c2.** As asserções alteradas no x_5 mantêm os resultados esperados. A linha lida e a gravada ficam separadas. O dublê aplica só os campos recebidos, valida a PK e rejeita nomes fora do modelo. C11 passa a partir de um turno já gravado para cobrar a transição para zero, e C15N usa o valor anterior da própria competência. Feriado continua conferindo as cifras e a falha injetada, agora restaurando também a linha mensal em memória. O dublê sempre devolve `1` e não exige o conjunto completo de colunas. Portanto, detecta omissão dos campos observados pelos cenários, mas deixa passar omissões de campos que eles não conferem. `app/ponto/tests/test_razao_sobra_fechamento.py:17` · `app/ponto/tests/test_razao_sobra_fechamento.py:59` · `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:181` · `app/ponto/tests/test_feriado_um_juiz.py:255` · `app/ponto/tests/test_feriado_um_juiz.py:320` · `app/ponto/tests/test_feriado_um_juiz.py:518`

A revisão foi estática, em série e em leitura. Identidade Git do SHA na cópia sem metadados Git, incidência em produção e impacto em dinheiro entregue ficam [nao verificado].

## 17/12 18:11 · sessao 86076f942ae0 · MOTOR-LE-O-TURNO · censo · origem=Code

RESUMO: achado | proximo: provar os REDs pela porta real e fechar as guardas da 11 antes do pouso | onde: app/ponto/turnos.py:1453

## 1. Mapa do teto

O aval da fatia aplica a V6 a todos os pares válidos. O teto do dia vira C9, o corte de 26 h segue, e a cura fica fora do motor e das escritas da 11 entregue. A opção (c) antiga explica o formato atual da lista. A candidata da PAR encerrou sem pouso, então o ponto de partida é o C9 que existe nesta cópia. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:691`.

| Sítio | Decisão para o construtor |
|---|---|
| `_teto_da_jornada` e `_teto_s_da_jornada` | **Ficam** como fonte da medida. Com duas bordas distintas, o teto é a duração entre os marcos, com virada de dia, mais 14.400 s. Com borda ausente ou coincidente, a resposta identifica o envelope do chamador. Nos fechos, o valor do dia passa a servir ao aviso. `app/ponto/turnos.py:65`, `app/ponto/turnos.py:85`. |
| Fecho `E→S` em fluxo | **Muda.** O veto de duração passa a testar `> ENVELOPE_FECHO_SEGUNDOS` diretamente. Isso cobre também cadastro com mais de 22 h entre marcos, cujo previsto + 4 h pode superar 26 h. Igualdade a 26 h passa pela guarda de duração. Publicar o excesso só depois de aceitar a borda, pois o mesmo ramo ainda pode reconhecer pausa deslocada ou par degenerado. `app/ponto/turnos.py:1437`, `app/ponto/turnos.py:1453`, `app/ponto/turnos.py:1469`, `app/ponto/turnos.py:1493`. |
| L-084 dentro do fecho | **Sai como exceção ao corte do dia**, porque o corte do dia sai. **Fica** a distinção para o aviso e para Cadastro x Realidade. As duas pontas a mais de 3 h já afastam a régua do dia nesse ramo. Preservar o caso L-084 com par fechado, sem forçar casamento com marcos e com a classificação de cadastro pelo leitor vigente. `app/ponto/turnos.py:1446`, `app/escala/utils.py:2137`, `app/ponto/motor_calculo_v2.py:1807`, `app/docs/LEIS.md:118`. |
| O68b, `_fechar_aberto_com_saida_seguinte` | **Muda** a recusa por teto declarado e publica o aviso se fechar acima dele. **Ficam** o piso, a parada na próxima entrada, as condições da L-115 para a candidata posicional e o fallback de `cont_max_s` quando o dia carece de teto declarado. Toda aceitação continua sujeita às 26 h. Uma candidata que a ata chamou de `E` continua abrindo a própria jornada. `app/ponto/turnos.py:979`, `app/ponto/turnos.py:1044`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1078`. |
| O95, `_fechar_aberto_na_pausa_sem_volta` | **Muda** a recusa por teto declarado e publica o aviso se fechar acima dele. **Ficam** o piso, o fallback sem teto declarado e a prova de que a última `S` interna já tem batida posterior. O almoço ainda em curso segue aberto. O resultado também respeita 26 h. Os dois pós-passes rodam no final de `parear_turnos`. `app/ponto/turnos.py:1151`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1168`, `app/ponto/turnos.py:1507`. |
| `_cabe_na_jornada_da_vespera` e `_data_do_turno` | **Ficam.** Esse limite é um instante contado a partir do **marco de início da véspera**. Ele atribui dia a `S` órfã e a fragmento de madrugada. Trocar por 26 h aqui pode roubar uma jornada inteira do dia próprio, como documenta o col616. Cobrir a virada de vínculo na prova, pois o resultado dos segmentos é filtrado pelo `data_turno`. `app/ponto/turnos.py:236`, `app/ponto/turnos.py:262`, `app/ponto/turnos.py:298`, `app/ponto/turnos.py:1241`, `app/ponto/turnos.py:1958`. |
| `ENVELOPE_FECHO_SEGUNDOS` na pausa antecipada, absorção e separador | **Ficam.** A ocorrência em `1326` limita o instante da volta candidata. A absorção por marco tem `cont_max_s` próprio, com 14 h no pareador padrão. A V6 conserva os separadores de pausa por classe, Base 3 h, Partido 0, Plantão 8 h, e a precedência da ata. Retirar o corte em `1453` não corrige um caso já consumido como pausa antes dele. `app/ponto/turnos.py:1177`, `app/ponto/turnos.py:1186`, `app/ponto/turnos.py:1326`, `app/ponto/turnos.py:1356`, `app/ponto/motor_calculo_v2.py:826`, `app/ponto/motor_calculo_v2.py:3172`, `app/ponto/motor_calculo_v2.py:3806`, `app/docs/PROMPTS.md:2852`. |
| `_declara_separado_pelo_teto` e `pares_separados_pelo_teto` | **Sai** o contrato de carimbar separação. **Muda** a declaração para excesso no par aceito, nos três fechos. O leitor da lavra deve receber o par que sobreviveu ao resultado final, com dia, identidade das pontas, marcos e duração. Testar reuso de instâncias e cópias por vínculo para evitar aviso residual ou duplicado. Hoje o leitor exige entrada aberta e saída órfã e identifica a entrada por PK quando disponível. `app/ponto/turnos.py:172`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:202`, `app/ponto/turnos.py:1943`, `app/ponto/services/teto_na_lista.py:68`. |

O indicador `realizado_longo` já existe para espelho, grade, bordas e régua de defesa. **Fica** como indicador próprio. Ele compara o bruto com o `previsto_min` recebido, que pode vir líquido de pausa. O C9 deve levar o teto calculado pelos marcos do par. `app/ponto/turnos.py:714`, `app/ponto/turnos.py:751`, `app/ponto/services/espelho.py:847`, `app/escala/utils.py:2218`, `app/ponto/services/bordas_realizado.py:83`, `app/escala/regua_defesa.py:358`.

## 2. Chamadores, leitores e escritores

**Chamadores diretos de produção encontrados.** Dentro de `turnos.py`, `turnos_de_batidas`, `_turnos_do_colab_puro` por segmento e `_turno_aberto_puro` para presença/turno vivo. No motor, `turnos_via_autoridade` chama direto e `_turnos_do_juiz` chega por `turnos_de_batidas`. Os demais chamadores diretos são régua de defesa, semana do posto, meio período, fila por causa, órfã, diagnóstico de escala, triagem de batida pelo alias `_pt`, piso de intervalo, lastro e reconciliação de fantasmas. Os chamadores que só passam bordas de template ou trabalham sem mapa diário não recebem por isso um teto declarado. `app/ponto/turnos.py:1544`, `app/ponto/turnos.py:1958`, `app/ponto/turnos.py:2310`, `app/ponto/motor_calculo_v2.py:551`, `app/ponto/motor_calculo_v2.py:985`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/chamados/services/fila_por_causa.py:197`, `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:144`, `app/ponto/services/triagem_batida.py:178`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/ponto/management/commands/reconciliar_fantasmas.py:96`.

| Leitor ou escritor | O que consome ou grava |
|---|---|
| **C9, Cadastro x Realidade e vigia do fio** | O único consumidor direto de produção encontrado de `pares_separados_pelo_teto` é `teto_na_lista.medir`. O comando usado pelo cron grava `MetricaSnapshot`. `_teto_do_dia` lê o último retrato, monta a assinatura C9, e `lista` alimenta tela/PDF e `dias_na_lista` do vigia. Reusar esse fluxo para mostrar **par fechado, real, marcos, teto, excesso e dia**. A ação continua vindo do dono lavrado pelo juiz existente. O dono pode mudar quando o juiz deixa de ver o dia aberto. Ler snapshots antigos sem rotular par histórico separado como fechado. `app/ponto/services/teto_na_lista.py:47`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/teto_na_lista.py:111`, `app/config/crons.py:561`, `app/escala/services/cadastro_realidade.py:431`, `app/escala/services/cadastro_realidade.py:1022`, `app/escala/services/cadastro_realidade.py:1093`, `app/escala/views.py:535`, `app/chamados/services/vigia_fio.py:197`, `app/ponto/management/commands/e6_oraculo.py:100`. |
| **Motor** | O adaptador transforma `E/S` fechadas em período, com pausas, e `S` órfã em anomalia. O motor também lê o dia do juiz e pode substituir a geometria pela ata se ela provar as pontas reais e explicar as marcas. Provar o limite de 26 h pela porta real com ata alimentada também. O ramo que insere o período da ata tem critérios próprios. `app/ponto/adaptador_motor.py:62`, `app/ponto/adaptador_motor.py:79`, `app/ponto/motor_calculo_v2.py:678`, `app/ponto/motor_calculo_v2.py:717`, `app/ponto/motor_calculo_v2.py:736`, `app/ponto/motor_calculo_v2.py:2663`. |
| **Célula, ata e chamados** | A grade lê o dia, as bordas e o realizado do juiz. Recoloca ponta em célula vazia se a identidade, o marco mais próximo e a L-084 permitirem. O cartório consome a grade, grava lâmpadas, orfandade e minutos na ata pela porta da célula. Signals, cron e rejulgamentos passam por esse caminho. Lastro lê a lâmpada gravada, com recuo pelo turno. `app/escala/utils.py:2050`, `app/escala/utils.py:2097`, `app/escala/utils.py:2197`, `app/escala/utils.py:2202`, `app/ponto/services/cartorio.py:763`, `app/ponto/services/cartorio.py:1370`, `app/ponto/services/cartorio.py:2183`, `app/ponto/portas/celula.py:1615`, `app/ponto/signals.py:114`, `app/ponto/management/commands/processar_cartorio.py:68`, `app/ponto/services/lastro.py:317`. |
| **Telas e PDF** | Espelho lê o turno para realizado e data, a grade para marcos, o resultado do motor para apuração e `DiaPago` para o pago. O cartão/PDF lê a pendência do mesmo montador. A tela Gestão de HE usa retrato e estado da decisão, acrescidos da HE lavrada. Cadastro x Realidade lê o C9 existente. `app/ponto/services/espelho.py:462`, `app/ponto/services/espelho.py:630`, `app/ponto/services/espelho.py:696`, `app/ponto/services/espelho.py:810`, `app/ponto/services/espelho.py:836`, `app/relatorios/pdf_espelho.py:635`, `app/ponto/views.py:944`, `app/ponto/services/gestao_he.py:256`, `app/ponto/services/gestao_he.py:321`. |
| **Mensal, DiaPago e TXT** | `recalcular_fechamento_mes` apura por fatia, grava `FechamentoMensal` e chama a lavra de `DiaPago`. O diário agrega as rubricas do período no dia atribuído. O TXT lê o mensal gravado, os critérios de elegibilidade e os insumos da célula. A porta também mede HE pendente do espelho e pendência acima do limite conforme cadastro. C9 não é fonte de rubrica. `app/ponto/services/fechamento.py:966`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1426`, `app/ponto/services/dia_pago.py:109`, `app/ponto/services/dia_pago.py:204`, `app/folha/export.py:437`, `app/folha/export.py:876`, `app/folha/porta_export.py:190`, `app/folha/porta_export.py:720`, `app/folha/views.py:249`. |
| **Núcleo, vigias e pautas** | O núcleo grava `TurnoMaterializado` por recorte e pode emitir `EventoCelula` quando some a entrada aberta. Signals de batida e escala, materialização manual e detectores chegam a esse escritor. Reconciliador e alertas leem o materializado. Os vigias de paridade conferem motor × autoridade, turno × célula e vivo × materializado. A pauta de movimento exportado lê a diferença do mensal. Pautas dos discordantes leem o juízo do dia pelo E6, e as do esmeril leem sua própria lavra. `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:68`, `app/ponto/signals.py:30`, `app/ponto/signals.py:76`, `app/ponto/management/commands/materializar_turnos.py:48`, `app/ponto/management/commands/processar_alertas_turno.py:76`, `app/chamados/reconciliador.py:98`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/services/vigia_pareador_celula.py:99`, `app/ponto/management/commands/verificar_nucleo.py:29`, `app/ponto/services/fechamento.py:613`, `app/ponto/management/commands/pautas_discordantes.py:72`, `app/ponto/management/commands/pautas_do_esmeril.py:16`. |

## 3. Selos que mudam e controles que mordem

| Arquivo::teste | Asserção para a regra nova | [nao verificado]
|---|---|
| `test_h_portao_teto_do_dia.py::test_col879_par_de_21h27_nao_fecha` | O teto de 780 min deixa de rejeitar a candidata de 1.287 min. Separar a prova de geometria da prova do papel da `E 08:00`, que a fixture identifica como botão errado. Se o papel for aceito, o par fecha com C9. Se houver prova de outro papel, ela prevalece. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`. |
| `test_col129_par_separado_pelo_teto.py::test_A_col129_par_regular_e_declarado`, `::test_E_saida_esquecida_14_a_24h_entra`, `::test_F_par_entre_segmentos_se_reconhece_pelo_pk` | A e E passam a afirmar fecho e aviso com os mesmos valores de teto e duração. F passa a afirmar uma única publicação por identidade do par, sem depender de entrada aberta em outra instância. B/C/D/G/H/I e o par dentro do teto continuam negativos de C9. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:73`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:92`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:106`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:116`. |
| `test_o95_pausa_so_absorve_quem_voltou.py::test_MORDE_duracao_implausivel_nao_fecha` e `test_saida_pela_posicao_entre_turnos.py::test_condicao_5_candidata_fora_do_envelope_da_jornada` | Exercitar o pós-passe com a candidata acima do teto do dia e dentro de 26 h. Na O95, primeiro provar que a `S` chega como interna e tem fato posterior, pois a absorção pode barrar a fixture antes. Na L-115, se as demais condições se sustentam, fecha com aviso. Manter negativos de ata dizendo `E`, turno seguinte fechado, ausência de pausa fechada e duração acima de 26 h. `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:111`, `app/ponto/turnos.py:1356`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:177`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:260`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:286`. |
| `test_o68b_fecha_aberto_com_saida_seguinte.py::test_MORDE_duracao_IMPLAUSIVEL_nao_fecha` | As 39 h continuam recusadas, agora como controle de 26 h. Esse teste sozinho não distingue a regra antiga da nova. Exercitar também a pós-passagem com candidata válida entre os dois limites e manter o teste da entrada seguinte intocada. `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:112`, `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:133`, `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:141`. |
| `test_o280_bateria_da_lei.py::test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Inverter o pino para o par de 1.020 min e o aviso sobre 960 min. Retirar `expectedFailure` quando a nova asserção passar. A6, A6b e `::test_v3_A6_e_A6b_a_hora_acima_do_limite_legal_segue_DEVIDA` devem explicitar o cadastro de janela de HE usado para qualquer expectativa financeira. A7 mantém os dois lados de 26 h e B-O276 mantém 27 h recusadas com bordas coincidentes. `app/ponto/tests/test_o280_bateria_da_lei.py:2252`, `app/ponto/tests/test_o280_bateria_da_lei.py:2290`, `app/ponto/tests/test_o280_bateria_da_lei.py:2321`, `app/ponto/tests/test_o280_bateria_da_lei.py:2349`, `app/ponto/tests/test_o280_bateria_da_lei.py:2817`, `app/ponto/tests/test_o280_bateria_da_lei.py:3931`. |
| `test_col129_teto_vira_lista.py::test_MORDE_a_lavra_poe_o_par_separado_na_lista_e_so_ele`, `::test_contador_igual_ao_universo_da_lavra`, `::test_MORDE_corrigido_o_cadastro_pela_porta_o_par_sai_da_lista` | Lavrar e mostrar o excesso do par fechado, manter contador igual aos itens efetivamente lavrados e retirar a linha quando o cadastro corrigido elimina o excesso. Os testes de dono, janela, falha por colab, snapshot antigo e idempotência continuam cobrando as mesmas propriedades. O teste que hoje obtém `BATIDA` porque há turno aberto precisa de um furo real para preservar essa prova. `app/ponto/tests/test_col129_teto_vira_lista.py:71`, `app/ponto/tests/test_col129_teto_vira_lista.py:82`, `app/ponto/tests/test_col129_teto_vira_lista.py:98`, `app/ponto/tests/test_col129_teto_vira_lista.py:117`, `app/ponto/tests/test_col129_teto_vira_lista.py:139`, `app/ponto/tests/test_col129_teto_vira_lista.py:155`, `app/ponto/tests/test_col129_teto_vira_lista.py:209`, `app/ponto/tests/test_col129_teto_vira_lista.py:241`. |

Preservar os selos de dia da véspera, absorção, piso e realizado longo. O censo estrutural enumera os símbolos antigos e a lavra. Ajustar a enumeração se o símbolo mudar, conservando o mesmo número de portas do pareador e a detecção de teto duplicado. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:141`, `app/ponto/tests/test_teto_da_absorcao.py:67`, `app/ponto/tests/test_realizado_do_dia_autoridade.py:81`, `app/core/tests/test_medida_turno_do_par.py:159`, `app/core/tests/test_medida_turno_do_par.py:440`, `bin/tests/test_esmeril_turno_censo.sh:134`.

## 4. Competências 09 e 11 entregues

- **Gravado financeiro.** Batida, inclusive edição ou exclusão, entrega os dias julgados ao recálculo por evento. A célula e a decisão de HE também podem dispará-lo. O escritor resolve a competência do fato e chama `recalcular_fechamento_mes`. A 09/2026 entregue tem veto vigente, inclusive para lavra diária. A 11/2026 está fora do mapa. Para ela, a L-113 hoje permite atualizar o gravado, preservar a versão entregue do TXT e publicar diferença em Pauta DP. O veto de E4B em `lavrar_efeito_mensal_no_ato` cobre aquela porta. `app/ponto/registro_batida.py:254`, `app/ponto/registro_batida.py:430`, `app/ponto/portas/celula.py:1546`, `app/ponto/portas/he.py:250`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:719`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:1523`, `app/ponto/services/fechamento.py:2195`, `app/ponto/services/fechamento.py:2232`, `app/docs/LEIS.md:161`.
- **Menor cura financeira.** Aplicar o veto da 11 entregue na origem comum que escreve o mensal e `DiaPago`, pelo K6 e sob as travas já usadas. Cobrir evento, botão, frota e `somente_leitura=True` com `lavrar_dias_pagos=True`. O mapa existente é o ponto de extensão, mas uma simples entrada nele também muda leitores, inclusive o ramo de feriado do TXT. Provar esse efeito antes de adotar a extensão literal. Para a lista ao DP, derivar em memória com `calcular_devido=True`, preservando o lado gravado. O comando genérico de Pauta que usa só `somente_leitura=True` pode comparar o pago com ele mesmo na 09 guardada. `app/ponto/services/fechamento.py:650`, `app/ponto/services/fechamento.py:747`, `app/ponto/services/fechamento.py:769`, `app/ponto/services/fechamento.py:1085`, `app/folha/export.py:668`, `app/folha/export.py:1145`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`, `app/docs/BACKLOG.md:3344`.
- **Ata e projeções.** O veto de regeneração protege seu caminho. O cartório protege fora de vínculo em competência fechada e o caso `batida_sem_par` quando a marca anterior existe ou a ponta atual satisfaz a guarda. Uma ata comum com `missing` ou órfã, que passe a fechar e seja rejulgada, não está coberta por esses predicados em geral. O núcleo também pode regravar materializado e emitir evento sem consultar K6 naquele escritor. Para cumprir «11 intocada», aplicar o veto na origem da lavra da ata e, para o recorte protegido, antes do delete/rebuild e da emissão do núcleo. Provar que os dias vizinhos abertos continuam elegíveis no mesmo lote. O conteúdo efetivo das atas dos dez casos fica [nao verificado]. `app/ponto/portas/celula.py:244`, `app/ponto/services/cartorio.py:1287`, `app/ponto/services/cartorio.py:1400`, `app/ponto/services/cartorio.py:1651`, `app/ponto/services/cartorio.py:2183`, `app/ponto/nucleo.py:61`, `app/ponto/nucleo.py:90`.
- **Retratos e atos de HE.** O cron padrão pula a competência anterior entregue. O comando com mês/ano explícitos passa direto a `apurar_lote`, e a decisão manual pode gravar `DecisaoHE` antes do recálculo. O veto do mensal, sozinho, não bloqueia essas escritas. A certificação da 11 deve usar leitura em memória e provar que o caminho de publicação da fatia não relavra retrato, decisão, ata, mensal, DiaPago nem TXT protegidos. Reusar o teste do evento da 09 como molde para a 11. `app/ponto/services/he_pendente_lavrado.py:328`, `app/ponto/management/commands/lavrar_he_pendente.py:34`, `app/ponto/portas/he.py:214`, `app/ponto/portas/he.py:230`, `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192`, `x_1_aval.txt:1`.



[truncado em 20000 de 35549 caracteres]

_3929 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
