# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 20:14** · publicado em **13/12/2026 20:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 20:14 · sessao f8319bf57fbc · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com banco e o mutante c3 | onde: app/ponto/tests/test_retratada_um_jeito.py:247

- **E1.** A sondagem busca só a PK de uma retratada do colaborador, sem filtro de data. Sem retratada, devolve `{}` em uma consulta. Com retratada, `marcacoes_cruas_por_dia` decide o dia. Mantive `.first()` para preservar o contrato do dublê do calendário. `app/ponto/services/marcacao_exibida.py:10` `app/ponto/tests/test_retratada_um_jeito.py:181` `app/ponto/turnos.py:3126` `app/chamados/tests/e3_lu3_apoio.py:16`
- **E2.** Em memória, com o juiz real e a carga ORM dublada, o plantão 24×48 com entrada às 23h30 de 08/09 reclamou a saída das 01h de 10/09 para 08/09. O teste com banco fecha o mensal em D e confere o dia e o rótulo no calendário, no espelho web e nos quatro PDFs. Também compara presença, minutos e totais com os valores anteriores à inclusão da retratada. A execução com banco e os renders ficam **[nao verificado]**. `app/ponto/turnos.py:3239` `app/ponto/tests/test_retratada_um_jeito.py:75` `app/ponto/tests/test_retratada_um_jeito.py:118` `app/ponto/tests/test_retratada_um_jeito.py:247`
- **E3.** O teste cadastra uma única retratada em D−45 e exige que ela fique fora das seis saídas. Em memória, a cura devolveu `{}` após três leituras simuladas. A c3 também devolveu `{}`, encerrando na primeira leitura. O teste com banco exige as três consultas para provar que a decisão chegou ao juiz. `app/ponto/tests/test_retratada_um_jeito.py:287` `app/ponto/turnos.py:3131` `app/ponto/turnos.py:3201`

**E4. Consultas adicionais sobre a c3**, por colaborador com apenas a retratada antiga, bem fora da janela. A conta vem dos caminhos de leitura. SQL real **[nao verificado]**.

| Saída | Consultas a mais | Onde |
|---|---:|---|
| Calendário | +2 | `app/colaboradores/services/calendario.py:361` |
| Espelho web | +2 | `app/ponto/services/espelho.py:182` |
| PDF mensal | +2 | `app/relatorios/pdf_espelho.py:271` |
| PDF avulso | +2 | `app/relatorios/views.py:1155` `app/relatorios/pdf_espelho.py:741` |
| PDF lote | +2 por coleta. +4 se coletar no mensal e repetir no informacional | `app/relatorios/services.py:265` |
| PDF e prévia de rescisão | +0. A coleta já passa o mapa cru | `app/relatorios/pdf_espelho.py:264` `app/folha/services/rescisao.py:104` |

As duas consultas leem o histórico cru e o apurável. Se houver marca viva na vizinhança, o custo adicional passa a +6 a +8 por coleta nos leitores que passam pela sondagem, conforme a carga de vínculos. O teto do calendário segue em 55. A medição da rota com retratada antiga fica **[nao verificado]**. `app/ponto/turnos.py:3131` `app/ponto/turnos.py:3171` `app/ponto/turnos.py:3211` `app/escala/alimentacao.py:148` `app/core/tests/test_selo_performance.py:260`

**RED-CERTO.** O mutante abaixo restaura a c3. Em memória, ele apagou a saída D+2 do mapa e reduziu de três para uma as leituras da antiga. Essas são as condições que derrubam a asserção de dia de E2 e a de consultas de E3. O patch passou no `git apply --check`. `app/ponto/services/marcacao_exibida.py:13` `app/ponto/tests/test_retratada_um_jeito.py:271` `app/ponto/tests/test_retratada_um_jeito.py:294`

```diff
--- a/app/ponto/services/marcacao_exibida.py
+++ b/app/ponto/services/marcacao_exibida.py
@@ -1,18 +1,26 @@
+import datetime
+
+from django.utils import timezone
+
+
 ROTULO_RETRATADA = 'Marcação retratada'
 
 
 def retratadas_por_dia(colab, ini, fim, *, marcacoes_cruas=None):
     """Retratadas por PK e pelo dia publicado pelo juiz da marcação. [nao verificado]
 
-    Só o juiz recorta por dia: um turno pode incluir marcas fora da janela civil.
     A rescisão já carrega a projeção crua para exibir também as marcas vivas.
     """
     if marcacoes_cruas is None:
         from ponto.models import Batida
 
+        um_dia = datetime.timedelta(days=1)
+        inicio = timezone.make_aware(datetime.datetime.combine(ini - um_dia, datetime.time.min))
+        limite = timezone.make_aware(datetime.datetime.combine(fim + 2 * um_dia, datetime.time.min))
         candidata = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
-        ).only('pk').order_by('pk').first()
+            timestamp__gte=inicio, timestamp__lt=limite,
+        ).order_by('pk').first()
         if candidata is None:
             return {}
         from ponto.turnos import marcacoes_cruas_por_dia
```

Passaram 16 testes selecionados de Resolver e três catracas estáticas, estas com `unittest.TestCase` no lugar de `SimpleTestCase`. A suíte nova parou no import de `django.contrib`. Os ensaios de template e C11 encontraram módulos Django ausentes. Certificação com banco **[nao verificado]**. `app/ponto/tests/test_resolver_f1a_grade.py:62` `app/ponto/tests/test_resolver_passa_na_frente.py:378` `app/core/tests/test_medida_turno_do_par.py:506` `app/ponto/tests/test_retratada_um_jeito.py:5` `app/ponto/tests/test_resolver_f1a_grade.py:23` `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:294`

## 13/12 20:12 · sessao 8656b9a55220 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: rodar a suíte Django | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26

**BLOQUEIA — 0.** O bloqueio anterior fechou. O patch passou em `git apply --check` e recompôs exatamente os dois blobs de produção da c2 indicados no diff, com os testes da c3. O RED anexado rodou quatro testes e falhou apenas nas duas comparações esperadas, pela frase antiga no modelo e na migration. `x_red_c2_patch.txt:1` `x_diff_c3.txt:1` `x_red.txt:12` `x_red.txt:18` [nao verificado]

Reli os dois diffs completos. Os três arquivos cumprem D1–D4. A mudança de produção se limita ao `help_text` do modelo e da `0080`. Os testes cobrem recebimento, anexo posterior, aprovação administrativa e férias avulsas com e sem anexo, exigindo `ferias_derivada` e ausência de gravação. `x_diff_obra.txt:1` `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`

**FILA — 4 preexistentes**

1. PWA mostra “obrigatório” e permite envio vazio. A ajuda generaliza a espera ao lançamento administrativo. `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23`
2. Aprovação em lote atribui bloqueio por falta de documento a “anexo com tipo que desconta”. `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472`
3. A frase antiga consta na `0051`, e a descrição do selo A4 ainda fala em recusa. `app/ponto/migrations/0051_tipoausencia.py:20` `app/ponto/tests/test_a4_estados_com_porta.py:26`
4. PWA e API oferecem Férias, e a porta veta férias avulsas pela falta de origem. `app/ponto/views.py:2791` `app/api/views.py:1842` `app/ponto/services/ausencia.py:330`

Hash do commit da cópia, execução da suíte Django, persistência real, SQL efetivo e produção [nao verificado]. [nao verificado]

## 13/12 20:08 · sessao 85490d7b3385 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar o RED do espelho na c11 e o erro de Pauta no dry antes da suíte inteira | onde: app/ponto/tests/test_lost_update_ausencia_c7.py:144, app/ponto/services/ausencia.py:1330

O recorte fornecido registra 166 testes verdes na candidata, com uma falha esperada, e os mesmos 166 verdes com `c7_04`. As duas correções da c10 fecham os casos de erro SQL exercitados no recorte. Conferi a cópia em leitura. Identidade Git da cópia, execução independente da suíte, frequência em produção e tempos de espera [nao verificado]. Os testes das duas correções estão em `app/ponto/tests/test_lost_update_ausencia_c10.py:69` e `app/ponto/tests/test_lost_update_ausencia_c10.py:105`.

## BLOQUEIO

1. **O RED do SELECT de insumo perdeu a capacidade de provar a fronteira exigida pela c7 D3.** A c10 passou a limpar o arquivo também na cauda. Com `c7_04`, o SELECT roda fora do `atomic` do INSERT, a limpeza da cauda apaga o PDF e o `atomic` genérico desfaz a linha. O teste continua verde. No espelho **sem transação externa**, o INSERT confirma antes do SELECT deslocado, a exceção sobe e o dia fica gravado. Com o código atual, o erro nesse SELECT desfaz o dia. A lacuna de teste foi criada pela combinação c8/c10. O espelho de produção usa essa porta sem upload, e os chamadores de férias conferidos abrem sua própria transação. Chamador de produção do espelho em autocommit [nao verificado]. O RED da c11 precisa observar o dia gravado ou desfeito pela porta real do espelho, em autocommit. `app/ponto/tests/test_lost_update_ausencia_c7.py:46`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:704`, `app/ponto/services/ausencia.py:1557`, `app/ferias/services.py:575`, `app/ferias/services.py:735`, `app/ferias/services.py:968`.
2. **O dry do cron ganhou duas consultas que podem derrubar a rodada.** Para candidato vencido, erro recuperável no SELECT de Pauta aberta ou de autor escapa do dry, interrompe a fila e impede a linha final de contagem. No apply da c10, o mesmo erro é registrado, a ausência avança, o resultado conta `vencidos=1, pautas=0` para o item e a fila continua. Na main o dry chegava à saída sem consultar Pauta nem autor. É regressão da obra no comando manual e quebra a paridade pedida na c5. O cron agendado usa `--apply`. Ocorrência em produção [nao verificado]. `app/ponto/services/ausencia.py:1324`, `app/ponto/services/ausencia.py:1330`, `app/ponto/services/ausencia.py:1336`, `app/ponto/services/ausencia.py:1408`, `app/ponto/services/ausencia.py:1430`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24`, `app/config/crons.py:766`.

## 1 e 9. Decisões da c7 e itens da escalada

| Decisão | Veredito na cópia |
|---|---|
| D1 | Cumprida. Abandono percorre Colaboradores por PK, com um único `atomic` e rollback no dry. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:98`. |
| D2 | Cumprida no commit da própria porta. Limpa criada ou reaberta, e preserva a viva devolvida. `app/ponto/services/ausencia.py:427`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:487`, `app/ponto/services/ausencia.py:1496`. |
| D3 | Cumprida no código. SELECT do insumo no `atomic` do INSERT. Evento e acordador depois dele. A c10 acrescenta a limpeza da cauda. A prova da fronteira do INSERT está aberta no bloqueio 1. `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:690`, `app/ponto/services/ausencia.py:704`. |
| D4 | Cumprida. Compara somente `colaborador_id` após a trava. Se tem Colaborador e falta a Empresa nova, o cartório permite a lavra ordinária e adia a que exige a trava da entrega. `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:102`, `app/ponto/services/cartorio.py:2426`, `app/ponto/services/cartorio.py:2445`, `app/ponto/services/cartorio.py:2495`. |
| D5 | Cumprida. Gate e foto usam peça local. O clique na irmã sem peça é recusado e o clique na raiz pode aprovar o grupo. O dublê tem `documento` e autor. `app/ponto/services/ausencia.py:863`, `app/ponto/services/ausencia.py:880`, `app/ponto/services/ausencia.py:1197`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1790`. |
| D6 | Cumprida no predicado, por status e prazo, com férias fora. O RED de peça local permanece e o de releitura sob trava ficou com a mudança de prazo. `app/ponto/services/ausencia.py:1341`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`, `app/ponto/tests/test_lost_update_ausencia_c5.py:356`. |
| D7 | Cumprida por leitura. Seis casos no arquivo c7, relógio fixo e nenhum callback definido dentro de laço capturando variável. Ruff desta cópia [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:25`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D8 | Sete patches fornecidos. Seis ficam vermelhos no recorte e `c7_04` sobrevive, bloqueio 1. Motivo observado de cada morte sem traceback [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D9 | O inventário do código está abaixo. A entrega integral da c7 e a completude do seu `r.md` [nao verificado]. O fallback de tipo vazio já existia na view da main e agora usa a linha travada. `app/ponto/views.py:3044`, `app/ponto/services/ausencia.py:736`. |

| Item da escalada | Fechamento e produtor |
|---|---|
| 1. Abandono por nome | **Fechou** a inversão específica com a regularização de vários donos. A main já podia tomar Colaborador por nome via lavra. A obra ampliou isso aos dias já cobertos e depois ordenou por PK. Há produtor manual de RH e regularização externa. `app/ponto/management/commands/marcar_abandono_provisorio.py:35`, `app/chamados/services/regularizacao_ext.py:104`, `app/config/crons.py:1516`. |
| 2. Órfão no commit e após INSERT | **Fechou no código** para commit recusado da reabertura, SELECT de insumo e cauda do nascimento genérico/INSS. A regressão do órfão após rollback nasceu com a transação externa da obra. Painel, PWA e app produzem upload. A fronteira de férias tem a lacuna de prova do bloqueio 1. `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:706`, `app/ponto/views.py:2631`, `app/ponto/views.py:2766`, `app/api/views.py:1777`. |
| 3. Troca de Empresa interrompe a fila | **Fechou** a recusa criada na obra. Cadastro de Colaborador é produtor da troca. Troca do próprio FK de Colaborador da Ausência ainda recusa, com escritor de produção desse FK [nao verificado]. `app/colaboradores/views.py:1390`, `app/colaboradores/views.py:1418`, `app/ponto/services/ausencia.py:102`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`. |
| 4. Gate pela raiz | **Fechou**, voltando ao gate local da main. Alinhar a peça referenciada entre portas saiu do escopo por decisão escrita no laço. O painel consome irmãs legadas. Escritor atual de `documento_referencia` [nao verificado]. `app/ponto/services/ausencia.py:880`, `app/ponto/views.py:2844`, `app/ponto/tests/test_lost_update_ausencia.py:402`. |
| 5. Vencida com peça local fora da fila | **Fechou**, voltando ao universo da main. O cron alcança a combinação legada. O anexo normal muda estado no mesmo ato. A exigência antiga de documento continua no texto da Pauta mesmo nesse caso. Estoque legado e produtor normal dessa combinação [nao verificado]. `app/ponto/services/ausencia.py:1157`, `app/ponto/services/ausencia.py:1341`, `app/ponto/services/ausencia.py:1415`. |

A c7 introduziu um problema de teste no ponto de injeção, corrigido pela c8 conforme o histórico fornecido. A cauda ainda exposta após o SELECT e a transação que podia perder o vencimento já vinham da c6. Defeito de produção novo atribuível especificamente ao delta c7 [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:704`, `app/ponto/services/ausencia.py:1358`.

## 2. Campos, escritores e leitores

| Campos | Quem escreve e quem lê |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Lançamento e edição escrevem as entradas. `Ausencia.save` deriva fim, dias e minutos. Transição e curador persistem derivados. H06 chama a edição e lê identidade/valor sob trava. Leem precedência, sobreposição, folha, cartório e H06. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:759`, `app/ponto/services/ausencia.py:1119`, `app/ponto/services/ausencia.py:1923`, `app/ponto/models.py:881`, `app/ponto/precedencia.py:430`, `app/ponto/turnos.py:2950`, `app/folha/export.py:70`, `app/ponto/signals.py:142`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:144`. |
| `status`, `prazo_documento` | Lançamento inicializa. `mudar_estado` grava o estado e derruba o prazo ao sair da espera de documento. Reabertura e rejulgamento podem repor prazo. Anexo, DP e cron delegam. Férias têm rejeição pela origem. Leem painel, app, cron, folha e consumidores do signal. `app/ponto/services/ausencia.py:580`, `app/ponto/services/ausencia.py:809`, `app/ponto/services/ausencia.py:1110`, `app/ponto/services/ausencia.py:1163`, `app/ponto/services/ausencia.py:1341`, `app/ponto/services/ausencia.py:1490`, `app/ponto/services/ausencia.py:1664`, `app/ponto/views.py:2845`, `app/api/views.py:3066`, `app/folha/export.py:87`, `app/ponto/signals.py:277`. |
| `documento`, `descricao` | Lançamento, anexo e reabertura gravam documento. Lançamento, edição, decisão e reabertura gravam descrição. Gate, download, reenvio, lote de atestados e troca leem a peça. Reabertura e backfill leem descrição. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:768`, `app/ponto/services/ausencia.py:880`, `app/ponto/services/ausencia.py:1157`, `app/ponto/services/ausencia.py:1236`, `app/ponto/services/ausencia.py:1484`, `app/ponto/services/ausencia.py:1674`, `app/ponto/views.py:2206`, `app/api/views.py:1807`, `app/ponto/services/atestados_lote.py:46`, `app/ponto/portas/celula.py:801`. |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Lançamento aprovado e decisão carimbam. O modelo preenche `aprovada_em` quando falta. Decisão com período grava as horas. Edição, curador, alteração de período e rejeição de férias gravam `atualizado_em`. Leem cartão, cobertura parcial, cartório e H06. `app/ponto/services/ausencia.py:594`, `app/ponto/services/ausencia.py:767`, `app/ponto/services/ausencia.py:1174`, `app/ponto/services/ausencia.py:1226`, `app/ponto/services/ausencia.py:1664`, `app/ponto/services/ausencia.py:1923`, `app/ponto/models.py:827`, `app/ponto/models.py:881`, `app/ponto/services/dia_decidido.py:555`, `app/ponto/turnos.py:2731`, `app/ponto/services/cartorio.py:383`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:154`. |
| `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100`, `criado_em`, `documento_referencia` | INSERT grava dono, autor, origens e opção de HE. O modelo carimba criação. O backfill e sua reversão gravam a origem de férias. Dono é lido no escopo e na trava, autor no gate, chamado na materialização, agendamento no espelho, criação na API, referência no download e nos grupos. A exclusão da raiz pode zerar sua referência. Leitor produtivo de `Ausencia.hora_extra_100`, produtor atual da referência e escritor de CID da F3 [nao verificado]. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:599`, `app/ponto/services/ausencia.py:1760`, `app/ponto/services/ausencia.py:1868`, `app/ponto/models.py:788`, `app/ponto/models.py:804`, `app/ponto/models.py:826`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:889`, `app/ponto/views.py:2206`, `app/api/views.py:1817`, `app/docs/BACKLOG.md:2658`. |

**FILA herdada, com produtor.** Rejeição em lote e cancelamento individual/em lote ainda compõem `descricao` com a foto anterior à trava. Podem sobrescrever a descrição que Corrigir gravou no meio. O antes da auditoria de cancelamento também vem da foto. Os dois saves integrais do pedido literal foram substituídos por `update_fields`, e o escritor de estado decide depois da releitura. A prova específica do CID na árvore F3 [nao verificado]. `app/ponto/views.py:2494`, `app/ponto/views.py:2530`, `app/ponto/views.py:2978`, `app/ponto/services/ausencia.py:773`, `app/ponto/services/ausencia.py:1099`, `app/ponto/services/ausencia.py:1236`, `app/ponto/services/ausencia.py:1923`.

## 3. Ordem de trava e retenção

| Caminhos que se cruzam | Ordem, volta e comparação com a main |
|---|---|
| Genérico × genérico, inclusive abandono × primeiro INSERT/reabertura | A main podia começar por Ausência ou pela chave viva do INSERT e só então pedir Empresa e Colaborador pelo signal. O caminho novo toma Empresa → Colaborador → Ausência ou chave, antes do conflito. A volta específica entre produtores genéricos fecha. Empresa e Colaborador usam `FOR NO KEY UPDATE`. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:99`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:1084`, `app/folha/export.py:612`, `app/chamados/models.py:3201`. |
| Genérico × INSS, Resolver e plantio | INSS e Resolver entram com Colaborador e então vão para Ausência. Plantio entra com Colaborador → Disputa → Chamado → Pergunta e depois pode escrever Ausência. O signal pode percorrer Ausência → lavra → Disputa/Chamado. Para o mesmo dono, Colaborador comum serializa esses percursos. Com Colaborador sem a Empresa correspondente, a porta pula Empresa e o cartório adia a lavra que a exige. A main já tinha as origens com travas e a volta pelo signal. Fecho de ciclo por vínculos entre donos distintos [nao verificado]. `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:2344`, `app/chamados/services/materializacao.py:2463`, `app/ponto/services/cartorio.py:1128`, `app/ponto/services/cartorio.py:2426`. |
| Abandono × regularização externa ou backfill de fio | Regularização externa fecha o conjunto de Colaboradores por PK, depois Disputas, Chamados e Perguntas. O backfill executável toma Empresas por PK antes dos donos. O abandono agora percorre Colaboradores por PK. O conserto fecha a inversão por nome. O abandono ainda pode passar ao próximo dono carregando travas da lavra do anterior. Ciclo adicional sobre o mesmo fio [nao verificado]. `app/chamados/services/regularizacao_ext.py:104`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`. |
| Troca de plantão × ato de Ausência | A troca trava as cartas de Ausência por PK e depois pede Colaborador em `editar_dia`. Os atos genéricos passam no sentido Colaborador → Ausência. A volta já era possível na main por portas que entravam com Colaborador e reabriam uma linha. Corrigir e Anexar ampliam o lado inverso na obra. **FILA.** Chamador de produção da troca [nao verificado]. `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:812`, `app/ponto/services/ausencia.py:99`, `app/ponto/services/ausencia.py:1142`, `app/ponto/views.py:2628`. |
| Férias × Empresa/Colaborador/Ausência | Criar Agendamento começa por Período. Cancelar/remarcar começa Agendamento → Período → Ausência. O save/delete do espelho pode chegar a Empresa e Colaborador pelo signal. Backfill da origem trava Agendamentos com Período no join e depois Ausências. São ordens herdadas. Na direção oposta, a porta genérica recusa a derivada, e conflito/precedência fazem leitura. Caminho de volta que espere pelo mesmo Agendamento, Período ou espelho [nao verificado]. `app/ferias/services.py:575`, `app/ferias/services.py:646`, `app/ferias/services.py:691`, `app/ferias/services.py:735`, `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:1653`, `app/ponto/services/ausencia.py:1847`, `app/ponto/turnos.py:2950`. |
| Intervalo × ato sobre outro dono | O intervalo conserva a seleção de irmãs abertas e a percorre na ordem do queryset. A obra passou a tomar Colaborador antes de cada Ausência. Se houver grupo legado com mais de um dono, essa ordem pode divergir da ordem global de Colaboradores por PK. A main já podia tomar donos via lavra. Produtor atual do grupo, existência do dado e fechamento de ciclo [nao verificado]. `app/ponto/views.py:2845`, `app/ponto/views.py:2870`, `app/ponto/views.py:2932`, `app/ponto/views.py:2942`, `app/ponto/models.py:833`, `app/chamados/models.py:3180`. |

Além de INSS, Resolver, plantio e férias, entram em transação o abandono, que acumula travas, e a regularização de turno órfão, que já gravou a Justificativa e pode ter tomado donos pelo signal. A resposta simples da disputa chama a materialização depois do seu `atomic` local. O backfill executável citado pode carregar travas do lote até a materialização. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/regularizacao.py:87`, `app/ponto/services/regularizacao.py:116`, `app/ponto/signals.py:188`, `app/chamados/services/disputa_emissao.py:1520`, `app/chamados/services/disputa_emissao.py:1632`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`.

| Porta | Até onde Empresa pode ficar presa |
|---|---|
| Batida | A batida comum não chama `criar_ausencia`. A lavra síncrona e o recálculo podem esperar a Empresa que a ausência segura. Retenção própria vai até a fronteira da lavra ou do recálculo. `app/ponto/registro_batida.py:222`, `app/ponto/registro_batida.py:254`, `app/ponto/signals.py:159`, `app/ponto/services/cartorio.py:1064`, `app/ponto/services/fechamento.py:2256`. |
| App, PWA, painel comum, copiloto | Do início da consulta de conflito ao commit ou rollback local. Reenvio pode tomar Empresa de novo no ato separado de anexar. INSS chega com Colaborador e pula Empresa quando não a detém, inclusive na lavra que precise dela. `app/ponto/services/ausencia.py:81`, `app/ponto/services/ausencia.py:437`, `app/api/views.py:1809`, `app/ponto/views.py:2628`, `app/ponto/views.py:2766`, `app/core/views_ia.py:997`. |
| Painel de decisão e lotes | Aprovar/rejeitar intervalo segura até o fim do grupo ou da transação externa. Lotes HTTP fecham por item. H06 segura por linha, inclusive no dry e durante o `fsync` do apply. `app/ponto/views.py:2451`, `app/ponto/views.py:2492`, `app/ponto/views.py:2870`, `app/ponto/views.py:2942`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:259`. |
| Cron e comandos | Cron de documento segura por item com ação, inclusive durante Pauta, e solta antes da cobrança na execução agendada. Passivo de status e curador, por linha. Abandono segura desde a primeira aquisição até o fim do comando inteiro, inclusive no dry. Na main, dia já coberto podia retornar sem travar e a retenção de Empresa dependia da lavra. O TXT disputa essa mesma Empresa. Duração e impacto medidos [nao verificado]. `app/ponto/services/ausencia.py:1324`, `app/ponto/services/ausencia.py:1358`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/services/ausencia.py:1911`, `app/ponto/management/commands/marcar_abandono_provis

[truncado em 20000 de 44388 caracteres]

## 13/12 20:07 · sessao b19e5085ca58 · CONFERENCIA-MAO-DUPLA-1312-1940 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a passada única dispensa a reconferência quando o recibo é exigível | onde: CLAUDE.md:223

**1. Divergências da conferência anterior**

- Regressão criada pela volta — respondida. Barra. `x_aval.txt:1`, `CLAUDE.md:163`.
- Bug provado no caminho da fatia — respondida. Barra e exige cura. `x_aval.txt:1`, `CLAUDE.md:24–25`, `CLAUDE.md:163–165`.
- Entrega obrigatória ou PRONTO faltante — respondida. Barra. `x_aval.txt:1`, `CLAUDE.md:164`.
- Dúvida de origem, alcance ou regra — respondida. Vai à lista em mão dupla abrangida pelo aval. `x_aval.txt:1`, `CLAUDE.md:167`.
- Inteira vermelha — respondida. Barra pelo portão da suíte. `x_aval.txt:1`, `CLAUDE.md:172`. [nao verificado]
- Laço — em aberto. Quando o laço dispara, ele segura novo construtor? **A)** Sim, até aplicar a decisão. **B)** Só se houver bloqueio provado pelo PRINCÍPIO. `x_aval_1940.txt:2`, `x_aval.txt:1`, `CLAUDE.md:212–218`.
- Reconferência — em aberto. A correção de redação exige nova passada quando o recibo é exigível? **A)** Reconferência verde. **B)** Passada única com dispensa literal por ID. `x_aval_1940.txt:2`, `x_aval.txt:1`, `CLAUDE.md:221–225`, `bin/disjuntor.py:3388–3398`.
- Concorrência, schema e multi-tenant — respondida. Ficam fora da regra nova, com rito inteiro mesmo se o juiz der falso. `x_aval.txt:1`, `CLAUDE.md:172–174`.
- Pétrea — respondida. Fica fora da regra nova e segue como mão única, com opus final completo e `APROVA-DIFF` antes do merge. `x_aval.txt:1`, `CLAUDE.md:293–302`.

**2. Pouso** [nao verificado]

Em mão dupla abrangida, barram **dinheiro gravado errado, mexer em competência exportada, corromper ou misturar dado em silêncio e mudança sem volta**, além de regressão da volta, bug provado no caminho, entrega obrigatória ou PRONTO faltante e inteira vermelha. Dúvida e demais achados sem bloqueio vão ao RELATO. Com os portões satisfeitos, a obra pousa com a lista. Diff ilegível é mão única pelo juiz. `x_aval_1940.txt:2–3`, `x_aval.txt:1`, `CLAUDE.md:159–172`, `bin/mao_unica.py:220–237`.

A edição da regra também tem uma pendência de execução. Qual vaga vale para o Codex escrever o `CLAUDE.md`? **A)** A primeira após o pouso do wrapper que permite a escrita. **B)** A próxima vaga de ferramenta, com aval para opus escrever e outro opus conferir. O wrapper da cópia ainda recusa esse diff. Vigência em produção [nao verificado]. `x_aval_1940.txt:4`, `CLAUDE.md:297–305`, `bin/codex_pergunta.sh:283–290`, `bin/codex_pergunta.sh:355–366`.

**3. Trechos a alinhar**

- `CLAUDE.md` — “Duvida bloqueia”, “a criterio”, “sem construtor novo”, “reconferencia verde” e “mao dupla homologa pela evidencia”, que enumera mutantes sem remeter à proporcionalidade. `CLAUDE.md:167`, `CLAUDE.md:172–174`, `CLAUDE.md:212–225`, `CLAUDE.md:306–307`. [nao verificado]
- `.claude/skills` — na cura, “Bloqueio confirmado volta para cura”, “LACO [...] e B3 valem nos proprios termos” e o alcance de “verificacao FINAL pelo Codex”. Em paradas, vincular “reprovacoes vao a lista” ao escopo do aviso B3 no merge. Na conferência, explicitar a ressalva do recibo conforme a decisão. `.claude/skills/cura-e-selos/SKILL.md:42–57`, `.claude/skills/paradas-e-avais/SKILL.md:20–28`, `.claude/skills/codex-e-agentes/SKILL.md:68`.
- `CORTES.md` — registrar a emenda ao lado de “MAO DUPLA pousa com a lista do que falta” e “nos demais, a criterio”, pela fonte `CORTES.json`. `app/docs/CORTES.md:3`, `app/docs/CORTES.md:645–646`.
- `LEIS.md` — remeter “TODA obra [...] opus final [...] sem excecao” e o ciclo da L-126 à proporcionalidade do PRINCÍPIO. `app/docs/LEIS.md:149`, `app/docs/LEIS.md:224`, `app/docs/CORTES.md:645`.
- Verificador — trocar “Produtor incerto = [nao verificado] e bloqueia” pela regra com seu alcance e aplicar o mesmo critério aos itens que “voltam a bloqueio”. `.claude/agents/verificador.md:19–25`.

**4. Minuta mínima, com a opção A para laço e reconferência**

Substituir `Duvida bloqueia.` por `Dúvida bloqueia fora da exceção de mão dupla abaixo.` Inserir o bloco após `a criterio.`, antes de `MENOS-E-MAIS`. `CLAUDE.md:167`, `CLAUDE.md:174–175`.

> Em mão dupla pelo juiz único, fora de concorrência, schema, multi-tenant e pétrea, dúvida e achado de verificador, conferência de aval ou laço sem bloqueio deste PRINCÍPIO vão ao RELATO e, por si, não seguram construtor nem pouso. O laço mantém a pausa até a decisão. Cumpridos os portões, a obra pousa com a lista. A conferência tem uma passada e corrige redação no ato. Se o recibo for exigível, texto corrigido requer reconferência verde ou dispensa literal. (`x_aval_1940.txt:2–3`, `x_aval.txt:1`, `CLAUDE.md:162–174`, `CLAUDE.md:212–225`) [nao verificado]

## 13/12 20:07 · sessao 4d0d5f332942 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: escrever o contrato v6 e registrar a fatia 2 | onde: x_aval.txt:1 [nao verificado]

**1. O aval fecha a divergência.** A opção B limita a entrega da lei de 23/11 e do C9 ao 12x36 atual desde 2026-11 e leva o restante à fila. Nesse recorte, motor e calculador recebem o mesmo C9 do juiz do turno. O V3 item 1 segue exigindo cauda no trabalhado integral, 0 HE automática na cauda, pendência na Gestão inclusive com dobra e banco igual à base em dia sem C9. O PAR-POUSO mantém o gravado preservado neste pouso e o B3 condicionado ao opus final novo. `x_aval.txt:1` · `x_aval_1945.txt:2–3` · `x_par_pouso.txt:1` · `app/docs/PROMPTS.md:2852,3668` · `app/docs/RELATO.md:4719`

**2. Fora do recorte, os dois caminhos ficam no legado da main.** Isso vale para `Motor12x36` legado, `MotorTurnoPartido`, `MotorTurnoPartidoNoturno`, `MotorComercial`, `MotorPlantao`, `MotorIntermitente` e `Motor12x36ComEscala` com ciclo diferente de `12x36`. Vale também para o 12x36 atual antes de 2026-11. Em todos esses casos, o motor mantém o pareamento legado, o calculador lê os períodos legados e o C9 existente da lista continua lendo as separações pelo teto do dia. A paridade numérica da candidata com a main e o `PROXIMO` ficam [nao verificado]. `x_aval.txt:1` · `x_aval_1945.txt:2–4` · `app/ponto/motor_calculo_v2.py:578,3896,3983` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/services/teto_na_lista.py:68`

**3. Linhas propostas**

`DESENHO PAR-PELO-TURNO: lei=juiz unico; C9 do juiz do turno (_turnos_do_juiz, app/ponto/motor_calculo_v2.py:970) nos leitores do 12x36 atual desde 2026-11; merge so da arvore que o opus final NOVO aprovar.` `x_aval.txt:1` · `app/docs/RELATO.md:175,4719`

`PAR-PELO-TURNO — fatia 2 (lei de 23/11 e C9) — após o pouso do v6, entregar o alcance adiado da lei de 23/11 e unificar no juiz do turno o C9 do Partido e do Comercial no motor e no calculador.` O título distingue a nova linha da fatia 2/4 do TXT. `x_aval.txt:1` · `app/docs/BACKLOG.md:3323`

## 13/12 20:04 · sessao 799cd53c793b · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: anexar o patch e a saída do RED da c2 | onde: x_brief.md:26

**BLOQUEIA**

1. **Entrega da c3.** Falta o patch do RED pedido no brief. A entrega relata duas falhas de literal, e a saída da volta traz apenas `rc=0`. Reconstituí a c2 em memória e confirmei as duas falhas esperadas. A execução original na base exata fica [nao verificado]. `x_brief.md:26` `x_entrega.md:8` `x_red.txt:1`

**Brief**

- **D1 — Cumprida.** Frase exata no modelo e na mesma `0080`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2 — Cumprida.** O selo confere os dois literais, recebimento, anexo posterior e aprovação administrativa com e sem exigência. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37`
- **D3 — Cumprida.** Datas fixas, com e sem anexo, código `ferias_derivada` e consulta de ausência de linha. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`
- **D4 — Cumprida no diff fornecido.** Três arquivos, com a alteração de produção restrita ao `help_text`. `x_diff_obra.txt:1` `x_diff_c3.txt:1`

**Migration.** Depende de `0079_alter_batida_origem_s84` e é a única folha de `ponto` na cópia. O `AlterField` muda só o estado do Django. No banco, o efeito esperado é o registro em `django_migrations`, sem DDL nem alteração dos dados de ausência. SQL efetivo e colisão com a main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:7` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:11` `app/ponto/migrations/0051_tipoausencia.py:20`

**Portas.** PWA e API recebem pedido novo válido em `aguardando_documento` quando o fluxo exige o comprovante. Painel e INSS administrativo gravam `aprovada` sem arquivo. Férias agendadas também nascem `aprovada`. O avulso é recusado pela origem, com ou sem anexo. Atestados Lote consulta e exporta. Aprovação em lote pode barrar a decisão de um pedido já recebido. O cron de documentos encaminha vencidos ao DP, e o comando de abandono lança falta sem anexo. O envio de anexo a uma ausência existente exige arquivo no painel e na API. Cliente nativo e produção [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/services/ausencia.py:938` `app/ponto/views.py:2631` `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:1389` `app/relatorios/views.py:385` `app/ponto/views.py:2455` `app/ponto/services/ausencia.py:1177` `app/ponto/management/commands/marcar_abandono_provisorio.py:76` `app/ponto/views.py:2236` `app/api/views.py:3092`

**FILA**

1. **Preexistente.** PWA mostra “obrigatório” por tipo pago e permite envio vazio. A ajuda generaliza a espera ao lançamento administrativo. Cadastro e lista exibem rótulos próprios. `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43`
2. **Preexistente.** Aprovação em lote atribui o bloqueio sem documento a “anexo com tipo que desconta”. `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472`
3. **Preexistente.** Literal antigo na `0051`, recusa histórica no ticket e descrição no presente no selo A4, cujo teste confirma recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`
4. **Preexistente.** PWA e API oferecem Férias entre os tipos do catálogo, embora o pedido avulso seja vetado pela origem. `app/ponto/views.py:2791` `app/api/views.py:1824` `app/ponto/migrations/0052_seed_tipoausencia.py:23` `app/ponto/services/ausencia.py:330`

**RED e mutantes.** Na repetição independente em memória, a c3 passou 4/4, a c2 reconstituída falhou nos dois literais e os nove patches passaram em `git apply --check`. Os mutantes morreram, em ordem, pelo texto do modelo, texto da migration, recusa, prazo do pedido, transição após anexo, aprovação administrativa, prazo administrativo ausente, prazo indevido e falta da guarda de férias. Suíte Django e persistência real [nao verificado]. `x_red.txt:2` `x_red.txt:3` `x_red.txt:11` [nao verificado]

## 13/12 20:04 · sessao 6788b30a24d0 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte HTTP e Opus verificar os mutantes | onde: app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154

A cura está nos três arquivos do brief. A falha na leitura do aviso agora propaga antes de gravar posto ou histórico. O teste novo do `fetch` passa contra a BASE indicada, que já entrega o aviso no corpo, e falha com o mutante que restringe o aviso da retirada a HTMX. `app/colaboradores/views.py:348`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:721`, `app/colaboradores/views.py:1497`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`

| Decisão | Implementação e RED contra `bdb7f8bf63f342e83270c728d253ab774d862eb3` |
|---|---|
| **E1** | As quatro portas leem o vínculo após as validações de entrada e permissão e antes do `atomic` de escrita. Com duplos em memória, a BASE falhou nas quatro portas ao conferir posto e histórico intactos e ao conferir o estado no instante da leitura. O mutante reproduziu as duas falhas na transferência. `app/colaboradores/views.py:331`, `app/colaboradores/views.py:681`, `app/colaboradores/views.py:711`, `app/colaboradores/views.py:1478`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:206` |
| **E2** | O código captura os nomes antes da escrita. O formatador recebe valores já carregados. Na BASE e no mutante, a falha ao ler o nome do posto do vínculo encontrou posto e histórico já alterados. A verificação abrange a montagem do aviso. A renderização do painel e da linha HTMX também faz suas consultas preexistentes. `app/colaboradores/services/aviso_posto.py:4`, `app/colaboradores/services/aviso_posto.py:12`, `app/colaboradores/views.py:394`, `app/colaboradores/views.py:644`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:217` |
| **E3** | O carregador **não lê o posto do cadastro**. Ele extrai a chave do colaborador, consulta células e vínculos por essa chave e carrega o posto pelo FK do vínculo. A BASE passou no caso sem vínculo. O mutante que usa o posto do cadastro produziu um aviso indevido nesse caso. `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:361`, `app/escala/alimentacao.py:150`, `app/colaboradores/services/aviso_posto.py:6`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:116` |
| **E4** | Cada porta lê `localdate()` uma vez. `vincular_posto` reutiliza essa data no histórico. Inclusão, retirada e transferência conservam `date.today()` no histórico. A exceção do aviso fica fora do tratamento legado de erro. As respostas preservam os textos, os casos sem aviso, o cabeçalho HTMX e o corpo do painel. A BASE passou na data isolada e falhou na ordem da leitura. O mutante da data foi detectado pelas duas chamadas a `localdate()`. `app/colaboradores/views.py:348`, `app/colaboradores/views.py:366`, `app/colaboradores/views.py:393`, `app/colaboradores/views.py:647`, `app/colaboradores/views.py:701`, `app/colaboradores/views.py:728`, `app/colaboradores/views.py:1512`, `app/colaboradores/views.py:1523`, `app/colaboradores/services/aviso_posto.py:12`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173` |
| **E5** | Inclusão e retirada conferem o aviso no corpo sem `HX-Request`, como no `fetch` da tela. As duas passam contra a BASE. O mutante falhou na asserção do aviso no corpo da retirada, com os controles de inclusão por `fetch` e retirada por HTMX passando. `app/templates/colaboradores/postos.html:98`, `app/templates/colaboradores/postos.html:130`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:147`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154` |

Passaram 21 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase`. Os REDs acima foram executados com os corpos das views e dos testes e duplos em memória para requisição, persistência, relógio e renderização. Suíte HTTP com Django e banco, navegador e produção [nao verificado]. A divergência para a certificação é o RED contra a BASE em E5, pois o comportamento já existe nesse hash. `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/tests/test_contract_juiz_tela.py:22`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`

Os patches passaram individualmente em `git apply --check` na raiz da cópia.

**E1. Voltar a ler o vínculo depois de gravar a transferência.** `app/colaboradores/views.py:1496`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -1496,4 +1496,2 @@
     empresa_anterior = colaborador.empresa
-    hoje = timezone.localdate()
-    posto_vinculo = carregar_posto_do_vinculo(colaborador, hoje)
     nome_posto = novo_posto.nome
@@ -1522,2 +1520,4 @@
     from django.urls import reverse
+    hoje = timezone.localdate()
+    posto_vinculo = carregar_posto_do_vinculo(colaborador, hoje)
     aviso = aviso_posto(posto_vinculo, novo_posto.pk, nome_posto)
```

**E2. Adiar a leitura do nome do posto do vínculo até a montagem do texto.** `app/colaboradores/services/aviso_posto.py:9`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -8,3 +8,3 @@
         return None
-    return vinculo.posto_id, vinculo.posto.nome
+    return vinculo.posto_id, lambda: vinculo.posto.nome
 
@@ -23,2 +23,2 @@
         cadastro = f'Posto do cadastro: {posto_nome}.'
-    return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo_posto_nome}.'
+    return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo_posto_nome()}.'
```

**E3. Usar o posto do cadastro como fonte do vínculo.** `app/colaboradores/services/aviso_posto.py:4`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -1,10 +1,6 @@
-from escala import alimentacao
-
-
 def carregar_posto_do_vinculo(colaborador, hoje):
     """Carrega o id e o nome do posto do vínculo antes da troca no cadastro."""
-    vinculo = alimentacao.vinculo_do_dia_carregado(colaborador, hoje)
-    if vinculo is None or vinculo.posto_id is None:
+    if colaborador.posto_id is None:
         return None
-    return vinculo.posto_id, vinculo.posto.nome
+    return colaborador.posto_id, colaborador.posto.nome
 
```

**E4. Ler `localdate()` novamente ao gravar o histórico.** `app/colaboradores/views.py:366`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -365,3 +365,3 @@
             salvar_inteiro(colaborador, 'posto')
-            registrar_mudanca(colaborador, 'posto', str(_posto_antes or '-'), str(posto), hoje,
+            registrar_mudanca(colaborador, 'posto', str(_posto_antes or '-'), str(posto), timezone.localdate(),
                               autor=request.user, posto=posto, motivo='transferencia')
```

**E5. Entregar o aviso de retirada apenas por HTMX.** `app/colaboradores/views.py:732`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -731,3 +731,4 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(posto_vinculo, None, None))
+    aviso = aviso_posto(posto_vinculo, None, None) if request.headers.get('HX-Request') == 'true' else ''
+    return painel_posto(request, pid, aviso=aviso)
 
```

## 13/12 20:03 · sessao f7a8747404f3 · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste em PostgreSQL na base e com c7_04 | onde: app/ponto/tests/test_lost_update_ausencia_c10.py:106

- **G1.** O teste persiste um agendamento sem disparar seu espelho, chama `criar_ausencia` e confirma que a linha já existe antes da injeção. O `execute_wrapper` injeta divisão por zero no `SELECT` do insumo. O teste exige uma única falha com SQLSTATE `22012` e confirma que a mesma exceção chega ao chamador. `app/ponto/tests/test_lost_update_ausencia_c10.py:106`, `:128`, `:134`, `:140`
- **G2.** A contagem do agendamento roda depois da exceção, fora do wrapper e em autocommit. O teste não faz rollback antes dessa consulta. `app/ponto/tests/test_lost_update_ausencia_c10.py:25`, `:134`, `:143`, `:144`
- **G3.** A alteração ficou no arquivo de teste. O relógio usa `AGORA` fixo e as datas da fixture usam literais e `HOJE`. `app/ponto/tests/test_lost_update_ausencia_c10.py:29`, `:106`, `app/ponto/tests/test_lost_update_ausencia.py:28`, `:30`

**RED esperado para `c7_04`.** O mutante move `_insumo_da_folha` de dentro do `atomic` do `INSERT` para a chamada de projeção. Com agendamento, a porta usa `nullcontext`. Assim, quando o `SELECT` falha no mutante, o `INSERT` já foi confirmado e a contagem deve encontrar uma linha. Mensagem esperada: `1 != 0 : A falha no SELECT do insumo deve desfazer o INSERT do espelho.` `app/ponto/services/ausencia.py:437`, `:665`, `:667`, `:704`, `app/ponto/tests/test_lost_update_ausencia_c10.py:144`

A sintaxe do teste e o deslocamento do mutante em memória foram conferidos. `app/ponto/tests/test_lost_update_ausencia_c10.py:106`, `app/ponto/services/ausencia.py:665`

**Pendências.** A passagem na base e a falha do mutante pela mensagem prevista ficam para o Code confirmar em PostgreSQL. Ruff ficou pendente porque o executável estava indisponível. [nao verificado]

## 13/12 20:03 · sessao cf918939c9bb · ESPURIA-TELA-RETRATADA-UM-JEITO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir a borda D+2 e entregar os patches da c1 | onde: app/ponto/services/marcacao_exibida.py:18

**BLOQUEIA**

1. **A borda perde uma retratada.** Reproduzi em memória uma entrada às 23h30 de D e uma saída retratada à 01h de D+2. O juiz põe a saída em D. Com a janela terminando em D, a sondagem devolve vazio no calendário, no espelho e no PDF comum. A rescisão recebe o mapa cru e exibe a marca em D. O teste das 02h cobre D+1. `app/ponto/turnos.py:3126`, `app/ponto/services/marcacao_exibida.py:18`, `app/relatorios/pdf_espelho.py:264`, `app/ponto/tests/test_retratada_um_jeito.py:186`
2. **Patches da c1 ausentes da cópia e do diff fornecido.** D10 pede os seis patches aplicáveis na raiz. O relatório lista os caminhos. Aplicabilidade e causas exatas das falhas dos mutantes 01–08 [nao verificado]. `x_brief.md:37`, `x_red.txt:26`

**FILA 1.** O recorte anterior já permite hoje no calendário e no espelho, enquanto PDF e prévia param em ontem. `app/colaboradores/services/calendario.py:344`, `app/ponto/services/espelho.py:1286`, `app/relatorios/cartao_pela_celula.py:37`, `app/folha/services/rescisao.py:104`

**Demais verificações**

- **Exibição e apuração.** As quatro saídas usam “Marcação retratada”. A única marca abre faixa e card. Às 08h, o teste da c2 exige a PK da viva na sobra e duas ocorrências distintas no PDF: `*08:00` e `08:00 (Marcação retratada)`. O calendário e o espelho leem `retratadas` nos templates, o PDF em `_build_story`. PDF e prévia leem `marcacoes` da rescisão. A faixa lê `tem_card` e a view passa o retorno de `montar_semanas` ao template. Pelo diff, minutos, presença, totais, status e linhas de folha seguem as fontes anteriores. Produção [nao verificado]. `app/ponto/services/marcacao_exibida.py:6`, `app/ponto/tests/test_retratada_um_jeito.py:153`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/templates/ponto/espelho.html:153`, `app/templates/ponto/espelho.html:267`, `app/relatorios/pdf_espelho.py:570`, `app/templates/folha/_rescisao_posicao.html:51`, `app/ponto/views.py:203`, `app/ponto/services/espelho.py:182`, `app/ponto/turnos.py:3026`, `app/folha/porta_export.py:557`
- **Decisão humana.** O calendário exige que a última transição corresponda ao instante vigente e à ação da porta humana. Restaurar limpa o estado. Retratar depois por geofence deixa só o rótulo-base, inclusive com empate de relógio, pois a trilha desempata por ID. `app/ponto/services/retratar_humano.py:59`, `app/ponto/services/retratar_humano.py:98`, `app/ponto/services/retratar_humano.py:217`, `app/chamados/services/acoes_chamado.py:277`, `app/templates/colaboradores/partials/_calendario_grade.html:140`
- **Consultas, por leitura.** Sem candidata, calendário e rescisão somam **+0**, espelho web e PDF mensal/avulso/lote **+1 por janela e colaborador**. Com candidata, a carga histórica soma **4–8**. No calendário, some uma trilha se houver marca exibida e desconte as duas antigas se havia retratada no recorte civil. No lote, a queda do mensal para o informacional pode repetir a coleta. O teto do calendário continua **55** e a fixture cobre o cenário sem retratadas. Medição com retratadas [nao verificado]. `app/ponto/services/marcacao_exibida.py:15`, `app/ponto/turnos.py:3131`, `app/escala/alimentacao.py:148`, `app/colaboradores/services/calendario.py:367`, `app/relatorios/pdf_espelho.py:264`, `app/relatorios/services.py:265`, `app/core/tests/test_selo_performance.py:260`, `app/core/tests/test_selo_performance.py:314`
- **Testes e RED.** Rescisão troca o texto pedido em D6. Caracterização e sobras dublam a nova leitura e preservam as asserções anteriores. A catraca registra a remoção da derivação civil, com **55→54** e **B1 52→51**. Seus três testes selecionados passaram com `unittest.TestCase` no lugar de `SimpleTestCase`. O RED fornecido lista as falhas de regra e também erros de montagem. O 06 derruba a restauração junto com testes de apoio. Tracebacks e suíte com banco [nao verificado]. `x_brief.md:33`, `app/folha/tests/test_rescisao.py:499`, `app/ponto/tests/test_caracterizacao_espelho_unit.py:33`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:289`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:620`, `app/core/tests/test_medida_turno_do_par.py:30`, `x_red.txt:3`, `x_red.txt:49`
- **C3.** Só teste. O caso novo compara a função real por identidade com o pacote sem o atributo e `sys.modules` ocupado pelo dublê. Passou na cópia. Em memória, mover o import de volta matou o teste por falta de `sobras_das_linhas`. O apoio continua entregando a grade dublada. Os imports de topo ocorrem antes de `django.setup()` no `unittest` direto e o leitor só importa biblioteca padrão no topo. Os seis renders originais e a suíte integral ficam [nao verificado]. `app/chamados/tests/e3_lu3_apoio.py:127`, `app/ponto/tests/test_resolver_f1a_grade.py:10`, `app/ponto/tests/test_resolver_f1a_grade.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:63`, `app/ponto/tests/test_resolver_passa_na_frente.py:14`, `app/escala/services/leitor_celula.py:11`

## 13/12 19:50 · sessao 537277911aff · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o alcance da lei de 23/11 e do C9 nos motores que voltam à main | onde: x_aval.txt:2

**1. As três perguntas**

- **Alcance.** Sim. Entrega funcional desde 2026-11 no 12x36 atual. Os oito casos de 08 a 10 ficam na regra antiga e vão ao DP. `x_conferencia_1915.md:22` · `x_aval.txt:2`
- **HE por jornada.** Sim. Fica no v6, com a versão nova desde 11 e o devido da 09 em memória. `x_conferencia_1915.md:24` · `x_aval.txt:2` · `x_leis.txt:12`
- **Lei de 23/11 e C9.** Parcialmente. O aval escolhe onde o v6 entrega a lei, mas deixa sem conciliação a volta à main e o C9 exigido em todos os leitores. `x_conferencia_1915.md:26` · `x_aval.txt:2` · `app/docs/RELATO.md:133`

**2. Porta e horizonte.** O mensal chama `get_motor_cct` → `get_motor`. A fábrica escolhe `Motor12x36ComEscala` por base `12x36` com `hora_inicio`, também aceita a base explícita `12x36_com_escala` e usa a classe para Partido cadastrado que o juiz considera contínuo e cruza a meia-noite, inclusive em ciclo 6x1. O recorte é executável combinando classe exata, `tipo_ciclo == '12x36'` e competência desde 2026-11. A HE já tem o corte de versão 6, que também alcança `Motor12x36`; a lei de 23/11 precisa do recorte no pareamento compartilhado. `app/ponto/services/fechamento.py:958` · `app/core/regua_cct.py:437` · `app/ponto/motor_calculo_v2.py:2766` · `:3331` · `:4018` · `:4071` · `:4101` · `app/ponto/services/cartorio.py:163` · `app/ponto/turnos.py:1462`

**3. Pauta DP.** Cabem juntos. São cinco avisos simples de 08/10 e, para os três casos da 09, aviso com Pauta pago × devido por rubrica. Compare o gravado intacto com as duas regras sobre os mesmos insumos em memória, discriminando a parcela da cura. A sonda reporta **+1.082,3 min** na 09. `calcular_devido=True` em leitura passa pela guarda, mas a regra nova precisa ser selecionada explicitamente nessa medição. O comando atual faz uma leitura comum. Impacto da cura fora de 09/11 volta ao chat antes do pouso. `app/docs/RELATO.md:3683` · `x_casos_medidos.txt:4–6` · `:11` · `x_leis.txt:12` · `app/ponto/services/fechamento.py:778` · `app/ponto/services/cartorio.py:303` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`

**4. Lei viva e avais**

- **23/11 e PAR-POUSO, a divergência.** A lei de 23/11 mantém os separadores por classe, troca o corte `previsto + 4 h` pelo sinal C9 e mantém o teto de 26 h. O PAR-POUSO exige C9 do juiz do turno em todos os leitores, com Partido e Comercial expressamente alcançados. A triagem registra que, na main do diff, o teto podia separar o par que a cópia fecha com C9. **Ronald, o v6 preserva a lei de 23/11 e o C9 nos leitores fora do 12x36 atual ou o restante fica para uma fatia própria?** **A)** Autorizar as exceções à paridade com a main exigidas pela lei e pelo C9. **B)** Manter a paridade, nomear a fatia restante e ajustar expressamente o portão do PAR-POUSO. `app/docs/PROMPTS.md:2852` · `:3667` · `:3674` · `app/docs/RELATO.md:133` · `x_triagem.md:28` · `x_aval.txt:2`
- **a6 confere.** A troca confirmada pelos dois juízos prevalece, com 240 min em D e 240 em D+1. A herança de feriado com vão `< 6 h` vale no mesmo vínculo. Paridade com a main atual [nao verificado]. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2808` · `app/ponto/tests/test_par_pelo_turno_p1.py:442`
- **Demais itens do PAR-POUSO e rito.** Preservar o gravado neste pouso convive com fato novo pela regra da competência e com a L-113 fora da guarda. Seguem a ordem do pouso, a fila seguinte, a lista existente ao DP, a bateria pela regra, o DIFF como impacto, a inteira verde e o opus final novo da árvore que o B3 libera. `app/docs/RELATO.md:3682` · `app/docs/PROMPTS.md:3859` · `app/docs/LEIS.md:147` · `:159–161` · `CLAUDE.md:163–172` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `.claude/skills/cura-e-selos/SKILL.md:44` · `.claude/skills/paradas-e-avais/SKILL.md:29`

**5. Triagem.** Sim. Dos 23 apontamentos, A6/C1 saem pela L-132, A11/B1/B2 e B3/C3 são consolidados, C4 conta uma vez e o riscado entra como nº 19. As oito linhas de fila seguem rastreáveis. `x_triagem.md:5–7` · `:11–40`

**Outros achados**

- A sonda encontrou zero delta de HE por jornada nos 16 dias da 11 e nos 7 da 12. Impacto de noturno, banco e jornada estendida nessas competências [nao verificado]. `x_casos_medidos.txt:1` · `app/docs/RELATO.md:3830`
- A lista cobre C3 no nº 11. Os vetores semanal e Comercial diurno do laudo ficaram sem RED próprio nomeado na triagem. `x_triagem.md:21` · `x_laudo_c.md:11`

## 13/12 19:46 · sessao 9812e8f53b51 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code rodar a matriz Django e os mutantes na pista | onde: app/folha/tests/test_causas.py:196

A cura está em [app/folha/causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-193505/app/folha/causas.py:28), com os casos 1 a 7 em [app/folha/tests/test_causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-193505/app/folha/tests/test_causas.py:196).

### Decisões

| Decisão | Implementação e prova |
|---|---|
| D1 | `trabalho` e parcial reconhecida por `ausencia_parcial_cobra_o_resto` entram nos previstos. A previsão continua vindo dos minutos ou das células do dia. `app/folha/causas.py:43–50,83–88` |
| D2 | Cada dia previsto com `missing` soma um furo. Dispensa e pendência somam zero. O teste do teto exige `1/0` um microssegundo antes e `1/1` no instante inclusivo. `app/folha/causas.py:23–25,53–60`, `app/folha/tests/test_causas.py:298–318` |
| D3 | `sem_periodo` entra nos previstos. A evidência de CADASTRO informa quantos dias há e quantos têm marco apagado. Com marco apagado e sem outro furo, a causa é `indeterminado`. `app/folha/causas.py:53–70,114–115`, `app/folha/tests/test_causas.py:357–368` |
| D4 | Com parcial, zero realizado e zero furos, o ramo devolve `indeterminado` e registra o zero e os estados lavrados das pontas quando presentes. `app/folha/causas.py:105–113`, `app/folha/tests/test_causas.py:150–170` |
| D5 | `_celulas_com_hora` identifica a batida casada. O dia parcial furado com batida continua em `dias_furo`. Se todos os furos forem assim, a causa é `indeterminado`; na janela mista, a evidência discrimina os dias que sustentam a causa. `app/folha/causas.py:60,96–98,134–149`, `app/folha/tests/test_causas.py:108–136,345–355` |
| D6 | A régua vem antes das heurísticas. `sem_ancora` lavrado na parcial furada alcança `escala_fase_nao_declarada`, inclusive quando todos os previstos têm furo. Na integração, o teste fornece o sinal de fase à lavra e confere a leitura da ata. `app/folha/causas.py:91–103`, `app/folha/tests/test_causas.py:138–148,242–256,336–343` |
| D7 | O teste compara o dicionário inteiro da janela sem parcial. O caso 7 confere o `missing` anônimo da ata agregada e o resultado legado. `app/folha/tests/test_causas.py:180–186,370–384` |
| D8 | A guarda da parcial fica antes do ramo legado de `realizado_zero`. A edição de produção se limita ao classificador do JSON. O fechamento atribui a coluna mensal em separado. `app/folha/causas.py:105–131`, `app/ponto/services/fechamento.py:1323–1330` |

### RED e verificação

- **Antes da cura**, cinco testes unitários novos deram seis falhas de asserção, incluindo dois subcasos da janela mista. Os REDs mostraram parcial omitida, causa indevida ou contadores incorretos. O teste de compatibilidade já passava na base. `app/folha/tests/test_causas.py:108–155,180–186`
- **Com a cura**, passaram 28 testes no recorte sem banco e as três asserções do selo de vocabulário do Retrato. O recorte carregou em memória o predicado original de parcial e as classes unitárias. Cada mutante abaixo falhou por asserção e passou em `git apply --check --no-index` na raiz da cópia. `app/chamados/juizes.py:494–504`, `app/folha/tests/test_causas.py:27–186`, `app/folha/tests/test_causas_sem_previsao.py:36–69`, `app/folha/tests/test_retrato_folha_quadros.py:284–311`
- **Pendência para o Code.** A execução da matriz Django e dos seus REDs continua **[nao verificado]**. O ambiente local falhou ao importar `django.test`, antes das fixtures. O encaixe com `a73c61dd4` também está **[nao verificado]**. `app/folha/tests/test_causas.py:4,196`, `app/requirements.txt:13`, `app/docs/RELATO-ARQUIVO.md:45894`

### Mutantes independentes

**D1 — Excluir parciais.** A parcial furada com batida passa de `1/1` para `0/0`. `app/folha/tests/test_causas.py:108`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = []
     prev = trabalho + parciais
```

**D1 — Restringir `_preve` aos dias de trabalho.** A janela só com parcial cai em `sem_escala`. `app/folha/tests/test_causas.py:138`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -83,3 +83,3 @@
     _preve = any((d.get('minutos_previstos') or 0) or (d.get('celulas') or [])
-                 for d in prev)
+                 for d in trabalho)
     if not prev or not _preve:
```

**D2 — Contar ponta sem hora.** A janela com dispensa e pendência ganha um furo. `app/folha/tests/test_causas.py:157`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -55,3 +55,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        elif any(isinstance(c, dict) and not c.get('hora') for c in d.get('celulas') or []):
             furos_parciais.append(d)
```

**D2 — Admitir integral.** O previsto sobe de um para dois. `app/folha/tests/test_causas.py:95`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = ausencias
     prev = trabalho + parciais
```

**D2 — Desligar a saída por isenção.** A janela isenta passa de `0/0` para `1/1`. `app/folha/tests/test_causas.py:103`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -34,3 +34,3 @@
                 'evidencia': 'grade ausente'}
-    if grade.get('isento_ponto'):
+    if False and grade.get('isento_ponto'):
         return {'causa': 'sem_furo', 'dias_furo': 0, 'dias_previstos': 0,
```

**D3 — Somar CADASTRO em `dias_furo`.** A parcial sem período ganha um furo de marcação. `app/folha/tests/test_causas.py:172`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -55,3 +55,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        if _miss(d):
             furos_parciais.append(d)
```

**D3 — Suprimir a saída de CADASTRO com marco apagado.** O diagnóstico passa a dizer `sem_furo` com “nenhuma celula missing”. `app/folha/tests/test_causas.py:172`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -113,3 +113,3 @@
         return resultado(causa='indeterminado', evidencia=evidencia)
-    if not n_furo and furos_cadastro:
+    if False and not n_furo and furos_cadastro:
         return resultado(causa='indeterminado')
```

**D4 — Desligar o ramo de zero realizado com parcial.** O caso com órfã passa a `orfa_isolada`. `app/folha/tests/test_causas.py:150`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,3 @@
     # Na parcial, a evidencia de realizado zero inclui o estado lavrado das pontas.
-    if not n_furo and parciais and not sum((d.get('minutos_realizados') or 0) for d in uteis):
+    if False and not n_furo and parciais and not sum((d.get('minutos_realizados') or 0) for d in uteis):
         evidencia = '%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais))
```

**D5 — Ignorar a batida casada.** A evidência da janela mista passa a atribuir dois dias sem batida à causa. `app/folha/tests/test_causas.py:115`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
     n_furo = sum(bool(_miss(d)) for d in trabalho) + len(furos_parciais)
-    com_batida_casada = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in furos_parciais)
+    com_batida_casada = 0
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**D5 — Tratar qualquer hora como batida casada.** O marcador sintético de isenção passa a sustentar `indeterminado`. `app/folha/tests/test_causas.py:131`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,4 @@
     n_furo = sum(bool(_miss(d)) for d in trabalho) + len(furos_parciais)
-    com_batida_casada = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in furos_parciais)
+    com_batida_casada = sum(any(isinstance(c, dict) and c.get('hora')
+                                for c in d.get('celulas') or []) for d in furos_parciais)
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**D6 — Suprimir a régua quando há parcial.** `FASE_INVERTIDA` perde a precedência. `app/folha/tests/test_causas.py:145`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -92,3 +92,3 @@
     cls = (regua or {}).get('classe')
-    if cls in DA_REGUA:
+    if cls in DA_REGUA and not parciais:
         return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
```

**D6 — Suprimir a precedência de `sem_ancora` na parcial.** A janela `1/1` passa a `adesao_zero`. `app/folha/tests/test_causas.py:138`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -95,3 +95,3 @@
 
-    fase_parcial = any(d.get('sem_ancora') for d in parciais)
+    fase_parcial = False
     if n_furo == n_prev and not com_orfa and not com_batida_casada and not fase_parcial:
```

**D6 — Ler `sem_ancora` só nos dias de trabalho.** O sinal da parcial some da causa de escala. `app/folha/tests/test_causas.py:138,336`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -99,3 +99,3 @@
     if n_furo:
-        n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
+        n_sem_ancora = sum(1 for d in trabalho if d.get('sem_ancora'))
         if n_sem_ancora:
```

**D7 — Promover ausência histórica a parcial pelo `missing`.** A janela legada do teste passa de `2/1` para `3/2`. `app/folha/tests/test_causas.py:180`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d) or _miss(d)]
     prev = trabalho + parciais
```

**D8 — Alterar a palavra no ramo legado de zero.** O selo existente recebe `indeterminado` onde espera `realizado_zero`. `app/folha/tests/test_causas.py:60`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -127,3 +127,3 @@
         if _prev_min and not _real_min:
-            return dict(base, causa='realizado_zero',
+            return dict(base, causa='indeterminado',
                         evidencia='%d dia(s) previsto(s) com celulas ok e zero minuto realizado'
```

## 13/12 19:41 · sessao 28a37e4f0777 · CONFERENCIA-MAO-DUPLA-1312-1940 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se regressão da volta, bug provado, entrega obrigatória ou PRONTO e dúvida ainda barram mão dupla | onde: CLAUDE.md:162

**1. Referências do aval.** O “a critério” está em `CLAUDE.md:174`, com o rito proporcional em `:172–173`. As linhas `:164–166` tratam de entrega, PRONTO e prova. Os quatro danos estão em `:162–163`; `:159` classifica caminhos. `bin/mao_unica.py:220` aponta certo para a função, que devolve mão dupla em `:237`. (`x_aval.txt:2`, anexo)

**2. O que barra hoje e o que o aval faz.** (`x_aval.txt:2`, anexo)

| Item | Hoje | Aval |
|---|---|---|
| Dinheiro errado | Barra. `CLAUDE.md:162` | Mantém. |
| Competência exportada | Barra. `CLAUDE.md:162` | Mantém. |
| Dado corrompido ou misturado em silêncio | Barra. `CLAUDE.md:163` | Mantém. |
| Sem volta | Barra. `CLAUDE.md:163` | Mantém. |
| Regressão criada pela volta | Barra. `CLAUDE.md:163` | Muda para lista se nenhum dos quatro danos for provado. |
| Bug provado no caminho | Barra. `CLAUDE.md:163–165` | Muda para lista na mesma condição. |
| Entrega obrigatória ou PRONTO descumpridos | Barram. `CLAUDE.md:164` | Muda para lista quando tratados como achado. O efeito como portão próprio ficou aberto. |
| Dúvida | Barra. `CLAUDE.md:167` | Silêncio expresso. A exigência de prova permite mandar a dúvida para lista. |
| Inteira vermelha | Barra por portão próprio. `CLAUDE.md:172` | Silêncio expresso. “A obra pousa com a lista” precisa ressalvar esse portão. |

**3. Alcance.** Concorrência, schema e multi-tenant podem cair na frase do aval se o juiz devolver falso. Migration já dá mão única. A regra viva exige revisão Codex, opus final, mutante e censo também nos três casos. Na pétrea, vale mão única com opus final completo e `APROVA-DIFF` mesmo com falso. No código, a aprovação do diff guardado é checada antes do aviso B3. (`x_aval.txt:2–4`, `bin/mao_unica.py:23`, `bin/mao_unica.py:199–237`, `CLAUDE.md:172–174`, `CLAUDE.md:301`, `.claude/skills/cura-e-selos/SKILL.md:55–57`, `bin/disjuntor.py:2395–2407`)

**4. Divergências para o chat.** As opções A preservam os portões e o alcance da regra atual. As B exigem alteração expressa. (`x_aval.txt:2–5`, anexo)

- **Regressão da volta ainda barra?** A) Barra. B) Vira lista fora dos quatro danos. `CLAUDE.md:163`, `CLAUDE.md:146–150`.
- **Bug provado no caminho ainda exige cura antes do pouso?** A) Exige. B) Vira lista fora dos quatro danos. `CLAUDE.md:24–25`, `CLAUDE.md:163–165`, `app/docs/LEIS.md:110`.
- **Entrega obrigatória ou PRONTO faltante ainda barra?** A) Barra. B) Pode pousar com a falta registrada. `CLAUDE.md:164`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:159`.
- **Dúvida sobre o produtor ainda barra?** A) Barra. B) Vai à lista até haver prova de um dos quatro danos. `CLAUDE.md:167`, `.claude/agents/verificador.md:19–22`.
- **Inteira vermelha ainda barra?** A) Barra. B) Pode virar lista e permitir o pouso. `CLAUDE.md:172`, `.claude/skills/cura-e-selos/SKILL.md:50–51`, `.claude/skills/codex-e-agentes/SKILL.md:61–67`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `app/docs/CORTES.md:646`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:133`.
- **O laço ainda segura construtor até a decisão quando dispara?** A) Sim. B) Só com prova de um dos quatro danos. `CLAUDE.md:212–218`, `.claude/skills/cura-e-selos/SKILL.md:42–50`.
- **Correção de redação exige reconferência quando o recibo é exigível?** A) Sim, ou dispensa literal. B) A passada única basta também nesse caso. `CLAUDE.md:221–225`, `bin/disjuntor.py:3809–3822`.
- **O regime de lista alcança concorrência, schema ou multi-tenant com juiz falso?** A) Ficam fora, com rito obrigatório. B) A lista vale também nesses casos, com o rito obrigatório preservado. `CLAUDE.md:173`, `.claude/skills/cura-e-selos/SKILL.md:54–57`, `app/docs/CORTES.md:645–646`.
- **Juiz falso pode tirar o diff pétreo do rito integral?** A) Prevalece a pétrea. B) Prevalece o falso, mediante alteração expressa do rito. `CLAUDE.md:301`, `app/docs/CORTES.md:681–682`, `.claude/skills/cura-e-selos/SKILL.md:57`.

Também precisam de remissão explícita ao PRINCÍPIO a triagem que manda bloqueio confirmado de volta à cura, o aviso B3 limitado ao merge e a L-126, que ainda diz “TODA obra” com opus final “sem exceção”, embora a regra proporcional já tenha sido registrada. (`.claude/skills/cura-e-selos/SKILL.md:42–57`, `.claude/skills/paradas-e-avais/SKILL.md:20–28`, `app/docs/LEIS.md:149`, `app/docs/LEIS.md:224`, `app/docs/CORTES.md:645`)

**5. Minuta mínima, se prevalecerem as opções A.** Inserir no PRINCÍPIO após `CLAUDE.md:174`, antes de `MENOS-E-MAIS` em `:175`. O aval pede registro imediato no RELATO e inclusão pela próxima vaga de ferramenta, com Codex escrevendo e opus conferindo. Cumprimento [nao verificado]. (`x_aval.txt:4`, `CLAUDE.md:297–301`)

> Em mão dupla fora da pétrea e do rito obrigatório acima, achado de verificador, conferência de aval ou laço que não configure bloqueio deste PRINCÍPIO vai ao RELATO e não segura construtor nem pouso. Cumpridos os portões, pousa com a lista. A conferência de aval tem uma passada, com correção de redação no ato, observada a reconferência quando exigível. [nao verificado]

## 13/12 19:37 · sessao 1e785e074a99 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir a resposta quando a leitura falha após a gravação | onde: app/colaboradores/views.py:1504

**BLOQUEIA**

- **Criado pela obra.** Se o carregador falhar, posto e histórico já foram gravados e a tela recebe erro. `vincular_posto` via HTMX já podia falhar nas consultas de escala e geo, e o painel de adicionar/retirar já consultava o banco após gravar. Na transferência e no vínculo sem HTMX, a obra introduziu a consulta pós-gravação onde a resposta antes seguia direto para a confirmação. O teste força a exceção e confere a gravação. `app/colaboradores/views.py:382`, `app/colaboradores/views.py:384`, `app/colaboradores/views.py:633`, `app/colaboradores/views.py:1504`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:189`

**D1–D7**

- **D1 ✓** Serviço único delega ao carregador do dia, sem ler `ativa`. `app/colaboradores/services/aviso_posto.py:4`
- **D2 ✓** Os dois textos correspondem ao brief. `app/colaboradores/services/aviso_posto.py:10`
- **D3 ✓** Vínculo ausente, sem posto ou com posto igual retorna vazio. `app/colaboradores/services/aviso_posto.py:7`
- **D4 ✓** As quatro portas enviam o aviso após gravar. Fragmento HTMX usa `info`, `fetch` recebe HTML e `resposta_acao` mantém a confirmação. `app/colaboradores/views.py:396`, `app/colaboradores/views.py:637`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`
- **D5 ✓** Uma `localdate()` por porta para o aviso, com leitura do vínculo fora do `atomic`. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:164`
- **D6 ✓ estrutural.** A exceção propaga. Rodei 21 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase`. Execução com Django completo [nao verificado]. `app/colaboradores/views.py:382`, `app/core/tests/test_contract_excecoes_engolidas.py:112`
- **D7 ✓ no código e no anexo.** Os casos HTTP pedidos estão presentes, com relógio congelado e checagem do histórico. Reexecução local [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:26`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:64`, `x_red.txt:1`

**Censo e resposta**

- As quatro são as trocas explícitas encontradas. Admissão grava o posto inicial sem aviso. O lote rejeita esse campo, o importador Nexti da cópia grava telefone/e-mail e o admin é somente leitura. Não encontrei troca de posto na API. Sincronização externa por banco [nao verificado]. `app/colaboradores/views.py:346`, `app/colaboradores/views.py:684`, `app/colaboradores/views.py:709`, `app/colaboradores/views.py:1483`, `app/colaboradores/views.py:1274`, `app/colaboradores/services/colaborador.py:170`, `app/colaboradores/management/commands/importar_telefones_nexti.py:113`, `app/colaboradores/admin.py:48`, `app/api/views_core.py:998`, `app/ponto/views.py:62`
- O GET do drawer injeta o corpo sem aviso. GET nas duas portas redireciona para esse painel. Os POSTs por `fetch` reinjetam o corpo com um alerta escapado, que some ao recarregar. HTMX usa só o cabeçalho e `textContent`. O alerta fica antes do fragmento rolável. Leiaute no navegador [nao verificado]. O texto pode identificar posto de outro CNPJ do mesmo tenant, como no teste de transferência. Exposição indevida em produção [nao verificado]. `app/colaboradores/views.py:627`, `app/colaboradores/views.py:675`, `app/colaboradores/views.py:702`, `app/templates/colaboradores/postos.html:65`, `app/templates/colaboradores/postos.html:96`, `app/templates/colaboradores/partials/painel_posto.html:3`, `app/templates/core/_dialogo.html:37`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:153`
- `info` não registra recusa. `resposta_render` mantém 200 e o mesmo `outerHTML` da linha. `resposta_acao` mantém 204 em HTMX e 302 fora dele. As permissões e o histórico seguem iguais. O histórico de `vincular_posto` usa a data local e os outros três mantêm `date.today()`. São **2–3 consultas adicionais** por ação gravada, por leitura do código. `app/core/recusa_critica.py:34`, `app/core/respostas.py:159`, `app/core/respostas.py:173`, `app/templates/colaboradores/partials/painel_vinculo.html:112`, `app/colaboradores/views.py:354`, `app/colaboradores/views.py:687`, `app/colaboradores/views.py:712`, `app/colaboradores/views.py:1493`, `app/escala/alimentacao.py:301`

**FILA**

1. **Duplicação preexistente.** Fora de HTMX, a confirmação já aparecia no corpo e no toast. O aviso novo acompanha as duas cópias. `app/templates/base.html:334`, `app/templates/colaboradores/editar.html:17`, `app/templates/colaboradores/vincular.html:97`
2. **Sobrescrita concorrente preexistente.** Editar cadastro, desligar e reativar fazem `save()` inteiro. Podem devolver ao banco um posto lido antes de uma troca concorrente, sem aviso. `app/colaboradores/views.py:1432`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/colaborador.py:193`
3. **Lacuna dos testes novos.** Uma retirada que avisasse só em HTMX passaria, embora a tela use `fetch`. O RED da base é compatível com a ausência do aviso, do leitor e da exceção; o anexo lista as falhas sem todas as asserções. D1–D7 falham pelos motivos esperados, com falhas adicionais de lint em D1/D4. Reexecução [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146`, `app/templates/colaboradores/postos.html:131`, `x_red.txt:2`, `x_red.txt:17`

## 13/12 19:34 · sessao 60446ab89f79 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte Django e colher a verificação do opus | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26

- **D1.** A frase condicionada do brief está no `help_text` do modelo e na mesma migration `0080`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2.** Separei as verificações do literal para que cada uma falhe pelo próprio texto. O teste de fluxo preserva o recebimento sem anexo em `aguardando_documento`, a passagem para `aguardando_decisao` após anexar e os lançamentos administrativos aprovados, com prazo conforme a exigência do tipo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:56` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:64` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:71`
- **D3.** O teste usa 25 e 26 de junho de 2026. Em férias avulsas sem agendamento de origem, com e sem anexo, exige `AusenciaInvalida` com código `ferias_derivada` e consulta se ficou alguma linha para o colaborador na data. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86` `app/ponto/services/ausencia.py:330`
- **D4.** O diff contém somente os três arquivos do brief. No código de produção, a alteração se limita ao `help_text`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:19`

**RED sem banco.** Executei os quatro testes em memória, com dependências de Django e persistência simuladas. Com o teste da c3 sobre a base c2, os dois testes de texto falharam pela frase anterior, e férias passou pela guarda que já existia. Com a c3, os quatro passaram. Os nove patches abaixo passaram individualmente em `git apply --check` na raiz e produziram as falhas descritas, quando executados isoladamente em memória. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:30` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`

**1. Modelo.** Restaurar a frase da c2 falha na comparação do campo do modelo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:28`

```diff
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.')
+        help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**2. Migration.** Restaurar a frase da c2 falha na comparação da operação `AlterField`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:32`

```diff
--- a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
+++ b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
@@ -15,3 +15,3 @@
                 default=False,
-                help_text='Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.',
+                help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.',
             ),
```

**3. Recebimento.** Reintroduzir a recusa por falta de documento dispara a falha «O pedido sem comprovante deveria ser recebido». `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:53`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -475,2 +475,4 @@
     _st_inicial, _precisa_prazo = estado_inicial(tipo, bool(documento))
+    if not status and _precisa_prazo:
+        raise AusenciaInvalida('Documento obrigatorio.')
     _prazo_doc = None
```

**4. Prazo do pedido.** Desligar o cálculo do prazo para o pedido em espera produz `None` onde o teste espera 30 de junho de 2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:57`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        return 'aguardando_documento', False
     return 'aguardando_decisao', False
```

**5. Anexo posterior.** Retirar a transição deixa o pedido em `aguardando_documento` após anexar. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:65`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,5 +1033,2 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
-        mudar_estado(ausencia, 'aguardando_decisao', por=por,
-                     motivo='documento anexado', request=request)
     return ausencia
```

**6. Aprovação administrativa.** Usar sempre o estado inicial derruba a comparação com `aprovada` nos dois tipos. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:82`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -485,3 +485,3 @@
         data_fim=data_fim, minutos=minutos, hora_extra_100=hora_extra_100,
-        descricao=descricao, status=(status or _st_inicial),
+        descricao=descricao, status=_st_inicial,
         prazo_documento=_prazo_doc, registrado_por=registrado_por,
```

**7. Prazo administrativo com exigência.** Suprimir o prazo em lançamentos aprovados produz `None` para o tipo que exige documento. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:73` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:83`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status != 'aprovada':
         import datetime as _dt_a4
```

**8. Prazo administrativo sem exigência.** Impor prazo a todo lançamento aprovado produz 30 de junho de 2026 para o tipo que dispensa documento. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:83`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo or status == 'aprovada':
         import datetime as _dt_a4
```

**9. Férias avulsas.** Retirar a guarda de origem faz os dois subcasos falharem na expectativa de `AusenciaInvalida`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:92`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -329,4 +329,2 @@
     # existe em ferias. Lancamento avulso de ferias pela tela/API/comando e recusado com o caminho da Gestao de Ferias.
-    if tipo == 'ferias' and agendamento_ferias is None:
-        raise AusenciaInvalida(mensagem_ferias_derivada(colaborador_id=colaborador.pk), codigo='ferias_derivada')
     if agendamento_ferias is not None and tipo != 'ferias':
```

**Dúvidas e pendências.** O Python disponível não importou `django.test`. Suíte Django, persistência real, SQL efetivo da `0080`, produção e certificação independente pelo Code e pelo opus seguem [nao verificado]. [nao verificado]

## 13/12 19:32 · sessao aac06acd0ea6 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: rodar na sombra e conferir os totais 52/23/8 | onde: app/ponto/services/cartorio.py:801

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
import signal
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache
from typing import NamedTuple
from unittest.mock import patch

from django.db import DatabaseError, connection, transaction

ITEM = "COBPARC-FUROS-LEITOR-PARCIAL"
NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
PERIODOS = ("todos", "com_periodo_declarado", "sem_periodo_cadastro", "periodo_nao_verificado")
CASOS = (
    "universo", "omite_previsto", "omite_furo_nominal", "muda_causa",
    "muda_causa_e_omite_furo_nominal", "furo_sem_marco_nominal_na_grade",
)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo):
        self.tipo = tipo


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def somente_leitura(executar, sql, params, many, contexto):
    comando = re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I)
    if not comando or re.search(r";\s*\S", sql):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if comando[1].upper() == "WITH" and re.search(r"\b(INSERT|UPDATE|DELETE|MERGE)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("BloqueioDeLinha")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        raise FalhaDeLeitura(type(erro).__name__) from None


def prazo(_sinal, _frame):
    raise FalhaDeLeitura("PrazoTotalExcedido")


def falha_registrada(_logger, _operacao, erro, **_contexto):
    raise FalhaDeLeitura(type(erro).__name__) from None


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    from django.contrib.auth.models import User

    try:
        return User.objects.only("pk").get(username="sistema")
    except User.DoesNotExist as erro:
        raise FalhaDeLeitura(type(erro).__name__) from None


def observar_emissao(funcao, disputa):
    ref = None

    def eventos(frame, evento, arg):
        nonlocal ref
        if evento == "exception" and isinstance(arg[1], Exception):
            raise FalhaDeLeitura(type(arg[1]).__name__) from None
        if evento == "return":
            ref = frame.f_locals.get("ref")
        return eventos

    def entrar(frame, evento, _arg):
        if evento == "call" and frame.f_code is funcao.__code__:
            return eventos
        return None

    anterior = sys.gettrace()
    try:
        sys.settrace(entrar)
        resposta = funcao(disputa)
    finally:
        sys.settrace(anterior)
    return resposta, ref


class DiaMedido(NamedTuple):
    colaborador: int
    dia: object
    periodo: str
    casos: frozenset
    batida_casada: bool
    pendente: bool
    dispensada: bool
    lampadas_lavradas: bool
    entregue: bool


def preparar():
    from chamados.services.vigia_fio import _em_operacao
    from colaboradores.queries import empresas_visiveis
    from folha.export import competencia_entregue
    from folha.models import ExportacaoDominio, anotar_vigencia, so_vigentes
    from ponto.janelas import janela_fechamento

    empresas = {empresa.pk: empresa for empresa in _em_operacao(empresas_visiveis())}
    janelas = {
        (eid, mes, ano): janela_fechamento(mes, ano, empresa)
        for eid, empresa in empresas.items()
        for mes, ano in COMPETENCIAS
    }
    registros = ExportacaoDominio.objects.filter(
        empresa_id__in=empresas, mes__in=(10, 11, 12), ano=2026,
    ).only("empresa_id", "mes", "ano", "gerado_em", "invalidada_em")
    vigentes = defaultdict(list)
    for registro in so_vigentes(anotar_vigencia(list(registros))):
        vigentes[registro.empresa_id, registro.mes, registro.ano].append(registro)
    entregas = {
        chave: competencia_entregue(*chave, exportacoes=vigentes[chave])
        for chave in janelas
    }
    return empresas, janelas, entregas


def chave_do_dia(colab, dia, empresas, janelas):
    from ponto.janelas import janela_atual

    if dia is None or colab.empresa_id not in empresas:
        return None
    _, fim = janela_atual(dia, empresas[colab.empresa_id])
    chave = (colab.empresa_id, fim.month, fim.year)
    return chave if chave in janelas else None


def medir_causa(empresas, janelas, entregas):
    from chamados.juizes import ausencia_parcial_cobra_o_resto
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia
    from escala.services.leitor_celula import _n_dispensadas, grade_da_celula
    from folha.causas import classificar_causa
    from ponto.services.cartorio import parcial_so_lista
    from ponto.services.fechamento import vinculo_de_referencia
    from ponto.services.lastro import marcos_pendentes
    from ponto.supra_juiz import _celulas_com_hora
    from ponto.turnos import CargaDaJanela, dia_do_turno_da_celula
    from relatorios.furos import contagem_de_marcos, marcos_apagados

    medidas = defaultdict(dict)
    parciais_com_furo = defaultdict(set)
    for (eid, _mes, _ano), (ini, fim) in janelas.items():
        ids = CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=(ini, fim),
            ata__cobertura_parcial=True,
        ).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            cels = carga.celulas_de(colab.pk, ini, fim)
            escalas = carga.vinculos_de(colab.pk)
            grade = grade_da_celula(
                colab, ini, fim, celulas={d: c for (_, d), c in cels.items()},
                escalas=escalas,
            )
            if grade["isento_ponto"]:
                continue
            vinculo = vinculo_de_referencia(colab.pk, ini, fim, escalas, cels)
            regua = {"classe": getattr(vinculo, "regua_classe", "") or ""}
            atual = classificar_causa(grade, regua=regua)
            for i, linha in enumerate(grade["dias"]):
                if not ausencia_parcial_cobra_o_resto(linha):
                    continue
                dia = dia_do_turno_da_celula(linha["data"])
                _, furados = contagem_de_marcos(linha)
                if furados:
                    parciais_com_furo[colab.pk].add(dia)
                chave = chave_do_dia(colab, dia, empresas, janelas)
                if chave is None:
                    continue

                dias = list(grade["dias"])
                dias[i] = dict(linha, tipo_dia="trabalho")
                contraste = classificar_causa(dict(grade, dias=dias), regua=regua)
                nominal = bool(marcos_apagados(linha["celulas"], linha["marcos"]))
                omite_furo = nominal and contraste["dias_furo"] > atual["dias_furo"]
                muda = contraste["causa"] != atual["causa"]
                indicadores = {
                    "universo": True,
                    "omite_previsto": contraste["dias_previstos"] > atual["dias_previstos"],
                    "omite_furo_nominal": omite_furo,
                    "muda_causa": muda,
                    "muda_causa_e_omite_furo_nominal": muda and omite_furo,
                    "furo_sem_marco_nominal_na_grade": furados and not nominal,
                }

                celula = cels[colab.pk, linha["data"]]
                ata = celula.ata
                # Sem julgamento anterior, o juiz isola a ida incondicional à lista.
                if parcial_so_lista(colab.pk, dia, ata, julgada_em=None):
                    periodo = "sem_periodo_cadastro"
                elif ata.get("periodo_parcial") in ("dentro", "fora", "nao_sei"):
                    periodo = "com_periodo_declarado"
                else:
                    periodo = "periodo_nao_verificado"

                medidas[chave][colab.pk, dia] = DiaMedido(
                    colaborador=colab.pk,
                    dia=dia,
                    periodo=periodo,
                    casos=frozenset(caso for caso, sim in indicadores.items() if sim),
                    batida_casada=bool(_celulas_com_hora(linha["celulas"])),
                    pendente=bool(marcos_pendentes(celula)),
                    dispensada=bool(_n_dispensadas(ata)),
                    lampadas_lavradas=bool(ata.get("lampadas")),
                    entregue=entregas[chave],
                )
    return medidas, parciais_com_furo


def medir_emissao(empresas, janelas, parciais_com_furo):
    from chamados.catalogo.query import texto_pergunta_com_data
    from chamados.models import DisputaSupervisao
    from chamados.services.disputa_emissao import MOTIVOS_DATADOS_SET, _data_furo_da_grade

    medidas = defaultdict(set)
    disputas = DisputaSupervisao.objects.filter(
        colaborador_id__in=parciais_com_furo,
    ).select_related("colaborador__empresa", "chamado")
    for disputa in disputas.iterator(chunk_size=500):
        motivos = [
            motivo for motivo in set(disputa.motivos or ()) & MOTIVOS_DATADOS_SET
            if texto_pergunta_com_data(motivo, disputa.contexto) is None
        ]
        if not motivos:
            continue
        resposta, dia = observar_emissao(_data_furo_da_grade, disputa)
        if dia not in parciais_com_furo[disputa.colaborador_id]:
            continue
        chave = chave_do_dia(disputa.colaborador, dia, empresas, janelas)
        if chave is None:
            continue
        caso = "leitor_sem_data" if resposta is None else "leitor_devolve_dia"
        for motivo in motivos:
            unidade = (disputa.pk, motivo, disputa.colaborador_id, dia)
            medidas[chave, "universo"].add(unidade)
            medidas[chave, caso].add(unidade)
    return medidas


def resumo_dias(linhas):
    uniao = {(linha.colaborador, linha.dia): linha for linha in linhas}
    dias = uniao.values()
    return {
        "dias": len(dias),
        "colaboradores_distintos": len({linha.colaborador for linha in dias}),
        "dias_com_batida_casada": sum(linha.batida_casada for linha in dias),
        "dias_com_ponta_pendente": sum(linha.pendente for linha in dias),
        "dias_com_ponta_dispensada": sum(linha.dispensada for linha in dias),
        "dias_com_ponta_pendente_ou_dispensada": sum(
            linha.pendente or linha.dispensada for linha in dias
        ),
        "dias_em_competencia_entregue": sum(linha.entregue for linha in dias),
        "dias_sem_lampadas_lavradas": sum(not linha.lampadas_lavradas for linha in dias),
    }


def publicar(eid, competencia, recorte, resultado):
    mes_ano = None if competencia is None else f"{competencia[0]:02d}/{competencia[1]}"
    print(json.dumps({
        "item": ITEM, "empresa_id": eid, "competencia": mes_ano,
        "recorte": recorte, "resultado": resultado,
    }), flush=True)


def publicar_causa(janelas, medidas):
    escopos = defaultdict(list)
    for eid, mes, ano in sorted(janelas):
        comp = (mes, ano)
        for escopo in ((eid, comp), (eid, None), (None, comp), (None, None)):
            escopos[escopo].extend(medidas[eid, mes, ano].values())
    escopos.setdefault((None, None), [])
    for (eid, comp), linhas in escopos.items():
        resultado = {}
        for periodo in PERIODOS:
            grupo = [linha for linha in linhas if periodo == "todos" or linha.periodo == periodo]
            resultado[periodo] = {
                caso: resumo_dias(linha for linha in grupo if caso in linha.casos)
                for caso in CASOS
            }
        publicar(eid, comp, "causa", resultado)


def publicar_emissao(janelas, entregas, medidas):
    for chave in sorted(janelas):
        eid, mes, ano = chave
        resultado = {}
        for caso in ("universo", "leitor_sem_data", "leitor_devolve_dia"):
            unidades = medidas[chave, caso]
            dias = {(cid, dia) for _, _, cid, dia in unidades}
            resultado[caso] = {
                "unidades": len({(did, motivo) for did, motivo, _, _ in unidades}),
                "dias": len(dias),
                "colaboradores_distintos": len({cid for cid, _ in dias}),
                "dias_em_competencia_entregue": len(dias) if entregas[chave] else 0,
            }
        publicar(eid, (mes, ano), "emissao_sem_data", resultado)


def rodar():
    etapa = "protecao"
    nivel = logging.root.manager.disable
    descarte = Descarte()
    alarme_anterior = signal.getsignal(signal.SIGALRM)
    try:
        signal.signal(signal.SIGALRM, prazo)
        signal.alarm(300)
        logging.disable(logging.CRITICAL)
        with redirect_stdout(descarte), redirect_stderr(descarte):
            if connection.vendor != "postgresql" or connection.in_atomic_block:
                raise FalhaDeLeitura("SessaoPostgreSQLJaEmTransacaoOuIncompativel")
            if not connection.get_autocommit():
                raise FalhaDeLeitura("SessaoSemAutocommit")
            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '150s'")
                    cursor.execute("SELECT current_database(), current_user")
                    if tuple(cursor.fetchone()) != ("sombra", "leitor"):
                        raise FalhaDeLeitura("SessaoForaDaSombraComoLeitor")
                with connection.execute_wrapper(somente_leitura):
                    with patch("core.utils.get_user_sistema", usuario_sistema_lido), patch(
                        "core.observ.registrar_engolido", falha_registrada,
                    ):
                        etapa = "universo_e_entregas"
                        empresas, janelas, entregas = preparar()
                        etapa = "causa"
                        dias, parciais_com_furo = medir_causa(empresas, janelas, entregas)
                        etapa = "emissao_sem_data"
                        emissoes = medir_emissao(empresas, janelas, parciais_com_furo)
                etapa = "rollback"
                transaction.set_rollback(True)
        etapa = "publicacao_causa"
        publicar_causa(janelas, dias)
        etapa = "publicacao_emissao_sem_data"
        publicar_emissao(janelas, entregas, emissoes)
    except BaseException as erro:
        tipo = erro.tipo if isinstance(erro, FalhaDeLeitura) else type(erro).__name__
        print(json.dumps({"item": ITEM, "recorte": etapa, "universo": NV, "erro": tipo}), flush=True)
        return
    finally:
        signal.alarm(0)
        signal.signal(signal.SIGALRM, alarme_anterior)
        usuario_sistema_lido.cache_clear()
        logging.disable(nivel)
    print("SONDA_COMPLETA", flush=True)


rodar()
```

**Notas**

- **A ata já publica o sinal por dia.** A grade chama `batida_dentro_da_parcial`, que delega a leitura dos limites a `periodo_da_parcial_no_dia`. `ata_do_dia` grava `cobertura_parcial` e `periodo_parcial`, e `grade_da_celula` repassa os campos. O teste da cópia cobre a correção posterior do cadastro com a ata ainda em `sem_periodo`. Para o construtor, a fonte é a ata do dia julgado. `app/escala/utils.py:1352–1359` · `app/ponto/turnos.py:2713–2771` · `app/ponto/services/cartorio.py:798–806` · `app/escala/services/leitor_celula.py:558–579` · `app/escala/tests/test_cobparc7_leitor_transporta_a_lampada.py:27–38`
- **O corte de CADASTRO usa `parcial_so_lista` com `julgada_em=None`.** Esse argumento isola o ramo incondicional de `sem_periodo`. Os carimbos `dentro`, `fora` e `nao_sei` comprovam que havia período declarado. `nao_sei` descreve a incerteza sobre a batida. A sonda registra carimbo ausente ou desconhecido em `periodo_nao_verificado`, pois a resposta operacional do emissor, nesses casos, segue o ramo de período declarado sem comprovar o cadastro histórico. `app/docs/CORTES.md:478` · `app/ponto/services/cartorio.py:424–455` · `app/ponto/turnos.py:2713–2740`
- **O cruzamento usa o contraste anterior, um dia por vez.** A sonda chama `classificar_causa` sobre a grade original e sobre a cópia com apenas aquele dia rotulado `trabalho`, usando a mesma régua de referência. No recorte `causa`, `empresa_id: null` agrega a frota e `competencia: null` agrega as três competências. Os distintos usam a união das chaves internas. A batida casada é do mesmo dia **do turno**. Pendência e dispensa aparecem separadas e em união. A entrega segue `competencia_entregue` e a vigência do TXT. `app/folha/causas.py:27–72` · `app/ponto/services/fechamento.py:133–150` · `app/relatorios/furos.py:39–59` · `app/ponto/turnos.py:3108–3112` · `app/ponto/supra_juiz.py:104–123` · `app/ponto/services/lastro.py:150–162` · `app/escala/services/leitor_celula.py:119–124` · `app/folha/export.py:668–706`
- O raspado registra **52 previstos omitidos, 23 furos nominais omitidos e 8 dias com troca de causa**. Registra **zero dias em competência exportada** nesses grupos naquela rodada. A divisão por período, o cruzamento dos 8 com os 23, os distintos por união e as contagens de batida, pendência e dispensa seguem **[nao verificado]**. `x_medida.txt:17–39`
- O caminho de ensaio é `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <arquivo-da-sonda.py>`. Acrescentei a conferência de banco e papel da sessão e um alarme de 300 segundos ao limite de 150 segundos por consulta. Conferi em memória a sintaxe, a união, os cruzamentos, a recusa de SQL e a captura de `ref` com dados sintéticos. A execução integrada na sombra segue **[nao verificado]**. `bin/sonda_leitura.sh:4–5,42–45,94,225–240`

## 13/12 19:29 · sessao f3d6fb1ca208 · RC1-1-AUSENCIA-SEM-COMPROVANTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a frase e verificar a nova volta | onde: app/ponto/models.py:588

### 1. O pedido original

O corte manda corrigir o texto do campo para explicar que a falta do comprovante, por si só, leva o pedido recebido a `aguardando_documento`, com RED e selo próprios. **O texto do campo já estava no pedido.** A frase literal do c2 e a migration `0080` são escolhas da implementação. O corte aponta a linha 584, e o campo está na 588 da cópia. `x_registros.txt:1` `app/docs/CORTES.md:534` `app/docs/BACKLOG.md:768` `app/ponto/models.py:588` `x_diff.txt:22` `x_diff.txt:35`

### 2. O que bloqueia e o que vai para a fila

**O c2 bloqueia pelo texto entregue.** O 7b bloqueia uma regressão criada pela volta e uma entrega obrigatória incorreta. A guarda de férias é anterior à obra. A candidata introduz a promessa de que o pedido do colaborador será recebido e ficará aguardando, mas PWA e API oferecem Férias e encaminham o pedido avulso ao escritor, que o recusa por falta de agendamento de origem, com ou sem comprovante. O bloqueio é corrigir essa promessa no campo. `CLAUDE.md:162` `app/docs/CORTES.md:534` `x_diff.txt:35` `app/ponto/views.py:2766` `app/ponto/views.py:2791` `app/api/views.py:1777` `app/api/views.py:1842` `app/ponto/services/ausencia.py:328`

**A frase antiga erra em mais caminhos na cópia.** “Recusa o lancamento sem comprovante anexado” prevê recusa para atestado, afastamento INSS e licenças com exigência ativa, embora pedidos novos válidos do colaborador entrem em espera no PWA e na API. Também prevê recusa onde o painel administrativo, inclusive no INSS, grava `aprovada` sem arquivo e onde férias agendadas nascem `aprovada`. Em férias avulsas, acerta o resultado e erra a causa. O c2 acerta o caso comum e restringe a frase ao pedido do colaborador, mas ainda promete demais em férias avulsas e em pedidos de tipos que dispensam comprovante, que nascem em `aguardando_decisao`. A comparação usa o literal antigo da cópia. A main viva fica [nao verificado]. `app/ponto/models.py:588` `app/ponto/migrations/0052_seed_tipoausencia.py:14` `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:938` `app/ponto/services/ausencia.py:1389` `app/ponto/views.py:2631` `x_diff.txt:35`

**Fila pelo 7b.** O “obrigatório” do PWA com envio vazio permitido, a mensagem genérica da aprovação em lote e a instrução de atestado por horas que também abrange o lançamento administrativo são achados preexistentes fora da correção do campo. `CLAUDE.md:168` `.claude/skills/paradas-e-avais/SKILL.md:12` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:19`

### 3. Quem vê o texto

- **Literal do `help_text`.** Nenhuma tela leitora encontrada na cópia. Em **Tipos de ausência**, superusuários e usuários com `editar_ausencias` veem “exige” ou um traço na lista e “Exige documento comprobatorio” no painel lateral. Ambos leem o booleano. O Django Admin de Ponto registra `Ausencia`, e o cadastro de `TipoAusencia` usa os templates próprios. `app/ponto/views_tipos_ausencia.py:19` `app/ponto/views_tipos_ausencia.py:37` `app/ponto/views_tipos_ausencia.py:48` `app/templates/ponto/tipos_ausencia.html:43` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/ponto/admin.py:37`
- **Booleano e mensagens.** O catálogo lê a flag. Usuários com acesso a **Atestados Lote** veem a contagem de tipos que exigem documento e estão sem ele, e o CSV leva `sim` ou `nao`. O colaborador vê instruções próprias em **Solicitar Ausência** no PWA e recebe uma mensagem com prazo quando o pedido entra em espera. A API retorna opções e estados, sem o literal. A tela do app nativo fica [nao verificado]. `app/ponto/catalogo/ausencias.py:249` `app/relatorios/views.py:347` `app/templates/relatorios/atestados_lote.html:53` `app/ponto/services/atestados_lote.py:119` `app/ponto/services/atestados_lote.py:130` `app/templates/ponto/submeter_ausencia.html:9` `app/ponto/views.py:2785` `app/api/views.py:1832` `app/api/views.py:1842`

### 4. Decisão — continuar

> Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.

A frase descreve o nascimento do pedido e usa o rótulo do estado no modelo. Conferência por leitura do código. `app/ponto/models.py:705` `app/ponto/services/ausencia.py:473` `app/ponto/services/ausencia.py:926`

| Caso | Resultado da conferência |
|---|---|
| Férias | O avulso falha na validação de origem. O agendado é materializado como `aprovada`, e férias estão fora da cobrança de documento ao colaborador. `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:894` `app/ponto/services/ausencia.py:1389` |
| Atestado | Com a exigência ativa, o pedido novo válido sem anexo entra em `aguardando_documento`. O anexo posterior o move para `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/services/ausencia.py:942` `app/ponto/services/ausencia.py:1034` |
| Afastamento INSS | O pedido válido do colaborador segue o juiz comum quando a exigência está ativa. O lançamento administrativo passa `aprovada` explicitamente. `app/ponto/migrations/0052_seed_tipoausencia.py:15` `app/ponto/services/ausencia.py:942` `app/ponto/views.py:2622` `app/ponto/views.py:2636` |
| Licença | Paternidade, luto e maternidade têm exigência no seed. Com a flag ativa, ficam em espera sem anexo. Se a flag for desligada, o pedido entra em `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/catalogo/ausencias.py:250` `app/ponto/services/ausencia.py:942` |
| Lançamento administrativo | O painel grava `aprovada`. O escritor calcula o prazo separadamente, de modo que pode haver prazo mesmo na ausência já aprovada. `app/ponto/views.py:2631` `app/ponto/services/ausencia.py:475` `app/ponto/services/ausencia.py:486` |
| App | PWA e API delegam o estado do pedido novo ao escritor comum. O reenvio pela API pode devolver `ja_recebido`. A operação de anexar a um registro existente exige arquivo. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/api/views.py:1811` `app/api/views.py:3093` |

**Próximo ato do Code.** Conferir as referências e registrar no RELATO `DECIDIDO PELA LEI 7b: continuar com a frase condicionada | contestavel`. Em seguida, despachar em cópia a correção do literal no modelo e na mesma `0080`, com o selo conferindo os dois textos, o recebimento, a guarda de férias na porta e a aprovação administrativa. Colher RED, mutantes e verificação independente antes do pouso. O corte já dá o escopo dessa volta. `CLAUDE.md:171` `CLAUDE.md:204` `CLAUDE.md:212` `.claude/skills/raias-e-pouso/SKILL.md:36` `app/docs/CORTES.md:534` `app/docs/LEIS.md:149` `x_diff.txt:1`

Execução da suíte, RED independente, SQL efetivo da migration, cadastro ativo, acessos e comportamento em produção [nao verificado]. [nao verificado]

## 13/12 19:26 · sessao d41aba62c297 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: limitar a promessa aos pedidos que aceitam envio sem comprovante | onde: app/ponto/models.py:588

**BLOQUEIA**

1. **A obra criou a promessa, a recusa já existia.** Férias vêm com `exige_documento=True` no seed e aparecem nas opções do PWA e da API. O pedido avulso recebe `ferias_derivada` por faltar o agendamento de origem. Confirmei a guarda em memória com e sem arquivo. `app/ponto/migrations/0052_seed_tipoausencia.py:23` `app/ponto/views.py:2791` `app/api/views.py:1842` `app/ponto/services/ausencia.py:330`

**Brief**

- **D1 — Cumprida no literal.** Modelo e mesma `0080` têm a frase pedida. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2 — Cumprida pela ressalva.** Com datas fixas, o teste cobre recebimento, anexo e aprovação administrativa. A aprovação sem anexo tem prazo se o tipo exige documento e `None` se dispensa. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:27` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:55` `app/ponto/services/ausencia.py:477`
- **D3 — Cumprida no diff fornecido.** Só mudam os três arquivos previstos, sem alteração de fluxo. `x_diff_obra.txt:1`

**Migration.** A `0080` depende da `0079_alter_batida_origem_s84` e é a única folha de `ponto` na cópia. O `AlterField` muda apenas `help_text` no estado do Django. O efeito esperado no banco é o registro em `django_migrations`, sem DDL nem alteração dos dados de ausências. SQL efetivo e colisão na main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` `app/ponto/migrations/0051_tipoausencia.py:20`

**Portas.** PWA e API recebem pedido novo sem anexo em `aguardando_documento` quando o tipo exige e a origem é válida. API e painel exigem arquivo na operação de anexar. Painel, INSS administrativo e férias agendadas gravam `aprovada`. O cron de abandono lança falta pelo escritor comum, e o de documentos encaminha vencidos ao DP. App nativo [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/services/ausencia.py:938` `app/api/views.py:3093` `app/ponto/views.py:2236` `app/ponto/views.py:2636` `app/ponto/views.py:2648` `app/ponto/services/ausencia.py:1391` `app/ponto/management/commands/marcar_abandono_provisorio.py:76` `app/ponto/services/ausencia.py:1177`

**FILA**

1. **Preexistente.** O PWA pede anexo e mostra “obrigatório” por tipo pago, com envio vazio permitido. Cadastro e lista têm rótulos próprios. A ajuda generaliza a espera para o lançamento administrativo. `app/templates/ponto/submeter_ausencia.html:9` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23`
2. **Preexistente.** Atestados Lote consulta e exporta. Aprovação em lote pode barrar um pedido já recebido sem anexo e atribuir o bloqueio a “anexo com tipo que desconta”. `app/relatorios/views.py:385` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2455` `app/ponto/views.py:2472`
3. **Preexistente.** O literal antigo fica na `0051`. O ticket registra a recusa histórica, e o selo ainda a descreve no presente, embora teste o recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`

**RED.** O anexo simulado mostra as oito falhas esperadas, em ordem: frase do modelo, frase da migration, recusa, prazo do pedido, transição após anexo, aprovação explícita, prazo da aprovação com exigência e prazo indevido sem exigência. Os oito patches passaram em `git apply --check`. A entrega relata o RED da base c1 pela frase antiga. `volta rc=0` sozinho não demonstra essa falha. RED independente na base, suíte Django e produção [nao verificado]. `x_red.txt:1` `x_red.txt:3` `x_red.txt:10` `x_entrega.md:7` [nao verificado]

## 13/12 19:25 · sessao 0b4dc75c5fb2 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: decidir se dias_furo inclui lampada apagada de parcial sem periodo | onde: app/docs/CORTES.md:478

## 1. Zero realizado com ponta pendente ou dispensada

**A lei decide a contagem. A palavra mensal é decisão técnica.** A L-024 diz que “a grade é fonte única de previsto”. A L-061 manda “ler a lâmpada”, e a L-073 exige comparar o instante ou ter fato encerrado. Assim, uma parcial com previsão lavrada entra em `dias_previstos`. A ponta pendente (`acesa=None`) e a dispensada (acesa, sem batida e com carimbo) somam zero em `dias_furo`. Essas leis definem fonte, previsão e vencimento. A L-102 define “Sem turno pareado” nos leitores do dia. A L-103 define o zero declarado no fechamento. Nenhuma delas escolhe a palavra do diagnóstico mensal. `app/docs/LEIS.md:75,97,102,130–131` · `app/ponto/services/cartorio.py:623–627,970–983` · `app/escala/services/leitor_celula.py:173–203`

**Saída técnica: `indeterminado`.** Exemplo, uma única parcial com entrada dispensada, saída pendente, previsto positivo, zero minuto realizado e sem veredito da régua ou órfã. A saída é **1 previsto / 0 furos**, com a evidência “1 dia previsto, zero minuto realizado. Entrada dispensada, saída pendente.” A lista mostra **a apurar**. Para item cujo motivo já seja `furo_espelho`, o Retrato mostra **Sem causa**. O ramo atual escreveria “células ok” e daria a pílula **Não bate**. Ao vencer a saída ainda apagada, a mesma janela passa a **1/1**. `app/folha/causas.py:58–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:241–244,283–291,416–427` · `app/ponto/services/cartorio.py:945–955,970–983`

## 2. Furo com batida casada no mesmo dia

**DECIDIDO PELA LEI L-039 e L-088:** o marco apagado é “em aberto”. Falta é decidida e exige dia previsto sem trabalho e sem justificativa. O corte **FALTA-UM-SIGNIFICADO** manda exibir separadamente o furo em aberto no cartão. O corte **RESPOSTA-LEI-A-TELA-2411-0050** admite `FURO_PARCIAL` com batida em casos do dia encerrado. A L-033 trata da retenção quando só falta intervalo. Esses textos decidem o significado do furo, o que o dia pode acusar e, no último caso, o que pode reter. A palavra mensal e sua pílula ficam como decisão técnica. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** fixam a régua do vínculo de referência e delimitam aquele pouso de causa/hash. O `BACKLOG` registra a divergência do leitor na fila 1, sem prescrever a palavra. `app/docs/LEIS.md:83,89,122` · `app/docs/CORTES.md:338,468,471,658` · `app/docs/BACKLOG.md:929`

**Saída técnica: `indeterminado` quando a causa depender da inferência que a batida desmente.** Exemplo, uma parcial com uma batida casada e outra ponta vencida e apagada, sem órfã nem veredito de escala. A saída é **1/1**, com a evidência “1 de 1 dia previsto com marco apagado. Há batida casada no mesmo dia.” Se houver também órfã na folga, a evidência pode registrar esse fato. A conta continua **1/1** e a troca de dias segue sem prova. Leia a hora casada da ata e preserve a precedência da régua. Se a classe for `FASE_INVERTIDA`, saem **1/1**, `escala_fase_deslocada` e a evidência da régua ou a própria classe. A fase não declarada também continua disponível quando `sem_ancora` vier lavrado e o ramo for alcançado. `app/ponto/supra_juiz.py:104–123` · `app/escala/services/leitor_celula.py:173–203,546–553` · `app/folha/causas.py:13–20,58–72,92–108`

## 3. Parcial sem período em mês com outros furos

**DECIDIDO PELO CORTE COBERTURA-PARCIAL-PERIODO e pelas L-006 e L-099:** “parcial sem período” é **CADASTRO**, vai à lista do admin e fica sem chamado. O teste da cópia mostra duas lâmpadas apagadas, nenhuma dispensa e `PARCIAL_SEM_PERIODO` como resultado do dia. A L-089 limita o efeito da ausência a dia previsto. **COBERTURA-ABONO-DO-PERIODO** separa ausência de justificativa e fixa o dia de início na virada. **PARCIAL-BORDA-V2-2511** fixa a borda da dispensa. **JUSTIFICATIVA-B-NAO-FECHA** exclui casos de CADASTRO da contagem específica de dias que virariam falta inteira no DIFF. Cada um desses textos tem um objeto definido. O contrato de `dias_furo` quando a janela mistura CADASTRO e BATIDA segue **[nao verificado]**. É a única decisão de negócio pendente. `app/docs/LEIS.md:64,123–124` · `app/docs/CORTES.md:478,489,512,664` · `app/ponto/services/cartorio.py:424–455` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204`

## Entrega menor

**Dá para recuperar os 23 como evidência factual.** O próprio classificador pode devolver um subtotal explícito de **dias de parcial carimbada com marco nominal apagado na ata**, junto do diagnóstico existente. Isso cobre **23/23** dias no recorte medido (`8 + 10 + 2 + 2 + 1`), entre **52** dias previstos omitidos. A sonda isolada registrou **8** dias com troca de palavra. O cruzamento desses 8 com os 23 e a parcela dos 23 com `sem_periodo` estão **[nao verificado]**. O subtotal mantém `causa`, a evidência atual, `dias_previstos` e `dias_furo` do diagnóstico intactos. Mantém também o tipo do Retrato, a prontidão, o ranking e a retenção, que têm suas próprias entradas. Para mostrar o subtotal na lista mesmo quando a palavra antiga é `sem_furo`, a célula da lista precisaria exibi-lo explicitamente. Hoje ela mostra um traço nesse caso. `x_medida.txt:17–39` · `app/folha/causas.py:23–46,74–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:1171–1174` · `app/folha/export.py:1093–1098,1176–1183` · `app/escala/services/furos_diarios.py:176–179`

**Trocar só os dois contadores oficiais pode deixar palavra e contagem em contradição.** Uma janela antes `sem_furo` pode passar a `dias_furo > 0` e ainda carregar “nenhuma célula missing”. O subtotal factual, com o universo explícito, evita atribuir os 23 à causa antiga, mas deixa aberta a correção do diagnóstico mensal. Uma fatia mensal restrita a parciais com período declarado já pode usar as saídas técnicas acima. Quantos dos 23 ela cobre está **[nao verificado]**. `app/folha/causas.py:39–46,74–108` · `app/escala/services/leitor_celula.py:558–565` · `x_medida.txt:17–39`

## Sobreposição com JUSTIFICATIVA-PAGA-O-PERIODO

**Sim, no ramo de `realizado_zero`.** A c12 foi registrada como entregue e commitada na raia `a73c61dd4`, com `sem ata → indeterminado` em `classificar_causa`. A cópia lida ainda tem o ramo de zero sem essa guarda por dia. A obra reabriu como lateral pelo **CORTE-LU2-06-PAGA**. A entrada de **11/12 16:49** no `BACKLOG` pede **MEDIR** colaboradores, dias e deltas de abono, faltas e DSR. O encaixe é técnico: ambos os casos precisam impedir uma conclusão indevida no ramo de zero, um por falta de ata e o outro pelos estados que a ata efetivamente lavrou. Pouso da c12, estado atual da raia, identidade Git da cópia e execução dos REDs desta leitura estão **[nao verificado]**. `app/docs/RELATO-ARQUIVO.md:45894` · `app/docs/CORTES.md:589` · `app/docs/BACKLOG.md:2527` · `app/folha/causas.py:74–90`

## O que o construtor recebe como decidido

- **Fonte e contagem.** **A, aplicar:** ler o carimbo existente e contar uma vez cada dia com `missing` lavrado, preservando isenção, `_preve` diário e régua. Custo: exercitar integral, pendência, dispensa e vencimento pela ata. **B, filtrar só por `trabalho`:** alteração zero, com os 23 dias ainda omitidos. `app/chamados/juizes.py:494–504` · `app/folha/causas.py:23–72` · `app/docs/LEIS.md:60,97,99` · `x_medida.txt:17–39`
- **Palavra nos casos 1 e 2.** **A, aplicar:** usar `indeterminado` com o fato lavrado quando faltar prova para uma causa específica. Custo: a pílula fica **Sem causa** nesses casos. **B, preservar as heurísticas atuais após ampliar o filtro:** diff menor, com risco demonstrável de “células ok”, “nenhuma batida” ou “previsto sem batida” em desacordo com a ata. `app/folha/causas.py:74–108` · `app/folha/retrato_folha.py:278–291` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## O que só o Ronald pode responder

- **Qual é o universo de `dias_furo` na janela mista?** Exemplo: um dia de trabalho com furo de BATIDA e uma parcial `sem_periodo` com lâmpada apagada, ambos previstos. **A — contar marcos nominais apagados:** **2/2**. A evidência mensal precisa identificar o dia de CADASTRO e o dia de BATIDA. Custo: um contador reúne dois donos e exige explicar a composição. **B — contar furos de BATIDA:** **2/1**. A evidência registra a parcial como CADASTRO, e a palavra de batida se apoia no outro dia. Custo: `dias_furo` deixa de representar todas as lâmpadas nominais apagadas. Nas duas opções, a parcial segue na lista do admin. Quantos dos 23 mudariam entre A e B está **[nao verificado]**. `app/docs/CORTES.md:478,512` · `app/docs/LEIS.md:122,124,140` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204` · `app/folha/causas.py:39–46` · `CLAUDE.md:195–221` · `x_medida.txt:17–39`

## 13/12 19:21 · sessao 8d407f167f10 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 5 | proximo: rodar a sonda na copia de ensaio e conferir as unioes observaveis | onde: app/chamados/services/materializacao.py:603

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from pathlib import Path
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import BooleanField, Case, OuterRef, Q, Value, When
from django.utils import timezone
from django.utils.dateparse import parse_datetime

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
SEM_DATA = "sem data"
UM_DIA = timedelta(days=1)
UM_MICROSSEGUNDO = timedelta(microseconds=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo, mensagem, origem=None):
        super().__init__(mensagem)
        self.tipo = tipo
        self.origem = origem


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def local(arquivo, linha):
    partes = Path(arquivo).parts
    nome = "/".join(partes[partes.index("app"):]) if "app" in partes else Path(arquivo).name
    return f"{nome}:{linha}"


def origem_do_erro(erro):
    tb = erro.__traceback__
    ultimo = None
    ultimo_do_app = None
    while tb is not None:
        arquivo = tb.tb_frame.f_code.co_filename
        ultimo = local(arquivo, tb.tb_lineno)
        if "app" in Path(arquivo).parts:
            ultimo_do_app = ultimo
        tb = tb.tb_next
    return ultimo_do_app or ultimo or NV


def erro_publico(erro):
    if isinstance(erro, FalhaDeLeitura):
        return {
            "tipo": erro.tipo,
            "onde": erro.origem or origem_do_erro(erro),
            "mensagem": str(erro),
        }
    mensagens = {
        "TimeoutError": "Prazo da leitura excedido.",
        "OperationalError": "A operacao de leitura do banco falhou.",
        "AttributeError": "A resposta veio sem um atributo exigido.",
        "KeyError": "A resposta veio sem uma chave exigida.",
        "TypeError": "A chamada de leitura recebeu uma forma inesperada.",
        "ValueError": "A leitura devolveu um valor fora do contrato.",
    }
    tipo = type(erro).__name__
    return {
        "tipo": tipo,
        "onde": origem_do_erro(erro),
        "mensagem": mensagens.get(tipo, "A leitura levantou uma excecao."),
    }


def proteger_sql(executar, sql, params, many, contexto):
    if contexto["connection"].alias != connection.alias:
        raise FalhaDeLeitura("OutraConexao", "Consulta fora da conexao protegida.")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura", "Comando SQL recusado.")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("TravaDeLinha", "Pedido de trava de linha recusado.")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        mensagem = {
            "57014": "Consulta SQL cancelada ou com prazo excedido.",
            "25006": "PostgreSQL recusou comando em transacao de leitura.",
            "42P01": "Relacao esperada ausente da copia.",
            "42703": "Coluna esperada ausente da copia.",
        }.get(estado, "Consulta PostgreSQL falhou.")
        raise FalhaDeLeitura(type(erro).__name__, mensagem, origem_do_erro(erro)) from erro


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


class Sonda:
    def __init__(self, item, *, total_exato, balde_sem_data=False):
        from chamados.services.vigia_fio import _em_operacao
        from colaboradores.queries import empresas_visiveis
        from ponto.janelas import janela_fechamento

        # app/chamados/services/vigia_fio.py:282; app/ponto/janelas.py:66
        self.item = item
        self.total_exato = total_exato
        self.balde_sem_data = balde_sem_data
        self.empresas = {e.pk: e for e in _em_operacao(empresas_visiveis())}
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, emp)
            for eid, emp in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.linhas = defaultdict(dict)
        self.erros = []

    def envelope(self):
        return (
            min(ini for ini, _ in self.janelas.values()),
            max(fim for _, fim in self.janelas.values()),
        )

    def chave(self, empresa, dia):
        if dia is None:
            if self.balde_sem_data and empresa in self.empresas:
                return empresa, SEM_DATA, None
            return None
        for mes, ano in COMPETENCIAS:
            chave = empresa, mes, ano
            janela = self.janelas.get(chave)
            if janela is not None and janela[0] <= dia <= janela[1]:
                return chave
        return None

    def marcar(self, colab, dia, unidade, rotulos, *, positivo=False, incerto=False):
        chave = self.chave(colab.empresa_id, dia)
        if chave is not None:
            assinatura = tuple(sorted(rotulos))
            self.linhas[chave][unidade] = colab.pk, assinatura, positivo, incerto

    def falha_registrada(self, logger, operacao, erro, **_contexto):
        if (logger, operacao) == ("chamados.materializacao", "tipo_marco_divergente"):
            # app/chamados/services/materializacao.py:603
            return
        if self.item == "CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA" and (
            logger, operacao
        ) == ("chamados.vigia_fio", "fio_do_admin_lista"):
            # app/chamados/services/vigia_fio.py:185
            self.erros.append({"etapa": "lista", "erro": erro_publico(erro)})
            return
        frame = sys._getframe(1)
        onde = origem_do_erro(erro) if erro.__traceback__ else local(
            frame.f_code.co_filename, frame.f_lineno,
        )
        raise FalhaDeLeitura(
            type(erro).__name__, "O leitor registrou falha interna.", onde,
        ) from erro

    def publicar(self):
        chaves = list(sorted(self.janelas))
        if self.balde_sem_data:
            chaves.extend((eid, SEM_DATA, None) for eid in sorted(self.empresas))
        if not chaves:
            print({"item": self.item, "universo": "universo vazio"}, flush=True)
            return

        bases = {}
        for chave in chaves:
            eid, mes, ano = chave
            bases[chave] = {
                "item": self.item,
                "empresa_id": eid,
                "competencia": mes if ano is None else f"{mes:02d}/{ano}",
            }
            linhas = self.linhas[chave].values()
            universo = (
                {"unidades": len(linhas), "colaboradores_distintos": len({r[0] for r in linhas})}
                if linhas else "universo vazio"
            )
            print({**bases[chave], "universo": universo}, flush=True)

        unioes = defaultdict(set)
        com_lacunas = defaultdict(set)
        universos = defaultdict(set)
        for chave in chaves:
            linhas = self.linhas[chave].values()
            if not linhas:
                continue
            eid = chave[0]
            por_unidade = Counter()
            por_colab = defaultdict(set)
            positivos = set()
            incertos = set()
            for cid, rotulos, positivo, incerto in linhas:
                assinatura = (
                    *rotulos,
                    "positivo_observavel" if positivo else "sem_positivo_observavel",
                    "indeterminado" if incerto else "leitura_concluida",
                )
                por_unidade[assinatura] += 1
                por_colab[cid].add(assinatura)
                if positivo:
                    positivos.add(cid)
                if incerto:
                    incertos.add(cid)
            perfis = Counter(tuple(sorted(perfil)) for perfil in por_colab.values())
            print({
                **bases[chave],
                "resultado": dict(sorted(por_unidade.items())),
                "combinacoes_por_colaborador": dict(sorted(perfis.items())),
                "uniao_observavel": len(positivos),
                "uniao": len(positivos) if self.total_exato and not incertos else NV,
            }, flush=True)
            universos[eid].update(por_colab)
            unioes[eid].update(positivos)
            com_lacunas[eid].update(incertos)

        periodo = "10-12/2026 + sem data" if self.balde_sem_data else "10-12/2026"
        for eid in sorted(self.empresas):
            base = {"item": self.item, "empresa_id": eid, "competencia": periodo}
            if not universos[eid]:
                print({**base, "universo": "universo vazio"}, flush=True)
                continue
            print({
                **base,
                "universo_colaboradores_distintos": len(universos[eid]),
                "uniao_observavel": len(unioes[eid]),
                "colaboradores_com_leitura_indeterminada": len(com_lacunas[eid]),
                "uniao": len(unioes[eid]) if self.total_exato and not com_lacunas[eid] else NV,
            }, flush=True)
        for erro in self.erros:
            print({"item": self.item, **erro}, flush=True)


def perguntas(sonda):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id__in=sonda.empresas)


def carregar(qs):
    return qs.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula", "batida_origem",
    ).prefetch_related("decisoes")


def data_do_contexto(valor):
    if not valor:
        return None
    try:
        return date.fromisoformat(str(valor)[:10])
    except ValueError:
        return None


def bloco_1(s):
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import COBRANCA
    from chamados.juizes import _celula_furada
    from chamados.models import ChamadoColaborador
    from chamados.services import disputa_emissao as de, pergunta_no_app as app
    from chamados.services.declaracao_texto import _marcos_faltantes
    from chamados.services.fabrica_da_celula import limbo_vai_a_pauta, motivos_a_perguntar
    from colaboradores.models import Colaborador
    from ponto.models import Ausencia
    from ponto.services.cartorio import parcial_so_lista
    from ponto.turnos import (
        CargaDaJanela, _pelo_efeito, _q_cobertura, ausencia_cobre,
        ausencia_explica_o_dia_inteiro, dia_do_turno_da_celula,
    )

    # app/docs/PROMPTS.md:1984; app/chamados/services/materializacao.py:60
    def ausencia_inteira(colab, dia):
        a = ausencia_cobre(colab, dia, para="cobranca") if dia is not None else None
        return a is not None and ausencia_explica_o_dia_inteiro(a)

    for (eid, _mes, _ano), (ini, fim) in s.janelas.items():
        ids = _pelo_efeito(
            Ausencia.objects.filter(colaborador__empresa_id=eid), "cobranca",
        ).filter(_q_cobertura(ini, fim)).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        if not colabs:
            continue
        carga = CargaDaJanela(colabs, ini, fim)
        chamados = defaultdict(list)
        for ch in ChamadoColaborador.objects.filter(
            colaborador_id__in=[c.pk for c in colabs],
            colaborador__situacao="ativo", status_local__in=COBRANCA,
            modulo_origem__in=CALADOS_POR_ISENCAO,
        ).select_related("celula"):
            dia = app._dia(ch)
            if dia is not None and ini <= dia <= fim:
                chamados[ch.colaborador_id, dia].append(ch)
        por_dia = defaultdict(list)
        for p in carregar(perguntas(s).filter(
            disputa__colaborador_id__in=[c.pk for c in colabs],
            conversa=False, data_evento__range=(ini, fim),
        )):
            por_dia[p.disputa.colaborador_id, p.data_evento].append(p)

        for c in colabs:
            vivas = app.perguntas_do_app(c, em_lote=True, agora=AGORA)
            no_app = {p.chamado_destino_id for p in vivas}
            for d in carga.cobertura(c, "cobranca"):
                dia = dia_do_turno_da_celula(d)
                a = de._coberto_por_ausencia(c, dia)
                a_proposto = ausencia_inteira(c, dia)
                b = _celula_furada(c, dia.isoformat())
                flags = {
                    "a_cala" if a else "a_passaria",
                    {True: "b_acusa", False: "b_cala", None: "b_indeterminado"}[b],
                }
                cel = carga.celula(c.pk, d)
                estado, _ = _marcos_faltantes(c, dia.isoformat())
                if cel is None or estado == "sem_celula":
                    flags.add("ata_sem_resposta")
                else:
                    lista = parcial_so_lista(c.pk, d, cel.ata, cel.julgada_em, AGORA)
                    flags.add("lista_dp" if lista else "fora_da_lista_dp")
                    motivos = motivos_a_perguntar(cel, HOJE, AGORA)
                    if motivos:
                        flags.add("emissao_pauta_dp" if limbo_vai_a_pauta(cel, motivos)
                                  else "emissao_com_motivo")
                    else:
                        flags.add("emissao_sem_motivo")

                # app/chamados/services/pergunta_no_app.py:164
                mudou = False
                for ch in chamados[c.pk, d]:
                    ch.colaborador = c
                    if estado == "sem_celula":
                        continue
                    antes = app.retencao(ch, no_app, vivas, HOJE)
                    with patch.object(de, "_coberto_por_ausencia", ausencia_inteira):
                        depois = app.retencao(ch, no_app, vivas, HOJE)
                    if antes != depois:
                        mudou = True
                        flags.add("muda_resposta_do_passivo")
                        if app.dono(antes) != app.dono(depois):
                            flags.add("muda_dono_do_passivo")
                    else:
                        flags.add("passivo_sem_mudanca")
                # app/chamados/services/disputa_emissao.py:1961
                for p in por_dia[c.pk, d]:
                    plano = de.reabrir_credor_de_pergunta_viva(p, executar=False, agora=AGORA)
                    if plano == "reabriria":
                        flags.add("reabertura_planejada")
                    elif plano and "credor_toca_exportada" in plano:
                        flags.add("reabertura_recusada_k6")
                    elif plano:
                        flags.add("reabertura_recusada")
                    else:
                        flags.add("sem_ato_de_reabertura")
                if a != a_proposto:
                    flags.add("a_sensivel_ao_aval")
                s.marcar(c, d, (c.pk, d), flags, positivo=mudou, incerto=a != a_proposto)


def recusa_de_origem(p, memo, origem=None):
    from chamados.models import BatidaRetratadaNaoEFato, EpisodioSemDiaDoTurno
    from chamados.services.fio import recusa_batida_retratada

    prova = copy(p)
    prova.conversa = False
    if origem is not None:
        prova.batida_origem_id = origem
    try:
        recusa_batida_retratada(prova, memo)
    except BatidaRetratadaNaoEFato:
        return "retratada"
    except EpisodioSemDiaDoTurno:
        return "episodio_sem_dia"
    return "sem_recusa"


def bloco_2(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.management.commands.backfill_decisoes_pergunta import (
        _grupos_fora, admin_decidiu_sem_ato, horizonte_por_empresa,
    )
    from chamados.models import PerguntaDisputa
    from chamados.services.fio import CHAVE_DA_FAMILIA, universo_da_linha, veto_de_competencia
    from ponto.turnos import batidas_apuraveis

    # app/chamados/services/fio.py:1874; app/chamados/migrations/0053_pergunta_unica_por_familia.py:42
    campos = CHAVE_DA_FAMILIA[FAMILIA_BATIDA]
    motivos = motivos_da_familia(FAMILIA_BATIDA)
    ini, fim = s.envelope()
    sementes = perguntas(s).filter(
        Q(data_evento__range=(ini, fim)) | Q(data_evento__isnull=True),
        motivo__in=motivos, batida_origem__isnull=False,
    ).exclude(batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"))
    indice = next(x for x in PerguntaDisputa._meta.constraints
                  if x.name == "pergunta_unica_por_episodio")
    qs = PerguntaDisputa.objects.filter(
        batida_origem_id__in=sementes.order_by().values("batida_origem_id"),
        motivo__in=motivos,
    ).annotate(
        no_indice=Case(When(indice.condition, then=Value(True)),
                      default=Value(False), output_field=BooleanField()),
    )
    grupos = defaultdict(list)
    memo = {}
    for p in carregar(qs).iterator(chunk_size=500):
        grupos[tuple(getattr(p, campo) for campo in campos)].append(p)
    grupos = [ps for ps in grupos.values()
              if any(recusa_de_origem(p, memo) == "retratada" for p in ps)]
    pks = [p.pk for ps in grupos for p in ps]
    if not pks:
        return

    # app/chamados/management/commands/backfill_decisoes_pergunta.py:121
    candidatos = set(admin_decidiu_sem_ato(pks=pks))
    sem_data = set(admin_decidiu_sem_ato(sem_dia=True, pks=pks))
    horizonte_diverge = any(linha[3] for linha in horizonte_por_empresa())
    por_dono = defaultdict(list)
    for ps in grupos:
        for p in ps:
            if p.pk in candidatos:
                por_dono[p.colaborador_id].append(p)
    vetadas, sem_competencia = set(), set()
    for ps in por_dono.values():
        empresa = ps[0].colaborador.empresa
        memo_k6 = {}
        componentes = [{p.pk, *(q.pk for q in universo_da_linha(p))} for p in ps]
        fora, _, sem_comp = _grupos_fora(
            componentes, lambda dias: veto_de_competencia(empresa, dias, memo_k6),
        )
        vetadas.update(fora)
        sem_competencia.update(sem_comp)

    for ps in grupos:
        duplicado = len(ps) > 1
        colide = sum(p.no_indice for p in ps) > 1
        tem_sem_data = any(p.data_evento is None for p in ps)
        for p in ps:
            c = p.disputa.colaborador
            flags = {"grupo_duplicado" if duplicado else "grupo_unitario"}
            if colide:
                flags.add("colide_no_indice")
            if tem_sem_data:
                flags.add("grupo_com_sem_data")
            if p.pk in sem_data:
                flags.add("admin_sem_ato_fora_do_horizonte_sem_data")
            elegivel = p.pk in candidatos and not (
                horizonte_diverge or p.pk in vetadas or p.pk in sem_competencia
            )
            if p.pk in candidatos:
                flags.add("silencio_elegivel_na_leitura" if elegivel else "silencio_barrado")
            if p.pk in vetadas:
                flags.add("veto_k6")
            if p.pk in sem_competencia:
                flags.add("competencia_indeterminada")
            if horizonte_diverge and p.pk in candidatos:
                flags.add("horizonte_diverge")
            s.marcar(c, p.data_evento, p.pk, flags, positivo=duplicado or elegivel)


def bloco_3(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.juizes import perguntas_corrigiveis
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from core.models import LogAuditoria
    from ponto.turnos import batidas_apuraveis

    ini, fim = s.env

[truncado em 20000 de 49521 caracteres]

## 13/12 19:20 · sessao 7575aae29d2f · COBPARC-FUROS-LEITOR-PARCIAL · censo · origem=Code

RESUMO: achado | bloqueia 3 | proximo: fechar as tres respostas de lei antes de abrir o construtor | onde: app/folha/causas.py:79

# Dossiê — COBPARC-FUROS-LEITOR-PARCIAL

A entrada como **OBRA** está demonstrada para o diagnóstico. O filtro atual descarta a parcial carimbada antes de contar previstos e furos. A sonda encontrou **52 dias previstos omitidos em 17–36 colaboradores**, **23 dias com furo nominal omitido em 11–22**, e **8 dias cuja inclusão mudou a palavra da causa em 5–8**. Só a empresa 2 em novembro teve **10 colaboradores distintos** com furo omitido, atingindo o limiar da obra. A troca isolada do filtro também muda quais casos chegam às heurísticas de causa. É aí que a proposta do anexo precisa de corte. (`app/folha/causas.py:39–46`, `app/folha/causas.py:79–108`, `CLAUDE.md:233–238`, `x_medida.txt:17–39`)

## 1. Mapa curto

`classificar_causa` devolve `causa`, `evidencia`, `dias_previstos` e `dias_furo` para o plano de ação do fechamento. O fechamento materializa o resultado para a lista do DP e para o Retrato. Hoje, a parcial rotulada `ausencia` fica em `uteis`, pode contribuir com órfãs e minutos realizados, e fica fora de `prev` e `furo`. (`app/folha/causas.py:1–8`, `app/folha/causas.py:28–46`, `app/folha/causas.py:84–85`, `app/ponto/services/fechamento.py:1316–1328`, `app/ponto/services/fechamento_lista.py:124–126`, `app/folha/retrato_folha.py:1153–1174`)

| Ordem atual | Resposta e papel da parcial hoje |
|---|---|
| Grade ausente ou isenção | `indeterminado` ou `sem_furo`, ambos com `0/0`, antes de ler os dias. (`app/folha/causas.py:32–37`) |
| Sem previsão | `sem_escala` ou `sem_previsao_escala`. Minutos e células da parcial ficam fora de `_preve`, mas sua órfã pode escolher a segunda palavra. (`app/folha/causas.py:39–64`) |
| Régua com classe reconhecida | A classe do vínculo de referência da janela escolhe a causa depois de `_preve`. A parcial hoje pode deixar a janela sem previsão e impedir que se chegue à régua. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1320–1327`) |
| Sem furo nominal entre os previstos | `orfa_isolada` até dois dias com órfãs, `indeterminado` acima disso, depois `realizado_zero` ou `sem_furo`. A parcial já pesa em órfãs e realizado, mas seus minutos previstos e suas pontas apagadas ficam fora. (`app/folha/causas.py:72–90`) |
| Com furo e sem veredito da régua | Em ordem, `adesao_zero`, `escala_fase_nao_declarada`, `dias_trocados`, `falta_real`. Furo e fase da parcial ficam fora. A órfã da parcial já pode impedir `adesao_zero`, mas só órfã de `folga` abre `dias_trocados`. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–108`) |

## 2. Censo de leitores e escritores

Há três contagens homônimas relevantes. O JSON conta dias do diagnóstico. A coluna mensal `dias_previstos` conta `trabalho` **e** `ausencia` para prontidão. O ranking conta linhas de `FuroDiario` que têm marcos furados. (`app/folha/causas.py:39–46`, `app/ponto/services/fechamento.py:1292–1296`, `app/folha/export.py:1176–1183`, `app/escala/services/furos_diarios.py:176–181`)

| Leitor | Efeito da obra e uso do valor |
|---|---|
| **Lista do fechamento, tela inicial e lote** | `montar_resumos` passa o JSON gravado. A célula mostra a palavra, usa a evidência no tooltip e publica a palavra como valor da coluna. Palavra e evidência podem mudar após regravar. Os dois contadores do JSON ficam dentro do objeto e só aparecem quando a frase os inclui. Uso de conferência. (`app/ponto/views.py:1063–1075`, `app/ponto/views.py:1172–1174`, `app/ponto/services/fechamento_lista.py:124–126`, `app/templates/ponto/_fech_linha.html:29–32`, `app/templates/ponto/_fech_lote.html:8`) |
| **Lavrador do Retrato, tela, PDF e Raio-X** | `_causas_gravadas` extrai somente `causa`. Para item já classificado como `furo_espelho`, a palavra escolhe o `tipo`. Após nova lavra, podem mudar a pílula, sua contagem e as linhas do recorte filtrado. Status, motivo, datas e saldo vêm de outras entradas. O comando soma status no relatório e grava as linhas em `--apply`. Tela, PDF e Raio-X leem o recorte do Retrato. (`app/folha/retrato_folha.py:416–427`, `app/folha/retrato_folha.py:629–675`, `app/folha/retrato_folha.py:1153–1174`, `app/folha/retrato_folha.py:1215–1255`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/views_retrato.py:196–200`, `app/folha/views_retrato.py:260`, `app/folha/views_retrato.py:394–419`, `app/folha/views_retrato.py:520`) |
| **Prontidão da lista** | O número fica igual. `prontidao` compara a **coluna mensal** com zero e usa as horas previstas como denominador. O classificador escreve outro valor, dentro do JSON. (`app/ponto/services/fechamento_lista.py:89`, `app/folha/export.py:1176–1211`, `app/ponto/services/fechamento.py:1323–1331`) |
| **Retenção, TXT, PDF dos retidos e PDF de validação** | O diagnóstico deixa os números e a seleção dessas portas intactos pelo código. O bloqueio `furo_espelho` vem de `motivos_retencao_celula`. O TXT seleciona os itens `entra` e monta rubricas. O PDF dos retidos usa os itens e dias do preview. O vínculo com valor efetivamente entregue está **[nao verificado]**. (`app/folha/export.py:802–858`, `app/folha/export.py:1093–1105`, `app/folha/export.py:1448–1454`, `app/folha/views.py:826–847`, `app/folha/views.py:855`, `x_medida.txt:17–39`) |
| **Ranking web/PDF e listas de pendências** | A contagem própria fica igual. `ranking_colabs` agrega e ordena `dias_furo` de `FuroDiario`. O ranking web e PDF exibem a razão, e as listas exibem o número. A seleção dos retidos de cadastro usa `classificar_export` em separado. (`app/escala/services/furos_diarios.py:176–181`, `app/escala/services/furos_diarios.py:231–236`, `app/templates/relatorios/ranking_furos.html:58–72`, `app/relatorios/views.py:1704–1739`, `app/relatorios/views_pend.py:23–26`, `app/relatorios/views_pend.py:55–96`, `app/templates/relatorios/pendencias_cadastro.html:50`, `app/templates/relatorios/pendencias_espelho.html:50`) |
| **Comandos de recálculo, comparação e restauração** | `recalcular_fechamento` soma e compara `CAMPOS`, inclusive a coluna mensal, e seu `fechamentos_mexidos` pode deixar passar uma mudança só na causa. As fotos de `aplicar_09_corte_b`, `aplicar_09_he_intra`, os diffs `diff_col900`, `diff_passivo_s84`, `diff_janela_he_total` e os snapshots/restores leem a coluna mensal. `e6_piso_autopsia` a imprime. `mapa_divergencia` soma e cruza um conjunto local homônimo. Esses números ficam iguais com a troca no classificador. (`app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/management/commands/aplicar_09_corte_b.py:204–205`, `app/ponto/management/commands/aplicar_09_he_intra.py:43–48`, `app/ponto/management/commands/aplicar_09_he_intra.py:125–128`, `app/ponto/management/commands/recalcular_fechamento.py:54–66`, `app/ponto/management/commands/recalcular_fechamento.py:153–166`, `app/ponto/management/commands/diff_col900.py:38–45`, `app/ponto/management/commands/diff_passivo_s84.py:42–50`, `app/ponto/management/commands/diff_janela_he_total.py:87–115`, `bin/snapshot_relavratura_10_2026.py:22–31`, `bin/snapshot_o263_comp10.py:38–58`, `bin/diff_o118_col221.py:23–38`, `app/ponto/management/commands/e6_piso_autopsia.py:124`, `app/ponto/management/commands/mapa_divergencia.py:235–262`) |
| **Hash e Pauta DP** | O hash inclui a causa inteira e a coluna mensal. Uma alteração só no JSON pode mexer no hash e acionar a conferência de concorrência do comando de Pauta. O comparador numérico da Pauta usa `CAMPOS`, que deixa o JSON fora, e uma mudança só nele não cria aviso automático por `_publicar_movimento_exportado`. Essa comparação protege a escrita da Pauta. (`app/ponto/portas/regen_exportada.py:37–38`, `app/ponto/portas/regen_exportada.py:56–91`, `app/ponto/services/fechamento.py:613–624`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111–130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:185–190`) |
| **Testes** | Leitura direta do resultado em `test_causas`, `test_causas_sem_previsao`, fronteira do remap e razão das sobras. O teste do vínculo espiona a entrada da régua. Os testes do Retrato verificam a tabela de causas, o tipo gravado e a ausência de segunda chamada. Os de ranking conferem a contagem própria. Os de fechamento, export e recálculo exercitam a coluna mensal. São asserções e fixtures, sem efeito financeiro em execução de produção. (`app/folha/tests/test_causas.py:22–85`, `app/folha/tests/test_causas_sem_previsao.py:38–69`, `app/escala/tests/test_fronteira_remap.py:45–78`, `app/ponto/tests/test_razao_sobra_leitores.py:330–338`, `app/ponto/tests/test_semselo5_causa_espelho_pelo_vinculo_da_janela.py:42–66`, `app/folha/tests/test_retrato_folha_quadros.py:292–311`, `app/folha/tests/test_retrato_folha_quadros.py:1343–1373`, `app/folha/tests/test_retrato_folha_tela2.py:580–584`, `app/escala/tests/test_furos_diarios.py:87`, `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:178–210`, `app/folha/tests/test_porta_do_export.py:540`, `app/ponto/tests/test_o208_contador_do_recalculo.py:32`) |

**Escritores.** `classificar_causa` monta as chaves do JSON. `recalcular_fechamento_mes` atribui a causa, atribui `None` se o classificador falhar e persiste pelo `save()` de aberto ou pelo `update()` dos demais. A mesma porta deriva a coluna mensal de `_dt_trab` e usa `None` quando a grade fica sem resposta. O modo em memória entrega o objeto inteiro ou o recorte de `CAMPOS`. `restaurar_fechamento` aceita esses campos por nome e repõe valores conhecidos. Os scripts históricos de restore também escrevem a coluna via `CAMPOS`. O lavrador escreve `RetratoFolha.linhas`, e `apurar` escreve a base `FuroDiario` do ranking. O `dias_previstos` do propositor é `len(prev)` da proposta de escala e viaja no seu payload, com fonte própria. (`app/folha/causas.py:28–46`, `app/ponto/services/fechamento.py:1292–1345`, `app/ponto/services/fechamento.py:1357–1415`, `app/ponto/services/fechamento.py:1664–1704`, `app/ponto/services/fechamento.py:2097–2112`, `bin/restore_relavratura_10_2026.py:34–80`, `bin/restore_o263_comp10.py:27–50`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/escala/services/furos_diarios.py:53–57`, `app/escala/services/propositor.py:558–589`, `app/api/views_mensageria.py:2036`)

## 3. O que muda nos ramos que leem `prev`

| Ramo | Com a inclusão isolada | Resposta pela lei |
|---|---|---|
| `_preve` | Só uma parcial com minutos lavrados ou células já tira a janela de `sem_escala` ou `sem_previsao_escala` e permite consultar a régua. | Correto para a pergunta sobre previsão. A parcial conserva a previsão do dia. O carimbo sozinho, sem minutos ou células, continua insuficiente para `_preve`. (`app/folha/causas.py:47–70`, `app/chamados/juizes.py:494–504`, `app/docs/LEIS.md:97`) |
| `realizado_zero` | Os minutos previstos da parcial passam a abrir o ramo. Com uma ponta dispensada e outra pendente, `n_furo=0` e realizado zero já bastam para escrever “células ok”. | O zero de realizado tem sentido próprio. A pendência da ata continua indeterminada e a dispensa continua sem batida. A evidência atual e a pílula `nao_bate` exigem resposta no item 10.1. (`app/folha/causas.py:79–90`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`, `app/folha/retrato_folha.py:283–285`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:131`) |
| `adesao_zero` | Uma ou mais parciais furadas podem completar `n_furo == n_prev`, mesmo com batida casada e sem órfãs. Uma parcial sem furo também pode quebrar a igualdade antiga. | A igualdade mede dias com algum marco apagado. Ela é insuficiente para afirmar “nenhuma batida” ou escolher `nao_bate`. Item 10.2. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–95`, `app/folha/retrato_folha.py:283–287`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:122`) |
| `sem_ancora` | A parcial pode passar a contar na evidência e levar a `escala_fase_nao_declarada`, se alcançar o ramo depois da régua e de `adesao_zero`. | Correto ler a fase já declarada na ata. A entrada nova expõe a precedência de `adesao_zero` no caso anterior. (`app/folha/causas.py:66–70`, `app/folha/causas.py:92–99`, `app/ponto/services/cartorio.py:763–779`, `app/escala/services/leitor_celula.py:546–553`, `app/docs/LEIS.md:73`, `app/docs/LEIS.md:97`) |
| `dias_trocados` e residual `falta_real` | O furo da parcial pode abrir `dias_trocados` com órfã na folga e aumentar o número na evidência. Sem órfã na folga, pode abrir `falta_real`. | A ata sustenta a existência dos fatos em cada dia. Um marco apagado com batida no mesmo dia não prova “previsto sem batida”, troca de dias ou falta do dia. O Retrato traduz as palavras para `folga` e `falta`. Item 10.2. (`app/folha/causas.py:100–108`, `app/folha/retrato_folha.py:278–287`, `app/docs/LEIS.md:122`) |

## 4. `missing` nas duas grades

- **Montador.** Na parcial aprovada com período, a posição antes `missing` cujo marco previsto cai dentro do período vira `missing=False`, `hora=None`, `status=None`, `dispensada=<tipo>`. Fora do período, a posição sem batida continua `missing=True` na grade viva. A integral limpa as posições. `sem_periodo` conserva as posições e segue como cadastro. O teto pertence à lavra. (`app/escala/utils.py:1290–1313`, `app/escala/utils.py:1341–1384`, `app/ponto/services/cartorio.py:1596–1608`, `app/docs/CORTES.md:478`)
- **Ata e leitor.** O cartório grava a dispensada com `acesa=True`, sem `luz`, e leva `dispensada`. Uma cobrada vencida e apagada tem `acesa=False` e volta como `missing=True`. Uma cobrada pendente tem `acesa=None` e volta como `missing=False`, sem hora, com `acesa_lavrada=None`. A ata agregada conserva `n_missing`, mas perde a identidade do marco. (`app/ponto/services/cartorio.py:626–627`, `app/ponto/services/cartorio.py:713–759`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:170–233`)
- **Dado suficiente.** `ausencia_parcial_cobra_o_resto` basta para reconhecer o **dia** carimbado. `_miss` basta para contar dias com ao menos um `missing` na projeção lavrada. A afirmação de que houve batida, de que todas as células estão resolvidas ou de que o período está cadastrado exige ler os respectivos sinais já publicados. A ata sem carimbo fica fora da ampliação. O leitor transporta o carimbo da ata e não consulta a ausência atual para completar o passado. (`app/chamados/juizes.py:494–504`, `app/folha/causas.py:23–25`, `app/escala/services/leitor_celula.py:173–233`, `app/escala/services/leitor_celula.py:558–579`)

## 5. Leis herdadas

- **L-002, L-061 e L-099.** Ler a mesma autoridade e a lâmpada lavrada. Corrigir a divergência do leitor. Cadastro e batida têm tratamento pelo seu dono. (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`)
- **L-006, L-088, L-089 e L-103.** O período é cadastro. Furo é marco em aberto. Falta exige dia previsto sem trabalho e sem justificativa. Ausência com efeito só alcança dia de trabalho. Zero de realizado sem par é zero declarado. Os cortes **COBERTURA-PARCIAL-PERIODO**, **COBERTURA-ABONO-DO-PERIODO** e **PARCIAL-BORDA-V2-2511** fixam a ida a cadastro sem horas, a virada pelo dia de início e a borda inclusiva do marco previsto. (`app/docs/LEIS.md:64`, `app/docs/LEIS.md:122–123`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:478`, `app/docs/CORTES.md:489`, `app/docs/CORTES.md:664`)
- **L-070, L-110, L-121 e L-124.** Caso que morde, resposta primeiro pela regra, reconstrução da competência aberta pela porta quando couber e horizonte para frente com passado em foto até fato novo. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** tratam de um precedente delimitado de causa/hash e vínculo de referência. (`app/docs/LEIS.md:99`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144–147`, `app/docs/CORTES.md:468`, `app/docs/CORTES.md:471`, `app/docs/CORTES.md:521`)
- **L-092 e L-113 com DINHEIRO 2.** A distinção vigente é a guarda da competência, detalhada no item 8. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160–161`)

## 6. Contrato de entrada e escala

Uma janela inclusiva de **um colaborador por competência**, pelo corte de sua empresa. O insumo é `grade_do_fechamento` → `grade_da_celula` → `CelulaDia.ata`. A régua é a `regua_classe` do vínculo de referência da janela. A unidade do resultado é **dia do turno**. Várias pontas apagadas somam um dia furado. Para a ampliação, entram `trabalho` e parcial reconhecida pelo predicado existente. Isentos saem antes da conta. `fora_envelope` e `fora_vinculo` ficam fora de `uteis`. Integral, folga, falta aprovada e `sem_celula` ficam fora de `prev`. A porta trata uma janela toda sem célula dentro do vínculo como sem resposta. (`app/folha/export.py:329–338`, `app/escala/services/leitor_celula.py:487–526`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1289–1296`, `app/ponto/services/fechamento.py:1323–1345`, `app/folha/causas.py:10`, `app/folha/causas.py:23–46`, `app/chamados/juizes.py:494–504`)

A escala observada é empresas **2, 3 e 4**, competências **10–12/2026**, parciais carimbadas, fora os isentos. A empresa 3 e dezembro da empresa 4 tiveram universo vazio no recorte de causa. As faixas de pessoas são limites a partir dos subtotais mensais por empresa. A união exata, as atas sem carimbo, a distribuição das trocas por ramo e o dinheiro entregue estão **[nao verificado]**. Houve **zero** cruzamentos com TXT vigente nos dias publicados e o recorte de emissão sem data veio vazio. (`x_medida.txt:17–39`, `app/folha/export.py:668–706`)

## 7. Matriz RED

Montar a grade a partir da **ata real**, usando um cenário de escala, batidas e ausência como o teste de marco dentro/fora do período. Para o teto, passar pela lavra e pelo leitor. A população nominal da sonda foi agregada, então os cenários abaixo são reproduções de regra. Execução dos REDs e dos mutantes **[nao verificado]**. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:124–204`, `app/ponto/services/cartorio.py:1596–1608`, `app/escala/services/leitor_celula.py:541–565`, `x_medida.txt:17–39`)

| RED | Entrada → resposta da regra | Mutante que cai |
|---|---|---|
| 1 | Normal completo + parcial aprovada com uma ponta dentro do período e outra vencida e apagada, sem veredito de escala → **2 previstos, 1 furo**, com a ponta descoberta identificada. O anexo propõe `falta_real`, que é a queda atual após incluir o dia. A palavra de apresentação depende de 10.2. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:176–194`, `app/folha/causas.py:39–46`, `app/folha/causas.py:92–108`) | Restaurar filtro só por `trabalho`; excluir a parcial inteira ao ver uma dispensada. |
| 2 | Mesmo normal + ausência integral → **1 previsto, 0 furos**. Repetir com parcial isento → **0/0**, `sem_furo`. (`app/folha/causas.py:35–43`, `app/escala/utils.py:1380–1382`) | Admitir qualquer `ausencia`; passar pelo filtro antes de respeitar a isenção. |
| 3 | Parcial com entrada dispensada e saída sem luz, antes do teto e no instante inclusivo de vencimento → **1/0** antes, **1/1** no teto. Antes, pendência fica indeterminada e dispensa fica sem hora. A palavra de zero fica em 10.1. (`app/ponto/services/cartorio.py:925–955`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`) | Contar `hora=None` como furo, ou tratar `acesa=None` como apagada. |
| 4 | Uma parcial com previsão lavrada, uma batida casada e outra ponta cobrada apagada, sem órfãs → **1/1**; existe batida e existe furo. Repetir com classe `FASE_INVERTIDA` → **1/1**, `escala_fase_deslocada`. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/folha/causas.py:92–95`, `app/docs/LEIS.md:122`) | Conservar a afirmação “nenhuma batida” pela igualdade dos dias; deixar `_preve` fora da ampliação; deslocar a precedência da régua. |
| 5 | Normal completo + parcial furada com `sem_ancora` lavrado → **2/1**, `escala_fase_nao_declarada`. Repetir sem `sem_ancora`, com órfã de folga e batida casada 

[truncado em 20000 de 27770 caracteres]

_3136 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
