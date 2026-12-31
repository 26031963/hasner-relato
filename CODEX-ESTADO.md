# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 19:10** · publicado em **31/12/2026 19:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 19:10 · sessao a71b7a0af9d7 · SMOKE-CONTAS-SETORES-INTERMITENTE · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: encaminhar para leitura final | onde: app/core/tests/test_smoke_contas_setores.py:177

**1. Cobertura dos defeitos**

- Lista permanentemente ocupada estoura o prazo da espera. `app/core/tests/test_smoke_contas_setores.py:177-186`
- Lista sem atualização continua sujeita às conferências de conteúdo e ao `afterSwap` obrigatório. O mutante apresentado falhou nos seis subtestes. `app/core/tests/test_smoke_contas_setores.py:229-231,284-295` `x_4_aval.txt:78`
- Resposta atrasada continua sujeita à conferência da identidade da gaveta e do endereço. `app/core/tests/test_smoke_contas_setores.py:294-295`
- Cliques duplos permanecem consecutivos, com conferência da sequência exata de POSTs e da previsão única. `app/core/tests/test_smoke_contas_setores.py:219,230,244-245,259,329-330`

**2. Resposta atrasada**

- A resposta de `exigir` é retida pelo navegador de teste. As duas esperas com `false` permitem abrir a outra gaveta antes da liberação. `app/core/tests/test_smoke_contas_setores.py:288-292,322-323` `app/core/tests/navegador_com_portas.py:164-176`

**3. Sobreposição de pedidos**

- `gravando` tem espera na entrada e entre conversão, busca, vínculo, desfazer, criação, classificação e recarga. `app/core/tests/test_smoke_contas_setores.py:215-249`
- `continua` tem espera na entrada de cada `gravar`, nas buscas, na redefinição e antes de exigir. O GET da lista nasce na microtarefa da resposta POST. `app/core/tests/test_smoke_contas_setores.py:254-283` `app/templates/core/config/contas_setores.html:173-180`

**4. Conferências e prazo**

- Filtro de console, conferências e prazo preservados. `app/core/tests/test_smoke_contas_setores.py:178-182,316,325-335`
- Placar informado registra 12/12 rodadas verdes e mutante vermelho. `x_4_aval.txt:64-78`

Hash da cópia sem confirmação independente. [nao verificado]

## 31/12 19:08 · sessao 66435b422b52 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code validar RED e mutante | onde: app/ponto/tests/test_intervalo_admin.py:167

- **N-1:** escala 12x36, pausa e âncora configuradas conforme a sonda. `app/ponto/tests/test_intervalo_admin.py:168`
- **N-2:** marcas corrigidas, expectativas `(2, 660)` e `(0, 660, 1)`, com preservação do vizinho. `app/ponto/tests/test_intervalo_admin.py:173`
- **N-3:** zero linhas adicionais, máximo de 153 colunas. `app/ponto/tests/test_intervalo_admin.py:167`

**Teto conferido:** 290/290 de teste e 368/368 de produto. [nao verificado]

**Mutante:** substituir `valor = acao == CONFIRMAR` por `valor = False` em `app/ponto/registro_batida.py:348`. RED esperado na afirmação posterior à confirmação [nao verificado].

Sintaxe válida. Diff entregue na cópia. Suíte e RED pendentes de certificação pelo Code. [nao verificado]

## 31/12 19:06 · sessao ad3ab70fc2d5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: não cabe | proximo: aval curto para A, B e C, seguido de nova certificação | onde: CLAUDE.md:31

**1. A LEI**

- L-004 exige escopo literal. Esgotado o teto, cabe reduzir ou encerrar (app/docs/LEIS.md:62, CLAUDE.md:231-236).
- Central: “a peca segue como esta” e “Proibido [...] mudar outro teste”. O adiamento ao próximo comboio não autoriza novas edições (anexo x_2_aval_central.txt:6-10). [nao verificado]
- Gaveta: “sobe como esta” e “sem mexer na arvore”. A volta excepcional já foi consumida (anexo x_3_aval_gaveta.txt:4-7).
- A inteira verde continua obrigatória. Comboio vermelho se separa (CLAUDE.md:175-176, .claude/skills/raias-e-pouso/SKILL.md:41-46).
- Precedente direto: dois testes derrubados pela junção receberam aval específico para quatro linhas de teste e nova leitura final (app/docs/CORTES.md:3235, app/docs/LEIS.md:824).
- **LACUNA específica:** inexiste regra expressa dispensando a contagem de volta para reparos na inteira após esgotamento do teto. A dispensa existente refere-se à volta intermediária (CLAUDE.md:150-154).

**2. O CONTEÚDO**

- **A resolve:** `markup_sem_prosa` remove comentários Django e HTML. Preserva scripts e comentários JS (app/core/censo_fonte.py:125-133). O import satisfaz o censo dos migrados (app/core/tests/test_o20_contrato_julga_codigo.py:225-231).
- Testes 01 e 02 conservam os oito filtros, quatro disparadores e unicidade dos IDs. O botão ativo plantado com filtro faltante continua vermelho (app/chamados/tests/test_contract_filtros_painel.py:28-47).
- Teste 03 continua encontrando `function atualizarPlacar`. Persiste a fragilidade de aceitar `filtros-efetivos` também em comentário JS (app/templates/chamados/painel_gestao.html:252-264, app/chamados/tests/test_contract_filtros_painel.py:49-58).
- Testes 04 e 05 conservam as exigências de atributos do recorte e autocomplete (app/chamados/tests/test_contract_filtros_painel.py:60-78).
- Confirmação experimental dos cinco testes e dos demais defeitos plantados [nao verificado]. [nao verificado]
- **B e C resolvem:** ambas as cenas já congelam 31/12 às 12h por herança. Usar instante fixo UTC elimina as chamadas acusadas, preservando a fixture (app/chamados/tests/test_resolver.py:42-44, app/chamados/tests/test_central_filtro.py:63-101, app/ponto/tests/test_smoke_gaveta_ausencia.py:104-120).

**3. OUTROS CENSOS**

A leitura executada em memória confirmou ausência de acusações adicionais por empréstimo de setup, lançamento Chromium e cobertura de portas (app/core/tests/test_selo_freeze_setup_nao_emprestado.py:115, app/core/tests/test_selo_smoke_processo.py:2555, app/core/tests/test_contract_smoke_porta.py:38).

Comando sem banco para conferir esses cinco censos conjuntamente, em ambiente com Django instalado [nao verificado]:

```bash
cd app && python -B -c 'from django.conf import settings; settings.configure(); import django, unittest; django.setup(); unittest.main(module=None)' \
  core.tests.test_o20_contrato_julga_codigo.CensoDosContratosTest \
  core.tests.test_selo_teste_sem_relogio.TesteSemRelogioTest \
  core.tests.test_selo_freeze_setup_nao_emprestado.SeloFreezeSetupNaoEmprestadoTest \
  core.tests.test_selo_smoke_processo.SmokeProcessoTest.test_todo_lancamento_de_chromium_passa_pelo_helper \
  core.tests.test_contract_smoke_porta.ContratoSmokePortaTest
```

## 31/12 19:04 · sessao cd4c7135042c · - · - · origem=Ronald (tmux)

A cabe tecnicamente: a limpeza remove apenas comentários Django e HTML, substituindo-os por espaço (`app/core/censo_fonte.py:125–133`). Preserva `<script>` e comentários JavaScript.

- 01 mantém os oito filtros e os quatro disparadores, inclusive rejeitando botão ativo com filtro faltante (`app/chamados/tests/test_contract_filtros_painel.py:28–41`).
- 02 mantém a unicidade dos IDs (`:43–47`).
- 03 continua encontrando `function atualizarPlacar`, a leitura de `filtros-efetivos` e o `.catch(` (`:49–58`, `app/templates/chamados/painel_gestao.html:252–264,297`). O comentário JS também continua presente (`:253–256`).
- 04 conserva os cinco atributos dos dois fragmentos ativos (`app/chamados/tests/test_contract_filtros_painel.py:60–67`, `app/templates/chamados/partials/_lista_chamados.html:2–5`, `_lista_resumo.html:2–5`).
- 05 mantém a exigência de `autocomplete="off"` (`app/chamados/tests/test_contract_filtros_painel.py:69–78`, `app/chamados/views.py:881–884`).

Nenhuma dessas verificações perde conteúdo ativo. A confirmação experimental de todos os defeitos plantados, incluindo os dois mencionados no aval, permanece [nao verificado].

## 31/12 19:04 · sessao b649b4100005 · - · - · origem=Ronald (tmux)

**Não cabe automaticamente.** O teto de linhas comporta A, mas o escopo do aval é literal (CLAUDE.md:31-32, app/docs/LEIS.md:62). Esgotadas as voltas, cabe reduzir ou encerrar (CLAUDE.md:231-236,277-281).

- A regra de retorno ao construtor sem gastar verificador refere-se à volta do meio (CLAUDE.md:150-154). A dispensa para a íntegra após a última volta é **LACUNA**.
- A inteira verde continua obrigatória (CLAUDE.md:175-176, .claude/skills/cura-e-selos/SKILL.md:44-51). Comboio vermelho exige separação (.claude/skills/raias-e-pouso/SKILL.md:41-46).
- Os avais fornecidos limitam expressamente a última volta. Central: “segue como esta”, “Proibido [...] mudar outro teste”. Gaveta: “sobe como esta” e “sem mexer na arvore” (anexos fornecidos; respectivos arquivos físicos [nao verificado]). [nao verificado]
- Precedente direto: dois testes derrubados pela junção receberam aval específico de quatro linhas de teste, releitura e leitura final nova (app/docs/CORTES.md:3235, app/docs/LEIS.md:824).
- A saída é pedir aval curto para os três reparos e recertificar a árvore. O próximo comboio continua condicionado à inteira verde (CLAUDE.md:175-176). [nao verificado]

## 31/12 19:00 · sessao 1171975f38bb · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: achado | proximo: Code rodar as suítes e os mutantes | onde: app/ponto/services/intervalo_admin.py:157

Diff entregue na cópia, sem commit. [nao verificado]

### K-1 a K-9

- **K-1** — Montagem de col990 com as marcas 07:00, 13:20, 14:20 e 15:20. O teste exige 440 minutos trabalhados, pausa indenizada de 60 para zero, dois turnos para um, vizinho preservado e reversão da conta. `app/ponto/tests/test_intervalo_admin.py:33`, `:68`.
- **K-2** — Montagens `aberto`, `duas_longas` e noturna do item 4 incorporadas. A noturna usa escala 6x1, das 22:40 às 07:00, e exige 440 minutos trabalhados. Seu resultado na pista permanece [nao verificado]. `app/ponto/tests/test_intervalo_admin.py:149`, `:157`, `:167`.
- **K-3** — Trava e derrubada condicionadas à marca de intervalo. Flip humano recuperou a trava anterior. A releitura conserva a recusa quando surge uma confirmação sem a trava da empresa. `app/ponto/registro_batida.py:388`, `:413`, `:436`, `:506`, `:512`; `app/ponto/services/flip_batida.py:24`.
- **K-4** — As três antecipações de trava foram examinadas individualmente.
  - `acoes_chamado.py:389` permanece necessária nas chamadas diretas. Dispensa a aquisição repetida quando a empresa já está travada. A batida é lida depois da trava do colaborador, em `:404`.
  - `fio.py:1025` permanece somente para `estado_primeiro`, porque `reler_chamado_vivo` trava o colaborador em `acoes_chamado.py:65`. A leitura das batidas ocorre posteriormente, em `fio.py:1037`.
  - `regularizacao_ext.py:106` permanece porque os alvos são lidos depois das travas, em `:130` e `:135`. Condicionar essas antecipações à marca exigiria leitura adicional ou alteração da ordem existente.
- **K-5** — Dublês completados exclusivamente com `is_intervalo`. `app/ponto/tests/test_feriado_um_juiz.py:171`, `:234`; `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:48`; `app/ponto/tests/test_resolver_f1a.py:217`; `app/chamados/tests/test_fila_validar_lote.py:52`.
- **K-6** — Selo exige três botões na linha e os três dentro do painel. `app/core/tests/test_selo_espelho_sinais.py:114`.
- **K-7** — Leitura das ofertas tolera batidas sem o atributo e exige oferta exclusivamente na saída correta. `app/colaboradores/tests/test_intervalo_admin_calendario.py:23`; `app/ponto/services/intervalo_admin.py:142`.
- **K-8** — O defeito demonstrado pela montagem aberta estava na exigência de lavratura do oráculo. Corrigido pela conclusão efetiva do motor. `app/ponto/services/intervalo_admin.py:157`.
- **K-9** — `relavrar` utiliza `apos_lavra`. Ausência da conclusão ou falha técnica recusa o ato com a frase prevista. Retirada integralmente a passagem acrescentada de `lavras_completas`. `app/ponto/services/intervalo_admin.py:157`; `app/ponto/services/fechamento.py:2323`, `:2367`, `:2382`.

### Teto

Medido por `git diff --numstat 6a41a8ed76`.

| Peça | Adições | Teto |
|---|---:|---:|
| Produto | 368 | 370 |
| Testes | 290 | 290 | [nao verificado]

Análise sintática e `git diff --check` concluídos sem erros. Nenhuma linha Python acrescentada acima de 160 colunas. Suítes, RED e mutantes [nao verificado], conforme o rito solicitado.

### Doze defeitos para plantar

Os mutantes abaixo estão especificados para o Code executar. Todos permanecem [nao verificado] quanto ao resultado da execução.

| Nº | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `turnos = [t for t in antes if t.data_turno == dia]` → acrescentar logo depois `if len(turnos) != 1: return [], 'Exige turno único.'` em `app/ponto/services/intervalo_admin.py:83`. | `test_origem_par_repetir_desfazer`, `test_oferta_e_desfazer_mesma_saida_e_custo_do_mes`. |
| 2 | `Batida.objects.filter(pk__in=dados['pks']).update(is_intervalo=valor)` → usar `dados['pks'] if valor else dados['pks'][:1]` no filtro. `app/ponto/registro_batida.py:353`. | `test_origem_par_repetir_desfazer`. |
| 3 | `if vao < motor._intra_minima(dia, bruto) - TOLERANCIA_INTRA_MIN:` → retirar `- TOLERANCIA_INTRA_MIN`. `app/ponto/services/intervalo_admin.py:65`. | `test_limites_da_pausa_devida`. |
| 4 | `if vao > 120:` → `if vao > 121:`. `app/ponto/services/intervalo_admin.py:63`. | `test_limites_da_pausa_devida`. |
| 5 | `if paga:` e `if competencia_ja_paga(*chave):` → `if False:` nos respectivos pontos. `app/ponto/services/intervalo_admin.py:58`, `:214`. | `test_entregas_recusam_as_duas_acoes`, `test_entrega_entre_batida_e_passada`. |
| 6 | `if gravada.is_intervalo and _derrubar_intervalo(gravada, acao, ator or getattr(request, 'user', None)):` → `if False:`. `app/ponto/registro_batida.py:436`. | `test_alteracao_de_qualquer_ponta_e_foto`, inclusive a confirmação concorrente sem trava. |
| 7 | `if not lavradas:` → `if not lavradas or not linhas_do_periodo(colab, dia, dia, versao='oraculo').get(dia):`. `app/ponto/services/intervalo_admin.py:163`. | `test_termina_em_entrada_e_conserva_pendencia`. |
| 8 | `if len(pares) != 1 or [b.pk for b in pares[0]] != [b.pk for b in bs]:` → trocar `len(pares) != 1` por `not pares`. `app/ponto/services/intervalo_admin.py:187`. | `test_duas_duplas_e_marca_de_trabalhou`. |
| 9 | `if not lavradas:` → `if False:`. `app/ponto/services/intervalo_admin.py:163`. | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry`. |
| 10 | Retirar `not tem_acao(ator, 'regularizar_batida') or` de `app/ponto/services/intervalo_admin.py:169` e `or not tem_acao(request.user, 'regularizar_batida')` de `app/ponto/views.py:3532`. | `test_competencia_11_e_permissao`, `test_sem_permissao_sem_botao`. |
| 11 | Inserir `return` imediatamente após `relavrar(colab, dia)` e antes de `ch, _ = ChamadoColaborador.abrir(...)`. `app/ponto/services/intervalo_admin.py:223`. | `test_passada_celular_e_manual_entram_na_resolver`. |
| 12 | `if any(nova.colaborador_id == log.objeto_id and ini < nova.timestamp < fim for nova in novas):` → `if True:`. `app/ponto/services/intervalo_admin.py:239`. | `test_passada_sem_conflito_ate_duas_consultas`. |

**Pendente da sessão** — confirmar a montagem noturna, o verde dos testes antigos e novos e a morte dos doze mutantes [nao verificado]. [nao verificado]

## 31/12 18:55 · sessao 4615c9db314e · AEJ-GERADOR · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 31/12 18:54 · sessao 35e8c9713b03 · AEJ-GERADOR · leitura · origem=Code

RESUMO: a ideia fica de pé, mas o livro precisa nascer antes dos descartes da API e ter gravação durável | proximo: resolver NSR e contingência de gravação | onde: app/ponto/registro_batida.py:171-238

Os três anexos foram consultados pelo texto colado no pedido. Os arquivos correspondentes não estão presentes na cópia. Produção e execução dos testes [não verificado]. [nao verificado]

## 1. (4a) As duas portas de entrada

| Caso | Kernel e painel |
|---|---|
| Entrada na API | `/api/ponto/bater/` → `api_bater_ponto` → `registrar_batida`. `app/api/urls_core.py:14`, `app/api/urls.py:67`, `app/api/views_core.py:662`, `app/api/views.py:678`. |
| Mesmo tipo em segundos | Deduplicação de ±5 minutos sobre o horário efetivo. Retorna `ja_registrada` com o ID anterior. **Perde o novo toque.** `app/api/views_core.py:533-550`, `app/api/views.py:554-571`. |
| Tipo oposto colado | Janela de 60 segundos, ou 300 quando há marcos de turno, com exceção para marcação que casa com marco próprio. Retorna `ignorada_intervalo`, sucesso HTTP e ID anterior. **Perde o novo toque.** `app/ponto/registro_batida.py:54-77,124-157,221-228`, `app/api/views_core.py:678-692`, `app/api/views.py:694-706`. |
| Férias | Cadastro `situacao=ferias` retorna 403 antes de gravar. Férias reconhecidas pelas datas, com outra situação cadastral válida, geram anomalia e aviso. `app/api/views_core.py:411-413`, `app/api/views.py:432-434`, `app/chamados/detector_anomalias.py:113-119`. |
| Desligado | 403 antes de gravar, pelo estado cadastral. **Perde o toque.** `app/api/views_core.py:406-410`, `app/api/views.py:427-431`, `app/colaboradores/services/desligamento.py:29-42`. |
| Fora da área | Grava primeiro. Depois verifica geofence, registra alerta e pode notificar supervisão. `app/api/views_core.py:775-780`, `app/api/views.py:791-796`, `app/ponto/services/geofence.py:254-329`. |
| Hora errada | Aceita hora passada até 48h. Hora futura, antiga demais ou ilegível vira hora do servidor. Guarda a hora interpretável do aparelho e produz warning conforme tolerância de três minutos. `app/api/hora_do_aparelho.py:63-67,124-153,209-222`. |

- A porta também reaproveita batida do mesmo tipo em ±60s ou da mesma chave `(colaborador, timestamp)`, inclusive retratada. `app/ponto/registro_batida.py:189-204`.
- O teste exige zero linhas para férias, desligado e situação inválida nas duas APIs. `app/api/tests/test_l030_batida_pela_porta.py:65-77`.
- Existe ainda o POST web `/ponto/bater/`, que também alcança a porta central. O livro precisa cobri-lo. `app/ponto/urls.py:12`, `app/ponto/views.py:368-375`, `app/ponto/services/triagem_batida.py:721-742`.

## 2. (4b) NSR, concorrência e falha

A FAQ 41 exige sequência unitária por estabelecimento (CNPJ completo ou CPF), começando em 1 na primeira operação. O banco configurado é PostgreSQL com schemas por tenant. `Batida.sequencia` representa posição na jornada. `app/config/settings/saas.py:83-95`, `app/ponto/models.py:30,111`, `app/api/views_core.py:551-559`.

| Alternativa | Custo e consequência |
|---|---|
| Número na hora, trava por estabelecimento | Proposta de cursor dedicado, leitura sob trava, INSERT do registro e atualização do cursor/hash. Aproximadamente três operações SQL mais transação [não verificado]. Há fila curta inevitável pela cadeia. Existe precedente de trava transacional em `app/core/services/carga_semanal.py:35-40`. |
| Captura agora, numeração depois | Um INSERT estimado no caminho quente [não verificado]. Rotina exclusiva por estabelecimento numera em ordem durável e encadeia com recuperação idempotente. FAQ 41 e leiaute p. 5 não autorizam expressamente numeração posterior. [falta a portaria]. |
| Sequence PostgreSQL | Alocação barata, porém sujeita a lacunas por rollback e ordem concorrente de commits. Continua precisando serializar o hash anterior. Comportamento medido nesta cópia [não verificado]. | [nao verificado]

- **Teto vigente** de 26 consultas sem pergunta e 62 com três perguntas, com justificativa exigida para aumento. `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355`.
- Evitar trava na própria `Empresa`, que já participa das transações da folha. A trava fiscal deve terminar antes dos sinais e juízes da batida. `app/folha/export.py:662-683`, `app/ponto/signals.py:46,168,246`.
- Falha do livro precisa de isolamento transacional, alerta e captura alternativa durável. Sem esta última, perde-se exatamente o toque que o julgamento descarta. O precedente de fechamento posterior já protege a batida, mas é insuficiente para capturar recusas anteriores à gravação. `app/ponto/registro_batida.py:245-259`, `app/docs/LEIS.md:78`.
- Escolha proposta: numeração síncrona sob trava curta, condicionada à prova de desempenho e contingência. A solução legal para indisponibilidade total do armazenamento depende de [falta a portaria].

## 3. (4c) `offline_pendente` e mutabilidade

- Escritor atual de `offline_pendente` não localizado. As duas APIs gravam `app`; o endpoint offline antigo retorna 410. A escolha permanece no modelo. `app/api/views_core.py:663`, `app/api/views.py:679`, `app/ponto/views.py:432-441`, `app/ponto/models.py:21`.
- A tela lista pendentes não aprovadas. Aprovar muda origem para `app`. Rejeitar chama `apagar`, que executa DELETE físico e registra trilha. `app/ponto/views.py:447-498`, `app/ponto/registro_batida.py:431-455`.
- PWA mantém recusas definitivas no celular e retira da fila marcações confirmadas ou deduplicadas. `app/static/pwa.js:135-184`. Estoque atual de pendentes no servidor [não verificado].
- Antes de gravar, a API pode corrigir E/S pelo estado do turno ou pelos marcos retroativos, e substituir a hora do aparelho. `app/api/views_core.py:511-513,574-604`, `app/api/views.py:531-534,594-625`.
- Depois de gravar, a porta central permite alterar tipo, horário, origem, aprovação e retratação, além de apagar. Portanto `Batida` é mutável. `app/ponto/registro_batida.py:304-307,337-409,431-455`.

## 4. AFD campo a campo

Numeração dos campos conforme anexo `x_2_leiaute_afd.txt`, páginas 2–6. O gerador permanece registrado como ausente em `app/docs/BACKLOG.md:2938`.

| Registro | Campos e fontes |
|---|---|
| **1 — Cabeçalho** | 1=`000000000`; 2=`1`; 3=identificador CNPJ (`1`); 4=`Empresa.cnpj`; 5=CNO/CAEPF [não verificado]; 6=`Empresa.razao_social`. `app/colaboradores/models.py:41-43`. |
| 1, continuação | 7=INPI [não verificado]; 8–9=limites dos registros exportados; 10=hora de geração; 11=`004`; 12–13=tipo e identificador do desenvolvedor [não verificado]; 14=espaços para REP-P; 15=CRC. Anexo x_2, p. 2. |
| **2 — Empregador** | 1=NSR [não verificado]; 2=`2`; 3–4=hora da operação e CPF do responsável [não verificado]; 5–8=identificação, CNPJ/CPF, CNO/CAEPF e razão social como tipo 1; 9=local de prestação, candidato `Posto.endereco`, número, complemento, bairro, cidade e CEP; 10=CRC. `app/colaboradores/models.py:221-237`. |
| **5 — Empregado** | 1=NSR [não verificado]; 2=`5`; 3=`Colaborador.criado_em`/`atualizado_em` como candidatos; 4=I/A/E, histórico fiscal completo [não verificado]; 5=`Colaborador.cpf`; 6=`Colaborador.nome`; 7=identificação adicional de quatro posições [não verificado]; 8=CPF responsável [não verificado]; 9=CRC. `app/colaboradores/models.py:321-322,382-383`. |
| **6 — Eventos sensíveis** | 1=NSR; 2=`6`; 3=hora de gravação; 4=evento REP-P 02/07/08. Armazenamento fiscal de retorno de energia e disponibilidade [não verificado]. O diagnóstico existente consulta contagens. `app/tenants/management/commands/cron_healthcheck.py:6-28`. |
| **7 — Marcação** | 1=NSR [não verificado]; 2=`7`; 3=`Batida.timestamp`; 4=`Batida.colaborador.cpf`; 5=`Batida.criado_em`; 6=`Batida.canal` (APK→01, PWA→02); 7=bit online/offline [não verificado]; 8=SHA-256 encadeado [não verificado]. `app/ponto/models.py:27-30,50-84`, `app/colaboradores/models.py:321`. |
| **9 — Trailer** | 1=`999999999`; 2–7=contagens efetivamente exportadas dos tipos 2, 3, 4, 5, 6 e 7; 8=`9`. Anexo x_2, p. 5. Tipo 4 no REP-P: [falta a portaria]. |

**Lacunas que impedem gerar o AFD a partir das tabelas atuais:**

- Identidade histórica do empregador. A porta de cadastro registra trilhas específicas de configuração, sem histórico completo da identificação fiscal. `app/colaboradores/services/estrutura.py:64-106`.
- Identidade histórica do empregado. CPF, nome e empresa são mutáveis. `HistoricoVinculo` cobre vínculo; falta comprovação de todas as operações cadastrais fiscais e de CPF de todos os responsáveis. `app/colaboradores/views.py:1571-1575,1611-1616`, `app/colaboradores/models.py:557-586,678-684`.
- Hora e fuso. Configuração São Paulo com `USE_TZ=True`. Preservação do offset original [não verificado]. Segundos viram `00` na serialização AFD, mantendo a precisão original no livro. `app/config/settings/base.py:95-97`, anexo x_2, p. 1.
- `timestamp_dispositivo`, `timestamp_gap_ms` e `sincronizado_em` são anuláveis. O envio PWA não fornece indicador explícito de offline. Defasagem de relógio é insuficiente para determinar conectividade. `app/ponto/models.py:80-84`, `app/static/pwa.js:160-169`.
- CNO/CAEPF são opcionais, CEI não consta nesses campos. CPF de 12 posições admite zero à esquerda ou espaço à direita. FAQ 47 e 50.
- Formato obrigatório do anexo x_2: ISO-8859-1, CRLF, ordem NSR, CRC-16/KERMIT, SHA-256 do tipo 7 com hash predecessor, nome com INPI e empregador, literal final de 100 posições e assinatura `.p7s` CAdES destacada. FAQ 28, 35, 39 e 49.

## 5. (4f) Comprovante

- A PWA mostra confirmação, hora e mensagem do servidor. Diferencia registro, duplicata e toque ignorado. Offline mostra armazenamento local. PDF fiscal nessa confirmação [não verificado]. `app/templates/ponto/bater_ponto_v2.html:124-185,376-423`.
- Existem PWA e Android nativo. O código nativo mora fora deste repositório, portanto sua confirmação exata [não verificado]. `app/templates/core/gate_android.html:7-8`, `app/docs/BACKLOG.md:2680`.
- **É possível entregar pela arquitetura atual:** página PWA e item de menu dinâmico do Android 35+, com WebView autenticada e PDF por download. `app/api/painel_do_app.py:23-73`, `app/api/views.py:3022-3056`, `app/holerite/views.py:1254-1277,1396-1412`.
- Android 34 e iOS possuem caminho web alternativo para PDF. Botão nativo imediatamente após a batida e download nativo em versões antigas exigem verificar o cliente. `app/templates/holerite/ver.html:35-56,161-176`, `app/core/tests/test_app_35.py:45-53`. Distribuição e funcionamento real nos aparelhos [não verificado].
- FAQ 30, 40 e 44 exigem PAdES, acesso após cada marcação sem autorização prévia, extração de pelo menos 48 horas e certificado da desenvolvedora. Demais campos obrigatórios do comprovante [falta a portaria].

## 6. O livro e as leis da casa

- **L-025** permite preservar a apuração atual. A exibição crua do espelho precisa ser revista porque hoje lê marcações de `Batida`, inclusive retratadas, e perderia as novas marcações exclusivas do livro. `app/docs/LEIS.md:76`, `app/relatorios/pdf_espelho.py:260-273`.
- **L-030** exige preservar a batida de chão e documenta as barreiras atuais, ainda pendentes de decisão do DP. **L-007** exige escritor único e trilha. **L-002** exige leitores da mesma autoridade. **L-006** exige cadastro para o marco zero empresarial. `app/docs/LEIS.md:78,173,65,60,64`.
- Falta ao desenho identidade imutável do toque, distinguindo retransmissão de dois toques reais, além dos eventos cadastrais e sensíveis, identidade fiscal histórica, NSR, hash e contingência. A deduplicação temporal atual não distingue esses casos. `app/ponto/registro_batida.py:189-204`, `app/static/pwa.js:160-169`.

## 7. Fatias propostas, em ordem

| Fatia | Produto | Teste | [nao verificado]
|---|---|---|
| 1. Livro | Marco zero cadastrado, captura durável pelas portas de chão, eventos fiscais, NSR e hash. | Todos os descartes, retransmissão, dois processos concorrentes, rollback, retomada, isolamento entre estabelecimentos, teto e DIFF da folha. Precedentes `app/api/tests/test_l030_batida_pela_porta.py:65-77`, `app/ponto/tests/test_f4e_ordem_batida.py:176,332,399`. |
| 2. AFD | Exportação por estabelecimento e período, diretamente do livro, assinatura destacada. | Arquivo de referência byte a byte, CRC `2189` para `123456789`, cadeia entre períodos, contagens e validação da assinatura. Anexo x_2, pp. 1–6; FAQ 28, 35, 39 e 41. |
| 3. Comprovante | PDF assinado por marcação, acesso individual e extração das últimas 48h. | Titularidade, assinatura válida, fronteira das 48h, acesso após marcar, PWA e aparelho Android 35+. FAQ 30, 40 e 44; `app/core/tests/test_app_35.py:45-53`. |

**Dependência de ativação fiscal:** definir as regras de contingência, conferir a portaria compilada e obter o INPI. A arquitetura é viável, mas a conformidade integral permanece [falta a portaria].

## 31/12 18:54 · sessao 88c819d7596c · - · - · origem=Ronald (tmux)

- O turno permanece com dívida de unificação em `app/docs/BACKLOG.md:1951`, incluindo a sobra da grade. O programa da célula consta como pousado em `app/docs/BACKLOG.md:972`, mas há pendências de histórico e vínculo em `:2279`, `:2998` e `:3594`.
- A folha ainda instancia o v2 por `app/core/regua_cct.py:517` e `app/ponto/services/fechamento.py:988`. A versão `motor` alimenta a lavra que paga, enquanto `oraculo` é lavrado separadamente (`fechamento.py:1497-1554`).
- A inversão humana aceita motivo vazio (`app/ponto/views.py:3535`). A regularização externa altera tipo e hora e pode apagar registros (`app/chamados/services/regularizacao_ext.py:127-162`).
- Correções automáticas de tipo anteriores à gravação ficam somente em warnings (`app/api/views_core.py:573-604`). Uma hora informada até três minutos no futuro é substituída pela hora atual sem emissão de trilha (`app/api/hora_do_aparelho.py:62-67,148-153,209-210`).
- O modo de intervalo por duração entrega minutos sem horários de início e término (`app/ponto/juiz_batida.py:407-440`). A pré-assinalação fixa do motor é financeira e preserva as marcas (`app/ponto/motor_calculo_v2.py:2194-2255`).
- Tela do colaborador e PDF mostram horários e rótulo das retratadas, mas omitem o motivo estruturado (`app/templates/ponto/espelho.html:269-271`, `app/relatorios/pdf_espelho.py:599-600`). A ficha administrativa exibe esse motivo em tooltip (`app/templates/colaboradores/partials/_calendario_grade.html:144-146`).

## 31/12 18:54 · sessao cadd6ebb42e8 · - · - · origem=Ronald (tmux)

**AEJ, fontes e lacunas**

- **01** Empresa fornece razão social e CNPJ. Datas inicial/final e geração são parâmetros do arquivo, versão `002` vem do leiaute. CAEPF/CNO não verificados. `app/colaboradores/models.py:40–47`.
- **02** REP-P tipo 3, identificador interno do arquivo. Número do INPI obrigatório para marcação original, cadastro correspondente não verificado. `app/ponto/models.py:12–59`, leiaute 02 e pergunta 49.
- **03/06** CPF único, nome, empresa, admissão/demissão, `cod_esocial` de 30 caracteres. Vínculos históricos de escala por posto e vigência existem, mas histórico completo de matrículas por vínculo empregatício não foi provado. `app/colaboradores/models.py:317–327,550–587`, `app/escala/models.py:1127–1133`, `app/folha/models.py:248–278`.
- **04** `vinculo_do_dia` escolhe geradora vigente da célula, `marcos_do_dia` lê DNA e `pausas_do_dia` todas as pausas. Código local do horário deve identificar cada desenho contratual diário. `minutos_previstos_do_dia` calcula minutos cronológicos líquidos, com lacunas no modo duração e DNA nulo. A regra noturna existe para pares realizados, mas a duração contratual reduzida precisa de decisão explícita e reutilização dessa matemática. `app/escala/alimentacao.py:248–308`, `app/escala/models.py:1365–1473`, `app/escala/utils.py:2428–2519`, `app/ponto/calculador/regras.py:66–91`.
- **05** `Batida` armazena origem operacional, tipo, instante, justificativa, retratação, pergunta de origem e canal. O/I/P/X/T fiscais não estão materializados. E/S e numeração devem ler os pares e papéis já julgados, incluindo virada de data e sobras. `app/ponto/models.py:12–82`, `app/ponto/turnos.py:45,1191–1224,1993–2014,3170–3239`, `app/ponto/juiz_batida.py:225–340`. A pré-assinalação financeira cria janela apenas para pausa fixa, sem marca real nem ata alterada, e o modo duração não fornece relógio. `app/ponto/motor_calculo_v2.py:2194–2256`, `app/ponto/juiz_batida.py:136–187`.
- **07** Falta decidida sai da ausência aprovada que desconta, com cobertura por dia e minutos do dia pago. Furo geométrico tem campo separado. DSR atualmente contador semanal, sem data designada; folga compensatória e feriado em folga existem como tipos, sem prova de ligação compensatória a feriado específico. Banco de horas é saldo semanal acumulado no mês e linha de ajuste sem data, insuficiente para movimentos diários. `app/ponto/models.py:298–369,470–473,670–770`, `app/ponto/turnos.py:2733–2781,3056–3070`, `app/ponto/motor_calculo_v2.py:3031–3121,3910–3942`, `app/ponto/precedencia.py:453–505`.
- **08** Nome Hasner WK aparece no glossário. PDF já usa commit do deploy abreviado em oito caracteres, candidato a versão fiscal. Identidade, CNPJ e email fiscal do desenvolvedor não verificados. `app/templates/core/glossario.html:145`, `app/relatorios/utils_audit.py:11–19`, `app/relatorios/pdf_base.py:72–77`.
- **99** Contar registros efetivamente serializados, operação do leiaute. O gerador não existe conforme `app/docs/BACKLOG.md:2938`.

## 31/12 18:53 · sessao 0be5793e813e · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 31/12 18:53 · sessao 758f4bdd8cbe · - · - · origem=Ronald (tmux)

AFD:

- Tipo 1: CNPJ e razão social de `Empresa.cnpj` e `Empresa.razao_social`, respectivamente. INPI, CNPJ do desenvolvedor e CNO/CAEPF [não verificado]. `app/colaboradores/models.py:41-43`.
- Tipo 2: cadastro atual disponível, mas sem histórico completo da identificação do empregador. A trilha existente cobre início da rescisão e corte da competência. `app/colaboradores/services/estrutura.py:64-106`.
- Tipo 5: CPF, nome, criação e última atualização disponíveis em `Colaborador`. Histórico de vínculo registra admissão e desligamento, mas não assegura todas as alterações cadastrais nem CPF do responsável. `app/colaboradores/models.py:321-327,382-383,550-586`; `app/colaboradores/views.py:1461-1470,1571-1575,1611-1616`.
- Tipo 6: eventos REP-P de energia e disponibilidade [não verificado]. Diagnóstico existente apenas consulta contagens e imprime resultado. `app/tenants/management/commands/cron_healthcheck.py:6-28`.
- Tipo 7: `Batida.timestamp`, `colaborador.cpf`, `criado_em`, `canal` fornecem candidatos aos campos. Canal APK corresponde a 01 e PWA a 02, ficando nulo no legado. NSR, hash encadeado e indicador inequívoco on-line/off-line [não verificado]. `app/ponto/models.py:27-30,50-84,111`.
- Tipo 9: constantes e contagens dos registros emitidos, conforme anexo x_2, p. 5.
- PostgreSQL com schemas no SaaS, `BigAutoField`, trava transacional advisory já usada por empresa. `app/config/settings/saas.py:83-94`; `app/config/settings/base.py:106`; `app/ponto/services/he_pendente_lavrado.py:268-283`.
- Fuso `America/Sao_Paulo`, `USE_TZ=True`. Guardar o offset original permanece requisito de desenho [não verificado]. `app/config/settings/base.py:95-97`.

## 31/12 18:53 · sessao d6315e7ac8f5 · - · - · origem=Ronald (tmux)

- L-030 (`app/docs/LEIS.md:78`) exige preservar a batida de chão, mas documenta as três barreiras restantes. L-007 (`:65`) exige escritor único e trilha. L-025 (`:76`) separa apuração e exibição crua. L-002 (`:60`) manda os arquivos lerem a autoridade existente.
- O teto atual é 26 consultas sem pergunta, 62 com três perguntas (`app/ponto/tests/test_selo_chokepoint_escrita.py:110-111`). A cobrança do teto e de sua justificativa está em `:344-355`.
- PostgreSQL com schemas de tenant (`app/config/settings/saas.py:83-95`) já comporta trava transacional por chave (`app/core/services/carga_semanal.py:35-40`). Proponho contador próprio por estabelecimento. A linha Empresa já disputa trava com entregas e revisões (`app/folha/export.py:662-683`).
- Numeração síncrona com lock curto custa três operações de dados estimadas, mais transação [não verificado]. Captura imutável seguida de rotina única custa um INSERT estimado, mas a legalidade do NSR posterior depende de `[falta a portaria]`. Sequence pode produzir lacunas e não resolve o hash anterior [não verificado].
- Provar concorrência, rollback, recuperação, preservação de toques descartados, isolamento entre estabelecimentos e teto de consultas. Há precedente de teste concorrente em `app/ponto/tests/test_f4e_ordem_batida.py:176,332,399`.
- Falha do livro exige isolamento da batida, alerta e recuperação durável. O precedente post-commit existente (`app/ponto/services/fechamento.py:2425-2438`) é insuficiente sozinho para capturar toques descartados antes da gravação.

## 31/12 18:52 · sessao 75dda50e6763 · - · - · origem=Ronald (tmux)

- PWA e aplicativo nativo são clientes distintos. A PWA usa `/api/ponto/bater/`, mostra confirmação, mensagem da API e horário, ou informa armazenamento local para sincronização posterior. O aplicativo nativo possui código em outro repositório, portanto sua mensagem exata pós-batida é [não verificado]. `app/templates/ponto/bater_ponto_v2.html:157-185,376-423`, `app/docs/BACKLOG.md:2680`.
- Android 35+ recebe menu e última batida do servidor, permitindo acrescentar uma página de comprovantes com visualização e extração das últimas 48 horas, sem recompilar pela arquitetura vigente. `app/api/painel_do_app.py:1-6,23-26,42-73`, `app/api/views_core.py:373`, `app/api/views.py:394`.
- Já existe passagem autenticada para WebView e entrega PDF por `attachment`. Android 35+ recebe botão PDF, enquanto Android 34 e iOS usam visualizador PDF.js e link temporário para download em navegador. `app/api/views.py:3022-3056`, `app/holerite/views.py:1254-1277,1396-1412`, `app/templates/holerite/ver.html:35-56,161-176,206-250`.
- Alterações na confirmação nativa imediatamente após bater exigem verificar o código do aplicativo. Distribuição, download efetivo nos aparelhos e aceitação do novo menu [não verificado]. Teste servidor existente em `app/core/tests/test_app_35.py:45-53`.
- Comprovante PAdES disponível após cada marcação e extração de pelo menos 48 horas, conforme anexo fornecido `x_3_perguntas_oficiais.txt`, perguntas 30 e 40.

## 31/12 18:40 · sessao f3397939fd27 · SMOKE-CONTAS-SETORES-INTERMITENTE · construtor · origem=Code

RESUMO: achado | proximo: Code validar RED e 12 rodadas | onde: app/core/tests/test_smoke_contas_setores.py:179

**S-1 — Pontos identificados**

Todos em `app/core/tests/test_smoke_contas_setores.py`:

- `gravando` — converter (`:219`), vincular e buscar (`:224–228`), desfazer (`:230`), criar (`:232`) e arrastar (`:243–245`).
- `continua` — `gravar` (`:255`), chamadas de gravação e busca (`:257–266`), redefinir (`:270–274`), reabrir gaveta (`:279`) e exigir (`:286`).

**S-2.** A espera central verifica `listaParada` por padrão (`:177–186`), inclusive na entrada de `gravar` (`:255`).

**S-3.** Preservada a troca de gaveta antes da liberação da resposta atrasada (`:288–295`).

**S-4.** Console, conferências e prazo preservados (`:178–180`, `:325–335`).

**Teto verificado:** 6 inserções, 5 remoções, um arquivo de teste, zero linhas de produto. [nao verificado]

**Mutante RED:** restaurar `if (f()) return` (`:179`) e retirar a espera inicial de `gravar` (`:255`). O aborto deve voltar a ser detectado pela conferência do console (`:325`). [nao verificado]

`git diff --check` e análise sintática Python passaram. As 12 rodadas aguardam certificação. [nao verificado]

## 31/12 18:28 · sessao 769210a6b45d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: sessão conferir mutantes e suíte, depois opus final | onde: app/templates/core/_drawer_generico.html:15

**Os dois casos fecharam na leitura estática.**

- **A — Ausência lenta → GPS:** o GPS incrementa o contador e a resposta atrasada perde autorização para trocar o conteúdo. `app/static/js/geo-colab-map.js:35`, `app/templates/core/_drawer_generico.html:28-36`.
- **GPS → ausência:** a abertura comum substitui o conteúdo e assume o contador. O callback antigo do mapa conserva um risco preexistente de erro nos botões. `app/static/js/geo-colab-map.js:52-78`, `app/templates/core/_drawer_generico.html:14-36`.
- **Ausência → fechar → GPS:** o fechamento aposenta a resposta pendente e o GPS substitui o conteúdo. `app/templates/core/_drawer_generico.html:96-101`, `app/static/js/geo-colab-map.js:35-49`.
- **B — Folha → ficha → ausência:** conserva o link externo como origem. Esc, X e fundo convergem no fechamento que devolve o foco. `app/templates/folha/_retrato_lista.html:60-62`, `app/templates/core/_drawer_generico.html:3-7,16,41,96-115`.
- **Conversa → ausência:** o link navega para a lista pelo registro e a abertura automática foca a linha correspondente. `app/templates/chamados/detalhe_local.html:214`, `app/chamados/views.py:1763`, `app/templates/ponto/ausencias.html:191-206`.

**Outras gavetas**

- Ficha, conversa, Vincular, Folha e Raio-X conservam o contador comum. O retorno adicional de foco exige um painel de ausência. `app/templates/core/_drawer_generico.html:14-18,103-108`.
- As duas cascas que carregam GPS incluem a declaração de `numeroAberturaDrawer`. `app/templates/base.html:88,406`, `app/templates/base_app.html:80,154`.

**Teto refeito pelo x_1**

- Produto **57/57** = CSS 20 + GPS 1 + drawer 16 + lista 3 + painel 43 − 26 realocações literais. `app/static/css/hasner-ponto.css:407-426`, `app/static/js/geo-colab-map.js:35`, `app/templates/core/_drawer_generico.html:15-108`, `app/templates/ponto/ausencias.html:119-206`, `app/templates/ponto/partials/painel_ausencia.html:23-321`.
- Teste **144/144** = 141 + 3 inserções. `app/ponto/tests/test_smoke_gaveta_ausencia.py:141`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:223-229`.

**Proibido**

- No diff fornecido, nenhuma alteração em conta, gravação de ponto, folha, célula, exportação, login, migration, hook, wrapper, CLAUDE.md ou B3. `x_1_peca.patch` e `x_4_aval.txt:12`. Conferência independente contra o commit-base, sem `.git` [nao verificado]. [nao verificado]
- Teste existente reforçado e asserções anteriores preservadas na volta. `app/ponto/tests/test_drawer_ausencia_no_molde.py:223-229`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:41-98`.
- A volta corresponde aos dois casos autorizados. Opus final e APROVA-DIFF continuam pendentes [nao verificado].

**Fila 4**

1. Tab real e foco após POST. `app/ponto/tests/test_smoke_gaveta_ausencia.py:78,98`.
2. Caminho natural pela Gestão da Folha no aplicativo. `app/templates/folha/_gestao_lista.html:36`.
3. Callback preexistente dos arquivados. `app/templates/chamados/partials/_meus_arquivados.html:59-62`.
4. Provar GPS → ausência com carregamento pendente e fechamento pela Folha usando X e fundo com cliques reais. `app/static/js/geo-colab-map.js:52-78`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:42-73`.

Resultados da pista e comportamento em produção [nao verificado].

## 31/12 18:23 · sessao f2b4a6fd9097 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão conferir RED, mutantes e suíte | onde: app/templates/core/_drawer_generico.html:15

**Diff entregue na cópia, sem commit.** [nao verificado]

- **V-1** — GPS aposenta especificamente a abertura da ausência. Endereços com e sem `somente_decisao=1` e `app=1` conferidos estaticamente. `app/ponto/urls.py:77`, `app/templates/core/_drawer_generico.html:15`, `app/static/js/geo-colab-map.js:35`.
- **V-2** — A moldura conserva a origem externa do foco durante a abertura pela ficha. `app/templates/core/_drawer_generico.html:16,41,106`.
- **V-3** — GET real retido até a abertura do GPS, com conferência posterior de título, conteúdo e moldura. `app/ponto/tests/test_smoke_gaveta_ausencia.py:55`.
- **V-4** — Esc pela Folha exige retorno do foco ao link original. `app/ponto/tests/test_smoke_gaveta_ausencia.py:42`.
- **V-5** — Conferências anteriores preservadas no diff. `app/ponto/tests/test_smoke_gaveta_ausencia.py:74`.

**Teto conferido por `git diff --numstat HEAD`**

| | Acréscimo líquido | Total | Teto |
|---|---:|---:|---:|
| Produto | 4 − 2 = 2 | 57 | 57 |
| Teste | 25 − 1 = 24 | 144 | 144 | [nao verificado]

**Quatro defeitos para plantar**

1. **A — perder a identificação da ausência.** Em `app/templates/core/_drawer_generico.html:15`, trocar `window.aberturaDrawerDeAusencia = /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');` por `window.aberturaDrawerDeAusencia = false;`. RED esperado em `GPS após resposta atrasada`, teste linha 71.
2. **A — suprimir a aposentadoria.** Em `app/static/js/geo-colab-map.js:35`, excluir `if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;`. Mesmo RED esperado, teste linha 71.
3. **B — sobrescrever a origem externa.** Em `app/templates/core/_drawer_generico.html:16`, retirar `if (!document.activeElement.closest('#drawer-geral'))`. RED esperado em `fechamento e foco Folha`, teste linha 50.
4. **B — perder a origem conservada.** Em `app/templates/core/_drawer_generico.html:41`, trocar `painelAusencia.origemFoco = document.getElementById('drawer-geral').origemFoco;` por `painelAusencia.origemFoco = document.activeElement;`. Mesmo RED esperado, teste linha 50.

**Conferência:** `git diff --check` passou. RED, mutantes, navegador e suíte aguardam execução pela sessão [nao verificado]. Node indisponível para validação sintática do JavaScript [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 18:19 · sessao be38cc898e27 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir a volta unica da gaveta | onde: x_1_aval.txt:4 [nao verificado]

**(1) Segue.** Os tetos 57/144, os dois casos e a saída (b), inclusive na leitura final, estão expressamente autorizados. A gaveta já consome sua volta extra do (4). `x_1_aval.txt:4`

- Obs. 1. A cura nomeada toca arquivos compartilhados. Interpreto a autorização específica como válida para esses dois casos. `x_3_laco_da_gaveta.md:21-31`
- Obs. 2. Continua obrigatório o clique do Ronald nas duas cascas antes do pouso. Para dispensá-lo, falta palavra expressa dele. `app/docs/LEIS.md:101`

**(2) Segue.** A classificação temporária está dentro do corte. `x_1_aval.txt:5,11`
- Obs. 3. Na dúvida, executar o passo a passo no navegador.

**(3) Segue.** O destino é o BACKLOG da mesma obra. `x_1_aval.txt:6`
- Obs. 4. Se já houver volta aberta pelo (2), incluir o achado nela. Registrar a triagem como descartada e sem bloqueio para o LACO. `x_1_aval.txt:6`

**(4) Segue.** A volta adicional de 20/30 está autorizada uma vez por peça. `x_1_aval.txt:7,11`
- Obs. 5. Nas duas saídas, avisar o que ficou de fora e passar a vaga à peça seguinte. `x_1_aval.txt:7`

**(5) Segue.** Preservadas as decisões reservadas ao Ronald e as portas vigentes do B3. `CLAUDE.md:193-196`, `.claude/skills/paradas-e-avais/SKILL.md:20-36`

**(6) Segue.** Prazo até 03/01 às 21h, sem incorporação permanente. `x_1_aval.txt:9`
- Obs. 6. O aviso de 04/01 deve discriminar voltas, paradas, fila, defeitos posteriores e turnos no intervalo definido, pela conta das acordadas de 30/12. `x_1_aval.txt:9`

**Rito:** compatível com os portões vigentes. `app/docs/LEIS.md:133-135`
- Obs. 7. Incluir o RED primeiro e a volta intermediária antes do verificador. `CLAUDE.md:19-20,150-154`
- Obs. 8. Base `5b049ff69a`, estado do c68, classificação dos dois testes dos Uniformes e conteúdo da opção (b) da Central [nao verificado].

## 31/12 18:16 · sessao 550649f1a018 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: encerrar pela opção (b) do aval | onde: app/inteligencia/metricas.py:47

**BLOQUEIOS**

1. **Período antigo pode ser sobrescrito.** Em 02/02, grave a janela 03/01–01/02 com duas contas. Em 03/02, o expurgo elimina a tentativa de 03/01. Recalcule com início em 04/01 e o mesmo fim. A guarda aceita, mas a gravação substitui o snapshot anterior pelo resultado de uma conta, pois `data_ini` não integra a chave do snapshot. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362, app/inteligencia/metricas.py:47–56.

2. **Corrida na virada do dia.** Um cálculo passa pela guarda antes da meia-noite. Outra execução expurga as tentativas depois da meia-noite, antes de o primeiro cálculo executar seu SELECT. O primeiro prossegue e publica o número incompleto. Falta sincronização entre guarda, leitura e gravação. app/inteligencia/calculadores.py:362–369, app/core/credenciais.py:100–102, app/inteligencia/metricas.py:42–56.

**DEMAIS CONFERÊNCIAS**

- Período antigo com datas originais é recusado, inclusive fechado. O comando informa a falha e continua as outras métricas. app/inteligencia/management/commands/calcular_metricas.py:45–64.
- O dia exatamente no corte é aceito. Cálculo e expurgo empregam meia-noite local, com fuso configurado em São Paulo. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362–367, app/config/settings/base.py:95.
- Busca cumprida para contas ativas e inativas. O ramo acrescentado alcança somente login e troca de senha pelo dono. A FK simples evita multiplicação de linhas. app/core/views.py:725–736, app/core/models.py:359, app/core/tests/test_medida_login.py:70–75.
- A auditoria abrange o schema inteiro, incluindo suas empresas. Isolamento efetivo entre schemas [nao verificado]. app/core/views.py:709–736, app/config/settings/saas.py:34–50.
- Aplicativo cumprido. A asserção exige simultaneamente 401, conta, empresa e resultado `errada`. Sem medição na porta, o `get()` falha. app/core/tests/test_medida_login.py:135.

**PROIBIDOS DO AVAL**

- Recusar entrada: resultado original da autenticação preservado. Falha da medida contida pelo bloco transacional e `engolir`. app/core/signals.py:133–136, app/core/credenciais.py:72–92.
- Guardar senha ou nome digitado: descrição por PK, identificador desconhecido por HMAC, senha ausente da tabela. app/core/views.py:74, app/core/credenciais.py:67–92,587–590.
- Mexer no limite: cálculo apenas simula a espera. app/inteligencia/calculadores.py:374–393.
- Prazo: coleta encerra à meia-noite de 04/02/2027. app/core/credenciais.py:64,76–77.

**TETO E PROVAS**

- 190 linhas de produto e 265 de teste, somadas pelo anexo x_1. Comparação direta contra 88f321421b [nao verificado], pois a cópia não contém Git.
- Placar registra os 17 mutantes anteriores com falha e os novos mutantes também com falha. x_6_placar.txt:38–60 (anexo).

**FILA NOVA**

- Timeout de 300 ms, conforme aval. app/core/credenciais.py:79.
- Conferir os marcadores `certo=NAO` do placar, apesar das falhas registradas nos testes correspondentes. x_6_placar.txt:41,56–59 (anexo). [nao verificado]

## 31/12 18:14 · sessao 2d936ca6e76b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: opção (b), encaminhar a linha à peça 3 | onde: app/chamados/tests/test_contract_filtros_painel.py:29

1. O botão plantado anterior agora é capturado. Ainda escapa `<BUTTON hx-get="?" hx-include="#busca">Filtrar</BUTTON>`, pois a expressão exige início de tag minúsculo. A expressão original capturava esse atributo (`x_1_peca.patch`, versão anterior do teste:37; teste atual:29). [nao verificado]
2. Os quatro disparadores estão confirmados no cenário ensaiado. Nenhum quinto nesse cenário. `app/chamados/tests/test_contract_filtros_painel.py:41`, `x_6_placar.txt:2`.
3. Prova correta, vermelha com o botão plantado e verde após a cura. `x_6_placar.txt:1-2`. [nao verificado]
4. O patch substitui exclusivamente uma linha de teste, preservando a contagem declarada de 188/74. Comparação independente dos totais [nao verificado]. `x_2_so_a_volta.patch:9-10`. [nao verificado]

O aval autoriza seguir pela opção (b). `x_4_aval.txt:6`.

_2677 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
