# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 12:06** · publicado em **12/12/2026 12:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 12:06 · sessao 8416797086b8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar a suite, depois opus verificador | onde: app/ponto/portas/celula.py:1341

Corrigi os itens 1, 2, 3 e 4a na cópia. O recorte em memória passou com **179 testes**. Os quatro mutantes abaixo passaram em `git apply --check` e, executados em memória um por vez, falharam nas asserções indicadas. ORM, suite inteira e C8 **[nao verificado]**. O recorte ORM exige Django, e o import de `django.contrib` falhou neste ambiente. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:306` · `app/ponto/tests/test_os6_turno_aberto_saida.py:712` · `app/chamados/tests/test_os6_relogio_memoria.py:662` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:544` · `app/ponto/tests/test_lastro_rele_o_chamado.py:17`

### 1. A lavra comum publica a foto

`emitir_evento_celula` grava `publicacao` no JSON e usa o valor para carregar as opções da frota. A reescrita de folga já passava `True`. Agora `salvar_e_emitir` também passa `True` fora da frota e da unidade. Na fila, `_vinculo_da_lavra` exige um booleano e `_publicacoes_da_foto` usa `True` para encontrar a publicação ainda sem baixa, inclusive no teto. O C20 voltou a exigir `True`, e o selo de origem esgotada passou a usar uma lavra comum. `app/ponto/portas/celula.py:1172` · `app/ponto/portas/celula.py:1318` · `app/ponto/portas/celula.py:1341` · `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1820` · `app/chamados/reconciliador.py:1920` · `app/chamados/tests/test_c20_juiz3_outbox.py:301` · `app/ponto/tests/test_folha_online_defasagem.py:189`

**RED.** O mutante volta a gravar `False` para a lavra comum. O selo em memória falha no argumento de emissão. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:306`

Labels de `manage.py test`:

```text
ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk
ponto.tests.test_cadastro_futuro_c5.C5Test.test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha
chamados.tests.test_c20_juiz3_outbox.ConsumidorJulgaAPremissa.test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo
ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest.test_RED_publicacao_esgotada_mantem_a_mesma_foto_pendente_com_diagnostico
```

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1338,7 +1338,7 @@ def salvar_e_emitir(cel, campos, *, lavrados=None, recalculo_no_outbox=False):
             em_unidade = frota is None and unidade_da_lavra(cel.colaborador_id, using) is not None
             # Um save parcial pode deixar na instância campos de uma foto anterior.
             gravada = type(cel).objects.using(using).get(pk=cel.pk)
-            origem = emitir_evento_celula(gravada, publicacao=True)
+            origem = emitir_evento_celula(gravada, publicacao=frota is not None or em_unidade)
         if entrega_mensal:
             if frota is not None:
                 frota.dias.add(cel.data)
```

### 2. A trilha exige veto na porta do carimbo

A recusa de admissão encerra o processamento daquela pergunta. Para a pergunta admitida, o veto consultado por `carimbar` alimenta o coletor, e o consumidor grava `pergunta_retida_competencia_entregue`. Ajustei o controle positivo para admitir setembro e manter a prova de retenção e de rollback quando o `INSERT` da trilha falha. `app/chamados/reconciliador.py:847` · `app/chamados/models.py:3750` · `app/chamados/services/fio.py:1825` · `app/chamados/reconciliador.py:2100` · `app/ponto/tests/test_os6_turno_aberto_saida.py:141` · `app/ponto/tests/test_os6_turno_aberto_saida.py:665`

**RED.** O mutante consulta o veto depois da recusa de admissão. A pergunta 23 ganha uma trilha no cenário que exige lista vazia. `app/ponto/tests/test_os6_turno_aberto_saida.py:712`

```text
ponto.tests.test_os6_turno_aberto_saida.SaidaDepoisDaVarreduraTest
chamados.tests.test_e4c_b2b_f0_espinha.SeloEspinhaDesligadaTest.test_censo
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -846,6 +846,11 @@ def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False
                                                      estrito=estrito, **corte):
                 origens = _origens_da_celula(p.celula)
                 if not _origens_admitidas(frescas[0].disputa.colaborador, origens):
+                    if origens is None and estrito:
+                        # Fora da unidade não há carimbo. A retenção do fato ainda precisa chegar ao coletor.
+                        from chamados.services.fio import reter_se_vetada
+
+                        reter_se_vetada(p)
                     continue
                 try:
                     with transaction.atomic(), _efeito_da_lavra(p.disputa.colaborador, origens):
```

### 3. A releitura usa `eventos_pendentes`

Sob a trava, a fila usa o seletor comum no mesmo alias e acrescenta `colaborador_id` e `criado_em__lte=agora`. **RED.** O mutante repõe os predicados locais. O evento da mesma célula que o seletor excluiu recebe baixa. `app/chamados/reconciliador.py:1585` · `app/chamados/reconciliador.py:1792` · `app/chamados/tests/test_os6_relogio_memoria.py:662`

```text
chamados.tests.test_os6_relogio_memoria.OutboxRelogioTest.test_RED_evento_chegado_na_primeira_consulta_entra_no_lote_com_seu_instante
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1775,7 +1780,7 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
     from chamados.models import PerguntaDisputa
     from chamados.services.fabrica_da_celula import perguntar_por_eventos
     from colaboradores.models import Colaborador
-    from escala.models import CelulaDia
+    from escala.models import CelulaDia, EventoCelula
     from ponto.portas.celula import identidade_da_conexao, identidade_da_lavra
     from ponto.services.ponta_pequena import decidir_eventos
 
@@ -1791,7 +1796,10 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
                 using = banco[0]
                 if using == DEFAULT_DB_ALIAS:
                     PerguntaDisputa.trava_na_ordem(colab_id)
-                pendentes = eventos_pendentes(using=using).filter(colaborador_id=colab_id, criado_em__lte=agora)
+                pendentes = EventoCelula.objects.using(using).filter(
+                    colaborador_id=colab_id, criado_em__lte=agora,
+                    processado_em__isnull=True, tentativas__lt=MAX_TENTATIVAS_EVENTO,
+                )
                 fila = pendentes.filter(celula_id__in={e.celula_id for e in selecionados})
                 # O financeiro preserva a ordem de travas do mensal. A unidade de chamados só trava eventos prontos.
                 prontos = [e.pk for e in fila.exclude(pk__in=lidos - selecionados_ids)
```

### 4a. O lastro admite a célula antes de interpretar a ata

Na c82, `marcos_acesos` interpretava a ata antes da admissão. Uma lâmpada malformada de A podia entrar em `falhas` e reverter o savepoint da unidade de B. Agora o lastro consulta a admissão antes de chamar `marcos_acesos`. Se a ata de uma célula admitida falhar, a exceção continua registrada em `falhas`, e o consumidor reverte a unidade antes da baixa. `app/ponto/services/lastro.py:90` · `app/ponto/services/lastro.py:433` · `app/ponto/services/lastro.py:454` · `app/chamados/reconciliador.py:1789` · `app/chamados/reconciliador.py:1858`

**RED.** O mutante volta a interpretar a ata antes da admissão. A lâmpada `None` da célula fora da unidade põe um `AttributeError` na lista que deveria ficar vazia. `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:540`

```text
ponto.tests.test_folha_online_defasagem_c27_fila.TestAdmissaoDoLastroC79.test_RED_lastro_fecha_so_pela_foto_admitida
```

```diff
diff --git a/app/ponto/services/lastro.py b/app/ponto/services/lastro.py
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -431,10 +431,10 @@ def fechar_pelo_marco_colab(colab, falhas=None, *, agora=None, efeito_da_celula=
             if d is None:
                 continue
             cel = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=d).first()
-            if cel is None:
+            if cel is None or marcos_acesos(ch, cel) is not True:
                 continue
             efeito = efeito_da_celula(cel)
-            if efeito is None or marcos_acesos(ch, cel) is not True:
+            if efeito is None:
                 continue
             with efeito:
                 csf = pode_executar_csf(ch, cel, agora=agora, janelas_regen=janelas, quando_aplicavel=True)
```

### 4b. A falha ao gravar o diagnóstico já tem isolamento

Com `DatabaseError` e a mesma conexão e schema, **A fica pendente com a tentativa e o erro anteriores**. O savepoint reverte os diagnósticos daquele bloco, a exceção é registrada e o placar soma uma falha. **B, se já baixou, conserva a baixa**, e o dreno segue para o próximo colaborador dentro do prazo. Confirmei em memória com A falhando, B válido no mesmo lote e C de outro colaborador. Se B também aguardava diagnóstico nesse savepoint, sua atualização também reverte. Se a identidade mudar ou escapar uma exceção de outra classe, a rodada é interrompida. O trecho já implementa esse isolamento, por isso ficou sem alteração. `app/chamados/reconciliador.py:1754` · `app/chamados/reconciliador.py:1870` · `app/chamados/reconciliador.py:1886` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:110`

No ramo de **pedido financeiro**, o erro de escrita do diagnóstico sobe e reverte as baixas daquele bloco. Esse caminho já existia na c42, antes do trecho apontado no item 4b. `app/chamados/reconciliador.py:1748` · `69f2c2380:app/chamados/reconciliador.py:1640`

## 12/12 12:06 · sessao e95ff2e35f71 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: sincronizar o placar com o carimbo, validar a primeira medição da grade e corrigir a instrução de operação | onde: app/config/crons.py:803

## BLOQUEIO

1. **O placar das 08:35 pode ler antes do carimbo do fio morto.** Pelo JSON, o último cartório termina às 07:23:27 e `vigiar_fio_morto` termina às 08:33:33 se os elos rodarem imediatamente em série. A margem é de **87 s**. Se o último carimbo do cartório vier no limite permitido de 07:28:27, o mesmo cálculo põe o fim do vigia às **08:38:33**. Às 08:35, o placar já exige `hoje`, `censo` e `esperado` no arquivo. Sem o carimbo, emite `NAO_MEDIDO` para os dois contadores e sai com 2 em `--alarme`. `depende=` do placar só cita o auditor. Ocorrência no host [nao verificado]. `app/config/crons.py:803`, `app/config/crons.py:1856`, `app/config/crons_duracao.json:10`, `app/config/crons_duracao.json:44`, `app/config/crons_duracao.json:65`, `app/config/crons_duracao.json:120`, `app/config/orcamento_cron.py:40`, `app/chamados/management/commands/vigiar_fio_morto.py:268`, `app/core/management/commands/pipeline_placar.py:93`, `app/core/management/commands/pipeline_placar.py:137`, `app/core/management/commands/pipeline_placar.py:160`.
2. **A troca de grade cria uma janela em que o orçamento do comando novo pode cair para 30 s com uma única falha.** Depois da instalação, a sombra antiga das 04:11 fica fora do horário aceito. Se a única amostra no novo horário for, por exemplo, `dur=1, exit=1`, ela substitui os 11.986 s por 30 s. Sem amostra aceita, ficam os 11.986 s, mas `gerado_em` avança do mesmo jeito. A aceitação de falhas já existia. O que a troca cria é a eliminação do histórico antigo justamente quando muda o comando da sombra e começa a acumular amostras novas. O `check --medir` grava antes de renderizar e a renderização apenas confere se o horário derivado cabe. Primeira medição real [nao verificado]. `app/config/crons.py:386`, `app/config/crons.py:2476`, `app/config/crons_duracao.json:92`, `bin/cron_run.sh:11`, `bin/crons_duracao.py:49`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:113`, `bin/crons.sh:14`, `app/config/crons.py:284`.
3. **A instrução operacional ficou divergente da grade.** `INFRA.md` ainda manda conferir a sombra contra métricas às **03:20** e informa reload às **03:30**. Pelo orçamento atual a sombra termina às **03:32:46**, ou **03:35** com arredondamento e tolerância. A parede é o backup das **04:00**, métricas roda às **04:07** e o reload às **04:16**. Seguir o horário documentado dá um diagnóstico errado de que a sombra invade o próximo cron e direciona a conferência para a hora errada. `app/docs/INFRA.md:58`, `app/docs/INFRA.md:89`, `app/config/crons.py:241`, `app/config/crons.py:309`, `app/config/crons.py:360`, `app/config/crons.py:436`, `app/config/crons_duracao.json:92`.

## 1. Laudo da c16

**B1 [nao verificado], B2 [nao verificado], B3 [nao verificado], B4 [nao verificado].** O material recebido termina no meio do diff de `bin/encadeado.sh`. O texto do laudo e a entrega da c17 não aparecem no material recebido nem na cópia acessível. A cópia está no diretório do hash pedido, mas veio sem metadados Git que permitam confirmar o commit. Os blobs de `crons.py` e do JSON conferem com o diff fornecido. O brief liga B3 ao pouso com SELO-SO. Aprovação desse portão e instalação no host [nao verificado].

Na árvore, a janela fixa da sombra **cabe**, a passagem de hora do cartório **funciona** e a corrida da empresa 3 às 06:29 **é rejeitada** quando a empresa vem identificada e seu horário instalado é 07:10. As duas entradas que o brief diz existir só no host **estão declaradas** e têm teste de render exato. A igualdade com o crontab real e a origem da medição versionada [nao verificado]. `app/config/crons.py:241`, `app/config/crons.py:346`, `app/config/crons.py:672`, `app/config/crons.py:1614`, `app/config/crons.py:2463`, `app/chamados/tests/test_contract_crons.py:117`, `app/core/tests/test_contract_crons_duracao_horario.py:133`, `app/config/crons_duracao.json:128`.

## 2. Sobreposições e `depende=`

**Dia comum, domingo e segunda têm zero pares no juiz de horários fixos.** Com o JSON da cópia, o cartório das empresas 2, 3 e 4 termina respectivamente às **07:08:48, 07:21:18 e 07:23:27**. Nenhum consumidor fixo com `depende=` começa antes do fim orçado da dependência declarada, inclusive com os elos modelados em série e os cinco minutos de espera da raiz. O juiz compara segundos e aceita intervalos que apenas se encostam. O contrato de dependência arredonda os fins para minutos e a execução dos elos espera arquivos. `app/config/crons.py:644`, `app/config/crons.py:672`, `app/config/crons.py:791`, `app/config/crons_duracao.json:65`, `app/config/orcamento_cron.py:67`, `app/config/orcamento_cron.py:98`, `app/chamados/tests/test_contract_crons.py:259`, `app/chamados/tests/test_contract_crons.py:288`, `bin/encadeado.sh:88`.

Expandi também os disparos excluídos. A tabela conta pares de **disparos** com interseção de duração, incluindo empresas separadamente. Para os elos, usei a simulação em que o primeiro começa às 07:23:27 e cada elo começa no fim orçado do anterior. Ela mede concorrência possível, sem inferir duração real nem disputa de banco. `app/config/crons.py:309`, `app/config/crons.py:398`, `app/config/crons.py:782`, `app/config/crons.py:1967`, `app/config/orcamento_cron.py:17`, `app/config/orcamento_cron.py:70`.

| Pares | Dia comum | Domingo | Segunda |
|---|---:|---:|---:|
| Fixos × fixos | 0 | 0 | 0 |
| Fixo × minuto fixo com hora `*` | 37 | 38 | 38 |
| Fixo × minuto `*` ou `*/N` | 1.991 | 2.018 | 2.014 |
| Minuto fixo com hora `*` × minuto `*` ou `*/N` | 1.512 | 1.512 | 1.512 |
| Minuto `*` ou `*/N` × minuto `*` ou `*/N` | 33.816 | 33.816 | 33.816 |
| Elo × fixo | 57 | 58 | 60 |
| Elo × minuto fixo com hora `*` | 10 | 10 | 10 |
| Elo × minuto `*` ou `*/N` | 504 | 504 | 504 |

- **Hora `*` e minuto `*`/`*/N`.** Cada linha dispara pela própria expressão. Por exemplo, SLA coincide com o backup às 04:00 e `vigia_arvore.sh` com a medição às 04:05. `consumir_eventos_celula` e `acorda.py` entram a cada minuto, inclusive durante a sombra e o cartório. O outbox pula se outro consumidor detiver a exclusão, `vigia_arvore.sh` pula com a própria trava ocupada e `acorda.py` espera sua trava. Essas travas têm escopo próprio. A exclusão do juiz abrange toda essa classe de horários. `app/config/crons.py:309`, `app/config/crons.py:323`, `app/config/crons.py:347`, `app/config/crons.py:352`, `app/config/crons.py:430`, `app/config/crons.py:434`, `app/config/orcamento_cron.py:70`, `bin/vigia_arvore.sh:25`, `bin/acorda.py:218`, `app/chamados/management/commands/consumir_eventos_celula.py:17`.
- **Elos.** A corrente aguarda os três carimbos do cartório e cada elo aguarda seu gatilho. A trava e o carimbo próprio controlam repetição. Falta de carimbo no prazo dá exit 2. A corrente pode rodar junto dos crons de relógio. Na simulação, `apurar` cruza geofence/2 às 07:24, `disparar_perguntas` cruza geofence/3 e /4 às 07:25/26, `lavrar_he_pendente` ocupa **07:27:36–08:22:20** e atravessa o auditor, e o selo final ocupa **08:53:18–09:08:52** e cruza esmeril e pautas. Domingo acrescenta `vigiar_motor_autoridade` às 08:36. Segunda acrescenta `detectar_vinculo_divergente` às 07:36, `vigiar_familia_ausencia` às 08:42 e `vigiar_familia_escala` às 09:06. O ensaio da sombra ordena elos por minuto sintético e executa um comando por vez, portanto esse ensaio não mede a concorrência. `app/config/crons.py:529`, `app/config/crons.py:583`, `app/config/crons.py:644`, `app/config/crons.py:695`, `app/config/crons.py:791`, `app/config/crons.py:1645`, `app/config/crons.py:1928`, `app/config/crons.py:2074`, `app/config/crons_duracao.json:44`, `app/config/crons_duracao.json:88`, `bin/encadeado.sh:82`, `bin/sombra.sh:478`.

## 3. Entradas que mudam a medição

| Entrada ou condição | Resultado |
|---|---|
| `27 6 * * *` + 43 ou +55 | Render e medidor chegam a **07:10** e **07:22**. `50 23 * * *` +15 chega a 00:05. `50 23 * * 1` +15 é recusado no render. `50 6 * * 1` +1440 passa e preserva segunda, embora o deslocamento seja até terça. `50 * * * 1` +15 gera `5 * * * 1`, incluindo 00:05 de segunda e omitindo 00:05 de terça. `*/10` com passo não zero é devolvido intacto, embora `esperados()` desloque os minutos. `app/config/crons.py:1614`, `app/config/crons.py:1624`, `app/core/management/commands/pipeline_placar.py:40`. |
| Cartório às 06:29 com `emp='3'`, `emp='2'` ou `emp` ausente | Na grade nova, rejeita `3`, aceita `2`, aceita também legado sem empresa usando o slot de `2` e grava esse legado na chave global. Um disparo com `empresa='-'` também aceita qualquer empresa para o filtro. Variantes do mesmo nome e empresa, como os três modos do supra, compartilham slots e chave. `app/config/crons.py:649`, `app/config/crons.py:2457`, `app/config/orcamento_cron.py:11`, `bin/crons_duracao.py:93`. |
| `2026-12-12T10:10:00+00:00` para cartório/3 | É o mesmo instante que 07:10 em São Paulo e é descartado. `07:10+00:00` é aceito. O filtro recorta os caracteres de hora e minuto, ignora offset e calendário, aceita horário ilegível por exceção e libera hora `*`, minuto `*/N` e nome desconhecido. Assim também aceita uma corrida dominical às 07:36 do detector de segunda. `app/config/crons.py:647`, `app/config/crons.py:1618`, `app/config/crons.py:2468`, `app/config/settings/base.py:94`. |
| Linha instalada com outro runner, placar ausente, `crontab -l` falhando ou JSON anterior ilegível | Outro runner deixa um nome declarado sem slot aceito. Placar ausente ou falha de leitura do crontab aborta a medição. JSON anterior inválido perde a base para preservar chaves sem amostra. `dur=0` ou `dur=true` passa como inteiro e pode substituir a chave pelo piso de 30 s. A data é filtrada só pelo piso textual, inclusive, então em 12/12 entra 05/12 e não há limite superior para datas futuras. `bin/crons_duracao.py:42`, `bin/crons_duracao.py:48`, `bin/crons_duracao.py:74`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:97`, `bin/crons_duracao.py:113`. |

**Primeira medida após instalar.** A referência muda para o crontab novo imediatamente. Se o histórico for todo dos horários velhos, perdem-se as amostras fora dos slots novos de sombra, métricas, scores, reload e das empresas 3/4 do cartório. Cartório/2 mantém o slot 06:27. Os elos continuam contando por nome sem horário, e uma corrida antiga ainda entra se cair na janela do slot novo da própria empresa. Exemplo de borda, `reconciliar_grade` das 06:20 ainda cabe na janela de 06:19–06:21. Cada chave sem amostra preserva o valor anterior. A primeira amostra aceita recalcula aquela chave sem exigir tamanho mínimo de amostra. O JSON leva uma data única para valores de idades diferentes. Quais amostras efetivamente existiam e a comparação com `json_real.json` [nao verificado]. `app/config/crons.py:360`, `app/config/crons.py:386`, `app/config/crons.py:436`, `app/config/crons.py:504`, `app/config/crons.py:672`, `app/config/crons.py:2473`, `bin/crons_duracao.py:48`, `bin/crons_duracao.py:66`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:113`.

## 4. Escritores, leitores, unidades e fuso

| Campo | Caminho verificado |
|---|---|
| `sched`, `passo`, `por_empresa`, empresa, `args`, `cwd`, `log`, `estagio`, `depende` | `C`/`RAW` e `ENC` declaram. O render expande minutos e empresa, monta comando e caminho do log. O instalador envia o render ao crontab. O medidor lê os cinco campos de agenda, nome e empresa do crontab instalado. B6 lê o render em segundos do dia. O placar deriva `esperado`/`ultimo` em minutos e lê `estagio`/`depende`. O ensaio usa minutos para ordenar e rotular. `app/config/crons.py:29`, `app/config/crons.py:41`, `app/config/crons.py:107`, `app/config/crons.py:2004`, `app/config/crons.py:2011`, `app/config/crons.py:2044`, `app/config/orcamento_cron.py:67`, `app/core/management/commands/pipeline_placar.py:13`, `app/core/management/commands/pipeline_placar.py:40`, `bin/crons.sh:25`, `bin/crons_duracao.py:48`. |
| `nome`, `emp`, `ini`, `fim`, `dur`, `exit` | `cron_run.sh` escreve a identidade recebida no argv, ISO local com offset, duração inteira em segundos e código de saída. O medidor lê `nome`, `emp`, `ini`, `dur`. O placar lê também `exit`, distingue 2 de erro e calcula máximo em segundos. `crons_quebrados` interpreta o offset de `ini` e usa `exit`. Leitor funcional de `fim` nesses caminhos [nao verificado]. `bin/cron_run.sh:4`, `bin/cron_run.sh:13`, `bin/crons_duracao.py:89`, `app/core/management/commands/pipeline_placar.py:63`, `app/core/services/crons_quebrados.py:24`. |
| `dur_s`, `gerado_em`, `janela_dias`, `piso_s`, `folga`, `fonte` | O medidor grava. `dur_s` é p95 × 1,5 arredondado em segundos e com piso 30, por `nome` ou `nome:empresa`. A leitura usa a chave específica, depois o nome global, ou levanta ausência. `inicio_derivado` arredonda o orçamento global para minutos. Os metadados são gravados pelo medidor. Uso deles para validar frescor [nao verificado]. `bin/crons_duracao.py:28`, `bin/crons_duracao.py:95`, `bin/crons_duracao.py:113`, `app/config/crons.py:154`, `app/config/crons.py:284`, `app/config/orcamento_cron.py:11`. |
| `gatilho`, lista de empresas, `prazo_epoch`, carimbos de fim | `corrente()` entrega cinco campos. O orçamentador combina dia de Django, fuso padrão, disparo em hora local, passo em minutos e duração/folga em segundos. O command imprime `log<TAB>cmd gatilho empresas prazo_epoch args`. O shell compara com `date +%s` e procura `logs/fim/<nome>.<emp>.<dia>`. O runner grava esse arquivo em rc 0 ou 2. A comparação do prazo usa segundos Unix dos dois lados. O sufixo de dia do carimbo usa `date` do host nos dois lados. `app/config/crons.py:1967`, `app/config/orcamento_cron.py:32`, `app/core/management/commands/crons.py:45`, `bin/encadeado.sh:58`, `bin/encadeado.sh:71`, `bin/encadeado.sh:89`, `bin/cron_run.sh:22`. |
| `hoje`, `censo`, `esperado` de `fio_morto.json` | O vigia de frota grava data civil e contagens inteiras, além de `medido_em` ISO local. O placar exige a mesma data civil e compara contagens das chaves `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. O vigia usa `timezone.localdate()` e o command do placar usa `date.today()`/`datetime.now()` do processo. Igualdade do fuso efetivo do host, do cron e do processo do placar [nao verificado]. `app/chamados/management/commands/vigiar_fio_morto.py:182`, `app/chamados/management/commands/vigiar_fio_morto.py:277`, `app/core/management/commands/pipeline_placar.py:93`, `app/core/management/commands/pipeline_placar.py:149`, `app/config/settings/base.py:94`. |

## 5–7. Leitores antigos, comandos e dados que chegam mais tarde

- **03:20 e 03:24.** O endpoint de desvio ainda diz 03:20 e devolve o último snapshot de cada empresa. A ferramenta de saúde ainda comenta 03:20 e pode conservar a resposta anterior por 900 s. A nova lavra só começa às 04:07. Scores passa de 03:24 para 04:09 e grava `ScoreColaborador` por mês civil, com leitura pela tela e pelo gerador de alertas. Entre os disparos antigo e novo esses leitores podem mostrar a rodada anterior. Um leitor executável preso literalmente a 03:24 [nao verificado]. `app/api/views_mensageria.py:1177`, `mensageria/nucleo/ferramentas.py:227`, `mensageria/nucleo/ferramentas.py:253`, `app/inteligencia/metricas.py:47`, `app/inteligencia/management/commands/calcular_scores.py:104`, `app/inteligencia/views.py:138`, `app/inteligencia/management/commands/gerar_alertas.py:73`, `app/config/crons.py:436`.
- **03:30 e janela de deploy.** Gunicorn e scripts ainda trazem a hora antiga nos comentários. O selo do host procura só `deploy.sh --reload-agendado`, então dá verde com a linha das 03:30 ou das 04:16. O reload às 04:16 continua pulando `sombra.sh --conferir` e continua recusando migrations pendentes. As travas de raia e os moldes ainda aplicam a janela literal, inclusive 03:40–04:45 para estrutural/tela. Os moldes continuam aptos a avançar antes de 03:40 durante o novo ensaio. O deploy comum ainda exige o carimbo. `app/gunicorn.conf.py:33`, `bin/selo_reciclagem.sh:70`, `bin/deploy.sh:132`, `bin/deploy.sh:186`, `bin/trava.sh:26`, `bin/molde_fatia/cadeia.sh:87`, `bin/molde_autocura/cadeia.sh:84`, `bin/integrador.sh:18`.
- **06:29, 07:17 e outros horários movidos.** 06:29 aparece como histórico e caso de regressão do cartório. Um consumidor operacional com esse literal [nao verificado]. 07:17 consta no relato datado da tela de estrutura sobre `lavrar_vigencia_impossivel`, agora às 08:16. O espelho exibe a prova antiga e não a usa para agendar. A tela de flip ainda diz 07:25, mas consulta a fila na hora e pode mostrar automações pendentes até o novo `--apply` das 07:49. Os testes de feriado às 07:02, isenção às 07:05 e supra às 06:54 exercitam eventos ou o leitor da ata. Os horários antigos nesses testes estão em mensagens e docstrings. O placar de shell comenta esmeril às 08:30, mas chama o comando sob demanda e raspa a saída. `app/core/tests/test_contract_crons_duracao_horario.py:133`, `app/core/espelho_verdade.py:48`, `app/config/crons.py:545`, `app/templates/ponto/flip_fila.html:6`, `app/ponto/views.py:3564`, `app/config/crons.py:757`, `app/chamados/tests/test_varredura_feriado_evento.py:69`, `app/chamados/tests/test_varredura_isentos_evento.py:46`, `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:67`, `bin/placar_code.sh:388`.
- **Mudança de comando.** No diff da obra, `sombra.sh --refazer` ganha `--dump-agora` antes de `--bloco`. Passa a gravar `logs/sombra/dumps/{juliani,public}_agora.dump`, restaurar esses dumps na sombra e carimbar o dia da captura local. `--refazer` grava `SOMBRA_DIA`, `SOMBRA_DUMP`, `SOMBRA_STATUS` e os marcadores da restauração. `--bloco` grava resultados, contagens e status final. `--conferir` lê dia/status e verifica o banco de ensaio. No delta da c16, entram também os dois RAW envelopados. Eles passam a gravar placar, marcas de execução, carimbos e, em falha, podem abrir Pauta de TI. `acorda.py` ainda registra os lançamentos em `disparos.tsv`. O corpo de `acorda_code.sh` fica fora da cópia [nao verificado]. `app/config/crons.py:346`, `app/config/crons.py:386`, `bin/sombra.sh:82`, `bin/sombra.sh:327`, `bin/sombra.sh:427`, `bin/sombra.sh:524`, `bin/sombra.sh:542`, `bin/cron_run.sh:8`, `bin/cron_run.sh:22`, `bin/cron_run.sh:29`, `bin/acorda.py:215`.
- **Quem lê antes de o cartório acabar.** Às **07:00**, SLA lê chamados vivos e pode anexar ocorrência e mandar push antes da retratação da varredura. Às **07:10 e 07:20**, `vigia_de_hora` lê chamados e células e pode reavaliar os alvos elegíveis das empresas que ainda estão rodando. Às **07:15**, reconciliadores leem chamados/perguntas. A cada cinco minutos, `lavrar_perguntas_stale` lê perguntas ligadas a chamados vivos. O consumidor do outbox processa apenas os eventos já publicados. As telas sob demanda podem mostrar `FuroDiario` ou retrato anterior por mais tempo. `apurar`, `disparar_perguntas` e `reconciliar_perguntas_orfas` esperam a corrente. Entre os demais consumidores fixos, geofence às 07:24 tem só **33 s** após o fim orçado da última empresa e lê chamados sem esperar carimbo. `detectar_intervalo_ausente` às 07:30 lê a ata, o supra `--executar` às 07:31 lê a lavra para retratar, e ambos ficam depois do fim orçado. Quais registros, pushes ou telas efetivamente mudariam em produção [nao verificado]. `app/config/crons.py:403`, `app/config/crons.py:426`, `app/config/crons.py:529`, `app/config/crons.py:534`, `app/config/crons.py:649`, `app/config/crons.py:1645`, `app/chamados/management/commands/alertar_chamados_sla.py:30`, `app/ponto/services/vigia_de_hora.py:159`, `app/chamados/management/commands/lavrar_perguntas_stale.py:53`, `app/ponto/management/commands/reconciliar_fantasmas.py:154`, `app/ponto/management/commands/reconciliar_geofence.py:28`, `app/ponto/management/commands/detectar_intervalo_ausente.py:47`, `app/ponto/management/commands/supra_juiz.py:166`, `app/relatorios/views.py:1704`, `app/templates/folha/_retrato_lista.html:20`.



[truncado em 20000 de 23012 caracteres]

## 12/12 12:05 · sessao 5d244bbe74b2 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fazer o quadro sinalizar HPD malformado mesmo quando vazio ou falso | onde: app/escala/models.py:674

Os sete arquivos alterados conferem com os hashes de conteúdo do diff fornecido. A associação Git da árvore inteira ao commit `14a39f3051626a463344dbf7a2fa2e6fc4e8cbcd` está [nao verificado]. A sonda fornecida registra 155 testes verdes nessa candidata. O Django da cópia não importa `django.core`, então a execução Django local está [nao verificado]. `x_diff_base_c27.patch:1` · `x_red_c27.txt:1` · `app/manage.py:11`

### 1. Bloqueios da c26

| Ponto | Estado na c27 |
|---|---|
| Indenizável recusado no piso de 60 | **Fechado.** O mesmo juiz dispensa `True` no padrão e no HPD. Os testes de `save()` distinguem 59 de 60 minutos e o piso de 15 continua valendo com `True`. `app/escala/models.py:582` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` · `app/escala/tests/test_hpd_art71.py:42` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74` |
| SDF | **Fechado pelo corte da c27.** O pedido adia o ramo até SDF-CADASTRO. O quadro mantém a orientação de conferência manual. A publicação do corte de 11/12 às 09:12 em `CORTES.md` ou `PROMPTS.md` está [nao verificado]. `x_pedido_c27.md:3` · `app/escala/models.py:582` · `app/templates/escala/tipos_lista.html:35` |
| Hora absurda escapava do GET | **Fechado.** A captura converte `OverflowError` em `ValidationError` com a chave do dia. Há teste de `save()` e de GET. `app/escala/models.py:688` · `app/escala/tests/test_hpd_art71.py:62` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:238` |
| Cadastro com HPD ilegível sumia | **Parcial.** Os casos pedidos aparecem com código e motivo, uma vez cada, e a 157 sintética permanece. O quadro ainda omite os formatos descritos no bloqueio abaixo. `app/relatorios/pendencias.py:149` · `app/templates/escala/tipos_lista.html:41` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:249` |
| RED-CERTO e mutante de sábado/domingo | **Fechado no recorte fornecido.** O teste exige as duas ocorrências e a sonda registra M0–M4 mortos, além de três rodadas F4e verdes. A suíte inteira está [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:86` · `x_red_c27.txt:1` |

### 2. GET do Plano de Escalas

**BLOQUEIO 1.** O pedido manda mostrar cadastro com horário ilegível. O validador retorna antes de verificar se o HPD é um mapa. Com padrão 08–17 e pausa 12–13, um legado com `[]`, `false`, `0` ou `""` some do quadro e pode deixar o texto “Nenhuma escala vigente”. Confirmei a projeção em memória com as funções da cópia. O retorno antecipado já existia na base. A omissão no quadro novo deixa o pedido parcialmente cumprido. `x_pedido_c27.md:8` · `x_diff_base_c27.patch:1` · `app/escala/models.py:674` · `app/relatorios/pendencias.py:148` · `app/templates/escala/tipos_lista.html:64`

**FILA.**

- A listagem original ainda pode derrubar o GET inteiro. Um **filho** semanal com horários distintos e CSV `'0,7'` chama `nome_canonico` no `data-nome` e estoura em `_WD[7]`, mesmo fora da vigência do quadro. O CSV `'0,1,'` passa pelo formatador do Plano e ainda quebra o leitor diário usado pelos caminhos antigos de Pendências. `app/escala/views.py:89` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:393` · `app/escala/models.py:416` · `app/escala/models.py:454` · `app/escala/models.py:824` · `app/relatorios/views_pend.py:26`
- Ficam sem aviso um HPD longo com `hi/hf` e **ambas** as pontas da pausa ausentes e um padrão legado `fixo` com par incompleto. O juiz pula a comparação nesses casos. A chave `'00'` também pode aparecer como `Seg` no quadro enquanto o leitor diário procura `'0'` ou `0`. `x_diff_base_c27.patch:1` · `app/escala/models.py:224` · `app/escala/models.py:586` · `app/escala/models.py:602` · `app/relatorios/pendencias.py:135`
- Quando um HPD levanta `ValidationError`, a linha mostra o primeiro motivo. As ocorrências de outros dias e do padrão **do mesmo tipo** ficam de fora. Os demais tipos continuam no quadro, como exige o teste. `app/escala/models.py:602` · `app/relatorios/pendencias.py:135` · `app/relatorios/pendencias.py:149` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:249`

### 3. Art. 71 e edição do legado

A guarda mede o turno **bruto** pelos marcos em minutos, com virada à meia-noite. Aplica 60 acima de 360, 15 acima de 240 até 360 e zero até 240. Duração declarada zero entra na comparação. Marcos iguais dão zero, o segundo par fica fora da conta e as pausas ausentes descritas acima são puladas. O cadastro também aplica guardas de formato, janela e hierarquia. A equivalência com a CLT e a CCT aplicável está [nao verificado]. A árvore documenta tanto a questão bruto/líquido quanto a possibilidade de piso de 30 por CCT, que essa guarda não consulta. `app/escala/models.py:17` · `app/escala/models.py:347` · `app/escala/models.py:598` · `app/core/models.py:63` · `app/docs/RELATO.md:4318`

A dispensa **cadastral** está expressa nos avais e no pedido. A L-031 trata da indenização do tempo suprimido na apuração. O comentário do art. 59-A menciona 12x36 com acordo escrito ou norma coletiva. A c27 aceita o booleano em qualquer ciclo. Autoridade para essa dispensa geral em `LEIS.md` ou `CORTES.md` [nao verificado]. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `x_pedido_c27.md:6` · `app/docs/LEIS.md:79` · `app/escala/models.py:106` · `app/escala/models.py:584`

Na edição de um legado, `save()` deriva o modo e roda `full_clean()` antes de gravar. Se a violação declarada persistir com `False`, até uma edição de outro campo pode ser recusada com motivo, como na base. Com `True`, a c27 deixa passar pelo piso de 60, sujeito às demais guardas. O wizard preserva a flag existente. Um legado gravado como `fixo` sem par completo e duração zero pode sumir do quadro e, ao salvar, passar para `duracao` e ser recusado. `x_diff_base_c27.patch:1` · `app/escala/models.py:584` · `app/escala/models.py:607` · `app/escala/models.py:784` · `app/escala/views_wizard.py:18` · `app/escala/views_wizard.py:107`

### 4. Campos, unidades e relógio

| Dados | Escrita e leitura |
|---|---|
| `hora_inicio`, `hora_fim`, primeiro par de pausa e `horarios_por_dia` | Wizard e Admin passam pelo `save()`. Os escalares são horários civis. O HPD é JSON com dia `0..6` e horários convertidos em `time`. O juiz calcula minutos e os leitores de marcos e DNA também usam o cadastro. `app/escala/views_wizard.py:18` · `app/escala/services/cadastro_tipo.py:207` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:11` · `app/escala/models.py:214` · `app/escala/models.py:326` · `app/escala/models.py:598` · `app/ponto/management/commands/gerar_celulas.py:85` |
| `intervalo_duracao_min`, `intervalo_modo`, `intervalo_indenizavel` | Wizard grava minutos inteiros. `save()` deriva `fixo` ou `duracao`. O quadro lê o modo gravado e a duração em minutos. O Admin pode gravar o booleano, que nasce `False` e é lido pela guarda, pelo rótulo e pelo juiz de batida. `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:108` · `app/escala/models.py:573` · `app/escala/models.py:584` · `app/escala/models.py:610` · `app/escala/models.py:784` · `app/ponto/juiz_batida.py:425` |
| `tipo_escala_id`, `data_inicio`, `data_fim`, `ativa` | A porta de vínculo cria, reutiliza e encerra. A consulta lê a FK, as datas civis e a flag. Os limites são inclusivos. Inativo com término que cobre hoje entra, inativo sem fim fica fora. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/services/vinculo.py:841` · `app/escala/alimentacao.py:207` · `app/escala/alimentacao.py:227` · `app/escala/views.py:123` |
| Código, descrição, PK, editabilidade e acesso | Cadastro e ORM gravam a identidade do tipo. Gestão de usuários, setores e RBAC grava grupos, competência, ativação e permissões. Rota, view e template leem esses dados para dar acesso ao Plano, ao quadro DP e ao link de edição. As ocorrências em minutos e a mensagem são montadas em memória. `app/escala/services/cadastro_tipo.py:177` · `app/escala/models.py:755` · `app/core/views_usuarios.py:254` · `app/core/views_quadro.py:42` · `app/colaboradores/mixins.py:139` · `app/escala/views.py:83` · `app/escala/views.py:121` · `app/relatorios/pendencias.py:149` · `app/templates/escala/tipos_lista.html:41` |

A vigência do quadro usa uma leitura de `timezone.localdate()` no ramo DP. A configuração base usa `America/Sao_Paulo`. A consulta tem uma subconsulta de vínculos e retorna uma linha por tipo elegível, incluindo candidatos sobrepostos. O fuso ativo em produção está [nao verificado]. `app/escala/views.py:121` · `app/config/settings/base.py:94` · `app/escala/alimentacao.py:227`

### 5. Juiz e escopo

Há uma tabela de pisos e um gerador de violações. O cadastro usa a primeira mensagem e o quadro filtra `piso == 60`, traduz o dia e exibe o erro quando a leitura falha. A vigência reutiliza a porta canônica. O diff contém a guarda e o quadro com seus testes. Pauta, reacendimento, fecho local, fábrica, motor e migração ficam fora dos sete arquivos. A primeira linha no contrato da ABRANGÊNCIA e o registro do laço no RELATO estão [nao verificado]. `app/escala/models.py:6` · `app/escala/models.py:577` · `app/relatorios/pendencias.py:135` · `app/escala/views.py:123` · `x_diff_base_c27.patch:1` · `x_aval_1615.txt:1` · `x_laco_c25_r.md:3`

### 6. Folha e exportação

Com os mesmos dados, há **zero mudança direta** de valor ou competência. O motor segue pelo previsto, com bruto na falta de previsto e perfil quando configurado. O TXT segue por apuração em leitura, classificação, montagem e registro. Uma edição que agora passe pela dispensa pode mudar insumos de apuração pelo caminho já existente de regeneração do DNA e invalidação mensal, sujeito à guarda aplicável. O TXT anterior fica no histórico. Variação de rubrica, competência ou hash exportado em produção [nao verificado]. `x_diff_base_c27.patch:1` · `app/ponto/motor_calculo_v2.py:2058` · `app/folha/views.py:181` · `app/folha/views.py:237` · `app/folha/views.py:266` · `app/folha/models.py:174` · `app/escala/services/cadastro_tipo.py:309` · `app/ponto/portas/celula.py:115` · `app/ponto/portas/celula.py:332`

### 7. Mutantes e testes [nao verificado]

- **Sobrevive por inspeção dos testes do diff** restringir a dispensa de `True` ao padrão e aos dias úteis. O teste de `save()` com HPD indenizável usa segunda. Sábado e domingo são testados com `False`. Em memória, o mutante fez um sábado indenizável de 9 h com 59 min voltar ao quadro. A execução desse mutante em Django está [nao verificado]. `app/escala/models.py:584` · `app/escala/tests/test_hpd_art71.py:42` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:86`
- Também sobrevive por inspeção acrescentar `data_inicio__lt=hoje`. Todos os vínculos que os testes exigem ver começaram antes de `HOJE`. O GET usa cliente, rota, view e render reais. `bulk_create` só semeia o legado. O patch de `localdate()` fixa a vigência, mas devolve a mesma data a cada chamada e deixa uma segunda leitura passar. `app/escala/views.py:123` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:124` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:156`

## 12/12 12:01 · sessao 80c12407a7e9 · SELOS-GRAVAM-NA-RAIZ · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar o preparo da pista e as provas de A/B e D4 | onde: bin/tests/test_suite_pouso_na_pista.sh:34

## BLOQUEIO

| Nº | Item | Veredito |
|---|---|---|
| 1 | A/B — `cp` da pista | **Parcial.** Os nove `cp` tocados chamam `_preparo_falhou` com o nome da operação. O `cp` que monta a árvore no dublê ainda sai com `exit 1` sem diagnóstico do selo. Injetei `cp` com retorno 55 e sem stderr. Os nove deram vermelho nomeado. O do dublê saiu com `1` e sem mensagem. `bin/tests/test_suite_pouso_na_pista.sh:4` `bin/tests/test_suite_pouso_na_pista.sh:25` `bin/tests/test_suite_pouso_na_pista.sh:28` `bin/tests/test_suite_pouso_na_pista.sh:51` `bin/tests/test_suite_pouso_na_pista.sh:357` `bin/tests/test_suite_pouso_na_pista.sh:805` `bin/tests/test_suite_pouso_na_pista.sh:973` `bin/tests/test_suite_pouso_na_pista.sh:998` `bin/tests/test_suite_pouso_na_pista.sh:1012` |
| 2 | A/B — RED anterior à cura e mutantes | **Parcial.** As duas guardas de `git ls-files` estão **fechadas** no código. Forcei `128` em cada leitura separadamente e obtive `1` com o nome certo. O caso de um carimbo ausente por vez também está **fechado** no código. O selo retira e repõe 2, 3 e 4 separadamente e exige `rc=2`, alarme de um carimbo e nenhuma chamada. O anexo registra mutantes do censo. RED anterior à cura e execução dos mutantes A/B nos selos completos [nao verificado]. `bin/tests/test_selo_nao_nasce_vazio.sh:24` `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/tests/test_selo_nao_nasce_vazio.sh:43` `bin/tests/test_furo_encadeado_ao_cartorio.sh:105` `x_pedido_ab.md:5` `x_selo_e_mutantes.log:18` |
| 3 | D4 — prova do escopo interno | **Parcial.** A guarda atual exige uma classe diretamente no módulo. O caso usa `class Outra`, então continua verde sem essa guarda. O mutante `classe_interna` ficou sem falha D4 no log. `bin/esmeril_chamado_censo.py:106` `bin/tests/test_esmeril_chamado_censo.sh:152` `x_selo_e_mutantes.log:27` |
| 4 | D4 — prova de produto | **Aberto.** Os testes encontrados exercitam o C6 e conferem estado depois de uma recusa, mas deixam em aberto tanto escrita transitória no PK durante a janela quanto restauração quando a exceção nasce dentro dela. `app/chamados/tests/test_e4c_f5_opus_models.py:105` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:82` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:248` `app/chamados/models.py:235` |

**D4 fechado no censo.** O cadastro usa arquivo, classe, método, campo e atribuição normalizada pelo AST. Imprime linha e motivo. Zero ou duas ocorrências dão `rc=1`, inclusive com duas atribuições na mesma linha. Os dez casos em memória passaram, incluindo outro arquivo, outro método, outra classe, outro campo, terceira atribuição, `update(status_local=...)` e declaração morta com o método presente. O patch preserva as bases e o oráculo separado da L-111. `bin/esmeril_chamado_censo.py:74` `bin/esmeril_chamado_censo.py:129` `bin/esmeril_chamado_censo.py:246` `bin/esmeril_chamado_censo.py:271` `bin/tests/test_esmeril_chamado_censo.sh:37` `bin/tests/test_esmeril_chamado_censo.sh:143` `x_diff_c5.patch:1`

### O que some do censo

- Na cópia, somem da contagem de fora da porta `self.status_local = novo` e `self.status_local = _antes`. Elas passam a sair com linha e motivo na seção de atribuições em memória. Na mesma árvore, obtive **2 → 0** escritores ao ligar o cadastro e **2 → 2** órfãos L-111. `app/chamados/models.py:382` `app/chamados/models.py:397` `bin/esmeril_chamado_censo.py:224` `bin/esmeril_chamado_censo.py:246` `bin/esmeril_chamado_censo.py:271`
- Em memória, acrescentei `self.save(update_fields=["status_local"])` na janela e outro após restaurar. O censo ficou em **0 fora, duas isentas, `rc=0`**. O banco simulado registrou `resolvido` e depois `aberto`. `bulk_update`, `update(**{"status_local": novo})` e `persistir(self)` também deixaram a contagem em zero. Um `update(status_local=novo)` explícito contou um. Trocar o lado direito por `persistir_e_devolver(self, novo)` contou um e deu `rc=1` pela declaração morta. Também fiz `_antes = novo` sem tocar no par declarado. O censo aceitou e o corpo recortado saiu da exceção com `resolvido`. `app/chamados/models.py:382` `app/chamados/models.py:394` `app/chamados/models.py:398` `bin/esmeril_chamado_censo.py:60` `bin/esmeril_chamado_censo.py:129` `bin/esmeril_chamado_censo.py:246`
- **Caso que derruba `classe_interna`.** Dentro do método externo, plante `class ChamadoColaborador` com seu próprio `_vivas_entre` e `self.status_local = novo`. Mantive o par externo. No c5, a escrita interna ficou vermelha e o par externo seguiu isento. Na variante que remove a exigência de classe diretamente no módulo, a troca casou duas vezes, as duas linhas voltaram ao vermelho e o Python saiu com `1`. A definição exata do mutante do anexo [nao verificado]. `bin/esmeril_chamado_censo.py:106` `bin/esmeril_chamado_censo.py:230` `bin/esmeril_chamado_censo.py:246` `bin/tests/test_esmeril_chamado_censo.sh:152` `x_selo_e_mutantes.log:27`

### Mutantes que sobrevivem aos selos A/B

| Regra | Sobrevivente e caso que o derruba |
|---|---|
| Cobrar cada leitura do índice | Remover só a guarda da primeira leitura ou só a da segunda sobrevive com Git saudável. O plantio usa outro Git. Injetar erro só na leitura correspondente derrubou cada variante por falta do vermelho nomeado. `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/tests/test_selo_nao_nasce_vazio.sh:43` `bin/tests/test_selo_nao_nasce_vazio.sh:57` |
| Nomear falha de `cp` | Voltar a `cp ... || exit 1` sobrevive quando as cópias funcionam. Os mutantes existentes alteram o conteúdo copiado da suíte. Para derrubar a saída muda, o caso precisa forçar a falha do `cp` escolhido e cobrar o nome do preparo em stderr. Reproduzi a diferença no `cp` da candidata. `bin/tests/test_suite_pouso_na_pista.sh:1012` `bin/tests/test_suite_pouso_na_pista.sh:1018` |
| Um carimbo ausente, `rc=2`, alarme e nenhuma chamada | No trecho do gate executado em memória, ignorar individualmente 2, 3 ou 4 quebrou o caso correspondente. Forçar `rc=0`, calar o alarme ou chamar o dependente mantendo `rc=2` e alarme quebrou a respectiva asserção. Sobrevive uma variante que libera com um carimbo ausente **só quando `ENC_LOG` está preenchido**. O selo sempre o esvazia. A versão em memória com `ENC_LOG` preenchido chamou e saiu com `0`, sem alarme. `bin/tests/test_furo_encadeado_ao_cartorio.sh:84` `bin/tests/test_furo_encadeado_ao_cartorio.sh:95` `bin/tests/test_furo_encadeado_ao_cartorio.sh:109` `bin/encadeado.sh:64` `bin/encadeado.sh:84` |

### Quem escreve e quem lê

| Valor | Escritor → leitor |
|---|---|
| Contagem de estado e L-111 | O censo lê os `.py` de produção, classifica os sítios e imprime os totais. O shell redireciona a saída para `$T/agora` e `$T/agora.m`. `_n` e `_z` extraem os valores. `A/B` e `AZ/BZ` comparam candidata e base. `M/MZ` cobram o aumento do plantio. O caso D4 lê `stdout` em `StringIO` e confere total, sítios, motivos e `rc`. `bin/esmeril_comum.py:29` `bin/esmeril_chamado_censo.py:206` `bin/esmeril_chamado_censo.py:224` `bin/esmeril_chamado_censo.py:257` `bin/tests/test_esmeril_chamado_censo.sh:27` `bin/tests/test_esmeril_chamado_censo.sh:37` `bin/tests/test_esmeril_chamado_censo.sh:82` `bin/tests/test_esmeril_chamado_censo.sh:167` |
| Linha de base | O arquivo versionado fornece `0` escritores fora da porta e `0` órfãos sem dono. O selo lê ambos. A gravação que ele indica é manual, por redirecionamento da saída do censo. `bin/esmeril_chamado_censo_de_hoje.txt:2` `bin/esmeril_chamado_censo_de_hoje.txt:29` `bin/tests/test_esmeril_chamado_censo.sh:20` `bin/tests/test_esmeril_chamado_censo.sh:35` `bin/tests/test_esmeril_chamado_censo.sh:62` |
| Retornos | O censo Python sai com `1` por declaração inválida. O shell lê esse retorno, mostra a saída e falha. Nas comparações, no plantio e no bloco D4, o shell acumula seu próprio `rc` e o entrega à bateria. No selo de vazios, `git ls-files` fornece o retorno às duas guardas e a lista aos dois varredores. Na pista, `cp` fornece o retorno à guarda de preparo e a suíte copiada fornece `RC` às asserções dos casos. No furo, `encadeado.sh` emite `2` no teto e o selo lê `$?`. `bin/esmeril_chamado_censo.py:275` `bin/tests/test_esmeril_chamado_censo.sh:30` `bin/tests/test_esmeril_chamado_censo.sh:43` `bin/tests/test_esmeril_chamado_censo.sh:102` `bin/tests/test_esmeril_chamado_censo.sh:196` `bin/suite_impacto_host.sh:13` `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/tests/test_selo_nao_nasce_vazio.sh:43` `bin/tests/test_suite_pouso_na_pista.sh:357` `bin/tests/test_suite_pouso_na_pista.sh:808` `bin/encadeado.sh:92` `bin/tests/test_furo_encadeado_ao_cartorio.sh:114` |
| Carimbo por empresa, alarme e chamada | O render entrega `processar_cartorio` e a empresa ao `cron_run.sh`. O runner lê o `rc` do comando e grava `logs/fim/processar_cartorio.<empresa>.<dia>` em `0` ou `2`. O `encadeado.sh` lê a existência com `-f`, conta ausências e escreve o alarme. Na fixture, o selo escreve, retira e repõe os carimbos, lê o alarme e verifica o arquivo que o dublê preenche ao ser chamado. `app/config/crons.py:17` `app/config/crons.py:616` `app/config/crons.py:1936` `bin/cron_run.sh:5` `bin/cron_run.sh:11` `bin/cron_run.sh:22` `bin/encadeado.sh:84` `bin/tests/test_furo_encadeado_ao_cartorio.sh:44` `bin/tests/test_furo_encadeado_ao_cartorio.sh:105` |

### Provas anteriores, escrita na raiz e teste de app [nao verificado]

- O patch preserva as asserções anteriores dos quatro selos tocados. Pelo código, a candidata serve de fonte. A cópia do censo, o Git e o plantio do selo de vazios, os locks e logs do furo e as cópias da pista ficam nas respectivas pastas temporárias. Execução integral sob montagem somente leitura [nao verificado]. `x_diff_c5.patch:1` `bin/tests/test_esmeril_chamado_censo.sh:20` `bin/tests/test_esmeril_chamado_censo.sh:69` `bin/tests/test_selo_nao_nasce_vazio.sh:57` `bin/tests/test_furo_encadeado_ao_cartorio.sh:23` `bin/tests/test_furo_encadeado_ao_cartorio.sh:35` `bin/tests/test_suite_pouso_na_pista.sh:9` `bin/suite_impacto_host.sh:47`
- **Banco durante a janela.** `test_RED_357_ancoradas_e_vivas_entre` chama o caminho real e confere quais perguntas foram julgadas e quantos `SELECT`s de decisões ocorreram. A leitura do status no banco após a recusa também existe. Uma gravação temporária seguida de outra que devolva o valor passa por esses oráculos. Teste de app que acuse a escrita no PK **durante** a janela [nao verificado]. `app/chamados/tests/test_e4c_f5_opus_models.py:26` `app/chamados/tests/test_e4c_f5_opus_models.py:105` `app/chamados/tests/test_e4c_f5_opus_models.py:121` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:77` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:82`
- **Restauração sob exceção.** `test_i_RED_tripwire_no_nucleo` confere banco e instância após `ValueError`, mas esse `raise` ocorre depois que `_vivas_entre` retornou. Na sonda com o corpo real recortado e C6 dublado, o C6 viu `resolvido` e, ao lançar, a instância voltou a `aberto`. Teste de app que injete a exceção **dentro** da janela e confira a mesma instância [nao verificado]. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:248` `app/chamados/models.py:235` `app/chamados/models.py:382` `app/chamados/models.py:394`

## FILA

- Os dois órfãos esperados são `irma_da_validacao` e `pais_segurados_pela_conversa`. O censo Python da cópia retornou `0` com **0** escritores e **2** órfãos. O selo fica vermelho pela comparação L-111 de **0 → 2**, como no log. `app/chamados/services/validacao.py:210` `app/chamados/juizes.py:2830` `bin/esmeril_chamado_censo_de_hoje.txt:29` `bin/tests/test_esmeril_chamado_censo.sh:41` `x_selo_e_mutantes.log:1`
- A cegueira para `save`, `bulk_update` e dicionário expandido já existia no detector. A mudança deste diff é retirar da contagem as duas atribuições que antes acusavam a troca e a volta. O outro selo de app declara `_vivas_entre` como porta inteira, inclusive para formas de escrita que ele sabe reconhecer. `x_diff_c5.patch:1` `bin/esmeril_chamado_censo.py:60` `bin/esmeril_chamado_censo.py:129` `app/chamados/tests/test_selo_status_so_pelas_portas.py:36` `app/chamados/tests/test_selo_status_so_pelas_portas.py:262` `app/chamados/tests/test_selo_status_so_pelas_portas.py:312`

Rodei `bash -n` nos quatro selos, o censo em leitura, os dez casos D4 e sondas com código e dublês em memória. Os cinco blobs conferem com o patch fornecido. O vínculo com o commit inteiro, os selos completos, o banco real e o efeito em produção ficam [nao verificado]. `x_diff_c5.patch:1` `bin/tests/test_esmeril_chamado_censo.sh:101`

## 12/12 12:01 · sessao c290eb515221 · - · - · origem=Ronald (tmux)

**GET.** A c27 projeta uma linha de erro com código e motivo para HPD de formato inválido, chave fora de `0..6`, horário inválido ou absurdo, entrada/saída ausente ou só uma ponta da pausa. Os demais tipos continuam. No mesmo tipo, o primeiro erro substitui todas as ocorrências, inclusive a do padrão. O teste exige exatamente esse resultado. `app/escala/models.py:670` · `app/relatorios/pendencias.py:135` · `app/relatorios/pendencias.py:149` · `app/templates/escala/tipos_lista.html:41` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:238`

**FILA.** O Plano original ainda pode cair com filho semanal de horários distintos e CSV `'0,7'`. O atributo `data-nome` chama `nome_canonico()`, que indexa `_WD[7]`. A vírgula final em `'0,1,'` passa nesse formatador e quebra o leitor diário. A c27 prova que esse leitor fica fora do GET do quadro. `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:393` · `app/escala/models.py:416` · `app/escala/models.py:453` · `app/escala/models.py:824` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:183`

**Silêncios.** Um turno fixo padrão 08–17 com pausa 12–13 e HPD 08–17 sem nenhuma ponta da pausa não aparece. O leitor diário retorna a pausa ausente e o validador a pula. Também ficam silenciosos o `fixo` legado com par incompleto, HPD falsy fora do mapa e horas com componentes excedentes como `08:00:00:abc`. A chave `'00'` pode aparecer como `Seg` no quadro embora o leitor diário procure somente `'0'` ou `0`. Confirmei esses casos em memória, com funções extraídas e `ValidationError` dublada. `app/escala/models.py:214` · `app/escala/models.py:224` · `app/escala/models.py:335` · `app/escala/models.py:586` · `app/escala/models.py:602` · `app/escala/models.py:674` · `app/relatorios/pendencias.py:135`

**Relógio e mutantes.** A view usa uma leitura de `timezone.localdate()` para a vigência. Os limites SQL são inclusivos. Acrescentar `data_inicio__lt=hoje` sobrevive por inspeção aos testes do diff, pois todos os tipos que precisam aparecer têm início anterior a `HOJE`. Execução desse mutante [nao verificado]. O cliente Django chama a rota, view e render reais. A data é fixa e o patch não conta chamadas, portanto uma leitura adicional também passaria despercebida. O anexo registra 155 testes verdes, M0–M4 mortos e três rodadas de seis casos F4e verdes. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/config/settings/base.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:135` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:156` · `x_red_c27.txt:1`

Os sete blobs correspondem às pós-imagens fornecidas. O vínculo Git com o SHA e a execução local do Django ficam [nao verificado]. `x_diff_base_c27.patch:1`

## 12/12 12:01 · sessao 9baf8f683af9 · - · - · origem=Ronald (tmux)

**Escopo e relógio.** O quadro consulta a cobertura inclusiva no SQL com `q_vinculo_cobre_a_data`, agrega os tipos por PK e lê `timezone.localdate()` uma vez para a vigência. A configuração base usa `America/Sao_Paulo`. A cobertura inclui os candidatos sobrepostos e o vínculo inativo com data final que cobre o dia. A escolha da geradora permanece função própria por colaborador e dia. `app/escala/views.py:120` · `app/config/settings/base.py:94` · `app/escala/alimentacao.py:227` · `app/escala/alimentacao.py:240`

| Dados | Escritor e leitor |
|---|---|
| Entrada, saída, primeiro par e HPD | O wizard recebe horários e mapa JSON e `salvar_tipo` os atribui ao modelo. O Admin grava pelo mesmo `save()`. O juiz lê os horários locais, converte HPD em `datetime.time` e calcula a diferença em minutos, módulo 1.440. Os marcos do dia e o DNA também leem o cadastro. `app/escala/views_wizard.py:18` · `app/escala/services/cadastro_tipo.py:207` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:11` · `app/escala/models.py:214` · `app/escala/models.py:326` · `app/escala/models.py:598` · `app/ponto/management/commands/gerar_celulas.py:85` |
| Duração e modo | O wizard grava `intervalo_duracao_min` em minutos inteiros. O `save()` deriva `fixo` ou `duracao` antes de validar. O juiz lê a duração em minutos no ramo `duracao` e a listagem lê o modo persistido. `app/escala/services/cadastro_tipo.py:240` · `app/escala/models.py:610` · `app/escala/models.py:784` |
| Flag de indenização | Booleano com padrão `False`, editável pelo formulário do Admin e ausente do payload do wizard. A guarda de 60 lê a flag. O rótulo e o juiz de batida também a leem, e o motor atual não a usa para decidir a indenização. `app/escala/models.py:108` · `app/escala/models.py:573` · `app/escala/models.py:584` · `app/escala/admin.py:7` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/views_wizard.py:18` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| Identidade e apresentação | O cadastro escreve `descricao` e `editavel`, o `save()` gera código quando preciso, e a persistência atribui o PK. O quadro lê os quatro para a linha e o link condicionado à permissão. `app/escala/services/cadastro_tipo.py:177` · `app/escala/models.py:755` · `app/templates/escala/tipos_lista.html:41` · `app/templates/escala/tipos_lista.html:52` |
| Vínculo, datas e ativa | A porta de vínculo escreve a FK, as datas civis e a flag na criação, reutilização e encerramento. O filtro canônico lê as datas civis e a flag, e o `IN` lê a FK. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/services/vinculo.py:841` · `app/escala/models.py:868` · `app/escala/alimentacao.py:235` · `app/escala/views.py:123` |
| Perfil e RBAC | Usuários e setores gravam associação, competência e ativação. O signal cria e semeia o grupo e o quadro altera permissões. A guarda da rota lê `ver_escalas`, a view lê o perfil DP e o link lê `editar_escalas`. `app/core/views_usuarios.py:204` · `app/core/views_usuarios.py:254` · `app/core/views_usuarios.py:377` · `app/colaboradores/signals.py:24` · `app/core/views_quadro.py:42` · `app/colaboradores/mixins.py:126` · `app/colaboradores/mixins.py:322` · `app/escala/views.py:83` · `app/escala/views.py:121` · `app/templates/escala/tipos_lista.html:54` |

**Juiz.** Uma tabela de pisos, um iterador que calcula jornada e pausa, e dois consumidores. O cadastro levanta a primeira mensagem e o quadro filtra o piso de 60 e formata o dia, com uma linha de erro quando o iterador levanta `ValidationError`. O diff completo traz essas mudanças e os testes, sem mecanismo em pauta, fecho ou fábrica. `app/escala/models.py:6` · `app/escala/models.py:577` · `app/relatorios/pendencias.py:135` · `x_diff_base_c27.patch:1`

**Folha.** Mantidos os dados, o caminho de cálculo e emissão é o mesmo. `_intra_minima()` continua consultando o previsto, usando a duração bruta se faltar previsto e respeitando o perfil configurado. O export recalcula em leitura, classifica, monta as linhas e registra o TXT. Uma edição que agora passa pela dispensa pode alcançar a regeneração existente, que atualiza os insumos de apuração elegíveis e invalida a projeção mensal conforme a guarda. A porta existente pula as janelas lavradas de TXT ou holerite na regeneração usada pelo wizard. Valores de produção e hashes de TXT [nao verificado]. `app/ponto/motor_calculo_v2.py:2058` · `app/folha/views.py:181` · `app/folha/views.py:237` · `app/folha/views.py:266` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:334` · `app/ponto/portas/celula.py:115` · `app/ponto/portas/celula.py:332` · `app/ponto/management/commands/gerar_celulas.py:135`

**FILA adicional.** A listagem antiga usa `f.nome_canonico` direto no atributo do filho. Um semanal filho com horário inicial e final distintos e CSV `'0,7'` ainda alcança `_WD[7]` e derruba a renderização. O outro caminho, `rotulo_escala`, captura falhas de `nome_canonico_partes` e devolve o nome ou descrição. O validador já aceita `'00'` como segunda-feira enquanto o leitor diário busca `'0'` ou `0`. O `save()` também pode falhar antes do `full_clean()` com HPD não mapa e verdadeiro, ou `hii/hfi` verdadeiros sem `.strip()`, na derivação de modo preexistente. `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:393` · `app/escala/models.py:416` · `app/escala/models.py:453` · `app/core/templatetags/hasner_filters.py:79` · `app/escala/models.py:224` · `app/escala/models.py:679` · `app/escala/models.py:233` · `app/escala/models.py:784`

Sete blobs têm os hashes dos pós-imagem. A associação Git integral da cópia ao commit fica [nao verificado], e o resultado do Django é o que a sonda fornecida atribui à candidata. `x_diff_base_c27.patch:1` · `x_red_c27.txt:1` [nao verificado]

## 12/12 11:53 · sessao fc5253ba4db5 · LIMPEZA-2-ALARME-1212-0850 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir o selo ao veto no cron e manter as provas migradas | onde: bin/tests/test_fabricante_seco.sh:260

**DECIDIDO PELA LEI CLAUDE.md PARADA 3(c) e MENOS-E-MAIS — reduzir escopo | contestavel.** O LAÇO disparou com `2 → 2` e `bin/tests/test_fabricante_seco.sh` no `onde:` dos dois laudos. A regressão do cron segue bloqueando. A varredura de chamadas em `bin/` sai desta obra. O Code confere e registra a decisão no RELATO antes de abrir construtor. `x_ver_c5.md:1`, `x_ver_c6.md:1`, `CLAUDE.md:166`, `CLAUDE.md:203`, `CLAUDE.md:207`.

### 1. O que o corte manda provar

O literal de **LIMPEZA-2-ALARME-1212-0850** em `CORTES.md`, `PROMPTS.md` ou `BACKLOG.md` fica **[nao verificado]**. A lápide registra a retirada do script de sessão, do cron de 20 minutos, da medição e dos dois selos, com a migração dos casos de `alarme_sem_fatia.sh` para `test_fabricante_seco.sh`. O literal anterior que explica a prova migrada é “decide por string de log, ausencia de erro ou arquivo de estado em vez do FATO”, com “RED com o PAR que morde”. O46 identifica a reimpressão de status que zerava falsamente o contador. O selo atual traduz isso em três casos: reimpressão sem carimbo, `cadeia.done` com `rc=0` e com `rc=1`. `app/docs/LAPIDES.md:980`, `app/docs/LAPIDES.md:982`, `app/docs/PROMPTS.md:147`, `app/docs/BACKLOG.md:1496`, `bin/tests/test_fabricante_seco.sh:153`.

O LAÇO anterior também manteve a prova de que os alarmes ficam fora da agenda. Pediu chamada direta, via `sh`, por variável no cron e impressão inocente verde. O laudo c4 já descrevia a heurística de `bin/` como preexistente àquela volta. A origem exata dessa heurística e sua paridade com o selo apagado ficam **[nao verificado]**. O que os anexos demonstram é que as voltas passaram a cobrar cada vez mais formas de interpretar `bin/`. `x_laco_c4.md:14`, `x_laco_c4.md:37`, `x_ver_c5.md:18`, `x_ver_c6.md:12`. [nao verificado]

### 2. O que fazer com os bloqueios da c6

- **`bin/`.** Reproduzi os três resultados. `sh -e ./alarme_sem_fatia.sh --push` escapa porque `-e` ocupa a posição do script. `CAMINHO=./alarme_sem_fatia.sh` dá RED porque o valor vira o nome do suposto comando. Ambos admitem correções locais. Já `n=$((1 << 2))` esconde até a chamada simples da linha seguinte, que o LAÇO queria reconhecer, porque `<<` abre um heredoc fictício. Distinguir os dois `<<` nesse exemplo é local. Garantir a distinção em shell arbitrário, com operadores, substituições, `bash -c` e heredocs, pede análise da gramática. O AST de Python abre outra frente de cobertura. MENOS-E-MAIS favorece retirar essa varredura inteira diante do escopo demonstrado. `x_ver_c6.md:12`, `x_laco_c4.md:37`, `bin/tests/test_fabricante_seco.sh:183`, `bin/tests/test_fabricante_seco.sh:203`, `bin/tests/test_fabricante_seco.sh:216`, `CLAUDE.md:166`.
- **Cron.** O `echo` com o nome do alarme virou RED nas duas fontes, e a fixture passou a exigir esse resultado. Isso contraria diretamente o contrato anterior. A atribuição sem uso e o nome usado só como rótulo ou log também viram RED. Para os formatos acordados, basta verificar a posição do executável na entrada agendada e, dentro de `cron_run.sh`, no argumento que o runner executa. A variável literal precisa ser resolvida quando usada nessa posição. `x_laco_c4.md:37`, `x_ver_c6.md:13`, `bin/tests/test_fabricante_seco.sh:260`, `bin/tests/test_fabricante_seco.sh:367`, `bin/cron_run.sh:4`, `bin/cron_run.sh:11`.

### 3. Censo da cópia e custo dos desenhos

Conteio pelos dois nomes-base, em linhas físicas. **Fora de `bin/tests/` são 6 linhas**. Cinco são de `alarme_sem_fatia`: os três exemplos de uso, o caminho do log e o comentário da régua. Uma é de `alarme_sessao_ociosa`: o `pop` que impede a volta da medição. Um veto textual que pule comentários acusa **2 textos inocentes reais**, o log e o `pop`. Incluindo comentários, acusa os 6. `bin/alarme_sem_fatia.sh:11`, `bin/alarme_sem_fatia.sh:12`, `bin/alarme_sem_fatia.sh:13`, `bin/alarme_sem_fatia.sh:107`, `bin/regua_tickets.sh:63`, `bin/crons_duracao.py:115`.

**Em `bin/tests/` são mais 11 linhas.** O selo traz a atribuição, a tabela de nomes, o laço e seis linhas de dados do cron. O selo de duração tem duas fixtures. Ao todo, são **17 linhas distintas em `bin/`**, 13 com o nome de fatia e 7 com o de sessão, com 3 linhas em comum. A execução legítima com `--estado` usa `$ALARME` e fica no teste. `bin/tests/test_fabricante_seco.sh:116`, `bin/tests/test_fabricante_seco.sh:139`, `bin/tests/test_fabricante_seco.sh:170`, `bin/tests/test_fabricante_seco.sh:333`, `bin/tests/test_fabricante_seco.sh:367`, `bin/tests/test_fabricante_seco.sh:368`, `bin/tests/test_fabricante_seco.sh:369`, `bin/tests/test_fabricante_seco.sh:370`, `bin/tests/test_fabricante_seco.sh:371`, `bin/tests/test_fabricante_seco.sh:375`, `bin/tests/test_medicao_de_cron_nao_expira.sh:89`, `bin/tests/test_medicao_de_cron_nao_expira.sh:94`.

**Em `app/config/crons.py` são zero ocorrências literais dos dois nomes.** Há o comentário histórico sobre a retirada da sessão. Renderizei em memória: **104 entradas ativas**, todas envelopadas por `cron_run.sh`, com zero menções aos dois nomes. A c6 também deu zero diagnósticos no `bin/` da cópia. Assim, as chamadas que escapam na tabela são contraprovas de execução, sem ocorrência atual demonstrada na árvore examinada. `app/config/crons.py:338`, `app/config/crons.py:1629`, `app/config/crons.py:2024`, `app/config/crons.py:2104`, `bin/tests/test_fabricante_seco.sh:244`.

| Desenho | Chamada que escaparia | Texto inocente que reprovaria hoje | Linhas físicas do selo |
|---|---|---|---:|
| **Manter c6 e continuar o reconhecedor** | Na c6, `sh -e ./alarme_sem_fatia.sh --push` em `bin/`. A c5 mais ampla deixou passar `env -i sh ./alarme_sem_fatia.sh` no cron. | **0 na c6** em `bin/` e no render atual. Na c5, o falso positivo demonstrado foi o corpo sintético de heredoc. Censo da c5 na árvore atual **[nao verificado]**. | **394** na c6. O laudo da c5 chega à linha 442, **pelo menos +48**. Custo de ampliar a c6 **[nao verificado]**. `bin/tests/test_fabricante_seco.sh:183`, `bin/tests/test_fabricante_seco.sh:394`, `x_ver_c5.md:15`, `x_ver_c5.md:18`, `x_ver_c5.md:19`. |
| **Veto textual em `bin/` e no cron**, pulando comentários e `bin/tests/` | `a=alarme_; b=sem_fatia.sh; "./$a$b"` executa com os valores reunidos, sem a sequência literal que o veto procura. | **2 em `bin/`**, o caminho do log e o `pop`. **0** no render atual. | **285 (−109)** no esboço em memória. `bin/alarme_sem_fatia.sh:107`, `bin/crons_duracao.py:115`, `bin/tests/test_fabricante_seco.sh:179`, `bin/tests/test_fabricante_seco.sh:260`. |
| **Apagar a varredura de `bin/` e manter veto textual no cron** | Uma chamada direta em `bin/` passa. No cron, o exemplo com o nome montado também passa. | **0 hoje**. Na fixture, `echo`, atribuição sem uso e nome só no log continuam dando RED. | **277 (−117)** no esboço em memória. `bin/tests/test_fabricante_seco.sh:244`, `bin/tests/test_fabricante_seco.sh:260`, `bin/tests/test_fabricante_seco.sh:369`. |
| **Veto de formas delimitadas, só no cron** | Uma chamada direta em `bin/` passa. No cron, `cd /copia && sh ./alarme_sem_fatia.sh` ou `bash -c './alarme_sem_fatia.sh'` passam no recorte ensaiado. | **0 hoje**. As impressões, a atribuição sem uso e o rótulo ou log isolado também ficaram verdes nas contraprovas. | **347 (−47)** no esboço em memória, com as fixtures. `bin/tests/test_fabricante_seco.sh:160`, `bin/tests/test_fabricante_seco.sh:329`, `app/config/crons.py:1629`, `bin/cron_run.sh:11`. |
| **Apagar todo o veto e ficar só com o diff de aceite** | Até a linha canônica de sessão passa pelo selo. O `check` aponta divergência entre agendas, mas passa se a mesma entrada reaparecer nas duas. | **0**. | **162 (−232)**, retirando o bloco do veto e suas fixtures. `bin/tests/test_fabricante_seco.sh:160`, `bin/tests/test_fabricante_seco.sh:391`, `bin/crons.sh:18`, `bin/crons.sh:21`. |

Os deltas usam as 394 linhas da c6 como base. Nos esboços, contei as linhas e verifiquei a sintaxe Bash em memória. No desenho escolhido, sondei **8 casos RED e 6 casos verdes em cada fonte**, além do render limpo. O selo integral, a identidade Git do hash, o crontab atual, o backup e o diff D1 ficam **[nao verificado]**. O próprio selo integral cria e apaga temporários. `bin/tests/test_fabricante_seco.sh:129`, `bin/tests/test_fabricante_seco.sh:329`, `bin/tests/test_fabricante_seco.sh:394`, `x_ver_c6.md:28`.

### 4. Impressão inocente no cron

**Segue verde.** As 104 entradas atuais sem menções mostram que o veto textual passaria nesta cópia. O formato do render dá a base para preservar o contrato: o runner recebe nome, empresa e comando, executa o comando e usa o nome na medição. O redirecionamento de log é outro campo. A lei viva decide pela redução, mas deixa a lista de formas aceitas como decisão técnica da PARADA 5. O `VERMELHO-DE-BASE` nomeia o selo apagado e exige falha idêntica, por isso sua exceção fica no registro histórico. Uma ordem literal para trocar o contrato de execução por proibição de qualquer menção fica **[nao verificado]**. `x_laco_c4.md:37`, `app/config/crons.py:1629`, `app/config/crons.py:2024`, `bin/cron_run.sh:4`, `bin/cron_run.sh:11`, `CLAUDE.md:209`, `app/docs/LEIS.md:138`, `app/docs/PROMPTS.md:3613`.

### 5. Contrato da próxima volta

1. **Entra** o veto das formas abaixo no `render()` e no `crontab -l`. **Sai** a varredura de `bin/` com AST, heredocs e fixtures próprias. O Code registra a redução no RELATO antes do despacho. `CLAUDE.md:203`, `bin/tests/test_fabricante_seco.sh:160`, `bin/tests/test_fabricante_seco.sh:333`.
2. **RED em cada fonte**, com agenda `*/5 * * * *`: `./alarme_sem_fatia.sh`, `sh ./alarme_sem_fatia.sh --push`, `sh -e ./alarme_sem_fatia.sh --push`, `env -i sh ./alarme_sem_fatia.sh`, `python3 ./alarme_sessao_ociosa.py`. `x_laco_c4.md:37`, `x_ver_c6.md:12`, `bin/tests/test_fabricante_seco.sh:367`.
3. **RED em cada fonte** para a linha canônica de 20 min da c6, para `X=/copia/bin/alarme_sem_fatia.sh; "$X"` agendado e para `X="/copia/bin/alarme_sem_fatia.sh"` seguido de `*/5 * * * * sh "$X"`. Neste último, só a linha 2 acusa. `x_laco_c4.md:37`, `bin/tests/test_fabricante_seco.sh:367`.
4. **Verde em cada fonte** para vazio/comentário, `X="/copia/bin/alarme_sem_fatia.sh"` sem uso, `*/5 * * * * X=./alarme_sem_fatia.sh`, `echo "./alarme_sem_fatia.sh"` direto ou no runner, e runner com comando `true`, rótulo `alarme_sessao_ociosa.py` e log `/x/alarme_sem_fatia.log`. `x_ver_c6.md:13`, `bin/tests/test_fabricante_seco.sh:369`, `bin/cron_run.sh:4`.
5. **Leitura** com render `rc=6` dá RED. Host `rc=7` dá AVISO no padrão e RED no exigido. Host legível com a linha canônica dá RED nos dois modos. `bin/tests/test_fabricante_seco.sh:275`, `bin/tests/test_fabricante_seco.sh:380`, `x_ver_c6.md:24`.
6. Preservar os três cenários de `--estado`, as duas origens isoladas de `dur_s` e as provas já migradas de PARADA. `bin/tests/test_fabricante_seco.sh:153`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88`, `bin/tests/test_parei_estaciona_so_a_obra.sh:243`, `x_laco_c4.md:37`.
7. **Fila de instrumento** para cobertura geral de chamadas, prova de fatia viva e contrato de stdout, ampliações de B3/disco e provas do RELATO. O279, ticket, nota do aval histórico e pendência do cron entram no marco, com a pendência condicionada a D1. `x_laco_c4.md:27`, `x_laco_c4.md:38`, `x_ver_c6.md:34`, `app/docs/LEIS.md:131`, `app/docs/LEIS.md:132`.
8. **Encerra o LAÇO** com verificador sem bloqueio no contrato reduzido, RED discriminante e bateria da candidata verde. O aceite do pouso exige leitura real do host em modo `1`, backup de reversão e diff D1 com uma única remoção, além da inteira, Ruff e comboio previstos. `CLAUDE.md:22`, `CLAUDE.md:203`, `x_laco_c4.md:45`, `x_laco_c4.md:46`, `bin/crons.sh:25`, `bin/volta_intermediaria.sh:24`, `bin/volta_intermediaria.sh:44`.

## 12/12 11:46 · sessao f8b82b101290 · LIMPEZA-2-ALARME-1212-0850 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o veto em bin/ e o falso positivo no cron antes de repetir o aceite do host | onde: bin/tests/test_fabricante_seco.sh:183–213,260–267

## Bloqueios da c5

- **Referências vigentes — curado na cópia.** A docstring do disjuntor agora aponta para os leitores reais do censo. O Stop e o handoff chamam `prova_parei_censo`. O `rc_sem_colher` chega ao mesmo reconhecedor por `censos_provados`. O279 e o ticket FABRICANTE-DESLIGADO ficam para o commit do pouso, conforme o LAÇO. `bin/disjuntor.py:62–64,2105–2109`, `bin/hook_stop_fila1.py:965–971,995–1003`, `bin/handoff_sessao.sh:138–147`, `bin/rc_sem_colher.py:805–808`, `x_laco_c4.md:27,33`, `app/docs/BACKLOG.md:1749`, `app/docs/TICKETS.md:611`.
- **Veto migrado — aberto em dois pontos.** A c6 passou a detectar a linha canônica de `alarme_sessao_ociosa.py` e o `env -i` nas duas fontes de cron. Em `bin/`, o heredoc literal citado na c5 passou a ser aceito. Restam as duas regressões abaixo. `x_ver_c5.md:15–18`, `bin/tests/test_fabricante_seco.sh:203–213,260–267,345–376`.

## BLOQUEIO

1. **Em `bin/`, uma chamada real passa e uma atribuição inocente reprova.** Em memória, `sh -e ./alarme_sem_fatia.sh --push` passou porque o seletor olha só o primeiro argumento do interpretador, `-e`. `CAMINHO=./alarme_sem_fatia.sh` reprovou porque o seletor tirou tudo até a última `/` e tomou o valor da atribuição como comando. Até a forma literal `sh ./alarme_sem_fatia.sh --push` passou quando precedida por `n=$((1 << 2))` na linha anterior. O `<<` aritmético abriu um heredoc fictício. A c5 pulava opções e atribuições e reconhecia comandos após operadores, redireções, substituições de comando, `bash -c` e o comando interno de `cron_run.sh`. `bin/tests/test_fabricante_seco.sh:170–213,228–235`, `bin/tests/test_fabricante_seco.sh:187–246` na c5.
2. **No cron, uma impressão inocente reprova por contrato invertido.** `*/5 * * * * echo "./alarme_sem_fatia.sh"` gera RED tanto no host quanto no render. A fixture agora exige esse RED, embora o LAÇO diga que uma linha que só imprime o nome deve passar. A c5 extraía o comando agendado e resolvia a variável usada na chamada. A c6 acusa a própria atribuição, mesmo sem uso, e também acusa o nome se aparecer só no argumento de log. `x_laco_c4.md:37`, `bin/tests/test_fabricante_seco.sh:299–318` na c5, `bin/tests/test_fabricante_seco.sh:260–267,359–376`.

## RC, pouso e régua [nao verificado]

| Ao rodar o selo | Padrão (`0` ou ausente) | Exigido (`1`) |
|---|---|---|
| `crontab -l` lê a linha canônica do anexo | RED, rc 1 | Mesmo RED, rc 1 |
| `crontab -l` falha e o resto passa | `AVISO`, rc 0 | RED de leitura, rc 1 |
| Host legível e limpo, com as demais provas verdes | `OK`, rc 0 | `OK`, rc 0 |
| Render falha | RED, rc 1 | RED, rc 1 |

`bin/tests/test_fabricante_seco.sh:275–302,380–394`.

- **Pouso.** O Code tem a prova separada no host real com `FABRICANTE_SECO_EXIGIR_CRONTAB=1`. A volta de pouso chama primeiro a bateria da candidata, que usa bwrap quando a árvore viva existe. Se a leitura falhar no bwrap, o modo padrão pode passar sem expor o aviso, pois a bateria só exibe a saída do selo vermelho. Se o `1` for herdado nesse ambiente, a falha de leitura barra a inteira. O RELATO registra esse erro de permissão em volta anterior. `x_laco_c4.md:46–47`, `bin/volta_intermediaria.sh:44–60`, `bin/suite_impacto_host.sh:5–16,36–58`, `app/docs/RELATO.md:790`.
- **Régua.** Se chegar ao laço dos selos, chama o script diretamente antes do Django. Com a linha legível, imprime `REGUA VERMELHA` com o nome do selo e a causa, e sai 1. Se só houver aviso no modo padrão, captura a saída e segue. O atalho `JA VERDE` pode sair antes do laço. `bin/regua.sh:84–95,128–149`.
- **Log anexo.** Sim. A única falha registrada é a linha 6 do crontab, e `1 falha(s)` implica rc 1 pelo final do script. O log não identifica o modo usado [nao verificado]. Renderizei a cópia em memória: 104 entradas ativas e zero menções aos dois alarmes. Com o `bin/` da cópia e a linha 6 injetada em memória, o varredor reproduziu só aquele diagnóstico. Estado atual do host, backup, diff D1 de uma única remoção e bateria do pouso [nao verificado]. `x_selo_host.log:1–8`, `bin/tests/test_fabricante_seco.sh:244–267,390–394`, `app/config/crons.py:2024–2041,2104–2105`, `bin/crons.sh:18–30`.

## FILA

- **Outros leitores e citações.** `fabricante_alvo.py` cita o selo pelo critério de resíduo. O selo ainda executa `alarme_sem_fatia.sh --estado`. O handoff lista o script, e a régua de tickets e o teste de status literal citam sua história. A medição remove a chave de sessão após combinar o histórico e a janela atual, com uma fixture por origem, e `crons.py` lê o JSON. `bin/fabricante_alvo.py:64–73`, `bin/tests/test_fabricante_seco.sh:115–158`, `app/docs/HANDOFF_SESSAO.md:73–79`, `bin/regua_tickets.sh:63`, `app/chamados/tests/test_contract_status_literal.py:15`, `bin/crons_duracao.py:95–119`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `app/config/crons.py:152–166`.
- **Registros do pouso.** Além de O279 e do ticket, cabem a nota no aval histórico VERMELHO-DE-BASE e a atualização da pendência de cron após D1. A exceção do aval nomeia o selo apagado e exige a mesma falha. As ampliações de disco e B3 seguem na fila do LAÇO. `x_laco_c4.md:27–33,38`, `app/docs/PROMPTS.md:3613`, `app/docs/PENDENTES_RONALD.json:507–514`, `app/docs/LAPIDES.md:979–985`.

Cinco mutantes que os casos atuais deixariam passar:

1. **Aceitar só `sh` e `bash` como interpretadores.** As fixtures usam ambos até para o `.py`. `python3 ./alarme_sessao_ociosa.py` perderia o veto. `bin/tests/test_fabricante_seco.sh:170–190,333–353`.
2. **Em Python, reconhecer só `subprocess.run`.** O único executor cobrado pela fixture é esse. `os.system` e `subprocess.Popen` poderiam sumir da cobertura. `bin/tests/test_fabricante_seco.sh:216–235,350–355`.
3. **Ignorar heredoc com delimitador sem aspas.** Os dois delimitadores da fixture têm aspas. O mutante voltaria a acusar uma linha literal no corpo de `cat <<EOF`. `bin/tests/test_fabricante_seco.sh:173–176,203–213,345–348`.
4. **Descartar o host quando a leitura tem sucesso no modo exigido.** Os casos com menção usam `exigir=0`. O único caso com `exigir=1` simula erro de leitura. `bin/tests/test_fabricante_seco.sh:276–287,329–331,359–387`.
5. **Chamar `ev._viva` e ignorar o resultado.** A guarda textual continua verde e os três cenários usam reimpressão ou carimbo, sem fatia viva. `bin/tests/test_fabricante_seco.sh:121–158`, `bin/alarme_sem_fatia.sh:59–80`.

As sondas foram em memória. O selo integral nesta cópia e a identidade Git do hash informado ficam [nao verificado]. O selo integral cria e apaga temporários. `bin/tests/test_fabricante_seco.sh:74–87,129–135`.

## 12/12 11:44 · sessao d184fb178268 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda RED-CERTO e Opus verifica | onde: app/manage.py:11

A cura da c27 está na cópia. O validador comum dispensa `intervalo_indenizavel=True` do piso de 60 minutos no padrão e no horário por dia. Os testes de `save()` cobrem 59 e 60 minutos em jornadas de 9 h. O piso de 15 minutos continua valendo com `True`. `app/escala/models.py:577` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` · `app/escala/tests/test_hpd_art71.py:42` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74`

A hora `2147483648:00` vira `ValidationError` com a chave do dia. O teste do GET do DP exige status 200, os dois códigos e motivos uma vez cada, somente a pausa da 157 sintética e a exclusão do indenizável legível. `app/escala/models.py:688` · `app/relatorios/pendencias.py:143` · `app/templates/escala/tipos_lista.html:39` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:135` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:238`

A checagem em memória reproduziu na c26 a recusa dos 59 minutos indenizáveis, o `OverflowError` e a ausência dos motivos na projeção. Na c27, confirmou a dispensa, a tradução do erro, as duas linhas com motivo e as ocorrências de sábado e domingo. O `save()`, o GET e o RED-CERTO em Django ficam [nao verificado]. O ambiente da cópia não importa `django.core`. `app/escala/models.py:584` · `app/escala/models.py:693` · `app/relatorios/pendencias.py:135` · `app/relatorios/pendencias.py:152` · `app/manage.py:11`

### Mutantes

Cada bloco é aplicável separadamente sobre a c27, a partir da raiz da cópia. Os quatro passaram em `git apply --check`. Os arquivos e pontos de aplicação constam nos blocos.

**M1.** Retira a dispensa do piso de 60. O RED esperado é a recusa dos 59 minutos com `True` nos dois testes de `save()`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` · `app/escala/tests/test_hpd_art71.py:42`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -583,4 +583,2 @@
             piso = piso_intervalo_art71(jornada)
-            if piso == 60 and self.intervalo_indenizavel:
-                continue
             if piso and declarado is not None and declarado < piso:
```

**M2.** Retira `OverflowError` da captura. O RED esperado é a exceção escapar do `save()` em vez de chegar como `ValidationError` com a chave `2`. `app/escala/tests/test_hpd_art71.py:62`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -692,3 +692,3 @@
                 hfi = self._parse_hora(v.get('hfi'))
-            except (ValueError, IndexError, TypeError, OverflowError):
+            except (ValueError, IndexError, TypeError):
                 raise ValidationError("horarios_por_dia[%s]: horario invalido (use 'HH:MM')." % k) from None
```

**M3.** Suprime o motivo na célula do quadro. O RED esperado é a contagem zero dos motivos no GET, com os códigos ainda presentes. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:249`

```diff
diff --git a/app/templates/escala/tipos_lista.html b/app/templates/escala/tipos_lista.html
--- a/app/templates/escala/tipos_lista.html
+++ b/app/templates/escala/tipos_lista.html
@@ -43,3 +43,3 @@
                 {% if linha.erro %}
-                  <div>Horário ilegível: {{ linha.erro }}</div>
+                  <div>Horário ilegível</div>
                 {% else %}
```

**M4.** Omite os dias `5` e `6` da projeção. Em memória, o teste passou na c26 e na c27 e devolveu `[]` com o mutante, diante das duas ocorrências esperadas. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:86`

```diff
diff --git a/app/relatorios/pendencias.py b/app/relatorios/pendencias.py
--- a/app/relatorios/pendencias.py
+++ b/app/relatorios/pendencias.py
@@ -138,3 +138,3 @@
         for dia, declarado, piso, _ in tipo.violacoes_intervalo_piso_legal()
-        if piso == 60
+        if piso == 60 and (dia is None or int(dia) not in (5, 6))
     ]
```

### Labels para o Code

Os métodos existem na cópia. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` · `app/escala/tests/test_hpd_art71.py:42` · `app/escala/tests/test_hpd_art71.py:62` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:86` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:227` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:238`

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  escala.tests.test_intervalo_piso_art71_cadastro.IntervaloPisoArt71SaveTest.test_save_piso_de_60_no_padrao_de_9h_com_e_sem_indenizacao \
  escala.tests.test_hpd_art71.HpdArt71Test.test_save_piso_de_60_no_hpd_de_9h_com_e_sem_indenizacao \
  escala.tests.test_hpd_art71.HpdArt71Test.test_save_recusa_hora_absurda_com_a_chave_do_dia \
  relatorios.tests.test_intervalo_piso_art71_cadastro.IntervaloPisoArt71PlanoTest.test_hpd_ilegivel_nao_impede_a_lista_dos_tipos_com_ocorrencias \
  relatorios.tests.test_intervalo_piso_art71_cadastro.IntervaloPisoArt71PlanoTest.test_quadro_lista_so_violacoes_de_60_e_dispensa_indenizavel \
  relatorios.tests.test_intervalo_piso_art71_cadastro.IntervaloPisoArt71PausasTest.test_hpd_de_sabado_e_domingo_entra_no_quadro \
  relatorios.tests.test_intervalo_piso_art71_cadastro.IntervaloPisoArt71PausasTest.test_pausa_de_10_minutos_em_turno_de_5h_fica_fora_do_aviso
```

## 12/12 11:38 · sessao 6d6f1a6a8ca5 · LIMPEZA-2-ALARME-1212-0850 · construtor · origem=Code

RESUMO: verde | proximo: Code e Opus verificarem a c6 | onde: bin/tests/test_fabricante_seco.sh:329

Alterei somente `bin/tests/test_fabricante_seco.sh`. Foram **126 linhas removidas e 78 adicionadas**, de 442 para 394. O tratamento de heredoc ocupa 11 linhas. [Arquivo alterado](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:173)

- **Cron do host e render.** Qualquer linha ativa que mencione um dos dois alarmes reprova, inclusive atribuição e `echo`. A leitura do crontab em modo exigido e a geração do render continuam falhando quando a fonte retorna erro. [Veto do cron](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:260) · [Falhas de leitura](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:276)
- **Varredura de `bin/`.** Reconhece chamadas literais no início da linha em `.sh` e argumentos literais de `subprocess` em `.py`. Comentários, impressões e texto no corpo de heredoc passam. Uma chamada após o delimitador volta a ser examinada. [Casos de `bin/`](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:333)

**RED e execução local.** Antes da cura, a c5 devolveu `rc=0` para a linha canônica e para `env -i sh ./alarme_sem_fatia.sh`. Com as fixtures finais, a c5 apresentou 17 divergências. Na c6, o selo inteiro com o render da cópia devolveu `rc=0` com a fixture limpa e `rc=1` com a linha canônica, pelo diagnóstico esperado. [Fixtures de cron](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:359)

**Mutantes.** Os 20 mutantes rodados em cópias de `mktemp` morreram pelo caso esperado. [Oráculo das fixtures](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:306)

| Mutações testadas | Divergências por mutante |
|---|---:|
| Tirar `alarme_sessao_ociosa` da lista. Tirar `alarme_sem_fatia` da lista. [Lista](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:170) | 8, 14 |
| Pular o cron do host. Pular o render. Liberar `env`, atribuição ou `echo`, cada um isoladamente. Reprovar comentário no cron. [Cron](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:260) | 5, 5, 2, 2, 4, 2 |
| Perder chamada direta, caminho absoluto, chamada via interpretador ou chamada por `subprocess`, cada uma isoladamente. [Chamadas em `bin/`](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:333) | 8, 4, 4, 2 |
| Reprovar `echo`, comentário, `print` ou corpo de heredoc, cada um isoladamente. Ignorar a chamada após o delimitador. [Controles de `bin/`](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:341) | 2 cada |
| Liberar falha de render. Rebaixar falha de leitura exigida a aviso. Elevar falha de leitura opcional a erro. [Casos de leitura](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-112013/bin/tests/test_fabricante_seco.sh:380) | 1 cada |

Crontab instalado, bateria de host e voltas do comboio **[nao verificado]**.

## 12/12 11:36 · sessao a4aae193d8b9 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a trava de 60 e o tratamento do HPD, e decidir como reconhecer SDF para o intervalo | onde: app/escala/models.py:577 · app/escala/models.py:686 · app/relatorios/pendencias.py:148

### 1. O que é SDF e quem lê

**SDF significa sábado, domingo e feriado**, pela leitura dos usos da casa. O caso da O275 é uma escala de sábado e domingo com feriado na quarta. A O277 descreve SDF como um padrão de dias dentro do semanal e usa o cadastro da O275 para decidir a dobra de feriado. A expansão literal da sigla no glossário fica [nao verificado]. `app/docs/PROMPTS.md:1229` · `app/docs/PROMPTS.md:1231` · `app/docs/PROMPTS.md:1239` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1747` · `app/docs/GLOSSARIO.md:7`

- **Na cópia, nenhum campo ou combinação responde à regra de intervalo «este tipo ou dia é SDF».** `tipo_ciclo='semanal'` com `dias_trabalho_semana='5,6'` descreve sábado e domingo. O leitor de trabalho do tipo usa o CSV para decidir o dia, os nomes canônicos o usam para exibir os dias, e o motor usa o CSV para compor folgas e consulta o vínculo para o banco semanal. O HPD informa os marcos de um dia, a data informa o dia da semana e o calendário informa se é feriado. Nenhum desses leitores produz o enquadramento SDF para a trava ou a lista. `app/escala/models.py:26` · `app/escala/models.py:140` · `app/escala/models.py:224` · `app/escala/models.py:326` · `app/escala/models.py:393` · `app/escala/models.py:454` · `app/escala/models.py:520` · `app/escala/models.py:822` · `app/core/feriados.py:101` · `app/ponto/motor_calculo_v2.py:2584` · `app/ponto/motor_calculo_v2.py:3743`
- **O campo existente de feriado é do vínculo.** `EscalaColaborador.trabalha_em_feriado` nasce de cargo, posto e tipo. `feriado_vira_folga` o lê para saber se um dia que seria trabalhado vira folga. Ligar a chave preserva o dia-base, inclusive quando ele já era folga. O campo da O275, `TipoEscala.feriado_e_dia_trabalho`, consta do relato da raia. O corte posterior escolheu a opção B para feriado, restrita às escalas semanais ali indicadas, com a precedência existente para plantões. Campo e leitor da O275 disponíveis nesta cópia [nao verificado]. `app/escala/models.py:888` · `app/escala/models.py:897` · `app/escala/models.py:1369` · `app/escala/models.py:1392` · `app/docs/RELATO-ARQUIVO.md:739` · `app/docs/CORTES.md:624`
- **Demais usos textuais localizados.** O Plano pede conferência manual. O motor cita SDF nos comentários sobre folgas e banco semanal. Os dois avais usam a sigla para a exceção de intervalo. `app/templates/escala/tipos_lista.html:35` · `app/ponto/motor_calculo_v2.py:2584` · `app/ponto/motor_calculo_v2.py:3723` · `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1`
- **Demais registros documentais.** `app/docs/BACKLOG.md:238` · `app/docs/BACKLOG.md:265` · `app/docs/BACKLOG.md:1332` · `app/docs/BACKLOG.md:1734` · `app/docs/PROMPTS.md:2535` · `app/docs/TICKETS.md:984` · `app/docs/GRADE-MESTRA.md:234` · `app/docs/GRADE-MESTRA.md:1821` · `app/docs/GRADE-MESTRA.json:180` · `app/docs/GRADE-MESTRA.json:1290` · `app/docs/RELATO.md:5682` · `app/docs/RELATO-ARQUIVO.md:735` · `app/docs/RELATO-ARQUIVO.md:738` · `app/docs/RELATO-ARQUIVO.md:742` · `app/docs/RELATO-ARQUIVO.md:750` · `app/docs/RELATO-ARQUIVO.md:752` · `app/docs/RELATO-ARQUIVO.md:863` · `app/docs/RELATO-ARQUIVO.md:878` · `app/docs/RELATO-ARQUIVO.md:882` · `app/docs/RELATO-ARQUIVO.md:1486` · `app/docs/RELATO-ARQUIVO.md:1596` · `app/docs/RELATO-ARQUIVO.md:44163` · `app/docs/RELATO-ARQUIVO.md:46924` · `app/docs/RELATO-ARQUIVO.md:48236`

### 2. Indenizável na trava e no caminho do DP

**Sim. O aval dispensa o indenizável da recusa de 60 minutos**, desde que passe nas demais guardas. Hoje `save()` chama `full_clean()` e o juiz do piso compara a pausa sem consultar a flag. O quadro já exclui `True`, com teste explícito. A exceção do aval é para jornada acima de 6 h. A trava de 15 minutos tem casos próprios. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/escala/models.py:17` · `app/escala/models.py:347` · `app/escala/models.py:577` · `app/escala/models.py:790` · `app/relatorios/pendencias.py:149` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217`

- **Testes e telas.** Os testes de recusa de 0, 30 e 59 minutos, de HPD curto e do serviço do wizard usam o padrão `False`. Não encontrei teste exigindo a recusa com `True`. O wizard devolve a mensagem de `ValidationError`. Os rótulos do Plano e do wizard leem a flag na lógica da pílula `INT`, que também pode sair pela duração do turno. A pílula, portanto, não prova indenização declarada. `app/escala/models.py:108` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/escala/tests/test_intervalo_piso_legal.py:24` · `app/escala/tests/test_hpd_art71.py:27` · `app/escala/tests/test_wizard_intervalo.py:43` · `app/escala/views_wizard.py:107` · `app/escala/models.py:553` · `app/core/templatetags/hasner_filters.py:181` · `app/templates/escala/tipos_lista.html:85` · `app/templates/escala/wizard_tipo_escala.html:60`
- **Motor.** O juiz da batida repassa `indenizavel`. O motor desta cópia usa a tabela de pisos, sem depender da recusa do `save()` ou ler a flag para decidir a indenização. Há teste que cobra essa ausência. A obra que leva a L-031 ao motor tem autorização própria. `app/ponto/juiz_batida.py:425` · `app/ponto/motor_calculo_v2.py:925` · `app/ponto/motor_calculo_v2.py:2077` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156` · `app/docs/BACKLOG.md:2863`
- **DP.** Mesmo com `editar_escalas`, o wizard recebe horários e duração, mas não recebe nem grava `intervalo_indenizavel`. O Django Admin tem a porta do modelo e passa pela mesma trava. A permissão de edição nem sequer vem na semeadura padrão do DP. Acesso efetivo de alguém do DP ao Django Admin [nao verificado]. `app/escala/views_wizard.py:18` · `app/escala/views_wizard.py:97` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:7` · `app/escala/services/cadastro_tipo.py:376` · `app/colaboradores/mixins.py:363`

### 3. O que a lei escrita resolve para cada exceção

- **Indenizável.** Os avais resolvem a trava. A L-031 identifica o campo para declarar a indenização do suprimido, reafirmado em 03/12. Para a **lista de correção**, a leitura do objetivo do aval é excluir a ocorrência dispensada, como já faz a c26. A cláusula da lista não repete as exceções literalmente. A L-032 trata da dedução da pausa e a L-033 da retenção por batida faltante. A L-034 escolhe o regime CLT/CCT. O comentário do art. 59-A fala de previsão em acordo ou norma coletiva no 12x36. A E3-METADE, a O270 e o contrato de pré-assinalação tratam de apuração. Nenhum deles amplia a exceção de cadastro, manda listar um dispensado para correção ou prova o lastro de um `True` legado. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:81` · `app/docs/LEIS.md:82` · `app/escala/models.py:106` · `app/docs/PROMPTS.md:38` · `app/docs/PROMPTS.md:3419` · `app/docs/BACKLOG.md:1740` · `app/docs/BACKLOG.md:2863` · `app/relatorios/pendencias.py:149`
- **SDF.** Os avais dispensam SDF da trava. A mesma leitura da lista de correção exclui a ocorrência assim reconhecida. Falta saber **qual cadastro reconhece SDF para intervalo e se a dispensa vale por tipo ou por dia**. A O275 decide previsto em feriado. A O277 escolhe o portador para a dobra e para o cartão. O corte de novembro limita o alcance da O275 em feriado. A L-086 trata de HE 100%, a L-091 trata do desenho e do rótulo, e o corte W12X36-HPD trata dos marcos do plantão. A L-006 exige cadastro com leitor e a L-002 exige a mesma autoridade para os leitores. Nenhuma dessas fontes escolhe o predicado de SDF para intervalo. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1747` · `app/docs/CORTES.md:624` · `app/docs/LEIS.md:118` · `app/docs/LEIS.md:124` · `app/docs/CORTES.md:352` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:64`

### 4. HPD ilegível que some do quadro

**O silêncio contraria a lista de correção.** Hoje o `continue` perde o tipo inteiro, inclusive uma possível violação no padrão, e o plano pode dizer «Nenhuma escala» quando havia cadastro sem leitura. A L-099 dá ao erro de cadastro destino na lista do admin, a LEI-AKITA exige que a testemunha leia a fonte, e o aval manda usar aviso simples. O glossário registra a distinção entre «não sei» e «vazio». A menor cura é reaproveitar a captura de `ValidationError` e exibir uma linha no mesmo quadro com código, motivo e o link existente quando autorizado. A linha diz que o horário precisa de correção, sem afirmar quantos minutos faltam. O teste atual exige o sumiço e precisa passar a exigir o motivo e a presença dos demais tipos. `app/relatorios/pendencias.py:135` · `app/relatorios/pendencias.py:153` · `app/templates/escala/tipos_lista.html:39` · `app/templates/escala/tipos_lista.html:60` · `app/docs/LEIS.md:122` · `CLAUDE.md:11` · `app/docs/GLOSSARIO.md:34` · `x_aval_menos_e_mais.txt:1` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:228`

### 5. Onde recusar a hora absurda

A recusa de cadastro deve sair de **`TipoEscala._horarios_por_dia_validados()`**, como `ValidationError` com a chave do dia. É a mesma porta que já traduz erro de conversão nos quatro horários. A menor alteração é incluir `OverflowError` nessa captura. O erro nasce na chamada a `datetime.time()` em `_parse_hora()`. Reproduzi em memória o escape por essa cadeia e pela projeção, com `2147483648:00`. `app/escala/models.py:214` · `app/escala/models.py:600` · `app/escala/models.py:668` · `app/escala/models.py:686` · `app/relatorios/pendencias.py:153`

O validador alimenta o iterador comum ao cadastro e ao Plano. Já o parser é chamado diretamente por `TipoEscala.marcos_do_dia` e pela régua `_marcos_def_publico`. Os marcos alimentam, entre outros, o DNA, a grade e o previsto. Por isso a captura localizada resolve a recusa de cadastro e o quadro sem mudar o contrato do parser para esses leitores. O GET Django integral fica [nao verificado]. `app/escala/models.py:338` · `app/escala/models.py:591` · `app/escala/utils.py:258` · `app/escala/utils.py:1475` · `app/escala/utils.py:2430` · `app/ponto/management/commands/gerar_celulas.py:90` · `x_verif_c26.md:1`

### 6. Próxima volta

1. `app/escala/models.py:577` — aplicar a exceção de indenizável ao piso 60 na fonte comum. Teste de `save()` com 9 h e 59 min, no padrão e no HPD. `False` recusa com motivo, `True` passa pelo piso, 60 min passa nos dois casos. `x_aval_1615.txt:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` · `app/escala/tests/test_hpd_art71.py:27`
2. `app/escala/models.py:686` — devolver `ValidationError` para a hora absurda. Teste de `save()` com `2147483648:00` recusa com a chave do dia. O caso de 5 h e 10 min mantém o piso 15. `app/escala/tests/test_w6x1_horario_por_dia.py:36`
3. `app/relatorios/pendencias.py:143` · `app/templates/escala/tipos_lista.html:39` — mostrar o motivo no quadro existente. Teste do GET do DP com chave `7` e hora absurda retorna 200, mostra cada erro uma vez, conserva a linha 157 sintética e exclui o indenizável legível. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:134` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:146` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:228`
4. Contrato da ABRANGÊNCIA — registrar a regra como primeira linha, conforme os avais. Arquivo e registro na cópia [nao verificado]. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1`
5. **Pergunta de lei: para o intervalo, SDF vale pelo desenho semanal de sábado e domingo ou pelo cadastro da O275?** **A)** Usar o desenho `semanal + {5,6}`. Custa menos código e deixa sem cobertura feriado fora do fim de semana e legados com outro desenho. **B)** Esperar a O275 e autorizar o uso de sua declaração para intervalo. Custa a dependência dessa entrega e a decisão de como a declaração se aplica ao tipo inteiro ou só às ocorrências SDF. Em ambos os casos, o teste precisa pôr lado a lado SDF e semanal comum com 9 h e 30 min, no `save()` e no quadro. `app/escala/models.py:140` · `app/escala/models.py:822` · `app/docs/BACKLOG.md:1745` · `app/docs/RELATO-ARQUIVO.md:752` · `app/docs/CORTES.md:624` · `CLAUDE.md:174`

## 12/12 11:29 · sessao 34485dcc735d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e certificar os REDs | onde: app/ponto/tests/test_razao_sobra_c11_sem_banco.py:732

Revisei os 15 arquivos herdados da p34b e avancei os grupos de teste da triagem. Os 33 arquivos alterados compilam e o diff passou pelo `git diff --check`. A execução integral e a certificação pelo Code e pelo opus ficam [nao verificado]. [nao verificado]

Em memória, os quatro selos revisados falharam por asserção com os mutantes descritos abaixo. Também confirmei o RED do fallback civil no motor e na lavra, e o do mutante que indeniza com a flag `False` em P6 e C2h. Os 10 casos de `feriado_l097_c11` rodaram diretamente. Na Razão, 31 de 33 casos passaram com as fronteiras do Django em memória. Os dois restantes chegaram à renderização e pararam no import de `django.template`. `app/ponto/tests/test_f0_conformidade.py:169`, `app/ponto/tests/test_s5b_porta_unica.py:182`, `app/ponto/tests/test_o81_celula_da_competencia.py:81`, `app/escala/tests/test_grade_fuzz.py:96`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:80`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:68`, `app/ponto/tests/test_par_pelo_turno_p6.py:31`, `app/ponto/tests/test_ramo2b_c2h_saida.py:265`, `app/ponto/tests/test_feriado_l097_c11.py:303`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:732`.

### Auditoria dos 15 arquivos da p34b

Nos quadros, **medido** indica que executei o mutante em memória e alcancei a asserção. Os demais mutantes são contraprovas descritas para o Code, com execução [nao verificado]. [nao verificado]

| Arquivo | Grupo | O que a prova cobre e qual mutante derruba |
|---|---|---|
| `app/chamados/tests/e3_lu3_apoio.py:94` | Razão, calendário | O helper usa o resumo real e as pontas publicadas. Uma segunda apuração para as pontas viola a chamada única em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:60`. |
| `app/chamados/tests/test_o66_classe_c_memoria.py:91` | O66, dublê e subteste | Completei o dublê do vínculo. As duas entradas do antigo subteste conservam as asserções de classificação. Ignorar a admissão faz o dia anterior voltar a cobrar furo. `app/chamados/tests/test_o66_classe_c_memoria.py:224`. |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:261` | Espião da régua | O espião herdado repassa `regua` à função real. Substituir a resposta do juiz por um casamento independente quebra a comparação de autoridade. `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:270`. |
| `app/ponto/tests/dia_batida_c1_apoio.py:114` | C1, dublê compartilhado | Extraí o método real da L-084 para reutilização no Juiz Único. Atribuir a marca de madrugada pela data civil quebra o caso de turno anterior. `app/ponto/tests/test_dia_batida_c1.py:204`. |
| `app/ponto/tests/test_atela_pergunta_sem_par.py:248` | Dublê do vínculo | O carregador da régua recebe a escala da fixture. Aceitar a batida sem par como marca confirmada quebra a prova da lavra. `app/ponto/tests/test_atela_pergunta_sem_par.py:228`. |
| `app/ponto/tests/test_cobertura_ausencia_espelho.py:29` | Resultado incompleto | `ResultadoMes` mantém a prova de ausência começada antes da janela. Filtrar pela data inicial da ausência exclui a cobertura esperada. `app/ponto/tests/test_cobertura_ausencia_espelho.py:37`. |
| `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:51` | Dublê de turno | O `Turno` real conserva os três casos. Retirar o carimbo da pausa declarada falha. Aplicá-lo à pausa livre ou batida também falha. `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:61`. |
| `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:69` | Período e resultado | As estruturas reais preservam o mapa explícito. Agrupar pela data civil da batida quebra o caso em que os dias divergem. `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:84`. |
| `app/ponto/tests/test_feriado_l097_c11.py:248` | Extração AST do espelho | Mantive a função antiga na seleção quando ela existir, para o RED sobre a fonte anterior. Rejulgar o feriado em tela quebra a prova de leitura das pontas publicadas. `app/ponto/tests/test_feriado_l097_c11.py:303`. |
| `app/ponto/tests/test_juiz_unico_eventos.py:130` | Serialização e dublê do motor | Os dois casos RF4 continuam separados e recebem a L-084 real. Apagar a dupla reivindicação do retorno ou do contador quebra as igualdades. `app/ponto/tests/test_juiz_unico_eventos.py:290`. |
| `app/ponto/tests/test_motor_pareia_pelo_dna.py:63` | Dublê da célula | A célula entrega `ata` e DNA. Trocar o DNA pelos marcos do template quebra a geometria esperada. `app/ponto/tests/test_motor_pareia_pelo_dna.py:78`. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:498` | Default na extração AST | A extração recebe `REGUA_LEGAL`. Deixar de reconciliar a saída que chegou após a varredura quebra o cenário OS6. `app/ponto/tests/test_os6_turno_aberto_saida.py:495`. |
| `app/ponto/tests/test_par_pelo_turno_p6.py:31` | C9, precedência e releitura | O cadastro 08:00–12:00 põe a entrada de 05:00 a exatamente 180 min do marco. A L-084 exige mais de 180 nas duas pontas. O trecho 11:30–20:00 tem 510 min, supera o teto de 480 e conserva o C9. Indenizar com `False` devolveu 60 onde a prova exige zero, **medido**. `app/docs/LEIS.md:116`, `app/docs/LEIS.md:79`. |
| `app/ponto/tests/test_ramo2b_c2h_saida.py:107` | Régua sem recarga, publicação de intra | Transformei a recarga de vínculo em falha explícita. Na pausa recortada, 60 devidos menos 20 gozados deixam 40 suprimidos. O mutante que indeniza com `False` publicou 40 nos dois motores e caiu, **medido**. `app/ponto/tests/test_ramo2b_c2h_saida.py:265`, `app/docs/LEIS.md:79`. |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:125` | Módulos, períodos e extração AST | O recorte recebe o retorno real `_TurnosComAta` e os coletores recebem o relógio e o período completos. Reatribuir a marca histórica pela data civil quebra o dia e a ata esperados. Os dois casos de HTML ficam [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:174`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:732`. |

### Grupos concluídos nesta peça

| Arquivo | Grupo | Mudança e mutante |
|---|---|---|
| `app/chamados/tests/test_e3_degrau_dono_e_porta.py:822` | Calendário, falha da autoridade | A prova exige duas chamadas à autoridade, dois avisos e `nao_sei`. Converter a exceção em negativa certa falha. |
| `app/escala/tests/test_dia_batida_c1.py:191` | C1, alimentação da grade | Os dublês de DNA e pausas recebem `celulas=`. Os 10 casos passaram. Deixar o turno fixo tomar a âncora intermitente quebra as pontas esperadas. `app/escala/tests/test_dia_batida_c1.py:218`. |
| `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:82` | Período e resultado | Usei `PeriodoCalculo` e `ResultadoMes`. Achatar as células pela data volta a misturar os colaboradores e quebra a prova nas duas ordens do lote. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:123`. |
| `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:39` | Período incompleto | O período de teste entrega `vaos_sem_gozo`. Omitir a pausa no encaminhamento da HE noturna mantém 120 min onde a prova exige 90. `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:160`. |
| `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:49` | Dia explícito e `nao sei` | O espião exige o dia julgado. No cadastro 07:00–19:00, as batidas 07:05–18:55 dão 5 + 5 min, dentro da régua legal de 5 por marcação e 10 no dia. A entrada 07:40 dá 40 min com dia. O fallback civil sem dia caiu, **medido**. `app/core/regua_cct.py:45`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:80`. |
| `app/ponto/tests/test_12x36_com_escala_noturna.py:37`, `app/ponto/tests/test_antecipada_intervalo_12x36.py:53`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:27` | Pontualidade avulsa | As chamadas informam o dia do turno. No noturno 19:00–07:00, 19:12–06:48 dá 12 de atraso e 12 de antecipada pela mesma régua. Usar a data civil ou ignorar o marco específico do dia quebra as provas de antecipada e de quarta-feira. `app/core/regua_cct.py:45`, `app/docs/LEIS.md:116`. |
| `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:68`, `app/ponto/tests/test_ramo2b_c2u_export.py:21` | Mapa incompleto | A lavra distingue entrada legada, data atribuída e chave ausente ou nula. Na porta, os mesmos 30 de HE, 60 de intra e 480 trabalhados aparecem com dia atribuído. Tirar só a chave faz a linha desaparecer. Restaurar o fallback civil derrubou a prova da lavra, **medido**. A execução da porta fica [nao verificado]. `app/ponto/services/dia_pago.py:125`, `app/folha/porta_export.py:347`. |
| `app/ponto/tests/test_f0_conformidade.py:43` | Selo F0 | O pintor muda o resultado com a régua injetada. O motor responde a mudanças independentes nos limites de marcação e do dia. Forçar o piso no pintor ou cravar 5 e 10 no motor derrubou as respectivas provas, **medido**. `app/ponto/tests/test_f0_conformidade.py:169`. |
| `app/ponto/tests/test_s5b_porta_unica.py:182` | Selo S5b | A prova segue o mapa de jornada até os quatro totais de intra. Usar todos os períodos do mês ou incluir C9 na quarta soma derrubou o selo, **medido**. `app/ponto/calculador/alimentacao.py:560`, `app/ponto/calculador/alimentacao.py:638`. |
| `app/ponto/tests/test_o81_celula_da_competencia.py:81` | Selo O81 | A exceção para `update` exige o dicionário criado pela apresentação. Voltar ao piso visual, chamar `CelulaDia.objects.update` ou reatribuir o receptor ao ORM derrubou o selo, **medido**. `app/ponto/services/espelho.py:597`, `app/ponto/services/espelho.py:942`. |
| `app/escala/tests/test_grade_fuzz.py:96` | Forma da grade | A chave `instante_batida` entra no conjunto exato e no confronto com o instante casado. Remover a chave ou publicar o instante do marco derrubou a asserção com uma célula do produtor real, **medido**. A bateria fuzz completa fica [nao verificado]. `app/escala/utils.py:326`. |
| `app/colaboradores/tests/test_relogio_riscado_calendario.py:157` | Publicação e identidade | A prova exige as duas marcas riscadas com minuto, sentido e marco. O controle altera as batidas para dentro da janela. O mutante que omite a publicação ou risca a cauda que contou no noturno quebra as asserções. `app/colaboradores/tests/test_relogio_riscado_calendario.py:168`, `app/colaboradores/services/calendario.py:719`. |
| `app/ponto/tests/test_he_pendente_identity_map.py:149` | Mutante do mapa de células | O mutante retira as três células da carga que chega à geometria e ao motor, preservando os demais dias. A prova conserva 480 trabalhados e 10 fora com a célula, e exige 430 e 60 no template 07:00–16:00. A execução Django do mutante fica [nao verificado]. `app/ponto/services/espelho.py:1082`, `app/ponto/services/espelho.py:1172`. |
| `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:181` | Pausa pré-assinalada, BOB 4 | Cadastro 07:00–15:20, pausa 13:00–14:00 e flag `False`. Com 12:34–17:01, são 166 min até o marco menos 60 de pausa, **106 trabalhados**, e 101 min após o marco. O juiz conserva 267 − 60 = 207. Omitir a pausa pré-assinalada devolve 166 ao motor. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:115`. |
| `app/ponto/tests/test_bug100_intra_da_autoridade.py:138`, `app/ponto/tests/test_intra_tolerancia.py:45`, `app/ponto/tests/test_he_intra_dobrada.py:106`, `app/ponto/tests/test_dia_pago_soma.py:182` | Política de indenização | Os casos que provam indenização declaram `True`. Cada arquivo tem controle explícito com `False`. Indenizar sem consultar a flag quebra os controles. O caso de 45 min gozados mantém 60 − 45 = 15 suprimidos. Em 07:00–19:00 com pausa 11:00–12:00 pré-assinalada, são 720 − 60 = 660 trabalhados e zero indenizados. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`. |
| `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:375`, `app/ponto/tests/test_s6_intermitente_feriado.py:168` | Dobra, C8, V1 e cadastro | Restabeleci `True` onde a prova depende de intra indenizada e exercitei `False` dando zero. No V1, 07:00–16:00 dá 540 trabalhados e 60 indenizados. O mutante põe 540 de HE contra teto de 480. No controle S6, 720 − 60 = 660 de HE100 com a dobra habilitada. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:391`, `app/ponto/tests/test_s6_intermitente_feriado.py:183`, `app/docs/LEIS.md:79`, `app/ponto/motor_calculo_v2.py:2025`. |
| `app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:70` | Intra publicada por dia | Dois períodos reais de 08:00–18:00, com pausas cadastradas de 60 e 120, publicam 1 e 2 h de indenização com `True`. Com `False` só no primeiro dia, ficam 0 e 2 h. Usar o último dia para os dois ou indenizar com `False` quebra a prova. A rubrica pela porta Django fica [nao verificado]. `app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:94`, `app/docs/LEIS.md:79`. |
| `app/ponto/tests/test_noturno_desconta_intervalo.py:57`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:86` | Noturno, feriado e segmentação | Declarei `True` nos casos de trabalho direto com intra suprimida. Com `False`, 22:00–05:00 soma 420 min e a pausa cadastrada de 60 deixa 360, com zero indenizados. No par curto batido do V3, a porta exige os segmentos 22:00–01:00 e 02:00–04:00, 180 + 120 = 300 min de relógio. Ignorar a pausa pré-assinalada ou publicar o envelope inteiro quebra essas provas. `app/ponto/tests/test_noturno_desconta_intervalo.py:65`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:126`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`. |

### Em aberto

- **Troca G03 e dono de C9 fechado.** Mantive as expectativas. O efeito da pausa na igualdade entre o dia assumido e o controle em folga trabalhada fica [nao verificado]. Para col129, o corte manda encaminhar o caso à lista com motivo, e a atribuição de `BATIDA` ao C9 agora fechado fica [nao verificado]. `app/ponto/tests/test_o10b_editar_dia_troca.py:170`, `app/docs/LEIS.md:80`, `app/ponto/tests/test_col129_teto_vira_lista.py:209`, `app/docs/CORTES.md:645`.
- **Dois comportamentos surgiram depois dos reparos de dublê.** No passivo C1, a sonda obteve `dias_avulsos` com última jornada em 03/12. O teste exige `parou_no_meio` com 23/11. Na justificativa C13, a sonda obteve uma opção em vez de duas, nos modos avulsa e lote. Mantive as duas expectativas. A regra que autoriza mudar esses resultados fica [nao verificado]. `app/ponto/tests/test_dia_batida_c1.py:244`, `app/ponto/tests/test_justificativa_entrada_c13.py:173`.
- **Peça de produção e arquivos reservados.** F1/F1s, os tetos SQL, os censos, mypy e a confirmação dos selos de produção aguardam a execução do Code. Os 10 blocos ausentes da colagem e o saldo das 219 ocorrências ficam [nao verificado]. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:165`, `app/core/tests/test_selo_performance.py:409`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_contract_mypy.py:1`.

## 12/12 11:28 · sessao 09cb4c35d66a · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir a admissão e a trilha do outbox, depois certificar a candidata | onde: app/ponto/portas/celula.py:1341

**Parte B — `38939f051f19dadad22d99288fb64dfb0d133839`.** Conferi os quatro arquivos de produção contra os identificadores do diff fornecido. A cópia veio sem metadados Git, então a vinculação independente ao commit fica [nao verificado]. O laudo fica nesta resposta, em somente leitura. O erro da ata antes da admissão no lastro e a falha ao persistir o diagnóstico ficaram com a outra leitura. `x_diff_c77_c82.patch:1` · `x_volta.txt:1` · `CLAUDE.md:148`

## 1. Os três bloqueios do verif_c78

| Bloqueio anterior | Resultado no hash |
|---|---|
| **Retry da lavra de A debita B** | **Curado no cenário do c78.** A publicação esgotada é detectada antes das etapas de célula. Apenas os eventos válidos entram nas etapas, e B baixa com zero tentativas. O selo em memória passou e ficou vermelho por asserção quando retirei essa checagem. O selo ORM existe e sua execução individual fica [nao verificado]. `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1852` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:219` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:567` |
| **Lastro fecha pela foto não admitida** | **Curado para o fecho e a nota do cenário c78, por leitura.** O consumidor passa a admissão ao lastro, e a recusa impede tanto o CSF quanto o fecho normal e a nota. O selo ORM confere A aberta enquanto B baixa, depois A fechada com uma única nota. A ordem da leitura da ata fica com a outra parte. `app/chamados/reconciliador.py:2130` · `app/ponto/services/lastro.py:436` · `app/ponto/tests/test_folha_online_defasagem.py:233` |
| **Certificação da candidata MÃO ÚNICA** | **Pendente.** A volta consta verde, com `testes_rc=0`. O mapa ausente seleciona a inteira e `labels=0` conta zero rótulos de **recorte**. O executor usa as `LABELS` da régua quando não há recorte. O trecho raspado não traz o cabeçalho da execução, a lista efetiva nem as provas de RED e C8. `x_volta.txt:1` · `bin/suite_impacto.py:267` · `bin/suite.sh:278` · `bin/suite.sh:895` · `bin/volta_intermediaria.sh:55` |

## 2. BLOQUEIO

1. **Uma lavra comum perde a retenção que valia para sua foto.** O c77 emitia `publicacao=True` no `salvar_e_emitir`. O diff grava `False` fora de frota e da unidade, inclusive quando a entrega mensal segue por `on_commit`. Esse callback pode registrar falha e sair, e o consumidor usa `publicacao=True` como requisito para uma origem esgotada reter a foto. No dublê C27, com a mesma foto e a origem no teto, mudar apenas o booleano de `True` para `False` fez o despertar baixar, chamou a retratação e deu zero falhas. O teste alterado do C20 deixou de exigir o booleano. A perda de proteção está demonstrada em memória. Defasagem efetiva no gravado ou ocorrência em produção [nao verificado]. `x_diff_c77_c82.patch:1` · `app/ponto/portas/celula.py:1338` · `app/ponto/services/fechamento.py:2362` · `app/chamados/reconciliador.py:94` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199` · `app/chamados/tests/test_c20_juiz3_outbox.py:295`

2. **A trilha pode atribuir à competência uma recusa que veio da admissão.** Se B acorda o colaborador e a pergunta de A passa no seletor, mas sua célula está fora da unidade, A já está impedida de carimbar. O ramo novo consulta o veto mesmo assim. Se o veto responder verdadeiro ou indecidível, o consumidor grava `pergunta_retida_competencia_entregue` para A. A trilha é definida para o item que o ato quis gravar e cuja escrita foi retida. O censo alterado aceita o novo chamador, mas só verifica sua presença. `app/chamados/reconciliador.py:82` · `app/chamados/reconciliador.py:847` · `app/chamados/reconciliador.py:578` · `app/chamados/reconciliador.py:621` · `app/chamados/reconciliador.py:2108` · `app/chamados/services/fio.py:1817` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:669`

3. **A releitura sob trava ganhou uma segunda definição de evento pendente.** A seleção inicial, os vigias e o diagnóstico usam `eventos_pendentes`. A releitura agora repete `processado_em IS NULL` e `tentativas < MAX` no próprio consumidor. Hoje os predicados coincidem. O corte por colaborador e `criado_em` cabe como filtro da consulta comum. A duplicação deixa dois sítios decidindo a mesma elegibilidade, contra L-002. `app/chamados/reconciliador.py:1590` · `app/chamados/reconciliador.py:1690` · `app/chamados/reconciliador.py:1799` · `app/chamados/reconciliador.py:1899` · `app/docs/LEIS.md:60`

4. **A certificação MÃO ÚNICA segue aberta.** Faltam as provas do item 7 para fechar o terceiro bloqueio do c78. `CLAUDE.md:154` · `app/docs/CORTES.md:638` · `x_verif_c78.md:47`

### Capturas, relógio e escopo

- A resolução de identidade passou para dentro do savepoint. Se falhar antes de `banco` ser conhecido, a captura registra a exceção e devolve `True`, que o chamador conta como falha sem debitar uma fila de identidade desconhecida. A abertura do `atomic` externo segue fora da captura. A outra leitura cobre o novo `except DatabaseError` na persistência do diagnóstico. `app/chamados/reconciliador.py:1759` · `app/chamados/reconciliador.py:1787` · `app/chamados/reconciliador.py:1881` · `app/chamados/reconciliador.py:1904`
- O diff não introduz leitura de relógio. A rodada captura `agora` após a primeira seleção e o passa às etapas e à baixa. `nullcontext` é o default do lastro quando chamado sem callback de admissão. O único chamador de produção localizado fornece o callback. A busca por colaborador e dia quando falta a célula por PK já existia. `app/chamados/reconciliador.py:1706` · `app/chamados/reconciliador.py:1878` · `app/chamados/reconciliador.py:2135` · `app/ponto/services/lastro.py:392` · `app/ponto/services/lastro.py:423` · `app/chamados/models.py:3890`
- O diff fornecido tem zero hunks no motor, exportador, `fechamento.py`, `GUARDA_COMPETENCIA`, `core/juizes.py` e migrations. Há alcance **indireto** sobre competência exportada pelo veto K6 da retenção e pela entrega ao escritor mensal existente. Não identifiquei segundo escritor do gravado nem segundo juiz de competência. O seletor duplicado de pendência está no bloqueio 3. `x_diff_c77_c82.patch:1` · `x_aval_0830.txt:1` · `app/chamados/services/fio.py:1642` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:2055` · `app/ponto/services/fechamento.py:39`

## 3. Quem escreve e quem lê

| Campo ou valor | Origem, leitores e significado |
|---|---|
| `celula_id`, `colaborador_id`, `data` e `politica_lavra` | A porta emite o PK inteiro, o dono e o dia da célula, repetido em ISO no JSON. A fila confronta os dois pares, o alias/schema e a identidade da foto. Fábrica e ponta recebem apenas o lote admitido. O despertar recebe a FK e `data_evento` da pergunta ou o dia forte do chamado. Na retenção, o juiz exclui o dia civil da conversa e distingue o dia de turno. `app/escala/models.py:1872` · `app/ponto/portas/celula.py:1172` · `app/chamados/reconciliador.py:1860` · `app/chamados/reconciliador.py:1912` · `app/chamados/models.py:3847` · `app/chamados/juizes.py:90` · `app/chamados/juizes.py:351` |
| `veredito`, `veredito_via`, `ata`, `dna`, `trabalha` e carimbos da foto | Lavra e cartório escrevem veredito, via, ata e os instantes de veredito e julgamento. Geração, regeneração e edição escrevem a grade e seus carimbos. `acordar_celulas` e `identidade_da_lavra` compartilham a projeção, e emissão e consumo usam o mesmo hash. A função normaliza instantes com fuso para UTC. O selo fixa o hash e testa a leitura pelas duas chaves. Lastro lê a ata para o marco do dia do fato. `app/ponto/portas/celula.py:388` · `app/ponto/portas/celula.py:803` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1504` · `app/ponto/portas/celula.py:1610` · `app/chamados/models.py:3886` · `app/ponto/services/lastro.py:430` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:28` |
| `criado_em`, `processado_em`, `tentativas`, `erro`, `recalculado_em` | O ORM carimba a criação. O consumidor grava baixa ou diagnóstico, e a etapa mensal carimba `recalculado_em` após o efeito ou veto aceito. A rodada compara instantes com o corte, retry conta tentativas inteiras e o comando lê o placar e o estoque morto. Falha na própria resolução da identidade ganha a saída por placar descrita acima. Selo específico dessa falha [nao verificado]. `app/escala/models.py:1875` · `app/chamados/reconciliador.py:1706` · `app/chamados/reconciliador.py:1753` · `app/chamados/reconciliador.py:1873` · `app/chamados/reconciliador.py:2091` · `app/chamados/management/commands/consumir_eventos_celula.py:63` |
| `publicacao`, `estrito`, `despachar`, `origem_lavra`, `competencia`, `invalidar` | A porta escreve o envelope a partir da frota e da unidade. A admissão lê `publicacao`, o contexto de efeito lê `estrito` e `despachar`, e `_entregar_relavra` usa o PK da origem e `[mês, ano]` para identificar a entrega. A etapa mensal lê `invalidar` e, na relavra, volta a decidir a competência pela data do fato e pela janela da empresa. A divergência nova de significado está em `publicacao`, no bloqueio 1. `app/ponto/portas/celula.py:1182` · `app/ponto/portas/celula.py:1230` · `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:137` · `app/chamados/reconciliador.py:2014` · `app/ponto/services/fechamento.py:2048` |

**MENOS-E-MAIS.** O isolamento de retry usa o outbox existente e se aplica a qualquer foto. Não encontrei regra nova por cadastro, feriado, intervalo ou CCT. A exceção de trilha para a pergunta fora da unidade e o seletor duplicado são os acréscimos a retirar pelos bloqueios 2 e 3. O aval do intervalo reserva esse casuísmo à validação no cadastro e à lista para o DP. `x_aval_menos_e_mais.txt:1` · `app/docs/CORTES.md:628` · `app/chamados/reconciliador.py:849` · `app/chamados/reconciliador.py:1799` · `app/chamados/reconciliador.py:1824`

## 4. Assertes e mutantes

Os assertes novos de A/B pegam isolamento, tentativa, baixa e entrega à fábrica e à ponta. Os de órfãs e OS6 pegam rollback do carimbo e dos eventos, e o selo do relógio confere o mesmo instante na seleção e na baixa. No JV3, `celula_id=cel.pk` corresponde ao modelo, e a fixture de TI mantém a asserção de negócio no carimbo. O RED do JV3 por asserção fica [nao verificado]. O C20 verifica a foto persistida e o fecho, mas deixou de testar `publicacao`. O ajuste de contagem do dublê e o censo da retenção verificam estrutura. `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:233` · `app/chamados/tests/test_orfas_nao_morre_na_guarda_da_porta.py:153` · `app/ponto/tests/test_os6_turno_aberto_saida.py:656` · `app/chamados/tests/test_os6_relogio_memoria.py:657` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:126` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158` · `app/chamados/tests/test_c20_juiz3_outbox.py:295` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:38`

Rodei **14 testes em memória, todos verdes**, e os cinco mutantes abaixo passaram pelos mesmos 14. Retirar a checagem antecipada da origem esgotada derrubou o teste A/B por asserção. Sobrevivência na inteira e no ORM [nao verificado]. `app/chamados/tests/e4_apoio.py:72` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:27` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:109` · `app/chamados/tests/test_os6_relogio_memoria.py:614`

| Arquivo e linha | De → para | Caso que distingue |
|---|---|---|
| `app/chamados/reconciliador.py:121` | `>= MAX_TENTATIVAS_EVENTO` → `== MAX_TENTATIVAS_EVENTO` | Origem legada acima do teto. |
| `app/chamados/reconciliador.py:96` | `pedido_recalculo__politica_lavra__alias=alias` → remover filtro | Origem esgotada com alias incorreto só no JSON. |
| `app/chamados/reconciliador.py:100` | `pedido_recalculo__politica_lavra__dia=celula.data.isoformat()` → remover filtro | Origem esgotada com dia incorreto só no JSON. |
| `app/chamados/reconciliador.py:1800` | `criado_em__lte=agora` → remover filtro na releitura | Segundo evento da mesma célula chega depois do corte. |
| `app/chamados/reconciliador.py:1873` | `if identidade_da_conexao(using) != banco:` → `if False:` | Schema muda depois do efeito e antes da baixa. |

## 5. FILA, opus final e pouso [nao verificado]

**FILA.** O defeito de feriado com célula prévia segue pelo dono previsto no aval sem motor. O dono registrado [nao verificado]. Também é anterior ao diff a conversão de erro em zero na invalidação mensal. A proteção do consumidor para zero com carimbo vigente fora da guarda segue no hash e o dublê cobre a distinção. `x_aval_0830.txt:1` · `app/ponto/motor_calculo_v2.py:2732` · `app/ponto/services/fechamento.py:2139` · `app/chamados/reconciliador.py:2068` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:448`

**Para opus final**, faltam as curas acima, a triagem conferida pelo Code, os REDs de negócio contra c42 e do JV3 por asserção, a atribuição dos mutantes e o censo da candidata. Faltam ainda o recibo completo da inteira, a bateria L-114 e a medida C8 nos dois tetos vigentes, **254 e 318**, para a árvore corrigida. O opus final vem depois da inteira verde. `x_verif_c78.md:47` · `x_c82.md:5` · `CLAUDE.md:22` · `CLAUDE.md:154` · `.claude/skills/cura-e-selos/SKILL.md:35` · `app/docs/LEIS.md:154` · `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254`

**Para pouso**, falta opus aprovando a árvore candidata, suite de pouso e situação do B3 confirmada para o merge. O `RELATO` registra B3 restrito ao merge e condicionado a novo opus. Pauta DP por dono e rubrica da 11, reversão preservando pendências e hashes do gravado e do TXT da 09 [nao verificado]. O corte ESPELHO-ONLINE dispensa impacto antecipado como portão do pouso para competência fora da guarda e prevê a lista no ato. A competência guardada segue a regra de `!`. `app/docs/RELATO.md:47` · `app/docs/CORTES.md:638` · `app/docs/CORTES.md:663` · `app/docs/LEIS.md:156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`

**Não lidos nesta Parte B:** ordem entre leitura da ata e admissão no lastro, e falha ao persistir o diagnóstico no dreno, ambos atribuídos à outra leitura. `app/ponto/services/lastro.py:433` · `app/chamados/reconciliador.py:1894`

## 12/12 11:26 · sessao 607165a7b3ca · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: alinhar as exceções ao aval, corrigir o escape de HPD no Plano e rodar o RED-CERTO em Django | onde: app/escala/models.py:582 · app/escala/models.py:686 · app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:134

Os sete blobs alterados conferem com os pós-imagem do diff c26. A view e o template de Pendências também conferem com os hashes restaurados no delta. A associação Git da cópia ao commit `ce0e9a4fdbf17c8a93ab04db87c5c0b06e8d6c95` fica [nao verificado]. `x_diff_base_c26.patch:1` · `x_delta_c25_c26.patch:1`

### 1. O corte do laço e o que ficou em Pendências

O laço mandou retirar o aviso semanal por colaborador e deslocar a lista para o GET existente do Plano de Escalas, restrita ao DP e com vigência pela porta canônica. Os avais mantiveram a trava no cadastro e pediram a retirada de pauta, reacendimento e fecho local, com zero alteração na fábrica. A c26 cumpre a retirada e a mudança de tela. A trava de 60 já existia na base. O diff reaproveita suas violações para montar o quadro. `x_laco_c25_r.md:5` · `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/escala/views.py:121` · `app/escala/models.py:577` · `x_diff_base_c26.patch:1`

Em relação à base, Pendências recupera a view e o HTML originais. Continuam o ranking, o universo, as sugestões, os contatos e os retidos da folha. Em `pendencias.py` sobra a projeção importada pelo Plano, com dispensa de indenizável e descarte silencioso do tipo quando o HPD levanta `ValidationError`. Sumiram tanto o `CADASTRO_ILEGIVEL` por pessoa quanto o aviso de HPD ilegível por tipo da c25. A orientação para conferir SDF é a sobra visível. Faltam as exceções no `save()` e a identificação cadastral de SDF. A primeira linha no contrato da ABRANGÊNCIA e o registro da decisão no RELATO ficam [nao verificado]. `app/relatorios/views_pend.py:14` · `app/relatorios/views_pend.py:75` · `app/templates/relatorios/pendencias_cadastro.html:23` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:36` · `x_delta_c25_c26.patch:1` · `x_aval_1615.txt:1`

### 2. O que ainda derruba cada GET

- **Pendências de Cadastro.** O caso da c25 permanece pelo caminho da base. Para um ativo sem agregado, isenção ou rótulo de régua, `universo_empresa` escolhe o último vínculo `ativa=True`. Em dia da janela até ontem sem célula nem folga explícita, o semanal `'0,1,'` chega a `int('')`. Uma geradora legível no dia de hoje deixa essa janela exposta. As outras duas rotas também continuam: a sugestão, quando a natureza é sugerível e o diagnóstico percorre um dia sem célula, e os retidos, quando a classificação de um mensal com zero horas e pelo menos duas batidas chega ao dia ilegível antes de encontrar previsto positivo. `x_verif_c25_r.md:7` · `app/relatorios/views_pend.py:26` · `app/escala/services/furos_diarios.py:289` · `app/escala/models.py:1097` · `app/escala/models.py:1322` · `app/escala/models.py:825` · `app/relatorios/pendencias.py:65` · `app/escala/regua_defesa.py:143` · `app/relatorios/views_pend.py:59` · `app/folha/export.py:1016` · `app/folha/export.py:1058` · `app/escala/utils.py:2421`
- **Quadro do Plano.** A projeção prescinde do CSV semanal e da célula geradora. HPD com chave `7`, horário comum inválido, falta de `hi` ou `hf` ou só uma ponta da pausa gera `ValidationError` e some inteiro do quadro, inclusive eventual violação do padrão. Já um componente de hora numericamente grande demais, como `2147483648:00` no `hi` de um HPD legado elegível, produz `OverflowError` na conversão para `datetime.time`. A exceção atravessa as duas capturas e interrompe a view antes do `render`. Confirmei essa propagação nas funções da cópia extraídas em memória. GET Django integral e ocorrência em produção [nao verificado]. `app/escala/views.py:123` · `app/escala/models.py:214` · `app/escala/models.py:668` · `app/relatorios/pendencias.py:148` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:228`
- **Listagem original do Plano.** Há ainda um caminho anterior ao diff para qualquer leitor do Plano. Um tipo filho semanal com horários distintos e CSV como `'0,7'` passa pela conversão para inteiros. O `f.nome_canonico` do atributo `data-nome` tenta indexar `_WD[7]` e levanta `IndexError`. Confirmei o erro no método extraído em memória. A vírgula final é tolerada por esse formatador. `app/templates/escala/tipos_lista.html:110` · `app/escala/models.py:386` · `app/escala/models.py:393` · `app/escala/models.py:416` · `app/escala/models.py:453`

### 3. Quem vê e o que ganha

A rota exige login e `ver_escalas`. O quadro exige também `tem_perfil(user, 'dp')`, isto é, competência `dp` ou seu alias `dp_rh` via grupo de setor ativo. Supervisão acumulada com DP passa. `is_staff`, RH, TI ou superusuário, por si, ficam de fora do quadro. Em relação à base, o DP habilitado ganha o quadro e os demais leitores conservam a listagem original. Frente à c25, o staff perde os avisos adicionados a Pendências. A edição exige `editavel` e `rbac_editar_escalas`, permissão que a semeadura padrão do DP deixa de fora e que a fixture concede explicitamente. `app/escala/urls.py:12` · `app/escala/views.py:83` · `app/escala/views.py:121` · `app/colaboradores/mixins.py:78` · `app/colaboradores/mixins.py:126` · `app/colaboradores/mixins.py:184` · `app/colaboradores/mixins.py:322` · `app/colaboradores/mixins.py:363` · `app/templates/escala/tipos_lista.html:48` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:96` · `x_delta_c25_c26.patch:1`

### 4. O que entra no quadro

- Entra uma linha por tipo com pelo menos um vínculo que começou até hoje e termina hoje ou depois, ou está aberto e ativo. Vencido, futuro e inativo sem fim ficam fora. Inativo com fim declarado entra se cobrir hoje. A consulta inclui todos os tipos candidatos, inclusive os de vínculos sobrepostos, sem filtro de empresa, posto ou situação do colaborador na view. `app/escala/views.py:123` · `app/escala/alimentacao.py:207` · `app/escala/alimentacao.py:227` · `app/escala/alimentacao.py:281`
- Entram ocorrências do padrão e de cada HPD com piso 60 e pausa declarada abaixo dele. Piso 15 e indenizável ficam fora. A data serve só à vigência. Feriado, sábado ou domingo de consulta não suspendem o quadro, e HPD de sábado ou domingo pode aparecer em qualquer data de consulta. O juiz também aceita a chave `'00'` e o quadro a mostra como `Seg`, enquanto o leitor diário procura `'0'` ou `0`. `app/escala/views.py:122` · `app/escala/models.py:224` · `app/escala/models.py:386` · `app/escala/models.py:577` · `app/escala/models.py:677` · `app/relatorios/pendencias.py:135`
- A exceção **SDF está escrita nos avais**. A autoridade cadastral para reconhecer um SDF nesta regra está [nao verificado]. O BACKLOG descreve SDF como padrão de dias do próprio ciclo semanal e registra um cadastro proposto para outra pergunta, a de feriado. Aqui SDF pode aparecer no quadro e recebe apenas a instrução de conferência manual. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1747` · `app/templates/escala/tipos_lista.html:36` · `app/relatorios/pendencias.py:148`

### 5. Escritores, leitores e relógio

| Campo ou valor | Quem escreve e quem lê |
|---|---|
| Horários do turno e primeiro par, duração e HPD | Wizard → `salvar_tipo` → `TipoEscala.save()`. Admin também salva pela porta do cadastro. O `save()` deriva `intervalo_modo` antes de validar. O juiz lê esses dados e o quadro lê o modo gravado. Marcos, DNA e ata têm leitores próprios. `app/escala/views_wizard.py:18` · `app/escala/services/cadastro_tipo.py:207` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:11` · `app/escala/models.py:782` · `app/escala/models.py:596` · `app/ponto/management/commands/gerar_celulas.py:85` |
| `intervalo_indenizavel`, `codigo`, `descricao`, `editavel` e PK | A flag nasce `False` e pode ser gravada pelo admin. A projeção usa a flag e o juiz de batida também a expõe. O cadastro preenche descrição e editabilidade, o `save()` gera código quando preciso e a persistência atribui a identidade do tipo. O template lê código, descrição, PK e editabilidade. `app/escala/models.py:108` · `app/escala/models.py:753` · `app/escala/services/cadastro_tipo.py:177` · `app/escala/services/cadastro_tipo.py:376` · `app/ponto/juiz_batida.py:425` · `app/templates/escala/tipos_lista.html:41` |
| FK do tipo, `data_inicio`, `data_fim`, `ativa` | A porta de vínculo cria, reaproveita e encerra. O predicado canônico lê as datas e a flag. O `IN` usa a FK para selecionar os tipos. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/services/vinculo.py:841` · `app/escala/alimentacao.py:227` · `app/escala/views.py:123` |
| Competência, grupo, `ativo` e permissões | Gestão de usuários e setores grava vínculo, competência e ativação. O signal cria e semeia o grupo. O quadro de permissões altera o RBAC do grupo. Os leitores são a guarda da rota, `tem_perfil` e a condição do link. `app/core/views_usuarios.py:191` · `app/core/views_usuarios.py:239` · `app/core/views_usuarios.py:375` · `app/colaboradores/signals.py:24` · `app/core/views_quadro.py:40` · `app/colaboradores/mixins.py:139` · `app/colaboradores/mixins.py:322` · `app/templates/escala/tipos_lista.html:50` |
| Jornada, pausa declarada, piso, mensagem e contexto | O modelo calcula em memória. A validação usa a primeira mensagem. A projeção monta `tipo` e `ocorrencias`, a view põe no contexto e o HTML exibe. O GET do quadro faz zero gravações persistentes. `app/escala/models.py:577` · `app/relatorios/pendencias.py:135` · `app/escala/views.py:127` · `app/templates/escala/tipos_lista.html:30` |

**Sim para a vigência do quadro.** A view lê `timezone.localdate()` uma vez, no ramo DP, com `America/Sao_Paulo` na configuração base. Pendências, restaurada, lê a data em `_base`, de novo em `ranking_colabs` e ao chamar `com_direcao`. O carimbo usa `localtime()`. `app/escala/views.py:121` · `app/config/settings/base.py:94` · `app/relatorios/views_pend.py:20` · `app/relatorios/views_pend.py:43` · `app/relatorios/views_pend.py:79` · `app/escala/services/furos_diarios.py:167`

### 6. Recusa no cadastro e edição do legado

A trava aplica 60 acima de 360 minutos brutos e 15 acima de 240 até 360. Mede pelos marcos, em minutos, com virada à meia-noite. Marcos iguais dão zero nesse juiz. O padrão em duração compara inclusive zero. HPD sem par de pausa e padrão fixo sem par completo passam pelo teste de piso sem comparação. O segundo par fica fora da conta do piso, e a redação arredonda a jornada para baixo em horas inteiras. O `clean()` também aplica as guardas de semanal, forma do HPD, janela no turno e hierarquia. Portanto, a equivalência integral com a CLT e a CCT aplicável fica [nao verificado]. A divergência com o aval é verificável: o piso recusa também o indenizável e o SDF quando a pausa declarada cai abaixo dele. `app/escala/models.py:17` · `app/escala/models.py:347` · `app/escala/models.py:577` · `app/escala/models.py:638` · `app/escala/models.py:668` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:28` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:62` · `x_aval_1615.txt:1`

O legado editável abre com a permissão do wizard. Se a violação persistir, até uma edição de outro campo falha antes da gravação e o wizard devolve o motivo. Ao corrigir e passar pelas demais guardas, o `save()` grava e a edição segue pela regeneração existente. O aval cita a 157 e os testes usam uma 157 sintética. Vigência, cadastro e exibição da 157 real [nao verificado]. `app/escala/views_wizard.py:64` · `app/escala/views_wizard.py:98` · `app/escala/models.py:790` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:146` · `x_aval_1615.txt:1`

### 7. Juiz e custo

Há uma tabela de pisos e um gerador de violações. A tela filtra `piso == 60` e formata as ocorrências. A seleção reutiliza o predicado de cobertura e lista todos os candidatos. A eleição da geradora continua sendo outra pergunta, feita pelo leitor por colaborador-dia. O diff acrescenta o quadro e a projeção, sem mecanismo de pauta ou fecho. `app/escala/models.py:6` · `app/escala/models.py:577` · `app/relatorios/pendencias.py:135` · `app/escala/alimentacao.py:227` · `app/escala/alimentacao.py:281` · `x_diff_base_c26.patch:1`

O quadro custa **uma consulta de tipos com subconsulta SQL de vínculos**, sem consulta por vínculo ou ocorrência. A guarda pode consultar os setores uma vez se o cache do request estiver frio. O banco ainda precisa resolver o conjunto de vínculos e o Python percorre os tipos retornados e seus HPDs. O GET completo já tem consultas de variantes e contagens por raiz no HTML original. Plano de execução, tempo e total de queries medidos [nao verificado]. `app/escala/views.py:89` · `app/escala/views.py:123` · `app/colaboradores/mixins.py:136` · `app/relatorios/pendencias.py:148` · `app/templates/escala/tipos_lista.html:95` · `app/templates/escala/tipos_lista.html:110`

### 8. Folha e competência exportada

Para os mesmos dados, o diff muda **zero valores diretamente**. O motor segue lendo o previsto, com bruto como reserva e perfil quando configurado. O TXT segue pela apuração, classificação, montagem e registro da exportação. Uma correção humana pode alterar células e insumos de uma apuração posterior pela regeneração e invalidação mensal existentes, sujeitas à guarda aplicável. Diferença de rubrica, valor ou hash de TXT em produção [nao verificado]. `x_diff_base_c26.patch:1` · `app/ponto/motor_calculo_v2.py:2058` · `app/folha/views.py:181` · `app/folha/views.py:237` · `app/folha/views.py:266` · `app/escala/services/cadastro_tipo.py:334` · `app/ponto/portas/celula.py:332` · `app/docs/LEIS.md:156`

### 9. Mutantes, relógio dos testes e RED-CERTO [nao verificado]

**Sobrevive ao diff omitir as ocorrências HPD de sábado e domingo na projeção.** Os seis testes puros extraídos passaram com e sem o filtro. Num sábado de 9 h com 30 min de pausa, a c26 devolveu `('Sab', 30, 60)` e o mutante devolveu lista vazia. Os casos do GET usam HPD de segunda e terça ou a chave inválida `7`. Outro sobrevivente por inspeção é adicionar `data_inicio__lt=hoje` ao quadro, pois todos os vínculos cuja inclusão é exigida começam antes de `HOJE`. O mutante da c25 que omitia `Padrão` quando existe HPD válido agora é coberto, assim como o truncamento que perdia a terça. `app/relatorios/pendencias.py:135` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:18` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:126` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:146` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:228`

Os testes novos do Plano chamam a rota com o cliente Django e fixam `localdate`. O patch global devolve a mesma data até se houver uma segunda leitura, e o teste não conta chamadas. O ensaio da entrega usou ORM simulado e render parcial. Nesta cópia, a importação de `django.core` falhou. Os testes de `save()` são regressões da trava já existente na base. O RED novo é a ausência do quadro no GET anterior. Suíte Django, mutação integrada e RED-CERTO ficam [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:4` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:134` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `x_diff_base_c26.patch:1` · `x_c26_r.md:9`

## 12/12 11:25 · sessao 07f6c1bf7560 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs e mutantes, rodar a bateria de host e passar ao Opus | onde: bin/tests/test_selo_nao_nasce_vazio.sh:29

1. **Índice.** Corrompi o índice usado por cada `git ls-files` separadamente. Na base, o Git saiu 128, o plantio passou e o selo saiu 0. Com a cura, cada leitura sai 1 e identifica a varredura que falhou. Trocar a guarda de qualquer uma por `|| :` devolveu o falso verde no caso correspondente. `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/tests/test_selo_nao_nasce_vazio.sh:43` `bin/tests/test_selo_nao_nasce_vazio.sh:72`
2. **Pouso.** Forcei `cp` a sair 37 sem mensagem em nove preparos. Na base, o selo saía 1 sem identificar a cópia. Com a cura, cada falha sai 1 e nomeia o preparo. Em cada mutante, restaurei só o `exit 1` ou `return 1` anterior, e a injeção naquela cópia reprovou pela falta do diagnóstico. `bin/tests/test_suite_pouso_na_pista.sh:25` `bin/tests/test_suite_pouso_na_pista.sh:51` `bin/tests/test_suite_pouso_na_pista.sh:357` `bin/tests/test_suite_pouso_na_pista.sh:805` `bin/tests/test_suite_pouso_na_pista.sh:974` `bin/tests/test_suite_pouso_na_pista.sh:979` `bin/tests/test_suite_pouso_na_pista.sh:1001` `bin/tests/test_suite_pouso_na_pista.sh:1012` `bin/tests/test_suite_pouso_na_pista.sh:1021`
3. **Furo.** O selo da base deixou passar os três mutantes que pulavam, respectivamente, a empresa 2, 3 ou 4 na leitura dos carimbos. Antes de gravar o caso novo, confirmei que cada ausência correspondente derrubava o mutante com chamada indevida e sem `ALARME`. Com os três carimbos exigidos, cada ausência isolada deu rc 2, alarme de um carimbo faltante e zero chamadas. Rodei em cópia descartável, com os caminhos de log renomeados para evitar arquivos ignorados. `bin/encadeado.sh:89` `bin/tests/test_furo_encadeado_ao_cartorio.sh:105`

O diff ficou nos três selos, com os casos e asserts anteriores preservados. `bash -n` e `git diff --check` passaram. O selo de pouso completo passou com dublês em **283,9 s**, com **53 casos e 65 mutantes anteriores**. O lançador e o teto de **300 s** foram preservados. `bin/tests/test_suite_pouso_na_pista.sh:1013` `bin/tests/test_suite_pouso_na_pista.sh:1018` `bin/suite_impacto_host.sh:13`

Índice completo da candidata, bateria de host sob `bwrap` e suíte inteira da candidata **[nao verificado]**. `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/suite_impacto_host.sh:47`

## 12/12 11:19 · sessao 802761d4abed · LIMPEZA-2-ALARME-1212-0850 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o veto do alarme de sessão e baixar as referências vigentes | onde: bin/tests/test_fabricante_seco.sh:170, bin/disjuntor.py:64, app/docs/TICKETS.md:611

## BLOQUEIO — os quatro itens da c4

| Item da c4 | Veredito na c5 |
|---|---|
| PARADA dizia que CLEAR e COTA param a sessão incondicionalmente | **Curado.** A lei remete às duas portas condicionais do Stop e limita a regra da fila toda estacionada ao `PAREI !` comum. O hash da linha nova consta no `.ref`. `CLAUDE.md:178`, `bin/hook_stop_fila1.py:1871–1903`, `bin/tests/claude_md_linhas.ref:810` |
| Referências vigentes ao alarme retirado | **Aberto.** A docstring de `_responde_parei_b3` foi corrigida, mas a docstring de módulo ainda apresenta o alarme como leitor do censo. O279 ainda manda chamar `_tem_parei` e o ticket ainda está **em voo**. O LAÇO destinou as baixas dos dois registros de `app/docs/` ao commit do pouso. `bin/disjuntor.py:62–64,2102–2109`, `app/docs/BACKLOG.md:1749`, `app/docs/TICKETS.md:611`, `x_laco_c4.md:27,33` |
| Veto migrado no fabricante | **Aberto.** As formas mínimas pedidas pelo LAÇO para `alarme_sem_fatia.sh` ganharam casos, assim como a falha de leitura do host no modo exigido. O veto ainda deixa passar uma chamada literal a `alarme_sessao_ociosa.py`, o alvo do corte. A troca do reconhecedor também introduziu regressões, descritas abaixo. `bin/tests/test_fabricante_seco.sh:170–180,187–211,380–435`, `app/docs/LAPIDES.md:980–985` |
| Queda seletiva contava como mordida no selo do disco | **Saiu do escopo.** O LAÇO levou a ampliação do disco e do B3 para a fila. A c5 retirou o oráculo novo do `main` junto com os mutantes correspondentes. As asserções anteriores do juiz do disco continuam na cópia. `x_laco_c4.md:3,38`, `bin/tests/test_disco_estado.sh:553–569,638–680`, `bin/tests/test_b3_solta_sozinho.sh:513–535,2036–2043` |

### Veto e crontab do host

- **Chamada que passa.** O reconhecedor aceitou em memória a forma canônica `cron_run.sh alarme_sessao_ociosa.py - '/copia/bin/alarme_sessao_ociosa.py'`. Ele abre o comando do runner, mas só compara o nome com `alarme_sem_fatia` e `alarme_sem_fatia.sh`. Para o alarme antigo, `env -i sh ./alarme_sem_fatia.sh` também passa, porque `-i` vira o nome do comando. O veto textual de cron da c4 acusava esse literal. `app/config/crons.py:1625–1632`, `bin/cron_run.sh:4–11`, `bin/tests/test_fabricante_seco.sh:170–180,187–211`, `bin/tests/test_fabricante_seco.sh:176–197` na c4.
- **Texto inocente que reprova.** Em `bin/`, a linha `./alarme_sem_fatia.sh` como corpo de um `cat <<'TEXTO'` é acusada como execução. Reproduzi em memória. A varredura analisa cada linha separadamente e perde o contexto do heredoc. Já o `echo` literal dos casos novos fica verde. `bin/tests/test_fabricante_seco.sh:214–246,289–297,391–394,403–424`
- **No host, o vermelho é esperado antes do pouso se a linha ainda estiver instalada e o veto reconhecer o alarme certo.** Uma chamada reconhecida reprova nos dois modos. O `1` acrescenta a exigência de que `crontab -l` tenha sucesso. Os dois anexos terminam em `OK`, resultado compatível com a linha de sessão passar pelo reconhecedor. Renderizei a cópia em memória e obtive **104 entradas, zero dos dois alarmes**. A linha instalada hoje, o backup e o diff D1 com uma única remoção ficam **[nao verificado]**. `x_selo_modo0.log:7`, `x_selo_modo1.log:7`, `bin/tests/test_fabricante_seco.sh:326–351,438–442`, `app/config/crons.py:2024–2030,2104–2105`, `x_laco_c4.md:47`

## O que `CLAUDE.md:178` descreve

| Forma | Função e efeito |
|---|---|
| `PAREI: ! CLEAR` | `_eh_clear` reconhece a forma e `_estacionadas` a exclui. `_orcamento_travado`, chamado por `_orcamento_contido`, pede a primeira declaração útil, disparo ativo, handoff no prazo e `_guarda_clear` livre de DIFF/apply e agente sem entrega. Sem operador, a porta pede aviso. Na contingência de orçamento quebrado, `_orcamento_contido` exige handoff recente, operador presente e a mesma guarda. `bin/hook_stop_fila1.py:464–472,1186–1187,1274–1284,1445–1459,1502–1555,1650–1681,1764–1767,1884–1892` |
| `PAREI: ! COTA` | `_eh_cota` reconhece a forma para exclusão em `_estacionadas`. `_disjuntor_contido('b4', …)` chama `disjuntor.b4_stop`, que só libera com ESCADA na última fala humana, DIFF/apply livre e handoff que alcance o carimbo da ESCADA. Percentual de cota só avisa. `bin/hook_stop_fila1.py:1196–1199,1687–1700,1764–1767,1871–1883`, `bin/disjuntor.py:2786–2809,2820–2840` |
| `SONDA` | `_estacionadas` exclui o `PAREI` que contém o token `SONDA`, em qualquer caixa, inclusive depois de `\|`. Para o `PAREI !` comum, a busca pelo ID da obra usa o trecho anterior ao primeiro `\|`. `bin/hook_stop_fila1.py:1760–1776` |
| `lei:` | `_estacionadas` chama `disjuntor._pergunta_b3`, que lê o primeiro token depois de `lei:`. `_casa_id_inteiro` casa o ID com a lista andável. `_relato_parou` exige pelo menos uma obra em `!` e nenhuma despachável, então uma fila toda em `lei:` sozinha fica fora dessa liberação. `bin/disjuntor.py:1051–1063`, `bin/hook_stop_fila1.py:118–125,1769–1801` |
| `RESPONDIDA por` | `_estacionadas` pula a linha inteira antes de julgar `PAREI:` ou `lei:`. `_despachaveis` volta a incluir a obra se ela estiver andável e sem outra trava vigente. `_responde_parei_b3` escreve a forma com `antes:`, e `rc_sem_colher.ociosas` consulta o mesmo juiz. `bin/hook_stop_fila1.py:1760–1784`, `bin/disjuntor.py:2122–2135`, `bin/rc_sem_colher.py:799–818` |

## FILA — cobertura e referências restantes

- **Provas removidas.** O delta devolve disco e B3 à cobertura anterior às ampliações da c4. No disco, continuam a prova do handoff e a do juiz para outras travas ou obra livre. Saem a prova específica do ID `DISCO-VIGIA` andável e as quatro decisões pelo `main`. No B3, continuam marcação, preservação da outra obra e do histórico, idempotência e o caso genérico que volta a despachar uma obra respondida. Sai a integração em que a recém-respondida pelo rearme é a única andável. Nenhuma perda de prova anterior ficou demonstrada pelo delta. A comparação direta com a **main de hoje** fica **[nao verificado]**. `x_laco_c4.md:3,38`, `bin/tests/test_disco_estado.sh:553–583`, `bin/tests/test_b3_solta_sozinho.sh:513–535`, `bin/tests/test_parei_estaciona_so_a_obra.sh:112–127`
- **Imprecisões anteriores da PARADA.** `linhas_do_topo` encerra em `# RELATO` depois de uma linha útil. Dois cabeçalhos consecutivos antes de conteúdo passam pelo recorte. `ESPERANDO` aceita `pid=`, `arquivo=` ou ambos. A docstring do disco ainda promete que a linha jamais devolve o turno. Esses itens ficam na fila de PARADA e instrumento. `CLAUDE.md:178–179`, `bin/hook_stop_fila1.py:555–569,925–947`, `bin/disco_estado.py:27–33`, `x_laco_c4.md:20,38`
- **Quem ainda cita o alarme.** Além das referências vigentes acima, `disjuntor.py` conserva a menção histórica no comentário do rearme. O aval VERMELHO-DE-BASE ainda nomeia o selo apagado e recebe a nota no pouso. A pendência de cron espera D1. A lápide, o comentário do render, a trava A, O46/O91, FABRICANTE, o ticket ESTEIRA-SECA, o aval de O279 e os RELATOs guardam o registro histórico. `bin/disjuntor.py:2181–2184`, `app/docs/PROMPTS.md:1232,3613`, `app/docs/PENDENTES_RONALD.json:507–514`, `app/docs/LAPIDES.md:980–985`, `app/config/crons.py:332–340`, `app/core/esteira_vigia.py:509–513`, `app/core/tests/test_vigia_trava_a_com_fabricante_desligado.py:4–8`, `app/docs/BACKLOG.md:1496,1560`, `app/docs/FABRICANTE.md:92`, `app/docs/TICKETS.md:596`, `app/docs/RELATO.md:790,4203`, `app/docs/RELATO-ARQUIVO.md:10013`
- **Usos com função atual.** O medidor remove a chave de sessão e as duas fixtures provam as origens separadas. O selo do fabricante continua chamando o alarme de fatia com `--estado`. O script de fatia ainda aparece na lista de ferramentas do handoff e em comentários da régua e do teste de status literal. `bin/crons_duracao.py:113–119`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `bin/tests/test_fabricante_seco.sh:115–158`, `bin/alarme_sem_fatia.sh:11–13`, `app/docs/HANDOFF_SESSAO.md:73–79`, `bin/regua_tickets.sh:63`, `app/chamados/tests/test_contract_status_literal.py:15`

### Cinco mutantes que passariam pelos casos atuais

1. **BLOQUEIO —** reinserir a chamada literal do alarme de sessão na entrada do cron. A forma canônica passou no reconhecedor em memória. `bin/tests/test_fabricante_seco.sh:170–180,187–211,299–318`
2. **FILA — `stop_main`.** Liberar por PAREI se qualquer linha do topo mencionar `DISCO-VIGIA`. Em memória, os dois motivos esperados de AVISO viraram PAREI. `bin/hook_stop_fila1.py:1900–1903,1962–1967`, `bin/tests/test_disco_estado.sh:553–569`
3. **FILA — `stop_main_id`.** Liberar por PAREI se `DISCO-VIGIA` estiver em `_est`. Em memória, só mudou a decisão com disco estacionado e outra obra livre. `bin/hook_stop_fila1.py:1900–1903`, `bin/tests/test_disco_estado.sh:553–569`
4. **FILA — `rearma-antes-vale`.** Reinterpretar o `antes:` de `RESPONDIDA por REARMA B3`. Em memória, o controle com só `OBRA-Y` continuou igual. Com só `OBRA-X` respondida, o mutante a estacionou e devolveu o turno. `bin/hook_stop_fila1.py:1760–1801`, `bin/tests/test_b3_solta_sozinho.sh:514–535`
5. **FILA —** manter a chamada a `ev._viva` e descartar seu resultado. A guarda textual continua passando e os três casos atuais usam apenas reimpressão e carimbos `rc=0` ou `rc=1`, sem uma fatia viva. `bin/alarme_sem_fatia.sh:57–80`, `bin/tests/test_fabricante_seco.sh:121–158`

## 12/12 11:18 · sessao cfd83d929fa4 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar o RED-CERTO no Django e encaminhar ao opus verificador | onde: app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:134

O quadro de intervalos abaixo de 60 minutos está no GET existente do **Plano de Escalas**, restrito a usuários com competência DP em setor ativo. A view lê a data uma vez, usa `q_vinculo_cobre_a_data` e seleciona cada tipo uma vez. A projeção consome as ocorrências do juiz do cadastro. `app/escala/views.py:120` · `app/colaboradores/mixins.py:126` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/pendencias.py:135`

A view e o template de Pendências voltaram byte a byte à base `7f73a7391`. Em `pendencias.py` sobraram apenas a projeção reaproveitada pelo Plano, a dispensa do indenizável e a captura de `ValidationError` já existente para HPD ilegível. O aviso semanal por colaborador saiu. `escala/models.py` coincide byte a byte com a c25. A autoridade cadastral para a exceção SDF segue [nao verificado]. `app/relatorios/views_pend.py:75` · `app/templates/relatorios/pendencias_cadastro.html:20` · `app/relatorios/pendencias.py:135` · `app/escala/models.py:577`

**RED e mutantes**

Os testes foram escritos antes da mudança e chamam o GET real com data fixa, sem dublar a view. A tentativa de execução parou na importação de `django.contrib` e `django.core`. No ensaio auxiliar em memória, com ORM simulado e renderização parcial, os nove casos do quadro falharam na c25 pela ausência do quadro. Na c26, os 11 casos passaram e os 17 mutantes falharam nos casos abaixo. Suíte Django e certificação RED-CERTO [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:4` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:134` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13`

| Mutação em memória | Caso que derruba |
|---|---|
| Retirar a condição que abre a seção. Selecionar um tipo por vínculo. | Quadro ausente e, respectivamente, duas linhas para a 157 sintética de **0/60**. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:146` |
| Tornar exclusivo o fim da vigência. | Vínculo encerrado hoje desaparece. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:152` |
| Retirar, isoladamente, o limite de fim, o limite de início e a exclusão de inativo sem fim. Consultar amanhã em vez de hoje. | Entra, respectivamente, o vencido, o futuro, o inativo sem fim ou o futuro na data deslocada. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:156` |
| Liberar o quadro a qualquer leitor do Plano. Voltar a ler o CSV semanal para montar a lista. | Supervisor recebe o quadro. O semanal `'0,1,'` de outro colaborador derruba a consulta. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:166` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` |
| Truncar as ocorrências com `[:1]`. Omitir `Padrão` sempre que houver HPD. | Some a terça. Some `('Padrão', 30, 60)` com HPD válido de 60. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` |
| Listar piso 15. Listar indenizável. Propagar a falha de HPD ilegível. | Aparece uma linha fora do quadro em cada um dos dois primeiros casos. No terceiro, a consulta cai. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:228` |
| Retirar a guarda do piso. Baixar o piso de 60 para 59. Trocar `<` por `<=`. | `save()` aceita **12 h/0**, aceita **9 h/59** ou recusa **9 h/60**, respectivamente. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27` |

## 12/12 11:11 · sessao cc8eaf9fe6b2 · LIMPEZA-2-ALARME-1212-0850 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar a suite e exigir a leitura no aceite do host | onde: bin/tests/test_fabricante_seco.sh:326

Alterei apenas `bin/tests/test_fabricante_seco.sh`. O mesmo reconhecedor verifica `bin/`, o crontab instalado e o render. Com `FABRICANTE_SECO_EXIGIR_CRONTAB=1`, a falha de `crontab -l` reprova. No modo padrão, gera aviso. A falha de render continua reprovando. [bin/tests/test_fabricante_seco.sh:277](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:277) · [bin/tests/test_fabricante_seco.sh:326](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:326)

**RED em `mktemp`, antes da edição**

| Caso | c4 | Cura |
|---|---:|---:|
| `./alarme_sem_fatia.sh` em `bin/` | 0 | 1 |
| `sh ./alarme_sem_fatia.sh` em `bin/` | 0 | 1 |
| `X` aponta para o alarme e é usado como comando no cron | 0 | 1 |
| `echo` só imprime o nome no cron | 1 | 0 |
| Host ilegível com leitura exigida | 0, aviso | 1, falha |
| Render retorna `rc=6` | 1 | 1 |

Referências dos casos: c4 `bin/tests/test_fabricante_seco.sh:160–197` e [selo atualizado:385](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:385).

**Mutantes em `mktemp`** — os 14 retornaram `1` pelos diagnósticos esperados. O controle retornou `0`. [bin/tests/test_fabricante_seco.sh:357](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:357)

- Em `bin/`, fiz a chamada direta passar, fiz a chamada via `sh` passar, retirei `bash` dos interpretadores, descartei a ocorrência de `subprocess.run` e tratei `print` como execução. Cada alteração derrubou seu caso. [bin/tests/test_fabricante_seco.sh:385](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:385)
- No cron, descartei a atribuição de `X` no instalado e no render em mutantes separados, e desativei a leitura do comando dentro de `cron_run.sh`. Outros mutantes trataram comentários como comandos em `bin/` e no cron separadamente, e trataram argumentos de `echo` como comandos nas três fontes. [bin/tests/test_fabricante_seco.sh:391](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:391) · [bin/tests/test_fabricante_seco.sh:403](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:403)
- Nas falhas de leitura, suprimi a reprovação do render, suprimi o aviso padrão do host e forcei aviso no modo exigido. Cada mutante derrubou o caso correspondente. [bin/tests/test_fabricante_seco.sh:428](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:428)

O selo completo retornou `0` nos modos padrão e exigido, com render da cópia e crontab simulado. `bash -n` e `git diff --check` passaram. Crontab real, suíte integral e certificação por Code e Opus: [nao verificado]. [bin/tests/test_fabricante_seco.sh:438](/home/ronald/wt-codex-limpeza-2-alarme-1212-0850-110206/bin/tests/test_fabricante_seco.sh:438) [nao verificado]

## 12/12 11:11 · sessao d0e9e669ef6d · SELOS-GRAVAM-NA-RAIZ · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: B — reduzir aos 14 selos em lotes menores, com D4 no censo e D5 na sombra em voltas próprias | onde: bin/esmeril_chamado_censo.py:159

**DECIDIDO PELA LEI CLAUDE.md 7b, PARADA 3: B — reduzir escopo | contestavel.** O LACO disparou no mesmo arquivo, com **1 → 4** bloqueios. O COLHE-0958 pede pedaços menores antes de relançar. O RETOMA-1022 põe a c4 em quinto na colheita e não dá aceite técnico ao diff. O corte MENOS-E-MAIS favorece uma declaração estreita para a D4, com prova da escrita real, em vez de ampliar a análise de chamadas do censo. O Code confere a decisão e registra uma linha no RELATO antes de abrir outro construtor. O encaixe dos lotes segue a ORDEM VIVA e as dependências de código. Nenhuma lei nova é necessária. `x_ver_c3.md:1` `x_ver_c4.md:1` `x_aval_colhe_0958.txt:1` `x_aval_retoma_1022.txt:1` `x_menos_e_mais.txt:1` `CLAUDE.md:166` `CLAUDE.md:195` `app/docs/CORTES.md:628` `app/docs/BACKLOG.md:8` `app/docs/LEIS.md:138` `.claude/skills/paradas-e-avais/SKILL.md:40`

### Os quatro bloqueios

| Bloqueio | O que o diff fez | O que foi pedido |
|---|---|---|
| **1. D4 isenta escrita indevidamente** | **Criou a isenção que esconde o par.** O detector anterior contava as duas atribuições. A c4 fechou o escape fora da chave, mas ainda isenta dentro dela com apelido, auxiliar, sinal, outra instância, `bulk_update` e até `save()` no lado direito da troca. A chave também aceita homônimo e outro campo vigiado. A cegueira do detector anterior para certas formas de escrita é um achado separado. `x_ver_c4.md:7` `bin/esmeril_chamado_censo.py:77` `bin/esmeril_chamado_censo.py:154` `bin/esmeril_chamado_censo.py:174` `bin/esmeril_chamado_censo.py:180` | **A D4 do brief exige** sítio declarado e estrutura sem persistência. Os dois avais de fila não especificam a D4. `x_brief_c4.md:34` `x_aval_colhe_0958.txt:1` `x_aval_retoma_1022.txt:1` |
| **2. Escritas fora da pasta própria** | **Já estavam na main e a cura ficou parcial.** Restaram a prova real da sonda com `$R/logs/.prova.*`, o possível bytecode do import do limite em execução avulsa, o refresco opcional do índice por `git status` e os índices descartáveis soltos em `/tmp`. O diff já desloca o banco de objetos gravável. `x_ver_c4.md:8` `bin/tests/test_codex_sonda.sh:301` `bin/tests/prova_codex_pergunta_real.sh:178` `bin/tests/test_codex_limite.sh:51` `bin/tests/test_suite_uma_vez_por_arvore.sh:29` `bin/tests/test_suite_uma_vez_por_arvore.sh:62` `bin/tests/test_suite_uma_vez_por_arvore.sh:78` `bin/arvore_hash.sh:22` | **O alvo literal do brief exige** escrita só na pasta temporária própria. Os avais de fila não enumeram esses caminhos. `x_brief_c4.md:4` `x_aval_colhe_0958.txt:1` `x_aval_retoma_1022.txt:1` |
| **3. D2 ainda deixa preparo virar falha de caso** | **Já estava na main.** O `cp` de `limite.log` continuou sem guarda, as cópias da pista continuam com saída muda e o `mktemp` de JUIZ-FECHADA ficou fora do diff. `x_ver_c4.md:9` `bin/tests/test_codex_limite.sh:49` `bin/tests/test_suite_pouso_na_pista.sh:23` `bin/tests/test_suite_pouso_na_pista.sh:49` `bin/tests/test_suite_pouso_na_pista.sh:1009` `bin/tests/test_wrapper2_lista_fechada.sh:14` | **D2 pede diagnóstico pelo nome do preparo.** Os avais de fila não especificam esse diagnóstico. `x_brief_c4.md:32` `x_aval_colhe_0958.txt:1` `x_aval_retoma_1022.txt:1` |
| **4. Índice ilegível pode dar verde** | **Piorou uma falha anterior.** As leituras reais já engoliam o erro de `git ls-files`. Antes, o plantio também dependia do índice da candidata. Agora o plantio pode ficar verde no Git temporário enquanto as duas leituras reais devolvem vazio. `x_ver_c4.md:10` `bin/tests/test_selo_nao_nasce_vazio.sh:24` `bin/tests/test_selo_nao_nasce_vazio.sh:37` `bin/tests/test_selo_nao_nasce_vazio.sh:58` `bin/tests/test_selo_nao_nasce_vazio.sh:68` | **O brief exige preservar a prova.** Cobrar o retorno das duas leituras é consequência desse requisito. `x_brief_c4.md:4` |

### D4 menor

**Sim.** O censo já tem `_DECLARADAS`, imprime sítio e motivo, e `_onde` já fornece classe e função. Há ainda dois selos de produto que documentam o caso. Um declara as duas atribuições exatas. O outro declara `ChamadoColaborador._vivas_entre` por classe e método. A reclassificação mínima que proponho é usar o cadastro existente para declarar **só as duas atribuições de `status_local`**, por arquivo, classe, método, campo e identidade da atribuição. O censo imprime os dois sítios e o motivo, acusa declaração ausente ou ambígua e continua contando qualquer escrita adicional que já reconhece. Isso requer revisão explícita da D4 do brief, que hoje exige a estrutura e diz “Nada em `_DECLARADAS`”. `bin/esmeril_chamado_censo.py:65` `bin/esmeril_chamado_censo.py:84` `bin/esmeril_chamado_censo.py:282` `bin/esmeril_chamado_censo.py:305` `app/chamados/tests/test_contract_status_nucleo.py:7` `app/chamados/tests/test_selo_status_so_pelas_portas.py:36` `x_brief_c4.md:34`

- **Só acrescentar `(arquivo, função)` ao cadastro atual** esconderia também novas escritas reconhecidas na função e em homônimos. **Declarar os dois sítios** preserva essa cobertura, mas perde as guardas estruturais da c4 para guarda, restauração, reatribuição e `save` direto. Uma assinatura do corpo revisado pode devolver mudanças locais à revisão, ao custo de revalidar refatores inocentes. Mudança só num chamado indireto ainda passa por essa assinatura. `bin/esmeril_chamado_censo.py:130` `bin/esmeril_chamado_censo.py:154` `bin/esmeril_chamado_censo.py:290` `x_ver_c4.md:7`
- **Conservar o reconhecedor c4** mantém as guardas locais e aceita variações da estrutura, mas o laudo demonstrou que a ausência de chamada direta no AST não prova ausência de persistência. Para a declaração estreita, a prova que falta é executar o caminho real do C6, observar o pós-estado durante a chamada, verificar a restauração inclusive sob exceção e detectar qualquer escrita de estado no PK do chamado durante a janela. Isso cobre os caminhos exercitados. Persistência real nessa janela em prod [nao verificado]. `app/chamados/models.py:376` `app/chamados/models.py:394` `app/chamados/models.py:398` `app/chamados/models.py:313` `app/chamados/tests/test_e4c_f5_opus_models.py:121` `app/docs/LEIS.md:65` `CLAUDE.md:22`

### Independência e pouso [nao verificado]

**D5 é independente no código.** Os 14 selos e a D4 podem ser construídos em separado, mas compartilham `test_esmeril_chamado_censo.sh`. Há também uma dependência de certificação: reverti em memória o hunk do censo, conferi o blob anterior `b44d40fc4` e rodei os dois censos sobre o `app/` da cópia. O anterior deu **2 fora da porta e 2 órfãos**. A c4 deu **0 fora e os mesmos 2 órfãos**, `irma_da_validacao` e `pais_segurados_pela_conversa`. A base versionada exige **0 e 0**. Assim, o lote de selos sozinho também herda os dois falsos escritores se a D4, ou uma cura equivalente, ainda não estiver na árvore certificada. `x_diff_todo.txt:1` `bin/esmeril_chamado_censo.py:282` `bin/esmeril_chamado_censo.py:316` `bin/esmeril_chamado_censo_de_hoje.txt:2` `bin/esmeril_chamado_censo_de_hoje.txt:29` `bin/tests/test_esmeril_chamado_censo.sh:37` `bin/sombra_regras_pessoais.py:148`

**Sim, os dois órfãos barram qualquer uma das três partes no rito vigente, enquanto estiverem na árvore candidata.** O shell do censo marca `rc=1` para **0 → 2** em L-111, mesmo com `rc=0` do Python. A bateria roda todo `test_*.sh` da candidata e para no primeiro vermelho. A volta e a inteira chamadas pelo rito de pouso passam por essa bateria. Tirar D4 do diff ou pôr D5 em pouso próprio não altera esse retorno. Célula e turno também têm vermelhos registrados no laudo. D6 segue nas raias PAR, DIA e SAIDA, com pouso de produto separado, e as divergências ficam visíveis. O estado atual dessas raias, o pouso de SELO-SO-QUANDO-MUDA e uma bateria integral verde [nao verificado]. `bin/tests/test_esmeril_chamado_censo.sh:41` `bin/tests/test_esmeril_chamado_censo.sh:211` `bin/suite_impacto_host.sh:7` `bin/suite_impacto.py:275` `bin/volta_intermediaria.sh:39` `bin/regua.sh:138` `x_ver_c4.md:1` `x_brief_c4.md:36` `x_aval_retoma_1022.txt:1` `app/docs/LEIS.md:131` `.claude/skills/raias-e-pouso/SKILL.md:36` `.claude/skills/fila-e-dossie/SKILL.md:35`

### Contrato mínimo da próxima volta

| Fatia e construtor | Arquivos e RED esperado |
|---|---|
| **Selos A e B — Codex** | Os seis `test_esmeril_*` e os cinco `test_furo_encadeado_ao_cartorio.sh`, `test_rc_sem_colher_trava_vencida.sh`, `test_selo_nao_nasce_vazio.sh`, `test_suite_pista_c16.sh` e `test_suite_pouso_na_pista.sh`, em `bin/tests/`. Raiz somente leitura, casos e asserts preservados. Falha forçada de preparo dá vermelho nomeado. Índice ilegível dá vermelho mesmo com plantio saudável. No furo, com um carimbo faltando por vez, o selo exige alarme e ausência de chamada. `x_brief_c4.md:4` `bin/tests/test_selo_nao_nasce_vazio.sh:24` `bin/tests/test_suite_pouso_na_pista.sh:23` `bin/tests/test_furo_encadeado_ao_cartorio.sh:93` `bin/encadeado.sh:84` |
| **Selos C — Opus** | `test_codex_limite.sh`, `test_codex_sonda.sh`, `test_suite_uma_vez_por_arvore.sh` e `test_wrapper2_lista_fechada.sh`. Se tocar `prova_codex_pergunta_real.sh`, também é Opus. RED para escrita fora da fixture na execução avulsa e no opt-in, erro de preparo nomeado, índice real intacto e falha de leitura do Git visível. Se a correção dos índices pedir ajuste em `bin/arvore_hash.sh:22`, esse arquivo é `bin/` comum e pode ir em pedaço Codex. A classificação dos selos vem do JUIZ-FECHADA pelo texto da base ou da candidata. `CLAUDE.md:284` `bin/codex_pergunta.sh:293` `bin/tests/test_codex_limite.sh:18` `bin/tests/test_codex_sonda.sh:67` `bin/tests/test_suite_uma_vez_por_arvore.sh:85` `bin/tests/test_wrapper2_lista_fechada.sh:2` `bin/tests/prova_codex_pergunta_real.sh:187` |
| **D4 — Codex, volta própria do censo** | `bin/esmeril_chamado_censo.py` e os casos D4 em `bin/tests/test_esmeril_chamado_censo.sh`, depois de acertar o arquivo compartilhado com A. RED para homônimo, outro campo, atribuição extra e declaração morta com o método ainda presente. A saída cobra as duas linhas e o motivo. O caso de persistência indireta tem de morder **dentro** do sítio declarado pela prova do caminho real. Manter as bases e a L-111 como oráculos independentes. `x_brief_c4.md:33` `bin/tests/test_esmeril_chamado_censo.sh:155` `bin/tests/test_esmeril_chamado_censo.sh:185` `bin/tests/test_esmeril_chamado_censo.sh:198` |
| **D5 — Codex, volta própria da sombra** | `bin/sombra_regras_pessoais.py` e `bin/tests/test_sombra_pedido_recalculo.sh`. RED sem a entrada ou sem a gravação, com `motivo` e `ator` mascarados e `autor_id`, chaves e nulo preservados. Rodar mascarador e selo SQL reais em sombra descartável com dados sintéticos. A regra genérica admite texto curto como `ana`, e o ID segue correlacionável. O aceite deve declarar esse alcance. Ocorrência histórica em prod [nao verificado]. O achado de `LoteHolerite.detalhe` vai para a fila da sombra. `bin/sombra_regras_pessoais.py:21` `bin/sombra_regras_pessoais.py:36` `bin/sombra_regras_pessoais.py:148` `bin/tests/test_sombra_pedido_recalculo.sh:49` `bin/sombra_selo_pessoal.py:81` `bin/sombra.sh:202` `app/holerite/motor.py:373` |

Para pousar cada fatia, cobrar RED pelo motivo certo, mutante, bateria de host e inteira verdes na árvore certificada. A Pétrea exige Opus construtor e Opus final completo nos selos fechados. Para qualquer merge com `bin/`, a guarda viva também exige o recibo `APROVA-DIFF` do Opus final para o digest que pousa. A cópia sem `.git` permite conferir os blobs e o comportamento do censo em leitura. O vínculo com o commit inteiro, a corrida sob `bwrap`, o PostgreSQL da sombra e o efeito em prod ficam [nao verificado]. `CLAUDE.md:157` `CLAUDE.md:284` `.claude/skills/cura-e-selos/SKILL.md:38` `.claude/skills/suite-e-pistas/SKILL.md:45` `bin/disjuntor.py:2447` `bin/disjuntor.py:2532` `x_ver_c4.md:3`

## 12/12 11:07 · sessao e55a9a221e8b · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: B reduzir ao cadastro e levar a lista de vigentes ao Plano de Escalas | onde: app/relatorios/views_pend.py:52

**DECIDIDO PELA LEI L-004, L-099 e LEI-AKITA 1/2/9: B | contestavel.** Os dois laudos apontam o mesmo bloqueio, de `1` para `1`. Isso dispara o LACO. A 7b exige conferir, aplicar e registrar a decisão no RELATO antes de abrir outro construtor. O corte 1615 autoriza a guarda no `TipoEscala` e uma lista de vigentes para o DP. A posição da lista é uma decisão técnica dentro desse corte. `x_verif_c24.md:1` · `x_verif_c25.md:1` · `CLAUDE.md:174` · `CLAUDE.md:189` · `CLAUDE.md:193` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:122` · `app/docs/CORTES.md:638` · `x_aval_1615.txt:1`

**Sai da obra** o aviso semanal por colaborador e o acoplamento da lista ao GET geral de Pendências. O encaixe proposto é o **Plano de Escalas**, pelo GET existente, com acesso ao quadro restrito ao DP e vigência pela porta canônica. O GET geral continua sendo um defeito a reproduzir na fila estrutural. O corte retira essa dependência do caminho da lista, de modo que o DP consiga consultá-la enquanto a cura compartilhada segue na fila. `app/relatorios/views_pend.py:17` · `app/relatorios/views_pend.py:51` · `app/relatorios/views_pend.py:108` · `app/escala/urls.py:12` · `app/escala/views.py:80` · `app/escala/views.py:117` · `app/docs/CORTES.md:438` · `app/docs/BACKLOG.md:814` · `x_decide_b2.md:3`

### 1. O GET já caía na base?

**Sim, na pré-imagem do diff fornecido.** A reversão em memória conferiu os hashes dos blobs de `views_pend.py`, `pendencias.py` e `models.py`. O mesmo semanal `'0,1,'` produz `ValueError` no leitor da base reconstruída, em `models.py:833`, e na c25, em `models.py:825`. A associação Git direta da pré-imagem com `7f73a7391` está [nao verificado]. `x_diff.txt:1` · `x_verif_c24.md:7` · `x_verif_c25.md:3` · `app/escala/models.py:825`

| Rota | Base reconstruída | c25 |
|---|---|---|
| **Universo sem apuração** | `views_pend.py:26` já chamava `universo_empresa`. Para ativo sem agregado, sem isenção e sem rótulo de régua, pega o `ativa=True` mais recente. Na janela até ontem, um dia sem célula nem folga explícita chega ao `int('')`. `app/escala/services/furos_diarios.py:289` · `app/escala/services/furos_diarios.py:300` · `app/escala/services/furos_diarios.py:315` · `app/escala/models.py:1097` · `app/escala/models.py:1312` | O auxiliar consulta o vínculo **de hoje**. A geradora legível e vigente rende zero avisos. A linha 52 ainda consulta o ativo ilegível para a janela e cai antes da lista e do `render`. Esse é o contraexemplo repetido. `app/relatorios/views_pend.py:21` · `app/relatorios/views_pend.py:52` · `app/relatorios/views_pend.py:115` · `app/escala/alimentacao.py:281` · `x_verif_c25.md:7` |
| **Sugestão de cadastro** | `views_pend.py:79` já chamava `com_direcao`. Uma régua gravada com natureza sugerível leva a nova consulta por `ativa=True`. Com marcos utilizáveis, o diagnóstico percorre 14 dias e pode chegar ao leitor num dia sem célula. `app/escala/regua_defesa.py:618` · `app/relatorios/pendencias.py:39` · `app/relatorios/pendencias.py:73` · `app/escala/regua_defesa.py:131` · `app/escala/regua_defesa.py:143` | A chamada segue na linha 109. Quando o aviso é injetado, `CADASTRO_ILEGIVEL` fica fora das naturezas sugeríveis. Se a geradora legível deixar passar a natureza sugerível, a rota ainda cai. `app/relatorios/views_pend.py:55` · `app/relatorios/views_pend.py:109` · `app/relatorios/pendencias.py:19` · `app/relatorios/pendencias.py:39` |
| **Retidos da folha** | `views_pend.py:81` já chamava `_retidos_por_cadastro`, que na linha 59 executava `classificar_export` antes de filtrar motivos e linhas da tela. Um mensal que passe rescisão, código e férias, tenha zero horas, nenhum feriado emitível e pelo menos duas batidas apuráveis pode atingir o dia ilegível antes do primeiro previsto positivo. `app/folha/export.py:972` · `app/folha/export.py:1016` · `app/folha/export.py:1040` · `app/folha/export.py:1058` | O caminho segue nas linhas 111 e 88. O previsto **já usa a porta canônica por dia**. Se ela escolher um semanal ilegível num dia sem célula nem folga explícita, a exceção propaga. A injeção de avisos só altera as linhas da tela. `app/relatorios/views_pend.py:88` · `app/relatorios/views_pend.py:111` · `app/escala/utils.py:2355` · `app/escala/utils.py:2421` |

A primeira rota foi reproduzida nos laudos. As duas últimas também propagaram o mesmo `ValueError` em ensaio em memória nas duas versões, com consultas e `_base` dubladas para chegar a cada trecho. O GET Django integral, a suíte de pouso e a incidência em produção estão [nao verificado]. `x_verif_c24.md:5` · `x_verif_c25.md:7` · `x_verif_c25.md:9` · `app/relatorios/pendencias.py:82` · `app/folha/export.py:1058`

### 2. Origem do semanal ilegível

- O CSV mora em `TipoEscala.dias_trabalho_semana`. O vínculo guarda a FK. O wizard recebe o campo do POST e `salvar_tipo` aplica `.strip()` na string inteira. Admin, cópia e derivação também chegam ao `save()`, que chama `full_clean()`. A guarda semanal só rejeita o campo inteiro vazio. A fixture injeta a vírgula final por `QuerySet.update()`. Quem gravou um valor assim em produção está [nao verificado]. `app/escala/models.py:140` · `app/escala/models.py:699` · `app/escala/models.py:790` · `app/escala/models.py:866` · `app/escala/views_wizard.py:46` · `app/escala/services/cadastro_tipo.py:264` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:406` · `app/escala/services/cadastro_tipo.py:440` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:120`
- A guarda de origem é `_validar_semanal()`, chamada por `clean()`. No ciclo semanal, deve recusar token vazio, conversão inválida e dia fora de `0..6`, com `ValidationError` de cadastro. O wizard já exibe essa exceção. Quem faz o `int()` desprotegido é `TipoEscala.eh_dia_trabalho()`, alcançado pelo vínculo quando precisa calcular o dia. `_dias_trabalho_semana_set()` filtra vazios e captura `ValueError`. `app/escala/models.py:347` · `app/escala/models.py:393` · `app/escala/models.py:699` · `app/escala/models.py:825` · `app/escala/models.py:1097` · `app/escala/models.py:1369` · `app/escala/views_wizard.py:110`

### 3. MENOS-E-MAIS e ENTRADA-DE-OBRA

- **JÁ FAZ?** O aval informa que o motor já devolve 60 no caso. O código aplica o piso ao previsto, com bruto como reserva e perfil quando configurado. A guarda de cadastro de 15 e 60 já existia na base. A c25 expõe as ocorrências do mesmo juiz e projeta só o piso 60 na lista. `x_aval_1615.txt:1` · `x_verif_c24.md:11` · `app/ponto/motor_calculo_v2.py:2058` · `app/ponto/motor_calculo_v2.py:2077` · `app/escala/models.py:577` · `app/relatorios/pendencias.py:137`
- **QUANTO AFETA?** O aval cita a escala 157. A fixture demonstra `12 h / 0 min` e uma linha `('Padrão', 0, 60)`. Vínculos semanais ilegíveis em produção, colaboradores, dias, vigência real da 157 e dinheiro errado já exportado estão [nao verificado]. O limiar de menos de 10 colaboradores do aval de entrada fica sem conclusão. `x_aval_1615.txt:1` · `x_entrada.txt:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:164`
- **CABE NA ORIGEM?** Sim. Guarda no tipo e lista simples ao DP atendem ao corte. A c25 dispensa indenizável na lista, aplica a guarda genérica também a indenizável e só orienta conferência manual de SDF. A autoridade cadastral que identifica SDF para essa exceção está [nao verificado]. O BACKLOG diz que SDF e seg–sex compartilham o ciclo semanal. O registro da ENTRADA no commit e a primeira linha do contrato da ABRANGÊNCIA estão [nao verificado]. `x_aval_1615.txt:1` · `x_entrada.txt:1` · `app/escala/models.py:577` · `app/relatorios/pendencias.py:169` · `app/templates/relatorios/pendencias_cadastro.html:25` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1747`

Sonda proposta de leitura. Conta estoque e vigentes de colaboradores ativos na data `ref`. Usa `ValueError` do leitor real como critério e devolve só contagens. Repetir por data mede exposição por colaborador-dia. A incidência do GET exige as condições das três rotas acima. `app/docs/LEIS.md:61` · `app/escala/alimentacao.py:227` · `app/escala/models.py:822` · `app/escala/models.py:866` · `app/escala/models.py:1097`

```python
from django.db.models import Count, Q

from escala.alimentacao import q_vinculo_cobre_a_data
from escala.models import EscalaColaborador, TipoEscala


def contar_semanal_ilegivel(ref):
    campo = "tipo_escala__dias_trabalho_semana"
    semanal = TipoEscala.CICLO_SEMANAL
    vinculos = EscalaColaborador.objects.filter(tipo_escala__tipo_ciclo=semanal)
    ilegiveis = []

    for csv in vinculos.order_by().values_list(campo, flat=True).distinct().iterator():
        tipo = TipoEscala(tipo_ciclo=semanal, dias_trabalho_semana=csv)
        try:
            tipo.eh_dia_trabalho(ref)
        except ValueError:
            ilegiveis.append(csv)

    vigentes = q_vinculo_cobre_a_data(ref) & Q(colaborador__situacao="ativo")
    return vinculos.filter(**{f"{campo}__in": ilegiveis}).aggregate(
        vinculos_estoque=Count("pk"),
        vinculos_vigentes=Count("pk", filter=vigentes),
        colabs_vigentes=Count("colaborador_id", filter=vigentes, distinct=True),
    )
```

### 4. Contrato mínimo da próxima volta

1. **Origem.** Em `app/escala/models.py` e nos testes de cadastro e HPD, provar pela porta de `save()` a recusa com motivo na 157 sintética (`12 h / 0`) e em `9 h / 59`, com controle `9 h / 60`. Preservar a guarda preexistente de 15. Para certificar o literal 1615, provar o contraste de indenização e SDF pelas fontes de cadastro aplicáveis. A exceção SDF segue pendente enquanto sua autoridade estiver [nao verificado]. `x_aval_1615.txt:1` · `app/escala/models.py:17` · `app/escala/models.py:108` · `app/escala/models.py:790` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/escala/tests/test_hpd_art71.py:28` · `app/docs/LEIS.md:136`
2. **GET da lista.** Em `app/escala/views.py`, `app/templates/escala/tipos_lista.html` e no teste de integração hoje em `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py`, o RED é a ausência do quadro e da linha da 157 no GET real do Plano de Escalas. O verde exige `200` para o DP, a 157 uma vez com `0/60`, encerramento no próprio dia incluído, vencido, futuro e inativo sem fim excluídos. A mesma página deve abrir com a fixture adversarial de geradora legível e ativo semanal ilegível. A projeção usa as ocorrências do juiz e a vigência canônica, com data única da view. Os GETs atuais dublam os retidos e o teste do sucessor chama apenas o auxiliar. `app/escala/views.py:80` · `app/templates/escala/tipos_lista.html:21` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:137` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:154` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:193` · `app/docs/LEIS.md:97`
3. **Mutantes e pouso.** Manter o teste dos dois dias HPD que derruba o truncamento `[:1]`. Acrescentar padrão de `9 h / 30` com HPD válido de `60`, esperando `('Padrão', 30, 60)`. Esse RED mata o mutante sobrevivente da c25. Exigir suíte verde do recorte antes do pouso, reversão prevista e zero escrita em dados de escala, vínculo ou competência exportada. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53` · `app/escala/models.py:605` · `app/relatorios/pendencias.py:137` · `x_verif_c25.md:1` · `CLAUDE.md:158` · `CLAUDE.md:170` · `CLAUDE.md:178`

**Fila do verif_c25.** `universo_empresa` e a seleção ativa da sugestão vão para **ESTRUTURA**, em `PERGUNTA-SEM-SELO [5]`, com os REDs do GET antigo, os deltas de Ranking HTML/PDF e a baixa de `ABERTO` no ato da migração correspondente. A rota dos retidos vai para triagem de **Folha/ESTRUTURA** no leitor do previsto, que já usa a porta por dia. O CSV legado vai para **CADASTRO/DP**, e a guarda semanal fica no dono do cadastro. A segunda leitura de relógio e a divergência da chave HPD `'00'` ficam como achados para a fila, com impacto [nao verificado]. A linha de regra da ABRANGÊNCIA segue o destino indicado no aval. Nenhuma lei nova é necessária. `x_decide_b2.md:3` · `app/docs/BACKLOG.md:814` · `app/docs/CORTES.md:435` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:138` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:228` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:354` · `app/escala/utils.py:2421` · `app/escala/services/furos_diarios.py:167` · `app/escala/models.py:224` · `app/escala/models.py:677` · `x_aval_1615.txt:1`

_12691 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
