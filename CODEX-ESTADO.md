# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 22:27** · publicado em **16/12/2026 22:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 22:27 · sessao c112d8e28a8a · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | proximo: reduzir escopo e provar a leitura da ata no RED | onde: app/folha/causas.py:131

### 1. Os três bloqueios

A porta comum é o recálculo mensal. Ele lê a grade da ata e grava `causa_espelho`. A API registra batidas e ausências, o DP aprova a parcial e os sinais levam os fatos ao cartório. `app/api/views.py:660` · `app/api/views.py:1777` · `app/ponto/services/ausencia.py:1058` · `app/ponto/signals.py:97` · `app/ponto/signals.py:158` · `app/folha/export.py:329` · `app/ponto/services/fechamento.py:1326`

| Achado | Decisão pela 7b, origem e porta |
|---|---|
| 1. Ponta lavrada vira `sem_furo` | **BLOQUEIA.** Quando a parcial prevista tem `batida_sem_par` lavrada e as lâmpadas nominais estão acesas, deve sair **P=1, F=1**. O cartório grava a ponta e o Raio-X a lê. A base já omitia a parcial e só lia `missing` nos dias de trabalho. A obra passou a contar a parcial em P e criou a contradição `sem_furo` nesse caso. Produção [nao verificado]. `app/ponto/services/cartorio.py:1730` · `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:231` · `app/folha/causas.py:60` · `app/folha/causas.py:131` |
| 2. CADASTRO some na folga trabalhada | **BLOQUEIA.** Quando outra parcial abre o diagnóstico mensal, a parcial sem período da folga entra em **C=1**, mesmo fora de P. A aprovação admite período ausente, a ata guarda `sem_periodo` e o juiz do dia acusa `PARCIAL_SEM_PERIODO` com fato no dia encerrado. A base já omitia esse cadastro. O erro de restringir o novo C às elegíveis nasceu na obra. O dado de cadastro vai à lista do admin, com dono **CADASTRO**. Produção [nao verificado]. `x_5_brief_c8.md:23` · `app/ponto/services/ausencia.py:1069` · `app/ponto/services/cartorio.py:801` · `app/ponto/services/cartorio.py:433` · `app/ponto/supra_juiz.py:433` · `app/folha/causas.py:128` |
| 3. O aviso some com a terceira data com órfã | **BLOQUEIA.** Com **P=1, F=0, O=3**, a c13 retorna `indeterminado`, mas a guarda de `furos_sem_sinais` suprime o fato dos **0 previstos e 210 realizados**. Essa guarda nasceu na obra. A base já omitia o fato e já tinha o limiar de duas datas quando havia previsão. O Resolver grava marcas internas em dia de trabalho e recusa a folga já formada. Uma correção de âncora pode regenerar a célula, e a grade aloca marcas `I` na folga. O percurso integrado, a incidência e o literal do brief c13 citado pelo laudo ficam [nao verificado]. `app/folha/causas.py:84` · `app/folha/causas.py:166` · `app/folha/causas.py:184` · `app/ponto/services/veredito_celula.py:399` · `app/ponto/services/veredito_celula.py:489` · `app/escala/signals.py:124` · `app/escala/utils.py:1969` · `x_1_laudo_c13.md:7` |

O anexo x_7 registra **23 dias com furo omitido, em 11 a 22 colaboradores**. Na cópia, o BACKLOG manda medir `folha/causas.py`. A saída do x_8 e os três cruzamentos individuais ficam **[nao verificado]**. O x_3 contém o código da sonda, sem resultados. Pela 7b, a falha no caminho da fatia, o descumprimento do contrato e a dúvida sustentam os bloqueios. `x_7_linha_backlog.md:1` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:162`

### 2. Efeito na tela e fonte dos contadores

A lista e o lote podem trocar “falta”, “nunca bateu” ou “batida solta” por **“a apurar”**, com o fato na evidência. No Retrato, quem já foi retido por `furo_espelho` pode mudar de tipo para **“Sem causa”**. **Minutos, valores, retenção e TXT seguem entradas próprias.** O JSON diagnóstico entra no hash, então o hash pode mudar com o mesmo TXT. `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:277` · `app/folha/retrato_folha.py:416` · `app/ponto/services/fechamento.py:1292` · `app/folha/export.py:843` · `app/folha/export.py:1093` · `app/ponto/portas/regen_exportada.py:56`

A fonte comum é **a ata da célula**. O mensal já a recebe, mas usa só `missing` para F, limita C pelo conjunto de P e condiciona um fato lavrado a uma hipótese de falta. A previsão positiva da c13 e o O já são leituras da fonte. `app/folha/causas.py:47` · `app/folha/causas.py:125` · `app/folha/causas.py:138` · `app/folha/causas.py:184` · `app/docs/LEIS.md:60`

| Contador | Autoridade existente |
|---|---|
| **P** | A grade diz o previsto e a ata o conserva. `ausencia_parcial_cobra_o_resto` identifica a parcial. `dia_sem_trabalho` responde pela célula e retorna “sem trabalho” para a parcial com `trabalha=False`. A previsão positiva lavrada distingue o intermitente trabalhado da folga nesse caso. `app/docs/LEIS.md:75` · `app/ponto/services/cartorio.py:773` · `app/chamados/juizes.py:494` · `app/chamados/juizes.py:520` · `app/escala/utils.py:2225` |
| **F** | `faltas_na_ata`, usada pelo Raio-X, inclui a ponta sem par. Para ata agregada, o leitor já projeta o `n_missing` histórico. Contar uma vez por data prevista e excluir CADASTRO. `app/relatorios/furos.py:46` · `app/ponto/services/lastro.py:120` · `app/escala/services/leitor_celula.py:208` · `x_5_brief_c8.md:23` |
| **O** | `sobras_da_ata`, já projetada em `orfas`. Duas sobras na mesma data valem um dia. `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:548` |
| **C** | `batida_dentro_da_parcial` decide o período e a grade e a ata carregam `sem_periodo`. O cartório encaminha esse carimbo ao admin. `PARCIAL_SEM_PERIODO` confirma o dono quando o juiz do dia tem fato. `app/ponto/turnos.py:2743` · `app/escala/utils.py:1352` · `app/ponto/services/cartorio.py:801` · `app/ponto/services/cartorio.py:450` · `app/ponto/supra_juiz.py:433` |

### 3. Decisão e brief

**DECIDIDO PELA LEI L-002, L-061, L-088 e PRINCÍPIO 7b: REDUZIR ESCOPO | contestável.** O diagnóstico mínimo cobre a omissão de furos e os contadores do contrato. A tabela literal do c8 exige também rótulos sem veredito de origem, então a volta precisa registrar a substituição dessas linhas. Na janela com parcial elegível, ficam os fatos, a régua, a fase lavrada e `sem_furo` quando a ata sustenta a limpeza. Saem `furos_sem_sinais`, a inferência de `falta_real` e `adesao_zero`, o limiar de órfãs como causa de escala e a guarda que esconde o aviso. O restante fica `indeterminado` com os fatos. Vale fechar **depois** do RED curto. Fechar a c13 agora deixaria a omissão que abriu a fatia e dois defeitos de contrato. `CLAUDE.md:162` · `CLAUDE.md:175` · `CLAUDE.md:233` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:97` · `app/docs/LEIS.md:122` · `x_5_brief_c8.md:21` · `x_5_brief_c8.md:24` · `app/folha/causas.py:140`

**CENSO FECHADO** `app/ponto/services/fechamento.py:1315`

leitores:

- app/folha/causas.py:28
- app/relatorios/furos.py:231
- app/ponto/supra_juiz.py:433
- app/ponto/services/fechamento_lista.py:126
- app/templates/ponto/_fech_linha.html:29
- app/templates/ponto/_fech_lote.html:8
- app/folha/retrato_folha.py:1173
- app/ponto/portas/regen_exportada.py:56

escritores:

- app/ponto/services/ausencia.py:1102
- app/ponto/services/veredito_celula.py:490
- app/escala/utils.py:1352
- app/escala/utils.py:2225
- app/ponto/services/cartorio.py:2183
- app/escala/services/leitor_celula.py:549
- app/ponto/services/fechamento.py:1326
- app/ponto/services/fechamento.py:1413

**ARQUIVOS** — `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Conservar as chaves do JSON, FP/A/AP/CA, a projeção de pendência e a saída legada byte a byte quando faltar parcial elegível, houver isenção ou faltar a grade. A volta lê as atas existentes. `x_5_brief_c8.md:21` · `x_5_brief_c8.md:26` · `app/escala/services/leitor_celula.py:205` · `app/folha/causas.py:28`

**DECISÕES E RED** — valores escritos à mão para testes pela aprovação, lavra e leitor. Execução [nao verificado]. `x_5_brief_c8.md:30` [nao verificado]

1. **P vem da previsão.** RED com parcial furada e intermitente de **360/360 min** dá **2/1/1/0**. Trocar o intermitente por folga de **0/210 min** dá **1/1/1/0**. A folga isolada conserva `sem_previsao_escala` e P/F **0/0**. Mutante: admitir a folga pela marca casada e realizado positivo. `app/folha/tests/test_causas.py:812` · `app/folha/tests/test_causas.py:852`
2. **F inclui a ponta lavrada.** RED com parcial prevista, período `fora`, lâmpadas nominais acesas e ponta lavrada dá **1/1/0/0**, **FP=1** e `indeterminado`, com a ponta na evidência. Mutante: contar só `celulas[].missing`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:46` · `app/folha/causas.py:131`
3. **C usa todos os dias úteis ao diagnóstico na janela mista.** RED com parcial furada e folga trabalhada com parcial sem período dá **1/1/1/1**, **CA=0** se a folga só tem marcas acesas de intervalo. Mutante: intersectar CADASTRO com P. `x_5_brief_c8.md:23` · `app/folha/causas.py:125` · `app/ponto/supra_juiz.py:433`
4. **A evidência acompanha o fato.** RED com parcial dispensada e três datas com órfã, uma delas na folga trabalhada, dá **1/0/3/0**, `indeterminado` e **“dia com parcial aprovada, 0 minuto previsto e 210 minutos realizados.”** Mutante: recolocar a guarda que exige furo para imprimir o fato. `app/folha/causas.py:166` · `app/folha/causas.py:184` · `app/folha/tests/test_causas.py:877`

Tabela de aceite da volta, sem veredito da régua e com ata nos dias previstos. O e C são contagens da evidência na janela mista. `x_5_brief_c8.md:22` · `app/folha/causas.py:158`

| Combinação | P | F | O | C | Causa devida |
|---|---:|---:|---:|---:|---|
| Parcial prevista, período declarado, marcos resolvidos e realizado positivo | 1 | 0 | 0 | 0 | `sem_furo`. `app/folha/causas.py:168` |
| Parcial prevista com ponta sem par lavrada | 1 | 1 | 0 | 0 | `indeterminado`, com a ponta em aberto. `app/relatorios/furos.py:46` · `app/docs/LEIS.md:122` |
| Parcial furada + folga trabalhada 0/210 com órfãs | 1 | 1 | 1 | 0 | `indeterminado`, com os minutos lavrados. `app/folha/tests/test_causas.py:866` |
| Parcial dispensada + duas datas com órfã | 1 | 0 | 2 | 0 | `indeterminado`, com duas datas. A retirada de `orfa_isolada` é mudança explícita do c8. `x_5_brief_c8.md:24` · `app/folha/retrato_folha.py:277` |
| Mesma janela + terceira data com órfã na folga 0/210 | 1 | 0 | 3 | 0 | `indeterminado`, com três datas e os minutos. `app/folha/causas.py:181` · `app/folha/causas.py:184` |
| Parcial furada + folga trabalhada com parcial sem período e órfãs | 1 | 1 | 1 | 1 | `indeterminado`, com o furo e o CADASTRO. `x_5_brief_c8.md:23` · `app/ponto/supra_juiz.py:433` |

### Sonda de leitura

Mede os três cruzamentos nos fechamentos existentes de **07 a 12/2026**, recorte escolhido para a sonda. Usa a grade corrente e a régua de referência da janela. Imprime apenas contagens de janelas, colaboradores e dias distintos. Execução e resultados [nao verificado]. `app/ponto/models.py:489` · `app/folha/export.py:329` · `app/ponto/services/fechamento.py:133`

```python
from django.db import connection as _c; _c.set_schema('juliani')
import json
from django.db import transaction
from chamados.juizes import ausencia_parcial_cobra_o_resto
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo
from folha.causas import classificar_causa
from folha.export import grade_do_fechamento, janela_competencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import vinculo_de_referencia
from ponto.supra_juiz import INSUMO_DIA_SEM_TRABALHO
from relatorios.furos import faltas_na_ata

medidas = {k: [set(), set(), set()] for k in (
    'ponta_lavrada_sem_furo', 'cadastro_fora_de_p', 'terceira_orfa_sem_aviso'
)}

with transaction.atomic():
    with _c.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    fechamentos = FechamentoMensal.objects.filter(
        ano=2026, mes__range=(7, 12)
    ).select_related('colaborador__empresa')
    for f in fechamentos.iterator(chunk_size=250):
        grade = grade_do_fechamento(f)
        dias = grade['dias']
        parciais = [d for d in dias if ausencia_parcial_cobra_o_resto(d)]
        if grade['isento_ponto'] or not parciais:
            continue
        cid = f.colaborador_id
        ini, fim = janela_competencia(f.colaborador.empresa, f.mes, f.ano)
        cels = celulas_do_periodo([cid], ini, fim)
        geradoras = {c.escala_geradora_id for c in cels.values() if c.escala_geradora_id}
        escalas = escalas_do_periodo(cid, ini, fim, mais=geradoras)
        ref = vinculo_de_referencia(cid, ini, fim, escalas, cels)
        regua = {'classe': getattr(ref, 'regua_classe', '')}
        r = classificar_causa(grade, regua=regua)
        orfas = [d for d in dias if d.get('orfas')]
        houve_parcial_furada = any(
            d.get('periodo_parcial') == 'fora' and d['minutos_previstos'] > 0
            and faltas_na_ata(d) for d in parciais
        )
        for d in parciais:
            insumo = d[INSUMO_DIA_SEM_TRABALHO]
            folga_trabalhada = (
                insumo['trabalha'] is False
                and insumo['ata'].get('minutos_previstos') == 0
                and d['minutos_realizados'] > 0 and bool(d['orfas'])
            )
            casos = []
            if r['causa'] == 'sem_furo' and d.get('periodo_parcial') == 'fora' and any(
                m.get('marco') == 'batida_sem_par' for m in faltas_na_ata(d)
            ):
                casos.append('ponta_lavrada_sem_furo')
            if (folga_trabalhada and d.get('periodo_parcial') == 'sem_periodo'
                    and r['dias_furo'] and houve_parcial_furada):
                casos.append('cadastro_fora_de_p')
            if (folga_trabalhada and len(orfas) == 3 and r['dias_furo'] == 0
                    and r['causa'] == 'indeterminado'):
                sem_folga = dict(grade, dias=[outro for outro in dias if outro is not d])
                if classificar_causa(sem_folga, regua=regua)['causa'] == 'orfa_isolada':
                    casos.append('terceira_orfa_sem_aviso')
            for caso in casos:
                janelas, colabs, datas = medidas[caso]
                janelas.add((cid, f.ano, f.mes))
                colabs.add(cid)
                datas.add((cid, d['data']))

print(json.dumps({
    k: dict(zip(('janelas', 'colabs', 'dias'), map(len, conjuntos)))
    for k, conjuntos in medidas.items()
}, sort_keys=True))
```

## 16/12 22:26 · sessao 0c589e657af0 · - · - · origem=Ronald (tmux)

- **L-086, 9 (b).** A chamada de `motor_calculo_v2.py:3169` regrava a dobra sob uma guarda monetária. O selo exige juízo positivo pelo dia (`test_selo_l086_feriado_previsto_nao_dobra.py:136–176`). A primeira gravação consulta o juiz (`motor_calculo_v2.py:3504`), então pagamento indevido permanece [nao verificado]. O feriado segue ciclo e dia de início, conforme `app/docs/LEIS.md:120`.
- **Chokepoint, 4 (b).** A saída excede cada teto por uma consulta, inclusive com 1 e 3 chamados (`test_selo_chokepoint_escrita.py:349,494,499,529,534`). A trava da empresa é candidata (`cartorio.py:1080–1095`, `folha/export.py:628`), SQL incremental [nao verificado]. C8 exige medir e justificar (`PLANO_PISCADA.md:10`).
- **Juiz Batida, 1 (a).** `_apurar_he_por_jornada` é o 14º privado e distribui HE sem declarar porta do dia (`motor_calculo_v2.py:2173`, `test_contract_juiz_batida.py:355–362`).
- **Juiz Escala e E4 parte 5, 2 (b).** Dois matches somente alimentam o juiz (`fechamento.py:254–260`, `juiz_batida.py:249–258`). O terceiro decide a exceção comparando geradora e `data_fim` manualmente (`fechamento.py:385–393`). Levar o predicado à autoridade de `escala/alimentacao.py:213,240`.
- **Feriado com praça, 1 (a).** O scanner ignora só `self.eh_feriado` (`core/contrato_feriado.py:66`). `motor.eh_feriado` em `fechamento.py:616` lê conjunto local injetado pelas duas portas (`fechamento.py:1092,1185`, `espelho.py:1081,1166`, `motor_calculo_v2.py:1160`).
- **Freeze, 1 (b).** `folha/tests/test_porta_do_export.py:912` empresta setup decorado (`ponto/tests/test_par_pelo_turno_v6_volta6.py:34`), deixando o relógio vazar (`core/tests/test_selo_freeze_setup_nao_emprestado.py:1–9`). Extrair fixture sem freeze.
- **Porta Folha, 1.** A segunda aprovação retorna aprovada sem escrita (`fechamento.py:1908–1928`). O legado exigia `ValueError` e registrava essa resposta na view (`test_porta_folha.py:58–65`). A volta 6 prova carimbo no primeiro ato, inclusive após entrega intercalada (`test_par_pelo_turno_v6_volta6.py:351–369`). Aval da nova resposta na repetição [nao verificado].
- **E5 e O93, 2 (a).** E5 captura `dict.update` fora da coleta canônica, dentro de `if grava` (`fechamento.py:1350,1399–1400,1649`, `test_e5_fechamento_como_leitura.py:48–58`). O93 procura expressão textual antiga, mas o fim permanece `None` sem saída (`motor_calculo_v2.py:2959–2960`, `test_o93_dia_da_jornada.py:109–116`).
- **R8, 1.** Os 800 min trabalhados, 420 noturnos e 80 HE50 já passaram antes de falhar no alerta (`test_ramo2b_turno_que_cruza.py:137–140,228–233`). Cálculo da base força `autorizado=False` e publica o alerta junto (`motor_calculo_v2.py:3393–3397,2094–2096`). O caminho autorizado antes pulava o alerta (`motor_calculo_v2.py:2074`). Aval para mudar o relato após o sim [nao verificado]. A próxima volta toca o motor nessa separação e na guarda da dobra.
- **Regen, 2.** A linha exata passa antes da divergência de hash (`test_regen_previsto_exato_orm.py:81–88`). Hash depende de `repr` do datetime (`lavrar_dias_pagos.py:76–80`, `regen_exportada.py:164–178`). Relação com `FakeDatetime` vazado precisa de isolamento [nao verificado]. A regra exige igualdade entre projeção e gravado e preservação do formato histórico (`app/docs/BACKLOG.md:1531`).
- **Prova da volta 9.** Contagem por PK, dia e competência permanece testada por janelas reais, incluindo borda e troca (`test_par_pelo_turno_v6_volta9.py:135–179`), e a volta 18 cobre vigências em ambas as ordens e uma única apropriação de 240 minutos (`test_par_pelo_turno_v6_volta18.py:76–119`). Forma exata do dublê removido [nao verificado].

## 16/12 22:26 · sessao 2601ccb5e6b0 · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o RED-CERTO e a suíte | onde: app/ponto/portas/celula.py:1175

`permutar_plantoes` consulta as ausências vivas das quatro células sob a trava dos donos, antes de buscar a trilha e de poder retornar `igual`. A consulta saiu de `_barreiras_da_permuta`. A recusa mantém a frase com colaborador, dia, tipo e status. [Trava dos donos](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/portas/celula.py:1137) · [Guarda](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/portas/celula.py:987) · [Ordem das chamadas](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/portas/celula.py:1175)

O teste repete a permuta com as mesmas cartas após lançar um atestado em dia assumido ou cedido. Espera `recusada` nos três estados vivos e `igual` para a rejeitada. Também confere `barrados`, as quatro células, a ausência de escritas SQL e a ausência de novos callbacks. Na base e no mutante, o RED esperado é `igual` no lugar de `recusada`. [Cenários](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/tests/test_o10d_permuta_reciproca.py:184) · [Asserção do RED](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/tests/test_o10d_permuta_reciproca.py:203) [nao verificado]

Conferi a sintaxe dos dois arquivos, `git diff --check` e a aplicação a seco do diff abaixo. A execução do teste Django na base, na cura e no mutante, e a suíte completa ficam [nao verificado]. [Código](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/portas/celula.py:1175) · [Teste](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/tests/test_o10d_permuta_reciproca.py:184) [nao verificado]

O **mutante da decisão 1** move a guarda para depois de `igual`, restaurando o desvio na repetição intacta. O arquivo da cura tem 115.841 bytes. O mutante tem 115.922 bytes. [Ponto da mutação](/home/ronald/wt-codex-o10-d-permuta-reciproca-222202/app/ponto/portas/celula.py:1200)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1173,8 +1173,4 @@
                 raise _PermutaRecusada(None)
             lados = [(colab_a, d1, d2), (colab_b, d2, d1)]
-            _barr = _ausencias_vivas_da_permuta(lados)
-            if _barr:
-                _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t} for t in _barr)
-                raise _PermutaRecusada(None)
             trilha_pk = LogAuditoria.objects.filter(
                 acao='permutar_plantoes', valor_depois__carta_modelo='CartaPermuta',
@@ -1199,4 +1195,9 @@
                     ).exists():
                         return 'igual'
+            # Mutante j7: a repeticao intacta sai antes de consultar a ausencia.
+            _barr = _ausencias_vivas_da_permuta(lados)
+            if _barr:
+                _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t} for t in _barr)
+                raise _PermutaRecusada(None)
             _emp = _empresa_do_colab(colab_a.pk)
             if _emp is None or _emp != _empresa_do_colab(colab_b.pk):
```

## 16/12 22:24 · sessao ce6a65be55c8 · ORFAOS-DOS-CENSOS-DE-HOST · construtor · origem=Code

RESUMO: achado | proximo: Code verificar a suíte e o RED | onde: app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:199

Antes de recusar a resposta e antes de gravar o veredito, os dois testes agora exigem pai vivo, retenção pelo juiz e exatamente uma recusa na trilha. A docstring registra essas garantias. As asserções anteriores foram preservadas. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:12`, `:199`, `:216`

A sintaxe e o `git diff --check` passaram. Suíte e execução do RED com banco [nao verificado]. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:199`

O mutante abaixo passou em `git apply --check`. Ele faz o gate autorizar o fechamento sem registrar a recusa por conversa. A ausência dessa trilha deve fazer os dois testes falharem na nova pré-condição, com a mensagem `pre-condicao: pai vivo, retido pelo juiz e com uma recusa na trilha`. Resultado da execução [nao verificado]. `app/chamados/models.py:731`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:200`, `:217`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -735,14 +735,6 @@
         `conversa_exige_decisao_humana` na trilha e no fio.
         `registrar=False` apenas consulta o juiz. -> bool (True = pode fechar)
         """
-        if not self.tem_guarda_de_conversa_no_reconciliar():
-            return True
-        from ponto.supra_juiz import perguntas_que_seguram_csf
-        _pend = perguntas_que_seguram_csf(self, **corte)
-        if not _pend:
-            return True
-        if registrar:
-            self._registrar_recusa_por_conversa(_pend)
-        return False
+        return True
 
     def _registrar_recusa_por_conversa(self, pendentes):
```

## 16/12 22:19 · sessao aae66a690541 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 3 | fila 6 | proximo: alinhar o mensal à ata e cobrir as variantes no RED | onde: app/folha/causas.py:131

**BLOQUEIA**

1. **Furo lavrado vira `sem_furo`.** Reproduzi em memória uma parcial com período, lâmpadas nominais acesas e `batida_sem_par` lavrada pelo cartório. O Raio-X mostra a ponta sem par. O mensal grava **P=1, F=0, `sem_furo`** porque lê só `celulas[].missing`. O teste do cartório cobre a produção dessa ata. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:231` · `app/folha/causas.py:23` · `app/folha/causas.py:131`
2. **CADASTRO some em folga trabalhada.** Com uma parcial elegível furada e uma parcial sem período em folga trabalhada, a ata conserva `sem_periodo` e o juiz do dia acusa `PARCIAL_SEM_PERIODO`. Reproduzi **P=1, F=1, O=1, C=0** no mensal. Pelo universo de C do brief, **C=1**. `x_brief_c8.md:23` · `app/ponto/services/ausencia.py:1069` · `app/ponto/supra_juiz.py:433` · `app/folha/causas.py:128`
3. **O aviso da c13 falta quando a folga trabalhada é a terceira data com órfã.** Com uma parcial dispensada e duas datas com órfã, sai `orfa_isolada`. Ao juntar a folga com parcial, zero previsto e 210 realizados, reproduzi **P=1, F=0, O=3, `indeterminado`**. A folga muda a causa e o aviso exigido some porque o código exige `furos_sem_sinais`. `x_brief_c13.md:22` · `app/folha/tests/test_causas.py:852` · `app/folha/causas.py:166` · `app/folha/causas.py:184`

**Conferência**

- As nove condições estão em ordem. A c13 corrige o caso da c12 no mensal lendo a previsão lavrada. Sem parcial elegível, causa, contagens e evidência seguem a base. `sem_celula` chega sem a chave e entra em A por curto-circuito. Dias com célula levam o insumo. Se houver `KeyError`, o fechamento prossegue e grava `causa_espelho=None`. `app/folha/causas.py:39` · `app/folha/causas.py:134` · `app/folha/causas.py:156` · `x_diff_obra.txt:45` · `app/escala/services/leitor_celula.py:525` · `app/escala/services/leitor_celula.py:559` · `app/ponto/services/fechamento.py:1323`
- Lista e lote exibem causa e evidência. O Retrato lê a causa de quem já foi retido e conserva `dias_trocados` para o legado. Os dois contadores do JSON entram no hash. Outro leitor funcional ou dependência da frase [nao verificado]. Pelo código, minutos, valores, retenção e TXT usam entradas próprias. `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279` · `app/folha/retrato_folha.py:1173` · `app/ponto/portas/regen_exportada.py:56` · `app/ponto/services/fechamento.py:1292` · `app/folha/export.py:838` · `app/folha/export.py:1093`
- Em memória, o mutante 1 alterou o placar e a causa da folga, o 2 suprimiu só o aviso e o 3 perdeu o previsto do intermitente. A c13 reforçou as asserções dos dois testes antigos e preservou suas saídas esperadas. O anexo registra 215 verdes. Suíte ORM nesta revisão, identidade Git e ocorrência dos três achados em produção [nao verificado]. `x_mutantes.txt:1` · `x_red.txt:1` · `app/folha/tests/test_causas.py:812` · `app/folha/tests/test_causas.py:837`

**FILA 6** — JSON e hash de exportada fora da guarda, com trilha. Órfã sem ata ou na borda da demissão. Ata antiga sem realizado. Juiz de origem ainda responde “sem trabalho” para o intermitente com `trabalha=False`. Comentário de chaves iguais com `pendente` condicional e ramo P vazio redundante. Prova antiga do `c8_2` pendente e regra (ix) genérica sem mutante direto demonstrado. `x_laudo_c12.md:13` · `app/ponto/portas/regen_exportada.py:289` · `app/chamados/juizes.py:520` · `app/escala/services/leitor_celula.py:203` · `app/folha/causas.py:54` · `app/folha/causas.py:156`

## 16/12 22:16 · sessao 748c6eb2e522 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: restaurar a prova de retenção antes da recusa e do veredito | onde: app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:195

**BLOQUEIA**

- O168 perdeu a pré-condição nos dois testes. Antes da recusa e antes do veredito, prove que o pai está vivo, que o juiz o segura e que a recusa já foi trilhada. Hoje o primeiro teste só checa a trilha depois da recusa, e o segundo aceita um pai que já estivesse fechado antes do veredito. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:195`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:209`

**FILA**

- A docstring do teste ainda promete “contador 1” e “contador 0”. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:12`
- A tabela de consulta ainda aponta para a função removida. A troca pedida está no relato. `app/docs/JUIZES.md:118`, `x_relatorio.md:22`
- O censo da cópia marcou **0 órfãos sem dono**. O selo completo ainda reprovaria pelos dois falsos positivos do detector: `_vivas_entre` atribui o estado em memória e o restaura no `finally`. Base original e execução integral do selo [nao verificado]. `bin/esmeril_chamado_censo.py:191`, `bin/tests/test_esmeril_chamado_censo.sh:50`, `app/chamados/models.py:383`, `app/chamados/models.py:398`

Na cópia, não encontrei chamador de produção nem import ou constante que tenha ficado órfão pela remoção. O comentário de K6 confere: a eleição usa a mesma disputa e o mesmo `data_evento`, e a guarda usa o dia do fato. `app/chamados/juizes.py:2847`, `app/chamados/services/validacao.py:207`, `app/chamados/services/validacao.py:224`, `app/chamados/services/materializacao.py:151`, `app/chamados/services/materializacao.py:907`

**M1 pega a leitura real da irmã.** O inventário antecipado chama `metade_irma_do_intervalo`, e o teste registra se essa chamada ocorreu dentro do `atomic`. M2 ainda tira a reconferência, e as asserções de corrida, gravação do par e K6 seguem presentes. Execução dos mutantes com PostgreSQL [nao verificado]. `app/chamados/services/materializacao.py:2341`, `app/chamados/services/materializacao.py:2356`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:117`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:146`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:40`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:244`, `app/chamados/tests/test_bug_par_sem_banco.py:145`

## 16/12 22:13 · sessao 8d3163c30808 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: cobrir ausência lançada após a permuta e corrigir a ordem da guarda | onde: app/ponto/portas/celula.py:1186

**BLOQUEIA**

1. **O `igual` contorna o aval V2.** Aplique a permuta, lance um atestado aprovado em um dos dias assumidos e repita com as mesmas cartas. O lançamento pode atualizar o carimbo da célula sem tocar origem, `trabalha`, DNA ou escala geradora. A repetição devolve `igual` antes de consultar a ausência, embora o aval mande recusar com colaborador, dia, tipo e status. `app/ponto/views.py:2638`, `app/ponto/signals.py:180`, `app/ponto/portas/celula.py:1778`, `app/ponto/portas/celula.py:1025`, `app/ponto/portas/celula.py:1186`, `x_aval_v2.txt:3`

**Conferido**

- **J4 nº 1.** A troca pública recusa `CartaPermuta` em qualquer lado, inclusive num par misto, antes de escrever ou agendar. A O10-B mantém o caminho de `Ausencia` e sua trilha. Na cópia, só a permuta passa `permuta_id` ao corpo interno. `app/ponto/portas/celula.py:799`, `app/ponto/portas/celula.py:823`, `app/ponto/portas/celula.py:897`, `app/ponto/portas/celula.py:1195`
- **J4 nº 2.** As duas portas usam o mesmo comparador. A permuta acrescenta a checagem de edição posterior pela trilha. Uma repetição intacta dá `igual` sem escrita. Se só o template mudar, as linhas podem continuar intactas e a permuta voltar às guardas, como exige a comparação com o DNA atual. `app/ponto/portas/celula.py:644`, `app/ponto/portas/celula.py:726`, `app/ponto/portas/celula.py:1173`, `app/ponto/tests/test_o10d_permuta_reciproca.py:170`, `app/ponto/tests/test_o10d_permuta_reciproca.py:184`
- **J4 nº 3.** Falha no INSERT ou na trilha recolhe o upload novo e preserva o caminho já referenciado no cenário testado. Se a exclusão falhar, o helper registra a falha e o erro original sobe. `app/ponto/portas/carta_permuta.py:21`, `app/ponto/services/ausencia.py:288`, `app/ponto/tests/test_carta_permuta.py:80`
- **RED e selos.** O recorte registra as três mortes da j5 e M1–M10 nos testes das regras correspondentes. M6/M7 agora isolam os subcasos. A01 segue cobrando as travas no corpo movido, o selo SQL aceita `ORDER BY 1` e o comentário do rollback confere com 03/12. O recorte informa 1.136 testes, com 15 skips e 9 falhas esperadas. Vínculo da execução ao hash completo, isolamento e `makemigrations --check` [nao verificado]. `x_red.txt:1`, `x_red.txt:2`, `x_red.txt:8`, `app/ponto/tests/test_o10d_permuta_reciproca.py:361`, `app/ponto/tests/test_o10d_permuta_reciproca.py:478`, `app/ponto/tests/test_o10d_permuta_reciproca.py:643`, `app/ponto/tests/test_o10b_editar_dia_troca.py:316`

**FILA**

1. Rollback externo depois de `registrar` desfaz carta e trilha e deixa o arquivo. Chamador de produção [nao verificado]. `app/ponto/portas/carta_permuta.py:24`
2. Sem cobrança viva, uma regeneração pode ler a célula ainda `gerada` e gravar depois da permuta sem reconferir a origem. Se os quatro campos comparados coincidirem, o `igual` ignora a reescrita. A reversão tem a proteção no `WHERE`. Ocorrência [nao verificado]. `app/ponto/portas/celula.py:267`, `app/ponto/portas/celula.py:346`, `app/ponto/portas/celula.py:1182`, `app/ponto/portas/celula.py:1325`
3. O mutante P1 cobre o callback da troca. A chamada avulsa de `editar_dia` ficou sem essa cobrança. `app/colaboradores/tests/test_feriado_matriz_p1.py:70`, `app/colaboradores/tests/test_feriado_matriz_p1.py:205`, `app/ponto/portas/celula.py:770`
4. O BACKLOG ainda diz `d1=d2 aceito` e omite o registro da tela como fatia 2. `app/docs/BACKLOG.md:2780`

## 16/12 22:12 · sessao ca9ccbd76fef · ORDEM-VIVA-1212-1925 · leitura · origem=Code

RESUMO: achado | proximo: retomar CUSTO item 2 na primeira vaga de sobra | onde: bin/disjuntor.py:558

Confirmei o código da cópia e os pousos registrados. A ancestralidade dos commits no hash informado e o corpo dos merges estão [nao verificado]. [nao verificado]

### JULGA-B3-INCREMENTAL — FECHA

A trava da inteira deixou de segurar a obra. O pouso `6f2df8585` registrou deploy OK e tratou `Fatia2RegistroTest` como vermelho de base. O juiz já salva posição e resumo por JSONL de agente e reinicia do byte zero se a identidade, o tamanho ou o cursor invalidarem a retomada. A cura ficou na origem. O censo localizou 256 arquivos, 229 MB, e a entrega registrou PreToolUse de 2,80 s para 1,22 s. A construção está encerrada. Efeito pós-deploy e alcance em colabs ou dias [nao verificado]. app/docs/RELATO.md:877, :934, :1037, :1361; bin/disjuntor.py:881–966.

### PIRAMIDE-DOS-JUIZES — ESPERA corte literal do Ronald para P1

A trava mudou. A c7 expirou, mas a c19 fechou P0 com 1.031 faces da classe b, diferença zero e 124 fichas com dinheiro cobrindo 216 faces. `f2bee8bcc` registrou a leitura inicial. A cópia já tem cadastro de juízes e matriz estrutural. O programa ainda exige P1 para decidir as leis de camada e P2 para fechar desenho e matriz antes da construção. O mapa justifica manter a obra. Colabs, dias e dinheiro errado exportado [nao verificado]. A lacuna é o conteúdo das leis de camada, reservado ao corte literal do Ronald pela L-117. app/docs/RELATO.md:249, :964, :1073; app/core/juizes.py:190; app/core/contratos_estruturais.py:90; app/docs/PROMPTS.md:3602; app/docs/LEIS.md:140.

### AVAL-CONFERIDO-NO-CENSO-0712-1345 — ESPERA a primeira negativa real da própria obra

As travas de pouso foram superadas. A porta do laudo pousou em `cf96c8a8f`, a fatia A+B1 em `983d7c874` e a fatia 2 em `e53f6d4ed`. O código já julga o aval posterior à fotografia do pouso e lê o veredito do recibo pela primeira linha. A marca literal no corpo do merge está [nao verificado]. Para fechar, falta registrar a primeira negativa em produção de uma obra com aval exigível posterior ao marco, com arquivo e hora. O recibo da própria fatia entra na fotografia. Alcance em obras, colabs e dias [nao verificado]. A mensagem do wrapper pertence ao CUSTO item 4. app/docs/RELATO.md:1513, :1898, :2344, :6056; bin/disjuntor.py:3362–3385, :3589, :3774–3777; app/docs/PROMPTS.md:3642; .claude/skills/raias-e-pouso/SKILL.md:67–72.

### CUSTO-DE-COORDENACAO-TURNOS-1012-0235 — ABRE JA item 2, na primeira vaga de sobra

O pouso do AVAL-CONFERIDO liberou o item 2. O item 1 pousou em `cbb30a957` com `rito.py`, ainda sem prova de primeiro uso no registro. O item 3 ganhou dispensa da bateria por escopo em `e2132d093`, mas, quando a bateria entra, ainda percorre todos os selos. O item 4 tem entregas em cópia e o falso `PAREI censo` continua no wrapper, arquivo compartilhado com ACORDA-NA-PORTA-USO, primeira na ordem das ferramentas. A base medida foi 26.294 turnos do Code e 1.585 sessões Codex em sete dias, com cerca de 98 mil de contexto médio do construtor. Ganho posterior, colabs e dias [nao verificado]. app/docs/PROMPTS.md:3641, :3649, :3883; app/docs/RELATO.md:1521, :2344, :2882, :2895, :5065; app/docs/BACKLOG.md:2006, :3310; bin/suite_impacto.py:199–217; bin/suite_impacto_host.sh:5–22; bin/codex_pergunta.sh:669.

**Censo fechado do item 2**

- **Construtor e arquivos.** Opus em cópia própria, com opus final, mão única e `APROVA-DIFF`. Editar `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`. Esses dois caminhos ficam fora de `suite.sh`, `suite_impacto.py`, `suite_impacto_host.sh`, `volta_intermediaria.sh`, `esmeril_*_censo*` e dos sítios de produto da PAR citados na cópia. A lista integral da cópia de trabalho da PAR está [nao verificado]. CLAUDE.md:293–305; bin/codex_pergunta.sh:293–302; app/docs/PROMPTS.md:3641; app/docs/RELATO.md:5796, :5931, :5939.
- **Leitores e escritores.** `medir_b1` lê metadados, JSONL, tokens e mtimes da cópia. `b1_do_agente` decide e escreve o estado e a trilha. O PreToolUse consome o veredito para negar ferramentas. O Stop lê `b1_disparados` e pede `TaskStop` para agentes sem entrega. O vínculo verificável entre agente e PID filho está [nao verificado]. bin/disjuntor.py:401, :558–635, :4251–4253; bin/hook_stop_fila1.py:1714–1718.
- **Decisão vigente e RED.** A exceção já decidida é preservar o agente com filho vivo, na origem do B1. Reproduzir o7 com 30 min, tokens, nenhum arquivo novo e filho vivo do próprio agente. Na base, o B1 dispara. Com a cura, as ferramentas passam e o Stop omite `TaskStop` para esse agente. Controlar filho encerrado e filho de outro agente, casos em que o B1 continua disparando nas mesmas condições. app/docs/PROMPTS.md:3641; app/docs/RELATO.md:3051; bin/disjuntor.py:574–630; bin/tests/test_disjuntor.sh:250–309.

### ACORDA-FATIA2-0612 — ESPERA a prova do PRONTO da própria obra

Ronald resolveu o DESENHO pela RAIAS 3. `PROXIMO.md` e lançadores contam como colheita. A c8 pousou em `4f68724a8`, com quatro selos verdes e deploy OK. A cópia já publica a colheita na porta existente e usa `rc_sem_colher` para julgar se o próximo passo está armado, terminal ou travado com motivo nomeado. O RELATO tratou a construção como fechada. Há disparo registrado para UI-RESCISAO, mas o zero de `RC SEM PROXIMA` fora de lei, `!` e B3 exigido para esta fatia está [nao verificado]. Falta a medida de aceite na origem. Alcance em colabs ou dias [nao verificado]. app/docs/PROMPTS.md:3626; app/docs/RELATO.md:512, :715, :1226, :1237–1238, :1361; bin/colher_rc.py:137–168; bin/rc_sem_colher.py:547–573.

## 16/12 22:11 · sessao 63734a329ff3 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: provar o disparo do timeout e testar a fronteira | onde: bin/suite_impacto_host.sh:20

**BLOQUEIA.** O bloqueio 3 segue aberto. Um selo que sai sozinho com `124` ou `137` após 299,2 s pode cruzar 300 viradas do contador e sair `71`. Com contador sem recuo, 300 s completos cruzam pelo menos 300 viradas, então o arredondamento sozinho não perde um timeout real. O dublê congela `SECONDS` e injeta 299 ou o teto, deixando essa fronteira descoberta. `bin/suite_impacto_host.sh:18–29` `bin/tests/test_suite_impacto.py:903–928,982–992`

**Bloqueios 1 e 2 fechados.** Os casos rodam o `suite.sh` real em `--seco`, nas duas rotas, e conferem RC e diagnóstico. As sondas registram RED ao restaurar o `exit 1` e ao rebaixar `71` no impacto. Com base válida, a matriz confirma a chamada da suíte após Ruff `71`, com resultado `1` ou `71` conforme o caso. `bin/tests/test_suite_impacto.py:698–706,994–1005,1050–1082` `bin/tests/test_volta_intermediaria_rc.sh:122–131` `x_relatorio.md:9–12`

**FILA**

- A volta preserva `75` com Ruff verde, mas a rota remota ainda converte `75` em `1`. `bin/volta_intermediaria.sh:89–94` `bin/suite.sh:807–809`
- Se `timeout` estiver indisponível, o executor acusa selo vermelho e o wrapper repassa `1`. `bin/suite_impacto_host.sh:21–29` `bin/volta_intermediaria.sh:19–25`
- A falha ao gravar `.fim` ainda pode deixar sair `0`. `bin/volta_intermediaria.sh:99–108`
- Mover `inicio=$SECONDS` para antes do laço tende a sobreviver. Os selos verdes do dublê não avançam o contador, então o teste não pega tempo acumulado entre selos. `bin/suite_impacto_host.sh:7–23` `bin/tests/test_suite_impacto.py:907–930,961–974` Execução do mutante [nao verificado].

Timeout real, matriz Bash sem adaptação, certificação e ocorrência em produção [nao verificado].

## 16/12 22:10 · sessao 5a141b1b30b4 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: corrigir os falsos verdes e repetir os selos | onde: bin/esmeril_celula_censo.py:156

**BLOQUEIA**

1. Célula e turno deixam o contador em zero ao repetir a definição de `pausas_de_celulas`, criar um homônimo de função chamada ou só atribuir a função a um apelido. Confirmei os três casos em memória. Um nome novo em arquivo protegido e um homônimo em classe interna sem menções sobem o contador. `bin/esmeril_celula_censo.py:156`, `bin/esmeril_celula_censo.py:170`, `bin/esmeril_turno_censo.py:190`, `bin/esmeril_turno_censo.py:268`
2. Chamado mantém donos para `superar` e `fechar_por_competencia_trancada`, ambos removidos. Em memória, um `superar` em classe interna herdou o dono e uma chamada nova a `com_dia_sem_celula` deixou o contador em zero. A exceção do `update` no desligamento também ficou cadastrada depois que a escrita migrou para `.fechar()`. `bin/esmeril_chamado_censo.py:165`, `bin/esmeril_chamado_censo.py:221`, `bin/esmeril_chamado_censo.py:68`, `app/colaboradores/services/desligamento.py:196`
3. Em `_vivas_entre`, chamar `self.save` por um apelido ou fazer `update(**{'status_local': novo})` deixa **0 escritas vermelhas e 2 exceções**. Confirmei ambos no censo com plantios em memória. `bin/esmeril_chamado_censo.py:114`, `bin/esmeril_chamado_censo.py:149`

**FILA**

- A base do turno ainda registra 4 menções fora de produção ao contador do cutover. A declaração nova da célula levou a saída a 6. O placar rodou com `5/7` e lê `FAMILIA` por AST. `bin/esmeril_turno_censo_de_hoje.txt:42`, `bin/esmeril_celula_censo.py:96`, `bin/esmeril_familias.py:38`

Os donos de célula e turno deram vermelho nominal quando removidos ou chamados nos plantios. Os censos rodaram com **2 / 2 / 0 SEM DONO** e **12** literais no turno, conforme os vermelhos esperados da fatia 3. `bin/esmeril_celula_censo.py:174`, `bin/esmeril_turno_censo.py:274`, `bin/tests/test_esmeril_celula_censo.sh:7`, `bin/tests/test_esmeril_turno_censo.sh:7`, `bin/esmeril_chamado_censo_de_hoje.txt:33`  
Reexecução dos selos completos e confirmação do hash [nao verificado].

## 16/12 22:09 · sessao 6566b15950f0 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar o lote e o mutante | onde: app/ponto/tests/test_veredito_view.py:190

- O lote exige exatamente uma linha nova do Resolver no primeiro dia, identificada pela chave `acoes` em `valor_depois`, e zero linhas novas de qualquer escritor no segundo e no terceiro. [app/ponto/tests/test_veredito_view.py:190] [app/ponto/services/veredito_celula.py:532]
- No avulso, corrigi o comentário. A preparação do próprio dia pode lavrar a célula antes do POST. [app/ponto/tests/test_veredito_view.py:146] [app/ponto/signals.py:168]
- No Haiku, mantive a exclusão de antigas. A prévia do próprio teste grava um `ia_acao_turno` para o colaborador antes da confirmação, e esse filtro exclui a linha da contagem. [app/core/tests/test_haiku_cirurgico.py:153] [app/core/views_ia.py:490] [app/core/intake_conversa.py:83] [nao verificado]

Validei a sintaxe dos dois testes e a aplicabilidade do diff abaixo com `git apply --check`. Execução com banco e resultado do RED [nao verificado]. [nao verificado]

**Mutante RED.** A consulta do aviso sai do `atomic` do Resolver. A falha esperada é na asserção de ausências, pois o abono do segundo dia já terá sido gravado quando a consulta lançar a exceção. [app/ponto/services/veredito_celula.py:365] [app/ponto/services/veredito_celula.py:538] [app/ponto/tests/test_veredito_view.py:189]

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -532,11 +532,11 @@
         registrar_log(request or _req_para_trilha(autor), 'veredito_celula', 'CelulaDia', cel.pk if cel else 0,
                       'veredito %s do colab #%s em %s: %s' % (veredito, colaborador.pk, data, '; '.join(acoes)),
                       valor_depois={'veredito': veredito, 'acoes': acoes, 'erros': erros})
-        if veredito == 'justificado' and not erros:
-            from ponto.services.ausencia import datas_de_abono_com_batidas, texto_aviso_abono_com_batidas
-
-            aviso = texto_aviso_abono_com_batidas(datas_de_abono_com_batidas(aus))
-            if aviso:
-                # O toast do Resolver avulso coloca o ponto final ao montar a mensagem.
-                acoes = [*acoes, aviso.removesuffix('.')]
+    if veredito == 'justificado' and not erros:
+        from ponto.services.ausencia import datas_de_abono_com_batidas, texto_aviso_abono_com_batidas
+
+        aviso = texto_aviso_abono_com_batidas(datas_de_abono_com_batidas(aus))
+        if aviso:
+            # O toast do Resolver avulso coloca o ponto final ao montar a mensagem.
+            acoes = [*acoes, aviso.removesuffix('.')]
     return {'ok': not erros, 'veredito': veredito, 'acoes': acoes, 'erros': erros}
```

## 16/12 21:56 · sessao 42bdfeb45eed · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: refazer a volta com a fixture sem arquivo ignorado | onde: bin/tests/test_volta_intermediaria_rc.sh:49

**Volta descartada, rc 3.** Ao rodar a matriz Bash, usei um dublê de Git e troquei o sufixo `.log` nas cópias temporárias. Deixei passar o `porque.bak`, que a fixture criou e removeu ao sair. O padrão `*.bak` é ignorado pelo Git. `bin/tests/test_volta_intermediaria_rc.sh:12` `bin/tests/test_volta_intermediaria_rc.sh:49` `.gitignore:35`

O diff ficou na cópia para inspeção. A volta chama a suíte com cópia válida mesmo quando Ruff retorna 71. O host mede com `SECONDS` e só converte 124 ou 137 em 71 quando o contador alcança o teto de 300 ou 420 s. `bin/volta_intermediaria.sh:45–68` `bin/suite_impacto_host.sh:9–26`

**Sondas locais da tentativa descartada.** Os 12 testes Python direcionados passaram. As mutações produziram os seguintes REDs: [nao verificado]

- Repor `suite.sh` da main ou forçar `exit 1` fez o timeout sair 1 nas duas rotas da suíte real. Pular a bateria de `pre-opus` fez o selo vermelho sair 0. `bin/suite.sh:265–277` `bin/tests/test_suite_impacto.py:1050–1082`
- Rebaixar o 71 do host para 1 derrubou o teste próprio do impacto. `bin/suite_impacto.py:303–306` `bin/tests/test_suite_impacto.py:698–706`
- Apagar a comparação de tempo fez 124 e 137 antecipados saírem 71. Exigir tempo maior que o teto fez os dois casos no limite saírem 1. `bin/suite_impacto_host.sh:20–28` `bin/tests/test_suite_impacto.py:961–992`
- Restaurar a condição por `ruff_rc` fez `71:1:1` sair 71 e `71:0:71` pular a suíte, o que o marcador detectou. `bin/volta_intermediaria.sh:68` `bin/tests/test_volta_intermediaria_rc.sh:123–131`

Selo Bash sem adaptação, suíte inteira e certificação pelo Code e pelo verificador [nao verificado]. [nao verificado]

## 16/12 21:55 · sessao f9c11b47df0d · ORFAOS-DOS-CENSOS-DE-HOST · construtor · origem=Code

RESUMO: verde | proximo: fatia 3 após PAR-PELO-TURNO | onde: bin/tests/test_esmeril_celula_censo.sh:7

- A célula declara `sequencia_relogio_x_jornada` em `INTOCAVEIS` com o mesmo motivo do turno. O cabeçalho do selo registra 2 SEM DONO. `bin/esmeril_celula_censo.py:96`, `bin/esmeril_turno_censo.py:100`, `bin/tests/test_esmeril_celula_censo.sh:7`
- **Censo (`rc=0`).** Sem chamador: `8 → 8`. SEM DONO: `3 → 2`. A base regravada preserva o teto `0`. Restam `_dia_encerrado_puro` e `contador_pk_multipla_reivindicacao`. `bin/esmeril_celula_censo.py:220`, `bin/esmeril_celula_censo_de_hoje.txt:5`, `bin/esmeril_celula_censo_de_hoje.txt:9`, `bin/esmeril_celula_censo_de_hoje.txt:33`
- **Selo (`rc=1` esperado).** O vermelho listou apenas os dois nomes da fatia 3. Os plantios elevaram SEM DONO de `2 → 4` e a checagem rejeitou nominalmente os dois donos inválidos (`rc=1`). Filtrei os caminhos protegidos na cópia temporária do selo, cuja saída antes dos plantios bateu com a da raiz. `bin/tests/test_esmeril_celula_censo.sh:38`, `bin/tests/test_esmeril_celula_censo.sh:97`, `bin/tests/test_esmeril_celula_censo.sh:129`, `bin/tests/test_esmeril_celula_censo.sh:148`
- **RED-CERTO.** A checagem exigiu `2` e a marca `DECLARADO` com o motivo do turno. Falhou na base (`rc=1`) e passou com a cura (`rc=0`). O mutante removeu em memória apenas a entrada de `sequencia_relogio_x_jornada` em `INTOCAVEIS`. O censo voltou a `3`, marcou a função SEM DONO e a checagem falhou (`rc=1`). `bin/esmeril_celula_censo.py:96`, `bin/esmeril_celula_censo.py:221`, `bin/esmeril_celula_censo.py:226`

Certificação pelo Code e pelo opus e origem do `SyntaxWarning` de `\d` [nao verificado].

## 16/12 21:50 · sessao b593844097e8 · ORFAOS-DOS-CENSOS-DE-HOST · construtor · origem=Code

RESUMO: vermelho | proximo: fatia 3 após PAR-PELO-TURNO e decisão sobre o terceiro órfão da célula | onde: bin/tests/test_esmeril_celula_censo.sh:7

| Censo | Medida antes → depois | Selo |
|---|---|---|
| Célula | Total sem chamador `8 → 8`. Contador novo **3 SEM DONO**, com teto `0`. | `rc=1`. O plantio subiu de `3 → 5`. `bin/esmeril_celula_censo_de_hoje.txt:5`, `bin/tests/test_esmeril_celula_censo.sh:129` |
| Turno | Total sem chamador `6 → 6`. Contador novo **2 SEM DONO**, com teto `0`. Literais de teto `12 → 12`. | `rc=1`. O plantio subiu de `2 → 5` e o literal plantado levou o teto de `12 → 13`. `bin/esmeril_turno_censo_de_hoje.txt:5`, `bin/tests/test_esmeril_turno_censo.sh:158`, `bin/tests/test_esmeril_turno_censo.sh:166` |
| Chamado | Total sem chamador `6 → 6`, SEM DONO `0 → 0`, escritas vermelhas `2 → 0`, portas `12 → 12`, exceções `0 → 2`. | `rc=0`. O plantio de escopo elevou as escritas vermelhas de `2 → 7`. Com `save()`, as duas atribuições voltaram ao vermelho, de `2 → 4`. `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/esmeril_chamado_censo_de_hoje.txt:32`, `bin/tests/test_esmeril_chamado_censo.sh:182`, `bin/tests/test_esmeril_chamado_censo.sh:196` |

`_dia_encerrado_puro` e `contador_pk_multipla_reivindicacao` aparecem nos dois selos e ficam para a fatia 3. O terceiro nome na célula é `sequencia_relogio_x_jornada`, cujo dono nominal está declarado no turno. Regravei e conferi as três bases com a saída medida e preservei o teto `0` no novo contador da célula e do turno. `bin/esmeril_celula_censo_de_hoje.txt:6`, `bin/esmeril_celula_censo_de_hoje.txt:51`, `bin/esmeril_turno_censo.py:100`, `bin/tests/test_esmeril_turno_censo.sh:7`.

### RED-CERTO

- **Decisão 2.** O mutante isentou arquivos inteiros. O plantio protegido desapareceu da contagem. Célula veio `4` com esperado `5`, e turno veio `2` com esperado `3`. `bin/esmeril_celula_censo.py:212`, `bin/esmeril_turno_censo.py:314`, `bin/tests/test_esmeril_celula_censo.sh:124`, `bin/tests/test_esmeril_turno_censo.sh:153`.

```diff
-    sem_dono = sum((arq, qualificado) not in INTOCAVEIS
+    arquivos_protegidos = {arq for arq, _ in INTOCAVEIS}
+    sem_dono = sum(arq not in arquivos_protegidos
```

- **Decisão 5.** O mutante retirou a saída de erro. Nos dois selos, o censo retornou `0` diante de um dono removido e outro com chamador. Os plantios exigiam `1` e os dois diagnósticos nominais. `bin/esmeril_celula_censo.py:178`, `bin/esmeril_turno_censo.py:280`, `bin/tests/test_esmeril_celula_censo.sh:141`, `bin/tests/test_esmeril_turno_censo.sh:182`.

```diff
-    if donos_invalidos:
-        return 1
```

- **Decisão 6.** O mutante concedeu a exceção pelo nome do método. O plantio de escopo devolveu `3` vermelhos com esperado `7`, e o de `save()` devolveu `2` com esperado `4`. `bin/esmeril_chamado_censo.py:147`, `bin/tests/test_esmeril_chamado_censo.sh:173`, `bin/tests/test_esmeril_chamado_censo.sh:190`.

```diff
-                    declaracao = _VIVAS_ENTRE if no in temporarias else None
+                    declaracao = _VIVAS_ENTRE if mapa.get(no.lineno, (None, None))[1] == '_vivas_entre' else None
```

Identidade do checkout pelo hash, origem do `SyntaxWarning` de `\d` e certificação pelo Code e pelo opus [nao verificado].

## 16/12 21:50 · sessao d818aef3a1fa · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 8 | proximo: testar o 71 pela suite real e corrigir a classificacao na origem | onde: bin/suite.sh:277

**BLOQUEIA**

1. **RED da suíte não morde.** Repor `suite.sh` da main deixa as duas sondas verdes. Voltar a `exit 1` em `--volta` mascara o `71` e sobrevive às sondas fornecidas. A prova da volta usa uma suíte dublê. `x_red.txt:3` `bin/suite.sh:277` `bin/tests/test_suite_impacto.py:666`
2. **Ruff 71 pula a suíte com base válida.** O wrapper usa o mesmo RC para falha da base e saída do Docker. Se o Docker devolve `71`, uma suíte que devolveria `1` fica sem rodar. A main a chamava. O caso `71:1` falta na matriz. `x_diff.patch` `bin/volta_intermediaria.sh:57–69` `bin/tests/test_volta_intermediaria_rc.sh:122`
3. **O RC sozinho não prova timeout.** Um selo que termina por conta própria com `124` ou `137` vira `71` com mensagem de teto atingido. A main o marcava vermelho. O RED injeta esses números no dublê de `timeout`. Ocorrência real [nao verificado]. `bin/suite_impacto_host.sh:17–24` `bin/tests/test_suite_impacto.py:903–909`
4. **O delta excede o recorte.** A volta também muda o `2` da suíte de vermelho para uso e reclassifica a falta de `app/`, a recusa de montagem e a falha de `.porque`. O executor mantém 300/420 s. `--somente-host` encaminha RC e a fixture copia esse wrapper. Os modos da versão maior e suas fixtures estão fora do patch fornecido. `x_decisao_laco.md:16–18` `bin/volta_intermediaria.sh:29–31,45–47,64–65,94–95` `bin/suite.sh:362,849` `bin/suite_impacto_host.sh:8–17` `bin/tests/test_suite_impacto.py:113`

**RC e RED.** Host → wrapper → impacto → `vizinhos` → suíte repassa `71` e `1`. Na volta, `1` de Ruff ou suíte vence infra. A trava produz `75`, a suíte local repassa e a volta lê como `VOLTA_SEM_VEZ`. A rota remota ainda converte `3/75` em `1`. `bin/volta_intermediaria.sh:15–31,86–99` `bin/suite_impacto.py:296–306` `bin/vizinhos_da_volta.py:27–33` `bin/suite.sh:277,807,943` `bin/trava_teste.sh:35–38`

O RED fornecido acusa wrapper, impacto e executor. As asserções cobrem, respectivamente, base inválida com suíte pulada, falhas de Git no escopo e timeout simulado. No impacto, rebaixar **só** o `71` vindo do host para `1` fica descoberto por inspeção. `x_red.txt:2–5` `bin/tests/test_volta_intermediaria_rc.sh:24–36` `bin/tests/test_suite_impacto.py:794–823,933–946` `bin/suite_impacto.py:302–306`

**FILA (8).** Já vinham da main a execução direta sem árvore viva, o glob que perde selo, as consultas parciais, os dois REDs por texto, os atalhos das portas diretas, a infra que ainda vira `1` e o verde com falha de `.fim`. Os três censos têm fila própria. `x_decisao_laco.md:7–12,20` `bin/suite.sh:256–274,790–827` `bin/volta_intermediaria.sh:20–27,104–106` `app/docs/BACKLOG.md:3335`

Histórico Git e LEI-AKITA, execução dos mutantes, pré-verificação, inteira `pre-opus`, recibo de pouso no mesmo SHA e dados de produção [nao verificado]. [nao verificado]

## 16/12 21:47 · sessao 441a6272a18e · API-RETIDOS-ROTULO · leitura · origem=Code

RESUMO: achado | FECHAR | proximo: fechar a parte 2 sem pouso e devolver a medição à fila | onde: app/docs/BACKLOG.md:786

**Origem.** O backfill era item separado, ainda por medir na entrada original. Entrou no pacote depois da sonda seguinte, já no primeiro brief de construção. Os laudos foram de 2 para 3 bloqueios no mesmo arquivo, o que dispara o LAÇO. A ENTRADA-DE-OBRA pede volume em colaboradores e dias, ainda [nao verificado]. `x_entrada_1312n.md:13`, `app/docs/RELATO.md:5547,5746`, `x_brief_c1.md:24`, `x_laudo_c4.md:1`, `x_laudo_c8.md:1`, `CLAUDE.md:212–238`

**Efeito.** O app já aceita resposta válida sem exigir credor reaberto. O backfill anterior ainda podia reabrir esse credor. É comando manual, fora do cron, com escrita via `--competencia --aplicar`. A reabertura muda estado, grava ocorrência e pode ressuscitar outras perguntas e disputas. O APPLY veta competência guardada e silencia o push de disputa. Dinheiro alterado e cobrança repetida em produção [nao verificado]. `app/api/views.py:2589–2608`, `x_diff_parte2.patch:5`, `app/config/crons.py:825,882–884`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:387–406,477`, `app/chamados/services/disputa_emissao.py:1913–1922,1995–2027`, `app/chamados/models.py:1727–1741`

**Sonda.** O registro traz 911 perguntas com oferta e 716 recusas. Num retrato somente leitura, fixe `agora`, use o universo do APPLY (alcance mais complemento), cruze por pergunta a oferta da tarefa, a prévia `executar=False` e o veto `absorcao_vigente`. Conte colaboradores distintos e pares `(colaborador, dia_do_turno)` das reaberturas evitáveis. Separe recusas, ofertas vetadas pelo H4 e credores que ainda reabririam por outra pergunta. `app/docs/RELATO.md:5536`, `app/docs/BACKLOG.md:786`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:408–457`, `app/chamados/services/tarefa_do_dia.py:815–820`, `app/chamados/models.py:5046–5069`

**Se a medida justificar reentrada.** Use a oferta por instância da própria carga e o H4 que o POST já usa. Inclua na reavaliação sob a trava do colaborador os dias excluídos só pela oferta, antes de fechar o conjunto de disputas e chamados e gravar a reversão. Preserve limbo, bang, o formato público da tarefa e os testes antigos. Isso cobre os três bloqueios com as portas existentes. `app/docs/LEIS.md:60`, `app/chamados/services/disputa_emissao.py:1542`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:331–359,457–497,532–547`, `x_brief_c6.md:23`, `x_laudo_c8.md:5–7`

## 16/12 21:45 · sessao d770093ce3d0 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado | REDUZIR | proximo: preparar o delta de RC e exigir a bateria verde no SHA de pouso | onde: bin/volta_intermediaria.sh:48

Pela lei viva, a cura cabe na origem e pousa como instrumento. Os laudos passaram de 4 para 6 bloqueios, com `onde` em arquivos diferentes. O gatilho automático de LACO por repetição da inteira fica [nao verificado]. Impacto em colabs e dias [nao verificado]. `CLAUDE.md:162–179,212–219,233–238` `app/docs/LEIS.md:133` `x_laudo_vp.md:1` `x_laudo_vp2.md:1`

**Os seis achados.** Abaixo estão os produtores identificáveis no código. Ocorrência atual em produção [nao verificado].

1. **Execução no host.** O executor da main já rodava direto se a árvore viva faltasse. Os commits acrescentam execução externa na volta pelo executor da própria candidata e pelo selo que executa hooks do Git vivo. O ramo antigo é fila. As rotas novas saem do recorte. `bin/suite_impacto_host.sh:14–19` na base, `:60–89` na cópia. `bin/tests/test_hook_mensagem_em_toda_copia.sh:86–98`
2. **Selo some.** O glob da candidata já permitia perder um selo na main. Os modos só conferem os nomes visitados. Fila do executor. `bin/suite_impacto_host.sh:7–19` na base, `:104–120` na cópia.
3. **Consulta parcial.** Já era possível na main com a lista do Postgres, o `inspect` do Docker e a lista do Git. Os commits apertam as guardas, mas ainda aceitam os cortes descritos. Fila dos selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:41–50` `bin/tests/test_cpuset_de_teste.sh:50–60` `bin/tests/test_hook_mensagem_em_toda_copia.sh:35–53`
4. **Prova da candidata.** É nova a troca do `HEAD` candidato pelo da confiável no selo de montagem. A aceitação por texto no mutante do inventário e no histórico do import já vinha da main. Sai a troca de árvore. Os dois REDs antigos ficam na fila. `bin/tests/test_prepush_testa_o_commit.sh:94–114` `bin/tests/test_inventario_pessoal_no_commit.sh:74–90` `bin/tests/test_import_tardio_contra_o_ar.sh:74–86`
5. **Transição.** A incompatibilidade nasce com os modos. O executor antigo chama o selo novo inteiro na jaula. O novo barra cópia antiga quando cobra host. A porta direta da suíte já certificava só a inteira na pista. A bateria é cobrada pelo wrapper. `bin/suite_impacto_host.sh:7–19` na base, `:52–58,104–108` na cópia. `bin/suite.sh:256–274,790–827` `bin/volta_intermediaria.sh:71–79`
6. **Infra vira vermelho.** Identidade Git, `LABELS`, mudança de SHA e conversão remota de `3/75` já vinham da main. O wrapper novo ainda aceita `1` silencioso, preservando o falso vermelho nesse caso. Fila, assim como a base pulada na chamada direta com motivo final e a falha de `.fim`. `bin/suite_impacto.py:289–315` `bin/tests/test_suite_rota_pista.sh:804–805` `bin/suite.sh:256–274,799–809` `bin/volta_intermediaria.sh:19–27,104–106`

**Construir.** O menor recorte é `898fa745f` + `263ec2459`. Pouso verde desse par [nao verificado]. `x_brief.md:18–26` `x_provas.txt:1–3`

- `bin/volta_intermediaria.sh`, `bin/suite.sh` e `bin/suite_impacto.py` preservam `71` da origem ao chamador, com `VOLTA_INFRA` e suíte pulada na base inexistente. `bin/volta_intermediaria.sh:48–79,86–99` `bin/suite.sh:266–277` `bin/suite_impacto.py:296–306`
- `bin/suite_impacto_host.sh` devolve `71` no timeout, com os tetos de 300/420 s. `bin/tests/test_suite_impacto.py` alinha a fixture e os RCs, e `bin/tests/test_volta_intermediaria_rc.sh` mantém o RED e o mutante da base. `bin/suite_impacto_host.sh:18–22` `app/docs/BACKLOG.md:1524` `bin/tests/test_suite_impacto.py:117,798–825,936–956` `bin/tests/test_volta_intermediaria_rc.sh:24–36,90–100`
- Saem `8ed3d868f` e os 900 s, `19dbdfa66` e `57cb8520e` com o despacho por modos, suas fixtures e os deltas dos sete selos. ACORDA, colheita e trilha ficam fora do pouso próprio. `app/docs/BACKLOG.md:1524` `bin/suite_impacto_host.sh:9–12,104–120` `bin/tests/test_suite_impacto.py:22–25` `x_brief.md:5–7,18`

**Certificar.** No SHA limpo, rodar RED e mutante, volta com host pelo impacto, pré-verificação e inteira `pre-opus`. No pouso próprio, usar o wrapper para cobrar a bateria completa e a suíte da própria cópia, com `pista_certifica.sh` verde no log e recibo do mesmo job e SHA. Registrar o commit `LEI-AKITA` e cumprir o final do rito aplicável. Cópias em voo seguem pela mesma porta. Se o SHA de integração mudar, repetir a prova nesse SHA. Os três censos vermelhos da main têm fila própria e precisam de verde antes deste pouso. `x_brief.md:25–26` `CLAUDE.md:146–150,170–174,301–307` `bin/volta_intermediaria.sh:65–79` `bin/pista_certifica.sh:2–10` `app/docs/BACKLOG.md:3335` `x_provas.txt:1`

Adiar os selos vivos para pre-push e pouso, mesmo com `NAO MEDIDO` nominal, afrouxa o portão da volta que toca `bin/` e o do `pre-opus`. A régua cobra o glob quando roda inteira. O pre-push atual tem chamadas avulsas e pode pular o arsenal. Adiar a cobrança ou trocar o teto por 900 s exige palavra do Ronald. A dispensa antiga era restrita e expirou. `CLAUDE.md:188–192` `app/docs/CORTES.md:674,678` `app/docs/BACKLOG.md:1524,3313` `bin/regua.sh:84–92,134–145` `bin/pre-push.sh:14–19,66–70`

## 16/12 21:43 · sessao 30147db82737 · API-RETIDOS-ROTULO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: alinhar a exclusão ao H4 e revalidar a perda de oferta sob trava | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

**BLOQUEIO**

1. **A razão da tarefa diverge do veto do POST.** Na sonda em memória, `absorcao_rejeitada` manteve a reabertura com e sem carimbo. Sem carimbo, o H4 libera a resposta. Na variante já exercitada pelo teste do H4, uma `RECUSA` datada depois da absorção e inserida antes dela deu `devolvida_ao_colaborador`. O plano omitiu a reabertura e o POST do app e da web continuou vetado. A exclusão usa a razão como substituto do juiz existente, `absorcao_vigente`, que compara carimbo e ordem de inserção. `tarefa_do_dia.py:183,196,405` `models.py:5046` `disputa_emissao.py:1542,1659` `test_e4c_f5_h4_resposta_apos_absorcao.py:364` `backfill_fio_morto_e4b.py:94,108` [nao verificado]
2. **O APPLY perde a oferta que some entre o plano e a trava.** Em memória, `False → True` fez duas leituras e cancelou a reabertura. `True → False`, com a reabertura como único ato possível, fez uma leitura e deixou o credor terminal. O dia já estava fora de `executaveis` quando chegou à trava. `backfill_fio_morto_e4b.py:457,484,497,532` `test_backfill_ato_do_dia_rotulos.py:142`
3. **A c7 editou testes antigos de formato que o contrato mandava apenas apontar.** As comparações continuam cobrando as chaves, ações e donos anteriores e acrescentam o campo novo. A c8 fixa `False` no golden e mantém a igualdade integral antes e depois, inclusive a cobrança separada do CSF. `x_brief_c6.md:23` `test_e3_c8b_sem_banco.py:96` `test_e3_portas_tarefa.py:546,765` `test_e3_portas_v6_sem_banco.py:50` `test_f2_ressuscitar_tarefa_igual.py:159` [nao verificado]

**Conferência**

- **Segunda consulta removida.** Com duas perguntas no mesmo dia, a pendente ficou fora e a viva em disputa fechada continuou candidata. Para os mesmos insumos de `76f26ddc6`, o `any` continua avaliando o mesmo predicado por instância e alimenta a mesma escolha de dono e rota. `backfill_fio_morto_e4b.py:90` `test_backfill_ato_do_dia_rotulos.py:240` `pergunta_no_app.py:106` `tarefa_do_dia.py:815,834`
- **Leitores.** Backfill, calendário e `diff_e3_sombra` recebem a tarefa inteira. Só o backfill lê a chave nova. A API do app monta seu próprio item. Folha, pauta, vigia, furo e beco leem projeções. A comparação de chaves e a serialização da tarefa integral aparecem nos testes. `backfill_fio_morto_e4b.py:90` `calendario.py:115,163` `diff_e3_sombra.py:145` `views.py:2484,2504` `porta_da_tarefa` em `tarefa_do_dia.py:1189` `fora_da_folha.py:74` `pautas_dos_discordantes.py:87` `vigia_fio.py:391` `furo_sem_canal.py:97` `cadastro_realidade.py:558` `test_e3_c8b_sem_banco.py:107` `test_f2_ressuscitar_tarefa_igual.py:148` [nao verificado]
- **Rodadas e mutantes.** Em memória, a primeira rodada reabriu e a segunda deu plano vazio. Os três mutantes caíram nas asserções esperadas: `[30,31]` ao ignorar a oferta, `[]` ao espalhá-la pelo dia e `sem_porta_de_sistema` ao retirar a exceção. Produção, identidade Git e desfecho da suíte de 20.309 testes [nao verificado]. `test_e4b_classe_e_memoria.py:763` `test_backfill_ato_do_dia_rotulos.py:251,277` `x_red.txt:15` [nao verificado]

**FILA**

1. O comentário promete que o escritor aceita a oferta, como no bloqueio 1. O dublê ainda injeta `RESPONDER` e `COLABORADOR`, que o backfill deixou de ler. `consulta_do_app` segue com chamadores. `backfill_fio_morto_e4b.py:91` `test_backfill_ato_do_dia_rotulos.py:137` `views.py:2484`

## 16/12 21:40 · sessao dcb904bdb930 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: fechar a execução fora da jaula e fixar o censo pela árvore confiável | onde: bin/suite_impacto_host.sh:65

**BLOQUEIA**

1. **Código da candidata no host.** Sem o diretório vivo, `jaula()` executa direto. Pela própria cópia, o executor toma a candidata como confiável. Mesmo vindo da main, o selo de mensagem copia e executa hooks encontrados no Git vivo. A guarda pega caminho direto e texto literal, mas deixa passar delegação indireta. Esses processos herdam o acesso do host. Docker e segredos efetivamente acessíveis ficam [nao verificado]. `bin/suite_impacto_host.sh:61–89`, `bin/tests/test_suite_impacto.py:1006–1013`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:43–52,86–98`
2. **Selo apagado ou renomeado some da bateria.** O glob parte só da candidata. Apagar um selo obrigatório, ou renomeá-lo e retirar a declaração, deixa o restante sair verde. A divergência de modos só é barrada para nomes visitados. `bin/suite_impacto_host.sh:33–48,52–58,104–120`
3. **Consulta parcial pode passar.** `pg_database` devolvendo só `postgres` com rc 0 passa. `inspect` vazio com rc 0 vira “não é suíte”. A lista de worktrees pode trazer só o topo e omitir uma cópia desviada. Os casos existentes cobrem outros cortes. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:41–50`, `bin/tests/test_cpuset_de_teste.sh:51–60`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:35–53`, `bin/tests/test_suite_impacto.py:1112–1157,1304–1308`
4. **Verde sem provar a candidata.** O mundo do pre-push mede o `HEAD` e a montagem da confiável. O inventário executa o checador da candidata em Docker sem rede, com env de teste, mas aceita texto e ignora o rc do caso que morde. No import tardio, o mutante que só imprime `previstas_do_periodo` no caso histórico satisfaz o RED por inspeção. `bin/tests/test_prepush_testa_o_commit.sh:94–114`, `bin/tests/test_inventario_pessoal_no_commit.sh:65–90`, `bin/tests/test_import_tardio_contra_o_ar.sh:75–86`
5. **Pouso sem transição.** Main antiga × candidata nova barra por modos. Depois da troca, executor novo × cópia antiga também barra quando chama o host. Recorte só de app pode dispensá-lo. A porta direta da própria cópia, `bin/suite.sh --dir <cópia> --motivo 'pouso OBRA'`, pode certificar a inteira na pista, sem passar pela bateria de host. O wrapper cobra o host antes dessa porta. `bin/suite_impacto_host.sh:52–58,104–108`, `bin/suite_impacto.py:199–219,296–306`, `bin/suite.sh:256–269,790–827`, `bin/volta_intermediaria.sh:71–79`
6. **Infra ainda vira vermelho.** `71` e `1` passam pelo seletor, por `vizinhos_da_volta.py` e por `suite.sh` até o wrapper. O seletor ainda produz `1` por Git sujo ou indisponível, régua sem labels ou mudança durante seleção. A rota remota lê `3/75` e os converte em `1`. O wrapper distingue `75` quando o recebe, mas aceita `1` silencioso do host como vermelho. `bin/suite_impacto.py:289–315`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite.sh:272–277,799–809`, `bin/volta_intermediaria.sh:19–27,86–99`

**FILA**

1. `suite.sh --volta` com motivo final ainda pula a validação da base. `bin/suite.sh:256–274`
2. Falha ao gravar `.fim` ainda preserva rc 0. `bin/volta_intermediaria.sh:104–106`

Do laudo anterior, **1 e 2 corrigidos na origem**: fixture e expectativas de `71` alinhadas, timeout `124/137` vira `71` com teto de 900 s. O RED da base exige `71/VOLTA_INFRA` e suíte pulada. O **3** segue no bloqueio 6. O **4** tem commits com LEI-AKITA no anexo. Metadados Git, variantes executadas e bateria integral desta cópia [nao verificado]. `bin/tests/test_suite_impacto.py:117,798–825`, `bin/suite_impacto_host.sh:9,18–22`, `bin/tests/test_volta_intermediaria_rc.sh:24–36,90–100`, `x_commits.txt:1`, `x_provas.txt:2–3`

## 16/12 21:38 · sessao 9b2674c6065f · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suíte em PostgreSQL | onde: app/ponto/tests/test_o10d_permuta_reciproca.py:184

- `trocar_plantao` perdeu `permuta_id` e recusa `CartaPermuta` com indicação de `permutar_plantoes`. O teste cobre cartas aprovadas do mesmo grupo e de grupos diferentes, com checagem de escritas, trilhas e callbacks. [celula.py:799](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/celula.py:799) · [test_o10d_permuta_reciproca.py:578](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/tests/test_o10d_permuta_reciproca.py:578) [nao verificado]
- `editar_dia` e `permutar_plantoes` compartilham a comparação de origem, `trabalha`, DNA atual e escala geradora. A permuta também consulta a trilha para detectar reedição posterior, inclusive quando o novo DNA coincide com o cadastro atual. Os testes cobrem a repetição intacta, o DNA desatualizado e a reedição por outro autor. [celula.py:644](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/celula.py:644) · [celula.py:1165](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/celula.py:1165) · [test_o10d_permuta_reciproca.py:170](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/tests/test_o10d_permuta_reciproca.py:170) [nao verificado]
- `registrar` usa a limpeza existente para recolher o upload deste ato quando falha o `INSERT` ou a trilha. Cada falha é testada com storage próprio, conferindo a linha, a trilha e o conteúdo do arquivo anterior. [carta_permuta.py:9](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/carta_permuta.py:9) · [test_carta_permuta.py:80](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/tests/test_carta_permuta.py:80)
- Isolei os subcasos de carta inválida com rollback próprio. Fixei em 03/12 a data do substituto no teste de rollback e no comentário. [test_o10d_permuta_reciproca.py:351](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/tests/test_o10d_permuta_reciproca.py:351) · [test_o10d_permuta_reciproca.py:643](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/tests/test_o10d_permuta_reciproca.py:643) [nao verificado]

Os quatro arquivos compilaram e `git diff --check` passou. Com dependências simuladas em memória, reproduzi os três defeitos na base, conferi a cura e reproduzi cada defeito com seu mutante. A suíte Django, o RED-CERTO em PostgreSQL e a regressão O10-B ficam [nao verificado]. [config/settings/ci.py:6](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/config/settings/ci.py:6) [nao verificado]

### Mutantes

Os três diffs passaram em `git apply --check` sobre a cura.

**M1** remove a recusa pública. Na simulação, os dois pares chegaram à escrita e ao agendamento. Tamanho de `celula.py` em bytes, 115368 → 114994. [celula.py:823](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/celula.py:823)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -819,11 +819,4 @@
     dentro do atomic, ANTES de o 2o lado ser recusado e o par desfeito.
     """
-    from ponto.models import CartaPermuta
-
-    if isinstance(ausencia_cedente, CartaPermuta) or isinstance(ausencia_substituto, CartaPermuta):
-        if barrados is not None:
-            barrados.append({'dias': 0, 'de': None, 'ate': None,
-                             'texto': 'troca de plantao: CartaPermuta deve passar por permutar_plantoes'})
-        return 'recusada'
     return _trocar_plantao(ausencia_cedente, ausencia_substituto, autor=autor, motivo=motivo, agora=agora,
                           barrados=barrados, apesar_da_lavra=apesar_da_lavra, rabo_adiado=rabo_adiado)
```

**M2** restaura o `igual` da base. Na simulação, o DNA desatualizado e a reedição posterior voltaram a dar `igual`. Tamanho de `celula.py` em bytes, 115368 → 114740. [celula.py:1165](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/celula.py:1165)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1163,26 +1163,15 @@
             if _locais:
                 raise _PermutaRecusada(None)
-            trilha_pk = LogAuditoria.objects.filter(
-                acao='permutar_plantoes', valor_depois__carta_modelo='CartaPermuta',
-                valor_depois__permuta_id=_pid, valor_depois__cartas=_pks,
-            ).order_by('-pk').values_list('pk', flat=True).first()
-            if trilha_pk is not None:
-                esperado = {(colab_a.pk, d1): False, (colab_b.pk, d1): True, (colab_b.pk, d2): False,
-                            (colab_a.pk, d2): True}
-                celulas = {(c.colaborador_id, c.data): c for c in _celulas_do_ato}
-                for (cid, dia), trabalha in esperado.items():
-                    vinculo = vinculo_do_dia_carregado(cid, dia)
-                    if vinculo is None or not _celula_editada_igual(
-                        celulas.get((cid, dia)), trabalha, montar_dna(vinculo, dia, trabalha), vinculo.pk,
-                    ):
-                        break
-                else:
-                    # Uma reedição pode coincidir com o DNA atual. A trava dos donos serializa a
-                    # trilha das mesmas células, inclusive quando o relógio empata.
-                    if not LogAuditoria.objects.filter(
-                        acao='editar_dia', modelo='CelulaDia', objeto_id__in=[c.pk for c in celulas.values()],
-                        pk__gt=trilha_pk,
-                    ).exists():
-                        return 'igual'
+            # IDEMPOTENCIA: as mesmas cartas, ja permutadas, e o estado das 4 celulas o da permuta -> 'igual'
+            _esperado = {(colab_a.pk, d1): False, (colab_b.pk, d1): True, (colab_b.pk, d2): False,
+                         (colab_a.pk, d2): True}
+            _cels = {(c.colaborador_id, c.data): c for c in _celulas_do_ato}
+            if (all(k in _cels and _cels[k].origem == 'editada' and _cels[k].trabalha is v
+                    for k, v in _esperado.items())
+                    and LogAuditoria.objects.filter(
+                        acao='permutar_plantoes', valor_depois__carta_modelo='CartaPermuta',
+                        valor_depois__permuta_id=_pid, valor_depois__cartas=_pks,
+                    ).exists()):
+                return 'igual'
             _emp = _empresa_do_colab(colab_a.pk)
             if _emp is None or _emp != _empresa_do_colab(colab_b.pk):
```

**M3** remove a limpeza do upload. Na simulação, o arquivo novo ficou no storage nas duas falhas. Tamanho de `carta_permuta.py` em bytes, 3107 → 2989. [carta_permuta.py:30](/home/ronald/wt-codex-o10-d-permuta-reciproca-213401/app/ponto/portas/carta_permuta.py:30)

```diff
--- a/app/ponto/portas/carta_permuta.py
+++ b/app/ponto/portas/carta_permuta.py
@@ -29,6 +29,4 @@
                            'status': carta.status, 'tem_documento': bool(carta.documento)})
     except Exception:
-        if upload_pendente and carta.documento._committed:
-            _apagar_anexo_escrito_agora(carta, nome_antes)
         raise
     return carta
```

_3422 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
