# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 00:24** · publicado em **21/12/2026 00:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 00:24 · sessao 1f7c5b5791a2 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: aplicar o teto do V3 e voltar ao chat para reduzir ou encerrar | onde: app/ponto/management/commands/gerar_celulas.py:345

## 1. Conferência do V3

O V3 responde aos três pontos da conferencia_m10b, mas o comboio ainda deixa entradas de B1 e ciclos entre Empresas.

| Ponto do x_2 | V3 |
|---|---|
| Quatro entradas adicionais de B1 | Confere. Todas incorporadas. `x_1_aval_v3.txt:2` |
| Pouso isolado proibido | Confere. Pouso único m10+2/2. `x_1_aval_v3.txt:3,5` | [nao verificado]
| B4 | Confere. Lista ao DP e retirada da imputação pelo nome atual. `x_1_aval_v3.txt:2-3` |

### B1 residual que estoura o teto

**Há dois contraexemplos em crons da grade diária, suficientes para reprovar o corte.**

**A. Cron `gerar_celulas` — ciclo Empresa × Empresa.**

O cron das 05:50 percorre colaboradores por PK dentro de um atomic que abrange toda a frota. A m9 passa a adquirir Empresa durante a regeneração de cada colaborador. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`

| Cron | Calendário corrigido pela m10 |
|---|---|
| Adquire Empresa 3 | Adquire Empresa 2 |
| Solicita Empresa 2 pelo colaborador seguinte | Solicita Empresa 3 |
| Espera | Espera |

O ciclo independe de transferência, cobrança viva ou publicador. B2 e B3 corrigidos não o eliminam. `app/folha/export.py:599-618` `app/escala/folgas.py:648-671`

**B. Cron `lavrar_foto_folgas` — ciclo Empresa × vínculo.**

O cron das 05:47 chama `gerar_foto_folgas`, que trava o vínculo antes de relavrar a fotografia, podendo alcançar o suplemento futuro. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:171-177,231-234,308-314`

O calendário m10 possuirá Empresa e aguardará esse vínculo. O cron possui o vínculo e solicita Empresa pela regeneração da m9. `app/escala/folgas.py:667-688` `wt-m9/app/ponto/portas/celula.py:279-290`

### Outras entradas residuais

| Entrada | Evidência |
|---|---|
| Trocar plantão e permutar plantões | Travam colaboradores e células antes de chamar a edição. A edição m9 solicita Empresa posteriormente. `app/ponto/portas/celula.py:872-907,1160-1237` `wt-m9/app/ponto/portas/celula.py:726-736,896-932,1185-1262` |
| Aplicar calendário em lote | Atomic exterior percorre vários vínculos. Corrigir somente `trocar_calendario_de_folga` permite aquisição intercalada de Empresas. `app/escala/views.py:625-655` |
| Correção retroativa de escala | Alcança o suplemento que trava células antes de Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/ponto/services/cadastro_futuro.py:52-66` |
| Reparentar folgas | Alcança a relavra e o suplemento, inclusive por comando próprio e por outro signal. `app/escala/folgas.py:562-575` `app/escala/signals.py:184-206` `app/escala/management/commands/reparentar_folgas.py:22-34` |

Chamadores de produção da troca e permuta [nao verificado]. Incidência efetiva das corridas em produção [nao verificado].

### Ciclo que permanece mesmo corrigindo B2

A aquisição tardia está também nas próprias portas de edição, regeneração autônoma e reversão da m9.

1. A porta lê Empresa 3.
2. A transferência para Empresa 2 confirma antes da primeira trava.
3. A porta adquire Empresa 3.
4. Outro ato adquire Empresa 2 e espera Empresa 3.
5. A primeira porta relê a filiação e solicita Empresa 2.

`app/colaboradores/services/colaborador.py:84-91,152-161` `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Serializar a transferência continua necessário. A mudança da filiação entre seleção e primeira trava exige recompor o ato antes de adquirir outra Empresa fora da ordem.

**Conclusão:** o próprio V3 determina que entrada nova de B1 estoura o teto. Cabe reduzir ou encerrar pela saída existente, com a parte de travas passando inteira para ORDEM-CADASTRO-CELULA. `x_1_aval_v3.txt:4` `app/docs/CORTES.md:922` `app/docs/BACKLOG.md:2217`

## 2. Regressão, lei viva e `!`

**O comboio descrito pode deixar o estado pior que o vivo.** A regeneração viva sem cobrança não adquire Empresa naquele trecho. A m9 introduz essa aquisição, permitindo o ciclo do cron com o calendário corrigido. `app/ponto/portas/celula.py:269-279` `wt-m9/app/ponto/portas/celula.py:279-290`

| Lei | Parecer |
|---|---|
| L-117 | Confere. A precedência foi decidida por corte literal Ronald. `app/docs/LEIS.md:140` `CLAUDE.md:207-211` |
| PARADA 2 | Alterar ordem de travas e releitura no código dispensa `!`. Intervir no dado de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192` |
| PRINCIPIO | Bloqueia o pouso do comboio pelos contraexemplos e pelo PRONTO incompleto. `CLAUDE.md:162-174` | [nao verificado]
| MENOS-E-MAIS | Confere reutilizar a trava existente e encaminhar identidade indeterminada ao DP. `CLAUDE.md:175-180` `app/docs/CORTES.md:922` |
| D1 | Preservar a ausência de trava adicional do Colaborador na regeneração composta sem cobrança. `app/docs/RELATO.md:753` |

### B4

Retirar a imputação pelo nome atual é mudança **no código da m9 e no teste correspondente**. A inferência está em `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`.

A cobertura corrente deve usar exclusivamente a identidade `col<ID>` demonstrável. Uma legada sem titular pode ocasionar uma nova filha identificada referente ao mesmo dia, exigindo triagem pelo DP. O estoque legado continua preservado. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`

O teste m9 que exige reconhecer a legada pelo nome atual precisa ser substituído pela expectativa autorizada no V3. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691`

Quantidade de legadas e eventual repetição factual de dias [nao verificado].

### Saldo F1 do verif_m9

Continua pendente a classificação de `materializar_turnos`. Sua guarda usa os marcos `exportada` e `paga`, podendo permitir backfill numa competência marcada externamente pela K10. É comando avulso sob ordem. `app/ponto/management/commands/materializar_turnos.py:37-48` `app/ponto/services/fechamento.py:1880-1904` `app/config/crons.py:1514`

Cabe conferir esse saldo antes de declarar a migração integral, exigida em `app/docs/BACKLOG.md:2552`. Sua inclusão nas duas fatias do V3 está [nao verificado].

## 3. Textos prontos para registro

As minutas registram a divergência e ficam retidas até a decisão do destino pelo chat, conforme `x_1_aval_v3.txt:7` e `app/docs/CORTES.md:922`.

### (a) BACKLOG — ESTADO

Terceira célula de `app/docs/BACKLOG.md:2552`, com **295 caracteres**, incluindo os dois espaços externos. `bin/backlog_estado.py:22,47-59`

```text
LU2-06 16/11 comp10 emp2/3/4 PAGA (admin,trilha,desfazivel); pouso apos chamados/models.py:364/fio.py:815; tela+sombra 1.134/620. V3: m10+2/2, 1 verif cada, pouso unico; B4 lista DP. B1 novo estoura: reduzir ao teto ou saida (3); parte de travas inteira -> ORDEM-CADASTRO-CELULA. Corte diverge.
```

### (b) CORTES.md

Após `app/docs/CORTES.md:922`, no formato das vizinhas.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V3-2112-0025** | 2026-12-21 00:25 | conferencia diverge: B1 residual e ciclo Empresa; teto estourado; retorna ao chat | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V3-2112-0025 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-V2-2112-0010 (e com ele o COMPETENCIA-M10-OPCAO-A-2012-2120), corrigido pela conferencia_m10b (PAREI do topo, 00:16; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10b/r.md). Resposta: (a). Motivo: ordem de trava e global; pousar metade cria espera circular nova (conferencia_m10b item 2), entao nada dela pousa sozinho. Segue a decisao da lei: COMPETENCIA-PAGA-UM-JUIZ: a obra adquire a Empresa antes de vinculo e celula, com releitura, em TODAS as entradas que a conferencia achou; a ordenacao dos Colaboradores por PK fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as entradas prontas. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10 (1/2): B1 nas 6 entradas (5 origens + reabrir) e nas 4 novas (declarar folga, desfazer ajuste da ESCALA-AUTO, suplemento futuro do executor de vinculo, signals de vigencia e ancora), e tira a imputacao da legada pelo nome atual. So construida e certificada na copia. Fatia 2/2: B2 transferencia, B3 publicador, B5 abandono e os 3 caminhos (feriado do posto, municipio do posto, feriado por signal). As duas pousam juntas, em comboio, num pouso so. B4: as legadas sem titular vao a lista do DP (CORTES.md:922), sem fatia. Teto da obra, reescrito: estas duas fatias, 1 volta de verificador cada. Se o verificador de qualquer uma achar entrada nova de B1, o teto estourou: o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3) da ENTRADA-COM-APETITE-V2-2012-1905, e a parte de travas passa inteira para a ORDEM-CADASTRO-CELULA. PROIBIDO: lei nova; pousar m10 sem a 2/2; ordenar Colaboradores alem das entradas; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 e 2/2 com RED de cada entrada; um pouso em comboio; lista do DP com as legadas sem titular; teto no contrato e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia 2/2

Inserção proposta após `app/docs/BACKLOG.md:3377`, antes de RECALCULO-APAGA-APROVACAO. Nome canônico conforme `CLAUDE.md:169` e `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal | COMPETENCIA-M10-OPCAO-A-V3-2112-0025; 1 volta de verificador; B1 novo estoura: reduzir ao que cabe ou saida (3), travas inteiras para ORDEM-CADASTRO-CELULA | RETIDA: conferencia diverge, teto estourado; aguarda corte; pouso unico m10+2/2 se mantido | 21/12 | [nao verificado]
```

**RELATO**, para cumprir o registro do teto exigido em `app/docs/CORTES.md:922`.

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V3: 2 fatias, 1 volta de verificador cada, pouso unico. Conferencia diverge: cron gerar_celulas (gerar_celulas.py:321,345) e cron lavrar_foto_folgas (folgas.py:174,231) deixam B1 residual. Teto estourado: reduzir ao que cabe ou saida (3); parte de travas inteira para ORDEM-CADASTRO-CELULA; B4 lista DP. Retorna ao chat. [nao verificado]
```

### (d) Lista do DP

Comando específico de inventário das legadas sem titular [nao verificado].

A menor saída existente é reutilizar as consultas da pauta, em leitura:

1. Selecionar todas as cabeças não canceladas, inclusive feitas, com `ancora_tipo='competencia'`, `pai__isnull=True` e as marcas `[FOLGA NAO DEFINIDA - EXPORTADA]` ou `[FOLGA NAO DEFINIDA - PAGA FORA DO SISTEMA]`. `app/pautas/models.py:60-64` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-126` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-30,145-148`
2. Reutilizar `cabeca.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-162`
3. Selecionar os itens sem `col<ID>` explícito e sem outra prova de identidade histórica. Usar a separação dos itens e dias já presente no comando. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:157-162`
4. Entregar PK da cabeça, PK da filha, âncora, criação e texto/dias ao DP. `app/pautas/models.py:83-104`

O `--dry` existente mede o beco corrente e mostra o texto que seria pautado. A consulta das pautas existentes é necessária para inventariar o estoque histórico. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

Lista efetiva e cardinalidade [nao verificado].

## 4. Brief do construtor_m10

**Despacho retido pelo teto estourado.** A minuta abaixo documenta o contrato solicitado das dez entradas, condicionado à decisão sobre o destino da obra. `x_1_aval_v3.txt:4,7`

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`.

Prova obtida em leitura:

```text
$ git -C /home/ronald/wt-codex-competencia-paga-um-juiz-195854 rev-parse HEAD
f309e69d14c3995d5860419b4f8980311a88d729
```

Coincide com o commit registrado em `app/docs/RELATO.md:812`. A worktree será referenciada como `wt-m9` neste laudo.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:199-277,352-366,478-493,608-780,1033-1071,1157-1177`
- `app/escala/services/cadastro_tipo.py:334-388`
- `app/ponto/services/declarar_dia.py:179-211`
- `app/escala/services/escala_auto_executor.py:118-153`
- `app/escala/signals.py:19-134`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/folha/export.py:599-665`
- `wt-m9/app/ponto/portas/celula.py:272-293`
- `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691,1035-1236`

DECISOES:

- Adquirir o conjunto completo de Empresas em PK crescente, na origem do atomic composto, antes das travas de vínculo e célula. Reutilizar `travar_entrega`. `app/folha/export.py:599-665`
- Reler filiações, alcance e objetos. Se o conjunto mudou, recompor o atomic antes da primeira escrita. `wt-m9/app/ponto/portas/celula.py:279-293`
- Cobrir os dois signals na origem da gravação, antes do UPDATE que precede o `post_save`. `app/escala/signals.py:19-35,87-134`
- Preservar D1, K9/K10 e o sentinela E2. `app/docs/RELATO.md:753,812` `wt-m9/app/folha/export.py:728-739`
- Deduplicar filhas correntes pela identidade estável, mantendo a cobertura e a idempotência. Encaminhar a identidade legada indeterminada à lista do DP. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- Respeitar o teto e o escopo literal do corte. `x_1_aval_v3.txt:4-5`

perguntas de lei: 0

### RED de cada entrada

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário | Trava de vínculo/célula antes de Empresa. Exercitar calendário multiempresa. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE antes de Empresa. Exercitar também o atomic da aplicação em lote. `app/colaboradores/services/vinculo.py:488-493` `app/escala/views.py:642-655` |
| R3 — fechar vigência | UPDATE em lote precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R4 — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R5 — restaurar snapshot | Trava vínculos/células antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| R6 — propagar template | Aquisição durante o percurso, inclusive titulares com células futuras e vinculados encerrados. `app/escala/services/cadastro_tipo.py:342-372` |
| R7 — declarar folga | Trava Colaborador antes da relavra. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:353-360` |
| R8 — desfazer ESCALA-AUTO | Ramo de remoção do vínculo futuro trava vínculo/célula antes de Empresa. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177` |
| R9 — executor de vínculo | Os fechamentos anteriores ficam sem alvos e o suplemento futuro ainda recebe célula sob trava antes de Empresa. `app/colaboradores/services/vinculo.py:244-249,271-277,355-366` |
| R10a/b — signals de vigência e âncora | Exercitar separadamente os dois `post_save` dentro do ato que grava o vínculo. `app/escala/signals.py:34-83,86-134` |
| R11 — imputação pelo nome | Nome reutilizado por terceiro, renomeação e homônimo. Exigir cobertura corrente, idempotência por ID e fotografia das legadas intacta. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178` |

Os REDs de concorrência devem usar PIDs distintos, barreiras determinísticas e `pg_blocking_pids`, reutilizando o molde da m9. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`

Além dos REDs acima, os dois crons demonstrados no item 1 impedem despachar o contrato como fechado. `app/config/crons.py:466-467`

### Mutantes

- Omitir individualmente a antecipação em R1–R10, inclusive cada signal. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou uma por vez durante a iteração.
- Suprimir a releitura ou adquirir Empresa recém-descoberta depois das travas inferiores.
- Restaurar a imputação legada por nome atual.
- Reintroduzir a trava adicional de Colaborador sem cobrança viva, pelo mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1503-1506` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178`

Preservar o selo E2 de dois callbacks, sentinela da Empresa correta e teto de quatro consultas. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py+vinculo.py+cadastro_tipo.py+declarar_dia.py+escala_auto_executor.py+escala/signals.py+pauta_folga_nao_definida_exportada.py, testemunha=travar_entrega+K9/K10+identidade col<ID>, RED=R1-R11, quem-mais-le=cadastro_futuro.py+celula.py, juizes novos=0, padrao=juiz unico
```

Padrão cadastrado em `app/docs/GLOSSARIO.md:12`. Formato obrigatório em `CLAUDE.md:59-64`.

### Paralelismo da 2/2

**Construção em série na mesma worktree**, caso o novo corte mantenha o comboio. As fatias cruzam `vinculo.py`, `celula.py` e as respectivas guardas. A regra de arquivos em comum determina um construtor por vez. `app/docs/PISTA.md:48-54` `app/docs/CORTES.md:704,709`

A leitura e preparação do brief da 2/2 podem ocorrer em paralelo. A construção seria sobre o commit da m10 certificada, seguida da certificação da árvore conjunta e de um único pouso. `CLAUDE.md:162-174` `x_1_aval_v3.txt:3` [nao verificado]

Resultados dos REDs, mutantes e suíte conjunta [nao verificado]. [nao verificado]

---

Conferência somente em leitura. A identidade Git do vivo pelo hash informado está [nao verificado], pois a cópia fornecida não possui metadados Git acessíveis. O HEAD da m9 foi comprovado.

Na exploração houve uma janela solicitada ao `sed` de 170 linhas, com exibição limitada a 120, em `app/escala/folgas.py:260-429`, sem justificativa prévia. Nenhum arquivo foi alterado.

## 21/12 00:24 · sessao 4c0c03801bae · - · - · origem=Ronald (tmux)

**Diverge por entrada residual de B1.** O cron `gerar_celulas` percorre os colaboradores por PK dentro de uma transação única. Na m9, cada regeneração adquire a respectiva Empresa. Pode adquirir E3 antes de E2 e entrar em espera circular com o calendário m10, que adquire E2 antes de E3. `app/ponto/management/commands/gerar_celulas.py:306-352`, `app/config/crons.py:467`, wt-m9 `app/ponto/portas/celula.py:272-293`. Isso aciona o teto do V3. Incidência em produção [nao verificado].

- **Leis:** zero lei nova, conforme L-117 e o corte literal Ronald. Alterações de ordem e releitura dispensam `!`. O ciclo residual impede pouso pelo PRINCIPIO. `app/docs/LEIS.md:140`, `CLAUDE.md:162-192,207-211`.
- **B4:** retirar somente a associação pelo nome atual, preservando deduplicação pela chave `col<ID>`. Emitir os dias correntes sem cobertura por ID explícito, com segunda execução idempotente. A identidade histórica indeterminada segue ao DP. Pode haver trabalho administrativo adicional quando a legada e a nova filha dizem respeito à mesma pessoa e dia. Preservar os registros antigos integralmente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`, wt-m9 mesmo arquivo `:145-203`. Alterar o teste m9 que exige reconhecer o dia antigo pelo nome (`app/folha/tests/test_consumidores_competencia_paga.py:672-690` da wt).
- **Lista DP:** consulta existente `Pauta.objects.nao_canceladas()` por âncora de competência e pelas duas marcas da m9, seguida de `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. Enumerar todas as cabeças e itens sem ID expresso, inclusive feitos. Campos disponíveis `app/pautas/models.py:60-64,83-104`. O `--dry` gera o beco corrente e a tela DP limita resultados. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`, wt-m9 mesmo arquivo `:145-162`, `app/pautas/views.py:29-68`. Comando dedicado ao inventário [nao verificado].
- **F1:** `materializar_turnos` permanece uma lacuna semântica do novo cadastro K10. O mesmo comando já permite a escrita no vivo quando inexiste TXT ou holerite publicado. É avulso sob ordem, mas sua classificação deve respeitar a obrigação de migração integral. `app/ponto/management/commands/materializar_turnos.py:37-48`, `app/config/crons.py:1514`, `app/docs/BACKLOG.md:2552`, `app/docs/CORTES.md:652`.

HEAD da worktree real m9 confirmado por `git rev-parse HEAD`, `f309e69d14c3995d5860419b4f8980311a88d729`, também registrado em `app/docs/RELATO.md:812`.

## 21/12 00:22 · sessao 39755979bc2c · - · - · origem=Ronald (tmux)

**Diverge.** O V3 acolhe os três apontamentos do x_2, porém seu comboio deixa entradas adicionais:

- Cron `gerar_celulas`, diário às 05:50. Percorre colaboradores por PK dentro do mesmo atomic, podendo adquirir E3 antes de E2, enquanto a m10 possui E2 e espera E3. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`
- Cron `lavrar_foto_folgas`, diário às 05:47. Adquire vínculo antes da regeneração, enquanto o calendário corrigido adquire Empresa antes do vínculo. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:175-177,231-234,308-314` `wt-m9/app/ponto/portas/celula.py:279-290`
- `trocar_plantao` e `permutar_plantoes` adquirem colaboradores e células antes de pedir Empresa pela edição, criando ciclo com edição autônoma. `app/ponto/portas/celula.py:872,886,907,1160,1180,1237` `wt-m9/app/ponto/portas/celula.py:726-736,896,910,932,1185,1205,1262`. Chamadores em produção [nao verificado].
- Aplicação de calendário em lote compõe várias trocas dentro de um atomic. A correção por vínculo isolado deixa aquisição intercalada de Empresas. `app/escala/views.py:611,625,642-655`
- Correção retroativa e reparentar folgas chegam ao suplemento futuro sem antecipar Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/escala/folgas.py:562-575` `app/escala/management/commands/reparentar_folgas.py:22-34` `app/ponto/services/cadastro_futuro.py:52-66`

Serializar a transferência em B2 também exige tratar a janela em que uma porta lê E3, a transferência para E2 confirma, a porta adquire E3 e depois tenta E2. A edição, regeneração autônoma e reversão da m9 têm essa aquisição tardia. `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Os dois crons constituem regressões estruturais suficientes para bloquear o comboio e estourar o teto. Incidência em produção [nao verificado].

Dieta de leitura: houve uma chamada `sed -n '260,429p' app/escala/folgas.py | head -n 120`, com 120 linhas apresentadas, embora o intervalo solicitado ao `sed` excedesse o limite. Nenhum arquivo alterado.

## 21/12 00:21 · sessao c4a3e61bf9d3 · - · - · origem=Ronald (tmux)

Minutas e referências enviadas ao agente principal.

- HEAD da m9 confirmado como `f309e69d14c3995d5860419b4f8980311a88d729`, coincidente com `app/docs/RELATO.md:812`.
- Identidade Git da cópia viva [nao verificado].
- ESTADO proposto com 295 caracteres, incluindo a divergência e espaços externos. `bin/backlog_estado.py:22,47-59`
- Fatia 2/2 retida, com nome canônico, após `app/docs/BACKLOG.md:3377`.
- Construção em série na worktree da obra, condicionada ao novo corte. `app/docs/CORTES.md:704,709` `app/docs/PISTA.md:48-54`

Nenhum arquivo alterado.

## 21/12 00:15 · sessao ec75d14ec6f7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat para fechar o alcance residual de B1 e condicionar o pouso das fatias | onde: app/ponto/services/cadastro_futuro.py:32

## 1. Alcance do corte V2

O V2 corrige a omissão do reabrir vigência e explicita o destino dos cinco bloqueios da m9. A divisão é auditável, mas ainda deixa inversões de trava fora das bordas nomeadas. `app/docs/RELATO.md:2` `app/ponto/services/cadastro_futuro.py:30-33`

### As cinco famílias

| Origem | Conferência no vivo |
|---|---|
| Salvar calendário | Trava vínculo e célula antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário | Grava vínculo antes da sincronização. `app/colaboradores/services/vinculo.py:488-493` |
| Fechar vigência | UPDATE anterior à regeneração. `app/colaboradores/services/vinculo.py:668-692` |
| Reabrir vigência | **Confere.** `reabrir_vigencia_impossivel` pertence à mesma família do fechamento. `app/colaboradores/services/vinculo.py:702,757-780` |
| Restaurar snapshot | Trava vínculo e célula antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | Percorre vínculos, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

### B1 fora da m10

Os três caminhos destinados à fatia seguinte têm inversões demonstráveis.

| Caminho | Evidência no vivo |
|---|---|
| Feriado do posto | Grava vínculo e alcança regeneração futura. `app/colaboradores/services/feriado_do_posto.py:364-372` `app/colaboradores/services/vinculo.py:928-952` |
| Município do posto | Ato composto percorre vínculos em ordem de colaborador. `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998` |
| Feriado por signal | Seleciona células sob trava antes de entrar na regeneração. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` |

O terceiro caminho reproduz a família do B1 diretamente. Na m9, a regeneração pede Empresa enquanto a edição pode possuir Empresa e esperar célula. `wt-m9/app/ponto/portas/celula.py:279-293,726-761`

**Há ainda outras bordas fora das cinco famílias e dos três caminhos:**

- Declaração de folga adquire Colaborador antes de alcançar a regeneração, permitindo ciclo Empresa × Colaborador. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360`
- Desfazer ajuste da ESCALA-AUTO pode travar célula antes da regeneração. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177`
- O executor de vínculo pode chegar ao suplemento futuro mesmo quando o fechamento anterior não encontra alvos. Precisa entrar no censo de origens. `app/colaboradores/services/vinculo.py:198-205,244-249,271-277,355-366`
- Os signals de vigência e âncora também precisam ser classificados. `app/escala/signals.py:34-83,86-134`

Logo, a exaustividade das origens de B1 **diverge**. A incidência efetiva em produção está [nao verificado].

## 2. Divisão e possibilidade de pouso [nao verificado]

| Bloqueio | Parecer |
|---|---|
| B1 | Cabe uma m10 auditável pelas seis entradas nomeadas. Restam as bordas acima. `app/docs/RELATO.md:2` |
| B2 | A antecipação de Empresa preserva a possibilidade de transferência depois da releitura, porque a transferência escreve sob trava de Colaborador. `app/colaboradores/services/colaborador.py:84-91,152-161` |
| B3 | Permanece a aquisição tardia de Empresas pelo publicador da m9. `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147` |
| B4 | A lista ao DP é saída existente. A inferência automática pelo nome atual ainda constitui defeito estrutural na m9. `app/docs/CORTES.md:922` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178` |
| B5 | Continua possível consultar K10 pela empresa da seleção anterior. `wt-m9/app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

### A m10 pode piorar o estado?

**Sim, existe um contraexemplo estrutural.** Considere a antecipação das Empresas 2 e 3 em ordem crescente.

1. O calendário m10 possui E2 e espera E3.
2. O publicador m9 possui E3 pela seleção inicial. [nao verificado]
3. Após reler um titular transferido para E2, o publicador solicita E2. [nao verificado]
4. Forma-se espera circular entre Empresas.

O novo encontro decorre da antecipação multiempresa e da aquisição tardia do publicador. `app/escala/folgas.py:667-688` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:139-145`

Existe situação equivalente entre template e município do posto, cuja ordem de percurso ainda pode produzir aquisição decrescente de Empresas. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/vinculo.py:989-998`

Além disso, o publicador **vivo** carimba o lote diretamente no atomic final. A m9 introduz as travas responsáveis por B3. Portanto, pousar a candidata m9+m10 levaria essa regressão ao vivo. `app/holerite/management/commands/processar_lote_holerite.py:124-131` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147`

**Parecer de pouso:** a m10 pode ser construída e certificada como candidata em sua worktree, após o acerto do corte. O pouso isolado está bloqueado pelo PRINCIPIO. `CLAUDE.md:162-170` [nao verificado]

### B4 e a saída existente

O item (3) da ENTRADA-COM-APETITE-V2-2012-1905 diz literalmente:

> CABE NA ORIGEM? vira CABE EM SAIDA QUE JA EXISTE?: lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.

`app/docs/CORTES.md:922`

A saída administrativa está autorizada. Para concluir B4, é preciso demonstrar que as legadas encaminhadas ao DP ficam livres da imputação automática por nome atual e que a cobertura da pauta é preservada. A lista isolada ainda permite os contraexemplos da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178`

## 3. Lei viva e necessidade de `!`

- **L-117:** confere. O corte Ronald resolve literalmente a precedência entre as obras. Zero lei nova necessária. `app/docs/LEIS.md:140` `CLAUDE.md:207-211`
- **PARADA 2:** a antecipação de travas no código dispensa `!`. Alteração de dados de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192`
- **PRINCIPIO:** bloqueia pouso com regressão, bug provado no caminho ou PRONTO incompleto. Os contraexemplos acima impedem o pouso isolado. `CLAUDE.md:162-174` [nao verificado]
- **MENOS-E-MAIS:** confere reutilizar a trava existente e encaminhar a identidade histórica indeterminada ao DP. `CLAUDE.md:175-180` `app/folha/export.py:599-665`
- **D1:** preservar a ausência de trava adicional de Colaborador na regeneração sem cobrança viva. A decisão está no RELATO vivo em `:753`. `app/docs/RELATO.md:753`

A intervenção da m10 deve mudar a ordem de aquisição e a releitura dos objetos, preservando as escritas de vínculo já existentes. `app/colaboradores/services/vinculo.py:488-493,668-692,757-780` `CLAUDE.md:189-192`

## 4. Textos prontos para registro

Minutas para registrar a divergência e, após o acerto, liberar a construção. `CLAUDE.md:204-225` `app/docs/RELATO.md:2`

### (a) BACKLOG — célula ESTADO

`app/docs/BACKLOG.md:2552`. **295 caracteres**, contando os dois espaços externos. A célula é a terceira, conforme `bin/backlog_estado.py:47-59`.

```text
LU2-06 16/11: comp 10 emp2/3/4 PAGA (admin, trilha, desfazivel). Pouso apos espinha chamados/models.py:364 e fio.py:815; tela+sombra 1.134/620. V2: m10 B1 e fatia 2/2, 1 volta de verificador cada. Estourou: reduzir ao que cabe ou saida item (3). B4 lista DP. Aguarda acerto; sem pouso isolado.
```

### (b) CORTES.md

Linha seguinte a `app/docs/CORTES.md:922`, no formato de `:394-395`, com o literal do x_1 e resultado desta conferência.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V2-2112-0010** | 2026-12-21 00:10 | conferencia diverge: B1 residual e risco de pouso isolado; aguarda acerto e reconferencia | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V2-2112-0010 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-2012-2120, corrigido pela conferencia_m10 (PAREI do topo, 21:30; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10/r.md). Resposta: (b), em pedacos auditaveis. Segue (A) da lei: COMPETENCIA-PAGA-UM-JUIZ: a COMPETENCIA-PAGA-UM-JUIZ antecipa so a aquisicao da Empresa antes de vinculo e celula, com releitura; a ordenacao integral dos Colaboradores fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as bordas prontas e nao as refaz. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10: so o B1 (espera circular) nas 5 origens do contrato_m10 mais o reabrir vigencia (vinculo.py:757-780, mesma familia do fechar). Teto: 1 volta de verificador. Fatia seguinte (k/N, propria): B2 transferencia, B3 publicador e B5 abandono nas bordas que a conferencia achou, e os 3 caminhos sem resposta (feriado do posto, municipio do posto, feriado por signal), cobertos ou excluidos com fundamento. Teto: 1 volta de verificador. O B4 (identidade legada sem titular) e caso de saida que ja existe: as legadas sem titular vao a lista do DP (ENTRADA-COM-APETITE-V2-2012-1905 item 3), sem fatia. Estourado qualquer teto, o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3). PROIBIDO: lei nova; ordenar Colaboradores alem das origens; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 com RED de cada origem e do reabrir; fatia seguinte registrada com os tetos; lista do DP com as legadas sem titular; tetos no contrato da obra e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia seguinte

Proponho **2/2** para as duas fatias deste corte. Nome canônico na primeira coluna e numeração na descrição, conforme `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal cobertos ou excluidos com fundamento; conferir B1 residual das demais origens | COMPETENCIA-M10-OPCAO-A-V2-2112-0010; teto 1 volta de verificador; estourado, reduzir ao que cabe ou saida item (3) | REGISTRADA, aguarda m10 e acerto do alcance; pouso condicionado a certificacao das bordas | 21/12 | [nao verificado]
```

Inserir junto às linhas de fatias em `app/docs/BACKLOG.md:3373-3377`, mantendo o mesmo identificador na raia PRODUTO. A execução vem depois da m10 e antes de liberar a ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:9,2217`

### (d) Lista ao DP

Reutilizar as consultas existentes da pauta:

- Seleção de cabeças não canceladas por competência, âncora e marcador. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140`
- Seleção das filhas pela consulta `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`, considerando as duas marcas da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-162`

Percorrer todas as cabeças pertinentes, inclusive feitas, e encaminhar os itens legados sem `col<ID>` e sem titular demonstrável. Campos da lista: PK da cabeça, PK da filha, âncora, criação, texto e dias. `app/pautas/models.py:60-64,83-104`

O `--dry` atual inventaria o beco corrente e não todas as legadas. Comando específico de inventário B4 [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

A lista efetiva e sua cardinalidade estão [nao verificado].

### RELATO

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V2 divide m10 B1 e fatia 2/2, cada qual com teto de 1 volta de verificador; B4 lista DP. Conferencia diverge por B1 residual e interacao com B3. Retorna ao chat para acerto do alcance e condicao de pouso. [nao verificado]
```

`app/docs/CORTES.md:922` `app/docs/RELATO.md:2`

## 5. Brief do construtor_m10

**Despacho condicionado à reconferência verde do corte.** `CLAUDE.md:220-225` [nao verificado]

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`, `f309e69d14c3995d5860419b4f8980311a88d729`, conferido por `git rev-parse HEAD`. O commit da m9 consta em `app/docs/RELATO.md:812`.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:478-493,608-692,702-780,1033-1071`
- `app/escala/services/cadastro_tipo.py:334-372`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/ponto/portas/celula.py:272-293` (m9)
- `app/folha/export.py:599-665`
- `app/folha/tests/test_consumidores_competencia_paga.py:1035-1236` (m9)

DECISOES:

- Adquirir todas as Empresas pertinentes ao ato composto, em PK crescente, antes de vínculo e célula. Reutilizar `travar_entrega` e seu registro transacional. `app/folha/export.py:599-665`
- Reler filiação e objetos após aquisição. Se o conjunto de Empresas mudou, recompor o atomic inteiro antes das escritas. Aquisição tardia recria a inversão. `wt-m9/app/ponto/portas/celula.py:272-293`
- Preservar D1. `app/docs/RELATO.md:753`
- Limitar a mudança às cinco famílias e à reabertura autorizadas. A ordenação integral dos Colaboradores pertence à ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2217`
- Preservar K9, K10, escritores e selos existentes. `wt-m9/app/folha/services/competencia_paga.py:52-69` `wt-m9/app/folha/export.py:728-739`
- Registrar a candidata e seu saldo antes de qualquer pouso. `CLAUDE.md:162-174` [nao verificado]

perguntas de lei: 0

### REDs propostos

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário multiempresa | Vínculo ou célula travados antes de completar o conjunto de Empresas. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE do vínculo precede Empresa. `app/colaboradores/services/vinculo.py:488-493` |
| R3a — fechar vigência | UPDATE do fechamento precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R3b — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R4 — restaurar snapshot | Seleção travada de vínculo/célula precede Empresa. `app/colaboradores/services/vinculo.py:1053-1071` |
| R5 — propagar template | Início da regeneração antes de completar o conjunto de Empresas, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

Usar concorrência real, com PIDs distintos e prova da espera por `pg_blocking_pids`. Exercitar Empresa × célula contra a edição de feriado e Empresa × vínculo contra o plano de folgas. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072` `app/escala/views_plano_folgas.py:115-124`

### Mutantes

- Omitir a antecipação individualmente em cada uma das seis entradas. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou parcialmente durante a iteração.
- Suprimir a releitura e reutilizar a filiação anterior.
- Reintroduzir aquisição tardia de Empresa após vínculo/célula.
- Reintroduzir a trava adicional de Colaborador na frota sem cobrança, com o mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`

Preservar o selo E2 da m9: exatamente dois callbacks, sentinela da Empresa correta e teto de quatro consultas dos callbacks. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py:620-688+vinculo.py:478-780,1033-1071+cadastro_tipo.py:334-372, testemunha=folha/export.py:599-665 e K9/K10 da m9, RED=R1,R2,R3a,R3b,R4,R5, quem-mais-le=cadastro_futuro.py:20-66+celula.py:272-293, juizes novos=0, padrao=juiz unico
```

Padrão existente em `app/docs/GLOSSARIO.md:12`.

**PRONTO da m10:** seis REDs pelo motivo certo, mutantes mortos, D1 e E2 preservados, uma volta de verificador dentro do teto, candidata guardada e saldo registrado. Execução dos testes, mutantes e inteira [nao verificado]. [nao verificado]

---

Conferência realizada em leitura. O vivo corresponde à cópia fornecida pelo hash, cuja identidade Git está [nao verificado]. O HEAD da worktree m9 foi confirmado. Na exploração houve duas janelas acima do limite solicitado, de 145 e 149 linhas, e uma sobreposição em `app/docs/RELATO.md:745-752`. Nenhum arquivo foi alterado.

## 21/12 00:13 · sessao 55f9e2f8110f · - · - · origem=Ronald (tmux)

**Diverge quanto à exaustividade de B1 e ao pouso isolado da m10.** [nao verificado]

- Reabrir vigência existe e pertence à família do fechamento. Ambas escrevem o vínculo no atomic antes do suplemento de regeneração. `app/colaboradores/services/vinculo.py:668-692,757-780`
- As cinco origens estão confirmadas. `app/escala/folgas.py:667-688` `app/colaboradores/services/vinculo.py:488-493,668-692,1053-1071` `app/escala/services/cadastro_tipo.py:342-372`
- Os três caminhos adiados conservam aquisição tardia de Empresa. O signal de feriado é suficiente para demonstrar B1 fora da m10, quando há célula futura gerada e vínculo aplicável. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` `m9/app/ponto/portas/celula.py:279-293,726-761`
- Outras bordas exigem classificação. A declaração de folga adquire Colaborador antes de Empresa, permitindo ciclo E×Colaborador. O desfazer da ESCALA-AUTO adquire célula antes da regeneração, permitindo ciclo E×célula. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360` `app/colaboradores/services/vinculo.py:1168-1177` `app/escala/services/escala_auto_executor.py:144-148`
- Antecipar Empresas em ordem crescente no template pode introduzir uma inversão E×E com a alteração do município, que percorre vínculos pela ordem dos colaboradores. A correção isolada precisa demonstrar ausência de regressão antes de pousar. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998`
- A worktree m9 tem HEAD `f309e69d14c3995d5860419b4f8980311a88d729`. A diferença de implementação é verificável na guarda anterior ao atomic do vivo e na aquisição de Empresa dentro do atomic da m9. `app/ponto/portas/celula.py:248-267` `m9/app/ponto/portas/celula.py:272-293`

Incidência em produção [nao verificado]. Nenhuma escrita realizada. Uma janela de exploração de `app/escala/signals.py:1-145` ultrapassou o limite de aproximadamente 120 linhas informado.

## 21/12 00:12 · sessao 4ae023d362d7 · - · - · origem=Ronald (tmux)

- **m10 pode constituir fatia verificável na worktree, mas seu pouso isolado no vivo diverge.** O publicador do HEAD trava o lote e carimba a publicação diretamente (`app/holerite/management/commands/processar_lote_holerite.py:124-131`). A m9 introduz Empresas → Colaboradores → Empresas posteriores, fazendo surgir B3 (`f309e69d…/app/holerite/management/commands/processar_lote_holerite.py:138-147`).

- A antecipação de Empresas permite outro encontro com B3. Calendário multiempresa segura E2 e espera E3. Publicador, após transferência 3→2, segura E3 e pede E2 após travar o titular. O ciclo é possível mesmo antes de adquirir vínculos ou células (`app/escala/folgas.py:667-688`, `f309e69d…/app/holerite/management/commands/processar_lote_holerite.py:139-145`). Frequência e impacto efetivos [nao verificado].

- B2 permanece após a releitura. A transferência salva sob trava de Colaborador sem Empresa (`app/colaboradores/services/colaborador.py:84-91,152-161`). A m9 dispensa a trava adicional de Colaborador na regeneração composta sem cobrança (`f309e69d…/app/ponto/portas/celula.py:272-293`). Se a origem antecipar Empresas e descobrir nova filiação, deve recompor o atomic inteiro sem aquisição tardia. Isso protege B1, preserva D1 e deixa a serialização da transferência para a fatia seguinte.

- B5 permanece com a fotografia antiga dos candidatos. O vivo consulta K6 e a m9 consulta K10, ambos com o mesmo `colab.empresa_id` selecionado antes das travas (`app/ponto/management/commands/marcar_abandono_provisorio.py:71-105`, `f309e69d…/app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`).

- F1 continua fila de consumidor legado (`app/ponto/management/commands/materializar_turnos.py:33-48`, `app/ponto/services/fechamento.py:1884-1901`, `app/config/crons.py:1514`).

- A cópia `f309e69d14c3995d5860419b4f8980311a88d729` existe e corresponde materialmente à m9, incluindo T8a/b/d em `app/folha/tests/test_consumidores_competencia_paga.py:1075-1236` e os bloqueios acima. A identidade do HEAD da worktree nominal [nao verificado].

- Nos REDs, reutilizar a testemunha PostgreSQL de concorrência com PIDs distintos, `pg_blocking_pids`, tabela bloqueada e sentinela da Empresa (`f309e69d…/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`). T8a preserva ausência da trava adicional de Colaborador (`:1075-1097`). T8b transfere antes da primeira trava e não cobre transferência posterior à consulta K9 (`:1101-1132`). T8d usa dublê do motor e testa a fase final do publicador (`:1208-1236`).

- Preservar c30, inclusive mutante `regen_trava_sem_cobranca` (`app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`, `app/chamados/tests/e4b_c7_mutantes.py:155`). Preservar E2 da m9 com dois callbacks, sentinela da Empresa correta e teto de quatro consultas dos callbacks (`f309e69d…/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`). Execução dos testes e mutantes [nao verificado].

## 21/12 00:11 · sessao 9188f21cc13d · - · - · origem=Ronald (tmux)

- Item (3) confirmado literalmente: “CABE NA ORIGEM? vira CABE EM SAIDA QUE JA EXISTE?: lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.” `app/docs/CORTES.md:922`
- A consulta existente localiza cabeças não canceladas pela âncora e pelo marcador da pauta. A m9 consulta suas filhas TI → DP, separando os itens pelos delimitadores existentes. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140`, m9 `:145-162`.
- Para o DP, enumerar esses itens sem `col<ID>`, com PK da cabeça, PK da filha, âncora, data de criação, texto e dias, incluindo pautas feitas. A unicidade atual do nome não comprova titularidade histórica. `app/pautas/models.py:60-64,83-104`, `app/colaboradores/views.py:1430`, m9 `pauta_folga_nao_definida_exportada.py:165-175`.
- A lista pode ser montada por consulta avulsa baseada nas consultas existentes, sem script novo. O `--dry` não inventaria todas as legadas, pois consulta o beco atual e a m9 pula empresas sem dias. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`, m9 `:133-135,180-190`. Comando específico de inventário B4 e lista efetiva [nao verificado].
- A saída administrativa resolve a pendência de identidade, mas a inferência por nome atual ainda permite supressão indevida ou duplicação nas execuções da m9. O envio isolado da lista não corrige esse comportamento. m9 `pauta_folga_nao_definida_exportada.py:165-178`.
- HEAD da worktree m9 conferido por `git rev-parse HEAD`, `f309e69d14c3995d5860419b4f8980311a88d729`. Correspondência com o bloqueio B4 confirmada pelo código m9 `:155-178`.

## 20/12 23:39 · sessao c82260ea560f · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e volta dz15 | onde: app/chamados/services/validacao.py:903

### Cura

- **D1.** Chave ausente na foto causaria `KeyError` no agregador. O valor `None` permite recolher o erro sem atribuir motivo registrado a uma pergunta inexistente. O formatador recebe os textos dos erros. `validacao.py:1275,1286,1317-1333,1014-1019`.
- **D2.** Uma consulta `filter(pk__in=...).values_list(...)` preenche a foto dos motivos existentes. Os dublês da c45 e do resolver agora suportam essa leitura. A c48 utiliza o dublê do resolver. `validacao.py:900-905`, `test_saida_noturna_c45_sem_banco.py:88-92`, `test_resolver_f1a.py:52-56`, `test_saida_noturna_c48_sem_banco.py:18-20`.
- **D3.** RED K6 e seu mutante preservados. `test_validar_diz_o_desfecho.py:624`, `e4c_f5_voltaD_mutantes.py:59-61`.
- **D4.** Todas as asserções dos testes 01, 03 e 04 foram preservadas. O teste 01 exige adicionalmente `None` para o dono sintético. `test_validar_diz_o_seu.py:61,75-106`. [nao verificado]

### Mutantes

- `o38_causa_veto_sem_carimbo` — restaurar `motivo_irma = perg.recusa_motivo`. O RED K6 deve falhar na asserção da causa nominal. `validacao.py:1330`, `test_validar_diz_o_desfecho.py:680`.
- Remover o preenchimento dos donos ausentes, substituindo `dict.fromkeys(donos)` por `{}`. O teste 01 deve falhar na comparação da foto. `validacao.py:903`, `test_validar_diz_o_seu.py:61`. [nao verificado]

### Prova

Sintaxe Python dos arquivos conferida em memória. Âncoras dos dois mutantes únicas e substituições compiláveis. `validacao.py:903,1330`.

Suíte, Ruff e morte efetiva dos mutantes [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do wrapper (`bin/codex_pergunta.sh:962`).

LEI-AKITA: origem=releitura da causa no agregador (validacao.py::validacoes_que_ficaram), testemunha=erro devolvido pelo materializador no ato, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo (test_validar_diz_o_desfecho.py:624), quem-mais-le=inline/lote/copiloto/chat, juizes novos=0, padrao=Single Source of Truth

## 20/12 23:22 · sessao e692bbcf5a7b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 1 | proximo: sessao executar RED, mutante e volta | onde: app/chamados/reconciliador.py:1898

## Cura entregue

- Carga canônica compartilhada por colaborador e janela durante o lote, com descarte ao término. `app/chamados/reconciliador.py:1898`
- Veto posicional recebe a carga previamente realizada e preserva a consulta avulsa. `app/ponto/propositor.py:341`
- Universo apurável, ordenação e atribuição canônica preservados. `app/ponto/turnos.py:3017,3168`

## RED e mutante

Novo teste exige três chamados vivos e exatamente uma carga do juiz. `app/chamados/tests/test_turno_aberto_veto_posicional.py:134`

**Mutante**, substituição literal única em `app/chamados/reconciliador.py:118`.

Antes:

```python
            carga = ler(dias_turnos)
```

Depois:

```python
            carga = None
```

Alvo único e sintaxe conferidos. Morte do mutante, casos funcionais anteriores e tetos 148/224 **[nao verificado]**.

## Catraca medida

Censo AST de 804 arquivos pela função real. `app/core/medida_turno_do_par.py:447`

| Medida | Jan5 | Jan6 |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 46 | 46 |
| B1 | 43 | 43 |
| B2 | 164 | 164 |

## Pendência

A varredura `reconciliar_fantasmas` e o desempate da emissão possuem chamadores fora dos quatro arquivos autorizados. Permanecem pendentes a atribuição das consultas residuais e a eventual ampliação do escopo. `app/ponto/management/commands/reconciliar_fantasmas.py:227`, `app/chamados/services/disputa_emissao.py:140`

Sintaxe dos quatro arquivos e `git diff --check` aprovados. Ruff indisponível. Suíte e commit reservados à sessão, conforme as restrições do brief. [nao verificado]

LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo e o laco do chamador em chamados/reconciliador.py, testemunha=a carga de ponto/turnos.py::_carregar_dias_das_batidas (uma por colaborador e janela), RED=ponto/tests/test_selo_chokepoint_escrita.py (3 FICAM 233 > 224 na jan5), quem-mais-le=chamados/reconciliador.py::_tem_turno_aberto e reconciliar_fantasmas, juizes novos=0, padrao=Single Source of Truth

## 20/12 23:12 · sessao 71bacfd3be6f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

**O50-CELULA-APOS-DESLIGAMENTO — c21, fatia 2/4 construída.**

### Cura

- Predicado cadastral compartilhado no T4.2, com fotografia cadastral por leitura e cache da classificação O66. `app/escala/services/leitor_celula.py:39-66`
- Carregador do dono migrado, preservando a exigência de batida atribuída ao próprio dia. `app/ponto/supra_juiz.py:215-251`
- Elegibilidade e filtro diário da lavra nominal delegados à mesma autoridade. `app/escala/services/previsto_cego.py:127-179`

### RED-CERTO

R1 executado antes da cura, com três falhas de asserção pelas comparações duplicadas. Após a extração, passou. `app/escala/tests/test_o143_batida_sem_vinculo.py:42-60`

Execução local em memória, com o dublê de `Q` existente:

- R1 e os 15 testes O66 passaram. [nao verificado]
- A asserção material FND passou. [nao verificado]
- Os quatro arquivos passaram pela compilação em memória.

A integração Django, o Ruff e os resultados de R2–R7 estão **[nao verificado]** por indisponibilidade das dependências locais e pela restrição de acesso ao banco.

### Mutantes para o portão final

| Mutante | Alteração | Selo |
|---|---|---|
| M1 | Restaurar predicado inline no supra-juiz | R1, teste:42 | [nao verificado]
| M2 | Restaurar comparação da elegibilidade com hoje | R1, teste:42 | [nao verificado]
| M3 | Restaurar comparação direta do dia da batida | R1, teste:42 | [nao verificado]
| M4 | Retornar `True` sem consultar `esta_desligado` | R3, teste:300 | [nao verificado]
| M5 | Trocar `>` por `>=` na autoridade | R2, teste:287 | [nao verificado]
| M6 | Substituir a consulta pura pelo julgamento completo `_fora` na seleção | R7, teste:1013 | [nao verificado]
| M7 | Usar a classe global posterior como prova de batida própria | R4 e R5, teste:388,419 | [nao verificado]

As referências da coluna selo pertencem a `app/escala/tests/test_o143_batida_sem_vinculo.py`. Execução dos mutantes reservada ao portão final, conforme `app/docs/CORTES.md:755`. Resultado **[nao verificado]**.

### Censo D6

| Consumidor | Autoridade conferida |
|---|---|
| Cartório | `app/ponto/services/cartorio.py:1302,1336` |
| Dia pago | `app/ponto/services/dia_pago.py:477` |
| Fábrica da pauta | `app/chamados/services/fabrica_da_celula.py:416-422` |
| Comandos | `app/ponto/management/commands/supra_juiz.py:155`, `app/ponto/management/commands/emitir_furo_retroativo.py:79` |
| E6 | `app/ponto/management/commands/e6_oraculo.py:199` |
| Carregadores da lista | `app/escala/services/cadastro_realidade.py:202,1358` |

LEI-AKITA: origem=app/escala/services/leitor_celula.py::_fora, testemunha=colaboradores.services.desligamento.esta_desligado, RED=app/escala/tests/test_o143_batida_sem_vinculo.py, quem-mais-le=censo D6, juizes novos=0, padrao=Single Source of Truth

**Entrega ao Code para certificação independente.**

## 20/12 23:01 · sessao 5b20dd5f4118 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: unificar na autoridade T4.2 o predicado de dia posterior ao desligamento efetivado, preparando o previsto zero e o nascimento protegido | proximo: construtor_c21 | onde: app/escala/services/leitor_celula.py:38

## 1. O que a fatia 1/4 efetivamente entregou

**DECIDIDO PELA LEI L-002, L-099 e LEI-AKITA 9 — conservar a entrega ao DP e prosseguir pelo juiz existente | contestavel.** `app/docs/LEIS.md:60,124`; `CLAUDE.md:30-32`.

O contrato vigente contém quatro exigências e prevê expressamente quatro fatias de redesenho. `app/docs/CORTES.md:883-889`; `app/docs/BACKLOG.md:1514`.

### As oito classes

| Classe da c15 | Situação na cópia a00c91802 e prova |
|---|---|
| **1. Fotografia decisória desatualizada** | **Parcialmente protegida por código existente.** O Resolver relê empresa e situação sob C, mas a releitura ainda carece de `data_demissao`. O regenerador continua tomando C condicionalmente à existência de cobrança. Faltam a proteção da decisão de escrita posterior à demissão e seus selos. `app/ponto/services/veredito_celula.py:368-386`; `app/chamados/services/trava_do_colaborador.py:135-151`; `app/ponto/portas/celula.py:248-282,341-357`. |
| **2. Inversão de travas** | **Pendente para a introdução do nascimento protegido.** O calendário percorre escritores num atomic exterior, o template regenera antes do suplemento e este trava células. A ordem coletiva dos colaboradores já tem autoridade própria. `app/escala/views.py:627-659`; `app/escala/services/cadastro_tipo.py:312-373`; `app/ponto/services/cadastro_futuro.py:52-66`; `app/chamados/models.py:3274-3306`. |
| **3. Competência exportada** | **Protegida no encaminhamento ao DP.** A fábrica escreve pauta, inclusive quando a lavra identifica fato em competência entregue. O teste compara integralmente o acervo. A futura exceção de nascimento ainda precisa da guarda, pois o gerador ordinário cria células e completa DNA pelo vínculo vigente. `app/chamados/services/fabrica_da_celula.py:413-445`; `app/escala/tests/test_o143_batida_sem_vinculo.py:649-668`; `app/ponto/portas/celula.py:1453-1494`. |
| **4. Universo incompleto do DP** | **Coberta.** A seleção nominal inclui empresas inativas e desligados isentos. Os desligados percorrem ramo próprio, com batida atribuída ao dia, inclusive fora das competências abertas e com vínculo vigente. `app/escala/services/previsto_cego.py:137-178,182-205`. |
| **5. Classificação monetária indevida** | **Pendente.** O nascimento excepcional ainda inexiste. O motor usa a resposta negativa de trabalho na classificação de FT, enquanto A8/A2 podem comprometer a certeza da escala inteira. `app/ponto/portas/celula.py:1435-1473`; `app/ponto/motor_calculo_v2.py:2729-2778`; `app/ponto/services/esmeril_espelho.py:81-91,122-132`; `app/escala/services/escala_certa.py:35-51`. |
| **6. Aviso falso de adiamento** | **Regressão a prevenir.** O adiamento excepcional da c15 ainda inexiste nesta base. O wizard conserva a transformação de recusas com dias positivos em aviso de competência lavrada. `app/escala/views_wizard.py:119-126`; `app/ponto/portas/celula.py:471-477`. |
| **7. Geradora apagada e DNA órfão** | **Pendente.** Desfazer e restaurar snapshot podem apagar a geradora de célula automática. A FK usa `SET_NULL`, enquanto o DNA permanece congelado. A cura geral possui dona cadastrada. `app/colaboradores/services/vinculo.py:1053-1073,1168-1177`; `app/escala/models.py:1850-1858`; `app/docs/BACKLOG.md:2874`. |
| **8. Segundo juiz do dono** | **Coberta quanto à decisão de dono.** O carregador entrega `data_desligamento_com_batida` ao juiz, que dá precedência ao CADASTRO. A C14 e a lista consomem sua resposta. Resta F1, a duplicação do predicado temporal que alimenta essa autoridade. `app/ponto/supra_juiz.py:215-248`; `app/ponto/management/commands/e6_oraculo.py:100-115,195-213`; `app/escala/services/previsto_cego.py:162-170`; `app/escala/services/cadastro_realidade.py:1384-1403`. |

Portanto, as classes **4 e 8 são as entregas materiais da fatia 1/4**, com proteção da classe 3 no caminho específico da pauta. As demais obrigações continuam distribuídas pelos escritores e leitores da célula citados acima.

### As quatro exigências do aval

| Exigência | Situação |
|---|---|
| **1. Célula somente no dia da batida própria posterior** | **Pendente.** A geração automática e a edição ainda podem materializar célula pela vigência, independentemente desse fato. `app/ponto/portas/celula.py:341-348,726-750,1453-1473`. |
| **2. Previsto zero** | **Parcial.** O leitor T4.1 já apresenta zero em `fora_vinculo`. A autoridade de trabalho ainda devolve `cel.trabalha` ou o cálculo aritmético, consumido pelo previsto. Vínculos posteriores sobrevivem ao desligamento. `app/escala/services/leitor_celula.py:517-523`; `app/escala/models.py:1234-1243`; `app/escala/utils.py:2421-2436`; `app/colaboradores/services/vinculo.py:883-893`. |
| **3. Sem cobrança, fato preservado e O66 respeitada** | **Parcial.** O cartório já exclui desligados da emissão de cobrança. O66 conserva seus vereditos e a O143 encaminha o fato. Falta certificar a futura célula posterior perante esses contratos e a classificação monetária. `app/ponto/services/cartorio.py:2089-2090,2155`; `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/chamados/services/fabrica_da_celula.py:413-445`. |
| **4. C14 e pauta DP com prazo** | **Cumprida no código.** O comando lavra a relação nominal, a fábrica revalida o fato sob trava e a porta proprietária cria ou complementa a pauta com prazo e trilha. A lista reconsulta o fato atual. `app/escala/management/commands/lavrar_previsto_cego.py:34-88`; `app/chamados/services/fabrica_da_celula.py:413-445`; `app/pautas/services.py:215-230`; `app/escala/services/cadastro_realidade.py:1342-1403`. |

A certificação independente da execução dos testes e mutantes está [nao verificado]. [nao verificado]

## 2. As três fatias restantes

Proponho a seguinte ordem por dependência de código, dentro do teto de quatro fatias registrado no BACKLOG. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:863,922`.

| Fatia | Escopo e critério de pouso | [nao verificado]
|---|---|
| **2/4 — Autoridade do posterior** | Eliminar F1, extraindo do T4.2 o predicado cadastral compartilhado e migrando seus consumidores. Pouso independente, com identidade das respostas de negócio e preservação dos tetos de consultas. `app/escala/services/leitor_celula.py:38-67`; `app/ponto/supra_juiz.py:225-248`; `app/escala/services/previsto_cego.py:149-170`. |
| **3/4 — Semântica do dia posterior e previsto zero** | Cumprir o item 2 e preparar o item 3. Tratar o dia posterior na autoridade do previsto, preservar o passivo, certificar O66 e impedir que o estado posterior produza FT artificial ou contamine A8/A2. `app/docs/CORTES.md:884-885`; `app/escala/models.py:1216-1280`; `app/ponto/services/esmeril_espelho.py:81-132`; `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`. |
| **4/4 — Nascimento e proteção da escrita** | Cumprir o item 1 pelas portas existentes, com batida própria atribuída, proteção da lavra, concorrência, edição, regeneração, integridade referencial, avisos verdadeiros e certificação final dos quatro itens. `app/docs/CORTES.md:883-889`; `app/ponto/portas/celula.py:248-357,726-758,1341-1367,1453-1494`. |

A semântica precisa preceder o nascimento. Uma célula futura com `trabalha=False`, mesmo sem geradora, pode continuar encontrando vínculo vigente e alcançar o ramo de FT. `app/escala/alimentacao.py:282-298`; `app/ponto/motor_calculo_v2.py:2729-2778`.

### F1 — o corte exato da 2/4

Existem três manifestações da mesma decisão cadastral:

- **Autoridade:** `_fora`, que combina data posterior e desligamento efetivado. `app/escala/services/leitor_celula.py:38-59`.
- **Cópia no carregador:** `_insumos_do_vinculo`, que deriva `apos_demissao` e depois escolhe entre essa variável e a resposta T4.2. `app/ponto/supra_juiz.py:229-230,244-248`.
- **Cópias na seleção nominal:** a elegibilidade até hoje e o filtro do dia da batida. `app/escala/services/previsto_cego.py:149-150,161-170`.

A extração deve fornecer uma resposta cadastral pura, reutilizada pelo próprio `_fora`. Chamar o julgamento completo para cada candidato acrescentaria a consulta de existência de batidas que hoje pertence à classificação T4.2. `app/escala/services/leitor_celula.py:50-57`; `app/escala/tests/test_o143_batida_sem_vinculo.py:873-892`.

Há duas perguntas com universos distintos que precisam ser preservados:

- O cadastro determina se o dia é posterior ao desligamento efetivado. `app/colaboradores/services/desligamento.py:27-41`; `app/escala/services/leitor_celula.py:45-50`.
- A O66 julga a classe do passivo considerando a existência de batida posterior, inclusive em outro dia. A entrega C14 exige batida atribuída àquela data específica. `app/chamados/tests/test_o66_classe_c_memoria.py:283-298`; `app/ponto/supra_juiz.py:231-243`.

A questão da saída noturna interpretada pela meia-noite civil permanece para a certificação semântica da 3/4, pela L-085 e pelo contrato da O66. `app/docs/LEIS.md:119`; `app/escala/services/leitor_celula.py:54-57`; `app/escala/tests/test_o143_batida_sem_vinculo.py:697-713`.

### Destino integral das filas x_3 e x_4

| Fila | Destino |
|---|---|
| x_3 F1 | **2/4**, unificação obrigatória da autoridade. `app/ponto/supra_juiz.py:229-248`. |
| x_3 F2 e x_4 item 1 | Diagnóstico anterior sobrescrito e fechamento pela apresentação anterior. DP/ESMERIL. A trilha conserva o texto anterior. `app/chamados/services/fabrica_da_celula.py:338-370`; `app/pautas/services.py:224-228,274-293`. |
| x_3 F3 e x_4 item 2 | Pauta residual após reativação ou retração. DP/ESMERIL. A C14 já retira o fato superado. `app/escala/services/cadastro_realidade.py:1365-1379`; `app/escala/management/commands/lavrar_previsto_cego.py:60-64`. |
| x_4 item 3 | Reacender leitura quando muda o diagnóstico. Saldo da pauta. `app/pautas/services.py:224-228,400-413`. |
| x_3 F4 e x_4 item 5 | Medição de desempenho da O143-SALDO. Conservar os selos de consultas na 2/4. `app/docs/BACKLOG.md:3371`; `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438,873-892`. |
| x_3 F5 | Inclusão intencional do desligado isento. Fato individual ao DP pela L-099. `app/escala/services/previsto_cego.py:192-195`; `app/docs/LEIS.md:124`. |
| x_3 F6 | Relógios da lavra e da revalidação sob trava. ESMERIL, mediante medição. `app/escala/management/commands/lavrar_previsto_cego.py:36-39`; `app/chamados/services/fabrica_da_celula.py:389-394,413-422`. |
| x_3 F7 e x_4 itens 4 e 7 | Nomenclatura e aperfeiçoamento do selo na dona da pauta. `app/pautas/services.py:215-230`; `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:206-265`. |
| x_4 item 6 | Recuperar certificação dos oito mutantes da c17 no portão final da cadeia. Certificação [nao verificado]. `app/docs/CORTES.md:755`. |
| x_4 item 8 | Hipótese de alteração concorrente do prazo causando duas pautas vivas. Saldo da pauta, produtor distinto [nao verificado]. `app/pautas/services.py:224-230`; `app/chamados/services/fabrica_da_celula.py:437-445`. |

### Dependências das fatias 3/4 e 4/4

- A regra geral de exclusão de geradora pertence à **SETNULL-ORFA-DNA**. A 4/4 deve proteger especificamente seu passivo. `app/docs/BACKLOG.md:2874`.
- A generalização da guarda da lavra e do protocolo de permuta pertence à **O10-B-FILA** e à **O10-D-PERMUTA-RECIPROCA**. As travas que a O50 introduzir precisam ser corretas desde seu nascimento. `app/docs/BACKLOG.md:2811-2812`; `CLAUDE.md:24-25,162-169`.
- Eventual mudança da autoridade de turno do motor segue a **DIA-DA-BATIDA-JUIZ-UNICO**, com o aval específico exigido para o motor. `app/docs/BACKLOG.md:1930`; `app/docs/CORTES.md:863`; `CLAUDE.md:119`.
- O encerramento geral de vínculos futuros permanece na **O50-DESLIGAR-ENCERRA-TUDO**. `app/docs/BACKLOG.md:1513`.
- A aplicação sobre o estoque histórico requer DIFF e autorização própria. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:887-889`.

## 3. ENTRADA-DE-OBRA da 2/4

Aplico também a revisão por obra da ENTRADA-COM-APETITE-V2, que nomeia expressamente a O50 como primeira revisão. `app/docs/CORTES.md:922`.

| Pergunta | Resposta |
|---|---|
| **JÁ FAZ OU É PRODUÇÃO?** | A resposta cadastral já existe e suas cópias são equivalentes no código lido. A pendência é estrutural, diretamente respondida pela L-002. `app/escala/services/leitor_celula.py:45-59`; `app/ponto/supra_juiz.py:229-230`; `app/docs/LEIS.md:60`. |
| **QUANTO AFETA?** | Colaboradores, dias e minutos que mudariam de resposta especificamente pelo F1 [nao verificado]. A identidade das respostas constitui a propriedade esperada da migração. `app/docs/LEIS.md:138`. |
| **CABE NA ORIGEM?** | Sim. Extração na autoridade T4.2 e substituição das cópias. Os fatos individuais continuam na C14 e na pauta existente. `app/escala/services/leitor_celula.py:38-67`; `app/docs/LEIS.md:59-60,124`. |
| **DEPENDE DE JUIZ EM OBRA?** | A extração cadastral utiliza T4.2 e `esta_desligado`, ambos existentes. A autoridade de atribuição de batidas é consumida pela carga atual. `app/colaboradores/services/desligamento.py:27-55`; `app/ponto/supra_juiz.py:231-243`; `app/docs/CORTES.md:596,863`. |
| **APETITE** | Quatro fatias no total, conforme o redesenho registrado. A 2/4 deve encerrar a duplicação, preservando o orçamento restante para semântica e escrita. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:922`. |

**Medidas disponíveis para orientar as fatias seguintes**

| Universo | Colaboradores | Dias/células | Fonte |
|---|---:|---:|---|
| Batida posterior, competência 10 | 4 | [nao verificado] | `app/docs/CORTES.md:922` |
| Batida posterior, competência 11 | 2 | [nao verificado] | `app/docs/CORTES.md:922` |
| Batida posterior, competência 12 | 1 | [nao verificado] | `app/docs/CORTES.md:922` |
| Opção (b), sonda c4 | 1 | 25 anteriores, zero na corrente | `app/docs/CORTES.md:887` |
| Estoque com `trabalha=True`, 11/11 | 108 | 2.546 células | `app/docs/BACKLOG.md:1514` |
| Estoque posterior total, 11/11 | [nao verificado] | 4.811 células | `app/docs/BACKLOG.md:1514` |

Os fatos individuais das competências 10–12 já têm saída simples adequada, a lista do DP entregue pela 1/4. Dinheiro exportado errado, incidência contemporânea do previsto positivo e necessidade quantitativa do nascimento excepcional [nao verificado]. `app/docs/CORTES.md:752,886-889,922`.

**Parecer da entrada:** admitir a 2/4 como redução estrutural na própria origem da obra existente. As fatias 3/4 e 4/4 ficam sujeitas à medição por classe antes do respectivo construtor. A medida histórica sustenta a investigação do previsto positivo. `app/docs/CORTES.md:752,759,887,922`.

## 4. BRIEF pronto para colar

PAPEL: construir

OBRA: O50-CELULA-APOS-DESLIGAMENTO, volta 21, fatia 2/4 do redesenho — autoridade única do dia posterior ao desligamento efetivado.

BASE: a00c91802ef36ad4c57c48f06ceb86374e064a64 (hash fornecido, identidade Git independente [nao verificado]).

ARQUIVOS: app/escala/services/leitor_celula.py app/ponto/supra_juiz.py app/escala/services/previsto_cego.py app/escala/tests/test_o143_batida_sem_vinculo.py

Selos existentes: app/chamados/tests/test_o66_classe_c_memoria.py app/ponto/tests/test_fnd_pergunta_a_juiza.py. Preservar as asserções materiais. `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/ponto/tests/test_fnd_pergunta_a_juiza.py:210-226`.

Perguntas de lei: 0. A L-002 e o contrato vigente respondem à duplicação. `app/docs/LEIS.md:60,140`; `app/docs/CORTES.md:883-886`.

### O FATO

O F1 da c20 continua na base. O T4.2 responde se o dia é posterior ao desligamento efetivado, mas o carregador do dono e a seleção nominal reconstruíram essa decisão. `app/escala/services/leitor_celula.py:45-59`; `app/ponto/supra_juiz.py:229-248`; `app/escala/services/previsto_cego.py:149-170`.

Comece pelos recortes abaixo e explore só o que faltar, conforme `app/docs/CORTES.md:868`.

**Recorte A — app/escala/services/leitor_celula.py:43-59**

```python
def julgar(data, ata):
    nonlocal classe_posterior
    if demissao is not None and data > demissao:
        if classe_posterior is None:
            from colaboradores.services.desligamento import esta_desligado

            classe_posterior = ClasseVinculo.DENTRO
            if esta_desligado(colab):
                from django.utils import timezone
                from ponto.turnos import batidas_apuraveis

                inicio = timezone.make_aware(
                    _dt.datetime.combine(demissao + _dt.timedelta(days=1), _dt.time.min))
                classe_posterior = (ClasseVinculo.POS_DEMISSAO_DP if batidas_apuraveis(colab, inicio).exists()
                                   else ClasseVinculo.POS_DEMISSAO_CURA)
        if classe_posterior.apos_demissao:
            return classe_posterior
```

**Recorte B — app/ponto/supra_juiz.py:229-230,244-248**

```python
apos_demissao = (colaborador.data_demissao is not None and data > colaborador.data_demissao
                 and esta_desligado(colaborador))
```

```python
if ec is None:
    return dict(insumos, folga_nao_definida=False, sem_vinculo_no_dia=True,
                sem_vinculo_em_dia_de_trabalho=bool(celula is not None and celula.trabalha
                                                   and not (apos_demissao if colaborador is not None
                                                            else julgar_vinculo(data, celula.ata).apos_demissao)))
```

**Recorte C — app/escala/services/previsto_cego.py:149-150,165-168**

```python
desligados = [c for c in colabs if esta_desligado(c) and c.data_demissao is not None
              and c.data_demissao < hoje and c.pk not in afastados]
```

```python
for dia, marcas in sorted(por_dia.items()):
    if not terceira[0] <= dia <= min(hoje, corrente[1]) or dia <= colab.data_demissao:
        continue
    dono = dono_da_divergencia(marcas, False, **cadastro(dia))
```

### DECISÕES

**D1. Fonte.** Expôr pelo próprio `leitor_celula.py` o predicado cadastral hoje embutido em `_fora`, utilizando `esta_desligado`. A resposta é verdadeira quando existe data de demissão, o desligamento foi efetivado e o dia é estritamente posterior à demissão. Preservar a fotografia cadastral por leitura. `app/escala/services/leitor_celula.py:38-67`; `app/colaboradores/services/desligamento.py:27-41`.

**D2. Consulta pura.** O predicado compartilhado utiliza os dados cadastrais já carregados. O julgamento das classes `POS_DEMISSAO_CURA` e `POS_DEMISSAO_DP`, incluindo seu cache, permanece no T4.2. `app/escala/services/leitor_celula.py:38-59`.

**D3. Migração do carregador.** Consumir a autoridade compartilhada em `_insumos_do_vinculo`. Preservar a composição de todos os insumos, inclusive o protesto de trabalho sem vínculo e o fato atribuído ao dia. `app/ponto/supra_juiz.py:215-253`.

**D4. Migração da lavra nominal.** Consumir o mesmo predicado na elegibilidade dos desligados e no filtro dos dias. Preservar as três competências, os limites de hoje, as exclusões ordinárias e a exceção de entrega ao DP. `app/escala/services/previsto_cego.py:137-205`.

**D5. O66 e C14.** Preservar a distinção entre a classe do passivo julgada pelo T4.2 e a presença de batida própria atribuída ao dia que alimenta a C14. `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/ponto/supra_juiz.py:231-243`.

**D6. Censo dos leitores.** Conferir o cartório, `dia_pago`, fábrica da pauta, comandos `supra_juiz`, `emitir_furo_retroativo`, E6 e os dois carregadores da lista. `app/ponto/services/cartorio.py:1302,1336`; `app/ponto/services/dia_pago.py:477`; `app/chamados/services/fabrica_da_celula.py:416`; `app/ponto/management/commands/supra_juiz.py:155`; `app/ponto/management/commands/emitir_furo_retroativo.py:79`; `app/ponto/management/commands/e6_oraculo.py:199`; `app/escala/services/cadastro_realidade.py:202,1358`.

**D7. Limite.** O pouso desta fatia conserva valores, células, DNA, atas, fechamentos, pautas e vereditos. A semântica de previsto zero e a proteção dos escritores

[truncado em 20000 de 24466 caracteres]

## 20/12 22:58 · sessao 09f8caf7e4ee · - · - · origem=Ronald (tmux)

**Classe 5 e itens 2–3 do aval**

- **Previsto zero parcialmente existente.** O leitor T4.1 entrega previsto zero para `fora_vinculo`, inclusive após desligamento efetivado. Porém `eh_dia_trabalho` continua lendo `cel.trabalha` ou o cálculo aritmético, e `minutos_previstos_do_dia` consulta essa resposta. Vínculo futuro conservado pelo desligamento pode produzir previsto positivo. `app/escala/services/leitor_celula.py:517-523`, `app/escala/models.py:1234-1243`, `app/escala/utils.py:2421-2436`, `app/colaboradores/services/vinculo.py:883-893`.
- **Sem cobrança já protegido nas portas existentes.** O cartório exclui desligados dos dois portões de emissão, enquanto O66 continua julgando o veredito. `app/ponto/services/cartorio.py:2089-2090,2155`, `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`.
- **O66 deve conservar seu alcance global.** Batida apurável em OUTRO dia posterior exige `POS_DEMISSAO_DP`, inclusive para célula sem batida própria. Retração da única batida posterior devolve `POS_DEMISSAO_CURA`. Os selos exigem também preservar acervo entregue. `app/chamados/tests/test_o66_classe_c_memoria.py:283-298,394-417`.
- **Permanece divergência temporal.** `_fora` verifica existência desde meia-noite civil, sem limite `ate`. A C14 já usa o dia atribuído e contempla o controle do último turno noturno. Corrigir a classe global exigiria manter abrangência O66, com batida posterior distante, e incluir RED de saída noturna atribuída à demissão. `app/escala/services/leitor_celula.py:38-67`, `app/escala/tests/test_o143_batida_sem_vinculo.py:697-713`, `app/ponto/turnos.py:2992-3024,3380-3383`.
- **Classe 5 ainda pendente.** `False` significa folga e `None` significa limbo que cobra. O motor interpreta `False` como FT. O esmeril classifica três células negativas com turno e duas batidas em A8/A2, contaminando a certeza da escala na competência inteira. Essa certeza decide a rubrica FT ou horas trabalhadas. `app/escala/models.py:1844-1847`, `app/ponto/motor_calculo_v2.py:2729-2753,2776-2778`, `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:35-51`, `app/ponto/calculador/regras.py:398-454`, `app/ponto/services/fechamento.py:1222-1251`.

A geração excepcional ainda está ausente. A geração ordinária percorre vínculos, calcula trabalho e nomeia uma geradora. `app/ponto/portas/celula.py:1435-1473`.

**Corte de dependência:** unificação do predicado posterior pela autoridade T4.2 pode pousar primeiro. A semântica de previsto e classificação deve estar pronta antes de habilitar nascimento excepcional, pois uma nova célula com `trabalha=False` e sem geradora ainda pode ser interpretada como folga de vínculo futuro. `app/escala/alimentacao.py:282-298`, `app/ponto/motor_calculo_v2.py:2729-2753`.

**RED da classe 5:** competência 12, demissão 30/11, folga legítima trabalhada 29/11, vínculo futuro e três dias posteriores com par e célula negativa. Exigir que os fatos posteriores não alimentem A8/A2 nem retirem a FT legítima anterior. Controlar janela HE inaplicável, autorizada e ativa sem autorização. Usar fechamento real pelo precedente existente. `app/escala/tests/test_escala_certa_deterministica.py:19-47,73-88`, `app/ponto/motor_calculo_v2.py:1620-1642,1655-1675`. Rubrica monetária específica do próprio fato posterior, impacto produtivo e execução dos testes [nao verificado].

## 20/12 22:57 · sessao cc30c5c34643 · - · - · origem=Ronald (tmux)

- **Classe 1 — parcialmente coberta.** O Resolver já relê empresa e situação sob a trava, mas a função compartilhada ainda não relê `data_demissao`. O regenerador continua lendo a lavra antes do atomic e adquirindo a trava do colaborador somente quando existe cobrança. `app/ponto/services/veredito_celula.py:367-386`; `app/chamados/services/trava_do_colaborador.py:135-151`; `app/ponto/portas/celula.py:248-282,341-357`.
- **Classe 2 — pendente para a construção do nascimento.** A ordem global admite travar todo o conjunto de colaboradores. O calendário e o template ainda percorrem escritores sucessivamente, enquanto o suplemento trava células antes da regeneração. A inversão específica introduzida pela c15 precisa ser evitada quando a proteção O50 for acrescentada. `app/chamados/models.py:3274-3306`; `app/escala/views.py:627-659`; `app/escala/services/cadastro_tipo.py:312-373`; `app/ponto/services/cadastro_futuro.py:52-66`.
- **Classe 3 — pendente.** A regeneração consulta a lavra. O gerador ordinário cria células por vigência e completa DNA nulo sem consultar essa guarda. `app/ponto/portas/celula.py:248-251,1453-1494`. A exceção O50 deverá consultar o juiz existente da entrega e do holerite. `app/folha/export.py:709-740`.
- **Classe 6 — evitar regressão.** O adiamento excepcional da c15 ainda inexiste. O wizard transforma toda contagem positiva de recusas em dias lavrados, portanto deverá propagar o motivo verdadeiro quando nascer a recusa O50. `app/escala/views_wizard.py:119-126`; `app/ponto/portas/celula.py:471-477`.
- **Classe 7 — pendente.** Desfazer ajuste e restaurar snapshot recusam apenas a exclusão de geradora referenciada por célula editada. A geradora de célula automática pode ser apagada, deixando o DNA congelado sem referência. `app/colaboradores/services/vinculo.py:1053-1073,1168-1177`; `app/escala/models.py:1850-1858`.
- **Exigência 1 — pendente.** O nascimento automático e a edição humana dependem de vigência, sem autoridade que restrinja os dias posteriores ao desligamento às batidas próprias apuráveis. `app/ponto/portas/celula.py:341-348,726-750,1453-1473`. O desligamento mantém vínculos iniciados posteriormente como ocorrência cadastral. `app/colaboradores/services/vinculo.py:883-893`.

Na futura fatia de nascimento e proteção, incluir RED pelas portas reais de cron, regeneração, edição e reversão, com vínculo futuro sobrevivente, desligamento intercalado, dia com e sem batida, último turno noturno, entrega concorrente nas duas ordens e competência trancada. O Resolver chama o gerador já sob C quando existe pergunta aberta e falta célula, circunstância essencial para preservar a ordem das travas. `app/ponto/services/veredito_celula.py:368-369,516-524`; `app/ponto/portas/celula.py:1341-1367`; `app/ponto/management/commands/aplicar_col900.py:174-189`.

Execução dos REDs e incidência produtiva [nao verificado]. Nenhum arquivo alterado.

## 20/12 22:57 · sessao 3c3dee7f1ed5 · - · - · origem=Ronald (tmux)

**Classes 4 e 8 e exigência 4 cobertas pela fatia 1/4.** A lavra encaminha o fato à fábrica existente, que confirma a batida apurável sob trava, encaminha ao DP, atribui prazo e preserva a identidade da pauta viva. A lista consulta o dono pelo juiz existente. `app/escala/management/commands/lavrar_previsto_cego.py:34-88`, `app/chamados/services/fabrica_da_celula.py:413-445`, `app/escala/services/cadastro_realidade.py:1342-1403`, `app/ponto/management/commands/e6_oraculo.py:100-115,195-213`.

Os selos cobrem desligados com e sem vínculo, isentos, empresa inativa, competência entregue e trancada, retração, último turno noturno, reativação e idempotência. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-318,649-734`.

**Destino das filas**

- F1 pertence à fatia 2/4, conforme a autoridade temporal já existente.
- F2 e F3, juntamente com x4.1–3, são saldos de diagnóstico e atendimento ao DP. `app/chamados/services/fabrica_da_celula.py:338-370,435-445`, `app/pautas/services.py:224-230,274-293`, `app/escala/services/cadastro_realidade.py:1365-1379`.
- F4 e x4.5 pertencem à medição de desempenho da O143/ESMERIL. Existem selos de consultas constantes para lista e nominal em uma empresa. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438,873-892`.
- F5 é inclusão intencional do desligado isento. Eventual irregularidade cadastral cabe ao DP. `app/escala/tests/test_o143_batida_sem_vinculo.py:261-269`.
- F6 pertence ao ESMERIL. A lavra captura seu relógio e a fábrica revalida sob trava com outro instante. `app/escala/management/commands/lavrar_previsto_cego.py:36-39`, `app/chamados/services/fabrica_da_celula.py:389-394,413-422`.
- F7 e x4.4,7 são nomenclatura e cobertura estrutural na dona da pauta. `app/pautas/services.py:215-230`, `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:206-265`.
- x4.6 é certificação pendente para o portão final da cadeia [nao verificado].
- x4.8 continua registrado na dona da pauta. A única escrita produtiva de prazo localizada é a complementação; existência de outra porta concorrente [nao verificado]. `app/pautas/services.py:216-230`, `app/pautas/urls.py:7-15`.

Impacto individual das filas, dias afetados e incidência dos contraexemplos em produção [nao verificado]. Nenhum arquivo alterado.

## 20/12 22:57 · sessao fe2fa74a1b92 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e volta dz14 | onde: app/chamados/services/validacao.py:900

### Cura

- **D1.** A foto `motivos_no_ato` agora usa `objects.get(pk=pk)`, leitura comum ao ORM e aos dublês existentes. `validacao.py:900`, `test_saida_noturna_c45_sem_banco.py:89`, `test_resolver_f1a.py:48`.
- **D2.** O RED esperava o texto técnico do K6 após sua tradução pelo catálogo. Agora exige a causa nominal na entrada do formatador e a mensagem traduzida no recibo, preservando as asserções anteriores. `catalogo/recusa.py:54`, `test_validar_diz_o_desfecho.py:679-694`.
- **D3.** O mutante `o38_causa_veto_sem_carimbo` restaura a leitura incondicional de `perg.recusa_motivo`. Deve falhar na asserção da causa nominal, linha 680. Âncora única e sintaxe conferidas. Morte efetiva [nao verificado].

### Prova

Sintaxe conferida nos dois arquivos alterados. Suíte e mutante reservados ao Code. Ruff indisponível [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do wrapper. [nao verificado]

LEI-AKITA: origem=releitura da causa no agregador (validacao.py::validacoes_que_ficaram), testemunha=erro devolvido pelo materializador no ato, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo (test_validar_diz_o_desfecho.py:624), quem-mais-le=inline/lote/copiloto/chat, juizes novos=0, padrao=Single Source of Truth

## 20/12 22:38 · sessao caee6b34090c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 1 | proximo: sessao executar ruff, mutante, volta e commit | onde: app/ponto/propositor.py:359

## Cura

- `batidas_e_dias` expõe as batidas e o mapa canônico da mesma carga. [turnos.py:3057](ponto/turnos.py:3057)
- O coletor consome essa lista em memória, eliminando o SELECT redundante. [propositor.py:359](ponto/propositor.py:359)
- C7d permanece protegido pelo filtro `retratada_em__isnull=True` e pela ordenação por timestamp da carga original. [turnos.py:3017](ponto/turnos.py:3017), [turnos.py:3165](ponto/turnos.py:3165)
- As asserções da jan4 foram preservadas integralmente. [test_turno_aberto_veto_posicional.py:75](chamados/tests/test_turno_aberto_veto_posicional.py:75)

## RED e mutante

Os dois REDs existentes cobrem a regressão de consultas com os tetos originais de 148 e 224. [test_selo_chokepoint_escrita.py:526](ponto/tests/test_selo_chokepoint_escrita.py:526)

**Mutante: reintroduzir a segunda consulta.** Substituição literal única em `app/ponto/propositor.py:359`.

Antes:

```python
    batidas, dias = batidas_e_dias(colab, dia, dia)
```

Depois:

```python
    from ponto.turnos import batidas_apuraveis
    batidas, dias = batidas_e_dias(colab, dia, dia)
    batidas = batidas_apuraveis(colab).filter(pk__in=dias)
```

Alvo único e sintaxe conferidos. Morte do mutante, verde dos casos da jan4 e contagem efetiva de queries **[nao verificado]**. [nao verificado]

## Catraca medida

Censo AST executado sobre 804 arquivos. [medida_turno_do_par.py:335](core/medida_turno_do_par.py:335)

| Medida | Jan4 | Jan5 |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 46 | 46 |
| B1 | 43 | 43 |
| B2 | 164 | 164 |

Composição do juiz preservada.

## Entrega

- Sintaxe Python e `git diff --check` aprovados.
- Ruff indisponível como executável e módulo Python. **[nao verificado]**
- Selos e suíte reservados à sessão, conforme o brief. [nao verificado]
- Commit reservado à sessão, pela proibição expressa de escrita em `.git*`. [nao verificado]

LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo, testemunha=a carga de ponto/turnos.py::_carregar_dias_das_batidas (batidas e dias da mesma leitura), RED=ponto/tests/test_selo_chokepoint_escrita.py (149 > 148 na jan4), quem-mais-le=chamados/reconciliador.py::_tem_turno_aberto e reconciliar_fantasmas, juizes novos=0, padrao=Single Source of Truth

## 20/12 22:35 · sessao d91e75cb533b · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: pouso ordenado da mi7a2 e conferencia dos workers antes da mi7b | onde: bin/deploy.sh:330-353

## 0. Correção da mi7a2

**CONFERE.** O teste passou a exigir o contrato exato de cada rota. [nao verificado]

| Rota | Mensagem esperada | Autoridade |
|---|---|---|
| `detalhe_local` | Nenhuma disputa aberta vinculada a este chamado. | `app/chamados/views.py:507` |
| `modal_fio` | Nenhuma disputa aberta neste chamado. | `app/chamados/services/fio.py:834` |

A comparação continua exigindo igualdade integral do toast, incluindo `tipo='erro'`. Permanecem as verificações de persistência, log único, avisos legados e ausência de chamada ao auxiliar novo. `app/chamados/tests/test_implausivel_exige_motivo.py:371-375,423-430`.

O único vermelho de x_9 desapareceu. A volta registra 21.121 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_9_volta_mi7a.txt:1-2`, `x_5_volta.txt:1`. [nao verificado]

## 1. Partição dos hunks

**9/9 hunks de produção A conferidos. 0 hunks B no delta fornecido.** A correspondência com x_6 é a seguinte.

| Arquivo | Hunk BASE | Linhas na mi7a2 |
|---|---|---|
| `acoes_disputa.py` | -10,6 | 13-16 |
| `acoes_disputa.py` | -121,6 | 130-156 |
| `validacao.py` | -54,7 | 57 |
| `validacao.py` | -704,7 | 705-707 |
| `validacao.py` | -721,6 | 724 |
| `validacao.py` | -795,6 | 799-806 |
| `validacao.py` | -802,6 | 814-837 |
| `validacao.py` | -847,6 | 883-885 |
| `validacao.py` | -868,11 | 907-912 |

Ambos os arquivos pertencem a `app/chamados/services/`. Coordenadas conferidas contra x_1 e a partição de x_6.

Os pontos reservados a B conservam seus contratos antigos.

- `frase_implausivel`. `app/chamados/services/validacao.py:114-118`.
- Confirmação automática da declaração textual. `app/chamados/services/declaracao_texto.py:747-749`.
- Despacho e regularização do detalhe e do fio. `app/chamados/views.py:503-514`, `app/chamados/services/fio.py:818-834,946-969`.
- Transporte da confirmação pelo Resolver. `app/ponto/services/veredito_celula.py:310-315`.
- Formulários antigos. `app/templates/chamados/partials/_pergunta_card.html:85`, `app/templates/chamados/partials/modal_fio.html:305`, `app/templates/ponto/partials/_veredito_dia.html:24`.

## 2. Compatibilidade com consumidores residentes

**Nenhuma incompatibilidade de contrato encontrada no pouso A.** [nao verificado]

- O argumento novo é exclusivamente nomeado e possui valor padrão. As chamadas antigas continuam admissíveis. `app/chamados/services/validacao.py:705-707`.
- O estado `implausivel_sem_motivo` utiliza as chaves de retorno existentes. A casca antiga comunica a recusa pelo tratamento genérico de `ok=False`. `app/chamados/services/validacao.py:796-806`, `app/chamados/services/acoes_disputa.py:66-67`.
- O Resolver lê `ok`, `erros` e `msg`. A declaração textual propaga `ok`, `estado` e `msg`. `app/ponto/services/veredito_celula.py:310-315`, `app/chamados/services/declaracao_texto.py:747-749`.
- Os dois símbolos fornecedores são acrescentados sem ativação pelas portas antigas. Os avisos legados da regularização continuam pelos caminhos existentes. `app/chamados/services/acoes_disputa.py:13-16,130-156,188-205`, `app/chamados/services/fio.py:950-969`.

A alteração funcional alcançada pelos consumidores antigos é a recusa da confirmação implausível sem motivo. O caminho plausível e o aceite de folga conservam suas portas. `app/chamados/services/validacao.py:795-837,907-912`.

Durante a janela de publicação, workers integralmente antigos ainda podem executar a confirmação vulnerável. A exigência generalizada do motivo depende da substituição desses workers. `bin/deploy.sh:4-14,330-353`.

Substituição efetiva dos workers em produção [nao verificado].

## 3. REDs e mutantes

### REDs de mistura

| RED | Julgamento |
|---|---|
| Inline | Correto. POST real, controle plausível, recusa implausível e igualdade da foto. `app/chamados/tests/test_implausivel_exige_motivo.py:253-273`. |
| Resolver | Correto. POST real, controle de materialização e toast exato da recusa. `app/chamados/tests/test_implausivel_exige_motivo.py:285-304`. |
| Declaração textual | Correto. A proposta aceita pelo leitor da célula alcança o juiz da validação. Exige resposta preservada e ausência de aceite ou batida nova. `app/chamados/tests/test_implausivel_exige_motivo.py:307-357`. |
| Regularização | RED correto de disponibilidade do fornecedor. Na BASE, a ausência de `avisar_regularizacao` faz o teste falhar antes do POST. O controle curado exercita ambas as portas reais, inclusive a repetição do POST. `app/chamados/tests/test_implausivel_exige_motivo.py:365-430`. |

Os quatro aparecem como `FAIL` na BASE fornecida. A regularização possui uma limitação específica de prova, pois seu RED na BASE verifica primeiro a existência do símbolo. A preservação do comportamento das rotas é demonstrada pelo controle e pelo M3. `x_4_placar.txt:1-2,5`.

### Mutantes

| Mutante | Propriedade atingida pelo teste | Veredito | [nao verificado]
|---|---|---|
| M1 | Recusa obrigatória de motivo vazio nas portas reais. `test_implausivel_exige_motivo.py:111-127,253-354` | Morto |
| M2 | Trilha anterior ao plantio e aos pushes. `test_implausivel_exige_motivo.py:183-251` | Morto | [nao verificado]
| M3 | Preservação dos avisos legados durante A. `test_implausivel_exige_motivo.py:379-397,432-436` | Morto |
| M4 | Falha do registro impede o aceite. `test_implausivel_exige_motivo.py:168-223` | Morto |
| M5 | Retirada da trilha quando a validação é devolvida. `test_implausivel_exige_motivo.py:225-251` | Morto |

Os cinco mutantes registram falhas nos testes pertinentes, conforme `x_4_placar.txt:3-7`. Os arquivos da tabela estão em `app/chamados/tests/`. [nao verificado]

Tracebacks individuais das falhas e reprodução com módulos efetivamente residentes em processos de versões diferentes [nao verificado].

## 4. ENTRADA-COM-APETITE-V2 (5)

O corte vigente exige teto escrito e, quando ultrapassado, redução ou encerramento pela saída existente. `app/docs/CORTES.md:922`.

O teto original da P14 permanece [nao verificado]. O registro da obra já estabelece a saída simples, motivo obrigatório na porta existente acompanhado da trilha. `app/docs/BACKLOG.md:1143`.

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5) e MENOS-E-MAIS: reduzir ao pouso da mi7a2, com zero novas voltas de construção deste recorte | contestavel.** `app/docs/CORTES.md:922`, `CLAUDE.md:175-178`.

A confirmação fundamentada pelas interfaces depende da metade B. O encerramento integral da P14 ainda depende dessa entrega. `app/chamados/services/acoes_disputa.py:27-30`, `app/ponto/services/veredito_celula.py:310-315`.

## 5. LEI-AKITA e PRINCIPIO

- **Origem e escritor único — atendidos.** A exigência reside no escritor existente, que consulta o juiz existente. Juízes novos = 0. `app/chamados/services/validacao.py:795-837`, `app/docs/JUIZES.md:43`.
- **Dinheiro — nenhum bloqueio identificado no delta.** A guarda K6 permanece antes do plantio e é reconferida depois do ato. Impacto financeiro real [nao verificado]. `app/chamados/services/validacao.py:811-813,876-882`.
- **Mão dupla pelo recorte A.** Os caminhos atingidos estão fora da classificação padrão de mão única. A trava e a fronteira transacional existentes são preservadas. `bin/mao_unica.py:25-37,238-250`, `app/chamados/services/validacao.py:757-761`. Execução do classificador [nao verificado].
- **Regressão funcional — verde.** Controle de 172 testes, cinco mutantes mortos e inteira de 21.121 testes verde. `x_4_placar.txt:1-7`, `x_5_volta.txt:1`. [nao verificado]

**Condição entre pousos:** comprovar a saída dos workers antigos nas três cascas antes de publicar B. O deploy admite continuar quando não consegue listar os PIDs anteriores, e a prova de rota executa em processo próprio. `bin/deploy.sh:334-353,373-397`.

### Fila

- **+1 ESMERIL:** divergência textual preexistente entre detalhe e modal para disputa inexistente. `app/chamados/views.py:507`, `app/chamados/services/fio.py:834`.
- Seis itens herdados do laudo anterior, registrados em `app/docs/BACKLOG.md:1143`. Conteúdo individual e eventual sobreposição [nao verificado].

**Veredito: mi7a2 apta ao primeiro pouso ordenado, pelos contratos conferidos e pela volta fornecida.** `app/chamados/services/validacao.py:705-837`, `x_5_volta.txt:1`, `bin/deploy.sh:330-353`.

## 20/12 22:22 · sessao bb2381923785 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: opus final, conferir origem do push com GIT_DIR/GIT_WORK_TREE | onde: bin/trava_teste.sh:138

## Veredito dos quatro bloqueios

| Bloqueio | Veredito | Evidência |
|---|---|---|
| B1 | Fecha o contraexemplo original. A garantia universal do cwd permanece em fila. | `bin/trava_teste.sh:134-159` |
| B2 | Fecha. Consulta compartilhada, passiva e sem espera pela guarda. | `bin/trava_teste.sh:235-284` |
| B3 | Fecha. O observador captura a abertura transitória do inode. | `bin/tests/test_handoff_sessao.sh:377-399` |
| B4 | Fecha por inspeção dos caminhos executados. | `bin/tests/test_handoff_sessao.sh:172-205` |

## 1. B1 — Origem do push [nao verificado]

O wrapper resolve a raiz com `git rev-parse --show-toplevel` para localizar o script. O classificador usa o cwd herdado. O wrapper não executa `cd` nem transmite explicitamente a raiz resolvida. `bin/hooks.sh:75`, `bin/pre-push.sh:142-145`, `bin/trava_teste.sh:138`.

Considerando `CODEX_OBRA` ausente:

| Chamador | Resultado |
|---|---|
| Worktree `wt-codex-esmeril-da-fabrica-193551` | Classe 1, obra `ESMERIL-DA-FABRICA`. |
| Árvore principal | Classe 2, obra publicada como `?`. | [nao verificado]
| Subdiretório da worktree prioritária | Classe 1 se o caminho herdado contém o nome reconhecível da worktree. |
| `GIT_DIR/GIT_WORK_TREE` explícitos | Classe determinada pelo cwd efetivamente herdado. Se este divergir da worktree indicada pelo Git, pode sair classe 2 ou outra obra. A ocorrência dessa divergência em um push real [nao verificado]. | [nao verificado]

Fundamento dos quatro resultados: `bin/trava_teste.sh:134-159,302-303`, `bin/disjuntor.py:172,178-179,3335-3348`, `app/docs/CORTES.json:1823,2971`.

`bin/pos_push.sh` termina após atualizar e commitar o derivado. O push ocorre em `bin/push.sh`, que primeiro entra na raiz correspondente ao próprio script. `bin/pos_push.sh:16-39`, `bin/push.sh:5-9`.

**FILA 1 — Garantia da origem.** O RED planta diretamente o cwd desejado e invoca a trava. A propriedade do Git que justificaria o comentário de universalidade permanece [nao verificado]. O caso original da worktree prioritária está coberto. Uma classificação errada causada por outro cwd no hook real permanece [nao verificado]. `bin/tests/test_trava_teste.sh:272-295`, `bin/trava_teste.sh:136-139`.

## 2. B2 — Consulta e leitores do rc 76

**FECHA.** A consulta abre a guarda em leitura, usa `LOCK_SH | LOCK_NB` e devolve a fotografia filtrada. A publicação persistente permanece no caminho do escritor. `bin/trava_teste.sh:186-210,235-284`.

| Leitor | Tratamento |
|---|---|
| Handoff | Qualquer rc diferente de zero produz **INDETERMINADA**. `bin/handoff_sessao.sh:263-273` |
| PreCompact manual e automático | Ambos chamam o handoff acima. `.claude/settings.json:14-32` |
| SessionStart | Exibe o documento produzido pelo handoff. `.claude/settings.json:40,53` |
| Stop | Consulta a data do handoff para o rito de CLEAR. `bin/hook_stop_fila1.py:1267-1271,1506` |
| Selo da trava | Repete rc 76 com limite de tentativas. A ausência da fila esperada reprova o teste. `bin/tests/test_trava_teste.sh:133-143,199-211,224-227` |
| Selo do handoff | Cobra expressamente rc 76, texto INDETERMINADA e conclusão dentro do timeout. `bin/tests/test_handoff_sessao.sh:347-355,416-425` |

Outro consumidor executável de `trava_teste.sh --quem` fora dos caminhos identificados [nao verificado].

**FILA 2 — Diagnóstico de falhas.** O `except (OSError, ValueError)` converte guarda ocupada, falha de permissão e erro sintático do JSON em rc 76. Isso corresponde ao estado conservador INDETERMINADA declarado em D2. A causa específica desaparece da resposta. JSON válido com estrutura inválida ainda pode produzir outro rc de falha. `bin/trava_teste.sh:178-189,253-284`.

Há também tratamento anterior em `vivo()` que interpreta falha de leitura de `/proc` como morte do bilhete. A ocorrência de erro de permissão nesse caminho [nao verificado]. `bin/trava_teste.sh:60-70`.

## 3. Estado persistente após a consulta

A fila retornada é filtrada em memória por PID, identidade de nascimento e prazo. O próximo escritor aplica a mesma filtragem antes de eleger a cabeça da fila. `bin/trava_teste.sh:65-70,186-210,235-250,297-308`.

Leitor produtivo direto de `.fila` fora dessa implementação [nao verificado]. O selo verifica expressamente que o bilhete morto permanece no arquivo durante a consulta e desaparece após a atuação do escritor. `bin/tests/test_handoff_sessao.sh:368-375,394-403,439-442`.

**FILA 3 — Titular antigo.** O titular persistente pode sobreviver à liberação da VM. Sua apresentação compara somente o PID com o dono encontrado em `/proc/locks`. Há risco de atribuição incorreta caso uma aquisição legada reutilize aquele PID. Ocorrência efetiva [nao verificado]. `bin/trava_teste.sh:235-249,316-317`.

## 4. B3 e B4 — Mordida e isolamento

**B3 fecha.** A sequência do ensaio é:

1. Inscrição de A, aquisição da guarda pelo selo e confirmação de A parado.
2. Liberação de H e `wait` do seu processo.
3. Instalação do watch, abertura de controle e consumo do evento.
4. Execução síncrona da consulta e do handoff, seguida da cobrança de ausência de abertura.

`bin/tests/test_handoff_sessao.sh:304-326,377-399`.

O watch está armado antes das duas chamadas observadas. A abertura por `tenta_vez()` passa por `os.open` e gera o evento cobrado, mesmo quando o descritor fecha antes da resposta. `bin/trava_teste.sh:265-272`, `bin/tests/test_handoff_sessao.sh:382-399`.

**B4 fecha.** Os dois scripts são reapontados antes da primeira execução, com abortamento caso permaneça o literal da trava global. As execuções posteriores usam a fixture. O selo da trava faz conferência equivalente. `bin/tests/test_handoff_sessao.sh:172-205,347-355`, `bin/tests/test_trava_teste.sh:101-119`.

O reapontamento global também cobre o literal do handoff antigo quando transplantado para a base. Execução efetiva sobre a base main [nao verificado]. A rede fornecida transplantou os selos para t1. `x_6_rede.txt:29`.

## 5. Mutantes e mordidas

Os resultados cruzados são coerentes com as responsabilidades de cada selo. `x_6_rede.txt:1-19`.

| Mutante | Selo que deve mordê-lo | Cobrança |
|---|---|---|
| M1–M3 | Trava | Precedência, FIFO, morte. `bin/tests/test_trava_teste.sh:252-314` |
| M4 | Handoff | Abertura do inode. `bin/tests/test_handoff_sessao.sh:399` |
| M5 | Trava | Identidade, classe e precedência do push. `bin/tests/test_trava_teste.sh:290-295` |
| M6 | Handoff | Guarda ocupada e prazo da consulta. `bin/tests/test_handoff_sessao.sh:416-425` |
| M7 | Handoff | Preservação do estado persistente. `bin/tests/test_handoff_sessao.sh:403` |
| M8 | Handoff | Ausência de criação de estado. `bin/tests/test_handoff_sessao.sh:193-205` |
| M9 | Handoff | Criação inicial indevida e abertura transitória. `bin/tests/test_handoff_sessao.sh:193-197,382-399` |

**FILA 4 — Prova da rede.** M9 pode morrer já na consulta inicial por criar o inode. A asserção específica que matou cada mutante permanece [nao verificado]. O placar confirma os rc esperados. `x_6_rede.txt:1-19`.

## 6. Achados remanescentes

- **FILA 5 — Transição.** Cópias legadas podem concorrer pelo inode sem participar da eleição por bilhetes. Drenagem efetiva [nao verificado]. `bin/trava_teste.sh:21,265-272`.
- **FILA 6 — Dependência temporal.** Continuam os ensaios antigos com liberação por `sleep 1` e `sleep 3`. Os novos ensaios de ordem e espiada sincronizam pelas inscrições, arquivos e sinais. `bin/tests/test_trava_teste.sh:145-168,199-219`, `bin/tests/test_handoff_sessao.sh:314-326`.
- **FILA 7 — Cobertura das fixtures vizinhas.** `test_hook_stop_borda` e `test_disco_estado` continuam sem copiar a nova dependência. Seus vereditos ficaram verdes na rede fornecida. Também há fixtures equivalentes nos selos de espera e censo, cujos resultados [nao verificado]. `bin/tests/test_hook_stop_borda.sh:226,353`, `bin/tests/test_disco_estado.sh:571-584`, `bin/tests/test_hook_esperando_com_prova.sh:199-202,228-236`, `bin/tests/test_censo_antes_da_vaga.sh:1750-1754`, `x_6_rede.txt:18-19`.

## 7. Classes históricas de reprovação

A eleição conserva uma fonte documental da precedência, um escritor de `.fila` e a ordem de aquisição guarda → VM. O novo rc possui leitor efetivo. Os dois selos são alcançados pelo laço da régua. `bin/trava_teste.sh:113-164,193-210,298-332`, `bin/handoff_sessao.sh:263-273`, `bin/regua.sh:138`.

**Laudo t2 sem bloqueio demonstrado**, com a ressalva da origem do push indicada na FILA 1. O rito pétreo exige a conferência final do opus e o `APROVA-DIFF` antes do merge. `bin/codex_pergunta.sh:345-358`, `CLAUDE.md:301-303`.

Hash Git da cópia e resultados de produção independentes [nao verificado]. Nenhum arquivo foi alterado e nenhum selo foi executado nesta verificação.

## 20/12 22:21 · sessao b26739994d1c · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | fila 4 | proximo: devolver ao construtor | onde: bin/tests/test_handoff_sessao.sh:189

## Bloqueante

**BLOQUEIA 1 — A cura do isolamento retirou uma mordida anterior do selo pétreo.**

Na t1, a primeira execução do handoff exercitava a resolução padrão da raiz. Na t2, todas as execuções do selo fornecem explicitamente `HANDOFF_RAIZ`. O PreCompact continua chamando o handoff sem fornecer essa variável. `bin/tests/test_handoff_sessao.sh:173` (t1, trecho removido em x_2), `bin/tests/test_handoff_sessao.sh:189,329`, `.claude/settings.json:20,29`.

Contraexemplo por inspeção. Em `bin/handoff_sessao.sh:50`, substituir:

```python
RAIZ = os.environ.get('HANDOFF_RAIZ') or os.getcwd()
```

por:

```python
RAIZ = os.environ.get('HANDOFF_RAIZ') or None
```

Na invocação padrão, a linha seguinte levantaria `TypeError` antes de publicar três seções obrigatórias. O selo anterior cobrava essas seções. Todas as execuções do selo atual contornam o ramo defeituoso mediante a variável de ambiente. `bin/handoff_sessao.sh:50-64,94,154`, `bin/tests/test_handoff_sessao.sh:189,213-216,329`.

A perda de cobertura é demonstrável pelo fluxo. A execução desse mutante [nao verificado].

A cura cabe na própria fixture isolada, exercitando também a invocação sem `HANDOFF_RAIZ`. `bin/handoff_sessao.sh:17,35,50`.

## 1. B1 — Identidade do push [nao verificado]

**Fechado para o contraexemplo original da t1.**

O classificador usa agora o diretório corrente para identificar a obra do pre-push. O casamento reutiliza o reconhecedor existente de nomes de worktrees. `bin/trava_teste.sh:134-160`, `bin/disjuntor.py:3325-3348`.

Considerando `CODEX_OBRA` ausente:

| Caminho | Obra e classe |
|---|---|
| Worktree `wt-codex-esmeril-da-fabrica-000001` | ESMERIL-DA-FABRICA, classe 1. `bin/trava_teste.sh:138-153`. |
| Árvore principal | Obra `?`, classe 2, conforme a precedência reservada ao push. `bin/trava_teste.sh:155-159,302-303`. |
| Subdiretório ordinário da worktree | O caminho conserva o componente identificador da worktree, reconhecido pela expressão existente. ESMERIL-DA-FABRICA, classe 1. `bin/disjuntor.py:172,3335-3348`. |
| `GIT_DIR/GIT_WORK_TREE` explícitos | Depende do cwd efetivamente entregue pelo Git ao hook. A coincidência universal com a worktree selecionada [nao verificado]. `bin/hooks.sh:75`, `bin/trava_teste.sh:138`. |
| `bin/pos_push.sh` | Executa fetch e eventualmente commit. O push antecedente pertence a `bin/push.sh`, que muda para a raiz do próprio script. `bin/pos_push.sh:16-38`, `bin/push.sh:5-9`. |

**FILA 1 — Universalidade do cwd ainda sem prova.** O wrapper conhece a raiz mediante `git rev-parse --show-toplevel`, mas apenas a utiliza para localizar o script. O RED entra diretamente no diretório escolhido e chama a trava, sem executar o hook. Se o cwd entregue for a árvore principal enquanto a worktree selecionada identifica ESMERIL, o resultado será classe 2, obra `?`. A ocorrência dessa divergência num push efetivo [nao verificado]. `bin/hooks.sh:75`, `bin/pre-push.sh:142-145`, `bin/tests/test_trava_teste.sh:283-295`.

## 2. B2 — Consulta e leitores

**Fechado.** `--quem` abre a guarda para leitura, usa `LOCK_SH | LOCK_NB` e calcula a fila viva em memória. A publicação permanece no escritor. `bin/trava_teste.sh:186-210,235-284`.

| Leitor | Tratamento do rc 76 |
|---|---|
| Handoff | Publica `INDETERMINADA` e marca `_tomado=1`. `bin/handoff_sessao.sh:263-273`. |
| PreCompact manual e automático | Chama o handoff, que trata a falha da consulta. `.claude/settings.json:14-32`. |
| SessionStart | Lê o painel publicado. `.claude/settings.json:34-55`. |
| Stop | Consulta o mtime do handoff para o rito do clear. `bin/hook_stop_fila1.py:1267-1271`. |
| Disco | Possui fotografia e leitura próprias. `bin/disco_estado.py:341-375,461-475`. |
| Selos | Repetem consultas indeterminadas ou exigem explicitamente rc 76. `bin/tests/test_trava_teste.sh:133-143,199-211`, `bin/tests/test_handoff_sessao.sh:307-312,418-425`. |

Outros consumidores externos à cópia [nao verificado].

O `except (OSError, ValueError)` também converte falha de permissão e JSON sintaticamente corrompido em rc 76. Isso cumpre o estado indeterminado declarado em D2. A causa específica fica indisponível ao leitor, mas a resposta distingue falha de leitura de `livre`. `bin/trava_teste.sh:178-183,275-284`.

## 3. B2 — Estado persistente

A consulta omite bilhetes mortos e vencidos. O próximo escritor poda a fila sob guarda exclusiva. O titular apresentado continua condicionado ao proprietário do inode consultado em `/proc/locks`. `bin/trava_teste.sh:65-70,186-210,213-250`.

Na busca aos leitores de `.fila` da cópia, encontrei o próprio instrumento e a fixture que verifica a persistência e posterior limpeza. Nenhum leitor produtivo adicional identificado. `bin/trava_teste.sh:55,178-183`, `bin/tests/test_handoff_sessao.sh:341,368-375,442`.

Leitores externos à cópia [nao verificado].

## 4. B3 e B4 — Mordida e isolamento

**B3 fechado.**

- A permanece parada fora da guarda, confirmada pelo estado do processo. H termina antes da consulta. `bin/tests/test_handoff_sessao.sh:313-326`.
- O watch é armado antes do controle positivo e das duas consultas. O evento de controle é consumido antes da espiada. `bin/tests/test_handoff_sessao.sh:382-399`.
- A aquisição transitória de M9 passa por `os.open`, portanto sua abertura fica registrada mesmo quando o descritor fecha antes da resposta. A mordida independe da duração da aquisição. `bin/trava_teste.sh:265-272`, `bin/tests/test_handoff_sessao.sh:384-399`.

O caso de guarda ocupada também possui sincronização explícita via `waitpid(WUNTRACED)`. `bin/tests/test_handoff_sessao.sh:409-425`.

**B4 fechado quanto à trava global.**

Os caminhos são substituídos antes da primeira execução. A permanência do literal global nos scripts copiados aborta o ensaio. Isso cobre também a abertura introduzida por M4. `bin/tests/test_handoff_sessao.sh:172-200`, `bin/tests/test_trava_teste.sh:101-119`.

O RED informado transplanta os selos para a t1. `x_6_rede.txt:30`. O isolamento de uma execução sobre a base main `02f8a79ea` [nao verificado].

A regressão de cobertura causada pela mudança da primeira execução permanece no bloqueante deste laudo.

## 5. Mutantes e vizinhos

| Mutante | Placar | Julgamento |
|---|---|---|
| M1–M3 | Trava rc 1 | Precedência, FIFO e morte continuam cobrados. `bin/tests/test_trava_teste.sh:252-258,297-314`. |
| M4 | Handoff rc 1 | Aquisição pelo executável coberta pelo vigia do inode. `bin/tests/test_handoff_sessao.sh:382-399`. |
| M5 | Trava rc 1, handoff rc 0 | Esperado. O caso de identidade do push está no selo da trava. `bin/tests/test_trava_teste.sh:272-295`. |
| M6 | Handoff rc 1, trava rc 0 | Esperado. A guarda deliberadamente presa está no handoff. `bin/tests/test_handoff_sessao.sh:409-425`. |
| M7 | Handoff rc 1, trava rc 0 | Esperado. A preservação do arquivo é cobrada no handoff. `bin/tests/test_handoff_sessao.sh:357-403`. |
| M8 | Handoff rc 1, trava rc 0 | Esperado. A ausência inicial de estado é cobrada no handoff. `bin/tests/test_handoff_sessao.sh:193-205`. |
| M9 | Handoff rc 1, trava rc 0 | Esperado. A abertura transitória é cobrada pelo inotify. `bin/tests/test_handoff_sessao.sh:382-399`. |

Resultados fornecidos em `x_6_rede.txt:1-14`. As diferenças de rc entre os dois selos são coerentes com suas respectivas cobranças.

**FILA 4 da t1 — Encerrada quanto à regressão de veredito.** Os dois vizinhos ficaram verdes. Suas fixtures continuam sem `trava_teste.sh`, mas suas asserções cobram o topo, a leitura única e o disco. `x_6_rede.txt:19-20`, `bin/tests/test_hook_stop_borda.sh:226-240,353-365`, `bin/tests/test_disco_estado.sh:571-584`.

## 6. Demais achados de fila

- **FILA 2 — Transição.** Cópias antigas podem concorrer diretamente pelo inode durante a drenagem. Drenagem efetiva [nao verificado]. `bin/trava_teste.sh:213-228,265-272`.
- **FILA 3 — Prova da rede.** O placar comprova os rc informados. A mensagem específica responsável pela morte de cada mutante, inclusive se M9 morreu também pela asserção do inotify, [nao verificado]. `x_6_rede.txt:1-20`.
- **FILA 4 — Sincronização anterior.** Permanecem os ensaios de serialização e prazo dependentes de `sleep 1` e `sleep 3`. Os REDs novos utilizam sinais e inscrições observadas. `bin/tests/test_trava_teste.sh:145-168,272-295`.

## 7. Veredito

B2, B3 e B4 têm suas curas demonstradas no código. B1 resolve o caso original da t1, com a ressalva registrada na FILA 1. A regressão de cobertura da invocação padrão do handoff impede o verde desta volta. `bin/trava_teste.sh:138-160,253-284`, `bin/tests/test_handoff_sessao.sh:172-205,382-425,189`.

Permanece obrigatório o opus final com `APROVA-DIFF`, após a cura do bloqueante. `bin/codex_pergunta.sh:345-358`, `CLAUDE.md:293-303`.

Conferência integral contra main e identidade Git dos hashes [nao verificado]. O anexo x_1 veio vazio, e a cópia disponibilizada não contém metadados Git. Nenhum selo foi executado neste laudo.

_5985 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
