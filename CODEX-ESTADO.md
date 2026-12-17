# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 18:22** · publicado em **17/12/2026 18:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 17/12 18:08 · sessao 12408333d26f · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: achado | proximo: aplicar m03, m04 e m05 separadamente | onde: app/folha/retrato_folha.py:987

Os três diffs passaram em `git apply --check` na cópia local. Confirmei as falhas abaixo com as mutações só em memória. Os quatro blobs conferem com `x_0_delta.txt`. A identidade do commit completo fica [nao verificado]. `app/folha/portas_retencao.py:289`, `app/folha/retrato_folha.py:1132`, `app/colaboradores/views.py:1076`, `app/folha/tests/test_bo_deise_destrava.py:357`, `app/chamados/tests/e4_catracas.py:8`

### c6_m03

Reexibe o botão e a orientação de plano de folgas para uma data trancada depois da lavra, quando a competência ainda não foi entregue. `app/folha/portas_retencao.py:289`, `app/folha/retrato_folha.py:1058`

```diff
diff --git a/app/folha/portas_retencao.py b/app/folha/portas_retencao.py
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -289,9 +289,7 @@
         entregue = competencia_entregue(colab.empresa_id, *competencia)
     trancadas = {dia for dia in candidatas_a_resposta if carga.dia_trancado(colab, dia)}
     for dia, plano in planos.items():
-        if dia in trancadas:
-            resultados[dia] = ((), 'competencia_trancada', False)
-        elif entregue:
+        if entregue:
             resultados[dia] = ((), 'competencia_entregue', False)
         elif pode_abrir(plano['tela']):
             resultados[dia] = ((plano,), 'com_botao', False)
```

Caíram `test_trancada_depois_da_lavra_perde_o_botao_e_a_orientacao` e `test_trancada_depois_da_lavra_com_colaborador_isento`, ambos ao encontrar o botão na lista que deveria estar vazia. `app/folha/tests/test_bo_deise_destrava.py:350`, `app/folha/tests/test_bo_deise_destrava.py:357`, `app/folha/tests/test_bo_deise_destrava.py:364`

### c6_m04

Omite de “O que destrava” os rótulos que vêm dos botões autorizados quando o resumo usa as orientações de folga, tanto na gaveta quanto na leitura sem `dias_vigentes`. `app/folha/retrato_folha.py:1132`, `app/folha/retrato_folha.py:1138`

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1132,15 +1132,10 @@
     if dias_vigentes is not None and any('orientacoes' in dia for dia in dias_vigentes.values()):
         rotulos = [rotulo for dia in dias_vigentes.values() for rotulo in dia.get('orientacoes', ())]
-        rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
-                       if not (porta['tela'] == 'plano_folgas'
-                               and 'orientacoes' in dias_vigentes.get(porta.get('data'), {})))
         _destrava = ' · '.join(dict.fromkeys(rotulos))
     elif dias_vigentes is None and (folgas := folgas_do_mes_gravadas(linha)):
         rotulos = [DEFINIR_FOLGA_DO_MES]
-        rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
-                       if not (porta['tela'] == 'plano_folgas' and porta.get('data') in folgas))
         if datas_de_resposta_gravadas(linha):
             rotulos.append(DESTRAVA['colab'])
         _destrava = ' · '.join(dict.fromkeys(rotulos))
     elif portas_visiveis is not None:
         _destrava = texto_das_portas(portas_visiveis)
```

Caíram `test_linha_mista_mantem_resposta_na_data_devida_quando_admin_pode_validar` e `test_so_o_dia_aberto_oferece_acao_quando_o_outro_tranca` pela ausência de `Validar no fio` no resumo. `app/folha/tests/test_bo_deise_destrava.py:289`, `app/folha/tests/test_bo_deise_destrava.py:406`

### c6_m05

Repete rótulos iguais em “O que destrava” ao remover a deduplicação dos dois ramos que montam o resumo de folga. `app/folha/retrato_folha.py:1137`, `app/folha/retrato_folha.py:1144`

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1134,14 +1134,14 @@
         rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
                        if not (porta['tela'] == 'plano_folgas'
                                and 'orientacoes' in dias_vigentes.get(porta.get('data'), {})))
-        _destrava = ' · '.join(dict.fromkeys(rotulos))
+        _destrava = ' · '.join(rotulos)
     elif dias_vigentes is None and (folgas := folgas_do_mes_gravadas(linha)):
         rotulos = [DEFINIR_FOLGA_DO_MES]
         rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
                        if not (porta['tela'] == 'plano_folgas' and porta.get('data') in folgas))
         if datas_de_resposta_gravadas(linha):
             rotulos.append(DESTRAVA['colab'])
-        _destrava = ' · '.join(dict.fromkeys(rotulos))
+        _destrava = ' · '.join(rotulos)
     elif portas_visiveis is not None:
         _destrava = texto_das_portas(portas_visiveis)
         fio = FIO_DO_CARTORIO.get(fio_da_linha(linha))
```

Caiu `test_linha_mista_mantem_resposta_na_data_devida_quando_admin_pode_validar`. As duas portas produzem duas ocorrências de `Validar no fio` no resumo, cuja asserção espera uma. `app/folha/tests/test_bo_deise_destrava.py:287`, `app/folha/tests/test_bo_deise_destrava.py:289`

### c6_m07

Deixa passar `Sem porta` ou `Sem leitura` para uma data de folga quando a marca já consta da foto gravada. `app/folha/retrato_folha.py:987`, `app/templates/folha/_retrato_o_que_fazer.html:47`

O retorno que o anexo queria introduzir já é o da cópia, então o mesmo m07 produz um diff vazio. Ao inserir cada marca só na foto em memória, confirmei que a gaveta a recebe em `retrato_linha` e que a data mantém um único estado vigente, `com_botao`. `app/folha/retrato_folha.py:989`, `app/folha/retrato_folha.py:1043`, `app/folha/retrato_folha.py:1055`, `app/colaboradores/views.py:1088`

`test_fio_nada_com_folga_tem_um_estado_na_gaveta_e_na_sonda` passou na cópia. A lavra atual já exclui a marca quando grava `folga_do_mes`, e o teste usa essa foto recém-lavrada. Inserir `FOLGA` em `dias_sem_porta` antes de abrir a gaveta faria a asserção da linha 417 cair na própria base. `app/folha/fora_da_folha.py:265`, `app/folha/tests/test_bo_deise_destrava.py:409`, `app/folha/tests/test_bo_deise_destrava.py:417`

## 17/12 18:07 · sessao 804c0596cb81 · TETO-VIRA-AVISO-1712-1805 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval com C9 explícito e decidir a proteção da comp 11 antes do pouso | onde: app/docs/PROMPTS.md:2852, app/ponto/services/fechamento.py:39, app/ponto/services/fechamento.py:2195

### 1. Leis e cortes

| Regra | Veredito |
|---|---|
| **L-084** | **Segue igual.** Duas pontas a mais de 3 h dos marcos caracterizam cadastro que não descreve o dia. Uma ponta distante, sozinha, segue pela régua normal. O fecho atual devolve ao envelope de 26 h o caso das duas pontas. `app/docs/LEIS.md:118`, `app/ponto/turnos.py:1441` |
| **L-092** | **Segue como emendada pela L-113.** A 09 exportada tem guarda no escritor mensal. Fora da guarda, o caminho genérico recalcula e publica a mudança ao DP. O veto de x_1 à escrita da 11 é condição desta fatia e precisa de proteção efetiva antes do pouso. `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`, `x_1_aval.txt:1` |
| **L-099** | **Segue igual.** A lista de impacto ao DP cumpre a prestação de contas de quem muda e quanto. Separadamente, o juiz existente dá o dono. Só ESTRUTURA vira cura. CADASTRO e BATIDA vão à lista do admin. `app/docs/LEIS.md:124`, `app/docs/LEIS.md:159`, `app/ponto/services/teto_na_lista.py:18` |
| **L-115** | **Segue igual.** Depois de pausa fechada, a última marca assume a saída pela posição, inclusive se gravada como `E`. A última `E` solta continua sujeita à regra anterior. O pós-passe posicional ainda lê o teto do dia e precisa entrar na verificação da cura. `app/docs/LEIS.md:158`, `app/ponto/turnos.py:1052`, `app/ponto/turnos.py:1071` |
| **O316 (3)** | **Substituído quanto ao veto por duração prevista + 4 h.** O316 mandava deixar aberto o par de 17 h acima desse teto. A V6 manda que o excesso de um **par válido** vire C9 e conserva o corte de 26 h. Os demais itens da O316 seguem. `app/docs/BACKLOG.md:1798`, `app/docs/PROMPTS.md:1259`, `app/docs/PROMPTS.md:2852` |
| **R1-H-PORTAO-DE-26H** | **Substituído quanto ao teto do dia no fecho.** Foi o `!` que pôs `previsto + 4 h` no fecho em fluxo. A V6 retira esse veto e conserva o envelope de 26 h. O `!` de outubro tinha condições próprias para a comp 10. `app/docs/PROMPTS.md:1484`, `app/docs/BACKLOG.md:1941`, `app/docs/PROMPTS.md:2852` |
| **COL129-TETO-x-PORTAO-26H (c)** | **Substituído quanto a separar o par para listá-lo.** Ficam o leitor existente, o dono pelo juiz e a proteção da 09. O contador histórico foi corrigido de 30 para 33, com col155 como CADASTRO. O total da nova leitura fica [nao verificado]. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:1609`, `app/docs/PROMPTS.md:2852` |
| **Zona inviolável** | **Segue igual.** Editar `motor_calculo_v2.py` exige `!` explícito. Tocar o gravado exportado e ampliar a regra além do pedido também exigem `!`. A fatia é mão única. `CLAUDE.md:118`, `CLAUDE.md:159`, `CLAUDE.md:189`, `x_1_aval.txt:1` |

### 2. O que x_2 autoriza e o que x_1 herda

**Sim, quanto à regra.** A V6 reúne antecipação e prorrogação na mesma jornada, deixa a apuração classificar a HE, manda publicar o excesso no C9 de `teto_na_lista` e mantém as 26 h. Também fixa os separadores Base 3 h, Partido 0 e Plantão 8 h, pausa da ata sem teto, nenhuma porta nova, interjornada só registrada, batida preservada e vedação a pagar duas vezes a noite creditada no dia seguinte. A V6 substitui integralmente a V5. `app/docs/PROMPTS.md:2852`

A entrada em `~/dados_fernando/`, os 29 casos mais negativos, o antes/depois na sombra e a ordem atrás do NOTURNO eram entregas da PAR. A candidata e suas fatias encerraram sem pouso. x_1 retoma a regra do teto para esta fatia, com seus próprios REDs e medida de impacto. Os `!` da candidata e a implementação de HE por jornada ficaram fora desse aval. `app/docs/PROMPTS.md:2852`, `app/docs/PROMPTS.md:3675`, `app/docs/CORTES.md:691`, `app/docs/CORTES.md:692`, `app/docs/BACKLOG.md:2537`, `x_1_aval.txt:1`

**Correção literal:** “No juiz existente, `previsto + 4 h` deixa de impedir o fecho de par válido e vira sinal no C9, lido por `teto_na_lista`. Mantêm-se o corte de 26 h e os separadores de pausa por classe.” Hoje o C9 exige entrada aberta e saída órfã. Fechar o par sem mudar esse contrato faz o caso sumir da lista. O fecho principal e os dois pós-passes leem o teto. A atribuição da véspera e a absorção têm usos próprios que precisam de controle. `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:237`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1356`, `app/ponto/turnos.py:1453`, `app/ponto/services/teto_na_lista.py:68`

### 3. O motor pode calcular outro valor com o mesmo código

**Sim.** O motor chama o pareador, converte a saída órfã em anomalia e o par fechado em período. A ata só substitui a geometria quando sustenta o período. Fechar a jornada muda a entrada do cálculo e pode mudar trabalhado, noturno e HE. O aval cobre essa mudança de insumo em `turnos.py`, com prova e impacto antes do pouso. Se o resultado exigido depender de alterar o motor, aí cabe `PAREI !` com a linha e o efeito. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/motor_calculo_v2.py:578`, `app/ponto/motor_calculo_v2.py:678`, `app/ponto/adaptador_motor.py:62`, `app/ponto/services/fechamento.py:1386`, `CLAUDE.md:189`, `x_1_aval.txt:1`

### 4. Como o par novo pode alcançar a 11 ou a 09

| Caminho | Guarda viva |
|---|---|
| **Batida ou outro evento que chama o mensal** | Registro, correção ou exclusão de batida podem levar os dias afetados ao recálculo após o commit. Decisão de HE também chama o mensal. A **09/2026** barra `FechamentoMensal` e `DiaPago` nas empresas que exportaram. A **11/2026** fica fora da guarda e pode ser regravada. Se os valores mudarem, o serviço publica Pauta DP. `app/ponto/registro_batida.py:254`, `app/ponto/registro_batida.py:431`, `app/ponto/portas/he.py:249`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:1522`, `app/ponto/services/fechamento.py:2195` |
| **Cron do cartório, versão da ata e fato novo** | O cron varre células passadas. Impressão igual normalmente conserva a ata. Nova versão entra no hash pelo horizonte da competência, sem consultar a entrega. Batida, ausência, justificativa, DNA ou marco vencido podem abrir caminho para novo julgamento. Há proteção específica para `batida_sem_par` em entregue, inclusive com `--forcar`, e para sobras no lote normal sem fato novo. Se ata ou veredito mudar por um ramo permitido, a porta agenda o mensal. A guarda da 09 protege o mensal, sem congelar toda ata. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:60`, `app/ponto/services/cartorio.py:284`, `app/ponto/services/cartorio.py:383`, `app/ponto/services/cartorio.py:528`, `app/ponto/services/cartorio.py:1651`, `app/ponto/portas/celula.py:1485`, `app/ponto/portas/celula.py:1531` |
| **Regeneração, fila e relavra manual** | A regeneração comum tem proteção própria de entrega. O pedido financeiro no outbox, o botão Recalcular e o comando com `--apply` chegam ao escritor mensal, portanto vale a mesma diferença 09/11. A E4B tem veto específico de entregue. A REGEN em exportada é ato próprio, com autor e motivo, fora do aval desta fatia. `app/ponto/portas/celula.py:246`, `app/config/crons.py:429`, `app/chamados/reconciliador.py:1650`, `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/services/fechamento.py:2232`, `app/ponto/portas/regen_exportada.py:207` |
| **Cron e relavra dos retratos** | O cron de HE pega a atual e a anterior se ainda não entregue. `--mes/--ano` explícitos passam fora dessa seleção. Revogar recusa do sistema pode regravar o retrato individual após lavra efetiva do mensal. A recusa automática de ponta pequena por evento tem guarda de entregue. C9 e o retrato da folha têm seleções próprias e podem atualizar suas fotos quando a competência entra no alcance. `app/ponto/services/he_pendente_lavrado.py:285`, `app/ponto/services/he_pendente_lavrado.py:328`, `app/ponto/management/commands/lavrar_he_pendente.py:34`, `app/ponto/portas/he.py:549`, `app/ponto/services/ponta_pequena.py:58`, `app/ponto/services/teto_na_lista.py:31`, `app/folha/retrato_folha.py:1381` |

**Lacuna de pouso da 11.** O aval pede proteção inclusive por evento, e a cópia mostra um caminho que grava. Duas opções para o chat: **A)** aplicar a geometria nova a partir da comp 12 e medir 09/11 em leitura, com lista ao DP. **B)** liberar a leitura nova da 11 depois de autorizar proteção explícita, nas portas existentes, para o mensal e para as projeções cobertas pelo veto. Mudar só a versão da ata ou só a guarda do mensal não cobre ambos. `app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:528`, `app/ponto/portas/celula.py:1531`, `app/ponto/services/fechamento.py:39`, `x_1_aval.txt:1`

### 5. Aviso existente e destino da HE

Já existe **aviso de turno longo** no C7. O realizado de um par fechado pode marcar `longo`, e o termômetro o leva a Cadastro x Realidade como suspeita. Isso não comanda a HE. O **C9 de par fechado** pedido pela V6 ainda não existe nessa leitura. O corte posterior também manda que, em feriado, o excesso C9 vá à Gestão como sinal de conferência, com zero HE automática pelo sinal. `app/ponto/turnos.py:750`, `app/escala/regua_defesa.py:340`, `app/escala/management/commands/termometro_regua.py:72`, `app/ponto/services/teto_na_lista.py:68`, `app/docs/PROMPTS.md:3619`

**Se só fechar o par**, a sobra das pontas vai para **HE fora da janela** quando a janela vigente a alcançar, após piso e extra declarada. A saída depende também da configuração da empresa. Se a grade continuar com a entrada `missing`, o espelho consegue publicar a ponta pelo relato do motor quando passou do teto de HE e o marco confere. A Gestão lê o retrato lavrado. Quando a janela não se aplica ou o dia já está autorizado, o par segue pelas regras existentes de excedente e dobra, que podem alimentar rubricas. O simples fecho não garante zero HE automática. `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1875`, `app/ponto/motor_calculo_v2.py:1927`, `app/ponto/motor_calculo_v2.py:3146`, `app/ponto/motor_calculo_v2.py:3564`, `app/ponto/services/espelho.py:741`, `app/ponto/janela_he.py:373`, `app/ponto/views.py:941`

**Lacuna de classificação.** O RED antigo do col879 identifica a `E` errada e espera dia aberto. Para casos ambíguos que o juiz atual não resolver, as duas opções são **A)** fechar pela geometria e mandar a divergência ao admin, com efeito imediato no cálculo, ou **B)** manter a borda aberta e pedir confirmação pela porta existente. O col451 já tem destino na lista do admin pelo aval fornecido. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:156`, `x_4_hj026.txt:1`

**Limite da prova.** Os 2.404 min dos dez domingos são antecipação bruta de dois colaboradores no raspado. Os 9 colabs e as contagens 13/13/5 do aval têm alcance diferente. Cadastro efetivo de HE, decisões por dia, delta por rubrica, publicação em produção e REDs verdes ficam [nao verificado]. Na cópia, `RELATO.md:3` trata de outra obra e a linha da obra-mãe está em `BACKLOG.md:2537`. `x_1_aval.txt:1`, `x_4_hj026.txt:1`, `x_5_sitio.md`, `app/docs/RELATO.md:3`, `app/docs/BACKLOG.md:2537`

## 17/12 18:03 · sessao d3785584e8be · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/core/regua_cct.py:313

O diff na cópia entrega o cadastro de carga semanal e o leitor em `regua_para`. A vigência inclui as duas pontas, e a exceção do posto do vínculo do dia prevalece sobre a regra geral. Em dia descoberto, os dois valores numéricos retornam `None` e `carga_fonte` informa que falta cadastro. A migration semeia 2.640 min e 1 repouso até 15/12/2026, 2.520 min e 2 repousos de 16/12/2026 a 15/12/2027, e 2.400 min e 2 repousos a partir de 16/12/2027. Usei `date.min` para representar a primeira fase, cujo início o brief deixou em aberto. `app/core/regua_cct.py:299,313,356` · `app/core/migrations/0018_carga_semanal.py:13,20,30`

A tela de Configurações usa o aviso **sem efeito no calculo (declarado, ainda nao consumido)**. O encerramento encurta a vigência e preserva a leitura dos dias anteriores. A desativação retira a linha de toda a sua vigência. A substituição é um novo cadastro. Cada gravação da porta tem autoria, motivo e trilha na mesma transação, com trava por alcance e exclusão de sobreposição no PostgreSQL. `app/core/views_config.py:471,482` · `app/core/configuracao_efeito.py:260` · `app/core/services/carga_semanal.py:35,53,64,99` · `app/core/models.py:219,227`

### Censo

| Campos | Escritores | Leitores |
|---|---|---|
| `inicio`, `fim`, `posto`, `ativo` | A migration semeia as fases gerais. `cadastrar` cria a linha e `corrigir` altera `fim` ou `ativo`. | `regua_para` seleciona a vigência. A tela exibe os registros. `app/core/migrations/0018_carga_semanal.py:20` · `app/core/services/carga_semanal.py:64,99` · `app/core/regua_cct.py:299` · `app/templates/core/config/carga_semanal.html:21` |
| `minutos_semana`, `repousos_semana`, `fonte` | Migration e `cadastrar`. | `regua_para` publica `carga_semanal_min`, `repousos_semana` e `carga_fonte`. A tela e a trilha leem os valores registrados. `app/core/migrations/0018_carga_semanal.py:20` · `app/core/services/carga_semanal.py:43,64` · `app/core/regua_cct.py:309,356` · `app/templates/core/config/carga_semanal.html:24` |
| `motivo`, `criado_em`, `criado_por` | A porta grava motivo e autor. O ORM gera o instante. A semente registra fonte e motivo com autor vazio. | Tela e trilha. `app/core/services/carga_semanal.py:43,53,64` · `app/core/models.py:202` · `app/core/migrations/0018_carga_semanal.py:20` · `app/templates/core/config/carga_semanal.html:27` |

`get_motor_cct` continua consumindo os quatro parâmetros declarados, e `folha/export.py` lê a cláusula de dobra. O teste de controle cobre as demais chaves da régua e a impressão do motor. `app/core/regua_cct.py:86,422,484` · `app/folha/export.py:380` · `app/core/tests/test_carga_semanal.py:120`

### RED-CERTO

Antes da alteração, a sonda sem banco falhou em 15/12/2026 porque faltavam carga e repousos no retorno. Na entrega, sondas com dados sintéticos em memória exercitaram os cinco mutantes do leitor e os dois desvios na porta de escrita. Os oito casos de `test_contract_parametro_nao_mente` passaram com `unittest.TestCase` no lugar de `SimpleTestCase`. Os sete blocos abaixo passaram em `git apply --check`. A suíte Django, a execução da migration, a exclusão no PostgreSQL e a certificação pelo Code e pelo opus seguem **[nao verificado]**. `app/core/tests/test_carga_semanal.py:68,138,148,175` · `app/core/tests/test_contract_parametro_nao_mente.py:98`

**Fim exclusivo.** O caso de 15/12/2026 e 15/12/2027 perde a última data de cada fase. `app/core/tests/test_carga_semanal.py:68`

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -306,3 +306,3 @@
     linha = (CargaSemanal.objects.filter(alcances, ativo=True, inicio__lte=competencia)
-             .filter(Q(fim__isnull=True) | Q(fim__gte=competencia))
+             .filter(Q(fim__isnull=True) | Q(fim__gt=competencia))
              .order_by(F('posto_id').asc(nulls_last=True))
```

**Início exclusivo.** O caso das duas viradas perde o primeiro dia das fases de 42 h e 40 h. `app/core/tests/test_carga_semanal.py:72`

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -305,3 +305,3 @@
         alcances |= Q(posto_id=posto_id)
-    linha = (CargaSemanal.objects.filter(alcances, ativo=True, inicio__lte=competencia)
+    linha = (CargaSemanal.objects.filter(alcances, ativo=True, inicio__lt=competencia)
              .filter(Q(fim__isnull=True) | Q(fim__gte=competencia))
```

**Regra geral vence a exceção.** O posto documentado recebe 2.520 min em vez dos 2.640 min cadastrados. `app/core/tests/test_carga_semanal.py:76`

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -307,3 +307,3 @@
              .filter(Q(fim__isnull=True) | Q(fim__gte=competencia))
-             .order_by(F('posto_id').asc(nulls_last=True))
+             .order_by(F('posto_id').asc(nulls_first=True))
              .values_list('minutos_semana', 'repousos_semana', 'fonte').first())
```

**Posto de hoje.** A leitura histórica passa a usar o título da lotação atual, inclusive no dia sem vínculo. `app/core/tests/test_carga_semanal.py:83`

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -355,3 +355,3 @@
         tipo_ciclo = getattr(getattr(ec, 'tipo_escala', None), 'tipo_ciclo', None)
-    minutos, repousos, fonte = _carga_na_data(competencia, getattr(ec, 'posto_id', None))
+    minutos, repousos, fonte = _carga_na_data(competencia, getattr(colaborador, 'posto_id', None))
     return {
```

**Sobreposição aceita.** Remove a recusa da porta e desloca as duas exclusões para linhas inativas. Com o esquema criado a partir da migration mutada, os testes da porta e da inserção direta esperam recusas que deixam de ocorrer. `app/core/tests/test_carga_semanal.py:138,148`

```diff
--- a/app/core/services/carga_semanal.py
+++ b/app/core/services/carga_semanal.py
@@ -90,4 +90,2 @@
         sobrepostas = sobrepostas.filter(inicio__lte=linha.fim)
-    if sobrepostas.exists():
-        raise CadastroInvalido('Há sobreposição de vigências ativas no mesmo alcance.')
     linha.save()
--- a/app/core/models.py
+++ b/app/core/models.py
@@ -223,3 +223,3 @@
                 ],
-                condition=models.Q(ativo=True, posto__isnull=True),
+                condition=models.Q(ativo=False, posto__isnull=True),
             ),
@@ -236,3 +236,3 @@
                 ],
-                condition=models.Q(ativo=True, posto__isnull=False),
+                condition=models.Q(ativo=False, posto__isnull=False),
             ),
--- a/app/core/migrations/0018_carga_semanal.py
+++ b/app/core/migrations/0018_carga_semanal.py
@@ -74,3 +74,3 @@
                         ],
-                        condition=models.Q(ativo=True, posto__isnull=True),
+                        condition=models.Q(ativo=False, posto__isnull=True),
                     ),
@@ -86,3 +86,3 @@
                         ],
-                        condition=models.Q(ativo=True, posto__isnull=False),
+                        condition=models.Q(ativo=False, posto__isnull=False),
                     ),
```

**Padrão de 2.640 min na lacuna.** O dia descoberto ganha carga e repouso sem linha vigente. `app/core/tests/test_carga_semanal.py:92`

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -309,2 +309,2 @@
              .values_list('minutos_semana', 'repousos_semana', 'fonte').first())
-    return linha if linha is not None else (None, None, 'falta cadastro de carga semanal')
+    return linha if linha is not None else (2640, 1, 'falta cadastro de carga semanal')
```

**Criação sem trilha.** A linha é gravada e o teste não encontra o evento com autor, motivo e retrato. `app/core/tests/test_carga_semanal.py:175,203`

```diff
--- a/app/core/services/carga_semanal.py
+++ b/app/core/services/carga_semanal.py
@@ -93,3 +93,2 @@
     linha.save()
-    _trilha('carga_semanal_criar', linha, None, quem, motivo)
     return linha
```

Os demais casos falham ao restringir a regra geral a um regime, alterar a impressão da régua, recusar dias consecutivos, remover as guardas de motivo, fonte, usuário ou permissão, retirar a deduplicação, sobrescrever os dados da criação, permitir gravação após falha de auditoria, descartar o formulário recusado ou duplicar e reverter a semente fora do seu alcance. A execução desses casos no Django está **[nao verificado]**. `app/core/tests/test_carga_semanal.py:105,120,161,166,175,186,203,209,222,236,246`

LEI-AKITA: origem=app/core/services/carga_semanal.py:64, testemunha=app/core/regua_cct.py:313, RED=app/core/tests/test_carga_semanal.py:68, quem-mais-le=app/core/regua_cct.py:454 e app/folha/export.py:380, juizes novos=0, padrao=Single Writer Principle (`app/docs/GLOSSARIO.md:12`)

## 17/12 18:03 · sessao 192f5e52b6ad · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: app/colaboradores/views.py:1076

O diff está na cópia de trabalho. A gaveta usa a mesma leitura para o botão, o detalhe e o resumo. A tranca da carga vale também para a pessoa isenta. Com folga na foto, a entrega é consultada uma vez pela competência da gaveta. Em dia aberto, a folga e a resposta devida aparecem juntas. Chamadas sem estados vigentes continuam lendo a foto. `app/colaboradores/views.py:1076` `app/folha/portas_retencao.py:264` `app/folha/retrato_folha.py:1058` `app/folha/retrato_folha.py:1132`

Os cinco cenários deram RED na base. Com a cura, passaram 124 testes de BO e OS6, incluindo o controle de folga sozinha. Quatro casos de JavaScript e renderização Django ficaram [nao verificado]. Os três testes do selo L-129 passaram com `unittest.TestCase` em memória. A execução do selo com Django e o comportamento em produção ficam [nao verificado]. `app/folha/tests/test_bo_deise_destrava.py:241` `app/folha/tests/test_bo_deise_destrava.py:357` `app/folha/tests/test_os6_botao_do_dia_c6.py:263` `app/folha/tests/test_os6_botao_do_dia_c6.py:346` `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78`

### Mutantes

**1. Resumo volta à foto.** Reintroduz “Definir a folga” no dia trancado e acrescenta a orientação do dia trancado ao caso misto. `app/folha/tests/test_bo_deise_destrava.py:357` `app/folha/tests/test_bo_deise_destrava.py:394`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -1077,6 +1077,5 @@
                 retrato_linha, colab=colab, agora=hoje, usuario=request.user, competencia=(_mes, _ano),
                 pode_abrir=lambda tela: _pode_abrir_porta_do_retrato(request.user, tela))
-            retrato_fazer = o_que_fazer(retrato_linha, hoje=hoje.date(), portas_visiveis=retrato_portas,
-                                       dias_vigentes=retrato_dias)
+            retrato_fazer = o_que_fazer(retrato_linha, hoje=hoje.date(), portas_visiveis=retrato_portas)
             retrato_legenda = legenda_dos_leds()
             retrato_competencia = '%02d/%s' % (_mes, _ano)
```

**2. Isenção mascara a tranca.** O botão reaparece quando a pessoa se torna isenta depois da foto. `app/folha/tests/test_bo_deise_destrava.py:364`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -288,5 +288,6 @@
 
         entregue = competencia_entregue(colab.empresa_id, *competencia)
-    trancadas = {dia for dia in candidatas_a_resposta if carga.dia_trancado(colab, dia)}
+    trancadas = {dia for dia in candidatas_a_resposta
+                 if (tarefas[dia] or {}).get('razao') == 'competencia_trancada'}
     for dia, plano in planos.items():
         if dia in trancadas:
```

**3. Entrega posterior perde efeito.** O botão reaparece após a entrega sem tranca. `app/folha/tests/test_bo_deise_destrava.py:371`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -292,6 +292,4 @@
         if dia in trancadas:
             resultados[dia] = ((), 'competencia_trancada', False)
-        elif entregue:
-            resultados[dia] = ((), 'competencia_entregue', False)
         elif pode_abrir(plano['tela']):
             resultados[dia] = ((plano,), 'com_botao', False)
```

**4. Folga exclui a resposta da data.** Falha na conferência do rótulo do dia. `app/folha/tests/test_bo_deise_destrava.py:390`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1073,5 +1073,5 @@
             from folha.fora_da_folha import DESTRAVA
 
-            for data in sorted(respostas):
+            for data in sorted(respostas - folgas.keys()):
                 dia = dias.setdefault(data, estado_da_data(data, 'sem_acao_exigivel'))
                 dia['rotulo'] = ' · '.join(filter(None, (dia['rotulo'], DESTRAVA['colab'])))
```

**5. Resumo omite a resposta.** O rótulo do dia passa e a conferência do resumo falha. `app/folha/tests/test_bo_deise_destrava.py:392`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1131,5 +1131,6 @@
         raise ValueError('o_que_fazer: `hoje` vem da borda do ato (C4)')
     if dias_vigentes is not None and any('orientacoes' in dia for dia in dias_vigentes.values()):
-        rotulos = [rotulo for dia in dias_vigentes.values() for rotulo in dia.get('orientacoes', ())]
+        rotulos = [rotulo for dia in dias_vigentes.values() for rotulo in dia.get('orientacoes', ())
+                   if rotulo != DESTRAVA['colab']]
         rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
                        if not (porta['tela'] == 'plano_folgas'
```

## 17/12 18:02 · sessao d06e195899fa · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | proximo: usar o juiz em todos os dias da fatia e fazer a falha de carga da borda subir | onde: app/ponto/services/fechamento.py:237

## 1. Alcance pela porta de produção

**A sobreposição é alcançável pelo código.** `corrigir_escala_retroativa`, no ramo de novo trecho com aplicação autorizada, cria um vínculo inativo com fim declarado ao lado do original. O ramo valida a ordem das datas do novo vínculo e deixa a vigência do original em pé. Com inícios distintos e um dia em comum, ambos contam como vigentes naquele dia. A regeneração posterior tem piso próprio, então a criação do trecho também pode deixar intacta uma célula anterior a esse piso. Ocorrência e quantidade na frota [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:223`, `app/colaboradores/services/vinculo.py:972`, `app/escala/alimentacao.py:213`

- **Banco e validação.** A unicidade é por `(colaborador, data_inicio)`. O `CHECK NOT VALID` rejeita novas escritas com `fim < início` na própria linha. A exclusão por intervalo e a unicidade de vínculo ativo aparecem como propostas no código. `vigencias_sobrepostas` é um censo de vínculos ativos. Constraints instaladas no banco de produção [nao verificado]. `app/escala/models.py:1143`, `app/escala/models.py:1158`, `app/escala/models.py:1176`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:43`, `app/colaboradores/services/vinculo.py:503`, `app/colaboradores/services/vinculo.py:546`
- **Porta normal.** O POST usa `julgar_vinculo` e `executar_vinculo`. A execução fecha anteriores ativos e anteriores inativos com fim sobreposto em D−1, e absorve ativos posteriores. A absorção só muda `ativa`. Um posterior com fim declarado continua a cobrir os seus dias, e um posterior já inativo com fim fica fora da absorção. O admin Django do vínculo é somente leitura. `app/colaboradores/views.py:425`, `app/colaboradores/views.py:452`, `app/colaboradores/services/vinculo.py:213`, `app/colaboradores/services/vinculo.py:243`, `app/colaboradores/services/vinculo.py:786`, `app/escala/alimentacao.py:197`, `app/escala/admin.py:31`, `app/core/admin.py:53`
- **Célula sem geradora.** A regeneração limpa a geradora de célula futura gerada que ficou fora da vigência e sem outro vínculo que cubra o dia, sujeita às guardas de origem e exportação. A reversão pode repor `vinculo_id=None` do DNA anterior. A FK admite `NULL` e usa `SET_NULL` na exclusão. A restauração de snapshot tem uma porta que exclui vínculos, com veto quando a exclusão atingiria célula editada. Dia sem célula física também segue pelo ramo sem geradora do juiz. `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:303`, `app/ponto/portas/celula.py:318`, `app/ponto/portas/celula.py:926`, `app/escala/models.py:1831`, `app/colaboradores/services/vinculo.py:1028`, `app/escala/alimentacao.py:281`

## 2. O que a sonda mede

O universo por competência é o do molde x₂, a união de elegíveis pelo escritor e pessoas com `FechamentoMensal` gravado, com a janela de cada empresa. A saída fecha três partições de pessoas: origem no universo, cobertura e apuração. Para os dias lidos, `menos_de_dois_vinculos + sobrepostos_com_dono + sobrepostos_sem_dono = dias_lidos`. Falha de carga ou apuração entra nas partes correspondentes com o PK da pessoa. `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:551`, `app/ponto/models.py:489`, `app/ponto/janelas.py:66`, `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:240`

A sonda chama `apurar_por_fatia` com a alimentação da c5 e identifica a fatia de cada período devolvido. Conta o mesmo par fechado de PKs nas listas `periodos` e `periodos_ft`, mesmo se as fatias lhe atribuírem dias de jornada diferentes. **Minutos repetidos** são os `minutos_trabalhados` das cópias após a primeira fatia na ordem real do laço. A sonda mede também janelas sem célula e destaca quantas pessoas tiveram duplicação nesse grupo, pois o Esmeril c5 sai cedo nesse caso. Créditos agregados em períodos abertos ficam sem identidade de par nessa saída do motor. A sonda informa o total de abertos com minutos entre as apurações testadas. Execução na sombra e totais de 10, 11 e 12/2026 [nao verificado]. `app/ponto/services/esmeril_espelho.py:121` e `:190` na c5 do anexo, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:423`, `app/ponto/models.py:110`, `app/ponto/motor_calculo_v2.py:248`, `app/ponto/motor_calculo_v2.py:2835`

## 3. Uma cura na origem

**`vinculo_do_dia` já responde.** Sem célula ou sem geradora, ele filtra por cobertura e escolhe pelo maior `(ativa, data_inicio)`. Entre dois ativos vence o início mais recente. Um ativo vence um encerrado que também cobre a data. Quando a célula nomeia geradora, vale o ramo próprio: uma geradora ausente da carga ou fora das suas datas devolve `None`. Logo, em dia sem geradora com duas coberturas, o juiz dá dono. O vazio do laudo é do mapa do apurador. L-001 e L-002 mandam ler a autoridade na origem. L-021 rege a validade de cada intervalo. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:291`, `app/escala/alimentacao.py:297`, `app/ponto/services/fechamento.py:237`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:72`

**Mudança mínima em `apurar_por_fatia`.** Preencher `_dono_do_dia` chamando o juiz para cada data de `ini…fim`. Dentro do recorte de cada vínculo, usar exclusivamente os dias que o mapa atribuiu ao seu PK. Pular a fatia vazia, manter o limite de início da operação e usar os dias atribuídos em `_dias_da_fatia`. Isso tira o ramo que entrega a faixa inteira quando `_julgados` está vazio e o desempate local por cobertura única. O pad continua disponível ao pareamento de virada. A folha já tem a saída `dias_cobertos` para tratar o buraco. `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:296`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:394`, `app/ponto/services/fechamento.py:969`

## 4. Vínculo exclusivo do pad

**No caso do laudo, zero períodos é a resposta esperada.** O inativo sem fim citado só em `ini−1` fica fora da consulta ordinária e do `mais=` da janela. A célula interna sem geradora fica sem dono pelo juiz, e o par interno de 08h–10h fica sem fatia. A c5 já tem o teste desse caso. `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:297`, `app/ponto/services/esmeril_espelho.py:190` na c5 do anexo, `app/ponto/tests/test_esmeril_regua_por_dia.py:214` no anexo

Se o vínculo exclusivo do pad for necessário **à geometria da virada**, a consulta dos donos dentro da janela é insuficiente. O ajuste mínimo é alimentar a consulta do dia de borda com a célula daquele dia e seu `mais=` local. A c5 já liga esse caminho, que guarda o dono da borda em `donos_dos_turnos`. A mudança pendente demonstrável é o RED positivo com uma virada que dependa desse dono. Perda adicional de geometria na c5 [nao verificado]. `app/escala/alimentacao.py:191`, `app/ponto/services/fechamento.py:262`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:358`, `app/ponto/services/esmeril_espelho.py:207` na c5 do anexo

## 5. Recorte do `try`

Capturar **somente a chamada a `motor.calcular_mes`** para o tratamento que preserva A5 e avisa sobre perda de A1/A6. O menor recorte local é envolver esse método na instância montada pelo Esmeril e traduzir sua exceção para uma exceção privativa da chamada. O `except` externo da c5 captura só esse tipo e usa a classe da causa no aviso. Carga da borda, montagem do motor, preparação das atas e composição ficam livres para propagar. Se a borda falhar depois de uma fatia válida, a exceção sai da coleta antes de `gravar_lavra`. `app/ponto/services/esmeril_espelho.py:207` na c5 do anexo, `app/ponto/services/fechamento.py:273`, `app/ponto/services/fechamento.py:342`, `app/ponto/services/fechamento.py:404`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:423`, `app/ponto/services/esmeril_espelho.py:237`, `app/ponto/services/esmeril_espelho.py:330`

## 6. Matriz RED da volta 6

**Regra antes do teste.** Cada dia tem até um vínculo pela resposta de `vinculo_do_dia`. Cada par fechado entra uma vez, na fatia do dono da jornada, com o pad disponível para reconhecer a virada. Falha externa ao cálculo sobe antes de publicar o retrato. Falha em `calcular_mes` segue o tratamento de aviso da c5. A bateria cobra PK, dia da jornada e minutos, além das assinaturas. Execução dos REDs e dos mutantes da volta 6 [nao verificado]. `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:434`, `app/ponto/services/esmeril_espelho.py:207` na c5 do anexo, `app/docs/LEIS.md:159`

| RED e resposta esperada | Mutante que deve cair |
|---|---|
| Dois ativos 6x1 de mesma régua cobrem dois dias de trabalho. Um tem célula sem geradora e o outro está sem célula física. Dois pares de 540 min saem no PK do vínculo mais recente, total 1.080 min, e A6 fica ausente. A c5 do laudo duplica os pares e acende A6. `app/escala/alimentacao.py:297`, `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/esmeril_espelho.py:87` na c5 do anexo | Restaurar a faixa inteira sem `_julgados`, exigir cobertura única, escolher o primeiro candidato ou deduplicar só A6. |
| Em dia sem geradora, ativo mais antigo vence encerrado mais recente. Em dia com geradora válida, o PK nomeado vence. Geradora fora da vigência dá `None`, mesmo com outro candidato válido. Cobrar o PK e os períodos nos três casos. `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:297`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:320` | Escolher sempre o mais recente, ignorar geradora ou preencher o `None` da geradora inválida. |
| Pad negativo com inativo sem fim: cobrar zero períodos e que o PK exclusivo do pad fique fora da lista de fatias. Pad positivo: adaptar a virada dos dois pares no mesmo dia civil à chamada do Esmeril em duas janelas. Cada janela recebe apenas o seu par de 240 min, com PK e dia de jornada corretos. `app/ponto/tests/test_esmeril_regua_por_dia.py:214` no anexo, `app/ponto/tests/test_ramo2_heranca_vao.py:424`, `app/ponto/services/fechamento.py:358` | Recolar geradoras do pad na lista de fatias ou desligar a consulta local de borda. Cobrar a lista no negativo faz o primeiro mutante cair mesmo se a distribuição por dono já impedir o período espúrio. |
| Carga em `fim+1` falha depois de a primeira fatia ter devolvido três ocorrências de A1. Pôr ao menos quatro marcas no envelope da segunda fatia para atingir a consulta. Cobrar a exceção original e zero chamadas a `gravar_lavra`. No controle, falhar dentro de `calcular_mes` preserva A5 e emite um `WARNING` com PK, janela e classe da causa. `app/ponto/services/fechamento.py:352`, `app/ponto/services/fechamento.py:358`, `app/ponto/services/esmeril_espelho.py:330`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247` no anexo | Restaurar o `except Exception` em volta do apurador inteiro, engolir a falha da borda dentro do laço, suprimir o aviso ou publicar o texto da exceção. |
| Controles de regressão: buraco sem período, pausa na virada com 660 min uma vez, CCT na data inicial da fatia, intermitente na classe própria e folga pela consulta real. Acrescentar feriado municipal no posto de um dos donos e cobrar que só a jornada desse município receba o feriado. `app/ponto/tests/test_esmeril_regua_por_dia.py:184`, `:195`, `:205`, `:225`, `:296` no anexo, `app/core/feriados.py:150` | Usar a régua final para todos, retirar o feriado mantendo as fatias, cortar o pad das batidas ou restaurar o mapa mensal de folgas. |

Passe o bloco pela entrada padrão de `python -B -` a partir do diretório `app`, no ambiente Django da sombra. O script usa o `juliani` do banco lateral e abre uma única transação `REPEATABLE READ, READ ONLY`, com savepoints para registrar falhas por PK. A cópia tem o Esmeril de motor único. A alimentação da c5 vem do diff anexado, e a função compartilhada vem da cópia. Identidade Git do hash [nao verificado]. `app/config/settings/sombra.py:13`, `app/config/settings/sombra.py:47`, `bin/sombra.sh:255`, `app/ponto/services/esmeril_espelho.py:164`, `app/ponto/services/fechamento.py:167`

```python
import logging
import os
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta, timezone as tz
from json import dumps
from math import fsum

import django
from django.apps import apps
from django.conf import settings

logging.disable(logging.CRITICAL)
if not apps.ready:
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.sombra")
    settings.LOGGING_CONFIG = None
    django.setup()

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab
from core.regua_cct import get_motor_cct
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_cobre_a_data, vinculo_do_dia,
)
from ponto.calculador.nucleo import exige_memos
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.fechamento import apurar_por_fatia, universo_da_competencia
from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo, janela_com_pad

DIA = timedelta(days=1)


def carregar(colab, mes, ano):
    ini, fim = janela_fechamento(mes, ano, colab.empresa)
    pad_ini, pad_fim = janela_com_pad(ini, fim)
    pad = celulas_do_periodo([colab.pk], pad_ini, pad_fim)
    celulas = {k: cel for k, cel in pad.items() if ini <= k[1] <= fim}
    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
    escalas = sorted(escalas_do_periodo(colab.pk, ini, fim, mais=geradoras),
                     key=lambda ec: ec.data_inicio)
    return ini, fim, pad, celulas, escalas


def contar_dias(pk, ini, fim, celulas, escalas):
    dias = Counter(dict.fromkeys(
        ("menos_de_dois_vinculos", "sobrepostos_com_dono", "sobrepostos_sem_dono"), 0,
    ))
    for n in range((fim - ini).days + 1):
        dia = ini + n * DIA
        if sum(vinculo_cobre_a_data(ec, dia) for ec in escalas) < 2:
            dias["menos_de_dois_vinculos"] += 1
        elif vinculo_do_dia(pk, dia, escalas, celulas=celulas) is None:
            dias["sobrepostos_sem_dono"] += 1
        else:
            dias["sobrepostos_com_dono"] += 1
    return dias


def contar_pares(colab, ini, fim, pad, celulas, escalas):
    primeiro, ultimo = ini - DIA, fim + DIA
    batidas = list(batidas_apuraveis(
        colab,
        timezone.make_aware(datetime.combine(primeiro, time.min)),
        timezone.make_aware(datetime.combine(ultimo, time.max)),
    ))
    pks = {b.timestamp.astimezone(tz.utc): b.pk for b in batidas}
    if len(pks) != len(batidas):
        raise ValueError("instante_ambiguo")
    feriados = feriados_do_colab(colab, primeiro, ultimo, celulas=pad)
    ausencias = dias_com_ausencia_inteira_do_periodo(colab, ini, fim)
    fatia_por_periodo = {}
    ordem = {ec.pk: n for n, ec in enumerate(escalas)}

    def montar(ec, fatia_ini, _fatia_fim):
        motor = get_motor_cct(colab, fatia_ini, tipo_escala=ec.tipo_escala, feriados=feriados)
        exige_memos(motor)
        motor.celulas_alimentadas = pad
        motor.dias_com_ausencia_inteira = ausencias
        calcular = motor.calcular_mes

        def observar(*args, **kwargs):
            resultado = calcular(*args, **kwargs)
            for p in resultado.periodos + resultado.periodos_ft:
                fatia_por_periodo[id(p)] = ec.pk
            return resultado

        motor.calcular_mes = observar
        return motor

    resultado = apurar_por_fatia(
        colab, ini, fim, batidas, escalas, celulas, montar,
        celulas_da_geometria=pad, carregar_bordas_da_geometria=True,
    ).resultado
    pares = defaultdict(Counter)
    abertos_com_minutos = 0
    for p in resultado.periodos + resultado.periodos_ft:
        if p.saida is None:
            abertos_com_minutos += (p.minutos_trabalhados or 0) > 0
            continue
        par = (pks[p.entrada.astimezone(tz.utc)], pks[p.saida.astimezone(tz.utc)])
        pares[par][fatia_por_periodo[id(p)]] += p.minutos_trabalhados or 0

    repetidos = []
    for par, fatias in sorted(pares.items()):
        if len(fatias) >= 2:
            vinculos = sorted(fatias, key=ordem.__getitem__)
            repetidos.append({
                "batida_pks": par,
                "vinculo_pks": vinculos,
                "minutos_repetidos": fsum(fatias[pk] for pk in vinculos[1:]),
            })
    return repetidos, abertos_com_minutos


def medir(mes, ano):
    elegiveis = set(universo_da_competencia(mes, ano).values_list("pk", flat=True))
    gravados = set(FechamentoMensal.objects.filter(mes=mes, ano=ano)
                   .values_list("colaborador_id", flat=True))
    universo = elegiveis | gravados
    cobertura = Counter(dict.fromkeys(
        ("sem_sobreposicao", "sobreposicao_com_dono_em_todos",
         "sobreposicao_com_dia_sem_dono", "falha_de_carga"), 0,
    ))
    apuracao = Counter(dict.fromkeys(
        ("menos_de_duas_candidatas", "sem_par_duplicado", "com_par_duplicado", "falha"), 0,
    ))
    dias = Counter(dict.fromkeys(
        ("menos_de_dois_vinculos", "sobrepostos_com_dono", "sobrepostos_sem_dono"), 0,
    ))
    contagens = Counter(dict.fromkeys(
        ("dias_lidos", "pares_duplicados", "abertos_com_minutos",
         "pessoas_com_par_duplicado_sem_celula_na_janela"), 0,
    ))
    minutos = []
    colabs = Colaborador.objects.filter(pk__in=universo).select_related("empresa").order_by("pk")
    for colab in colabs:
        linha = {"mes": mes, "ano": ano, "colaborador_pk": colab.pk}
        try:
            with transaction.atomic():
                ini, fim, pad, celulas, escalas = carregar(colab, mes, ano)
                dias_colab = contar_dias(colab.pk, ini, fim, celulas, escalas)
        except Exception:
            cobertura["falha_de_carga"] += 1
            apuracao["falha"] += 1
            print(dumps({**linha, "falha_de_carga": 1}, sort_keys=True))
            continue

        dias.update(dias_colab)
        contagens["dias_lidos"] += (fim - ini).days + 1
        com_dono = dias_colab["sobrepostos_com_dono"]
        sem_dono = dias_colab["sobrepostos_sem_dono"]
        if sem_dono:
            cobertura["sobreposicao_com_dia_sem_dono"] += 1
        elif com_dono:
            cobertura["sobreposicao_com_dono_em_todos"] += 1
        else:
            cobertura["sem_sobreposicao"] += 1
        if com_dono or sem_dono:
            linha.update(dias_sobrepostos_com_dono=com_dono, dias_sobrepostos_sem_dono=sem_dono)

        if len(escalas) < 2:
            apuracao["menos_de_duas_candidatas"] += 1
            continue
        try:
            with transaction.atomic():
                repetidos, abertos = contar_pares(colab, ini, fim, pad, celulas, escalas)
        except Exception:
            apuracao["falha"] += 1
            print(dumps({**linha, "falha_de_apuracao": 1}, sort_keys=True))
            continue
        apuracao["com_par_duplicado" if repetidos else "sem_par_duplicado"] += 1
        contagens["pares_duplicados"] += len(repetidos)
        contagens["abertos_com_minutos"] += abertos
        contagens["pessoas_com_par_duplicado_sem_celula_na_janela"] += bool(repetidos) and not celulas
        minutos.extend(par["minutos_repetidos"] for par in repetidos)
        if com_dono or sem_dono or repetidos:
            print(dumps({**linha, "pares_duplicados": repetidos}, sort_keys=True))

    if sum(cobertura.values

[truncado em 20000 de 21538 caracteres]

## 17/12 17:59 · sessao 17cbc769d68c · PAUTA-09-TERCEIRO-LADO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra e emitir a pauta com o sentido dos zeros | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126

**O B7 existe na cópia.** O comando chama `recalcular_fechamento_mes` com `somente_leitura=True`, mas sem `calcular_devido=True`. Para a 09 guardada, esse caminho devolve o próprio gravado. A comparação pode sair sem diferença antes mesmo de chegar ao problema das folgas. A sonda de x_2 pede explicitamente o cálculo em memória. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:650`, `app/ponto/services/fechamento.py:766`

Pelo anexo x_3, **155 e 610** têm 31 folgas, com batida em 31 e 11 dias. **212** tem 30 folgas, 1 ausência, batida em 25 folgas e **1 dia previsto com 0 minutos previstos**. **112** tem 23 folgas, 7 ausências, 1 dia de trabalho e 11 folgas com batida. Os quatro têm zero dia sem célula física. As 189,18 h, 165,61 h e 132,88 h de 155, 212 e 610 são a coluna de **hoje** em x_3. Na coluna do gravado são 254,64 h, 172,53 h e 119,10 h. Causa por dia e pagamento efetivo no Domínio [nao verificado]. Anexo x_3 [nao verificado fora do anexo].

A cópia está sem metadados Git acessíveis. A identidade com o hash informado fica [nao verificado].

## 1. Caminhos que escrevem a folga

| Caminho | O que pode escrever e qual rastro deixa |
|---|---|
| **`gerar_celulas_periodo` e comando `gerar_celulas`** | A função cria célula ausente com `origem='gerada'`, `gerada_em`, geradora e DNA. Em célula existente passada pode preencher DNA nulo usando o `trabalha` já gravado. A escrita `True → False` do comando vem de `_regenerar_hoje_existentes`, que chama a porta de regeneração **só para hoje**. A criação não carimba `dna_anterior`, `regenerada_em` ou `regeneracoes`. `app/ponto/portas/celula.py:1400`, `app/ponto/portas/celula.py:1451`, `app/escala/models.py:1841`, `app/ponto/management/commands/gerar_celulas.py:303`, `app/ponto/management/commands/gerar_celulas.py:349` |
| **`regenerar_celulas_vinculo`, dentro da vigência** | Pode trocar trabalho por folga, inclusive no passado, se o cadastro recalculado disser `False`. Mantém `origem='gerada'`, guarda o DNA imediatamente anterior, atualiza `regenerada_em`, soma `regeneracoes` e grava geradora e DNA novos. Há `LogAuditoria` de regeneração por vínculo e intervalo. Folga reescrita até hoje emite `EventoCelula`. Havendo cobrança, passa pelo cartório antes da publicação. Na futura, a limpeza ou conservação do julgamento tem trilha própria quando aplicável. O motivo em `apesar_da_lavra` abre a guarda da competência entregue. `app/ponto/portas/celula.py:233`, `app/ponto/portas/celula.py:340`, `app/ponto/portas/celula.py:372`, `app/ponto/portas/celula.py:431`, `app/ponto/portas/celula.py:1517`, `app/ponto/portas/celula.py:1755` |
| **Regeneração fora da vigência, no encerramento ou no deslocamento da vigência** | Se a célula gerada pertence ao vínculo que perdeu aquele dia e nenhum outro vínculo o cobre, escreve `False` e DNA sem marcos. No futuro limpa a geradora e carimba a regeneração. Até hoje conserva a geradora histórica e **só atualiza o trio `dna_anterior` / `regenerada_em` / `regeneracoes` se houver cobrança viva no dia**. A folga efetiva entra no evento e a regeneração na trilha por intervalo. Essa é uma via atual de `True → False` passado sem carimbo novo na própria célula. `app/ponto/portas/celula.py:283`, `app/ponto/portas/celula.py:306`, `app/ponto/portas/celula.py:380`, `app/ponto/portas/celula.py:431` |
| **Encerrar, desligar, trocar vínculo ou mudar a âncora** | `encerrar_vinculo` faz `save` e grava antes/depois. O signal de vigência chama a regeneração até hoje e o complemento futuro. O desligamento passa por `fechar_vinculos_ativos → fechar_vigencia`, cujo `update` só chama o complemento futuro. `executar_vinculo` pode regenerar o trecho retroativo pelo vínculo novo, trocar a geradora no futuro e registrar a mudança. Alterar âncora também dispara regeneração, com alcance passado a partir da competência corrente. Os carimbos da célula são os dos dois ramos acima. `app/colaboradores/services/vinculo.py:324`, `app/colaboradores/services/vinculo.py:635`, `app/colaboradores/services/vinculo.py:824`, `app/colaboradores/services/desligamento.py:185`, `app/escala/signals.py:35`, `app/escala/signals.py:87`, `app/ponto/services/cadastro_futuro.py:37` |
| **Alterar tipo, foto de folgas ou feriado** | Salvar o tipo pode regenerar da competência anterior até hoje e propagar para futuras. A foto mensal e a folga lançada, alterada, em lote ou reparentada passam pela relavra de cadastro. O Plano de Folgas também pode chamar `editar_dia` quando há edição humana confirmada. Mudança da regra de feriado do vínculo ou do município chama a regeneração. Mudança no cadastro do feriado tem caminho de futuras. Cada chamada herda a trilha, os carimbos e os eventos da porta que usa. `app/escala/services/cadastro_tipo.py:334`, `app/escala/folgas.py:231`, `app/escala/folgas.py:308`, `app/escala/folgas.py:387`, `app/escala/folgas.py:572`, `app/colaboradores/services/vinculo.py:913`, `app/colaboradores/services/vinculo.py:962`, `app/core/signals.py:33` |
| **Escala sem dias ou sem marcos** | O gerador e a regeneração perguntam `eh_dia_trabalho_calculado`. A foto, a fase, o feriado ou a regra do tipo podem responder `False`. Intermitente responde `False` no template por definição. No semanal, `dias_trabalho_semana` vazio devolve `True` no predicado e é rejeitado na validação. No personalizado, mapa vazio devolve `None`. Já a falta de entrada ou saída pode deixar um **dia de trabalho sem marcos**. A decisão de `trabalha` vem antes de montar o DNA. Cada escrita deixa as marcas da porta que a realizou. `app/escala/models.py:335`, `app/escala/models.py:838`, `app/escala/models.py:944`, `app/escala/models.py:1391`, `app/escala/models.py:1448`, `app/escala/models.py:1505`, `app/ponto/management/commands/gerar_celulas.py:73` |
| **`editar_dia`, troca e permuta** | `editar_dia(..., False)` cria ou altera a célula com `origem='editada'`, `editada_em`, `editada_por`, DNA novo e log `editar_dia` com antes/depois e motivo. Preserva o trio de regeneração que já existia. A folga até hoje emite evento. A troca põe o cedente em folga e o substituto em trabalho, com log adicional `trocar_plantao`. A permuta compõe duas trocas e agrega a trilha `permutar_plantoes`. Em passado entregue, valem as guardas de cada ato. Uso dessas portas nos quatro casos [nao verificado]. `app/ponto/portas/celula.py:650`, `app/ponto/portas/celula.py:736`, `app/ponto/portas/celula.py:767`, `app/ponto/portas/celula.py:888`, `app/ponto/portas/celula.py:907`, `app/ponto/portas/celula.py:1224` |
| **Ausência e folga na ata** | Salvar ou excluir `Ausencia` pede julgamento. A precedência reconhece os subtipos de folga e a grade pode escrever `tipo_dia='folga'` pela foto ou `ausencia`/`falta` pela cobertura. O cartório leva o tipo à ata. Isso permite que a grade responda folga enquanto `CelulaDia.trabalha` siga `True`. O rastro é a ata, os carimbos de julgamento e o evento quando a lavra muda ata ou veredito. As cartas da troca são um caminho distinto, pela edição humana acima. `app/ponto/signals.py:179`, `app/ponto/precedencia.py:60`, `app/escala/utils.py:1251`, `app/escala/utils.py:1332`, `app/ponto/services/cartorio.py:763`, `app/ponto/portas/celula.py:1526` |
| **Reversão, atos dirigidos e comandos** | `reverter_regeneracao_dia` pode repor folga ao restaurar DNA sem marcos. Limpa `dna_anterior`, atualiza data e contador de regeneração, emite evento e registra os DNAs na trilha do vínculo. `aplicar_col900` chama a reversão ou a regeneração de um dia. `diff_col900` chama a mesma porta em ensaio com transação desfeita. `corrigir_escala_retroativa`, `fechar_vinculo_de_desligado`, `lavrar_foto_folgas`, `sincronizar_feriado_admin` e o executor de escala automática chegam pelas portas acima. `curar_residuo_bug115` pode gerar célula ausente. `regenerar_em_exportada`, usado pelo passivo validado, é um ato distinto, com motivo, trilha e etapas de mensal e `DiaPago`. `app/ponto/portas/celula.py:1284`, `app/ponto/portas/celula.py:1335`, `app/ponto/portas/celula.py:1352`, `app/ponto/management/commands/aplicar_col900.py:188`, `app/ponto/management/commands/aplicar_col900.py:236`, `app/ponto/management/commands/diff_col900.py:72`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:57`, `app/escala/management/commands/lavrar_foto_folgas.py:170`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:73`, `app/escala/services/escala_auto_executor.py:107`, `app/escala/services/escala_auto_executor.py:147`, `app/ponto/management/commands/curar_residuo_bug115.py:138`, `app/ponto/portas/regen_exportada.py:269`, `app/chamados/services/passivo_validado.py:534` |

## 2. O que a consulta consegue separar

- **Trabalho reescrito para folga.** O antes `trabalha=True` no log da edição correspondente é evidência direta. Na regeneração, DNA anterior v2 com `marcos` em dicionário é evidência pelo formato do produtor. DNA sem marcos sozinho admite folga e indefinido. DNA legado com marcos fica indeterminado, e a reversão pode ter consumido o DNA anterior. O evento identifica o dia alterado, sem carregar o antes/depois de `trabalha`. `app/ponto/portas/celula.py:635`, `app/ponto/portas/celula.py:748`, `app/ponto/portas/celula.py:1352`, `app/ponto/portas/celula.py:1488`, `app/ponto/management/commands/gerar_celulas.py:73`
- **Trabalho em folga sem escala vigente.** A consulta exige minutos pelo pareador no dia de jornada e verifica separadamente todos os vínculos cuja vigência declarada cobre a data. Se a juíza devolve `None` porque a célula nomeia uma geradora fora da vigência, ainda pode haver outro vínculo cadastrado cobrindo o dia. O script mostra esse caso e distingue o intermitente. Batida no dia civil fica como sinal separado. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:280`, `app/escala/models.py:948`, `app/ponto/turnos.py:690`, `app/ponto/turnos.py:1864`
- **Nascimento compatível com escala sem dias de trabalho.** A consulta exige célula gerada em folga, sem rastro de edição ou regeneração, com geradora e tipo coerentes com o DNA, e resposta `False` do cadastro atual em todos os dias cobertos pelo vínculo na janela. O resultado é **compatível**, porque o DNA não guarda a configuração histórica inteira e existe a reescrita passada sem carimbo. `app/ponto/portas/celula.py:306`, `app/ponto/portas/celula.py:1451`, `app/ponto/management/commands/gerar_celulas.py:102`, `app/escala/models.py:1391`

O script usa a seleção de x_2 com `_diferente` nos dois campos de previsto e faz a união com os quatro PKs fixos. Os quatro já aparecem com diferença em x_3, então não são somados duas vezes. O total de 35 na próxima execução fica [nao verificado]. A saída inclui uma linha JSON por pessoa, datas e PKs como identificadores, e totais por explicação. Uma pessoa pode entrar no total de mais de uma explicação por ter dias diferentes. Conferi a sintaxe e cinco verificações em memória. Execução no Django da sombra [nao verificado]. `app/ponto/portas/regen_exportada.py:77`, `app/ponto/portas/regen_exportada.py:342`, `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:627`

## 3. O que o DP recebe

**A pauta deve sair com outro texto, depois de corrigida a leitura do devido.** Para a 09 guardada, a L-092 manda levar os dois números ao DP e preservar o gravado. A regra posterior, L-113 × DINHEIRO 2, confirma que a 09 continua na guarda. A L-020 dá autoridade à célula para dia e marcos e permite corrigir o passado por cadastro, com rastro. A L-099 manda apurar o dono. Cadastro ou batida vão à lista do admin. Uma divergência que o sistema produz com os mesmos insumos vai para ESTRUTURA. Os anexos ainda não decidem o dono de cada dia. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:161`, `app/docs/LEIS.md:188`, `app/docs/CORTES.md:695`

O texto atual apresenta os números e pede conferência com o Domínio. Com um zero seco, a leitura possível é “hoje o sistema conclui que a pessoa não trabalhou e a folha pagou a mais”. O que o DP de fato entendeu está [nao verificado]. O código soma previsto e realizado comparável em `trabalho` e `ausencia`, com teto diário no realizado. A folga fica fora dessa soma mesmo quando tem batida. `horas_trabalhadas` vem de outra composição. A legislação interna determina o destino da divergência e a preservação do gravado, mas não fixa uma redação para esse zero. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54`, `app/ponto/services/fechamento.py:1216`, `app/ponto/services/fechamento.py:1292`, `app/ponto/services/dia_pago.py:399`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:127`

Para os casos com zero e folgas com batida, usaria: **“09/2026 entregue. Gravado da folha preservado. Na apuração de hoje, a grade soma 0 minutos previstos e 0 minutos realizados nas jornadas que entram nessa rubrica. Há dias classificados como folga com registro de ponto. A causa está em conferência. Os dois valores seguem para conciliação com o Domínio.”** Para 212, acrescentaria **“1 dia de ausência consta como previsto, com 0 minutos”**, conforme x_3. Esse texto é uma decisão editorial desta leitura, com base na regra da soma e na pauta dos dois números. `app/ponto/services/dia_pago.py:408`, `app/ponto/services/dia_pago.py:423`, `app/docs/LEIS.md:127`; anexo x_3 [nao verificado fora do anexo].

## 4. Candidatas para os minutos a mais

Para os 134 do enunciado, a atribuição por pessoa, a direção de cada delta e a versão efetivamente usada na lavra original estão [nao verificado]. A conta de hoje ainda lê o realizado das **atas que existem hoje**. A versão 1 alcança a 09 e as versões 2 a 4 começam na 10. Fato novo ou relavra dirigida pode fazer uma ata da 09 incorporar código posterior. A mudança de código, por si só, não identifica quais atas mudaram. `app/ponto/services/fechamento.py:1258`, `app/escala/services/leitor_celula.py:525`, `app/escala/services/leitor_celula.py:552`, `app/ponto/services/cartorio.py:162`, `app/ponto/services/cartorio.py:284`, `app/docs/LEIS.md:147`

| Candidata | Como pode aumentar `minutos_realizados` |
|---|---|
| **Soma das células substituída pelo juiz dos turnos** | Os pares fechados podem somar minuto mesmo com o turno ainda aberto. A ata passa a receber do pareador o minuto do dia. A regra do zero sem par é o limite desse caminho. `app/escala/utils.py:1213`, `app/escala/utils.py:2198`, `app/ponto/turnos.py:690`, `app/docs/LEIS.md:131` |
| **Saída posicional depois de pausa fechada, L-115 e extensão O232** | A última batida pode fechar o turno mesmo gravada como `E`. A extensão alcança a candidata que antes abria sozinha outro turno. A L-115 já documenta impacto histórico na 09, sem identificar os casos desta sonda. `app/docs/LEIS.md:158`, `app/docs/LEIS.md:207`, `app/ponto/turnos.py:705`, `app/ponto/turnos.py:928` |
| **Atribuição à jornada da véspera, O195** | Um fragmento da madrugada pode voltar ao dia de jornada que o comporta. Isso pode recuperar minutos quando a outra data era folga, caía fora da janela ou tinha outro teto diário. `app/ponto/turnos.py:223`, `app/ponto/turnos.py:1253`, `app/ponto/services/dia_pago.py:429` |
| **Papel da batida no pareador e casamento das pontas** | O papel vem da ata contra os marcos. As regras posteriores de entrada e saída e de casamento pelo papel podem recuperar uma borda ou mudar os pares que o juiz reconhece. O horizonte da versão 2 limita quais atas são reabertas só pela versão. `app/docs/LEIS.md:121`, `app/escala/utils.py:617`, `app/escala/utils.py:2107`, `app/escala/utils.py:2171`, `app/ponto/services/cartorio.py:213` |
| **Ausência com batida, B-B21** | As batidas cobertas passam a entrar no realizado, e o abono paga só o restante do previsto. Pode subir o realizado mesmo com o mesmo dia e os mesmos minutos previstos. `app/docs/CORTES.md:443`, `app/ponto/services/dia_pago.py:410`, `app/ponto/services/dia_pago.py:429` |
| **Folga de outro vínculo e cobertura parcial por marco** | A grade deixou de aceitar a folga de calendário de outro vínculo e passou a aplicar a parcial pelos marcos cobertos. São candidatas quando alteram o dia ou os pares que entram na soma. Exigem relavra ou fato novo na 09 para aparecerem pela ata e podem também mover o previsto. `app/docs/CORTES.md:527`, `app/ponto/services/cartorio.py:219`, `app/ponto/services/cartorio.py:250`, `app/ponto/precedencia.py:222`, `app/escala/utils.py:1274` |

```python
from collections import Counter, defaultdict
from json import dumps

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, tem_vigencia_declarada,
    vinculo_cobre_a_data, vinculo_do_dia,
)
from escala.models import EscalaColaborador, TipoEscala
from escala.services.leitor_celula import grade_da_celula
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import _diferente, valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia
from ponto.turnos import batidas_apuraveis, data_local, realizado_do_dia, turnos_do_colab

MES, ANO = 9, 2026
FIXOS = {155, 212, 610, 112}
CAMPOS = ("dias_previstos", "minutos_previstos")


def iso(valor):
    return valor.isoformat() if valor is not None else None


def tipo_dna(dna):
    if not dna:
        return "sem_dna"
    marcos = dna.get("marcos")
    if dna.get("dna_versao") == 2 and isinstance(marcos, dict):
        return "trabalho"
    if marcos is None:
        return "folga_ou_indefinido"
    return "legado_indeterminado"


def explicacao(tipo, cel, anterior, antes_edicao, v, cobrem, vigencia_incerta,
               sem_dias, sem_marcos, realizado, bateu):
    if cel is None:
        return "sem_celula_fisica"
    if cel.trabalha is False and (
        (antes_edicao or {}).get("trabalha") is True
        or (cel.origem == "gerada" and anterior == "trabalho")
    ):
        return "trabalho_reescrito_para_folga"
    if tipo == "folga" and cel.trabalha is True:
        return "folga_na_ata_com_celula_de_trabalho"
    if cel.trabalha is True and sem_marcos:
        return "escala_sem_marcos_no_dia_de_trabalho"
    if tipo != "folga":
        return "outro_tipo"
    if v is None and cobrem:
        return "sem_resposta_do_vinculo_com_cobertura_cadastrada"
    if realizado > 0 and not cobrem and not vigencia_incerta:
        return "trabalho_em_folga_sem_vinculo_vigente"
    if (realizado > 0 and v is not None and v.pk in cobrem
            and v.tipo_escala.tipo_ciclo == TipoEscala.CICLO_INTERMITENTE):
        return "trabalho_intermitente_sem_jornada_fixa"
    if (cel.trabalha is False and cel.origem == "gerada" and not cel.regenerada_em
            and not cel.regeneracoes and not cel.dna_anterior and not cel.editada_em
            and v is not None and v.pk in sem_dias and v.pk in cobrem
            and cel.escala_geradora_id == v.pk and (cel.dna or {}).get("vinculo_id") == v.pk
            and (cel.dna or {}).get("tipo_escala_id") == v.tipo_escala_id):
        return "compativel_com_nascimento_folga_em_escala_sem_dias"
    if realizado > 0:
        return "trabalho_em_folga_origem_indeterminada"
    if bateu:
        return "folga_com_batida_sem_minutos_pareados"
    return "folga_origem_indeterminada"


def diagnostico(colab, campos, agora):
    pk = colab.pk
    ini, fim = janela_fechamento(MES, ANO, colab.empresa)
    cels = c

[truncado em 20000 de 27939 caracteres]

## 17/12 17:56 · sessao bc9fff8bb4f7 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: rodar na sombra | onde: app/ponto/motor_calculo_v2.py:3734

A x_2 mediu uma pessoa. O tamanho do efeito na frota está [nao verificado]. A sonda abaixo calcula a **HE semanal adicional** da semana de 30/11 a 06/12/2026, em três cenários, com tetos de 2.640, 2.520 e 17.880/7 minutos. Em cada cenário, calcula `max(0, base trabalhada − HE diária reconhecida − teto)`. A contagem de quem passa a ter HE usa a transição de zero para positivo na **HE semanal**. A simulação usa os tetos pedidos diretamente e preserva a HE diária que o motor já julgou. x_2_saida.txt:10, app/ponto/motor_calculo_v2.py:3437, app/ponto/motor_calculo_v2.py:3734

A folga trabalhada sai de `periodos` no motor. A partição do fechamento indica quais folgas são remuneradas em rubrica própria ou em HE 100% de feriado e quais voltam como horas comuns. A sonda segue essa partição e também retira o dia normal que o motor já pagou em dobro. app/ponto/motor_calculo_v2.py:2776, app/ponto/motor_calculo_v2.py:3652, app/ponto/services/fechamento.py:1196, app/ponto/services/fechamento.py:1216

Para a simulação, incluí o `personalizado` entre os ciclos com teto porque sua grade é declarada por dia da semana. Quando há troca entre ciclos com e sem teto, a pessoa aparece em uma única linha com os ciclos observados. A base usa as jornadas dos dias com teto, e os três cenários conservam o teto da semana cheia. Dias sem vínculo entram no rótulo de indeterminação. Quando a grade deixa algum dia sem resposta, a pessoa entra em `grade_indeterminada`, preservando a distinção entre repouso previsto e dia sem informação. São decisões da sonda. app/escala/models.py:991, app/escala/alimentacao.py:240, app/escala/models.py:1208

O custo é uma chamada à autoridade de apuração por pessoa, com os três tetos calculados sobre o mesmo resultado e progresso a cada 50 em `stderr`. O envelope é `bin/sonda_leitura.sh --sombra`, com `SONDA_ARVORE` apontando para o `app` da cópia. Conferi as chamadas no código da cópia, cujo hash Git não pude confirmar. A execução no Django e a cobertura da nova leitura da sombra estão [nao verificado]. app/ponto/services/espelho.py:1212, bin/sonda_leitura.sh:5, bin/sonda_leitura.sh:232

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction

from django.conf import settings
from django.core.exceptions import ObjectDoesNotExist
from django.db import InternalError, OperationalError, connection, transaction
from django.utils import timezone

from core.constants import isento_ponto  # app/core/constants.py:13
from escala.alimentacao import (
    celulas_do_periodo,  # app/escala/alimentacao.py:54
    escalas_do_periodo,  # app/escala/alimentacao.py:165
    folgas_do_periodo,  # app/escala/alimentacao.py:83
    vinculo_do_dia,  # app/escala/alimentacao.py:240
)
from escala.utils import minutos_previstos_do_dia  # app/escala/utils.py:2391
from ponto.calculador.regras import (
    intermitente_do_tipo,  # app/ponto/calculador/regras.py:366
    particionar_ft,  # app/ponto/calculador/regras.py:398
)
from ponto.janelas import janela_fechamento  # app/ponto/janelas.py:66
from ponto.motor_calculo_v2 import (
    ResultadoMes,  # app/ponto/motor_calculo_v2.py:289
    _trabalhado_da_base_da_he,  # app/ponto/motor_calculo_v2.py:281
)
from ponto.services.espelho import (
    autoridade_do_periodo,  # app/ponto/services/espelho.py:1021
    datas_anomalia_janela,  # app/ponto/services/espelho.py:250
)
from ponto.services.fechamento import universo_da_competencia  # app/ponto/services/fechamento.py:505
from ponto.turnos import ausencias_do_periodo  # app/ponto/turnos.py:2611


MES, ANO = 12, 2026
SEG, DOM = date(2026, 11, 30), date(2026, 12, 6)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))
DIAS = frozenset(SEMANA)
TETOS = (Fraction(2640), Fraction(2520), Fraction(2 * 2640 + 5 * 2520, 7))
CICLOS_COM_TETO = frozenset({"5x2", "6x1", "semanal", "personalizado"})
ROTULOS = ("feriado", "ausencia", "folga_trabalhada", "batida_incompleta", "vinculo_misto")

# CicloSemMotor é ValueError. ValueError e TypeError também cobrem régua e
# marcos inválidos. KeyError cobre a falta de uma chave publicada pelo motor. [nao verificado]
# app/ponto/motor_calculo_v2.py:845, app/ponto/motor_calculo_v2.py:3886,
# app/escala/models.py:1264, app/ponto/calculador/regras.py:405
# ObjectDoesNotExist cobre referência ausente no ORM. InternalError e
# OperationalError são falhas SQL recuperáveis se o savepoint puder voltar.
FALHAS_PESSOA = (
    ValueError, TypeError, KeyError, ObjectDoesNotExist, InternalError, OperationalError,
)


def carregar_vinculos(pessoa):
    celulas = celulas_do_periodo([pessoa.pk], SEG, DOM)
    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
    escalas = escalas_do_periodo(pessoa.pk, SEG, DOM, mais=geradoras)
    vinculos = {dia: vinculo_do_dia(pessoa.pk, dia, escalas, celulas) for dia in SEMANA}
    return celulas, vinculos


def ler_grade(pessoa, celulas, vinculos):
    # A lista inteira é o contrato de minutos_previstos_do_dia.
    # app/escala/utils.py:2411, app/ponto/services/espelho.py:1139
    escalas = list(pessoa.escalas.select_related("tipo_escala"))
    folgas = folgas_do_periodo([v.pk for v in vinculos.values() if v is not None], SEG, DOM)
    grade = {}
    for dia, vinculo in vinculos.items():
        if vinculo is None or intermitente_do_tipo(vinculo.tipo_escala):
            grade[dia] = None
            continue
        trabalha = vinculo.eh_dia_trabalho(dia, celulas=celulas, folgas=folgas)
        if trabalha is True:
            grade[dia] = minutos_previstos_do_dia(
                pessoa, dia, celulas=celulas, folgas=folgas, escalas=escalas,
            ) or None
        else:
            grade[dia] = 0 if trabalha is False else None
    return grade


def em_minutos(valor):
    return Fraction(str(round(valor, 9)))


def medir_he(pessoa, resultado, normais, folgas, contexto_ft):
    dono = resultado.dia_da_jornada
    # O dia que dobrou sai inteiro, inclusive o suprimido pago à parte.
    # app/ponto/motor_calculo_v2.py:3652, app/ponto/motor_calculo_v2.py:3736
    dias_em_dobra = {dono[id(p)] for p in normais if p.minutos_extra_100_feriado > 0}
    normais = [p for p in normais if dono[id(p)] not in dias_em_dobra]
    _, _, ft_comum = particionar_ft(
        pessoa, ResultadoMes(periodos_ft=folgas, dia_da_jornada=dono),
        contexto_ft, {}, competencia=(ANO, MES),
    )
    # FT paga sai. FT comum volta como trabalhado, na mesma unidade do fechamento.
    # app/ponto/services/fechamento.py:1216
    trabalhado = em_minutos(sum(_trabalhado_da_base_da_he(p) for p in normais))
    trabalhado += em_minutos(60 * ResultadoMes(periodos=ft_comum).horas_trabalhadas)

    # O ramo semanal_44 já gravou HE semanal no período. Sua marca é do motor.
    # app/ponto/motor_calculo_v2.py:3405, app/ponto/motor_calculo_v2.py:3471
    diarios = ResultadoMes(periodos=[
        p for p in normais if not any(a.startswith("HE semanal:") for a in p.alertas)
    ])
    diaria = em_minutos(60 * (diarios.horas_extra_50 + diarios.horas_extra_100))
    return tuple(max(Fraction(0), trabalhado - diaria - teto) for teto in TETOS)


def sondar(pessoa, janela):
    isento = isento_ponto(pessoa)
    regime = "fora_do_teto/isento_ponto" if isento else "indeterminado"
    rotulos = set()
    dias_teto = set()
    grade = None
    medida = None
    erro = None
    erro_grade = None
    etapa = "vinculo_do_dia"

    try:
        with transaction.atomic():
            celulas, vinculos = carregar_vinculos(pessoa)
            ids = {v.pk for v in vinculos.values() if v is not None}
            if len(ids) > 1:
                rotulos.add("vinculo_misto")
            if any(v is None for v in vinculos.values()):
                rotulos.add("vinculo_indeterminado")

            ciclos = {}
            for dia, vinculo in vinculos.items():
                if vinculo is not None:
                    tipo = vinculo.tipo_escala
                    ciclos[dia] = "intermitente" if intermitente_do_tipo(tipo) else tipo.tipo_ciclo
            if not isento and ciclos:
                dias_teto = {dia for dia, ciclo in ciclos.items() if ciclo in CICLOS_COM_TETO}
                nomes = "+".join(sorted(set(ciclo or "sem_ciclo" for ciclo in ciclos.values())))
                if dias_teto:
                    regime = f"teto_semanal/{nomes}"
                elif all(ciclo for ciclo in ciclos.values()):
                    regime = f"fora_do_teto/{nomes}"

            etapa = "grade_prevista"
            grade = ler_grade(pessoa, celulas, vinculos)
    except FALHAS_PESSOA as exc:
        if etapa == "grade_prevista":
            erro_grade = (etapa, type(exc).__name__)
        else:
            erro = (etapa, type(exc).__name__)

    if grade is None or any(valor is None for valor in grade.values()):
        rotulos.add("grade_indeterminada")

    ini, fim = janela
    if not (ini <= SEG <= DOM <= fim):
        rotulos.add("semana_cruza_janela_da_competencia")

    etapa = "autoridade_do_periodo"
    try:
        with transaction.atomic():
            aut = autoridade_do_periodo(
                pessoa, min(ini, SEG), max(fim, DOM), competencia=(ANO, MES),
            )
            resultado = aut.resultado
            if DIAS.intersection(aut.feriados):
                rotulos.add("feriado")

            etapa = "ausencias_do_periodo"
            cobertos = set().union(
                aut.efeitos["justificadas"], aut.efeitos["suprimidas"], aut.efeitos["dia_inteiro"],
            )
            if DIAS.intersection(cobertos) or ausencias_do_periodo(
                pessoa, SEG, DOM, para="folha",
            ).exists():
                rotulos.add("ausencia")

            etapa = "dia_da_jornada"
            dono = resultado.dia_da_jornada
            normais = [p for p in resultado.periodos if dono[id(p)] in DIAS]
            folgas = [p for p in resultado.periodos_ft if dono[id(p)] in DIAS]
            if folgas:
                rotulos.add("folga_trabalhada")
            periodos = normais + folgas
            dias_com_trabalho = {
                dono[id(p)] for p in periodos if p.minutos_trabalhados > 0
            }
            previstos = DIAS.intersection(aut.previstas)
            if grade is not None:
                previstos = {d for d, min_prev in grade.items() if min_prev} | {
                    d for d in previstos if grade[d] is None
                }
            if (any(p.turno_aberto for p in periodos)
                    or datas_anomalia_janela(resultado.anomalias, SEG, DOM)
                    or previstos - dias_com_trabalho - cobertos):
                rotulos.add("batida_incompleta")

            etapa = "base_e_he_diaria"
            if dias_teto:
                medida = medir_he(
                    pessoa, resultado,
                    [p for p in normais if dono[id(p)] in dias_teto],
                    [p for p in folgas if dono[id(p)] in dias_teto],
                    aut.contexto_por_periodo_ft,
                )
    except FALHAS_PESSOA as exc:
        if erro is None:
            erro = (etapa, type(exc).__name__)

    if erro is None and regime == "indeterminado":
        erro = ("regime_semanal_sem_resposta", "SemExcecao")
    return regime, rotulos, grade, medida, erro, erro_grade


def somar(grupo, medida, erro):
    grupo["pessoas"] += 1
    if erro is not None:
        grupo["nao_mediu"] += 1
    elif medida is None:
        grupo["fora_do_teto"] += 1
    else:
        h44, h42, misto = medida
        grupo["mediu"] += 1
        grupo["he44_min"] += h44
        grupo["he42_min"] += h42
        grupo["he_misto_min"] += misto
        grupo["delta_42_44_min"] += h42 - h44
        grupo["delta_misto_44_min"] += misto - h44
        grupo["passa_a_ter_he_42"] += int(h44 == 0 and h42 > 0)
        grupo["passa_a_ter_he_misto"] += int(h44 == 0 and misto > 0)


CAMPOS_HE = (
    "pessoas", "mediu", "nao_mediu", "fora_do_teto",
    "he44_min", "he42_min", "he_misto_min", "delta_42_44_min", "delta_misto_44_min",
    "passa_a_ter_he_42", "passa_a_ter_he_misto",
)
CAMPOS_GRADE = (
    "pessoas", "grade_determinada", "grade_indeterminada",
    "grade_acima_2520", "menos_de_dois_repousos",
)


def emitir(tabela, grupo, valores, campos):
    linha = {"tabela": tabela, "grupo": grupo}
    for campo in campos:
        valor = valores[campo]
        linha[campo] = round(float(valor), 6) if isinstance(valor, Fraction) else valor
    print(json.dumps(linha, ensure_ascii=False))


def executar():
    banco = connection.settings_dict
    if (not getattr(settings, "HASNER_SOMBRA", False)
            or banco["HOST"] != "sombra_db" or banco["NAME"] != "sombra"
            or banco["USER"] != "leitor" or connection.vendor != "postgresql"
            or connection.schema_name != "juliani" or connection.in_atomic_block):
        raise SystemExit("trava da sombra")
    if timezone.localdate() <= DOM:
        raise SystemExit("semana ainda aberta")

    por_regime = defaultdict(Counter)
    por_rotulo = {rotulo: Counter() for rotulo in ROTULOS}
    por_grade = defaultdict(Counter)
    falhas, falhas_grade, total = Counter(), Counter(), Counter()
    janelas = {}

    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_user, session_user, "
                       "current_setting('transaction_read_only')")
        if cursor.fetchone() != ("sombra", "leitor", "leitor", "on"):
            raise SystemExit("trava SQL da sombra")

        pessoas = universo_da_competencia(MES, ANO).select_related("empresa").order_by("pk")
        for n, pessoa in enumerate(pessoas.iterator(chunk_size=100), 1):
            if pessoa.empresa_id not in janelas:
                janelas[pessoa.empresa_id] = janela_fechamento(MES, ANO, pessoa.empresa)
            regime, rotulos, grade, medida, erro, erro_grade = sondar(
                pessoa, janelas[pessoa.empresa_id],
            )
            somar(total, medida, erro)
            somar(por_regime[regime], medida, erro)
            for rotulo in rotulos or {"sem_rotulo"}:
                somar(por_rotulo.setdefault(rotulo, Counter()), medida, erro)

            contagem_grade = por_grade[regime]
            contagem_grade["pessoas"] += 1
            if grade is None or any(valor is None for valor in grade.values()):
                contagem_grade["grade_indeterminada"] += 1
            else:
                contagem_grade["grade_determinada"] += 1
                contagem_grade["grade_acima_2520"] += int(sum(grade.values()) > 2520)
                contagem_grade["menos_de_dois_repousos"] += int(
                    sum(valor == 0 for valor in grade.values()) < 2
                )
            if erro is not None:
                falhas[(regime, *erro)] += 1
            if erro_grade is not None:
                falhas_grade[(regime, *erro_grade)] += 1
            if n % 50 == 0:
                print(f"progresso pessoas={n}", file=sys.stderr, flush=True)

    if (sum(g["pessoas"] for g in por_regime.values()) != total["pessoas"]
            or sum(falhas.values()) != total["nao_mediu"]
            or total["mediu"] + total["nao_mediu"] + total["fora_do_teto"] != total["pessoas"]):
        raise SystemExit("contagens do universo divergentes")

    print("SIMULACAO 30/11–06/12/2026 | HE semanal adicional | sem valor devido")
    for regime, grupo in sorted(por_regime.items()):
        emitir("por_regime", regime, grupo, CAMPOS_HE)
    for rotulo, grupo in sorted(por_rotulo.items()):
        emitir("por_rotulo", rotulo, grupo, CAMPOS_HE)
    emitir("total", "universo", total, CAMPOS_HE)
    for regime, grupo in sorted(por_grade.items()):
        emitir("grade_por_regime", regime, grupo, CAMPOS_GRADE)
    for tabela, contagem in (("nao_mediu", falhas), ("falha_grade", falhas_grade)):
        for (regime, motivo, excecao), pessoas in sorted(contagem.items()):
            print(json.dumps({
                "tabela": tabela, "regime": regime, "motivo": motivo,
                "excecao": excecao, "pessoas": pessoas,
            }, ensure_ascii=False))


logging.disable(logging.CRITICAL)
executar()
```

## 17/12 17:55 · sessao 3da2b9195fe8 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: alinhar texto e botão ao estado vigente e preservar a resposta devida na própria data | onde: app/folha/portas_retencao.py:259

**1. A orientação ainda escapa da tranca e da entrega.** Na lavra, as duas guardas funcionam para o estado lido. Na gaveta, reproduzi em memória três resultados: após trancar, o detalhe diz “Competência trancada” e o botão some, mas o resumo ainda manda definir a folga. Se o colaborador também se tornou isento, o C19 devolve `isento_ponto` antes de chegar à tranca e o botão reaparece. Se a empresa exporta depois da foto, sem trancar, o botão continua disponível até a relavra. A exportação admite retidos e registra o TXT em um ato distinto da tranca. `app/folha/fora_da_folha.py:228`, `app/folha/fora_da_folha.py:266`, `app/folha/portas_retencao.py:283`, `app/folha/retrato_folha.py:1066`, `app/folha/retrato_folha.py:1130`, `app/chamados/services/tarefa_do_dia.py:229`, `app/folha/views.py:228`, `app/folha/views.py:266`, `app/ponto/services/fechamento.py:1770`

**2. Uma folga pode esconder uma resposta devida na mesma data.** O C19 publica `fio='colab'` quando há pergunta pendente no app com ação `RESPONDER`. A lavra conserva esse fio, mas a gaveta exclui toda data com `folga_do_mes` da lista de respostas. Reproduzi a saída com a própria fixture do BO, que grava `fio='colab'` no mesmo dia e exige que o resumo omita a resposta. Isso suprime na gaveta o que a L-129 atribui ao colaborador. Ocorrência em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:821`, `app/chamados/services/tarefa_do_dia.py:846`, `app/folha/portas_retencao.py:259`, `app/folha/retrato_folha.py:1073`, `app/folha/tests/test_bo_deise_destrava.py:86`, `app/folha/tests/test_bo_deise_destrava.py:242`, `app/docs/LEIS.md:151`

### 0. Os cinco bloqueios da c4

| Bloqueio de `x_b` | Veredito |
|---|---|
| Tranca e competência entregue | Parcial. A lavra filtra o estado lido naquele momento. A abertura ainda apresenta os casos do bloqueio 1. A checagem da entrega também antecede o `update_or_create`, então uma exportação concorrente pode se intercalar entre a leitura e a gravação da projeção. `app/folha/fora_da_folha.py:224`, `app/folha/fora_da_folha.py:266`, `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/folha/management/commands/lavrar_retrato_folha.py:77` |
| Linha mista e “Sem porta” | Curado no caso da c4, com folga, resposta e validação em datas distintas. A lavra exclui a data orientada de `dias_sem_porta` e `dias_sem_leitura`, e o resumo reúne os rótulos visíveis sem repetir. Restam as duas divergências acima. `app/folha/fora_da_folha.py:270`, `app/folha/retrato_folha.py:1130`, `app/folha/tests/test_bo_deise_destrava.py:276` |
| `limbo_id` de outro vínculo | Curado. O registro leva a classificação e o endereço do Plano. A lavra dispensa a consulta de pais do LIMBO. `app/escala/services/cadastro_realidade.py:231`, `app/folha/portas_retencao.py:298`, `app/folha/tests/test_bo_deise_destrava.py:389` |
| Consulta por vínculo e mês | Curado. A carga lê meses civis inteiros. Para o mesmo estado do cadastro, o lote e o avulso verificam a mesma existência de `FolgaDia` por vínculo, ano e mês, inclusive se a única folga estiver fora da janela da folha. Sem `folgas`, mantém-se o `.exists()` anterior, inclusive para os chamadores que fornecem seu próprio juiz de vínculo. `app/escala/alimentacao.py:83`, `app/escala/models.py:1380`, `app/ponto/supra_juiz.py:212`, `app/ponto/services/cartorio.py:1318` |
| Dublê da c2 | Curado no ponto pedido. Os testes dublam `_carga_do_cadastro` e executam a seleção real, com asserção de que a carga foi pedida. O dublê ainda fixa o veredito diário como `False`, portanto esses testes deixam passar defeitos internos da carga. O BO cobre parte disso com o método real do vínculo e repositórios em memória. `app/folha/tests/test_os6_botao_do_dia.py:19`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:149`, `app/folha/tests/test_bo_deise_destrava.py:56`, `app/folha/tests/test_bo_deise_destrava.py:105` |

**Foto com as duas marcas.** A base nunca escreveu `folga_do_mes` e a candidata grava a orientação excluindo as duas marcas. Sob a premissa de que a obra nunca pousou, a limpeza em `linha_do_colab` é ramo morto para o acervo e deve sair. O teste fabrica essa foto com `append`. Existência em produção [nao verificado]. `x_1_diff.txt:1`, `app/folha/fora_da_folha.py:266`, `app/folha/retrato_folha.py:987`, `app/folha/tests/test_bo_deise_destrava.py:372`

**0b. Janela da c7.** Todo dia que pode receber orientação pertence ao período da folha. O retentor percorre esse período, com limites de admissão e demissão, e `_cg` usa o mesmo período, ampliado se houver turnos de férias na borda. Com corte 21, 30/10 pertence à folha de novembro. Uma folga em 01/10 pode resolver o cadastro de outubro sem que 01/10 precise entrar na carga da tarefa. No caminho real, um dia fora da carga falharia antes em `tarefa()`. Se o colaborador sumisse entre a seleção e a recarga, `grade()` acessaria `_cadastro[cid]` antes do novo leitor. Nenhum caso normal alcançando o novo `ValueError` foi demonstrado. Se uma exceção escapar, o comando interrompe a rodada e preserva as fotos já gravadas nas iterações anteriores. `app/ponto/janelas.py:22`, `app/folha/export.py:1394`, `app/folha/export.py:1429`, `app/folha/fora_da_folha.py:150`, `app/folha/fora_da_folha.py:235`, `app/folha/fora_da_folha.py:258`, `app/chamados/services/tarefa_do_dia.py:687`, `app/chamados/services/tarefa_do_dia.py:708`, `app/folha/management/commands/lavrar_retrato_folha.py:57`

**0c. Dublês.** Nenhum outro dublê alcançável ficou de fora no censo conferido. O BO já responde a `dia_trancado`. Os dublês OS6 com indefinida fixam folga definida ou exercitam só a tarefa. O outro caminho de `relavra_retrato` usa a carga real do col265 e motivo `espelho_cobrado`. A c8 corrige o `AttributeError` do col476, mas seu dublê avulso dispensa os limites da carga. `app/folha/tests/test_bo_deise_destrava.py:153`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:162`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`, `app/chamados/tests/test_raiz_disputa_acervo.py:442`, `app/folha/tests/test_raiz_disputa_col476.py:123`

### 1–7. Cadastro, leitores e custo

1. **Origem.** A seleção exige `espelho_indefinida`, exclui `PARCIAL_SEM_PERIODO` e só publica após `folga_nao_definida` e o `CADASTRO` do L-099. A comparação com o avulso vale para o veredito cadastral das datas candidatas, pois ambos usam o vínculo da data e `_insumos_do_vinculo`. A geradora só vale na própria vigência, inclusive na troca no meio do mês. Sem vínculo, o sinal de folga é falso. Desligado sai antes da seleção. Afastado passa pelo retentor, conforme o veredito e os protestos da célula. `app/escala/services/cadastro_realidade.py:215`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/escala/alimentacao.py:276`, `app/ponto/supra_juiz.py:191`, `app/ponto/supra_juiz.py:212`, `app/folha/export.py:1341`, `app/folha/export.py:1408`
2. **Leitores.** A gaveta e a sonda de botões mudam. A sonda muda a distribuição dos estados, com o mesmo universo de datas. O PDF do Retrato usa LED, motivos e dias. O PDF de retidos e o vigia do fio usam o universo anterior à publicação. O vigia de retido calado lê o dono mensal. Barra, legenda e app seguem suas fontes. A sonda do dossiê que chama `o_que_fazer` sem botões recebe o resumo novo. “Pacote” distinto do PDF e do `simular_folha` [nao verificado]. `app/colaboradores/views.py:1074`, `app/folha/management/commands/sondar_botoes_do_retrato.py:54`, `app/folha/views_retrato.py:437`, `app/folha/views.py:845`, `app/chamados/services/vigia_fio.py:584`, `app/folha/vigia_retido_calado.py:77`, `app/folha/retrato_folha.py:149`, `app/folha/retrato_folha.py:1171`, `app/chamados/services/pergunta_no_app.py:121`, `x_sonda.py:112`
3. **Hash e dinheiro.** A chave muda o JSON do Retrato. Status, fio, dono mensal, TXT, hash e cálculo financeiro continuam nas fontes que já usavam. O `simular_folha` compara TXT e dados de retenção. `--apply` atualiza a foto da mesma empresa e competência mesmo que só a chave mude, sem criar outra versão para comparação. `app/folha/fora_da_folha.py:274`, `app/folha/retrato_folha.py:1264`, `app/folha/export.py:768`, `app/folha/management/commands/simular_folha.py:202`, `app/folha/management/commands/lavrar_retrato_folha.py:77`
4. **Foto antiga e correção posterior.** Sem a chave, vale o caminho anterior. A orientação vem da foto, enquanto a gaveta consulta a tarefa vigente para o destino. Confirmei em memória que cadastrar a folga mantém a instrução e o link da foto antiga e que a relavra retira a chave. A rodada automática cobre a competência atual e a anterior. Fora delas, a atualização depende de relavra explícita. Prazo efetivo em produção [nao verificado]. `app/folha/retrato_folha.py:1046`, `app/folha/retrato_folha.py:1136`, `app/folha/portas_retencao.py:274`, `app/folha/tests/test_bo_deise_destrava.py:435`, `app/folha/retrato_folha.py:1417`, `app/config/crons.py:1769`
5. **Consistência por data.** Na linha mista testada, folga, resposta e validação ficam nas respectivas datas, com um estado por data e resumo sem duplicatas. O contador geral conserva o universo. A igualdade entre instrução, estado e botão cai nos dois bloqueios. `app/folha/tests/test_bo_deise_destrava.py:276`, `app/folha/tests/test_bo_deise_destrava.py:355`, `app/folha/management/commands/sondar_botoes_do_retrato.py:72`
6. **Permissão e dados.** O link novo da gaveta exige `ver_escalas` e `editar_escalas`. O DP sem edição recebe encaminhamento. O hub já oferece um caminho de leitura para quem tem acesso ao hub e `ver_escalas`, e os POSTs exigem edição. A chave acrescenta classificação, data e endereço com empresa, mês e ano, sem nome, CPF ou ID de chamado. `app/colaboradores/views.py:991`, `app/folha/retrato_folha.py:1064`, `app/templates/core/config/hub.html:49`, `app/escala/views_plano_folgas.py:35`, `app/escala/views_plano_folgas.py:133`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:1097`
7. **Custo por rodada.** Some, por empresa e competência, **0** sem candidatas. Com candidatas, **2–3** para células e vínculos, **+1** de folgas quando há vínculos carregados e **+1–2** de entrega se o juiz encontra folga indefinida. São até **6** por empresa e competência, nenhuma consulta nova por pessoa, e nenhuma para o novo leitor da tranca. Total observado na frota [nao verificado]. `app/escala/services/cadastro_realidade.py:197`, `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:149`, `app/folha/export.py:697`, `app/folha/models.py:203`, `app/chamados/services/tarefa_do_dia.py:708`

### 8–9. Provas e fila

- **REDs.** Os 12 blobs da cópia batem com o diff fornecido. A identidade do commit [nao verificado]. Rodei em memória os 16 testes do BO e 31 casos de OS6 e do selo L-129, com `unittest.TestCase` no lugar de `django.test.SimpleTestCase` no selo. O `x_9` registra 3.085 testes verdes e mutantes específicos para as duas trancas, exportada na lavra, resumo, duplicata, vínculo, mês, LIMBO, lote e dublê. O mutante amplo mistura falhas e erros, portanto o motivo exato de cada RED individual [nao verificado]. Django e col476 integral nesta cópia [nao verificado]. `x_1_diff.txt:1`, `x_9_red.txt:1`, `x_9_red.txt:40`, `x_9_red.txt:60`, `app/folha/tests/test_bo_deise_destrava.py:81`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:77`
- **Casos que faltam.** Cobrar o resumo junto com o botão após trancar, a tranca mascarada por isenção, a entrega posterior à foto e `RESPONDER` junto com folga no mesmo dia. Falta também ligar o retentor à carga real num corte de mês e provar a borda superior do mês civil com a única folga após o fim da janela. Hoje o teste do `ValueError` chama o método isolado e o teste de mês parcial cobre o dia 1. `app/folha/tests/test_bo_deise_destrava.py:313`, `app/folha/tests/test_bo_deise_destrava.py:345`, `app/folha/tests/test_bo_deise_destrava.py:396`, `app/folha/tests/test_raiz_disputa_col476.py:128`
- **Fila 2, da base.** `classificar_export` ainda usa um relógio próprio no caminho sem borda, e os carregadores já repetiam a composição de células, geradoras e vínculos. A obra reutiliza o juiz cadastral e conserva o significado de `fio` e `dono`. Os bloqueios novos estão na leitura da orientação e na coerência da UI. `app/folha/fora_da_folha.py:141`, `app/folha/export.py:1394`, `app/escala/services/cadastro_realidade.py:186`, `app/escala/alimentacao.py:365`, `app/folha/retrato_folha.py:1286`

## 17/12 17:53 · sessao a4a2176d28ff · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: impedir a dupla apuração e separar falha de carga de falha do motor | onde: app/ponto/services/fechamento.py:297

## BLOQUEIO

1. **O vínculo que aparece só no pad saiu da lista julgada. A dupla apuração apontada no mesmo item do x_4 continua.** Refeito o caso do laudo, o inativo sem `data_fim`, citado só pela célula de `ini−1`, fica fora da consulta ordinária e do `mais=`. Com uma célula sem geradora dentro da janela e nenhum outro candidato, o par de 08h–10h fica sem apuração. O x_9 registra falha do teste ao restaurar as geradoras do pad. `app/escala/alimentacao.py:150`, `app/ponto/services/esmeril_espelho.py:123`, `app/ponto/services/esmeril_espelho.py:190`, `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `x_9_red.txt:2`

   O outro contraexemplo ainda passa. Considere dois vínculos 6x1 de mesma régua, com inícios distintos, ambos cobrindo a janela, dois dias de trabalho com a mesma HE e células sem geradora. `_dono_do_dia` fica vazio. Cada fatia recebe os dois pares, a composição concatena quatro períodos e A6 conta quatro ocorrências em dois dias. Na main, o Esmeril rodava um motor para o vínculo escolhido no fim e ficava abaixo do limiar. O defeito já estava no apurador da folha e a volta o trouxe para o diagnóstico do Esmeril. A lavra pode publicar esse A6 indevido. Ocorrência na frota [nao verificado]. `app/escala/models.py:1143`, `app/escala/models.py:1831`, `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:297`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:394`, `app/ponto/services/fechamento.py:423`, `app/ponto/services/esmeril_espelho.py:87`, `app/ponto/services/esmeril_espelho.py:351`, anexo `x_1_diff.patch`

2. **Feriados e ausências propagam erro. A carga interna da borda ainda pode apagar A1/A6 da janela inteira.** Refeito o caso do x_4, uma falha nas cargas iniciais sai da função. Uma falha em `calcular_mes` preserva A5 no teste e emite um `WARNING` por chamada, com ID, período e classe da exceção. O `try` também cobre a consulta de `escalas_do_dia` na borda, a preparação das atas e a composição. Contraexemplo pelo fluxo: a primeira fatia já tem três ocorrências de A1, e a consulta do dono de `fim+1` falha ao preparar a segunda. `apurar_por_fatia` sai sem devolver o composto, o Esmeril avisa e publica a janela sem A1. A consulta de borda por essa porta é nova no Esmeril em relação à main. O aviso da c5 tornou a perda visível no logger. Ocorrência em produção [nao verificado]. `app/ponto/services/esmeril_espelho.py:194`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:358`, `app/ponto/services/fechamento.py:404`, `app/ponto/services/fechamento.py:423`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, anexo `x_1_diff.patch`

**O bloqueio das folgas foi curado.** Na janela de 03 a 07/12, com 03, 05 e 07 sem célula, a busca sob demanda acha 30/11 como a folga mais próxima. As distâncias de 3, 5 e 7 dias classificam os três como trabalho. O mapa mensal da c3 começava em 01/12, achava 29/12 e classificava os três como folga, levando os períodos para `periodos_ft`, fora de A1/A6. O teste compara as duas classificações pelo método real do vínculo e o x_9 registra que restaurar o mapa derruba o caso. `app/escala/alimentacao.py:93`, `app/escala/models.py:1490`, `app/ponto/motor_calculo_v2.py:2776`, `app/ponto/services/esmeril_espelho.py:219`, `app/ponto/tests/test_esmeril_regua_por_dia.py:225`, `x_9_red.txt:9`

## Carga do Esmeril e da folha

| Campo | Comparação para o mesmo `ini…fim` |
|---|---|
| Vínculos candidatos | Mesmo carregador, mesma ordem por início e mesmo `mais=` das geradoras da janela individual. A sobreposição do bloqueio está na distribuição de dias pelas fatias. `app/ponto/services/esmeril_espelho.py:190`, `app/ponto/services/fechamento.py:865`, `app/ponto/services/fechamento.py:297` |
| Células | Esmeril carrega uma pessoa em `ini−2…fim+1` e recorta a entrada das fatias. A folha fornece o envelope da frota. Os mapas de DNA e atas entregues ao motor têm alcances diferentes e podem mudar o pareamento. Uma divergência resultante em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/turnos.py:1861`, `app/ponto/services/fechamento.py:814`, `app/ponto/services/fechamento.py:961`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:970` |
| Bordas da geometria | **O vínculo novo fica só na geometria.** `carregar_dono` consulta candidatos locais em `ini−1` e `fim+1` e guarda o dono em `donos_dos_turnos`. O laço de fatias continua percorrendo `escalas`. A folha pode buscar a célula da borda que faltou no envelope. O Esmeril já fornece o mapa do pad. O vínculo pode mudar a atribuição de um par na virada. `app/ponto/services/fechamento.py:262`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:358` |
| Feriados | Mesmo juiz pelo município do posto do vínculo do dia. O Esmeril carrega linhas para `ini−1…fim+1` por pessoa. A folha reaproveita as linhas do envelope ampliado e pode resolver as pontas sem célula. A dobra pode mudar A6 quando muda o feriado atribuído à jornada. Divergência entre as duas cargas em uma jornada concreta [nao verificado]. `app/ponto/services/esmeril_espelho.py:197`, `app/ponto/services/fechamento.py:804`, `app/ponto/services/fechamento.py:859`, `app/core/feriados.py:150`, `app/ponto/motor_calculo_v2.py:2002` |
| Ausências | Mesma cobertura `para='folha'` para o abono integral que zera atraso e antecipada. A folha também fornece justificativas e previstos com supressões. Justificativas entram no DSR. Os previstos podem interferir no fallback de folga semanal. Mudança em A1/A6 por esse fallback [nao verificado]. `app/ponto/turnos.py:2827`, `app/ponto/services/fechamento.py:894`, `app/ponto/services/fechamento.py:940`, `app/ponto/motor_calculo_v2.py:1070`, `app/ponto/motor_calculo_v2.py:1187`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2874` |
| Folgas | Ambos consultam sob demanda. A folha também percorre os dias da fatia para montar os previstos. O contraexemplo de dezembro tem a mesma classificação pelos dois caminhos. `app/ponto/services/esmeril_espelho.py:200`, `app/ponto/services/fechamento.py:940`, `app/ponto/motor_calculo_v2.py:907`, `app/ponto/tests/test_esmeril_regua_por_dia.py:237` |
| Batidas | Ambos excluem retratadas, carregam um dia civil de cada lado e aplicam o mesmo recorte por fatia. O Esmeril inclui as frações após `23:59:59` no último dia do pad. Efeito dessa fração em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:193`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3014`, `app/ponto/services/fechamento.py:394` |

## Custo e regressões

**SQL de `FolgaDia` por pessoa na lavra.** Na c3, o mapa custava **1 consulta** quando alcançava a carga do motor e **0** nas saídas anteriores. Na c5, cada chamada ao juiz custa **0** com célula, **1** sem foto no mês, **2** com foto quando a decisão termina na data exata ou no ciclo, e **4** quando precisa buscar as folgas anterior e posterior. No caso de dezembro são **12 consultas só para classificar os três pares**. Previsto, intervalo e banco de horas comercial podem fazer outras chamadas. A main já consultava sob demanda. Total por pessoa e multiplicação efetiva na frota [nao verificado]. `app/escala/alimentacao.py:83`, `app/escala/models.py:1226`, `app/escala/models.py:1425`, `app/escala/models.py:1448`, `app/escala/models.py:1495`, `app/ponto/motor_calculo_v2.py:1425`, `app/ponto/motor_calculo_v2.py:1499`, `app/ponto/motor_calculo_v2.py:3743`, `app/ponto/services/esmeril_espelho.py:259`, anexos `x_1_diff.patch` e `x_4_laudo_c3.md`

- **A5, A9 e `so_escala`.** A5 e a medida de órfãs continuam lendo a ata das células da janela. A9 usa `ausencia_id` e pelo menos duas batidas nos mesmos turnos. `so_escala` conserva a consulta direta e sai antes das cargas de A1/A6. O teste da falha no motor confirma A5. Execução específica de A9 e `so_escala` na c5 [nao verificado]. `app/escala/models.py:1975`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:155`, `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/tests/test_esmeril_regua_por_dia.py:269`
- **Encerrado, LIMBO e intermitente.** O encerrado dentro da janela pode gerar A1/A6 na sua vigência. O encerrado antes dela tem a fatia pulada. A frota exige vínculo vigente hoje. A11 continua consultando LIMBO no fim antes da saída sem células. A fatia intermitente usa `MotorIntermitente`, com teste que cobra a classe, os três pares e ausência de períodos de folga trabalhada. Nenhuma regressão específica da mudança de aviso apareceu nesses caminhos. `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:314`, `app/colaboradores/queries.py:62`, `app/ponto/services/esmeril_espelho.py:116`, `app/ponto/motor_calculo_v2.py:3951`, `app/ponto/tests/test_esmeril_regua_por_dia.py:296`, anexo `x_3_entrega.md`

## Testes e mutantes [nao verificado]

| Caso | O que o teste cobra | [nao verificado]
|---|---|
| Tipos distintos, mesma régua com fases distintas e CCT no corte | Tipos e períodos corretos mesmo quando A6 coincide com a main, A1 agregada entre fases e data inicial de cada fatia. A troca de CCT é simulada. `app/ponto/tests/test_esmeril_regua_por_dia.py:80`, `app/ponto/tests/test_esmeril_regua_por_dia.py:160`, `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:184` |
| Virada na pausa e buraco de vínculo | Um período de 660 min no vínculo antigo e zero períodos para o par no buraco. Conferir só A1/A6 vazios deixaria passar os dois defeitos. `app/ponto/tests/test_esmeril_regua_por_dia.py:195`, `app/ponto/tests/test_esmeril_regua_por_dia.py:205` |
| Geradora só no pad e folga fora do pad | O x_9 registra falha nos dois testes ao restaurar as cargas antigas. O primeiro cobra ausência de período. O segundo cobra classificação igual à consulta direta. `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `app/ponto/tests/test_esmeril_regua_por_dia.py:225`, `x_9_red.txt:2`, `x_9_red.txt:9` |
| Erros de carga e aviso | Sem aviso caem o `assertLogs` e o selo do `except: pass`. Com nome no aviso, o teste cobra a ausência do nome. Ao mover as cargas para dentro do `try`, o x_9 registra duas falhas, coerentes com os dois `assertRaises`. O trecho fornecido omite os tracebacks das asserções. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_esmeril_regua_por_dia.py:277`, `app/ponto/tests/test_esmeril_regua_por_dia.py:281`, `app/ponto/tests/test_contract_no_except_pass.py:73`, `x_9_red.txt:4`, `x_9_red.txt:11` |
| Vínculo único e intermitente | Vínculo único é controle de A6 e dos 480 min. No intermitente, rodar o tipo final em todos os dias quebra o contrato de classe e de períodos. `app/ponto/tests/test_esmeril_regua_por_dia.py:285`, `app/ponto/tests/test_esmeril_regua_por_dia.py:296`, anexo `x_4_laudo_c3.md` |

## FILA

1. **Data e recorrência.** A1/A6 publicam a data civil da entrada. A6 conta períodos com repetição da data, regra herdada da main. A duplicação do mesmo par por duas fatias é o bloqueio acima. `app/ponto/services/esmeril_espelho.py:83`, `app/ponto/services/fechamento.py:434`, `app/docs/LEIS.md:119`, anexo `x_1_diff.patch`
2. **Último segundo.** A diferença de microssegundos no fim do pad já existia. Efeito em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:196`, `app/ponto/janelas.py:18`, anexo `x_1_diff.patch`
3. **Janela sem células.** O Esmeril mantém a saída anterior às cargas do motor quando a janela inteira está sem célula. A folha chama o apurador com os candidatos e as batidas que carregou. `app/ponto/services/esmeril_espelho.py:125`, `app/ponto/services/fechamento.py:965`, anexo `x_1_diff.patch`
4. **Custo da lavra.** O total de SQL por pessoa e o tempo na frota continuam [nao verificado]. O x_9 dá tempo de suítes com 69 testes na candidata e 65 nos mutantes. `app/ponto/services/esmeril_espelho.py:265`, `x_9_red.txt:1`
5. **Cobertura dos dublês.** Faltou desligar `carregar_bordas_da_geometria` num caso positivo em que um vínculo exclusivo de `ini−1` ou `fim+1` é necessário para acertar o par. O teste negativo atual sai antes de chamar o apurador. Faltou também retirar o feriado municipal mantendo as fatias. A fixture fornece feriados vazios, simula CCT e substitui `turnos_do_colab`, então pode esconder defeitos de praça, cadastro CCT e integração com A9. Para os bloqueios, faltam casos de duas vigências sem dono e de falha na carga da borda depois de uma fatia válida. `app/ponto/tests/test_esmeril_regua_por_dia.py:80`, `app/ponto/tests/test_esmeril_regua_por_dia.py:95`, `app/ponto/tests/test_esmeril_regua_por_dia.py:195`, `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`

Execução independente dos testes, identidade Git do hash e alcance em produção [nao verificado]. [nao verificado]

## 17/12 17:51 · sessao 2cfac035db7a · EC141-PA9-PA10-1112-1250 · verificador · origem=Code

RESUMO: verde | proximo: colher cad1 e aguardar o pouso da INTERVALO para o cálculo | onde: app/docs/BACKLOG.md:2009

O aval fecha PA9 e PA10 sem contrariar a regra viva. O laudo de 08:15 segurava somente o pouso que ativasse a liquidação e a exportação correspondentes. A resposta está registrada em `app/docs/PROMPTS.md:3751`, `app/docs/RELATO.md:2114` e `app/docs/BACKLOG.md:2010`. `x_aval.txt:1` · `x_motor_0815.md:24–25`

**Conferência**

- **PA9.** O fechamento soma e arredonda as horas, e `montar_linha_10` serializa a quantidade de HE em centésimos de hora. O divisor local está arquivado e sem leitor. Isso é compatível com o aval, que deixa a valoração no Domínio e manda o DP trocar **Horas mês para 210**, com vigência em **16/12/2026**, antes de calcular dezembro. O aval aceita o pagamento a maior se o Domínio usar 210 para a HE de 1–15/12. A publicação do procedimento, a proporcionalização efetiva, a troca pelo DP e o valor pago estão [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:431–433` · `app/ponto/services/fechamento.py:1188–1193` · `app/folha/export.py:34–45` · `app/folha/export.py:843–850` · `app/core/views_config.py:458–466` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:40–44`
- **PA10.** A L-026 existe na linha **77**. Os cinco métodos citados nela existem. `corte_da_empresa` lê `Empresa.dia_inicio_competencia`, e as janelas usam esse corte. Com corte 21, a comp 12 vai de **21/11 a 20/12**, e a seguinte é **01/2027**. A emissão única com origem dezembro vem do aval. A L-085 mantém inteiro na comp 12 o plantão iniciado em 20/12, mesmo com saída em 21/12. A vedação ao TXT de reposição consta do próprio aval e é compatível com o corte ESPELHO-ONLINE de **03/12**. A atribuição específica a **27/11** fica [nao verificado]. `x_aval.txt:1` · `app/docs/LEIS.md:77` · `app/docs/LEIS.md:119` · `app/ponto/janelas.py:22–84` · `app/docs/CORTES.md:382` · `app/docs/CORTES.md:678`
- **Guarda e escopo.** A guarda da cópia inclui **09/2026**, e sua proteção por empresa usa o K6, `competencia_entregue`. A permissão geral da L-113 fora da guarda convive com a proibição específica da EC141 de tocar **qualquer competência exportada**. O `!` anterior autoriza o motor no escopo do dossiê v3. `x_aval.txt:1` · `app/ponto/services/fechamento.py:39–45` · `app/ponto/services/fechamento.py:1867–1879` · `app/folha/export.py:668–706` · `app/docs/LEIS.md:160–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39` · `app/docs/PROMPTS.md:3651` · `app/docs/PROMPTS.md:3733` · `CLAUDE.md:189–192`

**Para a construção**

- **Exige:** carga por vigência com leitor, HE em horas no TXT e preservação dos minutos por fase e origem até a fronteira da folha. Na PA10, lançar o saldo conhecido após o dia 20 **uma vez em 01/2027**, com origem dezembro, e provar emissão única em reprocessamento pela bateria de cálculo. O formato operacional da marca de origem está [nao verificado]. `x_aval.txt:1` · `x_motor_0815.md:24–25` · `app/docs/LEIS.md:64` · `app/docs/LEIS.md:138` · `.claude/skills/validacao-do-calculo/SKILL.md:11–16`
- **Proíbe:** pôr divisor ou valor em reais no motor ou no TXT, emitir TXT de reposição, duplicar o saldo, cravar a data no motor, criar lei e mexer na guardada 09/2026 ou em qualquer competência exportada. `x_aval.txt:1` · `app/docs/PROMPTS.md:3651` · `app/docs/PROMPTS.md:3733` · `app/docs/PROMPTS.md:3751`

**Fila e linhas atuais.** A PAR saiu da trava. A Ordem Viva está no `app/docs/BACKLOG.md:2009`, e a linha da obra está em `app/docs/BACKLOG.md:2010`. O retrato fornecido registra o despacho de **cad1** para cadastro e leitor em `regua_para`, com pouso junto do cálculo após a INTERVALO. O estado efetivo do construtor e do pouso está [nao verificado]. Na cópia, os registros do laudo e da resposta estão em `app/docs/RELATO.md:2018` e `app/docs/RELATO.md:2114`. `app/docs/CORTES.md:691–692` · `x_registros.txt` (trecho `app/docs/RELATO.md:9347` e `app/docs/RELATO.md:9352`)

Usei o literal fornecido em `x_aval.txt:1`. O literal sob `logs/` e a identidade Git da cópia estão [nao verificado].

## 17/12 17:46 · sessao b277fa363a1e · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: achado | proximo: recortar A sobre a main pós-E e provar guarda, trava da fila e volta | onde: app/chamados/reconciliador.py:2074

A parte A cabe sobre a main com o outbox, o escritor mensal e diário e o juiz de entrega que já existem. O transplante literal da c95 deixa duas brechas. O pedido `relavra` recalcula a competência pela data e só o ramo de cadastro consulta `competencia_entregue` antes de chamar o escritor. Fora das chaves de `GUARDA_COMPETENCIA`, o escritor pode gravar e pautar o DP depois. Além disso, um pedido mensal sem célula pode suprimir a emissão de prazo porque o vigia agrupa pelo par colaborador/data. `app/chamados/reconciliador.py:2068` `app/ponto/services/fechamento.py:1135` `app/ponto/services/fechamento.py:1216` `app/ponto/services/vigia_de_hora.py:108`

Usei a c95 fornecida e a cópia de `763d2aefc` indicada como main no molde. As linhas do **CENSO FECHADO** são dessa main. O blob anterior de `celula.py` em x_4 difere do arquivo da main, que já tem `_rabo_no_commit` e `_trocar_plantao`. O HEAD pós-E, os diffs das cópias nomeadas em x_3, o catálogo dos tenants e os resultados de testes desta leitura ficam [nao verificado]. `app/ponto/portas/celula.py:778` `app/ponto/portas/celula.py:833` na main.

## 1. Corte de x_4 por função

| Arquivo | Entra em A | Sai de A |
|---|---|---|
| `app/chamados/models.py` | `PerguntaDisputa.acordar_celulas` carrega os campos da identidade pelos dois caminhos, FK e colaborador/data, se o evento desse emissor for envelopado. Preserva a invalidação do cache CSF. `app/chamados/models.py:3903` | O retorno antecipado é dispensável para o contrato de entrega. `app/chamados/models.py:3911` |
| `app/chamados/reconciliador.py` | `_UnidadeCelula`, `unidade_da_lavra`, `_origens_da_celula`, `_publicacoes_da_foto`, `_origens_admitidas`, `_erro_da_origem_esgotada`, `_efeito_da_lavra`, `eventos_pendentes`, `consumir_eventos_celula`, `_consumir_unidade_celula`, `_vinculo_da_lavra`, `_pedido_financeiro` e o ramo de relavra e legado de `_consumir_recalculo_da_regen`. Nos chamadores, fica o vínculo entre a foto admitida, o efeito e a falha que impede a baixa. Isso alcança as duas retratações por absolvição, as cobranças do lote, as órfãs, a premissa morta e o lastro. `app/chamados/reconciliador.py:53` `app/chamados/reconciliador.py:776` `app/chamados/reconciliador.py:1252` `app/chamados/reconciliador.py:1422` `app/chamados/reconciliador.py:1588` `app/chamados/reconciliador.py:1676` `app/chamados/reconciliador.py:1947` `app/chamados/reconciliador.py:2025` `app/chamados/reconciliador.py:2145` `app/chamados/reconciliador.py:2187` `app/chamados/reconciliador.py:2266` | Cadastro e sua recuperação de recusados são B. Estoque, selos e `falhas_estoque` são D. `pedidos_ids`, `decisoes`, `_registrar_destino` e a coleta de guardas para a sonda são instrumentação de E. Em `retratar_premissa_morta_colab`, `chamados_ids` só entra se sustentar a chamada do signal **dentro da unidade de A**. `app/chamados/reconciliador.py:1668` `app/chamados/reconciliador.py:1713` `app/chamados/reconciliador.py:1984` `app/chamados/reconciliador.py:2000` `app/chamados/reconciliador.py:2016` `app/chamados/signals.py:406` |
| `app/chamados/veredito_lavrado.py` | Em `perguntas_da_relavra_do_destino` e `lavrar`, carregar e registrar falhas de consulta, juiz e escrita de S2 na unidade antes da baixa. O chamador já tem um `engolir`, então só relançar dentro de `lavrar` deixa uma lacuna. `app/chamados/veredito_lavrado.py:254` `app/chamados/veredito_lavrado.py:273` `app/chamados/models.py:326` | O modo estrito explícito já pertence ao contrato usado pelo backfill. O backfill e sua operação são D. `app/chamados/management/commands/backfill_fio_morto_e4b.py:459` |
| `app/escala/models.py` e migration | `EventoCelula.celula_id` anulável e `0046` sobre `0045`. O envelope e os dois carimbos reaproveitam as colunas existentes. `app/escala/models.py:1987` `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8` `app/escala/migrations/0046_eventocelula_sem_celula.py:5` | O comentário do modelo precisa descrever o envelope realmente aceito. Na c95, cadastro traz empresa e competência, enquanto a relavra grava a competência e o consumidor a recalcula pela data. `app/escala/models.py:2007` `app/ponto/portas/celula.py:1250` `app/chamados/reconciliador.py:2068` |
| `app/ponto/portas/celula.py` | `identidade_da_conexao`, `identidade_da_lavra`, `emitir_evento_celula`, `_autoria_do_pedido_recalculo`, `_entregar_relavra`, `salvar_e_emitir` e a marca de publicação em `_emitir_eventos_das_folgas_reescritas`. De `invalidar_mensal_da_frota`, `frota_mensal_do` e `_o_chao_do_dia_mudou`, ficam a coleta dos dias e o vínculo com a origem dentro do ato admitido. De `regenerar_celulas_vinculo` e `editar_dia`, ficam as chamadas necessárias para publicar pelas portas existentes. `_emitir_pedido_recalculo` conserva o contrato da regeneração já presente na main. `app/ponto/portas/celula.py:123` `app/ponto/portas/celula.py:135` `app/ponto/portas/celula.py:444` `app/ponto/portas/celula.py:537` `app/ponto/portas/celula.py:837` `app/ponto/portas/celula.py:1162` `app/ponto/portas/celula.py:1199` `app/ponto/portas/celula.py:1219` `app/ponto/portas/celula.py:1325` | `no_outbox`/`fato_novo`, `alvos_dos_pedidos_recalculo` e `emitir_pedidos_recalculo` para cadastro são B. Parâmetros de evidência e selos do emissor são D. `_decidir_regeneracao`, `prever_regeneracao_vinculo` e as funções de faixa extraídas para compartilhar com a previsão pertencem ao recorte B/E, assim como a reescrita da seleção de grade. `app/ponto/portas/celula.py:152` `app/ponto/portas/celula.py:173` `app/ponto/portas/celula.py:189` `app/ponto/portas/celula.py:1264` `app/ponto/portas/celula.py:1289` `app/ponto/tests/folha_c20_custo_e_diff.py:280` |
| `app/ponto/services/fechamento.py` | Reusar `competencia_do_fato` e `recalcular_fechamento_mes`. Em `_colaborador_do_evento_travado`, conservar Empresa → Colaborador e desfazer o savepoint da empresa antiga se o vínculo mudou. Preservar o `atomic` mensal/diário e a trilha de `pedido_regen`. A ampliação do `FOR UPDATE` do mensal para a lavra comum é separável do retry, que exige a trava **da fila**. Se ficar por serialização com outro escritor, portar somente a trava, separada da política de carimbos. `app/ponto/services/fechamento.py:1216` `app/ponto/services/fechamento.py:1441` `app/ponto/services/fechamento.py:1609` `app/ponto/services/fechamento.py:2636` | **B:** `_janelas_do_cadastro_da_empresa`, `recalcular_por_cadastro_da_empresa`, `recalcular_por_feriado`, `_alvos_por_feriado` e as extensões de `recalcular_por_evento` para fatos novos. **C:** `estado_da_foto_de_prontidao`, `projecao_lavrada`, a comparação e preservação de carimbos em `persistir_mensal`, aprovação/reabertura e alterações gerais de invalidadores e restauração. **D:** `conferir_estoque`, foto/selos, diário preparado, reconstrução e a restauração correspondente. Mudanças em `lavrar_efeito_mensal_no_ato` e `recalcular_na_revisao` também saem: têm contratos próprios de E4B e revisão de batida. A troca de consulta em `empresas_exportadas_no_escopo` é dispensável para A, que pode chamar K6 diretamente. `app/ponto/services/fechamento.py:630` `app/ponto/services/fechamento.py:1418` `app/ponto/services/fechamento.py:1638` `app/ponto/services/fechamento.py:1719` `app/ponto/services/fechamento.py:1925` `app/ponto/services/fechamento.py:2077` `app/ponto/services/fechamento.py:2272` `app/ponto/services/fechamento.py:2387` `app/ponto/services/fechamento.py:2523` `app/ponto/services/fechamento.py:2621` `app/ponto/services/fechamento.py:2661` |
| `app/ponto/services/lastro.py` | `fechar_pelo_marco_colab` recebe o efeito da foto que o consumidor admitiu, mantendo o juiz e o par fecho/nota. `com_lastro_sem_evento` só aceita evento com célula como cobertura. `app/ponto/services/lastro.py:442` `app/ponto/services/lastro.py:511` | Mudanças na interpretação de dispensa, isenção ou batida pertencem ao contrato dos leitores de lastro, fora desta entrega. `app/docs/RELATO.md:8510` |

**O mínimo para A ficar inteira.** Portar uma entrada real de publicação da célula, a unidade de admissão, a emissão transacional do pedido e da trilha, e o consumidor de dois formatos. A entrada precisa fechar a cadeia `salvar_e_emitir` → publicação → efeito admitido → pedido → escritor existente. Conservar o modo estrito nos signals apenas onde a unidade de A depende da cascata. Completar os três vigias de chamados e o de prazo para que uma linha financeira não encubra uma falta de evento de célula. O caminho fora da unidade mantém o comportamento da main. `app/ponto/portas/celula.py:1219` `app/ponto/portas/celula.py:1325` `app/chamados/signals.py:21` `app/chamados/signals.py:137` `app/chamados/signals.py:223` `app/chamados/signals.py:406` `app/chamados/reconciliador.py:1524` `app/chamados/management/commands/reconciliar_chamados.py:70` `app/ponto/services/lastro.py:511` `app/ponto/services/vigia_de_hora.py:108`

Para desacoplar de **B**, a coleta só entrega a relavra da célula admitida. Para desacoplar de **C**, a falha mantém o pedido pendente e um eventual vencimento de `derivado_em`, se exigido pelo ramo de frota, usa o campo já existente, com K6 sob trava e sem gravar `projecao_lavrada`. Zero linhas invalidadas não vale como prova de lavra ou veto. Para desacoplar de **D**, reaproveitar `pedido_recalculo`, `recalculado_em`, `processado_em`, `tentativas` e `erro`. A volta desta migration é da fila. A restauração de valores de folha por foto é outro ato. `app/ponto/portas/celula.py:147` `app/chamados/reconciliador.py:2103` `app/chamados/reconciliador.py:2137` `app/escala/models.py:2001` `app/ponto/services/fechamento.py:1719`

## 2. Migration e procedimento de volta

**Escala `0046` está livre na cópia da main `763d2aefc`.** A última migration de Escala ali é `0045_eventocelula_pedido_recalculo`. Na c95, `0046` altera a nulabilidade e a reversa restaura o `NOT NULL` de `0043`. Disponibilidade no HEAD pós-E e estado dos schemas reais [nao verificado]. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5` `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/escala/migrations/0043_eventocelula.py:15`

1. **Por schema, cercar produtores e consumidores durante a volta.** Pausar os produtores do formato A, aguardar transações em voo e deixar apenas o consumidor compatível para drenar. Inventariar por PK todas as linhas `celula_id IS NULL`, separando pendentes, esgotadas e baixadas. Inventariar também pendentes **com célula** cujo JSON é do formato A. O consumidor antigo trata qualquer JSON não nulo como pedido financeiro. `app/chamados/reconciliador.py:1590` na main, `app/chamados/reconciliador.py:1751` na c95.
2. **Drenar com A e conferir o destino por PK.** Exigir lavra ou veto comprovado antes da baixa. Se houver pendente, esgotado sem resolução ou foto superada sem prova, a volta para o consumidor antigo fica bloqueada. Baixar mantém a linha. Trocar só o código permite manter `0046` depois de drenar os formatos incompatíveis. `app/chamados/reconciliador.py:1775` `app/chamados/reconciliador.py:1863` `app/chamados/reconciliador.py:1905`
3. **Para voltar o schema**, parar o último consumidor. Preservar em arquivo de volta ou tabela de arquivo todas as linhas nulas remanescentes, inclusive as já baixadas, com schema, PK, payload, tentativas, erro e carimbos. Conferir a igualdade do conjunto e do conteúdo antes da remoção por PK. Sob o mesmo cerco, afirmar `COUNT(*) WHERE celula_id IS NULL = 0`, migrar `escala` para `0045` em cada schema e conferir `NOT NULL` e a preservação das demais linhas. `celula_id` fictício faria um pedido financeiro parecer fato de célula. `app/escala/migrations/0043_eventocelula.py:15` `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/chamados/reconciliador.py:1947`
4. **Teste de ida e volta em PostgreSQL.** Semear um legado com célula, um nulo pendente, um nulo baixado e um nulo esgotado. A pendência/esgotamento trava o procedimento. Com só o nulo baixado ainda presente, a reversa direta deve falhar. Depois de drenar um caso sanável e arquivar/remover todas as linhas nulas, `0046 → 0045` deve passar com o legado íntegro. Na ida seguinte, conferir que eventual restauração do arquivo preserva as baixas e que só pendentes voltam a ser elegíveis. Execução [nao verificado]. `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/chamados/reconciliador.py:1596` `app/chamados/reconciliador.py:1775`

## 3. O RED que derruba só a retirada da trava da fila

`TransactionTestCase` em PostgreSQL, com duas conexões e a trava real de `PerguntaDisputa.trava_na_ordem`. O caso atual põe dois consumidores na disputa pelo mesmo colaborador e mede uma execução do efeito. A trava do colaborador pode produzir essa mesma contagem com o mutante. `app/ponto/tests/test_folha_online_defasagem_c66.py:36` `app/ponto/tests/test_folha_online_defasagem_c66.py:62` `app/chamados/reconciliador.py:1816`

1. Criar um evento de célula válido e comitar a fixture. A conexão **T1** entra por `consumir_eventos_celula` e para, por barreira, na entrada de `_processar_eventos_do_colaborador`. Nesse ponto a seleção da fila já foi avaliada e a baixa ainda não aconteceu. O gancho só sincroniza e chama o corpo real ao liberar. `app/chamados/reconciliador.py:1819` `app/chamados/reconciliador.py:1823` `app/chamados/reconciliador.py:1889`
2. A conexão **T2**, sem pedir a trava de Colaborador, tenta `EventoCelula.objects.select_for_update(nowait=True).get(pk=pk_alvo)` em `atomic` próprio. Exigir SQLSTATE `55P03`. Em outra transação de T2, uma linha de fila controle, fora do lote, deve ser travável. Sempre soltar a barreira e aguardar T1, inclusive se a asserção falhar. Depois do commit, a linha alvo deve ser travável e ter uma única baixa. `app/chamados/reconciliador.py:1594` `app/chamados/reconciliador.py:1823` `app/chamados/reconciliador.py:1905`
3. O mutante remove só `eventos.select_for_update()` de `eventos_pendentes(travar=True)`. Com ele, T2 obtém a linha alvo e a asserção de `55P03` cai, embora T1 continue com Colaborador travado. Manter o teste de dois consumidores para a asserção distinta de um único pedido e uma única trilha. Morte do mutante [nao verificado]. `app/chamados/reconciliador.py:1594` `app/chamados/reconciliador.py:1816` `app/ponto/tests/test_folha_online_defasagem_c66.py:66`

## 4. Cópias em voo e ordem de pouso [nao verificado]

x_3 dá a interseção por arquivo. A tabela indica o ponto de composição que a árvore sustenta para cada família de cópias. A função efetivamente alterada por **cada cópia nomeada** e o estado atual de cada pouso ficam [nao verificado]. [nao verificado]

| Cópias de x_3 | Cruzamento a conferir e ordem de regra |
|---|---|
| Folha `105309`, `113905`, `131133` e c93 `1110` | Mesma área de contrato em `salvar_e_emitir`, `consumir_eventos_celula`, `_consumir_recalculo_da_regen`, S2 e `fechar_pelo_marco_colab`. Usar uma única A sobre E, com o restante da obra em fatias. Somar versões do consumidor arrisca duas entregas para a mesma publicação. `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:1676` `app/chamados/reconciliador.py:2025` `app/chamados/veredito_lavrado.py:273` `app/ponto/services/lastro.py:442` |
| O317 `144755`, `154413`, `172149` | Ponto de composição em regeneração da célula e `recalcular_fechamento_mes`, incluindo a fronteira com `lavrar_efeito_mensal_no_ato` e a porta explícita de exportada. A aplica seu veto K6 sem herdar autorização de passivo. A precedência de O317 B1 é sobre o apply de D, conforme o dado fornecido. `app/ponto/portas/celula.py:238` `app/ponto/portas/regen_exportada.py:186` `app/ponto/services/fechamento.py:2621` `app/docs/BACKLOG.md:176` |
| PAR `105523`, `112544`, `114743` | `recalcular_fechamento_mes` é o encontro comprovável entre o escritor chamado por A e o cálculo em evolução. Em `celula.py`, conferir `salvar_e_emitir` e as entradas de edição/regeneração se o diff da PAR passar por elas. Quando a PAR mudar o contrato do escritor, consolidar essa versão antes de certificar A e repetir a prova de exportada. `app/docs/RELATO.md:8046` `app/docs/RELATO.md:8104` `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:2099` |
| PREVISTO `082400` e RECALCULO-APAGA-APROVACAO `144729`, `160545` | Conferir `invalidar_previsto`, `invalidar_fechamento` e a persistência de `recalcular_fechamento_mes`. O RELATO de PREVISTO já aparta o veto de aprovar/reabrir. Se uma cura de carimbo pousar antes, A usa o escritor resultante e repete os casos de aprovação simples e reabertura. A função do diff de RECALCULO-APAGA-APROVACAO [nao verificado]. `app/docs/RELATO.md:8485` `app/ponto/services/fechamento.py:1216` `app/ponto/services/fechamento.py:1419` `app/ponto/services/fechamento.py:2077` |
| LASTRO `112019`, `151351` | `fechar_pelo_marco_colab` e `com_lastro_sem_evento` são os pontos de integração de A. A encaixa a admissão em torno do leitor e do fecho vigentes. Se o outro pouso mexer no predicado usado pelo fecho, certificar A depois dele. O RELATO só identifica `dia_do_colab` e `diagnostico_escala` naquela rodada. `app/ponto/services/lastro.py:442` `app/ponto/services/lastro.py:511` `app/docs/RELATO.md:8510` |
| O10-D ensaios `082700`, `084231`, `121918`, `125536` e selo `j17` | Na main, preservar `trocar_plantao`, `_trocar_plantao`, `_rabo_no_commit` e `editar_dia` ao portar a publicação. O relato registra o selo movido para o corpo privado e a posição da consulta de ausência antes de devolver `igual`. Certificar A sobre essas regras de permuta, incluindo repetição e ausência concorrente. `app/ponto/portas/celula.py:650` `app/ponto/portas/celula.py:778` `app/ponto/portas/celula.py:800` `app/ponto/portas/celula.py:833` na main, `app/docs/RELATO.md:5936` `app/docs/RELATO.md:8107`. |
| BO-[nome] `140205`, `144417`, `154306`, O122 `085109`, `105156`, `154444`, Wizard `110151`, `131307`, `135455` | Em `escala/models.py`, A toca `EventoCelula`. Cruzamento de função das outras cópias [nao verificado]. O BACKLOG situa [nome] no destrava/juiz do dono e O122 no uso do tipo pelo vínculo de hoje. O relato do Wizard situa o piso futuro com relógio recebido do chamador. O encontro funcional do Wizard é com **B**, no alcance de futuras. Se os diffs se limitarem a esses contratos, podem pousar em qualquer ordem com A. `app/escala/models.py:1987` `app/docs/BACKLOG.md:1156` `app/docs/BACKLOG.md:1913` `app/docs/RELATO.md:8503` `app/ponto/services/cadastro_futuro.py:37` |

**Ordem proposta:** E → fixar a main com as regras combinadas de publicação, cálculo e fecho → A → B. C tem aceite próprio. D vem depois de A, com O317 B1 antes do apply do passivo. Para uma vizinha que pousar depois de A e alterar essas regras, repetir os REDs de composição antes do pouso dela. A lista de arquivos de x_3, por si, não estabelece precedência entre as vizinhas. `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:1896` `app/ponto/services/fechamento.py:2523` `app/docs/BACKLOG.md:176`

## 5. Brief FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO — parte A

**PAPEL** construir em volta futura. **OBRA** `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO`. **BASE** main pós-E [nao verificado], com censo em `763d2aefc` e c95 `58fbe889e12b89c783bec972454319d12ee5149f` como referência do recorte. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5` `app/chamados/reconciliador.py:1676`

**ARQUIVOS.** Núcleo em `app/escala/models.py`, `app/escala/migrations/0046_eventocelula_sem_celula.py`, `app/ponto/portas/celula.py`, `app/chamados/reconciliador.py`, `app/chamados/veredito_lavrado.py`, `app/chamados/models.py`, `app/chamados/signals.py`, `app/ponto/services/lastro.py` e `app/ponto/services/fechamento.py`. Completar os leitores em `app/chamados/management/commands/reconciliar_chamados.py` e `app/ponto/services/vigia_de_hora.py`. Conservar o comando consumidor e o cron da main. Portar os casos pertinentes de `test_folha_online_defasagem_c27_fila.py` e `tes

[truncado em 20000 de 32752 caracteres]

_3918 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
