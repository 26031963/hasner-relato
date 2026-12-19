# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 19:17** · publicado em **19/12/2026 19:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 19:17 · sessao 3d91eb8d0d00 · - · - · origem=Ronald (tmux)

**Achado.** O defeito permanece. O calendário lê o status e o botão pelo D4, mas a palavra continua derivada de `datas_em_aberto`. O espelho/PDF seguem a mesma lista derivada, sem ler D4 na composição do texto. A lei manda substituir essa autoridade. `app/docs/CORTES.md:705`, `app/colaboradores/services/calendario.py:722`, `app/colaboradores/services/calendario.py:834`, `app/ponto/services/espelho.py:329`, `app/ponto/services/espelho.py:1388`.

### Divergências comprováveis

- **Ausência aguardando documento ou decisão.** O calendário omite o parâmetro `pendente` na chamada de `do_dia`, embora já tenha carregado a ausência para cobrança. O espelho puxa essa ausência e passa `pendente`, permitindo que a palavra diferencie quem deve agir. É o leitor que ficou fora dessa migração. `app/colaboradores/services/calendario.py:623`, `app/colaboradores/services/calendario.py:834`, `app/ponto/services/espelho.py:329`, `app/ponto/services/espelho.py:915`, `app/ponto/services/dia_decidido.py:474`.
- **Geometria.** O calendário usa turnos com `ate=agora`, enquanto o espelho consulta `turnos_do_colab` sem esse corte. `app/colaboradores/services/calendario.py:358`, `app/ponto/services/espelho.py:634`.
- **Janela.** O calendário apura até hoje, enquanto o cartão usa período exato até ontem. Para competências passadas idênticas, ambos consultam a mesma contagem mensal gravada. `app/ponto/services/espelho.py:390`, `app/ponto/services/espelho.py:1299`, `app/relatorios/cartao_pela_celula.py:348`.
- **Falta de vários dias.** Ambos repetem os minutos do lançamento inteiro na palavra de cada dia. O caso registrado de 16–19/11 tem 1.920 minutos, quando o rateio diário é 480 minutos. `app/docs/RELATO.md:12825`, `app/ponto/services/dia_decidido.py:543`, `app/ponto/services/dia_decidido.py:615`, `app/folha/export.py:113`.

A distribuição das 79 divergências de 17/12 entre essas causas está [nao verificado]. A regra própria de alimentação dos leitores existe mesmo em períodos passados.

### Leitores

O registro dos nove sítios consta em `app/docs/RELATO.md:12735`. No hash atual:

- `app/api/views.py:1364` copia palavra e veredito publicados pelo espelho.
- `app/ponto/services/espelho.py:301` compõe a palavra e `:1388` aplica a lista derivada.
- `app/ponto/services/dias_em_aberto.py:115` conta o passivo a partir do PDF.
- `app/relatorios/cartao_pela_celula.py:469` escreve a lista e sua contagem.
- `app/relatorios/pdf_espelho.py:490` lê a contagem do topo, `:641` lê a palavra da linha.
- `app/relatorios/furos.py:164` lê status irregular do D4 e `:188` declara que não perguntou a palavra. Esse leitor continua explicitamente sem migração da palavra.
- `app/relatorios/management/commands/diff_pdf_x_espelho.py:80` compara somente cardinalidade das listas, podendo perder a substituição de uma data por outra.

Além deles, o calendário compõe sua própria entrada para `do_dia`, `app/colaboradores/services/calendario.py:834`, e publica o botão por `:900`. A tarefa do dia lê a porta plural da oferta, `app/chamados/services/tarefa_do_dia.py:760`. O placar da folha agrega a contagem, `app/folha/porta_export.py:647`.

**Teste prioritário.** Estender os casos A4 dos dois estados de espera ao calendário e PDF, assertando a frase inteira, com mutantes que omitem `pendente`, trocam as duas esperas ou copiam o texto da fonte. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35`, `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36`, `app/docs/PROMPTS.md:2948`.

A4-PUSH-E-BOTAO-DA-ESPERA é fila de frase do push e formato do lote. O ajuste da entrada `pendente` consome `ABERTAS` e `ESPERA`, já existentes. `app/docs/BACKLOG.md:3485`, `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146`.

## 19/12 19:17 · sessao e1351bd3fc59 · - · - · origem=Ronald (tmux)

**PORTA-CONFERE-TRAVA-C3 — achado confirmado.**

1. **Já faz?** O defeito permanece. `RecusaDaPorta` deriva de `ValueError` (`app/chamados/models.py:1936`). A guarda da porta levanta essa exceção quando `_pend` contém resposta sem veredito (`:2274-2286`). A guarda roda antes da trava (`:2304`) e novamente sob ela (`:2338`). O laço de `encerrar` espera retorno booleano, mas a exceção interrompe as disputas seguintes e a criação da pauta (`app/chamados/services/competencia_trancada.py:221-237`).
2. **Quanto afeta?** A incidência histórica é [nao verificado]. O contorno do fechamento registra o erro em logger e contador em memória (`app/ponto/services/fechamento.py:1794-1799`, `app/core/observ.py:52-93`). Para medir a exposição presente, consultar períodos com `PeriodoFechado.objects.filter(reaberto_em__isnull=True)` e executar `medir(empresa_id, mes, ano)` para cada período. Contar `r['disputas']`, `r['decidir_pelo_dp']` e, nas disputas candidatas, as respostas em `d.respostas_sem_veredito(ignorar_tranca=True)` (`app/ponto/models.py:956-982`, `app/chamados/services/competencia_trancada.py:66-186`, `app/chamados/models.py:2082-2135`). Cruzar a existência de pautas por `ancora_tipo='competencia'`, `ancora_id=f'{empresa_id}:{ano}-{mes:02}'`, `texto__startswith='[TRANCA]'` (`app/pautas/models.py:83-96`, `app/chamados/services/competencia_trancada.py:241-254`). Executar em transação de leitura e verificar previamente a existência do usuário `sistema`, pois o auxiliar usa `get_or_create` (`app/core/utils.py:6-17`).
3. **Cabe na origem?** Sim. A origem é a guarda da porta. Quando `_pend` estiver preenchido e `motivo_pedido == self.FECHOU_COMPETENCIA_TRANCADA`, retornar `[], None, instante_efetivo`, usando o caminho de recusa existente (`app/chamados/models.py:2279-2294,2304-2307,2338-2341`). Preservar a exceção das demais modalidades, conforme o teste de fechamento administrativo (`app/chamados/tests/test_f5_contrato_v1_guarda_sob_trava.py:173-218`).
4. **Depende de juiz em obra?** A alteração proposta opera sobre o resultado já calculado pelo juiz da resposta. C6, C7, C20 e C21 continuam com seus endereços registrados em `app/core/juizes.py:300-315`. A fatia própria está registrada em `app/docs/BACKLOG.md:2140`.

### Produtor real

Uma disputa contém uma pergunta da competência A e uma resposta sem julgamento da competência B, ambas trancadas. A resposta existe, mas a tranca de B a exclui da guarda (`app/chamados/models.py:2127-2135`, `app/chamados/juizes.py:1092-1113`).

Entre a primeira guarda e a aquisição da trava, o [nome] reabre B pela rota real `app/ponto/views.py:1543-1570`, que chama `app/ponto/services/fechamento.py:1803-1819` e grava `reaberto_em`. A autorização referente à competência A continua válida (`app/chamados/models.py:2252-2254`). A nova leitura sob a trava encontra a resposta da irmã. O memo da tranca é renovado pela estampa de aquisição (`app/chamados/juizes.py:1269-1292`).

A resposta original é produzida pela API (`app/api/views.py:2540-2585`), que entra no escritor canônico (`app/chamados/services/disputa_emissao.py:1636-1740`). Outra forma de reaparecimento é o toque humano **Cobrar este dia**, cuja trilha nasce antes do cartório (`app/chamados/services/cobrar_dia.py:32-45`) e é lida pelo juiz (`app/chamados/juizes.py:1210-1221,1378-1458`).

### Testes e mutantes propostos [nao verificado]

- Interpor a reabertura real da competência irmã antes da aquisição da trava de D1. Resultado esperado: D1 fica aberta, sua resposta intacta, D2 fecha e conta, a pauta prevista nasce. Pega o `raise` atual, a perda da guarda sob a trava e o fecho indevido. Aproveitar `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28-45`, `app/chamados/tests/test_porta_confere_trava_c2d.py:123-133` e `app/chamados/tests/test_competencia_trancada.py:140-162`.
- Controle sem mudança concorrente: fecha e conta (`app/chamados/tests/test_porta_confere_trava_c2d.py:91-94`). Pega recusa incondicional.
- Resposta concorrente na modalidade administrativa continua causando recusa explicada. Pega a transformação indiscriminada das exceções em `False` (`app/chamados/tests/test_f5_contrato_v1_guarda_sob_trava.py:200-218`).
- Recusa barata e recusa sob a trava da modalidade competência retornam `False` e `RECUSA_COMPETENCIA`, exercitando a mesma guarda (`app/chamados/models.py:2304-2307,2338-2341`).

Nenhum campo persistente precisa mudar. `recusa_do_fechamento` é atributo em memória da porta (`app/chamados/models.py:2027-2036`). O escritor do estado do fechamento continua no mesmo `save` (`:2390-2402`).

Leis aplicáveis: L-001, L-002, L-003 e L-007 (`app/docs/LEIS.md:59-65`), L-051 (`:94`), L-130 (`:153`), C7 (`app/docs/CORTES.md:478`), C20 (`:570`), decisão específica de recusa sem `except` (`app/docs/RELATO.md:12328`, `app/docs/BACKLOG.md:2140`). Perguntas de lei em aberto para essa cura: **0**.

Trecho indispensável para o construtor (`app/chamados/models.py:2274-2280`):

```python
_pend = self.respostas_sem_veredito(perguntas=perguntas, **corte)
if alvo is not None:
    _pend = [q for q in _pend if q.pk in alvo]
if _pend:
    raise RecusaDaPorta(
```

Inserir a recusa específica de competência antes desse `raise`, seguindo o retorno já consumido em `app/chamados/models.py:2338-2341`:

```python
vivas, motivo, instante_efetivo = _guardas(relogio_do_fecho)
if motivo is None:
    self.recusa_do_fechamento = self.RECUSA_COMPETENCIA
    return False
```

Leitura concluída. Testes executados e valores de produção [nao verificado]. [nao verificado]

## 19/12 19:16 · sessao 657b9160ec87 · - · - · origem=Ronald (tmux)

### Leis que respondem

- L-001: curar na origem. `app/docs/LEIS.md:59`.
- L-002: consultar a autoridade existente. `app/docs/LEIS.md:60`.
- L-051: nenhuma pergunta nova recebe via `competencia_trancada`. `app/docs/LEIS.md:94`.
- L-099: defeito estrutural é do sistema. `app/docs/LEIS.md:124`.
- L-110: escrever casos com resultados previstos pela regra. `app/docs/LEIS.md:138`.
- L-123: curar a classe pelo padrão declarado. `app/docs/LEIS.md:146`.
- L-130: resposta válida exige instante e texto. `app/docs/LEIS.md:153`.
- C7: disputa fecha quando C6 está vazio e nenhuma resposta aguarda veredito. `app/chamados/models.py:2151-2152`.
- E1-ORDEM-POR-TRANSACAO: trava do colaborador precede escrita de disputa, chamado e pergunta. `app/chamados/services/trava_do_colaborador.py:92-108`.

**Perguntas de lei pendentes: 0** no recorte temporal e da recusa C3. O aval já determina C3 sem `except`. `app/docs/BACKLOG.md:2140`; `app/docs/PROMPTS.md:3062`.

### Dependências

- Push: corrigir a ordem do envio na origem independe de juiz novo. A4 muda a frase na origem, `app/docs/BACKLOG.md:3485`.
- C3: reutilizar C7 e C20, sem mudar seu predicado. `app/chamados/models.py:2114-2146`; `app/chamados/juizes.py:1092-1112`.
- COMPETENCIA-PAGA-UM-JUIZ trata outra pergunta. Trancada é `PeriodoFechado` sem reabertura, paga é outro marco. `app/ponto/services/fechamento.py:1835-1851`; `app/docs/BACKLOG.md:2546`.
- A vitalidade consome a célula e o fato do marco. Mudanças a montante influenciam seus resultados, mas a cura C3 não demanda reimplementar essas autoridades. `app/chamados/juizes.py:1595-1675`.
- ROTULO-APLICADA altera testemunha do carimbo de materialização. C3 consulta o carimbo existente pela leitura composta. `app/docs/BACKLOG.md:2520`; `app/chamados/services/materializacao.py:948-976`; `app/chamados/models.py:2127-2134`.

### Ressalva de desenho

`on_commit` elimina o envio associado a um rollback, conforme a semântica documentada em `app/chamados/services/trava_do_colaborador.py:33-39`. Entretanto, a fatia registrada expressamente pede migration, e o padrão Transactional Outbox prevê evento durável e consumidor idempotente. `app/docs/BACKLOG.md:2248`; `app/docs/PLANO-PADROES.md:10,15-21`; `app/docs/CORTES.md:557`.

O carimbo de escalonamento DP tem semântica de recibo, exigindo que o envio preceda a gravação. `app/chamados/models.py:649-653`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-141`. O `push_dp` atualmente descarta os resultados individuais, `app/chamados/push_utils.py:64-86`. A mudança para envio assíncrono deve preservar essa relação.

## 19/12 19:15 · sessao 224fa6d3d3a0 · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: achado 4 | proximo: Code executar RED-CERTO e homologar a suite | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:335

## Entrega

Diff entregue na cópia em dois arquivos.

- [views.py](/home/ronald/wt-codex-bo-rotulo-fila-do-verif-c6-190800/app/chamados/views.py:1436) — cinco inserções e uma remoção.
- [test_reabrir_recusado_nao_mostra_o_fio.py](/home/ronald/wt-codex-bo-rotulo-fila-do-verif-c6-190800/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:1) — novo teste com 215 linhas. [nao verificado]

## Decisões

- **D1.** `_is_gestor` exigido antes da busca do chamado, com a recusa e o destino solicitados. `app/chamados/views.py:1436-1441`.
- **D2.** Preservada a guarda contextual, usando `resposta_acao` na recusa de permissão. As recusas operacionais continuam por `_responder`. `app/chamados/views.py:1443-1466`.
- **D3.** Reutilizados os juízes existentes. `app/chamados/utils.py:52-72`, `app/chamados/views.py:1436,1452-1456`.
- **D4.** Os oito casos foram escritos para HX e nativo, incluindo formulário válido, fotografia dos registros, verificação dos textos sigilosos, reabertura autorizada e inexistência do chamado. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:29-215`. Resultado funcional [nao verificado].

## D5. Testes existentes afetados [nao verificado]

Quatro falhas previstas por leitura:

| Teste | Motivo | [nao verificado]
|---|---|
| `test_saida_noturna_c45_sem_banco.py:446` | Espera sucesso na linha 455. O ambiente sintético não fornece `_is_gestor` (linha 335). |
| `test_saida_noturna_c45_sem_banco.py:498` | Espera sucesso na linha 508, com o mesmo ambiente sintético. |
| `test_saida_noturna_c45_sem_banco.py:430` | Chama a porta na linha 438, com o mesmo ambiente sintético. |
| `test_f5_v5_guarda_sob_trava.py:53` | A fixture cria usuário comum (`cortes_f2_f9_apoio.py:63`), eleva somente `is_superuser` (linha 56) e espera alcançar a trava (linha 69). |

Todos os caminhos da tabela ficam sob `app/chamados/tests/`. Falhas em execução [nao verificado]. Os testes existentes permanecem intactos. [nao verificado]

## Mutantes

Os três passaram individualmente em `git apply --check --recount --unidiff-zero`. Sua morte em execução depende da homologação pelo Code.

### M1 — remover a guarda `_is_gestor`

RED esperado nos testes HX e nativo, pois o colaborador sem departamento passa pelo juiz contextual e apresenta formulário válido. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:44-51,106-124,188-202`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1436,3 +1435,0 @@
-    if not _is_gestor(request.user):
-        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                             redirect_url=reverse('chamados:meu_atendimento'))
```

### M2 — voltar a entregar o fio na recusa contextual

RED esperado no subcaso gestor de outra área sem `gerir_chamados`, em ambos os envelopes. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:126-133,188-202`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1455,2 +1455,1 @@
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
+            return _responder('erro', 'Sem permissao para reabrir.')
```

### M3 — buscar o chamado antes da guarda

RED esperado em `test_chamado_inexistente_e_existente_tem_mesma_recusa`, pelo 404 antecipado. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:204-215`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1436,6 +1436,6 @@
-    if not _is_gestor(request.user):
-        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                             redirect_url=reverse('chamados:meu_atendimento'))
     if request.method != 'POST':
         return redirect('chamados:detalhe_local', chamado_id=chamado_id)
     chamado = get_object_or_404(ChamadoColaborador, pk=chamado_id)
+    if not _is_gestor(request.user):
+        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
+                             redirect_url=reverse('chamados:meu_atendimento'))
```

## Verificação

- `python3 -m py_compile` dos dois arquivos retornou **0**, com cache temporário removido.
- `git diff --check` sem apontamentos.
- Suíte, RED e execução dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 19/12 19:08 · sessao c95c4d7825ed · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar R18 e certificar RED/mutantes | onde: bin/tests/test_suite_impacto_host_mundo.sh:38

Cura construída nos nove arquivos autorizados. O [r.md](/tmp/tmp.wYbvKGsP2S/r.md) contém o relato completo e os 13 mutantes.

## Decisões

- **D1** — Verde condicionado à declaração final da porta. R11 cobre TERM nas quatro portas e R12 cobre as saídas legítimas, inclusive a consulta `--quem` sob a subporta da suite. `bin/registro_job.py:728`, `bin/tests/test_registro_job.sh:420`, `bin/tests/test_registro_job.sh:432`.
- **D2** — Falha de anotação conserva o bruto nulo. `bin/registro_job.py:351`, `bin/tests/test_registro_job.sh:479`.
- **D3** — ACORDA verifica a importação e, diante da falha, executa diretamente o lançador. `bin/acorda.py:202`, `bin/tests/test_registro_job.sh:496`.
- **D4** — Abertura perdida acrescenta uma linha e entra na medida de DESCOBERTO. `bin/registro_job.py:74`, `bin/registro_job.py:662`, `bin/tests/test_registro_job.sh:535`.
- **D5** — Cobertura individual por tentativa e janela temporal da etapa. A última linha do lançador tem limite superior aberto. `bin/registro_job.py:536`, `bin/registro_job.py:587`, `bin/tests/test_registro_job.sh:552`.
- **D6** — Obra do pai transmitida por `REGISTRO_JOB_OBRA`, preservando `CODEX_OBRA`. `bin/volta_intermediaria.sh:42`, `bin/suite_impacto_host.sh:26`, `bin/tests/test_registro_job.sh:587`.
- **D7** — Prova de montagem condiciona as exigências do registro à presença do módulo. `bin/tests/test_suite_impacto_host_mundo.sh:113`, `bin/tests/test_registro_job.sh:606`.
- **D8** — Cópia dos módulos por `BIN.glob('*.py')`. A expressão da JUIZ-FECHADA encontrou conjunto vazio nos três selos alterados. `bin/tests/test_suite_impacto.py:118`, `bin/codex_pergunta.sh:344`.
- **D9** — Recuperação, prazo e campos de recursos preservados. `bin/registro_job.py:38`, `bin/registro_job.py:269`, `bin/registro_job.py:365`.
- **D10** — R11–R18 acrescentados, preservando R1–R10. `bin/tests/test_registro_job.sh:617`.

## Prova local

- `bash -n`, `py_compile` e `git diff --check` concluídos com rc 0. [nao verificado pelo Code]
- R1–R17 passaram no selo `test_registro_job.sh`. R16 passou também isoladamente após o ajuste da última linha. `bin/tests/test_registro_job.sh:552`.
- R18 bloqueado pelo sistema de arquivos somente para leitura ao criar `/tmp/selos-worktree.XXXXXX`. A montagem permanece por verificar. `bin/tests/test_suite_impacto_host_mundo.sh:38`.

## Mutantes

Todos os blocos abaixo passaram por `git apply --check --recount --unidiff-zero`. A execução e certificação dos mutantes cabem ao Code. [nao verificado]

**R11 — Suite.** Declaração incondicional permite o falso verde após TERM. `bin/suite.sh:45`.

```diff
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -45 +45 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Volta.** Declaração incondicional. `bin/volta_intermediaria.sh:22`.

```diff
--- a/bin/volta_intermediaria.sh
+++ b/bin/volta_intermediaria.sh
@@ -22 +22 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Host.** Declaração incondicional. `bin/suite_impacto_host.sh:21`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -21 +21 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Sombra.** Declaração incondicional. `bin/sombra.sh:71`.

```diff
--- a/bin/sombra.sh
+++ b/bin/sombra.sh
@@ -71 +71 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R12.** Retira a declaração do seco legítimo. `bin/suite.sh:396`.

```diff
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -396 +395,0 @@
-  _JOB_DECISAO=(--decidido)
```

**R13.** Restaura o preenchimento do bruto pelo rc traduzido. `bin/registro_job.py:351`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -351 +351 @@
-            rc_executor = dados.get('rc_executor')
+            rc_executor = dados.get('rc_executor', rc_job)
```

**R14.** Seleciona o intermediário pela existência do arquivo. `bin/acorda.py:202`.

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -201,9 +201 @@
-    try:
-        spec = importlib.util.spec_from_file_location('registro_job', modulo)
-        registro = importlib.util.module_from_spec(spec)
-        spec.loader.exec_module(registro)
-        if not callable(registro.main):
-            raise ValueError('modulo sem porta')
-    except (Exception, SystemExit):
-        print('registro_job: modulo indisponivel', file=sys.stderr)
-    else:
+    if modulo.is_file():
@@ -213,0 +206,2 @@
+    else:
+        print('registro_job: modulo indisponivel', file=sys.stderr)
```

**R15 — Porta.** Elimina a linha de abertura perdida. `bin/registro_job.py:403`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -403 +403 @@
-        _abertura_perdida(raiz, obra, tipo, erro)
+        avisa(erro)
```

**R15 — Executor.** Elimina a linha de reserva perdida. `bin/registro_job.py:436`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -436 +436 @@
-        _abertura_perdida(raiz, obra, tipo, erro)
+        avisa(erro)
```

**R16 — Disparo.** Restaura a reutilização do registro anterior. `bin/registro_job.py:587`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -587,9 +587,3 @@
-            candidatos = sorted(j['reservado_em'] for j in registros if j.get('insumo') == lanca)
-            i = 0
-            for k, (instante, n) in enumerate(linhas):
-                limite = linhas[k + 1][0] + 1 if k + 1 < len(linhas) else float('inf')
-                while i < len(candidatos) and candidatos[i] < instante:
-                    i += 1
-                if i < len(candidatos) and candidatos[i] <= limite:
-                    i += 1
-                else:
+            for instante, n in linhas:
+                if not any(j.get('insumo') == lanca and j['reservado_em'] <= instante + 1
+                           for j in registros):
```

**R16 — Etapa.** Elimina a janela temporal da cobertura. `bin/registro_job.py:537`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -537 +537 @@
-        return any(durante(j, instante) and any(
+        return any(any(
```

**R17.** Restaura a obra do ambiente original no filho. `bin/suite_impacto_host.sh:26`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -26 +26 @@
-_JOB_OBRA="${REGISTRO_JOB_OBRA:-${CODEX_OBRA:-avulsa}}"
+_JOB_OBRA="${CODEX_OBRA:-avulsa}"
```

**R18.** Torna obrigatória a cópia do módulo na candidata antiga. `bin/tests/test_suite_impacto_host_mundo.sh:113`.

```diff
--- a/bin/tests/test_suite_impacto_host_mundo.sh
+++ b/bin/tests/test_suite_impacto_host_mundo.sh
@@ -113,4 +113,2 @@
-    if [[ -e $registro_job || -L $registro_job ]]; then
-        cp -- "$registro_job" "$dir/registro_job.py" || exit 1
-        tem_registro=1
-    fi
+    cp -- "$registro_job" "$dir/registro_job.py" || exit 1
+    tem_registro=1
```

**Pendente:** execução de R18, certificação RED-CERTO pelo Code e verificação pelo opus. [nao verificado]

## 19/12 19:05 · sessao 300d7995536b · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, M1, M2 e suite | onde: app/chamados/views.py:1453

Construção entregue, com sintaxe conferida. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

[Diff completo da cura e dos testes](/tmp/tmp.p26vB4Ods3/cura.diff) [nao verificado]

## Decisões

- **D1.** A recusa utiliza `resposta_acao`, com a frase original, HTTP 204 e toast em HTMX. `app/chamados/views.py:1453`, `app/core/respostas.py:167`.
- **D2.** O destino nativo é Meu Atendimento. O detalhe alheio devolveria 404. Meu Atendimento busca o colaborador da sessão e encaminha usuários sem vínculo ao dashboard. `app/chamados/views.py:397-400,594-603,1454`.
- **D3.** A guarda antecede a busca da disputa. As demais recusas conservam `_responder`. `app/chamados/views.py:1441-1464`.
- **D4.** Preservados `tem_acao` e `pode_agir_chamado`. Juízes novos = 0. `app/chamados/views.py:1450-1452`.
- **D5.** Cobertos os cinco cenários pedidos, incluindo textos exclusivos, fotografia da disputa, perguntas e decisões, formulário completo e incompleto. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:18-141`.

## D6 — Censo de leitores

Na leitura estática, não encontrei outra view com retorno de fio, pergunta ou resposta de terceiro sem guarda.

| Leitor | Quem alcança |
|---|---|
| Fio e modal | Gestores. `app/chamados/views.py:697,907` |
| Detalhe e cartões de perguntas | Titular ou gestor no detalhe, gestor nos atos sobre perguntas. `app/chamados/views.py:397,516,539,557` |
| Mensagem rápida e arquivo geral | Quem tem `gerir_chamados`. `app/chamados/views.py:1002`, `app/chamados/views_arquivar.py:170` |
| Disputas administrativas | Administrador. `app/chamados/views_disputa_admin.py:38,56,64` |
| Prévia de validação em lote | Gestor autorizado na área. `app/chamados/views_cobrar.py:356-386` |

**Limite preservado por D4.** O juiz existente permite agir a usuários sem departamento declarado. A fixture de recusa usa um colaborador vinculado ao Financeiro, sem permissões de ação, para exercitar a recusa efetiva. `app/chamados/utils.py:59-72`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:32-49`.

## Mutantes

### M1 — Restaurar o envelope que expõe o fio

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1453,2 +1453,1 @@
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
+            return _responder('erro', 'Sem permissao para reabrir.')
```

RED esperado:

- HTMX recebe 200 com o modal, em vez de 204.
- POST nativo volta ao detalhe alheio, que responde 404.

Testes correspondentes em `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:62,94`.

### M2 — Remover integralmente a guarda

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1450,5 +1449,0 @@
-    from colaboradores.mixins import tem_acao
-    if not tem_acao(request.user, 'gerir_chamados'):  # J3 classe-2 20/07
-        if not pode_agir_chamado(request.user, chamado):
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
```

RED esperado nos mesmos dois testes. Com anúncio incompleto, a requisição alcança a recusa de formulário, que renderiza o fio em HTMX e redireciona ao detalhe no POST nativo. `app/chamados/views.py:1441-1448,1462-1464`.

## Conferências executadas

- `python3 -m py_compile` dos dois arquivos, rc 0.
- `git apply --check --recount --unidiff-zero` para ambos os mutantes, rc 0.
- Alterações restritas aos dois arquivos autorizados.

Suite, RED efetivo e certificação dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 19/12 18:56 · sessao dc00349f9f75 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e M7 | onde: app/chamados/tests/e3_lu3_apoio.py:120

### Decisões

- **D1.** Os três dublês carregam `tipos_fora_da_ordem` pelo extrator da função real, antes da troca em `sys.modules` e sem ORM. `app/chamados/tests/e4_apoio.py:14`, `app/ponto/services/flip_batida.py:10`.
- **D2.** Preservados os três valores de `flips_de`. Nenhum assert, teste ou código de produção alterado. `app/chamados/tests/e3_lu3_apoio.py:118`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:667`, `app/chamados/tests/test_e3_r3_c11_sem_banco.py:107`.
- **D3.** Nenhum dublê adicional encontrado que alcance o calendário. O de C10 exercita `flip_automatico.handle`, com `flip_tipo` e `texto_desvio` dublados. `app/ponto/tests/test_dia_batida_leitores_c10.py:140`, `app/ponto/management/commands/flip_automatico.py:67`.
- **D4.** Os 29 vermelhos têm explicação compatível com a ausência da função no dublê. Os cinco grupos abaixo totalizam 29 ocorrências. Confirmação por execução [nao verificado].

| Grupo | Ocorrências | Caminho |
|---|---:|---|
| Razão sobra C11 | 8 | `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:62` |
| Grade F1a | 6 | `app/ponto/tests/test_resolver_f1a_grade.py:174` |
| LU3 | 8 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:792` |
| Matriz Resolver | 5 | `app/ponto/tests/test_resolver_passa_na_frente.py:382` |
| Calendário direto | 2 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:671`, `app/chamados/tests/test_e3_r3_c11_sem_banco.py:113` |

### Prova

- `python3 -m py_compile` retornou 0 nos três arquivos, com cache temporário removido.
- `git diff --check` retornou 0.
- Suite e execução do mutante reservadas ao Code [nao verificado]. [nao verificado]

### M7

Remove `tipos_fora_da_ordem` do dublê compartilhado. O teste esperado para matar M7 é `ResolverGradeTest.test_RED_resolver_dia_oculta_validar_com_pendencia_admin`, por `ImportError` em `app/colaboradores/services/calendario.py:301`. `app/ponto/tests/test_resolver_f1a_grade.py:221`.

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`.

```diff
diff --git a/app/chamados/tests/e3_lu3_apoio.py b/app/chamados/tests/e3_lu3_apoio.py
--- a/app/chamados/tests/e3_lu3_apoio.py
+++ b/app/chamados/tests/e3_lu3_apoio.py
@@ -118,3 +118,1 @@
-        'ponto.services.flip_batida': dict(
-            flips_de=lambda *a: {},
-            tipos_fora_da_ordem=funcao('ponto/services/flip_batida.py', 'tipos_fora_da_ordem')),
+        'ponto.services.flip_batida': dict(flips_de=lambda *a: {}),
```

### Diff da cura

```patch
diff --git a/app/chamados/tests/e3_lu3_apoio.py b/app/chamados/tests/e3_lu3_apoio.py
--- a/app/chamados/tests/e3_lu3_apoio.py
+++ b/app/chamados/tests/e3_lu3_apoio.py
@@ -115,7 +115,9 @@
     pontas_fora = Mock(return_value=[])
     mods = {
         'django.utils': dict(timezone=relogio),
-        'ponto.services.flip_batida': dict(flips_de=lambda *a: {}),
+        'ponto.services.flip_batida': dict(
+            flips_de=lambda *a: {},
+            tipos_fora_da_ordem=funcao('ponto/services/flip_batida.py', 'tipos_fora_da_ordem')),
         'ponto.janelas': dict(janela_fechamento=lambda *a: (dia, dia),
                              janela_atual=lambda *a: (agora.date(), agora.date())),
         'ponto.turnos': dict(CargaDaJanela=carregar,
diff --git a/app/chamados/tests/test_e3_degrau_dono_e_porta.py b/app/chamados/tests/test_e3_degrau_dono_e_porta.py
--- a/app/chamados/tests/test_e3_degrau_dono_e_porta.py
+++ b/app/chamados/tests/test_e3_degrau_dono_e_porta.py
@@ -663,7 +663,11 @@
         env = {'timezone': relogio}
         exec(compile(ast.Module(body=[instante, ctx], type_ignores=[]), 'contexto_real', 'exec'), env)
         contexto = env['contexto_calendario']
-        with patch.dict(sys.modules, {'ponto.services.flip_batida': modulo('ponto.services.flip_batida', flips_de=None)}):
+        with patch.dict(sys.modules, {
+            'ponto.services.flip_batida': modulo(
+                'ponto.services.flip_batida', flips_de=None,
+                tipos_fora_da_ordem=funcao('ponto/services/flip_batida.py', 'tipos_fora_da_ordem')),
+        }):
             hoje = contexto(None, {}, agora=AGORA)
             relogio.now.assert_not_called()
             relogio.localtime.assert_called_once_with(AGORA)
diff --git a/app/chamados/tests/test_e3_r3_c11_sem_banco.py b/app/chamados/tests/test_e3_r3_c11_sem_banco.py
--- a/app/chamados/tests/test_e3_r3_c11_sem_banco.py
+++ b/app/chamados/tests/test_e3_r3_c11_sem_banco.py
@@ -104,7 +104,9 @@
                    timezone=N(localtime=lambda x: x),
                    mes_ou=lambda v, d: int(v or d), ano_ou=lambda v, d: int(v or d))
         with patch.dict(sys.modules, {
-            'ponto.services.flip_batida': modulo('ponto.services.flip_batida', flips_de=Mock()),
+            'ponto.services.flip_batida': modulo(
+                'ponto.services.flip_batida', flips_de=Mock(),
+                tipos_fora_da_ordem=funcao('ponto/services/flip_batida.py', 'tipos_fora_da_ordem')),
             'ponto.janelas': modulo('ponto.janelas', janela_fechamento=lambda *a: (D1, D2)),
         }):
             exec(compile(ast.Module(body=[instante, no], type_ignores=[]), 'calendario.py', 'exec'), env)
```

## 19/12 18:53 · sessao a4b22bc245c3 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar a conferencia e seguir a fila | onde: bin/suite.sh:827

## DIVERGENCIA

Nenhuma comprovada. A liberação da trava após a bateria de host é compatível com a rota de execução das suites. `bin/suite.sh:821-827`, `bin/suite.sh:886-896`.

## 1. Conferência dos fatos

- **Obra correta.** A ESMERIL-DA-FABRICA tem a fatia de registro do job aberta e integra a ORDEM VIVA. `app/docs/BACKLOG.md:2985`, `app/docs/BACKLOG.md:9`.
- **Selo e teto corretos.** O `test_censo_antes_da_vaga.sh` tem teto próprio de 420 s, enquanto o padrão é 300 s. Há teste específico dessa exceção. `bin/suite_impacto_host.sh:18-27`, `bin/tests/test_suite_impacto.py:957-971`.
- **Horários corroborados.** Largada às 16:40, bateria verde às 17:37, liberação da trava às 18:09:44 e término verde às 18:39. `x_2_registros.txt`, RELATO:1757,1829,1850. [nao verificado]
- **Substituição do aval anterior registrada.** O 1625 consta como substituído integralmente pelo V2-1810. `x_2_registros.txt`, RELATO:17079,17082.

## 2. Conferência das leis

| Lei | Resultado |
|---|---|
| UM RUN POR BANCO | Respeitada. A suite remota encerra pela rota da pista. A execução na VM continua obrigada a adquirir a trava. `CLAUDE.md:142-145`, `bin/suite.sh:827`, `bin/suite.sh:886-896`. |
| PRINCIPIO 7b | Compatível. Todos os portões de pouso continuam exigíveis. `CLAUDE.md:162-174`. | [nao verificado]
| PARADA 2 | O aval preserva a execução dos testes, sem pedir ato sujeito a `!`. `CLAUDE.md:189-192`. | [nao verificado]
| PARADA 3 | A fila independente pode prosseguir. `CLAUDE.md:193-203`. |
| PARADA 4 | A liberação da VM é compatível com a restrição do B3 ao merge de mão única. `.claude/skills/paradas-e-avais/SKILL.md:20-28`. |
| PARADA 5 | A organização dos lançamentos é decisão técnica prevista. `.claude/skills/paradas-e-avais/SKILL.md:40-46`. |
| LEI-AKITA | A cura das montagens atende ao princípio de corrigir o bug no caminho e tem contraprovas relatadas. `CLAUDE.md:22-25`, `x_2_registros.txt`, RELATO:1754,1757. |
| L-117 | O aval aplica regras operacionais existentes, sem propor nova lei numerada. `app/docs/LEIS.md:140`. |

## 3. Cumprido segundo o recorte

- **Item 1:** bateria de 143 selos verdes, trava liberada às 18:09:44, volta preservada na pista3 e fila retomada. Lançadores da a11, p5, c9 e cl1 ajustados. `x_2_registros.txt`, RELATO:1829.
- **Item 2:** a11 corrigiu a montagem do selo do mundo, a12 corrigiu o `setUp` do teste de impacto. Foram relatados 88 testes verdes e contraprovas sem o registro do job. `x_2_registros.txt`, RELATO:1754,1757. [nao verificado]
- **Volta concluída:** rc=0, seguido da abertura de verif_a11 e inteira_a11. `x_2_registros.txt`, RELATO:1850.

## NOTA

- O início exato da execução na pista3 às 18:05, o VERRUN das 18:06 e a lista de suites efetivamente aguardando a trava estão [nao verificado].
- `--na-vez` pertence ao `suite.sh`. A trava recebe esse comando como argumento depois de `--`. Trata-se de imprecisão na descrição operacional do aval. `bin/trava_teste.sh:25-31`, `bin/suite.sh:888-889`.
- As duas correções de montagem ainda não aparecem na cópia fornecida. Os sítios originais são confirmados pelo código, e as curas são relatadas no recorte de outra árvore. `bin/tests/test_suite_impacto_host_mundo.sh:170`, `bin/tests/test_suite_impacto.py:112-116`, `x_2_registros.txt`, RELATO:1757.
- A exclusividade nas próximas baterias permanece [nao verificado]. O lançador fornecido tem a linha de liberação truncada. `x_2_registros.txt`, trecho da trava:11.
- O verde da bateria exclusiva não comprova o PRONTO da SELOS-LENTOS-CENSO-300, que exige medição sob carga normal da fábrica. `app/docs/CORTES.md:801`.
- A conferência do aval anterior ocorreu depois da abertura do construtor a11, desvio já registrado no próprio relato. `x_2_registros.txt`, RELATO:1753. O recibo formal da conferência do V2 está [nao verificado].
- O custo incremental zero está [nao verificado]. O ganho operacional de liberar a fila enquanto a a11 continuava na pista foi registrado. `x_2_registros.txt`, RELATO:1829,1850.

## 19/12 18:51 · sessao 5774b6b39edf · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/views.py:2918

### Decisões

- **D1.** O lote passou a exigir `tem_acao(request.user, 'ver_painel_situacional')`, com a mesma recusa 403 da tela mãe. (app/colaboradores/views.py:2918)
- **D2.** O diff altera exclusivamente a guarda de acesso e sua mensagem. (app/colaboradores/views.py:2918)
- **D3.** O teste novo cobre os quatro casos exigidos pelas rotas reais, com uma linha de colaborador em operação. (app/colaboradores/tests/test_lote_situacional_exige_acao.py:46)
- Os dois selos existentes já utilizam superusuários, autorizados pelo juiz. Suas fixtures e asserts foram preservados. (app/colaboradores/tests/test_selo_lotes_x_paginador.py:38, app/core/tests/test_selo_placar_situacional.py:159, app/colaboradores/mixins.py:328)

### Mutantes

**M1 — Restaurar a guarda antiga.** RED esperado nos dois testes novos: staff sem ação recebe 200 e leitor autorizado sem staff recebe 403 no lote. (app/colaboradores/tests/test_lote_situacional_exige_acao.py:55,66) [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2918,3 +2918,3 @@
-    if not tem_acao(request.user, 'ver_painel_situacional'):
+    if not (request.user.is_superuser or request.user.is_staff):
         from django.http import HttpResponseForbidden
-        return HttpResponseForbidden('Acesso restrito a TI / Supervisao / Superuser.')
+        return HttpResponseForbidden('Acesso restrito.')
```

**M2 — Suprimir a guarda RBAC.** O teste `test_lote_recusa_staff_sem_acao_e_redireciona_anonimo` deve matar o mutante ao exigir 403 do staff. (app/colaboradores/tests/test_lote_situacional_exige_acao.py:55) [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2918,4 +2917,0 @@
-    if not tem_acao(request.user, 'ver_painel_situacional'):
-        from django.http import HttpResponseForbidden
-        return HttpResponseForbidden('Acesso restrito a TI / Supervisao / Superuser.')
-
```

### Prova

- `py_compile` aprovado nos quatro arquivos indicados, com a gravação de bytecode interceptada.
- `git diff --check` sem apontamentos.
- Ambos os mutantes aprovados em `git apply --check --recount --unidiff-zero`, a partir da raiz.

RED, execução dos mutantes, suite e certificação pendentes do Code e do opus verificador. [nao verificado] [nao verificado]

## 19/12 18:50 · sessao 89638efd32b2 · A4-PUSH-E-BOTAO-DA-ESPERA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, RED e mutante | onde: app/templates/ponto/partials/painel_ausencia.html:258

- **D1.** Classe `hx-btn` e estilo inline exatamente como solicitado. Href, title e rótulo preservados. `app/templates/ponto/partials/painel_ausencia.html:258`
- **D2.** Assert atualizado e selo original intacto. `app/ponto/tests/test_drawer_ausencia_no_molde.py:142` e `:184`
- **D3.** Diff restrito aos dois arquivos autorizados.

Provas executadas:

- `py_compile` passou, com gravação de bytecode suprimida. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Aplicabilidade do mutante conferida com `git apply --check --recount --unidiff-zero`.

**Mutante**

```diff
--- a/app/templates/ponto/partials/painel_ausencia.html
+++ b/app/templates/ponto/partials/painel_ausencia.html
@@ -258 +258 @@
-      <a href="{{ historico_url }}" class="hx-btn" title="Atestados deste colaborador no ano, em pagina" style="font-size:11px;padding:3px 10px;flex-shrink:0;text-decoration:none;">Historico</a>
+      <a href="{{ historico_url }}" class="hx-btn hx-btn-sm" title="Atestados deste colaborador no ano, em pagina" style="flex-shrink:0;">Historico</a>
```

Teste que deve matar o mutante: `app/ponto/tests/test_drawer_ausencia_no_molde.py:184`, pela reintrodução de `hx-btn-sm` fora da allowlist.

Suíte e morte do mutante [nao verificado], conforme instrução do brief. [nao verificado]

## 19/12 18:49 · sessao b0625582e1d8 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | mesma classe? nao | proximo: corrigir os bloqueios atuais e repetir os selos | onde: bin/tests/test_suite_impacto.py:121

## Laudo anterior — 2 bloqueios

1. **Cobertura insuficiente da matriz.** Os casos encerram antes de exercitar o comportamento que deveriam certificar — «Os dois casos com `--encadeia` terminam em rc 2, antes do executor». `bin/codex_runner_compara.py:74`
2. **Perda de informação na resolução de caminho.** A substituição de comando altera o nome do anexo — «A substituição `$(realpath …)` remove a quebra final e o `cat` lê `nota`». `bin/codex_pergunta.sh:164`

## Laudo atual — 10 bloqueios

- **B1 — Violação de pétrea.** «O próprio juiz torna pétreo qualquer selo que nomeie um desses arquivos». `bin/codex_pergunta.sh:346-359`
- **B2 — Regressão de compatibilidade.** «Uma candidata anterior ao pouso, sem `registro_job.py`, passa a reprovar na prova de git-montagem». `bin/tests/test_suite_impacto_host_mundo.sh:138-160`
- **B3 — Captura incorreta do status sob sinal.** «Sob TERM, o status observado pelo trap pode ser zero enquanto o processo termina com 143». `bin/suite.sh:66`
- **B4 — Espera adicional dentro da seção crítica.** «A subporta `--na-vez` agora espera uma escrita do registro antes da limpeza e devolução do RC». `bin/suite.sh:209-221`
- **B5 — Confirmação prematura de lançamento.** «Um módulo existente, porém ilegível ou inválido, satisfaz essa guarda e pode fazer Python sair antes de executar o Bash». `bin/acorda.py:198-213`
- **B6 — Tentativa invisível ao censo.** «Falha antes de criar o JSON deixa apenas aviso no stderr». `bin/registro_job.py:501-555`
- **B7 — Correlação sem identidade da tentativa.** «O cruzamento de disparos aceita qualquer registro anterior com o mesmo `insumo`, sem limite superior, geração ou identidade do lançamento». `bin/registro_job.py:505-522`
- **B8 — Reconciliação incompleta.** «Mesmo após morrerem dono e executor, um registro externo permanece aberto indefinidamente». `bin/registro_job.py:341-347`
- **B9 — Substituição do RC bruto pelo traduzido após falha de anotação.** «Se a anotação falha e o fechamento posterior funciona, `termina` utiliza 1 como bruto». `bin/registro_job.py:326-328`
- **B10 — Captura incompleta dos metadados efetivos.** «A suite conhece a árvore medida e os recursos efetivos, mas abre o registro antes dessas decisões e nunca entrega a árvore ao escritor». `bin/suite.sh:930-940`

## mesma classe? nao

Há semelhanças parciais:

- **Anterior 1 e atual B3/B7** permitem resultados falsamente favoráveis. As causas são, respectivamente, interrupção da prova antes do executor, captura incorreta do status e correlação indevida entre tentativas. `bin/codex_runner_compara.py:74`, `bin/suite.sh:66`, `bin/registro_job.py:505-522`
- **Anterior 2 e atual B9** perdem informação original. No anterior, pela remoção da quebra de linha. No atual, pelo uso do RC traduzido após falha de anotação. `bin/codex_pergunta.sh:164`, `bin/registro_job.py:326-328`

A repetição de uma mesma causa entre os bloqueios dos dois laudos permanece **[nao verificado]**.

Os trechos foram extraídos dos laudos fornecidos. Os módulos `codex_runner_compara.py`, `codex_runner.py` e `registro_job.py` não foram encontrados na cópia disponível. A confirmação independente desses trechos permanece **[nao verificado]**.

## 19/12 18:48 · sessao f24e0f402cca · UI-PILULA-HE-CENTRAL-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:90

## Entrega por decisão

- **D1:** contador consulta `estado_do_dia` para identificar dias sem decisão. `app/ponto/services/gestao_he.py:493`
- **D2:** endereço produzido pelo serviço e consumido pelos dois templates. `app/ponto/services/gestao_he.py:516`, `app/templates/chamados/painel_gestao.html:109`, `app/templates/relatorios/index.html:130`
- **D3:** título e recortes possuem links independentes. Frases e selo vermelho preservados. `app/templates/relatorios/index.html:115`
- **D4:** ambas as views verificam as ações da porta de destino. Relatórios distingue ausência de permissão de falha do contador. `app/relatorios/views.py:41`, `app/chamados/views.py:796`
- **D5:** zero seleciona a primeira empresa cuja competência é corrente. `app/ponto/services/gestao_he.py:500`, `app/ponto/services/gestao_he.py:515`
- **D6:** inventário de escrita restrito aos oito arquivos da obra. Porta de destino preservada em `app/ponto/views.py:922`.
- **D7:** sete testes novos com relógio congelado. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:21`

Ajustei também o usuário do teste existente de falha do contador, concedendo-lhe `ver_folha` para que o cenário continue exercitando o contador após D4. `app/chamados/tests/test_atalho_he_na_central.py:263`

## Prova

- `py_compile` aprovado nos seis arquivos Python alterados.
- `git diff --check` aprovado.
- Aplicabilidade dos seis mutantes conferida com `git apply --check --recount --unidiff-zero`.
- Execução dos testes, motivo efetivo do RED e morte dos mutantes aguardam certificação pelo Code [nao verificado]. [nao verificado]

## Mutantes

### M1 — Voltar à leitura manual do mapa

Morte esperada em `test_RED_revogada_volta_a_contar_pelo_mesmo_acessor_da_tela`, que exige a consulta ao acessor real após revogação. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:194` [nao verificado]

```diff
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -493 +493 @@
-                                    if estado_do_dia(vivo, c['colab'], dia.get('data')) == 'sem_decisao')
+                                    if vivo.get((c['colab'], str(dia.get('data')))) is None)
```

### M2 — Reconstruir o endereço na Central

Morte esperada em `test_RED_duas_empresas_tem_links_proprios_inclusive_sem_retrato`, pela perda da marca inserida no endereço produzido pelo serviço. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:142` [nao verificado]

```diff
--- a/app/templates/chamados/painel_gestao.html
+++ b/app/templates/chamados/painel_gestao.html
@@ -109 +109 @@
-      <a href="{{ atalho.url }}" class="card-filtro hx-stat hx-stat-fx"
+      <a href="{% url 'ponto:gestao_he' %}?empresa={{ atalho.empresa }}&amp;mes={{ atalho.mes }}&amp;ano={{ atalho.ano }}" class="card-filtro hx-stat hx-stat-fx"
```

### M3 — Restaurar o destino genérico em Relatórios

Morte esperada nos testes de uma e duas empresas. O clique em novembro volta a abrir dezembro. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:90`, `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:106` [nao verificado]

```diff
--- a/app/templates/relatorios/index.html
+++ b/app/templates/relatorios/index.html
@@ -115 +115 @@
-        <a href="{% if he.atalhos %}{{ he.atalhos.0.url }}{% else %}{% url 'ponto:gestao_he' %}{% endif %}" style="text-decoration:none;display:block;">
+        <a href="{% url 'ponto:gestao_he' %}" style="text-decoration:none;display:block;">
@@ -130,2 +130,2 @@
-             {% if atalho.pendentes is None %}<br><a href="{{ atalho.url }}" style="color:#92400e;">Não lavrado ainda: {{ atalho.nome }} em {{ atalho.rotulo }}</a> — isto não é zero pendência.
-             {% elif atalho.pendentes %}<br><a href="{{ atalho.url }}" style="color:#64748b;"><b style="color:#b91c1c;">{{ atalho.pendentes }} dia(s) sem decisão</b> em {{ atalho.rotulo }}{% if he.mostrar_empresa %} · {{ atalho.nome }}{% endif %}</a>{% endif %}
+             {% if atalho.pendentes is None %}<br><a href="{% url 'ponto:gestao_he' %}" style="color:#92400e;">Não lavrado ainda: {{ atalho.nome }} em {{ atalho.rotulo }}</a> — isto não é zero pendência.
+             {% elif atalho.pendentes %}<br><a href="{% url 'ponto:gestao_he' %}" style="color:#64748b;"><b style="color:#b91c1c;">{{ atalho.pendentes }} dia(s) sem decisão</b> em {{ atalho.rotulo }}{% if he.mostrar_empresa %} · {{ atalho.nome }}{% endif %}</a>{% endif %}
```

### M4 — Remover as guardas de permissão

Morte esperada nos dois testes de usuários sem ações de HE, pela chamada indevida ao contador. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:146`, `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:155` [nao verificado]

```diff
diff --git a/app/relatorios/views.py b/app/relatorios/views.py
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -41 +41 @@
-    if not tem_acao(request.user, 'ver_folha', 'autorizar_he'):
+    if False:
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -796 +796 @@
-    if tem_acao(request.user, 'ver_folha', 'autorizar_he'):
+    if True:
```

### M5 — Ocultar o card na falha do contador

Morte esperada em `test_RED_falha_do_contador_e_distinta_da_falta_de_permissao`, pelo desaparecimento da mensagem de indisponibilidade. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:163` [nao verificado]

```diff
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -59 +59 @@
-    return render(request, 'relatorios/index.html', {'pode_ver_he': True, 'he': _he})
+    return render(request, 'relatorios/index.html', {'pode_ver_he': _he is not None, 'he': _he})
```

### M6 — Escolher o zero pela primeira empresa do recorte

Morte esperada em `test_RED_zero_de_novembro_nomeia_a_empresa_com_novembro_corrente`, pois novembro passa a nomear A. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:178` [nao verificado]

```diff
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -515 +515 @@
-        for item in destaques or [correntes[(ano, mes)]]:
+        for item in destaques or itens[:1]:
```

## 19/12 18:48 · sessao 03335058427e · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72

## Decisões

- **D1.** `status_display` agora lê `rotulo_para_pessoa`. O predicado de pendência do detalhe exige consultas à tranca e ao dia da pergunta. Adotei a alternativa autorizada de passar somente o estado, sem acrescentar consultas. `app/api/views.py:1113`, `app/chamados/juizes.py:1595`, `app/chamados/views.py:223`.
- **D2.** O PDF lê `rotulo_de_registro` na listagem e no filtro visível. Preservados os códigos dos filtros, os IDs do snapshot e o cálculo do hash canônico. `app/relatorios/pdf_chamados.py:88`, `:117`, `:166`, `app/relatorios/pdf_base.py:161`.
- **D3.** A nota diz “SLA estourado — sem resposta há Xh”, usando a referência temporal existente. `app/chamados/management/commands/alertar_chamados_sla.py:40`, `:44`.
- **D4.** Corrigidos o carimbo e o rodapé do detalhe. `app/templates/chamados/detalhe.html:61`, `:153`.
- **D5.** O manual usa `espera` e `estado_no_registro`. Os movimentos escritos em prosa são confrontados com `MOVER_PARA` pelo teste. `app/templates/core/manual.html:199`, `:209`, `:248`, `:286`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:155`.
- **D6.** Ficaram fora do diff `verbos.py`, `templatetags/`, `chamados/views.py`, `detalhe_local.html`, `colaboradores/`, `views_mensageria.py` e `glpi_client.py`, conforme o recorte das alterações de D1–D5.
- **D7.** Seis testes pelas portas reais foram escritos em `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72`.

## Prova estática

`py_compile` passou nos quatro arquivos Python alterados. `git diff --check` passou. Os seis mutantes abaixo passaram em `git apply --check --recount --unidiff-zero`. [nao verificado]

Execução do RED, morte dos mutantes e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## Mutantes

### M1 — Restaurar o mapa próprio da API

RED esperado nos testes dos sete estados e da troca de palavra na fonte. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72`, `:83`.

```diff
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1116 +1116,4 @@
-            'status_display': rotulo_para_pessoa(c.status_local)[0],
+            'status_display': dict([
+                ('aberto','Aberto'),('em_atendimento','Em atendimento'),
+                ('resolvido','Resolvido'),('fechado','Fechado'),
+            ]).get(c.status_local, c.status_local),
```

### M2 — Restaurar o código cru na linha do PDF

RED esperado na leitura da palavra alterada e dos sete estados. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:83`, `:97`.

```diff
--- a/app/relatorios/pdf_chamados.py
+++ b/app/relatorios/pdf_chamados.py
@@ -117 +117 @@
-            status = verbos.rotulo_de_registro(ch.status_local)[0]
+            status = ch.status_local or '-'
```

### M3 — Restaurar o código cru no filtro visível

RED esperado na comparação do filtro impresso com a palavra da fonte. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:83`, `:97`.

```diff
--- a/app/relatorios/pdf_chamados.py
+++ b/app/relatorios/pdf_chamados.py
@@ -88 +88 @@
-            filtros_legivel.append([k, verbos.rotulo_de_registro(v)[0] if k == 'status' else str(v)])
+            filtros_legivel.append([k, str(v)])
```

### M4 — Restaurar a frase antiga do SLA

RED esperado na nota que deve indicar 26 horas desde a resposta do DP. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:118`.

```diff
--- a/app/chamados/management/commands/alertar_chamados_sla.py
+++ b/app/chamados/management/commands/alertar_chamados_sla.py
@@ -44 +44 @@
-            _nota.anexar_ocorrencia(c, f'⚠️ SLA estourado — sem resposta há {round(horas, 1)}h '
+            _nota.anexar_ocorrencia(c, f'⚠️ SLA estourado — chamado aberto há {round(horas, 1)}h '
```

### M5 — Restaurar os textos antigos do detalhe

RED esperado nas afirmações sobre o carimbo e o rodapé. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:143`.

```diff
--- a/app/templates/chamados/detalhe.html
+++ b/app/templates/chamados/detalhe.html
@@ -61 +61 @@
-    {% if chamado.resolvido_em %}<span>· Encerrado em {{ chamado.resolvido_em|date:"d/m/Y H:i" }}</span>{% endif %}
+    {% if chamado.resolvido_em %}<span>· Resolvido em {{ chamado.resolvido_em|date:"d/m/Y H:i" }}</span>{% endif %}
@@ -153 +153 @@
-  Este chamado está encerrado.
+  Este chamado está fechado.
```

### M6 — Restaurar o vocabulário antigo do manual

RED esperado na comparação dos movimentos e das duas tabelas com `verbos.py`. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:155`.

```diff
--- a/app/templates/core/manual.html
+++ b/app/templates/core/manual.html
@@ -209 +209 @@
-      <li>No menu suspenso <strong>status</strong> ao lado do botão, escolha <em>Assumir a apuração</em> (ainda apurando), <em>Encerrar</em> (concluído), <em>Encerrar e arquivar</em> ou <em>Reabrir</em> (retomar a apuração).</li>
+      <li>No menu suspenso <strong>status</strong> ao lado do botão, escolha: <em>Em análise</em> (ainda apurando), <em>Resolvido</em> (concluído) ou <em>Fechado</em>.</li>
@@ -253 +253 @@
-      <tr><td><strong>{{ apuracao.0 }}</strong></td><td>Já está em tratamento. Em geral significa uma de duas coisas: (a) o chamado virou uma <strong>disputa com pergunta</strong> e <strong>aguarda o colaborador responder</strong> (que horas entrou/saiu); ou (b) o colaborador já regularizou e o chamado <strong>aguarda a supervisão materializar/fechar</strong>.</td><td>Se há pergunta pendente → esperar a resposta do colaborador e depois <em>✓ Validar resposta</em>. Se já respondida → concluir a regularização.</td></tr>
+      <tr><td><strong>Em análise</strong></td><td>Já está em tratamento. Em geral significa uma de duas coisas: (a) o chamado virou uma <strong>disputa com pergunta</strong> e <strong>aguarda o colaborador responder</strong> (que horas entrou/saiu); ou (b) o colaborador já regularizou e o chamado <strong>aguarda a supervisão materializar/fechar</strong>.</td><td>Se há pergunta pendente → esperar a resposta do colaborador e depois <em>✓ Validar resposta</em>. Se já respondida → concluir a regularização.</td></tr>
@@ -289 +289 @@
-      <tr><td><span style="display:inline-block;font-size:11px;padding:2px 8px;border-radius:999px;background:#fef9c3;color:#854d0e;font-weight:600;">{{ apuracao.0 }}</span></td><td><strong>Já está sendo tratado</strong> — mas ainda não terminou. Quase sempre é uma de duas coisas: <strong>(a)</strong> virou uma pergunta e está <u>esperando o colaborador responder</u> (que horas entrou/saiu); ou <strong>(b)</strong> ele já respondeu/regularizou e está <u>esperando você fechar</u>.</td><td>Se há pergunta pendente → aguarde a resposta dele e depois clique <em>✓ Validar resposta</em>. Se já respondida → conclua a regularização. <em>ex. "Confirme o horário da saída no dia 12/06" enviada e aguardando o colaborador.</em></td></tr>
+      <tr><td><span style="display:inline-block;font-size:11px;padding:2px 8px;border-radius:999px;background:#fef9c3;color:#854d0e;font-weight:600;">Em análise</span></td><td><strong>Já está sendo tratado</strong> — mas ainda não terminou. Quase sempre é uma de duas coisas: <strong>(a)</strong> virou uma pergunta e está <u>esperando o colaborador responder</u> (que horas entrou/saiu); ou <strong>(b)</strong> ele já respondeu/regularizou e está <u>esperando você fechar</u>.</td><td>Se há pergunta pendente → aguarde a resposta dele e depois clique <em>✓ Validar resposta</em>. Se já respondida → conclua a regularização. <em>ex. "Confirme o horário da saída no dia 12/06" enviada e aguardando o colaborador.</em></td></tr>
```

## 19/12 18:46 · sessao fa6bb2a55569 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 10 | fila 3 | proximo: corrigir os bloqueios e repetir os selos sobre o diff final | onde: bin/tests/test_suite_impacto.py:121

## Bloqueios

**B1 — BLOQUEIA — Pétrea.** O diff introduz três nomes da JUIZ-FECHADA em `test_suite_impacto.py`: `mao_unica.py`, `codex_admissao.py` e `hook_stop_fila1.py`. O próprio juiz torna pétreo qualquer selo que nomeie um desses arquivos. A fatia a viola expressamente x_2. `bin/tests/test_suite_impacto.py:121`, `bin/codex_pergunta.sh:346-359`.

**B2 — BLOQUEIA — Regressão da bateria de host.** Uma candidata anterior ao pouso, sem `registro_job.py`, passa a reprovar na prova de git-montagem. O executor chama a prova passando a porta da candidata. A prova agora exige copiar o módulo e encontrar um registro terminado. Antes, julgava a montagem. O contrato prevê que cópias antigas continuem rodando e contem como DESCOBERTO. `bin/suite_impacto_host.sh:444-448`, `bin/tests/test_suite_impacto_host_mundo.sh:113`, `bin/tests/test_suite_impacto_host_mundo.sh:138-160`, `bin/tests/test_suite_impacto_host_mundo.sh:187`.

**B3 — BLOQUEIA — Verde por sinal.** As portas Bash instalam `trap '_job_fecha "$?"' EXIT`. Sob TERM, o status observado pelo trap pode ser zero enquanto o processo termina com 143. A instrumentação transforma aquele zero em verde. Contraexemplo reproduzível em Bash com último comando bem-sucedido seguido de TERM. A ocorrência em job real está [nao verificado]. `bin/suite.sh:66`, `bin/volta_intermediaria.sh:33`, `bin/sombra.sh:79`, `bin/suite_impacto_host.sh:29`, `bin/registro_job.py:383-390`.

**B4 — BLOQUEIA — Ordem da trava e rc 75.** A subporta `--na-vez` agora espera uma escrita do registro antes da limpeza e devolução do RC, enquanto `trava_teste.sh` ainda segura a trava. Contraexemplo: a anotação espera 1,8 s por uma trava de registro presa. Outra suite com `--espera 1` pode perder a vez que teria recebido na base. `bin/suite.sh:209-221`, `bin/trava_teste.sh:35-42`, `bin/registro_job.py:38-56`, `bin/registro_job.py:292-309`.

**B5 — BLOQUEIA — ACORDA pode declarar lançado sem lançar.** `_executa` escolhe o intermediário somente por `modulo.is_file()`. Um módulo existente, porém ilegível ou inválido, satisfaz essa guarda e pode fazer Python sair antes de executar o Bash. O titular já entregou o PID, a ACORDA grava `LANCADO` e o leitor aceita esse evento como consumo. Na base, o titular executava diretamente o lançador. `bin/acorda.py:198-213`, `bin/acorda.py:251-254`, `bin/codex_admissao.py:295-302`, `bin/rc_sem_colher.py:299-305`.

**B6 — BLOQUEIA — Abertura perdida desaparece do censo.** Falha antes de criar o JSON deixa apenas aviso no stderr. Contraexemplo com produtor real: o cron de ACORDA roda sem conseguir abrir o registro e encontra zero passos pendentes. Não produz recibo nem linha de disparo. `medida` não consulta qualquer fonte capaz de contar essa tentativa. O mesmo vale para uma chamada direta de `sombra --conferir` cuja abertura falhe. `app/config/crons.py:346`, `bin/acorda.py:242-280`, `bin/deploy.sh:144`, `bin/sombra.sh:77-82`, `bin/registro_job.py:501-555`.

**B7 — BLOQUEIA — Cobertura falsa.** O cruzamento de disparos aceita qualquer registro anterior com o mesmo `insumo`, sem limite superior, geração ou identidade do lançamento. Um relance do mesmo `lanca.sh`, cuja abertura falhou, fica coberto pelo registro antigo. Há também cobertura de etapas pelo mero caminho do diretório, independentemente da tentativa. `bin/acorda.py:109-113`, `bin/acorda.py:251-254`, `bin/registro_job.py:505-522`, `bin/registro_job.py:545-548`.

**B8 — BLOQUEIA — Reconciliação incompleta.** Todas as portas que usam `abre_porta` recebem `externo=True`. O campo `container` permanece `None`. O lançador da ACORDA também recebe `--externo`. Mesmo após morrerem dono e executor, um registro externo permanece aberto indefinidamente. A recuperação persistente prometida na medida foi substituída pela contagem de recuperáveis. São omissões declaradas em x_4, porém exigências ainda presentes em x_2. `bin/acorda.py:203-204`, `bin/registro_job.py:287-288`, `bin/registro_job.py:341-347`, `bin/registro_job.py:367-379`, `bin/registro_job.py:557-580`.

**B9 — BLOQUEIA — RC bruto incorreto.** Se o Docker devolve 3, a subporta tenta anotar esse bruto e depois traduz para 1. Se a anotação falha e o fechamento posterior funciona, `termina` utiliza 1 como bruto. A tentativa terminada passa a conter um RC de executor que o executor jamais devolveu. `bin/suite.sh:209-216`, `bin/suite.sh:43-46`, `bin/registro_job.py:326-328`.

**B10 — BLOQUEIA — Declaração incompleta da tentativa.** A suite conhece a árvore medida e os recursos efetivos, mas abre o registro antes dessas decisões e nunca entrega a árvore ao escritor. Uma suite padrão executa com paralelo 4 e espera padrão 3600, enquanto o registro pode guardar ambos como `null`. Uma volta com motivo de obra também pode gerar um filho `selos_host` rotulado `avulsa`, pois transmite o ID, mas conserva a obra apenas em variável local. `bin/suite.sh:50-64`, `bin/suite.sh:230`, `bin/suite.sh:930-940`, `bin/trava_teste.sh:22`, `bin/volta_intermediaria.sh:27-42`, `bin/suite_impacto_host.sh:26-27`, `bin/registro_job.py:261-263`.

## 1. Preservação dos jobs

| Porta | Resultado da conferência |
|---|---|
| Suite | O comando Docker e a sequência imagem → trava → run foram preservados. Há novas esperas dentro e fora da trava, exportação de variáveis e risco de alteração do RC bruto. B3, B4 e B9. `bin/suite.sh:209-221`, `bin/suite.sh:932-993` |
| Volta | A decisão composta original permanece. A abertura e o fechamento acrescentam espera e stderr. Se falhar a duplicação do descritor de aviso, o stderr do instrumento volta ao texto julgado por `_roda_host`, podendo converter vermelho 1 em infra 71. `bin/volta_intermediaria.sh:31-56`, `bin/volta_intermediaria.sh:117-148` |
| ACORDA | O GO permanece, mas o PID registrado passa a ser o do intermediário Python. O lançador efetivo nasce posteriormente, por fork. B5. `bin/acorda.py:198-223`, `bin/registro_job.py:442-464` |
| Sombra | O corpo da operação permanece. Há abertura, ambiente adicional, trap e fechamento. B3 e B6. `bin/sombra.sh:66-84` |
| Selos de host | A execução dos selos conserva seus comandos e limites. A prova de montagem recebeu uma condição adicional capaz de reprovar a bateria. B2. `bin/suite_impacto_host.sh:35-83`, `bin/tests/test_suite_impacto_host_mundo.sh:138-160` |

Para pasta sem escrita, ENOSPC e trava presa, as exceções previstas conduzem ao fallback. Uma publicação parcialmente concluída pode deixar uma reserva sem fechamento. O caso de disco realmente cheio permanece [nao verificado]. `bin/registro_job.py:176-191`, `bin/registro_job.py:367-381`, `bin/registro_job.py:405-423`.

Python ausente nas portas Bash deixa o comando de abertura falhar e a porta prosseguir com aviso. A entrada direta `executa` depende do interpretador para chegar ao fallback. `bin/suite.sh:64-71`, `bin/sombra.sh:77-82`, `bin/registro_job.py:1`.

TERM e INT recebidos pelo intermediário são encaminhados ao filho após a instalação dos tratadores. Um sinal ao grupo pode atingir o filho diretamente e também pelo repasse. Equivalência integral de sinais e comportamento sob carga [nao verificado]. `bin/registro_job.py:424-488`.

## 2. Contrato x_2

| Exigência | Conferência |
|---|---|
| Portas da fatia a | Todas têm chamada de abertura no código. A cobertura garantida está reprovada por B5 e B6. |
| Identidade por tentativa e pai | UUID exclusivo e `id_pai` pelo ambiente presentes. `bin/registro_job.py:254-271` |
| Reserva e conclusão únicas | Implementadas com link exclusivo, trava por ID e recusa de conclusão divergente. `bin/registro_job.py:176-191`, `bin/registro_job.py:321-334` |
| `--na-vez` conserva ID | Caminho normal preservado. Anotação do bruto acrescenta espera sob a trava. B4 e B9. `bin/suite.sh:62-71`, `bin/suite.sh:209-216` |
| Medida por tipo e referência histórica | Fórmula implementada e comparabilidade histórica explicitamente ressalvada. `bin/registro_job.py:575-598` |
| Reconciliação e cobertura | Incompletas. B6, B7 e B8. |
| Prazo de operação | Temporizador de 1,8 s implementado. O limite efetivo de 2 s sob todas as falhas permanece [nao verificado]. `bin/registro_job.py:38-56` |
| Wrapper e leitor Stop | Declaradamente da fatia b. O diff da a preserva o leitor antigo. `x_2_contrato.md`, seção FATIAS. |
| Desligamento por revert, efeito real, PRONTO 1 e 2 | Execução pela sessão, primeiro registro de obra real e resultado dos três dias [nao verificado]. |

## 3. Escritor e travas

Há um único escritor de produção identificado. O módulo reutiliza a publicação física de `colher_rc._publica`, inclusive conferência de versão, fsync e substituição atômica. `bin/registro_job.py:219-223`, `bin/colher_rc.py:54-83`.

Duas reservas do mesmo ID são serializadas pelo inode estável da trava e pelo link exclusivo. A recuperação segura uma trava por vez e revalida o registro antes de publicar. O vínculo pai-filho é um campo, sem aquisição da trava do pai. Ciclo de travas entre registros não encontrado nesses caminhos. `bin/registro_job.py:85-92`, `bin/registro_job.py:254-271`, `bin/registro_job.py:350-364`.

A exceção operacional é B4, em que a espera pelo registro ocorre dentro da seção crítica da suite. [nao verificado]

## 4. Verdade e órfãos

| Situação | Estado produzido |
|---|---|
| Dono morto, executor vivo | Continua aberto, contado como DONO MORTO. |
| PID reciclado | `starttime` divergente determina morte da identidade antiga. |
| Máquina reiniciada | Boot divergente determina morte da identidade antiga. |
| Dono, executor e grupo comprovadamente mortos, execução local | Recuperável, termina SEM CAUSA com `rc_job=null`. |
| Executor externo ou grupo incerto | Continua aberto. |
| Reserva órfã com nascimento comprovadamente ausente | Recuperável. |

Referências da tabela. `bin/registro_job.py:115-169`, `bin/registro_job.py:337-364`, `bin/registro_job.py:569-580`.

O recuperador nunca produz verde, CODIGO ou AMBIENTE. As classificações explícitas da pista e do bwrap vêm dos respectivos ramos de decisão. O fechamento genérico, entretanto, aceita o status apresentado pelo chamador, permitindo o verde falso de B3. `bin/registro_job.py:312-334`, `bin/registro_job.py:360`, `bin/suite.sh:843-847`, `bin/suite_impacto_host.sh:313`.

## 5. Medida

O universo **dos JSON legíveis da janela** fecha pela soma de verde, CODIGO, AMBIENTE, SUPERADO, SEM CAUSA e `sem_final`. DONO MORTO é subconjunto dos abertos. DESCOBERTO incorpora novamente DONO MORTO. Somar todos esses indicadores duplicaria registros. Os ilegíveis são contados antes do filtro temporal. `bin/registro_job.py:562-598`.

O universo dos jobs reais permanece aberto por B6 e B7.

Outros contraexemplos de B7:

- Recibo antigo com mtime dentro da faixa inclusiva de uma tentativa nova pode ser considerado coberto. O cruzamento só exige caminho e intervalo, sem identidade do recibo ou tipo da porta. `bin/registro_job.py:508-509`.
- Recibo copiado com mtime preservado anterior ao corte fica fora da busca. `bin/registro_job.py:517-520`.
- `CLOCK_REALTIME_COARSE` pode colocar uma reserva posterior ao corte temporal antes de `desde`, excluindo-a da medida. Também pode coincidir com o mtime de um recibo anterior à reserva. `bin/registro_job.py:259`, `bin/registro_job.py:508-509`, `bin/registro_job.py:571`.
- A janela inferida começa no primeiro registro legível. Tentativas anteriores cuja abertura falhou podem desaparecer do período medido. `bin/registro_job.py:568-571`.

## 6. Fila

**F1 — FILA — Validação da máquina de estados.** `termina` aceita concluir diretamente uma reserva, inclusive como verde. `_le` também aceita um JSON terminado com `veredito=verde` e `rc_job=1`. R3 e R10 exercitam conclusão direta de reservas. Produtor real que explore essa permissividade [nao verificado]. `bin/registro_job.py:199-217`, `bin/registro_job.py:321-334`, `bin/tests/test_registro_job.sh:81-89`, `bin/tests/test_registro_job.sh:323-327`.

**F2 — FILA — Custo e retenção.** Cada tentativa normal deixa um JSON e uma trava persistente. Só o cron de ACORDA representa potencialmente 1.440 tentativas e 2.880 arquivos por dia. Cada tentativa com três publicações realiza seis fsync. Uma suite VM com as duas anotações realiza dez. A recuperação percorre todo o acervo a cada abertura, e a medida também o percorre antes de filtrar. O diff carece de limpeza desses arquivos, e a retenção examinada seleciona arquivos `.log`. Custo real em segundos e bytes, quantidade efetiva diária e limpeza externa [nao verificado]. `app/config/crons.py:346`, `bin/registro_job.py:76-92`, `bin/registro_job.py:176-191`, `bin/registro_job.py:350-352`, `bin/registro_job.py:562-571`, `bin/colher_rc.py:66-83`, `bin/retencao_disco.py:397-405`.

**F3 — FILA — Fragilidade dos selos.** R4 exige término em 2,3 s com prazo interno de 1,8 s. Carga ou pausa de escalonamento pode consumir a margem. R5 usa espera de 5 s, R7 subprocessos de 8 s e R10 percorre centenas de registros sob um único temporizador. R9 detecta texto literal, podendo deixar escapar um escritor que monte o caminho dinamicamente. `bin/tests/test_registro_job.sh:99-155`, `bin/tests/test_registro_job.sh:199-204`, `bin/tests/test_registro_job.sh:306-330`, `bin/registro_job.py:557-562`.

Sobre dados pessoais, a estrutura normal exclui argv, ambiente e saída livre. Rótulos e referências admitem texto alfanumérico, portanto podem carregar um nome se ele for fornecido nesses campos. Vazamento efetivo [nao verificado]. `bin/registro_job.py:225-263`, `bin/tests/test_registro_job.sh:297-303`.

## 7. Selos existentes e R1–R10

O diff de `test_volta_intermediaria_rc.sh` preserva as asserções de RC, diagnóstico exato e mutantes anteriores. Acrescenta a exigência de 40 registros terminados na pasta temporária. Afrouxamento dos casos anteriores não encontrado. `bin/tests/test_volta_intermediaria_rc.sh:81-190`.

Já a prova de git-montagem passou a certificar também abertura e fechamento do registro, criando B2. `bin/tests/test_suite_impacto_host_mundo.sh:138-160`.

| Caso | Mordida conferida no texto |
|---|---|
| R1 | RCs preservados, inclusive TERM do comando. Falta TERM/INT dirigido à porta. `bin/tests/test_registro_job.sh:59-68` |
| R2 | Dois concorrentes, exatamente uma reserva. `bin/tests/test_registro_job.sh:71-78` |
| R3 | Repetição idêntica e conclusão divergente. `bin/tests/test_registro_job.sh:81-96` |
| R4 | Pasta impossível de escrever e trava presa. Falta ENOSPC e falha de inicialização do módulo. `bin/tests/test_registro_job.sh:99-117` |
| R5 | Executor vivo, morto, identidade reciclada e externo. `bin/tests/test_registro_job.sh:120-159` |
| R6 | Pai preservado e ausência de segunda reserva na subporta. `bin/tests/test_registro_job.sh:162-175` |
| R7 | As cinco portas, com ACORDA e titular simulados. `bin/tests/test_registro_job.sh:199-294` |
| R8 | Segredo sintético no argv e ambiente. `bin/tests/test_registro_job.sh:297-303` |
| R9 | Contraprova textual interna. `bin/tests/test_registro_job.sh:306-315` |
| R10 | Denominador, ilegível, recibo descoberto e 200 jobs curtos. `bin/tests/test_registro_job.sh:318-350` |

x_5 apresenta controle verde e mutantes vermelhos para R1–R8 e R10. R9 tem contraprova interna, sem mutante externo em x_6. A prova integral de concorrência, sinais e falhas em todas as portas permanece [nao verificado]. `x_5_red_mutantes.txt:6-21`, `x_6_mutantes.py.txt`, lista `M`. [nao verificado]

## 8. Aviso da volta_a8 e censo dos chamadores que copiam portas

Sem o módulo, perde-se o registro da tentativa. As portas Bash deixam a abertura falhar, escrevem o aviso e prosseguem. O aviso pode ainda ser precedido pela mensagem do interpretador. `bin/suite.sh:64-71`, `bin/volta_intermediaria.sh:31-36`, `bin/sombra.sh:77-82`, `bin/suite_impacto_host.sh:27-32`.

| Chamador | Consequência da ausência do módulo |
|---|---|
| `bin/tests/test_suite_motivo.sh:54` | RC continua sendo julgado. Stderr recebe aviso, as buscas pelo diagnóstico continuam possíveis. Sem registro. `bin/tests/test_suite_motivo.sh:82,112` |
| `bin/tests/test_suite_rota_pista.sh:41` | RC e stdout seguem separados. O aviso entra em `err`. Sem registro. `bin/tests/test_suite_rota_pista.sh:165,351` |
| `bin/tests/test_rm_com_guarda.sh:114` | Maioria das chamadas descarta a saída. A busca por `ARVORE VIVA` permanece. Sem registro. `bin/tests/test_rm_com_guarda.sh:151,184-186` |
| `bin/tests/test_suite_pista_c16.sh:172,319` | Aviso entra na saída combinada, julgada por RC e buscas de trechos. Sem registro. `bin/tests/test_suite_pista_c16.sh:180-200` |
| `bin/tests/test_acorda.sh:359` | A suite copiada perde o registro. O aviso entra em `suite.out`, enquanto o RC é escrito separadamente. `bin/tests/test_acorda.sh:424-428,476` |
| `bin/tests/test_suite_pouso_na_pista.sh:971,976,998,1009,1018` | Aviso vai ao stderr separado. Asserções do stdout e RC continuam. Sem registro. `bin/tests/test_suite_pouso_na_pista.sh:357,635` |
| `bin/tests/test_volta_intermediaria_rc.sh:21` | Corrigido nesta cópia pela entrega do módulo. Se faltar, a igualdade exata do diagnóstico e a exigência de 40 registros reprovam. `bin/tests/test_volta_intermediaria_rc.sh:22,84-85,179-187` |
| `bin/tests/test_suite_impacto.py:114-122` | Corrigido quanto à presença do módulo e dependências, porém produz B1. |
| `bin/tests/test_suite_impacto_host_mundo.sh:113,197` | Corrigido quanto à cópia local. A ausência agora reprova explicitamente a prova. B2. |
| `bin/tests/test_suite_impacto_host_mundo.sh:537` | Cópia destinada ao duble de fotografia e comparação. Nesse caso a porta copiada nem chega a ser executada. `bin/tests/test_suite_impacto_host_mundo.sh:546-552` |
| `bin/tests/test_sombra_captura_teste.sh:15`, `bin/tests/test_sombra_bloco_falhou_rc.sh:15` | Extraem funções. A abertura da porta fica fora dessas provas. `bin/tests/test_sombra_captura_teste.sh:36-43`, `bin/tests/test_sombra_bloco_falhou_rc.sh:29-35` |
| `bin/tests/test_pista_certifica.sh:66` | A suite copiada fornece a definição de flags ao certificador. `bin/pista_certifica.sh:87` |
| `bin/tests/test_rc_sem_colher.sh:90-91` | Cópia para importação de funções da ACORDA. A abertura está localizada em `main`. `bin/acorda.py:257-266` |

**Resposta ao aviso da prova:** a medida atual não distingue universalmente “não abriu” de “não houve job”. Depende de encontrar algum vestígio indireto, e existe produtor real sem esse vestígio. Esse é o bloqueio B6. `bin/registro_job.py:501-598`.

## 9. Classes de reprovação

- Pétrea fora do rito — B1.
- Mudança da decisão e regressão da volta/host — B2, B3 e B4.
- Fato incorreto no registro — B3, B5 e B9.
- Derivação de cobertura incorreta — B6 e B7.
- Contrato incompleto — B8 e B10.
- Segundo escritor de produção — não identificado nos caminhos examinados.
- Selo insuficiente ou frágil — F1 e F3.
- Instrumento sem efeito real demonstrado — [nao verificado]. A migração do leitor é expressamente da fatia b.

Nenhum arquivo foi criado, alterado ou apagado. Nenhuma bateria de selos foi reexecutada nesta verificação.

## 19/12 18:45 · sessao a03c66d33a7f · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: unificar a guarda do lote situacional e certificar pela rota real | onde: app/colaboradores/views.py:2918

### 1. Caminhos sem a ação

**BLOQUEIA 1 — Outra casca entrega a mesma linha sem a ação RBAC.**

`/colaboradores/painel-situacional/linhas/` exige apenas `is_staff` ou `is_superuser`. A resposta inclui precisamente `_ps_linha.html`, usada pela célula viva. É uma rota consumida pelo próprio painel. `app/colaboradores/urls.py:82`, `app/colaboradores/views.py:2918`, `app/colaboradores/views.py:2973`, `app/templates/colaboradores/partials/_ps_lote.html:11`.

Contraexemplo concreto: funcionário administrativo com `is_staff=True`, sem `ver_painel_situacional`, recebe 403 na célula viva, mas consegue obter as linhas pelo endpoint de lote. A revogação da ação pelo quadro de permissões permite produzir essa condição. `app/core/views_quadro.py:45`, `app/core/live_cell.py:28`, `app/colaboradores/views.py:2918`.

Ocorrência efetiva em produção [nao verificado].

A rota `/live-cell/` está protegida independentemente de cabeçalho HTMX ou método HTTP. Toda chamada que chega ao despachante passa por `tem_acao` antes do renderizador. `app/core/urls.py:16`, `app/core/live_cell.py:23`, `app/colaboradores/mixins.py:322`.

### 2. Correspondência das ações

| Célula | Ação declarada | Correspondência |
|---|---|---|
| `colab-status` | `ver_painel_situacional` | Correta para a tela principal. `app/colaboradores/painel_cell.py:74`, `app/colaboradores/views.py:2726` |
| `ultimas-batidas` | `ver_dashboard_gestao` | Correta para o dashboard. `app/core/cell.py:6`, `app/core/views.py:1141` |

O leitor autorizado pelo painel principal continua autorizado a atualizar a linha. Existe também a divergência inversa do BLOQUEIA 1: usuário com a ação e sem `is_staff` abre o painel, mas recebe 403 nos lotes subsequentes. `app/colaboradores/views.py:2726`, `app/colaboradores/views.py:2918`.

### 3. Cliente diante do 403

**FILA 1 — Repetição indefinida da recusa.** O cliente preserva a linha, decrementa `inflight` e reagenda o polling. Uma linha visível cuja permissão foi revogada continuará recebendo 403, com intervalo nominal de 45 segundos e jitter. `app/static/js/live-cell.js:41`, `app/static/js/live-cell.js:55`, `app/static/js/live-cell.js:75`, `app/templates/colaboradores/partials/_ps_linha.html:1`.

**FILA 2 — Linhas tardias podem ficar sem polling.** Se um lote chegar depois do `scan()` inicial, seu listener reaplica filtros, mas não registra as novas células. `app/templates/colaboradores/partials/painel_situacional.html:114`, `app/templates/colaboradores/partials/painel_situacional.html:327`, `app/static/js/live-cell.js:80`. Reprodução em navegador [nao verificado].

### 4. Import e subida

Nenhum ciclo novo identificado. `mixins.py` importa `wraps` e `redirect` no topo, enquanto os registradores são carregados em `ready()`. A nova dependência não exige consultar permissões durante o registro. `app/colaboradores/mixins.py:7`, `app/core/apps.py:8`, `app/colaboradores/apps.py:7`, `app/core/live_cell.py:14`.

### 5. RED e mutantes

Os testes de autorização passam pela rota real, com `Client`, `reverse` e relógio congelado. `app/core/tests/test_live_cell_exige_acao.py:14`, `app/core/tests/test_live_cell_exige_acao.py:31`.

| Prova | Resultado informado | Juízo |
|---|---|---|
| Controle | 52 testes, OK | `x_4_placar.txt:1` | [nao verificado]
| RED | 7 falhas | Compatíveis com a ausência da guarda e o registro antigo. `x_4_placar.txt:2` |
| M1 | 4 falhas | Compatíveis com a retirada da cobrança. `x_4_placar.txt:3` |
| M2 | 1 falha | Compatível com a troca da ação do painel. `x_4_placar.txt:4` |
| M3 | 1 falha | Teste do feed identificado. Mutação exata e motivo específico [nao verificado]. `x_4_placar.txt:5` | [nao verificado]

O placar demonstra sensibilidade da guarda central. Falta um RED para a casca de lotes identificada no BLOQUEIA 1. `app/core/tests/test_live_cell_exige_acao.py:31`, `app/colaboradores/views.py:2918`.

A volta informa 20.951 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

### 6. Censo dos registros

Os dois registradores de produção encontrados declaram ação. `app/core/cell.py:6`, `app/colaboradores/painel_cell.py:74`.

O registro sem ação obrigatoriamente falha, e o teste do mapa verifica a existência das ações no catálogo RBAC. `app/core/live_cell.py:14`, `app/core/tests/test_live_cell_exige_acao.py:68`, `app/core/tests/test_live_cell_exige_acao.py:75`.

### 7. Classes de reprovação

- **Segundo juiz:** BLOQUEIA 1, pela guarda alternativa do lote.
- **FILA 3 — Derivação paralela preexistente.** A carga inicial publica `estado_app='ativo'` para um colaborador com device ativo e adesão no período. A célula viva omite `estado_app`, fazendo o mesmo template passar a exibir `sem device ativo` após a atualização. `app/colaboradores/services/situacional.py:177`, `app/colaboradores/painel_cell.py:41`, `app/templates/colaboradores/partials/_ps_linha.html:12`. Caso efetivo em produção [nao verificado].
- **Selo sem mordida:** a lacuna do teste da casca alternativa integra o BLOQUEIA 1. [nao verificado]
- **FILA 4 — Órfão.** `ultimas-batidas` permanece registrado após a reversão da exclusão, sem consumidor encontrado no censo da cópia. O dashboard atualiza seu feed por `/dashboard/dados/`, que mantém o template necessário. `app/core/cell.py:6`, `app/core/apps.py:10`, `app/templates/core/dashboard2.html:179`, `app/core/views.py:1158`. Consumidores externos [nao verificado].

**Certificação:** conferência estática em somente leitura. A execução dos testes foi considerada conforme os anexos. A identidade Git da cópia e a ocorrência dos contraexemplos em produção permanecem [nao verificado]. [nao verificado]

## 19/12 18:37 · sessao 0d3f521fd414 · F-346-FILA-OPUS · leitura · origem=Code

RESUMO: achado | proximo: medir o residual de concorrencia, trilha e relogio; decidir a regra da confirmacao | onde: app/ferias/services.py:711

## 1. Veredito dos sete itens da fila

O registro original continua aberto em `app/docs/BACKLOG.md:2827`, mas parte dos achados foi absorvida por obras posteriores.

O anexo não contém contagens de produção. Impacto atual, ocorrência efetiva das corridas e dinheiro exportado afetado [nao verificado]. A cópia fornecida não contém metadados Git que permitam autenticar independentemente o hash [nao verificado].

| Item | Existe na cópia? | Classe e destino |
|---|---|---|
| Corrida na remarcação | **Parcialmente curada.** Mesmo agendamento ou mesmo período têm trava. Períodos distintos do mesmo colaborador ainda permitem uma corrida. | HJ-090 absorveu a classe de saldo sem trava. `app/ferias/services.py:636-658,723-748`; `app/docs/BACKLOG.md:2316` |
| Acervo órfão sem contador | **Curado.** Existem contadores nos dois sentidos. | HJ-091. `app/ferias/services.py:135-165`; `app/docs/BACKLOG.md:762` |
| ValidationError vira 500 na remarcação | **Curado.** A view traduz expressamente a exceção. | HJ-091. `app/ferias/views.py:741-752` |
| Remarcação sem trilha | **Existe.** | Single Writer Principle. `app/ferias/views.py:744-757`; `app/ferias/services.py:723-762` |
| Relógio misto | **Existe parcialmente.** A troca recebe `hoje`, mas as bordas ainda divergem. | Clock Injection. `app/ferias/views.py:16-20,814`; `app/ferias/services.py:381,671,703,951` |
| Confirmação herdada | **Existe e está protegida por teste.** | Depende de decidir o significado da confirmação. `app/ferias/services.py:743-746`; `app/ferias/test_remarcar_limpa_janela_f346.py:107-118` |
| Buracos do selo AST | **Existem.** | Architectural Invariants + Fitness Functions. `app/ferias/test_remarcar_limpa_janela_f346.py:163-224` |

## 2. Corrida concorrente

### Caminho real

Menu Férias → tabela → colaborador → seção de férias → Editar → Salvar. `app/templates/base.html:254`; `app/templates/ferias/_tabela_ferias.html:24,36`; `app/ferias/views.py:852-862`; `app/templates/ferias/_secao_colab.html:127-137`.

O POST chega a `editar_agendamento`, passa por `remarcar_agendamento` e entra no escritor `_trocar_janela`. `app/ferias/urls.py:22`; `app/ferias/views.py:708-757`; `app/ferias/services.py:758-762`.

### Duas remarcações do mesmo agendamento

Existe `transaction.atomic()` com releitura e `select_for_update` do agendamento e depois do período aquisitivo. O saldo é calculado sobre a linha travada. `app/ferias/services.py:636-658,723-732`.

Exemplo deduzido desse escritor, supondo saldo suficiente e datas futuras válidas.

| Estado | Dias do agendamento | Dias concedidos no PA |
|---|---:|---:|
| Inicial | 10 | 10 |
| Primeira remarcação | 14 | 14 |
| Segunda remarcação | 20 | 20 |

A segunda transação utiliza os 14 dias encontrados no banco. O resultado final corresponde à última remarcação aceita, com o espelho da respectiva janela. Se a primeira tornar o agendamento iniciado ou a segunda exceder o saldo, a segunda será recusada. `app/ferias/services.py:725-748`; `app/ferias/models.py:222-225,334-341`.

O formulário envia data e dias, sem versão da edição. A trava assegura a serialização, permitindo que uma edição posterior válida substitua a anterior. `app/templates/ferias/_secao_colab.html:130-137`.

### Duas remarcações de agendamentos distintos

- **Mesmo PA.** A trava comum do período serializa as escritas. `app/ferias/services.py:646-650`.
- **PAs distintos, mesmo colaborador.** As duas operações podem adquirir travas independentes. A trava advisory existente por colaborador é usada pela criação e edição dos ciclos, mas `_trocar_janela` não a adquire. `app/ferias/services.py:471-487,723-748,859-860`.

O modelo `AgendamentoFerias` não declara constraint de exclusão de intervalos. Existe uma guarda de sobreposição Python, consultada no `save()`. `app/ferias/models.py:396-449,456-459`.

A constraint existente protege **Ausencia**, pela unicidade de `(colaborador, tipo, data)` entre linhas não rejeitadas. `app/ponto/models.py:831-846`.

Interleaving residual possível, deduzido do código:

1. A e B, de PAs diferentes, tentam ocupar a mesma janela futura. Ambas passam pelo veto inicial antes de enxergar o novo espelho da outra. `app/ferias/models.py:428-437`.
2. Ambas gravam suas datas. A constraint das ausências protege a duplicidade de cada dia. `app/ferias/models.py:444-449`; `app/ponto/models.py:842-846`.
3. A colisão no espelho é convertida em `AusenciaInvalida`. O materializador captura essa exceção e encaminha a recusa à Pauta do DP. `app/ponto/services/ausencia.py:705-724,1614-1632`.

**Estado possível:** dois agendamentos sobrepostos, ambos contabilizados nos respectivos PAs, com dia de um deles sem ausência própria aprovada. A reprodução concorrente efetiva desse cenário nesta cópia [nao verificado].

A corrida do espelho de férias com outro escritor também está registrada na O10-D-FERIAS-NO-MEIO-DA-PERMUTA. `app/docs/BACKLOG.md:2806`.

## 3. Acervo órfão e ValidationError

### Acervo órfão

HJ-091 introduziu a FK `Ausencia.agendamento_ferias`, usada para identificar a origem da ausência. `app/ponto/models.py:799-805`.

A remarcação apaga pela origem as linhas que saíram da janela e materializa as faltantes da nova janela. `app/ferias/services.py:742-746`; `app/ponto/services/ausencia.py:1585-1629,1677-1691`.

O comando de conferência é:

```text
python manage.py tripwire_status_ferias
```

Ele chama `ferias_espelho_x_agendamento()` e publica:

- `ferias_ausencia_sem_agendamento`
- `ferias_dia_sem_ausencia`

O passivo retira o OK e é indicado para a lista do DP. `app/ferias/management/commands/tripwire_status_ferias.py:41-67`. O vigia também publica os dois contadores. `app/chamados/management/commands/vigiar_fio_morto.py:111-114,281-305`.

**Residual distinto do achado original.** O contador reverso usa apenas `(agendamento_ferias_id, data)`. Uma ausência vinculada ao agendamento de outro colaborador é denunciada no primeiro sentido, mas pode mascarar o dia faltante no segundo. `app/ferias/services.py:150-163`.

A correção desse residual cabe dentro do próprio contador, incluindo `colaborador_id` na identidade da cobertura.

### ValidationError

Na remarcação, a guarda de sobreposição levanta `ValidationError`. O `atomic` desfaz a limpeza e a view devolve a mensagem de recusa. `app/ferias/models.py:432-437`; `app/ferias/services.py:723-748`; `app/ferias/views.py:741-752`.

Já há teste específico para a classe de 500 da fila. `app/ponto/tests/test_hj091_ferias_derivadas.py:598-613`.

**Residual da mesma classe em portas vizinhas.** O agendamento individual e o lote capturam apenas `RecusaNaPorta`. Entre a validação da janela e o `objects.create()`, uma recusa tardia do `save()` ainda poderia subir como `ValidationError`. `app/ferias/services.py:584-594`; `app/ferias/views.py:314-317,688-693`.

O caminho do lote é Férias → Férias em lote → Agendar em lote → Confirmar. `app/templates/ferias/lista.html:8`; `app/templates/ferias/cancelar_admin_massa.html:10`; `app/templates/ferias/agendar_lote.html:37-50`.

A saída simples é traduzir a recusa tardia na porta `executar_agendamento`, deixando o `atomic` desfazer a tentativa e os chamadores consumirem `RecusaNaPorta`. Ocorrência em produção [nao verificado].

## 4. Remarcação sem trilha

A gravação efetiva acontece em `_trocar_janela`. Nem essa função nem a view da remarcação registram o ato de edição do agendamento. `app/ferias/services.py:711-762`; `app/ferias/views.py:741-757`.

**Autor correto:** o usuário que executou a remarcação, disponível em `request.user`. `app/ferias/views.py:711`.

Atualmente, a criação de novas ausências do espelho recebe `agendamento.agendado_por`, ou seja, o autor original do agendamento. O evento dessas ausências também recebe esse autor. `app/ferias/models.py:320-322`; `app/ponto/services/ausencia.py:1615-1620,732-740`.

As portas vizinhas existentes são:

- Cancelamento admin e correção de concluídas, que usam `registrar_log`. `app/ferias/views.py:410-417,459-465`.
- Correção administrativa de datas, que utiliza `_trilha` com foto anterior, foto posterior, justificativa e `request.user`, dentro da mesma transação. `app/ferias/views.py:534-550`.

`_trilha` utiliza o escritor canônico `core.observ.evento` e exige que a trilha tenha sido gravada. O retorno `None` provoca exceção e rollback. `app/ferias/services.py:460-468`; `app/core/observ.py:94-153`.

A tela de auditoria consome `LogAuditoria`. `app/core/views.py:682-724`.

**Desenho:** levar a trilha da correção administrativa e da remarcação para o escritor comum, com ator e motivo recebidos da borda. Capturar antes/depois sob a trava e exigir gravação antes do commit. A L-007 exige usuário, motivo e fotos do ato. `app/docs/LEIS.md:65`.

## 5. Relógio misto

A troca de janela já recebe `hoje` e o reutiliza para aviso, status do agendamento e status do PA. Essa parte foi curada. `app/ferias/services.py:718,734-748`.

A divergência permanece nas bordas:

| Caminho | Dia utilizado |
|---|---|
| Lista, seção e remarcação | `date.today()` — `app/ferias/views.py:16-20,30,118,716` |
| Aprovar solicitação | `timezone.localtime(agora).date()` — `app/ferias/views.py:812-819` |
| Cron de agendamentos | `timezone.localdate()` — `app/ferias/management/commands/sincronizar_status_ferias.py:27-38` |
| Bloqueio de batida em férias | `timezone.localdate()` — `app/ponto/utils.py:96-100` |
| Mensageria | `timezone.localdate()` — `app/api/views_mensageria.py:887,919-921` |
| Cancelamento e venda | Status calculado sem passar `hoje` — `app/ferias/services.py:671,698,951` |
| Realinhamento | `datetime.now().date()` — `app/ferias/management/commands/realinhar_concedidos_ferias.py:114-115` |

O fuso configurado é `America/Sao_Paulo`, com `USE_TZ=True`. `app/config/settings/base.py:94-96`.

Se o relógio de `date.today()` estiver em UTC, a divergência ocorre entre **21h e 00h de São Paulo**, quando UTC já está no dia seguinte. O próprio teste de aprovação exemplifica 02h UTC correspondendo às 23h locais da véspera. `app/ferias/test_hj090_volta7.py:323-339`. O fuso efetivo do processo em produção [nao verificado]. Quando os dois relógios observam o mesmo dia civil, essa diferença não ocorre.

Quem pode mudar de resultado:

| Situação | Resultado divergente |
|---|---|
| Férias começam amanhã | A tela pode retirar Editar/Cancelar enquanto o dia local ainda permite essas ações. `app/ferias/models.py:334-341` |
| Férias terminam hoje | Um leitor pode dizer concluído enquanto o outro ainda considera em gozo. `app/ferias/models.py:276-288` |
| Ciclo termina hoje ou limite vence hoje, com saldo positivo | O PA pode passar antecipadamente de em curso para adquirido ou de adquirido para vencido. `app/ferias/models.py:94-105` |
| Início daqui a exatamente 30 dias | `aviso_emitido` pode mudar de verdadeiro para falso. `app/ferias/services.py:734`; `app/ferias/situacao.py:56` |

Existe ainda a passagem da meia-noite dentro de uma mesma operação quando o escritor e a resposta tornam a consultar o relógio. A seção HTMX já dispõe de um caminho que reutiliza o dia recebido. `app/ferias/views.py:865-879`.

**Cura:** Clock Injection da L-128, usando o dia local lido uma vez na borda, propagado pelas portas e respostas. `app/docs/GLOSSARIO.md:20`; `app/docs/LEIS.md:152`.

## 6. Confirmação herdada

### Caminho real e efeito

DP envia o agendamento → colaborador visualiza as datas no Meu Atendimento → confirma ou recusa → DP remarca a janela. `app/ferias/views.py:938-1019`; `app/chamados/views.py:661-664`; `app/templates/ferias/_meu_atendimento_ferias.html:4-14`.

O escritor de remarcação preserva `confirmacao`, `confirmado_em` e `obs`. O badge Confirmado acompanha as novas datas e o botão Enviar fica oculto. `app/ferias/services.py:743-746`; `app/templates/ferias/_secao_colab.html:117-125`.

O teste R07 exige expressamente essa preservação, inclusive quando a confirmação foi gravada depois da leitura inicial da request. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.

Existe uma segunda consequência. O formulário do colaborador contém apenas agendamento e ação. A porta de resposta trava o agendamento, mas não confere a identidade da janela apresentada nem exige `aguardando` na linha travada. Uma resposta de tela antiga pode ser aplicada à janela nova. `app/templates/ferias/_meu_atendimento_ferias.html:8-14`; `app/ferias/services.py:912-931`.

### Pergunta de lei

A confirmação pertence ao agendamento ou às datas apresentadas ao colaborador? Uma mudança efetiva exige nova confirmação? Isso também vale na correção administrativa de um lançamento errado?

Resposta escrita específica localizada [nao verificado].

Se a resposta exigir confirmação da nova janela, a cura precisará resetar confirmação e carimbo na troca efetiva e verificar a identidade da janela sob trava quando chegar uma resposta. Um reset isolado ainda permite aceitar um POST antigo depois de um novo envio. `app/ferias/services.py:733-746,897-931`; `app/templates/ferias/_meu_atendimento_ferias.html:8-14`.

## 7. Buracos do selo AST

O selo atual lê exclusivamente `ferias/services.py`. `app/ferias/test_remarcar_limpa_janela_f346.py:135,203-205`.

Fugas identificadas pela leitura:

| Mutante | Motivo da fuga |
|---|---|
| `ag.data_inicio = inicio; ag.save()` em outra view | Arquivo fora do universo do selo. `app/ferias/test_remarcar_limpa_janela_f346.py:205` |
| `AgendamentoFerias.objects.update_or_create(..., defaults={'data_inicio': inicio})` | O detector contempla `update` e `bulk_update`. `app/ferias/test_remarcar_limpa_janela_f346.py:189-192` |
| `periodo.data_inicio = inicio`, sendo `periodo` um agendamento | Exclusão pelo nome da variável. `app/ferias/test_remarcar_limpa_janela_f346.py:170-178` |
| Escrita em `async def` ou no nível do módulo | A seleção exige `ast.FunctionDef`. `app/ferias/test_remarcar_limpa_janela_f346.py:167-169` |
| Chamada à limpeza dentro de `if False` | O selo verifica a presença sintática da chamada. `app/ferias/test_remarcar_limpa_janela_f346.py:196-224` |

Os mutantes existentes já cobrem `setattr`, `update`, `bulk_update`, argumentos variáveis e atribuição anotada. `app/ferias/test_remarcar_limpa_janela_f346.py:226-242`.

O selo HJ-091 percorre a árvore, mas protege as escritas da entidade Ausencia. Sua varredura é reaproveitável. `app/ponto/tests/selo_hj091.py:1-34,109-125`.

## 8. As quatro perguntas da entrada

O corte de entrada exige verificar comportamento existente, impacto medido e possibilidade de saída simples. `CLAUDE.md:233-238`. A existência de obra anterior consta dos registros de HJ-090, HJ-091 e FERIAS-2X-FILA. `app/docs/BACKLOG.md:762,2315-2317,2550`.

| Item | Já faz? | Quanto afeta | Cabe na origem? | Classe já curada/outra obra |
|---|---|---|---|---|
| Corrida | Serializa mesmo AG/PA | Consulta A | Trava comum no escritor | Saldo curado HJ-090; testes concorrentes FERIAS-2X-FILA | [nao verificado]
| Órfãos | Contador vigente | Consulta B | Lista DP; ajustar identidade do contador se demonstrado | HJ-091 |
| 500 | Remarcação traduz veto | Consulta B e reprodução do POST | Sim, tradução na porta | HJ-091 |
| Trilha | Correção admin tem; remarcação carece | Consulta C | Sim, `_trilha` no escritor | FERIAS-2X-FILA tem dívida vizinha de fotos |
| Relógio | Troca recebe dia; bordas divergem | Consulta D | Sim, Clock Injection | HJ-090 e FERIAS-2X-FILA |
| Confirmação | Preserva deliberadamente | Consulta E | Depende da resposta de lei | R07 F-346 protege o comportamento atual |
| AST | Protege somente parte do universo | Mutantes em código | Sim, ampliar o selo | Selo F-346 |

Fontes da tabela: `app/ferias/services.py:135-165,460-468,636-762`; `app/ferias/views.py:16-20,534-550,741-752`; `app/ferias/test_remarcar_limpa_janela_f346.py:107-118,163-242`. Todas as quantidades de produção [nao verificado].

### Consultas somente leitura propostas

Não necessitam de campos hipotéticos de versão ou data de alteração do agendamento. Os modelos expõem os campos utilizados abaixo. `app/ferias/models.py:119-132,309-329`; `app/core/models.py:295-307`.

**A — Sobreposição entre PAs e alcance editável.** Conta os pares e os dias-colaborador atualmente sobrepostos.

```python
from datetime import timedelta
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM
from django.utils import timezone

hoje = timezone.localdate()
vivos = AgendamentoFerias.objects.filter(status__in=STATUS_QUE_ESPELHAM)
pares = []
dias = set()

for a in vivos.select_related("periodo_aquisitivo"):
    cid = a.periodo_aquisitivo.colaborador_id
    outros = vivos.filter(
        pk__gt=a.pk,
        periodo_aquisitivo__colaborador_id=cid,
        data_inicio__lte=a.data_fim,
        data_fim__gte=a.data_inicio,
    ).exclude(periodo_aquisitivo_id=a.periodo_aquisitivo_id)
    for b in outros:
        pares.append((a.pk, b.pk))
        d = max(a.data_inicio, b.data_inicio)
        while d <= min(a.data_fim, b.data_fim):
            dias.add((cid, d))
            d += timedelta(days=1)

print(len(pares), len({c for c, d in dias}), len(dias))
print(vivos.filter(status="agendado", data_inicio__gt=hoje)
      .values("periodo_aquisitivo__colaborador_id").distinct().count())
```

Mede anomalias presentes e população editável. A origem histórica concorrente de cada anomalia [nao verificado]. `app/ferias/models.py:309-329,334-338`.

**B — Acervo, saldo e cobertura.** Usa os próprios contadores existentes. `app/ferias/services.py:116-165`.

```python
from ferias.services import (
    ferias_concedidos_x_soma,
    ferias_espelho_x_agendamento,
)

print({k: len(v) for k, v in ferias_concedidos_x_soma().items()})
print({k: len(v) for k, v in ferias_espelho_x_agendamento().items()})
```

A quantidade histórica de HTTP 500 não pode ser obtida desses modelos [nao verificado].

**C — Trilha existente e universo sujeito a remarcação.** `app/core/models.py:295-307`; `app/ferias/models.py:309-329`.

```python
from core.models import LogAuditoria

LogAuditoria.objects.filter(
    modelo="AgendamentoFerias", acao="editar"
).values(
    "objeto_id", "usuario_id", "descricao",
    "valor_antes", "valor_depois", "criado_em"
)
```

A consulta A fornece o universo editável atual. O agendamento possui `criado_em`, sem timestamp próprio de remarcação. O número exato de remarcações sem trilha [nao verificado].

**D — Impacto de um dia de diferença no relógio.** Compara os juízes reais para o dia civil `d` e o seguinte. `app/ferias/models.py:65-105,255-288,334-341`; `app/ferias/services.py:59-70`.

```python
from datetime import timedelta
from ferias.models import (
    PeriodoAquisitivo, status_de_periodo, status_por_data, vencendo,
)
from ferias.services import em_gozo_hoje

d = hoje
amanha = d + timedelta(days=1)

mudam_gozo = (
    set(em_gozo_hoje(d).values_list("pk", flat=True))
    ^ set(em_gozo_hoje(amanha).values_list("pk", flat=True))
)
mudam_status_ag = [
    a.pk for a in vivos
    if status_por_data(a.data_inicio, a.data_fim, d)
    != status_por_data(a.data_inicio, a.data_fim, amanha)
]
mudam_pa = [
    p.pk for p in PeriodoAquisitivo.objects.all()
    if (status_de_periodo(p, d), vencendo(p, hoje=d))
    != (status_de_periodo(p, amanha), vencendo(p, hoje=amanha))
]
mudam_aviso = vivos.filter(data_inicio=d + timedelta(days=30))
```

O último filtro mede a fronteira da regra de aviso de 30 dias. `app/ferias/services.py:734`; `app/ferias/situacao.py:56`.

**E — Confirmação exposta à remarcação.** `app/ferias/models.py:324-329`.

```python
from django.db.models import Count

vivos.filter(
    status="agendado",
    data_inicio__gt=hoje,
    confirmacao__in=["aguardando", "confirmado", "recusado"],
).values("confirmacao").annotate(
    agendamentos=Count("pk"),
    colabs=Count("periodo_aquisitivo__colaborador_id", distinct=True),
)
```

Para o subconjunto de correções administrativas auditadas, comparar as fotos de `LogAuditoria.

[truncado em 20000 de 32201 caracteres]

## 19/12 18:36 · sessao a532c1ff9465 · UI-PILULA-HE-CENTRAL-SALDO · leitura · origem=Code

RESUMO: achado | proximo: medir a exposicao e reunir as curas de navegacao numa fatia | onde: app/ponto/services/gestao_he.py:459

# UI-PILULA-HE-CENTRAL-SALDO

Hash informado: `90bcd7bdb85cdee424a6551a0170cd1636ad5d2d`. A identificação pelo Git está [nao verificado], pois a cópia disponibilizada não contém metadados do repositório. A análise foi exclusivamente de leitura.

## 1. Conferência dos sete itens

| Item | Existe na cópia? | Caminho real e resultado |
|---|---|---|
| **1. Ano fora da faixa** | Sim, condicionalmente. | O href leva empresa, mês e ano. O destino substitui o ano explícito inválido pelo ano da competência corrente. Pode abrir outro período. `app/templates/chamados/painel_gestao.html:109`, `app/core/sanitiza.py:34-35`, `app/ponto/views.py:936-942`. |
| **2. Pílula envelhecida** | Sim. | A Central lê as decisões vigentes. Entre a renderização e o clique pode acontecer uma decisão, relavra ou entrega do TXT. A Gestão relê os dados e apresenta o novo resultado sem informar a diferença em relação ao anunciado. `app/ponto/services/gestao_he.py:475-497`, `app/ponto/views.py:942,961-976`. |
| **3. Staff recebe 404** | Sim. Também alcança Relatórios. | Staff passa pela Central, recebe a pílula e a Gestão exige `ver_folha` ou `autorizar_he`. O card de Relatórios apresenta o mesmo descompasso para quem possui somente `ver_relatorios`. `app/chamados/views.py:38-41,756-760,796-802`, `app/ponto/views.py:922-924`, `app/relatorios/views.py:21-24,49-57`. |
| **4. Chave escrita à mão** | Sim. | O contador acessa diretamente `vivo.get((colab, str(data)))`. A Gestão usa `estado_do_dia`, acessor já existente para essa pergunta. Com os estados válidos do model, as respostas coincidem atualmente. `app/ponto/services/gestao_he.py:92-107,302,492-494`, `app/ponto/models.py:1339-1355`. |
| **5. Testes incompletos** | Parcialmente curado. | O travessão já tem teste de apresentação e href. Falta seguir esse href e conferir o destino. A invalidação do TXT tem teste de consultas, mas falta a sequência completa de entrega, invalidação e reemissão pela Central. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351,372-399`. |
| **6. Zero da primeira empresa** | Sim, inclusive protegido por teste. | Na ausência de destaques, o serviço seleciona `itens[:1]`. A pílula mostra o nome e abre somente o recorte dessa empresa. `app/ponto/services/gestao_he.py:504-521`, `app/templates/chamados/painel_gestao.html:109-112`, `app/chamados/tests/test_atalho_he_na_central.py:397-399`. |
| **7. Relatórios abre competência diferente** | Sim. | O card apresenta os recortes calculados pelo serviço, mas possui um href genérico. A Gestão escolhe a primeira empresa visível e sua competência corrente. `app/relatorios/views.py:43-57`, `app/templates/relatorios/index.html:113-135`, `app/ponto/views.py:925-942`, `app/colaboradores/queries.py:78-87`. |

### Precisões importantes

**Item 1.** O defeito depende de o ano inválido solicitado diferir do ano corrente usado como default. Com a competência corrente 01/2102, uma pílula natural de 12/2101 pendente abriria 12/2102. Se a competência corrente for de 2101, o default também poderá ser 2101 e o endereço funcionar. Em 2026, o caminho ordinário da pílula não produz essa fronteira. Ocorrência real [nao verificado]. `app/ponto/janelas.py:36-45,78-84`, `app/ponto/services/he_pendente_lavrado.py:330-345`, `app/ponto/views.py:936-942`.

**Item 6.** Existe outro caso dentro do mesmo defeito. `correntes` é um conjunto global de competências. Se A está na competência 12 e B está na 11, ambas zeradas, a presença da corrente de B pode fazer aparecer o zero da anterior de A. O resultado omite B. `app/ponto/services/gestao_he.py:470-482,502-512`.

**Item 7.** O erro já tem cenário representado nos testes. Em 25/09, a competência corrente é 10, enquanto a anterior 09 ainda tem pendências. O teste confere o contexto produzido, sem seguir o link de Relatórios até a Gestão. `app/ponto/tests/test_tela_gestao_he_filtros.py:314-342`.

## 2. Quem pode decidir sobre a competência errada

| Item | Consequência demonstrável |
|---|---|
| **1** | Troca silenciosa de competência quando ocorre a condição de fronteira. `app/ponto/views.py:936-942`. |
| **7** | Troca de competência e potencialmente de empresa, inclusive com calendário normal. `app/templates/relatorios/index.html:113-128`, `app/ponto/views.py:925-942`. |
| **2** | Competência preservada, porém a situação pode ter mudado, inclusive para entregue. `app/ponto/services/gestao_he.py:475-497`, `app/ponto/views.py:942`. |
| **3** | Beco de navegação com 404. `app/ponto/views.py:922-924`. |
| **4** | Duplicação da leitura da chave, com respostas atualmente equivalentes para os estados definidos no model. `app/ponto/services/gestao_he.py:98-107,493-494`. |
| **5** | Lacuna de prova automatizada. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351`. |
| **6** | Apresentação incompleta do universo de empresas com zero. O href corresponde ao recorte efetivamente nomeado. `app/ponto/services/gestao_he.py:502-512`, `app/templates/chamados/painel_gestao.html:109-112`. |

Os itens **1 e 7 alcançam uma decisão real** porque o formulário da Gestão leva o colaborador, dia e minutos exibidos pela tela aberta. A view entrega esses dados à porta de HE, que grava a decisão e recalcula o dia. A origem da navegação não participa dessa conferência. `app/templates/ponto/gestao_he.html:261`, `app/ponto/views.py:533-540`, `app/ponto/portas/he.py:226-251`.

Decisões efetivamente tomadas por esse caminho em produção [nao verificado].

## 3. Entrada de obra

| Item | Já faz? Classe anterior | Cabe na origem? |
|---|---|---|
| 1 | O tratamento de entrada inválida sem exceção já existe. Resta a substituição silenciosa do recorte. `app/core/sanitiza.py:11-35`, `app/docs/RELATO.md:9491`. | Sim. Validação explícita na entrada da Gestão. |
| 2 | A leitura da decisão viva e a manutenção da foto anterior já foram curadas. Resta a mudança entre os dois GETs. `app/ponto/services/gestao_he.py:69-107`, `app/ponto/services/he_pendente_lavrado.py:330-345`. | Sim. Comparação e aviso no destino. |
| 3 | `BO-GESTAO-HE-ACESSO` curou a porta para quem possui apenas `autorizar_he`. Resta a visibilidade indevida. `app/docs/BACKLOG.md:1978`, `app/ponto/tests/test_bo_gestao_he_acesso.py:29-40`. | Sim. Reutilizar a permissão da porta nos dois emissores. |
| 4 | O acessor canônico já existe. `app/ponto/services/gestao_he.py:98-107`. | Sim. Uma substituição na expressão do contador. |
| 5 | Há cobertura parcial na Central e cobertura de reemissão em Folha. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351`, `app/folha/tests/test_inventario_folha.py:356-433`. | Sim. Completar os testes de percurso. |
| 6 | O zero único é comportamento deliberadamente testado. `app/chamados/tests/test_atalho_he_na_central.py:204-215,397-399`. | Sim. Preservar a identidade das empresas dentro do recorte zerado. |
| 7 | A obra anterior resolveu os links da Central por empresa. O card de Relatórios conservou o destino genérico. `app/docs/BACKLOG.md:2292-2293`, `app/templates/relatorios/index.html:113`. | Sim. Consumir os mesmos atalhos da Central. |

### Quanto afeta

**Todos os volumes dos itens 1 a 7 em produção estão [nao verificado].**

O único volume fornecido é o saldo da competência 10, com **930 dias sem TXT vigente**, no item 8 do anexo. O recorte do lavrador contempla a corrente e a anterior ainda não entregue. Seu encaminhamento está registrado para a lista do DP. `app/ponto/services/he_pendente_lavrado.py:330-345`, `app/docs/BACKLOG.md:2293`.

A entrada exige medida antes de abrir obra, com saída simples para impacto inferior a dez e ausência de exportada errada. `CLAUDE.md:233-238`, `app/docs/CORTES.md:736,743,792`.

### Consulta de produção proposta, somente leitura

A medida comum pode usar diretamente os leitores reais, recuperando quantidade de colaboradores, dias e minutos por empresa e competência. Os campos persistidos utilizados existem em `app/inteligencia/models.py:81-96`, `app/colaboradores/models.py:40-46,86-95` e `app/ponto/models.py:1352-1369`. A forma do JSON está em `app/ponto/services/he_pendente_lavrado.py:98-122,182-183`.

```python
from django.utils import timezone
from colaboradores.queries import empresas_visiveis
from folha.export import competencia_entregue
from ponto.services import gestao_he as G
from ponto.services import he_pendente_lavrado as L

def medir():
    hoje = timezone.localdate()
    empresas = list(empresas_visiveis())
    painel = G.pendentes_na_central(empresas, hoje)
    recortes = {}

    for empresa in empresas:
        for indice, (mes, ano) in enumerate(
            L.competencias_a_lavrar(empresa, hoje)
        ):
            if competencia_entregue(empresa.pk, mes, ano):
                continue

            foto, _ = L.ler(empresa, mes, ano)
            chave = (empresa.pk, mes, ano)

            if foto is None:
                recortes[chave] = (indice == 0, None, {})
                continue

            vis = G.enriquecer(
                foto, limite=empresa.limite_decisao_he_min
            )
            dias = {
                (c["colab"], d["data"]): d["minutos"]
                for c in vis["colabs"]
                for d in c["dias"]
                if d["estado"] == "sem_decisao"
            }
            recortes[chave] = (
                indice == 0,
                vis["totais"]["sem_decisao"],
                dias,
            )

    return painel, recortes
```

Fontes das funções utilizadas: `app/ponto/services/gestao_he.py:234-234,380-394,459-522`, `app/ponto/services/he_pendente_lavrado.py:313-345`, `app/folha/export.py:668-707`.

| Item | Medida de leitura a produzir |
|---|---|
| **1** | Contar atalhos cujo `ano` esteja fora de 2000–2100. Consultar `MetricaSnapshot` pela chave `he_pendente` e `data_ref__year__lt=2000` ou `data_ref__year__gt=2100`. Isso mede candidatos, não cliques efetivos. `app/core/sanitiza.py:34-35`, `app/inteligencia/models.py:87-91`. |
| **2** | Repetir `medir()` em dois instantes. Comparar as triplas, números e conjuntos de dias. Registrar mudanças de entrega, aparecimento de foto e decisões intervenientes. `app/ponto/models.py:1368-1369`, `app/ponto/services/he_pendente_lavrado.py:287-319`, `app/folha/models.py:80-98`. |
| **3** | Contar usuários ativos aceitos por `_is_gestor` que falham em `tem_acao(u, 'ver_folha', 'autorizar_he')`. Repetir para usuários aceitos por `ver_relatorios`. `app/chamados/views.py:38-41`, `app/colaboradores/mixins.py:322-331`, `app/relatorios/views.py:21-24`, `app/core/views_usuarios.py:98,160,228-230`. |
| **4** | Comparar o número de cada atalho ao `vis['totais']['sem_decisao']` da mesma tripla. Separar travessão de zero. `app/ponto/services/gestao_he.py:389,483-497`. |
| **5** | Contar recortes com foto ausente, além de triplas com registros de `ExportacaoDominio.reexportacao=True`. A vigência deve ser apurada por `competencia_entregue`. `app/folha/models.py:75-98`, `app/folha/export.py:668-707`. |
| **6** | Identificar competências totalmente zeradas e comparar todas as empresas correntes com os atalhos efetivamente emitidos. Unidade de impacto aqui é empresa/competência omitida. `app/ponto/services/gestao_he.py:502-512`. |
| **7** | Comparar cada tripla anunciada com `(primeira_empresa.pk, mês_corrente, ano_corrente)` do destino genérico. Somar colaboradores distintos, dias e minutos dos recortes divergentes. `app/templates/relatorios/index.html:113-128`, `app/ponto/views.py:925-942`. |

Consulta executada e resultados numéricos [nao verificado].

## 4. Censo fechado de escritores e leitores

### Mapa vivo de decisões

| Operação | Sítio |
|---|---|
| Escritor do mapa em memória | `estado_por_dia`, carregando `DecisaoHE.objects.vigentes()`. `app/ponto/services/gestao_he.py:92-95`. |
| Acessor canônico | `estado_do_dia`. `app/ponto/services/gestao_he.py:98-107`. |
| Leitor Gestão | `enriquecer`. `app/ponto/services/gestao_he.py:272,302`. |
| Leitor Central | `pendentes_na_central`. `app/ponto/services/gestao_he.py:492-494`. |
| Leitor Espelho | `app/ponto/services/espelho.py:961-966`. |
| Leitor porta do TXT | `app/folha/porta_export.py:205-242,708-712`. |
| Leitor retenção individual | `app/folha/export.py:1113-1137`. |

A fonte persistida desse mapa é `DecisaoHE`. A escrita de estado é realizada pela porta `_gravar`, com revogação pela porta `_marcar_revogada`. A vigência é respondida pelo queryset `vigentes()`. `app/ponto/portas/he.py:44,415`, `app/ponto/models.py:1315-1319`.

### Mapa de apresentação da pílula

**Um escritor e dois chamadores de produção identificados.**

| Campo | Escritor | Leitores |
|---|---|---|
| `empresa`, `nome`, `mes`, `ano`, `rotulo`, `pendentes` de cada atalho | `app/ponto/services/gestao_he.py:475-512` | Central, `app/templates/chamados/painel_gestao.html:108-112`. |
| `recortes`, total `pendentes` | `app/ponto/services/gestao_he.py:508-515` | Relatórios, `app/templates/relatorios/index.html:117-128`. |
| `sem_retrato`, `tem_retrato`, `todas_entregues` | `app/ponto/services/gestao_he.py:510-519` | Relatórios, `app/templates/relatorios/index.html:117-132`. |
| `mostrar_empresa` | `app/ponto/services/gestao_he.py:521` | Central, `app/templates/chamados/painel_gestao.html:112`. |

Chamadores do produtor `pendentes_na_central`:

- Central — `app/chamados/views.py:796-801`.
- Relatórios — `app/relatorios/views.py:43-49`.

Consumidores de teste — `app/chamados/tests/test_atalho_he_na_central.py:66-215,263-420` e `app/relatorios/tests/test_index_enxuto.py:97-118`.

### Total por empresa

Há três representações a considerar na cura.

| Representação | Escrita | Leitura |
|---|---|---|
| Total histórico da foto | `_totais_do_retrato` e `lavrar`. `app/ponto/services/he_pendente_lavrado.py:120-122,238-258`. | `ler`, no mesmo serviço, `:313-319`. |
| Total vivo da pílula | `pendentes_na_central`. `app/ponto/services/gestao_he.py:483-497`. | Central e Relatórios, nos sítios acima. |
| Total exibido na Gestão | `enriquecer`. `app/ponto/services/gestao_he.py:305,369,389`. | HTML `app/templates/ponto/gestao_he.html:57,61,83,347` e PDF `app/ponto/views.py:854,858`. |

A foto é publicada pelo lote e pela relavra individual. Também há chamadores de publicação em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:36-60` e na revogação de HE em `app/ponto/portas/he.py:502,550`. A relavra individual conserva `calculado_em` e altera `relavrado_em`, detalhe relevante para o item 2. `app/ponto/services/he_pendente_lavrado.py:287-310`.

## 5. Fatia proposta

**Uma única fatia de consistência entre atalho e destino comporta os itens 2, 3, 4, 5, 6 e 7.** O item 1 cabe como validação simples na mesma entrada, com a ressalva de impacto indicada na Entrada de Obra. Os sítios comuns são `app/ponto/services/gestao_he.py:459-522`, `app/ponto/views.py:922-983` e os dois templates consumidores.

### Desenho mais curto

1. **Contagem.** Trocar o acesso manual ao mapa por `estado_do_dia(...) == 'sem_decisao'`. `app/ponto/services/gestao_he.py:492-494`.
2. **Endereço.** Preparar um único endereço por atalho, com empresa, mês, ano e número anunciado, incluindo um marcador para retrato ausente. Central e Relatórios consomem esse endereço. `app/ponto/services/gestao_he.py:495-522`, `app/templates/chamados/painel_gestao.html:109`, `app/templates/relatorios/index.html:113-128`.
3. **Permissão.** Usar `tem_acao(user, 'ver_folha', 'autorizar_he')` nas duas views antes de calcular e oferecer a pílula. Já existe o mesmo precedente na Tarefa do Dia. `app/chamados/services/tarefa_do_dia.py:1150-1161`, `app/chamados/views.py:796-801`, `app/relatorios/views.py:43-57`.
4. **Clique.** Preservar a tripla e comparar o número anunciado com o recém-carregado, incluindo ausência de foto e mudança de elegibilidade por entrega. Exibir aviso quando houver diferença. Aplicar o aviso na apresentação da Gestão. `app/ponto/views.py:936-976`, `app/templates/ponto/gestao_he.html:42-57`.
5. **Zero.** Minha proposta é preservar um único zero visual por competência, acompanhado dos links identificados das empresas correntes zeradas. A seleção precisa carregar a condição de corrente por empresa. Isso permite manter o comportamento visual desejado pelo teste e corrigir a omissão. `app/ponto/services/gestao_he.py:470-482,502-512`, `app/chamados/tests/test_atalho_he_na_central.py:397-399`.
6. **Ano.** Manter a faixa técnica existente e distinguir parâmetro ausente de parâmetro explícito inválido. Este último recebe aviso ou erro de validação. O default ausente continua vindo de `janela_atual`. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:936-938`.

A comparação do item 2 mede a promessa numérica apresentada ao usuário. Uma alteração na identidade dos dias que conserve a mesma quantidade exige uma comparação adicional dos conjuntos caso venha a ser necessária. `app/ponto/services/gestao_he.py:493-494`.

### Escritores e leitores dos campos tocados

Campos novos propostos são transitórios, preparados pelo serviço de apresentação.

| Campo | Escritor proposto | Leitores propostos |
|---|---|---|
| Identidade `empresa`, `mes`, `ano` | `pendentes_na_central` | Ambos os templates e `gestao_he`. |
| `url`, `esperado` | `pendentes_na_central` | Ambos os templates. `gestao_he` recebe `esperado`. |
| `corrente`, agrupamento dos zeros | `pendentes_na_central` | Ambos os templates. |
| Permissão de ver Gestão | Views Central e Relatórios, consultando `tem_acao` | Seus templates. |
| Aviso de mudança | `gestao_he` | Template da Gestão. |

Sítios da proposta: `app/ponto/services/gestao_he.py:475-522`, `app/chamados/views.py:796-802`, `app/relatorios/views.py:43-57`, `app/ponto/views.py:922-983`.

### Arquivos

- `app/ponto/services/gestao_he.py`
- `app/ponto/views.py`
- `app/chamados/views.py`
- `app/relatorios/views.py`
- `app/templates/chamados/painel_gestao.html`
- `app/templates/relatorios/index.html`
- `app/templates/ponto/gestao_he.html`
- `app/chamados/tests/test_atalho_he_na_central.py`
- `app/ponto/tests/test_tela_gestao_he_filtros.py`
- `app/relatorios/tests/test_index_enxuto.py`

Há outros sítios da mesma validação de ano no PDF, na ciência por competência e no pedido de autorização por período. Se a medida justificar a cura completa dessa classe dentro de Gestão de HE, incluir as entradas de `app/ponto/views.py:584-600,652-670,793-809`.

## 6. Casos de teste e mutantes [nao verificado]

Casos propostos para os módulos acima.

| Caso | Resposta esperada | Mutante que deve morrer |
|---|---|---|
| Ano explícito 1999 ou 2101, default 2026 | Aviso de parâmetro inválido. | Substituir silenciosamente pelo default. |
| Ano válido nos limites e parâmetro ausente | Preservar o válido. Ausente usa a janela da empresa. | Rejeitar limite válido ou usar mês civil. |
| Central carrega 2, admin decide um dia, segue href | Mesmo recorte, total 1 e aviso de mudança. | Ignorar o número anunciado. |
| Central carrega travessão, usuário segue href | Empresa e competência corretas, mensagem de retrato ausente. | Converter ausência em zero. |
| Foto aparece depois da renderização | Aviso de atualização, novo número da mesma tripla. | Tratar travessão como zero conhecido. |
| TXT vigente, invalidado, reemitido | Recorte desaparece, reaparece e desaparece. Link antigo informa mudança de situação. | Usar `ExportacaoDominio.exists()` como juiz. |
| Staff sem as duas permissões | Nenhum atalho de Gestão oferecido, acesso direto recusado. | Confundir staff com permissão de HE. |
| Usuário com somente `ver_folha` e usuário com somente `autorizar_he` | Ambos abrem Gestão, somente o segundo recebe os botões de decisão. | Trocar OR por AND. |
| Ausência de decisão, autorizado, recusado e revogado | Contador e tela concordam respectivamente em pendente, decidido, decidido e pendente. | Chave invertida, estado da foto ou decisão revogada ainda vigente. |
| Empresas A e B com corrente zerada | Zero visual identifica amb

[truncado em 20000 de 25069 caracteres]

## 19/12 18:35 · sessao e52edeca71ca · BO-ROTULO-FILA-DO-VERIF-C6 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e abrir fatia de rotulos, filtro e guarda do modal | onde: app/api/views.py:1113, app/relatorios/pdf_chamados.py:116, app/chamados/views.py:1445

## 1. Conferência dos cinco itens

Os cinco itens conservam pendências na cópia examinada. O BACKLOG mantém a obra aberta e registra a obra-mãe como no ar em 19/12. `app/docs/BACKLOG.md:2730-2731`

### Item 1 — API e aplicativo

**Existe.** O titular autenticado recebe seus chamados em `/api/chamados/v2/`, dentro da janela de visibilidade. `app/api/views.py:952-994`, `app/chamados/services/janela_colab.py:49-74`

| `status` | `status_display` atual |
|---|---|
| aberto | Aberto |
| em_analise | em_analise |
| registrado | registrado |
| resolvido | Resolvido |
| fechado | Fechado |
| cancelado | cancelado |
| superado | superado |

O mapa ainda contém `em_atendimento → Em atendimento`, código ausente das escolhas atuais do modelo. `app/api/views.py:1112-1116`, `app/chamados/models.py:42-50`

Os três campos crus nas respostas da mensageria também permanecem:

- `status_local`, em pendências. `app/api/views_mensageria.py:430`
- `situacao`, na consulta da pessoa. `app/api/views_mensageria.py:1101`
- `estado`, no histórico do chamado. `app/chamados/services/historico.py:158`, `app/api/views_mensageria.py:2189`

Texto efetivamente exibido pelo APK e recebido pelo destinatário da mensageria [nao verificado].

### Item 2 — PDF do histórico

**Existe em dois lugares.** Usuários autenticados com `ver_relatorios` recebem o PDF contendo códigos como `em_analise` e `superado` na linha do chamado e, quando aplicado, no bloco **Filtros aplicados**. `app/relatorios/views.py:925-934`, `app/relatorios/pdf_chamados.py:82-90`, `app/relatorios/pdf_chamados.py:113-125`

O HTML já usa `estado_no_registro` e apresenta **Encerrado em** para o carimbo. `app/templates/relatorios/historico_chamados.html:122-130`

Há ainda uma apresentação pública dos metadados do PDF pelo hash, que imprime `filtros_json`, incluindo eventual código de estado. `app/chamados/views.py:1223-1260`, `app/templates/chamados/verificar_pdf.html:50`

### Item 3 — Estado na URL fora do seletor

**Existe.** O seletor atual oferece cinco opções, incluindo Todos. `app/templates/relatorios/historico_chamados.html:55-61`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/chamados/catalogo/motor.py:29-31`

| Estado recebido | Texto da opção atual |
|---|---|
| vazio | Todos |
| aberto | Com o DP |
| em_analise | Em apuracao |
| resolvido | Encerrado · Resolvido |
| fechado | Encerrado · Fechado |
| registrado | Ausente |
| cancelado | Ausente |
| superado | Ausente |

Com colaborador encontrado, HTML e PDF aplicam igualdade pelo literal recebido. Um valor arbitrário também entra na consulta. O seletor fica sem opção correspondente e o envio seguinte pode perder o recorte. `app/relatorios/views.py:790-818`, `app/relatorios/views.py:967-991`, `app/templates/core/_btn_pdf.html:38-42`

A gestão possui contrato próprio. `historico` representa resolvido e fechado, `cancelados` representa cancelado e os demais valores seguem por igualdade. O chip apresenta **Encerrados** para qualquer outro valor explícito, inclusive `registrado`. `app/chamados/services/painel.py:300-324`, `app/templates/chamados/painel_gestao.html:156-163`

### Item 4 — Vocabulário legado

**Existe.**

| Leitor | Público e texto atual | Prova |
|---|---|---|
| Detalhes GLPI e local | Titular e gestor. **Aberto em**, **Resolvido em**, quando há carimbo, e **Este chamado está fechado**, conforme ramo do formulário | `app/templates/chamados/detalhe.html:60-61`, `:122`, `:153`, `app/templates/chamados/detalhe_local.html:67-68`, `:374`, `:414` |
| Manual | Usuário autenticado. Ensina **Em análise**, **Resolvido**, **Fechado**, além das antigas pílulas | `app/core/views.py:329-331`, `app/templates/core/manual.html:207`, `:215-222`, `:247-254`, `:269-294` |
| SLA | Leitores do fio. **SLA estourado — chamado aberto há ...** | `app/chamados/management/commands/alertar_chamados_sla.py:44`, `app/templates/chamados/partials/modal_fio.html:503-515` |
| Tabela GLPI | Gestor ou titular dos tickets vinculados. **Novo**, **Em andamento**, **Em andamento (planejado)**, **Pendente**, **Resolvido**, **Fechado** | `app/chamados/views.py:345-373`, `app/chamados/glpi_client.py:126-143`, `app/templates/chamados/partials/tabela_chamados.html:43` |

O SLA tem também imprecisão temporal. As horas contam desde a última resposta do DP ou desde a criação, conforme `referencia()`. O push já diz **sem resposta há**. `app/chamados/services/sla.py:17-24`, `app/chamados/management/commands/alertar_chamados_sla.py:40-50`

### Item 5 — Modal administrativo no POST recusado

**Existe. Há uma pendência adicional de autorização de leitura.**

O GET do modal exige `_is_gestor`. Na reabertura, o POST autenticado busca o chamado pelo PK e `_responder()` pode devolver `modal_fio.html` com contexto administrativo mesmo na recusa **Sem permissao para reabrir.** `app/chamados/views.py:903-909`, `app/chamados/views.py:1415-1458`

`contexto_parcial_fio()` carrega os chamados do colaborador e fixa `is_gestor=True`. O fragmento apresenta ficha, assuntos, descrições e mensagens. `app/chamados/services/fio.py:448-469`, `:697-742`, `app/templates/chamados/partials/modal_fio.html:13-14`, `:85`, `:498-515`

O cabeçalho usa **Com o DP**, **Em apuracao**, **Registrado** ou **Encerrado**. `app/templates/chamados/partials/modal_fio.html:103-113`, `app/chamados/services/verbos.py:114-123`

A regra existente de visualização está escrita em `pode_agir_chamado`: gestor vê tudo, colaborador vê o próprio chamado. A permissão de agir é contextual. `app/chamados/utils.py:68-73`

Incidência efetiva de exposição em produção [nao verificado].

## 2. Censo de fontes e leitores

A fonte canônica de apresentação é `app/chamados/services/verbos.py:100-176`. Ela responde perguntas distintas segundo a audiência.

| Código | Espera da pessoa | Rótulo do registro |
|---|---|---|
| aberto | Com o DP | Com o DP |
| em_analise | Em apuracao | Em apuracao |
| registrado | Registrado | Registrado |
| resolvido | Encerrado | Encerrado · Resolvido |
| fechado | Encerrado | Encerrado · Fechado |
| cancelado | Encerrado | Encerrado · Cancelado |
| superado | Encerrado | Encerrado · Superado |

Fonte da tabela `app/chamados/services/verbos.py:100-123`, `:162-176`.

A espera da pessoa pode ainda ser **Falta a sua resposta**, pelo predicado compartilhado de perguntas vivas aguardando texto. `app/chamados/services/verbos.py:162-167`, `app/chamados/services/fio.py:226-253`

O modelo declara os sete códigos persistidos e o catálogo mantém os conjuntos e transições. `app/chamados/models.py:42-66`, `app/chamados/catalogo/motor.py:24-31`, `:125`

### Leitores

**Já consomem a fonte canônica**

| Pergunta | Leitores |
|---|---|
| Espera com contexto do titular | `app/templates/chamados/partials/_card_atendimento.html:18`, `app/templates/chamados/detalhe.html:38`, `app/templates/chamados/detalhe_local.html:45` |
| Espera pelo código | `app/templates/chamados/fio_colaborador.html:192`, `app/templates/chamados/partials/painel_chamado_turno.html:19`, `app/templates/chamados/partials/modal_fio.html:103` |
| Registro e desfecho | `app/templates/relatorios/historico_chamados.html:122`, `app/templates/ponto/partials/painel_justificativa.html:79`, `app/chamados/services/resposta_tardia.py:61-64` |
| Verbo da fila | `app/chamados/services/painel.py:193-195`, `:384`, `:485`, `app/templates/chamados/partials/_lista_chamados.html:80-88`, `app/templates/chamados/partials/_lista_resumo.html:69-73` |
| Movimento administrativo | `app/chamados/templatetags/chamados_tags.py:98-108`, seletores em `detalhe.html:137-140`, `detalhe_local.html:394-397`, `fio_colaborador.html:272-274`, `partials/modal_fio.html:710-712`, `partials/painel_chamado_turno.html:77-79` |

Os cinco últimos templates citados pertencem a `app/templates/chamados/`.

**Mapas próprios, literais e apresentações cruas remanescentes**

| Leitor | Situação |
|---|---|
| API v2 | Mapa legado e fallback cru. `app/api/views.py:1113-1116` |
| PDF histórico | Código cru na linha e nos filtros. `app/relatorios/pdf_chamados.py:82-90`, `:116` |
| Seletor histórico | Fonte de texto correta, universo parcial. `app/chamados/templatetags/chamados_tags.py:89-94` |
| Chip gestão | Mapa parcial de recortes. `app/templates/chamados/painel_gestao.html:162` |
| Manual, detalhes e SLA | Literais descritos no item 4 |
| GLPI | Mapa dos estados remotos. `app/chamados/glpi_client.py:126-143` |
| Calendário | **Achado adicional.** Tooltip `Chamado #<pk> (<status>) — abrir` usa estado cru. `app/colaboradores/services/calendario.py:552-566`, `app/templates/colaboradores/partials/_calendario_grade.html:120` |
| Tooltips desconexos | Literal `Em analise` na data do followup, área e distância geográfica. `app/templates/chamados/detalhe.html:106`, `app/templates/chamados/fio_colaborador.html:229`, `app/templates/chamados/partials/_relatorio_geo.html:22` |

O calendário compartilhado aparece no perfil, drawer de diagnóstico e relatório de furos. Seu marcador `cadastro` representa agrupamento sob outro chamado. `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/relatorios/furos.html:44`, `app/colaboradores/services/calendario.py:560-566`

**Consumidores técnicos dos códigos**

- Filtro e ordenação JS da fila. `app/templates/chamados/partials/_lista_chamados.html:34`, `:80`, `app/templates/chamados/painel_gestao.html:401`
- Três campos JSON da mensageria já enumerados.
- Auditoria e cronologia, com descrição da transição e antes/depois. `app/chamados/models.py:330-333`, `app/templates/core/log_auditoria.html:73`, `app/chamados/services/historico.py:92`, `:195-214`
- Diagnósticos de comandos. `app/chamados/management/commands/silenciar_chamados_isentos.py:41`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:42`, `app/ponto/management/commands/reavaliar_ausencias_lancadas.py:43`, `app/ponto/services/cluster_espurio.py:258`

Censo fechado para os sítios de apresentação e serialização localizados na cópia. Consumidores externos e conteúdo efetivamente produzido pela IA [nao verificado].

## 3. Contratos do aplicativo e da mensageria

| Campo | Dependência demonstrada | Conduta proposta |
|---|---|---|
| `status_local` persistido | Motor, transições e seleção dos chamados. `app/chamados/catalogo/motor.py:24-31`, `:125` | Preservar código |
| API `status` | Serialização direta do estado. `app/api/views.py:1112` | Preservar código |
| API `status_display` | Mapa de apresentação. `app/api/views.py:1113-1116` | Ler `rotulo_para_pessoa(...)[0]` |
| API `pode_responder` | Compara código com `ENCERRADOS`. `app/api/views.py:1122` | Preservar resultado |
| Mensageria `status_local`, `situacao`, `estado` | Transporte de código. `app/api/views_mensageria.py:430`, `:1101`, `:2189` | Preservar chaves e valores, acrescentar rótulo quando necessário |

A cobrança automática da mensageria usa `verbo == 'cobrar'`. Consultas da pessoa e do histórico encaminham o conteúdo ao contexto da IA. `mensageria/nucleo/management/commands/cobrar.py:50-85`, `mensageria/nucleo/ferramentas.py:698-704`, `:1005-1008`, `mensageria/nucleo/copiloto.py:379`

**O campo destinado à mudança textual é `status_display`.** A troca preserva as comparações demonstradas no servidor. Código do APK e dependência externa das strings antigas [nao verificado].

Se a API também precisar apresentar **Falta a sua resposta**, já recebe a carga das perguntas e pode consultar `aguarda_o_colaborador()`, a mesma função usada pelo detalhe web. `app/api/views.py:1001-1010`, `app/chamados/views.py:223-241`, `app/chamados/services/fio.py:226-238`

No PDF auditável, a apresentação nova altera o conteúdo dos PDFs novos. Filtros, IDs do snapshot e documentos anteriormente emitidos devem conservar sua identidade auditável. `app/relatorios/views.py:993-1012`, `app/relatorios/pdf_chamados.py:158-177`, `app/relatorios/pdf_base.py:163-188`

## 4. Entrada de obra e medida em produção

A entrada exige medir colaboradores e dias e considerar saída simples abaixo de dez colaboradores sem dinheiro errado exportado. `CLAUDE.md:233-238`

### Já faz? Cabe na origem? A classe já foi curada?

| Item | Já faz? | Cura na origem | Situação da classe |
|---|---|---|---|
| 1 | Parcialmente | Serializador lê fonte comum | Rótulos web curados pela obra-mãe, API ainda aberta. `app/api/views.py:1113`, `app/docs/BACKLOG.md:2730-2731` |
| 2 | HTML sim, PDF pendente | Leitor do PDF usa rótulo do registro | Mesma classe de apresentação. `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/pdf_chamados.py:116` |
| 3 | Parcialmente | Validação simples e aplicador de filtro compartilhado | L6 pendente nesses dois endpoints. `app/relatorios/views.py:800`, `:975`, `app/docs/LEIS-UI.md:68-75` |
| 4 | Parcialmente | Texto da fonte, instruções do manual e frase da nota SLA | Seletor anterior curado, prosa remanescente. `app/docs/BACKLOG.md:2701`, `:2731` |
| 5 | Guarda presente no GET | Mesma guarda de leitura antes do render administrativo em POST | Classe distinta de autorização. `app/chamados/views.py:903-909`, `:1440-1453` |

### Quanto afeta?

O anexo fornecido contém a descrição dos achados. Quantidades atuais de colaboradores, dias, PDFs e recusas [nao verificado].

Consultas propostas, exclusivamente de leitura, com `Count` e `Sum` do Django ORM.

**Itens 1, 2, 3 e 4 — universo por código e dia**

```python
ChamadoColaborador.objects.values(
    'status_local', 'criado_em__date',
).annotate(
    chamados=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
)
```

Campos existentes em `app/chamados/models.py:52`, `:66`, `:81`.

Para o universo real da API, iterar os colaboradores com usuário ativo e aplicar `chamados_visiveis_colab(colab)` antes do agrupamento. Para a mensageria de pendências, usar `qs_vivos()`. `app/colaboradores/models.py:351`, `app/chamados/services/janela_colab.py:49-74`, `app/chamados/services/painel.py:135-156`

**Itens 2 e 3 — PDFs efetivamente emitidos**

```python
RegistroPDFAuditavel.objects.filter(
    tipo='historico_chamados',
    filtros_json__has_key='status',
).values(
    'gerado_em__date', 'filtros_json__status',
).annotate(
    pdfs=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
    linhas=Sum('total_registros'),
)
```

Campos existentes em `app/relatorios/models.py:40-63`. Os estados omitidos no seletor podem ser medidos excluindo `''`, `aberto`, `em_analise`, `resolvido`, `fechado`. Visitas HTML e perda efetiva do recorte [nao verificado].

**Item 4 — carimbos e notas SLA**

```python
ChamadoColaborador.objects.filter(
    resolvido_em__isnull=False,
).values('status_local').annotate(
    chamados=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
)

FollowupChamado.objects.filter(
    autor_tipo='sistema',
    conteudo__contains='SLA estourado — chamado aberto há',
).values('criado_em__date').annotate(
    notas=Count('pk'),
    colaboradores=Count('chamado__colaborador_id', distinct=True),
)
```

Campos existentes em `app/chamados/models.py:52-83`, `:1887-1918`. As notas futuras elegíveis podem ser medidas com o próprio juiz `sla.vencidos_na_fila()`. `app/chamados/services/sla.py:30-45`

**Item 5 — exposição potencial**

```python
ChamadoColaborador.objects.values('colaborador_id').distinct().count()
```

Mede titulares potencialmente alcançáveis pelo carregador do fio. `app/chamados/models.py:52`, `app/chamados/services/fio.py:448-469`

As recusas são registradas em arquivo de log pela porta `registrar`. Consulta ORM capaz de medir a incidência efetiva de POST HTMX recusado [nao verificado]. `app/core/recusa_critica.py:70-85`

## 5. Menor desenho de construção

### Fatia A — Apresentação, itens 1, 2 e 4

Cabe em uma única fatia fora de `ponto/` e `folha/`, pelo padrão **Single Source of Truth**. `app/docs/LEIS.md:60`, `:146`

- `app/api/views.py:1113` — ler `rotulo_para_pessoa`.
- `app/relatorios/pdf_chamados.py:86`, `:116` — ler `rotulo_de_registro` nas duas apresentações.
- `app/templates/chamados/detalhe.html:61`, `:153` e `detalhe_local.html:68`, `:414` — usar **Encerrado em** e **Este chamado está encerrado**, preservando os ramos.
- `app/templates/core/manual.html:207-294` — ensinar os movimentos **Assumir a apuração**, **Encerrar**, **Encerrar e arquivar** e explicar as pílulas atuais pela fonte. `app/chamados/services/verbos.py:132-158`
- `app/chamados/management/commands/alertar_chamados_sla.py:44` — usar **SLA estourado — sem resposta há**, mantendo a identificação `SLA`, o tipo de ocorrência e a chave de deduplicação. `app/chamados/services/sla.py:40-45`
- Achado adicional do calendário — acrescentar apresentação derivada para o tooltip, conservando o campo técnico e o marcador `cadastro`. `app/colaboradores/services/calendario.py:552-566`, `app/templates/colaboradores/partials/_calendario_grade.html:120`

A apresentação dos estados remotos permanece sob o contrato do GLPI. `app/chamados/glpi_client.py:126-143`

### Fatia B — Contrato de filtro, item 3

Separada porque altera aceitação e apresentação de parâmetros de consulta, além de alcançar a geração auditável do PDF. `app/relatorios/views.py:758-818`, `:938-1012`

- Extrair leitura e aplicação compartilhadas dos filtros de HTML e PDF.
- Aceitar os sete códigos válidos. Exibir a opção válida recebida pela URL como selecionada, inclusive para os três estados omitidos.
- Valor desconhecido recebe aviso explícito, com PDF recusado antes da emissão.
- Preservar os recortes agregados da gestão e corrigir o chip correspondente.

O selo existente fixa quatro estados usuais no seletor. O desenho mínimo conserva essas opções e acrescenta a opção válida quando recebida por URL. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:196-228`

### Fatia C — Autorização do modal, item 5

Separada por envolver acesso a dados e permissão contextual. `app/chamados/utils.py:68-73`, `app/chamados/views.py:903-909`, `:1440-1453`

Aplicar a guarda administrativa de leitura antes de entregar o fragmento, também nas recusas. Usuário autorizado a visualizar que recebe recusa de ação conserva o fragmento. A recusa destinada ao usuário sem acesso administrativo pode usar o envelope simples existente, com feedback sem conteúdo administrativo. `app/core/respostas.py:158-192`

### Escritores

| Campo tocado | Escritor existente ou proposto | Leitores |
|---|---|---|
| `status_local`, `resolvido_em` | `_gravar_estado`, nascimento por `abrir` e `criar`. `app/chamados/models.py:233-282`, `:1037`, `:1070`, `:1157-1196` | Censo da seção 2 |
| `status_display` | Serializador API. `app/api/views.py:1113` | APK externo [nao verificado] |
| Rótulos da mensageria | Serializadores de pendência, pessoa e histórico. `app/api/views_mensageria.py:430`, `:1101`, `:2189` | Cobrança e contexto IA conforme seção 3 |
| `status` na querystring | Seletor, submit PDF, JS da gestão. `app/templates/relatorios/historico_chamados.html:55-61`, `:80`, `app/templates/chamados/painel_gestao.html:437-466` | Views do relatório e `services/painel.py:302` |
| `filtros_json`, snapshot | Geração auditável. `app/relatorios/pdf_chamados.py:158-177` | Verificação do PDF. `app/templates/chamados/verificar_pdf.html:50` |
| `FollowupChamado.conteudo` | `_nota.anexar_ocorrencia`. `app/chamados/services/nota.py:75-109` | Fio e deduplicação SLA. `app/chamados/services/sla.py:40-45` |
| `is_gestor` no contexto | Views administrativas e `contexto_parcial_fio`. `app/chamados/services/fio.py:697-742` | Fragmento do modal |

O desenho atua em projeções, validação de entrada e guarda de acesso. Os escritores persistentes do ciclo do chamado estão declarados no selo `app/chamados/tests/test_selo_status_so_pelas_portas.py:40-53`.

## 6. Casos de teste e mutantes [nao verificado]

| Caso | Resposta espera

[truncado em 20000 de 27368 caracteres]

## 19/12 18:35 · sessao 956834a3b449 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suite e medir SQL real | onde: app/ponto/tests/test_orfao_com_par_nao_pergunta.py:39

## Relato por decisão

- **D1/D2.** O detector e a emissão consultam `pks_entradas_abertas`, alimentada por `turnos_do_colab` com corte no instante atual. Preservados o piso de meia hora, o teto, a regularização pendente e o formato do retorno. `app/ponto/utils_turno_orfao.py:9`, `:32`, `:37`, `:48`, `:54`.
- **D3.** Após a trava, a emissão elimina as evidências de entradas fechadas, recalcula o alvo remanescente e retorna `None` quando acabam os motivos. A intervenção ocorre numa cópia do contexto recebido. `app/chamados/services/disputa_emissao.py:745`, `:752`, `:756`, `:766`, `:780`.
- **D4.** A presença das chaves de evidência condiciona a releitura. A fábrica da célula conserva seu contrato. `app/chamados/services/disputa_emissao.py:756`. Selo em `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:249`.
- **D5.** O filtro por PK precede a formação do conjunto de dias, inclusive no repasse. `app/chamados/services/disputa_emissao.py:285`, `:288`, `:1472`.
- **D6.** Os selos abrangem intervalo sem saída final, outra entrada aberta no mesmo dia, saída retratada e saída sem entrada verdadeira. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163`, `:184`, `:200`, `:302`.
- **D7.** A alteração de produção ficou nos dois arquivos autorizados, conforme o inventário retornado por `git status --short`.
- **D8.** Medição detalhada abaixo.
- **D9.** Onze testes novos, com relógio congelado, incluindo a rota real `/api/ponto/bater/` e o repasse real. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:39`, `:111`, `:141`, `:271`.
- **D10.** Ajustado somente o selo CEF cuja fixture usava uma saída como entrada pendente. A fixture agora representa uma entrada aberta e fornece essa resposta no dublê da autoridade. As asserções originais foram preservadas. `app/chamados/tests/test_cef_c1_sem_banco.py:236`, `:243`, `:272`.

## D8 — Consultas

Sonda sem banco, executando o detector das duas versões sobre o mesmo colaborador, com a última entrada aberta e as cargas de consulta dubladas.

| Histórico | Base | Cura |
|---|---:|---:|
| 1 dia | 2 | 5 |
| 60 dias, 119 batidas | 2 | 5 |

A diferença corresponde à carga de células, à carga de vínculos e à leitura em lote dos PKs abertos. `app/ponto/turnos.py:3197`, `:3212`, `app/ponto/utils_turno_orfao.py:34`.

Contagem de SQL real com `CaptureQueriesContext` [nao verificado]. Pendente no ambiente de teste com banco. [nao verificado]

## Provas executadas

- `py_compile` dos quatro arquivos entregues passou. [nao verificado]
- `git diff --check`, incluindo o arquivo novo, passou. [nao verificado]
- `test_cef_c1_sem_banco` passou nos 11 testes. `app/chamados/tests/test_cef_c1_sem_banco.py:123`.
- O selo B5J passou nos sete testes, com `SimpleTestCase` dublado por `unittest.TestCase` devido à indisponibilidade do Django completo. `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:194`.
- Os seis diffs abaixo passaram em `git apply --check --recount --unidiff-zero`.

RED de integração, morte dos mutantes e suite completa [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## Mutantes

Aplicar individualmente sobre a cura, a partir da raiz da cópia.

### M1 — Detector de volta ao pareamento cru

Teste que deve falhar: `OrfaoComParTest.test_ata_do_plantao_fecha_a_saida_gravada_como_entrada`. [nao verificado]

A ata fecha o plantão com a saída gravada como E. O mutante volta a anunciar a entrada pendente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:122`.

```diff
--- a/app/ponto/utils_turno_orfao.py
+++ b/app/ponto/utils_turno_orfao.py
@@ -11 +11 @@
-    from ponto.turnos import turnos_do_colab
+    from ponto.turnos import batidas_apuraveis, parear_turnos
@@ -15 +15 @@
-    return {t.entrada.pk for t in turnos_do_colab(colaborador, None, None, ate=agora)
+    return {t.entrada.pk for t in parear_turnos(batidas_apuraveis(colaborador, fim=agora))
```

### M2 — Emissão sem releitura

Teste que deve falhar: `OrfaoComParTest.test_view_recebe_saida_offline_depois_de_detectar_a_orfa`. [nao verificado]

A saída é gravada pela view após o detector ter montado o contexto. O mutante permite o nascimento indevido da disputa. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:141`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -756 +756 @@
-    if 'orfao_14h' in motivos_lista and ('entradas_pendentes' in orfao or 'entrada_id' in entrada_sem_saida):
+    if False:
```

### M3 — Retirar o motivo mesmo com outra entrada aberta

Teste que deve falhar: `OrfaoComParTest.test_par_e_outra_entrada_aberta_no_mesmo_dia`. [nao verificado]

O mutante suprime a cobrança legítima da segunda entrada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:184`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -763 +763 @@
-        if restantes or (pendentes and entrada_id in abertas):
+        if False:
```

### M4 — Repasse sem filtro

Teste que deve falhar: `OrfaoComParTest.test_repasse_com_lista_gravada_nao_pergunta_pelo_pk_fechado`. [nao verificado]

O contexto antigo volta a autorizar a inclusão do dia pelo PK fechado. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:271`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -285,3 +284,0 @@
-    if pks:
-        from ponto.utils_turno_orfao import pks_entradas_abertas
-        pks.intersection_update(pks_entradas_abertas(disputa.colaborador))
```

### M5 — Julgar contexto sem as chaves

Teste que deve falhar: `OrfaoComParTest.test_fabrica_da_celula_sem_lista_de_entradas_preserva_motivo`. [nao verificado]

O mutante elimina a emissão legítima da fábrica da célula. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:249`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -756 +756 @@
-    if 'orfao_14h' in motivos_lista and ('entradas_pendentes' in orfao or 'entrada_id' in entrada_sem_saida):
+    if 'orfao_14h' in motivos_lista:
```

### M6 — Preservar data e hora do alvo já fechado

Teste que deve falhar: `OrfaoComParTest.test_intervalo_sem_saida_final_cobra_so_o_dia_do_turno`. [nao verificado]

O mutante conserva o alvo antigo, comprometendo o dia e a hora da cobrança remanescente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -766 +766 @@
-            if alvo['pk'] not in abertas:
+            if False:
```

## 19/12 18:34 · sessao 08be42d6b36f · - · - · origem=Ronald (tmux)

### Itens 4 e 5

- **4 — Ainda existe.** Os detalhes exibem `Aberto em`, `· Resolvido em` e `Este chamado está fechado.` O carimbo `resolvido_em` representa a saída da condição viva, inclusive por cancelamento ou superação, segundo `models.py:261-281`. O histórico já usa `Encerrado em`. `templates/chamados/detalhe.html:60-61,122,153`, `detalhe_local.html:67-68,374,414`, `templates/relatorios/historico_chamados.html:130`.
- Manual autenticado ensina nomes antigos no seletor e nas tabelas de estados. O seletor real já usa `rotulo_de_movimento`. `core/views.py:329-331`, `templates/core/manual.html:207,215-225,249-254,278-294`, `chamados/templatetags/chamados_tags.py:98-108`.
- SLA continua lavrando `⚠️ SLA estourado — chamado aberto há ...`. O relógio mede tempo desde última resposta DP ou criação. Preservar a palavra `SLA` no texto, pois `ja_avisado` a compara. `chamados/management/commands/alertar_chamados_sla.py:30-50`, `chamados/services/sla.py:17-45`.
- GLPI tem mapa remoto independente e tabela própria. `chamados/glpi_client.py:126-143`, `chamados/views.py:345-373`, `templates/chamados/partials/tabela_chamados.html:43`.
- **5 — Ainda existe e pede fatia própria.** GET do modal tem guarda `_is_gestor`. POST de reabertura autenticado pode renderizar modal administrativo em recusa, com todos os chamados e `is_gestor=True`. `chamados/views.py:903-909,1415-1457`, `chamados/services/fio.py:448-469,697-742`. O corpo inclui nome, ficha e conteúdo de chamados. `templates/chamados/partials/modal_fio.html:13-14,85,498,515`. Incidência real [nao verificado]. A recusa é registrada em arquivo de log. `core/respostas.py:181-192`, `core/recusa_critica.py:70-85`.

### Censo adicional

Tooltip do calendário exibe código cru `Chamado #<pk> (<status>) — abrir`, inclusive marcador sintético `cadastro`. `colaboradores/services/calendario.py:545-566,860`, `templates/colaboradores/partials/_calendario_grade.html:120`. Aparece no calendário do perfil, drawer diagnóstico e relatório de furos. `templates/colaboradores/calendario_partial.html:72`, `templates/colaboradores/partials/_drawer_diagnostico.html:37`, `templates/relatorios/furos.html:44`.

Há três tooltips fixos indevidos `Em analise`, em data de followup, nome da área e distância geográfica. `templates/chamados/detalhe.html:106`, `fio_colaborador.html:229`, `partials/_relatorio_geo.html:22`.

### Desenho e provas

- Detalhes: alinhar texto ao histórico, mantendo carimbo e portas. Testar quatro terminais, vivo, titular e gestor. Mutantes texto antigo, perda da data, alteração da guarda.
- Manual: consumir rótulos dos movimentos e explicar estados pela fonte comum. Teste com mapa alterado mata literal. [nao verificado]
- SLA: usar `SLA estourado — sem resposta há ...`; manter identidade do evento e palavra `SLA`. Testar chamado em análise com resposta DP, relógio reiniciado e segunda execução sem aviso duplicado. Mutantes frase antiga ou remoção do marcador. `chamados/services/nota.py:75-109`, `chamados/tests/test_sla_pela_fila.py:55-113`.
- Modal: aplicar guarda administrativa antes do retorno de fragmento, incluindo recusa HTMX. Testar autenticado sem visão administrativa, gestor com recusa de ação e retorno nativo. Mutantes guarda apenas GET, renderização anterior à guarda ou substituição da guarda de visão pela de ação.
- Calendário: acrescentar rótulo humano separado, preservar código/marcador contratual. Testar três vivos e agrupado `cadastro`, os três consumidores e mutante com código no tooltip.

Medidas somente leitura, não executadas: contagem de `ChamadoColaborador` por `status_local`, `resolvido_em__isnull` e `ticket_id_glpi__isnull`; `FollowupChamado.objects.filter(autor_tipo='sistema', conteudo__contains='SLA estourado — chamado aberto há').count()`; universo potencial do modal por `colaborador_id` distinto. `chamados/models.py:52-83,1887-1918`. Acessos reais ao manual, fragmento e GLPI [nao verificado].

Leis aplicáveis L-002 (`docs/LEIS.md:60`), UI L2 (`docs/LEIS-UI.md:23`), L4 (`:39`), L7 (`:77`) e L10 (`:120`). A cura anterior do seletor está registrada em `docs/RELATO-ARQUIVO.md:46725,46796`; a fila atual segue aberta em `docs/BACKLOG.md:2731`.

_5198 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
