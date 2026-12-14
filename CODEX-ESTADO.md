# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 01:23** · publicado em **14/12/2026 01:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 01:23 · sessao 69087bcd8152 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: fixar o dono de cada par e provar os REDs pelas portas reais | onde: app/ponto/motor_calculo_v2.py:2934

**Placar:** 5 da obra (1, 2, 3, 4, 7) e 2 mecanismos já presentes na main (5, 6). O nº 1 inclui a herança legada, que a obra passou a usar também para agrupar a HE. A fila original segue com INTERVALO, sombra e projeção do realizado. A comparação abaixo é por leitura. Execução Django, mutantes e incidência em produção [nao verificado]. `CLAUDE.md:162–167` · `x_1_laudo.md:25` · `app/ponto/motor_calculo_v2.py:2934–2949,3140–3144`

**Porta comum.** O wizard e o admin aceitam base e ciclo `12x36` com marcos `19–23`, `20–00` ou `08–12`. Sem pausa declarada, cada desenho dá 240 no dia de trabalho. Vínculo, fase e célula vêm do cadastro. Batidas vêm de `bater/`, offline ou AEJ. O POST de recálculo e o espelho chegam à fábrica. A porta exige classe **exata** `Motor12x36ComEscala`, ciclo `12x36` e versão HE ≥ 6 da competência **empresarial**. Em 08–10 a porta fecha. `app/escala/views_wizard.py:19–51,108` · `app/escala/admin.py:20–27` · `app/escala/models.py:356–381,921–927` · `app/escala/utils.py:2391–2438` · `app/colaboradores/urls.py:13` · `app/ponto/urls.py:9–13,31` · `app/ponto/services/fechamento.py:981–1013` · `app/ponto/services/espelho.py:1165` · `app/ponto/motor_calculo_v2.py:899–905,4299–4300` · `app/ponto/services/cartorio.py:163–170,301–321`

1. **BLOQUEIA — dois pares de jornadas distintas.** O vão de 4 h supera o separador de 3 h. Se a ata declarar pausa e o juiz reconhecer uma jornada com 480 creditados, cabem **120/120**. Com duas jornadas de 240, são **0/0**, reflexo de HE **zero** e, na virada, **240 em cada competência**. O fechamento admite os dois pares nas duas cargas. A obra liga o grupo de HE à herança e condiciona a exceção à janela em processamento. Para os mesmos dois pares fechados, a main dá **0/0 e DSR de HE zero**, com **480/0** na virada pela herança legada. O laudo mede **480/240** na candidata. **Cura/RED:** transportar dia e identidade julgados até a admissão e agrupar pela jornada. Pela porta, cobrar os dois PKs de cada par, **240/240** na virada e **0/0/0** no meio, com pausa declarada como controle. Mutante: herdar pelo vão ou pela janela da chamada. **Motor sim**, tabela 2, linhas **52 e 56**. O teste anterior da virada usa primeiro par de 510 min, acima do teto legado de 480. `x_7_leis.txt:8,12` · `app/docs/LEIS.md:119,155` · `app/ponto/turnos.py:113–129,433` · `app/ponto/services/fechamento.py:418–446` · `app/ponto/motor_calculo_v2.py:2934–2975,3140–3144,3244–3258` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101–107` · `x_9_diff_producao.txt` (hunks `-2687`, `-2856`)

2. **BLOQUEIA — C9 pendente sem dobra e com janela desligada.** `20–05` supera `240+240=480`. Sem pausa, deve dar **T540, N420 de relógio, HE 0/0 e Gestão 300**. A aplicação CCT pode ficar desligada. A empresa entra em `lavrar_he_pendente --apply` e a Gestão lê a foto, inclusive com janela desligada. A obra publica ponta vazia porque a recuperação do marco exige dobra. A main, com DNA `20–00` governando o fecho, separa o par e dá **T0 desse par, Gestão 0**. **Cura/RED:** medir a ponta líquida pelo marco julgado de todo C9 pendente na publicação existente. Cobrar **540/420/0/0/300** pelo fechamento e pela Gestão. Mutante: recolocar o predicado de dobra. **Motor sim**, tabela 2, linhas **51 e 53**. `x_7_leis.txt:8` · `app/docs/PROMPTS.md:3668` · `app/ponto/turnos.py:1494–1523` · `app/ponto/motor_calculo_v2.py:2142–2176` · `app/ponto/management/commands/lavrar_he_pendente.py:27–41` · `app/ponto/services/he_pendente_lavrado.py:99–115` · `app/config/crons.py:1691` · `x_9_diff_producao.txt` (hunk `-1991`)

3. **BLOQUEIA — folga comum, escala certa e janela vigente.** `08–12` em folga com previsto **0** deve dar **T0 e Gestão 240** antes do sim, e **240 de folga trabalhada e Gestão 0** após. Fase ou edição da célula produz a folga, com janela ativa e `janela_he_desde` vigente. A main dá **0/240 → 240/0**. A obra deixa 240 na partição depois de zerar o crédito e o espelho prefere suas pontas vazias à publicação legada. **Cura/RED:** no ponto autorizado que consome o bloqueio do dia, mover a medida para recorte e publicar a ponta de dia inteiro, com marco nulo. Cobrar partição, lavra e Gestão antes e depois do sim. Mutante: conservar base e pontas antigas após o bloqueio. **Motor sim**, tabela 2, linha **51**, âncora **2742–2745**, mais o leitor em `janela_he.py`. `app/docs/LEIS.md:117` · `app/colaboradores/admin.py:8–18` · `app/ponto/portas/celula.py:711–728` · `app/ponto/motor_calculo_v2.py:1730–1809,3009–3014` · `app/ponto/services/espelho.py:729–758` · `x_9_diff_producao.txt` (hunks `-2739`, espelho `-725`)

4. **BLOQUEIA — C9 retido em folga incerta, no feriado com dobra.** Devem sair **540 em trabalhadas e HE 0/0**. Em escala certa, a rubrica de origem pode ser folga trabalhada. O comando `termometro_regua --avaliar` pode lavrar `LIMBO` quando falta fase na amostra, mesmo com uma célula de folga. A dobra exige feriado no dia julgado, regime CCT, aplicação vigente, cláusula `feriado_12x36_em_dobra` e switch global ligado. A folga normal vem com DNA sem marcos. Nessa figura, a main aceita o par sob o envelope legado e manda **540 a trabalhadas** pelo ramo sem escala certa. A obra repõe marcos para julgar C9 e o promove a folga-feriado, onde a HE retida vale zero e os 540 ficam só no detalhe diário. **Cura/RED:** `particionar_ft` deve manter o crédito comum do C9 retido com escala incerta. Cobrar **9 h trabalhadas e HE100 zero** no mensal e `DiaPago`, com sim como controle. Mutante: promover à dobra com `he_retida_c9=True`. **Motor não**, tabela 2 sem intervenção. `app/docs/PROMPTS.md:3668` · `app/escala/regua_defesa.py:139–148,763–767` · `app/escala/management/commands/termometro_regua.py:37–47` · `app/ponto/management/commands/gerar_celulas.py:73–108` · `app/core/regua_cct.py:443–484` · `app/ponto/turnos.py:1258–1264,1494–1523` · `app/ponto/calculador/regras.py:371–377,424–436` · `app/ponto/services/fechamento.py:1265–1289` · `app/ponto/services/dia_pago.py:265–286` · `x_9_diff_producao.txt` (hunk `regras.py -422`)

5. **BLOQUEIA — previsto sem resposta.** A leitura válida de **240** com `08–13`, sem recorte nem pausa cadastrada, dá **HE50 60**. Falha do leitor exige **zero escritas financeiras** e aviso ao DP com motivo, batidas e escala. O POST chega ao leitor real e o admin permite `minutos_jornada=240` como valor de reserva. A exceção vira `None` e o fallback legado dá **60/0** tanto na main quanto na candidata. O veto novo só consome falha da foto de decisões. **Cura/RED:** transportar o `None` do previsto já consultado por fatia, vetar antes dos escritores e usar a Pauta existente. Cobrar mensal e diária idênticos aos gravados, um aviso, outro colaborador gravado e **60/0** no controle sadio. Mutante: deixar o fallback liberar a escrita. **Motor dispensável**, lendo o estado já memoizado na passagem. A tabela 2, linha **63**, põe contenção e Pauta fora do motor. Falha efetiva em produção [nao verificado]. `x_7_leis.txt:1` · `app/escala/admin.py:20–27` · `app/ponto/motor_calculo_v2.py:977,1523–1568,2178–2195,3483–3508` · `app/ponto/services/fechamento.py:441–456,1018–1026` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–91`

6. **BLOQUEIA — acervo no pouso.** O aval exige **zero escritas** nos quatro gravados, inclusive na **08 exportada** e na **10 paga sem exportação**. A main já permitia recálculo fora da guarda e `update_or_create` do retrato. A candidata adiciona veto condicionado à fatia elegível, que é impossível nessas competências. Há produtor pelo POST e por `lavrar_retrato_folha --apply`. A L-113 rege fato novo fora do pouso. **Cura/RED:** aplicar nos escritores do pouso o mesmo `exportada ou paga`, sob a trava da entrega, antes da primeira escrita. Cobrar **0 escritas** em mensal, `DiaPago` diário e ajuste, ata e retrato na matriz 08–12. Mutantes: exigir fatia elegível ou trocar `ou` por `e`. **Motor não**, tabela 2, linha **63**. Regravação efetiva [nao verificado]. `x_5_aval.txt:3` · `x_3_gabarito_e_limites_do_motor.md:90` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–53,791,1014–1017,1912–1955` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75–89`

7. **BLOQUEIA — escopo literal.** A obra introduziu os estados no caminho do POST. O achado é de autorização, sem gabarito financeiro próprio. Na main, **2640** inicializa `_prev_fim` e `_prev_par`; restaurar a linha. **2641** fica intacta; retirar a inicialização inserida depois dela. **2642** fica intacta. Inicializar `_prev_identidade` e `jornada_anterior` junto ao estado do laço em **2660–2667**. **2692** fica intacta; retirar a atualização inserida antes de **2693**, que também fica intacta. Atualizar os dois estados em **2707**, junto à saída julgada. O consumo permanece em **2678–2691**. Nenhum leitor intervém entre a posição atual e a proposta. **Motor sim**, tabela 2, linha **52**. **RED:** verificar coordenadas contra a base e exigir paridade da candidata antes/depois do transporte, inclusive a6 **240/240**. Mutante: recolocar qualquer inserção nas âncoras vedadas. `CLAUDE.md:31–32,162–167` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2871–2874,2891–2894,2916–2966` · `x_9_diff_producao.txt` (hunks `-2633`, `-2657`, `-2678`, `-2687`, `-2704`)

**Invariante da virada.** Depois do juiz e da confirmação de troca, admitir cada identidade `(PK entrada, PK saída)` uma vez, na fatia dona do **dia julgado**, antes de publicar rubricas. A admissão é o ponto único em `calcular_mes`; composição e O85 consomem as identidades já julgadas. O contexto serve ao pareamento. Teste de propriedade pela porta: variar corte, vão, ordem, vínculo e cauda até 26 h. O multiconjunto de `(identidade, dia, competência)` das janelas adjacentes deve ser igual ao do mesmo lote julgado em conjunto, com multiplicidade **1**. Matar tanto a duplicação quanto a perda. Na 10, o contrafactual legado pode continuar mostrando 480. Alterar esse histórico exigiria resolver a paridade com o aval. `app/docs/LEIS.md:119,155` · `app/ponto/motor_calculo_v2.py:2934–2975` · `app/ponto/services/fechamento.py:441–470,1050–1112` · `x_5_aval.txt:2–3` · `x_3_gabarito_e_limites_do_motor.md:52`

**Censo em leitura.** Empresas visíveis, universo mensal do fechamento, 08–12/2026. Conta exposição do acervo e candidatos aos quatro vetores no cadastro direto `12x36/12x36`, com batidas em minuto local. A contagem de falhas do previsto mede a consulta atual. Incidência julgada, falhas passadas e gravações efetivas continuam [nao verificado]. O nº 7 se decide pelo diff. Um zero no censo limita a incidência do vetor e mantém o RED obrigatório quando há produtor. `app/colaboradores/queries.py:78–87` · `app/ponto/services/fechamento.py:549–604,1912–1955` · `app/ponto/turnos.py:3071–3103` · `CLAUDE.md:162–167`

```python
# Django shell. PostgreSQL. Saída por PK de empresa, competência e contagens.
from collections import Counter, defaultdict
from datetime import timedelta

from django.db import connection, transaction
from django.utils.timezone import localtime

from colaboradores.queries import empresas_visiveis
from core.feriados import feriados_do_colab
from core.models import ParametroSistema
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo_por_colab, vinculo_do_dia
from escala.services.escala_certa import escala_certa_no_dia
from escala.utils import minutos_previstos_do_dia
from folha.models import RetratoFolha
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE
from ponto.services.cartorio import versao_he_por_jornada, versao_para
from ponto.services.fechamento import GUARDA_COMPETENCIA, marcos_da_competencia, universo_da_competencia
from ponto.turnos import batidas_apuraveis

ano, dia = 2026, timedelta(days=1)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    switch = ParametroSistema.objects.filter(chave="regua_cct_ativa", empresa__isnull=True).first()
    cct = bool(switch and switch.valor.strip() == "1")
    for emp in empresas_visiveis():
        for mes in range(8, 13):
            marco = marcos_da_competencia(emp.pk, mes, ano)
            nova = versao_he_por_jornada(versao_para((ano, mes), emp, assunto="he"))
            colabs = universo_da_competencia(mes, ano, emp.pk).select_related("empresa")
            acervo = marco["exportada"] or marco["paga"]
            n = Counter(exportada=int(marco["exportada"]),
                        paga_sem_txt=int(marco["paga"] and not marco["exportada"]),
                        retrato_acervo=RetratoFolha.objects.filter(
                            empresa=emp, mes=mes, ano=ano).count() if acervo else 0,
                        colabs_acervo_fora_guarda=colabs.count() if acervo and (
                            (mes, ano) not in GUARDA_COMPETENCIA or not marco["exportada"]) else 0)
            ini, fim = janela_fechamento(mes, ano, emp)
            if nova:
                lo, hi = limites_das_batidas_da_apuracao(ini, fim, he_por_jornada=True)
                for c in colabs.iterator():
                    marcas = defaultdict(set)
                    for b in batidas_apuraveis(c, lo, hi):
                        t = localtime(b.timestamp)
                        marcas[t.date()].add((b.tipo, t.hour, t.minute))
                    ids = [c.pk]
                    cels = celulas_do_periodo(ids, ini - dia, fim + dia)
                    ecs = escalas_do_periodo_por_colab(ids, ini - dia, fim + dia).get(c.pk, [])
                    autorizados = set(DecisaoHE.objects.vigentes().filter(
                        colaborador=c, estado=DecisaoHE.AUTORIZADO).values_list("data", flat=True))
                    feriados = feriados_do_colab(c, ini, fim)
                    cache = {}
                    for d, pontos in list(marcas.items()):
                        ec = vinculo_do_dia(c.pk, d, ecs, celulas=cels)
                        if not ec or not ini - dia <= d <= fim:
                            continue
                        te = ec.tipo_escala
                        if (te.tipo_base, te.tipo_ciclo) != ("12x36", "12x36"):
                            continue
                        if {("E", 19, 0), ("S", 23, 0)} <= pontos and {
                            ("E", 3, 0), ("S", 7, 0)
                        } <= marcas[d + dia] and te.marcos_do_dia(d)[:2] == (
                            __import__("datetime").time(19), __import__("datetime").time(23)
                        ) and vinculo_do_dia(c.pk, d + dia, ecs, celulas=cels) == ec:
                            n["1_virada" if d in (ini - dia, fim) else "1_meio"] += 1
                        if d < ini or d in autorizados:
                            continue
                        folga = ec.eh_dia_trabalho(d, celulas=cels) is False
                        janela = emp.janela_he_ativa and emp.janela_he_desde and d >= emp.janela_he_desde
                        if {("E", 20, 0)} <= pontos and ("S", 5, 0) in marcas[d + dia]:
                            a, b = te.marcos_do_dia(d)[:2]
                            if a and b and (a.hour, a.minute, b.hour, b.minute) == (20, 0, 0, 0):
                                dobra = cct and d in feriados and regua_para(
                                    c, max(ini, ec.data_inicio), "12x36").get("feriado_12x36_em_dobra")
                                n["2_candidato"] += int(not janela and not dobra)
                                n["4_candidato"] += int(bool(dobra and folga and
                                                            not escala_certa_no_dia(c.pk, d, cache)))
                        if folga and janela and {("E", 8, 0), ("S", 12, 0)} <= pontos:
                            n["3_candidato"] += int(escala_certa_no_dia(c.pk, d, cache))
                        if te.minutos_jornada == 240 and {("E", 8, 0), ("S", 13, 0)} <= pontos:
                            n["5_exposto"] += 1
                            try:
                                with transaction.atomic():
                                    previsto = minutos_previstos_do_dia(c, d, celulas=cels)
                                n["5_sem_resposta_agora"] += int(previsto is None)
                            except Exception:
                                n["5_sem_resposta_agora"] += 1
            for chave in ("1_virada", "1_meio", "2_candidato", "3_candidato", "4_candidato",
                          "5_exposto", "5_sem_resposta_agora"):
                n.setdefault(chave, 0)
            print(emp.pk, f"{ano}-{mes:02d}", dict(n))
```

**DECISÕES**

1. Fixar admissão por identidade e dia julgado, provar a virada por propriedade e realocar o transporte para as âncoras da tabela 2. `app/ponto/motor_calculo_v2.py:2861–2975`
2. Publicar a ponta do C9 sem dobra e a ponta de dia inteiro na folga bloqueada. `app/ponto/motor_calculo_v2.py:2142,3013` · `app/ponto/janela_he.py:203`
3. Preservar os 540 trabalhados do C9 retido em folga com escala incerta. `app/ponto/calculador/regras.py:424`
4. Vetar lavra com previsto sem resposta, pela Pauta existente, e vetar as quatro escritas do acervo no pouso. `app/ponto/services/fechamento.py:1014–1026` · `x_5_aval.txt:3`

**ARQUIVOS** — `app/ponto/motor_calculo_v2.py:2142,2861,3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:441,1014` · `app/ponto/services/dia_pago.py:444` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_acervo.py:159`

## 14/12 01:19 · sessao 85b364dc7440 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste pela porta real e a suíte PostgreSQL | onde: app/folha/tests/test_causas.py:543

A parcial passa pelo juiz antes de entrar em previstos, furos, CADASTRO, fase e evidência. A órfã e o realizado do dia excluído seguem nas leituras gerais. `causas.py` passou de 181 para 174 linhas. O diff ficou nos dois arquivos do brief. `app/folha/causas.py:39–90,139–174` · `app/folha/tests/test_causas.py:19–31`

- A parte em memória do caso pela porta produziu **5 previstos, 5 furos, `adesao_zero`**, com “nenhuma batida em 5 dia(s) previsto(s)”. A folga ao lado do dia comum apurado em zero preservou **1/0, `realizado_zero`**. O feriado sem trabalho preservou **1/1, `adesao_zero`**, sem CADASTRO. `app/folha/tests/test_causas.py:170–192,543–565`
- As frases de casada, órfã e realizado positivo delimitam os **dias com furo**. O selo noturno preserva os **240 minutos lavrados** e a evidência do realizado que impede a frase “sem batida”. `app/folha/causas.py:63–80,103–110` · `app/folha/tests/test_causas.py:370–432,567–613`
- A frase genérica de zero saiu das decisões sustentadas por régua, fase, CADASTRO ou órfã. No ramo sem furo, depois dessas decisões, o previsto sem ata dá `indeterminado` com a contagem sem apuração. A frase de zero ficou no ramo em que o zero decide e explicita o universo da janela. `app/folha/causas.py:125–162` · `app/folha/tests/test_causas.py:150–168,201–240`

**RED observado.** Em memória, passaram **43 testes**. Contra a base, houve **17 falhas de asserção e zero erros** por contagem, causa, recorte da evidência ou redação do zero. As **50.000 janelas sem parcial elegível** tiveram JSON idêntico à base, com o carimbo retirado da entrada de referência nos dias excluídos. Os **11 mutantes novos** falharam por asserção e os patches passaram em `git apply --check`. `trabalha=None` já passava na base e falhou no mutante que o trata como folga. `app/folha/causas.py:39–90,139–162` · `app/folha/tests/test_causas.py:162–240,370–459` · `app/folha/tests/test_causas_sem_previsao.py:34`

Os quatro mutantes de x_3, **C5a, C5b, C5c e C5d**, conservaram as âncoras e deram, respectivamente, **6, 1, 1 e 4** falhas de asserção em memória. A criação, a aprovação e a gravação reais do novo teste de porta, a suíte PostgreSQL e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. `app/folha/causas.py:63–83,125–129,163` · `app/folha/tests/test_causas.py:370–565`

**Sem pergunta ao juiz** — inclui folga e feriado como parciais previstas. `app/folha/tests/test_causas.py:170–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d)]
     prev = trabalho + parciais
```

**Folga liga o filtro** — deixa a parcial excluída ativar o filtro de sinais do dia comum. `app/folha/tests/test_causas.py:186–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -66,3 +66,4 @@
     com_realizado = casadas_trabalho = orfas_trabalho = pendentes_trabalho = 0
-    for d in furos if parciais else ():
+    tem_parcial = bool(ausencias) and any(ausencia_parcial_cobra_o_resto(d) for d in ausencias)
+    for d in furos if tem_parcial else ():
         celulas = d.get('celulas') or []
@@ -82,3 +83,3 @@
     n_furo = len(furos)
-    furos_para_causa = len(sem_batida if parciais else furos)
+    furos_para_causa = len(sem_batida if tem_parcial else furos)
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**Casada sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,3 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida casada.' % casadas_trabalho)
     if orfas_trabalho:
```

**Órfã sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,3 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida orfa.' % orfas_trabalho)
     if pendentes_trabalho:
```

**Realizado sem recorte no rótulo** — retira “com furo” da frase, inclusive no selo noturno. `app/folha/tests/test_causas.py:370–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,3 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        fatos.append('%d dia(s) com realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
     if casadas_trabalho:
```

**Casada conta dia sem furo** — soma a casada do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,4 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        completas = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % (casadas_trabalho + completas))
     if orfas_trabalho:
```

**Órfã conta dia sem furo** — soma a órfã do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,4 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        completas = sum(bool(d.get('orfas')) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % (orfas_trabalho + completas))
     if pendentes_trabalho:
```

**Realizado conta dia sem furo** — soma o comum completo com realizado positivo e mantém as demais condições da frase. `app/folha/tests/test_causas.py:415–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,8 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        completos = sum(
+            (d.get('minutos_realizados') or 0) > 0 and not _celulas_com_hora(d.get('celulas'))
+            and not d.get('orfas')
+            and not any(isinstance(c, dict) and c.get('pendente') for c in (d.get('celulas') or []))
+            for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % (com_realizado + completos))
     if casadas_trabalho:
```

**Zero antes da órfã** — antecipa o zero e encobre a batida sem marco. `app/folha/tests/test_causas.py:162–168,201–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -141,2 +141,7 @@
             return resultado(causa='indeterminado')
+        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
+        if parciais and not _real_min:
+            return resultado(causa='indeterminado', evidencia=(
+                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
+                % (n_prev, len(parciais))))
         if com_orfa and len(com_orfa) <= 2:
@@ -152,7 +157,2 @@
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
-        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
-        if parciais and not _real_min:
-            return resultado(causa='indeterminado', evidencia=(
-                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
-                % (n_prev, len(parciais))))
         if _prev_min and not _real_min:
```

**Zero com dia sem ata** — apaga a guarda que conta o previsto sem apuração lavrada. `app/folha/tests/test_causas.py:210–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -147,6 +147,2 @@
                              evidencia='batida sem marco em %d dia(s) sem veredito de escala' % len(com_orfa))
-        if parciais:
-            sem_ata = sum(not d[INSUMO_DIA_SEM_TRABALHO]['ata'] for d in prev)
-            if sem_ata:
-                return resultado(causa='indeterminado', evidencia='%d dia(s) previsto(s) sem apuracao lavrada' % sem_ata)
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
```

**Limbo vira folga** — exclui a parcial com `trabalha=None` e perde o previsto e a fase. `app/folha/tests/test_causas.py:194–199`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,4 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d) and d[INSUMO_DIA_SEM_TRABALHO]['trabalha'] is not None
+                    and not _dia_sem_trabalho_pelo_juiz(d)]
     prev = trabalho + parciais
```

## 14/12 01:17 · sessao dd816b5f0f23 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: continuar com os vetos do acervo, a leitura do devido e a prova do TXT | onde: app/ponto/services/fechamento.py:1014

**Decisão: continuar no recorte já avalizado.** O 7b julga cada achado pela porta real e pela entrega obrigatória. A base de comparação é `9dc391ff3`, pelo diff fornecido. A main viva, a suíte e as corridas em banco ficam [nao verificado]. `CLAUDE.md:24–25`, `CLAUDE.md:158–174`, `CLAUDE.md:204–216`, `app/docs/LEIS.md:159`, `x_05_aval_b_2005.txt:1`, `x_10_diff_portas_e_txt.txt:1`

1. **BLOQUEIA · Acervo.** O POST Recalcular pode trocar **123 h/9 h HE50 por 0/0** na 10 paga sem TXT. Cartório, cron do retrato e regerador também deixam passar o histórico. O risco da 10 é legado e fica igual. A obra melhora o veto na 11 elegível, mas o aval exige preservar os quatro gravados também antes da 11. O dado confirma col599 pago, sem prova de regravação. `app/ponto/views.py:1276`, `app/ponto/services/fechamento.py:39–51`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`, `app/ponto/services/cartorio.py:1306`, `app/folha/management/commands/lavrar_retrato_folha.py:81`, `app/folha/management/commands/regerar_txt_dominio.py:129`, `x_04_aval.txt:3`, `x_saida_casos.txt:144`
2. **FILA · TXT e mensal em estados diferentes.** O POST monta **200** do recálculo, carimba o mensal de **1,25 h** e o regerador monta **125** do gravado. A separação das fontes e o risco desse vetor ficam iguais à base. A obrigação desta fatia é provar transporte e veto. A coerência dos valores fica com **ESTRUTURA**, na fatia **TXT pela lavra** da PAR. A invalidação por mudança de insumo já está em `PORTA-EXPORT-FOTO-NAO-INVALIDA`. `app/folha/views.py:190–196`, `app/folha/views.py:224–240`, `app/folha/management/commands/regerar_txt_dominio.py:91`, `app/folha/porta_export.py:1501–1517`, `app/docs/BACKLOG.md:2505`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`
3. **BLOQUEIA · Consulta sem resposta.** Recalcular preserva **8 h HE100** e tenta avisar o DP, mas `pauta_pago_x_devido_exportada` usa a leitura que pode publicar **0 h** no novo C9. O aborto por devido ausente é legado. O zero desse ramo e a perda do aviso exigido bloqueiam. O número da base na mesma falha fica [nao verificado]. O terceiro lado da Pauta da 09 já saiu por aval. `app/ponto/services/fechamento.py:1014–1026`, `app/ponto/services/fechamento.py:1427`, `app/ponto/motor_calculo_v2.py:3372–3374`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `x_06_aval_pauta_09_b.txt:1`, `x_07_leis.txt:1`
4. **BLOQUEIA · Teto no carimbo.** O clique dispara o selo, que soma o comparador legado às falhas. A nova partição faz a conta acusar **30 > 0**; o contrato reserva essa conta ao diagnóstico nesta fatia. `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1542–1556`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`, `x_07_leis.txt:1`
5. **BLOQUEIA · Publicação do pagamento fora da trava.** O job do holerite pode marcar a 11 paga depois da última checagem e antes da escrita mensal. A janela é legada, mas passa a admitir valores novos da PAR. A aprovação individual já restringe a escrita aos campos de aprovação. Leitura pré-trava, lote e reabertura são saldo de **ESTRUTURA**, no `MAPA-TRAVAS`; o marco pago tem dono em `COMPETENCIA-PAGA-UM-JUIZ`. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1174`, `app/ponto/services/fechamento.py:1436–1448`, `app/ponto/services/fechamento.py:1657–1707`, `app/ponto/views.py:1503`, `app/docs/BACKLOG.md:2196`, `app/docs/BACKLOG.md:2524`, `x_04_aval.txt:3`
6. **BLOQUEIA · `NOVO` sem emissão.** `regerar_txt_dominio --aplicar` grava antes do registro. A escrita antecipada é legada, mas o segundo veto é novo. Na virada do dia, pode sobrar **1 `NOVO` e 0 registros**, quando são devidos **0 e 0**. O POST marca rollback. O teste troca a aprovação real por mock. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/porta_export.py:1461`, `app/folha/models.py:185–188`, `app/folha/views.py:280–285`, `app/folha/tests/test_porta_do_export.py:690–701`

**TXT em produção.** Um dia pode barrar **a emissão inteira da empresa na competência**. Desde 11/2026, basta um `Motor12x36ComEscala`, ciclo `12x36`, em `19h–07h`, com previsto de 720 min, janela de saída ativa, saída às `07h30` autorizada, sem pausa e com intra indenizável. Com intervalo declarado zero, a base legada da saída autorizada dá **750 − 720 = 30** e passa por esse teto. A partição nova dá **720 − 720 = 0** no teto e publica **30 min de HE50**. Também há veto novo por prova de HE ausente e por competência elegível já entregue ou paga. Nenhum TXT errado que a base recusava foi demonstrado como aceito pela obra. **125 e 200** com o mesmo verde expõem a brecha legada de valor. Frequência em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:899–905`, `app/ponto/motor_calculo_v2.py:2063–2070`, `app/ponto/motor_calculo_v2.py:2173–2193`, `app/folha/porta_export.py:355–370`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1495–1517`, `app/folha/views.py:190–240`

Segurar a obra prolonga a HE descontada por par e adia a correção de jornada e noturno. Para a 10 e para o par **200/125**, esperar sem corrigir suas origens deixa a exposição igual. Os vetos e os deltas novos justificam segurar este hash. `app/docs/CORTES.md:653–654`, `app/docs/BACKLOG.md:2432`, `CLAUDE.md:162–167`, `app/ponto/services/fechamento.py:1014`, `app/folha/views.py:190–240`

**Brief da volta · CENSO FECHADO**

```text
leitores:
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156
- app/folha/porta_export.py:374
- app/folha/porta_export.py:648
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1436
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:572
- app/ponto/services/dia_pago.py:722
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:266
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/holerite/management/commands/processar_lote_holerite.py:125
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:60
- app/ponto/services/fechamento.py:1657
- app/folha/views.py:267
- app/folha/models.py:178
- app/folha/management/commands/regerar_txt_dominio.py:109
```

**DECISÕES**

1. Vetar na origem, antes da primeira escrita, pelo marco entregue **ou** pago e com alcance histórico. **RED** — 10 paga sem TXT preserva **123 h/9 h HE50**, ata e retrato intactos, **0 novas emissões**. **Mutante** — exigir versão 6 para vetar. `x_04_aval.txt:3`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`
2. Propagar a consulta indisponível pelo fechamento à Pauta existente, com motivo, batidas e escala. Seguir o lote e devolver erro de publicação por colaborador. **RED** — C9 de **540 min**, **8 h HE100** preservadas, devido indisponível, **1 aviso DP**, segundo colaborador processado. **Mutante** — converter `None` em `{}`. `app/ponto/services/fechamento.py:1018–1026`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200–235`
3. Na medição elegível, deixar o teto como diagnóstico e exigir dia, base e estado com lastro, inclusive quando a coleção vier vazia. **RED** — **30 min HE50** liberam o TXT; o mesmo lote sem publicação exigida veta. **Mutante** — somar o teto elegível às falhas. `app/folha/porta_export.py:374–392`, `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`
4. Serializar a publicação do pagamento com o escritor financeiro pela trava da empresa. **RED** — se o pagamento comita primeiro, ficam **8 h HE100**, com **0 relavras**. **Mutante** — publicar só sob a trava do lote. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1141–1176`
5. Fechar o veto no registro e publicar `NOVO` de um apply só após commit. **RED** — recusa tardia, inclusive na virada, deixa **0 `NOVO`, 0 exportações, 0 aprovações e 0 trilhas novas**, usando aprovação real no POST. **Mutante** — publicar `NOVO` antes de registrar. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/models.py:185–198`, `app/folha/views.py:267–285`

**Motor:** nenhuma decisão precisa alterá-lo. A foto, a partição e as faixas já estão publicadas. **Contagem que mudaria a decisão: nenhuma.** O impacto de HE, noturno e banco em 11/12 continua devido antes do pouso e está [nao verificado]. `app/ponto/services/fechamento.py:483–489`, `app/ponto/motor_calculo_v2.py:2163–2195`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `x_04_aval.txt:4`

## 14/12 01:16 · sessao a07aeb453889 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir a dupla contagem na virada e rodar os REDs pelo fechamento | onde: app/ponto/motor_calculo_v2.py:2934

### BLOQUEIA

1. **Duas jornadas fundidas e 240 min repetidos na virada.** Mesmo vínculo, previsto 240, `19–23` e `03–07`. O juiz fecha duas jornadas, separadas por 4 h. No meio da competência, o motor publica **HE 120/120 e DSR 240 min**, devidos **0/0 e zero**. Em 20–21/10, a carga do fechamento entrega os dois pares às duas apurações. Em memória, a 10 publicou **480 min** e a 11 **240 min**. O segundo par deve entrar uma vez. O teste anterior usa um primeiro par que o teto legado separa e deixa essa duplicação escapar. `app/ponto/turnos.py:433` · `app/ponto/services/fechamento.py:418` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105`
2. **C9 sem dobra perde a ponta.** Escala `20–00`, batidas `20–05`, janela desligada. O fechamento entrega **540 trabalhados, 420 noturnos de relógio, HE 0/0**, mas publica **0 pendente**, devidos **300**. A Gestão omite o dia, então a decisão pela lista fica sem item. A recuperação pelo marco só roda em dobra. `app/ponto/services/fechamento.py:1011` · `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/services/he_pendente_lavrado.py:99` · `app/ponto/services/gestao_he.py:428`
3. **Folga com previsto zero perde a pendência.** Janela ativa, escala certa, `08–12`. O motor zera corretamente o crédito, publica **240 fora da janela** na lista legada e deixa **240 na partição**. O espelho prefere a partição com pontas vazias e entrega **0 à Gestão**, devidos **240**. Após `sim` inserido na foto, o motor credita **240** e a pendência é zero. `app/ponto/motor_calculo_v2.py:1791` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/services/espelho.py:729` · `app/ponto/services/espelho.py:754`
4. **C9 em folga com escala incerta perde o trabalhado na lavra.** `20–05`, CCT com dobra, célula de folga e vínculo `LIMBO`. Em memória, o motor deu **540 trabalhados e HE 0/0**. O classificador do fechamento mandou o par para folga-feriado com **HE100 zero**. Mensal e `DiaPago` motor deixam **0 nas rubricas de trabalhado e folga**, devidos **540 de crédito**. A diária guarda 540 no detalhe. O teste de F1 usa dia de trabalho. `app/escala/services/escala_certa.py:31` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:1265` · `app/ponto/services/dia_pago.py:265` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454`
5. **Previsto indisponível vira HE gravável.** Em `08–13`, com falha no leitor de previsto e template de 240, a sonda deu **HE50 60**. O devido é preservar a lavra e avisar o DP. A falha vira `None`, o motor usa o template e o veto do fechamento só olha a foto de decisões. `app/ponto/motor_calculo_v2.py:1544` · `app/ponto/motor_calculo_v2.py:1564` · `app/ponto/services/fechamento.py:1018` · `x_leis.txt:1`
6. **Acervo histórico ainda admite escrita.** Para a **08 exportada** ou a **10 paga sem exportação** do dado, o devido no pouso é zero escritas. `lavrar_retrato_folha --apply` chega ao `update_or_create` porque o veto exige fatia elegível. O recálculo também deixa esses casos fora do veto específico. Regravação efetiva [nao verificado]. `x_gabarito_e_limites_do_motor.md:90` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/ponto/services/fechamento.py:791` · `app/ponto/services/fechamento.py:1014`
7. **Hunk fora das âncoras liberadas.** `calcular_mes` altera a inicialização na main **2640–2642** e insere a atualização de `jornada_anterior` antes de **2693**. A tabela libera **2630–2636** e **2678–2691**. Pedir aval ou mover o transporte para os pontos liberados. `app/ponto/motor_calculo_v2.py:2871` · `app/ponto/motor_calculo_v2.py:2948` · `x_gabarito_e_limites_do_motor.md:52`

### Partição e leitores

No F1 com dobra e janela desligada, `20–05` fecha **base 540 + cauda 0 + recorte 0 + pausa 0 = 540**. Os **300 pendentes** sobrepõem a base. Somar pendência ao relógio daria **840**. Mensal, diária motor e oráculo recebem **T540, N420 de relógio/480 legais, intra60**, com **HE100 0 → 480** após `sim`. O espelho publica **300 → 0** de ponta e a Gestão oferece **300** à decisão antes do `sim`. A base termina às **05h** e a ponta começa à **meia-noite**. Com janela de saída ativa, a sonda deu **base 240 + cauda 300**, ainda T540, com **intra 0 e HE100 540** após `sim`. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3407` · `app/ponto/calculador/alimentacao.py:630` · `app/ponto/services/dia_pago.py:206` · `app/ponto/services/gestao_he.py:415`

O juiz escreve identidade, dia e C9. O motor publica instantes e minutos da base, cauda, recorte e pausa. Mensal e diária convertem as rubricas para horas. O oráculo lê os segmentos e a base para a intra. Espelho e Gestão somam **segundos líquidos** e arredondam a medida diária em minutos. `DecisaoHE` guarda estado por **dia julgado** e a foto dos minutos exibidos. A contribuição por par não alimenta o saldo mensal do 12x36. `app/ponto/turnos.py:46` · `app/ponto/motor_calculo_v2.py:2161` · `app/ponto/janela_he.py:203` · `app/ponto/portas/he.py:67` · `app/ponto/motor_calculo_v2.py:3164` · `app/ponto/services/fechamento.py:1415`

### Demais verificações

- **Hunks liberados da main.** Fábrica e construtor **841, 3928, 3997–4007**. Juiz, adaptador e foto **557–579, 970–985, 1569–1592, 2521–2533, 2599–2609**. Campos, janela, partição, dobra e HE **208–266, 1927–1948, 1976–2016, 3053–3063, 3101, 3121–3124** e inserção antes de **2859**. `calcular_mes` também usa as âncoras liberadas **2630–2636, 2660–2667, 2678–2691, 2707, 2742–2745 e 2783–2857**, com as exceções do item 7. `calcular_noturnas`, `_escrever_noturnas` e `_aplicar_he_noturna` cabem em **82–121 e 1089–1147**. `x_gabarito_e_limites_do_motor.md:45` · `app/ponto/motor_calculo_v2.py:1184` · `app/ponto/motor_calculo_v2.py:1233`
- **Triagem anterior.** O item 1 passa para duas jornadas no mesmo dia. Os itens 1–2 ainda falham no contraexemplo da virada. O item 3 deu **1.560/0** no limite de 26 h e a 26 h + 1 s. O item 4 deu **N600 e HE noturna 120/60**. O item 5 passa na figura original, com as lacunas acima. O item 6 veta escrita quando a foto falha. O item 7 separa em **6 h exatas**. O item 8 deu **T360/N180** no motor. Três trechos com duas pausas deram **T360, HE50 120 e contribuição 240**, iguais em duas passagens. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:1018` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/motor_calculo_v2.py:3120` · `app/ponto/motor_calculo_v2.py:3134`
- **Volta 8 e paridade.** A guarda de tipo revisita a mesma partição já filtrada. `registrado_por` completa a fixture e preserva as asserções. A porta fecha para 08–10 e demais motores. Paridade integral, troca de classe pela porta Django, gravados, mypy e mutantes [nao verificado]. A Pauta da 09 segue o aval. `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:3140` · `app/folha/tests/test_porta_do_export.py:782` · `x_aval_pauta_09_b.txt:1`

**FILA (3).** INTERVALO, com **10 de intra devidos e zero publicado** para pausa de 50 sobre 60. Sombra, que recebe **T0** no trecho aberto com **T360** já creditados pelo motor. Projeção do realizado na ata e no espelho, cujo juiz legado deu **0** para o C9 de **540**, antes e depois da decisão. `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3423` · `app/ponto/calculador/alimentacao.py:97` · `app/ponto/services/espelho.py:620` · `app/escala/utils.py:2202` · `app/ponto/services/cartorio.py:793`

## 14/12 01:12 · sessao 5b75a08d12c0 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: fechar os vetos de escrita e provar a emissão e o rollback pelas portas reais | onde: app/ponto/services/fechamento.py:1014

### BLOQUEIA

1. **Acervo histórico ainda gravável.** Na fixture da 10 paga sem exportação, o devido é conservar **123 h trabalhadas e 9 h de HE50**. O POST **Recalcular** alcança o mensal e a lavra com **0 h trabalhadas e 0 h de HE50**, pois a 10 fica fora da guarda e da porta v6. O mesmo recorte deixa caminhos de escrita no cartório, no retrato e no regerador. A main já tinha essas brechas. Em produção, o anexo confirma o marco pago da 10 para col599. Regravação efetiva [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67` · `app/ponto/tests/test_par_pelo_turno_acervo.py:138` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `x_gabarito_e_limites_do_motor.md:74`

2. **O TXT pode descrever outro estado que o aprovado.** Com **2 h** no cálculo do POST e **1,25 h** no mensal aberto, o arquivo leva **200**, a aprovação carimba a linha de **1,25 h** e o regerador, que lê o gravado, monta **125**. O devido é o mesmo número no ato e no registro. A separação das fontes já existia na main. O novo carimbo é da tentativa do dia e fica sem vínculo com os insumos ou os bytes da emissão. Em memória, a conferência aceitou **125 e 200** com o mesmo carimbo. `app/folha/views.py:190` · `app/folha/views.py:224` · `app/ponto/services/fechamento.py:1657` · `app/folha/management/commands/regerar_txt_dominio.py:91` · `app/folha/porta_export.py:1502`

3. **A falha de HE ainda vira zero na leitura.** No C9 de **540 min** com dobra, o POST **Recalcular** preserva as **8 h de HE100** do mensal e das lavras, tenta avisar o DP com batidas e escala e segue o lote. Já a leitura do **pago × devido** passa pelo ramo que pode devolver **0 h** como devido, sem o aviso de consulta falha. Se o devido faltar, o comando aborta a lista inteira. Também ficam sem aviso a competência entregue barrada antes da Pauta e o colaborador cuja Pauta falha e fica só no log. O aborto por devido ausente é legado. O zero da nova passagem C9 é da obra. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/fechamento.py:1427` · `app/ponto/motor_calculo_v2.py:3372` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156`

4. **O comparador matemático ainda veta TXT certo.** Em 12x36 `19h–07h`, saída `07h30`, janela ativa, sem pausa e com a ponta autorizada, são devidos **30 min de HE50**. O motor soma a ponta à HE. A testemunha antiga usa a base de **720 min**, calcula teto **0** e soma a divergência às falhas do carimbo. Reproduzi **30 > 0** em memória. O comparador veio da main e a partição elegível da obra expõe a divergência. O contrato deixa essa conta como diagnóstico. `app/ponto/motor_calculo_v2.py:2089` · `app/ponto/motor_calculo_v2.py:2177` · `app/folha/porta_export.py:360` · `app/folha/porta_export.py:648` · `app/folha/porta_export.py:775` · `x_contrato_v6.md:255`

5. **A trava da empresa tem produtores de fora.** O POST do TXT segura **Empresa → pedido** da leitura ao registro. A aprovação individual lê e classifica antes da trava; a aprovação em lote e a reabertura escrevem sem ela. A publicação do holerite trava o **lote**, portanto pode tornar a 11 paga entre a última checagem do mensal e a gravação. Nessa ordem, o devido é preservar o gravado e o resultado permitido pelo código é gravar o recálculo depois do pagamento. As portas sem trava comum já existiam na main. Corrida em banco [nao verificado]. `app/folha/views.py:104` · `app/folha/views.py:137` · `app/ponto/views.py:1503` · `app/ponto/services/fechamento.py:1174` · `app/ponto/services/fechamento.py:1657` · `app/ponto/services/fechamento.py:1696` · `app/holerite/management/commands/processar_lote_holerite.py:125`

6. **O regerador pode deixar arquivo de uma emissão recusada.** Se a primeira conferência passar antes da meia-noite e o registro for conferido no dia seguinte sem carimbo vigente, o devido é **zero `NOVO`**. O comando deixa **um `NOVO` e zero registros**. A escrita antecipada do arquivo é legada; a recusa nesse segundo ponto é nova. No POST, a recusa do registro marca rollback e desfaz a aprovação e sua trilha. O teste substitui `aprovar_lote` por mock e só prova a recusa e a ausência da exportação. `app/folha/porta_export.py:1461` · `app/folha/management/commands/regerar_txt_dominio.py:102` · `app/folha/management/commands/regerar_txt_dominio.py:109` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/views.py:280` · `app/folha/tests/test_porta_do_export.py:882`

### FILA

- O registro direto aceita linha válida sem CRLF. POST e comando passam pelo serializador canônico. `app/folha/porta_export.py:1511` · `app/folha/views.py:230` · `app/folha/management/commands/regerar_txt_dominio.py:101`
- O vigia da ponta pequena ignora `he_consulta_respondida=False` e pode alarmar como se a medida fosse acionável. É `dry_run`. O produtor por evento e o reconciliador da Gestão leem o sinal de falha. `app/ponto/management/commands/recusar_ponta_pequena.py:99` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/he_pendente_lavrado.py:167`

**Triagem, campos e prova.** Dos seis itens anteriores, **1 e 2 ficaram parciais**. O **3** retirou o veto específico da 8792, que sai com **1 dia mesmo com 0 h**. O **4** tomou Empresa antes de Colaborador na revogação elegível **30/20**. O **5** vetou a revisão e a publicação do retrato da Gestão entregue ou pago. O **6** eliminou o `save()` integral do mensal antigo na aprovação individual. `app/folha/export.py:851` · `app/folha/tests/test_porta_do_export.py:803` · `app/ponto/portas/he.py:151` · `app/ponto/services/he_pendente_lavrado.py:198` · `app/ponto/services/he_pendente_lavrado.py:235` · `app/ponto/services/fechamento.py:1680`

O juiz publica dia, par e C9. O motor publica base, cauda, pausa, estado, HE e noturno. Fechamento e `DiaPago` consomem rubricas, o espelho passa os segundos e o estado à Gestão, e o calculador usa as faixas publicadas quando recebe partição. A testemunha ainda recalcula o teto. Sua medição confere dia lavrado, base e estado dos períodos recebidos, aceita base zero e também aceita **coleção vazia** com foto respondida. O registro exige tentativa vigente, versão igual à reconhecida, lista explicitamente vazia e layout válido. Versão gravada ausente, desconhecida ou mais nova recusa na porta elegível. Na ata, a versão HE fica fora do hash. Versão do cartório entra na impressão calculada, e impressão divergente pode levar a nova lavra se a escrita estiver liberada. `app/ponto/services/fechamento.py:443` · `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/calculador/alimentacao.py:561` · `app/ponto/services/espelho.py:802` · `app/escala/services/cadastro_realidade.py:435` · `app/folha/porta_export.py:374` · `app/folha/porta_export.py:1502` · `app/ponto/services/cartorio.py:313` · `app/ponto/services/cartorio.py:540` · `app/ponto/services/cartorio.py:1680`

**Voltas 7 e 8.** Na 7, o vão de **4 h > 3 h** dá duas jornadas e **0/0** de HE com bases **120 e 240** frente ao previsto **240**. O noturno do trecho fechado é **24/7 h**. A correção da intra separa o marco da ponta do fim da base. Na 8, o filtro repete a condição usada para montar os grupos. A sonda em memória deu **600 min noturnos e banco 420/0** nas duas versões. A fixture da 8792 ganhou o autor obrigatório, com asserções preservadas. Os testes citados congelam ou injetam o relógio. Faltam provas de carimbo válido com insumo alterado, virada do dia durante a emissão e rollback com aprovação real. Suíte Django, mypy, corridas e impacto completo de 11/12 [nao verificado]. `app/ponto/tests/test_ata_com_par_disjunto.py:73` · `app/ponto/tests/test_ata_com_par_disjunto.py:95` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:32` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:180` · `app/ponto/motor_calculo_v2.py:2144` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/models.py:815` · `app/folha/tests/test_porta_do_export.py:772` · `x_aval.txt:4`

## 14/12 01:09 · sessao e7bb72e3156c · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir o diagnóstico mensal e provar a volta curta | onde: app/folha/causas.py:49

Os dois bloqueios do x_1 procedem. Conto um terceiro pelo retorno de zero realizado que, numa janela mista, esconde uma órfã lavrada. O x_1 já registrou esse caso em fila. A regra viva manda julgar a regressão por achado. Reproduzi os resultados em memória com código da cópia, inclusive a produção e a projeção da ata no terceiro caso. Execução ponta a ponta, incidência em produção e identidade Git da cópia, que veio sem `.git`, ficam [nao verificado]. `x_1_laudo_final_j2.md:8–27,43` · `CLAUDE.md:162–170` · `app/folha/causas.py:102–124,143–159`

## 1. Os dois bloqueios do x_1

1. **Procede. O texto promete um universo maior que o contado.** A casada vem de `_celulas_com_hora`, que exige hora real e exclui isenção sintética. A órfã e os minutos vêm da ata. O laço olha só dias **com furo**. O realizado positivo tem um recorte adicional: só incrementa quando o mesmo dia está sem casada, órfã e pendência. O fechamento materializa o JSON, e lista e lote mostram a evidência na pílula. Com 18 dias comuns completos, um comum furado com casada e uma parcial sem furo, são **20 previstos, 1 furo, 19 dias comuns com casada e 1 comum com furo e casada**. A última é a contagem que a frase pode publicar. A mesma regra vale para **1 de 2** dias com órfã e **1 de 20** com realizado no cenário irmão. A frase de pendência já explicita o recorte. `app/ponto/supra_juiz.py:104–111` · `app/ponto/services/cartorio.py:770–780` · `app/escala/services/leitor_celula.py:543–554` · `app/folha/causas.py:67–80,117–124` · `app/ponto/services/fechamento.py:1323–1328` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `CLAUDE.md:29–30`
2. **Procede. A parcial aprovada em folga vira dia previsto no JSON.** PWA e API entregam os minutos a `criar_ausencia`. Para lançamento novo, a API também chega ao veto. Folga do template e feriado podem receber a declaração. A aprovação carimba o período quando informado, a grade sobrepõe `ausencia` à folga e o cartório leva a parcial à ata. O juiz `dia_sem_trabalho` responde **sim** para essa ata com `trabalha=False`. O classificador para na pergunta anterior, `ausencia_parcial_cobra_o_resto`. Com cinco dias de trabalho furados e essa folga, sai **6 previstos, 5 furos, `falta_real`**. Deve sair **5 previstos, 5 furos, `adesao_zero`**, “nenhuma batida em 5 dia(s) previsto(s)”. Com um comum apurado em zero, sem furo, e a mesma folga, sai **2/0, `indeterminado`**. Deve sair **1/0, `realizado_zero`**. `app/ponto/views.py:2763–2772,2857–2875` · `app/api/views.py:1768–1784` · `app/ponto/services/ausencia.py:384–391,521–527` · `app/ponto/precedencia.py:430–437,510–518,536–543` · `app/escala/utils.py:1326–1359` · `app/ponto/services/cartorio.py:798–806` · `app/chamados/juizes.py:494–522` · `app/folha/causas.py:43–54,143–167` · `app/docs/LEIS.md:123`

## 2. Decisão

**DECIDIDO PELA LEI 7b e L-061/L-088/L-089 — REDUZIR ESCOPO | contestável.** O BACKLOG abre a obra para o leitor mensal reconhecer a parcial que deixa marco exigível. Fechar com menos significa conservar o furo nominal, a régua e a fase lavradas, o CADASTRO, as dispensas e pendências e o fato que sustenta ou impede a frase diagnóstica. O caso dos **240 minutos** precisa continuar explicável. Totais mensais de casadas, órfãs e dias com realizado são excesso para esse contrato. Uma frase vinculada ao dia furado cumpre o papel. A frase geral de zero também pode sair onde o zero nada decide. Só mexer nos dois contadores deixaria a acusação de “sem batida” da c4. Os três achados cabem no leitor com o insumo existente. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:97,122–124` · `app/docs/CORTES.md:478,519` · `app/docs/BACKLOG.md:929` · `x_6_laudos_c1_c2_c4.txt:37` · `app/folha/causas.py:67–83,102–124,143–181` · `app/folha/tests/test_causas.py:312–350,369–396`

## 3. O que fazer com o dia sem trabalho

Antes de aceitar a **candidata a parcial**, perguntar **“a célula lavrada diz que este dia é sem trabalho?”** a `chamados.juizes.dia_sem_trabalho`, pelo adaptador `_dia_sem_trabalho_pelo_juiz`. O leitor já entrega `trabalha` e `ata` em `INSUMO_DIA_SEM_TRABALHO`. `trabalha=None` na parcial é limbo e continua elegível. A pergunta cabe na seleção da parcial, antes dos acumuladores. `app/docs/CORTES.md:519` · `app/chamados/juizes.py:507–522` · `app/ponto/supra_juiz.py:80–91` · `app/escala/services/leitor_celula.py:555–567` · `app/folha/causas.py:43–54`

1. **Previstos e furos:** zero contribuição para `prev`, `_preve`, `furos_parciais`, `dias_previstos`, `dias_furo` e para os dias que sustentam “sem batida”. Uma parcial elegível com marco apagado continua somando um furo por dia. `app/folha/causas.py:23–25,49–54,81–100`
2. **Casada, órfã, dispensa e pendência:** ficam fora dos fatos e vetos **da parcial**. A órfã lavrada continua em `com_orfa`, pois pode explicar batida sem marco ou sem previsão. `dias_trocados` tem seu próprio recorte de folga. A resposta “dia sem trabalho” por si só é insuficiente para afirmar “trabalhou em folga”. `app/folha/causas.py:55–84,132–136,157–162,174–178` · `app/docs/CORTES.md:519–520`
3. **CADASTRO e fase:** zero contribuição para CADASTRO **mensal da parcial**, mesmo que a ata traga `sem_periodo`. Em dia de trabalho, `sem_periodo` conta como previsto e fica fora do furo de batida. O dia excluído também fica fora de `fase_parcial` e de `n_sem_ancora`. A régua reconhecida mantém a precedência. `app/docs/CORTES.md:478` · `app/folha/causas.py:51–52,81,115–116,138–153`
4. **Realizado:** os minutos lavrados continuam sendo um fato do dia. Ficam fora da evidência de realizado **do furo da parcial**. As somas gerais já leem `uteis` e podem conter realizado verdadeiro fora dos previstos. Qualquer frase sobre um conjunto de dias precisa usar o realizado desse conjunto. `app/escala/utils.py:2198–2218` · `app/escala/services/leitor_celula.py:549–559` · `app/folha/causas.py:77–84,102–106,163–168`
5. **“Há parcial na janela?”** Vale `bool(parciais_elegiveis)` **depois** do juiz. Uma única parcial em folga não liga o filtro de sinais do dia comum, o tratamento de zero da parcial nem o atalho de fase. Tirar o dia apenas de `prev` deixaria esses efeitos ativos. `app/folha/causas.py:49–50,67–83,102–106,143–153`

## 4. Outras combinações que dão para montar

- **Feriado que vira folga, parcial sem período e um dia comum furado.** A escala grava `trabalha=False` no feriado que suprime jornada, e a porta admite a declaração. A aprovação pode chegar sem horas. Sai **2/1, `falta_real`**, com CADASTRO de uma parcial. Deve sair **1/1, `adesao_zero`**, sem esse CADASTRO mensal. É a mesma falha do bloqueio 2. Quando a escala prevê trabalho no feriado, a regra da parcial de trabalho continua valendo. `app/escala/models.py:1505–1534` · `app/ponto/portas/celula.py:1038–1044` · `app/ponto/precedencia.py:369–385,430–437` · `app/ponto/views.py:2860–2875` · `app/ponto/turnos.py:2731–2732` · `app/folha/causas.py:49–54,115–116,143–145,180–181`
- **Folga de calendário materializada depois da declaração.** Lançar a declaração sobre folga já lançada é vetado. A ordem inversa tem uma porta concreta: a foto do calendário pode materializar a folga depois da aprovação e regenerar a célula gerada. A parcial ainda pode ser lavrada como `ausencia`. Com um comum furado, a mesma falha dá **2/1** em vez de **1/1**. Para folga manual direta, a porta também chama o veto de sobreposição. `app/ponto/precedencia.py:461–469,510–518` · `app/escala/folgas.py:83–91,201–213,305–314,350–360` · `app/escala/models.py:1448–1456` · `app/ponto/portas/celula.py:337–353` · `app/escala/utils.py:1991–1999` · `app/folha/causas.py:49–54,143–145,180–181`
- **Parcial de trabalho com os dois marcos dispensados e órfã em outra data.** Montei jornada **08h–10h**, declaração **07h50–10h10** e uma órfã avulsa em folga, sem turno pareado. A ata produz duas dispensas na primeira data e uma órfã na segunda. Sai **1/0, `indeterminado`**, só com zero realizado e dispensas. Deve sair **1/0, `orfa_isolada`**, “batida sem marco em 1 dia(s), nenhuma falta”, com as duas dispensas. O zero é verdadeiro e o retorno antecipado esconde a batida. É o terceiro bloqueio. `app/escala/utils.py:1372–1378,1961–1983,2198–2218` · `app/ponto/services/cartorio.py:623–627,763–806` · `app/folha/causas.py:102–106,152–159` · `x_1_laudo_final_j2.md:43` · `CLAUDE.md:162–167`
- **A mesma parcial e uma célula de trabalho ainda sem ata.** O gerador cria a célula antes da lavra. O leitor obtém o previsto e preenche realizado ausente com zero. Sai **2/0, `indeterminado`**, com “zero minuto realizado” para o conjunto. Deve sair **2/0, `indeterminado`**, com **1 dia previsto sem apuração lavrada**. Uma data sem célula é `sem_celula` e fica fora de `prev`. A falha de texto vem do mesmo retorno antecipado. O encaixe com a outra raia foi apontado pelo x_3 e x_4. Merge [nao verificado]. `app/ponto/portas/celula.py:1038–1044` · `app/escala/models.py:1919` · `app/escala/services/leitor_celula.py:517–542,549–559` · `app/folha/causas.py:43–54,102–106,152–153` · `app/docs/LEIS.md:131` · `app/docs/RELATO-ARQUIVO.md:45894` · `x_3_verif_c5.md:11`

Com dois vínculos, a régua vem do vínculo de referência escolhido do fim da janela para trás. Uma integral que vence a cobertura da data sai sem carimbo de parcial. Esses dois comportamentos têm autoridade no código. Outro erro específico de contagem ou frase nesses cruzamentos [nao verificado]. `app/ponto/services/fechamento.py:133–151,1060–1064,1318–1326` · `app/ponto/turnos.py:2876–2899,2918–2928` · `app/escala/utils.py:1309–1313,1352–1381` · `app/folha/causas.py:43–54,138–141`

## 5. Como a verificação deixou passar

| Achado | Classificação e trechos |
|---|---|
| **Subtotais com rótulo de total** | **(a), tema perguntado e erro de universo não visto.** O x_5 c5 pergunta “O mesmo dia pode entrar em dois fatos da evidencia ou sumir de todos?” e se os campos “continuam com o mesmo significado”. O x_6 c4 descreve o antecedente, “o dia **comum** furado ainda entra inteiro na frase”, sobre “sem batida”. O x_3 viu três fatos e realizado implícito em um dia furado, sem confrontar o rótulo com um dia completo ao lado. Descarte explícito do erro de total na triagem [nao verificado]. `x_5_perguntas_feitas.txt:50,53` · `x_6_laudos_c1_c2_c4.txt:47` · `x_3_verif_c5.md:7` · `app/folha/tests/test_causas.py:353–367` |
| **Parcial na folga entra em previstos** | **(a) nas revisões da obra inteira.** O x_5 pergunta “Que dias entram em previstos e em furos depois da mudanca, e por qual juiz?” e se existe derivação paralela. O x_6 responde “entram `trabalho` e a parcial reconhecida por `ausencia_parcial_cobra_o_resto`”. Faltou a pergunta seguinte ao juiz. **(c) no recorte declarado do x_3**, cuja pergunta mandava julgar “c5, so o delta”. A seleção defeituosa vinha de antes. A pergunta da c4 sobre “batida na folga” era sobre a relavra de 12:02 e o teto, não sobre o denominador mensal. `x_5_perguntas_feitas.txt:4,8,32,43,46–50` · `x_6_laudos_c1_c2_c4.txt:46,49` · `app/folha/causas.py:43–54` |
| **Retorno de zero esconde fato da janela mista** | **(e)** para o cruzamento específico de parcial toda dispensada com órfã em outro dia. O x_5 c4 perguntou “em que saida um fato da parcial ainda some?”, e o x_6 conferiu “pendência com órfã em outra data”, outro arranjo. O x_1 viu o cruzamento e pôs em fila, **(b)** nessa triagem. Para **`sem_ata`**, **(c)** no x_3 por instrução literal do x_5: “Nao e bloqueio desta obra; diga so se a c5 atrapalha esse encaixe”. No x_6, o merge consta como não verificado. `x_5_perguntas_feitas.txt:42,56` · `x_6_laudos_c1_c2_c4.txt:47,49` · `x_1_laudo_final_j2.md:43–44` · `app/folha/causas.py:102–106,152–159` |

## 6. Brief da volta

**CENSO FECHADO**

- **Escritores dos fatos:** portas de ausência e decisão do DP em `app/ponto/views.py:2766,2874`, `app/api/views.py:1777` e `app/ponto/services/ausencia.py:529–562,1098–1102`. Foto de folga e célula em `app/escala/folgas.py:201–213` e `app/ponto/portas/celula.py:337–353,1038–1044`. Grade escreve parcial, dispensa, fase, órfãs e realizado em `app/escala/utils.py:1341–1381,1950–1983,2198–2218`. Cartório lavra lâmpadas, fatos, pendência e persistência em `app/ponto/services/cartorio.py:630,763–806,970–983,2183–2214` e `app/ponto/portas/celula.py:1281–1289,1374–1395`.
- **Leitores dos fatos e escritores do diagnóstico:** recorte mensal em `app/folha/export.py:329–338`, projeção em `app/escala/services/leitor_celula.py:170–205,489–567`, juízes em `app/chamados/juizes.py:494–522` e `app/ponto/supra_juiz.py:85–111`, leitor irmão da pendência em `app/ponto/services/lastro.py:150–162`. Classificador em `app/folha/causas.py:28–181`, único chamador mensal e persistência em `app/ponto/services/fechamento.py:1323–1328,1363–1370,1413`.
- **Leitores do JSON:** lista em `app/ponto/services/fechamento_lista.py:124–126` e `app/templates/ponto/fechamento.html:268`, lote em `app/templates/ponto/_fech_lote.html:8`, pílula e evidência em `app/templates/ponto/_fech_linha.html:29–32`. Retrato lê a causa para tipar linha já retida e grava a projeção em `app/folha/retrato_folha.py:416–427,1171–1174,1254` e `app/folha/management/commands/lavrar_retrato_folha.py:77–79`. O hash lê o JSON inteiro em `app/ponto/portas/regen_exportada.py:37–38,56–73`. Coluna mensal de previstos, minutos e retenção têm fontes próprias. `app/ponto/services/fechamento.py:1292–1314,1329–1331` · `app/folha/export.py:1093–1098`

**DECISÕES, RED e mutantes**

1. **Selecionar a parcial pelo juiz antes de formar o universo.** RED pela porta, com cinco comuns sem batida e uma parcial aprovada em folga do template. Escrever à mão **5 previstos, 5 furos, `adesao_zero`, “nenhuma batida em 5 dia(s) previsto(s)”**. Repetir com feriado sem período e conferir ausência de CADASTRO mensal. Mutante: retirar a pergunta ao juiz da seleção. `app/chamados/juizes.py:507–522` · `app/escala/services/leitor_celula.py:555–567` · `app/folha/causas.py:43–54,143–145`
2. **Encurtar a evidência ao fato que decide.** Manter os fatos lavrados da parcial no JSON, inclusive em `sem_furo`. Para um comum com furo e casada ao lado de um comum completo e uma parcial sem furo, escrever à mão **3 previstos, 1 furo, `indeterminado`**, com **“1 dia de trabalho com furo e batida casada”**. Cobrir também a órfã e o realizado como motivos da exclusão da frase, com os **240 minutos** do selo noturno. Mutante: restaurar o rótulo da casada sem “com furo”. `app/folha/causas.py:55–83,108–124,169–181` · `app/folha/tests/test_causas.py:312–367,394–396,478–523`
3. **Deixar a órfã lavrada decidir antes do zero genérico e exigir apuração para afirmar zero.** Preservar régua, fase e CADASTRO. RED com parcial de duas dispensas e órfã em folga, **1/0, `orfa_isolada`, uma data com batida sem marco**. Com célula de trabalho sem ata no lugar dessa folga, **2/0, `indeterminado`, um dia previsto sem apuração lavrada**. Mutante: restaurar a saída antecipada de `zero_realizado_parcial` antes dessas leituras. `app/folha/causas.py:102–106,138–169` · `app/escala/services/leitor_celula.py:517–559` · `app/docs/LEIS.md:97,131`

A volta cabe em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. O x_1 relata suíte verde e que pousar o commit julgado levaria a ESPÚRIA junto. Para o pouso, isolar o diff da obra e colher aprovação final independente da árvore curada pelo rito de ACHADO. RED novo, árvore de pouso e integração com `sem_ata` [nao verificado]. `x_1_laudo_final_j2.md:35–38` · `CLAUDE.md:159–174,189–192` · `.claude/skills/paradas-e-avais/SKILL.md:20–27`

## 14/12 01:02 · sessao bef73bfcbbc3 · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte e o RED-CERTO | onde: app/ponto/tests/test_lost_update_ausencia_c16.py:50

A cura está na cópia. `git apply --check` aceitou o mutante J1, o 16 original e o 17 refeito. O 17 original falhou porque o contexto do horário inválido mudou. A compilação dos três arquivos e a checagem de espaços passaram. Suíte e RED-CERTO com transação real [nao verificado]. O brief veda acesso ao banco. `app/ponto/views.py:2864`, `app/ponto/views.py:2939`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50`.

- **J1.** A aprovação abre e relê o alvo, passa pelo gate e valida o horário, nessa ordem. Gate e horário inválido levantam `AusenciaInvalida` antes de qualquer decisão. O tratamento fora do `atomic` entrega o mesmo texto, tipo e destino a `resposta_acao`. `app/ponto/views.py:2848`, `app/ponto/views.py:2864`, `app/ponto/views.py:2893`, `app/core/respostas.py:145`.
- **J2.** Os dois testes exercitam HTMX e POST comum e registram o estado da conexão no `warning` do core. A asserção espera `[False]`. Na base e no mutante J1, o retorno dentro do `atomic` deve produzir `[True]`. O RED observado [nao verificado]. `app/core/recusa_critica.py:85`, `app/ponto/tests/test_lost_update_ausencia_c16.py:37`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50`, `app/ponto/tests/test_lost_update_ausencia_c16.py:63`.
- **J3.** O teste chama a aprovação sem transação externa e observa a porta real. Exige que a raiz já esteja aprovada com trilha A4 quando a próxima irmã, a de férias, é recusada. Depois confere a frase na tela, as três linhas restauradas, a trilha A4, push e FCM. O 17 refeito permite que a primeira decisão e sua trilha sobrevivam, o que deve falhar nas duas checagens de persistência. O RED observado [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `app/ponto/tests/test_lost_update_ausencia_c5.py:447`, `app/ponto/tests/test_lost_update_ausencia_c5.py:463`, `app/ponto/views.py:2866`.
- **J4.** O teste existente de rejeição passou a conferir a trilha A4 pelos IDs das três irmãs. O 16 original desloca o laço para transações por irmã, permitindo que a rejeição e a trilha da raiz sobrevivam. O anexo registra a falha anterior nos estados. A rodada com a checagem ampliada [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:427`, `app/ponto/tests/test_lost_update_ausencia_c5.py:440`, `app/ponto/tests/test_lost_update_ausencia_c5.py:467`, `x_sabotagens_16_e_17.txt:1`.
- **J5.** O delta de produção fica nas duas recusas da aprovação individual. O caminho de sucesso continua contando as decisões no laço e agendando o aviso com `on_commit`. `app/ponto/views.py:2850`, `app/ponto/views.py:2864`, `app/ponto/views.py:2866`, `app/ponto/views.py:2890`.

**Mutante J1**

Restaura a emissão das duas recusas dentro do `atomic`. Patch para `git apply` a partir da raiz da cópia. `app/ponto/views.py:2849`, `app/ponto/views.py:2861`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2849,7 +2849,8 @@
             abrir_decisao_individual(a)
             _okg, _msgg = gate_aprovacao_ausencia(a, confirmado=confirmado)
             if not _okg:
-                raise AusenciaInvalida(_msgg)
+                from django.urls import reverse
+                return resposta_acao(request, ok=False, msg=_msgg, redirect_url=reverse('ponto:lista_ausencias'))
             raiz = a.documento_referencia or a
             irmaos = Ausencia.objects.filter(
                 Q(pk=raiz.pk) | Q(documento_referencia=raiz),
@@ -2861,8 +2862,10 @@
                 try:
                     _ini_p = datetime.datetime.strptime(_pi, '%H:%M').time()
                     _fim_p = datetime.datetime.strptime(_pf, '%H:%M').time()
-                except ValueError as e:
-                    raise AusenciaInvalida('Periodo invalido: informe inicio e fim (HH:MM).') from e
+                except ValueError:
+                    from django.urls import reverse
+                    return resposta_acao(request, ok=False, redirect_url=reverse('ponto:lista_ausencias'),
+                                         msg='Periodo invalido: informe inicio e fim (HH:MM).')
             for _irmao in irmaos:
                 _a4_decidir(_irmao, 'aprovada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now(), hora_ini=_ini_p, hora_fim=_fim_p,
```

**Mutante 17 refeito**

Mantém a abertura do alvo sob trava e desloca o laço para que cada irmã possa confirmar sua própria transação. `app/ponto/views.py:2848`, `app/ponto/views.py:2866`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2863,17 +2863,18 @@
                     _fim_p = datetime.datetime.strptime(_pf, '%H:%M').time()
                 except ValueError as e:
                     raise AusenciaInvalida('Periodo invalido: informe inicio e fim (HH:MM).') from e
-            for _irmao in irmaos:
+        for _irmao in irmaos:
+            with _tx.atomic():
                 _a4_decidir(_irmao, 'aprovada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now(), hora_ini=_ini_p, hora_fim=_fim_p,
                             confirmado=_irmao.pk != a.pk or confirmado)
                 if _irmao.pk == a.pk:
                     a = _irmao
                 n += 1
-            if confirmado:
-                from core.auditoria import registrar_log
-                registrar_log(request, 'aprovar', 'Ausencia', a.pk,
-                              'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
+        if confirmado:
+            from core.auditoria import registrar_log
+            registrar_log(request, 'aprovar', 'Ausencia', a.pk,
+                          'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
 
         def avisar():
             push_colaborador( [nao verificado]
```

## 14/12 00:59 · sessao cf91068f87c8 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar mypy e o teste Django com os mutantes | onde: app/ponto/motor_calculo_v2.py:3152 e app/folha/tests/test_porta_do_export.py:782

- **G1.** `particao_do_par` é `dict | None`. O filtro que monta os grupos já excluía `None`, mas o mypy não propagava essa garantia até a compreensão. A compreensão agora guarda a partição numa variável local e estreita seu tipo antes de indexar `base` e `cauda`. Revisei também o laço de saldo, que já tem sua própria guarda. Na sonda em memória, a base e a correção deram os mesmos 600 minutos noturnos e as mesmas contribuições ao banco. `app/ponto/motor_calculo_v2.py:310` · `app/ponto/motor_calculo_v2.py:3141` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3165`
- **G2.** A falta aprovada agora informa `registrado_por=self.autor`, exigido pelo modelo. `Ausencia.save` preenche o carimbo de aprovação. Conferi a rubrica em dias e o caminho pelo regerador, pelo POST e pelo registro. As asserções foram preservadas. Na sonda em memória, os dois valores de HE diária produziram `0150=125`, `8792=1` e `[cpf]`. `x_1_falhas_da_candidata.txt:54` · `app/ponto/models.py:815` · `app/ponto/models.py:882` · `app/folha/tests/test_porta_do_export.py:778` · `app/folha/management/commands/regerar_txt_dominio.py:91` · `app/folha/views.py:229` · `app/folha/models.py:178`

**Mutantes para o RED**

- **G1.** Restaurar a indexação direta `p.particao_do_par[nome]` na compreensão. O RED esperado é o mypy rejeitar a indexação de `dict | None`. `app/ponto/motor_calculo_v2.py:3149` · `app/core/tests/test_contract_mypy.py:19`
- **G2.** Recolocar em `conferir_emissao_he` um veto quando a HE50 diária divergir da mensal. Na sonda em memória, esse mutante recusou o segundo caso, com 2 h na diária e 1,25 h no mensal. No teste Django, o RED esperado é a ausência do arquivo `NOVO*` no segundo ensaio. Remover `registrado_por` reproduz a falha de montagem registrada no anexo. `app/folha/porta_export.py:1489` · `app/folha/tests/test_porta_do_export.py:782` · `app/folha/tests/test_porta_do_export.py:784` · `app/folha/tests/test_porta_do_export.py:790` · `x_1_falhas_da_candidata.txt:124`

Mypy, suíte Django, RED na suíte e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 14/12 00:57 · sessao 2798b636f729 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: completar os selos delegados e conferir o RED-CERTO pelo Code | onde: bin/acorda.py:197

Alterei os sete arquivos do brief. O RED de L6 reproduziu `rc=1` onde se esperava `71`. Na versão final, passaram 10 casos selecionados de impacto, 11 casos do selo da cadeia e a sonda de C com host vermelho. Os cinco patches abaixo passaram em `git apply --check`. A execução integral do selo de impacto foi interrompida ao identificar fixtures que escrevem em caminhos ignorados. Os casos do wrapper após a última alteração, os selos delegados, a bateria completa de host e o aceite em 2 h ficam [nao verificado]. `bin/tests/test_suite_impacto.py:666`, `bin/tests/test_suite_impacto.py:797`, `bin/tests/test_acorda_cadeia_v2.sh:37`, `bin/acorda.py:197`

### L1 · Seleção e queda das provas

RED e mutantes exigem todos os módulos enxertados, pelo nome exato e uma vez cada. A descoberta usa a mesma regra da suite. Se `_FailedTest` aparece, a ACORDA devolve `71` mesmo quando a saída inclui `Ran 1` e `FAILED`. A espera usa o mesmo juiz de avanço da ACORDA. `bin/acorda.py:653`, `bin/acorda.py:686`, `bin/acorda.py:836`, `bin/acorda.py:863`, `bin/suite.sh:313`, `bin/rc_sem_colher.py:392`

**RED para `test_acorda.sh`.** Um sufixo de método inexistente recebe `1` antes de rodar a suite. Com o nome exato do módulo e a saída de importação `_FailedTest`, a prova recebe `71` e a próxima etapa fica fechada. Outro caso usa um módulo alheio no `--only` dos mutantes e espera `1` sem executar o mutante. O patch restaura o aceite por prefixo, aceita a saída do carregador e volta a conferir `--only` só no RED. `bin/tests/test_acorda.sh:1238`, `bin/acorda.py:686`, `bin/acorda.py:851`, `bin/acorda.py:871`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -687,6 +687,6 @@
     """As provas exigem o nome exato de cada modulo enxertado, uma vez."""
     nomes = {c.removeprefix('app/').removesuffix('.py').replace('/', '.') for c in enxertados}
-    alheios = sorted(set(rotulos) - nomes)
-    faltam = sorted(nomes - set(rotulos))
+    alheios = [r for r in rotulos if not any(r == n or r.startswith(n + ".") for n in nomes)]
+    faltam = sorted(n for n in nomes if not any(r == n or r.startswith(n + ".") for r in rotulos))
     repetidos = len(rotulos) != len(set(rotulos))
     if alheios or faltam or repetidos:
@@ -851,6 +851,5 @@
     if rc != 1:
         raise _SemProva(rc if rc > 0 else 128 - rc, f'a suite da prova saiu com rc {rc}') [nao verificado]
-    erro_carregador = re.search(r'\b_FailedTest\b|^ImportError: Failed to import test module:', texto, re.M)
-    if erro_carregador or not (
+    if not (
         re.search(rf'^ROTA PISTA: host=\S+ job=\S+ sha={derivado}$', texto, re.M)
         and re.search(r'^ROTA PISTA: fim job=\S+ rc=[0-9]+ -> 1$', texto, re.M)
@@ -871,5 +870,6 @@
             raise _SemProva(71, 'copia suja')
         enxertos, modulos = _enxertos_red(copia, base, sha)
-        _confere_only(argv[argv.index('--only') + 1].split(), modulos)
+        if tipo == 'red':
+            _confere_only(argv[argv.index('--only') + 1].split(), modulos)
         with tempfile.TemporaryDirectory() as pasta:
             indice = Path(pasta, 'index')
```

### L2 · Identidade da devolução

A colheita revalida SHA, publicação, mtime do gatilho e veredito pelo juiz da ACORDA. Sob `lanca.lock`, a TRAVA publicada pela colheita ganha um vínculo com a devolução no `disparos.tsv`. A espera confere esse mesmo vínculo ao ler a TRAVA de um recibo da cadeia. A abertura de C exige laudo verde, inclusive pelo caminho do verificador despachado pela sessão. `bin/acorda.py:338`, `bin/acorda.py:368`, `bin/acorda.py:421`, `bin/colher_rc.py:115`, `bin/colher_rc.py:236`, `bin/rc_sem_colher.py:303`, `bin/rc_sem_colher.py:605`

**RED para `test_colher_rc.sh` e `test_rc_sem_colher.sh`.** Publique A vencida, instale TRAVA pela colheita antes do cron e ofereça a B um recibo verde de A anterior com o mesmo SHA. Espere `2` e nenhuma troca do `PROXIMO`. Com o `r.rc=0` do verificador e `RESUMO: achado`, C também recebe `2`. Na espera, uma TRAVA editada à mão com o mesmo texto e mtime diferente perde o vínculo. O controle publica a TRAVA pela colheita após A verde. O teste em memória de `_prepara` precisa acolher o sexto retorno, que carrega o vínculo para a publicação. O mutante volta a aproveitar lançamentos antigos, dispensa o motivo verde e ignora o vínculo na espera. `bin/tests/test_colher_rc.sh:264`, `bin/tests/test_colher_rc.sh:785`, `bin/tests/test_colher_rc.sh:829`, `bin/colher_rc.py:139`, `bin/colher_rc.py:233`, `bin/rc_sem_colher.py:622`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -142,7 +142,11 @@
         return
     anterior = _ABRE[cadeia[0][0]]
-    motivo = {'volta': 'fase_concluida', 'verificador': 'laudo_verde'}[anterior]
+    if retorno is None or retorno.motivo == "prazo_publicacao":
+        for _, lanca, prova in reversed(trilha.pares_lancados):
+            identidade = acorda._le_prova(prova)
+            if identidade and identidade[0] == sha and raiz / lanca == gatilho.with_name("lanca.sh"):
+                return
     if retorno is not None:
-        if (raiz / retorno.rc == gatilho and retorno.motivo == motivo
+        if (raiz / retorno.rc == gatilho
                 and _reconfere_origem(raiz, pasta, retorno, anterior, sha, trilha)):
             return
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -622,5 +622,5 @@
     nomeada = re.fullmatch(r'(lei|!|B3|pr[eé]-requisito)\s+(.+)', motivo, re.IGNORECASE)
     if nomeada:
-        if publicado: [nao verificado]
+        if False and publicado: [nao verificado]
             rc_rel = str(rc.relative_to(ac.raiz))
             lanca_rel = str(rc.with_name('lanca.sh').relative_to(ac.raiz))
```

### L5 · Posse na limpeza

O commit derivado leva o nome da prova e um identificador aleatório. A ACORDA registra a prova sob `lanca.lock` antes de criar a pasta. A remoção confere o registro e o HEAD da worktree, usa `rmdir` para uma pasta vazia sem worktree registrada e passa o valor esperado ao apagar refs. A suite publica a ref de pista. A limpeza conserva refs de pista de derivados legados cuja exclusividade ela não consegue provar. `bin/acorda.py:750`, `bin/acorda.py:779`, `bin/acorda.py:801`, `bin/suite.sh:636`

**RED para `test_acorda.sh`.** Rode duas provas com a mesma árvore no mesmo segundo e encerre uma. Espere SHAs distintos e a outra ref e cópia intactas. Depois, recolha um registro residual cujo caminho foi reutilizado por uma worktree com outro HEAD. Essa worktree deve sobreviver. Como controle da criação interrompida, um registro com pasta vazia deve ser recolhido. O mutante tira a conferência de HEAD e apaga a cópia reutilizada. `bin/tests/test_acorda.sh:1280`, `bin/acorda.py:750`, `bin/acorda.py:801`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -760,6 +760,5 @@
                      if p.partition('\0')[0] == f'worktree {wt}'), None)
     if registro is not None:
-        if f'HEAD {derivado}' in registro:
-            _git_prova(vivo, 'worktree', 'remove', '-f', '-f', str(wt))
+        _git_prova(vivo, 'worktree', 'remove', '-f', '-f', str(wt))
     elif os.path.lexists(wt):
         try:
```

### L6 · Infraestrutura até o recibo

Base ausente ou `git diff` falho saem da volta com `71`. A porta também devolve `71` quando falta a montagem de host, e `suite.sh` repassa o rc do seletor. O executor grava o rc recebido em `r.rc`. O timeout **de um selo de host** segue vermelho e devolve a sessão, conforme o veredito emitido pela bateria existente. `bin/volta_intermediaria.sh:15`, `bin/volta_intermediaria.sh:46`, `bin/suite_impacto.py:296`, `bin/suite.sh:277`, `bin/acorda.py:524`, `bin/suite_impacto_host.sh:17`

**RED escrito em `test_suite_impacto.py`.** Um SHA de forma válida mas ausente, `bin/tests` ausente e `git diff` do seletor com `124` exigem `71`, `VOLTA_INFRA` e nenhuma execução da suite de testes. O timeout do seletor é distinto do timeout de um selo de host, coberto pelo caso que mantém `1`. O mutante volta a colapsar as saídas de infraestrutura em `1`. `bin/tests/test_suite_impacto.py:853`, `bin/tests/test_suite_impacto.py:862`, `bin/tests/test_suite_impacto.py:869`, `bin/tests/test_suite_impacto.py:889`, `bin/tests/test_suite_impacto.py:963`

```diff
diff --git a/bin/volta_intermediaria.sh b/bin/volta_intermediaria.sh
--- a/bin/volta_intermediaria.sh
+++ b/bin/volta_intermediaria.sh
@@ -26,5 +26,5 @@
       fi ;;
   esac
-  return 71
+  return 1
 }
 if [ "$#" = 2 ] && [ "$1" = --somente-host ]; then
@@ -54,5 +54,5 @@
   else
     echo "FALHA RUFF: git diff da base '$BASE' para HEAD falhou"
-    ruff_rc=71
+    ruff_rc=1
   fi
   if [ -n "$PY" ]; then
diff --git a/bin/suite.sh b/bin/suite.sh
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -275,5 +275,5 @@
   if [ -z "${VOLTA_PORQUE:-}" ] || [ "$_volta_rc" != 0 ]; then cat "$_porq" >&2; fi
   [ -n "${VOLTA_PORQUE:-}" ] || rm -f "$_porq"
-  [ "$_volta_rc" = 0 ] || { echo "bin/suite.sh: --volta falhou para '$_wt'" >&2; exit "$_volta_rc"; } [nao verificado]
+  [ "$_volta_rc" = 0 ] || { echo "bin/suite.sh: --volta falhou para '$_wt'" >&2; exit 1; } [nao verificado]
   if [ "$_decisao" != INTEIRA ]; then
     _sel=(); for _l in $_decisao; do
diff --git a/bin/suite_impacto.py b/bin/suite_impacto.py
--- a/bin/suite_impacto.py
+++ b/bin/suite_impacto.py
@@ -297,5 +297,5 @@
         if roda is None:
             print(f'FALHA IMPACTO: {razao}', file=sys.stderr)
-            return 71
+            return 1
         print(f'HOST {"executa" if roda else "dispensa"}: {razao}', file=sys.stderr, flush=True)
         if roda:
```

### C · Host antes da inteira

A ACORDA mantém o lançador literal e acrescenta `--volta <SHA>` ao executá-lo. Com `--motivo pre-opus`, essa entrada de `suite.sh` roda a bateria da candidata antes da inteira. A ACORDA lê o recibo resultante para decidir a devolução. `bin/acorda.py:197`, `bin/acorda.py:368`, `bin/suite.sh:255`, `bin/volta_intermediaria.sh:15`

**RED para `test_acorda.sh`.** Arme C com laudo verde, um selo de host vermelho e uma suite que devolveria verde. Espere `r.rc=1`, devolução à sessão e nenhuma execução da suite. O controle com host verde deve chegar à inteira mesmo sem mapa de impacto. O mutante restaura a chamada direta da suite. `bin/tests/test_suite_impacto.py:1040`, `bin/tests/test_suite_impacto.py:1058`, `bin/acorda.py:203`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -203,5 +203,5 @@
     if tipo == 'inteira':
         # Com --motivo pre-opus, --volta entra pela bateria da candidata e usa a inteira sem recorte.
-        return (*comando, '--volta', sha)
+        return comando
     if tipo not in {'red', 'mutantes'}:
         return comando
```

**RED delegado de `test_codex_pergunta.sh`.** Um despacho válido deve arquivar a mensagem antes de armar a cópia limpa pelo SHA do commit. A troca de `mv` por `cp` deixa a mensagem de entrada no lugar e deve derrubar o selo. Execução [nao verificado]. `bin/codex_pergunta.sh:652`, `bin/codex_pergunta.sh:1197`, `bin/tests/test_codex_pergunta.sh:1639`

## 14/12 00:56 · sessao 871aae1a223e · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: provar rollback na aprovação e emitir a recusa após liberar as travas | onde: app/ponto/views.py:2848

1. **O bloqueio mudou.** A c13 decidia irmãs mesmo quando o alvo já tinha fechado. A c15 relê o alvo sob trava, recusa antes do laço e envolve cada grupo em um único `atomic`. No rollback, a lacuna é de prova. Retirar o `atomic` no mutante 11 pode derrubar a abertura antes de qualquer decisão. A asserção exata dessa rodada fica [nao verificado]. `x_laudo_c13.md:5`, `x_laudo_c15.md:5`, `app/ponto/services/ausencia.py:93`, `app/ponto/services/ausencia.py:1083`, `app/ponto/views.py:2848`, `app/ponto/views.py:2938`.

2. **Rejeição:** o 16 prova a detecção do commit parcial. Caiu na asserção dos estados gravados. A raiz ficou `rejeitada`. A checagem da trilha `A4:` vem depois e não foi alcançada nessa rodada. **Aprovação:** o 17 sobreviveu. Falta, no teste da c5, chamar a aprovação sem transação externa, deixar uma irmã gravar e fazer a seguinte recusar. O teste deve conferir estados e trilha revertidos, sem push nem FCM. O teste da c15 cobre a recusa antes do laço e o sucesso do grupo. A falta da prova obrigatória bloqueia pelo PRINCÍPIO. `x_resultado_dos_mutantes.txt:1–5`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429–445`, `app/ponto/tests/test_lost_update_ausencia_c15.py:108–121`, `CLAUDE.md:162–174`.

3. **A recusa sob trava também bloqueia.** A volta introduziu I/O síncrono de log dentro da transação nos retornos do gate e de horário inválido. O formulário Aprovar do DP é um produtor pela rota de produção. Ocorrência, duração e contenção reais ficam [nao verificado]. A regressão do escopo das travas está no caminho executável e, pelo PRINCÍPIO, sai da fila e vira bloqueio. `x_laudo_c15.md:9`, `app/templates/ponto/partials/painel_ausencia.html:323`, `app/ponto/urls.py:67`, `app/ponto/views.py:2848–2868`, `app/core/respostas.py:150`, `app/core/recusa_critica.py:85`, `app/config/settings/saas.py:160–163`, `CLAUDE.md:162–167`.

4. **Continuar, com cura localizada.** Emitir as duas recusas após sair do `atomic` e testar a fronteira. Completar o caso de rollback da aprovação e colher o recorte verde com 16 e 17 falhando nas checagens de persistência e com a trilha conferida. Após nova verificação, fazer a junção e rodar a inteira na árvore integrada, seguida do opus final. `CLAUDE.md:212–219`, `app/ponto/views.py:2853`, `app/ponto/views.py:2867`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `.claude/skills/cura-e-selos/SKILL.md:42–54`, `.claude/skills/raias-e-pouso/SKILL.md:41–45`.

## 14/12 00:48 · sessao f20a4f84fb88 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: reancorar o mutante 11 para testar o rollback das irmãs | onde: app/ponto/views.py:2938

**BLOQUEIA**

- **O vermelho do 11 não comprova o rollback.** Se o mutante remove o `atomic` como descrito, no trecho do teste sem transação externa a abertura do alvo devolve `Erro: O ato sobre a ausência exige uma transação aberta.` antes do laço. A asserção pela frase de férias já falha ali. O patch aplicado e a asserção exata da rodada ficam [nao verificado]. `x_red.txt:18`, `app/ponto/services/ausencia.py:93`, `app/ponto/views.py:2938`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429`.

**FILA**

- **A recusa antecipada da aprovação agora registra o aviso de recusa sob trava.** Gate e horário inválido retornam antes de gravar decisão, mas `resposta_acao` chama o logger antes de sair do `atomic`. Na c14 esses retornos ocorriam sem adquirir as travas. Duração e contenção em produção [nao verificado]. `app/ponto/views.py:2848`, `app/ponto/views.py:2867`, `app/core/respostas.py:150`, `app/core/recusa_critica.py:85`.

**Delta conferido**

- **A corrida da c13 fechou nas duas views.** Se o alvo fecha após o `get`, raiz ou filha, a releitura recusa antes de alterar irmãs, gravar trilha de decisão ou agendar push/FCM. A tela usa a mensagem de estado mudado de `decidir`. Se já chegou fechado, inclusive no segundo clique tardio, conserva o erro do primeiro `get`. O painel envia `raiz.pk` mesmo na filha aberta. Um POST direto à filha aberta segue pelas abertas do grupo. `app/ponto/views.py:2836`, `app/ponto/views.py:2849`, `app/ponto/views.py:2893`, `app/ponto/views.py:2930`, `app/ponto/views.py:2939`, `app/ponto/views.py:2964`, `app/ponto/services/ausencia.py:1077`, `app/ponto/services/ausencia.py:1217`, `app/templates/ponto/partials/painel_ausencia.html:320`.
- **A ordem segue empresa → colaborador → ausência.** O laço reutiliza as duas primeiras travas para o mesmo dono. O gate mantém os textos de confirmação e precede o mesmo erro `Periodo invalido`. Estado fechado e férias do alvo são recusados antes de ambos. Férias entre as irmãs abortam o grupo. O lote recusa por ID e segue os demais. A API usa criação e anexo. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:130`, `app/ponto/services/ausencia.py:880`, `app/ponto/services/ausencia.py:1207`, `app/ponto/views.py:2451`, `app/ponto/views.py:2492`, `app/ponto/views.py:2850`, `app/ponto/views.py:2868`, `app/api/views.py:1777`, `app/api/views.py:3096`.
- **Os anexos registram 174 testes na candidata, com uma falha esperada.** O RED e `c15_01` têm 68 falhas do contrato da recusa. `c15_02` tem 16 em linhas e trilha. `c13_01` tem 10 em tipo nos avisos e na trilha, mais 68 na recusa. A causa dos dois erros de `c7_05`, a execução independente e a corrida real em produção ficam [nao verificado]. `x_red.txt:2`, `x_red.txt:4`, `x_red.txt:27`, `x_red.txt:32`, `x_red.txt:35`, `x_red.txt:43`. [nao verificado]

## 14/12 00:46 · sessao 864cdb017c8b · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django, o mypy e o RED de F1 com o mutante | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454

- **F1.** O zero vinha do `DiaPago` **oráculo**. O marco de meia-noite, introduzido para publicar a pendência do C9 na Gestão, também encurtava de 540 para 240 min a base que o oráculo usa no gatilho da indenização. A cura conserva a base medida e usa o marco julgado para publicar a ponta. Na sonda sem banco, o oráculo voltou a **1 h de indenização**, com **540 min trabalhados**, **HE 0/0** e **300 min pendentes**. O mensal e o `DiaPago` motor leem os 60 min publicados pelo período. A regressão existente é o RED de F1. [Motor](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/motor_calculo_v2.py:2142) · [Base lida pelo oráculo](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/calculador/alimentacao.py:630) · [Gatilho da indenização](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/calculador/regras.py:868) · [Mensal](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/services/fechamento.py:1309) · [DiaPago motor](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/services/dia_pago.py:214) · [RED](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_par_pelo_turno_v6_volta2.py:489) [nao verificado]
- **F2.** Anotei `grupos` com a chave formada pelo dia e pela identidade do par julgado, ou pelos instantes do par quando falta a identidade. O valor é uma lista de `PeriodoCalculo`. A apuração de HE e a publicação do noturno consomem esses grupos. Mypy [nao verificado]. [Identidade das batidas](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/turnos.py:46) · [Origem da chave](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/motor_calculo_v2.py:2894) · [Grupos e leitores](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/motor_calculo_v2.py:3135)
- **F3.** A leitura confere com x_2 item 1 e x_3 §1. O juiz publicou dois fechados com vão de **4 h**, acima do teto de pausa de **3 h**. Pela A1, cada jornada desconta seu próprio previsto de **240 min**. O teste agora exige **120 e 240 min trabalhados**, ambos com **HE 0/0**, e continua conferindo as pontas e o dia publicados pelo fechamento. [Teto de pausa](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/turnos.py:433) · [Teste e regra citada](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_ata_com_par_disjunto.py:92) [nao verificado]
- **F4.** A falta aprovada usada pela emissão da 8792 passou a usar `Ausencia.data`. O dublê de empresa do espelho ganhou `pk`. Corrigi a montagem de `escala.alimentacao` em `test_razao_sobra_fechamento.py`, porque é desse auxiliar compartilhado que o teste C11 chama o escritor real e que outros selos de fechamento também dependem. [Ausência na emissão](/home/ronald/wt-codex-par-pelo-turno-004000/app/folha/tests/test_porta_do_export.py:780) · [Campo do modelo](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/models.py:754) · [Empresa do espelho](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_feriado_l097_c11.py:225) · [Auxiliar compartilhado](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_razao_sobra_fechamento.py:89) · [Chamada do C11](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552) [nao verificado]

**Contas esperadas na volta 6**

- **Jornadas distintas.** Movo o início do 12x36 para o dia seguinte antes de inserir o Comercial, liberando a chave única. Pela conta de x_2 itens 1 e 2, espero **480 min** no mesmo dia, com HE e reflexo DSR zerados. Na virada 10/11, espero **0/240 min**, pois o primeiro par de **510 min** excede o teto legado de **480 min**. Na virada 11/12, espero **240/240 min**, inclusive na troca Comercial → 12x36. Gravados e IDs pela porta Django [nao verificado]. [Chave única](/home/ronald/wt-codex-par-pelo-turno-004000/app/escala/models.py:1143) · [Cenários e leitores do teste](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101) [nao verificado]
- **Trecho fechado.** Comparei mensal e diária em `Decimal` com a mesma precisão de duas casas. Pela conta de x_2 item 8, o trecho 19h–01h deve dar **360 min trabalhados** e **180 min noturnos de relógio**, equivalentes a **3,4286 h noturnas legais**, com um turno aberto. A entrada isolada deve manter um turno aberto e zerar trabalhado e noturno. Gravados pela porta Django [nao verificado]. [Publicação do noturno](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/motor_calculo_v2.py:3123) · [Teste](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:174) [nao verificado]

Sete testes sem banco passaram com os dublês do Django em memória. A sintaxe dos seis arquivos e `git diff --check` passaram. A suíte Django, o RED pela lavra e a certificação pelo Code e pelo opus ficam [nao verificado]. [Selos de feriado](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_feriado_l097_c11.py:278) · [Selo C11](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:523) · [Selos do escritor](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_razao_sobra_fechamento.py:128) [nao verificado]

**Mutante F1**

O patch passa em `git apply --check`. Na sonda em memória, ele volta a usar o marco da pendência como fim da base e reproduz o RED esperado de **1 h contra 0 h**, com a ponta ainda em **300 min**. [Partição](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/motor_calculo_v2.py:2151) · [Asserção da lavra](/home/ronald/wt-codex-par-pelo-turno-004000/app/ponto/tests/test_par_pelo_turno_v6_volta2.py:489)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,6 +2151,7 @@
                 if marco is not None:
                     # Com a janela vazia, o marco da pendência preserva a base já medida para a intra.
                     marco_da_ponta = max(e_base, min(marco, s_crua))
+                    s_base = marco_da_ponta
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
         base = _sem_pausas(e_base, s_base, pausas)
         antes = _sem_pausas(e_crua, e_base, pausas)
```

## 14/12 00:40 · sessao 55d43799e2f4 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: cobrir a evidência do dia comum | onde: app/folha/causas.py:67

**BLOQUEIA — 0.** O primeiro bloqueio foi curado no classificador. A ata com 240 minutos, E apagada e S desconhecida dá **1/1, `indeterminado`**. Acrescentar um dia comum furado e sem sinal dá **2/2**, com só esse dia na frase. O segundo foi respondido pelo laço. O JSON de `sem_furo` conserva **0 dispensadas / 1 pendente**, a régua vence a fase em **1/0** e o traço da lista e do lote segue no ESMERIL. `app/folha/tests/test_causas.py:312–350,369–396` · `x_decisao_laco_c4.md:1` · `app/templates/ponto/_fech_linha.html:29–32`

**FILA DO DELTA**

1. **Evidência do dia comum.** Reproduzi em memória um dia furado com casada, órfã, duas pendentes e realizado positivo. Entrou em três fatos, e o realizado ficou implícito no veto à frase. Um dia só com pendência e `missing` também sai da frase, por julgamento ainda aberto. Um dia sem sinal entra se tiver `missing` e estiver fora de CADASTRO. Pode ficar só no contador se a régua decidir. A pendência do comum sem `missing` some da evidência. Ata agregada sem hora, órfã ou realizado segue com o `missing` anônimo. `app/folha/causas.py:51–83,107–124,138–153` · `app/escala/services/leitor_celula.py:218–235`
2. **Mutantes.** `c3d/c3e` retiram os vetos de órfã/pendência, `c3f` conta pontas, `c3h` apaga o marco da evidência, `m03` confunde falta de hora com furo, `m06` inclui CADASTRO, `m09/m10` apagam ou fabricam casada. `n2/n5` adulteram a evidência de pendência; o veto agora é exercitado por `c3e`. Equivalência literal aos patches antigos [nao verificado]. Falta isolar a contagem de **duas pendentes no mesmo dia comum**. Trocar a soma por `bool(pendencia)` passou nos 15 testes do recorte em memória. `app/folha/causas.py:51–78,107–124` · `app/folha/tests/test_causas.py:109–137,254–310,353–367`

- **Contagem e consumidores.** A igualdade dos dicionários é segura aqui. A grade inclui a data, e só `sem_periodo` entra em `cadastro`. O custo é quadrático no pior caso, limitado à janela mensal. Sem parcial, causa, contagens e evidência coincidem com a main do diff. `dias_furo` é nominal e `dias_previstos` inclui CADASTRO. Lista e lote exibem causa e tooltip. O Retrato pode mudar o tipo dos já retidos por `furo_espelho`, e o JSON pode mudar o hash. Pelos caminhos lidos, minutos, valores, retenção e TXT seguem iguais. `app/escala/services/leitor_celula.py:520` · `app/folha/causas.py:43–86,126–181` · `app/ponto/services/fechamento.py:1292–1330` · `app/folha/retrato_folha.py:416–427,1171–1174` · `app/ponto/portas/regen_exportada.py:56–73` · `app/folha/export.py:823–849,1093–1098`
- **Porta e encaixe.** O noturno de banco chama `julgar_celula`, recarrega a ata e confere os 240 minutos lavrados. O anexo registra 179 verdes e falha do noturno na c4. Banco, produção e identidade Git nesta revisão [nao verificado]. No encaixe literal de `sem_ata`, o retorno de parcial **2/0** ainda publica “zero minuto realizado” antes de alcançar a guarda da outra raia. Esse desvio já vinha da c4. Merge [nao verificado]. `app/folha/tests/test_causas.py:471–523` · `app/ponto/services/cartorio.py:2178–2214` · `x_red.txt:1–5` · `app/folha/causas.py:102–106,152–169` · `app/docs/RELATO-ARQUIVO.md:45894`

## 14/12 00:37 · sessao cbd0efd24274 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (REDUZIR) | proximo: retirar os encurtamentos e fechar o lastro da colheita | onde: bin/colher_rc.py:127

O laço disparou: j3 e j11 apontam `bin/colher_rc.py`, com 6 → 7 bloqueios. A redução cabe no diff, com o v2 inteiro. O corte 1515 mudou a ordem das ferramentas e manteve o contrato literal. `x_2_laudo_j3.md:1`, `x_1_laudo_j11.md:1`, `CLAUDE.md:212`, `app/docs/PROMPTS.md:3883`

### Os sete bloqueios

| Achado | Origem, entrada e consequência | Destino |
|---|---|---|
| **L1** | Entrega v2 incompleta. `--encadeia` entrega `--only` ao executor em cada RED e etapa de mutantes. Rótulo inexistente ou alheio pode certificar a prova errada. `bin/acorda.py:197`, `:630`, `:755`, `:771` | **Bloqueia.** Restringir aos módulos enxertados e recusar erro do carregador como prova de queda. |
| **L2** | Regressão da transição v2. `colher_rc.py --transicao-de` recebe cada troca explícita. Após TRAVA, pode recuperar recibo antigo do mesmo SHA e abrir B, ou abrir C com `laudo_achado` e rc 0. O cenário sem `DEVOLVIDO` prévio foi sondado em memória. `bin/colher_rc.py:127`, `:139`, `:191`, `bin/tests/test_colher_rc.sh:802` | **Bloqueia.** Uma identidade e um veredito na origem. |
| **L5** | Regressão da limpeza nova. O executor cria uma cópia por prova e o cron tenta recolher sobras a cada minuto. Colisão de derivado ou caminho reutilizado pode apagar a ref em uso ou uma cópia alheia. `bin/acorda.py:685`, `:715`, `:739`, `app/config/crons.py:346` | **Bloqueia.** Provar posse antes de apagar. Pasta vazia isolada é resíduo; tratar na mesma criação. |
| **L6** | A classificação errada de base inválida é herdada. A volta v2 a expõe por lançador com SHA sintaticamente válido e base ausente. Falta de montagem e timeout também chegam como rc 1 pela bateria. Pior efeito: devolução como falha de teste sem teste julgado. `bin/acorda.py:139`, `bin/volta_intermediaria.sh:28`, `:65`, `bin/tests/test_suite_impacto.py:850`, `bin/suite_impacto_host.sh:17`, `:40` | **Bloqueia no caminho v2.** Classificar na origem e preservar o rc pela volta. |
| **J6** | Regressão do encurtamento. A bateria chama o selo e o pai ignora o `wait` de cada fatia. Pode dar verde com filho morto após a última linha ou caso que só devolveu erro. Aceitar qualquer `FALHA` como morte é herdado segundo o laudo. `bin/tests/test_codex_pergunta.sh:1656`, `:1673`, `:1687` | **Retirar o encurtamento.** Fila própria para o saldo herdado. |
| **J9** | Regressão do encurtamento. O selo escreve o brief antes do CLI e para o mutante na primeira `FALHA`. Uma falha de montagem pode contar como morte. Na sonda, ocorreu em memória. Escritor residual em execução real [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:169`, `:738`, `:2269` | **Retirar o encurtamento.** A bateria volta a usar o selo da base. |
| **Host** | Entrega obrigatória pendente e desvio novo em C. Cada C chama `suite.sh` direto e contorna a bateria do `pre-opus`. Pode entregar verde à sessão sem o host julgado. No pouso falta a prova da árvore final. `bin/acorda.py:46`, `bin/suite.sh:256`, `:821`, `.claude/skills/suite-e-pistas/SKILL.md:20` | **Bloqueia.** Usar a porta de inteira que já chama a bateria. |

As frequências acima são das portas. Incidência real dos defeitos e aceite do v2 em 2 h [nao verificado]. Para a ferramenta, o PRINCÍPIO bloqueia regressão, bug provado na fatia e entrega obrigatória pendente. A fila recebe saldo fora do marco. Sonda em memória só desce se o censo demonstrar ausência de produtor; dúvida bloqueia. `CLAUDE.md:162`, `:175`

### O que pode pousar junto

O conjunto é **porta limpa + juiz único + RED/mutantes/volta + colheita/espera pela mesma identidade + B/C com decisão da sessão + regra de despacho e selos funcionais**. Preserva mão única/`NAO SEI`, LIMITE, vencimento de novos GOs, etapas em voo e B3 no merge. O pronto pede `armadas > 0`, `LANCADO > 0` e cadeia real até a devolução em 2 h. O rito de pouso desse conjunto ainda está pendente. `app/docs/BACKLOG.md:2539`, `x_6_avais.txt:1`, `x_6_avais.txt:2`, `.claude/skills/raias-e-pouso/SKILL.md:68`

Saem por inteiro as otimizações j6–j9: o executor fatiado de `test_codex_pergunta.sh`, preservando seus casos v2, e os deltas de desempenho de `test_codex_n_vagas.sh`, `test_b3_solta_sozinho.sh` e `test_censo_antes_da_vaga.sh`. Ficam os selos da base, inclusive 420 s apenas para o censo. J6 e j9 enfraquecem o **veredito**. J7 exige rc de cada lote e morte pelo motivo esperado. J8 exige livro e `FIM`. Equivalência integral de casos e mutantes com a main [nao verificado]. Enquanto o v2 aguarda, a F1 segue como registrada e a F2 segue congelada. `bin/tests/test_codex_pergunta.sh:1646`, `:1687`, `bin/tests/test_censo_antes_da_vaga.sh:2269`, `bin/tests/test_codex_n_vagas.sh:1410`, `:1422`, `bin/tests/test_b3_solta_sozinho.sh:1629`, `app/docs/BACKLOG.md:1524`, `:2538`

### Portão de host

Os 11 vermelhos coincidem em **rc** no dado. Para invocar o 0010 enquanto vigente, cada selo precisa dos dois SHAs, mesma montagem, dois rc, saídas idênticas byte a byte e `--name-status --no-renames` com censo fechado por arquivo:linha. A bateria completa é devida na montagem e no SHA de pouso, com inteira certificada, opus final, `APROVA-DIFF` e B3 no merge. As provas exigidas para os 11 [nao verificado]. O `test_disjuntor` fez 645 s na base e 661 s na j9 sem o teto. Atribuir os 16 s à obra [nao verificado]. `x_8_bateria.txt:2`, `:15`, `:20`, `app/docs/PROMPTS.md:3614`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `:23`, `CLAUDE.md:301`

**Há caminho escrito:** curar a dívida na base e fazer o selo inteiro caber em 300 s, com os mesmos casos e mutantes, pela dona da dívida. Depois, repetir o rito na árvore de pouso. O 0010 exclui rc 124; o 0612-2210 só nomeia dois testes; o 0715 nomeou três outros selos. A extensão que incluiu `test_disjuntor` valeu só para o comboio. O registro diz que o censo acima de 300 s preservava a dispensa nominal até o prazo, em divergência com a leitura de expiração da j11. Isso não dá cobertura ao `test_disjuntor` nesta obra. `app/docs/BACKLOG.md:1193`, `app/docs/PROMPTS.md:3613`, `:3614`, `:3880`, `app/docs/CORTES.md:674`, `app/docs/RELATO.md:4273`

Se a escolha for pousar **antes** dessa cura, a pergunta ao Ronald é: **A)** esperar a base e o selo abaixo de 300 s, adiando o pouso; **B)** dar `!` nominal para o SHA do pouso, com prova integral separada do `test_disjuntor`, aceitando o custo da exceção e mantendo a dívida. Os cortes acima não autorizam B para esta obra. `CLAUDE.md:189`, `:199`, `app/docs/PROMPTS.md:3614`, `:3880`

### Decisões fechadas da próxima volta

Pelo despacho vigente, **Codex constrói `bin/` comum; Opus constrói a pétrea e seus selos mistos**, pois a obra abriu em 05/12. `CLAUDE.md:274`, `:297`, `bin/codex_pergunta.sh:312`, `app/docs/RELATO.md:5013`

- **L1 — Codex** em `bin/acorda.py`, **Opus** em `bin/tests/test_acorda.sh`. Usar a descoberta da suite e exigir os módulos exatos nas duas provas. **RED:** sufixo inexistente com `_FailedTest` não libera a etapa seguinte. **Mutante:** restaurar o aceite por prefixo. `bin/suite.sh:319`, `bin/acorda.py:630`, `:755`, `bin/tests/test_acorda.sh:1247`
- **L2 — Codex** em `bin/colher_rc.py`, `bin/acorda.py`, `bin/rc_sem_colher.py`; **Opus** em `bin/tests/test_colher_rc.sh` e `bin/tests/test_rc_sem_colher.sh`. Sob a trava existente, usar o mesmo juiz de SHA, publicação, mtime do gatilho e motivo verde. Vincular a TRAVA legítima à devolução na trilha existente. Sem vínculo, devolver à sessão. **RED:** A vencida → TRAVA pela colheita, antes do cron → B com recibo antigo do mesmo SHA deve recusar; C com `achado` também. **Mutante:** voltar a buscar o último `LANCADO` da obra. `bin/colher_rc.py:127`, `:229`, `bin/acorda.py:322`, `:370`, `bin/rc_sem_colher.py:325`, `bin/tests/test_colher_rc.sh:785`
- **L5 — Codex** em `bin/acorda.py`, **Opus** em `bin/tests/test_acorda.sh`. Usar o nome da prova no commit derivado para tornar o SHA exclusivo, registrar sob a trava existente antes de criar a pasta e só remover a worktree registrada com o HEAD esperado. Apagar a ref pelo valor esperado. **RED:** encerrar uma prova concorrente e recolher um registro com caminho reutilizado, preservando a outra ref e a outra cópia. **Mutante:** retirar a conferência do HEAD. `bin/acorda.py:685`, `:715`, `:739`, `bin/suite.sh:636`
- **L6 e C — Codex** em `bin/acorda.py`, `bin/volta_intermediaria.sh`, `bin/suite.sh`, `bin/suite_impacto.py`, `bin/suite_impacto_host.sh` e selos da volta/impacto; **Opus** no caso de cadeia em `bin/tests/test_acorda.sh`. **L6 RED:** base inválida, montagem ausente e timeout saem como infra pela volta real. **Mutante:** colapsar timeout em 1. **C RED:** host vermelho impede a inteira de emitir verde. **Mutante:** chamar `suite.sh` direto novamente. `bin/volta_intermediaria.sh:28`, `:51`, `bin/suite.sh:277`, `bin/suite_impacto.py:302`, `bin/suite_impacto_host.sh:17`, `bin/tests/test_suite_impacto.py:850`
- **Recorte — Opus** em `bin/codex_pergunta.sh`, `.claude/skills/codex-e-agentes/SKILL.md` e `bin/tests/test_codex_pergunta.sh`, mantendo só o v2 funcional. **RED:** despacho válido arquiva a mensagem e arma a cópia limpa pela porta real. **Mutante:** trocar `mv` por `cp`; o selo acusa a mensagem que sobrou. `bin/codex_pergunta.sh:652`, `bin/tests/test_codex_pergunta.sh:1639`, `.claude/skills/codex-e-agentes/SKILL.md:79`

**DECIDIDO PELA LEI: REDUZIR ESCOPO ao contrato v2, com pouso condicionado às provas da árvore final.** `CLAUDE.md:162`, `:175`, `:212`, `app/docs/PROMPTS.md:3883`

## 14/12 00:32 · sessao c4b1a49f8ebe · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir o lastro das fases e comprovar a bateria no SHA de pouso | onde: bin/colher_rc.py:127

**BLOQUEIA**

1. **L1 — RED e mutantes.** A descoberta passou a usar a régua da suite, mas o RED aceita qualquer sufixo de classe ou método. Em memória, um rótulo inexistente passou e a saída `Ran 1` / `FAILED (errors=1)` do carregador foi aceita como queda. Mutantes aceitam `--only` alheio aos testes enxertados. Os casos 34–35 cobrem outros rótulos e a mutação de teste. `bin/suite.sh:319`, `bin/acorda.py:630`, `bin/acorda.py:753`, `bin/acorda.py:771`, `bin/tests/test_acorda.sh:1247`
2. **L2 — recibo de outra volta pela colheita real.** Em memória, `_prepara` recusou A vencida → B, aceitou A vencida → TRAVA com `--transicao-de` e então aceitou TRAVA → B pela volta antiga do mesmo SHA. A edição manual chega ao mesmo ramo. O RED atual grava `DEVOLVIDO` antes da TRAVA. Outra variante aceita abrir C com `laudo_achado` e rc 0, pois confere o caminho do recibo sem exigir o motivo verde. `bin/colher_rc.py:127`, `bin/colher_rc.py:139`, `bin/colher_rc.py:191`, `bin/tests/test_colher_rc.sh:785`, `app/docs/BACKLOG.md:2539`
3. **L5 — limpeza pode atingir prova alheia.** A prova cria `refs/acorda/prova/<nome>` após `mkdir` e `flock`. O `finally` apaga a ref de pista, a cópia e o registro. Após morte, a passagem lê o registro e tenta o mesmo sob flock. KILL antes do registro deixa pasta vazia sem leitor. Duas provas do mesmo derivado podem compartilhar `refs/pista/<sha>` e uma apagar a ref enquanto a outra ainda a usa. Um registro residual também autoriza remover uma cópia que reutilizou o caminho, sem conferir seu HEAD. A retenção automática só remove `codex_ws` de nome hexadecimal e protege worktrees registradas. `bin/acorda.py:674`, `bin/acorda.py:685`, `bin/acorda.py:715`, `bin/acorda.py:739`, `bin/suite.sh:636`, `bin/retencao_disco.py:207`, `bin/retencao_disco.py:535`
4. **L6 — infra ainda sai 1 por portas reais.** A tabela corrigiu suite 2 e Ruff/Docker 125. Base inválida chega pelo lançador e `git diff` falho vira `ruff_rc=1`, ainda exigido pelo selo. Host sem montagem ou atingido pelo timeout também retorna 1, inclusive pelo seletor da volta do meio. `bin/acorda.py:139`, `bin/volta_intermediaria.sh:28`, `bin/volta_intermediaria.sh:65`, `bin/tests/test_suite_impacto.py:847`, `bin/suite_impacto_host.sh:17`, `bin/suite_impacto_host.sh:40`, `bin/suite_impacto.py:302`
5. **J6 — fatia morta pode passar.** O livro rejeita item ausente ou repetido, mas o pai descarta todo rc de `wait`. Uma fatia morta após a última linha passa com o livro completo. Um caso que só retorna erro também pode ganhar zero falhas, pois o livro mede apenas `_falha`. O mutante é aceito por qualquer `FALHA`, limitação herdada. Raiz, wrapper, repo e vagas são próprios de cada fatia. `bin/tests/test_codex_pergunta.sh:1651`, `bin/tests/test_codex_pergunta.sh:1673`, `bin/tests/test_codex_pergunta.sh:1684`
6. **J9 — montagem pode contar como morte.** Em memória, falha na escrita do brief seguida de recusa do CLI virou uma única `FALHA` e acionou a parada. `PREPARO`, `EXECUTOR` e rc fora do contrato anteriores ainda reprovam quando registrados. Os posteriores ficam cortados. O DEBUG desarma ao voltar a `_familia` e a marca de um subshell não sobe ao pai na sonda. A restauração confere árvore e repo, mas não espera um escritor residual. Os seis filhos explícitos têm `wait`. A garantia com filho residual fica [nao verificado]. Os 401 s informados excedem a meta de 330 s. A folga de 19 s sob carga maior fica [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:169`, `bin/tests/test_censo_antes_da_vaga.sh:738`, `bin/tests/test_censo_antes_da_vaga.sh:1852`, `bin/tests/test_censo_antes_da_vaga.sh:2218`, `bin/tests/test_censo_antes_da_vaga.sh:2235`, `bin/tests/test_censo_antes_da_vaga.sh:2270`, `x_j9_brief.md:13`, `bin/suite_impacto_host.sh:14`
7. **Host — falta o portão do pouso.** A fase C chama `suite.sh` direto e seu caminho `pre-opus` passa fora da bateria exigida pela skill. A comparação dos 16 também deixa de fora selos tocados, entre eles `test_censo_antes_da_vaga`, `test_codex_n_vagas`, `test_b3_solta_sozinho` e `test_codex_pergunta`. Faltam bateria completa na montagem e no SHA do pouso, e, para cada vermelho invocado, os dois SHAs, rc e saída idênticos byte a byte, mais `--name-status --no-renames` e censo por arquivo:linha provando que o diff não toca o que o selo lê. O aval de base exclui rc 124. A 0715 era nominal a três selos e expirou com SELOS-LENTOS. Seguem devidos inteira certificada, opus final, APROVA-DIFF e B3. `bin/acorda.py:46`, `bin/suite.sh:256`, `bin/suite.sh:821`, `.claude/skills/suite-e-pistas/SKILL.md:20`, `CLAUDE.md:146`, `CLAUDE.md:301`, `app/docs/CORTES.md:674`, `app/docs/PROMPTS.md:3614`, `app/docs/BACKLOG.md:1193`, `app/docs/BACKLOG.md:1524`, `x_j10_bateria.txt:19`

**FILA**

1. **Base.** Os 11 vermelhos comparados são dívida da base pelo dado fornecido. `test_disjuntor` já excedia 300 s na base, com 645 s contra 661 s na j9. Uma rodada por lado não atribui os 16 s à obra. Os três `rmdir` estão guardados e o recorte posterior ficou verde. `x_j10_bateria.txt:2`, `x_j10_recorte.txt:1`, `bin/tests/test_acorda.sh:902`, `bin/tests/test_acorda.sh:1295`, `bin/tests/test_volta_intermediaria_rc.sh:36`
2. **Concorrência herdada.** `lanca.lock` serializa a ACORDA. Dois construtores da mesma obra em cópias distintas podem substituir `construindo`, e o primeiro pode commitar antes de descobrir a troca. Depois de `LANCADO` sem recibo, não há relançamento. Após 180 s a espera acusa `sem_executor`, salvo se enxergar job ou lease da obra, inclusive alheio à etapa. `bin/codex_pergunta.sh:610`, `bin/codex_pergunta.sh:1198`, `bin/acorda.py:513`, `bin/rc_sem_colher.py:395`, `bin/rc_sem_colher.py:693`
3. **Trilha parcial herdada.** Uma cauda sem `\n` derruba a passagem da ACORDA e é ignorada pelo leitor da espera. `bin/acorda.py:526`, `bin/rc_sem_colher.py:311`

**Demais conferências**

- **L3/L4.** Espaço extra, tab e espaço final foram recusados nos dois caminhos em memória. Os 180 s limitam cada novo GO desde a publicação. Leio “em voo preserva” como permissão para colher a etapa já lançada, sem prazo para matar a cadeia inteira. A sonda aceitou conclusão tardia. Troca de plano antes do GO é revalidada por SHA, mtime e passo. `bin/acorda.py:171`, `bin/acorda.py:238`, `bin/acorda.py:333`, `bin/acorda.py:562`, `app/docs/BACKLOG.md:2539`
- **Campos e wrapper.** A porta escreve `estado`, `quem`, `travada por`, `lanca`, `sha` e `cadeia`. A colheita instala o candidato e ACORDA/espera usam `_plano`. O executor publica `rc=N`; ACORDA lê o início e a lista usa regex mais permissiva e o mtime para a marca V6. `_registra` escreve hora, evento, autor, rc, lançador, geração e detalhe. ACORDA deduplica devolução por publicação. A espera lê reservas, a prova anterior a `pid=` e a devolução por obra/rc. `JUIZ-FECHADA` e `PROIBIDOS` seguem iguais no delta. A checagem de lançador no GO saiu, deixando entrada e rearme. A skill promete identidade que o fallback da colheita não garante. `bin/codex_pergunta.sh:292`, `bin/codex_pergunta.sh:585`, `bin/codex_pergunta.sh:601`, `bin/codex_pergunta.sh:1072`, `bin/colher_rc.py:163`, `bin/colher_rc.py:237`, `bin/acorda.py:252`, `bin/acorda.py:376`, `bin/acorda.py:478`, `bin/acorda.py:526`, `bin/rc_sem_colher.py:228`, `bin/rc_sem_colher.py:313`, `.claude/skills/codex-e-agentes/SKILL.md:81`
- **J5/J7/J8.** No pipe em memória, J5 recompôs `0.40`, o leitor velho perdeu o `0` e `EXECUTOR` foi rejeitado como rc. O wrapper tem outras leituras com prazo que falham ao cortar, e o `select` da ACORDA só protege a chegada do primeiro byte. Em J7, os cinco shims chegam pelos casos que os armam, `_CONFS` usa conteúdo inteiro e reposiciona `main`, e os oito lotes mantêm guarda e inventário 57/88. A espera com fd aberto durou o prazo no processo e no subshell. fd inválido ou EOF permite giro limitado pelos contadores. A segunda medida de J7 fica [nao verificado]. Em J8, caso, controle e mutantes ficam juntos, as auto-provas ficam na fatia 0 e o pai exige livro e `FIM` com rc 3. `$1=bin/` segue só com casos, sem chamador externo localizado. O RED da máscara velha está no relato da j6. Dependência cruzada entre todos os casos fica [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:535`, `bin/tests/test_censo_antes_da_vaga.sh:2202`, `bin/codex_pergunta.sh:512`, `bin/acorda.py:401`, `bin/tests/test_codex_n_vagas.sh:108`, `bin/tests/test_codex_n_vagas.sh:185`, `bin/tests/test_codex_n_vagas.sh:319`, `bin/tests/test_codex_n_vagas.sh:355`, `bin/tests/test_codex_n_vagas.sh:1413`, `bin/tests/test_b3_solta_sozinho.sh:1630`, `bin/tests/test_b3_solta_sozinho.sh:1679`, `bin/tests/test_b3_solta_sozinho.sh:1756`, `bin/tests/test_b3_solta_sozinho.sh:1979`

Fiz sondas em memória e `bash -n`. Selos integrais nesta leitura, `x_volta.txt`, censo completo de órfãos e aceite real em 2 h ficam [nao verificado].

## 14/12 00:28 · sessao c48ffbc4141b · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar os REDs Django e conferir os mutantes | onde: app/manage.py:11

Implementei as dez decisões combinadas. A sintaxe dos arquivos e a aplicação dos dez patches passaram na checagem local. Quatro selos sem banco passaram. O teste Django parou no import de `django.core`, antes de acessar banco. Os REDs pelas portas, a suíte e os resultados em produção ficam [nao verificado]. `app/manage.py:11` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15` · `app/ponto/tests/test_feriado_l097_c11.py:345`

### Decisões e provas

| Decisão | Mudança, leitores e contraexemplo |
|---|---|
| **A1/A2** | O agrupamento de HE recebe a identidade da jornada e a herança respeita o dia julgado nas duas bordas da fatia. O DSR lê as faixas do grupo e o dia publicado. A sonda isolada reproduziu `120/120 → 0/0` no mesmo dia, `0/240` na virada 10/11 com o primeiro par acima do teto legado e `240/240` na 11/12. O RED inclui Comercial → 12x36. C37 com os dois pares dentro da janela continua como controle. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3137` · `app/ponto/motor_calculo_v2.py:3232` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` |
| **A3** | O fechamento e o espelho carregam a borda de 26 h, e a fatia elegível recebe a saída. A sonda do juiz fechou 26 h e separou 26 h + 1 s. O RED confere os IDs no espelho e o crédito no mensal e no `DiaPago`, inclusive na competência seguinte. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:886` · `app/ponto/services/espelho.py:1074` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:142` |
| **A4** | A janela noturna da jornada alcança os trechos creditados e o split das faixas. A sonda isolada passou de 420 para 600 min de relógio, com 120/60 min de HE noturna. O RED também pede 420 min com a prorrogação desligada. Mensal e `DiaPago` leem a publicação do motor. `app/ponto/motor_calculo_v2.py:1200` · `app/ponto/motor_calculo_v2.py:3146` · `app/ponto/services/fechamento.py:1249` · `app/ponto/services/dia_pago.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:157` |
| **A5** | O C9 pendente com dobra usa o marco do juiz quando a janela deixa a base na saída bruta. A sonda isolada publicou 300 min de ponta, com 540 trabalhados e HE 0/0. O espelho transporta as pontas para a Gestão. O caso autorizado continua coberto pelo teste de 8 h de HE100. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/janela_he.py:203` · `app/ponto/services/he_pendente_lavrado.py:99` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:185` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454` |
| **A8** | O escritor de noturno recebe os minutos do trecho fechado creditado no turno aberto. A sonda isolada passou de zero para 180 min noturnos sobre 360 trabalhados. O RED confere mensal e `DiaPago` e cobre a entrada aberta sem trecho fechado. `app/ponto/motor_calculo_v2.py:3121` · `app/ponto/services/dia_pago.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:173` |
| **A6/B1** | O fechamento lê o `None` antes da lavra, conserva mensal e `DiaPago`, registra motivo, batidas e escala na Pauta DP e segue para o próximo colaborador. O RED usa o POST, uma lavra anterior de 8 h, outro colaborador apto e `{}` como controle gravável. `app/ponto/services/fechamento.py:1018` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61` · `app/ponto/views.py:1250` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:199` |
| **B2** | A testemunha exige o dia exato no `DiaPago`, base publicada e estado respondido. POST, registro e regerador leem o mesmo veto. O RED usa outro colaborador com lavra em dia diferente, aceita HE zero quando o dia correto chega e cobre a recusa tardia no POST. A sonda isolada do leitor cobriu base e estado ausentes. A produção espontânea desses dois campos ausentes pela porta inteira fica [nao verificado]. `app/folha/porta_export.py:374` · `app/folha/views.py:231` · `app/folha/models.py:186` · `app/folha/management/commands/regerar_txt_dominio.py:102` · `app/folha/tests/test_porta_do_export.py:806` |
| **B3** | O veto usa a testemunha e o formato do TXT. O montador continua emitindo o dia decidido da 8792. O teste passa a exigir um dia de falta aprovada com zero horas e confere o registro de HE quando a diária tem valor divergente. `app/folha/porta_export.py:1489` · `app/folha/export.py:850` · `app/folha/tests/test_porta_do_export.py:773` |
| **B4** | A revogação elegível toma Empresa antes de Colaborador. A porta relavra fechamento e Gestão no mesmo ato. O RED usa `lavrar_he_pendente --apply` com 30 min frente ao limite de 20. O selo legado cobre a ordem da guarda da 09. `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:562` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:236` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:31` |
| **B5** | A Gestão pergunta por entrega ou pagamento sob a trava de Empresa antes da revisão e reconfirma antes de publicar. O RED pede novembro explicitamente, conserva a foto de 20 min com TXT vigente ou só holerite publicado e pede 21 min na abertura. A corrida com o publicador de holerite fica [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:190` · `app/ponto/services/he_pendente_lavrado.py:237` · `app/ponto/management/commands/lavrar_he_pendente.py:38` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:249` · `app/holerite/management/commands/processar_lote_holerite.py:131` |
| **B6** | A aprovação individual relê o mensal sob a trava da entrega. Em aberto, grava status, autor e data da aprovação. O RED intercala POST, recálculo e regerador e pede 2 h no mensal, na diária e no TXT. `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1669` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:281` |

A sonda de A2 também mostrou que a versão antiga pode atribuir os dois pares a outubro quando o primeiro fecha abaixo do teto. A prova 10/11 usa o primeiro par acima do teto, como na triagem. A divisão de dois pares curtos foi medida entre duas competências elegíveis, 11/12. `app/ponto/turnos.py:1492` · `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:100`

Atualizei o teste que exigia o veto monetário de B3 e a alimentação simulada de dois selos de transação para as novas leituras de elegibilidade e entrega. `app/folha/tests/test_porta_do_export.py:773` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:99` · `app/ponto/tests/test_feriado_l097_c11.py:410`

### Mutantes

**A1/A2** — deixa o contexto emprestar o dia e restaura a chave diária. Na sonda, volta a juntar duas jornadas do mesmo dia e a concentrar os 480 min da virada curta na 11. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3137`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2941,3 +2941,3 @@
                         mesmo_turno = identidade is not None and identidade == _prev_identidade
-                        if not par_de_contexto or mesmo_turno:
+                        if True:
                             if data_jornada != _prev_dj or mesmo_turno:
@@ -3136,3 +3136,3 @@
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    grupos.setdefault((dia, None), []).append(p)
             for (dia, _), pares in grupos.items():
```

**A3** — restaura a borda de um dia na carga e no filtro da fatia. A saída de 26 h fica fora. `app/ponto/janelas.py:12`

```diff
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -16,3 +16,3 @@
     inicio = datetime.datetime.combine(ini - MARGEM_BATIDAS_APURACAO, datetime.time.min)
-    if he_por_jornada:
+    if False:
         from ponto.turnos import ENVELOPE_FECHO_SEGUNDOS
```

**A4** — devolve a janela a cada par. A sonda volta a 420 min noturnos e ao split noturno 0/0 no segundo par. `app/ponto/motor_calculo_v2.py:3146`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3141,11 +3141,2 @@
                 janelas = None
-                if self.prorrogacao_noturna_pos5h and len(pares) > 1:
-                    trechos = _uniao_de_trechos(
-                        trecho for p in pares for nome in ('base', 'cauda') for trecho in p.particao_do_par[nome])
-                    if trechos:
-                        janelas = _janelas_noturnas_unidas(trechos[0][0], trechos[-1][1], True)
-                        for p in pares:
-                            self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if p.minutos_extra_100_feriado:
-                                self._escrever_dobra_do_dia([p], janelas=janelas)
                 if not self.eh_feriado(dia):
```

**A5** — volta a encerrar a base na batida bruta com janela vazia. A ponta de 300 min some na sonda. `app/ponto/motor_calculo_v2.py:2142`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2143,10 +2143,2 @@
         e_crua, s_crua = periodo.entrada, periodo.saida
-        if periodo.he_retida_c9 and not autorizado and s_base == s_crua:
-            c9 = periodo.c9
-            if self._feriado_dobra_no_dia(c9['data_turno']):
-                from ponto.janela_he import marco_de_saida
-
-                marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-                if marco is not None:
-                    s_base = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

**A8** — suprime a publicação do noturno no turno aberto. A sonda conserva os 360 min trabalhados e volta a zero de noturno. `app/ponto/motor_calculo_v2.py:3121`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3119,4 +3119,2 @@
                 _abs[0].minutos_fora_janela = float(_fora_a)
-                if self.he_por_jornada:
-                    self._escrever_noturnas(_abs[0], None, None, relogio_creditado=_noturno_a)
                 # O credito do dia aberto leva a soma das bases dos pares fechados e o marco do ultimo
```

**A6/B1** — trata a falha como mapa vazio e deixa a lavra avançar. `app/ponto/services/fechamento.py:1018`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1017,3 +1017,3 @@
             continue
-        if grava and passagem_he and _ap.foto_he is None:
+        if grava and passagem_he and (_ap.foto_he or {}) is None:
             from pautas.management.commands.pauta_pago_x_devido_exportada import avisar_consulta_he_indisponivel
```

**B2** — aceita qualquer dia lavrado no mês como prova da publicação. `app/folha/porta_export.py:374`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -379,2 +379,4 @@
         return 'apuração da HE sem resposta'
+    if dias_lavrados:
+        return ''
     dias = autoridade.resultado.dia_da_jornada or {}
```

**B3** — restaura o veto da 8792 reconstruída com `horas_falta > 0`. `app/folha/porta_export.py:1516`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1516,2 +1516,16 @@
         return 'TXT recusado: registro sem rubrica reconhecida.'
+    from folha.export import classificar_export, partes_da_linha
+    from ponto.models import DiaPago
+
+    itens = classificar_export(empresa, mes, ano)
+    colaboradores = {i['codigo_dominio'].zfill(10): i['colaborador_id'] for i in itens}
+    for linha in linhas:
+        registro = partes_da_linha(linha)
+        if registro['reg'] == '10' and registro['rubrica'] == '8792':
+            faltas = DiaPago.objects.filter(
+                colaborador_id=colaboradores.get(registro['matricula']), mes=mes, ano=ano,
+                versao='motor', tipo=DiaPago.TIPO_DIA, horas_falta__gt=0,
+            ).count()
+            if faltas != registro['valor']:
+                return 'TXT recusado: rubrica 8792 diverge da lavra.'
     return ''
```

**B4** — reserva a precedência da trava de Empresa à guarda histórica. `app/ponto/portas/he.py:162`

```diff
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -162,7 +162,2 @@
             guardada = (mes, ano) in GUARDA_COMPETENCIA
-            if revogacao and not guardada:
-                from ponto.services.fechamento import tem_fatia_com_he_por_jornada
-
-                guardada = tem_fatia_com_he_por_jornada(
-                    colaborador.empresa, mes, ano, colaborador_id=colaborador.pk)
             if guardada:
```

**B5** — veta apenas TXT entregue. O caso pago sem TXT volta a publicar a foto. `app/ponto/services/he_pendente_lavrado.py:201` · `app/ponto/services/he_pendente_lavrado.py:242`

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -191,3 +191,3 @@
     """Revê as recusas em atos individuais e mede a foto final sob a trava do retrato."""
-    from folha.export import travar_entrega
+    from folha.export import competencia_entregue, travar_entrega
     from ponto import janelas
@@ -200,3 +200,3 @@
             travar_entrega(empresa.pk)
-            if competencia_entregue_ou_paga(empresa.pk, mes, ano):
+            if competencia_entregue(empresa.pk, mes, ano):
                 return None, None
@@ -237,7 +237,6 @@
 def _publicar_lote(empresa, mes, ano, ini, fim, revogadas):
-    from folha.export import travar_entrega
-    from ponto.services.fechamento import competencia_entregue_ou_paga
+    from folha.export import competencia_entregue, travar_entrega
 
     travar_entrega(empresa.pk)
-    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue(empresa.pk, mes, ano):
         return None, None
```

**B6** — restaura o `save()` inteiro do mensal carregado antes do recálculo e da entrega. `app/ponto/services/fechamento.py:1669`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1669,26 +1669,8 @@
 def aprovar(fechamento, *, por):
-    """Carimba a aprovação individual sobre o mensal relido sob a trava de entrega."""
-    from django.db import transaction
-
-    from folha.export import travar_entrega
-    from ponto.models import FechamentoMensal
-
-    empresa_id = fechamento.colaborador.empresa_id
-    with transaction.atomic():
-        if empresa_id:
-            travar_entrega(empresa_id)
-        atual = (FechamentoMensal.objects.select_for_update(of=('self',)).select_related('colaborador__empresa')
-                 .filter(pk=fechamento.pk).first())
-        if atual is None or atual.colaborador.empresa_id != empresa_id:
-            return None
-        if (empresa_id and competencia_entregue_ou_paga(empresa_id, atual.mes, atual.ano)
-                and tem_fatia_com_he_por_jornada(atual.colaborador.empresa, atual.mes, atual.ano,
-                                                  colaborador_id=atual.colaborador_id)):
-            return None
-        if atual.status != 'aprovado':
-            atual.status = 'aprovado'
-            atual.aprovado_por = por
-            atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
-        return atual
+    """Carimba a aprovação individual sobre o objeto carregado pela view."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
```

## 14/12 00:23 · sessao d8f86337996e · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte PostgreSQL e os quatro mutantes, seguido da verificação Opus | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:629

- **K1–K2 · Admin.** Cada tentativa usa uma chamada à trava global para reunir o dono atual, o novo dono e os donos e linhas dos Chamados ligados pelos dois vínculos, inclusive fechados. A edição também inclui a origem proposta no formulário. Se a releitura amplia o conjunto, o savepoint é desfeito e a operação tenta uma segunda vez. Se o conjunto cresce de novo, a transação é desfeita e o operador recebe uma mensagem de erro pelo `message_user` padrão, com redirecionamento. [Conjunto e tentativas](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/admin.py:33) · [Mensagem e portas do admin](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/admin.py:68)
- **K3 · DP.** A conferência ficou na rejeição. Se a justificativa relida pertence a outro dono, a porta retorna `None` antes de gravar ou disparar aviso. O lote conta zero rejeições para o item. A avulsa usa o mesmo retorno e as portas de batida podem seguir sem exceção. Aprovação e materialização conservam o contrato de `travar_origem_antes`. [Trava e retorno](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/justificativa.py:112) · [Rejeição](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/justificativa.py:339) · [Contagem](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/views.py:1981) · [Batida sincronizada](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/entrada_sincronizada.py:46) · [Triagem](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/triagem_batida.py:608)
- **K4–K5 · Push.** No callback pós-commit, o Web Push sai primeiro em autocommit. O FCM relê o token e despacha sob a trava do colaborador. Cada canal registra sua própria falha. As duas APIs limpam o token com um `UPDATE` na linha do dono antigo. A trava global com apenas o ID trava essa mesma linha, então a transferência espera o despacho ou deixa o token vazio antes da releitura. O callback também atende à abertura, à agregação e à âncora de disputa. [Callback](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:1948) · [Abertura e agregação](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:686) · [Âncora](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:1426) · [API](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/views.py:2424) · [API core](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/views_core.py:995) · [UPDATE](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/colaboradores/services/colaborador.py:164) · [Trava de linha](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/models.py:3201) [nao verificado]

**K6–K7 · Asserções que devem derrubar os mutantes**

| Mutante | Teste e asserção | [nao verificado]
|---|---|
| [01 · Remove o ponteiro inverso do conjunto do admin](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/01-admin-sem-ponteiro-inverso.patch:8) | Exclusões cruzadas exige que a segunda espere pelos dois donos. O teste de dois crescimentos exige dois conjuntos sucessivos e a mensagem de erro. [Exclusões](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:662) · [Dois crescimentos](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:704) | [nao verificado]
| [02 · Remove a conferência do dono no DP](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/02-dp-sem-conferencia-do-dono.patch:8) | Troca de dono na entrada do DP exige zero rejeições, justificativa pendente e nenhum aviso. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:726) | [nao verificado]
| [03 · Usa o token da instância capturada](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/03-fcm-token-capturado.patch:11) | Transferência entre commit e callback exige `messaging.send.assert_not_called()`. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_api_e_push.py:244) | [nao verificado]
| [04 · Despacha depois de soltar a trava](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/04-fcm-fora-da-trava.patch:11) | Transferência durante o despacho exige espera no `UPDATE` de `Colaborador` e a trava do destinatário registrada durante `messaging.send`. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_api_e_push.py:270) | [nao verificado]

**Verificação local.** Passaram 10 testes sem banco, a catraca estática de travas com `unittest.TestCase` no lugar de `django.test`, e `git apply --check` nos quatro patches. Os controles com doubles falharam sob cada mutante. A suíte PostgreSQL, os REDs de integração, a certificação dos mutantes e os efeitos em produção ficam **[nao verificado]**. [Testes sem banco](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:23) · [Catraca](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/tests/test_e1_v7_catracas.py:385) [nao verificado]

## 14/12 00:13 · sessao 06d682550dce · DP-LOTE-SEM-TRAVA · leitura · origem=Code

RESUMO: achado (REDUZIR) | proximo: recortar o lote, fechar as corridas do admin e retirar o FCM do repasse | onde: app/ponto/admin.py:28

**C9, admin.** A exclusão individual e a ação em massa são chamadas por staff autorizado. A main fazia o `SET_NULL` sem a trava antecipada que cria o ciclo entre exclusões cruzadas. A troca de dono já era possível. A volta acrescentou o outro ciclo, em que o admin segura B enquanto o lote do DP, disparado pelo painel, trava A e relê por PK a linha já de B. Pior efeito demonstrável pelo caminho é operação abortada ou lavra revertida com erro registrado. `app/ponto/admin.py:28` · `app/ponto/admin.py:48` · `app/chamados/models.py:82` · `app/templates/ponto/fila_justificativas.html:188` · `app/ponto/services/justificativa.py:339` · `app/ponto/signals.py:104`

**Admin em produção.** A rota `/admin/ponto/justificativa/` está registrada e é editável. Vale o padrão Django de staff ativo e permissões do modelo por operação. Uso efetivo [nao verificado]. Uma contagem de `LogEntry` por tenant, período e ação mediria inclusões, edições e exclusões registradas. Consultas e tentativas abortadas ficam fora dessa contagem. `app/config/settings/saas.py:77` · `app/config/urls.py:24` · `app/ponto/admin.py:21` · `app/ponto/admin.py:52`

Voltar só o admin à main reabre a regressão da c7 enquanto ficar a trava nova do POST do app. O POST, se vítima, pode falhar e reverter. Trancar também os donos **e as linhas** dos Chamados ligados, inclusive fechados, fecha a exclusão cruzada. Ainda é preciso conferir o dono relido pelo DP, senão resta a possibilidade de abortar ou perder a lavra. A reversão do admin exige `!`. `app/api/views.py:1927` · `app/api/views.py:1952` · `app/chamados/models.py:3215` · `app/ponto/services/justificativa.py:339` · `CLAUDE.md:181`

**C9, FCM.** Cartório → emissor de ausências → repasse. A main chamava o FCM ainda sob a trava do colaborador. A volta passou a usar a instância capturada após o commit. O app autenticado pode transferir o token de A para B nesse intervalo. Aprovação e rejeição de ausência já exemplificam a classe de envio adiado. A exposição nova do repasse bloqueia aqui, pois pode revelar a revisão de A a B. Entrega indevida observada e identidade exata da main [nao verificado]. `app/ponto/services/cartorio.py:2110` · `app/ponto/management/commands/detectar_ausencias.py:821` · `app/chamados/services/disputa_emissao.py:1073` · `app/chamados/services/disputa_emissao.py:1951` · `app/api/views.py:2424` · `app/ponto/views.py:2907` · `app/ponto/views.py:2974`

Reler o token só encolhe a janela. Para garantir o destino **no despacho**, é preciso validar o dono exclusivo e serializar a transferência até `messaging.send`. Para garantir **quem vê** após uma troca de sessão, o push precisa levar só um sinal neutro e o app deve buscar o conteúdo com a sessão do destinatário. `app/api/views.py:2424` · `app/chamados/fcm_utils.py:73` · `app/chamados/fcm_utils.py:101`

**DECISÕES da próxima volta**

- **Lote.** Preservar a releitura da pendente, a escrita parcial, o atomic por item e a contagem por PK. RED: DST vence e sua descrição fica. Mutante: tirar o filtro pendente. O recorte relata 180 verdes, mas o pouso da fatia isolada segue [nao verificado]. `app/ponto/views.py:1957` · `app/ponto/services/justificativa.py:317` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:398` · `x_5_red.txt:2`
- **Admin e DP.** Reusar a ordem global com os vínculos dos dois lados e validar o conjunto sob trava antes de gravar. Se mudou, desfazer a tentativa e devolver conflito explícito. RED: exclusões cruzadas terminam e troca de dono durante a entrada do DP recusa a tentativa obsoleta. Mutante: excluir os Chamados inversos do conjunto. `app/ponto/admin.py:26` · `app/ponto/services/justificativa.py:339` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:611`
- **Repasse.** Manter Web Push pós-commit e suspender FCM nesse caminho. Quem só recebe FCM perde esse aviso até a cura de sessão. RED: em rollback, zero avisos, e após commit com token transferido, só Web Push. Mutante: restaurar o FCM com o token capturado. `app/chamados/services/disputa_emissao.py:1334` · `app/chamados/services/disputa_emissao.py:1946` · `app/ponto/tests/test_dp_lote_api_e_push.py:145`

**DECIDIDO PELA LEI 7b: REDUZIR ESCOPO | contestável.** As regressões ficam na condição de pouso da fatia, com suíte inteira verde. Vínculo e cron herdados, reabertura terminal, sinal de Batida e FCM legado vão à fila. Dinheiro errado, exportada alterada e frequência em produção [nao verificado]. `CLAUDE.md:158` · `CLAUDE.md:167` · `CLAUDE.md:203` · `app/docs/BACKLOG.md:2482` · `app/api/views.py:1964` · `app/ponto/services/regularizacao.py:104` · `app/ponto/signals.py:172`

## 14/12 00:09 · sessao 7181eff67607 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: cobrir os Chamados ligados na trava do admin e revalidar o destino FCM após o commit | onde: app/ponto/admin.py:28

### BLOQUEIO

1. **A exclusão pode criar um deadlock entre dois pedidos do admin.** Trocar o dono preserva o ponteiro inverso do Chamado. Com duas justificativas que trocaram de dono entre si em dias distintos, cada exclusão pode travar o Chamado vivo do dono atual e depois esperar pelo Chamado do outro dono para fazer `SET_NULL`. As duas exclusões podem ficar esperando uma pela outra. A obra acrescentou a primeira trava a esse caminho. Há outra inversão após troca de dono: o DP pode ler A, travar A e reler por PK a justificativa já de B. Se o admin segurar B esperando essa justificativa, o sinal do DP pode pedir B durante a lavra. O dano possível é uma operação abortada ou uma lavra revertida com erro registrado. Ocorrência em produção, dinheiro errado, alteração de exportada e corrupção silenciosa [nao verificado]. `app/config/urls.py:24` · `app/ponto/admin.py:28` · `app/chamados/models.py:82` · `app/chamados/models.py:3225` · `app/ponto/services/justificativa.py:131` · `app/ponto/services/justificativa.py:339` · `app/ponto/services/cartorio.py:1090` · `app/ponto/signals.py:104`

2. **O FCM adiado pode enviar ao aparelho de outro colaborador.** O repasse antes enviava com a trava do colaborador ainda tomada. Agora o callback usa a instância capturada, cujo `fcm_token` pode ter sido transferido depois da liberação da trava. A API de aparelho compartilhado remove o token de A e o registra em B. Se isso ocorrer antes do callback, o código ainda pode mandar a revisão de A ao aparelho agora registrado em B. A obra abriu essa janela no repasse. O teste troca o transporte por um registrador que confere o PK e, portanto, não detecta a troca de aparelho. Entrega indevida observada, dinheiro errado e alteração de exportada [nao verificado]. `app/chamados/services/disputa_emissao.py:1073` · `app/chamados/services/disputa_emissao.py:1335` · `app/chamados/services/disputa_emissao.py:1936` · `app/chamados/services/disputa_emissao.py:1951` · `app/chamados/fcm_utils.py:101` · `app/api/urls.py:99` · `app/api/views.py:2424` · `app/ponto/tests/test_dp_lote_api_e_push.py:134`

### FILA

1. **Vínculo e cron, herdados.** O POST pode confirmar uma nova pendente enquanto o Chamado ainda aponta para a terminal. A guarda do apontador lê antes da trava. No cron, `pos_20` pode impedir nova tentativa após falha. Há inconsistência silenciosa possível nas portas reais. Dinheiro e exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315`
2. **Decisão terminal, herdada.** Retorno, saída informada e formulário integral do admin podem repor `pendente`. A materialização pode aprovar uma terminal e gerar batida. A corrida com POST primeiro confirma `pendente` ao final e documenta a sobrescrita. Dinheiro e exportada [nao verificado]. `app/ponto/services/regularizacao.py:104` · `app/ponto/services/triagem_batida.py:266` · `app/ponto/services/justificativa.py:507` · `app/ponto/services/justificativa.py:543` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:552`
3. **Sinal de Batida, herdado.** Sob transação externa, segue sem o savepoint por dia de Ausência e Justificativa. Efeito persistido, resposta ao usuário, dinheiro e exportada [nao verificado]. `app/ponto/signals.py:108` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184` · `app/ponto/signals.py:205`
4. **Releitura do dono, criada nesta volta.** Cada divergência desfaz as travas da tentativa. O laço pode repetir indefinidamente sob trocas sucessivas porque recompõe o conjunto e não tem limite. Travamento observado ou dano persistido [nao verificado]. `app/ponto/admin.py:31` · `app/chamados/services/trava_do_colaborador.py:26`

### Demais respostas

- **Ordem.** Inclusão, edição, troca de dono, exclusão individual e em massa passam por Colaborador → Disputa → Chamado antes da primeira escrita do admin. Isso fecha o ciclo anterior com o POST para dono estável. Web, cron, retorno e saída informada entram pelo Colaborador. Aprovação, rejeição DP, sync e triagem passam pela trava da origem ou pela rejeição comum. O DST chega pelo Chamado. Ausência começa por Empresa → Colaborador, e a edição de Célula começa por Colaborador. Na lavra disparada pelo admin, o trecho que exige Empresa fica para depois do commit. As duas corridas do recorte mantêm o dono fixo. `app/ponto/admin.py:28` · `app/api/views.py:1927` · `app/ponto/views.py:1638` · `app/ponto/management/commands/processar_alertas_turno.py:398` · `app/ponto/services/regularizacao.py:90` · `app/ponto/services/triagem_batida.py:265` · `app/ponto/services/justificativa.py:150` · `app/ponto/services/justificativa.py:363` · `app/ponto/services/entrada_sincronizada.py:44` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:703` · `app/ponto/services/cartorio.py:2426` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:520`
- **Campos.** O admin grava os campos editáveis. App, web, cron, retorno e saída informada gravam dono, dia, tipo e descrição na criação ou na atualização. Web e automações também preenchem entrada e/ou saída declarada. DP e materialização gravam decisão, autor, hora e batida gerada. A rejeição humana grava o motivo, e a automática anota a descrição. Histórico e painel exibem esses dados. Cartório trata `atualizado_em` como fato novo, enquanto o contador DP o trata como data de decisão. Folha usa o dia da aprovada. App, web e cron gravam a origem e chamam o apontador do vínculo inverso. DST lê a união dos dois vínculos, e o fecho lê o inverso. Outro leitor de latitude/longitude da Justificativa [nao verificado]. `app/ponto/models.py:139` · `app/ponto/admin.py:47` · `app/api/views.py:1952` · `app/api/views.py:2039` · `app/ponto/views.py:1705` · `app/ponto/views.py:1815` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:317` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:871` · `app/chamados/services/vinculos.py:81` · `app/ponto/services/justificativa.py:301` · `app/chamados/models.py:1333`
- **Falhas e push.** Exceção que escapa desfaz a escrita e o `LogEntry` da mesma transação. Na exclusão, o log e a remoção caem juntos, inclusive em massa. Erro absorvido pelo sinal reverte a lavra do dia, fica registrado e pode deixar o formulário confirmar. Tela exata em falha e rollback do log por injeção [nao verificado]. O rollback descarta o aviso. Há um callback por chamada elegível, imediato em autocommit, com texto, URL, silêncio e previstos definidos na chamada. Web Push consulta assinaturas na hora do envio. Exceções são registradas, e uma exceção do Web Push ainda pode impedir a tentativa FCM. Entrega efetiva [nao verificado]. `app/ponto/admin.py:43` · `app/ponto/admin.py:49` · `app/ponto/admin.py:61` · `app/ponto/signals.py:104` · `app/core/observ.py:73` · `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/push_utils.py:24`
- **REDs, selos e escopo.** O recorte relata 180 verdes e oito falhas na base. As seis do admin medem espera no Colaborador ou trava antes da escrita. As duas de push medem rollback e silêncio/previstos. C9-01 tira a trava, C9-02 atrasa a trava e C9-03 injeta a falha que `engolido.assert_not_called()` deve pegar. C8-03/04 antecipam seus canais e C8-05 deixa os previstos vazios na chamada. A primeira asserção atingida em cada execução e a identidade Git da cópia [nao verificado]. O selo sem banco ainda exige trava, dia da célula, dia declarado e 400 por ambiguidade. O C10 perdeu a asserção simulada de ordem, coberta em SQL, e conserva a virada. A volta usa o juiz e o apontador existentes e preserva permissões e texto. Na obra inteira, a contagem e a mensagem do lote mudaram para deduplicar e distinguir já decididas de erros. `x_red.txt:2–6` · `x_red.txt:42–44` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` · `app/ponto/tests/test_dp_lote_api_e_push.py:158` · `app/ponto/tests/test_dp_lote_api_e_push.py:187` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:158` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/admin.py:54` · `app/ponto/views.py:1974`

## 14/12 00:07 · sessao 1ee6a97de90c · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir o RED e os mutantes | onde: app/ponto/tests/test_lost_update_ausencia_c15.py:117

- **H1.** Aprovar e rejeitar chamam `abrir_decisao_individual` dentro da transação, antes do gate de aprovação e da consulta do grupo. O serviço usa `_abrir_ato` na ordem de travas existente e, se o alvo saiu de `ABERTAS`, levanta o mesmo erro de estado mudado que `decidir`. `app/ponto/views.py:2848`, `app/ponto/views.py:2938`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:1083`, `app/ponto/services/ausencia.py:1217`.
- **H2.** A recusa vai pelo caminho de erro da tela antes de qualquer decisão de irmã, trilha de aprovação ou rejeição, push ou FCM do ato. `app/ponto/views.py:2849`, `app/ponto/views.py:2896`, `app/ponto/views.py:2939`, `app/ponto/views.py:2967`.
- **H3 e censo da primeira leitura.** Nas duas views, após a trava, resta apenas o PK como identidade do alvo. Antes da releitura, `_abrir_ato` usa o tipo na guarda de férias e os IDs do colaborador e da empresa para travar. Depois da releitura, confere o ID do colaborador. Raiz, grupo e gate usam o alvo relido. As views passam a usar a própria instância que `decidir` releu para montar os avisos e, na aprovação, a trilha confirmada. `app/ponto/views.py:2836`, `app/ponto/views.py:2850`, `app/ponto/views.py:2870`, `app/ponto/views.py:2930`, `app/ponto/views.py:2940`, `app/ponto/views.py:2946`, `app/ponto/services/ausencia.py:88`.
- **H4.** Cada porta cobre alvo raiz ou filha, zero ou uma irmã aberta, com fechamento por cancelamento ou aprovação concorrente. A c13 segue intacta e os dois métodos passaram na simulação da edição intercalada. Execução da c13 em Django/PostgreSQL [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c15.py:57`, `app/ponto/tests/test_lost_update_ausencia_c15.py:108`, `app/ponto/tests/test_lost_update_ausencia_c13.py:79`.
- **H5.** O diff se restringe às duas decisões individuais e à entrada do serviço. Período, textos, contagem e agendamento do aviso no commit seguem como antes. A confirmação continua sendo exigida apenas do alvo. `app/ponto/services/ausencia.py:1083`, `app/ponto/views.py:2860`, `app/ponto/views.py:2872`, `app/ponto/views.py:2893`, `app/ponto/views.py:2964`.
- **H6.** O teste fecha o alvo logo após o `get` inicial, com datas fixas. Confere a recusa na tela, todas as linhas do grupo, a trilha, push e FCM. Cada porta também tem um controle sem corrida. `app/ponto/tests/test_lost_update_ausencia_c15.py:22`, `app/ponto/tests/test_lost_update_ausencia_c15.py:57`, `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:87`.

**RED sem banco.** Na execução com substitutos em memória, os dois métodos c15 passaram na candidata. Na base, ambos falharam nas asserções da corrida, com 68 falhas de asserção e zero erros de execução. A base devolveu sucesso e enviou avisos até com zero dias. Com irmã aberta, mudou a linha e gravou a transição. A aprovação confirmada também gravou trilha no alvo fechado. A sintaxe passou e os dois patches abaixo passaram em `git apply --check`. A suíte Django/PostgreSQL e a certificação pelo Code e pelo Opus [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

**Mutante 1 — pula o alvo fechado e decide as irmãs.** Remove a recusa do serviço. Derrubou `test_aprovar_recusa_grupo_quando_alvo_fechou` e `test_rejeitar_recusa_grupo_quando_alvo_fechou` nas mesmas 68 asserções da base, na simulação. `app/ponto/services/ausencia.py:1083`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1084,6 +1084,4 @@
     """Trava e relê o alvo na transação da decisão do grupo."""
     _abrir_ato(ausencia)
-    if ausencia.status not in ABERTAS:
-        raise _estado_mudou(ausencia)
 
 
```

**Mutante 2 — recusa depois de gravar as irmãs.** Deixa a transação concluir e só então levanta a recusa. Derrubou os mesmos dois testes nas 16 asserções de linhas e trilha dos casos com irmã aberta. A recusa na tela e a ausência de avisos passaram na simulação. `app/ponto/views.py:2848`, `app/ponto/views.py:2938`, `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1085,5 +1085,5 @@
     _abrir_ato(ausencia)
     if ausencia.status not in ABERTAS:
-        raise _estado_mudou(ausencia)
+        return _estado_mudou(ausencia)
 
 
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2847,5 +2847,5 @@
         n = 0
         with _tx.atomic():      # um irmao recusado pela porta nao deixa os anteriores aprovados
-            abrir_decisao_individual(a)
+            recusa = abrir_decisao_individual(a)
             _okg, _msgg = gate_aprovacao_ausencia(a, confirmado=confirmado)
             if not _okg:
@@ -2874,8 +2874,11 @@
                     a = _irmao
                 n += 1
-            if confirmado:
+            if confirmado and recusa is None:
                 from core.auditoria import registrar_log
                 registrar_log(request, 'aprovar', 'Ausencia', a.pk,
                               'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
+
+        if recusa:
+            raise recusa
 
         def avisar():
@@ -2937,5 +2940,5 @@
         n = 0
         with _tx.atomic():
-            abrir_decisao_individual(a)
+            recusa = abrir_decisao_individual(a)
             raiz = a.documento_referencia or a
             irmaos = Ausencia.objects.filter(
@@ -2949,4 +2952,7 @@
                     a = _irmao
                 n += 1
+
+        if recusa:
+            raise recusa
 
         def avisar():
```

_3254 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
