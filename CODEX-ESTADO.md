# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 09:40** · publicado em **20/12/2026 09:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 09:40 · sessao 1c877e9c7376 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 10 | fila 4 | proximo: corrigir a cobertura da ACORDA, a compatibilidade do R18 com o executor anterior e os demais bloqueios de instrumento | onde: bin/registro_job.py:579

## 1. Bloqueios

### 1 — BLOQUEIA — A cura da cobertura introduziu DESCOBERTO em disparos legítimos

A ACORDA escreve **três linhas por lançamento**: `SHA_PLANO`, `RESERVADO` e `LANCADO`. A medida ignora a coluna do evento e consome um registro distinto para cada uma dessas linhas.

Contraexemplo: um lançamento regularmente registrado, com abertura no mesmo segundo das três linhas, deixa pelo menos duas linhas descobertas. O R16 usa exclusivamente linhas sintéticas `LANCADO`, deixando escapar o produtor real. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597`, `bin/tests/test_registro_job.sh:563-567`.

### 2 — BLOQUEIA — A identidade da tentativa continua insuficiente para medir cobertura

O cruzamento utiliza caminhos e intervalos temporais. Ainda admite os seguintes casos:

- Uma tentativa posterior pode cobrir a última linha anterior do mesmo lançador, cujo limite superior é infinito.
- Um recibo antigo com mtime dentro do intervalo pode ser coberto por outra tentativa.
- Uma etapa preparada com `lanca.sh` antes da abertura pode continuar descoberta mesmo quando o lançamento posterior tem registro completo.

A geração, o evento e o PID registrados pela ACORDA permitem identificar a origem do disparo, mas são descartados nesse cruzamento. `bin/acorda.py:110-114`, `bin/registro_job.py:530-548`, `bin/registro_job.py:579-597`.

### 3 — BLOQUEIA — O arquivo de perdas pode perder contagens e ultrapassar o prazo

`_abertura_perdida` realiza `mkdir`, `open` e `write` depois de sair do orçamento de abertura. `O_NONBLOCK` não impõe prazo de escrita em arquivo regular. Uma abertura que já consumiu seu prazo pode ficar esperando novamente pela operação de disco. `bin/registro_job.py:74-91`, `bin/registro_job.py:391-405`, `bin/registro_job.py:429-439`.

Além disso, o retorno de `os.write` é descartado. Com espaço disponível para apenas parte da linha, a escrita parcial pode ser aceita silenciosamente. A próxima tentativa pode completar a mesma linha física e `_perdas` contará as duas como uma. O cron da ACORDA constitui produtor repetido desse caminho. `bin/registro_job.py:85-89`, `bin/registro_job.py:600-614`, `app/config/crons.py:346`.

### 4 — BLOQUEIA — A espera do registro altera a ocupação de travas reais

A espera sob a trava da suite continua presente. O `--na-vez` anota o RC antes da limpeza e antes de devolver a vez. Com a trava do registro presa, uma segunda suite com `--espera 1` pode receber 75 quando, na base, teria recebido a vez. `bin/suite.sh:210-223`, `bin/trava_teste.sh:35-42`.

A classe também alcança a sombra. O descritor da trava permanece aberto até o término do shell. O novo fechamento do registro ocorre dentro desse intervalo. Uma segunda operação da sombra pode esgotar sua espera durante o fechamento da primeira. `bin/sombra.sh:68-79`, `bin/sombra.sh:592,605,610,641`, `bin/sombra_trava.sh:21-38`.

### 5 — BLOQUEIA — A ACORDA ainda anuncia o lançamento antes de o lançador nascer

A validação por importação corrige o exemplo do módulo com erro de sintaxe. A execução efetiva continua dependendo de uma segunda abertura do arquivo, da inicialização de outro Python e da criação do filho. O titular anuncia o PID do intermediário antes dessas operações terminarem. `bin/acorda.py:196-229`, `bin/codex_admissao.py:295-302`, `bin/registro_job.py:429-488`.

Contraexemplo: TERM recebido pelo intermediário durante a reserva, antes de instalar os tratadores e realizar o fork. O lançador Bash pode jamais nascer, embora a ACORDA já tenha recebido o PID e escrito `LANCADO`. A trilha antiga interpreta esse evento como consumo. `bin/acorda.py:260-261`, `bin/registro_job.py:429-463`, `bin/rc_sem_colher.py:299-305`.

### 6 — BLOQUEIA — A regressão de stderr da volta permanece no caminho de recuperação

Quando a duplicação do descritor de aviso funciona, a separação do diagnóstico está correta. Quando falha, `_roda_host` volta a reunir stderr e stdout do instrumento no texto que julga.

Contraexemplo: o descritor adicional não pode ser alocado, o registro está indisponível e o primeiro selo devolve 1. O aviso antecede `SELOS HOST: test_... vermelho`. A expressão ancorada no início deixa de reconhecer o vermelho e a volta devolve 71. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:27-33`.

### 7 — BLOQUEIA — A classe do RC bruto incorreto permanece

A correção do B9 anterior é válida para o Docker que devolve 3: se a anotação falhar, o fechamento poderá guardar `rc_executor=null`. `bin/suite.sh:42-46,210-216`, `bin/registro_job.py:344-353`.

Há outros caminhos com tradução já efetuada:

- `volta --somente-host` pode receber 1 da bateria, traduzi-lo para 71 em `_roda_host` e gravar 71 como RC bruto. `bin/volta_intermediaria.sh:42-62`.
- Na suite de pouso, uma primeira pista pode ter RC bruto 0 e certificação recusada. A segunda tentativa pode falhar antes da nova atribuição de `_JOB_BRUTO`. O fechamento conserva o bruto da primeira tentativa. `bin/suite.sh:680-698,716-717,833-842`.

Também falta condicionar causas não verdes à decisão correspondente. O fechamento CLI exige `--decidido` apenas para zero. Durante uma repetição da rota, a causa da tentativa anterior permanece disponível até a substituição posterior. `bin/suite.sh:452,683-695,833-834`, `bin/registro_job.py:727-732`.

### 8 — BLOQUEIA — A declaração da tentativa segue incompleta

A suite mede a árvore efetiva e a transmite ao executor, mas nunca entrega essa árvore ao registro. Isso permanece fora da cura D6, independentemente da dispensa dos recursos nulos em D9. `bin/suite.sh:64,934-944`, `bin/registro_job.py:280-286`.

Outro caminho restante: `suite --volta --motivo 'pre-opus OBRA'`, com `CODEX_OBRA=OUTRA`, abre a suite como OBRA e chama `volta --somente-host` sem transmitir o motivo. Essa volta abre como OUTRA e entrega OUTRA à bateria filha. `bin/suite.sh:54-55,307-310`, `bin/volta_intermediaria.sh:27-42`.

### 9 — BLOQUEIA — R18 exige uma entrega que o executor anterior não produz

A direção **executora nova → candidata antiga** foi corrigida pela variante sem escritor.

A direção inversa permanece problemática. A volta pode utilizar a porta instalada, que executa o helper da própria árvore do executor sobre a candidata. O helper da base produzia a prova de montagem sem a nova linha `git_montagem sem escritor: OK`. Tanto o leitor atualizado quanto R18 exigem essa linha para aceitar a entrega.

Contraexemplo: medir uma candidata a15 pelo executor ainda na main anterior ao pouso. Uma montagem verde da base será rejeitada pelo leitor novo. `bin/volta_intermediaria.sh:107-111`, `bin/suite_impacto_host.sh:443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-196`, `bin/tests/test_registro_job.sh:606-615`, `x_1_diff.patch` — comportamento anterior do helper apresentado no anexo.

A versão efetivamente instalada no executor da prova a15 é [nao verificado].

### 10 — BLOQUEIA — A medida deixou de realizar a recuperação contratada

`medida` conta recuperáveis, mas não chama `recupera`. Uma tentativa local com dono, executor e grupo comprovadamente mortos permanece aberta caso a próxima operação seja apenas uma medição.

O contrato exige recuperação na abertura seguinte **e na medida**. A dispensa D9 trata registros externos, enquanto este contraexemplo utiliza a entrada local `executa`. `bin/registro_job.py:365-389,429,616-662`, `x_2_contrato.md:23`.

## 2. Resposta à volta a15

**A correção específica da âncora está presente.**

| Caminho | RC e decisão no trecho corrigido |
|---|---|
| Pouso certificado | Conserva o RC da rota e declara a decisão. `bin/suite.sh:841-843,875-876` |
| Recorte | Conserva o RC calculado, inclusive a tradução remota de 3 e 75. `bin/suite.sh:855-857,875-876` |
| Infra da rota | Conserva o RC da recusa. Uma falha de limpeza sai antes da marcação. `bin/suite.sh:452-455,874-876` |
| ROTA VM | Segue para a trava com `_JOB_DECISAO` ainda vazia. `bin/suite.sh:437-450,875-883` |

Os caminhos anteriores que marcam `_JOB_DECISAO` encerram a porta. A passagem normal para a trava não herda essa marca. O encerramento VM declara sua decisão após colher o RC. `bin/suite.sh:137-138,222-223,252,396-397,995-998`.

A âncora restaurada aparece uma vez em `bin/suite.sh:876`. Ela atende aos mutantes de `bin/tests/test_suite_rota_pista.sh:753,755` e `bin/tests/test_suite_pouso_na_pista.sh:1139`.

Também permanecem os trechos examinados da limpeza, tradução do RC, repasse de sinais e veredito da volta. `bin/tests/test_rm_com_guarda.sh:209,262,270,370,383,391`, `bin/tests/test_suite_motivo.sh:316`, `bin/tests/test_volta_intermediaria_rc.sh:113,160,166`.

Nenhuma outra âncora perdida foi identificada nessa busca. A execução de todos os mutantes e a comparação direta com a árvore a14 ficam [nao verificado].

## 3. Resposta à volta a14

| Pergunta | Resultado |
|---|---|
| Prova avulsa sem escritor | Presente. Duas fixtures independentes e RC composto. `bin/tests/test_suite_impacto_host_mundo.sh:23,163-171,214-218` |
| Bateria com MUNDO completo | R18 utiliza o juiz existente, sem preparar outro bwrap. `bin/tests/test_registro_job.sh:609-614`, `bin/tests/test_suite_impacto_host_mundo.sh:200-204` |
| Bateria dispensada integralmente | O seletor não chega a executar nenhum dos selos de host. `bin/suite_impacto.py:298-306` |
| Bateria parcial que contém R18 sem a entrega de montagem | R18 fica vermelho. Se MUNDO existir, recusa a entrega ausente. Se não existir, tenta a prova avulsa. A medição é condicionada à presença do selo mundo. `bin/suite_impacto_host.sh:397,443-450`, `bin/tests/test_registro_job.sh:609-615` |
| SHA dos dois leitores | Ambos conferem a porta da própria candidata. A fotografia do produtor é feita da porta passada pelo executor. `bin/tests/test_suite_impacto_host_mundo.sh:7-12,188-202,597-600`, `bin/suite_impacto_host.sh:447` |
| Teto de 120 segundos | Continua sendo compartilhado pelas duas variantes. A duração real sob carga está [nao verificado]. `bin/suite_impacto_host.sh:445-447` |

Mover a preparação para depois de `--julgar-git-montagem` é correto para o leitor, que precisa somente dos três arquivos entregues. Os caminhos de prova real continuam preparando bwrap e descartável. As verificações de montagem permanecem no selo. `bin/tests/test_suite_impacto_host_mundo.sh:54-105,174-218`.

O bloqueio 9 permanece decisivo para essa volta.

## 4. Resposta à volta a13

| Bloqueio anterior | Conferência atual |
|---|---|
| B1 — Pétrea | **Fechado no texto da candidata.** A coleta passou para `BIN.glob('*.py')`. Os selos modificados foram examinados pelo conjunto de nomes da lista fechada. `bin/tests/test_suite_impacto.py:117-119`, `bin/codex_pergunta.sh:345-358` |
| B2 — Cópia antiga | **Fechado naquela direção.** A prova aceita ausência do escritor. A direção inversa apresenta o bloqueio 9. `bin/tests/test_suite_impacto_host_mundo.sh:107-111,137-171` |
| B3 — Verde por TERM | **Corrigido no exemplo.** As quatro portas exigem declaração para zero. A classe de RC e causa anterior permanece no bloqueio 7. `bin/registro_job.py:727-732`, `bin/tests/test_registro_job.sh:420-470` |
| B5 — ACORDA | **Corrigido para importação inválida.** O lançamento posterior ainda tem a janela do bloqueio 5. `bin/acorda.py:201-229` |
| B6 — Abertura perdida | **Parcial.** Existe arquivo de perdas, com as falhas do bloqueio 3. `bin/registro_job.py:74-91,600-614` |
| B7 — Cobertura | **Reprovado.** A tentativa deixou de ser reutilizada em linhas sucessivas, mas o produtor real escreve três eventos por lançamento. Bloqueios 1 e 2. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597` |
| B9 — Bruto traduzido | **Fechado para a tradução 3→1 da suite.** A classe permanece na volta e na repetição de pista. Bloqueio 7. `bin/registro_job.py:349-351`, `bin/volta_intermediaria.sh:42-62` |
| B10 — Declaração | **Fechado para a chamada direta da volta à bateria.** Árvore da suite e outro caminho de herança da obra permanecem incompletos. Bloqueio 8. `bin/tests/test_registro_job.sh:587-603`, `bin/suite.sh:307-310,934-944` |

D9 autorizou deixar de fora a recuperação de externos, os recursos nulos e a retenção. A espera do instrumento possui produtores reais capazes de mudar o resultado de jobs concorrentes, conforme o bloqueio 4. `bin/trava_teste.sh:35-42`, `bin/sombra_trava.sh:26-36`.

## 5. Preservação dos jobs

| Porta | Conferência |
|---|---|
| Suite | Comando Docker e sequência imagem → trava → run preservados. Introduz anotação antes do repasse de sinais e dentro da vez. `bin/suite.sh:925-979` |
| Volta | A decisão composta foi preservada. O tratamento do stderr ainda possui a regressão do bloqueio 6. `bin/volta_intermediaria.sh:38-55,117-153` |
| ACORDA | Conserva GO, mas muda o processo anunciado pelo titular e o momento em que o lançador nasce. `bin/acorda.py:196-229` |
| Sombra | Conserva o comando e seu RC no caminho normal. Acrescenta fechamento durante a ocupação da trava. `bin/sombra.sh:605-615,649-652` |
| Selos de host | Conserva os comandos principais e os tetos. A prova Git incorporou uma nova condição de aceitação, com o bloqueio 9. `bin/suite_impacto_host.sh:35-85,443-458` |

**Falhas específicas**

- Pasta sem escrita, ENOSPC e trava presa possuem tratamento por exceção. A publicação pode ter criado o JSON antes da falha final de fsync. O arquivo de perdas acrescenta o problema do bloqueio 3. `bin/registro_job.py:199-215,391-405`.
- Python ausente nas portas Bash permite continuar após aviso. A entrada `executa` depende do Python para alcançar seu fallback. `bin/suite.sh:64-71`, `bin/registro_job.py:1,429-441`.
- TERM e INT no intermediário passam por tratadores novos. Um sinal dirigido ao grupo pelo titular pode atingir o filho diretamente e também pelo repasse. `bin/codex_admissao.py:142-145`, `bin/registro_job.py:446-488`.
- RC 75 direto é preservado no caminho normal. A disputa pela trava pode mudar o RC de outro job. `bin/tests/test_registro_job.sh:60-68,100-117`, `bin/trava_teste.sh:35-38`.
- A reexecução normal `--na-vez` conserva o ID. `bin/suite.sh:62-71,210-216,936-944`.

Equivalência integral sob ENOSPC real, TERM, INT e carga concorrente [nao verificado].

## 6. Escritor, verdade e reconciliação

Identifiquei somente o módulo como escritor de produção da pasta. A publicação reutiliza `colher_rc._publica`. As reservas iguais são serializadas por trava estável e link exclusivo. O vínculo pai-filho é armazenado como ID, sem adquirir a trava do pai. `bin/registro_job.py:99-116,199-215,242-245,269-295`, `bin/colher_rc.py:66-83`.

Não identifiquei ciclo envolvendo duas travas de registros. A permanência de travas operacionais enquanto se escreve o registro é o bloqueio 4. `bin/registro_job.py:374-389`, `bin/suite.sh:212-213`, `bin/sombra.sh:71-72`.

| Situação | Resultado |
|---|---|
| Dono morto, executor vivo | Aberto, DONO MORTO |
| PID reciclado | Identidade anterior morta pelo starttime |
| Máquina reiniciada | Identidade anterior morta pelo boot |
| Dono, executor e grupo locais comprovadamente mortos | Recuperável, SEM CAUSA e `rc_job=null` |
| Executor externo ou identidade incerta | Permanece aberto |
| Reserva órfã comprovadamente não nascida | Recuperável |

`bin/registro_job.py:138-192,361-389,643-648`.

O recuperador escreve apenas SEM CAUSA. A porta fornece as demais classificações. Os problemas restantes de integridade entre causa, bruto e decisão estão no bloqueio 7. `bin/registro_job.py:335-359,384-386,727-732`.

## 7. Medida e contrato x_2

Para os JSON legíveis dentro da janela, a soma por tipo fecha assim:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO é subconjunto de `sem_final`. DESCOBERTO inclui novamente DONO MORTO, pistas descobertas e linhas de perdas. Os ilegíveis são contados antes do filtro temporal. Esses números não são parcelas disjuntas do universo. `bin/registro_job.py:625-662`.

`CLOCK_REALTIME_COARSE` ainda admite dois casos de borda:

- Reserva efetuada depois do corte pode receber o instante do tick anterior e ficar fora da janela.
- Recibo anterior à reserva, situado no mesmo tick, pode satisfazer o intervalo inclusivo.

Um recibo copiado com mtime antigo também fica fora da busca. `bin/registro_job.py:282,530-546,636`.

### Conferência das exigências

| Exigência de x_2 | Resultado |
|---|---|
| Universo da fatia a | Todas as portas possuem chamadas ao instrumento. Cobertura efetiva reprovada pelos bloqueios 1–3 e 5. |
| ID exclusivo, pai e publicação durável | Implementados. `bin/registro_job.py:269-295` |
| Conclusão idempotente | Implementada com recusa da conclusão divergente. `bin/registro_job.py:344-359` |
| Identidades de dono e executor | Presentes. Container permanece `None`. A reconciliação externa está declaradamente adiada. `bin/registro_job.py:302-313,365-372` |
| Recuperação na medida | Bloqueio 10. `bin/registro_job.py:616-662` |
| Prazo e job preservado | Bloqueios 3–6. |
| Numerador e denominador | Implementados, inclusive SEM CAUSA. `bin/registro_job.py:649-662` |
| Referência histórica | 393/942 e ressalva da comparabilidade presentes. `bin/registro_job.py:663` |
| Wrapper e leitor Stop | Declarados para fatia b. `x_2_contrato.md:15-16` |
| Primeiro efeito real, percentual superior a 42%, APROVA-DIFF e reversão operacional | [nao verificado] |

## 8. Aviso de abertura indisponível e chamadores que copiam portas

Sem o módulo ao lado, perde-se o registro. A abertura sequer alcança `_abertura_perdida`. Nas portas Bash o RC do corpo tende a ser preservado, com acréscimo de stderr. `bin/suite.sh:64-71`, `bin/volta_intermediaria.sh:31-36`, `bin/sombra.sh:77-82`, `bin/suite_impacto_host.sh:27-33`.

| Chamador | Consequência |
|---|---|
| `test_suite_motivo.sh:54` | Aviso adicional. RC e verificações de diagnóstico continuam. Sem registro. `bin/tests/test_suite_motivo.sh:82,112` |
| `test_suite_rota_pista.sh:41` | Aviso no stderr separado. Sem registro. `bin/tests/test_suite_rota_pista.sh:165,351` |
| `test_rm_com_guarda.sh:114` | A maioria das chamadas descarta a saída. Sem registro. `bin/tests/test_rm_com_guarda.sh:151,184-186` |
| `test_suite_pista_c16.sh:172` | Aviso na saída combinada. O selo julga RC e trechos. Sem registro. `bin/tests/test_suite_pista_c16.sh:180-200` |
| `test_acorda.sh:359` | Aviso em `suite.out`. RC colhido separadamente. Sem registro da suite copiada. `bin/tests/test_acorda.sh:424-428` |
| `test_suite_pouso_na_pista.sh:971,976,998,1018` | Aviso separado do stdout. Sem registro. `bin/tests/test_suite_pouso_na_pista.sh:357-358` |
| `test_volta_intermediaria_rc.sh:21-22` | Agora copia o escritor e exige 40 registros. Sua ausência reprova a fixture. `bin/tests/test_volta_intermediaria_rc.sh:171-187` |
| `test_suite_impacto.py:117-119` | Agora copia os módulos e fornece raiz descartável. `bin/tests/test_suite_impacto.py:89-91,999-1010` |
| `test_suite_impacto_host_mundo.sh:107-111` | A montagem possui variante com escritor e variante sem escritor. A última aceita o aviso. `bin/tests/test_suite_impacto_host_mundo.sh:132-171` |
| `test_sombra_captura_teste.sh:15` e `test_sombra_bloco_falhou_rc.sh:15` | Extraem funções. A abertura geral da porta fica fora da prova. `bin/tests/test_sombra_captura_teste.sh:36-43`, `bin/tests/test_sombra_bloco_falhou_rc.sh:29-35` |
| `test_pista_certifica.sh:66` | Usa a suite como fonte da definição de flags. `bin/pista_certifica.sh:87` |

A distinção entre **“não abriu” e “não houve job”** segue impossível em todos os casos. A própria docstring declara que perdas sem linha persistida ficam somente no stderr. A medida não lê esse stderr nem publica um indicador de cobertura indeterminada. `bin/registro_job.py:600-662`.

## 9. Pétrea e selos existentes

O diff fornecido não altera diretamente item da JUIZ-FECHADA. A varredura dos módulos eliminou os nomes que haviam tornado `test_suite_impacto.py`

[truncado em 20000 de 24584 caracteres]

## 20/12 09:37 · sessao ba45306b5d25 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED, mutantes e suite | onde: app/colaboradores/views.py:3121

### Cura

- Função interna `recusar` chama o registrador canônico e entrega o mesmo motivo na resposta HTTP. `app/colaboradores/views.py:3121`
- As quatro recusas preservam seus status, textos e ordem das checagens. A recusa por permissão passa `cid`, as demais passam `colab`. `app/colaboradores/views.py:3126`, `:3132`, `:3150`, `:3156`

### Testes [nao verificado]

- Quatro testes HTTP verificam usuário, colaborador, motivo, exatamente uma linha de log, status, corpo da resposta e ausência de criação de `RegularizacaoExterna`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:118`
- GET do formulário e regularizações válidas verificam ausência de logs de recusa. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:85`, `:99`, `:109`

### RED e mutantes

O RED esperado dos quatro testes novos é a ausência de registro capturado por `assertLogs`. A execução fica pendente de certificação pelo Code. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:120` [nao verificado]

Cada mutante restaura a resposta HTTP original exclusivamente em uma recusa. Os quatro patches passaram individualmente por `git apply --check`.

**M1 — Sem permissão.** Teste `test_regularizar_sem_permissao_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:130`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3125,3 +3125,3 @@
     if not tem_acao(request.user, 'regularizar_batida'):  # J3 rbac 20/07: juiz por acao
-        return recusar(HttpResponseForbidden, 'Sem permissao para regularizar.', cid)
+        return HttpResponseForbidden('Sem permissao para regularizar.')
     colab = get_object_or_404(Colaborador, pk=cid)
```

**M2 — Categoria inválida.** Teste `test_regularizar_categoria_invalida_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:136`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3131,3 +3131,3 @@
         if categoria not in validas:
-            return recusar(HttpResponseBadRequest, 'Escolha o motivo da regularizacao.', colab)
+            return HttpResponseBadRequest('Escolha o motivo da regularizacao.')
         motivo = (request.POST.get('motivo') or '').strip()
```

**M3 — Nenhum item.** Teste `test_regularizar_sem_itens_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:141`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3149,3 +3149,3 @@
         if not itens:
-            return recusar(HttpResponseBadRequest, 'Nenhum item informado.', colab)
+            return HttpResponseBadRequest('Nenhum item informado.')
         reg = criar_regularizacao_externa(
```

**M4 — Vínculo encerrado.** Teste `test_regularizar_vinculo_encerrado_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:145`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3155,3 +3155,3 @@
             from chamados.services.trilha_reabertura import MENSAGEM_VINCULO_ENCERRADO
-            return recusar(HttpResponseBadRequest, MENSAGEM_VINCULO_ENCERRADO, colab)
+            return HttpResponseBadRequest(MENSAGEM_VINCULO_ENCERRADO)
         return resposta_acao(request, ok=True, volta_padrao=reverse('core:dashboard'),
```

### Verificação local

- Sintaxe por `ast.parse`, com `PYTHONDONTWRITEBYTECODE=1`, aprovada nos dois arquivos alterados.
- `git diff --check` aprovado.
- RED, execução dos mutantes, censo e suite inteira [nao verificado], conforme o rito solicitado. [nao verificado]

O verde do resumo refere-se à construção e às verificações estáticas realizadas. [nao verificado]

## 20/12 09:36 · sessao 911f52b471e6 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a permanencia incondicional das 35 fichas no lote | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:52

## DIVERGENCIA — 1 restante

O V2 define o lote como **“TODA violacao comprovada da matriz”**, mas determina que **“as 35 continuam dentro dele”**. A segunda determinação dispensa a comprovação individual exigida pela primeira e pelo ADR. (Anexo x_1; ADR 0004:52.)

Há evidência concreta:

- **NK28:** o leitor atual consulta `estado_da_porta` e formata sua resposta. A permanência do recálculo histórico está [nao verificado]. (`app/folha/porta_export.py:1428-1429`; anexo x_3, achados de triagem.)
- **CO45:** o CSV seleciona uma competência, enquanto a consulta pessoal percorre todas. A equivalência das perguntas exige demonstração antes da migração. (`app/colaboradores/views.py:2044-2046,2072`; ADR 0004:52.)

O próprio laudo das 35 identifica a coluna R como conjunto de candidatos à guarda. O V2 também deixou de exigir expressamente o motivo individual de permanência ou saída. (Anexo x_3, §3; anexo x_1.)

**Frase corretiva**, substituindo “as 35 continuam dentro dele, sem prioridade propria”:

> As 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado].

## Conferência das cinco divergências do 0920

| Divergência do x_5 | Resultado | Fundamentação |
|---|---|---|
| 1. Substituição do corte literal | Resolvida | “Substitui expressamente o item do primeiro lote” e PRONTO exige CORTES e ADR atualizados. (`app/docs/CORTES.md:864`; anexo x_1.) |
| 2. Cobertura insuficiente da P3 | Resolvida | “Complementar o censo com as perguntas e os consumidores que ela nao cobre”. A complementação alcança precisamente os limites identificados na guarda. (`app/core/management/commands/gerar_diagrama.py:979-986,1066-1104`; anexo x_1.) |
| 3. Classificação insuficiente | Parcialmente resolvida | “Entra na lista como lacuna a classificar no dossie da propria fatia” impede a exclusão silenciosa por falta de camada. Falta reconciliar individualmente as 35, conforme a divergência acima. (Anexos x_1 e x_5, divergência 3.) |
| 4. Atribuição da violação | Resolvida por autonomia técnica | A ordenação recebe critério definido no aval. A atribuição operacional compete à sessão pela PARADA 5. (`ADR 0004:24,26,61`; `.claude/skills/paradas-e-avais/SKILL.md:40-46`.) |
| 5. PRONTO inexequível pela guarda | Resolvida | O V2 exige extração após o pouso, censo complementar, totais comprovados e lacunas explícitas. Existe caminho de execução em leitura com essas condições. (Anexo x_1; `app/core/management/commands/gerar_diagrama.py:956-1122`.) |

## NOTAS

### 1. Atribuição da violação

É encaixe técnico. A PARADA 5 atribui ao Code a decisão de “ordem e encaixe na fila por DEPENDENCIA DE CODIGO”, registrada em uma linha no RELATO. (`.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

O ADR já estabelece três critérios:

- A unidade é a **pergunta respondida, com a função que a responde**. (ADR 0004:24.)
- Na matriz, a linha representa quem lê e a coluna quem é lido. (ADR 0004:26-35.)
- A migração ocorre uma pergunta por vez, da base para cima. (ADR 0004:61.)

A sessão pode adotar a regra proposta no x_5, atribuindo a aresta à origem leitora e o recálculo à pergunta cuja resposta foi duplicada. A escolha específica permanece técnica e deve ser registrada no RELATO. (Anexo x_5, divergência 4; PARADA 5, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

### 2. Lacunas e lista ordenada

Os dois requisitos são conciliáveis. Uma organização possível da lista, pela PARADA 5, é:

- Camadas 0, 1, 2 e 3, em ordem ascendente.
- Ao final do documento, lacunas sem camada demonstrada, identificadas como pendentes de classificação.
- Após a classificação no dossiê, inserção da pergunta na posição correspondente antes da sua migração.

Essa posição documental preserva a ordem das perguntas classificadas. A posição operacional da lacuna permanece [nao verificado] até a classificação. (Anexo x_1; ADR 0004:61; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.)

### 3. Conferência dos fatos citados

| Fato | Conferência |
|---|---|
| CORTES.md:864 | Confere. “1o lote = as 35 fatias que a leitura contou (34 fichas de dinheiro e a HL31)”. (`app/docs/CORTES.md:864`.) |
| ADR:61 | Confere. Primeiro lote de 35, uma pergunta por vez, da base para cima. (ADR 0004:61.) |
| RELATO:475 | O conteúdo existe. A resposta pela opção B também consta do registro vivo. (Anexo x_2, RELATO:475 e 46; `app/docs/RELATO.md:431`.) |
| Registro com camadas 1 e 2 | Confere. A guarda admite exclusivamente essas duas classificações. (`app/core/juizes.py:1523-1635`; `app/core/management/commands/gerar_diagrama.py:979`.) |
| Duas não classificadas | Confere. Uso humano/smoke da porta e horas do PAR. (`app/core/juizes.py:1638-1643`.) |
| Dois padrões nominais de recálculo | Confere. FE05 e HL31. (`app/core/management/commands/gerar_diagrama.py:1031-1032,1066-1089`.) |
| NE2 fora dos detectores | Confere. O limite `max(hoje, data_inicio) if data_inicio else hoje` aparece na autoridade e na função de tela. (`app/escala/models.py:1113`; `app/escala/services/fase_na_tela.py:25`.) |
| P3 construída em cópia | Confere pelo anexo x_2, RELATO:1182-1194. Pouso [nao verificado]. | [nao verificado]
| Atalho v11.2 autorizado às 00:39 | [nao verificado]. |

### 4. Compatibilidade e execução

- A ampliação do lote preserva a autoridade única, a camada aberta e a migração da base para cima. (`app/docs/LEIS.md:60,139-140`; ADR 0004:19-24,61.)
- O censo e o registro documental são executáveis respeitando os proibidos do aval. Os atos protegidos continuam exigindo `!` quando uma futura fatia os alcançar. (Anexo x_1; `CLAUDE.md:190-192`.)
- As fatias que dependerem de juiz em unificação por outra obra viva seguem para a respectiva dona. (`app/docs/CORTES.md:854-855`.)
- No registro, cabe sincronizar também o BACKLOG, cuja descrição ainda menciona o lote de 35. (`app/docs/BACKLOG.md:2402`; anexo x_2, BACKLOG:2404.)
- Os totais exaustivos por camada e o impacto em produção permanecem [nao verificado].

**Conclusão:** corrigida a permanência incondicional das 35, os demais pontos do V2 são compatíveis com o ADR, as leis e o rito da obra. (Anexo x_1; ADR 0004:24,52,61; `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

## 20/12 09:23 · sessao d782b47e1b6e · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir o escopo da medida e do corte | onde: app/docs/CORTES.md:864, app/core/management/commands/gerar_diagrama.py:979

## DIVERGÊNCIAS

### 1. O lote de 35 integra o corte literal de Ronald

O corte da P1 determina expressamente: “1o lote = as 35 fatias que a leitura contou (34 fichas de dinheiro e a HL31), uma pergunta por vez (P4).” Portanto, emendar somente o ADR deixaria uma contradição com o corte registrado. A descrição pela etiqueta “toca dinheiro” também é inexata, pois HL31 está fora do subtotal financeiro. (`app/docs/CORTES.md:864`, anexo x_3, §3.)

Ronald pode substituir essa determinação por novo aval literal, conforme a L-117. (`app/docs/LEIS.md:140`.)

**Frase corretiva**

> Substitui expressamente o item do primeiro lote do PIRAMIDE-P1-OPCAO-B-1912-1945, refletindo a substituição na consequência do ADR 0004. O lote anterior de 34 fichas financeiras e HL31 passa a abranger todas as violações comprovadas da matriz.

### 2. A guarda P3 não mede exaustivamente as violações das quatro camadas

A cobertura efetiva da guarda é a seguinte.

| Objeto | O que enxerga | Prova |
|---|---|---|
| Arestas | Dependências entre autoridades registradas, inclusive através de auxiliares, composições ausentes ou decorativas e a proibição 1→2. | `gerar_diagrama.py:935-953,971-1012` |
| Ciclos | Ciclos no grafo das autoridades registradas. | `gerar_diagrama.py:1015-1028` |
| Recálculo | Dois padrões específicos, FE05 e HL31. | `gerar_diagrama.py:1031-1089` |
| Templates | Referências incertas a símbolos registrados e o padrão específico de FE05. | `gerar_diagrama.py:836-845,1073-1078` |
| Respondedor sem chamador | Autoridades inscritas sem leitura demonstrável. | `gerar_diagrama.py:1092-1104` |

Os caminhos da tabela referem-se a `app/core/management/commands/gerar_diagrama.py`.

A guarda deixa escapar:

- Arestas envolvendo fatos crus e consumidores enquanto extremos classificados da matriz. A classificação aceita exclusivamente camadas 1 e 2. (`gerar_diagrama.py:979-986`.)
- Recálculos diferentes dos dois padrões reconhecidos. (`gerar_diagrama.py:1066-1089`.)
- Respondedores redundantes desconhecidos do registro. Mesmo o mutante de respondedor novo precisa acrescentar sua referência ao universo examinado. (`app/core/tests/test_piramide_dos_juizes.py:291-299`.)

**Frase corretiva**

> Antes da P4, extrair em somente leitura os achados da guarda P3 pousada e complementar o censo com a conferência das perguntas e dos consumidores que ela não cobre, pelo código e pelo inventário da P0/P2. Publicar os totais comprovados e as lacunas [nao verificado], sem alterar os selos.

### 3. A camada do registro JUIZES é insuficiente para ordenar o lote

`JUIZES` registra família, pergunta e referência da autoridade. As camadas estão em uma estrutura auxiliar que admite apenas 1 e 2. Há ainda duas perguntas expressamente não classificadas. (`app/core/juizes.py:7-8,1520-1643`.)

Das 35 fichas, FE05 e HL31 possuem detectores nominais próprios, mas suas autoridades aparecem no passivo de recálculo, fora da classificação de camadas de `JUIZES`. (`app/core/juizes.py:2002-2009`, `gerar_diagrama.py:1031-1032`.)

**Há risco demonstrável de exclusão silenciosa.** NE2, por exemplo, tem o cálculo do limite da âncora repetido na tela e na autoridade. Esse padrão não pertence aos dois detectores da P3. (`app/escala/models.py:1111-1113`, `app/escala/services/fase_na_tela.py:23-25`, `gerar_diagrama.py:1066-1089`, anexo x_3, ficha NE2.)

**Frase corretiva**

> A camada será obtida do registro quando disponível e demonstrada pelo código e pela ficha da P0/P2 nos demais casos. Toda ficha anterior será reconciliada com a nova lista, com motivo comprovado para sua permanência ou saída.

### 4. A ordem por camada precisa definir a atribuição das violações

A matriz estabelece que a linha lê a coluna. O aval omite qual extremo determina a posição da violação na fila. (`app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:26-35`, anexo x_1.)

Isso altera concretamente a ordem:

- A aresta `cobranca_orfa` → `periodos_do_dia` pode ser atribuída à camada 1 ou 2. (`app/core/juizes.py:1580,1627,2016-2022`.)
- FE05 pode ser atribuída à autoridade C2 ou ao consumidor C3. (Anexo x_3, ficha FE05.)

**Frase corretiva**

> Ordenar pela camada da pergunta a corrigir. Para arestas proibidas, usar a camada da origem leitora, registrando também o destino. Para recálculos, usar a camada da pergunta cuja resposta foi duplicada. Agrupar os sítios por pergunta, uma migração por vez.

### 5. O PRONTO exige uma medida que a guarda atual não entrega

É possível extrair os achados existentes com uma leitura dos retornos da guarda, preservando os selos. Contudo, essa leitura não preenche a cobertura ausente nem classifica consumidores nas camadas 0 e 3. (`gerar_diagrama.py:971-1012,1066-1089`.)

**Frase corretiva**

> PRONTO: substituição do primeiro lote registrada no corte e no ADR, censo de leitura concluído com universo e cobertura demonstrados, totais por camada no RELATO e lista nominal ordenada da P4. Lacunas de cobertura permanecem explícitas e impedem declarar a medida completa. A P4 continua fechada até esse marco.

## NOTAS

### 1. Conferência das referências

| Referência | Resultado |
|---|---|
| ADR:61 | Confere. Primeiro lote de 35 fichas. |
| ADR:64 | Confere. O `[nao verificado]` refere-se ao total de violações por camada **fora do lote** e ao impacto em minutos ou reais. |
| RELATO:475 | O conteúdo existe, conforme anexo x_2 e `app/docs/RELATO.md:431` da cópia. |
| Corte da P1 | Opção B confirmada em `app/docs/CORTES.md:863-868`. |
| Estado da P3 | JP3 construída em cópia, conforme anexo x_2, RELATO:1186-1194. Pouso [nao verificado]. | [nao verificado]
| Atalho v11.2, autorizado às 00:39 | [nao verificado]. |

As referências ao ADR pertencem a `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md`.

### 2. Guarda verde não significa passivo zero [nao verificado]

O verde exige igualdade entre os achados atuais e o passivo nominal. A diferença deve ser zero nas duas direções. (`app/core/tests/test_piramide_dos_juizes.py:51-84`, `gerar_diagrama.py:1107-1113`.)

No hash, o passivo declarado contém:

| Categoria | Quantidade |
|---|---:|
| Aresta proibida 1→2 | 1 |
| Recálculos | 2 |
| Ciclos | 0 |
| Autoridade sem chamador demonstrável | 1 |
| Incerteza nominal | 1 |

Fonte: `app/core/juizes.py:2002-2031`.

Essas categorias representam unidades diferentes. A confirmação semântica da aresta estática ainda exige considerar seu percurso condicionado, indicado na própria justificativa do passivo. (`app/core/juizes.py:2016-2022`.)

Assim, a P4 pode receber violações existentes mesmo com a P3 verde. FE05 e HL31 são dois exemplos comprovados no código da cópia. (`app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234`, `app/holerite/views.py:397-413,1079`.)

### 3. Compatibilidade com as leis e o rito

O novo critério de prioridade é compatível com a autoridade única, a camada aberta, a migração da base para cima e a autonomia de encaixe técnico. (`app/docs/LEIS.md:60,139-140`, `app/docs/PROMPTS.md:3602`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

O registro e o censo de leitura podem ser realizados antes da abertura da P4, respeitando os atos que exigem `!`, a passagem pela prova da etapa anterior e o dossiê antes do construtor. (`CLAUDE.md:190-192`, `.claude/skills/paradas-e-avais/SKILL.md:47-59`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.)

**Total exaustivo por camada e impacto em produção permanecem [nao verificado].**

## 20/12 09:22 · sessao 9c61d2635595 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520

- **D1.** O teste usa `Context()` real, mantém a contagem esperada em `1` e exige `reabrir_tem_pendentes=False`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520`
- **Conta c55.** Âncora e irmã possuem texto e instante de resposta. Das duas perguntas, zero estão pendentes a cobrar, em ambas as condições de entrega. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:400,486` e `app/chamados/services/acoes_disputa.py:116`.
- **D2.** Removida exclusivamente a linha de `test_recobrar_questionario.py`. `app/core/tests/testes_sem_relogio.txt:127`
- **D3.** O diff contém somente os dois arquivos autorizados.

**Mutantes**

- Apagar a publicação de `reabrir_tem_pendentes` deve causar `KeyError` na nova asserção. `app/chamados/templatetags/chamados_tags.py:277`. Execução [nao verificado].
- Repor a linha removida faz o cálculo estático de `curados` retornar `test_recobrar_questionario.py`. Verificado em memória. `app/core/tests/test_selo_teste_sem_relogio.py:73`

**Prova local**

- `ast.parse` e `git diff --check` passaram.
- Conferência estática do selo retornou zero divergências. `app/core/tests/test_selo_teste_sem_relogio.py:67`
- Testes completos bloqueados pela ausência dos módulos Django. Resultado da suíte [nao verificado]. [nao verificado]
- `find` confirmou ausência de `__pycache__` e `.pyc` em `app/`.

## 20/12 09:19 · sessao 413c2fee07cb · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os dois testes e o mutante em Django | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520

**Correções**

- D1 — `Context()` real, retorno `1` preservado e asserção de `reabrir_tem_pendentes is False`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520-522`.
- D2 — Removida exclusivamente a linha de `test_recobrar_questionario.py`. `app/core/tests/testes_sem_relogio.txt:127`.
- D3 — Diff restrito aos dois arquivos autorizados.

**Conta do c55:** duas perguntas respondidas, zero pendentes a cobrar e uma resposta corrigível, tanto na competência entregue quanto na aberta. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:406,477,497-522` e `app/chamados/services/acoes_disputa.py:116-133`.

**Provas**

- RED original reproduzido nas duas condições do c55.
- `py_compile` passou, com gravação de bytecode suprimida. [nao verificado]
- Varredor do selo executado em memória. Antes, um curado. Depois, zero curados e zero novos.
- Execução completa impedida pela ausência de `django.template` e `django.test` no sandbox. [nao verificado]

**Mutantes**

- Apagar a atribuição em `app/chamados/templatetags/chamados_tags.py:277` deve provocar `KeyError` na nova asserção. [nao verificado]
- Repor a linha removida da lista reproduziu a diferença que o selo reprova em `app/core/tests/test_selo_teste_sem_relogio.py:74`.

Certificação pendente pelo Code e pelo opus verificador.

## 20/12 09:18 · sessao 439edc0c3725 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar RED-CERTO, mutantes e inteira | onde: app/ponto/tests/test_intervalo_regressoes_f21.py:5

## Cura entregue

- A proteção da ata ordinária exige que os insumos atuais reproduzam a impressão gravada com uma versão anterior declarada.
- Competência aberta relavra sem a nova exigência de trava obrigatória. Competência entregue preserva a ata, inclusive com `forcar`. As guardas especiais seguem a f20d. [cartorio.py:1432](ponto/services/cartorio.py:1432)
- B5 publica pela versão aplicável à data. A dublura do C7 foi completada porque a troca exclusiva da versão ainda exige consultar a entrega. [cartorio.py:1727](ponto/services/cartorio.py:1727), [test_c7_razao_sobra_sem_banco.py:114](ponto/tests/test_c7_razao_sobra_sem_banco.py:114)

## Prova local

- `py_compile` passou nos três arquivos alterados. [nao verificado]
- Seis testes sem banco passaram. A tentativa dos módulos afetados encontrou 30 erros de importação por ausência de `django.db`. [Registro da execução](</tmp/tmp.HJksqdNppz/f21b-testes.log>) [nao verificado]
- A sonda por AST das funções reais verificou 20 casos da guarda e detectou divergências nos quatro mutantes. Os quatro patches passaram `git apply --check --recount --unidiff-zero`. [Sonda](</tmp/tmp.HJksqdNppz/prova_f21b.py>)
- REDs ORM e inteira permanecem **[nao verificado]**, sujeitos à certificação pelo Code.

## REDs

| Teste | Mutante esperado | [nao verificado]
|---|---|
| B4 existente, fotografia entregue | M2 |
| Entregue com batida diferente | M1 |
| Aberta, somente bump, em ordem inversa | M3 |
| Entregue, somente bump, com `forcar` | M2 e M4 |

[test_intervalo_regressoes_f21.py:235](ponto/tests/test_intervalo_regressoes_f21.py:235)

## Diagnóstico dos 26 FAIL

O [r.md completo](</tmp/tmp.HJksqdNppz/r.md>) contém uma linha individual para cada FAIL do x_1, com o caminho, a causa provável e a razão pela qual a cura deve resolvê-lo. A ligação causal individual permanece **[nao verificado]** por execução.

## Mutantes

### M1

Restabelece a proteção de todo o estoque julgado desde a versão 6.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1440,4 +1440 @@
-            if not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
-                return False
-            if not any(cel.impressao == imprimir(regra=anterior)
-                       for anterior, _ in REGRA_VERSOES if anterior < regra):
+            if not cel.julgada_em or (regra or 0) < 6:
```

### M2

Retira a proteção ordinária pela impressão anterior.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1442,3 +1442 @@
-            if not any(cel.impressao == imprimir(regra=anterior)
-                       for anterior, _ in REGRA_VERSOES if anterior < regra):
-                return False
+            return False
```

### M3

Restabelece a trava obrigatória no dia ordinário aberto.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1445,0 +1446,2 @@
+            if apply_ and not (tinha_sem_hora or ponta):
+                travar_entrega()
```

### M4

Permite que `forcar` ignore a proteção ordinária.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1440 +1440 @@
-            if not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
+            if forcar or not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
```

## 20/12 09:06 · sessao d6177e180782 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED e mutantes K3/K6/K7/N9, seguido de opus verificador | onde: bin/tests/test_juiz_novo_tem_corte.sh:118

## Cura

- A base passa a encolher exclusivamente por edição deliberada. Cada autoridade ausente do registro gera uma falha com instrução para retirar sua linha no mesmo commit. `bin/tests/test_juiz_novo_tem_corte.sh:15-16,72-82`.
- Os ensaios sintéticos conferem as falhas e a integridade do conteúdo da base. `bin/tests/test_juiz_novo_tem_corte.sh:87-115`.
- A composição da prontidão foi declarada, respeitando as camadas 2 e 1. `app/core/juizes.py:1605,1588,1939-1940`.

## Prova

Selo executado na cópia, rc=0. `bin/tests/test_juiz_novo_tem_corte.sh:118`.

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

Censo em Python puro. `app/core/management/commands/gerar_diagrama.py:825-1121`.

```text
autoridades: 90
autoridades ausentes do universo AST: []
fontes ilegiveis: []
erros de camadas/composicoes: []
arestas: ([], [])
ciclos: ([], [])
incertezas: ([], [])
recalculo: ([], [])
sem chamador: ([], [])
```

A composição encontrada pelo censo percorre `app/folha/export.py:1276`, `app/folha/causas.py:62` e `app/ponto/supra_juiz.py:91`. Na base, a diferença de arestas continha exclusivamente essa composição.

```text
bash -n: OK
py_compile: OK (app/core/juizes.py)
git diff --check: OK
```

O diff contém exclusivamente os dois arquivos autorizados. Os temporários foram removidos. `app/core/juizes.py:1939-1940`, `bin/tests/test_juiz_novo_tem_corte.sh:85-86`.

## RED-CERTO

| Caso | Resultado exigido | Selo |
|---|---|---|
| Autoridade saiu do registro | 1 falha | `bin/tests/test_juiz_novo_tem_corte.sh:114` |
| Saída junto com entrada sem corte | 2 falhas | `bin/tests/test_juiz_novo_tem_corte.sh:115` |
| Reescrita da base sintética | Falha na comparação | `bin/tests/test_juiz_novo_tem_corte.sh:101-103` |
| Composição ausente | Diferença de arestas | `app/core/tests/test_piramide_dos_juizes.py:51-61` |

A leitura pela expressão regular antiga retornou 87 autoridades e deixou duas autoridades da base ausentes. `bin/tests/juizes_antes_da_trava.txt:39-40`.

Certificação dos RED, execução dos mutantes e suíte pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_juiz_novo_tem_corte.sh:72 e app/core/juizes.py:1939, testemunha=core.mapa.contrato::referencias_juizes (app/core/mapa/contrato.py:158), RED=bin/tests/test_juiz_novo_tem_corte.sh:114-115 e app/core/tests/test_piramide_dos_juizes.py:51, quem-mais-le=bin/regua.sh:138-145 e app/core/management/commands/gerar_diagrama.py:971, juizes novos=0, padrao=Architecture Conformance Test

## Mutantes

Os quatro patches passaram em `git apply --check --recount --unidiff-zero`. Execução dos mutantes [nao verificado].

### K3

Restaura a expressão regular antiga. O selo inteiro deve ficar vermelho pelas autoridades ausentes. `bin/tests/test_juiz_novo_tem_corte.sh:72-82`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -32,5 +32,2 @@
-if ! AGORA="$(cd "$R/app" && PYTHONDONTWRITEBYTECODE=1 python3 -c \
-    'from core.mapa.contrato import referencias_juizes; print("\n".join(referencias_juizes()))' | sort -u)"; then
-  echo "juiz_novo: falhou a leitura do registro JUIZES"
-  exit 1
-fi
+AGORA="$(grep -oE "'[a-z_/]+\.py::[A-Za-z_][A-Za-z_0-9.]*'" "$R/app/core/juizes.py" \
+         | tr -d "'" | sort -u)"
```

### K6

Retira a contagem de falhas por autoridade ausente. Deve derrubar os dois casos novos. `bin/tests/test_juiz_novo_tem_corte.sh:114-115`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -77 +77 @@
-    _falha "juiz da base ausente do registro: $j -- se a saida foi deliberada, tire a linha de juizes_antes_da_trava.txt no mesmo commit" [nao verificado]
+    echo "juiz da base ausente do registro: $j -- se a saida foi deliberada, tire a linha de juizes_antes_da_trava.txt no mesmo commit" [nao verificado]
```

### K7

Restaura a reescrita da base. Deve derrubar a comparação do conteúdo nos dois casos novos. `bin/tests/test_juiz_novo_tem_corte.sh:101-103,114-115`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -78,0 +79,3 @@
+  if [ -n "$sumiram" ]; then
+    printf '%s\n' "$registro" > "$base"
+  fi
```

### N9

Remove a composição nova. Deve derrubar `test_selo_1_camadas_composicoes_e_matriz` pela aresta sem declaração. `app/core/tests/test_piramide_dos_juizes.py:51-61`.

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1939,2 +1938,0 @@
-    (('fechamento', 'quanto da competencia esta cumprido (prontidao)?'),
-     ('chamado', 'a cobranca do dia cala porque a celula lavrada diz que o dia nao e de trabalho?')),
```

## 20/12 09:00 · sessao 5695ea5bebde · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED e mutantes K4/K5, seguido de opus verificador | onde: bin/tests/test_juiz_novo_tem_corte.sh:110

## Cura

- Base acrescida exclusivamente das duas autoridades anteriores à trava, com justificativa histórica no selo. `bin/tests/juizes_antes_da_trava.txt:39-40`, `bin/tests/test_juiz_novo_tem_corte.sh:16-18`.
- `MotorBase.calcular_periodo` permanece sujeito ao corte existente. `app/docs/CORTES.json:603-605`, `bin/tests/test_juiz_novo_tem_corte.sh:61-65`.
- Nome simples de método exige unicidade no registro inteiro. O casamento literal exige o nome completo. `bin/tests/test_juiz_novo_tem_corte.sh:47-65`.

## Prova

Saída integral do selo, rc=0 (`bin/tests/test_juiz_novo_tem_corte.sh:110`).

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

`bash -n` e `git diff --check` passaram. O diff contém exclusivamente os dois arquivos autorizados. Os arquivos temporários foram removidos. `bin/tests/test_juiz_novo_tem_corte.sh:84-85`.

## RED-CERTO

Antes da cura, o selo acusou:

```text
FALHA: MORDE: nome simples unico (esperado 0 juiz novo sem corte)
```

`bin/tests/test_juiz_novo_tem_corte.sh:104`.

| Caso | Resultado exigido | Linha do selo |
|---|---|---:|
| Juiz novo sem corte | Vermelho | 103 |
| Nome simples único | Verde | 104 | [nao verificado]
| Nome simples repetido | Vermelho | 105 |
| Nome qualificado com nome simples repetido | Verde | 106 | [nao verificado]
| Corte de nome parcialmente coincidente | Vermelho | 107 |

Os casos utilizam a mesma verificação do selo, com base e cortes temporários. `bin/tests/test_juiz_novo_tem_corte.sh:86-95`.

Certificação dos RED, execução dos mutantes e suíte pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/juizes_antes_da_trava.txt, testemunha=core.mapa.contrato::referencias_juizes, RED=bin/tests/test_juiz_novo_tem_corte.sh, quem-mais-le=bin/regua.sh:138-145, juizes novos=0, padrao=Architecture Conformance Test

## Mutantes

Ambos passaram em `git apply --check --recount --unidiff-zero`. Execução [nao verificado].

### K4

Remove a exigência de unicidade do nome simples. Deve derrubar o caso de nome repetido. `bin/tests/test_juiz_novo_tem_corte.sh:105`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -64 +63,0 @@
-       [ "$(printf '%s\n' "$registro" | grep -Eic "(::|\.)${simples}$")" -eq 1 ] &&
```

### K5

Permite casar apenas o começo do nome. Deve derrubar o caso `calcular_periodo_x`. `bin/tests/test_juiz_novo_tem_corte.sh:107`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -48 +48 @@
-  grep -qiF "corte Ronald: juiz $1 nasce" "$2"
+  grep -qiF "corte Ronald: juiz $1" "$2"
```

## 20/12 08:58 · sessao 1ef606e9685c · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado 2 | proximo: Code certificar RED e mutantes, seguido do opus verificador | onde: app/core/juizes.py:2014

## Entrega P3d

- **D1:** seis perguntas reclassificadas para a camada 2, conforme os laudos. `app/core/juizes.py:1525,1536,1540,1541,1543,1614`.
- **D2:** percurso pelas auxiliares, com término em caso de recursão e conservação do caminho testemunha. `app/core/management/commands/gerar_diagrama.py:940-953`.
- **D3:** resolução de métodos por instância, incluindo as quatro arestas omitidas no laudo. `app/core/management/commands/gerar_diagrama.py:879-929`.
- **D4:** passivo nominal de incertezas com catraca bidirecional. `app/core/juizes.py:2024`, `app/core/management/commands/gerar_diagrama.py:1116-1120`.
- **D5:** propagação de apelidos, reexportações encadeadas e exclusão de expressões inúteis. `app/core/management/commands/gerar_diagrama.py:622-670,682-770`.
- **D6:** 148 composições adicionais declaradas e uma aresta proibida registrada no passivo. `app/core/juizes.py:1700-2019`.
- **D7:** referências do passivo em campos separados. O leitor `mao_unica._registro` devolveu um registro idêntico ao da base. `app/core/juizes.py:2000-2029`, `bin/mao_unica.py:84-142`.

## Medição

Censo executado em Python puro, sobre 1.083 fontes, comparando a base fornecida com a cópia construída. `app/core/management/commands/gerar_diagrama.py:825-969`.

| Medida | Antes | Depois |
|---|---:|---:|
| Perguntas camada 1 | 59 | 53 |
| Perguntas camada 2 | 42 | 48 |
| Não classificadas | 2 | 2 |
| Autoridades distintas | 90 | 90 |
| Arestas | 26 | 175 |
| Composições declaradas | 26 | 174 |
| Incertezas por autoridade-alvo e sítio | 248 | 147 |
| Ciclos | 0 | 0 |
| Tempo do censo | 3,634 s | 7,999 s |

O novo censo também individualiza 214 sítios Python de incerteza, incluindo despachos dinâmicos sem alvo identificável. Um deles pertence diretamente ao corpo de uma autoridade. `app/core/management/commands/gerar_diagrama.py:906-953`.

## Passivo encontrado

- **Aresta proibida:** `cobranca_orfa` alcança estaticamente `periodos_do_dia`. O argumento `fortes=True` encerra esse ramo antes da consulta à batida, justificando conservar a camada 1 e registrar a ocorrência nominalmente. `app/escala/services/regeneracao.py:138,151`, `app/chamados/juizes.py:131-134`, `app/core/juizes.py:2014-2020`.
- **Incerteza:** `EscalaColaborador.marcos_do_dia` consulta o método homônimo do template. A ambiguidade permanece explícita. `app/escala/models.py:335,1245,1280`, `app/core/juizes.py:2024-2029`.

**D3 — particularidade da implementação:** `TipoEscala` também define `eh_dia_trabalho` e `marcos_do_dia`. A resolução dos quatro sítios do laudo utiliza os contratos de retorno dos carregadores de vínculo. `app/escala/models.py:335,952`, `app/escala/alimentacao.py:240`, `app/core/management/commands/gerar_diagrama.py:879-900`.

## Prova entregue

- `python3 -m py_compile` retornou rc 0 para os três arquivos da entrega.
- O censo retornou diferenças vazias nas catracas de arestas, incertezas e recálculo. `app/core/management/commands/gerar_diagrama.py:971,1053,1116`.
- `git apply --check --recount --unidiff-zero` aceitou os mutantes abaixo individualmente.
- Certificação da suite, RED semântico e execução dos mutantes: **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## Mutantes pedidos

### N1

Suprime a entrada nas auxiliares. As asserções de destino e de caminho devem falhar. `app/core/tests/test_piramide_dos_juizes.py:373,387`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -952 +952 @@
-                    fila.append((destino, trajeto))
+                    continue
```

### N2

Suprime a resolução do método único por instância. `test_N2_metodo_unico_por_instancia_e_homonimo` deve acusar a aresta ausente. `app/core/tests/test_piramide_dos_juizes.py:395`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -920,5 +919,0 @@
-                if len(classes) == 1:
-                    arq, classe, _ = next(iter(classes))
-                    metodo = arq + '::' + classe + '.' + simbolo
-                    if metodo in candidatos:
-                        alvo = metodo
```

### N3

Silencia incertezas novas, preservando a detecção das mortas. A asserção das ocorrências novas deve falhar. `app/core/tests/test_piramide_dos_juizes.py:414`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -1120 +1120,2 @@
-    return diferenca_catraca(atuais, [p[:-1] for p in passivo])
+    _, mortas = diferenca_catraca(atuais, [p[:-1] for p in passivo])
+    return [], mortas
```

### N4

Suprime a propagação do apelido atribuído. O ensaio da aresta ascendente e do ciclo deve perder uma dependência. `app/core/tests/test_piramide_dos_juizes.py:440`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -626 +626 @@
-            locais[nome] = caminho
+            continue
```

### N5

Admite imports de dentro de funções na resolução das reexportações. Os controles de reexportação e ciclo fictício devem acusar a alteração. `app/core/tests/test_piramide_dos_juizes.py:452,464`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -635 +635 @@
-    nos = list(_nos_lexicais(arv.body))
+    nos = list(ast.walk(arv))
```

### N6

Volta a contabilizar nomes soltos como leituras. O controle de respondedor órfão deve falhar. `app/core/tests/test_piramide_dos_juizes.py:478`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -682,2 +682 @@
-    inutil = {id(filho) for no in ast.walk(arv) if isinstance(no, ast.Expr)
-              and isinstance(no.value, (ast.Name, ast.Attribute)) for filho in ast.walk(no.value)}
+    inutil = set()
```

## Mutantes complementares de D1 e D7

### N7

Reverte a classificação da pergunta nº 1. Asserção correspondente em `app/core/tests/test_piramide_dos_juizes.py:97`. Execução [nao verificado].

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1525 +1525 @@
-    ('celula/precedencia', 'o dia e de trabalho para o vinculo?', 2),
+    ('celula/precedencia', 'o dia e de trabalho para o vinculo?', 1),
```

### N8

Reúne arquivo e função na referência do passivo FE05, restaurando o formato anterior. Asserção correspondente em `app/core/tests/test_piramide_dos_juizes.py:134`. Execução [nao verificado].

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -2001 +2001 @@
-    ('FE05: qual ciclo permite oferecer agendamento?', 'ferias/models.py', 'PeriodoAquisitivo.pode_agendar',
+    ('FE05: qual ciclo permite oferecer agendamento?', 'ferias/models.py::PeriodoAquisitivo.pode_agendar',
```

## Fila fora desta fatia

- Equivalências semânticas do selo de recálculo. `app/core/management/commands/gerar_diagrama.py:1037-1086`.
- Encolhimento da lista de não classificadas. `app/core/juizes.py:1638-1643`.
- Retirada de `status_do_dia_lavrado`. `app/core/juizes.py:2009-2012`.

**Entrega:** três arquivos modificados, zero juiz novo e zero arquivo gerado na árvore. `app/core/juizes.py:1523`, `app/core/management/commands/gerar_diagrama.py:825`, `app/core/tests/test_piramide_dos_juizes.py:373`.

## 20/12 08:47 · sessao cb35f46fd1a9 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: regularizar as tres autoridades historicas e certificar RED/mutantes pelo Code | onde: bin/tests/test_juiz_novo_tem_corte.sh:45-51

## Cura entregue

- `referencias_juizes()` lê o valor final de `JUIZES` por `runpy.run_path`. A gramática AST anterior foi removida. `app/core/mapa/contrato.py:158-179`.
- `universo()` utiliza a função pública. A leitura de portas permanece byte a byte igual à da base. `app/core/mapa/contrato.py:182-199`.
- O selo de host consulta a mesma função com Python puro e encerra com erro se a leitura falhar ou vier vazia. `bin/tests/test_juiz_novo_tem_corte.sh:28-36`.

## Comparação com a main

| Leitura | Autoridades distintas |
|---|---:|
| Valor de `JUIZES` na main | 90 |
| Valor de `JUIZES` na cópia | 90 |
| Regex antigo na main | 87 |
| Regex antigo na cópia | 89 |

**Zero juízes novos.** A comparação dos valores completos confirmou igualdade, com 103 perguntas em ambas as versões. O universo contém 75 arquivos, sendo 42 de juízes e 39 de portas. `app/core/juizes.py:190,750,1072,1219,1339`, `app/core/mapa/contrato.py:158-199`.

A regex antiga omitia três autoridades devido ao dígito no caminho.

- `ponto/motor_calculo_v2.py::CICLOS_FERIADO_SIMPLES` — `app/core/juizes.py:322`.
- `ponto/motor_calculo_v2.py::MotorBase.aplicar_tolerancia` — `app/core/juizes.py:225`.
- `ponto/motor_calculo_v2.py::MotorBase.calcular_periodo` — `app/core/juizes.py:1221`.

A limitação da regex já estava registrada em `app/docs/LEIS.md:170`.

Os dois falsos positivos do passivo desapareceram da leitura.

- `ferias/models.py::PeriodoAquisitivo.pode_agendar` — `app/core/juizes.py:1704`.
- `holerite/views.py::_filtrar_universal` — `app/core/juizes.py:1707`.

## Prova executada

Saída integral do selo na cópia.

```text
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::CICLOS_FERIADO_SIMPLES -- falta a frase 'corte Ronald: juiz CICLOS_FERIADO_SIMPLES nasce' no CORTES.md
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::MotorBase.aplicar_tolerancia -- falta a frase 'corte Ronald: juiz MotorBase.aplicar_tolerancia nasce' no CORTES.md
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::MotorBase.calcular_periodo -- falta a frase 'corte Ronald: juiz MotorBase.calcular_periodo nasce' no CORTES.md
juiz_novo: 3 FALHA(S)
```

`rc=1`. O bloqueio restante decorre das três autoridades históricas ausentes da base e das frases exigidas. `bin/tests/test_juiz_novo_tem_corte.sh:45-51`.

Em uma prova temporária, acrescentei exclusivamente essas três referências à **cópia descartável da base**. O selo apresentou:

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

`rc=0`. `bin/tests/test_juiz_novo_tem_corte.sh:64-70`.

- `python3 -m py_compile` e `bash -n` passaram nos arquivos alterados.
- A base `juizes_antes_da_trava.txt` foi conferida byte a byte contra o HEAD.
- `git diff --check` passou. O diff contém exclusivamente os três arquivos autorizados e nenhum arquivo gerado. [nao verificado]

## RED-CERTO

| Caso | Teste em `app/core/tests/test_selo_mapa_contrato.py` |
|---|---|
| Família reescrita | `:116` |
| Pergunta repetida | `:124` |
| Alteração por `globals()` | `:131` |
| Atualizações do registro | `:139` |
| Expansão `**` | `:152` |
| Expressões calculadas | `:164` |
| Referência inválida | `:180` |
| Família inválida | `:186` |
| Registro ausente | `:190` |
| Registro vazio | `:197` |
| Passivo externo ao registro | `:99` |
| Controle integral contra o registro importado | `:78` |

A substituição dos nove casos do antigo teste de forma desconhecida ficou assim. [nao verificado]

| Escrita anteriormente recusada | Novo teste | [nao verificado]
|---|---|
| `update`, atribuição de pergunta e `\|=` | `:139` |
| `criar_registro()`, `criar_familia()`, referência variável e chave variável | `:164` |
| Expansão de famílias e expansão de perguntas | `:152` |

Certificação do motivo do RED e execução dos mutantes pelo Code [nao verificado]. A suíte não foi executada. [nao verificado]

## LEI-AKITA

- Origem — `app/core/mapa/contrato.py:182`.
- Testemunha — `app/core/tests/test_selo_mapa_contrato.py:78-86`.
- Demais leitores — `app/core/mapa/contrato.py:202`, `bin/gerar_mapa.py:30`, `bin/placar_code.sh:271`, `bin/tests/test_juiz_novo_tem_corte.sh:28`, `bin/regua.sh:138-145`.
- Padrão — Architecture Conformance Test.

## Mutantes

Os três patches passaram em `git apply --check --recount --unidiff-zero`. Sua execução permanece a cargo do Code.

### K1

Aceita texto sem `::`. O subcaso `nova.py` deve derrubar o teste da referência inválida. `app/core/tests/test_selo_mapa_contrato.py:180-184`.

```diff
diff --git a/app/core/mapa/contrato.py b/app/core/mapa/contrato.py
--- a/app/core/mapa/contrato.py
+++ b/app/core/mapa/contrato.py
@@ -173 +173 @@
-                    or not re.fullmatch(r'[^:\s]+\.py::[A-Za-z_]\w*(?:\.[A-Za-z_]\w*)*', ref)):
+                    or ('::' in ref and not re.fullmatch(r'[^:\s]+\.py::[A-Za-z_]\w*(?:\.[A-Za-z_]\w*)*', ref))):
```

### K2

Permite registro vazio. Deve derrubar `test_MORDE_registro_vazio_acusa_erro`. `app/core/tests/test_selo_mapa_contrato.py:197-201`.

```diff
diff --git a/app/core/mapa/contrato.py b/app/core/mapa/contrato.py
--- a/app/core/mapa/contrato.py
+++ b/app/core/mapa/contrato.py
@@ -177,2 +176,0 @@
-    if not referencias:
-        raise ValueError('core/juizes.py: JUIZES vazio')
```

### K3

Restaura a leitura por regex do arquivo inteiro. Para certificar este mutante isoladamente, reproduzir a prova temporária com as três referências históricas incluídas somente na base descartável. O vermelho esperado são as duas referências do passivo. `app/core/juizes.py:1704-1709`, `bin/tests/test_juiz_novo_tem_corte.sh:45-51`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -28,9 +28,2 @@
-if ! AGORA="$(cd "$R/app" && PYTHONDONTWRITEBYTECODE=1 python3 -c \
-    'from core.mapa.contrato import referencias_juizes; print("\n".join(referencias_juizes()))' | sort -u)"; then
-  echo "juiz_novo: falhou a leitura do registro JUIZES"
-  exit 1
-fi
-if [ -z "$AGORA" ]; then
-  echo "juiz_novo: leitura do registro JUIZES veio vazia"
-  exit 1
-fi
+AGORA="$(grep -oE "'[a-z_/]+\.py::[A-Za-z_][A-Za-z_0-9.]*'" "$R/app/core/juizes.py" \
+         | tr -d "'" | sort -u)"
```

## 20/12 08:43 · sessao a5c975240550 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: aceitar D1-D3 e registrar a pendencia do rotulo | onde: app/templates/ponto/fechamento.html:79

## 1. Filas da rj1

- **FILA 1 — Parcial.** D1 foi integralmente cumprida. O comentário descreve corretamente o contador. Resta a ambiguidade apontada na rj1 nas duas exibições de “Sem escala”. Contraexemplo: em 05/10, um vínculo iniciado em 15/10 já fornece referência para a competência encerrada em 20/10. (`app/ponto/views.py:1199-1201`, `app/templates/ponto/fechamento.html:79`, `:219`, `app/escala/alimentacao.py:222-224`)
- **FILA 2 — Fechada.** O novo teste demonstra respostas distintas com e sem a geradora da célula. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:122-132`)

A fila 3 permanece aberta, fora do escopo desta volta conforme D3. Uma janela invertida de 21/10 a 20/10 ainda pode produzir respostas diferentes no lote e no singular. (`app/escala/alimentacao.py:382-383`, `app/ponto/services/fechamento.py:145-151`)

## 2. O selo novo

**Separa efetivamente as duas regras.**

| Condição | Resposta exigida | Prova |
|---|---|---|
| Geradora da célula | B encerrado | `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:122` |
| Ambos cobrem o dia | A e B | Mesmo arquivo, `:125-126` |
| Sem geradora | A ativo | Mesmo arquivo, `:128` |
| Referência singular | B encerrado | Mesmo arquivo, `:131` |
| Referência em lote | B encerrado | Mesmo arquivo, `:132` |

A criação de A pelo ORM preserva a geradora nesta montagem.

- B nasce pela porta real, com a geradora conferida antes do encerramento. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:54-62`, `app/ponto/portas/celula.py:1468-1471`)
- Os sinais de regeneração por vigência e âncora retornam quando `created=True`. O encerramento de B altera somente `ativa`, preservando a vigência. (`app/escala/signals.py:54-59`, `:111-116`)
- O outro sinal recompõe turnos materializados. (`app/ponto/signals.py:65-86`, `app/ponto/nucleo.py:61-71`)
- A célula é recarregada do banco após a criação de A. Se sua geradora mudar, a asserção falha imediatamente. (`app/escala/alimentacao.py:75-80`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121-122`)

A sobreposição satisfaz as restrições declaradas no modelo, pois os inícios são distintos e ambas as vigências são válidas. (`app/escala/models.py:1151`, `:1184-1190`)

## 3. Comentário do mapa

**Correto para todos os caminhos de montagem encontrados.** Tanto a página inicial quanto o endpoint de lotes chamam `montar_resumos`, que carrega a janela de cada empresa e conserva somente referências diferentes de `None`. O caminho com empresa selecionada e o caminho Todas compartilham essa montagem. (`app/ponto/views.py:1106`, `:1174`, `app/ponto/services/fechamento_lista.py:76-87`)

## 4. Delta executável

O delta fornecido acrescenta um teste e substitui duas linhas de comentário. Nenhuma alteração executável de produção ou retirada de asserção aparece nele. (`x_7_delta.patch:1`, `app/ponto/views.py:1198-1201`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107-132`)

A identidade Git independente da cópia ficou [nao verificado].

## 5. RED e mutantes

| Mutante | Resultado registrado | Asserção discriminante |
|---|---|---|
| M1 | Morre na lista (`x_4_placar.txt:3`) | Mapa histórico e ausência de referência (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:163`, `:175`) |
| M2 | Morre no ranking (`x_4_placar.txt:4`) | IDs dos integrantes (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:198`) |
| M3 | Morre no lote, lista e ranking (`x_4_placar.txt:5`) | Referência anterior ao fim órfão (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:84-94`, `:139`, `:163`, `:198`) |
| M4 | Morre no teste de paridade (`x_4_placar.txt:6`) | Última referência respondida (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81-94`) |
| M5 | Morre exclusivamente no teste novo (`x_4_placar.txt:7`) | B esperado no lote (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:132`) |

**M5 tem mordida comprovável pelo código.** Retirar `celulas=_cels` faz o juiz aplicar a precedência, escolhendo A. O teste exige B. (`app/escala/alimentacao.py:281-298`, `:370`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:128-132`)

O RED registra cinco falhas e dois erros, incluindo os leitores comportamentais e as guardas estruturais esperadas. (`x_4_placar.txt:2`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:348-370`)

Os patches de M1–M4, as linhas exatas das falhas durante a execução e a causa dos dois erros do RED ficaram [nao verificado].

## 6. Volta e veredito

- Controle: 132 testes, OK. (`x_4_placar.txt:1`) [nao verificado]
- Volta: 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. (`x_5_volta.txt:1`) [nao verificado]
- Autoridade diária preservada. (`app/core/juizes.py:1339-1340`, `app/escala/alimentacao.py:370`)

**D1, D2 e D3 atendidas. Nenhum bloqueio demonstrado pelo delta.** (`x_7_delta.patch:1`, `x_4_placar.txt:7`, `x_5_volta.txt:1`)

Efeitos efetivos em produção [nao verificado].

## 20/12 08:41 · sessao 08281a72e63d · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e opus verificar o diff | onde: app/templates/colaboradores/partials/painel_situacional.html:168

Verde de sintaxe. Execução dos testes, REDs e mutantes [nao verificado]. [nao verificado]

## Cura entregue

| Decisão | Alteração |
|---|---|
| D1 | Função única de filtro, com invalidação imediata e preservação do foco e cursor. `painel_situacional.html:168-215` |
| D2 | Validação HTTP e da raiz, preservação do recorte e aviso de falha. `painel_situacional.html:180-217` |
| D3 | Consultas somente leitura e gravações explícitas de praça ordenadas. `painel_situacional.html:160-193`, `colaboradores/views.py:2735` |
| D4 | Total atualizado a cada montagem. `painel_situacional.html:245` |
| D5 | Enter interceptado pela porta comum. `painel_situacional.html:259` |
| D6 | Recorte aplicado e marcador de reabertura incorporados ao envelope existente. `_ps_linha.html:4`, `_drawer_diagnostico.html:4` | [nao verificado]
| D7 | Regularização com contexto de volta e destino padrão no dashboard. `colaboradores/views.py:3151`, `_form_regularizar.html:5` |

Catraca reduzida de 47 para 46 pendentes. `app/core/tests/test_selo_volta_ao_contexto.py:638`.

## Mutantes propostos para o RED-CERTO

| Decisão | Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| D1 | Postergar a invalidação para depois do debounce. | Smoke:398, Smoke:370 |
| D2 | Restaurar a aceitação indiscriminada da resposta e o tratamento silencioso de erros. | Smoke:422 |
| D3 | Restaurar a escrita incondicional de praça e retirar a distinção das consultas no navegador. | HTTP:50, Smoke:434 |
| D4 | Recolocar `__psTotalServidor` dentro da instalação única. | Smoke:461 |
| D5 | Retirar `event.preventDefault()` do submit do painel. | Smoke:473 |
| D6 | Retirar os filtros situacionais e o marcador do envelope do diagnóstico. | Smoke:482, HTTP:72 |
| D7 | Restaurar o redirect direto ao partial e retirar `contexto_volta` do formulário. | HTTP:72, HTTP:89 |

**Smoke** = `app/core/tests/test_smoke_clique_painel_situacional_busca.py`

**HTTP** = `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py`

Motivos de falha previstos por leitura do código. Morte efetiva dos mutantes [nao verificado].

## Diff

Entregue na cópia de trabalho, sobre a base `c3f771a85b6bcd1bbb949d4eb07acf38ff8ef3cc`.

```text
10 arquivos alterados
524 inserções
82 remoções
```

Incluí uma alteração adicional no executor de Chromium existente para o Enter nativo via CDP, conforme exigido pelo teste. `app/core/tests/smoke_feriado_chromium.js:149-155`.

## Conferência

- `python3 -m py_compile` dos quatro arquivos Python alterados: rc 0.
- Sintaxe JavaScript conferida pelo parser V8. Node indisponível.
- `git diff --check`: rc 0.
- Suite, REDs, mutantes e comportamento no navegador [nao verificado]. [nao verificado]

## 20/12 08:35 · sessao 2b7f74294839 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a leitura do registro nos selos e no mapa | onde: bin/tests/test_juiz_novo_tem_corte.sh:26, app/core/mapa/contrato.py:167

## 6. Compatibilidade dos leitores

**BLOQUEIA 1 — regressão no selo de host JUIZ-NOVO.**

A expressão regular do selo recolhe referências do arquivo inteiro. As duas referências acrescentadas ao passivo, `PeriodoAquisitivo.pode_agendar` e `_filtrar_universal`, passam a ser consideradas juízes novos, embora estejam fora de `JUIZES`. Nenhuma consta da linha de base nem possui a frase de nascimento exigida. A consequência é falha na régua, que executa os selos de host antes da suíte. `app/core/juizes.py:1704-1709`, `bin/tests/test_juiz_novo_tem_corte.sh:26-45`, `bin/regua.sh:138-145`.

O formato canônico de `JUIZES` permanece compatível com `_registro`. As cinco atribuições originais foram preservadas e as estruturas novas não introduzem usos AST do nome `JUIZES`. `app/core/juizes.py:190,750,1072,1219,1339,1523-1718`, `bin/mao_unica.py:84-142`.

Os demais leitores examinados preservam sua entrada:

- Gerador do mapa de juízes, API e contratos de família consultam o registro importado. `bin/gerar_mapa_juizes.py:40-66`, `app/api/views_mensageria.py:1462-1475`, `app/ponto/tests/test_contract_juiz_celula.py:66`.
- Os leitores AST da autoridade de turno continuam encontrando as declarações originais. `app/core/medida_turno_do_par.py:246-257`, `bin/esmeril_turno_censo.py:200-224`.

**FILA 1 — teste de compatibilidade sem execução demonstrada.** O teste novo pula quando `bin/mao_unica.py` está ausente. O placar monta `app/`, e a certificação P3a registra um skip. Existe caminho para executá-lo na árvore completa, mas nenhuma execução efetiva desse teste foi demonstrada. `app/core/tests/test_piramide_dos_juizes.py:80-87`, `bin/placar_code.sh:140`, `bin/suite.sh:893`, `x_4_placar_p3a.txt:1`.

## 7. Comportamento antigo e contadores

O modo padrão de `le_o_juiz` preserva a resolução anterior de imports, aliases, relativos e reexports. `classificar_pendente` e `cobertura` continuam chamando esse modo. `app/core/management/commands/gerar_diagrama.py:522-599,967-988,1092-1165`.

Os contadores derivados de `PENDENTES`, `SEM_JUIZ` e `PROIBIDOS` preservam suas fontes e fórmulas. A própria volta conjunta passou com 20.965 testes. `app/core/juizes.py:1511-1517`, `app/core/placar_registro.py:15-17`, `app/core/management/commands/gerar_diagrama.py:1153-1164`, `x_9_volta.txt:1`.

| Estrutura nova | Leitor |
|---|---|
| `CAMADAS_PIRAMIDE`, `NAO_CLASSIFICADAS_PIRAMIDE`, `COMPOSICOES_PIRAMIDE` | `conferir_arestas`, pelo selo 1 e controle do ADR. `app/core/tests/test_piramide_dos_juizes.py:49-57,89-95` |
| `PASSIVO_ARESTAS_PIRAMIDE` | Selo 1. `app/core/tests/test_piramide_dos_juizes.py:57` |
| `PASSIVO_CICLOS_PIRAMIDE` | Selo 2. `app/core/tests/test_piramide_dos_juizes.py:59-62` |
| `PASSIVO_RECALCULO_PIRAMIDE` | Selo 3. `app/core/tests/test_piramide_dos_juizes.py:64-68` |
| `PASSIVO_SEM_CHAMADOR_PIRAMIDE` | Selo 4. `app/core/tests/test_piramide_dos_juizes.py:70-78` |

A exceção à preservação dos contadores é justamente o leitor de host do achado 1. `bin/tests/test_juiz_novo_tem_corte.sh:26-45`.

## 9. Custo do censo

Conferi na cópia **797 fontes Python e 286 templates**, pelos mesmos critérios usados pelas funções de coleta. `app/core/management/commands/gerar_diagrama.py:43,435-449,800-812`.

| Operação da P3a | Custo por execução |
|---|---|
| Coleta da fonte | Uma leitura de cada arquivo, 1.083 leituras. `app/core/management/commands/gerar_diagrama.py:435-449,800-812` |
| Censo de autoridades | 797 análises AST e uma varredura de cada template. `app/core/management/commands/gerar_diagrama.py:754-797` |
| Selo de recálculo | Mais 797 análises AST e outra varredura dos templates. `app/core/management/commands/gerar_diagrama.py:909-932` |
| Selos de arestas, ciclos e leitores | Reutilizam o grafo obtido no `setUpClass`. `app/core/tests/test_piramide_dos_juizes.py:42-78` |

São **1.594 análises AST integrais** acrescentadas pela P3a, além dos reexports, controles pontuais e mutantes. Os reexports possuem cache por texto do `__init__.py`. `app/core/management/commands/gerar_diagrama.py:500-519`, `app/core/tests/test_piramide_dos_juizes.py:97-119`.

Em `gerar_diagrama`, o censo novo não é invocado. Permanecem as oito varreduras antigas de `chamadores` e a coleta da cobertura. A execução normal acrescenta a cobertura com leitores, totalizando dez passagens de leitura das fontes Python. Com `--check`, são nove. `app/core/management/commands/gerar_diagrama.py:45-55,119-130,209-215,1098-1107,1291-1323`.

Tempo incremental isolado da P3a [nao verificado]. O placar fornecido mede os testes antigos e novos conjuntamente. `x_4_placar_p3a.txt:1`. [nao verificado]

## 10. Classes de regressão

| Classe | Resultado nesta parte da verificação |
|---|---|
| Segundo juiz | Nenhuma autoridade nova inscrita. O selo de host produz dois falsos juízes, conforme achado 1. `app/core/juizes.py:1703-1710`, `bin/tests/test_juiz_novo_tem_corte.sh:26` |
| Segundo escritor | Nenhuma escrita de domínio acrescentada pelo diff. `x_1_diff.patch:1` |
| Relógio fora da borda | Nenhum relógio de domínio acrescentado pelo diff. `x_1_diff.patch:1` |
| Derivação paralela | Confirmada entre os dois leitores AST do registro. Achados 2 e 3 abaixo. `bin/mao_unica.py:84-142`, `app/core/mapa/contrato.py:167-194` |
| Selo sem mordida | Confirmado no mutante `desempacota`. Fila 2 abaixo. `x_5_placar_p3b.txt:8` |
| Campo com dois significados | A referência `arquivo::função` representa tanto autoridade inscrita quanto descrição do passivo. O mapa foi corrigido para a escrita atual, mas o selo de host ainda confunde os significados. `app/core/juizes.py:190-364,1703-1710` |

**FILA 2 — o mutante `desempacota` não é equivalente.**

Contraexemplo concreto:

```python
JUIZES = {**{}}
```

Com a guarda original, ocorre `ValueError`. Com `or None in no.keys` substituído por `or False`, a projeção percorre o dicionário vazio e termina sem erro. Os casos existentes com `**outras_familias` e `**outras_perguntas` continuam falhando por validações posteriores, razão pela qual o mutante sobrevive. `app/core/mapa/contrato.py:161-194`, `app/core/tests/test_selo_mapa_contrato.py:113-129`, `x_5_placar_p3b.txt:8`.

## 11. P3b — universo e consumidores

| Consumidor | O que recebe |
|---|---|
| `sem_contrato()` | Arquivos declarados, lista dos que têm inscrição incompleta e total do universo. `app/core/mapa/contrato.py:219-223` |
| Selo do mapa | Diferença nos dois sentidos entre arquivos sem contrato e passivo nominal. `app/core/tests/test_selo_mapa_contrato.py:44-61` |
| `bin/gerar_mapa.py` | Papéis dos arquivos, inscrições e contagens do mapa publicado. `bin/gerar_mapa.py:28-42,87-88` |
| Placar | Numerador e denominador de `mapa_sem_contrato`, fora do TOTAL do Code. `bin/placar_code.sh:267-272` |

Conferi as 103 referências declaradas, correspondentes a 90 autoridades distintas, e a existência dos 75 arquivos atuais.

| Universo | Antes da P3b | Depois |
|---|---:|---:|
| Arquivos de juiz | 43 | 42 |
| Arquivos de porta | 39 | 39 |
| União | 76 | 75 |

A diferença é exclusivamente `holerite/views.py`. `app/core/juizes.py:190-364,750-765,1072,1219-1235,1339-1342,1707`, `app/core/portas.py:99`, `app/core/mapa/contrato.py:203-216`.

### BLOQUEIA 2 — hipótese de sobrescrita confirmada

Contraexemplo usando formas canônicas e arquivos existentes:

```python
JUIZES = {'f': {'q': 'core/feriados.py::eh_feriado'}}
JUIZES['f'] = {'q': 'core/respostas.py::destino_volta'}
```

`mao_unica._registro` conserva exclusivamente a segunda família. O leitor do mapa produz ambas as referências, conservando uma autoridade que já foi substituída. O mesmo defeito ocorre com uma pergunta repetida dentro do dicionário literal. `bin/mao_unica.py:80,130,137`, `app/core/mapa/contrato.py:190-191`.

**Hoje não existe essa sobrescrita.** As famílias e perguntas das cinco declarações atuais são distintas. Trata-se de escrita futura admitida pelo leitor canônico, com resultado incorreto demonstrável no caminho do mapa. `app/core/juizes.py:190-364,750-765,1072,1219-1235,1339-1342`.

### BLOQUEIA 3 — forma desconhecida pode alterar o universo silenciosamente

```python
JUIZES = {'f': {'q': 'core/feriados.py::eh_feriado'}}
globals()['JUIZES'] = {'f': {'q': 'core/respostas.py::destino_volta'}}
```

O leitor novo conserva a primeira referência e não levanta erro, pois sua guarda final procura apenas nós `ast.Name` chamados `JUIZES`. Já `_registro` recusa `globals`. Isso contraria a obrigação D2 do brief P3b. `app/core/mapa/contrato.py:173-194`, `bin/mao_unica.py:57-58,95-96`, `x_8_brief_p3b.md` [linha não verificada].

Nenhuma das formas legítimas atualmente utilizadas é recusada pelo leitor novo. As duas falhas acima demonstram que a gramática e a semântica do registro foram derivadas novamente com diferenças. `app/core/mapa/contrato.py:161-194`, `bin/mao_unica.py:60-142`.

**FILA 3 — diagnóstico perdido no placar.** Quando `universo()` levanta o `ValueError` previsto, o subprocesso do placar descarta stderr e pode imprimir `mapa_sem_contrato=` com numerador e denominador vazios. `bin/placar_code.sh:271-272`.

## 12. `holerite/views.py`

A retirada do universo está correta. O arquivo aparece nos pendentes de smoke de portas e no novo passivo HL31. Sua referência a `_filtrar_universal` não é uma inscrição em `JUIZES`, e o arquivo não consta de `PORTAS`. `app/core/juizes.py:1135-1142,1707-1709`, `app/core/portas.py:99`.

A metade que lê as portas permanece igual. `app/core/mapa/contrato.py:211-216`, `x_1_diff.patch` [linha não verificada].

A divergência de negócio HL31 continua sendo o passivo autorizado da P4. O CSV usa igualdade individual de estado, enquanto o filtro universal consulta `BADGE_ESTADOS`. `app/holerite/views.py:397-413,1079`.

**Veredito:** a volta conjunta certifica zero vermelhos na suíte informada. O bloqueio do selo de host e as duas divergências de projeção permanecem demonstráveis pela leitura do código. `x_9_volta.txt:1`, `bin/tests/test_juiz_novo_tem_corte.sh:26-45`, `app/core/mapa/contrato.py:167-194`. 

Nenhum arquivo foi criado, editado ou apagado. A execução efetiva dos selos de host nesta árvore e as medições de produção permanecem [nao verificado].

## 20/12 08:34 · sessao d57efe16895b · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a cobertura das arestas e o tratamento das incertezas | onde: app/core/management/commands/gerar_diagrama.py:777-797

## 2. As 26 arestas são todas as leituras diretas?

**BLOQUEIA 1 — A hipótese foi confirmada.** Encontrei quatro arestas diretas adicionais entre autoridades inscritas, ausentes das composições declaradas. `app/core/juizes.py:1647-1699`

| Autoridade leitora | Autoridade consultada | Sítio omitido |
|---|---|---|
| `minutos_previstos_do_dia` | `EscalaColaborador.eh_dia_trabalho` | `app/escala/utils.py:2427` |
| `minutos_previstos_do_dia` | `EscalaColaborador.marcos_do_dia` | `app/escala/utils.py:2430` |
| `classificar_falta` | `EscalaColaborador.marcos_do_dia` | `app/escala/servico_jornada.py:439` |
| `veto_de_lancamento` | `EscalaColaborador.eh_dia_trabalho` | `app/ponto/precedencia.py:623` |

A identidade das instâncias é demonstrável pelo código. `_esc_vigente_do_dia` e `escala_vigente` delegam a `vinculo_do_dia`, cuja resposta é `EscalaColaborador` ou `None`. `app/escala/utils.py:2354`, `app/escala/servico_jornada.py:42-63`, `app/escala/alimentacao.py:240-241`

São quatro composições 2→1 omitidas. A guarda exige sua declaração quando reconhece a aresta, mas perde essas chamadas. O mínimo demonstrado é de **30 arestas**, considerando as 26 certificadas pelo controle de x_4. `app/core/juizes.py:1523-1555`, `app/core/management/commands/gerar_diagrama.py:850-855`, `x_4_placar_p3a.txt:1`

### Limites do resolvedor

| Forma de leitura | Comportamento |
|---|---|
| Apelido de import | Resolve `from ... import b as juiz` e módulo importado com apelido. `app/core/tests/test_piramide_dos_juizes.py:282-285` |
| Import local | Resolve dentro da função e respeita o isolamento entre funções. `app/core/tests/test_piramide_dos_juizes.py:283-289` |
| Apelido por atribuição | Perde `apelido = juiz` no módulo, seguido de chamada a `apelido` dentro da autoridade. A atribuição não propaga a identidade do valor. Cala-se. `app/core/management/commands/gerar_diagrama.py:628-661` |
| Método por instância | Resolve `self.metodo`, mas não infere o tipo retornado por carregadores. Registra atributos incertos. `app/core/management/commands/gerar_diagrama.py:704-709,794-796` |
| Propriedade | Reconhece `PeriodoAquisitivo.dias_saldo.fget(pa)`, como no produtor real. Uma propriedade de instância sem tipo inferido permanece incerta. `app/ferias/models.py:98`, `app/core/management/commands/gerar_diagrama.py:725-738` |
| Constante | Reconhece leituras diretas de `VIVOS` e `ABERTAS`. Uma constante registrada que consulte outra autoridade em sua inicialização fica sem autoridade de origem no grafo. `app/chamados/services/silencio_ausencia.py:55-79`, `app/core/management/commands/gerar_diagrama.py:621,722,792-793` |
| Reexportação | Reconhece um nível de `__init__.py` com o nome original. Reexportação renomeada ou encadeada pode desaparecer silenciosamente. `app/core/management/commands/gerar_diagrama.py:503-519,725-738` |
| Template | Registra coincidências de nomes como incertas. `app/core/management/commands/gerar_diagrama.py:757-763` |

**O problema decisivo** é que os selos 1 e 2 recebem somente o grafo resolvido. As referências incertas não entram em nenhum deles. `app/core/tests/test_piramide_dos_juizes.py:49-62`

**FILA 1 — Dependências mediadas por auxiliares.** Há exemplos reais:

- `minutos_previstos_do_dia` → `_esc_vigente_do_dia` → `vinculo_do_dia`. `app/escala/utils.py:2421,2354`
- `fatos_do_dia` → `fatos_do_periodo` → `folga_lancada_do_dia`. `app/ponto/precedencia.py:288,424`
- `respostas_sem_veredito` → `sem_veredito_entre`, cujo corpo importa os juízes da resposta e da tranca. `app/chamados/models.py:2099-2110`

O grafo se cala sobre essas composições. D4 delimita a entrega às dependências diretas dos corpos inscritos. A extensão às dependências mediadas fica em fila. `app/core/management/commands/gerar_diagrama.py:790-793`

## 3. Falsos verdes e falsos vermelhos

Os contraexemplos abaixo são deduções do código, sem execução de mutantes nesta leitura.

### Selo 1 — Arestas

- **Errado que passa verde.** As quatro arestas reais omitidas do BLOQUEIA 1. Também seria possível esconder uma leitura proibida 1→2 por meio de um apelido atribuído no módulo. `app/core/management/commands/gerar_diagrama.py:628-661,850-855`
- **Certo que fica vermelho.** Em um pacote com `def b()` próprio e um auxiliar que contém `from .juiz import b`, uma autoridade que faça `from pacote import b` pode ser atribuída indevidamente a `juiz.py::b`. `_reexporta` procura imports em toda a AST do pacote, inclusive dentro de funções. `app/core/management/commands/gerar_diagrama.py:503-519`

### Selo 2 — Ciclos

- **Errado que passa verde.** No par real de produtores K9 e `classificar_export`, uma chamada de K9 por um apelido atribuído no módulo, combinada com uma chamada direta de `classificar_export` a K9, esconderia metade do ciclo. `app/folha/export.py:709,879`, `app/core/management/commands/gerar_diagrama.py:628-661,858-871`
- **Certo que fica vermelho.** O falso reconhecimento de reexportação do selo 1, combinado com uma aresta real de volta, produz um ciclo fictício. O percurso de ciclos trabalha sobre as arestas recebidas. `app/core/management/commands/gerar_diagrama.py:503-519,858-871`

Ciclo efetivamente existente na produção atual [nao verificado].

### Selo 3 — Recálculo

**FILA 2 — Reconhecimento sintático restrito.**

- FE05. Um segundo sítio com `{% if p.status == 'adquirido' and p.dias_saldo >= 1 %}` escapa do reconhecimento. A equivalência decorre dos campos inteiros do saldo. `app/ferias/models.py:127-129,219-220`, `app/core/management/commands/gerar_diagrama.py:878-883`
- HL31. Um segundo sítio que atribua `estado = x['estado']` e compare `chip in ('todos', estado)` escapa da inspeção. Preserva o defeito do CSV real, que exclui `lido` do filtro `sem_ciencia`. `app/holerite/views.py:1079`, `app/holerite/matriz.py:379-380`, `app/core/management/commands/gerar_diagrama.py:886-906`
- Código correto que fica vermelho. Um exemplo de FE05 dentro de `{% comment %}` continua reconhecido pela expressão regular. Uma comparação `chip == objeto.estado` de outro domínio também pode ser acusada como HL31. `app/core/management/commands/gerar_diagrama.py:886-932`

A detecção cobre os dois padrões solicitados por D7. A cobertura de equivalências semânticas e dos demais recálculos do ADR permanece incompleta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:47-64`

### Selo 4 — Respondedores sem chamador

**BLOQUEIA 2 — O contrato de desconhecimento de D8 não está integralmente cumprido.**

- **Errado que passa verde.** Um leitor contendo apenas `responde` como expressão inútil conta como leitura, mesmo sem chamada ou entrega de callback. `app/core/management/commands/gerar_diagrama.py:676-679,790-791`
- Um atributo homônimo também pode encobrir um órfão. Existe exemplo real dessa ambiguidade em `DeviceColaborador.clean`, cujo `super().clean()` pode gerar incerteza para o juiz `AgendamentoFerias.clean`. `app/colaboradores/models.py:854,926-927`, `app/ferias/models.py:357`, `app/core/management/commands/gerar_diagrama.py:794-796`
- **Certo que fica vermelho.** Uma reexportação `from .juiz import responde as r`, seguida de `from pacote import r` e `r()`, perde a identidade da autoridade e pode produzir falso órfão. `app/core/management/commands/gerar_diagrama.py:503-519,786-797`
- Mais grave, `getattr(obj, nome)()` com objeto sem origem resolvida e nome dinâmico desaparece do censo. D8 exige desconhecimento explícito nesses casos. `app/core/management/commands/gerar_diagrama.py:682-691`

Mesmo as incertezas detectadas são descartadas quando existe alguma leitura resolvida. O teste do selo 4 apenas confirma que as demais possuem motivo e ficaram fora de `sem`. `app/core/management/commands/gerar_diagrama.py:935-947`, `app/core/tests/test_piramide_dos_juizes.py:70-78`

## 4. Catracas e passivo vivo

**A catraca funciona nos dois sentidos e por multiplicidade.** `Counter(atuais) - Counter(passivo)` detecta ocorrência nova e a diferença inversa acusa exceção morta. `app/core/management/commands/gerar_diagrama.py:950-957`

- FE05 tem ensaio de repetição da mesma impressão no mesmo template.
- HL31 tem ensaio de repetição em outra função do mesmo arquivo.
- Duas impressões idênticas no mesmo escopo também produzem uma ocorrência excedente pelo `Counter`. `app/core/tests/test_piramide_dos_juizes.py:194-207`

**Limite da identidade do sítio.** A coordenada da linha é descartada na comparação. Remover a impressão original e plantar outra idêntica no mesmo arquivo e escopo conserva a identidade aceita. `app/core/tests/test_piramide_dos_juizes.py:64-68`

**FILA 3 — Encolhimento das não classificadas.** Retirar K9 de `CAMADAS_PIRAMIDE` e colocá-la nas não classificadas, com motivo textual, satisfaz a validação existente. Não há conferência de crescimento dessa lista. `app/core/juizes.py:1611,1638-1643`, `app/core/management/commands/gerar_diagrama.py:825-841`

O passivo nominal contém três itens efetivamente sustentados pelo código.

| Item | Evidência |
|---|---|
| FE05 | Predicado repetido. `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234` |
| HL31 | CSV diverge do universo de estados do filtro universal. `app/holerite/views.py:397-409,1079`, `app/holerite/matriz.py:379-380` |
| Respondedor avulso do status | Inscrito e sem chamada estática de produção encontrada. `app/core/juizes.py:207,1712-1715`, `app/ponto/status_dia.py:201-219` |

**O passivo está incompleto como inventário da arquitetura**, dadas as quatro composições omitidas do BLOQUEIA 1. Outros recálculos vivos e ciclos efetivos [nao verificado].

## 5. `status_do_dia_lavrado` e L-111

**FILA 4 — Retirada do avulso e atualização do registro.**

A busca nominal confirma zero chamadas estáticas de produção encontradas para o avulso. O corpo efetivamente usado é `status_dos_dias_lavrados`, ao qual o avulso delega integralmente. `app/ponto/status_dia.py:201-225`

Leitores reais do lote:

- `app/api/views.py:1457`
- `app/core/services/painel_op.py:308`
- `app/colaboradores/services/calendario.py:212,722`
- `app/relatorios/furos.py:146`
- `app/ponto/services/espelho.py:180`

Quem sustenta o avulso:

- Registro e passivo da P3. `app/core/juizes.py:207,1712-1715`
- Teste de paridade avulso/lote. `app/core/tests/test_e4_7iii_lote_d4.py:137-143`
- Testes de status e consumidores. `app/ponto/tests/test_e3_status_lavrado.py:200`, `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:205`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:149-157`

A L-111 determina a retirada no ato, com os testes correspondentes e a baixa do pendente. Contudo, D10 do brief da P3a determina expressamente registrar as violações adicionais encontradas e deixar sua cura para outra fatia. Nesta entrega, o passivo nominal atende à determinação específica do brief. A próxima cura deve conservar a autoridade viva do lote e atualizar a inscrição. `app/docs/LEIS.md:139`, `x_3_brief_p3a.md`, D10, `app/core/medida_leitor_do_dia.py:297-301`

Chamadores exclusivamente dinâmicos [nao verificado].

## 8. RED e mutantes

### P3a — x_4

Os dez mutantes apresentam falhas de asserção, sem erros de carga registrados no placar.

| Mutante | Asserção correspondente ao defeito |
|---|---|
| M1 | Proibição de 1→2 mesmo declarada. `app/core/tests/test_piramide_dos_juizes.py:136` |
| M2 | Ciclo entre duas autoridades. `app/core/tests/test_piramide_dos_juizes.py:151` |
| M3fe05 | Reconhecimento da impressão FE05. `app/core/tests/test_piramide_dos_juizes.py:162-165` |
| M3hl31 | Reconhecimento da impressão HL31. `app/core/tests/test_piramide_dos_juizes.py:187-190` |
| M3nova | Ocorrência excedente. `app/core/tests/test_piramide_dos_juizes.py:205` |
| M3morta | Exceção morta. `app/core/tests/test_piramide_dos_juizes.py:207` |
| M4 | Autoridade recém-órfã. `app/core/tests/test_piramide_dos_juizes.py:218,231` |
| M5omissa | Aresta sem declaração. `app/core/tests/test_piramide_dos_juizes.py:254-255` |
| M5decorativa | Declaração sem aresta. `app/core/tests/test_piramide_dos_juizes.py:258-259` |
| M5orfa | Chave inválida. `app/core/tests/test_piramide_dos_juizes.py:275` |

Os nomes dos testes que falharam em x_4 são coerentes com essas asserções. `x_4_placar_p3a.txt:3-12` [nao verificado]

**FILA 5 — Limite da certificação RED.** O RED contra a base teve 25 erros, incluindo erro de `setUpClass`. Esse resultado sozinho não demonstra a rejeição semântica dos defeitos. Os mutantes individuais fornecem evidência superior, mas as alterações exatas e os tracebacks não constam do anexo. Motivo exato de cada falha [nao verificado]. `x_4_placar_p3a.txt:2-12`

### P3b — x_5

Os mutantes `raiz`, `familia`, `guarda` e `valor` morreram com falhas coerentes com as verificações de universo e de formas desconhecidas. `x_5_placar_p3b.txt:4-7`, `app/core/tests/test_selo_mapa_contrato.py:78-127`

**FILA 6 — O mutante `desempacota` sobrevive e não é equivalente.**

Contraexemplo concreto de entrada:

```python
JUIZES = {**{}, 'familia': {'pergunta': 'juiz.py::funcao'}}
```

O leitor original levanta `ValueError` pela presença de uma chave AST `None`. O mutante percorre o dicionário vazio e a família literal, aceitando a declaração. As expansões com nomes dinâmicos testadas atualmente falham por outra validação, inclusive no mutante. `app/core/mapa/contrato.py:161-189`, `app/core/tests/test_selo_mapa_contrato.py:119-120`

Portanto, há uma lacuna no ensaio R4. A guarda atual rejeita corretamente esse contraexemplo. `app/core/mapa/contrato.py:161-163`

## Limites da verificação

A volta fornecida registra 20.965 testes verdes e Ruff verde. Os dois bloqueios identificados são defeitos demonstráveis da cobertura da guarda. `x_9_volta.txt:1`, `app/core/management/commands/gerar_diagrama.py:777-797`

Ficaram [nao verificado] o total exaustivo de arestas adicionais, o total de recálculos fora dos padrões FE05/HL31, os ciclos mediados por auxiliares e os tracebacks completos das certificações.

A verificação foi por leitura estática. Uma janela de `app/core/management/commands/gerar_diagrama.py:815-957` excedeu a dieta solicitada.

## 20/12 08:33 · sessao e9cdd760d58e · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 5 | fila 0 | proximo: corrigir as classificacoes e conferir suas composicoes | onde: app/core/juizes.py:1525

## 1. Cobertura da leitura

- Primeira pergunta: nº 1, `o dia e de trabalho para o vinculo?` — `app/core/juizes.py:1525`.
- Última pergunta: nº 51, `o chamado e duplicado (mesmo fato)?` — `app/core/juizes.py:1578`.
- **51 classificadas e 2 não classificadas examinadas.** `app/core/juizes.py:1525-1578,1638-1643`.

O critério considera o julgamento efetivamente executado, inclusive por funções auxiliares, conforme a unidade de pergunta e a matriz do `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24-38`.

## Divergências

### 1. BLOQUEIA — nº 1, dia de trabalho do vínculo

**Declarada 1. Devida 2.** `app/core/juizes.py:1525`.

Na ausência de célula, `eh_dia_trabalho` delega ao cálculo que combina o julgamento do ciclo do template com o julgamento do feriado. `app/escala/models.py:1243,1516-1521,1548-1553`.

Contraexemplo: uma segunda-feira prevista pelo ciclo semanal passa a folga quando o juiz do feriado confirma que o feriado alcança aquele vínculo. São duas respostas distintas combinadas. `app/escala/models.py:967-970,1516-1521`.

### 2. BLOQUEIA — nº 11, turno ao qual pertence a batida

**Declarada 1. Devida 2.** `app/core/juizes.py:1536`.

O corpo efetivo combina o vínculo do dia com os papéis fornecidos por `periodos_do_dia`, autoridade declarada na camada 2. `app/ponto/turnos.py:1645,1905,1926,1958`, `app/core/juizes.py:1220,1627`.

Contraexemplo: uma saída gravada como entrada pode receber papel `S` pela ata. Esse papel integra o pareamento junto com os marcos do vínculo escolhido. A camada 1 estaria lendo uma autoridade da camada 2. `app/ponto/turnos.py:873-895,1645-1660,1958-1960`.

### 3. BLOQUEIA — nº 15, dia aberto descontada a sobra

**Declarada 1. Devida 2.** `app/core/juizes.py:1540`.

Combina o resultado dos períodos apurados com o julgamento das sobras da grade, inclusive quando esta precisa ser calculada ao vivo. `app/ponto/services/fechamento.py:994,1273-1278`, `app/escala/services/leitor_celula.py:314-327`.

Contraexemplo: período aberto com entrada às 08h é excluído quando a sobra vinculada possui esse instante. Sem a sobra, permanece aberto. `app/ponto/juiz_dia_aberto.py:12-23`.

### 4. BLOQUEIA — nº 16, marco previsto ocupado pela batida

**Declarada 1. Devida 2.** `app/core/juizes.py:1541`.

`_match_marcos` combina o papel julgado do turno, os intervalos reconhecidos e o veredito de adequação do cadastro. `app/escala/utils.py:450-468,628-651`.

Contraexemplo: previsto das 08h às 17h, realizado das 14h às 23h. As duas pontas distantes fazem o juiz do cadastro vetar o alinhamento por papel, alterando o caminho de julgamento do marco. `app/ponto/motor_calculo_v2.py:2186-2202`, `app/escala/utils.py:641-645`.

### 5. BLOQUEIA — nº 18, intervalo entre batidas

**Declarada 1. Devida 2, decorrente da classificação correta da nº 11.** `app/core/juizes.py:1543`.

Recebe o turno já julgado e combina seus pares marcados com o piso de duração. Existe caminho efetivo de `turnos_do_colab` até `intervalos_do_turno`. `app/ponto/turnos.py:527-529,739-742,763-778`.

Contraexemplo: uma pausa marcada de dez minutos é recusada pelo piso, enquanto uma marcada de vinte minutos é aceita. O julgamento utiliza a resposta composta da nº 11, proibida para uma autoridade da camada 1. `app/ponto/turnos.py:482,527-529`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:29-33`.

## Demais classificações conferidas

Não encontrei divergência nas outras 46 declarações examinadas, pelos seguintes corpos.

| Perguntas | Evidência |
|---|---|
| 2–10 | `app/escala/utils.py:2391-2481`, `app/ponto/precedencia.py:244-289,333-501`, `app/core/feriados.py:70-105`, `app/ponto/turnos.py:2599-2610,2626-2647,757-778`, `app/escala/servico_jornada.py:280-494`, `app/ponto/status_dia.py:201-369` |
| 12–14 | `app/ponto/turnos.py:2538-2584,2485-2509,2240-2351` |
| 17 | `app/escala/models.py:1245-1280` |
| 19–26 | `app/ponto/motor_calculo_v2.py:2204-2263`, `app/escala/servico_jornada.py:104-156`, `app/escala/utils.py:300-312`, `app/ponto/turnos.py:2001-2050,2061-2202,3518-3528,3561-3569` |
| 27–33 | `app/ponto/catalogo/ausencias.py:293-295`, `app/ponto/turnos.py:2867-2920,2704-2763`, `app/ponto/precedencia.py:514-630`, `app/ponto/services/ausencia.py:1071-1105` |
| 34–43 | `app/ferias/services.py:49-70`, `app/ponto/turnos.py:2839-2864`, `app/colaboradores/services/desligamento.py:27-54`, `app/ferias/models.py:65-106,219-239,357-385`, `app/ferias/situacao.py:56`, `app/ponto/catalogo/ausencias.py:184-195`, `app/ponto/services/alertas_ausencia.py:36-58` |
| 44–51 | `app/chamados/catalogo/motor.py:24,125-163`, `app/chamados/catalogo/premissa.py:116-151`, `app/chamados/utils.py:32-73`, `app/chamados/catalogo/modulos.py:219-225`, `app/chamados/juizes.py:936-980,1595-1691`, `app/chamados/models.py:2137-2146,929-1081` |

## Não classificadas

- **Portas — motivo verdadeiro.** `censo` agrega código, testes de smoke, logs e permissões para produzir um relatório de uso. Tem papel de consumidor, camada 3. A exceção nominal é coerente com a classificação restrita às camadas 1 e 2. `app/core/portas_da_tela.py:101-190`, `app/core/juizes.py:1639-1640`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-10`.
- **Batida — motivo verdadeiro.** `MotorBase.calcular_periodo` levanta `NotImplementedError`. Existem implementações concretas e despacho por `self.calcular_periodo`. `app/ponto/motor_calculo_v2.py:2742,3020-3021,3044,3189,3500`, `app/core/juizes.py:1641-1642`.

Impacto em produção dos cinco achados: [nao verificado].

## 20/12 08:32 · sessao a0e859389fbf · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir a camada de turnos_do_colab e conferir suas composicoes | onde: app/core/juizes.py:1614

## 1. Classificação das perguntas 52 a 101

**Leitura concluída: 50 de 50 perguntas.**

- Primeira (52): «o prazo (SLA) do chamado estourou?» — `app/core/juizes.py:1579`.
- Última (101): «qual a razao desta ocorrencia que sobrou na grade?» — `app/core/juizes.py:1634`.

### BLOQUEIA — Pergunta 84

**«quais sao os turnos do colaborador (pares de batida)?»** — declarada na camada 1, deveria estar na camada 2. `app/core/juizes.py:752,1614`.

O caminho efetivo de `turnos_do_colab` demonstra a composição:

- Carrega e julga o histórico. `app/ponto/turnos.py:1876,3224`.
- Consulta o papel atribuído pela ata e o vínculo vigente. `app/ponto/turnos.py:1905,1926`.
- A consulta da ata chama `periodos_do_dia`, autoridade declarada na camada 2. `app/ponto/turnos.py:1645`, `app/core/juizes.py:1627`.
- O pareador utiliza essa resposta para decidir o papel da batida. `app/ponto/turnos.py:1958,1389`.

**Contraexemplo concreto:** o teste existente fornece duas batidas gravadas como `S`, às 22h e às 6h do dia seguinte. A ata atribui os papéis `E` e `S`, e o teste exige um turno fechado de 480 minutos. O resultado depende do julgamento de outra autoridade. `app/ponto/tests/test_premarcacao_sem_marcos.py:414-438`.

A declaração atual permite uma dependência 1→2 proibida pela matriz. O censo registra arestas pelo respondedor que contém a leitura direta, deixando essa dependência mediada pelos auxiliares fora da guarda. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30-39`, `app/core/management/commands/gerar_diagrama.py:697,792-793,854`.

A correção também precisa considerar a pergunta irmã, inscrita na mesma autoridade e na camada 1. `app/core/juizes.py:1536`.

### Demais perguntas conferidas

Não identifiquei outra discordância comprovada de camada neste recorte. Segue a conferência por autoridade, com as classificações declaradas em `app/core/juizes.py:1579-1634`.

| Nº | Camada | Corpo conferido |
|---|---:|---|
| 52 | 1 | `app/chamados/catalogo/motor.py:54` |
| 53 | 1 | `app/escala/services/regeneracao.py:141` |
| 54 | 2 | `app/chamados/services/silencio_ausencia.py:52` |
| 55 | 2 | `app/chamados/services/disputa_emissao.py:845` |
| 56 | 2 | `app/chamados/services/pergunta_no_app.py:164` |
| 57 | 2 | `app/chamados/juizes.py:2651` |
| 58 | 2 | `app/chamados/juizes.py:1707` |
| 59 | 2 | `app/ponto/services/furos_vetados.py:30` |
| 60 | 2 | `app/chamados/juizes.py:1913` |
| 61 | 1 | `app/chamados/juizes.py:502` |
| 62 | 2 | `app/chamados/services/tarefa_do_dia.py:207,1264` |
| 63 | 2 | `app/chamados/juizes.py:1092,1126` |
| 64 | 1 | `app/chamados/juizes.py:1745` |
| 65 | 1 | `app/chamados/services/fabrica_da_celula.py:333` |
| 66 | 2 | `app/chamados/models.py:2082,2102` |
| 67 | 2 | `app/ponto/supra_juiz.py:648,777` |
| 68 | 2 | `app/ponto/precedencia.py:274,330` |
| 69 | 1 | `app/ponto/motor_calculo_v2.py:3925` |
| 70 | 1 | `app/ponto/janelas.py:72` |
| 71 | 2 | `app/ponto/janelas.py:87` |
| 72 | 1 | `app/chamados/catalogo/motor.py:84` |
| 73 | 1 | `app/ponto/catalogo/justificativas.py:39` |
| 74, 75, 88 | 2 | `app/folha/export.py:879` |
| 76 | 2 | `app/folha/export.py:1201` |
| 77 | 1 | `app/ponto/services/fechamento.py:1844` |
| 78 | 1 | `app/ponto/janelas.py:78` |
| 79 | 1 | `app/folha/export.py:668` |
| 80 | 1 | `app/ponto/services/fechamento.py:1835` |
| 81, 89 | 1 | `app/ponto/janelas.py:72` |
| 82 | 2 | `app/folha/export.py:709` |
| 83 | 2 | `app/ponto/turnos.py:2327` |
| 85 | 2 | `app/escala/servico_jornada.py:280` |
| 86 | 2 | `app/ponto/turnos.py:757` |
| 87 | 1 | `app/folha/export.py:419` |
| 90 | 2 | `app/chamados/juizes.py:936,1595` |
| 91 | 1 | `app/ponto/catalogo/ausencias.py:293` |
| 92 | 2 | `app/ferias/models.py:65` |
| 93 | 2 | `app/colaboradores/services/calendario.py:96` |
| 94 | 1 | `app/core/respostas.py:51,80` |
| 95 | 2 | `app/ponto/juiz_batida.py:225` |
| 96 | 1 | `app/ponto/services/geofence.py:95` |
| 97 | 1 | `app/ponto/registro_batida.py:110` |
| 98 | 1 | `app/ponto/services/geofence.py:126` |
| 99 | 1 | `app/escala/alimentacao.py:240` |
| 100 | 1 | `app/escala/alimentacao.py:213` |
| 101 | 2 | `app/escala/orfa_classe.py:78` |

**Limites:** impacto em produção e execução individual do contraexemplo [nao verificado].

A janela de leitura `app/core/respostas.py:1-150` excedeu o limite solicitado pela dieta.

## 20/12 08:28 · sessao 34a15a4d69ea · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED, mutantes e suite, e opus conferir o achado D2 | onde: app/chamados/models.py:2624

## Entrega — or8

**D1.** O agregador preserva, antes da substituição do contexto, a união dos PKs anteriormente denunciados, das entradas pendentes e de `entrada_sem_saida.entrada_id`. A lista histórica é deduplicada e ordenada, inclusive quando a emissão altera somente `entrada_sem_saida`. `app/chamados/services/disputa_emissao.py:595-631`.

**D2.** A retratação consome a união da evidência histórica com a corrente. `app/chamados/reconciliador.py:1872-1879`.

### Censo dos escritores

| Escritor | Comportamento |
|---|---|
| `perguntar_entradas_pendentes` | Conserva a chave pelo desempacotamento do dicionário do motivo. `app/chamados/services/disputa_emissao.py:298-308` |
| `gerar_perguntas_disputa` | Substitui o contexto numa cópia transitória da disputa. `app/chamados/services/disputa_emissao.py:326-329` |
| `aparar_motivo_respondido` | Remove a chave inteira do motivo solicitado. O chamador localizado usa `foto_ausente`. `app/chamados/models.py:2435-2438`, `app/api/foto_recebida.py:127` |
| `remover_motivo` | Conserva o contexto na retratação individual. Na remoção coletiva, relê o contexto sob trava e acrescenta a revalidação. `app/chamados/models.py:2521-2543`, `:2564-2567` |
| `anotar_contexto` | Conserva as demais chaves da instância carregada. `app/chamados/models.py:2602-2607` |
| `renovar_contexto` | Conserva as demais chaves da instância carregada. `app/chamados/models.py:2620-2625` |

**Achado D2.** As duas portas genéricas de anotação salvam o JSON inteiro da instância. Uma leitura anterior à agregação pode sobrescrever a evidência recém-preservada. Há um caminho concreto de leitura e escrita no alerta diário. A correção desses escritores está fora de `ARQUIVOS`, conforme o brief. Ocorrência concorrente em produção [nao verificado]. `app/ponto/management/commands/alertar_disputas_pendentes.py:34-48`, `app/chamados/models.py:2602-2607`, `:2620-2625`.

O texto continua consumindo `data`, o repasse consome `entradas_pendentes` e `reconciliar_grade` consome as datas apresentadas. `app/chamados/catalogo/query.py:59-65`, `app/chamados/services/disputa_emissao.py:282-295`, `app/ponto/management/commands/reconciliar_grade.py:375-379`.

**D3.** O PK fechado continua sendo confrontado com `pks_entradas_abertas` e com o dia do turno. Qualquer entrada aberta daquele dia impede a retratação. `app/chamados/reconciliador.py:1884-1893`.

**D4.** A descoberta foi extraída para uma função compartilhada. O primeiro atomic termina após a descoberta. Havendo candidata, o segundo atomic adquire Empresa, depois Colaborador, repete a descoberta e executa a retratação pela cerca existente. `app/chamados/reconciliador.py:1848-1936`, `:1960-1995`.

**D5.** A empresa é consultada antes da aquisição das travas e conferida contra o colaborador relido sob ambas. Divergência gera log e retorno. `app/chamados/reconciliador.py:1981-1989`.

### D6 — custo por leitura

| Caminho | Delta de SELECTs |
|---|---:|
| Sem evidência, sem candidata | 0 |
| Com evidência, sem candidata | 0 para a mesma ramificação da descoberta |
| Com candidata, empresa mudou | +4 |
| Com candidata, descoberta repetida integralmente | +6 + duas cargas históricas |

Os quatro SELECTs adicionais correspondem à consulta de `empresa_id`, trava da Empresa, trava do Colaborador e releitura do dono. A descoberta repetida acrescenta a consulta das perguntas, a consulta das batidas por PK e as duas cargas históricas. `app/chamados/reconciliador.py:1861-1893`, `:1981-1992`, `app/folha/export.py:612-614`, `app/chamados/services/trava_do_colaborador.py:135-140`.

Com históricos não vazios, a estimativa é de **12 a 14 SELECTs adicionais de carga**, conforme a necessidade de vínculos geradores faltantes, mais um par BEGIN/COMMIT. A execução SQL efetiva está [nao verificado]. `app/ponto/turnos.py:3158-3214`, `app/escala/alimentacao.py:54-72`, `:146-159`.

A evidência histórica de D1 pode fazer uma descoberta alcançar consultas anteriormente evitadas por perda de evidência. `app/chamados/reconciliador.py:1874-1888`.

O comentário do selo registra a conta. Os valores de `TETOS` e `ON_COMMIT_DA_BATIDA` permanecem os da base. `app/ponto/tests/test_selo_chokepoint_escrita.py:73`, `:309-320`. A batida continua registrando um callback de retratação. `app/chamados/reconciliador.py:2001`.

### D7 — RED esperado

Todos no arquivo `app/ponto/tests/test_orfao_com_par_nao_pergunta.py`.

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_emissao_atrasada_agrega_so_b_e_retratacao_conserva_evidencia_de_a` — linha 751 | A perde sua testemunha depois das agregações de B e fica sem o carimbo de retratação. |
| `test_troca_so_entrada_sem_saida_conserva_evidencia_de_a` — linha 790 | A troca exclusiva de `entrada_sem_saida` elimina o PK de A. |
| `test_empresa_so_trava_com_candidata_e_espera_entrega` — linha 559 | A retratação atravessa a entrega sem esperar a trava da Empresa. Inclui o controle negativo de ausência de SELECT de trava quando a entrada permanece aberta. |
| `test_segundo_ato_rele_a_saida_retratada_enquanto_espera_empresa` — linha 608 | A candidata antiga perde sua premissa de retratação enquanto aguarda Empresa. |
| `test_empresa_mudou_entre_leitura_e_trava_adia_retratacao` — linha 646 | A mudança de empresa exige recusa registrada e pergunta preservada. |

Adaptei a corrida inversa existente ao ponto compartilhado de descoberta, conservando a verificação de espera real pelo Colaborador. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:519-554`.

**D8.** O delta está circunscrito à preservação da evidência, serialização da retratação e respectivos selos. `app/chamados/services/disputa_emissao.py:595-631`, `app/chamados/reconciliador.py:1848-2001`.

## Mutantes

Cada patch foi conferido individualmente com `git apply --check --recount --unidiff-zero` sobre cópias temporárias dos arquivos resultantes. A execução dos testes contra os mutantes está [nao verificado]. [nao verificado]

### M24 — agregador grava somente os PKs novos

RED esperado nos dois testes de agregação. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:751`, `:790`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -599,2 +599,2 @@
-                orfao = ctx.get('orfao_14h') or {}
-                denunciadas = set(orfao.get('entradas_denunciadas') or [])
+                orfao = (merge_contexto or {}).get('orfao_14h') or {}
+                denunciadas = set()
@@ -603 +603 @@
-                entrada_id = (ctx.get('entrada_sem_saida') or {}).get('entrada_id')
+                entrada_id = ((merge_contexto or {}).get('entrada_sem_saida') or {}).get('entrada_id')
```

### M25 — retratação ignora a evidência histórica

RED esperado nos dois testes de agregação, pela ausência do carimbo de A. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:783`, `:825`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1874 +1874 @@
-        ids = set(orfao.get('entradas_denunciadas') or [])
+        ids = set()
```

### M26 — segundo ato perde a trava da entrega

RED esperado em `test_empresa_so_trava_com_candidata_e_espera_entrega`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:597`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1977 +1976,0 @@
-            from folha.export import travar_entrega
@@ -1983 +1981,0 @@
-                travar_entrega(empresa_id)
```

### M27 — segundo ato reutiliza candidatas antigas

RED esperado em `test_segundo_ato_rele_a_saida_retratada_enquanto_espera_empresa`, pela retratação indevida da pergunta cuja entrada reabriu. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:642-643`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1991,2 +1991 @@
-                candidatas_relidas = _candidatas_orfas_de_entradas_fechadas(relido, agora)
-                retiradas = _retratar_orfas_de_entradas_fechadas(relido, candidatas_relidas, agora)
+                retiradas = _retratar_orfas_de_entradas_fechadas(relido, candidatas, agora)
```

### M28 — trava da Empresa incondicional (D7d)

RED esperado no controle negativo de `test_empresa_so_trava_com_candidata_e_espera_entrega`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:570-574`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1971,3 +1971 @@
-                candidatas = _candidatas_orfas_de_entradas_fechadas(colab, timezone.now())
-            if not candidatas:
-                return
+                _candidatas_orfas_de_entradas_fechadas(colab, timezone.now())
```

### M29 — omite a conferência da empresa relida (D5)

RED esperado em `test_empresa_mudou_entre_leitura_e_trava_adia_retratacao`, pela ausência da recusa registrada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:678-680`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1986,4 +1985,0 @@
-                if relido.empresa_id != empresa_id:
-                    _log.warning('entrada fechada: empresa mudou antes da trava colab=%s (%s -> %s)',
-                                 colab.pk, empresa_id, relido.empresa_id)
-                    return
```

## Verificação

- `python3 -m py_compile` passou nos quatro arquivos alterados, com cache temporário removido. [nao verificado]
- Aplicabilidade textual dos seis mutantes conferida.
- RED, GREEN, morte dos mutantes, suite e efeitos em produção [nao verificado]. [nao verificado]

A certificação cabe ao Code e ao opus verificador.

## 20/12 08:23 · sessao b959eae0132e · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247

## Entrega da volta 4

- **D1 — B1.** Restaurada a assinatura `(context, chamado)` e o retorno inteiro da tag. Os dois templates usam a chamada histórica. O sinal de pendência chega pelo contexto. `app/chamados/templatetags/chamados_tags.py:263`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/detalhe_local.html:324`.
- **D2.** Selo de deploy com a assinatura antiga, exercitando os dois templates, contagens zero e um, texto antigo e resposta HTTP 200. RED esperado na BASE por `TemplateSyntaxError`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100`.
- **D3 — B2.** Os dois ramos de `pendentes_a_cobrar` julgam pela leitura composta e pela vitalidade. O ramo do banco carrega todas as perguntas da disputa com prefetch das decisões. `app/chamados/services/acoes_disputa.py:105`.
- **D4.** Dois testes HTTP produzem a REABERTURA em T2 e a RESPOSTA humana em T1. O primeiro exige cobrança pelo formulário do modal. O segundo exige cobrança pelo detalhe e preservação integral da resposta irmã. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:264`.
- **D5 — B4.** Envio anterior à trilha, leitura de `ok`, prazo renovado e comunicação coerente com o resultado. A view consome `pendentes` e `push` retornados pelo serviço. Com zero pendentes, o serviço retorna sem efeitos. `app/chamados/services/disputa_emissao.py:2007`, `app/chamados/views.py:1483`.
- **D6.** Quatro casos cobrem ausência de token, FCM recusado, exceção e envio bem-sucedido. Conferem retorno, ordem do envio, prazo, nota, auditoria e mensagem. `app/chamados/tests/test_recobrar_questionario.py:105`.
- **D7.** Incluído teste de conservação da validada sem materialização. Cobra com zero retiradas enquanto a irmã está pendente. Após a irmã responder, exige duas retiradas e a foto da validação original. A leitura do seletor sustenta esse resultado. Execução [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287`, `app/chamados/juizes.py:1962`.
- **D8.** Conservadas as recusas e a aquisição de travas. `app/chamados/views.py:1470`, `app/chamados/services/acoes_disputa.py:136`.

## Tetos de consulta

Conta pela leitura do código:

| Situação | BASE | Volta 4 |
|---|---:|---:|
| Disputa vazia, carga do seletor | 1 | 1 |
| Disputa com pendentes na coluna, carga do seletor | 2 | 2 |
| Disputa não vazia, toda respondida na coluna | 1 | 2 |
| Cobrança comum, cargas do seletor durante o POST | 3 cargas | 2 cargas |
| Anúncio com universo carregado pelo modal | 0 consultas de carga | 0 consultas de carga |

As duas consultas correspondem às perguntas e ao prefetch de decisões. A leitura composta utiliza essa carga. `app/chamados/services/acoes_disputa.py:114`, `app/chamados/models.py:5038`, `app/chamados/views.py:1470`, `app/chamados/services/disputa_emissao.py:2008`.

O teto do modal permanece 1238. Seu selo e o teste de zero consultas no anúncio continuam presentes. O total efetivamente executado está [nao verificado]. `app/chamados/tests/test_selo_teto_modal.py:187`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:350`.

## Alterações em testes existentes [nao verificado]

Todas as asserções anteriores foram conservadas.

- Os dublês de envio bem-sucedido passaram a retornar `{'ok': True}`, conforme o contrato FCM. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:76`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:24`, `app/chamados/tests/test_recobrar_questionario.py:100`.
- C45 recebeu os elementos necessários para executar a leitura composta, a atribuição no contexto da tag e o retorno sem efeitos da recobrança vazia. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:356`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:366`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:401`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:445`.

LEI-AKITA: origem=app/chamados/services/acoes_disputa.py:105, testemunha=app/chamados/juizes.py:1745, RED=app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247, quem-mais-le=app/chamados/templatetags/chamados_tags.py:270, app/chamados/services/acoes_disputa.py:130, app/chamados/services/disputa_emissao.py:2008, juizes novos=0, padrao=juiz unico

## Mutantes

Patches conferidos individualmente com `git apply --check --recount --unidiff-zero` sobre cópias temporárias do resultado. Mordidas esperadas, execução [nao verificado].

### M9 — Reintroduzir o filtro SQL pela coluna

Devem falhar os dois REDs de D4. No modal, a contagem do POST diverge da anunciada. No detalhe, volta a ser anunciada retirada. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:264`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -115 +115,2 @@
-        perguntas = PerguntaDisputa.objects.filter(disputa=disputa).prefetch_related('decisoes')
+        from chamados.juizes import q_nao_respondida
+        perguntas = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).prefetch_related('decisoes')
```

### M10 — Afirmar envio sem ler o retorno

Devem falhar os testes sem token e com FCM recusado, pela afirmação falsa de `push=True`. `app/chamados/tests/test_recobrar_questionario.py:164`, `app/chamados/tests/test_recobrar_questionario.py:167`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2018 +2018 @@
-        resultado = push_fcm_colaborador( [nao verificado]
+        push_fcm_colaborador( [nao verificado]
@@ -2022 +2022 @@
-        enviou = bool(resultado['ok'])
+        enviou = True
```

### M11 — Restaurar o argumento incompatível nos templates

Deve falhar o selo da janela de deploy por `TemplateSyntaxError`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100`.

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -405 +405 @@
-    {% respostas_que_o_reabrir_apaga_no_modal chamado as n_apaga %}
+    {% respostas_que_o_reabrir_apaga_no_modal chamado com_pendentes=True as n_apaga %}
diff --git a/app/templates/chamados/detalhe_local.html b/app/templates/chamados/detalhe_local.html
--- a/app/templates/chamados/detalhe_local.html
+++ b/app/templates/chamados/detalhe_local.html
@@ -324 +324 @@
-    {% respostas_que_o_reabrir_apaga_no_modal chamado as n_apaga %}
+    {% respostas_que_o_reabrir_apaga_no_modal chamado com_pendentes=True as n_apaga %}
```

### M12 — Registrar nota antes do envio

Mutante adicional para a ordem de D5. Devem falhar os quatro casos de D6 pela existência da nota no instante do envio, inclusive os casos de exceção e sucesso. `app/chamados/tests/test_recobrar_questionario.py:142`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2016,7 +2015,0 @@
-    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
-        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
-        resultado = push_fcm_colaborador( [nao verificado]
-            disputa.colaborador, 'Voce tem pergunta em aberto',
-            'A supervisao esta esperando sua resposta sobre o seu ponto.',
-            tipo='disputa')
-        enviou = bool(resultado['ok'])
@@ -2034,0 +2028,8 @@
+    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
+        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
+        resultado = push_fcm_colaborador( [nao verificado]
+            disputa.colaborador, 'Voce tem pergunta em aberto',
+            'A supervisao esta esperando sua resposta sobre o seu ponto.',
+            tipo='disputa')
+        enviou = bool(resultado['ok'])
+
```

### M13 — Impedir o retorno da validada sem materialização

Mutante adicional do teste de conservação de D7. Deve falhar pela contagem um onde o teste exige duas retiradas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -133 +133 @@
-    return perguntas_corrigiveis(disputa)
+    return perguntas_corrigiveis(disputa).filter(validada_em__isnull=True)
```

## Conferência

**Sintaxe:** `python3 -m py_compile` concluído com sucesso nos nove arquivos Python alterados, usando cache temporário externo à árvore da obra.

**Certificação:** RED efetivo, morte dos mutantes, renderização e suite [nao verificado]. Permanecem para o Code e o opus verificador, conforme o rito solicitado. [nao verificado]

## 20/12 08:21 · sessao 0244b9d58445 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: reduzir | proximo: corrigir 1, 2, 3, 4, 6 e 7 na pr3; encaminhar 5 ao ESMERIL | onde: app/templates/colaboradores/partials/painel_situacional.html:161

**DECIDIDO PELA LEI CLAUDE.md:162-170: reduzir escopo | contestavel.**

O laço disparou corretamente. O arquivo do `onde:` permaneceu o mesmo e os bloqueios subiram de 2 para 7, preenchendo a condição de `CLAUDE.md:213-218`, conforme os anexos x_1 e x_2.

## 1. Julgamento dos sete bloqueios

| Bloqueio | Comparação com a main | Julgamento pelo PRINCÍPIO 7b |
|---|---|---|
| **1. Perda da seleção** | **Confirma.** Na main, trocar dois selects com o primeiro GET em andamento já podia apagar a segunda seleção. Na pr3, uma pausa na digitação também inicia esse GET. O contador avança somente depois do debounce e a resposta preserva apenas o texto. `painel_situacional.html:161-198,238-257`, anexo x_6. | **Fica.** Bug no caminho da fatia, com novo produtor introduzido pela volta. |
| **2. Erro de busca** | **Confirma.** Na main, uma troca de empresa, praça ou período já podia substituir o painel pelo corpo de um erro HTTP. A digitação passa a expor esse defeito diretamente. `painel_situacional.html:178-198`, anexo x_6. | **Fica.** Bug no caminho da fatia. |
| **3. Preferência de praça** | **Confirma.** A pr3 transforma pausas da digitação em pedidos capazes de persistir praça. Cancelar o fetch não impede a escrita no servidor. `app/colaboradores/views.py:2733-2737`, `app/colaboradores/models.py:212-216`. A main já envia praça ao mudar selects, conforme x_6. O escritor da view da main [nao verificado]. | **Fica.** Bug no caminho da fatia, com possibilidade de sobrescrita silenciosa do dado de preferência. |
| **4. Total antigo** | **Confirma.** Na main, selecionar outra empresa com menos colaboradores já deixava o total anterior na memória. A pr3 acrescenta a busca como produtor normal de um novo total do servidor. `painel_situacional.html:24-25,94,146-150,224,257`, anexo x_6. | **Fica.** Bug no caminho da fatia. |
| **5. Live-cell** | **Confirma.** Na main, basta aguardar o pedido de uma linha visível, clicar num cartão que a reprova e receber a atualização da linha. A pr3 aumenta as remontagens e chamadas de `scan()`. O agravamento da corrida específica [nao verificado]. `app/static/js/live-cell.js:34-52,65-82`, `painel_situacional.html:112-141,334`. | **Sai.** Nenhuma classe de bloqueio demonstrada para esta volta. O contraexemplo independe da busca SQL e pertence à atualização das células. |
| **6. Enter** | **Confirma.** Enter já podia submeter o formulário à hospedeira na main. A pr3 acrescenta `name="q"`, enviando a busca situacional aos leitores de busca próprios de Vínculos e Chamados. `painel_situacional.html:238-259`, `app/colaboradores/views.py:38-52`, `app/chamados/views.py:761-769`. | **Fica.** Regressão criada pela volta quanto ao parâmetro `q`. |
| **7. Perda do recorte na volta** | **Confirma.** Na main, procurar por nome e abrir um chamado pelo diagnóstico já perdia a busca local. A pr3 cria um recorte HTTP efetivo, mas o diagnóstico continua montando seu envelope sem esse recorte. Também permanece a saída da regularização diretamente para o partial. `app/templates/colaboradores/partials/_ps_linha.html:4`, `_drawer_diagnostico.html:3-13`, `app/colaboradores/views.py:3146`. O redirect exato da main [nao verificado]. | **Fica.** Bug no caminho da fatia, pela perda do recorte recém-incorporado à navegação. |

Os contraexemplos sustentam seis bloqueios por leitura do código. A reprodução efetiva pelo navegador, exigida para a prova conclusiva do PRINCÍPIO, permanece [nao verificado]. A dúvida bloqueia, conforme `CLAUDE.md:165-167`.

Gravação de dinheiro errado, alteração de competência exportada e dano irreversível pelos sete casos [nao verificado].

## 2. Causas comuns

Há **cinco origens de correção**, uma das quais reúne três bloqueios.

| Origem | Bloqueios | Código |
|---|---|---|
| Ciclo de substituição do painel incompleto | 1, 2, 4 | `painel_situacional.html:24-25,94,161-198,224` |
| GET de recorte que também escreve preferência | 3 | `app/colaboradores/views.py:2733-2737` |
| Substituição independente da linha | 5 | `app/static/js/live-cell.js:48-51` |
| Submissão nativa do formulário | 6 | `painel_situacional.html:238-259` |
| Envelope de retorno sem o recorte aplicado | 7 | `_ps_linha.html:4`, `_drawer_diagnostico.html:3`, `app/colaboradores/views.py:3146` |

Os bloqueios 1, 2 e 4 podem ser tratados na mesma revisão da porta de substituição do painel.

## 3. Por que reduzir

A pr3 resolveu os dois bloqueios da pr2. A comparação local por nome saiu e os termos ainda em edição passaram a respeitar as funções do juiz existente. `app/templates/colaboradores/partials/painel_situacional.html:42-57`, `app/colaboradores/services/situacional.py:16-26`.

A arquitetura central da busca pode ser mantida. Tela e lote consultam o mesmo recorte, preservam o gate operacional e ordenam por `nome, pk`. `app/colaboradores/views.py:2758-2759,2814-2836,2935-2963`.

- **Ficam 1, 2, 3, 4, 6 e 7**, por alcançarem a busca introduzida pela pr3.
- **Sai 5**, com destino ao ESMERIL, sob responsabilidade da integração live-cell com os consumidores das linhas. `CLAUDE.md:168-170`, `app/static/js/live-cell.js:48-51`. O BACKLOG registra uma lc1 em obra por questão de guarda, cuja eventual interseção com essa cura está [nao verificado]. `app/docs/BACKLOG.md:1953`.

**O que pesa contra reduzir:** a remontagem adicional do painel reforça a necessidade de conferir o ciclo de vida das células, e o código demonstra que sua substituição pode furar a visibilidade determinada pelo paginador. `painel_situacional.html:188,334`, `app/static/js/live-cell.js:48-51,58-82`. Ainda assim, o gesto que reproduz o bloqueio 5 já existe independentemente da pr3.

A escolha segue a cura na origem, o escopo literal e o destino por dono previstos em `app/docs/LEIS.md:60-63,124` e `CLAUDE.md:162-170`.

O corte de medição do laço pede impacto em colaboradores e minutos por competência. Esse impacto [nao verificado]. O dado fornecido não permite aplicar o limite inferior a dez colaboradores. `app/docs/CORTES.md:744`.

## 4. Menor cura e RED dos bloqueios mantidos

### B1 — Seleção mais recente

**Mudança:**

- Antecipar a invalidação do pedido anterior para o evento de alteração do filtro, antes dos 250 ms. Aplicar somente a resposta ainda correspondente à intenção atual, preservando foco e cursor. `painel_situacional.html:161-198`.
- Eliminar a segunda implementação no dashboard e garantir a instalação da porta comum antes de disponibilizar os controles. `app/templates/core/dashboard2.html:28-42`, `painel_situacional.html:224`.

**RED:** selecionar empresa A, digitar `silva`, segurar a resposta, selecionar B, liberar A antes do segundo GET. Exigir B no select, B no pedido final e somente o recorte correspondente. Repetir para praça e período.

O smoke atual exige a entrega da primeira resposta depois da segunda digitação. Ajustar essa expectativa e preservar, em cenário próprio, a prova do lote antigo desligado. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-125,235-245`.

### B2 — Resposta inválida

**Mudança:** conferir status HTTP e presença da raiz esperada antes da substituição. Em caso de falha vigente, conservar o último recorte aplicado, informar que a nova busca falhou e permitir repeti-la. `painel_situacional.html:178-198`. [nao verificado]

**RED:** abrir um recorte, digitar outro termo, interceptar o GET com falha de rede, 403 e 500. Exigir painel utilizável, aviso de falha e sucesso ao repetir a busca com resposta válida.

### B3 — Praça persistida pela consulta

**Mudança:**

- Distinguir consultas de recorte de atos explícitos de alteração da praça. As consultas iniciadas pela busca devem transportar a praça efetiva, inclusive vazia, sem chamar `set_pref`. `painel_situacional.html:170-172,238-257`, `app/colaboradores/views.py:2733-2737`.
- Preservar a escrita da seleção explícita de praça, inclusive quando outra digitação ocorre durante o debounce. Ordenar as escritas explícitas pendentes na mesma abertura. `painel_situacional.html:161-181`.
- Manter o mecanismo genérico de preferências e a leitura pelos lotes. `app/colaboradores/models.py:205-216`, `app/colaboradores/views.py:2922-2923`.

Uma indicação explícita de consulta, por exemplo `somente_recorte=1`, permite manter o contrato dos GETs legados que informam praça.

**RED HTTP:**

1. `GET /colaboradores/painel-situacional/?praca_id=B`
2. Completar uma consulta antiga `GET /colaboradores/painel-situacional/?praca_id=A&q=silva&somente_recorte=1`
3. `GET /colaboradores/painel-situacional/`

O terceiro pedido deve recuperar B. Hoje, o segundo alcança o escritor da preferência. `app/colaboradores/views.py:2733-2737`.

A corrida entre seleções explícitas de praças em abas distintas continua como saldo anterior, cuja incidência [nao verificado].

### B4 — Total por montagem

**Mudança:** mover a atribuição de `__psTotalServidor` para a inicialização executada a cada montagem, antes de `__painelFiltroApply`. Preservar a regra do paginador. `painel_situacional.html:94,146-150,224`.

**RED:** abrir um universo de 131 colaboradores, buscar um termo que encontre 60 e segurar o lote de offset 30. Exigir total 60 e rótulo `de 60, carregando…`. Liberar o lote e conferir o total final.

O selo existente verifica a atribuição no HTML, sem medir o valor efetivo após a troca. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:62-67`.

### B6 — Enter

**Mudança:** interceptar o `submit` do formulário situacional e encaminhar à mesma função de busca. `painel_situacional.html:238-259`.

**RED:** digitar uma matrícula e pressionar fisicamente Enter. Exigir que a URL e os filtros da hospedeira permaneçam intactos, o painel continue aberto e a matrícula determine o recorte. O smoke atual dispara eventos sintéticos de `input`. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:42-48`.

### B7 — Recorte na volta

**Mudança:**

- Transportar no GET do diagnóstico o recorte **aplicado**, publicado pela raiz, e o marcador de reabertura da linha. Incorporá-los pelo `envelope_volta` existente. `painel_situacional.html:2`, `_ps_linha.html:1-4`, `_drawer_diagnostico.html:3`, `app/core/templatetags/nav_extras.py:60-87`.
- O banner e a pílula de chamado já consomem o mesmo envelope. Preservar também as chamadas ao diagnóstico sem recorte situacional. `app/templates/colaboradores/partials/_drawer_diagnostico.html:10-13`, `_calendario_grade.html:120`, `pendencias_disputa.html:10`.
- Incluir `contexto_volta` no formulário de regularização. Usar a captura existente e responder pelo `resposta_acao` com `volta_padrao` e `somente_redirect=True`, apontando o destino padrão para uma tela com casca. `app/templates/colaboradores/partials/_form_regularizar.html:2-4`, `app/templates/core/_posicao_volta.html:55-109`, `app/colaboradores/views.py:3146`, `app/core/respostas.py:123-178`.
- Migrar `colab_regularizar` de `_PENDENTES_HTTP` para `_MIGRADAS` no selo existente. `app/core/tests/test_selo_volta_ao_contexto.py:54-69,632-655`.

A cura usa o juiz de volta já declarado no corte `TELA-JUIZ-DESTINO-0312-2200`. `app/docs/CORTES.md:727`. A obra geral TELA-VOLTA-AO-CONTEXTO foi encerrada sem obra em 13/12, conforme `app/docs/BACKLOG.md:2907`. A intervenção aqui fica delimitada à conservação do recorte introduzido pela pr3.

**RED:** buscar `silva`, aguardar a aplicação, abrir uma linha com disputa, clicar em abrir chamado e depois Voltar. Exigir restauração de `q`, campo e IDs. Repetir pela pílula do calendário. Depois executar uma regularização válida e exigir `Location` para a hospedeira com o envelope do recorte.

O teste existente conserva os filtros do calendário, conforme `app/colaboradores/tests/test_volta_calendario_chamado.py:137-153`.

### Conferência das quatro hospedeiras

| Hospedeira | Compatibilidade da cura |
|---|---|
| Dashboard | A abertura por fetch continua recebendo o recorte do envelope. Precisa retirar a definição concorrente da função de filtro. `app/templates/core/dashboard2.html:13-42`. |
| Painel operacional | Consome o partial comum pelo modal HTMX. `app/templates/core/painel_operacional.html:139`. |
| Central de chamados | Consome o mesmo modal. Interceptar Enter preserva seu leitor próprio de `q`. `app/templates/chamados/painel_gestao.html:17`, `app/chamados/views.py:761-769`. |
| Vínculos | Consome o mesmo modal. Interceptar Enter preserva o filtro da página de vínculos. `app/templates/colaboradores/vincular.html:27`, `app/colaboradores/views.py:38-52`. |

Os três modais convergem em `app/templates/colaboradores/partials/botao_painel_situacional.html:29-50`. A volta contextual utiliza `_posicao_volta.html:106-109`.

Os REDs acima são casos propostos com contraexemplos identificados no código. Sua execução e a compatibilidade após a correção [nao verificado].

## 5. Dependência das fatias irmãs

| Fatia | Dependência comportamental identificada |
|---|---|
| **rf3** | O diagnóstico dos fantasmas possui entrada própria. `app/ponto/management/commands/reconciliar_fantasmas.py:171-194`. |
| **gv2** | A gaveta recebe o colaborador diretamente por PK e monta seu próprio contexto. `app/colaboradores/views.py:3092-3099`, `app/colaboradores/services/drawer.py:17-39,102-135`. |
| **rj2** | A lista do fechamento e o ranking de HE possuem serviços próprios. `app/ponto/services/fechamento_lista.py:54-77`, `app/folha/services/ranking_he.py:94-136`. |

Os objetivos separados das fatias antecessoras estão registrados em `app/docs/RELATO.md:1780-1790`.

Não há dependência comportamental obrigatória da pr3 demonstrada nesses caminhos. A interseção exata de arquivos, os estados das três últimas voltas e a prontidão para junção [nao verificado]. O anexo x_7 contém apenas os arquivos da pr3 contra a main.

A eventual interseção de gv2 com `colaboradores/views.py` ou com o diagnóstico, após a cura de B7, precisa ser conferida pelos respectivos diffs. Pela dependência efetiva exigida em `CLAUDE.md:209-212` e `app/docs/CORTES.md:855-856`, falta fundamento para segurar as três irmãs exclusivamente pela pr3.

**Saldo da decisão:** seis bloqueios ficam na pr3 e um segue ao ESMERIL, conforme o julgamento por achado de `CLAUDE.md:162-170` e `app/docs/BACKLOG.md:3376`.

Nenhum arquivo criado, editado ou apagado.

_5546 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
