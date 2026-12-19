# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:42** · publicado em **19/12/2026 02:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:42 · sessao 364ced0766f3 · - · - · origem=Ronald (tmux)

- `empresas_exportadas_no_escopo(mes, ano, empresa_ids=ids)` consulta o juiz K6 e aceita IDs explícitos, incluindo empresas inativas. Cite `app/ponto/services/fechamento.py:1867-1911`.
- O predicado K6 exige TXT vigente sem invalidação. Cite `app/folha/export.py:668-706`.
- `empresas_com_competencia_guardada(mes, ano, empresa_ids=ids, exportadas=exportadas)` determina quais empresas estão efetivamente guardadas. Cite `app/ponto/services/fechamento.py:1932-1944`.
- A guarda da cópia contém somente setembro de 2026. Outubro, novembro e dezembro estão fora dela. Cite `app/ponto/services/fechamento.py:39-53`.
- `calcular_devido=True` com leitura pura permite calcular até competências guardadas, medindo o devido hipotético. Cite `app/ponto/services/fechamento.py:648-678,746-762,792-810`.
- As exportações efetivas da sombra estão [não verificado].
- O fechamento retorna 26 campos, incluindo mês, ano e quantitativos em horas, minutos, dias e contagens. Cite `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:2171-2175`. O impacto em reais está [não verificado]. O Domínio calcula reflexos da folha. Cite `app/folha/export.py:419-475`.

## 19/12 02:41 · sessao 01a96a46a392 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, suite e mutantes | onde: app/escala/services/cadastro_realidade.py:1222

## Cura

- Supressão pela identidade medida em `ecs_a11` e pelo mês civil de `medido_ate`. Retirada a consulta ao vínculo vigente no fim medido. `app/escala/services/cadastro_realidade.py:1027,1134-1139,1222-1226`.
- Ajustados os controles de identidade desconhecida. `app/folha/tests/test_dono_cadastral_do_dia.py:527-530,738-765`.

## RED

- `test_a11_datada_representa_lavra_apos_troca_retroativa_no_fim_medido` exige exclusivamente a datada de A, seu endereço e uma ocorrência no placar. `app/folha/tests/test_dono_cadastral_do_dia.py:579-616`.
- `test_a11_datada_representa_lavra_apos_encerrar_vinculo_sem_sucessor` exige exclusivamente a datada após o encerramento de A. `app/folha/tests/test_dono_cadastral_do_dia.py:618-635`.
- Ajustado `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` para exigir ambas quando falta `ecs_a11`. `app/folha/tests/test_dono_cadastral_do_dia.py:520-535`.

## Mutantes

Cada diff foi conferido individualmente com `git apply --check`. A execução dos respectivos testes está [nao verificado]. [nao verificado]

### M1 — Restaurar a exigência do vínculo vigente no fim medido

Deve morrer nos dois RED novos. `app/folha/tests/test_dono_cadastral_do_dia.py:579,618`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1219,8 +1219,11 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
+                from escala.alimentacao import vinculo_do_dia_carregado
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
-                if ec_medido is not None and mes_da_lavra is not None and any(
+                ec_da_lavra = (getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
+                               if dia_da_lavra is not None else None)
+                if ec_medido is not None and ec_medido == ec_da_lavra and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
```

### M2 — Ignorar a igualdade do EC

Deve morrer em `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo`. `app/folha/tests/test_dono_cadastral_do_dia.py:511`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,7 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
+                        a['codigo'] == 'A11'
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
```

### M3 — Ignorar a igualdade do mês

Deve morrer em `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,8 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M4 — Inferir o EC ausente pelo cadastro atual

Deve morrer em `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos`. `app/folha/tests/test_dono_cadastral_do_dia.py:528-530`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1220,6 +1220,9 @@
             if cod == 'A11':
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
+                if ec_medido is None and dia_da_lavra is not None:
+                    from escala.alimentacao import vinculo_do_dia_carregado
+                    ec_medido = getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
                 if ec_medido is not None and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
```

## Entrega

- [r.md](/tmp/tmp.FJHngBzV9N/r.md) com o relato e os quatro mutantes.
- Validação sintática e `git diff --check` concluídos nos dois arquivos autorizados.
- RED, suíte e execução dos mutantes reservados à certificação pelo Code [nao verificado]. [nao verificado]

## 19/12 02:41 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

O item 9 da O67b é mensurável em leitura mediante cobertura aprovada de atestado, folga suprimida pelo juiz de precedência, rótulo real de abono e linha diária lavrada com zero minutos abonados. O PDF utiliza esse mesmo rótulo. `app/ponto/precedencia.py:383-411`, `app/ponto/services/dia_decidido.py:485,543-556`, `app/relatorios/pdf_espelho.py:176-249,636-646`.

O código proposto foi enviado ao agente principal. Os demais itens dependem da sombra.

## 19/12 02:40 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

- **2799 — parcial verificável.** Carimbos de competências futuras mediante `FechamentoMensal.derivado_em` e `janela_fechamento`. app/ponto/models.py:403-474, app/ponto/janelas.py:66.
- **1941 — parcial verificável.** O drawer eleva efetivamente seu limite inferior pelo `piso_visual`. Confrontar os dias excluídos com `vinculo_do_dia`, utilizando alimentação em lote. app/colaboradores/services/drawer.py:114-126, app/ponto/services/espelho.py:17-53, app/escala/alimentacao.py:54-164,240-300.
- **1549 — item 9 verificável.** Confrontar `rotulo_de` sobre atestado incidente em folga com abono lavrado igual a zero. app/ponto/services/dia_decidido.py:485,543-556, app/ponto/precedencia.py:358-411, app/ponto/services/dia_pago.py:726-740, app/relatorios/pdf_espelho.py:636-646.
- **2266 — sombra.** O estoque O85 tem minutos identificáveis, mas o espelho já lê a linha paga. app/ponto/services/dia_pago.py:300-303, app/ponto/services/espelho.py:798-804.
- **2241 — sombra e trilha incompleta.** A apuração dos minutos chama o espelho, enquanto eventos processados são expurgados. app/ponto/services/he_pendente_lavrado.py:85-90, app/chamados/reconciliador.py:1631.
- **1930 — sombra.** A prova causal exige reproduzir o alinhamento com a classificação L-084. app/escala/utils.py:617-656.

## 19/12 02:39 · sessao 945bcee6d264 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: certificar REDs, mutantes e suíte da F21 | onde: app/ponto/tests/test_pisos_adesao_f5.py:196

## 1. B1 da F5 — curado na origem

Os três comandos passaram a obter o piso da mesma carga que contém a resposta do juiz.

| Comando | Conferência |
|---|---|
| `emitir_furo_retroativo` | Piso e contagem saem do mesmo mapa histórico. `app/ponto/management/commands/emitir_furo_retroativo.py:59-65` |
| `supra_juiz` | Mesma garantia. `app/ponto/management/commands/supra_juiz.py:109-115` |
| `reconciliar_grade` | Uma carga histórica em lote fornece o piso de cada colaborador. `app/ponto/management/commands/reconciliar_grade.py:103-115` |

A ordem está garantida na autoridade:

1. A consulta exclui retratadas. `app/ponto/turnos.py:3017`
2. O histórico é ordenado por colaborador, timestamp e PK. `app/ponto/turnos.py:3162`
3. O dicionário conserva essa ordem, e a projeção substitui somente os valores das chaves existentes. `app/ponto/turnos.py:3187,3105-3114`
4. Sem recorte de apresentação, todas as PKs dessa carga permanecem no resultado. `app/ponto/turnos.py:3226-3232`

### Corridas

| Intercalamento | Resultado atual |
|---|---|
| Nova primeira batida depois da carga | O piso já obtido permanece válido para aquela carga. |
| Retratação da primeira batida depois da carga | A resposta já obtida permanece disponível. |
| Alteração antes da carga | O juiz lê o universo apurável resultante da alteração. |
| Todas as marcas retratadas antes da carga | Histórico legitimamente vazio. Os classificadores pulam o colaborador. A grade conserva o tratamento de ausência de piso. |

`app/ponto/turnos.py:3158-3193`, `app/ponto/management/commands/emitir_furo_retroativo.py:60-65`, `app/ponto/management/commands/supra_juiz.py:110-115`, `app/ponto/management/commands/reconciliar_grade.py:105-115`.

**Limite da garantia:** se a primeira marca viva nascer depois de uma carga efetivamente vazia, `reconciliar_grade` ainda poderá conservar `flo=None` enquanto sua consulta posterior à grade já vê a marca. Essa defasagem entre cargas era possível na volta anterior. A perda de resposta para uma PK viva presente no histórico, objeto do B1, foi eliminada. `app/ponto/management/commands/reconciliar_grade.py:105-117`, `app/escala/utils.py:1454`, `app/ponto/turnos.py:3162-3193`.

### Equivalência sem corrida

**Preservada.** A seleção anterior da primeira PK por `(timestamp, pk)` equivale à primeira chave do histórico completo. Isso vale para diurnos, noturnos, saídas órfãs e colaboradores sem marca apurável. `app/ponto/turnos.py:3057-3061,3105-3114,3162-3163,3187`.

O controle adicional distingue corretamente o dia da primeira marca do menor dia julgado. Uma S de intervalo isolada às 00h01 pode pertencer a D+1, enquanto o par posterior pertence a D. `app/ponto/tests/test_pisos_adesao_f5.py:292-305`.

## 2. Selos novos

- **B1, classificadores:** os quatro casos intercalam criação ou retratação após a resposta real do juiz. Exigem piso D+2, `FURO_PRE_ADOCAO` e ausência de `FURO_SEM_COBRANCA`. Mordida pela regra. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`
- **B1, grade:** os três casos distinguem inserção anterior à primeira viva, nascimento da primeira viva e retratação com saída sobrevivente. Conferem a quantidade de dias pré-adesão. `app/ponto/tests/test_pisos_adesao_f5.py:239-276`
- **Lote:** o observador passou a conferir as primeiras PKs devolvidas pela autoridade efetivamente chamada. Permanece a exigência de um lote e quantidade constante de consultas. `app/ponto/tests/test_pisos_adesao_f5.py:307-339`

A criação, a retratação e a gravação de marcas de intervalo possuem produtores reais. `app/ponto/registro_batida.py:222-230,392-400`, `app/ponto/services/veredito_celula.py:448,490-492`.

Execução das fixtures com banco e morte comportamental dos oito mutantes [nao verificado].

## 3. Item 8 da fila anterior — curado

Os dois selos novos isolam exatamente a combinação que faltava: retratada dentro do pad e marcas vivas dez dias antes. A regressão somente no `Exists` admitiria o colaborador e produziria uma chamada ao classificador, contrariando `vistos == {}`. `app/ponto/tests/test_pisos_adesao_f5.py:278-290`, `app/ponto/management/commands/supra_juiz.py:107-109`, `app/ponto/management/commands/emitir_furo_retroativo.py:57-59`, `app/ponto/turnos.py:1848-1862`.

Mordida confirmada por leitura do caminho. Execução dos mutantes M4 e M5 [nao verificado].

## 4. Catracas

Executei independentemente os dois medidores reais em memória, com Python sem gravação de bytecode. [nao verificado]

| Medida | Volta anterior informada | Medida atual |
|---|---:|---:|
| J | 30 | 30 |
| P | 83 | 83 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações | 47 | 47 |
| A1 | 6 | 6 |
| A2 | 15 | 15 |
| B1 | 44 | 44 |
| B2 | 165 | 165 |
| Composição | 54 | 54 |

Primeira catraca com diferenças vazias nos dois sentidos. Segunda catraca com os quatro testes de números, identidades, multiplicidades, composição e `CLASSIFICAR` aprovados. `app/ponto/tests/test_contract_no_batida_date.py:391-437`, `app/core/tests/test_medida_turno_do_par.py:480-550,616-620`.

## 5. FILA — sete itens remanescentes de x_12

| Nº | Achado |
|---|---|
| 1 | **B3:** histórico de completude usa marcos fixos de d0. Escalas diferentes na segunda e terça podem divergir da atribuição histórica. Saldo ao BACKLOG. `app/ponto/management/commands/reconciliar_fantasmas.py:69-104`, `app/docs/BACKLOG.md:1925` |
| 2 | **F4:** mapa parcial recuperado pelo juiz pode deixar `erro_dia_da_jornada` em zero. `app/ponto/management/commands/diff_calculador.py:215-280`. Produtor efetivo desse mapa parcial [nao verificado]. |
| 3 | **F4:** dois turnos independentes separados por sete horas podem formar um bloco com todos os minutos atribuídos à primeira PK. `app/ponto/management/commands/e6_piso_autopsia.py:84-106` |
| 4 | **F2:** saída offline às 06h50, recebida às 12h, conserva a hora de recepção em `hora_tentativa`. `app/api/views.py:631-632,751-756`, `app/api/views_core.py:619-620,739-744` |
| 5 | **F5:** cartório ainda obtém piso civil. Uma primeira entrada reclamada pela véspera produz pisos diferentes entre consumidores. `app/ponto/services/cartorio.py:1417-1419`, `app/ponto/management/commands/supra_juiz.py:110-115` |
| 6 | **F7:** texto legado com timestamp válido, sem tipo e PK, perde a resposta anterior mesmo quando contém `entrada_timestamp`. `app/chamados/juizes.py:148-174` |
| 7 | **F7:** tentativas textuais sem PK continuam gerando consultas individuais. `app/chamados/juizes.py:174,233-234`, `app/chamados/tests/test_dia_do_fato_f7.py:178-189` |

## 6. Dinheiro e lei

O delta F21 altera o piso consumido pela classificação, pelo plano da grade e pela eventual emissão de cobrança. `app/ponto/management/commands/emitir_furo_retroativo.py:105-160`, `app/ponto/management/commands/supra_juiz.py:192-208`, `app/ponto/management/commands/reconciliar_grade.py:115-137,249-256`.

Impacto financeiro efetivo, competências exportadas e suíte Django completa [nao verificado]. Identidade criptográfica da cópia [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

L-001/L-002 sustentam a leitura da autoridade, L-025 define o universo apurável, L-085 resolve o dia da jornada e L-110 exige a mordida pela regra. `app/docs/LEIS.md:59-60,76,119,138`.

**perguntas de lei: 0**

## 19/12 02:39 · sessao 63af9398f4eb · - · - · origem=Ronald (tmux)

`anotar_vigencia(regs)` modifica os objetos e retorna a lista recebida. Para consultar entregas sem carregar o TXT, selecionar `pk`, `empresa_id`, `mes`, `ano`, `gerado_em` e `invalidada_em`. `app/folha/models.py:75–104,203–222`.

## 19/12 02:39 · sessao 33b4207c811d · - · - · origem=Ronald (tmux)

- **2416** — Medível pela divergência causal entre os horizontes da leitura de atos futuros, com `DecisaoPergunta.leitura` e `_fatos_das_perguntas`. `app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:387`.
- **2596** — Medível parcialmente pela recusa planejada que encaminharia limbo sem exportação ou ancoraria Pauta em competência aberta. `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/services/fecho_runtime.py:118`.
- **2163** — Medível parcialmente pela divergência atual entre aplicação declarada e ausência de testemunha no slot, usando a carga em lote. `app/chamados/services/materializacao.py:968`, `app/chamados/juizes.py:756`, `app/chamados/services/carga_pergunta_viva.py:67`.
- **2135** — Medível como exposição institucional posterior ao TXT vigente. O impacto causal sobre rubricas e a Pauta exige reprodução. `app/chamados/services/regularizacao_ext.py:67`, `app/folha/export.py:668`.
- **2170** — Exige reprodução da porta. A oferta histórica de cada POST está [nao verificado]. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`.

Assinaturas, filtros, cargas e limitações foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 19/12 02:39 · sessao a7bb03997afe · - · - · origem=Ronald (tmux)

- **2091: mensurável parcialmente.** A trilha estruturada (`app/colaboradores/views.py:191-194`) permite reconstruir a flag e comparar a retenção efetiva pelo juiz `motivos_retencao_celula` (`app/folha/export.py:1356-1391`). Código enviado ao agente principal. Minutos e integridade do TXT [nao verificado].
- **2079:** requer insumos do motor e reprodução da lavratura em sombra (`app/ponto/calculador/alimentacao.py:416-545`, `app/ponto/services/dia_pago.py:394-395`).
- **2410:** requer foto anterior e reprodução da relavratura em sombra (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `:115-151`).
- **2475:** a invalidação escreve diretamente, sem trilha temporal específica. O carimbo nulo sozinho não comprova que a invalidação ocorreu após entrega (`app/escala/signals.py:138-146`, `app/ponto/services/fechamento.py:2019-2025`, `app/ponto/models.py:461-466`).
- **2512:** requer reprodução da porta, com nova medição em sombra. O medidor chama espelho e PDF com motor (`app/folha/porta_export.py:540-547`, `app/ponto/services/espelho.py:1222-1240`). O carimbo não preserva identidade dos insumos (`app/folha/porta_export.py:784-822`).

## 19/12 02:39 · sessao 6215b3f24c12 · - · - · origem=Ronald (tmux)

- **2155:** mede exposição de turnos intermitentes fechados acima de 24 h pela `CargaDaJanela.turnos`. A faixa até 26 h está autorizada e os pares recusados pelo envelope não recebem carimbo próprio. `app/ponto/turnos.py:390`, `:1440`, `:190`, `:3354`.
- **2358:** mede parcialmente a absorção da saída em folga com DNA sem pausa, pelo carimbo efetivo `_intra_dur` do turno aberto. Impacto financeiro requer sombra. `app/ponto/turnos.py:1217`, `:1363`, `:3354`.
- **2405:** reutiliza a medida ESC-12 e mede AUS-03 pela transformação da folga cadastrada em ausência, chamando `_marcar_ausencias` sobre a lista mensal em memória. CMP-14 requer motor. `app/escala/utils.py:1274`, `app/folha/tests/_inventario_c3_mutantes.py:455`, `app/ponto/motor_calculo_v2.py:3756`.
- **2137, 2139, 2141 e 2536:** requerem resultado do motor para demonstrar o efeito causal. O juiz puro `he_noturna` exige HE por período, pontas efetivas e intervalos que o agregado diário persistido não fornece. `app/ponto/motor_calculo_v2.py:430`, `:1127`, `:1950`, `:3072`, `app/ponto/models.py:322`.

Código sugerido e assinaturas foram encaminhados ao agente principal. Nenhuma execução sobre dados de produção [nao verificado].

## 19/12 02:38 · sessao 63af9398f4eb · - · - · origem=Ronald (tmux)

As seis dívidas investigadas ficam fora da medição causal completa em produção.

| Linha | Onde medir |
|---|---|
| 2700 | Reprodução dos escritores na sombra. A apuração histórica de furo possui exceção autorizada. `app/ponto/services/dia_pago.py:631–719` |
| 1522 | Reprodução das portas autônomas na sombra. A trilha existente cobre atos específicos, sem comprovar toda a classe. `app/chamados/services/materializacao.py:1375–1397`, `app/docs/BACKLOG.md:1522` |
| 2195 | Reprodução das views na sombra. A visibilidade histórica da empresa não consta na trilha de edição. `app/colaboradores/queries.py:78–87`, `app/ponto/portas/celula.py:758–776` |
| 2782 | Trilha inexistente dos descartes offline. `app/static/pwa.js:166–175`, `app/templates/ponto/bater_ponto_v2.html:366–381` |
| 2692 | Reprodução do clique offline, cuja falha precede o enfileiramento. `app/templates/ponto/triagem/apto.html:242–282` |
| 2718 | Reprodução da sincronização. Os valores originalmente capturados e omitidos ficam indisponíveis ao servidor. `app/static/pwa.js:107–158`, `app/api/views.py:661–674` |

Para identificar entregas vigentes em lote, usar `anotar_vigencia(regs)` e `competencia_entregue(empresa_id, mes, ano, registro=True, exportacoes=grupo)`. `app/folha/models.py:203`, `app/folha/export.py:668`.

Atribuição monetária à causa permanece [nao verificado]. O confronto TXT–gravado responde pela divergência, exigindo investigação causal adicional. `app/folha/services/vigia_txt.py:120–152`.

## 19/12 02:38 · sessao 4cbf3d8ae4c5 · - · - · origem=Ronald (tmux)

- 2193 — medida causal de dias cuja célula editada declara trabalho, mas `fatos_do_periodo` devolve feriado e suprime trabalho, com vínculo válido. `app/ponto/precedencia.py:259,358-418`.
- 2254 e 2830 — incidência dos tipos ativos ausentes do mapa, confirmada por `faixa_de` e `fatos_do_periodo`. `app/ponto/precedencia.py:52-79,408`, `app/ponto/models.py:583-615`.
- 2844 — medida parcial das lâmpadas de batidas reais com hora sem instante com fuso. `app/ponto/marcos.py:20-29`, `app/ponto/services/cartorio.py:744-756`.
- 1706 — excluir. A trilha histórica tem lacunas e ambiguidade de identidade. `app/escala/services/vigencia_sem_trilha.py:1-30`.
- 2699 — excluir. O backfill conserva apenas a FK atual, sem testemunha da substituição anterior. `app/ponto/portas/celula.py:1856-1876`.

Minutos e efeito sobre TXT dessas classes dependem de sombra com motor, [nao verificado]. Código de integração e assinaturas encaminhados ao agente principal.

## 19/12 02:35 · sessao a2a3b835d11b · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 19 | proximo: rodar sonda de 6 dividas e completar impacto financeiro na sombra | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede |
|---:|---|---|---|
| 2693 | APP-MENSAGENS-MSG-0 | Parcial. Divergência entre os juízes das duas portas. | Gravação na sombra. `app/ponto/services/justificativa.py:16` |
| 2711 | BATIDA-DEDUP-RESIDUOS | Não | Reprodução concorrente da porta. Trilha das tentativas [nao verificado]. `app/ponto/registro_batida.py:171-230` |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | Não | Reprodução das portas e do aparelho. `app/api/views_core.py:669`, `app/static/pwa.js:158` |
| 2562 | E1-FILA-V2-3-A-6 | Não | Reprodução de troca de dono e relógio na sombra. `app/chamados/juizes.py:654,921` |
| 2725 | ABSOLVIDA-PELA-FOLGA | Parcial. Remanescente identificável pelo turno atual. | Histórico recomposto e dinheiro na sombra. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95,169` |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | Não | Reprodução concorrente das travas. `app/chamados/services/disputa_emissao.py:1030` |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | Não | Descarte registrado apenas pelo logger. Incidência histórica [nao verificado]. `app/chamados/services/disputa_emissao.py:453-457` |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | Parcial. Itens confirmados sujeitos à guarda atual sem pergunta viva no dia. | Materialização e dinheiro na sombra. `app/chamados/services/regularizacao_ext.py:118`, `app/chamados/juizes.py:974` |
| 2200 | P4-SYNC-FERIADO | Não | Reprodução concorrente da sincronização. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73` |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | Não | DP e reprodução da edição. `app/ponto/portas/celula.py:663` |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | Parcial. Estrato (b), exposição dos vínculos futuros com mudança efetiva do juiz. | Propagação e dinheiro na sombra. `app/colaboradores/services/feriado_do_posto.py:181-225` |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | Não | Reprodução da reabertura e do relógio. Trilha inequívoca da chave no ato [nao verificado]. `app/colaboradores/services/vinculo.py:1163-1190`, `app/escala/services/vigencia_sem_trilha.py:43` |
| 2184 | CDV-D3-SAVE-INTEGRAL | Não | Reprodução concorrente da gravação integral. `app/colaboradores/services/colaborador.py:152-160` |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | Não | DP e reprodução da porta existente. `app/colaboradores/services/vinculo.py:897-952` |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | Não | DP e reprodução da porta existente. `app/colaboradores/services/feriado_do_posto.py:271-374` |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | Não | Reprodução da conversa e do aceite. Intenção de aceitar em mensagem livre [nao verificado]. `app/chamados/services/acoes_chamado.py:84` |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | Não | Sombra, competências 09/10 e 11/12. A associação histórica entre aplicação e régua lavrada [nao verificado]. `app/core/regua_cct.py:297-425`, `app/ponto/services/fechamento.py:167-180` |
| 2708 | DATA-EVENTO-CRU | Parcial. Conversas com trilha de validação e chave civil divergente do juiz. | Consequência no recálculo na sombra. `app/chamados/services/validacao.py:819-821,872` |
| 1553 | O70 | Parcial. Células sem geradora com vínculo reconhecido pelo juiz. | Diferença financeira na sombra. `app/escala/alimentacao.py:240-298`, `app/ponto/services/fechamento.py:236-274` |

São medidas dos estratos de estoque descritos na tabela. Impacto financeiro, erro efetivo no TXT, FP/FN financeiros e execução da sonda em produção permanecem [nao verificado]. `app/docs/CORTES.md:724`.

```python
import io
import logging
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta
from copy import copy

UM_DIA = timedelta(days=1)
ANO = 2026


class Escopo:
    def __init__(self, mes, ano):
        # universo_da_competencia(mes, ano, empresa_id=None)
        # app/ponto/services/fechamento.py:505
        from ponto.services.fechamento import universo_da_competencia

        # janela_fechamento(mes, ano, empresa=None)
        # app/ponto/janelas.py:66
        from ponto.janelas import janela_fechamento

        self.colabs = {
            c.pk: c
            for c in universo_da_competencia(mes, ano)
            .select_related("empresa")
            .order_by("pk")
        }
        self.ids = list(self.colabs)
        self.janelas = {
            cid: janela_fechamento(mes, ano, c.empresa)
            for cid, c in self.colabs.items()
        }
        if self.janelas:
            self.ini = min(j[0] for j in self.janelas.values())
            self.fim = max(j[1] for j in self.janelas.values())

    def contem(self, cid, dia):
        if cid not in self.janelas or dia is None:
            return False
        ini, fim = self.janelas[cid]
        return ini <= dia <= fim

    def pares(self):
        for cid, (ini, fim) in self.janelas.items():
            for i in range((fim - ini).days + 1):
                yield cid, ini + timedelta(days=i)


def carga_escala(s):
    # celulas_do_periodo(colaborador_ids, data_ini, data_fim)
    # escalas_do_periodo_por_colab(colaborador_ids, data_ini,
    #                            data_fim, mais=())
    # app/escala/alimentacao.py:54,107
    from escala.alimentacao import (
        celulas_do_periodo,
        escalas_do_periodo_por_colab,
    )

    cels = celulas_do_periodo(s.ids, s.ini, s.fim)
    geradoras = {
        c.escala_geradora_id
        for c in cels.values()
        if c.escala_geradora_id is not None
    }
    escs = escalas_do_periodo_por_colab(
        s.ids, s.ini, s.fim, mais=geradoras
    )
    return cels, escs


def medir_2693(s, agora):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
    from chamados.catalogo.motor import VIVOS

    # dias_do_fato(chamados)
    # app/chamados/juizes.py:179
    from chamados.juizes import dias_do_fato

    # cobranca_da_justificativa(colaborador, dia, *,
    #                         entrada_selecionada=False,
    #                         exigir_celula=False)
    # app/ponto/services/justificativa.py:16
    from ponto.services.justificativa import cobranca_da_justificativa

    chamados = list(
        ChamadoColaborador.objects.filter(
            colaborador_id__in=s.ids,
            modulo_origem__in=COBRANCAS_DO_TURNO,
            status_local__in=VIVOS,
        ).select_related("celula")
    )

    dias = dias_do_fato(chamados)
    candidatos = {
        (ch.colaborador_id, dias[ch.pk])
        for ch in chamados
        if s.contem(ch.colaborador_id, dias[ch.pk])
    }

    atingidos = set()

    # A autoridade da escolha não oferece interface em lote.
    # Somente dias de cobrança identificados pelo juiz em lote.
    for cid, dia in candidatos:
        # Chamada real da API: app/api/views.py:1948
        api, erro_api = cobranca_da_justificativa(cid, dia)

        # Ramo web sem entrada selecionada:
        # app/ponto/views.py:1657-1664
        web, erro_web = cobranca_da_justificativa(
            cid, dia, exigir_celula=True
        )

        resultado_api = (
            api.pk if api else None,
            bool(erro_api),
        )
        resultado_web = (
            web.pk if web else None,
            bool(erro_web),
        )

        if resultado_api != resultado_web:
            atingidos.add((cid, dia))

    return atingidos, "divergencia_cobranca_sem_entrada"


def medir_2725(s, agora):
    from django.db.models import Prefetch
    from chamados.models import PerguntaDisputa, DecisaoPergunta

    # dia_sem_trabalho(cel), pergunta_respondida(p)
    # app/chamados/juizes.py:507,1783
    from chamados.juizes import (
        dia_sem_trabalho,
        pergunta_respondida,
    )

    # _fonte_viva(p, colab, turnos)
    # app/chamados/management/commands/
    # migrar_data_evento_dia_do_turno.py:95
    from chamados.management.commands.migrar_data_evento_dia_do_turno import (
        _fonte_viva,
        _Fora,
    )

    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    # .turnos(colab, *, ate=None)
    # .dia_das_batidas(colab, *, ate=None)
    # app/ponto/turnos.py:3295,3358,3380
    from ponto.turnos import CargaDaJanela

    # Identidade e via: app/chamados/models.py:3028-3038,3093
    # Carimbo da absolvição: app/chamados/reconciliador.py:753
    perguntas = list(
        PerguntaDisputa.objects.filter(
            colaborador_id__in=s.ids,
            motivo="orfao_14h",
            conversa=False,
            via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU,
            materializada_em__isnull=False,
            data_evento__range=(s.ini, s.fim + UM_DIA),
        )
        .select_related("disputa", "celula")
        .prefetch_related(
            Prefetch(
                "decisoes",
                queryset=DecisaoPergunta.objects.select_related(
                    "absorcao_ausencia"
                ).order_by("ato_em", "pk"),
            )
        )
    )

    candidatas = []
    sem_prova = 0

    for p in perguntas:
        cid = p.colaborador_id
        ini, fim = s.janelas[cid]

        if not ini <= p.data_evento <= fim + UM_DIA:
            continue

        # DecisaoPergunta.composta(p, *, agora=None)
        # app/chamados/models.py:5149
        if pergunta_respondida(DecisaoPergunta.composta(p)):
            continue

        if (
            p.disputa.colaborador_id != cid
            or p.celula_id is None
            or p.celula.colaborador_id != cid
            or p.celula.data != p.data_evento
        ):
            sem_prova += 1
            continue

        if p.celula.trabalha is False and dia_sem_trabalho(p.celula):
            candidatas.append(p)

    atingidos = set()

    if candidatas:
        ids = {p.colaborador_id for p in candidatas}
        carga = CargaDaJanela(
            [s.colabs[cid] for cid in ids],
            s.ini - 2 * UM_DIA,
            s.fim + UM_DIA,
        )

        turnos = {
            cid: carga.turnos(s.colabs[cid])
            for cid in ids
        }
        mapas = {
            cid: carga.dia_das_batidas(s.colabs[cid])
            for cid in ids
        }

        for p in candidatas:
            cid = p.colaborador_id

            # Reutiliza o identificador de fonte do migrador.
            # O migrador exclui esta classe da escrita na linha 169.
            # Aqui se pergunta apenas pelo turno reconhecível agora.
            try:
                fonte_turno = _fonte_viva(
                    p, s.colabs[cid], turnos[cid]
                )
            except _Fora:
                sem_prova += 1
                continue

            if fonte_turno is None:
                sem_prova += 1
                continue

            fonte, turno = fonte_turno

            if (
                p.batida_origem_id is not None
                and p.batida_origem_id != fonte.pk
            ):
                sem_prova += 1
                continue

            dia_real = mapas[cid].get(fonte.pk)

            if (
                dia_real is None
                or dia_real != turno.data_turno
                or dia_real + UM_DIA != p.data_evento
            ):
                sem_prova += 1
                continue

            # Competência do turno real, inclusive na borda do corte.
            if s.contem(cid, dia_real):
                atingidos.add((cid, dia_real))

    return atingidos, (
        f"turno_aberto_reconhecivel_agora,sem_prova={sem_prova}"
    )


def medir_2606(s, agora):
    from chamados.models import RegularizacaoItemBatida

    # colaborador_em_disputa(colaborador)
    # app/chamados/services/disputa_emissao.py:39
    from chamados.services.disputa_emissao import colaborador_em_disputa

    # pergunta_viva(p, hoje=None, *, carga=None, agora=None)
    # _dia_de_turno_da_pergunta(p)
    # app/chamados/juizes.py:974,351
    from chamados.juizes import (
        pergunta_viva,
        _dia_de_turno_da_pergunta,
    )

    # carga_da_tarefa(colaboradores, ini, fim, agora, *,
    #                 pela_guarda=False)
    # app/chamados/services/tarefa_do_dia.py:1259
    from chamados.services.tarefa_do_dia import carga_da_tarefa

    # carga_da_vida(tarefa, perguntas)
    # app/chamados/services/carga_pergunta_viva.py:67
    from chamados.services.carga_pergunta_viva import carga_da_vida

    # Modelos: app/chamados/models.py:5464,5521
    # Guarda e estoque confirmado:
    # app/chamados/services/regularizacao_ext.py:118,211
    itens = {
        (cid, dia)
        for cid, dia in RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=s.ids,
            regularizacao__status="confirmada",
            regularizacao__materializada_em__isnull=True,
            data__range=(s.ini, s.fim),
        ).values_list("regularizacao__colaborador_id", "data")
        if s.contem(cid, dia)
    }

    # Uma chamada da guarda real por colaborador candidato.
    bloqueados = {
        cid
        for cid in {cid for cid, _ in itens}
        if colaborador_em_disputa(s.colabs[cid]) is not None
    }
    candidatos = {
        par for par in itens if par[0] in bloqueados
    }

    if not candidatos:
        return set(), "guard_atual_itens_confirmados,ambiguos=0"

    tarefa = carga_da_tarefa(
        [s.colabs[cid] for cid in bloqueados],
        s.ini,
        s.fim,
        agora,
    )

    # Carga de todas as perguntas do fato da janela.
    # app/chamados/services/tarefa_do_dia.py:571-584
    perguntas = []
    ambiguos = set()

    for grupo in tarefa._perg.values():
        for p in grupo:
            chave = (
                p.colaborador_id,
                _dia_de_turno_da_pergunta(p),
            )
            if chave not in candidatos:
                continue

            if p.colaborador_id != p.disputa.colaborador_id:
                ambiguos.add(chave)
                continue

            perguntas.append(p)

    vivos = set()

    if perguntas:
        carga = carga_da_vida(tarefa, perguntas)
        for p in perguntas:
            if pergunta_viva(p, carga=carga, agora=agora):
                vivos.add(
                    (
                        p.colaborador_id,
                        _dia_de_turno_da_pergunta(p),
                    )
                )

    atingidos = candidatos - vivos - ambiguos

    return atingidos, (
        f"guard_atual_itens_confirmados,ambiguos={len(ambiguos)}"
    )


def medir_2239(s, agora):
    from django.utils import timezone

    # vinculo_do_dia(colaborador_id, data, escalas, celulas=None)
    # vinculo_cobre_a_data(ec, data)
    # folgas_do_periodo(escala_colaborador_ids, data_ini, data_fim)
    # app/escala/alimentacao.py:240,213,83
    from escala.alimentacao import (
        vinculo_do_dia,
        vinculo_cobre_a_data,
        folgas_do_periodo,
    )

    # segue_a_marca(tipo_escala, cargo)
    # chave_ao_nascer(posto, tipo_escala, cargo, herdada)
    # vinculos_que_seguem_a_marca(*, hoje, posto=None, vinculo_pk=None)
    # app/colaboradores/services/feriado_do_posto.py:181,193,209
    from colaboradores.services.feriado_do_posto import (
        segue_a_marca,
        chave_ao_nascer,
        vinculos_que_seguem_a_marca,
    )

    # carregar(data_ini, data_fim)
    # feriados_de(municipio, data_ini, data_fim=None, carregados=None)
    # lugar_do_vinculo(vinculo)
    # app/core/feriados.py:96,70,124
    from core.feriados import (
        carregar,
        feriados_de,
        lugar_do_vinculo,
    )

    hoje = timezone.localdate(agora)

    alcance = {
        ec.pk for ec in vinculos_que_seguem_a_marca(hoje=hoje)
    }

    cels, escs = carga_escala(s)
    folgas = folgas_do_periodo(
        [ec.pk for grupo in escs.values() for ec in grupo],
        s.ini,
        s.fim,
    )

    feriados = carregar(s.ini, s.fim)
    feriados_por_lugar = {}
    atingidos = set()

    for cid, dia in s.pares():
        ec = vinculo_do_dia(
            cid, dia, escs.get(cid, []), celulas=cels
        )

        if ec is None or not vinculo_cobre_a_data(ec, dia):
            continue

        # Estrato (b): vínculo futuro excluído do alcance atual.
        # app/docs/BACKLOG.md:2239
        if ec.data_inicio <= hoje or ec.pk in alcance:
            continue

        cargo = s.colabs[cid].cargo

        if (
            ec.posto_id is None
            or ec.posto.opera_em_feriado is None
            or not segue_a_marca(ec.tipo_escala, cargo)
        ):
            continue

        chave = chave_ao_nascer(
            ec.posto,
            ec.tipo_escala,
            cargo,
            ec.trabalha_em_feriado,
        )

        if chave == ec.trabalha_em_feriado:
            continue

        lugar = lugar_do_vinculo(ec)
        lugar_id = lugar.pk if lugar else None

        if lugar_id not in feriados_por_lugar:
            feriados_por_lugar[lugar_id] = feriados_de(
                lugar, s.ini, s.fim, carregados=feriados
            )

        fs = feriados_por_lugar[lugar_id]

        # Altera exclusivamente a chave na cópia em memória.
        novo = copy(ec)
        novo.trabalha_em_feriado = chave

        # eh_dia_trabalho_calculado(self, data, folgas=None, *,
        #                          feriados=None)
        # feriado_vira_folga(self, data, escala=None, *, feriados=None)
        # app/escala/models.py:1399,1529
        antes = (
            ec.eh_dia_trabalho_calculado(
                dia, folgas=folgas, feriados=fs
            ),
            ec.feriado_vira_folga(dia, feriados=fs),
        )
        depois = (
            novo.eh_dia_trabalho_calculado(
                dia, folgas=folgas, feriados=fs
            ),
            novo.feriado_vira_folga(dia, feriados=fs),
        )

        if antes != depois:
            atingidos.add((cid, dia))

    return atingidos, "exposicao_futura_muda_juiz_hoje"


def medir_2708(s, agora):
    from chamados.models import PerguntaDisputa
    from core.models import LogAuditoria

    # _dia_de_turno_da_pergunta(p)
    # app/chamados/juizes.py:351
    from chamados.juizes import _dia_de_turno_da_pergunta

    # Usa o dono lido pelo próprio consumidor da data crua.
    # app/chamados/services/validacao.py:819-821
    perguntas = list(
        PerguntaDisputa.objects.filter(
            disputa__colaborador_id__in=s.ids,
            data_evento__range=(s.ini, s.fim),
        )
        .select_related("disputa")
        .only(
            "id",
            "data_evento",
            "conversa",
            "disputa__colaborador_id",
        )
    )

    divergentes = [
        p
        for p in perguntas
        if s.contem(p.disputa.colaborador_id, p.data_evento)
        and _dia_de_turno_da_pergunta(p) != p.data_evento
    ]

    # Trilha do ramo de validação que alcança o recálculo.
    # app/chamados/services/validacao.py:819-821,872-878
    # Campos da auditoria: app/core/models.py:295-307
    validadas = set(
        LogAuditoria.objects.filter(
            acao="val_perg_disp",
            modelo="PerguntaDisputa",
            objeto_id__in=[p.pk for p in divergentes],
        ).values_list("objeto_id", flat=True)
    )

    atingidos = {
        (p.disputa.colaborador_id, p.data_evento)
        for p in divergentes
        if p.pk in validadas
    }

    return atingidos, "trilha_validacao_chave_civil_atual"


def medir_1553(s, agora):
    # vinculo_do_dia(colaborador_id, data, escalas, celulas=None)
    # app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    cels, escs = carga_escala(s)
    atingidos = set()

    for (cid, dia), cel in cels.items():
        if not s.contem(cid, dia):
            continue

        vinculo = vinculo_do_dia(
            cid, dia, escs.get(cid, []), celulas=cels
        )

        # O próprio juiz distingue a falta do carimbo
        # dos dias para os quais não há vínculo.
        # app/escala/alimentacao.py:280-298
     

[truncado em 20000 de 22825 caracteres]

## 19/12 02:35 · sessao c7a5f34aef08 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, controles, mutantes e suite | onde: app/chamados/reconciliador.py:1102

## Cura entregue

- `app/chamados/reconciliador.py:1102-1134` — o mesmo `transaction.atomic()` abrange a trava do colaborador, a consulta preexistente e `abrir`. O veto retorna dentro do atomic. A costura permanece após seu término (`:1166`).
- `app/chamados/reconciliador.py:993` e `app/ponto/management/commands/processar_alertas_turno.py:412-413` — comentários corrigidos.
- `app/chamados/tests/test_emissao_reemite_c2.py:249-441` — acrescentados R1, R2 e R3, preservadas as asserções anteriores.
- `app/chamados/tests/test_e4b_c4v11_memoria.py:86,115` — acrescentados exclusivamente os dois dublês necessários.

## Ordem das travas

**(a) Censo dos chamadores.**

- Emissão de perguntas: `_trava_da_emissao` adquire primeiro o Colaborador. A própria porta de nascimento da pergunta também respeita essa ordem. `app/chamados/services/disputa_emissao.py:704-720,769,498`, `app/chamados/models.py:3501`.
- Batida: o reconciliador chega ao C2 pelo reate. A retratação anterior adquire o Colaborador antes das demais entidades. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-746,1781-1782,1905,2000`.
- Encerramento do filho: o callback roda em `on_commit`. `app/chamados/signals.py:397-403`.
- A aquisição da trava do Colaborador já integrava `abrir`, antes do dedup. A antecipação preserva essa ordem. `app/chamados/models.py:998-1005,3230-3247`.

**(b) Leituras entre a trava e `abrir`.**

C8, a consulta complementar, `motivos_atendidos` e `dia_do_fato(fortes=True)` usam leituras simples. `app/chamados/reconciliador.py:1110-1121`, `app/chamados/juizes.py:90-133,2481-2492,2505-2521`.

Ressalva do caminho preexistente: `_ctx_c2` pode solicitar uma lavra quando faltam lâmpadas na ata. O cartório possui tratamento da ordem Empresa → Colaborador, inclusive adiamento da lavra quando necessário. `app/chamados/reconciliador.py:884-895`, `app/ponto/services/cartorio.py:1055-1091,2421-2445,2495-2499`. Execução concorrente desse caminho específico [nao verificado].

## RED e controles

| Caso | Resultado esperado | Fonte |
|---|---|---|
| R1 — alertador primeiro, mesmo dia | Base falha pela duplicação. Cura devolve `False`, conserva uma cobrança e a pergunta órfã. | `app/chamados/tests/test_emissao_reemite_c2.py:402-428` |
| R2 — alertador primeiro, outro dia | C2 emite e costura sua cobrança. | `app/chamados/tests/test_emissao_reemite_c2.py:430-434` |
| R3 — C2 primeiro | Alertador termina pela regra vigente de dedup por módulo. | `app/chamados/tests/test_emissao_reemite_c2.py:436-441` |

O intercalamento usa duas conexões, prazo, eventos e comprovação do bloqueador por `pg_blocking_pids` e `pg_stat_activity`, conferindo a instrução `FOR NO KEY UPDATE`. O nascimento concorrente executa `ChamadoColaborador.abrir` real. A fixture congela o relógio e neutraliza o rejulgamento incidental do cartório. `app/chamados/tests/test_emissao_reemite_c2.py:261-264,298-384`.

Resultados ORM, RED na base e mutantes [nao verificado].

## Selos de memória

A busca por `reemitir_chamado_do_dia` encontrou o extrator executável em `app/chamados/tests/test_e4b_c4v11_memoria.py:112`. Os demais leitores estruturais encontrados, incluindo `app/chamados/tests/test_o261_veto_na_porta.py:52` e `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:327`, analisam a fonte e dispensam os dublês.

Executei o selo de memória ajustado, com **2 testes OK**. Conferi também a sintaxe dos quatro arquivos alterados. A certificação ORM fica com o Code. [nao verificado]

## Mutantes

### M1 — Remove a trava anterior à consulta

RED esperado em R1 pela existência de duas cobranças (`app/chamados/tests/test_emissao_reemite_c2.py:419-421`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1100,7 +1100,6 @@
     if _so_no_alcance_novo and not _viva_em_competencia_aberta(p, colab, dia):
         return False
     with transaction.atomic():
-        PerguntaDisputa.trava_do_colaborador(colab)
         if not _costura_no_vivo:
             from itertools import chain
 
```

### M2 — Adquire a trava depois da consulta

RED esperado em R1 pela decisão tomada antes da confirmação concorrente (`app/chamados/tests/test_emissao_reemite_c2.py:419-421`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1100,7 +1100,6 @@
     if _so_no_alcance_novo and not _viva_em_competencia_aberta(p, colab, dia):
         return False
     with transaction.atomic():
-        PerguntaDisputa.trava_do_colaborador(colab)
         if not _costura_no_vivo:
             from itertools import chain
 
@@ -1119,6 +1118,7 @@
                    and dia_do_fato(ch, fortes=True) == _d_hz
                    for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
                 return False
+        PerguntaDisputa.trava_do_colaborador(colab)
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M3 — Solta a trava antes da consulta e de `abrir`

Neste intercalamento, a consulta pode encontrar a cobrança confirmada. R1 possui uma asserção adicional que exige a trava efetivamente registrada durante a consulta real, prendendo essa soltura prematura. `app/chamados/tests/test_emissao_reemite_c2.py:407-428`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1101,37 +1101,37 @@
         return False
     with transaction.atomic():
         PerguntaDisputa.trava_do_colaborador(colab)
-        if not _costura_no_vivo:
-            from itertools import chain
-
-            from chamados.catalogo.modulos import MOTIVOS
-            from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
-
-            _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
-            # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
-            # a do acervo sem FK e com a chave de dia declarada no catalogo.
-            _outros = ChamadoColaborador.objects.filter(
-                colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
-            ).select_related('celula')
-            if _vivo is not None:
-                _outros = _outros.exclude(pk=_vivo.pk)
-            if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
-                   and dia_do_fato(ch, fortes=True) == _d_hz
-                   for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
-                return False
-        ch_novo, _cr = ChamadoColaborador.abrir(
-            colaborador=colab, **_chave_c2,
-            defaults={
-                'assunto': 'Batida nao realizada -- %s' % colab.nome,
-                'titulo': 'Batida nao realizada -- %s' % colab.nome,
-                'descricao': ('Re-emissao (c2): pergunta viva com turno aberto no '
-                              'nucleo; chamado do dia nunca emitido.'),
-                'area': 'supervisao', 'categoria': 'Ausencia',
-                'subcategoria': 'Batida nao realizada',
-                'urgencia': 'normal',
-                'contexto_json': _ctx_c2(colab, dia, data_ctx),
-            },
-        )
+    if not _costura_no_vivo:
+        from itertools import chain
+
+        from chamados.catalogo.modulos import MOTIVOS
+        from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
+
+        _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
+        # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
+        # a do acervo sem FK e com a chave de dia declarada no catalogo.
+        _outros = ChamadoColaborador.objects.filter(
+            colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
+        ).select_related('celula')
+        if _vivo is not None:
+            _outros = _outros.exclude(pk=_vivo.pk)
+        if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
+               and dia_do_fato(ch, fortes=True) == _d_hz
+               for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
+            return False
+    ch_novo, _cr = ChamadoColaborador.abrir(
+        colaborador=colab, **_chave_c2,
+        defaults={
+            'assunto': 'Batida nao realizada -- %s' % colab.nome,
+            'titulo': 'Batida nao realizada -- %s' % colab.nome,
+            'descricao': ('Re-emissao (c2): pergunta viva com turno aberto no '
+                          'nucleo; chamado do dia nunca emitido.'),
+            'area': 'supervisao', 'categoria': 'Ausencia',
+            'subcategoria': 'Batida nao realizada',
+            'urgencia': 'normal',
+            'contexto_json': _ctx_c2(colab, dia, data_ctx),
+        },
+    )
     # BUG-C2-REUSA-CADAVER (06/09, achado no proprio apply do ITEM 6c). O
     # dedup de `abrir` casa por `data_turno` e NAO filtra estado: no acervo ele
     # devolveu o ch#10184, que existia desde 03/08 e fora RETRATADO em 26/08
```

Os três mutantes foram gerados sobre a fonte final e conferidos sintaticamente em memória. Seus resultados RED dependem da certificação do Code [nao verificado].

## 19/12 02:34 · sessao 70d467338ad5 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 6 | proximo: rodar a sonda de leitura e encaminhar as demais dividas conforme tabela | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---:|---|---|---|
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | Não | Reprodução de porta com virada do relógio e falha técnica. `app/colaboradores/services/vinculo.py:702-781` |
| 2832 | LASTRO-FILA-PREVERIF-C11 | Parcial | Faixa sem declaração pelo juiz real. Exceções engolidas exigem reprodução. `app/ponto/precedencia.py:76,259`, `app/escala/services/semana_do_posto.py:168-179` |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | Não | Reprodução da porta. A auditoria da marca não guarda o carimbo anterior. `app/colaboradores/services/vinculo.py:924-934` |
| 2840 | RELOGIO-NA-BORDA | Não | Reprodução de porta com relógio controlado. `app/escala/signals.py:67,119` |
| 1369 | PAR-NAO-ADJACENTE | Parcial | Divergência dos papéis frente ao par do juiz. Dinheiro na sombra. `app/escala/utils.py:450-485` |
| 2311 | ABONO-LE-O-CATALOGO | Sim, abono atual | Minutos positivos diante do efeito vigente SUPRIME. Erro histórico do TXT [nao verificado]. `app/ponto/services/dia_pago.py:399-438` |
| 1402 | BUG-8792 | Sim, divergência atual | Confronto entre datas do export e falta lavrada. `app/folha/export.py:169`, `app/ponto/services/dia_pago.py:879` |
| 1593 | SITUACAO-E-LAMPADA | Não | Reprodução de leitor residual. O filtro cru identificado pertence à trava de aprovação sem âncora. `app/folha/export.py:930`, `app/relatorios/services.py:124-130` |
| 1787 | O304 | Não | Sombra com motor. Depende dos períodos efetivamente alimentados à pontualidade. `app/ponto/calculador/alimentacao.py:241-318` |
| 2744 | REVERTER-IDA-TRILHA-FRACA | Não | Reprodução de porta e ausência de hash por ato. `app/ponto/management/commands/aplicar_col900.py:207-254` |
| 2845 | TIPO-DNA-9-CHAVES | Não | Reprodução de leitor tipado. Alteração causal do julgamento temporal [nao verificado]. `app/ponto/marcos.py:117-139` |
| 1550 | O68 | Não | Sombra com instrumento existente do plano B. `app/ponto/management/commands/plano_b_no_dinheiro.py:62-115` |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | Não | Sombra com seleção real do motor. `app/core/regua_cct.py:428-482` |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | Não | Identidade histórica conjunta das duas batidas [nao verificado]. Reprodução em sombra. `app/ponto/services/par_relampago_na_lista.py:258-279` |
| 2350 | E1C-LIMITE-COMERCIAL | Não | Sombra com motor Comercial. `app/ponto/motor_calculo_v2.py:3676-3699` |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | Parcial | Recusas revogadas expostas ao predicado adicional. Dinheiro e falha do retrato na sombra. `app/ponto/models.py:1315-1319`, `app/ponto/motor_calculo_v2.py:1585-1590` |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | Parcial | Exposição atual à troca indevida de geradora. Dano consumado exige reprodução de porta. `app/escala/alimentacao.py:240-298`, `app/ponto/portas/celula.py:336-357` |
| 2788 | O10-B-FILA | Não | Reprodução de concorrência, reversão e carta multidiária. `app/ponto/portas/celula.py:710-728,1393-1397` |
| 2837 | O10-C | Não | Lista do admin. Identificação estruturada do par legado [nao verificado]. `app/docs/PROMPTS.md:1907`, `app/ponto/tests/test_o10b_editar_dia_troca.py:351-355` |

**Limite da medida:** os confrontos disponíveis calculam FP e FN durante a execução. Para as exposições parciais sem veredito independente, esses contadores permanecem `nao_medido`. O hash do TXT mede divergência frente ao gravado atual (app/folha/export.py:743-788). A atribuição histórica à dívida, os resultados e a duração em produção estão [nao verificado].

```python
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from decimal import Decimal
from functools import lru_cache
from types import SimpleNamespace
import logging

from django.db import transaction
from django.utils import timezone


NAO_MEDIDO = "nao_medido"

# Competências históricas citadas na peneira e anterior correspondente.
COMPS_BASE = (10, 11, 12)
COMPS_PASSIVO = (9, 10, 11, 12)
COMPS_HISTORICO = (8, 9, 10, 11, 12)


class SaidaNula:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


# Evita emitir mensagens internas que contenham dados pessoais.
NULO = SaidaNula()
logging.disable(logging.CRITICAL)


def decimal(valor):
    return Decimal(str(valor))


def contextos_da_competencia(mes, ano):
    from colaboradores.models import Empresa, Colaborador
    from folha.models import ExportacaoDominio, anotar_vigencia
    from folha.export import competencia_entregue, partes_da_linha
    from ponto.services.fechamento import universo_da_competencia
    from ponto.janelas import janela_fechamento

    # app/folha/models.py:203 — anotar_vigencia(regs)
    exportacoes = anotar_vigencia(list(
        ExportacaoDominio.objects.filter(mes=mes, ano=ano)
    ))

    por_empresa = defaultdict(list)
    for registro in exportacoes:
        por_empresa[registro.empresa_id].append(registro)

    contextos = []

    for emp in Empresa.objects.all().order_by("pk"):
        # app/ponto/janelas.py:66 — janela_fechamento(mes, ano, empresa=None)
        ini, fim = janela_fechamento(mes, ano, emp)

        # app/ponto/services/fechamento.py:505
        # universo_da_competencia(mes, ano, empresa_id=None)
        colabs = {
            c.pk: c
            for c in universo_da_competencia(
                mes, ano, empresa_id=emp.pk
            ).select_related("empresa").order_by("pk")
        }

        registros = por_empresa[emp.pk]

        # app/folha/export.py:668
        # competencia_entregue(empresa_id, mes, ano,
        #                      registro=False, *, exportacoes=None)
        vigente = competencia_entregue(
            emp.pk, mes, ano,
            registro=True, exportacoes=registros
        )

        cobertura = Counter()

        if vigente is not None:
            matriculas = set()

            # app/folha/export.py:224 — partes_da_linha(linha)
            for linha in (vigente.conteudo or "").splitlines():
                parte = partes_da_linha(linha)

                if parte is None:
                    cobertura["linhas_txt_invalidas"] += 1
                elif parte["reg"] == "10":
                    matriculas.add(parte["matricula"])

            if not vigente.conteudo and vigente.total_linhas:
                cobertura["txt_sem_conteudo"] += 1

            # Mesma representação de matrícula da montagem do TXT.
            # app/folha/export.py:841,1120-1125
            mapa = defaultdict(set)

            for cid, codigo in Colaborador.objects.filter(
                empresa_id=emp.pk
            ).values_list("pk", "codigo_dominio"):
                codigo = (codigo or "").strip()
                if codigo:
                    mapa[codigo.zfill(10)].add(cid)

            participantes = set()

            for matricula in matriculas:
                encontrados = mapa[matricula]

                if len(encontrados) == 1:
                    participantes.update(encontrados)
                elif encontrados:
                    cobertura["txt_ambiguos"] += 1
                else:
                    cobertura["txt_nao_mapeados"] += 1

            for c in Colaborador.objects.filter(
                pk__in=participantes - set(colabs)
            ).select_related("empresa"):
                colabs[c.pk] = c

            cobertura["participantes_txt"] = len(participantes)

        contextos.append(SimpleNamespace(
            emp=emp,
            mes=mes,
            ano=ano,
            ini=ini,
            fim=fim,
            colabs=list(colabs.values()),
            ids=set(colabs),
            vigente=vigente,
            tem_historico_txt=bool(registros),
            cobertura=cobertura,
            carga=None,
            estado_txt=None,
        ))

    return contextos


def carga_da_janela(ctx):
    from ponto.turnos import CargaDaJanela

    # app/ponto/turnos.py:3304
    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    if ctx.carga is None:
        ctx.carga = CargaDaJanela(ctx.colabs, ctx.ini, ctx.fim)

    return ctx.carga


def conferir_txt(ctx):
    from folha.export import montar_linhas_export, txt_vigente_x_gravado

    if ctx.vigente is None:
        return "sem_txt_vigente"

    if ctx.estado_txt is None:
        try:
            with transaction.atomic():
                # app/folha/export.py:802
                # montar_linhas_export(empresa, mes, ano,
                #                      itens=None, fechamentos=None)
                linhas, _ = montar_linhas_export(
                    ctx.emp, ctx.mes, ctx.ano
                )

                # app/folha/export.py:743
                # txt_vigente_x_gravado(empresa, mes, ano, linhas=None)
                resposta = txt_vigente_x_gravado(
                    ctx.emp, ctx.mes, ctx.ano, linhas=linhas
                )

                ctx.estado_txt = (
                    "hash_divergente" if resposta["divergente"]
                    else "hash_igual"
                )

        except Exception:
            ctx.estado_txt = "txt_consulta_erro"

    return ctx.estado_txt


def medir_2832(ctx):
    from ponto.models import TipoAusencia
    from ponto.precedencia import (
        _FAIXA_DE_TIPO, faixa_de, fatos_do_periodo,
    )

    # Causa declarada em app/docs/BACKLOG.md:2254,2832.
    # app/ponto/precedencia.py:52,76 — mapa e faixa_de(tipo)
    sem_faixa = set(
        TipoAusencia.objects.filter(ativo=True)
        .values_list("codigo", flat=True)
    ) - set(_FAIXA_DE_TIPO)

    afetados = set()
    obs = Counter(tipos_sem_faixa=len(sem_faixa))

    if not sem_faixa:
        return afetados, None, obs

    carga = carga_da_janela(ctx)

    for c in ctx.colabs:
        # app/ponto/precedencia.py:259
        # fatos_do_periodo(colab, data_ini, data_fim, *,
        #   feriados=None, vinculos=None, folgas_foto=None,
        #   celulas_geradoras=None)
        fatos = fatos_do_periodo(
            c, ctx.ini, ctx.fim,
            vinculos=carga.vinculos_de(c.pk),
            celulas_geradoras=carga.celulas_de(
                c.pk, ctx.ini, ctx.fim
            ),
        )

        # Estrutura da resposta: app/ponto/precedencia.py:397-413.
        for dia, fato in fatos.items():
            tipo = fato["tipo_do_dia"]

            if tipo not in sem_faixa:
                continue

            if fato["faixa"] == faixa_de(tipo):
                afetados.add((c.pk, dia))
            else:
                obs["divergencia_faixa"] += 1

    return afetados, None, obs


def medir_1369(ctx):
    from escala.utils import _papeis_do_turno
    from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso

    carga = carga_da_janela(ctx)
    afetados = set()
    obs = Counter(fp=0, fn=0)

    for cid in ctx.ids:
        # app/ponto/turnos.py:3358 — CargaDaJanela.turnos(cid)
        for turno in carga.turnos(cid):
            if not ctx.ini <= turno.data_turno <= ctx.fim:
                continue

            locais = sorted(
                (timezone.localtime(b.timestamp), b.tipo)
                for b in turno.batidas
            )
            pos = {instante: i for i, (instante, _) in enumerate(locais)}

            # Juízes dos pares: app/ponto/turnos.py:485,532.
            pares = set(intervalos_do_turno(turno))
            pares.update(pausas_abaixo_do_piso(turno))

            internos = {
                (s, e) for s, e in pares
                if s in pos and e in pos
                and 0 < pos[s] < pos[e] < len(locais) - 1
            }

            if not internos:
                continue

            # O corte preserva o tratamento de pares conflitantes.
            # app/docs/PROMPTS.md:2003
            conflitantes = {
                (s, e) for s, e in internos
                if any(
                    s < outro_s < e < outro_e
                    or outro_s < s < outro_e < e
                    for outro_s, outro_e in internos
                )
            }
            obs["pares_conflitantes"] += len(conflitantes)
            internos -= conflitantes

            # app/escala/utils.py:450 — _papeis_do_turno
            # Chama o consumidor real dos pares.
            papeis = _papeis_do_turno(
                turno, locais, [False] * len(locais)
            )

            if papeis is None:
                obs["turnos_sem_papeis"] += 1
                continue

            publicados = defaultdict(dict) [nao verificado]

            for indice, papel in papeis:
                if isinstance(papel, tuple) and papel[0] == "par":
                    publicados[papel[1]][papel[2]] = locais[indice][0] [nao verificado]

            pares_publicados = {
                (p["S"], p["E"]) for p in publicados.values() [nao verificado]
                if "S" in p and "E" in p
            }

            # Atributo causal independente: distância entre as pontas.
            filtro = {
                (s, e) for s, e in internos
                if pos[e] - pos[s] > 1
            }

            omitidos = internos - pares_publicados

            obs["fp"] += len(filtro - omitidos)
            obs["fn"] += len(omitidos - filtro)
            obs["pares_omitidos"] += len(filtro & omitidos)

            if filtro & omitidos:
                afetados.add((cid, turno.data_turno))

    return afetados, None, obs


def medir_2311(ctx):
    from escala.services.leitor_celula import grade_da_celula
    from ponto.services.dia_pago import por_dia_da_grade
    from ponto.catalogo.ausencias import SUPRIME, efeito_vigente

    carga = carga_da_janela(ctx)
    afetados = set()
    minutos = Decimal(0)
    obs = Counter(fp=0, fn=0)

    # app/ponto/catalogo/ausencias.py:293 — efeito_vigente(tipo)
    efeito = lru_cache(maxsize=None)(efeito_vigente)

    for c in ctx.colabs:
        # app/ponto/turnos.py:3331,3339,3400 — cargas por colaborador.
        celulas = {
            dia: cel
            for (_, dia), cel in carga.celulas_de(
                c.pk, ctx.ini, ctx.fim
            ).items()
        }

        cobertura = carga.cobertura(c, "folha")

        suprimidos = {
            dia for dia, ausencia in cobertura.items()
            if efeito(ausencia.tipo) == SUPRIME
        }

        # app/escala/services/leitor_celula.py:487
        # grade_da_celula(colab, ini, fim, *,
        #                 celulas=None, escalas=None)
        grade = grade_da_celula(
            c, ctx.ini, ctx.fim,
            celulas=celulas,
            escalas=carga.vinculos_de(c.pk),
        )

        # app/ponto/services/dia_pago.py:399
        # por_dia_da_grade(grade) -> abono, previsto, realizado
        abono, _, _ = por_dia_da_grade(grade)

        candidatos = {
            dia["data"] for dia in grade["dias"]
            if dia["tipo_dia"] == "ausencia"
            and dia["data"] in suprimidos
        }

        positivos = {
            dia for dia, valor in abono.items()
            if dia in suprimidos and valor > 0
        }

        obs["fp"] += len(candidatos - positivos)
        obs["fn"] += len(positivos - candidatos)

        for dia in positivos:
            afetados.add((c.pk, dia))
            minutos += decimal(abono[dia])

            # Detecta possível alteração posterior à ata.
            # app/ponto/models.py:829, app/escala/models.py:1903
            cel = celulas.get(dia)

            if cel is None or cel.julgada_em is None:
                obs["sem_data_ata"] += 1
            elif cobertura[dia].atualizado_em > cel.julgada_em:
                obs["cobertura_posterior_ata"] += 1

    return afetados, minutos, obs


def medir_1402(ctx):
    from folha.export import (
        datas_falta_janela, minutos_de_falta_por_dia,
    )
    from ponto.services.dia_pago import linhas_do_periodo

    afetados = set()
    minutos = Decimal(0)
    obs = Counter(fp=0, fn=0)

    for c in ctx.colabs:
        # app/folha/export.py:169
        # datas_falta_janela(colaborador, ini, fim)
        vivo = set(datas_falta_janela(c, ctx.ini, ctx.fim))

        # app/ponto/services/dia_pago.py:879
        # linhas_do_periodo(colab, ini, fim, *, versao='motor')
        # Leitura da versão persistida de DiaPago.
        lavra = linhas_do_periodo(c, ctx.ini, ctx.fim)

        # A falta decidida possui o marcador inclusive quando vale zero.
        # app/ponto/services/dia_pago.py:305-308,373-379
        faltas_lavradas = {
            dia for dia, linha in lavra.items()
            if "falta_min" in (linha.detalhe or {})
        }

        # app/folha/export.py:125
        # minutos_de_falta_por_dia(colaborador, ini, fim)
        rateio = minutos_de_falta_por_dia(c, ctx.ini, ctx.fim)

        comparaveis = set(lavra)
        obs["dias_com_lavra"] += len(comparaveis)
        obs["faltas_sem_lavra"] += len(vivo - comparaveis)

        if not lavra:
            obs["colabs_sem_lavra"] += 1

        filtro = (set(rateio) ^ faltas_lavradas) & comparaveis
        divergencia = (vivo ^ faltas_lavradas) & comparaveis

        obs["fp"] += len(filtro - divergencia)
        obs["fn"] += len(divergencia - filtro)

        for dia in divergencia:
            afetados.add((c.pk, dia))

            if dia in vivo and dia not in rateio:
                obs["minutos_indeterminados"] += 1
                continue

            gravado = (lavra[dia].detalhe or {}).get("falta_min", 0)
            minutos += abs(
                decimal(rateio.get(dia, 0)) - decimal(gravado)
            )

            # Furo apurado tem campo próprio.
            # app/ponto/models.py:362-377
            if lavra[dia].furo_apurado:
                obs["com_furo_apurado"] += 1

    if obs["faltas_sem_lavra"] or obs["minutos_indeterminados"]:
        minutos = None

    return afetados, minutos, obs


def medir_2702(ctx):
    from ponto.models import DecisaoHE

    qs = DecisaoHE.objects.filter(
        colaborador_id__in=ctx.ids,
        data__range=(ctx.ini, ctx.fim),
    )

    # app/ponto/models.py:1315 — DecisaoHEQuerySet.vigentes()
    vigentes = set(qs.vigentes().values_list("pk", flat=True))

    # Atributos da causa do predicado adicional registrado em
    # app/ponto/motor_calculo_v2.py:1585-1590.
    recusas = list(qs.filter(
        origem=DecisaoHE.ORIGEM_SISTEMA,
        estado=DecisaoHE.NAO,
    ).values_list("pk", "colaborador_id", "data", "revogada_em"))

    filtro = {
        (cid, dia) for pk, cid, dia, revogada in recusas
        if revogada is not None
    }

    fora_do_juiz = {
        (cid, dia) for pk, cid, dia, revogada in recusas
        if pk not in vigentes
    }

    obs = Counter(
        fp=len(filtro - fora_do_juiz),
        fn=len(fora_do_juiz - filtro),
    )

    return filtro & fora_do_juiz, None, obs


def medir_2235(ctx):
    from escala.alimentacao import (
        celulas_do_periodo, escalas_do_periodo_por_colab,
        vinculo_do_dia, vinculo_cobre_a_data,
    )
    from folha.export import competencia_fechada_para_celula

    # app/escala/alimentacao.py:54,107 — cargas em lote.
    celulas = celulas_do_periodo(
        list(ctx.ids), ctx.ini, ctx.fim
    )

    vinculos = escalas_do_periodo_por_colab(
        list(ctx.ids), ctx.ini, ctx.fim,
        mais={
            cel.escala_geradora_id for cel in celulas.values()
            if cel.escala_geradora_id is not None
        },
    )

    candidatos = set()

    for (cid, dia), cel in celulas.items():
        if cel.origem != "gerada":
            continue

        ecs = vinculos.get(cid, [])

        # app/escala/alimentacao.py:240
        # vinculo_do_dia(cid, dia, escalas, celulas)
        dona = vinculo_do_dia(cid, dia, ecs, celulas)

        if dona is None or dona.pk != cel.escala_geradora_id:
            continue

        # app/escala/alimentacao.py:213 — vinculo_cobre_a_data(ec, dia)
        if not vinculo_cobre_a

[truncado em 20000 de 24760 caracteres]

## 19/12 02:33 · sessao 30e53a0ddc63 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado 1 | proximo: curar e medir a mesma SELOS-LENTOS-CENSO-300 | onde: bin/tests/test_censo_antes_da_vaga.sh:806

O principal multiplicador de custo é `casos_rc`: dos 168 mutantes, 111 executam essa família inteira, que contém 252 chamadas Python no percurso nominal. O barateamento do Git já consta da cópia. `bin/tests/test_censo_antes_da_vaga.sh:806–1469`, `:2253–2560`, `bin/disjuntor.py:1498–1523`.

## 1. Censo do custo do selo

O executor interno distribui 184 unidades entre quatro lotes. Cada unidade é tomada por um lote, que publica seu resultado individual. `bin/tests/test_censo_antes_da_vaga.sh:33–34`, `:140–158`, `:209–218`.

### Processos por unidade

Contagem textual do percurso nominal, expandindo os laços. A coluna Bash conta invocações explícitas, além das quais existem subshells de substituições de comandos e pipelines.

| Família | Origem | Controle | Mutantes | Python via `_dj` | Python avulso | Bash explícito | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| `casos_rc` | 1 | 1 | 111 | 252 | 0 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:806–1469` |
| `casos_pretool` | 1 | 1 | 21 | 84 | 0 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1545–1729` |
| `casos_topo` | 1 | 1 | 7 | 21 | 20 | 2 | `bin/tests/test_censo_antes_da_vaga.sh:1734–1750`, `:1779–1856`, `bin/handoff_sessao.sh:48`, `:284`, `:295`, `:319` |
| `casos_papel` | 1 | 1 | 1 | 0 | 5 | 4 | `bin/tests/test_censo_antes_da_vaga.sh:1755–1776` |
| `casos_import` | 1 | 1 | 3 | 9 | 1 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1860–1890` |
| `casos_linha` | 1 | 1 | 6 | 3 | 2 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1894–1964` |
| `casos_pertenca` | 1 | 1 | 10 | 21 | 2 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1979–2097` |
| `casos_caminho` | 1 | 1 | 9 | 0 | 1 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:2100–2194` |

A distribuição dos mutantes vem das 168 invocações de `_mutante` em `bin/tests/test_censo_antes_da_vaga.sh:2253–2560`.

Em particular:

- **Origem:** `_dj` lança `python3` real. `bin/tests/test_censo_antes_da_vaga.sh:517–528`, `:2211–2221`.
- **Controle:** `_dj` utiliza o forno residente, que cria um processo Python filho por julgamento. `bin/tests/test_censo_antes_da_vaga.sh:219–232`, `:475`, `:2221–2234`.
- **Mutante:** restaura a cópia, modifica e compila o alvo, executa a família inteira e exige marca de FALHA. `bin/tests/test_censo_antes_da_vaga.sh:330–341`, `:2238–2251`.

A multiplicação nominal das famílias dá **30.918 chamadas `_dj`**, das quais `casos_rc` responde por 28.476, aproximadamente 92%. A contagem efetivamente realizada pelos mutantes varia com os retornos condicionais das asserções, particularmente em `:1032–1035`. `bin/tests/test_censo_antes_da_vaga.sh:806–1469`, `:2213–2560`.

### Git

| Construção | Processos Git | `git init` | `git commit-tree` | [nao verificado]
|---|---:|---:|---:|
| Repositório-base de cada lote | 13 | 1 | 3 |
| Primeiro `casos_rc` de um lote, adicional à base | 115 | 8 | 26 |
| Cada `casos_rc` seguinte, com a guarda preenchida | 1 | 1 | 0 |

Fontes: `bin/tests/test_censo_antes_da_vaga.sh:580–642`, `:1144`, `:1255`, `:1274–1281`, `:1324–1329`, `:1349–1355`.

Existe uma construção por variante de repositório e por lote. As seguintes reaproveitam o `.git` mediante renomeação e conferência. O `git init` do caso que coloca o repositório acima da raiz é repetido. `bin/tests/test_censo_antes_da_vaga.sh:609–637`.

Para as 113 unidades `casos_rc`, sendo `L` o número de lotes que recebem essa família, a contagem nominal de preparação resulta em:

- Git de preparação = `52 + 114 × L + 113`.
- `git init` = `117 + 7 × L`.
- `git commit-tree` = `12 + 26 × L`. [nao verificado]
- `git commit` convencional = zero. [nao verificado]

`bin/tests/test_censo_antes_da_vaga.sh:580–642`, `:1324–1328`. A distribuição concreta de `L` nas voltas informadas é [nao verificado].

Há ainda os Git executados pelo código julgado. Cada busca de pouso faz `rev-parse`, `log` dos candidatos, um `log` por candidato examinado e `show` quando encontra o pouso. São quatro Git no caminho comum com um candidato válido. Sem candidato exigível ou com brief recusado, essa consulta pode nem ocorrer. `bin/disjuntor.py:3480–3490`, `:3795–3808`, `:3902–3913`.

Nos casos de topo, cada handoff acrescenta normalmente seis Git, quatro Python e um Bash. São dois handoffs por unidade. `bin/handoff_sessao.sh:36–48`, `:233–241`, `:284`, `:295`, `:319`, `bin/tests/test_censo_antes_da_vaga.sh:1783`, `:1800`.

O número efetivo de Git de consulta por mutante e o total de forks internos do Bash são [nao verificado].

### Cópias de `bin/`

- 4 cópias completas para os moldes compilados e 4 para as árvores julgadas. `bin/tests/test_censo_antes_da_vaga.sh:311–327`, `:2224–2227`.
- 5 cópias completas adicionais para `casos_import`. `bin/tests/test_censo_antes_da_vaga.sh:1860–1864`.
- 18 cópias parciais para handoff e 3 para `casos_papel`. `bin/tests/test_censo_antes_da_vaga.sh:1746–1761`.

Total nominal de **13 cópias completas e 21 parciais**. Os controles e mutantes reaproveitam as árvores julgadas, restauradas e conferidas a cada unidade. `bin/tests/test_censo_antes_da_vaga.sh:284–328`, `:2231`, `:2241`.

O tempo individual de cada família é [nao verificado].

## 2. O A/B de 13/12

**Sim, aplicado no código da cópia.** [nao verificado]

`bin/disjuntor.py:1498–1523` utiliza `subprocess.run` diretamente com o executável Git e `timeout=B3_GIT_PRAZO_S`. O comentário em `:1502–1504` registra a economia das duas execuções intermediárias. O selo `bin/tests/test_git_b3_direto.sh:51–103` protege o argv, as falhas e o prazo.

O A/B fornecido registra:

| Variante | Rodadas | Média |
|---|---|---:|
| Anterior | 354,9 e 318,6 s | 336,8 s |
| Git direto | 310,5 e 260,3 s | 285,4 s |

Ganho médio medido de 51,4 s, aproximadamente 15,3%. `logs/SELOS-LENTOS/ab_git/tempos.txt:1–4` (anexo x_2).

O pouso `8338ce24e` consta do anexo `x_1_aval.txt:3`. A identidade Git da cópia com a main de produção é [nao verificado].

### Executor isolado

- A coleta de mundo e a montagem da jaula ocorrem antes do laço de selos. `bin/suite_impacto_host.sh:375–439`.
- O isolamento usa namespaces, montagem somente leitura e temporários em tmpfs. `bin/suite_impacto_host.sh:218–219`.
- Cada selo passa por `mktemp`, `timeout` e a invocação Bash com captura de saída. O censo conserva o teto próprio de 420 s. `bin/suite_impacto_host.sh:19–27`, `:41–60`.

O executor acrescenta essas operações. Seu sobrecusto temporal efetivo para o censo é **[nao verificado]**. O x_2 mede o A/B anterior do Git.

## 3. Barateamentos por ganho sobre risco

Todos os ganhos temporais abaixo são [nao verificado]. Os custos em linhas são estimativas.

| Ordem | Mudança | Preservação da prova | Custo e ganho esperado |
|---|---|---|---|
| 1 | Limpar `chamadas.log` quando `_base_aval` elimina os recibos antigos e recria os três recibos-base. | Preserva os pares de chamada e as provas das fixtures vigentes, inclusive a acumulação entre casos. O escritor atualmente percorre o histórico acumulado. `bin/tests/test_censo_antes_da_vaga.sh:654–701`, `bin/disjuntor.py:3652–3671`. | 2–4 linhas. Reduz releituras crescentes em `casos_rc`. [nao verificado] |
| 2 | Isolar o histórico de sessões utilizado pelos casos de `--linha`. | Cada uma das três chamadas pode consultar `~/.claude/projects` duas vezes. As asserções usam as trilhas fabricadas do censo. Manter o CLI e transportar o ambiente corretamente pelo forno. `bin/disjuntor.py:4492–4526`, `:4600–4604`, `:4783–4802`, `bin/tests/test_censo_antes_da_vaga.sh:493–496`, `:534`, `:1894–1964`. | 10–20 linhas. Evita até 48 varreduras de histórico externo. [nao verificado] |
| 3 | Baratear `_foto` e `_ficha`, calculando o prefixo relativo por diretório. | Conserva todos os caminhos, atributos, `lstat`, restauração e conferência independente. `bin/tests/test_censo_antes_da_vaga.sh:241–247`, `:290–328`. | 6–10 linhas. Economiza trabalho nas 176 restaurações de controles e mutantes. [nao verificado] |
| 4 | Gerar os JSON de fixture no processo residente do forno. | Conserva `json.dumps`, payloads, origens reais e um processo independente por julgamento. `bin/tests/test_censo_antes_da_vaga.sh:1475–1488`, `:1545–1729`. | 15–30 linhas. Elimina dezenas de forks de fabricação de payload por família pretool. [nao verificado] |
| 5 | Compilar o molde uma vez no pai, com moldes e árvores julgadas privados por lote. | Conserva restauração, identidade da cópia e recompilação de cada alvo mutado. `bin/tests/test_censo_antes_da_vaga.sh:136–140`, `:284–341`, `:2224–2227`. | 10–20 linhas. Poupa seis `compileall`, com custo de distribuição do molde a medir. [nao verificado] |
| 6 | Consolidar a leitura dos pais e corpo dos commits na primeira consulta do `git log` do pouso. | Conserva a verificação da raiz, primeiro pai, pais do merge, linhas exatas e fotografia do `PROMPTS.md`. Ajusta as âncoras dos mesmos mutantes. `bin/disjuntor.py:3461–3490`, `bin/tests/test_censo_antes_da_vaga.sh:2388–2394`. | 10–25 linhas mais âncoras. Poupa um Git por pouso comum. Risco maior por tocar o juiz vivo. [nao verificado] |

Começaria pelos itens 1 a 3. O paralelismo deve conservar os quatro lotes e as seis negativas simultâneas do topo, que provam a idempotência sob concorrência. `bin/tests/test_censo_antes_da_vaga.sh:33`, `:1844–1854`.

## 4. Lei viva

**Cabe curar e voltar a mesma obra.**

- O aval **SELOS-LENTOS-JA-1712-2020** determina a fatia 2/2 como pré-requisito da SELOS n9, com teto de 420 s até a demonstração de folga em 300 s. `app/docs/CORTES.md:727`, `app/docs/BACKLOG.md:1527–1528`, `app/docs/LEIS.md:544`.
- A moratória FOCO-PRODUTO-V2 alcança obras novas de instrumento, preserva as existentes no comboio e exige uma bateria de host por vez na VM. Seu encerramento efetivo é [nao verificado]. `app/docs/BACKLOG.md:3326–3328`.
- O congelamento da ESMERIL alcança a troca do wrapper. A dependência estabelecida pelo aval manda a ESMERIL esperar SELOS. `app/docs/CORTES.md:727`, `:729`, `:735–739`, `app/docs/BACKLOG.md:2965`.
- MUTANTE-SO-NO-FIM regula o momento da bateria e preserva sua lista integral e seu portão. `app/docs/CORTES.md:720`.

A própria cura possui aval e escopo definidos. O rito permanece RED, mutantes, inteira da cópia, opus final e pouso próprio. `app/docs/LEIS.md:133`, `:149`, `app/docs/BACKLOG.md:2966`.

## 5. Contrato curto de construtor

**OBRA — SELOS-LENTOS-CENSO-300, cura da fatia 2/2.** `app/docs/CORTES.md:727`.

**Arquivos e censo**

- Arquivo inicial de intervenção `bin/tests/test_censo_antes_da_vaga.sh`. Leitores das unidades e recibos em `:140–158`, `:2199–2251`. Escritores em `:209–218`, `:237–341`, `:529–548`, `:654–701`.
- Porta normal de execução em `bin/volta_intermediaria.sh:18` e `bin/suite_impacto_host.sh:18–60`.
- Se a medida justificar a mudança do juiz Git, censar também `bin/disjuntor.py:1534`, `:1576`, `:1648`, `:3474` e `bin/tests/test_git_b3_direto.sh:51–103`.

**RED e mutantes do próprio selo**

Usar as portas existentes para provar unidade omitida ou duplicada, recibo ausente ou trocado, cópia contaminada, falha de âncora ou compilação, forno morto e mutante falsamente morto por PREPARO ou EXECUTOR. Conservar o julgamento das seis chamadas simultâneas. `bin/tests/test_censo_antes_da_vaga.sh:146–159`, `:277–341`, `:512–548`, `:1844–1854`, `:2199–2251`.

**A/B**

Medir a versão atual e a candidata pela bateria existente, na VM, sob carga comparável e uma bateria por vez. Exigir `rc=0`, 8 origens, 8 controles e 168 mutantes mortos nas duas variantes. Manter 420 s durante a cura e somente baixar a 300 s após demonstrar folga conforme o aval. `bin/tests/test_censo_antes_da_vaga.sh:34`, `:157–161`, `app/docs/CORTES.md:727`, `app/docs/BACKLOG.md:3328`.

Cumprida essa prova, voltar à SELOS n9. `app/docs/CORTES.md:727`.

---

**Ressalva da leitura:** a primeira janela de `bin/tests/test_censo_antes_da_vaga.sh:23–166` teve 144 linhas, excedendo a dieta solicitada. A investigação foi somente de leitura.

## 19/12 02:32 · sessao 7ac6914864e5 · - · - · origem=Ronald (tmux)

- A otimização A/B está no código da cópia. `_git_b3` lança Git diretamente, preservando prazo e códigos de retorno. `bin/disjuntor.py:1495-1523`. O vínculo independente com o SHA da main permanece [nao verificado].
- O executor cobra 420 s integralmente do censo. As leituras do MUNDO e a preparação da montagem antecedem a bateria. Sobrecusto temporal [nao verificado]. `bin/suite_impacto_host.sh:19-48,218-219,375-439`.
- Cada handoff do topo lança 1 Bash, 4 Python e 6 Git esperados na fixture sem repositório. São dois handoffs por unidade `casos_topo`. `bin/tests/test_censo_antes_da_vaga.sh:1746-1750,1783,1800`; `bin/handoff_sessao.sh:36-48,233-241,283-319`.
- A candidata de maior interesse adicional é isolar as fontes de métricas de `casos_linha`. Até 24 chamadas `--linha` podem provocar 48 varreduras do histórico Claude. Seus números de censo vêm de fixtures próprias. O ganho temporal é [nao verificado]. `bin/disjuntor.py:4492-4523,4600-4606,4783-4802`; `bin/tests/test_censo_antes_da_vaga.sh:1899,1935-1940,1959-1963,2272,2317-2318,2325,2343-2344`.

## 19/12 02:31 · sessao 75e087e11739 · - · - · origem=Ronald (tmux)

Barateamentos recomendados, em ordem estimada de ganho/risco.

| Mudança | Preservação da prova | Custo estimado |
|---|---|---|
| Limpar `chamadas.log` quando `_base_aval` já elimina todos os recibos e os recria. | Mantém históricos dentro dos casos, pid/hash próprios e novos recibos válidos. Elimina histórico de fixtures extintas que `_prova_conferencia` percorre integralmente. `bin/tests/test_censo_antes_da_vaga.sh:654–701`, `bin/disjuntor.py:3652–3671`. | 2–4 linhas [nao verificado] |
| Preparar um molde compilado pelo pai, antes dos quatro lotes. | Poupa três cópias integrais e seis chamadas `compileall`. Cada lote mantém cópia julgada privada, restauração, conferência e recompilação do alvo mutado. `bin/tests/test_censo_antes_da_vaga.sh:136–140,284–341,2222–2227`. | 8–15 linhas [nao verificado] |
| Calcular o prefixo relativo uma vez por diretório em `_foto` e `_ficha`. | Mantém inventário, atributos, comparação byte a byte e conferência independente. `bin/tests/test_censo_antes_da_vaga.sh:241–247,290–328`. | 6–10 linhas [nao verificado] |
| Gerar JSON de fixture pelo `mao` no forno. | Mantém `json.dumps`, mesmo payload e julgamentos em processos próprios. Atualmente são 38 chamadas textuais de fabricação de payload em `casos_pretool`. `bin/tests/test_censo_antes_da_vaga.sh:1472–1488,1545–1731`. | 15–30 linhas [nao verificado] |
| Consolidar o primeiro `git log` de `_pouso_conferido` com pais e corpo. | Poupa uma chamada git no pouso comum, preservando raiz, ordem, pais, marcas exatas e fotografia. Exige ajustar as âncoras dos mesmos mutantes e recertificar os leitores do juiz vivo. `bin/disjuntor.py:3473–3491`, `bin/tests/test_censo_antes_da_vaga.sh:2388–2394`. | 10–25 linhas [nao verificado] |

Ganho temporal individual de todas as propostas [nao verificado].

Contrato do construtor. Começar pelo próprio selo. RED para unidade omitida, duplicada, recibo absent​e ou trocado, falsa morte por `PREPARO`/`EXECUTOR`, âncora ausente, compilação falha, cópia contaminada, senha incorreta ou forno morto. Preservar todos os 168 mutantes, as oito origens reais, os oito controles e as seis negativas simultâneas do topo. Medir A/B integral pelo rito existente, com quatro lotes e mesmo teto. `bin/tests/test_censo_antes_da_vaga.sh:146–159,205–218,277–341,419–548,1848–1854,2199–2251`.

## 19/12 02:30 · sessao 073c7bbd5274 · - · - · origem=Ronald (tmux)

- **2693** — medir divergência atual entre as duas chamadas reais de `cobranca_da_justificativa`, usando `dias_do_fato` em lote. `app/ponto/services/justificativa.py:16`, `app/api/views.py:1948`, `app/ponto/views.py:1657`, `app/chamados/juizes.py:179`.
- **2725** — medir estoque remanescente reconhecível pelo turno real e pelo dia da saída prevista, importando `_fonte_viva` e `CargaDaJanela`. Acervo recomposto posteriormente [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95`, `app/ponto/turnos.py:3295`.
- **2606** — medir itens confirmados barrados pela guarda atual, sem pergunta viva naquele dia. `app/chamados/services/regularizacao_ext.py:118`, `app/chamados/juizes.py:974`, `app/chamados/services/carga_pergunta_viva.py:67`.
- **2708** — medir conversas cuja validação foi registrada na auditoria e cuja data crua diverge do juiz. `app/chamados/services/validacao.py:819`, `app/chamados/services/validacao.py:872`, `app/chamados/juizes.py:351`.
- **2562, 2565** — reprodução de concorrência e relógio na sombra. `app/chamados/juizes.py:654`, `app/chamados/services/disputa_emissao.py:1030`.
- **2780** — incidência histórica depende da trilha do descarte, registrada apenas pelo logger. `app/chamados/services/disputa_emissao.py:453`.
- **2695** — reprodução da porta de aceite, pois mensagem livre não comprova intenção de aceitar. `app/chamados/services/acoes_chamado.py:84`, `app/chamados/models.py:1887`.

Minutos e divergência efetiva de TXT permanecem [nao verificado].

## 19/12 02:30 · sessao 4d01fd6573d2 · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir B1 e corrigir a identidade da supressao | onde: app/escala/services/cadastro_realidade.py:1230

## 1. O B1 procede pelas portas de produção

| Passo | Veredicto |
|---|---|
| 1. Esmeril mede A em 18/12 | **Confirmado.** A janela termina ontem, em 17/12. O produtor real reconhece LIMBO e grava o EC medido em `ecs_a11`. `app/ponto/services/esmeril_espelho.py:75-78,112-119,250-260` |
| 2. Retrato publica aviso de 16/12 para A | **Confirmado.** Há produtor real do protesto de previsto indefinido, do veredito correspondente e da retenção que alimenta o aviso cadastral. `app/ponto/supra_juiz.py:261-262,408-411`, `app/escala/models.py:1773`, `app/folha/export.py:1482-1486`, `app/folha/portas_retencao.py:346-385` |
| 3. Admin cria B retroativo a 17/12 | **Confirmado.** A porta admite a data dentro do piso, encerra A em 16/12, cria B e regenera as células geradas do trecho aberto. `app/colaboradores/services/vinculo.py:64-87,245-252,316-330,350-361`, `app/ponto/portas/celula.py:336-356` |
| 4. Lista resolve A em 16/12 e B em 17/12 | **Confirmado.** A geradora dentro da vigência decide. A permanece com defeito mensal. A datada sobrevive e a condição `ec_medido == ec_da_lavra` falha. `app/escala/alimentacao.py:286-299,363-370`, `app/escala/models.py:1388-1397`, `app/escala/services/cadastro_realidade.py:675-693,1228-1233` |
| 5. Aparecem duas A11 da mesma pendência | **Confirmado.** A datada oferece o Plano de A, enquanto a agregada usa o posto vigente de hoje, potencialmente o de B. `app/escala/services/cadastro_realidade.py:872-885,925-930,1234-1240` |

O contraexemplo é alcançável pelas portas reais, considerando a competência aberta e células geradas. Sua execução integral e ocorrência efetiva na frota estão [nao verificado].

**Quanto dura?** Até a próxima lavra bem-sucedida que medir B. No exemplo, a rodada prevista é 19/12 às 08:52, medindo até 18/12. Se B estiver fora de LIMBO, a agregada desaparece. Se B estiver em LIMBO, as duas assinaturas passam a representar identidades distintas. A duração esperada é inferior a um ciclo diário, acrescido do tempo de execução. Duração efetiva [nao verificado]. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:78,115-119,348-382`

## 2. Enquadramento pelo PRINCÍPIO

| Critério da EMENDA-V3 | B1 |
|---|---|
| Grava dinheiro errado | Não. A falha está na composição da lista. O caminho monetário consulta as assinaturas diretamente. `app/escala/services/cadastro_realidade.py:1225-1240`, `app/escala/services/escala_certa.py:26-47` |
| Mexe em competência exportada | Não. A lista exclui os avisos das competências entregues. `app/escala/services/cadastro_realidade.py:665-671` |
| Corrompe ou mistura dado gravado | Não. Produz uma apresentação redundante, com acréscimo indevido no contador de ocorrências. `app/escala/services/cadastro_realidade.py:1227-1240,1258-1263` |
| Regressão criada pela f4m | A condição já estava descrita no laudo f4k. A atribuição exclusiva à última volta está [nao verificado]. |
| Entrega obrigatória de x_3 descumprida | O item 4 exige cobertura datada com vínculo, posto e mês corretos. No B1, a datada cumpre essa entrega. A unicidade da pendência agregada e datada não está expressa no contrato. `x_3_contrato.md:20-24`, `app/escala/services/cadastro_realidade.py:675-693` |
| Bug provado no caminho da fatia | **Sim.** A supressão declara representar a mesma pendência e conserva uma ocorrência redundante apesar de possuir sua identidade medida. `app/escala/services/cadastro_realidade.py:1135-1144,1225-1239` |

O fundamento correto para bloquear é **bug no caminho da própria fatia**, previsto expressamente pelo PRINCÍPIO. A classificação do x_1 como descumprimento contratual é mais ampla que o texto literal de x_3. `CLAUDE.md:163-170`

A L-129 e a L-099 continuam respondidas pelos respectivos juízes. A cura anterior da autoridade cadastral deve ser preservada. `app/docs/LEIS.md:124,151`, `app/escala/services/cadastro_realidade.py:675-693`, `app/folha/portas_retencao.py:301-317`

## 3. QUANTO AFETA

| Competência | Dias com aviso | Dias de pessoas já com A11 | Dias sem essa cobertura |
|---|---:|---:|---:|
| 12 | 290 | 251 | 39 |
| 11 | 210 | 150 | 60 |
| Total | 500 | 401 | 99 |

Fonte e diferenças aritméticas de `x_4_medida.txt:1-3`.

Os 401 são **dias**, com coincidência por pessoa. Não demonstram 401 colaboradores, coincidência por EC/mês ou ocorrência de troca retroativa. O número efetivo de colaboradores atingidos por B1 e os minutos por competência estão [nao verificado].

**Sonda de leitura:** executar `lista()` e `ler_lavra()` sobre a mesma lavra, contar CIDs distintos por competência com A11 sem data e A11 datada cujo `ec_do_dia == ecs_a11[str(cid)]` e mês civil igual ao de `medido_ate`, verificando pelo `vinculos_do_dia_carregado` que o EC atualmente responsável pelo fim medido diverge do gravado; discriminar EC ausente. `app/escala/services/cadastro_realidade.py:1009,1127-1144,1225-1240`, `app/escala/alimentacao.py:332-343`, `app/ponto/services/esmeril_espelho.py:386-407`

Essa divergência identifica o efeito cadastral posterior à medição. A confirmação da origem administrativa de cada troca permanece [nao verificado].

O limite de dez colaboradores do LACO-MEDE-IMPACTO ainda precisa dessa medida. `app/docs/CORTES.md:706`

## 4. Menor cura correta

**Basta comparar a identidade efetivamente medida com a identidade vigente da datada**, exigindo EC conhecido e mês conhecido. A consulta ao vínculo atual do fim medido é dispensável para essa comparação. `app/escala/services/cadastro_realidade.py:1137-1144,1228-1233`

A condição proposta é:

```python
ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
if ec_medido is not None and mes_da_lavra is not None and any(
        a['codigo'] == 'A11'
        and a['ec_do_dia'] == ec_medido
        and a['data'][:7] == mes_da_lavra
        for a in cad.get(cid, ())):
    continue
```

Sítio da cura em `app/escala/services/cadastro_realidade.py:1228-1233`.

### Todas as linhas da tabela 11(c)

Considerando o mesmo mês civil e a identidade medida conhecida.

| EC medido | EC atual no fim | EC datado | Hoje | Após a cura |
|---|---|---|---|---|
| A | A | A | Só datada | Só datada |
| A | B | B | Ambas | Ambas |
| A | B | A | Ambas | **Só datada** |
| A | Ausente | A | Ambas | **Só datada** |
| A | A | Ausente | Ambas | Ambas |

Resultados derivados de `app/escala/services/cadastro_realidade.py:1225-1240`.

### Efeito nos selos existentes

| Teste | Resultado esperado | [nao verificado]
|---|---|
| Mesmo vínculo, mês anterior | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:501-508` |
| Agregada do vínculo de ontem, datada do novo | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:511-517` |
| Mesmo EC e mês medidos | Conserva apenas a datada. `app/folha/tests/test_dono_cadastral_do_dia.py:520-526` |
| Mesmo caso, retirando `ecs_a11` | **Inverter para duas.** A identidade da medição tornou-se desconhecida. `app/folha/tests/test_dono_cadastral_do_dia.py:527-534` |
| Sem fim medido, mesmo com carimbo | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:536-552` |
| Carimbo em mês diferente do fim medido | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:556-563` |
| Vínculo histórico alterado após a lavra, datada pertencente a B | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:566-576` |

O escritor grava conjuntamente `medido_ate` e `ecs_a11`. A fixture com apenas o primeiro campo deve adotar o comportamento conservador das lavras incompletas. `app/ponto/services/esmeril_espelho.py:278-283`

**Órfãos da cura.** Saem `ecs_da_lavra`, `ec_da_lavra` e o import local de `vinculos_do_dia_carregado`. Economiza-se a consulta em lote de duas a três queries quando existem candidatos à supressão. L-111 e MENOS-E-MAIS. `app/escala/services/cadastro_realidade.py:1027,1140-1144,1228-1229`, `app/escala/alimentacao.py:332-343`, `app/docs/LEIS.md:139`

### Retirar toda a supressão?

É uma redução possível, com custo superior de apresentação. No recorte medido existem até 401 dias candidatos à sobreposição. O número de linhas agregadas redundantes seria de até uma por colaborador coincidente, portanto o custo efetivo está [nao verificado]. `x_4_medida.txt:1-3`, `app/escala/services/cadastro_realidade.py:1222-1240`

Manter sempre ambas exigiria inverter também o selo da mesma identidade medida e conservar ocorrências redundantes no placar. A comparação direta elimina o B1 com menos consultas e mantém os casos legítimos de duas assinaturas. `app/folha/tests/test_dono_cadastral_do_dia.py:520-534`, `app/escala/services/cadastro_realidade.py:1234-1239,1258-1263`

## 5. Contrato da volta

**Arquivos da cura**

- `app/escala/services/cadastro_realidade.py:1027,1135-1144,1225-1239`
- `app/folha/tests/test_dono_cadastral_do_dia.py:501-576,614-658`

**Casos RED**

- Lavra real para A, aviso datado anterior à troca, criação retroativa de B com folga definida pela porta de vínculo. Exigir exclusivamente a datada de A, com seu endereço correto e uma ocorrência. `app/colaboradores/services/vinculo.py:245-252,316-361`, `app/folha/tests/test_dono_cadastral_do_dia.py:614-658`
- Fim medido atualmente sem vínculo, datada ainda pertencente a A. Exigir exclusivamente a datada. `app/escala/services/cadastro_realidade.py:1228-1233`
- EC da medição desconhecido, EC da datada desconhecido, mês distinto ou EC distinto. Conservar as respectivas assinaturas. `app/folha/tests/test_dono_cadastral_do_dia.py:501-576`

**Mutantes**

| Mutante | Caso que deve matar |
|---|---|
| Restaurar a exigência do vínculo atual no fim medido | A/B/A e A/ausente/A |
| Ignorar identidade do EC | Agregada de A, datada de B |
| Ignorar mês medido ou usar mês do carimbo | Mês anterior e virada do mês |
| Inferir EC medido ausente pelo cadastro atual | Novo RED da lavra sem `ecs_a11` |

Sítio dos mutantes em `app/escala/services/cadastro_realidade.py:1228-1233`. RED e execução dos mutantes [nao verificado].

O desenho cabe na regra existente, com uma condição simplificada e a retirada de uma consulta. O despacho da próxima volta depende da medida exigida pelo corte de 17/12, que manda reduzir a aviso ou lista ao DP caso se confirmem menos de dez colaboradores e nenhum exportado errado. `CLAUDE.md:175-180`, `app/docs/CORTES.md:706`

**DECIDIDO PELA LEI PRINCÍPIO (EMENDA-V3) + MENOS-E-MAIS + L-099: CONTINUAR**, com cura local da supressão e despacho condicionado à medida do B1. `CLAUDE.md:163-180`, `app/docs/CORTES.md:706`.

## 19/12 02:29 · sessao 470b9aaa2ae4 · - · - · origem=Ronald (tmux)

- **1369** — medida parcial em leitura. Usar `CargaDaJanela(colaboradores, ini, fim)` e `turnos(cid)` (app/ponto/turnos.py:3304,3358). Confrontar os pares emitidos por `_papeis_do_turno` com `intervalos_do_turno` e `pausas_abaixo_do_piso` (app/escala/utils.py:450-485, app/ponto/turnos.py:485-550). Contar pares externos omitidos pela não adjacência, separando conflitos conforme app/docs/PROMPTS.md:2003. Minutos de folha e erro exportado dependem de sombra.
- **2702** — medida parcial em leitura. `DecisaoHE.objects.vigentes()` (app/ponto/models.py:1315-1319) confrontada com recusas revogadas de origem sistema que o motor reincorpora (app/ponto/motor_calculo_v2.py:1585-1590). Medir colaboradores e dias expostos. Dinheiro depende do julgamento efetivo e da sombra (app/ponto/motor_calculo_v2.py:1620-1652).
- **1550** — sombra. Instrumento existente `plano_b_no_dinheiro` usa o motor com rollback (app/ponto/management/commands/plano_b_no_dinheiro.py:62-115).
- **1787** — sombra. A duplicação surge nos períodos do resultado do motor (app/ponto/calculador/alimentacao.py:241-318, app/ponto/calculador/periodo.py:736-746).
- **2328**, **2350** — sombra. A seleção real instancia o motor (app/core/regua_cct.py:428-482, app/ponto/motor_calculo_v2.py:3928-4007).
- **2330** — reprodução em sombra. O sinal histórico identifica uma batida e a trilha correspondente (app/ponto/services/par_relampago_na_lista.py:258-279). Identidade histórica das duas batidas do par embutido [nao verificado].

_4741 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
