# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 14:33** · publicado em **23/12/2026 14:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 14:33 · sessao 3d3a26933367 · - · - · origem=Ronald (tmux)

**Mesma classe: sim. Dois pousos: cabe**, como publicação ordenada da mesma entrega.

- Ambos os laudos classificam a reprovação como `ACHADO`. O primeiro identifica “regressao criada por esta volta, com produtor em producao”. O segundo identifica “a FORMA DE POUSAR”. Ambos são regressões em portões obrigatórios introduzidas pela entrega, com causas imediatas distintas. (x_1, x_2, `CLAUDE.md:166-170`).
- O teto permanece uma volta e uma leitura. A divisão de publicação cabe na decisão técnica por dependência, prevista na PARADA 5. Uma construção adicional que altere o desenho excederia o teto. (`CLAUDE.md:231-235`, `:277-281`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`, `app/docs/RELATO.md:1536`).
- P14 estabeleceu “mi7 em dois pousos pelo deploy existente (fornecedores compativeis, depois consumidores)”. Ronald posteriormente confirmou o pouso daquele caso. A precedência técnica existe, sem constituir dispensa geral de teto. (`app/docs/RELATO.md:1063-1064`, `:2384`, `:2424`, `:2431`, `app/docs/CORTES.md:979-980`).
- Cada árvore requer sua aprovação independente e suite verde. O B3 de ACHADO admite a aprovação de novo opus final com `ERRO-BOBO` no handback. (`.claude/skills/paradas-e-avais/SKILL.md:20-28`, `CLAUDE.md:175-178`).
- O menor caminho é publicar fornecedores antes dos consumidores. O próprio checador determina “A CURA, quando ele acusa, e uma so: `bin/deploy.sh`. Nao se ‘ajusta o selo’.” (`bin/import_tardio_contra_o_ar.py:20,215`).
- Entre pousos, cabe aviso simples ao DP/admin sobre a marca registrada ainda sem efeito na cobrança. A conclusão de B depende da troca comprovada dos workers, mesmo no mesmo dia. (`CLAUDE.md:270-272`, `bin/deploy.sh:330-351`, `app/folha/admin.py:49-56`).
- Há incompatibilidades de mistura além dos imports. A assinatura `excluidos`, as novas chaves JSON e `holerite_publicado` devem preceder seus consumidores. (`app/chamados/services/cobranca_folha.py:39`, `app/chamados/views_cobrar.py:36,104,112`, `app/templates/chamados/painel_gestao.html:70`, `app/ponto/management/commands/materializar_turnos.py:41`, `app/ponto/services/fechamento.py:1937`). Prova executada [nao verificado].
- Reverter B preserva cadastro, marcas e inventário. Reverter também A preserva a tabela física pela migration, mas retira modelo e inventário. Manter `TEXTO` sem modelo também falha. Isentar colunas de texto livre pode silenciar o selo e deixar motivos crus. A reversão integral segura permanece [nao verificado]. (`app/folha/migrations/0014_competenciapagaforadosistema.py:46-49`, `bin/inventario_pessoal_dos_modelos.py:52-60`, `bin/sombra_selo_pessoal.py:24-36,74-80`, `bin/sombra_mascara_pessoal.py:44-64`).

## 23/12 14:32 · sessao 10cc82941b0b · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: concluir inteira_k1r7, medir sombra, conferir 09, rodar selos de host e smoke da cobrança | onde: app/folha/services/competencia_paga.py:23

Os mecanismos dos quatro bloqueios anteriores foram retirados. A marca altera a cobrança e o marco de pagamento. As portas do dia e da HE voltaram às autoridades K6 e K9. `app/folha/export.py:732`, `app/chamados/services/vigia_fio.py:852`.

A cópia não contém metadados Git. A identidade dos hashes e a igualdade byte a byte contra a main estão **[nao verificado]**. A comparação abaixo usa x_1, x_3 e o código presente.

## 1. Lista fechada

O censo de produção encontrou estes consumidores.

| Consumidor | Uso | Onde |
|---|---|---|
| K10 individual e lote | Consulta marca ativa e TXT | `app/folha/services/competencia_paga.py:23-63` |
| Cobrança | Exclui chamado com motivo e destino | `app/chamados/services/cobranca_folha.py:78-82` |
| Cobrança individual e massa | Consulta a mesma regra antes do push | `app/chamados/views_cobrar.py:36,104` |
| Marcos | Expõe pagamento e sua fonte | `app/ponto/services/fechamento.py:1920-1937` |
| Admin | Cadastro e desfazimento | `app/folha/admin.py:49-56` |
| Pré-fechamento | Imprime marco e violações | `app/folha/management/commands/pre_fechamento.py:74-76` |

Dois consumidores indiretos merecem atenção. A guarda financeira lê exclusivamente `exportada`. A materialização lê `exportada` e `holerite_publicado`. A marca isolada não altera esses predicados. `app/ponto/services/fechamento.py:1902,1926`, `app/ponto/management/commands/materializar_turnos.py:39-42`.

**Lista de produção apresentada em x_1**, integralmente contida na autorização de x_2:

```text
app/chamados/services/cobranca_folha.py
app/chamados/views_cobrar.py
app/core/censo_escritas.py
app/core/juizes.py
app/core/portas.py
app/folha/admin.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/models.py
app/folha/services/competencia_paga.py
app/ponto/services/fechamento.py
app/ponto/management/commands/materializar_turnos.py
app/templates/chamados/painel_gestao.html
```

A confirmação independente da lista contra `b83ca672` está [nao verificado].

A alteração adicional de inventário está presente na cópia, cobrindo os dois motivos livres. `bin/sombra_regras_pessoais.py:107`.

## 2. B1 a B4

| Bloqueio anterior | Caminho atual | Resultado |
|---|---|---|
| B1 — Folga gravada sem correção da célula | Cartão → validação → declaração pelo K6 → `lancar_folga` → regeneração pelo K9 → fechamento da pergunta | Resolvido. `app/chamados/views.py:534`, `app/ponto/services/declarar_dia.py:116,221`, `app/escala/folgas.py:534-536`, `app/folha/export.py:732-742`, `app/chamados/services/validacao.py:598-606` |
| B2 — HE atravessando a marcação | Consumidor → `decidir_eventos` → `recusar_ponta_pequena` → composição de entrega pelo K6 | Resolvido. A marca deixou de ser condição da decisão. `app/chamados/reconciliador.py:1718`, `app/ponto/portas/he.py:386-397`, `app/chamados/services/vigia_fio.py:852-861` |
| B3 — Regeneração após conclusão da marca | Signal de vigência → regeneração → competências exportadas → K9 → escrita da célula | Resolvido. A marca deixou de integrar `_exp`. `app/escala/signals.py:69-75`, `app/ponto/management/commands/gerar_celulas.py:182`, `app/ponto/portas/celula.py:254,354-375` |
| B4 — Evento consumido sem oportunidade de decisão após desfazer | Ponta pequena → K6 → decisão → baixa do evento | Resolvido. A marca deixou de provocar o descarte da oportunidade. `app/ponto/services/ponta_pequena.py:58-59,94-106`, `app/chamados/reconciliador.py:1718,1732` |

Os demais caminhos conferidos também recuperaram a fronteira da entrega:

- Cartório, fábrica e emissão de perguntas leem a composição K6. `app/ponto/services/cartorio.py:1431`, `app/chamados/services/fabrica_da_celula.py:233`, `app/chamados/services/disputa_emissao.py:1231,2150`.
- Abandono provisório consulta K6. `app/ponto/management/commands/marcar_abandono_provisorio.py:99`.
- Retrato da HE anterior consulta K6, compartilhado pela central, pelo cadastro e pela pauta de folga. `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/services/gestao_he.py:477`, `app/escala/services/cadastro_realidade.py:633`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:96`.
- Tarefa administrativa consulta K6 com as exportações carregadas. `app/chamados/services/tarefa_do_dia.py:612-639,743`.

## 3. Competência sem marca

`empresas_exportadas_no_escopo` conserva as quatro populações de consulta, inclusive conjuntos explícitos vazios, e retorna empresas pelo campo `exportada`. `app/ponto/services/fechamento.py:1880-1902`.

| Sítio | Resultado |
|---|---|
| Cobrança em massa | Preserva exclusão por TXT vigente e ausência de data. `app/chamados/services/cobranca_folha.py:65-82` |
| Cobrança individual | Passa a excluir TXT vigente. Sem data continua podendo cobrar. Diferença prevista pela integração da cobrança. `app/chamados/views_cobrar.py:36-52` |
| `anotar_vigencia` | O modo padrão conserva a consulta ao acervo e o desempate por `(gerado_em, pk)`. O modo completo usa as mesmas linhas entregues ao K6. `app/folha/models.py:233-259` |
| Marcos | TXT sozinho passa a indicar pagamento. Holerite sozinho permanece evidência individual. `app/ponto/services/fechamento.py:1926-1937` |
| Materialização | Reproduz os impedimentos anteriores por TXT e holerite publicado. `app/ponto/management/commands/materializar_turnos.py:37-48` |
| Censo de escritas | Reconhece gravações de ModelAdmin e preserva a inferência anterior das demais escritas. `app/core/censo_escritas.py:465-468,589-627` |

A 09 conserva a guarda condicionada à exportação, com reconfirmação antes da escrita. A 10 continua fora dela. `app/ponto/services/fechamento.py:39-53,1124-1148,1959-1963`.

Os controles da 10 marcada exigem recálculo efetivo e mudança das horas gravadas de 123 para zero. `app/folha/tests/test_competencia_paga_lote2.py:106-117`.

## 4. Marca ativa sem TXT e desfazimento

A cobrança individual retorna recusa com motivo `paga_fora` e destino DP antes do push. O lote exclui o chamado antes de formar o conjunto de colaboradores a cobrar. `app/chamados/views_cobrar.py:34-41,100-112`.

O marco devolve `paga=True`, `exportada=False` e `fonte_pagamento='paga_fora_do_sistema'`. `app/ponto/services/fechamento.py:1920-1937`.

Desfazer preserva a linha histórica, inativa a marca e restaura a elegibilidade da cobrança, sujeita às condições ordinárias. Os três testes HTTP verificam prévia, massa e individual após desfazer. `app/folha/services/competencia_paga.py:116-137`, `app/folha/tests/test_consumidores_competencia_paga.py:717-758`.

**FILA 1 — Marco visual parcialmente integrado.** A prévia identifica pagamento externo, e o admin apresenta o cadastro. O censo encontrou o marco consolidado sendo exibido pelo comando `pre_fechamento`, sem consumidor identificado nas telas de relatórios. A distinção visual completa entre paga e exportada permanece por demonstrar. `app/templates/chamados/painel_gestao.html:69-74`, `app/folha/admin.py:14-18`, `app/folha/management/commands/pre_fechamento.py:74-76`.

## 5. K10 individual e lote

O individual delega integralmente ao lote de uma tripla. `_tripla` normaliza objeto Empresa, identificador numérico e texto numérico. `app/folha/services/competencia_paga.py:23-27,66-68`.

| Caso | Fonte |
|---|---|
| Empresa `None` ou inexistente | `None` |
| TXT vigente | `exportacao` |
| TXT revogado, sem marca ativa | `None` |
| Marca ativa sem TXT vigente | `paga_fora_do_sistema` |
| Marca inativa sem TXT vigente | `None` |
| TXT vigente e marca ativa | `exportacao` |

As respostas decorrem de `app/folha/services/competencia_paga.py:38-63` e `app/folha/export.py:694-708`.

**FILA 2 — Corrida na cobrança.** Há uma resposta composta de duas consultas. Considere TXT vigente e ausência de marca na primeira consulta. Entre consultas, registra-se a marca e revoga-se o TXT. O K10 pode responder competência aberta, embora sempre tenha existido uma das evidências de pagamento. Além disso, uma marcação posterior à seleção pode deixar passar um push já selecionado. Os produtores são as duas portas de cobrança. `app/folha/services/competencia_paga.py:46-62`, `app/chamados/views_cobrar.py:36-63,100-146`.

O teste de substituição concorrente de TXT cobre a eleição sobre o acervo já lido. A alternância concorrente entre as duas fontes de pagamento permanece sem prova de teste. `app/folha/tests/test_competencia_ja_paga.py:86-106,150-156`.

## 6. Migration

- A reversão de estado preserva fisicamente tabela e histórico. A reaplicação verifica colunas, índice parcial válido e chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A restrição única parcial garante uma marca ativa por empresa, mês e ano. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A criação é de tabela nova. Existem referências à Empresa e ao usuário. Duração e bloqueios efetivos em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.
- A dependência aponta para a 0013 presente na cópia e para o modelo de usuário configurado. Compatibilidade independente com o hash da main [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:53-56`.

Há testes da ida, volta, reaplicação e rejeição de estrutura incompleta. `app/folha/tests/test_competencia_ja_paga.py:444-532`, `app/folha/tests/test_competencia_paga_lote2.py:117-141`.

## 7. Admin e trilha

- Permissão de alteração exige permissão do ModelAdmin e marca ativa. `app/folha/admin.py:34-35`.
- Motivo obrigatório no formulário e novamente na porta. `app/folha/admin.py:8-9`, `app/folha/services/competencia_paga.py:71-75`.
- Exclusão pela tela recusada. Campos históricos protegidos contra alteração direta. `app/folha/admin.py:19-38`.
- Outro administrador autorizado pode desfazer a marca. O teste faz precisamente esse ato e verifica que os campos de empresa, mês e ano enviados indevidamente são ignorados. `app/folha/tests/test_competencia_ja_paga.py:253-279`.
- Marcação e desfazimento são transacionais, serializados pela Empresa, com auditoria estrita e fotografia do antes/depois. `app/folha/services/competencia_paga.py:93-137`, `app/core/observ.py:98-110,152`.

A falha simulada da auditoria exige rollback integral de ambos os atos. `app/folha/tests/test_competencia_ja_paga.py:426-440`.

## 8. Testes e mutantes [nao verificado]

Os dois dublês corrigidos preservam suas provas:

- **E4 backfill.** A assinatura aceita `exportacoes=` e repassa ao K6 real. Permanecem as asserções de entrega visível após reversão, recusa integral e preservação do TXT, mensal e estado. `app/chamados/tests/test_e4_backfill.py:214-219,250-270`.
- **Feriado C11N.** O dublê repassa `exportacoes=` e continua registrando a resposta do K6. As asserções exigem consulta antes do update e ausência de update quando entregue. `app/ponto/tests/test_feriado_guarda_c11n.py:221-239`.

**FILA 3 — Asserção antiga perdeu força.** `test_MORDE_a_maquina_em_ordem_nao_tem_violacao` passou a esperar `marco='paga'` mesmo depois de trancar. Isso é coerente com a nova precedência, mas deixou de provar que `m['trancada']` efetivamente passou a verdadeiro na competência exportada. O produtor é a composição dos marcos. `app/ponto/tests/test_marco_da_competencia.py:53-61`, `app/ponto/services/fechamento.py:1927-1930`.

### Mutantes

O x_5 relata 12 mutantes mortos. A execução independente está [nao verificado]. As asserções correspondentes existem:

| Mutante | Testemunha da mordida |
|---|---|
| M1 — K9 lê marca | `app/folha/tests/test_competencia_ja_paga.py:196-200` |
| M2 — Composição compartilhada | `app/folha/tests/test_consumidores_competencia_paga.py:608,760-798` |
| M3 — Ponta pequena | `app/folha/tests/test_consumidores_competencia_paga.py:200,290` |
| M4 — Porta HE | `app/folha/tests/test_consumidores_competencia_paga.py:223-252` |
| M5 — Abandono | `app/folha/tests/test_consumidores_competencia_paga.py:332-354` |
| M6 — Materialização | `app/folha/tests/test_consumidores_competencia_paga.py:644-675` |
| M7 — Retrato HE | `app/folha/tests/test_consumidores_competencia_paga.py:135-190` |
| M8 — Tarefa do dia | `app/folha/tests/test_consumidores_competencia_paga.py:799-831` |
| M9 — Cobrança | `app/folha/tests/test_consumidores_competencia_paga.py:707-758` |
| M10 — Marco visual | `app/ponto/tests/test_marco_da_competencia.py:84-95` |
| M11 — K10 individual separado | `app/folha/tests/test_competencia_ja_paga.py:103-148` |
| M12 — K10 individual ignora marca | `app/folha/tests/test_competencia_ja_paga.py:282-306` |

M2 e M4 também registraram erros, acompanhados de falhas de asserção pertinentes. A causa exata dos erros e a correspondência de cada traceback estão [nao verificado].

O material apresentado ainda não demonstra testes de permissões com funcionários comuns, transações concorrentes reais de marcação/desfazimento e renderização da lista de exclusões em navegador. [nao verificado] [nao verificado]

## 9. Prévia da cobrança

- O escape está correto pelo caminho `hxConfirm` → `hxConfirmar` → `textContent`. `app/templates/chamados/painel_gestao.html:75`, `app/templates/core/_dialogo.html:190,223-226`.
- Zero excluídos produz lista vazia, sem cabeçalho adicional. `app/templates/chamados/painel_gestao.html:70-74`.
- Centenas de exclusões têm texto rolável com altura máxima de `60vh` e quebra de palavras. `app/templates/chamados/painel_gestao.html:39`.

**Smoke de clique necessário**, incluindo celular, zero exclusões, centenas de exclusões e cancelamento. Comportamento efetivo no navegador [nao verificado].

## 10. Órfãos, mapas e corte da 10

**FILA 4 — Mapa detalhado e prosa desatualizados.** K10 está corretamente registrado e consta dos mapas gerais de juízes. O mapa detalhado da bolha folha ainda omite sua inscrição. Há também comentário atribuindo o marco `paga` ao holerite, e o retorno documentado de `marcos_da_competencia` omite os dois campos novos. `app/core/juizes.py:189,364-367`, `app/docs/MAPA-JUIZES.md:130`, `app/docs/MAPA/folha.md:5-18`, `app/ponto/management/commands/passivo_disputa_retro.py:37`, `app/ponto/services/fechamento.py:1906`.

A função `marco_da_competencia` permanece sem chamador de produção identificado no censo. Sua utilização nos testes continua presente. `app/ponto/services/fechamento.py:1946-1948`, `app/ponto/tests/test_marco_da_competencia.py:58`.

O registro literal do nascimento do K10 já consta em CORTES. `app/docs/CORTES.md:697`.

**FILA 5 — Diferença devido × pago externo.** O corte da 10 determina o destino DP. O produtor existente da pauta comparativa exclui competências sem TXT vigente. Os valores efetivamente pagos externamente e outro produtor dessa lista estão [nao verificado]. `app/docs/PROMPTS.md:2967`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`.

## Próximo

Conforme os dados fornecidos, a inteira_k1r6 terminou com 21.608 testes e zero vermelhos, o recorte teve zero mutantes vivos e o inventário passou após a inclusão dos dois campos. A execução independente e o resultado final da inteira_k1r7 estão [nao verificado]. [nao verificado]

Restam a certificação da junção que pousa, a sombra antes/depois/desfazimento, a comparação com 1.134 chamados e 620 colaboradores, a integridade da 09 e os selos de host. [nao verificado]

Parecer entregue em somente leitura, sem criação de `r.md`.

## 23/12 14:30 · sessao 19aed042076c · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em 4 partes e medir a classe | onde: app/ponto/services/dia_pago.py:386-421

## 1. O que o código paga hoje

**O corte de 14/11 continua válido. O fechamento não aplica a conta da justificativa aprovada.** A condição para abonar permanece ligada ao tipo `ausencia`, enquanto a justificativa conserva o tipo `trabalho`. (`app/docs/CORTES.md:693`, `app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`)

### Caminho do cadastro ao pagamento

| Etapa | Comportamento atual | Fonte |
|---|---|---|
| Aprovação | Com entrada vinculada e saída informada, pode criar a batida de saída. Nos demais casos, aprova a justificativa e invalida o fechamento. | `app/ponto/services/justificativa.py:385-455` |
| Grade | Dispensa os marcos faltantes e marca o dia como justificado, conservando `tipo_dia='trabalho'`. | `app/escala/utils.py:1386-1391` |
| Ata | Carimba os marcos dispensados por justificativa. | `app/ponto/services/cartorio.py:881-894` |
| Efeito da ausência | Inclui todas as justificativas aprovadas em `justificadas`. O crédito parcial soma somente registros de `Ausencia`. | `app/ponto/services/efeito_ausencia.py:40-65` |
| Fechamento | Monta seu próprio conjunto `datas_justificadas` e o entrega ao motor. | `app/ponto/services/fechamento.py:913-978` |
| Motor | Abona o previsto inteiro quando o dia obrigatório justificado carece de período normal trabalhado. Com período normal, o abono é zero. | `app/ponto/motor_calculo_v2.py:3023-3050` |
| DSR | Exclui as datas justificadas da lista de faltas injustificadas. | `app/ponto/motor_calculo_v2.py:3028-3036,3918-3924` |
| Fechamento financeiro | Chama `por_dia_da_grade` e soma seu mapa de abono. | `app/ponto/services/fechamento.py:1338-1342` |
| DiaPago | Recebe o mesmo mapa de abono do fechamento, em minutos. | `app/ponto/services/fechamento.py:1470-1496`, `app/ponto/services/dia_pago.py:303-310` |
| Espelho | Inicialmente lê o abono do motor. Depois aplica os totais do fechamento ou da lavratura, quando disponíveis. | `app/ponto/services/espelho.py:1353-1379`, `app/relatorios/cartao_pela_celula.py:354-386` |

### As três situações

Para dia de trabalho com justificativa aprovada, sem ausência abonada coexistente:

| Realizado | Motor, considerando seus períodos normais | Fechamento e DiaPago | Lei de 14/11 |
|---|---:|---:|---:|
| Zero | Previsto inteiro, se obrigatório e sem período normal | 0 | Previsto inteiro |
| 300 de 480 | 0, havendo período normal | 0 | 180 |
| 480 ou mais de 480 | 0, havendo período normal | 0 | 0 |

Fontes da tabela: `app/ponto/motor_calculo_v2.py:3023-3050`, `app/ponto/services/dia_pago.py:408-421`, `app/docs/CORTES.md:693`.

A distinção entre realizado da grade e períodos normais do motor importa. A divergência entre essas duas entradas em batida aberta já consta como K2. (`app/docs/BACKLOG.md:3508`)

**Descontos:** a falta financeira tem autoridade própria em `minutos_de_falta_por_dia`. A justificativa, isoladamente, também não entra na guarda que zera a pontualidade por ausência de dia inteiro. Podem coexistir atraso ou saída antecipada. (`app/folha/export.py:125-143`, `app/ponto/services/fechamento.py:1279-1288`, `app/ponto/motor_calculo_v2.py:1244-1266`)

### Controle col1004, 27/10

O HJ-093 registra a JUST 3331, `esqueci_saida`, sem saída informada, realizado zero e três marcos dispensados. (`app/docs/BACKLOG.md:816`)

- Pela lei, deve receber o previsto inteiro. (`app/docs/CORTES.md:693`)
- Se a ata conserva `tipo_dia='trabalho'`, recebe zero abono pelo fechamento. (`app/ponto/services/dia_pago.py:408-421`)
- Valor exato do previsto, abono lavrado e entrega dessa competência: [nao verificado].

### Existe corte posterior que mudou a conta?

Não encontrei alteração posterior da fórmula nos quatro documentos solicitados.

- Em 14/11, às 21:4x, o aval reafirma `max(0, previsto - trabalhado)` e a porta de HE existente. (`app/docs/PROMPTS.md:2312`)
- Em 15/11, há aval de desenho, com declaração de nenhuma lei nova. (`app/docs/PROMPTS.md:2315`)
- Em 16/11, a obra reabre pela medição. (`app/docs/CORTES.md:709`)
- O BACKLOG conserva a fórmula e exige a medição pela função real antes do pedido de `!`. (`app/docs/BACKLOG.md:791,2570`)
- A lei permanece registrada em `app/docs/LEIS.md:442`.

## 2. Sonda

A sonda usa uma chamada de `autoridade_do_periodo` por colaborador e competência, aproveitando suas células na grade. O abono vem da função que alimenta o fechamento, `por_dia_da_grade`. O trabalhado vem do realizado bruto da grade, pois o mapa financeiro limita o realizado ao previsto. (`app/ponto/services/espelho.py:1262-1264`, `app/escala/services/leitor_celula.py:494-518`, `app/ponto/services/dia_pago.py:386-421`)

O realizado da grade soma os turnos do dia, inclusive os pares fechados de turno aberto. (`app/ponto/turnos.py:690-754`, `app/escala/utils.py:2233-2249`)

A comparação diária mede o abono que o código calcula hoje e apresenta também as rubricas lavradas em `DiaPago`, quando existentes. A competência entregue é julgada por `competencia_entregue`. (`app/ponto/services/dia_pago.py:303-310`, `app/folha/export.py:670-708`)

```python
import signal
from collections import Counter, defaultdict
from datetime import date, timedelta

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    competencia_entregue,
    minutos_de_falta_por_dia,
)
from ponto.models import DiaPago, Justificativa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.services.credito_parcial import (
    abater_no_proprio_dia,
    atraso_por_dia,
    creditos_por_dia,
)
from ponto.services.dia_pago import por_dia_da_grade
from ponto.services.espelho import autoridade_do_periodo


PARTE = 0
ANO = 2026
MESES = (10, 11, 12)
CONTROLE = (1004, date(2026, 10, 27))
PRAZO = 60

assert PARTE in range(4)


class PrazoExcedido(BaseException):
    pass


def prazo(signum, frame):
    raise PrazoExcedido()


cont = defaultdict(Counter)
pessoas = defaultdict(set)
afetados = defaultdict(set)
afetados_entregues = defaultdict(set)
pessoas_nao_sei = defaultdict(set)
pendentes = {}
grupos = defaultdict(lambda: defaultdict(list))
janelas = {}
entregues = {}

universo_pronto = False
controle_encontrado = False
incompleta = False


def emitir_nao_sei(chave, motivo):
    mes, cid, dia = chave
    dados = pendentes.pop(chave)
    cont[mes]["dias_nao_sei"] += 1
    pessoas_nao_sei[mes].add(cid)

    rotulo = "CONTROLE NAO_SEI" if (cid, dia) == CONTROLE else "NAO_SEI"
    print(rotulo, dados, "motivo", motivo, flush=True)


signal.signal(signal.SIGALRM, prazo)
signal.alarm(PRAZO)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as c:
                c.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                c.execute("SET LOCAL statement_timeout = '12000ms'")

            # Envelope máximo dos cortes de empresa (janelas.py:22-33).
            ini0 = periodo_apuracao(10, ANO, 2)[0]
            fim0 = periodo_apuracao(12, ANO, 28)[1]

            # Somente Justificativa aprovada. Uma carga inicial.
            linhas = [
                (cid, dia, tipo, saida is not None)
                for cid, dia, tipo, saida in
                Justificativa.objects.filter(
                    status="aprovada",
                    data_turno__range=(ini0, fim0),
                ).order_by().values_list(
                    "colaborador_id",
                    "data_turno",
                    "tipo",
                    "saida_informada",
                )
                if cid % 4 == PARTE
            ]

            ids = {cid for cid, _, _, _ in linhas}
            colabs = {
                col.pk: col
                for col in Colaborador.objects.filter(
                    pk__in=ids
                ).select_related("empresa")
            }

            # Competência pela empresa, nunca pelo mês civil do dia.
            for cid, dia, tipo, tem_saida in linhas:
                col = colabs[cid]

                for mes in MESES:
                    k = (col.empresa_id, mes)
                    if k not in janelas:
                        janelas[k] = janela_fechamento(
                            mes, ANO, col.empresa
                        )

                    ini, fim = janelas[k]
                    if not ini <= dia <= fim:
                        continue

                    grupos[cid, mes][dia].append((tipo, tem_saida))
                    cont[mes]["justificativas_lidas"] += 1
                    pessoas[mes].add(cid)

            for (cid, mes), dias in grupos.items():
                col = colabs[cid]
                for dia, justs in dias.items():
                    chave = (mes, cid, dia)
                    pendentes[chave] = dict(
                        comp=f"{mes:02d}/{ANO}",
                        col=cid,
                        empresa=col.empresa_id,
                        dia=dia.isoformat(),
                        justificativas=tuple(sorted(justs)),
                        situacao=col.situacao,
                        entregue="NAO_SEI",
                    )
                    cont[mes]["dias_universo"] += 1
                    if (cid, dia) == CONTROLE:
                        controle_encontrado = True

            universo_pronto = True

            print("PARTE", PARTE, "PESSOAS",
                  len({cid for cid, _ in grupos}), flush=True)

            for mes in MESES:
                if not pessoas[mes]:
                    cont[mes]["universo_nao_sei"] += 1
                    print("NAO_SEI", mes, "universo_vazio_na_parte",
                          flush=True)

            for (cid, mes), justs in sorted(grupos.items()):
                col = colabs[cid]
                k = (col.empresa_id, mes)
                ini, fim = janelas[k]

                try:
                    # Savepoint para recuperar erro de leitura isolado.
                    with transaction.atomic():
                        if k not in entregues:
                            entregues[k] = competencia_entregue(
                                col.empresa_id, mes, ANO
                            )

                        estado = "ENTREGUE" if entregues[k] else "ABERTA"
                        for dia in justs:
                            pendentes[mes, cid, dia]["entregue"] = estado

                        # Uma apuração real por colaborador/competência.
                        aut = autoridade_do_periodo(
                            col, ini, fim, competencia=(ANO, mes)
                        )
                        r = aut.resultado

                        # Reutiliza as células carregadas pela autoridade.
                        # leitor_celula.py:494-518.
                        cels = {
                            d: cel for (_, d), cel in aut.celulas.items()
                        }
                        grade = grade_da_celula(
                            col, ini, fim, celulas=cels
                        )
                        gd = {d["data"]: d for d in grade["dias"]}

                        # Função real usada pelo mensal e pela lavratura.
                        # dia_pago.py:386-421.
                        ab, prev_exigivel, real_limitado = por_dia_da_grade(
                            grade
                        )

                        # Descontos que o escritor do fechamento consome.
                        # fechamento.py:1181-1183,1279-1288.
                        faltas = minutos_de_falta_por_dia(col, ini, fim)
                        atrasos = atraso_por_dia(
                            r.periodos, r.dia_da_jornada
                        )
                        creditos = creditos_por_dia(col, ini, fim)

                        antecipadas = defaultdict(float)
                        trabalho_motor = defaultdict(float)

                        for p in r.periodos:
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            antecipadas[d] += p.minutos_saida_antecipada or 0

                        for p in periodos_do_resultado(r):
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            trabalho_motor[d] += p.minutos_trabalhados or 0

                        # Foto diária existente, uma consulta no recorte.
                        # Campos do modelo: ponto/models.py:328-356.
                        lavrados = {
                            x.data: x
                            for x in DiaPago.objects.filter(
                                colaborador_id=cid,
                                ano=ANO,
                                mes=mes,
                                versao="motor",
                                tipo=DiaPago.TIPO_DIA,
                                data__in=justs.keys(),
                            )
                        }

                        # A lista real de faltas do motor decide o DSR.
                        # motor_calculo_v2.py:3023-3083.
                        furos = set(r.datas_falta)
                        furos_justificados = furos.intersection(justs)
                        semanas = {
                            d - timedelta(days=d.weekday())
                            for d in furos_justificados
                        }

                        cont[mes]["semanas_dsr_total_motor"] += (
                            r.semanas_dsr_perdido
                        )
                        cont[mes]["semanas_dsr_com_furo_justificado"] += (
                            len(semanas)
                        )

                        print(
                            "DSR", mes, cid, col.empresa_id, estado,
                            "perdidas_total", r.semanas_dsr_perdido,
                            "com_furo_justificado", len(semanas),
                            "datas", sorted(furos_justificados),
                            "abono_motor_mes_min", r.horas_abono * 60,
                            flush=True,
                        )

                        for dia in sorted(justs):
                            chave = (mes, cid, dia)
                            g = gd.get(dia)
                            cel = cels.get(dia)
                            ata = (cel.ata or {}) if cel is not None else {}

                            if (
                                g is None
                                or g.get("tipo_dia") in (
                                    "sem_celula", "indefinido"
                                )
                            ):
                                emitir_nao_sei(chave, "grade_sem_resposta")
                                continue

                            tipo_dia = g.get("tipo_dia")

                            # O leitor usa or 0 para realizado ausente.
                            # Exigir fato declarado, salvo fora_vinculo,
                            # que é resposta expressa da grade.
                            if (
                                tipo_dia != "fora_vinculo"
                                and ata.get("minutos_realizados") is None
                            ):
                                emitir_nao_sei(
                                    chave, "realizado_nao_lavrado"
                                )
                                continue

                            pv = g.get("minutos_previstos")
                            real = g.get("minutos_realizados")
                            if pv is None or real is None:
                                emitir_nao_sei(
                                    chave, "minutos_sem_resposta"
                                )
                                continue

                            hoje = ab.get(dia, 0)
                            regra = max(0, pv - real)

                            atraso, _ = abater_no_proprio_dia(
                                {dia: atrasos.get(dia, 0)}, creditos
                            )
                            falta = faltas.get(dia, 0)
                            antecipada = antecipadas.get(dia, 0)

                            menos = max(0, regra - hoje)
                            mais = max(0, hoje - regra)

                            diverge = menos > 0 or mais > 0
                            desconto = falta > 0 or atraso > 0 or antecipada > 0
                            furo = dia in furos

                            cont[mes]["dias_divergentes" if diverge
                                      else "dias_iguais"] += 1

                            if diverge:
                                afetados[mes].add(cid)
                                if entregues[k]:
                                    afetados_entregues[mes].add(cid)
                                    cont[mes]["dias_divergentes_entregues"] += 1
                                cont[mes]["minutos_a_menos"] += menos
                                cont[mes]["minutos_a_mais"] += mais

                            if desconto:
                                cont[mes]["dias_com_desconto"] += 1
                            if furo:
                                cont[mes]["dias_com_furo_motor"] += 1
                            if real > pv:
                                cont[mes]["dias_com_excedente"] += 1
                                cont[mes]["minutos_excedentes"] += real - pv

                            lavra = lavrados.get(dia)
                            foto = None
                            lavra_diverge = False

                            if lavra is None:
                                cont[mes]["dias_sem_lavratura"] += 1
                            else:
                                foto = dict(
                                    abono=lavra.minutos_abonados,
                                    previsto=lavra.minutos_previstos,
                                    realizado_limitado=lavra.minutos_realizados,
                                    falta=lavra.horas_falta * 60,
                                    atraso=lavra.horas_atraso * 60,
                                    antecipada=lavra.horas_saida_antecipada * 60,
                                    furo=lavra.furo_apurado,
                                )
                                lavra_diverge = (
                                    lavra.minutos_abonados != regra
                                )
                                if lavra_diverge:
                                    cont[mes]["dias_lavrados_divergentes"] += 1

                            nominal = (cid, dia) == CONTROLE
                            if (
                                nominal or diverge or desconto or furo
                                or lavra_diverge or lavra is None
                            ):
                                dados = pendentes[chave]
                                dados.update(
                                    tipo_dia=tipo_dia,
                                    efeito_ausencia=g.get("ausencia_efeito"),
                                    isento=col.isento_ponto,
                                    marcos_dispensados_justificativa=sum(
                                        x.get("dispensada") == "justificativa"
                                        for x in ata.get("lampadas", [])
                                        if isinstance(x, dict)
                                    ),
                                    previsto=pv,
                                    previsto_exigivel=prev_exigivel.get(dia),
                                    trabalhado=real,
         

[truncado em 20000 de 28296 caracteres]

## 23/12 14:29 · sessao 6017c3575a77 · ENTRADA-LOTE2-2312 · leitura · origem=Code

RESUMO: achado | proximo: REJULGAR-61-COBPARC — medir o saldo das 61 atas e separar a lista que exige ! | onde: app/docs/BACKLOG.md:947

## Critério da entrada

A lei vigente exige medida pela função real, estratificação por causa, aproveitamento das saídas existentes, identificação da obra dona e teto escrito de voltas. Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou cadastro. (CLAUDE.md:255-288, app/docs/CORTES.md:979, app/docs/LEIS.md:124)

Os tetos abaixo são propostas de contrato. A medida atual de produção e a identidade Git da cópia estão [nao verificado].

Para as sondas de dinheiro, a porta existente é `recalcular_fechamento_mes`, com `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`, confrontando gravado e devido. (app/ponto/services/fechamento.py:654-682,801-806)

## 1. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**(0) Viva como aviso.** A entrada de 13/12 classificou como saída simples. Os dois impedimentos registrados pousaram em 14/12 às 23:17. (app/docs/BACKLOG.md:833,2531,2709)

**(1) Faz parcialmente.** A criação e a edição consultam `ausencias_sobrepostas` e o juiz de precedência. As mensagens ainda omitem parte dos fatos da outra ausência, especialmente status e documento, e as ações disponíveis ao administrador. (app/ponto/turnos.py:2946-2978, app/ponto/precedencia.py:166, app/ponto/services/ausencia.py:575-605,622-644,793-824)

**(2) Medida.** Caso col298, #5209 e #5210, registrado no backlog. Sonda pelas funções acima, contando colaboradores e dias de interseção das recusas por competência. A persistência das tentativas recusadas está [nao verificado]. Colaboradores, dias e minutos afetados na frota [nao medido]. (app/docs/BACKLOG.md:833)

**(3) Saída existente.** Completar o aviso que as três portas já devolvem ao administrador através de `str(e)`, seguindo L-002. (app/ponto/views.py:2603,2852,3046, app/docs/LEIS.md:60, app/docs/CORTES.md:616)

**(4) Dependência.** O juiz de sobreposição existente responde à pergunta. Dependência funcional das seis obras vivas [nao verificado].

**(5) Apetite.** Uma volta de apresentação em `ponto/services/ausencia.py`, `ponto/views.py`, templates e teste. Sem alteração proposta no motor, gravado exportado, escala ou vínculo. (CLAUDE.md:193-195,270-281)

## 2. O148-EDITAR

**(0) Viva como complemento.** A O148 principal consta como pousada. O corte de 20/11 13:30 resolveu expressamente a edição por versão com vigência, mantendo a exigência de aval próprio de construção. (app/docs/BACKLOG.md:1614, app/docs/CORTES.md:753, app/docs/PROMPTS.md:2698)

**(1) Faz parcialmente.**

- A edição atual grava a definição no lugar e sincroniza as folgas futuras. (app/escala/folgas.py:799-899)
- O calendário ainda carece de versão com vigência e `FolgaDia` utiliza `SET_NULL` para a origem. (app/escala/models.py:1692-1720,1748)
- A lista já apresenta quantidade de usuários e quem utiliza o calendário. A caixa do vínculo apresenta somente o nome. (app/escala/views.py:519-546, app/templates/escala/folga_calendarios_lista.html:33-44, app/templates/colaboradores/partials/painel_vinculo.html:204-209)

**(2) Medida.** Em 16/11, 62 calendários tinham somente a grade de 31 dias, dos quais 32 em uso, abrangendo 37 vínculos. Essa é a medida da grade incompleta. Impacto específico da edição por versão [nao medido]. (app/docs/BACKLOG.md:839)

Sonda por `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda` e `divergencia_foto_x_calendario`, confrontando dias materializados e minutos de DiaPago por competência. (app/escala/folgas.py:43,59,169)

**(3) Saída existente.** Aproveitar a lista de uso, a validação de cadastro e o componente de busca já utilizado em `/escala/tipos/`. Versionamento e arquivamento permanecem como saldo estrutural. (app/templates/escala/tipos_lista.html:71, app/docs/BACKLOG.md:838,3367)

**(4) Dependência.** A sincronização de calendário consome a entrada de célula e vínculo tratada por ORDEM-CADASTRO-CELULA e O121. O saldo deve entrar na fatia de calendário da O121, preservando o corte próprio da O148. (app/escala/folgas.py:833-899, app/docs/BACKLOG.md:1415-1416,2232)

**(5) Apetite.** Duas voltas propostas, versão/arquivamento e UI/busca. `escala/models.py`, migração, `folgas.py`, `views.py`, URLs, templates e testes. Exige aval próprio de construção e ! para intervenção em dados de escala ou vínculo. (app/docs/CORTES.md:753, CLAUDE.md:193-195)

## 3. CHAMADO-PRESO-CLASSE-PORTAS-2611

**(0) Viva como fatia de ESCRITOR-UNICO-DE-CHAMADO.** A dona foi reaberta para a classe de chamado preso na regeneração. (app/docs/BACKLOG.md:854-855, app/docs/PROMPTS.md:3023)

**(1) O código atual já possui caminhos de correção.** Corrigir chama validar e condiciona o sucesso ao retorno da validação. Validar relê sob trava e materializa. Resolver dia simula a operação antes de registrar as batidas. A reincidência atual dos quatro defeitos registrados em 26/11 está [nao verificado]. (app/chamados/services/acoes_disputa.py:451-476, app/chamados/services/validacao.py:708-780,872-954, app/ponto/services/veredito_celula.py:494-616)

**(2) Medidas.**

- 24/11, 11:1x — seis chamados, com Resolver dia oferecido em 1/6. (app/docs/RELATO.md:16429-16430,16437)
- 20/12 — classe de órfãs da regeneração com 54 perguntas, nove colaboradores e zero em exportada. Essa medida é da classe, separadamente dos seis casos nominais. (app/docs/BACKLOG.md:2936)

Sonda pelas funções `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva` e `estado_aplicacao_pergunta`, confrontando batidas efetivas, dia do fato e DiaPago. Minutos por competência [nao medido]. (app/colaboradores/services/calendario.py:293, app/ponto/services/veredito_celula.py:388, app/chamados/juizes.py:936, app/chamados/services/materializacao.py:983)

**(3) Saída existente.** #36687 pela decisão do administrador, #37336, #35243 e #34070 pela mesa de validação, #40589 e #40588 pela classe de regeneração. Reconfirmar as portas antes de encaminhar. (app/docs/RELATO.md:16429,16437, app/docs/BACKLOG.md:855)

**(4) Dependência.** FOLGA-TRABALHADA-RESOLVE compartilha a porta Resolver dia. ORDEM-CADASTRO-CELULA e O121 afetam regeneração e guarda de competência. (app/docs/BACKLOG.md:854,1165,1415,2232)

**(5) Apetite.** Zero voltas para a lista. Uma volta proposta dentro da dona, somente para saldo estrutural demonstrado, em `contexto.py`, `reconciliador.py`, `materializacao.py`, `validacao.py` ou `veredito_celula.py`, e selos correspondentes. Incide ! caso envolva gravado exportado ou intervenção em escala/vínculo. (app/docs/LEIS.md:65,124,143, CLAUDE.md:193-195,270-281)

## 4. FECHO-NAO-PROTESTA-UMA-UNIDADE

**(0) Absorvida e pousada.** DST-L2-JZ1 C6 e C7 pousaram em 19/11. (app/docs/BACKLOG.md:2454,2516-2517, app/docs/RELATO.md:18232)

**(1) Já faz o núcleo pedido.** Os dois fechos do cartório utilizam `rejeitar_justificativas_dos_chamados`, assim como a retratação pelo reconciliador. O escritor busca pendentes pela origem ou pelo ponteiro, respeitando a aprovação em curso. (app/ponto/services/cartorio.py:1146-1155,1877-1885, app/chamados/reconciliador.py:647-669, app/ponto/services/justificativa.py:501-532,575-620)

**(2) Medida.** Em 19/11, 37 pares medidos, com D4a/D4b igual a zero. Ensaio C3 com dinheiro zero. (app/docs/RELATO-ARQUIVO.md:44691,44648)

Sonda atual pelo cartório em leitura, `pendentes_do_vinculo` e contador D4, agrupando por competência. Colaboradores, dias e minutos atuais [nao medido]. (app/ponto/services/cartorio.py:1015, app/ponto/services/justificativa.py:501,640-660)

**(3) Saída existente.** A própria porta unificada e os selos cobrem o contrato. (app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394)

**(4) Dependência.** O núcleo do fecho já pousou. JUSTIFICATIVA-PAGA-O-PERIODO permanece dona do efeito financeiro da justificativa. (app/docs/BACKLOG.md:2454,2570)

**(5) Apetite.** Zero voltas. Fechar esta entrada por absorção.

## 5. AUSENCIA-EFEITO-PELO-ESTADO

**(0) Fechada.** No ar em 16/11, merge `44e0be955`, com smoke aprovado em 17/11 07:3x. (app/docs/BACKLOG.md:864)

**(1) Já faz.** O veredito da ausência considera o estado do registro. Rejeitada resulta em SEM EFEITO. Coluna, filtros e contadores consultam a autoridade do veredito. (app/ponto/dia_decidido.py:84,512-540, app/ponto/views.py:2250-2309,2340-2341, app/templates/ponto/ausencias.html:161)

**(2) Medida.** Em 16/11, 201 de 404 ausências rejeitadas abonariam pelo tipo. São registros, com colaboradores, dias e minutos [nao medido]. (app/docs/BACKLOG.md:879)

Sonda de regressão pelo universo de ausências, confrontando `veredito_de`, filtro, chip e contador, agrupando os dias cobertos por competência. (app/ponto/dia_decidido.py:512-540, app/ponto/turnos.py:2927)

**(3) Saída existente.** A própria lista corrigida, conforme L-002. (app/docs/LEIS.md:60, app/ponto/views.py:2195,2340)

**(4) Dependência.** JUSTIFICATIVA-PAGA-O-PERIODO trata outro saldo, o pagamento do período. Esta entrada trata a apresentação do estado. (app/docs/BACKLOG.md:864,2570)

**(5) Apetite.** Zero voltas. JA FAZ.

## 6. LAUDO-[nome]-COL94-1610

**(0) Laudo entregue.** O aval V2 substituiu o anterior e encaminhou as classes 8 e 9 para PERGUNTA-SEM-SELO, que consta como pousada em 11/12. O saldo dessas classes precisa ser relido individualmente. (app/docs/CORTES.md:576, app/docs/BACKLOG.md:824)

**(1) Situação atual.**

- A guarda `_vizinha_mesmo_tipo` continua lendo o tipo gravado. (app/chamados/services/materializacao.py:96-128)
- A regularização busca a entrada pelo tipo gravado antes de consultar o dia do turno. (app/ponto/services/regularizacao.py:45-63)
- A correção passou pela porta `anotar`, que ainda admite alteração de timestamp. (app/ponto/services/regularizacao_ext.py:145-169, app/ponto/registro_batida.py:304-351)
- A causa do FECHAR3 associada à #6984 foi tratada em 28/10. A retratação humana dispõe de porta na tela. (app/docs/RELATO-ARQUIVO.md:49351-49354, app/ponto/views.py:3510)

**(2) Medida.** O laudo de 27/10 registrou 592 perguntas vivas, 157 barradas e quatro divergentes por tipo gravado. O col94 ficou fora dessas quatro. A hipótese nominal envolvendo a batida #129417 foi refutada pela leitura. (app/docs/RELATO-ARQUIVO.md:49730-49740)

Sonda por `pergunta_viva`, `_vizinha_mesmo_tipo`, `turnos_do_colab`, `dia_do_turno_da_batida` e acervo de alterações da batida. Colaboradores, dias e minutos atuais [nao medido]. (app/chamados/juizes.py:936, app/chamados/services/materializacao.py:96, app/ponto/turnos.py:1864,3084)

**(3) Saída existente.** Lista ao administrador para decisão documental sobre a batida. O corte proíbe escolher entre 18:54 e 19:01 pelo sistema. (app/docs/CORTES.md:576)

**(4) Dependência.** Saldo estrutural dos leitores do tipo deve ser confrontado com a entrada do juiz do dia e com PIRAMIDE-DOS-JUIZES. A autoridade do par já tem lei, L-087. (app/docs/LEIS.md:121, app/docs/BACKLOG.md:1943,2421)

**(5) Apetite.** Zero voltas para o laudo. Eventual residual comprovado tem proposta de uma volta por classe, nos leitores e escritores citados. Qualquer intervenção em gravado exportado exige !. (CLAUDE.md:193-195,277-281)

## 7. FOLHA-ENTRA-COM-DISPUTA-ABERTA

**(0) Viva, sem aval de construção.** Os cortes de 17/11 decidiram o predicado e autorizaram o juiz `pessoa_segura_a_folha_por_pergunta`. A construção depende de aval que cite a entrega do pré-desenho. (app/docs/BACKLOG.md:905, app/docs/CORTES.md:727-728)

**(1) O corte novo ainda falta no código.** `classificar_export` consulta os motivos de retenção associados à célula. A regra aprovada exige pergunta viva com ação de pessoa no dia da janela, mantendo a exceção da L-033. O PDF ainda tem sua guarda de disputa aberta. (app/folha/export.py:881,1098-1104,1334-1488, app/relatorios/pdf_espelho.py:812-826,851, app/docs/LEIS.md:83)

**(2) Medida.**

- 17/11 — 49 colaboradores entravam no TXT da comp11 com disputa dentro da janela, 39/8/2 por empresa. (app/docs/RELATO-ARQUIVO.md:45242)
- Medida intermediária pelo critério de perguntas identificou 70 pessoas que segurariam a comp11, 58/9/3 por empresa. O alcance pelo corte final [nao medido]. (app/docs/RELATO-ARQUIVO.md:45227)

Sonda por `janela_competencia`, `competencia_entregue`, `pergunta_viva`, dia da pergunta, tarefa C19 e `nao_retem_pela_pausa`, confrontando o retorno de `classificar_export` e os minutos das rubricas que sairiam no TXT. Dias e minutos atuais [nao medido]. (app/folha/export.py:47,670,881,1334, app/chamados/juizes.py:346,936, app/chamados/services/tarefa_do_dia.py:1274-1280)

**(3) Saída existente.** A conferência dos retidos possui lista e ações em `fora_da_folha`. O saldo é aplicar o predicado na porta do TXT. (app/folha/fora_da_folha.py:191,318, app/docs/CORTES.md:728)

**(4) Dependência.** FATIA DE O121, pelos leitores K2/K6 e pela semântica do TXT vigente. A tarefa C19 também consome a fila afetada pela ORDEM-CADASTRO-CELULA. (app/docs/CORTES.md:727-728,996-1010,1486, app/chamados/services/tarefa_do_dia.py:498)

**(5) Apetite.** Duas voltas propostas, juiz e RED, depois leitores TXT/PDF e selo. `chamados/juizes.py`, `tarefa_do_dia.py`, `folha/export.py`, `pdf_espelho.py` e testes. O corte alcança competência aberta. Alterar gravado exportado exige ! próprio. (app/docs/CORTES.md:727-728, CLAUDE.md:193-195)

## 8. SILENCIO-VENCIDO-VOLTA

**(0) Viva, interrompida.** A especificação está registrada para pouso conjunto com QUARENTENA-DO-COLAB. (app/docs/BACKLOG.md:928-929)

**(1) Ainda diverge.** `qs_na_fila` inclui o vencido. `particionar_verbos` pode classificá-lo em HISTORICO e a lista o omite. A janela do colaborador também possui filtro próprio de silêncio. (app/chamados/services/painel.py:158-190,312-332, app/chamados/services/verbos.py:45-51, app/chamados/services/janela_colab.py:69-72)

**(2) Medida.** Em 28/10 às 07:22, total da lista 2.957 contra 2.935 ativos, diferença líquida de 22. Eram 12 vencidos omitidos e 34 silenciados exibidos, com divergência em 13 de 34 recortes. Dos 12 vencidos, oito correspondiam a isentos. (app/docs/BACKLOG.md:928, app/docs/RELATO-ARQUIVO.md:49276-49278)

Sonda comparando os conjuntos de `qs_na_fila`, `particionar_verbos` e janela do colaborador no mesmo instante, estratificando vencidos, isentos e silenciados sem verbo. Agrupar pelo dia do fato. Colaboradores distintos, dias e minutos por competência [nao medido]. (app/chamados/juizes.py:177, app/chamados/services/painel.py:158, app/chamados/services/verbos.py:30)

**(3) Saída existente.** A fila, seus contadores e a lista do colaborador são os leitores a alinhar pela autoridade existente. (app/docs/CORTES.md:613, app/docs/LEIS.md:60,98)

**(4) Dependência.** FATIA DE QUARENTENA-DO-COLAB. O corte posterior contempla quarentena por período. Reconfirmar o alcance depois da K1 da ORDEM-CADASTRO-CELULA, que altera cobrança. (app/docs/CORTES.md:624-626,1486, app/docs/BACKLOG.md:929,2232)

**(5) Apetite.** Uma volta proposta junto da dona, em `verbos.py`, `painel.py`, `janela_colab.py` e selos. Sem intervenção proposta no motor, gravado exportado ou dados de escala/vínculo.

## 9. ATA-DEFASADA-COMP09

**(0) Refutada.** A hipótese original de 16 atas defasadas caiu em 01/11. O controle sem forçar identificou a classe COBPARC-ATA-DEFASADA-09, da qual saiu PAR-NAO-ADJACENTE. Esta foi encerrada em 23/12. (app/docs/BACKLOG.md:932,936,1378, app/docs/RELATO-ARQUIVO.md:47282-47284)

**(1) O gravado do caso estrutural está correto.** Col211, 03/09, tem 660 minutos gravados, conforme a regra. O recálculo atual produz 599. (app/docs/BACKLOG.md:1378)

**(2) Medidas.**

- 01/11 — diferença de 61 minutos no col211, ESTRUTURA. Col926, 60 minutos ligados ao bump, BATIDA. Três casos deixaram de reproduzir. (app/docs/RELATO-ARQUIVO.md:55043-55044)
- 23/12 às 08:34 — sete dias de seis pessoas em aberta, com diferença zero de minutos. Um dia exportado com gravado correto. (app/docs/BACKLOG.md:1378)

Sonda pelo recálculo somente leitura, sem forçar a impressão da ata, comparando gravado, devido e `InsumosDoDono.dono` por competência. (app/ponto/services/fechamento.py:654-682, app/ponto/management/commands/e6_oraculo.py:195-212)

**(3) Saída existente.** Lista ao DP e caso da V3-BATERIA, já encaminhados. (app/docs/BACKLOG.md:1378,1779)

**(4) Dependência.** V3-BATERIA recebe o caso pela regra L-110. (app/docs/LEIS.md:138, app/docs/BACKLOG.md:1779)

**(5) Apetite.** Zero voltas de construção. Fechar a linha original.

## 10. RECONCILIAR-SEM-GATILHO

**(0) Viva como saldo a medir.** O dono do disparo ainda precisa ser identificado pela causa. (app/docs/BACKLOG.md:943, app/docs/PROMPTS.md:3165)

**(1) O sistema já possui gatilhos e vigia.** Há reação à batida, à morte de filho e consumidor do outbox. A porta `reconciliaria` permite consultar a elegibilidade. (app/ponto/signals.py:245-255, app/chamados/signals.py:383-403, app/chamados/models.py:712-747, app/chamados/management/commands/reconciliar_chamados.py:6-14,46-102)

**(2) Medida.** Em 27/11 às 17:22 foi registrado o número de 112 chamados. Às 19:49, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11. O universo original dos 112 ficou desconhecido. (app/docs/RELATO-ARQUIVO.md:56771,56824)

Sonda pela mesma elegibilidade dos vigias e pelo `reconciliaria`, cruzando estado, premissa, evento e dia do fato. Colaboradores, dias e minutos atuais na frota [nao medido]. (app/chamados/reconciliador.py:1848-1930, app/chamados/models.py:712-716)

**(3) Saída existente.** Aproveitar o evento e o vigia existentes. A lista ao DP cabe quando a causa for decisão humana ou dado. (app/docs/PROMPTS.md:1875, app/docs/LEIS.md:97,124)

**(4) Dependência.** Se a causa remanescente for competência paga ou cobrança, integra ORDEM-CADASTRO-CELULA. A incidência dessa classe nos 112 está [nao verificado]. (app/docs/BACKLOG.md:2232,943)

**(5) Apetite.** Uma volta de leitura para nomear o dono e medir. Construção somente após apetite definido pela causa, nos sinais, reconciliador ou consumidor existente. (CLAUDE.md:262-281)

## 11. REJULGAR-61-COBPARC

**(0) Viva, espera !.** Obra própria reservada pelo aval de 08/11. (app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47373-47380)

**(1) O juiz atual existe.** `ausencia_explica_o_dia_inteiro` é utilizado pela materialização. O cartório preserva atas antigas pela impressão e pelo horizonte da regra. O saldo é o acervo anterior ao carimbo `sem_periodo`. (app/ponto/turnos.py:2807-2828, app/chamados/services/materializacao.py:77-87, app/ponto/services/cartorio.py:1657-1694, app/docs/LEIS.md:147)

**(2) Medida.** Em 08/11 às 11:04, 61 atas:

| Situação | Atas | Competências |
|---|---:|---|
| Entregue | 55 | Emp2 08/09 e emp3/4 09 de 2026 |
| Trancada | 6 | Emp3/4 08 de 2026 |

Fonte: app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47380. Colaboradores distintos, dias distintos e minutos [nao medido].

Sonda mínima, ler as atas sem carimbo, confrontar o juiz de ausência com o veredito gravado, classificar K6/K4 e calcular a diferença devida em minutos por competência, integralmente em leitura. (app/ponto/turnos.py:2807, app/folha/export.py:670, app/ponto/services/fechamento.py:654-682,1857)

**(3) Saída existente.** Lista nominal à Pauta DP, com os dois números. A porta de competência exportada já existe. (app/ponto/services/regen_exportada.py:79-90,186-203, app/docs/LEIS.md:160-161)

**(4) Dependência.** O121 e ORDEM-CADASTRO-CELULA alteram entradas relacionadas à entrega e cobrança. A medida deve distinguir esses efeitos do rejulgamento das atas antigas. (app/docs/BACKLOG.md:1414-1416,2232)

**(5) Apetite.** Uma volta de leitura para apresentar a lista ao Ronald. Eventual correção de acervo terá teto próprio. Toca potencialmente gravado exportado, portanto exige !. (app/docs/BACKLOG.md:947, CLAUDE.md:193-195,277-281)

## 12. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA

**(0) Fechada sem obra.** Decisão registrada em 13/12 às 23:02. (app/docs/BACKLOG.md:954, app/docs/RELATO.md:10050)

**(1) 

[truncado em 20000 de 23887 caracteres]

## 23/12 14:28 · sessao a2116d5fc60e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: desenho no papel pelo Opus verificador | onde: app/docs/CORTES.md:1114

## 1. Conferência dos cortes e leis

**Zero bloqueios.**

- **Moratória.** A regra continua viva: «Moratoria de instrumento segue» (`.claude/skills/fila-e-dossie/SKILL.md:29`). O aval autoriza estudo e desenho escrito, compatíveis com ela (`x_1_aval.txt:1,9`).
- **CONTRATO-DE-INSTRUMENTO.** Continua exigível antes de eventual construção: «CONTRATO de 5 linhas no RELATO (quem chama, quem espera, falha/limite, medida, quem desliga), mandado UMA vez ao Codex» (`.claude/skills/fila-e-dossie/SKILL.md:36`). O contrato em quatro pontos é material para decisão.
- **Quem lê.** O CODEX item 2 de `CLAUDE.md:325-340` está emendado pelo corte vigente até 26/12 18:58: «Passa a agente Opus verificador [...] so a leitura que nao alimenta portao» (`app/docs/CORTES.md:1112-1116`). A conferência do aval continua com o Codex.
- **Escopo e ordem.** Os cortes anteriores exigem registro de todo job, fixam a medida dos 42% e subordinam o orquestrador ao pouso do registro (`app/docs/CORTES.md:821,830,1351`). O x_1 pede alternativas para decisão posterior do Ronald (`x_1_aval.txt:10`). Permanecem aplicáveis as proibições relativas à política, à pétrea e à troca do wrapper (`app/docs/CORTES.md:1352`).

## 2. Referências

| Referência | Conferência |
|---|---|
| RELATO 11:53 | Confirmado: «ENCERRA sem pouso e sai do comboio; a fatia b nao abre» (`app/docs/RELATO.md:1596`). |
| a11 e a15b | 10 e 10. «o laudo anterior (a11) tambem tinha 10» (`app/docs/RELATO.md:3100,5007`). |
| a16d1 a 3 | 5 + 6 + 7 = 18 bloqueios, correspondentes a 14 defeitos após deduplicação (`app/docs/RELATO.md:1385-1397`). |
| u1 a u3 | 8 + 5 + 9 = 22 bloqueios (`app/docs/RELATO.md:1596-1598`). |
| Verde por sinal | Confirmado na a11: «TERM apos comando verde, trap ve 0, processo sai 143» (`app/docs/RELATO.md:5007`). Repetição específica na u2 [nao verificado]. |
| mapa_runner | Entrega registrada, com 2.132 linhas de mecânica (`app/docs/RELATO.md:14961`). Conteúdo integral [nao verificado]. |
| RUNNER-REGISTRO-DO-JOB | Existe e corresponde ao x_2: «identidade, declaracao imutavel [...] estados reservado -> rodando -> terminado» (`app/docs/CORTES.md:821`). |
| ea800fac7 | Referência confirmada: «volta verde em ea800fac7» (`app/docs/RELATO.md:1584`). Árvore efetiva [nao verificado]. |
| 2.376 linhas, 1.196 de teste | [nao verificado]. | [nao verificado]

**Fila:** a sequência 10, 10, 18, 22 está correta como soma de bloqueios dos laudos. Houve estabilidade na segunda volta e repetições na terceira (`app/docs/RELATO.md:3100,1397`). Os oito laudos integrais e a colagem das 14:18 [nao verificado].

## 3. Unidade transitória

**Cabe no aval.** Há precedente no próprio código: «unit transitoria do systemd --user» (`bin/tests/test_codex_estado_evento.sh:99-106`).

A execução dos comandos inofensivos está expressamente autorizada no anexo (`x_1_aval.txt:3,9`), respeitando as cercas da VM (`.claude/skills/infra-operacional/SKILL.md:14`) e a exclusividade da bateria de host, restabelecida às 11:36 (`app/docs/RELATO.md:1587`).

Disponibilidade e comportamento efetivo do systemd na VM [nao verificado]. Nenhuma prova foi executada nesta conferência.

## 23/12 14:27 · sessao 647e862b7519 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutante | onde: bin/tests/test_pista_admissao.sh:249

**Cura**

- `saiu()` passa a retornar `True` também diante de `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:249`).
- `encerra()` já trata essa exceção (`bin/tests/test_pista_admissao.sh:282`).
- Preservadas as verificações de identidade em `mata()` (258), do comando pai (39) e dos descritores (158, 928). Nenhum outro leitor com a semântica de saída foi encontrado.

**Verificação local**

- RED na base — `caso24`, rc 1 por `ProcessLookupError`.
- Cópia corrigida — `OK caso24`, rc 0.
- Caso de origem — `OK caso18`, rc 0.
- `bash -n` — rc 0.

O `caso24` verifica tanto o dono vivo quanto o ESRCH injetado, sem espera (`bin/tests/test_pista_admissao.sh:1079-1107`). Bateria host completa [nao verificado].

**Mutante**

```diff
--- a/bin/tests/test_pista_admissao.sh
+++ b/bin/tests/test_pista_admissao.sh
@@ -246,6 +246,6 @@
             try:
                 stat = Path(f"/proc/{pid}/stat").read_text().rsplit(")", 1)[1].split()
                 return stat[0] == "Z" or stat[19] != self.dono(id)[2]
-            except (FileNotFoundError, ProcessLookupError):
+            except FileNotFoundError:
                 return True
         ate(saiu, "saida do executor")
```

Mutante executado em memória, morto pelo `caso24` com rc 1 e `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:1094`).

LEI-AKITA: origem=bin/tests/test_pista_admissao.sh:249, testemunha=bin/tests/test_pista_admissao.sh:282, RED=caso24 (1079), quem-mais-le=bin/suite_impacto_host.sh:20, juizes novos=0, padrao=n/a (instrumento).

## 23/12 14:26 · sessao bf18d05849fa · - · - · origem=Ronald (tmux)

### RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

- **Viva como aviso.** A entrada de 13/12 determina saída simples. Os bloqueios LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram em 14/12 às 23:17. `app/docs/BACKLOG.md:833,2531,2709`
- O veto já consulta `ausencias_sobrepostas` e `linha_que_veta`. A criação informa tipo e período, a edição informa número, tipo e data inicial. Ainda faltam fatos e ações exigidos pelo corte, sobretudo status e documento. `app/ponto/turnos.py:2946`, `app/ponto/precedencia.py:166`, `app/ponto/services/ausencia.py:575,622,819`, `app/docs/CORTES.md:616`, `app/docs/LEIS.md:60`
- O aviso existente recebe `str(e)` nas três portas. Basta completar a apresentação pela autoridade existente. `app/ponto/views.py:2603,2852,3046`
- Sonda proposta: tentativas recusadas, juiz plural por período e `linha_que_veta`, agrupamento por colaborador, dias de interseção e competência. Persistência das tentativas [nao verificado]. Caso col298, #5209/#5210 registrado, frota e minutos [nao medido]. `app/docs/BACKLOG.md:833`
- Uma volta proposta, em `ponto/services/ausencia.py`, `ponto/views.py`, templates e selo. Sem alteração de juiz ou necessidade de `!`. `app/docs/CORTES.md:616`, `CLAUDE.md:193,270`

### O148-EDITAR

- **Viva como complemento O148/O152.** O corte de 20/11 13:30 resolveu a lei da versão com vigência. Falta aval próprio para construção. `app/docs/CORTES.md:753`, `app/docs/PROMPTS.md:2698`, `app/docs/RELATO.md:17059`
- A edição atual grava a definição no lugar, preservando a foto passada na sincronização futura. O modelo não tem versão/vigência e `FolgaDia.calendario_origem` usa `SET_NULL`. `app/escala/folgas.py:799,833`, `app/escala/models.py:1692,1748`
- A lista já mostra quantidade e nomes de colaboradores vinculados. A caixa de vínculo mostra somente nome do calendário. O filtro universal existe em `/escala/tipos/`. `app/escala/views.py:519`, `app/templates/escala/folga_calendarios_lista.html:33`, `app/templates/colaboradores/partials/painel_vinculo.html:204`, `app/templates/escala/tipos_lista.html:71`
- Sonda proposta: `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda`, `divergencia_foto_x_calendario`, fotos materializadas e rubricas DiaPago agrupadas por competência. Impacto da versão [nao medido]. A medida de 16/11 de 62 calendários só com grade de 31 dias, 32 em uso e 37 vínculos refere-se à grade vazia. `app/escala/folgas.py:43,59,169`, `app/ponto/models.py:321`, `app/docs/BACKLOG.md:839`
- Duas voltas propostas, versão/arquivamento e UI/filtro. Arquivos de modelos, migração, folgas, views, URLs e templates. A sincronização consome a entrada de célula em ORDEM-CADASTRO-CELULA e a guarda de competência da O121, e mexe em cadastro de escala/vínculo, exigindo `!`. `app/escala/folgas.py:833`, `app/docs/BACKLOG.md:2232`, `CLAUDE.md:193`

### CHAMADO-PRESO-CLASSE-PORTAS-2611

- **Viva como fatia da ESCRITOR-UNICO-DE-CHAMADO.** A classe de órfãs da regeneração tem encaminhamento posterior para saneamento. `app/docs/BACKLOG.md:854,855,2936`, `app/docs/PROMPTS.md:3023`
- Medida de 24/11, Resolver oferecido em 1/6 dos chamados. Três requerem mesa do admin, dois pertencem à classe regeneração, nenhum fecha por script. A medida de 20/12 da classe regeneração corresponde a 54 perguntas, 9 colaboradores e zero em exportada. `app/docs/RELATO.md:16429,16430,16437`, `app/docs/BACKLOG.md:2936`
- Corrigir chama validar e só responde sucesso quando retorna `ok`. Validar relê sob trava e materializa pelo escritor canônico. Resolver simula e registra as batidas ou recusa. Reincidência nominal dos quatro defeitos de 26/11 [nao verificado]. `app/chamados/services/acoes_disputa.py:451`, `app/chamados/services/validacao.py:708,872`, `app/chamados/services/materializacao.py:2171`, `app/ponto/services/veredito_celula.py:494,559`
- Sonda proposta: `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva`, `estado_aplicacao_pergunta`, batidas e rubricas DiaPago por dia e competência. Minutos [nao medido]. `app/colaboradores/services/calendario.py:293`, `app/ponto/services/veredito_celula.py:27,388`, `app/chamados/juizes.py:936`, `app/chamados/services/materializacao.py:983`, `app/ponto/services/fechamento.py:2004`
- A mesa existente resolve os casos de mérito. Residual estrutural demonstrado integra a dona, com atenção à porta compartilhada com FOLGA-TRABALHADA-RESOLVE e à regeneração/guarda da ORDEM-CADASTRO-CELULA e O121. Zero voltas para lista, uma proposta para residual comprovado, nos serviços de contexto, reconciliador, materialização, validação ou Resolver e selos. `app/docs/BACKLOG.md:854,1165,2232`, `app/chamados/services/contexto.py:108`, `app/docs/LEIS.md:65,124,143`, `CLAUDE.md:270`

### FECHO-NAO-PROTESTA-UMA-UNIDADE

- **Encerrada por absorção na DST-L2-JZ1.** C6 e C7 pousaram em 19/11. `app/docs/BACKLOG.md:2454,2516,2517`, `app/docs/RELATO-ARQUIVO.md:44577`, `app/docs/RELATO.md:18232`
- Os dois fechos crus usam o mesmo escritor de rejeição, dentro da transação, como o reconciliador. O vínculo é consultado por origem ou ponteiro, excluindo a justificativa em aprovação. O D4 só contabiliza pendente nascida depois do fecho. `app/ponto/services/cartorio.py:1146,1877`, `app/chamados/reconciliador.py:647`, `app/ponto/services/justificativa.py:501,575,640`
- Medida de 19/11 00:26, 37 pares com ponteiro igual à origem, D4a/D4b zero. Ensaio c3 registrou dinheiro zero. `app/docs/RELATO-ARQUIVO.md:44691,44648`
- Sonda proposta: cartório `julgar_colab` com `apply_=False`, `pendentes_do_vinculo` e contador D4, agregando por competência. Minutos atuais [nao medido]. `app/ponto/services/cartorio.py:1015`, `app/ponto/services/justificativa.py:501,640`
- **FECHAR**, zero voltas ou arquivos novos. Os selos cobrem ponteiro, origem, fecho imediato, adiado e pendente posterior. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394`



## 23/12 14:26 · sessao 66b0814b7b4a · - · - · origem=Ronald (tmux)

- **AUSENCIA-EFEITO-PELO-ESTADO — JA FAZ.** Fechada em 17/11, conforme BACKLOG.md:864. Coluna, filtros e contadores obedecem ao veredito do registro, incluindo rejeitada = SEM EFEITO (dia_decidido.py:84,512-540, ponto/views.py:2250-2309,2340, templates/ponto/ausencias.html:161). Zero voltas.
- **LAUDO-COL94-1610 — LISTA AO DP e saldos das classes 8/9.** O laudo de 27/10 refutou conflito de tipo no caso nominal e encontrou quatro perguntas divergentes na frota de 592. A guarda continua lendo tipo gravado (materializacao.py:96-128), assim como a regularização (regularizacao.py:45-63). O escritor usa a porta `anotar`, ainda capaz de alterar timestamp (regularizacao_ext.py:145-169, registro_batida.py:304-305). Medição histórica e encaminhamentos em RELATO-ARQUIVO.md:49730-49740, CORTES.md:576 e BACKLOG.md:824. O admin tem porta de retratação (ponto/views.py:3510). Impacto atual [nao medido].
- **FOLHA-ENTRA-COM-DISPUTA-ABERTA — FATIA DE O121.** Viva, aguardando aval de construção (BACKLOG.md:905, CORTES.md:727-728). O export ainda julga retenção pela célula (folha/export.py:1098-1104,1429-1488), enquanto o corte exige pergunta viva com ação de pessoa, respeitada L-033. Medição de 17/11 registrou 49 pessoas na comp11 pelo critério anterior e 70 pelo critério intermediário (RELATO-ARQUIVO.md:45227,45242). Dias e minutos pelo corte final [nao medido]. Teto proposto de duas voltas, condicionado ao aval.
- **SILENCIO-VENCIDO-VOLTA — FATIA DE QUARENTENA-DO-COLAB.** Interrompida, com pouso conjunto previsto em BACKLOG.md:928-929. Juiz da fila inclui vencidos, lista os esconde (painel.py:158-190, verbos.py:45-51, janela_colab.py:69-72). Em 28/10, 12 chamados vencidos, oito de isentos, e divergência de 22 no contador (RELATO-ARQUIVO.md:49276-49278, BACKLOG.md:928). Colabs, dias e minutos atuais [nao medido]. Uma volta proposta junto à dona, após remedição. [nao verificado]

## 23/12 14:26 · sessao 2a795558d537 · - · - · origem=Ronald (tmux)

- **ATA-DEFASADA-COMP09 — não, FECHAR.** Refutada em 01/11, substituída pelo diagnóstico COBPARC-ATA-DEFASADA-09, que encontrou o defeito PAR-NAO-ADJACENTE. Em 23/12, este encerrou sem pouso, com 6 colabs/7 dias/0 minutos em aberta e um dia exportado cujo gravado correto é 660 minutos. O caso segue à lista DP e à V3-BATERIA. BACKLOG.md:932,936,1378,1779; RELATO-ARQUIVO.md:55024,55043-55044,47282-47284. Sonda mínima: `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)` e `InsumosDoDono.dono` por competência/dia, comparando gravado e devido. `fechamento.py:654-682`, `e6_oraculo.py:195-212`. Zero voltas de construção. L-099/L-113/L-124, LEIS.md:124,147,160-161. [nao verificado]

- **RECONCILIAR-SEM-GATILHO — sim, FATIA do dono do gatilho, a identificar pela medida.** Em 27/11, registro de 112 chamados. Na mesma data, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11, e não identificou o universo original dos 112. Colabs/dias/minutos restantes [nao medido]. BACKLOG.md:943; PROMPTS.md:3165; RELATO-ARQUIVO.md:56771,56824. Existe juiz de reconciliação acionado por batida, filho morto e consumidor do outbox. `ponto/signals.py:245-255`, `chamados/signals.py:383-403`, `chamados/reconciliador.py:1848-1930`. Sonda mínima reaproveita `reconciliar_chamados.py:46-102` e `ChamadoColaborador.reconciliaria` (`models.py:712-716`), por classe, dia de fato e competência, juntando valores lavrados. Uma volta de leitura, teto da construção após medida. Lei de evento/vigia existente, PROMPTS.md:1875. Dependência da ORDEM-CADASTRO-CELULA se a causa for cobrança/competência paga [nao verificado].

- **REJULGAR-61-COBPARC — sim, ESPERA !.** Corte de 08/11 reservou obra própria, 55 atas entregues e 6 trancadas, e autorização nominal pendente. BACKLOG.md:947; PROMPTS.md:1984; RELATO.md:17585-17590. Colabs e minutos [nao medido]. Juiz atual `ausencia_explica_o_dia_inteiro` em `ponto/turnos.py:2807-2828`, leitor `chamados/services/materializacao.py:77-87`, impressão e pulo `cartorio.py:1657-1694`. Sonda de leitura das atas sem carimbo, resultado do juiz real, diferenças em minutos, K6 `folha/export.py:670`/K4 `fechamento.py:1857`. Uma volta para lista DP. Eventual retificação nominal pela porta `regen_exportada.py:186-203`, após autorização. O121 e ORDEM-CADASTRO-CELULA afetam as entradas de entrega/cobrança. L-124/L-113, LEIS.md:147,160-161.

- **CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA — não, FECHAR.** Encerrada sem obra em 13/12 23:02, após medir 11 pessoas/96 dias de dezembro às 22:57. Lavrar ESTRUTURA mudaria rótulo e contagem, sem ação nova demonstrada. Minutos [nao medido], dinheiro exportado [nao verificado]. BACKLOG.md:954; RELATO.md:10041-10050. O universo da lavra depende de batida (`cxr_na_lista.py:68-77`), a cobertura faltante retorna None (`:165-181`), o leitor sem motor conserva a ausência de resposta (`e6_oraculo.py:195-212`), e a lista a consome (`cadastro_realidade.py:206-241`). Sonda mínima: cruzar dias do `vigia_fio.censo_alcance` (`:524`) com cobertura lavrada e `InsumosDoDono.dono` fora do request, estratificar por competência e confrontar DiaPago/ata. Zero voltas de construção; caso comprovado novo passaria à entrada da dona CXR-TELA-LE-O-MOTOR, já pousada (BACKLOG.md:944). L-040/L-099, LEIS.md:90,124.

## 23/12 14:26 · sessao cfb3ad03ad8a · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e mutantes, opus verificar diff | onde: app/chamados/tests/test_e4_backfill.py:214

**D-1 — Patch aplicado integralmente.** Os três hashes resultantes coincidem com `x_1`. [nao verificado]

| Arquivo:linha | Hash |
|---|---|
| app/chamados/tests/test_e4_backfill.py:214 | `bf64ab2fc` |
| app/ponto/tests/test_feriado_guarda_c11n.py:221 | `424872ca0` |
| bin/sombra_regras_pessoais.py:107 | `83d4a8575` |

**D-2 — Provas preservadas.**

- K6 consultado antes do primeiro `update_tipo` e entrega bloqueando a atualização. `app/ponto/tests/test_feriado_guarda_c11n.py:229-239`.
- Entrega externa visível somente após gravar e reler a reversão. Preservadas as verificações de ausência de escrita, estado final, hash e conteúdo. `app/chamados/tests/test_e4_backfill.py:221-270`.

**D-2b — Inventário pessoal.** Somente os dois motivos casam com `PADRAO_PESSOAL`. `marcado_por_id` e `desfeito_por_id` identificam indiretamente os usuários responsáveis pelos atos de auditoria. Os demais campos são identificadores, datas e estado da competência. `app/folha/migrations/0014_competenciapagaforadosistema.py:61-83`, `bin/sombra_regras_pessoais.py:163-166`.

**D-3 — Outros dublês.** Nenhum outro identificado com assinatura incompatível no caminho do marco. Há assinaturas restritas em consumidores que consultam K6 diretamente, como:

- `app/folha/tests/test_he_retem_so_o_colab.py:437` → `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:45`.
- `app/folha/tests/test_porta_sem_beco.py:363` → `app/ponto/services/he_pendente_lavrado.py:344`.
- `app/chamados/tests/test_e1_v5_portas_backfill.py:279` → `app/chamados/management/commands/backfill_decisoes_pergunta.py:505`.

Cobertura dinâmica dos demais caminhos [nao verificado].

**RED e mutantes.**

- Retirar `exportacoes` das assinaturas e repasses reproduz os dois `TypeError` de `x_2`. `app/folha/services/competencia_paga.py:58`.
- Antecipar a atualização do tipo à consulta K6 deve derrubar a asserção de ordem. `app/ponto/tests/test_feriado_guarda_c11n.py:231`.
- O mutante existente `ato_ignora_entrega` substitui a consulta da guarda por `False`. `app/chamados/tests/e4b_c4_verificar.py:34-37`.
- Retirar a entrada do inventário reproduz o RC 1 de `x_3`. O anexo registra RC 0 após a inclusão. `bin/sombra_regras_pessoais.py:107`.

Suíte e execução dos mutantes nesta cópia [nao verificado], conforme proibição expressa. [nao verificado]

## 23/12 14:26 · sessao a03a116c307f · - · - · origem=Ronald (tmux)

- A justificativa aprovada dispensa a cobrança de marcos em dia de trabalho, preservando o `tipo_dia`. A ata grava a dispensa e o leitor transporta o fato. `app/escala/utils.py:1317-1324,1386-1391`, `app/ponto/services/cartorio.py:881-894`, `app/escala/services/leitor_celula.py:134-145,577-578`.
- O fechamento chama `por_dia_da_grade`, que só abona dias classificados como ausência abonada. Assim, uma justificativa sem ausência coexistente produz abono zero nos três casos de realizado. Uma ausência abonada coexistente paga `previsto - min(realizado, previsto)`. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/fechamento.py:1304-1305,1338-1342`.
- A sonda pode aproveitar `aut.celulas` de `autoridade_do_periodo` e chamar `grade_da_celula(col, ini, fim, celulas={d: c for (_, d), c in aut.celulas.items()})`. A grade fornece realizado bruto, inclusive turnos anteriores do mesmo dia. Não fornecer `aut.escalas` ao leitor porque a lista é janelada e o contrato exige lista completa. `app/ponto/services/espelho.py:1108-1117,1151-1158,1262-1264`, `app/escala/services/leitor_celula.py:494-508,541-559`, `app/ponto/turnos.py:690-754`.
- O desconto por falta vem de `folha.export.minutos_de_falta_por_dia`. Atraso vem de `credito_parcial.atraso_por_dia` com `abater_no_proprio_dia` aplicado ao próprio dia. Saída antecipada é a soma dos períodos normais do dia, mediante `resultado.dia_da_jornada`. `app/ponto/services/fechamento.py:1181-1183,1279-1288`, `app/ponto/services/dia_pago.py:184-197,280-310`.
- O espelho inicialmente usa abono do motor e parcial, depois recebe os totais da folha ou lavratura. `app/ponto/services/espelho.py:1353-1359,1372-1379`, `app/relatorios/cartao_pela_celula.py:354-386,111,179`.
- `competencia_entregue(empresa_id, mes, ano)` decide se há TXT vigente. O abono integra o mensal e a prontidão, enquanto o TXT emite desconto de atraso e saída antecipada em 8069 e falta decidida em 8792. Diferença efetivamente entregue depende do gravado e dos eventos publicados. `app/folha/export.py:670-708,400-416,845-857,1254-1258`.
- A saída existente para exportada é `pauta_pago_x_devido_exportada`, com lista fechada, gravado versus devido e hash preservado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1-32`.

## 23/12 14:26 · sessao 3b6e7e5088a8 · - · - · origem=Ronald (tmux)

- **Origem:** a justificativa aprovada dispensa os marcos e marca `justificado=True`, conservando `tipo_dia='trabalho'`. O cartório carimba as dispensas e o leitor transporta a informação. `app/escala/utils.py:1317`, `app/escala/utils.py:1386`, `app/ponto/services/cartorio.py:883`, `app/escala/services/leitor_celula.py:575`.
- **Pagamento atual:** `por_dia_da_grade` abona somente dias classificados como ausência com efeito ABONA ou ata legada. Dia de trabalho justificado recebe zero abono, mesmo com realizado zero ou inferior ao previsto. `app/ponto/services/dia_pago.py:386`.
- **Motor:** em dia previsto justificado, sem período normal trabalhado, contabiliza o previsto inteiro em `horas_abono`. Com qualquer período normal, contabiliza zero abono. A justificativa exclui o dia da lista de faltas injustificadas usada para DSR. `app/ponto/motor_calculo_v2.py:3023`.
- **Descontos:** o teto zera pontualidade para ausência de dia inteiro, enquanto a justificativa isolada recebe os tetos ordinários. `app/ponto/motor_calculo_v2.py:1244`. O fechamento calcula falta decidida pela função `minutos_de_falta_por_dia` e atraso abatido pelo crédito parcial do próprio dia. `app/ponto/services/fechamento.py:1181`, `app/ponto/services/fechamento.py:1279`.
- **Espelho:** inicialmente utiliza o resultado do motor. O resumo da competência recebe os totais do fechamento lido ou do DiaPago, quando disponíveis. `app/ponto/services/espelho.py:1353`, `app/ponto/services/espelho.py:1372`, `app/relatorios/cartao_pela_celula.py:111`, `app/relatorios/cartao_pela_celula.py:179`, `app/relatorios/cartao_pela_celula.py:353`.
- **Sonda:** uma chamada de `autoridade_do_periodo` por colaborador/competência, passando seu mapa de células convertido para chaves `date` a `grade_da_celula`, seguida de `por_dia_da_grade`. Utilize `minutos_realizados` da grade sem o cap dos mapas. O juiz soma todos os turnos do dia e declara zero quando nenhum turno é encontrado. `app/ponto/services/espelho.py:1262`, `app/escala/services/leitor_celula.py:494`, `app/ponto/services/dia_pago.py:409`, `app/ponto/turnos.py:702`, `app/ponto/turnos.py:754`, `app/escala/utils.py:2246`.
- **DSR:** ler `resultado.semanas_dsr_perdido` e contar separadamente as segundas-feiras únicas das datas justificadas presentes em `resultado.datas_falta`. O total real soma os resultados por fatia. `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:437`, `app/ponto/motor_calculo_v2.py:3028`.
- **Entrega:** `competencia_entregue(empresa_id, mes, ano)` é o juiz. O TXT não emite rubrica de abono, mas emite atraso e antecipada unidos na rubrica 8069. Divergência de abono em competência entregue não prova erro monetário no TXT. `app/folha/export.py:670`, `app/folha/export.py:453`. Valores efetivamente entregues [nao verificado].

## 23/12 14:26 · sessao e2598eca329d · O121 · verificador · origem=Code

RESUMO: verde | proximo: despachar a volta extra unica dos 4 pontos; se cair, encerrar a fatia | onde: CLAUDE.md:214 [nao verificado]

## 1. Compatibilidade do aval com a lei viva

**Verde.** A autorização expressa do Ronald resolve a restrição de apetite apontada pelo LAÇO. [nao verificado]

- Regra vigente — “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. `CLAUDE.md:280`.
- Autoridade para a exceção — “`corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites”. `CLAUDE.md:214`.
- Resposta literal — “opcao (a), mais uma volta so dos 4 pontos; se cair, encerra”. `x_1_aval.txt:1`, resposta ao `PAREI !` de `x_2_pergunta.txt:1`.
- Precedente — “e excecao ao teto de 2 voltas de verificador so para esta volta”. `app/docs/CORTES.md:1241`.

Continuam exigíveis os demais portões, inclusive suite inteira e opus final. A terceira volta Codex também exige o escalonamento ao opus previsto no rito. `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:50-52`.

## 2. Correspondência entre pergunta e brief

**Verde.** Os quatro pontos correspondem ao escopo autorizado. [nao verificado]

| Ponto da pergunta | Trecho literal do brief | Conferência |
|---|---|---|
| Derivação de dia | “a contagem fica em 45” | D-1 e D-2. Catraca preservada. `x_3_brief.md:17-18`, `app/core/tests/test_medida_turno_do_par.py:140` |
| Vigência do vínculo | “Nada de comparar data_inicio e data_fim em ponto/turnos.py” | D-3. Autoridade existente preservada. `x_3_brief.md:19`, `app/escala/alimentacao.py:213-236` |
| Asserção desatualizada | “E a unica assercao existente que muda” | D-4. Escopo correspondente. `x_3_brief.md:20`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117` |
| Leitura antecipada das folgas | “Falha nessa leitura responde igual com e sem a carga” | D-5. Responde diretamente ao bloqueio anterior. `x_3_brief.md:21`, `x_5_verificador.md:5` |

Os RED, mutantes e limites de consulta são provas dos próprios quatro pontos. D-6 exclui expressamente os demais achados. `x_3_brief.md:22-29`, `CLAUDE.md:24-25`, `CLAUDE.md:177-178`.

## 3. Caminho sugerido na D-1

**Verde.** Consumir o envelope calculado pelo carregador existente constitui alimentação do mesmo juiz. [nao verificado]

O trecho que decide está em `app/ponto/turnos.py:3201-3214`:

```python
dias_civis = {b.pk: data_local(b.timestamp) for b in batidas}
```

O próprio carregador calcula os extremos e forma:

```python
envelope = (frozenset(cids), carga_ini, carga_fim)
```

A resposta sobre o dia continua sendo produzida por `_dia_das_batidas_puro`, depois do julgamento dos turnos. `app/ponto/turnos.py:3238-3240`.

D-1 permite reutilizar os limites já calculados, respeitando a L-002 e a proibição de juiz novo. `app/docs/LEIS.md:60`, `CLAUDE.md:74-76`, `x_3_brief.md:17,37`.

## Fila

- **Precisão do envelope.** As células usam `carga_fim`, enquanto os vínculos candidatos usam `fim_carga`, acrescidos das geradoras. D-2 exige preservar essa distinção. `app/ponto/turnos.py:3212-3216,3229-3231`.
- **Precisão da D-5.** A consulta histórica é dispensada quando `vinculos` está vazio. A foto do vínculo ativo e as geradoras declaradas pelas células também integram o comportamento anterior. `app/ponto/precedencia.py:380-397`, `app/colaboradores/services/calendario.py:531,730-743`.
- **Referências trocadas.** O quarto bloqueio e as duas filas vêm de x_5. O placar dos nove vermelhos vem de x_2. `x_5_verificador.md:5,11`, `x_2_pergunta.txt:1`, `x_3_brief.md:10,22,28`.

## [nao verificado]

A cópia disponível apresenta a assinatura de `CargaDaJanela` sem `historico_ensaio` e outra função na linha 3400. A implementação descrita nos anexos corresponde a outra revisão. `app/ponto/turnos.py:3318,3400`.

Viabilidade do alargamento único, RED, mutantes, suite, Ruff, quantidade de consultas e ganho de desempenho na frota [nao verificado]. A medida do caso de origem permanece portão até o pouso. `CLAUDE.md:46-49`. [nao verificado]

## 23/12 14:25 · sessao 0a099b44a606 · - · - · origem=Ronald (tmux)

- Regra vigente: `app/docs/CORTES.md:693`, `app/docs/LEIS.md:442`, `app/docs/PROMPTS.md:2302`, `app/docs/BACKLOG.md:791`. Em `PROMPTS.md:2312`, Ronald reafirma `max(0, previsto - trabalhado)` e mantém a porta de HE existente. Os registros posteriores tratam de desenho e medição, sem mudança dessa regra (`PROMPTS.md:2315,2400`, `BACKLOG.md:2570`).
- Limiar: dez colaboradores ou dinheiro errado exportado. Abaixo desse limite, cadastro ou lista DP. Proposta de teto expressa e dependências obrigatórias na entrada da obra (`CLAUDE.md:250–289`).
- Caso HJ-093 registrado em `BACKLOG.md:816`, com 24 dias de 22 colaboradores em outubro/empresa 2. Exportação [nao verificado].
- Motor exige novo `!`. `BACKLOG.md:3508` informa que o aval anterior foi gasto em `86c1d70ef`. Regra de pouso exige DIFF e exportada intacta (`CORTES.md:693`, `BACKLOG.md:2570`).
- O121 altera portas administrativas e preserva o juiz de exportação para relatórios e atos em lote (`CORTES.md:996–1010`). Juiz real `app/folha/export.py:670–708`.
- K1 reduzida à cobrança e marco (`LEIS.md:647`, `BACKLOG.md:2232`). Folga trabalhada muda a entrada do dia pela decisão administrativa (`BACKLOG.md:1165`). A Pirâmide rege composição e migração dos juízes (`CORTES.md:928,970`). A bateria V3 recebe casos pela regra (`BACKLOG.md:1779`, `CORTES.md:555`).
- A saída existente para entregue é Pauta DP com pago e devido, por lista fechada, com comando dry por padrão (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5–32`). O «pago» desse comando é o gravado atual, conforme `:53–57`. Pagamento histórico efetivo [nao verificado].

## 23/12 13:52 · sessao 76736621e5fe · ENTRADA-LOTE-2312 · leitura · origem=Code

RESUMO: achado | proximo: JUSTIFICATIVA-PAGA-O-PERIODO — retomar pela sonda da HJ-093, medindo abono, falta e DSR | onde: app/docs/BACKLOG.md:816

## Regra de entrada

Apliquei os cinco critérios de abertura, incluindo o mínimo de 10 colaboradores, a possibilidade de resolver pela porta existente, a absorção pela obra dona do juiz e o teto de voltas. `CLAUDE.md:255-283`. [nao verificado]

Para todas as sondas propostas:

- Competência pela autoridade `janela_atual` ou `janela_fechamento`. `app/ponto/janelas.py:66-75`.
- Dinheiro pela função `recalcular_fechamento_mes`, com `somente_leitura=True`, `retornar_objeto=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. `app/ponto/services/fechamento.py:654-679,755`.
- Estratificação pelo atributo da causa, conferida na competência anterior. `CLAUDE.md:264-269`.

Os números históricos abaixo são os registrados nos documentos da cópia. Atualização em produção e identidade Git da cópia [nao verificado].

## 1. DESLIGAR-LIQUIDA-TUDO

**(0) Estado:** absorvida pela DESLIGADO-PORTA-DO-CHAMADO, inicialmente item (d) da O50. A fatia de origem pousou em 18/12, `b4ba47a7c`. A porta de reversão do passivo foi arquivada. `app/docs/BACKLOG.md:748,1524,2074,2385`, `app/docs/RELATO.md:14881`.

**(1) Já faz?** Sim, quanto à liquidação na origem. `executar_desligamento` chama `_efetivar`, percorre o universo de liquidação, encerra perguntas pela via própria e fecha disputas e chamados. O cron usa a mesma porta. O antigo requisito de criar especificamente `desligamento_revisao` não teve entrega confirmada. `app/colaboradores/services/desligamento.py:137-185,225-269`, `app/chamados/models.py:3744-3753`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:32-45`.

**(2) Medida:**

- 13/11: 39 respostas sem veredito em sete disputas e 396 chamados no levantamento inicial. `app/docs/RELATO-ARQUIVO.md:46371`.
- 18/12: saldo de 48 chamados de 10 desligados. `app/docs/PROMPTS.md:3994`.
- Dias e minutos por competência [nao medido].

Sonda mínima: `reparar_passivo_desligamento` em DRY, usando `classificar_vivos_desligados` e `universo_da_liquidacao`. Agrupar perguntas e chamados por colaborador, dia do fato e competência, consultando a conta correspondente. `app/chamados/management/commands/reparar_passivo_desligamento.py:24-59`.

**(3) Saída existente:** lista administrativa do passivo. O comando recusa `--apply`. `app/chamados/management/commands/reparar_passivo_desligamento.py:25-26`.

**(4) Dependência:** eventual alteração do encerramento dos vínculos ou da cobrança cruza ORDEM-CADASTRO-CELULA. A liquidação das perguntas já tem dona própria. `app/docs/BACKLOG.md:2232,2385`.

**(5) Apetite:** zero voltas independentes. Eventual retomada do passivo exige caso real e reversão. Tocaria `reparar_passivo_desligamento.py`, a porta de desligamento e seus testes. Alteração de escala, vínculo ou gravado exportado exige `!`. `app/docs/BACKLOG.md:2074`, `CLAUDE.md:193-196`.

## 2. HJ-091-REJEITADA-SOBREVIVE-A-JANELA

**(0) Estado:** decidida em 13/12, às 23:42, pela saída de aviso ao DP. Entrega do aviso específico [nao verificado]. `app/docs/BACKLOG.md:750`.

**(1) Já faz?** Parcialmente. O espelhamento preserva a rejeitada enquanto ela existe. A retirada do dia da janela pode apagar a ausência pela FK, inclusive rejeitada. O retorno do dia pode criar uma nova ausência aprovada. `app/ponto/services/ausencia.py:1615-1662,1711-1728`.

**(2) Medida:** 18 colaboradores candidatos e zero sequências provadas em 13/12. Dias e minutos [nao medido]. `app/docs/BACKLOG.md:750`.

Sonda mínima: cruzar a trilha de alterações do agendamento com a rejeição do DP, procurando a sequência rejeitada → retirada → retorno. Consultar `efeitos_da_ausencia` e a conta da competência para os casos encontrados. `app/ferias/views.py:544-550`, `app/ponto/services/ausencia.py:1732-1743`, `app/ponto/services/efeito_ausencia.py:28-65`.

**(3) Saída existente:** aviso na edição administrativa de férias, que já possui canal de avisos, e lista de vetos ao DP. `app/ferias/views.py:525-530,560-565`, `app/ponto/services/ausencia.py:1666-1696`.

**(4) Dependência:** o aviso é independente. Uma eventual cura da persistência da rejeição altera a entrada de ausência que repercute na célula, exigindo conferência com ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2232`.

**Lei falta:** a rejeição deve sobreviver à retirada e posterior reinclusão do dia? O corte HJ-091-REJEITADA-GANHA-A-ORIGEM preserva o status no vínculo de uma rejeitada existente. L-007 disciplina escritor e trilha. Nenhum desses textos decide a sobrevivência depois da exclusão. `app/docs/PROMPTS.md:2281`, `app/docs/LEIS.md:65,140`, `app/docs/BACKLOG.md:750`.

**(5) Apetite:** zero voltas de obra. Se o aviso estiver faltando, proposta de uma volta em `ferias/views.py` e teste da edição. Sem necessidade de motor, escala, vínculo ou exportada para entregar o aviso. `CLAUDE.md:270-283`.

## 3. PARIDADE-ABSOLVIDAS-168

**(0) Estado:** absorvida pela BUG-PAR. A obra dona foi encerrada e a BUG-PAR-VOLTA-AGORA pousou em 16/11, merge `41f5648af`. `app/docs/BACKLOG.md:752,2683,2807`.

**(1) Já faz?** A porta e o universo congelado existem. O predicado lê a via, o carimbo anterior a 18/10 e a lâmpada do marco. O contador distingue pendência administrativa, entregue, sem dia e resolvida. Aplicação efetiva das 103 [nao verificado]. `app/chamados/services/materializacao.py:279-308,326-356`, `app/chamados/services/validacao.py:343-405`.

**(2) Medida:** em 13/11, 168 respostas de 70 colaboradores, competências 07–11. Das 168, 65 acesas e 103 destinadas ao tratamento da BUG-PAR, sendo 87 apagadas e 16 indecidíveis. `app/docs/BACKLOG.md:752`, `app/docs/RELATO-ARQUIVO.md:46340-46342`. Dias distintos e minutos [nao medido].

Sonda mínima: `bug_par_103` em DRY, contador real e `competencia_do_fato`, agrupando colaboradores, dias e respostas pelo destino. Consultar a lâmpada e a conta real do espelho para quantificar minutos. `app/chamados/management/commands/bug_par_103.py:37-95`, `app/chamados/services/materializacao.py:872-885`.

**(3) Saída existente:** lista ao DP para o saldo. O corte posterior mantém as listas 163/75/84 sem plantio. `app/docs/CORTES.md:1003`.

**(4) Dependência:** competência entregue e competência paga cruzam O121 e ORDEM-CADASTRO-CELULA. O corte das listas continua delimitando a ação. `app/docs/CORTES.md:1003`, `app/docs/PROMPTS.md:4297`.

**(5) Apetite:** zero voltas. Os arquivos da porta já existem em `chamados/services/materializacao.py`, `validacao.py` e `management/commands/bug_par_103.py`. Qualquer intervenção no gravado exportado exige `!` específico. `app/docs/PROMPTS.md:2242`, `CLAUDE.md:193-196`.

## 4. RAIOX-DIAS-DERIVA

**(0) Estado:** feita em 13/12, às 04:02, merge `00d5b2e31`. As sobras pertencem à RAIOX-DIAS-DERIVA-FILA. `app/docs/BACKLOG.md:753-754`.

**(1) Já faz?** Sim. Preview, matriz e PDF passaram a consumir os dias publicados pelo juiz e a mesma função de contagem. `app/folha/views.py:339-362,435-444,608-661`, `app/folha/fora_da_folha.py:119-188`, `app/folha/retidos_pdf.py:94`.

**(2) Medida:** em 13/12, 148 colaboradores tinham contagem divergente no preview/PDF e 146 colaboradores, com 620 dias divergentes, na matriz. `app/docs/RELATO.md:9112`. Minutos [nao medido].

Sonda mínima: chamar `dias_que_seguram` e `quantidade_dias_retidos` por empresa e competência, confrontando datas e contagens das três testemunhas e consultando a conta dos dias divergentes. `app/folha/fora_da_folha.py:129-188`.

**(3) Saída existente:** JA FAZ. As pequenas sobras documentais estão na lista de ajustes. `app/docs/BACKLOG.md:754`.

**(4) Dependência:** apenas o saldo de relógio e leitura repetida cruza RC1-6 e o juiz do export. Em 20/12, 154 pessoas poderiam mudar de porta numa virada de dia durante a exportação. `app/docs/RELATO.md:3390`.

**(5) Apetite:** zero voltas da obra original. O saldo toca `folha/export.py`, `views.py`, `fora_da_folha.py` e testes da RC1-6. Sem necessidade de alterar motor, escala, vínculo ou gravado exportado. `app/docs/BACKLOG.md:754`.

## 5. SITUACAO-LEITOR-CRU

**(0) Estado:** pousada em 03/12, às 19:55, merge `c06ed46c7`. Confirmada na varredura de 12/12. `app/docs/BACKLOG.md:755`, `app/docs/RELATO.md:10641,11086`.

**(1) Já faz?** Sim, no escopo entregue. `esta_desligado` possui forma individual e em lote, consumida pelo fio, refresh, login, barreira de batida e retentor da folha. `app/colaboradores/services/desligamento.py:27-53`, `app/inteligencia/resumo.py:62`, `app/api/views.py:121,408-419`, `app/api/views_core.py:175,392-403`, `app/folha/export.py:1382`.

Resta um filtro por situação ativa na trava de âncora do export. Substituí-lo pelo predicado de desligado mudaria potencialmente seu universo. `app/folha/export.py:928-934`.

**(2) Medida:** em 03/12, universo de 974 colaboradores, com 544 ativos, 11 afastados, 419 desligados e zero fora dos estados autorizados. `app/docs/RELATO.md:12762`. Atingidos por competência, dias e minutos [nao medido].

Sonda mínima: comparar o juiz individual, em lote e os consumidores, incluindo a classe 12x36 sem âncora. Para divergências, consultar os dias retidos e a conta real. `app/colaboradores/services/desligamento.py:27-53`, `app/folha/export.py:928-934`.

**(3) Saída existente:** JA FAZ para a migração entregue. `app/docs/BACKLOG.md:755`.

**(4) Dependência:** eventual saldo do filtro de âncora deve entrar no censo da PIRAMIDE ou na dona da entrada de cadastro, conforme a pergunta comprovada. `app/docs/BACKLOG.md:2232,2421`, `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas da linha pousada. Alterar a semântica restante exige medida e definição do escopo. `CLAUDE.md:263-283`.

## 6. PAR-CONFIRMADO-PELO-SUPERVISOR

**(0) Estado:** substituída integralmente por PAR-PELO-TURNO em 23/11. A substituta encerrou sem pouso em 17/12. O saldo de MOTOR-LE-O-TURNO foi transferido à DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/BACKLOG.md:761,2195,2574`, `app/docs/CORTES.md:804,907`.

**(1) Já faz?** O mecanismo de confirmação proposto não está implementado. `parear_turnos` continua sem o parâmetro `pares_confirmados` e separa pares pelo teto. A lei posterior determina o tratamento do teto por aviso, respeitando o limite de 26h. `app/ponto/turnos.py:190-220,1177,1431-1465`, `app/docs/CORTES.md:813`.

**(2) Medida:** o corte posterior registra dois colaboradores e 2.404 minutos nos casos de HJ026 das competências 11/12. A repartição por competência e o delta monetário [nao medido]. `app/docs/CORTES.md:810,813`.

Sonda mínima: `teto_na_lista.medir`, retornando colaborador, data, vão, teto e dono. Confrontar os minutos com a apuração real por rubrica. O vão do par isoladamente não quantifica perda de pagamento. `app/ponto/services/teto_na_lista.py:39-109`.

**(3) Saída existente:** lista ao DP e caso na bateria V3, conforme a regra do dia e do turno. `app/docs/CORTES.md:813,907`, `app/docs/LEIS.md:138`.

**(4) Dependência:** DIA-DA-BATIDA-JUIZ-UNICO, FOLGA-TRABALHADA-RESOLVE e bateria V3 são os encaixes pertinentes ao saldo. `app/docs/BACKLOG.md:1165,1779,1943`.

**(5) Apetite:** zero voltas da proposta substituída. O saldo segue o teto da dona. Os arquivos relevantes são `turnos.py`, `espelho.py`, `fechamento.py` e `teto_na_lista.py`. Qualquer alteração no motor exige `!`. `app/docs/CORTES.md:907,1198`, `CLAUDE.md:193-196`.

## 7. RC1-2-VENCENDO-EXCLUI-VENCIDO

**(0) Estado:** não abriu em 12/12, às 21:25. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`.

**(1) Já faz?** O juiz `vencendo` exclui vencidos corretamente. O serviço `periodos_vencendo` e a lista da tela ainda possuem filtro divergente, baseado no limite superior e no estado salvo. `app/ferias/models.py:94-105,255-261`, `app/ferias/services.py:256-270`, `app/ferias/views.py:64-67`.

A lei escrita exige a exclusão de vencidos. `app/docs/CORTES.md:654`.

**(2) Medida:** zero vencidos entre 28 períodos listados, três empresas, em 12/12. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`. Dias e minutos [nao medido].

Sonda mínima: comparar `periodos_vencendo` com `vencendo` e `status_de_periodo` em todo o universo, agrupando as divergências por colaborador e competência do dia limite. `app/ferias/services.py:256-270`, `app/ferias/models.py:94-105,255-261`.

**(3) Saída existente:** acompanhamento pela lista de férias. A medida registrada fecha a entrada como obra. `app/docs/BACKLOG.md:777`.

**(4) Dependência:** eventual migração da pergunta pode integrar a PIRAMIDE mediante comprovação no censo. `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas agora. Se reabrir pela medida, proposta de uma volta em `ferias/services.py`, `views.py` e teste próprio. Sem necessidade de motor, exportada, escala ou vínculo. `CLAUDE.md:268-283`.

## 8. RC1-3-FRACAO-14

**(0) Estado:** baixa em 12/12, às 21:32. `app/docs/BACKLOG.md:778`, `app/docs/RELATO.md:9223`.

**(1) Já faz?** Sim. No escopo autorizado, o texto informa até três frações, sendo uma de pelo menos 14 dias, e corresponde ao juiz. O piso de cinco dias pertence à FRAC5-MINIMO-5. `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:264-273`, `app/ferias/test_frac5_texto_agendar.py:35-54`, `app/docs/CORTES.md:655,663`.

**(2) Medida:** em 14/11, cinco agendados e zero com fração inferior a cinco dias. `app/docs/CORTES.md:663`. Histórico, dias e minutos por competência [nao medido].

Sonda mínima: agrupar agendamentos por período aquisitivo, chamar `violacoes_de_fracionamento` e distribuir os dias das frações pelas competências. `app/ferias/models.py:264-273`.

**(3) Saída existente:** aviso já presente na tela de agendamento. `app/templates/ferias/agendar.html:10`.

**(4) Dependência:** o saldo de cinco dias está registrado na FRAC5, fora do escopo já entregue. `app/docs/BACKLOG.md:778,806`.

**(5) Apetite:** zero voltas e zero arquivos a alterar para esta linha. `app/docs/RELATO.md:9223`.

## 9. RC1-6-EXPORT-FILTRO-NO-JUIZ

**(0) Estado:** saldo vivo. A PAR deixou de travar em 17/12. Em 20/12, a RC1-6 recebeu a sobra de relógio e leitura repetida do Raio-X. `app/docs/BACKLOG.md:754,810`, `app/docs/RELATO.md:3390,3426`.

**(1) Já faz?** O TXT já recebe o filtro `STATUS_NO_TXT = ('aberto', 'aprovado')` pela montagem. O juiz ainda classifica fechamentos de todos os estados, contrariando a localização exigida pelo corte. `app/folha/export.py:801,828-839,881-911`, `app/docs/CORTES.md:658`.

**(2) Medida:** em 20/12 foram registradas 154 pessoas que poderiam mudar de porta na virada do relógio. O alcance exclusivo do filtro de status e seu delta em minutos [nao medido]. `app/docs/RELATO.md:3390`.

Sonda mínima:

- Chamar `classificar_export` sobre gravados e objetos destacados da recalculadora.
- Confrontar seu resultado com `montar_linhas_export`, indicando divergências de entrada por status, colaborador, competência e rubrica.
- Conferir também a segunda resposta do juiz, `travas_aprovacao`, e a igualdade do TXT.

`app/folha/export.py:804-859,881-897`, `app/core/juizes.py:338-339`.

**(3) Saída existente:** a correção cabe no juiz atual. Uma lista ao DP não resolve a divergência entre testemunhas. `app/docs/LEIS.md:60`, `app/docs/CORTES.md:658`.

**(4) Dependência:** proponho **FATIA DE O121**, que trabalha sobre a porta de geração do TXT e consome o mesmo veredito. Coordenar com ORDEM-CADASTRO-CELULA e a PIRAMIDE. Esse encaixe é proposta técnica. O registro existente ainda identifica RC1-6 como saldo próprio. `app/folha/views.py:207-260`, `app/docs/BACKLOG.md:810,1414-1416,2232`, `app/docs/RELATO.md:3426`, `app/docs/CORTES.md:970`.

**(5) Apetite:** proposta de uma volta depois da medida e do encaixe com a dona. Tocaria `folha/export.py`, `views.py`, `fora_da_folha.py`, testes e o texto da lei de 31/07. O corte exige TXT idêntico e competências 09/10 intactas. Qualquer alteração efetiva do gravado exportado exige `!`. `app/docs/CORTES.md:658`, `CLAUDE.md:193-196,277-283`.

## 10. FERIADO-RUBRICA-DO-FLAG-CORRENTE

**(0) Estado:** fechada sem obra em 13/12, às 22:22. O caso col940 pertence ao item G da FERIADO-K1-MOTOR. `app/docs/BACKLOG.md:819,2389`, `app/docs/PROMPTS.md:3166`.

**(1) Já faz?** Continua existindo a leitura do flag corrente. O caminho atual passa pelo fechamento, `particionar_ft`, `rubrica_da_folga` e `feriado_vira_folga`. O DNA gerado não contém aquele flag. `app/ponto/services/fechamento.py:1241-1264`, `app/ponto/calculador/regras.py:390-463`, `app/escala/models.py:1524-1555`, `app/ponto/management/commands/gerar_celulas.py:73-129`.

**(2) Medida:** em 15/11, zero mudanças atribuídas ao flag em 31 colab-competências. O único movimento, col940 em 09/2026, veio do fallback de dia de trabalho. `app/docs/BACKLOG.md:819`. Dias e minutos atribuíveis ao flag [nao medido].

Sonda mínima: medir a partição FT pela recalculadora em leitura, variando o flag somente em memória, e comparar os minutos de FT, HE de feriado e saldo. Identificar separadamente a ausência da célula pelo juiz `eh_dia_trabalho`. `app/ponto/calculador/regras.py:418-463`, `app/escala/models.py:1216-1243,1399,1516-1520`.

**(3) Saída existente:** fechamento da entrada. Novo caso de cadastro segue lista ao DP. `app/docs/BACKLOG.md:819`, `app/docs/LEIS.md:124`.

**(4) Dependência:** FOLGA-TRABALHADA-RESOLVE toca a fronteira de folga trabalhada. O saldo G já tem dona, FERIADO-K1-MOTOR. `app/docs/BACKLOG.md:1165,2389`.

**(5) Apetite:** zero voltas. Alterar DNA, vínculo, gravado exportado ou motor exige `!` no escopo correspondente. `CLAUDE.md:193-196`, `app/docs/LEIS.md:71`.

## 11. FRAC5-MINIMO-5

**(0) Estado:** viva guardada, sem construtor. A candidata `b7d6b6aed` depende de novo corte para pouso. `app/docs/BACKLOG.md:806`, `app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:2290`.

**(1) Já faz?** Não. `violacoes_de_fracionamento` cobra o máximo de três frações e uma com pelo menos 14 dias. Falta o mínimo de cinco dias nas demais. `app/ferias/models.py:264-273,357-386`.

A regra dos cinco dias está registrada inclusive no inventário da CCT, como conflito do código atual. `app/docs/LEIS.md:852`.

**(2) Medida:** cinco agendados e zero com fração inferior a cinco dias em 14/11. O histórico completo, os colaboradores atingidos atualmente, dias e minutos [nao medido]. `app/docs/CORTES.md:663`, `app/docs/RELATO.md:17456-17462`.

Sonda mínima: chamar o juiz em todos os períodos aquisitivos com frações agendadas, em gozo ou concluídas. Identificar as frações de um a quatro dias aceitas, distribuir os dias pela competência e medir eventual repercussão na folha pela recalculadora. `app/ferias/models.py:264-273`, `app/ponto/services/fechamento.py:654-679`.

**(3) Saída existente:** aviso ao DP, seguido de eventual validação simples na origem. Há registro do aviso na fila da API-RETIDOS-ROTULO. `app/docs/RELATO.md:10312`, `CLAUDE.md:179-184`.

**(4) Dependência:** `AgendamentoFerias.clean` e seus escritores já constituem a origem da validação. A eliminação de leitores paralelos pode integrar a PIRAMIDE se confirmada no censo. `app/core/juizes.py:289`, `app/ferias/services.py:330-332,717-762,802`, `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas agora. Se o novo corte autorizar após a medida, proposta de uma volta limitada ao juiz e às portas de agendamento, remarcação e aprovação. Arquivos `ferias/models.py`, `services.py`, `situacao.py`, templates e testes. `app/docs/BACKLOG.md:806`.

A regra material está identificada. Falta autorização de pouso, conforme o corte literal. `app/docs/CORTES.md:663`.

## 12. HJ-093

**(0) Estado:** absorvida pela JUSTIFICATIVA-PAGA-O-PERIODO em 13/12, às 23:42. A condição de retorno após HJ-090 está satisfeita documentalmente, pois HJ-090 pousou em 11/12. `app/docs/BACKLOG.md:816,2336,2570`, `app/docs/LEIS.md:142`.

**(1) Já faz?**

- **Pergunta:** sim. A resposta sem veredito permanece viva pelo juiz O168. A recusa administrativa exige motivo. `app/chamados/models.py:2082-2136`, `app/chamados/services/validacao.py:985-1021`, `app/docs/CORTES.md:651`.
- **Cadastro:**

[truncado em 20000 de 24615 caracteres]

## 23/12 13:50 · sessao ec410050f4a0 · - · - · origem=Ronald (tmux)

### RC1-6-EXPORT-FILTRO-NO-JUIZ

0. Viva, com saldo adicional da RAIOX-DIAS-DERIVA-FILA. PAR deixou de travar em 17/12. `app/docs/BACKLOG.md:754,810`.
1. O TXT filtra os estados previstos, porém a classificação ainda aceita todos os estados. O corte exige centralizar o filtro no juiz. `app/folha/export.py:801-839,881-911`; `app/docs/CORTES.md:658`.
2. Sonda somente leitura. Comparar `classificar_export` e `montar_linhas_export`, com fechamentos gravados e recalculados em memória, por competência. Contar pessoas divergentes, dias e minutos das rubricas e comparar TXT byte a byte. `app/ponto/services/fechamento.py:654-679`. Em 20/12, 154 pessoas poderiam mudar de porta caso a leitura atravessasse a virada do dia, risco do saldo RAIOX. Delta efetivo da RC1-6 [nao medido]. `app/docs/RELATO.md:3390`.
3. Cabe nas portas atuais do TXT. Preservar ambas as respostas do juiz, inclusive travas de aprovação. `app/folha/views.py:207-260`; `app/core/juizes.py:338-339`.
4. FATIA DE O121, com coordenação da K1 e dos selos da pirâmide. `app/docs/BACKLOG.md:1414,2232`; `app/docs/RELATO.md:3426`; `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:73-74`.
5. Teto proposto de uma volta, após as dependências. `folha/export.py`, `folha/views.py` e respectivos testes. TXT idêntico, 09/10 intactas conforme corte. Qualquer escrita em gravado exportado exige `!`. `app/docs/CORTES.md:658`; `CLAUDE.md:193-195,277-283`.

### FERIADO-RUBRICA-DO-FLAG-CORRENTE

0. Fechada sem obra em 13/12 às 22:22. G segue em sua própria decisão. `app/docs/BACKLOG.md:819`.
1. A dependência do flag corrente subsiste. `recalcular_fechamento_mes` chama `particionar_ft`, que lê `feriado_vira_folga` e consequentemente `trabalha_em_feriado` do vínculo. O DNA congela outros atributos. `app/ponto/services/fechamento.py:1241-1264`; `app/ponto/calculador/regras.py:418-463`; `app/escala/models.py:1524-1555`; `app/ponto/management/commands/gerar_celulas.py:73-129`.
2. Em 15/11, zero movimento pelo flag em 31 colab-comp. Col940 apresentou movimento no saldo da 09, de −4,24 para −6,44, pelo fallback de dia sem célula. `app/docs/BACKLOG.md:745,819`. Sonda contrafactual em memória isolando a flag na função `particionar_ft`, comparando minutos por rubrica e dias por competência. A fonte do fallback é `app/escala/models.py:1216-1243,1399-1520`. Minutos e exposição atual [nao medido].
3. Fecha pela medida. Eventual cadastro incorreto segue a lista ao DP. `app/docs/LEIS.md:124`; `CLAUDE.md:269-275`.
4. G transferida à FERIADO-K1-MOTOR por corte posterior. A FOLGA-TRABALHADA-RESOLVE altera a porta de decisão em folga. `app/docs/PROMPTS.md:3166`; `app/docs/BACKLOG.md:1165,2389`.
5. Zero voltas. Alterar retroativamente dados de escala, vínculo, gravado exportado ou motor exigiria `!`. `CLAUDE.md:193-195`.

### FRAC5-MINIMO-5

0. Viva guardada, sem autorização de pouso. FRAC5 original absorvida. `app/docs/BACKLOG.md:804,806`; `app/docs/PROMPTS.md:2290`.
1. O juiz verifica máximo de três frações e uma com pelo menos 14 dias. Uma fração adicional de 1–4 dias passa. `app/ferias/models.py:264-273,357-386`. Agendar chama `clean`, remarcar usa `_trocar_janela` e aprovar chama `full_clean`. `app/ferias/services.py:330-332,717-762,802`.
2. Em 14/11, cinco agendamentos, zero frações inferiores a cinco dias. `app/docs/CORTES.md:663`. Histórico [nao medido]. Sonda agrupa agendamentos válidos por período aquisitivo, roda `violacoes_de_fracionamento`, cruza frações de 1–4 dias com a grade real da competência, conta colabs/dias/minutos e compara abono em leitura. `app/ferias/models.py:264-273,362-365`; `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:386-421`.
3. Aviso ao DP já previsto em `app/docs/RELATO.md:10312`. A autorização de construir e pousar a correção guardada depende de novo corte. `app/docs/RELATO.md:17456-17462`.
4. Dependência direta das cinco obras vivas [nao verificado]. A regra de fracionamento consta do conflito de CCT registrado. `app/docs/LEIS.md:852`.
5. Zero voltas independentes agora. Após nova medida e corte autorizando a cura, propor uma volta para `ferias/models.py`, `services.py`, `situacao.py` e testes. Cura na porta de férias sem alteração dos arquivos invioláveis, condicionada ao escopo do corte. `app/docs/BACKLOG.md:806`; `CLAUDE.md:193-195,277-283`.

### HJ-093

0. Absorvida pela JUSTIFICATIVA-PAGA-O-PERIODO, que permanece reaberta. `app/docs/BACKLOG.md:816,2570`; `app/docs/CORTES.md:709`.
1. A pergunta viva por resposta sem veredito está correta pela O168. `app/chamados/models.py:2082-2136`; `app/docs/CORTES.md:651`. O admin pode recusar com motivo. `app/chamados/services/validacao.py:985-1021`. A dimensão financeira permanece divergente da regra. A grade marca justificativa aprovada pelo dia, o cartório dispensa lâmpadas faltantes, o fechamento injeta datas justificadas, o motor abona dias previstos sem trabalho. `app/escala/utils.py:1317-1327,1386-1391`; `app/ponto/services/cartorio.py:860-891`; `app/ponto/services/fechamento.py:914-922`; `app/ponto/motor_calculo_v2.py:3001-3050`. A regra exige pagar o complemento até o previsto. `app/docs/CORTES.md:693`.
2. Em 13/12 às 23:42, 24 dias de 22 colabs em out/emp2. Minutos [nao medido], entregue [nao verificado]. `app/docs/BACKLOG.md:816`. Sonda pelo universo completo da competência, justificativas aprovadas `esqueci_saida` sem saída informada, cruzando atas com dispensa por justificativa, grade soberana, `por_dia_da_grade` e `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True)`. Medir dias, abono, faltas, DSR e minutos por competência, separando ausência de âncora. `app/ponto/models.py:120-154`; `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:386-421`; `app/ponto/services/fechamento.py:654-679`.
3. Recusa humana e cadastro pela porta existente. Esqueci saída sem batida casada é CADASTRO pela regra. `app/docs/CORTES.md:614`. Cura financeira estrutural segue a dona.
4. FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO. Coordenar a K1 para cobrança e marco da competência paga, e O121 se houver alteração nas portas humanas. `app/docs/BACKLOG.md:2570`; `app/docs/PROMPTS.md:4297`.
5. Propor uma volta de sonda e uma de cura na dona, após comprovação financeira. Possíveis arquivos `escala/utils.py`, `ponto/services/cartorio.py`, `fechamento.py`, `dia_pago.py` e testes. Motor ou gravado exportado exigem `!`. A condição histórica exige zero faltas inteiras adicionais, zero DSR perdido adicional e proteção das exportadas. `app/docs/CORTES.md:614,693`; `CLAUDE.md:193-195`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| RC1-6 | Sim | FATIA DE O121 | 154 risco de virada do relógio, delta [nao medido] | Sonda conjunta, `RELATO.md:3390` |
| FERIADO-RUBRICA | Não | FECHAR | 0/31 | Manter G na dona, `BACKLOG.md:819` |
| FRAC5-MINIMO-5 | Sim, guardada | LISTA AO DP | 0/5 agendamentos históricos | Medir e emitir aviso, `RELATO.md:10312` |
| HJ-093 | Não, absorvida | FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO | 22 colabs, 24 dias, minutos [nao medido] | Sonda da dona e decisão humana, `BACKLOG.md:816` |

Nenhuma dessas quatro linhas prova dinheiro incorreto já entregue pela própria classe analisada. `app/docs/BACKLOG.md:806,810,816,819`; [nao verificado].

## 23/12 13:49 · sessao 704d88fd7971 · - · - · origem=Ronald (tmux)

| Linha | Viva independente | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| DESLIGAR-LIQUIDA-TUDO | Não | FECHAR | 48 chamados de 10 desligados no saldo de 18/12. Dias/minutos [nao medido] | DRY administrativo. Passivo arquivado e aplicação proibida. Origem pousada. `BACKLOG.md:2074,2385`, `PROMPTS.md:3994`, `RELATO.md:14881` |
| HJ-091-REJEITADA-SOBREVIVE-A-JANELA | Não | LISTA AO DP | 18 candidatos, nenhuma sequência provada em 13/12. Minutos [nao medido] | Conferir aviso na edição. Preservação após saída e retorno da janela exige lei. `BACKLOG.md:750`, `ferias/views.py:525-530,560-565`, `ponto/services/ausencia.py:1711-1728` |
| PARIDADE-ABSOLVIDAS-168 | Não | FECHAR | 168 respostas, 70 colabs, 103 destinadas à obra BUG-PAR, comps 07–11. Dias/minutos [nao medido] | DRY pela porta existente, saldo entregue ao DP. `BACKLOG.md:752`, `RELATO-ARQUIVO.md:44841,46340-46342`, `CORTES.md:1003` |
| RAIOX-DIAS-DERIVA | Não | JA FAZ | Em 13/12, 148 colabs com contagem errada, 146 colabs e 620 dias divergentes. Minutos [nao medido] | Fechar original. Resíduo do relógio e leitura repetida na RC1-6. `BACKLOG.md:753-754`, `RELATO.md:9112,3390` |

As quatro consolidações completas, com caminhos, sondas, leis, dependências e limites das voltas, foram encaminhadas ao agente principal.

## 23/12 13:49 · sessao 7b5b3ef00235 · - · - · origem=Ronald (tmux)

- **SITUACAO-LEITOR-CRU** — não viva, pousada em 03/12 às 19:55. O juiz funciona por objeto e lote. Resta filtro cru por situação ativa na trava de âncora, cuja equivalência ao juiz exige medida e decisão de escopo. **JA FAZ**, 0 voltas da obra original. `app/docs/BACKLOG.md:755`, `app/colaboradores/services/desligamento.py:27`, `app/folha/export.py:928`.
- **PAR-CONFIRMADO-PELO-SUPERVISOR** — não viva, substituída pela PAR, posteriormente encerrada sem pouso. O resíduo HJ026 pertence à DIA-DA-BATIDA-JUIZ-UNICO. **FECHAR** a linha original, lista ao DP e fatia da dona. Medidos 2 colabs e 2.404 minutos nas competências 11 e 12, repartição [nao medido]. `app/docs/BACKLOG.md:761`, `app/docs/CORTES.md:804`, `app/docs/CORTES.md:810`, `app/docs/CORTES.md:907`.
- **RC1-2-VENCENDO-EXCLUI-VENCIDO** — não abre. O juiz exclui vencidos, mas o serviço e a lista possuem filtro divergente. 0 de 28 períodos afetados em 12/12. **FECHAR**, reabrir conforme a entrada vigente. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`, `app/ferias/models.py:255`, `app/ferias/services.py:256`, `app/ferias/views.py:64`.
- **RC1-3-FRACAO-14** — baixa em 12/12, texto alinhado ao juiz. **JA FAZ**, 0 voltas. A cobrança de cinco dias pertence à FRAC5-MINIMO-5. Medida anterior de cinco agendados, nenhum abaixo de cinco dias. `app/docs/RELATO.md:9223`, `app/docs/CORTES.md:663`, `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:264`.

## 23/12 13:45 · sessao 82c7d8ebb1aa · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir o alcance atual e pedir ! para a cura na origem | onde: app/ponto/motor_calculo_v2.py:2217

## 1. Lei viva

**A L-084 responde ao caso. O desconto correto da pausa cadastrada é zero.**

| Grandeza | Minutos |
|---|---:|
| Trabalho entre 10:00 e 18:20 | 500 |
| Distância da entrada ao marco | 280 |
| Distância da saída ao marco | 280 |
| Desconto cadastral pela exceção L-084 | 0 |
| Trabalhado pela regra | **500** |

Fundamento: dado fornecido, `app/docs/LEIS.md:118` e `app/docs/PROMPTS.md:3996`.

### Confronto dos avais

| Fonte | Conclusão |
|---|---|
| `PROMPTS.md:3990` | Regra geral do desconto parcial, conforme o trecho alcançado. |
| `PROMPTS.md:3996` | Exceção expressa para dia L-084. Nomeia col1023 em 06/11 e 12/11. |
| `CORTES.md:859` e `CORTES.json:2819` | O aval posterior das 16:15 mantém col1023 de 06/11 entre os casos obrigatórios da L-084. |
| `LEIS.md:82,118` | Regra geral da pré-assinalação e regra do cadastro que não descreve o dia. |
| `BACKLOG.md:1957` | Registra expressamente a classe pausa × cadastro em dia L-084. |
| `PROMPTS.md:4175` | Autoriza a construção da fatia O49/L-031/L-032. Substitui a parte B do aval de 21/12 às 10:25. |
| `PROMPTS.md:4201` | Responde às duas perguntas de desenho registradas em `RELATO.md:149`. |
| `RELATO.md:14875` | Registra que a decisão específica da L-084 superou a c68. |

O anexo `x_2_aval_desenho.txt` declara expressamente que a resposta de 21/12 não constitui lei nova e remete ao item 2 do aval geral das 10:13 de 18/12. A pergunta registrada em `RELATO.md:149` trata da extensão do desconto e da indenização no turno curto.

Revogação da exceção L-084 por aval posterior: **[nao verificado]**.

**Veredito: a lei escrita responde. A lacuna é de implementação.** `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:2157–2219`.

## 2. Caminho do código

### Origem e alimentação

| Etapa | Local |
|---|---|
| Carregamento das células, batidas apuráveis e vínculos | `app/ponto/services/fechamento.py:848–910` |
| Montagem do motor CCT com as células alimentadas | `app/ponto/services/fechamento.py:977–1011` |
| Apuração por fatia, sob o contexto das atas | `app/ponto/services/fechamento.py:400–424` |
| Montagem dos turnos pelo juiz | `app/ponto/motor_calculo_v2.py:976–991` |
| Associação do período ao dia da jornada | `app/ponto/motor_calculo_v2.py:2791–2798` |
| Classificação de folga e chamada de `calcular_periodo` | `app/ponto/motor_calculo_v2.py:2864–2879` |

### Onde nasce o desconto indevido

O escritor da decisão é `MotorBase._pausa_pre_assinalada`, em `app/ponto/motor_calculo_v2.py:2157`.

A função exige:

- célula alimentada, correspondente ao vínculo e com ata (`:2164–2180`);
- turno único, ausência de pausa batida e flag de indenização falsa (`:2182–2188`);
- resposta válida de `periodos_do_dia`, com pontas coincidentes (`:2190–2198`).

Em seguida lê as pausas declaradas, constrói as janelas, carimba `pausa_pre_assinalada_min` e devolve a interseção com o período efetivo. **Nesse caminho falta a pergunta à `_cadastro_nao_descreve`.** `app/ponto/motor_calculo_v2.py:2200–2219`.

Os dois ramos consumidores são:

- Comercial: `app/ponto/motor_calculo_v2.py:3663–3696`.
- 12x36: `app/ponto/motor_calculo_v2.py:3196–3239`.

Ambos descontam a pausa, gravam `intra_descontada` e alimentam o trabalhado, a base da HE e o noturno.

### Por que a L-084 existente não protege esse desconto

A janela de HE pergunta ao juiz pelas pontas reais em `app/ponto/motor_calculo_v2.py:1817–1829`. Sua resposta protege a geometria da janela. A decisão da pré-assinalação vem depois, em `:3663` ou `:3196`.

A pontualidade também pergunta ao juiz em `:2376`, mas pode retirar o marco de saída quando a saída está próxima do início da pausa, precisamente a classe do caso apresentado (`:2560–2565`).

Consequência: nem `_janela_fora_por_l084` nem a lista `dias_cadastro_x_realidade` constituem seleção completa para medir o problema. `app/ponto/motor_calculo_v2.py:1820–1829,2560–2565,3148`.

### Fixture versus produção

`PausaParcialCol1023PelaRegraTest` monta escala comercial, ata própria e janela HE desligada. Chama o motor real e o calculador, exigindo 480 trabalhados e zero de intra indenizada. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:39–125,737–753`.

Para as pontas exatas da fixture:

```text
500 minutos de envelope
− 20 minutos de pausa alcançada
= 480 minutos trabalhados
```

`app/ponto/motor_calculo_v2.py:2217–2218,3674–3691`.

**Em produção, o mesmo ramo existe.** Se a célula real satisfizer as guardas da função, ocorrerá o mesmo desconto. A ata, o DNA integral, o vínculo gerador e os segundos das batidas reais necessários para confirmar essa execução específica estão [nao verificado].

### Quem grava

| Destino | Local |
|---|---|
| Agregação das horas trabalhadas pelo motor | `app/ponto/motor_calculo_v2.py:324–325` |
| Gravação de `FechamentoMensal` | `app/ponto/services/fechamento.py:1265–1269,1423–1437` |
| Lavratura do dia pago, versão motor | `app/ponto/services/fechamento.py:1469–1506` |
| Alimentação do calculador pela pausa carimbada | `app/ponto/calculador/alimentacao.py:35–39,147–176` |
| Lavratura do oráculo | `app/ponto/services/fechamento.py:1520–1555` |
| Escrita de `DiaPago` | `app/ponto/services/dia_pago.py:364–382` |

O desconto nasce no motor e chega tanto ao mensal quanto à testemunha diária pelas respectivas portas. Os valores efetivamente gravados para col1023 estão [nao verificado].

## 3. Histórico e menor correção

### Onde a pergunta se perdeu

| Marco | Evidência |
|---|---|
| c64 | Barrada porque descontava pausa em dia L-084 e criava HE50. `app/docs/RELATO.md:14785` |
| c68 `5c4bd06b2` | Superada pelo aval específico das 11:43. `app/docs/RELATO.md:14872–14876` |
| c69 `d1d09c9f7` | Cura construída após esse aval. `app/docs/RELATO.md:14915` |
| c70 `96b3d9268` | Chegou a perguntar ao juiz em `turnos.py:1819`, ainda em candidata. `app/docs/RELATO.md:14941,14968` |
| c73 e voltas posteriores | Encerradas sem pouso. `app/docs/CORTES.md:859,977` |
| b1 `220d058f6` | Construção reduzida à pausa fixa. `app/docs/RELATO.md:12407` |
| `939e356b1` | Pouso documentado da b1 às 22:55 de 21/12. `app/docs/RELATO.md:12487` |

A b1 é o primeiro pouso documentado dessa construção reduzida. A cópia fornecida não contém histórico Git. O commit exato em que a consulta foi retirada ou deixou de ser incorporada está **[nao verificado]**. [nao verificado]

### Correção mínima proposta

1. **Origem.** Na função `_pausa_pre_assinalada`, antes de carimbar e devolver a janela, consultar `_cadastro_nao_descreve` com as pontas reais e os marcos datados pelo dia do turno. Reutilizar as funções de distância existentes. `app/ponto/motor_calculo_v2.py:2199–2219,2321–2337`, `app/ponto/janela_he.py:20–69`.

2. **Resposta.** Em dia L-084, impedir o desconto cadastral e preservar a valoração anterior determinada pelo aval. Publicar o dia em CADASTRO x REALIDADE pela origem existente, com deduplicação. `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:1861–1884`.

3. **Testemunha.** Corrigir o gabarito de col1023 para 500 minutos trabalhados. Exigir desconto zero, HE e pendente iguais à main e publicação em CADASTRO x REALIDADE. Cobrir janela HE ligada e desligada, além do controle com cadastro que descreve o dia. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:737–753`, `app/docs/PROMPTS.md:3996`.

4. **Indenização e limite.** A retirada do carimbo também reabre o ramo anterior de intra suprimida, que influencia o limite de HE. É necessário conferir esse resultado contra a main. A c64 já demonstrou o efeito de retirar aquela indenização: 39,9 minutos indevidos de HE50. `app/ponto/motor_calculo_v2.py:3679–3690,3817–3824`, `app/docs/RELATO.md:14785`.

**Quem mais lê a decisão:**

- Teto da pontualidade: `app/ponto/motor_calculo_v2.py:1169–1178`.
- Agregação diária da HE: `app/ponto/motor_calculo_v2.py:3817–3824`.
- Calculador e releitura dos períodos: `app/ponto/calculador/alimentacao.py:147–176,627–638`, `app/ponto/calculador/periodo.py:761–783`.
- Lista CADASTRO x REALIDADE: `app/ponto/services/cxr_na_lista.py:79`.

**PAREI ! para construir.** A menor alteração proposta toca `motor_calculo_v2.py`. O aval das 11:20 de 21/12 era restrito àquela fatia, posteriormente encerrada. Exige aval explícito de Ronald. `CLAUDE.md:122–123`, `app/docs/PROMPTS.md:4175`, `app/docs/BACKLOG.md:2955`.

## 4. Sonda da frota

Existe uma medida histórica, registrada em `app/docs/RELATO.md:14901`, feita em 18/12 sobre a candidata c68.

| Comp. | Colabs L-084 | Dias L-084 | Minutos |
|---|---:|---:|---:|
| 10 | 11 | 23 | 596 |
| 11 | 6 | 9 | 191 |
| 12 | 5 | 6 | 112 |

Esses números abrangem a sondagem histórica da pausa em parte. A reprodução na árvore atual está [nao verificado].

### Sonda proposta

Duas etapas para reduzir o custo:

- Selecionar candidatos pelo juiz da ata e pelo mesmo juiz L-084, incluindo a margem de segundos que a ata perde ao registrar HH:MM. `app/ponto/juiz_batida.py:89–110,225`, `app/ponto/motor_calculo_v2.py:2196–2198`.
- Apurar somente as competências dos colaboradores candidatos pela `autoridade_do_periodo` e somar o desconto realmente devolvido pelo motor. `app/ponto/services/espelho.py:1031,1239–1259`, `app/ponto/calculador/alimentacao.py:35–39`.

```python
import signal
from collections import defaultdict

from django.db import connection, transaction

from escala.models import CelulaDia
from ponto.calculador.alimentacao import pausas_descontadas_do_motor
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import periodo_apuracao, janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.juiz_batida import periodos_do_dia
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services.espelho import autoridade_do_periodo

ANO = 2026
MESES = (10, 11, 12)


def prazo(signum, frame):
    raise SystemExit("INCOMPLETA: prazo da sonda excedido")


def distancias(cel, entrada, saida):
    ec = cel.escala_geradora
    cels = {(cel.colaborador_id, cel.data): cel}
    hi, hf, _, _ = ec.marcos_do_dia(cel.data, celulas=cels)

    if hi is None or hf is None:
        return None, None

    e, s = localizar(entrada), localizar(saida)
    ms = marco_de_saida(s, hi, hf, e, cel.data)
    return (
        -minutos_ate_o_marco(e, hi, cel.data),
        (ms - s).total_seconds() / 60,
    )


signal.signal(signal.SIGALRM, prazo)
signal.alarm(50)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '4s'")
            cursor.execute("SET LOCAL lock_timeout = '2s'")

        juiz = MotorBase()
        candidatos = {}
        janelas = {}
        dias_candidatos = set()
        totais = defaultdict(float)

        inicio = periodo_apuracao(10, ANO, 2)[0]
        fim = periodo_apuracao(12, ANO, 28)[1]

        qs = CelulaDia.objects.filter(
            data__range=(inicio, fim),
            escala_geradora__isnull=False,
            escala_geradora__tipo_escala__intervalo_indenizavel=False,
            ata__has_key="lampadas",
        ).select_related(
            "escala_geradora__tipo_escala",
            "colaborador__empresa",
        )

        # Primeira passagem: candidatos pela célula real.
        for cel in qs.iterator(chunk_size=2000):
            col = cel.colaborador
            ec = cel.escala_geradora
            cels = {(col.pk, cel.data): cel}

            if not ec.pausas_do_dia(cel.data, celulas=cels):
                continue

            r = periodos_do_dia(
                cel, ec.tipo_escala, com_intervalo=False
            )
            if (
                r["desalinhado"] or r["em_aberto"]
                or r["nao_sei"] or r["orfas"]
                or not r["entrada"] or not r["saida"]
            ):
                continue

            de, ds = distancias(cel, r["entrada"], r["saida"])
            if de is None or ds is None:
                continue

            # Margem conservadora para os segundos ausentes da ata.
            if not any(
                juiz._cadastro_nao_descreve(de + a, ds + b)
                for a in (-1, 1)
                for b in (-1, 1)
            ):
                continue

            for mes in MESES:
                chave = (col.empresa_id, mes)
                if chave not in janelas:
                    janelas[chave] = janela_fechamento(
                        mes, ANO, col.empresa
                    )
                ini, f = janelas[chave]
                if ini <= cel.data <= f:
                    candidatos[col.pk, mes] = (col, ini, f)
                    dias_candidatos.add((mes, col.pk, cel.data))

        # Segunda passagem: desconto efetivo pelo motor real.
        for (cid, mes), (col, ini, f) in candidatos.items():
            aut = autoridade_do_periodo(
                col, ini, f, competencia=(ANO, mes)
            )

            for p in periodos_do_resultado(aut.resultado):
                if p.pausa_pre_assinalada_min is None:
                    continue

                desconto, _ = pausas_descontadas_do_motor(p)
                if desconto <= 0:
                    continue

                dia = aut.resultado.dia_da_jornada[id(p)]
                if not ini <= dia <= f:
                    continue

                cel = aut.celulas[cid, dia]
                de, ds = distancias(cel, p.entrada, p.saida)

                if juiz._cadastro_nao_descreve(de, ds):
                    assert (mes, cid, dia) in dias_candidatos
                    totais[mes, cid, dia] += desconto

        transaction.set_rollback(True)

    for mes in MESES:
        linhas = {
            (cid, dia): minutos
            for (m, cid, dia), minutos in totais.items()
            if m == mes
        }
        print(
            "COMP", mes,
            "COLABS", len({cid for cid, dia in linhas}),
            "DIAS", len(linhas),
            "MINUTOS", round(sum(linhas.values()), 2),
        )

    print("COMPETENCIAS_APURADAS", len(candidatos))
    print("DIAS_CANDIDATOS", len(dias_candidatos))
    print("COMPLETA")

finally:
    signal.alarm(0)
```

A sonda usa o corte de cada empresa (`app/ponto/janelas.py:22–66`), o dia atribuído pelo motor e o leitor único do desconto (`app/ponto/calculador/alimentacao.py:35–39`).

O corpo é compatível com o molde `bin/sombra.sh --rodar`, identificado em `bin/sombra.sh:612–628`. Para execução sem alteração dos dados de apuração da sombra, há também `bin/sonda_leitura.sh --sombra`, pois o `--rodar` repõe a lavra antes de executar a sonda (`bin/sombra.sh:136–173,624`).

Execução, contagens atuais e conclusão integral em menos de um minuto: **[nao verificado]**. O limite de tempo proposto interrompe a sonda antes de publicar contagens incompletas.

Nenhum arquivo foi criado ou alterado durante esta leitura.

## 23/12 13:42 · sessao a065fa082653 · - · - · origem=Ronald (tmux)

**Achado:** a cópia não consulta `_cadastro_nao_descreve` antes de descontar a pausa pré-assinalada. `app/ponto/motor_calculo_v2.py:2157–2219`.

- **Insumo de produção.** O fechamento carrega células em lote, batidas apuráveis e vínculos, fornece as células ao motor e executa `apurar_por_fatia`. Cada fatia executa `calcular_mes`, sob o contexto das atas julgadas. `app/ponto/services/fechamento.py:848–857`, `:874–886`, `:906–910`, `:977–1011`, `:400–424`.
- **Geometria.** O motor consulta o juiz de turnos, monta períodos, atribui o dia da jornada e determina se é folga antes de chamar `calcular_periodo`. `app/ponto/motor_calculo_v2.py:976–991`, `:2734–2744`, `:2791–2798`, `:2864–2879`.
- **Desconto.** `_pausa_pre_assinalada` exige célula correspondente ao vínculo, ata válida, escala não indenizável, turno único, ausência de pausa batida, ausência de órfãs e pontas coincidentes. Lê pausas do DNA, monta janelas e devolve a interseção com o período efetivo. A L-084 está ausente desse julgamento. `app/ponto/motor_calculo_v2.py:2164–2219`, `app/escala/models.py:1336–1349`. Comercial e 12x36 descontam os minutos na origem, carimbam segmentos e calculam trabalhado, base HE e noturno. `app/ponto/motor_calculo_v2.py:3196–3239`, `:3663–3696`.
- **Fixture.** O teste chama motor real, mas constrói empresa com janela desativada, escala comercial 6x1, DNA e ata próprios. Depois chama o mesmo caminho de alimentação e rubricas usado na lavratura do oráculo. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:39–62`, `:75–125`, `:743–753`. A classe do motor, os segundos das batidas e a ata efetiva de produção permanecem [nao verificado].
- **Testemunha e escrita.** `ResultadoMes.horas_trabalhadas` soma minutos dos períodos. O fechamento grava o mensal e lavra `DiaPago` motor, depois oráculo. O oráculo lê os carimbos, desconta a pausa pela composição dos segmentos e consome a decisão de intra indenizada do motor. `app/ponto/motor_calculo_v2.py:324–325`, `app/ponto/services/fechamento.py:1265–1269`, `:1423–1437`, `:1469–1506`, `:1520–1555`, `app/ponto/calculador/alimentacao.py:35–39`, `:147–176`, `:341–353`, `:627–638`, `app/ponto/calculador/regras.py:863`, `:885–901`, `app/ponto/services/dia_pago.py:184–197`, `:341–349`, `:364–382`.

**Atenção à sonda e à cura.** A HE consulta L-084 apenas quando a janela está ativa e vigente. O primeiro ramo registra `_janela_fora_por_l084` e retorna. A pontualidade pode recusar o marco de saída porque 18:20 está dentro do raio de 90 minutos da pausa das 18:00. Assim, a lista CXR não constitui seleção completa dos dias L-084. A sonda deve usar as pontas reais e o juiz `_cadastro_nao_descreve`, com os marcos posicionados no dia da jornada pelas funções existentes. `app/ponto/motor_calculo_v2.py:1632–1638`, `:1817–1829`, `:2560–2565`, `:2605`, `app/escala/regua_defesa.py:387`, `:437–451`, `app/ponto/janela_he.py:20–69`.

O carimbo pré-assinalado também interfere na indenização e no limite de HE, além do desconto. Se retirado, reaparece o ramo anterior de intra suprimida, que pode alterar o limite. A cura deve provar o resultado de todas essas rubricas e a publicação CXR. `app/ponto/motor_calculo_v2.py:2089–2127`, `:3679–3690`, `:3817–3824`, `:3146–3149`, `app/ponto/calculador/regras.py:885–901`.

_6826 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
