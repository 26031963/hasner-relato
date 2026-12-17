# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 18:03** · publicado em **17/12/2026 18:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 17/12 17:44 · sessao 785521486f87 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a excecao do RED-CERTO e trocar “uma vez por obra” por “uma vez por arvore candidata ao portao final” | onde: .claude/skills/codex-e-agentes/SKILL.md:23

**1. O que diverge no aval**

| Regra viva | Efeito de `x_1` |
|---|---|
| **PRINCIPIO** exige mutante em mão única, concorrência, schema e multi-tenant, e deixa os demais casos a critério. `CLAUDE.md:171–174`, `app/docs/CORTES.md:652–653`, `app/docs/LEIS.md:224` | **Muda de momento.** A exigência do portão continua. A expressão “sem mutante” nas voltas intermediárias conflita com o RED-CERTO. `x_1_aval.txt:1`, `.claude/skills/codex-e-agentes/SKILL.md:22–23` |
| **RED-CERTO do construtor** exige que a sessão confira o motivo certo do RED **e o mutante da regra**. Cada teste novo precisa falhar quando o mutante retira a regra. `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `bin/codex_pergunta.sh:897`, `app/docs/LEIS.md:149` | **Contradiz o literal.** “Roda RED-CERTO […] sem mutante” só fecha se a dispensa atingir a bateria completa e a volta conservar o mutante da regra. `x_1_aval.txt:1`, `.claude/skills/codex-e-agentes/SKILL.md:22–23` |
| **Mão dupla** homologa com RED-CERTO + mutantes + inteira + verificador Codex. `CLAUDE.md:306–307`, `.claude/skills/cura-e-selos/SKILL.md:55–57` | **Continua igual na homologação.** A frase de `x_1` que vincula a bateria à abertura do opus final precisa alcançar também a homologação de mão dupla, cujo verificador final é o Codex. `x_1_aval.txt:1`, `CLAUDE.md:306–307` |
| **MODO-COMUM** exige selo que morde mutante para fechar a obra de estrutura. A L-070 exige caso que morde para selo com mock ou sobre a saída. `.claude/skills/cura-e-selos/SKILL.md:66`, `app/docs/LEIS.md:99` | **Continuam iguais.** Também seguem as exigências nominais de cada fatia. Os cortes F2–F9, por exemplo, exigem mordida já para o RED entrar no brief. `app/docs/CORTES.md:532`, `:588`, `:591`, `:604`, `:624`, `:632`. Os nove mutantes da L-129 aparecem como evidência do selo. `app/docs/LEIS.md:151` |

**2. Âncora única.** O rito escrito de todo recorte mora em **VOLTA DO MEIO**, `CLAUDE.md:146–150`. A skill `suite-e-pistas` documenta a chamada e o escopo da suite. O laço da bateria por recorte aparece no lançador da sessão mostrado no anexo. `.claude/skills/suite-e-pistas/SKILL.md:20–24`, `x_2_recorte_de_hoje.txt:3–13`

Frase proposta, após `CLAUDE.md:149`:

> Nas cadeias novas, inclusive de obras em curso, cada recorte roda o RED-CERTO com o mutante da regra e os testes da fatia, e a bateria completa roda uma vez por arvore candidata ao portao final, depois do verificador sem bloqueio e antes da inteira. [nao verificado]

**3. Pétrea e construtor.** `CLAUDE.md` é pétrea pela tag `p_claudemd`. Hoje o wrapper ainda recusa esse diff ao Codex. O Opus constrói as obras do rito antigo. Para esta fatia nova, o Codex é o construtor previsto **depois do pouso do wrapper**, que é pré-requisito. O diff exige opus final completo e `APROVA-DIFF` antes do merge. `bin/codex_pergunta.sh:285`, `CLAUDE.md:294–305`, `app/docs/BACKLOG.md:2963`

**4. Ordem, sobrevivente e nova árvore.**

- A volta do meio vem antes do verificador e da inteira. O RED-CERTO mantém a mordida nessa volta. No portão de mão única, a ordem proposta para a **bateria completa** é verificador sem bloqueio → mutantes → inteira verde → opus final. A L-126 já põe mutantes antes da inteira, e `cura-e-selos` exige a inteira verde antes do opus. O encadeamento **documentado** de `--encadeia` é diferente, `red → mutantes → inteira → verificador` opcional, com verificador automático só em mão dupla. O executor segue a ordem do plano recebido. `CLAUDE.md:146–149`, `app/docs/LEIS.md:149`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `bin/acorda.py:4–14`, `:85–105`
- `x_3` exige o resumo do verificador sem bloqueio, mas pode abrir a inteira sem prova dos mutantes. `x_2` pode gravar `rc=0 mutantes_vivos=1`, pois `rc` vem da candidata. **Sobreviveu, volta ao construtor para corrigir o teste ou a cura e verificar de novo**, antes de liberar o portão. `x_3_inteira_de_hoje.txt:4–7`, `x_2_recorte_de_hoje.txt:3–13`, `CLAUDE.md:162–164`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Mudou a árvore após o opus, roda de novo.** A reprovação reabre a verificação, a inteira verde precisa ser da árvore da obra e a aprovação final é do diff que pousa. “Uma vez por obra” não comporta essa segunda execução no literal de `x_1`. `.claude/skills/cura-e-selos/SKILL.md:50–51`, `.claude/skills/codex-e-agentes/SKILL.md:29–32`, `x_1_aval.txt:1`

**5. O que a volta deixa escapar.** Ruff, testes de impacto, contratos estruturais e selos de host quando cabíveis exercitam a candidata. Sem a bateria, a volta deixa de provar que os testes acusam cada regressão simulada por ela. O RED-CERTO cobre a mordida do teste novo contra o mutante da sua regra, pelo motivo certo. A bateria ainda precisa provar as outras mordidas. No anexo, `x_2` registra as falhas, mas seu critério automático aceita qualquer linha `FAILED (` como mordida. `bin/volta_intermediaria.sh:2–6`, `.claude/skills/suite-e-pistas/SKILL.md:20–23`, `.claude/skills/codex-e-agentes/SKILL.md:22–23`, `x_2_recorte_de_hoje.txt:8–10`

A base de 458 é a contagem declarada no aval. A execução efetiva dos lançadores e a contagem de 24 h depois ficam **[nao verificado]**. `x_1_aval.txt:1`

## 17/12 17:41 · sessao 50d368abe071 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: medir a comp 12 na sombra e preparar o cadastro de vigencia | onde: app/docs/BACKLOG.md:2010

A PAR encerrou sem pouso. A INTERVALO segue como trava da fatia que altera a apuração. PA9 e PA10 estão respondidas e PA15 ficou em **0 min de dobra convencional** para o caso da PR000251/2026. O estado da competência 12 aberta vem do enunciado. A situação de cada empresa depende do K6. `app/docs/CORTES.md:691–692` · `app/docs/BACKLOG.md:2010,2900` · `app/docs/PROMPTS.md:3733,3751` · `folha/export.py:668–705`

A cópia veio sem `.git`. Conferi os quatro arquivos-base do x_5 pelos hashes de conteúdo, todos coincidentes com o patch. A identidade da cópia como `main` no commit `763d2aefc8a1967052e464e2bf2c8f1441bda9b2`, o estado de produção e os totais da frota estão [nao verificado]. `x_5_intervalo_no_calculo.patch:1` · `app/ponto/motor_calculo_v2.py:254` · `app/ponto/calculador/alimentacao.py:42` · `app/ponto/calculador/periodo.py:537` · `app/ponto/calculador/regras.py:680`

## 1. Âncoras do x_1 na cópia

| Referência do x_1 | Situação e endereço conferido |
|---|---|
| Motor `:99–116`, `:841–847`, `:1017–1037`, `:1093–1125` | **Valem.** Janela noturna, seleção de régua, dobra pelo ciclo e escrita de noturno. `app/ponto/motor_calculo_v2.py:99–116,841–847,1017–1037,1089–1125` |
| Motor `:1434–1469`, `:2204–2263` | **Valem.** Previsto do dia, soma de previstos e tolerância. A referência mensal especial continua por construir. `app/ponto/motor_calculo_v2.py:1434–1469,2204–2263,3024–3170` |
| Motor `:2859–2949`, `:2875–2915`, `:2888–2915`, `:2899–2915` | **Valem.** DSR, faltas e controlo de abonos em `MotorBase.calcular_mes`. É preciso ajustar a regra de repouso e preservar os títulos de ausência. `app/ponto/motor_calculo_v2.py:2859–2949` |
| Motor `:3093–3167`, `:3103–3124`, `:3141–3167` | **Valem.** Feriado e excedente diário de `Motor12x36.calcular_periodo`. O corte mensal da EC141 ainda carece de apuração própria. `app/ponto/motor_calculo_v2.py:3093–3167` |
| Motor `:3372–3445`, `:3405–3409`, `:3432–3437`, `:3446–3476`, `:3493` | **Valem.** `:3405` seleciona o ramo, `:3463` contém o `2640.0` do partido e `:3493` contém a constante usada pelo banco comercial. O mapa antigo do backlog que aponta `:3405` para a constante está deslocado. `app/ponto/motor_calculo_v2.py:3372–3476,3493,3745` · `app/docs/BACKLOG.md:2010` |
| Motor `:3676–3715`, `:3704–3707`, `:3708–3715`, `:3717–3749`, `:3751–3798`, `:3925`, `:3995–4006` | **Valem.** Limite diário e HE comercial, banco semanal, segunda passagem de DSR e fábrica por ciclo. Os blocos de DSR efetivos são `:2859–2949` e `:3751–3798`. `app/ponto/motor_calculo_v2.py:2859–2949,3676–3798,3925,3995–4006` |
| Cadastro e alimentação | **Valem.** `Sindicato` tem vigência CCT. `AplicacaoConvencao` começa em `:119`, com campos em `:143–163`. O juiz do vínculo e o leitor do previsto continuam nas âncoras do x_1. O divisor local está arquivado. `app/core/models.py:34–39,49–69,119,143–163` · `app/core/regua_cct.py:72–89,127–168,231–275,297,328–380,428–489` · `app/core/views_config.py:458–466,493–507` · `app/escala/alimentacao.py:240–298` · `app/escala/utils.py:2391–2440` |
| Fechamento, janela e espelho | **Vale** o mapa do fechamento. No espelho, cite **`:1150–1166`** para montagem e escolha em `fatia_ini`, **`:1202–1216`** para os memos e a chamada compartilhada. Os endereços antigos `:1145–1149` e `:1200–1201` caem na preparação ou em comentários. `app/ponto/janelas.py:22–69` · `app/ponto/services/fechamento.py:167–175,278–284,340–348,413–435,650,731–771,935–952,1123–1138,1187–1194,1288–1294,1802–1831,1926–1928` · `app/ponto/services/espelho.py:1145–1166,1200–1216` |
| Eventos, TXT e insumos dos REDs | **Valem.** Para a definição K6 use **`:668`**. Para a sequência completa de filtragem e formatação do TXT use **`:802–858`**. `app/folha/export.py:34–45,125–143,169–185,215–221,441–475,668–705,802–858` · `app/colaboradores/models.py:219–231` · `app/ponto/models.py:84–103,342,471,565–585,746–762,881–900` · `app/escala/models.py:116–125,1593–1608` |
| Fila, avais e cortes | **Mudaram de endereço ou de autoridade.** Obra `BACKLOG:1996` → **`:2010`**. Ordem vigente `:1997` → **`:8–11,2009`**. INTERVALO `:2863` → **`:2900`**. TOLERÂNCIA `:1834` → **`:1845`**. Objeto e fontes `PROMPTS:3650–3652` → **`:3651,3653`**. Tolerância `PROMPTS:3635` → **`:3636`**, com o corte antigo `CORTES:529` identificado hoje em **`:544`**. Para exportadas, cite o aval próprio e o K6, e para ESPELHO-ONLINE cite **`CORTES:678`**. A ordem de 11/12 e suas vagas são histórico. `app/docs/BACKLOG.md:8–11,1845,2007–2010,2900` · `app/docs/PROMPTS.md:3636,3651,3653,3732–3733,3751,3966` · `app/docs/CORTES.md:441,544,678,691–692` |
| Leis citadas | **Valem** L-006 `:64`, L-026 `:77`, intervalo `:79–82`, L-085 `:119`, L-110 `:138` e L-117 `:140`. **Corrigir** L-035/L-036 para `:85–86`, L-039 para `:89`, L-088 para `:122`, L-092 para `:127`, L-095/L-097 para `:115/:117` e L-113 para `:160–161`. A L-086 de `:120` tem revogação parcial. As referências `:446,465,474–475` caem no índice de cortes. Para a matéria da CCT use `:589,598,608,615–618`. `app/docs/LEIS.md:64,77,79–89,113–127,138–140,154–161,441–479,589,598,608,615–618` |
| Rito e evidência externa | A regra antes do código e as propriedades continuam em `CLAUDE.md:26–49`, a zona do motor em `:118–127` e as paradas em `:189–204`. A versão vigente dos avais está nos endereços de `PROMPTS` acima. Os caminhos `x_aval*`, `x_vagas*`, `x_dossie_v3_r.md`, `x_sonda_v3_resumo.txt`, o PDF integral e os logs citados no x_1 como arquivos da árvore estão [nao verificado]. Usei o conteúdo fornecido nos anexos. `CLAUDE.md:26–49,118–127,189–204` · `.claude/skills/validacao-do-calculo/SKILL.md:11–16` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:18–42` · `.claude/skills/fila-e-dossie/SKILL.md:15–35` |

## 2. Cruzamento com a INTERVALO e recorte independente

| Função | Cruzamento |
|---|---|
| `MotorBase.calcular_mes` | **Direto** no laço que atribui a jornada, chama `calcular_periodo` e credita trechos reconhecidos de dia aberto. O x_5 agrupa e rateia a pausa ali. A EC141 precisa da mesma identidade de jornada e dos minutos resultantes. O bloco de DSR vem logo depois, fora dos hunks de intervalo. `app/ponto/motor_calculo_v2.py:2518,2656–2751,2776–2859,2859–2949` |
| `Motor12x36.calcular_periodo` | **Direto** na formação do trabalhado e da base da HE. O x_5 troca a apuração do intervalo pela resposta de `_aplicar_intervalo`. A EC141 usa essa base para a prorrogação diária e para compor a referência mensal. `app/ponto/motor_calculo_v2.py:3044–3095,3141–3167` |
| `MotorTurnoPartido.calcular_periodo` e `MotorTurnoPartido.calcular_mes` | **Direto** na entrada de minutos e no tratamento da pausa do dia. O x_5 muda o período e retira a indenização refeita pelos vãos no mensal. O teto `semanal_44` e a atribuição do residual ficam mais abaixo, fora desses hunks. `app/ponto/motor_calculo_v2.py:3189–3300,3405–3476` |
| `MotorComercial.calcular_periodo` e `MotorComercial.calcular_mes` | **Direto** em `calcular_periodo`, que entrega a base consumida por `calcular_mes`. O x_5 fornecido preserva o trecho do mensal que usa `2640` no banco e recompõe o DSR. `app/ponto/motor_calculo_v2.py:3500–3564,3602–3629,3717–3798` |
| `segmentos_do_motor`, `rubricas_por_dia`, `reler` e `do_dia` | **Cruzamento de contrato.** O x_5 passa a transportar intervalo apurado, desconto sem posição, envelopes e base líquida até os consumidores. A fatia deve provar que o residual chega à lavra pela mesma autoridade. `app/ponto/calculador/alimentacao.py:42,129–168,416,541–618` · `app/ponto/calculador/periodo.py:537,744–858` · `app/ponto/calculador/regras.py:680,765–875,944–952` · `app/ponto/services/fechamento.py:1418–1438,1474–1516` |

**Recorte de cadastro separável.** Entregar em `app/core/` o cadastro versionado de carga e repousos, com porta de administração, trilha e leitor consultável por dia de jornada. Provar no próprio leitor **15/12 → 2.640**, **16/12 → 2.520**, posto público documentado com **2.640 e dois repousos**, origem visível, recusa de sobreposição ambígua e leitura histórica. Usar a vigência CCT como referência de desenho. A PR000251/2026 tem seu próprio intervalo de vigência. Esse recorte dá uma resposta verificável ao cadastro e ao leitor, sem entrar nos quatro arquivos do x_5 ou mover dinheiro. É um recorte técnico proposto. O despacho da fatia de cálculo segue condicionado à INTERVALO no backlog. A lista de arquivos da cópia da INTERVALO além dos quatro anexados está [nao verificado]. `app/docs/LEIS.md:64–65,589` · `app/core/models.py:34–39,119–163` · `app/core/views_config.py:390–436` · `app/core/services/aplicacao_convencao.py:101–155` · `app/core/regua_cct.py:231–275,328–380` · `app/docs/BACKLOG.md:2009–2010,2900` · `x_5_intervalo_no_calculo.patch:1`

## 3. O que a cópia calcula na competência 12

**O controle da semana 14–20/12 perde `96/7 min` de HE no caminho comum.** Com `2×528 + 3×504 = 2.568 min` admitidos, HE diária zero e a fase geral comprovada, a referência é `17.880/7 min`. No comercial, o `44×60` alimenta o **banco** e o cálculo de HE é diário. No partido, o ramo `semanal_44`, quando escolhido, usa `2.640` e ainda aplica tolerância multiplicada pelos dias da semana. Os produtores de régua encontrados para a montagem comum entregam `relogio` ou `legais`. A incidência efetiva de `semanal_44` na frota está [nao verificado]. `app/ponto/motor_calculo_v2.py:3405–3476,3493,3676–3749` · `app/core/regua_cct.py:39–40,185,374–380,428–459` · `app/docs/PROMPTS.md:3651`

| Saída | Sentido demonstrável na cópia |
|---|---|
| **Mensal** | **HE a menos** no controle semanal. O banco comercial usa uma referência **alta demais** quando o título válido manda o teto proporcional, o que reduz o saldo mantidos os demais termos. O efeito líquido do banco depende do título e da HE abatida. Na 12×36, pode faltar **HE residual mensal** quando devida. O residual civil conhecido depois de 20/12 tem destino em janeiro, com origem dezembro. A lista do mensal lê o gravado e o painel individual chama `fechamento_lido`. `app/ponto/motor_calculo_v2.py:3141–3167,3676–3749` · `app/ponto/services/fechamento.py:1187–1194,1349–1350,2104–2112` · `app/ponto/views.py:1008–1015,1158–1162` · `app/docs/PROMPTS.md:3751` |
| **Espelho** | **HE a menos** no total apurado do controle. Os valores lavrados por dia refletem essa falta quando a lavra vem dessa apuração. A grade só passa a mostrar o novo previsto quando os marcos vigentes o sustentam. `app/ponto/services/espelho.py:54–121,464–480,836–844,1213–1217` · `app/ponto/services/dia_pago.py:160–208` · `app/escala/utils.py:2391–2437` |
| **TXT** | **Horas de HE a menos**, se a pessoa entra no TXT e a rubrica correspondente está mapeada. A geração usa o mensal lido, classifica a entrada e formata em centésimos de hora. A troca para 210 e a valoração são no Domínio. O TXT do ponto tem **zero evento próprio de reflexo DSR**. Emissão, importação e pagamento reais estão [nao verificado]. `app/folha/views.py:182–187,233–237` · `app/folha/export.py:34–45,441–475,825–852` · `app/docs/PROMPTS.md:3170,3751` |
| **Gestão de HE** | **HE lavrada a menos** onde o controle aparece na gestão e há lavra. A coluna lê `DiaPago`. A fila de pontas exibe os minutos fora da janela e a decisão vigente. O residual semanal aceito dentro dos marcos pode existir sem criar uma ponta pendente. O reflexo interno de DSR também pode ficar a menos onde depende dessa HE. `app/ponto/views.py:943–965` · `app/ponto/services/he_pendente_lavrado.py:58–96,311–318` · `app/ponto/services/gestao_he.py:262–315` · `app/ponto/services/dia_pago.py:768–795` · `app/ponto/motor_calculo_v2.py:3751–3798` |

### Sonda para `bin/sonda_leitura.sh --sombra`

O bloco mede o **componente semanal isolável** na semana inteira e atribui o déficit a 16–20/12 somente quando todo o residual cabe na faixa elegível pós-virada. Usa as funções reais para universo, corte, entrega, vínculo, grade e minutos admitidos. O único gabarito escrito na sonda é o teto misto da obra. Ela conta à parte os casos que pedem outra prova, incluindo 12×36, folga trabalhada, ausência, noturno, intervalo indenizado e HE já classificada. Os anexos não trazem o lastro para chamar a contagem desses casos de impacto definitivo. `app/docs/LEIS.md:61,75–77,117–119,138` · `app/ponto/services/fechamento.py:505–566,1770–1776` · `app/ponto/services/espelho.py:1021–1247` · `app/ponto/motor_calculo_v2.py:281–286` · `app/docs/PROMPTS.md:3651,3680`

`FASE_GERAL_COMPROVADA` recebe os PKs cujo lastro confirma a fase geral e a elegibilidade da faixa para o controle. Vazio deixa a contagem confirmada em `[nao verificado]` e ainda produz a medida **condicional** com os fatos presentes. `COBERTURA_ATE` é o último dia confirmado no retrato da sombra. Sem esse marco, ou antes de completar o dia 20, o resultado é parcial. O Python é somente leitura. O wrapper, se executado, prepara credencial, permissões e trilha. Nesta consulta entrego o bloco em texto, sem executar o wrapper. Execução em Django e números reais [nao verificado]. `bin/sonda_leitura.sh:64–94,121–180,214–251` · `app/config/settings/sombra.py:43–62` · `app/colaboradores/models.py:219–231`

```python
import logging
from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from core.constants import isento_ponto
from escala.alimentacao import vinculo_do_dia
from escala.utils import minutos_previstos_do_dia
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import _trabalhado_da_base_da_he
from ponto.services.espelho import autoridade_do_periodo
from ponto.services.fechamento import periodo_trancado, universo_da_competencia

MES, ANO = 12, 2026
SEG, VIRADA, DOM = date(2026, 12, 14), date(2026, 12, 16), date(2026, 12, 20)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))
TETO = Fraction(2 * 2640 + 5 * 2520, 7)
COBERTURA_ATE = None
FASE_GERAL_COMPROVADA = frozenset()

def medir(colab, ini, fim, ate):
    aut = autoridade_do_periodo(colab, ini, fim, competencia=(ANO, MES))
    resultado = aut.resultado
    # A data vem do resultado. Nunca repartir pela data civil da saída.
    dono = resultado.dia_da_jornada
    dias = set(SEMANA)
    if any(id(p) not in dono for p in resultado.periodos + resultado.periodos_ft):
        return "sem_dia_da_jornada", None
    if any(dono[id(p)] in dias for p in resultado.periodos_ft):
        return "folga_trabalhada", None
    if dias & (set(aut.feriados) | set(aut.efeitos["justificadas"])
               | set(aut.efeitos["suprimidas"]) | set(aut.efeitos["dia_inteiro"])):
        return "feriado_ou_ausencia", None

    vinculos = [vinculo_do_dia(colab.pk, dia, aut.escalas, aut.celulas) for dia in SEMANA]
    if any(v is None for v in vinculos) or len({v.pk for v in vinculos}) != 1:
        return "vinculo_indeterminado_ou_misto", None
    if vinculos[0].tipo_escala.tipo_ciclo not in {"5x2", "6x1", "semanal"}:
        return "regime_fora_do_controle_semanal", None

    base = defaultdict(Fraction)
    for p in resultado.periodos:
        dia = dono[id(p)]
        if not SEG <= dia <= ate:
            continue
        if (p.turno_aberto or p.minutos_noturnos_relogio or p.minutos_fora_janela
                or p.minutos_base_da_he is not None or p.minutos_intrajornada_indenizada
                or p.minutos_extra_50 or p.minutos_extra_100):
            return "periodo_exige_contraprova", None
        base[dia] += Fraction(str(_trabalhado_da_base_da_he(p)))

    # Zero de previsto divergente de trabalho pede prova própria.
    for dia in SEMANA:
        if dia > ate:
            break
        previsto = minutos_previstos_do_dia(colab, dia, celulas=aut.celulas)
        if bool(previsto) != bool(base.get(dia)):
            return "grade_ou_batida_incompleta", None

    depois = sum(base.get(dia, 0) for dia in SEMANA if VIRADA <= dia <= ate)
    residual = max(Fraction(0), sum(base.values()) - TETO)
    if residual > depois:
        return "atribuicao_exige_contraprova", None
    return "medido", residual

def executar():
    banco = connection.settings_dict
    if (not getattr(settings, "HASNER_SOMBRA", False)
            or banco["HOST"] != "sombra_db" or banco["NAME"] != "sombra"
            or banco["USER"] != "leitor" or connection.vendor != "postgresql"
            or connection.schema_name != "juliani" or connection.in_atomic_block):
        raise RuntimeError("trava da sombra")
    hoje = timezone.localdate()
    ate = min(DOM, hoje, COBERTURA_ATE or hoje)
    completa = COBERTURA_ATE is not None and COBERTURA_ATE >= DOM and hoje > DOM
    contagem = Counter()
    totais = defaultdict(Fraction)
    elegiveis = {}
    linhas = []
    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_user, session_user, "
                       "current_setting('transaction_read_only')")
        if cursor.fetchone() != ("sombra", "leitor", "leitor", "on"):
            raise RuntimeError("trava SQL da sombra")
        for c in universo_da_competencia(MES, ANO).select_related("empresa").order_by("pk").iterator():
            if isento_ponto(c):
                continue
            if c.empresa_id not in elegiveis:
                janela = janela_fechamento(MES, ANO, c.empresa)
                elegiveis[c.empresa_id] = janela if (
                    janela == (date(2026, 11, 21), DOM)
                    and not competencia_entregue(c.empresa_id, MES, ANO)
                    and not periodo_trancado(c.empresa_id, MES, ANO)
                ) else None
            janela = elegiveis[c.empresa_id]
            if janela is None:
                contagem["fora_da_comp12_aberta"] += 1
                continue
            if ate < VIRADA:
                contagem["sem_cobertura_pos_virada"] += 1
                continue
            motivo, delta = medir(c, *janela, ate)
            contagem[motivo] += 1
            if delta:
                faixa = ("confirmado" if completa and c.pk in FASE_GERAL_COMPROVADA
                         else "condicional")
                contagem[faixa] += 1
                totais[faixa] += delta
                linhas.append(f"col{c.pk} {faixa} HE_a_menos_min={delta}")
    print(f"janela={'completa' if completa else 'parcial'} ate={ate}")
    for linha in linhas:
        print(linha)
    for faixa in ("confirmado", "condicional"):
        if faixa == "confirmado" and (not completa or not FASE_GERAL_COMPROVADA):
            print("confirmado=[nao verificado]")
        else:
            print(f"{faixa} colabs={contagem[faixa]} HE_a_menos_min={totais[faixa]}")
    for motivo, total in sorted(contagem.items()):
        if motivo not in {"confirmado", "condicional"}:
            print(f"{motivo} colabs={total}")

logging.disable(logging.CRITICAL)
try:
    executar()
except Exception:
    raise SystemExit("sonda interrompida [nao verificado]") from None
```

## 4. Brief atualizado para o construtor

**Entrega.** Apurar pela vigência do **dia de início da jornada**, incluindo a semana mista e o residual civil dos regimes especiais. Resolver carga e repousos separadamente. Compor a semana uma vez depois de reunir fatos admitidos de todas as fases do vínculo, com identidade de cada turno e sem duplicar as classificações. PA9 mantém o TXT em horas e exige que o DP troque **Horas mês para 210**, com vigência em 16/12, antes do cálculo de dezembro no Domínio. PA10 manda o que só se conhece depois do dia 20 para a folha seguinte **uma vez**, identificado com origem dezembro, sem TXT de reposição. `app/docs/PROMPTS.md:3651,3680,3733,3751` · `app/docs/LEIS.md:64,77,115–119` · `app/ponto/services/fechamento.py:2

[truncado em 20000 de 29924 caracteres]

## 17/12 17:40 · sessao ed924a4c56a7 · PAUTA-09-TERCEIRO-LADO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132

A cópia confirma que uma única célula de folga basta para a janela parcial retornar previsto `0` e entrar na Pauta. O teste existente cria essa célula em 05/09 e espera a filha `pago 60 -> devido 0`. A identidade Git da cópia e a causa por colaborador na sombra ficam [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:70–72,195–209`

## 1. De onde saem os dois zeros

`somente_leitura=True, calcular_devido=True` apura em memória, inclusive nas competências guardadas. `horas_trabalhadas` vem dos períodos do motor, com acréscimo dos pares de dias órfãos apurados e das folgas trabalhadas sem escala certa. Já `grade_do_fechamento` abre a janela da empresa e lê `CelulaDia` e sua ata. O mensal soma o previsto e conta os dias de `trabalho` e `ausencia`. O realizado usa os mesmos tipos e soma `min(realizado da ata, previsto do dia)`. Assim, uma janela respondida pode zerar os dois campos se nenhum dia entrar na soma ou se todos os dias que entrarem tiverem previsto zero, mesmo com períodos positivos no motor. `app/ponto/services/fechamento.py:646–651,720–780,965–972,1216–1224,1258–1310,1356–1362` · `app/ponto/motor_calculo_v2.py:315–321` · `app/folha/export.py:47–51,329–338` · `app/ponto/services/dia_pago.py:421–438`

| Condição | Efeito comprovado na árvore |
|---|---|
| **Dia sem célula** | A linha `sem_celula` sai com `0/0` e fica fora das duas somas. Se todos os dias que a grade considera dentro estiverem assim, o mensal devolve `None`. Basta um dia respondido, inclusive uma folga, para a soma parcial retornar número. O motor pode apurar o dia sem célula pela fatia da escala. `app/escala/services/leitor_celula.py:515–526` · `app/ponto/services/fechamento.py:280–312,1289–1310,1334–1345` |
| **Vínculo encerrado ou trocado** | `fora_vinculo` é a resposta da grade nas bordas da **vida do colaborador**, conforme admissão, demissão efetivada e fatos na ata. Uma janela inteira desse tipo responde zero. A vigência da **escala** é outra consulta. Um vínculo histórico vale nos dias que cobre e a troca regular divide a apuração em fatias. Uma lacuna ou geradora fora de vigência pode deixar o dia sem resposta da escala e zerar o fallback do previsto. Se a lista de vínculos carregados tiver entradas e uma batida ficar fora das fatias, a passada de órfãos pode preservar os pares em `horas_trabalhadas`. Uma ata com previsto já lavrado continua sendo lida pelo valor lavrado. `app/escala/services/leitor_celula.py:38–64,517–552` · `app/escala/alimentacao.py:213–224,281–299` · `app/escala/utils.py:2417–2432` · `app/ponto/services/fechamento.py:863–868,965–1008,1037–1054,1218–1224` |
| **Escala sem marcos** | Sem previsto lavrado, uma célula de trabalho consulta o juiz do previsto. Ele devolve `0` se faltar entrada ou saída no DNA ou no template que o vínculo lê. O teto diário então zera o realizado da soma mesmo com minutos positivos na ata. A ausência só dos marcos de pausa permite previsto positivo. Se a ata já trouxer `0`, o leitor usa esse valor diretamente. Uma falha técnica de leitura da grade cai em `None`. `app/escala/services/leitor_celula.py:527–552` · `app/escala/models.py:335–353,1237–1272` · `app/escala/utils.py:2421–2435,2474–2480` · `app/ponto/services/dia_pago.py:425–437` · `app/ponto/services/fechamento.py:1334–1345` |
| **12x36** | A foto do mês e a âncora do vínculo podem decidir trabalho ou folga. Sem foto e sem âncora válida, o template pode devolver `None`. O gerador pode gravar `trabalha=None` e, sem tipo lavrado, a grade lê `indefinido`, que fica fora das somas. Uma ata `trabalho` com `sem_ancora` ainda pode trazer previsto positivo. A folga decidida do 12x36 segue o filtro comum, e o motor pode lançar a batida como folga trabalhada. O ramo de fase indefinida também alcança o 24x48. `app/escala/models.py:944–957,1411–1440,1452–1463,1503–1510` · `app/ponto/portas/celula.py:1443–1456` · `app/escala/services/leitor_celula.py:525–554` · `app/escala/utils.py:1905–1956` · `app/ponto/motor_calculo_v2.py:2747–2778` |
| **Outra** | `folga`, `falta`, `indefinido` e qualquer outro tipo fora de `trabalho`/`ausencia` ficam fora das somas. Uma folga pode ter realizado lavrado e ainda contribuir `0/0` ao mensal. Se o motor a apurar como folga sem escala certa, suas horas entram em `horas_trabalhadas`. Em trabalho ou ausência com previsto positivo, ata sem realizado ou dia sem par pode zerar só o realizado. Em intermitente convocado, a grade também pode obter o próprio previsto do realizado. `app/escala/utils.py:1332–1345,1919–1945,2199–2227` · `app/ponto/services/cartorio.py:773–776` · `app/ponto/services/dia_pago.py:421–438` · `app/ponto/services/fechamento.py:1195–1224,1289–1296` |

No raspado x_3, `col155`, `col212` e `col610` têm devido `0/0` com `189,18 h`, `165,61 h` e `132,88 h`, respectivamente. `col112` tem `10.560 → 3.300` de previsto e `6.870 → 266` de realizado. O `dias_previstos=1` de `col212` implica que entrou um dia `trabalho` ou `ausencia` com previsto zero. A causa dos quatro casos e o total por causa seguem [nao verificado]. `app/ponto/services/fechamento.py:1292–1296`

## 2. Sonda para 09/2026

O roteiro usa o universo e o comparador de x_2, filtrando os quatro campos de minutos e dias pedidos. Conta batidas apuráveis por **data civil local**, como na seleção dos dias órfãos, e mostra tanto o recorte de vida da grade quanto os dias atribuídos a um vínculo de escala. `causa` identifica um mecanismo observado quando há redução e um único tipo de sinal. Casos mistos ou sem sinal único saem como `outra`, com os sinais disponíveis. A leitura atual não estabelece a origem histórica do pago. Sintaxe e ramos sintéticos da classificação conferidos em memória. Execução em Django e na sombra [nao verificado]. `bin/sonda_leitura.sh:42–45,214–241` · `app/ponto/services/fechamento.py:1003–1008,1356–1362` · `app/ponto/turnos.py:52–55,2992–3029` · `app/escala/alimentacao.py:281–299` · `app/ponto/portas/regen_exportada.py:77–84,342–346` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–76`

```python
from collections import Counter
from json import dumps

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.models import TipoEscala
from folha.export import competencia_entregue, grade_do_fechamento
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import _diferente, valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia
from ponto.turnos import batidas_apuraveis, data_local

MES, ANO = 9, 2026
CAMPOS = ("minutos_previstos", "minutos_realizados", "dias_previstos", "dias_incertos")
CAUSAS = ("dia_sem_celula", "vinculo_encerrado_ou_trocado", "escala_sem_marcos", "12x36", "outra")
TIPOS = {"trabalho", "ausencia", "falta", "folga", "indefinido", "fora_envelope",
         "fora_vinculo", "sem_celula"}
CICLOS = {codigo for codigo, _ in TipoEscala.CICLO_CHOICES}
PREVISTOS = {"trabalho", "ausencia"}


def dia_sinal(linha, celula, vinculo, ha_vinculos, com_batida, demissao, celulas):
    tipo = linha["tipo_dia"]
    previsto = linha["minutos_previstos"]
    if tipo == "fora_vinculo":
        if not com_batida:
            return None
        return "vinculo_encerrado_ou_trocado" if demissao and linha["data"] >= demissao else "outra"
    if vinculo is None and (ha_vinculos or getattr(celula, "escala_geradora_id", None)):
        if tipo == "sem_celula" or (tipo in PREVISTOS and previsto == 0):
            return "vinculo_encerrado_ou_trocado"
    if tipo == "sem_celula":
        return "dia_sem_celula"
    if vinculo is not None and celula is not None and previsto == 0:
        if vinculo.tipo_escala.tipo_ciclo == TipoEscala.CICLO_12x36:
            if linha["sem_ancora"] or celula.trabalha is None:
                return "12x36"
        if tipo in PREVISTOS and celula.trabalha is True:
            hi, hf, _, _ = vinculo.marcos_do_dia(linha["data"], celulas=celulas)
            if hi is None or hf is None:
                return "escala_sem_marcos"
    if com_batida and (tipo not in PREVISTOS or previsto == 0):
        return "outra"
    return None


def diagnostico(colab, dias):
    ini, fim = janela_fechamento(MES, ANO, colab.empresa)
    celulas = celulas_do_periodo([colab.pk], ini, fim)
    vinculos = escalas_do_periodo(
        colab.pk, ini, fim, mais={cel.escala_geradora_id for cel in celulas.values()},
    )
    inicio_busca, fim_busca = limites_das_batidas_da_apuracao(ini, fim)
    datas_com_batida = {
        data_local(ts) for ts in batidas_apuraveis(colab, inicio_busca, fim_busca)
        .values_list("timestamp", flat=True)
    }
    tipos, tipos_com_batida = Counter(), Counter()
    sinais, dias_por_vinculo = Counter(), Counter()
    dentro_vida = sem_celula_com_vinculo = com_batida = 0
    for linha in dias:
        data, tipo = linha["data"], linha["tipo_dia"]
        celula = celulas.get((colab.pk, data))
        vinculo = vinculo_do_dia(colab.pk, data, vinculos, celulas=celulas)
        bateu = data in datas_com_batida
        rotulo = tipo if tipo in TIPOS else "outro_tipo"
        tipos[rotulo] += 1
        if bateu:
            tipos_com_batida[rotulo] += 1
        dentro_vida += tipo != "fora_vinculo"
        com_batida += bateu
        if tipo != "fora_vinculo" and vinculo is not None:
            dias_por_vinculo[vinculo.pk] += 1
            sem_celula_com_vinculo += tipo == "sem_celula"
        sinal = dia_sinal(linha, celula, vinculo, bool(vinculos), bateu,
                          colab.data_demissao, celulas)
        if sinal is not None:
            sinais[sinal] += 1

    return {
        "janela": [ini.isoformat(), fim.isoformat()],
        "dias_na_vida_pela_grade": dentro_vida,
        "dias_dentro_do_vinculo": sum(dias_por_vinculo.values()),
        "tipo_dia": dict(tipos),
        "dias_sem_celula": tipos["sem_celula"],
        "dias_sem_celula_com_vinculo": sem_celula_com_vinculo,
        "dias_sem_celula_fisica": len(dias) - len(celulas),
        "dias_com_batida": com_batida,
        "tipo_dia_com_batida": dict(tipos_com_batida),
        "vinculos_na_janela": [
            {
                "inicio": v.data_inicio.isoformat(),
                "fim": v.data_fim.isoformat() if v.data_fim else None,
                "ativa": v.ativa,
                "ciclo": v.tipo_escala.tipo_ciclo if v.tipo_escala.tipo_ciclo in CICLOS else "outro_ciclo",
                "dias_pela_juiza": dias_por_vinculo[v.pk],
            }
            for v in sorted(vinculos, key=lambda v: (v.data_inicio, v.pk))
        ],
        "sinais_em_dias": dict(sinais),
    }


if connection.settings_dict["NAME"] != "sombra":
    raise SystemExit("so_na_sombra")

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    agora = timezone.now()
    elegiveis = set(universo_da_competencia(MES, ANO).values_list("pk", flat=True))
    com_mensal = set(FechamentoMensal.objects.filter(mes=MES, ano=ANO)
                     .values_list("colaborador_id", flat=True))
    universo = elegiveis | com_mensal
    entrega, estados = {}, Counter()
    causas = Counter(dict.fromkeys(CAUSAS, 0))

    for colab in Colaborador.objects.filter(pk__in=universo).select_related("empresa").order_by("pk"):
        pk = colab.pk
        empresa = colab.empresa_id
        if empresa not in entrega:
            entrega[empresa] = competencia_entregue(empresa, MES, ANO)
        if not entrega[empresa]:
            estados["nao_entregue"] += 1
            continue
        pago = valores_do_gravado(colab, MES, ANO)
        if pago is None:
            estados["sem_gravado"] += 1
            continue
        if pk not in elegiveis:
            estados["fora_do_universo"] += 1
            continue

        devido = recalcular_fechamento_mes(
            MES, ANO, colaborador_ids=[pk], somente_leitura=True,
            calcular_devido=True, propagar_falha=True, agora=agora, retornar_objeto=True,
        ).get(pk)
        if devido is None:
            estados["sem_devido"] += 1
            continue

        pares = {campo: [pago[campo], getattr(devido, campo)] for campo in CAMPOS}
        mudaram = [campo for campo, (p, d) in pares.items() if _diferente(p, d)]
        if not mudaram and devido.minutos_previstos is not None:
            estados["sem_diferenca_alvo"] += 1
            continue

        dias = grade_do_fechamento(devido)["dias"]
        if devido.minutos_previstos is None:
            dentro = [linha for linha in dias if linha["tipo_dia"] != "fora_vinculo"]
            if not dentro or any(linha["tipo_dia"] != "sem_celula" for linha in dentro):
                raise RuntimeError(f"col{pk} devido_sem_grade")
        if not mudaram:
            estados["sem_diferenca_alvo"] += 1
            continue

        dados = diagnostico(colab, dias)
        reduziu = any(float(pares[c][0] or 0) > float(pares[c][1] or 0) for c in mudaram)
        sinais = dados["sinais_em_dias"]
        causa = next(iter(sinais)) if reduziu and len(sinais) == 1 else "outra"
        causas[causa] += 1
        estados["com_diferenca_alvo"] += 1
        print(f"col{pk}", dumps({
            **dados, "causa": causa, "campos_diferentes": mudaram, "pago_x_devido": pares,
            "horas_trabalhadas_pago_x_devido": [
                float(pago["horas_trabalhadas"]) if pago["horas_trabalhadas"] is not None else None,
                devido.horas_trabalhadas,
            ],
        }, sort_keys=True))

    if sum(estados.values()) != len(universo):
        raise RuntimeError("universo_inconsistente")
    print(dumps({"causas": dict(causas), "estados": dict(estados), "universo": len(universo)},
                sort_keys=True))
```

## 3. Onde fica a guarda

**A decisão fica em `_medir`, junto ao `sem_devido` atual. A contagem vem do fechamento, da mesma `_g` usada para calcular o devido.** O serviço pode devolver, sob pedido, a contagem de `sem_celula` no recorte que já usa para `_dentro`, assim como `coletar_furos` transporta um dado da própria passada. Com contagem positiva, o comando informa o número de dias e põe o colaborador em `sem_devido` antes de montar `com_diferenca`. Isso pega tanto o zero do caso C quanto um devido parcial positivo. Uma janela inteira de folgas decididas passa com zero. `app/ponto/services/fechamento.py:658–671,1258–1260,1289–1296` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125–139,163–164` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195–209`

O recorte importa. No fechamento, `_dentro` significa a vida que a grade considera dentro. O teste da célula única sequer cria `EscalaColaborador`. Exigir vigência de escala nessa guarda deixaria o próprio caso C passar. Com o recorte da grade, uma lacuna de escala que apareça como `sem_celula` pede abstenção, enquanto `fora_vinculo` e uma troca com dias respondidos passam. Escala sem marcos, 12x36 indefinido e os demais zeros com célula passam por essa guarda de cobertura, salvo se a janela também tiver `sem_celula`. Uma regra da Pauta para barrar esses outros casos por si só fica [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:36–53,70–72,195–209` · `app/escala/services/leitor_celula.py:515–552` · `app/ponto/services/fechamento.py:1289–1296`

**`_dias_sem_decisao` existe e responde à retenção do espelho.** Ele recorta por admissão e demissão, exige vigência de escala quando a célula falta, só marca a falta em dia passado e exclui o dia da demissão desse ramo. Também pode devolver `sem_celula` para uma célula existente sem veredito, além de devolver motivos por vereditos acusatórios. O fechamento já consulta esse leitor indiretamente para `motivos_espelho`. Para a guarda desta Pauta, contar o `tipo_dia` na grade que produziu os números reaproveita a decisão existente e evita aplicar a regra de retenção a uma pergunta diferente. `app/folha/export.py:1337–1362,1387–1445,1448–1454` · `app/ponto/services/fechamento.py:1311–1315`

## 17/12 17:37 · sessao a429be6933eb · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: app/ponto/tests/folha_c89_sonda.py:40

Entreguei os cinco arquivos da parte E. Usei a c95 do histórico local (`58fbe889e`) como texto de partida para preservar a prova financeira por ID e a comparação antes e depois da fila citadas no laudo. [Lançador](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/scripts/folha_c21_sessao.sh:1) · [Sonda](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c89_sonda.py:1) · [Junção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c89_juntar_diff.py:1) · [Custo e template](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c20_custo_e_diff.py:1) · [Testes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:1)

- A prova de setembro usa os 38 campos comuns às duas árvores, inclusive depois do rollback. `app/ponto/tests/folha_c89_sonda.py:40`, `app/ponto/tests/folha_c89_sonda.py:662`
- A expectativa de alvos é calculada pelo instrumento. A junção recusa pedido faltante e restringe o efeito da guarda ao alvo identificado. `app/ponto/tests/folha_c89_sonda.py:423`, `app/ponto/tests/folha_c89_sonda.py:501`, `app/ponto/tests/folha_c20_custo_e_diff.py:278`, `app/ponto/tests/folha_c89_juntar_diff.py:165`
- Cada rodada registra o MD5 da lavra e a data de referência. A junção exige igualdade. O lançador declara que os dois snapshots são escritos na sombra antes do rollback da sonda. `app/ponto/tests/folha_c89_sonda.py:700`, `app/ponto/tests/folha_c89_juntar_diff.py:189`, `app/scripts/folha_c21_sessao.sh:3`, `bin/sombra.sh:157`
- Quando falta um símbolo das outras partes, a medição dependente sai como `nao medido nesta arvore`, com o nome do símbolo. A leitura HOJE passou no ensaio sem banco. `app/ponto/tests/folha_c89_sonda.py:589`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

**Saída local.** O diff dos cinco arquivos passou em `git apply --check --reverse`. A sintaxe do Bash e dos quatro arquivos Python passou. A suíte local incluiu os oito casos do instrumento e cinco casos existentes. `app/scripts/folha_c21_sessao.sh:1`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:104`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:24`

```text
Ran 13 tests in 0.280s

OK
```

### RED e mutantes

Contra a c95, os quatro testes deram `FAILED (failures=2, errors=2)`. Setembro tentou ler a coluna removida, a junção aceitou o alvo ausente, o carimbo da lavra saiu em SHA-256 e a fila falhou ao importar `_pedido_financeiro`. A c95 já recusava hashes divergentes. O RED da lavra caiu na exigência de emitir o MD5. Cada mutante abaixo foi aplicado separadamente, derrubou o teste indicado com `rc=1` e foi revertido. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:137`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:175`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:206`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

**A.** Reintroduz `projecao_lavrada` na consulta de setembro. Cai `test_RED_setembro_povoado_depois_de_reverter_coluna` por coluna ausente após o rollback. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:137`

```diff
diff --git a/app/ponto/tests/folha_c89_sonda.py b/app/ponto/tests/folha_c89_sonda.py
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -71,5 +71,5 @@
     if empresa is not None:
         linhas = linhas.filter(colaborador__empresa_id=empresa)
-    return linhas.order_by('colaborador_id').values(*CAMPOS_GRAVADO)
+    return linhas.order_by('colaborador_id').values(*CAMPOS_GRAVADO, 'projecao_lavrada')
 
 
```

**B.** Qualquer guarda passa a dispensar a recusa de pedidos faltantes. Cai `test_RED_guarda_de_um_alvo_preserva_a_recusa_e_os_deltas_dos_outros` porque a junção aceita o alvo ausente. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:175`

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -173,5 +173,5 @@
     baixados = {tuple(foto['alvo']) for foto in pedidos.values() if foto['decisao'] == 'baixa'}
     guardas = {pk: tuple(alvo) for pk, alvo in guardados.items() if pk in pedidos}
-    if faltantes := esperados - baixados - set(guardas.values()):
+    if (faltantes := esperados - baixados - set(guardas.values())) and not guardas:
         raise ValueError(f'{nome}: pedidos ausentes (contagem={len(faltantes)}) {sorted(faltantes)}')
     alvos = {tuple(alvo) for alvo in ato['alvos']}
```

**C.** Remove a comparação do MD5 entre as rodadas. Cai `test_RED_lavras_distintas_recusadas_pelo_md5_lido` porque a junção aceita duas lavras distintas na mesma data. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:206`

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -188,5 +188,5 @@
 
 def juntar(hoje, novo):
-    for campo in ('versao', 'agora', 'banco', 'schema', 'rubricas', 'hash_lavra', 'data_ref_lavra',
+    for campo in ('versao', 'agora', 'banco', 'schema', 'rubricas', 'data_ref_lavra',
                   'reversao_transacao'):
         if hoje[campo] != novo[campo]:
```

**D.** Ignora a indisponibilidade registrada e tenta drenar a fila. Cai `test_RED_simbolo_ausente_tem_nome_e_hoje_roda` por falha de importação de `_pedido_financeiro`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

```diff
diff --git a/app/ponto/tests/folha_c89_sonda.py b/app/ponto/tests/folha_c89_sonda.py
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -589,5 +589,5 @@
 def medir_candidata(agora, *, falta_fila):
     hashes = hash_09()
-    if falta_fila:
+    if False and falta_fila:
         indisponivel = nao_medido(falta_fila)
         return {
```

### Casos da c95 fora desta volta

- `test_RED_consumidor_real_lavra_e_baixa_antes_do_novo`, `test_RED_sonda_acusa_ausente_mesmo_com_outro_pedido_valido`, `test_RED_feriado_sem_o_callback_proprio_acusa_falta_de_evidencia`, `test_RED_pedido_sem_carimbo_financeiro_ou_sem_baixa_e_erro`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:209` na c95.
- `test_RED_template_exige_alvo_elegivel_que_o_ato_omitiu`, `test_RED_template_reprova_mudanca_na_celula_entregue_com_alvos_validos_regenerados`, `test_RED_template_reprova_lavra_entregue_mesmo_quando_a_previsao_concorda`, `test_RED_template_e_porta_veem_empresa_entregue_apos_transferencia`, `test_RED_template_exige_celula_fora_do_universo_do_mensal`, `test_RED_template_envia_o_dia_da_previsao_ao_ato`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:259` na c95.

Execução na sombra, totais reais de colaboradores e minutos, suíte completa e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

LEI-AKITA | padrao=n/a (medida) | app/ponto/tests/folha_c89_sonda.py:1

## 17/12 17:32 · sessao dc7cbd342717 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/ponto/motor_calculo_v2.py:2122

O diff está pronto nos três arquivos do brief. `_intervalos_da_jornada` soma em segundos as pontas efetivas dos pares do dia da jornada, incluindo o trecho R3. Até 240 min, a duração cadastrada sem pausa batida gera desconto e indenização zero. Acima do limite, o cadastro abastece um único saldo diário, rateado pelos minutos disponíveis em cada par. [app/ponto/motor_calculo_v2.py:2120] [app/ponto/motor_calculo_v2.py:2128] [app/ponto/motor_calculo_v2.py:2148] [app/ponto/motor_calculo_v2.py:2905]

**LEI-AKITA padrao=Single Writer Principle**. A decisão fica no escritor das medidas diárias de intervalo. [app/ponto/motor_calculo_v2.py:2106]

### Valores que mudaram

T = trabalho, D = desconto, I = indenização. Valores em minutos.

| Caso | Base c55 T/D/I | Entrega T/D/I |
|---|---:|---:|
| 240 min, flag `False` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 180/60/0 | 240/0/0 | [nao verificado]
| 240 min, flag `True` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 240/0/60 | 240/0/0 | [nao verificado]
| B-I27c, 60 declarados, execução isolada do motor [teste:4279](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_o280_bateria_da_lei.py:4279) | 90/60/0 | 150/0/0 | [nao verificado]
| Dois pares de 120 min [teste:104](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:104) | 180/60/0 | 240/0/0 | [nao verificado]
| 260 min brutos, 240 efetivos [teste:120](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:120) | 180/60/0 | 240/0/0 | [nao verificado]
| Controle c55 de 210 min, par fechado e trecho R3 [teste:133](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:133) | 150/60/0 | 210/0/0 | [nao verificado]

No controle R3 de 210 min, o par passa de 0 para 30 min trabalhados e a cauda de 150 para 180. Acrescentei um dia de 280 min para manter a prova do rateio de 30/30 min. Os controles de 241 min, 240 min e 1 segundo, dois pares somando 241 min e janela posicionada em 240 min passaram nos dois lados. [app/ponto/tests/test_intervalo_pre_assinalado.py:54] [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

**Verificação local.** `git diff --check` e compilação em memória dos três arquivos passaram. Com substitutos em memória para Django e ORM, os 19 testes tiveram cinco falhas de asserção na base e passaram na entrega. A execução isolada do B-I27c mediu 90/60/0 e 150/0/0. O runner oficial parou no import de `django.core`. A suíte oficial e o B-I27c integrado ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [app/ponto/tests/test_o280_bateria_da_lei.py:4279] [nao verificado]

### Mutantes

Cada bloco passou separadamente em `git apply --check` a partir da raiz da cópia. As falhas abaixo foram observadas na execução isolada. [app/ponto/motor_calculo_v2.py:2106] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [nao verificado]

**C56 — limite exclusivo.** Em 240 min, volta a descontar 60 com flag `False` e a indenizar 60 com flag `True`. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) < 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — limite por par.** No dia de 120 + 121 min, o trabalho sobe de 181 para 241 e o desconto cai a zero. [app/ponto/tests/test_intervalo_pre_assinalado.py:104]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and max(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — batidas brutas.** Usa 260 min no limiar e derruba o trabalho de 240 para 180 min. [app/ponto/tests/test_intervalo_pre_assinalado.py:120]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,4 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        segundos_brutos = sum(max(0, (s - e).total_seconds()) for e, s, _, _ in pares)
+        dia_curto_sem_batida = not tem_batida and por_duracao and segundos_brutos <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — regra estendida ao intervalo com horário.** No par 09:00–13:00, apaga o desconto de 60 e eleva o trabalho de 180 para 240. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and sum(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — segundos truncados.** Em 240 min e 1 segundo, apaga o desconto de 60. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) // 60 <= 240
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — corte removido.** Reproduz as cinco falhas da base e devolve 90/60/0 ao motor isolado no B-I27c. [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:120] [app/ponto/tests/test_intervalo_pre_assinalado.py:133] [app/ponto/tests/test_o280_bateria_da_lei.py:4279]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = False
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C55 — saldo novo no R3.** No dia de 280 min, muda o rateio de 30/30 para 30/60. No dia de 210 min, o leitor passa de uma para duas chamadas. [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2966,3 +2966,3 @@
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[_d_a])
+                next(medidas_por_dia[_d_a])
                 try:
```

**C55 — pausa posicional ignorada.** O primeiro par cai de 120 para 60 min trabalhados e a cauda perde 10 min de indenização. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2887,4 +2887,2 @@
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[_d_a] = {pausa[1]: (pausa,)}
                     else:
```

**C55 — flag forçada.** A jornada de 720 min troca T/D/I de 660/60/0 para 720/0/60. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2110,2 +2110,3 @@
                     for _, _, janela, intervalos in pares]
+        indenizavel = True
         pausas_posicionais = pausas_posicionais or {}
```

**C55 — tolerância no déficit.** Zera a indenização de 10 min na cauda. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,2 +2151,4 @@
         )
+        if tem_batida and 0 < suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = indenizado = 0
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
```

**C55 — indenização no primeiro vão.** Muda a distribuição de 0/0/30 para 0/30/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:262]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2153,3 +2153,3 @@
         # Sem vão reconhecido, o maior par fechado carrega a rubrica, como nos controles de dobra.
-        portador = max((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
+        portador = min((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
                        default=max(range(len(pares)), key=lambda i: pares[i][2][1] - pares[i][2][0]))
```

**C55 — pausa batida apagada no par curto.** Troca T/D de 270/60 para 330/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:228]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2141,2 +2141,4 @@
             desconto_base = self._intra_real(pausas_na_base) + sem_horario_na_base
+            if dentro and segundos <= 360 * 60:
+                desconto = desconto_base = 0
             sem_batida = desconto if descontar_cadastro else 0
```

**C55 — duração declarada ignorada.** Troca T/D de 660/60 para 720/0 com flag `False`. [app/ponto/tests/test_intervalo_pre_assinalado.py:70]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2123,3 +2123,3 @@
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
-        saldo_sem_horario = cadastrado if descontar_cadastro and por_duracao else 0
+        saldo_sem_horario = 0
         medidas = []
```

**C55 — janela posicionada ignorada.** Troca T/D de 660/60 para 720/0 no par de 12 h. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2132,3 +2132,3 @@
             bruto += bruto_base
-            pausas = self._intervalos_na_janela(e, s, janelas) if descontar_cadastro else dentro
+            pausas = () if descontar_cadastro else dentro
             pausas_na_base = pausas if fim_base == s else self._intervalos_na_janela(e, fim_base, pausas)
```

## 17/12 17:31 · sessao 885d96cd7c87 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs, os oito mutantes e a suite | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:263

- **B1.** A REGEN publica a chave quando o escritor processou o mensal e o gravado contém previstos, abonados e realizados. R7 induz a falha na primeira leitura e cobra os três campos após o commit. `app/ponto/portas/regen_exportada.py:291` · `app/chamados/tests/test_o317_b1_lavra_unica.py:263`
- **B2.** Mantive o evento e o JSON do pedido durável com a chave já lavrada. A etapa financeira dá a chave coincidente por atendida e segue para a lavra quando a empresa ou a competência muda. A reconciliação do evento segue em ambos os casos. R5 mede quando a vizinha lavra e quando seu pedido recebe baixa. R8 cobra a pergunta com uma só lavra e, em outro caso, a lavra na competência relida após a mudança de corte. `app/ponto/portas/celula.py:1516` · `app/ponto/services/fechamento.py:717` · `app/chamados/reconciliador.py:1591` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`
- **B3.** Os testes distinguem pré-condições com `fixture:` e identificam o defeito pelo número do RED. R9 passa à porta da batida a mesma instância que saiu do par. `app/chamados/tests/test_o317_b1_lavra_unica.py:83` · `app/chamados/tests/test_o317_b1_lavra_unica.py:352`

O passivo chama a REGEN. Os sinais de escala e o cadastro futuro também entram pela porta de célula. O consumidor de célula é o chamador localizado que passa `pedido_regen` ao escritor mensal. O POST de recálculo chama o mesmo escritor com os parâmetros usuais. `app/chamados/services/passivo_validado.py:543` · `app/escala/signals.py:73` · `app/ponto/services/cadastro_futuro.py:65` · `app/chamados/reconciliador.py:1650` · `app/ponto/views.py:1276`

Conferi sintaxe, mensagens das asserções, trechos isolados da regra e `git apply --check` dos oito blocos. Execução em PostgreSQL, motivo observado do RED na B2, morte dos mutantes, suíte e efeito em produção [nao verificado]. [nao verificado]

LEI-AKITA padrao=Single Writer Principle · origem=`app/chamados/services/passivo_validado.py:515` · testemunha=`app/ponto/portas/regen_exportada.py:291` · RED=`app/chamados/tests/test_o317_b1_lavra_unica.py:128`

### Mutantes independentes

**a — R1, R2 e R3.** A batida volta a pedir a lavra coberta, podendo repetir as escritas, apagar o retrato ou abrir outra Pauta. `app/chamados/tests/test_o317_b1_lavra_unica.py:128` · `app/chamados/tests/test_o317_b1_lavra_unica.py:136` · `app/chamados/tests/test_o317_b1_lavra_unica.py:144`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -271,10 +271,8 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
-        opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
-                              dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
+                              dias_da_jornada=tuple(sorted(dias)), serializar=True)
 
 
 # ------------------------------------------------------------------ E3 PORTA (E3-BATIDA-PORTA)
```

**b — R5 direto e R8.** A célula perde a chave do par e volta a pedir o mensal coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -267,7 +267,7 @@
     with transaction.atomic():
         _n = 0
         pedidos_duraveis = []
-        despacho = ({'lavras_regen': lavras_regen, 'pedidos_duraveis': pedidos_duraveis}
+        despacho = ({'lavras_regen': set(), 'pedidos_duraveis': pedidos_duraveis}
                     if lavras_regen is not None else {})
         for _ec, _de, _ate in _plano:
             # O HORIZONTE (estender a regeneracao ate o fim da competencia atual) e do vinculo ATIVO, como era:
```

**c — R4.** O hash igual impede publicar a chave e deixa a lavra repetir. `app/chamados/tests/test_o317_b1_lavra_unica.py:161`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,7 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
+        if (lavras_regen is not None and lavrados and _h_antes != _h_depois and _depois
                 and all(_depois[campo] is not None for campo in (
                     'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
                 ))):
```

**d — R5 direto e durável.** Filtrar só por empresa e colaborador cala a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1531,7 +1531,8 @@
         chave = chaves_por_dia[cel.data]
         # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+                                                  if any(k[:2] == chave[:2] for k in lavras_regen or ())
+                                                  else pedido))
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2202,7 +2202,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if any(k[:2] == (atual.empresa_id, colaborador_id) for k in lavras_regen or ()):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
```

**e — R6.** O conjunto global sobrevive ao rollback e cala a batida seguinte, mesmo em outra instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:256`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,13 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_regen_vazadas = set()
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    lavras_regen = _lavras_regen_vazadas
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -271,7 +275,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_regen_vazadas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**f — R7.** O contador publica a chave com a grade ausente e impede a recuperação no commit. `app/chamados/tests/test_o317_b1_lavra_unica.py:293`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,10 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
-                and all(_depois[campo] is not None for campo in (
-                    'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
-                ))):
+        if lavras_regen is not None and lavrados:
             chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano)
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
```

**g — R8.** Sumir com o evento coberto tira a pergunta do dia e o pedido após a mudança de corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:334` · `app/chamados/tests/test_o317_b1_lavra_unica.py:350`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1529,9 +1529,9 @@
                      for (mes, ano), dia in representante.items()}
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
-        # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
-        emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+        if lavras_regen and chave in lavras_regen:
+            continue
+        emitir_evento_celula(cel, pedido_recalculo=pedido)
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

**h — R9.** O atributo fica na instância marcada e cala a próxima batida dessa instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:368`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -258,8 +258,6 @@
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
                 restaurar.callback(setattr, colab, '_lavras_regen_do_plantio', colab._lavras_regen_do_plantio)
-            else:
-                restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
 
```

## 17/12 17:30 · sessao d5aacae40baf · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:1136

1. **Os dois `test_I23_*`** falhavam porque o recorte da k5 suprimia a linha `I23`. Ambos exigem exatamente uma linha antes de conferir a contagem. Restaurei da base o bloco que começa em `I4b`, incluindo `I23`. Mantive `I5f` como violação, `I5g` como informativo e fiz `I5a` contar o recorte de cobrança de `I5f`. A cronologia desconhecida fica no dry. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306` `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/chamados/management/commands/auditar_invariantes_chamados.py:718` `app/chamados/management/commands/auditar_invariantes_chamados.py:1136`
2. **`test_MORDE_sem_catch_recusa_crua_nas_tres_portas`** falhava na busca da âncora. Atualizei o mutante para remover somente `UniversoMudouSobATrava` do `except` de três tipos. A asserção continua exigindo a exceção crua nas três portas. Reproduzi a falha da âncora antiga e recompilei a atual com o helper do selo. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:298` `app/chamados/services/disputa_emissao.py:1423`
3. **`test_MORDE_abrir` e `test_abrir_assegura_toda_saida_com_o_dia_do_ponto`** falhavam porque o juiz AST reconhecia a recusa do dono desligado, mas ainda exigia dia da recusa da canônica encerrada pelo desligamento. O selo agora admite a tupla sem linha sob essas duas guardas explícitas. Uma saída com linha continua exigindo o dia do juiz. Rodei os dois métodos isolados do Django. Ambos reproduziram o RED na k5, passaram na cópia e falharam com os dois mutantes de contrato abaixo. `app/chamados/models.py:3503` `app/chamados/models.py:3581` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`
4. **`test_RED_repasse_recusa_so_as_identidades_encerradas`** tinha erro de fixture. A abertura dispara a relavra. Sem adesão anterior, o cartório pode carimbar `nunca_bateu`, e a tela exclui a célula antes de chamar o agrupador. A fixture agora grava um par fechado antes dos dois dias testados, mantém a relavra real e reserva a emissão para o repasse da tela. O teste também exige a trilha com motivo `identidades_recusadas`. `app/chamados/signals.py:233` `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1515` `app/chamados/services/disputa_emissao.py:825` `app/chamados/services/acoes_disputa.py:226` `app/chamados/tests/test_desligado_porta_do_chamado.py:294` `app/chamados/tests/test_desligado_porta_do_chamado.py:365`

Conferi o `git diff --numstat 35ae89c42` arquivo a arquivo. São 105 caminhos, com alteração nesta volta em quatro. O auditor ficou em `+14/-4` contra a base, e o bloco restaurado coincide com ela linha a linha. O `git diff --check` da volta passou. Contra a base da obra, ele ainda aponta uma linha vazia no fim de arquivo que já vinha da k5. `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/colaboradores/tests/test_desligar_guards.py:68`

Os quatro casos com banco e a suíte integral ficam **[nao verificado]**. Os blocos abaixo passaram individualmente em `git apply --check` na raiz da cópia. A certificação da suíte e dos REDs fica com o Code e o opus verificador. [nao verificado]

### Mutantes da k5 refeitos

**Retirar a captura da mudança de universo.** Caem os três `test_RED_recusa_*` do agrupador e das telas de iniciar e cobrar quando a exceção escapa. Execução integrada **[nao verificado]**. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:289`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1421,5 +1421,5 @@
             return disputa
 
-    except (UniversoMudouSobATrava, RepasseDeDesligado, RepasseSemPerguntas) as exc:
+    except (RepasseDeDesligado, RepasseSemPerguntas) as exc:
         # Fora do atomic: o savepoint do repasse ja foi desfeito; o ato externo do chamador pode seguir.
         from core.observ import evento
```

**Devolver a linha antes do contrato.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por retorno anterior à validação. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3469,4 +3469,5 @@
             if linha is None and not criada and dia is None:
                 return None, False, None
+            return linha, criada, dia
             contrato_de_saida(linha, dia)
         return linha, criada, dia
```

### Mutantes adicionais

**Cura 1. Retirar a publicação de `I23`.** Caem `test_I23_nao_conta_a_REABERTURA_dentro_do_minuto` e `test_I23_conta_a_REABERTURA_adiantada` pela ausência da linha. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306`

```diff
diff --git a/app/chamados/management/commands/auditar_invariantes_chamados.py b/app/chamados/management/commands/auditar_invariantes_chamados.py
--- a/app/chamados/management/commands/auditar_invariantes_chamados.py
+++ b/app/chamados/management/commands/auditar_invariantes_chamados.py
@@ -1134,6 +1134,4 @@
                    & ~Exists(_ato_posterior_i23))))
         )
-        add('I23', 'Compensacao/SILENCIO (ato ou carimbo) > agora + 1 min',
-            PD.objects.filter(pk__in=_atos_i23.values('pergunta_id')).order_by('pk'))
         add('I19', 'pendencia_admin aberta e SEM recusa_motivo (sem dono)',
             PD.objects.exclude(pendencia_admin='').filter(recusa_motivo=''))
```

**Cura 3. Trocar a guarda do desligamento por materialização genérica.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por saída sem linha fora da recusa declarada. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3579,5 +3579,5 @@
                 ex = _canonica(_linhas_do_fato) if _linhas_do_fato else None
                 if ex is not None:
-                    if ex.encerrada_no_desligamento():
+                    if ex.materializada_em is not None:
                         return None, False, None
                     # Volta 15b (aval E1-RETRATADA-NAO-E-FATO): a canonica que o fecho de X elegeu e sobre episodio
```

**Cura 4. Retirar a recusa que desfaz o repasse vazio.** Cai `test_RED_repasse_recusa_so_as_identidades_encerradas` na exigência de aviso quando todas as identidades foram recusadas. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_desligado_porta_do_chamado.py:361` `app/chamados/services/disputa_emissao.py:1399`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1397,6 +1397,4 @@
             pendentes = perguntar_entradas_pendentes(
                 disputa, motivos_atualizados, identidades_recusadas=identidades_recusadas)
-            if (tentativas or identidades_recusadas) and not (any(tentativas) or pendentes):
-                raise RepasseSemPerguntas(MENSAGEM_RECUSA_REPASSE)
             # HX-ATA-NAO-SABE no AUTO-FECHO (30/08, corte Ronald): a resolucao abaixo
             # AFIRMA 'o juiz da jornada nao aponta marco faltante'. Quando o silencio
```

## 17/12 17:28 · sessao e7d5aea01e38 · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: revisão final do Opus para a B8 | onde: CLAUDE.md:173

## BLOQUEIO

**O bloqueio de `x_10` está encerrado.** `x_11` registra o teste da B8 executado sobre a B7 pela porta real. O helper chama `call_command`, e o diff de produção entre B7 e B8 acrescenta apenas a guarda de `minutos_previstos`. A rodada executou 30 testes e registrou as quatro falhas esperadas. `x_11_red_na_base_b7.txt:1` · `x_11_red_na_base_b7.txt:60` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:79` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`

- **A, falha da grade.** Cai no `assertIn` da linha 164, que exige a mensagem nominal para `col2`. A saída da B7 confirma o defeito de `x_7`: duas Pautas escritas, `sem_devido=0` e a filha de `col2` com `pago 60 -> devido None`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:164` · `x_11_red_na_base_b7.txt:24`
- **B, grade sem células.** Os três `subTest`, com pago `60`, `None` e `0`, chegam ao mesmo `assertIn` da linha 191 e falham pela ausência da mensagem nominal. Com `60`, a B7 escreve a Pauta parcial. Com `None` e `0`, ainda aponta diferença em `inconsistencias` e reencontra a Pauta criada na primeira iteração. Os três pagamentos estão cobertos e cada rodada exige `sem_devido=1` e nenhuma Pauta. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:185` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:191` · `x_11_red_na_base_b7.txt:33` · `x_11_red_na_base_b7.txt:42` · `x_11_red_na_base_b7.txt:51`
- **C, previsto zero válido.** O controle passa na B7 e cai com o mutante que troca `is None` por teste de falsidade. A asserção exige a filha `pago 60 -> devido 0`. A candidata registra 179 testes verdes. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:209` · `x_11_red_na_base_b7.txt:60` · `x_9_red.txt:1` · `x_9_red.txt:13`

A guarda da B8 exclui a pessoa antes de montar o plano, tanto em dry quanto em escrita. O ramo de falha da grade põe os cinco campos em `None` juntos. Os outros campos comparados recebem valores da apuração. A antiga recusa integral por ausência constava do comando e do teste. Nos cortes e avais pertinentes, a exigência é proteger o gravado, respeitar a lista fechada e levar ao DP os dois números apuráveis. Ordem de recusar o lote inteiro por ausência de apuração [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1346` · `x_1_diff.patch:1` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:188` · `app/docs/PROMPTS.md:1896` · `app/docs/CORTES.md:694`

Os blobs locais do comando e do teste batem com os índices dos diffs fornecidos. A identidade Git integral da cópia e a cronologia da primeira execução do RED [nao verificado]. `x_1_diff.patch:1` · `x_11_red_na_base_b7.txt:3` [nao verificado]

## FILA

**5 itens**, conforme `x_10_laudo_b8.md:1`.

## 17/12 17:24 · sessao 08b6d8a11005 · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: verde | proximo: registrar a regra no contrato e marcar a linha lei como RESPONDIDA | onde: x_aval_corrigido.txt:5 [nao verificado]

1. **C2.** A precisão resolve a divergência sem ampliar o literal. O aval preserva os minutos trabalhados que o motor apura. O C2 calcula uma média diagnóstica dos dias fechados e alinhados, usando a entrada e a saída reconhecidas pelo juiz menos o intervalo devolvido por ele. Um dia elegível de 240 min com 60 min cadastrados contribui com 180 min para essa média. `x_aval.txt:1` · `x_aval_corrigido.txt:3` · `app/escala/services/cadastro_realidade.py:301` · `app/ponto/juiz_batida.py:407`

   **Dinheiro e folha.** Nos leitores conferidos, o C2 gera um aviso de revisão do cadastro. O `DiaPago` recebe os períodos do motor, a exportação lê os fechamentos e a contagem de dias trabalhados para DSR usa o dia da jornada dos períodos apurados. `app/escala/services/cadastro_realidade.py:752` · `app/ponto/services/fechamento.py:1428` · `app/ponto/services/dia_pago.py:202` · `app/folha/export.py:898` · `app/ponto/motor_calculo_v2.py:2872`

   **Contagem operacional.** Sim, por causa no vigia. A assinatura C2 vem sem data e fica fora de `dias_na_lista`, mas pode pôr o colaborador na lista geral. Para um dia elegível com célula, sem porta e sem pergunta viva, isso pode trocar a causa `e` pela `d`. O contador da causa muda. O total `fio_morto_alcance` soma o dia nos dois casos. `app/escala/services/cadastro_realidade.py:316` · `app/escala/services/cadastro_realidade.py:1297` · `app/chamados/services/vigia_fio.py:198` · `app/chamados/services/vigia_fio.py:686` · `app/chamados/services/vigia_fio.py:704`

2. **Limiar.** Está claro. Somam-se os pares pelas pontas efetivas antes do desconto. Com 240 min, contam 240. Com 241 min e 60 min cadastrados, contam 181, com um só desconto no dia. Como nota para o contrato, explicitar que “mesmo dia” é o **dia da jornada** e escrever um caso de borda em que as batidas brutas passam de 240, mas as pontas efetivas dão 240. Vale fixar nesse caso que a comparação usa a duração sem truncar os segundos, como faz o motor. `x_aval_corrigido.txt:2` · `app/docs/LEIS.md:119` · `app/ponto/motor_calculo_v2.py:2742` · `app/ponto/motor_calculo_v2.py:3514` · `app/ponto/motor_calculo_v2.py:3530`

3. **Regras vivas.** Não encontrei contradição no material conferido. O corte específico qualifica o “sempre” da L-032 para duração sem horário até 4 h sem pausa batida. A pausa com horário e a indenização seguem a L-032 e a L-031. O registro da obra documenta o `!` do motor no seu escopo, e a L-110 pede os casos pela regra antes do código. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:138` · `app/docs/BACKLOG.md:2900` · `CLAUDE.md:31` · `CLAUDE.md:119` · `.claude/skills/paradas-e-avais/SKILL.md:40`

Produção, equivalência com a `main` e efetivação dos registros no contrato, na linha `lei:` e no BACKLOG [nao verificado].

## 17/12 17:21 · sessao a926f6c5009e · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: comprovar o RED pela porta real na base B7 e registrar o controle de zero | onde: app/docs/PROMPTS.md:3225

## BLOQUEIO

**Falta a prova do RED na base pela porta real.** O corte exige a falha na asserção esperada no HEAD e a morte do mutante. O aval da obra também exige RED pela porta real antes da cura. `x_9` registra 179 testes verdes na candidata e falhas com mutantes. `x_3` registra A e B vermelhos em `_medir` isolado. A execução de A e B via `call_command` na base B7, a ordem RED antes da cura e a correspondência Git entre esta cópia e o diff contra a `main` ficam [nao verificado]. A cópia veio sem metadados Git. O bloqueio é de aceite da prova. `app/docs/PROMPTS.md:3224` · `app/docs/PROMPTS.md:3225` · `app/docs/CORTES.md:694` · `x_3_entrega.md:7` · `x_9_red.txt:1`

## Verificação do código

- **0. O bloqueio de `x_7` está curado na emissão.** Qualquer exceção que caia no `except` da grade, inclusive `_GradeSemCelula` quando todos os dias dentro do vínculo estão sem célula, põe os cinco campos em `None` juntos. A guarda de `minutos_previstos` roda antes da comparação e tira essa pessoa do plano em dry e em `--escrever`, com pago `60`, `None` ou `0`. Quando a grade responde, os cinco campos recebem somas ou contagens numéricas. Os demais campos comparados são preenchidos pela apuração. `causa_espelho` pode ficar `None` e está fora de `CAMPOS`. `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1241` · `app/ponto/services/fechamento.py:1289` · `app/ponto/services/fechamento.py:1306` · `app/ponto/services/fechamento.py:1323` · `app/ponto/services/fechamento.py:1346` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`
- **1 e 2. A chamada do devido usa o motor em memória.** `calcular_devido=True` pula o retorno direto do mensal guardado. A instância destacada recebe as cifras apuradas antes do recorte, portanto os 24 campos candidatos comparam gravado e apurado. `_NAO_NUMERO` exclui só `mes` e `ano`. Com `somente_leitura=True` e `lavrar_dias_pagos=False`, a chamada pula a escrita do mensal, a lavra de `DiaPago`, a Pauta automática e a trilha da guarda escritora. A emissão explícita vem depois e grava o JSON, a Pauta, sua trilha e o contador. Log, cache e alcance do hash estão na fila abaixo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:40` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:120` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159` · `app/ponto/services/fechamento.py:629` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1139` · `app/ponto/services/fechamento.py:1356` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/fechamento.py:1539` · `app/pautas/services.py:203`
- **3. A recusa integral por ausência era contrato do comando e do teste.** Os registros pertinentes exigem lista fechada, proteção do gravado e dois números quando houver diferença apurável. A ordem de parar fora da faixa em `LEI-H12H06-B-A` trata da faixa medida daquele ato. Ordem de recusar o lote por ausência de apuração [nao verificado]. O brief B8 manda identificar e contar `sem_devido` e seguir. PK inexistente ainda interrompe a medição. `x_1_diff.patch:1` · `x_2_brief.md:17` · `app/docs/CORTES.md:694` · `app/docs/PROMPTS.md:1896` · `app/docs/PROMPTS.md:3913` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:161` · `app/docs/LEIS.md:188` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`
- **4. `propagar_falha=True` sobe a exceção que chega ao `except` externo como `RuntimeError`, com PK, competência e causa original.** Erro que escape antes do `try`, por exemplo em `apurar_por_fatia`, sobe no tipo original. Os dois interrompem `_medir` antes do JSON e da primeira Pauta, mesmo com uma pessoa anterior já medida. A falha capturada no bloco da grade chega como `sem_devido`. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1073` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`
- **5. A cifra muda o diagnóstico e o plano do JSON.** A identidade continua sendo cabeça não cancelada, inclusive feita pelo DP, na âncora empresa/competência com marca e `col<pk> AAAA-MM`. Se as filhas renderizadas diferem, dry e escrita avisam e somam `ja_divergente`, sem duplicar. Se houve convergência ao pago, a cabeça antiga também é avisada. Em `sem_devido` sai só o motivo da ausência. `--reverter` valida marca e schema, usa os PKs do JSON, pula as feitas e cancela pela porta da Pauta. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:175` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:195` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:234` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:253` · `app/pautas/services.py:311`
- **6. O texto explica ao DP a origem das duas cifras.** A cabeça identifica o gravado conferido naquele ato, chama o devido de cálculo de hoje e pede conferência no Domínio. As filhas mostram os valores por rubrica. A fórmula e a causa do delta ficam fora do texto. A sonda contou **435 diferenças em 761 pessoas** e **28 fora do universo**. Volume de Pautas emitidas e contagem de `sem_devido` após a guarda B8 [nao verificado]. O comando exige `--colabs`, faz dry por padrão e só emite com `--escrever` e arquivo novo de `--reversao`. Está em `FORA_DE_PIPELINE`. Chamador por cron ou UI [nao verificado]. `x_6_medida_da_09.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:53` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:64` · `app/pautas/services.py:113` · `app/config/crons.py:825` · `app/config/crons.py:913`
- **7. Motivos esperados dos REDs pela leitura do diff.** Contra a `main` fornecida, `123 → 0` cai no autoespelho `123 → 123`, a ausência cai na antiga recusa integral e o `ValueError` de `_forma_da_leitura` cai na recusa por falta de resposta, perdendo a causa. Contra B7, A cai porque a grade que lança ainda deixa o devido parcial entrar no plano. B cai porque falta a classificação nominal para pago `60`, `None` e `0`. C é controle verde em B7 e cai com a guarda por falsidade. O teste substituído perdeu a garantia de lote inteiro sem JSON nem Pautas para ausência legítima, conforme o novo contrato. O teste de exceção repõe essa garantia para falha técnica externa com uma pessoa. `x_1_diff.patch:1` · `x_3_entrega.md:7` · `x_9_red.txt:1` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:110` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:138` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:177` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:258` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271`

## FILA

1. **Log e cache herdados da apuração B7.** Mesmo em dry, os ramos de batida sem vínculo e folga sem escala podem escrever `INFO` em `/app/logs/ponto.log`. O catálogo pode preencher `_CACHE` no processo e a partição de folgas usa cache local. Emissão efetiva de log ou escrita em cache persistente na rodada real [nao verificado]. `app/ponto/services/fechamento.py:1057` · `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1225` · `app/ponto/catalogo/ausencias.py:267` · `app/config/settings/saas.py:160` · `app/config/settings/saas.py:181`
2. **Alcance da prova do gravado.** O hash usa 12 caracteres de MD5 do mensal, exclui identidade e carimbos e deixa `DiaPago` fora. As fixtures comparam todas as colunas ORM das duas tabelas. Igualdade byte a byte do gravado da 09 real [nao verificado]. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:62` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:148`
3. **Comparador herdado.** `_diferente` converte `Decimal` e `float` para `float` e exige delta absoluto estritamente maior que `0.015` na unidade do campo, com representação binária na fronteira. Ausente, `None`, vazio e zero podem se igualar. Se a conversão falha com `TypeError` ou `ValueError`, usa `(a or None) != (b or None)`. `NaN` convertido dá falso no teste de diferença. O aviso de Pauta antiga compara texto, com até quatro casas para `float` e `Decimal`. `app/ponto/portas/regen_exportada.py:342` · `app/pautas/services.py:105` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:244`
4. **Escrita parcial do lote, herdada.** O `atomic` é por pessoa. Se cair uma escrita posterior ou a conferência final de hash, as Pautas já confirmadas podem ficar com a reversão correspondente. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:182` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:221`
5. **Mordidas que faltam.** O dry de A inverte os argumentos, mas o comando ordena os PKs, então a ordem efetiva é a mesma. O mutante de leitura que falta é manter `somente_leitura=True` e ligar `lavrar_dias_pagos=True`, com controle que alcance a lavra fora da guarda. Retirar `somente_leitura` também troca o retorno para inteiro e derruba o `.get(pk)`. Faltou ainda provar, com um primeiro apurável e erro externo no segundo, que nenhuma Pauta nem reversão saiu. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:157` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1575` · `x_9_red.txt:1`

## 17/12 17:16 · sessao e85b64957a75 · O317 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir o aceite da lavra e preservar o evento de célula, depois comprovar o RED | onde: app/ponto/portas/regen_exportada.py:291

A b2 cumpre parte do redesenho. A coordenação começa em `_trabalhar_o_par`, a chave tem empresa, colaborador, mês e ano, `mudou` continua decidindo a Pauta, e a REGEN conserva a escolha entre despacho direto e pedido durável. A árvore examinada está no diretório do hash informado. A identidade Git da árvore, a comparação com a ref `main` e o efeito em produção ficam [nao verificado]. `app/chamados/services/passivo_validado.py:528` · `app/chamados/services/passivo_validado.py:547` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/portas/celula.py:406`

## BLOQUEIO

1. **O contador aceita uma lavra com a grade incompleta e a b2 suprime a recuperação.** Se `grade_do_fechamento` falhar só na primeira leitura, o escritor grava `None` em previstos, abonados e realizados. Com a diária gravada, ele ainda soma um em `processados`. O retrato consulta a grade de novo e pode preencher o `DiaPago`, enquanto o mensal fica com `None`. A b2 publica a chave e pula o evento que, na base, podia recompor o mensal após a falha transitória. A Pauta própria também fotografa esse mensal incompleto. R3 injeta a falha no evento de batida, justamente depois dessa primeira leitura. `app/ponto/services/fechamento.py:1259` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:494` · `app/ponto/portas/regen_exportada.py:289` · `app/ponto/portas/regen_exportada.py:296` · `app/ponto/services/fechamento.py:2196` · `app/chamados/tests/test_o317_b1_lavra_unica.py:135`

2. **O filtro durável suprime o evento inteiro.** A base emitia um `EventoCelula` com pedido financeiro. O consumidor também usa essa linha para rejuntar, retratar e, pelas datas do lote, fabricar perguntas e decidir HE. A b2 pula o `INSERT` da chave coberta. A criação de uma célula de trabalho tem caminho que só grava a célula e inclui o dia em `_tocadas`. Se esse dia era o representante e nenhum outro emissor o publicou, os efeitos do consumidor para esse dia se perdem. Há ainda uma diferença na troca de CNPJ ou de corte. O consumidor relê a empresa e deriva a competência na hora de consumir. Um pedido eliminado antes do commit perde essa releitura, mesmo se o dia cair em outra chave quando a fila rodar. A ocorrência desses casos em produção está [nao verificado]. `app/ponto/portas/celula.py:343` · `app/ponto/portas/celula.py:381` · `app/ponto/portas/celula.py:1516` · `app/chamados/reconciliador.py:1608` · `app/chamados/reconciliador.py:1648` · `app/chamados/reconciliador.py:1671` · `app/chamados/services/fabrica_da_celula.py:297` · `app/ponto/services/ponta_pequena.py:110` · `app/colaboradores/views.py:1501`

3. **O RED exigido pelo aval tem resultado, mas o motivo de cada falha segue [nao verificado].** O anexo registra 1.085 testes verdes na candidata, sete falhas ao retirar a cura e falhas nos cinco mutantes. A saída raspada traz os nomes dos testes, sem a asserção atingida, os valores observados ou a identificação da base executada. O teste exige primeiro um plantio e uma batida ligada à pergunta. Uma falha nessas pré-condições também sairia como `FAIL`. O aval exige o RED pela porta real e a decisão do laço exige que ele morda a segunda escrita ou a perda do retrato. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:10` · `x_9_red.txt:25` · `app/chamados/tests/test_o317_b1_lavra_unica.py:71` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/docs/CORTES.md:690` · `app/docs/BACKLOG.md:1808`

## Conferência do laço

**1. Chamadores e efeito fora do lote.** O único chamador de produção localizado de `regenerar_em_exportada` é o passivo. Para uma chamada sem o atributo, a REGEN usa o despacho padrão. As entradas de `recalcular_por_evento` ficam assim. `app/chamados/services/passivo_validado.py:543` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/services/fechamento.py:2145`

| Caminho | Prova na cópia |
|---|---|
| Batida de chão, registro humano e regularização | Usam `registrar_batida`. O evento continua serializado. A mudança só alcança a criação que recebe uma instância marcada pelo passivo. `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:274` |
| HE e validação de chamado | Decisão de HE, revogação, folga aceita e resposta validada chamam sem o conjunto. A revogação conserva o recálculo no próprio `atomic`. O consumidor de célula pode perder seu disparo de HE, conforme o bloqueio 2. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` · `app/ponto/services/fechamento.py:2164` |
| Escala, feriado e lavra avulsa de célula | Escala e feriado chegam pelas portas existentes com os valores padrão. A lavra avulsa chama o mensal sem o conjunto. A reavaliação de falta espúria de feriado conserva seu gancho. `app/escala/signals.py:73` · `app/core/signals.py:35` · `app/ponto/services/cadastro_futuro.py:95` · `app/ponto/portas/celula.py:142` · `app/ponto/portas/celula.py:1563` · `app/chamados/signals.py:348` |
| Retratação, exclusão e restauração de batida | Retratação entra por `anotar`, com `criada=False`. Exclusão agenda diretamente. Restauração usa a porta de revisão síncrona. `app/ponto/registro_batida.py:267` · `app/ponto/registro_batida.py:387` · `app/ponto/registro_batida.py:398` · `app/ponto/registro_batida.py:419` · `app/ponto/registro_batida.py:446` |

**2–3. Escritas depois da REGEN e despacho da célula.** Entre a lavra e o commit do par, o caminho mostrado grava retrato, pedidos remanescentes, auditoria, Pauta e contador da Pauta. Outro escritor de Batida, Célula, Pergunta, Chamado ou HE nessa faixa, no `--apply` ordinário, fica [nao verificado]. A cauda da disputa roda fora do `atomic` do par. Com `atomic` externo ela pode rodar antes do commit externo e fechar o chamado-pai, cujo sinal pode rejulgar a célula. O cartório também pode adiar a escrita da ata para depois do commit. Esse é o insumo que a REGEN pode deixar de ver. Quando a nova ata muda e `salvar_e_emitir` agenda sua lavra, o mensal é atualizado por esse outro disparo, que pode apagar o retrato. Mensal permanentemente velho por calar o evento nesse caminho específico fica [nao verificado]. `app/ponto/portas/regen_exportada.py:280` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:478` · `app/chamados/services/passivo_validado.py:547` · `app/pautas/services.py:203` · `app/pautas/services.py:382` · `app/chamados/signals.py:44` · `app/chamados/signals.py:222` · `app/ponto/services/cartorio.py:2428` · `app/ponto/portas/celula.py:1543` · `app/ponto/services/dia_pago.py:393`

Na b2, `apos_julgar` segue `None` na REGEN. Antes, a célula já agendava o mensal pelos dias tocados ou inseria o pedido durável quando havia cobrança viva. Agora o direto recebe o conjunto e o durável adia o mesmo emissor até haver o retorno do escritor, dentro do mesmo `atomic`. As aquisições explícitas mantêm a ordem do diff. O `INSERT` durável passou para depois da lavra. Rejuntar e reavaliar falta espúria continuam no gancho pós-commit. `x_1_diff.patch:1` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:294` · `app/ponto/portas/celula.py:270` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:577` · `app/ponto/portas/celula.py:608` · `app/ponto/services/fechamento.py:2258`

**4–5. Chave, instâncias e rollback.** O direto relê empresa e competência sob trava. Empresa diferente ou competência vizinha escapam do filtro quando o despacho chega ao callback. Dois vínculos em trechos distintos recebem o mesmo conjunto e precedem uma única chamada ao escritor; dias com dois donos são contados como ambíguos. O lote separa colaboradores e competências por par. A rota durável tem a ressalva do bloqueio 2. `app/ponto/services/fechamento.py:2187` · `app/ponto/services/fechamento.py:2254` · `app/ponto/portas/regen_exportada.py:243` · `app/ponto/portas/regen_exportada.py:272` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:534`

O atributo vale por identidade Python. O lote marca as instâncias relidas e os titulares que passa à unidade. Os ramos `hora` e `data_hora` usam `disputa.colaborador`; a irmã reconsultada recebe a mesma `disputa` do chamador. Uma instância nova do mesmo PK fica sem o atributo. Uma recarga que conserva a própria instância conserva o canal. O callback guarda a referência ao conjunto mesmo após o `ExitStack` remover o atributo. Em escopos marcados aninhados, a saída restaura o atributo anterior; cada par recebe seu conjunto. Exceção e recusa desfazem o `atomic` do par, e callbacks de savepoints revertidos caem com eles. A repetição usa outro conjunto e o classificador pula o que já tem registro. R6 cobre transação externa revertida e reaplicação, com a batida seguinte em `self.colab`, uma instância diferente da marcada pelo lote. Prova dinâmica com a **mesma** instância reutilizada ou com dois atos bem-sucedidos aninhados [nao verificado]. `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:433` · `app/chamados/services/passivo_validado.py:449` · `app/chamados/services/passivo_validado.py:533` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1827` · `app/chamados/services/materializacao.py:1989` · `app/ponto/registro_batida.py:255` · `app/ponto/services/fechamento.py:2180` · `app/ponto/services/fechamento.py:2220` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

**6. Sem lavra e dependentes.** Na 09 entregue, a GUARDA veta o escritor e o retrato. Com zero processados, inclusive falha da diária que reverte sua escrita, a chave fica vazia e os pedidos que já existiam seguem suas rotas. Se a exceção sobe pela REGEN, o par volta. Mensal aprovado ou exportado barra o plantio novo pela F6. Um evento independente ainda pode recalcular cifras preservando o carimbo. O `continue` do filtro pula o escritor, a coleta de `pautas_dp` e `apos_lavra`. A revogação de HE usa `apos_lavra` no ramo síncrono, antes desse filtro. A reversão de célula do `aplicar_col900` usa `pautas_dp` e chega sem o conjunto. O efeito que a b2 remove na chave é a possível Pauta financeira do evento. A Pauta própria do passivo continua no par. `app/ponto/services/fechamento.py:1084` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1463` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:485` · `app/ponto/janelas.py:101` · `app/ponto/registro_batida.py:205` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/services/fechamento.py:2164` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/he.py:549` · `app/ponto/management/commands/aplicar_col900.py:187` · `app/chamados/services/passivo_validado.py:547`

**7. O que cada RED deve acusar.** R1 conta escritas no mensal e na diária até depois do consumidor. R2 cobra o rótulo `retrato` e minutos previstos. R3 cobra a única Pauta após induzir a falha de grade na segunda passagem. R4 conta escritas antes de conferir a chave, com hashes iguais. R5 distingue a lavra vizinha no commit da lavra pelo consumidor e verifica a baixa do pedido durável. R6 cobra rollback, próxima batida e reaplicação, em três etapas. O anexo confirma quais testes ficaram vermelhos, com a asserção exata de cada falha [nao verificado]. Faltaram sobretudo a falha transitória **na primeira** leitura da grade e um mutante que preserve a contagem financeira mas elimine a entrega não financeira do evento. Também falta um mutante que vaze o atributo apenas na instância marcada. O mutante global de R6 alcança até a instância da fixture. `app/chamados/tests/test_o317_b1_lavra_unica.py:84` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208` · `x_9_red.txt:2` · `x_9_red.txt:18`

## FILA

1. **Despachos preexistentes fora do filtro.** A limpeza de julgamento de célula futura pode passar por `salvar_e_emitir` e agendar sem o conjunto. Se o dia pertencer à mesma janela, ainda há caminho para relavrar depois da REGEN. Também há relavra independente pelo cartório adiado e retomada de regularização após fechar disputa. Esses caminhos já existiam. Frequência e efeito no recorte fornecido [nao verificado]. `app/ponto/portas/celula.py:357` · `app/ponto/portas/celula.py:1553` · `app/ponto/portas/celula.py:1789` · `app/ponto/services/cartorio.py:2428` · `app/chamados/signals.py:138`
2. **Travas e relógio preexistentes.** O passivo toma Colaborador no topo. O ramo de cobrança viva pode pedir Empresa depois. O evento serializado e o TXT tomam Empresa primeiro. O `hoje` da regeneração vem do comando, enquanto cartório e escritor mensal ainda têm leituras próprias de tempo. O diff mantém esses pontos. Reprodução de espera circular e virada do dia com efeito no gravado [nao verificado]. `app/chamados/services/passivo_validado.py:432` · `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:270` · `app/ponto/services/fechamento.py:2258` · `app/folha/views.py:135` · `app/chamados/management/commands/materializar_passivo_validado.py:86` · `app/ponto/services/cartorio.py:2405` · `app/ponto/services/fechamento.py:824`
3. **Agrupamento preexistente.** A seleção agrupa por colaborador e competência. Sob trava ela reconfirma a janela e a condição de entrega, mas a foto comparada prescinde do ID da empresa. Uma transferência que preserve essas duas respostas pode passar pela reconferência. Na competência livre, cada batida nova segue com o próprio callback. São limites anteriores ao redesenho. `app/chamados/services/passivo_validado.py:393` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:437` · `app/chamados/services/passivo_validado.py:490` · `app/chamados/services/passivo_validado.py:537` · `app/ponto/registro_batida.py:228`

O diff reaproveita o juiz da janela e o escritor financeiro existentes. O `Single Writer Principle` fica comprovado apenas para os despachos cobertos no caminho feliz. A fatia B1 segue pré-requisito do apply, que também depende de aval. `app/ponto/services/fechamento.py:1918` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/regen_exportada.py:280` · `app/docs/BACKLOG.md:2009`

_3907 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
