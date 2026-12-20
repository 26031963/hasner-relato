# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 05:23** · publicado em **20/12/2026 05:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 05:23 · sessao c5bbf7d2aeb7 · - · - · origem=Ronald (tmux)

RESUMO: verde 0 | proximo: Code certificar RED e mutantes, opus verificar | onde: app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379

### D1 — Confirmado

O explicador consulta `dia_da_pergunta_trancado` para compor o item apresentado na tela. As alterações são feitas no dicionário local `base`, sem escrita no banco, bloqueio de toque ou derivação própria da tranca. (`app/chamados/services/explicador.py:103-128`)

A autoridade permanece em `app/chamados/juizes.py:1096-1118`.

### D2 — Construído

Acrescentei exclusivamente o papel solicitado em `PERMITIDO`, preservando as demais entradas e as asserções. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`)

### D3 — Censo de selos

Nenhum outro selo examinado exige nova entrada.

- O Resolver executa a própria classe O44, consumindo automaticamente a entrada nova. (`app/ponto/tests/test_resolver_passa_na_frente.py:545-554`)
- O contrato de vitalidade fiscaliza comparações por carimbo cru. (`app/chamados/tests/test_contract_leitores_vitalidade.py:334-367`)
- O selo do fio fiscaliza reduções booleanas de coleções. (`app/chamados/tests/test_o261_fio_tem_uma_porta.py:99-120`)
- O selo C7 fiscaliza decisões de fechamento. (`app/chamados/tests/test_c7_red_minimos.py:519-528`)

Há uma enumeração documental de leitores do C20 que ainda omite o explicador, em `app/core/juizes.py:162-163`. Relatada conforme D3.

### Prova

- `python3 -m py_compile` retornou código 0, com cache temporário removido. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`)
- `git diff --check` e a conferência de aplicabilidade dos dois mutantes retornaram código 0.
- Suite e execução dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

### Diff da cura

```text
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -376,6 +376,7 @@ class O44SeloEstruturalTest(TestCase):
                                'o C6 (`dia_da_pergunta_trancado`): a tranca cala a pergunta nao tocada pelo admin'),
         'chamados/reconciliador.py': ({'dia_da_pergunta_trancado'}, 'horizonte das perguntas no reconciliador'),
         'chamados/services/disputa_emissao.py': ({'dia_da_pergunta_trancado'}, 'horizonte da pergunta existente'),
+        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
         'chamados/services/tarefa_do_dia.py': ({'dias_trancados'}, 'leitura em lote pelo C19'),
         # RESOLVER-B3-0312-1325: a porta consulta o acervo fechado pelo C20 antes de escrever.
         'ponto/services/veredito_celula.py': ({'dia_da_pergunta_trancado'}, 'recusa na porta do Resolver'),
```

### M12 — Remover o papel

RED esperado em `test_quem_le_a_tranca_em_producao`, pela chamada sem papel declarado. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448`)

```diff
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -379,1 +378,0 @@
-        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
```

### M13 — Declarar o juiz errado

RED esperado em `test_quem_le_a_tranca_em_producao` e `test_MORDE_a_lista_de_papeis`, pela divergência entre o nome chamado e o nome declarado. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448,475-479`)

```diff
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -379,1 +379,1 @@
-        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
+        'chamados/services/explicador.py': ({'competencia_trancada'}, 'explica o encerramento da pergunta na tela'),
```

## 20/12 05:22 · sessao f6388ce6f262 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao construtor | onde: app/api/views.py:1094,1121,1156

## 1. Paridade entre GET e detalhe web

Para o titular comum, com os dados estáveis, os dois leitores usam `carga_dos_cartoes_do_fio`, `aguarda_o_colaborador` e `rotulo_para_pessoa`. A regra vale para os sete estados. `app/api/views.py:1007,1094,1121`, `app/chamados/views.py:230-236`, `app/chamados/templatetags/chamados_tags.py:72-79`, `app/chamados/services/verbos.py:162-167`.

| Caso | Resultado pela leitura do código | Referência |
|---|---|---|
| Disputa própria eleita | Mesma espera | `app/chamados/services/fio.py:260-276` |
| Disputa própria não eleita | Excluída do universo do rótulo | `app/chamados/services/fio.py:267-275` |
| Disputa externa eleita | Perguntas externas excluídas | `app/chamados/services/fio.py:265-275` |
| Disputa fechada | Perguntas excluídas | `app/chamados/services/fio.py:327-334` |
| Destino distinto | Espera no cartão de destino, com fallback para o container | `app/chamados/services/fio.py:98-118,344-347` |
| Chamado silenciado | Ausente do GET. Detalhe exibe o rótulo do estado | `app/chamados/services/janela_colab.py:70-74`, `app/chamados/views.py:223-235` |
| GLPI com registro local | Mesma preparação da espera e mesmo filtro de template | `app/chamados/views.py:281-293`, `app/templates/chamados/detalhe.html:37-47` |

### BLOQUEIA 1 — Titular que também é gestor

Contraexemplo concreto reproduzível pelo código.

- Colaborador com perfil `supervisor_posto`, chamado aberto próprio e pergunta viva sem resposta. A porta de alteração de perfil permite que o usuário vinculado ao colaborador receba `is_staff=True`. `app/colaboradores/views.py:1604-1615`, `app/core/credenciais.py:126-140`.
- No detalhe web, `_is_gestor` devolve `True` e a preparação retorna com a espera desligada. Resultado: **Com o DP**. `app/chamados/views.py:38-41,223-226`.
- No GET v2, basta possuir colaborador vinculado. Resultado: **Falta a sua resposta**. `app/api/views.py:952-962,1121`.

O login móvel de gestores tem restrição, mas o endpoint aceita autenticação por sessão e permanece acessível em desktop. `app/api/login_helpers.py:162-166`, `app/config/settings/base.py:34-41`.

É uma divergência introduzida pela volta, com produtor de perfil existente no código. Ocorrência em produção [nao verificado].

### FILA 1 — Colisão de identificadores GLPI

Contraexemplo: chamado local #42 e chamado #7 cujo `ticket_id_glpi=42`. O detalhe `/chamados/42/` procura primeiro o chamado local #42 e redireciona para ele. O GET serializa #7 normalmente. `app/chamados/models.py:553`, `app/chamados/views.py:244-250`, `app/api/views.py:1115-1121`.

Problema anterior à volta. Existência dessa colisão em produção [nao verificado].

## 2. Reutilização das instâncias

Com dados estáveis, a troca preserva o resultado de `pode_solicitar_correcao`. A disponibilidade continua delegada à disputa eleita, com o mesmo recorte por `disputa_id`, teto e predicado de espera. `app/api/views.py:1094,1156`, `app/chamados/models.py:2700-2706`.

### BLOQUEIA 2 — A reutilização pode alterar a disponibilidade de correção

As duas instâncias são carregadas em consultas distintas. `app/api/views.py:986,1007-1011`, `app/chamados/services/pergunta_no_app.py:50-67`, `app/chamados/services/fio.py:284-296`.

Contraexemplo com operações concorrentes:

1. O GET carrega uma pergunta viva, respondida, cuja disputa tem zero correções utilizadas.
2. Outro request solicita a correção. A porta limpa a resposta e incrementa `reaberturas_colab` para 1. `app/chamados/models.py:2814-2819`, `app/chamados/services/disputa_emissao.py:1834,1890-1892`.
3. O GET carrega o fio depois desse ato, mas substitui a pergunta recém-carregada pela instância respondida anteriormente. `app/api/views.py:1007-1011,1094`.

| Campo | Antes da volta | Depois da volta |
|---|---|---|
| `pode_solicitar_correcao` | `False` | `True` |
| `status_display` | Com o DP | Com o DP, embora a pergunta esteja pendente |

A regressão do booleano decorre diretamente da substituição em `app/api/views.py:1094,1156` e da guarda em `app/chamados/models.py:2700-2706`. O POST seguinte pode recusar a correção anunciada pelo GET ao reavaliar a disponibilidade. `app/chamados/models.py:2776-2784,2806-2812`.

Há produtor real para essa transição no POST de correção. `app/api/views.py:2633-2657`. Reprodução concorrente em execução [nao verificado].

## 3. Consumidores de `status_display`

- Na web, os detalhes e o cartão de atendimento renderizam o texto via `|espera`. A cor continua selecionada por `status_local`. `app/templates/chamados/detalhe.html:37-47`, `app/templates/chamados/detalhe_local.html:44-54`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.
- O GET mantém o código `status` e entrega separadamente `status_display`. `app/api/views.py:1118-1121`.
- Consumidores JS ou nativos que comparem, filtrem ou escolham cor pelo texto recebido da API [nao verificado]. O código do cliente nativo não foi localizado na cópia.

## 4. Custo

### FILA 2 — Crescimento por pergunta morta datada

`perguntas_julgadas` contém somente perguntas que sobreviveram ao C6. As mortas podem já ter sido julgadas pela consulta e mesmo assim ficam fora do mapa. `app/chamados/services/pergunta_no_app.py:65-79`, `app/api/views.py:1008-1011`.

Contraexemplo: disputa aberta no teto de duas correções, com cinco perguntas datadas, sem resposta, em competência trancada, com células e chamados vinculados e sem toque administrativo posterior.

O caminho existe entre a tranca e o encerramento da fila, inclusive quando este é disparado em processo separado. `app/ponto/services/fechamento.py:1790-1797`, `app/chamados/services/competencia_trancada.py:305-330`.

Antes, o teto evitava julgar essas perguntas novamente pela disponibilidade de correção. Agora, o rótulo precisa julgá-las. `app/chamados/models.py:2704-2706`, `app/api/views.py:1121`.

Contagem adicional estática para essa configuração:

| Operação | Consultas |
|---|---:|
| Empresa, com memo frio | 1 |
| Tranca da mesma competência | 1 |
| Usuário de sistema existente, com memo frio | 1 |
| Busca de toque administrativo sem testemunha encontrada, com todos os vínculos | 5 por pergunta |

Referências: `app/chamados/juizes.py:1146-1208,1389-1505`, `app/core/utils.py:6-17`.

Assim, são **até 28 consultas adicionais para cinco perguntas**, nesse caminho específico. Com uma pergunta, oito. Contagem executada e frequência em produção [nao verificado].

A função `fio_vivo` tem curto-circuito e pode interromper os julgamentos diante da primeira viva. `app/chamados/juizes.py:1707-1720`.

Também há custos anteriores à volta:

- Uma consulta de followups por chamado pelo `order_by` aplicado dentro do laço, além das leituras de autor. `app/api/views.py:989,1101-1108`.
- Uma consulta por resposta dropdown que precise resolver posto ou escala. `app/chamados/models.py:4477-4500`.

## 5. POST e demais rotas

| Rota | Retorno | Referência |
|---|---|---|
| POST chamados v2 | `status: ok`, aviso | `app/api/views.py:982-985` |
| POST abrir chamado | ID, área, categoria e aviso | `app/api/views.py:2136-2144` |
| POST responder pergunta | Status, ID da pergunta e instante | `app/api/views.py:2598-2602` |
| POST solicitar correção | Status, correções usadas e limite | `app/api/views.py:2665-2669` |
| GET disputa/perguntas | Perguntas, respostas e histórico | `app/api/views.py:2530-2540` |

O único produtor de `status_display` de chamado localizado na API da cópia é o GET v2. `app/api/views.py:1121`.

## 6. Teste OS6 [nao verificado]

**Preservado.** O teste continua compilando o laço real do serializador e exercitando disputa própria e externa. Permanecem as três asserções de ID, disponibilidade e rótulo. Foram acrescentadas as dependências necessárias à execução. `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

Sua cobertura continua limitada ao cartão sem perguntas e à guarda da disputa externa, com a função de correção simulada. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-321`.

## 7. RED e mutantes

| Prova | Motivo esperado pela leitura do teste | Referência | [nao verificado]
|---|---|---|
| RED | Espera ausente na base e julgamento frio repetido | `app/api/tests/test_rotulo_da_espera_no_app.py:84-91,99-114,200-209` |
| M1 | Retirada do predicado elimina a espera | `app/api/tests/test_rotulo_da_espera_no_app.py:99-114` |
| M2 | Universo incorreto inclui disputa não eleita | `app/api/tests/test_rotulo_da_espera_no_app.py:175-184` |
| M3 | Cinco estados deixam de apresentar espera | `app/api/tests/test_rotulo_da_espera_no_app.py:107-114` |
| M4 | Pergunta morta ausente deixa de passar pelo C6 | `app/api/tests/test_rotulo_da_espera_no_app.py:140-153` |
| M5 | Instâncias frias provocam julgamento repetido | `app/api/tests/test_rotulo_da_espera_no_app.py:200-221` |

As falhas listadas no anexo são compatíveis com os motivos esperados. O placar não contém as mensagens das asserções que falharam. Motivo exato observado em execução [nao verificado]. `x_4_placar.txt:1-7`.

R6 tem mordida estrutural legítima, pois exige a passagem pelo C6 mesmo quando o rótulo final seria idêntico. R10 exige tanto a contagem de julgamentos frios quanto a igualdade de consultas. `app/api/tests/test_rotulo_da_espera_no_app.py:140-153,200-221`.

### Classes de reprovação

- **Segundo juiz e derivação paralela:** a alteração delega aos juízes existentes. `app/api/views.py:1121`, `app/chamados/services/fio.py:226-257`.
- **Segundo escritor:** o diff acrescenta leituras. O caminho de tranca pode chegar ao `get_or_create` preexistente do usuário de sistema. `app/chamados/juizes.py:1405-1407`, `app/core/utils.py:6-17`.
- **Relógio:** o GET continua sem fornecer `agora` à consulta. O C6 pode ler `localdate()` internamente, reforçando a ausência de um horizonte temporal comum entre as leituras. `app/api/views.py:986`, `app/chamados/juizes.py:649-660`.
- **Campo com dois significados:** `status_display` passa deliberadamente a representar a espera ou o estado, conforme D1. A compatibilidade dos consumidores nativos permanece [nao verificado].

O anexo da volta informa 21.001 testes verdes e Ruff zero para o hash indicado. `x_5_volta.txt:1`. Os dois contraexemplos bloqueantes acima permanecem demonstráveis pela leitura do código. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 20/12 05:22 · sessao 40b52248312c · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: corrigir os textos remanescentes | onde: app/docs/TICKETS.md:170

## 1. Situação das filas da rf2

| Item | Veredito | Evidência |
|---|---|---|
| Fila 2 — dia normal | **Fechado** | Exige os cinco campos do diagnóstico. `app/ponto/tests/test_completude_marcos_do_dia.py:56–64` |
| Fila 2 — O247 | **Fechado** | Preserva as duas asserções e acrescenta abertura, esperado e motivo. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–137` |
| Fila 3 — abertura posterior sem dono | **Fechado** | Confirma ausência de vínculo e exige o diagnóstico completo de sábado. `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88–99` |
| Fila 5 — dublê | **Fechado** | `app/ponto/tests/test_dia_batida_c1.py:123–130` |
| Fila 5 — três textos do O247 | **Fechado** | `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13–14`, `:118–135` |
| Fila 5 — atributo `cls.ec` | **Fechado** | `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66–69` |
| Fila 5 — help | **Fechado** | `app/ponto/management/commands/reconciliar_fantasmas.py:144–147` |

A fila 5 permanece **parcial no censo do repositório**, pelos textos identificados no item 6 deste laudo.

## 2. As tuplas negativas correspondem à regra

**D1 — dia normal.** A escala prevê 09h–18h, com intervalo das 12h às 13h. A saída das 12h é absorvida como intervalo por estar exatamente no marco previsto. Nenhuma batida posterior permite promovê-la a saída final. (`app/ponto/tests/test_completude_marcos_do_dia.py:26–32`, `app/ponto/turnos.py:1371–1389`, `:1156–1162`)

**D2 — O247.** E09:00 abre o turno. S12:00 e E13:00 são explicitamente internas. S18:02 está retratada e fica fora do universo apurável. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:127–130`, `app/ponto/turnos.py:1383–1390`, `:3014–3023`)

Nos dois casos, a regra exige uma saída externa, encontra zero e produz:

```python
(False, 'E09:00', 1, 0, 'incompleto 0<1')
```

A derivação é consistente com `app/ponto/management/commands/reconciliar_fantasmas.py:86–91`, `:120–131`.

A origem intelectual da tupla e a ordem em que o construtor escreveu comentário e asserção [nao verificado].

## 3. Dia posterior sem dono

**A fixture é válida pelos dois caminhos da autoridade.**

- **Vigência.** O vínculo antigo termina em 24/10. O novo termina em 25/10 pela atualização do teste. Nenhum cobre 26/10. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:54–58`, `:91–93`, `app/escala/alimentacao.py:223–225`)
- **Célula.** O setup gera células de domingo até quarta-feira. A geradora da segunda-feira pode ser recuperada pelo carregador, mas a autoridade a recusa por estar fora da vigência. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:59–60`, `app/ponto/portas/celula.py:1464–1471`, `app/escala/alimentacao.py:155–160`, `:291–298`)

E13:00 inicia outro par, pois E07:00 S16:00 já encerrou o primeiro. Os marcos diurnos preservam a data de segunda-feira. `_abre` recebe ausência de dono e encerra a janela antes de incorporar S22:00. (`app/ponto/turnos.py:298–299`, `:1423–1427`, `:1496–1505`, `app/ponto/management/commands/reconciliar_fantasmas.py:103–125`)

**Limites da prova:** o teste também passaria se a célula de segunda-feira estivesse ausente, ou se uma implementação descartasse todos os turnos posteriores a `d0`. A asserção final observa o diagnóstico, enquanto M5 comprova especificamente a necessidade da guarda atual. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:94–99`, `x_4_placar.txt:7`)

## 4. Preservação do diff

Os hashes dos cinco blobs da cópia coincidem com os índices de chegada de `x_7_delta.patch:1` e das quatro seções seguintes.

- Nenhuma asserção anterior foi retirada ou afrouxada no delta fornecido. A alteração da mensagem do O247 preserva `assertFalse(completo)` e `assertEqual(n, 0)`. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:133–137`, `x_7_delta.patch:1`)
- A única alteração de produção apresentada é o help. (`x_7_delta.patch:1–15`, `app/ponto/management/commands/reconciliar_fantasmas.py:144–147`)
- A cópia não contém metadados Git. Comparação independente da árvore completa com a rf2 e certificação do hash do commit [nao verificado]. [nao verificado]

## 5. Mutantes e volta

| Mutante | Veredito | Mordida esperada |
|---|---|---|
| M1 | Correto | Os quatro casos originais e o novo caso sem dono falham. `x_4_placar.txt:3`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:73–107`, `:124–127` |
| M2 | Correto | E13:00 do domingo é interpretada pelos marcos antigos, incorporando S22:00. `x_4_placar.txt:4`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:79–86` |
| M3 | Correto | A sexta-feira sem dono passa a receber vínculo indevidamente. `x_4_placar.txt:5`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:101–108` |
| M4 | Correto | Derruba especificamente os dois testes negativos reforçados, além de seis outros. `x_4_placar.txt:6` | [nao verificado]
| M5 | Correto | Derruba exclusivamente o novo teste D5. `x_4_placar.txt:7` | [nao verificado]

O placar comprova as mortes pelos nomes dos testes. Patches efetivamente executados de M1–M3 e mensagens das falhas [nao verificado]. [nao verificado]

O RED ainda apresenta quatro falhas e dezesseis erros. A causa efetiva desses erros [nao verificado]. (`x_4_placar.txt:2`)

A volta informa **20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero**, para o hash solicitado. (`x_5_volta.txt:1`) [nao verificado]

## 6. Leitores e achado restante

- **Help:** atributo da classe `BaseCommand`, destinado à ajuda do comando. Leitor operacional adicional [nao verificado]. (`app/ponto/management/commands/reconciliar_fantasmas.py:30`, `:143–147`)
- **Dublê:** integrava o ambiente da função extraída por AST. `handle` deixou de referenciar `EscalaColaborador`. (`app/chamados/tests/e4_apoio.py:14–20`, `app/ponto/tests/test_dia_batida_c1.py:123–130`, `app/ponto/management/commands/reconciliar_fantasmas.py:157–313`)
- **Atributo:** nenhum leitor de `cls.ec` ou `self.ec` localizado no O247. A criação do vínculo permanece. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66–69`, `:132`)

### FILA 1 — autoridade descrita incorretamente em outros textos

- `app/docs/TICKETS.md:170` ainda atribui expressamente a `_completude` a decisão fantasma versus legítimo, no registro histórico da O247.
- `app/ponto/tests/test_fantasmas_catalogo_premissa.py:4–6` ainda descreve a morfologia OK como evidência de turno fechado.

**Contraexemplo concreto:** E07:00 S13:00, com fim previsto às 19h, fica a 360 minutos do fim. O núcleo considera o turno fechado e o teste exige a reconciliação do chamado, apesar da morfologia incompleta. (`app/ponto/tests/test_reconciliar_fantasmas.py:111–119`)

O achado é documental. A decisão efetiva consulta o núcleo e a premissa do catálogo. (`app/ponto/management/commands/reconciliar_fantasmas.py:226–249`)

**Conclusão:** nenhum bloqueio demonstrado na fatia. Dano financeiro, alteração de competência exportada ou regressão em produção [nao verificado].

Nenhum arquivo foi criado, editado ou apagado durante esta verificação.

## 20/12 05:14 · sessao fda960832653 · ATA-X-TURNO-PAUSA · censo · origem=Code

RESUMO: achado | proximo: decompor os 201 dias por ramo do casador e escrever a bateria pela regra | onde: app/escala/utils.py:583

## 1. MAPA — da pausa reconhecida ao FURO_PARCIAL

A conclusão estrutural de x_3 procede. Existe um caminho pelo qual o casador recebe uma pausa reconhecida, atribui suas duas batidas aos marcos e posteriormente retira uma delas. Entretanto, existem outros caminhos capazes de produzir a mesma assinatura. (`app/escala/utils.py:450-479`, `app/escala/utils.py:583-604`)

Encontrei **seis degraus diagnosticáveis**.

| Degrau | Mecanismo | Como distingui-lo |
|---|---|---|
| 1. Seleção do turno | O alinhamento por papel exige exatamente um turno fechado no dia, com as batidas disponíveis e ainda não consumidas. | Registrar quantidade de turnos, identidade das batidas, `consumed` e retorno de `_papeis_do_turno`. (`app/escala/utils.py:457-467`, `app/escala/utils.py:1736-1744`) |
| 2. Admissão do papel | L-084 desativa o papel. Cadeia incompatível ou quantidade de pares superior às pausas disponíveis também devolve o casamento à DP. | Registrar motivo do abandono e distância das duas pontas externas. (`app/escala/utils.py:538-557`, `app/escala/utils.py:628-659`) |
| 3. [nome] | O par inicialmente ocupa dois marcos. A guarda posterior pode retirar uma perna. A DP possui a mesma guarda. | Comparar a atribuição imediatamente antes e depois da guarda, incluindo a exceção dos 90/15 minutos. (`app/escala/utils.py:515-521`, `app/escala/utils.py:583-604`, `app/escala/utils.py:672-688`) |
| 4. Projeção na régua | Marco casado sem coluna correspondente pode virar órfã. Pausas sem coluna nominal disputam os slots `I` disponíveis. | Comparar `abs_marcos`, `indices`, ocupantes e capacidade dos slots. (`app/escala/utils.py:1852-1884`) |
| 5. Segundo julgamento | O builder consulta novamente o juiz usando a ata montada em memória. A reconciliação subsequente percorre somente entrada e saída externas. | Comparar as pausas de `_turnos_pre` com as de `_turnos_juiz` e com os ocupantes finais. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:2038-2048`, `app/escala/utils.py:2125`, `app/escala/utils.py:2197`) |
| 6. Lavratura antiga | A ata persistida pode conservar uma resposta de julgamento anterior. O cartório pode pular uma célula cuja impressão continua válida. | Comparar a grade atual, a ata produzida dela e a ata gravada. (`app/ponto/services/cartorio.py:1651-1672`, `app/ponto/services/cartorio.py:1006-1016`) |

O caminho principal é:

1. `batidas_apuraveis` entrega as batidas válidas ao cartório, que chama o builder oficial. (`app/ponto/services/cartorio.py:1360-1379`)
2. `turnos_do_colab` fornece os turnos, e `intervalos_do_turno` fornece as pausas reconhecidas. (`app/escala/utils.py:1583-1603`, `app/ponto/turnos.py:485-529`)
3. `_papeis_do_turno` entrega entrada, saída, pares internos e batidas soltas ao casador. (`app/escala/utils.py:450-479`)
4. O builder produz `celulas`, `orfas` e minutos realizados. O realizado desconta as pausas reconhecidas pelo juiz. (`app/escala/utils.py:1849-1899`, `app/escala/utils.py:2202-2215`, `app/ponto/turnos.py:740-754`)
5. `ata_do_dia` publica lâmpadas, órfãs, contagens e minutos. (`app/ponto/services/cartorio.py:763-797`)
6. `classificar_dia` acusa `FURO_PARCIAL` quando há fato, previsão, dia encerrado e marco faltante, observadas as demais guardas. (`app/ponto/supra_juiz.py:330-359`, `app/ponto/supra_juiz.py:430-500`)
7. O cartório emite ou atualiza a cobrança e lavra o veredito. (`app/ponto/services/cartorio.py:2141-2197`)

**Distinção fundamental:** existem dois julgamentos do turno durante a montagem. Logo, a pausa reconhecida na segunda consulta pode aparecer órfã mesmo que a primeira consulta não tenha fornecido aquele par. A hipótese de x_3 sobre [nome] é verdadeira como mecanismo, mas sua participação nos 201 dias permanece [nao verificado]. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:2048`, `app/escala/utils.py:2125`)

O caso histórico col841, 20/10, confirma a assinatura da obra, com pausa 21:44–22:41, cadastro 01:00–02:00 e 681 minutos realizados. Sua reprodução na cópia atual permanece [nao verificado]. (`app/docs/BACKLOG.md:1941`)

## 2. CENSO FECHADO — escritores e leitores

### 2.1 Escritores e autoridades

| Estado | Autoridade ou escritor |
|---|---|
| Marcos congelados | `montar_dna`, consumido pelas portas de geração e regeneração da célula. (`app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/portas/celula.py:342`, `app/ponto/portas/celula.py:736`) |
| Associação batida–marco | `_match_marcos`, registrado como juiz único. (`app/core/juizes.py:222`, `app/escala/utils.py:617`) |
| Células e órfãs | Builders por turno e legado, incluindo distribuição das sobras, dispensas e reconciliação de pontas. (`app/escala/utils.py:818-851`, `app/escala/utils.py:1274-1386`, `app/escala/utils.py:1849-1986`, `app/escala/utils.py:2195-2197`) |
| Lâmpadas e representação da ata | `lampadas_do_dia` e `ata_do_dia`. (`app/ponto/services/cartorio.py:630`, `app/ponto/services/cartorio.py:763`) |
| Protesto | `classificar_dia`, com derivação do veredito pela entidade. (`app/ponto/supra_juiz.py:227`, `app/escala/models.py:1770`) |
| Persistência da ata, protestos e veredito | `CelulaDia.lavrar_veredito`, delegando à porta da célula. (`app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1646-1736`) |
| Cadastro x realidade | O motor publica `_cadastro_x_realidade` em `ResultadoMes.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1867`, `app/ponto/motor_calculo_v2.py:3013`) |

A ata provisória usada dentro da grade é escrita numa cópia em memória da célula. A persistência permanece pela porta. (`app/escala/utils.py:2038-2048`, `app/ponto/portas/celula.py:1725-1732`)

A decisão humana conserva seu veredito e protestos enquanto o cartório pode atualizar a ata factual. Esse controle precisa integrar a regressão. (`app/ponto/portas/celula.py:1694-1708`)

### 2.2 Leitores que chegam a dinheiro

| Rubrica ou decisão | Caminho atingido |
|---|---|
| Previsto | `minutos_previstos_do_dia`, previsto da grade, `_previsto_do_dia` do motor e consolidação da folha. (`app/escala/utils.py:2391-2451`, `app/escala/utils.py:1769-1790`, `app/ponto/motor_calculo_v2.py:1375`, `app/folha/export.py:1221-1281`) |
| Realizado | `periodos_do_dia` → `papel_por_minuto_da_ata` → pareador → realizado. (`app/ponto/juiz_batida.py:225`, `app/ponto/turnos.py:1562-1679`, `app/ponto/turnos.py:690-754`) |
| Períodos remunerados e intervalo | `_periodos_pelo_marco` lê a ata e pode substituir períodos fornecidos pela geometria. Uma mudança nas lâmpadas altera a possibilidade de aceitar a ata. (`app/ponto/motor_calculo_v2.py:582`, `app/ponto/motor_calculo_v2.py:664-734`) |
| Atraso, antecipada e HE | Zona 5 chama `_match_marcos` diretamente. A defesa da volta do intervalo também passa pelo casador mediante `marco_ocupado_pela_batida`. (`app/ponto/motor_calculo_v2.py:3353-3370`, `app/ponto/motor_calculo_v2.py:2370`, `app/escala/regua_defesa.py:454-487`, `app/escala/utils.py:440`) |
| Noturno e HE noturna | Os períodos e intervalos alimentam `_escrever_noturnas` e `_aplicar_he_noturna`. (`app/ponto/motor_calculo_v2.py:1114-1139`, `app/ponto/motor_calculo_v2.py:3101`, `app/ponto/motor_calculo_v2.py:3555`) |
| Intrajornada | `periodos_do_dia` distingue pausa batida e cadastrada. O motor consome os intervalos e calcula supressão. (`app/ponto/juiz_batida.py:379-419`, `app/ponto/motor_calculo_v2.py:2145`, `app/ponto/motor_calculo_v2.py:3072-3073`) |
| Retenção e TXT | `motivos_retencao_celula` lê veredito e protestos. A isenção L-033 exige exclusivamente `FURO_PARCIAL` e furo apenas de pausa. (`app/folha/export.py:1325-1353`, `app/folha/export.py:1427`, `app/folha/export.py:1483-1486`) |
| Projeções financeiras | `FechamentoMensal`, `DiaPago` e a comparação do gravado com a grade. (`app/ponto/services/fechamento.py:648`, `app/ponto/services/dia_pago.py:160`, `app/ponto/services/dia_pago.py:497`, `app/folha/porta_export.py:145`) |

Portanto, uma alteração de `_match_marcos` tem superfície financeira direta, mesmo com o diff limitado a `escala/utils.py`. (`app/ponto/motor_calculo_v2.py:3353-3370`)

### 2.3 Leitores de tela, diagnóstico e chamados

O censo estático dos consumidores localizados, incluindo os leitores intermediários, é o seguinte.

| Família | Leitores e referências |
|---|---|
| Leitura comum da ata | `escala/services/leitor_celula.py:170`, `:247`, `:314`, `:487`, que alimentam as grades e sobras dos consumidores. |
| Espelho, calendário e cartão | `app/ponto/services/espelho.py:512-545`, `app/colaboradores/services/calendario.py:436-468`, `app/relatorios/cartao_pela_celula.py:276-282`, `app/relatorios/pdf_espelho.py:280`, `app/templates/ponto/espelho.html:155-162`. |
| Relatórios, indicadores e inteligência | `app/relatorios/furos.py:135-155`, `:217-220`, `app/relatorios/dia_da_frota.py:25`, `app/escala/services/furos_diarios.py:16-34`, `app/inteligencia/calculadores.py:44`, `:143`, `:330`. |
| Lista DP e causa da retenção | `app/escala/services/cadastro_realidade.py:301`, `:447`, `:732`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/services/esmeril_espelho.py:153-166`, `app/folha/causas.py:119-175`, `app/folha/portas_retencao.py:123`, `app/folha/previa.py:85`, `app/folha/services/sem_furo.py:23`. |
| Diagnóstico nominal do dia | `app/ponto/worklist.py:20-30`, `app/ponto/services/dia_do_colab.py:31-51`, `app/ponto/services/diagnostico_escala.py:157`, `app/pautas/services.py:461-462`, `app/colaboradores/services/feriado_do_posto.py:100`. |
| Lastro e encerramento | `app/ponto/services/lastro.py:84-180`, `:215`, `:448`, `app/chamados/signals.py:231`, `app/chamados/models.py:1387-1389`, `app/chamados/juizes.py:568-575`, `:1031-1083`, `:1533`, `:1663`, `app/chamados/reconciliador.py:903`, `:1341`, `:1802`, `app/ponto/services/entrada_sincronizada.py:26`. |
| Formação e materialização da pergunta | `app/chamados/services/tarefa_do_dia.py:112-128`, `:689-697`, `app/chamados/services/materializacao.py:446-454`, `:514`, `:564`, `app/chamados/services/disputa_emissao.py:87-88`, `app/chamados/services/carga_pergunta_viva.py:150-153`, `app/chamados/services/declaracao_texto.py:101-104`. |
| Detectores | `app/chamados/detector_anomalias.py:179-200`, `app/ponto/propositor.py:39`, `app/ponto/services/cluster_espurio.py:31-34`, `app/ponto/services/furos_sem_cobranca.py:35-57`, `app/ponto/management/commands/detectar_intervalo_ausente.py:29-67`. |
| Folga e simulação | `app/escala/folgas.py:735`, `:823`, `app/ponto/services/simular_dia.py:5-12`. |
| Vigias e instrumentos | `app/ponto/services/vigia_pareador_celula.py:76-80`, `app/ponto/services/vigia_entrada.py:82`, `:127`, `app/ponto/services/bordas_realizado.py:49-68`, `app/folha/services/vigia_pausa.py:62`, `:127`, `:157`, `app/ponto/management/commands/reconciliar_grade.py:117`, `app/ponto/management/commands/tripwire_celulas.py:266`, `:344`. |

Os leitores de chamados têm efeito potencial indireto na folha pela cobrança, resolução e retenção. Exemplos são o lastro da pergunta e a classificação do veredito retido. (`app/ponto/services/lastro.py:180`, `app/folha/export.py:1483-1486`)

O censo cobre os produtores e consumidores localizados pelas referências estáticas aos campos e às funções comuns. Chamadores dinâmicos, comandos efetivamente habilitados em produção e a incidência de cada consumidor nos 201 dias são [nao verificado].

## 3. LEIS HERDADAS E AVAIS

### Origem e autoridade

> L-001 — “ORIGEM, NUNCA BAND-AID: a cura vai no sitio que e a FONTE”. (`app/docs/LEIS.md:59`)

> L-002 — “TESTEMUNHA LE, NAO RECALCULA”. (`app/docs/LEIS.md:60`)

> L-007 — “campo de estado tem 1 escritor canonico + tripwire”. (`app/docs/LEIS.md:65`)

> ATA-PAUSA-ORDEM — “ata le o juiz do par, sem limite proprio; >3 h a CADASTRO x REALIDADE antes do pouso”. (`app/docs/PROMPTS.md:1527`)

O aval posterior de 08/11 acrescenta a obrigação de consultar a ocupação pelo juiz existente.

> “ocupacao pelo juiz core/juizes.py:200 marco_ocupado_pela_batida, bloco METADE PAUSA deixa de derivar, fixture contra o juiz”. (`app/docs/PROMPTS.md:1984`)

Na cópia, `marco_ocupado_pela_batida` transcreve a resposta de `_match_marcos`. A referência ao número antigo de linha no aval deve ser atualizada para o registro atual do juiz. (`app/escala/utils.py:400-449`, `app/core/juizes.py:222`)

### [nome]

O corte D1 das 18:00 foi substituído. Vale o item 1 de RESPOSTAS-1711-1950.

> “a guarda NAO tira a batida que esta a ate RAIO_DO_MARCO_MIN do PROPRIO marco E a mais de JANELA_CLUSTER_MIN da batida DONA do marco vizinho. Nenhum numero novo. Vale nos dois ramos, pela mesma funcao.” (`app/docs/CORTES.md:672`)

A comparação anterior permanece vigente. A implementação usa 90 minutos para o marco próprio e separação estritamente superior a 15 minutos da batida vizinha. (`app/docs/CORTES.md:672`, `app/escala/regua_defesa.py:387`, `app/escala/orfa_classe.py:16`, `app/escala/utils.py:515-521`)

**Consequência:** remover genericamente a guarda para qualquer pausa reconhecida violaria o corte vigente. (`app/docs/CORTES.md:672`)

### Pausa realizada e cadastro

> L-032 — “batida de intervalo fora do horario exato mas dentro do envelope E o intervalo -- nunca espuria, nunca HE”. (`app/docs/LEIS.md:82`)

> L-033 — “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear”. (`app/docs/LEIS.md:83`)

> L-084 — “entrada E saida, as DUAS, a mais de 3 h dos seus marcos = o TURNO INTEIRO esta em outro horario e o cadastro NAO descreve o dia”. (`app/docs/LEIS.md:118`)

A L-084 determina Cadastro x Realidade, supressão da pontualidade contra aquele cadastro e contagem normal das horas trabalhadas. O predicado utiliza ambas as distâncias e o limite de 180 minutos. (`app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:2184-2199`)

Há duas aplicações distintas do limite, a incoerência das pontas externas do turno e a incoerência das pontas da pausa. A segunda tem aval próprio.

> ATA-PAUSA-NO-MOTOR — “os 10 turnos de pausa a >3 h nas duas pontas explicados 10 de 10 (na CxR com causa l084_pausa ou com motivo nomeado por turno); dinheiro igual na frota (minutos, periodos, atraso, intrajornada) provado no DIFF.” (`app/docs/CORTES.md:518`)

O método `acusar_pausa_l084` referido nesse aval pertence ao trabalho histórico. Na cópia, a publicação existente ocorre por `_acusa_cadastro_x_realidade` e `ResultadoMes.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1867`, `:3013`)

**Complemento de 18/12**, ausente da análise x_3.

> “em dia L-084 a pausa pre-assinalada nao desconta pelo cadastro [...], vale o resultado da main e o dia vai a CADASTRO x REALIDADE”. (`app/docs/PROMPTS.md:3996`)

Essa classe foi recebida pela ATA-X-TURNO-PAUSA como registro. (`app/docs/BACKLOG.md:1941`)

### Demais leis que decidem os controles

| Lei | Trecho decisório |
|---|---|
| L-020 | “dia + marcos sao DADO com DNA congelado, irretroativo”. (`app/docs/LEIS.md:71`) |
| L-031 | “quem decide se o intervalo NAO BATIDO indeniza e o CADASTRO”. (`app/docs/LEIS.md:79`) |
| L-085 | “A JORNADA PERTENCE AO DIA DE INICIO”. (`app/docs/LEIS.md:119`) |
| L-087 | “o papel (E/S) sai da ata contra o DNA congelado, o instante sai da `Batida`”. (`app/docs/LEIS.md:121`) |
| L-093 | “atraso + saida antecipada do DIA nunca passam de (previsto do dia - trabalhado do dia)”. (`app/docs/LEIS.md:113`) |
| L-099 | “O estrutural se separa do dado.” (`app/docs/LEIS.md:124`) |
| L-115 | “essa batida e a SAIDA do turno pela POSICAO, qualquer que seja o tipo GRAVADO”. (`app/docs/LEIS.md:158`) |
| L-131 | “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido”. (`app/docs/LEIS.md:154`) |
| L-132 | “jornada nao atravessa troca de vinculo”. (`app/docs/LEIS.md:155`) |

O aval F4-PAR-PELA-CELULA resolve ainda a ausência de marco de pausa.

> “par da pausa LIDO dos marcos da celula (sem juiz novo); sem marco de pausa = CADASTRO”. (`app/docs/PROMPTS.md:2095`)

## 4. CONTRATO DE ENTRADA

| Elemento | Contrato |
|---|---|
| Fonte do cadastro | Célula do dia, DNA congelado, vínculo gerador e cadeia dos marcos declarados. (`app/docs/LEIS.md:71`, `app/escala/utils.py:1754-1768`) |
| Fonte do fato | Turnos e pausas reconhecidos pelo juiz do par. (`app/ponto/turnos.py:485-529`, `:1864-1879`) |
| Fonte da atribuição | `_match_marcos`. (`app/core/juizes.py:222`) |
| Unidade | Colaborador, `data_turno`, ocorrência da batida e par de pausa. `HH:MM` é a representação histórica da lâmpada. (`app/escala/utils.py:608-614`, `app/escala/utils.py:2111-2125`, `app/ponto/turnos.py:3025-3048`) |
| Universo | Batidas apuráveis, inclusive pendentes do DP, excluídas as retratadas. (`app/ponto/turnos.py:2992-3023`) |
| Piso da pausa | 15 minutos para descanso reconhecido. Pares abaixo do piso também chegam ao alinhamento por papel, com seu tratamento financeiro próprio. (`app/ponto/turnos.py:482-554`, `app/escala/utils.py:468`) |
| Escalas | Cadeia fixa ou personalizada, diurna ou noturna, com zero, uma ou duas pausas no DNA. Intervalo livre e intermitente têm ramos próprios. (`app/escala/models.py:1810-1824`, `app/escala/utils.py:1614-1638`, `:1751-1849`) |
| Exclusões e controles | Folga, ausência, dispensa, isenção, falta de vínculo, turno aberto, L-084 e excesso de pausas sobre os marcos disponíveis exigem os respectivos caminhos existentes. (`app/escala/utils.py:1274-1386`, `:457-467`, `:538-557`, `:628-644`, `:1751-1757`) |
| Escala operacional | Alimentação por janela e lote, com relógio recebido na borda. A construção deve aproveitar os turnos já carregados. (`app/escala/utils.py:1585-1603`, `app/ponto/services/cartorio.py:1360-1379`) |

O parâmetro `agora` do builder e o `ate` de `turnos_do_colab` precisam ser considerados na equivalência do instrumento. A consulta `_parear` do builder sem carga chama `turnos_do_colab` sem passar `ate=agora`. (`app/escala/utils.py:1585-1588`, `app/ponto/turnos.py:1864-1879`)

## 5. MATRIZ DE CASOS — regra antes do código

Fixtures sintéticas. Os números abaixo são gabaritos calculados para os horários escolhidos. A execução dos testes e seu estado RED ou GREEN são [nao verificado]. O critério é escrever os casos pela regra, conforme L-110 e L-114. (`app/docs/LEIS.md:138`, `:159`)

`D+1` significa o dia seguinte ao início do turno.

| Caso | Cadastro | Batidas | Resposta pela regra | Selo |
|---|---|---|---|---|
| Pausa deslocada | 07–11–12–19 | E07, S11:31, E12, S19 | As quatro batidas ocupam seus marcos. Previsto 660, realizado 691 min. A própria exceção [nome] exige preservar 11:31. (`app/docs/CORTES.md:672`, `app/ponto/turnos.py:740-754`) | RED histórico da guarda; controle da cura atual |
| Pausa atravessa meia-noite | 19–23:45–00:45–07 | E19, S23:30, E00:30 D+1, S07 D+1 | Pausa de 60 min no turno D. Previsto e realizado 660 min. Ambas as lâmpadas acesas na célula D. (`app/docs/LEIS.md:119`, `:121`, `app/escala/utils.py:1736-1744`) | RED de propriedade e conservação |
| Pausa fora de qualquer marco próximo | 19–01–02–07 | E19, S21:44, E22:41, S07 D+1 | Pausa real de 57 min, realizado 663 min. Ambas as pontas da pausa distam mais de 180 min dos respectivos marcos. Deve haver publicação CxR com a causa da pausa. (`app/docs/CORTES.md:518`, `app/docs/PROMPTS.md:1527`) | RED de CxR |
| Meia pausa | 07–12–13–19 | E07, S12:26, S19 | Ida ocupada, volta faltante. Pergunta legítima, dia pagável pela exceção L-033. (`app/docs/LEIS.md:79`, `:83`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:208-219`) | Controle |
| Meia pausa inversa | 07–12–13–19 | E07, E13:09, S19 | Volta ocupada, ida faltante. Pergunta legítima. (`app/docs/LEIS.md:83`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:221-230`) | Controle |
| Duas pausas | 07–10–10:30–14–14:30–19 | E07, S09:50, E10:20, S14:10, E14:40, S19 | Seis lâmpadas, duas pausas de 30 min, previsto e realizado 660 min. (`app/escala/models.py:1810-1824`, `app

[truncado em 20000 de 31733 caracteres]

## 20/12 05:12 · sessao 20f0c7dd7547 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar REDs, mutantes e selos, depois Opus verificar o diff | onde: app/ponto/portas/celula.py:415

# O50-CELULA-APOS-DESLIGAMENTO — volta 13

Base `4157a0756b372856d7301c029793ca8415414ac0`, conferida pelo `git rev-parse HEAD`. Cura escrita nos sete arquivos autorizados. `py_compile` e `git diff --check` retornaram 0.

## Decisões

**D1 — Trava condicional do regenerador.** O vínculo e seu colaborador são relidos do banco. Depois da extensão do horizonte, a porta examina as cobranças vivas e os dias efetivamente aptos ao nascimento. Havendo qualquer dessas condições, adquire Empresa → Colaborador antes da primeira escrita e relê os insumos sob a trava. `app/ponto/portas/celula.py:355-424`.

**D2 — Guarda do nascimento.** A criação pós-desligamento conserva as exigências de batida própria, competência aberta e entrega anterior ao dono. A comparação das declarações Python com a base identificou somente uma função produtiva alterada, `regenerar_celulas_vinculo`. `app/ponto/portas/celula.py:150-176`, `:429-438`.

**D3 — Dublês corrigidos.**

| Arquivo | Correção | Asserções originais preservadas |
|---|---|---:|
| `app/ponto/tests/test_cadastro_futuro_c3.py:295` | Fornece o candidato pós-desligamento vazio do apoio compartilhado. | 54 |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:253` | Inclui as dependências do gerador na extração nominal. | 35 |
| `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:78` | Conserva os dublês de `travar_entrega` e `entregas_travadas`. | 20 |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1001` e `:1067` | Fornece a releitura do dono sob trava e completa a fotografia da frota aberta com a célula de hoje. | 260 |

A célula adicional do E4B já possui o DNA correto. Isso faz o controle de reescrita representar um intervalo inteiramente preenchido, conforme a condição do D1. A asserção `cadastro.travar.assert_not_called()` foi preservada. `app/ponto/tests/test_e4b_c5_sem_banco.py:1001`, `:1515`.

A preservação das asserções foi conferida por comparação AST. Resultado dos quatro módulos em execução [nao verificado].

**D4 — Teste da futura existente.** A segunda metade de `test_MORDE_C5_R_futura_existente_serializa_com_desligamento` agora exercita diretamente a porta, exige reescrita efetiva e ausência de aquisição de Empresa e Colaborador. A primeira metade continua verificando o desligamento anterior à reescrita pelo suplemento de feriado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1028`.

**D5 — Aviso verdadeiro.** O texto entregue a quem clicou passou a ser: [nao verificado]

> Dia 12/03/2026 após desligamento: ficou sem célula neste ato. A batida continua com o DP.

`app/ponto/portas/celula.py:639`.

**D6 — Mutantes E4B.** Atualizada a âncora de `regen_trava_sem_cobranca`. A alteração mutante continua acrescentando a trava indevida ao caso sem cobrança. Conferidas as âncoras dos dez mutantes que referenciam a porta, todas com ocorrência única. `app/chamados/tests/e4b_c7_mutantes.py:107-163`. Morte efetiva [nao verificado].

**D7 — Ruff.** As nove referências às variáveis do laço foram vinculadas por argumentos default nas três funções apontadas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1409`, `:1421`, `:1428`. Ruff indisponível no ambiente local. Resultado do lint [nao verificado].

**LEI-AKITA.** Origem em `regenerar_celulas_vinculo`, testemunha `esta_desligado`, RED em `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. Juízes novos = 0. Single Source of Truth. `app/ponto/portas/celula.py:140`, `:400-408`.

## RED-CERTO

Os três REDs principais foram escritos antes da cura produtiva. As precondições e os controles foram reforçados durante a construção. Os motivos dos vermelhos foram examinados por leitura. Execução na base [nao verificado].

| Teste novo | Motivo esperado do vermelho na base | [nao verificado]
|---|---|
| `test_RED_regen_sem_cobranca_com_celulas_existentes_nao_trava`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664` | A base adquiria C incondicionalmente. O teste exige reescrita efetiva, zero travas de Empresa e Colaborador, inclusive no horizonte preenchido e nos dias ausentes cujo nascimento é vetado. |
| `test_RED_regen_nascimento_no_horizonte_trava_entrega_e_dono_antes_da_escrita`, mesmo arquivo `:716` | A base adquiria somente C no intervalo exclusivamente futuro. O teste exige E → C antes da reescrita da primeira célula e da criação da ausente no horizonte. Inclui concorrência com o gerador preenchendo essa ausência antes de C. | [nao verificado]
| `test_RED_regen_sem_trava_rele_desligamento_confirmado`, mesmo arquivo `:762` | A base reconhecia o desligamento mediante trava. O teste exige reconhecer o desligamento real confirmado, preservar a célula e adquirir zero travas de E e C. | [nao verificado]

### Testes existentes modificados [nao verificado]

Todos os testes abaixo estão em `app/ponto/tests/test_o50_celula_apos_desligamento.py`.

| Teste | Antes | Depois e motivo | [nao verificado]
|---|---|---|
| `test_MORDE_C5_R_futura_existente_serializa_com_desligamento`, `:1028` | Segunda metade exigia bloqueio do desligamento durante a reescrita pelo calendário. | Reescrita direta de futura existente, com zero travas. A aquisição incondicional tornaria o teste vermelho. | [nao verificado]
| `test_MORDE_ordem_da_escrita_real_sem_preparo_do_atendimento`, `:1057` | Buscava as três consultas com `next()`. | Exige explicitamente a presença das travas e da escrita antes de comparar sua ordem. A retirada da trava pela cobrança viva produz falha de asserção. |
| `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`, `:1113` | Esperava a promessa de nascimento na próxima geração. | Exige o aviso do D5. O texto antigo provoca o vermelho. |
| `test_RED_template_regenera_primeiro_dono_e_adia_o_segundo`, `:1179` | Esperava a mesma promessa em `barrados`. | Exige o aviso do D5, preservando as verificações da regeneração e do adiamento. |
| `test_RED_entrega_e_nascimento_serializados_nas_duas_ordens`, `:1396` | Funções internas capturavam variáveis do laço. | Vincula as nove referências por default. O vermelho correspondente é B023, conforme x_2. |

A exigência de serialização concorrente do nascimento com desligamento e entrega foi preservada nos testes de `app/ponto/tests/test_o50_celula_apos_desligamento.py:988`, `:1396`.

## Mutantes para o Code

Aplicar isoladamente sobre a cura. Os trechos abaixo descrevem as substituições. A morte dos mutantes permanece [nao verificado].

| Regra | Texto antes → texto depois | Teste que deve matar | [nao verificado]
|---|---|---|
| M1 — Suprimir a condição da trava, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if True:` | RED sem cobrança e células existentes, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. |
| M2 — Retirar a condição de cobrança viva, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if ha_nascimento_no_intervalo():` | Controle da ordem da escrita com cobrança viva, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1057`. |
| M3 — Retirar a condição de nascimento, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if tem_cobranca:` | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M4 — Ignorar o horizonte, `app/ponto/portas/celula.py:368`, `:401` | Guardar `ate_original = ate` antes da extensão e trocar `range((ate - desde).days + 1)` por `range((ate_original - desde).days + 1)` na decisão de nascimento. | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M5 — Considerar qualquer ausência como nascimento, `app/ponto/portas/celula.py:403-409` | Conservar `if dia in existentes: continue` e substituir a verificação seguinte por `return True`. | RED dos dias ausentes cujo nascimento é vetado, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. |
| M6 — Suprimir a entrega, `app/ponto/portas/celula.py:416` | Trocar `entrega=True` por `entrega=False` na aquisição do regenerador. | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M7 — Suprimir a releitura sem trava, `app/ponto/portas/celula.py:365` | `ec = reler_vinculo()` → `pass` | RED do desligamento confirmado, `app/ponto/tests/test_o50_celula_apos_desligamento.py:762`. |
| M8 — Usar o dono anterior à trava, `app/ponto/portas/celula.py:417` | `ec = reler_vinculo(donos[dono_id])` → `ec = reler_vinculo(ec.colaborador)` | `test_MORDE_C5_R_rele_sob_C_com_desligamento_real`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:988`. |
| M9 — Conservar a fotografia anterior das células, `app/ponto/portas/celula.py:420` | `_exp, existentes, dias_pos, exp_pos = ler_insumos()` → `_exp, _celulas_relidas, dias_pos, exp_pos = ler_insumos()` | Controle da criação concorrente pelo gerador, `app/ponto/tests/test_o50_celula_apos_desligamento.py:747`. |
| M10 — Conservar a lavra lida antes da trava, `app/ponto/portas/celula.py:420` | `_exp, existentes, dias_pos, exp_pos = ler_insumos()` → `_exp_relida, existentes, dias_pos, _exp_pos_relida = ler_insumos()` | RED da entrega anterior ao nascimento, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1396`. |
| M11 — Restaurar a promessa do cron, `app/ponto/portas/celula.py:639` | `ficou sem célula neste ato. A batida continua com o DP.` → `a célula nasce na próxima geração, pela batida própria` | REDs do aceite e template, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1113`, `:1179`. |

### M12 — Inverter a ordem de aquisição

`app/ponto/portas/celula.py:187-192`.

Antes:

```python
if entrega and not travados:
    for empresa_id in sorted(set(empresas_por_dono.values()) - {None} - entregas_travadas()):
        travar_entrega(empresa_id)
faltam = sorted(set(ids) - travados)
if faltam:
    PerguntaDisputa.trava_na_ordem(faltam)
```

Depois:

```python
faltam = sorted(set(ids) - travados)
if faltam:
    PerguntaDisputa.trava_na_ordem(faltam)
if entrega and not travados:
    for empresa_id in sorted(set(empresas_por_dono.values()) - {None} - entregas_travadas()):
        travar_entrega(empresa_id)
```

Mordida esperada pelo RED do nascimento no horizonte, que compara a ordem das consultas SQL. `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`.

## Módulos para o Code executar

**REDs e quatro selos da volta**

- `ponto.tests.test_o50_celula_apos_desligamento`
- `ponto.tests.test_cadastro_futuro_c3`
- `ponto.tests.test_cadastro_futuro_c5b`
- `escala.tests.test_escala_nao_descreve_c5_sem_banco`
- `ponto.tests.test_e4b_c5_sem_banco`

**Regressões das extrações e composição dos atos**

- `ponto.tests.test_cadastro_futuro_sem_banco`
- `ponto.tests.test_cadastro_futuro_c3_folgas`
- `ponto.tests.test_cadastro_futuro_c5`
- `ponto.tests.test_cadastro_futuro_c5d`
- `ponto.tests.test_cadastro_futuro_c5e`
- `ponto.tests.test_razao_sobra_c15n_sem_banco`
- `ponto.tests.test_resolver_passa_na_frente`
- `ponto.tests.test_ordem_regen_julga_antes_do_dinheiro`
- `escala.tests.test_gerador_folgas`
- `escala.tests.test_o143_batida_sem_vinculo`
- `escala.tests.test_atomicidade_plano_folgas`
- `chamados.tests.test_o199_aceite_de_folga_decide_o_dia`
- `chamados.tests.test_porta_confere_trava_entrega`
- `colaboradores.tests.test_feriado_matriz_p1`

Executar também os mutantes que referenciam `REGEN` em `app/chamados/tests/e4b_c7_mutantes.py:107-163`.

## Achado de escopo

O suplemento de futuras do template possui aquisição própria de C antes da seleção das células, inclusive quando a seleção retorna vazia. Esse comportamento tem selo específico em `app/ponto/tests/test_o50_celula_apos_desligamento.py:776` e sua origem está fora dos sete arquivos autorizados, em `app/ponto/services/cadastro_futuro.py:30-36`.

A cura do D1 alcança a aquisição feita pelo regenerador. O número total de colaboradores travados durante o ato completo de salvar um template permanece [nao verificado].

## Entrega e verificação pendente

Sete arquivos alterados, todos do recorte autorizado. Sintaxe conferida com `python3 -m py_compile`, cache temporário removido e `git diff --check` sem apontamentos.

Execução dos REDs na base, suíte sobre a cura, morte dos mutantes, Ruff, efeitos concorrentes reais e efeitos em produção [nao verificado]. Certificação pelo Code e APROVA-DIFF pelo Opus pendentes. [nao verificado]

## 20/12 05:11 · sessao 7b781cfbcf38 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte Ronald sobre a extensao do D3 aos dois escritores | onde: app/docs/BACKLOG.md:2508

## 1. O que a retenção protege

| Escritor | Comportamento atual | Prova |
|---|---|---|
| Entrada sincronizada | Após fechar o chamado, rejeita a justificativa pendente apontada por ele. | `app/ponto/services/entrada_sincronizada.py:32-47` |
| Triagem da batida | Após fechar a cobrança de entrada ou saída, rejeita a justificativa pendente apontada. | `app/ponto/services/triagem_batida.py:610-626` |
| Porta canônica | Seleciona pendentes pelo ponteiro **ou** pelo `chamado_origem`, elimina duplicatas, relê sob trava e consulta a retenção. | `app/ponto/services/justificativa.py:453-484,572-589` |

A porta protege três situações.

- **`irma_orfa`** — existe pergunta respondida pelo colaborador, ainda sem validação nem materialização. A retenção preserva a decisão humana pendente. `app/chamados/reconciliador.py:442-459`, `app/chamados/models.py:2102-2135`.
- **`justificativa_alheia`** — durante a aprovação de J1 pelo DP, outra justificativa pendente J2 vinculada ao chamado fica protegida da rejeição automática. `app/chamados/reconciliador.py:450-469`.
- **A própria justificativa em aprovação** — fica excluída do universo de rejeição, inclusive quando o portão de retenção é dispensado. `app/ponto/services/justificativa.py:475-477,553-571`.

A porta também preserva uma justificativa compartilhada quando qualquer chamado do lote que a alcança estiver retido. `app/ponto/services/justificativa.py:581-589`.

**Os 78 chamados da sonda correspondem à retenção `irma_orfa`**, por inferência do código. A sonda roda fora do contexto de aprovação e `_APROVANDO` começa com `None`. `x_2_sonda.py:45-54`, `app/chamados/reconciliador.py:429-469`.

### Alcance medido

| Universo potencial | Chamados | Justificativas | Colaboradores |
|---|---:|---:|---:|
| Escrita direta | 265 | 264 | 132 |
| Porta com retenção | 187 | 187 | 97 |
| Divergência | **78** | **77** | **60** |

Fonte: `x_1_sonda.txt:9-18`.

**A sonda mede alcance potencial.** Seleciona chamados vivos, lê vínculos pendentes e calcula conjuntos. A execução ocorre em transação somente leitura. `x_2_sonda.py:22-54,134-142`.

Há uma ressalva importante. Ambos os escritores já consultam guardas de conversa antes do fechamento. O universo dessas guardas inclui perguntas da origem e do destino, pelo mesmo juiz de respostas sem veredito. A sonda não executa esses gates nem verifica se a transição seria aceita. `app/ponto/services/lastro.py:215-237`, `app/ponto/services/triagem_batida.py:596-613`, `app/ponto/supra_juiz.py:688-732,754-759`.

O número de rejeições efetivamente indevidas permanece **[nao verificado]**. O contador de rejeições históricas com a descrição pesquisada retornou zero. `x_1_sonda.txt:19-20`.

## 2. Nos 78, rejeitar ou reter?

**Reter, pela regra vigente da porta, enquanto persistir a condição de retenção.** `app/ponto/services/justificativa.py:581-589`.

O D3 define o universo de justificativas alcançáveis. O BACKLOG registra literalmente:

> toda pendente de origem+ponteiro, D4 fora com contador, fecho cru

`app/docs/BACKLOG.md:853`.

O complemento R7 estabelece a precedência da retenção sobre esse universo:

> retencao = portao, D3 = quem morre com portao aberto

`app/docs/RELATO-ARQUIVO.md:44672`.

O corte está materializado na porta:

> Candidata de chamado RETIDO fica pendente -- inclusive a que outro chamado do lote tambem alcanca (a mais restritiva).

`app/ponto/services/justificativa.py:547-550`.

Portanto, sob o estado fotografado pela sonda, a regra D3/R7 preserva as 77 justificativas divergentes. A aplicação dessa decisão aos dois escritores externos é a questão de escopo ainda aberta. `x_1_sonda.txt:13-18`, `app/docs/BACKLOG.md:2508`.

## 3. A migração já está autorizada por lei?

**A unificação dos escritores é exigida pela L-007. A extensão do comportamento D3 aos dois escritores exige corte específico.** `app/docs/LEIS.md:65`, `app/docs/BACKLOG.md:2508`.

| Lei candidata | Responde? | Fundamento |
|---|---|---|
| L-007 — escritor único | Sim, quanto à arquitetura | Exige um escritor canônico por estado. `app/docs/LEIS.md:65` |
| L-001 e L-002 — origem e autoridade única | Sim, quanto ao local da cura | Fundamentam a centralização do escritor e do predicado. `app/docs/LEIS.md:59-60` |
| D3, D4 e R7 | Sim, dentro do escopo aprovado | Definem candidatos e retenção para a retratação e os dois fechamentos de não-protesto do cartório. `app/docs/BACKLOG.md:853,2435`, `app/docs/RELATO-ARQUIVO.md:44672` |
| L-130 | Parcialmente | Define o que é uma pergunta respondida para todas as finalidades, inclusive retenção. A extensão da rejeição de justificativas fica fora dessa definição. `app/docs/LEIS.md:153` |
| O168 — juiz do veredito | Parcialmente | Protege a conversa sem veredito no pai/destino. Os dois escritores já consultam essa autoridade antes de fechar. `app/docs/CORTES.md:587`, `app/ponto/services/lastro.py:229-237`, `app/ponto/services/triagem_batida.py:605-609` |
| L-020, L-061 e lâmpada | Parcialmente | Fundamentam o julgamento do marco e do fechamento. O destino da justificativa vinculada depende do D3/R7. `app/docs/LEIS.md:71,96`, `app/docs/BACKLOG.md:1890` |
| L-081 — cura mais restritiva | Insuficiente para autorizar a extensão | A própria lei ressalva o caso enquadrado na L-009. `app/docs/LEIS.md:67,110` |
| L-004, L-008 e L-009 | Sim, quanto à necessidade do aval | A rotina é autorizada dentro do escopo literal. A ausência de movimentação financeira não amplia o aval. `app/docs/LEIS.md:62,66-67`, `CLAUDE.md:31-32` |

**Trecho decisivo da L-007:**

> UM ESCRITOR POR ESTADO, NADA EM BRANCO: campo de estado tem 1 escritor canonico + tripwire; acao critica grava usuario, antes/depois e motivo

`app/docs/LEIS.md:65`.

**Trecho decisivo sobre o escopo desta obra:**

> migrar muda universo D3 = aval

`app/docs/BACKLOG.md:2508`.

A pendência é, portanto, o aval de extensão do D3, já expressamente registrado no BACKLOG. `app/docs/BACKLOG.md:2508`.

## 4. Pergunta ao Ronald

**Quando uma batida real encerra a cobrança, a justificativa vinculada deve permanecer pendente se houver resposta do colaborador aguardando decisão do DP?**

- **A — Reter pela porta canônica.** Preserva potencialmente 77 justificativas de **60 pessoas** e deixa o tratamento pendente para o DP.
- **B — Preservar o resultado dos escritores diretos.** Mantém **60 pessoas** potencialmente expostas à rejeição automática dessas 77 justificativas.

Nas duas opções, há zero justificativas divergentes em competência entregue no recorte. Custo financeiro efetivo e quantidade de atos que realmente ocorreriam **[nao verificado]**. `x_1_sonda.txt:13-20`.

## 5. Arquivos da cura, testes e obras em voo [nao verificado]

### Arquivos da cura

| Arquivo | Intervenção proposta |
|---|---|
| `app/ponto/services/entrada_sincronizada.py:32-47` | Substituir a rejeição direta pela porta. |
| `app/ponto/services/triagem_batida.py:610-626` | Substituir a rejeição direta pela porta. |
| `app/ponto/services/justificativa.py:527-589` | Incorporar os chamadores conforme o corte, preservando o motivo e a ordem das travas. |
| `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131` | Ampliar a proteção contra escritores externos. |

A integração deve considerar a transação do fechamento, pois hoje a rejeição direta está depois da chamada à transição, enquanto a porta D3 pressupõe a rejeição dentro da transação do ato. `app/chamados/services/fecho_runtime.py:146-172`, `app/ponto/services/justificativa.py:541-544`.

### Testes que fixam o comportamento atual [nao verificado]

- Retenção de irmã órfã e liberação após consumo das respostas. `app/chamados/tests/test_bug31_irma_orfa.py:90-129`.
- Porta retém a justificativa com irmã órfã e protege J2 durante aprovação de J1. `app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:225-265`.
- D3 alcança justificativa de origem sem ponteiro. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:299-308`.
- Retenção de justificativa alheia ligada somente pela origem. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:32-69`.
- Os fechadores por batida respeitam a guarda de conversa. `app/ponto/tests/test_e4b_c5_sem_banco.py:296-337,392-420`.
- Saída fecha o turno correto e preserva outro turno aberto. `app/ponto/tests/test_selo_saida_fecha_turno_certo.py:85-110`.
- O selo C6 enumera somente os dois leitores originais, deixando os escritores externos fora da cobertura. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`.

Execução dos testes e existência de teste específico que demonstre os dois escritores rejeitando uma justificativa apesar da retenção **[nao verificado]**. [nao verificado]

### Obras em voo

- **DIA-DA-BATIDA-JUIZ-UNICO** — aberta, com `triagem_batida.py` no inventário. `app/docs/BACKLOG.md:1929`, `app/docs/RELATO.md:454`.
- **APP-MENSAGENS-MSG-0** — trabalha em `justificativa.py`, com a fatia de contagem do encerramento em andamento. `app/docs/BACKLOG.md:2708`, `app/docs/RELATO.md:1609,1797`.
- **DP-LOTE-SEM-TRAVA** — obra relacionada à mesma porta, registrada como no ar desde 14/12. `app/docs/BACKLOG.md:2510`.

Sobreposição nos diffs atuais dessas obras e obra simultânea em `entrada_sincronizada.py` **[nao verificado]**.

**Limite da conclusão:** o achado estrutural está demonstrado, assim como a exposição potencial de 60 colaboradores. O dano efetivo permanece [nao verificado]. A extensão do D3 aguarda o corte registrado em `app/docs/BACKLOG.md:2508`.

**Leitura:** duas janelas excederam o teto solicitado da dieta (`app/docs/LEIS.md:1-163` e `app/ponto/services/justificativa.py:453-589`). O hash da cópia não pôde ser conferido independentemente [nao verificado].

## 20/12 05:11 · sessao 1353c77b346a · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e mutantes, rodar suite e encaminhar ao opus | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:90

**Obra DIA-FILA-ABANDONO-COMPETENCIA — volta 1**

Cura e três testes RED construídos. Sintaxe conferida nos dois arquivos. Certificação funcional pendente. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação | Referência |
|---|---|---|
| D1 | Consulta a competência de cada dia e ignora os entregues antes de chamar a porta de ausência. | `app/ponto/management/commands/marcar_abandono_provisorio.py:90` |
| D2 | Removidos `alcancado_antes`, `limite_civil`, `instante_e`, imports e elemento excedente da tupla. | `app/ponto/management/commands/marcar_abandono_provisorio.py:8`, `:68` |
| D3 | Travas de todas as empresas candidatas em ordem crescente, dentro da transação. Dry-run com rollback. | `app/ponto/management/commands/marcar_abandono_provisorio.py:73`, `:122` |
| D4 | Contador atualizado para `Dias em competencia entregue ignorados: N`. | `app/ponto/management/commands/marcar_abandono_provisorio.py:116` |
| D5 | Dicionário local por `(empresa_id, mes, ano)`, consultado sob a trava. | `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `:91` |
| D6 | Expectativas recalculadas pela competência do fato. | `app/ponto/tests/test_abandono_nucleo.py:124`, `:155` |

## 2. RED-CERTO

Testes escritos antes da cura. Os motivos abaixo foram deduzidos pela leitura da BASE. A execução dos REDs permanece [nao verificado]. [nao verificado]

| Teste novo | Motivo esperado do vermelho na BASE | [nao verificado]
|---|---|
| `test_RED_abandono_antigo_em_competencia_entregue_nao_cria` (`app/ponto/tests/test_abandono_nucleo.py:161`) | Entrada em 15/10, candidatos 16, 17 e 18/10. Os três dias escapavam da guarda antiga. A asserção de inexistência de ausências falharia. |
| `test_RED_abandono_antigo_em_competencia_entregue_nao_reabre` (`app/ponto/tests/test_abandono_nucleo.py:173`) | A falta rejeitada de 16/10 chegaria à porta, que a reabriria e gravaria trilha. O teste também exige preservação dos registros existentes e ausência de chamadas à porta. |
| `test_RED_abandono_atravessa_competencias_e_trava_empresas_em_ordem` (`app/ponto/tests/test_abandono_nucleo.py:204`) | A BASE incluiria indevidamente 20/10 na empresa com competência 10 entregue. A outra empresa deve receber os quatro dias. |

A reabertura e sua trilha têm fundamento em `app/ponto/services/ausencia.py:576`, `:1549` e `:1182`.

## 3. Recálculo manual de D6

O corte cadastrado é dia 21 (`app/ponto/tests/test_abandono_nucleo.py:21`). A competência 10 termina em 20/10 e a competência 11 começa em 21/10 (`app/ponto/janelas.py:36`).

| Competências entregues | Execução | Dias candidatos | Ausências esperadas | Ignorados |
|---|---|---|---|---:|
| 10 | 23/10 | 20, 21, 22 | 21, 22 | 1 |
| 10 | 24/10 | 20, 21, 22, 23 | 21, 22, 23 | 1 |
| 10 e 11 | 23/10 | 20, 21, 22 | Nenhuma | 3 |
| 10 e 11 | 24/10 | 20, 21, 22, 23 | Nenhuma | 4 |

- `test_RED_R5_competencia_10_entregue` conserva as datas e o número de ignorados calculados. O vermelho esperado na BASE decorre do rótulo antigo do contador. `app/ponto/tests/test_abandono_nucleo.py:117`.
- `test_RED_R5_competencias_10_e_11_entregues_sob_trava` passa a exigir zero ausências em 24/10, quatro ignorados e uma consulta por competência. O vermelho esperado na BASE é a criação dos dias 21, 22 e 23. `app/ponto/tests/test_abandono_nucleo.py:130`.

**Controle:** sem entrega, o caso diurno continua exigindo as faltas de 20, 21 e 22/10. Expectativa verde antes e depois pela leitura da regra. Execução [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:232`.

## 4. Mutantes para certificação

**D1 — apagar a guarda de entrega** (`app/ponto/management/commands/marcar_abandono_provisorio.py:94`).

Antes:

```python
if entregues[chave]:
```

Depois:

```python
if False:
```

Morte esperada pelos três REDs novos, nas asserções de criação indevida, reabertura e datas permitidas. `app/ponto/tests/test_abandono_nucleo.py:169`, `:197`, `:223`.

**D3 — substituir a aquisição antecipada por aquisição individual** (`app/ponto/management/commands/marcar_abandono_provisorio.py:73`).

Antes:

```python
for empresa_id in sorted({colab.empresa_id for colab, _, _ in abandonos}):
    travar_entrega(empresa_id)

entregues = {}
for colab, data_e, dias_ausente in abandonos:
```

Depois:

```python
entregues = {}
for colab, data_e, dias_ausente in abandonos:
    travar_entrega(colab.empresa_id)
```

Morte esperada pelo teste de duas empresas, que exige a aquisição em ordem crescente e anterior à trava de colaborador. `app/ponto/tests/test_abandono_nucleo.py:225`.

**D5 — apagar a reutilização da consulta** (`app/ponto/management/commands/marcar_abandono_provisorio.py:92`).

Antes:

```python
if chave not in entregues:
```

Depois:

```python
if True:
```

Morte esperada pela exigência de exatamente duas consultas para três dias em duas competências. `app/ponto/tests/test_abandono_nucleo.py:156`.

Execução dos mutantes: [nao verificado].

## 5. LEI-AKITA

LEI-AKITA: origem=app/ponto/management/commands/marcar_abandono_provisorio.py::Command.handle, testemunha=app/folha/export.py::competencia_entregue, RED=app/ponto/tests/test_abandono_nucleo.py, quem-mais-le=app/ponto/tests/test_lost_update_ausencia_c5.py:392/402 e app/ponto/tests/test_lost_update_ausencia_c7.py:91, juizes novos=0, padrao=Single Source of Truth

## 6. Conferência e pendências

- `py_compile` com retorno 0 nos dois arquivos, executado via `runpy` com a gravação de bytecode suprimida para respeitar a proibição de `.pyc`.
- `git diff --check` sem erros.
- Diff restrito aos dois arquivos autorizados.
- Suite, RED executado na BASE, morte dos mutantes, resultado funcional na sombra e certificação do opus: [nao verificado]. [nao verificado]

A entrega segue para certificação pelo Code e pelo opus verificador.

## 20/12 04:56 · sessao 6283535f1ecf · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: medir custo do historico e reforcar selos | onde: app/colaboradores/services/drawer.py:74

O controle passou 198 testes, os três mutantes morreram e a volta informa 20.950 testes sem vermelhos, com Ruff zero. `x_4_placar.txt:1–5`, `x_5_volta.txt:1`. [nao verificado]

## 1. Dias da grade

Exemplo construído com hoje em 10/12/2026 e corte da empresa no dia 21. A janela das duas competências vai de 21/10 a 20/12. `app/ponto/janelas.py:22–45`, `app/colaboradores/services/drawer.py:67–69`.

Considerando vínculos posicionáveis e sem conflito de geradora:

| Cadastro | Base de x_1 | Entrega |
|---|---|---|
| Único, iniciado em 01/11 | 01/11–20/12 | 01/11–20/12 |
| Troca em 05/12 | 05/12–20/12 | 01/11–20/12 |
| Encerrado, vigente de 01/11 a 04/12 | 21/10–20/12 | 01/11–20/12 |
| Exclusivamente futuro, iniciado em 15/12 | 10/12–20/12 | 10/12–20/12 |
| Exclusivamente futuro, iniciado em 21/12 | Sem grade | Sem grade |
| Nenhum dia com dono | Sem grade | Sem grade |

Fontes do comparativo — `app/colaboradores/services/drawer.py:99–134` na base de `x_1_diff.patch`, `app/ponto/services/espelho.py:46–56`, `app/colaboradores/services/drawer.py:130–143`.

A grade inclui todos os dias entre suas extremidades, inclusive lacunas entre vínculos e dias posteriores ao encerramento. Quando todos os donos da janela têm escala personalizada sem blocos, aparece o aviso e `cal` fica vazio. `app/colaboradores/services/calendario.py:719–725`, `:840–885`, `app/colaboradores/services/drawer.py:130–136`.

## 2. Posto de cada batida

| Situação | Posto exibido |
|---|---|
| Batida reclamada por turno | Dono do dia do turno |
| Batida sem turno reclamante | Dono do dia publicado pelo juiz, que nesse caso usa o dia civil | [nao verificado]
| Retratada | Dono do dia publicado após reapresentação pelo juiz | [nao verificado]
| Saída às 07h após entrada às 19h do dia anterior, atravessando troca de vínculo | Posto antigo |
| Ordem de substituição | Posto da ordem, inclusive se faltar dia ou dono |
| Dia sem dono ou PK ausente do mapa, sem ordem | `-` |

`app/ponto/turnos.py:3027–3033`, `:3105–3137`, `app/colaboradores/services/drawer.py:84–91`.

Na base de x_1, todas as marcas sem ordem recebiam o posto do cabeçalho. A entrega separa o posto atual do posto histórico. `app/colaboradores/services/drawer.py:59–65` na base de `x_1_diff.patch`, `app/colaboradores/services/drawer.py:28–38`, `:84–91`.

Os testes verificam inclusive a diferença entre presença de **12h para saída viva** e **0h para saída retratada**, ambas exibindo o posto antigo. `app/colaboradores/tests/test_drawer_caracterizacao.py:172–213`.

## 3. Consultas

Contagem estática das cargas relevantes:

| Operação | Consultas |
|---|---:|
| Vínculo ativo do cabeçalho | 1 |
| Lista de batidas | 1 |
| Carga conjunta dos donos dos dias | 2–3 |
| Cada dia adicional consultado no mapa de vínculos | 0 |
| Cada acesso a `vinculo.tipo_escala` ou `vinculo.posto` | 0 |
| Cada batida exibida | 0 adicionais |

`app/colaboradores/services/drawer.py:28–42`, `:78–91`, `:130`, `app/escala/alimentacao.py:75–80`, `:150–162`, `:362–370`.

`select_related('tipo_escala', 'posto__municipio')` carrega o posto em ambas as consultas de vínculos, inclusive a complementar das geradoras. A ordem de substituição também chega carregada. `app/escala/alimentacao.py:154–160`, `app/colaboradores/services/drawer.py:42`.

A presença de sete dias consulta o histórico apurável uma vez, acrescentando 2–3 consultas de células e vínculos quando existe contexto histórico pertinente. `app/ponto/turnos.py:1875–1879`, `:3158–3224`.

**FILA 1 — Constância da rota inteira.** O calendário tem pelo menos uma consulta de flips por dia com batidas. Contraexemplo: uma grade posicionável com marcas em dois dias paga duas consultas de flips, contra uma em uma grade com marcas em apenas um dia. Esse caminho fica excluído do teste de lote. `app/colaboradores/services/calendario.py:724–734`, `app/ponto/services/flip_batida.py:83–88`, `app/colaboradores/tests/test_drawer_caracterizacao.py:367–405`.

Total SQL efetivamente executado pela rota e diferenças absolutas entre versões não constam do placar. [nao verificado]

## 4. Testes existentes alterados [nao verificado]

- **Ramo invertido retirado.** A base simulava um `piso_visual` posterior ao fim da competência. O piso real é limitado a hoje, que pertence à competência atual. Sua remoção elimina uma caracterização artificial do drawer. `app/colaboradores/tests/test_drawer_caracterizacao.py:97–104` na base de `x_1_diff.patch`, `app/ponto/services/espelho.py:46–56`, `app/ponto/janelas.py:72–75`.
- **Geradora.** O teste agora prova três resultados para o posto no dia da fronteira, ativo, geradora válida e ausência de dono quando a geradora perde vigência. O calendário permanece disponível pelos dias anteriores posicionáveis. `app/colaboradores/tests/test_drawer_caracterizacao.py:281–326`.
- **Lote.** Na volta 2, a comparação passa de duas vigências com duas marcas para duas vigências com duas e seis marcas. Exige igualdade das contagens, uma chamada ao juiz cru e o conjunto completo dos pares da janela. `app/colaboradores/tests/test_drawer_caracterizacao.py:362–412`.

**FILA 2 — Cobertura da seleção dos donos para o aviso.** As três situações do teste da geradora agora esperam calendário disponível. Contraexemplo para reforçar o selo: dois vínculos candidatos sobrepostos durante toda a janela, um personalizado sem blocos que vence em todos os dias e outro posicionável que jamais vence. O resultado correto é aviso ligado e calendário ausente. O teste alterado perdeu a capacidade de distinguir esse caso pela asserção do calendário, embora continue verificando a geradora pelo posto da batida. `app/colaboradores/tests/test_drawer_caracterizacao.py:298–326`, `app/colaboradores/services/drawer.py:130–134`.

O teste de lote também usa um único vínculo. Uma regressão que acrescentasse uma consulta por vínculo distinto poderia sobreviver à comparação. A implementação atual evita essa regressão pela carga conjunta. `app/colaboradores/tests/test_drawer_caracterizacao.py:369–381`, `app/escala/alimentacao.py:150–162`.

## 5. Mordida do RED e dos mutantes

| Execução | Resultado e motivo compatível com o código |
|---|---|
| M1 | 2 falhas. Perde o início histórico na troca e no teste da geradora. `test_drawer_caracterizacao.py:145`, `:317` | [nao verificado]
| M2 | 6 falhas. Troca postos históricos pelo atual, inclusive madrugada, retratada, saída sem turno e dia sem dono. `test_drawer_caracterizacao.py:165`, `:187`, `:210`, `:231`, `:249`, `:319` |
| M3 | 11 falhas. Três comportamentais, relativas à madrugada viva, madrugada retratada e PK ausente do mapa, mais oito selos. `test_drawer_caracterizacao.py:187`, `:210`, `:239` |
| RED | 12 falhas. Oito selos e quatro testes comportamentais relativos à retratada noturna, saída sem turno, lote e marca exterior à competência. `test_drawer_caracterizacao.py:192`, `:215`, `:350–360`, `:404` | [nao verificado]

Placar em `x_4_placar.txt:2–5`. Os sites dos testes da tabela pertencem a `app/colaboradores/tests/test_drawer_caracterizacao.py`.

Os oito selos de M3 e do RED são coerentes com a reintrodução da derivação civil. As catracas verificam ocorrências e números do censo, e os testes sintéticos utilizam a fonte real como base. `app/core/tests/test_medida_turno_do_par.py:480–516`, `:518–550`, `app/ponto/tests/test_contract_no_batida_date.py:431–437`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153–164`.

A correspondência entre os nomes das falhas e os defeitos está confirmada por leitura. A asserção exata que disparou em cada execução é [nao verificado], pois x_4 não contém tracebacks.

## 6. Janela e custo do juiz das marcações cruas

O drawer entrega **03/01/0001 a 30/12/9999**. O pad do juiz amplia a seleção para os limites representáveis de `date`. `app/colaboradores/services/drawer.py:74`, `app/ponto/turnos.py:1848–1861`.

O juiz:

1. Carrega todas as batidas cruas do colaborador.
2. Carrega novamente todo o histórico apurável.
3. Carrega células, vínculos e DNA entre os limites efetivos das marcas históricas.
4. Havendo retratadas, refaz o julgamento sobre cópias reapresentadas.
5. Publica o mapa histórico, do qual o drawer retém as oito PKs exibidas.

`app/ponto/turnos.py:3117–3137`, `:3158–3231`, `app/colaboradores/services/drawer.py:73–75`.

A carga adicional direta custa normalmente 4–5 consultas com histórico vivo e 6–8 quando também há retratadas. O volume de linhas e o processamento crescem com o histórico. `app/ponto/turnos.py:3122–3130`, `:3158–3224`, `app/escala/alimentacao.py:75–80`, `:150–162`.

**FILA 3 — Custo histórico desproporcional à lista.** Contraexemplo analítico: um colaborador com cinco anos de registros, aproximadamente 7.300 marcas em minutos distintos e 1.825 atas completas, pode provocar cerca de 13,3 milhões de iterações do laço de minutos por julgamento, além das ordenações. Uma única retratada permite outro julgamento histórico. Mesmo quando nenhuma marca está listada, a chamada acontece. `app/ponto/turnos.py:1746–1760`, `:3124–3131`, `app/colaboradores/services/drawer.py:73–75`.

Com calendário e retratadas, há ainda uma segunda chamada ao juiz cru pela própria montagem do calendário, caminho preexistente. `app/colaboradores/services/calendario.py:364`, `app/ponto/services/marcacao_exibida.py:13–20`.

Tempo real, memória e impacto em produção [nao verificado].

## 7. Batidas fora das competências e PKs ausentes

Os dias publicados das marcas exteriores entram na consulta de donos, enquanto o aviso e a abertura do calendário usam exclusivamente `vinculos_grade`. O teste correspondente cria uma marca em `fim + 1`, exige seu posto e conserva calendário ausente e aviso desligado. `app/colaboradores/services/drawer.py:76–81`, `:130–143`, `app/colaboradores/tests/test_drawer_caracterizacao.py:337–360`.

Com histórico coerente e datas usuais, nenhuma marca listada perde o dia apenas por estar fora da competência, retratada, sem turno ou sem vínculo. O juiz parte do mapa civil de todas as PKs e sobrepõe os dias dos turnos reclamantes. `app/ponto/turnos.py:3105–3137`, `:3187–3190`.

Uma PK que efetivamente não seja publicada recebe `-`, salvo ordem de substituição. Há teste explícito simulando o mapa vazio. `app/colaboradores/services/drawer.py:86–91`, `app/colaboradores/tests/test_drawer_caracterizacao.py:235–239`.

Quais PKs reais faltam no mapa em produção [nao verificado].

## 8. Classes históricas de reprovação

- **Derivação paralela:** eliminada na fatia. O dia é recebido do juiz das marcas cruas e o dono é recebido de `vinculos_dos_dias`. `app/colaboradores/services/drawer.py:74–87`.
- **Dia civil no lugar do turno:** M3 morre e os testes da madrugada verificam o posto anterior. `x_4_placar.txt:5`, `app/colaboradores/tests/test_drawer_caracterizacao.py:172–213`.
- **Selo sem mordida:** os três mutantes têm falhas comportamentais correspondentes. As lacunas de cobertura restantes estão na FILA 1 e na FILA 2. `x_4_placar.txt:2–5`.
- **Órfão:** a saída de intervalo sem turno reclamante possui teste que verifica o dia publicado e a ausência de PK. A função também tem caminho efetivo da view até o template. `app/colaboradores/tests/test_drawer_caracterizacao.py:215–239`, `app/colaboradores/views.py:3106–3114`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:47–53`.

**Veredito:** nenhum bloqueante funcional demonstrado na fatia. Três achados de fila, referentes a custo e cobertura. A identidade Git da cópia, medições de produção e tracebacks das execuções permanecem [nao verificado].

## 20/12 04:54 · sessao 688f6066ffee · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o caso corrigido, RED-CERTO e mutantes | onde: app/chamados/juizes.py:1664

## D1 — Causa do vermelho

O degrau identificado pela leitura do código é o da célula que absolve. Os valores deduzidos são `cel.veredito='concorde'` e `marcos_pendentes(cel)=[]`, levando ao `return False`. A confirmação desses valores durante a execução permanece [nao verificado]. `app/chamados/juizes.py:1649-1665`.

O caminho que produz esse estado é:

1. A fixture congelava o relógio às 09h locais. O turno das 19h às 07h, com somente a entrada registrada, permanece vivo até as 11h. `app/ponto/tests/test_guarda_f6_dia_julgado.py:96-105`, `app/ponto/turnos.py:1976-1998`.
2. O nascimento do chamado dispara o julgamento da célula. O cartório recebe `turno_encerrado=False`, o que impede a acusação de furo parcial. `app/chamados/signals.py:233-241`, `app/ponto/services/cartorio.py:1731-1738`, `app/ponto/supra_juiz.py:489-501`.
3. Sem protesto nem fio vivo, o veredito derivado é `concorde`. A fábrica de produção abstém-se de emitir a pergunta. `app/escala/models.py:1782-1786`, `app/chamados/services/fabrica_da_celula.py:120-121`.
4. A fixture chamava diretamente `gerar_perguntas_disputa`, que encaminha a pergunta datada à porta de nascimento. Essa porta vincula a célula já julgada, que o C6 lê ao decidir a vitalidade. `app/chamados/services/disputa_emissao.py:469-479`, `app/chamados/models.py:3552-3555,3674-3685`.

## D2 — Cura

Somente o caso da virada passou a usar 12h locais, depois da expiração do turno. Acrescentei a asserção de encerramento pelo juiz existente. O helper recupera a pergunta emitida pelo julgamento e sua disputa real, evitando criar uma segunda disputa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:80-83,243-253`.

## D3 — Asserções

| Asserção | Antes | Depois |
|---|---:|---:|
| Turno encerrado | — | 250 |
| Pergunta datada, destino correto e viva | 83–86 | 88–91 |
| Chamado vivo | 87 | 92 |
| Testemunha `bloqueada_competencia` | 251 | 261 |
| F6 com `data_turno=DIA`, nos dois caminhos | 253, 258 | 263, 268 |
| Zero materializadas | 256 | 266 |
| Sem carimbo de materialização | 260 | 270 |
| Somente a entrada gravada | 261 | 271 |

Todas as linhas da tabela pertencem a `app/ponto/tests/test_guarda_f6_dia_julgado.py`.

Os casos do Resolver conservam o caminho anterior, pelo valor padrão de `pergunta_do_cartorio=False`. Juízes novos = 0. `app/ponto/tests/test_guarda_f6_dia_julgado.py:73-93,328-334`.

## D4 — Produção

O caminho da fábrica contém a guarda esperada contra a emissão sob célula que absolve. O achado deste recorte está na preparação temporal da fixture. Defeito correspondente observado em produção [nao verificado]. `app/chamados/services/fabrica_da_celula.py:120-121`.

## RED-CERTO e mutantes

- **M1 — Restaurar o relógio anterior.** Deve falhar na asserção de turno encerrado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:250`.
- **M2 — Retirar da F6 a proteção do dia julgado.** Substituir `dias = (data_turno, _dloc)` por `dias = (_dloc,)`. Deve falhar na asserção `bloqueada_competencia`, pois dezembro está aberto e novembro deixa de participar da consulta. `app/ponto/janelas.py:108`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:261`.

Morte efetiva dos mutantes e chegada às asserções finais [nao verificado].

## Prova

Sintaxe conferida com o módulo `py_compile`, executado via `runpy` com a gravação de bytecode interceptada para respeitar o wrapper. Retorno 0. `git diff --check` também retornou 0.

Único arquivo alterado — [test_guarda_f6_dia_julgado.py](app/ponto/tests/test_guarda_f6_dia_julgado.py).

Execução com banco, RED-CERTO, suite e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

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

_5435 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
