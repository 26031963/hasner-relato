# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 04:52** · publicado em **20/12/2026 04:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 04:52 · sessao 9e8333b7bbbc · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 2 | proximo: Code executar REDs, mutantes e selos, conferir alcance do cron e dublês pendentes | onde: app/ponto/management/commands/gerar_celulas.py:290; app/ponto/tests/test_cadastro_futuro_c5b.py:253

# O50-CELULA-APOS-DESLIGAMENTO — volta 12

Base `4b072719b7b7a85b3f54869914fbdc26716c691e`, conferida por `git rev-parse HEAD`.

Cura escrita nos quatro arquivos autorizados. `py_compile` retornou 0 para os quatro arquivos e `git diff --check` retornou 0. Os sete patches de mutantes passaram em `git apply --check --recount --unidiff-zero`. Execução dos REDs, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## D1 — Regeneração em ato que já travou o colaborador

O regenerador passa uma lista de dias adiados à decisão de nascimento. A decisão consulta `entrega_travada_antes`, cuja testemunha é o registro de travas da transação. Quando a empresa não precedeu o colaborador, o dia admissível entra nessa lista e o laço segue.

O adiamento acontece após as guardas de batida própria, horizonte, competência entregue e célula existente. Cada dia adiado acrescenta a `barrados` o texto:

> Dia 12/03/2026 após desligamento: a célula nasce na próxima geração, pela batida própria

O gerador continua exigindo a trava da entrega na ordem correta. Uma empresa registrada tardiamente também provoca o adiamento no regenerador. `app/ponto/portas/celula.py:150`, `:170`, `:337`, `:393`, `:602`, `:1658` e `app/folha/export.py:630`.

A transmissão do texto utiliza os leitores existentes:

- Aceite de folga — `app/ponto/services/declarar_dia.py:192`, `:195` e `app/chamados/services/validacao.py:642`.
- Plano de Folgas — `app/escala/views_plano_folgas.py:176`, `:250`.
- Calendário em lote — `app/escala/views.py:655`, `:659`.
- Template — `app/escala/services/cadastro_tipo.py:326` e `app/escala/views_wizard.py:119`.

**LEI-AKITA.** Origem em `regenerar_celulas_vinculo`, testemunha em `entrega_travada_antes`, RED em `app/ponto/tests/test_o50_celula_apos_desligamento.py:984`. Juízes novos = 0. Single Writer Principle. `app/ponto/portas/celula.py:237` e `:398`.

## D2 — Alcance da geração posterior

O cron das 05:50 chama `gerar_celulas` sem intervalo explícito. A janela padrão é a união das competências correntes das empresas ativas. `app/config/crons.py:467` e `app/ponto/management/commands/gerar_celulas.py:290`, `:349`.

O caminho de nascimento está completo dentro dessa janela:

1. `candidatos_pos_desligamento` inclui desligados com batida candidata, inclusive sem vínculo. `app/ponto/portas/celula.py:209`.
2. `batidas_apuraveis` exclui retratadas e conserva pendentes. `app/ponto/turnos.py:2992`.
3. O comando reúne os candidatos e toma Empresa antes de Colaborador. `app/ponto/management/commands/gerar_celulas.py:359`, `:369`.
4. O gerador mapeia o dia pelo T1 e cria a célula ausente sem geradora, sem marcos e com `trabalha=False`. `app/ponto/portas/celula.py:219`, `:1605`, `:1650` e `app/ponto/turnos.py:3057`.

### Achado 1 — Dia admissível fora da janela padrão

Com todas as empresas ativas no corte 21, uma execução em 13/03/2026 abrange 21/02/2026 a 20/03/2026. Uma batida própria admissível de 20/02/2026 fica fora da geração padrão desde 21/02/2026.

O template pode alcançar esse dia pela competência anterior e adiá-lo. O cron seguinte pode igualmente perder um dia que estava na janela quando o ato ocorreu, caso a janela avance antes da próxima execução.

Essa limitação decorre da janela introduzida em 23/09, conforme o comentário da implementação. `app/ponto/janelas.py:22`, `:36`, `app/ponto/management/commands/gerar_celulas.py:290` e `app/escala/services/cadastro_tipo.py:342`.

O gerador existente aceita intervalo explícito em `--ini` e `--fim`. `app/ponto/management/commands/gerar_celulas.py:332`, `:345`.

Dias efetivamente afetados em produção [nao verificado].

## D3 — Lavra da cobrança

**A lavra é preservada.** A marcação de cobrança órfã e o despacho ao cartório continuam acontecendo no ato da regeneração. `app/ponto/portas/celula.py:495`, `:501`, `:676`.

O cartório distingue as situações:

| Situação | Comportamento |
|---|---|
| Empresa travada antes do dono | Lavra no ato. `app/ponto/services/cartorio.py:1055`, `:1084`. |
| Dono travado sem Empresa, com ata cuja reescrita exige entrega | Registra a lavra para depois do commit. `app/ponto/services/cartorio.py:2435`, `:2444`, `:2454`. |
| Dono travado sem Empresa, lavra ordinária | Pode prosseguir no ato. Se encontrar necessidade de entrega, o savepoint é revertido e a unidade retorna após o commit. `app/ponto/services/cartorio.py:1081`, `:2514`. |

O callback chama novamente `julgar_celula` fora do atomic original. A nova lavra pode então adquirir Empresa antes de Colaborador. `app/ponto/services/cartorio.py:2437`, `:1055`, `:1092`.

O RED de D3 usa uma cobrança viva em dia de reescrita anterior ao desligamento, abrangendo também uma batida posterior. Verifica a ata gravada no ato com a ordem completa e, na ordem inversa, a ata antiga antes do commit, o callback registrado pelo cartório e a ata atualizada após o commit real. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1087`, `:1129`, `:1138`, `:1143`.

Resultado executado e comportamento perante falha do callback [nao verificado].

## D4 — Dois selos

### `test_cadastro_futuro_c5.py`

Antes, `PORTA_NOMES` continha sete funções. Depois, contém as mesmas sete e:

- `_travar_donos_da_celula`
- `_dia_apos_desligamento`
- `_pode_nascer_celula`
- `_dias_com_batida_pos_desligamento`
- `_batidas_no_envelope`

Acrescentado o dublê de `batida_agendada_cobre_celula` para a limpeza do julgamento futuro. Os dublês de aquisição e releitura do dono já vêm do apoio compartilhado. As asserções do selo foram conservadas. `app/ponto/tests/test_cadastro_futuro_c5.py:71`, `:103`, `:111` e `app/ponto/tests/test_cadastro_futuro_sem_banco.py:397`.

### `test_gerador_folgas.py`

| Asserção | Antes, na base | Depois |
|---|---|---|
| Primeira leitura de `EscalaColaborador` | Primeiro SELECT, contendo `FOR UPDATE`. | Primeira consulta que menciona o vínculo, exigindo raiz em `EscalaColaborador` e `FOR UPDATE`. |
| Consultas anteriores | Nenhuma. | Travas de Empresa e Colaborador, incluindo a releitura do dono sob trava feita pela autoridade existente. |
| Ordem da foto mensal | Implícita. | Empresa → Colaborador → vínculo. |
| Ordem da foto futura | Implícita. | Colaborador → vínculo. |

`app/escala/tests/test_gerador_folgas.py:65`, `:93`, `:94`.

O selo conserva as asserções de autocommit, número de folgas, datas, proveniência e savepoint da seleção de células futuras. `app/escala/tests/test_gerador_folgas.py:42`, `:96`, `:124`.

A releitura permitida corresponde à consulta real de `donos_relidos_sob_a_trava`. `app/chamados/services/trava_do_colaborador.py:135`, `:138`.

## D5 — Censo de extrações AST

### Achado 2 — Dublês e carregadores pendentes fora dos quatro arquivos

| Arquivo | Dependência faltante por inspeção |
|---|---|
| `app/ponto/tests/test_cadastro_futuro_c5b.py:253` | A extração nominal de `gerar_celulas_periodo` precisa incluir `_travar_donos_da_celula`, `_pode_nascer_celula`, `_dia_apos_desligamento`, `_dias_com_batida_pos_desligamento` e fornecer o candidato pós-desligamento. |
| `app/ponto/tests/test_cadastro_futuro_c3.py:295` | A extração transitiva alcança o candidato real. Para os cenários de colaboradores ativos, falta fornecer o candidato vazio já existente no apoio. Se executar o candidato real, faltam `timezone`, `batidas_apuraveis`, `janela_com_pad` e a alimentação de `esta_desligado(filtro=True)`. |
| `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:51`, `:78` | O dublê de `folha.export` substitui o do apoio. Faltam `travar_entrega` e `entregas_travadas`, chamados pela edição de célula. |

O apoio transitivo está em `app/chamados/tests/e4_apoio.py:23` e os dublês compartilhados em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:397`, `:403`, `:423`.

Também foram examinadas as extrações de `cadastro_futuro_c3_folgas`, `cadastro_futuro_c5d`, `cadastro_futuro_c5e`, `resolver_passa_na_frente` e `razao_sobra_c15n_sem_banco`. A compatibilidade em execução permanece [nao verificado]. `app/ponto/tests/test_cadastro_futuro_c3_folgas.py:35`, `app/ponto/tests/test_cadastro_futuro_c5d.py:63`, `app/ponto/tests/test_cadastro_futuro_c5e.py:174`, `app/ponto/tests/test_resolver_passa_na_frente.py:185`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:279`.

## RED-CERTO

Os três testes foram escritos antes da alteração produtiva. Posteriormente foram reforçadas as precondições e os controles de ordem. A causa esperada de cada RED foi examinada por leitura. Execução na base [nao verificado]. [nao verificado]

| Teste novo | Motivo esperado do RED na base | [nao verificado]
|---|---|
| `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:984` | O aceite chegou ao regenerador com o dono travado e sem Empresa. A exigência de entrega lançava `EntregaNaoTravada`, fazendo a declaração retornar recusada. O teste exige aceite, fotografia da folga, carimbos, aviso, ausência da célula nesse ato e nascimento posterior pelo cron padrão. |
| `test_RED_template_regenera_primeiro_dono_e_adia_o_segundo`, mesmo arquivo `:1050` | A primeira empresa podia completar sua regeneração. Ao alcançar a segunda empresa, a guarda de entrega interrompia a propagação antes de atribuir `tipo._barrados`. O teste exige regeneração efetiva do primeiro dono e aviso do segundo. | [nao verificado]
| `test_RED_cobranca_lavrada_no_ato_ou_apos_commit_conforme_travas`, mesmo arquivo `:1087` | No subcaso sem Empresa, o nascimento posterior interrompia a regeneração antes do despacho da cobrança. O subcaso com Empresa também serve de controle da lavra que já funcionava. Isoladamente, o mecanismo de adiamento do cartório já existe na base. |

## Mutantes para o Code

Aplicar cada bloco isoladamente sobre a cura, a partir da raiz da cópia, usando `git apply --recount --unidiff-zero`. A aplicabilidade dos sete diffs foi conferida com `--check`. A morte efetiva dos mutantes [nao verificado].

### M1 — Restaurar a exigência incondicional no regenerador

Mordida esperada pelos três REDs, nos casos de ordem inversa. `app/ponto/portas/celula.py:399`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -399,2 +399 @@
-                        ec.colaborador, d, hoje=_hoje, dias_pos=dias_pos, exportadas=exp_pos,
-                        adiados_por_trava=adiados_por_trava)):
+                        ec.colaborador, d, hoje=_hoje, dias_pos=dias_pos, exportadas=exp_pos)):
```

### M2 — Aceitar presença de Empresa registrada depois do dono

Mordida esperada pelo controle de registro tardio em `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1039`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -165 +165 @@
-    from folha.export import entrega_travada_antes, exigir_entrega_travada
+    from folha.export import entregas_travadas, exigir_entrega_travada
@@ -171 +171 @@
-        if not entrega_travada_antes(colaborador.empresa_id, antes_de=antes_de):
+        if colaborador.empresa_id not in entregas_travadas():
```

### M3 — Suprimir o aviso em `barrados`

Mordida esperada pelos REDs de aceite de folga e template. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1022`, `:1073`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -602 +602 @@
-        for dia in adiados_por_trava:
+        for dia in ():
```

### M4 — Suprimir a exigência de entrega no gerador

Mordida esperada pelo `assertRaises(EntregaNaoTravada)` do RED de aceite, quando o gerador é chamado na ordem inversa. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1036`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -175 +175 @@
-        exigir_entrega_travada([colaborador.empresa_id], 'nascimento pós-desligamento', antes_de=antes_de)
+        pass
```

### M5 — Perder a lavra quando existe nascimento adiado

Mordida esperada pelo subcaso sem Empresa do RED D3. O despacho e o callback do cartório desaparecem. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1087`, `:1138`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -501 +501 @@
-        if folgas:
+        if folgas and not adiados_por_trava:
```

### M6 — Limitar o nascimento posterior ao dia corrente

Mordida esperada pelo RED de aceite. A geração padrão deixa de criar a célula de 12/03 na execução de 13/03. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1046`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1657 +1657 @@
-        for d in sorted(ausentes):
+        for d in sorted(d for d in ausentes if d == hoje):
```

### M7 — Adquirir Empresa depois de Colaborador

Mordida esperada pelo selo da foto mensal. A sequência SQL passa a contrariar a ordem exigida. `app/escala/tests/test_gerador_folgas.py:42`, `:93`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -186,0 +187,3 @@
+    faltam = sorted(set(ids) - travados)
+    if faltam:
+        PerguntaDisputa.trava_na_ordem(faltam)
@@ -190,3 +192,0 @@
-    faltam = sorted(set(ids) - travados)
-    if faltam:
-        PerguntaDisputa.trava_na_ordem(faltam)
```

## Módulos para o Code executar

**REDs e selos da volta**

- `ponto.tests.test_o50_celula_apos_desligamento`
- `ponto.tests.test_cadastro_futuro_c5`
- `escala.tests.test_gerador_folgas`

**Composição dos atos e cartório**

- `chamados.tests.test_o199_aceite_de_folga_decide_o_dia`
- `chamados.tests.test_porta_confere_trava_entrega`
- `ponto.tests.test_e4b_c5_sem_banco`
- `ponto.tests.test_ordem_regen_julga_antes_do_dinheiro`
- `escala.tests.test_atomicidade_plano_folgas`
- `colaboradores.tests.test_feriado_matriz_p1`

**Extrações AST e regressões da c11**

- `ponto.tests.test_cadastro_futuro_sem_banco`
- `ponto.tests.test_cadastro_futuro_c3`
- `ponto.tests.test_cadastro_futuro_c3_folgas`
- `ponto.tests.test_cadastro_futuro_c5b`
- `ponto.tests.test_cadastro_futuro_c5d`
- `ponto.tests.test_cadastro_futuro_c5e`
- `escala.tests.test_escala_nao_descreve_c5_sem_banco`
- `ponto.tests.test_razao_sobra_c15n_sem_banco`
- `ponto.tests.test_resolver_passa_na_frente`
- `escala.tests.test_o143_batida_sem_vinculo`

Suíte completa e verificação opus [nao verificado]. [nao verificado]

## Entrega e pendências

Quatro arquivos alterados, conforme `git status` e `git diff --stat`:

- [app/ponto/portas/celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/portas/celula.py:150)
- [app/ponto/tests/test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/tests/test_o50_celula_apos_desligamento.py:984)
- [app/ponto/tests/test_cadastro_futuro_c5.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/tests/test_cadastro_futuro_c5.py:71)
- [app/escala/tests/test_gerador_folgas.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/escala/tests/test_gerador_folgas.py:65)

Sintaxe conferida e cache temporário de compilação removido. Os dois achados são o alcance temporal do cron em D2 e os selos externos ao recorte em D5. Certificação dos REDs, mutantes, efeitos no banco e suíte permanece [nao verificado]. [nao verificado]

## 20/12 04:48 · sessao f42b10790869 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suite, seguido do opus final | onde: app/ponto/views.py:2620

## 1. Entrega

B1 e B2 corrigidos nos três arquivos autorizados. A sintaxe Python foi conferida com sucesso. A certificação comportamental continua [nao verificado].

### Decisões implementadas

- **D1 — B1.** O tipo da resposta depende dos alertas anteriores. O parâmetro `recusas` recebe o motivo original antes do acréscimo do texto do abono. (`app/ponto/views.py:2616`, `app/core/respostas.py:158`)
- **D2 — B2.** Aprovação, rejeição e cancelamento em lote tratam falhas de rede e de leitura do JSON pelo mesmo `toastLoteERecarregar`. O cancelamento conserva sua recarga imediata quando recebe JSON. (`app/templates/ponto/ausencias.html:292`, `:320`, `:332`, `:345`)
- **D3.** O RED médico exige uma linha real de recusa, com motivo idêntico nos cenários com e sem batida. (`app/ponto/tests/test_aviso_abono_portas_f2.py:138`)
- **D4.** Acrescentados dois REDs de navegador, exercitando as três ações em lote. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

A mensagem apresentada ao DP é:

> O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.

(`app/templates/ponto/ausencias.html:321`)

O servidor conserva o atomic por item e a propagação da exceção técnica. (`app/ponto/views.py:2385`, `:2396`)

## 2. Contrato de B1

| Alerta anterior | Aviso de abono | Tipo | Recusas |
|---|---|---|---|
| Ausente | Ausente | Sucesso | 0 |
| Ausente | Presente | Sucesso | 0 |
| Presente | Ausente | Aviso | 1, motivo original |
| Presente | Presente | Aviso | 1, motivo original |

Fonte das quatro combinações por inspeção: `app/ponto/views.py:2616-2624` e `app/core/respostas.py:158`.

LEI-AKITA: origem=app/ponto/views.py::lancar_ausencia, testemunha=app/core/recusa_critica.py::registrar, RED=app/ponto/tests/test_aviso_abono_portas_f2.py, quem-mais-le=app/core/respostas.py:158 e app/core/recusa_critica.py:108, juizes novos=0, padrao=juiz unico

## 3. REDs

| Teste | Motivo esperado do vermelho na base | [nao verificado]
|---|---|
| `test_RED_aviso_do_abono_coexiste_com_alerta_medico_preservando_recusa` | Com batida, a base retorna sucesso e suprime a recusa. O RED exige tipo aviso, ambos os textos na tela e a linha original no logger real. `app/ponto/tests/test_aviso_abono_portas_f2.py:138`, base `app/ponto/views.py:2621`. |
| `test_RED_lote_com_500_html_avisa_gravacao_parcial_e_recarrega` | `r.json()` rejeita a promessa ao receber HTML. Na base, a recarga e o toast ficam sem execução. `app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:541`. |
| `test_RED_lote_com_rede_recusada_avisa_gravacao_parcial_e_recarrega` | O Chromium rejeita o POST na interceptação existente. Na base, falta o tratamento da promessa rejeitada. `app/ponto/tests/test_aviso_abono_portas_f2.py:492`, `:546`, `app/core/tests/smoke_feriado_chromium.js:181`. |

O par médico usa o mesmo colaborador e o mesmo terceiro lançamento, com rollback entre os cenários. A linha esperada contém exatamente o mesmo motivo, usuário, porta e tipo. (`app/ponto/tests/test_aviso_abono_portas_f2.py:138-161`)

Os REDs de tela exigem um pedido, um toast imediato de erro, uma recarga real, o texto presente após a recarga e o consumo do estado do toast. (`app/ponto/tests/test_aviso_abono_portas_f2.py:495-508`)

As asserções do smoke de sucesso foram preservadas, assim como o RED de rollback parcial do servidor. (`app/ponto/tests/test_aviso_abono_portas_f2.py:475-487`, `:311-329`)

Execução dos REDs na base e na cura [nao verificado].

## 4. Mutantes

Os sete patches abaixo passaram individualmente por `git apply --check --recount --unidiff-zero`, na cópia corrigida. A mordida de cada execução permanece [nao verificado].

### M1 — Restaurar a supressão do tipo aviso

Mordida esperada pelo RED médico em `app/ponto/tests/test_aviso_abono_portas_f2.py:138`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2623 +2623 @@
-            return resposta_acao(request, tipo='aviso' if _avisos else 'sucesso', msg=_msg_aus,
+            return resposta_acao(request, tipo='aviso' if _avisos and not aviso_abono else 'sucesso', msg=_msg_aus,
```

### M2 — Contaminar o motivo da recusa com o aviso de abono

Mordida esperada pela comparação da linha do logger em `app/ponto/tests/test_aviso_abono_portas_f2.py:156`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2620 +2620 @@
-            _recusas = [{'motivo': _msg_aus}] if _avisos else []
+            _recusas = [{}] if _avisos else []
```

### M3 — Registrar recusa quando existe somente o aviso de abono

Mordida esperada pelo RED existente `test_RED_lancar_avisa_pendente_apuravel_e_preserva_criterios_do_juiz`, em `app/ponto/tests/test_aviso_abono_portas_f2.py:116`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2620 +2620 @@
-            _recusas = [{'motivo': _msg_aus}] if _avisos else []
+            _recusas = [{'motivo': _msg_aus}] if _avisos or aviso_abono else []
```

### M4 — Retirar tratamento da aprovação

Mordida esperada pelos dois REDs de tela, subcaso `aprovar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -332 +332 @@
-    }).then(r => r.json()).then(toastLoteERecarregar, falhaLoteERecarregar);
+    }).then(r => r.json()).then(toastLoteERecarregar);
```

### M5 — Retirar tratamento da rejeição

Mordida esperada pelos mesmos REDs, subcaso `rejeitar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -345 +345 @@
-    }).then(r => r.json()).then(toastLoteERecarregar, falhaLoteERecarregar);
+    }).then(r => r.json()).then(toastLoteERecarregar);
```

### M6 — Retirar tratamento do cancelamento

Mordida esperada pelos mesmos REDs, subcaso `cancelar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -292 +292 @@
-    }).then(function (r) { return r.json(); }).then(function () { location.reload(); }, falhaLoteERecarregar);
+    }).then(function (r) { return r.json(); }).then(function () { location.reload(); });
```

### M7 — Exibir o erro e omitir a recarga

Mordida esperada pelos dois REDs de tela, pela ausência do novo documento. (`app/ponto/tests/test_aviso_abono_portas_f2.py:502`, `:507-508`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -321 +321 @@
-  toastLoteERecarregar({ok: false, msg: 'O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.'});
+  hxToast('O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.', true);
```

## 5. Módulos para certificação pelo Code

- `ponto.tests.test_aviso_abono_portas_f2` — REDs novos, controle de sucesso e rollback.
- `ponto.tests.test_resolver_passa_na_frente` — controle da composição do aviso.
- `ponto.tests.test_lancar_casca` — contrato de lançamento.
- `ponto.tests.test_editar_cancelar_ausencia` — contrato do cancelamento em lote.
- `core.tests.test_contrato_recusa_critica` — registro e contador de recusas.
- `core.tests.test_resposta_acao_contrato` — contrato do envelope.

## 6. Conferências realizadas e pendências

- `python3 -m py_compile` passou para `app/ponto/views.py` e `app/ponto/tests/test_aviso_abono_portas_f2.py`, com bytecode temporário removido fora da árvore da obra.
- `git diff --check` passou nos três arquivos alterados. [nao verificado]
- Sintaxe JavaScript por ferramenta dedicada [nao verificado]. Node indisponível nesta execução.
- Suite, Chromium, execução diferencial dos mutantes, comportamento efetivo em produção e opus final [nao verificado]. [nao verificado]
- FILA 1–4 do laudo continuam fora desta entrega, conforme escopo do brief.

**Cura e testes entregues para certificação pelo Code.** Nenhuma pergunta de lei necessária. [nao verificado]

## 20/12 04:40 · sessao d485efedb32d · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code executar os dois harnesses com Django disponível e certificar os mutantes | onde: app/ponto/precedencia.py:43

# COMPETENCIA-PAGA-UM-JUIZ — m3, construtor

Base conferida: `8cba3b146b30e861be6e2a9a371198e336fdfb76`. Diff restrito aos quatro arquivos autorizados, com 10 linhas acrescentadas e 5 removidas.

## D1–D5 — entrega

| Decisão | Construção |
|---|---|
| D1 | Dublês atualizados para as interfaces de `consumir_eventos_celula` e `competencias_a_lavrar` (app/chamados/reconciliador.py:1677,1716–1727; app/ponto/services/he_pendente_lavrado.py:339–346). |
| D2 | Todas as asserções preservadas, com identidade estrutural conferida por AST. |
| D3 | Limite zero nas fixtures de relógio, CSF e turno (app/chamados/tests/test_os6_relogio_memoria.py:729; app/ponto/tests/test_e4b_c5_sem_banco.py:86; app/ponto/tests/test_os6_turno_aberto_saida.py:162). |
| D4 | K10 injetado com a resposta de pagamento da fixture. K6 continua alimentando a guarda do TXT (app/chamados/tests/test_e4_backfill_porta_c3.py:198–207). |
| D5 | Contagem do selo preservada em 87 (app/chamados/tests/test_e4c_f5_duble_conforme.py:33,41–47). |

O backfill apresentou ainda uma deficiência de isolamento na execução individual. A transição real consulta `alcancado_pela_cascata` e o dublê deixava escapar o import de desligamento, que falhava por falta de `NAO_FECHADOS`. Foi acrescentado o dublê de ausência de cascata, seguindo o cenário da fixture (app/chamados/models.py:289; app/colaboradores/services/desligamento.py:18,123–128; app/chamados/tests/test_e4_backfill_porta_c3.py:555).

## Asserções — antes e depois

**Asserções tocadas: nenhuma.**

| Harness | Antes | Depois |
|---|---:|---:|
| app/chamados/tests/test_os6_relogio_memoria.py:709 | 69 | 69 |
| app/ponto/tests/test_e4b_c5_sem_banco.py:192 | 260 | 260 |
| app/ponto/tests/test_os6_turno_aberto_saida.py:102 | 69 | 69 |
| app/chamados/tests/test_e4_backfill_porta_c3.py:42 | 123 | 123 |

A contagem geral inclui chamadas `assert_*` de mocks. O critério específico do selo de backfill permanece **87 → 87** (app/chamados/tests/test_e4c_f5_duble_conforme.py:41–47).

## D6 — censo dos TestCase

Nenhuma fixture de empresa criada nos módulos censados demonstrou a conjunção das três condições.

O limite padrão é 15, porém a janela de HE nasce desligada e sem vigência. O espelho produz pontas somente quando a janela está ativa e vigente. Sem minutos de ponta, o serviço não chega à escrita da recusa (app/colaboradores/models.py:58–60,82–89,117–121; app/ponto/services/espelho.py:742–749,819; app/ponto/services/ponta_pequena.py:99–110).

| Módulo | Cadastro da empresa | Consumo real |
|---|---:|---:|
| app/chamados/tests/test_c20_juiz3_outbox.py | :40 | :242 |
| app/chamados/tests/test_jv3_reconciliar_vira_vigia.py | :44 | :145 |
| app/chamados/tests/test_e2_celula_regenerada_reavalia.py | :46 | :302,311,357,360 |
| app/chamados/tests/test_e4c_f5_guarda_reconciliador.py | :146 | :328–330 |
| app/chamados/tests/test_orfas_nao_morre_na_guarda_da_porta.py | :51 | :152 |
| app/chamados/tests/test_orfas_pelo_evento.py | :46 | :87,212,244,252,268,334 |
| app/chamados/tests/test_raiz_disputa_acervo.py | :42–44 | :202 |
| app/ponto/tests/test_bug114_fechador_de_dois_dias.py | :69–70 | :115 |
| app/ponto/tests/test_bug115_lampada_do_marco.py | :45–46 | :202,219 |
| app/ponto/tests/test_e4b_c12_conversa.py | :38 | :83 |
| app/ponto/tests/test_e4b_c42_recalculo_regen.py | :29–30 | :94,108,122 |
| app/ponto/tests/test_lastro_parte2_fecho_no_evento.py | :54–55 | :83,170,398–537 |
| app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py | :59–60 | :116,123 |
| app/ponto/tests/test_orfas_vigia.py | :37 | :97 |
| app/ponto/tests/test_veredito_celula.py | :21 | :208 |
| app/ponto/tests/test_o_outbox_celula.py | :28,758–759 | :173–517,796 |

**Ressalva do último módulo.** `CobrancaIndevida36424Test` usa `Empresa.objects.get_or_create(pk=2)`. Se a empresa for criada pela fixture, aplicam-se os campos padrão. O cadastro da empresa caso já exista, sua eventual ponta elegível e o registro efetivo das travas são [nao verificado] (app/ponto/tests/test_o_outbox_celula.py:828–856,916–1001).

## PROVA

Execuções com `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest`, individualmente.

| Harness | Base m2 | Após a cura |
|---|---|---|
| Relógio em memória | Erro na releitura | **17/17 OK** |
| Backfill C3 | 4 erros em 41 testes | **41/41 OK** | [nao verificado]
| E4B C5 | ImportError | ImportError |
| OS6 turno aberto | ImportError | ImportError |

Nos dois últimos, falta `django.db` no ambiente Python. A execução para durante a importação de `ponto.precedencia` (app/ponto/precedencia.py:43). Resultado funcional [nao verificado].

- `python3 -m py_compile` dos quatro arquivos: rc 0.
- `git diff --check`: rc 0.
- Suíte Django, banco e comportamento em produção: [nao verificado]. [nao verificado]

## RED-CERTO

**Relógio.** RED observado sobre o harness original da base. O `SimpleNamespace` carecia de `select_related`, provocando `AttributeError` na releitura. O tratamento da falha encontrava depois um `TypeError` no dublê de `F` (app/chamados/reconciliador.py:1716,1735). Após a cura, passaram as asserções de instante, processamento e baixa (app/chamados/tests/test_os6_relogio_memoria.py:754–759).

**Backfill.** Os quatro erros da execução individual foram eliminados pelo dublê de cascata (app/chamados/tests/test_e4_backfill_porta_c3.py:555,697,708,735,742).

Foi executada também uma sonda da função real extraída de `competencias_a_lavrar`, usando os dublês do próprio backfill (app/chamados/tests/test_e4_backfill_porta_c3.py:198–207; app/ponto/services/he_pendente_lavrado.py:339–346).

| Pagamento da anterior | Recorte obtido | Consulta K10 |
|---|---|---|
| Sim | 12/2026 | `(2, 11, 2026)` |
| Não | 12/2026 e 11/2026 | `(2, 11, 2026)` |

O apply com competência explícita pode prescindir dessa seleção. Por isso, o RED específico do K10 foi observado na sonda, mediante remoção do leitor injetado, que produziu `ImportError` (app/chamados/services/vigia_fio.py:576–581).

### Mutantes para certificação pelo Code

- **M3-N1:** restaurar o dublê de consulta do relógio sem `select_related`. O RED da base foi reproduzido (app/chamados/reconciliador.py:1716).
- **M3-N2:** retirar `limite_decisao_he_min` da Empresa sintética de CSF. Deve falhar na condição de entrada da HE e impedir a baixa normal (app/chamados/reconciliador.py:1721,1728–1741). Execução [nao verificado].
- **M3-N3:** retirar `limite_decisao_he_min` da Empresa sintética do turno aberto. Deve falhar na asserção de zero falhas (app/ponto/tests/test_os6_turno_aberto_saida.py:644). Execução [nao verificado].
- **M3-N4:** retirar o leitor K10 injetado. A sonda observou `ImportError` na função extraída (app/ponto/services/he_pendente_lavrado.py:339).

A certificação dos mutantes, da suíte e da cura cabe ao Code e ao opus verificador [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py::consumir_eventos_celula`, testemunha=código real extraído por AST, RED=quatro harnesses do brief, quem-mais-le=censo D6, juízes novos=0, padrão=Single Writer Principle.

## 20/12 04:38 · sessao c638637456fd · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: preservar a trilha do alerta anterior e tratar a falha parcial do lote | onde: app/ponto/views.py:2621

## 1. Bloqueios

### B1 — BLOQUEIA — O aviso de abono silencia uma recusa anteriormente registrada

No terceiro atestado da competência, o alerta médico já produzia `tipo='aviso'`. Com a presença de uma batida apurável, o novo código passa a devolver `tipo='sucesso'`, eliminando o registro anterior da recusa crítica. O alerta médico continua presente na mensagem. (`app/ponto/views.py:2605`, `app/ponto/views.py:2621`, `app/core/respostas.py:158`)

**Contraexemplo concreto:** o próprio RED cria dois atestados aprovados e lança o terceiro com batida. Ele exige que nenhuma recusa seja registrada. Retirando somente a batida, a mesma operação volta a registrar recusa crítica. O contador passa a depender da existência da batida, embora o alerta médico seja idêntico. (`app/ponto/tests/test_aviso_abono_portas_f2.py:137`, `app/core/recusa_critica.py:108`)

O cenário tem produtor real: três lançamentos sucessivos pela porta administrativa podem criar os três atestados aprovados. (`app/ponto/views.py:2562`, `app/ponto/catalogo/ausencias.py:95`)

A regra do aviso novo está satisfeita isoladamente. A preservação da trilha anterior precisa ser resolvida na coexistência dos dois avisos. (`app/ponto/views.py:2616`)

### B2 — BLOQUEIA — Falha técnica no lote deixa aprovação parcial sem resposta utilizável

A nova consulta pode levantar depois da aprovação do item corrente. O atomic desfaz esse item, mas a view deixa escapar a exceção e interrompe o lote. O JavaScript espera JSON e não possui tratamento para a rejeição da promessa. (`app/ponto/views.py:2385`, `app/ponto/views.py:2396`, `app/templates/ponto/ausencias.html:327`)

**Contraexemplo concreto:** lote A, B, C. O aviso de A funciona, o de B levanta `RuntimeError`. A fica aprovada, B permanece pendente e C nem é processada. O próprio RED exige esse resultado no banco e aceita a exceção da requisição. (`app/ponto/tests/test_aviso_abono_portas_f2.py:296`)

A rota real recebe os IDs selecionados. Uma resposta HTTP 500 em HTML interrompe `r.json()` antes do toast e da recarga. O DP permanece na lista anterior, sem saber que A foi aprovada. (`app/ponto/urls.py:54`, `app/templates/ponto/ausencias.html:320`, `app/config/settings/saas.py:14`)

A ocorrência dessa falha técnica em produção é [nao verificado].

## 2. Campos, escritores e leitores

| Campo ou valor | Escritor ou origem | Leitor |
|---|---|---|
| `Ausencia.status` | `criar_ausencia`, `mudar_estado` | Juiz do aviso, aprovação e edição. `app/ponto/services/ausencia.py:630`, `:1158`, `:262` |
| `tipo`, `data`, `data_fim` | Criação, edição e derivação no modelo | Juiz do aviso e cobertura da ausência. `app/ponto/services/ausencia.py:428`, `:805`, `:268`, `app/ponto/models.py:917` |
| `efeito` | Cadastro `TipoAusencia`, pela porta `gravar_tipo_ausencia` | Propriedade `Ausencia.efeito`, que consulta o catálogo vigente. `app/ponto/services/ausencia.py:1987`, `app/ponto/models.py:855`, `app/ponto/catalogo/ausencias.py:293` |
| `colaborador_id`, `colaborador`, `nome` | FK da ausência e cadastro do colaborador | Juiz, agrupamento do lote e mensagem. `app/ponto/services/ausencia.py:627`, `:276`, `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2390`, `:2408` |
| `timestamp`, `tipo`, `retratada_em`, `aprovada` da batida | `registrar_batida`, `anotar`, `retratar_batida` | Universo apurável e geometria do turno. `app/ponto/registro_batida.py:221`, `:351`, `:398`, `app/ponto/turnos.py:2992` |
| `data_turno` | Pareamento de turnos | `batidas_do_dia_turno`. `app/ponto/turnos.py:325`, `:330`, `:3436` |
| `_antes_do_ato`, `minutos`, `dias_corridos` | Escritor da edição e modelo | Trilha da edição. `app/ponto/services/ausencia.py:803`, `:812`, `app/ponto/models.py:902`, `app/ponto/views.py:3014` |
| `hora_ini`, `hora_fim`, `aprovado_por`, `aprovada_em` | `decidir` | Período aprovado e trilha. `app/ponto/services/ausencia.py:1292`, `:1304`, `:1312` |
| `documento`, `documento_referencia` | Criação, anexação, reabertura e campo legado | Gate, limpeza do anexo e grupo da aprovação. `app/ponto/services/ausencia.py:633`, `:1206`, `:1542`, `app/ponto/views.py:2589`, `:2794` |
| `datas_aviso_abono` | Serviço do Resolver, em memória | View do Resolver, agregação por data. `app/ponto/services/veredito_celula.py:540`, `app/ponto/views.py:3612` |
| `ausenciaLote` | JavaScript após resposta JSON | `DOMContentLoaded`, que consome o estado. `app/templates/ponto/ausencias.html:316`, `:212` |

O significado utilizado pelo **aviso** é dia do turno. A ausência fornece as datas de sua cobertura, e o juiz seleciona as batidas pela jornada que as reclama. Uma saída às 07h de D+1 pode pertencer ao turno de D. (`app/ponto/services/ausencia.py:275`, `app/ponto/turnos.py:2922`, `:3416`)

O contador médico utiliza a cobertura dentro da competência empresarial. O significado de dia nesse contador já era próprio da cobertura da ausência. (`app/ponto/services/alertas_ausencia.py:45`)

## 3. Respostas antes e depois

O envelope deriva `ok=True` tanto para `sucesso` quanto para `aviso`. A resposta HTMX contém `msg` e `tipo`, com HTTP 204. Os tipos `erro` e `aviso` produzem recusa crítica, salvo lista explícita de recusas. (`app/core/respostas.py:154`, `:158`, `:168`, `app/core/recusa_critica.py:34`)

### As quatro combinações de `lancar_ausencia`

| Aviso anterior | Aviso abono | Antes | Depois | Recusa antes → depois |
|---|---|---|---|---|
| Ausente | Ausente | Sucesso | Sucesso | 0 → 0 |
| Ausente | Presente | Sucesso | Sucesso + abono | 0 → 0 |
| Presente | Ausente | Aviso anterior | Aviso anterior | 1 → 1 |
| Presente | Presente | Aviso anterior | Sucesso + ambos | **1 → 0** |

Fonte da comparação: x_1, hunk de `lancar_ausencia`, e `app/ponto/views.py:2616`, `:2621`, `app/core/respostas.py:158`. A última combinação é B1.

### Demais portas

| Porta | Antes → depois |
|---|---|
| Aprovação individual | Sucesso com `n` processados → mesmo sucesso, acrescido das datas dos irmãos. `app/ponto/views.py:2811`, `:2835` |
| Aprovação em lote | Mesmo JSON, `ok`, `aprovadas`, `falhas`, `recusadas` e contagem textual de bloqueadas. Acrescenta aviso por colaborador. `app/ponto/views.py:2400`, `:2410` |
| Edição de tipo/faixa | Sucesso → sucesso com aviso, quando aplicável. Preserva respostas de validação e `X-Campo-Erro`. `app/ponto/views.py:3024`, `:3035` |
| Edição de período | Sucesso → sucesso com aviso. Preserva tratamento das três exceções previstas. `app/ponto/views.py:2862`, `:2868` |
| Resolver avulso | Mesmo texto das ações, tipo e recusas. O novo campo é consumido internamente. `app/ponto/services/veredito_celula.py:541`, `app/ponto/views.py:3625` |
| Resolver lote | Mesmos contadores de dias resolvidos e recusados, mais um texto consolidado. A lista explícita conserva somente as recusas reais. `app/ponto/views.py:3607`, `:3634`, `:3644` |
| Rejeição e cancelamento | Respostas e escritores preservados. `app/ponto/views.py:2414`, `:2449`, `:2872`, `:2925` |

**FILA 1 — Contrato anterior do contador de bloqueadas.** Um lote composto exclusivamente de uma falta com anexo, bloqueada pelo gate, devolve `ok=True`, `aprovadas=0` e nenhuma falha ou recusa. A mensagem informa a bloqueada, mas a tela apresenta sucesso. É comportamento anterior preservado pela fatia. (`app/ponto/views.py:2379`, `:2404`, `:2410`, `app/templates/ponto/ausencias.html:313`)

## 4. Limites transacionais

- **Lançamento sem INSS:** antes, o atomic próprio de `criar_ausencia` concluía a escrita. Agora, o atomic externo inclui o escritor e a consulta do aviso. Falha nessa consulta desfaz a ausência e a trilha gravada no banco. (`app/ponto/services/ausencia.py:475`, `:732`, `app/ponto/views.py:2559`, `:2580`)
- **INSS:** preserva o atomic externo que reúne ausência e situação do colaborador, estendendo-o à consulta do aviso. (`app/ponto/views.py:2559`, `:2579`)
- **Com anexo:** o rollback do banco é acompanhado pela limpeza do arquivo novo. A comparação usa o nome do documento que permaneceu gravado após o rollback. (`app/ponto/views.py:2581`, `:2589`, `app/ponto/services/ausencia.py:315`)
- **Reabertura de rejeitada:** a porta segue devolvendo a linha reaberta, com estado inicial recalculado. Como o estado resultante é pendente, o juiz retorna vazio. O atomic externo passa a envolver também essa reabertura. (`app/ponto/services/ausencia.py:576`, `:1540`, `:1557`, `:262`)
- **Aprovação individual:** continua uma transação de todos os irmãos. Uma falha no segundo aviso desfaz também a aprovação do primeiro. (`app/ponto/views.py:2789`, `:2807`, `app/ponto/tests/test_aviso_abono_portas_f2.py:224`)
- **Aprovação em lote:** atomic por item. A falha técnica apresenta o resultado descrito em B2. Exceções de negócio tratadas continuam permitindo o processamento dos itens seguintes. (`app/ponto/views.py:2375`, `:2385`, `:2396`)
- **Edição de tipo/faixa:** a trilha explícita, anteriormente posterior ao escritor, passa a integrar o mesmo atomic da edição e do aviso. Sua gravação continua sendo best-effort, com savepoint próprio. (`app/ponto/views.py:3002`, `:3013`, `app/core/observ.py:135`)
- **Edição de período:** a nova consulta passa a integrar o ato que grava período e respectiva trilha. `RuntimeError` sobe depois do rollback. (`app/ponto/views.py:2860`, `:2863`, `app/ponto/services/ausencia.py:1312`)

Os consumidores de ausência registrados com `on_commit` aguardam a conclusão do atomic externo e são descartados se houver rollback. (`app/ponto/signals.py:289`, `:311`)

A limpeza após falha do aviso em reabertura com substituição de anexo antigo é coerente por inspeção. Execução específica desse cenário [nao verificado].

## 5. Identidade do objeto devolvido

**Conferido.**

`_abrir_ato` relê a própria instância sob trava, incluindo `colaborador`. `editar_ausencia_registro` atribui `_antes_do_ato` nessa instância e devolve-a. A substituição de `a` preserva PK, campos e foto anterior. (`app/ponto/services/ausencia.py:97`, `:108`, `:803`, `:824`)

`decidir` devolve a ausência por `_decidir_no_ato`. Na aprovação individual, `a` só recebe o resultado do irmão cujo PK coincide com o alvo original. O push posterior utiliza esse colaborador e esse tipo, com o total processado. (`app/ponto/services/ausencia.py:1281`, `:1328`, `app/ponto/views.py:2812`, `:2821`, `:2833`)

A entrega efetiva do push é [nao verificado]. [nao verificado]

### Contrato do dict do Resolver

Todos os retornos antecipados sem `datas_aviso_abono` possuem `ok=False`. O retorno final possui a chave, inclusive para `faltou`, `trabalhou` e justificado sem aviso. O acesso por `r['datas_aviso_abono']` está dentro do ramo `r['ok']`. (`app/ponto/services/veredito_celula.py:364`, `:376`, `:383`, `:403`, `:409`, `:470`, `:480`, `:505`, `:515`, `:523`, `:545`, `app/ponto/views.py:3610`)

O outro consumidor de produção localizado é `declarar_dia._escrever_falta`, que lê `ok` e `erros`. (`app/ponto/services/declarar_dia.py:213`)

## 6. Tela, recarga e histórico

No fluxo simples, há um toast imediato e outro após a recarga. O segundo é exibido uma vez por documento carregado, pois a chave é apagada antes da exibição. Um novo GET da mesma entrada não dispõe dessa chave. (`app/templates/ponto/ausencias.html:212`, `:314`)

O estado da edição e o deep-link continuam sendo tratados pelo código anterior. A volta pelo histórico depois do consumo é coerente por inspeção. Comportamento efetivo de restauração de documento pelo navegador [nao verificado]. (`app/templates/ponto/ausencias.html:205`, `:218`, `:277`)

A rejeição em lote passa pela mesma recuperação de toast. A barra atual oferece Aprovar e Cancelar, e não possui botão chamando `rejeitarLote`. Essa função permanece definida. (`app/templates/ponto/ausencias.html:117`, `:332`)

O texto chega a `box.textContent`. Portanto, inclusive o nome do colaborador agregado no JSON é exibido como texto. As mensagens Django também passam por escape no template base. (`app/templates/core/_dialogo.html:37`, `app/templates/base.html:338`)

**FILA 2 — Estado único para respostas concorrentes.** Se dois lotes distintos concluírem durante os 900 ms anteriores à recarga, a segunda resposta substitui `ausenciaLote` da primeira. A recarga preservará somente a última mensagem. O smoke testa uma única resposta e um único GET posterior. (`app/templates/ponto/ausencias.html:314`, `app/ponto/tests/test_aviso_abono_portas_f2.py:469`, `:490`, `:511`)

## 7. REDs e mutantes

O placar fornecido registra controle g2 verde com 1.404 testes e M10 morto. A volta registra 20.962 testes, zero vermelhos, zero fora da catraca e ruff zero. (`x_4_placar.txt:14`, `x_4_placar.txt:15`, `x_5_volta.txt:1`) [nao verificado]

### Qualidade dos dados dos REDs

| REDs em `app/ponto/tests/test_aviso_abono_portas_f2.py` | Verificação |
|---|---|
| `:115`, `:137`, `:148` | POST real de lançamento. Batidas pendentes e turno noturno têm produtores correspondentes em `app/ponto/services/triagem_batida.py:705` e `app/ponto/registro_batida.py:221`. |
| `:161` | Fim aberto configurável pela porta real do cadastro. A fixture altera diretamente o cadastro. `app/ponto/views_tipos_ausencia.py:72`, `:86`. |
| `:181` | POST real com upload. O mock injeta falha após verificar linha e arquivo existentes. |
| `:204`, `:224` | Aprovação real, porém grupo legado montado diretamente por ORM. |
| `:246`, `:296` | Aprovação real com pendências fabricadas diretamente. O segundo prova rollback corrente, com a lacuna de resposta de B2. |
| `:323`, `:339`, `:349` | Edição real, incluindo alteração de tipo, faixa, estado e rollback da trilha. |
| `:374`, `:384` | Período parcial pela porta real. A ausência aprovada por minutos é produzível por `app/ponto/views.py:2562`. |
| `:415`, `:428` | Resolver real com banco, deduplicação, recusa real de sobreposição e contagem das chamadas ao juiz. |
| `:449` | GET e POST reais no cliente Django. O Chromium recebe a resposta do POST interceptada, reproduz a recarga e verifica o consumo. |

O teste adicional g2 verifica a composição das datas com escritor e juiz de datas simulados. O formatador é a função real extraída do serviço. (`app/ponto/tests/test_resolver_passa_na_frente.py:200`, `:233`, `:548`)

**FILA 3 — Parte das fixtures não reproduz o estado produzido pelas portas atuais.**

- `abono` sem documento nasce em `aguardando_documento` pelo cadastro semeado. A fixture o cria em `aguardando_decisao`, sem documento. O caminho real pode ser montado com anexo ou alteração válida do cadastro. (`app/ponto/migrations/0052_seed_tipoausencia.py:24`, `app/ponto/services/ausencia.py:1096`, `app/ponto/tests/test_aviso_abono_portas_f2.py:87`)
- Os irmãos com `documento_referencia` representam o esquema legado. A submissão atual grava um único range. Existência desses irmãos pendentes no acervo atual [nao verificado]. (`app/ponto/views.py:2694`, `app/ponto/tests/test_aviso_abono_portas_f2.py:206`)
- O RED fabrica férias pendentes. O produtor atual de férias materializa aprovadas, e a porta genérica recusa seu nascimento. Existência de férias pendentes legadas [nao verificado]. (`app/ponto/tests/test_aviso_abono_portas_f2.py:272`, `app/ponto/services/ausencia.py:423`, `:1615`)
- A batida retratada do RED conserva `aprovada=True` por default, enquanto a porta de retratação grava também `aprovada=False`. Ainda assim, o teste morde corretamente a exclusão por `retratada_em`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:120`, `app/ponto/models.py:68`, `app/ponto/registro_batida.py:398`, `app/ponto/turnos.py:3015`)

### Mordida dos mutantes

| Mutante | Falhas diferenciais no placar | Avaliação |
|---|---:|---|
| M1 | 5 | Lançamento e rollback com anexo. `x_4_placar.txt:3` |
| M2 | 2 | Grupo individual e rollback do grupo. `x_4_placar.txt:9` |
| M3 | 3 | Agregação do lote, rollback corrente e aviso apresentado. `x_4_placar.txt:4` |
| M4 | 3 | Edição de tipo/faixa e rollback. `x_4_placar.txt:10` |
| M5 | 2 | Período parcial e rollback. `x_4_placar.txt:5` |
| M6 | 2 | Agregação do Resolver e sucesso parcial. `x_4_placar.txt:11` |
| M7 | 1 | Precisamente o turno noturno. `x_4_placar.txt:6` |
| M8 | 4 | Recusa indevida do aviso novo. Também reforça a perda da recusa anterior apontada em B1. `x_4_placar.txt:12` |
| M9 | 1 | Precisamente o smoke de recarga. `x_4_placar.txt:7` |
| M10 | 3 | Dois REDs de banco e o novo teste g2 de composição. `x_4_placar.txt:15` | [nao verificado]

Os nomes das falhas correspondem às mordidas pretendidas. A asserção efetivamente atingida por cada execução é [nao verificado], pois o placar não fornece os tracebacks. Os três erros comuns de g1 desapareceram no controle g2. (`x_4_placar.txt:2`, `:14`)

## 8. Custo e obra concorrente

**FILA 4 — Recarregamento do histórico de batidas por dia.**

Para cada ausência aprovada, abonadora e com cobertura de D dias, há D chamadas a `batidas_do_dia_turno`. Cada chamada recarrega o histórico apurável inteiro do colaborador. Se houver contexto no pad, carrega também células e vínculos. (`app/ponto/services/ausencia.py:276`, `app/ponto/turnos.py:3436`, `:1876`, `:3155`, `:3190`)

Na carga principal, por chamada:

- Uma consulta de batidas.
- Com contexto, mais uma de células e uma de vínculos.
- Eventualmente, outra consulta para vínculos geradores faltantes. (`app/ponto/turnos.py:3155`, `:3190`, `app/escala/alimentacao.py:54`, `:149`, `:156`)

**Contraexemplo:** uma ausência abonadora de 30 dias, com batidas no pad de todos os dias, acrescenta 90 a 120 consultas somente nessas cargas. Um lote de dez ausências equivalentes pode acrescentar 900 a 1.200 consultas. Há ainda custo de processamento do histórico, cache de catálogo e savepoints. (`app/ponto/turnos.py:3219`, `app/ponto/catalogo/ausencias.py:267`, `app/ponto/views.py:2385`)

Em pendentes e tipos que não abonam, o juiz encerra antes da geometria. No Resolver, nenhuma segunda carga de batidas é acrescentada pela agregação. (`app/ponto/services/ausencia.py:262`, `:270`, `app/ponto/views.py:3612`, `:3640`)

Latência e número total de SQL medidos em produção [nao verificado].

### ABONO-LE-O-CATALOGO

Conflito textual direto com `ausencia.py` não aparece no diff de entrega fornecido. A fatia importa o juiz existente, cuja autoridade para o efeito é o catálogo vigente. (`x_1`, `app/ponto/services/ausencia.py:268`, `app/ponto/models.py:855`)

A compatibilidade da junção com o diff concorrente, incluindo eventuais mudanças de contrato do escritor e do catálogo, é [nao verificado].

## 9. Classes de reprovação anteriores

| Classe | Resultado da leitura |
|---|---|
| Segundo juiz | Nenhum novo predicado de abono ou de batida. `app/ponto/services/ausencia.py:260`, `app/ponto/views.py:2580` |
| Segundo escritor | As portas continuam delegando aos escritores existentes. `app/ponto/views.py:86`, `:2562`, `:3003` |
| Relógio fora da borda | O juiz existente usa `timezone.localdate()` para ausência aberta. Chamadas atravessando a meia-noite podem observar tetos distintos. Caso concreto de produção e necessidade de instante comum ao conjunto [nao verificado]. `app/ponto/services/ausencia.py:273` |
| Derivação paralela | Agregação de datas obtidas do juiz, sem reconstrução da regra de abono. `app/ponto/views.py:2390`, `:3612` |
| Selo sem mordida | Mutantes apresentam falhas diferenciais. Permanecem as limitações de fixtures da FILA 3. `x_4_placar.txt:3`, `:15` |
| Ordem de trava | Os novos atomics envolvem as portas, preservando sua ordem de aquisição. A trava de entrega precede a do colaborador quando aplicável. `app/ponto/services/ausencia.py:84`, `:108` |
| Campo com dois significados | As novas datas representam cobertura de ausência com batidas do respectivo turno. `app/ponto/services/ausencia.py:275`, `app/ponto/turnos.py:3416` |

**Competência exportada:** não identifiquei escrita nova de valores financeiros no diff. A invalidação de projeção permanece no escritor existente, que consul

[truncado em 20000 de 20393 caracteres]

## 20/12 04:35 · sessao 7dfc6a193f32 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 2 | proximo: Code conferir REDs e ordem das travas | onde: app/ponto/portas/celula.py:150,167

A cura foi construída na cópia, com a decisão de nascimento compartilhada pelos três escritores. (`app/ponto/portas/celula.py:150,385,840,1599`)

O [r.md completo](/tmp/tmp.xUEYIvabPX/r.md) contém as decisões D1–D8, os testes retirados, os REDs, os mutantes propostos e os módulos para certificação. [nao verificado]

**Dois bloqueios identificados por inspeção**

1. Atos compostos da main que chegam à escrita com o colaborador travado antes da entrega. A resolução depende das bordas reservadas pela D5. (`app/chamados/services/validacao.py:589`, `app/escala/services/cadastro_tipo.py:342`)
2. Selos fora do inventário da volta que precisam atualizar a alimentação AST e a instrumentação da ordem das travas. (`app/ponto/tests/test_cadastro_futuro_c5.py:71`, `app/escala/tests/test_gerador_folgas.py:65`)

**Verificação:** os 22 arquivos Python alterados passaram no `py_compile`. O `git diff --check` passou. ([r.md](/tmp/tmp.xUEYIvabPX/r.md:5)) [nao verificado]

Suíte, execução dos REDs e mordida dos mutantes permanecem **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## 20/12 04:32 · sessao a5eb6069d9c0 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

**M2 construída.** O consumidor agora toma Empresa → Colaborador em atomic próprio, após a fábrica de perguntas. `app/chamados/reconciliador.py:1714–1727`

- [Diff completo da cura](./../../../../../tmp/tmp.Enw07Jrpz2/m2.diff)
- [r.md — decisões, censo, asserções e mutantes](/tmp/tmp.Enw07Jrpz2/r.md)

| Mutante | RED esperado |
|---|---|
| N11 — retirar a trava da Empresa | T9, linha 278 |
| N12 — inverter a ordem das travas | T9, linha 280 |
| N13 — absorver a falha e baixar o evento | T10, linha 327 |

Referências em `app/folha/tests/test_consumidores_competencia_paga.py`.

**Validação estática:** `py_compile` rc 0 nos seis arquivos, `git diff --check` rc 0 e os três mutantes aplicáveis. Execução da suíte, REDs e morte dos mutantes [nao verificado]. [nao verificado]

O relatório registra também as pendências dos harnesses fora de ARQUIVOS, conforme solicitado. [r.md](/tmp/tmp.Enw07Jrpz2/r.md:67)

## 20/12 04:29 · sessao ae9b0385626f · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir o rito da petrea | onde: CLAUDE.md:325

### 1. Fidelidade aos cortes

- **CASO-DE-ORIGEM — fiel.** Preserva as obras abrangidas, a linha obrigatória no PRONTO, o portão até o pouso, os três momentos de sondagem e a obrigação de voltar ao caso quando ele não melhora. `CLAUDE.md:46-49`, `x_3_aval_caso_de_origem.txt:1`. [nao verificado]
- **FOLHA-ESTRATIFICA — fiel.** Preserva o juiz real, os atributos causais, a proibição de ID de colaborador, o universo inteiro da competência, FP e FN zerados e a conferência na competência anterior sem ajuste. `CLAUDE.md:259-262`, `x_2_aval_estratifica.txt:1`.

A execução da implantação nas obras abertas nascidas de BO, exigida pelo segundo corte, permanece [nao verificado].

### 2. Integridade do diff e das referências

**Conferência exata.** Revertendo em memória exclusivamente os trechos declarados nos anexos, obtive os seguintes hashes de blob.

| Arquivo | Base x_1 | Volta anterior x_5 | Cópia |
|---|---|---|---|
| `CLAUDE.md:46-262` | `c0a79b69b` | `13ce2f9b7` | `5ee3ffb5f` |
| `bin/tests/claude_md_linhas.ref:1` | `d408abd5c` | `34a49343a` | `864eb3e35` |
| `bin/tests/claude_md_regras.ref:1` | `d20145930` | `28ef8e649` | `4a26e5217` |

Todos coincidem com os índices de `x_1_obra.diff` e `x_5_delta.diff`. A reconstrução confirma a preservação do texto e da ordem fora dos trechos autorizados.

- **x_5:** oito linhas acrescentadas, zero retiradas. Os hashes das quatro linhas do CASO-DE-ORIGEM estão nas linhas 121, 649, 612 e 825 da referência. Os da estratificação estão nas linhas 205, 30, 181 e 565. `bin/tests/claude_md_linhas.ref`.
- **x_1:** os 25 hashes acrescentados correspondem às linhas novas ou substituídas. Os três retirados correspondem exatamente às linhas antigas 217, 237 e 238 do CLAUDE.md, com prefixos `b02cc17a`, `570729b7` e `dbc81e96`. `x_1_obra.diff`, `CLAUDE.md:221-262`.
- O multiconjunto completo de hashes do texto atual e das skills coincide integralmente com a referência, pelo algoritmo do próprio selo. `bin/tests/test_claude_md_regras_preservadas.sh:116-128`.
- Os quatro nomes novos de x_5 estão registrados corretamente. O laudo anterior havia enumerado somente três, omitindo `CASO-DE-ORIGEM-1812-0825`. A referência atual inclui o identificador. `bin/tests/claude_md_regras.ref:18-19,77-78`.

### 3. Certificação do cálculo

A leitura normativa é inequívoca. FP e FN zerados qualificam o filtro de **QUANTO AFETA**. A certificação continua exigindo bateria de casos pela regra e propriedades fixas. `CLAUDE.md:39-58,249-262`, `app/docs/LEIS.md:138,159`.

Usar a estratificação como certificado violaria a LEI-AKITA 13, a L-110 e a L-114.

### 4. Compatibilidade com a lei viva

- PARADA 2 e 3 preservam as exigências de `!` e o tratamento de lacunas de lei. `CLAUDE.md:193-207,235-242`.
- PARADA 4 e 5 preservam a competência sobre desenho, liberação do B3 e decisão técnica. `.claude/skills/paradas-e-avais/SKILL.md:20-46`.
- MENOS-E-MAIS, o limiar de dez colaboradores e os portões vigentes continuam aplicáveis. `CLAUDE.md:179-184,244-253`.
- A L-117 está respeitada. Ambos os cortes possuem origem literal e registro. `app/docs/LEIS.md:140,534,547`.

As inserções são legíveis e coerentes com as regras vizinhas.

### 5. Leitores e selos

| Leitor | Conferência |
|---|---|
| LEI-AKITA | Reproduzi o contador literal. **13 itens**. As novas linhas são continuação do item 13. `bin/tests/test_lei_akita.sh:44-47` |
| Preservação do CLAUDE.md | Nomes e hashes conferidos. Índice e âncoras preservados. `bin/tests/test_claude_md_regras_preservadas.sh:54-128` |
| Recorte RAIAS 3 e CODEX 2 | Âncoras textuais preservadas e inserções anteriores aos blocos recortados. `bin/tests/test_agente_no_modelo.sh:357-367`, `CLAUDE.md:266,299` |
| Teto de construtores | Expressões e trechos procurados preservados. `bin/tests/test_teto_construtores_fonte_unica.sh:15-19,47-51` |
| Stop e B3 | Leem o estado operacional, o RELATO e o diff do merge. Nenhuma quebra introduzida nas entradas examinadas. `bin/hook_stop_fila1.py:1754-1784`, `bin/disjuntor.py:2472-2505` |
| Commit e push | Continuam delegando ao selo LEI-AKITA. `bin/commit_msg.sh:52-55`, `bin/pre-push.sh:38` |

### Fila — 2 achados

1. **Lacuna já identificada:** falta procedimento geral quando a estratificação não consegue zerar FP e FN. Destino pela PARADA 3 e L-117 quando ocorrer caso concreto. `x_2_aval_estratifica.txt:1`, `CLAUDE.md:197-207`.
2. **Referência textual preexistente desatualizada:** o molde da fatia ainda declara 12 itens da LEI-AKITA. O contador correto exige 13. `bin/molde_fatia/LEIAME:50`, `bin/tests/test_lei_akita.sh:45-46`.

Nenhum dos dois constitui regressão criada pela volta ou descumprimento textual do PRONTO desta fatia. `CLAUDE.md:166-174`.

Suite completa, mutantes, commit efetivo e aprovação final da pétrea [nao verificado]. Os selos completos criam arquivos temporários, portanto a conferência limitou-se às verificações somente leitura. `bin/tests/test_claude_md_regras_preservadas.sh:135-138`.

## 20/12 04:18 · sessao 08b6e2547382 · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: fatia de DIA-DA-BATIDA-JUIZ-UNICO | onde: app/chamados/services/disputa_emissao.py:392 e app/chamados/services/fio.py:2168

## 1. JA FAZ?

**Existe escritor único, mas ainda existe uma entrada capaz de entregar ao escritor o dia errado.** `orfao_14h` pertence à família MARCO. Essa família recebe o dia indicado pelo produtor, mesmo quando a indicação veio de uma data civil. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/services/fio.py:2138-2179`.

O mecanismo que permite o defeito é o seguinte.

1. O emissor prefere `contexto[motivo]['data']`. Consulta o juiz da batida como alternativa quando falta essa data. `app/chamados/services/disputa_emissao.py:392-413`.
2. O nascimento de uma pergunta MARCO dispensa a derivação automática de `batida_origem_id`. `app/chamados/models.py:4405-4422`.
3. `dia_do_turno_da_celula` aceita o dia recebido. A função pressupõe que ele veio de uma célula. `app/ponto/turnos.py:3099-3104`.
4. A porta permite o nascimento sem chamado-destino. Com destino, também admite determinadas diferenças D/D+1. `app/chamados/models.py:3539-3550`, `app/chamados/juizes.py:2556-2558`, `app/chamados/juizes.py:2584-2612`.
5. A pergunta recebe a célula do dia assim obtido. O C6 pode absolver pela célula da folga, e o reconciliador grava `celula_absolveu`. `app/chamados/models.py:3553-3557`, `app/chamados/juizes.py:1641-1665`, `app/chamados/reconciliador.py:749-754`.

### Censo dos produtores

| Produtor | Dia que entrega à porta | Fonte |
|---|---|---|
| App, API e kernel gêmeo | Dia do turno pelo T1 da batida, com identificação da entrada aberta | `app/api/views.py:620-650,737-759`, `app/api/views_core.py:609-639,726-748` |
| Web/PWA | Dia do turno pelo T1 após registrar | `app/ponto/services/triagem_batida.py:739-756` |
| Detector de anomalias | Dia do turno da entrada aberta. A antiga derivação do dia da saída esperada foi substituída | `app/chamados/detector_anomalias.py:29-53`, `app/escala/servico_jornada.py:495-510` |
| Entradas pendentes | T1 pela PK da batida. O contexto auxiliar ainda contém data civil para apresentação | `app/chamados/services/disputa_emissao.py:276-303`, `app/ponto/utils_turno_orfao.py:31-42` |
| Fábrica da célula | Dia da célula | `app/chamados/services/fabrica_da_celula.py:165-176,294-304` |
| Cron turno aberto | `tm.data_turno` | `app/ponto/management/commands/processar_alertas_turno.py:316-385` |
| Cron avançado | Dia consultado do TurnoMaterializado | `app/ponto/management/commands/processar_alertas_avancados.py:57-63,134-137,192` |
| Detector de ausências | `data_ref`, entregue ao repasse | `app/ponto/management/commands/detectar_ausencias.py:705-724,818,830` |
| Repasse com entrada identificada | Dia do turno pelo T1 | `app/chamados/services/disputa_emissao.py:1348-1382` |
| Repasse pela ata | Dia declarado pelo chamado e marcos da célula | `app/chamados/services/disputa_emissao.py:1221-1233,1320-1340` |
| **Repasse órfão sem origem** | Pode extrair dia civil de timestamp do contexto | `app/chamados/services/disputa_emissao.py:1393-1412`, `app/chamados/data_evento.py:16-36` |
| **Emissão genérica** | Aceita data do contexto como dia do turno | `app/chamados/services/disputa_emissao.py:392-413,451-479` |
| Declaração do colaborador e admin | Dia da célula do marco faltante | `app/chamados/services/declaracao_texto.py:397-404,709-710` |
| Par de intervalo | Reutiliza perguntas existentes, identificadas pelo mesmo dia | `app/chamados/services/materializacao.py:139-160,1951-1972`, `app/chamados/services/validacao.py:670-688` |
| BUG-PAR-103 | Desfaz estado de perguntas existentes, preservando sua data | `app/chamados/management/commands/bug_par_103.py:38-113` |
| Reatamento de órfã existente | Data a linha se o campo estiver vazio. Para linha já datada existe o re-chaveamento | `app/chamados/services/fio.py:1192-1204,1313-1382` |
| Conversa/reabertura administrativa/âncora ausente | Dia civil, por semântica própria da conversa | `app/chamados/models.py:3443-3451`, `app/chamados/services/acoes_disputa.py:278`, `app/chamados/services/disputa_emissao.py:466,1547` |

O detector legado de intervalo ainda possui derivação civil do instante do marco, mas está declarado como vigia. Sua participação em nascimento atual de perguntas [nao verificado]. `app/ponto/management/commands/detectar_intervalo_ausente.py:78-100`.

### As curas posteriores a 12/11

| Cura | Pouso registrado | Alcance | [nao verificado]
|---|---|---|
| DIA c25 | 10/12 15:54:06 | Ramo E das APIs. `app/docs/RELATO.md:2835,2844` |
| DIA a32 | 12/12 22:00 | Evolução do juiz do turno. `app/docs/RELATO.md:6055` |
| SAIDA-NOTURNA | 13/12 18:24 | Texto do marco noturno e decisão de fato ocupado. `app/docs/RELATO.md:7447-7448`, `app/docs/BACKLOG.md:2624` |
| DIA f21 | 19/12 03:31:33 | Unificação do dia da batida. `app/docs/RELATO.md:1119` |
| MSG-0 c22 | 19/12 14:12:41 | Escritor da justificativa e encerramento da cobrança ligada. `app/docs/RELATO.md:1649`, `app/docs/CORTES.md:851-852` |

**Conclusão sobre pergunta nova:** a garantia continua incompleta na emissão genérica. Um contexto legado ou incoerente com D+1 pode chegar à porta como marco, inclusive sem chamado-destino. `app/chamados/services/disputa_emissao.py:392-413,451-479`, `app/chamados/services/fio.py:2168-2173`.

O repasse órfão possui guardas que recusam a folga já conhecida. Assim, a ocorrência efetiva de um novo caso após f21 ou MSG-0 permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:907-918,1393-1404`.

**As duas de dezembro:** x3 comprova dois colaboradores e dois dias reconhecíveis na competência 12. Os IDs das perguntas, suas datas de nascimento e suas portas de origem permanecem [nao verificado]. `x_3_medida.txt:1` (anexo).

## 2. QUANTO AFETA?

Medida de 19/12 fornecida no anexo:

| Competência | Colabs | Dias reconhecíveis | Sem prova | Destino |
|---|---:|---:|---:|---|
| 07/2026 | 0 | 0 | 0 | Sem caso |
| 08/2026 | 11 | 13 | 9 | Lista para ! |
| 09/2026 | 15 | 18 | 43 | Lista para ! |
| 10/2026 | 14 | 14 | 120 | Estoque aberto |
| 11/2026 | 16 | 16 | 278 | Estoque aberto |
| 12/2026 | 2 | 2 | 43 | Estoque aberto |
| **Total** | — | **63** | **493** | **556** |

Fonte `x_3_medida.txt:1-6` (anexo), com a situação de 08 e 09 determinada pelo pedido. Situação individual das demais competências [nao verificado].

São **31 dias reconhecíveis nas entregues e 32 nas demais**. Os 493 sem prova permanecem candidatos à investigação. A unidade da medida antiga de 66 perguntas e a unidade de dias da medida atual impedem comparação direta. `app/docs/BACKLOG.md:2741`, `x_3_medida.txt:1-6`.

### Sonda SELECT-only

A data real de nascimento vem da trilha `pergunta_emitida`, gravada no nascimento efetivo da pergunta. A trilha é best-effort. Sua ausência produz coorte desconhecida. `app/chamados/models.py:3687-3700`, `app/core/models.py:296-307`, `app/core/auditoria.py:18-29`.

A função `perguntas_absolvidas_pela_celula` julga candidatas atuais do seletor, que exclui materializadas. Para o estoque histórico, a evidência é o carimbo gravado, acompanhado da resposta projetada no instante do carimbo. Isso permite medir ambos os estados. `app/chamados/reconciliador.py:798-860`, `app/chamados/models.py:5023-5065,5150-5162`.

O código abaixo percorre o universo de `orfao_14h` das competências 07 a 12, sem amostragem, respeitando as bordas da competência, com interrupção declarada pelo relógio. Execução [nao verificado].

```python
import signal, time, logging
from collections import defaultdict

inicio = time.monotonic()
baldes = defaultdict(list)
total, lidas = '[nao verificado]', 0
status = 'COMPLETA'

class Prazo(BaseException):
    pass

def parar(*_):
    raise Prazo()

old = signal.signal(signal.SIGALRM, parar)
signal.setitimer(signal.ITIMER_REAL, 75)
logging.disable(logging.CRITICAL)

try:
    import datetime as dt
    from zoneinfo import ZoneInfo
    from django.db import connection, transaction
    from django.db.models import Exists, OuterRef
    from django.contrib.auth.models import User
    from django.utils import timezone
    from chamados.models import PerguntaDisputa as P, DecisaoPergunta as A
    from chamados.juizes import (
        _dia_de_turno_da_pergunta, pergunta_viva,
        pergunta_respondida, texto_vazio, tranca_da_consulta,
    )
    from chamados.reconciliador import (
        qs_perguntas_absolviveis, perguntas_absolvidas_pela_celula,
    )
    from chamados.management.commands.migrar_data_evento_dia_do_turno import (
        _fonte_viva, _Fora,
    )
    from chamados.services.vigia_fio import competencia_do_dia_entregue
    from core.models import LogAuditoria
    from core.observ import engolidos
    from ponto.turnos import _carregar_dias_das_batidas
    from ponto.janelas import janela_atual

    TZ = ZoneInfo('America/Sao_Paulo')
    um = dt.timedelta(days=1)
    NV = '[nao verificado]'
    marcos = [
        (dt.datetime(2026,12,10,15,54,6,tzinfo=TZ), 1),
        (dt.datetime(2026,12,12,22,0,tzinfo=TZ), 60),
        (dt.datetime(2026,12,13,18,24,tzinfo=TZ), 60),
        (dt.datetime(2026,12,19,3,31,33,tzinfo=TZ), 1),
        (dt.datetime(2026,12,19,14,12,41,tzinfo=TZ), 1),
    ]
    alvo = {f'{m:02d}/2026' for m in range(7,13)}

    def nascimento(logs):
        if len(logs) != 1:
            return (NV,) * (1 + len(marcos)), None
        d, destino = logs[0]
        d = d.astimezone(TZ)
        coorte = tuple(
            'antes' if d < m else
            'depois' if d >= m + dt.timedelta(seconds=s)
            else 'fronteira'
            for m, s in marcos
        )
        return (d.date().isoformat(), *coorte), destino

    def resposta(p, corte=None):
        x = A.composta(p, agora=corte)
        if pergunta_respondida(x):
            return 'respondida'
        if x.respondida_em is not None or not texto_vazio(x.resposta_colab):
            return 'par_incompleto'
        return 'sem_resposta'

    memo = {}

    def comp(d, c):
        if d is None:
            return NV, NV
        _, fim = janela_atual(d, c.empresa)
        return fim.strftime('%m/%Y'), competencia_do_dia_entregue(
            d, c.empresa, memo
        )

    def localizar(p, c, turnos, dias):
        fontes = [
            (b, t) for t in turnos for b in t.batidas
            if (b.pk == p.batida_origem_id if p.batida_origem_id
                else b.pergunta_origem_id == p.pk)
        ]
        if not fontes and not p.batida_origem_id:
            try:
                r = _fonte_viva(p, c, turnos)
            except _Fora:
                r = None
            fontes = [r] if r else []
        if len(fontes) != 1:
            return None, 'sem_prova'
        b, t = fontes[0]
        d = dias.get(b.pk)
        if d is None or d != t.data_turno:
            return None, 'sem_prova'
        if t.entrada is not None and t.saida is None:
            return d, 'aberto'
        if t.entrada is not None and t.saida is not None:
            return d, 'fechado'
        return d, 'sem_par'

    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '5000ms'")

        agora = timezone.now()
        sistema_pk = User.objects.values_list('pk', flat=True).get(
            username='sistema'
        )
        elig = qs_perguntas_absolviveis(
            OuterRef('disputa__colaborador_id'), agora=agora
        ).filter(pk=OuterRef('pk'))

        q = P.objects.filter(
            motivo='orfao_14h', tipo_resposta='hora', conversa=False,
            data_evento__range=(dt.date(2026,6,1), dt.date(2026,12,28)),
        ).annotate(elegivel=Exists(elig))

        total = q.count()
        cids = list(q.order_by().values_list(
            'disputa__colaborador_id', flat=True
        ).distinct().order_by('disputa__colaborador_id'))

        for i in range(0, len(cids), 8):
            ids = cids[i:i+8]
            falhas = engolidos()['total']
            ps = list(q.filter(disputa__colaborador_id__in=ids)
                .select_related(
                    'disputa__colaborador__empresa', 'celula',
                    'chamado_destino',
                ).prefetch_related('decisoes').order_by('pk'))

            logs = defaultdict(list)
            for pk, criado, destino in LogAuditoria.objects.filter(
                acao='pergunta_emitida', modelo='PerguntaDisputa',
                objeto_id__in=[p.pk for p in ps],
            ).values_list(
                'objeto_id', 'criado_em',
                'valor_depois__destino_no_nascimento',
            ):
                logs[pk].append((criado, destino))

            mapa = _carregar_dias_das_batidas(
                ids, min(p.data_evento for p in ps)-2*um,
                max(p.data_evento for p in ps)+um, ate=agora,
            )
            grupos = defaultdict(list)
            for p in ps:
                grupos[p.disputa.colaborador_id].append(p)

            linhas = []
            for cid, grupo in grupos.items():
                c = grupo[0].disputa.colaborador
                ts, dias = mapa.get(cid, ([], {}))

                with tranca_da_consulta(
                    grupo, memo_inicial={('sistema',): sistema_pk}
                ):
                    absolvidas = {
                        p.pk for p in perguntas_absolvidas_pela_celula(
                            c, [p for p in grupo if p.elegivel],
                            agora=agora, estrito=True,
                        )
                    }
                    for p in grupo:
                        V = _dia_de_turno_da_pergunta(p)
                        D, estado_turno = localizar(p, c, ts, dias)
                        cv, cd = comp(V, c), comp(D, c)
                        if cv[0] not in alvo and cd[0] not in alvo:
                            continue

                        carimbo = (
                            p.via_resolucao == P.VIA_CELULA_ABSOLVEU
                            and p.materializada_em is not None
                        )
                        coorte, destino = nascimento(logs[p.pk])
                        k = (
                            cv, cd, coorte, carimbo,
                            resposta(p, p.materializada_em)
                                if carimbo else 'sem_carimbo',
                            resposta(p, agora),
                            (p.pk in absolvidas) if p.elegivel
                                else 'fora_seletor',
                            pergunta_viva(p, agora=agora),
                            (V-D).days if D is not None else NV,
                            estado_turno,
                            p.celula.trabalha
                                if p.celula_id and p.celula.data == V else NV,
                            p.disputa.fechada_em is not None,
                        )
                        linhas.append((k, (p.pk, cid, V, D, destino)))

            if engolidos()['total'] != falhas:
                raise RuntimeError('juiz indeterminado')

            for k, linha in linhas:
                baldes[k].append(linha)
            lidas += len(ps)

except Prazo:
    status = 'PAREI: teto de relogio, parcial'
except Exception:
    status = 'PAREI: erro de consulta ou juiz, parcial'
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    try:
        signal.setitimer(
            signal.ITIMER_REAL, max(0.001, 79-time.monotonic()+inicio)
        )
        for k, rows in sorted(baldes.items(), key=lambda z: str(z[0])):
            print(
                k,
                'perguntas', len(rows),
                'colabs', len({c for _,c,_,_,_ in rows}),
                'dias_gravados', len({(c,v) for _,c,v,_,_ in rows}),
                'dias_turno_provados',
                len({(c,d) for _,c,_,d,_ in rows if d is not None}),
                'ids', [(p,c,dest) for p,c,_,_,dest in rows],
                flush=True,
            )
    except Prazo:
        status = 'PAREI: teto de relogio, impressao parcial'
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, old)
        print(status, 'lidas', lidas, 'universo', total,
              'segundos', round(time.monotonic()-inicio, 1))
        print('FIM')
```

**Leitura da chave de saída**, pela ordem utilizada na sonda (`app/chamados/models.py:3013-3052,3093,3171,4311`, `app/chamados/juizes.py:1595-1665`):

- Competência gravada e entregue, competência do turno e entregue.
- Data de nascimento e coortes c25, a32, SAIDA, f21, MSG-0.
- Carimbo `celula_absolveu`, resposta no carimbo e resposta atual.
- Absolvição pelo seletor e juiz atuais, vitalidade atual.
- Diferença entre dia gravado e dia do turno, estado do turno, trabalho na célula gravada, disputa fechada.

O balde da classe procurada tem carimbo verdadeiro, `sem_resposta` no carimbo, diferença **1** e turno `aberto`. A condição atual de folga e o fechamento da disputa aparecem separadamente. O estado histórico do cadastro permanece [nao verificado]. `app/chamados/services/fio.py:1313-1332`, `app/chamados/reconciliador.py:749-772`.

#### Proveniência dos campos

| Campo ou autoridade | Arquivo:linha |
|---|---|
| `motivo`, `data_evento`, `conversa`, `batida_origem_id`, `tipo_resposta` | `app/chamados/models.py:3020-3045` |
| `resposta_colab`, `respondida_em`, `validada_em` | `app/chamados/models.py:3050-3052` |
| `celula_id`, `disputa_id`, `colaborador_id` | `app/chamados/models.py:3013-3038` |
| `via_resolucao`, `VIA_CELULA_ABSOLVEU`, `materializada_em` | `app/chamados/models.py:3093,3171,4311` |
| `chamado_destino_id` | `app/chamados/models.py:4303` |
| Dono da disputa, fechamento | `app/chamados/models.py:1970,1991` |
| Batida, instante, pergunta de origem | `app/ponto/models.py:27-45` |
| Célula, dia, trabalha, veredito | `app/escala/models.py:1843-1844,1930` |
| Turno, entrada, saída e dia | `app/ponto/turnos.py:43,323-330` |
| T1 real em lote | `app/ponto/turnos.py:3070-3097,3140-3236` |
| Reconhecimento pela saída esperada e fonte única | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:83-127` |
| Competência e entregue | `app/ponto/janelas.py:22-76`, `app/chamados/services/vigia_fio.py:839-861` |
| Empresa e corte | `app/colaboradores/models.py:46,321` |
| Trilha de nascimento e destino original | `app/chamados/models.py:3693-3698`, `app/core/models.py:296-307` |
| Juiz da resposta e projeção temporal | `app/chamados/juizes.py:1745-1755`, `app/chamados/models.py:5023-5065` |
| Tranca e usuário sistema | `app/chamados/juizes.py:1308-1332,1399-1405`, `app/core/utils.py:6-18` |

A sonda contabiliza dias distintos dentro de cada balde. Para confrontar os 63 dias de x3, a consolidação por competência deve fazer união dos pares `(colaborador_id, D)`. Somar distintos dos baldes pode duplicar dias. `x_3_medida.txt:1-6`, [nao verificado] em execução.

## 3. CABE NA ORIGEM?

**Sim. A cura de nascimento cabe na resolução do dia pelo escritor único.** A atribuição já está centralizada em `gravar_dia_do_fato`. A garantia semântica precisa estar presente antes do dedup e da seleção da célula, em `dia_do_turno_da_linha` e nas entradas que lhe entregam a identidade do fato. `app/chamados/services/fio.py:1072-1083,2138-2179`, `app/chamados/models.py:3531-3565`.

O leitor `_dia_de_turno_da_pergunta` simplesmente devolve o campo gravado para perguntas de fato. Corrigir esse leitor isoladamente deixaria a chave, a célula e a identidade divergentes. `app/chamados/juizes.py:346-350`, `app/chamados/models.py:3345-3417`.

### Estoque em competência aberta

Existem tanto a porta quanto o comando:

- `rechavear_data_evento` preserva PK, resposta, validação e carimbo. Troca o dia e a FK da célula, relavra e registra trilha. `app/chamados/services/fio.py:1313-1382`.
- `migrar_data_evento_dia_do_turno` é o gatilho que classifica o acervo, mede efeito, aplica pela porta e guarda reversão. `app/chama

[truncado em 20000 de 29119 caracteres]

## 20/12 04:17 · sessao 9698aaeef845 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: completar a ordem das travas no consumidor do outbox e certificar m1 | onde: app/chamados/reconciliador.py:1714

## Entrega

- [Diff completo da construção](/tmp/tmp.TRFQtIt48x/m1.diff)
- [r.md com decisões, censo, REDs e mutantes](/tmp/tmp.TRFQtIt48x/r.md)
- [Novo selo T1–T7](folha/tests/test_consumidores_competencia_paga.py)

`py_compile` concluiu com rc 0 nos 12 arquivos Python alterados. O diff passou em `git diff --check` e os dez mutantes passaram individualmente na conferência de aplicação. Suíte, RED executado, morte dos mutantes e efeito em produção **[nao verificado]**. [nao verificado]

## Decisões

| D | Implementação |
|---|---|
| D1 | Sete consumidores passaram a consultar K10. Origem em `app/folha/services/competencia_paga.py:37`. |
| D2 | Janela existente preservada. As derivações coincidem por inspeção em `app/ponto/janelas.py:72`, `app/folha/services/competencia_paga.py:29` e `app/ponto/services/dia_pago.py:748`. |
| D3 | Cache por tripla, contadores `exportada` e `paga_fora` distintos. `app/chamados/services/cobranca_folha.py:63–72`. |
| D4 | Anterior paga sai da lavra e corrente paga sai da central. `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/services/gestao_he.py:477`. O texto “As competências corrente e anterior já foram entregues” exige revisão no próximo lote. `app/templates/relatorios/index.html:129`. |
| D5 | Leitura e escrita consultam K10. Escrita toma Empresa antes do colaborador, verifica a ordem e conserva o SHARE do TXT. `app/ponto/services/ponta_pequena.py:58–64`, `app/ponto/portas/he.py:370–410`. |
| D6 | Autoridade humana preservada. T7 exige aceitação em A. `app/ponto/portas/he.py:178–252`, `app/folha/tests/test_consumidores_competencia_paga.py:144–153`. |
| D7 | K10 governa exclusivamente o alcance adicional, sob Empresa previamente travada. `app/ponto/management/commands/marcar_abandono_provisorio.py:78,96–102`. |
| D8 | Fonte consultada sob Empresa no apply. Texto de A identifica pagamento externo e texto de B permanece igual. A identidade idempotente reconhece os dois prefixos pela mesma âncora. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:28–42,101–105,128–142`. |
| D9 | Porta da batida e guarda monetária preservadas. `app/ponto/registro_batida.py:203–232`, `app/ponto/services/fechamento.py:39–53`. |
| D10 | Juízes novos = 0. Escritores existentes em `app/folha/services/competencia_paga.py:101–144` e `app/folha/models.py:174–221`. |

## Bloqueio D5

O consumidor do outbox adquire Colaborador em `app/chamados/reconciliador.py:1714` e chama `decidir_eventos` em `:1718`. Falta adquirir Empresa antes de Colaborador.

A chamada que chega nessa condição é recusada pela conferência de ordem existente quando precisa escrever uma decisão nova. A captura do consumidor mantém o evento pendente. `app/ponto/portas/he.py:394–410`, `app/chamados/reconciliador.py:1719–1730`.

O outro chamador de produção é exclusivamente dry-run. `app/ponto/management/commands/recusar_ponta_pequena.py:95–100`.

O censo completo, incluindo os chamadores de teste, consta no [r.md](/tmp/tmp.TRFQtIt48x/r.md). [nao verificado]

### Selos existentes

| Arquivo | Antes → depois |
|---|---|
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157` | `empresas_exportadas_no_escopo` → `competencia_ja_paga` |
| `app/chamados/tests/test_atalho_he_na_central.py:136–198` | Mock K6 → mock K10, preservando uma resposta lógica pela anterior |
| `app/chamados/tests/test_atalho_he_na_central.py:285–305` | 2/3/4 consultas TXT → 2 TXT + 2 marca em cada cenário. Tetos de fotos e decisões preservados |
| `app/ponto/tests/test_abandono_nucleo.py:130–152` | Espião K6 → espião K10, preservando as verificações da trava |
| `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:94–121` | Empresa antes de C na guarda → Empresa antes de C também na recusa fora da guarda |

**Pendências fora de ARQUIVOS:**

- `app/ponto/tests/test_atomicidade_porta_he.py:138–143` toma C antes da recusa concorrente. Precisa tomar Empresa anteriormente.
- `app/ponto/tests/test_feriado_um_juiz_porta.py:716–741` encadeia decisão humana e recusa em outro dia. Ordem efetiva dos sentinelas da fixture **[nao verificado]**.
- `app/ponto/tests/test_ponta_pequena_prazo_evento.py:344–380` espiona o antigo leitor K6 durante a prova da concorrência com TXT.
- `app/chamados/tests/test_o261e_f5_alcance.py:539–544` injeta K6 na seleção da competência anterior.
- `app/folha/tests/test_k6_competencia_entregue.py:234–255` protege a composição da guarda de célula. Pertence ao lote de K9.

## RED-CERTO

A=marca externa, B=TXT vigente, C=aberta, D=TXT revogado. As fixtures usam `marcar`, `desfazer`, `registrar` e `invalidar`. `app/folha/tests/test_consumidores_competencia_paga.py:38–53`.

LEI-AKITA: origem=`app/folha/services/competencia_paga.py:37`; testemunhas=D1; RED=`app/folha/tests/test_consumidores_competencia_paga.py`; quem-mais-le=censo x_1; juízes novos=0; padrão=Single Writer Principle.

### Mutantes

Os blocos são independentes e aplicáveis à cura com `git apply --recount --unidiff-zero`. Os testes indicados devem falhar pelos motivos descritos. Execução **[nao verificado]**. [nao verificado]

**N1 — Cobrança volta ao K6.** T1 deve falhar porque A volta a ser cobrável. `app/folha/tests/test_consumidores_competencia_paga.py:71–90`.

```diff
diff --git a/app/chamados/services/cobranca_folha.py b/app/chamados/services/cobranca_folha.py
--- a/app/chamados/services/cobranca_folha.py
+++ b/app/chamados/services/cobranca_folha.py
@@ -47 +47 @@
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
@@ -68 +68 @@
-        cache[chave] = competencia_ja_paga(*chave, fonte=True)
+        cache[chave] = 'exportacao' if competencia_entregue(*chave) else None
```

**N2 — Lavra volta ao K6.** T2 anterior deve falhar pela inclusão de A. `app/folha/tests/test_consumidores_competencia_paga.py:92–100`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -339 +339 @@
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
@@ -344 +344 @@
-    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
```

**N3 — Central volta ao K6.** T2 central deve falhar pela aparição de A no atalho. `app/folha/tests/test_consumidores_competencia_paga.py:102–120`.

```diff
diff --git a/app/ponto/services/gestao_he.py b/app/ponto/services/gestao_he.py
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -465 +465 @@
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
@@ -477 +477 @@
-            if indice == 0 and competencia_ja_paga(empresa.pk, mes, ano):
+            if indice == 0 and competencia_entregue(empresa.pk, mes, ano):
```

**N4 — Leitura da ponta volta ao K6.** T3 deve falhar no motivo de A. `app/folha/tests/test_consumidores_competencia_paga.py:122–142`.

```diff
diff --git a/app/ponto/services/ponta_pequena.py b/app/ponto/services/ponta_pequena.py
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -44 +44 @@
-    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
+    from chamados.services.vigia_fio import competencia_do_dia_entregue
@@ -58,6 +58 @@
-    tripla = tripla_da_competencia(data, colaborador.empresa)
-    if memo is None:
-        memo = {}
-    if tripla not in memo:
-        memo[tripla] = competencia_ja_paga(*tripla)
-    if memo[tripla]:
+    if competencia_do_dia_entregue(data, colaborador.empresa, memo):
```

**N5 — Porta escritora volta ao K6.** T3 e T7 devem falhar pela criação automática de decisão em A. `app/folha/tests/test_consumidores_competencia_paga.py:122–153`.

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -394 +394 @@
-    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
+    from chamados.services.vigia_fio import competencia_do_dia_entregue
@@ -410 +410 @@
-    if competencia_ja_paga(*tripla_da_competencia(data, colaborador.empresa)):
+    if competencia_do_dia_entregue(data, colaborador.empresa):
```

**N6 — Empresa volta a depender da guarda.** T4 deve falhar pela ausência da Empresa antes de Colaborador fora da guarda. `app/folha/tests/test_consumidores_competencia_paga.py:158–192`.

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -375,2 +375,4 @@
-
-        if not colaboradores_travados() and colaborador.empresa_id not in entregas_travadas():
+        from ponto.services.fechamento import GUARDA_COMPETENCIA, competencia_do_fato
+
+        if (competencia_do_fato(colaborador, data) in GUARDA_COMPETENCIA
+                and not colaboradores_travados() and colaborador.empresa_id not in entregas_travadas()):
```

**N7 — Abandono volta ao K6.** T5 deve falhar pela ausência indevidamente criada em A. `app/folha/tests/test_consumidores_competencia_paga.py:207–226`.

```diff
diff --git a/app/ponto/management/commands/marcar_abandono_provisorio.py b/app/ponto/management/commands/marcar_abandono_provisorio.py
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -25 +25 @@
-        from folha.services.competencia_paga import competencia_ja_paga
+        from folha.export import competencia_entregue
@@ -100 +100 @@
-                    if competencia_ja_paga(colab.empresa_id, mes, ano):
+                    if competencia_entregue(colab.empresa_id, mes, ano):
```

**N8 — Pauta volta ao K6.** T6 deve falhar pela ausência de cabeça DP em A. `app/folha/tests/test_consumidores_competencia_paga.py:239–284`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -92 +92 @@
-        from folha.services.competencia_paga import competencia_ja_paga
+        from folha.export import competencia_entregue
@@ -105 +105 @@
-                fonte = competencia_ja_paga(emp.pk, mes, ano, fonte=True)
+                fonte = 'exportacao' if competencia_entregue(emp.pk, mes, ano) else None
```

**N9 — Marca somada em exportada.** T1 deve falhar no par de contadores. `app/folha/tests/test_consumidores_competencia_paga.py:88`.

```diff
diff --git a/app/chamados/services/cobranca_folha.py b/app/chamados/services/cobranca_folha.py
--- a/app/chamados/services/cobranca_folha.py
+++ b/app/chamados/services/cobranca_folha.py
@@ -70 +70 @@
-        _conta('exportada' if cache[chave] == 'exportacao' else 'paga_fora')
+        _conta('exportada')
```

**N10 — Pauta externa afirma TXT.** T6 deve falhar no texto de A. `app/folha/tests/test_consumidores_competencia_paga.py:263–266`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -38 +38 @@
-        informacao = 'Competencia paga fora do sistema.'
+        informacao = 'O TXT exportado NAO foi tocado (L-092).'
```

Os dez mutantes têm casos distinguíveis no selo novo. Certificação da morte de cada um **[nao verificado]**.

## 20/12 04:14 · sessao cf99954c29df · - · - · origem=Ronald (tmux)

Sonda e referências transmitidas ao agente principal. A consulta usa a autoridade T1 em lote, o seletor e gerador reais de absolvição, a trilha de emissão e o juiz de competência, com transação somente leitura e limite de relógio.

A criação da pergunta depende da trilha `pergunta_emitida`, que pode faltar. `app/chamados/models.py:3687-3700`, `app/core/models.py:296-307`.

As duas ocorrências de dezembro representam dois colaboradores e dois dias no anexo. Identidade das perguntas, nascimento e origem permanecem [nao verificado].

Nenhuma execução em produção ou escrita de arquivo foi realizada. A execução da sonda permanece [nao verificado].

## 20/12 04:13 · sessao 7423ecc3b446 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | bloqueia 4 | proximo: reduzir + concentrar o nascimento da celula na porta unica e retirar o preparo coletivo do atendimento | onde: app/ponto/portas/celula.py:341,820,1558,1599

**Decisão — REDUZIR ESCOPO.** A O50 precisa impedir o nascimento indevido da célula, preservar o previsto zero e encaminhar a batida ao DP. O preparo indiscriminado de empresas, colaboradores, disputas, chamados e perguntas extrapola essa finalidade. (`app/ponto/services/cadastro_futuro.py:8-87`, `app/docs/BACKLOG.md:1513`, `CLAUDE.md:175-179`.)

Conto quatro bloqueios por achado:

1. Regressão de consultas nas telas. `app/escala/models.py:1244,1284`.
2. Conflito de atendimento que escapa da resposta HTTP. `app/chamados/views_cobrar.py:218-234`.
3. Possibilidade de nascimento sem batida pela edição confirmada do Plano de Folgas. `app/ponto/portas/celula.py:799-824`.
4. Ampliação do escopo para a coordenação coletiva do atendimento. `app/ponto/services/cadastro_futuro.py:42-87`.

A suíte de 21.002 testes e 60 vermelhos é a informada no x_1. Sua execução independente e a incidência dos defeitos em produção estão [nao verificado]. [nao verificado]

## 1. Classificação dos 60 vermelhos

### (a) EntregaNaoTravada — 24 erros

O contrato introduzido pelo preparo funciona assim:

- Sem colaborador previamente travado, toma `travar_entrega` das empresas em ordem.
- Com qualquer colaborador previamente travado, exige que todas as entregas necessárias já tenham sido travadas antes dele.
- Depois amplia o universo para os donos do atendimento e trava D/Ch/P.

`app/ponto/services/cadastro_futuro.py:39-87`, `app/folha/export.py:650-665`.

| Porta real | Conferência da aquisição |
|---|---|
| POST `/chamados/validar-inline/<cid>/` | Entra no atomic por item e solicita `entrega=True`. Em uma requisição independente, E precede C. `app/chamados/urls.py:36`, `app/chamados/views_cobrar.py:210-218`. |
| POST `/chamados/modal/<id>/` e `/chamados/colaborador/<id>/` | O ramo Validar do fio também solicita `entrega=True` no início do atomic. `app/chamados/urls.py:22,42`, `app/chamados/services/fio.py:869-883`. |
| POST `/chamados/validar-lote/` | Solicita E antes de C por item. `app/chamados/views_cobrar.py:250-278`, `app/chamados/services/validacao.py:1204-1217`. |
| `regenerar_celulas_vinculo` | Solicita E condicionalmente pelo alcance passado, rejulgamento ou abertura motivada da lavra. Se C já pertence ao ato, depende da entrega preparada pelo chamador. `app/ponto/portas/celula.py:298-341`. |
| Cron `gerar_celulas`, 05:50 | Prepara E/C por lote antes de regenerar o dia corrente e gerar o período. `app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:369-375`. |
| Resolver | Prepara E/C no atomic exterior e, se necessário, chama o gerador dentro dele. `app/ponto/services/veredito_celula.py:365-380,527-535`. |

**Em todo caminho? Não.** A exigência depende da composição do ato. A validação inclusive dispensa E quando já existe C em determinados caminhos de horário, como os utilizados pela API de foto e pelo comando de classe A. (`app/chamados/services/validacao.py:759-764`, `app/api/foto_recebida.py:91-96`, `app/chamados/management/commands/validar_classe_a.py:118-132`.)

#### Classificação dos três grupos do x_1

| Grupo | Classificação |
|---|---|
| 22 `EntregaNaoTravada`, empresa única | Predominantemente **fixture**. Os registros das travas sobrevivem aos vários atos executados dentro de um `TestCase`. `app/chamados/tests/_ato_da_fixture.py:1-29`, `app/chamados/services/trava_do_colaborador.py:32-84`. |
| 1 `EntregaNaoTravada`, duas empresas, cartão misto | **Fixture**, com universo legado de dois donos preparado anteriormente no teste. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:58-86,98-133,328-344`. |
| 1 `test_inv45_ancora_calibrada` | **Fixture**. Cria atendimento e posteriormente salva diretamente a âncora do vínculo na mesma transação de teste. O signal solicita regeneração e encontra C anterior. `app/chamados/tests/test_invariantes_disputa.py:165-178`, `app/escala/signals.py:120-128`. |

A distribuição dos 22 erros restantes é compatível com estas fronteiras de teste: [nao verificado]

| Testes | Evidência | [nao verificado]
|---|---|
| Inline E3, volta B e três ocorrências do lote volta D | `app/chamados/tests/test_e3_validar_inline.py:9-36`, `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:176-186`, `app/chamados/tests/test_e4c_f5_voltaD_portas.py:28-55,325-360`. |
| Âncora JZ3 | `app/chamados/tests/test_jz3_coletor_ancora.py:20-43,62-69`. |
| R4 e R5 da realocação | `app/escala/tests/test_escala_nao_descreve.py:117-121,273-335`. |
| Meses locais e dois salvamentos do vínculo | `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:249-294`. |
| Três aceites de LIMBO-FOLGAS e o POST do fio | `app/chamados/tests/test_limbo_folgas.py:5-22,47-65,106-115`. |
| Dois testes do sync de feriados | `app/colaboradores/tests/test_feriado_admin_sync.py:20-47,50-104`. |
| Aplicação de calendário e reaplicação idempotente | `app/escala/tests/test_folga_aplicar.py:12-55`. |
| C14 isolada | `app/escala/tests/test_o143_batida_sem_vinculo.py:570-595`. |
| Aprovação com âncora | `app/ponto/tests/test_porta_de_um_colab_le_o_juiz.py:39-67,117-125`. |
| Resposta no pai de disputa fechada | `app/chamados/tests/test_raiz_disputa_acervo.py:132-177`. |
| Modo aceite do vínculo | `app/colaboradores/tests/test_vincular_escala_selos.py:25-39`. |
| Resolver e reconciliação do intervalo legado | `app/ponto/tests/test_veredito_celula.py:166-199`. |

A origem individual de cada exceção destes 22, cuja pilha completa foi abreviada no x_1, permanece [nao verificado].

**Conclusão:** a exceção nos testes de inline, fio e regeneração não demonstra, por si, que o POST independente de produção esqueceu E. Uma reprodução normal de produção que alcance especificamente a mesma `EntregaNaoTravada` permanece [nao verificado]. A complexidade da nova precondição está demonstrada em `app/ponto/services/cadastro_futuro.py:49-67`.

### (b) Consultas por linha — 10 falhas de produção

A suspeita sobre `marcos_do_dia` procede. Há dois sítios de origem.

```python
_dia_apos_desligamento(self.colaborador, data)
```

O acesso existe agora tanto em `eh_dia_trabalho` quanto em `marcos_do_dia`, quando falta célula. Se a relação ainda não estiver carregada, `self.colaborador` provoca um SELECT de `colaboradores_colaborador` pelo PK. A consulta ocorre inclusive para o colaborador ativo. (`app/escala/models.py:1008,1240-1246,1280-1286`.)

O juiz de desligamento trabalha em memória quando recebe o objeto. O custo novo decorre da alimentação incompleta. (`app/colaboradores/services/desligamento.py:27-42`.)

| Grupo do x_1 | Caminho real e origem |
|---|---|
| Situacional 100/30 | GET `/colaboradores/painel-situacional/` → `turnos_abertos_de` → `_turno_aberto_puro` → `marcos_do_dia`. A carga de vínculos contém tipo e posto, mas omite o colaborador. `app/colaboradores/urls.py:81-83`, `app/ponto/turnos.py:2288,2426,2446-2450`, `app/escala/alimentacao.py:150-161`. |
| Placar situacional | Mesmo leitor plural, com custo que cresce com a casa. `app/core/tests/test_selo_placar_situacional.py:175-205`. |
| Lotes do painel | GET `/painel/` e `/painel/lote/`. A carga de vínculos do painel também omite o colaborador, inclusive dos postos acrescentados pelo teste. `app/core/urls.py:29-30`, `app/core/services/painel_op.py:90-96`, `app/core/tests/test_selo_lotes_painel.py:89-111`. |
| `MEDIDA_residuo_do_D4` | `CargaDaJanela` alimenta o fim de turno e seus marcos com vínculos sem dono carregado. `app/core/services/painel_op.py:285-301`, `app/ponto/turnos.py:2074-2091,3317-3323`. |
| Filtro que exclui encerrados | O cálculo de turno vivo acontece antes do filtro. Os excluídos também pagam a consulta. `app/core/services/painel_op.py:80,181`, `app/core/tests/test_e4_7iii_painel_e_presenca.py:294-302`. |
| Turno vivo sem D4 | O teste desliga D4 e ainda detecta crescimento. Confirma que existe custo fora de D4. `app/core/tests/test_e4_7iii_painel_e_presenca.py:305-316`. |
| D4 com 1/50/500 encerrados | Mesmo caminho de carga e leitura de marcos. `app/core/tests/test_e4_7iii_lote_d4.py:47-60`, `app/escala/servico_jornada.py:69-94`. |
| Teto do painel operacional | A mesma montagem também chama previsto por linha. `app/core/services/painel_op.py:131-133,209-213`, `app/core/tests/test_selo_performance.py:438-441`. |
| Turno noturno stored | A igualdade de consultas falha antes da verificação do conteúdo do turno. A porta real também serve GET `/ponto/turnos-abertos/`. `app/ponto/tests/test_colabs_em_turno_stored.py:46-59`, `app/ponto/views.py:380-390`, `app/ponto/urls.py:15`. |
| Teto do modal | GET `/chamados/modal/<id>/` monta cartões e consulta a aplicação da pergunta. O derivador de horário chega à escala e aos marcos. `app/chamados/views.py:904-924,962-985`, `app/chamados/services/fio.py:362-378,597`, `app/chamados/services/materializacao.py:766,948-997`, `app/escala/servico_jornada.py:43-77`. |

No modal, existe ainda o caminho por `texto_desvio` → `medir_desvio`, com leitura de escala sem colaborador carregado. (`app/chamados/services/explicador.py:190-197`, `app/chamados/services/desvio_escala.py:51-57`.)

**Certeza da causa:** o SELECT adicional pela FK é demonstrável pelo código. A participação exata dessa consulta no total excedente de cada selo, especialmente do modal, está [nao verificado].

**O usuário veria:** telas mais caras de abrir conforme aumenta o acervo. Os selos de teto conferem HTTP 200 antes da cobrança das consultas. (`app/core/tests/test_selo_performance.py:343-357`.) Latência efetiva em produção [nao verificado].

### (c) Colaborador.DoesNotExist — 1 erro de fixture

O teste instancia `EscalaColaborador` em memória com `colaborador_id=610`, sem criar o colaborador correspondente. A nova desreferência da FK procura esse objeto inexistente. (`app/ponto/tests/test_r4_celula_sem_marcos.py:45-52,113-121`, `app/escala/models.py:1284`.)

A fixture precisa fornecer um colaborador ativo. A verificação original permanece obrigatória: sem célula, em dia normal, o template responde pelos marcos.

### (d) Plantio concorrente — 3 vermelhos

| Grupo | Classificação |
|---|---|
| Duas falhas `a porta ainda não leu a irmã` | **Instrumentação desatualizada.** O preparo toma travas antes da seleção da irmã pelo plantio. `app/ponto/services/cadastro_futuro.py:64-84`, `app/chamados/services/validacao.py:763-766`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:111-140`. |
| Um `lock timeout` | **Instrumentação desatualizada.** O teste tenta alterar uma pergunta em outra conexão quando o preparo já pode ter travado essa linha. O primeiro ato aguarda o segundo enquanto este aguarda a trava. `app/chamados/tests/test_e4c_f5_validacao_plantio.py:91-99,130-140`. |

O timeout de uma porta normal em produção está [nao verificado].

A mordida que deve permanecer é a alteração concorrente entre a fotografia inicial e a aquisição efetiva da trava, seguida de recusa sem materialização indevida. Esse contrato já existe em `app/chamados/services/materializacao.py:2327-2366`.

### (e) Ordem de trava E1 — 3 vermelhos

| Teste | Classificação | [nao verificado]
|---|---|
| `test_validar_pergunta_trava_o_colaborador_antes_da_pergunta` | **Fixture.** C foi registrado antes do capturador de SQL, no mesmo `TestCase`. `app/chamados/tests/test_e1_v5_ordem_trava.py:227-262`. |
| `test_RED_validar_trava_disputa_antes_da_pergunta` | **Fixture e mudança de fronteira da captura.** O preparo já tomou parte das travas. `app/chamados/tests/test_e1_v5_ordem_trava.py:328-352`. |
| `test_MORDE_validar_sem_a_trava_do_colaborador` | **Mutante da forma anterior.** A ausência de C agora pode ser recusada antes de qualquer SELECT FOR UPDATE da pergunta. `app/chamados/tests/test_e1_v5_ordem_trava.py:265-276`, `app/chamados/services/trava_do_colaborador.py:103-123`. |

Conservar a ordem C → D → Ch → P e a mordida de ausência de trava. A captura precisa começar com as travas da fixture encerradas. (`app/chamados/tests/_ato_da_fixture.py:15-29`, `app/chamados/services/materializacao.py:2342-2350`.)

### (f) Vincular folga — 4 vermelhos

Os quatro são compatíveis com **fixture RBAC desatualizada**.

A classe usa `TransactionTestCase` e depende da permissão de edição de escalas existente no banco. A permissão é criada por migração de dados, enquanto a semeadura do grupo tolera sua ausência. (`app/colaboradores/tests/test_vincular_folga_view.py:16-38`, `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-44`, `app/colaboradores/mixins.py:390-397`.)

O POST `/colaboradores/<cid>/vincular/folga/` confere permissão antes de consultar o vínculo. Assim, um 403 explica inclusive a falha que esperava 400 por ausência de vínculo ativo. (`app/colaboradores/urls.py:17`, `app/colaboradores/views.py:220-242`.)

| Teste | Contrato a preservar | [nao verificado]
|---|---|
| `test_post_grava_calendario_e_materializa` | Grava FK e foto. `app/colaboradores/tests/test_vincular_folga_view.py:60-70`. |
| `test_vazio_volta_ao_padrao_do_template` | Recupera calendário padrão. `app/colaboradores/tests/test_vincular_folga_view.py:72-82`. |
| `test_vazio_sem_padrao_zera_foto_e_preserva_manual` | Retira a foto automática e preserva lançamento manual. `app/colaboradores/tests/test_vincular_folga_view.py:84-98`. |
| `test_sem_vinculo_ativo_recusa` | Recusa antes de escrever. `app/colaboradores/tests/test_vincular_folga_view.py:100-106`. |

O status efetivamente recebido está [nao verificado], pois foi raspado no dado. A cura provável é fornecer explicitamente a permissão na fixture, seguindo `app/colaboradores/tests/test_tem_acao.py:10-22`.

### Demais grupos do x_1

| Quantidade | Grupo | Classificação |
|---:|---|---|
| 5 | ImportError `candidatos_pos_desligamento` | **Dublê.** O módulo falso omite a função real. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:463-475`, `app/ponto/portas/celula.py:159-166`. |
| 3 | `SimpleNamespace.marcos_do_dia`, execução AST | **Dublê.** O vínculo simulado omite o método exigido pela nova grade. `app/ponto/tests/dia_batida_c1_apoio.py:35-37`, `app/escala/tests/test_dia_batida_c1.py:107-112`. |
| 2 | ImportError `UniversoMudouSobATrava` | **Dublê.** O módulo falso de `fio` fornece apenas a função de data. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:103-135`, `app/chamados/services/fio.py:2567`. |
| 2 | `SimpleNamespace.marcos_do_dia`, grade completa | **Dublê.** Mesma mudança, em outra montagem de vínculos. `app/escala/tests/test_dia_batida_c1.py:183-190`, `app/escala/utils.py:1695`. |
| 1 | `UniversoMudouSobATrava`, V7 inline | **Produção.** A recusa do conflito escapa da borda HTTP. `app/ponto/services/cadastro_futuro.py:74`, `app/chamados/views_cobrar.py:218-234`. |
| 1 | ImportError `_competencias_exportadas` | **Dublê.** O módulo falso fornece apenas `montar_dna`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269-291`, `app/ponto/management/commands/gerar_celulas.py:135`. |
| 1 | `SimpleNamespace.ativa` | **Dublê.** O EC simulado omite o campo utilizado pelo novo preparo do template. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:342`, `app/escala/services/cadastro_tipo.py:316-318`. |

O vermelho V7 merece atenção especial. O teste simula a troca do dono na aquisição da trava. O novo preparo levanta a exceção antes que a view alcance sua própria reconferência. (`app/chamados/tests/test_f5_v7_guarda_sob_trava.py:280-290`, `app/chamados/views_cobrar.py:218-224`.)

A mesma lacuna alcança o fio, o lote e as cascas de validar e corrigir resposta. Estas últimas capturam `AtoDoPlantioMudou`, enquanto a nova exceção é `UniversoMudouSobATrava`. (`app/chamados/services/fio.py:875-883`, `app/chamados/services/validacao.py:1208-1233`, `app/chamados/services/acoes_disputa.py:19-33,438-447`.)

O administrador receberia um erro de requisição em vez da recusa com motivo. O status HTTP efetivo em produção está [nao verificado].

## 2. Curas na origem

| Achado | Cura e quem mais lê |
|---|---|
| **Consultas por linha** | Alimentar o colaborador junto do vínculo na carga comum de `app/escala/alimentacao.py:150-161`. Fazer as cargas do painel, `CargaDaJanela` e a leitura singular de escala reaproveitarem esse mesmo objeto. Leitores em `app/ponto/turnos.py:2426,3317`, `app/core/services/painel_op.py:90`, `app/escala/servico_jornada.py:43-65`. |
| **Modal** | Entregar a resposta de horário e do slot junto da carga dos cartões, utilizando os insumos já disponíveis em `CargaDaVida`. `app/chamados/services/carga_pergunta_viva.py:80-101,152-159`. Confirmar o excedente restante por captura de SQL. |
| **Conflito sem tradução** | Retirar a ampliação do atendimento introduzida pela O50 e conservar o inventário e a reconferência do plantio em `app/chamados/services/materializacao.py:2327-2366`. Conservar a tradução da recusa nas bordas de `app/chamados/services/acoes_disputa.py:19-33,438-447`. |
| **Nascimento indevido** | Concentrar a decisão de nascimento pós-demissão na porta da célula. Os três escritores precisam consultar a mesma condição, sob releitura do dono e guarda da lavra. `app/ponto/portas/celula.py:349,415,820,1565,1599`. |

### Um buraco adicional no pedido literal da O50

O diff protege os dois escritores automáticos. Existe um terceiro escritor capaz de criar célula, `editar_dia`. (`app/ponto/portas/celula.py:820`.)

O caminho real é:

`POST /escala/plano-folgas/toggle/` → confirmação de retirada de folga de calendário → `alterar_folga` → `_relavrar_folgas_corrigidas` → `editar_dia`.

Com vínculo residual cobrindo a data pós-demissão, calendário marcando folga e célula ausente, a prévia pode propor `trabalha=True` e a confirmação criar a célula editada sem exigir batida própria. (`app/escala/urls.py:9`, `app/escala/views_plano_folgas.py:160-190`, `app/escala/folgas.py:781-805,407-413,439-451`, `app/ponto/portas/celula.py:799-824`.)

A reprodução executada está [nao verificado]. Pelo pedido literal de que a célula somente nasce pela batida própria, o RED precisa alcançar também essa porta. O teste atual da O50 define seu alcance como escrita automática. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:1`.)

## 3. Vermelhos que já constavam do x_4

Três testes identificáveis nominalmente: [nao verificado]

| Teste | Situação na leitura anterior | [nao verificado]
|---|---|
| `test_post_grava_calendario_e_materializa` | Grupo 1 do x_4. `app/colaboradores/tests/test_vincular_folga_view.py:60`. |
| `test_vazio_volta_ao_padrao_do_template` | Grupo 1 do x_4. `app/colaboradores/tests/test_vincular_folga_view.py:72`. |
| `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Grupo 7 do x_4. A omissão anterior do dublê mudou para ausência de `ativa`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:324,342,372-374`. |

São três reincidências documentadas na leitura anterior. A execução integral da c9 e o estado dos demais 57 naquele run estão [nao verificado].

## 4. Escopo

### A lei que decide

- **LEI-AKITA 1:** cura no sítio que é a fonte. `CLAUDE.md:11-13`.
- **LEI-AKITA 7:** um escritor canônico por estado. `CLAUDE.md:24-26`.
- **PRINCIPIO:** bloqueiam a regressão criada pela volta e o PRONTO obrigatório não cumprido. `CLAUDE.md:158-169`.
- **MENOS-E-MAIS:** caso de cadastro se resolve com trava na origem e aviso simples. `CLAUDE.md:175-179`.
- O juiz `esta_desligado` já possui autoridade declarada, inclusive para distinguir afastamento de desligamento efetivado. `app/docs/CORTES.md:580`.
- Os cortes LU-13 e LU-14 reservam tratamento do passivo e apply retroativo a ato próprio. `app/docs/CORTES.md:610-611`.
- A linha da O50 manda primeiro corrigir o gerador e depois tratar o passivo pela porta de regeneração, com autorização própria sobre o DIFF. `app/docs/BACKLOG.md:1513`.

O preparo atual usa `fecho_do_repasse`, que inclui atendimento histórico conexo, inclusive donos alcançados por referências legadas. Sua própria documentação declara que esse u

[truncado em 20000 de 34336 caracteres]

## 20/12 04:13 · sessao 4384c7f5643f · - · - · origem=Ronald (tmux)

**Censo dos produtores — achado na garantia semântica da data**

- O ponto único de atribuição existe em `app/chamados/services/fio.py:1072-1083`. O nascimento passa por `app/chamados/models.py:3424-3473,3524-3537,3674-3688`. O selo AST inclui construtores, aliases, ORM, `setattr`, `bulk_update` e `update_fields` em `app/chamados/tests/test_selo_p13_data_evento_porta_unica.py:163-198`. Execução do selo [nao verificado].
- `orfao_14h` pertence à família MARCO e não recebe automaticamente `batida_origem_id`. O escritor apenas aceita o dia solicitado nessa família, pois `dia_do_turno_da_celula` declara o tipo da data recebida. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:4405-4420`, `app/chamados/services/fio.py:2160-2173`, `app/ponto/turnos.py:3099-3103`.

| Entrada | Resultado na cópia |
|---|---|
| Detector da anomalia | T1 da entrada aberta. `app/chamados/detector_anomalias.py:29-53`, `app/escala/servico_jornada.py:495-510` |
| API e gêmeo | T1 da saída órfã e identificação da entrada aberta. `app/api/views.py:620-650,737-759`, `app/api/views_core.py:609-639,726-748` |
| PWA web | T1 após registro. `app/ponto/services/triagem_batida.py:739-756` |
| Entradas pendentes | T1 por PK. `app/chamados/services/disputa_emissao.py:276-303` |
| Fábrica de célula | Dia da célula. `app/chamados/services/fabrica_da_celula.py:165-176,294-304` |
| Cron turno aberto | `tm.data_turno`. `app/ponto/management/commands/processar_alertas_turno.py:316-385` |
| Cron avançado | Dia consultado no `TurnoMaterializado`. `app/ponto/management/commands/processar_alertas_avancados.py:57-63,134-137,192` |
| Detector de ausências | `data_ref` e repasse. `app/ponto/management/commands/detectar_ausencias.py:705-724,818,830` |
| Repasse com entrada identificada | T1. `app/chamados/services/disputa_emissao.py:1348-1382` |
| Repasse por ata | Dia declarado pelo chamado e marcos da célula. `app/chamados/services/disputa_emissao.py:1221-1233,1320-1340` |
| Repasse sem origem | Data extraída do JSON, inclusive dia civil de timestamp. `app/chamados/services/disputa_emissao.py:1393-1412`, `app/chamados/data_evento.py:6-36` |
| Declarações colab/admin | Dia da célula faltante. `app/chamados/services/declaracao_texto.py:397-404,709-710` |
| Conversa/âncora | Dia civil deliberado. `app/chamados/models.py:3443-3451`, `app/chamados/services/disputa_emissao.py:466,1547`, `app/chamados/services/acoes_disputa.py:278` |
| Par | Reutiliza perguntas existentes. `app/chamados/services/materializacao.py:139-160,1951-1972`, `app/chamados/services/validacao.py:670-688` |
| BUG-PAR-103 | Descarimba perguntas existentes, preserva resposta e data. `app/chamados/services/validacao.py:341-399`, `app/chamados/management/commands/bug_par_103.py:38-113` |
| Reatamento órfão | Data somente se o campo está vazio. `app/chamados/reconciliador.py:1253,1999,2112,2133`, `app/chamados/services/fio.py:1192-1204` |

**Porta residual.** O gerador recebe `contexto[motivo].data` e a aceita antes da consulta ao T1. Sem destino, também pode criar a pergunta. Com destino, admite divergências de um dia em turno que cruza a meia-noite. Uma data D+1 legada ou incoerente chega ao escritor de MARCO e pode permanecer D+1. `app/chamados/services/disputa_emissao.py:236-258,392-413,451-478`, `app/chamados/juizes.py:2556-2558,2584-2612`, `app/chamados/models.py:3539-3550`.

O repasse sem origem possui guardas de base e classificação que recusam a célula de folga já conhecida. Isso limita o cenário de emissão nesse ramo. `app/chamados/services/disputa_emissao.py:907-918,1393-1404`, `app/escala/servico_jornada.py:294-310`.

A ocorrência nova de `orfao_14h` após cada cura e a procedência das duas perguntas de dezembro são [nao verificado]. O dado x3 não contém IDs das perguntas, datas de criação ou origens. A trilha `pergunta_emitida` guarda informações do nascimento, mas os logs não estão disponíveis. `app/chamados/models.py:3693-3698`.

**Curas registradas**

- DIA c25, 10/12 15:54:06, ramo E das APIs. `app/docs/RELATO.md:2835,2844`.
- DIA a32, 12/12 22:00. `app/docs/RELATO.md:6055`.
- SAIDA-NOTURNA c58, 13/12 18:24. `app/docs/RELATO.md:7447`.
- DIA f21, 19/12 03:31:33. `app/docs/RELATO.md:1119`.
- MSG-0, 19/12 14:12:41. `app/docs/RELATO.md:1649`. Liga justificativa à cobrança pela porta `app/ponto/services/justificativa.py:47-185`.
- REABRIR-PERGUNTA-A-PREMISSA, pousada em outubro, julga a premissa do chamado. `app/docs/BACKLOG.md:1888`.

Nenhuma dessas evidências fecha por construção a garantia semântica do nascimento de uma pergunta MARCO quando seu dia solicitado está incorreto. `app/chamados/services/fio.py:2160-2173`.

## 20/12 04:12 · sessao a10e129c82c4 · - · - · origem=Ronald (tmux)

**Classificação: fatia de DIA-DA-BATIDA-JUIZ-UNICO.** A obra está viva, é dona da autoridade e da entrada única de turno/marcos. O corte de 19/12 exige absorver obras que consomem essa autoridade em unificação. O BACKLOG ainda registra ABSOLVIDA-PELA-FOLGA como obra, classificação anterior à quarta pergunta de entrada. `app/docs/CORTES.md:778-784,842-845,854-855`, `app/docs/BACKLOG.md:2741`.

- A semântica defeituosa sobrevive quando o emissor fornece chave civil sem episódio. `gerar_perguntas_disputa` prioriza o contexto, consulta a batida apenas se a data faltar e converte o dia escolhido em `DiaDoTurno` sem recalculá-lo. `app/chamados/services/disputa_emissao.py:392-413,451-479`. `orfao_14h` é família MARCO e não recebe automaticamente `batida_origem_id`. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:4405-4420`. O escritor aceita o marco datado como dia de célula. `app/chamados/services/fio.py:2138-2179`, `app/ponto/turnos.py:3099-3104`.
- Existe ainda juízo civil paralelo de órfão, já cadastrado na catraca da dona. `app/chamados/services/disputa_emissao.py:786-816`, `app/ponto/tests/test_contract_no_batida_date.py:172-174`.
- As duas perguntas de dezembro nasceram por qual porta: [nao verificado].
- SAIDA-NOTURNA pousou em `41e8db7be`, com D1/D2. `app/docs/RELATO.md:7447-7448`. APP-MSG0 c22 pousou 19/12 14:12 e unificou justificativas, aprovação só encerra cobrança viva ligada. `app/docs/CORTES.md:851-852`. REABRIR-NAO-DESTROI e REABRIR-PERGUNTA-A-PREMISSA pousaram. `app/docs/BACKLOG.md:1256,1888`. PERGUNTA-DUPLA não abre. `app/docs/BACKLOG.md:3449`.

**Estoque:** `migrar_data_evento_dia_do_turno.py:65-84,132-179` exige batida plantada viva para materializadas e exclui `orfao_14h` materializada pelo escopo literal do aval. Exige recorte adicional com fonte provada e aval adequado. A porta `fio.rechavear_data_evento` preserva respostas, carimbos e PK, troca chave e célula, relavra, registra trilha e recusa colisão. `app/chamados/services/fio.py:1313-1382`. Depois, a inversa existente `desfazer_carimbo_sem_lastro` consulta C6 sob trava, desfaz os três campos e reabre a disputa, preservando resposta e validação. `app/chamados/services/relavra_via.py:188-210,237-275`. A via `celula_absolveu` é explicitamente reversível pela lei do dia. `app/chamados/models.py:4700-4706`.

**Matriz RED** (execução [nao verificado]):

| Caso | Resultado exigido |
|---|---|
| 12x36 noturno | Entrada D, saída ausente em D+1, pergunta e célula D, permanece viva enquanto o marco está apagado. `LEIS.md:119,122` |
| Diurno | Pergunta permanece em D. `test_plantio_noturno_mais1.py:121-128` |
| Intermitente | Primeira marca não consumida abre, juiz decide o dia, protesto sem_ancora. `CORTES.md:728` |
| Dois vínculos | Jornada não atravessa troca. `LEIS.md:155` |
| Folga movida | Reavaliar célula soberana de D, observar exceção formal de regeneração. `LEIS.md:71,73`, `juizes.py:1641-1665` |
| Resposta dada | Preservar par resposta/instante e validação, juiz C21/C6 decide. `LEIS.md:153`, `juizes.py:1614-1629,1745-1755` |
| Entregue | Veto aos dois dias envolvidos, lista de IDs para !. `fio.py:1394-1409` |
| Colisão D/D+1 | Recusa duplicação, retratação só pelo plano com veto de mérito. `fio.py:1301-1307,1828-1855` |
| Saída verdadeira chega | Marco acende, absolvição pelo C6 com guarda da tranca. `reconciliador.py:829-861` |

Leis adicionais `app/docs/LEIS.md:59,60,61,65,96-97,124,144,146-147,160-161`. Padrão Single Writer Principle e Single Source of Truth, `app/docs/GLOSSARIO.md:11-12`. Perguntas de lei **0**, distinto do ! de escopo da migração e do estoque entregue. Caso de origem obrigatório no PRONTO, `app/docs/CORTES.md:755`.

Não executei testes nem acessei produção, não escrevi arquivos. Uma janela de leitura do agrupador ultrapassou o teto solicitado por 38 linhas. [nao verificado]

## 20/12 04:07 · sessao 352fde8ac046 · - · - · origem=Ronald (tmux)

**Travas e concorrência.** A falha de entrega nos testes de inline, fio e lote é compatível com registros de C pertencentes à montagem da fixture. As portas reais adquirem E antes de C quando iniciam uma transação independente. O registro dura até o commit (`app/ponto/services/cadastro_futuro.py:39-87`, `app/chamados/tests/_ato_da_fixture.py:1-29`, `app/chamados/views_cobrar.py:218`, `app/chamados/services/fio.py:875`, `app/chamados/services/validacao.py:1208`).

Há defeito real de tratamento de conflito. Crescimento do universo entre leitura e trava levanta `UniversoMudouSobATrava`, mas inline e fio não traduzem essa exceção na resposta. O mesmo vale para as cascas de validar e corrigir, que capturam somente `AtoDoPlantioMudou`. O ato desfaz e o usuário recebe erro de requisição. Incidência em produção [nao verificado]. (`app/ponto/services/cadastro_futuro.py:74-87`, `app/chamados/views_cobrar.py:218-234`, `app/chamados/services/fio.py:875-883`, `app/chamados/services/acoes_disputa.py:19-33,438-447`.)

Os três vermelhos do plantio decorrem da instrumentação antiga. O preparo adquire travas antes da leitura da irmã e o gancho concorrente tenta alterar uma linha já travada. Os três vermelhos de ordem E1 decorrem da fixture mantendo C registrado antes da captura SQL e da recusa antecipada do mutante que remove C. (`app/chamados/tests/test_e4c_f5_validacao_plantio.py:91-140`, `app/chamados/services/validacao.py:758-767`, `app/chamados/tests/test_e1_v5_ordem_trava.py:227-276,345-352`, `app/chamados/services/trava_do_colaborador.py:103-123`.)

**Reduzir escopo.** A validação já dispõe de inventário próprio do plantio e confirmação de irmãs sob trava. O fechamento coletivo do repasse inclui todo atendimento histórico conexo e expressamente declara que seu conjunto não é mínimo. Preservar a autoridade do plantio e concentrar O50 na decisão de geração da célula evita introduzir essa dependência em validar, corrigir e Resolver. (`app/chamados/services/materializacao.py:2315-2366`, `app/chamados/services/disputa_emissao.py:1050-1090`.)

Nenhum arquivo foi alterado. Uma leitura E1 ultrapassou a dieta, com 153 linhas.

## 20/12 04:06 · sessao 5e38e46ead61 · - · - · origem=Ronald (tmux)

### b) Custo em consultas — 10 vermelhos de produção

A regressão demonstrável é a leitura tardia de `EscalaColaborador.colaborador`, FK declarada em `app/escala/models.py:1008`. Tanto `eh_dia_trabalho` quanto `marcos_do_dia` passaram a dereferenciar essa relação quando falta célula (`app/escala/models.py:1244,1284`). Isso emite um SELECT de `colaboradores_colaborador` pelo PK para cada instância cujo dono não esteja carregado. O juiz `esta_desligado` trabalha em memória quando recebe o objeto (`app/colaboradores/services/desligamento.py:27-42`).

| Vermelhos | Caminho real e causa |
|---|---|
| Situacional 100/30 e placar página 1 | `/colaboradores/painel-situacional/` e `/linhas/` → `montar_situacional` → `turnos_abertos_de` → `_turno_aberto_puro` → `marcos_do_dia`. A carga plural traz tipo e posto, mas omite colaborador. `app/colaboradores/urls.py:81-83`, `app/colaboradores/services/situacional.py:155`, `app/ponto/turnos.py:2288,2426,2446-2450`, `app/escala/alimentacao.py:150-161`. |
| Painel operacional, lotes, três A2 e D4 1/50/500 | `/painel/` e `/painel/lote/` → `montar_painel_operacional`. Além do turno plural antes do filtro, há outra carga de EC sem colaborador para previsto da linha. D4 utiliza `CargaDaJanela`, que também carrega ECs sem dono, e consulta o fim do turno via `marcos_do_dia`. `app/core/urls.py:29-30`, `app/core/services/painel_op.py:80,90-96,131-133,181,209-213,285-301`, `app/ponto/turnos.py:2074-2091,3317-3323`, `app/escala/servico_jornada.py:69-94`. |
| Turno stored | O selo mede exclusivamente a igualdade do número de consultas de um e dois colaboradores e falha antes de verificar o conteúdo dos turnos. É a mesma porta plural, também chamada pelo GET `/ponto/turnos-abertos/`. `app/ponto/tests/test_colabs_em_turno_stored.py:46-59`, `app/ponto/views.py:380-390`, `app/ponto/urls.py:15`. |
| Modal | GET `/chamados/modal/<id>/` → `modal_fio_colaborador` → `montar_chamados_fio` → `estado_aplicacao_no_fio` → `estado_aplicacao_pergunta` → `_estado_pelo_derivador` → `_ts_tipo_do_plantio` → `_ajustar_saida_overnight` → `escala_vigente` → `marcos_turno` → `EC.marcos_do_dia`. Recarregar o vínculo por pergunta deixa a nova FK sujeita à consulta por item. `app/chamados/urls.py:42`, `app/chamados/views.py:904-924,962-985`, `app/chamados/services/fio.py:362-378,597`, `app/chamados/services/materializacao.py:766,948-997`, `app/chamados/juizes.py:329-333`, `app/escala/servico_jornada.py:43-77`. A parcela exata do excedente atribuída a essa consulta está [nao verificado]. |

O teste situacional cria vínculos e batidas via `bulk_create`, sem células explicitamente criadas, e exige custo constante (`app/colaboradores/tests/test_situacional_pergunta_em_lote.py:55-77,94-103`). O teste sem D4 prova que o custo também está fora desse leitor (`app/core/tests/test_e4_7iii_painel_e_presenca.py:305-316`). Os selos de teto confirmam HTTP 200 antes de cobrar o número de consultas, portanto o efeito demonstrado é encarecimento do GET. Latência em produção [nao verificado]. (`app/core/tests/test_selo_performance.py:343-357,407-410,438-441`.)

**Cura na origem.** Alimentar os juízes de dia com o dono já carregado no mesmo ato de leitura. A carga comum `escalas_do_periodo_por_colab` (`app/escala/alimentacao.py:150-161`) deve fornecer os insumos de desligamento em lote, assim como as cargas de vínculos do painel e de `CargaDaJanela`. No caminho singular, `escala_vigente` pode reutilizar o colaborador recebido. No modal, a vida e os slots devem chegar carregados junto dos cartões, aproveitando a autoridade existente `CargaDaVida`, que já carrega janela, vínculos e slots (`app/chamados/services/carga_pergunta_viva.py:80-101,152-159`).

Outros leitores de `turnos_abertos_de` incluem dashboard, supervisor, TV e lavrador do placar (`app/core/views.py:122,366,770`, `app/core/management/commands/lavrar_placar_situacional.py:56`).

### c) `Colaborador.DoesNotExist` — fixture

O teste instancia `EscalaColaborador(colaborador_id=610)` sem salvar nem fornecer o colaborador real, atribuindo somente o template. Antes da obra, o contrato alimentado permitia isso. A nova leitura da FK no caso sem célula provoca a exceção. (`app/ponto/tests/test_r4_celula_sem_marcos.py:45-52,113-121`, `app/escala/models.py:1284`.)

A fixture deve fornecer um colaborador ativo real em memória, mantendo a verificação do fallback do template para dia anterior ao desligamento. O FK inexistente em produção está [nao verificado].

### Cinco `SimpleNamespace.marcos_do_dia` — dublês

Os três testes do AST e os dois da grade completa utilizam vínculos intermitentes simulados que omitem `marcos_do_dia`. A obra acrescentou a chamada exigindo exatamente esse método (`app/escala/tests/test_dia_batida_c1.py:107-112,185-190`, `app/ponto/tests/dia_batida_c1_apoio.py:35-37`, `app/escala/utils.py:1695`). Fornecer o método real equivalente no dublê, inclusive `celulas=`, preservando as verificações de âncora, reservas e sobras.

### RED adicionais

- Colaborador ativo e desligado, dia com e sem célula, com e sem DNA, exigindo zero consultas no julgamento depois da carga (`app/escala/models.py:1234-1286`).
- Contar especificamente SELECT de `colaboradores_colaborador` ao variar 1/50/500 linhas, conservando os selos existentes, inclusive D4 desativado (`app/core/tests/test_e4_7iii_lote_d4.py:47-60`, `app/core/tests/test_e4_7iii_painel_e_presenca.py:305-316`).
- Variar quantidade de perguntas de hora no modal em dias sem célula e verificar o custo da montagem junto da resposta correta de cada slot (`app/chamados/services/materializacao.py:948-997`).

## 20/12 04:05 · sessao c68a71ed0b80 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code comprovar REDs, mutantes e suite | onde: app/chamados/services/validacao.py:864

### Entrega

Diff disponível na cópia de trabalho, restrito aos cinco arquivos solicitados.

- **D1:** despacho compartilhado da declaração, com a permissão conferida antes da execução pelo fio. `acoes_disputa.py:13`, `fio.py:824-836`, `views.py:511-513`.
- **D2:** aviso centralizado, condicionado à materialização ou ao fechamento da disputa. `acoes_disputa.py:164-180,212`, `fio.py:959-960`.
- **D3:** falha da trilha provoca rollback do ato e devolve a mensagem solicitada. `validacao.py:864-895`.
- **D4:** autoria, IP e conteúdo preservados segundo `core/auditoria.py:18-23` e `core/observ.py:35-41`. A validação comum conserva seu registro em `validacao.py:907-911`. Na trilha implausível, a contagem de erros corresponde ao ato dentro do atomic.
- **D5:** a decisão de desfazer decorre do retorno `None` do escritor. `validacao.py:882-884`, `core/observ.py:153-161`.
- **D6:** leitura composta preservada em `validacao.py:775-786`.

`py_compile` dos cinco arquivos retornou rc 0. `git diff --check` retornou rc 0. Os seis mutantes passaram em `git apply --check --recount --unidiff-zero`.

Suite, REDs e morte dos mutantes em execução [nao verificado]. [nao verificado]

### REDs previstos na base

| Teste | Motivo do RED | [nao verificado]
|---|---|
| T1 — declaração no modal | A ação cai em “Nada a fazer.” e a pergunta permanece sem resposta. Base `fio.py:824-825,1025`. Teste `test_implausivel_exige_motivo.py:257`. | [nao verificado]
| T2 — permissão | O usuário DP entra no modal por ser staff. O POST recebe “Nada a fazer.” em vez da recusa de permissão. Base `views.py:38-41,904-908`, `utils.py:58-71`, `fio.py:824-825`. Teste `test_implausivel_exige_motivo.py:266`. | [nao verificado]
| T3 — regularização | Os pushes são chamados mesmo com zero materializações. Base `fio.py:959-976`, `acoes_disputa.py:187-200`. Testes `test_implausivel_exige_motivo.py:347,350`. | [nao verificado]
| T4 — motivo irregistrável | A trilha falha depois do atomic, deixando o aceite gravado. Base `validacao.py:866-896`, `core/auditoria.py:16-28`. Testes `test_implausivel_exige_motivo.py:359,377`. |
| T5 — relógio | Todos os casos pertencem à classe congelada em `test_implausivel_exige_motivo.py:27`. |

O controle positivo de T3 utiliza uma pergunta validada e ainda pendente de materialização, passando pela regularização real. `test_implausivel_exige_motivo.py:326-345`.

### Mutantes

**M6 — retirar o despacho da declaração do fio.** Morto esperado por T1, linha 257.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -825 +825 @@
-                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta', 'aplicar_declaracao_texto'):
+                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta'):
@@ -834,3 +833,0 @@
-        if acao == 'aplicar_declaracao_texto':
-            from chamados.services.acoes_disputa import acao_aplicar_declaracao_texto
-            return acao_aplicar_declaracao_texto(request, ch, _resp_parcial)
```

**M7 — emitir aviso incondicionalmente.** Morto esperado por T3, linhas 347 e 350.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -165,2 +164,0 @@
-    if not (resultado['materializadas'] > 0 or resultado['disputa_fechada']):
-        return
```

**M8 — devolver recusa sem desfazer o ato.** Morto esperado pela comparação de `_foto` em T4, linha 354.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -884 +883,0 @@
-                transaction.set_rollback(True)
```

**M9 — restaurar a trilha posterior ao atomic por `registrar_log`.** Morto esperado pela recusa exigida em T4, linhas 368-369 e 384-385.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -757 +756,0 @@
-    trilha_nao_gravada = False
@@ -864,21 +862,0 @@
-        if imp and devolvida is False and not entregue_depois_do_ato:
-            # O motivo integra o aceite: a trilha e o carimbo devem ficar juntos.
-            from core.observ import evento_kw, ip_da_requisicao
-            req = request or _req_para_trilha(autor)
-            usuario = getattr(req, 'user', None)
-            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
-                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
-                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
-                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
-            trilha = evento_kw(
-                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
-                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
-                ip=ip_da_requisicao(req),
-                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                             'delta_min': imp['delta_min']},
-                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
-            )
-            if trilha is None:
-                trilha_nao_gravada = True
-                transaction.set_rollback(True)
@@ -891,5 +868,0 @@
-    if trilha_nao_gravada:
-        perg.refresh_from_db()
-        return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                'erros': [], 'implausivel': imp}
@@ -907 +880 @@
-    if not devolvida and not imp:
+    if not devolvida:
@@ -909,0 +883,11 @@
+        valores = {}
+        if imp:
+            descricao += ('; hora implausivel confirmada: respondida=%s, prevista=%s, '
+                          'diferenca=%d min, motivo=%s' % (
+                              imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+            valores = {
+                'valor_antes': {'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
+                                'delta_min': imp['delta_min']},
+                'valor_depois': {'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
+                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+            }
@@ -911 +895 @@
-                      'PerguntaDisputa', perg.pk, descricao)
+                      'PerguntaDisputa', perg.pk, descricao, **valores)
```

**M10 — dispensar a permissão na declaração.** Morto esperado por T2, linha 266.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -832 +832 @@
-        if not pode_agir_chamado(request.user, ch):
+        if acao != 'aplicar_declaracao_texto' and not pode_agir_chamado(request.user, ch):
```

**M11 — suprimir sempre o aviso.** Morto esperado pelos controles positivos de T3, linhas 342-345.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -165,2 +165 @@
-    if not (resultado['materializadas'] > 0 or resultado['disputa_fechada']):
-        return
+    return
```

LEI-AKITA: origem=app/chamados/services/validacao.py:705, testemunha=app/core/observ.py:94, RED=T1–T4, quem-mais-le=acoes_disputa.py:19/declaracao_texto.py:747/validacao.py:lote/ponto/services/veredito_celula.py:310, juizes novos=0, padrao=escritor unico.

## 20/12 04:05 · sessao decc3591591a · - · - · origem=Ronald (tmux)

### Os quatro vermelhos de vincular folga

Classificação provável: **fixture RBAC desatualizada**. A classe usa `TransactionTestCase`, cria o setor e associa o usuário ao grupo, dependendo das permissões previamente existentes (`app/colaboradores/tests/test_vincular_folga_view.py:16-38`). O catálogo `rbac_editar_escalas` nasce numa migração de dados (`app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-9,30-44`). A semeadura do grupo tolera permissões ausentes (`app/colaboradores/mixins.py:390-397`).

O `POST /colaboradores/<cid>/vincular/folga/` exige essa permissão antes de consultar o vínculo ou preparar regeneração (`app/colaboradores/urls.py:17`, `app/colaboradores/views.py:220-248`). Uma resposta 403 explica os quatro resultados, inclusive a recusa esperada de 400 quando inexiste vínculo. O status efetivamente obtido foi raspado e está [nao verificado].

Cura na fixture: garantir explicitamente a permissão do grupo, seguindo `app/colaboradores/tests/test_tem_acao.py:10-22`. Preservar as quatro verificações de `app/colaboradores/tests/test_vincular_folga_view.py:60-106`.

### Outros dublês

| Quantidade | Grupo | Evidência |
|---:|---|---|
| 5 | Importação de `candidatos_pos_desligamento` | O módulo falso omite a função presente em produção. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:463-475`, `app/ponto/tests/test_cadastro_futuro_c3.py:296-313`, `app/ponto/tests/test_cadastro_futuro_c4.py:24-29`, `app/ponto/tests/test_cadastro_futuro_c5b.py:250-282`, `app/ponto/portas/celula.py:159-166`. |
| 2 | Importação de `UniversoMudouSobATrava` | O módulo falso de `fio` fornece apenas `data_do_fato_de`. A classe real existe. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:103-135`, `app/chamados/services/fio.py:2567`. |
| 1 | Importação de `_competencias_exportadas` | O módulo falso fornece somente `montar_dna`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269-291`, `app/ponto/management/commands/gerar_celulas.py:135`. |
| 1 | `SimpleNamespace.ativa` | O vínculo falso omite `ativa`, campo real requerido na consulta. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:342`, `app/escala/models.py:1013`, `app/escala/services/cadastro_tipo.py:316-318,340-346`. |

### Reincidência documentada no x4

Três testes identificáveis pelos nomes fornecidos no anexo: [nao verificado]

- `test_post_grava_calendario_e_materializa` (`app/colaboradores/tests/test_vincular_folga_view.py:60`).
- `test_vazio_volta_ao_padrao_do_template` (`app/colaboradores/tests/test_vincular_folga_view.py:72`).
- `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:324`).

Os dois primeiros aparecem no grupo 1 do x4. O terceiro aparece no grupo 7, então por outro atributo ausente no dublê. A execução real integral anterior permanece [nao verificado], conforme o próprio x4.

## 20/12 03:58 · sessao 4a6d7cd025f4 · COMPETENCIA-PAGA-UM-JUIZ · censo · origem=Code

RESUMO: achado | proximo: fechar a matriz de consumidores do K10 e a ordem de travas antes do construtor | onde: app/folha/services/competencia_paga.py:37

# COMPETENCIA-PAGA-UM-JUIZ — censo da migração sobre a k4

A k4 já contém o cadastro, os escritores da marca e o juiz individual e em lote. A migração dos consumidores continua pendente. O marco `paga` ainda consulta Holerite, a guarda de célula ainda compõe K6 com Holerite e a cobrança ainda consulta a exportação. `app/folha/services/competencia_paga.py:23–69,101–144` · `app/ponto/services/fechamento.py:1913` · `app/folha/export.py:730–738` · `app/chamados/services/cobranca_folha.py:68`

Dois achados da árvore atual alteram o mapa da f23:

- A eleição da vigência já aceita o acervo completo, eliminando a segunda consulta que causava o contraexemplo da k3. `app/folha/models.py:244–266` · `app/folha/services/competencia_paga.py:55–64`
- Os dois invalidadores do fechamento já excluem competências guardadas. A correção pedida pela f23 para a invalidação já tem expressão na porta escritora. `app/ponto/services/fechamento.py:2025–2031,2072–2081`

Certificação executada da k4, identidade criptográfica da cópia e situação efetiva em produção **[nao verificado]**.

## 1. Perguntas de lei

**Zero perguntas de lei para a migração dos consumidores.**

As autoridades escritas respondem:

| Pergunta | Autoridade |
|---|---|
| A competência já foi paga? | K10, TXT vigente ou marca externa ativa por empresa, mês e ano. `app/folha/services/competencia_paga.py:37–69` |
| Existe TXT vigente nosso? | K6, com exclusão do último TXT revogado. `app/folha/export.py:668–706` |
| A célula está protegida pela lavra? | K9, incorporando pagamento e conservando a proteção individual do holerite. `app/docs/CORTES.md:482` · `app/docs/BACKLOG.md:2546` |
| O gravado está protegido contra recálculo genérico? | Guarda monetária específica. A L-113 prevalece fora dela. `app/docs/LEIS.md:161` |
| A ressuscitada em competência paga vai para quem? | Lista textual ao DP. Em aberta, o admin. `app/docs/CORTES.md:653` |
| O BUG-PAR ganha uma condição adicional de pagamento externo? | O corte conserva sua condição de entrega pelo K6 e a F6. `app/docs/CORTES.md:627,636–637` |

**Decisão de escopo proposta sobre a guarda.** O BACKLOG antigo manda retirar a seleção manual da 09. A lei monetária posterior preserva expressamente a `GUARDA_COMPETENCIA`, e a decisão de invalidação fornecida no x_2 também a preserva. Portanto, a migração retira da guarda o papel de responder pagamento. A proteção monetária da 09 continua governada pela declaração existente. Uma autoridade cadastral alternativa para selecionar competências monetariamente guardadas está **[nao verificado]**. `app/docs/BACKLOG.md:2546` · `app/docs/LEIS.md:161` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:39–53`

## 2. Matriz fundamental

Usarei estas situações para indicar o efeito em cada consumidor.

| Caso | K10 | K6 | K9, sem holerite | Guarda monetária atual |
|---|---:|---:|---:|---:|
| A — até 08/2026, marca externa ativa, sem TXT | Sim | Não | Sim após migração | Não |
| B — 09/2026, TXT vigente | Sim | Sim | Sim | Sim |
| C — 10/2026, emp2/3/4 marcadas, sem TXT | Sim | Não | Sim após migração | Não |
| D — aberta, sem TXT e sem marca | Não | Não | Não | Não |
| E — somente holerite publicado da pessoa | Não | Não | Sim | Não | [nao verificado]
| F — último TXT revogado, sem marca | Não | Não | Não | Não |

`app/folha/services/competencia_paga.py:37–69` · `app/folha/export.py:700–738` · `app/ponto/services/fechamento.py:39–53,1932–1944` · `app/docs/CORTES.md:636`

O caso C continua recalculável pela L-113. O número produzido pelo sistema para comparar com a folha externa é o DIFF antes/depois do recálculo. O valor efetivamente pago fora do sistema está **[nao verificado]**. `app/docs/PROMPTS.md:2967`

## 3. Censo dos leitores

### 3.1. Consumidores que migram para K10

Nos consumidores abaixo, **A e C passam a ser reconhecidos como pagos**, B já era alcançado pelo TXT e D continua aberto, salvo as particularidades expressamente indicadas.

| Sítio | Pergunta real | Efeito da migração |
|---|---|---|
| `app/ponto/services/fechamento.py:1892–1929` | A empresa já pagou a competência? | `marcos['paga']` passa ao K10. B ganha `paga=True` mesmo sem holerite. E perde o falso marco de pagamento. A e C ganham `paga=True`. O marco `exportada` conserva K6. |
| `app/folha/management/commands/pre_fechamento.py:70–76` | Qual o marco anterior? | Mostra a nova classificação de pagamento. Rever o contador de violações, pois pagamento externo pode existir sem os marcos internos anteriores. `app/ponto/services/fechamento.py:1916–1917` |
| `app/ponto/management/commands/materializar_turnos.py:27–47` | O backfill alcança competência já paga? | A e C passam a recusar o lote. B continua recusada. D passa. E, isoladamente, deixa de recusar pelo marco de pagamento. |
| `app/chamados/services/cobranca_folha.py:39–72` | Este chamado ainda muda uma folha a pagar? | Chamados de A e C saem da cobrança. B permanece excluída. D permanece elegível, sujeitos aos demais filtros. |
| `app/chamados/views_cobrar.py:84–142` | Quem entra na prévia e no envio em massa? | Os dois leem a mesma seleção acima. O contador `fora_da_folha_exportada` precisa representar honestamente também pagamento externo. |
| `app/chamados/services/tarefa_do_dia.py:608–624,641–669` | A pergunta ainda deve compor a tarefa de competência aberta? | A e C passam a sair do recorte interno das ressuscitadas. Destino é a lista ao DP conforme o corte. `app/docs/CORTES.md:653` |
| `app/chamados/services/vigia_fio.py:811–860` | Qual é o dono do problema pela competência do fato? | O balde que hoje reconhece apenas entrega deve reconhecer pagamento externo. |
| `app/chamados/models.py:401–438` | Há pergunta viva de competência aberta que impede encerrar o chamado? | A e C deixam de participar desse veto específico. Pode liberar encerramento ou reaponte antes recusado, respeitados os demais gates. |
| `app/chamados/services/fio.py:1028–1070` | Costurar no destino terminal mataria uma pergunta ainda devida internamente? | A e C deixam de ser julgadas como abertas nesse gate. Pode liberar costura antes recusada. |
| `app/chamados/services/fio.py:1645–1655,1710–1736,1813–1822` | O ato cercado toca competência paga? | A e C passam a vetar a escrita cercada. Mantém a resposta indecidível para dia desconhecido. |
| `app/chamados/services/fio.py:1397–1415` | Rechavear a pergunta alcança passado pago? | Veta A e C tanto pelo dia antigo quanto pelo novo. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:193–286,505,532` | O estoque de perguntas pode ser alterado? | A e C passam ao recorte retido. A classificação e o apply devem usar a mesma autoridade. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:316–334,517–546` | Todo o grupo pode ser migrado? | Um membro em A ou C passa a vetar o grupo. |
| `app/chamados/management/commands/dedup_perguntas_fato.py:103–135` | O grupo do acervo está autorizado a mudar? | Herda o veto do fio. A e C podem passar de aplicáveis a retidos. |
| `app/chamados/reconciliador.py:915–951` | A pergunta deve receber o caminho interno de recuperação de fio aberto? | A e C saem desse alcance. Mantém os tratamentos próprios de tranca e ausência de dia. |
| `app/chamados/services/fabrica_da_celula.py:225–238` | Limbo com motivo vai a pergunta interna ou Pauta DP? | A e C passam ao destino DP. A fábrica e seu vigia precisam ler a mesma composição. |
| `app/chamados/services/disputa_emissao.py:1224–1234,2102–2165` | É legítimo emitir ou reabrir cobrança deste fato? | A e C passam a impedir os caminhos destinados a competência aberta. O ramo específico E4B `pela_guarda=True` conserva a guarda monetária. |
| `app/ponto/services/he_pendente_lavrado.py:330–344` | Até qual competência anterior manter o retrato operacional de HE? | A e C, quando anteriores, saem do retrato que acompanha competência aberta. |
| `app/ponto/services/gestao_he.py:475–519` | Quais competências devem aparecer na central de HE pendente? | A e C saem da fila operacional paga, observada a condição própria da atual. |
| `app/ponto/services/ponta_pequena.py:43–59` · `app/ponto/portas/he.py:386–398` | Pode haver recusa automática da HE deste mês? | A e C passam a impedir a recusa automática. A decisão humana mantém sua autoridade. |
| `app/ponto/services/esmeril_espelho.py:38–80` | Até onde retrocede a lista de pendências abertas? | A e C passam a constituir borda da busca. Preserva-se a inclusão expressa da competência atual quando solicitada. |
| `app/escala/services/cadastro_realidade.py:612–666` | Folgas sem decisão ou retidas pertencem à lista operacional aberta? | A e C mudam de alcance. |
| `app/escala/services/previsto_cego.py:119–140` | Quais janelas ainda comportam cobrança de previsto sem vínculo? | Exclui A e C; conserva a condição própria de tranca. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:77–99` | Pode plantar dias adicionais automaticamente? | A e C passam a recusar os dias pagos. |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:83–101` | O beco de folga cabe ao DP ou à lista operacional? | A e C passam ao destino DP. A descrição da fonte deve distinguir marca e TXT. |

### 3.2. K9 — pagamento mais proteção individual

A mudança deve ocorrer na composição central de K9, alcançando a enumeração das competências candidatas. Uma tripla cuja única fonte é a marca externa atualmente sequer entra na enumeração de `_competencias_exportadas`. Trocar apenas o booleano deixa esse furo. `app/folha/export.py:709–738` · `app/ponto/management/commands/gerar_celulas.py:161–188`

| Consumidor | Efeito em A e C |
|---|---|
| `app/ponto/management/commands/gerar_celulas.py:135–214` | Enumera a marca, aplica K9 e informa a origem da lavra. |
| `app/ponto/portas/celula.py:251–257,706–730,1035–1058,1349–1354` | Regeneração, edição, permuta e reversão passam a reconhecer pagamento externo. Sem motivo de abertura da lavra, a escrita fica barrada. |
| `app/ponto/portas/celula.py:453–480,771` | A mensagem e a trilha passam a identificar a autoridade que barrou a célula. |
| `app/ponto/services/cartorio.py:1296–1310,1476,1620,2496` | Passa a reconhecer o veto de lavra por marca externa, inclusive na decisão de publicar precedência. |
| `app/escala/folgas.py:318–353` | Lançamento de folga passa a perceber a lavra por pagamento externo. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:60–84` | Novo recorte protegido nos atos retroativos. |
| `app/escala/services/vigencia_impossivel.py:26–53` | Os vínculos em competência lavrada passam a incluir os protegidos pela marca. |
| `app/ponto/management/commands/tripwire_celulas.py:320–321` | O balde de janelas lavradas ganha as marcas externas. |
| `app/ponto/management/commands/aplicar_col900.py:59–64` | A seleção avulsa respeita o mesmo K9. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:137–156,375–426,897–955,1409–1528,1558–1579` | Atualiza os pisos e diagnósticos dependentes das janelas lavradas. |

B conserva a proteção e D continua editável pelas regras ordinárias. E conserva a proteção exclusiva do titular do holerite. A abertura motivada da lavra continua possível pela porta. `app/docs/CORTES.md:482` · `app/ponto/portas/celula.py:239–257`

### 3.3. Consumidores com duas perguntas

Nestes sítios, uma substituição global de K6 por K10 produziria alteração indevida de comportamento.

| Sítio | Decisão |
|---|---|
| `app/ponto/services/fechamento.py:747–761,1389–1417` | O pagamento serve à classificação e à comunicação ao DP. A existência de exportação governa os ramos atuais de persistência e trilha de exportada. Chamar A ou C de exportada nesse trecho alteraria o caminho de `save()`/`update()`. |
| `app/ponto/services/autorizacao_he_periodo.py:113–118,286–302` | Pago define a necessidade de comunicação ao DP. Exportada identifica o TXT efetivo. A autorização humana e o recálculo continuam permitidos pela regra do ato. |
| `app/ponto/views.py:770–784` · `app/templates/ponto/gestao_he_periodo_previa.html:31` | O rótulo da decisão de HE precisa dizer qual fato ocorreu. Marca externa não autoriza a frase de que houve exportação. |
| `app/chamados/services/passivo_validado.py:133–144,431–455,498–507,522–573` | A classificação do passado pago deve reconhecer a marca. O caminho REGEN de exportada e sua comparação do gravado continuam dependentes da proteção monetária e da entrega efetiva. Para C, a saída é recálculo e DIFF ao DP. `app/docs/PROMPTS.md:2967` |
| `app/chamados/management/commands/materializar_passivo_validado.py:269–287` | O relatório segue a mesma distinção. A geração de parcial de TXT exige universo de exportação efetiva. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:249–275,387–440,506–518,554–586` | A lista diagnóstica de pagamento deve reconhecer o cadastro. O apply já tem contrato específico pela guarda monetária. |
| `app/chamados/services/foto_e4b.py:155–177,240–256` | A foto de feitos pode carregar o fato pagamento. A cerca com guarda explícita conserva a política própria do apply. |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:99–141` | K6 fornece a condição da comparação de pago com devido na exportada. Para pagamento externo, precisa usar a saída por DIFF já cortada, sem fabricar o valor pago. |
| `app/ponto/services/cartorio.py:1409–1414,1490,1660` · `app/chamados/services/disputa_emissao.py:1224–1234` | Os vetos que conservam a ata e suprimem cobranças do passado precisam manter a política coerente entre cartório e emissão. A conservação monetária permanece pela guarda. |

### 3.4. Leitores que ficam no K6

A pergunta destes sítios depende da existência, identidade, conteúdo ou condição específica da entrega.

| Sítio | Pergunta real |
|---|---|
| `app/folha/services/competencia_paga.py:55–69` | A metade TXT do próprio K10. |
| `app/folha/views.py:381–390` | Existe arquivo entregue para exibir a informação de exportação? |
| `app/folha/export.py:743–783` | Qual TXT deve ser comparado ao gravado? |
| `app/folha/export.py:1119–1142` | Quais matrículas efetivamente constam do TXT, para a política de retenção de HE? |
| `app/folha/services/vigia_txt.py:207–259` | O arquivo vigente bate, diverge ou está incomparável? |
| `app/folha/views.py:487–489,555–572,592–596,887–892` | Recentes, histórico, consulta e download de arquivo existente. |
| `app/folha/models.py:174–226,244–266` | Invalidação, existência histórica e eleição da versão vigente. |
| `app/folha/haiku_export.py:65–75,91–100,156–160` | Identidade, comparação e conteúdo dos arquivos. |
| `app/folha/management/commands/regerar_txt_dominio.py:70–129` | Arquivo anterior, comparação, registro da versão nova e invalidação da antiga. |
| `app/folha/services/ranking_he.py:77–90` | O carimbo do número vem de uma entrega efetiva? |
| `app/folha/porta_export.py:403–407,441–485` | A comparação de DiaPago possui competência efetivamente entregue? |
| `app/escala/folgas.py:720–749,834–860` | Qual TXT fundamenta a prévia e a comunicação ao DP? O ramo sem TXT já trabalha com antes/depois. |
| `app/ponto/services/fechamento.py:1645–1663,1754–1763` | Caminho específico de gravação e trilha ligado à exportação. |
| `app/ponto/management/commands/lavrar_dias_pagos.py:86–106` | A empresa possui entrega para o retrato de exportada? |
| `app/ponto/management/commands/lavrar_status_competencia.py:35–60` | Informação de entrega no relatório. O ato já ocorre em qualquer competência. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:122–170` | Comparação de arquivo, hash e proteção efetiva. |
| `app/chamados/services/materializacao.py:856–928` · `app/chamados/services/validacao.py:220–229,371,434` · `app/chamados/management/commands/bug_par_103.py:42–122` | Guarda expressa do BUG-PAR, pelo dia do fato. `app/docs/CORTES.md:627,637` |
| `app/chamados/models.py:5424–5458` | Veto de estoque por entrega, com conferência da trava da Empresa. O corte específico cita entrega e compartilha o derivador do BUG-PAR. |
| `app/ponto/services/par_relampago_na_lista.py:191–202,247,323–339` · `app/ponto/management/commands/lavrar_estoque_par_relampago.py:62–96` | Entrega efetiva na política específica da revisão/restauração do par. |
| `app/ponto/services/veredito_celula.py:249–267` | Entrega na porta de resolver horário. O contrato FURO4 de Resolver também nomeia K6. `app/docs/BACKLOG.md:2183` |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30–63` | O selo pode atualizar o retrato de HE antes da entrega? Faz a consulta sob trava da Empresa. |

### 3.5. Guarda monetária — autoridade própria

A migração precisa conservar a proteção da 09 e a possibilidade de cálculo da 10 externa. A resposta K10 não permite deduzir, isoladamente, que o gravado deva permanecer congelado. `app/docs/LEIS.md:161` · `app/docs/PROMPTS.md:2967`

| Leitor | Pergunta |
|---|---|
| `app/ponto/services/fechamento.py:39–67,572,773–795,1106–1130,1585–1614` | Seleção monetária, recusa de escrita, devolução do gravado e trilha. |
| `app/ponto/services/fechamento.py:1932–1944,1996–2013` | Quais empresas e dias estão dentro da guarda efetiva? |
| `app/ponto/services/fechamento.py:2022–2031,2072–2081` | Pode invalidar o carimbo da projeção? |
| `app/ponto/services/fechamento.py:1740–1741` | A restauração alcança a linha da guarda? |
| `app/ponto/services/fechamento.py:2301–2318` | Pode lavrar efeito mensal no ato E4B? A guarda dessa porta deve ser conciliada com o contrato específico do apply. |
| `app/ponto/portas/he.py:151–167` | Precisa tomar a trava da Empresa antes do colaborador para possível recálculo protegido? |
| `app/ponto/services/dia_pago.py:481–493` | Pode regravar o retrato de exportada? |
| `app/folha/export.py:392,829,909,1190–1194` | Qual composição histórica do feriado vale para o TXT guardado? |
| `app/ponto/management/commands/recalcular_fechamento.py:99–108,135–138` | Relatório de proteção monetária e condição de saída. |
| `app/ponto/management/commands/aplicar_09_corte_b.py:184–192,214,244,288` · `app/ponto/management/commands/celula_veredito_velho.py:60–68` · `app/ponto/management/commands/diff_reclassificar_partido.py:69–80,236–250` · `app/ponto/management/commands/diff_calculador.py:100` | Seleção do regime de ensaio e apply protegido. |
| `app/chamados/services/vigia_fio.py:577–581` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:395–402` | Recorte monetariamente guardado dos instrumentos E4B. |

O recálculo genérico de A e C permanece liberado. O de B permanece protegido. A certificação precisa cobrir todas as escritas, inclusive carimbos. `app/ponto/services/fechamento.py:789–795,1106–1130,2025–2031,2072–2081`

### 3.6. Outras perguntas que ficam

| Leitor | Pergunta própria |
|---|---|
| `app/ponto/janelas.py:87–104` | F6. Mensal aprovado/exportado que exige reabertura antes de ajuste. |
| `app/ponto/registro_batida.py:204–209` · `app/ponto/services/flip_batida.py:43` · `app/chamados/services/materializacao.py:928` · `app/escala/management/commands/lavrar_foto_folgas.py:92–95` | Consumidores da F6. |
| `app/ponto/services/fechamento.py:1847–1854,1908–1912` · `app/chamados/juizes.py:1088,1136,2243–2261` | Tranca e aprovação são fatos distintos do pagamento. |
| `app/folha/services/rescisao.py:71–79` | Último fechamento com saldo gravado e aprovado/exportado. |
| `app/templates/ponto/_fech_linha.html:57` · `app/templates/ponto/partials/painel_fechamento.html:10–11,80–107` | Estado do ato de aprovação e botões correspondentes. |
| `app/holerite/matriz.py:24–36,80–104,138–184,503–511` | Calendário e presença dos documentos/do lote, por competência de holerite. `app/docs/CORTES.md:443` |
| `app/holerite/views.py:1218–1236,1276–1296,1508–1553` · `app/api/views.py:1162–1196,1226–1277` | Documento disponível, visualização, entrega 

[truncado em 20000 de 48219 caracteres]

## 20/12 03:56 · sessao 2dc4598217e0 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir as portas da declaracao e garantir a trilha do motivo | onde: app/chamados/services/fio.py:1025

## 1. Portas de produção

| Porta | Autoridade | Resultado |
|---|---|---|
| Detalhe do chamado | `views.py:535` → `acoes_disputa.py:21-25` | Exige motivo. |
| Fio e modal | `services/fio.py:876-888` | Exigem motivo. |
| Inline | `views_cobrar.py:214-232` | Passa pela mesma guarda. |
| Lote e copiloto | `services/validacao.py:1216-1246` | Reclassificam sob trava. |
| Resolver da grade | `ponto/services/veredito_celula.py:310-316` | Exige motivo. |
| Aplicativo, recebimento de foto | `api/foto_recebida.py:92-98` | Chama sem confirmação automática. |
| Correção administrativa | `services/acoes_disputa.py:474-485` | Chama sem confirmação automática. |
| Declaração em texto | `services/declaracao_texto.py:747-749` | Chama sem confirmação automática. |
| Comando de classe A | `management/commands/validar_classe_a.py:124-133` | Chama sem confirmação automática. |

Todas essas chamadas convergem para `app/chamados/services/validacao.py:795-806`.

O carimbo da irmã de intervalo também está protegido. A eleição recusa a irmã implausível ainda sem validação antes de `_carimbar_validacao`. `app/chamados/services/materializacao.py:214-222`, `app/chamados/services/validacao.py:676-685`.

**FILA 1 — Carimbos por resolução externa.** `PerguntaDisputa.carimbar(resposta='validar')` continua podendo preencher `validada_em` sem passar pela guarda P14. Há chamadas no fechamento por fato e na absorção por ausência. Contraexemplo: uma pergunta respondida às 05:00, seguida de declaração de falta em outra pergunta do mesmo dia, pode receber carimbo e vínculo de absorção. O ato resolve pela ausência, com trilha própria, sem plantar aquela hora. Convém explicitar esse alcance da P14. `app/chamados/models.py:3886-3903`, `app/chamados/services/disputa_emissao.py:1767-1770,2350-2359`, `app/chamados/services/materializacao.py:1195-1196,1221-1224,1271-1285`.

## 2. Recusa e ordem de trava

A recusa por ausência, espaços ou excesso de comprimento ocorre depois da trava e da releitura, antes do carimbo, recálculo e materialização. Funciona também dentro do atomic externo das portas do fio, lote, inline e Resolver. `app/chamados/services/validacao.py:757-818`, `app/chamados/services/materializacao.py:2347-2368`.

A ordem permanece Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3301-3342`.

A afirmação literal de ausência de **qualquer gravação** tem três ressalvas:

- O modal carimba mensagens como lidas antes de despachar o POST. `app/chamados/views.py:912-915`, `app/chamados/services/nota.py:126-133`.
- A declaração em texto e a correção administrativa gravam a resposta antes da tentativa de validação. `app/chamados/services/declaracao_texto.py:732-748`, `app/chamados/services/acoes_disputa.py:440-475`.
- Os envelopes de recusa podem registrar a mensagem no arquivo de log. `app/core/respostas.py:158-160,185-187`, `app/core/recusa_critica.py:70-86`.

**FILA 2 — Vinculação da confirmação à resposta exibida.** Contraexemplo: o gestor vê 05:00 e informa motivo referente a esse horário. O colaborador altera a resposta para 01:00 antes do POST. A validação relê 01:00 sob a trava e utiliza o motivo fornecido anteriormente. O formulário envia identidade, confirmação e motivo, enquanto a guarda de `resposta_esperada` depende de parâmetro opcional. O inline ainda reaproveita os campos do POST para todas as perguntas selecionadas. `app/templates/chamados/partials/_pergunta_card.html:83-90`, `app/api/views.py:2578-2596`, `app/chamados/services/validacao.py:778-806`, `app/chamados/views_cobrar.py:205-226`. Incidência efetiva [nao verificado].

## 3. Leitores do estado novo

- A casca compartilhada reconhece `implausivel_sem_motivo` e devolve aviso com a mensagem original. `app/chamados/services/acoes_disputa.py:34-42`.
- Inline agrega a mensagem em `avisos`. A interface informa as pendências quando há sucesso parcial. `app/chamados/views_cobrar.py:227-232`, `app/templates/chamados/partials/_lista_chamados.html:155-168`.
- O lote conta pela validação efetivamente gravada e conserva a mensagem da recusa. `app/chamados/services/validacao.py:1234-1246`.
- O Resolver devolve `ok=False` e a mensagem específica. `app/ponto/services/veredito_celula.py:310-316`.
- A declaração em texto propaga `estado`, `ok` e `msg`. O detalhe apresenta o erro com seu conteúdo específico. `app/chamados/services/declaracao_texto.py:747-749`, `app/chamados/views.py:511-514`.

O motivo com 301 caracteres retorna `estado='implausivel'` e a mensagem do limite. As cascas preservam essa mensagem, portanto o gestor recebe a razão verdadeira da recusa. `app/chamados/services/validacao.py:804-806`, `app/chamados/services/acoes_disputa.py:41-42`.

## 4. Declaração em texto e destino da resposta

A resposta permanece `RESPONDIDA`, aguardando decisão do gestor. O juiz conserva viva a resposta cujo marco segue apagado, e a listagem do chamado inclui a pergunta viva ancorada nele. O cartão apresenta o campo obrigatório e o botão de confirmação. `app/chamados/juizes.py:1619-1631`, `app/chamados/models.py:3710-3719`, `app/chamados/services/acoes_chamado.py:365-368`, `app/templates/chamados/partials/_pergunta_card.html:46-90`.

**BLOQUEIA 1 — O botão real de aplicar declaração está sem despacho.**

Contraexemplo: havendo proposta aceita de 08:03 no modal, o gestor clica em “Aplicar 08:03 e validar”. O formulário envia `aplicar_declaracao_texto` ao modal. O modal delega a `processar_post_fio`, cujo despacho carece dessa ação e termina em “Nada a fazer”.

- Produtor da proposta: `app/chamados/services/fio.py:553-557`.
- Formulário: `app/templates/chamados/partials/modal_fio.html:138-146`.
- Despacho: `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:751-824,986-1025`.

O teste usa diretamente o POST do detalhe local, que possui o despacho correspondente. `app/chamados/tests/test_implausivel_exige_motivo.py:224-226`, `app/chamados/views.py:511-514`. O defeito está fora do delta apresentado em x_7 e pertence ao caminho de produção que esta obra pretende assegurar.

**BLOQUEIA 2 — O colaborador pode receber confirmação falsa de regularização.**

Contraexemplo: a declaração implausível permanece respondida, sem validação. O modal considera todas as perguntas respondidas e oferece “Regularizar disputa e fechar”. O materializador encontra zero perguntas validadas, preservando a pendência. Mesmo assim, a porta envia push afirmando que a situação foi regularizada. [nao verificado]

`app/chamados/services/fio.py:226-237,608-610`, `app/templates/chamados/partials/modal_fio.html:377-404`, `app/chamados/services/materializacao.py:2380-2384,2285-2288`, `app/chamados/services/fio.py:949-976`.

O mesmo envio existe no detalhe. `app/chamados/services/acoes_disputa.py:180-205`. Entrega efetiva dos pushes [nao verificado].

## 5. Aceite de folga

`FOLGA_CONTESTA` não possui hora interpretável. O juiz retorna `None` porque a conversão em horas e minutos falha. Assim, o aceite regular de folga atravessa a porta própria sem exigir justificativa de implausibilidade.

`app/chamados/juizes.py:2066-2074,2274-2285`, `app/chamados/services/validacao.py:509-511,808-809`.

O controle testa precisamente essa situação e exige ausência de batida plantada. `app/chamados/tests/test_implausivel_exige_motivo.py:180-192`.

O desvio possui trilha própria em `val_perg_folga` ou `val_perg_folga_ja`. `app/chamados/services/validacao.py:572-579,605-610`.

## 6. Deploy com versões misturadas [nao verificado]

**FILA 3 — Compatibilidade funcional durante o deploy.** [nao verificado]

| Combinação | Contraexemplo |
|---|---|
| Template antigo + processo novo | Confirmação de 05:00 envia somente a flag. O processo recusa com pedido de motivo. |
| Template novo + processo antigo | O gestor informa motivo, mas o processo antigo consome somente a flag. Pode validar sem registrar a justificativa. |

Evidência da versão nova em `app/chamados/services/acoes_disputa.py:21-25`, `app/chamados/services/validacao.py:795-806,884-895`, `app/templates/chamados/partials/_pergunta_card.html:83-90`. Comportamento anterior demonstrado pelo lado removido de x_7. Execução com versões misturadas [nao verificado].

## 7. RED e mutantes

| Mutante | Asserção que deve mordê-lo | Evidência no código |
|---|---|---|
| M1 | Recusa quando falta o motivo | `app/chamados/tests/test_implausivel_exige_motivo.py:149-154` |
| M2 | Recusa espaços e tabulação | Mesmo arquivo, `:149-154` |
| M3 | Hora plausível aceita com confirmação, folga preservada | Mesmo arquivo, `:166-190` |
| M4 | Motivo presente na descrição e no JSON | Mesmo arquivo, `:99-106` |
| M5 | Aviso de implausibilidade, resposta preservada sem validação | Mesmo arquivo, `:229-243` |

O placar fornecido em x_4 registra controle verde, RED vermelho e os cinco mutantes mortos nos testes correspondentes. O primeiro assert que derrubou cada execução e a causa dos sete erros do RED [nao verificado]. [nao verificado]

As adequações preservam as asserções de validação e materialização dos testes anteriores. `app/chamados/tests/test_service_validar_puro.py:86-94`, `app/chamados/tests/test_validacao_implausivel.py:91-103`, `app/chamados/tests/test_bug_par_projetado.py:353-357`, `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:123-150`.

O x_5 fornecido registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff zero na junção. Execução independente e mortes dos mutantes sobre a junção [nao verificado]. [nao verificado]

## 8. Construção da declaração no teste [nao verificado]

**FILA 4 — Alcance da prova de regressão.**

A montagem corrigida utiliza a porta real de costura e a porta real de contexto. O sinal do nascimento pode encerrar a cobrança de marco inexistente. A guarda de costura recusa o destino terminal, justificando a alteração da montagem. `app/chamados/signals.py:233-241`, `app/ponto/services/cartorio.py:1879-1889`, `app/chamados/services/fio.py:1057-1074`.

Há produtores reais de desacordo entre célula atual e contexto antigo. A regeneração marca a cobrança órfã conservando os marcos anteriores. A reconciliação pode preservar a cobrança quando existe resposta viva. `app/ponto/portas/celula.py:352-373`, `app/ponto/management/commands/gerar_celulas.py:252-265`, `app/ponto/management/commands/reconciliar_grade.py:446-472`.

Entretanto, a sequência exata do teste — célula cobrando 08:00, pergunta muda costurada e contexto posteriormente alterado para 17:00 — tem seu desacordo introduzido explicitamente pela montagem. Um produtor de produção dessa sequência precisa [nao verificado]. `app/chamados/tests/test_implausivel_exige_motivo.py:209-222`.

O teste prova a reação do serviço ao desacordo, a persistência da resposta, a ausência de validação e batida e a presença posterior do cartão. Deixa sem prova o clique pelo modal e a comunicação ao colaborador. `app/chamados/tests/test_implausivel_exige_motivo.py:224-243`.

Outro contraexemplo de cobertura: o teste do BUG31 pode encontrar uma irmã pendente e o chamado aberto mesmo se a primeira validação tiver sido recusada. Ele descarta o retorno da validação. `app/chamados/tests/test_bug31_irma_orfa.py:90-103`.

## 9. Trilha e autoria

O censo textual encontrou os leitores de `val_perg_disp` verificando existência, descrição, motivo, horas e diferença. O leitor do valor removido `validada_em` especificamente nessa ação [nao verificado]. `app/chamados/tests/test_implausivel_exige_motivo.py:99-106`.

A auditoria guarda usuário e instante de criação. O instante exato da validação possui autoridade própria na sequência de decisões. `app/core/models.py:295-307`, `app/chamados/services/validacao.py:172-180`.

**BLOQUEIA 3 — A justificativa obrigatória pode desaparecer após o aceite.**

A validação e a materialização antecedem a auditoria do motivo. A auditoria opera em best-effort, com exceção engolida e savepoint próprio. O sucesso final independe da existência da linha contendo o motivo.

`app/chamados/services/validacao.py:818-895,932-933`, `app/core/auditoria.py:17-27`, `app/core/observ.py:86-91,128-153`.

Contraexemplo estático: POST com motivo contendo caractere NUL (`"\u0000"`). A guarda aceita esse caractere pelo comprimento e pelo `strip()`. O valor segue para campos textuais e JSON da auditoria no backend PostgreSQL, criando caminho para falha de persistência isolada da justificativa. A operação pode terminar com validação bem-sucedida. `app/chamados/services/validacao.py:799-806,885-895`, `app/core/models.py:299-301`, `app/config/settings/prod.py:11`. Reprodução em banco [nao verificado].

Existe precedente local de escrita humana cuja trilha é obrigatória e cuja ausência provoca rollback. `app/ponto/portas/celula.py:760-772`.

## 10. Classes históricas de reprovação

- **Segundo juiz e derivação paralela:** a P14 reutiliza `motivo_implausivel_validacao`. As classificações existentes de tela e validação continuam usando as mesmas fontes e limites para horas válidas. `app/chamados/juizes.py:2121-2156,2184-2186,2265-2285`.
- **Ordem de trava:** preservada na validação examinada. `app/chamados/services/validacao.py:757-806`.
- **Texto sem escape:** o motivo chega à descrição da auditoria, cuja tela utiliza interpolação normal do Django. `app/templates/core/log_auditoria.html:56,73`. Execução adversarial no navegador [nao verificado].
- **Selo sem mordida:** cobertura comportamental parcial, conforme FILA 4.
- **Órfão:** a costura possui guarda para destinos terminais. `app/chamados/services/fio.py:1057-1074`. O botão sem despacho e a falsa regularização são os bloqueios 1 e 2.
- **FILA 5 — Dados pessoais na trilha.** Contraexemplo: inserir CPF ou informação médica no motivo livre. O texto integral é armazenado duas vezes, na descrição e em `valor_depois`, sem tratamento nesse percurso. `app/chamados/services/validacao.py:800-806,885-895`, `app/core/observ.py:138-152`. Ocorrência em produção [nao verificado].

**Conclusão:** a guarda central cumpre a exigência do motivo para a validação humana direta. Os três bloqueios permanecem na entrada real da declaração, na comunicação de regularização e na garantia de persistência da justificativa. `app/chamados/services/validacao.py:795-806`, `app/chamados/services/fio.py:949-976,1025`, `app/core/auditoria.py:17-27`.

Nenhuma incidência de produção pôde ser confirmada pelos anexos fornecidos. [nao verificado]

## 20/12 03:52 · sessao a7eb33113ecd · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir a contribuicao real do mensal na latencia da batida | onde: app/ponto/services/fechamento.py:2254

## 1. Ainda acontece?

**Sim. O recálculo mensal continua na pilha do request da batida.** A quantidade atual de consultas e o custo isolado desse recálculo estão [nao verificado]. `app/ponto/services/fechamento.py:2254-2299`

| Etapa | O que acontece hoje | Fonte |
|---|---|---|
| API | `/api/ponto/bater/` chama `api_bater_ponto` nas duas configurações da aplicação. | `app/api/urls.py:67`, `app/api/urls_core.py:14` |
| Request | Verificações, deduplicação, classificação da batida e chamada do escritor único `registrar_batida`. | `app/api/views.py:394-673`, `app/api/views_core.py:648-662` |
| Escrita | Grava a batida, dispara os signals e reúne os dias afetados para o fechamento. | `app/ponto/registro_batida.py:221-230,267-277` |
| Signals | Recomposição de turnos, cartório, notificação e reconciliação de chamados. | `app/ponto/signals.py:19-57,129-171,245-276` |
| `on_commit` | `_rodar` adquire as travas de Empresa e Colaborador, identifica as competências afetadas e chama `recalcular_fechamento_mes`. Em autocommit, executa antes de devolver o controle ao request. | `app/ponto/services/fechamento.py:2254-2299,2323-2343`, `app/docs/BACKLOG.md:822` |
| Resposta | A API ainda trata disputa, foto, geofence e resolução da cobrança de entrada antes de responder. | `app/api/views.py:737-813` |

**O que já saiu para o outbox:**

- Eventos de célula, rejunção, retratação de chamados, perguntas órfãs, lastro, fábrica de perguntas e HE. O consumidor roda a cada minuto, acompanhado de cron de alarme a cada 15 minutos. `app/chamados/reconciliador.py:1699-1732,1772-1804`, `app/config/crons.py:429-430`
- A REGEN já possui pedido durável de recálculo mensal, com baixa associada à lavra ou ao veto definitivo. A batida comum continua com seu callback próprio. `app/ponto/portas/celula.py:1516-1545`, `app/chamados/reconciliador.py:1744-1769`, `app/ponto/registro_batida.py:267-277`

## 2. O que entrou depois de 28/10?

| Data | Mudança que afeta a pilha |
|---|---|
| 29/10 | INSERT transacional do outbox, juiz do par e isolamento transacional de encerramento de justificativas. `app/ponto/tests/test_selo_chokepoint_escrita.py:163-176` |
| 30/10 a 07/11 | Guarda de órfãs de intervalo, ordem de travas das perguntas e emissão de eventos pela alteração da pergunta. `app/ponto/tests/test_selo_chokepoint_escrita.py:259-296` |
| 15 a 22/11 | Carga correta da janela de células, leitura das decisões, releituras sob trava e atomicidade dos encerramentos. `app/ponto/tests/test_selo_chokepoint_escrita.py:196-218,259-282` |
| 04 a 06/12 | RAZAO-DA-SOBRA reafirma o mensal fresco a cada mudança de batida ou célula. A E4B leva o recálculo da REGEN ao outbox durável. `app/docs/RELATO.md:7636,2140,481` |
| 18/12 | O317 trata duplicação de lavras do passivo. RECALCULO-APAGA-APROVACAO corrige a perda de aprovação por recálculo concorrente. `app/docs/BACKLOG.md:1813,3366` |

O selo atual estabelece tetos de 254 e 318 consultas para cenários com um e três chamados encerrados. Continua contando somente os **registros** de `on_commit`, cuja execução o `TestCase` não realiza. Portanto, esses tetos não permitem atualizar a medida de 234–258 consultas adicionais de outubro. `app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,301-319,377-401`

A cronologia acima vem dos registros e selos do código. O histórico Git está [nao verificado].

## 3. Já existe medida da latência real?

**Existe. A medição pedida pelo BACKLOG já foi realizada em dezembro.** `app/docs/RELATO.md:9641`

| Indicador | Produção, 10–17/12 |
|---|---:|
| POSTs do app com HTTP 200 | 7.197 |
| p50 | 1,7 s |
| p95 | 20,9 s |
| Acima de 5 segundos | 1.627 (23%) |
| Máximo | 71 s |
| p95 com 11 ou mais batidas por minuto | 32,6 s |

Fonte de todos os números da tabela: `app/docs/RELATO.md:9641`.

**Instrumentação existente**

- `/app/logs/access-core.log`, do Gunicorn core. O campo `%(L)` registra a duração em segundos decimais, acompanhado de rota, status, `colab` e `cli`. Retenção de sete dias. `app/gunicorn.core.conf.py:40-41,75-96`, `app/core/management/commands/rotacionar_access_log.py:27-32`
- `abriu_nao_bateu` conta tentativas e recusas, sem extrair duração. `app/ponto/services/abriu_nao_bateu.py:31-36,55-91`
- `medir_p95_juiz_unico` chama a porta real e publica `p95_ms`, porém dentro de transação desfeita que não executa o callback mensal. `app/ponto/management/commands/medir_p95_juiz_unico.py:67-99`
- Vigia contínuo específico do p95 da batida [nao verificado].

**A atribuição da lentidão continua pendente.**

- Em produção, foram observadas até oito batidas esperando pela trava de Empresa, com espera máxima de 14,3 s. `app/docs/RELATO.md:9935`
- Nos 527 POSTs lentos de 15–16/12, o mensal inline era compatível com 100% dos casos, mas também com 77–84% dos rápidos. `app/docs/RELATO.md:10891`
- A primeira decomposição repetia callbacks indevidamente. Na segunda, somente 22 amostras válidas indicaram cartório com 48% e mensal com 34% do tempo. `app/docs/RELATO.md:10931,10947`
- A terceira e quarta decomposições sofreram interferência de uma transação mantida pela própria primeira sonda. A conclusão de que a trava consumia 80% do tempo foi invalidada. `app/docs/RELATO.md:10979-10981`

Os logs brutos e uma nova decomposição válida estão [nao verificado].

## 4. Quem veria o mensal velho?

| Leitor | Consequência potencial de adiar o recálculo |
|---|---|
| Confirmação da batida e `/api/me/` | Esses retornos usam a batida, os turnos e a próxima marca. `app/api/views_core.py:288-362,789-802` |
| Espelho do app, admin e cartão PDF | Usam valores de `fechamento_lido`, mas dependem da existência da linha mensal e ainda leem `turnos_abertos` gravado. `app/relatorios/cartao_pela_celula.py:48-70,349-382` |
| Lista de fechamento e supervisão | Horas, prontidão, turnos e inconsistências podem aparecer defasados. `app/ponto/views.py:1160-1177`, `app/ponto/services/fechamento_lista.py:91-123`, `app/core/views.py:418-429` |
| Relatórios mensais e CSV | Podem apresentar os números anteriores à batida. `app/relatorios/views.py:76-104,147-174` |
| Aprovação em lote | Usa valores gravados no crivo e pode aprovar ou trancar o período com a fotografia anterior. `app/ponto/views.py:1296-1324,1384-1393` |
| Aprovação individual | Já consulta `fechamento_lido`. `app/ponto/views.py:1496-1511,1531-1542` |
| Exportação | Calcula rubricas em leitura, mas ainda usa `turnos_abertos` gravado no crivo de aprovação. `app/folha/views.py:177-210,234-243`, `app/folha/export.py:945-953` |

A frequência de leitura durante uma eventual defasagem e o dinheiro incorreto efetivamente exportado estão [nao verificado].

### L-030 e escritor único

É possível preservar ambos executando o mensal posteriormente pela mesma porta, desde que a gravação da batida esteja protegida e a entrega do pedido seja recuperável. Hoje a proteção contra falha do recálculo está expressa na porta e no callback. `app/ponto/registro_batida.py:239-251,267-277`, `app/ponto/services/fechamento.py:2285-2299`

A L-030 já consta como **PELA-METADE**, pelas barreiras remanescentes de desligado, férias e colisão de tipo. `app/docs/LEIS.md:78`

**Leis e cortes aplicáveis à eventual defasagem**

- L-030 e L-007 protegem o registro da batida e estabelecem o escritor único. O prazo de atualização do mensal não é definido por elas. `app/docs/LEIS.md:78,65`
- L-002 exige que os leitores consultem a mesma autoridade. Não estabelece prazo de atualização da projeção. `app/docs/LEIS.md:60`
- L-092, L-113 e L-121 disciplinam competência exportada, trilha e reconstrução das projeções. Não estabelecem tolerância para a defasagem após uma batida. `app/docs/LEIS.md:127,160,144`
- FECHAMENTO-ONLINE e RESUMO-UMA-FONTE definem as autoridades de leitura. ESPELHO-ONLINE determina que, mudado o cálculo, muda o número. O corte de 04/12 exige o gravado fresco a cada alteração de batida ou célula. `app/docs/CORTES.md:388,402,726`, `app/docs/PROMPTS.md:3500`
- O-OUTBOX-CONTRATO-DE-ENTRADA autoriza a emissão transacional de evento de célula e o consumidor a cada minuto. Seu escopo não decide quanto tempo um leitor financeiro pode observar o mensal anterior. `app/docs/CORTES.md:565`

A medida pode prosseguir pelas leis existentes. Uma cura que introduza defasagem observável precisa demonstrar como satisfaz os cortes de frescor citados. `app/docs/LEIS.md:140`, `app/docs/PROMPTS.md:3500`

## 5. Outra obra já cobre isso?

| Obra | Situação |
|---|---|
| O-OUTBOX | Pousada. Entrega o mecanismo reaproveitável, com o recálculo inline registrado em obra própria. `app/docs/BACKLOG.md:821-822` |
| FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | Teve aval para retirar do POST o recálculo por cadastro e feriado. Encerrada sem pouso em 17/12. `app/docs/PROMPTS.md:3697`, `app/docs/BACKLOG.md:2633` |
| O317 | Tratou duplicação de lavras do passivo. Encerrada em 18/12. `app/docs/BACKLOG.md:1813` |
| RECALCULO-APAGA-APROVACAO | Pousada em 18/12. Trata concorrência com aprovação. `app/docs/BACKLOG.md:3366` |
| CHECK-DESEMPENHO-CONSUMIR-EVENTOS-CELULA | Registro de custo do consumidor existente, sem construção. Importa para avaliar a capacidade de receber trabalho adicional. `app/docs/BACKLOG.md:863` |

Nenhuma dessas entregas retirou o mensal da pilha comum da batida. `app/ponto/registro_batida.py:267-277`

## Entrada de obra

1. **JÁ FAZ?** A batida já agenda o mensal, mas a execução continua inline. `app/ponto/services/fechamento.py:2292-2299`
2. **QUANTO AFETA?** Há 1.627 POSTs lentos medidos. A quantidade de colaboradores distintos e dias atribuíveis especificamente ao mensal permanece [nao verificado]. `app/docs/RELATO.md:9641,10891`
3. **CABE NA ORIGEM?** O mecanismo observado está no processamento da batida. Uma causa cadastral que explique a lentidão está [nao verificado]. `app/ponto/registro_batida.py:267-277`

## Destino — **medir antes**

**Medida exata que falta**

Repetir a decomposição v4 sem a interferência identificada, chamando `ponto.registro_batida.registrar_batida` e cronometrando a execução única do callback real de `recalcular_por_evento`, inclusive `recalcular_fechamento_mes`, cartório, DiaPago, emissão e espera pelas travas. `app/docs/RELATO.md:10955,10975-10981`, `app/ponto/services/fechamento.py:2254-2299`

- **Universo e recorte:** primeiro as 68 amostras da v4 e seus controles. Depois, os 527 POSTs lentos de 15–16/12 e os rápidos do mesmo período, contando colaboradores e dias distintos. `app/docs/RELATO.md:10891,10979`
- **Limite que decide:** pelo menos dez colaboradores afetados, conforme ENTRADA-DE-OBRA. Para o custo mensal, usar p95 de 1 segundo como interpretação operacional da escala de segundos que o próprio desenho do fechamento estabeleceu para enfileirar. Quantificar quantos POSTs acima de 5 s cairiam abaixo desse corte retirando o custo mensal efetivamente medido. `CLAUDE.md:233-238`, `app/ponto/services/fechamento.py:2211-2213`, `app/docs/RELATO.md:9641`

**Arquivos candidatos à cura, condicionados ao resultado da medida**

- Emissão e consumo: `app/ponto/registro_batida.py:267`, `app/ponto/portas/celula.py:1525`, `app/chamados/reconciliador.py:1744`.
- Escritor e proteção financeira: `app/ponto/services/fechamento.py:2219`.
- Leitores cuja defasagem precisa ser tratada: `app/relatorios/cartao_pela_celula.py:48`, `app/ponto/views.py:1296`, `app/folha/views.py:177`.
- Selo do custo: `app/ponto/tests/test_selo_chokepoint_escrita.py:301`.

**Padrão:** Transactional Outbox, reaproveitando o escritor único e o consumidor existente. O contrato exige medir o custo antes e depois pelo caminho real da batida e verificar a capacidade para 5.000 colaboradores. `app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10,15-22`.

_5426 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
