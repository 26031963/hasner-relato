# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 13:19** · publicado em **21/12/2026 13:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 13:19 · sessao c7e39183a7d6 · - · - · origem=Ronald (tmux)

- **O199 confirmada.** BACKLOG.md:1657 registra pouso `447bb013a`, aceite pela porta `declarar_dia` e fechamento do chamado.
- **O246 confirmada.** BACKLOG.md:1681 registra backfill em lote, um ato por dia, competência aberta. Está fechada e arquivada desde 18/12, `[SEM PROVA]`.
- **FOLGA-CONTESTA-DIZ-MANDAR-PARA-CADASTRO confirmada.** BACKLOG.md:1724 registra aval de 23/10 e fechamento sem construção em 11/12.
- **Ressalva ao item 4.** O contador `escala_nao_descreve_o_dia` existe e inclui a folga validada que continua acusando. A inclusão na tela Cadastro x Realidade de cada dia permanece `[nao verificado]`. `app/chamados/services/vigia_fio.py:271-274`, `:419-427`, `:218-226`.
- **Corrigir item 5.** INTERVALO-FILA-DO-OPUS existe em BACKLOG.md:2984, mas sua referência trata do aceite de folga fixa no template via `salvar_tipo` (`app/chamados/services/limbo_folgas.py:66-86`, `app/escala/models.py:356-360`). O aceite O199 lança a folga avulsa por outra porta (`app/ponto/services/declarar_dia.py:179-211`, `app/escala/folgas.py:318-361`). Recusa da O199 por intervalo `[nao verificado]`.
- **FOCO preservado.** O registro pode preceder a execução posterior ao PODE-EMITIR, respeitando `app/docs/PROMPTS.md:4180` e `app/docs/RELATO.md:1-9`. A posição da TELA-DO-COLAB na fila da cópia permanece `[nao verificado]`.

## 21/12 13:12 · sessao c36f636cd08a · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e mutantes, opus verificar | onde: app/core/respostas.py:123

**Cura entregue na cópia.** O parâmetro `redirect_htmx=True` centraliza a persistência da mensagem, o toast e o `HX-Redirect` no envelope, com uma única chamada ao registrador da recusa (`app/core/respostas.py:161-186`). A view utiliza esse parâmetro em `app/folha/views.py:150`.

**RED-CERTO**

- Selo AST existente vermelho antes da cura, verde depois da cura e vermelho com o mutante que restaura `messages.error` na view (`app/core/tests/test_contrato_recusa_critica.py:138`). Conferência isolada por AST, com quatro testes verdes.
- Teste existente reforçado para exigir uma única linha de recusa com usuário e motivo, toast correspondente e mensagem persistida (`app/folha/tests/test_porta_sem_beco.py:99-127`).
- Mutantes comportamentais para o Code — retirar `redirect_htmx=True`, suprimir a mensagem persistida ou duplicar `registrar`. Cada alteração deve derrubar o teste reforçado. Execução Django [nao verificado]. [nao verificado]

**Censo das voltas**

| Saída | Código | Testemunha |
|---|---|---|
| Conferência pendente ou divergente | `folha/views.py:166` | `test_porta_sem_beco.py:99` |
| Integração, fechamento, eventos e layout | `folha/views.py:173,196,273,277` | `test_porta_sem_beco.py:471` |
| Guardas anteriores à tripla válida | `folha/views.py:128-146` | `test_porta_sem_beco.py:147` |
| Retidos por HE | `folha/views.py:269` | `test_he_retem_so_o_colab.py:312` |
| Segundo clique gera o TXT | `folha/views.py:316` | `test_fechamento_para_folha.py:851,854` |

LEI-AKITA: origem=app/core/respostas.py:123, testemunha=app/core/recusa_critica.py:70, RED=app/core/tests/test_contrato_recusa_critica.py:138, quem-mais-le=app/templates/folha/exportar.html:10 e index.html:62 e _estado_da_porta.html:39, juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12).

Certificação da suite completa e dos mutantes comportamentais pelo Code, seguida da verificação opus [nao verificado]. [nao verificado]

## 21/12 13:08 · sessao 8d5e512c24f3 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO financeiro, oito módulos de D3 e Ruff | onde: app/manage.py:11

### Entrega

Delta aplicado à cópia solicitada sobre a base `1e6bb5eb2a25d61dabdad753bfe9dab85b24ee5e`, sem commit.

Os seis arquivos de teste são byte a byte iguais aos de `f97f5d635`. O motor foi adaptado à assinatura da main em `app/ponto/motor_calculo_v2.py:2098,3161,3627`.

### Prova do aval x_4, item 2(a)

A comparação literal das linhas não vazias adicionadas pelo x_2 com as adicionadas pela entrega encontrou **zero interseções**.

Os nove hunks do motor são:

| Linha inicial no diff | Origem |
|---|---|
| 118 | x_1, extração do recorte por hora local |
| 194 | x_1, reutilização desse recorte |
| 254 | x_1, campo de duração pré-assinalada |
| 933 | x_1, comentário da decisão cadastral |
| 2042 | x_1, desconto no limite de HE por duração |
| 2095 | x_1, sítio único da pré-assinalação, adaptado à main |
| 3158 | x_1, apuração 12x36, adaptada à main |
| 3624 | x_1, apuração Comercial, adaptada à main |
| 3639 | x_1, guarda da indenização no Comercial |

Todos em `app/ponto/motor_calculo_v2.py`.

Nos conflitos, a adaptação foi usar `e`, `_s_he` e `_liq`, já existentes na main. A guarda D2 passa a verificar `s != s_he`, pois na main a entrada efetiva já é a entrada da base. `app/ponto/motor_calculo_v2.py:1957,2163,3157,3615`.

A comparação por AST identificou três métodos existentes alterados e um método novo. O corpo do Turno Partido permanece idêntico. `app/ponto/motor_calculo_v2.py:2025,2098,3144,3273,3602`.

### Prova do item 2(b) — N12

Sonda em memória executada sobre a base e sobre a entrega, alimentando os mesmos marcos e previsto e chamando a janela, o cálculo do período, a pontualidade e o teto reais do motor.

| Medida em minutos | Base | Entrega |
|---|---:|---:|
| Entrada efetiva | 19:00 | 19:00 |
| Saída efetiva | 18:30 | 18:30 |
| Trabalhado | 0 | 0 |
| Fora da janela | 90 | 90 |
| Antecipada bruta | 750 | 750 |
| Antecipada após teto | **570** | **570** |

A pausa fixa não cabe no par efetivo invertido, pela exigência `e <= a < z <= s`. A L-093 continua aplicando o teto `660 − (0 + 90) = 570`. `app/ponto/motor_calculo_v2.py:1867,1957,2153,2570,1341`.

### Prova do item 2(c) — contas pela regra

Referência O49, L-031 e L-032. `app/docs/BACKLOG.md:1513`, `app/docs/LEIS.md:79-82`.

Conferência das expectativas transplantadas. Todas as medidas abaixo estão em minutos.

| Caso em `test_intervalo_pre_assinalado_contrato.py` | Conta |
|---|---|
| te187, 13/08 e 18/08, linhas 86 e 95 | 530 − 90 = 440 trabalhados. Previsto 440, HE 0, intra 0 |
| te177 marcada, linha 105 | 720 trabalhados, intra 60, limite bruto 720, HE 0 |
| Duração não marcada, linha 111 | 720 − 60 = 660. Limite 720 − 60 = 660, HE 0, intra 0 |
| Batida a menor, ambas as marcas, linhas 128 e 136 | 720 − 20 = 700. Intra 40, limite 660 + 40 = 700, HE 0 |
| Pausa integralmente batida, linha 144 | 720 − 60 = 660. HE 0, intra 0, pausa efetiva 12–13 |
| Cruzamento da meia-noite, linha 153 | 720 − 60 = 660. AN 420 − 60 = 360. HE 0, intra 0 |
| Cruzamento marcado, linha 165 | 720 trabalhados, AN 420, intra 60, HE 0 |
| Excedente real fixo, linha 172 | 780 − 60 = 720. Limite 660, HE 60, intra 0 |
| Invariante HE/intra, linha 178 | 720 − 60 = 660. HE 0, intra 0 |
| Excedente por duração, linha 185 | 780 − 60 = 720. Limite 720 − 60 = 660, HE 60 |
| Duração em turno misto, linha 192 | 180 noturnos + 540 diurnos − 60 diurnos = 660. AN 180, HE 0 |
| DNA congelado, linha 200 | Pausa do dia 60. 720 − 60 = 660, HE 0, intra 0 |
| Pausa batida recortada, linha 207 | 720 trabalhados, desconto 0, intra 60, limite 660 + 60, HE 0 |
| D2 sem posição na base, linha 218 | 780 trabalhados, base 720, intra 60, HE 0 |

As contas fecham pelos portões da main e pela regra da fatia. `app/ponto/motor_calculo_v2.py:2045,2108,2153,2163,3170,3253,3634,3805`.

**G03.** A empresa da fixture tem janela desligada por default. A folga trabalhada conserva os 420 minutos noturnos, equivalentes a 8 horas. O dia normal desconta 23h–00h, ficando `360 / 52,5 = 6,857142857142857` horas. A expectativa do g2 fecha na main. `app/colaboradores/models.py:58`, `app/core/regua_cct.py:153`, `app/ponto/tests/test_o10b_editar_dia_troca.py:73,171,186,196,205`, `app/ponto/services/dia_pago.py:203,239`.

**E3.** A marca False produz 660 trabalhados e intra 0. A marca True produz 720 trabalhados e intra 60. HE 0 em ambos. A leitura financeira única é exigida pelo selo estrutural. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158,173`.

**Intervalo universal.** Duração de 60, base integral de 720 e marca False dão 660 trabalhados, desconto 60, HE e intra zero. `app/ponto/tests/test_intervalo_universal.py:60`.

**DiaPago.** A fixture declara marca True. D1 tem 720 trabalhados, intra 60 e HE 0. D2 tem 780 − 60 = 720 trabalhados, HE 60 e intra 0. `app/ponto/tests/test_dia_pago_soma.py:50,56,169`.

### RED-CERTO e mutantes

| Selo ou sonda | Resultado |
|---|---|
| Registro A2, `app/core/tests/test_medida_turno_do_par.py:617` | RED na base, OK na entrega, RED ao retirar o registro |
| Leitor único E3, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158` | RED na base, OK na entrega, RED ao substituir a leitura por `if False` |
| Recenso, `app/core/tests/test_medida_turno_do_par.py:519` | 47 derivações, B1=44, três selos executados OK |
| Recorte noturno P5, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:98,400,462` | 21 OK em memória |
| Oito formas financeiras de pausa fixa e por duração | RED na base, valores esperados na entrega, RED com `_pausa_pre_assinalada` devolvendo `()` |
| Sete formas de controle do comportamento vigente | Valores iguais na base e entrega |

As sondas financeiras chamaram os métodos reais de apuração, com entradas do cadastro, juiz e janela injetadas em memória. `app/ponto/motor_calculo_v2.py:2098,3144,3602`. A execução integral dos testes Django permanece [nao verificado].

Mutantes financeiros a conferir pelo Code:

- Retirar a pré-assinalação para te187, pausa fixa, duração, cruzamento noturno e DNA congelado. `app/ponto/motor_calculo_v2.py:2098`.
- Retirar `_pre` do limite de HE. O excedente real por duração perde 60 minutos de HE. `app/ponto/motor_calculo_v2.py:2047`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:185`.
- Inverter a prioridade diurna. O caso misto perde 60 minutos noturnos. `app/ponto/motor_calculo_v2.py:2169`.
- Retirar a guarda da marca e substituir a pausa batida pela cadastrada. Os controles de escala marcada e batida a menor devem morder. `app/ponto/motor_calculo_v2.py:2108,2120,2126`.
- Retirar a guarda D2. O caso com cauda passa a descontar pausa sem posição na base. `app/ponto/motor_calculo_v2.py:2163`.
- Suprimir a pré-assinalação no G03. O controle normal volta a 8 horas noturnas. `app/ponto/tests/test_o10b_editar_dia_troca.py:196`.

### Pendências da certificação

- Sintaxe dos sete arquivos e `git diff --check` executados com sucesso.
- Os oito módulos de D3 e a bateria financeira completa permanecem [nao verificado]. A importação de `django.core.management` falhou. `app/manage.py:11`.
- Ruff indisponível, comando retornou 127. [nao verificado].
- Quantidade de casos D2 em produção [nao verificado].

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2098, testemunha=app/ponto/juiz_batida.py:374, RED=app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:178, quem-mais-le=app/ponto/calculador/alimentacao.py:37 e app/ponto/calculador/periodo.py:747 e app/ponto/services/fechamento.py:1271, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)`

## 21/12 13:00 · sessao 7b9ae3b0b937 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: remontar somente a INTERVALO sobre a main atual | onde: app/docs/RELATO.md:1464

**Conferência do aval 1245 — verde, com ajustes de redação.** Nenhum item exige novo `!` ou nova decisão de lei. A mudança de base cumpre a decisão já registrada às 11:55. (`CLAUDE.md:119,189-191,208-211`; `app/docs/RELATO.md:1464`)

### Fatos e contagens

- A sequência registrada confere: `908e0c764` → `efe868a4f` → `34becde3f` → `1470d9f6d` → `f97f5d635`. (`app/docs/RELATO.md:1337,1376,1413,1421,1434,1455,1478,1481`)
- A cópia fornecida não contém metadados Git. Ancestralidade efetiva perante a main e conteúdo dos diffs [nao verificado].
- A NOTURNO encerrou às 11:55 pelo caso N12, com saída antecipada de 570 para 600 minutos (+30). A lista ficou pronta às 12:04. (`app/docs/RELATO.md:1464,1472`)
- A g1c teve 10 falhas e 5 erros. O recorte_g2 teve 240 controles verdes, 13 vermelhos esperados no RED e três mutantes mortos. A volta_g2 entrou às 12:40. (`app/docs/RELATO.md:1476,1484`)
- As aproximadamente 24 pessoas não marcadas continuam sendo uma estimativa. A lista definitiva e os resultados completos das competências 11/12 estão [nao verificado].

### Ajustes ao aval

1. **Item (1)** — explicitar o recorte `34becde3f..f97f5d635`, excluindo o commit inicial e toda a herança da NOTURNO, inclusive alterações fora do motor. (`app/docs/RELATO.md:1337,1434,1481`; `CLAUDE.md:36-37`)

2. **Item (2)** — os 570 minutos do N12 constituem a guarda de preservação da pontualidade prevista no corte anterior. As expectativas novas devem ser conferidas pela regra, conforme L-110. (`app/docs/CORTES.md:766`; `app/docs/LEIS.md:138`)

3. **G03** — a escala do teste cadastra pausa das 23h às 00h, com marca `False` por default. Descontada essa hora da janela noturna, são 360 minutos de relógio, equivalentes a 6,857 horas com hora reduzida. A aplicação dessa conta no g2 está [nao verificado]. (`app/ponto/tests/test_o10b_editar_dia_troca.py:79-82,171-187`; `app/escala/models.py:107`; `app/ponto/motor_calculo_v2.py:44-46`)

4. **Item (3)** — preservar também os mutantes, o censo e o apetite original de três voltas de verificador. Toda certificação deve corresponder à nova árvore. (`CLAUDE.md:147-149,173-174`; `x_2_aval_1120.txt:11`)

5. **PRONTO** — incluir expressamente o mensal das competências **11 e 12**, com reversão prévia, respeito ao escopo autorizado e PODE-EMITIR por empresa. (`x_3_aval_foco.txt:7-8`; `app/docs/LEIS.md:127`; `app/docs/PROMPTS.md:4180`)

A regra da fatia permanece coerente com O49, L-031 e L-032. A tolerância da pausa batida a menor continua como divergência conhecida, fora desta fatia, conforme a conferência anterior. (`app/docs/BACKLOG.md:1513,1280`; `app/docs/LEIS.md:79-82`; `app/docs/RELATO.md:1439`)

**Segue o FOCO.** A remontagem ainda precisa ser comprovada. (`app/docs/RELATO.md:1,1481,1484`)

## 21/12 12:35 · sessao 5604f476ee44 · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: achado | proximo: Code executar controle e mutante x_2 em Chromium | onde: app/folha/tests/test_fechamento_para_folha.py:461

**Decisão (a), preservar a guarda.** O `afterSwap` protege os botões após a substituição. O `beforeSwap` impede a substituição do bloco de estado. (`app/templates/folha/_estado_da_porta.html:18-34`)

O novo teste entrega a resposta atrasada entre a alteração dos seletores e a notificação `change`, enquanto o alvo antigo permanece conectado. Também verifica o texto e o estado da nova competência nas duas telas. (`app/folha/tests/test_fechamento_para_folha.py:461-526`)

**Mutante x_2:** apagar `evento.detail.shouldSwap = false;`. A falha esperada é a igualdade entre os estados anterior e posterior à resposta atrasada. (`app/folha/tests/test_fechamento_para_folha.py:517`)

Sintaxe Python e `git diff --check` conferidos. Diff entregue somente no arquivo de testes, com as asserções anteriores preservadas. (`app/folha/tests/test_fechamento_para_folha.py:420-526`)

Verde e morte do mutante **[nao verificado]**. O ambiente não disponibiliza Chromium nem `django.core` para executar o ensaio. A ocorrência natural da ordem adversarial também permanece [nao verificado]. [nao verificado]

## 21/12 12:32 · sessao 412dc05da83b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suite de reversao | onde: app/ponto/tests/test_reversao_mensal.py:39

**Construção entregue na cópia.**

- Snapshot parametrizado por competência e tenant, com alvo congelado pelo universo do recálculo e proteção contra sobrescrita. `bin/snapshot_o263_comp10.py:124-155`
- Cobertura dos 28 derivados do FM, identidade, administração e carimbos. `bin/snapshot_o263_comp10.py:84-107`
- Reversão pela porta canônica, reposição diária das duas versões, preservação de `lavrado_em` e DRY com rollback conferido. `bin/restore_o263_comp10.py:140-177`

Sintaxe, importação dos instrumentos, argumentos obrigatórios e completude estática conferidos. O selo de banco e os mutantes permanecem **[nao verificado]**. O ambiente da cópia não disponibiliza `django.core`.

### RED e mutantes para o Code

| Selo | Mutante a aplicar |
|---|---|
| Completude, linha 39 | Voltar a `CAMPOS` ou excluir qualquer derivado. |
| Entrada executável, linha 55 | Remover argumento obrigatório ou guarda de ambiente. |
| Competências, linha 215 | Fixar competência, alvo ou permitir sobrescrita. |
| Round-trip, linha 241 | Converter JSON em texto, omitir `derivado_em`, usar `save()` no aprovado, perder ajuste, oráculo ou carimbo histórico. |
| Foto vazia, linha 268 | Recalcular o alvo na reversão ou manter linhas nascidas. |
| Identidades, linhas 288 e 319 | Retirar validação ou aceitar FM desaparecido. |
| Recusas, linhas 332 e 347 | Ignorar recusa, aceitar retorno parcial ou retirar conferência no banco. |
| Atomicidade, linha 355 | Retirar a transação ou transformar DRY em montagem de objetos. |
| Guarda, linha 370 | Suprimir a consulta dos marcos ou a recusa da competência guardada. |

Referência dos selos: `app/ponto/tests/test_reversao_mensal.py`.

### Comandos para o ato autorizado

Com os dois instrumentos disponíveis juntos em `/tmp`, no ambiente do core (`bin/snapshot_o263_comp10.py:157-207`, `bin/restore_o263_comp10.py:186-210`).

```bash
export PYTHONDONTWRITEBYTECODE=1
export PYTHONPATH=/app
export DJANGO_SETTINGS_MODULE=config.settings.saas

for mes in 11 12; do
    python /tmp/snapshot_o263_comp10.py --schema juliani --mes "$mes" --ano 2026 || break
    python /tmp/restore_o263_comp10.py --schema juliani --mes "$mes" --ano 2026 --dry || break
done
```

Conferir o escopo e os marcos impressos pelo DRY antes do recálculo. `bin/snapshot_o263_comp10.py:173-189`

Para efetivar a reversão, se necessária (`bin/restore_o263_comp10.py:186-205`).

```bash
python /tmp/restore_o263_comp10.py --schema juliani --mes 11 --ano 2026 --apply
python /tmp/restore_o263_comp10.py --schema juliani --mes 12 --ano 2026 --apply
```

Certificação pelo Code e verificação Opus pendentes. Situação efetiva das empresas em PROD **[nao verificado]**.

## 21/12 12:30 · sessao 36ab5f0567d2 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO financeiro e Ruff | onde: app/manage.py:11

### Entrega g2

Diff disponível na cópia, restrito aos quatro arquivos autorizados. HEAD conferido em `1470d9f6da90591fdbeba09f7e7d5eaa57d0b519`.

- Guarda de identidade aplicada antes da consulta à célula. `app/ponto/motor_calculo_v2.py:2132`
- Recorte físico por horas locais reaproveitado, preservando a prioridade diurna. `app/ponto/motor_calculo_v2.py:121,2190`
- Candidato A2 registrado após recenso. `app/core/tests/test_medida_turno_do_par.py:312`
- Fixture de DiaPago marcada explicitamente como indenizável. `app/ponto/tests/test_dia_pago_soma.py:50`
- G03 fundamentado na L-031/L-032 e no aval x_4, linha 3. Controle normal exige 360/52,5 horas noturnas e controle em folga trabalhada exige 8 horas. `app/ponto/tests/test_o10b_editar_dia_troca.py:171-205`

### Verificação

| Etapa | Resultado |
|---|---|
| Oito selos estruturais de x_3 | 8 RED → 8 OK |
| Recenso | 47 derivações, B1=44 |
| Guarda de identidade, sonda isolada | RED → OK |
| Testes P5 de recorte noturno, em memória | 21 OK | [nao verificado]
| Sintaxe dos quatro arquivos e `git diff --check` | OK |
| Sete casos financeiros restantes e oito módulos | [nao verificado] |
| Ruff | [nao verificado] |

Os selos foram executados pelo rito em memória do próprio teste. Os casos P5 utilizaram configuração de fuso em memória. `app/core/tests/test_medida_turno_do_par.py:45-64,131-132`, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:98,400,462`

O comando `PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test --noinput`, com os 15 labels individuais de x_3 e os oito módulos de D3, falhou na importação de `django.core`. `app/manage.py:11`

`ruff check --no-cache` retornou comando inexistente. [nao verificado]

### Mutantes

| Mutante | Resultado |
|---|---|
| Reintroduzir `e.date()` e `s.date()` | RED, 48 > 47 |
| Remover registro A2 de `CLASSIFICAR` | RED |
| Restaurar acesso direto a `ec.colaborador_id` | RED na sonda isolada |
| Remover a marca da fixture DiaPago | [nao verificado] |
| Suprimir a pré-assinalação no G03, fazendo AN retornar a 8h | [nao verificado] |

Referências dos mutantes: `app/core/tests/test_medida_turno_do_par.py:519,617`, `app/ponto/motor_calculo_v2.py:2132`, `app/ponto/tests/test_dia_pago_soma.py:50,175`, `app/ponto/tests/test_o10b_editar_dia_troca.py:196`.

Turno partido segue fora da regra. `app/ponto/motor_calculo_v2.py:3304,3192,3658`  
Quantidade de casos D2 pendentes [nao verificado].

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2119, testemunha=app/ponto/motor_calculo_v2.py:633 e x_4 linha 3, RED=app/core/tests/test_medida_turno_do_par.py:519, quem-mais-le=app/ponto/calculador/alimentacao.py:35 e app/ponto/calculador/periodo.py:747, juizes novos=0, padrao=Single Writer Principle`

## 21/12 12:19 · sessao ccbc3e3e967f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: 15 casos A, 0 casos B demonstrados | proximo: corrigir guarda do vínculo, eliminar derivação nova e adequar os dois goldens | onde: app/ponto/motor_calculo_v2.py:2128,2184

| Teste | Classe | Causa | Correção | [nao verificado]
|---|---|---|---|
| `test_alimentacao_do_chamador_chega_ao_vinculo` | A | `_Vinculo` mínimo sem `colaborador_id`. O acesso introduzido pela cura dispara `AttributeError`. `app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:15,80` | Aplicar a guarda de identidade do vínculo já existente em `app/ponto/motor_calculo_v2.py:627` ao novo leitor em `:2128`. Preservar a asserção de alimentação. |
| `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | A | Vínculo simulado sem identidade e mapa vazio. `app/ponto/tests/test_feriado_um_juiz.py:425,533` | Mesma guarda no motor. Preservar os números e a exigência de dono. |
| `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | A | Mesmo acesso novo ao vínculo simulado. `app/ponto/tests/test_feriado_um_juiz.py:425,587` | Mesma guarda no motor. Preservar as quatro horas e a recusa do oráculo. |
| `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | A | Vínculo mínimo sem identidade, mapa vazio. `app/ponto/tests/test_ramo2_heranca_vao.py:68,697,720` | Mesma guarda no motor. Preservar a igualdade PDF/tela e a véspera inteira. |
| `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | A | Vínculo mínimo sem identidade, inclusive com mapa preenchido. `app/ponto/tests/test_ramo2_heranca_vao.py:617,636,673` | Mesma guarda de identidade. Preservar os subcasos e suas igualdades exatas. |
| `test_MORDE_intra_e_HE_nao_caem_na_mesma_hora_no_dia_lavrado` | A | Cadastro da fixture omite a marca, cujo default é `False`. Pela L-031, a cura transforma a intra de 1h em zero. `app/ponto/tests/test_dia_pago_soma.py:46,174` e `app/escala/models.py:107` | Declarar `intervalo_indenizavel=True` na fixture. Conservar as três asserções originais, incluindo HE zero no primeiro dia e 1h de HE real no segundo. `app/ponto/tests/test_dia_pago_soma.py:174-180` |
| `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | A | A troca tornou o dia normal e elegível à pré-assinalação. O controle continua em folga trabalhada. A pausa 23h–00h reduz o AN de 8h para 6,857142857h. `app/ponto/tests/test_o10b_editar_dia_troca.py:79,171-187` e `app/ponto/motor_calculo_v2.py:2123,3190-3236` | Acrescentar controle de dia normal, com mesma escala e batidas, âncora 03/11. Exigir igualdade exata do AN com esse controle, cravar 360/52,5h e conservar o contraexemplo de folga trabalhada com 8h e as guardas de HE100. A lei O10B exige AN/intra de dia normal. `app/ponto/tests/test_o10b_editar_dia_troca.py:7,187` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | Dois sítios B1 novos, `e.date()` e `s.date()`. `app/ponto/motor_calculo_v2.py:2184-2185` | Eliminar os dois sítios utilizando o recorte físico de horas cheias existente. A catraca barra alta ou par novo. `app/core/tests/test_medida_turno_do_par.py:545` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | `derivacoes_de_dia` subiu de 47 para 48. `app/core/tests/test_medida_turno_do_par.py:131,483` | Restabelecer 47 derivações e B1=44 pela cura do motor. `app/core/tests/test_medida_turno_do_par.py:131-132` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | O mutante herda a alta B1 da árvore corrente e trava antes da prova do candidato amplo. `app/core/tests/test_medida_turno_do_par.py:772` | Corrigir o censo real e preservar a prova do mutante. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | A alta 48>47 interrompe a prova da composição. `app/core/tests/test_medida_turno_do_par.py:628` | Corrigir o censo real e preservar a cobrança da composição. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | O mutante reduz o contador de 48 para 47, atingindo acidentalmente o número registrado. `app/core/tests/test_medida_turno_do_par.py:131,907-913` | Restabelecer o contador real de 47. O mutante voltará a representar uma baixa que exige registro. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | A construção das janelas introduziu candidato amplo A2 em `_pausa_pre_assinalada`. `app/ponto/motor_calculo_v2.py:2195-2202` e `app/core/medida_turno_do_par.py:203-213` | Registrar o candidato em `CLASSIFICAR['A2_menos_A1']` no mesmo commit, conforme recenso final. `app/core/tests/test_medida_turno_do_par.py:306,617-623` |
| `test_registro_por_sitio` | A | Dois sítios civis sem registro. São projeções físicas P pela finalidade. `app/ponto/motor_calculo_v2.py:2184-2185` e `app/ponto/tests/test_contract_no_batida_date.py:142,436` | Eliminar ambos na cura da alta B1. A igualdade entre sítios encontrados e registrados deve voltar a valer. `app/ponto/tests/test_contract_no_batida_date.py:431-437` |
| `test_selo_turno_sem_derivacao_nova` | A | Executa a mesma catraca que acusa 48>47. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164` | Corrigir a derivação nova no motor, preservando o selo. |

**Direção da volta g2**

- Nos cinco ERROR, obter `colaborador_id` com `getattr`, retornar `()` quando faltar identidade válida ou mapa preenchido e consultar a célula somente após essa guarda. O precedente está em `app/ponto/motor_calculo_v2.py:627-632`.
- Reaproveitar o recorte físico por horas cheias locais de `app/ponto/motor_calculo_v2.py:173-195`, preservando a prioridade diurna e o juiz do noturno. A alta B1 é proibida pela própria catraca. `app/core/tests/test_medida_turno_do_par.py:40-42,483`
- As duas linhas P seriam necessárias caso os sítios `e.date()` e `s.date()` permanecessem. Isso deixaria a alta B1 pendente. A solução escolhida elimina os sítios e preserva o registro atual. `app/ponto/tests/test_contract_no_batida_date.py:142-148,436`

**Arquivos exatos para o construtor g2**

1. `app/ponto/motor_calculo_v2.py:2128,2184` — guarda e geometria financeira.
2. `app/core/tests/test_medida_turno_do_par.py:306` — publicação legítima em `CLASSIFICAR`, mediante recenso.
3. `app/ponto/tests/test_dia_pago_soma.py:46` — cadastro explícito da marca.
4. `app/ponto/tests/test_o10b_editar_dia_troca.py:171` — controle normal do golden.

Resultado da base `34becde3f` e resultado após a correção g2 [nao verificado].

## 21/12 12:18 · sessao 0482fa578097 · - · - · origem=Ronald (tmux)

Os sete casos são **A**, com origem no novo `MotorBase._pausa_pre_assinalada`. As duas chamadas `.date()` acrescentaram uma função B1 e duas ocorrências ao censo. `app/ponto/motor_calculo_v2.py:2184-2185`, `app/core/medida_turno_do_par.py:197-228`.

- A catraca proíbe aumentos. Deve-se corrigir o recorte geométrico usando a divisão por horas cheias do cálculo noturno existente, preservando a classificação diurna/noturna. `app/core/tests/test_medida_turno_do_par.py:33-42`, `app/ponto/motor_calculo_v2.py:173-195`.
- Os mutantes de candidato amplo e chamada morta herdam o contador elevado. O mutante de baixa subtrai 1 de 48 e chega aos 47 registrados, explicando a ausência da exceção. `app/core/tests/test_medida_turno_do_par.py:625-632,768-774,907-913`.
- Registrar o candidato A2 `_pausa_pre_assinalada` em `CLASSIFICAR` após corrigir o recorte e medir novamente. `app/core/tests/test_medida_turno_do_par.py:306-314,616-623`.
- O selo de chamados reutiliza a catraca e recupera-se com a mesma correção. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164`.
- Os dois sítios seriam P pela finalidade geométrica, caso mantidos. Eliminados pela reutilização da geometria existente, dispensam novas entradas no registro. `app/ponto/tests/test_contract_no_batida_date.py:142-144,296-297,431-437`.

Arquivos necessários para esses sete casos:

- `app/ponto/motor_calculo_v2.py:2184`
- `app/core/tests/test_medida_turno_do_par.py:306`

Recenso após a correção [nao verificado].

## 21/12 12:18 · sessao 4c91cea55845 · - · - · origem=Ronald (tmux)

| Teste | Classe | Causa | Correção | [nao verificado]
|---|---|---|---|
| `test_MORDE_intra_e_HE_nao_caem_na_mesma_hora_no_dia_lavrado` | A | A fixture tem pausa declarada 11h–12h e marca omitida, cujo default é `False`. A cura desconta a pré-assinalada e zera a intra indenizada. `app/ponto/tests/test_dia_pago_soma.py:46–65`, `app/escala/models.py:107`, `app/ponto/motor_calculo_v2.py:2133–2170`, `app/ponto/motor_calculo_v2.py:3190–3230`. | Declarar `intervalo_indenizavel=True` na fixture, preservando as três asserções originais: 1h intra e zero HE no d1, 1h HE real no d2. `app/ponto/tests/test_dia_pago_soma.py:168–180`. |
| `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | A | Controle e substituto têm escala 19h–07h, pausa 23h–00h, marca `False`. O controle permanece em FT, que a cura exclui do desconto. A troca torna o substituto dia normal, com DNA e ata reconstituídos. O desconto noturno de 60 minutos explica 6,857142857 contra 8 horas legais. `app/ponto/tests/test_o10b_editar_dia_troca.py:79–93`, `app/ponto/tests/test_o10b_editar_dia_troca.py:171–187`, `app/ponto/portas/celula.py:736–759`, `app/ponto/portas/celula.py:523–549`, `app/ponto/motor_calculo_v2.py:2123`, `app/ponto/motor_calculo_v2.py:1107–1116`. | Manter o controle FT como contraexemplo e acrescentar controle de dia normal, mesma escala, batidas e data, com âncora 03/11. Preservar igualdade exata do AN com esse controle e HE100/FT zero no dia assumido. Fixar também AN legal de 360/52,5 e 420/52,5 respectivamente. A própria lei exige AN/intra de dia normal. `app/ponto/tests/test_o10b_editar_dia_troca.py:7–8`, `app/ponto/portas/celula.py:817–819`, `app/ponto/tests/test_o10b_editar_dia_troca.py:171–187`. |

Arquivos a tocar:

- `app/ponto/tests/test_dia_pago_soma.py:46`
- `app/ponto/tests/test_o10b_editar_dia_troca.py:171`

Execução após essas correções [nao verificado].

## 21/12 12:18 · sessao a5de5cc6c448 · - · - · origem=Ronald (tmux)

Os cinco ERROR são **classe A**, todos introduzidos pelo acesso direto a `ec.colaborador_id` na nova função `_pausa_pre_assinalada` (`app/ponto/motor_calculo_v2.py:2128`).

| Teste | Classe | Causa e correção | [nao verificado]
|---|---|---|
| `test_alimentacao_do_chamador_chega_ao_vinculo` | A | `_Vinculo` mínimo sem identidade, mapa sentinela não vazio. Preservar integralmente a asserção sobre a alimentação (`app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:15`, `:80`). |
| `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | A | Helper possui vínculo sem identidade e mapa vazio. Preservar valores `(0, 7)` e recusa do oráculo (`app/ponto/tests/test_feriado_um_juiz.py:425`, `:532`). |
| `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | A | Mesmo helper. Preservar as quatro horas e recusa sem procedência (`app/ponto/tests/test_feriado_um_juiz.py:425`, `:586`). |
| `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | A | Vínculo mínimo criado pelo helper, mapa vazio. Preservar os períodos e igualdade PDF/tela (`app/ponto/tests/test_ramo2_heranca_vao.py:75`, `:700`, `:725`). |
| `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | A | Vínculos sem identidade e mapa não vazio com célula somente de DNA. Preservar os três subcasos e igualdade PDF/tela (`app/ponto/tests/test_ramo2_heranca_vao.py:617`, `:630`, `:636`, `:675`). |

Correção comum em `app/ponto/motor_calculo_v2.py:2125`. Reutilizar o padrão de guarda anterior do leitor da ata (`:627`), obtendo `cid = getattr(ec, 'colaborador_id', None)` e retornando `()` se `not cels or not isinstance(cid, int)`. Consultar o mapa usando `(cid, dia)` apenas após a guarda, preservando as verificações de geradora e ata (`:2129`). O contrato do mapa identifica ausência da célula quando falta a chave (`app/escala/models.py:1222`).

Arquivo a tocar para estes cinco casos: **`app/ponto/motor_calculo_v2.py`**. Reexecução e resultado da base [nao verificado].

## 21/12 12:17 · sessao c9e4932a65c3 · INTERVALO-PRE-ASSINALADO-CONTRATO · censo · origem=Code

RESUMO: achado | proximo: parametrizar o par O263 e provar a reversao em banco de teste antes do apply 11/12 | onde: bin/snapshot_o263_comp10.py:40-83, bin/restore_o263_comp10.py:23-56

## BRIEF

ARQUIVOS: `bin/snapshot_o263_comp10.py`, `bin/restore_o263_comp10.py`, `app/ponto/tests/test_reversao_mensal.py` (selo proposto).

TAREFA:

1. Parametrizar o par O263 com `--mes` e `--ano` obrigatórios, caminho da foto por competência e escopo correspondente ao recálculo. Reutilizar `universo_da_competencia`, incluindo colaboradores ainda sem FM. Congelar o alvo na foto e preservar a proteção contra sobrescrita. `bin/snapshot_o263_comp10.py:40-83`, `app/ponto/services/fechamento.py:550-566,749-753`.

2. Desacoplar a foto de `aplicar_09_corte_b.CAMPOS`. Reutilizar a serialização por tipo e `attname` do próprio snapshot para ambas as tabelas, com campos concretos do modelo e exclusões explícitas. Preservar Decimal, JSON, NULL, booleanos, datas e FKs. `app/docs/BACKLOG.md:1845`, `bin/snapshot_o263_comp10.py:42-63`.

3. Cobrir os 28 campos derivados do FM, incluindo `motivos_espelho`, `causa_espelho`, `previsto_em` e `derivado_em`, além de fotografar `atualizado_em`. Registrar identidade e campos administrativos para conferir sua preservação. `app/ponto/services/fechamento.py:1407-1434`, `app/ponto/models.py:403-495`.

4. Restaurar FM existente por `restaurar_fechamento`, com motivo e `retornar_motivo=True`. Passar `derivado_em` explicitamente, inclusive quando NULL. Conferir todos os campos devolvidos e abortar diante de recusa. O contrato existente renova `atualizado_em` na reversão, portanto esse carimbo deve ter expectativa própria no teste. `app/ponto/services/fechamento.py:1698-1756`.

5. Fotografar e repor DiaPago nas versões `motor` e `oraculo`, incluindo linhas de ajuste, procedência, `detalhe`, `furo_apurado` e `lavrado_em`. Preservar o carimbo original na reconstrução e comprovar isso no banco, pois o campo é `auto_now`. `app/ponto/models.py:320-392`, `app/ponto/services/fechamento.py:1495-1532`, `app/ponto/services/dia_pago.py:735-744`.

6. Remover FM nascido após a foto somente no alvo registrado. Substituir as linhas de ambas as versões de DiaPago nesse mesmo alvo, inclusive quando a foto original tinha zero linhas. Executar a volta conjunta em transação atômica. `bin/restore_o263_comp10.py:40-56`.

7. Validar competência, tenant, alvo e identidade das linhas antes da escrita. FM anteriormente fotografado que desapareceu deve produzir recusa explícita, eliminando o `continue` silencioso. `bin/restore_o263_comp10.py:29-50`.

8. Fazer o DRY provar a execução do caminho real de restauração em transação revertida no banco de teste. Conferir igualdade com a foto dentro da transação e igualdade com o estado anterior ao DRY após o rollback. Manter a proteção de ambiente das entradas executáveis e tornar as funções testáveis por importação. `bin/restore_o263_comp10.py:17-18,34-56`, `app/docs/BACKLOG.md:1845`.

9. Entregar o selo verde e o comando executável de snapshot/DRY/restore para cada competência. Conferir o escopo autorizado antes de fotografar e aplicar. `app/ponto/management/commands/recalcular_fechamento.py:77-132`, `app/docs/BACKLOG.md:1845`.

RED:

- Duas competências consecutivas e outro ano, com fotos independentes. Segunda tentativa sobre o mesmo arquivo deve recusar a sobrescrita. `bin/snapshot_o263_comp10.py:40,81-85`.
- FM aberto e aprovado, com valores diferentes em todos os campos derivados. Exercitar JSON preenchido, vazio e NULL, carimbos preenchidos e NULL, preservando aprovação e observação. `app/ponto/models.py:403-508`.
- DiaPago motor e oráculo com valores distintos, ajustes sem data, JSON aninhado, furo nos três estados e carimbo histórico. Comparar campo a campo após consultar novamente o banco. `app/ponto/models.py:320-392`.
- Colaborador sem FM na foto, com FM e DiaPago nascidos durante o recálculo. A reversão deve devolver a ausência original. `bin/snapshot_o263_comp10.py:65-66`, `bin/restore_o263_comp10.py:52-56`.
- Colaborador fora do alvo, outra empresa, outra competência e versão diária distinta das duas alcançadas preservados integralmente. `app/ponto/services/fechamento.py:749-753,1495-1532`.
- Foto incompatível, identidade divergente, FM desaparecido ou recusa da guarda devem abortar sem restauração parcial. `bin/restore_o263_comp10.py:29-50`, `app/ponto/services/fechamento.py:1728-1756`.
- Falha durante a reposição diária deve desfazer também a restauração mensal. DRY e restore efetivo devem exercitar o mesmo caminho. `bin/restore_o263_comp10.py:34-56`.
- Selo de completude confrontando os campos fotografados com os campos concretos do modelo e os campos escritos pelo recálculo, com exclusões declaradas. `app/docs/BACKLOG.md:1845`.

MUTANTES:

- Reintroduzir competência ou alvo fixo. `bin/snapshot_o263_comp10.py:40-41`.
- Voltar à lista `CAMPOS` emprestada ou converter JSON por `str()`. `bin/snapshot_o263_comp10.py:56-58`.
- Retirar qualquer dos quatro campos novos ou omitir `derivado_em` na chamada da reversão. `app/ponto/services/fechamento.py:1431-1434,1738`.
- Fotografar ou restaurar somente motor, perder linha de ajuste, deixar `lavrado_em` renovado. `bin/restore_o263_comp10.py:54-56`, `app/ponto/models.py:386-387`.
- Voltar a `save()` sobre FM aprovado, ignorar recusa ou pular FM desaparecido. `bin/restore_o263_comp10.py:46-50`, `app/ponto/models.py:501-508`.
- Retirar filtro de competência, versão ou alvo na exclusão, retirar atomicidade ou transformar DRY em simples montagem de objetos. `bin/restore_o263_comp10.py:34-56`.
- Permitir sobrescrita da foto. `bin/snapshot_o263_comp10.py:81-83`.

### CENSO

leitores:

- `bin/snapshot_o263_comp10.py:53-66` — leitor do FM, DiaPago motor e ausência original de FM.
- `bin/restore_o263_comp10.py:24-34` — leitor da foto e validador dos IDs.
- `bin/snapshot_relavratura_10_2026.py:25-43` — instrumento anterior, com competência fixa e FK capturada pelo nome do campo.
- `bin/restore_relavratura_10_2026.py:36-60` — instrumento anterior, com resolução da FK pela representação textual.
- `app/ponto/management/commands/lavrar_dias_pagos.py:54-80` — hash do FM por empresa e competência, derivado dos campos concretos.
- `app/folha/export.py:1221-1245` — lê `previsto_em` e `causa_espelho` na prontidão.
- `app/colaboradores/services/calendario.py:398-417` — lê dinheiro diário lavrado.
- `app/folha/porta_export.py:595-615` — conferência entre mensal e diário.

escritores:

- `app/ponto/services/fechamento.py:1186-1199` — cria FM ausente.
- `app/ponto/services/fechamento.py:1378-1434` — grava FM nos ramos `save()` e `update()`.
- `app/ponto/services/fechamento.py:1442-1532` — chama a lavratura diária motor e oráculo.
- `app/ponto/services/dia_pago.py:367-395` — monta dias e ajuste, substituindo as linhas da versão.
- `app/ponto/services/fechamento.py:1698-1756` — escritor existente de reversão mensal, com motivo, guarda e retorno da recusa.
- `bin/restore_o263_comp10.py:40-56` — reversão conjunta existente, incluindo exclusão dos mensais nascidos.
- `bin/restore_relavratura_10_2026.py:66-86` — reversão anterior com exclusão abrangente da competência.

decisoes:

- `app/docs/BACKLOG.md:1845` — a cura registrada exige serialização por tipo, cobertura dos campos novos e round-trip no banco de teste. A tupla do apply da 09 tem escopo próprio.
- `bin/snapshot_o263_comp10.py:42-50,81-85` — escolher o par O263 pela resolução de FK com `attname`, serialização diária existente e proteção da foto.
- `app/ponto/services/fechamento.py:1728-1756` — utilizar a porta de reversão preservando seu contrato de guarda e carimbo de alteração.
- `app/ponto/services/dia_pago.py:735-744` — a reversão diária inclui o carimbo histórico de lavratura.
- `app/ponto/services/fechamento.py:39-53,1920-1932` — a guarda cadastrada na cópia contém somente 09/2026.
- `app/folha/export.py:668-708`, `app/ponto/services/fechamento.py:1832-1838` — consultar os juízes existentes de entrega e tranca para delimitar o ato autorizado.
- `app/ponto/management/commands/recalcular_fechamento.py:110-132` — utilizar a porta mensal existente após a prova da reversão.

leis lidas:

- MENOS-E-MAIS — cura mínima no instrumento existente. `CLAUDE.md:175-180`.
- L-007 — escritor canônico e trilha. `app/docs/LEIS.md:65`.
- L-095 — dinheiro diário lavrado e compartilhado pelos leitores. `app/docs/LEIS.md:115`.
- L-105 — instrumento em pouso próprio. `app/docs/LEIS.md:133`.
- L-113 — recálculo, preservação do TXT anterior e respeito à guarda vigente. `app/docs/LEIS.md:160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.
- L-114 — certificação por casos em banco de teste. `app/docs/LEIS.md:159`.
- FOCO-NO-TXT, item 5 — reversão anterior ao recálculo de 11 e 12, conforme `x_2_aval_foco.txt:7-8` fornecido no pedido.

Round-trip executado, hashes e situação efetiva das empresas em PROD: [nao verificado].

perguntas de lei: 0

## 21/12 12:04 · sessao 8615a1985ca0 · NOTURNO-NAO-APURADO · sonda · origem=Code

RESUMO: achado (DP: 91 linhas, 29 colabs, 7.495,575504 minutos legais) | proximo: conferir col297 em 30/11 e validar HE antes do lançamento | onde: app/docs/CORTES.md:755, app/docs/CORTES.md:766, app/ponto/motor_calculo_v2.py:1089

## (a) Contagem da competência 12/2026

| Categoria | Linhas | Colabs | Minutos legais confirmados | Estimativa não confirmada |
|---|---:|---:|---:|---:|
| DP | 91 | 29 | 7.495,575504 | — |
| ADMIN — BATIDA, L-099 | 22 | 14 | 0 | 219,372312 |
| Excluídos | 2.685 | 296 | 0,502952 | 2.681,482819 |
| **Total** | **2.798** | **317** | **7.496,078456** | **2.900,855131** |

Fonte de todas as contagens: saída fornecida, `app/docs/PROMPTS.md:3992`, `app/docs/LEIS.md:124`, `app/ponto/motor_calculo_v2.py:1089`.

- Cobertura de 21/11 a 20/12/2026 — 603 de 603 apurados. `app/ponto/services/fechamento.py:505`.
- DP — 28 dias de folga e 63 de entrada. Todos da empresa 2. `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`.
- ADMIN — 22 dias com par aberto, destinados à conferência de batidas pela L-099. `app/docs/LEIS.md:124`.

### Excluídos por motivo

| Motivo informado pela sonda | Linhas | Colabs | Minutos legais ou estimados |
|---|---:|---:|---:|
| Fora do alcance do aval 1915 | 2.675 | 287 | 0 |
| D+1: divergência do dia do turno | 1 | 1 | 411,916210 |
| D+1: possível fragmento da véspera | 5 | 5 | 1.126,913741 |
| D+1 + par aberto | 1 | 1 | 178,082773 |
| D+1 + par repetido ou sobreposto | 2 | 2 | 964,570095 |
| Abaixo de 0,01 hora | 1 | 1 | 0,502952 |
| **Total** | **2.685** | **296** | **2.681,985771** |

Fonte de todas as linhas: `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1089`. A geometria dos nove casos D+1 permanece [nao verificado].

## (b) Lista do DP — a conferir

Rubrica **25**, em **horas legais decimais**, com duas casas. O valor resulta de `minutos_legais ÷ 60`, respeitando a redução aplicável. `app/folha/export.py:34`, `app/folha/export.py:461`, `app/ponto/motor_calculo_v2.py:1110`, `app/docs/RELATO.md:13112`.

Formato reconstruído pelo aval da comp 11 em `app/docs/PROMPTS.md:3992`. O anexo x_2 integral está [nao verificado].

Todas as linhas abaixo são da empresa 2, datas de 2026, com fonte em `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766` e `app/ponto/motor_calculo_v2.py:1089`.

**Legenda:** F = folga, E = entrada, P = HE pendente, N = HE não. Durações h:min arredondadas para conferência. A coluna **Valor** contém a quantidade centesimal.

| Colab | Dia | Rubrica | Relógio h:min | Legal h:min | Valor | Caso/HE |
|---|---|---:|---:|---:|---:|---|
| col231 | 17/12 | 25 | 6:00 | 6:00 | 5,99 | F/P |
| col245 | 13/12 | 25 | 1:42 | 1:57 | 1,95 | F/P |
| col245 | 20/12 | 25 | 1:35 | 1:48 | 1,81 | F/P |
| col269 | 15/12 | 25 | 0:15 | 0:15 | 0,25 | F/N |
| col281 | 14/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col297 | 23/11 | 25 | 0:09 | 0:10 | 0,17 | E/P |
| col297 | 26/11 | 25 | 0:06 | 0:06 | 0,11 | E/N |
| col297 | 27/11 | 25 | 0:06 | 0:07 | 0,11 | E/N |
| col297 | 29/11 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| **col297** | **30/11** | **25** | **0:01** | **0:01** | **0,01** | **E/N — conferir** |
| col297 | 03/12 | 25 | 0:02 | 0:02 | 0,04 | E/N |
| col297 | 04/12 | 25 | 0:10 | 0:11 | 0,18 | E/N |
| col297 | 11/12 | 25 | 0:09 | 0:10 | 0,17 | E/P |
| col297 | 14/12 | 25 | 5:06 | 5:50 | 5,83 | F/P |
| col297 | 16/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col327 | 04/12 | 25 | 2:00 | 2:18 | 2,29 | F/P |
| col366 | 24/11 | 25 | 6:00 | 6:00 | 6,00 | F/P |
| col382 | 22/11 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col382 | 24/11 | 25 | 0:05 | 0:05 | 0,09 | E/N |
| col382 | 25/11 | 25 | 0:04 | 0:04 | 0,07 | E/N |
| col382 | 29/11 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col382 | 30/11 | 25 | 0:02 | 0:03 | 0,04 | E/N |
| col382 | 07/12 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col390 | 04/12 | 25 | 0:36 | 0:41 | 0,68 | F/P |
| col390 | 11/12 | 25 | 0:41 | 0:46 | 0,77 | F/P |
| col407 | 17/12 | 25 | 0:38 | 0:38 | 0,63 | F/P |
| col407 | 19/12 | 25 | 0:36 | 0:36 | 0,60 | F/P |
| col489 | 14/12 | 25 | 6:00 | 6:51 | 6,85 | F/P |
| col491 | 21/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 22/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 23/11 | 25 | 0:10 | 0:11 | 0,19 | E/P |
| col491 | 24/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 25/11 | 25 | 0:08 | 0:10 | 0,16 | E/N |
| col491 | 27/11 | 25 | 0:07 | 0:08 | 0,13 | E/N |
| col491 | 28/11 | 25 | 0:09 | 0:11 | 0,18 | E/N |
| col491 | 30/11 | 25 | 0:09 | 0:11 | 0,18 | E/N |
| col491 | 02/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 04/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 05/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 06/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 07/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 09/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 11/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 12/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 13/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 14/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 18/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col491 | 19/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col594 | 12/12 | 25 | 5:59 | 5:59 | 5,99 | F/P |
| col601 | 24/11 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 26/11 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 28/11 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 30/11 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 02/12 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 03/12 | 25 | 3:15 | 3:15 | 3,25 | F/P |
| col601 | 04/12 | 25 | 0:06 | 0:06 | 0,10 | E/N |
| col601 | 06/12 | 25 | 0:07 | 0:07 | 0,11 | E/N |
| col601 | 08/12 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 10/12 | 25 | 0:07 | 0:07 | 0,12 | E/N |
| col601 | 12/12 | 25 | 0:02 | 0:02 | 0,03 | E/N |
| col601 | 14/12 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 16/12 | 25 | 0:07 | 0:07 | 0,12 | E/N |
| col601 | 18/12 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col822 | 04/12 | 25 | 0:56 | 1:04 | 1,07 | F/P |
| col834 | 19/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col841 | 22/11 | 25 | 6:02 | 6:02 | 6,03 | F/P |
| col852 | 18/12 | 25 | 6:05 | 6:05 | 6,08 | F/P |
| col865 | 15/12 | 25 | 0:10 | 0:11 | 0,19 | E/P |
| col923 | 14/12 | 25 | 0:01 | 0:01 | 0,02 | E/P |
| col934 | 23/11 | 25 | 0:25 | 0:25 | 0,41 | E/P |
| col934 | 25/11 | 25 | 0:15 | 0:15 | 0,25 | E/P |
| col934 | 29/11 | 25 | 0:15 | 0:15 | 0,24 | E/P |
| col956 | 15/12 | 25 | 6:56 | 6:56 | 6,93 | F/P |
| col992 | 22/11 | 25 | 0:08 | 0:09 | 0,16 | E/N |
| col992 | 29/11 | 25 | 0:05 | 0:05 | 0,09 | E/N |
| col992 | 01/12 | 25 | 0:35 | 0:40 | 0,67 | E/P |
| col992 | 03/12 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col992 | 04/12 | 25 | 0:08 | 0:09 | 0,15 | E/N |
| col992 | 08/12 | 25 | 0:36 | 0:41 | 0,68 | E/P |
| col992 | 09/12 | 25 | 0:05 | 0:06 | 0,10 | E/N |
| col992 | 10/12 | 25 | 0:09 | 0:10 | 0,17 | E/N |
| col992 | 11/12 | 25 | 0:07 | 0:08 | 0,13 | E/N |
| col992 | 15/12 | 25 | 0:40 | 0:45 | 0,76 | E/P |
| col1026 | 20/12 | 25 | 0:50 | 0:57 | 0,96 | F/P |
| col1031 | 22/11 | 25 | 6:00 | 6:00 | 6,00 | F/P |
| col1031 | 24/11 | 25 | 5:54 | 5:54 | 5,90 | F/P |
| col1038 | 28/11 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col1039 | 22/11 | 25 | 0:06 | 0:06 | 0,10 | F/N |
| col1097 | 17/12 | 25 | 5:59 | 5:59 | 5,99 | F/P |
| col1097 | 19/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col1099 | 19/12 | 25 | 0:03 | 0:03 | 0,05 | F/P |
| **Total** | | | | | **124,92** | |

O total antes dos arredondamentos individuais é 124,926258 horas legais. As 91 linhas trazem `reconferir_he_antes_de_lancar=true`, das quais 41 têm HE pendente. Fonte: saída fornecida, `app/ponto/motor_calculo_v2.py:1089`, `app/folha/export.py:42`.

## (c) ExportacaoDominio

**Não existe para a competência 12/2026**, segundo o registro EXP fornecido.

`existe=false`, `quantidade=0`, `id_empresa=[]`.

Fonte: `app/folha/models.py:75`.

## (d) Conferência das regras de x_3

| Regra | Resultado | Evidência |
|---|---|---|
| Déficit inferior a 1 minuto | **Achado — col297, 30/11** | 0,676076 minuto legal, 0,591567 minuto de relógio, incluído no DP |
| Partido | [nao verificado] | A saída omite o tipo de motor e a geometria do turno |
| D+1 | 9 linhas excluídas | A atribuição efetiva ao dia do turno permanece [nao verificado] |

Fontes: `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:1089`.

**A divergência de corte precisa ser resolvida.** O registro da comp 11 documenta exclusão abaixo de **0,01 hora**, equivalente a 0,6 minuto. Col297 tem 0,011268 hora. Se prevalecer a exclusão de todo déficit inferior a 1 minuto indicada no pedido, essa linha deve sair, restando **90 linhas, 29 colabs e 7.494,899428 minutos legais**. O texto integral de x_3 permanece [nao verificado]. `app/docs/RELATO.md:13115`.

A regra da entrada antecipada alcança turnos que cruzam meia-noite, em 12x36 e Comercial, excluindo Partido. A conferência individual exige os campos de escala e dia do turno. `app/docs/CORTES.md:766`.

Nos excluídos D+1, três linhas também apresentam anomalias de pareamento, devendo passar pela conferência administrativa prevista para esses casos. `app/docs/PROMPTS.md:3992`, `app/docs/LEIS.md:124`.

## 21/12 11:58 · sessao 2f9329b40efc · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: executar RED mensal e medir a trava na sombra antes da juncao | onde: app/ponto/services/fechamento.py:1490

### Entrega gb2

- As quatro famílias FORMA receberam os insumos exigidos. As asserções anteriores foram preservadas, conforme conferência por AST. (`app/ponto/tests/test_calculador_regras.py:171`, `app/ponto/tests/test_o140_furo_lavrado.py:82`, `app/folha/tests/test_porta_do_export.py:504`, `app/ponto/tests/test_feriado_um_juiz.py:935`)
- Os cinco chamadores e o mock adicional foram adequados à assinatura vigente do cartório. (`app/ponto/services/cartorio.py:1279`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1247`)
- A primeira PK cronológica permanece como autoridade do piso de adesão. (`app/ponto/services/cartorio.py:1430`)
- A porta declara `sem_dia_da_jornada` na medição e no carimbo, preservando a contagem de falhas efetivamente medidas. (`app/folha/porta_export.py:600-603,732,823`)

### Bloqueio do mensal

**Há rollback do mensal no caminho da recusa.** O fechamento grava o mensal dentro da transação que a recusa da lavratura manda reverter. (`app/ponto/services/fechamento.py:1104,1405,1487-1491`)

Acrescentei o RED `test_RED_dia_desconhecido_preserva_mensal_e_lavratura_anterior`. Ele exige que o mensal de quatro horas sobreviva e que a lavratura anterior seja preservada. A execução formal desse RED permanece [nao verificado]. (`app/ponto/tests/test_feriado_um_juiz.py:615-631`)

O bloqueio fica registrado para a junção, pois `fechamento.py` está fora dos ARQUIVOS autorizados.

Períodos sem dia, mensais derrubados e pessoas retiradas do TXT nas competências 11 e 12, empresas 2, 3 e 4: [nao verificado].

### Evidências e certificação pendente

| Ensaio | Resultado |
|---|---|
| C2U, corpos atuais executados em memória | Passou (`app/ponto/tests/test_ramo2b_c2u_export.py:24`) |
| C2U, porta restaurada à base | RED por `RecusaDeProcedencia` (`app/folha/porta_export.py:593`) |
| DiaPagoCivil | RED por publicação civil em 06/11 (`app/ponto/tests/test_ramo2b_c2u_export.py:52`) |
| NucleoDiaCivil | Duas falhas comportamentais (`app/ponto/tests/test_e6_oraculo_julga_impar.py:151,207`) |
| NucleoAceitaSemDia | Duas falhas por ausência da recusa (`app/ponto/tests/test_e6_oraculo_julga_impar.py:172,182`) |
| AlimentacaoSemGuarda | Falha por ausência da recusa (`app/ponto/tests/test_e6_oraculo_julga_impar.py:188`) |
| CartorioAdesaoCivil | Divergência no recorte executado em memória. Testemunha completa [nao verificado]. (`app/ponto/tests/test_pisos_adesao_f5.py:134-148`) |
| Catracas | Quatro testes estáticos passaram em ensaio com `SimpleTestCase` substituído por `unittest.TestCase`. (`app/core/tests/test_medida_turno_do_par.py:490,516,546`, `app/ponto/tests/test_contract_no_batida_date.py:428`) |

N e NM foram tentados. O ambiente carece de `django.core`, `django.db` e `django.test`. A certificação formal permanece [nao verificado]. (`app/manage.py:11`, `app/ponto/precedencia.py:43`)

### Mutantes para a sessão

Aplicar isoladamente, restaurando a cura entre os ensaios.

```diff
# CartorioAdesaoCivil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

```diff
# NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

```diff
# NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

```diff
# AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

```diff
# DiaPagoCivil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

### Handback

Os 12 arquivos autorizados estão modificados na cópia, com sintaxe validada e `git diff --check` limpo. Mantive o HEAD `a91a5e5eb9d888fd3df642b7cc17cb97f51cfc56`, respeitando a proibição expressa de commit pelo construtor. A formalização do commit cabe à porta do wrapper. (`bin/codex_pergunta.sh:104-107`)

Mensagem proposta para o commit: [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO gb2: adequa insumos e declara cobertura incompleta

LEI-AKITA: origem=folha/porta_export.py::medir, testemunha=ResultadoMes.dia_da_jornada via dia_pago._dia_de, RED=test_ramo2b_c2u_export, quem-mais-le=lavrar/conferir/calendario/fechamento, juizes novos=0, padrao=fonte unica
```

**Grupo bloqueado para certificação até a verificação da trava do mensal.** (`app/ponto/services/fechamento.py:1490`)

## 21/12 11:51 · sessao 53413f3f5fd8 · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO em banco de teste e Chromium | onde: app/manage.py:11

## Cura entregue na cópia

- A volta preserva empresa, mês e ano em POST comum, HTMX e na lista de HE. (`app/folha/views.py:147-155`, `:278`)
- As duas telas apresentam a ação conforme `estado_da_porta`. O polling atualiza o botão e descarta respostas atrasadas. (`app/folha/views.py:324-357`, `app/templates/folha/_estado_da_porta.html:11-39`)
- O percurso de geração conserva o download, os avisos e a trilha do operador. (`app/folha/views.py:293-322`)

## Censo das dez voltas

| Situação | Destino | Onde |
|---|---|---|
| Sem permissão | Dashboard | `views.py:129` |
| Método inválido | Exportar | `views.py:131` |
| Entrada inválida | Exportar | `views.py:143` |
| Conferência ou recusa | Tripla preservada | `views.py:172` |
| Integração inválida | Tripla preservada | `views.py:179` |
| Sem fechamento | Tripla preservada | `views.py:202` |
| Todos retidos por HE | Lista com volta parametrizada | `views.py:278` |
| Sem eventos | Tripla preservada | `views.py:279` |
| Layout inválido | Tripla preservada | `views.py:283` |
| TXT gerado | Attachment | `views.py:306` |

As guardas de autenticação e empresa inexistente continuam nas linhas 125 e 146 de `app/folha/views.py`.

## RED e mutantes

Os ensaios de origem reproduzem empresa 4, competências 11 e 12/2026, calendário em 21/12, dois cliques humanos e execução do job entre eles. (`app/folha/tests/test_fechamento_para_folha.py:634-778`)

| Mutante solicitado | Asserção que deve detectá-lo |
|---|---|
| Restaurar redirect sem parâmetros | Seletores na volta real. `test_fechamento_para_folha.py:734` |
| Remover polling ou fixar rótulo | Pedido GET e transição para Gerar TXT. `test_fechamento_para_folha.py:748` |
| Disparar POST automaticamente quando pronta | Ausência de POST antes do clique e zero exportações. `test_fechamento_para_folha.py:752-759` |
| Suprimir proteção contra resposta atrasada | Aborto e conservação do novo recorte. `test_fechamento_para_folha.py:407` |

Cobertura adicional das recusas, HE e cinco estados em `app/folha/tests/test_porta_sem_beco.py:99`, `:463`, `app/folha/tests/test_he_retem_so_o_colab.py:312` e `app/folha/tests/test_porta_estado_na_tela.py:33`.

**Validação pendente.** A tentativa de executar a suíte parou na importação de `django.core`. A sintaxe Python e JavaScript foi conferida. RED, verde e mutantes no banco de teste e Chromium permanecem [nao verificado]. (`app/manage.py:11-15`)

## RELATO — invalidação de TXT

Reabrir período atua sobre a tranca, a fila e os fechamentos aprovados. O escritor da invalidação já existe e exige motivo, preservando conteúdo, hash e autoria. Falta a ação administrativa que o invoque e trate a vigência de um TXT invalidado sem substituta. (`app/ponto/services/fechamento.py:1791-1811`, `app/folha/models.py:143-171`, `app/folha/export.py:700-706`)

Respondem L-092, L-113 e O99. (`app/docs/LEIS.md:127`, `:160-161`, `app/docs/BACKLOG.md:1435`)

**Entrega:** diff disponível para o wrapper. Foi necessário adaptar também o mock de `app/folha/tests/test_raiox_dias_deriva.py:68`. O commit único fica a cargo do wrapper, conforme a proibição expressa de `git commit` no brief.

## 21/12 11:51 · sessao 13570c2d405f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: resolver a reversao conjunta 11/12 antes do apply | onde: app/docs/BACKLOG.md:1654,1845

## (a) Rito do mensal

**A porta do recálculo existe. A reversão completa para 11/12 está pendente.** Os dois scripts de reversão fixam a competência 10/2026. `bin/snapshot_relavratura_10_2026.py:25,62`; `bin/restore_relavratura_10_2026.py:32-33`.

| Ordem | Ato | Referência |
|---|---|---|
| 1 | Conferir exportação, tranca e guarda por empresa | `app/ponto/services/fechamento.py:1880-1932` |
| 2 | Fotografar FM e DiaPago das duas competências e provar a reversão | `app/docs/BACKLOG.md:1654,1845` |
| 3 | Executar o recálculo 11, depois 12 | `app/ponto/management/commands/recalcular_fechamento.py:77-132` |
| 4 | Provar preservação por hash e publicar prova de frota | `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24` |
| 5 | Carimbar a conferência e colher PODE-EMITIR | `app/folha/porta_export.py:1367-1407` |

### Snapshot e reversão

Lacunas dos instrumentos existentes:

- **Competência e caminho fixos.** Nenhum parâmetro de mês ou ano nos scripts. O snapshot geral também sobrescreve o JSON de destino. `bin/snapshot_relavratura_10_2026.py:25,62-64`; `bin/restore_relavratura_10_2026.py:31-34`.
- **FM incompleto.** Faltam `motivos_espelho`, `causa_espelho`, `previsto_em` e `derivado_em`. O escritor atual grava os quatro. `app/docs/BACKLOG.md:1845`; `app/ponto/services/fechamento.py:1431-1434`.
- **DiaPago incompleto.** A foto e a volta abrangem `motor`. Desde a comp 10 o recálculo também tenta lavrar `oraculo`. `bin/snapshot_relavratura_10_2026.py:34`; `bin/restore_relavratura_10_2026.py:85-86`; `app/ponto/services/fechamento.py:1495-1532`.
- **Restore pode falhar em FM aprovado.** O script usa `save()`, sujeito à recusa do modelo. Seu DRY apenas monta os objetos diários. `bin/restore_relavratura_10_2026.py:66-81`; `app/ponto/models.py:498-508`.
- O par `snapshot_o263_comp10.py` / `restore_o263_comp10.py` já resolve a FK por `attname` e protege a foto contra sobrescrita, mas tem competência e alvo fixos, além das lacunas de campos do FM e da versão oráculo. `bin/snapshot_o263_comp10.py:40-66,81-83`; `bin/restore_o263_comp10.py:23-27,50-56`.

A reversão mensal tem a seguinte interface existente (`app/ponto/services/fechamento.py:1698-1756`):

```python
restaurar_fechamento(
    cid, mes, 2026, campos_anteriores,
    motivo="Reversao INTERVALO-PRE-ASSINALADO-CONTRATO",
    retornar_motivo=True,
)
```

Essa operação repõe campos de um FM existente, exige motivo, recusa competência na guarda e atualiza o carimbo de alteração. A recuperação do DiaPago e das linhas nascidas continua dependendo da reversão conjunta. `app/ponto/services/fechamento.py:1724-1756`.

**PAREI no snapshot anterior.** Comando completo de snapshot/restore 11/12, parametrizado e com round-trip comprovado, [nao verificado].

### Comandos do recálculo, condicionados à reversão pronta

Conferência seca:

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 12 --ano 2026
```

Se todas as empresas passarem pela conferência de escopo do item (b):

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026 --apply
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 12 --ano 2026 --apply
```

Sem `--empresa`, o escritor percorre a união dos universos das empresas. Havendo empresa protegida, usar `--empresa ID` somente nos alvos liberados. `--colabs` vazio seleciona a competência inteira. `app/ponto/management/commands/recalcular_fechamento.py:77-97,110-132`; `app/ponto/services/fechamento.py:550-566`.

O JSON produzido pelo apply é posterior à escrita e cobre as rubricas do FM. A ausência desse arquivo pode ocorrer mesmo após o recálculo. `app/ponto/management/commands/recalcular_fechamento.py:57-70,117-150`.

## (b) Guarda e hash

**Divergência importante em relação à premissa da pergunta.** A guarda vigente protege as empresas com exportação vigente na competência cadastrada. A cópia contém somente `(9, 2026)` na `GUARDA_COMPETENCIA`. A L-113 permite recalcular competências exportadas sem essa guarda, inclusive trancadas ou pagas. `app/ponto/services/fechamento.py:39-53,700-710,855-857,1920-1932`.

Portanto, para cumprir o corte solicitado, a seleção anterior ao apply precisa consultar:

- `competencia_entregue(empresa_id, mes, ano)` — `app/folha/export.py:668-708`.
- `competencia_trancada(empresa_id, mes, ano)` — `app/ponto/services/fechamento.py:1832-1838`.
- `GUARDA_COMPETENCIA` — `app/ponto/services/fechamento.py:39-53`.

A preservação automática de exportadas/trancadas 11/12 por uma flag específica do recálculo está [nao verificado]. Os estados atuais dessas competências também estão [nao verificado].

**Hash antes/depois:**

- FM por empresa/competência — `lavrar_dias_pagos.Command()._hash_dos_fechamentos(empresa, mes, ano)`. `app/ponto/management/commands/lavrar_dias_pagos.py:54-80`.
- TXT — comparar o `hash_sha256` registrado com `hash_do_txt(conteudo)` e preservar o conjunto de registros. `app/folha/export.py:568-579`; `app/folha/models.py:75-86,143-163`.
- DiaPago — conferir a integridade das linhas das versões motor e oráculo. O hash integral diário reutilizável por competência está [nao verificado]. `bin/snapshot_relavratura_10_2026.py:34-43,66`; `app/ponto/services/fechamento.py:1495-1532`.

Valores dos hashes de PROD: [nao verificado].

## (c) PODE-EMITIR por empresa

Depois do recálculo e da prova de frota, a porta existente para renovar a conferência é:

```bash
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 11 --ano 2026 --origem manual
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 12 --ano 2026 --origem manual
```

O comando mede e lavra o carimbo das empresas ativas. `--empresa ID` restringe a conferência. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:66-94,250-257`.

`estado_da_porta` exige carimbo de hoje, da tentativa vigente concluída, com zero divergência. `app/folha/porta_export.py:1367-1407`.

### Sonda de leitura

Payload para o envelope existente, seguindo a mesma chamada de `classificar_export` usada pelo gerador. Inclui as verificações de fechamento, integração, linhas e layout da porta real. `app/folha/views.py:165-213,255-283`.

```python
from collections import Counter
from colaboradores.models import Empresa
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes
from folha.export import (
    classificar_export, montar_linhas_export,
    validar_layout_dominio, codigo_no_sistema_dominio,
)
from folha.porta_export import estado_da_porta, PRONTA

for mes in (11, 12):
    for emp in Empresa.objects.order_by("pk"):
        try:
            gravados = dict(FechamentoMensal.objects.filter(
                colaborador__empresa=emp, mes=mes, ano=2026,
                status__in=("aberto", "aprovado"),
            ).values_list("colaborador_id", "turnos_abertos"))

            fechs = list(recalcular_fechamento_mes(
                mes, 2026, empresa_id=emp.pk,
                somente_leitura=True, retornar_objeto=True,
            ).values())

            itens = classificar_export(
                emp, mes, 2026, fechamentos=fechs,
                abertos_gravados=gravados,
            )
            entra = sum(i["status"] == "entra" for i in itens)
            fora = Counter(
                i["motivo"] for i in itens if i["status"] == "fora"
            )
            e = estado_da_porta(emp, mes, 2026)
            carimbo = e["carimbo"]
            motivos = []

            if e["codigo"] != PRONTA:
                motivos.append(e["codigo"])
            if not gravados:
                motivos.append("sem_fechamento")

            try:
                codigo_no_sistema_dominio(emp)
                linhas, _ = montar_linhas_export(
                    emp, mes, 2026, itens=itens, fechamentos=fechs,
                )
                if not linhas:
                    motivos.append("sem_eventos")
                if validar_layout_dominio(linhas):
                    motivos.append("layout_invalido")
            except ValueError:
                motivos.append("integracao_ou_montagem")

            print(
                f"PODE-EMITIR emp{emp.pk} {mes:02d}/2026 "
                f"{'SIM' if not motivos else 'NAO'} "
                f"porta={e['codigo']} "
                f"carimbo={carimbo.data_ref if carimbo else '-'} "
                f"universo={len(itens)} entra={entra} "
                f"fica={sum(fora.values())} motivos_fica={dict(fora)} "
                f"impedimentos={motivos}"
            )
        except Exception as exc:
            print(f"PODE-EMITIR emp{emp.pk} {mes:02d}/2026 "
                  f"[nao verificado] erro={type(exc).__name__}")
```

Execução pelo Code em PROD, com o payload salvo por ele:

```bash
bin/sonda_leitura.sh /caminho/sonda_pode_emitir.py
```

O envelope executa `tenant_command shell --schema=juliani` e aceita um único arquivo Python, sem `--sombra` para PROD. `bin/sonda_leitura.sh:56-71,235-240`.

`he_sem_decisao` já integra os motivos retornados pelo juiz real. `app/folha/export.py:1110-1152`.

**PODE-EMITIR 11 e 12 por empresa, contagens e motivos atuais:** [nao verificado]. Sonda acima conferida por leitura do código, execução [nao verificado].

## 21/12 11:48 · sessao 6b16e8930f27 · O121 · leitura · origem=Code

RESUMO: TXT vigente ainda retira portas do admin e impede relavras da célula | proximo: RED do caso de origem e migração dos leitores A | onde: app/ponto/services/veredito_celula.py:266, app/ponto/portas/celula.py:251

## 1. Achados determinantes

- O Resolver dia possui duas respostas. O ramo de horário recusa expressamente a competência entregue. O ramo de veredito do dia segue para seu próprio escritor. `app/ponto/views.py:3583`, `app/ponto/views.py:3615`, `app/ponto/services/veredito_celula.py:266`.
- A guarda de regeneração da célula reúne TXT vigente e holerite publicado do próprio colaborador. `app/folha/export.py:709`, `app/ponto/management/commands/gerar_celulas.py:182`.
- **O Plano de Folgas confirmado já possui uma abertura explícita da guarda nesta cópia.** Passa `apesar_da_lavra=motivo`, regenera a célula e recalcula o mensal. O caminho genérico de lançamento de folga ainda pode conservar a célula antiga. `app/escala/folgas.py:308`, `app/escala/folgas.py:359`, `app/escala/folgas.py:393`, `app/escala/folgas.py:414`, `app/escala/folgas.py:839`.
- Há um cuidado decisivo para o construtor. `apesar_da_lavra` atualmente dispensa a guarda inteira, inclusive sua metade holerite. A autorização da O121 precisa respeitar as três proteções exigidas pelo aval. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:710`, `app/ponto/portas/celula.py:1344`, `app/folha/export.py:733`.
- A geração repetida do TXT já tem escritor próprio. Cada geração guarda conteúdo, hash e autor em um registro distinto. A vigência é determinada pelo registro mais recente. `app/folha/views.py:304`, `app/folha/models.py:127`, `app/folha/models.py:174`.
- Os 959 dias, 239 colaboradores e 0 minuto são os números informados no aval. A lista individual dos 959 dias e a contagem de perdas após o primeiro TXT não vieram no anexo. [nao verificado]

## 2. Predicados que já existem

| Pergunta | Autoridade e comportamento |
|---|---|
| Existe TXT entregue? | `competencia_entregue`, TXT vigente e sem invalidação. `app/folha/export.py:668` |
| O dia pertence a competência entregue? | `competencia_do_dia_entregue`, pela janela da empresa e K6. `app/chamados/services/vigia_fio.py:839` |
| Competência fechada para a célula? | `competencia_fechada_para_celula`, K6 ou holerite publicado. `fontes=True` identifica a autoridade. `app/folha/export.py:709` |
| **Período efetivamente trancado?** | `competencia_trancada`, existência de `PeriodoFechado` com `reaberto_em__isnull=True`. `periodo_trancado` devolve a própria linha. `app/ponto/services/fechamento.py:1823`, `app/ponto/services/fechamento.py:1832` |
| Quem tranca e reabre? | `aprovar_fechamento` chama `trancar_periodo`. `reabrir_periodo` exige permissão e motivo, e grava a reabertura. `app/ponto/views.py:1393`, `app/ponto/views.py:1546`, `app/ponto/services/fechamento.py:1759`, `app/ponto/services/fechamento.py:1791` |
| Holerite publicado da pessoa? | `Holerite` do próprio colaborador, na competência, com `lote__publicado_em__isnull=False`. `app/folha/export.py:733` |
| GUARDA_COMPETENCIA? | `empresas_com_competencia_guardada` e `competencia_guardada_do_dia`. A linha da guarda e a exportação da empresa determinam sua incidência. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1920`, `app/ponto/services/fechamento.py:1984` |

Há ainda a guarda F6 do fechamento individual aprovado/exportado, consultada na escrita de batidas. A situação do mensal e a tranca viva do período são fatos diferentes no código. O RED precisa alcançar também essa guarda. `app/ponto/janelas.py:87`, `app/ponto/registro_batida.py:208`, `app/chamados/services/materializacao.py:928`.

## 3. Censo dos leitores

A classificação abaixo é por **uso efetivo**. Funções compartilhadas aparecem com suas chamadas administrativas, informativas ou automáticas individualizadas. Uma mudança global de K6 ou K9 alcançaria todos esses usos. `app/folha/export.py:668`, `app/folha/export.py:709`.

### A. Porta administrativa que recusa ou deixa de relavrar

| Ato e view | Leitor e recusa atual | Escritor existente para completar o ato |
|---|---|---|
| Resolver dia, validar hora, corrigir, devolver, encerrar silêncio, aprovar justificativa ou materializar saída. `app/ponto/views.py:3559`, `app/ponto/views.py:3596` | `resolver_horario`. “Competência do dia do turno entregue.” `app/ponto/services/veredito_celula.py:249`, `app/ponto/services/veredito_celula.py:266` | Escritores despachados pelo próprio serviço. Validação e materialização da pergunta, registro da batida e recálculo por evento. `app/ponto/services/veredito_celula.py:295`, `app/ponto/services/veredito_celula.py:318`, `app/chamados/services/validacao.py:850`, `app/chamados/services/validacao.py:874` |
| Validar pergunta respondida pela Central e pelo fio. `app/chamados/views.py:534`, `app/chamados/views.py:569`, `app/chamados/services/acoes_disputa.py:27` | `entrega_que_barra_a_validacao` → `_k6_que_barra` → K6. “competencia ... entregue (K6); pergunta ... preservada para Pauta DP”. Veto inicial e reconfirmação após o ato. `app/chamados/services/validacao.py:214`, `app/chamados/services/validacao.py:811`, `app/chamados/services/validacao.py:876`, `app/chamados/services/materializacao.py:877` | `_materializar_uma`, decisão da pergunta, escritor de batida e `recalcular_por_evento`. `app/chamados/services/materializacao.py:2125`, `app/chamados/services/validacao.py:850`, `app/chamados/services/validacao.py:874` |
| Oferta de Validar na Central e no Resolver. `app/chamados/services/fio.py:476`, `app/colaboradores/services/calendario.py:105` | `estado_aplicacao_pergunta` e `carga_da_tarefa` consultam a entrega. O verbo pode desaparecer, mesmo sem POST. `app/chamados/services/materializacao.py:987`, `app/chamados/services/tarefa_do_dia.py:620`, `app/chamados/services/tarefa_do_dia.py:663`, `app/colaboradores/services/calendario.py:120` | Mesma validação da linha anterior. Oferta e escrita precisam concordar. `app/chamados/services/validacao.py:214`, `app/chamados/services/validacao.py:811` |
| Metades de intervalo, inclusive universo das 163, validadas individualmente. `app/chamados/services/acoes_disputa.py:27` | `k6_consulta_a_pergunta`, `_k6_que_barra`, materializador e testemunha da aplicação. `bloqueada_competencia_entregue`. `app/chamados/services/materializacao.py:785`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/materializacao.py:877`, `app/chamados/services/materializacao.py:920`, `app/chamados/services/materializacao.py:2125` | Materialização da unidade da pergunta e recálculo do colaborador. O ramo de estoque/passivo é C. `app/chamados/services/validacao.py:874`, `app/chamados/services/passivo_validado.py:391` |
| Feriado vira dia de trabalho, view `feriado_vira_trabalho_view`. `app/ponto/views.py:3666` | `editar_dia` → `_competencias_exportadas`. “1 dia(s) ... NAO foram editados: competencia LAVRADA por ...”. A view acrescenta “Nao foi possivel tornar ... dia de trabalho”. `app/ponto/portas/celula.py:711`, `app/ponto/portas/celula.py:725`, `app/ponto/views.py:3702` | `editar_dia`, `_o_chao_do_dia_mudou`, julgamento da célula e mensal. `app/ponto/portas/celula.py:663`, `app/ponto/portas/celula.py:480`, `app/ponto/portas/celula.py:543`, `app/ponto/portas/celula.py:568` |
| Alteração individual de vínculo e escala, view `vincular_escala`. `app/colaboradores/views.py:428`, `app/colaboradores/views.py:478` | Alias `_regen` → `regenerar_celulas_vinculo` → `_competencias_exportadas`. “N dia(s) entre ... NAO foram regenerados: competencia LAVRADA por ...”. `app/colaboradores/services/vinculo.py:358`, `app/ponto/portas/celula.py:251`, `app/ponto/portas/celula.py:473` | Regeneração pelo vínculo, reconciliação e efeito mensal. `app/colaboradores/services/vinculo.py:364`, `app/colaboradores/services/vinculo.py:373`, `app/ponto/portas/celula.py:1400` |
| Mesmo ato de vínculo pela régua e pelo chat. `app/escala/views.py:706`, `app/escala/regua_defesa.py:314`, `app/core/views_ia.py:1017`, `app/colaboradores/services/troca_pelo_chat.py:75` | A mesma guarda de regeneração e mensagem precedente. `app/colaboradores/services/vinculo.py:358`, `app/ponto/portas/celula.py:473` | O mesmo escritor do vínculo. `app/colaboradores/services/vinculo.py:199`, `app/colaboradores/services/vinculo.py:373` |
| Aplicar calendário de folgas a um colaborador. `app/colaboradores/views.py:220`, `app/colaboradores/views.py:245` | `gerar_foto_folgas` → `relavrar_celulas_da_foto` → regeneração. A foto de folga pode ser gravada e a célula permanecer velha. A view informa dias materializados. `app/escala/folgas.py:231`, `app/escala/folgas.py:308`, `app/colaboradores/views.py:261` | Relavra da foto e efeito mensal da célula. `app/escala/folgas.py:308`, `app/ponto/portas/celula.py:467`, `app/ponto/portas/celula.py:568` |
| Lançar/aceitar folga pelo ato individual de declaração ou validação da falta. `app/ponto/services/declarar_dia.py:191`, `app/chamados/services/validacao.py:596`, `app/core/intake.py:78` | `lancar_folga` → `relavrar_celulas_da_foto`. Aviso “celula de ... nao foi re-lavrada”. `app/escala/folgas.py:359`, `app/ponto/services/declarar_dia.py:198` | Relavra da foto e recálculo da pessoa. `app/escala/folgas.py:308`, `app/chamados/services/validacao.py:635` |
| Revisão administrativa de par relâmpago, manter/ratificar/restaurar. `app/ponto/views.py:3520`, `app/ponto/views.py:3538` | `competencia_exportada`, verificações da competência original e do alcance da restauração. “Competência entregue. Encaminhe pela Pauta DP.” `app/ponto/services/par_relampago_na_lista.py:16`, `app/ponto/services/par_relampago_na_lista.py:198`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/ponto/services/par_relampago_na_lista.py:339` | A restauração existente regrava o fato e chama `recalcular_na_revisao`, que também precisa deixar passar a pessoa do ato autorizado. Manter e ratificar possuem seus atos de trilha. `app/ponto/registro_batida.py:419`, `app/ponto/services/fechamento.py:2354`, `app/ponto/services/par_relampago_na_lista.py:462`, `app/ponto/services/par_relampago_na_lista.py:512` |
| Julgamento pontual do dia pela cobrança humana. `app/chamados/views_cobrar.py:347`, `app/chamados/services/cobrar_dia.py:41` | Cartório consulta a entrega para conservar o sem-par. A cobrança recebe o resultado do julgamento. `app/ponto/services/cartorio.py:1423`, `app/ponto/services/cartorio.py:1502`, `app/ponto/services/cartorio.py:1674`, `app/chamados/services/cobrar_dia.py:51` | `julgar_celula` pelo toque humano existente, emissão e efeito mensal do dia. `app/ponto/services/cartorio.py:2061`, `app/ponto/services/cartorio.py:2420`, `app/ponto/portas/celula.py:1503` |

**Porta existente para a relavra completa:** `regenerar_em_exportada` resolve o vínculo que cobre o dia, regenera as células, chama `recalcular_fechamento_mes` para um colaborador e `retratar_exportada` para manter a lavratura coerente. É a referência para reutilização neste corte, com a preservação das proteções pedidas. `app/ponto/portas/regen_exportada.py:186`, `app/ponto/portas/regen_exportada.py:279`, `app/ponto/portas/regen_exportada.py:286`, `app/ponto/portas/regen_exportada.py:295`.

### B. Aviso, relatório, testemunha ou registro

| Leitor | Uso preservado |
|---|---|
| `app/folha/views.py:385` | Registro entregue para informar geração anterior. |
| `app/folha/export.py:767` | Comparação do TXT vigente com o gravado. |
| `app/folha/export.py:1119` | Leitura do TXT anterior na classificação de retenção/HE. |
| `app/folha/services/ranking_he.py:89` | Carimbo de competência entregue. |
| `app/folha/porta_export.py:403`, `:405`, `:485`, `:491`, `:513`, `:522` | Alias `_exp_no_escopo`, comparação entre testemunhas do fechamento. |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114` | Pauta do pago contra devido. |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93` | Pauta de folga indefinida em competência entregue. |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:44` | Selo de concordância de leitores. |
| `app/ponto/services/gestao_he.py:479` | Resumo de pendências. |
| `app/ponto/services/esmeril_espelho.py:50` | Janela informativa da lista de competências abertas. |
| `app/escala/services/cadastro_realidade.py:633`, `:666` | Universo e avisos de cadastro. |
| `app/escala/services/previsto_cego.py:143` | Universo de dias sem vínculo. |
| `app/escala/folgas.py:747`, `:834` | Foto do TXT, proteção e Pauta DP da correção. |
| `app/ponto/services/autorizacao_he_periodo.py:118`, `:288`, `:299` | Aviso e pauta do ato de autorização de HE em exportada. |
| `app/ponto/services/fechamento.py:1745` | Restauração registra movimento do gravado exportado. |
| `app/ponto/services/fechamento.py:1899`, `:1917` | Marcos e rótulo de competência. |
| `app/ponto/services/fechamento.py:67` | Contador da guarda. |
| `app/ponto/services/fechamento.py:757`, `:1186` | Recálculo L-113 e aviso DP do gravado exportado. |
| `app/ponto/management/commands/lavrar_status_competencia.py:43` | Entrega como informação para status. |
| `app/chamados/services/vigia_fio.py:833` | Classificação do dono da competência. |
| `app/chamados/services/foto_e4b.py:249`, `:256` | Foto de alcance da entrega. |
| `app/chamados/services/materializacao.py:351`, `:364` | Contador BUG-PAR. |
| `app/chamados/services/fabrica_da_celula.py:233`, `:245` | Leitura e medição de limbo em competência entregue. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:130`, `:170` | Medição do passivo com TXT e guarda. |
| `app/ponto/management/commands/gerar_celulas.py:213`, `:228` | `fonte_da_lavra` e `autoridade_da_lavra`, origem da recusa. |
| `app/escala/services/vigencia_impossivel.py:42` | Diagnóstico de vigência, distinguindo dias lavrados. |
| `app/ponto/management/commands/tripwire_celulas.py:321`, `:349` | Contagem de células exportadas. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:149`, `:376`, `:400`, `:426`, `:923`, `:939`, `:1483`, `:1579` | Auditoria, inclusive aliases `_ce`, `_ce8b` e `_ce_a4`. |
| `app/ponto/management/commands/aplicar_col900.py:64` | Foto para reversão. |
| `app/folha/management/commands/pre_fechamento.py:74` | Marcos da competência no pré-fechamento. |
| `app/ponto/management/commands/diff_calculador.py:100` | Universo protegido para o DIFF. |

A aprovação individual possui um ramo especial para competência entregue, que grava o carimbo de aprovação. É um leitor de entrega que já permite o ato. `app/ponto/services/fechamento.py:1633`, `app/ponto/services/fechamento.py:1639`, `app/ponto/views.py:1541`.

Registros e contratos encontrados na lista inicial do aval:

- `app/core/juizes.py:352`, `app/core/juizes.py:362` — autoridades K6 e K9.
- `app/core/contratos_estruturais.py:364`, `app/core/contratos_estruturais.py:378` — contrato de composição e delegação.
- `app/docs/CORTES.json:791` — registro do nascimento da guarda.

### C. Cron, processamento automático e lote

| Leitor | Alcance que fica |
|---|---|
| `app/chamados/models.py:416` | Perguntas vivas que seguram o encerramento automático. |
| `app/chamados/services/fio.py:1143` | Costura de pergunta e fio terminal. |
| `app/chamados/services/fio.py:1740`, `:1488`, `:1818`, `:1907` | `veto_de_competencia` e usos na cerca, rechaveamento e deduplicação. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:286`, `:505`, `:532` | Backfill de decisões e composição do grupo. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:326` | Migração da data do turno sob veto. |
| `app/chamados/reconciliador.py:943`, `:954`, `:1153`, `:2059` | Alcance e reconciliação automática O261C. |
| `app/chamados/services/rejuncao.py:149`, `app/chamados/services/fio.py:1333` | Consumidores indiretos do alcance do reconciliador. |
| `app/chamados/services/disputa_emissao.py:2150` | Reabertura automática de credor. |
| `app/chamados/services/disputa_emissao.py:1231` | Emissão de pergunta sem-par em competência entregue, para chamadas automáticas. |
| `app/chamados/services/acoes_disputa.py:252` | Emissão para conjunto de órfãos do colaborador. |
| `app/chamados/services/fabrica_da_celula.py:233` | Roteamento automático do limbo. |
| `app/chamados/services/passivo_validado.py:144`, `:391`, `:443`, `:549` | Roteamento, releitura sob trava e materialização do passivo. |
| `app/chamados/services/validacao.py:372`, `:438`, `app/chamados/services/bug_par_103.py:59`, `:76`, `:122` | Estoque BUG-PAR e guarda de materialização. |
| `app/chamados/views_cobrar.py:279`, `:405`, `app/chamados/management/commands/validar_classe_a.py:132` | Validação em lote. |
| `app/chamados/services/tarefa_do_dia.py:662` | Borda especial da carga do apply E4B, `pela_guarda`. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:273`, `:440`, `:507` | Diagnóstico e recorte do backfill. |
| `app/chamados/services/foto_e4b.py:78`, `app/ponto/services/fechamento.py:2300` | Efeito mensal na cerca do lote. |
| `app/chamados/services/cobranca_folha.py:68`, `app/chamados/views_cobrar.py:88`, `:95` | Alias `_muda_a_folha`, filtro de envio de cobrança em massa. |
| `app/ponto/services/ponta_pequena.py:58`, `app/ponto/portas/he.py:397` | Recusa automática de HE. |
| `app/ponto/services/he_pendente_lavrado.py:344` | `competencias_a_lavrar`, recorte cron da competência anterior. |
| `app/ponto/management/commands/lavrar_he_pendente.py:36`, `app/ponto/management/commands/recusar_ponta_pequena.py:58` | Consumidores do recorte anterior. |
| `app/ponto/services/cartorio.py:1314`, `:1487`, `:1634` | K9 na lavra automática fora do vínculo. |
| `app/ponto/services/cartorio.py:1423`, `:1502`, `:1674` | K6 no julgamento automático do sem-par. |
| `app/ponto/services/par_relampago_na_lista.py:247`, `app/ponto/management/commands/lavrar_estoque_par_relampago.py:62` | Classificação e lavratura automática do estoque. |
| `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:114` | Recusa da rederivação em entregue. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:99` | Recusa do comando em entregue. |
| `app/ponto/management/commands/gerar_celulas.py:182`, `:323` | `_competencias_exportadas` para regeneração automática. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82`, `:231` | Dry e apply da correção retroativa. |
| `app/ponto/portas/celula.py:1046`, `:1050` | Barreira da permuta de quatro células. |
| `app/ponto/portas/celula.py:1345`, `app/ponto/management/commands/aplicar_col900.py:188` | Reversão sem autorização explícita de lavra. |
| `app/ponto/services/cadastro_futuro.py:65`, `:95` | Regeneração de cadastro futuro. |
| `app/escala/views.py:611`, `:644`, `app/escala/services/cadastro_tipo.py:325`, `:354`, `app/escala/views_wizard.py:108` | Aplicações de calendário e template à frota. |
| `app/escala/signals.py:73`, `:81`, `:125`, `:132`, `app/core/signals.py:35`, `:43` | Regenerações disparadas por sinais. |
| `app/escala/folgas.py:231`, `:440`, `:461`, `:572`, `app/escala/management/commands/lavrar_foto_folgas.py:170` | Foto, lançamento e migração automáticos das folgas. |
| `app/escala/services/escala_auto_executor.py:107`, `:147`, `app/escala/management/commands/ajustar_escalas_auto.py:32` | Ajuste automático de escala. |
| `app/colaboradores/services/vinculo.py:943`, `:992`, `app/colaboradores/services/feriado_do_posto.py:371` | Regenera frota por alteração de feriado ou município do posto. |
| `app/ponto/management/commands/censo_fase_12x36.py:428` | Chamador em lote do executor de vínculo, inclusive com autor. |
| `app/ponto/management/commands/lavrar_dias_pagos.py:106` | Roteamento conforme exportação. |
| `app/ponto/services/fechamento.py:774`, `:1112`, `:1129`, `:2017`, `:2061`, `app/ponto/services/dia_pago.py:536` | Proteção do gravado, invalidação das projeções e lavratura sob GUARDA_COMPETENCIA. |
| `app/ponto/portas/regen_exportada.py:156` | Restaur

[truncado em 20000 de 40537 caracteres]

## 21/12 11:47 · sessao fefcefb807ba · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar mutantes e suite DN | onde: app/escala/tests/test_razao_sobra_fonte.py:86

## Entrega ga4

- **B1:** cura do anexo x_2 aplicada integralmente. Sobras alinhadas e livres consultam o mesmo mapa julgado por identidade. (`app/escala/utils.py:1965-1990`)
- **C3:** PK 72 publicada uma única vez em 21/11, com sua razão correspondente. Demais asserções preservadas. (`app/escala/tests/test_razao_sobra_fonte.py:151-162`)
- **Catracas:** registros conferidos em memória, com 9 pareadores e 46 derivações. (`app/core/tests/test_medida_turno_do_par.py:133,519-535`)

**BASE/HEAD:** `93dbb012052292daed8153787a307b055886691f`. Alterações entregues na cópia. O commit cabe à sessão, conforme proibição expressa do wrapper. SHA final [nao verificado]. (`bin/codex_pergunta.sh:962-964`)

## 1. RED-CERTO

Comando reproduzível a partir de `app/`. Executar com `BASE=1` e depois com `BASE=0`.

```bash
PYTHONDONTWRITEBYTECODE=1 BASE=1 python3 - <<'PY'
import datetime as dt
import os
import subprocess
import unittest
from types import SimpleNamespace
from chamados.tests.e4_catracas import FONTES_MUTADAS
from ponto.tests.dia_batida_c1_apoio import arvore, executar

if os.environ.get('BASE') == '1':
    FONTES_MUTADAS['escala/utils.py'] = subprocess.check_output([
        'git', 'show',
        '93dbb012052292daed8153787a307b055886691f:app/escala/utils.py'
    ], text=True)

arquivo = 'escala/tests/test_razao_sobra_fonte.py'
ns = {'dt': dt, 'SimpleNamespace': SimpleNamespace,
      'MemoryTestCase': unittest.TestCase}
executar(arquivo, [no for no in arvore(arquivo).body
                  if getattr(no, 'name', '') == 'DiaDaSobraTest'], ns)
suite = unittest.TestSuite(ns['DiaDaSobraTest'](nome) for nome in ( [nao verificado]
    'test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado',
    'test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua',
))
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

**RED observado na base**, nos modos avulso e lote.

```text
B1: AssertionError: Lists differ: [] != ['07:20']
C3: AssertionError: Lists differ: ['2026-11-20'] != ['2026-11-21']

Ran 2 tests
FAILED (failures=4)
```

(`app/escala/tests/test_razao_sobra_fonte.py:119,156`)

**Verde observado na cura.** [nao verificado]

```text
Ran 2 tests in 0.369s
OK
```

O mutante específico de B1 restaura a publicação da sobra alinhada pelo dia do envelope. A substituição em memória pela fonte da base reproduziu os quatro REDs indicados acima. (`app/escala/utils.py:1961-1990`)

## 2. Placar da execução local

| Recorte em memória | Resultado | Onde |
|---|---:|---|
| DiaDaSobraTest | 3 verdes | `app/escala/tests/test_razao_sobra_fonte.py:85` |
| PausaRazaoSobraTest | 1 verde | `app/escala/tests/test_razao_sobra_fonte.py:361` |
| PredicadoSobraNaBordaTest | 5 verdes | `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:425` |
| C1 | 10 verdes | `app/escala/tests/test_dia_batida_c1.py:18` |
| Disputa | 3 verdes | `app/chamados/tests/test_cross_meianoite_nucleo.py:58` |
| Vigia | 1 verde | `app/ponto/tests/test_vigia_pareador_celula.py:17` |
| Catraca de datas | 11 verdes | `app/ponto/tests/test_contract_no_batida_date.py:426` |
| Catraca de derivações | 43 verdes | `app/core/tests/test_medida_turno_do_par.py:465` |

**Pendências da certificação:**

- Suite DN integral pelo Django [nao verificado]. O ambiente retornou `ModuleNotFoundError: No module named 'django.test'`. [nao verificado]
- Ruff [nao verificado]. Retornou `No module named ruff`.
- O teste de setembro da suíte DN também contém uma expectativa de sobra na linha D para batidas separadas por 88 segundos. O resultado dessa fixture com a cura está [nao verificado]. (`app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:48-56,233-246`)

## 3. Mutantes isolados

Os três patches foram gerados contra a fonte final da cópia. Sua execução e certificação pela sessão estão [nao verificado].

**M_disputa**

Testemunha indicada: `DiaDaCobrancaTest.test_entrada_atrasada_e_saida_na_madrugada_resolvem_so_o_plantao`. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -801,6 +801,7 @@
     # o par E22:00 -> S00:30(almoco) como "cross-meia-noite resolvido" num
     # noturno SEM saida real ⇒ chamado_orfao_e_regularizavel devolvia False e
     # o orfao legitimo nunca virava pergunta de regularizacao.
+    from django.utils import timezone as _tz
     from ponto.turnos import _limites_civis_do_turno_aberto, turnos_do_colab
     turnos = turnos_do_colab(colaborador, dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
     if saida_sem_entrada:
@@ -816,8 +817,9 @@
             continue
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
-        if t.cross_meianoite and (t.data_turno == dref
-                                 or (saida_sem_entrada and inicio <= t.saida.timestamp < fim)):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if de != ds and dref in (de, ds):
             return True
     return False
 
```

**M_sobra**

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, PKs 51 e 53. (`app/escala/tests/test_razao_sobra_fonte.py:164-220`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1965,15 +1965,9 @@
     _idx_por_data = {ref - datetime.timedelta(days=_i): _i for _i in range(dias)}
     _sobras = [(loc, True) for loc in _sobras_alinhadas]
     _sobras.extend((loc, False) for loc, ocupado in zip(locs, consumed) if not ocupado)
-    _dias_das_marcas = {}
-    if _sobras:
-        from ponto.turnos import dia_das_batidas
-
-        _dias_das_marcas = dia_das_batidas(colab, _ini_al, ref, batidas_apresentadas=[loc[3] for loc, _ in _sobras],
-                                         dias_julgados=_dias_julgados)
     _sobras_por_linha = {d: [] for d in _idx_por_data}
     for _loc, _alinhada in _sobras:
-        _dia_sobra = _dias_das_marcas[identidade_batida(_loc[3])]
+        _dia_sobra = _loc[0].date()
         _idx = _idx_por_data.get(_dia_sobra)
         if _idx is None:
             continue
```

**M_reconc**

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, subcaso E21h/S08h com janela restrita ao dia D. (`app/escala/tests/test_razao_sobra_fonte.py:222-241`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -2100,7 +2100,6 @@
     # cai no `tipo`. Convergente, nao oscilante: selo `test_a_ata_CURADA_mantem_o_par_fechado`.
     # ------------------------------------------------------------------
     from ponto.motor_calculo_v2 import MotorBase as _MB_rec
-    _linha_da_sobra = {identidade_batida(loc[3]): d for d, sobras in _sobras_por_linha.items() for loc in sobras}
     for _t in _turnos_juiz:
         # (a) o turno esta FECHADO pelo JUIZ, com as duas bordas.
         if _t.aberto or _t.entrada is None or _t.saida is None or _t.data_turno is None:
@@ -2112,6 +2111,9 @@
         if _ixt is None or len(_ptas) < 2:
             continue
         _cl_t = dias_out[_ixt].get('celulas') or []
+        _ix_s = _ixt
+        if getattr(_t, 'cross_meianoite', False):
+            _ix_s = _idx_por_data.get(_t.data_turno + datetime.timedelta(days=1))
         _abs_t = _abs_por_data.get(_t.data_turno) or []
         _bordas = [(_ptas[0], _t.entrada), (_ptas[-1], _t.saida)]
         # (d) CADASTRO QUE NAO DESCREVE O DIA FICA EXATAMENTE COMO ESTA -- L-084, as DUAS pontas a
@@ -2134,9 +2136,8 @@
             _inst_t = timezone.localtime(_batida_t.timestamp)
             if _slot_t >= len(_cl_t):
                 continue
+            _ix_orf = _ixt if _i_borda == 0 else _ix_s
             _id_t = identidade_batida(_batida_t)
-            _dia_orf = _linha_da_sobra.get(_id_t)
-            _ix_orf = _idx_por_data.get(_dia_orf)
             if _ix_orf is None or not dias_out[_ix_orf]['orfas']:
                 continue
             # (b) a celula da ponta esta MISSING -- celula com batida real fica INTACTA.
@@ -2146,6 +2147,7 @@
             # (c) a borda esta DECLARADA orfa daquele dia -- so se move o que a grade jogou fora;
             # nunca se fabrica batida (`ponto/registro_batida.py` segue o chokepoint unico).
             _hhmm_t = _inst_t.strftime('%H:%M')
+            _dia_orf = _t.data_turno + datetime.timedelta(days=_ixt - _ix_orf)
             _lista_orf = _sobras_por_linha[_dia_orf]
             _ocorrencia = next((loc for loc in _lista_orf if identidade_batida(loc[3]) == _id_t), None)
             if _ocorrencia is None:
```

## 4. Censo

| Autoridade ou leitor | Onde |
|---|---|
| Mapa julgado por identidade | `app/ponto/turnos.py:3116-3133` |
| Grade e razões | `app/escala/utils.py:1028-1058,2221-2222,2475-2494` |
| Cobertura parcial | `app/escala/utils.py:1372-1374,2004-2006` |
| Cartório | `app/ponto/services/cartorio.py:818,1629` |
| DiaPago | `app/ponto/services/dia_pago.py:399-428` |
| Disputa e vigia | `app/chamados/services/disputa_emissao.py:786-824`, `app/ponto/services/vigia_pareador_celula.py:84-103` |

## 5. Mensagem para o commit único [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO ga4: sobras no dia julgado

LEI-AKITA: origem=escala/utils.py::montar_grade_prevista_periodo_por_turno, testemunha=ponto/turnos.py::dia_das_batidas, RED=test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado+test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua, quem-mais-le=grade/cobertura parcial/cartorio/dia_pago/disputa/vigia, juizes novos=0, padrao=Single Source of Truth
```

Padrão registrado em `app/docs/GLOSSARIO.md:11`.

Certificação final pelo Code e verificador [nao verificado].

## 21/12 11:46 · sessao 130c7b7aa148 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: registrar o corte com a redacao corrigida e seguir INTERVALO > NOTURNO > TELA | onde: app/docs/PROMPTS.md:4179

**Aval conferido.** O corte Ronald tem autoridade para alterar temporariamente a ORDEM VIVA. [CLAUDE.md:207-211](CLAUDE.md#L207)

### 1. Correções e conferência

- **ATALHO desatualizado:** GERAR-TXT-NAO-FECHA-2112-1140 já está registrado. Sua execução fica adiada pelo item (4) do novo corte. `app/docs/PROMPTS.md:4179`, `app/docs/BACKLOG.md:1411`.
- A prioridade temporária substitui a precedência anterior até o PODE-EMITIR da comp 11. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2027`.
- NOTURNO mantém o limite da e5c, o mesmo `!`, o DIFF 11/12 e a saída pela lista ao DP. `app/docs/PROMPTS.md:4170`, `app/docs/BACKLOG.md:2146`.
- Se INTERVALO pousar sozinha, precisa recompor sua cópia sobre a main e conferir novamente os portões nessa árvore. `app/docs/BACKLOG.md:2937`, `CLAUDE.md:33-34`, `CLAUDE.md:157-173`.
- A tela permanece restrita à fatia 1/2, com geração humana e preservação de empresa e competência. `app/docs/BACKLOG.md:2537`.

### 2. Porta do recálculo

A porta existente é o comando `recalcular_fechamento`, que chama o escritor canônico `recalcular_fechamento_mes`. Para cada competência, 11 e 12 de 2026, usa-se `--mes`, `--ano` e `--apply`. `app/ponto/management/commands/recalcular_fechamento.py:77-97`, `:130-132`.

**Atenção à reversão:** o JSON do próprio comando é gravado depois do recálculo. O corte exige snapshot anterior, abrangendo `FechamentoMensal` e `DiaPago`. `app/ponto/management/commands/recalcular_fechamento.py:117-146`, `app/docs/BACKLOG.md:1654`.

A porta de reversão mensal é `restaurar_fechamento`, com motivo obrigatório. Os scripts existentes de snapshot e restore conjunto são específicos da comp 10 e têm lacunas registradas. A reversão executável completa das comps 11/12 ainda está [nao verificado]. `app/ponto/services/fechamento.py:1698-1753`, `bin/restore_relavratura_10_2026.py:33-86`, `app/docs/BACKLOG.md:1845`.

Valem o hash de preservação da exportada e a prova de frota posterior. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`.

### 3. PODE-EMITIR por empresa

Ler o juiz `folha/export.py::classificar_export`, com a mesma apuração usada pelo gerador. Contar `status=entra` e `status=fora`, agrupando os excluídos por `motivo`, inclusive `he_sem_decisao`. `app/folha/export.py:879-889`, `:1110-1152`, `app/folha/views.py:204-213`.

A liberação efetiva exige também `estado_da_porta=PRONTA`, com carimbo válido da conferência do dia. `app/folha/porta_export.py:1367-1407`.

Contagens atuais por empresa, estado das conferências e situação de exportação das comps 11/12: [nao verificado].

## 21/12 11:44 · sessao 94015d23a7cc · - · - · origem=Ronald (tmux)

**Censo K9 — `competencia_fechada_para_celula`**

O predicado combina TXT vigente e holerite publicado do próprio colaborador. `fontes=True` discrimina ambos. `app/folha/export.py:729-738`.

### A — Atos administrativos

- Alterar vínculo individual, `app/colaboradores/views.py:428,478` → alias `_regen`, `app/colaboradores/services/vinculo.py:352-368`. Mensagem de recusa parcial anexada ao sucesso.
- Vincular calendário individual, `app/colaboradores/views.py:220,252-265` → `app/escala/folgas.py:231,308`. A recusa da regeneração fica sem aviso ao usuário.
- Aceitar resposta de folga, `app/chamados/views.py:534` → `app/chamados/services/acoes_disputa.py:27` → `app/chamados/services/validacao.py:596,809` → `app/ponto/services/declarar_dia.py:191-198`. Grava folga, porém pode informar “celula de ... nao foi re-lavrada”. O mensal é chamado também em `app/chamados/services/validacao.py:635-636`.
- Tornar feriado dia de trabalho, `app/ponto/views.py:3666,3702-3716` → `app/ponto/portas/celula.py:711-725`. Recusa “Nao foi possivel tornar ... dia de trabalho -- ... competencia LAVRADA por ...”.

A regeneração existente usa `app/ponto/portas/celula.py:251,336,467-476`, encaminhando pelo `_o_chao_do_dia_mudou`, que rejulga e agenda mensal por competência em `app/ponto/portas/celula.py:480,543,568-580,1400`.

**Divergência da cópia:** o Plano confirmado já abre a guarda com `apesar_da_lavra=motivo`, inclusive sem TXT e com holerite publicado. `app/escala/views_plano_folgas.py:172-175,245-252`, `app/escala/folgas.py:393-414`. O mensal já é recomposto individualmente em `app/escala/folgas.py:839-845`. Há selo explícito permitindo holerite publicado em `app/escala/tests/test_folga_alcanca_o_dia.py:185-205`, portanto o veto exigido pelo aval precisa ser coberto expressamente.

### B — Avisos e contagens

- `app/ponto/management/commands/gerar_celulas.py:213,228`, composição da mensagem de lavra.
- `app/escala/services/vigencia_impossivel.py:42-48`.
- `app/ponto/management/commands/tripwire_celulas.py:321,349`.
- `app/chamados/management/commands/auditar_invariantes_chamados.py:149,376,400,426,923,939,1483,1579`, incluindo aliases `_ce`, `_ce8b`, `_ce_a4`.
- `app/ponto/management/commands/aplicar_col900.py:64-75`, fotografia de reversão.
- Registro existente em `app/core/juizes.py:355-362`, `app/core/contratos_estruturais.py:363-365`, `app/docs/CORTES.json:791-793`.

### C — Guardas automáticas, comandos e lotes

- Guarda compartilhada, `app/ponto/management/commands/gerar_celulas.py:182`, deve preservar a semântica para esses leitores.
- Regeneração por comando, `app/ponto/management/commands/gerar_celulas.py:323`.
- Correção retroativa, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82,231`.
- Reversão, `app/ponto/portas/celula.py:1345-1347`, consumida por `app/ponto/management/commands/aplicar_col900.py:188`.
- Permuta, `app/ponto/portas/celula.py:1046-1051`, e troca, `app/ponto/portas/celula.py:907`. View chamadora [nao verificado].
- Cartório O66, `app/ponto/services/cartorio.py:1314,1487,1634`.
- Signals de vigência e âncora, `app/escala/signals.py:73,81,125,132`.
- Regeneração futura, `app/ponto/services/cadastro_futuro.py:65,95`.
- Foto de calendário, `app/escala/folgas.py:231,461,572`, incluindo cron `app/escala/management/commands/lavrar_foto_folgas.py:170`.
- Aplicação a todos os vínculos, `app/escala/views.py:611,644-659`.
- Edição de template para frota, `app/escala/services/cadastro_tipo.py:325,354`.
- Ajuste automático, `app/escala/services/escala_auto_executor.py:107,147`.
- Feriado e município do posto, `app/colaboradores/services/vinculo.py:943,992`.
- Passivo com porta explícita, `app/chamados/services/passivo_validado.py:549`, `app/ponto/portas/regen_exportada.py:279-286`.

O autor sozinho não distingue o ato administrativo de lote. `app/ponto/management/commands/censo_fase_12x36.py:428` chama o executor do vínculo com autor.

### Selos a inverter

- `app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68-89,191-208` — ato humano sobre TXT vigente e extensão de alcance.
- `app/ponto/tests/test_kaua_feriado_pela_tela.py:224-237,310-317` — trocar recusa por sucesso, trilha e consequência mensal.
- `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330-351` — vínculo individual exige DNA velho e mensagem de dias recusados.

Preservar o piso dos dias alheios ao ato em `app/escala/tests/test_f3_beco1_cadastro_entrou.py:93-135`. Preservar as guardas por pessoa, fonte, comandos, lotes e reversão em `app/folha/tests/test_k6_fechada_para_celula.py:67-118`, `app/ponto/tests/test_contract_competencia_lavrada.py:61-136`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:530-554`, `app/ponto/tests/test_cadastro_futuro_c4.py:84-90` e `app/ponto/tests/test_porta_celula_dia.py:159-178,226-242`.

A cópia já contém prova de alteração da folga com TXT entregue fora da guarda, recálculo mensal e TXT anterior preservado. `app/escala/tests/test_folga_alcanca_o_dia.py:239-263`. Resultado executado na sombra [nao verificado].

_6193 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
