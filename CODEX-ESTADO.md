# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 10:16** · publicado em **01/01/2027 10:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 10:16 · sessao 7911e14e8b09 · - · - · origem=Ronald (tmux)

- O formulário GET envia `empresa`, `status` e `praca` pelo campo oculto. `fpPick` só atualiza o PK e o nome, fechando a lista. Mudar empresa ou situação já aplica a praça pendente. `app/templates/colaboradores/postos.html:31-46`, `app/templates/core/_filtro_praca.html:3-35`.
- Acrescentar `name="q" data-volta-campo="q"` à busca. Colaboradores conserva a palavra pelo GET. A peça comum de retorno já restaura o valor da URL e dispara `input` nas duas cascas. `app/templates/colaboradores/lista.html:47`, `app/templates/core/_posicao_volta.html:134-142`, `app/templates/base.html:407`, `app/templates/base_app.html:155`.
- Postos continua buscando no navegador, por `data-row-text`, com debounce, minúsculas e acentos preservados. `app/static/js/hasner-table.js:19-21,233-246`, `app/templates/colaboradores/partials/_postos_tabela.html:14`.
- Limpar aponta para `colaboradores:lista_postos`, sem parâmetros e sem `q`, e exclui somente `order` da preferência `hx.table.v2:postos`. A página reinicia em zero por recarga, 50 registros por vez. `app/colaboradores/views.py:885-911`, `app/static/js/hasner-table.js:46-85,105-111,285-301`.
- O teste molde seleciona praça por mouse inclusive quando testa os demais controles por teclado. `app/colaboradores/tests/test_lista_no_modelo.py:19-22,48-50`.

## 01/01 09:26 · sessao c81dcf96f306 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:95

Construção entregue na cópia da BASE `0e7282e7a5dc07c5609c7ec36750e9a6ed967f2a`, pendente de certificação pela sessão.

## R-1 a R-5

- **R-1.** O resto é calculado uma única vez, após a tolerância. O descoberto, a causa de excedente e o furo passam pela mesma medida. `app/ponto/calculador/lavratura_dia.py:95-103`.
- **R-2.** O corte compara o módulo do resto em segundos, com precisão de nove casas decimais exclusivamente na comparação. Um segundo inteiro é preservado. `app/ponto/calculador/lavratura_dia.py:97-101`.
- **R-3.** B11 voltou à tabela original, incluindo o segundo cadastro e a conferência do crédito do dia seguinte. `app/ponto/tests/test_v3_lavratura_dia.py:126-145`.
- **R-4.** Seis casos com segundos foram acrescentados aos gabaritos. `app/ponto/tests/test_v3_lavratura_dia.py:74-81`.
- **R-5.** Os valores esperados dos gabaritos anteriores foram preservados no diff. Igualdade em execução [nao verificado].

## Contas e RED esperado

Valores em minutos, calculados pela aritmética da BASE em `app/ponto/calculador/lavratura_dia.py:89-94`.

| Caso | Trabalho | Tolerado | Resto na BASE | Esperado |
|---|---:|---:|---:|---:|
| Saída 16:59:57, HE recusada | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Saída 17:00:03, HE recusada | 480,05 | −0,05 | −1,136590821460004e-14 | 0 |
| Saída 16:59:57, sem decisão | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Saída 17:00:03, sem decisão | 480,05 | −0,05 | −1,136590821460004e-14 | 0 |
| Entrada 08:00:03 | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Volta 13:00:01 e saída 16:54 | 473,98333333333335 | 0 | 0,01666666666665151 | Mesmo valor |

Referência dos casos `app/ponto/tests/test_v3_lavratura_dia.py:74-81`.

- **Saída antecipada e entrada atrasada.** `480 − 479,95 − 0,05`. Na BASE, descoberto positivo e furo verdadeiro.
- **Saída posterior.** `480 − 480,05 + 0,05`. Na BASE, descoberto zero, furo falso e causa indevida de `1.13659e-14 min excedentes`.
- **Saída posterior sem decisão.** A janela ativa no cenário permite medir os três segundos fora da janela e reconhecê-los pela tolerância, com HE zero. `app/ponto/calculador/noturno.py:75-82`.
- **Limite.** `480 − (240 + 14039/60) − 6 = 0,01666666666665151`. A antecipação de seis minutos excede a tolerância por marcação. O resto equivale a um segundo, preservado pelo corte. `app/ponto/tests/test_v3_lavratura_dia.py:80-81`.
- **HE recusada de 40 minutos.** `480 − 520 = −40`. A causa de excedente permanece exigida. `app/ponto/tests/test_v3_lavratura_dia.py:82`.

A execução desses casos na BASE e na cura permanece [nao verificado].

## B11

A conta é `235 + 235 = 470`. Com tolerado de 10, a identidade fecha em 480.

Conferências anteriores preservadas e restauradas em `app/ponto/tests/test_v3_lavratura_dia.py:126-145`:

- Previsto 480, realizado e trabalho 470.
- Abono, falta, atraso, antecipada, descoberto, extra e crédito zero.
- Tolerado 10, furo falso e identidade 480.
- Segundo cadastro exercitado e crédito zero no dia seguinte.

## Quatro mutantes para a sessão

| Defeito | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| Furo indevido | `descoberto != 0` → `residuo is None or residuo > tolerado` | `segundos -3`, teste de complementos | [nao verificado]
| Excedente indevido | `and resto < 0:` → `and residuo < tolerado:` e `{-resto:g}` → `{tolerado-residuo:g}` | `segundos +3`, teste de complementos | [nao verificado]
| Corte de um minuto | `round(abs(resto)*60, 9) < 1` → `round(abs(resto)*60, 9) < 60` | `segundos limite`, teste de complementos | [nao verificado]
| Crédito no dia seguinte | `credito = soltos.get(dia, 0)` → `credito = soltos.get(dia, 0) or sum(abs(v) for d, anterior in pontualidade.items() if d < dia and anterior.tolerada for _, v in anterior.variacoes)` | `B11`, crédito esperado zero, mutante entrega 10 |

Sítios dos mutantes `app/ponto/calculador/lavratura_dia.py:63,97,100-102`. Conferências em `app/ponto/tests/test_v3_lavratura_dia.py:105-109,145`. Captura efetiva dos quatro mutantes [nao verificado].

## Teto conferido

| Diff | Adições | Teto |
|---|---:|---:|
| `lavratura_dia.py` | 7 | 8 |
| `test_v3_lavratura_dia.py` | 15 | 15 |

`git diff --numstat HEAD` confirmou os números. Sintaxe AST válida, `git diff --check` limpo e maior linha adicionada com 156 colunas.

LEI-AKITA: origem=app/ponto/calculador/lavratura_dia.py:95, testemunha=dia e pontas julgadas, RED=test_v3_lavratura_dia, quem-mais-le=app/ponto/management/commands/diff_calculador.py:99, juizes novos=0, padrao=Single Source of Truth.

**Pendente de prova:** RED executado, mutantes, lint, suíte, igualdade financeira e leitura final do opus [nao verificado]. [nao verificado]

## 01/01 09:23 · sessao b8b73717ed42 · DESCARTADAS-SEM-LEITOR · leitura · origem=Code

RESUMO: Pauta DP é a saída adequada, mas o agrupamento precisa de ajuste | proximo: conferir o teto antes de construir | onde: app/pautas/services.py:216

**1. Censo das saídas existentes**

- **Pauta DP:** setor DP ativo recebe contador na barra superior e no Copiloto. Qualquer staff pode consultar a aba. Destinatário fecha, autor cancela. Chave por assunto depende do emissor. `app/pautas/services.py:263-339,345-423`
- **Sino:** cobra o colaborador pela Central de Atendimento, com contador e registro de cobrança. Inadequado. `app/chamados/services/cobranca.py:140-198`
- **Painel Gestão:** direito `ver_dashboard_gestao`, listas e contagens derivadas dos fatos existentes. A regularização resolve o fato na origem. `app/core/views.py:184-230`
- **Painel Inteligência:** mesmo direito, contador global, qualquer gestor autorizado marca como lido. Chave por tipo, pessoa e dia, sem trava de concorrência. `app/inteligencia/views.py:148-149,434-455`, `app/inteligencia/management/commands/gerar_alertas.py:22-40`
- **E-mail:** destinatários DP, contador, fechamento, deduplicação e entrega [nao verificado].
- **Push:** setores DP ativos e grupos legados. Exige ficha de colaborador e assinatura ativa. Registro de nenhuma conta de gestão alcançada. `app/chamados/push_utils.py:20-26,64-86`, `app/docs/BACKLOG.md:3140-3141`
- **Chamado:** Central de Atendimento, contador, fechamento pelo gestor e chave por pessoa e ocorrência. Pode gerar cobrança ao colaborador. `app/chamados/models.py:506,930-1038`, `app/templates/base.html:162-174`
- **Cadastro x Realidade:** direito `ver_escala`, empresas visíveis, contagem por ocorrência. Resolvido pela correção na origem. `app/escala/views.py:935-957`, `app/templates/escala/cadastro_x_realidade.html:8-29`
- **Aviso Folha:** aparece na exportação, expira no navegador e informa retenções existentes. A Pauta de pré-fechamento tem chave por empresa, competência e dia. `app/folha/views.py:362-393`, `app/folha/management/commands/pre_fechamento.py:85-113`

**2. Escolha — Pauta DP**

- Remetente TI pelo usuário-sistema, destinatário DP, sem prazo. A porta existente grava texto, trilha e contador. `app/pautas/services.py:72-93,176-212,400-423`
- Serve para informar sem criar cobrança ou retenção de folha. A entrega efetivamente lida em produção permanece [nao verificado].
- Falta complementar com segurança uma pauta sem prazo. O complemento atual exige `prazo.isoformat()`. `app/pautas/services.py:216-230`

**3. Sítio e portas**

- Decisão única em `app/api/hora_do_aparelho.py:124-153`. Acima de 48 horas retorna hora da chegada, hora do aparelho e `antigo_demais`. Exatamente 48 horas é aceito.
- API do aplicativo e fila do site chegam pelas duas cascas. `app/api/views.py:532-534`, `app/api/views_core.py:511-513`, `app/static/pwa.js:150-176`
- Site clássico online usa hora do servidor. A antiga porta offline devolve 410. `app/ponto/services/triagem_batida.py:636-646`, `app/ponto/views.py:432-442`
- Duplicata de mesmo tipo pode sair antes da gravação, pela janela de cinco minutos. A porta única também reutiliza batida existente ou recusa colisão de tipo oposto. `app/api/views.py:554-570`, `app/ponto/registro_batida.py:188-229`
- Nos dois pontos há pessoa, hora do aparelho, hora da chegada e tipo original. Quando existe outra marcação, há também sua hora gravada.
- Chamar o aviso antes do retorno da duplicata e depois de `registrar_batida`, nas duas cascas, mediante `on_commit(robust=True)`. `app/api/views.py:678-710`, `app/api/views_core.py:662-694`, `app/chamados/services/acoes_chamado.py:138-144`

**4. Agrupamento proposto**

- Âncora colaborador, marcador de assunto e dia da chegada. Chave individual pela pessoa, hora completa do aparelho normalizada e tipo original.
- Reenvio consulta todo o histórico, inclusive pautas fechadas. Precedente em `app/chamados/services/fabrica_da_celula.py:251-284`.
- Entrada e saída em processos diferentes usam a trava existente do colaborador antes de procurar ou escrever. Acrescentam uma linha cada, na mesma pauta viva. `app/chamados/services/fabrica_da_celula.py:399-445`
- Se já lida, restabelecer o contador de não lidas. Se fechada, criar outra somente com o fato novo. Atualização condicionada a continuar viva, dentro do service.
- Limite de 500 caracteres. Se exceder, abrir continuação preservando todas as linhas. `app/pautas/models.py:89`, `app/pautas/services.py:208`

**5. Texto proposto**

- `colNNN — Batida recebida após 48 horas. Gravada: DD/MM HH:MM:SS. Aparelho: DD/MM HH:MM:SS.`
- Quando reutilizada: `colNNN — Nova batida não gravada. Já havia: DD/MM HH:MM:SS. Aparelho: DD/MM HH:MM:SS.`
- A âncora abre a ficha e seu calendário. Correção pelo Atendimento → Regularizar batidas → Corrigir batida existente. `app/templates/core/_copiloto.html:564-578`, `app/templates/chamados/regularizacao_editar.html:45-63`
- A regularização exige direito de supervisão ou gestão geral. A permissão efetiva do DP em produção está [nao verificado]. `app/chamados/views_regularizacao.py:19-23`

**6. Leis e selos**

- L-099 entrega problemas de batida ao admin. L-030 protege a batida. L-113 retira Pauta como condição prévia. `app/docs/LEIS.md:124,78,160`
- P13, P2b e L1 preservam escritor único, pauta viva e contador. `app/pautas/tests/test_contract_um_escritor.py:37-84`, `app/pautas/tests/test_selo_p2b_vivas.py:55-157`
- Alterar apenas uma casca derruba paridade. Acrescentar callback dentro da porta de gravação derruba sua contagem exata. `app/api/tests/test_contract_paridade_kernels.py:26-38`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301-346`
- Catálogo de chamados e mapa de rótulos semanais ficam fora deste emissor. `app/chamados/tests/test_f4_catalogo.py:33-49`, `app/pautas/tests/test_contract_rotulo_declarado.py:27-77`. Selo de contagem geral de emissores Pauta [nao verificado].

**7. Conta estimada, sem construção**

- Produto: `api/views.py` 3, `api/views_core.py` 3, `api/hora_do_aparelho.py` 7, `pautas/services.py` 23. **36/30** [nao verificado].
- Testes: `api/tests/test_o204_hora_do_aparelho.py` 32, `pautas/tests/test_atomicidade_contador.py` 18. **50/50** [nao verificado].
- RED propostos: três dias de atraso, limite de 48h, reenvio, concorrência com duplicata, pauta fechada, falha do aviso preservando a batida. Execução [nao verificado].
- Mão dupla pelos arquivos. Concorrência exige verificador, mutantes, censo e opus final. `CLAUDE.md:163-178`

**8. Contraexemplos**

- Pessoa errada: usar o colaborador autenticado e sua âncora. `app/api/views.py:413-445`
- Hora errada: conservar os dois instantes retornados e distinguir batida criada de reutilizada. `app/api/hora_do_aparelho.py:124-153`
- Aviso demais: filtrar exclusivamente `antigo_demais`, deduplicar pelo histórico e serializar por pessoa. `app/chamados/services/fabrica_da_celula.py:399-445`

**Conclusão:** Pauta DP é a escolha. O teto de produto ainda não está demonstrado. As 12 batidas anteriores permanecem na lista fornecida, conforme o aval do item 6, sem reemissão. Anexos locais [nao verificado].

## 01/01 09:22 · sessao d2e3556ae548 · O280 · leitura · origem=Code

RESUMO: falta uma resposta mensal completa e independente do v2 | proximo: concluir 8, 9 e 10 e aprovar os contratos | onde: app/docs/CORTES.md:4994-5010

**O280 — CONTRATO DAS FATIAS 11 E 12**

Referências abreviadas: C = `app/ponto/calculador/`, S = `app/ponto/services/`, B = `app/ponto/tests/test_o280_bateria_da_lei.py`, M = `app/ponto/models.py`, L = `app/docs/LEIS.md`, CT = `app/docs/CORTES.md`.
Os anexos foram considerados conforme fornecidos. Aprovação dos patches guardados, execução dos testes e situação atual da produção [nao verificado]. [nao verificado]

## A. FATIA 11 — FECHAMENTO DO MÊS

**A1. Inventário dos campos.** FM = FechamentoMensal, DP = DiaPago. Campo comum aparece uma vez, identificado pelos dois modelos. F indica a fatia que fornece a resposta.

| Campo | Modelo | Origem e obrigação da 11 |
|---|---|---|
| id | FM/DP | NAO SAI DE NENHUMA. Identidade da persistência. S/fechamento.py:2266 |
| colaborador | FM/DP | Entrada do cálculo e universo da competência. S/fechamento.py:511 |
| mes | FM/DP | Entrada, janela da empresa. M:322,413 |
| ano | FM/DP | Entrada, janela da empresa. M:323,414 |
| horas_trabalhadas | FM/DP | F3/F7 trabalho, F8 destinação das folgas. F11 acrescenta órfãos pela jornada. S/fechamento.py:1022-1098,1262-1272 |
| horas_noturnas | FM/DP | F7 minutos legais, com a régua de cada dia e parcelas da F8. C/noturno.py:145-146 |
| horas_extras | FM | F8 e F9, soma de HE50 e HE100. S/fechamento.py:1235-1254 |
| horas_extras_50 | FM/DP | F8 cotas diárias e F9 excedente semanal devido. CT:4995-5001 |
| horas_extras_50_noturna | FM/DP | F7/F8 e recorte noturno da HE semanal da F9. CT:4995-4996 |
| horas_extras_100 | FM/DP | F8 cotas de 100%, incluindo dobra. CT:4993-4994, S/fechamento.py:1253 |
| horas_extras_100_feriado | FM/DP | F8 dobra, subconjunto da HE100. S/dia_pago.py:236-261 |
| horas_extras_100_noturna | FM/DP | F7/F8 parcela noturna da HE100. S/fechamento.py:1255-1257 |
| horas_folga_trabalhada | FM/DP | F8 classificação da folga com escala certa. C/regras.py:390-396 |
| horas_atraso | FM/DP | F5/F10 atraso líquido do crédito no próprio dia. C/pontualidade.py:139-152 |
| horas_saida_antecipada | FM/DP | F5/F10 antecipada líquida. C/pontualidade.py:139-152 |
| horas_falta | FM/DP | F10 falta decidida pelo previsto do dia. L:122, anexo x_6 |
| horas_intra_indenizada | FM/DP | F6 indenizado, transportado pela F10. C/intrajornada.py:81-89 |
| horas_reflexo_dsr | FM/DP | F9, ajuste da competência. CT:4987,4997 |
| saldo_banco_horas | FM/DP | **NAO SAI DE NENHUMA.** Banco retirado da F9. Falta resposta própria. CT:4998,5003 |
| minutos_abonados | FM/DP | F10 abono limitado ao previsto descoberto. S/dia_pago.py:386-421 |
| minutos_previstos | FM/DP | F4/F10 previsto exigível, respeitando supressões. L:75, S/dia_pago.py:405-418 |
| minutos_realizados | FM/DP | F10 realizado da grade, com limite por dia. S/dia_pago.py:386-421 |
| turnos_abertos | FM | F2 abertos e sobras. F11 aplica o juiz existente. S/fechamento.py:1291-1297 |
| dias_previstos | FM | F4/F10, quantidade de dias do mapa exigível. S/fechamento.py:1363 |
| dias_incertos | FM | F4 causas de cadastro. Falta provar a contagem equivalente de âncoras incertas. S/fechamento.py:1364-1365 |
| motivos_espelho | FM | NAO SAI DE NENHUMA. Compor pelo juiz existente. app/folha/export.py:1574 |
| causa_espelho | FM | NAO SAI DE NENHUMA. Aplicar classificar_causa aos fatos compostos. app/folha/causas.py:40 |
| previsto_em | FM | NAO SAI DE NENHUMA. Carimbo do previsto. S/fechamento.py:1366,1379 |
| derivado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. S/fechamento.py:1403 |
| semanas_dsr_ok | FM | F9, semanas com descanso devido. CT:4987 |
| semanas_dsr_perdido | FM | F9, uma perda por semana com falta injustificada. CT:4997 |
| inconsistencias | FM | NAO SAI DE NENHUMA. Falta composição das anomalias e tratamento do mês sem movimento. S/fechamento.py:1380-1388 |
| status | FM | NAO SAI DE NENHUMA. Fato administrativo. M:415 |
| aprovado_por | FM | NAO SAI DE NENHUMA. Ato de aprovação. M:476 |
| aprovado_em | FM | NAO SAI DE NENHUMA. Ato de aprovação. M:480 |
| observacao | FM | NAO SAI DE NENHUMA. Fato administrativo. M:481 |
| criado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. M:483 |
| atualizado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. M:484 |
| data | DP | F2 dia julgado da jornada, nulo no ajuste. M:324 |
| tipo | DP | F11 distingue dia e ajuste da competência. M:326 |
| versao | DP | NAO SAI DE NENHUMA. Identidade do calculador. M:327 |
| furo_apurado | DP | F10 furo encerrado, preservando os três estados. M:374, S/dia_pago.py:165-167 |
| versao_motor | DP | F4 fornece a régua. F11 deve produzir sua impressão sem instanciar v2. app/core/regua_cct.py:463 |
| versao_dna | DP | NAO SAI DE NENHUMA. Carimbo da célula utilizada. M:380 |
| evento_origem | DP | NAO SAI DE NENHUMA. Identidade da chamada. M:381 |
| detalhe | DP | F5/F8/F10 e F11. Crédito, falta, folga-feriado, folga sem escala, órfãos, causas e procedência. S/dia_pago.py:267-366 |
| lavrado_em | DP | NAO SAI DE NENHUMA. Carimbo da futura lavratura. M:385 |

**A2. Portas únicas e composição**

- Jornada, pares e batidas apuráveis entram por `carga_dia_e_pares` e `dia_e_pares_dos_juizes`. O destino vem de `Turno.data_turno`. C/dia_e_pares.py:17-107.
- Cadastro entra por `cadastro_dos_dias`, com vínculo, célula, marcos, feriado, carga semanal e convenção por vigência. C/cadastro.py:27-90.
- Decisão de HE entra pela carga de decisões vigentes da F2 e pela janela julgada da F3. Recusa, ausência de decisão e consulta indisponível são estados distintos. C/dia_e_pares.py:85-107, C/pausa_janela.py:46-149.
- Ausências e créditos entram por `carga_creditos_v3`, completada pela F10 com justificativas aprovadas, falta descontável e atribuição de parcial à jornada. C/pontualidade.py:20-42, anexo x_6.
- Usar o universo e a janela oficiais. Carregar semanas completas nas bordas, admitidos, desligados e dias sem batidas. S/fechamento.py:511-572, app/ponto/janelas.py:66, CT:4987.
- Hoje o fechamento consulta novamente batidas, ausências, justificativas, vínculo, faltas, créditos e grade. A 11 consome os fatos já carregados, inclusive para os motivos de retenção. S/fechamento.py:869-919,1181-1184,1280-1368.
- Substituir a composição financeira de `apurar_por_fatia`. Órfão entre vínculos conserva trabalho cru, sem adicional presumido. Ausência completa de vínculo fica com causa de cadastro. Eliminar a segunda passagem do v2 e a atribuição pela data civil. S/fechamento.py:167-250,1022-1098.

**A3. Resposta e escrita**

Uma porta em `C/fechamento.py` (proposta) devolve mensal completo, dias, ajuste, pendências e procedência, tudo em memória. Quem chama é a bateria e `diff_calculador`. O modo atual `somente_leitura=True` combinado com `lavrar_dias_pagos=True` grava dias, portanto é inadequado. S/fechamento.py:755,1461, CT:3933.
A resposta precisa representar valores desconhecidos explicitamente. Os modelos numéricos têm default zero e a lavratura atual pode absorver valor ausente como zero. M:331-344,417-433, S/dia_pago.py:350.

**A4. Casos pela regra, a escrever antes do código**

Base dos exemplos: competência civil 02/2027, CLT 5x2 de 42h, sem feriados, 08–12/13–17:24, 20 dias de 504 min. Contas em minutos de folha. CT:4987,5001, L:138.

1. **Comum:** 20 dias completos, previsto e trabalho = 20 × 504 = 10.080, quatro semanas de descanso devido, extras e descontos zero. B:1364 cobre previsto, falta a composição mensal nova.
2. **Extra autorizada, recusada e indecisa:** três saídas às 19:24 na mesma semana. Trabalho = 10.440, HE50 confirmada = 120, recusada = 0, pendente = 120. Reflexo confirmado = 120/6 = 20. Sem duplicação semanal. B:2757,5405 cobre partes, falta mês completo. L:117, CT:4987.
3. **Falta, atestado e parcial:** um dia de falta decidida, um atestado integral aprovado, um dia 10–12/13–17:24 com abono 08–09. Trabalho = 8.952, falta = 504, abono = 564, atraso = 60. Soma = 10.080. Perde um descanso. B:2291,6881,6918 cobre partes. L:89,113,122, CT:4987.
4. **12x36 com feriado:** 14 plantões 07–12/13–19, um feriado previsto. CLT, previsto e trabalho = 9.240, dobra = 0. Convenção com dobra expressamente cadastrada, HE100 feriado = 660, reflexo dessa dobra = 0. B:1464,6322,6442 cobre variantes diárias. Média mensal pendente. CT:4999, L:869.
5. **Noturno prorrogado:** 20 jornadas CLT comum 22–02/03–06, previsto/trabalho = 8.400 relógio, noturno legal = 8.400 × 8/7 = 9.600. Controle sem trabalho na madrugada conserva somente a janela devida. B:1776,4521 cobre prorrogação. L:85-86, CT:4989.
6. **Semana atravessando o mês:** 29/03–04/04, extra autorizada de 120 min em 30/03, dias restantes normais. Março = 23 × 504 + 120 = 11.712 trabalhados. Abril = 22 × 504 = 11.088, reflexo de 20 no domingo 04/04. Extra diária permanece em março. B:1596 cobre reflexo antigo, falta a fronteira. CT:4987,5001.
7. **Admissão e desligamento:** admissão 08/02, saída 21/02, dez dias completos = 5.040 previstos e trabalhados. Zero movimento posterior. B:2491 cobre vigência, falta mês com os dois limites e rescisão. app/folha/export.py:58.
8. **Troca de escala:** 5x2 até 14/02, 12x36 a partir de 15/02. Previsto = 10 × 504 + 7 × 660 = 9.660. Um plantão 07–19 cumprido 08–12/13–17 gera 60 de atraso e 120 de antecipada, trabalho mensal = 9.480. B:2018 cobre troca, falta a composição nova.
9. **Isento de ponto:** art. 62, mês sem batidas, zero falta, furo e HE de ponto, nenhum evento de ponto no TXT. Prontidão não aplicável. Caso específico na bateria [nao verificado]. S/fechamento.py:496, app/folha/export.py:494-496.
10. **Dia em dúvida:** 19 dias completos e um com 08–12 sem retorno. Previsto = 10.080, trabalho conhecido = 9.816, saldo de 264 em dúvida. Nenhum desconto automático. B:2300,6900 cobre abertos, falta o mês com saída no almoço. CT:4990, L:122.
11. **Órfão na virada:** acrescentar um par fechado de 120 min durante buraco entre vínculos, na jornada jul­gada. Trabalho mensal aumenta 120, adicional presumido zero. B:2491 cobre órfão, falta prova na fronteira da competência. S/fechamento.py:1022-1098.

**A5. Propriedades fixas**

Cada rubrica mensal resulta da soma dos dias e do ajuste. HE noturna e feriado são subconjuntos, sem duplicação. Arredondar na apresentação. Semana atribuída ao domingo conserva a origem de cada minuto. L:115,138, CT:4987, S/dia_pago.py:369-381.
Mesmos fatos e mesmo instante dão a mesma resposta, inclusive com batidas embaralhadas. Alterar realizado não altera previsto. B:1364,5674-5745. Provar essas propriedades também na composição da F11.

## B. FATIA 12 — IMPACTO E PAPEIS

**B1. Medida única**

- Completar a rota de `diff_calculador` para chamar a F11. Hoje imprime resultados parciais, exclui pessoas sem mensal, rubricas indeterminadas e competências guardadas. app/ponto/management/commands/diff_calculador.py:69-99,121-154,583-674.
- Medir todas as competências abertas atingidas, incluindo 11 e 12/2026 e 01/2027. Situação atual de cada empresa [nao verificado]. CT:424.
- Publicar por competência, empresa, colNN e rubrica o gravado, candidato e diferença em minutos/horas. Contar pessoas distintas, aumentos, reduções, total líquido, ausentes e indeterminados. Incluir os ajustes e datas de falta. L:124,138.
- Classificar cada diferença pela regra e pelo dono existente, `dono_da_divergencia`. ESTRUTURA vira correção de código. CADASTRO e BATIDA vão à lista do DP. app/ponto/management/commands/e6_oraculo.py:54-116,195-213, L:124.
- A medida semanal fornecida, 54 pessoas, 117 semanas e 10.756 min, tem parcelas que somam 10.757. Dedução da HE diária efetivamente comprovada [nao verificado]. app/docs/RELATO.md:32343.
- O confronto v2 × v3 ocorre uma vez como impacto, nunca como aprovação do calculador. A validação é pela regra. L:138.

**B2. Os papéis e seus leitores**

Na F12, exercitar os leitores reais com a resposta candidata da F11 em testes. A autoridade paga só troca na F13. CT:3924-3933. [nao verificado]

- **Espelho:** lê DiaPago, rubricas e total pago, com tratamento de linha ausente. Passará a ler a mesma resposta diária nova. S/espelho.py:125-142,868-873.
- **TXT Domínio:** monta eventos do mensal, datas de falta e catálogo homologado. Passará a receber o mensal candidato e faltas da mesma composição. app/folha/export.py:449-538,865-959.
- **Holerite:** recebe PDF externo do Domínio. Conferir recibo de teste contra TXT e rubricas, inclusive DSR apurado pelo Domínio. Recibo real fornecido [nao verificado]. app/holerite/motor.py:24-47,85-123, app/folha/tests/test_export_dsr_reflexo.py:1-38.
- **Rescisão:** lê dias da versão motor até o limite da rescisão, faltas e ajuste, pela montagem própria. Passará a receber os dias candidatos para o mesmo recorte. app/folha/services/rescisao_txt.py:100-208.
- **Telas, calendário, cartão e PDF:** leem mensal, DiaPago e total pago. Devem apresentar a mesma fotografia candidata. app/relatorios/cartao_pela_celula.py:59-152, app/relatorios/pdf_espelho.py:540, S/dia_pago.py:917-1010.

**B3. Prova e reprovação**

Repetir os casos A4 pelos leitores. Acrescentar rubrica 8069, HE noturna sem duplicação, dobra com intervalo suprimido, folga-feriado, férias com batida, isento, desligado e HE indecisa que retenha somente sua pessoa. app/folha/export.py:461-538,1078-1086,1186-1230,1455-1475.
Provar layout, códigos homologados, falta datada, rescisão parcial e final, dia sem lavratura e dia duplicado. app/folha/export.py:319-327, app/folha/tests/test_rescisao_txt.py:230-346.
Reprova se algum leitor discordar da resposta provada pela regra, perder ou duplicar rubrica, transformar dúvida em zero, alterar pago ou competência guardada, ou falhar em teste e defeito plantado. CT:3932-3933,5010, L:115,138. [nao verificado]
A prova de conservação do pagamento atual continua nas competências 10, 11 e 12/2026 e 01/2027, com mesmo banco e instante. CT:3933.

**B4. Entre a 12 e a troca**

F13 precisa de bateria verde, propriedades, F2B resolvida, reapontamento I25, esmeril independente publicado e zero aberto da O287. Preparar reversão e preservar fotografias e hashes das entregues. Transferir o juiz e o escritor num ato autorizado por `!`. app/docs/BACKLOG.md:1785,1796, app/core/juizes.py:1225, CLAUDE.md:39-60.

## C. TAMANHOS PROPOSTOS

**F11 — corrigir 240/150 para 350/280, quatro voltas.** Estimativa, [nao verificado]. A composição atual por vigência, órfãos e campos mensais ocupa corpos distintos em S/fechamento.py:167-446,1022-1098,1234-1388.

- 11a, composição financeira: C/fechamento.py (novo) 140, C/dia_e_pares.py 25, C/cadastro.py 20, C/lavratura_dia.py 20. Produto 205. B +155, `test_o280_fechamento.py` (novo) 45. Teste 200. Duas voltas.
- 11b, contrato mensal, diário e procedência: C/fechamento.py +50, S/dia_pago.py 35, S/fechamento.py 25, app/core/regua_cct.py 20, diff_calculador.py 15. Produto 145. `test_o280_fechamento.py` +80. Duas voltas. Banco de horas exige solução própria. CT:5003.

**F12 — corrigir 100/100 para 150/200, duas voltas.** Estimativa, [nao verificado]. Os leitores exigem provas distintas em app/folha/export.py:449-959 e app/folha/services/rescisao_txt.py:100-208.

- 12a, instrumento: diff_calculador.py 75, `test_o280_impacto.py` (novo) 50. Uma volta.
- 12b, papéis: S/espelho.py 20, app/relatorios/cartao_pela_celula.py 15, app/folha/export.py 15, app/folha/services/rescisao_txt.py 25. Produto 75. `test_o280_papeis.py` (novo) 105, `test_rescisao_txt.py` +45. Uma volta. A rodada de impacto fica depois das duas.

## D. DEPENDÊNCIAS

- F8 fornece cotas, dobra, folga e causas de decisão. Precisa fechar a equivalência do dia abonado com trabalho parcial. CT:4989-4993, anexo x_1, item 4a.
- F9 fornece excedente semanal líquido da HE diária, descanso e reflexo. Depende da F8. Banco segue fora. CT:4994-5003.
- F10 fornece dias sem pares, falta, abono, crédito, realizado e furo. Precisa fechar precisão de segundos, B11 e compatibilidade com F8. Anexos x_1, x_5 e x_6, integração [nao verificado].
- Antes dessas aprovações cabem o inventário, os casos pela regra, o desenho da resposta e o censo dos leitores em papel. Construção das duas aguarda aval. CT:5005-5010.

## E. DUAS PERGUNTAS DE LEI

1. **Média mensal da 12x36.** Portaria 2.041 art. 8 manda medir pelo mês. CCT PR000251 cl. 38 exclui o excedente semanal. CLT art. 59-A trata da compensação. Falta determinar base, limite mensal e efeito do excesso. Opção A, controle mensal com aviso jurídico. Opção B, pagar excedente mensal decidido conforme fórmula ainda a fixar. Recomendo A até parecer. CT:4987,4999, L:994.
2. **DSR do horista antes de 16/12/2026.** Lei 605 arts. 6–8 e L-026 não resolvem divisor e arredondamento na semana parcial. A Portaria nova só vale após o corte. Opção A, dividir 240 min de sábado por seis = 40. Opção B, dividir pelo único dia útil no vínculo = 240. Recomendo preservar a dúvida e obter parecer antes de pagar. CT:4997, app/docs/FILA.md:34-36.

## F. TRÊS RISCOS MAIS GRAVES

1. **Contar dinheiro duas vezes:** HE diária mais semanal, dobra mais HE100 ou noturna como rubrica independente. S/dia_pago.py:236-261, CT:5001.
2. **Atribuir à jornada ou vigência errada:** troca de vínculo, órfão ou virada do mês usando data civil, com aplicação da convenção errada. S/fechamento.py:1022-1098.
3. **Transformar falta de resposta em zero:** sumir com trabalho, falta, abono ou HE pendente e publicar um mensal aparentemente completo. S/dia_pago.py:350, S/fechamento.py:1374-1379.

Nenhum arquivo foi alterado, nenhum teste foi executado e nenhum banco foi consultado. [nao verificado]

## 01/01 09:22 · sessao 274944ed55f3 · - · - · origem=Ronald (tmux)

- Decisão única em `app/api/hora_do_aparelho.py:124-153`. Atraso maior que 48 horas retorna `(agora, ts_aparelho, 'antigo_demais')`. Exatamente 48 horas é aceito.
- Dois kernels reais, `app/api/views.py:532-534` e `app/api/views_core.py:511-513`. APK e fila PWA usam a API, site V2 online também. Site clássico online usa a hora do servidor e não chama o juiz do aparelho. `app/static/pwa.js:115,150-176`, `app/templates/ponto/bater_ponto_v2.html:386-418`, `app/templates/ponto/bater_ponto.html:499-543`, `app/ponto/services/triagem_batida.py:636-646,719-731`. Endpoint antigo aposentado com 410 em `app/ponto/views.py:432-442`.
- Gancho após gravar ou achar duplicata, antes dos retornos antecipados de cada kernel, via callback `on_commit(..., robust=True)`. Padrão existente em `app/chamados/services/acoes_chamado.py:138-144`.
- Dedup antecipado por mesmo tipo ±5 minutos (`app/api/views.py:554-570`), dedup por mesmo tipo ±60 s ou instante exato (`app/ponto/registro_batida.py:188-203`) e eventual colisão oposta (`:220-229`). Preservar o tipo original, anterior à reclassificação (`app/api/views.py:594-624`). Duplicata fornece a hora da marcação existente e a hora do aparelho do pedido. Colisão não gravada não deve ser narrada como criação.
- Correção existente em Atendimento → Regularizar batidas → Corrigir batida existente (`app/templates/chamados/fio_colaborador.html:19`, `app/chamados/urls.py:63-69`, `app/templates/chamados/regularizacao_editar.html:45-63`). Exige permissão de supervisão ou gestão geral e confirmação do colaborador (`app/chamados/views_regularizacao.py:19-23,107-132`, `app/chamados/utils.py:54-75`, `app/chamados/services/regularizacao_ext.py:126-167`). Direito efetivo do DP [nao verificado].
- L-030 e L-099 em `app/docs/LEIS.md:78,124`. Paridade dos kernels `app/api/tests/test_contract_paridade_kernels.py:26-38`. Uma chamada ao juiz por kernel e contrato de argumentos `app/api/tests/test_o204_hora_do_aparelho.py:232-290`. Guardas de recusa `app/api/tests/test_l030_selo_porta.py:66-105,159-178`.
- Pauta deve manter escritor e contador únicos (`app/pautas/tests/test_contract_um_escritor.py:19-58,69-84`, `app/core/tests/test_censo_escritas.py:306-307`). Não encontrei contagem global dos chamadores de `escrever` [nao verificado].
- Mão dupla se exclusivamente API e Pautas, mão única se tocar `ponto/`. Concorrência exige rito de revisão, opus, mutantes e censo em qualquer caso (`CLAUDE.md:163-178`). Nenhum teste executado. [nao verificado]

## 01/01 09:21 · sessao 47c240f92ec1 · - · - · origem=Ronald (tmux)

- Pauta DP é visível a todo staff. Badge, leitura e fechamento pertencem ao setor destinatário. Dedup histórico e trava já têm precedentes. `app/pautas/views.py:16-38`, `app/pautas/services.py:263-294,345-416`, `app/chamados/services/fabrica_da_celula.py:254-285,399-445`.
- Sino cobra o colaborador, com prazo e trilha. `app/chamados/services/cobranca.py:140-198`.
- Painel Gestão apresenta fatos derivados, com contador. Inteligência possui alertas persistentes, globais para `ver_dashboard_gestao`, deduplicados por tipo, colaborador e dia, mas sem trava. `app/core/views.py:184-230`, `app/inteligencia/views.py:41-45,148-149,434-455`, `app/inteligencia/management/commands/gerar_alertas.py:22-40`.
- E-mail ao DP [nao verificado]. O endereço existente serve ao solicitante GLPI. `app/chamados/views.py:75-78`.
- Chamado depende do motor, catálogo e premissa, podendo gerar cobrança. `app/chamados/models.py:930-1038`.
- Cadastro x Realidade exige `ver_escala`, apresenta assinaturas calculadas e ações de correção. `app/escala/views.py:935-957`, `app/templates/escala/cadastro_x_realidade.html:8,19-29`.
- Aviso Folha nasce no próprio ato de exportação ou de retenção. `app/folha/views.py:362-393`, `app/folha/portas_retencao.py:372-426`.
- Selos específicos: escritor Pauta e contador `app/pautas/tests/test_contract_um_escritor.py:35-84`, mapa de rótulos `app/pautas/tests/test_contract_rotulo_declarado.py:27-33,69-77`, catálogo de emissores Chamado `app/chamados/tests/test_f4_catalogo.py:33-49`, assinatura push `app/chamados/tests/test_pushdp_assinatura.py:8-28`, contagem exata de callbacks `app/ponto/tests/test_selo_chokepoint_escrita.py:302-310`.

## 01/01 09:21 · sessao 9593f8367cd8 · - · - · origem=Ronald (tmux)

**Pauta DP é a candidata, condicionada ao complemento seguro do texto.**

- Staff de setor DP ativo recebe contador próprio. Qualquer staff pode consultar a aba DP, porém somente destinatário pode marcar lida ou feita. Autor pode cancelar. `app/pautas/services.py:42-48,245-339`, `app/pautas/views.py:16-36`.
- Aparece na barra superior, aba Pautas → DP e ficha do colaborador. Contador soma não lidas, com prazo vencido separado. `app/templates/base.html:278-288`, `app/templates/core/_copiloto.html:64-69`, `app/pautas/services.py:400-423`.
- Escrita cria uma pauta nova, sem chave única por âncora. Há precedente de deduplicação pelo histórico inteiro, inclusive feitas e canceladas. `app/pautas/services.py:176-212`, `app/chamados/services/fabrica_da_celula.py:251-284`.
- Agrupamento exige complementar pela porta existente, que hoje chama `prazo.isoformat()` e portanto precisa aceitar prazo ausente. Limite de 500 caracteres. `app/pautas/services.py:216-230`, `app/pautas/models.py:90`.
- Serializar pedidos pela trava existente do colaborador, consultar histórico por aparelho+tipo original, complementar pauta viva não lida mediante atualização condicional. Se fechada, criar outra somente pelo novo fato. Precedente `app/chamados/services/fabrica_da_celula.py:398-446`.
- Pauta como pré-condição de qualquer ato foi revogada pela L-113. Evitar mecanismo novo de fila conforme `CLAUDE.md:179-183`, `app/docs/LEIS.md:160`.
- Selos P13 escritor único e L1 contador têm referência em `app/pautas/tests/test_contract_um_escritor.py:37-84`, P2b em `test_selo_p2b_vivas.py:55-157`. Selo geral de contagem de chamadores de `escrever` [nao verificado].
- Âncora colaborador abre ficha com calendário, âncora dia não tem rota clicável. `app/templates/core/_copiloto.html:564-578`, `app/templates/colaboradores/detalhe.html:203-215`.
- Regularização externa permite corrigir hora, mas pertence à supervisão/gestor geral e pede confirmação do colaborador. `app/chamados/urls.py:63-69`, `app/chamados/views_regularizacao.py:18-22,158-189`. DP puro pode corrigir hora de pergunta existente conforme `app/chamados/services/acoes_disputa.py:425-460`. Porta universal de correção por DP puro [nao verificado].
- Leitura humana real pelo DP e ajuste dentro do teto de 30/50 linhas [nao verificado].

## 01/01 09:20 · sessao 716ecb27d40f · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/templates/core/_drawer_generico.html:215

Cura entregue na cópia, sobre a BASE indicada, sem commit. [nao verificado]

## P-1 a P-6

- **P-1** — `sincronizarTecladoDrawer` concentra a regra de `inert`, incluindo a foto aberta. `app/templates/core/_drawer_generico.html:92,96,215`
- **P-2** — Foco na foto ao abrir e devolução à origem conectada ao fechar. `app/templates/core/_drawer_generico.html:74,92,96`
- **P-3** — Tab e Shift+Tab ficam no link Abrir em aba. `app/templates/core/_drawer_generico.html:86`
- **P-4** — Abertura da gaveta libera o teclado imediatamente. `app/templates/core/_drawer_generico.html:22`
- **P-5** — Ordem do Esc, PDF, aparência e camadas preservadas. `app/templates/core/_drawer_generico.html:4,70,77,117`
- **P-6** — Prova escrita antes da cura, com teclas e mouse reais, nas duas telas e cascas. Mantidas as conferências de POST e registros. `app/ponto/tests/test_smoke_gaveta_ausencia.py:44-81,166-191`

## Teto conferido

| Arquivo | Adições | Teto |
|---|---:|---:|
| `app/templates/core/_drawer_generico.html` | 6 | 6 |
| `app/ponto/tests/test_smoke_gaveta_ausencia.py` | 20 | 20 |

Maior linha adicionada: 159 colunas. `git diff --check HEAD` passou. [nao verificado]

## Cinco defeitos para plantar

Todos devem derrubar `test_teclado_base` e `test_teclado_app`. `app/ponto/tests/test_smoke_gaveta_ausencia.py:190-191`

| Defeito | Trecho literal a remover | Asserção que deve cair |
|---|---|---|
| Gaveta continua no teclado | `|| document.getElementById('hx-lightbox')?.style.display === 'flex'` (produto:215) | `gaveta fora do teclado com foto` (teste:73) | [nao verificado]
| Foco não vai à foto | `fundo.focus();` (produto:92) | `foco na foto` (teste:73) | [nao verificado]
| Foco não retorna | `if (f.origemFoco?.isConnected) f.origemFoco.focus();` (produto:96) | `foco devolvido` (teste:77) | [nao verificado]
| Tab escapa | Remover integralmente a linha `fundo.addEventListener('keydown', function(e){ if (e.key === 'Tab') { e.preventDefault(); document.getElementById('hx-lightbox-abrir').focus(); } });` (produto:86) | `Tab na foto` (teste:75) | [nao verificado]
| Liberação depende do observador | `sincronizarTecladoDrawer();` exclusivamente dentro de `abrirDrawer` (produto:22) | `foco imediato ao abrir gaveta` (teste:80) | [nao verificado]

Resultado dos cinco mutantes [nao verificado].

## Provas pendentes

- RED-CERTO executado, navegador, zero gravações e suíte [nao verificado]. [nao verificado]
- Retorno de foco com a origem removida da página [nao verificado].
- Sintaxe Python conferida. Sintaxe JavaScript [nao verificado], pois Node não está disponível.

A certificação fica com o Code e o opus verificador.

**Perguntas de lei:** 0.

## 01/01 09:20 · sessao 37ecfe263d76 · - · - · origem=Ronald (tmux)

- Casos e contas mensais enviados ao agente principal, incluindo a variante de 12x36 pela CCT, os casos existentes na bateria e as lacunas.
- Duas perguntas de lei permanecem expressamente abertas, sobre a média mensal da 12x36 e o DSR do horista anterior a 16/12/2026. `app/docs/CORTES.md:4997-4999`
- A prova exige identidade entre dias e competência, determinismo, idempotência, independência do previsto e concordância dos leitores. `CLAUDE.md:39-56`

A aprovação dos testes e o impacto em produção permanecem [nao verificado]. [nao verificado]

## 01/01 09:19 · sessao 1a3012bab1cf · - · - · origem=Ronald (tmux)

B. Fatia 12

- Medir uma vez todas as competências abertas atingidas, incluindo 11 e 12/2026 e 01/2027, cuja situação atual é [nao verificado]. Comparar a resposta completa da F11 com o mensal e os dias gravados, por pessoa, competência e rubrica. Publicar horas, minutos, diferenças positivas e negativas, ausências de dados e respectivos donos. `CLAUDE.md:39-60`, `app/docs/CORTES.md:424`, `app/docs/LEIS.md:124,138`.
- Completar `diff_calculador.py:69-99,121-154,583-674,730-734`. Hoje a rota nova imprime diagnóstico, a antiga exclui quem não tem mensal, competências guardadas e rubricas indeterminadas. O CSV não identifica o dono. Reusar `e6_oraculo.py:54-116,195-213` para atribuir ESTRUTURA, CADASTRO e BATIDA. A validação vem dos casos pela regra.
- Espelho, PDF e telas leem `DiaPago` e os totais mensais. Provar trabalho normal + folga + folga-feriado, rubricas, zero sustentado e ausência de lavratura pelos leitores reais. `app/ponto/services/espelho.py:477-479,868-873`, `app/relatorios/pdf_espelho.py:540`, `app/relatorios/cartao_pela_celula.py:59-152`, `app/ponto/services/dia_pago.py:917-1010`.
- TXT já aceita mensal destacado e faltas fornecidas, pela montagem real. Provar 8069, HE noturna sem duplicação, dobra de feriado, isento sem evento e códigos homologados. `app/folha/export.py:449-538,865-959`.
- Rescisão lê dias lavrados na versão `motor`, recortados até ontem ou desligamento, e usa a mesma montagem do TXT. Provar recorte, ausências, dia esperado sem lavra, duplicação e competência incorreta. `app/folha/services/rescisao_txt.py:100-208`.
- Holerite é PDF externo. O parser identifica a pessoa e preserva o documento. Conferir recibo de teste com TXT e rubricas, inclusive DSR calculado pelo Domínio. Recibo real e importação [nao verificado]. `app/holerite/motor.py:24-47,85-123`, `app/folha/tests/test_export_dsr_reflexo.py:1-38`.
- Reprovação por rubrica duplicada ou ausente, leitores discordantes, classificação incorreta, dúvida convertida em zero, alteração de competência guardada, teste ou defeito plantado não detectado. `app/folha/porta_export.py:603-665`, `app/relatorios/cartao_pela_celula.py:213-274`, `app/docs/LEIS.md:159`.
- Estimativa 150 linhas de produto e 200 de teste, duas voltas [nao verificado]. F12a impacto 75/50 em `diff_calculador.py` e `test_o280_impacto.py`; F12b 75/150, sendo espelho 20, cartão 15, export 15, rescisão 25, `test_o280_papeis.py` 105 e `test_rescisao_txt.py` 45. Rodada única após a prova dos leitores. [nao verificado]
- Troca posterior exige bateria verde, propriedades, esmeril independente, O287 sem abertos, reapontamento I25, preservação das competências guardadas, ensaio de retorno e autorização explícita. `app/docs/BACKLOG.md:1785,1796`, `CLAUDE.md:39-60`, `app/core/juizes.py:1225`.

## 01/01 09:19 · sessao f4cb6e661a85 · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/ponto/calculador/pontualidade.py:114

**Z-1 a Z-5**

- **Z-1:** Caso escrito antes da cura, com cadastro, batidas e atestado reais na bateria. Pela leitura da BASE, retornava desconto zero, teto `None` e duas causas. `test_o280_bateria_da_lei.py:4577`, BASE `pontualidade.py:114`.
- **Z-2:** O abono integral resolve a dúvida da saída para almoço, recuperando a causa única e o teto. `pontualidade.py:117`, `pontualidade.py:138`.
- **Z-3:** O retorno ocorre antes da guarda T8. As três guardas W-3 foram preservadas. `pontualidade.py:119`, `pontualidade.py:130`, `pontualidade.py:145`.
- **Z-4:** Abono parcial coberto pelo novo teste e ausência de abono pelo teste H13 existente. `test_o280_bateria_da_lei.py:4584`, `test_v3_he_diaria_dos_julgados.py:111`. [nao verificado]
- **Z-5:** Nenhum gabarito anterior editado. Equivalência dos demais valores em execução [nao verificado].

**Conta à mão** — 540 − 60 = 480 minutos previstos. Trabalho de 08:00 a 12:00 = 240 minutos. Teto de 480 − 240 = **240 minutos**, desconto zero e causa `ausência integral`. `test_o280_bateria_da_lei.py:4577–4589`.

**Teto medido pelo diff**

| Categoria | Usado | Limite |
|---|---:|---:|
| Produto (`pontualidade.py:114`) | 5 | 6 |
| Teste (`test_o280_bateria_da_lei.py:4577`) | 15 | 15 | [nao verificado]

Maior linha adicionada: 150 colunas. Sintaxe conferida nos dois arquivos.

**Três defeitos para plantar**

| Defeito | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| Dúvida volta no abonado | `if saida_almoco and (base is pendente or causas or not rs):` → `if saida_almoco:` (`pontualidade.py:117`) | `test_Z1_abono_integral_saida_no_almoco` |
| Dúvida some sem abono | `causas.append('saída para almoço: faltou bater ou foi embora')` → `pass` (`pontualidade.py:118`) | `test_H13_saida_no_almoco` |
| Teto vazio | `teto=max(0,previsto_dia-real)` → `teto=None` (`pontualidade.py:139`) | `test_Z1_abono_integral_saida_no_almoco` |

**Sem prova executada:** RED na BASE, mordida dos três mutantes, bateria e suíte [nao verificado]. A certificação fica com a sessão e o verificador. [nao verificado]

LEI-AKITA: origem=`pontualidade.py:114`, testemunha=`test_o280_bateria_da_lei.py:4577`, RED=`test_Z1_abono_integral_saida_no_almoco`, quem-mais-le=`diff_calculador.py:90`, juizes novos=0, padrao=Single Source of Truth.

## 01/01 09:19 · sessao d239390fd30c · - · - · origem=Ronald (tmux)

Inventário e portas enviados ao agente principal. Pontos que exigem contrato explícito:

- `saldo_banco_horas`, `inconsistencias`, `motivos_espelho` e `causa_espelho` ainda precisam de fonte definida na composição mensal. `app/ponto/services/fechamento.py:1347-1389`, `app/docs/CORTES.md:5003`.
- Campos desconhecidos devem conservar causa e ausência de valor em memória. A lavratura atual pode transformar ausência em zero. `app/ponto/services/dia_pago.py:350`.
- As fatias guardadas precisam convergir numa única alimentação, inclusive classificação por jornada e crédito parcial. A composição dos patches está [nao verificado].
- Órfãos precisam seguir o dia julgado, preservar o trabalho efetivo e evitar dupla contagem na borda das vigências. `app/ponto/services/fechamento.py:1022-1098`.
- A F11 deve responder em memória. O caminho atual com `somente_leitura=True` e `lavrar_dias_pagos=True` escreve registros diários. `app/ponto/services/fechamento.py:1461-1468`.

## 01/01 09:15 · sessao 342c05116ef4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar conferencia e seguir a VEZ | onde: CLAUDE.md:213 [nao verificado]

**Conferência por item**

- (1) **Verde.** 12/25 linhas, uma volta, prova nas duas imagens e troca no ar pelo Ronald. A suíte especial não certifica o pouso. `app/docs/CORTES.md:3793,5072`
- (2) **Verde.** 6/20 linhas, uma volta. A alternativa de subir com a foto como hoje está expressamente autorizada e é compatível com a retirada da parte defeituosa. `app/docs/CORTES.md:4935,5066`
- (3) **Verde.** Limite de 90 segundos na VM, pista apenas informativa, ligação na lista de limites e regra da guarda preservada. `app/docs/CORTES.md:4701-4704,4710`
- (4) **Verde.** Fatia 8 com 6/15, fatia 10 com 8/15, uma volta cada. Fatia 9 condicionada à aprovação da 8. Fatias 11 e 12 somente em leitura. `app/docs/CORTES.md:5001-5008`
- (5) **Verde.** 60/80, uma volta, cinco proteções, duas rodadas de 100 pedidos antes do verificador. Segunda reserva após o opus, com pelo menos 45 certos e zero erro grave. `app/docs/CORTES.md:4724-4738`
- (6) **Verde condicionado à leitura da saída.** 30/50, uma volta. Aviso simples ao DP é compatível com a lei. A construção depende de encontrar canal que sirva. `CLAUDE.md:179-183,277` [nao verificado]

**Observações**

1. Bibliotecas: permanece o início da suíte especial até as 16h e a interrupção por necessidade de corrigir defeito em produção. A bateria dos comboios seguintes espera enquanto ela roda. `app/docs/CORTES.md:5072`
2. Gaveta: a saída sem mexer na foto exige repetir as provas na árvore resultante, inclusive as anteriores de teclado nas duas cascas. O clique do Ronald segue após o pouso. `app/docs/CORTES.md:4935,5076,5078`
3. **`push_dp` não serve hoje.** Exige ficha de colaborador e assinatura ativa. Há registro anterior de que nenhuma conta de gestão recebe esse push, cuja cura ainda espera autorização. `app/chamados/push_utils.py:20-26`, `app/docs/BACKLOG.md:3141`
4. A Pauta DP é uma saída existente, com destinatário e contador próprios. Sua adequação ao aviso agrupado ainda requer conferência. O PWA envia batidas separadamente, portanto a deduplicação deve considerar a pessoa, a hora do aparelho e o tipo original, inclusive quando a gravação retorna batida existente. `app/pautas/services.py:176-212`, `app/static/pwa.js:150-176`, `app/ponto/registro_batida.py:195-203`
5. O aval novo, os anexos como arquivos e as árvores guardadas não foram confirmados localmente. Usei o conteúdo fornecido na mensagem. [nao verificado]

**Lei do aviso:** não encontrei proibição específica por ruído ou horário. A L-099 orienta encaminhar problemas de batida ao admin. O destinatário efetivo precisa ser conferido antes da construção. `app/docs/LEIS.md:124`, `app/chamados/push_utils.py:64-86`

**Conclusão:** os seis itens estão de acordo com os tetos e exceções do aval fornecido. Os itens (1) a (5) seguem. O (6) segue primeiro em leitura e, sem saída adequada, volta ao Ronald conforme o próprio aval. O c72 segue independente. `CLAUDE.md:193-208`

## 01/01 09:04 · sessao d927c34d019e · ENTRADA-LOTE21-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1034,1141,2221-2224

**Entrada ENTRADA-LOTE21-0101 — 01/01/2027.** Diagnóstico pela cópia e pelos registros históricos. Produção atual e confirmação independente do HASH [nao verificado]. Nenhuma escrita ou teste executado. [nao verificado]

**Regra comum.** Menos de 10 pessoas sem dinheiro errado exportado segue para cadastro, aviso ou lista ao DP. Motor v2, gravado exportado e alteração de escala ou vínculo exigem `!`. CLAUDE.md:193-195,255-283.

**Sondas D.** Executar futuramente, somente em leitura, por empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`. Usar `ini,fim=janela_fechamento(m,a,e)`, `agora=timezone.now()`, `hoje=timezone.localdate(agora)`. Para cada conjunto `S` de pares pessoa-dia, contar `len({p[0] for p in S}),len(S)`. app/ponto/janelas.py:66-69. Valores atuais [nao medido].

### 1. COPIAR-TIPO-PERDE-HORARIO — BACKLOG:837
- **A/B/0/1.** Defeito vivo. Exemplo de teste em 05/12: escala com sábado 07h–11h, duplicação anuncia sucesso e perde o horário particular. O admin pode vincular alguém à cópia incompleta. `copiar_tipo` omite mapa e blocos, `derivar_tipo` já copia ambos. app/escala/views.py:569-579; app/escala/services/cadastro_tipo.py:508-562. Caso atual [nao verificado].
- **2/3/4/5/6/C.** 12/12, 11 cópias, 8 divergentes, 3 colaboradores vigentes, zero perdas provadas. A dona TIPOESCALA-SEM-TRILHA também fechou. FECHAR, teto zero. Eventual cura substituiria as 23 linhas de `copiar_tipo` pelo reaproveitamento de `derivar_tipo`. Sem cruzamento comprovado, alteração de dado existente exige `!`. app/docs/RELATO.md:11243-11246; app/docs/BACKLOG.md:837,882.
- **D.** `EscalaColaborador.objects.filter(colaborador__empresa=e,tipo_escala__is_template=True,tipo_escala__template_nome__endswith=' (copia)').select_related('tipo_escala')`. Para cada vínculo, buscar origem de mesmo `template_pai_id` e nome anterior ao sufixo. Contar dias cobertos por `vinculo_cobre_a_data` com diferença em `marcos_do_dia`, `eh_dia_trabalho` ou `blocos_ciclo`. A origem exata e a perda histórica carecem de trilha [nao verificado]. app/escala/models.py:181-203,261,1130-1137,1810-1818.

### 2. LISTA-DE-QUARENTENA — BACKLOG:839
- **A/B/0/1.** Continua pendente. O admin encontra arquivamento por chamado, mas carece da lista por colaborador, causa, período e itens isolados. Exemplo histórico #3057, col41, 04/07, dúvida entre uma ou duas janelas de isenção. app/chamados/views_arquivar.py:174-209; app/docs/RELATO-ARQUIVO.md:46482.
- **2/3/4/5/6/C.** FATIA DE QUARENTENA-DO-COLAB. O corte de 28/10 manda criar entidade, juiz, porta e lista na UI existente. Os oito casos históricos são chamados, quantidade de pessoas/dias [nao medido]. Toca `chamados/models.py`, `views_arquivar.py`, `services/painel.py` e partial de arquivamento. Migration exige `!`, tamanho e teto da fatia [nao verificado]. Possível cruzamento com contratos da PIRAMIDE [nao verificado]. O corte tem vigência sem término indicado. app/docs/CORTES.md:852-856; app/docs/BACKLOG.md:934,3516.
- **D.** Consulta exata de quarentena indisponível até existir a entidade. Sonda mínima `qs_na_fila(agora=agora).filter(colaborador__empresa=e).exclude(modulo_origem='desligamento_revisao')`. Contar `(ch.colaborador_id,dia_do_fato(ch,fortes=True))` dentro da janela se `isento_ponto(ch.colaborador)`. Separar itens sem dia. A flag atual não certifica período histórico. app/chamados/models.py:52-67; app/chamados/juizes.py:92-145; app/core/constants.py:13-18.

### 3. E4-CAL-DIA-COM-FIM-LE-A-FOLHA — BACKLOG:1007
- **A/B/0/1.** JA FAZ. O teste de 15/09, dia previsto encerrado sem célula, espera `sem_certidao`. O admin já recebe o estado do D4 no calendário. app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:166-196; app/colaboradores/services/calendario.py:857-868; app/ponto/status_dia.py:329-340.
- **2/3/4/5/6/C.** Absorvida pelo pouso E4-L1 de 03/11. Medida específica [nao medido]. Zero linhas, zero voltas. Restrição de esperar E4 cumprida. app/docs/RELATO-ARQUIVO.md:48021; app/docs/CORTES.md:863.
- **D.** Para cada `Colaborador.objects.filter(empresa=e)`, obter `_,dias=motivos_retencao_celula(c,ini,fim,hoje=hoje,com_dias=True)` e `cal=contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=agora)['dias']`. Contar pares retidos por `sem_celula` cujo mesmo dia em `cal` diga `falta`. app/folha/export.py:1427-1464; app/colaboradores/services/calendario.py:404-430.

### 4. E4-CALENDARIO-QUEM-PUBLICA-EH-TRABALHO — BACKLOG:1021
- **A/B/0/1.** JA FAZ. O predicado antigo perdeu a condição `eh_trabalho`. Exemplo de teste em 18/08, dia irregular sem vínculo ativo pode oferecer Resolver dia. O admin obtém a oferta pelo status oficial. app/colaboradores/services/calendario.py:93-111,912-914; app/colaboradores/tests/test_e4cal_l1_r8_resolver_pela_lavra.py:33-78.
- **2/3/4/5/6/C.** Pouso 03/11, ofertas 3.041→4.453. Também houve 1.946 dias de 146 desligados no recorte aceito. Zero linhas, zero voltas, dependência E4 cumprida. app/docs/RELATO-ARQUIVO.md:48021,48033; app/docs/CORTES.md:865,3436.
- **D.** Mesmo `cal` do item 3. Contar por status os pares com `d['resolver_dia_oferecido'] is True` e comparar com `resolver_dia_oferecido_nas_datas(c,[d['data'] for d in cal],agora=agora)`. Separar respostas `None`. app/colaboradores/services/calendario.py:332-372,1064-1067.

### 5. STATUS-ESCALA-SUSPEITA-VOCAB — BACKLOG:1034
- **A/B/0/1.** Sim, pelo código. Caso histórico col327, 10/11, quatro batidas e `escala_suspeita`. O texto diz “Sem batida”. O correto é informar a dúvida no cadastro sem negar as batidas. Admin pode procurar batida faltante indevidamente. app/docs/RELATO-ARQUIVO.md:56985; app/ponto/status_dia.py:40-41,145-148; app/ponto/tests/test_e3_status_lavrado.py:45-50.
- **2/3/4/5/6/C.** [nao medido]. Cura de origem em 1–2 linhas de `app/ponto/status_dia.py:40-41`, mais teste. A porta grava o rótulo em `app/ponto/portas/celula.py:1848-1869,1932-1957`. Teto proposto uma volta após medida e aval. Cruzamento exato com obra guardada [nao verificado]. BACKLOG exige aval; corte nominal específico [nao verificado]. CORTES.md:863,866 preserva D4 e alcance para frente.
- **ESPERA PALAVRA.** Autoriza corrigir o rótulo na lavra sem alterar veredito, apenas para frente?
- **D.** `S={(c.colaborador_id,c.data) for c in CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),status_dia='escala_suspeita').select_related('colaborador') if (s:=status_do_dia_lavrado(c.colaborador,c.data,agora=agora))['status']=='escala_suspeita' and s['rotulo'].startswith('Sem batida') and batidas_do_dia_turno(c.colaborador,c.data)}`. app/escala/models.py:1978-1982,2115-2116; app/ponto/turnos.py:3571-3598.

### 6. E4-NAO-LAVRADO-PASSADO — BACKLOG:1107
- **A/B/0/1.** JA FAZ. Dia de trabalho encerrado sem lavra passa a `sem_certidao`. Painel Operacional lê D4 após encerramento. O admin já recebe a indicação correta. app/core/services/painel_op.py:304-329; app/core/tests/test_e4_7iii_lote_d4.py:118-121; app/templates/core/_painel_card.html:67.
- **2/3/4/5/6/C.** Absorvida em 03/11, medida específica [nao medido]. Zero linhas e voltas. PILULA-UMA-MEDIDA abrange o Painel Operacional, arquivo comum exato [nao verificado]. app/docs/RELATO-ARQUIVO.md:48021; app/docs/CORTES.md:4389.
- **D.** `S={(c.pk,d) for c in Colaborador.objects.filter(empresa=e) for i in range((min(fim,hoje)-ini).days+1) if (d:=ini+timedelta(days=i)) and dia_encerrado(c,d,agora=agora) and status_do_dia_lavrado(c,d,agora=agora)['status']=='previsto'}`. Esperado zero pela regra. app/ponto/turnos.py:2135; app/ponto/status_dia.py:287-340.

### 7. COBPARC-B-CAUSA-NO-MOTOR — BACKLOG:1141
- **A/B/0/1.** A causa específica ainda falta no motor/Cadastro x Realidade. Exemplo col327, 10/11, a parcial sem período deve levar à conferência da ausência. O retrato já oferece essa ação quando retida, enquanto a lista CXR carece da causa do motor. app/ponto/motor_calculo_v2.py:1925-1945; app/escala/services/cadastro_realidade.py:1114-1120; app/folha/tests/test_retrato_porta_pelo_motivo.py:229-239.
- **2/3/4/5/6/C.** 58 dias em 01/11. Cabe lista ao DP agora. A cura específica CXR exige motor, teto zero até `!`. Cruza a área do motor novo em `app/ponto/services/cartorio.py` se alterar o julgamento. CORTES.md:823,827 determina cadastro e porta de edição. CORTES.md:3698,3747-3750 congela os saldos da DIA até corte próprio/v3. Sem autorização de construção.
- **D.** `S=set(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),ata__cobertura_parcial=True,ata__periodo_parcial='sem_periodo').values_list('colaborador_id','data'))`. Conferir a cobertura existente com `dias_que_seguram(e,m,a,hoje=hoje)['dias']`, protesto `PARCIAL_SEM_PERIODO`. app/escala/models.py:2072-2077; app/ponto/services/cartorio.py:807-812; app/folha/portas_retencao.py:17-55.

### 8. BO-[nome]-DESTRAVA — BACKLOG:1171
- **A/B/0/1.** JA FAZ. Caso original #35888, escala 33, avisava que o colaborador devia responder. Hoje a lavra publica aviso cadastral por data e a gaveta o lê. O admin encaminha a correção cadastral. app/folha/portas_retencao.py:357-427; app/folha/retrato_folha.py:1277-1284,1432-1433.
- **2/3/4/5/6/C.** 30/10: 159 dias/71 pessoas. Medida anterior ao pouso em dezembro: comp11 210/56, comp12 281/76. Pousada 18/12, a2f671609. Zero linhas e voltas. Arquivo comum com a data da Folha guardada: `app/folha/retrato_folha.py`. app/docs/BACKLOG.md:1171; app/docs/RELATO.md:16261,16506.
- **D.** `R=dias_que_seguram(e,m,a,hoje=hoje); S={(cid,d['data']) for cid,(_,dias) in R['dias'].items() for d in dias if d['motivo']=='espelho_indefinida' and (ec:=vinculo_do_dia_carregado(cid,d['data'])) and ec.defeito_folga_nao_definida(d['data'])}`. Subtrair os pares publicados por `avisos_cadastrais_da_linha(l)` em `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a)`, suas `linhas` e `l['colab']`. app/folha/models.py:450-470; app/escala/models.py:1524-1536; app/escala/alimentacao.py:309; app/folha/portas_retencao.py:420-427.

### 9. COL900-VINCULO-X-CELULA — BACKLOG:1313
- **A/B/0/1.** PAREI antigo superado. Col900, 01/09, DNA 12h50 versus cadastro correto 07h, primeira batida 06h56. O103 recebeu `!`, regenerou 16 dias e relavrou. TXT emp3 ficou idêntico. Padrões A e B agora têm porta própria e saída cadastral. app/ponto/management/commands/censo_col900.py:13-19; app/docs/BACKLOG.md:1447,1451.
- **2/3/4/5/6/C.** 30/09: inicialmente 84/7, censo revisto 96/8 e zero a regenerar após col900. O103 fechada, saldo cadastral O99 encaminhado ao DP. Teto zero de obra independente. Nova regeneração exige `!`. Cruzaria `app/colaboradores/services/vinculo.py` e `app/ponto/services/fechamento.py`. app/docs/RELATO-ARQUIVO.md:28738-28753; app/ponto/portas/celula.py:1489-1520; app/docs/LEIS.md:71,124.
- **D.** Para cada `c` de `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim))`, obter `v=vinculo_do_dia(c.colaborador_id,c.data,list(EscalaColaborador.objects.filter(colaborador_id=c.colaborador_id).select_related('tipo_escala')),{})`. Comparar `(montar_dna(v,c.data,v.eh_dia_trabalho_calculado(c.data)).get('marcos') or {})` com `(c.dna or {}).get('marcos')`. Estratificar `v.pk!=c.escala_geradora_id` (A), igualdade (B). Confirmar lado correto pela primeira batida antes de classificar dano. app/escala/models.py:1980-2027; app/escala/alimentacao.py:248-307; app/ponto/management/commands/censo_col900.py:104-170.

### 10–11. BO-TRI-R6-4 e R6-5-CDV-D4-CONTADOR — BACKLOG:1369-1370
- **A/B/0/1.** Ambos conservam defeito de diagnóstico. Exemplo histórico col1041, código inválido, comp11: export retém, contador de faltantes pode omitir. Admin/DP pode deixar cadastro sem correção. Há dois sítios, correspondência individual #4/#5 [nao verificado]. app/colaboradores/services/cadastro.py:81-137; app/api/views_mensageria.py:1291-1302; app/folha/export.py:1061-1075.
- **2/3/4/5/6/C.** Dona fechada em 13/12, três pessoas na sombra, lista DP. Teto zero, sem cruzamento comprovado. Uma eventual cura pequena ocuparia os predicados desses dois serviços. Tamanho exato do diff [nao verificado]. Corte REGISTRO-LIMPO de 18/12 libera código pela vez após medida, sem prazo final. app/docs/BACKLOG.md:2224; app/docs/CORTES.md:1091.
- **D4.** `I={i['colaborador_id'] for i in classificar_export(e,m,a) if i['motivo']=='codigo_dominio_invalido'}`. Contar `Colaborador.objects.filter(pk__in=I,situacao='ativo').count()`. app/colaboradores/models.py:313-328; app/colaboradores/services/cadastro.py:111-137.
- **D5.** Mesmo `I`, contar `Colaborador.objects.filter(pk__in=I,isento_ponto=False).count()`. app/api/views_mensageria.py:1291-1302; app/colaboradores/models.py:323-327. Para ambos, dias afetados não se aplicam à retenção cadastral por competência. Dias com célula na janela podem ser contados por `CelulaDia.objects.filter(colaborador_id__in=I,data__range=(ini,fim)).count()`. app/folha/portas_retencao.py:67-69; app/escala/models.py:2129-2134.

### 12. BO-TRI-R6-6-CDV-D2-ROTULO — BACKLOG:1371
- **A/B/0/1.** Chave crua `codigo_dominio_invalido` ainda pode chegar ao copiloto onde deveria vir explicação em português. Exemplo col1041, comp11. DP pode interpretar mal a retenção. mensageria/nucleo/ferramentas.py:1198-1204,1244-1252; app/docs/BACKLOG.md:2220.
- **2/3/4/5/6/C.** Fechada/absorvida em 18/12, cinco ocorrências outubro–dezembro, três cadastros ao DP. Reabre com 10+ pessoas. Teto zero, cura eventual no mapa do leitor, tamanho exato [nao verificado]. Arquivo comum com HAIKU guardado [nao verificado]. app/docs/BACKLOG.md:2222; app/docs/RELATO.md:17010; app/docs/CORTES.md:1091.
- **D.** `MetricaSnapshot.objects.filter(chave='prontidao_folha',escopo='empresa',escopo_id=e.pk,detalhe__mes=m,detalhe__ano=a).order_by('-data_ref','-calculado_em').first()`; ler `detalhe['bloqueios'].get('codigo_dominio_invalido',0)` e cruzar `I` do item 10. Sem fotografia disponível [nao verificado]. Dias não se aplicam. app/inteligencia/models.py:81-97; app/api/views_mensageria.py:210-238.

### 13. BO-TRI-R6-7-CDV-D1-PREVIA — BACKLOG:1372
- **A/B/0/1.** Defeito potencial permanece. Exemplo col1041, comp11: prévia pode dizer “passaria a entrar” após proposta de ajuste de batida, embora código cadastral ainda retenha o TXT. DP pode decidir com promessa incorreta. app/folha/previa.py:123-129,181-184; app/folha/export.py:1061-1075.
- **2/3/4/5/6/C.** Fechada em 13/12, zero pessoas na sombra. Teto zero. Eventual guarda do motivo em `app/folha/previa.py:123-129`, sete linhas do trecho. Cruzamento exato com O280 [nao verificado]. Reabertura exige prova pela ENTRADA-DE-OBRA. app/docs/BACKLOG.md:2221; app/docs/CORTES.md:1091.
- **D.** `R=[r for r in montar_previa(e,m,a)['linhas'] if r['efeito']=='passaria a entrar' and r['motivo'] in {'sem_codigo_dominio','codigo_dominio_invalido','rescisao_modulo_proprio'}]`. Contar pessoas distintas e `S={(r['colaborador_id'],d['data']) for r in R for d in r['dias'] if d['proposta']}`. app/folha/previa.py:29-37,83-104,123-129.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 837 | Copiar tipo | FECHAR | Zero perda provada, dona fechada | RELATO.md:11243 |
| 839 | Lista quarentena | FATIA DE QUARENTENA-DO-COLAB | Depende do juiz e entidade | CORTES.md:852 |
| 1007 | Calendário com fim | JA FAZ | D4 distingue dia encerrado sem certidão | status_dia.py:336 |
| 1021 | Publicação eh_trabalho | JA FAZ | Oferta migrou para status lavrado | calendario.py:93 |
| 1034 | Vocabulário escala suspeita | ESPERA PALAVRA | Rótulo incorreto gravado, aval pendente | BACKLOG.md:1034 |
| 1107 | Não lavrado passado | JA FAZ | Painel lê D4 após encerramento | painel_op.py:304 |
| 1141 | Causa parcial no motor | ESPERA ! | Motor protegido, saída cadastral disponível | CLAUDE.md:123 |
| 1171 | Destrava | JA FAZ | Aviso cadastral pousado | RELATO.md:16506 |
| 1313 | DNA x vínculo | JA FAZ | Porta por dia entregue, saldo ao DP | BACKLOG.md:1447,1451 |
| 1369 | R6 #4 | LISTA AO DP | Três pessoas medidas, dona fechada | BACKLOG.md:2224 |
| 1370 | R6 #5 | LISTA AO DP | Mesmo contador, mesmo destino | BACKLOG.md:2224 |
| 1371 | R6 #6 | FECHAR | Cinco ocorrências, abaixo do limite | BACKLOG.md:2222 |
| 1372 | R6 #7 | FECHAR | Zero pessoas afetadas na medida | BACKLOG.md:2221 |

**Nenhuma obra independente abre.** As sondas de dezembro e janeiro permanecem [nao verificado]. A decisão segue os fechamentos existentes e os portões da ENTRADA-DE-OBRA, CLAUDE.md:255-283.

## 01/01 09:04 · sessao 53243095dc35 · ENTRADA-LOTE22-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1096

A cópia não contém `x_1_linhas.md` como arquivo separado. Usei o anexo da mensagem. O hash da cópia não pôde ser confirmado por Git [nao verificado].

A regra de entrada exige impacto medido, aproveitamento das saídas existentes e respeito à obra dona. Menos de dez colaboradores, sem dinheiro exportado errado, segue para aviso ou DP. `CLAUDE.md:255-283`.

## Julgamento dos itens

1. **LENVIVOS-COBRANCAS-VIVAS.** Permanece a divergência. Uma ausência parcial dispensa o marco cobrado, outro marco continua apagado, o chamado deixa de protestar, mas seu fio ainda entra na contagem que pode impedir a cobrança restante. O correto é cobrar o resto. A segunda passada pode corrigir após o fechamento. Duração [nao verificado]. Censo de 31/10 [nao medido]. `app/ponto/services/cartorio.py:1648,1739-1767,1806,1144-1164`; `app/ponto/supra_juiz.py:394-455`.
2. **MEMO-C6.** Contrato incompleto confirmado. Pergunta julgada viva, ata alterada em memória para marco aceso, mesma instância consultada novamente: o memo pode devolver a resposta anterior. A medida de 31/10 registrou ausência de caminho real. O memo termina com a instância. Fecha a entrada independente e conserva o assunto para a próxima intervenção no C6. `app/chamados/juizes.py:921-1003`; `app/chamados/services/fio.py:1439`; `app/docs/BACKLOG.md:1077`.
3. **MEMO-C6-BATIDAS-PREFETCH.** O caminho denunciado foi protegido. O cartório abre transação antes do julgamento, termina a leitura e somente então executa a regularização pendente pelo `on_commit`. A batida desencadeia novo julgamento. Duração nessa hipótese, zero dentro do ato. Outros caminhos [nao verificado]. `app/ponto/services/cartorio.py:1077-1106,1280-1286`; `app/chamados/signals.py:134-158`; `app/ponto/signals.py:102-114`.
4. **V-FASE-AS-OF-UNIVERSO.** Já inclui vínculos históricos 12x36, mesmo quando o último vínculo é de outro ciclo. O juiz identifica o vínculo de cada dia e os carimbos posteriores reabrem a janela antiga. Rotina diária às 08:33. [nao medido]. `app/ponto/management/commands/censo_fase_12x36.py:109-170`; `app/escala/services/fase_12x36.py:151-203`; `app/config/crons.py:718`.
5. **DST-2A, declaração.** Ainda refaz a pergunta. `trabalha=None` sem tipo na ata vira `indefinido` na grade, a declaração pula o dia, embora o C18 permita cobrar. Com marco apagado, deveria oferecer a declaração correspondente. Caso produtivo [nao medido]. Rotina corretiva [nao verificado]. `app/escala/services/leitor_celula.py:532-564`; `app/chamados/services/declaracao_texto.py:123-125`; `app/chamados/juizes.py:529-544`.
6. **DST-2A, supra.** Ainda existe predicado próprio. Uma parcial com `trabalha=False` e previsto positivo pode alcançar o ramo que acusa furo, embora C18 cale o dia. A ocorrência real desse conjunto [nao verificado]. Repetir o julgamento conserva o predicado. `app/ponto/supra_juiz.py:360-397,519-520`; `app/chamados/juizes.py:542-544`.
7. **E3-GRADE-SUBTIPO-FOLGA.** Permanece. Lança-se folga compensatória, A2 reconhece folga, a grade produz ausência e o status mostra ausência. Deve transportar a faixa A2 ao status. O cartório diário repete a classificação. [nao medido]. Preservar o rótulo utilizado no dinheiro. `app/escala/utils.py:1336-1356`; `app/ponto/precedencia.py:78-79`; `app/ponto/status_dia.py:141-149`.
8. **E3-HASH-A2.** Permanece. Dia indefinido lavrado como escala suspeita, acrescenta-se feriado ou folga sem alterar os demais insumos, impressão permanece igual, cartório pula a célula. Deveria mostrar a folga reconhecida por A2. Pode durar até outro insumo mudar. [nao medido]. Já destinada à E2. `app/ponto/services/cartorio.py:504-519,1657-1685`; `app/ponto/status_dia.py:178-185`; `app/docs/BACKLOG.md:1095,1160`.
9. **ISENTO M2.** Fragilidade do teste permanece, mas outros testes verificam diretamente a impressão do isento e seu horizonte. Sem erro funcional demonstrado. `app/ponto/tests/test_e3_isento_na_impressao.py:52-56,78-101,239-248`.
10. **ISENTO M3.** Absorvido pelo teste `test_sem_bump_do_horizonte_do_isento`. `app/ponto/tests/test_e3_isento_na_impressao.py:103-107`.
11. **ISENTO M4.** Restam quatro leitores crus. Hoje a resposta coincide com o juiz que lê a mesma flag booleana. Sem dano demonstrado. `app/ponto/services/cartorio.py:1010,1517,1545,2214`; `app/core/constants.py:13-18`.
12. **ISENTO M7.** A exceção histórica é expressamente autorizada. Comp até setembro conserva a fotografia, fato novo rejulga, backfill único no fim. `app/docs/ADR/0003-celula-tres-naturezas.md:27-30`; `app/docs/CORTES.md:866`; `app/docs/LEIS.md:147`.
13. **ISENTO M8.** Permanece. Célula de outra competência recebe julgamento novo, o marco global do colaborador envelhece a pergunta antiga e esta pode ser relavrada sem mudar seu veredito. Medida do anexo em 02/11, uma pergunta. Cron de cinco minutos, até 500 perguntas por rodada, consome o stale, mas mantém sua causa. Dinheiro errado [nao verificado]. `app/chamados/veredito_lavrado.py:151-233`; `app/chamados/management/commands/lavrar_perguntas_stale.py:51-90`; `app/docs/CRONS.md:27`.
14. **E3-L02-PENDENTE.** O status ainda não incorpora CXR, porém a saída lavrada já existe. O C12 leva o caso de cadastro à lista existente, por lavra diária do motor. A condição original de esperar V3 por falta de saída perdeu fundamento. [nao medido]. `app/ponto/status_dia.py:115-165`; `app/ponto/services/cxr_na_lista.py:150-185`; `app/escala/services/cadastro_realidade.py:447-468`; `app/docs/CRONS.md:68`.
15. **F1C4(1).** Emissor e supra antigo migraram. Vigia ainda seleciona `trabalha=True`; dia do colaborador, frota e passivo podem tratar `None` como folga. O limbo perde visibilidade ou cobrança. Vigia roda a cada dez minutos, cartório diariamente, duração efetiva [nao verificado]. Fila por causa pergunta previsto de vizinhos; métricas de preenchimento têm outra pergunta. `app/chamados/management/commands/disparar_perguntas_competencia.py:162-191`; `app/ponto/supra_juiz.py:575-579`; `app/ponto/services/vigia_de_hora.py:29`; `app/ponto/services/dia_do_colab.py:136`; `app/relatorios/dia_da_frota.py:50`; `app/ponto/services/passivo_s84.py:96`; `app/chamados/services/fila_por_causa.py:202-244`; `app/inteligencia/calculadores.py:52,149`; `app/relatorios/furos.py:122-160,224`.
16. **F1C4(2).** A parcial passou a cobrar o resto tanto no C18 como no supra. A divergência residual está no DST acima. `app/chamados/juizes.py:516-544`; `app/ponto/supra_juiz.py:360-397`.
17. **F1C4(3).** Intermitente sem âncora deve cobrar quando há assinatura real. Cluster e intervalo consultam o juiz. O corte confirma essa regra. `app/ponto/services/cluster_espurio.py:23-39`; `app/ponto/management/commands/detectar_intervalo_ausente.py:49-73`; `app/docs/CORTES.md:864`.
18. **F1C4(4).** Absorvido em testes de nascimento de pergunta, Pauta DP e chamado de cluster. Cobertura integral de variantes e execução atual [nao verificado]. `app/chamados/tests/test_f1c4_3_emissores.py:201-218`; `app/ponto/tests/test_varredura_cluster_evento.py:36-48`.
19. **O261-E-PAI-TERMINAL-RESIDUAL.** Fechamento e reapontamento existentes têm guarda por pergunta e competência. Resta o nascimento: disputa com pai terminal, nova pergunta viva sem destino, fio ancorado no pai terminal. O nascimento ainda grava sem aquela guarda. Deveria ter âncora viva do próprio dia. Eventos podem reatar órfãs elegíveis, cron é vigia. Duração [nao verificado], [nao medido]. `app/chamados/models.py:367-446,3664-3710`; `app/chamados/services/fio.py:100-121,1373-1382`; `app/chamados/reconciliador.py:1955-2011`.
20. **BO-TRI-R5-7-E4D-ROTA-B.** Registro de 02/12 declara BO provado em memória, sem dinheiro. O anexo não descreve o defeito, impedindo verificar sua sobrevivência, sequência de atos, rotina e impacto. A dona está registrada e pousou em 29/11. `app/docs/BACKLOG.md:1368,850`; [nao verificado].
21. **O172.** A data segue fora da impressão. Medida de 04/10, uma pessoa e dois dias de setembro com hash igual. As comparações continuam por célula, portanto o resultado está correto para sua finalidade. Sem dano demonstrado. `app/ponto/services/cartorio.py:504-519,1501,1668`; `app/docs/BACKLOG.md:1646`.

## Sondas somente de leitura

Para cada `(m,a)` em `[(12,2026),(1,2027)]` e `e in Empresa.objects.all()`, usar `i,f=janela_fechamento(m,a,e)` e `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=hoje).select_related('colaborador','colaborador__empresa')`. Formar conjuntos `R` de pares `(colaborador_id,dia)` e contar `len({p for p,d in R}),len(R)`. Competência corrente parcial. `app/ponto/janelas.py:66-69`; `app/escala/models.py:1978-1983`.

- **LENVIVOS:** `R={(c.colaborador_id,c.data) for c in C for ch in chamados_que_falam_de_batida(c.colaborador).get(str(c.data),[]) if ch.status_local in VIVOS and fio_vivo(ch.perguntas_que_resolvem.all()) and (dia_sem_trabalho(c) or marcos_acesos(ch,c) is True)}`. Candidatos à divergência, dano intrato [nao verificado]. `app/ponto/services/cartorio.py:133-160`; `app/chamados/models.py:67,4337-4343`.
- **MEMO-C6:** `P=PerguntaDisputa.objects.filter(celula__in=C).select_related('celula','disputa__colaborador').prefetch_related('decisoes')`. Comparar `pergunta_viva(p,agora=agora)` com `_pergunta_viva_calc(p,agora=agora)` na mesma instância. O banco atual não reconstitui mutações intrato. `app/chamados/models.py:3038-3061`; `app/chamados/juizes.py:963-1003,1622`.
- **PREFETCH:** `RegularizacaoItemBatida.objects.filter(regularizacao__colaborador__empresa=e,data__range=(i,f),regularizacao__materializada_em__isnull=False).values_list('regularizacao__colaborador_id','data').distinct()`. Conta candidatos; a ordem intrato histórica [nao verificado]. `app/chamados/models.py:5507-5519,5557-5589`.
- **V-FASE:** `E=Colaborador.objects.filter(escalas__tipo_escala__tipo_ciclo='12x36')`; `R=C.filter(escala_geradora__tipo_escala__tipo_ciclo='12x36').exclude(colaborador_id__in=E.values('pk')).values_list('colaborador_id','data')`. A relação garante conjunto vazio para vínculos históricos preservados. `app/escala/models.py:1130-1136,1990-1995`.
- **DST:** usar `D(c)` como o dia devolvido por `grade_da_celula(c.colaborador,c.data,c.data)` e `J=dia_sem_trabalho`. Declaração: `J(c)!=(D(c)['tipo_dia']!='trabalho' and not ausencia_parcial_cobra_o_resto(D(c)))`. Supra: `J(c)==(D(c)['tipo_dia']=='trabalho' or (D(c)['tipo_dia']=='ausencia' and bool(D(c).get('cobertura_parcial'))))`. Confirmar faltantes e demais guardas do ramo antes de contar dano. `app/chamados/services/declaracao_texto.py:91-148`; `app/ponto/supra_juiz.py:360-397`.
- **E3-GRADE:** `R={(c.colaborador_id,c.data) for c in C.filter(ata__tipo_dia='ausencia',status_dia='ausencia') if fatos_do_dia(c.colaborador,c.data)['tipo_do_dia'] in ('folga_compensatoria','feriado_folga')}`. `app/ponto/precedencia.py:274-289`; `app/escala/models.py:2077,2115`.
- **E3-HASH:** `R={(c.colaborador_id,c.data) for c in C.filter(veredito='indefinida',status_dia='escala_suspeita') if folga_humana_ou_feriado(fatos_do_dia(c.colaborador,c.data))}`. Divergência atual de status, causa exclusiva pelo hash [nao verificado]. `app/ponto/status_dia.py:145-185`; `app/ponto/precedencia.py:208-223`.
- **M2/M3/M4/M7:** M2/M3 são testes, sem predicado de incidente no banco. M4: `bool(c.colaborador.isento_ponto)!=isento_ponto(c.colaborador)`. M7: `C.filter(colaborador__isento_ponto=True)` com `(versao_para(c.data,e) or 0)<4`. `app/colaboradores/models.py:296`; `app/core/constants.py:13-18`; `app/ponto/services/cartorio.py:288,576-581`.
- **M8:** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),chamado_destino__status_local__in=VIVOS)`; `M=marcos_do_lote({p.colaborador_id for p in P},ate=agora)`. Selecionar `esta_stale(p,M,agora) and not esta_stale(p,{},agora)` e `CelulaDia.objects.filter(colaborador_id=p.colaborador_id,julgada_em=M.get(p.colaborador_id)).exclude(data__range=(i,f)).exists()`. Conta candidatos presentes. Excesso histórico já relavrado [nao verificado]. `app/chamados/veredito_lavrado.py:151-233`; `app/chamados/models.py:3038-3056,3220-3236`.
- **L02:** `R={(x['colab'],x['data']) for x in ultimo_lavrado().get('itens',[]) if x['empresa']==e.pk and x['competencia']==f'{m:02d}/{a}' and x['data']}`. Usar leitor de `cxr_na_lista`, obtendo também minutos publicados. `app/ponto/services/cxr_na_lista.py:63-92,150-185`; `app/inteligencia/models.py:81-106`.
- **F1C4:** (1) `J(c)!=(not c.trabalha)` para textos e placares; vigia `c.trabalha is not True and not J(c)`, confirmar marcos vencidos. (2) sonda DST supra. (3) `C.filter(ata__sem_ancora=True)` com ciclo intermitente pela escala vigente e leitura real de `_leitura_da_celula(c)` ou `furos_intervalo(c.colaborador,c.data,dias=1)`. (4) nascimento ausente não se reconstrói pelo estoque [nao medido]. Referências nos itens 15-18.
- **PAI-TERMINAL:** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f)).filter(Q(chamado_destino__status_local__in=TERMINAIS)|Q(chamado_destino__isnull=True,disputa__chamado__status_local__in=TERMINAIS))`; contar `(p.colaborador_id,p.data_evento)` quando `pergunta_viva(p)` e `competencia_do_dia_entregue(p.data_evento,e) is False`. `app/chamados/models.py:3038-3056,4337-4343`; `app/chamados/services/vigia_fio.py:839-861`.
- **BO ramo 5:** falta o predicado do caso original para escrever consulta específica [nao verificado].
- **O172:** `C.filter(julgada_em__isnull=False,impressao__isnull=False).values('colaborador_id','impressao').annotate(n=Count('data',distinct=True)).filter(n__gt=1)`. Contar pessoas distintas e somar `n`. `app/escala/models.py:2042-2043`.

## Cortes, cruzamentos e teto

- **DST:** declaração já é fatia da PIRAMIDE desde 23/12. Corte de 31/12 mantém a P4 fechada, exige outra palavra para cada conserto e deixa o mapa em leitura. O corte de 01/01 mantém a proibição. **Autoriza corrigir os dois leitores do C18 na fatia da obra dona?** `app/docs/BACKLOG.md:1096`; `app/docs/CORTES.md:4698,4705,4825,5065`.
- **PAI-TERMINAL:** registro de 13/11 manda esperar o corte da tabela. A referência antiga `CORTES.md:397` hoje corresponde a outro corte. Literal e prazo final [nao verificado]. **Autoriza liberar o residual por pergunta e dia, preservando a separação de competências?** `app/docs/BACKLOG.md:1046`; `app/docs/PROMPTS.md:2249`.
- **Cruzamentos:** cartório pertence à área indicada do motor novo (`app/ponto/services/cartorio.py`); C18 e seus testes de contrato cruzam a Pirâmide (`app/core/juizes.py:314`). Sobreposição exata dos diffs guardados e com as demais seis peças indicadas [nao verificado]. O bloco do motor permanece aguardando Ronald. `app/docs/CORTES.md:4982`.
- **Teto:** zero voltas para saídas encerradas ou em espera; proposta de uma volta para cada fatia comprovada, após medida e liberação. Qualquer alteração de motor v2, gravado exportado, dado de escala/vínculo ou migration exige o `!` conforme o pedido e `CLAUDE.md:123,193-196`. E3-GRADE e E3-HASH devem preservar esses dados.

## Fecho

| BACKLOG | Item | Saída | Motivo | Evidência |
|---|---|---|---|---|
| 1076 | LENVIVOS | FECHAR | Divergência sem dano produtivo provado | cartorio.py:1750 |
| 1077 | MEMO-C6 | FECHAR | Contrato latente sem caminho real medido | juizes.py:952 |
| 1078 | PREFETCH | JA FAZ | Regularização aguarda commit do julgamento | cartorio.py:1106 | [nao verificado]
| 1082 | V-FASE | JA FAZ | Universo inclui vínculos históricos | censo_fase_12x36.py:109 |
| 1091 | DST declaração | ESPERA PALAVRA | Fatia da Pirâmide já registrada | BACKLOG.md:1096 |
| 1091 | DST supra | ESPERA PALAVRA | Mesmo juiz, correção aguarda aval | CORTES.md:4698 |
| 1093 | E3-GRADE | FECHAR | Subtipo divergente, nenhum caso medido | escala/utils.py:1356 |
| 1095 | E3-HASH | FATIA DE E2 | Dona da impressão já indicada | BACKLOG.md:1160 |
| 1113 | M2 | FECHAR | Fragilidade de teste sem dano | test_e3_isento_na_impressao.py:78 | [nao verificado]
| 1113 | M3 | JA FAZ | Teste substituído | test_e3_isento_na_impressao.py:103 | [nao verificado]
| 1113 | M4 | FECHAR | Respostas atualmente equivalentes | core/constants.py:18 |
| 1113 | M7 | FECHAR | Horizonte autorizado | CORTES.md:866 |
| 1113 | M8 | FECHAR | Um caso histórico, sem dinheiro errado demonstrado | BACKLOG.md:1113 |
| 1126 | L02 | LISTA AO DP | C12 já publica a lavra | cadastro_realidade.py:447 |
| 1143 | F1C4(1) | LISTA AO DP | Saída de cadastro já decidida em dezembro | BACKLOG.md:1088 |
| 1143 | F1C4(2) | JA FAZ | Parcial cobra o restante | juizes.py:542 |
| 1143 | F1C4(3) | JA FAZ | Sem âncora cobra pela lei | CORTES.md:864 |
| 1143 | F1C4(4) | JA FAZ | Testes de nascimento existentes | test_f1c4_3_emissores.py:201 | [nao verificado]
| 1046 | PAI-TERMINAL | ESPERA PALAVRA | Residual aguarda corte da tabela | BACKLOG.md:1046 |
| 1368 | BO-R5-7 | FATIA DE E4D | BO registrado na dona, caso específico indisponível | BACKLOG.md:1368 |
| 1646 | O172 | FECHAR | Comparação por célula preserva identidade do dia | cartorio.py:1668 |

**Nenhuma obra independente abre.** As medidas atuais de produção permanecem [nao medido] e as fatias identificadas têm dona ou corte de espera, conforme `CLAUDE.md:255-283`.

## 01/01 09:02 · sessao 542b6921685d · - · - · origem=Ronald (tmux)

- **STATUS-ESCALA-SUSPEITA-VOCAB — ESPERA PALAVRA.** Defeito de texto vivo em `app/ponto/status_dia.py:40-41,145-148`. O teste com batida confirma `escala_suspeita` em `app/ponto/tests/test_e3_status_lavrado.py:45-50`. O calendário exibe o rótulo gravado. A alteração exige aval segundo `app/docs/BACKLOG.md:1034`, com guarda de competências exportadas em `CLAUDE.md:193-195`. Corte nominal [nao verificado].
- **E4-NAO-LAVRADO-PASSADO — JA FAZ.** Pouso da E4-L1 em 03/11, `app/docs/RELATO-ARQUIVO.md:48021`. O painel só mostra D4 após encerramento, e o golden já espera `sem_certidao` no passado e no dia encerrado sem lavra. `app/core/services/painel_op.py:304-329`, `app/core/tests/test_e4_7iii_lote_d4.py:118-121`.
- **COBPARC-B-CAUSA-NO-MOTOR — ESPERA !.** Continua ausente a causa C12 específica, mas já existe caminho de conferência da ausência no retrato, inclusive teste do col327 em 10/11. `app/folha/portas_retencao.py:17-55`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:229-239`. O cadastro pode ser resolvido pela lista ao DP. Motor protegido por `CLAUDE.md:123`.
- **BO-[nome]-DESTRAVA — JA FAZ.** Pousada em 18/12, `app/docs/RELATO.md:16506`. Aviso cadastral por data na gaveta e A11 na lista, `app/folha/portas_retencao.py:372-389`, `app/folha/retrato_folha.py:1277-1284`, `app/escala/services/cadastro_realidade.py:644-695`.

Sondas detalhadas enviadas ao agente principal. Nenhuma medição atual executada.

## 01/01 09:01 · sessao 57c91ed52e4b · - · - · origem=Ronald (tmux)

- **E3-HASH-A2 — FATIA E2/O280.** A2 continua decidindo o status, sem integrar a impressão. Folga lançada após lavra `indefinida` pode deixar `escala_suspeita` quando deveria aparecer `folga`. O cron pula impressão igual até mudança de outro insumo. Caso produtivo [nao verificado], [nao medido]. Uma volta. Arquivo comum `app/ponto/services/cartorio.py:1657-1685`, `app/ponto/status_dia.py:145-148,178-185`, `app/docs/BACKLOG.md:1095`.
- **M2 — FECHAR.** Mutante ainda muda a versão inteira, mas golden testa diretamente o horizonte e a impressão do isento. Nenhum dano observado. `app/ponto/tests/test_e3_isento_na_impressao.py:52-56,78-101,239-248`.
- **M3 — JA FAZ.** Teste antigo substituído pelo selo de versões até a competência 10. `app/ponto/tests/test_e3_isento_na_impressao.py:103-107`.
- **M4 — FECHAR.** Quatro leitores crus restantes. A resposta atual equivale ao juiz, cuja fonte é a flag booleana. `app/ponto/services/cartorio.py:1010,1517,1545,2214`, `app/core/constants.py:13-18`, `app/colaboradores/models.py:296`.
- **M7 — FECHAR.** Exceção histórica é deliberada. Passado permanece foto até fato novo ou BACKFILL-UNICO. `app/docs/ADR/0003-celula-tres-naturezas.md:27-30`, `app/docs/CORTES.md:866`, `app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:576-581`.
- **M8 — FECHAR como obra independente.** Relavra desnecessária permanece possível: célula de outra competência atualiza marco do colaborador, pergunta fica stale, cron relavra mesmo veredito. Anexo, 02/11, uma pergunta p28416. Cron de cinco minutos, teto 500, só destinos vivos. `app/chamados/veredito_lavrado.py:151-233`, `app/chamados/management/commands/lavrar_perguntas_stale.py:51-90`, `app/docs/CRONS.md:27`.
- **E3-L02-PENDENTE — LISTA AO DP.** Status continua sem CXR, porém C12 lê a saída do motor lavrada em rotina diária desde 08/11. O caso de cadastro já chega à lista. Se for necessário integrar o status, fatia O280. `app/docs/LEIS.md:176`, `app/ponto/status_dia.py:115-165`, `app/ponto/services/cxr_na_lista.py:150-185`, `app/escala/services/cadastro_realidade.py:447-468`, `app/docs/CRONS.md:68`.

Sondas e referências de modelos encaminhadas ao agente principal. Nenhuma consulta executada, nenhuma alteração realizada.

## 01/01 09:01 · sessao ac27210cb9ff · - · - · origem=Ronald (tmux)

- **DST-2A** continua em `chamados/services/declaracao_texto.py:124` e `ponto/supra_juiz.py:360`. Limbo sem tipo vira `indefinido` no leitor e cala a declaração, embora C18 permita cobrar (`escala/services/leitor_celula.py:532-564`, `chamados/juizes.py:543-544`). O supra pode acusar parcial de célula `trabalha=False` com previsto positivo. Casos reais [nao verificado]. Declaração já incorporada à PIRÂMIDE em 23/12 (`app/docs/BACKLOG.md:1096`). **ESPERA PALAVRA**, `CORTES.md:4698,4705,5065`. Autoriza corrigir os dois leitores na fatia da obra dona?
- **E3-GRADE-SUBTIPO** vivo. Grade reduz subtipo a ausência (`escala/utils.py:1336-1356`), A2 define folga (`ponto/precedencia.py:78-79`) e status acusa ausência antes da guarda humana (`ponto/status_dia.py:141-149`). Repetir julgamento mantém a regra. Dona ESPINHA-E (`app/docs/GRADE-MESTRA.md:691`). Transportar faixa A2, preservar tipo financeiro; se mudar dinheiro, exige `!`. **FECHAR** independente sem caso medido, ou fatia da dona após medida. Teto proposto uma volta.
- **F1C4(1)** disparar e supra antigo :443 migraram (`disparar_perguntas_competencia.py:162-191`, `supra_juiz.py:575-579`), relatório principal usa D4 (`relatorios/furos.py:122-160`). Restam vigia `trabalha=True` (`vigia_de_hora.py:29`), textos/placar/passivo que achatam None (`dia_do_colab.py:136`, `relatorios/dia_da_frota.py:50`, `passivo_s84.py:96`). Registro de 20/12, 30 dias de um colaborador em 12 e 01, lista de cadastro (`BACKLOG.md:1088`), sonda original [nao verificado]. **LISTA AO DP** para esse limbo, demais divergências sem medida aguardam fatia da dona. Fila de vizinhos previstos e métricas de preenchimento possuem outra pergunta (`fila_por_causa.py:202-244`, `inteligencia/calculadores.py:11-23,52-56`, ADR0004:11-23).
- **F1C4(2) JA FAZ**, parcial cobra resto no C18 e supra (`juizes.py:516-544`, `supra_juiz.py:360,394-397`), residual DST acima.
- **F1C4(3) JA FAZ**, limbo cobra quando assinatura real; `cluster_espurio.py:23-39`, `detectar_intervalo_ausente.py:49-73`, testes `test_f1c4_3_emissores.py:132-155`. Cron alarme `config/crons.py:559,673,2204-2206`.
- **F1C4(4) JA FAZ**, testes de nascimento pergunta/Pauta DP `test_f1c4_3_emissores.py:201-218`, chamado cluster `test_varredura_cluster_evento.py:36-48`, vigia limbo `test_vigia_de_hora.py:184-207`. Registro sombra 23→1 chamado novo em 31/10 (`BACKLOG.md:1109`). Execução atual [nao verificado]. [nao verificado]

Sondas por `janela_fechamento(mes,ano,empresa)` (`ponto/janelas.py:66-69`) em `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim)).select_related('colaborador','colaborador__empresa')` (campos `escala/models.py:1978-1983,2077,2115`). Contar pares `(colaborador_id,data)` e IDs distintos:

- DST declaração: `J(c)!=(t!='trabalho' and not P(a))`, `a=c.ata or {}`, `t=a.get('tipo_dia') or ('trabalho' if c.trabalha else 'folga' if c.trabalha is False else 'indefinido')`, `J=dia_sem_trabalho`, `P=ausencia_parcial_cobra_o_resto`. Confirmar lâmpadas apagadas no leitor real, `declaracao_texto.py:91-148`.
- DST supra: `J(c)==(t=='trabalho' or (t=='ausencia' and bool(a.get('cobertura_parcial'))))`, refinar portão completo `supra_juiz.py:360-397`.
- E3: `ata__tipo_dia='ausencia',status_dia='ausencia'`, `f=fatos_do_dia(c.colaborador,c.data)`, `f['faixa']=='folga' and f['tipo_do_dia'] in ('folga_compensatoria','feriado_folga')` (`precedencia.py:274-289`).
- F1C4: `J(c)!=(not c.trabalha)` para textos/placar, intersectar com pares retornados por `passivo_s84.classificar()` para passivo (:62-105). Vigia `c.trabalha is not True and not J(c)`, confirmar por `marcos_vencidos` (`cartorio.py:937`). Intermitente `ata__sem_ancora=True`, vínculo vigente de ciclo intermitente, `_leitura_da_celula(c)` ou `furos_intervalo(c.colaborador,c.data,dias=1)`. Nascimento não tem medida retrospectiva específica [nao verificado].

## 01/01 09:01 · sessao c70df4c7cba2 · - · - · origem=Ronald (tmux)

- COL900 — **JA FAZ**. O103 fechada em 30/09 às 23:3x, com regeneração por dia, relavra e TXT idêntico da emp3. O105 guarda o saldo da emp2. Os 84 dias/7 pessoas eram uma medida histórica, posteriormente revista. `app/docs/BACKLOG.md:1445-1447`; `app/docs/RELATO-ARQUIVO.md:28738-28753`; `app/ponto/portas/celula.py:1489-1520`. Nova alteração de vínculo, célula ou exportada exige `!`.
- CDV R6 #4 e #5 — **LISTA AO DP**. Os dois diagnósticos ainda omitem códigos inválidos, mas a dona fechou em 13/12 com três colaboradores. A correspondência individual #4/#5 aos dois sítios está [nao verificado]. `app/colaboradores/services/cadastro.py:81-137`; `app/api/views_mensageria.py:1291-1302`; `app/docs/BACKLOG.md:2224`.
- CDV R6 #6 — **FECHAR**, absorvida em 18/12. Ainda existe chave crua ao copiloto, cinco ocorrências em outubro–dezembro, três cadastros destinados ao DP. Reabre com dez colaboradores. `mensageria/nucleo/ferramentas.py:1198-1204,1244-1252`; `app/docs/BACKLOG.md:2222`; `app/docs/RELATO.md:17010`.
- CDV R6 #7 — **FECHAR**, medida de zero colaboradores em 13/12. Ainda é possível a prévia prometer entrada para retenção cadastral, pela ausência de guarda do motivo. `app/folha/previa.py:123-129,181-184`; `app/docs/BACKLOG.md:2221`.

Sondas exatas encaminhadas ao agente principal. Medidas de 12/2026 e 01/2027 [nao verificado]. Nenhuma escrita ou teste executado. [nao verificado]

## 01/01 09:01 · sessao 47e696faced6 · - · - · origem=Ronald (tmux)

- **COPIAR-TIPO-PERDE-HORARIO — FECHAR.** Erro presente em `app/escala/services/cadastro_tipo.py:508-530`; a cópia completa existe em `:538-562`. Em 12/12, 11 cópias e zero colaboradores com perda provada. A dona TIPOESCALA-SEM-TRILHA também foi fechada. `app/docs/BACKLOG.md:837,882`.
- **LISTA-DE-QUARENTENA — FATIA DE QUARENTENA-DO-COLAB.** A lista depende do juiz e da entidade ainda ausentes. A tela atual consulta arquivamento por chamado. `app/chamados/views_arquivar.py:174-209`. Corte vigente `app/docs/CORTES.md:852,856`. Pergunta pendente sobre 16 versus 15 janelas registrada em `app/docs/RELATO-ARQUIVO.md:46482`.
- **E4-CAL-DIA-COM-FIM-LE-A-FOLHA — JA FAZ.** Calendário lê D4, que distingue trabalho encerrado sem certidão de falta decidida. `app/colaboradores/services/calendario.py:857-868`, `app/ponto/status_dia.py:329-340`. Pouso registrado em 03/11. `app/docs/RELATO-ARQUIVO.md:48021`.
- **E4-CALENDARIO-QUEM-PUBLICA-EH-TRABALHO — JA FAZ.** O predicado lê o status oficial. O campo `eh_trabalho` perdeu seu leitor. `app/colaboradores/services/calendario.py:93-111,912-914`. Medição de 03/11 de 3.041 para 4.453 ofertas, aceita pelo Ronald. `app/docs/RELATO-ARQUIVO.md:48021,48033`.

Sondas, modelos, exemplos e dependências encaminhados ao agente principal. Nenhuma obra independente indicada por esses quatro itens.

_2852 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
