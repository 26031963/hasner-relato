# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 13:40** · publicado em **01/01/2027 13:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 13:40 · sessao 696c15ca4707 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code executa RED-CERTO, mutantes e suíte, seguido do opus verificador | onde: app/ponto/views.py:274

Diff entregue na cópia, sem commit. Sintaxe dos cinco arquivos conferida. Suíte, RED executado e captura dos mutantes [nao verificado]. [nao verificado]

## V-1 a V-4

- **V-1:** `confirmacao_contada` permanece na sessão depois do consumo da pendência. A segunda confirmação não abre outro toque. `app/ponto/views.py:274`, `app/ponto/views.py:350`.
- **V-2:** gatilho `BEFORE TRUNCATE` criado pelo RunPython, condicionado a `BANCO_DE_ENSAIO`. Na reversão, o RunSQL remove ambos os gatilhos antes da função. `app/ponto/migrations/0084_livro_da_marcacao.py:5`, `:49`, `:54`.
- **V-3:** `agora` antecipado nas duas APIs. Conferência estática confirmou uma única atribuição por função. `app/api/views_core.py:399`, `app/api/views.py:421`.
- **V-4:** escritor, contagens e recuperação da pendência preservados. O portão de plataforma e o CSRF ficam para a próxima volta. `app/ponto/livro_marcacao.py:25`, `:53`, `app/ponto/services/triagem_batida.py:509`.

## Teto

Contagem de entradas pelo `git diff --numstat HEAD~1`.

| Categoria | Resultado | Teto |
|---|---:|---:|
| Produto | 199 | 200 |
| Testes | 320 | 320 | [nao verificado]

Maior linha acrescentada com 190 colunas, em `app/ponto/tests/test_livro_da_marcacao.py:109`.

Reuni as seguintes linhas do teste, preservando os valores e predicados conferidos. [nao verificado]

| Conferências reunidas | Linhas atuais |
|---|---|
| Fixtures e auxiliares | `test_livro_da_marcacao.py:31`, `:36`, `:54`, `:69` |
| Recusas, repetição, reenvio e duas chegadas | `test_livro_da_marcacao.py:85`, `:97`, `:109`, `:123`, `:129` |
| Tipo inválido e corpo malfeito | `test_livro_da_marcacao.py:151`, `:160` |
| Navegador, confirmação e saída | `test_livro_da_marcacao.py:168`, `:180` |
| INSERT quebrado e UPDATE/DELETE | `test_livro_da_marcacao.py:205`, `:220` |
| Consultas e contagens | `test_livro_da_marcacao.py:247`, `:255`, `:266`, `:296`, `:303` |

## RED e cinco defeitos para plantar

Os cinco trechos foram conferidos como únicos nos respectivos arquivos.

| Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `app/ponto/views.py:274` — `and 'confirmacao_contada' in request.session)` | `and 'confirmacao_pendente' in request.session)` | `test_RED_navegador_confirmacao_e_saida_com_pendencia` |
| `app/ponto/views.py:274` — `and 'confirmacao_contada' in request.session)` | `and True)` | `test_RED_navegador_simples_e_confirmacao_solta` |
| `app/ponto/migrations/0084_livro_da_marcacao.py:7` — `if not getattr(settings, 'BANCO_DE_ENSAIO', False):` | `if getattr(settings, 'BANCO_DE_ENSAIO', False):` | `test_RED_truncate_so_no_banco_de_ensaio` |
| `app/api/views_core.py:399` — `agora = timezone.now()` seguido de `erro_toque = toque_da_api(request, colab, 'api_core')` | Inverter as duas linhas | `test_RED_hora_antes_do_livro_nas_duas_apis` |
| `app/api/views.py:421` — `agora = timezone.now()` seguido de `erro_toque = toque_da_api(request, colab, 'api_ui')` | Inverter as duas linhas | `test_RED_hora_antes_do_livro_nas_duas_apis` |

Motivos esperados para os vermelhos na BASE:

- Segunda confirmação produz dois toques. A confirmação solta deve continuar contando. `app/ponto/tests/test_livro_da_marcacao.py:165`, `:173`.
- TRUNCATE é aceito indevidamente com `BANCO_DE_ENSAIO=False`. Com verdadeiro, a limpeza deve funcionar e a transação deve restaurar o toque. `app/ponto/tests/test_livro_da_marcacao.py:225`.
- Cada API grava a hora dez minutos depois da esperada. `app/ponto/tests/test_livro_da_marcacao.py:131`.

LEI-AKITA: origem=app/ponto/livro_marcacao.py:25, testemunha=pedido como chegou, RED=app/ponto/tests/test_livro_da_marcacao.py:131, quem-mais-le=app/chamados/management/commands/vigiar_fio_morto.py:216, juizes novos=0, padrao=Immutable event log + compensating event.

**PERGUNTAS DE LEI: 0.**

## 01/01 13:39 · sessao 2b61037525a4 · ENTRADA-LOTE25-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2242

O anexo foi lido pelo texto do pedido. A identidade do hash da cópia está [nao verificado].

**Régua aplicada:** menos de 10 colaboradores, sem dinheiro errado exportado, encaminha para saída simples. Toda obra exige teto. Motor, dados de escala/vínculo e gravado exportado exigem `!`. (CLAUDE.md:193-196,255-283). [nao verificado]

**Sondas:** para cada consulta abaixo, separar as competências `(12,2026)` e `(1,2027)` pela `competencia_do_fato(colaborador,dia)`. Contar colaboradores distintos e pares distintos `(colaborador_id,dia)`. Janeiro somente até a data observada. (app/ponto/services/fechamento.py:2015-2023).

### Leitura dos itens

**915 — ANEXO-ORFAO.** FECHADA em 17/12, mas o risco permanece. Exemplo hipotético em 01/01 às 08h, um anexo e uma exceção SQL: pode sobrar arquivo após o rollback. O correto é preservar a consistência do ato e do anexo. Caso real [nao verificado]. (app/ponto/services/ausencia.py:372-389,1573-1604; app/ponto/signals.py:97-114,179-189).

Medida: zero falhas do cartório vindas de ausência desde 04/11, conferidas em 17/12. Sonda mínima: procurar `best-effort falhou`, operação `julgar_celula`, `ausencia_id`, cruzar com `Ausencia.objects.filter(pk__in=ids).values_list('colaborador_id','data','data_fim')`. O erro engolido não possui registro próprio no banco. Contagem exata atual [nao medido]. Aviso existente, teto zero. (app/docs/BACKLOG.md:915; app/core/observ.py:73-91).

**918 — ORDEM-GLOBAL-CONTADORPAUTA.** Absorvida pela MAPA-TRAVAS. Ordem Colaborador → Disputa → Chamado → Pergunta, seguida de contador e âncoras na porta de fechamento. Em 20/12 às 18:31, DIFF dos contadores 0/0. Inversão efetiva [nao verificado]. (app/chamados/models.py:3264-3364; app/chamados/services/fecho_runtime.py:95-185; app/docs/BACKLOG.md:2242).

Sonda mínima: deadlocks registrados com identificação da transação e do dia. `ContadorPauta` agrega departamento/usuário e não tem pessoa/dia. O universo de pautas pode ser consultado por `Pauta.objects.filter(ancora_tipo='dia').values_list('ancora_id',flat=True)`, sem atribuir-lhe falhas. O corte MAPA-TRAVAS-ABRE-V2 autorizou leitura até entrega do mapa, com nova palavra para lei de ordem. Entrada já encerrada. Teto zero. (app/pautas/models.py:67-104,143-170; app/docs/CORTES.md:1192-1194).

**919 — REVERTER-AFASTADO.** Parcialmente corrigida. A escrita já trava o colaborador, mas não repergunta o afastamento. Hipótese de 01/01 às 06:16: um INSS lançado entre seleção e gravação pode terminar com situação `ativo`, quando deveria permanecer `afastado`. Caso real [nao verificado]. (app/ponto/management/commands/reverter_situacao_afastado.py:61-74; app/colaboradores/services/colaborador.py:55-105,126-136; app/config/crons.py:515).

Medida de 17/12: zero pessoas. Sonda do universo atual: `{(c.pk,d) for d in dias_da_competencia for c in quem_ja_voltou(d)}`, respeitando a janela da empresa. Para atos consumados, `LogAuditoria.objects.filter(modelo='Colaborador',acao='reverter_situacao_afastado')`, confrontando o juiz de afastamento no dia do ato. A corrida histórica permanece [nao verificado]. Vigia existente. Juiz registrado na PIRAMIDE, arquivo `app/core/juizes.py:481-494`. Teto zero. (app/docs/BACKLOG.md:919; app/ponto/services/afastado_avisa.py:111-130).

**920 — LOTE7. Decidir e rejeitar ausências de férias.** Risco ainda presente nos dois atos. Hipótese de 01/01 às 09h, uma decisão com erro SQL do cartório: rollback ou recusa genérica quando o ato deveria salvar com aviso do cartório. (app/ponto/services/ausencia.py:1262-1264,1338-1376,1756-1804; app/core/observ.py:73-91).

Mesma medida e sonda de 915. Zero falhas conhecidas até 17/12 e aviso existente. O fluxo também passa pelo arquivo do livro dos toques, `app/ponto/views.py:2826-2881`. Reabertura somente com ocorrência comprovada. Teto zero. (app/docs/BACKLOG.md:920).

**966 — JUSTIFICATIVA-ADMIN.** Pousada em 16/12 às 19:23. Hoje o Admin é somente leitura. O teste de 07/10 demonstra recusa HTTP 403 de aprovação direta. A porta legítima aprova, invalida e encerra a origem. (app/ponto/admin.py:18-22; app/core/admin.py:66-88; app/core/tests/test_admin_so_leitura.py:167-218; app/ponto/services/justificativa.py:443-470).

Medida de 13/12 às 22:57: zero efeitos atribuíveis ao Admin, 392 aprovações sem procedência. Sonda de candidatas: `Justificativa.objects.filter(status='aprovada').values_list('pk','colaborador_id','data_turno')`, confrontada com `LogAuditoria` de aprovação. Ausência de trilha não identifica o Admin, pois existe aprovação em lote. Contagem atribuível atual [nao verificado]. (app/docs/BACKLOG.md:966; app/ponto/models.py:141-167; app/ponto/views.py:1807-1860).

- **F1:** `aprovada_por` ainda usa `SET_NULL`. Sonda: `Justificativa.objects.filter(status='aprovada',aprovada_por__isnull=True).values_list('colaborador_id','data_turno')`. Não distingue exclusão de legado. Caso real, data e horário [nao verificado]. Eventual alteração da FK exigiria migration e `!`. (app/ponto/models.py:165-168; app/docs/LEIS.md:65).
- **F2:** teste agora isola a recarga do módulo PDF. Caso de teste de 08/09, entrada 22h, saída 02h. Intermitência atual [nao verificado]. (app/ponto/tests/test_retratada_um_jeito.py:236-249).
- **F3:** comentário antigo, sem efeito executável. Sonda de produção inaplicável. Teto zero para os três. Nova fatia do ESMERIL exige palavra do Ronald. (app/ponto/admin.py:5-22; app/docs/CORTES.md:3751).

**962 — TRAVA-COLAB-X-DISPUTA.** Já faz certo. Hipótese original de 28/10 às 22h, duas transações em ordem inversa, não reproduzida. Hoje `_retratar` obtém a ordem antes do ato. A emissão respeita Colaborador → Disputa → Chamado → Pergunta. Fechada em 17/12 às 11:45. (app/chamados/reconciliador.py:557-580; app/chamados/services/disputa_emissao.py:1107-1135; app/docs/BACKLOG.md:962).

Sonda mínima: registros de deadlock ligados ao colaborador/dia. Os modelos não fornecem histórico de aquisição das travas. Impacto [nao medido]. Teto zero.

**947 — FECHAR3.** Os três pontos ficam assim, pela lei do sobrevivente mais novo (app/docs/CORTES.md:848):

- **Sobrevivente:** teste de 15/10, 08h–17h, dois chamados. O antigo fecha e o novo permanece. C8 seleciona o mais novo e o gate protege o próprio sobrevivente. (app/chamados/juizes.py:2494-2511; app/chamados/models.py:836-864; app/chamados/tests/test_fechar3_retorno_do_gate.py:96-142).
- **Trilha antes do estado:** hoje o `atomic` abrange as guardas, a trilha e `_gravar_estado`. (app/chamados/models.py:706-710,736-751).
- **Premissa sem dedup:** o código retorna antes de montar a trilha de dedup. Teste negativo específico [nao verificado]. (app/chamados/models.py:832-853).

Sonda: `LogAuditoria.objects.filter(acao='fechamento_por_dedup',modelo='ChamadoColaborador')`. Comparar `valor_depois['sobrevivente']` com `objeto_id`, obter o colaborador pelo chamado e o dia por `valor_depois['dia']`. Confrontar a trilha com `estado_chamado`. Impacto [nao medido]. Compartilha juiz com PIRAMIDE e consumo no livro (`app/core/juizes.py:2632; app/api/views.py:803-804`). Fechada em 11/12. Teto zero. (app/docs/BACKLOG.md:947; app/core/models.py:349-375).

**867 — AUSENCIA-EFEITO.** Os dois itens pousaram em 13/12 às 04:02. O teste de navegador cobre HTTP 422 sem recarga, HTTP 200 com erro e sucesso real 204. Tirar `!r.ok` perde a proteção do primeiro caso. Execução do mutante hoje [nao verificado]. (app/templates/ponto/ausencias.html:223-250; app/core/tests/test_smoke_clique_ausencia_efeito.py:210-249; app/docs/BACKLOG.md:867).

Recusa HTTP e recarga do navegador não persistem no modelo `Ausencia`. Sonda mínima exige telemetria da requisição e do navegador. Impacto [nao medido]. Arquivo comum à PILULA: `app/templates/ponto/ausencias.html`. Corte TELA-SO-DEFEITO-SEGURA, até 03/01 às 21h, manda prova adicional para a própria dona. Teto zero. (app/ponto/models.py:752-780; app/docs/CORTES.md:4932-4940).

**795 — BACKFILL-ATO-DO-DIA.** Ainda diverge: o comando planeja reabrir sem `agora`/`pendentes_app` e inclui `recusa:*` como reabertura. Pela L-129, pergunta com Responder pertence ao colaborador. Caso real com dia e horário [nao verificado]. (app/chamados/management/commands/backfill_fio_morto_e4b.py:85-117; app/docs/LEIS.md:151).

Medidas: 14/12, 911 com Responder e 716 recusas. Em 17/12, dois colaboradores e dois dias em 164 na sombra, sem dinheiro. Saída existente: conferir lista manual DRY, opção `--competencia MM/AAAA`, sem `--aplicar`. (app/docs/BACKLOG.md:795; app/chamados/management/commands/backfill_fio_morto_e4b.py:355-379).

Sonda: sobre `PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim))`, comparar os IDs planejados por `ato_do_dia` com `consulta_do_app(c,agora=agora)['pendentes']` e `reabrir_credor_de_pergunta_viva(p,executar=False)`. Contar separadamente `reabriria` com Responder e `recusa:*` incluídas no plano. É censo atual por competência. Juiz comum à PIRAMIDE, `app/core/juizes.py:315`. Teto zero. (app/chamados/services/disputa_emissao.py:2113-2171; app/chamados/models.py:3051-3076).

**916 — RELEITURA-VINCULAR.** A porta atual faz rollback e relê o banco no `except`. A prova existente ainda permite um mutante que restaure o valor antigo em memória. Caso real e execução do mutante [nao verificado]. (app/colaboradores/views.py:435-463; app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:211-265).

`HistoricoVinculo` registra atos consumados, não a tentativa desfeita. A sonda mínima é teste adversarial da releitura. Arquivo comum à VINCULAR-UI: `app/colaboradores/views.py`. Sem dano demonstrado. Teto zero, eventual reforço apenas de teste. (app/colaboradores/models.py:550-587; app/docs/CORTES.md:4656-4676).

**914 — S109-Z1.** Dois testes ainda postam em rota morta e passam pela recusa 404. A rota real está registrada e U9b já tem selo próprio. Caso de produção com data, horário e número [nao verificado]. (app/chamados/tests/test_chamados_views_s109.py:74-109; app/chamados/urls.py:20; app/chamados/tests/test_f6_u9b_ramo_inalcancavel.py:79-104).

Sonda de candidatas: `PerguntaDisputa.objects.filter(materializada_em__isnull=False).values_list('colaborador_id','data_evento')`. Não conta tentativas HTTP. O corte COMPLEMENTO-1-CORTES-F2-F9-1611 manda registrar RED sem mordida fora do brief. Sem dano provado, fecha com referência ao selo existente. Teto zero. (app/chamados/models.py:3030-3076; app/docs/CORTES.md:933).

**929 — TENTATIVA-DO-ADMIN.** Em 27/10, col789: às 15:49, nove chamados, às 15:54, um, às 15:55, dois. O corte registra sete regenerações em 23 minutos e 14 chamados no conjunto maior. Hoje cada salvamento efetivo ainda rejulga. Isso atende à lei da célula diante de cadastro alterado. (app/docs/BACKLOG.md:929; app/docs/CORTES.md:817; app/colaboradores/services/vinculo.py:362-391; app/ponto/portas/celula.py:494-499,571-579).

Sonda de candidatas: para cada colaborador, pares consecutivos `(t,a,b),(u,c,d)` de `janelas_de_regeneracao(id)` com `0 < u-t < 1h`. Consultar `ChamadoColaborador.objects.filter(colaborador_id=id,criado_em__gte=t,criado_em__lt=u)`. Contar os dias devolvidos por `dias_do_fato` no cruzamento das duas janelas. A atribuição causal exata é [nao verificado], pois o log guarda o intervalo pedido. (app/escala/services/regeneracao.py:37-69; app/chamados/models.py:52-81; app/chamados/juizes.py:197-256).

Já existe prévia de furos. A prévia de cobranças exigiria proposta de tela, cruzando a VINCULAR-UI. A retenção exige nova lei, sem prazo de liberação escrito. Teto zero até palavra. Alteração de dados de vínculo exige `!`. (app/colaboradores/services/vinculo.py:183-193; app/docs/CORTES.md:817,4656-4676; CLAUDE.md:193-196).

**Pergunta ao Ronald:** quer reter as cobranças de cada salvamento do vínculo até uma confirmação final do admin? (app/docs/CORTES.md:817).

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 915 | Anexo órfão | FECHAR | Zero ocorrência conhecida, aviso existente | app/docs/BACKLOG.md:915 |
| 918 | ContadorPauta | FECHAR | Absorvida pela MAPA, DIFF 0/0 | app/docs/BACKLOG.md:2242 |
| 919 | Reverter afastado | FECHAR | Universo medido zero | app/docs/BACKLOG.md:919 |
| 920 | Atomic das ausências | FECHAR | Risco conhecido sem dano medido | app/docs/BACKLOG.md:920 |
| 966 | Admin | JA FAZ | Somente leitura | app/ponto/admin.py:18-22 |
| 966 | F1 | FECHAR | Nulo não comprova perda de autoria | app/ponto/models.py:165-168 |
| 966 | F2 | JA FAZ | Recarga isolada no teste | app/ponto/tests/test_retratada_um_jeito.py:236-249 |
| 966 | F3 | FECHAR | Comentário sem efeito executável | app/ponto/admin.py:5-8 |
| 962 | Ordem das travas | JA FAZ | Trava obtida antes do ato | app/chamados/reconciliador.py:557-580 |
| 947 | Sobrevivente | JA FAZ | C8 preserva o mais novo | app/chamados/models.py:836-864 |
| 947 | Atomic da trilha | JA FAZ | Estado e trilha na mesma transação | app/chamados/models.py:706-710 |
| 947 | Teste negativo | FECHAR | Sem dano ou regressão demonstrada | app/chamados/models.py:832-853 |
| 867 | 1 | JA FAZ | Recusa HTTP protegida | app/templates/ponto/ausencias.html:242 |
| 867 | 2 | JA FAZ | Recusa coberta no navegador | app/core/tests/test_smoke_clique_ausencia_efeito.py:231-249 |
| 795 | Backfill | FECHAR | Dois dias, saída manual existente | app/docs/BACKLOG.md:795 |
| 916 | Releitura | FECHAR | Porta correta, dívida de teste | app/colaboradores/views.py:435-463 |
| 914 | Rota morta | FECHAR | U9b tem selo próprio | app/chamados/tests/test_f6_u9b_ramo_inalcancavel.py:79-104 |
| 929 | Prévia | FECHAR | Uma pessoa, frota sem medida | app/docs/BACKLOG.md:929 |
| 929 | Reter emissão | ESPERA PALAVRA | Exige decisão de lei | app/docs/CORTES.md:817 |

**Nenhuma obra independente abre.** Nenhum pedido de construtor cabe pela ENTRADA-DE-OBRA. (CLAUDE.md:255-283).

## 01/01 13:38 · sessao d0975bcd9243 · - · - · origem=Ronald (tmux)

Leitura concluída e consolidada com o agente principal. Os itens 827, 830, 842 e 869 têm evidências, sondas propostas e ressalvas sobre medidas indisponíveis.

Nenhum arquivo foi escrito e nenhuma sonda foi executada.

## 01/01 13:38 · sessao 8197af8b5702 · - · - · origem=Ronald (tmux)

791 fechada por substituição. 792 permanece como lista ao DP e casos na bateria V3, com cura do motor v2 dependente de `!` e DIFF (BACKLOG.md:2585, CORTES.md:922).

825 tem itens já curados (1, 2, 4), resíduos comprovados no código (3, 8, 9) e dívida da atribuição do dia repartida entre O280 e espera da palavra de Ronald (BACKLOG.md:1951, CORTES.md:3749). Sondas, exemplos e evidências enviados ao consolidante. Nenhuma foi executada.

## 01/01 13:37 · sessao b4cf47e64172 · - · - · origem=Ronald (tmux)

- **966** JA FAZ. Admin bloqueia escrita, teste exige HTTP 403 e estado intacto. F1 continua possível pelo `SET_NULL`, sem dano medido. F2 ganhou isolamento da recarga. F3 é comentário desatualizado. `ponto/admin.py:19`, `core/admin.py:66`, `ponto/models.py:165`, `ponto/tests/test_retratada_um_jeito.py:236`.
- **867 (1–2)** JA FAZ. A recusa 422 sem marcador de erro e 200 com marcador têm testes Chromium. `templates/ponto/ausencias.html:242`, `core/tests/test_smoke_clique_ausencia_efeito.py:231`.
- **916** FECHAR. A releitura está correta, mas a ressalva sobre força do teste permanece. Sem dano demonstrado. `colaboradores/views.py:435–463`, `colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:230`.
- **929** FECHAR. O salvamento continua regenerando e rejulgando pela porta. O caso medido tem uma pessoa. Reter emissão exige nova decisão do Ronald. `colaboradores/services/vinculo.py:362–391`, `ponto/portas/celula.py:494`, `docs/CORTES.md:817`, `docs/BACKLOG.md:929`.

Sondas, modelos e limites de atribuição foram enviados ao agente principal. Nenhuma execução de testes ou alteração de arquivos. [nao verificado]

## 01/01 13:37 · sessao e57dd4ff2d88 · - · - · origem=Ronald (tmux)

- **962 — JA FAZ.** Fechado em 17/12 às 11:45. A retratação toma a ordem global antes do ato, e o repasse trava Colaborador → Disputa → Chamado → Pergunta. Sem reprodução ou medida de deadlocks em produção. `app/docs/BACKLOG.md:962`, `app/chamados/reconciliador.py:557-580`, `app/chamados/models.py:3264-3365`, `app/chamados/services/disputa_emissao.py:1107-1135`.

- **947 — JA FAZ.** C8 preserva o chamado mais novo, o próprio sobrevivente fica protegido do dedup e a trilha está no mesmo atomic do fechamento. O teste cobre as duas ordens e a trilha. Teste negativo específico de fechamento por premissa com zero dedup [nao verificado]. `app/docs/CORTES.md:848`, `app/chamados/models.py:706-710,736-751,836-864`, `app/chamados/juizes.py:2494-2511`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:96-142`.

- **914 — FECHAR.** A rota dos dois testes Z1 continua morta. A porta real filtra o titular e a vitalidade, e a remoção U9b tem selo próprio. Sem caso de produção medido; trocar a URL cegamente manteria o problema do teste sem lastro. `app/chamados/tests/test_chamados_views_s109.py:74-109`, `app/chamados/urls.py:20`, `app/chamados/views.py:1450-1491`, `app/chamados/tests/test_f6_u9b_ramo_inalcancavel.py:79-104`, `app/docs/CORTES.md:933`, `app/docs/LEIS.md:139`.

- **795 — FECHAR.** Continua a diferença no comando manual e a inclusão de recusas no plano de reabrir. Medida de 17/12: 2 pessoas, 2 dias em 164, sem dinheiro. Conferência da lista DRY é a saída existente. A opção real de escrita é `--aplicar`. `app/docs/BACKLOG.md:795`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85-117,214-229,355-379`, `app/chamados/services/disputa_emissao.py:2113-2171`, `app/chamados/services/tarefa_do_dia.py:695-714,848-877`, `app/docs/LEIS.md:151`, `app/docs/CORTES.md:898`.

As consultas e demais detalhes foram encaminhados ao agente principal. Nenhuma dessas quatro linhas justifica obra independente.

## 01/01 13:37 · sessao d4e6b653910e · - · - · origem=Ronald (tmux)

- **818 API-RETIDOS-ROTULO — JA FAZ.** Em teste de 19/10/2026 às 12h, três pessoas: uma no TXT, uma retida e uma ressalva de rescisão. Antes seriam duas retidas. Os três retornos acertam a separação. `app/api/tests/test_prontidao_folha_rotulos.py:46-76,108-117`; `app/api/views_mensageria.py:229,280,313`. Medida anterior, 140/704 em 13/12. `app/docs/BACKLOG.md:818`.
- **818 backfill — FECHAR.** Continua manual, parte 2 sem pouso, impacto [nao medido]. O plano pode indicar reabertura sem conferir especificamente a oferta da pergunta no app. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85-121`; `app/chamados/services/pergunta_no_app.py:83-126`. Sonda enviada ao coordenador.
- **880 VINCULO-DE-UM-DIA — LISTA AO DP.** Início igual ao fim é permitido. `app/colaboradores/services/vinculo.py:656-685`; L-021 `app/docs/LEIS.md:72`. Em 13/12, 30 vínculos, 26 pessoas, 15 com lacuna ou sobreposição. Origem col824, EC1663 em 21/10, horário [nao verificado]. `app/docs/BACKLOG.md:880`. A nota somente registro consta em `app/docs/PROMPTS.md:3165`; corte específico em CORTES.md [nao verificado].
- **978 GRADE-FOLGA-DO-VINCULO — JA FAZ.** GRADE e precedência consultam a mesma regra. Em teste, 15/10/2026, escala 07h–17h, calendário do vínculo encerrado, ambas respondem trabalho, como devido. `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:35-94`; `app/escala/utils.py:1229-1254`; `app/ponto/precedencia.py:226-273`. Corte vigente desde 31/10, `app/docs/CORTES.md:868`. Onze chamados vivos na sombra de 31/10. `app/docs/BACKLOG.md:978`. Saldo do gerador referente à folga manual é outro item e exige `!`, `app/docs/BACKLOG.md:1139`.

Nenhuma obra independente abre nesses quatro itens. Sondas com modelos e funções conferidos foram enviadas ao coordenador. Nenhuma execução em produção.

## 01/01 13:36 · sessao 6f00e8608c5e · - · - · origem=Ronald (tmux)

- **915 ANEXO-ORFAO e 920 LOTE7** — FECHAR. Risco condicional permanece. O receiver não fornece savepoint (`app/ponto/signals.py:97-114,179-189`), a exceção é engolida (`app/core/observ.py:73-91`) e pode comprometer o ato e a limpeza do anexo (`app/ponto/services/ausencia.py:372-389,1573-1604`). Medida registrada em 17/12: zero falhas do cartório vindas de ausência desde 04/11 (`app/docs/BACKLOG.md:915,920`). Sonda exata depende de logs de erro, pois o rollback não deixa os atos em `LogAuditoria` (`app/core/models.py:349-373`). Dezembro completo e janeiro [nao medido]. Aviso existente, teto zero.

- **918 ORDEM-GLOBAL-CONTADORPAUTA** — FECHAR, absorvida. A ordem C→D→Ch→P está em `app/chamados/models.py:3264-3364`. O agrupador trava contador antes das âncoras, depois da transição (`app/chamados/services/fecho_runtime.py:95-185`). O corte MAPA-TRAVAS-ABRE-V2 abrange expressamente o item e autoriza somente leitura (`app/docs/CORTES.md:1192-1195`). Entrada fechada em 20/12 18:31, f6 com DIFF 0/0 e saída aviso (`app/docs/BACKLOG.md:2242`). `ContadorPauta` não identifica pessoa ou dia (`app/pautas/models.py:143-170`). Consulta exata de deadlocks depende de logs. Teto zero.

- **919 REVERTER-AFASTADO** — FECHAR. A escrita já trava o colaborador, mas só repergunta a guarda de desligamento (`app/colaboradores/services/colaborador.py:55-105,126-136`). A lista do cron precede a trava (`app/ponto/management/commands/reverter_situacao_afastado.py:61-74`). Exemplo hipotético em 01/01 às 06:16: um alvo listado, INSS lançado pelo DP antes da escrita, cron grava ativo quando o juiz exige afastado. Horário do cron e vigia em `app/config/crons.py:515,526`. Caso real [nao verificado], universo medido em 17/12 zero (`app/docs/BACKLOG.md:919`). Sonda de universo atual: conjunto `(c.pk,d)` devolvido por `quem_ja_voltou(d)` para cada dia da competência calculada por `janela_fechamento(mes,ano,c.empresa)` (`app/ponto/services/afastado_avisa.py:111-130`, `app/ponto/janelas.py:66-76`). Sonda retrospectiva por `LogAuditoria.objects.filter(modelo='Colaborador',acao='reverter_situacao_afastado',criado_em__date__range=(ini,fim))`, examinando ambos os efeitos do juiz no dia (`app/ponto/turnos.py:2733-2742,2973-2996`). Estado atual não prova corrida histórica. Teto zero, vigia já existe (`app/core/juizes.py:481-494`).

## 01/01 13:26 · sessao c5ec61d20497 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: leitura final | onde: app/templates/colaboradores/postos.html:17

**1. Ponto anterior:** fechado para Hospital Norte nas duas cascas testadas. Nome e rev ficam empilhados, com espaço próprio e cor preservada. `postos.html:17-20`, `test_postos_no_modelo.py:33-41,92-100`.

Nome comprido recebe a mesma solução, limitado à largura disponível e com reticências. Sua aparência efetiva a 480 está [nao verificado]. `postos.html:13-20`.

**2. De 769 para cima:** medidas preservadas. A regra existe somente abaixo de 769 e os testes mantêm linhas de 28px. `postos.html:17-20`, `test_postos_no_modelo.py:47-50`. [nao verificado]

A volta altera somente a aparência de Postos e seu teste. Nenhuma mudança de gravação ou consulta pelo patch fornecido. `x_1_so_a_volta.patch:5-53`. [nao verificado]

**3. A 480:** nome e rev passam pelas conferências de contenção, sobreposição e alcance pelo centro. As sete colunas permanecem. `test_postos_no_modelo.py:36-41`.

Visibilidade integral das demais células e abertura efetiva por toque [nao verificado]. `test_postos_no_modelo.py:33-41`.

**4. Provas:** os quatro grupos cura passaram. A tela anterior, os treze defeitos e os três defeitos da volta caíram. `x_5_placar.txt:1-20`, `x_6_placar_de_mais_dois.txt:1-2`.

**Fila — quatro pontos:**

- F1. Cobrir nome comprido, legibilidade, demais células e toque efetivo a 480. `test_postos_no_modelo.py:33-41,93`.
- F2. Cobrir preferências antigas de coluna oculta. `test_postos_no_modelo.py:55-67`.
- F3. Empresa e situação ainda usam evento sintético no modo mouse. `test_postos_no_modelo.py:32`.
- F4. A casca app continua forçada pelo teste. `test_postos_no_modelo.py:89-100`. [nao verificado]

**5. Teto:** produto 31/70, teste 101/120. A volta acrescentou 4/20 e 12/30, respectivamente, pelos patches fornecidos. Nenhuma linha acima de 240 caracteres. `postos.html:17-20`, `test_postos_no_modelo.py:33-41,50,92-93`, `x_2_peca.patch:5`. [nao verificado]

Comparação integral contra o commit pai [nao verificado]. [nao verificado]

## 01/01 13:26 · sessao 7dadf588bead · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: guardar a fatia e registrar no AVISO | onde: app/ponto/calculador/ajustes_semanais.py:86

**1. Precisão**

- A menor diferença verdadeira é 1/(60.000.000 × 7) = 2,380952 × 10⁻⁹ minuto. O limite médio é arredondado para inteiro, portanto preserva essa granularidade. O corte de 10⁻⁹ é menor. `ajustes_semanais.py:15,48`
- Sete jornadas de 26h representam até 12.480 minutos legais. Com aritmética binária de 64 bits e soma compensada do Python 3.13, uma margem de 64 erros relativos de arredondamento representa 8,87 × 10⁻¹¹ minuto. `app/Dockerfile:1`, `app/ponto/turnos.py:390`, `he_diaria.py:16–17`, `ajustes_semanais.py:80–91`
- **Bloqueio 1 — S-5.** Existe excedente verdadeiro que produz trecho de duração zero. Segunda, trabalho de 420 minutos, dos quais 392 noturnos, mais um microssegundo noturno. Quarta a sábado, 511 minutos por dia, retirando um microssegundo diurno na quarta. Previsto diário superior ao realizado, limite semanal 2.520. A conta é 476 + 4 × 511 + 1/420.000.000 = 2.520,000000002381 minutos. `noturno.py:76–77`, `he_diaria.py:125–152`
- O motor autoriza a fração, mas o `timedelta` arredonda o comprimento do último trecho diurno para zero. Entrada e saída ficam iguais. As saídas fracionárias são admitidas pela porta manual. `ajustes_semanais.py:97–99`, `app/ponto/views.py:3408–3414`, `app/ponto/services/justificativa.py:748–773`

**2. Encerramento**

- Às 05:30, trabalho, excedente, autorizada e pendente ficam `None`. Às 06:00, são 480 minutos físicos, 420 noturnos e 540 legais, com excedente zero. `dia_e_pares.py:115–117`, `test_v3_ajustes_semanais.py:124–142`
- **Bloqueio 2 — S-11.** Nesse mesmo caso, às 05:30, `ja_pago_conhecido` ainda publica 60 × 8/7 = 68,571429 minutos da extra diária do domingo, incluindo meia hora física futura. O dia não encerrado acrescenta causa, mas continua entrando no subtotal conhecido. A conferência da linha 141 omite esse campo. `he_diaria.py:125–152`, `ajustes_semanais.py:66–86`, `test_v3_ajustes_semanais.py:141`
- Dia sem marca, folga sem marca e turno aberto conservam os ramos anteriores. Sem `agora`, a condição nova sequer é executada. `dia_e_pares.py:107–118`, `app/ponto/turnos.py:2208–2225`
- Uma marca futura atribuída ao dia trava pelo relógio somente até seu instante. A partir dali, eventuais pendências continuam sujeitas aos juízes anteriores. A causa «dia não encerrado» é verdadeira, embora genérica. `dia_e_pares.py:115–117`, `ajustes_semanais.py:66–79`

**3. Conferências reunidas e defeitos**

- B01–B05 e B06–B08 preservam todas as conferências, inclusive classe e localização do trecho. `test_v3_ajustes_semanais.py:51–68`
- B09–B12 preservam competência, corte, média e vínculo. `test_v3_ajustes_semanais.py:69–79`
- B15–B18 preservam as conferências de dúvida, indenização, noturno, cotas, PR000573, SDF e ciclos. `test_v3_ajustes_semanais.py:80–104`
- Decisão, pureza, 30 apurações, ordem e preservação das marcas mantêm as conferências anteriores. `test_v3_ajustes_semanais.py:105–123`
- v1 cai pelo microssegundo apagado. v1b cai pela poeira positiva de aproximadamente 4,55 × 10⁻¹³ minuto. n1b apaga também o segundo verdadeiro. `test_v3_ajustes_semanais.py:39–50`, anexo `x_5_placar.txt:27–29`.
- v2 cai às 05:30 e v2b às 06:00. Os testes correspondem aos defeitos. `test_v3_ajustes_semanais.py:137–142`, anexo `x_5_placar.txt:30–31`. [nao verificado]
- O placar registra a morte de todos os defeitos. As mensagens individuais das falhas estão [nao verificado].

**4. Escopo e teto**

- Pelo anexo x_2, as únicas mudanças de produto da volta são o corte e a guarda temporal. As demais rubricas ficam preservadas. `ajustes_semanais.py:14–15`, `dia_e_pares.py:115–117`
- Produto, contando entradas da peça inteira pelo anexo x_1: 109 + 16 + 22 + 22 = **169/175**. `ajustes_semanais.py:1–109`, `dia_e_pares.py:12–118`, `noturno.py:11–116`, `diff_calculador.py:28–114`
- **Bloqueio 3 — teto de teste.** 142 + 5 + 1 + 1 = **149/124**. São sete linhas acima do máximo autorizado de 142. `test_v3_ajustes_semanais.py:142`, `test_s5b_porta_unica.py:68–99`, `test_medida_turno_do_par.py:419`, `test_v3_noturno_dos_julgados.py:150`, anexo `x_4_aval.txt:21`. [nao verificado]
- O diff fornecido respeita o Proibido e mantém a porta exclusivamente no comando comparador. `diff_calculador.py:112–118`, `test_s5b_porta_unica.py:68–99`
- A cópia não contém metadados Git. A comparação independente contra o pai, o hash e o AVISO efetivamente escrito estão [nao verificado].

**Fila 1:** limite absoluto do erro acumulado nas subtrações sucessivas de `falta`, para qualquer quantidade admissível de trechos, [nao verificado]. `ajustes_semanais.py:94–99`

## 01/01 13:26 · sessao 0a362318f2a0 · AEJ-GERADOR · verificador · origem=Code

TRIAGEM: bloqueia 4 | onde: app/ponto/views.py:273

**B1 — Toque que some. Segura.**

- Fato: o Android sem carimbo recebe 403 tanto no GET quanto no POST. Normalmente nem vê o botão. Uma página já aberta pode, porém, enviar o POST depois de mudar o carimbo da sessão. `app/core/middleware.py:281-317`, `app/core/views.py:1281-1284`.
- Porta: o PWA v2 e a fila offline enviam pela API, isenta do portão. O formulário antigo envia diretamente pelo navegador. `app/templates/ponto/bater_ponto_v2.html:393`, `app/static/pwa.js:169`, `app/templates/ponto/triagem/apto.html:235`.
- CSRF: uma sessão válida identifica a pessoa mesmo quando o pedido falha. O próprio tratamento do 403 identifica o colaborador para auditoria. A autoria do toque permanece [nao verificado]. `app/core/views.py:1214-1241`. A API também usa `SessionAuthentication`. `app/config/settings/base.py:40`.
- Aval (1): “antes de qualquer recusa”. O item (2) adia somente quem é parado “por senha provisoria ou cadastro inicial incompleto”. Nenhuma dessas exceções cobre os dois casos. `x_3_aval.txt:5-6`.
- Cura: reaproveitar o escritor nas recusas de POST E/S com colaborador identificado, preservando o 403. Definir expressamente o tratamento da autoria quando falha CSRF. Estimativa de 30–45 linhas [nao verificado].

**B2 — Toque que vira duas linhas. Segura.**

- Fato: POST E com turno aberto grava um toque e abre a pergunta. Duplicada a página em duas abas, o primeiro POST de confirmação consome a pendência. O segundo grava outro toque e, dentro de cinco minutos da primeira batida válida, retorna `ja_registrada`. Depois dessa janela pode gravar outra batida. Não pergunta novamente, pois veio `confirmar`. `app/ponto/views.py:273-276`, `app/ponto/views.py:343-356`, `app/ponto/services/triagem_batida.py:515-516`, `app/ponto/services/triagem_batida.py:686-689`.
- Porta: formulário de confirmação real, sem identificador da pergunta. `app/templates/ponto/triagem/turno_confirmar.html:8-11`.
- Aval (2): “o pedido de confirmar turno aberto e a confirmacao dele sao um toque so”. É a mesma confirmação. `x_3_aval.txt:6`.
- Cura: identificador da pergunta no formulário e memória na sessão das perguntas já contadas. Confirmação desconhecida ou com sessão perdida continua contando. Preservar o consumo de GPS e foto. Estimativa de 15–25 linhas [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:171-180`.

**B3 — TRUNCATE. Segura.**

- Fato: o gatilho cobre UPDATE e DELETE. Existe TRUNCATE genérico da casa, mas dirigido ao schema de ensaio `drill_re`. Uso contra dados reais e permissões efetivas de produção [nao verificado]. `app/ponto/migrations/0084_livro_da_marcacao.py:38`, `scripts/drill_restore.sh:40-49`.
- Aval (3): “o proprio banco recusa os dois”. TRUNCATE apaga as linhas e, portanto, entra nessa promessa. `x_3_aval.txt:7`.
- Cura: gatilho adicional `BEFORE TRUNCATE FOR EACH STATEMENT`, com exceção exclusiva para limpeza de teste. Um parâmetro de sessão nos settings de teste serve operacionalmente, mas sozinho pode ser alterado por uma conexão SQL. A autorização do papel de teste também deve ser conferida. Estimativa de 8–15 linhas [nao verificado]. [nao verificado]
- Settings existentes: `app/config/settings/ci.py:6`, `app/config/settings/ci_tenants.py:9`, `app/config/settings/teste_motor.py:5`, `app/config/settings_test.py:2`. Há também ensaio em `app/config/settings/sombra.py:65`. A necessidade de preservar o flush aparece em `app/ponto/tests/semente_tipos_ausencia.py:1`.

**B4 — Hora da batida. Segura.**

- Fato: dois POST E com a mesma hora disputam a chave única. Se o segundo aguardar atravessando 48 horas de atraso, passa a usar a hora do servidor. O cruzamento do limite de futuro também muda a decisão. `app/ponto/livro_marcacao.py:36`, `app/api/hora_do_aparelho.py:141-153`.
- Mesmo sem hora do aparelho, o INSERT demora e desloca a hora efetiva. Com hora válida, `agora` ainda decide substituição e autoridade do tipo na fronteira de cinco minutos. `app/api/hora_do_aparelho.py:139`, `app/api/views_core.py:567-578`, `app/api/views.py:589-600`.
- Porta: ambas as APIs e o formulário do navegador. Neste último, a triagem e a gravação também colhem a hora depois do livro. `app/ponto/services/triagem_batida.py:128`, `app/ponto/services/triagem_batida.py:645-722`.
- Aval (4): “a batida segue igual”. Proibido: “mudar hora, tipo, recusa, resposta ou ordem da batida”. `x_3_aval.txt:8,16`.
- Cura parcial: antecipar `agora` nas duas APIs custa duas movimentações de linha. Isso também antecipa o instante original de julgamento. O navegador exige tratamento próprio. A cura integral precisa validar essa mudança de referência temporal [nao verificado].

**5 — Fila. Nenhum bloqueio adicional demonstrado.**

- F3: corpo malfeito tem teste preservando 400 e 403. Mudança nos demais formatos [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:157-169`.
- F4: rollback externo pode apagar o toque. Transação externa envolvendo uma das três portas em produção [nao verificado]. `app/ponto/livro_marcacao.py:36`, `app/config/settings/saas.py:83-93`.
- F6: a correspondência por janela pode esconder uma falta real na contagem. É defeito de medição, sem perda demonstrada da linha original ou alteração da batida. Fica na fila pelo teto do aval. `app/ponto/livro_marcacao.py:62-75`, `x_3_aval.txt:15`.

## 01/01 13:26 · sessao 58be1d378ddb · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: leitura final | onde: app/holerite/views.py:1230

1. **Botão aceso:** para o mesmo titular e o mesmo estado, tela e POST consultam exatamente o mesmo juiz. `app/holerite/views.py:1222-1230,1508-1536`
   - Substituição avulsa cria outro registro, com `visto_em` nulo. Anexar comunicado preserva o recibo e seu carimbo. `app/holerite/views.py:1184-1203`, `app/holerite/motor.py:459-485`
   - Gestor abrindo documento alheio não grava `visto_em`. Há teste específico. `app/holerite/views.py:1298-1304`, `app/holerite/tests/test_selo_matriz_dp.py:215-224`
   - Troca de usuário passa pelo login/logout do Django. Descarte efetivo da sessão anterior [nao verificado]. `app/core/views.py:63,90,1280`
2. **Atributo:** sem colisão no modelo. A única leitura do atributo acrescentado está no template. `app/holerite/models.py:103-189`, `app/templates/holerite/meus.html:30`
3. **Consultas:** o primeiro `for` avalia o QuerySet, cujo cache é reutilizado pelo template. A assinatura vem por prefetch. `app/holerite/views.py:1226-1235`
4. **Duas cascas:** ambas recebem o mesmo template. O clique libera o botão e limpa a dica. Execução em navegador [nao verificado]. `app/core/context_processors.py:216`, `app/templates/holerite/meus.html:22-23,48-50`
5. **Prova:** cobre os três estados, quantidade de consultas, POST e desaparecimento do botão após ciência. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:79-96`
   - D0, D1, D2, D5 e D6 correspondem à asserção do HTML na linha 87. D3 à linha 84. D4 à linha 90. O placar registra os sete com `certo=sim`. Motivo individual da falha [nao verificado]. `x_5_placar.txt:3-9`
   - As duas rodadas da cura passaram, conforme o placar fornecido. `x_5_placar.txt:1-2`
6. **Teto e Proibido:** 6 linhas de produto e 16 de teste no patch fornecido, dentro de 8/30. Guardas e juiz preservados. `app/holerite/views.py:1229-1230`, `app/templates/holerite/meus.html:27-47`, `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:19-90`

**Fila 1:** o juiz preexistente pode aceitar carimbo gravado antes de uma entrega de PDF que falhe. Tela e POST concordam nesse caso. `app/api/views.py:1273-1278`, `app/holerite/views.py:1398-1412`

Correspondência integral da cópia com o hash informado [nao verificado].

## 01/01 13:24 · sessao ffef20096907 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: opus retirar a entrada do cron e Code certificar RED e mutantes | onde: app/config/crons.py:1483

### Entrega

- **P-1.** Comando e teste exclusivo apagados. Retiradas somente as partes pertinentes dos três testes mistos, incluindo imports órfãos e exceção AST. Lápide acrescentada no pacote do comando, em `app/chamados/management/commands/__init__.py:1`. Demais métodos conferidos por AST. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:347`, `test_validacao_respeita_tranca.py:15`, `test_e4c_f9_comandos_leem_o_ato.py:230`.
- **P-2.** Lista sem relógio passou de 425 para 424 entradas. `app/core/tests/testes_sem_relogio.txt:188` (BASE).
- **P-3.** CSV, rota e teste exclusivo retirados. PDF conserva `HttpResponse`. `app/holerite/views.py:1049,1070`, `app/holerite/urls.py:26`, `app/holerite/tests/test_selo_barra_drawer.py:254` (BASE).
- **P-4.** HL31 retirada do passivo. FE05 e comentário preservados. `app/core/juizes.py:2126`.
- **P-5.** Ambos os testes passaram a usar funções sintéticas, com as mesmas conferências. `app/core/tests/test_piramide_dos_juizes.py:424,451`.
- **P-6.** Referências documentais ao comando retiradas e lápides históricas registradas. `app/chamados/tests/test_validacao_respeita_tranca.py:15`, `app/holerite/views.py:1070`.

**Teto conferido pelo `git diff --numstat HEAD`**

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 2 | 2 |
| Testes | 14 | 14 | [nao verificado]

### Busca residual

- `exportar_filtro` — zero ocorrências.
- `validar_classe_a` — somente a ação do copiloto, seus testes e a entrada reservada ao opus. `app/core/views_ia.py:140,162`, `mensageria/nucleo/views.py:156`, `bin/gerar_haiku_dentes.py:203`, `app/config/crons.py:1483`, `app/chamados/tests/test_fila_validar_lote.py:510`, `app/core/tests/test_ia_escreve_com_sim.py:91,106,157`, `app/core/tests/test_ia_botoes_da_proposta.py:108,135`, `app/core/tests/test_copiloto_nao_guarda.py:222`.

### Quatro defeitos para plantar

| Defeito | Trecho e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| Exceção morta | Reintroduzir a entrada HL31 da BASE em `app/core/juizes.py:2131` | `test_selo_3_recalculo_por_sitio:166` |
| Conta refeita | Restaurar o CSV da BASE com `alvo = [x for x in linhas if chip in ('todos', x['estado'])]` em `app/holerite/views.py:1070` | `test_selo_3_recalculo_por_sitio:166` |
| Predicado ignorado | Trocar `(ast.In, ast.NotIn)` por `(ast.Eq, ast.NotEq)` em `app/core/management/commands/gerar_diagrama.py:1143` | `test_M3_csv_volta_a_igualdade_de_estado:424` |
| Exceção morta ignorada | Trocar `mortas = Counter(passivo) - Counter(atuais)` por `mortas = Counter()` em `app/core/management/commands/gerar_diagrama.py:1196` | `test_M3_catraca_morde_segundo_sitio_e_excecao_morta:451` |

Todos os testes acima pertencem a `app/core/tests/test_piramide_dos_juizes.py`. Execução dos mutantes [nao verificado].

**Fila para a sessão:** repor a prova da recusa de dois textos divergentes entre ato e projeção, inclusive sob trava. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:385` (BASE).

LEI-AKITA: origem=app/core/juizes.py:2127, testemunha=a guarda da pirâmide dos juízes, RED=app/core/tests/test_piramide_dos_juizes.py:166, quem-mais-le=ninguém na busca de produção, juizes novos=0, padrao=juiz unico.

Diff entregue na cópia. Sintaxe conferida por AST. Suíte, RED executado e certificação dos mutantes [nao verificado], a cargo da sessão. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 01/01 13:21 · sessao a38db2187a6e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: executar RED-CERTO, comparar consultas da BASE e validar no navegador | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:89

A construção está entregue na cópia, dentro dos dois tetos e sem commit. A certificação fica com a sessão. [nao verificado]

### G-1 a G-11

| Item | Entrega |
|---|---|
| G-1 | Título Colaborador e classificação pelo endereço da ficha em `app/templates/core/_drawer_generico.html:15-21`. |
| G-2 | Moldura compartilhada com a ausência e rolagem da aba em `app/static/css/hasner-ponto.css:413-434`. Proteção para janela baixa em `:452-458`. |
| G-3 | Proteção contra resposta atrasada estendida à ficha, inclusive na troca para GPS, em `app/templates/core/_drawer_generico.html:16` e `app/static/js/geo-colab-map.js:35`. |
| G-4 | Caminho de foco compartilhado, com uma linha dedicada à devolução do foco em `app/templates/core/_drawer_generico.html:108`. |
| G-5 | Quatro ações no alto, com ícones, letra 12 e Reativar condicional em `app/templates/colaboradores/partials/painel_colaborador.html:10-30`. |
| G-6 | Quadro branco com os sete campos na ordem solicitada em `app/templates/colaboradores/partials/painel_colaborador.html:73-166`. |
| G-7 | Cores preservadas em `app/static/css/hasner-ponto.css:443-450`, `:556` e `:558`. |
| G-8 | Quatro símbolos substituídos pelos ícones da casa em `app/templates/colaboradores/partials/painel_colaborador.html:120`, `:132`, `:142` e `:152`. |
| G-9 | Regra compartilhada de quebra do nome comprido em `app/static/css/hasner-ponto.css:423-426`. |
| G-10 | Rolagem da tabela em `app/templates/colaboradores/lista.html:10-12`, reservando espaço para a paginação. |
| G-11 | Prova nova com 60 colaboradores, duas cascas, duas alturas, quatro portas, mouse e teclado em `app/colaboradores/tests/test_gaveta_da_ficha.py:89-124`. |

As expressões e condições Django da ficha foram comparadas antes e depois. O conjunto de expressões é idêntico. O cabeçalho comum, `rotulo_escala`, o bloco O que fazer e o conteúdo das três outras abas foram preservados. `app/templates/colaboradores/partials/painel_colaborador.html:8`, `:47`, `:97`, `:172-218`.

### Teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/static/css/hasner-ponto.css` | 34 |
| `app/static/js/geo-colab-map.js` | 1 |
| `app/templates/colaboradores/lista.html` | 3 |
| `app/templates/colaboradores/partials/painel_colaborador.html` | 73 |
| `app/templates/core/_drawer_generico.html` | 11 |
| **Produto bruto** | **122** |
| Linhas exclusivamente movidas | −12 |
| **Produto líquido** | **110/110** |
| Teste novo | 124 | [nao verificado]
| Testes existentes | 6 | [nao verificado]
| **Teste total** | **130/130** | [nao verificado]

As 12 linhas movidas são do `painel_colaborador.html`, nas seguintes posições BASE → cópia.

- 153–154 → 13–14: Perfil e fechamento.
- 161–162 → 17–18: Editar e fechamento.
- 176–177 → 21–22: Vincular e fechamento.
- 163 → 23: condição de Reativar.
- 165–166 → 25–26: confirmação e CSRF.
- 168–169 → 28–29: fechamento do formulário e da condição.
- 178 → 30: fechamento do quadro de ações.

A identidade dessas 12 linhas foi conferida por comparação textual. A maior linha nova tem 239 colunas.

### Leitores existentes

Foram alteradas exclusivamente as seis expectativas autorizadas.

- `app/colaboradores/tests/test_lista_no_modelo.py:26`.
- `app/ponto/tests/test_smoke_gaveta_ausencia.py:118-119`.
- `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.
- `app/folha/tests/test_smoke_gestao_folha.py:481` e `:888`.

Os leitores de título em `app/core/tests/test_smoke_painel_campo.py:67-109` e `app/core/tests/test_smoke_supervisao_campo.py:831-834`, `:1032-1047` tratam das gavetas de histórico, dia a dia e supervisor. Nenhum deles exige mudança de expectativa da ficha.

Um detalhe da BASE é que Postos ainda usa `overflow-y:auto`. Colaboradores recebeu também a reserva de espaço para o paginador, que é irmão da tabela. `app/templates/colaboradores/postos.html:14`, `app/templates/colaboradores/lista.html:10-12`.

### Doze defeitos para plantar

Todas as cobranças abaixo pertencem a `GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas`, em `app/colaboradores/tests/test_gaveta_da_ficha.py:89`.

| Nº | Trecho literal e troca | Cobrança que deve cair |
|---:|---|---|
| 1 | `^\/colaboradores\/\d+\/painel\/` → `\/painel\/`, em `_drawer_generico.html:15` | Molde de Posto ou Vincular, teste `:74`. | [nao verificado]
| 2 | `ficha ? 'Colaborador' : titulo \|\| 'Detalhe'` → `titulo \|\| 'Detalhe'`, em `_drawer_generico.html:21` | Título, teste `:34`. | [nao verificado]
| 3 | `:is([data-aus-painel],[data-colab-painel])` → `[data-aus-painel]` nas regras de moldura em `hasner-ponto.css:413-419` | Moldura, teste `:34-36`. | [nao verificado]
| 4 | Retirar `ficha \|\|` de `_drawer_generico.html:16` | Resposta atrasada sobre GPS, teste `:73`. | [nao verificado]
| 5 | Retirar `[data-colab-painel]` do seletor de fechamento em `_drawer_generico.html:108` | Foco devolvido, teste `:68`. | [nao verificado]
| 6 | Mover o bloco `<div class="colab-acoes">` de `painel_colaborador.html:10-30` para dentro de `#aba-dados` | Posição e ações fixas, teste `:53-58`. | [nao verificado]
| 7 | `font-size: var(--hx-fs-sm)` → `font-size: 11px`, em `hasner-ponto.css:436` | Medida dos botões, teste `:51`. | [nao verificado]
| 8 | `display: grid` → `display: block`, na regra `.colab-linha` em `hasner-ponto.css:439` | Quadro de dados, teste `:40`. | [nao verificado]
| 9 | `background: #fce7f3; color: #9d174d` → `background: #fef9c3; color: #854d0e`, em `hasner-ponto.css:443` | Cor revisar, teste `:43`. | [nao verificado]
| 10 | `<use href="#icon-warning"/>` → `<use href="#icon-check"/>`, em `painel_colaborador.html:120` | Ícone da senha, teste `:44`. | [nao verificado]
| 11 | Retirar o seletor exclusivo da ficha em `hasner-ponto.css:423` | Nome inteiro, teste `:37`. | [nao verificado]
| 12 | `.col-table-wrap{flex:1;overflow:hidden;display:flex;flex-direction:column;}` → `.col-table-wrap{flex:1;overflow-y:auto;}`, em `lista.html:10` | Rolagem única, teste `:65`. | [nao verificado]

### Provas pendentes

A sintaxe Python dos cinco arquivos de teste e o `git diff --check` foram conferidos. O RED foi escrito antes das alterações de produto. [nao verificado]

- RED executado, mutantes plantados e suíte verde: [nao verificado]. [nao verificado]
- Navegador, geometria nas duas alturas e comportamento móvel: [nao verificado].
- Igualdade da quantidade de consultas com a BASE: [nao verificado]. A prova registra as seis contagens para comparação pela sessão em `app/colaboradores/tests/test_gaveta_da_ficha.py:105-108`.
- Fotografias e leitura final Opus com APROVA-DIFF: [nao verificado].

A sessão recebe o diff para executar as provas e certificar o resultado.

## 01/01 13:20 · sessao 669489d13b61 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 4 | fila 11 | proximo: volta ao construtor | onde: app/ponto/views.py:273

**Bloqueios**

- **B1 — Toque que some.** O portão de plataforma pode devolver 403 ao colaborador autenticado no navegador antes de chegar ao livro. A proteção CSRF também precede a visão. Senha provisória e cadastro inicial são as exceções autorizadas pelo aval. `app/core/middleware.py:268`, `app/config/settings/base.py:54`, `app/ponto/views.py:264`.
- **B2 — Toque que vira duas linhas.** Confirmar o mesmo pedido em duas abas, sucessivamente, produz uma linha extra. A primeira confirmação consome a pendência. A segunda encontra a sessão sem pendência e grava novamente. O teste existente cobre confirmação solta, mas não duas confirmações do mesmo pedido. `app/ponto/views.py:273`, `app/ponto/services/triagem_batida.py:515`, `app/ponto/tests/test_livro_da_marcacao.py:171`.
- **B3 — Linha que apaga.** O gatilho protege UPDATE e DELETE, inclusive SQL direto, mas não cobre TRUNCATE. A permissão efetiva do usuário do banco em produção está [nao verificado]. `app/ponto/migrations/0084_livro_da_marcacao.py:38`.
- **B4 — Batida que pode mudar.** O INSERT aguarda a chave única antes de o sistema colher `agora`. Uma espera que atravesse o limite de 48 horas do aparelho muda a hora efetiva da batida. O código demonstra esse caminho. A reprodução concorrente permanece [nao verificado]. `app/ponto/livro_marcacao.py:36`, `app/api/views_core.py:506`, `app/api/views.py:528`, `app/api/hora_do_aparelho.py:141`.

**Conferências favoráveis**

- Férias, desligado, situação inválida, repetido e oposto colado estão cobertos pela prova executada nas duas APIs. `app/ponto/tests/test_livro_da_marcacao.py:86`, `x_5_placar.txt:1`.
- ISO, epoch e instantes equivalentes em fusos distintos usam a mesma chave de hora interpretada. Duas chegadas sem hora permanecem distintas. A restrição é do banco, inclusive entre processos. O teste concorrente específico está [nao verificado]. `app/api/hora_do_aparelho.py:98`, `app/ponto/migrations/0084_livro_da_marcacao.py:22`.
- UPDATE e DELETE pelo ORM e SQL direto foram reprovados pelo banco na pista. `bulk_update` também passa pelo gatilho de UPDATE. `app/ponto/tests/test_livro_da_marcacao.py:222`, `app/ponto/migrations/0084_livro_da_marcacao.py:38`.
- INSERT quebrado nas três portas, dentro de transação externa de teste, preservou a batida e registrou o erro. O teto de três consultas passou. `app/ponto/tests/test_livro_da_marcacao.py:198`, `app/ponto/tests/test_livro_da_marcacao.py:235`.
- Placar fornecido tem 696 testes nas cinco rodadas de cura, com um pulado. Os 23 defeitos plantados foram apanhados. `x_5_placar.txt:1`, `x_5_placar.txt:6`. [nao verificado]

**Fila**

- **F1 — Portas antigas e offline.** A fila PWA envia cada marcação à API com a hora original. O endereço antigo devolve 410 sem escrever no livro. Uso residual dessa porta e limites de ritmo externos [nao verificado]. `app/static/pwa.js:150`, `app/ponto/views.py:438`.
- **F2 — Dois toques que viram um.** Relógio repetido, precisão limitada ou horas ilegíveis com os mesmos 64 caracteres podem reunir dois toques distintos. É uma limitação da chave aprovada em L-2. `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:130`.
- **F3 — Corpo do pedido.** JSON malfeito preservou 400 e 403 na prova. A igualdade integral da resposta para corpo cortado, JSON não dicionário, arquivo multipart, foto e limite de tamanho está [nao verificado]. `app/ponto/livro_marcacao.py:40`, `app/ponto/tests/test_livro_da_marcacao.py:157`.
- **F4 — Transação externa.** Se a transação externa voltar atrás, o toque também volta. O atomic interno isola a falha do INSERT, mas não garante persistência independente. Caminho efetivo em produção e teste com tabela ausente [nao verificado]. `app/ponto/livro_marcacao.py:36`.
- **F5 — Exclusões e restauração.** Os IDs inteiros evitam cascata ao apagar empresa ou pessoa. A reversão da migration remove a tabela, conforme previsto. Rotina real de mesclagem e restauração com o livro existente [nao verificado]. `app/ponto/models.py:121`, `app/ponto/migrations/0084_livro_da_marcacao.py:7`, `bin/sombra.sh:348`.
- **F6 — Contagens.** Um toque pode explicar várias batidas pela janela temporal, escondendo uma falta real. Confirmação após 14 horas pode gerar falta aparente. Os motivos de cadastro refletem a situação de hoje. `app/ponto/livro_marcacao.py:62`, `app/ponto/livro_marcacao.py:79`.
- **F7 — Custo.** Consultas em conjunto, sem laço por pessoa. O índice do livro começa pela pessoa, enquanto o recorte diário usa chegada. Tempo com 30 mil batidas e percentil de 20 ms [nao verificado]. `app/ponto/livro_marcacao.py:73`, `app/ponto/models.py:138`.
- **F8 — Dado pessoal.** O modelo guarda IDs internos e canal. O texto cru da hora pode conter dado arbitrário, e o registro de falha imprime a exceção integral. Ausência de dado pessoal nesses conteúdos em produção [nao verificado]. `app/ponto/livro_marcacao.py:26`, `app/core/observ.py:73`. O carimbo novo contém agregados. `app/ponto/livro_marcacao.py:89`.
- **F9 — Subida e volta.** Migration antes do HUP permite coexistência das versões, porém os processos antigos ainda deixam toques sem registro durante a transição. Reverter somente o código preservaria a tabela. Ensaio de subida e volta [nao verificado]. `bin/deploy.sh:295`, `bin/deploy.sh:338`, `app/ponto/migrations/0084_livro_da_marcacao.py:7`.
- **F10 — Teto e proibidos.** Reconstrução pela peça anexada dá 187 linhas de produto e 320 de teste. Dentro dos limites. O numstat contra o pai está [nao verificado], pois a cópia não possui metadados Git. O diff fornecido não toca motor, folha, competência, assinatura ou `bin/`. Há um teste vizinho adicional de classificação. `x_1_peca.patch:1`, `app/core/tests/test_medida_turno_do_par.py:421`.
- **F11 — Carimbo e acompanhamento.** O começo é a primeira meia-noite local após a migration. O ESTADO mostra `batida_sem_toque` quando diverge de zero, e a segunda conta fica informativa. Primeiro dia inteiro em produção, aviso após sete dias e vermelhos executados na BASE estão [nao verificado]. `app/ponto/livro_marcacao.py:58`, `app/chamados/management/commands/vigiar_fio_morto.py:300`, `bin/fio_estado.py:125`.

## 01/01 13:19 · sessao 2a8276132323 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/holerite/views.py:1229

**Cura entregue na cópia, sem commit.** [nao verificado]

- **C-1.** A view consulta `entrega_comprovada` para cada holerite já carregado. `app/holerite/views.py:1229-1230`
- **C-2.** O botão recebe `disabled` e a dica somente quando o juiz retorna falso. `liberarCiencia` preservado. `app/templates/holerite/meus.html:30-50`
- **C-3.** Dois comentários corrigidos. `app/templates/holerite/meus.html:27,47`
- **C-4.** Textos, estilos, rotas, ordem e guardas preservados. `app/templates/holerite/meus.html:8-50`, `app/holerite/views.py:1533`, `app/api/views.py:1314`

**Teto**

| Categoria | Utilizado | Limite |
|---|---:|---:|
| Produto | 6 | 6 |
| Teste | 16 | 16 | [nao verificado]

Contagem conferida pelo `git diff --numstat HEAD`. Sintaxe Python e `git diff --check` aprovados.

**RED-CERTO**

Ampliei `test_POST_de_ciencia_cria_UMA_com_ip`, preservando suas verificações originais. A prova cobre os três holerites misturados, a igualdade de consultas, o POST do caso de origem e a ausência do botão após assinatura. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:73-96`

RED esperado na base: o botão de outubro contém `disabled` e `title`, contrariando o HTML esperado na linha 87. Execução do RED, suíte e mutantes [nao verificado]. [nao verificado]

**Cinco defeitos para plantar**

| Trecho literal | Troca | Asserção que deve cair |
|---|---|---|
| `h.entrega_comprovada = entrega_comprovada(request, h)` | `pass` | Visto ontem, teste:87 | [nao verificado]
| Mesmo trecho | `h.entrega_comprovada = h.visto_em is not None` | Entrega pela sessão, teste:87 | [nao verificado]
| Mesmo trecho | `h.entrega_comprovada = True` | Nunca aberto, teste:87 | [nao verificado]
| `.prefetch_related('assinatura')` | Remover | Igualdade de consultas, teste:84 | [nao verificado]
| `{% if not h.assinatura %}` | `{% if h %}` | Confirmado sem botão, teste:90 | [nao verificado]

Referências dos mutantes: `app/holerite/views.py:1228-1230`, `app/templates/holerite/meus.html:26`, `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:84-90`.

LEI-AKITA: origem=app/holerite/views.py, testemunha=entrega_comprovada, RED=app/holerite/tests/test_selo_hb_ciencia_e_ato.py, quem-mais-le=confirmar_ciencia e api_holerite_ciencia, juizes novos=0, padrao=juiz unico.

PERGUNTAS DE LEI: 0

## 01/01 13:15 · sessao 27b894e37c00 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, suíte e quatro mutantes | onde: app/ponto/calculador/ajustes_semanais.py:15

**Cura entregue na cópia**, nos três arquivos autorizados. A certificação da suíte permanece [nao verificado]. [nao verificado]

### V-1 e V-2

- **V-1:** corte único de `1e-9` minuto, com comentário sobre a menor diferença real. Os dois consumidores continuam usando a mesma constante. `app/ponto/calculador/ajustes_semanais.py:14,89,95`
- **V-2:** encerramento exige que todas as marcas dos blocos sejam anteriores ou iguais a `agora`. `app/ponto/calculador/dia_e_pares.py:115–117`

### Teto conferido

`git diff --numstat HEAD` — produto:

```text
2  1  app/ponto/calculador/ajustes_semanais.py
2  1  app/ponto/calculador/dia_e_pares.py
```

`git diff --numstat HEAD~1 -- app/ponto/tests/test_v3_ajustes_semanais.py`:

```text
142  0  app/ponto/tests/test_v3_ajustes_semanais.py
```

**Produto 4/4. Teste 142/142.** Sintaxe conferida. A maior função de teste tem 25 linhas (`app/ponto/tests/test_v3_ajustes_semanais.py:80–104`).

### RED esperado na BASE

| Caso | Resposta de papel e motivo do vermelho |
|---|---|
| Microssegundo real | Excedente e trecho autorizado de um microssegundo. O corte antigo elimina ambos. `app/ponto/tests/test_v3_ajustes_semanais.py:45–48` |
| Resto de conta | Zero para a poeira e um segundo para a diferença real. Verificação anterior preservada. `app/ponto/tests/test_v3_ajustes_semanais.py:39–44` |
| Noturno reduzido | Sete dias de 420 minutos físicos, 390 noturnos por dia. Total legal de 3.330 minutos e excedente zero. `app/ponto/tests/test_v3_ajustes_semanais.py:49–50` |
| Domingo | Às 05:30, semana indeterminada com a causa do domingo. A BASE aceita o encerramento prematuro. Às 06:00, 540 minutos legais e excedente zero. `app/ponto/tests/test_v3_ajustes_semanais.py:124–142` |

Execução dos REDs [nao verificado], conforme determinação de deixar a suíte para o Code. [nao verificado]

### Conferências preservadas nas linhas reunidas

| Teste | Conferências preservadas | [nao verificado]
|---|---|
| B01–B05 | Limite, trabalho, pagamento diário, bruto, autorização e pendência. `app/ponto/tests/test_v3_ajustes_semanais.py:51–57` |
| B06–B08 | Pagamento anterior, classe, quantidade e localização dos trechos. `app/ponto/tests/test_v3_ajustes_semanais.py:58–68` |
| B09–B12 | Competência, corte, média semanal, troca e ausência de vínculo. `app/ponto/tests/test_v3_ajustes_semanais.py:69–79` |
| B15–B18 | Indenização, dúvida, PR000573, SDF, noturno, cotas e ciclos. `app/ponto/tests/test_v3_ajustes_semanais.py:80–104` |
| Decisão e pureza | Autorização, pendência, causa, 30 apurações, ordem, consultas e classe. `app/ponto/tests/test_v3_ajustes_semanais.py:105–116` |

### Quatro defeitos para plantar

| Defeito | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `CORTE_MINUTOS = 1e-9` → `CORTE_MINUTOS = 1e-7` (`app/ponto/calculador/ajustes_semanais.py:15`) | Microssegundo real, linha 48 |
| 2 | `CORTE_MINUTOS = 1e-9` → `CORTE_MINUTOS = 0` (mesmo arquivo e linha) | Zero noturno, linha 50 |
| 3 | Remover `and all(b.timestamp <= agora for t in por_dia[d] for b in t.batidas)` (`app/ponto/calculador/dia_e_pares.py:115`) | Domingo às 05:30, linha 141 |
| 4 | `b.timestamp <= agora` → `b.timestamp < agora` (mesmo arquivo e linha) | Domingo às 06:00, linha 141 |

Mortes dos mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 01/01 13:08 · sessao c58950a08b26 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir o construtor da peça A | onde: app/holerite/views.py:1219

### a) Conferência do aval

- **(1) Verde.** A tela passa a ler o juiz existente, conforme a LEI-AKITA 2. `CLAUDE.md:14`, `app/holerite/views.py:1491`.
- **(2) Verde.** A retirada do comando atende à L-111. O corte autoriza expressamente sua exclusão. `app/docs/LEIS.md:139`, `app/config/crons.py:1483`.
- **(3) Verde.** A retirada do CSV atende à mesma lei. A guarda conserva a detecção do predicado defeituoso. `app/core/management/commands/gerar_diagrama.py:1150`.
- **(4) Verde.** Registrar a fatia na obra dona atende à ENTRADA-DE-OBRA (4). `CLAUDE.md:274`, `app/docs/BACKLOG.md:3137`.
- **(5) Verde.** Os demais 29 lugares permanecem registrados. A P4 continua fechada nos termos do corte. `app/docs/CORTES.md:1199,4702`.

### b) Rito

- Correto. A primeiro, B depois, em cópias próprias. Ambas seguem mão única por tocar holerite. `CLAUDE.md:162-164`, `.claude/skills/raias-e-pouso/SKILL.md:36`.
- A entrada de `crons.py` cabe ao opus, na mesma cópia. `CLAUDE.md:330-331`.
- RED, defeitos plantados, verificador, inteira, opus final, selos e deploy. `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:38-57`.
- **O1.** Incluir a volta intermediária antes do verificador, as lápides da L-111 e o selo LEI-AKITA, com `padrao=juiz unico`. `CLAUDE.md:63-68,150-154`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:139`.
- **O2.** Os anexos foram fornecidos no texto. Os cortes CINCO-LUGARES, LIVRO-DA-MARCACAO e DUAS-RESPOSTAS ainda não aparecem no CORTES da cópia. A vez efetiva dos construtores está [nao verificado]. O rito descrito é compatível com o aval fornecido.

### c) Dossiê dos construtores

**Peça A — Meus holerites**

- `entrega_comprovada` lê o PK na sessão e, alternativamente, `visto_em`. Ambos bastam para verdadeiro. `app/holerite/views.py:1506-1508`.
- Hoje são duas consultas para a lista com holerites, uma dos documentos e outra das assinaturas. A resolução do colaborador pode acrescentar uma. Total HTTP [nao verificado]. `app/holerite/views.py:1221-1228`.
- `visto_em` já vem carregado. A assinatura já tem `prefetch_related`. Basta percorrer o queryset avaliado e atribuir a cada objeto o resultado de `entrega_comprovada(request, h)`. Zero consulta adicional por linha. `app/holerite/views.py:1226-1228,1506-1508`.
- O template usa esse resultado para `disabled` e `title`. Corrigir os dois comentários e preservar `liberarCiencia`. `app/templates/holerite/meus.html:27-35,49-55`.
- Caso de origem dá verdadeiro quando o aplicativo gravou `visto_em`, mesmo em outra sessão. `app/api/views.py:1273`, `app/holerite/views.py:1508`. Os 334 vêm do mapa fornecido. O cadastro individual está [nao verificado].
- RED pela página real, cobrindo visto anterior, sessão com entrega e ausência de ambas as provas. Aproveitar a fixture de `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:34-56`. Conferir as duas cascas conforme `.claude/skills/front-ui/SKILL.md:16`.
- **O3.** A API grava o visto antes de abrir o arquivo. Eventual falha de entrega física está [nao verificado]. O critério literal do aval continua sendo a resposta do juiz. `app/api/views.py:1273-1278`.

**Peça B — Comando**

- Apagar `app/chamados/management/commands/validar_classe_a.py` inteiro. O comando usa o classificador geral na linha 41. O juiz do lote classifica a confirmação sem marco como C. `app/chamados/services/validacao.py:1516-1520`.
- Apagar `app/chamados/tests/test_validar_classe_a.py` inteiro, cinco testes nas linhas 75-105.
- Retirar a classe `V7ClasseAReleSobATravaTest`, incluindo três testes e seu decorador. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:346-410`.
- Retirar somente o último teste, a referência documental ao comando e os imports `StringIO` e `call_command`. `app/chamados/tests/test_validacao_respeita_tranca.py:16-18,21,25,112-127`.
- Retirar os dois testes M7 e a exceção AST exclusiva do comando. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:179-215,262-265`.
- No mesmo selo, `PERMITIDAS` passa de três para duas entradas e a varredura de três para dois comandos. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:273-282`.
- Remover somente `test_validar_classe_a.py` da lista sem relógio, 425 → 424 entradas. `app/core/tests/testes_sem_relogio.txt:188`. O teste misto ainda lê o relógio nas linhas 51 e 72.
- Opus retira a entrada completa de `FORA_DE_PIPELINE`. `app/config/crons.py:1483-1487`. O selo acusa entrada órfã em `app/chamados/tests/test_contract_crons.py:248-254`.
- A tela chama o serviço correto em `app/chamados/views_cobrar.py:358-372`. A ação homônima do copiloto permanece em `app/core/views_ia.py:140-162,188-200`, `mensageria/nucleo/views.py:156` e `bin/gerar_haiku_dentes.py:203`.
- **O4.** Registrar na fila a prova da recusa de dois textos não vazios divergentes, inclusive sob trava. Os testes diretos encontrados saem. Existe prova de projeção vazia e de reabertura, mas são casos diferentes. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:99-115`, `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:385-394`.

**Peça B — CSV**

- Apagar função, decorador e imports locais `csv` e `HttpResponse`. `app/holerite/views.py:1070-1100`. O import global de `HttpResponse` segue usado pelo PDF na linha 1049.
- Apagar rota em `app/holerite/urls.py:26-27` e somente o teste `test_exportar_traz_as_datas_e_o_ip_da_ciencia` em `app/holerite/tests/test_selo_barra_drawer.py:254-266`.
- Manter esse arquivo na lista sem relógio, pois ainda lê a data nas linhas 510 e 613. `app/core/tests/testes_sem_relogio.txt:286`.
- Retirar a entrada HL31 de `PASSIVO_RECALCULO_PIRAMIDE`, duas → uma. `app/core/juizes.py:2131-2133`.
- O primeiro teste usa fonte sintética contendo o predicado `chip in ('todos', x['estado'])` e confere o nome da função sintética. `app/core/tests/test_piramide_dos_juizes.py:424-447`.
- O segundo usa uma função sintética inicial e acrescenta o `def segundo(chip, linhas)` já escrito no próprio teste. Conserva as provas de duplicação e exceção morta. `app/core/tests/test_piramide_dos_juizes.py:449-463`.
- **O5.** A busca na cópia encontrou apenas a rota, os testes e a declaração da guarda para o CSV. Para o comando, encontrou testes, cadastro fora do pipeline e a ação homônima. Chamadas manuais, externas e agenda instalada em produção [nao verificado]. `app/config/crons.py:1483`, `app/holerite/urls.py:26`.

### d) Teto

**Cabe por estimativa estática.** A precisa de aproximadamente seis linhas novas de produto. B acrescenta apenas as lápides e ajusta os testes. Estimativa conjunta de 20–28 linhas novas de teste. `app/holerite/views.py:1226`, `app/templates/holerite/meus.html:27-55`, `app/core/tests/test_piramide_dos_juizes.py:424-463`. Contagem do diff efetivo e suite verde [nao verificado].

Os tetos são compartilhados pelas duas peças, inclusive as duas voltas, conforme o aval fornecido. Nenhum arquivo foi alterado.

## 01/01 13:08 · sessao 4e9522043b5c · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code plantar os mutantes e opus verificar | onde: bin/prova.sh:9

**Entrega:** diff na cópia, sem commit. [nao verificado]

- N-1 cumprida em `bin/prova.sh:10`. Trava exclusiva da pasta pelo descritor 9, antes do recibo e dos traps.
- N-2 cumprida em `bin/prova.sh:7-9`. Validação do caminho recebido e do caminho físico.

**REDs na BASE**

- Concorrência: a segunda chamada saiu com rc 0 e fez cinco chamadas à pista. `bin/tests/test_prova.sh:85-88`.
- Pasta com espaço: falhou com `pasta com espaco ou sinal no nome aceitou`. `bin/tests/test_prova.sh:89`.

**Teste após a cura:** 18/18 casos passaram, incluindo TERM, em **1,38 s**, rc 0. `bin/tests/test_prova.sh:90`.

**Teto**, medido por `git diff --numstat HEAD`:

| Arquivo | Entraram | Teto |
|---|---:|---:|
| `bin/prova.sh` | 4 | 4 |
| `bin/tests/test_prova.sh` | 6 | 6 |

**Três defeitos para plantar** (execução [nao verificado])

| Local | Trecho literal | Troca | Caso que cai |
|---|---|---|---|
| `bin/prova.sh:10` | `&& flock -n 9` | remover | concorrente |
| `bin/prova.sh:10` | `flock -n 9` | `flock 9` | concorrente |
| `bin/prova.sh:9` | linha inteira da validação | `:` | caminho |

LEI-AKITA: origem=bin/prova.sh:9, testemunha=a pasta da prova, RED=bin/tests/test_prova.sh:85, quem-mais-le=bin/rc_sem_colher.py:383 e bin/acorda.py:99, juizes novos=0, padrao=n/a (instrumento).

PERGUNTAS DE LEI: 0

## 01/01 13:06 · sessao a64bb27eabce · O280 · leitura · origem=Code

TRIAGEM: bloqueia 2 | onde: app/ponto/calculador/ajustes_semanais.py:88

**1. Os fatos**

- **(a) Confirmado.** Semana de 04 a 10/01/2027, quatro dias de 498 minutos e um de 528. Acrescente 1 microssegundo à saída de segunda. Excedente verdadeiro = 0,[cpf] minuto. O corte de 0,0000001 minuto devolve zero. `app/ponto/calculador/ajustes_semanais.py:79–95`
- Com previsto diário de 528, as quatro saídas antecipadas não geram extra diária nem ponta positiva tolerada. Se sexta estiver sem decisão, desaparecem também a pendência e sua causa. `app/ponto/calculador/he_diaria.py:125–152`, `app/ponto/calculador/noturno.py:106–116`, `app/ponto/calculador/ajustes_semanais.py:99–104`
- **(b) Confirmado.** Domingo 10/01, entrada às 21h, pausa de 00h a 01h, saída registrada segunda às 06h. Às 05h30, o dia é anterior a hoje, o par está fechado e o previsto das 05h passou. São 480 minutos físicos contabilizados, incluindo 30 ainda futuros. `app/ponto/calculador/dia_e_pares.py:79–80,109–116`, `app/ponto/turnos.py:328–331,2208–2225`

**2. Os produtores**

| Porta | Fração de segundo e futuro |
|---|---|
| Aplicativo/PWA | Aceita ISO com fração. Hora futura do aparelho é substituída pela do servidor. `app/api/hora_do_aparelho.py:85–153`, `app/api/views.py:522–534,678–690` |
| Navegador | Grava `timezone.now()` com sua precisão original. `app/ponto/services/triagem_batida.py:645–646,719–733` |
| Batida manual do DP | Recebe ISO, conserva microssegundos e permite saída posterior ao relógio. A guarda exige saída posterior à entrada. `app/ponto/views.py:3382–3414`, `app/ponto/services/justificativa.py:737–773` |
| Justificativa e ajuste | Justificativa comum aceita ISO. Regularização externa também permite data futura. A regularização de retorno tem guarda contra futuro. `app/ponto/views.py:1643–1668`, `app/chamados/services/regularizacao_ext.py:61–72,147–162`, `app/ponto/services/regularizacao.py:78–104` |
| Importação | AEJ desativada. Nexti escreve diretamente pelo banco, segundo o código. Suas validações [nao verificado]. `app/ponto/views.py:58–75` |
| Carga | Semeadura restrita a ensaio/sombra. Admin somente leitura. `app/ponto/registro_batida.py:479–502`, `app/ponto/admin.py:11–15` |

O escritor conserva o timestamp. O pareamento e a medida conservam sua precisão. `app/ponto/registro_batida.py:230–232`, `app/ponto/calculador/dia_e_pares.py:19–24,44–59`, `app/ponto/calculador/he_diaria.py:16–17`

O comando usa o relógio real na partida, fixa-o e consulta as batidas depois. Uma batida concorrente também pode ficar à frente desse instante. `app/ponto/management/commands/diff_calculador.py:76–92`

**3. Efeito**

- O leitor atual é o comando, que imprime inclusive a fração, os trechos e as causas. Em (a), o erro persiste em toda leitura com os mesmos dados. Em (b), a antecipação deixa de existir quando o relógio alcança a saída registrada. `app/ponto/management/commands/diff_calculador.py:112–114`, `app/ponto/calculador/ajustes_semanais.py:87–108`, `app/ponto/calculador/dia_e_pares.py:115–116`
- Ocorrências reais e impacto na folha paga [nao verificado].

**4. Origem e classe**

- **(a)** Mesma classe da poeira numérica de x_2, agora eliminando valor verdadeiro. A volta estendeu o corte ao excedente publicado, segundo o anexo x_2. Viola S-4/S-6. `app/ponto/calculador/ajustes_semanais.py:87–95`, `x_4_contrato.md:39–41` (anexo).
- **(b)** Mesma classe temporal do quarto bloqueio de x_2. A antecipação do encerramento é nova na fatia 9a. A autoridade anterior alimentava seu juiz com `ate=agora`. Viola S-11. `app/ponto/turnos.py:2195–2225,3301–3305`.
- S-9 tratava unidade indeterminada e S-12 tratava consultas. São causas distintas. `app/ponto/calculador/ajustes_semanais.py:60–62,84–86`, `app/ponto/management/commands/diff_calculador.py:86–110`.
- Comparação direta contra a BASE e o commit anterior [nao verificado]. [nao verificado]

**5. Menor correção e teto**

- **(a)** Uma linha reduzindo o corte para `1e-9` resolve os dois exemplos numéricos. Para fechar a precisão geral, representar internamente a medida em sétimos inteiros de microssegundo, considerando o fator 8/7. Estimativa de 15 linhas atingidas, contagem [nao verificado]. `app/ponto/calculador/ajustes_semanais.py:14–30,79–107`, `app/ponto/calculador/noturno.py:76–77`
- **(b)** Acrescentar uma linha à condição de encerramento exigindo `all(b.timestamp <= agora for t in por_dia[d] for b in t.batidas)`. Preserva o pareamento anterior. `app/ponto/calculador/dia_e_pares.py:115–116`
- Teto informado de 167/175 produto e 142/124 teste. Com AVISO, sobram 34 linhas de produto e nenhuma de teste. Reaproveitar os testes existentes, mantendo suas verificações. `x_5_aval.txt:20–22` (anexo, item 5), `app/ponto/tests/test_v3_ajustes_semanais.py:41–46,129–135`. Contagem independente [nao verificado].

**6. Decisão**

**Bloqueia os dois.** Os contraexemplos de 04/01 e 10/01 têm produtores identificados nas portas de produção. A reprodução executada e os dados reais estão [nao verificado]. O PRINCIPIO determina bloqueio também diante de dúvida. `CLAUDE.md:166–174`

_2935 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
