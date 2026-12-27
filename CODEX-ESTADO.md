# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 01:47** · publicado em **27/12/2026 01:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 01:47 · sessao 8ce6346a5c35 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes, suite inteira e opus final | onde: app/escala/models.py:55,1052

### Decisões

- **V-1** — Corrigido o desconto da pausa na soma nominal dos dias próprios. Testes em `app/escala/tests/test_carga_do_tipo.py:36,211`. Cura em `app/escala/models.py:1052`.
- **V-2** — Folgas insuficientes exigem motivo mesmo com horas indeterminadas. Testes de julgamento, criação, edição, filtro e contador em `app/escala/tests/test_carga_do_tipo.py:90,218,237` e `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939`.
- **V-3** — Fonte documental incluída no inventário. `bin/sombra_regras_pessoais.py:100`. Teste em `app/core/tests/test_carga_semanal.py:470`.
- **V-4** — Retirado `TypeError` da captura de exceções. Teste em `app/escala/tests/test_carga_do_tipo.py:141`. Cura em `app/escala/models.py:1056`.
- **V-5** — Acrescentada cobertura noturna de 40h00 por duração e 35h00 por janela, ambas com duas folgas. `app/escala/tests/test_carga_do_tipo.py:62`.

### REDs e mutantes

| Regra | Mordida esperada na BASE |
|---|---|
| V-1 | O sábado de 4h perde 60 min, e o de 5h perde 60 min em vez de 15. O caso do laudo soma 42h e salva sem motivo. `app/escala/tests/test_carga_do_tipo.py:36,211` |
| V-2 | Criação e edição passam sem motivo. Na lista normal, o contador de afetados fica zerado. No filtro, o tipo desaparece. `app/escala/tests/test_carga_do_tipo.py:218,237`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939` |
| V-3 | A fonte sintética permanece legível e falha na expressão de texto mascarado. `app/core/tests/test_carga_semanal.py:477` |
| V-4 | O `TypeError` interno plantado é capturado e convertido em horário inválido. `app/escala/tests/test_carga_do_tipo.py:141` |

Defeitos a plantar:

- **V-1** — Trocar `intervalo = min(intervalo, piso_intervalo_art71(bruto))` por `intervalo = intervalo`. `app/escala/models.py:1055`.
- **V-2** — Trocar `JulgamentoCarga(True, True, texto, medivel=False)` por `JulgamentoCarga(False, False, texto, medivel=False)`. `app/escala/models.py:64`.
- **V-3** — Trocar `('fonte', 'motivo')` por `('motivo',)`. `bin/sombra_regras_pessoais.py:100`.
- **V-4** — Trocar `except (ValueError, AttributeError, IndexError, OverflowError)` por `except (ValueError, TypeError, AttributeError, IndexError, OverflowError)`. `app/escala/models.py:1056`.

V-5 é cobertura prevista para passar na BASE. Resultado efetivo dos REDs, mutantes e testes [nao verificado]. [nao verificado]

### V-4 — Exceções

| Exceção | Valor de cadastro que a produz |
|---|---|
| `ValueError` | HPD com `hi='hora:00'`. `app/escala/models.py:270` |
| `AttributeError` | HPD `{'0': 'ilegível'}`. `app/escala/models.py:392` |
| `IndexError` | HPD com `hi='07'`. `app/escala/models.py:277` |
| `OverflowError` | HPD com `hi='2147483648:00'`. `app/escala/models.py:277` |

`TypeError` foi retirado porque os horários HPD passam por conversão textual, a duração é um campo inteiro e o escritor a converte antes da soma. `app/escala/models.py:166,270`, `app/escala/services/cadastro_tipo.py:249`. Os valores ilegíveis estão cobertos em `app/escala/tests/test_carga_do_tipo.py:115,127`.

### V-3 — Execução do RED

O selo de host menciona exclusivamente `bin/deploy.sh` entre os itens da LISTA FECHADA, o que proíbe sua alteração nesta volta. `bin/tests/test_inventario_pessoal_no_commit.sh:7`, `bin/codex_pergunta.sh:352-357`.

O teste alternativo lê o inventário real. O Code precisa disponibilizar o `bin/` da cópia em `/sombra_bin` quando executar o teste em container. Sem o arquivo, o caso é marcado como skip. `app/core/tests/test_carga_semanal.py:470-475`.

### V-2 — Leitores e trilha

- **Lista e contador** — Exibem a insuficiência de folgas, a impossibilidade de medir horas e o número de ativos afetados no posto. `app/escala/views.py:178-192,276`.
- **Prévia do wizard** — Exibe as duas informações e a exigência de motivo. `app/escala/views_wizard.py:252`, `app/templates/escala/_wizard_preview.html:5-7`.
- **Vínculo** — Exibe o aviso de escala fora da regra e permite prosseguir. `app/colaboradores/services/vinculo.py:93,183,420`.
- **Trilha** — Grava `minutos=None`, uma folga conhecida, duas exigidas, teto aplicável, autor, data, motivo e texto do julgamento. `app/escala/services/cadastro_tipo.py:390-404`.

**Entrega:** cinco arquivos autorizados alterados. Conferência estática realizada. Certificação do comportamento, REDs, mutantes e suite inteira permanece com o Code e o opus verificador [nao verificado]. [nao verificado]

## 27/12 01:47 · sessao 8f5ddc1cbba2 · - · - · origem=Ronald (tmux)

- **Saiu do censo:** `alarme_sessao_ociosa.py`, cron a cada 20 minutos e selos, pela LIMPEZA-2. Também saiu `fabricante.sh`, pela LIMPEZA-1. [app/docs/LAPIDES.md:1008–1018]
- **Novo leitor:** `gerar_inventario.py` abre o RELATO inteiro e resolve referências numéricas da GRADE por posição e ID. A janela de dias é indeterminada, pois mover linhas desloca índices. É chamado pelo publicador com `--grade-publicada`, portanto pode ler a cada execução de cinco minutos. [bin/gerar_inventario.py:134–138,376–401,460–487,703–718] [bin/relato.sh:175–176] [nao verificado]
- **RC:** mantém leitura integral e janela de 24 horas do mtime. Hoje e ontem bastam para marcas realmente atribuídas a RCs vivos. A identidade atual não distingue datas. O `colher_rc` aceita RC regular sem expiração e precisa de marcas antigas para preservar idempotência. [bin/rc_sem_colher.py:155,190–215,238–260,487–529,576–601,891–907] [bin/colher_rc.py:38–44,94–133]
- **Disjuntor:** mantém a fotografia B3 integral dupla, com até três tentativas, e despacho integral sem TTL. Perguntas abertas e respostas elegíveis do B3 precisam continuar no topo até seu efeito. [bin/disjuntor.py:1229–1299,1302–1356,1375–1406,4152–4185]
- **Custo:** por leitura integral, 6.547.675 bytes (x_3). O juiz de RC pode fazer até 60 leituras em cinco minutos, aproximadamente 392,86 MB em bytes lógicos. O B3 lê 13,10 MB por tentativa completa. Frequência efetiva de Stop, B3 e colheita [nao verificado]. [bin/rc_sem_colher.py:2–9] [bin/disjuntor.py:4025–4038,1302–1356]
- **Topo/handoff:** continuam com faixa, janela e bloco delimitado pela primeira `## ` ou segundo `# RELATO`. [bin/hook_stop_fila1.py:518–590,1732–1777] [bin/handoff_sessao.sh:94–135]

## 27/12 01:47 · sessao 308974ed04cb · - · - · origem=Ronald (tmux)

- **Prova de ato:** permanece restrita ao RELATO vivo nas três portas. Stop verifica antes de liberar o turno, commit verifica o índice e publicador verifica também `RELATORIOS-PLANO.md`. Não existe prazo de expiração que permita arquivar atos sem perder fiscalização. Preservar cada afirmação e sua `PROVA:` na linha ou nas seis seguintes. [bin/hook_stop_fila1.py:1830–1862] [bin/relato_prova_no_commit.sh:8–12] [bin/relato.sh:69–76] [bin/relato_afirma_com_prova.py:30–50] [nao verificado]
- **Publicação:** continua exclusivamente pelo vivo. O timer existente produz até um commit público a cada cinco minutos, após `cd "$DEST"`. O selo de privacidade cobre os arquivos rastreados no público, mas não acusa dias omitidos. [bin/relato.sh:23] [bin/relato.sh:226–262] [bin/hasner-relato.timer:4–8] [bin/tests/test_publicacao_sem_nome.sh:63–80] [nao verificado]
- **Registros:** Fatia2 continua exigindo os quatro tokens no vivo, sem prazo de expiração. Preservar o pedido aberto integralmente até pousar. A guarda AST ainda verifica o vivo e declara essa obrigação expressamente. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60–61] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329]
- **Data:** mudou desde o censo. Agora reconhece três formatos de título, rascunho sem commit, interpretação de minuto com `x`, falha de blame e autoria limitada ao relógio atual. Julga desde 24/10/2026. A rotação perde títulos e pode fazer o blame atribuir autoria nova às linhas movidas. Nenhuma janela móvel garante cobertura integral. [bin/tests/test_hora_da_secao_nao_e_futura.sh:7–12] [bin/tests/test_hora_da_secao_nao_e_futura.sh:33–115] [nao verificado]
- **SELO-SO:** já opera. Na volta intermediária, o diff ou ignorados em `bin/`, `.claude/`, `app/docs/` ou `CLAUDE.md` acionam bateria de host. Pré-Opus e pouso fazem a inteira. Esta obra acionaria a bateria por tocar `app/docs/`. [bin/suite_impacto.py:200–217] [bin/suite_impacto.py:289–306] [bin/volta_intermediaria.sh:70–84] [CLAUDE.md:150–155] [nao verificado]
- **Custo:** normal, a prova e o raspador leem integralmente o vivo a cada ciclo. Só essas duas leituras custam 13.095.350 bytes por cinco minutos, ou 2.619.070 bytes/minuto, tomando a medida de x_3. Stop, commit e selos acrescentam leituras conforme execução, frequência real [nao verificado]. [x_3_medida.txt:3] [bin/relato.sh:69–76] [bin/relato.sh:226–231] [bin/raspar_publico.py:23–40] [nao verificado]

## 27/12 01:41 · sessao 529d9b1ddedd · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs e mutantes, seguido do opus verificador | onde: app/ponto/services/ausencia.py:79

Construção concluída com 76 linhas de produto adicionadas. Verificação sintática por AST e `git diff --check` concluídas. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação e teste | [nao verificado]
|---|---|
| D-1 | A exceção transporta a ausência escolhida pelo juiz. R3. `app/ponto/services/ausencia.py:72,635,674,729,854` |
| D-2 | Um formatador apresenta número, tipo vigente, período, situação, documento e ação disponível. R1, R2 e R8. `app/ponto/services/ausencia.py:79` |
| D-3 | A apresentação considera as permissões do leitor. R4, R6 e R7. `app/ponto/services/ausencia.py:84` |
| D-4 | Os três lotes identificam as recusas individualmente, até cinco detalhes, com os contadores originais. R5. `app/ponto/views.py:2387,2430,2459,2495` |
| D-5 | A duplicidade pela constraint informa tipo e data, sem número inventado. R9. `app/ponto/services/ausencia.py:86,783` |
| D-6 | As recusas sem ausência vetante ou duplicidade identificada conservam seu motivo. `app/ponto/services/ausencia.py:82`, `app/ponto/precedencia.py:601,628` |
| D-7 | Alterações de texto nas portas existentes. `app/ponto/views.py:2615,3058`, `app/core/views_ia.py:1021` |

## Mensagens e leitores

Exemplo ilustrativo da frase emitida pelo formatador, com os fatos do teste R1 e número demonstrativo 5209. `app/ponto/services/ausencia.py:79`, `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46`

> Já existe a ausência nº 5209 desta pessoa: Atestado clínico, de 10/08/2026 a 14/08/2026, situação Aguardando decisão do DP, com documento. Dois lançamentos não ficam no mesmo dia. Abra a nº 5209 na tela de Ausências: corrija as datas dela, ou rejeite a que estiver repetida.

| Porta | Texto emitido |
|---|---|
| Criar e reabrir | Frase acima. `app/ponto/views.py:2615` |
| Editar | `Nao salvou:` seguido da frase. `app/ponto/views.py:3058` |
| Resolver dia | `Nao foi possivel resolver -- DD/MM: ausencia:` seguido da frase. `app/ponto/views.py:3658`, `app/ponto/services/veredito_celula.py:631` |
| Copiloto, prévia | `Nao da para lancar assim:` seguido da frase. `app/core/views_ia.py:960` |
| Copiloto, confirmação | `Nao lancou:` seguido da frase. `app/core/views_ia.py:1023` |
| Constraint | `Já existe uma ausência desta pessoa do tipo Atestado em 10/08/2026. Confira na tela de Ausências.` `app/ponto/services/ausencia.py:86` |
| API do colaborador | `Ja existe <tipo> em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` HTTP 409. `app/api/views.py:1818` |

A criação, edição e decisão exigem `editar_ausencias`. O Resolver exige `regularizar_batida`. Essas permissões atendem também à supervisão. A lista exige `ver_ausencias`; sem acesso a ela, a orientação é pedir ao DP para corrigir. `app/ponto/views.py:2076,2080,2515,3591`, `app/colaboradores/mixins.py:322,355`

O colaborador utiliza a API e o PWA, ambos com o texto original da exceção. `app/api/views.py:1818`, `app/ponto/views.py:2731`

A precedência transporta a linha vetante pela exceção até a porta de ausência. Os consumidores diretos de precedência fora dos arquivos autorizados conservam `str(e)`. `app/ponto/precedencia.py:553`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/declarar_dia.py:130`

A escolha entre **rejeitar** e **cancelar** segue as ações existentes no painel para ausência aberta e aprovada, respectivamente. `app/templates/ponto/partials/painel_ausencia.html:320,344`, `app/templates/ponto/ausencias.html:124`

## RED-CERTO

Os motivos de falha abaixo foram estabelecidos por leitura da BASE. A execução permanece [nao verificado].

| RED | Motivo da falha na BASE | Mutante a plantar |
|---|---|---|
| R1 | Faltam número, situação, documento e rótulo vigente. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46` | `msg=mensagem_recusa_admin(e, request.user)` → `msg=str(e)` |
| R2 | Editar apresenta apenas dia e mês. `app/ponto/tests/test_aus_salvar_erro.py:59` | `mensagem_recusa_admin(e, request.user)` → `str(e)` na edição |
| R3 | A linha vetante perde sua identidade no texto. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:57` | `ausencia=_veta` → `ausencia=conflito`, escolhendo a falta absolvida |
| R3, precedência | A exceção não transporta a linha. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:63` | `ausencia=_e.ausencia` → `ausencia=None` |
| Reabertura | A recusa perde os fatos da ausência viva. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71` | Retirar `ausencia=_veta_r` |
| R4 | Resolver herda a mensagem incompleta. `app/ponto/tests/test_veredito_view.py:61` | `mensagem_recusa_admin(e, autor)` → `str(e)` |
| R5 | O lote atribui a recusa de anexo com desconto a todos os bloqueados. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77` | Trocar `{motivo}` pelo texto genérico anterior, ou remover o limite de cinco |
| Outros lotes | Exibem somente a primeira recusa. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:98` | `_resumo_recusas_lote(recusadas)` → `recusadas[0]` |
| R6 | A prévia informa apenas tipo e data inicial, e a confirmação herda a exceção antiga. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:111` | Restaurar a frase antiga na prévia ou `msg=str(e)` na confirmação |
| R6, permissão | Faltam fatos e orientação adequada ao usuário sem acesso à lista. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:121` | `if not edita:` → `if False:` |
| R7 | A API já responde corretamente na BASE. A afirmação sobre a voz administrativa do mesmo veto produz o RED. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:132` | Alterar `Procure o DP para corrigir.` no texto original da exceção |
| R8 | A BASE omite o período aberto e o documento referenciado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:143` | Retirar a condição de período aberto ou reduzir `doc` a `a.documento` |
| R9 | A constraint orienta genericamente a procurar o DP. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:154` | Retirar `duplicidade=(tipo, data)` |

O teste existente de edição conserva a falta sobreposta e a verificação do campo culpado, exigindo o novo formato de identificação. `app/ponto/tests/test_aus_salvar_erro.py:45,83`

LEI-AKITA: origem=app/ponto/services/ausencia.py:79, testemunha=app/ponto/turnos.py:2946 e app/ponto/precedencia.py:136, RED=app/ponto/tests/test_recusa_diz_o_que_fazer.py:46, quem-mais-le=admin, supervisão, calendário, copiloto, API, PWA e consumidores internos, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

## 27/12 01:40 · sessao b73f4a43ee72 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar R15 e confirmar erro de console no cancelamento HTMX | onde: app/templates/folha/gestao.html:7

O HTMX registra `htmx:sendAbort` como erro de console ao cancelar o primeiro pedido. A asserção de console limpo foi mantida. Confirmação no navegador [nao verificado]. (`app/core/tests/vendor/htmx-1.9.10.min.js:1`)

### R15 — asserções e mutantes a plantar

| Item | Asserção | Defeito proposto, antes → depois |
|---|---|---|
| a | `app/folha/tests/test_smoke_gestao_folha.py:311` | `app/folha/views_gestao.py:69` — `get('aberto', '')` → `get('aberto', 'hora_extra')` |
| b | `app/folha/tests/test_smoke_gestao_folha.py:320` | `app/folha/views_gestao.py:169` — `lista['canonica']` → `rec['url'] + recorte` |
| c | `app/folha/tests/test_smoke_gestao_folha.py:321` | `app/folha/views_gestao.py:108` — `pagina=numero` → `pagina=1` |
| d | `app/folha/tests/test_smoke_gestao_folha.py:421` | `app/templates/folha/_gestao_lista.html:40` — `if l.aberta` → `if l.aberta or pessoa_aberta` |
| e | `app/folha/tests/test_smoke_gestao_folha.py:464` | `app/folha/views_retrato.py:237` — `no_periodo(_universo, ...)` → `no_periodo(_universo)` |
| f | `app/folha/tests/test_smoke_gestao_folha.py:484` | `app/folha/views_gestao.py:163` — devolver os quadros → devolver `[]` quando `HX-History-Restore-Request` for `true` |
| g | `app/folha/tests/test_smoke_gestao_folha.py:499` | `app/templates/folha/gestao.html:7` — `hx-sync="this:replace"` → `hx-sync="this:drop"` |
| h | `app/folha/tests/test_smoke_gestao_folha.py:298` | `app/templates/folha/_gestao_barra.html:1` — acrescentar `style="min-width:2200px"` à barra |
| i | `app/folha/tests/test_smoke_gestao_folha.py:629` | `app/templates/folha/gestao.html:32` — acrescentar `console.error('mutante R15')` ao script |

Execução dos nove mutantes [nao verificado].

### Teste antigo [nao verificado]

- Preservados o clique na pílula e a conferência do endereço. (`app/folha/tests/test_smoke_gestao_folha.py:559`)
- Fixture adaptada ao pedido HTMX, com os cabeçalhos reais da resposta e rejeição de rotas desconhecidas. (`app/folha/tests/test_smoke_gestao_folha.py:30`)
- Preservadas integralmente as expectativas de pessoas, números, geometria, gavetas, TXT, abas, paginação do Histórico e troca de empresa. (`app/folha/tests/test_smoke_gestao_folha.py:578`)

### Entrega

Somente [test_smoke_gestao_folha.py](folha/tests/test_smoke_gestao_folha.py) alterado. O R15 prevê uma abertura por combinação de casca e largura, com conferência de `response.templates`. (`app/folha/tests/test_smoke_gestao_folha.py:622`, `app/folha/tests/test_smoke_gestao_folha.py:638`)

A adaptação ao `file://` conserva a pilha nativa do histórico e transporta o endereço canônico pelo fragmento da URL. (`app/folha/tests/test_smoke_gestao_folha.py:66`)

Conferência estática Python e `git diff --check` concluídas. Navegador, suíte e RED-CERTO [nao verificado], devidos à sessão. [nao verificado]

## 27/12 01:39 · sessao 732473785069 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 8b0f7d932306cd4f75c1407b63c41b3888a27139 | proximo: primeira volta dos quatro bloqueios, suite inteira, bateria e prova 12/01 na sombra | onde: app/escala/models.py:61,1043; app/escala/services/cadastro_tipo.py:378; bin/sombra_regras_pessoais.py:100

Primeira leitura dos dois lotes. A cópia disponibilizada contém o código, mas veio sem metadados Git. A identidade do commit e a comparação integral com a base permanecem [nao verificado]. [nao verificado]

## 1. Vigências e migration

**Conforme por leitura.** As três vigências são semeadas pela migration, com limites inclusivos. A régua consulta o cadastro pela data solicitada. `app/core/migrations/0018_carga_semanal.py:13-27` · `app/core/regua_cct.py:303-341`.

| Data | Regra geral | Posto com vigência particular |
|---|---|---|
| 15/12/2026 | 44h, 1 folga | Carga particular, 1 folga |
| 16/12/2026 | 42h, 2 folgas | Carga particular, 2 folgas |
| 15/12/2027 | 42h, 2 folgas | Carga particular, 2 folgas |
| 16/12/2027 | 40h, 2 folgas | Carga particular, 2 folgas |

Fonte da tabela: `app/core/migrations/0018_carga_semanal.py:13-17` · `app/core/regua_cct.py:320-336`.

A regra geral é comum às empresas do mesmo tenant. A resolução particular utiliza o posto do vínculo do dia, independentemente do regime convencional da empresa. `app/core/regua_cct.py:378-432`.

- A primeira aplicação cria a tabela e semeia as fases. Uma nova execução da semeadura encontra as sementes existentes. A reversão dos dados identifica as sementes pela autoria, fonte, motivo e início. `app/core/migrations/0018_carga_semanal.py:20-43`.
- Existem testes para semeadura repetida, preservação de linha particular na reversão dos dados e reversão do esquema. `app/core/tests/test_carga_semanal.py:397-411,468-485`.
- A aplicação efetiva nas três empresas e o comportamento diante de uma vigência geral previamente cadastrada com outra fonte estão [nao verificado].

## 2. Soma e trava

Os três casos de origem estão corretos pelo algoritmo.

| Cadastro | Resultado | Decisão na vigência de 42h |
|---|---|---|
| 6x1 de 7h20 | 44h, 1 folga | Exige motivo |
| 5x2 de 8h24 | 42h, 2 folgas | Salva |
| 5x2 de 8h48 | 44h, 2 folgas | Exige motivo |

`app/escala/models.py:1003-1061,1080-1108` · `app/escala/tests/test_carga_do_tipo.py:136-150`.

A soma reutiliza os marcos, as pausas e a geometria do turno. A jornada que cruza meia-noite é calculada em minutos com a volta de 24 horas. `app/escala/models.py:342-407,764-770,1034-1051`.

Os ciclos de plantão consideram todas as fases possíveis em 31 dias. O 12x36 de 11h resulta em 176h e cabe nos tetos de 42h e 40h. O de 12h resulta em 192h e excede em 6h o teto mensal da fase de 42h. O 24x48 admite onze plantões. `app/escala/models.py:64-70,1052-1055` · `app/escala/tests/test_carga_do_tipo.py:87-113`.

### Bloqueio 1 — Dia declarado sem pausa perde uma hora na soma

A tela permite declarar um dia com horário próprio e marcar **sem pausa**. O formulário serializa apenas entrada e saída desse dia. `app/templates/escala/wizard_tipo_escala.html:302,328,444-466`.

Caso reproduzível pela porta:

- 5x2, quatro dias das 07h às 17h45, com duração global de pausa de 60 minutos.
- Sexta-feira das 07h às 11h, marcada sem pausa.
- Carga declarada de 43h, com duas folgas.

A soma atual aplica também os 60 minutos à sexta-feira, chega a 42h e libera a gravação sem motivo. O erro nasce na seleção de `pausas=None` para todo dia quando o tipo está em modo duração. `app/escala/models.py:1034-1051` · `app/ponto/juiz_batida.py:151-155` · `app/escala/services/cadastro_tipo.py:388-396`.

O cadastro de jornada curta sem desconto de almoço possui precedente explícito no próprio teste do wizard. `app/escala/tests/test_wizard_intervalo.py:1-11`.

### Bloqueio 2 — Uma folga conhecida deixa de ser julgada quando as horas são indeterminadas

O wizard permite criar 6x1 com calendário de folgas, sem dia fixo e com horários diferentes por dia. `app/templates/escala/wizard_tipo_escala.html:121-148,365-378` · `app/escala/services/cadastro_tipo.py:159-167`.

Nesse caso, `carga_nominal()` devolve minutos indeterminados e **uma folga**. O julgamento retorna antecipadamente com `fora=False` e `exige_motivo=False`. A criação passa sem motivo, apesar de a insuficiência de folgas ser conhecida. `app/escala/models.py:61-65,1056-1060` · `app/escala/services/cadastro_tipo.py:388-396`.

O filtro também deixa de sinalizar esse tipo. `app/escala/views.py:180,276`.

**Sobre a trilha:** a trava fica na porta da tela, compara as fotografias normalizadas e grava autor, instante, tipo, valores anteriores e posteriores, números aplicáveis e motivo. A execução é atômica e a trilha é estrita. `app/escala/services/cadastro_tipo.py:373-404` · `app/core/observ.py:94-153` · `app/core/models.py:371`.

**Sobre o ciclo:** está correto conservar `tipo_ciclo` na fotografia. A edição pelo wizard mantém o ciclo existente e a criação envia ou herda o ciclo. `app/escala/views_wizard.py:53-56` · `app/escala/services/cadastro_tipo.py:155-184`.

## 3. Outras portas e processos automáticos

As quatro portas examinadas continuam sem exigência de motivo:

- Copiar tipo. `app/escala/services/cadastro_tipo.py:484-505`.
- Aceitar folga pelo chamado. `app/chamados/services/limbo_folgas.py:84`.
- Django admin. `app/escala/admin.py:27-28` · `app/escala/services/cadastro_tipo.py:469-479`.
- Derivação automática. `app/escala/services/cadastro_tipo.py:513-537`.

O `clean()` conserva a validação de cadastro existente. A nova trava fica condicionada ao autor informado pela view. `app/escala/models.py:408-412` · `app/escala/services/cadastro_tipo.py:386-404`.

O fluxo de vínculo ganhou uma consulta e um aviso. As demais portas examinadas continuam realizando suas escritas anteriores. `app/colaboradores/services/vinculo.py:91-93,183,420`.

## 4. Filtro, contagem e vínculo

**Conforme na estrutura, sujeito aos bloqueios 1 e 2.**

- A lista utiliza `carga_nominal()` e resolve as vigências em lote. `app/escala/views.py:169-192`.
- A lista normal conserva afastados e desligados cujo vínculo cobre o dia. O filtro de carga restringe o universo aos ativos. `app/escala/views.py:195-228`.
- O contador distingue ativos vinculados ao tipo dos ativos efetivamente fora da regra do posto. Há teste com dois ativos, dos quais apenas um está irregular. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:902-939`.
- O aviso ao vincular usa o posto de destino e a data de início. A operação prossegue. `app/colaboradores/services/vinculo.py:91-93,183,326-327,420`.
- A consulta de carga é feita uma vez por lote, e existe teste de orçamento de consultas com crescimento da frota. `app/core/regua_cct.py:303-319` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:785-843`.

A igualdade com uma sonda contemporânea, executada pela mesma soma, permanece [nao verificado].

## 5. Dinheiro

**Nenhuma alteração financeira direta identificada por leitura.**

A fábrica chama `regua_para(..., incluir_carga=False)` e continua injetando os parâmetros convencionais anteriores. Os três campos de carga semanal ficam fora da construção do motor. `app/core/regua_cct.py:480-540`.

O leitor direto da folha continua consumindo exclusivamente `feriado_12x36_em_dobra`. Inclusive o ramo histórico das competências guardadas utiliza essa mesma chave. `app/folha/export.py:363-397,1192-1197`.

Os consumidores indiretos examinados continuam passando pela fábrica convencional. `app/ponto/services/fechamento.py:988,1072` · `app/ponto/services/espelho.py:1172` · `app/ponto/calculador/alimentacao.py:479`.

A referência de 2640 minutos do banco de horas permanece. `app/ponto/motor_calculo_v2.py:3631,3895`.

A consulta de carga utiliza memória local à chamada. A tabela fraca de fontes convencionais continua associada ao motor construído. `app/core/regua_cct.py:303-336,540-558`.

O diff fornecido em `x_3_o_codigo.diff` não inclui o motor. A verificação independente dessa igualdade com a base permanece [nao verificado].

A neutralidade de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado]. A prova obrigatória de 12 e 01 segue como próximo portão.

## 6. Concorrência

O cadastro de vigências serializa gravações pelo alcance com trava transacional consultiva. As restrições de exclusão do PostgreSQL protegem contra sobreposição, inclusive fora da porta. `app/core/services/carga_semanal.py:35-41,84-98,107` · `app/core/models.py:228-246`.

### Bloqueio 3 — Edição aberta pode sobrescrever alteração de outra pessoa

A trava de linha relê o tipo antes de salvar, mas o formulário envia todos os horários que estavam na tela quando ela foi aberta. `app/escala/services/cadastro_tipo.py:378-385` · `app/escala/views_wizard.py:21-79`.

Caminho concreto:

1. A e B abrem um tipo regular de 42h.
2. A altera a saída, reduzindo a carga para 40h, e salva.
3. B altera apenas o nome e envia o formulário antigo.
4. O serviço reaplica o horário de 42h enviado por B. Como permanece dentro do teto, grava sem conflito e desfaz a alteração de A.

`app/templates/escala/wizard_tipo_escala.html:78-108` · `app/escala/services/cadastro_tipo.py:225-230,378-396`.

A serialização da escrita garante a sequência das operações. Falta detectar que a fotografia apresentada ao segundo usuário ficou desatualizada.

## 7. Telas e permissão

A leitura e a escrita do cadastro exigem autenticação e a ação `gerir_usuarios`. Essa ação está prevista nos setores DP e TI, e o superusuário ativo também passa. `app/core/views_config.py:17,474-487` · `app/colaboradores/mixins.py:322-332,364-381`.

O POST sem permissão é recusado pela view e a própria porta reconfere a autorização. Existe teste específico. `app/core/services/carga_semanal.py:24-32` · `app/core/tests/test_carga_semanal.py:339-352`.

Os textos de vigência, folgas, fonte documental e ausência de efeito financeiro são claros. O campo posto nasce com `Posto.objects.none()` e recebe o queryset na instanciação do formulário. `app/core/views_config.py:455-471` · `app/templates/core/config/carga_semanal_form.html:7-37`.

## 8. Dado pessoal

### Bloqueio 4 — A fonte documental precisa entrar no inventário

O caminho produtivo está completo:

1. O usuário digita livremente a fonte documental. `app/core/views_config.py:466`.
2. O serviço exige somente que o texto esteja preenchido e o grava. `app/core/services/carga_semanal.py:66-78,97`.
3. O campo é armazenado como `TextField`. `app/core/models.py:201`.
4. A fonte aparece na lista de vigências. `app/templates/core/config/carga_semanal.html:28`.
5. O inventário mascara somente `CargaSemanal.motivo`. O padrão nominal deixa `fonte` escapar. `bin/sombra_regras_pessoais.py:100,164-167`.
6. A máscara percorre os campos explicitamente inventariados. `bin/sombra_mascara_pessoal.py:44-65`.

A fonte pode conter nome de signatário, representante do órgão público, responsável pelo contrato, CPF, telefone ou identificação de empregado mencionada em documento. A presença efetiva desses dados está [nao verificado].

O RED precisa incluir texto pessoal sintético na fonte e verificar sua máscara. A presença de `LogAuditoria.valor_antes` e `valor_depois` no inventário protege as respectivas fotografias, mas a coluna original continua descoberta. `bin/sombra_regras_pessoais.py:147-150`.

## 9. Segunda regra e órfãos

A nova soma nominal tem seus leitores concentrados em `TipoEscala.carga_nominal()`. A trava, o preview, o catálogo e o aviso de vínculo utilizam essa autoridade. `app/escala/models.py:1003` · `app/escala/services/cadastro_tipo.py:388` · `app/escala/views_wizard.py:252` · `app/escala/views.py:172` · `app/colaboradores/services/vinculo.py:93`.

A resolução singular de vigências delega à resolução em lote. `app/core/regua_cct.py:339-341`.

As funções substituídas do preview, `tipo_em_memoria` e `_hora_ou_none`, foram retiradas no diff apresentado. Não identifiquei chamado restante por busca na cópia. A certificação integral de órfãos está [nao verificado].

## 10. Testes [nao verificado]

O código contém casos para as quatro fronteiras, posto, folgas gerais, sobreposição, autoria, rollback, igualdade no teto, horas excedentes, ciclos especiais, edição de nome, mudança de grade, filtro e aviso. `app/core/tests/test_carga_semanal.py:80-179,211-352` · `app/escala/tests/test_carga_do_tipo.py:32-359`.

O placar fornecido registra a morte dos mutantes de ciclo e dias normalizados, assim como os três do último conserto. Registra também o recorte de 1.526 testes aprovado, com 14 falhas esperadas. A execução independente permanece [nao verificado]. [nao verificado]

**O último conserto altera uma decisão:** a inclusão do segundo par na fotografia permite exigir motivo quando esse marco muda em tipo irregular. Ele não altera a soma, que continua lendo `pausas_do_dia()`. O segundo par escalar participa da soma, mas o segundo par dentro do HPD ainda não possui leitor nessa função. `app/escala/services/cadastro_tipo.py:330-362` · `app/escala/models.py:342-369,1928-1938`.

**Fila 1.** A grade HPD do formulário gera apenas `hi`, `hf`, `hii` e `hfi`. O segundo par por dia pode chegar pelo JSON, mas a validação e a soma atuais ignoram seus minutos. A necessidade de incorporar esse segundo par por dia ao produto permanece [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:444-466` · `app/escala/models.py:746-754`.

Os ajustes dos testes antigos apresentados preservam suas expectativas centrais e adaptam os novos campos, dependências ou motivo obrigatório. A certificação de ausência de afrouxamento em todo o diff permanece [nao verificado]. [nao verificado]

Faltam RED específicos pelos quatro caminhos bloqueadores. Também não encontrei caso novo dedicado à soma nominal noturna no conjunto `app/escala/tests/test_carga_do_tipo.py:26-121`.

## 11. Mão única e desfazer

A obra é mão única por incluir migration e mudança na régua convencional. `CLAUDE.md:163-178`.

O revert do código pode retirar os leitores e as telas, deixando a tabela, as linhas inseridas e os eventos de auditoria no banco. A reversão completa da migration remove a tabela, inclusive linhas posteriormente digitadas pelo DP. A distinção decorre das operações `CreateModel` e `RunPython` e está materializada no teste de reversão do esquema. `app/core/migrations/0018_carga_semanal.py:42-99` · `app/core/tests/test_carga_semanal.py:468-485`.

Assim, o recuo preservador das linhas digitadas pelo DP depende de manter a tabela e suas informações. A prova operacional desse recuo em banco migrado permanece [nao verificado].

## 12. Hora ilegível

O tratamento amplo está localizado no cálculo dos marcos, pausas e jornada bruta. Os erros de conversão devolvem carga indeterminada e mensagem em português. `app/escala/models.py:1034-1050`.

Na fotografia, uma hora HPD ilegível permanece com o valor cru. Quando corrigida, a comparação identifica a mudança e, se o resultado estiver fora da regra, exige motivo. O teste verifica a hora inválida anterior e os minutos posteriores gravados. `app/escala/services/cadastro_tipo.py:342-362,392-404` · `app/escala/tests/test_carga_do_tipo.py:190-200`.

Valores crus que passam à trilha incluem strings ilegíveis de marcos reconhecidos e estruturas inválidas preexistentes do HPD. Campos adicionais de um dia válido são descartados da fotografia. `app/escala/services/cadastro_tipo.py:342-362`.

**Fila 2.** A lista de exceções inclui `AttributeError` e `TypeError`, que também poderiam decorrer de defeito interno dos métodos chamados. Um caminho produtivo concreto que demonstre erro de programação ocultado por esse tratamento está [nao verificado].

## Próximo

Primeira volta para os quatro bloqueios acima. Depois dela, permanecem os seguintes portões:

- Suite inteira, bateria e prova de neutralidade financeira nas competências 12 e 01. [nao verificado] [nao verificado]
- Entrega das duas medidas da competência 12, incluindo minutos de HE afetados pela pausa por duração nas competências 11, 12 e 01. [nao verificado]
- Igualdade entre o filtro e a sonda pela função real. [nao verificado]
- Leitura final pelo opus com `APROVA-DIFF`. `CLAUDE.md:177-178` · `.claude/skills/codex-e-agentes/SKILL.md:28-32`.

O teto do aval permanece de duas voltas após esta primeira leitura. `x_1_aval.txt:11`.

## 27/12 01:30 · sessao 776220f2d56e · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e medir consultas | onde: app/chamados/tests/test_resolver_lista_autoridades.py:346

Cura escrita nos três arquivos autorizados. Validação sintática por AST e `git diff --check` concluída. REDs, mutantes, suíte e tempo em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| T-1 | Recorte `q_vivas()` comum à lista, competência e gaveta. `app/chamados/juizes.py:2680` | `test_recorte_vivas_exclui_morta_e_conserva_legada_sem_dia` |
| T-2 | Um carregador mensal compartilhado. Preservada a ordem de julgamento da folha paga. `app/chamados/juizes.py:2779`, `:2805` | `test_blocos_do_mes_recebem_so_as_pessoas_e_dias_das_perguntas` |
| T-3 | Consulta de presença somente quando ambas as pontas são cobradas, reaproveitando o histórico julgado. `app/chamados/services/resolver_caso.py:366`, `:421` | `test_1_2`, `test_frase_de_uma_ponta_nao_pede_historico_de_batidas` |
| T-4 | Cobrança de consultas com 1 e 50 pessoas, em um e dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:346` | `test_custo_da_pagina_e_so_leitura` |
| T-5 | Cargas locais à consulta e teste de operações SQL somente de leitura. `app/chamados/services/resolver_caso.py:410`, `app/chamados/tests/test_resolver_lista_autoridades.py:388` | `test_custo_da_pagina_e_so_leitura` |

### Conta de consultas

Limites exigidos pelo teste em `app/chamados/tests/test_resolver_lista_autoridades.py:346`.

| Período | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Um mês | F + B | F + B |
| Dois meses | ≤ F + 2B | ≤ F + 2B |

F representa as consultas fixas da página e B as consultas da carga de um bloco. Valores absolutos [nao verificado].

**Exceção tratada:** uma batida posterior a `agora` pode faltar no histórico com corte. A última batida apurável é conferida coletivamente, e somente as pessoas que precisam passam pelo juiz avulso. `app/chamados/services/resolver_caso.py:380`, `app/ponto/turnos.py:3032`.

Perguntas legadas sem dia conservam o julgamento avulso. O limite de consultas para legadas materializadas que exigem testemunhas [nao verificado]. `app/chamados/juizes.py:2702`, `:808`.

### REDs e mutantes

Todos no arquivo `app/chamados/tests/test_resolver_lista_autoridades.py`. Motivos previstos pelo código, execução [nao verificado].

| RED | Linha | Por que falha na BASE | Mutante |
|---|---:|---|---|
| A | 243 | Uma carga reúne os três meses. | Restaurar bloco único ou carregar todas as pessoas em cada mês. |
| B | 267 | A frase de uma ponta provoca leitura avulsa de batidas. | Remover a guarda das duas pontas selecionadas. |
| C | 68 | O enriquecedor relê o histórico avulso. | Ignorar o mapa carregado ou usar a data civil da batida. |
| C, histórico ausente | 280 | O avulso recebe também quem cobra uma única ponta. | Enviar todas as pessoas ao avulso. |
| C, histórico com corte | 297 | O avulso recebe ambas as pessoas. | Suprimir a conferência da batida posterior ao corte. |
| D | 321 | A pergunta morta chega ao C6. | Retirar `q_vivas()` ou suprimir o julgamento da legada sem dia. |
| Custo | 346 | Dois meses produzem uma única carga. | Restaurar bloco único ou carregar por pessoa. |

A meta de aproximadamente 1,5 s permanece pendente de medição. [nao verificado]

## 27/12 01:29 · sessao 0f6c9aeac11f · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: verde | proximo: completar o aviso na porta que ja existe | onde: app/ponto/services/ausencia.py:638

## 1. O que a tela diz hoje

### Painel de ausências

| Porta | Recusa literal | O que falta |
|---|---|---|
| Criar | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | Número, situação, documento e orientação própria para o admin. `app/ponto/services/ausencia.py:638–642` |
| Criar reabrindo uma rejeitada | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | As mesmas lacunas. `app/ponto/services/ausencia.py:599–603` |
| Editar | `Nao salvou: Sobrepoe a ausencia #<número> (<tipo>, <dd/mm>). Cancele ou corrija a outra antes de salvar.` | Ano, fim, situação e documento. `app/ponto/services/ausencia.py:815–822` · `app/ponto/views.py:3046–3050` |
| Estender | A mesma mensagem da edição. | A extensão usa o campo Dias corridos da edição existente. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Criar, duplicidade barrada pela constraint | `Ja existe <tipo> em <dd/mm/aaaa>. Procure o DP para corrigir.` | Identificação da linha existente e orientação concreta. `app/ponto/services/ausencia.py:737–751` |

A edição já mantém o formulário aberto, preserva os campos digitados e marca a data em vermelho. Essa parte está pronta. `app/templates/ponto/ausencias.html:251–280`

### Aprovação individual

A aprovação atualmente julga estado, documento e período parcial. Ela não possui veto de sobreposição. `app/ponto/services/ausencia.py:1260–1306`

| Recusa literal | Avaliação |
|---|---|
| `Anexo com tipo que desconta (<tipo>): reclassifique em Corrigir ou confirme que e falta mesmo.` | Explica motivo e saída. Falta identificação do registro e confirmação disponível na tela. `app/ponto/services/ausencia.py:943–948` |
| `<tipo> sem documento anexado: peca o arquivo ao colaborador ou confirme a aprovacao sem lastro.` | Explica motivo e saída. A confirmação depende da permissão da porta e do estado. `app/ponto/services/ausencia.py:954–961` |
| `A ausência #<número> mudou para «<situação>». Reabra o painel e confira antes de tentar novamente.` | **Pronta.** Identifica o registro, o motivo e o próximo ato. `app/ponto/services/ausencia.py:1142–1145` |
| `Periodo invalido: informe inicio e fim (HH:MM).` | **Pronta.** `app/ponto/views.py:2819` |
| `Periodo invalido: inicio e fim iguais.` | Falta orientar a corrigir os horários. `app/ponto/services/ausencia.py:1248` |
| `So ausencia PARCIAL tem periodo.` | Falta orientar a retirar os horários. `app/ponto/services/ausencia.py:1250` |

### Aprovação em lote

A mensagem é composta por estas frases:

- `<N> ausência(s) aprovada(s).` — `app/ponto/views.py:2410`
- `<N> recusada(s): <primeira recusa>` — `app/ponto/views.py:2412`
- `<N> bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar).` — `app/ponto/views.py:2414`
- `<N> não encontrada(s) ou já decidida(s).` — `app/ponto/views.py:2416`

**Achado:** o lote descarta o texto original do gate. Uma ausência sem documento pode receber a explicação de que tem anexo com tipo que desconta. Também perde a identificação individual das bloqueadas e das demais recusadas. `app/ponto/views.py:2388–2417`

### Gaveta da Resolver, fio e calendário

| Porta | Comportamento atual |
|---|---|
| Gaveta da Resolver | `Abrir a lista de ausências`. Encaminha à lista filtrada. A decisão acontece nas portas do painel. `app/chamados/views_resolver.py:107–123` · `app/chamados/services/resolver.py:206–216` |
| Fio do chamado de ausência | `A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.` O botão abre o registro existente. **Pronta como encaminhamento.** `app/templates/chamados/detalhe_local.html:208–219` · `app/chamados/views.py:1630–1655` |
| Calendário, abrir ausência | O chip abre o registro existente. Usa as mesmas portas de edição e aprovação. `app/templates/colaboradores/partials/_calendario_grade.html:110` |
| Calendário, Resolver dia | `Nao foi possivel resolver -- <dd/mm>: ausencia: Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` Faltam número, situação, documento e ação concreta. `app/ponto/services/veredito_celula.py:620–630` · `app/ponto/views.py:3669` |
| Calendário, Resolver em lote | `Lote (<veredito>): <N> dia(s) resolvido(s), <N> recusado(s): <falhas>`. Herda o texto da criação e limita a apresentação das falhas. `app/ponto/views.py:3673–3677` |
| Estender afastamento | `Lancar ou corrigir a ausencia de afastamento`. Encaminha à lista de ausências. `app/escala/services/cadastro_realidade.py:825–828` |
| Copiloto, prévia | `Nao da para lancar assim: ja existe <tipo> em <dd/mm/aaaa>.` Faltam número, fim, situação, documento e ação. `app/ponto/services/checar_ausencia.py:36–38` · `app/core/views_ia.py:952–962` |
| Copiloto, confirmação | `Nao lancou: <texto da exceção>`. Herda a recusa da criação. `app/core/views_ia.py:1016–1021` |

O fio também tem uma materialização de declarações que usa `retornar_mesmo_tipo`. Esse contrato permite tipos diferentes no mesmo dia e deve ser preservado. `app/chamados/services/materializacao.py:1131–1139` · `app/ponto/services/ausencia.py:607–623`

## 2. De onde sai a recusa

**O juiz já entrega a outra ausência inteira.**

- `ausencias_sobrepostas` devolve as linhas não rejeitadas que intersectam o período. `app/ponto/turnos.py:2946–2977`
- A criação escolhe a linha que efetivamente veta pelo `linha_que_veta`. A absolvição de falta justificada continua valendo. `app/ponto/precedencia.py:136–178` · `app/ponto/services/ausencia.py:622–642`
- A edição usa a última linha do juiz plural, excluindo o próprio registro. `app/ponto/turnos.py:2980–2994` · `app/ponto/services/ausencia.py:815`

**Os fatos são perdidos na montagem da exceção.** `AusenciaInvalida` guarda a mensagem e o código. Não guarda a ausência que provocou o veto. `app/ponto/services/ausencia.py:59–72`

Os leitores já transportam esse texto:

- Criação reexibe a página com `str(e)`. `app/ponto/views.py:2603–2604`
- Edição acrescenta `Nao salvou:` e entrega o campo culpado. `app/ponto/views.py:3033–3050`
- Aprovação individual entrega `str(e)`. `app/ponto/views.py:2852–2854`
- O envelope apresenta a mensagem Django ou o `HX-Trigger` do toast. `app/core/respostas.py:179–205`
- Calendário acrescenta `ausencia:` à mesma exceção. `app/ponto/services/veredito_celula.py:629–630`

### Censo atualizado

**11 códigos nomeados, mais o código vazio.**

| Código | Orientação ao admin | Fonte |
|---|---|---|
| `efeito_invalido` | Ausente | `app/ponto/services/ausencia.py:80` |
| `suprime_parcial` | Ausente | `app/ponto/services/ausencia.py:82–83` |
| `tipo_invalido` | Ausente | `app/ponto/services/ausencia.py:102` |
| `tipo_sem_faixa` | Ausente | `app/ponto/precedencia.py:96–109` |
| `tipo_nao_parcial` | Presente | `app/ponto/services/ausencia.py:85–88` |
| `ferias_derivada` | Presente, encaminha à Gestão de Férias | `app/ponto/services/ausencia.py:148–176` |
| `origem_invalida` | Ausente, contrato interno de agendamento | `app/ponto/services/ausencia.py:459–460` |
| `sobreposicao` | Incompleta, varia conforme a causa | `app/ponto/services/ausencia.py:600–642,697,751,822` |
| `estado_mudou` | Presente | `app/ponto/services/ausencia.py:1142–1145` |
| `gate_aprovacao` | Presente | `app/ponto/services/ausencia.py:943–961,1289` |
| `motivo_obrigatorio` | Presente | `app/ponto/services/ausencia.py:1562` |
| Vazio | Misto | `app/ponto/services/ausencia.py:705,1246–1250,2048–2052` |

**Resultado:** quatro códigos nomeados das portas administrativas carecem inteiramente de orientação. Somando `sobreposicao` e o código vazio, seis valores têm pelo menos uma mensagem insuficiente. A incidência real dessas recusas em produção está [nao verificado].

## 3. Menor conserto

Uma função de apresentação textual que receba **a linha já escolhida pelo juiz**, usada na criação, reabertura, edição, veto de precedência e prévia do copiloto. `app/ponto/services/ausencia.py:599,638,815` · `app/ponto/precedencia.py:546` · `app/ponto/services/checar_ausencia.py:36`

Formato proposto, com valores ilustrativos:

> Sobreposição com a ausência #5209 — Atestado — DD/MM/AAAA a DD/MM/AAAA — situação: \<estado\> — documento: \<sim/não\>. Abra a ausência #5209 em Ausências, confira o documento e corrija as datas ou cancele o lançamento repetido, se for o caso.

Os valores reais de #5209 e #5210, inclusive qual registro vetou qual, estão [nao verificado].

O formatador lê número, tipo vigente, datas, situação e presença de documento próprio ou referenciado. Para fim nulo, respeita a semântica existente de dia único ou período aberto. `app/ponto/models.py:694–710,756,806` · `app/ponto/catalogo/ausencias.py:303` · `app/ponto/turnos.py:2973–2976` · `app/templates/ponto/ausencias.html:173–174`

Há duas ressalvas:

- A mesma recusa `sobreposicao` também representa folga lançada e falta em dia sem jornada. Essas causas devem conservar suas explicações próprias. `app/ponto/precedencia.py:597–628`
- A constraint pode recusar sem uma linha fornecida pelo juiz. Nesse caminho, informar a duplicidade pela chave comprovada e orientar abrir a lista. Os demais fatos ficam desconhecidos enquanto não houver identificação segura do registro. `app/ponto/services/ausencia.py:737–751`

### Ações disponíveis

| Ação pedida | Porta existente |
|---|---|
| Abrir a outra | Sim. `?registro=<pk>` já abre o registro no drawer. `app/ponto/views.py:2221–2224` · `app/templates/ponto/ausencias.html:203–221` |
| Corrigir datas | Sim. `Editar` e `Salvar alteracoes`. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Rejeitar como repetida | Existe `Rejeitar` para ausência aberta e `Cancelar selecionadas` para cancelamento. Uma ação específica de duplicidade está [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:344–350` · `app/templates/ponto/ausencias.html:123–124` |
| Aprovar como está | O POST individual já aceita `confirmar_desconto=1`. O formulário atual carece desse botão de confirmação. A aprovação de quem aguarda documento permanece barrada pelo estado. `app/ponto/views.py:2790–2806` · `app/templates/ponto/partials/painel_ausencia.html:322–343` · `app/ponto/services/ausencia.py:1276–1289` |

Para o recorte de **só aviso**, orientar o uso dessas ações existentes pelo texto. Os leitores atuais exibem a recusa como texto simples. Tornar ações clicáveis dentro da recusa exigiria alteração adicional dos leitores. `app/templates/ponto/lancar_ausencia.html:9` · `app/templates/ponto/ausencias.html:272,318–321`

## 4. Tamanho e cruzamento

| Arquivo | Alteração estimada |
|---|---|
| `app/ponto/services/ausencia.py:599,638,815` | Formatador comum e substituição das frases. 25–40 linhas. |
| `app/ponto/precedencia.py:546` | Consumir o mesmo formatador. 5–10 linhas. |
| `app/ponto/services/checar_ausencia.py:36` | Completar a prévia. 2–4 linhas. |
| `app/ponto/views.py:2388–2417` | Preservar identificação e motivo real das recusas do lote. 10–20 linhas. |

Estimativa total de 42–74 linhas de produto, mais os testes [nao verificado]. [nao verificado]

### Testes existentes [nao verificado]

| Teste | O que cobre e deve ganhar | [nao verificado]
|---|---|
| `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43–66` | Sobreposição recusada e casos permitidos. Passar a exigir os fatos completos na mensagem. |
| `app/ponto/tests/test_aus_salvar_erro.py:43–78` | Número, data, campo culpado e formulário aberto. Acrescentar período inteiro, situação e documento. |
| `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108–143,166–191` | Escolha da linha efetivamente vetante, reabertura e constraint. Preservar a escolha. |
| `app/ponto/tests/test_veredito_view.py:127,164,194,250` | Resolver dia e lote pelo calendário. Acrescentar recusa factual. |
| `app/ponto/tests/test_gate_anexo_desconta.py:32–38` | Aprovação com confirmação. Preservar. |
| `app/ponto/tests/test_exige_doc_colab.py:21–47` | Gate de ausência sem documento. Preservar. |
| `app/ponto/tests/test_lost_update_ausencia_c16.py:55–77` | Recusa emitida fora do atomic, rollback e mensagem. Preservar. |
| `app/ponto/tests/test_ausencia_lote_honesto.py:27–37` | Resultado de lote parcial. Acrescentar identificação e motivo real. |
| `app/ponto/tests/test_bug107_justificar_falta.py:106–113,152–157` | Orientação ao colaborador para procurar o DP. Preservar essa orientação. |

### Obras em voo

O recorte proposto não inclui nenhum dos arquivos informados como pertencentes às cinco obras em voo. A Resolver e o fio já encaminham às portas existentes. `app/chamados/views_resolver.py:107–123` · `app/chamados/views.py:1630–1655`

LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA constam como pousadas na documentação da cópia. `app/docs/RELATO.md:11751–11754`

## 5. Entrada de obra

- **Já faz?** Parcialmente. O juiz já identifica a linha. A edição já mostra seu número. `app/ponto/turnos.py:2946–2977` · `app/ponto/services/ausencia.py:815–822`
- **Cabe em aviso simples?** Sim. A entrada de 23/12 determina expressamente completar a mensagem existente, sem obra própria. `app/docs/BACKLOG.md:833`
- **Quanto afeta?** Há um caso nominal registrado. Quantidade de pessoas, dias, minutos e valores exportados afetados [nao verificado]. `app/docs/BACKLOG.md:833` · `CLAUDE.md:263–269`
- **Depende de juiz em obra?** Nenhuma alteração no juiz de sobreposição é necessária. `app/ponto/turnos.py:2946–2994`
- **Teto proposto:** uma fatia de aviso, uma volta de verificação, até 80 linhas de produto em quatro arquivos. Estourado o teto, reduzir à mensagem factual de sobreposição. `CLAUDE.md:270–285`

## 6. Pedido de construção pronto

**COMPLEMENTO DE AVISO — RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER**

Entrada autorizada pela fila de 23/12. Sem obra própria. `app/docs/BACKLOG.md:833`

**ARQUIVOS**

- `app/ponto/services/ausencia.py:599,638,815`
- `app/ponto/precedencia.py:546`
- `app/ponto/services/checar_ausencia.py:36`
- `app/ponto/views.py:2388–2417`
- Testes existentes abaixo. [nao verificado]

**DECISÕES**

1. Um formatador recebe a ausência que o juiz já selecionou.
2. Mostrar número, tipo vigente, período inteiro, situação e documento.
3. Explicar a sobreposição e orientar abrir o registro, conferir e corrigir datas ou usar a rejeição/cancelamento existente.
4. Conservar a orientação adequada ao colaborador.
5. No lote, identificar cada recusa com seu motivo real.
6. Na constraint sem linha identificada, informar a duplicidade comprovada e como conferir.
7. Preservar as recusas por folga, escala, estado, documento e férias, cada qual com sua causa.

**LEITORES:** criação, edição, aprovação, lote, calendário, fio e copiloto pelos envelopes atuais. `app/ponto/views.py:2603,2852,3046,3669`

**ESCRITORES:** `criar_ausencia`, `editar_ausencia_registro` e `decidir`. Preservar transações e escritas atuais. `app/ponto/services/ausencia.py:388,793,1260`

**RED — casos previstos por leitura, execução [nao verificado]**

| RED | Por que cai hoje | Defeito a plantar |
|---|---|---|
| Criar sobre atestado multidia | Faltam número, estado e documento. `test_p2_sobreposicao_ausencia.py:43` | Omitir situação ou fim |
| Editar/estender sobre outra ausência | Mostra somente dia/mês. `test_aus_salvar_erro.py:43` | Omitir fim ou documento |
| Falta absolvida e atestado vetante | Mensagem não identifica o número do verdadeiro veto. `test_bo_atestado_range_absolve_tudo.py:108` | Exibir a falta no lugar do atestado |
| Resolver dia pelo calendário | Herda recusa incompleta. `test_veredito_view.py:250` | Voltar a entregar texto sem fatos |
| Lote com ausência sem documento | Troca a causa por anexo com desconto. `app/ponto/views.py:2389–2414` | Descartar novamente a frase do gate |
| Prévia do copiloto | Informa apenas tipo e início. `app/ponto/services/checar_ausencia.py:36–38` | Voltar à frase antiga |

**PROIBIDO:** novo juiz, nova conta de sobreposição, novo escritor, nova rota, mudança de permissões, estados, absolvições, travas ou regras de aprovação. `app/docs/LEIS.md:59–65`

**PRONTO:** mesma decisão das portas, recusa com fatos e orientação concreta, REDs demonstrados e teto respeitado.

## 7. Pergunta de lei

**Zero.**

- L-001 e L-002 determinam cura na origem e autoridade única. `app/docs/LEIS.md:59–60`
- L-003 e L-004 determinam medição e respeito ao alcance do aval. `app/docs/LEIS.md:61–62`
- ENTRADA-DE-OBRA privilegia o aviso existente e exige teto. `CLAUDE.md:259–285`
- O aval específico manda explicar os fatos e as ações sem novo predicado. `app/docs/CORTES.md:688`

A identidade Git desta cópia com o hash informado está [nao verificado]. A leitura foi concluída sem construir ou executar testes. [nao verificado]

## 27/12 01:28 · sessao 855b3d7fb3d4 · - · - · origem=Ronald (tmux)

- **Gaveta Resolver:** somente leitura. O botão “Abrir a lista de ausências” encaminha à lista filtrada, e “Abrir o atendimento” encaminha ao fio. Não há recusa própria de criação ou aprovação. `app/chamados/views_resolver.py:107-123`, `app/chamados/services/resolver.py:206-216`, `app/templates/chamados/partials/_resolver_pessoa.html:43`.
- **Fio do chamado:** “Abrir registro e validar →”, seguido de “A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.” O redirecionamento usa `?registro=<id>`. A publicação “Decidir ausência” também abre o painel existente, em modo somente decisão. `app/templates/chamados/detalhe_local.html:208-219`, `app/chamados/views.py:1630-1655`, `app/chamados/services/tarefa_do_dia.py:945-947`, `app/ponto/views.py:2104-2105`.
- **Calendário:** o chip abre a ausência existente. A ação “Justificado” ou “Não trabalhou (falta)” cria diretamente através de `criar_ausencia`. A recusa individual é “Nao foi possivel resolver -- `<dd/mm>`: ausencia: Ja existe `<tipo>` em `<data>`[ ate `<fim>`]. Procure o DP para corrigir.” No lote, “Lote (`<veredito>`): `<N>` dia(s) resolvido(s), `<N>` recusado(s): `<falhas>`”. Faltam número, situação, documento e orientação concreta. `app/templates/colaboradores/partials/_calendario_grade.html:110,155-159`, `app/templates/ponto/partials/_veredito_dia.html:47-60`, `app/ponto/services/veredito_celula.py:620-633`, `app/ponto/services/ausencia.py:635-642`, `app/ponto/views.py:3641-3642,3669-3677`.
- **Estender:** a edição já oferece data inicial, dias corridos e período indeterminado. A recusa é “Nao salvou: Sobrepoe a ausencia #`<pk>` (`<tipo>`, `<dd/mm>`). Cancele ou corrija a outra antes de salvar.” Faltam ano, fim, situação e documento. `app/templates/ponto/partials/painel_ausencia.html:145-174`, `app/ponto/views.py:2992-3024,3046-3050`, `app/ponto/services/ausencia.py:810-839`. Outra porta autônoma para extensão [nao verificado].
- **Copiloto:** “Nao da para lancar assim: ja existe `<tipo>` em `<dd/mm/yyyy>`.” A confirmação usa `criar_ausencia`, devolvendo “Nao lancou: `<erro>`”. Para a prévia herdar o conserto, ela deve consumir o mesmo formatador textual, com a linha que já seleciona. `app/ponto/services/checar_ausencia.py:35-48`, `app/core/views_ia.py:952-962,1007-1021`.
- **Fio por materialização da declaração:** usa `retornar_mesmo_tipo`, que preserva seu contrato sem veto pela sobreposição de tipos diferentes. Recusas eventuais atravessam catálogo e mensagens do fio; o motivo persistido tem limite de 240 caracteres. `app/chamados/services/materializacao.py:1131-1139,1170-1178,1970-1971,1997-2003`, `app/ponto/services/ausencia.py:607-623,691-699`, `app/chamados/models.py:3169`, `app/chamados/catalogo/recusa.py:92-107`.

Testes das portas indiretas: `app/chamados/tests/test_resolver.py:136,467,482`, `app/ponto/tests/test_chamado_ausencia_botao.py:40,47,53`, `app/ponto/tests/test_veredito_view.py:51,127,164,194,242,250,264`. RED novo sugerido para recusa factual em “Justificado” individual e em lote. Execução [nao verificado].

## 27/12 01:27 · sessao 3ea7739e99f9 · - · - · origem=Ronald (tmux)

- **Entrada:** `app/docs/BACKLOG.md:833` manda completar a mensagem na porta existente, sem obra independente. O aval original está em `app/docs/CORTES.md:688`.
- **Teto:** uma fatia, uma volta proposta. A lei exige teto escrito, sem número universal. `CLAUDE.md:270-285`; `app/docs/CORTES.md:1051`.
- **Permissão:** o proibido antigo sobre todo `app/ponto/` deixou de valer. Os arquivos ordinários de serviço, views e testes estão permitidos ao construtor em cópia autorizada. `CLAUDE.md:328-335`; `bin/codex_pergunta.sh:328-339,963`.
- **RED criação:** enriquecer as verificações existentes para exigir número, tipo, período inteiro, situação, documento e orientação, mantendo a ausência recusada fora da base. `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43-66`.
- **RED edição:** completar a fixture e a mensagem, preservando `X-Campo-Erro` e a interrupção do recarregamento. `app/ponto/tests/test_aus_salvar_erro.py:43-78`.
- **Preservar gate e concorrência:** `app/ponto/tests/test_exige_doc_colab.py:21-47`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`; `app/ponto/tests/test_lost_update_ausencia_c16.py:55-77`; `app/ponto/tests/test_lost_update_ausencia_c5.py:120-138`.
- **Preservar reabertura da mesma linha:** `app/ponto/tests/test_a4_estados_com_porta.py:324-366`.
- **Pergunta de lei:** nenhuma. L-001, L-002, L-003 e L-004 respondem origem, autoridade única, medição e alcance do aval. `app/docs/LEIS.md:59-62`. Impacto produtivo [nao verificado].

## 27/12 01:27 · sessao 24a22206464a · - · - · origem=Ronald (tmux)

O aviso textual pode ser completado nas portas existentes que efetivamente recusam sobreposição, preservando a escolha do registro pelo juiz atual (`app/ponto/services/ausencia.py:599`, `:638`, `:815`; `app/ponto/precedencia.py:546`).

A aprovação individual não possui veto de sobreposição. Acrescentá-lo mudaria a regra vigente (`app/ponto/services/ausencia.py:1260–1306`).

Há **11 códigos nomeados e o código vazio**. Quatro códigos nomeados têm mensagens sem orientação explícita nas portas administrativas: `efeito_invalido`, `suprime_parcial`, `tipo_invalido` e `tipo_sem_faixa`. `origem_invalida` depende de parâmetro interno de agendamento. O código `sobreposicao` traz orientação genérica ou incompleta. O código vazio apresenta mensagens distintas, algumas insuficientes (`app/ponto/services/ausencia.py:70–112`, `:458–460`, `:600–642`, `:819–822`, `:1246–1250`).

Os testes existentes mais diretamente aplicáveis são `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43`, `app/ponto/tests/test_aus_salvar_erro.py:43`, `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108` e `app/ponto/tests/test_bug107_justificar_falta.py:106`. A última prova exige preservar a orientação ao colaborador de procurar o DP.

A constraint de duplicidade conserva uma recusa própria, sem registro selecionado. A mensagem precisa reconhecer essa limitação enquanto preserva o HTTP 409 e a limpeza do anexo (`app/ponto/services/ausencia.py:735–751`; `app/ponto/tests/test_lost_update_ausencia_c5.py:247–278`).

## 27/12 01:19 · sessao 13b2ebe26ea1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, medir consultas e despachar verificador | onde: app/folha/views_gestao.py:136

## Entrega A1

Implementação nos oito caminhos explicitamente enumerados no brief, incluindo os testes R1–R14. Conferência estática de sintaxe dos quatro módulos Python e `git diff --check` concluídas. [nao verificado]

A execução dos REDs, mutantes, suíte, consultas SQL e navegador permanece **[nao verificado]**, conforme as restrições desta chamada. [nao verificado]

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D1 — Fonte única | `app/folha/views_gestao.py:138` | R1, R14 |
| D2 — Autoridade dos números | `app/folha/views_gestao.py:149` | R1, R2 |
| D3 — Cura das pílulas | `app/folha/retrato_folha.py:1077` | R6 |
| D4 — Motivos recolhidos | `app/folha/views_gestao.py:68` | R1 |
| D5 — Expansão do motivo | `app/folha/views_gestao.py:72` | R2 |
| D6 — Pessoa e detalhe individual | `app/folha/views_gestao.py:31,42,85` | R4, R9 |
| D7 — Paginação de 50 | `app/folha/views_gestao.py:83` | R7 |
| D8 — Filtros cumulativos | `app/templates/folha/gestao.html:11` | R3, R8 |
| D9 — Período | `app/folha/views_gestao.py:42` | R5 |
| D10 — Entram e Rescisão | `app/folha/views_gestao.py:66` | R6, R7 |
| D11 — Portas protegidas | `app/folha/urls.py:8–10`, `app/folha/views_gestao.py:173–191` | R9, R10 |
| D12 — Histórico e estados do retrato | `app/folha/views_gestao.py:151,169`, `app/templates/folha/gestao.html:36` | R10, R11 |
| D13 — PDF integral | `app/folha/views_gestao.py:143,166` | R12 |
| D14 — Projeção sob demanda | `app/folha/views_gestao.py:83–100` | R13, R14 |
| D15 — Duas cascas | `app/templates/folha/gestao.html:1` | R10, R15 devido |
| D16 — Lote A1 | `app/folha/tests/test_gestao_folha.py:371–793` | R1–R14 escritos |

## Portas

| Endereço GET | Nome |
|---|---|
| `/folha/gestao/` | `folha:gestao_folha` |
| `/folha/gestao/motivo/` | `folha:gestao_motivo` |
| `/folha/gestao/pessoa/<int:colab>/` | `folha:gestao_pessoa` |

Parâmetros comuns de recorte: `empresa`, `mes`, `ano`, `f`, `tipo`, `dono`, `saldo`, `de`, `ate`, `de_data`, `ate_data`, `praca`, `posto`, `escala`, `estado`, `q`, `comp`. A apresentação utiliza `aberto`, `pagina`, `pessoa`. A casca utiliza `app=1`. (`app/folha/views_gestao.py:48,136`, `app/folha/views_retrato.py:233`)

As portas de fragmento redirecionam o GET direto ao documento canônico após as guardas. O HTMX recebe o parcial e `HX-Push-Url` canônico. A restauração do histórico recebe documento inteiro. (`app/folha/views_gestao.py:151–169`)

## RED-CERTO — defeitos a plantar

Todos os testes abaixo estão em `app/folha/tests/test_gestao_folha.py`. A falha na BASE e a morte dos mutantes são previstas por leitura do código. Execução **[nao verificado]**.

| RED | Linha | Motivo do vermelho na BASE | Mutante a plantar — antes → depois |
|---|---:|---|---|
| R1 | 418 | Projeta as 14 pessoas imediatamente | `_linha` somente na página → projetar previamente todo `rec['vis']` |
| R2 | 443 | Inexiste expansão manual de cabeçalho | `recortar(rec['vis'], {'tipo': tipos})` → abrir todo o recorte |
| R3 | 457 | Limpar busca materializa toda a lista | Usar o `tipo` explícito → ampliá-lo aos tipos do motivo |
| R4 | 472 | Detalhes vêm antecipados e escala inexiste na projeção | `_detalhe` somente na pessoa aberta → montar para todas, ou trocar a linha recebida, ou preencher Dias vazio com zero |
| R5 | 500 | Inexiste porta de detalhe individual | `motivos_diarios` com limites → chamada sem os limites |
| R6 | 512 | Motivos desaparecem em Entram e Rescisão | `ligado['f'] = ['bloqueado']` → remover essa atribuição |
| R7 | 537 | Materializa toda a lista | Recortar antes de `Paginator` → paginar antes de recortar, ou repetir página 1 |
| R8 | 571 | Inexistem página e expansão manual | `_estado_url` com recorte integral → retirar praça, período ou responsável |
| R9 | 610 | Inexistem portas novas | Guarda com ambas as permissões → retirar uma delas, ou buscar a pessoa fora da página |
| R10 | 637 | GET direto com `parcial=1` retorna fragmento | `rec['url'] = reverse(...)` → conservar `request.path`, ou incluir `parcial=1` no histórico |
| R11 | 678 | Retrato velho materializa os detalhes | Incluir barra no parcial → omitir o aviso de frescor, ou chamar classificador quando ausente |
| R12 | 701 | Inexistem página 2 e detalhe individual | `pdf_recorte` integral → acrescentar `aberto`, `pagina` ou `pessoa` ao PDF |
| R13 | 727 | `_linha` e `motivos_diarios` chamados para todo o recorte | Projetar dentro de `for linha in pagina` → projetar antes do paginator |
| R14 | 747 | Inexistem portas paginadas sob a guarda | Consumir `_escala` → consultar escala individualmente, ou classificar na expansão |

## Custo

Contagens esperadas de projeção, explicitamente exigidas pelo R13 (`app/folha/tests/test_gestao_folha.py:727`).

| Estado | Linhas projetadas | Detalhes |
|---|---:|---:|
| Fechado, 5.000 pessoas | 0 | 0 |
| Motivo aberto | 50 | 0 |
| Uma pessoa aberta | 50 | 1 |
| Última página de 51 pessoas | 1 | 0 |

R14 instrumenta `CaptureQueriesContext` com preferência previamente estabelecida, discriminando consultas totais, consultas da preferência e demais consultas (`app/folha/tests/test_gestao_folha.py:760–784`).

| Recorte | Consultas com 1 pessoa | Consultas com 50 pessoas |
|---|---|---|
| Uma empresa e competência | [nao verificado] | [nao verificado] |
| Todas as empresas, mesma competência | [nao verificado] | [nao verificado] |

O mesmo teste compara tela fechada com 1 e 5.000 pessoas. As medições ficam devidas à sessão autorizada a executar os testes. [nao verificado]

## Testes existentes ajustados [nao verificado]

Em `app/folha/tests/test_gestao_folha.py`:

- Linha 118 — comparação dos três baldes com o Fechamento, usando o total integral e a união dos motivos abertos.
- Linha 144 — desligar motivo verifica 14 pessoas no recorte e nenhuma linha projetada.
- Linha 184 — preserva as asserções de posto, motivo, responsável, LED e dias mediante abertura individual.
- Linha 200 — verifica o detalhe diário e agregado da pessoa selecionada.
- Linha 250 — verifica o endereço da gaveta após abrir o motivo.
- Linha 341 — permite reutilizar `recortar` na apresentação do motivo. R14 acrescenta a guarda dinâmica da porta única.

## R15 — segunda chamada

O teste existente `SmokeGestaoFolhaTest.test_do_numero_a_pessoa_e_ao_historico` precisa adequar a fixture de `parcial=1` para enviar `HX-Request: true` e transmitir os cabeçalhos da resposta à sonda. A fixture atual solicita o parcial sem esse cabeçalho e simula respostas XHR sem cabeçalhos. (`app/folha/tests/test_smoke_gestao_folha.py:39–43,151`)

Falha prevista na atualização da barra após mudar empresa **[nao verificado]**.

A prova real das quatro combinações de casca e largura permanece devida ao R15.

**LEI-AKITA:** origem=app/folha/views_gestao.py:136, testemunha=app/folha/views_retrato.py:132, RED=R1–R14, quem-mais-le=Fechamento e PDF (`app/folha/views_retrato.py:297,375`), juizes novos=0, padrao=CQRS com projecoes reconstruiveis.

## 27/12 01:10 · sessao 3a59e0fef751 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: app/templates/escala/wizard_tipo_escala.html:461

- Marcos lidos de `CelulaDia.chaves_do_turno()`, incluindo o segundo par de pausa (app/escala/services/cadastro_tipo.py:350).
- Campo `posto` inicializado com `Posto.objects.none()` (app/core/views_config.py:457).
- Caso de origem e dado estranho cobertos por `test_hpd_so_mudanca_de_marco_exige_motivo`, incluindo a trilha (app/escala/tests/test_carga_do_tipo.py:243).
- Mutante: restaurar a tupla literal. Detectores: teste novo e `test_MORDE_a_ordem_do_turno_tem_UM_dono` (app/escala/tests/test_celula_segundo_intervalo.py:209).
- Mutante: percorrer todos os campos do dia. O dado estranho dispararia indevidamente a exigência de motivo (app/escala/tests/test_carga_do_tipo.py:253).
- Mutante: restaurar `queryset=None`. Detector: `test_mypy_zero` (app/core/tests/test_contract_mypy.py:19).
- O segundo par por dia passa a influenciar a comparação e a trilha, enquanto a soma e a validação continuam lendo o primeiro par (app/escala/services/cadastro_tipo.py:392, app/escala/models.py:362,735,1041).
- **Achado:** o wizard serializa somente quatro marcos. Se houver segundo par gravado no HPD, salvar pela tela poderá removê-lo e exigir motivo. Existência desse cadastro em produção [nao verificado] (app/templates/escala/wizard_tipo_escala.html:461).
- Sintaxe dos três arquivos conferida. RED, mutantes e suite [nao verificado]. [nao verificado]
- LEI-AKITA: origem=app/escala/models.py:1928, testemunha=app/escala/services/cadastro_tipo.py:350, RED=app/escala/tests/test_carga_do_tipo.py:243, quem-mais-le=app/escala/models.py:735, juizes novos=0, padrao=fonte unica.

## 27/12 01:08 · sessao e83ca9a09a33 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e mutante | onde: app/core/tests/test_supervisao_campo.py:218
- Criado posto em Curitiba antes do laço, preservando todas as asserções (linhas 219–231).
- Acrescentada a asserção de Londrina sem posto (linha 232).
- Mutante: retirar `if praca_id in pracas else ''` de `app/core/views_painel_campo.py:117` deve derrubar a nova asserção. Execução [nao verificado].
- Censo dos três diretórios: nenhum outro teste incorreto encontrado. O smoke já cobre intencionalmente praça inativa e `todos` (app/core/tests/test_smoke_supervisao_campo.py:579–601).
- LEI-AKITA: origem=app/core/tests/test_supervisao_campo.py:218, testemunha=app/core/views_painel_campo.py:109–117, RED=app/core/tests/test_supervisao_campo.py:232, quem-mais-le=app/core/tests/test_smoke_supervisao_campo.py:579, juizes novos=0, padrao=Single Source of Truth.

## 27/12 01:07 · sessao 936cb9439e07 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e medir nas duas pistas | onde: app/core/tests/test_smoke_chromium.py:107

Construção do lote 1 entregue. [Relatório completo r.md](/tmp/tmp.lRmGl1bDSz/r.md).

## Dúvida do aval

- Os 15 estouros têm stdout vazio e terminam, na saída fornecida, no registro de CORS de `/hora/`. (x_5)
- São 13 páginas `smoke-decidir`, uma `smoke-resolver` e uma `smoke-painel`. (x_5)
- Três nomes de teste estouraram nas duas máquinas. (x_5) [nao verificado]
- Pista teve 6/515 estouros e pista3 teve 9/959. A pista apresentou maior incidência de jobs pequenos demorados. (x_5:1-3)
- A chegada ao veredito e a causa específica das 15 paradas permanecem [nao verificado].
- A cura atua na porta compartilhada pelas duas máquinas. (`app/core/tests/test_smoke_chromium.py:107-145`)

## Decisões

| Decisão | Implementação | Prova pendente |
|---|---|---|
| S-1 | Driver CDP existente generalizado. `smoke_feriado_chromium.js:48-83` | R1 e testes existentes do protocolo | [nao verificado]
| S-2 | Assinatura e retorno de `abre` preservados. `test_smoke_chromium.py:107-145` | R8 e três obras em voo |
| S-3 | Binding `smokeRegistra` com `pronto:true`, respeitando nó provisório. `smoke_feriado_chromium.js:253-267` | R2 |
| S-4 | Janela de observação de console após veredito, com filtro anterior. `smoke_feriado_chromium.js:82`, `test_smoke_chromium.py:144` | R6 |
| S-5 | Tempo real e prazo externo de 120 s. `smoke_processo.py:12`, `smoke_feriado_chromium.js:270` | R3, R7 |
| S-6 | Perfil exclusivo e recolhimento do grupo no `finally`. `test_smoke_chromium.py:134`, `smoke_processo.py:67-75` | R1, R3, R4, R7 |
| S-7 | Rede fechada e navegação HTTP local. `smoke_feriado_chromium.js:20-29,239-250` | Testes existentes de Resolver portas e Drawer atraso | [nao verificado]
| S-8 | Janela de console condicionada ao sinal terminal. `smoke_feriado_chromium.js:76-83` | R1, R2, R3, R7 |

Todos os resultados de execução estão [nao verificado].

## Censo dos chamadores na BASE

| Publica uma vez, no fim | Arquivo e linha |
|---|---|
| Chromium | `core/tests/test_smoke_chromium.py:168,215` |
| Resolver | `core/tests/test_smoke_resolver.py:111,337` |
| Supervisão | `core/tests/test_smoke_supervisao_campo.py:349` |
| Painel | `core/tests/test_smoke_painel_campo.py:96` |
| Gaveta | `core/tests/test_smoke_gaveta_do_posto.py:204` |
| Largura | `core/tests/test_largura_cheia_campo_resolver.py:55` |
| HX | `core/tests/test_hx_nao_se_captura_no_load.py:146` |
| Toast | `core/tests/test_toast_le_o_motivo.py:93` |
| Setas | `core/tests/test_setas_voltar_origem.py:206` |
| Atalho HE | `chamados/tests/test_atalho_he_na_central.py:622` |
| Resolver decide | `chamados/tests/test_resolver_decide.py:1366,1404` |
| BO rótulo | `chamados/tests/test_bo_rotulo_encerrado.py:266` |
| Calendários | `colaboradores/tests/test_calendario_na_gaveta.py:107`, `test_calendario_sete_colunas.py:159` |
| Chip | `colaboradores/tests/test_chip_ausencia_duas_linhas.py:199` |
| Feriado | `colaboradores/tests/test_feriado_botao_cortado.py:232` |
| O122 | `colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:378` |
| Pílulas | `colaboradores/tests/test_ui_pilulas_quebram_linha.py:70` |
| Vínculo | `colaboradores/tests/test_ui_vinculo_mostra_calendario.py:407` |
| Tipos escala | `escala/tests/test_o122_etapa1_barra_em_tipos.py:122` |
| Folha | `folha/tests/test_fechamento_para_folha.py:21`, `test_retrato_folha_smoke_chromium.py:263`, `test_smoke_gestao_folha.py:146,158` |
| Ponto | `ponto/tests/test_camera_alternativa_previa.py:172`, `test_o10d_troca_no_navegador.py:150`, `test_pergunta_da_batida_repetida.py:141`, `test_smoke_gestao_he_cascata.py:201`, `test_tela_diz_o_que_o_servidor_disse.py:131` |
| HTTP | `core/tests/navegador_com_portas.py:146` |

| Troca o texto depois | Escritor BASE |
|---|---|
| Fio geofence | `core/tests/test_smoke_chromium_fio_geofence.py:58-88` |
| Círculo geometria | `core/tests/test_circulo_de_bater_geometria.py:73-76` |
| Raiz disputa | `folha/tests/test_raiz_disputa_col476.py:41-90` |

**Achado:** as três sondas que trocam texto estão fora de ARQUIVOS. A indicação explícita de fim nelas permanece pendente, conforme os escritores acima.

## Tempo real

Cada abertura passa a custar o tempo até o veredito, mais 4 s de observação e o tempo de lançamento e limpeza. (`smoke_feriado_chromium.js:76-82`)

As sondas com temporizadores, respectivos atrasos programados e referências estão discriminadas no [r.md](/tmp/tmp.lRmGl1bDSz/r.md). Durações reais por abertura [nao verificado].

## Porta pronta para o lote 2

Em `app/core/tests/test_smoke_chromium.py:120`:

```python
abre_por_veredito(
    caminho, largura=None, altura=768, *,
    http=False,
    limite_s=PRAZO_SMOKE_CHROMIUM_S,
    id_veredito='HX-VEREDITO',
    cenario=None,
    observacao_ms=4000,
)
```

Exemplo para `app/core/tests/test_smoke_clique_comunicado_criar.py:73-79`, após a própria sonda indicar conclusão:

```python
veredito, _ = abre_por_veredito(
    caminho, id_veredito=VEREDITO
)
return html.unescape(veredito)
```

## RED e mutantes

Motivos previstos pelo código. Execução [nao verificado].

| RED | Falha prevista na BASE | Mutante |
|---|---|---|
| R1 :122 | Dublê entrega DOM e permanece vivo até o prazo | Remover `process.exit(0)` ou limpeza final do grupo |
| R2 :126 | Retorna INICIO | Remover a guarda `data-smoke-pendente` |
| R3 :130 | Retorna None sem diagnóstico de prazo | Remover a exigência `ultima.pronto` |
| R4 :134 | Retorna None após saída 7 | Remover listener `exit` |
| R5 :140 | Retorna OK | Substituir o veredito recebido por OK |
| R6 :145 | Perde erro posterior | Publicar imediatamente, suprimindo a janela de console |
| R7 :152 | Retorna None sem diagnóstico de prazo | Remover a guarda `navegou` |
| R8 :161 | Navegador real envolvido pelo dublê de encerramento atinge prazo | Restaurar abertura por `--dump-dom` |

Referência dos oito testes: [test_smoke_veredito_encerra.py](/home/ronald/wt-codex-smoke-navegador-nao-fecha-005005/app/core/tests/test_smoke_veredito_encerra.py:122). [nao verificado]

O selo exige também o recolhimento final pelo mesmo callback do prazo. Mutante: apagar a chamada final de `encerra_grupo()`. (`test_selo_smoke_processo.py:2238`)

## Entrega à sessão

- AST dos quatro arquivos Python conferido.
- `git diff --check` passou. [nao verificado]
- `find . -name __pycache__` vazio.
- Sintaxe JS [nao verificado], pois Node está indisponível no ambiente.
- RED, mutantes, suíte, navegador real e medições nas duas pistas [nao verificado]. [nao verificado]

A sessão deve medir chegada do sinal terminal, equivalência dos vereditos, duração, pedidos pendentes e recolhimento de processos nas duas máquinas.

**Except/fallback novos no diff: 0.** Há um `suppress(ProcessLookupError)` exclusivamente no teardown do dublê (`test_smoke_veredito_encerra.py:102-120`).

## 27/12 01:06 · sessao 78a71165ce32 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir custo com o verificador | onde: app/chamados/juizes.py:1203

Construção do lote 1 nos cinco arquivos autorizados. Validação sintática por AST concluída. REDs, mutantes e suite [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | RED |
|---|---|---|
| 1.1 | Apresentador comum em `app/chamados/services/resolver_caso.py:143` | 1.1, 1.7 |
| 1.2 | Âncora, pergunta padrão e presença de batida pelo juiz em `app/chamados/services/resolver_caso.py:57`, `:350` | 1.2, 1.3 |
| 1.3 | Pertencimento de GPS e ausência em `app/chamados/services/resolver_caso.py:122`, `:135` | 1.4, 1.5, 1.6 |
| 1.4 | HE utiliza o apresentador comum com os minutos do calendário em `app/chamados/services/resolver_he.py:70` | 1.7 |
| 1.5 | Seleção comum do fato e competência em `app/chamados/juizes.py:2663`, `:2669`, `:2718` | 1.8, 1.9 |
| 1.6 | Chegou e viu da pergunta selecionada em `app/chamados/services/resolver_caso.py:390`, `app/chamados/services/pergunta_no_aparelho.py:59` | 1.10, 1.11 |
| 1.7 | Carga coletiva em `app/chamados/services/resolver_caso.py:358`, com o limite de custo abaixo | Custo e só leitura |

## Contrato para o lote 2

- `enriquecer_casos(casos, *, agora, dias)` devolve os casos na mesma ordem, acrescentando `frase`, `competencia` e `no_aparelho`. `dias` recebe o mapa original de `dias_do_fato`. Na HE, fornecer `competencia_he=(mes, ano)`. `app/chamados/services/resolver_caso.py:358`
- `competencias_dos_chamados(chamados, *, agora, dias=None, vivas=None, ausencias=None)` devolve o mapa por PK com `CompetenciaDoChamado` ou `None`. `app/chamados/juizes.py:2718`

## Custo

Contas previstas pelos testes em `app/chamados/tests/test_resolver_lista_autoridades.py:224`, `:246`, `:293`.

| Massa | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Batida, mesma empresa e competência | C + 1 | C + 1 |
| Motivos misturados, duas empresas e competências | C + 1 | C + 6 |
| HE | 0 | 0 |

C representa as consultas comuns do cenário de batida. Total absoluto e execução [nao verificado].

**Achado de custo:** a carga C6 percorre as competências da janela por empresa. No cenário misto, são quatro consultas K7 contra uma no caso isolado, além das duas cargas de GPS e ausência. `app/chamados/juizes.py:1203`, `app/chamados/services/tarefa_do_dia.py:599`

Perguntas legadas sem dia conservam a leitura avulsa do C6, com potencial de crescimento por pergunta. A carga existente de testemunhas pressupõe dia datado no ramo de hora. Frequência desse cenário em produção [nao verificado]. `app/chamados/juizes.py:2706`, `app/chamados/services/carga_pergunta_viva.py:126`

## REDs e mutantes

Todos em `app/chamados/tests/test_resolver_lista_autoridades.py`. As montagens utilizam abertura, emissão e gaveta pela rota. O motivo de RED na BASE é a ausência do enriquecedor e das autoridades coletivas requeridas. Falhas efetivas e mortes dos mutantes [nao verificado].

| RED | Linha | Mutante a conferir |
|---|---:|---|
| 1.1 | 58 | Contar existência de célula como batida. |
| 1.2 | 66 | Usar dia civil ou incluir retratadas. |
| 1.3 | 87 | Agrupar pelo container ou ignorar precedência do dia. |
| 1.4 | 98 | Suprimir complemento de GPS ou aceitar batida alheia. |
| 1.5 | 109 | Retirar guarda de dono ou raiz, ou preencher o intervalo inteiro do documento. |
| 1.6 | 125 | Identificar exceção somente pelo módulo ou pela ausência de GLPI. |
| 1.7 | 152, 293 | Restaurar formatador independente ou desconsiderar minutos do calendário e competência do recorte. |
| 1.8 | 160 | Derivar competência pelo booleano pago ou julgar perguntas que não mudam esse booleano. |
| 1.9 | 171 | Usar âncora visual, pergunta morta ou mês civil no C14. |
| 1.10 | 191 | Mostrar qualquer pergunta pendente ou a chegada mais recente. |
| 1.11 | 205 | Converter falha de leitura em ausência de registro. |
| Custo | 224, 246 | Executar C14 singular ou carregar batidas individualmente dentro do laço. |

**Entrega para conferência:** cura e REDs escritos. O requisito de custo estritamente fixo permanece com o achado acima.

## 27/12 01:05 · sessao 3e0c5074e210 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir o estoque alcancavel da D3 | onde: CLAUDE.md:263

**A D3 continua faltando na main.** O terminal validado por `fato_ocupado` sem lastro permanece fora da correção, inclusive pela supervisão. O Vigia o contabiliza. Há prova do defeito no código, mas o volume atual é [nao verificado]. `app/chamados/juizes.py:1962`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`.

## 1. O que a main faz hoje

### Conferência de cada trecho de x_2

| Trecho guardado | Situação na main |
|---|---|
| `motivo_fora_da_reabertura_de_fato_ocupado` | Não existe mais. A classificação de alcance da D3 ficou por construir. `app/chamados/juizes.py:1962` |
| `perguntas_corrigiveis` | Existe sem `pela_supervisao`. Seleciona respondidas com texto, exclui desligamento e aplica `pergunta_sem_lastro_ou_viva`. `app/chamados/juizes.py:1694`, `:1962` |
| `corrigiveis_sob_a_trava` | Existe, relê a disputa sob a trava e chama o seletor comum. `app/chamados/services/acoes_disputa.py:112` |
| `respostas_que_o_reabrir_apaga` | Existe, usa o mesmo seletor e memoriza a contagem por disputa durante a renderização. `app/chamados/templatetags/chamados_tags.py:252` |
| `fatos_ocupados_sem_lastro` | Existe. Devolve `False`, `None`, `outros` e `total`. Exclui a âncora `data_hora`. Faltam os motivos de alcance da D3. `app/chamados/services/vigia_fio.py:871` |
| `competencia_do_dia_entregue` | Existe e compõe `janela_atual` com K6. Responde `None` quando falta dia e aceita memo por competência. `app/chamados/services/vigia_fio.py:839` |
| `vigiar_fio_morto` | Imprime o estoque como informativo, expressamente remetendo a reabertura à D3. Não alarma. `app/chamados/management/commands/vigiar_fio_morto.py:236` |

Os testes também refletem a redução de escopo. [nao verificado]

| Arquivo de teste de x_2 | Contrato atual | [nao verificado]
|---|---|
| `test_a27_recusa_com_dono.py` | Mede o estoque independentemente da possibilidade de reabertura. `app/chamados/tests/test_a27_recusa_com_dono.py:603` |
| `test_saida_noturna_c45_sem_banco.py` | Preserva o terminal nas duas portas e permite corrigir resposta normal em competência entregue. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`, `:458` |
| `test_e4a2_c5_memoria.py` | Espera a linha informativa do Vigia, sem os novos baldes. `app/chamados/tests/test_e4a2_c5_memoria.py:129`, `:157` |
| `test_ui_resposta_diz_o_que_e.py` | As duas cascas chamam o seletor sem argumento de supervisão. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:257` |
| `test_fio_mudo_placar.py` | Estoque informativo, sem esperado zero. `app/core/tests/test_fio_mudo_placar.py:34`, `:282` |

### Quem consegue reabrir hoje

| | Colaborador | Supervisão |
|---|---|---|
| Resposta normal corrigível | Sim, até duas solicitações. | Sim, sem esse limite. |
| Terminal materializado e validado por `fato_ocupado`, sem lastro | Não. | Não. |
| Seletor | `perguntas_corrigiveis` | O mesmo `perguntas_corrigiveis` |

`app/chamados/models.py:2700`, `:2730`, `app/chamados/views.py:1489`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`.

- **Colaborador:** usa `reabrir_por_colab`, pela porta HTML ou API. Pode ver o terminal como “Encerrado — ja havia batida registrada”. O botão de solicitar correção pode aparecer mesmo sem resposta efetivamente corrigível. Nesse caso, a porta devolve “Nenhuma resposta para corrigir”, preservando o contador. `app/chamados/urls.py:22`, `app/api/urls.py:94`, `app/templates/chamados/partials/_card_atendimento.html:79`, `app/chamados/models.py:2768`, `app/chamados/views.py:1483`.
- **Supervisão:** usa o POST `reabrir_disputa_supervisao`, pelo modal ou detalhe. Vê a resposta validada e a contagem de respostas que serão apagadas. O terminal isolado anuncia zero. O POST reconfere a quantidade sob trava e preserva o terminal. `app/chamados/urls.py:23`, `app/templates/chamados/partials/modal_fio.html:209`, `:412`, `app/templates/chamados/detalhe_local.html:322`, `app/chamados/views.py:1545`.

**Brecha adicional:** um terminal anômalo materializado, com resposta composta e sem validação composta, pode entrar pelo seletor comum das duas portas. O C6 julga o degrau da resposta antes das vias de identidade. Sua incidência em produção é [nao verificado]. `app/chamados/juizes.py:1599`, `:1619`.

### O que já foi curado

- A própria SAIDA-NOTURNA, em D1+D2, cercou a produção de novos terminais de marco por `fato_ocupado` sem luz confirmada. A âncora mantém tratamento próprio. `app/chamados/models.py:3837`, `:3902`.
- A K1 da ORDEM-CADASTRO-CELULA trouxe o juiz `competencia_ja_paga`, que considera TXT vigente e pagamento externo. Seus leitores de cobrança já existem. O seletor de reabertura continua sem esse juiz. `app/folha/services/competencia_paga.py:23`, `app/chamados/services/cobranca_folha.py:78`, `app/chamados/juizes.py:1962`.

## 2. ENTRADA-DE-OBRA — PARADA 3

**(1) Já faz ou é produção?**

É um defeito estrutural de alcance. A supervisão não consegue devolver à correção o terminal validado sem lastro. Validar, Corrigir e Rejeitar também esbarram na validação existente. `app/chamados/services/validacao.py:780`, `:1031`, `app/chamados/services/acoes_disputa.py:344`.

**(2) Quanto afeta?**

Colaboradores, dias, perguntas alcançáveis e minutos por competência [nao verificado].

Os casos históricos do BACKLOG identificam a origem do defeito. Os números dos testes são de fixtures. Nenhum deles mede o estoque atual pela função real. `app/docs/BACKLOG.md:2651`, `app/chamados/tests/test_a27_recusa_com_dono.py:603`.

Menor sonda de leitura:

1. Chamar `fatos_ocupados_sem_lastro(empresas=None)`. Saída: PKs por luz e total. `app/chamados/services/vigia_fio.py:871`.
2. Carregar esses PKs com disputa, colaborador, empresa, célula e decisões. Consultar `perguntas_corrigiveis`, `dia_da_pergunta_trancado`, `q_respondida_com_texto` e `pergunta_respondida(DecisaoPergunta.composta(p))`. Saída: alcance atual e motivos de exclusão. `app/chamados/juizes.py:1092`, `:1745`, `:1777`, `:1962`.
3. Para cada dia conhecido, chamar `janela_atual(dia, empresa)` e `competencias_ja_pagas(triplas, fontes=True)`. Saída: competência aberta, TXT vigente ou pagamento externo. Agrupar por causa, empresa, competência, colaboradores distintos e dias. Conferir o universo inteiro e a competência anterior. `app/ponto/janelas.py:72`, `app/folha/services/competencia_paga.py:30`, `CLAUDE.md:263`.
4. Para investigar dinheiro já exportado, usar os colaboradores encontrados como entrada de `recalcular_fechamento_mes`, com `somente_leitura=True`, `retornar_objeto=True` e `calcular_devido=True`. Comparar devido, gravado e TXT vigente. A atribuição de eventual diferença à D3 exige prova própria. `app/ponto/services/fechamento.py:654`, `app/folha/services/vigia_txt.py:120`.

**(3) Cabe em saída existente?**

- Competência entregue ou paga fora — lista textual ao DP. `app/docs/CORTES.md:798`.
- Competência aberta — lista ao admin e tratamento pela porta existente quando alcançável. `app/docs/CORTES.md:798`, `app/colaboradores/services/calendario.py:93`.
- Para devolver especificamente o terminal validado à correção, o aviso do Vigia é insuficiente e a porta atual não o alcança. `app/chamados/management/commands/vigiar_fio_morto.py:236`, `app/chamados/juizes.py:1962`.

Abaixo de dez colaboradores e sem dinheiro errado já exportado, vale a saída simples prevista na ENTRADA-DE-OBRA. `CLAUDE.md:268`.

**(4) Cruza arquivo ou juiz de obra viva?**

| Obra | Cruzamento |
|---|---|
| CENTRAL-DE-ACAO-GAVETA | Compartilha `acoes_disputa.py`. Seu escopo atual trata Validar, Corrigir e Recusar. Reabrir pertence ao Mais posterior. `app/docs/CORTES.md:2063`, `:2074` |
| CENTRAL-DE-ACAO-LISTA | Compartilha `juizes.py`, pelo leitor `competencia_do_chamado`. `app/docs/CORTES.md:2139`, `:2148` |
| GESTAO-DE-CAMPO-PAGINA-UNICA | Trabalha as contas e portas de `estrutura.py`. `app/docs/CORTES.md:2219` |
| FOLHA-GESTAO-ETAPA-2 | Trabalha apresentação e portas existentes da folha. `app/docs/CORTES.md:2214` |
| EC141-JORNADA-42H-1012-1110 | Trabalha carga semanal e cadastro de escala. `app/docs/CORTES.md:2310` |

Há cruzamento de arquivos com GAVETA e LISTA, exigindo coordenação. Nenhum dos cinco contratos escritos unifica o seletor da D3 ou K10. Os diffs das cópias vivas são [nao verificado].

**(5) Que teto?**

Proposta, caso a medida justifique a abertura: **uma fatia, uma volta de verificador, zero juízes novos**, utilizando a porta e o escritor existentes. Estourado o teto, saída do item (3). `CLAUDE.md:277`, `app/chamados/services/disputa_emissao.py:1801`.

## 3. Competência entregue — grava alguma coisa?

**Sim, quando a pergunta é uma resposta normal corrigível.** Há inclusive teste ORM escrito para as duas portas em competência entregue. `app/chamados/tests/test_saida_noturna_c56_ancora.py:149`.

O caminho de escrita é:

1. Colaborador ou supervisão chama `reabrir_para_correcao`. `app/chamados/models.py:2807`, `app/chamados/views.py:1553`.
2. Grava `DecisaoPergunta` de reabertura com a foto da resposta anterior. `app/chamados/services/disputa_emissao.py:1871`.
3. Limpa resposta, validação e carimbo da pergunta. `app/chamados/services/disputa_emissao.py:1890`, `app/chamados/models.py:4095`.
4. Acorda a célula e pode emitir `EventoCelula`, sem pedido explícito de recálculo financeiro. `app/chamados/models.py:4042`, `app/ponto/portas/celula.py:1726`, `app/chamados/reconciliador.py:1699`.

**Gravidade:** a reabertura altera estado persistente e trilha. O escritor não altera diretamente Batida, TXT ou FechamentoMensal. Consequência financeira efetiva [nao verificado]. `app/chamados/services/disputa_emissao.py:1858`, `:1892`.

Para o terminal validado da D3, a main atualmente impede essa escrita pelo seletor comum. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:442`.

## 4. Pergunta de lei

Leis candidatas lidas:

- **L-001 a L-004, L-007, L-020 e L-061:** autoridade única, medida real, trilha e confirmação do fato. `app/docs/LEIS.md:59`, `:65`, `:71`, `:97`.
- **L-099 e L-130:** responsabilidade pelo defeito e integridade da resposta e da sua reabertura. `app/docs/LEIS.md:124`, `:153`.
- **L-050, L-092, L-113 e seu complemento:** alcance da correção, gravado, guarda e competência exportada. `app/docs/LEIS.md:93`, `:127`, `:160`.
- **CORTE-RESSUSCITAR-TEM-DONO:** pergunta ressuscitada em competência aberta tem dono admin. Entregue ou paga fora vai à lista do DP. `app/docs/CORTES.md:798`.
- **FIO-EXPORTADA-X-O44 e GERAR-TXT-NAO-FECHA-2112-1140:** o TXT não impede genericamente a correção administrativa do dia. `app/docs/CORTES.md:677`, `:1068`.
- **CORTE do juiz K10 e redução da K1:** pagamento é julgado pela autoridade única, incluindo pagamento externo. `app/docs/CORTES.md:769`, `:1558`, `app/docs/LEIS.md:647`.
- **SAIDA-NOTURNA-D3-COMPETENCIA-PAGA:** determina que a D3 leia o juiz de competência paga. `app/docs/BACKLOG.md:3367`.

**Perguntas de lei novas: zero, no recorte declarado da D3.** Adoto o corte de dono da pergunta ressuscitada para a devolução do terminal sem lastro, preservando a lei geral de correção administrativa do dia. A distinção importa porque o POST de reabertura devolve perguntas ao colaborador. `app/docs/CORTES.md:798`, `:1068`, `app/chamados/views.py:1576`.

## 5. Destino

**NAO ABRE agora.** Falta a medida exigida pela pergunta (2). Usar o Vigia existente para produzir a lista de alcance e, com o resultado, decidir pela saída simples ou pela fatia. `CLAUDE.md:263`, `:273`.

Se a medida justificar a construção, **refazer o patch 129db3b1b**, aproveitando seu desenho:

- Consultar K10 pelo dia da pergunta, preservando K6 nos seus leitores atuais. `app/docs/BACKLOG.md:3367`, `app/folha/services/competencia_paga.py:23`.
- Preservar a âncora e a exclusão de desligamento da main. Tratar explicitamente a via terminal antes do ramo comum. `app/chamados/juizes.py:1962`, `app/chamados/services/vigia_fio.py:871`.
- Serializar a conferência de pagamento e a escrita com a ordem Empresa antes de Colaborador. `app/folha/export.py:601`, `app/folha/services/competencia_paga.py:101`.
- Fazer seletor, contagem da tela, POST e Vigia concordarem sobre o mesmo universo. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/templatetags/chamados_tags.py:252`.

**Linha proposta para o BACKLOG** (`app/docs/BACKLOG.md:3367`):

> 27/12 ENTRADA-DE-OBRA: NAO ABRE AGORA — D3 falta na main; medir estoque alcancavel por C6/K10, colabs/dias/minutos por comp; paga em lista DP; se medida justificar, refazer 129db3b1b, teto 1 fatia e 1 volta, zero juiz novo; coordenar GAVETA/LISTA; lei 0.

## 27/12 01:04 · sessao 894aa54ad1b8 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: achado | proximo: medir comp 12 e encaminhar casos ao DP e à V3 | onde: CLAUDE.md:263

## 1. O escopo ainda vale?

**O defeito permanece. O escopo de 17/12 precisa ser atualizado.** A INTERVALO encerrou, mas o cadastro de tolerância continua sem leitor financeiro. `app/docs/BACKLOG.md:2962`, `app/core/regua_cct.py:74`

| Sítio | Situação na árvore de hoje |
|---|---|
| Motor | Pontualidade de `:2259` para `:2394-2396`. HE de `:3156`, `:3436`, `:3464` e `:3706` para `:3294`, `:3574`, `:3602` e `:3856`. Todos continuam fixos. `app/ponto/motor_calculo_v2.py` |
| V3 | Empresta `MotorBase.aplicar_tolerancia` em `app/ponto/calculador/regras.py:115` e chama em `app/ponto/calculador/regras.py:289`. HE fixa em `app/ponto/calculador/periodo.py:416` e `app/ponto/calculador/regras.py:901`. |
| Régua CCT | Lê os dois campos em `app/core/regua_cct.py:374`, declara ambos sem efeito em `app/core/regua_cct.py:74` e os omite da fábrica em `app/core/regua_cct.py:458`. |
| Grade | Comparação fixa permanece em `app/escala/utils.py:307`, `app/escala/utils.py:689` e `app/escala/services/leitor_celula.py:122`. |
| Defesa | A volta do intervalo continua julgada com 10 minutos em `app/escala/regua_defesa.py:485-490`. |
| Calendário | O segundo corte de HE permanece em `app/colaboradores/services/calendario.py:73`. O consumidor passou de `:781` para `:881`. |
| Frase | Continua usando a constante do motor em `app/chamados/rotulos.py:133-135`. |
| Lote | Envelope fixo em `app/chamados/services/validacao.py:1311-1314`. A decisão passou de `:1316` para `:1385`. |

### O que mudou depois de 17/12

- A pausa fixa pré-assinalada ganhou tratamento financeiro próprio. `app/ponto/motor_calculo_v2.py:2157-2220`
- O dia da jornada passou a ser entregue explicitamente ao cálculo ordinário do período. `app/ponto/motor_calculo_v2.py:2877-2878`
- O teto da pausa batida passou a deduzir a duração cadastrada nos dias elegíveis. A V3 recebe essa decisão do motor. `app/ponto/motor_calculo_v2.py:1155`, `app/ponto/motor_calculo_v2.py:1410`, `app/ponto/calculador/alimentacao.py:329-337`
- O corte de 21/12 reafirmou o perdão de até 10 minutos de supressão intrajornada. Portanto, o gabarito antigo do RED 6, pausa de 50 contra 60 → intra de 10, foi superado. `app/docs/CORTES.md:1084`
- Nasceu uma caracterização explícita do defeito vizinho: 6 + 5 minutos são perdoados pelo motor atual. `app/ponto/tests/test_teto_pausa_batida.py:329-331`

**REDs de x₂:** 1, 2, 3 e 13 continuam pertinentes. O 4 precisa respeitar a janela de HE. O 5 depende do papel confirmado pelo juiz. O 6 fica como controle da INTERVALO, com o gabarito atualizado. `app/docs/RELATO.md:15229`, `app/docs/CORTES.md:1084`, `app/ponto/motor_calculo_v2.py:2394`, `app/ponto/motor_calculo_v2.py:3602`

A presença do teste histórico `test_par_pelo_turno_p31.py` na árvore atual está [nao verificado]. Sua referência permanece em `app/docs/BACKLOG.md:1867`.

## 2. ENTRADA-DE-OBRA — PARADA 3

**(1) O sistema erra para a classe? Sim.**

Há dois limites cadastrados, enquanto o motor aplica 10 por ponta para pontualidade e 10 para HE diária. A constante de conformidade diária de 20 segue órfã. `app/core/models.py:59-62`, `app/ponto/motor_calculo_v2.py:51-61`, `app/ponto/tests/test_f0_conformidade.py:175-210`

Em 25/10 ficou registrada a existência de dois sindicatos com cadastro 5/10, com vigências abrangendo as competências 09, 10 e 11. Em 07/12 foi registrado outro cadastro 5/10. O universo efetivamente utilizado na competência 12 está [nao verificado]. `app/docs/RELATO-ARQUIVO.md:49488`, `app/docs/PROMPTS.md:3636`

**(2) Quanto afeta?**

| Registro | O que permite afirmar |
|---|---|
| Comp. 11, 17/12, 14h35 | Aval destina 4 a 8 colaboradores, de 2 a 8 minutos, à lista do DP. A matriz nominal de 14/12 e sua medição pela função real estão [nao verificado]. `app/docs/CORTES.md:877`, `app/docs/BACKLOG.md:3408`, `app/docs/RELATO.md:11951` |
| Comp. 11, 11/12, 01h47 | `diff_frota.medir`, 611 de 622 comparados, deriva zero em atraso, antecipada, HE e falta contra o gravado. Era DIFF pré-cura. `app/docs/RELATO.md:818`, `app/docs/RELATO.md:7744` |
| Comp. 12, 22/12, d45c06645 | Medição do teto da pausa: 9 pessoas, 8069 de 2.267 para 813 minutos, 56 dias alterados. `app/docs/BACKLOG.md:2962`, `x_4_o_teto_da_pausa_que_subiu.txt:1` |

O impacto da **ligação ao cadastro após d45c06645** está [nao verificado]. O teto novo altera o resultado financeiro sobre o qual a tolerância incide. `app/ponto/motor_calculo_v2.py:1383-1410`

A menor sonda proposta usa o mesmo universo, fotografia e instante, em duas árvores pós-teto, base e candidata.

```python
recalcular_fechamento_mes(
    12, 2026,
    empresa_id=empresa_id,
    colaborador_ids=ids,
    somente_leitura=True,
    lavrar_dias_pagos=False,
    calcular_devido=True,
    retornar_objeto=True,
    propagar_falha=True,
    agora=instante_fixo,
)
```

- Universo por `universo_da_competencia(12, 2026, empresa_id)` e janela por `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`
- Porta real do cálculo e opções de leitura. `app/ponto/services/fechamento.py:654-683`, `app/ponto/services/fechamento.py:755`
- Captura diária em memória por `particionar_ft`, preservando seu resultado. `app/ponto/services/fechamento.py:1242-1244`
- Saída proposta: `colNN, empresa, dia, fonte_regua, marca_min, dia_min, rubrica, base_min, candidata_min, delta_min, estado`. Usar `eventos_do_fechamento_da_competencia` para conferir os totais de 8069 e HE por pessoa. `app/folha/export.py:388-478`

Contar pessoas e dias distintos afetados, com filtro causal conferido no universo inteiro e na competência anterior. `CLAUDE.md:263-269`

Resultado da sonda e existência de candidata atualizada [nao verificado].

**(3) Cabe em saída existente? Sim.**

- Lista ao DP da comp. 11, conforme o aval. `app/docs/CORTES.md:877`
- Validação de cadastro para impedir configuração enganosa, pela porta `full_clean`. O formulário já contém aviso de falta de efeito. A validação sozinha não corrige os cálculos divergentes. `app/core/models.py:81-84`, `app/core/views_config.py:315-324`, `app/templates/core/config/sindicato_form.html:62-69`
- Casos 1, 2, 3 e 13 na V3-BATERIA-DE-CASOS-PELA-REGRA, cuja raia admite arquivos novos de teste. `app/docs/BACKLOG.md:1781`

**(4) Depende de juiz em obra viva? Sim, para a ligação completa.**

A DIA-DA-BATIDA-JUIZ-UNICO permanece viva e tem contrato de cura do juiz do turno anterior ao motor. O desenho de x₂ consome justamente dia e papéis confirmados. Deve integrar a dona caso seja retomado. `app/docs/BACKLOG.md:1946`, `app/docs/CORTES.md:2086`, `CLAUDE.md:273-276`

**(5) Que teto?**

Teto de construção vigente [nao verificado]. Sem teto contratado, não abre. Proponho, para a saída reduzida, uma medição de alcance e um lote de casos na V3, com zero voltas de alteração do motor. `CLAUDE.md:277-283`

## 3. O que exige a palavra do Ronald

Sítios atuais de `app/ponto/motor_calculo_v2.py` que a ligação completa teria de alcançar:

| Finalidade | Linhas |
|---|---|
| Constantes, construtor e fábrica | `:51`, `:60-61`, `:851`, `:4078`, `:4158` |
| Julgamento por marca e conjunto diário | `:2339`, `:2394-2396`, `:2400`, `:2605`, `:3506` |
| Dia confirmado e crédito de turno aberto | `:1045-1061`, `:2795-2798`, `:2877-2878`, `:2973` |
| Fechamentos anteriores ao teto | `:3147`, `:3618`, `:3952` |
| HE diária, semanal e avulsa | `:3294`, `:3574`, `:3602`, `:3719`, `:3856` |
| Entradas da pontualidade comum | `:3741`, `:4006` |

Existe aval histórico de 07/12 para os consumidores das tolerâncias, ampliado em 10/12 dentro dos invariantes da obra. A delimitação atual precisa respeitar esses avais e a dependência do juiz. `app/docs/PROMPTS.md:3636`, `app/docs/PROMPTS.md:3700`, `CLAUDE.md:123`

O aval do teto de 22/12 é específico da pausa batida. `app/docs/CORTES.md:1093-1098`

**Lista ao DP, validação cadastral, aviso e inclusão de casos na V3 dispensam alterações no motor.** `CLAUDE.md:270-272`, `app/docs/BACKLOG.md:1781`

## 4. Pergunta de lei

Candidatas lidas:

| Lei ou corte | Resposta |
|---|---|
| CLT art. 58 §1 e Súm. 366 | 5 por marca, 10 no dia, integralidade ao ultrapassar o limite. `app/docs/CORTES.md:728`, `app/docs/RELATO.md:7336` |
| CCT PR000251/2026, cláusula 37 | 10/20 no regime abrangido pela cláusula. `app/docs/LEIS.md:819` |
| L-001, L-002, L-003, L-004, L-006 | Autoridade, testemunha, função real, aval literal e cadastro com leitor. `app/docs/LEIS.md:59-64` |
| L-084, L-085, L-093 | Marco válido, dia da jornada e teto do desconto. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:118-119` |
| L-097 | Janela e autorização de HE. `app/docs/LEIS.md:117` |
| L-031, L-032, L-131 | Valoração e lançamento da pausa. `app/docs/LEIS.md:80-82`, `app/docs/LEIS.md:154` |
| L-099, L-110, L-114, L-117 | Dono, gabarito, casos e autoridade para lei nova. `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/LEIS.md:140` |
| REAPONTA-SEM-PAR | Ligação ao cadastro e lista ao DP da comp. 11. `app/docs/CORTES.md:877` |

**Perguntas de lei abertas: zero**, para o escopo dos dois campos. A terceira tolerância, por turno, constitui outra fatia já identificada. `app/docs/BACKLOG.md:1867`, `app/docs/PROMPTS.md:3636`

## 5. Destino

**NÃO ABRE como obra independente.** Falta medida atual pela função real, existe dependência de juiz em obra viva e falta teto contratado. `CLAUDE.md:263-283`

**Linha proposta para o BACKLOG** — `app/docs/BACKLOG.md:1867`

> TOLERANCIA-SEM-LEITOR | NAO ABRE (ENTRADA 2-5): INTERVALO encerrada; medir comp 12 pós-teto; comp 11 lista DP; aviso/validacao Sindicato e casos V3; ligação ao juiz como fatia da DIA, motor sujeito a ! e teto.

Leitura somente. Três janelas do motor excederam ligeiramente o limite solicitado de aproximadamente 120 linhas (`app/ponto/motor_calculo_v2.py:2480`, `app/ponto/motor_calculo_v2.py:2760`, `app/ponto/motor_calculo_v2.py:3179`). Nenhuma sonda ou teste foi executado.

## 27/12 01:03 · sessao 499d6d4d3bec · - · - · origem=Ronald (tmux)

**Entrada da D3**

- (1) A decisão é estrutural se a reabertura de terminal sem lastro continuar inacessível à supervisão. A origem deve ser o seletor existente, nos termos da L-001 e L-002. `app/chamados/juizes.py:1962`, `app/docs/LEIS.md:59-60`.
- (2) Impacto atual da D3 [nao verificado]. A medida de 117 cartões de 68 pessoas de 23/12 pertence à REABERTURA-QUE-A-PORTA-RECUSA. Os seis reenvios em 30 dias medidos em 25/12 abrangem outra população. `app/docs/BACKLOG.md:2254`, `app/docs/CORTES.md:2039`, `CLAUDE.md:263-269`.
- (3) Lista ao DP é a saída escrita para perguntas ressuscitadas em competência entregue ou paga fora. A cobrança existente serve à pergunta pendente. `app/docs/CORTES.md:798`, `app/docs/BACKLOG.md:3348`.
- (4) GAVETA compartilha `acoes_disputa.py`, mas trabalha validar, corrigir e recusar. LISTA compartilha `juizes.py`, mas lê `competencia_do_chamado`. O reenvio/reabertura pertence ao Mais, registrado para etapa posterior. CAMPO trabalha `estrutura.py`, FOLHA-ETAPA-2 trabalha apresentação e portas do TXT existentes, EC141 trabalha carga semanal e cadastro de escala. Nenhuma unifica o seletor da D3 no escopo declarado. Diffs efetivos das cópias vivas [nao verificado]. `app/docs/CORTES.md:2042`, `:2063`, `:2066`, `:2074`, `:2139`, `:2148`, `:2214`, `:2219`, `:2310-2311`.
- (5) Proposta de teto se a medida justificar abertura: uma fatia e uma volta. Se faltar medida ou teto contratual, a entrada não abre. `CLAUDE.md:263-283`.

**Leis candidatas**

- L-001/002/003/004, L-007, L-020, L-060/061, L-099 e L-130 estabelecem origem, autoridade, medida, escopo, trilha, lâmpada, responsabilidade estrutural e integridade da resposta. `app/docs/LEIS.md:59-65`, `:71`, `:96-97`, `:124`, `:153`.
- L-050, L-092, L-113 e seu complemento orientam a edição de exportada, o gravado e a guarda. `app/docs/LEIS.md:93`, `:127`, `:160-161`.
- O44 autoriza toque humano em dia exportado. REABRIR-NAO-DESTROI preserva resposta anterior. REABRIR-QUESTIONARIO-DESTRUTIVO distingue cobrança de correção. `app/docs/BACKLOG.md:1519`, `:1262`, `:3348`.
- CORTE-RESSUSCITAR-TEM-DONO direciona ressuscitada paga ao DP, e aberta ao admin. A função de ressuscitação automática trabalha perguntas sem resposta, distintas das respondidas que a D3 pretende reabrir. `app/docs/CORTES.md:796-798`, `app/chamados/models.py:1569-1608`.
- GERAR-TXT-NAO-FECHA permite ato administrativo em dia com TXT vigente e sem tranca, preservadas a guarda e o holerite publicado. O corte não cita expressamente a reabertura de terminal sem lastro. `app/docs/CORTES.md:1068-1077`.

**Pergunta de lei residual:** o ato manual da supervisão que reabre uma pergunta respondida, terminal por fato ocupado sem lastro, pode ocorrer após a entrega/pagamento ou deve ir exclusivamente à lista DP? As duas últimas regras citadas tratam de situações diferentes, e a aplicação inequívoca de uma delas à D3 [nao verificado]. Pela PARADA 3, a pergunta deve ser acompanhada da medida específica antes de subir. `CLAUDE.md:197-206`.

O patch guardado precisaria ser revisto, pois K10 distingue TXT vigente e pagamento fora do sistema, enquanto o patch lê apenas K6. `app/folha/services/competencia_paga.py:23-63`, `app/docs/BACKLOG.md:3367`.

## 27/12 01:03 · sessao e4535ca2e5eb · - · - · origem=Ronald (tmux)

- A main preserva os terminais antigos validados nas duas portas. O colaborador não consome reabertura e a supervisão anuncia zero, preservando resposta, validação e carimbo. O Vigia continua contando o estoque. `app/chamados/juizes.py:1962-1968`, `:1599-1606`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434-456`.
- Permanece uma exceção possível quando o terminal carimbado tem resposta composta e nenhuma validação composta, pois a resposta é julgada antes das vias de identidade. Incidência real [nao verificado]. `app/chamados/juizes.py:1619-1641`.
- A reabertura normal em competência entregue funciona pelas duas portas e deixa duas decisões de reabertura no teste ORM. `app/chamados/tests/test_saida_noturna_c56_ancora.py:111-122`, `:149-191`.
- O escritor grava histórico, limpa a pergunta e emite eventos da célula. Não há escrita direta de batida, TXT ou fechamento nessa porta. O evento é emitido sem pedido financeiro explícito. `app/chamados/services/disputa_emissao.py:1834-1858`, `:1871-1892`, `app/chamados/models.py:4017-4063`, `:4095-4106`, `app/ponto/portas/celula.py:1726-1737`, `app/chamados/reconciliador.py:1698-1718`.
- A saída existente de regularizar não alcança a pergunta terminal carimbada, e Validar, Corrigir e Rejeitar recusam quando já validada. O Resolver horário tampouco devolve o terminal. `app/chamados/services/materializacao.py:2445-2458`, `app/chamados/services/validacao.py:780-790`, `:1031-1049`, `app/chamados/services/acoes_disputa.py:344-358`, `app/ponto/services/veredito_celula.py:301-312`.
- D3 merece entrada condicionada à medição do estoque efetivamente alcançável, aproveitando o desenho do patch e refazendo o seletor contra a main atual, preservando a âncora da c56, o desligamento e as respostas normais. `app/chamados/tests/test_saida_noturna_c56_ancora.py:149-191`, `app/chamados/juizes.py:1962-1968`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:458-469`. Nenhuma medida atual do estoque alcançável foi fornecida [nao verificado].

_7294 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
