# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 03:02** · publicado em **18/12/2026 03:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 03:02 · sessao 1ae29e7d66cb · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: cascata de ocupação da véspera amplia o escopo | proximo: reduzir | onde: app/ponto/turnos.py:1277

**DECIDIDO PELA LEI MENOS-E-MAIS + LEI-AKITA 9 + L-085: opção (b) | contestável.** `CLAUDE.md:175-180`, `CLAUDE.md:31-32`, `app/docs/LEIS.md:119`.

## 1. Fundamento da decisão

A obra MOTOR-LE-O-TURNO pediu que motor e DiaPago leiam o par e o dia exclusivamente do juiz existente. A fatia atual autorizou transformar o teto previsto mais 4 h em aviso, conservando o corte de 26 h, para toda a classe de jornadas. `app/docs/BACKLOG.md:2537`, `app/docs/CORTES.md:707`.

Os laudos t7 e t8 demonstram que a consulta à lista modificada introduziu uma dependência entre julgamentos de turnos distintos. Um fecho pode liberar ou ocupar a véspera e alterar o dia, o teto e o C9 do próximo turno. `app/ponto/turnos.py:1075-1084`, `app/ponto/turnos.py:1163-1168`, `app/ponto/turnos.py:1277-1281`.

A L-085/O195 determina a pertença pelo envelope da véspera disponível. A L-020 estabelece a soberania dos marcos da célula e a L-087 determina o papel das batidas. A precedência entre ocupações sucessivamente modificadas pelos pós-passes permanece [nao verificado]. `app/docs/LEIS.md:71,119,121`, `app/ponto/turnos.py:298-307`.

- **Continuar:** existem pelo menos duas figuras adicionais demonstradas pela t8, além da composição O68b→O95. A quantidade total de casos restantes e o fechamento dessa lista estão [nao verificado].
- **Redesenhar:** exigiria definir a precedência entre turnos concorrentes pela mesma véspera, preservando a guarda BUG-145/O195. O benefício desse redesenho na frota está [nao verificado]. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:149-158`.
- **Reduzir:** retira a dependência introduzida pela t7 na ocupação e preserva a cura individual decidida em x_3 pelo juiz existente. `app/ponto/turnos.py:319,1075,1163,1277`.

## 2. Mudança proposta em `turnos.py`

| Linhas | Mudança |
|---|---|
| 1237 e 1277-1281 | Retirar `turnos_atuais`. A consulta usa a lista original, mantendo a exclusão do próprio turno. |
| 1075 e 1163 | Chamar `vespera(cur, excluir=t)` e conservar a reconstrução por `_mk` com a saída efetiva. |
| 1478-1481 | Guardar o resultado do O68b em variável intermediária. Atribuir novamente `turnos` somente após o O95 terminar. Assim, ambos consultam a mesma lista original. |
| 1484-1485 | Carimbar o excesso pelo `data_turno` resultante. |

As duas pós-passagens já trabalham sobre cópias da lista. Isso permite congelar a consulta de ocupação sem introduzir outro juiz ou mecanismo de resolução de cascatas. `app/ponto/turnos.py:1040,1149,1277-1281`.

A correção individual de x_3 permanece: saída às 11h ou 13h migra para D+1 quando excede o envelope da véspera; saída às 09h30 permanece em D quando disponível. `app/ponto/tests/test_teto_vira_aviso.py:100-118,148-171`.

## 3. RED da redução

Os seguintes resultados são expectativas derivadas estaticamente dos laudos e do código. Execução [nao verificado].

| Caso | Expectativa para o segundo turno |
|---|---|
| x_2 — O95 libera véspera | D+1, teto 270 min, C9 presente. |
| x_1/A — O68b libera véspera | D+1, teto 285 min, C9 presente. |
| x_1/B — fecho anterior ocupa véspera | D, teto 732 min, C9 ausente. |
| O68b libera véspera antes do O95 | O95 conserva a ocupação original. |

Referências: `app/ponto/turnos.py:73-89,177-189,1075,1163,1277-1281`.

Reformular o selo `test_o95_vespera_liberada_pelo_fecho_anterior` conforme a decisão de escopo, acrescentar as duas figuras da t8 e um caso misto O68b→O95. O mutante que restaura a consulta a `out` deve morrer por asserção de dia, `cross_meianoite`, teto e C9. `app/ponto/tests/test_teto_vira_aviso.py:121-146`.

Conservar os selos da ocupação por turno aberto, do envelope absoluto, do limite subsidiário e da cura individual de x_3. `app/ponto/tests/test_teto_vira_aviso.py:69-118,148-219`.

## 4. Custo e lista ao DP

Impacto **sintético da redução em relação à t8**, exclusivamente sobre os contraexemplos fornecidos.

| Caso | Migração | Vão do par | Teto antes → depois | C9 |
|---|---|---:|---:|---|
| x_2 | D → D+1 | 330 min | 732 → 270 | Ganha 60 min de excesso |
| x_1/A | D → D+1 | 300 min | 732 → 285 | Ganha 15 min de excesso |
| x_1/B | D+1 → D | 570 min | 270 → 732 | Perde 300 min de excesso |

Derivação dos anexos pelo cálculo do teto e carimbo em `app/ponto/turnos.py:73-89,172-189`.

O corte original registra 9 colaboradores, 2.404 minutos nos dez domingos e 31 pares cortados nas competências 10 a 12. Essa medida refere-se à obra do teto. O impacto específico das migrações de ocupação permanece [nao verificado]. `app/docs/CORTES.md:707`.

A lista ao DP deve conter colaborador, batidas do par, dia anterior e proposto, competência, teto, C9, minutos por rubrica e dono. A lavra existente já consulta dia, competência, vínculo e dono. `app/ponto/services/teto_na_lista.py:56-74`, `app/docs/LEIS.md:124`.

As diferenças em competência exportada seguem para Pauta DP, com os dois valores, pela L-092. `app/docs/LEIS.md:127`.

**Condição pendente:** o corte LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência antes da escolha definitiva. A incidência das cascatas, o impacto financeiro e o atendimento ao limite de dez colaboradores estão [nao verificado]. A redução é a direção proposta pelo escopo literal e pela MENOS-E-MAIS. `app/docs/CORTES.md:703`, `CLAUDE.md:233-238`.

Leitura estática concluída. RED, GREEN, mutantes e identidade Git do hash [nao verificado]. Nenhum arquivo alterado.

## 18/12 03:02 · sessao 61445878555b · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar B3 no repasse e provar o dedup de identidade viva | onde: app/chamados/services/disputa_emissao.py:1406

## BLOQUEIO

**B3 — A cura da emissão ficou incompleta no repasse.**

A emissão passou a distinguir perguntas recusadas de identidades deduplicadas. O repasse continua usando apenas `tentativas`, `pendentes` e `identidades_recusadas`. Ainda pode levantar `RepasseSemPerguntas` quando parte das identidades solicitadas já possui pergunta viva. `app/chamados/services/disputa_emissao.py:746` · `app/chamados/services/disputa_emissao.py:1406`

O contraexemplo pode partir da própria fixture de dois dias existente:

- D1 possui identidades encerradas por desligamento.
- D2 já possui as perguntas vivas nascidas no repasse anterior.
- Um novo repasse examina ambos. Para D2, `_ja_perguntou` confirma a existência da pergunta viva, mas `_criar_pergunta_se_couber` retorna antes de registrar a tentativa. Para D1, a porta devolve `None`, registrado em `tentativas`.
- A condição final levanta `RepasseSemPerguntas` e a tela comunica recusa.

`app/chamados/tests/test_desligado_porta_do_chamado.py:314` · `app/chamados/services/disputa_emissao.py:909` · `app/chamados/services/disputa_emissao.py:926` · `app/chamados/services/disputa_emissao.py:1409` · `app/chamados/services/acoes_disputa.py:232`

Há ainda outra insuficiência no mesmo B3. Os dois registros em `identidades_vivas` usam `.exists()` excluindo apenas `VIAS_FORA_DO_FATO`, que contém `duplicata` e `motivo_retratado`. Uma pergunta encerrada por desligamento também satisfaz essa consulta. Uma disputa histórica pode voltar a ser aberta administrativamente após a readmissão, conservando suas perguntas anteriores. Portanto, existe produtor de produção para esse estado. `app/chamados/models.py:2992` · `app/chamados/models.py:2642` · `app/chamados/services/acoes_disputa.py:271` · `app/chamados/services/disputa_emissao.py:420` · `app/chamados/services/disputa_emissao.py:441`

**Classificação:** entrega parcial de B3. Os dois defeitos pertencem à mesma decisão sobre identidade recusada e dedup bem-sucedido. Reprodução integrada e incidência em produção [nao verificado].

## 1. Retorno dos quatro bloqueios da k9

| Item | Veredito | Cura e RED |
|---|---|---|
| B1 — I6 | Curado | `app/chamados/management/commands/auditar_invariantes_chamados.py:51` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:377` |
| B2 — Cascade | Curado funcionalmente | `app/chamados/models.py:1109` · `app/chamados/models.py:1438` · `app/chamados/services/adesao.py:94` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147` |
| B3 — Rollback | Parcial | Emissão curada em `app/chamados/services/disputa_emissao.py:755`. RED em `app/api/tests/test_desligado_recusa_chamado.py:112`. Repasse pendente em `app/chamados/services/disputa_emissao.py:1409`. |
| B4 — Informativo | Curado no painel de vínculo | `app/colaboradores/views.py:318` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:324` |

O anexo x_9 informa 280 testes verdes na candidata e 16 falhas com a retirada das curas, incluindo os quatro REDs acima. A execução independente e a identidade criptográfica da árvore ensaiada ficam [nao verificado]. [nao verificado]

### B1 — Piso do I6

A via `desligamento` entra no piso declarado. O corte de `legado_sem_lastro` continua aplicado e o juiz de materialização continua devolvendo `False` para a pergunta liquidada. A mudança corrige a classificação do auditor sem conceder absolvição factual. `app/chamados/management/commands/auditar_invariantes_chamados.py:51` · `app/chamados/management/commands/auditar_invariantes_chamados.py:477` · `app/chamados/juizes.py:774`

O RED exige simultaneamente que as duas perguntas liquidadas estejam fora das violações e dentro do piso `desligamento`. `app/colaboradores/tests/test_desligamento_liquida_fio.py:376`

## 2. B2 — Retorno ao escopo da base

| Sítio | Estado conferido |
|---|---|
| `recusa_da_reabertura` | Removido o veto de cascade. `app/chamados/models.py:1438` |
| `_renascer_por_premissa_viva` | Veto local restaurado. `app/chamados/models.py:1109` |
| `sincronizar_adesao` | Veto local restaurado. `app/chamados/services/adesao.py:94` |
| Fixture B2d | `VIA_CASCADE` restaurada. `app/chamados/tests/test_b2d_resposta_visivel.py:22` |
| Fixture O261e | `VIA_CASCADE` restaurada. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269` |

O teste invertido cobre a readmissão e existe outro RED específico para o ativo cujo `batida_ausente` foi fechado por cascade. Este último executa `encerrar()` e `reabrir()` reais, controlando a premissa regularizada, e exige `em_analise`. `app/chamados/tests/test_desligado_porta_do_chamado.py:135` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147`

Na busca dos vetos produtivos de `VIA_CASCADE`, encontrei as duas guardas locais acima. Resta a comparação com a recusa `'cascade'` no consumidor de `reabrir()`, atualmente sem produtor correspondente. É sobra de código, incluída na fila de limpeza. `app/chamados/models.py:1494`

O texto congelado anterior também contém a guarda local de adesão. A comparação exata com `35ae89c42` fica [nao verificado], pois esta cópia está sem `.git`. `app/chamados/tests/e4b_c12_base.json:5`

## 3. B3 — Chamadores e rollback

| Chamador | Resultado |
|---|---|
| Dedup datado sem destino | Registra a identidade. `app/chamados/services/disputa_emissao.py:423` |
| Dedup com destino | Registra a identidade. `app/chamados/services/disputa_emissao.py:444` |
| `perguntar_entradas_pendentes` | Repassa os dois acumuladores. `app/chamados/services/disputa_emissao.py:301` |
| Emissão | Consome os dois acumuladores antes do rollback. `app/chamados/services/disputa_emissao.py:755` |
| Repasse | Omite `identidades_vivas` e conserva condição incompleta. **Bloqueio.** `app/chamados/services/disputa_emissao.py:1406` |
| Fábrica da célula | Chamada compatível com os parâmetros opcionais. `app/chamados/services/fabrica_da_celula.py:174` |
| Smoke | Chamada compatível com os parâmetros opcionais. `app/chamados/management/commands/smoke_chamados.py:105` |

Os dedups de motivo não datado e conversa também executam `continue` sem registrar o acumulador. A ocorrência de recusa mista nesses ramos por uma porta produtiva específica permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:345` · `app/chamados/services/disputa_emissao.py:462`

A exceção de repasse continua corretamente capturada fora do atomic, gravando `repasse_recusado` com `estrito=True`. O defeito está na condição que dispara a exceção. `app/chamados/services/disputa_emissao.py:1433`

**Ativo sem histórico de desligamento:** os retornos novos de recusa do nascimento exigem dono desligado ou canônica com a via própria. O novo rollback depende dessas recusas. Por esses caminhos, não identifiquei perda de disputa para um ativo que jamais passou pelo desligamento. `app/chamados/models.py:3504` · `app/chamados/models.py:3582` · `app/chamados/models.py:3831` · `app/chamados/services/disputa_emissao.py:755`

## 4. B4 — Autorização e caminhos alternativos

O painel importa exatamente `chamados.views._is_gestor`, que consulta `is_staff` e os grupos gestores. O histórico continua acessível com `ver_cadastro`, inclusive quando o informativo integral fica indisponível. `app/chamados/views.py:37` · `app/colaboradores/views.py:272` · `app/colaboradores/views.py:314` · `app/colaboradores/views.py:337`

O RED concede apenas `ver_cadastro`, exige a visibilidade do histórico e a ausência de pergunta e resposta. Depois adiciona o grupo gestor e exige os textos integrais. `app/colaboradores/tests/test_desligamento_liquida_fio.py:317`

**Demais leitores examinados:**

- A API de perguntas identifica o colaborador pelo usuário autenticado e entrega seu próprio histórico. `app/api/views.py:2487` · `app/api/views.py:2526`
- A API de mensageria exige token próprio e seleciona perguntas respondidas vivas. `app/api/views_mensageria.py:549` · `app/chamados/juizes.py:2009`
- O log de auditoria exige `ver_saude_sistema`. Seu template renderiza a descrição do evento. `app/core/views.py:684` · `app/templates/core/log_auditoria.html:73`
- O modal direto exige `_is_gestor`. Contudo, existe outro caminho pelo POST de `reabrir_disputa_supervisao`, descrito na fila F6. `app/chamados/views.py:883` · `app/chamados/views.py:1421`

Não encontrei outro leitor do JSON integral associado a `historico_vinculo_id`. A inexistência absoluta de exposição por exportações ou integrações permanece [nao verificado].

## 5. F4 — Predicado e documentação

As três substituições da k10 conservam o valor da comparação, pois `encerrada_no_desligamento()` equivale à igualdade com `VIA_DESLIGAMENTO`. `app/chamados/models.py:3080`

- Juiz de materialização: `app/chamados/juizes.py:774`.
- Declaração por texto: `app/chamados/services/declaracao_texto.py:291`.
- Estado de aplicação: `app/chamados/services/materializacao.py:978`.

A docstring de `abrir` agora declara corretamente `(None, False)` para a canônica encerrada por desligamento, conforme o retorno real da porta. `app/chamados/models.py:3428` · `app/chamados/models.py:3583`

Ainda existe uma comparação direta de instância em `universo_da_liquidacao`. Seu valor é equivalente à negação do método. `app/colaboradores/services/desligamento.py:286`

## 6. FILA

| Item | Veredito |
|---|---|
| F1 — Cronologia desconhecida | Continua no dry. I5a depende dos automáticos classificados. Sem piora identificada. `app/chamados/management/commands/auditar_invariantes_chamados.py:664` · `app/chamados/management/commands/reparar_passivo_desligamento.py:58` |
| F2 — Escritores manuais | Conservam o problema das fotografias antigas. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41` · `app/chamados/management/commands/relavrar_via_i6.py:102` |
| F3 — Ampliação tardia de travas | A releitura ocorre antes das recusas de reabertura. A mudança do veto cascade não introduz nela nova aquisição. Deadlock efetivo [nao verificado]. `app/chamados/models.py:1476` · `app/chamados/models.py:1565` · `app/chamados/services/disputa_emissao.py:2346` |
| F5 — Selos textuais | Conservam as limitações anteriores. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` |
| F4 — Limpeza residual | Comparação direta da via e consumidor órfão da recusa cascade. `app/colaboradores/services/desligamento.py:286` · `app/chamados/models.py:1494` |
| F6 — Modal alternativo | Caminho de autorização a conferir, detalhado abaixo. `app/chamados/views.py:1421` |

**F6:** na recusa de permissão do POST de reabertura, `_responder` pode renderizar o modal completo em HTMX. `contexto_parcial_fio` atribui `is_gestor=True`, carrega o fio e o template renderiza a resposta integral. Perguntas de disputas abertas entram nessa carga. `app/chamados/views.py:1421` · `app/chamados/views.py:1428` · `app/chamados/services/fio.py:331` · `app/chamados/services/fio.py:727` · `app/templates/chamados/partials/modal_fio.html:222`

Esse caminho de renderização é anterior à volta k10, documentado na obra E4D. Classifico em fila por ausência de regressão demonstrada no delta examinado. A comparação exata com a base e um RED integrado dessa exposição ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:57839`

## 7. Mutantes

| Mutante | Mordida conferida por inspeção |
|---|---|
| `k7_m1` | O veto central que retirava desapareceu. Justificativa de retirada coerente. `app/chamados/models.py:1438` |
| `k6_02_reabertura` | Continua existindo a guarda de desligado na reabertura. Patch rebaseado e mordida específica [nao verificado]. `app/chamados/models.py:1440` |
| `k6_bloqueio_4_supressao_por_motivo` | Continua existindo o teste de repasse parcial por identidade. Patch rebaseado e mordida específica [nao verificado]. `app/chamados/tests/test_desligado_porta_do_chamado.py:314` |
| `k10_piso_i6` | A retirada da via do piso contraria diretamente as asserções do I6. `app/colaboradores/tests/test_desligamento_liquida_fio.py:377` |
| `k10_cascade_na_porta` | O veto central impede os dois REDs de reabertura. `app/chamados/tests/test_desligado_porta_do_chamado.py:135` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147` |
| `k10_sem_identidades_vivas` | Restaura o rollback indevido da emissão. O RED cobre emissão e API. `app/api/tests/test_desligado_recusa_chamado.py:112` · `app/api/tests/test_desligado_recusa_chamado.py:116` |
| `k10_sem_guarda_gestor` | A retirada da guarda expõe o texto ao leitor cadastral. `app/colaboradores/tests/test_desligamento_liquida_fio.py:324` |

O mutante B3 apresentado no x_6 prova a necessidade do acumulador da emissão como conjunto. A cobertura independente de cada `continue` e do repasse permanece insuficiente. `app/chamados/services/disputa_emissao.py:423` · `app/chamados/services/disputa_emissao.py:444` · `app/chamados/services/disputa_emissao.py:1406`

A bateria desta volta não foi executada neste laudo.

## 8. Adendo k11 — Selos

**Ajustes procedentes.** Os três sítios de `_gravar_estado` coincidem com as linhas nominais atualizadas. `CORPO` possui nove entradas e `EXCECOES` está vazio. `app/chamados/tests/e4b_c12_ast.py:19` · `app/chamados/models.py:1547` · `app/chamados/models.py:1845` · `app/chamados/models.py:1865`

| Selo | Mordida preservada |
|---|---|
| Escritor único | Sítio fora da porta continua entrando nas violações. Botão direto, `update`, aliases, `save`, `bulk_update` e ato avaliado antecipadamente continuam cobertos. `app/chamados/tests/e4b_c12_ast.py:222` · `app/chamados/tests/test_e4b_c12_selo.py:48` · `app/chamados/tests/test_e4b_c12_selo.py:77` |
| Identidade da base | Continua exigindo RED individual por sítio congelado e zero escritor adicional na árvore atual. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` |
| Lápide legado | `_PD.VIA_DESLIGAMENTO` lê a constante real antes da substituição temporária do modelo. Permanecem as provas do acervo, do carimbo posterior ao corte e da via estranha. `app/chamados/tests/test_selo_lapide_legado.py:71` · `app/chamados/tests/test_selo_lapide_legado.py:83` · `app/chamados/tests/test_selo_lapide_legado.py:94` |

O selo textual da lápide conserva sua abrangência anterior sobre atribuições diretas. O corte do I6 mantém a detecção de carimbo posterior. `app/chamados/tests/test_selo_lapide_legado.py:37` · `app/chamados/tests/test_selo_lapide_legado.py:109`

O adendo x_8 informa 55/55 mutantes nominais mortos. A certificação independente desse resultado fica [nao verificado].

## 9. Classes que já reprovaram a obra

| Classe | Resultado |
|---|---|
| Juiz duplicado | Limpeza residual F4. `app/colaboradores/services/desligamento.py:286` |
| Escritor fora da porta | Selos da k11 preservados. Escritores manuais permanecem em F2. `app/chamados/tests/e4b_c12_ast.py:224` · `app/chamados/models.py:4116` |
| Relógio fora da borda | Juiz conserva o corte recebido em `agora`. `app/chamados/juizes.py:772` |
| Derivação paralela | B3 conserva decisões diferentes de dedup na emissão e no repasse. `app/chamados/services/disputa_emissao.py:420` · `app/chamados/services/disputa_emissao.py:909` |
| Selo sem mordida | Limitação F5 e ausência de RED específico do repasse misto deduplicado. `app/chamados/tests/test_desligado_porta_do_chamado.py:389` |
| Campo com dois significados | `identidades_vivas` pode conter identidade terminal. Parte do bloqueio B3. `app/chamados/services/disputa_emissao.py:423` |
| Ordem de trava invertida | F3 permanece. `app/chamados/models.py:1565` |

## 10. Censo dos campos alcançados pelo delta

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `situacao` | Efetivação e reativação. `app/colaboradores/services/desligamento.py:230` · `app/colaboradores/services/desligamento.py:322` | Guarda do renascimento e juiz do desligamento. `app/chamados/models.py:1106` · `app/colaboradores/services/desligamento.py:27` |
| `status_local`, `via_encerramento`, `resolvido_em` | Núcleo de transição. `app/chamados/models.py:261` · `app/chamados/models.py:278` | Renascimento, adesão e recusa da reabertura. `app/chamados/models.py:1109` · `app/chamados/services/adesao.py:94` · `app/chamados/models.py:1445` |
| `via_resolucao`, `materializada_em`, `materializada_por` | Carimbo e descarimbo. `app/chamados/models.py:3795` · `app/chamados/models.py:4066` | Predicado de desligamento, juiz de fato, auditor, dedup e materialização. `app/chamados/models.py:3080` · `app/chamados/juizes.py:774` · `app/chamados/management/commands/auditar_invariantes_chamados.py:541` · `app/chamados/services/disputa_emissao.py:422` · `app/chamados/services/materializacao.py:978` |
| `recusa_motivo` | Carimbo de identidade. `app/chamados/models.py:3949` | Seleção do I6. `app/chamados/management/commands/auditar_invariantes_chamados.py:539` |
| `disputa`, `motivo`, `data_evento`, `conversa`, `chamado_destino` | Porta de nascimento e escritores do fio. `app/chamados/models.py:3674` · `app/chamados/services/fio.py:1080` · `app/chamados/services/fio.py:1185` | Dedup por identidade e repasse. `app/chamados/services/disputa_emissao.py:421` · `app/chamados/services/disputa_emissao.py:442` · `app/chamados/services/disputa_emissao.py:1565` |
| `DisputaSupervisao.contexto`, `motivos`, `colaborador`, `chamado` | Agregação, nascimento e repasse. `app/chamados/services/disputa_emissao.py:563` · `app/chamados/services/disputa_emissao.py:622` · `app/chamados/services/disputa_emissao.py:1253` | Gerador e leitura das entradas pendentes. `app/chamados/services/disputa_emissao.py:277` · `app/chamados/services/disputa_emissao.py:324` |
| `fechada_em`, `motivo_fechamento` | Fecho e reaberturas da disputa. `app/chamados/models.py:2399` · `app/chamados/models.py:2655` | Auditor e seleção da disputa vigente. `app/chamados/management/commands/auditar_invariantes_chamados.py:539` · `app/chamados/services/disputa_emissao.py:559` |
| `identidades_recusadas`, `identidades_vivas` | Acumuladores transitórios da geração. `app/chamados/services/disputa_emissao.py:424` · `app/chamados/services/disputa_emissao.py:445` · `app/chamados/services/disputa_emissao.py:481` | Decisão de rollback e repasse. `app/chamados/services/disputa_emissao.py:755` · `app/chamados/services/disputa_emissao.py:1409` |
| `Batida.pk`, `colaborador`, `timestamp`, `tipo` | Porta de registro de batida. `app/ponto/registro_batida.py:171` | Detector, contexto da API e dia do turno das entradas pendentes. `app/chamados/detector_anomalias.py:42` · `app/api/views.py:752` · `app/chamados/services/disputa_emissao.py:284` |
| Histórico do vínculo: PK, colaborador, motivo, data, observação, autor, posto | Porta de histórico. `app/colaboradores/services/historico_vinculo.py:20` | Painel e associação do informativo. `app/colaboradores/views.py:314` |
| `LogAuditoria.acao`, `modelo`, `objeto_id`, `valor_depois`, `historico_vinculo_id`, `perguntas` | Executor do desligamento e escritor de auditoria. `app/colaboradores/services/desligamento.py:263` · `app/core/observ.py:140` | Painel sob `_is_gestor`. `app/colaboradores/views.py:321` |
| Texto da pergunta, dia e resposta do informativo | Nascimento, sequência de decisões e fotografia da efetivação. `app/chamados/models.py:3674` · `app/chamados/models.py:5295` · `app/colaboradores/services/desligamento.py:239` | Histórico integral no painel. `app/templates/colaboradores/partials/painel_vinculo.html:73` |
| `is_staff`, grupos e permissões | Administração de usuários e setores. `app/core/views_usuarios.py:204` · `app/core/views_usuarios.py:295` | `_is_gestor` e `tem_acao`. `app/chamados/views.py:37` · `app/colaboradores/mixins.py:322` |
| `perguntas_encerradas` | Atributo transitório das linhas do histórico. `app/colaboradores/views.py:326` | Template do painel. `app/templates/colaboradores/partials/painel_vinculo.html:66` |

## Limites do laudo

A conferência foi realizada em séri

[truncado em 20000 de 20416 caracteres]

## 18/12 02:59 · sessao 0ea4f2509015 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: decidir e selar as demais cascatas de ocupacao da vespera | onde: app/ponto/turnos.py:1278

## BLOQUEIO

### B1 — Alcance adicional da t7

A t8 sela a liberação da véspera entre dois fechos O95. Encontrei outras duas formas de migração decorrentes da consulta à lista modificada.

**A. D+1 → D também pelo O68b.**

Contraexemplo estático, com cadastro D 21:30–05:42 e D+1 08:45–09:30. Todas as batidas em D+1:

- E 00:00, S 00:10 (`Xi`), E 00:30 (`Xi`), E 04:00.
- E 04:30, S 04:40 (`Xi`), E 05:00 (`Xi`), E 09:30.

O primeiro turno recebe provisoriamente D. O segundo recebe D+1 pela ocupação da véspera. As duas pausas satisfazem o piso de 15 minutos e as candidatas posicionais satisfazem a comparação dos marcos. `app/ponto/turnos.py:301`, `:479`, `:894-908`, `:982-1007`, `:1278`, `:1423`.

O O68b fecha o primeiro turno às 04:00, libera D e recolhe a saída posicional do segundo às 09:30. O segundo passa a D porque cabe no envelope até 09:42. `app/ponto/turnos.py:225`, `:1075-1085`.

| Segundo turno | T6 | T8 |
|---|---:|---:|
| Dia | D+1 | D |
| Teto | 285 min | 732 min |
| C9 | Presente | Ausente |
| `cross_meianoite` | False | True |

Derivação pelo código e pelo comportamento anterior descrito em x_4. `app/ponto/turnos.py:73-89`, `:177-189`, `:319-324`, `:1075-1085`. Execução [nao verificado].

A mesma liberação pode beneficiar um turno posteriormente fechado pelo O95, pela ordem das pós-passagens. `app/ponto/turnos.py:1478-1481`.

**B. D → D+1 mesmo com saída dentro do envelope da véspera.**

Cadastro D−1 e D 21:30–05:42. Cadastro D+1 00:00–00:30. Batidas:

- D: E 00:00, S 13:00 (`Xi`).
- D+1: E 00:00, S 09:30 (`Xi`).
- D+2: E 12:00.

O primeiro turno recebe provisoriamente D−1 e o segundo recebe D. No O95, o primeiro migra para D porque sua saída excede o envelope de D−1. Publicado o primeiro fecho, ele passa a ocupar D, pois encerrou no próprio dia D. O segundo perde a véspera, embora sua saída às 09:30 caiba no envelope até 09:42. `app/ponto/turnos.py:302-307`, `:1149-1168`, `:1278-1281`.

| Segundo turno | T6 | T8 |
|---|---:|---:|
| Dia | D | D+1 |
| Teto | 732 min | 270 min |
| C9 | Ausente | Presente |
| `cross_meianoite` | True | False |

Derivação estática. `app/ponto/turnos.py:177-189`, `:312-324`, `:1163-1168`. Execução [nao verificado].

Essa segunda figura amplia o alcance previsto no x_4, cujo controle de 09:30 conserva D quando a véspera está disponível. O RED correspondente cobre um turno isolado. `app/ponto/tests/test_teto_vira_aviso.py:100-118`.

**Bloqueio único de alcance:** falta selar a liberação pelo O68b e a ocupação adquirida por um fecho anterior. Ambas decorrem do mesmo juiz e da atualização da consulta à véspera. `app/ponto/turnos.py:1075`, `:1163`, `:1277-1281`.

## 1. Lei do caso t8

**D, pela L-085/O195.**

A entrada às 04:00 antecede `hf=05:42`, satisfaz a distância do início da véspera e a saída às 09:30 cabe no envelope inclusivo até 09:42. `app/ponto/turnos.py:62`, `:225`, `:298-307`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.

A L-020 estabelece a soberania do DNA da célula. A L-087 decide o papel da batida. Nenhuma delas estabelece precedência para D+1 pela coincidência da entrada com seu marco cadastrado. `app/docs/LEIS.md:71`, `:119`, `:121`.

## 2. RED novo

**Selo estático correto para a figura do x_2.**

- Usa batidas sintéticas e o `parear_turnos` real, com papel `Xi`. `app/ponto/tests/test_teto_vira_aviso.py:33-35`, `:121-133`.
- Exige os dois pares fechados, o dia D e `cross_meianoite=True`. `app/ponto/tests/test_teto_vira_aviso.py:134-142`.
- Consulta o teto pela função real e exige ausência do carimbo e do aviso C9. `app/ponto/tests/test_teto_vira_aviso.py:143-146`.
- Alcança o O95 e o `_data_do_turno` através de `_mk`. `app/ponto/turnos.py:1153-1168`, `:312-324`.

**RED na main integralmente revertida:** o import da linha 9 exige `pares_acima_do_teto`, símbolo introduzido pela obra em substituição ao leitor anterior. A reversão de x_5 torna esse import incompatível. O x_9 registra erro de carregamento do módulo. `app/ponto/tests/test_teto_vira_aviso.py:9`, `app/ponto/turnos.py:192`. Execução do RED-CERTO sobre a main [nao verificado].

## 3. Mutante t8

A substituição proposta em x_3 é localizada. Consultar `turnos` conserva o primeiro turno aberto durante o julgamento do segundo. Este recebe D+1 e `cross_meianoite=False`, derrubando a asserção da linha 142. `app/ponto/turnos.py:1149-1168`, `:1278`, `app/ponto/tests/test_teto_vira_aviso.py:142`.

O mutante reproduz o comportamento anterior nessa figura e também congela outras mudanças de ocupação ocorridas durante o próprio O95. A reconstrução pelo juiz definitivo permanece ativa. `app/ponto/turnos.py:1163`.

O x_3 relata morte por asserção na execução isolada. Certificação independente do mutante e do GREEN Django [nao verificado].

## FILA (5)

1. **HE crua.** Incidência com janela desligada ou afastada pela L-084 [nao verificado]. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`.
2. **Substituição de períodos pela ata.** Alcance integrado [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:736`.
3. **Comentários antigos.** Permanecem pendentes. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`.
4. **RED-CERTO, GREEN oficial e mutantes.** Certificação final [nao verificado].
5. **Lista ao DP.** Ampliar a medição para as cascatas acima, incluindo ganho e perda de C9, em ambas as direções e na fronteira de competência. `app/ponto/services/teto_na_lista.py:56-73`, `app/ponto/janelas.py:36-44`. Incidência e impacto financeiro [nao verificado].

A fila 5 ganhou alcance. Agravamento das demais pendências [nao verificado].

**Nota de verificação:** identidade Git do hash solicitado e execução independente dos testes [nao verificado]. Laudo obtido por leitura estática da cópia e dos anexos. [nao verificado]

## 18/12 02:57 · sessao 3bef51922b69 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: os três selos precisam de medição pelo executor confiável | proximo: preservar os julgamentos dentro do bwrap e executar as chamadas Docker no host | onde: bin/suite_impacto_host.sh:56-113

### 1. Inventário e prepush

**Escolho (c).** Preparação e julgamento dentro do bwrap, com execução dos containers pelo executor confiável. Os resultados de cada execução, incluindo o rc, retornam em arquivos RO. A medição continua incidindo sobre a árvore candidata. (`bin/tests/test_inventario_pessoal_no_commit.sh:23-29`, `bin/tests/test_prepush_testa_o_commit.sh:87-105`)

Já existe precedente para Docker lançado pelo host:

- Prepush materializa o commit e monta `$ARVORE_PUSH/app`. `bin/pre-push.sh:39-42,142-145`.
- Régua executa todos os selos e bloqueia diante de qualquer vermelho. `bin/regua.sh:134-145`.

Executar integralmente os dois scripts candidatos no host daria acesso ao daemon ao shell candidato. O executor deve controlar os comandos, argumentos e montagens. (`bin/suite_impacto_host.sh:56-57,105-113`)

Essa solução preserva os dois selos, seus casos MORDE e o portão obrigatório da bateria. Aplica LEI-AKITA 1, 5, 6 e 8, L-001, L-003 e L-070. (`CLAUDE.md:11-30`, `app/docs/LEIS.md:59-61,99`, `app/docs/CORTES.md:695`)

O literal de CURAS-PELO-OPUS-1812-0120 está [nao verificado] na cópia.

### 2. Cpuset

**Cabe no arquivo RO, como MUNDO.** O host coleta `docker ps` e `docker inspect`, entregando nome, comando e cpuset. O selo conserva a comparação com `TESTE_CPUSET`. (`bin/tests/test_cpuset_de_teste.sh:38-52`)

- `ps` com sucesso e zero containers → lista vazia válida.
- `ps` ou `inspect` falho → vermelho por medição indisponível.

Hoje a falha de `ps` desaparece na substituição de processo da linha 50. O RED fornecido já cobra rc 1. (`bin/tests/test_suite_impacto_host_mundo.sh:157-165`)

### 3. Sítios exatos da mudança proposta

| Arquivo e linhas atuais | Cura |
|---|---|
| `bin/tests/test_inventario_pessoal_no_commit.sh:20-38,41-66` | Separar preparação das regras normais e mutadas da execução Docker. Consumir ambas as saídas com rc, exigindo OK no caso normal e a coluna descoberta no MORDE. |
| `bin/tests/test_prepush_testa_o_commit.sh:82-108` | Materializar HEAD e obter `--montagem` dentro do isolamento. O executor realiza o par com e sem montagem. O selo julga ambos os resultados. Falha do Docker deve impedir verde. |
| `bin/tests/test_cpuset_de_teste.sh:38-52` | Consumir a fotografia RO quando `SELOS_MUNDO_DIR` estiver definido. Na chamada manual, verificar explicitamente o rc das consultas. |
| `bin/suite_impacto_host.sh:18-26,58-65,69,89-104` | Incorporar a aquisição do cpuset e as duas medições de árvore, incluindo preparação isolada, resultados RO e desconto do tempo gasto. |
| `bin/suite_impacto_host.sh:105-117` | Preservar isolamento de rede e `/run`. A execução direta das linhas 116-117 também merece guarda quando houver Docker acessível à candidata. |

**Ponto decisivo do prepush:** `$MNT` vem de código candidato. O executor precisa validar os argumentos e caminhos antes de entregá-los ao daemon. O MORDE deve distinguir staticfiles ausente de falha na execução do container. (`bin/tests/test_prepush_testa_o_commit.sh:91-105`, `bin/arvore_do_push.sh:50-82`)

### 4. Ordem e despacho

A árvore confirma a ordem do glob e o retorno no primeiro vermelho. Cpuset precede ensaio; inventário, prepush e publicação vêm depois. (`bin/suite_impacto_host.sh:8,35-48`)

O RELATO registra cinco voltas sem verde desde b0062d69c naquele censo. A totalidade das execuções históricas permanece [nao verificado]. (`app/docs/RELATO.md:618,7546`)

- **Opus** — os três selos, pela JUIZ-FECHADA e pelas ocorrências em inventário:6, prepush:4,59 e cpuset:23. `bin/codex_pergunta.sh:293-302,347-350`.
- **Codex** — `bin/suite_impacto_host.sh`, fora da lista literal. `bin/codex_pergunta.sh:297-302`, `CLAUDE.md:279-284`.

Pronto da cura exige RED, MORDE, bateria completa e inteira verde, preservando os tetos existentes. (`app/docs/CORTES.md:695`, `.claude/skills/cura-e-selos/SKILL.md:16-17,50-57`, `.claude/skills/suite-e-pistas/SKILL.md:20-24`)

Implementação e certificação da proposta [nao verificado].

## 18/12 02:54 · sessao 32c343f5a4f1 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

**OBRA: SELOS-LENTOS-CENSO-300 — bw1 parcialmente construída, bloqueada pela LISTA FECHADA.**

### Cura entregue

- O executor coleta `pg_database` e a lista de nomes no host, monta os arquivos somente para leitura e preserva o isolamento de `/run` e da rede. `bin/suite_impacto_host.sh:58-105`.
- Os dois selos consomem `SELOS_MUNDO_DIR` e preservam a medição direta quando chamados manualmente. Medição indisponível resulta em vermelho. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38-50`, `bin/tests/test_publicacao_sem_nome.sh:37-59`.
- O tempo da aquisição é descontado do teto do selo. `bin/suite_impacto_host.sh:9-24,58-64`.

### Bloqueio dos três selos restantes

O JUIZ-FECHADA também proíbe selos que nomeiam arquivos protegidos em comentários ou código. `bin/codex_pergunta.sh:293-302`.

| Selo protegido | Ocorrência |
|---|---|
| Inventário pessoal | `bin/tests/test_inventario_pessoal_no_commit.sh:6` |
| Prepush | `bin/tests/test_prepush_testa_o_commit.sh:4,59` |
| Cpuset | `bin/tests/test_cpuset_de_teste.sh:23` |

Esses três arquivos precisam da construção pelo Code.

### RED observado

| Caso | Antes | Depois |
|---|---|---|
| Lista de bancos limpa | Vermelho | Verde | [nao verificado]
| `sombra` ou `juliani_ref_x` | Sem medição | Vermelho pelo banco proibido |
| Leitura falha ou vazia | Sem leitura do host | Vermelho |
| Publicação limpa | Vermelho | Verde | [nao verificado]
| Publicação com nome sintético | Sem medição | Vermelho pelo achado |
| `docker ps` falho | Falso verde | Falso verde, pendente | [nao verificado]

Fonte do ensaio local com dublês: `bin/tests/test_suite_impacto_host_mundo.sh:135-167`.

O novo teste permanece com **rc 1 exclusivamente pelo cpuset protegido**. Os sete testes existentes do executor passaram localmente. `bin/tests/test_suite_impacto.py:957-1041`.

### Mutantes para o verificador

**m_bw_socket_montado** — o dublê de bwrap acusa exposição do socket. `bin/tests/test_suite_impacto_host_mundo.sh:37`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -105 +105 @@
-  bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
+  bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run --ro-bind /run/docker.sock /run/docker.sock \
```

**m_bw_ausente_lista_vazia** — os casos de leitura falha e vazia devem matar o mutante. `bin/tests/test_suite_impacto_host_mundo.sh:138-139`.

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -45,2 +45 @@
-if ! _lista="$(_ler_bancos 2>/dev/null)" \
-   || [ -z "$_lista" ]; then
+if ! _lista="$(_ler_bancos 2>/dev/null || true)"; then
```

**m_bw_docker_direto** — o selo volta a consultar Docker dentro do isolamento. `bin/tests/test_suite_impacto_host_mundo.sh:66,113-114`.

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -39 +39 @@
-  if [[ -v SELOS_MUNDO_DIR ]]; then
+  if false; then
```

**m_bw_publicacao_docker_direto** — mesma regressão no selo de publicação. `bin/tests/test_suite_impacto_host_mundo.sh:148`.

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -38 +38 @@
-if [[ -v SELOS_MUNDO_DIR ]]; then
+if false; then
```

**m_bw_cpuset_ps_falho** — mutante reservado à cura do Code. A forma abaixo é proposta para a futura implementação, ainda [nao verificado]. O RED existente está em `bin/tests/test_suite_impacto_host_mundo.sh:165`.

```diff
-    nomes=$(docker ps --format '{{.Names}}' 2>/dev/null) || exit 1
+    nomes=$(docker ps --format '{{.Names}}' 2>/dev/null || true)
```

### Estado da entrega

Quatro arquivos construídos na cópia. A conclusão dos três selos protegidos, a medição real do host, a suíte inteira e a certificação dos mutantes permanecem pendentes [nao verificado]. [nao verificado]

Commit reservado ao Code, conforme a proibição expressa do brief. Corpo previsto: [nao verificado]

```text
LEI-AKITA 6 e 8 — corrigir a fronteira de medição do MUNDO no executor confiável.

OBRA: SELOS-LENTOS-CENSO-300
```



## 18/12 02:52 · sessao 83d49f4def56 · O317 · construtor · origem=Code

**O317 b8 — construída.**

As três asserções agora exigem o instante injetado `instante(VIRADA, 12)`. Alterações restritas a `app/chamados/tests/test_dia_batida_c1.py:114`, `:146` e `:368`.

Verificação local:

- Antes da cura, 3 FAIL por ausência de `agora`.
- Após a cura, 19 testes passaram. [nao verificado]
- **Mutante em memória:** retirar `agora=agora` de `app/chamados/services/passivo_validado.py:548` provocou os três FAIL nas asserções corrigidas.

Certificação pelo Code e Opus pendente [nao verificado].

Commit pendente pela proibição expressa no brief. Mensagem para o responsável: [nao verificado]

```text
O317 b8: alinhar testes ao relógio injetado [nao verificado]

OBRA: O317
LEI-AKITA: padrao=juiz unico; origem=app/chamados/services/passivo_validado.py:548; RED=app/chamados/tests/test_dia_batida_c1.py:114,146,368
```

## 18/12 02:47 · sessao c4bfd5fcc432 · O122-ETAPA-2 · construtor · origem=Code

**O122-ETAPA-2 — cura entregue para verificação.**

- Lista, fragmento e JSON textual usam o mesmo fragmento de linha, com `textContent`, `data-nome` e fold conforme o JS. [views.py:93](escala/views.py#L93) · [hasner_filters.py:76](core/templatetags/hasner_filters.py#L76)
- RED de propriedade cobre os contraexemplos solicitados, termos presentes e ausentes nas três leituras. [test_o122_etapa2_filtro_em_tipos.py:551](escala/tests/test_o122_etapa2_filtro_em_tipos.py#L551)
- [r.md](r.md) contém quatro mutantes m21, cinco mutantes anteriores atualizados e o corpo do commit com LEI-AKITA. Os nove blocos passaram em `git apply --check`. [nao verificado]

**Pendências de certificação**

- Suíte, RED na c10, morte dos mutantes e contagem efetiva de consultas [nao verificado]. [nao verificado]
- Aplicabilidade de m01–m17 e m19 [nao verificado]. Manifesto original indisponível na cópia.
- O JSON textual reaproveita o posto carregado pelo vínculo e destina a consulta substituída ao catálogo. Comportamento sob alteração concorrente de posto [nao verificado]. [views.py:172](escala/views.py#L172)

Corpo do commit entregue em [r.md](r.md#corpo-do-commit-a-cargo-do-integrador), respeitando a proibição de executar `git commit`. [nao verificado]

## 18/12 02:43 · sessao 1dc03c4c5bf2 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: defeito na fronteira entre a bateria isolada e a medição do MUNDO | proximo: corrigir essa fronteira na volta corrente, preservando todas as asserções | onde: bin/suite_impacto_host.sh:68

## 1. Sítio da cura

**Escolho (c), realizando a separação proposta em (b) dentro do mesmo portão obrigatório.** A origem é a infraestrutura de execução dos selos, pela LEI-AKITA 1, 6 e 8. (`CLAUDE.md:11-30`, `app/docs/LEIS.md:59-61`)

- **(a) Expor o socket:** permitiria ao código da candidata comandar o daemon Docker do host. O `--unshare-net` continuaria isolando a rede do processo, mas o socket Unix permitiria operações pelo daemon, inclusive fora do alcance do `--ro-bind / /`. Isso comprometeria a proteção da bateria. (`bin/suite_impacto_host.sh:59-76`)
- **(b) Mover a medição:** o próprio selo distingue expressamente MUNDO, ARVORE e MORDE. A régua já dispõe de execução dos selos no host, com falha bloqueante. (`bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:20-24`, `bin/regua.sh:134-143`)
- **(c) Cura pela origem:** obter a lista real de `pg_database` mediante leitura controlada no host, pelo executor confiável, e entregá-la ao selo da candidata dentro do isolamento. O mesmo `_proibidos` julga a lista, os itens 2–4 continuam executados e o resultado completo continua obrigatório na volta e no pouso. (`bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:30-107`, `.claude/skills/suite-e-pistas/SKILL.md:20-24`)

**(b) é tirar selo?** Transferir somente a aquisição do dado, conservando seu julgamento e seu efeito bloqueante na bateria, é admissível. Transferir o item 1 exclusivamente para uma régua posterior reduziria a cobertura obrigatória da bateria e violaria o corte. (`app/docs/CORTES.md:695`, `CLAUDE.md:146-149`)

O RED da cura deve provar três situações:

- Medição indisponível resulta em vermelho.
- Lista real com banco proibido resulta em vermelho.
- Lista limpa permite o verde, desde que os demais itens passem. [nao verificado]

Essas condições já pertencem ao contrato do selo. (`bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:34-52,88-108`)

O anexo confirma que o item 1 ficou sem medição, os itens 2–4 passaram e a bateria abortou a volta antes da seleção de testes. (`x_1_volta_censo.txt:5-10,19-21`, `bin/suite_impacto.py:302-306`)

## 2. Censo dos demais selos

Há outros quatro selos com chamadas reais ao Docker, além do selo denunciado.

| Selo | Consequência deduzida do código |
|---|---|
| `test_inventario_pessoal_no_commit.sh` | **Vermelho.** Executa Docker real e exige `INVENTARIO_MODELOS: OK`. (`bin/tests/test_inventario_pessoal_no_commit.sh:20-36`) |
| `test_publicacao_sem_nome.sh` | **Vermelho.** Usa `docker cp` e `docker exec`, exigindo a lista de nomes do banco. (`bin/tests/test_publicacao_sem_nome.sh:43-47`) |
| `test_prepush_testa_o_commit.sh` | **Vermelho condicional.** Havendo `app/staticfiles` e o executável Docker, exige execução bem-sucedida no container. (`bin/tests/test_prepush_testa_o_commit.sh:82-105`) |
| `test_cpuset_de_teste.sh` | **Possível falso verde.** `docker ps` falha silenciosamente, o laço fica vazio e `invasores` permanece zero. (`bin/tests/test_cpuset_de_teste.sh:38-52`) |

**Nenhuma dessas quatro consequências foi medida no anexo.** A bateria retorna no primeiro vermelho, portanto o anexo fornecido é insuficiente para certificar os selos posteriores. (`bin/suite_impacto_host.sh:31-38`)

### Demais ocorrências de Docker, SSH, curl e psql

Chamadas substituídas por dublês ou fixtures:

- `bin/tests/test_acorda.sh:73,373-408`
- `bin/tests/test_codex_n_vagas.sh:280-288`
- `bin/tests/test_codex_pergunta.sh:978-988`
- `bin/tests/test_colher_rc.sh:116-131`
- `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:18-46`
- `bin/tests/test_deploy_portoes_antes_do_migrate.sh:80-114`
- `bin/tests/test_deploy_reload_gracioso.sh:43-77`
- `bin/tests/test_furo_encadeado_ao_cartorio.sh:25,111`
- `bin/tests/test_orcamento_contexto.sh:367`
- `bin/tests/test_pista_certifica.sh:15-24`
- `bin/tests/test_placar_conta_o_retido_do_lastro.sh:626-631`
- `bin/tests/test_rito.sh:48,202`
- `bin/tests/test_rm_com_guarda.sh:126-145`
- `bin/tests/test_suite_motivo.sh:18-26`
- `bin/tests/test_suite_pista_c16.sh:56-77,168`
- `bin/tests/test_suite_pouso_na_pista.sh:17,121,314`
- `bin/tests/test_suite_rota_pista.sh:49-50,186`
- `bin/tests/test_vigia_logins_sem_sobreposicao.sh:32-43`
- `bin/tests/test_volta_intermediaria_rc.sh:116-120`

Ocorrências em inspeções textuais, comentários ou casos sintéticos:

- `bin/tests/test_agente_no_modelo.sh:266-281`
- `bin/tests/test_codex_sonda.sh:128`
- `bin/tests/test_disco_estado.sh:74,106-110`
- `bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:25`
- `bin/tests/test_fonte_unica_antes_do_uso.sh:35`
- `bin/tests/test_hook_nao_e_copia.sh:101-104`
- `bin/tests/test_prepush_veredito_e_o_rc.sh:5`
- `bin/tests/test_recursos_sourced.sh:31-47`
- `bin/tests/test_segredo_fora_do_argv.sh:57`
- `bin/tests/test_sem_arquivo_de_mount.sh:5`
- `bin/tests/test_sondas_rollback.sh:64-67`
- `bin/tests/test_suite_sh.sh:82-83,106-134`

`prova_codex_pergunta_real.sh` usa Docker e socket reais, mas está fora do glob `test_*.sh` da bateria. (`bin/tests/prova_codex_pergunta_real.sh:109-111`, `bin/suite_impacto_host.sh:8`)

Outras duas dependências do ambiente do host merecem registro:

- `test_fabricante_seco.sh` consulta o crontab e admite indisponibilidade no modo padrão. (`bin/tests/test_fabricante_seco.sh:237-250,350`)
- `test_codex_estado_evento.sh` pula o caso real de systemd quando este está indisponível. (`bin/tests/test_codex_estado_evento.sh:99-109`)

## 3. Quem constrói e em qual obra

| Arquivo | JUIZ-FECHADA |
|---|---|
| `bin/suite_impacto_host.sh` | Fora da lista literal. |
| `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh` | Fora pelo conteúdo integral da cópia. |

Fundamento: a lista tem 12 arquivos e inclui adicionalmente os selos que nomeiam algum deles. (`bin/codex_pergunta.sh:293-303`) O conteúdo da base também participa do julgamento e sua conferência independente está **[nao verificado]**, pois a cópia não dispõe de metadados Git.

**Construtor destes dois arquivos, isoladamente: Codex.** É `bin/` comum, conforme `CLAUDE.md:277-284` e `bin/disjuntor.py:4187-4203`.

O pacote já despachado de SELOS-LENTOS-CENSO-300 e B3-SOLTA-INSTAVEL tem autorização específica para construção pelo opus, com mão única, verificador, inteira e APROVA-DIFF. (`app/docs/RELATO.md:12,9699`)

**Destino da cura:** incorporá-la à fatia corrente de SELOS-LENTOS-CENSO-300, por ser bug provado no caminho que impede seu certificado. Registrar SUITE-POR-IMPACTO como origem do defeito do instrumento. Uma obra nova é desnecessária pela LEI-AKITA 6 e pela ENTRADA-DE-OBRA. (`CLAUDE.md:23-24,233-238`, `app/docs/BACKLOG.md:1193,1528`)

O próximo passo é obter o RED da fronteira de execução e corrigir o portão, com todos os selos obrigatórios e a medição do MUNDO efetivamente realizada. (`CLAUDE.md:21-24`, `app/docs/CORTES.md:695`, `.claude/skills/cura-e-selos/SKILL.md:16-17`)

## 18/12 02:30 · sessao 1dbf31483591 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: completar a equivalência da busca com a main | onde: app/escala/views.py:92

## BLOQUEIO 1 — B1 residual

Os quatro casos específicos da c9 foram atendidos. Ainda existem contraexemplos à equivalência integral com a main. `app/core/templatetags/hasner_filters.py:214-250` · `app/escala/views.py:159-172`

| Contraexemplo | Main | C10 |
|---|---|---|
| `SemanalEquipe`, usando a escala Equipe do próprio RED | Encontra pela concatenação dos elementos do cabeçalho em `textContent`. | Perde o termo porque o leitor textual intercala separadores. |
| Apelido `STRAẞE`, consulta `straße` | O `toLowerCase()` produz `straße` nos dois textos. | O `upper()` produz `STRAẞE` no cadastro e `STRASSE` na consulta. Perde a correspondência em raízes e filhas. |
| `2 filhos`, raiz com duas variantes | Encontra pelo texto do cabeçalho. | A quantidade de variantes e esse descritor estão ausentes do texto pesquisável. |

Fundamento: `app/static/js/hasner-filter.js:4-5,37-39` · `app/templates/escala/tipos_lista.html:99,218` (main, x_1) · `app/core/filtro.py:85,201-203` · `app/core/templatetags/hasner_filters.py:125-127,229-241` · `app/escala/views.py:92-105`.

Os contraexemplos atingem as três leituras pelo recorte compartilhado, produzindo contador zero e JSON vazio quando o cadastro e a pessoa não contêm outra correspondência. `app/escala/views.py:159-172,214-224,299-307`

## 2. Fonte e legado

- **Fonte do texto:** as três leituras utilizam `_texto_busca_tipo()` e `rotulo_escala_texto()`. Apelido visível e horários das pausas têm helpers compartilhados com a ficha HTML. `app/escala/views.py:103-105,159,214,299` · `app/core/templatetags/hasner_filters.py:71,96,115,162,234,244`
- A divergência preexistente entre `nome_canonico()` e `nome_canonico_partes()` permanece na fila 6. A c10 acrescentou uma implementação do casamento textual cuja equivalência com o JavaScript é incompleta. `app/escala/models.py:449-452,515-518` · `app/escala/views.py:92-95`
- **Legado com dia 7:** protegido nas três leituras. O leitor captura o erro do nome canônico e prossegue até o desenho. A ficha HTML também captura a exceção. O quadro DP percorre os dias de 0 a 6. `app/core/templatetags/hasner_filters.py:83-86,222-250` · `app/escala/models.py:804-823`
- O dia negativo ainda pode produzir um nome de dia incorreto por indexação negativa. Permanece na fila cadastral. `app/escala/models.py:403,434,538`

A marca `sistema` foi recuperada na raiz. Nas filhas, a main pesquisava prioritariamente `data-nome`, portanto a marca visual isolada já ficava fora daquela busca. `app/templates/escala/tipos_lista.html:116,218` (main, x_1) · `app/static/js/hasner-filter.js:37-39` · `app/core/templatetags/hasner_filters.py:249`

## 3. REDs da c10

| RED | Mordida esperada na c9 | Falhas esperadas |
|---|---|---:|
| `:456` | Literal `ABCDEFGHIJK…` ausente do texto pesquisável. | 3 |
| `:477` | Marca `sistema` ausente. | 3 |
| `:485` | Dois termos separados, inclusive com acentos e ordem invertida, em raiz e filha. | 12 |
| `:501` | Retorno antecipado impede alcançar `Jornada continua`. | 3 |

Referências: `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:430-508` · `x_2_delta_c10.patch`, hunks de `rotulo_escala_texto` e `_pessoas_por_tipo`.

**Total esperado de 21 falhas**, coincidente com o resultado fornecido de 53 testes verdes na candidata e 21 falhas sem a cura. O código prevê falhas nas asserções de destaque e total, respectivamente nas linhas 437 e 451. Tracebacks completos e execução independente [nao verificado]. `x_9_red.txt:1-23` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:437,451`

A ressalva do apelido procede. Exatamente 12 caracteres já funcionavam na c9. O RED tem mordida efetiva no literal truncado mediante a injeção de 13 caracteres em memória. Incidência desse caso em registros persistidos [nao verificado]. `app/escala/models.py:113` · `app/core/templatetags/hasner_filters.py:72` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456-475`

## 4. Mutantes

| Mutante | Parecer por leitura |
|---|---|
| m20_apelido | Retira somente o literal visível. |
| m20_sistema | Retira somente a marca pesquisável. |
| m20_termos | Restaura a comparação por substring contínua. |
| m20_legado | Restaura o retorno antecipado da c9 no caminho de exceção. |
| m18 atualizado | Retira nome canônico, pausas e desenho. Conserva mordida pelos horários das pausas e pelo descritor. |

Fundamento: diffs em `x_4_construtor_c10.md` · `app/core/templatetags/hasner_filters.py:225-250` · `app/escala/views.py:159-172` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:411-428`.

**Os m20_* precisam do m18 atualizado.** A mudança para busca por termos enfraqueceu especificamente o selo do nome canônico integral. As consultas `Equipe · Semanal` e `12x36 · 08:00-12:00` podem casar pelo texto compacto, mesmo sem `canonico`. Falta um caso que isole essa contribuição. `app/core/templatetags/hasner_filters.py:229-241` · `app/escala/views.py:160-164` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:412,416`

Aplicação efetiva e morte individual dos mutantes [nao verificado].

## FILA (9)

Nenhuma piora demonstrada nos nove itens anteriores pelo delta c9→c10.

1. Juiz duplicado da lixeira e elegibilidade dos controles. `app/escala/views.py:210-212,329-349`
2. Comportamento sem JS do `+` e exclusão. `app/templates/escala/_tipos_resultado.html:27-28,50`
3. Legenda e emojis. `app/templates/escala/_tipos_resultado.html:42-50,83-88`
4. Relógio legado. `app/escala/views.py:443`
5. Leitores divergentes do CSV e leitor externo vulnerável. `app/escala/models.py:410-415,969` · `app/escala/views.py:402`
6. Derivação paralela dos nomes canônicos. `app/escala/models.py:449-452,515-518`
7. Opções de praça/posto após exclusão concorrente. `app/escala/views.py:125-140`
8. Hierarquia autorreferente. `app/escala/models.py:383-400`
9. Duplicação visual de pessoa inalcançável. `app/templates/escala/_tipos_resultado.html:75,100`

A redução de B2 permanece atendida. A árvore e o aviso continuam cobrindo todos os tipos com uso positivo, fechando a soma com `fu.n`. `app/escala/views.py:216,239,247,251-256`

---

Identidade criptográfica do hash, incidência em produção dos contraexemplos novos e certificação independente da suíte [nao verificado]. [nao verificado]

## 18/12 02:25 · sessao 95af3c5fb8c1 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e RED-CERTO, opus verificar | onde: app/chamados/tests/e4b_c12_ast.py:26

## Diagnóstico anterior à alteração

| Falha | Classificação | Evidência na k10 |
|---|---|---|
| (a) 3 erros | Dublê desatualizado | `test_selo_lapide_legado.py:81` e `auditar_invariantes_chamados.py:51` |
| (b) 3 falhas | Deslocamento de linha | `models.py:1547`, `:1845`, `:1865` |
| (c) 1 falha | Consequência de (b) | `test_e4b_c12_base_sitio_mudou.py:59` |

As três chamadas a `_gravar_estado` são idênticas às da k9 (`72313e643`, `models.py:1546`, `:1844`, `:1864`). O catálogo nominal foi atualizado nas respectivas linhas. `EXCECOES` permanece vazio e `CORPO` conserva nove entradas (`e4b_c12_ast.py:19-30`).

## Diff entregue

```diff
--- a/app/chamados/tests/e4b_c12_ast.py
+++ b/app/chamados/tests/e4b_c12_ast.py
@@ -26,3 +26,3 @@
-    ('chamados/models.py', 'ChamadoColaborador.reabrir', 1546, '_gravar_estado'),
-    ('chamados/models.py', 'ChamadoColaborador.encerrar', 1844, '_gravar_estado'),
-    ('chamados/models.py', 'ChamadoColaborador.encerrar_por_competencia_trancada', 1864, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.reabrir', 1547, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.encerrar', 1845, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.encerrar_por_competencia_trancada', 1865, '_gravar_estado'),
```

```diff
--- a/app/chamados/tests/test_selo_lapide_legado.py
+++ b/app/chamados/tests/test_selo_lapide_legado.py
@@ -71,2 +71,3 @@
     def _classificar(self, pares, datas):
+        import chamados.models as M
         from chamados.management.commands import auditar_invariantes_chamados as A
@@ -81,4 +82,4 @@
         class _PD:
             objects = _QS()
+            VIA_DESLIGAMENTO = M.PerguntaDisputa.VIA_DESLIGAMENTO

-        import chamados.models as M
```

## Sete ocorrências da suite [nao verificado]

| Caso | Antes | Depois |
|---|---|---|
| Acervo até o corte (`test_selo_lapide_legado.py:94`) | ERROR | OK¹ |
| Carimbo posterior (`:103`) | ERROR | OK¹ |
| Via sem corte (`:113`) | ERROR | OK¹ |
| Sítio `reabrir` (`models.py:1547`) | FAIL | OK |
| Sítio `encerrar` (`models.py:1845`) | FAIL | OK |
| Sítio `encerrar_por_competencia_trancada` (`models.py:1865`) | FAIL | OK |
| Identidade da árvore atual (`test_e4b_c12_base_sitio_mudou.py:54`) | FAIL | OK |

¹ Executados em memória com as funções e constantes reais extraídas da cópia. Execução pelo Django completo [nao verificado].

- **16 testes estruturais passaram**, incluindo os selos de botão direto, update e base congelada (`test_e4b_c12_selo.py:48-52`, `test_e4b_c12_base_sitio_mudou.py:36-44`). [nao verificado]
- **55/55 mutantes existentes morreram no subTest correspondente**, pelo verificador `e4b_c12_verificar.py:244-265`.
- Suite integral e certificação externa [nao verificado]. [nao verificado]

## Mutantes adicionais exercitados em memória

Cada mutação abaixo produziu `AssertionError` no teste correspondente. São mutações independentes sobre `auditar_invariantes_chamados.py`. [nao verificado]

**Escritor posterior ao corte** — morto por `test_selo_lapide_legado.py:109`.

```diff
@@ -477 +477 @@
-        if via in _lei and via not in PISO_I6_COM_CORTE:
+        if via in _lei:
```

**Exclusão do próprio dia do corte** — morto por `test_selo_lapide_legado.py:100`.

```diff
@@ -483 +483 @@
-            if _q is None or _q.date() <= PISO_I6_COM_CORTE[via]:
+            if _q is None or _q.date() < PISO_I6_COM_CORTE[via]:
```

**Admissão indiscriminada de via sem corte** — morto por `test_selo_lapide_legado.py:115`.

```diff
@@ -477 +477 @@
-        if via in _lei and via not in PISO_I6_COM_CORTE:
+        if via not in PISO_I6_COM_CORTE:
```

## Mensagem para commit pela sessão [nao verificado]

Padrão `selo`, conforme `docs/GLOSSARIO.md:15`.

```text
DESLIGADO-PORTA-DO-CHAMADO k11: sincroniza selos com a k10

OBRA: DESLIGADO-PORTA-DO-CHAMADO

LEI-AKITA: origem=CORPO e PisoComCorteTest, testemunha=_gravar_estado e universo_i6, RED=55 mutantes nominais e tres mutantes do piso, quem-mais-le=test_e4b_c12_base_sitio_mudou.py:54, juizes novos=0, padrao=selo
```

Diff restrito aos dois arquivos de teste apresentados, com `git diff --check` aprovado. Commit pendente pela sessão, conforme o brief. [nao verificado]

## 18/12 02:22 · sessao d88a1d3b0a72 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certifica RED/GREEN e mutante t8 | onde: app/ponto/tests/test_teto_vira_aviso.py:121

**DECIDIDO PELA LEI L-085: D**

- A O195 atribui à véspera o turno cuja saída cabe no envelope, inclusive na fronteira das 09:42. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.
- A célula soberana fornece os marcos do dia atribuído. A coincidência da entrada às 04:00 com o cadastro de D+1 não altera o critério escrito. `app/docs/LEIS.md:71`, `app/ponto/turnos.py:275-279`.

**Entrega:** teste novo afirmando dia D, teto de 732 minutos, ausência de C9 e `cross_meianoite=True`. `app/ponto/tests/test_teto_vira_aviso.py:121-146`.

**Verificação isolada:** t7 passou. A retenção provisória da t6, reconstituída conforme o anexo, e o mutante falharam por asserção na linha 142. Certificação Django e HEAD original da t6 [nao verificado]. [nao verificado]

**Mutante `t8_vespera_nao_liberada_o95`:** substituir `turnos_atuais=out` por `turnos_atuais=turnos` exclusivamente no O95. O RED detecta a atribuição indevida a D+1. `app/ponto/turnos.py:1163`.

Os sete patches anteriores conservam seus sítios, pois a entrega contém exclusivamente a alteração no teste. [nao verificado]

**Custo para a lista ao DP:** migração D+1 → D de 330 minutos de vão, teto 270 → 732 e retirada de um C9 no cenário apresentado. Pode atravessar a fronteira de competência. `app/ponto/turnos.py:177-213`, `app/ponto/janelas.py:36-44`. Incidência na frota e impacto financeiro [nao verificado].

OBRA: MOTOR-LE-O-TURNO  
LEI-AKITA: origem=O95, testemunha=_data_do_turno, RED=test_o95_vespera_liberada_pelo_fecho_anterior, juizes novos=0, padrao=juiz unico.

Diff entregue para commit separado pelo Code, conforme a proibição de commit pelo construtor. [nao verificado]

## 18/12 02:20 · sessao 526d84137ea1 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: cadeia c60 pelo Code | onde: app/ponto/motor_calculo_v2.py:2099

**Cura entregue na cópia.** No ensaio em memória, passaram os 28 testes da classe de intervalo pré-assinalado e o teste L-031, incluindo suas duas flags. `app/ponto/tests/test_intervalo_pre_assinalado.py:83`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152`

## 1. Diagnóstico anterior à cura

**(a) A entrada existe no mapa do juiz.** A premissa do pedido foi refutada pelo ensaio sobre a c59. Para o caso informado, `_dia_turno_juiz` contém a entrada de 16/11/2026 às 07:00, associada ao dia 16/11/2026.

O juiz do turno recebe batidas e template. A identidade do colaborador serve para alimentar os marcos do DNA quando disponível. `app/ponto/motor_calculo_v2.py:944–972`, `app/ponto/turnos.py:1526–1544`

O cadastro desaparecia posteriormente, pois `_cadastro_intervalo_da_jornada` selecionava exclusivamente o tipo do vínculo julgado, que era `None`. `app/ponto/motor_calculo_v2.py:2061–2099`

**(b) Censo dos chamadores.** Sete sítios externos chamam diretamente `calcular_mes`, todos fornecendo `colaborador_id`.

| Chamador | Cadastro declarado |
|---|---|
| `app/ponto/services/fechamento.py:413` | Tipo do vínculo da fatia |
| `app/ponto/services/fechamento.py:1039` | `None`, jornada órfã |
| `app/ponto/services/espelho.py:1232` | Tipo do vínculo ou `None` |
| `app/ponto/services/esmeril_espelho.py:176` | `ec.tipo_escala` |
| `app/relatorios/management/commands/diff_extrato_parcial.py:68` | Tipo do vínculo ou `None` |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:58` | Tipo do vínculo ou `None` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:58` | `ec.tipo_escala` |

Zero chamadas externas de apuração mensal sem identidade de colaborador foram encontradas pelo grep. A instanciação sem identidade encontrada em `app/ponto/selecao_periodo.py:36–40` declara o `tipo_escala` recebido e consome somente a geometria de `montar_periodos`.

## 2. Decisão e cura

A resposta é **o cadastro do motor sem colaborador e sem vínculo é o tipo declarado pelo chamador**. A L-031 atribui a decisão da indenização a esse cadastro. A L-085 atribui o dia ao juiz do turno. A L-020 estabelece a soberania da célula quando existente. `app/docs/LEIS.md:79,119,71`

A seleção da autoridade ficou explícita em `app/ponto/motor_calculo_v2.py:2099`. Com identidade de colaborador, a origem continua sendo julgada por `vinculo_do_dia`, inclusive quando a resposta é `None`. `app/escala/alimentacao.py:240–304`

## 3. RED e candidata

Resultados do ensaio em memória, com os módulos reais da obra e dependências Django substituídas por dublês.

| Caso | Candidata | Evidência |
|---|---|---|
| C1 | 480 trabalhados, desconto zero | `test_intervalo_pre_assinalado.py:91` |
| C2a | 480 trabalhados, desconto zero, contador 1 | `test_intervalo_pre_assinalado.py:125` |
| C2b | Tipo do DNA indisponível | `test_intervalo_pre_assinalado.py:148` |
| C2c | Cadastro vigente de 30 min, flag True | `test_intervalo_pre_assinalado.py:163` |
| C3 | `SEM_ENTRADA` | `test_intervalo_pre_assinalado.py:194` |
| C4 | 10 min suprimidos e indenizados | `test_intervalo_pre_assinalado.py:211` |
| L-031 False | `(660, 60, 0)` | `test_e3_metade_intervalo_cadastrado.py:162` |
| L-031 True | `(720, 0, 60)` | `test_e3_metade_intervalo_cadastrado.py:162` |

O teste L-031 original foi preservado. O RED novo falhou sobre a c59 por asserção, ao receber `(0, 'sem cadastro', (), False)` diante do cadastro declarado de 60 minutos. Também exige a consulta à juíza quando existe identidade de colaborador, mesmo sem vínculo passado. `app/ponto/tests/test_intervalo_pre_assinalado.py:166–187`

## 4. Mutantes

Os sete mutantes m59 provocaram falhas por asserção no ensaio em memória. O único que precisou de adaptação textual foi **m59_c2_tipo_reserva**, que continua derrubando C2a com 420 trabalhados em vez de 480. `app/ponto/tests/test_intervalo_pre_assinalado.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2096,7 +2096,7 @@
                 vinculo_julgado = vinculo_do_dia(cid, dia, vinculos, celulas={(cid, dia): celula})
         # L-031: sem identidade de colaborador ou vínculo, o cadastro é o tipo
         # declarado pelo chamador. Com identidade, a juíza escolhe a origem do dia.
-        tipo = escala if cid is None and vinculo is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if cid is None and vinculo is None else getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
             self._intervalos_sem_cadastro += 1
```

Mutantes novos, ambos exercitados:

- **m60_cadastro_sem_identidade** — restaurar `tipo = getattr(vinculo_julgado, 'tipo_escala', None)`. Cai na asserção de `app/ponto/tests/test_intervalo_pre_assinalado.py:176`.
- **m60_tipo_sem_vinculo** — substituir a condição por `vinculo is None`. Cai na asserção de `app/ponto/tests/test_intervalo_pre_assinalado.py:184`.

A catraca aceitou os números, a composição e as ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:516,542,572`

## 5. Entrega

Diff disponível em dois arquivos, com `git diff --check` verde. [nao verificado]

- [motor_calculo_v2.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-021410/app/ponto/motor_calculo_v2.py:2099)
- [test_intervalo_pre_assinalado.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-021410/app/ponto/tests/test_intervalo_pre_assinalado.py:166)

Corpo do commit para a sessão, conforme a proibição expressa de executar `git commit`. [nao verificado]

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=MotorBase._cadastro_intervalo_da_jornada, testemunha=cadastro_intervalo_do_dia e vinculo_do_dia, RED=L031 c60, quem-mais-le=apuração mensal e calculador, juizes novos=0, padrao=Single Source of Truth
```

Padrão conforme `app/docs/GLOSSARIO.md:11`.

Suite oficial Django, certificação RED-CERTO, 16 mutantes da c58 e DIFF de produção **[nao verificado]**. A execução direta encontrou `ModuleNotFoundError: No module named 'django.test'`. A certificação cabe ao Code e ao Opus. [nao verificado]

## 18/12 02:19 · sessao a72c960a9d6a · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutante e suite | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43

**Cura c9 aplicada.** A medição adquire `travar_entrega` antes de consultar a competência entregue, mantendo a trava até a conclusão da transação. `app/folha/export.py:599-618`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,255-257`.

**Diff da cura**

```diff
-    from folha.export import competencia_entregue
+    from folha.export import competencia_entregue, travar_entrega
@@
-    if ('_colabs_he_medidos' not in medicao or not empresa.janela_he_ativa
-            or competencia_entregue(empresa.pk, mes, ano)):
+    if '_colabs_he_medidos' not in medicao or not empresa.janela_he_ativa:
         return
-    vivos = {cid: {} for cid in medicao['_colabs_he_medidos']}
-    for ponta in medicao['he_pendente']:
-        vivos[ponta['colab']][ponta['dia']] = ponta['minutos_do_dia']
     with transaction.atomic():
+        travar_entrega(empresa.pk)
+        if competencia_entregue(empresa.pk, mes, ano):
+            return
+        vivos = {cid: {} for cid in medicao['_colabs_he_medidos']}
+        for ponta in medicao['he_pendente']:
+            vivos[ponta['colab']][ponta['dia']] = ponta['minutos_do_dia']
         snapshot = travar_retrato(empresa, mes, ano)
```

**RED**

Escrito antes da cura em [test_he_retem_so_o_colab.py](folha/tests/test_he_retem_so_o_colab.py:411). Exercita o comando real com entrega registrada durante a consulta, cobrindo retrato existente e ausente.

A falha esperada na c8b é a desigualdade do retrato na linha 449. Execução [nao verificado], pela proibição de acesso ao banco.

**Mutante `m9_trava_depois`**

```diff
     with transaction.atomic():
-        travar_entrega(empresa.pk)
         if competencia_entregue(empresa.pk, mes, ano):
             return
+        travar_entrega(empresa.pk)
```

Morte esperada pela mesma asserção em `app/folha/tests/test_he_retem_so_o_colab.py:449`. [nao verificado].

**Entrega**

- Sintaxe dos dois arquivos conferida e `git diff --check` limpo.
- Diff limitado aos dois arquivos citados.
- Commits separados pendentes pelo veto expresso ao construtor. [nao verificado]

```text
OBRA: PORTA-DO-EXPORT-SEM-BECO
LEI-AKITA: origem=_atualizar_retrato_he, testemunha=test_medicao_preserva_retrato_quando_entrega_concorrente_vence, RED=m9_trava_depois, juizes novos=0, padrao=Single Writer Principle
```

Padrão registrado em `app/docs/GLOSSARIO.md:12`.

## 18/12 02:18 · sessao 3be8cb286407 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: decidir e selar a migracao inversa D+1 -> D no O95 | onde: app/ponto/turnos.py:1163

## BLOQUEIO

### B1 — A retenção da data provisória foi curada, mas o alcance da mudança excede o previsto no x_2

Há um contraexemplo adicional, derivado estaticamente.

- Cadastro D: 21:30–05:42, teto de 732 minutos.
- Cadastro D+1: 04:00–04:30, teto de 270 minutos.
- Batidas em D+1: E 00:00, S 00:30 (`Xi`), E 04:00, S 09:30 (`Xi`).
- Fato posterior: E às 12:00 de D+2.

A derivação é a seguinte.

1. O laço atribui provisoriamente o primeiro turno a D. O segundo recebe D+1 porque o primeiro ocupa D em aberto. `app/ponto/turnos.py:301`, `:1278`, `:1423`.
2. O68b não recolhe o segundo turno, pois ele contém duas batidas. `app/ponto/turnos.py:974`, `:1052`.
3. O95 fecha o primeiro turno em D. Sua saída efetiva cai em D+1, liberando a guarda de ocupação da véspera. `app/ponto/turnos.py:1168`, `:1278`.
4. O95 julga o segundo turno sobre a lista já modificada. A saída às 09:30 cabe no envelope da véspera, que termina às 09:42. O segundo turno passa de D+1 para D. `app/ponto/turnos.py:225`, `:302`, `:1149`, `:1163`.

| Segundo turno, 330 minutos | T6 | T7 |
|---|---|---|
| Dia atribuído | D+1 | D |
| Teto | 270 min | 732 min |
| C9 | Presente | Ausente |
| `cross_meianoite` | False | True |

Derivação pelo código da candidata e pelo inverso do delta x_1. `app/ponto/turnos.py:177-189`, `:312-324`, `:1163-1168`. Execução [nao verificado].

A migração inversa decorre do próprio juiz existente. O custo declarado no x_2 contempla D → D+1. Esta sequência acrescenta D+1 → D e elimina um aviso C9. Bloqueio a certificação desse alcance até decisão sobre o comportamento e RED correspondente. `app/ponto/turnos.py:1149-1168`, `:1278-1281`.

## 1. B1 original — Curado

- O68b passa a saída efetiva `_sai` ao `_mk`. O95 faz o mesmo com `_last`. Ambos recebem a resposta de `_data_do_turno`. `app/ponto/turnos.py:1075`, `:1163`, `:319`.
- A consulta à véspera exclui por identidade somente o turno em julgamento. Os demais permanecem sujeitos à guarda, considerando seu estado naquele momento. `app/ponto/turnos.py:1277-1281`.
- `do_dia`, limite subsidiário e recusa pela absorção consultam os marcos de `fechado.data_turno`. `app/ponto/turnos.py:1076-1080`, `:1164-1166`.
- Os dois pós-passes publicam o objeto reconstruído integralmente. Não identifiquei outro fecho nesses caminhos que conserve a data pelo antigo `_replace`. `app/ponto/turnos.py:1083`, `:1168`.

A elegibilidade posicional da L-115 ainda consulta `t.data_turno` antes do fecho. Trata-se da seleção da candidata, anterior à atribuição definitiva. `app/ponto/turnos.py:982-1007`.

## 2. RED exigidos pelo x_2

Os seis casos estão presentes nos testes de O95 e O68b. `app/ponto/tests/test_teto_vira_aviso.py:100-144`.

| Saída | Dia esperado | Teto | Aviso |
|---|---|---:|---|
| 13:00 | D+1 | 360 min | 780 min |
| 11:00 | D+1 | 360 min | 660 min |
| 09:30 | D | 732 min | Ausente |

As expectativas são coerentes com a L-085 e com a fronteira da O195, anteriormente selada. O envelope termina às 09:42. `app/docs/LEIS.md:119`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.

Pelo inverso do x_1, a t6 conservaria D nos quatro casos de 11h e 13h, atingindo as asserções de dia e `cross_meianoite`. Os controles de 09h30 conservariam D. `app/ponto/tests/test_teto_vira_aviso.py:115`, `:140`, `app/ponto/turnos.py:302-307`.

**RED sem erro de importação ou fixture no ambiente Django:** [nao verificado]. O resultado isolado relatado no x_4 carece dos arquivos de execução na cópia. O x_9 contém erros de carregamento e não certifica essa execução.

## 3. Mutantes t7

| Mutante | Conferência estática |
|---|---|
| **a** | Restaura a retenção provisória da t6 nos dois pós-passes. Os testes das linhas 100 e 121 atingem essa diferença. | [nao verificado]
| **b** | Suprime exclusivamente a exceção L-084. O caso negativo exige par fechado sem aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56` |
| **c** | Suprime exclusivamente a recusa registrada pela absorção. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98` |
| **d** | Os casos de 15h alcançam os pós-passes e excedem o subsidiário de 14h. Os de 12h são controles positivos. `app/ponto/tests/test_teto_vira_aviso.py:156-191` |
| **e** | A igualdade de 732 minutos diferencia `<=` de `<`. O controle de 733 minutos exige aviso. `app/ponto/tests/test_teto_vira_aviso.py:193-199` |
| **f** | A repetição `[turno, turno]` exige uma única publicação. `app/ponto/tests/test_teto_vira_aviso.py:201-206` |

O mutante **a** restaura o comportamento histórico da t6. Os demais introduzem perturbações isoladas das respectivas proteções. Em particular, **e** e **f** alteram fronteira e deduplicação já protegidas pelo comportamento vigente. `app/ponto/turnos.py:180`, `:207`, `:1080`, `:1166`.

As lacunas estáticas de B4 estão preenchidas. Morte individual dos mutantes [nao verificado].

## 4. Sete patches rebaseados

Os sete patches abaixo passaram individualmente em `git apply --check`, pela entrada padrão, sobre a cópia recebida. Nenhum arquivo foi alterado. Identidade independente do HEAD Git [nao verificado].

Conservo os sete. Há sobreposição de cobertura, especialmente entre os dois mutantes de supressão do envelope O95 e os de retorno do veto diário. A morte de um mutante composto em outro sítio não certificaria a guarda isolada. `app/ponto/turnos.py:1080`, `:1166`, `:1429`.

**t2_m03_teto_di_rio_volta_a_cortar_no_**

Necessário para isolar o retorno do veto diário no O95. `app/ponto/tests/test_teto_vira_aviso.py:100`, `:256`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

**t4_m3_fecho_o68b_acima_das_26_h**

Necessário para certificar o corte absoluto na via posicional O68b. `app/ponto/tests/test_teto_vira_aviso.py:69-82`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if (_excede_envelope_de_fecho(dur_s) or not do_dia or recusada_na_absorcao) and dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
```

**t4_m4_fecho_o95_acima_das_26_h**

Necessário para certificar que o teto cadastrado maior não alarga o envelope absoluto do O95. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if (_excede_envelope_de_fecho(dur_s) or not do_dia) and dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

**t4_m6_teto_di_rio_volta_a_cortar**

Necessário para certificar a retirada do veto diário nas três vias, inclusive E→S com exceção L-084. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36`, `app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
@@ -1426,7 +1426,16 @@
         elif t == "S":
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                dia = _data_do_turno(cur["entrada"], _vespera(cur), b, cont_max_s)
+                marcos = (marcos_por_dia or {}).get(dia)
+                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
+                corta_pelo_teto = False
+                if do_dia and dur_s > teto_s:
+                    from ponto.motor_calculo_v2 import MotorBase
+                    limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
+                    corta_pelo_teto = (_dist_marco(cur["entrada"].timestamp, [marcos[0]]) <= limite
+                                      or _dist_marco(b.timestamp, [marcos[1]]) <= limite)
+                if _excede_envelope_de_fecho(dur_s) or corta_pelo_teto:
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

**t5-comercial-corte-do-teto**

Necessário conservar a prova na porta Comercial. Há sobreposição comportamental com t4_m6 nessa fixture. O mutante também reintroduz a consulta civil, portanto a certificação deve observar a falha do teste Comercial especificamente. `app/ponto/tests/test_teto_vira_aviso.py:419`, `app/ponto/tests/test_contract_no_batida_date.py:391-398`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
@@ -1426,7 +1426,10 @@
         elif t == "S":
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                teto_s, do_dia = _teto_da_jornada(
+                    (marcos_por_dia or {}).get(data_local(cur["entrada"].timestamp)),
+                    ENVELOPE_FECHO_SEGUNDOS)
+                if _excede_envelope_de_fecho(dur_s) or (do_dia and dur_s > teto_s):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

**t5-o95-26h-exclusivas**

Necessário para isolar a inclusão das 26h exatas no O95. O M5 global descrito no x_3 tem cobertura sobreposta, mas seu patch vigente [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if dur_s >= ENVELOPE_FECHO_SEGUNDOS or (not do_dia and dur_s > teto_s):
             continue
         out[i] = fechado
     return out
```

**t5-o95-sem-26h**

Necessário para certificar a supressão completa do limite absoluto. O teste de 26h01 também morde t4_m4, cuja perturbação admite apenas a faixa permitida pelo teto maior. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if not do_dia and dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

## 5. Quem mais lê e quais valores podem mudar

**Há mudança além da troca de dia.** Os próprios testes novos demonstram que uma candidata de 15h pode deixar de fechar quando o dia definitivo carece de teto cadastrado. `app/ponto/tests/test_teto_vira_aviso.py:169-191`.

| Leitor | Efeito conferido |
|---|---|
| `pares_acima_do_teto` | Mudam o teto, os marcos e a presença do aviso. `app/ponto/turnos.py:177-189`, `:210-213` |
| `teto_na_lista` | Podem mudar competência, vínculo, template e dono. `app/ponto/services/teto_na_lista.py:57-73` |
| Cadastro x Realidade | Publica a mudança da lavra C9. `app/escala/services/cadastro_realidade.py:426-440` |
| Espelho | Podem mudar minutos realizados, estado aberto e pendências. `app/ponto/services/espelho.py:696`, `:760`, `:821-825` |
| Motor | Mudam o mapa do dia e, conforme o fecho aceito, os períodos e anomalias. `app/ponto/motor_calculo_v2.py:985-998`, `app/ponto/adaptador_motor.py:75-82` |

**Competência 09.** Com corte 21, uma migração entre 20/09 e 21/09 desloca a atribuição entre competências 09 e 10. A direção inversa encontrada também permite essa travessia. `app/ponto/janelas.py:36-44`.

A guarda de 09 permanece presente e reconfirma o bloqueio de escrita para as empresas que efetivamente exportaram. `app/ponto/services/fechamento.py:39`, `:1084-1087`, `:1875-1879`. Dias efetivamente atingidos em produção e valores financeiros [nao verificado].

## 6. Comentário e ramo de véspera ocupada

O comentário novo descreve corretamente o ramo alcançável. O teste `test_vespera_ocupada_por_outro_turno_aberto` cria E às 00h, E às 02h e S às 05h42. A primeira E vira turno aberto de D antes de o segundo par consultar a véspera. `app/ponto/tests/test_teto_vira_aviso.py:146-154`, `app/ponto/turnos.py:1423`.

Retirada a condição `t.saida is None`, o segundo par herdaria D e derrubaria a asserção. A mordida é demonstrável estaticamente. A execução dessa mutação [nao verificado].

## 7. Classes de reprovação

| Classe | Laudo |
|---|---|
| Juiz duplicado | Curada nos dois pós-passes. `app/ponto/turnos.py:1075`, `:1163` |
| Derivação paralela | Nenhuma nova derivação do dia identificada nesses fechos. `app/ponto/turnos.py:312-324` |
| Relógio fora da borda | Envelope absoluto e prova por instante preservados. `app/ponto/turnos.py:225`, `:387`, `:1080`, `:1166` |
| Selo sem mordida | Mordidas estáticas identificadas. Execução individual [nao verificado]. |
| Dia do turno × dia civil | Carimbo e leitor convergem para `data_turno`. Permanece o bloqueio de alcance da migração inversa. `app/ponto/turnos.py:177`, `:210`, `:1278` |

## FILA (5)

1. Medir HE crua com janela desligada ou afastada pela L-084, conforme condição de pouso do x_2. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`. Incidência [nao verificado].
2. Substituição de períodos pela ata, caminho preexistente. `app/ponto/motor_calculo_v2.py:678`, `:736`. Alcance integrado [nao verificado].
3. Atualizar os comentários antigos do cron e a descrição do teto compartilhado na função de envelope da véspera. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`.
4. RED-CERTO Django, GREEN oficial e rodada individual dos mutantes na cadeia final [nao verificado].
5. Sonda de impacto e lista ao DP, incluindo as duas direções de migração e a fronteira de competência. Impacto nominal [nao verificado].

**Veredito:** B1 original e B4 estão curados estaticamente. O novo bloqueio é a certificação da migração inversa demonstrada no O95. `app/ponto/turnos.py:1149-1168`.

## 18/12 02:14 · sessao 75d30c419c9f · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: serializar a relavra de HE com a entrega do TXT | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40

## 1. B1 — Curado

Os colaboradores retidos exclusivamente por HE percorrem as mesmas testemunhas estruturais dos elegíveis.

- `medir` inclui ambos no mesmo laço, contabilizando as divergências de PDF, topo, builder, rubricas e DiaPago. `app/folha/porta_export.py:532–627`.
- `cartao_x_txt_divergentes` aplica o mesmo filtro de elegibilidade. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:56–70`.
- Uma decisão posterior ao carimbo pode alterar a elegibilidade individual, mas a divergência estrutural anteriormente encontrada continua impedindo a geração. O teste combina precisamente esses acontecimentos. `app/folha/tests/test_he_retem_so_o_colab.py:201–219`.

O contraexemplo específico de B1 está fechado.

## 2. B3 — Batida curada, comando ainda vulnerável

A batida voltou à assinatura anterior constante dos diffs fornecidos. A chamada conserva `serializar=True` e deixou de fornecer a relavra de HE. `app/ponto/registro_batida.py:254–262`.

O argumento `apos_lavra` continua tendo leitor legítimo na revogação da recusa automática. `app/ponto/services/fechamento.py:2145–2171`, `app/ponto/portas/he.py:549–550`.

**Bloqueio residual de B3:** o comando de medição verifica `competencia_entregue` antes de adquirir a trava do retrato. Essa trava protege o snapshot, enquanto a geração do TXT usa a trava da Empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–58`, `app/chamados/models.py:3196–3204`, `app/folha/views.py:135–137`.

Existe a seguinte sequência possível:

1. O POST passa pela porta enquanto o carimbo anterior está verde. `app/folha/views.py:136–141`.
2. Uma nova medição começa e encontra a competência ainda sem entrega registrada. `app/folha/porta_export.py:1190–1194`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–41`.
3. O POST registra o TXT e confirma sua transação. `app/folha/views.py:105`, `app/folha/views.py:279`.
4. A medição grava ou relavra o snapshot dessa competência, sem consultar novamente a entrega. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:47–58`.

A reprodução concorrente está [nao verificado]. O caminho de escrita introduzido pela obra está identificado no código.

A correção precisa compartilhar a serialização de entrega antes da consulta a `competencia_entregue`. O teste atual de B3 exercita a batida após entrega, deixando essa concorrência do comando descoberta. `app/folha/export.py:599–618`, `app/folha/tests/test_he_retem_so_o_colab.py:411–448`.

## 3. Passada única e L-111

A medição ocorre uma vez. A atualização do retrato e a conclusão compartilham a transação, de modo que uma exceção propagada pelo escritor impede a gravação do novo carimbo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252–261`.

Com dados estáveis, o caminho contempla os três casos exigidos, retrato ausente, minutos alterados e dia desaparecido. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–58`, `app/folha/tests/test_he_retem_so_o_colab.py:387–409`.

A igualdade final entre o retrato relavrado e os minutos da medição ainda depende da estabilidade dos dados durante o comando. A relavra apura novamente o espelho e `concluir` recebe o resultado original de `medir`. `app/ponto/services/he_pendente_lavrado.py:299–310`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252–255`. Ocorrência de divergência nessa janela [nao verificado].

**L-111:** `_atualizar_retrato_he` continua com chamador de produção, e `relavrar_colaborador` conserva dois caminhos legítimos de chamada. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:58,254`, `app/ponto/portas/he.py:550`. A retirada do laço não deixou função órfã identificada.

## 4. B8 — Curado

A asserção independente sobre `conferir.__doc__` voltou. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:70`.

A docstring do retrato descreve corretamente a leitura dos minutos gravados pelo juiz, a decisão vigente e a medição ao vivo. A afirmação sobre atualizar a competência aberta corresponde ao caminho nominal, sujeita ao bloqueio B3 acima. `app/ponto/services/he_pendente_lavrado.py:14–19`, `app/folha/export.py:1127–1137`, `app/folha/porta_export.py:540–543`.

## 5. Testes alterados da c6 [nao verificado]

| Teste | Conferência | [nao verificado]
|---|---|
| Pendente fora e TXT dos demais | Mudança autorizada por B1. Conserva retenção e download. `app/folha/tests/test_he_retem_so_o_colab.py:172–188` |
| Exclusão das testemunhas | Inversão necessária por B1. `app/folha/tests/test_he_retem_so_o_colab.py:190–199` |
| Builder nos dois sentidos da relavra | Conserva a exigência de divergência em ambos. `app/folha/tests/test_he_retem_so_o_colab.py:366–385` |
| Minutos alterados, dia removido e retrato ausente | Conserva as asserções de resultado e exige uma medição. `app/folha/tests/test_he_retem_so_o_colab.py:132,387–409` |
| Relavra pela batida | Substituição autorizada pelo corte de B3. `app/folha/tests/test_he_retem_so_o_colab.py:411–448` |
| Saída após meia-noite | Conserva os dias afetados, a serialização e o veredito da célula. `app/ponto/tests/test_resolver_passa_na_frente.py:458–474` |

Os três testes restaurados na c8b conservam as verificações do efeito mensal e da chamada de recálculo. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:249–250`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:117–120`, `app/ponto/tests/test_juiz_unico_eventos.py:215`.

Correspondência byte a byte com a main [nao verificado]. A cópia não disponibiliza metadados Git consultáveis [nao verificado].

O anexo registra **162 testes verdes na candidata e 12 falhas no RED combinado**. `x_9_red.txt:1–2`. Morte individual dos mutantes [nao verificado]. [nao verificado]

## 6. Escritores e leitores

### MetricaSnapshot de HE

| Campo | Escritor | Leitor |
|---|---|---|
| `chave`, `escopo`, `escopo_id`, `data_ini`, `data_ref` | `app/ponto/services/he_pendente_lavrado.py:253–257` | `app/ponto/services/he_pendente_lavrado.py:261–283,313–319` |
| `detalhe.colabs[].colab`, `dias[].data`, `dias[].minutos` | `app/ponto/services/he_pendente_lavrado.py:98–115,309–310` | Juiz `app/folha/export.py:1127–1138` e atualizador `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:54–56` |
| `dias[].estado`, `pontas`, totais individuais | `app/ponto/services/he_pendente_lavrado.py:98–116` | Gestão de HE `app/ponto/services/gestao_he.py:234–326` |
| `numerador`, `denominador`, `valor`, `detalhe` | `app/ponto/services/he_pendente_lavrado.py:243–257` | Leitura do snapshot `app/ponto/services/he_pendente_lavrado.py:313–319`. Consumidor específico dos escalares [nao verificado] |
| `calculado_em`, `detalhe.relavrado_em` | `app/inteligencia/models.py:96`, `app/ponto/services/he_pendente_lavrado.py:249,309` | `app/ponto/views.py:810,836,943,975` |

### Carimbo da porta

| Campo | Escritor | Leitor |
|---|---|---|
| Chave, empresa, competência, dia e tentativa | `app/folha/porta_export.py:795–800` | `app/folha/porta_export.py:1383–1398` |
| `valor` | `app/folha/porta_export.py:797` | `app/folha/porta_export.py:1364,1399–1406` |
| `he_pendente` | `app/folha/porta_export.py:765,818` | No retorno vivo, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:44–45`. Leitor específico do campo persistido [nao verificado] |
| `he_pendente_trava_dias`, `he_pendente_trava` | `app/folha/porta_export.py:767–768,819–820` | Reconhecimento do carimbo antigo `app/folha/porta_export.py:1356–1364` |
| Listas estruturais e `cartao_x_txt` | `app/folha/porta_export.py:801–808` | `conferir` em `app/folha/porta_export.py:839–870` |
| `_colabs_he_medidos` | Retorno transitório `app/folha/porta_export.py:766` | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–45,275` |

### RetratoFolha

| Campo | Projeção | Leitor |
|---|---|---|
| `status`, `motivo`, `detalhe` | `app/folha/retrato_folha.py:1248–1249,1268–1269` | `app/folha/retrato_folha.py:91–121`, `app/folha/views_retrato.py:293–294` |
| `dias`, `datas`, `motivos_por_dia` | `app/folha/retrato_folha.py:1250–1251,1266–1267` | `app/folha/retrato_folha.py:103–121,985` |
| `dono`, `tipo`, `saldo` | `app/folha/retrato_folha.py:1256–1260` | `app/folha/retrato_folha.py:477–560` |
| `acoes`, `tarefas_retencao`, endereços e minutos publicados | `app/chamados/services/tarefa_do_dia.py:1241–1251`, `app/folha/retrato_folha.py:1257–1258` | `app/folha/portas_retencao.py:287–305`, `app/folha/retrato_folha.py:1038–1043` |
| `linhas`, `lavrado_em` | `app/folha/management/commands/lavrar_retrato_folha.py:65–79` | `app/folha/views_retrato.py:194–205`, `app/folha/vigia_retido_calado.py:59–77` |

A autoridade da decisão permanece em `DecisaoHE`, escrita pela porta de HE e lida em lote pelo juiz de exportação. `app/ponto/portas/he.py:44–94`, `app/ponto/services/gestao_he.py:69–97`, `app/folha/export.py:1135–1137`.

**Veredito:** devolver exclusivamente pelo caminho residual de escrita de B3. Mantida a fila de cinco itens determinada pelo corte. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–58`, `x_5_decisao_escalonada.md:1–3`.

Nenhuma execução em banco ou alteração de arquivo realizada nesta verificação.

## 18/12 02:09 · sessao ab083e99fff9 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: cadeia c59 | onde: app/ponto/motor_calculo_v2.py:2777

**Cura C1–C4 entregue na cópia.** No ensaio em memória, os seis REDs falharam por asserção sobre a c58, os 27 testes da classe passaram na candidata e os sete mutantes morreram por asserção. `app/ponto/tests/test_intervalo_pre_assinalado.py:83`

A execução com Django permanece **[nao verificado]**. O Python disponível devolveu `ModuleNotFoundError: No module named 'django.test'`. `app/ponto/tests/test_intervalo_pre_assinalado.py:7`

## Cura e RED

| Caso | HEAD c58 | Candidata | Evidência |
|---|---|---|---|
| C1 | 420 trabalhados, 60 descontados | 480 trabalhados, desconto zero, contador 1 | `app/ponto/tests/test_intervalo_pre_assinalado.py:83` |
| C2a | `ValueError` | 480 trabalhados, desconto zero, contador 1 | `app/ponto/tests/test_intervalo_pre_assinalado.py:108` |
| C2b | `ValueError` | `(0, 'tipo do DNA indisponivel', (), False)` | `app/ponto/tests/test_intervalo_pre_assinalado.py:137` |
| C2c | Duração 60, flag False | Duração 30, flag True | `app/ponto/tests/test_intervalo_pre_assinalado.py:150` |
| C3 | Indenização 1,0 h | `SEM_ENTRADA` | `app/ponto/tests/test_intervalo_pre_assinalado.py:166` |
| C4 | Suprimido e indenizado zero | Ambos 10 minutos | `app/ponto/tests/test_intervalo_pre_assinalado.py:174` |

C4 recolhe os cinco campos da pausa antes dos descartes do período aberto. O núcleo ignora o par cuja saída é `None`, portanto os dois campos de duração sem horário daquele período recebem zero no transporte para a subtração aritmética. O controle de rateio verifica essa propriedade. `app/ponto/calculador/nucleo.py:143`, `app/ponto/calculador/alimentacao.py:101`, `app/ponto/tests/test_intervalo_pre_assinalado.py:312`

A catraca conservou 9 pareadores, 54 derivações, composição e ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:504`, `app/core/tests/test_medida_turno_do_par.py:558`

## Diff

Disponível na cópia, com `git diff --check` verde. [nao verificado]

```text
 app/ponto/calculador/alimentacao.py              |  17
 app/ponto/calculador/regras.py                   |  12
 app/ponto/juiz_batida.py                         |   4
 app/ponto/motor_calculo_v2.py                    |  49
 app/ponto/tests/test_intervalo_pre_assinalado.py | 186
 5 files changed, 219 insertions(+), 49 deletions(-)
```

O controle anterior que exigia `ValueError` para a geradora indisponível agora exige a resposta `sem cadastro`, conforme C2. Os controles numéricos receberam candidatos de vínculo para exercer a regra julgada. `app/ponto/tests/test_intervalo_pre_assinalado.py:61`, `app/ponto/tests/test_intervalo_pre_assinalado.py:475`

## Mutantes

Os sete blocos abaixo passaram em `git apply --check --verbose` sobre a candidata. Cada resultado corresponde à execução do respectivo teste em memória. [nao verificado]

**m59_c1_civil** — cai C1, 480 contra 420. `app/ponto/tests/test_intervalo_pre_assinalado.py:91`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2776,7 +2776,7 @@
 
         def chave_da_pausa(entrada):
             entrada_local = localizar(entrada)
-            dia = _dia_turno_juiz.get(entrada_local)
+            dia = _dia_turno_juiz.get(entrada_local, entrada_local.date())
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
 
```

**m59_c2_raise_motor** — cai C2a pela asserção que acusa o `ValueError`. `app/ponto/tests/test_intervalo_pre_assinalado.py:123`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2089,6 +2089,8 @@
                     para_dna=True,
                     celulas={(cid, dia): celula},
                 )
+                if vinculo_julgado is None and not (getattr(celula, 'dna', None) or {}).get('tipo_escala_id'):
+                    raise ValueError(f'Vínculo gerador indisponível para a pausa de {cid} em {dia}.')
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
                 if vinculo is not None:
```

**m59_c2_raise_juiz** — cai C2b pela asserção que acusa o `ValueError`. `app/ponto/tests/test_intervalo_pre_assinalado.py:147`

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -183,7 +183,7 @@
 
             tipo_escala = TipoEscala.objects.filter(pk=tipo_id).first()
             if tipo_escala is None:
-                return 0, 'tipo do DNA indisponivel', (), False
+                raise ValueError(f'Tipo de escala indisponível para a pausa em {dia}.')
         if tipo_escala is None:
             return 0, 'sem cadastro', (), False
         marcos = dna.get('marcos') or {}
```

**m59_c2_vinculo_passado** — cai C2c, duração 30 contra 60. `app/ponto/tests/test_intervalo_pre_assinalado.py:163`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2089,6 +2089,8 @@
                     para_dna=True,
                     celulas={(cid, dia): celula},
                 )
+            elif vinculo is not None:
+                vinculo_julgado = vinculo
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
                 if vinculo is not None:
```

**m59_c2_tipo_reserva** — cai C2a, 480 contra 420. `app/ponto/tests/test_intervalo_pre_assinalado.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2094,7 +2094,7 @@
                 if vinculo is not None:
                     vinculos = [vinculo] + [v for v in vinculos if v.pk != getattr(vinculo, 'pk', None)]
                 vinculo_julgado = vinculo_do_dia(cid, dia, vinculos, celulas={(cid, dia): celula})
-        tipo = getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
             self._intervalos_sem_cadastro += 1
```

**m59_c3_default_true** — cai C3, indenização indevidamente presente em `valores` com 1,0 h. `app/ponto/tests/test_intervalo_pre_assinalado.py:171`

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -690,7 +690,7 @@
            ausencia_inteira=None, parciais=None, rubricas_ft=None, tipo_ciclo=None,
            dobra_normal_min=None, feriado_classificado=True,
            minutos_base_da_he=None, pausa_base_da_he_min=None,
-           intervalo_apurado=None, intervalo_indenizavel=None, pares_noturnos=None):
+           intervalo_apurado=None, intervalo_indenizavel=True, pares_noturnos=None):
     """As rubricas de UM dia. -> Rubricas
 
     OS SEIS ARGUMENTOS NOVOS (S5b-4-REGRAS, 01/10) SAO OPCIONAIS, e a opcionalidade e o contrato:
```

**m59_c4_continue_antes** — cai C4, 10 minutos indenizados contra zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:188`

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -95,16 +95,6 @@
             _mais('sem_dia_da_jornada')
             continue
         e, s = getattr(p, 'efetivo_entrada', None), getattr(p, 'efetivo_saida', None)
-        if getattr(p, 'intra_devida', None) is not None:
-            # O núcleo soma os pares fechados. O aberto transporta a pausa
-            # apurada, mas a sua duração sem horário não reduz esses pares.
-            desconta_duracao = e is not None and s is not None and s > e
-            out['intervalo_apurado_por_dia'].setdefault(_dia, []).append((
-                p.intra_devida, p.intra_gozada, p.intra_descontada_sem_batida, p.intra_suprimida,
-                p.minutos_intrajornada_indenizada,
-                p.intra_sem_horario if desconta_duracao else 0,
-                p.intra_sem_horario_na_base if desconta_duracao else 0,
-            ))
         if e is None:
             # periodo que o motor nao carimbou (aberto antes da janela, ou ramo sem segmento)
             if getattr(p, 'turno_aberto', False) or getattr(p, 'saida', None) is None:
@@ -139,6 +129,16 @@
             out['pares'].append((e, None, _dia))
             _mais('turno_aberto')
             continue
+        if getattr(p, 'intra_devida', None) is not None:
+            # O núcleo soma os pares fechados. O aberto transporta a pausa
+            # apurada, mas a sua duração sem horário não reduz esses pares.
+            desconta_duracao = e is not None and s is not None and s > e
+            out['intervalo_apurado_por_dia'].setdefault(_dia, []).append((
+                p.intra_devida, p.intra_gozada, p.intra_descontada_sem_batida, p.intra_suprimida,
+                p.minutos_intrajornada_indenizada,
+                p.intra_sem_horario if desconta_duracao else 0,
+                p.intra_sem_horario_na_base if desconta_duracao else 0,
+            ))
         if s <= e:
             # O PAR COLAPSADO PELO BLOQUEIO DO HE100 NAO E INVERTIDO PELA JANELA: o motor o publica em
             # `dias_sem_previsto_fora_da_janela` (dia + hora da entrada), e o contador diz o que a conta faz
```

**Os 16 mutantes anteriores da c58 estão [nao verificado].** Seus blocos e nomes individuais não vieram nos anexos nem foram localizados nos arquivos versionados da cópia.

## Comandos

A tentativa de execução direta, sobre a c58 e sobre a candidata, devolveu seis erros de importação em ambos os casos. `app/ponto/tests/test_intervalo_pre_assinalado.py:7`

```bash
classe=ponto.tests.test_intervalo_pre_assinalado.IntervaloPreAssinaladoTest
casos=(
  test_c1_sem_dia_julgado_nao_desconta_cadastro
  test_c2a_geradora_de_outro_colaborador_sem_tipo_no_dna
  test_c2b_tipo_do_dna_inexistente
  test_c2c_juiza_escolhe_vinculo_vigente_sem_celula
  test_c3_sem_flag_e_sem_apurado_nao_decide_indenizacao
  test_c4_calculador_recolhe_indenizacao_da_cauda_aberta
)
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest "${casos[@]/#/$classe.}"
```

O ensaio em memória executou os métodos reais da obra e os testes acima, com as dependências Django substituídas por dublês e os métodos relevantes dos modelos extraídos por AST. Os comandos foram executados mediante here-doc com `PYTHONDONTWRITEBYTECODE=1 python3 -B - head` e `PYTHONDONTWRITEBYTECODE=1 python3 -B - candidate`. No modo `head`, o carregador leu os quatro módulos diretamente com `git show HEAD:app/<arquivo>`. Resultado da suite oficial **[nao verificado]**. [nao verificado]

## Corpos dos commits [nao verificado]

O HEAD permanece `8baf75e64`. A criação dos commits cabe à sessão pela proibição expressa de `git commit`. O primeiro recorte contém os auxiliares e seis REDs em `app/ponto/tests/test_intervalo_pre_assinalado.py:54`. O segundo contém as curas e a adaptação dos controles existentes.

**RED**

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/tests/test_intervalo_pre_assinalado.py, testemunha=dia e vinculo julgados e pausa apurada pelo motor, RED=C1 C2a C2b C2c C3 C4, quem-mais-le=motor e calculador, juizes novos=0, padrao=Single Source of Truth
```

**Cura**

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_cadastro_intervalo_da_jornada e calcular_mes, testemunha=vinculo_do_dia e cadastro_intervalo_do_dia, RED=C1 C2a C2b C2c C3 C4, quem-mais-le=calculador.regras.do_dia e calculador.alimentacao.segmentos_do_motor, juizes novos=0, padrao=Single Source of Truth
```

Certificação RED-CERTO, suite inteira e DIFF de produção **[nao verificado]**, pendentes da cadeia c59. [nao verificado]

## 18/12 01:59 · sessao a3cbf1ddf077 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: cura B1 residual entregue | 4 selos RED acrescentados | certificação [nao verificado].

### Cura e selos

| Caso | Cura | RED |
|---|---|---|
| Apelido | Texto integral e literal exibido unidos no leitor protegido. `app/core/templatetags/hasner_filters.py:234-250` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456` |
| Sistema | Marca pesquisável da raiz de sistema. `app/core/templatetags/hasner_filters.py:249` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:477` |
| Termos separados | Busca por todos os termos, insensível a acentos, alcançando raízes e filhas. `app/escala/views.py:92-95`, `:159-172` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:485` |
| Legado | O tratamento do dia inválido prossegue até o descritor do desenho. `app/core/templatetags/hasner_filters.py:224-250` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:501` |

**Ressalva sobre (a).** O apelido de exatamente 12 caracteres já era pesquisável na c9. A truncagem ocorre acima de 12 caracteres. O selo exercita o exemplo informado e reproduz em memória a condição real de truncagem. O RED pretendido está na pesquisa pelo literal com reticências. `app/escala/models.py:113`, `app/escala/views.py:103-105`, `app/core/templatetags/hasner_filters.py:71-72`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456-475`.

Sintaxe dos três arquivos alterados e aplicabilidade dos cinco diffs abaixo conferidas. Execução da suíte, REDs, morte dos mutantes e orçamento de consultas [nao verificado]. [nao verificado]

### Mutantes

**m20_apelido** — retira o literal truncado do texto pesquisável. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:474`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, canonico, pausas, desenho, sistema) if x)
```

**m20_sistema** — retira a marca de sistema. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:483`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel) if x)
```

**m20_termos** — restaura a exigência de substring contínua. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:497-499`.

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -157,11 +157,7 @@
             recorte = [p for p in recorte if p['escala'].pk in tipos_encontrados]
         else:
             textos = {t.pk: _texto_busca_tipo(t) for t in tipos}
-            termos = _dobrar_texto_busca(busca).split()
-            for pk, texto in textos.items():
-                texto_dobrado = _dobrar_texto_busca(texto)
-                if all(termo in texto_dobrado for termo in termos):
-                    tipos_encontrados.add(pk)
+            tipos_encontrados = {pk for pk, texto in textos.items() if busca in texto.upper()}
             # Conserva a busca universal por nome/CPF e pelo texto combinado.
             pessoas_encontradas = cfiltro.aplicar(recorte, {'q': busca}, leitor={
                 'nome': lambda p: p['colab'].nome + '\n' + textos[p['escala'].pk],
```

**m20_legado** — restaura o retorno antecipado. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:508-509`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -224,7 +224,7 @@
         canonico = tipo.nome_canonico() if para_busca else ''
     except Exception:
         texto = getattr(tipo, 'template_nome', '') or getattr(tipo, 'descricao', '') or ''
-        canonico = est = apelido_visivel = ''
+        return texto
     else:
         partes = [p.get('tipo') or '']
         apelido_visivel = ''
```

**m18** — atualização do mutante identificado pelo número no anexo. Retira as contribuições da c9. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:398-428`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, apelido_visivel, sistema) if x)
```

Reaplicação integral de m01–m19 e nome completo herdado de m18 [nao verificado]. Os diffs originais não constam do dado fornecido.

### Mensagem de commit para o Code [nao verificado]

Conforme a proibição de `git commit` do papel construtor: [nao verificado]

```text
O122-ETAPA-2 c10: preservar os termos pesquisáveis do Plano

OBRA: O122-ETAPA-2
LEI-AKITA: origem=app/escala/views.py::_pessoas_por_tipo, testemunha=app/core/templatetags/hasner_filters.py::rotulo_escala_texto, RED=app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456,477,485,501, quem-mais-le=lista, fragmento, JSON e preview do wizard
```

## 18/12 01:50 · sessao 6179e07d5495 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: preservar os termos pesquisáveis restantes | onde: app/core/templatetags/hasner_filters.py:212

## 1. B1 — Cura parcial

A c9 recuperou as duas composições canônicas, o descritor do desenho e os horários das duas pausas. Lista, fragmento e JSON compartilham esse leitor. `app/core/templatetags/hasner_filters.py:219-242` · `app/escala/views.py:152-157` · `:284`

**Ainda existem regressões contra a main.**

| Contraexemplo | Resultado na c9 |
|---|---|
| Apelido de 12 caracteres `ABCDEFGHIJKL` | A raiz exibe `ABCDEFGHIJK…`, mas pesquisar esse texto literal falha. O leitor textual conserva os 12 caracteres originais. |
| `sistema` | Continua visível na raiz de sistema, mas deixou de integrar o texto pesquisável. |
| `Equipe Semanal` | A main aceitava os dois termos separados. A c9 exige uma substring contínua, embora o nome canônico contenha `Equipe · Semanal`. |

Fontes: `app/escala/models.py:113` · `app/core/templatetags/hasner_filters.py:93-94` · `:227` · `app/templates/escala/_tipos_resultado.html:20` · `app/static/js/hasner-filter.js:37-39` · `app/escala/views.py:96-98` · `app/core/filtro.py:200-203`.

O último contraexemplo alcança também as filhas. A mudança da busca textual para comparação contínua e sensível a acentos já estava identificada na c8. Os dois primeiros contraexemplos independem dessa diferença de semântica. `x_7_laudo_c8.md:1` · `app/static/js/hasner-filter.js:4-5` · `:39`

**O legado também conserva uma perda específica de busca.** Uma raiz semanal com dia `7` e jornada contínua ainda exibe o descritor do desenho na pílula do cabeçalho. Entretanto, `rotulo_escala_texto()` retorna antecipadamente o nome cadastrado ao capturar o erro do dia, sem chegar ao desenho. A consulta `Jornada continua` pode perder essa raiz e suas pessoas nas três leituras. `app/escala/models.py:434` · `app/core/templatetags/hasner_filters.py:219-223` · `:239` · `app/templates/escala/_tipos_resultado.html:17`

### Legado e 500

- **Plano, fragmento e JSON:** o acesso inválido a `_WD[7]` permanece protegido. O quadro DP também utiliza um caminho que trata erros de interpretação do CSV. `app/core/templatetags/hasner_filters.py:79-82` · `:219-223` · `app/relatorios/pendencias.py:144-162`
- **Fora do Plano:** `buscar_escalas()` ainda chama `nome_canonico_dropdown()` diretamente. Um template semanal legado com dia `7` pode provocar `IndexError` nessa rota. `app/escala/views.py:387` · `app/escala/models.py:544` · `:434` · `app/escala/urls.py:32`
- A chamada desprotegida em `TipoEscala.__str__()` também permanece. `app/escala/models.py:937-940`

A sonda fornecida registra 408 tipos, 573 colaboradores no universo e zero ocorrências cadastrais investigadas. Incidência dos demais contraexemplos na frota [nao verificado]. `x_4_sonda_c8.md:3-11`

## 2. B2 — Curado quanto à L1

O contador fecha para qualquer combinação de praça, posto, `q` e `so_em_uso`, considerando o universo de pessoas distintas.

- Praça, posto e `q` recortam a população antes do agrupamento. `app/escala/views.py:135-161`
- `uso` é o tamanho desses grupos e `fu.n` é sua soma. `app/escala/views.py:199-201` · `:232`
- Todo tipo com uso positivo ausente da árvore entra no aviso, inclusive com `so_em_uso` ligado. `app/escala/views.py:236-241`
- O contador do aviso é o comprimento da própria lista de pessoas que ele renderiza. `app/templates/escala/_tipos_resultado.html:72-76`

Assim, a soma dos contadores da árvore e do aviso corresponde a `fu.n`. `fu.total` conserva o universo anterior aos filtros. `app/escala/views.py:163` · `:232`

**Ressalva de apresentação:** quando `q` encontra uma pessoa de tipo inalcançável, ela aparece tanto no aviso quanto no painel automático. As duas apresentações usam a mesma pessoa e preservam os respectivos contadores. Fica em fila a duplicação visual. `app/escala/views.py:157` · `:204-208` · `:238` · `app/templates/escala/_tipos_resultado.html:75` · `:100`

## 3. Censo de `rotulo_escala_texto`

| Leitor localizado | Efeito do novo default |
|---|---|
| `app/escala/views.py:17` · `:98` | Importa e utiliza o texto expandido na busca das três leituras. |
| `app/templates/escala/_wizard_preview.html:12` | Passa explicitamente `para_busca=False`. Conserva a descrição compacta. |
| `app/escala/views_wizard.py:229` · `:266` | Menciona a função no docstring e renderiza o preview acima. |
| `app/escala/tests/test_leitores_segundo_intervalo.py:229` · `:236` | Recebe o texto expandido, mas verifica somente que o retorno é verdadeiro. |

**Nenhuma passagem do texto expandido para a tela foi identificada.** As fichas do Plano continuam utilizando `rotulo_escala`, e o preview mantém a opção compacta. `app/templates/escala/_tipos_resultado.html:11` · `:36` · `app/templates/escala/_wizard_preview.html:4` · `:12`

## 4. MENOS-E-MAIS

Atendido pelo aviso. Ele lê a árvore pronta, identifica os IDs ausentes e recupera suas pessoas do agrupamento existente. Existe uma repetição da condição de visibilidade de `so_em_uso`, necessária para distinguir os zeros suprimidos. A decisão de alcançabilidade continua concentrada na árvore, sem segunda travessia da hierarquia. `app/escala/views.py:168-184` · `:236-241` · `CLAUDE.md:175-180`

## 5. RED e mutantes

| RED | O que efetivamente prende |
|---|---|
| `test_o122_etapa2_filtro_em_tipos.py:398` | Cinco consultas nas três leituras. O m18 elimina os termos acrescentados pela c9, fazendo falhar o destaque ou o recorte de pessoas. |
| `test_o122_etapa2_filtro_em_tipos.py:251` | Aviso, pessoa, contador individual e soma global. O m19 elimina o aviso conservando o total, provocando falha na primeira asserção de presença do aviso. |

`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:411-428` · `:259-271` · `app/core/templatetags/hasner_filters.py:235-242` · `app/escala/views.py:237-241`

O recorte fornecido registra **49 testes verdes na candidata e 19 falhas sem a cura**, distribuídas em 15 do primeiro teste e quatro do segundo. Isso corresponde aos cenários esperados. `x_9_red.txt:1-21` [nao verificado]

Os mutantes devem morrer pelos motivos indicados na leitura do código. Execuções individuais de m18/m19 e mensagens completas das asserções [nao verificado].

Limitações dos selos:

- O RED de busca usa somente raízes. Ademais, `painel=` pode produzir o destaque por si próprio quando existe pessoa no grupo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:399-428` · `app/escala/views.py:209`
- O RED de hierarquia cobre ausência de filtro e posto com `so_em_uso`. Praça, `q` e o caso de zero pessoas inalcançáveis ficaram sem exercício nesse selo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:260`

## Bloqueios (1)

1. **B1 residual.** Preservação incompleta do texto anteriormente pesquisável, inclusive termos literalmente exibidos na raiz e o descritor do legado inválido. `app/core/templatetags/hasner_filters.py:93-94` · `:219-242` · `app/templates/escala/_tipos_resultado.html:17-20`

## Fila (9)

Os sete itens da c8 permanecem em fila.

1. Juiz duplicado da lixeira e controles sem elegibilidade de ação. `app/escala/views.py:195-198` · `:319-334` · `app/templates/escala/_tipos_resultado.html:37-50`
2. Comportamento sem JS do `+` e da exclusão. `app/templates/escala/_tipos_resultado.html:27` · `:50`
3. Legenda embarcada e emojis. `app/templates/escala/_tipos_resultado.html:42-50` · `:83-88`
4. Relógio legado no desvínculo. `app/escala/views.py:428`
5. Leitores divergentes do CSV, correção cadastral difícil pelo wizard e leitor externo vulnerável ao dia legado. `app/escala/models.py:410-415` · `:969` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views.py:387`
6. Derivação paralela dos nomes canônicos. A c9 passou a consumir ambas as versões, cuja divergência permanece. `app/escala/models.py:449-452` · `:515-518` · `app/core/templatetags/hasner_filters.py:220-221`
7. Opções de praça e posto sobrevivem à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:118-133`

Dois itens adicionais:

8. Trava cadastral contra hierarquia autorreferente, destinada ao cadastro conforme a redução de escopo. `app/escala/models.py:383-400` · `CLAUDE.md:168-177`
9. Pessoa de tipo inalcançável repetida visualmente no aviso e no painel, quando a busca abre ambos. `app/templates/escala/_tipos_resultado.html:75` · `:100`

---

Verificação em série, somente leitura. Identidade criptográfica do HEAD, execução independente dos testes e incidência real dos contraexemplos adicionais [nao verificado]. [nao verificado]

## 18/12 01:50 · sessao efc3a0a9361a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir os bloqueios e repetir o RED | onde: app/ponto/motor_calculo_v2.py:2773

## 1. Os quatro invariantes do aval

**(a) PASSA na alteração da c58.** Existe uma única seleção da geradora pelo carimbo. `para_dna=True` permite consultar sua proveniência histórica antes da verificação de vigência. Nenhum segundo predicado de vigência foi implementado. `app/escala/alimentacao.py:285-305`

**(b) BLOQUEIA.**

- **B1 — Data civil alimentando a pausa.** O cálculo mensal usa `entrada_local.date()` quando o mapa do juiz não contém a entrada. Esse resultado alimenta a nova apuração diária de intervalo, contrariando o aval de que sem dia julgado a resposta é desconhecida. `app/ponto/motor_calculo_v2.py:2773,2855,2920`
- **B2 — Default de indenização fora do juiz.** `do_dia` declara `intervalo_indenizavel=True` e utiliza essa entrada para calcular indenização quando falta a apuração do motor. A releitura dos períodos legados também calcula indenização sem consultar a flag. `app/ponto/calculador/regras.py:691,773-781` e `app/ponto/calculador/periodo.py:307-331,747-764`

**(c) PASSA parcialmente.**

- A pré-assinalação sem batida depende da flag. O déficit da pausa batida é indenizado independentemente dela, conforme o complemento da L-031. `app/ponto/motor_calculo_v2.py:2052-2057,2128-2158` e `app/docs/LEIS.md:79-82`
- A tolerância de HE conserva a fronteira de 10 minutos. O teste atualizado exige zero aos 10 e 11 minutos integrais aos 11. `app/ponto/calculador/regras.py:852` e `app/ponto/tests/test_o280_bateria_da_lei.py:5724-5741`
- O corte do turno curto está implementado sobre a soma das pontas efetivas, incluindo exatamente quatro horas. Existem testes de fronteira, soma dos pares e recorte das pontas. `app/ponto/motor_calculo_v2.py:2124-2129` e `app/ponto/tests/test_intervalo_pre_assinalado.py:85-134`

**(d) PENDENTE DE POUSO — F1.** O anexo `x_9_red.txt:1-2` informa o resultado de 207 testes da candidata e do RED. DIFF final na sombra e opus final [nao verificado]. [nao verificado]

## 2. Quem mais chama `vinculo_do_dia`

Tomadores diretos encontrados fora dos testes: [nao verificado]

| Arquivo | Linhas das chamadas |
|---|---|
| `app/escala/alimentacao.py` | 376 |
| `app/escala/servico_jornada.py` | 63, 66 |
| `app/escala/utils.py` | 1084, 1442, 2355 |
| `app/escala/services/cadastro_realidade.py` | 595, 861 |
| `app/escala/services/propositor.py` | 448 |
| `app/ponto/motor_calculo_v2.py` | 2080, 2093 |
| `app/ponto/calculador/alimentacao.py` | 201, 487 |
| `app/ponto/services/fechamento.py` | 147, 239, 274 |
| `app/ponto/services/espelho.py` | 281, 743, 1115 |
| `app/ponto/services/cadastro_futuro.py` | 88 |
| `app/ponto/services/vigia_cadastro_futuro.py` | 67 |
| `app/ponto/turnos.py` | 1926, 2139, 2448, 3390 |
| `app/ponto/supra_juiz.py` | 185 |
| `app/ponto/juiz_batida.py` | 304 |
| `app/ponto/precedencia.py` | 349 |
| `app/ponto/portas/celula.py` | 1448 |
| `app/colaboradores/services/ficha.py` | 129 |
| `app/colaboradores/services/feriado_do_posto.py` | 106 |
| `app/colaboradores/services/calendario.py` | 509 |
| `app/chamados/juizes.py` | 2265 |
| `app/core/feriados.py` | 161 |
| `app/relatorios/pdf_espelho.py` | 249 |

Chamadas em comandos:

| Arquivo | Linhas |
|---|---|
| `app/ponto/management/commands/censo_fase_12x36.py` | 161 |
| `app/ponto/management/commands/censo_col900.py` | 111 |
| `app/ponto/management/commands/diff_col900.py` | 69 |
| `app/ponto/management/commands/diff_calculador.py` | 386 |
| `app/ponto/management/commands/dna_x_batida_real.py` | 77 |
| `app/ponto/management/commands/aplicar_col900.py` | 177, 231 |
| `app/ponto/management/commands/tripwire_celulas.py` | 107 |
| `app/ponto/management/commands/reconciliar_grade.py` | 196 |
| `app/chamados/management/commands/auditar_invariantes_chamados.py` | 393 |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py` | 115 |

**Somente a chamada do motor passa `para_dna=True`.** Os demais conservam a recusa da geradora com `data_fim` anterior ao dia ou `data_inicio` posterior. Os carregadores singular e plural também conservam essa semântica. `app/ponto/motor_calculo_v2.py:2086` e `app/escala/alimentacao.py:240,298-305,338-376`

O selo E1 permanece e a c58 acrescenta o controle que exige `None` para a geradora vencida na consulta normal. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:324-333` e `app/ponto/tests/test_intervalo_pre_assinalado.py:322-325`

## 3. Geradora ausente e tipo presente no DNA

| Informação | Fonte efetivamente lida |
|---|---|
| Identificador do tipo | DNA da célula. `app/ponto/juiz_batida.py:180` |
| Janelas | Marcos congelados do DNA. `app/ponto/juiz_batida.py:186-188` |
| Modo duração | `dna['intervalo_livre']`. `app/ponto/juiz_batida.py:189` |
| Flag de indenização | Cadastro atual do tipo identificado. `app/ponto/juiz_batida.py:184,222` |
| Minutos por duração | `intervalo_duracao_min` do cadastro atual. `app/ponto/juiz_batida.py:145-147,225-227` |

**F2 — Soberania parcial.** A célula governa a geometria. A flag e os minutos por duração permanecem sujeitos ao cadastro consultado na reapuração. O produtor do DNA congela identificador, modalidade e marcos, porém não inclui esses dois valores. `app/ponto/management/commands/gerar_celulas.py:104-113`

A consulta usa a autoridade central de intervalo. A possibilidade de modificar retroativamente o valor da pausa por duração existe porque o cadastro permite alterar `intervalo_duracao_min`. A L-020 protege expressamente dia e marcos. O congelamento histórico dos demais valores precisa de esclarecimento. `app/escala/services/cadastro_tipo.py:240-248,309` e `app/docs/LEIS.md:71`

Há ainda uma reserva pelo tipo do chamador quando a consulta de vínculo devolve `None`. Esse caminho merece atenção particular em células legadas sem identificador do tipo. `app/ponto/motor_calculo_v2.py:2091-2095` e `app/ponto/calculador/alimentacao.py:544-562`

## 4. B3 — O raise restante pode interromper a frota

Dispara quando coexistem estas condições:

- Existe uma célula com `escala_geradora_id` preenchido.
- A candidata carimbada está indisponível para a consulta de proveniência.
- O DNA também não contém identificador verdadeiro de tipo.

`app/ponto/motor_calculo_v2.py:2076-2090`

Existe um segundo `ValueError` quando o tipo nomeado pelo DNA precisa ser consultado e não existe no cadastro. `app/ponto/juiz_batida.py:180-185`

A exclusão normal da geradora usa `SET_NULL`, portanto o primeiro erro exige uma referência ainda presente cuja candidata esteja indisponível. Existência desse cenário em produção [nao verificado]. `app/escala/models.py:1831-1835`

**Sim, a exceção pode interromper o fechamento do mês da frota**, inclusive com `propagar_falha=False`.

A apuração por fatia e a passada órfã são executadas antes do `try` por colaborador. O tratamento que deveria registrar a falha e continuar o laço começa depois delas. `app/ponto/services/fechamento.py:965,1039-1041,1073,1530-1540`

O fechamento da frota chama o mensal sem capturar essa exceção entre empresas. `app/ponto/services/fechamento.py:569-584`

## 5. RED e porta real

**Os dois testes próprios mordem pelo motivo correto, por inspeção estática.** [nao verificado]

- `test_cadastro_da_pausa_obedece_ao_vinculo_julgado` exercita três subcasos fora da vigência. Reverter a c58 faz a juíza devolver `None` e o motor levantar o `ValueError` da c57 antes da asserção. Também cobra a chamada à juíza. `app/ponto/tests/test_intervalo_pre_assinalado.py:312-336`
- `test_desligado_com_celula_le_pausa_congelada_no_dia_orfao` exercita dois subcasos, com a geradora vencida presente e ausente. Ambos chegam ao mesmo erro ao retirar a cura. `app/ponto/tests/test_intervalo_pre_assinalado.py:338-366`

**Os quatro D1 passam pela porta real.** As quatro subclasses herdam o mesmo teste, variando o kernel e a janela. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753-801`

O percurso é `_confere_barrado` → `_caso` → `_medir` → `_apurar` → `recalcular_fechamento_mes`, com leitura de `DiaPago` e `FechamentoMensal`. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:669-678,660-663,614-647,597-605`

O anexo `x_9_red.txt:1-11` confirma 207 verdes na candidata e nove erros no RED, correspondentes aos quatro D1 e aos cinco subcasos próprios. O traceback individual dos nove erros [nao verificado].

## 6. Escritores e leitores dos campos

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `escala_geradora_id` | Geração, regeneração, edição e reversão. `app/ponto/portas/celula.py:320,344,350,737,741,1353,1455` | Juíza, motor e julgamento da ata. `app/escala/alimentacao.py:286`, `app/ponto/motor_calculo_v2.py:2076`, `app/ponto/juiz_batida.py:266,297` |
| `dna['tipo_escala_id']` | `montar_dna`. `app/ponto/management/commands/gerar_celulas.py:83,107` | Guarda do motor e leitor do cadastro diário. `app/ponto/motor_calculo_v2.py:2089`, `app/ponto/juiz_batida.py:180-185` |
| `data_inicio`, `data_fim`, `ativa` | Abertura e reabertura, fechamento, absorção, encerramento, retroatividade e reversão. `app/colaboradores/services/vinculo.py:278-294,639,728,797,841-843,977-988,1038,1119,1144,1153-1154` | Predicados de vigência em memória e SQL e seleção da geradora. `app/escala/alimentacao.py:197-237,300-305` |

Os leitores indiretos da seleção da geradora estão enumerados no item 2. A c58 lê os três campos e altera o caminho de consulta, sem acrescentar escrita neles. `app/escala/alimentacao.py:285-305` e `app/ponto/motor_calculo_v2.py:2076-2095`

## 7. Achado adicional no diff inteiro

**B4 — A apuração de intervalo do R3 se perde no calculador.**

O motor grava os campos da pausa inclusive no período aberto creditado. `app/ponto/motor_calculo_v2.py:2983-2988`

`segmentos_do_motor` descarta o período aberto antes de recolher `intra_devida`, `intra_suprimida` e a indenização. `app/ponto/calculador/alimentacao.py:95-104,127-135`

Existe um caso próprio que espera precisamente dez minutos indenizados no período aberto. O transporte desse valor até o calculador fica sem cobertura nesse teste. `app/ponto/tests/test_intervalo_pre_assinalado.py:174-190`

**F3 — Indenização da jornada órfã.** Mesmo quando a nova leitura do DNA permite calcular indenização, a passada órfã transporta somente minutos trabalhados. A eventual indenização fica fora do mapa entregue ao `DiaPago` e da soma mensal. Cabe conferir o alcance da L-031 sobre essa jornada. `app/ponto/services/fechamento.py:1050-1055,1244` e `app/ponto/services/dia_pago.py:300-303`

Impacto em colaboradores ou dinheiro de produção [nao verificado].

---

Conferência entregue em leitura. Houve janelas acima do limite solicitado e sobreposição de leitura. Nenhum arquivo foi gravado.

## 18/12 01:41 · sessao 2b070b47800b · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: executar os 32 mutantes | onde: app/folha/tests/test_volta_do_fechamento.py:275

## BLOQUEIO — 0

**O bloqueio da s10 está curado por leitura estática.** O teste novo confirma o ramo sem empresa, parte de 09/2025 e percorre independentemente as duas setas renderizadas. Confere a competência resultante, a ausência de empresa selecionada e a volta ao Retrato inteiro com os filtros originais. `app/folha/tests/test_volta_do_fechamento.py:275-288`

| Mutante isolado | Primeira asserção que deve cair |
|---|---|
| `s11_m_seta_ant`, retirada de `herdar=True` da linha 39 | Subcaso `← 8/2025`, `self.assertEqual(len(hrefs), 1, ...)`. `app/folha/tests/test_volta_do_fechamento.py:89` |
| `s11_m_seta_prox`, retirada de `herdar=True` da linha 40 | Subcaso `10/2025 →`, mesma asserção. `app/folha/tests/test_volta_do_fechamento.py:89` |

Em ambos, `origem=''` sem herança produz envelope vazio. A competência continua correta, mas o cabeçalho passa a apresentar “Painel de Gestão”. A procura por “Voltar” retorna zero links e a asserção da linha 89 cai com `0 != 1`. `app/core/templatetags/nav_extras.py:63-72`, `:98-102`, `app/templates/ponto/fechamento.html:6-11`, `:39-40`

O x_9 registra 57 testes verdes na candidata e quatro falhas no RED sem a cura da volta, duas em cada teste de troca de competência. A execução individual dos mutantes e a asserção efetivamente atingida em cada execução ficam [nao verificado]. [nao verificado]

## 1. Cobertura das combinações

| Combinação | Prova |
|---|---|
| Empresa selecionada, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:263-273` |
| Todas as empresas, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:275-288` |
| Filtros adicionais `q` e `f` na origem | Ambos os testes, com igualdade da query completa em `app/folha/tests/test_volta_do_fechamento.py:107-108` |

Os quatro sítios de herança estão exercitados. A troca encadeada, a virada de ano e parâmetros adicionais soltos na URL do Fechamento ficam sem prova específica nesses testes. A composição da seta conserva o envelope e os parâmetros explícitos da nova competência. `app/templates/ponto/fechamento.html:35-46`, `app/folha/tests/test_volta_do_fechamento.py:266-288`

## 2. Relógio, fixture, ordem e main

- **Relógio.** Na candidata, as competências são explícitas e válidas. Os saneadores só usam os valores correntes como padrão. `app/folha/views_retrato.py:183-184`, `app/ponto/views.py:1129-1130`, `app/core/sanitiza.py:30-35`
- **Fixture e ordem.** Empresa e gestor são criados em `setUpTestData`. Cada `setUp` cria novamente o dicionário da competência. O teste monta uma cópia com `empresa='todas'`, escolha explícita que prevalece sobre a preferência anteriormente gravada. Os dois subcasos partem da mesma resposta inicial. `app/folha/tests/test_volta_do_fechamento.py:72-79`, `:276-284`, `app/folha/views_retrato.py:155-160`
- **Main.** Transplantado para a main descrita no x_1, o teste pode cair antes, na igualdade da competência da linha 280, pois o atalho original era nu. Se a competência corrente coincidir com 09/2025, a volta falhará na linha 89 pela ausência do envelope. Ambas são curas da obra. O RED isolado da herança é mais preciso. `app/templates/folha/_retrato_barra.html:93`, `app/folha/tests/test_volta_do_fechamento.py:89`, `:280`. Execução na main [nao verificado].

## 3. Delta s10 → s11

**Confirmado.** Os 18 hashes de conteúdo da cópia coincidem com os identificadores finais do x_1. As primeiras 273 linhas do teste reproduzem o blob `e3e32463e` da s10. A adição das 15 linhas produz `67cb8deba`, conforme o x_6. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A s11 acrescentou exclusivamente a prova de navegação. Nenhuma nova ocorrência das classes de regressão foi demonstrada pelo delta. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A identidade Git do commit solicitado fica [nao verificado]. [nao verificado]

## FILA — 6

Nenhum dos seis itens da s10 virou bloqueio com a s11.

1. Falta de `Referer` válido. `app/core/respostas.py:83-84`
2. Formulário Filtrar perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada e volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/folha/exportar.html:6`
4. Pendências da Inteligência. `app/templates/inteligencia/index.html:255`, `:315`
5. Reabertura do drawer, PDF legado e emojis. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8, período civil na escolha manual da empresa. `app/core/juizes.py:837`, `app/templates/folha/index.html:38`

As duas lacunas de selo já apontadas na s10 também permanecem, referentes ao campo de texto adicional no formulário TXT e à contagem de atalhos no parcial do Retrato. `app/folha/tests/test_volta_do_fechamento.py:36`, `:122`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374-379`

**Parecer:** liberada a etapa de execução dos mutantes. O resultado integrado dos 32 permanece [nao verificado].

_4058 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
