# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 13:02** · publicado em **06/12/2026 13:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 13:02 · sessao 0a1fa7db6209 · NASCE-EM-ENTREGUE · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar NASCE-EM-ENTREGUE à fila própria fora da cerca | onde: app/docs/BACKLOG.md:2837  
leis lidas: L-113 (app/docs/LEIS.md:155) e L-113 x DINHEIRO 2 (app/docs/LEIS.md:156)

**Sim. `com_guarda + exportada_sem_guarda = 11 + 21 = 32 > 0`.** O grupo `usuarios` concentra **20 dos 32 casos (62,5%)**, com 7 `com_guarda` e 13 `exportada_sem_guarda`. `sistema:vigia_de_hora` responde pelos outros 12 e tem o maior total geral, 8.751. `sonda/anexos:4–14`

Na cópia, a regra da **fila própria fora da cerca** está no [BACKLOG.md:2837](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/BACKLOG.md:2837) e no [RELATO.md:5931](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/RELATO.md:5931). A linha 2836 é de `C6-PROJECAO-X-QVIVAS-ATO`. `app/docs/BACKLOG.md:2836`

As referências `sonda/anexos` apontam para o bloco fornecido, com o cabeçalho `sonda_leitura` na linha 1.

| Emissor | `com_guarda` | `exportada_sem_guarda` | `aberta` | Total | Fonte |
|---|---:|---:|---:|---:|---|
| `sistema:censo_fase_12x36` | 0 | 0 | 24 | 24 | `sonda/anexos:4` |
| `sistema:consumir_eventos_celula` | 0 | 0 | 26 | 26 | `sonda/anexos:5` |
| `sistema:detectar_ausencias` | 0 | 0 | 2 | 2 | `sonda/anexos:6` |
| `sistema:disparar_perguntas_competencia` | 0 | 0 | 5 | 5 | `sonda/anexos:7` |
| `sistema:lavrar_foto_folgas` | 0 | 0 | 2 | 2 | `sonda/anexos:8` |
| `sistema:marcar_foto_ausente_retro` | 0 | 0 | 102 | 102 | `sonda/anexos:9` |
| `sistema:processar_alertas_avancados` | 0 | 0 | 2 | 2 | `sonda/anexos:10` |
| `sistema:processar_alertas_turno` | 0 | 0 | 631 | 631 | `sonda/anexos:11` |
| `sistema:processar_cartorio` | 0 | 0 | 363 | 363 | `sonda/anexos:12` |
| `sistema:vigia_de_hora` | 4 | 8 | 8.739 | 8.751 | `sonda/anexos:13` |
| `usuarios` | 7 | 13 | 3.006 | 3.026 | `sonda/anexos:14` |
| **Total** | **11** | **21** | **12.902** | **12.934** | `sonda/anexos:4–14` |

**Controle do stderr.** `trilhas_excluidas {'conversa': 1}`, uma trilha excluída da matriz. O trecho fornecido termina nesse controle, sem linha de erro. `sonda/anexos:3–15`

Outros contadores, o código de saída e a correspondência entre o script executado e o texto do dossiê ficam [nao verificado].

## 06/12 13:01 · sessao 03d848beef42 · CURA-DE-FASE-NO-OP-APOS-FALHA · leitura · origem=Code

RESUMO: achado | proximo: abrir RED da falha de regeneracao retroativa no executor de vinculo | onde: app/colaboradores/services/vinculo.py:334  
leis lidas: L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-128 (`app/docs/LEIS.md:60`, `:65`, `:71`, `:72`, `:125`, `:122`, `:157`, `:155`, `:138`, `:144`, `:150`), P13 e LEI-AKITA 7 (`CLAUDE.md:126`, `:131`, `:26`), FAMILIA-FASE-12x36, VINCULO-LINHA-DO-TEMPO, E1 opção A e recusa sem vigência (`app/docs/PROMPTS.md:265`, `:272`, `:1409`, `:1450`), K9 e CURA-DE-FASE-1800 (`app/docs/CORTES.md:426`, `:607`).

# CURA-DE-FASE-NO-OP-APOS-FALHA · dossie_c1 · MÃO ÚNICA

A obra está registrada e a ordem viva manda serializar arquivos em comum. O RELATO confirma o lançamento de `vagas_c2`. A colheita nominal desta puxada e o hash `50ee59a6c44a941dc9e0d4912aa0c66721ae4539` ficaram [nao verificado]. Entrega em texto, em somente leitura. `app/docs/BACKLOG.md:2838`, `app/docs/BACKLOG.md:1982`, `app/docs/PROMPTS.md:3575`, `app/docs/RELATO.md:406`.

## 1. Mapa curto

- **Já faz no caminho íntegro.** `_curar` converte a virada ISO para `date`, pergunta `escala_vigente` e imprime `NO_OP` quando o vínculo devolvido começa na virada e tem a âncora proposta. O R2 usa a mesma lista duas vezes e confere a geradora da célula e os vínculos campo a campo. Na célula existente que ainda nomeia a geradora encerrada em D−1, a juíza devolve `None`. Dia sem célula ou sem geradora segue o caminho de vigência previsto pela própria juíza. `app/ponto/management/commands/censo_fase_12x36.py:400`, `app/escala/services_jornada.py:63` [nao verificado], `app/escala/servico_jornada.py:63`, `app/escala/alimentacao.py:281`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`.
- **Atravessa** `_curar` → `julgar_vinculo` → `executar_vinculo` → fechamento e absorção de vigências → regeneração retroativa pela porta da célula → suplemento futuro → reconciliação e trilha. O executor tem um `atomic` externo. Uma exceção capturada na chamada retroativa que deixe a transação utilizável permite seguir com o vínculo gravado e a célula velha. Na repetição, o juiz do cadastro pode dizer `no_op` para a linha já existente, mas `_curar` ainda chama o executor. Ele volta a fechar, absorver e salvar. `app/ponto/management/commands/censo_fase_12x36.py:423`, `app/colaboradores/services/vinculo.py:101`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:284`, `app/colaboradores/services/vinculo.py:318`.
- **Quanto se usa pela função real.** `_curar` tem uma entrada produtiva estática, sob `--curar`, com teto padrão de **5 colaboradores**. O cron das 07:38 usa `--lavrar`. O RELATO registra duas corridas de setembro antes da quebra, uma queda em 17/11 com zero escrita e a corrida real de 18/11 com **4 colaboradores, 76 células regeneradas e 32 chamados encerrados**. Frequência atual da falha retroativa e estoque atual de células afetadas [nao verificado]. `app/ponto/management/commands/censo_fase_12x36.py:34`, `app/ponto/management/commands/censo_fase_12x36.py:267`, `app/ponto/management/commands/censo_fase_12x36.py:371`, `app/config/crons.py:638`, `app/docs/RELATO.md:5901`, `app/docs/RELATO.md:5818`.

## 2. Censo fechado do ato

**Escritores.** Para esta cura, `executar_vinculo` grava o vínculo da virada, delega os fins a `fechar_vigencia` e a absorção a `absorver_vigencias_posteriores`. A âncora explícita faz a recalibração voltar sem escrita. A casa da proveniência da célula é `ponto/portas/celula.py`: nascimento em `gerar_celulas_periodo`, correção em `regenerar_celulas_vinculo`, edição humana em `editar_dia` e reversão por `dna_anterior` em `reverter_regeneracao_dia`. O FK também pode ficar nulo por `SET_NULL` na exclusão do vínculo. `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:242`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:281`, `app/colaboradores/services/vinculo.py:288`, `app/colaboradores/services/vinculo.py:644`, `app/colaboradores/services/vinculo.py:802`, `app/escala/utils.py:2244`, `app/ponto/portas/celula.py:285`, `app/ponto/portas/celula.py:318`, `app/ponto/portas/celula.py:331`, `app/ponto/portas/celula.py:683`, `app/ponto/portas/celula.py:897`, `app/ponto/portas/celula.py:998`, `app/escala/models.py:1703`.

**Entradas do executor.** Quatro chamadas diretas. Tela, chat e régua de defesa respeitam o `no_op` do juiz do cadastro antes de invocar o executor. No comando de fase, a juíza do dia decide o `NO_OP` e, se ela calar, o comando chama o executor mesmo com `v['acao'] == 'no_op'`. `app/colaboradores/views.py:442`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/escala/regua_defesa.py:319`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/ponto/management/commands/censo_fase_12x36.py:425`.

**Chamadas à regeneração.** São **16 sítios diretos em 10 arquivos**, por varredura estática de código Python fora de testes e migrações, incluindo o reexport do comando. A implementação é `app/ponto/portas/celula.py:137` e o reexport está em `app/ponto/management/commands/gerar_celulas.py:13`.

| Chamador | Sítio |
|---|---|
| Executor de vínculo, alteração de feriado no vínculo, alteração de município do posto | `app/colaboradores/services/vinculo.py:331`, `:918`, `:967` |
| Correção retroativa por comando | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` |
| Sinais de vigência e âncora | `app/escala/signals.py:73`, `:125` |
| Relavra da foto de folgas e correção de folgas | `app/escala/folgas.py:308`, `:408`, `:414` |
| Propagação de template | `app/escala/services/cadastro_tipo.py:352` |
| Escala automática e desfazimento | `app/escala/services/escala_auto_executor.py:107`, `:147` |
| Suplemento futuro do cadastro | `app/ponto/services/cadastro_futuro.py:58` |
| Regeneração autorizada em exportada | `app/ponto/portas/regen_exportada.py:185` |
| Gerador, manutenção de hoje | `app/ponto/management/commands/gerar_celulas.py:323` |
| Casca de regeneração de um dia, usada pelo apply e pelo diff COL900 | `app/ponto/portas/celula.py:829`, `app/ponto/management/commands/aplicar_col900.py:236`, `app/ponto/management/commands/diff_col900.py:72` |

**Quem lê o `None` deste estado.**

| Leitor | Consequência no caminho |
|---|---|
| Censo da fase | Exclui o dia do agrupamento 12x36. Se nenhum dia responder, pula a linha. `app/ponto/management/commands/censo_fase_12x36.py:157` |
| Repetição da mesma lista em `_curar` | `escala_vigente` entrega à juíza a geradora nomeada. `None` impede o `NO_OP` e a linha cai na porta de vínculo. `app/escala/servico_jornada.py:46`, `app/escala/servico_jornada.py:61`, `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417` |
| Suplemento futuro e gerador de hoje | O suplemento de atributo admite o dia com `None` no universo estritamente futuro. A manutenção de hoje pula `None`. O gerador de período cria a célula ausente e pode completar DNA histórico nulo. A célula antiga com DNA e geradora já gravados fica para a porta de correção. `app/ponto/services/cadastro_futuro.py:22`, `app/ponto/services/cadastro_futuro.py:49`, `app/ponto/management/commands/gerar_celulas.py:321`, `app/ponto/portas/celula.py:997` |
| Diagnóstico do dia, espelho, fechamento e cartório | O supra-juiz aproveita `None` para alimentar o diagnóstico de cadastro com a célula e a demissão. O espelho consulta a mesma juíza. O fechamento deixa de atribuir esse dia à geradora na primeira passagem por dono. O cartório recebe lista vazia de marcos nessa leitura. `app/ponto/supra_juiz.py:174`, `app/ponto/supra_juiz.py:185`, `app/ponto/supra_juiz.py:194`, `app/ponto/services/espelho.py:272`, `app/ponto/services/fechamento.py:235`, `app/ponto/services/cartorio.py:925`, `app/ponto/services/cartorio.py:940` |
| Auditoria e lavra da fase | O auditor consulta a juíza para identificar geradora fora da vigência. A reabertura da lavra de fase lê os carimbos da célula, inclusive `regenerada_em`. `app/chamados/management/commands/auditar_invariantes_chamados.py:390`, `app/escala/services/fase_12x36.py:151`, `app/escala/services/fase_12x36.py:188` |

O censo fecha as chamadas de regeneração e as **duas decisões de leitura dentro da cura de fase**. O resultado também circula pelas cascas gerais da juíza, incluindo o carregador de pares e a carga de turnos. O inventário transitivo de todas as telas, relatórios e consumidores a jusante ficou [nao verificado]. Em vínculo novo, os sinais de vigência e âncora pulam `created`. Ao salvar vínculo existente, eles podem regenerar se o respectivo campo mudar e também capturam falhas do passado. Isso exige fixture separada para atribuir a falha ao sítio certo. `app/escala/alimentacao.py:329`, `app/escala/alimentacao.py:342`, `app/escala/alimentacao.py:370`, `app/ponto/turnos.py:3276`, `app/escala/signals.py:54`, `app/escala/signals.py:76`, `app/escala/signals.py:111`, `app/escala/signals.py:128`.

## 3. Leis herdadas

| Lei | Obrigação para a volta |
|---|---|
| **L-020, célula soberana, e P13** | Dia e marcos são dados com DNA congelado. A escrita automática passa pela porta da célula. A mão humana fica identificada por `origem='editada'`. `CLAUDE.md:126`, `CLAUDE.md:131`, `app/docs/LEIS.md:71` |
| **Exceção formal de 16/08** | Passado errado por cadastro pode ser corrigido por `regenerar_celulas_vinculo`. A célula registra `dna_anterior`, `regenerada_em` e `regeneracoes` na reescrita em jogo. `app/ponto/portas/celula.py:137`, `app/ponto/portas/celula.py:322`, `app/escala/models.py:1715` |
| **L-007 e LEI-AKITA 7** | Um escritor canônico por estado, tripwire, ato crítico com usuário, antes/depois e motivo. Log de erro identifica falha. A trilha do ato identifica a mudança efetivada. `CLAUDE.md:26`, `app/docs/LEIS.md:65`, `app/ponto/portas/celula.py:395` |
| **L-002, L-021, E1 opção A e L-099** | A juíza decide pela geradora nomeada dentro da vigência. Fora dela, `None` preserva o diagnóstico de cadastro. A falha técnica de concluir o ato é o defeito estrutural desta obra. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/docs/PROMPTS.md:1409`, `app/docs/LEIS.md:72`, `app/docs/LEIS.md:122` |
| **Família de fase e linha do tempo** | O ato aceito fecha a vigência anterior em D−1, regenera e re-julga com trilha. A repetição de cura concluída deve dar `NO_OP`. Uma reaplicação indevida pode absorver as vigências posteriores. `app/docs/PROMPTS.md:265`, `app/docs/PROMPTS.md:272`, `app/docs/RELATO.md:5900` |
| **K9, L-092 e L-113 × DINHEIRO 2** | Preservar a guarda de célula vigente, que distingue TXT entregue e holerite publicado da pessoa, e o regime próprio do fechamento guardado. O corte de REGEN-09 tem universo e exceção nominais. `app/docs/CORTES.md:426`, `app/folha/export.py:702`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:3562` |

## 4. Contrato de entrada

- **Fonte e unidade.** Uma lista `_auto` produzida pelo censo, com uma linha por colaborador × competência e um segmento a aplicar por virada. O previsto vem de `eh_dia_trabalho` sobre as células, o realizado de `turnos_do_colab`, a hipótese de `_previsto_do_template`. Campos usados por `_curar`: `colab`, `competencia`, `virada` e `proposta_ancora`. Virada e âncora saem em ISO. A consulta da juíza recebe `date`, o POST mantém o formato da porta. `app/ponto/management/commands/censo_fase_12x36.py:98`, `:174`, `:203`, `:213`, `:224`, `:371`, `:402`, `:417`, `:423`.
- **Universo, escala e exclusões.** Seleção com no mínimo seis plantões, paridade do cadastro abaixo de 90% e proposta de pelo menos 90%. Janelas reabertas ficam fora da cura. Linha sem virada fica fora da execução. O teto conta colaboradores, os segmentos entram por virada crescente e a execução exige autor ativo capaz de assinar. `app/ponto/management/commands/censo_fase_12x36.py:254`, `:339`, `:367`, `:371`, `:402`.
- **Entrada do escritor.** Vínculo alvo, intervalo inclusivo `[virada, hoje]`, autor, motivo, `barrados`, `julgados` e `hoje` da borda, com `estender_horizonte=False`. A porta conta células alteradas. Zero pode significar igualdade, falta de vigência declarada ou dias excluídos pelas guardas. O suplemento futuro tem recorte próprio. `app/colaboradores/services/vinculo.py:190`, `:321`, `:331`, `:341`, `app/ponto/portas/celula.py:137`, `:163`, `:178`, `:309`, `:322`, `:421`, `app/ponto/services/cadastro_futuro.py:22`.
- **Prova do estado.** Comparar vigências e células campo a campo, inclusive geradora, DNA e carimbos. Confirmar a virada pela função real `escala_vigente`. O JSON de reversão é gravado antes da execução e do `NO_OP`, fora do `atomic` do executor. A colisão de nome por minuto já tem item próprio. `app/escala/tests/test_cura_de_fase_virada_data.py:134`, `:145`, `app/ponto/management/commands/censo_fase_12x36.py:380`, `:397`, `app/colaboradores/services/vinculo.py:170`, `app/docs/BACKLOG.md:2839`.

## 5. Matriz de transições e REDs

A decisão técnica proposta para a falha nova é usar o `atomic` externo existente para desfazer o segmento quando a regeneração necessária falhar. O comando deve tornar a falha observável. Se o ato foi desfeito, a próxima tentativa é uma aplicação efetiva. O `NO_OP` é devido na primeira repetição **depois que a cura se completou**. O suplemento futuro já tem um teste de contrato de propagação e rollback com dublê. `app/colaboradores/services/vinculo.py:170`, `:318`, `:336`, `app/ponto/management/commands/censo_fase_12x36.py:418`, `app/ponto/tests/test_cadastro_futuro_c3.py:118`, `.claude/skills/paradas-e-avais/SKILL.md:35`.

| Caso | RED e asserção de aceite |
|---|---|
| **R1. Falha antes de reescrever o passado** | Começar com célula `gerada` do vínculo velho e injetar exceção na regeneração retroativa do executor, depois de ele gravar a nova vigência. Exigir falha observável, sem recibo de cura, e igualdade do estado de negócio anterior para vínculos, células e trilhas de sucesso. O retorno normal após só registrar o erro deve derrubar o RED. `app/colaboradores/services/vinculo.py:170`, `:288`, `:331`, `:334`, `app/ponto/management/commands/censo_fase_12x36.py:425` |
| **R2. Falha depois de começar a regeneração** | Injetar falha após uma escrita real de célula e antes de concluir o ato. Conferir rollback do vínculo, da célula, dos três carimbos e dos efeitos transacionais do segmento. Usar banco no RED para provar a fronteira entre o `atomic` interno da reescrita e o externo do vínculo. `app/ponto/portas/celula.py:250`, `:330`, `:395`, `:417`, `app/colaboradores/services/vinculo.py:170` |
| **R3. Mesma lista depois de rollback** | Retirar a injeção. A tentativa seguinte deve aplicar pela porta, a célula deve nomear o vínculo certo e a juíza deve devolver início e âncora esperados. Repetir a lista mais uma vez e exigir `NO_OP`, zero nova entrada no executor e snapshots iguais. O R2 existente já cobre a parte íntegra. `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `:134`, `:145` |
| **R4. Estado parcial legado** | Montar vínculo da proposta já gravado, célula ainda apontando para o vencido e uma vigência posterior válida. Pré-condição pela função real: juíza retorna `None`. Exigir que a repetição preserve cada vigência e explicite a pendência se a célula continuar divergente. Onde houver correção demonstrada e admissível, ela passa pela porta canônica da célula, com seu próprio registro de ato. Um `NO_OP` com `None` ou uma nova absorção derruba o RED. `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/colaboradores/services/vinculo.py:119`, `:254`, `:791`, `app/ponto/portas/celula.py:137` |
| **R5. Duas viradas e falha na primeira** | Fixar D1 e D2 do mesmo colaborador, mais uma linha independente. Fazer D1 falhar e repetir a lista. Exigir que a retomada de D1 preserve qualquer D2 já confirmada, com a saída indicando o que ficou pendente. Verificar separadamente a linha independente. A ordem atual é crescente e o laço segue depois de imprimir `RECUSADO`. `app/ponto/management/commands/censo_fase_12x36.py:339`, `:400`, `:425`, `app/colaboradores/services/vinculo.py:254`, `app/docs/PROMPTS.md:272` |
| **R6. Lavra barra a virada** | Cobrir TXT entregue e holerite publicado por pessoa. Exigir célula e gravado protegido intactos, com dia e autoridade do barrado visíveis na saída. A CLI recorta a mensagem atual em 120 caracteres. Peça a guarda real na fixture e confira a razão completa para o dia alvo. `app/folha/export.py:702`, `app/ponto/portas/celula.py:309`, `:421`, `app/colaboradores/services/vinculo.py:344`, `app/ponto/management/commands/censo_fase_12x36.py:428` |
| **R7. Edição humana, recusa de vigência e zero legítimo** | Três fixtures. Célula `editada` conserva seus campos. Vínculo sem vigência declarada devolve recusa motivada. Célula gerada já igual pode produzir zero alterações com leitura coerente da juíza. Um teste que trate todos os zeros como cura ou todos como exceção deve falhar. `app/ponto/portas/celula.py:140`, `:178`, `:317`, `:322`, `:427`, `app/escala/alimentacao.py:281` |
| **R8. Controles da juíza e da trilha** | Preservar R3/R4/R5 existentes para início, âncora e inativo que a juíza aceita. Em correção efetiva, verificar autor, motivo, antes/depois e carimbos no ato. A captura de falha de trilha e as capturas de re-julgamento e agendamento são sítios distintos da exceção em `executar_vinculo`. `app/escala/tests/test_cura_de_fase_virada_data.py:155`, `:175`, `:196`, `CLAUDE.md:26`, `app/ponto/portas/celula.py:330`, `:395`, `:413`, `:500`, `:516`, `app/colaboradores/services/vinculo.py:334` |

O RED principal deve falhar pela asserção esperada na base e voltar a falhar com o mutante que restaura a captura e a continuação. Em R1, usar criação de vínculo para que os dois sinais de `post_save` não façam uma segunda regeneração do passado. A matriz é de aceite para construção. Execução dos REDs com banco [nao verificado]. `app/docs/PROMPTS.md:3224`, `app/docs/PROMPTS.md:3225`, `app/escala/signals.py:54`, `app/escala/signals.py:111`.

## 6. Padrão nomeado

`padrao=celula soberana` é o alias registrado de **Single Source of Truth / Aggregate Root**. O vínculo explica qual cadastro deveria reger o dia. A porta efetiva a correção na célula e a juíza confirma o que o leitor pode afirmar. O P13 e a L-007 mantêm essa escrita na mesma casa. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:144`, `CLAUDE.md:126`, `app/escala/alimentacao.py:240`.

## 7. Arquivos candidatos × obras em voo

O recorte de construção indicado é `app/colaboradores/services/vinculo.py` para a falha, `app/ponto/management/commands/censo_fase_12x36.py` para a saída e a reentrada, e `app/escala/tests/test_cura_de_fase_virada_data.py` para a prova. `app/escala/signals.py` entra na revisão do caso de vínculo existente. A alteração desses arquivos é uma indicação de sítio, sujeita ao RED e à conferência dos diffs em voo. `app/colaboradores/services/vinculo.py:318`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `app/escala/signals.py:54`, `app/escala/signals.py:111`, `app/docs/PROMPTS.md:3575`.

| Voo | Arquivos reservados e cruzamento |
|---|---|
| **E4B** | `app/chamados/models.py`, `app/ponto/portas/celula.py`, `app/escala/services/cadastro_tipo.py`, `app/ponto/services/fechamento.py`. A cura chama a porta de célula. Se o RED exigir editar o escritor compartilhado, entra em série. O recálculo da regeneração já tem encaminhamento próprio na E4B. `app/docs/RELATO.md:5`, `:414`, `:415`, `:417`, `app/docs/PROMPTS.md:3575` |
| **REG** | `app/ponto/portas/regen_exportada.py` e `app/ponto/services/fechamento.py` no previsto da 09. O recorte da cura usa a regeneração 

[truncado em 20000 de 23408 caracteres]

## 06/12 13:00 · sessao 3734360e2e70 · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda de leitura em juliani | onde: app/docs/BACKLOG.md:2836
leis lidas: L-050/O44 (`app/docs/LEIS.md:91`, `app/docs/RELATO.md:8953`), L-092 (`app/docs/LEIS.md:125`), L-113 × DINHEIRO 2 (`app/docs/LEIS.md:155–156`), F1C4-3-EMISSORES (`app/docs/PROMPTS.md:1719`), RESPOSTAS-1711-1750 item 1 (`app/docs/PROMPTS.md:2489`, `app/docs/RELATO.md:5942`).

## Mapa curto

A ORDEM-VIVA-0612-1210 manda puxar o bloco estrutural depois das vagas nomeadas, e o RELATO registra o despacho de `vagas_c2`. A puxada específica de NASCE-EM-ENTREGUE em `vagas_c2` está [nao verificado] na árvore consultada. `app/docs/BACKLOG.md:1982` · `app/docs/RELATO.md:406`

A medição anterior encontrou **1.845 de 13.909 perguntas de fato** com o dia em competência entregue **na hora da consulta**. Eram 13.910 trilhas, com uma conversa, zero duplicadas e zero sem objeto. Das 1.845, 1.804 estavam atribuídas a `sistema:processar_cartorio`. O número ao nascer segue [nao verificado]. `app/docs/BACKLOG.md:2836` · `app/docs/RELATO.md:5923`

## Censo de escritores e leitores

| Superfície | Escritores e leitores |
|---|---|
| Nascimento e trilha | `abrir` e `abrir_conversa` convergem em `_nascer`. O reuso retorna antes da trilha. O INSERT novo emite `pergunta_emitida` via `registrar_log` → `core.observ.evento`. A tela de auditoria lê `LogAuditoria` e o selo verifica uma trilha para duas chamadas idênticas. `app/chamados/models.py:3273–3325,3509–3532` · `app/core/auditoria.py:17–26` · `app/core/observ.py:94–102,137–152` · `app/core/views.py:709–737` · `app/chamados/tests/test_porta_pergunta_identidade.py:162–176` |
| Entradas da porta | Quatro chamadas diretas de fato, duas em `disputa_emissao` e duas em `declaracao_texto`. Três de conversa, duas em `disputa_emissao` e uma em `acoes_disputa`. `app/chamados/services/disputa_emissao.py:448,453,851,1385` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` |
| Emissores a montante | Cartório, vigia de hora e consumidor de eventos chegam à fábrica da célula. Há também entradas pelas APIs de batida, triagem e foto retroativa. `reconciliar_chamados` aparece como ator na medida anterior e o comando na revisão consultada é um vigia de leitura. `app/ponto/management/commands/processar_cartorio.py:65` · `app/ponto/services/cartorio.py:1104,2173` · `app/ponto/services/vigia_de_hora.py:183–186` · `app/chamados/reconciliador.py:1545` · `app/chamados/services/fabrica_da_celula.py:288–301` · `app/api/views.py:775` · `app/api/views_core.py:767` · `app/ponto/services/triagem_batida.py:734` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` · `app/docs/RELATO.md:5923` · `app/chamados/management/commands/reconciliar_chamados.py:16–29` |
| Destino e consumo | A fábrica emite a pergunta ou escreve a Pauta DP pela porta de Pautas. `motivos_que_o_evento_deixou` lê o mesmo predicado e a mesma deduplicação. O contador de fio mudo ainda lê os motivos antes do desvio, divergência já registrada. O app e a tarefa do dia leem a vida da pergunta pelo C6. `app/chamados/services/fabrica_da_celula.py:210–245,251–285` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–119,181–189` · `app/docs/BACKLOG.md:2678` · `app/chamados/services/pergunta_no_app.py:45–79` · `app/chamados/services/tarefa_do_dia.py:671–688` |
| Exportação e guarda | A exportação web e a regeração usam `ExportacaoDominio.registrar`. A regeração invalida o anterior com trilha, preservando o registro. K6 lê a versão vigente por empresa e competência. A guarda de fechamento exige linha cadastrada e exportação vigente da mesma empresa. `app/folha/views.py:254–270` · `app/folha/management/commands/regerar_txt_dominio.py:121–129` · `app/folha/models.py:143–188` · `app/folha/export.py:661–699` · `app/ponto/services/fechamento.py:1826–1838` |

## Destino e decisão de fila

**DECIDIDO PELA LEI L-050/O44 e F1C4-3-EMISSORES.** `limbo_vai_a_pauta` manda **limbo com motivo e competência entregue** para a **Pauta DP**, com dia e motivo, antes de emitir pergunta ao colaborador. Dia de trabalho confirmado segue podendo perguntar. A L-113 permite que chamado nasça em competência já paga, e RESPOSTAS-1711-1750 põe a inserção da pergunta fora da cerca B2. `app/docs/RELATO.md:8953,5942` · `app/chamados/services/fabrica_da_celula.py:210–231,268–285` · `app/docs/LEIS.md:155`

A **L-092** dá destino à diferença do gravado protegido, com os dois números na Pauta DP. A **L-113 × DINHEIRO 2** limita essa proteção às competências com linha de guarda. Fora dela, vale o recálculo genérico, com preservação do TXT anterior, DIFF antes de ato de frota e aviso ao DP se os números mudarem. A fórmula **“exportada = Pauta DP”** se aplica ao limbo entregue e aos casos expressamente encaminhados, como o sinal C13. `app/docs/LEIS.md:125,155–156` · `app/chamados/services/fabrica_da_celula.py:210–231` · `app/ponto/services/par_relampago_na_lista.py:24–26`

**Perguntas de lei para esta volta: 0.** Pelo aval, `com_guarda + exportada_sem_guarda > 0` põe a investigação em **fila própria, fora da cerca**. A soma mede nascimentos em competência entregue. Para identificar quais eram limbo, seria preciso comprovar `trabalha=None` no ato, valor que a trilha de emissão não carimba. `app/docs/BACKLOG.md:2836` · `app/docs/PROMPTS.md:2489` · `app/chamados/models.py:3524–3528` · `app/chamados/services/fabrica_da_celula.py:223–231`

## Contrato de entrada

- **Fonte** — `LogAuditoria` com `acao='pergunta_emitida'` e `modelo='PerguntaDisputa'`. `criado_em` é o instante e `dia=` da descrição é o dia registrado na emissão. O dia da pergunta pode ser rechaveado depois. A competência é o mês e ano do fim de `janela_atual(dia, empresa)`. `app/core/models.py:295–307` · `app/chamados/models.py:3431–3459,3524–3528` · `app/chamados/services/vigia_fio.py:839–861`
- **Unidade** — Uma pergunta de fato por `objeto_id`, pela primeira trilha em ordem `(criado_em, pk)`. O emissor é o comando em `ator` ou o grupo `usuarios` quando há autoria humana. A ausência de autoria fica em `sem_atribuicao`. `app/chamados/models.py:2916–2924,3509–3532` · `app/core/observ.py:22–32,112–127`
- **Universo** — Tenant `juliani`, 30 dias em `[fim − 30 dias, fim)`, por horário da trilha. Para cada tripla `(empresa, mês, ano)`, a sonda escolhe o último TXT com `gerado_em < criado_em`, desempata por maior `pk` e **depois** testa a invalidação. Pelo literal “não invalidada antes”, igualdade em `invalidada_em` entra. Uma versão anterior substituída continua fora. `bin/sombra.sh:502–505` · `app/docs/BACKLOG.md:2836` · `app/folha/models.py:75–102,120–137,192–200` · `app/folha/export.py:669–699`
- **Exclusões e limites** — Conversas, duplicatas, alvos ausentes e casos sem dia ou identidade recuperável saem em contagens de controle. A trilha é parcial. A sonda usa **empresa e corte do cadastro disponível**, pois a emissão não os fotografa e ambos podem mudar. A classe `com_guarda` cruza a exportação histórica com a **linha da guarda nesta revisão**, que lista 09/2026. Sem TXT vigente no instante, a classe é `aberta`, mesmo quando a chave consta na guarda. `app/chamados/models.py:2916–2924,3524–3531` · `app/core/observ.py:128–152` · `app/colaboradores/views.py:545–549,1389–1390,1462–1484` · `app/ponto/services/par_relampago_na_lista.py:68–77` · `app/ponto/services/fechamento.py:38–52,1826–1838`

## Texto da sonda

Corpo para o Django shell já aberto no schema `juliani` com conexão de leitura. A saída padrão é a matriz CSV por emissor e classe. As exclusões vão para `stderr` em contagens agregadas. Ambos os fluxos omitem nomes, CPF e identificadores individuais. Execução no tenant e resultado histórico [nao verificado]. `bin/sombra.sh:502–505` · `bin/sonda_leitura.sh:223–240` · `app/core/observ.py:112–127`

```python
import csv
import re
import sys
from bisect import bisect_left
from collections import Counter, defaultdict
from datetime import date, timedelta
from operator import itemgetter
from types import SimpleNamespace

from django.db import connection
from django.db.models import OuterRef, Subquery
from django.utils import timezone

from chamados.models import PerguntaDisputa
from core.models import LogAuditoria
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.services.fechamento import GUARDA_COMPETENCIA

if connection.schema_name != "juliani":
    raise SystemExit("Abra o shell no schema juliani.")

fim = timezone.now()
inicio = fim - timedelta(days=30)
origem = LogAuditoria.objects.filter(acao="pergunta_emitida", modelo="PerguntaDisputa")
janela = origem.filter(criado_em__gte=inicio, criado_em__lt=fim)
primeiro_log = origem.filter(objeto_id=OuterRef("objeto_id")).order_by("criado_em", "pk")
logs = janela.annotate(primeiro_pk=Subquery(primeiro_log.values("pk")[:1]))
perguntas = {
    pk: (conversa, colab, empresa, corte)
    for pk, conversa, colab, empresa, corte in PerguntaDisputa.objects.filter(
        pk__in=janela.order_by().values("objeto_id")
    ).values_list(
        "pk", "conversa", "colaborador_id", "colaborador__empresa_id",
        "colaborador__empresa__dia_inicio_competencia",
    )
}

formato = re.compile(r"^HX-LOG-EMISSAO: colab=([0-9]+) motivo=.+? dia=(\d{4}-\d{2}-\d{2}) disputa=")
comando = re.compile(r"sistema:[a-z][a-z0-9_]*")
exclusoes = Counter()
chaves = set()
nascimentos = []
linhas = logs.order_by().values_list(
    "pk", "primeiro_pk", "objeto_id", "criado_em", "descricao", "ator", "usuario_id"
)

for pk, primeiro_pk, alvo, instante, descricao, ator, usuario in linhas.iterator(chunk_size=2000):
    if alvo is None:
        exclusoes["sem_objeto_id"] += 1
        continue
    if pk != primeiro_pk:
        exclusoes["trilha_duplicada"] += 1
        continue
    if alvo not in perguntas:
        exclusoes["alvo_ausente"] += 1
        continue
    conversa, colab, empresa, corte = perguntas[alvo]
    if conversa:
        exclusoes["conversa"] += 1
        continue
    marca = formato.match(descricao)
    if marca is None:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    try:
        dia = date.fromisoformat(marca[2])
    except ValueError:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    if colab != int(marca[1]) or empresa is None:
        exclusoes["sem_empresa_confirmavel"] += 1
        continue

    fim_comp = janela_atual(dia, SimpleNamespace(dia_inicio_competencia=corte))[1]
    chave = (empresa, fim_comp.month, fim_comp.year)
    emissor = "usuarios" if usuario is not None else "sem_atribuicao"
    if ator:
        emissor = ator if comando.fullmatch(ator) else "ator_fora_do_formato"
    chaves.add(chave)
    nascimentos.append((emissor, chave, instante))

historico = defaultdict(list)
exportacoes = ExportacaoDominio.objects.filter(
    empresa_id__in={empresa for empresa, mes, ano in chaves},
    mes__in={mes for empresa, mes, ano in chaves},
    ano__in={ano for empresa, mes, ano in chaves},
    gerado_em__lt=fim,
).order_by("gerado_em", "pk").values_list(
    "empresa_id", "mes", "ano", "gerado_em", "invalidada_em",
)
for empresa, mes, ano, gerado, invalidada in exportacoes.iterator(chunk_size=2000):
    if (empresa, mes, ano) in chaves:
        historico[empresa, mes, ano].append((gerado, invalidada))

classes = ("com_guarda", "exportada_sem_guarda", "aberta")
contagens = defaultdict(Counter)
for emissor, chave, instante in nascimentos:
    versoes = historico[chave]
    indice = bisect_left(versoes, instante, key=itemgetter(0)) - 1
    vigente = indice >= 0 and (versoes[indice][1] is None or versoes[indice][1] >= instante)
    classe = "aberta"
    if vigente:
        classe = "com_guarda" if chave[1:] in GUARDA_COMPETENCIA else "exportada_sem_guarda"
    contagens[emissor][classe] += 1

saida = csv.writer(sys.stdout)
saida.writerow(("emissor", *classes))
for emissor, contagem in sorted(contagens.items()):
    saida.writerow((emissor, *(contagem[classe] for classe in classes)))
print("trilhas_excluidas", dict(sorted(exclusoes.items())), file=sys.stderr)
```

## 06/12 12:59 · sessao ceb51f914cf0 · - · - · origem=Ronald (tmux)

- A falha está no ato composto. `_curar` usa `escala_vigente` sobre a data da virada e exige início e âncora iguais para declarar `NO_OP`. O carregador consulta a geradora nomeada na célula, e a juíza devolve `None` se essa vigência terminou antes da virada. A linha reentra no executor mesmo quando o juiz de cadastro devolve `acao='no_op'`. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:417), [servico_jornada.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/servico_jornada.py:46), [alimentacao.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/alimentacao.py:281), [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:119).
- A exceção de reescrita passada é engolida dentro do `atomic` externo. A guarda do futuro deixa a falha subir no mesmo `atomic`. Nos REDs, a falha técnica precisa aparecer na saída e preservar o estado inicial da unidade em falha. A primeira reaplicação que completa o ato é uma aplicação efetiva, e a próxima passagem da mesma linha é `NO_OP`. O aval exige cadastro, regeneração e rejulgamento, e o selo anterior só prova a repetição quando a célula já nomeia o vínculo correto. [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:170), [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:318), [PROMPTS.md](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/docs/PROMPTS.md:265), [test_cura_de_fase_virada_data.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/tests/test_cura_de_fase_virada_data.py:121).
- O censo de 16 chamadas diretas à regeneração e das quatro entradas do executor foi enviado à raiz com nomes e sítios. A leitura de fase tem dois consumidores imediatos do `None`: a montagem omite o dia, podendo omitir a linha inteira, e o executor da cura volta à porta. A geração diária também pula `None` e não resolve o defeito por varredura. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:157), [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:417), [gerar_celulas.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/gerar_celulas.py:319).
- A auditoria exige distinguir a trilha de banco do arquivo externo de reversão, escrito antes da tentativa. A guarda de lavra é um caso legal separado da exceção técnica, com prova histórica de células barradas pela porta ordinária e corrigidas pela porta própria. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:380), [RELATO-ARQUIVO.md](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/docs/RELATO-ARQUIVO.md:20776).

## 06/12 12:58 · sessao 032e2be761ae · - · - · origem=Ronald (tmux)

- **Escritor único da trilha.** `PerguntaDisputa.abrir` e `abrir_conversa` convergem em `_nascer`. A inserção real escreve `pergunta_emitida` com `objeto_id=p.pk`, `colab`, `motivo`, `dia`, `disputa` e `celula`. Reuso retorna antes do log. A auditoria usa `criado_em`, `ator` para comandos e `usuario_id` para autoria humana. A falha de auditoria pode deixar uma pergunta sem trilha. `app/chamados/models.py:3273,3291,3303,3322,3509,3517–3531`; `app/core/models.py:295–307`; `app/core/observ.py:22–32,94–102,112–127,137–152`.
- **Entradas diretas confirmadas via AST.** Quatro de fato, duas de geração e repasse e duas de declaração. Três de conversa, pela geração, âncora ausente e reabertura do admin. `app/chamados/services/disputa_emissao.py:448,453,851,1385`; `app/chamados/services/declaracao_texto.py:404,702`; `app/chamados/services/acoes_disputa.py:272`.
- **Emissores a montante.** `processar_cartorio` e `vigia_de_hora` passam pelo cartório e pela fábrica, e o consumidor de eventos também chama a fábrica. Entram ainda a triagem da batida, a foto retroativa, as APIs e o repasse de chamados órfãos. O ator histórico `reconciliar_chamados` consta no relato, enquanto o comando na árvore é vigia de leitura. `app/ponto/management/commands/processar_cartorio.py:65`; `app/ponto/services/vigia_de_hora.py:183–186`; `app/ponto/services/cartorio.py:1104,2173`; `app/chamados/reconciliador.py:1545`; `app/chamados/services/fabrica_da_celula.py:160–174,288–301`; `app/ponto/services/triagem_batida.py:734`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`; `app/api/views.py:775`; `app/api/views_core.py:767`; `app/chamados/services/disputa_emissao.py:1041,1167,1227,1258`; `app/docs/RELATO.md:5923`; `app/chamados/management/commands/reconciliar_chamados.py:16–29`.
- **Leitores.** Tela de auditoria filtra a trilha. Selo testa um log para duas chamadas idênticas. Fábrica e vigia leem fato, deduplicação e Pauta. C6, projeção do aplicativo e tarefa do dia leem o estado das perguntas. `app/core/views.py:709–737`; `app/chamados/tests/test_porta_pergunta_identidade.py:162–176`; `app/chamados/services/fabrica_da_celula.py:145–154,234–245,251–265`; `app/chamados/juizes.py:961,1669`; `app/chamados/services/pergunta_no_app.py:45–79`; `app/chamados/services/tarefa_do_dia.py:676–688`.
- **Contrato temporal.** Use o `dia` gravado na descrição, pois a pergunta pode ser rechaveada. Associe a janela pelo corte da empresa. Leia a exportação mais recente anterior a `criado_em`, com desempate por `pk`, e só então teste a invalidação. Filtrar a invalidação primeiro pode ressuscitar TXT substituído implicitamente. O cadastro atual é aproximação para empresa e corte alteráveis, e a trilha não carimba `trabalha`. `app/chamados/models.py:3431–3455,3526–3528`; `app/chamados/services/vigia_fio.py:839–861`; `app/folha/export.py:661–696`; `app/folha/models.py:192–225`; `app/colaboradores/views.py:521–549,1462–1483`.
- **Destino já decidido.** Limbo vai à Pauta DP e dia de trabalho segue cobrando pela L-050/O44. A inserção foi explicitamente deixada fora da cerca. L-092 e L-113 governam efeitos no gravado e no TXT, com precedência da L-113 fora da guarda. Contagem positiva nas duas classes exportadas aciona a obra de fila pelo registro, e a sonda ainda não mede quais eram limbo. `app/docs/RELATO.md:5942,8953`; `app/chamados/services/fabrica_da_celula.py:210–245`; `app/docs/LEIS.md:91,125,155–156`; `app/docs/BACKLOG.md:2836`.

## 06/12 12:58 · sessao 73918d78e07c · - · - · origem=Ronald (tmux)

**Fila e escopo.** A obra está registrada em `app/docs/BACKLOG.md:2838`. A ORDEM-VIVA-0612-1210 está no marcador e manda serializar arquivo em comum (`app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1982`, `app/docs/PROMPTS.md:3575`). O lançamento de `vagas_c2` consta em `app/docs/RELATO.md:406`. A colheita nominal da CURA e os diffs atuais das worktrees ficaram [nao verificado]. O formato da primeira linha consta em `.claude/skills/codex-e-agentes/SKILL.md:59`, o conteúdo do dossiê em `.claude/skills/fila-e-dossie/SKILL.md:32-34` e o campo de leis em `app/docs/PROMPTS.md:3454`.

**Cruzamentos.** A origem da falha é `app/colaboradores/services/vinculo.py:318-335` e a reentrada está em `app/ponto/management/commands/censo_fase_12x36.py:417-433`. O recorte de prova tem o teste existente `app/escala/tests/test_cura_de_fase_virada_data.py:121-153`. Se a cura alterar `app/ponto/portas/celula.py`, entra em série com E4B, que também ocupa `cadastro_tipo.py`, `fechamento.py` e `chamados/models.py` (`app/docs/RELATO.md:415-417`). REG reserva `fechamento.py` e `regen_exportada.py` (`app/docs/PROMPTS.md:3562`, `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:403`). EXP ocupa `ponto/turnos.py`, `ponto/selecao_periodo.py`, `core/views.py` e `ponto/views.py` (`app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:394`). BECO ocupa `cartorio.py` (`app/docs/RELATO.md:8`, `app/docs/RELATO.md:417`). O voo de INV e o cruzamento com FOLGA-TRAB estão registrados (`app/docs/RELATO.md:406`, `app/docs/RELATO.md:417`), mas o arquivo `cartorio.py` no diff de INV ficou [nao verificado].

**Uso medido.** A execução real registrada em `app/docs/RELATO.md:5818` atingiu 4 colaboradores, 76 células e 32 chamados encerrados. O cron chama só `--lavrar` (`app/config/crons.py:638`). Executei também o juiz puro do código atual, extraído em memória, com seis entradas sintéticas. Geradora vencida ou ausente da carga deu `None`. Geradora nova deu o novo vínculo. Ausência de célula ou de carimbo permitiu o fallback. Geradora inativa com vigência na data respondeu por ela (`app/escala/alimentacao.py:240-298`). A frequência atual de falhas em produção ficou [nao verificado].

**REDs adversariais.** A ação declarada `no_op` no julgamento continua fazendo escritas no executor quando atravessa essa borda. Provar que a repetição legada com célula velha e vigência posterior preserva os vínculos campo a campo e não leva a uma nova absorção (`app/colaboradores/services/vinculo.py:119-125`, `app/colaboradores/services/vinculo.py:197-258`, `app/colaboradores/services/vinculo.py:260-301`). A execução ordena segmentos por data e, após `RECUSADO`, segue. Provar com duas viradas do mesmo colaborador que uma falha da primeira nunca leva a desfazer a segunda em nova passagem (`app/ponto/management/commands/censo_fase_12x36.py:400-433`, `app/docs/PROMPTS.md:265`, `app/docs/PROMPTS.md:272`). O executor já tem `atomic` externo. Existe prova de rollback na falha do futuro, e falta o RED equivalente do passado (`app/colaboradores/services/vinculo.py:170-175`, `app/colaboradores/services/vinculo.py:318-343`, `app/ponto/tests/test_cadastro_futuro_c3.py:104-126`). Guardas de célula humana e dia lavrado merecem controles próprios. O barrado retorna intervalo e autoridade e a CLI trunca a mensagem em 120 caracteres (`app/ponto/portas/celula.py:140-154`, `app/ponto/portas/celula.py:309-336`, `app/ponto/portas/celula.py:421-426`, `app/colaboradores/services/vinculo.py:344-345`, `app/ponto/management/commands/censo_fase_12x36.py:428-430`).

**Leis e padrão.** `celula soberana` é o alias registrado mais aderente (`app/docs/GLOSSARIO.md:11`). A exceção formal, a autoridade do DNA e P13 constam em `CLAUDE.md:125-132`. A exigência de autor, antes/depois e motivo está em `CLAUDE.md:26-28`. `FAMILIA-FASE-12x36` já determina escritor, regeneração, re-julgamento, trilha, reversão e repetir = `no_op` (`app/docs/PROMPTS.md:265`). A atomicidade e a retomada do mesmo ato são decisões técnicas sustentadas por essas leis. O filtro para perguntas de lei está em `CLAUDE.md:174-184`.

## 06/12 12:57 · sessao 3cc4b89110ed · - · - · origem=Ronald (tmux)

A reconstrução temporal do K6 usa a exportação da mesma `(empresa_id, mes, ano)` mais recente entre as que têm `gerado_em < LogAuditoria.criado_em`, com desempate pelo maior `pk`. Verifique `invalidada_em` somente depois de escolher essa versão, para preservar a regra que impede uma versão anterior de voltar a valer. Pelo literal “não invalidada antes”, `invalidada_em == criado_em` entra. `app/folha/models.py:75–102`, `app/folha/models.py:120–137`, `app/folha/models.py:192–200`, `app/folha/export.py:662–699`.

A competência vem do mês e ano do fim de `janela_atual(dia, empresa)`. O dia registrado no nascimento aparece na descrição da trilha, e o `data_evento` atual pode ter sido rechaveado. Exclua conversas pela flag, pois elas também podem carregar dia. `app/ponto/janelas.py:48–75`, `app/chamados/models.py:3442–3459`, `app/chamados/models.py:3514–3532`, `app/chamados/models.py:2916–2924`, `app/chamados/services/fio.py:2132–2156`.

A trilha não captura a empresa nem seu dia de corte. Empresa do colaborador e corte podem mudar no cadastro. `HistoricoVinculo` guarda posto e datas, sem capturar esses dois valores. A sonda pode reconstruir o estado da exportação no instante da trilha sob o cadastro disponível, com essa ressalva explícita. `app/chamados/models.py:3524–3528`, `app/colaboradores/models.py:46`, `app/colaboradores/models.py:321`, `app/colaboradores/models.py:548–584`, `app/colaboradores/views.py:545–549`, `app/colaboradores/views.py:1461–1484`.

A classe guardada exige exportação da mesma empresa e linha em `GUARDA_COMPETENCIA`. A revisão lista somente 09/2026, com indicação de início em 23/10; a antiga linha de 10/2026 saiu e, segundo o código, nunca agiu. `app/ponto/services/fechamento.py:27–52`, `app/ponto/services/fechamento.py:1826–1838`.

A exportação web registra cada nova geração. O apply de regeração usa o mesmo escritor e invalida a versão anterior e seus dados de substituição, preservando a evidência. `app/folha/views.py:254–270`, `app/folha/models.py:143–188`, `app/folha/management/commands/regerar_txt_dominio.py:121–129`.

O padrão de shell `tenant_command shell --schema=juliani` aceita texto por stdin. O wrapper `bin/sonda_leitura.sh` em si regrava arquivo de credenciais, provisiona role, cria temporário e anexa log. Para a entrega textual sem arquivos, use o shell no schema já provisionado com uma conexão de leitura. `bin/sombra.sh:502–505`, `bin/sonda_leitura.sh:115–143`, `bin/sonda_leitura.sh:215–218`, `bin/sonda_leitura.sh:235–250`.

## 06/12 12:57 · sessao 5045c488657d · - · - · origem=Ronald (tmux)

O aval RESPOSTAS-1711-1750 item 1 já fixa a decisão operacional. Medida histórica positiva entra em fila própria, fora da cerca. A medição anterior documenta 1.845 de 13.909 por estado atual. A ordem vigente e o lançamento de `vagas_c2` estão documentados. A puxada específica fornecida pelo usuário está [nao verificado] no recorte. `app/docs/BACKLOG.md:2836`, `app/docs/PROMPTS.md:2489`, `app/docs/PROMPTS.md:3575`, `app/docs/RELATO.md:406`, `app/docs/RELATO.md:5923`.

**Zero perguntas de lei.** A L-113 permite nascer em competência paga. Para a classe específica, o aval F1C4-3-EMISSORES interpretado pela L-050/O44 dá ao limbo com motivo e competência entregue o destino Pauta DP, com dia e motivo. Dia de trabalho confirmado continua a perguntar. A L-092 regula a diferença no gravado, e a consolidação L-113 × DINHEIRO 2 aplica a proteção do gravado às exportadas com guarda. Fora da guarda, exportada recalcula pela via genérica, conserva o TXT anterior e avisa o DP com os dois números quando houver alteração. A fórmula “exportada = Pauta DP” também é expressa para o sinal C13. `app/docs/LEIS.md:91`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:1719`, `app/docs/RELATO.md:8953`, `app/chamados/services/fabrica_da_celula.py:210`, `app/chamados/services/fabrica_da_celula.py:223`, `app/ponto/services/par_relampago_na_lista.py:24`, `CLAUDE.md:174`.

O escritor é `perguntar_pela_celula`, inclusive pelo lote C20. A Pauta sai pela porta `pautas.services.escrever`. `motivos_que_o_evento_deixou` lê o mesmo predicado e dedup. O contador de fio mudo lê motivos crus, divergência já registrada. `app/chamados/services/fabrica_da_celula.py:214`, `app/chamados/services/fabrica_da_celula.py:234`, `app/chamados/services/fabrica_da_celula.py:251`, `app/chamados/services/fabrica_da_celula.py:268`, `app/chamados/services/fabrica_da_celula.py:288`, `app/chamados/management/commands/disparar_perguntas_competencia.py:110`, `app/docs/BACKLOG.md:2678`.

Na sonda, use o `dia` da descrição, pois `data_evento` pode ser rechaveada. A trilha parcial e sem retrato de empresa ou corte sustenta a ressalva de usar a empresa/corte cadastrados conforme a composição do escritor. Antes de testar invalidação, selecione o TXT mais recente estritamente anterior à trilha, com desempate por PK. Isso reproduz a escolha de K6 e evita ressuscitar TXT antigo quando o último foi revogado. Cruze apenas a classe exportada com o cadastro atual da `GUARDA_COMPETENCIA`, cuja única linha é 09/2026. `app/chamados/models.py:3521`, `app/chamados/services/fio.py:1068`, `app/core/observ.py:94`, `app/chamados/services/fabrica_da_celula.py:230`, `app/chamados/services/vigia_fio.py:839`, `app/folha/models.py:120`, `app/folha/export.py:661`, `app/folha/export.py:693`, `app/ponto/services/fechamento.py:38`.

## 06/12 12:55 · sessao 0b340c528331 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado 2 | proximo: Code conferir os vizinhos e certificar a suite e os RED, com revisão final do opus | onde: app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), L-020, L-099, L-113, L-123, L-126 e L-128 (`app/docs/LEIS.md:71`, `:122`, `:155`, `:144`, `:147`, `:150`), RED-CERTO e cortes E4B (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`, `:3559`, `:3572`).

### Três curas da c44

- **C5 — 60 testes passaram.** Antes, faltavam `invalidar_mensal_da_frota` e `Counter`, e o extrator falhava com `ValueError: malformed node or string` ao resolver o `ContextVar`. O teste agora fornece os `ContextVar`, usa o escopo real de invalidação, extrai a medição da sobra do cartório e executa os callbacks de pós-commit em memória. `app/chamados/tests/e4_apoio.py:75` · `app/ponto/tests/test_e4b_c5_sem_banco.py:51`, `:968`, `:1206`, `:1221`.
- **Razão C15n — 11 testes passaram.** Antes, `AttributeError: 'list' object has no attribute 'order_by'` interrompia a regeneração e deixava o carimbo de novembro preenchido. O dublê agora usa a `Query` que implementa a ordenação. A asserção continua exigindo novembro e dezembro invalidados, janeiro preservado e nenhuma lavra mensal no pós-commit. `app/escala/services/cadastro_tipo.py:343` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:191` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:341`, `:381`.
- **Encerramento CDP — 8 cenários passaram em V8 com transporte simulado.** Antes, seis expiravam com `Chromium sem medição concluída` e o caso de erro com recarga devolvia `frameId=undefined, loaderId=?`. O dublê agora entrega sessão, frame, loader e contexto e verifica uma única chamada a `kill`. Os sete cenários do selo vizinho de interceptação também passaram em V8. `app/core/tests/test_smoke_feriado_encerramento.py:33`, `:83`, `:111`, `:117` · `app/core/tests/test_smoke_chromium_interceptacao.py:135`.

### Mutantes em memória

- Forçar `recalculo_no_outbox=False` deixou **um evento em vez de dois**. Antecipar a emissão à lavra entregou o carimbo anterior no primeiro evento. Remover a guarda do callback agendou um mensal paralelo. Remover os filtros de cobrança e decisão humana fez o cartório julgar, respectivamente, a folga sem cobrança e o dia já decidido. `app/ponto/portas/celula.py:367`, `:399`, `:525`, `:595` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1290`, `:1300`, `:1303`, `:1511`.
- Suprimir `dias_frota.update(_tocadas)` manteve o carimbo de novembro preenchido e derrubou a asserção da Razão. `app/ponto/portas/celula.py:505` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:381`.
- Reavaliar dentro do lote CDP devolveu `motivo=None` nos dois modos. Remover a guarda de `conclui` chamou `kill` duas vezes. Os dois mutantes derrubaram as asserções do selo. `app/core/tests/smoke_feriado_chromium.js:38`, `:125` · `app/core/tests/test_smoke_feriado_encerramento.py:83`, `:117`.

### Achados vizinhos reproduzidos

- **Razão C7.** `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` e `test_fato_novo_rejulga_antes_do_horizonte_pela_v4` falham no import de `anexar_nota_de_lastro` pelo dublê. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148`, `:157` · `app/ponto/services/cartorio.py:1571`.
- **Censo S4.** `test_toda_chamada_do_recalculo_esta_no_censo_declarado` acusa a chamada do consumidor do outbox fora do censo. `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:119` · `app/chamados/reconciliador.py:1648`.

A varredura Python encontrou também bloqueios de importação do Django. A rodada nativa do selo CDP parou por ausência de `node`. Suite inteira, banco, Node/Chromium reais e efeito em produção **[nao verificado]**. `app/chamados/models.py:7` · `app/ponto/services/fechamento.py:14` · `app/core/tests/test_smoke_feriado_encerramento.py:103`.

## 06/12 12:44 · sessao 732c594e2021 · ORDEM-VIVA-0612-1210 · leitura · origem=Code

RESUMO: achado 2 | proximo: NASCE-EM-ENTREGUE, CURA-DE-FASE-NO-OP-APOS-FALHA | onde: app/docs/BACKLOG.md:2836  
leis lidas: L-002, L-050, L-092, L-113 e L-117 (app/docs/LEIS.md:60, :91, :125, :155 e :138). Aval vigente em app/docs/PROMPTS.md:3575 e regra de dossiê em .claude/skills/fila-e-dossie/SKILL.md:32.

Retomei na linha seguinte a `[nome]-NA-IMPRESSAO`, última obra citada na colheita de `vagas_c1`. Usei o registro do RELATO para fixar o ponto de retomada. O `vagas_c1/r.md` original e os diffs integrais das árvores em voo ficaram [nao verificado]. (app/docs/RELATO.md:411, app/docs/BACKLOG.md:2826)

1. **`NASCE-EM-ENTREGUE`** — **censo Codex**, `travada por: nada` para a leitura. Medir a situação da competência no instante de `pergunta_emitida`, por emissor. A célula aponta a sonda anterior e o cruzamento temporal. As fontes são a trilha em `app/core/models.py:307` e os carimbos de geração e invalidação em `app/folha/models.py:80` e `app/folha/models.py:96`. O passo é uma sonda de leitura, com zero arquivos de produto a editar. O emissor em `app/chamados/models.py:3526`, em comum com a E4B, serve de referência para a trilha. (app/docs/BACKLOG.md:2836, app/docs/RELATO.md:5915, app/docs/RELATO.md:5917, app/docs/RELATO.md:411)
2. **`CURA-DE-FASE-NO-OP-APOS-FALHA`** — **dossiê Codex**, `travada por: nada` para o dossiê. É MÃO ÚNICA pelo escopo de regeneração de célula. A célula cita `alimentacao.py:269` e `vinculo.py:328`. Na cópia lida, a juíza usa a geradora em `app/escala/alimentacao.py:281` e devolve `None` por vigência incompatível em `app/escala/alimentacao.py:294`. A falha na regeneração do passado é capturada em `app/colaboradores/services/vinculo.py:334`. Esses dois caminhos são distintos dos arquivos em voo identificados. O dossiê deve fechar a lista de arquivos antes do construtor. A existência prévia de `logs/CURA-DE-FASE-NO-OP-APOS-FALHA/DOSSIE/` ficou [nao verificado]. (app/docs/BACKLOG.md:2838, CLAUDE.md:154, .claude/skills/fila-e-dossie/SKILL.md:34, app/docs/RELATO.md:392, :404, :405, :409, :414 e app/docs/PROMPTS.md:3570)

**Puladas nesta passada**

- `PRONTO-CHEGA-A-FROTA` — registro de critério de pronto, com contador no marco da [nome]. (app/docs/BACKLOG.md:2827)
- `SONDA-CHEGA-A-FROTA` — sonda de sombra em fila própria. (app/docs/BACKLOG.md:2828)
- `DECLARADO-X-GRAVADO` — esta ocorrência é o complemento de sondagem da DXG. (app/docs/BACKLOG.md:2829)
- `BATIDA-DEDUP` — sonda em fila própria. (app/docs/BACKLOG.md:2830)
- `AUDITORIA-ESPURIAS-FECHA` — complemento de leitura com item já despachado. (app/docs/BACKLOG.md:2831)
- `ORDEM-VIVA-1811-MANHA` — aval de fila anterior. (app/docs/BACKLOG.md:2832, :8)
- `RESPOSTAS-DE-LEI-1811-1010` — registro de aval e complementos em curso. (app/docs/BACKLOG.md:2833)
- `CURA-DE-FASE` — pousada. (app/docs/BACKLOG.md:2834, app/docs/RELATO.md:5880)
- `C6-PROJECAO-X-QVIVAS-ATO` — registro de desenho. Os dois leitores estão em arquivos da E4B, `app/chamados/juizes.py:1542` e `app/chamados/models.py:4004`. (app/docs/BACKLOG.md:2835, app/docs/RELATO.md:411)
- `E4C-COMBOIOS-LEITURA` — fechada. (app/docs/BACKLOG.md:2837)

Os dois nomes abertos pela passada anterior ficam `travada por: lei`: `ATELA-PERGUNTA-PROPRIA-SEM-PAR` (app/docs/RELATO.md:2) e `FERIADO-L097-HERANCA-D1` (app/docs/RELATO.md:1).

## 06/12 12:44 · sessao 9b02d8fd6ea0 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado 3 | proximo: Code conferir os selos vizinhos e certificar a suite e os RED | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1158  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), L-020, L-099, L-113, L-123, L-126 e L-128 (`app/docs/LEIS.md:71`, `:122`, `:155`, `:144`, `:147`, `:150`), cortes E4B de despacho e recálculo (`app/docs/PROMPTS.md:3559`, `:3572`).

### Fusão por arquivo

- **`app/core/tests/smoke_feriado_chromium.js`**. A E4B identifica a recarga pelo documento, loader e contexto e trata a interceptação auxiliar cancelada. O main mantém o encerramento único e a captura de erros dos dois pipes, inclusive no modo sem recarga. A decisão de sucesso espera o lote inteiro para que um erro de CDP no mesmo lote prevaleça. `app/core/tests/smoke_feriado_chromium.js:38`, `:52`, `:90`, `:107`, `:129`.
- **`app/core/tests/test_medida_turno_do_par.py`**. Ficaram a renomeação para `_espelho_do_mes`, o registro de `resumo_abertos_do_periodo` e as remoções do main. A E4B acrescenta `impedimento_csf` à classificação. `app/core/tests/test_medida_turno_do_par.py:355`, `:455`, `:467`.
- **`app/escala/services/cadastro_tipo.py`**. A consulta dos vínculos ativos ganhou a ordem da E4B por `colaborador_id, pk`, que ordena a aquisição das travas. O main mantém a invalidação mensal por competência tocada e o suplemento de futuras. A chamada da frota conserva `recalculo=False`. `app/escala/services/cadastro_tipo.py:342`, `:350`, `:363`.
- **`app/ponto/portas/celula.py` — regeneração e entrega.** A E4B calcula `tem_cobranca`, adquire a trava antes da escrita e lavra a folga cobrada antes de emitir seu evento. A limpeza futura conserva a regra de DNA do main. A edição humana publica a folga no mesmo `atomic`. O pré-filtro `competencia_do_dia_entregue` fica fora da emissão, com o veto nominal decidido pelo fechamento. `app/ponto/portas/celula.py:264`, `:299`, `:367`, `:399`, `:751` · `app/ponto/services/fechamento.py:1564`.
- **`app/ponto/portas/celula.py` — lavra e mensal.** A E4B acrescenta `lavra_csf`, `VIA_HUMANA`, `recalculo_no_outbox` e `_emitir_pedido_recalculo`. O pedido usa `competencia_do_fato`, a mesma autoridade do agendamento do main e do consumidor. A fusão preserva a invalidação de frota, `pautas_dp` e os efeitos de pós-commit do main. Quando há pedido durável, o julgamento, a limpeza da futura e o callback de reavaliação deixam o mensal a cargo do outbox. `app/ponto/portas/celula.py:109`, `:463`, `:528`, `:595`, `:971`, `:1086`, `:1120`, `:1234`, `:1359` · `app/chamados/reconciliador.py:1647`.
- **`app/ponto/services/fechamento.py`**. A assinatura reúne `pedido_regen` da E4B e os parâmetros de Pauta DP do main. O pedido fornece o motivo à publicação quando a chamada não passa outro motivo. O veto ordinário conserva `evento_kw` e o veto da regen registra o pedido e seu autor com `evento(ACAO_BARRADO_GUARDA, ..., estrito=True)`. Permanecem o juiz da sobra, a publicação da Pauta DP, a restauração e a serialização do main. `app/ponto/services/fechamento.py:626`, `:715`, `:1242`, `:1521`, `:1550`, `:1564`, `:1623`, `:2123`.
- **`app/ponto/tests/test_os6_lastro_sem_banco.py`**. A extração da E4B acha a lavra pela chamada AST a `cel.lavrar_veredito` e fornece os insumos de CSF. O dublê mantém `incluir_razoes=True` do main. `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `:33`.
- **`app/ponto/tests/test_os6_turno_aberto_saida.py`**. Entraram a consulta em memória, os dublês de CSF e a extração das dependências do reconciliador da E4B. O cartório mantém `Counter` e a razão da sobra do main, e a batida mantém o dublê do agendamento mensal. `app/ponto/tests/test_os6_turno_aberto_saida.py:57`, `:265`, `:289`, `:302`, `:341`, `:393`, `:509`.

### Quem mais lê

- **E4B.** O reconciliador consome o pedido e chama o mensal. O cartório envia `cobranca_da_folga` pela porta do modelo. C42 cobre recálculo após o `atomic`, veto nominal e rollback. C5 cobre lavra antes da entrega, presença de cobrança e decisão humana. `app/chamados/reconciliador.py:1634` · `app/ponto/services/cartorio.py:2014` · `app/escala/models.py:1832` · `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87`, `:99`, `:125` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1259`, `:1277`, `:1297`, `:1487`.
- **Cadastro e Razão da Sobra.** Wizard, execução do vínculo e foto de folgas chegam à regeneração. Os testes de Razão exercitam a invalidação da frota, o mensal por evento, o veto e o desconto da sobra. `app/escala/views_wizard.py:108` · `app/colaboradores/services/vinculo.py:918` · `app/escala/folgas.py:308` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:251`, `:310`, `:320` · `app/ponto/tests/test_razao_sobra_fechamento.py:115`, `:147`, `:156`.
- **OS6-BOTAO-DO-DIA e UI-RESCISAO.** O OS6 lê a retenção e os acusadores da ata. A Rescisão usa o mesmo driver Chromium sem URL de recarga e lê o saldo do fechamento gravado. `app/folha/export.py:1408`, `:1441` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:193` · `app/folha/tests/test_os6_botao_do_dia_c6.py:37` · `app/core/tests/test_smoke_clique_rescisao.py:98`, `:133` · `app/folha/services/rescisao.py:71`.
- **Smokes e medição.** Os testes de feriado, interceptação e encerramento usam o driver. O registro de medição aponta para as autoridades de espelho e impedimento de CSF. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561` · `app/core/tests/test_smoke_chromium_interceptacao.py:135` · `app/core/tests/test_smoke_feriado_encerramento.py:80` · `app/api/views.py:1313` · `app/ponto/services/espelho.py:375` · `app/ponto/supra_juiz.py:607`.

### Verificação e RED

- `py_compile` passou nos seis Python, com a escrita de bytecode interceptada. A rodada de `unittest` sem banco passou em 74 testes, incluindo OS6, Razão da Sobra no fechamento, E4B C12e e cadastro futuro. A medição em memória passou em 43 testes. `app/ponto/tests/test_os6_lastro_sem_banco.py:17` · `app/ponto/tests/test_os6_turno_aberto_saida.py:112` · `app/ponto/tests/test_razao_sobra_fechamento.py:125` · `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20` · `app/ponto/tests/test_cadastro_futuro_c5.py:42` · `app/core/tests/test_medida_turno_do_par.py:39`.
- **Mutantes observados em memória.** Forçar `recalculo_no_outbox=False` deixou a entrega com um evento em vez de dois no C5, com o dublê adaptado só em memória. Retirar a supressão no callback ou no save fez o mensal paralelo voltar a ser agendado. Trocar `estrito=True` por `False` engoliu a falha injetada na trilha. Remover a escrita de `chamados_acusadores` perdeu os IDs 41 e 42. Retirar `impedimento_csf` falhou na comparação da medida. Retirar `order_by` devolveu a ordem de entrada. Na simulação V8, ignorar o tratamento do auxiliar cancelado devolveu a foto antiga com erro, e reavaliar dentro do lote deixou escapar o erro de CDP. `app/ponto/tests/test_e4b_c5_sem_banco.py:1279` · `app/ponto/portas/celula.py:595`, `:1120` · `app/ponto/services/fechamento.py:1564` · `app/ponto/tests/test_os6_lastro_sem_banco.py:46` · `app/core/tests/test_medida_turno_do_par.py:653` · `app/escala/services/cadastro_tipo.py:343` · `app/core/tests/smoke_feriado_chromium.js:90`, `:125`.
- **Três achados fora dos sete.** O C5 sem adaptação falha nos dublês de frota, cartório e `ContextVar`. O teste de invalidação da Razão devolve uma lista onde a consulta real aceita `order_by`; a asserção do carimbo falhou. O dublê CDP de encerramento do main omite sessão, frame, loader e contexto e, na simulação, expirou esperando a medição. `app/ponto/tests/test_e4b_c5_sem_banco.py:1158`, `:1234`, `:1487` · `app/chamados/tests/e4_apoio.py:75` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:340`, `:380` · `app/core/tests/test_smoke_feriado_encerramento.py:29`, `:50`, `:91`.
- A execução do C42 com banco, a suite inteira, os smokes em Node/Chromium e o efeito em produção ficam **[nao verificado]**. Para o RED do C42, os mutantes propostos ao Code são suprimir o pedido durável, trocar a trilha nominal por `evento_kw`, retirar `tem_cobranca` do gate ou mover o INSERT para `on_commit`. `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87`, `:99`, `:125`.

## 06/12 12:42 · sessao f4bfa495c4ae · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: verde | proximo: Code certifica a suíte e o RED, opus verifica | onde: app/ponto/portas/regen_exportada.py:87  
leis lidas: LEI-AKITA 5, 7, 9 e 11 (`CLAUDE.md:22`, `:26`, `:31`, `:35`), L-092, L-113, L-126 e L-128 (`app/docs/LEIS.md:125`, `:155`, `:147`, `:150`).

### Recomposição por bloco

- **MAIN — comparação do gravado.** `campos_do_gravado_que_mudaram` continua sendo o único comparador de campos persistidos na regeneração. A mesma lista alimenta a trilha e o retorno. `_diferente` permanece para os leitores que comparam pago e devido com tolerância. `app/ponto/portas/regen_exportada.py:87`, `:287`, `:303`, `:313`, `app/pautas/services.py:120`.
- **REGEN — restauro exato.** `restaurar_previsto_exato` conserva a recusa sem snapshot, a projeção do hash em `dry` e a gravação do snapshot sob trava antes de chamar o escritor do fechamento. O `update` literal está no dono. O hash do gravado e `RegenRecusada` também permanecem na porta. `app/ponto/portas/regen_exportada.py:52`, `:62`, `:111`, `:142`, `:170`, `:173`, `:177`, `app/ponto/services/fechamento.py:1622`.
- **Fusão — `regenerar_em_exportada`.** A assinatura do MAIN ficou com `pauta_dp_propria=False` e repassa o argumento ao fechamento, como exige a chamada do passivo com `True`. As duas operações usam `_validar_ato` para conferir colaborador, staff e motivo. Só o bloco conflitante desse arquivo foi editado. O formato de `r.md` está nesta resposta. `app/ponto/portas/regen_exportada.py:87`, `:93`, `:131`, `:186`, `:207`, `:275`, `app/chamados/services/passivo_validado.py:509`.

### Quem mais lê

- **Restauro exato:** o comando chama a porta, e o escritor confere a identidade da função chamadora. Os testes chamam a mesma operação em memória e via ORM. `app/ponto/management/commands/regen_previsto_exato.py:67`, `app/ponto/services/fechamento.py:1619`, `app/ponto/tests/test_regen_previsto_exato.py:163`, `app/ponto/tests/test_regen_previsto_exato_orm.py:56`.
- **Regeneração e comparação:** passivo validado chama a regeneração. Fechamento e folgas leem o comparador, também coberto pelos testes da razão da sobra e de folgas sem banco. `app/chamados/services/passivo_validado.py:509`, `app/ponto/services/fechamento.py:618`, `app/escala/folgas.py:848`, `app/ponto/tests/test_razao_sobra_fechamento.py:75`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:87`. A chamada da porta também é exercitada em `app/ponto/tests/test_regen_em_exportada.py:59` e `app/ponto/tests/test_semselo5_regen_pelo_vinculo_do_dia.py:61`.
- **Hash do gravado:** os dois testes E4C-F5 usam o hash para conferir a preservação do fechamento exportado. Há também leitores nas pautas, no comando de retificação e nos testes de grade, reversão e folgas. `app/chamados/tests/test_e4c_f5_c4_red.py:1249`, `app/chamados/tests/test_e4c_f5_instante_c1.py:280`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111`, `app/ponto/management/commands/aplicar_col900.py:74`, `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:127`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:150`, `app/escala/tests/test_folga_alcanca_o_dia.py:279`.
- **INVENTARIO:** os quatro módulos da bateria chegam ao fechamento por recálculo ou leitura, sem chamadas diretas à porta. O selo do gerador lê a bateria de etiquetas e verifica a publicação. `app/folha/tests/_inventario_bateria.py:9`, `app/ponto/tests/test_inventario_escala.py:161`, `app/ponto/tests/test_inventario_ausencia.py:84`, `app/folha/tests/test_inventario_folha.py:90`, `app/folha/tests/test_inventario_competencia.py:105`, `bin/tests/test_grade_fonte_em_dados.py:836`, `bin/tests/test_inventario_gerador.sh:6`.

### Verificação local

O `py_compile` acusou `SyntaxError` no marcador da linha 190 antes da edição e retornou `0` após a fusão, com a escrita do bytecode interceptada em memória. A busca em `app/` e `bin/` encontrou **zero marcadores**. Passaram **28 testes existentes sem banco**. `app/ponto/portas/regen_exportada.py:186`, `app/ponto/tests/test_regen_previsto_exato.py:1`, `app/ponto/tests/test_razao_sobra_fechamento.py:1`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:87`.

Os quatro mutantes em memória falharam por asserção. Nenhum arquivo de teste foi acrescentado. `app/ponto/portas/regen_exportada.py:142`, `:173`, `:177`, `:275`, `:287`.

- Retirar o repasse de `pauta_dp_propria` fez o recálculo perder o `True` enviado pelo chamador. `app/ponto/portas/regen_exportada.py:275`.
- Voltar à comparação por tolerância fez desaparecer uma alteração persistida de `0,01`. `app/ponto/portas/regen_exportada.py:287`.
- Tornar o snapshot opcional eliminou a recusa esperada no apply. `app/ponto/tests/test_regen_previsto_exato.py:327`.
- Retirar a chamada ao escritor deixou o carimbo anterior no lugar do alvo. `app/ponto/tests/test_regen_previsto_exato.py:190`.

ORM, suíte integral e certificação Code/opus [nao verificado]. [nao verificado]

## 06/12 12:40 · sessao 24f84ffd0071 · - · - · origem=Ronald (tmux)

Recompus os três arquivos atribuídos.

- `core/tests/smoke_feriado_chromium.js:38-126,129-218` combina a identificação do documento recarregado da E4B com o encerramento único e o tratamento de erros do main. A decisão de sucesso ocorre após a leitura do lote inteiro. A simulação em V8 reproduziu os sete cenários E4B. Remover o tratamento do auxiliar cancelado devolveu a foto antiga. Reavaliar a cada quadro suprimiu um erro CDP recebido no mesmo lote. Execução via Node [nao verificado]. Leitores em `core/tests/test_smoke_chromium_interceptacao.py:135-179`, `core/tests/test_smoke_feriado_encerramento.py:80-100`, `core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-575` e `core/tests/test_smoke_clique_rescisao.py:133`.
- `core/tests/test_medida_turno_do_par.py:355,455,467` preserva o registro do main e acrescenta `impedimento_csf`. Os 43 testes passaram em memória pelo procedimento de `core/tests/test_medida_turno_do_par.py:39-94`. Retirar apenas a entrada de `impedimento_csf` produziu RED na comparação de `core/tests/test_medida_turno_do_par.py:653`.
- `escala/services/cadastro_tipo.py:342-355` combina a ordem de trava da E4B com a invalidação mensal da frota do main. A prova em memória observou a ordem `(2, 4), (2, 8), (3, 1)`. Retirar `order_by` devolveu a ordem de entrada. Leitores em `escala/views_wizard.py:108`, `ponto/tests/test_cadastro_futuro_c3.py:50`, `ponto/tests/test_e4b_c5_sem_banco.py:998-1002` e `ponto/tests/test_razao_sobra_c15n_sem_banco.py:320,371-381`.

A simulação de encerramento do main omite a sessão e os eventos que identificam o documento recarregado. A simulação de frota do main devolve uma lista no ponto em que a consulta real aplica `order_by`. São incompatibilidades nos testes fora dos sete arquivos autorizados. `core/tests/test_smoke_feriado_encerramento.py:29-37,50-57`, `ponto/tests/test_razao_sobra_c15n_sem_banco.py:338-340`.

## 06/12 12:39 · sessao 49743e0930df · - · - · origem=Ronald (tmux)

Recompus os dois testes OS6. Lastro localiza a lavra pela chamada AST e combina os dados de CSF da E4B com `incluir_razoes` do main. Saída incorpora os dublês de CSF e a extração do reconciliador, preservando a razão da sobra e o agendamento mensal da batida. [test_os6_lastro_sem_banco.py:23] [test_os6_turno_aberto_saida.py:289] [test_os6_turno_aberto_saida.py:341] [test_os6_turno_aberto_saida.py:393] [nao verificado]

Os 11 testes OS6 passaram em `unittest` sem banco. No mutante em memória, suprimir a escrita de `chamados_acusadores` produziu a falha esperada pela ausência dos IDs 41 e 42. [ponto/services/cartorio.py:2013] [test_os6_lastro_sem_banco.py:46] [nao verificado]

A rodada final dos vizinhos passou em RAZAO-DA-SOBRA fechamento, OS6 fio e botão e E4B conversa C12e. O C5 registrou 5 falhas e 24 erros nos dublês de frota, `Counter` e `ContextVar`. O arquivo fica fora dos sete autorizados. [ponto/tests/test_razao_sobra_fechamento.py:115] [folha/tests/test_os6_fio_unico_sem_banco.py:193] [folha/tests/test_os6_botao_do_dia.py:111] [ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20] [ponto/tests/test_e4b_c5_sem_banco.py:1205] [ponto/tests/test_e4b_c5_sem_banco.py:1234] [ponto/tests/test_e4b_c5_sem_banco.py:1487] [nao verificado]

## 06/12 12:38 · sessao 4d638f3a3b04 · - · - · origem=Ronald (tmux)

Fundi `pedido_regen` com os parâmetros de Pauta DP do main e mantive a trilha ordinária no mesmo bloco do veto. O pedido durável usa a trilha nominal estrita da E4B. [fechamento.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/services/fechamento.py:626) · [veto](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/services/fechamento.py:1535)

Os quatro testes sem banco de Razão da Sobra passaram. Em sonda em memória, a falha de `LogAuditoria.create` propagou com `estrito=True`. O mutante `estrito=False` falhou na expectativa com `RuntimeError not raised`. [test_razao_sobra_fechamento.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/tests/test_razao_sobra_fechamento.py:125) · [observ.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/core/observ.py:94) [nao verificado]

O vizinho C5 falha antes de exercer a regra nos dois subcasos de frota. Seu dublê da porta omite `invalidar_mensal_da_frota`, chamada que veio do main. [test_e4b_c5_sem_banco.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/tests/test_e4b_c5_sem_banco.py:1158) · [cadastro_tipo.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/escala/services/cadastro_tipo.py:338)

## 06/12 12:33 · sessao fc2f49097321 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · censo · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a pergunta de desenho (2) na vez da obra | onde: app/docs/RELATO.md:3427
leis lidas: app/docs/LEIS.md:60,65,71,95,117,122,125,128,129,138,145,149,151,155 | app/docs/CORTES.md:403,638,649 | app/docs/PROMPTS.md:158,1184,2872,2905,2908,2940 | app/docs/RELATO.md:3405,3413,3416,3427,3468 | .claude/skills/crons-e-tabuleiro/SKILL.md:11 | CLAUDE.md:174

## 1. Mapa curto

**Hoje, na árvore disponível**, quando já existe chamado elegível de um dia só com batida sem par, `criar_disputa_a_partir_de_chamados_orfaos` pode reaproveitar ou abrir uma disputa e emitir a pergunta genérica S84b. A via por ata exige chamado `batida_ausente` de dia passado com marcos tipados. O resto segue à via genérica, que agrupa por entrada de origem ou usa a data do contexto quando não encontra origem. Ambas as saídas consultam `classificar_falta` e passam pela porta `PerguntaDisputa.abrir`. [app/chamados/services/disputa_emissao.py:736](app/chamados/services/disputa_emissao.py:736) · [app/chamados/services/disputa_emissao.py:1100](app/chamados/services/disputa_emissao.py:1100) · [app/chamados/services/disputa_emissao.py:1180](app/chamados/services/disputa_emissao.py:1180) · [app/chamados/services/disputa_emissao.py:1194](app/chamados/services/disputa_emissao.py:1194) · [app/chamados/services/disputa_emissao.py:1239](app/chamados/services/disputa_emissao.py:1239)

- **Só entrada (E)**, quando o classificador confirma falta: `orfao_14h`, “Confirme o horário da saída no dia {data}”. **Só saída (S)**: `saida_sem_entrada`, “Confirme o horário da entrada no dia {data}”. Em ambos, `tipo_resposta='hora'`, data em `DD/MM/AAAA` e opções **Falta** e **Atestado** no S84b. Havendo marcos apagados elegíveis na ata, o mesmo questionário pode ganhar perguntas complementares. [app/escala/servico_jornada.py:448](app/escala/servico_jornada.py:448) · [app/chamados/models.py:4296](app/chamados/models.py:4296) · [app/chamados/models.py:4456](app/chamados/models.py:4456) · [app/chamados/services/disputa_emissao.py:837](app/chamados/services/disputa_emissao.py:837) · [app/chamados/services/disputa_emissao.py:887](app/chamados/services/disputa_emissao.py:887)
- **Só sem par, todas as lâmpadas acesas e sem chamado anterior** é o caso que distingue a obra. O corte histórico manda o emissor do chamado ganhar o marco **batida sem par** e reter o dia com chamado. Na árvore disponível, o ramo `FURO_PARCIAL` só chama o emissor quando `_marcos_do_furo_parcial` devolve um marco apagado nomeável. Com todas acesas, esse ramo fica sem emissão. Um `turno_aberto` já vivo ainda pode alimentar o S84b. [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/RELATO.md:3468](app/docs/RELATO.md:3468) · [app/ponto/services/cartorio.py:1929](app/ponto/services/cartorio.py:1929) · [app/ponto/services/cartorio.py:2054](app/ponto/services/cartorio.py:2054) · [app/chamados/models.py:4396](app/chamados/models.py:4396)

**Contrato de entrada.** Unidade `colaborador × dia do turno`. Fontes: batidas do pareador, vínculo e ata do dia, e chamado de destino. O S84b filtra elegibilidade, lista do admin, ausência e duplicidade. No fallback exige data e base real. Com escala vigente e ata ausente, o caminho se abstém. A V2C registrou historicamente 19 dias sem par, 16 com chamado vivo. Frequência atual, identidade Git do snapshot com `d572473908214d690b8a25c77c10759a3452769d` e teor integral do `verif_v2`: [nao verificado]. [app/chamados/services/disputa_emissao.py:761](app/chamados/services/disputa_emissao.py:761) · [app/chamados/services/disputa_emissao.py:823](app/chamados/services/disputa_emissao.py:823) · [app/chamados/services/disputa_emissao.py:901](app/chamados/services/disputa_emissao.py:901) · [app/chamados/services/disputa_emissao.py:1059](app/chamados/services/disputa_emissao.py:1059) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427)

## 2. Censo de escritores e leitores

### Escritores

| Caminho | Escrita e entrada verificadas |
|---|---|
| **Chamado do dia** | Cartório chama `detectar_ausencias._abrir_chamado`, que abre `batida_ausente` pela porta `ChamadoColaborador.abrir`. O detector também chega ao mesmo escritor por execução própria. `processar_alertas_turno` abre `turno_aberto`, `processar_alertas_avancados` cria `turno_aberto_24h`, e `emitir_turno_aberto_retroativo` tem entrada avulsa para o último. `reemitir_chamado_do_dia` pode abrir e reatar o chamado quando já existe pergunta viva e as guardas permitem. [app/ponto/services/cartorio.py:1902](app/ponto/services/cartorio.py:1902) · [app/ponto/services/cartorio.py:1939](app/ponto/services/cartorio.py:1939) · [app/ponto/management/commands/detectar_ausencias.py:440](app/ponto/management/commands/detectar_ausencias.py:440) · [app/ponto/management/commands/detectar_ausencias.py:694](app/ponto/management/commands/detectar_ausencias.py:694) · [app/ponto/management/commands/processar_alertas_turno.py:324](app/ponto/management/commands/processar_alertas_turno.py:324) · [app/ponto/management/commands/processar_alertas_avancados.py:120](app/ponto/management/commands/processar_alertas_avancados.py:120) · [app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151](app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151) · [app/chamados/reconciliador.py:903](app/chamados/reconciliador.py:903) · [app/chamados/reconciliador.py:1052](app/chamados/reconciliador.py:1052) |
| **Pergunta S84b e chamado-pai** | Seis chamadores diretos do repasse: detector de ausências, alerta crítico, alerta avançado, **Cobrar este dia**, ação do painel **iniciar disputa de órfãos** e comando de passivo `--apply`. O repasse cria o pai `disputa_supervisao_manual` quando precisa de disputa nova. `_criar_pergunta_se_couber` passa motivo, texto, dia e destino à porta de nascimento. A identidade datada é `(colaborador, motivo, dia do turno)`. [app/ponto/management/commands/detectar_ausencias.py:803](app/ponto/management/commands/detectar_ausencias.py:803) · [app/ponto/management/commands/processar_alertas_turno.py:385](app/ponto/management/commands/processar_alertas_turno.py:385) · [app/ponto/management/commands/processar_alertas_avancados.py:159](app/ponto/management/commands/processar_alertas_avancados.py:159) · [app/chamados/services/cobrar_dia.py:49](app/chamados/services/cobrar_dia.py:49) · [app/chamados/services/acoes_disputa.py:229](app/chamados/services/acoes_disputa.py:229) · [app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:19](app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:19) · [app/chamados/services/pergunta_no_app.py:289](app/chamados/services/pergunta_no_app.py:289) · [app/chamados/services/disputa_emissao.py:1117](app/chamados/services/disputa_emissao.py:1117) · [app/chamados/services/disputa_emissao.py:851](app/chamados/services/disputa_emissao.py:851) · [app/chamados/models.py:3273](app/chamados/models.py:3273) |
| **Outras entradas para perguntas de hora do mesmo dia** | O julgamento e o consumidor de eventos chamam a fábrica da célula, que emite motivos de marcos apagados e vencidos. Os kernels de batida API e a triagem PWA podem abrir a disputa por anomalia de batida. Declaração do colaborador e aplicação pelo admin podem criar a pergunta do marco ao registrar a resposta. `disparar_perguntas_competencia` é vigia. [app/ponto/services/cartorio.py:1088](app/ponto/services/cartorio.py:1088) · [app/chamados/reconciliador.py:1545](app/chamados/reconciliador.py:1545) · [app/chamados/services/fabrica_da_celula.py:52](app/chamados/services/fabrica_da_celula.py:52) · [app/chamados/services/fabrica_da_celula.py:160](app/chamados/services/fabrica_da_celula.py:160) · [app/api/views.py:765](app/api/views.py:765) · [app/api/views_core.py:757](app/api/views_core.py:757) · [app/ponto/services/triagem_batida.py:726](app/ponto/services/triagem_batida.py:726) · [app/chamados/services/declaracao_texto.py:388](app/chamados/services/declaracao_texto.py:388) · [app/chamados/services/declaracao_texto.py:695](app/chamados/services/declaracao_texto.py:695) · [app/chamados/management/commands/disparar_perguntas_competencia.py:209](app/chamados/management/commands/disparar_perguntas_competencia.py:209) |

### Leitores

| Superfície | O que lê e publica |
|---|---|
| **A-TELA** | Calendário e gaveta leem pergunta por colaborador e dia, com vitalidade C6. **Resolver dia** usa pergunta aberta ou último recurso, dia passado e status D4. O cartão F1A ainda exige `hora`, pergunta datada de fato e motivo em `MARCO_DA_PERGUNTA`. A palavra da grade vem de `dia_decidido.do_dia`, que também recebe insumos de turno e de aberto. [app/colaboradores/services/calendario.py:96](app/colaboradores/services/calendario.py:96) · [app/colaboradores/services/calendario.py:589](app/colaboradores/services/calendario.py:589) · [app/colaboradores/services/calendario.py:828](app/colaboradores/services/calendario.py:828) · [app/colaboradores/services/calendario.py:900](app/colaboradores/services/calendario.py:900) · [app/colaboradores/services/drawer.py:110](app/colaboradores/services/drawer.py:110) |
| **App** | O questionário de pendências e os cartões de chamados v2 leem a pergunta gravada e publicam motivo, texto, tipo e opções. Pendente é a pergunta viva sem resposta em disputa aberta. As demais vivas vão ao histórico, que também tem a via de fechamento pelo Resolver. Os badges leem essa projeção. [app/chamados/services/pergunta_no_app.py:45](app/chamados/services/pergunta_no_app.py:45) · [app/chamados/services/pergunta_no_app.py:70](app/chamados/services/pergunta_no_app.py:70) · [app/api/views.py:1139](app/api/views.py:1139) · [app/api/views.py:2487](app/api/views.py:2487) · [app/api/views.py:2544](app/api/views.py:2544) · [app/api/views.py:2558](app/api/views.py:2558) · [app/api/views_core.py:307](app/api/views_core.py:307) |
| **Painel de chamados / DP** | A fila seleciona chamados. O detalhe e o modal do fio leem perguntas pelo destino ou pelo chamado-pai, aplicam a regra de vitalidade e apresentam o texto gravado. O painel operacional de presença lê o status do turno. [app/chamados/views.py:722](app/chamados/views.py:722) · [app/chamados/services/painel.py:96](app/chamados/services/painel.py:96) · [app/chamados/services/acoes_chamado.py:337](app/chamados/services/acoes_chamado.py:337) · [app/chamados/services/fio.py:323](app/chamados/services/fio.py:323) · [app/templates/chamados/partials/modal_fio.html:159](app/templates/chamados/partials/modal_fio.html:159) · [app/core/services/painel_op.py:313](app/core/services/painel_op.py:313) |
| **Folha** | Exportação lê veredito e protestos da célula. Retidos leem dono e ação publicados pela tarefa do dia. A prévia lê `PerguntaDisputa` por colaborador e data para indicar resposta, pergunta viva ou falta de material. Essa linha da prévia exige lâmpada apagada com hora. [app/folha/export.py:1298](app/folha/export.py:1298) · [app/folha/export.py:1364](app/folha/export.py:1364) · [app/folha/fora_da_folha.py:61](app/folha/fora_da_folha.py:61) · [app/folha/previa.py:63](app/folha/previa.py:63) · [app/folha/previa.py:84](app/folha/previa.py:84) · [app/folha/previa.py:139](app/folha/previa.py:139) |

## 3. Leis herdadas e cortes da A-TELA

- **Fonte e fronteiras.** Célula soberana e lâmpada 4a dão o fato. Chamado, pergunta, tela e folha o leem. A jornada pertence ao dia de início. A palavra **Sem turno pareado** da L-102 vale no universo definido por ela, enquanto a L-103 fixa zero declarado no fechamento. [app/docs/LEIS.md:71](app/docs/LEIS.md:71) · [app/docs/LEIS.md:95](app/docs/LEIS.md:95) · [app/docs/LEIS.md:117](app/docs/LEIS.md:117) · [app/docs/LEIS.md:128](app/docs/LEIS.md:128) · [app/docs/LEIS.md:129](app/docs/LEIS.md:129)
- **A-TELA, corte de fundo e item 10.** Em dia fechado, E sem par com marcos acesos ou S órfã com realizado positivo acusa `FURO_PARCIAL` no recorte do corte. Dia já cheio segue o juiz das espúrias. Texto, status e botão seguem a lavra D4. O item 10 aprovou o marco **batida sem par** no escritor do chamado e retenção com chamado. A entrega depois ganhou o corte de relavrar sem o sinal sem par e encaminhar o caso de exportada à Pauta DP, com o gravado protegido. [app/docs/CORTES.md:649](app/docs/CORTES.md:649) · [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/PROMPTS.md:2940](app/docs/PROMPTS.md:2940)
- **V2C e verif_v2.** O item 1 passou pela porta existente de renascimento. A revisão nomeou `premissa_regularizada` para os dois casos que já tinham `turno_aberto` vivo. O item 2 registrou a pergunta própria **sem vez**. O relato agrupa os itens 5 e 7 do verificador no mesmo achado aberto da via genérica. A “regra 0” citada no backlog é o corte de ordem de 24/11 sobre dois pousos de produto. [app/docs/RELATO.md:3405](app/docs/RELATO.md:3405) · [app/docs/RELATO.md:3410](app/docs/RELATO.md:3410) · [app/docs/RELATO.md:3413](app/docs/RELATO.md:3413) · [app/docs/RELATO.md:3416](app/docs/RELATO.md:3416) · [app/chamados/models.py:1416](app/chamados/models.py:1416) · [app/docs/BACKLOG.md:2237](app/docs/BACKLOG.md:2237)

## 4. Matriz de transições — REDs em texto

| RED e estado inicial | Pergunta emitida hoje | Resultado exigível pela lei |
|---|---|---|
| **RED 1.** Dia de trabalho encerrado, só E, chamado genérico elegível | S84b pede **saída**, `orfao_14h`, `hora`. | O furo que a lavra acusa tem canal vivo. A suficiência da pergunta genérica depende da pergunta de lei abaixo. [app/escala/servico_jornada.py:467](app/escala/servico_jornada.py:467) · [app/chamados/services/disputa_emissao.py:1222](app/chamados/services/disputa_emissao.py:1222) · [app/docs/PROMPTS.md:158](app/docs/PROMPTS.md:158) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427) |
| **RED 2.** Dia de trabalho encerrado, só S, chamado elegível sem entrada de origem | O fallback pede **entrada**, `saida_sem_entrada`, `hora`, se a data, a base e as guardas permitirem. | O canal acompanha o fato do dia. A pergunta própria segue em aberto também neste caso. [app/chamados/services/materializacao.py:408](app/chamados/services/materializacao.py:408) · [app/chamados/services/disputa_emissao.py:1239](app/chamados/services/disputa_emissao.py:1239) · [app/escala/servico_jornada.py:465](app/escala/servico_jornada.py:465) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427) |
| **RED 3.** Dia aberto à cobrança, só sem par, todas as lâmpadas acesas, sem canal anterior | O ramo de emissão por `FURO_PARCIAL` fica sem marco nomeável. A fábrica da célula também fica sem motivo de marco apagado. | Aplicado o corte do item 10 ao caso, o dia retém com chamado pelo escritor existente. O RED do chamado já tem critério. O RED da pergunta própria aguarda a decisão. [app/ponto/services/cartorio.py:1929](app/ponto/services/cartorio.py:1929) · [app/ponto/services/cartorio.py:2054](app/ponto/services/cartorio.py:2054) · [app/chamados/services/fabrica_da_celula.py:52](app/chamados/services/fabrica_da_celula.py:52) · [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/RELATO.md:3468](app/docs/RELATO.md:3468) |
| **RED 4.** Dia passado com sem par **e** marco apagado tipado no chamado | Via por ata pergunta pelo marco apagado. A rota genérica também pode complementar marcos quando couber. | Conservar a cobrança do marco real e sua identidade. O caso de controle falha se uma pergunta já devida pelo marco desaparecer. [app/chamados/services/disputa_emissao.py:736](app/chamados/services/disputa_emissao.py:736) · [app/chamados/services/disputa_emissao.py:1180](app/chamados/services/disputa_emissao.py:1180) · [app/chamados/models.py:3273](app/chamados/models.py:3273) · [app/docs/LEIS.md:95](app/docs/LEIS.md:95) |
| **RED 5.** Repassar o mesmo episódio vivo, inclusive com chamado antigo já resolvido por premissa regularizada | O repasse usa deduplicação. A porta pode recusar o renascimento do chamado antigo. | Preservar o canal válido existente. O RED acusa uma segunda pergunta do mesmo fato ou reabertura indevida do chamado antigo nos casos V2C. [app/chamados/services/disputa_emissao.py:1100](app/chamados/services/disputa_emissao.py:1100) · [app/chamados/services/disputa_emissao.py:1427](app/chamados/services/disputa_emissao.py:1427) · [app/chamados/models.py:1416](app/chamados/models.py:1416) · [app/docs/RELATO.md:3410](app/docs/RELATO.md:3410) |
| **RED 6.** Turno ainda em curso, pareado na virada, folga ou ausência que cobre todo o dia | O classificador genérico cala nas guardas correspondentes. Marcos vencidos de outras classes seguem a própria via. | Zero cobrança S84b sem premissa. No controle de jornada já cheia com sobra, o destino é o juiz das espúrias. [app/escala/servico_jornada.py:308](app/escala/servico_jornada.py:308) · [app/escala/servico_jornada.py:347](app/escala/servico_jornada.py:347) · [app/escala/servico_jornada.py:362](app/escala/servico_jornada.py:362) · [app/chamados/services/fabrica_da_celula.py:35](app/chamados/services/fabrica_da_celula.py:35) · [app/docs/CORTES.md:649](app/docs/CORTES.md:649) |
| **RED 7.** A competência muda para entregue ou há diferença em exportada | S84b usa suas guardas usuais, inclusive o juiz de vitalidade e tranca. | Na A-TELA, a entrega por si só dispara relavra sem o sinal sem par. Em exportada, diferença tem destino na Pauta DP e a versão guardada fica íntegra. [app/chamados/services/disputa_emissao.py:1417](app/chamados/services/disputa_emissao.py:1417) · [app/docs/PROMPTS.md:2940](app/docs/PROMPTS.md:2940) · [app/docs/LEIS.md:125](app/docs/LEIS.md:125) · [app/docs/LEIS.md:155](app/docs/LEIS.md:155) |

Execução dos REDs: [nao verificado].

## 5. Padrão e classificação da mão

**`Single Writer Principle` — juiz único / escritor único.** A porta datada `PerguntaDisputa.abrir` já concentra a identidade e o nascimento. A autoridade do fato do dia é a **célula soberana / fonte única**. [app/docs/GLOSSARIO.md:11](app/docs/GLOSSARIO.md:11) · [app/docs/GLOSSARIO.md:12](app/docs/GLOSSARIO.md:12) · [app/chamados/models.py:3273](app/chamados/models.py:3273)

Rodei `bin/mao_unica.py` com caminhos explícitos. `disputa_emissao.py` + `catalogo/perguntas.py` + `chamados/models.py` deu **mão dupla**. `ponto/services/cartorio.py` deu **mão única**. Usei o emissor S84b como recorte mínimo para comparar as raias. A classificação sobre o diff real da obra segue [nao verificado]. [bin/mao_unica.py:199](bin/mao_unica.py:199) · [bin/mao_unica.py:220](bin/mao_unica.py:220) · [bin/mao_unica.py:281](bin/mao_unica.py:281)

## 6. Arquivos × obras em voo

| Obra | Cruza? |
|---|---|
| **E4B (`fb2114e3a`)** | **Sem interseção no recorte mínimo** com os quatro caminhos informados. **Cruza** se a obra tocar `chamados/models.py` ou `chamados/juizes.py`. O RELATO identifica a árvore. A lista integral de arquivos dessa árvore e das demais obras em voo está [nao verificado]. [app/docs/RELATO.md:495](app/docs/RELATO.md:495) · [app/chamados/services/disputa_emissao.py:9](app/chamados/services/disputa_emissao.py:9) · [app/chamados/services/disputa_emissao.py:851](app/chamados/services/disputa_emissao.py:851) |
| **EXPIRACAO** | **Sem interseção nominal** com `ponto/turnos.py`, `core/views.py` e `ponto/views.py` no recorte mínimo. Há dependência funcional de `ponto/turnos.py` para o episódio e a data. [app/docs/PROMPTS.md:3570](app/docs/PROMPTS.md:3570) · [app/docs/RELATO.md:390](app/docs/RELATO.md:390) · [app/chamados/services/materializacao.py:389](app/chamados/services/materializacao.py:389) |
| **BECO** | **Sem interseção nominal** no emissor S84b. **Cruza em `ponto/services/cartorio.py`** se a obra alcançar a emissão do chamado do RED 3. O S84b já consulta a guarda de lista do admin do cartório. [app/docs/PROMPTS.md:3570](app/docs/PROMPTS.md:3570) · [app/chamados/services/disputa_emissao.py:930](app/chamados/services/disputa_emissao.py:930) · [app/ponto/services/cartorio.py:1939](app/ponto/services/cartorio.py:1939) |
| **INVENTARIO-GERADOR** | **Sem cruzamento identificado** no recorte mínimo. Os caminhos documentados são publicação por `bin/relato.sh` e bateri

[truncado em 20000 de 22935 caracteres]

## 06/12 12:33 · sessao 3e0aadafd7ec · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar qual corte rege o par de D+1 feriado herdado por D comum | onde: app/docs/PROMPTS.md:3187
leis lidas: L-097, L-085, L-086, L-092, L-110, L-113 e L-117 (`app/docs/LEIS.md:115`, `:117`, `:118`, `:125`, `:136`, `:155–156`, `:138`), FERIADO-L097-MOTOR, HERANCA-D1 v2, RECUSA, GUARDA, FERIADO-C1 (`app/docs/PROMPTS.md:3176`, `:3187`, `:3251`, `:3302–3303`, `:2956`), PAR-PELO-TURNO-V2 e RAMO2-LEI-A (`app/docs/CORTES.md:644`, `:657`), cortes de 04/12 (`app/docs/PROMPTS.md:3462`, `:3474`, `:3481`), 12x36/CCT e intermitente (`app/docs/TICKETS.md:388–389`, `app/docs/BACKLOG.md:1742`, `:2448`).

### 1. Pouso e mapa atual [nao verificado]

**FERIADO-L097-MOTOR está na `main`.** O histórico remoto confirma o merge `b81fa076e`. O BACKLOG e o RELATO registram deploy em 29/11 às 21:01 e deixam a prova de frota pós-recálculo da 10 como incompleta. O `git log` local e a ancestralidade do hash exato `d572473908214d690b8a25c77c10759a3452769d` ficaram [nao verificado]. `app/docs/BACKLOG.md:2295`, `app/docs/RELATO.md:19630`. [Commit de pouso](https://github.com/26031963/hasner-ponto/commit/b81fa076e21ae096b04f196469acd031fc2e5c04) · [Comparação com a main](https://github.com/26031963/hasner-ponto/compare/b81fa076e21ae096b04f196469acd031fc2e5c04...main)

**O motor hoje herda a data da jornada.** O laço parte do `data_turno` do juiz, indexado pelo instante da entrada, ou cai na data civil quando falta essa resposta. Com saída anterior real e `0 <= vão <= 6 h`, o par seguinte assume a data anterior, salvo cobertura confirmada pela geometria do partido ou virada de vínculo confirmada pelos dois juízos. O laço passa `data_jornada` ao cálculo, à consulta de folga e à guarda de dia sem previsto. Publica o mesmo dia em `ResultadoMes.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:987–998`, `:2630–2692`, `:2707–2745`, `:3011–3014`.

**Quando só D+1 é feriado e o par cai em D comum, o caminho atual julga D comum.** A guarda de dia sem previsto lê feriado e decisão em D e publica a pendência em D. A janela de pontas com marcos tem outra entrada de data já existente, `_dia_do_turno_do_par`, que lê a geometria do turno. `particionar_ft` lê o dia publicado e o vínculo da fatia. Os endereços atuais da obra são laço `:2660–2691`, carregador `:1569–1592`, guarda e pendência `:1620–1675`, janela com marcos `:1719` e `:1825–1837`, partição `:398–455`. `app/ponto/motor_calculo_v2.py:1039–1054`, `:1569–1675`, `:1719`, `:1825–1837`, `app/ponto/calculador/regras.py:398–455`.

**Alcance verificável.** `turno_cruza_meia_noite(hi, hf)` exige os dois marcos e testa `hf <= hi`. A fábrica usa a geometria para encaminhar contínuos noturnos, e a herança roda na base comum. A folga *por causa do feriado* é prevista para `6x1`, `5x2` e `semanal` com `trabalha_em_feriado=False`. Há casos no código para `6x1` noturno e para geometria comercial, partida e `12x36`. A empresa entra pelo vínculo, pelo corte da competência e pela vigência da janela HE. O BACKLOG registra impacto do **pouso anterior** na empresa 2. Empresas, escalas e volume efetivamente atingidos pelo caso **D+1 herdado** ficam [nao verificado]. `app/escala/servico_jornada.py:104–111`, `app/escala/models.py:26–34`, `:1384–1406`, `app/ponto/motor_calculo_v2.py:1549–1567`, `:2660–2691`, `:3950–3996`, `app/ponto/tests/test_ramo2_heranca_vao.py:123–149`, `:466`, `app/docs/BACKLOG.md:2295–2296`.

### 2. Censo dos escritores e leitores

| Camada | Escritor ou fonte | Leitores |
|---|---|---|
| Cadastro e célula | `Feriado` fornece as datas. A porta de vínculo grava `trabalha_em_feriado`. Geração, regeneração e edição da célula gravam `trabalha` e DNA. O motivo da folga vem do vínculo e do calendário. `app/core/models.py:5`, `app/core/signals.py:28–40`, `app/colaboradores/services/vinculo.py:872`, `app/ponto/portas/celula.py:137`, `:318–331`, `:683–686`, `:945–1000`, `app/escala/models.py:1384–1406`. | `feriados_do_colab`, `eh_dia_trabalho`, precedência do dia, motor e partição FT. `app/core/feriados.py:135–166`, `app/escala/models.py:1080–1107`, `app/ponto/precedencia.py:372–413`, `app/ponto/motor_calculo_v2.py:2729–2745`, `app/ponto/calculador/regras.py:406–431`. |
| Motor e calculador | Motor grava data, `folga_trabalhada`, minutos de dobra e pendência. Fechamento compõe os mapas das fatias. O calculador de período também zera ou reatribui o campo em sua reapuração. `app/ponto/motor_calculo_v2.py:1655–1675`, `:1995–2012`, `:2741–2778`, `:3011–3014`, `app/ponto/services/fechamento.py:418–438`, `app/ponto/calculador/periodo.py:791–796`, `:867`. | `particionar_ft`, `segmentos_do_motor`, rubricas do oráculo, espelho, API e porta do export leem o mapa, os minutos ou a pendência. `app/ponto/calculador/regras.py:398–455`, `app/ponto/calculador/alimentacao.py:87–140`, `:370–409`, `:537–552`, `app/ponto/services/espelho.py:347–352`, `:432–435`, `app/api/views.py:1463`, `app/folha/porta_export.py:346–359`. |
| Folha e lavras | `recalcular_fechamento_mes` escreve `FechamentoMensal`; `lavrar` escreve `DiaPago`, inclusive `horas_extras_100_feriado` e `detalhe['folga_feriado_min']`. `app/ponto/services/fechamento.py:1188–1201`, `:1381–1389`, `:1423–1437`, `app/ponto/services/dia_pago.py:198–207`, `:261–274`, `:394–395`. | Espelho e calendário leem a lavra do dia. Cartão lê lavra ou mensal; ranking e API de ranking leem o recorte do mensal. `app/ponto/services/espelho.py:819–831`, `app/colaboradores/services/calendario.py:779–784`, `app/relatorios/cartao_pela_celula.py:61–89`, `:146–170`, `app/folha/services/ranking_he.py:150`, `:228`, `app/api/views_mensageria.py:1624–1637`. |
| TXT e holerite | TXT traduz o mensal em eventos, inclusive `hora_extra_feriado_diurna`, e registra o arquivo pela porta `ExportacaoDominio.registrar`. Holerite grava o PDF importado. `app/folha/export.py:388–397`, `:437–457`, `:817–843`, `app/folha/views.py:231–267`, `app/folha/models.py:174`, `app/holerite/motor.py:390`, `:483`. | Prévia e validação usam os eventos do TXT. Portal e app entregam o holerite armazenado. Para a célula, a publicação do holerite também sinaliza competência fechada. `app/folha/export.py:1016–1018`, `:1110–1118`, `app/holerite/views.py:1393`, `:1455`, `:1510`, `app/api/views.py:1180–1214`, `app/folha/export.py:706–730`. |
| Telas, PDF e Gestão HE | Espelho monta a classe, o feriado civil e a pendência publicada pelo motor. Calendário monta seu indicador civil a partir do calendário da pessoa. A porta HE grava a decisão e o serviço publica o retrato. `app/ponto/services/espelho.py:747–755`, `:874`, `app/colaboradores/services/calendario.py:460–461`, `:808–809`, `:874–883`, `app/ponto/portas/he.py:178`, `:228`, `app/ponto/services/he_pendente_lavrado.py:223`. | Espelho HTML, calendário, PDF, Gestão HE e portão de export. O PDF distingue HE100 de feriado no resumo e feriado civil na linha do dia. `app/templates/ponto/espelho.html:202–206`, `:297–298`, `app/templates/colaboradores/partials/_calendario_grade.html:97–108`, `app/relatorios/pdf_espelho.py:438–443`, `:556`, `app/ponto/views.py:786–801`, `:904–926`, `app/ponto/services/he_pendente_lavrado.py:311`, `app/folha/porta_export.py:556`, `:894`. |

### 3. Leis herdadas e contrato de entrada

- **Pertencimento, rubrica e autorização.** L-085 atribui a jornada ao início. L-086 remete a dobra de feriado ao ciclo e ao dia de início. L-097 mantém a folga comum pendente e libera o feriado elegível pelo ciclo. Consulta vazia de `DecisaoHE` permite a liberação. Falha de consulta, recusa vigente no dia julgado e recusa de sistema revogada mantêm o bloqueio aplicável. Na dobra, o suprimido indenizado sai da HE100, primeiro do diurno. `app/docs/LEIS.md:115`, `:117–118`, `app/docs/PROMPTS.md:3176`, `:3251`, `:3302–3303`, `:2956`, `app/ponto/motor_calculo_v2.py:1583–1592`, `:1647–1654`.
- **12x36, intermitente e CCT.** O 12x36 tem horas simples por padrão e fica fora da liberação automática L-097 de folga, inclusive com `feriado_em_dobra` ligado pela CCT. A cláusula cadastrada pode atuar no cálculo ordinário. No TXT anterior à competência 11 há leitura histórica do ciclo e da cláusula. A partir da 11 vale a classificação do mensal por fatia. O motor intermitente injeta calendário vazio para a dobra. `app/docs/TICKETS.md:388–389`, `app/core/regua_cct.py:473–479`, `app/ponto/motor_calculo_v2.py:1651–1654`, `:3872–3883`, `app/folha/export.py:383–397`, `:437–440`.
- **Dinheiro.** O v2 mantém a exportada fora do escopo da obra. A 09 está na `GUARDA_COMPETENCIA`. A 10 saiu da guarda e o pronto pede DIFF pela L-113 com aviso ao DP. A L-113 preserva trilha e TXT anterior. O pronto também pede lista nominal da comp. 11 J.A. e dois REDs que mordam. `app/docs/RELATO.md:18605`, `app/docs/BACKLOG.md:2296`, `:2123`, `app/docs/LEIS.md:125`, `:155–156`, `app/ponto/services/fechamento.py:38–51`.
- **Fonte, unidade e universo.** Unidade de observação é o par E/S do colaborador, com entrada e saída localizadas, data civil e data da jornada publicada. Vão mede `S anterior → E seguinte` em segundos, convertido em horas na comparação. HE100 é apurada em minutos e lavrada em horas. O lote parte de `universo_da_competencia` e `janela_fechamento`, com margem de batidas nas duas bordas. A praça do feriado vem do posto do vínculo do dia, com alcance nacional, estadual ou municipal. `app/ponto/turnos.py:2907–2939`, `app/ponto/motor_calculo_v2.py:2660–2667`, `app/ponto/services/fechamento.py:504`, `:718–723`, `:828–840`, `app/ponto/janelas.py:48–69`, `app/core/feriados.py:57–84`, `:124–166`, `app/ponto/services/dia_pago.py:261–274`.
- **Exclusões e escala.** Batida retratada fica fora. Par anterior aberto fica sem fim para herança. Par cuja jornada cai fora da fatia sai daquela apuração. No recorte de liberação automática entram janela vigente, previsto zero, folga e escala certa no dia julgado, observados ciclo e decisão HE. Para medir prevalência, o numerador é o par civil de D+1 feriado cujo `dia_da_jornada` publicado é D comum. A abertura é por empresa, ciclo e geometria, com a lista J.A. da 11 e o DIFF da 10. `app/ponto/turnos.py:2929–2939`, `app/ponto/motor_calculo_v2.py:1551–1567`, `:1612–1654`, `:2707–2716`, `app/escala/services/escala_certa.py:19–51`, `app/docs/BACKLOG.md:2296`.

### 4. Matriz de transições pela regra

Nos casos de 4 h, a entrada e a saída delimitam 240 min líquidos. Os controles de folga usam escala certa, janela vigente e ausência de decisão. A matriz descreve as asserções e os conflitos encontrados por leitura. Execução dos REDs [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:622–634`, `:1213–1257`, `app/docs/LEIS.md:136`.

| Caso | Resposta e RED |
|---|---|
| **Turno inteiro antes da meia-noite, D comum e D+1 feriado** | RED de controle com `18:00–22:00` em D de folga. Esperar 0 HE100-feriado e uma pendência de 240 min em D. O início e o fim ficam em D. `app/docs/LEIS.md:115`, `:117`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1247–1251`. |
| **Cruza para D+1 feriado, D comum e herança confirmada** | RED alvo com `18:00–22:00` em D e `03:00–07:00` em D+1, vão de 5 h. Pelo v2, esperar **4 h HE100-feriado** para o segundo par sem autorização, com a pendência do primeiro preservada. O RED atual espera **0 h HE100-feriado** e duas pendências de 240 min em D. Para um **par único** que entra em D e sai em D+1, a L-085 o atribui a D. `app/docs/PROMPTS.md:3187`, `app/docs/BACKLOG.md:2296`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1213–1238`, `:1253–1257`, `app/docs/LEIS.md:117`. |
| **D feriado, D+1 comum** | RED já descrito com os mesmos dois pares e vão de 5 h. Ambos pertencem a D. Esperar **8 h HE100-feriado**, zero pendência e os dois `periodos_ft` publicados em D. `app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1240–1245`. |
| **12x36** | RED de controle para folga real no feriado, sem decisão. Esperar 0 HE100-feriado e bloqueio L-097, inclusive com cláusula de dobra ligada. No plantão previsto, a regra ordinária do ciclo e da CCT responde. `app/ponto/tests/test_feriado_um_juiz_porta.py:641–664`, `app/ponto/motor_calculo_v2.py:1651–1675`, `app/core/regua_cct.py:473–479`. |
| **Vão de 6 h exatas** | RED de fronteira com dois turnos distintos no juiz: comparar `21.600 s` com `21.601 s`, sem troca de vínculo. O código e o selo atuais dão D no primeiro e D+1 no segundo. RAMO2-LEI-A escreve `< 6 h`. A divergência de `21.600 s` tem fatia própria, sem vez. `app/ponto/motor_calculo_v2.py:2665–2691`, `app/ponto/tests/test_ramo2_heranca_vao.py:377–395`, `app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3481`, `app/docs/TICKETS.md:1205–1206`. |

O pronto de **dois `expectedFailure`** ficou desatualizado. O caso de vínculo único agora é o RED de **zero** da linha 1253. O caso `12x36 → 6x1` já é teste comum com **4 h** e confirmação dos dois juízos de que o segundo par pertence à nova fatia em D+1. Esse caso prova a virada de vínculo. `app/docs/RELATO.md:2854`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`, `:1280–1283`, `app/ponto/motor_calculo_v2.py:2677–2691`.

### 5. Padrão e arquivos em voo

**Single Source of Truth / um juiz por pergunta**, com **Single Writer Principle** para publicar o dia do par. O motor publica `dia_da_jornada` e a pendência. O calendário da pessoa responde pelo feriado da data consultada. O ponto em aberto é **qual data a rubrica consulta** no caso do v2. `app/docs/GLOSSARIO.md:11–12`, `app/docs/PLANO-PADROES.md:53–58`, `app/ponto/motor_calculo_v2.py:3011–3014`, `app/core/feriados.py:135–166`.

| Obra em voo | Cruzamento com o perímetro do v2 |
|---|---|
| **E4B** | `fb2114e3a` é a revisão da c40 registrada. A c42 saiu dela e envolve a regen, seu recálculo e `fechamento.py`. Dependência indireta no escritor da folha. Diff integral da revisão [nao verificado]. `app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:407–408`, `:495`. |
| **EXPIRACAO** | `ponto/turnos.py` fornece geometria ao motor. O corte trata a borda do turno aberto e preserva a data de dinheiro. Houve recomposição em `turnos.py` na c9. `app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:406`, `app/ponto/motor_calculo_v2.py:970–998`. |
| **BECO** | A volta em curso trata `cartorio.py` e T4.2. Export e fechamento estão na fatia 3, com prova de dinheiro. São leitores a conferir em série se entrarem no mesmo diff. `app/docs/PROMPTS.md:3570–3571`, `:3574`. |
| **INVENTARIO** | A bateria de regra é testemunha. O gerador trabalha com etiquetas, `bin/` e testes da bateria. Sobreposição com os dois arquivos de produção do v2 [nao verificado]. `app/docs/BACKLOG.md:2327`, `:2335`, `app/docs/RELATO.md:349`, `:405`. |
| **REGEN-09** | Passa pela porta `regen_exportada.py` e pelo escritor em `fechamento.py` para os dois carimbos nominais da 09. Cruzamento indireto na lavra e na guarda. `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:56`, `:405`, `:539`. |

O perímetro de produção do aval v2 é `app/ponto/motor_calculo_v2.py` e `app/ponto/calculador/regras.py`. Os testes de feriado, a lavra, a pendência e o TXT são pontos de verificação. A ordem vigente põe arquivo comum em série. `app/docs/PROMPTS.md:3187`, `:3575`, `app/docs/BACKLOG.md:1982`, `:2296`.

### 6. Pergunta de lei

**(0) Para D comum de folga certa e um par de 240 min em D+1 feriado que o vão de 5 h atribui a D, vale a exceção de 4 h HE100-feriado sem autorização do v2, ou vale a folga comum de D para os dois pares, como exige o RED posterior?** `app/docs/PROMPTS.md:3187`, `:3462`, `:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`.

- **HERANCA-D1 v2** manda pagar as 4 h. **Não responde porque** antecede o corte de 04/12 que fez a guarda ler o dia herdado e o RED posterior exigir zero no mesmo caso. `app/docs/PROMPTS.md:3187`, `:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`.
- **L-085, PAR-PELO-TURNO-V2, RAMO2-LEI-A e os avais de 04/12** sustentam a data de início. **Não respondem porque** o exemplo literal de feriado na RAMO2 é D feriado com cauda em D+1, e os avais posteriores não nomeiam a revogação da exceção específica do v2 para a direção inversa. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:644`, `:657`, `app/docs/PROMPTS.md:3462`, `:3474`.
- **L-097, RECUSA, GUARDA e CCT** disciplinam liberação, recusa e ciclo. **Não respondem porque** essas condições são aplicadas depois de identificar qual data fornece o feriado da rubrica. **L-092 e L-113** também **não respondem porque** governam a gravação e a entrega do resultado. `app/docs/LEIS.md:115`, `:125`, `:155–156`, `app/docs/PROMPTS.md:3251`, `:3302–3303`, `app/core/regua_cct.py:473–479`.

Dossiê entregue em leitura. A divergência da pergunta **(0)** impede escolher o gabarito do RED alvo pelo rito DOSSIE-ANTES-DO-CONSTRUTOR. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `app/docs/LEIS.md:136`, `:138`.

## 06/12 12:31 · sessao dc06ceac54a6 · - · - · origem=Ronald (tmux)

- `padrao=Single Writer Principle` (`juiz unico / escritor unico`). O S84b delega o nascimento a `PerguntaDisputa.abrir`. [app/docs/GLOSSARIO.md:12](/home/ronald/codex_ws/d572473908214d690b8a25c77c10759a3452769d/app/docs/GLOSSARIO.md:12) · `app/chamados/services/disputa_emissao.py:837–860`.
- Classificação executada em leitura com `python3 -B bin/mao_unica.py` e caminhos explícitos. `disputa_emissao.py`, catálogo de perguntas, `chamados/models.py`, `chamados/juizes.py` e `core/views.py` deram mão dupla. `escala/servico_jornada.py`, `ponto/turnos.py`, `ponto/views.py`, cartório e `detectar_ausencias.py` deram mão única. O conjunto real ainda depende do escopo da construção. `bin/mao_unica.py:142–149,199–237,281–289`.
- **E4B:** sem interseção de arquivo no recorte S84b e catálogo frente à lista informada. Cruzamento direto se alterar modelos ou juízes de chamados, além da pressão no contrato do escritor. O hash consta no registro, árvore e lista completa [nao verificado]. `app/docs/RELATO.md:495`, `app/chamados/services/disputa_emissao.py:851`.
- **EXPIRACAO:** sem interseção de arquivo no recorte S84b e catálogo. Dependência do juiz do turno para data/pareamento e do limite antes de cobrar. Cruzamento direto se alterar `ponto/turnos.py`, `core/views.py` ou `ponto/views.py`. `app/chamados/services/disputa_emissao.py:813–820,1213–1226`, `app/escala/servico_jornada.py:362–405`, `app/docs/RELATO.md:390`, `app/docs/PROMPTS.md:3570`.
- **BECO:** sem interseção de arquivo no recorte S84b e catálogo. Cruzamento direto se mexer também no nascimento do chamado em cartório. S84b já lê `parcial_so_lista` do cartório e a emissão do cartório exige um marco apagado nomeável. `app/chamados/services/disputa_emissao.py:930–954`, `app/ponto/services/cartorio.py:1924–1942,2054–2069`, `app/docs/PROMPTS.md:3570`.
- **INVENTARIO-GERADOR:** sem interseção no recorte, com escopo documentado em gerador, integração `bin/relato.sh` e bateria de folha. `app/docs/BACKLOG.md:2335`, `bin/relato.sh:174–196`, `app/docs/RELATO.md:371`.
- **REGEN-09:** sem interseção no recorte, com escopo documentado em porta de exportada e escritor de fechamento. `app/docs/BACKLOG.md:1519`, `app/docs/PROMPTS.md:3562`, `app/docs/RELATO.md:376`.
- A candidata mais próxima, RESPOSTAS-ATELA-E-VINTE item 10, determina marco no **chamado** e retenção. Não responde porque a própria pergunta do sem par foi deixada como desenho aberto pelos itens 5/7 e registrada sem vez no V2C. `app/docs/PROMPTS.md:2872,2905`, `app/docs/RELATO.md:3413,3416,3427`, `app/docs/BACKLOG.md:2237`.
- O rito pede também fonte, unidade, universo, exclusões e escala. O contrato estático usa chamado/célula/ata por colaborador-dia de turno no universo elegível para S84b. Amplitude efetiva hoje [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `app/chamados/services/disputa_emissao.py:736–758,1100–1107,1194–1264`.

## 06/12 12:31 · sessao edd838fbc73c · - · - · origem=Ronald (tmux)

- **A-TELA** lê as perguntas do colaborador no dia do fato pelo C6. A oferta de Resolver dia usa pergunta aberta ou último recurso, dia passado e status D4. O formulário avulso exibe o texto gravado das perguntas de hora cujo motivo identifica um marco. O calendário e a gaveta compartilham a projeção. `app/colaboradores/services/calendario.py:93-164,589-623,900-907`; `app/colaboradores/services/drawer.py:110-127`; `app/templates/colaboradores/partials/_calendario_grade.html:145-149`.
- **App** usa `/api/disputa/perguntas/` e `/api/chamados/v2/`. O questionário publica motivo, texto, tipo e opções gravados, com pendente definido como pergunta viva C6 sem resposta em disputa aberta. A lista de chamados recorta a janela e ancora a pergunta no cartão. Os badges usam a mesma consulta. `app/api/urls.py:73,92`; `app/api/views.py:1003-1028,1143-1163,2501-2538,2558-2579`; `app/chamados/services/pergunta_no_app.py:45-79,106-136`.
- **Painel** lista `ChamadoColaborador`. O detalhe lê as perguntas vivas do container ou do chamado que as lista. O modal mostra o texto gravado no chamado-destino, com fallback para o container. Pergunta de disputa fechada só aparece no modal se C6 a julgar viva. O painel operacional à parte lê status D4 para linhas encerradas pelo dia do turno da entrada. `app/chamados/views.py:722-744,870-890`; `app/chamados/services/painel.py:96-132`; `app/chamados/services/acoes_chamado.py:337-365`; `app/chamados/services/fio.py:97-115,323-346`; `app/templates/chamados/partials/modal_fio.html:159-163`; `app/core/services/painel_op.py:313-338`.
- **Folha** decide retenção por veredito e protestos da célula, publica dono/ação/endereço pela tarefa e lê a pergunta diretamente na prévia em dias passados com vínculo e lâmpada apagada com hora. Essa prévia classifica material em resposta, pergunta viva ou nada. `app/folha/export.py:1084-1088,1298-1334,1364-1429`; `app/folha/fora_da_folha.py:61-95,119-126,225-240`; `app/folha/portas_retencao.py:272-311`; `app/folha/previa.py:63-95,139-147`.
- **Diferença entre registro histórico e árvore local.** `RELATO` registra verif_v2 itens 5 e 7 como a mesma pergunta de desenho e a resposta de mantê-la no backlog sem vez. Na cópia local, o ramo de `FURO_PARCIAL` com realizado zero exige marco apagado, e a função emissora devolve `None` sem marco nomeado. O caso puro com todas as lâmpadas acesas exige linha própria na matriz, separado do chamado órfão existente que a S84b pode converter. `app/docs/RELATO.md:3413,3416,3427,3468`; `app/ponto/supra_juiz.py:450-463`; `app/ponto/services/cartorio.py:1924-1942,2054-2064`; `app/ponto/services/lastro.py:127-135`; `app/chamados/services/disputa_emissao.py:1194-1237,1239-1266`.

## 06/12 12:31 · sessao f8f317c7cce8 · - · - · origem=Ronald (tmux)

**Uma pergunta de lei aberta.** No dia encerrado cuja única pendência é batida sem par, basta a pergunta genérica da batida faltante ou é devida uma pergunta própria? A pergunta já constava como item 2 do desenho da A-TELA. Os itens 5 e 7 do `verif_v2` remetem a ela. A RESPOSTA-ATELA-V2C registrou a obra sem vez. O artefato direto do verificador ficou [nao verificado]. `app/docs/RELATO.md:3413`, `app/docs/RELATO.md:3416`, `app/docs/RELATO.md:3427`, `app/docs/PROMPTS.md:2905`, `app/docs/BACKLOG.md:2237`.

- L-020/L-061 e célula soberana: “nao responde porque” fixa dia, marcos e lâmpada como fonte. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:95`, `CLAUDE.md:126-133`.
- L-002/L-007, juiz/escritor único: “nao responde porque” fixa autoridade, porta e trilha da escrita. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:65`, `app/docs/GLOSSARIO.md:11-12`.
- L-099/L-129: “nao responde porque” fixa coerência e dono do dia quando já há resposta devida. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:149`.
- L-102/L-103: “nao responde porque” fixa a palavra “Sem turno pareado” e o zero declarado na apuração. `app/docs/LEIS.md:128-129`, `app/docs/PROMPTS.md:959-964`.
- Lâmpada 4a e RESPOSTA-LEI-A-TELA-2411-0050: “nao responde porque” fixa FURO_PARCIAL, a exceção da sobra espúria no dia cheio e a leitura D4. `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:2864`.
- O261 e O66: “nao responde porque” exigem fio/canal vivo em dia elegível, com pergunta viva ou ação administrativa nomeada. `app/docs/CORTES.md:403`, `app/docs/PROMPTS.md:158`, `app/docs/PROMPTS.md:1184`.
- A-TELA item 10: “nao responde porque” fixa o marco “batida sem par” no escritor único do chamado e a retenção com chamado. `app/docs/PROMPTS.md:2872`.
- RESPOSTA-ATELA-V2C e RESPOSTAS-REVISAO-ACHADOS: “nao responde porque” o item 1 conserva a porta de renascimento, o item 2 registra sem vez e a regra 0 ordena as vagas. `app/docs/PROMPTS.md:2905`, `app/docs/PROMPTS.md:2908`, `app/docs/RELATO.md:3405`.
- L-092/L-113 e RESPOSTAS-2511-0815: “nao responde porque” regem entrega/exportação e preservação do gravado. A lavra da A-TELA rejulga a entrega sem o sinal sem par e destina exportada à Pauta DP no escopo do aval. `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/PROMPTS.md:2940`.
- Regra de dossiê e contagem: “0 = abre”, com candidatas citadas e sem numerar lei. `CLAUDE.md:174-184`, `app/docs/LEIS.md:136`, `app/docs/LEIS.md:138`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

A matriz pode usar E isolada → `orfao_14h`, “Confirme o horário da saída no dia {data}” e S isolada → `saida_sem_entrada`, “Confirme o horário da entrada no dia {data}”, ambos `hora`, depois das guardas. O controle com marco apagado nomeado vai pela ata. Sem ata o emissor se abstém. No código visível, o cartório exige marco apagado nomeável para abrir chamado pelo ramo FURO_PARCIAL. `app/escala/servico_jornada.py:448-489`, `app/chamados/models.py:4296-4308`, `app/chamados/services/disputa_emissao.py:837-860`, `app/chamados/services/disputa_emissao.py:1180-1233`, `app/ponto/services/cartorio.py:1929-1942`, `app/ponto/services/cartorio.py:2055-2069`.

**Padrão** `Single Writer Principle`. O classificador por caminhos retornou mão dupla para emissor + teste ou emissor + `chamados/models.py`, e mão única ao incluir `ponto/services/cartorio.py`. `app/docs/GLOSSARIO.md:12`, `bin/mao_unica.py:199-237`, `bin/mao_unica.py:282-285`.

_10918 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
