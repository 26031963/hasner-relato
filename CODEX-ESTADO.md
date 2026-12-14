# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 01:09** · publicado em **14/12/2026 01:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 14/12 00:06 · sessao b14928f887e1 · ANEXO-CORTADO · leitura · origem=Code

RESUMO: vermelho (é obra, mas o aval omite o pouso da guarda que libera o Codex) | proximo: registrar a dependência no BACKLOG e o PUXA no RELATO | onde: CLAUDE.md:303 [nao verificado]

- **Já faz?** O wrapper corta o envelope raspado em 300.000 bytes sem avisar. A receita do verificador põe o diff por último por causa do corte e só grava o rc. Os sidecars do wrapper não carimbam o truncamento. A candidata da ACORDA mantém o `head -c`. (bin/codex_pergunta.sh:880–884,910–911,814–819,1176–1182; app/docs/MODO-CHAT-CODEX.md:42–47; x_3_bloco_na_acorda.txt:21)
- **Quanto afeta e quem quebra?** 32 de 607 pastas (5,27%) passaram do teto na soma crua de `x*`: PAR-PELO-TURNO 14, DIA-DA-BATIDA 4, LOST-UPDATE 4, avais 4, EMENDA-V3 3, VERMELHO-DE-BASE, CADEIA-DO-CONTRATO e ACORDA-USO 1 cada. O Code despacha construtor e verificador com anexos e chama a sonda pelo mesmo wrapper. A medida não conta cabeçalhos, sonda ou efeito da raspagem. Quais chamadas efetivamente cortaram, quais passarão a falhar e se o corte causou as duas voltas citadas ficam [nao verificado]. (x_2_medida.txt:1–33; x_1_aval.txt:1; app/docs/MODO-CHAT-CODEX.md:26–31,42–47; app/docs/PISTA.md:163–165)
- **Origem e MENOS-E-MAIS.** Basta `wc -c` no `SESSAO.md` inteiro, após raspar na 1b. A conta inclui os cabeçalhos dos anexos e a saída da sonda que entra no envelope, inclusive stderr. Pergunta e moldura externa ficam fora. Até 300.000 bytes inclusive, encaminhar o próprio arquivo inteiro. Acima, stderr com total, teto e bytes brutos por anexo, usando nome de exibição seguro ou `anexo N` quando o nome puder conter dado pessoal, e `exit 4`. Isso reaproveita a porta e elimina o `head -c`, que pode deixar só o primeiro byte de um `é`. (CLAUDE.md:175–179,233–238; app/docs/PROMPTS.md:3906; bin/codex_pergunta.sh:872–884,908–911; bin/raspar_publico.py:28–40)
- **Vaga e trilha.** A recusa preserva o `ini` com pergunta raspada ou retida, grava `fim` com thread `-` e rc 4, e limpa os temporários. Ocorre antes do slot de execução e da trava da resposta. Nenhuma resposta ou sidecar novo nasce, e os antigos podem sobrar. O construtor com anexo já abriu a vaga, então o trap registra o fecho, libera a lease e emite `CODEX_RESULTADO rc=4 motivo=FALHA_EXECUCAO`. A sonda padrão pode registrar rc próprio 0 antes da recusa do wrapper. (bin/codex_pergunta.sh:470–475,544–551,744–751,795–858,915,979–1014; bin/sonda_leitura.sh:245–251)
- **Repetição.** A suite de impacto trata falha do selo como vermelho, e a volta só distingue 3 e 75. A ACORDA da cópia só avança com zero. A receita do Code orienta tentar depois no 75. Retry de rc 4 na candidata ou em lançadores de produção fica [nao verificado]. Para envelope grande, vale dividir o pedido antes de reenviar. (bin/suite_impacto.py:301–305; bin/volta_intermediaria.sh:58–69; bin/acorda.py:81–105; app/docs/MODO-CHAT-CODEX.md:26–31; x_1_aval.txt:1)
- **RED proposto.** Em `test_codex_sonda.sh`, 300.001 bytes raspados devem dar rc 4 sem invocar o Codex, com diagnóstico e `ini/fim` (mutante restaura `head -c`); 300.000 devem chegar inteiros com sentinela UTF-8 (mutante troca `>` por `>=`); bruto acima que encolhe deve passar (mutante mede bruto); excesso causado só por cabeçalhos ou só pela saída da sonda deve recusar (mutantes omitem cada parcela); nome com dado pessoal deve sair com rótulo seguro e tamanho (mutante imprime basename cru). Em `test_codex_pergunta.sh`, verificar fecho e reutilização da vaga do construtor (mutantes pulam o fecho ou a liberação). (bin/tests/test_codex_sonda.sh:73–88,115–121; bin/tests/test_codex_pergunta.sh:1516–1537)
- **Quem constrói?** Codex, quando tiverem pousado **a ACORDA-NA-PORTA-USO**, pela ordem do aval, **e a habilitação PETREA-CODEX-1212-0945**, que muda wrapper, disjuntor e `test_wrapper2_lista_fechada.sh` e espera PAR e HOOK-STOP-9G. O texto da cláusula já pousou. A guarda da cópia ainda recusa o wrapper e seus selos com rc 3. O diff exige mão única, opus final completo e `APROVA-DIFF` antes do merge. (x_1_aval.txt:1; CLAUDE.md:293–305; app/docs/BACKLOG.md:3344; app/docs/RELATO.md:4711,5043–5044; bin/codex_pergunta.sh:293–302,1133–1139)

## 14/12 00:05 · sessao f1ce52088318 · - · - · origem=Ronald (tmux)

Na 1b, a recusa mantém o `ini` raspado e grava `fim` com thread `-` e rc 4. O trap limpa o envelope temporário. A chamada sai antes de tomar slot e antes da trava da resposta, portanto não cria resposta, `.id`, `.rc` ou JSONL próprios. Sidecars antigos de uma resposta homônima podem sobrar. [bin/codex_pergunta.sh:795–858,872–884,915,975–1014]

O construtor com anexo já publicou `abriu` e o registro da vaga. Em saída normal por rc 4, o trap publica `fechou`, fecha a projeção com `FALHA_EXECUCAO` e libera a lease por EOF. Sonda no construtor é recusada antes da vaga. [bin/codex_pergunta.sh:470–475,510–551,744–751,802–829] [bin/codex_admissao.py:279]

REDs e mutantes propostos:

- Envelope raspado `300001` dá rc 4 sem invocar o Codex e deixa o par `ini/fim`. Mutante restaura `head -c` ou remove a recusa. [bin/tests/test_codex_sonda.sh:73–88,115–121,295–301]
- Envelope raspado `300000` chega inteiro, com uma sentinela UTF-8 no fim. Mutante troca `>` por `>=`. Dado cru maior que o teto que encolhe na raspagem passa. Mutante mede bruto. Mistura que estoura por cabeçalhos e saída da sonda, incluindo stderr, é recusada. Mutantes omitem cada componente. [bin/codex_pergunta.sh:872–884] [bin/tests/test_codex_sonda.sh:73–108]
- Anexo com nome e CPF de teste no basename produz mensagem com rótulo raspado e tamanho. Mutante usa basename bruto. No construtor, outro caso verifica `fechou` e reutilização imediata da vaga. Mutantes pulam a trilha de fecho ou a liberação. [bin/tests/test_codex_sonda.sh:62–88] [bin/codex_pergunta.sh:510–546,876–883] [bin/tests/test_codex_pergunta.sh:1516–1537] [nao verificado]

O UTF-8 é gravado antes do corte. Com 299999 bytes ASCII seguidos de `é`, `head -c 300000` conserva só o primeiro byte de `é`. A reação do executor é [nao verificado]. [bin/raspar_publico.py:28,40] [bin/codex_pergunta.sh:884]

## 14/12 00:05 · sessao aac078e73fd3 · - · - · origem=Ronald (tmux)

**Vermelho no pré-requisito.** A ACORDA vem primeiro e toca o wrapper pelo rito antigo. O Codex só pode construir ANEXO-CORTADO depois do pouso da ACORDA e do pouso da mudança de guarda PETREA-CODEX-1212-0945, que abrange wrapper, disjuntor e `test_wrapper2_lista_fechada.sh`. A cláusula já vigora para obras abertas depois do 0950, mas a guarda da cópia ainda recusa o wrapper e os selos que o nomeiam com rc 3. Registre a dependência via `PUXA`. O diff final exige mão única, opus final completo e `APROVA-DIFF` antes do merge. (x_1_aval.txt:1; app/docs/PROMPTS.md:3815–3816,3883; app/docs/RELATO.md:5043–5044; CLAUDE.md:293–305; bin/codex_pergunta.sh:293–302,347–357,1123–1139; .claude/skills/fila-e-dossie/SKILL.md:35; .claude/skills/codex-e-agentes/SKILL.md:28–38)

A quarta pergunta da ENTRADA-DE-OBRA é sobre peça padrão de mercado e já vale como conduta. `wc -c` no envelope raspado, comparação `> 300000` e recusa no bloco 1b usam a porta e peças existentes. A mensagem pode reaproveitar o juiz de raspagem no nome-base e usar um identificador por posição se a raspagem recusar. O `head -c` atual pode partir um caractere UTF-8. (app/docs/PROMPTS.md:3906; app/docs/RELATO.md:5352; CLAUDE.md:175–179,233–238; bin/codex_pergunta.sh:873–884; bin/raspar_publico.py:28–40)

## 14/12 00:03 · sessao 94fbb7c08e98 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir a perda na virada e provar os REDs pelo fechamento | onde: app/ponto/motor_calculo_v2.py:2874

Comparei a candidata com a main pelo diff fornecido. Execução Django, incidência e valores gravados em produção [nao verificado]. Apliquei o bloqueio por achado, inclusive quando resta dúvida sobre uma entrega obrigatória. `CLAUDE.md:162–167` [nao verificado]

1. **Duas jornadas no mesmo dia — BLOQUEIA se o juiz as distingue.** Com duas jornadas de 240 min, HE **0/0** e DSR sobre HE **zero**. Se a ata documentar uma pausa e o juiz reconhecer jornada única, **120/120** é a conta correta, com **4 h** de reflexo nas condições da sonda. A chave por data não distingue as duas leituras. O POST de recálculo leva batidas e ata ao juiz. O veredito do lote exato nessa porta fica [nao verificado]. **Obra:** criou o grupo diário. A main descontava 240 por par e dava **0/0** com as mesmas bases. **Cura no motor, coberta:** agrupar pela jornada julgada. RED com dois turnos persistidos no mesmo dia, mensal e `DiaPago`, com C37 como controle de jornada única. Mutante: chave só por data. `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:55–56` · `app/ponto/urls.py:31` · `app/ponto/services/fechamento.py:415–440` · `app/ponto/motor_calculo_v2.py:3097–3104,3180–3199,3430–3445` · `x_9_diff_producao.txt:659–676`

2. **Virada perde 240 min — BLOQUEIA se o segundo par é de 21/10 no juiz.** O primeiro pertence a 20/10. O segundo deve creditar **240 min na 11** se constitui nova jornada, inclusive na troca confirmada. Se for continuação do mesmo turno, vale o dia inicial. O fechamento passa a competência empresarial à fábrica e chama os dois juízos na troca. **Obra:** o novo fecho v6 transforma o par de contexto em predecessor, que pode arrastar o segundo para fora da janela. A main, com o teto diário separando o primeiro como na sonda v4, não tem esse par fechado para herdar. **Cura no motor, coberta:** preservar o dia do segundo par quando o juiz o reconhece como jornada nova, mantendo a confirmação de vínculo e o a6. RED pelo fechamento para 10/11 e Comercial → 12x36, conferindo IDs, 240 na 11 e crédito único. Mutante: herdar do contexto antes de validar o dia. `app/docs/LEIS.md:119,155` · `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/services/fechamento.py:359–421,974–1006` · `app/ponto/motor_calculo_v2.py:2874–2946` · `x_9_diff_producao.txt:596–638`

3. **Saída de 26 h fora da carga — BLOQUEIA pela entrega do envelope.** Com DNA acima do teto diário e C9 pendente, **1.560 trabalhados e HE 0/0**, sem pausa. O fechamento busca só até 21/11 e a fatia também limita a borda a um dia. A saída de 22/11 não chega ao juiz. **Main:** mesma carga e zero nesta porta. A obra tornou obrigatório fechar esse par quando ele cabe nas 26 h. **Cura fora do motor:** alinhar carga e recorte da fatia elegível ao envelope do juiz, inclusive na leitura do espelho. RED pela porta com 26 h, 26 h + 1 s e crédito único entre competências. Mutante: restaurar `fim + 1 dia` na carga ou no filtro. `x_7_leis.txt:8` · `x_3_gabarito_e_limites_do_motor.md:63` · `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:323–324,415–417,872–880` · `app/ponto/services/espelho.py:1068–1069` · `app/ponto/turnos.py:1512–1519` · `x_9_diff_producao.txt:1364–1368`

4. **Prorrogação entre pares — BLOQUEIA se formam uma jornada sob CCT com prorrogação.** Nesse caso, **600 min noturnos de relógio** e, com limite de 420 e excedente de 180 no segundo par, **120/60 noturnos nas faixas**. Se forem jornadas distintas, ou a régua afastar a prorrogação, **420**. Fechamento com CCT é produtor. A ata e os marcos decidem se o vão de 1 h vira pausa interna ou se chegam dois pares. A figura exata com dois pares pela porta fica [nao verificado]. **Main:** já media a noite por par, com 420 nessa geometria e HE **0/0** por par com limite 420. **Cura no motor, coberta:** calcular a janela noturna da jornada e compartilhar a interseção com os trechos creditados e as faixas. RED pela fábrica e fechamento, com controle sem prorrogação. Mutante: voltar a ancorar cada janela no próprio par. `app/docs/LEIS.md:85–86` · `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:54–56` · `app/ponto/turnos.py:437–443` · `app/ponto/motor_calculo_v2.py:1183–1189,1224–1246` · `x_9_diff_producao.txt:400–433`

5. **C9 com dobra some da Gestão — BLOQUEIA se a ponta pendente chega vazia.** Com C9 pendente, são **540 trabalhados, HE 0/0 e 300 min após o marco**, sem pausa nessa ponta. Com janela de saída aplicável, a partição pode publicar os 300. Quando a janela devolve `None`, a base pode ir até a batida e a ponta sair vazia. A Gestão omite a linha sem pontas. O produtor é `lavrar_he_pendente --apply` → espelho → Gestão. Configuração exata da reprodução [nao verificado]. **Obra:** introduziu o C9 fechado e a preferência pela publicação elegível. A main não publicava esse C9 fechado. **Cura no motor, coberta:** publicar a ponta líquida a partir do marco julgado do C9, inclusive na dobra. RED no retrato e na lavra com CCT de dobra e consulta vazia confirmada. Mutante: usar a saída bruta como fim da base quando falta a janela. `app/docs/PROMPTS.md:3668` · `x_3_gabarito_e_limites_do_motor.md:51,53,56` · `app/ponto/motor_calculo_v2.py:1832–1833,2051–2053,2132–2156,3315–3329` · `app/ponto/services/espelho.py:728–739` · `app/ponto/services/he_pendente_lavrado.py:82–117` · `app/config/crons.py:1691` · `x_9_diff_producao.txt:493–521,898–905`

6. **Consulta falha vira valor gravável — BLOQUEIA.** Foto indisponível exige preservar a lavra e encaminhar ao DP com motivo, batidas e escala. Consulta confirmada vazia admite **30/0** no vetor. A falha pode nascer na consulta real de `DecisaoHE`. O fechamento consome as faixas e grava mensal e `DiaPago`. **Main:** já deixava a falha seguir para o cálculo legado de **30/0** nas mesmas bases. A obra publica o estado da consulta, mas ele não veta a escrita. **Cura fora do motor:** na passagem do fechamento, consumir o estado existente antes dos escritores e encaminhar pela Pauta DP existente. O aval cobre esse uso. RED com lavra anterior e segundo colaborador apto, falha e `{}` como controle. Mutante: tratar `None` como `{}`. `x_5_aval.txt:3` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:49,63` · `app/ponto/motor_calculo_v2.py:1687–1719,2145–2175,3430–3445` · `app/ponto/services/fechamento.py:1234–1240,1417–1439,1463–1488` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:184–205` · `x_9_diff_producao.txt:434–477,493–540`

7. **C38 no feriado — NAO PROCEDE.** Pela regra específica, herda com vão **menor que 6 h**. Em **6 h exatas**, são **240 em D e 240 em D+1**. A leitura de **480 em D** reproduz o `<= 6` da main, sob as mesmas condições de herança. O fechamento alcança o hunk novo, mas o gabarito autoriza expressamente a borda estrita no elegível. O a6 de troca confirmada continua controle de paridade. A perda de 240 em HE100 gravada [nao verificado]. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:3462` · `x_5_aval.txt:2` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2881–2916` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:122–142` · `x_9_diff_producao.txt:620–625`

8. **Trecho fechado de turno aberto perde noturno — BLOQUEIA quando o trecho é creditado.** Se `19–01` é o trecho fechado e `02` é a volta da pausa, são **360 trabalhados e 180 noturnos de relógio**. O fechamento alcança o crédito parcial com marcas e pausa julgadas. O veredito da fixture exata pela porta fica [nao verificado]. **Main:** já copiava trabalhado, mas descartava o noturno do período temporário. **Cura no motor, coberta:** publicar o noturno do trecho creditado pelo escritor existente, uma vez. RED pelo fechamento com turno ainda aberto e N180 no trecho, conferindo mensal e `DiaPago`. Mutante: copiar só trabalhado e base. `app/docs/LEIS.md:85–86,158` · `x_3_gabarito_e_limites_do_motor.md:54–55` · `app/ponto/turnos.py:636–648` · `app/ponto/motor_calculo_v2.py:1201–1211,3036–3096` · `app/ponto/services/dia_pago.py:202–212` · `x_9_diff_producao.txt:651–658`

**Causa comum.** **1 e 2** podem cair com uma cura que preserve identidade e dia da jornada julgada até o agrupamento. **4 e 8** compartilham o escritor de noturno, mas exigem correções distintas na janela e no transporte do crédito. `x_3_gabarito_e_limites_do_motor.md:52,54–56` · `app/ponto/motor_calculo_v2.py:2874–2916,3068–3104`

**Contagens em leitura para resolver dúvidas de alcance em 11/12.** A contagem mede incidência. O RED pela porta decide a entrega. `app/docs/LEIS.md:159` · `x_5_aval.txt:4`

- **1:** Quantos dias de 12x36 elegível têm duas jornadas distintas no juiz e uma única cobrança de HE/DSR no grupo por data? `app/ponto/motor_calculo_v2.py:3097–3104,3180–3199`
- **4:** Quantas jornadas elegíveis com CCT de prorrogação têm dois pares creditados e trabalho pós-05h fora do noturno publicado? `app/ponto/motor_calculo_v2.py:1183–1189,1224–1246`
- **5:** Quantos C9 pendentes em dobra têm saída após o marco, minutos creditados e nenhuma ponta na Gestão, por configuração da janela? `app/ponto/motor_calculo_v2.py:2132–2156` · `app/ponto/services/he_pendente_lavrado.py:100–117`
- **8:** Quantos turnos abertos têm trecho fechado creditado que cruza a janela noturna e sai com noturno zero na lavra? `app/ponto/motor_calculo_v2.py:3068–3096` · `app/ponto/services/dia_pago.py:202–212`

**Placar por origem do mecanismo:** **3 da obra** (1, 2, 5) e **4 já presentes na main** (3, 4, 6, 8). A fila inclui só **pausa curta**, com **10 min de indenização** pela L-031, na obra INTERVALO. `x_9_diff_producao.txt:400–477,493–540,596–676` · `app/ponto/janelas.py:9–18` · `app/docs/LEIS.md:80`

**DECISÕES**

1. Preservar identidade e dia julgados para separar jornadas do mesmo dia e impedir a perda na virada. `app/ponto/motor_calculo_v2.py:2874–2946,3097–3104`
2. Carregar e entregar à fatia elegível a saída que cabe nas 26 h. `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:415–417,878–880`
3. Publicar o noturno da jornada e dos trechos fechados creditados em turno aberto. `app/ponto/motor_calculo_v2.py:1183–1246,3068–3096`
4. Publicar a ponta líquida do C9 pendente com dobra e preservar a lavra quando a foto falhar, pela Pauta DP existente. `app/ponto/motor_calculo_v2.py:2132–2156` · `app/ponto/services/fechamento.py:1003–1008,1417–1488` · `x_7_leis.txt:1`

**ARQUIVOS** — `app/ponto/motor_calculo_v2.py:2132,2874,3068` · `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:415,878,1003` · `app/ponto/services/espelho.py:1068` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:278`

## 14/12 00:03 · sessao 96b0f797cd3b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: provar as seis correções pelas portas reais | onde: CLAUDE.md:162–167 · app/ponto/services/fechamento.py:1122 · app/folha/porta_export.py:647

1. **BLOQUEIA — falha da consulta de HE.** No C9 de 540 min com dobra concedida pela CCT da fixture, **8 h de HE100** é a lavra anterior a preservar. Consulta respondida sem autorização permite zero automático. Falha exige preservação e aviso ao DP. O POST **Recalcular** chega ao escritor do mensal e do `DiaPago`. A foto nova distingue `None`, mas o cálculo o converte em `sem_decisao` e retém a dobra. A main aplicava o corte legado de duração. Seu valor com a mesma falha fica [nao verificado]. `x_7_leis.txt:1,8` · `x_3_gabarito_e_limites_do_motor.md:49,56,63` · `x_9_diff_producao.txt:857–860` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454–489` · `app/ponto/views.py:1276` · `app/ponto/motor_calculo_v2.py:3313–3315,3403–3408` · `app/ponto/services/fechamento.py:1432–1478`

2. **BLOQUEIA — testemunha sem lastro.** Dia, base ou estado ausente no trecho elegível exige **NÃO MEDIDO**, inclusive com outro colaborador apto. O clique dispara `selo_leitores_no_mesmo_numero`, que mede e conclui. O teste novo só acusa `False` e aceita qualquer presença de lavra diária no mês. A main tinha o carimbo legado e dispensava essa prova. O vetor exato que produz `None` numa fatia elegível pela porta inteira fica [nao verificado]. A entrega obrigatória continua incompleta. **FILA — CRLF:** o registro direto aceita a linha sem terminador. Os dois chamadores de produção passam pelo serializador canônico. `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:49,53,63` · `x_9_diff_producao.txt:164–174,225` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220` · `app/folha/porta_export.py:647–656,1473–1476,1556–1559,1584–1618` · `app/folha/export.py:551–565` · `app/folha/views.py:229–230,276` · `app/folha/management/commands/regerar_txt_dominio.py:101,129`

3. **BLOQUEIA — veto da 8792.** A emissão vigente conta **1 dia** de ausência aprovada, com **0 h** de falta quando o previsto é zero. O aval BUG-8792 e a L-095 também sustentam ler o **dia decidido** da lavra. O filtro `horas_falta > 0` responde à duração e devolve **0 dias**. O DP pode aprovar a falta pela tela e o POST ou o regerador chega ao comparador novo. A main emitia o bloco e seguia ao registro. A testemunha desta fatia tem escopo de transporte e veto. `app/docs/PROMPTS.md:1241` · `app/docs/LEIS.md:115` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:63,70` · `app/ponto/views.py:2830–2875` · `app/ponto/models.py:891–901` · `app/folha/export.py:169–185,215–221,851–855` · `app/folha/porta_export.py:1521–1533` · `x_9_diff_producao.txt:225` · `x_1_laudo.md:7`

4. **BLOQUEIA — regressão do cron da Gestão.** Com a 11 aberta e elegível, uma recusa automática vigente de **30 min** acima do limite **20** deve resultar em **uma revogação com relavra**. O cron `lavrar_he_pendente --apply` toma Colaborador primeiro. A obra passou a exigir Empresa antes de Colaborador também na fatia elegível. A main aplicava essa exigência só à guarda da 09. A leitura mostra exceção e rollback do ato. A impressão de um total `0` pelo comando fica [nao verificado]. `app/docs/PROMPTS.md:1226–1228` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:63,69` · `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:167–171,190–218` · `app/ponto/portas/he.py:151–167,513,542–550` · `app/ponto/services/fechamento.py:1122–1141,2249–2258` · `x_9_diff_producao.txt:983–990`

5. **BLOQUEIA — foto da Gestão entregue ou paga.** Em aberta, duas pontas de 10 min 24 s dão **21 min** consolidados. Se a foto entregue já tinha **20**, ela deve ficar intacta. O gabarito nomeia `RetratoFolha` entre os quatro gravados, e o aval específico da Gestão também limita a relavra à competência ainda sem exportação. O cron inclui a atual sem checar entrega e testa só exportação para a anterior. `--mes 11 --ano 2026 --apply` chega ao escritor diretamente. A main já sobrescrevia a foto, com a soma arredondada por ponta. A obra muda o valor que chega a esse escritor. `x_5_aval.txt:3` · `x_7_leis.txt:4,8,12` · `x_3_gabarito_e_limites_do_motor.md:72–74` · `app/docs/PROMPTS.md:1485` · `app/ponto/management/commands/lavrar_he_pendente.py:21–38` · `app/ponto/services/he_pendente_lavrado.py:68–73,228–261,334–350` · `x_9_diff_producao.txt:425,1072`

6. **BLOQUEIA — aprovação individual com objeto antigo.** Devem ficar **2 h** no mensal. O modelo recusa o `save()` se a linha já estiver aprovada. O produtor possível é o POST individual carregar **1,25 h**, o recálculo gravar **2 h** e `regerar_txt_dominio --aplicar` entregar com o mensal ainda aberto. O POST então salva o objeto antigo inteiro. A main já tinha o mesmo escritor. A corrida executada em banco fica [nao verificado]. `x_5_aval.txt:3` · `x_7_leis.txt:1,8` · `x_3_gabarito_e_limites_do_motor.md:69–74` · `app/ponto/urls.py:33` · `app/ponto/views.py:1494–1504,1539` · `app/ponto/models.py:496–507` · `app/ponto/services/fechamento.py:1650–1656` · `app/folha/export.py:799–835` · `app/folha/management/commands/regerar_txt_dominio.py:123–136`

**Causa comum e placar.** Nenhuma cura única fecha dois achados. Os itens 1 e 2 podem compartilhar o sinal de consulta sem resposta. Ainda precisam de proteção no escritor e de prova de cobertura no portão. Classificação pela origem do defeito: **4 da obra (1–4), 2 da main (5–6)**. No 1, o delta demonstrável é o tratamento pela nova passagem C9. No 5, o salto para 21 min é novo e a escrita sem veto é legada. A fila conta só o subitem CRLF desta triagem. `CLAUDE.md:162–167` · `x_9_diff_producao.txt:164,225,425,857,983,1072` · `app/ponto/services/fechamento.py:1650–1656`

**Contagens em produção.** Nenhuma contagem é condição para decidir o pouso. Para dimensionar os dois caminhos legados, em leitura: [nao verificado]

- **5.** Quantas empresas-competências 11/12 entregues ou pagas ainda entram no universo padrão do cron e têm foto da Gestão? `app/ponto/services/he_pendente_lavrado.py:317–350` · `app/ponto/services/fechamento.py:1875–1898`
- **6.** Quantos mensais 11/12 entregues ou pagos seguem abertos, e quantos divergem do `DiaPago` ou do TXT vigente? A contagem mede exposição. A corrida fica [nao verificado]. `app/ponto/models.py:496–507` · `app/ponto/services/fechamento.py:1875–1898` · `app/folha/export.py:743`

### DECISÕES

1. Antes da primeira escrita, usar o `None` já publicado para conservar mensal e diária, avisar o DP pela Pauta existente e seguir o lote. **RED:** POST com falha na consulta, mantém 8 h e emite um aviso. **Mutante:** tratar `None` como `{}`. `app/ponto/services/fechamento.py:431–452,1001–1007` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:192–203`
2. Atestar dia, base e estado da publicação elegível. **RED:** ausência com outro apto veta POST, registro e `NOVO`, inclusive na recusa tardia. Zero confirmado passa. **Mutante:** aceitar lista ausente ou não vazia. `app/folha/porta_export.py:647–656,1552–1559` · `app/folha/views.py:271–285` · `app/folha/management/commands/regerar_txt_dominio.py:109–133`
3. Retirar a comparação financeira do veto desta fatia. **RED:** gerar TXT com HE medida e 8792 de um dia com zero horas. **Mutante:** reconstruir 8792 por `horas_falta > 0`. `x_7_leis.txt:1` · `app/folha/porta_export.py:1521–1559`
4. Tomar Empresa antes de Colaborador na revogação elegível. **RED:** `lavrar_he_pendente --apply` com 30/20 confirma uma revogação e a relavra. **Mutante:** reservar a precedência à guarda da 09. `app/ponto/portas/he.py:151–167,513–550`
5. Aplicar o veto de entrega ou pagamento antes da revisão e da publicação da Gestão, sob a trava de Empresa. **RED:** comando mantém a foto de 20 min; aberta publica 21. **Mutante:** vetar só exportada ou vetar só na seleção padrão do cron. `app/ponto/services/he_pendente_lavrado.py:190–261,334–350`
6. Serializar a aprovação individual com a entrega, reler a linha e limitar a escrita aos campos de aprovação. **RED:** intercalar POST, recálculo e entrega, com mensal, diária e TXT em 2 h ao final. **Mutante:** reintroduzir o `save()` inteiro. `app/ponto/views.py:1494–1504,1539` · `app/ponto/services/fechamento.py:1650–1656`

### ARQUIVOS

`app/ponto/services/fechamento.py:1001,1650` · `app/ponto/views.py:1494` · `app/ponto/portas/he.py:151` · `app/ponto/services/he_pendente_lavrado.py:190` · `app/folha/porta_export.py:647,1460` · `app/folha/management/commands/regerar_txt_dominio.py:109`

As seis curas ficam fora de `motor_calculo_v2.py`. No item 1, o motor já publica a distinção necessária. O aval cobre o transporte da foto elegível pelo carregador nos pontos nomeados pelo gabarito. A cura proposta usa essa publicação no fechamento. `app/ponto/motor_calculo_v2.py:1690–1718,2145` · `x_3_gabarito_e_limites_do_motor.md:43–49,63` · `x_5_aval.txt:2–3`

_3249 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
