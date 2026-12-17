# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 21:29** · publicado em **16/12/2026 21:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 21:29 · sessao d27b8e380fee · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: isolar a falha do aviso, limitar ao avulso e preservar os casos novos na pauta | onde: app/ponto/services/veredito_celula.py:535

**BLOQUEIO**

1. **A consulta pode esconder um lançamento gravado.** No Resolver, roda depois do `atomic` do veredito. No Haiku, roda em autocommit depois do `atomic` de `criar_ausencia`. Se lançar exceção, a ausência fica gravada e o sucesso vira 500. O Resolver também perde a reconciliação posterior e o Haiku perde o fecho da trilha `ia_acao_turno`. `app/ponto/services/veredito_celula.py:365` `app/ponto/services/veredito_celula.py:535` `app/ponto/views.py:3661` `app/ponto/services/ausencia.py:462` `app/core/views_ia.py:886` `app/core/views_ia.py:1007` `app/config/settings/saas.py:83`
2. **O lote já executa a consulta da fatia 1.** O POST de Justificados chama o mesmo serviço para cada data. Com várias datas, faz as leituras extras e descarta o texto do aviso. Uma falha pode interromper o lote depois de gravar parte dele. `app/templates/ponto/partials/_veredito_lote_barra.html:14` `app/ponto/views.py:3653` `app/ponto/views.py:3678` `app/ponto/services/veredito_celula.py:535`
3. **A pauta pode ocultar casos novos.** Duas semanas com os mesmos totais e outros abonos ou registradores geram outra pauta com “sem mudança”. Com mais de quatro linhas acesas, a linha nova também pode virar “e mais N”. As duas APIs descartam `ocorrencias`, e o link abre todas as aprovadas da janela. `app/pautas/semanal.py:175` `app/pautas/semanal.py:245` `app/ponto/services/vigia_ausencia.py:67` `app/api/views_mensageria.py:1428` `app/api/views_mensageria.py:2229`

**FILA**

1. **Vigia.** Mede a semana ISO anterior e usa a semana da execução para o teto. Os contadores antigos têm janelas próprias. Soma um SELECT de aprovadas e até sete chamadas por abono, cada uma relendo o histórico do colaborador. Mudam `linhas` e `total_aceso` da API do DP, `linhas` e `acesos` da revisão geral e a saída do command. Custo aceitável e uso em produção [nao verificado]. `app/ponto/services/vigia_ausencia.py:54` `app/ponto/services/vigia_ausencia.py:88` `app/ponto/turnos.py:3166` `app/pautas/semanal.py:214` `app/api/views_mensageria.py:1427` `app/api/views_mensageria.py:2229` `app/ponto/management/commands/vigiar_familia_ausencia.py:24`
2. **Relógio e RED.** As asserções antigas ficaram, mas o dia 16 fixo deixa de exercitar o ajuste de data junto ao corte padrão do dia 21. Os nove mutantes caíram no anexo. M2 mistura retratação e dia civil, mas também cai no caso de só retratadas. A suíte inteira da c3 segue [nao verificado]. `app/ponto/tests/test_veredito_view.py:16` `app/ponto/tests/test_veredito_view.py:38` `app/colaboradores/models.py:46` `x_red.txt:9` `x_red.txt:31`
3. **Rótulos antigos.** Ainda há “cinco” ou “sete” no vigia, no command, nas APIs e na ferramenta do Haiku. O horário publicado de 07:30 também diverge do cron de 08:42. `app/ponto/services/vigia_ausencia.py:11` `app/ponto/management/commands/vigiar_familia_ausencia.py:3` `app/api/views_mensageria.py:1411` `app/api/views_mensageria.py:2209` `mensageria/nucleo/ferramentas.py:1680` `app/config/crons.py:790`

**Portas e variantes.** Os cinco cenários aparecem nos testes HTTP da candidata verde do recorte. Os negativos do Resolver compartilham o controle positivo da marca restante. A consulta usa os juízes vigentes de efeito, dias e batidas. Sem fim, um tipo comum vale um dia e um indeterminado vai até hoje na porta. Minutos e meia jornada seguem o mesmo critério por dia, inclusive com marca fora da meia jornada. Batida de posto de outra empresa entra se o juiz a atribuir ao turno do mesmo colaborador. Essas variantes ponta a ponta ficam [nao verificado]. `x_red.txt:1` `app/ponto/tests/test_veredito_view.py:83` `app/ponto/tests/test_veredito_view.py:110` `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:36` `app/core/tests/test_haiku_cirurgico.py:107` `app/ponto/services/ausencia.py:258` `app/ponto/turnos.py:2931` `app/ponto/turnos.py:3166` `app/ponto/models.py:93`

Em sucesso, o aviso fica fora do chamado e do `LogAuditoria`. O comparador de toque lê a presença de `acoes` na auditoria, antes da cópia usada no toast. O Haiku fecha a trilha pelo `motivo` do JSON. `app/ponto/services/veredito_celula.py:524` `app/ponto/services/veredito_celula.py:532` `app/chamados/juizes.py:1513` `app/core/views_ia.py:887`

## 16/12 21:29 · sessao 76b07f0ec429 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: fechar as guardas na origem e repetir o RED da revisao exata | onde: app/ponto/portas/celula.py:837

**BLOQUEIO**

1. `trocar_plantao` aceita duas `CartaPermuta` aprovadas com qualquer `permuta_id` preenchido. Pela chamada direta, um par de grupos diferentes pode editar duas células sem validar grupo, papel, contraparte ou as quatro células. A porta da permuta faz essas verificações, mas a porta da troca pode contorná-las. `app/ponto/portas/celula.py:834`, `app/ponto/portas/celula.py:864`, `app/ponto/portas/celula.py:1118`
2. O `igual` da permuta pode esconder uma edição posterior. Se outra pessoa trocar o DNA mantendo `trabalha`, bastam `origem='editada'` e uma trilha histórica para devolver `igual`. Se o booleano mudar, a chamada volta às guardas. Na O10-B, `editar_dia` também compara DNA e vínculo. `app/ponto/portas/celula.py:718`, `app/ponto/portas/celula.py:1147`
3. Um upload da carta pode ficar órfão se o `INSERT` ou a trilha falhar. `registrar` faz rollback no banco, mas não limpa o storage. A porta de `Ausencia` já trata essa falha. `app/ponto/portas/carta_permuta.py:9`, `app/ponto/models.py:942`, `app/ponto/services/ausencia.py:278`
4. A asserção de trava da j3 exige `ORDER BY ...id ASC`. O arquivo disponível tem o blob da j4, que aceita `ORDER BY 1 ASC`. O verde anexado não certifica a j3 exata [nao verificado]. `app/ponto/tests/test_o10d_permuta_reciproca.py:436`

**Conferido na origem**

- Mesmo dia recusa com a frase do aval. Na validação para escrever, ausência viva barra qualquer das quatro células, inclusive a iniciada antes com fim em aberto e a parcial em minutos na data registrada. Rejeitada passa. A parcial noturna pertence à data de início. `app/ponto/portas/celula.py:1008`, `app/ponto/portas/celula.py:1103`, `app/ponto/turnos.py:2972`, `app/ponto/models.py:772`
- A permuta relê a decisão sob trava. A ordem da lista é indiferente. PK duplicado ou carta de outro grupo recusa, e os avisos saem na ordem espera, documento, rejeição. `app/ponto/portas/celula.py:1110`, `app/ponto/portas/celula.py:1134`, `app/ponto/tests/test_o10d_permuta_reciproca.py:168`
- A O10-B continua usando `Ausencia`. Contra a main, ganhou travas e passou a julgar e recalcular após o commit do par. Os caminhos isolados das duas trocas travam colaborador → carta → célula. `decidir()` só trava a carta e, isoladamente, não fecha ciclo. `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:842`, `app/ponto/portas/celula.py:897`, `app/ponto/portas/carta_permuta.py:41`
- A porta é a única escrita explícita de `CartaPermuta` encontrada. Registrar e decidir só gravam documento e trilha. O efeito em jornada, célula e fechamento vem da troca aplicada. A decisão guarda autor, antes, depois e motivo no mesmo atomic. A troca guarda também o nome do arquivo, como a O10-B. A sombra mascara o campo e o texto da auditoria. `app/core/tests/test_censo_escritas.py:361`, `app/ponto/portas/carta_permuta.py:16`, `app/ponto/portas/carta_permuta.py:41`, `app/ponto/portas/celula.py:883`, `bin/sombra_regras_pessoais.py:64`, `bin/sombra_regras_pessoais.py:94`, `bin/sombra_regras_pessoais.py:148`

**FILA**

1. O BACKLOG ainda diz `d1=d2 aceito` e não registra a tela como fatia 2. `app/docs/BACKLOG.md:2780`
2. Compor `decidir()` e permutar no mesmo atomic externo permite ciclo carta → colaborador contra colaborador → carta. `decidir()` exige autor com PK, sem checar papel de DP. Chamador de produção e concorrência real [nao verificado]. `app/ponto/portas/carta_permuta.py:27`, `app/ponto/portas/celula.py:1100`
3. A consulta de competência não compartilha a trava de empresa do TXT. A exportação pode ocorrer entre a última checagem e o commit da troca. Ocorrência em produção [nao verificado]. `app/ponto/portas/celula.py:692`, `app/folha/views.py:135`, `app/folha/views.py:266`
4. A 0081 tem um `CreateModel`, compatível por inspeção e reversível no esquema. A carta fica fora do ZIP de ausências. `makemigrations --check`, reversão executada, retenção após gravação bem-sucedida e isolamento em PostgreSQL [nao verificado]. `app/ponto/migrations/0081_cartapermuta.py:14`, `app/ponto/models.py:937`, `app/ponto/services/atestados_lote.py:135`, `app/tenants/test_isolamento.py:35`
5. No recorte, M1–M5 atingem espera, dias cedido/assumido, espera de documento e anexo. M6/M7 atingem grupo e papel, mas o primeiro aceite deixa trilha e contamina subcasos seguintes. M8 sela a frase, M9 a redecisão e M10 a trilha. O P1 passou a cobrir o callback da troca e perdeu o alvo em `editar_dia` avulso. O comentário do rollback diz 21/11, enquanto o teste usa 03/12. RED na base literal [nao verificado]. `app/ponto/tests/test_o10d_permuta_reciproca.py:104`, `app/ponto/tests/test_o10d_permuta_reciproca.py:221`, `app/ponto/tests/test_o10d_permuta_reciproca.py:321`, `app/ponto/tests/test_o10d_permuta_reciproca.py:383`, `app/ponto/tests/test_o10d_permuta_reciproca.py:572`, `app/ponto/tests/test_carta_permuta.py:40`, `app/colaboradores/tests/test_feriado_matriz_p1.py:70`

## 16/12 21:22 · sessao cbfccd9ea728 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir e reduzir o recorte ao previsto lavrado | onde: app/folha/causas.py:49

**1. O que separa os dias.** A ata já grava `minutos_previstos`. No intermitente convocado de x_2, a grade leva **360 previstos e 360 realizados** mesmo após a parcial trocar o rótulo para `ausencia`. Na folga comum de x_1, são **0 previstos e 210 realizados**. O leitor já entrega os dois valores, as lâmpadas posicionais `·I1/·I2` do intermitente, as marcas `I` da folga e o insumo `trabalha + ata`. O vínculo gerador e o `dna.tipo_ciclo` identificam o ciclo, sem registrar uma convocação formal. `app/escala/utils.py:1524,1716,1944,1969,2224` · `app/ponto/services/cartorio.py:749,773` · `app/escala/services/leitor_celula.py:179,549` · `app/ponto/management/commands/gerar_celulas.py:104` · `x_1_laudo_c12.md:5` · `x_2_laudo_c10.md:5`

`eh_dia_trabalho` lê a célula e `dia_sem_trabalho` responde **sim** para ambas as parciais com `trabalha=False`. Até `ata.precedencia.era_dia_previsto` vem desse `False`. Nenhum desses juízes distingue os dois casos. A grade já faz a distinção operacional e a lavra em `minutos_previstos`. A razão histórica de uma ata sem esse campo fica [nao verificado]. `app/escala/models.py:1208,1233` · `app/chamados/juizes.py:520` · `app/ponto/precedencia.py:358,407` · `app/ponto/services/cartorio.py:2386` · `app/escala/utils.py:2224`

**2. Portas de produção.** PWA e API chegam a `criar_ausencia`. O veto admite parcial em folga de template ou em dia intermitente sem previsão. Folga já lançada e sobreposição são vetadas, e a exigência de jornada é específica de `falta`. O DP aprova com ou sem período, e os sinais de ausência e batida chegam ao cartório. O app grava batidas que alimentam tanto o intermitente posicional quanto a folga trabalhada. A incidência das combinações na Juliani fica [nao verificado]. `app/ponto/views.py:2766,2838,2874` · `app/api/views.py:660,1777` · `app/ponto/services/ausencia.py:521,1069,1102` · `app/ponto/precedencia.py:430,461,510,536` · `app/ponto/signals.py:97,158,170` · `app/escala/utils.py:1689,1944,2215`

O **Resolver** grava `is_intervalo` com hora quando materializa uma das duas pontas internas de uma grade de trabalho com quatro marcos. Ele recusa a folga já formada e a grade já rotulada `ausencia`. Há caminho de cadastro para uma célula antes prevista virar folga depois da gravação, por correção de âncora, preservando as batidas. Na relavra, a marca ganha lâmpada `I` se houver slot livre na régua de intervalo livre. A sequência completa de x_1 pela porta e sua ocorrência em produção ficam [nao verificado]. `app/ponto/urls.py:58` · `app/ponto/services/veredito_celula.py:399,448,489` · `app/ponto/registro_batida.py:223` · `app/colaboradores/services/vinculo.py:282` · `app/escala/signals.py:124` · `app/ponto/portas/celula.py:345` · `app/escala/utils.py:1498,1517,1969`

**3. DECIDIDO PELA LEI 7b, L-061 e L-088: REDUZIR ESCOPO | contestável.** No diagnóstico mensal, substituir *casada + realizado* pela previsão positiva já lavrada para a parcial com `trabalha=False`. A c12 promove a folga de x_1 a previsto usando lâmpadas de intervalo. Excluir ambos e escrever `indeterminado` com o fato é honesto sobre a incerteza, mas subconta o intermitente de x_2 se `P` se apresenta como total previsto. No legado mostrado pelo diff, ambas as parciais já ficavam fora de `P`. Na folga isolada, trocar `sem_previsao_escala` **0/0** por `indeterminado` perde especificidade sem corrigir o placar. A equivalência exata do diff com `1379f63ee` fica [nao verificado]. `CLAUDE.md:175,218` · `app/docs/LEIS.md:97,122` · `app/folha/causas.py:49,60,70` · `x_7_diff_obra.txt:45` · `x_1_laudo_c12.md:5` · `x_2_laudo_c10.md:5`

**4. Sonda.** `c_*` subdivide **a**, e `b_*` dá o cruzamento pedido para decidir o brief. `d` conta a flag gravada numa batida apurável e `d_I_lavrado` conta a lâmpada `I` com hora entregue pelo leitor. A sintaxe foi conferida. Execução Django e contagens [nao verificado]. `app/ponto/turnos.py:2682,3001,3036` · `app/escala/servico_jornada.py:15` · `app/escala/services/leitor_celula.py:179,489` · `app/ponto/models.py:30`

```python
from django.db import connection as _c; _c.set_schema('juliani')
from datetime import date
from itertools import groupby
from operator import attrgetter
import json

from django.db import transaction
from django.utils import timezone
from chamados.juizes import ausencia_parcial_cobra_o_resto
from escala.models import CelulaDia, TipoEscala
from escala.services.leitor_celula import grade_da_celula
from escala.servico_jornada import escala_vigente
from ponto.catalogo.ausencias import parciais_vigentes
from ponto.models import Ausencia
from ponto.supra_juiz import _celulas_com_hora
from ponto.turnos import batidas_apuraveis, cobre_parte_do_dia, dia_das_batidas

ini, fim = date(2026, 7, 1), timezone.localdate()
grupos = ("intermitente", "comum", "sem_vinculo")
n = dict.fromkeys(("a", "a_lavrada", "b", "d", "d_I_lavrado"), 0)
n.update({f"{k}_{g}": 0 for k in ("b", "c") for g in grupos})

with transaction.atomic():
    with _c.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    tipos = parciais_vigentes()
    aprovadas = (Ausencia.objects.filter(data__range=(ini, fim), status="aprovada", tipo__in=tipos)
                 .select_related("colaborador").order_by("colaborador_id"))
    for _, linhas in groupby(aprovadas.iterator(chunk_size=500), attrgetter("colaborador_id")):
        parciais = [a for a in linhas if cobre_parte_do_dia(a, parciais=tipos)]
        if not parciais:
            continue
        colab = parciais[0].colaborador
        datas = {a.data for a in parciais}
        cels = {c.data: c for c in CelulaDia.objects.filter(
            colaborador=colab, data__in=datas, trabalha=False
        ).select_related("escala_geradora__tipo_escala")}
        if not cels:
            continue
        mapa = dia_das_batidas(colab, min(cels), max(cels))
        pks = [pk for pk, dia in mapa.items() if dia in cels]
        batidos = {mapa[pk] for pk in pks}
        intervalos = {mapa[pk] for pk in batidas_apuraveis(colab).filter(
            pk__in=pks, is_intervalo=True
        ).values_list("pk", flat=True)}
        for data, cel in cels.items():
            ec = escala_vigente(colab, data, celulas={(colab.pk, data): cel})
            grupo = "sem_vinculo" if ec is None else (
                "intermitente" if ec.tipo_escala.tipo_ciclo == TipoEscala.CICLO_INTERMITENTE else "comum"
            )
            dia, = grade_da_celula(colab, data, data, celulas={data: cel})["dias"]
            n["a"] += 1
            n["a_lavrada"] += ausencia_parcial_cobra_o_resto(dia)
            n[f"c_{grupo}"] += 1
            n["b"] += data in batidos
            n[f"b_{grupo}"] += data in batidos
            n["d"] += data in intervalos
            n["d_I_lavrado"] += any(c.get("tipo") == "I" for c in _celulas_com_hora(dia["celulas"]))

print(json.dumps(n, sort_keys=True))
```

**5. Brief da volta curta**

**CENSO FECHADO** — célula e DNA vêm do gerador, o ajuste escreve a batida, a grade escreve previsão e cobertura, o cartório lavra e o leitor projeta. O único chamador mensal de `classificar_causa` grava `causa_espelho`, lida pela lista, pelo lote, pelo Retrato e pelo hash. A volta altera só `causas.py` e seus testes. `app/ponto/portas/celula.py:1038` · `app/ponto/services/veredito_celula.py:489` · `app/escala/utils.py:1310,2224` · `app/ponto/services/cartorio.py:773,2183` · `app/escala/services/leitor_celula.py:549` · `app/ponto/services/fechamento.py:1323,1413` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:416` · `app/ponto/portas/regen_exportada.py:56`

**DECISÕES**

1. **Ler a previsão lavrada.** RED pela grade, lavra e leitura. Intermitente de x_2 com parcial furada ao lado deve dar **P=2, F=1, O=1, `falta_real`**. Folga de x_1 no mesmo arranjo deve dar **P=1, F=1, O=1, `indeterminado`**. Folga isolada deve dar **0/0, `sem_previsao_escala`**. Mutante único volta à guarda de casada com realizado. `app/folha/causas.py:49,70,153,172` · `app/folha/tests/test_causas.py:811` · `x_1_laudo_c12.md:5`
2. **Escrever o fato no aviso do misto indeterminado.** RED de x_1 com **“dia com parcial aprovada, 0 minuto previsto e 210 minutos realizados”**, mantendo **P=1, F=1, O=1**. Mutante único omite o fato da evidência. `app/folha/causas.py:175,177` · `app/templates/ponto/_fech_linha.html:31` · `x_1_laudo_c12.md:5`

Se **`b_intermitente=0`**, sai do aceite a recuperação medida desse grupo e fica o RED do contrato lavrado. Se **`b_comum=0`**, fica o negativo de previsão e o aviso específico de x_1 sai do aceite em produção. Se **ambos forem zero**, fica só a decisão 1, com a parcial em dia previsto como alvo da obra. Zero mede a amostra, e a porta continua sendo a prova do caso. `CLAUDE.md:163,175,233` · `app/docs/BACKLOG.md:929` · `app/folha/tests/test_causas.py:811,833`

## 16/12 21:15 · sessao 0903f3a590dd · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: preservar a folga com batidas de intervalo no recorte de previstos | onde: app/folha/causas.py:49

**BLOQUEIA**

1. **A c11 transforma folga trabalhada em dia previsto.** Reproduzi em memória uma folga de escala com parcial aprovada, batidas 08h–12h e intervalo marcado 10h–10h30. A ata leva **zero previsto, 210 min realizados, duas marcas de intervalo e duas órfãs**. As marcas de intervalo satisfazem a guarda da c11. Com outra parcial furada, sai `falta_real`, **P=2/F=1/O=1**. Mantida a folga fora de P, sai `indeterminado`, **P=1/F=1/O=1**. Só com essa folga na janela, a c11 também troca o legado `sem_previsao_escala` 0/0 por `orfa_isolada` 1/0. A porta de ajuste grava `is_intervalo` e o montador aloca essas marcas mesmo em folga. Execução integrada [nao verificado]. `app/ponto/services/veredito_celula.py:448` · `app/ponto/services/veredito_celula.py:489` · `app/escala/utils.py:1944` · `app/escala/utils.py:1969` · `app/folha/causas.py:49` · `app/folha/causas.py:153`

**Conferência**

- As linhas (i)–(ix) estão na ordem. Quando a seleção fica vazia, causa, contagens e evidência seguem a base. A c11 cura o caso 02h–08h do laudo e a c12 cobre a entrada sem par. `app/folha/causas.py:54` · `app/folha/causas.py:156` · `x_diff_obra.txt:45` · `app/folha/tests/test_causas.py:811` · `app/folha/tests/test_causas.py:833`
- `sem_celula` chega sem a chave e entra em A por curto-circuito. Todo dia com célula leva o insumo, inclusive com ata vazia. Se uma grade defeituosa gerar `KeyError`, o fechamento segue e grava `causa_espelho=None`. `app/escala/services/leitor_celula.py:517` · `app/escala/services/leitor_celula.py:559` · `app/folha/causas.py:133` · `app/ponto/services/fechamento.py:1323` · `app/ponto/services/fechamento.py:1413`
- Lista e lote exibem causa e evidência. O Retrato usa a causa dos já retidos e mantém `dias_trocados` para o legado. Os contadores do JSON entram no hash e ficaram sem leitor funcional localizado. Minutos, valores, retenção e TXT usam entradas próprias. `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279` · `app/folha/retrato_folha.py:1173` · `app/ponto/portas/regen_exportada.py:56` · `app/ponto/services/fechamento.py:1292` · `app/folha/export.py:838` · `app/folha/export.py:1093`

**FILA**

1. Exportada fora da guarda pode mudar JSON e hash, com trilha. `app/ponto/portas/regen_exportada.py:289`
2. Órfã sem ata ou na borda da demissão pode ficar fora de O. `app/escala/services/leitor_celula.py:58` · `app/ponto/services/espelho.py:508`
3. Ata antiga sem `minutos_realizados`. Produtor histórico [nao verificado]. `app/ponto/services/cartorio.py:773`
4. O juiz ainda responde “sem trabalho” para intermitente trabalhado com `trabalha=False`. A c11 contorna a resposta no mensal. `app/chamados/juizes.py:520` · `app/folha/causas.py:49`
5. O comentário promete chaves iguais, embora `pendente` seja condicional. O ramo `P` vazio repete uma condição que a entrada já exclui. `app/escala/services/leitor_celula.py:203` · `app/escala/services/leitor_celula.py:212` · `app/folha/causas.py:54` · `app/folha/causas.py:156`
6. O anexo registra 214 verdes e os quatro mutantes c10/c11 falhando nos testes esperados. (ix) segue sem mutante direto. O `c8_2` acusa casos com O=0, nos quais só omitir O não altera o resultado. A mutação literal caiu em memória no caso com O=1. As expectativas antigas conferidas foram preservadas. Patches antigos completos, suíte integrada, commits e recuperação em produção [nao verificado]. `x_red.txt:1` · `x_red_c11.txt:19` · `app/folha/tests/test_causas.py:49` · `app/folha/tests/test_causas.py:134` · `app/folha/tests/test_causas.py:146`

## 16/12 21:10 · sessao 642c7553a865 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs pelas portas e executar a suíte | onde: app/ponto/tests/test_par_pelo_turno_v6_volta18.py:40

A cura está nos oito arquivos do brief. A sintaxe e `git diff --check` passaram. Os cinco patches de mutação abaixo passaram em `git apply --check`. As sondas em memória distinguiram a candidata dos mutantes da cauda, da escolha do dono, do veto diário e da ordem das travas. POSTs, lavras com Django, SQL real, corrida PostgreSQL e suíte completa [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:40,76,122` · `app/ponto/tests/test_par_pelo_turno_acervo.py:259` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:307`

1. **Gestão.** A L-084 afastava a janela geométrica e o `sim` dependia dessa janela para classificar a cauda. O marco C9 agora permanece às 07h nos dois estados, com a L-084 preservando a geometria das batidas. A sonda deu **1.020 min trabalhados, 480 min de base, 540→0 min pendentes e HE 0/0→120/420**. O teste confere o POST, o mensal, a diária e a segunda relavra. O Espelho alimenta a Gestão com a publicação da partição, e o fechamento consome as faixas. As alterações do motor em `3390–3392,3399,3406` estão na **tabela 2, linha 51**, âncora main `3053–3063`. `app/ponto/motor_calculo_v2.py:2147,2173,3390` · `app/ponto/services/espelho.py:421,430` · `app/ponto/services/he_pendente_lavrado.py:102` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:40` · `x_gabarito_e_limites_do_motor.md:51`
2. **Dono do par.** A cobertura da primeira fatia podia consumir os PKs antes de a vencedora receber o dia. O fechamento consulta `vinculo_do_dia` antes do recorte da fatia elegível e entrega os dias de crédito ao motor. Na sonda de seleção, a ativa `05–09` venceu nas duas ordens, inclusive com geradora na véspera. O teste exige os mesmos dois PKs uma vez, **240 min e HE 0/0** no mensal e na diária. Recalcular e Espelho leem a mesma composição. `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:422,478,577,1201` · `app/ponto/services/espelho.py:1218` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76`
3. **Admissão no motor.** Retirei `_pares_admitidos_he` do motor e do fechamento. A troca confirmada tem precedência e o veto por dia fica na **tabela 2, linha 52**, âncora main `2707`, correspondente a `2961–2967` da candidata. A remoção da preparação corresponde ao laço main `2660–2667`, na mesma linha da tabela. A exclusão após main `2716` devolve o fluxo direto ao cálculo naquele ponto. O selo verifica o módulo inteiro do motor. `app/ponto/motor_calculo_v2.py:2891,2961,2976` · `app/ponto/services/fechamento.py:577` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:122` · `x_gabarito_e_limites_do_motor.md:52`
4. **Backfill B3.** O veto mensal alcançava o dia Comercial da mesma pessoa. A porta consulta `tem_fatia_com_he_por_jornada` com `dia=` sob a trava da Empresa. Na sonda, o Comercial recebeu `True` e a linha 12x36 preservou o `NULL` e o carimbo. O comando informa os dias vetados. Fiz o `--apply` usar uma única passagem na transação para que a reversão, salva antes do commit, liste as escritas efetivas. `app/ponto/services/dia_pago.py:728,735,751` · `app/ponto/management/commands/apurar_furo_da_exportada.py:115,124,192` · `app/ponto/tests/test_par_pelo_turno_acervo.py:259`
5. **Restauração B5.** O mensal era travado sem passar pela trava da Empresa usada pelo TXT. No `desvio_o68b --reverter`, a ordem agora é **Empresa → Colaborador → Mensal**, com releitura do dono antes da restauração. A trava fica no comando. Isso preserva a ordem de `diff_reclassificar_partido`, que pode chamar a restauração depois de recalcular a frota, e das duas portas de restauração da 09. O selo verifica a ordem no SQL e exige que a conferência de **30 min**, diante de **60 min gravados**, deixe o mensal aberto e gere zero TXT. `app/ponto/management/commands/desvio_o68b.py:197,200,209` · `app/ponto/services/fechamento.py:2008` · `app/ponto/management/commands/diff_reclassificar_partido.py:256,285` · `app/ponto/management/commands/aplicar_09_corte_b.py:249,296` · `app/ponto/management/commands/aplicar_09_he_intra.py:147` · `app/folha/views.py:142,255,303` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:307`

### Mutantes contra a candidata

**1. Exigir janela geométrica para o `sim`.** Na sonda, a autorização perdeu a HE da cauda. `app/ponto/motor_calculo_v2.py:3392`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3391,3 +3391,3 @@
                 janela is not None or self._empresa_da_janela_do_dia(dia_decisao) is not None)
-            autorizado = estado == 'autorizado' if janela_c9 else bool(janela and janela['autorizado'])
+            autorizado = bool(janela) and (estado == 'autorizado' if janela_c9 else janela['autorizado'])
             padrao = {**janela, 'autorizado': False} if janela else None
```

**2–3. Admitir pela primeira vigência que cobre o dia.** Na sonda, o encerrado venceu quando veio primeiro. `app/ponto/services/fechamento.py:427`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -426,3 +426,3 @@
                 dia = fatia_ini + i * um_dia
-                dono, _ = carregar_dono(dia)
+                dono = next((v for v in escalas if vinculo_cobre_a_data(v, dia)), None)
                 if dono is not None and dono.pk == esc.pk:
```

**3. Selo estrutural.** Reintroduzir a leitura de `_pares_admitidos_he` e a admissão após main `2716`. `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:122`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2891,2 +2891,3 @@
         _prev_identidade = jornada_anterior = None
+        pares_admitidos = getattr(self, '_pares_admitidos_he', set())
         self._veredito_em_calculo: Optional[tuple] = None
@@ -2976,2 +2977,6 @@
                 continue  # jornada da competencia seguinte
+            if identidade is not None and saida_julgada is not None:
+                if identidade in pares_admitidos:
+                    continue
+                pares_admitidos.add(identidade)
             # BUG 100 (09/09): entra o que a AUTORIDADE julgou ser intervalo
```

**4. Omitir `dia=`.** Na sonda, o veto alcançou as duas linhas e o Comercial ficou nulo. `app/ponto/services/dia_pago.py:737`

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -736,3 +736,3 @@
             vetados = {d for _pk, d, _lav in abertas if tem_fatia_com_he_por_jornada(
-                colab.empresa, mes, ano, colaborador_id=colab.pk, dia=d)}
+                colab.empresa, mes, ano, colaborador_id=colab.pk)}
         gravaveis = [(pk, d, lav) for pk, d, lav in abertas if d not in vetados]
```

**5. Suprimir a trava da Empresa.** Na sonda, a sequência começou pelo Colaborador e seguiu para o Mensal. `app/ponto/management/commands/desvio_o68b.py:197`

```diff
--- a/app/ponto/management/commands/desvio_o68b.py
+++ b/app/ponto/management/commands/desvio_o68b.py
@@ -144,3 +144,3 @@
         from ponto.models import FechamentoMensal
-        from folha.export import classificar_export, travar_entrega
+        from folha.export import classificar_export
         from ponto.services.fechamento import restaurar_fechamento
@@ -196,4 +196,2 @@
             with transaction.atomic():
-                for empresa_id in sorted(empresas):
-                    travar_entrega(empresa_id)
                 PerguntaDisputa.trava_na_ordem(sorted(atingidos))
```

## 16/12 20:59 · sessao a9ad605b7ead · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a candidata e os REDs | onde: app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:407

**B1.** O selo contava a falta de mensal antes de consultar o cadastro. A classificação agora fornece a mesma decisão cadastral ao selo e à recusa por consulta usada pelo clique e pelo `regerar_txt_dominio --aplicar`. Em memória, A sem código e sem mensal ficou fora da lista `sem medida`, e as duas portas emitiram só B, com `0150=50`. Com código e sem mensal, A vetou as duas emissões. [Classificação](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/export.py:63) · [Selo](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/porta_export.py:575) · [Clique](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/views.py:203) · [Regerador](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/management/commands/regerar_txt_dominio.py:139) · [RED](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:407)

**B4.** O clique retornava pelo selo vermelho antes de coletar o aviso. O comando compartilhado pelo clique e pelo cron agora encaminha motivo, batidas e escala ao escritor de Pauta após concluir a transação do selo. Em memória, dois cliques recusados e uma rodada `--rollout` deixaram zero TXT, uma Pauta com as duas batidas e a escala, e as lavras mensal e diária de 8 h intactas. [Retorno do clique](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/views.py:150) · [Publicação](/home/ronald/wt-codex-par-pelo-turno-205301/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:234) · [Cron](/home/ronald/wt-codex-par-pelo-turno-205301/app/config/crons.py:1928) · [Deduplicação](/home/ronald/wt-codex-par-pelo-turno-205301/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:104) · [RED](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:436)

**Verificação local.** Sete testes em memória passaram na candidata. Os dois REDs falharam na base e voltaram a falhar com seus mutantes. B1 recolocou A em `sem medida`. B4 manteve a recusa e deixou zero Pautas. Suíte inteira, banco e produção [nao verificado]. [Falha B1](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:420) · [Falha B4](/home/ronald/wt-codex-par-pelo-turno-205301/app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:456) [nao verificado]

### Mutante B1

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -576,10 +576,8 @@
     ids_classificados = {it['colaborador_id'] for it in itens}
     ids_impedidos = {it['colaborador_id'] for it in itens if it['motivo'] in _IMPEDIMENTOS_INDEPENDENTES_DO_TXT}
     sem_mensal = elegiveis_he - ids_classificados
-    impedidos_sem_mensal = {cid for cid, colab in Colaborador.objects.in_bulk(sem_mensal).items()
-                            if impedimento_cadastral_do_txt(colab, fim)}
     sem_medida_he.extend({'colab': cid, 'motivo': 'sem fechamento para a classificação'}
-                         for cid in sorted(sem_mensal - impedidos_sem_mensal))
+                         for cid in sorted(sem_mensal))
     ids_a_medir = (elegiveis_he & ids_classificados) - ids_impedidos
     dias_elegiveis_he = {}
     if ids_a_medir:
```

### Mutante B4

```diff
--- a/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
+++ b/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
@@ -217,7 +217,7 @@
                 # segue EM_CURSO e `encerrar` a da por FALHOU.
                 try:
                     r = medir(emp, mes, ano)
-                    avisos_consulta = r.pop('avisos_consulta', {})
+                    r.pop('avisos_consulta', {})
                     res = concluir(emp, mes, ano, linha, r)
                 except Exception as e:                      # noqa: BLE001 -- empresa sem TXT nao derruba
                     if not self._fechar(emp, _pe.encerrar, linha, _pe.FALHOU, motivo='nao pude medir: %s' % e):
@@ -230,8 +230,6 @@
                                   % (emp.pk, mes, ano))
                 compartilhadas.append(emp.pk)
                 continue
-            if avisos_consulta:
-                _pe.publicar_avisos_consulta_do_txt(emp.pk, mes, ano, avisos_consulta, avisos_consulta.keys())
             # `nao medi cartao x TXT` e `dois numeros para uma quantidade` sao o juiz `resultado_de`: a
             # empresa fica FALHOU com o motivo, e o selo sai VERMELHO no fim, depois das outras.
             if res['resultado'] == _pe.FALHOU_R:
```

## 16/12 20:57 · sessao 8e1e1a02809c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 3 | fila 3 | proximo: selar o sim pelo POST e entregar o par à fatia dona | onde: app/ponto/motor_calculo_v2.py:3394

**1. BLOQUEIA se a Gestão oferece e aceita 540 min na 11 aberta.** A L-084 admite duas leituras: afastar qualquer uso do marco das 07h, o que retiraria a oferta, ou afastar o recorte geométrico e preservar a classificação da cauda C9 pelo aval posterior. Adoto a segunda. O Espelho lê corretamente os **540 min** publicados. O motor tira a retenção após o `sim`, mas perde a ponta porque ainda exige `janela` para reconhecê-la como autorizada. Com limite de 720, a main fecha `23–16` sem C9 pela exceção da L-084 e dá **120/180** antes e depois. A PAR melhora o pendente para **0/0** e cria a promessa de 540 que a relavra não cumpre. `app/docs/LEIS.md:117–118` · `app/docs/PROMPTS.md:250,2852,3668` · `app/ponto/services/espelho.py:729–731` · `app/ponto/motor_calculo_v2.py:1887–1899,2173–2188,3393–3415` · `f14150f0b/app/ponto/turnos.py:1437–1453` · `f14150f0b/app/ponto/motor_calculo_v2.py:3146–3166`

Batida → cron `lavrar_he_pendente` → Gestão → POST `gestao-he/decidir/` → relavra por evento. Na partição existente, com janela empresarial vigente e foto respondida, conservar o marco C9 nos dois estados e mover a mesma cauda para `autorizadas` no `sim`. RED pelo POST e relavra: **C9 960/1.020, T1.020, base 480, pendência 540→0, HE 0/0→120/420** no mensal e no `DiaPago`. Mutante volta a exigir a janela geométrica para aceitar o `sim`. Motor: **tabela 2, linha 51**, main **3053–3063**, candidata **3393–3415**. POST e lavra executados [nao verificado]. `app/ponto/urls.py:11,17,19` · `app/config/crons.py:1691` · `app/templates/ponto/gestao_he.html:261–264` · `app/ponto/portas/he.py:219–255` · `x_gabarito_e_limites_do_motor.md:51`

**2. BLOQUEIA se os dois vínculos elegíveis julgam os mesmos PKs no mesmo dia sem geradora.** O juiz de vigência escolhe o ativo `05–09`, logo o devido é **240 min uma vez, HE 0/0**, com previsto e janela sadios. A montagem da fatia ainda admite por cobertura e o encerrado `08–12` passa primeiro. A main soma as duas fatias: **60+240=300**, se ambas fecharem como no vetor. A candidata troca esse excesso por **60** e perde o crédito da dona. Número pela porta da main [nao verificado]. `app/escala/alimentacao.py:240–298` · `app/ponto/services/fechamento.py:397–452,1093–1098` · `app/ponto/motor_calculo_v2.py:2962–2980` · `f14150f0b/app/ponto/services/fechamento.py:389–437`

A tela **Vincular** fecha a vigência anterior sobreposta em D−1. O comando oficial `corrigir_escala_retroativa --apply --novo-trecho` pode criar o encerrado ao lado do ativo e deixar o dia sem célula quando o piso da regeneração é posterior. Batida e **Recalcular** levam a entrada à apuração. O censo de produção deve contar, por empresa e competência aberta, os colaborador-dias sem geradora com ativo e encerrado mais antigo cobrindo o dia, quantos têm ambos elegíveis e quantos repetem **os mesmos PKs** nos dois juízos. Cruzar dono, origem cadastral e minutos devidos e gravados no mensal e diário. Ocorrências [nao verificado]. `app/colaboradores/services/vinculo.py:213–249,972–979` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192–197,223–245` · `app/ponto/urls.py:11,31` · `app/ponto/services/fechamento.py:1194–1197`

**3. BLOQUEIA enquanto a admissão depois da main :2716 ficar no diff.** A leitura de donos em **2868–2869** cabe em **2630–2636** e o veto em **2962–2967** cabe em **2707**, pela linha 52 da tabela 2. A preparação em **2892** está junto ao laço coberto por **2660–2667**. Já **2977–2980**, linha por linha, acrescenta condição, consulta, descarte e registro depois de **2716**. A main segue direto para o cálculo. Esse mecanismo novo, acionado pelo mesmo Recalcular, criou o descarte do item 2. A remissão a `x_decisao_da_lei.md:83–84` para esse `!` fica [nao verificado]. O limite vem da tabela e do alcance literal do aval. `x_gabarito_e_limites_do_motor.md:52` · `f14150f0b/app/ponto/motor_calculo_v2.py:2707–2719` · `app/ponto/motor_calculo_v2.py:2868–2869,2892,2962–2980` · `CLAUDE.md:189–192`

**Cura conjunta de 2 e 3.** No fechamento, usar `vinculo_do_dia` também sem geradora para montar os dias de crédito da fatia elegível, antes de o recorte excluir um dia da vencedora. Preservar o lote de contexto e a precedência da troca confirmada. Entregar os dias ao veto já existente na âncora **2707** e retirar o conjunto compartilhado e a inserção de **2716**. RED pelo Recalcular: **um par pelos dois PKs, 4 h no mensal e na diária, HE 0/0**, nas duas ordens de fatia. Mutante devolve admissão pela primeira cobertura. A conferência do diff barra a reinserção em **2716**. Isso fecha 2 e 3; o item 1 precisa da cura própria da partição. Casos de mesmos PKs julgados em dias distintos [nao verificado]. `app/ponto/services/fechamento.py:375–452,564–574` · `app/ponto/motor_calculo_v2.py:2903–2944,2962–2980,3393–3415` · `x_gabarito_e_limites_do_motor.md:52`

**Fila dos mutantes**

- **Dono da troca — PAR 1/5, Fechamento.** Troca confirmada dá **240/240** pela L-132. Batida e Recalcular alcançam o caso. A main já tinha a dupla confirmação. A PAR acrescenta o veto por vínculo. O C04 cobre a retirada inteira, e a variante sobreposta **480→300** do veto isolado ainda pede prova pela lavra. Número dessa variante na main [nao verificado]. `app/docs/LEIS.md:155` · `app/ponto/urls.py:11,31` · `f14150f0b/app/ponto/motor_calculo_v2.py:2678–2691` · `app/ponto/motor_calculo_v2.py:2903–2907,2962–2963` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:426–445`
- **Células da geometria — PAR 1/5, carregador mensal.** Com corte 2, a ata da véspera julga `00h E` como saída e, no mesmo vínculo, o vão de 5 h herda o feriado. Devido na **11: 0 min**. A PAR melhora a alimentação da ata pelo Recalcular. A main lê ata pelo lote legado, sem a carga nova da borda. Seu número final [nao verificado]. Falta selar na porta a retirada do argumento que deu **0→240** na sonda. `app/docs/LEIS.md:119` · `app/docs/CORTES.md:666` · `app/ponto/turnos.py:1710–1734` · `app/ponto/services/fechamento.py:1019–1037,1194–1197` · `f14150f0b/app/ponto/services/fechamento.py:793–815,965–967`
- **Feriado simples autorizado — PAR 1/5, HE.** Batida, cadastro de feriado, Gestão e Recalcular. Com dois pares de 240 e previsto 120, a PAR aplica uma faixa por jornada e dá **120/240**. A main aplica por par e dá **240/0** sob esses insumos. Falta selar o mutante que volta a consultar o previsto civil de D+1 e veta a lavra quando só essa leitura falha. Execução Django [nao verificado]. `app/core/urls.py:42` · `app/ponto/urls.py:11,19,31` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:284–301` · `app/ponto/motor_calculo_v2.py:3176–3182,3498–3535` · `app/ponto/services/fechamento.py:1204–1215` · `f14150f0b/app/ponto/motor_calculo_v2.py:3134–3166`

**REDUZIR.** Continuar manteria a admissão pela ordem das fatias. Redesenhar trocaria autoridades que já respondem ao caso. Sai da **fatia 1/5, núcleo do 12x36 atual, dono PAR/Fechamento**, a deduplicação transversal pela primeira fatia. Ficam o dono já julgado, a guarda existente de crédito e os controles da main para versões e motores inelegíveis. Isso cabe no MENOS-E-MAIS sem levar uma pergunta ao Ronald. `CLAUDE.md:175–179,212–223` · `x_aval.txt:2–4` · `x_aval_b_2005.txt:1` · `app/ponto/services/fechamento.py:375–395,564–574`

```text
CENSO FECHADO
leitores:
- app/escala/alimentacao.py:240
- app/ponto/turnos.py:61
- app/ponto/services/fechamento.py:376
- app/ponto/services/fechamento.py:1194
- app/ponto/services/espelho.py:729
- app/ponto/services/espelho.py:1218
- app/ponto/services/he_pendente_lavrado.py:331
- app/ponto/views.py:507
- app/ponto/views.py:1276
escritores:
- app/ponto/portas/he.py:231
- app/ponto/motor_calculo_v2.py:2147
- app/ponto/motor_calculo_v2.py:2173
- app/ponto/services/he_pendente_lavrado.py:251
- app/ponto/services/fechamento.py:1656
- app/ponto/services/dia_pago.py:419

DECISOES
1. Selar o sim de 540 min na partição existente. Tabela 2, linha 51.
2. Usar o dono da vigência na admissão elegível e selar 240 min uma vez.
3. Retirar o conjunto compartilhado e a inserção pós-2716. Manter a guarda de 2707, tabela 2, linha 52.

ARQUIVOS
- Uma cópia de construção para os três bloqueios, com
  app/ponto/motor_calculo_v2.py, app/ponto/services/fechamento.py
  e os REDs de Gestão e Recalcular.
- Nenhuma separação de construção entre 1 e 2–3 sem arquivo em comum.
```

## 16/12 20:56 · sessao 4e29fa6c158e · - · - · origem=Ronald (tmux)

**Células da geometria — FILA da PAR 1/5, Fechamento.** Com ata válida, a meia-noite é `S`. No mesmo vínculo, o vão de 5 h leva `05–09` ao feriado de 01/10. Com corte 2, o devido desse par na 11 é **0 min**. O carregador já passa as células de borda ao juiz. Falta selar pelo POST Recalcular o zero na 11, os PKs e a atribuição a 01/10, com mutante que retire só `celulas_da_geometria`. A main usa a ata e a seleção legadas, sem a passagem nova de geometria. Número da main pela porta e ocorrência em produção [nao verificado]. `app/docs/LEIS.md:119` · `app/docs/CORTES.md:666` · `app/ponto/janelas.py:84` · `app/ponto/turnos.py:1715` · `app/ponto/services/fechamento.py:1019,1194` · `app/ponto/motor_calculo_v2.py:639,2940` · `app/ponto/views.py:1276` · `CLAUDE.md:162`

**Âncora.** O hunk de `x_diff_producao.txt` põe a admissão por ordem depois das guardas de competência, após **2716 da main**, hoje `motor_calculo_v2.py:2977–2980`. A tabela 2 libera **2707** para identidade, troca e herança. Use `vinculo_do_dia` para formar os dias donos da fatia elegível no fechamento e passe a resposta pela guarda existente na âncora liberada, preservando os turnos vizinhos para o juiz. Isso resolve o vetor dos mesmos PKs candidatos no mesmo dia e retira a disputa de quem chega primeiro. PKs com dias divergentes entre juízos exigem controle próprio [nao verificado]. `x_gabarito_e_limites_do_motor.md:52` · `app/ponto/services/fechamento.py:376,564` · `app/escala/alimentacao.py:281,297` · `app/ponto/motor_calculo_v2.py:2959` · `CLAUDE.md:175,189`

**Produtor adicional do cadastro.** `corrigir_escala_retroativa --novo-trecho --apply` pode criar o encerrado sobreposto ao ativo. O piso de regeneração pode ficar depois do dia alvo, e as duas regenerações por signal pulam o nascimento. Assim pode persistir sobreposição em dia histórico sem geradora. Ocorrência exata [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194,225` · `app/colaboradores/services/vinculo.py:972` · `app/escala/signals.py:54,111`

## 16/12 20:56 · sessao dfc27e867e15 · - · - · origem=Ronald (tmux)

**2 — BLOQUEIA** quando dois vínculos elegíveis cobrem um dia de trabalho sem geradora, o encerrado de início anterior processa o par primeiro e o vínculo ativo é o dono. A precedência do ativo está em `app/escala/alimentacao.py:282–298`. Com `05–09` no dia do ativo e janela vigente, o devido é **um par, 240 min, HE 0/0**. O fechamento só pré-atribui o dono quando há geradora, mantém o dia em ambas as fatias sem células e faz a antiga rodar primeiro pela data de início. O motor credita nela **60 min** sob `08–12` e impede os **240 min** da dona pelos mesmos PKs. A main não tinha esse bloqueio. Se ambos os juízos legados fecharem a figura e nenhuma célula retirar o dia de uma fatia, a leitura prevê **60 + 240 = 300 min**. Valor da main pela porta [nao verificado]. `app/ponto/services/fechamento.py:341–351,397–452,1090–1098,1194–1197` · `app/ponto/motor_calculo_v2.py:1887–1899,2016–2039,2386–2404,2962–2980` · `x_diff_producao.txt` [nao verificado quanto à linha do anexo].

**Produtor.** A tela normal Vincular fecha a inativa mais antiga sobreposta em D−1. Se a inativa começar depois do novo ativo retrodatado, ela pode sobreviver, mas nessa ordem o ativo roda primeiro. O comando `corrigir_escala_retroativa --apply --novo-trecho --ate` cria um fechado mais antigo ao lado do ativo. O piso `--regenerar-desde` pode excluir o dia em questão, e os signals de vínculo novo pulam regeneração. Uma batida em dia sem célula também não faz o cartório criá-la. O botão Recalcular e `recalcular_fechamento --apply` alcançam o cálculo. `app/colaboradores/urls.py:13` · `app/colaboradores/services/vinculo.py:213–259,786–797,972–979` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:35–45,158–162,192–197,223–245` · `app/escala/signals.py:54–59,111–116` · `app/ponto/services/cartorio.py:2463–2468` · `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:121–132`.

O censo precisa contar, por empresa e competência aberta desde 11, **colaborador-dia** com ativa e encerrada vigentes, início da encerrada anterior, sem geradora, duas fatias elegíveis, janela vigente e **mesmos dois PKs** julgados pelos dois vínculos. Para cada positivo, comparar dono, dia financeiro, minutos de ambas as fatias, mensal e DiaPago e cruzar a origem na trilha. Ocorrências e lavra real [nao verificado]. `app/escala/alimentacao.py:213–224,282–298` · `app/ponto/services/fechamento.py:848,1097,1194,1656,1672,1711` · `app/ponto/turnos.py:46–51`.

**Cura 2+3.** Use `carregar_dono` para alimentar `_dias_donos_dos_pares` com o vencedor inclusive em dia sem geradora, e deixe o recorte elegível conservar esse dia se houver células em outras datas da fatia. Preserve o contexto dos dois juízos. A rejeição financeira já cabe em `motor:2962–2967`, correspondente à âncora **2707 da main**, tabela 2 linha 52. Retire a reserva por primeira fatia em `motor:2977–2980` e sua alimentação. RED do comando de cadastro até o POST Recalcular com **um par pelos dois PKs, 240 min, HE 0/0, mensal e diária 4 h**. Mutante devolve às duas fatias o dia coberto como se ambas fossem donas e restaura a primeira admissão, fazendo reaparecer **60 min**. Controle com ordem invertida, troca real e geradora vigente. `app/ponto/services/fechamento.py:376–395,403–430,569–574` · `app/ponto/motor_calculo_v2.py:2892,2962–2980` · `x_gabarito_e_limites_do_motor.md:52`. O `!` tem fonte em `CLAUDE.md:189–192`. O `x_decisao_da_lei.md` fornecido trata de acervo, selos e rotina. A atribuição literal desse `!` ao anexo permanece [nao verificado].

**Fila — dono da troca, PAR 1/5 / Fechamento.** L-132 põe a troca confirmada antes da herança da L-085. O controle com feriado e dois juízos confirma o devido **240/240** e morde a retirada conjunta em memória. O veto isolado na geometria sobreposta tem sonda **480→300**, pela porta Recalcular ainda [nao verificado]. A main confirma troca pelo veredito dos dois lados e, sem confirmação, pode herdar antes de 6 h. Na variante isolada, total pela main [nao verificado]. `app/docs/LEIS.md:119,155` · `app/docs/CORTES.md:666` · `app/ponto/services/fechamento.py:174–192,489–535` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:426–445` · `app/ponto/motor_calculo_v2.py:2930–2967` · `x_01_laudo_v6_17a.md:13`.

## 16/12 20:56 · sessao 50050c61b7b8 · - · - · origem=Ronald (tmux)

**1 — BLOQUEIA** se a Gestão oferece e aceita os 540 min na competência aberta. A L-084 afasta o recorte geométrico. A leitura ampla do corte de 28/09 também excluiria a oferta das 07h. Aplico o aval posterior do C9 à classificação da cauda, mantendo a L-084 na pontualidade e no trabalhado. Assim, o Espelho lê corretamente a ponta publicada de **540 min**, e o `sim` deve creditá-la como **120/420**. A candidata perde a ponta quando o `sim` tira a retenção do C9, pois ainda exige `janela` para `autorizado`. Com limite de 720, calcula só `1.020−720=300`, ou **120/180**. `app/docs/PROMPTS.md:250,2852,3668` · `app/docs/LEIS.md:117–118` · `app/ponto/services/espelho.py:729–731` · `app/ponto/motor_calculo_v2.py:1887–1899,2173–2188,3393–3415`

- **Porta.** Batida, `lavrar_he_pendente --apply` pelo cron, Gestão e POST `gestao-he/decidir/`. O formulário anuncia e envia o mesmo número. A porta grava estado e foto dos minutos e dispara a relavra por evento. Execução e ocorrência real [nao verificado]. `app/ponto/urls.py:11,17,19` · `app/config/crons.py:1691` · `app/templates/ponto/gestao_he.html:261–264` · `app/ponto/views.py:528–541,941–943` · `app/ponto/portas/he.py:231–255`
- **Main.** As duas pontas distam 240 e 540 min. A main usa 26 h pela L-084, fecha o par sem C9 e calcula **120/180** por par, com ou sem `sim`, sob os mesmos insumos. A oferta C9 de 540 e sua incompatibilidade com a relavra nasceram na PAR. A PAR melhora a fase pendente para **0/0**. `f14150f0b/app/ponto/turnos.py:1437–1453` · `f14150f0b/app/ponto/motor_calculo_v2.py:1746–1758,3053–3058,3146–3166` · `f14150f0b/app/ponto/janela_he.py:356–369`
- **Cura e RED.** No particionamento existente, medir a cauda C9 pelo marco do juiz antes e depois do `sim`. Com janela empresarial vigente e resposta autorizada, mover o mesmo trecho para `autorizadas`, conservando o trabalhado bruto e a proteção L-084. O RED de Gestão e relavra exige C9 **960/1.020**, T **1.020**, base **480**, pendência **540→0**, HE **0/0→120/420** e diária/mensal **17 h, HE 2 h/7 h**. Mutante restaura `janela and janela['autorizado']` como única autorização. A mudança cabe na tabela 2 linha **51**, âncora main **3053–3063**. `app/ponto/motor_calculo_v2.py:2147–2170,3393–3415` · `x_gabarito_e_limites_do_motor.md:51`

**Fila, feriado simples autorizado — PAR 1/5, HE.** Na figura com previsto 120 e dois pares creditados de 240, o `sim` com janela vigente leva o feriado simples ao escritor da jornada, que dá **120/240**; sem `sim` o controle legado dá **240/0**. Para os mesmos dois pares autorizados, a main desconta 120 em cada par e dá **240/0** por leitura. Batida, feriado cadastrado, Gestão e Recalcular alcançam a figura. O teste existente cobre os números. Para isolar o mutante do retorno por par, faça falhar apenas o previsto civil D+1 consultado indevidamente pelo par herdeiro e exija lavra sem veto. Execução desse mutante pelo fechamento [nao verificado]. `app/core/urls.py:42` · `app/ponto/urls.py:11,19,31` · `app/ponto/motor_calculo_v2.py:3176–3182,3498–3505,3531` · `app/ponto/services/fechamento.py:1204–1215` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:274–301` · `f14150f0b/app/ponto/motor_calculo_v2.py:3134–3166`

## 16/12 20:55 · sessao 6d141ddac90e · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suite, o RED e o mutante | onde: app/folha/management/commands/lavrar_retrato_folha.py:85

**B2.** O `continue` da entregue pulava a gravação da empresa inteira quando havia um elegível. Agora, sob a trava da Empresa, a entregue usa a mesma mescla da paga sem TXT. A linha gravada do 12x36 elegível é preservada e as demais recebem as linhas apuradas. Empresa sem elegíveis segue direto para a gravação. `app/folha/management/commands/lavrar_retrato_folha.py:80–95`

**Leitores.** A montagem consulta `fora_da_folha`. A janela do retrato atende ao comando, ao frescor e ao vigia. O cron chama `--apply`, a tela lê e ordena as linhas do retrato, e o placar do comando continua calculado antes da mescla. `app/folha/retrato_folha.py:1215,1381` · `app/config/crons.py:1769` · `app/folha/views_retrato.py:194,232` · `app/folha/management/commands/lavrar_retrato_folha.py:68–74`

**RED-CERTO.** O teste em memória passou na candidata. Na base e com o mutante, os dois casos entregues falharam no mesmo ponto, com zero gravações onde se esperava uma. Na candidata, a primeira passada preservou o JSON de A byte a byte e gravou B com `furo_espelho`. A segunda passou sem gravar. A paga sem TXT teve o mesmo resultado. Só elegíveis deu zero gravações, e a entregue sem retrato anterior gravou apenas B. `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:18–23,89–116`

Suíte inteira, persistência em banco, execução do cron e efeito em produção [nao verificado]. [nao verificado]

**Mutante B2.** Repõe o `continue` da exportada. `app/folha/management/commands/lavrar_retrato_folha.py:85`

```diff
diff --git a/app/folha/management/commands/lavrar_retrato_folha.py b/app/folha/management/commands/lavrar_retrato_folha.py
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -82,7 +82,10 @@ class Command(BaseCommand):
                     _elegiveis = {str(cid) for cid in colaboradores_com_fatia_he_por_jornada(_emp, _m, _an)}
                     if _elegiveis:
                         _marcos = marcos_da_competencia(_emp.pk, _m, _an)
-                        if _marcos['exportada'] or _marcos['paga']:
+                        if _marcos['exportada']:
+                            self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
+                            continue
+                        if _marcos['paga']:
                             _retrato = RetratoFolha.objects.filter(empresa=_emp, mes=_m, ano=_an).first()
                             _gravadas = (_retrato.linhas or []) if _retrato is not None else []
                             _novas = [linha for linha in _linhas if str(linha['colab']) not in _elegiveis]
```

## 16/12 20:52 · sessao 115b4cfc335d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 5 | fila 1 | proximo: fechar os REDs pelas portas e restringir os vetos à unidade escrita | onde: app/folha/porta_export.py:577

Os cinco vetores têm caminho no código. O dado raspado traz sondas em memória e medidas de virada. Ocorrência desses vetores em produção, corrida em PostgreSQL e impacto completo de 11/12 [nao verificado]. `x_01_laudo_v6_17b.md:5–15` · `x_medida_da_virada.txt:3–27`

1. **B1 — BLOQUEIA** se A está fora pelo cadastro e B está apto. A L-002 e o classificador mandam excluir A pelo código vazio, inclusive sem mensal. O cadastro admite código vazio, o DP vincula a escala, e cron, Gerar TXT e `regerar_txt_dominio --aplicar` alcançam o caso. A main pulava A na medição e na emissão. A PAR criou o veto ao contar o mensal ausente antes de decidir a exclusão. **Cura/RED:** aplicar o impedimento cadastral na fonte, inclusive sem mensal. Medir e passar pelas duas portas com **só B, `0150=50`, uma Pauta se a HE de A falhar**. Mutante volta a contar todo elegível sem mensal. `app/docs/LEIS.md:60` · `app/colaboradores/models.py:311` · `app/colaboradores/views.py:399` · `app/config/crons.py:1928` · `app/folha/urls.py:21` · `app/folha/export.py:986` · `app/folha/porta_export.py:574–579` · `f14150f0b/app/folha/porta_export.py:530–532`

2. **B2 — BLOQUEIA** em 11 entregue fora da guarda, com A elegível e mudança no Comercial B. A matriz aplica **V a A e L a B**, também na paga sem TXT. Valem L-113, ESPELHO-ONLINE e o aval B. O cron `lavrar_retrato_folha --apply` pega a janela anterior e a atual. A main gravava o retrato inteiro. A PAR protegeu A e criou o veto a B na entregue. **Cura/RED:** usar a mescla da paga também na entregue, sob Empresa. Exigir **uma gravação, A idêntica e B com `furo_espelho`**. Mutante repõe o `continue` da exportada. **Manda a matriz:** corrigir a expectativa de zero gravações para a empresa mista. `x_decisao_da_lei.md:5–17` · `x_aval_b_2005.txt:1` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1381–1396` · `app/folha/management/commands/lavrar_retrato_folha.py:80–98` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:103–112` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:77–79`

3. **B3 — BLOQUEIA** se há linha Comercial nula e furo apurado em 11 entregue fora da guarda. O backfill é manual e exige `--apply --motivo`; o retrato diário da main pode criar linha com `NULL`, pois omite o campo. A main preenchia a coluna. A PAR passou a vetar pelo vínculo de outro dia. **Cura/RED:** filtrar os dias na escrita, sob Empresa. Na mesma pessoa, exigir **uma escrita, Comercial `True`, 12x36 `NULL` com carimbo intacto**. Mutante omite `dia=`. **Manda a matriz:** o teste de veto continua correto para o dia elegível e precisa do controle Comercial. O `!` documentado do O140 foi para 09; uso em 11 [nao verificado]. `x_decisao_da_lei.md:5–17` · `app/docs/PROMPTS.md:1250` · `app/ponto/models.py:373` · `app/ponto/services/dia_pago.py:530–538,713–743` · `app/ponto/management/commands/apurar_furo_da_exportada.py:73–89,109–132` · `app/ponto/tests/test_par_pelo_turno_acervo.py:227–255` · `f14150f0b/app/ponto/services/dia_pago.py:708–712`

4. **B4 — BLOQUEIA** se A pode entrar e o selo detecta consulta sem resposta. A lista única com motivo, batidas e escala é entrega obrigatória da PAR. O clique dispara o mesmo medidor do cron e retorna pelo selo antes de coletar a evidência. A main já carecia dessa Pauta. **Cura/RED:** passar a evidência da medição aceita ao escritor existente depois da transação do selo. No clique com selo vermelho e na repetição, exigir **zero TXT, mensal e diária de 8 h intactos, uma Pauta com motivo, duas batidas e uma escala**. Mutante mantém o selo vermelho e descarta o aviso. `x_leis.txt:1` · `app/folha/views.py:150–154,198–208` · `app/folha/porta_export.py:1663–1677` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:215–220` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62–121` · `f14150f0b/app/folha/views.py:133–140,181–187`

5. **B5 — BLOQUEIA** se a restauração puder cruzar a conferência e o registro elegível. A falta da trava Empresa é legada. A obrigação desta fatia é manter válida a conferência gravado × apurado até aprovar e registrar. `desvio_o68b --reverter` é manual, usa snapshot e aceita mês explícito. O ato documentado era 09, que a guarda recusa. A corrida **30 → 60 min** foi montada em memória. **Cura/RED:** na restauração, adquirir Empresa antes da linha mensal e reler o dono. Se a restauração vencer, **apurado 30 / gravado 60 → zero registros, mensal aberto**. Se o TXT vencer, **`0150=50`** e a restauração espera o commit. Mutante suprime a trava Empresa. `CLAUDE.md:162–174` · `app/ponto/management/commands/desvio_o68b.py:38–49,148–166,192–199` · `app/ponto/services/fechamento.py:1988–2011` · `app/folha/views.py:248–265,300–309` · `app/folha/models.py:185–196` · `f14150f0b/app/ponto/services/fechamento.py:1675–1698`

**FILA — PAR 5/5, Retrato e PDF, dono Folha.** A main contava a lista que gravava. A mescla nova imprime **0 entram / 2 bloqueados** e pode gravar **1 / 1**. Tela e PDF ordenam na leitura. Em duplicatas, o detalhe usa a primeira linha do grupo, cuja ordem interna a mescla conserva. `x_01_laudo_v6_17b.md:11` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:68–79` · `app/folha/management/commands/lavrar_retrato_folha.py:68–98` · `app/folha/views_retrato.py:232,407` · `app/folha/retrato_folha.py:970–983`

**TXT.** `classificar_export` já decide quem entra. O selo parte do mensal gravado e acrescenta ausentes. O POST classifica o apurado. O regerador parte do gravado e confronta o apurado. As três portas devem ler do classificador o mesmo impedimento demonstrável antes da HE, inclusive sem mensal. A volta anterior filtrou tarde e esta só filtrou quem já tinha item. A cura do universo fecha B1. B4 exige também entregar a evidência da medição ao escritor de Pauta. `x_02_laudo_v6_16b.md:5` · `app/folha/export.py:876–903,980–995` · `app/folha/porta_export.py:574–607,1561–1580` · `app/folha/views.py:210–216` · `app/folha/management/commands/regerar_txt_dominio.py:158–182`

**Acervo.** B2 e B3 ampliam o veto para além da unidade escrita. Reusar `tem_fatia_com_he_por_jornada` com `dia=` no backfill e na ata, por pessoa no retrato, e preservar o mensal, as diárias e o ajuste juntos quando Recalcular regrava o pacote da pessoa mista. Liberar o dia Comercial no backfill cabe porque essa porta escreve por linha. `app/ponto/services/fechamento.py:1340–1372,2191–2222` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/dia_pago.py:713–743` · `x_02_laudo_v6_16b.md:15`

**Decisão — REDUZIR.** Continuar com os vetos atuais sacrifica o Comercial. Redesenhar troca autoridades que já existem. Retirar da **1/5, núcleo 12x36 atual, dono Ponto**, os vetos por empresa no retrato e por mês no backfill diário. A **5/5, dono Folha**, recebe o placar do retrato. A **4/5, dono Ponto**, fica com a evolução da grade, ata e espelho pela lavra. O núcleo conserva o mínimo do TXT, da Pauta e do acervo, com a escrita legada liberada onde a matriz dá L. MENOS-E-MAIS favorece as fontes existentes. `CLAUDE.md:162–179,212–223` · `x_decisao_da_lei.md:5–17` · `x_casos_e_itens.md:98–107`

```text
CENSO FECHADO
leitores:
- app/folha/export.py:876
- app/folha/porta_export.py:574
- app/folha/porta_export.py:1561
- app/folha/porta_export.py:1610
- app/folha/retrato_folha.py:1215
- app/folha/views.py:150
- app/folha/views.py:248
- app/folha/management/commands/regerar_txt_dominio.py:158
- app/ponto/services/fechamento.py:2191
- app/ponto/management/commands/apurar_furo_da_exportada.py:109
escritores:
- app/folha/porta_export.py:1397
- app/folha/porta_export.py:1552
- app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:118
- app/folha/views.py:264
- app/folha/models.py:178
- app/folha/management/commands/lavrar_retrato_folha.py:96
- app/ponto/services/dia_pago.py:737
- app/ponto/management/commands/desvio_o68b.py:197
- app/ponto/services/fechamento.py:2009

DECISOES
1. B1/B4. Unificar o impedimento na fonte e publicar a evidência do selo aceito.
2. B2. Aplicar a mesma mescla por pessoa à entregue e à paga sem TXT.
3. B3. Aplicar V ao dia elegível no backfill e devolver L ao dia Comercial.
4. B5. Serializar a restauração pela trava Empresa antes da linha mensal.

ARQUIVOS
- Cópia A, B1/B4 — app/folha/{export.py,porta_export.py}, comando do selo e test_par_pelo_turno_v6_volta17_txt.py.
- Cópia B, B2 — lavrar_retrato_folha.py e test_par_pelo_turno_v6_volta17_retrato.py.
- Cópia C, B3/B5 — app/ponto/services/{dia_pago.py,fechamento.py}, test_par_pelo_turno_acervo.py e test_par_pelo_turno_v6_volta15_portas.py.
- A, B e C podem editar em paralelo. Os arquivos de edição são distintos.
```

## 16/12 20:50 · sessao a5715869371b · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: reproduzir o sim com L-084 pelo POST e corrigir o crédito | onde: app/ponto/motor_calculo_v2.py:3394

### BLOQUEIA

1. **A1/A3, a Gestão aceita 540 min e a relavra paga 300.** Em 11 aberta, 12x36 `19–07`, batidas `23h–16h`, C9 `960/1.020`. A L-084 afasta a janela. O Espelho ainda publica **540 min** desde as 07h e o POST aceita o `sim`. Devido **HE50/100 120/420**. Sai **120/180**, com a pendência zerada. Reproduzi a conta em `apurar_por_fatia` com dublês. POST e lavra Django [nao verificado]. `app/docs/PROMPTS.md:3668` · `app/ponto/services/espelho.py:729` · `app/ponto/portas/he.py:219–257` · `app/ponto/motor_calculo_v2.py:1888–1897,2173–2190,3394–3410`
2. **Vínculos sobrepostos, par único recortado pela escala anterior.** Sem célula geradora, o vínculo ativo `05–09` vence o encerrado `08–12` que ainda cobre o dia. Com janela vigente e batidas `05–09`, Recalcular deve creditar **240 min**. Em memória saem **60 min**, porque a primeira fatia admite os PKs e a segunda os descarta. Gravação Django [nao verificado]. `app/escala/alimentacao.py:240–298` · `app/ponto/views.py:1263–1279` · `app/ponto/services/fechamento.py:403–452,1194–1197` · `app/ponto/motor_calculo_v2.py:2962–2980`
3. **Admissão fora da tabela 2.** `MotorBase.calcular_mes` insere a deduplicação entre fatias depois da linha **2716 da main**. A tabela libera a âncora **2707**, e a decisão da lei exige `!` se a admissão precisar de outro ponto. No vetor do bloqueio 2, essa inserção rejeita os **240 min** da fatia dona depois do crédito de **60 min**. `x_gabarito_e_limites_do_motor.md:52` · `x_decisao_da_lei.md:83–84` · `app/ponto/motor_calculo_v2.py:2974–2980`

### Fila dos mutantes

- **Dono da troca.** O C04 existente morde a retirada inteira em memória, **240/240 → 480/0** na virada. Para isolar só o veto por vínculo, a sobreposição com `20–00 / 05–09` deu **480 → 300 min**. Falta selar esse segundo vetor pelo fechamento. `app/ponto/tests/test_par_pelo_turno_fronteira.py:426–444` · `app/ponto/motor_calculo_v2.py:2903–2907,2962`
- **Células da geometria.** Corte 2, feriado em 01/10, `20–00 / 05–09`, com a meia-noite gravada como `E` e julgada como `S` pela ata da véspera. Retirar o argumento deu **0 → 240 min** na 11 em memória. Falta o RED do carregador mensal. `app/ponto/services/fechamento.py:1019–1037,1194–1197` · `app/ponto/turnos.py:1710–1734`
- **Feriado simples autorizado.** Tirar a exceção do escritor mensal deu **120/240 → 0/0**. Tirar só o retorno antecipado por par preservou **120/240**, mas consultou o previsto civil de D+1. Com falha só nessa leitura, o mutante produziu veto à lavra. Falta selar esse efeito. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:284–301` · `app/ponto/motor_calculo_v2.py:3176–3182,3498–3535` · `app/ponto/services/fechamento.py:1204–1215`

### Conferências

- **A1 original:** `20–13` deu base **660**, pendência **360→0** e HE **0/0→120/240**. `20–14` deu **120/300**. **A2:** trocar o par posterior para `13–17` ainda devolveu só as três marcas pertinentes ao veto. **A3:** `14–12` deu C9, T **1.320**, HE **0/0**. Com o mutante, **120/480**. Em **26 h** fechou com C9 e com **26 h + 1 s** separou. Tudo em memória. `app/ponto/motor_calculo_v2.py:3394–3416` · `app/ponto/services/fechamento.py:599–618` · `app/ponto/turnos.py:61–69,1513–1521`
- **Tabela 2, linhas da main.** Liberados pelo efeito: fábrica/construtor **841, 3928, 3997–4007**; veredito e foto **575, 977–988, 1569–1592, 2521, 2599–2609**; `calcular_mes` **2630–2636, 2660–2667, 2678–2691, 2707, 2742–2745, 2830–2857**, mais a publicação antes de **2859**; partição, noturno e HE **79–121, 259–266, 1100–1147, 1937–1948, 1991–2016, 3053–3063, 3081–3124**. Em **3068** a condição `_liq > 360` ganhou um nome e conservou o predicado. A inserção em **2716** é o bloqueio acima. Paridade executada com a main em 08–10 e nos demais motores [nao verificado]. `x_diff_producao.txt` [nao verificado quanto à numeração do anexo] · `x_gabarito_e_limites_do_motor.md:44–66`
- **Dia e faixas.** Na virada 11→12, com previsto 240, o vão de **5 h** levou o segundo par para D só com feriado em D, inclusive quando D+1 também era feriado. Com **6 h** ou **7 h**, saiu **240/240** em todos os calendários testados. HE/DSR zero e noturno total **120 min**. Com P120, duas jornadas comuns no mesmo dia deram **240/0** e três pares na mesma jornada de feriado autorizado deram **120/480**. A sonda 10→11 não prova crédito pelos mesmos PKs, troca de classe, nem pagamento futuro [nao verificado]. `app/ponto/motor_calculo_v2.py:2903–2945,3146–3182` · `x_medida_da_virada.txt:3–27`
- **Leitores e busca.** O juiz fornece PKs, instantes e dia julgado. O motor publica trechos, rubricas em minutos e ponta em segundos. Mensal e diária convertem para horas, e a Gestão lê a ponta pelo Espelho. Paridade integral, ata e segunda lavra [nao verificado]. O fechamento carrega células em lote, carrega marcas por pessoa e reconsulta bordas de **32 h por fatia**, rejulgando o lote acumulado. Para ao resolver as bordas ou receber uma faixa vazia. Lote inicial vazio encerra a expansão. Turno aberto pode alongá-la, e a carga não usa `agora` como limite. Custo em produção [nao verificado]. `app/ponto/turnos.py:43–82,3100–3108` · `app/ponto/motor_calculo_v2.py:2147–2171` · `app/ponto/services/dia_pago.py:247–305` · `app/ponto/services/espelho.py:729` · `app/ponto/janelas.py:22–81` · `app/ponto/services/fechamento.py:230–265,1019–1070`
- **Foto refeita.** A reentrada recarrega uma pessoa sob as travas, conserva `agora`, o formato do retorno e os coletores de furos e avisos. O pai incorpora o contador ou mapa e os vetos. Leitura pura evita esse ramo. O código não limita a profundidade se as fotos continuarem divergindo. Alternância sob as travas e execução dos contadores Django [nao verificado]. `app/ponto/services/fechamento.py:945,1341–1406,1642–1650,1874–1877`

## 16/12 20:47 · sessao 8beba2dd8eb6 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: provar o corte no executor e exigir o inventário em Docker de teste no mesmo SHA | onde: bin/suite_impacto_host.sh:55

O bloqueio é a prova do inventário **da candidata**. O selo executa os modelos, o checador e as regras da árvore montada. Rodá-lo na main mede o inventário da main. O rc observado dos quatro selos na rodada e o estado vivo atual ficam [nao verificado]. [bin/tests/test_inventario_pessoal_no_commit.sh:23] [bin/inventario_pessoal_dos_modelos.py:64] [bin/suite_impacto_host.sh:22]

## 1. Os quatro selos

| Selo | MUNDO | ÁRVORE | Hoje na jaula, se chegar ao selo | Container com código da candidata? |
|---|---|---|---|---|
| `test_cpuset_de_teste.sh` | L37–52. `docker ps` lista os containers vivos e `inspect` identifica `manage.py test` e lê o cpuset. | L20–35 e L54–60. Varre os scripts e prova o detector com dois arquivos sintéticos. | `docker ps` falha dentro da substituição de processo. O laço recebe zero nomes, publica zero invasores e pode sair 0. | Só consulta containers existentes. [bin/tests/test_cpuset_de_teste.sh:20] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_cpuset_de_teste.sh:54] |
| `test_publicacao_sem_nome.sh` | L31 e L37–77, com o contador em L117–119. Consulta nomes via `saas_core`, enumera o checkout público com `git ls-files` e confronta os arquivos com a lista. | L35 e L79–113. Presença do juiz e casos sintéticos de detecção e máscara com o `nome_no_texto.py` da árvore. A varredura viva hoje também importa esse juiz da árvore. | Sem o JSON, sai 1 com `NAO PUDE MEDIR` antes do caso sintético. | Usa o `saas_core` existente. Na chamada direta da candidata, o Python escrito pelo selo candidato é copiado e executado lá. A comparação importa o juiz no host. [bin/tests/test_publicacao_sem_nome.sh:35] [bin/tests/test_publicacao_sem_nome.sh:37] [bin/tests/test_publicacao_sem_nome.sh:47] [bin/tests/test_publicacao_sem_nome.sh:51] [bin/tests/test_publicacao_sem_nome.sh:79] [bin/tests/test_publicacao_sem_nome.sh:117] |
| `test_prepush_testa_o_commit.sh` | L75–108. O Docker comprova a visibilidade de `staticfiles` dentro do container, com e sem o bind. | L13–73. Extrator em repo de brinquedo e inspeção do hook da árvore. L87–95 também depende da árvore, pois chama o extrator em `HEAD` e pede `--montagem`. | Sem `staticfiles` ou sem o binário, pula o caso 3 e pode sair 0. Com ambos presentes e daemon indisponível, o caso positivo falha e sai 1. | Monta o `app` extraído do `HEAD` candidato. O comando no container é um `sh` fixo que inspeciona arquivos. [bin/tests/test_prepush_testa_o_commit.sh:13] [bin/tests/test_prepush_testa_o_commit.sh:58] [bin/tests/test_prepush_testa_o_commit.sh:82] [bin/tests/test_prepush_testa_o_commit.sh:87] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_prepush_testa_o_commit.sh:110] |
| `test_inventario_pessoal_no_commit.sh` | L20–29. Depende do daemon, da imagem, dos env-files e da rede Docker. `teste_envfile` pode recorrer ao container do banco de teste. | L31–67. Julga os modelos e regras da candidata, depois retira `DecisaoHE` de uma cópia das regras e exige a acusação. Os dois vereditos dependem de `_rodar`. | O primeiro `run` sem daemon deixa faltar `INVENTARIO_MODELOS: OK`, sai 1 e impede o caso que morde. | Sim. Monta `app`, `bin` e as regras. O Python no container carrega Django e consulta `_meta` dos modelos. [bin/tests/test_inventario_pessoal_no_commit.sh:20] [bin/tests/test_inventario_pessoal_no_commit.sh:31] [bin/tests/test_inventario_pessoal_no_commit.sh:40] [bin/tests/test_inventario_pessoal_no_commit.sh:61] [bin/recursos.sh:105] [bin/recursos.sh:119] [bin/inventario_pessoal_dos_modelos.py:33] [bin/inventario_pessoal_dos_modelos.py:64] | [nao verificado]

A jaula acima é o ramo com `bwrap`. Hoje, se a raiz viva está ausente, o executor cai na chamada direta da candidata. Esse ramo também entra na prova da cura. [bin/suite_impacto_host.sh:44] [bin/suite_impacto_host.sh:55] [bin/suite_impacto_host.sh:66]

## 2. Menor mudança

- **Um contrato nos próprios selos e um executor.** Declare no selo os modos `--mundo` e `--arvore`, preservando a chamada direta completa. O executor mantém o glob inteiro, lê a declaração como texto e pareia pelo basename com o selo da main confiável. Só a main executa `--mundo` fora da jaula, com seus próprios auxiliares. A candidata executa `--arvore` dentro. Declaração incompatível, selo confiável ausente ou jaula indisponível bloqueiam com o nome do selo. Selos comuns continuam no glob, dentro da jaula. [bin/suite_impacto_host.sh:8] [bin/suite_impacto_host.sh:34] [bin/suite_impacto_host.sh:55] [bin/suite_impacto_host.sh:66]
- **Ensaio, cpuset e publicação cabem no corte.** No ensaio, caso 1 fora e 2–4 dentro, com `_proibidos` compartilhado. No cpuset, capture o rc de `ps` e de cada `inspect` necessário. Lista vazia com `ps` bem-sucedido significa zero containers. Falha significa `NAO MEDIDO`. Na publicação, mantenha a consulta e a varredura juntas na main. Exija uma resposta nova, válida e com nomes, além de universo público medido. A candidata recebe os casos sintéticos. O executor recebe só diagnóstico raspado, inclusive para CPF, que o juiz hoje inclui literalmente no achado. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:30] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:89] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_publicacao_sem_nome.sh:37] [bin/tests/test_publicacao_sem_nome.sh:62] [bin/tests/test_publicacao_sem_nome.sh:79] [bin/nome_no_texto.py:223]
- **Pre-push cabe com cobertura em duas portas.** Casos 1–2 na candidata e caso 3 na main. Na candidata, o selo de montagem existente já prova `staticfiles` vazio versus cheio, e a inteira usa a porta de montagem e roda os smokes. O par exato *com/sem bind no container* fica medido na main por esse corte. No caso negativo, exija que o `sh` tenha rodado e devolvido o veredito de ausência para distinguir falha de Docker. [bin/tests/test_prepush_testa_o_commit.sh:58] [bin/tests/test_prepush_testa_o_commit.sh:87] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_montagem_vem_do_arvore_do_push.sh:113] [bin/suite.sh:848] [bin/suite.sh:890] [app/core/tests/test_smoke_clique_quadro_setores_api.py:120] [nao verificado]
- **Inventário fica fora do corte em dois modos.** Declare no próprio selo que exige container da candidata. Para fechar a prova, reutilize a chamada completa do selo no mesmo SHA por uma porta de Docker de teste isolada da produção, com os dois vereditos obrigatórios. A régua já chama o selo direto quando passa do `JA VERDE`. A sombra cobre depois o esquema do banco de ensaio e pode barrar o deploy. A integração que exige os dois vereditos no SHA candidato antes do pouso fica [nao verificado]. Até essa prova chegar, o resultado é `NAO MEDIDO` e bloqueia. [bin/tests/test_inventario_pessoal_no_commit.sh:23] [bin/tests/test_inventario_pessoal_no_commit.sh:61] [bin/regua.sh:84] [bin/regua.sh:138] [bin/sombra_selo_pessoal.py:31] [bin/sombra.sh:400] [bin/deploy.sh:144] [nao verificado]

## 3. Saída, rc e selo novo

Capture saída combinada e rc por parte, com o teto existente. Conte o selo uma vez, após todas as partes exigidas darem 0. Na falha, mantenha `SELOS HOST: <selo> vermelho` como primeira linha para `_roda_host` reconhecer rc 1. Em seguida, mostre a parte, o rc e seu diagnóstico. Medida obrigatória vazia ou falha dá 1. Timeout 124/137 vira infra 71. Se houver vermelho confirmado e infra na outra parte, proponho manter o 1, como na decisão da volta. O shell de fora conserva os resultados ao chamar `bwrap` e decide o rc final. [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:25] [bin/suite_impacto_host.sh:55] [bin/volta_intermediaria.sh:15] [bin/volta_intermediaria.sh:84] [bin/suite_impacto.py:303]

Dentro da jaula, ponha um `docker` sentinela no `PATH`, controlado pelo executor. Cada invocação deixa uma marca por selo fora do stdout/stderr do teste. O executor lê essa marca mesmo se o selo usar `2>/dev/null`, esconder o rc e sair 0. O diagnóstico aponta o basename e a fase `ÁRVORE`. Um Docker falso próprio de fixture continua válido. A sentinela cobre o CLI resolvido pelo `PATH`. Para caminho absoluto ao cliente instalado, a mesma sentinela precisa cobrir o executável na montagem da jaula. [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:55] [bin/tests/test_cpuset_de_teste.sh:43] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_deploy_reload_gracioso.sh:76] [nao verificado]

## 4. RED e mutantes

| RED em `bin/tests/test_suite_impacto.py` | Mutantes que devem cair |
|---|---|
| Use raízes distintas para main e candidata. O `bwrap` falso marca a entrada e simula a montagem. O Docker falso externo registra os argumentos e só responde à consulta esperada. Exija exatamente uma consulta da main e os casos 2–4 da candidata dentro. Inclua um selo comum para provar o glob. [bin/tests/test_suite_impacto.py:74] [bin/tests/test_suite_impacto.py:93] [bin/tests/test_suite_impacto.py:893] | Rodar MUNDO da candidata, rodar a ÁRVORE fora, consultar duas vezes, podar o glob ou aceitar selo confiável ausente. [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:55] |
| Faça o Docker falso devolver `pg_database` limpo, proibido, vazio com rc 0 e falha com saída parcial. Para cpuset, compare `ps` vazio com rc 0, `ps` falho e `inspect` falho. Para publicação, dê resposta vazia ou inválida e deixe um artefato antigo na fixture. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_publicacao_sem_nome.sh:37] | Aceitar consulta vazia ou saída de comando falho, converter falha de `ps` em zero invasores ou aceitar JSON velho. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_publicacao_sem_nome.sh:43] |
| Faça falhar MUNDO com ÁRVORE verde e depois o inverso. Confira o primeiro cabeçalho, o diagnóstico da parte e o rc na porta `--somente-host`. Cubra timeout em cada parte e verde contado uma vez. [bin/tests/test_suite_impacto.py:932] [bin/tests/test_suite_impacto.py:947] [bin/volta_intermediaria.sh:29] | Usar só o último rc, perder o diagnóstico, contar duas vezes ou converter 124/137 em vermelho comum. [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:25] | [nao verificado]
| Acrescente um `test_*.sh` sem declaração que chame `docker ps >/dev/null 2>&1 \|\| true` e saia 0. Exija bloqueio com basename e fase. Para pre-push, simule positivo com bind, ausência real sem bind e falha do daemon no ramo negativo. Para inventário sem prova no SHA, exija `NAO MEDIDO`. [bin/tests/test_suite_impacto.py:108] [bin/tests/test_suite_impacto.py:947] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_inventario_pessoal_no_commit.sh:61] | Confiar no rc final do selo novo, aceitar falha do daemon como o caso que morde ou usar inventário verde da main como prova da candidata. [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_prepush_testa_o_commit.sh:102] [bin/tests/test_inventario_pessoal_no_commit.sh:25] | [nao verificado]

RED e mutantes descritos, execução [nao verificado]. A lista em `arquivos` é a da fatia proposta. No inventário ela inclui a declaração da dependência, com bloqueio até haver a prova no SHA. [bin/tests/test_suite_impacto.py:893] [bin/tests/test_inventario_pessoal_no_commit.sh:23]

## CENSO FECHADO

leitores:

- bin/volta_intermediaria.sh:15
- bin/volta_intermediaria.sh:72
- bin/suite_impacto.py:301
- bin/suite.sh:269
- bin/regua.sh:138
- bin/tests/test_suite_impacto.py:893
- app/docs/INFRA.md:31

escritores:

- bin/suite_impacto_host.sh:16
- bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38
- bin/tests/test_cpuset_de_teste.sh:51
- bin/tests/test_publicacao_sem_nome.sh:77
- bin/tests/test_prepush_testa_o_commit.sh:110
- bin/tests/test_inventario_pessoal_no_commit.sh:61

arquivos:

- `bin/suite_impacto_host.sh`
- `bin/tests/test_cpuset_de_teste.sh`
- `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh`
- `bin/tests/test_inventario_pessoal_no_commit.sh`
- `bin/tests/test_prepush_testa_o_commit.sh`
- `bin/tests/test_publicacao_sem_nome.sh`
- `bin/tests/test_suite_impacto.py`

## 16/12 20:46 · sessao 01f842a87ec2 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: corrigir o selo, a Pauta do clique e as duas fronteiras de escrita | onde: app/folha/porta_export.py:577

**BLOQUEIA**

1. **B1 — o selo ainda veta pessoa fora do TXT.** A tem vínculo 12x36, está sem código Domínio e ainda está sem mensal. B está apto. Pelo cadastro, B deve sair sozinho com `0150=50`. Em memória, o comando do selo marcou A como “sem fechamento para a classificação” e as duas portas emitiram **zero TXT**. A main excluía A pelo código. `app/colaboradores/views.py:399,1410` · `app/folha/export.py:986` · `app/folha/porta_export.py:573–579,1610–1631`
2. **B2 — o cron ainda veta o Comercial em 11 entregue fora da guarda.** Com A elegível e B Comercial, a matriz preserva A e permite que B receba `furo_espelho`. O `--apply` gravou **zero retratos** em memória e B ficou com motivo vazio. A main atualizava o retrato inteiro. O teste novo exige zero escritas nessa variante, contrariando a matriz. `x_decisao_da_lei.md:5–17` · `app/config/crons.py:1769` · `app/folha/management/commands/lavrar_retrato_folha.py:82–95` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:104`
3. **O veto diário alcança a fatia Comercial da mesma pessoa.** Em 11 entregue fora da guarda, com troca de vínculo e um dia Comercial apurado com furo, `apurar_furo_da_exportada --apply` deveria gravar `furo_apurado=True` naquele dia. Em memória, a presença de 12x36 em outra data deixou o campo **NULL**, com **zero escritas**. A main preenchia a coluna. O mesmo veto mensal por pessoa alcança todo o `DiaPago` no botão Recalcular. `app/colaboradores/views.py:399–449` · `app/ponto/management/commands/apurar_furo_da_exportada.py:132` · `app/ponto/services/dia_pago.py:164–179,737–743` · `app/ponto/services/fechamento.py:1343–1372`
4. **B4 — o selo apura a falha e o clique deixa o DP sem aviso.** Com A apto e consulta de HE sem resposta, o selo fica vermelho. O POST deve recusar o TXT, preservar a lavra e publicar **uma Pauta** com motivo, batidas e escala. Em memória, recusou e publicou **zero pautas**. O retorno pelo selo vem antes da coleta e o comando do selo só grava o resultado da medição. A main carecia desse aviso. `x_leis.txt:1` · `app/folha/views.py:150–153,196–200` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`
5. **A restauração pode mudar o valor entre a conferência e a aprovação.** Intercalei em memória a escrita que `desvio_o68b --reverter` pode fazer sem a trava da Empresa. O POST conferiu **30 min**, aprovou um mensal com **60 min** e registrou `0150=50`. Com os lados divergentes, a emissão deveria recusar. A restauração já escapava da trava na main. `app/ponto/management/commands/desvio_o68b.py:192–199` · `app/ponto/services/fechamento.py:2000–2010` · `app/folha/views.py:248–265,300–309` · `app/folha/models.py:185–196`

**FILA 1.** O `--apply` imprimiu **0 entram / 2 bloqueados** e gravou **1 entra / 1 bloqueado** em memória. O placar antecede a mescla. Tela e PDF reordenam por suas próprias chaves. O detalhe por pessoa usa a primeira linha em caso de duplicidade, e a mescla preserva a ordem interna desse grupo. `app/folha/management/commands/lavrar_retrato_folha.py:68–98` · `app/folha/views_retrato.py:232,407` · `app/folha/retrato_folha.py:970–983`

**Conferências.** Os seis testes em memória passaram, com relógio fixo e `0150=50` explícito. B3 gera ensaio válido sem registrar. No apply, `NOVO` e seu anúncio vêm após o commit. Em memória, uma falha de disco após o commit deixou o registro sem arquivo e a empresa seguinte emitiu. O comando prevê recuperação na repetição. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:122,376–489` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:87` · `app/folha/management/commands/regerar_txt_dominio.py:62–79,168–195,225–234`

O POST mantém leitura, conferência, aprovação e registro dentro do `atomic`. A recusa tardia marca rollback, e a Pauta já coletada sai depois. A publicação do holerite toma Empresa antes de Colaborador e Lote. A comparação confronta presença e linhas de rubrica das matrículas elegíveis. O registro reconfere selo, versão, lista de ausências e layout. Os testes de catálogo, presença em um só lado e rollback real foram lidos. Execução com banco, corrida em PostgreSQL, impacto em produção e histórico das duas expectativas alteradas [nao verificado]. `app/folha/views.py:127–143,245–309` · `app/folha/porta_export.py:1539–1558,1587–1638` · `app/holerite/management/commands/processar_lote_holerite.py:139–157` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136–196` · `app/folha/tests/test_porta_do_export.py:1037`

## 16/12 20:45 · sessao f062b700132e · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: vermelho 1 | proximo: Code executar RED-CERTO e suite | onde: app/r.md:22

A permuta exige quatro cartas aprovadas e com documento no registro `CartaPermuta`. A porta valida grupo, papel, colaborador, contraparte e data antes da primeira edição. Ausência viva em qualquer das quatro células barra o ato com colaborador, dia, tipo e status no aviso. A troca simples segue usando `Ausencia`. [ponto/portas/celula.py:834](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:834) [ponto/portas/celula.py:1009](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:1009) [ponto/portas/celula.py:1103](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:1103)

Os quatro mutantes pedidos aceitam carta em espera, olham só o dia assumido, ignoram `aguardando_documento` ou removem a trilha da decisão. As asserções correspondentes estão no [r.md](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/r.md:7). Corrigi o mutante de feriado no caminho presente na base, em [colaboradores/tests/test_feriado_matriz_p1.py:70](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/colaboradores/tests/test_feriado_matriz_p1.py:70).

Os 12 arquivos Python compilaram em memória, `git diff --check` passou e seis testes do censo e do gate de escala passaram com `unittest`. Suite com banco, isolamento entre schemas, migração, Ruff e certificação RED-CERTO seguem [nao verificado]. [r.md:22](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/r.md:22) [nao verificado]

## 16/12 20:44 · sessao 5c38df5f58b4 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado | proximo: Code roda suíte, RED e mutantes, depois opus verifica | onde: app/r.md:11

O Resolver avulso exibe o aviso de abono em dia trabalhado após o fecho do chamado e a gravação da auditoria. O Haiku acrescenta o mesmo aviso à confirmação e mantém o motivo `escrita_aplicada`. `app/ponto/services/veredito_celula.py:524`, `app/core/views_ia.py:1003`

O vigia usa a mesma consulta na semana ISO anterior. A pauta mostra o total e um exemplo com datas e registrador. O retorno traz todas as ocorrências. O custo previsto é uma leitura de aprovadas com o registrador e uma chamada ao juiz de batidas por dia elegível. `app/ponto/services/vigia_ausencia.py:50`, `app/r.md:9`

Os mutantes descritos trocam o dia do turno por `timestamp__date`, antecipam o aviso para antes do fecho, ignoram o efeito vigente e duplicam a consulta no vigia. [Relatório RED-CERTO](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-203458/app/r.md:11)

Sintaxe, `git diff --check` e ensaio em memória conferidos. Suíte com banco, RED na base, mutantes e ponta a ponta [nao verificado]. `app/r.md:25`

## 16/12 20:36 · sessao c255e02b9de4 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: verde | proximo: seguir com o RED e o verde da fatia 1 | onde: x_aval_v2.txt:3 [nao verificado]

1. **Resolver avulso.** A fatia 1 põe o aviso em **Resolver dia → Justificado** e deixa **Justificados em lote** para a fatia 2. A view usa `acoes` na mensagem de uma data e resume os sucessos por contagem quando recebe várias. Monte a nova lista depois do fecho e da auditoria, como prevê o aval. Para manter o recorte mesmo com um único dia marcado no lote, use o campo `data` do formulário avulso como critério. O lote envia `datas`. `x_aval_v2.txt:3`, `x_aval_v2.txt:4`, `app/ponto/views.py:3610`, `app/ponto/views.py:3657`, `app/ponto/views.py:3670`, `app/ponto/views.py:3679`, `app/ponto/services/veredito_celula.py:524`, `app/ponto/services/veredito_celula.py:532`, `app/templates/ponto/partials/_veredito_dia.html:45`, `app/templates/colaboradores/partials/_calendario_grade.html:152`

2. **Quatro linhas medidas.** O anexo do BACKLOG vivo traz as quatro medições e a nota do RELATO. Na cópia, as linhas ainda aparecem em `FILA`. O registro sem commit cabe na L-106. Nas linhas vivas, atualize a coluna `FILA: medir` para refletir as saídas abaixo. `x_backlog_vivo.txt:1`, `x_backlog_vivo.txt:5`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3322`, `app/docs/LEIS.md:134`, `CLAUDE.md:238`

   - **Rejeita com irmã aprovada** fecha no recorte medido. São 0 intervalos, 0 colaboradores e 0 dias em aprovada + aberta e em aprovada + rejeitada. Tentativas históricas [nao verificado]. `x_backlog_vivo.txt:1`, `x_leitura_dos_4_itens.md:7`
   - **Peça na raiz** vai à lista do DP. Hoje são 0 intervalos, 0 colaboradores e 0 dias. Em qualquer estado são 2 intervalos, 2 colaboradores e 4 dias. `x_backlog_vivo.txt:2`, `x_leitura_dos_4_itens.md:11`
   - **Reenvio de anexo** vai à lista do DP. São 53 anexos em 40 colaboradores, com edição próxima em 3, 5, 6 e 9 IDs nas janelas de 1, 10, 60 e 1.440 minutos. Edição entre os dois passos [nao verificado]. `x_backlog_vivo.txt:3`, `x_leitura_dos_4_itens.md:15`
   - **Abandono** vai à lista do DP. São 152 linhas, 9 colaboradores e 52 datas de criação. Os 21,7 s são da leitura do laço, com 543 colaboradores varridos e 259 candidatos. Duração do `--apply` e espera do TXT [nao verificado]. `x_backlog_vivo.txt:4`, `x_leitura_dos_4_itens.md:17`, `x_leitura_dos_4_itens.md:19`

## 16/12 20:34 · sessao 8bd8aa242329 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar o Resolver avulso e registrar as quatro linhas medidas | onde: app/docs/BACKLOG.md:3319

**1. Disputa de arquivos.** Cruzei os sete arquivos do censo, testes inclusive, com os 60 caminhos da PAR e os caminhos nomeados da O10-D. A interseção é zero nas duas comparações, contando `app/ponto/models.py` e `app/core/portas.py` entre os acréscimos da j3. A lista nominal dos testes adicionais da j3 está [nao verificado]. Pela regra de raias, consultar `views.py`, `models.py` ou `portas/celula.py` é compatível com a construção em paralelo. O critério é o arquivo que a fatia vai alterar. `x_arquivos_das_vizinhas.txt:28`, `x_arquivos_das_vizinhas.txt:89`, `.claude/skills/raias-e-pouso/SKILL.md:36`

**2. Aviso ao admin.** As duas portas comportam o aviso sem editar `app/ponto/views.py` se a fatia 1 disser **Resolver dia → Justificado, avulso**, mais **confirmação do Haiku**. Na cópia, os dois retornos ainda trazem apenas a confirmação atual. RED, verde e exibição executada estão [nao verificado]. `app/ponto/services/veredito_celula.py:535`, `app/core/views_ia.py:1005`

- **Resolver avulso.** A view junta `r['acoes']` em `oks[0]`, incorpora o texto à mensagem de sucesso e o entrega a `resposta_acao`. O lote **Justificados** usa `len(oks)` e só acrescenta detalhes das recusas. Com duas ou mais datas, anexar o aviso a `acoes` deixa o aviso invisível ao admin. O encaixe é levar **Justificados em lote** à fatia 2 junto das demais mudanças em `views.py`. `app/templates/ponto/partials/_veredito_dia.html:52`, `app/templates/ponto/partials/_veredito_lote_barra.html:13`, `app/ponto/views.py:3657`, `app/ponto/views.py:3670`, `app/ponto/views.py:3679`, `app/core/respostas.py:159`
- **Chamado e trilha.** O fecho usa `acoes` para montar o texto gravado no chamado. A auditoria usa a lista na descrição e em `valor_depois`. Para o `Justificado` bem-sucedido, monte uma **nova lista para o retorno** depois do fecho e da chamada de auditoria, com o aviso calculado sobre a ausência devolvida pelo ato. `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:243`, `app/ponto/services/veredito_celula.py:524`, `app/ponto/services/veredito_celula.py:532`, `app/ponto/services/veredito_celula.py:535`
- **Haiku e vigia.** O Haiku recebe a ausência já aprovada. Acrescente o aviso só ao JSON `resposta`, que a tela exibe. A trilha do intake lê `motivo`, que continua `escrita_aplicada`. A consulta comum lê o efeito vigente `ABONA` e usa `dias_da_ausencia` e `batidas_do_dia_turno`. O vigia usa as mesmas datas nas aprovadas, por período e `registrado_por`, na pauta semanal do DP. A frase deve preservar a regra do cálculo: as horas trabalhadas contam e o abono cobre só o previsto descoberto. `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:889`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1003`, `app/templates/core/_copiloto.html:187`, `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/ponto/services/vigia_ausencia.py:238`, `app/ponto/services/dia_pago.py:410`

**3. Item 2.** A leitura anexada sustenta **um fechamento no recorte medido e três encaminhamentos ao DP**. O pronto do aval literal exige uma linha por item no BACKLOG. As quatro linhas da cópia ainda estão em `FILA`, sem os números da sonda. A regra também pede registrar a saída simples no RELATO. Dinheiro errado já exportado está [nao verificado] nos quatro itens. `x_aval.txt:1`, `x_aval_v2.txt:6`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3320`, `app/docs/BACKLOG.md:3321`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:235`, `CLAUDE.md:238`

| Item | Linha para registro |
|---|---|
| AUSENCIA-REJEITA-COM-IRMA-APROVADA | **Fecha no recorte medido.** 0 intervalos, 0 colaboradores e 0 dias nos dois cruzamentos, aprovada + aberta e aprovada + rejeitada. A porta rejeita só as abertas. Tentativas históricas [nao verificado]. `x_leitura_dos_4_itens.md:7`, `app/ponto/views.py:2947`, `app/ponto/services/ausencia.py:1030` |
| AUSENCIA-PECA-NA-RAIZ | **Lista ao DP.** Fila atual: 0 intervalos, 0 colaboradores e 0 dias. Em qualquer estado: 2 intervalos, 2 colaboradores e 4 dias. Cobrança indevida no histórico [nao verificado]. `x_leitura_dos_4_itens.md:11`, `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:1358` |
| AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO | **Lista ao DP.** 53 anexos em 40 colaboradores. Edição próxima em 3, 5, 6 e 9 IDs nas janelas de 1, 10, 60 e 1.440 minutos, respectivamente. Edição entre os dois passos do mesmo reenvio, anexo indevido e colaboradores e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:15`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1159` |
| ABANDONO-FRONTEIRA-DO-APPLY | **Lista ao DP.** 152 linhas em 9 colaboradores e 52 datas de criação. Leitura do laço em 21,7 s, com 543 varridos e 259 candidatos. Duração do `--apply`, espera efetiva do TXT e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:19`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/folha/export.py:599` |

## CENSO FECHADO

O censo fixa o recorte proposto, com o teste do Resolver na entrada HTTP, o da confirmação no Haiku e o da pauta no vigia. O diff do construtor está [nao verificado]. `app/ponto/tests/test_veredito_view.py:44`, `app/core/tests/test_haiku_cirurgico.py:93`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:178`

leitores:

- app/ponto/services/veredito_celula.py:535
- app/ponto/views.py:3657
- app/core/respostas.py:159
- app/core/views_ia.py:1005
- app/templates/core/_copiloto.html:187
- app/ponto/models.py:815
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/veredito_celula.py:505
- app/ponto/services/veredito_celula.py:524
- app/ponto/services/veredito_celula.py:532
- app/ponto/services/checar_ausencia.py:46
- app/core/views_ia.py:1003
- app/ponto/models.py:882
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:223
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:409
- app/chamados/services/nota.py:103
- app/ponto/portas/celula.py:1203
- app/core/observ.py:152
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:320
- app/ponto/services/veredito_celula.py:535
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/tests/test_veredito_view.py:44
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:178

## 16/12 20:29 · sessao b3e70c12c652 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: recortar o aviso fora de views.py e registrar o item 2 como medição pendente | onde: .claude/skills/raias-e-pouso/SKILL.md:36

## 1. Construção em paralelo

**O dossiê inteiro disputa arquivo com a PAR.** O diff fornecido mexe em `aprovar_colaborador`, e o aviso mexeria em outras funções de `app/ponto/views.py`. RAIAS 1 usa **arquivo em comum** como critério para construção simultânea. A L-107 rege o merge e o deploy. Deixar o pouso para depois da PAR resolve a ordem de publicação. Para construir agora, o diff precisa sair de `views.py`. `x_aval.txt:1`, `app/ponto/views.py:1539`, `app/ponto/views.py:2638`, `.claude/skills/raias-e-pouso/SKILL.md:36`, `app/docs/LEIS.md:135`

**Menor recorte com aviso visível ao DP já na cópia:** uma consulta informativa em `services/ausencia.py` e uma saída na confirmação de lançamento já existente no Haiku. Essa porta usa a mesma criação aprovada da tela e aceita um intervalo. É uma escolha de recorte para o brief. O botão **Lançar ausência** e as demais saídas de `views.py` entram depois da PAR. O trabalho de triagem automática do Haiku tem linha própria de só registro. `app/core/views_ia.py:983`, `app/core/views_ia.py:997`, `app/ponto/services/checar_ausencia.py:43`, `app/ponto/views.py:2694`, `app/docs/BACKLOG.md:2890`

O recorte abaixo fica fora dos arquivos fornecidos para PAR e O10-D j2. O RELATO localiza a junção da O10-D em `portas/celula.py` e registra a pendência de ordem de trava. A lista final de arquivos da j3 está [nao verificado]. `app/docs/RELATO.md:5809`, `app/docs/RELATO.md:5814`

## 2. Trava e vez de pouso [nao verificado]

**A trava da LOST caiu.** O anexo registra `1b3b1f618` em 14/12 às 23:17:06 com retorno `0`. O RELATO identifica esse merge como LOST-UPDATE-AUSENCIA e registra `health 200` e zero migrations pendentes. O merge `d0c687aea` é o da DP-LOTE. A espera que ficou escrita no BACKLOG do aviso está vencida. `app/docs/RELATO.md:5759`, `app/docs/RELATO.md:5761`, `app/docs/BACKLOG.md:2891`

**A vez “depois do pouso da ACORDA fatia 2” também já passou.** O RELATO identifica a queda dessa trava no pouso das 14:56, merge `01987fb8b`. A obra posterior `ACORDA-FATIA2-0612` também consta como pousada, em `4f68724a8`. Pode-se atualizar o brief e retirar as duas esperas vencidas, respeitada a prioridade da PAR. `app/docs/RELATO.md:7486`, `app/docs/RELATO.md:7509`, `app/docs/RELATO.md:1232`, `app/docs/RELATO.md:8`

## 3. Dossiê de 13/12 na cópia atual

**A regra do aviso confere.** A frase antiga ainda aparece na própria linha do BACKLOG, ao lado da correção. A opção simples é trocar o literal antigo pelo texto aprovado para o brief: “Atenção: há batidas de ponto apuráveis no período ({datas}). As horas trabalhadas continuam no cálculo. O abono cobre apenas a parte da jornada prevista que essas horas não cobrem.” A instrução de avisar sem travar está na linha da obra. O efeito no cálculo vem do B-B21. `app/docs/BACKLOG.md:2891`, `app/docs/PROMPTS.md:1370`, `app/ponto/services/dia_pago.py:410`, `app/ponto/services/dia_pago.py:428`

O RELATO registra **14 colaboradores, 14 dias e 21 lançamentos** para o aviso. Distribuição por porta, autor ou estado e efeito financeiro exportado estão [nao verificado]. O hash informado da cópia está [nao verificado] porque o diretório não expõe metadados Git. `app/docs/RELATO.md:4118`

| Sítio da seção 5 | Âncora atual |
|---|---|
| Efeito, férias, dias da ausência e batidas do turno | `app/ponto/catalogo/ausencias.py:95`, `app/ponto/catalogo/ausencias.py:293`, `app/ponto/models.py:854`, `app/ponto/services/ausencia.py:383`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425` |
| Origem da criação, reabertura e edição de tipo ou faixa | `app/ponto/services/ausencia.py:320`, `app/ponto/services/ausencia.py:454`, `app/ponto/services/ausencia.py:666`, `app/ponto/services/ausencia.py:727`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1454`, `app/ponto/services/ausencia.py:1484`, `app/ponto/services/ausencia.py:1515` |
| Origem da aprovação e da edição de período | `app/ponto/services/ausencia.py:1083`, `app/ponto/services/ausencia.py:1091`, `app/ponto/services/ausencia.py:1195`, `app/ponto/services/ausencia.py:1263`, `app/ponto/services/ausencia.py:1287` |
| Tela DP e respostas de criação, lote, aprovação individual, reabertura e edições | `app/ponto/views.py:2638`, `app/ponto/views.py:2694`, `app/ponto/views.py:2471`, `app/ponto/views.py:2485`, `app/templates/ponto/ausencias.html:316`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/ponto/views.py:2822`, `app/ponto/views.py:2831`, `app/ponto/views.py:2921`, `app/ponto/views.py:2924`, `app/ponto/views.py:3054`, `app/ponto/views.py:3076`, `app/core/respostas.py:143` |
| Resolver dia, PWA, API e Haiku | `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:535`, `app/ponto/views.py:3672`, `app/ponto/views.py:3679`, `app/ponto/views.py:2773`, `app/ponto/views.py:2794`, `app/api/views.py:1777`, `app/api/views.py:1809`, `app/api/views.py:1810`, `app/api/views.py:1814`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1005` |
| Commands de correção e disputa | `app/ponto/services/ausencia.py:1929`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:67`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:277`, `app/chamados/services/materializacao.py:1082`, `app/chamados/services/materializacao.py:1105` |
| Vigia, autor e pauta semanal | `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:50`, `app/ponto/services/vigia_ausencia.py:227`, `app/ponto/services/vigia_ausencia.py:238`, `app/config/crons.py:790`, `app/docs/BACKLOG.md:2890`, `app/docs/BACKLOG.md:2891` |
| Cruzamentos anotados no dossiê | LOST `app/docs/BACKLOG.md:2665`, LOTE7 `app/docs/BACKLOG.md:906`, RECUSA `app/docs/BACKLOG.md:825`, HAIKU `app/docs/BACKLOG.md:2890` |

**O que a LOST mudou no desenho.** A criação normal toma as travas dos donos antes de procurar o mesmo fato e escrever. Edição e decisão relêem a linha sob trava e gravam os campos do ato. Na aprovação individual, o intervalo passa por um único `atomic`, e a resposta de sucesso vem após a saída dele. O aviso deve ler a **linha devolvida pelo ato bem-sucedido**, com o tipo e o intervalo efetivos. Na aprovação em grupo, deve juntar só as datas das linhas efetivamente aprovadas quando essa porta entrar. O reenvio idempotente da API conserva `ja_recebido` e o mesmo ID. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:480`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1132`, `app/ponto/services/ausencia.py:1207`, `app/ponto/views.py:2858`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/api/views.py:1805`

**Primeira fatia proposta:** confirmação do lançamento aprovado no Haiku e leitura do **mesmo resultado** pelo vigia semanal, só para aprovadas, por período e `registrado_por`. O sentinela entra porque o quinto caso, como escrito, exige igualdade entre as datas do aviso e as do vigia. Se o pronto for reduzido ao aviso no retorno, a opção mais simples é levar a asserção do vigia inteira para a fatia seguinte. Para os cinco casos literais, basta o canal semanal existente. `app/core/views_ia.py:997`, `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`, `x_dossie.md: seção 6`

RED e verde na mesma porta, com efeito vigente `ABONA`, `dias_da_ausencia` e `batidas_do_dia_turno`. O lançamento tem sucesso nos cinco casos. `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/docs/BACKLOG.md:2891`

1. Uma batida apurável, inclusive pendente de validação → aviso com a data do turno. `app/ponto/turnos.py:3004`, `app/ponto/turnos.py:3444`
2. Dia sem batida → sucesso sem aviso. `app/ponto/turnos.py:3444`
3. Só retratadas → sucesso sem aviso. Uma marca apurável remanescente acende o aviso. `app/ponto/turnos.py:3023`, `app/ponto/tests/test_selo_f4_universo_do_dia.py:68`
4. Entrada às 19h em D e saída às 7h em D+1 → aviso só para D. `app/ponto/tests/test_selo_f4_universo_do_dia.py:77`
5. D a D+2, com marcas em D e D+2 → um aviso com essas duas datas, e o vigia encontra as mesmas datas na aprovada. `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3444`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`

## 4. ENTRADA-DE-OBRA

**Uma leitura única para quatro itens cabe.** Cada item precisa de três respostas próprias: **já faz?**, **quantos colaboradores e dias são afetados, com dinheiro errado já exportado?**, **cabe aviso ou cadastro na origem?** Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. A saída simples vai ao **RELATO e ao BACKLOG**. Se passar nas três, o laudo pode indicar **candidata a obra**. A abertura fica para outro aval, pois este proíbe obra nova. `CLAUDE.md:233`, `CLAUDE.md:235`, `CLAUDE.md:237`, `x_aval.txt:1`

| Item | O que a cópia permite conferir | Medida que falta |
|---|---|---|
| Rejeita com irmã aprovada | A rejeição percorre as irmãs abertas. A aprovada fica fora do conjunto. `app/ponto/views.py:2947`, `app/ponto/views.py:2950` | Intervalos, colaboradores, dias e dinheiro errado já exportado [nao verificado]. `app/docs/BACKLOG.md:3319` |
| Peça na raiz | A tela serve a peça da raiz. O rejulgador e a reabertura consultam o documento da própria linha, e a fila consulta status e prazo da linha. `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:804`, `app/ponto/services/ausencia.py:1358`, `app/ponto/services/ausencia.py:1499` | Irmãs aguardando com peça na raiz, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3320` |
| Reenvio no fato certo | Há identificação do mesmo fato na criação. O anexo posterior passa pela instância e confere a abertura sob trava, sem comparar o tipo e a data originais do envio. `app/ponto/services/ausencia.py:478`, `app/ponto/services/ausencia.py:1159`, `app/api/views.py:3096` | Reenvios com edição entre as etapas, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3321` |
| Fronteira do apply de abandono | A transação envolve o `handle` inteiro e o laço de colaboradores. Mudar a unidade de rollback foi deixado para decisão explícita. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:43`, `app/docs/BACKLOG.md:3322` | Duração, espera do TXT, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3322` |

**Correção mais simples para o item 2:** nesta rodada, entregar a leitura estática e marcar as quatro medições como `[nao verificado]`. Os números fornecidos medem o aviso de abono. O pronto com quatro números exige as quatro sondas de leitura e seus resultados raspados. A existência dos `PROXIMO.md` dos quatro itens está [nao verificado]. `app/docs/RELATO.md:4118`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:234`

## CENSO FECHADO

leitores:

- app/core/views_ia.py:1005
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/checar_ausencia.py:46
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:171
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:383
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:477
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:454
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:124

_3398 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
