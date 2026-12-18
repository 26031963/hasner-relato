# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 15:05** · publicado em **18/12/2026 15:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 15:05 · sessao 1e5b63b543b9 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED na BASE, suite e mutantes | onde: app/folha/views.py:88

## Cura entregue

- Folha e Exportar resolvem empresa, mês e ano pela função comum `_seletores_folha`, utilizando `empresas_visiveis`, `mes_ou` e `ano_ou`. (`app/folha/views.py:88-124,480-492`)
- Os seletores refletem o recorte recebido e carregam a prévia existente via HTMX. (`app/templates/folha/index.html:93-128`, `app/templates/folha/exportar.html:26-46`)
- O menu Folha/Exportação transporta o recorte do Fechamento, inclusive após mudança do filtro. (`app/templates/base.html:259`, `app/templates/ponto/fechamento.html:3,296-305`)
- A ida e a volta preservam a seleção no envelope existente. (`app/templates/folha/index.html:17-57`, `app/folha/views.py:408-409,740-741`)

Adotei a competência civil quando não há empresa válida e a degradação individual de mês e ano inválidos. (`app/folha/views.py:93-105`)

## RED esperado na BASE

Módulo `folha.tests.test_fechamento_para_folha`.

| Teste | Motivo do RED esperado | Mutante | [nao verificado]
|---|---|---|
| `test_atalho_abre_previa_e_post_do_txt_no_recorte` | Empresa vazia e competência civil na chegada. N1, N3. (`app/folha/tests/test_fechamento_para_folha.py:65`) | `f2_chegada_ignora_empresa` |
| `test_competencia_valida_e_fallback_em_ambas_as_chegadas` | Competência explícita descartada. N4, N5. (`app/folha/tests/test_fechamento_para_folha.py:101`) | `f2_chegada_ignora_mes` |
| `test_empresa_visivel_e_empresas_invalidas` | A empresa visível recebida pelo GET também é descartada na BASE. N4. (`app/folha/tests/test_fechamento_para_folha.py:123`) | `f2_aceita_empresa_oculta` |
| `test_menu_preserva_e_atualiza_recorte_so_no_fechamento` | O href do menu chega sem o trio. N2, N6, N7. (`app/folha/tests/test_fechamento_para_folha.py:136`) | `f2_menu_sem_recorte` |

### Testes existentes revistos [nao verificado]

- Seleção direta pelo GET. (`app/folha/tests/test_volta_do_fechamento.py:125`)
- Retorno pela prévia e pelo Raio-X, com os filtros efetivos. (`app/folha/tests/test_volta_do_fechamento.py:196,220,228`)
- Ida e volta pelo href e pelo clique executado no Chromium. (`app/core/tests/test_setas_voltar_origem.py:153,211`)
- Mantida a prova de descarte da seleção inválida. (`app/folha/tests/test_volta_do_fechamento.py:236`)

Todos os resultados de execução RED e verde permanecem [nao verificado]. [nao verificado]

## Quem mais lê

| Consumidor | Referência |
|---|---|
| Prévia | `app/folha/views.py:341-360` |
| Raio-X | `app/folha/views.py:610-626` |
| Formulário POST do TXT | `app/folha/views.py:465-471` |
| Retrato, com regra própria | `app/templates/base.html:153`, `app/folha/views_retrato.py:149-184` |

## Smoke de clique

1. Fechamento em E, 11/2026 → Folha / Exportar → conferir trio, prévia e campos do TXT. (`app/templates/ponto/fechamento.html:87`)
2. Fechamento → Gestão → Folha/Exportação → conferir o mesmo trio. (`app/templates/base.html:259`)
3. Trocar empresa no filtro sem recarregar → abrir novamente pelo menu → conferir o novo recorte. (`app/templates/ponto/fechamento.html:296-305`)
4. Folha → Fechamento → Voltar → conferir seleção preservada. (`app/templates/folha/index.html:17-57`)

## Mutantes

Os quatro diffs passaram em `git apply --check` sobre a cópia curada. A execução dos mutantes fica [nao verificado].

### f2_chegada_ignora_empresa

Descarta a empresa recebida pela URL.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -93,9 +93,7 @@
     agora = timezone.now()
     empresas = empresas_visiveis()
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
-    empresa_selecionada = (
-        empresas.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
-    )
+    empresa_selecionada = None
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
     if empresa_selecionada:
```

### f2_chegada_ignora_mes

Substitui o mês recebido pelo mês civil.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -99,7 +99,7 @@
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
     if empresa_selecionada:
-        mes = mes_ou(request.GET.get('mes'), agora.month)
+        mes = agora.month
         ano = ano_ou(request.GET.get('ano'), agora.year)
         if ano not in anos:
             ano = agora.year
```

### f2_aceita_empresa_oculta

Contorna o filtro de visibilidade na resolução da empresa.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -94,7 +94,7 @@
     empresas = empresas_visiveis()
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
     empresa_selecionada = (
-        empresas.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
+        Empresa.objects.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
     )
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
```

### f2_menu_sem_recorte

Retira tanto o recorte inicial do menu quanto sua atualização ao trocar o filtro.

```diff
--- a/app/templates/ponto/fechamento.html
+++ b/app/templates/ponto/fechamento.html
@@ -1,6 +1,5 @@
 {% extends 'base.html' %}
 {% block title %}Fechamento — {{ mes_nome }} {{ ano }}{% endblock %}
-{% block menu_folha_recorte %}?empresa={{ empresa_id|default:'' }}&amp;mes={{ mes }}&amp;ano={{ ano }}{% endblock %}
 {% block content %}
 {% load hasner_filters %}
 {% load nav_extras %}
@@ -293,16 +292,6 @@
 </div>
 
 <script>
-var menuFolha = document.getElementById('menu-folha-exportacao');
-if (menuFolha) {
-  var filtroCompetencia = document.getElementById('fc-filtro-competencia');
-  filtroCompetencia.addEventListener('change', function () {
-    var url = new URL(menuFolha.href);
-    url.search = new URLSearchParams(new FormData(filtroCompetencia)).toString();
-    menuFolha.href = url.href;
-  });
-}
-
 var MES = '{{ mes }}', ANO = '{{ ano }}', EMP = '{{ empresa_id|default:"" }}';
 var fcStatusAtivo = '';
 
```

## Conferência pendente

Análise sintática dos quatro arquivos Python e `git diff --check` concluídos. Certificação da suíte, dos RED, dos mutantes e das duas cascas [nao verificado]. [nao verificado]

O Code recebe a cura e os testes na cópia, sem commit. [nao verificado]

## 18/12 15:01 · sessao b9ff50a909e1 · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: vermelho | proximo: comprovar o fecho das 54 mudas e o alcance das quatro respostas | onde: app/chamados/juizes.py:1633

**A. Conferência**

- Conferem a referência da obra, o universo do vigia, o escritor único e a brecha do nascimento. `app/docs/BACKLOG.md:2247`; `app/chamados/reconciliador.py:1842`; `app/chamados/models.py:3674`; `app/chamados/services/disputa_emissao.py:490`.
- 4.758, 215, novembro 1.454, dezembro 964, quatro validadas, 209 indefinidas e 99 furos [nao verificado]. Sustentam a investigação, mas a evolução do contador e o cruzamento corrigido pela L-130 permanecem pendentes.
- x_2 corrige corretamente o conceito de respondida. Entretanto, x_5 implica 293 respondidas (188+105), frente às 269 anteriores. São sondas de horários distintos; a diferença de 24 está [nao verificado]. `app/chamados/juizes.py:1783`.
- Os 44 retornos significam pai inexistente ou resolvido/fechado. A função exclui `ENCERRADOS`, que difere de `TERMINAIS`. A correção de x_2 é aproximada. `app/chamados/services/disputa_emissao.py:2228`; `app/chamados/catalogo/motor.py:30`.
- A existência do PROXIMO é apresentada em x_6. Sua presença no disco e a alegação de que 72012–72015 já são validáveis em produção estão [nao verificado]. Existe a porta correspondente. `app/chamados/services/fio.py:405`.

**B. Escopo**

- F1–F4 cabem no aval, preservadas as guardas e as conversas legítimas. `app/chamados/models.py:3443`; `app/chamados/services/validacao.py:777`; `app/chamados/models.py:2137`.
- **Divergência decisiva:** x_2 transforma 54 mudas mortas pelo C6 em casos de encerramento. C6 também retira vitalidade por validação ou tranca. São candidatas, cuja resolução precisa ser comprovada individualmente. `app/chamados/juizes.py:1633`.
- As 499 carecem das duas portas pesquisadas. x_4 não comprova a publicação na lista administrativa nem o dono de cada residual. A entrega precisa consultar a autoridade existente. `app/chamados/services/vigia_fio.py:252`; `app/escala/services/cadastro_realidade.py:827`.

**C. Leis**

- L-033 e L-088 exigem preservar a cobrança do furo. A condição de preservar ação e elegibilidade C11 é indispensável no mesmo pouso. `app/docs/LEIS.md:83,122`; `app/escala/services/cadastro_realidade.py:549`.
- L-099, L-129 e C7 sustentam o encaminhamento por dono e o fechamento conjunto. `app/docs/LEIS.md:124,151`; `app/docs/CORTES.md:448,648`.
- A retenção das 82 pela L-130 é coerente com a guarda existente. Para as demais exportadas, distinguir competência entregue de competência guardada. `app/chamados/services/validacao.py:415`; `app/docs/LEIS.md:153,161`.

**D. PRONTO**

Verificável mediante:

- RED dos quatro motivos, destino obrigatório, batida preservada e nenhuma perda de ação; medição do mesmo vigia e do alcance geral. `app/chamados/tests/test_emissao_reata_orfa.py:102`; `app/chamados/services/vigia_fio.py:524`.
- GET administrativo das quatro perguntas nominais e POST pela validação existente em teste. `app/chamados/services/fio.py:405,845`.
- DIFF antes do pouso, acompanhado da bateria pela regra. `app/ponto/services/diff_frota.py:45`; `app/docs/LEIS.md:144,159`.

**perguntas de lei: 0** nesta conferência. As cinco lacunas de x_7 ainda dependem de demonstrar casos concretos sem solução pelas leis existentes. `CLAUDE.md:193–205`; `app/docs/CORTES.md:567,648,664`.

## 18/12 14:56 · sessao d7dc3ad48f4b · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a regressao fora da classe e satisfazer o PRONTO financeiro | onde: app/ponto/turnos.py:1439

## 1. CLASSE

**BLOQUEIA 1 — A troca do dia consultado altera o pareamento fora da classe autorizada**, inclusive com marcos iguais. `app/ponto/turnos.py:85,307,1438-1468`.

Contraexemplo pela leitura do código, com `cont_max_s=14h`, sem pausa e sem intervenção da ata.

- Véspera com marcos 23:00–23:00.
- Dia D com marcos 04:00–06:00.
- Batidas em D: 00:00 E, 08:00 S, 11:30 E, 12:30 S.

| Resultado | Main | Cópia |
|---|---|---|
| Teto consultado no primeiro fecho | 360 min | 1.560 min |
| Primeiro par | Separado, recuperado pelo O68b | Fechado diretamente |
| Dia do primeiro par | D−1 | D−1 |
| Dia do segundo par | D | D−1 |

Na main, o primeiro turno aberto ocupa a véspera enquanto o segundo par é julgado. Na cópia, o primeiro turno já está fechado, com saída em D. A guarda de ocupação permite atribuir também o segundo par à véspera. São **60 minutos que mudam de dia fora da exceção autorizada**. `app/ponto/turnos.py:85-89,237,307-330,1070-1088,1282-1288,1438-1468`.

O produtor existe no caminho normal de `turnos_do_colab` e do motor. Ocorrência efetiva desse contraexemplo na frota [nao verificado]. `app/ponto/turnos.py:1969-1972`, `app/ponto/motor_calculo_v2.py:551,2630-2657`.

### Alcance restante

- Os pares com teto diário efetivo excedido, vão de até 1.560 min, classe cruzada e L-084 inaplicável passam pela exceção, sujeitos às guardas posteriores. Isso alcança os onze casos de origem, os três representativos da comp. 10 e o col879 sintético. `app/ponto/turnos.py:1443-1466,1482-1509`, `app/ponto/tests/test_teto_vira_aviso.py:22-40`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.
- Com o mesmo dia consultado, os diurnos continuam sujeitos ao corte diário. Dias sem marcos e com marcos iguais continuam recebendo o envelope. `app/ponto/turnos.py:85-89,1457-1468`.
- Para a classe positiva que efetivamente chega ao ramo autorizado, não encontrei guarda adicional injustificada impedindo a conversão do teto em aviso. Absorção e papéis da ata continuam podendo impedir que a candidata chegue a esse ramo. `app/ponto/turnos.py:1348-1386,1457-1509`.
- A cobertura integral dos pares reais das três competências, inclusive os dois de 29/11, permanece [nao verificado].

## 2. ORDEM

**Conforme no fechamento normal.** `_vespera` consulta a entrada, os turnos já produzidos e os marcos. O `append(b)` em `cur["batidas"]` não altera esses insumos. Entre a captura de `_vespera_fecho` e o `_mk` final, os ramos intermediários que consomem a candidata terminam em `continue`. `app/ponto/turnos.py:1240-1289,1482-1509`.

Consequentemente, para a mesma trajetória de execução, o valor reutilizado corresponde ao que a main obteria naquele ponto. A regressão demonstrada no BLOQUEIA 1 decorre da trajetória modificada pelo novo teto consultado. `app/ponto/turnos.py:1438-1468,1506`.

## 3. LIMITES

| Guarda | Conferência |
|---|---|
| L-084 | Predicado preservado. A mudança dos marcos consultados pode mudar sua resposta. `app/ponto/turnos.py:1440-1455` |
| 732/733 min, previsto de 492 | 732 fecha sem aviso. 733 fecha com aviso. `app/ponto/tests/test_teto_vira_aviso.py:105-119` |
| 1.560/1.561 min, previsto de 492 | 1.560 fecha com aviso. 1.561 separa. `app/ponto/turnos.py:1457-1468` |
| O68b e O95 | Conservam os próprios tetos, pisos e guardas. Podem receber uma lista diferente em decorrência da alteração anterior. `app/ponto/turnos.py:1070-1088,1153-1173,1518-1519` |
| Absorção | Conserva o envelope e a guarda de proximidade. `app/ponto/turnos.py:1358-1383` |
| Par degenerado | Conserva o julgamento e a manutenção da entrada aberta. `app/ponto/turnos.py:1501-1504` |

**Previsto de 23 h:** confirmado pela leitura. E 08:00 → S 10:01 de D+1 produz 1.561 min, abaixo do teto diário de 1.620. A L-084 não devolve o teto ao envelope porque a entrada coincide com o marco. Main e cópia fecham diretamente no fluxo E→S, sem precisar do O68b. `app/ponto/turnos.py:85-89,1450-1468,1506`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

O teste corrigido preserva o comportamento anterior. O limite absoluto descrito em `x_4_conferencia.md` já possui essa exceção na main. [nao verificado]

## 4. CARIMBO

O escritor único é `_declara_excesso_do_teto`. Tem dois pontos de chamada, após a decisão de separar e após o fechamento efetivo. A candidata consumida como pausa não recebe o aviso de fechamento. `app/ponto/turnos.py:176-180,1465,1494-1509`.

O leitor valida o resultado final.

- Separado exige entrada aberta e saída órfã.
- Fechado exige as duas pontas do próprio turno.
- Deduplicação pela identidade do par, usando PK ou identidade de instância.
- Repareamento limpa o carimbo da saída antes de julgá-la novamente.

`app/ponto/turnos.py:183-220,1293-1294`.

As cópias por segmento recebem seus próprios carimbos e conservam os PKs. A lavra lê o resultado de `turnos_do_colab`. `app/ponto/turnos.py:1959-1973`, `app/ponto/services/teto_na_lista.py:61`.

**FILA 1 — Resultado anterior perde o aviso quando suas instâncias são repareadas.** Fechar E 17:30 → S 06:30, conservar a lista devolvida e reparear as mesmas instâncias com marcos corrigidos faz desaparecer também o aviso da lista anterior. O atributo pertence à saída compartilhada. O N8 verifica apenas o resultado novo após o repareamento. `app/ponto/turnos.py:199,1293-1294`, `app/ponto/tests/test_teto_vira_aviso.py:145-164`.

Não encontrei consumidor C9 em produção que conserve o resultado anterior nessas condições. Ocorrência real [nao verificado].

A busca na cópia não encontrou leitor remanescente de `_separada_pelo_teto`. O nome histórico da chave do snapshot permanece propositalmente. `app/ponto/services/teto_na_lista.py:18`, `app/ponto/turnos.py:183-220`.

## 5. DINHEIRO

**BLOQUEIA 2 — O PRONTO financeiro não está garantido, inclusive em configurações válidas com janela ativa.** O aval proíbe o aumento de HE paga sem decisão, excetuada a dobra pelo ciclo. `x_5_aval.txt:3-4`.

### N9 corrigido

**`None` é o valor correto. E o caso ainda morde.**

Com a janela desligada, as pontas efetivas são as batidas. Como `s_he == s`, `_gravar_base_da_he` escreve ambos os campos da base como `None`. `_trabalhado_da_base_da_he` interpreta esse estado lendo `minutos_trabalhados`, portanto 780 min. `app/ponto/motor_calculo_v2.py:281-285,1876-1878,1928-1930,1984-1992`.

A asserção corrigida preserva o contraexemplo financeiro de 288 min de HE, sendo 120 HE50 e 168 HE100. O RED fornecido registra falha do N9 e o controle corrigido registra 41 testes OK. `app/ponto/tests/test_teto_vira_aviso.py:387-399`, `x_6_red_mutantes.txt:14-36`.

### Configurações da janela

Para o dia comum da fixture, E 17:30 → S 06:30, previsto líquido de 432 min e 60 min de intrajornada suprimida:

| Configuração | Base efetiva da HE | HE paga |
|---|---:|---:|
| Janela ativa, ambas as pontas, piso zero, extra declarada zero | 492 | 0 |
| Janela ativa, saída desligada | 540 | 48 HE50 |
| Janela desligada | 780 | 120 HE50 + 168 HE100 |
| Sem cadastro aplicável ou vigência | 780 | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3053-3089,3147-3162`.

O piso cadastrado e a extra declarada também permitem minutos na base sem `DecisaoHE` individual. O teto da janela determina a acusação cadastral, enquanto o piso e a extra declarada governam o recorte. `app/ponto/janela_he.py:72-100,127-136`.

### Contraexemplo adicional com a janela integralmente ativa

Mesmos marcos 21:30–05:42, pausa declarada 01:00–02:00, dia comum, sem véspera apta e sem papel de ata que substitua as bordas. Batidas E 00:00 e S 22:00, ambas em D.

- Vão de 1.320 min, acima de 732 e dentro de 1.560.
- O pareador mede a entrada a 150 min da instância mais próxima do marco. A L-084 do pareador não afasta o teto.
- A main separa. A cópia fecha com aviso.
- O motor mede a entrada a 1.290 min do marco de D e a saída a 462 min do marco de D+1. Ambas excedem 180 min, pelo que a L-084 do motor desativa a janela.
- Com os mesmos 432 min previstos e 60 min suprimidos, a conta resulta em **828 min de HE**, sendo 120 HE50 e 708 HE100.

`app/ponto/turnos.py:332-345,1358-1383,1450-1468`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202,3147-3162`.

É um contraexemplo estático da interação entre os dois critérios de distância já existentes. Execução dessa fixture e existência de caso equivalente em produção [nao verificado].

### Caminho até a escrita

| Etapa | Sítio |
|---|---|
| Pareamento consumido pelo motor | `app/ponto/motor_calculo_v2.py:551,578` |
| Conversão do turno em período | `app/ponto/adaptador_motor.py:36-87` |
| Cálculo das rubricas | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Publicação da pendência no espelho | `app/ponto/services/espelho.py:741-768,817` |
| Apuração de HE sem decisão | `app/ponto/services/he_pendente_lavrado.py:101-110` |
| Soma mensal | `app/ponto/motor_calculo_v2.py:345-355` |
| Escrita mensal | `app/ponto/services/fechamento.py:1217-1222,1417-1430` |
| Escrita diária pelo mesmo resultado | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:202-210,394-395` |

A retenção do exportador lê as pendências lavradas. No N9, a lista de pendências está vazia, pelo que essa porta não intercepta os 288 minutos por esse motivo. `app/ponto/tests/test_teto_vira_aviso.py:395-399`, `app/folha/export.py:1124-1145`.

A dobra da fixture N4, de 432 min, decorre da base de 492 menos 60 min suprimidos. O componente feriado integra a HE100 e é somado uma vez. `app/ponto/tests/test_teto_vira_aviso.py:332-339`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`.

### Exportadas

A guarda protege a competência 09/2026 nas empresas que efetivamente exportaram. O escritor mensal pula essas empresas e a porta de retrato diário também consulta a guarda. `app/ponto/services/fechamento.py:39-53,773-775,855-857`, `app/ponto/services/dia_pago.py:484-493`.

Fora da guarda, o recálculo genérico pode atingir o gravado de competência exportada, inclusive por evento, conforme L-113. `app/ponto/services/fechamento.py:759-765,1417,2266`, `app/docs/LEIS.md:160-161`.

O aval específico permite recalcular 10 e 11. A diferença da 10 vai ao DP. `app/docs/CORTES.md:714`, `x_5_aval.txt:2`.

Movimento efetivo do gravado, configurações reais das janelas e DIFF integral das competências 10, 11 e 12 [nao verificado]. O PRONTO financeiro continua pendente.

## 6. LISTA C9

- **Contador:** a medição usa `len(itens)` e a lista soma uma ocorrência por item efetivamente apresentado. A igualdade vale para o mesmo universo apresentado. `app/ponto/services/teto_na_lista.py:86-93`, `app/escala/services/cadastro_realidade.py:1136-1138,1165-1168`.
- **Dono:** a lavra monta `InsumosDoDono` por competência do dia do turno e consulta o juiz existente. O vínculo também é o do dia. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193`.
- **Snapshot antigo:** ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123`.
- **Idempotência sequencial:** chave histórica, escopo e data de referência preservados no `update_or_create`. O N8 cobra uma única linha após duas lavras. `app/ponto/services/teto_na_lista.py:101-108`, `app/ponto/tests/test_teto_vira_aviso.py:365-368`.
- **Texto:** as duas situações aparecem individualmente em português, com horários reais, cadastrados, duração e teto. `app/escala/services/cadastro_realidade.py:432-440`.

**FILA 2 — Cobertura parcial da lavra pode substituir o retrato anterior.** Se dois colaboradores forem medidos e um levantar exceção, a medição descarta seus itens, incrementa `erros` e prossegue. Com `--apply`, o comando grava o retrato parcial antes de sair com erro. A lista C9 consome seus itens normalmente. Comportamento herdado da main. `app/ponto/services/teto_na_lista.py:81-93,101-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`, `app/escala/services/cadastro_realidade.py:431-440`.

A idempotência concorrente de duas lavras iniciadas sem snapshot existente permanece [nao verificado]. A chave emprega `escopo_id=None`, campo anulável no modelo. `app/inteligencia/models.py:89,103-105`.

## 7. CLASSES DE REPROVAÇÃO E SELOS

| Classe | Resultado |
|---|---|
| Segundo juiz | Classe consultada no juiz existente. O leitor C9 valida o carimbo. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:199-218,1461-1462` |
| Segundo escritor | Carimbo e snapshot conservam suas respectivas portas. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A fatia não acrescenta leitura de relógio no pareador. `app/ponto/turnos.py:1438-1468` |
| Derivação paralela | A nova consulta usa `_data_do_turno` existente. `app/ponto/turnos.py:1439,324` |
| Dia civil × dia do turno | **BLOQUEIA 1**, demonstrado acima. `app/ponto/turnos.py:1439-1440` |
| Selo sem mordida | N9 corrigido mantém a mordida financeira. Os 12 mutantes apresentam mortes reportadas, excluído N9. `app/ponto/tests/test_teto_vira_aviso.py:387-399`, `x_6_red_mutantes.txt:2-14` |

### Último commit dos selos [nao verificado]

A retirada do registro civil corresponde ao sítio realmente retirado do fecho. O código atual consulta `_data_do_turno` e a projeção civil interna dessa função continua registrada. `app/ponto/turnos.py:1439-1440,294`, `app/ponto/tests/test_contract_no_batida_date.py:391,397-400`.

A troca de nome no registro de composição corresponde ao escritor existente. A composição já abrangia `_data_do_turno` e `turno_cruza_meia_noite`. Não identifiquei nova derivação civil independente escondida nessas alterações. `app/core/tests/test_medida_turno_do_par.py:140,157-159`, `app/core/medida_turno_do_par.py:380-389`.

**FILA 3 — Comentários desatualizados.** O cron ainda descreve a C9 como lavra exclusivamente dos separados. O comentário do fecho ainda afirma que o julgamento não muda decisão. A documentação de item por dia também precisa acompanhar a cardinalidade por par. `app/config/crons.py:556-558`, `app/ponto/turnos.py:1441-1442`, `app/escala/services/cadastro_realidade.py:78,107-112`.

A composição e a catraca por sítio após o último commit ainda não possuem execução demonstrada no anexo. A identidade Git também permanece [nao verificado], pois a cópia disponível não contém metadados Git. [nao verificado]

**Conclusão:** a mordida do N9 está correta. Os dois bloqueios são a regressão fora da classe e a possibilidade de aumento de HE sem decisão pelo escritor existente. O DIFF integral exigido pelo aval permanece [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 14:50 · sessao 04fe7e1e0599 · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a estratificacao e restringir o passivo L-130 antes do construtor | onde: app/chamados/services/validacao.py:415

**A. Conferência das premissas**

- BACKLOG.md:2247 confere. A brecha de nascimento e o universo do vigia estão comprovados em `app/chamados/models.py:3674` e `app/chamados/reconciliador.py:1842`.
- Os anexos sustentam 4.758 perguntas, 215 colaboradores, 353 carimbos, 269 respostas pelo juiz e quatro validadas. Em `indefinida`, são 127 respostas pelo juiz. A correção dos 44 também procede, pois o leitor exclui pais encerrados. Contagens efetivas em produção e quantidade de pais distintos [nao verificado]. `app/chamados/juizes.py:1783`, `app/chamados/services/disputa_emissao.py:2223`.
- Crescimento do contador, 1.454 em novembro e 964 em dezembro [nao verificado]. Isso não invalida a cura da origem.
- **Divergência nos 84:** x_4 cruza instante da coluna com resposta composta. A composta lê o instante do ato. Falta medir diretamente `respondida_sem_texto` para confirmar esse passivo. `app/chamados/models.py:5149`, `app/chamados/juizes.py:1770`.
- **Divergência nos 4.427:** a rota publicada é do colab-dia. Os 331 representam o residual detectado pela sonda. O complemento não comprova alcance individual de cada pergunta. `app/chamados/services/tarefa_do_dia.py:1198`.
- Existência do PROXIMO.md e conteúdo de `contrato_f1` [nao verificado].

**B. Escopo**

F1–F4 cabem no aval, incluindo a distribuição pelos donos conforme L-099 e L-129. Os três PROIBIDOS estão preservados no plano. A devolução indiscriminada das 84 amplia o alcance permitido pela L-130, que exige pergunta viva, competência aberta e ausência de validação e materialização. `app/docs/LEIS.md:124,151,153`, `app/chamados/services/validacao.py:415`.

**C. Lei viva**

- Corrigir o item 7 de x_2 pelas guardas da L-130.
- F4 deve respeitar C7 e a guarda de competência. `app/docs/CORTES.md:448`, `app/docs/LEIS.md:161`.
- A recusa de nascimento precisa preservar a ação do dia exigível. Hoje ela pode retirar também a elegibilidade à C11. `app/chamados/services/tarefa_do_dia.py:347`, `app/escala/services/cadastro_realidade.py:549`.

**D. PRONTO**

Verificável mediante:

- RED de nascimento com destino e preservação da ação do dia. `app/chamados/tests/test_emissao_reata_orfa.py:102`.
- Teste das quatro respostas 72012–72015 pela tela e POST existentes. `app/chamados/views.py:516`. Alcance efetivo em produção [nao verificado].
- Remedida do vigia pelo mesmo predicado, com conferência dos destinos terminais. `app/chamados/reconciliador.py:1842`.
- Bateria pela regra e DIFF monetário publicado antes do pouso. `app/docs/LEIS.md:159`, `app/ponto/services/diff_frota.py:45`.

perguntas de lei: 0

As divergências identificadas são de medição e aplicação de leis existentes. `CLAUDE.md:193`.

## 18/12 14:48 · sessao 9b072a2f9caa · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar selo e RED-CERTO, conferir demais selos | onde: bin/tests/test_suite_impacto.py:1021

## Entrega

- A raiz falsa recebe o `registro_job.py` real, com acesso às dependências da cópia julgada. (`bin/tests/test_volta_intermediaria_rc.sh:14-22`)
- O registro é direcionado para a pasta temporária, com conferência do destino antes das chamadas. (`bin/tests/test_volta_intermediaria_rc.sh:31-35`)
- A nova asserção exige os 40 registros terminados no destino temporário. (`bin/tests/test_volta_intermediaria_rc.sh:170-186`)
- Preservados os RCs, a igualdade exata do diagnóstico e os mutantes existentes. (`bin/tests/test_volta_intermediaria_rc.sh:84-169`)

## RED-CERTO

Mutantes propostos para certificação pela sessão.

| Mutante | Falha esperada |
|---|---|
| Substituir a abertura do registro por `if _JOB_ID=''; then` (`bin/volta_intermediaria.sh:31`) | Registros ausentes |
| Retirar o desvio de `REGISTRO_JOB_RAIZ` (`bin/tests/test_volta_intermediaria_rc.sh:14`) | Guarda recusa antes da escrita |
| Substituir o trap de fechamento por `:` (`bin/volta_intermediaria.sh:33`) | Registros sem estado terminado |

Execução dos mutantes [nao verificado].

## Censo dos demais selos

| Selo | Cópia da porta | Julgamento |
|---|---|---|
| `bin/tests/test_suite_impacto.py` | 112-115, 1044, 1075 | 1021, igualdade integral do stderr |
| `bin/tests/test_suite_motivo.sh` | 54 | 112, stderr |
| `bin/tests/test_suite_rota_pista.sh` | 41 | 351, stderr |
| `bin/tests/test_rm_com_guarda.sh` | 114 | 186, stderr |
| `bin/tests/test_suite_impacto_host_mundo.sh` | 170 | 354-355, saída combinada |
| `bin/tests/test_suite_pista_c16.sh` | 319 | 180, 200, saída combinada |
| `bin/tests/test_acorda.sh` | 359 | 424, 476, saída combinada e linha exata |
| `bin/tests/test_suite_pouso_na_pista.sh` | 1009 | 357, 635, trecho exato do stdout |

O caso de `test_suite_impacto.py:1021` apresenta a mesma vulnerabilidade à mensagem adicional do registro. Resultado em execução [nao verificado].

Há também cópias destinadas à extração de funções ou importação de código em `test_sombra_captura_teste.sh:15`, `test_sombra_bloco_falhou_rc.sh:15`, `test_pista_certifica.sh:66` e `test_rc_sem_colher.sh:90-91`.

## Conferência

- `bash -n`, compilação em memória dos blocos Python e `git diff --check` passaram. (`bin/tests/test_volta_intermediaria_rc.sh:1-188`)
- `/tmp` retornou sistema de arquivos somente leitura. Execução do selo e isolamento efetivo [nao verificado].
- A varredura final encontrou somente `app/.git` e `bin/.git`. O único arquivo modificado é `bin/tests/test_volta_intermediaria_rc.sh`.

LEI-AKITA: origem=volta intermediaria, testemunha=registro do job, RED=bin/tests/test_volta_intermediaria_rc.sh, quem-mais-le=ninguem na fatia a, juizes novos=0, padrao=n/a (instrumento).

## 18/12 14:40 · sessao 7354989fa091 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho 46 | proximo: Code executar os REDs na BASE, suite e mutantes F1 | onde: app/ponto/services/esmeril_espelho.py:184

## Entrega F1

- A1 e A6 consultam um único mapa de `dia_das_batidas` por colaborador, usando as PKs das batidas de `bs`. `app/ponto/services/esmeril_espelho.py:182-191`
- Removida exclusivamente a linha J que registrava os dois sítios. Restam 46 ocorrências J, contadas estaticamente. `app/ponto/tests/test_contract_no_batida_date.py:363,444`
- Quatro testes RED escritos pela porta real, com batidas gravadas, vínculo, células e motor real. `app/ponto/tests/test_esmeril_espelho.py:83-192`

Sintaxe dos três arquivos conferida por AST. Execução Django, RED na BASE, suite e morte dos mutantes [nao verificado]. [nao verificado]

## D1 — Prova da identidade

1. O motor recebe `bs`, selecionadas pelo universo apurável, com pad de um dia. `app/ponto/services/esmeril_espelho.py:167-177`
2. O motor copia as batidas e remove duplicatas, conservando os objetos sobreviventes. A entrada do turno é uma dessas batidas. `app/ponto/motor_calculo_v2.py:1000-1015,2516,2604-2607`, `app/ponto/turnos.py:1426`
3. O adaptador extrai `t.entrada.timestamp`. Quando há substituição pela ata, o motor exige localizar a batida correspondente antes de acrescentar o período. `app/ponto/adaptador_motor.py:71-80`, `app/ponto/motor_calculo_v2.py:650-659,687-694,736`
4. As classes de motor constroem `PeriodoCalculo.entrada` localizando aquele instante. O resultado recebe esse período. `app/ponto/motor_calculo_v2.py:73-79,2742-2744,2778,3045,3190,3501,3833`
5. A unicidade de `(colaborador, timestamp)` impede duas batidas gravadas do mesmo colaborador no mesmo instante. A restrição está declarada no modelo e na migration. `app/ponto/models.py:111`, `app/ponto/migrations/0007_batida_aprovada_em_justificativa_saida_informada_and_more.py:67`
6. O mapa do juiz abrange o pad de dois dias à esquerda e um à direita, cobrindo integralmente a janela de `bs`. `app/ponto/turnos.py:1861,3187,3229-3231`

Assim, o instante permite recuperar inequivocamente a PK de entrada dentro do universo gravado. A consulta usa indexação direta, sem valor reserva. `app/ponto/services/esmeril_espelho.py:182-191`

## REDs esperados

Datas dos turnos das fixtures em agosto de 2026.

| Caso | Resposta pela regra | Esperado na BASE |
|---|---|---|
| R1 — A1 | 03, 05 e 07/08 | 04, 06 e 08/08. Falha na comparação dos dias. `app/ponto/tests/test_esmeril_espelho.py:151` |
| R2 — A6 | 03, 05 e 07/08, com 60 min de HE por período | 04, 06 e 08/08. Falha na comparação dos dias. `app/ponto/tests/test_esmeril_espelho.py:166-167` |
| R3 — Diurno | 03, 05 e 07/08 | Mesmos dias. Controle incorporado aos testes R1 e R2. `app/ponto/tests/test_esmeril_espelho.py:142,159` |
| R4 — A1 | Dois dias distintos. A1 ausente | Três datas civis distintas produzem A1 indevidamente. `app/ponto/tests/test_esmeril_espelho.py:179` |
| R4 — A6 | 03, 03 e 05/08 | 03, 04 e 06/08. Falha na comparação dos dias. `app/ponto/tests/test_esmeril_espelho.py:192` |

R4 conserva as três ocorrências de A6, inclusive a repetição do dia 03/08. A1 continua contando dias distintos. `app/ponto/services/esmeril_espelho.py:184-194`

As fixtures de A1 e R4 utilizam DNA específico na célula seguinte para obter os minutos exigidos pelo motor vigente, que ainda consulta os marcos pela data civil da entrada. `app/ponto/motor_calculo_v2.py:2306,3146`, `app/ponto/tests/test_esmeril_espelho.py:147-148,175-176,187-188`

Todos os resultados esperados acima têm execução [nao verificado].

## Quem mais lê

- `anomalias_do_colab` publica dias e contagens, consumidos pela ponte do copiloto. `app/ponto/services/esmeril_espelho.py:206-215`, `app/api/views_mensageria.py:1825`
- `anomalias_da_frota` agrega as ocorrências para a lavra consumida pelo comando `esmeril_espelho`. `app/ponto/services/esmeril_espelho.py:240-256,334`, `app/ponto/management/commands/esmeril_espelho.py:17`
- `pautas_do_esmeril` lê a lavra e seleciona as assinaturas de cadastro. `app/ponto/services/pautas_do_esmeril.py:15-19,27-40`
- `escala_certa` utiliza a porta `so_escala=True`, cujo retorno antecede A1 e A6. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:107-111`

## Mutantes

Patches relativos à raiz `app/`, com três linhas de contexto.

### f1_a1_le_entrada

Restaura a derivação civil exclusivamente em A1. Deve morrer nos testes R1 e R4-A1. `app/ponto/tests/test_esmeril_espelho.py:136,169` [nao verificado].

```diff
--- a/ponto/services/esmeril_espelho.py
+++ b/ponto/services/esmeril_espelho.py
@@ -181,7 +181,7 @@
             # O periodo conserva o instante da batida de entrada; a PK identifica a resposta do juiz.
             pk_por_instante = {b.timestamp: b.pk for b in bs}
             dia_por_pk = dia_das_batidas(c, ini, fim)
-            grandes = sorted({dia_por_pk[pk_por_instante[p.entrada]] for p in r.periodos
+            grandes = sorted({timezone.localtime(p.entrada).date() for p in r.periodos
                               if (p.minutos_saida_antecipada or 0) > 180 or (p.minutos_atraso or 0) > 180})
             if len(grandes) >= 3:
                 sig['A1'] = grandes
```

### f1_a6_le_entrada

Restaura a derivação civil exclusivamente em A6. Deve morrer nos testes R2 e R4-A6. `app/ponto/tests/test_esmeril_espelho.py:153,181` [nao verificado].

```diff
--- a/ponto/services/esmeril_espelho.py
+++ b/ponto/services/esmeril_espelho.py
@@ -188,7 +188,7 @@
             he = collections.defaultdict(list)
             for p in r.periodos:
                 if (p.minutos_extra or 0) >= 10:
-                    he[round(p.minutos_extra / 10)].append(dia_por_pk[pk_por_instante[p.entrada]])
+                    he[round(p.minutos_extra / 10)].append(timezone.localtime(p.entrada).date())
             maior = max(he.values(), key=len) if he else []
             if len(maior) >= 3:
                 sig['A6'] = sorted(maior)
```

**LEI-AKITA:** origem=`assinaturas_do_colab`, testemunha=`dia_das_batidas`, RED=`ponto.tests.test_esmeril_espelho`, juízes novos=0. `app/ponto/services/esmeril_espelho.py:182-194`

## 18/12 14:40 · sessao d8f2bcfd0e0d · CONFERENCIA-[nome]-1812-1420 · verificador · origem=Code

RESUMO: verde | proximo: executar as fatias autorizadas | onde: app/folha/retrato_folha.py:1260

**A. Conferência**

- **Item 1.** Confere. O toggle ligado exclui tipos sem uso no recorte. Teste explícito em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314` e pedido em `app/docs/PROMPTS.md:1524`.
- **Item 2.** Confere. O link envia os três parâmetros, mas ambas as views os ignoram. UI-SETAS-CLASSE é a dona adequada. `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100,458-477`, `app/docs/BACKLOG.md:3380`.
- **Item 4.** x_2 esclarece corretamente a diferença entre o fio agregado da pessoa, o fio por dia e o defeito cadastral. A foto já guarda as publicações diárias e os avisos separadamente. `app/folha/fora_da_folha.py:252-284`, `app/folha/retrato_folha.py:1298-1311`.

**B. Escopo.** x_2 cabe no aval literal, preservando as obras existentes, a retenção e as autoridades atuais. Os dois PROIBIDOS permanecem respeitados no plano. `CLAUDE.md:31-33`, `app/docs/LEIS.md:124,151`.

**C. Leis.** Nenhuma oposição identificada. LEI-AKITA 2, L-099 e L-129 sustentam a solução. O complemento distingue corretamente sem porta de sem leitura. Deve ser preservado também o fio publicado `chamado` e a regra específica dos dias agrupados sob LIMBO. `CLAUDE.md:14`, `app/docs/LEIS.md:124,151`, `app/docs/CORTES.md:498,567-572`, `app/folha/fora_da_folha.py:90-95`, `app/chamados/services/tarefa_do_dia.py:838`.

**D. PRONTO verificável.**

- Item 1 — smoke conforme e teste de filtro citado. [nao verificado]
- Item 2 — RED/GREEN do clique, conferindo empresa, mês e ano selecionados, incluindo entradas inválidas. `app/folha/tests/test_volta_do_fechamento.py:125-145,235-245`.
- Item 4 — teste com dois dias de fios diferentes, igualdade por data nas duas partes, aviso CADASTRO separado e preservação de sem porta/sem leitura. `app/folha/retrato_folha.py:1057-1060,1294-1311`.

**Produção:** horários, ocorrência de 11→12/2026, fios de 13/12 e 16/12, 290 dias, 78 colaboradores, 273/17 e confirmação dos itens 3, 5 e 7 [nao verificado]. Não alteram o enquadramento técnico. O item 6 continua aguardando contraprova [nao verificado].

Testes executados e PRONTO alcançado [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 14:37 · sessao 525c957ea8bd · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO e resolver incompatibilidade do selo legado da volta | onde: bin/tests/test_volta_intermediaria_rc.sh:63

## Entrega

Os sete arquivos autorizados estão na cópia.

- `bin/registro_job.py::reserva, rodando, termina, recupera, executa, medida` — escritor único, trava por ID, transições e medição. (`bin/registro_job.py:245`)
- `bin/suite.sh::_job_fecha, _rp_executa` — registro das rotas VM e pista, com conservação do ID no `--na-vez`. (`bin/suite.sh:41`, `bin/suite.sh:211`, `bin/suite.sh:698`)
- `bin/volta_intermediaria.sh::_job_fecha, _roda_host` — registro da decisão e preservação do RC. (`bin/volta_intermediaria.sh:19-38`)
- `bin/acorda.py::_executa, _passagem, main` — lançamento registrado e vínculo entre pai e filho. (`bin/acorda.py:195`, `bin/acorda.py:257`)
- `bin/sombra.sh::_job_fecha` — registro na chamada direta. (`bin/sombra.sh:68`)
- `bin/suite_impacto_host.sh::_job_fecha` — registro da bateria e causa da indisponibilidade de bwrap. (`bin/suite_impacto_host.sh:18`, `bin/suite_impacto_host.sh:312`)
- `bin/tests/test_registro_job.sh` — casos R1 a R10, escritos antes da cura. (`bin/tests/test_registro_job.sh:59`)

A publicação das atualizações reutiliza `colher_rc._publica` por import. A reserva utiliza link exclusivo. (`bin/registro_job.py:175-218`, `bin/colher_rc.py:66`)

## RED-CERTO

Mutantes propostos. A morte de cada mutante permanece **[nao verificado]**.

| Caso | Mutante de uma linha |
|---|---|
| R1 | Devolver `0` ao final de `executa`, perdendo o RC original. (`bin/registro_job.py:404`) |
| R2 | Substituir `os.link` por `os.replace` na reserva exclusiva. (`bin/registro_job.py:183`) |
| R3 | Desativar a condição que protege um registro terminado. (`bin/registro_job.py:328`) |
| R4 | Retirar o temporizador do prazo de operação. (`bin/registro_job.py:37`) |
| R5 | Permitir recuperação apenas pela morte do dono, ignorando o executor. (`bin/registro_job.py:340`) |
| R6 | Gravar `id_pai=None`. Contraprova adicional: abrir outro ID no `--na-vez`. (`bin/registro_job.py:256`, `bin/suite.sh:62`) |
| R7 | Tornar falsa a condição de abertura do registro em cada porta, individualmente. Na ACORDA, retirar a entrada `executa` do lançamento. (`bin/tests/test_registro_job.sh:199`, `bin/acorda.py:200`) |
| R8 | Acrescentar o vetor `comando` à publicação do registro em `executa`. (`bin/registro_job.py:404`) |
| R9 | Introduzir uma escrita direta em `logs/registro_jobs` por outro arquivo da fixture descartável. (`bin/tests/test_registro_job.sh:306`) |
| R10 | Incluir `SEM CAUSA` no numerador. Contraprova adicional: ignorar o `r.rc` descoberto. (`bin/registro_job.py:586`, `bin/registro_job.py:519`) |

## Pendências

- O selo legado da volta copia o script sem o módulo e exige igualdade exata da saída de diagnóstico. O aviso obrigatório de ausência do registro cria incompatibilidade com essa expectativa. O selo está fora dos sete arquivos autorizados. (`bin/tests/test_volta_intermediaria_rc.sh:16`, `bin/tests/test_volta_intermediaria_rc.sh:63-64`)
- A identidade do container permanece ausente. A recuperação conserva aberto o registro quando a morte do executor externo está indeterminada. (`bin/registro_job.py:287`, `bin/registro_job.py:340`)
- A medida reconcilia a vida dos processos por leitura. A recuperação persistente ocorre na abertura seguinte. (`bin/registro_job.py:366`, `bin/registro_job.py:556`)
- Nenhuma exclusão de porta por necessidade comprovada de alterar selo pétreo. A compatibilidade funcional desses selos permanece **[nao verificado]**.

## Conferência

- `bash -n`, compilação Python em memória e `git diff --check` passaram.
- `/tmp` retornou sistema de arquivos somente leitura. R1–R10, mutantes e duração do selo **[nao verificado]**.
- `python3 -m py_compile` não foi executado devido à proibição de criar bytecode.
- A varredura final retornou somente `app/.git` e `bin/.git`. Os únicos arquivos novos são `bin/registro_job.py` e `bin/tests/test_registro_job.sh`.

LEI-AKITA: origem=portas de lancamento, testemunha=registro do job, RED=bin/tests/test_registro_job.sh, quem-mais-le=ninguem na fatia a, juizes novos=0, padrao=n/a (instrumento).

Certificação pendente pelo Code e pelo opus verificador.

## 18/12 14:36 · sessao 8e6e0360dabb · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: verde | proximo: construir as fatias autorizadas | onde: app/folha/views.py:87

**A. Conferência**

- Item 1 confere. Tipos com uso zero aparecem quando o toggle está desligado (`app/docs/PROMPTS.md:1524`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314`).
- Item 2 confere. O link envia os três parâmetros e as duas views os ignoram. A dona é UI-SETAS-CLASSE (`app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100,458-475`, `app/docs/BACKLOG.md:3380`).
- Item 4: x_2 corrige a interpretação. O resumo agrega o fio por pessoa e o detalhe registra o defeito cadastral por dia (`app/folha/fora_da_folha.py:98-116`, `app/folha/retrato_folha.py:1189-1221`).

**B. Escopo:** cabe no aval. As duas obras já existem. A cura proposta reutiliza os juízes publicados e respeita L-099 e L-129 (`app/docs/BACKLOG.md:2715,3380`, `app/docs/LEIS.md:124,151`).

**C. Lei:** compatível. Aplicar “sem porta” ao fio `nada` e preservar `nao_sei` como “sem leitura”, conforme LU-05 e DESENHOS-DA-NOITE (`app/docs/CORTES.md:572`, `app/docs/PROMPTS.md:2315`, `app/folha/fora_da_folha.py:90-95`).

**D. PRONTO:** verificável mediante:

- Item 1: smoke do toggle (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314`).
- Item 2: inverter o contrato atual e testar o clique com empresa e competência preservadas (`app/folha/tests/test_volta_do_fechamento.py:125`).
- Item 4: testar dias com fios distintos e aviso cadastral, conferindo resumo e detalhe contra `tarefas_retencao` (`app/folha/portas_retencao.py:328-355`).

**Produção:** 290 dias, 78 colaboradores, 273 colab, 17 admin, os fios de 13/12 e 16/12 e as confirmações visuais [nao verificado]. A soma 273 + 17 = 290 confere no dado fornecido. Esses números não alteram a decisão estrutural (`app/docs/LEIS.md:60,124,151`).

perguntas de lei: 0

## 18/12 14:35 · sessao c559b9036b38 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 2 | proximo: aplicar os diffs e repetir os REDs | onde: app/ponto/motor_calculo_v2.py:750

- **c65:** defeito preexistente na main. A expectativa de 15/11 está correta. (`app/ponto/motor_calculo_v2.py:750`, `app/docs/LEIS.md:119`).
- **c72 D16:** erro na comparação das chaves do teste. As demais asserções se sustentam pela leitura do código. (`app/ponto/turnos.py:1616`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1551`).

## 1. Caminho do c65

### Atas e reivindicação

Os dois registros são S gravadas em 16/11, às 04h e 08h. Ambas as atas reconhecem essas batidas como entrada e saída. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1187–1189,957–969`).

| Ata | Marcos | Distâncias em minutos | L-084 |
|---|---|---:|---|
| 15/11 | 23:00–10:00 | 300 / 120 | Mantém os papéis |
| 16/11 | 00:00–12:00 | 240 / 240 | Cala os papéis |

Fonte: `app/ponto/tests/test_intervalo_pre_assinalado.py:1170–1189`, `app/ponto/motor_calculo_v2.py:2371–2375`.

A segunda ata sai no PASSO 1. A primeira publica `{16/11 04:00: E, 16/11 08:00: S}`. O conjunto `atas_recusadas` fica vazio, pois nenhuma segunda ata chegou a disputar aqueles minutos. (`app/ponto/turnos.py:1711–1723,1742–1746,1812–1819`).

### Pareamento e mudança do dia

| Etapa | Resposta |
|---|---|
| Juiz inicial | Mapa vazio. `_dia_do_turno` publica entradas gravadas E, e o lote contém duas S. (`app/ponto/motor_calculo_v2.py:981–994`) |
| Pareamento alimentado pela ata | E04–S08, período fechado de 240 minutos. (`app/ponto/turnos.py:873–894,1390,1428,1497`) |
| Dia geométrico | 15/11. A entrada 04h é anterior a 10h e a distância modular até 23h é 1.140 minutos, superior a 90. A saída 08h cabe no envelope da véspera, encerrado às 14h de 16/11. (`app/ponto/turnos.py:78–88,234–237,308–315`) |
| Alimentação do mapa | `04:00 → 15/11`, publicada pela cura. (`app/ponto/motor_calculo_v2.py:582–590`) |
| Releitura da ata | `_periodos_pelo_marco` enumera as datas civis das batidas. Examina somente 16/11. (`app/ponto/motor_calculo_v2.py:639–640,672`) |
| Aceitação indevida | A consulta informa somente as recusas por colisão. A segunda ata está fora desse conjunto e o leitor devolve seu período completo. (`app/ponto/motor_calculo_v2.py:677`, `app/ponto/juiz_batida.py:415–425`) |

**O dia vira 16/11 exatamente na linha 750:**

```python
_dmap[ent] = dia
```

A linha 755 também registra o aceite integral do par como pertencente ao dia 16. O laço mensal lê essa atribuição na linha 2865, grava-a na linha 3069 e entrega o mapa na linha 3301. (`app/ponto/motor_calculo_v2.py:745–760,2865,3069,3301`).

### Vínculo e limites da chamada

- O teste instancia o motor do primeiro vínculo, encerrado em 15/11, e chama `calcular_mes` abrangendo 15–16/11. Ambos os dias passam pelos limites inclusivos da chamada. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1176–1178,971–985,1190–1191`, `app/ponto/motor_calculo_v2.py:2926–2929`).
- A releitura da segunda ata seleciona sua geradora. Além disso, `eh_dia_trabalho` e `marcos_do_dia` consultam a célula do colaborador pela data solicitada, inclusive quando o vínculo recebido pelo motor é o primeiro. (`app/ponto/juiz_batida.py:319–329`, `app/escala/alimentacao.py:285–301`, `app/escala/models.py:1234–1243,1264–1282`).
- Com o dia errado já atribuído, a L-084 diária julga os marcos de 16/11. Os 240 minutos passam pelo ramo legado, abaixo do gatilho de 360 minutos, com desconto e indenização zerados. (`app/ponto/motor_calculo_v2.py:2961–2985,2120–2146,3344–3351`).

### O que faria a main

A main também entregaria **16/11, 240 trabalhados, desconto zero e indenização zero**, por um caminho ligeiramente diferente.

O lado removido de x_5 mostra que ela já descartava a segunda ata pela L-084 antes da disputa. Porém, a alimentação do mapa com a entrada gravada S ainda não existia. A releitura da ata de 16/11 conservava o período e a atribuição mensal recaía na data civil pela ausência da entrada no mapa. (`x_5`, lado removido, `app/ponto/turnos.py:1708–1718`, `app/ponto/motor_calculo_v2.py:571–580,729–736,2655–2666,3050–3096`).

Execução independente da main [nao verificado].

### A resposta pela regra

- **L-084:** 300/120 mantém a primeira ata apta a publicar papéis. 240/240 silencia a segunda. (`app/docs/LEIS.md:118`, `app/ponto/turnos.py:1703–1714`).
- **L-085:** o período pertence ao plantão reconhecido de 15/11. (`app/docs/LEIS.md:119`, `app/ponto/turnos.py:308–315`).
- **L-132:** protege o novo par após a troca de vínculo. Nesta fixture existe um único par. O ramo de virada exige um par anterior fechado e a confirmação dos dois juízos. (`app/docs/LEIS.md:155`, `app/ponto/motor_calculo_v2.py:2826–2827,2871–2901`).
- **Reivindicação:** a primeira ata que publica conserva os minutos que reivindicou. (`app/ponto/turnos.py:1803–1819`).

**Veredito: 15/11, 240 minutos, desconto zero, indenização zero.** A falha expõe o defeito da main que permaneceu na releitura da ata. A correção de D16 na publicação dos papéis está certa. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1193–1206`, `app/ponto/motor_calculo_v2.py:2182–2221`).

## 2. Falha c72 D16

`papel_por_minuto_da_ata` publica chaves `datetime` locais, sem fuso, truncadas ao minuto. O teste compara timestamps com fuso, produzidos por `instante()` e `localizar()`. (`app/ponto/turnos.py:1616–1617`, `app/ponto/tests/test_intervalo_pre_assinalado.py:17–18,1551`, `app/ponto/motor_calculo_v2.py:73–79`).

Corrigida a chave, a leitura sustenta todas as asserções seguintes:

| Asserção | Fundamentação |
|---|---|
| `atas_recusadas == set()` | A primeira ata tem distâncias 300/210 e sai pela L-084. A segunda, 60/0, publica os papéis. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1530–1552`, `app/ponto/turnos.py:1711–1714,1812–1819`) |
| Um período 04–08 | A ata de 16 recupera os instantes das batidas e aceita o par integral. (`app/ponto/motor_calculo_v2.py:663–760`) |
| Dia 16/11 | A entrada gravada S recebe a data da ata efetivamente aceita. (`app/ponto/motor_calculo_v2.py:745–755,2865,3069`) |
| Medidas `(240, 0, 0)` | Janela desligada. Duração declarada, ausência de pausa batida e bruto de exatamente 240 minutos acionam a guarda de jornada curta. (`app/ponto/tests/test_intervalo_pre_assinalado.py:915–918`, `app/ponto/motor_calculo_v2.py:2182–2221,3344–3351`) |
| Lista CxR vazia | A lista reinicia vazia. O julgamento diário 60/0 é negativo e a pontualidade conserva essa resposta. (`app/ponto/motor_calculo_v2.py:2719,1686–1694,2488,2652,2414–2444,3303`) |
| Partição | Previsto de 300 minutos, trabalhado de 240, HE zero e pendente zero. `240 + 0 + 0 = 240`. (`app/escala/utils.py:2421–2435`, `app/ponto/motor_calculo_v2.py:3401–3420`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1383–1388`) |

Execução das asserções posteriores à falha da chave [nao verificado].

## 3. Correções mínimas

### Teste — D16 [nao verificado]

Normalizar a chave esperada conforme o contrato do publicador. (`app/ponto/turnos.py:1616–1617`).

```diff
diff --git a/app/ponto/tests/test_intervalo_pre_assinalado.py b/app/ponto/tests/test_intervalo_pre_assinalado.py
--- a/app/ponto/tests/test_intervalo_pre_assinalado.py
+++ b/app/ponto/tests/test_intervalo_pre_assinalado.py
@@ -1548,7 +1548,9 @@
         # D-1: |04-23|=300 e |08-11:30|=210. D: |04-03|=60 e 0.
         papeis = papel_por_minuto_da_ata(self.colab, vespera, DIA,
                                        celulas={vespera: ata1, DIA: ata2}, batidas=lote)
-        self.assertEqual({lote[0].timestamp: 'E', lote[1].timestamp: 'S'}, papeis)
+        self.assertEqual({
+            localizar(b.timestamp).replace(tzinfo=None, second=0, microsecond=0): papel
+            for b, papel in zip(lote, ('E', 'S'))}, papeis)
         self.assertEqual(set(), papeis.atas_recusadas)
         motor = self.motor(segundo)
         # 240 minutos fechados, duração declarada de 60, sem batida de pausa:
```

### Produção — c65

Transportar a autoria dos minutos no próprio resultado da publicação dos papéis. O leitor posterior consulta essa resposta antes de substituir o período. Isso também permite que uma ata de 16/11 efetivamente aceita corrija a geometria da véspera, conforme o controle c64 e D16. (`app/ponto/turnos.py:1812–1819`, `app/ponto/tests/test_intervalo_pre_assinalado.py:987–1022,1523–1563`).

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -46,8 +46,9 @@
 class _TurnosComAta(list):
-    def __init__(self, turnos, recusadas, batidas):
+    def __init__(self, turnos, recusadas, batidas, dia_por_minuto=None):
         super().__init__(turnos)
         self.atas_recusadas = recusadas
         self.batidas = batidas
+        self.dia_por_minuto = dia_por_minuto or {}
 
 def data_local(ts):
     """Data LOCAL (TZ do projeto) de um ts aware; None-safe. Publico:
@@ -1508,7 +1509,8 @@
     turnos = _fechar_aberto_na_pausa_sem_volta(turnos, bs, marcos_por_dia, cont_max_s, ultima_batida)
     # O partido (intra_max_s=0) usa os marcos internos como bordas de blocos.
     recusadas = getattr(papel_por_minuto, 'atas_recusadas', ()) if intra_max_s else ()
-    return _TurnosComAta(turnos, recusadas, batidas)
+    dia_por_minuto = getattr(papel_por_minuto, 'dia_por_minuto', None)
+    return _TurnosComAta(turnos, recusadas, batidas, dia_por_minuto)
 
 def marcos_do_template(te):
     """(marcos_intervalo, marcos_borda) com que o juiz pareia os turnos de um TipoEscala: o par de intervalo
@@ -1556,6 +1558,7 @@
 class _PapeisDaAta(dict):
     def __init__(self):
         super().__init__()
         self.atas_recusadas = set()
+        self.dia_por_minuto = {}
 
 
@@ -1816,6 +1819,8 @@
             continue
         for _m in _orfas:
             out[_m] = 'X'
+            out.dia_por_minuto[_m] = _d
         out.update(_reiv)
+        out.dia_por_minuto.update(dict.fromkeys(_reiv, _d))
         # A ATA DECLARA A PAUSA (R2b, aval Ronald 27/09 21:2x; LEI-AKITA 2 -- celula soberana).
         # Ate aqui as luzes de INTERVALO (`hii`/`hfi`) sairam deste mapa MUDAS: o juiz as devolve sem
@@ -1841,6 +1846,7 @@
         if len(_iv_distintas) >= 2:
             for _m in _iv_distintas:
                 out[_m] = 'Xi'
+                out.dia_por_minuto[_m] = _d
     return out
 
 
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -589,10 +589,11 @@
                     and (getattr(entrada, 'tipo', '') or '').upper()[:1] != 'E'):
                 mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)
     trio = periodos_de_turnos(turnos)
-    return _periodos_pelo_marco(motor, batidas, trio)
+    return _periodos_pelo_marco(motor, batidas, trio,
+                               dia_por_minuto=getattr(turnos, 'dia_por_minuto', None))
 
 
-def _periodos_pelo_marco(motor, batidas, trio):
+def _periodos_pelo_marco(motor, batidas, trio, *, dia_por_minuto=None):
     """O MARCO manda, nunca o tipo gravado (E3 completa, ordem Ronald 26/09).
 
     O PROBLEMA, com nome e numero: em 23/09 o col369 bateu 07:01 E, 13:00 S, 13:59 S e 14:59 E. A
@@ -694,6 +695,12 @@
         ent, sai = resp.get('entrada'), resp.get('saida')
         if not ent or not sai:
             continue
+        # A releitura não pode tomar minutos já publicados por outra ata. [nao verificado]
+        if dia_por_minuto and any(
+            dia_por_minuto.get(_minuto(p['instante_luz']).replace(tzinfo=None), dia) != dia
+            for p in resp.get('papeis', ()) if p.get('acesa') and p.get('instante_luz')
+        ):
+            continue
         ent, _ok_e = _instante_real(ent)
         sai, _ok_s = _instante_real(sai)
         if not (_ok_e and _ok_s):
```

A correção conserva a distinção entre silêncio pela L-084 e recusa por colisão. Essa distinção importa porque o adaptador exclui períodos associados às recusas publicadas. (`app/ponto/turnos.py:1713,1812–1819`, `app/ponto/adaptador_motor.py:54–78`).

### Quem mais lê o sítio

- Montagem dos períodos nos motores (`app/ponto/motor_calculo_v2.py:3333,3442,3699,3993`).
- Pareamento do colaborador e turno vivo (`app/ponto/turnos.py:1904,1957–1960,2303–2310`).
- Fechamento por fatia e reaproveitamento dos papéis no ato (`app/ponto/services/fechamento.py:394–418`, `app/ponto/juiz_batida.py:270–279`).
- Vigia da autoridade (`app/ponto/management/commands/vigiar_motor_autoridade.py:65`).

### RED e controles

| Caso | Resultado exigido |
|---|---|
| RED c65 | 15/11, 240/0/0, recusadas vazias e mapa da entrada em 15. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1193–1206`) |
| D16 | 16/11, 240/0/0, CxR vazia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1551–1563`) |
| c64 — ata prevalece sobre geometria | Ata aceita de 16 conserva seu dia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:987–1022`) |
| c64 — mapa vazio | Ata completa recupera o período mesmo sem entrada reconhecida pelo pareador. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1031–1054`) |
| c65 — duas atas aceitas | Cada par conserva seu próprio dia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1131–1163`) |

**Validação:** ambos os blocos passaram por `git apply --check` na cópia, sem aplicação dos patches. Execução Django, suíte pós-correção e impacto em produção [nao verificado]. [nao verificado]

## 18/12 14:34 · sessao ee979034f442 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: vermelho | proximo: completar a estratificação e o contrato do passivo | onde: app/docs/CORTES.md:713

**A. Conferência**

- A obra consta em `app/docs/BACKLOG.md:2247`. O vigia e a ausência de predicado seco conferem em `app/chamados/management/commands/reconciliar_chamados.py:132`.
- 4.758 perguntas, 215 colaboradores, novembro 1.454, dezembro 964, crescimento, 209 indefinidas, 99 furos, 4 validadas e perguntas 72012–72015 com as quatro horas indicadas: [nao verificado]. Não impedem reconhecer o defeito de origem.
- x_2 corrige adequadamente os 353 para 269 respondidas e 84 sem texto, conforme L-130. As quantidades permanecem [nao verificado]. Os 44 são sem pai ativo encontrado. Os 171 e os 44 permanecem [nao verificado]. `app/chamados/juizes.py:1783–1793`; `app/chamados/services/disputa_emissao.py:2223–2228`.
- Existência do PROXIMO.md e identidade Git do hash: [nao verificado].

**B. Escopo**

F1, F2 e F4 cabem no aval. F3 restringe o residual pela L-099 e L-129, corretamente. Preservar conversas legítimas também procede. Nenhum PROIBIDO é contrariado pelo plano. `app/docs/LEIS.md:124,151`; `app/chamados/models.py:3443–3451,3674–3685`; `app/chamados/services/validacao.py:777–842`.

**C. Leis vivas**

Dois pontos pendentes:

- A estratificação obrigatória por causa e colab-dia, com falsos positivos e negativos zerados, ainda carece de prova. `app/docs/CORTES.md:713`; `CLAUDE.md:234–238`.
- Os 84 pares ilegais exigem tratamento pela L-130, com trilha e autorização própria quando aplicável à competência entregue. F4 deve respeitar C7 e a proteção da competência guardada. `app/docs/LEIS.md:153,161`; `app/docs/CORTES.md:638,448`.

**D. PRONTO**

Verificável por:

- RED dos nascimentos sem destino, preservando batida e ação alcançável. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`.
- Tela e POST das quatro respostas pela validação existente. `app/chamados/views.py:516–535`.
- Série do mesmo contador, preservando seu universo. `app/chamados/reconciliador.py:1842–1863`.
- DIFF financeiro por dia antes do pouso e certificação pela bateria. `app/ponto/services/dia_pago.py:160`; `app/docs/LEIS.md:159`.

Testes e DIFF executados: [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 14:33 · sessao bc312154c043 · ORFAS-VOLTOU · leitura · origem=Code

RESUMO: vermelho | proximo: RED da validacao das quatro respostas pelo fio administrativo | onde: app/chamados/services/fio.py:260

## 1. Caso de origem

As quatro perguntas pertencem à disputa 8979, aberta, com chamado-pai 45261, também aberto. Todas estão respondidas, sem validação e sem chamado de destino, no dia 11/12. Fonte: anexo `x_3_x_2_medida.txt.txt:16–19`.

| Pergunta | Motivo | Resposta | Marco cobrado |
|---|---|---|---|
| 72012 | `saida_sem_entrada` | 08:00 | `hi` |
| 72013 | `intervalo_saida` | 12:00 | `hii` |
| 72014 | `intervalo_volta` | 13:00 | `hfi` |
| 72015 | `orfao_14h` | 17:00 | `hf` |

O mapa dos motivos para seus respectivos marcos está em `app/chamados/juizes.py:1034–1039`.

### Por onde o admin chega

| Tela | O que acontece com as quatro | Onde |
|---|---|---|
| Central de Chamados, cartão do dia | **Somem.** A ausência do destino faz `chamado_que_lista` atribuir as quatro ao pai 45261. | `app/chamados/services/fio.py:98–118,331–347` |
| Central de Chamados, cartão do pai | O crédito pelas respostas pode produzir o verbo VALIDAR e abrir a validação inline. A disputa efetivamente eleita está [nao verificado]. | `app/chamados/services/raiox.py:150–175`; `app/chamados/views_cobrar.py:145–172,205–226`; `app/templates/chamados/partials/_lista_chamados.html:82–84` |
| Modal do fio | Aparece no cartão do pai se a carga incluir a disputa 8979 e as guardas permitirem validar. | `app/chamados/services/fio.py:260–276,380–386`; `app/templates/chamados/partials/modal_fio.html:285–322` |
| Detalhe local do pai | Existe formulário de validação. Depende da disputa carregada e do estado de aplicação da pergunta. | `app/chamados/services/acoes_chamado.py:351–381`; `app/templates/chamados/partials/_pergunta_card.html:105–111` |
| **Fio completo do colaborador** | **Some a porta de validação.** A view carrega as perguntas e aceita o POST do fio, mas o template não apresenta o formulário correspondente. | `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298` |
| Disputas administrativas | As quatro aparecem na disputa aberta. O formulário oferece encerramento motivado. A resposta sem veredito impede seu encerramento por silêncio. | `app/chamados/views_disputa_admin.py:43–77`; `app/templates/chamados/disputa_admin.html:16–35`; `app/chamados/models.py:2274–2287` |
| Calendário, Resolver dia | Respondidas vivas ficam fora de `_perg_aberta` e impedem o último recurso. Se forem as únicas perguntas vivas do dia, a oferta desaparece. A existência de outras perguntas está [nao verificado]. | `app/colaboradores/services/calendario.py:96–103,177–182,570–611,854,892` |
| Fora da Folha | A tarefa pode encaminhar ao cartão do pai. O destino é reconferido quanto ao dia, pergunta, vitalidade, formulário e permissão. A retenção efetiva desse dia está [nao verificado]. | `app/chamados/services/tarefa_do_dia.py:150–183,997–1061`; `app/chamados/services/fio.py:405–445` |
| Validação em lote | As perguntas respondidas vivas entram no universo global. A apresentação individual do lote depende da classe A e do limite de 200. Classe e posição das quatro estão [nao verificado]. | `app/chamados/juizes.py:2009–2014`; `app/chamados/services/validacao.py:1308–1344,1382–1407` |

### O menor conserto

Há um ponto de perda adicional no produtor dos cartões. `_carga_disputas_do_fio` inclui no corpo apenas as disputas abertas eleitas. Uma segunda disputa aberta do mesmo pai pode retirar todas as suas perguntas do fio administrativo. `app/chamados/services/fio.py:137–183,260–276,331–349`.

**Fatia independente proposta:**

- Fazer a carga administrativa entregar as respostas vivas ancoradas no pai, inclusive quando pertencem a uma aberta diferente da eleita para o cabeçalho. `app/chamados/services/fio.py:260–276,298–358`.
- Fazer o fio completo e a tela Disputas oferecerem acesso ao cartão administrativo existente. `app/templates/chamados/fio_colaborador.html:171–298`; `app/templates/chamados/disputa_admin.html:16–35`.
- Conservar o POST existente, que identifica a pergunta, confere sua âncora e chama a validação. `app/chamados/services/fio.py:845–882`; `app/chamados/services/validacao.py:705–842`.

O RED deve incluir uma disputa concorrente no pai, exigir os quatro IDs no GET administrativo e exercer o POST legítimo de cada pergunta. Para as duas metades do intervalo, deve conservar a guarda do par e da competência. `app/chamados/tests/test_validar_pergunta_listada.py:61–81`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`; `app/chamados/services/validacao.py:214–240`.

**Pode pousar antes da cura do nascimento.** A porta de validação já admite pergunta sem destino ancorada no pai. A materialização correspondente também possui teste próprio. `app/chamados/services/fio.py:845–882`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`.

Qual desses filtros retirou as quatro especificamente da sessão administrativa de produção permanece [nao verificado].

---

## 2. Contrato do nascimento

### A brecha

`_derivar_chamado_destino` devolve `None` quando não encontra candidato inequívoco. O emissor chama o escritor da pergunta e tenta o reate depois do INSERT. Uma tentativa recusada deixa a pergunta órfã gravada. `app/chamados/services/disputa_emissao.py:195–248,466–501`.

O escritor único do nascimento é `PerguntaDisputa._nascer`, alcançado por `abrir` e `abrir_conversa`, através de `_sob_contrato`. `app/chamados/models.py:3424–3469`.

### Contrato proposto para o escritor

1. Abranger as perguntas de fato dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, com `conversa=False`. O contrato próprio da conversa está em `app/chamados/models.py:3443–3451,4659–4660`.
2. Determinar a resolvedora admissível antes do nascimento. Reutilizar a seleção do emissor e o mapa real `motivos_atendidos`. `app/chamados/services/disputa_emissao.py:195–248`; `app/chamados/juizes.py:2481–2493`.
3. Conferir colaborador, fato, motivo e estado do destino sob a trava do escritor. `resolvedora_valida` isoladamente admite destino nulo e desconhecimento do dia. `app/chamados/models.py:3488–3506,3538–3549`; `app/chamados/juizes.py:2593–2627`.
4. Recusar o INSERT mediante o retorno regular da porta. Propagar a recusa até `identidades_recusadas`, que já permite desfazer a criação de uma disputa vazia. `app/chamados/models.py:3464–3469`; `app/chamados/services/disputa_emissao.py:480–483,747–763`.
5. Tratar o reuso de uma órfã legada segundo seu estado efetivo. O reuso atual pode conservar a FK nula. `app/chamados/models.py:3628–3666`.
6. Certificar a cobrança remanescente antes de liberar a recusa para cada classe de dia. L-088 exige que o furo permaneça em aberto, e L-129 atribui o dia ao colaborador quando existe resposta exigível e alcançável. `app/docs/LEIS.md:122,151`; `app/docs/CORTES.md:567`.

Há um detalhe importante: `_costura_nao_mata_o_fio` declara expressamente que o nascimento com destino terminal escapa à guarda aplicada na costura posterior. A garantia precisa entrar na origem, sob a mesma trava. `app/chamados/services/fio.py:1023–1068`.

### O que sobra quando a pergunta não nasce

A tarefa do dia distingue quatro situações fundamentais.

- Marco cumprido, dispensado, ainda não vencido, dia sem trabalho, isenção ou ausência aprovada podem retirar a exigência. `app/chamados/services/tarefa_do_dia.py:226–267,307–337`.
- Ausência aguardando documento possui ação do colaborador. Ausência pendente possui ação administrativa. `app/chamados/services/tarefa_do_dia.py:329–337`.
- Marco vencido, apagado e sem pergunta recebe `PERGUNTAR`, atribuído ao SISTEMA, pela `_tarefa_pura`. `app/chamados/services/tarefa_do_dia.py:347–350`.
- A rota do colaborador exige uma pergunta alcançável no app. A ação SISTEMA/PERGUNTAR, sozinha, deixa o marco sem cobrança humana. `app/chamados/services/tarefa_do_dia.py:811–853`.

### Matriz dos quatro motivos × nove vereditos

Cada célula indica a cobertura remanescente para o marco específico. As letras remetem às funções publicadoras e às condições detalhadas abaixo. A associação dos motivos aos quatro marcos vem de `app/chamados/juizes.py:1034–1039`.

| Veredito | Saída sem entrada (`hi`) | Órfão 14h (`hf`) | Intervalo saída (`hii`) | Intervalo volta (`hfi`) |
|---|---|---|---|---|
| `furo` | F | F | F + I | F + I |
| `indefinida` | D | D | D | D |
| `nunca_bateu` | N | N | N | N |
| `concorde` | C | C | C | C |
| `discordante` | R | R | R | R |
| `fato_sem_previsao` | P | P | P | P |
| `fato_em_ausencia` | A | A | A | A |
| `cobrado` | B | B | B | B |
| `sem_celula` | S | S | S | S |

O veredito representa o dia. A exigibilidade representa cada marco. Por isso a mesma linha pode ter, por exemplo, entrada cumprida e retorno do intervalo ainda exigível. `app/chamados/services/tarefa_do_dia.py:298–350`; `app/chamados/juizes.py:1042–1063`.

| Código | Cobrança que sobra e função publicadora | [nao verificado]
|---|---|
| **F** | Chamado diário emitido pelo cartório e pelo detector de ausências, condicionados ao protesto cobrador e aos demais vetos. Régua degenerada tem encaminhamento cadastral por `vetar_cobranca_se_degenerada`. `app/ponto/services/cartorio.py:2046–2159`; `app/ponto/management/commands/detectar_ausencias.py:607–725`; `app/escala/regua_defesa.py:36–80`. |
| **I** | A exigência adicional da L-033. O furo exclusivamente de intervalo é pagável e a pergunta deve continuar aberta. `app/docs/LEIS.md:83`. |
| **D** | Parcial sem período e reclassificação sem fato novo têm lista administrativa decidida. Limbo exportado tem Pauta DP por `pauta_dp_do_limbo_exportado`. A C11 atual exige pergunta viva, portanto pode desaparecer com a supressão. `app/docs/CORTES.md:495,499`; `app/ponto/services/cartorio.py:424–455`; `app/chamados/services/fabrica_da_celula.py:212–233,270–289`; `app/escala/services/cadastro_realidade.py:535–608`. |
| **N** | A fábrica cala a pergunta. `_nunca_bateu` publica C5, limitada à sua janela, situação cadastral e dias elegíveis. O tratamento administrativo é adesão ou ausência do dia. `app/chamados/services/fabrica_da_celula.py:105–106,185–186`; `app/escala/services/cadastro_realidade.py:140–176,206–245,772–775`. |
| **C** | A fábrica dispensa a emissão em veredito que não acusa. Se a lâmpada comprova cumprimento ou dispensa, a cobrança termina pela própria autoridade do dia. `app/chamados/services/fabrica_da_celula.py:120–121`; `app/chamados/services/tarefa_do_dia.py:307–337`. |
| **R** | C9, C10 e C12 podem publicar divergência e ação administrativa por `_porta_pelo_dono`. O resultado depende da assinatura e do dono efetivamente reconhecidos. `app/escala/services/cadastro_realidade.py:431–489,827–841`. |
| **P** | `_previsto_cego` publica a pendência cadastral C3/C14 quando aplicável. Passado sem turno previsto possui `pauta_cadastro_sem_turno`. `app/escala/services/cadastro_realidade.py:704–744`; `app/chamados/services/fabrica_da_celula.py:202–207,370–396`. |
| **A** | `_tarefa_pura` pode oferecer VALIDAR ao admin em dia sem trabalho com fato em ausência. A oferta sem pergunta e sem âncora pode ficar sem rota, dependendo do calendário. `app/chamados/services/tarefa_do_dia.py:376–383,816–861`. |
| **B** | Pode sobrar o cartão de chamado alcançável com seu verbo administrativo. A publicação é `_portas_da_tarefa`. `app/chamados/services/tarefa_do_dia.py:798–861`. |
| **S** | `_tarefa_pura` devolve desconhecimento. `_chamado_dia_sem_grade` pode publicar cadastro quando o detector alcança o caso. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:505–545,642–676`. |

A oferta residual de Resolver dia também precisa passar pelo calendário. O último recurso atual exige condições de competência, estado do dia e ausência de resposta viva. `app/colaboradores/services/calendario.py:93–103,177–182`.

### Combinações em que nada pode sobrar

As seguintes condições alcançam **as quatro colunas** da matriz. O dado fornecido não contém cruzamento motivo × veredito × protesto × porta, portanto a quantidade de cada residual está [nao verificado].

| Combinação sem outra porta | Lei ou lacuna |
|---|---|
| **Furo** com chamado vetado pelo piso, pré-adoção, protesto ou outra guarda | L-088 exige preservar o fato em aberto. CADASTRO/BATIDA têm lista administrativa pela L-099. O destino específico do fato exigível que perde a pergunta e permanece sem dono é **LACUNA 1**. `app/docs/LEIS.md:122,124`; `app/chamados/reconciliador.py:998–1100`. |
| **Furo exclusivamente de intervalo** | L-033 manda conservar a pergunta aberta. Substituí-la exclusivamente por lista administrativa exige decidir a exceção. **LACUNA 2.** `app/docs/LEIS.md:83`. |
| **Indefinida**, sem C11 depois da recusa, sem outra assinatura e fora das hipóteses já destinadas à Pauta DP | A lei manda cobrar o limbo exigível e entregar divergências de CADASTRO/BATIDA ao admin. A ausência de um juiz que reconheça e destine aquele residual é **LACUNA 1**. `app/docs/CORTES.md:502,536,648`; `app/escala/services/cadastro_realidade.py:549–599`. |
| **Nunca bateu**, fora da janela C5, ainda com fato exigível | **LACUNA 3**, relativa ao horizonte do tratamento administrativo do estoque. `app/escala/services/cadastro_realidade.py:140–245`. |
| **Concorde**, com marco efetivamente cumprido ou dispensado | A lei já responde. Encerramento pela lâmpada. `app/docs/LEIS.md:97`; `app/chamados/services/tarefa_do_dia.py:307–337`. |
| **Concorde**, com marco ainda exigível e sem porta | Incoerência a ser curada na autoridade da lavra. Destino do dia de CADASTRO/BATIDA pela L-099. Se o dono ficar indeterminado, **LACUNA 1**. `app/docs/LEIS.md:97,124,159`. |
| **Discordante ou cobrado**, sem ação publicada | CADASTRO/BATIDA → lista. ESTRUTURA → cura da classe pelo sistema. Se nenhuma causa/dono responde pelo fato exigível, **LACUNA 1**. `app/docs/LEIS.md:124,159`; `app/docs/CORTES.md:648`. |
| **Fato sem previsão**, com vínculo ausente ou régua degenerada | Destino administrativo cadastral decidido. A emissão automática é vetada. `app/docs/LEIS.md:113`; `app/docs/CORTES.md:533,541`. |
| **Fato sem previsão**, com fato que ainda exige decisão e sem pendência cadastral publicada | A lei do dono destina o caso quando a causa é conhecida. Residual sem dono → **LACUNA 1**. `app/docs/CORTES.md:648`. |
| **Fato em ausência**, sem âncora para a oferta VALIDAR e sem Resolver dia | **LACUNA 4**, alcance da decisão administrativa, inclusive nas competências em que o código restringe a oferta. `app/chamados/services/tarefa_do_dia.py:376–383,816–825`; `app/docs/CORTES.md:510`. |
| **Sem célula**, sem chamado cadastral, sem Pauta e sem fonte suficiente para determinar a exigência | **LACUNA 5**, tratamento do desconhecimento. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:642–676`. |

### Decisões necessárias nas lacunas

| Lacuna | Opção A | Opção B |
|---|---|---|
| **1 — Fato exigível sem dono/porta** | Obter resolvedora legítima pela emissão existente, preservando a cobrança ao colaborador. Custo: ajustar a origem e provar admissibilidade diante das guardas. | Entregar pela lista ao admin após julgamento de dono. Custo: ampliar a cobertura da publicação e transferir a carga de decisão. `app/docs/CORTES.md:439,502,567,648`. |
| **2 — Intervalo exclusivamente furado** | Preservar pergunta aberta com destino regular, cumprindo L-033. | Autorizar expressamente destino administrativo na impossibilidade de emissão regular. Custo: alterar a regra vigente da cobrança de intervalo e sua entrega ao colaborador. `app/docs/LEIS.md:83`. |
| **3 — Nunca bateu fora da C5** | Manter o horizonte de adesão atual, com dispensa expressa do passivo abrangido. Custo: perder a cobrança histórica eventualmente exigível. | Ampliar a entrega ao admin dos dias ainda devidos. Custo: volume e revisão da janela administrativa. `app/escala/services/cadastro_realidade.py:140–245`. |
| **4 — Fato em ausência inalcançável** | Tornar alcançável a decisão existente de Resolver dia. | Entregar o caso à lista administrativa/Pauta DP, com decisão posterior. Custo: ampliar a publicação e tratar a competência correspondente. `app/chamados/services/tarefa_do_dia.py:376–383,856–861`; `app/docs/CORTES.md:664`. |
| **5 — Sem prova da exigência** | Entregar o defeito de cadastro/grade à porta administrativa existente até restaurar a fonte. | Dispensar explicitamente a cobrança automática enquanto não houver fonte apta a julgar. Custo: o caso aguarda a recuperação da grade. `app/docs/LEIS.md:97,124`; `app/ponto/management/commands/detectar_ausencias.py:642–676`. |

A L-099 e o corte do dono do dia já decidem o destino quando o juiz consegue reconhecer CADASTRO ou BATIDA. As lacunas acima estão nos residuais condicionais cuja exigibilidade ou destinação ainda não está demonstrada. `app/docs/LEIS.md:124`; `app/docs/CORTES.md:648`.

**Conclusão do nascimento:** recusar simplesmente a FK nula estanca o contador, mas pode eliminar simultaneamente a pergunta alcançável do colaborador e a entrada C11 do admin. O RED da recusa deve provar a destinação remanescente no mesmo pouso. `app/chamados/services/tarefa_do_dia.py:347–350,790–861`; `app/escala/services/cadastro_realidade.py:549–599`.

---

## 3. A batida deve sobreviver à recusa

O caminho existente permite isolar a recusa do nascimento.

```text
Entrada PWA / API
    │
    ├── registrar_batida
    │       └── grava a Batida
    │
    └── criar_ou_atualizar_disputa [atomic próprio]
            ├── abre/agrega disputa
            ├── gerar_perguntas_disputa
            │       └── PerguntaDisputa._sob_contrato [savepoint]
            │               └── _nascer → recusa regular
            │
            └── identidades_recusadas sem filho admissível
                    └── rollback da emissão → return None
```

A triagem web grava a batida antes de chamar a emissão. A API e seu kernel correspondente seguem a mesma ordem. `app/ponto/services/triagem_batida.py:715–773`; `app/api/views.py:661–763`; `app/api/views_core.py:648–751`.

A escrita da batida passa por `registrar_batida`. O recálculo correspondente possui seu encaminhamento pós-commit e tratamento de falhas. `app/ponto/registro_batida.py:210–278`; `app/ponto/services/fechamento.py:2210–2289`.

Há também a emissão durante o julgamento disparado pelo registro da batida.

```text
Batida criada
    → signal
    → cartorio.julgar_celula
    → fabrica_da_celula.perguntar_pela_celula
    → criar_ou_atualizar_disputa [atomic próprio]
    → recusa da pergunta
```

`app/ponto/signals.py:97–116,167–172`; `app/ponto/services/cartorio.py:1159–1173,2397–2506`; `app/chamados/services/fabrica_da_celula.py:161–177,206–225`.

A recusa deve retornar regularmente da emissão, alimentando `identidades_recusadas`. Uma exceção nova escapando da porta poderia produzir falha na resposta HTTP. Os chamadores atuais esperam o resultado normal de `criar_ou_atualizar_disputa`. `app/chamados/services/disputa_emissao.py:480–483,698–763`; `app/api/views.py:748–763`.

O perfil SaaS da cópia não habilita `ATOMIC_REQUESTS`. Um eventual chamador externo que envolva batida e emissão em uma transação maior precisa conservar a contenção da recusa no savepoint da emissão. `app/config/settings/saas.py:83–92`; `app/chamados/models.py:3455–3469`.

**RED obrigatório:** batida persistida, resposta de sucesso, pergunta recusada ausente, nenhum push referente a filho recusado e nenhuma disputa vazia. Cobrir PWA, API, kernel correspondente, signal do cartório e repetição da operação. Execução [nao verificado]. [nao verificado]

---

## 4. Ordem das fatias

| Ordem | Fatia, arquivos e RED |
|---|---|
| **1** | **Acesso à validação do caso de origem.** `app/chamados/services/fio.py`, `views.py`, `views_cobrar.py`, templates administrativos existentes. RED das quatro perguntas, pai aberto, disputa concorrente e POST pelo cartão correto. Base em `app/chamados/tests/test_validar_pergunta_listada.py:61–81` e `test_materializar_sem_destino.py:23–43`.

[truncado em 20000 de 52421 caracteres]

## 18/12 14:32 · sessao 1af581113a2a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: abrir F1 com RED por sitio | onde: app/ponto/services/esmeril_espelho.py:181

**A. Conferência.** São **48 sítios, 34 fora e 14 no motor**. A divergência de x_1 está corrigida em x_2 pela contagem dos ordinais J (`app/ponto/tests/test_contract_no_batida_date.py:153-380,431-445`). A célula permanece vermelha (`app/core/contratos_estruturais.py:225-230`).

O c25, o smoke e a32 constam em `app/docs/BACKLOG.md:1925`. A confirmação em produção é [nao verificado], sem alteração da decisão.

**B. Escopo.** x_2 respeita o aval. A rejeição de `resultado.dia_da_jornada` procede (`app/ponto/motor_calculo_v2.py:2663-2691`). F1 precisa provar a identidade da PK, inclusive com timestamps coincidentes (`app/ponto/adaptador_motor.py:71-81`, `app/ponto/turnos.py:3043-3044`).

**C. Leis.** A execução proposta é compatível com L-001, L-002, L-004, L-011 e L-085 (`app/docs/LEIS.md:59-69,119`). O ! do motor está limitado aos 14 sítios (`CLAUDE.md:189-192`).

Correção de referência em x_2, o corte do sítio 11 está em `app/docs/CORTES.md:599`, e a conversão civil em `app/chamados/services/materializacao.py:454`. Sua preservação é obrigatória. A solução técnica para baixar esse sítio permanece [nao verificado].

**D. PRONTO verificável.**

- Dívida zero e registro consistente (`app/ponto/tests/test_contract_no_batida_date.py:445,466-472`).
- Célula verde, exceções vazias e placar oficial 20/20 (`app/core/tests/test_selo_contratos_estruturais.py:81-96`, `app/core/contratos_estruturais.py:1068-1069`).
- RED, mutantes, suíte verde e DIFF de impacto das competências 10, 11 e 12 antes de cada pouso do motor (`CLAUDE.md:171-174`, `app/docs/LEIS.md:138,159`). Resultados [nao verificado].

perguntas de lei: 0

## 18/12 14:32 · sessao db4db21f7f4d · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o item 4 de x_2 e reconferir | onde: app/docs/CORTES.md:567

**A. Conferência**

- **Item 1:** confere. O toggle desligado conserva tipos com uso zero no posto. `PROMPTS.md:1524`, `test_o122_etapa2_filtro_em_tipos.py:314`.
- **Item 2:** confere. A dona é UI-SETAS-CLASSE. O link transmite os três parâmetros, mas ambas as views os ignoram. `BACKLOG.md:3380`, `fechamento.html:86`, `folha/views.py:87-100,458-475`.
- **Item 4:** correta a distinção entre responsável pela tarefa e defeito cadastral. O código já publica aviso cadastral separado. `LEIS.md:124,151`, `retrato_folha.py:1189-1220`.

**B. Escopo:** x_2 respeita os dois PROIBIDOS, mas amplia indevidamente a atribuição ao admin quando inexiste pergunta alcançável. `x_2_texto_da_sessao.md:3-4`.

**C. Divergência:** o admin só recebe o fio quando possui ação alcançável. Sem porta, permanece explicitamente sem porta, inclusive quando o defeito é CADASTRO. `CORTES.md:567`, `test_f3_beco1_folga_na_lista.py:74-89`. A L-099 e a L-129 são compatíveis.

**D. PRONTO verificável:**

- Item 1: smoke do toggle conforme `test_o122_etapa2_filtro_em_tipos.py:314`.
- Item 2: clique real e conferência dos três seletores, incluindo revisão dos testes existentes. `test_volta_do_fechamento.py:125-147`. [nao verificado]
- Item 4: sondar os dois dias e a frota de dezembro, conferindo fio, aviso cadastral e igualdade entre resumo e detalhe. `fora_da_folha.py:80-96`.

Laudo visual, competências e datas em produção, confirmação dos itens 3/5/7 e contraprova do 6: [nao verificado]. Podem alterar o aceite individual, mas o conflito de lei permanece.

perguntas de lei: 0

## 18/12 14:32 · sessao 2c5566951434 · - · - · origem=Ronald (tmux)

**C65 é defeito preexistente da main.** A c72 restaura corretamente a precedência na publicação dos papéis, mas o leitor posterior da ata permite que a segunda ata silenciosa pela L-084 tome o período da primeira. `app/ponto/turnos.py:1711-1714,1811-1819`, `app/ponto/motor_calculo_v2.py:639-640,672-677,745-760`.

- Na c72, a geometria atribui 15/11 ao período 04–08, e o mapa recebe essa resposta antes do adaptador. O dia muda para 16/11 em **`motor_calculo_v2.py:750`**, ao aceitar a segunda ata. A main chegava a 16 por ausência da entrada S no mapa e consequente data civil. `turnos.py:292-316`, `motor_calculo_v2.py:582-590,981-992,2865`, anexo x_5, hunks de `motor_calculo_v2.py:571,729,985,2655`.
- L-084 deixa a primeira ata (300/120) publicar e silencia a segunda (240/240). L-085 conserva a jornada de 15/11. L-132 exige novo par após troca de vínculo, enquanto o caso tem um único par reivindicado pela ata da véspera. `app/docs/LEIS.md:118-119,155`, `turnos.py:1811-1819`, `test_intervalo_pre_assinalado.py:1170-1195`, `motor_calculo_v2.py:2826-2827,2871-2901`.
- A chamada direta abrange 15–16/11 com o motor do primeiro vínculo. A escolha já feita do dia controla a seleção do DNA e da geradora. Os limites da chamada admitem os dois dias. `test_intervalo_pre_assinalado.py:971-985,1190-1191`, `motor_calculo_v2.py:2065-2088,2926-2929`, `escala/models.py:1234-1243,1264-1280`.

A correção estrita é transportar, separadamente das recusas por colisão, as datas silenciadas pela L-084 que tentavam reivindicar minuto publicado por uma ata aceita. O leitor `_periodos_pelo_marco` deve respeitar essa resposta existente. Isso preserva o controle de ata aceita prevalecendo sobre a geometria, inclusive com mapa vazio, e conserva a asserção de `atas_recusadas` vazio. `turnos.py:1711-1714,1811-1844`, `motor_calculo_v2.py:592,672-677`, `test_intervalo_pre_assinalado.py:987-1054,1193-1206`. [nao verificado]

O RED é o próprio c65 em `test_intervalo_pre_assinalado.py:1193`; os 240 minutos esperados decorrem do par fechado de quatro horas sem pausa batida, com duração declarada e desconto/indenização zerados. `motor_calculo_v2.py:2174-2186,2211-2221,3344-3351`.

A execução da proposta permanece [nao verificado].

## 18/12 14:32 · sessao 3f5583972020 · - · - · origem=Ronald (tmux)

**c65: defeito preexistente na main.** A cura restabeleceu a precedência correta no mapa de papéis, mas o leitor que reconstrói o período pela ata continua podendo atribuí-lo à ata calada pela L-084 (`app/ponto/turnos.py:1711`; `app/ponto/motor_calculo_v2.py:677,750`).

- 15/11 declara 23h–10h, distâncias 300/120 min. 16/11 declara 00h–12h, distâncias 240/240 min. Ambas reconhecem 04h e 08h, gravadas S/S (`app/ponto/tests/test_intervalo_pre_assinalado.py:1170–1190`). Só a primeira publica E/S. A segunda sai antes da disputa, logo `atas_recusadas` fica vazio (`app/ponto/turnos.py:1711–1723,1812–1819`).
- O mapa inicial de `_dia_do_turno` está vazio, pois só contém E gravadas (`app/ponto/motor_calculo_v2.py:978–994`). O pareamento alimentado pela ata abre 04h e fecha 08h (`app/ponto/turnos.py:1390,1428,1497`), atribuindo 15/11 pelo envelope da véspera, cujo fim é 16/11 às 14h (`app/ponto/turnos.py:78–88,234–237,308–314,1290–1292`). A cura insere esse dia no mapa em `app/ponto/motor_calculo_v2.py:590`.
- `_periodos_pelo_marco` percorre somente datas civis das batidas, portanto 16/11 (`app/ponto/motor_calculo_v2.py:639`). Sua consulta passa as recusas por colisão, deixando a segunda ata apta (`app/ponto/motor_calculo_v2.py:677`; `app/ponto/juiz_batida.py:415–419`). Em **`app/ponto/motor_calculo_v2.py:750`** muda a data para 16/11. Na main, pelo lado removido do x_5, o mapa inicial permanecia vazio e a atribuição recaía igualmente na data civil em `app/ponto/motor_calculo_v2.py:2866`.
- O vínculo primeiro, passado ao motor, lê a célula do colaborador na data solicitada, inclusive a célula criada pelo segundo vínculo (`app/escala/models.py:1235–1243,1268–1282`). Os limites da chamada incluem ambos os dias (`app/ponto/tests/test_intervalo_pre_assinalado.py:983–985,1191`). A regra exclui somente jornadas fora desses limites (`app/ponto/motor_calculo_v2.py:2921–2924`).
- A L-084 rejeita a resposta da segunda ata sobre aquele horário e conserva o trabalhado. A L-085 atribui a jornada ao dia do plantão reconhecido. A L-132 protege o segundo par após troca de vínculo, quando existe jornada anterior, caso ausente nesta fixture (`app/docs/LEIS.md:118–119,155`; `app/ponto/motor_calculo_v2.py:2869–2903`). Esperado pela regra: 15/11, 240 minutos.

Correção proposta: transportar o dia proprietário dos minutos efetivamente publicados em `_PapeisDaAta`, do sítio `out.update(_reiv)` (`app/ponto/turnos.py:1559,1819`) pelo resultado do pareamento (`app/ponto/turnos.py:47–50,1511`) até `_periodos_pelo_marco` (`app/ponto/motor_calculo_v2.py:592,595`). Antes da substituição de período, impedir a ata de tomar minuto reivindicado por outra data. A alteração permite a D16, cuja segunda ata é a verdadeira proprietária. O conjunto de recusas por colisão permanece com seu significado atual porque seus leitores inclusive descartam períodos do pareamento (`app/ponto/adaptador_motor.py:54–78`; `app/ponto/juiz_batida.py:273,415`).

RED existente: c65 em `app/ponto/tests/test_intervalo_pre_assinalado.py:1193`, com controles de duas atas aceitas e D16 em `:1129,1523`. Demais consumidores do mapa em `app/ponto/services/fechamento.py:404`, `app/ponto/turnos.py:1904,2303`, `app/ponto/motor_calculo_v2.py:552`. Aplicação e execução [nao verificado].

## 18/12 14:31 · sessao 794f7dc3f088 · - · - · origem=Ronald (tmux)

**D16 tem erro de chave no teste.** `papel_por_minuto_da_ata` publica datetimes locais sem fuso, truncados ao minuto. A fixture entrega timestamps com fuso. (`app/ponto/turnos.py:1616-1617,1655-1658`; `app/ponto/tests/test_intervalo_pre_assinalado.py:17-18,941-948`; `app/ponto/motor_calculo_v2.py:73-79`).

```diff
diff --git a/app/ponto/tests/test_intervalo_pre_assinalado.py b/app/ponto/tests/test_intervalo_pre_assinalado.py
--- a/app/ponto/tests/test_intervalo_pre_assinalado.py
+++ b/app/ponto/tests/test_intervalo_pre_assinalado.py
@@ -1548,7 +1548,9 @@
         # D-1: |04-23|=300 e |08-11:30|=210. D: |04-03|=60 e 0.
         papeis = papel_por_minuto_da_ata(self.colab, vespera, DIA,
                                        celulas={vespera: ata1, DIA: ata2}, batidas=lote)
-        self.assertEqual({lote[0].timestamp: 'E', lote[1].timestamp: 'S'}, papeis)
+        self.assertEqual({
+            localizar(b.timestamp).replace(tzinfo=None, second=0, microsecond=0): papel
+            for b, papel in zip(lote, ('E', 'S'))}, papeis)
         self.assertEqual(set(), papeis.atas_recusadas)
         motor = self.motor(segundo)
         # 240 minutos fechados, duração declarada de 60, sem batida de pausa:
```

As demais asserções se sustentam pela leitura.

- A primeira ata sai por L-084 (300 e 210). A segunda passa (60 e 0). Publica E/S sem colisão. `app/ponto/turnos.py:1711-1714,1742-1751,1812-1819`.
- A ata de 16/11 recupera os instantes originais, publica o dia da entrada gravada S e registra o par integral aceito. `app/ponto/motor_calculo_v2.py:663-706,721-760`.
- O período único pertence a 16/11, dentro dos limites da chamada. `app/ponto/motor_calculo_v2.py:2862-2873,2926-2929,3065-3069,3301`.
- Com janela desligada, são 240 minutos brutos. Até 240 minutos sem pausa batida e com intervalo por duração, devido, desconto e indenização são zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:915-918,1535-1537`; `app/ponto/motor_calculo_v2.py:1556-1557,2182-2186,2203-2214,3335-3351`.
- O previsto é 300 minutos pelos marcos sem pausa posicionada. HE zero. `app/escala/utils.py:2421-2435,2452-2481`; `app/ponto/motor_calculo_v2.py:3401-3420`.
- A lista CxR reinicia vazia. A pergunta do dia resulta falsa, a janela fica desativada e a pontualidade compara 60/0, conservando a lista vazia. `app/ponto/motor_calculo_v2.py:2719,1686-1694,2483-2488,2652,2414-2444,3303`.

Execução pós-correção [nao verificado].

## 18/12 14:31 · sessao cf693d22d3a9 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a classificação das respostas e explicitar o dono do residual | onde: app/chamados/juizes.py:1783

**A. Conferência**

- BACKLOG.md:2247 identifica corretamente a obra. O universo da sonda corresponde ao vigia, inclusive à ausência de predicado seco para o reate. `app/chamados/reconciliador.py:1842–1863`
- Os 44 foram corretamente ressalvados por x_2. A função devolve vazio para pai inexistente, resolvido ou fechado. `app/chamados/services/disputa_emissao.py:2223–2228`
- **Divergência restante:** x_2 chama de respondidas as 353 perguntas agrupadas pelo instante. L-130 exige também texto não vazio. `app/docs/LEIS.md:153`, `app/chamados/juizes.py:1783–1792`
- Todos os números, horários e IDs de produção estão [nao verificado]. Isso não impede a reabertura, mas impede certificar a classificação do passivo.

**B. Escopo**

F1–F4 cabem no aval, preservadas as conversas legítimas, as portas existentes e a validação humana. A brecha do nascimento está confirmada. `app/chamados/tests/test_b2_data_conversa.py:14–24`, `app/chamados/services/disputa_emissao.py:466–501`

O PROXIMO.md continua sendo entrega obrigatória pelo aval. O contrato_f1 está [nao verificado].

**C. Lei viva**

F3 precisa respeitar L-099 e L-129. CADASTRO e BATIDA vão ao admin, ESTRUTURA pertence ao sistema e resposta exigível e alcançável pertence ao colaborador. A entrega indiscriminada do residual contrariaria essas leis. `app/docs/LEIS.md:124,151`

O fecho conjunto deve preservar C7, a batida de chão e o histórico protegido. `app/chamados/models.py:2137–2146`, `app/docs/LEIS.md:78,94`

**D. PRONTO verificável**

- RED do nascimento, incluindo destino ausente ou ambíguo e preservação da ação exigível. `app/chamados/tests/test_emissao_reata_orfa.py:51–109`
- Quatro respostas alcançáveis pela tela e pelo POST existente. `app/chamados/views.py:516–535`
- Ausência de novos nascimentos órfãos e queda do mesmo contador do vigia. `app/chamados/management/commands/reconciliar_chamados.py:113–114`
- DIFF financeiro antes do pouso, preservadas as guardas de exportação. `app/ponto/services/diff_frota.py:45–85`, `app/docs/LEIS.md:144,159–160`

Execução e resultados dos testes [nao verificado]. [nao verificado]

**perguntas de lei: 0**

## 18/12 14:30 · sessao df6b8100ce2d · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: achado | proximo: unificar a publicação do dono cadastral por dia e garantir sua entrada na lista do admin | onde: app/folha/retrato_folha.py:1213

## 1. Tela e origem da divergência

A tela identificada é a **gaveta do colaborador aberta pelo Retrato da Folha**, no bloco **O que fazer · folha**. Os textos literais do relato não foram localizados, mas os geradores encontrados reproduzem a contradição descrita. `app/folha/urls.py:31`, `app/colaboradores/urls.py:48`, `app/templates/folha/_retrato_o_que_fazer.html:27-48`

### Caminho do detalhe

| Passo | Sítio |
|---|---|
| Seleciona os dias retidos por `espelho_indefinida` | `app/folha/retrato_folha.py:1189-1198` |
| Carrega o vínculo correspondente à data | `app/folha/retrato_folha.py:1200-1205` |
| Consulta `defeito_folga_nao_definida` | `app/folha/retrato_folha.py:1206-1212` |
| Consulta `dono_da_divergencia`, que devolve `CADASTRO` | `app/folha/retrato_folha.py:1213-1215` |
| Gera a frase sobre cadastro de folga pendente e Plano de Folgas | `app/folha/retrato_folha.py:1216-1220` |
| Grava o aviso dentro da linha do Retrato | `app/folha/retrato_folha.py:1263`, `app/folha/retrato_folha.py:1310-1311` |
| Acrescenta o aviso ao rótulo da data na gaveta | `app/folha/retrato_folha.py:1057-1060` |
| Exibe data e rótulo | `app/templates/folha/_retrato_o_que_fazer.html:92-96` |

### Caminho do resumo

| Passo | Sítio |
|---|---|
| Obtém os dias que retêm o colaborador | `app/folha/fora_da_folha.py:129-165` |
| Consulta a tarefa do dia e sua porta | `app/folha/fora_da_folha.py:70-77` |
| Decide o fio operacional, incluindo responder, validar e decidir | `app/chamados/services/tarefa_do_dia.py:811-877` |
| Publica fio, dono e ação por data | `app/folha/portas_retencao.py:328-352` |
| Agrega os fios dos dias no grupo da pessoa | `app/folha/fora_da_folha.py:98-116`, `app/folha/fora_da_folha.py:253-274` |
| Grava o fio agregado na chave `dono` | `app/folha/retrato_folha.py:1276-1299` |
| Converte o fio gravado em responsável da interface | `app/folha/retrato_folha.py:477-490`, `app/folha/retrato_folha.py:509-537` |
| Produz **Depende de** e **O que destrava** | `app/folha/retrato_folha.py:1104-1139` |
| Exibe o resumo na gaveta | `app/templates/folha/_retrato_o_que_fazer.html:33-41` |

O texto equivalente a mandar validar no chamado tem duas origens possíveis.

- A frase `o colaborador responder a pergunta; depois o admin valida`, em `app/folha/fora_da_folha.py:50`.
- O botão **Validar no fio**, em `app/chamados/services/tarefa_do_dia.py:917-923`.

**O defeito está comprovado no código.** O aviso cadastral é acrescentado depois de produzidos o dono e as ações do Retrato, sem reconciliar essas respostas. `app/folha/retrato_folha.py:1057-1060,1261-1263,1276-1299,1310-1311`

Há inclusive um [teste de coexistência:140](/home/ronald/codex_ws/8338ce24e2c14ab2e3f58f189c28b35baa405b70/app/folha/tests/test_bo_deise_destrava.py:140) que verifica o fio `colab` junto ao aviso cadastral e aceita a frase que manda o colaborador responder.

A ocorrência específica em 13/12/2026 e 16/12/2026 permanece [nao verificado].

## 2. Autoridade registrada

| Pergunta | Autoridade |
|---|---|
| De quem é a divergência do dia, pela L-099? | `dono_da_divergencia`, em `app/ponto/management/commands/e6_oraculo.py:53-110` |
| Quais ações estão exigíveis, de quem e por qual porta? | C19, `tarefa_do_dia`, registrado em `app/docs/JUIZES.md:86-101`, `app/core/juizes.py:152-158,313` |
| Qual o destino de CADASTRO e BATIDA? | Lista do admin, conforme `app/docs/LEIS.md:124` e `app/docs/CORTES.md:648` |

A regra da L-099 é inequívoca para esta classe. **Folga não definida implica CADASTRO, inclusive quando há batidas ímpares.** Essa condição tem precedência no próprio juiz. `app/ponto/management/commands/e6_oraculo.py:77-83,98-110`

O C19 também tem contrato explícito. Uma resposta efetivamente devida e alcançável no app dá o fio ao colaborador, conforme L-129. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:539,567`

**O resumo não consulta o dono da divergência da L-099.** Ele consulta o C19. O detalhe consulta a L-099 especificamente para o aviso de folga. `app/folha/fora_da_folha.py:70-95`, `app/folha/retrato_folha.py:1213-1218`

A obra `JUIZ-DE-DONO-DO-DIA` já registra a questão geral de encaminhamento dos dias de perguntas pela L-099. Para a classe de folga indefinida, a autoridade necessária existe e já possui leitores de produção. `app/docs/BACKLOG.md:1239`, `app/docs/CORTES.md:648`, `app/escala/services/cadastro_realidade.py:592-598`

## 3. Tabela dos estados

O aviso cadastral exige dia retido como `espelho_indefinida`, vínculo encontrado e defeito de folga confirmado. A vida da pergunta, o chamado aberto e a existência de resposta ficam fora desse predicado. `app/folha/retrato_folha.py:1189-1221`

Considerando um dia retido, os estados possíveis são:

| Célula indefinida | Defeito de folga | Pergunta viva | Chamado/porta | Resposta | Detalhe | Publicação diária atual |
|---|---|---|---|---|---|---|
| Não | Sim | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Não | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Sim | Sim | Ação alcançável no app | Não | CADASTRO | **Colab** |
| Sim | Sim | Sim | Validação alcançável na Central | Sim | CADASTRO | **Admin / Validar no fio** |
| Sim | Sim | Sim | Sem âncora ou âncora terminal, sem porta | Sim | CADASTRO | Sem ação disponível ou ação direta do DP, conforme o C19 |
| Sim | Sim | Não | Chamado residual com verbo `decidir` | — | CADASTRO | **Admin / Decidir no fio** |
| Sim | Sim | Não | Sem rota anterior, ação cadastral ofertada | — | CADASTRO | Admin / Plano de Folgas |
| Sim | Sim | Qualquer | Leitura inconclusiva, sem ação alcançável | Qualquer | CADASTRO | Sem leitura ou sem ação disponível |

Fontes da tabela: `app/folha/retrato_folha.py:1189-1221`, `app/chamados/services/tarefa_do_dia.py:150-205,775-785,811-877`, `app/folha/portas_retencao.py:14-30,112-131`

Há três agravantes:

- `aberto` sozinho é insuficiente para determinar o responsável. O C19 verifica a ação exigível, a disponibilidade da porta e a participação na fila. `app/chamados/services/tarefa_do_dia.py:800-850`
- O resumo é agregado por pessoa. Um dia com fio `colab` pode influenciar o responsável apresentado para toda a linha, incluindo outros dias de cadastro. `app/folha/fora_da_folha.py:98-116`
- O resumo lê o fio da foto gravada, enquanto os destinos dos botões podem ser consultados novamente no instante de abertura da gaveta. Isso permite divergência adicional por atualização temporal. `app/folha/retrato_folha.py:477-490,1041-1056`, `app/folha/portas_retencao.py:281-305`

## 4. Censo dos leitores

### Leitores da autoridade L-099

| Leitor | Fonte |
|---|---|
| Aviso cadastral do Retrato | `app/folha/retrato_folha.py:1213-1218` |
| Cadastro x Realidade, C5/C9/C10/C11/C12/C14 | `app/escala/services/cadastro_realidade.py:1198-1267` |
| Lista do teto do dia | `app/ponto/services/teto_na_lista.py:19,103-106` |
| Lista das divergências publicadas pelo motor | `app/ponto/services/cxr_na_lista.py:17,135-138` |
| Censo da fase 12x36 | `app/ponto/management/commands/censo_fase_12x36.py:284-313` |
| Previsto cego | `app/escala/services/previsto_cego.py:121,155` |
| Pautas dos discordantes | `app/ponto/management/commands/pautas_discordantes.py:70-102` |
| Listagem de férias com batida | `app/ferias/management/commands/listar_ferias_com_batida.py:2-22` |
| Vigia que consulta a mesa do admin | `app/chamados/services/vigia_fio.py:197-221` |

### Leitores do C19

| Leitor | Fonte |
|---|---|
| `fora_da_folha` e `o_que_segura` | `app/folha/fora_da_folha.py:70-95,307-353` |
| Retrato, dono, LED, filtros e pílulas | `app/folha/retrato_folha.py:509-537,560-576,632-634,948-956` |
| PDF e Raio-X do Retrato | `app/folha/views_retrato.py:425-461,529-550` |
| Destinos por data na gaveta | `app/folha/portas_retencao.py:281-305` |
| Calendário, ação de resolver dia | `app/colaboradores/services/calendario.py:141-164` |
| API das perguntas, campo `aguarda_admin` | `app/api/views.py:2506-2533` |
| Vigia de alcance e fio | `app/chamados/services/vigia_fio.py:310,391,545,644` |
| Furo sem canal | `app/chamados/services/furo_sem_canal.py:51,90-98` |
| Beco C11 da lista admin | `app/escala/services/cadastro_realidade.py:527,558` |
| Pauta dos dias sem fio | `app/ponto/services/pautas_dos_discordantes.py:46-55` |

### Leitores com critérios próprios ou de outras autoridades

Estes pontos precisam entrar na análise de impacto da cura, especialmente quando apresentam uma ação sobre o mesmo dia.

| Leitor | Autoridade ou regra atual |
|---|---|
| Central de Atendimento e pílulas | Natureza e partição dos chamados por verbo. `app/chamados/services/painel.py:229-230,382-384`, `app/chamados/catalogo/natureza.py:41-75` |
| Modal do fio e desenlace | Estado da pergunta, lastro e pendência administrativa. `app/chamados/services/fio.py:98-147,560-572`, `app/chamados/services/desenlace.py:84-101` |
| Pílula do titular | Leitura da pergunta e da oferta de formulário. `app/chamados/views.py:224-237`, `app/chamados/services/fio.py:226-251` |
| Badge de chamados do admin | Contagem de validar e decidir. `app/core/management/commands/lavrar_badge_navbar.py:68-76` |
| App, pendências, avisos e contadores | C6, resposta e disputa aberta. `app/chamados/services/pergunta_no_app.py:45-78,107-152` |
| API de chamados do app | Estado do chamado e permissão de resposta por `ENCERRADOS`. `app/api/views.py:1114-1154` |
| API `/me` e dashboard do colaborador | Contagem das perguntas do app. `app/api/views.py:322-326,366-367`, `app/api/views_core.py:307-311,351-352`, `app/core/views.py:248-251` |
| Ficha do colaborador | Mapeamento de responsáveis e próximas ações pelos verbos. `app/colaboradores/services/ficha.py:153-196` |
| API mensageria, pendências e validação | Fila por verbo e respostas a validar. `app/api/views_mensageria.py:403-436,537-565` |
| API mensageria, dia do colaborador | Leitura de fatos, ata e perguntas daquele dia. `app/ponto/services/dia_do_colab.py:8-164` |
| Fila por causa | Escada própria de causas, donos e ações. `app/chamados/services/fila_por_causa.py:92-112,214-292` |
| API mensageria, cadastro pendente | Consulta de 6x1 ativo sem calendário, com recomendação de cadastrar folga. `app/api/views_mensageria.py:1221-1284` |
| Relatório Pendências de Cadastro/Espelho | Receitas por classificação da escala. `app/relatorios/pendencias.py:10-33` |
| Relatório de Furos | Detecção de LIMBO e recomendação cadastral. `app/relatorios/furos.py:70-118` |
| Ranking Quem Cobrar | Classificação por furos e batidas no período. `app/escala/services/furos_diarios.py:258-287` |
| Esmeril e respectivas pautas | Assinaturas A1–A11, incluindo LIMBO. `app/ponto/services/esmeril_espelho.py:14-27,96-101`, `app/ponto/services/pautas_do_esmeril.py:14-40` |
| Gestão de HE | Autoridade própria sobre limite e decisão de HE. `app/ponto/services/gestao_he.py:32-40,360-361` |
| Ausências | Estado documental e decisão do DP. `app/ponto/services/ausencia.py:998-1016` |
| Cobrança efetiva | Perguntas pendentes no app e C6. `app/chamados/services/cobranca.py:47-48,225-242` |
| Cobrança pela mensageria | Consumo da fila do servidor por verbo. `mensageria/nucleo/management/commands/cobrar.py:2-17,50` |

Completude de leitores em clientes externos ao código disponível [nao verificado].

## 5. O dia já entra na lista do admin?

**Pode entrar, mas não existe garantia de que todo dia com o aviso de folga apareça individualmente na lista.** O aviso do Retrato e a assinatura C11 possuem condições distintas. `app/folha/retrato_folha.py:1189-1221`, `app/escala/services/cadastro_realidade.py:538-598`

Para entrar pela C11, todas estas condições precisam valer:

1. Empresa ativa, competência atual ou anterior ainda não entregue, com data até ontem. `app/escala/services/cadastro_realidade.py:612-641`
2. Colaborador ativo, célula `indefinida` e protesto `PREVISTO_COM_DIA_INDEFINIDO`. `app/escala/services/cadastro_realidade.py:538-542`
3. Pergunta viva e `porta_da_tarefa(...) is None`. `app/escala/services/cadastro_realidade.py:546-560`
4. Alguma pergunta viva sob âncora terminal, ou todas as vivas sem âncora e respondidas. `app/escala/services/cadastro_realidade.py:575-585`
5. Folga não definida no vínculo e mês civil daquele dia. `app/escala/services/cadastro_realidade.py:585`, `app/escala/models.py:1388-1397`

A existência de uma porta `colab` ou `admin` no C19 já exclui o dia da C11. `app/escala/services/cadastro_realidade.py:558-560`

O dia também pode aparecer por C12, caso o motor tenha publicado a divergência, ou por outra assinatura datada. A assinatura A11 indica LIMBO da pessoa de forma agregada. `app/escala/services/cadastro_realidade.py:129-134,1041-1047,1141-1147,1278-1300`

O que retira o dia da C11:

- Correção da folga no cadastro.
- Mudança do veredito ou protesto da célula.
- Extinção da pergunta viva.
- Surgimento de porta alcançável.
- Saída da janela de competência aberta.

`app/escala/services/cadastro_realidade.py:538-585,612-641`

A presença real de cada um dos dois dias relatados deve ser verificada com `dias_na_lista(lista(...))`, que identifica o dia individualmente. `app/escala/services/cadastro_realidade.py:1278-1300`

## 6. Contrato de cura da classe

### Sítios

| Sítio | Contrato proposto |
|---|---|
| `app/folha/fora_da_folha.py:247-274` | Publicar o dono da divergência junto ao dia antes da agregação do resumo. |
| `app/folha/portas_retencao.py:328-352` | A publicação de uma retenção cadastral deve carregar a ação cadastral correspondente. |
| `app/folha/retrato_folha.py:1189-1221` | O aviso consume a mesma resposta diária que alimenta o resumo. |
| `app/folha/retrato_folha.py:1027-1139` | Resumo, detalhe e botões leem a publicação coerente, respeitando permissões. |
| `app/folha/retrato_folha.py:983-990` | Na união de linhas, impedir que o dono da primeira linha seja imputado aos dias das demais. |
| `app/escala/services/cadastro_realidade.py:501-641,1278-1300` | Garantir a entrada datada dos dias CADASTRO desta classe pelo mecanismo existente da lista admin. |
| `app/chamados/services/tarefa_do_dia.py:775-785,925-950` | Reutilizar a porta existente Plano de Folgas para o tratamento cadastral. |

O contrato reaproveita `InsumosDoDono.dono`, `dono_da_divergencia`, a publicação diária do Retrato e a lista Cadastro x Realidade. `app/ponto/management/commands/e6_oraculo.py:113-125,182-195`, `app/folha/portas_retencao.py:328-352`, `app/escala/services/cadastro_realidade.py:1278-1300`

A C11 também alimenta o procedimento de reatar perguntas a chamados LIMBO. Qualquer ampliação da cobertura precisa preservar o predicado específico desse procedimento. `app/escala/services/cadastro_realidade.py:596-607`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-54`

### Casos RED exigidos

| Caso | Resultado esperado |
|---|---|
| Indefinida, folga ausente, pergunta pendente no app | Pendência cadastral apresentada como CADASTRO/Admin nas duas partes e dia na lista admin. `app/docs/LEIS.md:124`, `app/folha/retrato_folha.py:1213-1218` |
| Idem, com resposta aguardando validação | A ação indicada para corrigir a folga é Plano de Folgas. `app/folha/portas_retencao.py:14-30,53` |
| Idem, sem chamado ou com chamado terminal | Encaminhamento cadastral continua disponível. `app/escala/services/cadastro_realidade.py:575-607` |
| Folga ausente e quantidade ímpar de batidas | CADASTRO. `app/ponto/management/commands/e6_oraculo.py:98-110` |
| Folga já cadastrada no mês do dia | Cessa o aviso desta classe. `app/folha/retrato_folha.py:1206-1212` |
| Dois dias CADASTRO e um terceiro com resposta legítima devida | Cada data conserva seu próprio responsável, respeitando L-129. `app/docs/LEIS.md:151`, `app/folha/fora_da_folha.py:98-116` |
| Vínculo trocado durante a competência | Plano de Folgas corresponde ao vínculo e mês civil históricos do dia. `app/folha/retrato_folha.py:1200-1210`, `app/escala/services/cadastro_realidade.py:799-804` |
| Retrato antigo, várias linhas ou usuário sem acesso ao Plano de Folgas | Dono consistente e indisponibilidade da porta explicitada. `app/folha/retrato_folha.py:983-990,1041-1060` |
| Competência exportada | Preservação do gravado, conforme L-092. `app/docs/LEIS.md:127` |

### Dinheiro e cobrança

- **Dinheiro:** a cura da publicação e do encaminhamento é de leitura. O juiz que determina retenção e entrada no TXT permanece sendo `classificar_export`. A igualdade financeira precisa ser aferida no DIFF da implementação. `app/folha/export.py:879-900`
- **Cobrança:** existe impacto potencial se a implementação também retirar do app as perguntas atribuídas ao defeito cadastral. A cobrança efetiva consulta as perguntas pendentes. O corte que registrou essa questão é `app/docs/CORTES.md:503`, e a cobrança utiliza `app/chamados/services/cobranca.py:47-48,225-242`.

Recomenda-se que a implementação comprove separadamente a divergência de apresentação e a existência de cobrança indevida, preservando o contrato das perguntas legítimas da L-129. `app/docs/LEIS.md:151`

## 7. Sonda somente de leitura

O script abaixo consulta a foto gravada que a gaveta lê, a derivação atual em memória, o C19, o dono da L-099 e a lista admin. Usa as funções reais de `app/folha/retrato_folha.py:992,1027,1079,1224`, `app/chamados/services/tarefa_do_dia.py:1264` e `app/escala/services/cadastro_realidade.py:1278`.

Conta pares distintos `(colaborador_id, data)` com aviso CADASTRO e publicação diária incompatível com a ação cadastral. Também conta quando o resumo agregado atribui a pendência ao colaborador. Essas métricas preservam a distinção entre o dia e a agregação da pessoa. `app/folha/fora_da_folha.py:98-116`, `app/folha/portas_retencao.py:328-352`

Mede tanto a competência 12/2026 quanto dezembro civil, pois o corte da competência depende da empresa. `app/ponto/janelas.py:20-44,66-76`

**Como achar o ID:** pela matrícula interna, que possui restrição de unicidade. `app/colaboradores/models.py:302-305`

```python
from colaboradores.models import Colaborador

matricula = int(input("Matrícula interna: "))
print(list(
    Colaborador.objects.filter(matricula_hasner=matricula)
    .values_list("pk", flat=True)
))
```

Para a sonda completa, cole o código no shell aberto com `python -B manage.py shell`. A transação PostgreSQL é configurada como somente leitura, de acordo com o backend de produção em `app/config/settings/prod.py:9-11`.

```python
from datetime import date
from collections import defaultdict
from types import SimpleNamespace
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO
import logging

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import (
    _pode_ver_retratos_na_gaveta,
    _pode_abrir_porta_do_retrato,
)
from folha.models import RetratoFolha
from folha.retrato_folha import (
    linha_do_colab,
    linhas_por_colab_do_retrato,
    montar_linhas,
    dono_da_linha,
    portas_e_dias_da_linha,
    o_que_fazer,
)
from folha.fora_da_folha import o_que_segura
from chamados.services.tarefa_do_dia import (
    tarefa_do_dia,
    porta_da_tarefa,
)
from escala.services.cadastro_realidade import (
    lista,
    dias_na_lista,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono
from ponto.services.cxr_na_lista import cxr_lavrado
from ponto.janelas import janela_atual


# Preencher com os IDs reais.
PARES = [
    # (123, "2026-12-13"),
    # (123, "2026-12-16"),
]

ADMIN_ID = int(input("ID do admin que abre a gaveta: "))

INI = date(2026, 12, 1)
FIM = date(2026, 12, 31)

saida = []


def emitir(*campos):
    saida.append(campos)


def publicacoes(linha, dia):
    return [
        p for p in linha.get("tarefas_retencao") or ()
        if 

[truncado em 20000 de 31040 caracteres]

## 18/12 14:29 · sessao 01970209ff8e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 12 | proximo: certificar a retirada das derivações civis, sítio por sítio | onde: app/ponto/tests/test_contract_no_batida_date.py:445

Há caminhos de alteração real do código para os 12 sítios examinados. A dificuldade é que o juiz já calcula o dia físico e o dia da jornada internamente, mas sua interface pública devolve apenas o mapa do dia atribuído à jornada. `app/ponto/turnos.py:3027-3054`, `app/ponto/turnos.py:3187-3191`, `app/ponto/turnos.py:3226-3232`.

Os exemplos abaixo são contracasos construídos a partir do código. Sua ocorrência em produção, os REDs executados e os impactos financeiros estão [nao verificado].

## Exame individual

### 04 — Plantio na hora do slot

`app/chamados/juizes.py:283`

1. **Pergunta e efeito da troca.** Busca uma marca plantada a até 20 minutos do horário ajustado. Sem `data_evento`, utiliza o dia físico desse instante e o seguinte. Exemplo: E dia 10 às 19h, S dia 11 às 07h. A busca atual examina os dias 11 e 12. Usando o dia da jornada, examinaria 10 e 11, podendo selecionar uma plantada anterior, do dia 10 às 07h, pelo menor PK. `app/chamados/juizes.py:261-294`.
2. **Lei.** O slot deve conservar o instante ajustado e a âncora forte quando existente. L-061, L-085 e corte LEIS-AGRUPA-87, item 2. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:690`.
3. **Saída.** Quando há `data_evento`, conservar a construção atual dos dois instantes. Quando inexiste, usar diretamente `localtime(ts)` e esse instante acrescido de um dia civil, preservando a hora local e `fold`. Aplicar as mesmas janelas de 20 minutos. Desaparece `_local.date()`. `app/chamados/juizes.py:279-294`.

### 06 — Data física da entrada

`app/chamados/services/disputa_emissao.py:790`

1. **Pergunta e efeito da troca.** Compara o dia físico da entrada com o da saída. Exemplo: jornada prevista do dia 10, E dia 11 às 00h10, S dia 11 às 07h50, ambas reclamadas pelo dia 10. Hoje `de == ds` e o predicado retorna `False`. Substituir apenas `de` pelo dia julgado produz `True`. `app/chamados/services/disputa_emissao.py:783-795`, `app/ponto/turnos.py:264-308`.
2. **Lei.** A jornada pertence ao dia julgado. A guarda existente também protege a supressão de falsos órfãos com contexto legado, inclusive quando o contexto informa a data física. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Construir os limites de meia-noite do `dref` já recebido do juiz `dia_do_fato`. Substituir `de` por `entrada_no_dia = inicio <= entrada.timestamp < fim`. O predicado passa a ser `entrada_no_dia != (ds == dref)`. A equivalência decorre da condição original `de != ds and dref in (de, ds)`. `app/chamados/services/disputa_emissao.py:790-792`, `app/chamados/services/disputa_emissao.py:859-861`.

### 07 — Data física da saída

`app/chamados/services/disputa_emissao.py:791`

1. **Pergunta e efeito da troca.** Determina se uma saída fechou fisicamente um turno atravessando a meia-noite. E dia 10 às 22h, S dia 11 às 06h, jornada julgada dia 10. Hoje retorna `True`. Substituindo apenas `ds` pelo dia do turno, retorna `False`, perdendo a guarda do par fechado. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_cross_meianoite_nucleo.py:39-45`.
2. **Lei.** O fechamento pertence ao dia 10. A cobertura de contextos legados da saída física também tem teste próprio. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Substituir `ds` por `saida_no_dia = inicio <= saida.timestamp < fim`. Depois da baixa do 06, a condição completa fica `entrada_no_dia != saida_no_dia`. Preserva exatamente o predicado físico, usando o dia recebido. `app/chamados/services/disputa_emissao.py:790-795`.

**Pendência de lei dos sítios 06 e 07.** Uma órfã independente do dia 11 pode encontrar a guarda satisfeita pelo par fechado do dia 10. Trocar tudo por `t.data_turno == dref and t.cross_meianoite` quebraria a proteção do contexto legado. A identificação inequívoca da órfã quando falta PK está [nao verificado]. A retirada das duas derivações pode anteceder essa decisão de negócio. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`, `app/ponto/turnos.py:329`.

### 09 — Borda inferior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento apurável desde o primeiro dia da janela? Janela 8–14/12, E dia 7 às 22h e S dia 8 às 02h, sem outras marcas. Hoje `semana_muda=False`. Pela jornada do dia 7, a saída seria excluída e `semana_muda=True`, impedindo o silenciamento. `app/chamados/services/limbo_folgas.py:145-170`.
2. **Lei.** A pergunta é presença apurável em dias corridos. L-025 e LEIS-AGRUPA-87, item 4. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `ini`, já calculado, construir sua meia-noite local e utilizar `batidas_apuraveis(colab, inicio)`. Manter a borda superior nesta primeira alteração. Desaparece `timestamp__date__gte`. `app/ponto/turnos.py:2992-3025`.

### 10 — Borda superior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento até o último dia civil? Janela 8–14/12, E dia 15 às 00h10 e S às 05h, reclamadas pelo plantão previsto do dia 14. Sem outras marcas, hoje `semana_muda=True`. Pela jornada, admitiria as marcas e passaria a `False`. `app/chamados/services/limbo_folgas.py:145-170`, `app/ponto/turnos.py:57-61`.
2. **Lei.** Preservar o comparecimento efetivo dentro dos sete dias corridos e excluir retratadas. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Usar `timestamp__lt=fim_exclusivo`, sendo esse limite a meia-noite do dia seguinte a `data`. A consulta continua sendo de existência, incluindo o último dia inteiro. `app/chamados/services/limbo_folgas.py:155-158`, `app/ponto/turnos.py:3017-3024`.

### 11 — Plantio sem pergunta

`app/chamados/services/materializacao.py:454`

1. **Pergunta e efeito da troca.** Qual célula deve fornecer os furos para um plantio sem pergunta? Plantão do dia 21, plantios às 01h e 02h do dia 22, célula 21 com furo e 22 de folga. Hoje consulta 22 e recusa a absolvição. Usando 21, poderia absolver pelo furo da véspera. Esse contracaso está escrito em teste. `app/chamados/services/materializacao.py:453-461`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`.
2. **Lei.** O corte preserva expressamente o dia civil do plantio sem pergunta. Quando há pergunta, prevalecem a célula dona e a âncora forte. `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `dia_civil` pronto como argumento obrigatório no ramo sem pergunta e selecionar `data=dia_civil`. Todos os três chamadores diretos de produção localizados já fornecem `pergunta`. Outra possibilidade é delegar a normalização à função existente `core.filtro.dia_de(loc)`. `app/chamados/services/materializacao.py:236`, `app/chamados/services/materializacao.py:1032`, `app/chamados/services/materializacao.py:1607`, `app/core/filtro.py:118-138`.

A inexistência de chamador dinâmico sem pergunta está [nao verificado].

### 13 — Destino da sobra da grade

`app/escala/utils.py:1965`

1. **Pergunta e efeito da troca.** Em qual linha civil colocar provisoriamente uma marca ainda não consumida pela grade? Existe o caso E 03/10 18h55, S 22h, E 23h e S 04/10 08h59. O juiz fecha o turno de 03/10. A reconciliação recolhe a saída inicialmente posicionada em 04/10. Trocando isoladamente pelo dia julgado, a sobra iria para 03/10 e a reconciliação continuaria procurando em 04/10. `app/escala/tests/test_saida_valida_cross_meia_noite.py:60-92`, `app/escala/utils.py:2121-2159`.
2. **Lei.** A atribuição final é do juiz. A sobra genuinamente sem reclamante fica no dia físico. A saída posicional reconhecida deve ser conservada. L-085, L-115 e PDF-SEM-REGRA-PROPRIA. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:158`, `app/docs/CORTES.md:361`.
3. **Saída.** Construir os intervalos civis das linhas já conhecidas em `_idx_por_data`, usando `_aware(d, time.min)`. Localizar a sobra pelo intervalo que contém seu instante e recuperar a própria data da linha. Preservar a reconciliação posterior pelo turno julgado. Desaparece `locs[_k][0].date()`. `app/escala/utils.py:1421-1422`, `app/escala/utils.py:1961-1983`, `app/escala/utils.py:2107-2159`.

### 14 — Marca dentro de férias

`app/folha/export.py:518`

1. **Pergunta e efeito da troca.** Houve marca apurável fisicamente dentro das férias? E dia 10 às 22h, S dia 11 às 02h, férias iniciando dia 11. Hoje retém pelo dia civil 11 e informa separadamente a jornada 10. A substituição pelo dia do turno eliminaria a retenção. `app/folha/export.py:478-531`, `app/folha/export.py:999-1010`.
2. **Lei.** Conservar o universo apurável e a atribuição da jornada ao seu início. O contrato do export exige o cruzamento físico com as férias. `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`, `app/folha/export.py:478-496`. Corte específico adicional sobre essa retenção [nao verificado].
3. **Saída.** Usar as datas já fornecidas pelas faixas de férias para construir intervalos de instantes. Acumular a data da faixa que contém cada marca e conservar suas PKs. O mapa de jornadas continua vindo de `dia_das_batidas`, como hoje. `app/folha/export.py:502-531`.

Também é possível publicar, pela própria autoridade existente, o mapa `dias_civis` que ela já calcula junto do mapa julgado. `app/ponto/turnos.py:3187`, `app/ponto/turnos.py:3226-3232`.

### 17 — Competência fechada

`app/ponto/janelas.py:96`

1. **Pergunta e efeito da troca.** A correção alcança alguma competência fechada? Corte 21, E 20/10 às 22h, S 21/10 às 02h, jornada do dia 20. Competência 10 aberta e 11 aprovada. Hoje bloqueia pela competência 11. Usando exclusivamente o dia do turno, liberaria a correção. `app/ponto/janelas.py:96-105`.
2. **Lei.** Competência pelo corte cadastrado da empresa, conforme L-026, L-090 e K8. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.
3. **Saída.** Obter diretamente a competência física com `periodo_apuracao_atual(_tz.localtime(timestamp), corte)[1]`. A função existente já opera sobre `day`, `month` e `year`. Obter separadamente a competência de `data_turno` quando fornecida, conservando ordem, deduplicação e guarda dos fechamentos. `app/ponto/janelas.py:36-45`, `app/ponto/janelas.py:96-105`.

### 30 — Alimentação física da fatia

`app/ponto/services/fechamento.py:253`

1. **Pergunta e efeito da troca.** Quais marcas entram na carga física da fatia e de suas bordas? Fatia do dia 21/10, pad 20–22, E dia 19 às 22h e S dia 20 às 02h. Hoje a S entra na borda. Atribuí-la ao dia julgado 19 retiraria essa marca da carga. A geometria também pode perder a quantidade mínima de marcas para examinar a virada. `app/ponto/services/fechamento.py:253-261`, `app/ponto/services/fechamento.py:317-318`, `app/ponto/services/fechamento.py:349-357`, `app/ponto/services/fechamento.py:395-397`.
2. **Lei.** A geometria necessita da carga física. O julgamento da jornada deve respeitar seu início e a troca de vínculo. L-085 e L-132. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`.
3. **Saída.** Trabalhar com o lote apurável e recortar por intervalos de instantes dos dias já fornecidos pela fatia, da virada e das bordas. Preservar ordem, identidade das marcas e o julgamento que já ocorre em `_turnos_do_juiz`. A comparação por instantes tem precedente explícito. `app/ponto/services/fechamento.py:349-418`, `app/ponto/services/vigia_pareador_celula.py:32-33`, `app/ponto/services/vigia_pareador_celula.py:84-89`.

A equivalência integral desse recorte e seu DIFF financeiro estão [nao verificado].

### 33 — Normalização de datetime aware

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual a data civil do instante do evento? E 20/10 às 22h, S 21/10 às 02h, turno do dia 20. A revisão reúne os dias 20 e 21, alcançando competências 10 e 11. Substituir a data física por 20 eliminaria a competência 11 da revisão. `app/ponto/services/fechamento.py:1947-1959`, `app/ponto/services/fechamento.py:2355-2360`.
2. **Lei.** Normalizar no fuso local e identificar competências pelo corte cadastrado. L-080, L-026 e L-090. `app/docs/LEIS.md:109`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar o corte civil à função já existente `core.filtro.dia_de(timezone.localtime(quando))`. Preservar a união com `dias_do_fato`, que contém os dias julgados fornecidos ao evento. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:2355`.

### 34 — Normalização de datetime naive

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual data veio no datetime sem informação de fuso? A saída anterior, entregue como `datetime` naive de 21/10 às 02h, hoje devolve 21/10. Forçar o dia da jornada devolveria 20/10. O mesmo normalizador recebe extremos de intervalos de ausência, que podem atravessar várias competências. `app/ponto/services/fechamento.py:1947-1989`.
2. **Lei.** Preservar as competências atravessadas pelo fato inteiro, seguindo L-026 e L-090. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar a normalização do datetime naive a `core.filtro.dia_de(quando)`, preservando o retorno original para entradas que não sejam datetime. A função existente contempla ambos os tipos de datetime. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:1956-1959`.

Chamador de produção que forneça especificamente uma batida naive e comportamento com objetos de fuso inválidos [nao verificado].

## Limite literal do corte

As mudanças propostas removem derivações locais reais. Algumas reformulam a pergunta em termos de instantes e datas já fornecidas. Outras reutilizam a normalização civil existente. O mapa público de `dia_das_batidas` continua sendo o responsável pela atribuição da jornada. `app/ponto/turnos.py:3027-3054`, `app/core/filtro.py:118-138`.

**SEM SAIDA PELA LEI**, caso se exija substituir toda resposta civil exclusivamente pelo valor de jornada devolvido pelo juiz. Nesse entendimento há duas opções.

- Conservar as respostas civis legítimas, com a retirada das derivações demonstrada acima. O custo é explicitar que essas perguntas podem consumir limites físicos ou a projeção civil já calculada pela autoridade.
- Impor o dia da jornada em todos os sítios. O custo é alterar materialização, cobrança, retenção de férias e competências, conforme os contracasos 04, 06, 07, 09, 10, 11, 13, 14, 17, 30, 33 e 34. Isso colide com as respectivas regras e com a proibição de mudar cálculo durante a troca. `x_1_corte_dia.md.txt:1`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.

## Trocar J por P ou E afrouxaria a allowlist?

**Sim, para uma ocorrência que permanecesse no código.** A sequência documental sustenta essa conclusão.

| Marco | Evidência |
|---|---|
| 27/10 | O corte original determina três classes, registro motivado por sítio e célula vermelha enquanto persistir juízo paralelo. `app/docs/PROMPTS.md:1535-1536`, `app/docs/BACKLOG.md:1925` |
| 26/11 | A célula volta a vermelho com a introdução da catraca, então declarada com 102 J. `app/core/placar_estrutural.py:445-448` |
| 06/12 | Censo de 87 J e agrupamento por pergunta. Corte das sete perguntas da C1 pelo juiz existente. `app/docs/PROMPTS.md:3599-3601`, `app/docs/CORTES.md:690` |
| 11/12 | Registro de 38 baixas dos 87, restando 49. `app/docs/PROMPTS.md:3782`, `app/docs/BACKLOG.md:1925` |
| 16/12 | Determinação expressa de que `DIVIDA_DIA_DA_BATIDA` só desce. `app/docs/BACKLOG.md:3370` |
| 18/12 | Alvo zero e proibição de afrouxar catraca ou allowlist. `x_1_corte_dia.md.txt:1` |

O mecanismo atual torna a adulteração particularmente simples:

- A identidade registrada inclui arquivo, função, expressão AST e ordinal. `app/ponto/tests/test_contract_no_batida_date.py:110-129`.
- A classe fica no valor associado à chave. A catraca filtra somente os valores J. `app/ponto/tests/test_contract_no_batida_date.py:426-445`.
- O selo de cobertura compara as **chaves** dos sítios existentes e registrados. Uma mera troca J → P/E conserva a chave e reduz artificialmente a dívida. `app/ponto/tests/test_contract_no_batida_date.py:452-472`.

Portanto, a baixa legítima exige desaparecer a ocorrência que originou a dívida, com a retirada correspondente do registro. Há precedente dessa modalidade na migração da adesão pós-vínculo e seu mutante de retorno das duas chaves. `app/ponto/tests/test_contract_no_batida_date.py:146-149`, `app/ponto/tests/test_contract_no_batida_date.py:559-569`.

O histórico completo de alterações individuais do registro por commits e a identidade da baixa de 49 para 48 estão [nao verificado]. [nao verificado]

## L-111 — retirada por ausência de chamador

Nenhuma das funções integrais dos 12 sítios está comprovadamente órfã.

| Sítio | Chamador localizado |
|---|---|
| 04 | `app/chamados/juizes.py:853` |
| 06 | `app/chamados/services/disputa_emissao.py:861` |
| 07 | `app/chamados/services/disputa_emissao.py:861` |
| 09 | `app/chamados/services/limbo_folgas.py:167` |
| 10 | `app/chamados/services/limbo_folgas.py:167` |
| 11 | `app/chamados/services/materializacao.py:236` |
| 13 | `app/ponto/management/commands/reconciliar_grade.py:118` |
| 14 | `app/folha/export.py:1000-1009` |
| 17 | `app/ponto/registro_batida.py:208` |
| 30 | `app/ponto/services/fechamento.py:991` |
| 33 | `app/ponto/services/fechamento.py:2355` |
| 34 | `app/ponto/services/fechamento.py:1984-1985` |

O sítio **11** é o candidato mais próximo de código sem uso localizado. Entretanto, o ramo sem pergunta possui proteção explícita em corte e testes próprios. Sua retirada pela L-111 exigiria resolver essa proteção. `app/docs/CORTES.md:599`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`, `app/docs/LEIS.md:139`.

A L-111 estabelece a retirada da função órfã, dos testes que a sustentam e do pendente no mesmo ato. **Baixas comprovadas por L-111 nesta leitura: zero.** `app/docs/LEIS.md:139`, `app/docs/CORTES.md:417`.

## Conclusão

A catraca permanece em **48 J**, com a célula turno/marcos declarada vermelha. Os 12 sítios têm propostas de alterações reais, condicionadas à certificação da equivalência e à resolução dos casos ambíguos identificados. `app/ponto/tests/test_contract_no_batida_date.py:445`, `app/core/contratos_estruturais.py:225-231`.

Nenhum arquivo foi alterado. Execução dos REDs, placar efetivo 20/20 e DIFF das competências 10, 11 e 12 [nao verificado].

_4296 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
