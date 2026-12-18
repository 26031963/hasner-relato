# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 14:15** · publicado em **18/12/2026 14:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 14:15 · sessao 3a30bbf4b61b · - · - · origem=Ronald (tmux)

**B1 — Entrega do PRONTO ainda incompleta.** A fotografia enumera os insumos separadamente da carga financeira. Duas voltas documentadas apresentam omissões: b11, com ausência e CCT, e f5, com recusa de HE revogada e certeza histórica da escala. A suficiência dessa enumeração permanece [nao verificado]. `app/ponto/services/fechamento.py:663-717,741-755` · `app/ponto/motor_calculo_v2.py:1585-1589,1637-1654` · `app/ponto/calculador/regras.py:398-431`

A menor correção local seria compartilhar a consulta financeira de HE e a resposta efetiva do juiz da escala. A L-097 já determina expressamente a união das decisões vigentes com as recusas do sistema. `app/docs/LEIS.md:117` · `app/escala/services/escala_certa.py:38-51`

Existem sinais para **redesenhar a composição dos efeitos**:

- `EfeitoMensalDeUmDia` declara colaborador e dia. O E4B já reconhece esse efeito e consegue consumi-lo dentro do ato, validando a competência. `app/ponto/services/efeito_mensal.py:12-18` · `app/chamados/services/foto_e4b.py:69-95` · `app/ponto/services/fechamento.py:2523-2542`
- A fila transacional registra sobrevivência ao rollback. A identidade do ato continua válida mesmo com mutações intermediárias, como demonstra R36/R37, que exige duas lavras quando a ata muda. `app/ponto/services/efeito_mensal.py:43-65,83-113` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`
- `derivado_em` já expressa invalidação da projeção, mas sua atualização pode falhar e a edição de CCT grava diretamente o sindicato. Um carimbo universal dos insumos permanece [nao verificado]. `app/ponto/services/fechamento.py:2256-2277,2294-2311` · `app/core/views_config.py:305-324`

**REDESENHAR** o agrupamento das solicitações na origem, antes da lavra definitiva, usando a identidade dos efeitos sobreviventes e a chave da competência. A equivalência entre estados de transações distintas permanece [nao verificado]. `app/ponto/services/fechamento.py:2438-2448,2474-2495`

REDs exigidos pela regra incluem HE revogada com alteração da rubrica financeira, mudança histórica de A2/A8 com foto local conservada, julgamento adiado que mantém a ata, falha transitória de grade e alterações de CCT ou ausência entre efeitos. Execução e ocorrência em produção [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:903-921,1061-1130,1167-1185,1226-1255,1488-1506`

## 18/12 14:15 · sessao 91235329b61c · - · - · origem=Ronald (tmux)

**REDESENHAR**, pela L-001, L-007 e MENOS-E-MAIS. O PRONTO exige uma lavra por pessoa e competência em todos os caminhos, conforme o registro atualizado fornecido (`x_6_backlog.txt:1`). A fotografia manual já falhou em sucessivas voltas. A menor cura estrutural é reunir as demandas do ato na origem, antes da lavra, preservando o escritor canônico e as obrigações duráveis. `app/docs/LEIS.md:59,65` · `CLAUDE.md:175-180`.

- O bloqueio por regressão e PRONTO incompleto decorre de `CLAUDE.md:162-170`.
- O laço está caracterizado pela regra de `CLAUDE.md:211-220`.
- A redução por impacto inferior a dez colaboradores exige medição efetiva e ausência de dinheiro exportado errado. Os 43 expostos de x_4 não demonstram quantos foram efetivamente afetados. Impacto atual [nao verificado]. `app/docs/CORTES.md:706`.
- O carimbo `derivado_em` já indica projeção invalidada, porém sua cobertura universal permanece [nao verificado]. `app/ponto/services/fechamento.py:2255-2274,2295-2314,2325`.
- `EventoCelula` possui autoria e baixa financeira, mas representa o fato da célula. O modelo documenta o risco de perder fato novo mediante deduplicação indevida. `app/escala/models.py:2006-2030`.
- INTERVALO cruza o mesmo escritor, que materializa intrajornada e grade. A obra deve respeitar L-031/L-032 e o corte dos turnos de até quatro horas, com RED combinado pela regra e coordenação conforme a ordem vigente. `app/ponto/services/fechamento.py:1487,1502-1538` · `app/docs/LEIS.md:79-82` · `app/docs/CORTES.md:708` · `app/docs/BACKLOG.md:2010,2903`.

A cópia contém o registro anterior da O317 em `app/docs/BACKLOG.md:1809`. A ampliação de 18/12 consta do anexo x_6. A identidade independente da versão Git está [nao verificado].

DECIDIDO PELA LEI L-001, L-007 e CLAUDE.md PRINCIPIO: REDESENHAR | contestavel

## 18/12 14:14 · sessao 0900282e4dab · - · - · origem=Ronald (tmux)

**B2 — regressão da volta.** A grade incompleta e a recusa de procedência do oráculo anteriormente podiam resultar em baixa pelo contador de lavras. Agora exigem uma chave em `lavras_completas`, gerando novas tentativas em atos independentes. Restaurar a condição anterior no consumidor durável, preservando a comprovação de cobertura para pedidos do mesmo ato. A insuficiência anterior da grade permanece saldo. `app/chamados/reconciliador.py:1645-1664` · `app/ponto/services/fechamento.py:1577-1588,1761-1798` · `x_2_verif_b11.md:1` (FILA 2).

RED pela fila real com grade indisponível ou recusa de procedência persistente, verificando baixa e ausência de novas lavras. Controles de veto definitivo, transitório, falha da diária motor e falha técnica do oráculo. O R12 já exercita esta última, que continuaria propagando exceção mesmo restaurando a condição anterior. `app/chamados/tests/test_o317_b1_lavra_unica.py:565-608` · `app/ponto/services/fechamento.py:1715-1719,1772-1774,1799-1800`

**B3 — regressão da volta.** O atomic externo retém a trava do vínculo durante a aquisição posterior de Empresa e Colaborador, invertendo a ordem do Plano de Folgas. Também amplia a janela de rollback depois de envio de push irreversível. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165-166,212-245` · `app/colaboradores/services/vinculo.py:1012-1019` · `app/ponto/portas/celula.py:269-281` · `app/escala/views_plano_folgas.py:115-124` · `app/ponto/management/commands/detectar_ausencias.py:790-799`

Retirar o atomic acrescentado restaura as fronteiras anteriores. O rollback integral exigido pelo D12 excede o PRONTO escrito. A contagem de lavras do comando precisa continuar certificada, sobretudo se a definição de ato abranger commits sucessivos. `x_6_backlog.txt:1` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`

Se a atomicidade integral for indispensável ao desenho, a cura exige aquisição na ordem Empresa–Colaborador–Vínculo antes das escritas e envio de push após commit. RED concorrente pelo comando e POST do Plano, com exceção injetada entre julgamento e regeneração futura. Ocorrência em produção [nao verificado]. [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md LEI-AKITA 1, 7, 9 e PRINCIPIO, PARADA 3(c): REDESENHAR | contestavel.** Reduzir os deltas B2/B3 restaura contratos anteriores, mas a obrigação da aberta, inclusive mudança dos insumos entre callbacks, permanece. `CLAUDE.md:11-12,26-29,162-179,212-220` · `app/docs/LEIS.md:115-116,159` · `x_6_backlog.txt:1`.

## 18/12 14:14 · sessao 93cc90c16ff0 · - · - · origem=Ronald (tmux)

**5. Pai e disputa**

O fechamento de `DisputaSupervisao.fechada_em` tem uma única porta persistente, `DisputaSupervisao.fechar`. As portas `reabrir_admin` e `reabrir_sistema` devolvem o campo a `None`. O status do chamado tem outro escritor, `_gravar_estado`. O selo estrutural cobre atribuição direta, ORM, `bulk_update`, `setattr` e SQL cru. Nenhuma escrita externa foi encontrada na busca. Execução dos selos [nao verificado]. `app/chamados/models.py:233–261,2389–2407,2655–2689`, `app/chamados/tests/test_selo_status_so_pelas_portas.py:1–54,340–368,411–464`

Existem dois juízes. C7 exige ausência de viva C6 e ausência de resposta sem veredito. O chamado consulta o motor, a premissa, a conversa e as perguntas ancoradas. As duas transições são sincronizadas por signals best-effort. Disputa fechada pode deixar o pai aberto se `reconciliar` recusar ou falhar. Pai encerrado pode deixar disputa aberta se S128 encontrar pergunta viva ou C7 recusar. `app/chamados/models.py:695–751,2137–2146`, `app/chamados/signals.py:20–55,91–128`, `app/chamados/services/disputa_emissao.py:2360–2436`

**Ressalva dos 44:** `chamado_pai_da_defesa_1` devolve `None` para pai inexistente e também para pai já encerrado. A sonda agrupou ambos em `sem_pai`. Número efetivo de pais resolvidos e causa histórica do desacoplamento [nao verificado]. `app/chamados/services/disputa_emissao.py:2223–2228`, dado x_2/x_3.

**6. Leitores e dinheiro**

- O fio ancora a pergunta no destino e usa o pai quando falta destino. O app entrega o FK nulo no item e admite fallback para o pai no cabeçalho. A ampliação da janela de chamados do colaborador considera destinos existentes. `app/chamados/services/fio.py:98–118,298–350`, `app/api/views.py:2535,2564–2578`, `app/chamados/services/janela_colab.py:53–73`.
- Disputa aberta alimenta contador do fio, LED, relatórios e banner do espelho web/app. O motor do espelho continua calculando. PDF e determinadas ações POST consultam a disputa e podem recusar. `app/chamados/views.py:937–947`, `app/colaboradores/painel_cell.py:31–32,68`, `app/chamados/relatorios_disputa.py:48–50`, `app/ponto/views.py:142–162,196–223`, `app/api/views.py:1317–1344,1651–1653`, `app/relatorios/pdf_espelho.py:820–830,851`, `app/colaboradores/mixins.py:292–315`.
- O vigia soma o universo `perguntas_orfas_reatavies` e imprime a medida a cada 15 minutos. O número não entra na soma que dispara `ALARME`. Nenhum leitor posterior desse número foi encontrado no código de `bin` ou da aplicação. Consumidores externos [nao verificado]. `app/chamados/reconciliador.py:1842–1864`, `app/chamados/management/commands/reconciliar_chamados.py:113–114,132–142`, `app/config/crons.py:430`.
- I8/I8o têm outro universo, definido por C6, situação ativa e motivos atendíveis. I7 cobre pai ausente/cancelado. I21 cobre resposta invisível sem destino nem pai vivos. F2 cobre pergunta viva em disputa fechada. `app/chamados/management/commands/auditar_invariantes_chamados.py:814–875,1612–1618,1799–1804`.
- A folha decide retenção pela célula, vínculo e protestos. A prévia lê respostas e a lista Fora da Folha lê o dono e a porta do dia para orientar a ação. O efeito financeiro decorre da validação humana, materialização da batida e recálculo por evento. `app/folha/export.py:1096–1102,1356–1394,1422–1492`, `app/folha/previa.py:66–95,148–156`, `app/folha/fora_da_folha.py:60–127`, `app/chamados/services/validacao.py:777–842`, `app/chamados/services/materializacao.py:1703–1713`, `app/ponto/registro_batida.py:210–240,267–278`, `app/ponto/services/fechamento.py:2210–2289`.
- O universo medido admite competência entregue. Sua quantidade efetiva está [nao verificado], pois a sonda não cruza empresa, janela da competência e TXT vigente. O alcance C do reconciliador exclui entregue/trancada. A validação consulta K6 para as metades do intervalo. O fechamento tem guarda expressa para 09/2026 nas empresas exportadas. `app/chamados/services/vigia_fio.py:839–863`, `app/chamados/reconciliador.py:906–947`, `app/chamados/services/materializacao.py:876–956`, `app/ponto/services/fechamento.py:30–53,773–805,854–857,1932–1943`.

A L-051 atualmente tem a implementação que faltava na auditoria documental de outubro. A tranca retira a pergunta por leitura do C6, encerra chamado e disputa pelas suas portas e envia resposta sem veredito à Pauta DP. O próprio serviço declara vazia a coleção de perguntas a carimbar. `app/docs/LEIS.md:94`, `app/chamados/services/competencia_trancada.py:119–184,188–261`, `app/chamados/juizes.py:1130–1152`

## 18/12 14:14 · sessao 350219bf464d · - · - · origem=Ronald (tmux)

**Item 2.** A ausência de destino exclui as quatro perguntas do cartão do dia, mas o fio admite a âncora no pai. O código e os testes demonstram que uma pergunta respondida sem destino pode receber validação e materialização. A exclusão efetiva das quatro de toda a interface administrativa permanece [nao verificado]. `app/chamados/services/fio.py:98–118,344–347`; `app/chamados/tests/test_validar_pergunta_listada.py:79–81`; `app/chamados/tests/test_materializar_sem_destino.py:36–43`.

**Item 4.** Identifiquei as portas existentes de validação humana, encerramento por silêncio, decisão do dia, absolvição pela célula, lâmpada do marco, retratação CSF e S128 sem credor. A distribuição dos casos por essas portas exige cruzamentos ausentes da sonda. A lista L-099 recebe dias por assinaturas próprias, especialmente C5 e C11, cuja elegibilidade também não foi medida individualmente. `app/chamados/models.py:2410–2420`; `app/ponto/services/veredito_celula.py:174–246`; `app/chamados/reconciliador.py:748–781,609–644,1247–1309`; `app/chamados/services/disputa_emissao.py:2369–2412`; `app/escala/services/cadastro_realidade.py:140–176,537–599,1278–1300`.

Enviei as matrizes, referências e testes ao agente principal. Nenhum arquivo foi alterado. [nao verificado]

## 18/12 14:13 · sessao 5549dab471c3 · - · - · origem=Ronald (tmux)

### Emissão, guarda e cobertura

- Seis funções possuem sete chamadas diretas a `abrir`/`abrir_conversa`. As duas portas convergem em `_sob_contrato` e `_nascer`. `app/chamados/services/disputa_emissao.py:466–479,918–924,1527–1534`; `app/chamados/services/declaracao_texto.py:403–404,709–710`; `app/chamados/services/acoes_disputa.py:278–283`; `app/chamados/models.py:3424–3469`.
- O nascimento persiste `None`, tenta reatar depois do INSERT e conserva a órfã se a tentativa falhar. `app/chamados/models.py:3674–3685`; `app/chamados/services/disputa_emissao.py:490–501`.
- Há dois escritores do campo, `_nascer` e `reapontar_resolvedora`, além de `SET_NULL` por exclusão do chamado. A reversão do reate ao limbo pode descosturar. `app/chamados/services/fio.py:1114–1125,1251–1261`; `app/chamados/models.py:4302–4309`; `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123–137`.
- Conversa é exceção legítima sem identidade de turno, grava o dia civil e admite destino omitido. `app/chamados/models.py:3443–3451`; `app/chamados/tests/test_b2_data_conversa.py:14–33`.
- A guarda de nascimento deve comunicar a recusa à emissão que cria o pai e envia push. Hoje o rollback exige recusas registradas e ausência de perguntas ou identidades vivas. `app/chamados/services/disputa_emissao.py:728–763`.
- Sem pergunta viva, chamado vivo sozinho não prova cobrança. A tarefa de marco exigível sem pergunta publica ação do sistema, e a porta de calendário depende da oferta do juiz. `app/chamados/juizes.py:1745–1758`; `app/chamados/services/tarefa_do_dia.py:347–350,814–861`.
- O dia em `indefinida` não possui os protestos necessários ao c2. Dia em `furo` pode possuir protesto não cobrável, como pré-adoção ou régua degenerada, além das demais guardas. A primeira recusa efetiva no caso de origem está [nao verificado]. `app/escala/models.py:1770–1778`; `app/ponto/services/furos_sem_cobranca.py:35`; `app/chamados/reconciliador.py:998–1100`.
- A lista C11 exige pergunta viva, inexistência de rota, folga não definida e âncora terminal ou todas as vivas respondidas sem âncora. Suprimir perguntas sem endereçar a causa pode retirar o dia dessa lista. `app/escala/services/cadastro_realidade.py:535–560,579–608`.

Resultados completos e referências dos vereditos, guardas e testes foram encaminhados ao agente principal. [nao verificado]

## 18/12 14:12 · sessao 46a94e1ccb3c · O317 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: fechar a prova dos insumos, a baixa duravel e a ordem de travas | onde: app/ponto/services/fechamento.py:700

## BLOQUEIO

### B1 — A fotografia ainda omite insumos financeiros

Há duas divergências comprovadas entre a fotografia e os leitores da lavra.

- **HE revogada.** A fotografia registra somente decisões vigentes. O motor também carrega recusas do sistema revogadas e usa a presença de `estado='nao'` para decidir o pagamento da folga em feriado. Uma recusa revogada pode, portanto, distinguir dois estados financeiros que possuem a mesma fotografia. Produtores de produção em `recusar_ponta_pequena` e `revogar_recusa_do_sistema`. `app/ponto/services/fechamento.py:700` · `app/ponto/motor_calculo_v2.py:1585–1589,1652` · `app/ponto/portas/he.py:410,542`
- **D11 — certeza da escala.** A partição financeira da folga consulta A2/A8, calculadas pelo pareamento histórico completo. A fotografia recorta batidas, células e vínculos. A conferência posterior compara furos e sobras, mas deixa de conferir a certeza da escala utilizada na partição financeira. Os produtores de alterações desse universo incluem anotação, retratação e restauração de batidas. `app/ponto/calculador/regras.py:398–429` · `app/escala/services/escala_certa.py:38–45` · `app/ponto/services/esmeril_espelho.py:66–75,104–111` · `app/ponto/turnos.py:3158–3225` · `app/ponto/services/fechamento.py:744–755` · `app/ponto/registro_batida.py:315,377,389`

A omissão dos leitores está demonstrada pelo código. Uma reprodução com perda financeira no mesmo ato, pelas entradas de produção, permanece **[nao verificado]**.

### B2 — O consumidor durável mudou de comportamento entre atos independentes

Na main apresentada no x_1, o consumidor baixava o pedido quando havia `lavrados` ou veto definitivo. A candidata exige uma entrada em `lavras_completas`, cuja publicação agora depende também de grade completa e sucesso do oráculo aplicável. `x_1_diff.patch` · `app/chamados/reconciliador.py:1652–1663` · `app/ponto/services/fechamento.py:1777–1798`

Uma grade indisponível pode deixar o mensal e a diária motor gravados. Uma recusa de procedência do oráculo também permite esse resultado. Em ambos os casos, o pedido fica disponível para nova tentativa, inclusive quando a deficiência é permanente. O consumidor admite cinco tentativas. Isso abre caminho para lavras adicionais entre atos independentes, inclusive em exportadas fora da GUARDA_COMPETENCIA. `app/ponto/services/fechamento.py:1577–1588,1761–1798` · `app/chamados/reconciliador.py:1433,1473,1617,1663`

Ocorrência e quantidade em produção **[nao verificado]**.

### B3 — A correção retroativa introduz inversão de travas

O novo atomic externo prolonga a trava decorrente do `UPDATE` de EscalaColaborador. A regeneração subsequente pode adquirir Empresa e Colaborador enquanto conserva essa trava. A correção pelo Plano de Folgas adquire Empresa, Colaborador e EscalaColaborador nessa ordem. Existe, portanto, um ciclo possível de espera entre as duas entradas de produção. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165,212–245` · `app/colaboradores/services/vinculo.py:1012–1019` · `app/ponto/portas/celula.py:269–281` · `app/escala/views_plano_folgas.py:115–124`

O atomic também abrange julgamentos capazes de enviar push real à supervisão. Uma exceção posterior na regeneração futura pode reverter a correção depois do envio. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:240–248` · `app/colaboradores/services/pos_vinculo.py:80` · `app/ponto/services/cartorio.py:2110,2154` · `app/ponto/management/commands/detectar_ausencias.py:790–799` · `app/chamados/push_utils.py:40,110`

Deadlock e notificações sobre correções revertidas em produção **[nao verificado]**.

## FILA

- **F1 — Fronteiras anteriores de autocommit.** O `aplicar_col900 --reverter` continua percorrendo dias individualmente, sem atomic externo. Dois dias alterados da mesma competência podem produzir duas lavras. Os julgamentos avulsos de cartório, vigia e correções por dia também permanecem sujeitos às respectivas fronteiras transacionais. Essa multiplicidade antecede a O317. `app/ponto/management/commands/aplicar_col900.py:174–189` · `app/ponto/portas/celula.py:1395` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/services/vigia_de_hora.py:183`
- **F2 — Empresa desatualizada nos despachos sem serialização.** A determinação da competência pode usar a instância capturada no agendamento. Isso já ocorria na main fornecida. A chave da cobertura contém a empresa, porém o problema anterior de escolha da competência permanece possível após transferência. `app/ponto/services/fechamento.py:2480–2488` · `app/chamados/services/validacao.py:817` · `app/ponto/portas/he.py:250`

## 1. Lavra perdida

| Situação | Verificação |
|---|---|
| Savepoint revertido | A publicação provisória pertence à fila transacional. A confirmação usa referências fracas aos registros sobreviventes. `app/ponto/services/efeito_mensal.py:55–65,83–92,105–113` |
| Falha da diária motor | O atomic financeiro é revertido e a cobertura fica indisponível. `app/ponto/services/fechamento.py:1715–1719,1777` |
| Falha do oráculo ou da grade | Impede a publicação da prova completa. `app/ponto/services/fechamento.py:1761–1784` |
| Dia futuro e passagem do tempo | A fotografia inclui hoje, marcas até agora, fim previsto, expiração, furos e sobras. A suficiência para todos os turnos históricos permanece [nao verificado]. `app/ponto/services/fechamento.py:679–717,739–755` |
| Troca de empresa | Chave composta e conferência da empresa sob a GUARDA. Ressalva F2. `app/ponto/services/fechamento.py:1054,1345–1353` |
| Ausência entre callbacks | A fotografia inclui ausências que intersectam a janela ampliada, inclusive pendentes. As aprovadas consumidas pelo mensal pertencem a esse universo. `app/ponto/services/fechamento.py:698,1088` · `app/ponto/turnos.py:2599–2623` |
| Cadastro e CCT | A fotografia inclui colaborador, empresa, vínculos, tipos, postos, parâmetros, convenções e sindicatos. `app/ponto/services/fechamento.py:691–713` |
| HE entre callbacks | A omissão das recusas revogadas constitui B1. `app/ponto/services/fechamento.py:700` |

Há ainda uma janela de falha acrescentada pelo diff. O contador `processados` aumenta antes da leitura do gravado, baixa dos pedidos e publicação. Uma falha nessas operações pode atingir o tratamento genérico de exceção depois do incremento. O retorno e o rollback efetivos nesse cenário permanecem **[nao verificado]**. `app/ponto/services/fechamento.py:1777–1810`

## 2. Censo dos produtores

| Família do x_6 | Cobertura observada |
|---|---|
| Batida, anotação, retratação e exclusão | Despacho comum capturado. `app/ponto/registro_batida.py:261,372,431` |
| Restauração | Contexto ativado na revisão síncrona. `app/ponto/services/fechamento.py:2594–2595` |
| Validação, aceite de folga e HE | Despacho comum, inclusive revogação síncrona. `app/chamados/services/validacao.py:636,817` · `app/ponto/portas/he.py:250,549` |
| Célula, troca, permuta, precedência e veredito | Despacho comum e captura dos rabos pós-commit. `app/ponto/portas/celula.py:626,812,1411,1586` |
| Vigência, âncora, ajuste automático, trabalho em feriado, município e cadastro futuro | Herdam a porta regeneradora. `app/escala/signals.py:73,125` · `app/escala/services/escala_auto_executor.py:101–107,144–147` · `app/colaboradores/services/vinculo.py:943,992,996` · `app/ponto/services/cadastro_futuro.py:65` |
| Gerador, passivo, REGEN e Plano de Folgas | Atomic do produtor ou passagem explícita do contexto. `app/ponto/management/commands/gerar_celulas.py:345–349` · `app/chamados/services/passivo_validado.py:431–447` · `app/ponto/portas/regen_exportada.py:284–286` · `app/escala/folgas.py:841–844` |
| E4B, ausência, geofence e julgamento adiado | Integração do contexto nas respectivas entradas. `app/chamados/services/foto_e4b.py:74–93` · `app/ponto/signals.py:313,350` · `app/ponto/services/cartorio.py:2437` |
| Pedido durável | Participa da cobertura, com a ressalva B2. `app/chamados/reconciliador.py:1653–1659` |

Ficam fora da cobertura as lavras explícitas de frota, chamadas diretas sem contexto, leituras, backfills exclusivamente diários e chamadas com relógio explícito. Essa exclusão está programada em `app/ponto/services/fechamento.py:808–811,937–941`.

A entrada `celula_veredito_velho --aplicar` desliga o recálculo explícito de frota. O teste R32 exercita os despachos do julgamento. `app/ponto/management/commands/celula_veredito_velho.py:119–122,164–177` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1321`

O aval integral de uma única lavra em todos os caminhos ainda fica impedido por B1, B2 e F1.

## 3. ContextVar e rollback

O token é restaurado em `finally`. A descoberta do contexto usa a fila da conexão, incluindo os efeitos mensais capturados. A confirmação ocorre quando a sentinela encontra os registros que sobreviveram à transação. `app/ponto/services/efeito_mensal.py:55–65,76–81,116–153`

Os caminhos síncronos examinados preservam esse ciclo de vida. Há testes de atos consecutivos, savepoint revertido, callbacks encadeados, autocommit e concorrência em duas threads. `app/chamados/tests/test_o317_b1_lavra_unica.py:797,922,939,962,1258`

Não encontrei vazamento entre atos nesses caminhos. Propagação para tarefas assíncronas externas e todas as configurações de request **[nao verificado]**.

## 4. Exportada

- **GUARDA_COMPETENCIA.** A prova é localizada antes do portão, mas a conferência que autoriza a supressão ocorre depois dos vetos, da ordem Empresa–Colaborador e da releitura da empresa. `app/ponto/services/fechamento.py:1050–1061,1317–1354`
- **REGEN.** Conserva o retrato posterior à lavra e a baixa pela chave confirmada. O retorno passa a trazer `chave_lavrada` incondicionalmente. `app/ponto/portas/regen_exportada.py:284–305,335`
- **`apos_lavra`.** A cobertura válida passa a satisfazer a obrigação síncrona e a diferida. `app/ponto/services/fechamento.py:2462–2467,2496–2504`
- **`pautas_dp`.** A cobertura reaproveita a pauta gravada na prova. O coletor passa a eliminar IDs repetidos. Consequência observável entre atos independentes **[nao verificado]**. `app/ponto/services/fechamento.py:787–793,2501`
- **Baixa durável.** A mudança entre atos independentes constitui B2. `app/chamados/reconciliador.py:1652–1663`

Igualdade financeira com a main e ausência de escrituras adicionais nas exportadas em produção **[nao verificado]**.

## 5. Atomic da correção retroativa

Além de B3, a promessa de rollback integral é condicionada à propagação da exceção. O pós-vínculo captura falhas individuais de julgamento e de apuração de furos. A própria correção registra dias barrados e prossegue. `app/colaboradores/services/pos_vinculo.py:83–98` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233–245`

O D12 verifica rollback quando a reconciliação lança uma exceção. Não demonstra rollback diante das falhas absorvidas internamente. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617–1655`

## 6. Custo

| Caminho | Custo adicional estático |
|---|---|
| Sem contexto | Zero consultas de fotografia e conferência. `app/ponto/services/fechamento.py:937–941,1055–1069` |
| Primeira lavra com contexto | Aproximadamente 28–30 consultas previstas na fotografia, mais três recargas, duas leituras do gravado, savepoints e eventuais travas e baixas. `app/ponto/services/fechamento.py:658–730,766,1063–1069,1792–1796` |
| Efeito coberto | Nova fotografia, leitura do gravado e nova conferência de furos e sobras. O custo depende também da história do colaborador. `app/ponto/services/fechamento.py:739–755` |

A frota direta permanece fora da fotografia individual. Um lote de despachos operacionais por pessoa paga esse custo por chave e novamente por solicitação coberta. A conferência de furos pode consultar o histórico por dia de falta. `app/ponto/services/fechamento.py:937–941,490–503,754`

O D11 fixa teto adicional de 60 consultas numa fixture de primeira lavra e testa a inserção de histórico antigo. O custo da conferência e o p95 da frota **[nao verificado]**. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457–1506`

## 7. Testes antigos e RED [nao verificado]

Pelo diff fornecido, os quatro testes antigos nomeados conservam suas asserções essenciais. [nao verificado]

- `test_dia_batida_c1` adapta a condição de entrada e o dublê do pedido, conservando as recusas e a exigência do instante da baixa. `app/chamados/tests/test_dia_batida_c1.py:109–160`
- `test_e4b_c5_sem_banco` acrescenta PK ao evento simulado. `app/ponto/tests/test_e4b_c5_sem_banco.py:975`
- `test_juiz_unico_eventos` conserva a chamada única e o efeito posterior, aceitando o novo argumento `ato` com `ANY`. `app/ponto/tests/test_juiz_unico_eventos.py:650–656`
- `test_feriado_previa_da_marca` acrescenta teste passando pela porta real e pela diária real. `app/colaboradores/tests/test_feriado_previa_da_marca.py:210–228`

A classe O317 usa relógio congelado, transações reais e observação do UPDATE mensal e da porta de diária. `app/chamados/tests/test_o317_b1_lavra_unica.py:42–43,94–111`

A pendência R37 continua sem testemunha específica. O teste denominado R36/R37 exige alteração de ata, recusa da prova e duas lavras. Falta demonstrar o julgamento efetivamente adiado com insumos conservados e dois despachos reduzidos a uma lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226–1255`

## 8. Volta f4

O pedido tardio dispara quando existe prova para a chave completa. A regeneração ordinária já recorria ao outbox quando havia cobrança e `mensal_no_outbox`. A ausência de despacho tardio para uma chave ainda sem prova conserva esse encaminhamento. `app/ponto/services/efeito_mensal.py:95–99` · `app/ponto/portas/celula.py:281,407–420,1545–1553`

Pedido que antes recebia baixa no próprio ato e agora passou a esperar exclusivamente a reconciliação **[nao verificado]**, ressalvada a mudança comprovada no consumidor, B2. [nao verificado]

As duas fixtures modificadas exercitam os caminhos pretendidos.

- Cerca do posto: edição real, chamado resolvido, ata restaurada para 540 minutos, dois despachos e uma lavra. O zero inicial e a impressão nula forçam a releitura. `app/chamados/tests/test_o317_b1_lavra_unica.py:1702–1731`
- Dublê E4B: executa o contexto real na fila simulada, exige identidade do ato entregue ao escritor e conserva a ordem das travas. A transação do dublê é simulada. `app/chamados/tests/test_e4b_c4v7_memoria.py:207–215,233,245–251`

## 9. Volta f5

| Causa | Verificação |
|---|---|
| Batida crua | Corrigida no universo local. Fotografia e escritor chamam `batidas_apuraveis` com os mesmos limites. Persiste a lacuna histórica B1. `app/ponto/services/fechamento.py:671–672,1080–1082` |
| Catálogo cru | A fotografia usa `vigente()`. Os leitores financeiros examinados usam efeitos e conjuntos desse catálogo. As outras consultas diretas encontradas pertencem ao cadastro e ao vigia. `app/ponto/catalogo/ausencias.py:249–279,293–336` · `app/ponto/models.py:855–857` · `app/folha/export.py:140` · `app/ponto/services/credito_parcial.py:23–31` · `app/ponto/services/vigia_ausencia.py:143` |
| B023 | `_cels_lote` preso pelo default keyword-only, com carga individual no ato e carga comum na frota. `_motor_orfa` recebe o lote corrente. `app/ponto/services/fechamento.py:1035,1067–1069,1177,1199–1204,1275` |
| CLASSIFICAR | Acrescentada a entrada `_insumos_da_lavra`. A igualdade do censo permanece exigida. `app/core/tests/test_medida_turno_do_par.py:440,637` |
| 72 → 73 | Uma asserção nova de tipo do contexto e ampliação dos argumentos da chamada única, conforme o diff apresentado. `app/chamados/tests/test_e4b_c4v7_memoria.py:249–251` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62` |

Os três casos f5 verificam a exclusão das retratadas, o catálogo efetivo e a identidade do lote por colaborador. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508,1542,1562`

O x_9 informa **1.008 testes verdes e seis falhas no RED agregado**, incluindo as três testemunhas f5. Suíte inteira, morte individual dos cinco mutantes, igualdade financeira e hash Git independente **[nao verificado]**. [nao verificado]

**Aval da fatia 2/2 retido pelos três bloqueios acima.**

## 18/12 14:04 · sessao 6c8d79f03583 · FERIADO-BOTAO-FAIXA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar interação no feriado sem ação | onde: app/colaboradores/tests/test_feriado_botao_cortado.py:196

## 1. Contrato do badge

**Confirmado nos três caminhos de produção.** O serviço inicializa `badges`, acrescenta primeiro `Feriado` e depois os demais badges. O campo `feriado` usa exatamente a mesma condição de pertencimento. `app/colaboradores/services/calendario.py:795-806,864-865`

- Ficha e aba Espelho do drawer — `app/colaboradores/views.py:2096,2116`.
- Drawer de diagnóstico — `app/colaboradores/services/drawer.py:126,157`.
- Relatório de furos — `app/relatorios/furos.py:184-188`.

Não encontrei produtor divergente. Se o contrato fosse violado, a faixa exibiria o primeiro badge disponível, mesmo sendo outro rótulo. Com a lista vazia, desapareceria. `app/templates/colaboradores/partials/_calendario_grade.html:99-104,164-166`

## 2. Fita e furos

**Identidade confirmada por inspeção do diff.** Fora do layout mês, as novas condicionais produzem os mesmos elementos, estilos e espaços literais da base. A comparação byte a byte por execução permanece [nao verificado]. `app/templates/colaboradores/partials/_calendario_grade.html:69,97-105,164-166`

O selo `UiGradeCalendarioTest` lê diretamente o texto do parcial. As verificações de quantidade de clamps e do `title` continuam satisfeitas pelo laço original. A nova faixa tem cobertura própria no teste de renderização. `app/colaboradores/tests/test_ui_grade_calendario.py:68-76,112-116` e `app/colaboradores/tests/test_feriado_botao_cortado.py:111-118`

## 3. Foco, popovers e corte

- A região sem ação recebe `tabindex="0"` e rolagem vertical. As marcações e seus gatilhos continuam presentes. `app/templates/colaboradores/partials/_calendario_grade.html:105,136-148`
- O componente de popover continua transferindo o painel para o `body`, posicionando-o pela geometria do gatilho e devolvendo o foco ao fechar. A interação efetiva no feriado sem ação permanece [nao verificado]. `app/static/js/popover-acao.js:110-168`
- O único rótulo produzido atualmente é `Feriado`. Um rótulo hipotético suficientemente longo poderia consumir a altura disponível e cortar a faixa ou reduzir a região rolável a zero, pois a faixa tem `flex:none`, quebra livre e nenhum limite de altura. `app/colaboradores/services/calendario.py:797` e `app/templates/colaboradores/partials/_calendario_grade.html:69,102-105`

## 4. Testes e RED [nao verificado]

Os testes usam o parcial real via `render_to_string`. A geometria usa Chromium, CSS do projeto, datas fixas e falha na ausência do navegador. `app/colaboradores/tests/test_feriado_botao_cortado.py:14-17,99-103,225-244`

O RED estrutural morde pela posição da faixa e pela existência da região rolável. O geométrico mede a faixa dentro da célula, acima da região e a possibilidade de atingir o botão antes e depois da rolagem. `app/colaboradores/tests/test_feriado_botao_cortado.py:203-214,37-57`

O anexo registra 103 testes verdes na candidata e sete falhas sem a cura, distribuídas pelos dois testes esperados. A linha exata de cada falha e a morte isolada dos dois mutantes permanecem [nao verificado]. `x_9_red.txt:1-9` [nao verificado]

Nenhuma asserção antiga foi retirada ou afrouxada no diff fornecido. `app/colaboradores/tests/test_feriado_botao_cortado.py:120-194`

## BLOQUEIO — 0

Nenhum bloqueio demonstrado pelo código e pelos anexos examinados.

## FILA — 1

Certificar foco, rolagem até as batidas e abertura do menu no feriado sem ação. O teste novo cobre sua estrutura, mas a sonda geométrica usa a ação oferecida e o smoke anterior exige essa oferta. `app/colaboradores/tests/test_feriado_botao_cortado.py:196-232` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:629-637`

**Limite da verificação:** hash e base Git [nao verificado]. A leitura foi realizada na cópia fornecida e nos anexos.

## 18/12 13:59 · sessao f1bb17fe6320 · MOTOR-LE-O-TURNO · construtor · origem=Code

**RESUMO: bloqueia 1** — construção seletiva entregue, com os casos N1–N9 e mutantes descritos no [r.md](r.md:1).

O bloqueio é o teto absoluto. Uma jornada prevista de 23 h produz teto de 27 h, e o O68b pode recuperar um par de 1.561 minutos. Corrigir esse caso exige resolver a incompatibilidade com a preservação do pós-passe (`app/ponto/turnos.py:89,1070-1083`).

Sintaxe dos oito arquivos Python conferida. Django, suíte, mutantes e DIFF de frota [nao verificado]. [nao verificado]

**Próximo:** certificação pelo Code e resolução do RED suplementar (`app/ponto/tests/test_teto_vira_aviso.py:121`).

## 18/12 13:50 · sessao f102ca76f3e8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: redesenhar | onde: app/ponto/motor_calculo_v2.py:1739

## 0. Decisão do LAÇO (c)

**DECIDIDO PELA LEI L-001, L-002, L-084 e CLAUDE.md:164-180: REDESENHAR | contestavel.**

O disparo procede. Os dois verificadores apontam `motor_calculo_v2.py` e a contagem passou de dois para quatro bloqueios. Entre eles, x_5 restringiu expressamente o comportamento autorizado nos dias L-084 à conservação do resultado da main. `x_2_laudo_c64.md:1`, `x_1_laudo_c71.md:1`, `x_5_aval_l084.txt:2`, `CLAUDE.md:212-225`. [nao verificado]

O redesenho deve concentrar a classificação da jornada na origem, conservar as fórmulas anteriores para a jornada recusada pela L-084 e retirar as alterações de precedência da ata que excedem o aval. A cura atual espalhou a exceção pelos consumidores e introduziu divergências entre o dia geométrico e o dia pago. `app/ponto/motor_calculo_v2.py:1688,1739,2118,2412,2954-2986`, `app/ponto/turnos.py:1811-1819`.

**QUANTO AFETA:** o dado entregue contém a medida anterior de 15 dias/814 minutos de pausa parcial e o caso de origem de col1023. A partição desses minutos pela L-084, a incidência individual dos novos bloqueios e a medida por competência permanecem [nao verificado]. A decisão de desenho é contestável até a medida exigida pelo corte do LAÇO. `x_5_aval_l084.txt:2-3`, `app/docs/CORTES.md:706`.

### Conferência individual dos bloqueios

| Bloqueio | Verdade no código | Origem | Alcance produtivo | Dinheiro | Destino |
|---|---|---|---|---|---|
| B1 — releitura v3 | Sim | Novo | Releitura em memória, sem chamador produtivo identificado | +30 trabalhados no controle | Saldo O280 |
| B1 — pontualidade | Sim | Novo | Porta de fechamento existente | Pode pagar a mais | Bloqueia |
| B1 — mínimo nominal | Sim | Novo | Cadastro e fechamento existentes | Pode indenizar a mais e reduzir HE | Bloqueia |
| B2 | Sim, parcialmente | Repetições antigas, integração nova incompleta | Motor produtivo | Repetição idêntica sem efeito monetário próprio | Bloqueia a entrega |
| B3 | Sim | Nova guarda sobre herança antiga | Porta produtiva sem ata | Pode pagar HE a mais | Bloqueia |
| B4 | Sim | Nova precedência, perda por `or None` preexistente | Porta da ata e fechamento | Pode pagar a menos ou alterar a atribuição | Bloqueia enquanto permanecer o delta |

Fundamentação e ressalvas de cada classificação a seguir.

### B1a — Releitura v3

- **(a)** Procede. A main media os segmentos internos novamente. A candidata pula essa medição quando `intra_devida` contém zero. No controle de 330 minutos brutos com 30 de pausa interna, a main v3 obtém 300 trabalhados; a c71 conserva 330 do v2. `app/ponto/calculador/periodo.py:307-358,747-763`, `app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, x_3, lado removido de `app/ponto/calculador/periodo.py:747`.
- **(b)** A divergência nasceu da guarda introduzida pela obra. `app/ponto/calculador/periodo.py:747`.
- **(c)** A busca estática de chamadores de `reler` encontrou a bateria de testes. A porta de lavra do calculador usa `rubricas_por_dia`. `app/ponto/tests/test_o280_bateria_da_lei.py:3629`, `app/ponto/services/fechamento.py:1513-1517`. Chamador produtivo dinâmico [nao verificado].
- **(d)** Há diferença de +30 minutos trabalhados em memória. Gravação financeira por essa releitura [nao verificado].
- **(e)** Segue para a O280, com seu esmeril O287. Retirar da candidata a alteração específica que quebra a equivalência com a main nesse controle. `app/docs/BACKLOG.md:1762,1770`, `CLAUDE.md:166-174`.

### B1b — Pontualidade

- **(a)** Procede. A Zona 5 escolhe os períodos correspondentes aos marcos de cada bloco. A guarda diária retorna zero antes de avaliar esses marcos. `app/ponto/motor_calculo_v2.py:2412-2416,3518-3573`.
- **(b)** A guarda diária é nova. A main julgava as duas pontas do período pelos marcos recebidos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:2238,3366`.
- **(c)** Alcança a produção pelo fechamento e pelo motor Partido. `app/ponto/services/fechamento.py:397-418`, `app/ponto/motor_calculo_v2.py:3463,3570`. Execução da geometria adversarial com ata real [nao verificado].
- **(d)** Paga a mais quando elimina atraso ou saída antecipada que sobreviveriam ao teto L-093. Esses descontos alimentam o mensal. `app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`.
- **(e)** Bloqueia. A obra deve conservar a pontualidade da main no recorte autorizado. A revisão geral do marco L-084 permanece na fila da MOTOR. `x_5_aval_l084.txt:2`, `x_4_aval_1135.txt:1`, `app/docs/BACKLOG.md:2538`.

### B1c — Mínimo nominal

- **(a)** Procede. A leitura antiga sem data consultava `pausas_do_dia(date.today())`, somava as pausas quando havia mais de uma e, nos demais casos, lia o primeiro par escalar. A candidata soma todas as pausas nominais. `app/ponto/juiz_batida.py:136-161`, x_3, lado removido de `app/ponto/juiz_batida.py:134`.
- **(b)** A mudança nasceu nesta obra. O `minimo_main` recebe o nominal já alterado. `app/ponto/motor_calculo_v2.py:939-943,2123-2145`.
- **(c)** O override diário pode excluir a segunda pausa nominal, e o cadastro passa pelo `save()` com `full_clean()`. `app/escala/models.py:290-317,335-354,676-703,920-934`. Ocorrência concreta na frota [nao verificado].
- **(d)** Pode indenizar a mais. A indenização maior também pode elevar o limite de HE e reduzir a HE paga. `app/ponto/motor_calculo_v2.py:1975-2013,2142-2145`, `app/ponto/services/fechamento.py:1271`.
- **(e)** Bloqueia. Restaurar a leitura sem dia da main para o contrato legado e conservar a leitura explícita da jornada para a regra nova. A mudança geral do nominal já tem registro próprio. `app/docs/BACKLOG.md:2953`.

### B2 — Julgamento único incompleto

- **(a)** Procede quanto à mesma pergunta repetida. A alimentação grava somente a resposta positiva. A janela e a tolerância podem perguntar novamente. O CE volta à janela sem entregar as bordas já julgadas. `app/ponto/motor_calculo_v2.py:1688-1692,1761-1769,2412-2416,4019`.
- **(b)** A main já continha julgamentos por par e por dia, além da segunda leitura da entrada no CE. A novidade é a classificação antecipada que conserva apenas os positivos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1732,3848`.
- **(c)** Alcançável pelo CE e Comercial usados no fechamento. `app/ponto/motor_calculo_v2.py:3765,4019-4024`, `app/ponto/services/fechamento.py:397-418`.
- **(d)** Repetir uma comparação idêntica e pura conserva seu resultado monetário. A segunda passagem pelo clipador pode republicar a acusação acima do teto. `app/ponto/motor_calculo_v2.py:2357-2373,1845-1855,4020`.
- **(e)** Bloqueia pelo contrato de integração do juiz único. Comparações de blocos com marcos efetivamente diferentes devem continuar existindo. `app/docs/LEIS.md:60,118`, `CLAUDE.md:164-180`.

### B3 — Herança libera a janela de outro dia

- **(a)** Procede. `_dia_do_turno_do_par` entrega o dia geométrico, mas o retorno antecipado da janela consulta `dia_jornada`, que pode ter sido herdado. `app/ponto/motor_calculo_v2.py:1033-1048,1737-1741,2891-2897`.
- **(b)** A herança existia na main. A guarda que cruza as duas respostas é nova. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1717,2685`.
- **(c)** Existe caminho produtivo sem célula e sem ata aceita. O fechamento apura a fatia e o vínculo entrega os marcos por dia. Com ata aceita, a guarda da linha 2891 impede o contraexemplo específico. `app/ponto/services/fechamento.py:285-333,397-418`, `app/escala/models.py:1245-1275`, `app/ponto/motor_calculo_v2.py:2890-2897`.
- **(d)** No contraexemplo de x_1, a dispensa indevida pode conservar 60 minutos anteriores ao marco do segundo dia. Na agregação comercial proposta no RED abaixo, são 60 minutos adicionais de HE. `app/ponto/motor_calculo_v2.py:1739,1840-1855,3864-3874`. Execução e incidência na frota [nao verificado].
- **(e)** Bloqueia pela L-097 e por regressão da volta. A revisão estrutural da herança pertence à MOTOR-LE-O-TURNO. `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:2538`.

### B4 — Precedência da ata

- **(a)** Procede. A c71 reserva as batidas antes de verificar a L-084. A ata recusada pela L-084 pode impedir a reivindicação seguinte. `app/ponto/turnos.py:1811-1823`.
- **(b)** Na main, o descarte L-084 ocorria antes de `_dias` receber a ata. O `or None` já existia, mas agora pode receber um dicionário vazio contendo recusas. x_3, lado removido de `app/ponto/turnos.py:1708`, `app/ponto/motor_calculo_v2.py:555`.
- **(c)** A porta real do fechamento fornece os papéis ao pareador e conserva as recusas no contexto do ato. A perda no pareador existe, mas a leitura direta de `periodos_do_dia` ainda pode recuperar a recusa nesse contexto. `app/ponto/services/fechamento.py:398-418`, `app/ponto/juiz_batida.py:254-261,397-400`, `app/ponto/turnos.py:1510-1511`. Geração efetiva da ordem inversa das atas na frota [nao verificado].
- **(d)** Pode perder o par da segunda ata, pagando a menos. O efeito depende dos papéis gravados, da geometria remanescente e da atribuição de jornada. `app/ponto/motor_calculo_v2.py:677-755`, `app/ponto/adaptador_motor.py:54-79`. Valor financeiro efetivo [nao verificado].
- **(e)** Bloqueia enquanto permanecer a alteração. Restaurar a precedência da main. A classe ata versus pausa em L-084 deve ser registrada em ATA-X-TURNO-PAUSA, conforme o item 3 do aval. `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930`.

## 1. Os 90 minutos de HE do quesito 4

**São consequência da regra já decidida.**

O aval x_6 item 2 manda descontar a parte alcançada da pausa e apurar o excedente pela regra normal da HE. O aval x_4 restringe a obra MOTOR. O x_5 protege os dias L-084, cuja condição exige as duas pontas a mais de 180 minutos. `x_6_aval_0900.txt:1`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:2`, `app/docs/LEIS.md:118`.

| Medida | Main | Regra decidida |
|---|---:|---:|
| Minutos dentro da janela | 480 | 480 |
| Pausa descontada | 0 | 30 |
| Trabalhado | 480 | 450 |
| Indenização | 120 | 0 |
| Limite de HE | 480 | 360 |
| HE paga | 0 | 90 |
| Fora da janela | 60 | 60 |

Fontes da conta: `app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`, `app/ponto/motor_calculo_v2.py:1975-2013,2176-2201,3864-3874`, x_3, lado removido de `app/ponto/motor_calculo_v2.py:3506`.

A HE de 90 está dentro da janela. Os 60 minutos de ponta permanecem fora dela. `app/ponto/motor_calculo_v2.py:3711-3720,3864-3874`.

**Cadastro:** a pausa além do fim deve ser recusada na origem pela MENOS-E-MAIS. A validação dos horários escalares já impõe a geometria interna da pausa. O caminho de `horarios_por_dia` verifica presença e piso, mas permite a classe de geometria examinada. `app/escala/models.py:625-670,676-703,762-770`, `CLAUDE.md:175-180`.

Para esta fatia, o aval manda medir os cadastros existentes e entregar a lista ao admin. Uma futura correção da validação deve aproveitar `TipoEscala.clean` e sua guarda de geometria. `x_6_aval_0900.txt:1`, `app/docs/LEIS.md:124`. Quantidade desses cadastros nos 45 colaboradores [nao verificado].

## 2. Forma da cura

A L-084 participa dos seis sítios indicados.

| Sítio | Referência |
|---|---|
| Alimentação das bordas | `app/ponto/motor_calculo_v2.py:1671-1698` |
| Janela | `app/ponto/motor_calculo_v2.py:1737-1769` |
| Tolerância | `app/ponto/motor_calculo_v2.py:2412-2416` |
| Segunda leitura do CE | `app/ponto/motor_calculo_v2.py:4019` |
| Calculador, pela mesma régua e pela releitura | `app/ponto/calculador/regras.py:113,274`, `app/ponto/calculador/periodo.py:747` |
| Ata | `app/ponto/turnos.py:1818-1819` |

Além deles, a grade consulta o predicado e o fechamento do turno contém a comparação antiga. `app/escala/utils.py:641`, `app/ponto/turnos.py:1450`.

### Ponto de origem

`app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, na preparação das bordas cruas, depois da atribuição e antes da janela e da pausa. `app/ponto/motor_calculo_v2.py:2954-2986`.

Ali já existem as bordas ordenadas e a saída posicional fornecida pelo juiz. A rotina `_alimentar_l084_do_dia` pode publicar a resposta completa, inclusive **False** e a ausência de elementos para julgar. `app/ponto/motor_calculo_v2.py:1671-1698,2971-2982`.

O desenho deve distinguir a pergunta diária das perguntas legítimas sobre marcos próprios de um período. Um booleano diário usado indiscriminadamente voltaria a eliminar a pontualidade da Zona 5. `app/ponto/motor_calculo_v2.py:3518-3573`.

### O que sai

1. A guarda da janela pelo dia pago. A janela consome a resposta relativa às bordas e aos marcos da sua origem geométrica. `app/ponto/motor_calculo_v2.py:1737-1739`.
2. O retorno diário indiscriminado da tolerância. As comparações idênticas reutilizam a resposta, inclusive negativa. Os blocos com marcos próprios conservam o julgamento legado. `app/ponto/motor_calculo_v2.py:2412-2416,3570`.
3. A nova leitura da janela no CE. A entrada efetiva já foi carimbada no cálculo anterior, e a publicação da chegada acima do teto pertence ao clipador. `app/ponto/motor_calculo_v2.py:1845-1855,3346-3351,4019-4024`.
4. A reserva tardia da ata, o conjunto `reivindicadas` introduzido para ela e o sexto elemento de `_dias`. Restaurar a ordem antiga usando o mesmo `_cadastro_nao_descreve`. `app/ponto/turnos.py:1710-1720,1741-1744,1811-1823`.
5. A substituição do mínimo nominal legado e a alteração da releitura v3 no dia recusado. `app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:2123-2130`, `app/ponto/calculador/periodo.py:747`.

Esse desenho resolve a causa de B2/B3 e permite retirar as regressões de B1/B4. A quantidade final de linhas e a equivalência integral com a main dependem do diff e dos REDs da c72 [nao verificado].

**Limite do escopo:** preservar D1, a publicação do dia já reconhecido necessária à pausa, conforme x_7. A reforma geral da precedência, do pareamento e da herança é matéria das obras existentes ATA-X-TURNO-PAUSA e MOTOR-LE-O-TURNO, respeitando a fatia 1/N de x_4. `x_7_clausulas.md:11-13`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930,2132,2538`.

## 3. Sonda somente leitura

A sonda abaixo usa a porta real de fechamento, o universo oficial e as janelas por empresa. Compara a c71 com quatro alterações isoladas em memória e uma variante específica da recusa vazia. Mede B2 pela repetição da pergunta negativa idêntica.

Os deltas são **c71 menos contrafactual**, em minutos. Cada rubrica é apresentada separadamente. Os contrafactuais isolam os defeitos examinados, conforme os hunks removidos de x_3. A incidência financeira integral contra a main exige o DIFF oficial. `app/ponto/services/fechamento.py:505-568,648-676,1383-1389`, `app/docs/LEIS.md:159`.

Execução da sonda [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import datetime
import inspect
import logging
from collections import Counter, defaultdict
from textwrap import dedent
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
import ponto.turnos as t
from ponto.janelas import janela_fechamento
from ponto.services import dia_pago
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
)

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase
loc = m.localizar

real_mes = MB.calcular_mes
real_f = recalcular_fechamento_mes
real_p = m._periodos_pelo_marco
real_juiz = MB._cadastro_nao_descreve
real_alimenta = MB._alimentar_l084_do_dia
real_janela = MB._janela_do_dia
real_tolerancia = MB.aplicar_tolerancia
real_intervalo = MB._intervalos_da_jornada
real_ata = t.papel_por_minuto_da_ata
real_g = m.turnos_via_autoridade

# x_3, leitura nominal removida da main.
hoje = datetime.date.today()

def nominal_main(te):
    if te is None:
        return 0
    try:
        pausas = te.pausas_do_dia(hoje) or ()
    except Exception:
        pausas = ()
    def duracao(a, z):
        return ((z.hour * 60 + z.minute)
                - (a.hour * 60 + a.minute)) % 1440
    if len(pausas) > 1:
        total = sum(duracao(a, z) for a, z in pausas)
        if total:
            return total
    a = getattr(te, 'hora_inicio_intervalo', None)
    z = getattr(te, 'hora_fim_intervalo', None)
    if a and z:
        total = duracao(a, z)
        if total:
            return total
    return int(getattr(te, 'intervalo_duracao_min', None) or 0)

# Recompilação somente em memória. Recusa fonte diferente da c71.
def editar(funcao, substituicoes, adicionais=None):
    fonte = dedent(inspect.getsource(funcao))
    for antigo, novo in substituicoes:
        if fonte.count(antigo) != 1:
            raise RuntimeError('fonte divergente: ' + funcao.__name__)
        fonte = fonte.replace(antigo, novo, 1)
    globais = dict(funcao.__globals__)
    globais.update(adicionais or {})
    namespace = {}
    exec(compile(fonte, '<sonda-c71>', 'exec'), globais, namespace)
    return namespace[funcao.__name__]

guarda_pont = (
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):\n"
    "        return 0.0, 0.0\n"
)

pont_main = editar(real_tolerancia, [(guarda_pont, '')])

nom_main = editar(real_intervalo, [(
    'return max(self.intrajornada_cadastrada, '
    'piso_intervalo_art71(previsto))',
    'return max(nominal_main(self.escala), '
    'piso_intervalo_art71(previsto))',
)], {'nominal_main': nominal_main})

# B3: muda exclusivamente a chave da guarda antecipada.
jan_origem = editar(real_janela, [(
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
    "    if dia in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
)])

# B4: recoloca o descarte antes da publicação em _dias.
guarda_ata = (
    "        if len(_dd) == 2 and "
    "_MB._cadastro_nao_descreve(_MB, *_dd):\n"
    "            continue\n"
)
ata_main = editar(real_ata, [
    (guarda_ata, ''),
    ('        _dias[_d] = ', guarda_ata + '        _dias[_d] = '),
])

# B4, efeito isolado da perda da recusa no pareador.
g_sem_perda = editar(real_g, [(
    'intra_max_s=motor.AUT_INTRA_MAX_S) or None',
    'intra_max_s=motor.AUT_INTRA_MAX_S)',
)])

MODOS = {
    'c71': None,
    'B1_pont': (MB, 'aplicar_tolerancia', pont_main),
    'B1_nominal': (MB, '_intervalos_da_jornada', nom_main),
    'B3': (MB, '_janela_do_dia', jan_origem),
    'B4': (t, 'papel_por_minuto_da_ata', ata_main),
    'B4_recusa_vazia': (m, 'turnos_via_autoridade', g_sem_perda),
}

# Rubricas independentes. As HE noturnas e de feriado
# são subconjuntos, portanto ficam fora da soma de HE.
CAMPOS = (
    'minutos_trabalhados',
    'minutos_atraso',
    'minutos_saida_antecipada',
    'minutos_intrajornada_indenizada',
    'minutos_extra_50',
    'minutos_extra_100',
    'minutos_fora_janela',
    'minutos_noturnos_legais',
    'intra_devida',
)

universo = set()
vistos = {modo: set() for modo in MODOS}
valores = {modo: {} for modo in MODOS}
exposicao = defaultdict(dict)
falhas = set()

def quadro(f, codigo):
    while f is not None and f.f_code is not codigo:
        f = f.f_back
    return f

def minutos(e, s):
    if e is None or s is None:
        return 0.0
    return max(0.0, (loc(s) - loc(e)).total_seconds() / 60)

def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')

def conferir_sitio(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    if trecho not in linhas[numero - inicio]:
        raise RuntimeError('sitio mudou: ' + funcao.__name__)

conferir_sitio(real_f, 1389, 'leitura[colab.pk]')
conferir_sitio(real_p, 677, 'periodos_do_dia')
conferir_sitio(real_ata, 1812, 'atas_recusadas.add')
conferir_sitio(real_janela, 1739, '_l084_do_dia_acusado')
conferir_sitio(real_tolerancia, 2412, '_l084_do_dia_acusado')

def rodar(me

[truncado em 20000 de 39968 caracteres]

## 18/12 13:46 · sessao 44b23ef5f640 · - · - · origem=Ronald (tmux)

**B1: três divergências procedentes, duas com alcance financeiro pela porta de produção.**

- **Releitura v3:** main recalculava a pausa interna; c71 pula quando `intra_devida=0` (x_3, `app/ponto/calculador/periodo.py:747-763`). O caso `14:40–23:00`, E08/S10:30/E11/S13:30, dá 330 trabalhados no v2 e 300 na releitura antiga, com indenização zero (`app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, `app/ponto/calculador/periodo.py:307-358`). Censo estático encontra `reler` somente na bateria, enquanto a lavra do oráculo usa `rubricas_por_dia` (`app/ponto/services/fechamento.py:1513-1517`). Sem alcance financeiro da releitura demonstrado, saldo para O280/O287 (`app/docs/BACKLOG.md:1762,1770`), conforme `CLAUDE.md:161-174`.
- **Pontualidade:** c71 introduziu retorno diário zero antes do julgamento do período (`app/ponto/motor_calculo_v2.py:2412-2416`). A Zona 5 fornece os marcos específicos de cada par (`app/ponto/motor_calculo_v2.py:3518-3573`). Se o teto L-093 permitir desconto, a candidata paga a mais por desconto omitido (`app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`). Bloqueia. O alcance preciso do contraexemplo abaixo pela ata real [nao verificado].
- **Mínimo nominal:** main consultava `pausas_do_dia(date.today())` e somava somente quando havia duas pausas (x_3, lado removido). C71 soma as nominais (`app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:939-943,2123-2145`). O override não herda a segunda pausa (`app/escala/models.py:290-317`). Cadastro real passa pelo `save/full_clean` (`app/escala/models.py:920-934`). Pode indenizar a mais, ou reduzir HE pelo limite acrescido (`app/ponto/motor_calculo_v2.py:1975-2013`). Bloqueia, impacto real [nao verificado].

**REDs**

- V3, reproduzir o caso c69 e chamar `reler`, exigindo 300 trabalhados, 30 desconto e I0. Mutante recoloca a guarda de `intra_devida` no dia L-084 (`app/ponto/calculador/periodo.py:747-763`).
- Partido, cadastro 08–12 +14–18, previsto 480, janela desligada. E03/S04/E09/S10/E14:30/S16/E20/S21:20. Bordas L-084, trabalho 290, Zona 5 main compara E09 e E14:30 com os marcos P1/P2, atraso bruto 90 e antecipada 240. Teto 190, rateio esperado atraso 51,82 e antecipada 138,18. Mutante reinstala guarda diária. Provar cadastro, ata e batidas pela porta real antes de afirmar o RED (`app/escala/utils.py:217-252,633-689`, `app/ponto/motor_calculo_v2.py:3518-3573,1320-1342`).
- Comercial, cadastro 14–23, pausas escalares 16–16:30 e 19–20, override para weekday do relógio de execução com pausa 16–17. E06/S13, previsto ≥420. Main I60 por piso e campo nominal de 30; candidata I90. HE0 em ambos. Mutante soma nominal no leitor sem data. Restaurar a semântica antiga de consulta sem data em `app/ponto/juiz_batida.py::intervalo_cadastrado`, preservando consulta diária explícita (`app/ponto/juiz_batida.py:136-161`, `app/ponto/motor_calculo_v2.py:2130-2145`). Execução [nao verificado].

**HE de 90 minutos:** decidida por x_6 item 2. O trecho de 30 minutos alcançado sai dos 480 da janela, previsto 360, HE50 de 90 e pendência de 60 (`app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`). X_5 só exclui a pausa cadastrada em L-084, que exige ambas as pontas acima de 180 (`app/docs/LEIS.md:118`). O cadastro escalar já recusa pausa fora do turno (`app/escala/models.py:625-670`). HPD valida presença e piso, mas não geometria das pontas (`app/escala/models.py:594-623,676-703,762-770`). MENOS-E-MAIS manda trava na origem e aviso (`CLAUDE.md:175-180`), e x_6 manda lista do admin sem mecanismo novo.

Nenhuma pergunta de lei.

## 18/12 13:46 · sessao 526d75544705 · - · - · origem=Ronald (tmux)

**B4 procedente, regressão desta obra, bloqueando o pouso até a retirada do delta.** A main descartava a ata L-084 antes da reivindicação. A c71 reserva batidas mesmo quando silencia todos os papéis, podendo recusar a ata seguinte. `x_3`, hunk `turnos.py:1708`; `app/ponto/turnos.py:1710-1720,1741,1811-1823`.

O `or None` é anterior, mas a possibilidade de mapa vazio contendo recusas nasceu nesta obra. No fechamento, a recusa continua disponível no contexto do ato, embora se perca no pareamento. Portanto, a perda de recusa não é universal. `app/ponto/motor_calculo_v2.py:555,677`; `app/ponto/services/fechamento.py:404-418`; `app/ponto/juiz_batida.py:254-261,397-400`; `app/ponto/turnos.py:1510-1511`.

**RED pela porta real:** repetir a fixture c65 com vínculos contíguos, duração 60, marcos D−1 23:00–11:30 e D 03:00–08:00, batidas D 04:00 S e 08:00 S. A primeira ata tem deltas 300/210, a segunda 60/0. Confirmar ambas as atas, exigir publicação E/S e nenhuma recusa de D. A c71 pode deixar os dois S avulsos e negar a reposição pela ata, perdendo um par bruto de 240 minutos. Execução e resultado líquido [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:927-989,1164-1205`; `app/escala/utils.py:217-252,663-669,1094-1116`; `app/ponto/motor_calculo_v2.py:639,672,677,693`; `app/ponto/adaptador_motor.py:54-79`.

A flag da grade antiga é uma porta configurável, com default da nova grade. Incidência na frota [nao verificado]. `app/config/settings/base.py:160-166`; `app/escala/utils.py:2245-2251`.

**Cura de redução:** restaurar o descarte anterior à reivindicação, usando o predicado existente. Apagar `reivindicadas` e o sexto elemento da tupla `_dias`. Mutante recoloca a guarda depois da reserva. A expectativa c65 de recusar a segunda ata L-084 precisa ser revista, pois a main a excluía da disputa. Preservar separadamente D1, publicação do dia reconhecido necessária à pausa. `app/ponto/turnos.py:1710-1720,1741,1811-1823`; `app/ponto/tests/test_intervalo_pre_assinalado.py:1203`; x_7.

O aval x_5 item 3 destina a classe ata/pausa L-084 a **ATA-X-TURNO-PAUSA**, só registrada. A revisão geral do dia e precedência do turno segue as fatias existentes de MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:1930,2132,2538`. O retorno ao comportamento da main resolve a regressão sem inventar autoridade ou precedência. `CLAUDE.md:164-180,191-192`; `app/docs/LEIS.md:59-60,118,121,124`.

## 18/12 13:46 · sessao c369ea20ba8f · - · - · origem=Ronald (tmux)

**B2 confirmado parcialmente.** A c71 acrescentou classificação diária e conserva apenas decisões positivas. Repete a avaliação negativa na janela, na tolerância e no CE. A main já repetia avaliações de par e a leitura da janela no CE. A repetição idêntica não altera dinheiro isoladamente, mas impede certificar a integração do juiz único. Bloqueia a entrega da fatia. `app/ponto/motor_calculo_v2.py:1688-1692,1761-1769,2412-2416,4019`; `CLAUDE.md:164-180`; x_3, lado removido.

**B3 confirmado.** A janela ancora os marcos no dia geométrico, mas dispensa o recorte pelo dia atribuído para pagamento. A regra de herança já existia. A dispensa cruzada nasceu na obra. `app/ponto/motor_calculo_v2.py:1033-1048,1738-1740,2891-2897,2960-2986`.

O cenário comercial de x_1 tem caminho produtivo sem ata, com vínculo vigente e HPD. A porta de fechamento cobre explicitamente dias sem célula e o vínculo consulta os marcos do template por dia. `app/ponto/services/fechamento.py:285-333,397-418`; `app/escala/models.py:335-352,1245-1275`.

RED proposto, D=09/11/2026 e D+1=10/11/2026. Comercial 5x2, mesma vigência, flag True, D 08–17 com pausa 14–15, override D+1 04–12 com pausa 08–09. Janela ativa, piso zero, extra declarada zero e nenhuma decisão. Batidas E15/S23 e E03/S11. D+1 herda D, porém a janela continua julgando D+1. O segundo par deve ter 420 trabalhados e 60 fora da janela. A c71 admite 480/0. Na agregação comercial, o delta é +60 HE paga, contra a main, mantendo as demais condições. `app/ponto/motor_calculo_v2.py:2819,2891-2897,3790,3864-3874`; `app/ponto/janela_he.py:125-136`. Execução, incidência e valores efetivamente gravados [nao verificado]. Bloqueia pela L-097 e pela regressão introduzida.

Mutante B3: restaurar a guarda da linha 1739 pelo dia pago, exigindo que o RED morda no recorte, HE e pendência do motor. Não alterar a herança geral, cujo destino é MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:2538`; x_4.

**Desenho:** preparar a avaliação diária nas bordas já julgadas, antes da janela e da pausa, em `MotorBase.calcular_mes:2954-2982`. Memorizar também False e ausência de elementos. Preservar avaliações por período quando seus marcos forem efetivamente distintos. CE deve ler `periodo.efetivo_entrada`, publicado no cálculo original, dispensando a segunda leitura da janela. `app/ponto/motor_calculo_v2.py:3346-3351,4019-4024`.

Um indicador diário não resolve por si só os julgamentos por bloco do Partido, a releitura v3, o mínimo nominal ou a precedência da ata. `app/ponto/motor_calculo_v2.py:2134-2169,3520-3572`; `app/ponto/calculador/periodo.py:747`; `app/ponto/turnos.py:1811-1819`.

Censo e instruções para a sonda enviados ao agente principal. Nenhuma execução de teste, acesso a banco ou mutação de arquivo foi realizada. [nao verificado]

## 18/12 13:43 · sessao 582cba4aa017 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: construir os RED da 1/N e medir o DIFF seletivo das comps 10, 11 e 12 | onde: app/ponto/turnos.py:1453

## A. Conferência do aval

**AVAL CONFERIDO — MOTOR-1N-ALCANCE-E-DOBRA-1812-1320.** O corte Ronald resolve as duas questões que ficaram abertas no MOTOR-REDUZ, respeitando a LEI-AKITA 9 e a L-123. A cura passa a abranger a classe autorizada, e a dobra devida pelo ciclo recebe a exceção expressa no PRONTO financeiro. `x_1_aval.txt:1-4`, `CLAUDE.md:31-32`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:146`.

| Referência | Conferência |
|---|---|
| HJ026-DOMINGO-1712-1705 | Existe, de 17/12, com os dez domingos e 2.404 min. `app/docs/CORTES.md:707`. |
| TETO-VIRA-AVISO-1712-1805 | Existe, autoriza a cura pela regra e conserva as 26 h. `app/docs/CORTES.md:710`. |
| PAR-PELO-TURNO-V6 | Existe, de 23/11, com o teto diário convertido em aviso. `app/docs/PROMPTS.md:2852`. |
| COMP11-SEM-TRAVA-1712-1845 | Existe, autoriza o recálculo da 10 e 11 pela L-113. `app/docs/CORTES.md:714`. |
| MOTOR-REDUZ-1812-1135 | Confirmado pelo recorte fornecido. `x_8_recorte_vivo.md`, PROMPTS:3995. |
| MOTOR-1N-ALCANCE-E-DOBRA-1812-1320 | Confirmado pelo recorte fornecido, com registro às 13:35 do aval das 13:20. `x_8_recorte_vivo.md`, PROMPTS:4001. |
| BACKLOG:2538 | Existe na cópia e contém a MOTOR-LE-O-TURNO. A atualização dos dois avais de 18/12 consta do x_8. `app/docs/BACKLOG.md:2538`. |
| DOIS-DAS-OITO, col988, 472 min | Consta do aval x_2. Confirmação independente [nao verificado]. |

A cópia contém os registros anteriores de 17/12. Os registros posteriores são comprovados pelo x_8 fornecido. A identidade Git do hash permanece [nao verificado].

### Competência 10

O rótulo **exportada** de x_5 está incorreto perante o dado mais recente. A sonda das 12:44 informou zero TXT, pagamento manual e holerite publicado. O próprio cadastro da guarda documenta a mesma situação e a retirada da competência 10. `x_8_recorte_vivo.md`, RELATO:5, `app/ponto/services/fechamento.py:39-53`.

Pela L-113, o mensal pode recalcular. A diferença entre devido e pago manualmente vai ao DP. Permanecem a trilha, a preservação dos TXT anteriores quando existirem e o DIFF exigido pelo aval antes do opus final. `app/docs/LEIS.md:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`, `x_1_aval.txt:4`.

A única competência guardada é 09/2026. `app/ponto/services/fechamento.py:39-53`.

## B. Critério e encaixe

**Juiz existente confirmado.** `turno_cruza_meia_noite(hi, hf)` responde à pergunta sobre a escala prevista. Retorna verdadeiro quando os dois marcos existem e `hf <= hi`. Também contempla a jornada de 24 h com marcos iguais. `app/escala/servico_jornada.py:104-111`.

O encaixe autorizado é o ramo de fechamento E→S de `parear_turnos`, depois do julgamento vigente da L-084 e antes do corte do teto diário. `app/ponto/turnos.py:1437-1463`.

- Ler a classe sobre os marcos do dia da jornada, recorrendo a `_data_do_turno`, que `_mk` já utiliza. Atenção ao fato de que `_m_fecho` atualmente consulta a data civil da entrada. Preservar o juiz de pertença e suas guardas, sem antecipar a fatia DIA. `app/ponto/turnos.py:255-331`, `app/ponto/turnos.py:1437`.
- Importar `turno_cruza_meia_noite` localmente, seguindo exatamente o precedente de `_data_do_turno`. A função recebe dois horários, é pura e dispensa consulta ao banco. `app/ponto/turnos.py:296-298`, `app/escala/servico_jornada.py:104-111`.
- Quando o par válido exceder o teto diário, mas couber nas 26 h, a classe autorizada segue pelo fecho normal e recebe o carimbo de excesso. As demais classes seguem pela separação vigente e pelo C9. `app/ponto/turnos.py:1453-1463`, `app/ponto/turnos.py:1495-1502`.
- Preservar a autoridade da L-084, a absorção de pausa, os pares degenerados e a posição da saída. `app/ponto/turnos.py:1356-1362`, `app/ponto/turnos.py:1441-1452`, `app/ponto/turnos.py:1464-1499`.

**Dia sem marcos:** o juiz da classe responde falso e `_teto_da_jornada` devolve o envelope do chamador, que no fecho em fluxo é de 26 h. Marcos iguais também devolvem esse envelope, sem teto diário a converter em aviso. `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:73-86`, `app/ponto/turnos.py:1440`.

O limite absoluto é **1.560 min**. A cura deve conservar o corte acima dele, inclusive quando o previsto somado às quatro horas exceder esse número. `app/ponto/turnos.py:390`, `app/docs/CORTES.md:710`.

O dono de cada ocorrência continua sendo o juiz da L-099, lido pela lavra. `app/ponto/services/teto_na_lista.py:68-83`, `app/ponto/management/commands/e6_oraculo.py:53`, `app/docs/LEIS.md:124`.

## C. Efeito na classe

### Medido

| Competência | C9 main | Selecionados A | Restantes do corte |
|---|---:|---:|---:|
| 10/2026 | 13 | 3 | 10 |
| 11/2026 | 13 | 8 | 5 |
| 12/2026 | 5 | [nao verificado] | [nao verificado] |

Fontes: `x_5_numeros.md:17-20`, `app/docs/CORTES.md:710`.

O universo consolidado de x_5 tem 12 colaboradores medidos, zero incompletos. Os únicos colaboradores com aumento informado são col129 e col155. `x_5_numeros.md:17-19`.

Na competência 10, os três domingos adicionais geram os seguintes deltas:

- Trabalhado +1.626,6 min.
- Noturno +1.755,6 min.
- Intrajornada +180 min.
- Ausência de aumento de HE sem decisão no consolidado dessa competência.

`x_5_numeros.md:17-18`.

Na medida consolidada, a HE sem decisão aumenta de 4.238,2894801 para 5.966,2894801 min. A diferença de **1.728 min** corresponde às quatro dobras informadas. Descontada a exceção autorizada, o delta líquido medido é zero. `x_5_numeros.md:5-17`, `x_1_aval.txt:3`.

### Outros pares da frota

**Nenhum outro par nominal está demonstrado como novo fechamento** além dos identificados no raspado. [nao verificado].

Há controles antigos que precisam ser reconsiderados pelo alcance novo:

- **col879:** o teste tem escala 20:00–05:00 e par candidato de 1.287 min, inferior às 26 h. A classe cruza meia-noite. O teste documenta botão errado, mas x_5 registra resultado indeterminado para 17/10. A validade das bordas reais permanece [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:6-36`, `x_5_numeros.md:3`.
- **col451:** com a geometria fornecida de 19:00–07:00, pertence à classe geométrica. Se as bordas forem válidas pelo juiz e o par chegar ao ramo autorizado, o novo corte o alcança. A classificação real permanece [nao verificado]. `x_6_conferencia_reduz.md`, seção B, `app/escala/servico_jornada.py:104`.
- **col788:** os marcos 14:00–22:00 citados no laudo são diurnos. Seus pares excedentes conservam o corte. Horários completos das batidas [nao verificado]. `x_3_lei_criterio.md:16`, `app/ponto/turnos.py:1453`.

### Medida que falta

O próprio x_5 contém uma inconsistência de contagem. Declara nove dos onze pares de origem medidos e três adicionais na opção A, mas publica onze pares selecionados na A. A opção B declara nove selecionados, com oito na competência 11. `x_5_numeros.md:3`, `x_5_numeros.md:17-20`.

Além disso, os dois pares de 29/11 estão expressamente fora da medida, e o corte HJ026 também situa 22/11 na competência 12. A competência efetiva de cada identidade precisa sair da janela da respectiva empresa. `x_1_aval.txt:4`, `app/docs/CORTES.md:707`, `app/ponto/services/teto_na_lista.py:70`.

O DIFF final precisa publicar, nas três competências:

- Universo completo, pares identificados pelas duas batidas, dia do turno, marcos, classe, duração, teto e resultado final.
- Validade dos papéis E/S, dono L-099 e ocorrências C9 sem duplicação.
- Janela de HE ativa ou desligada, vigência, extras declaradas, decisões e pendências.
- Trabalhadas, noturnas, intrajornada, HE50, HE100, componente feriado e cada aumento sem decisão por colaborador e dia.
- Dobra efetivamente devida pelo ciclo, com base e suprimido discriminados.
- Diferença do gravado para o DP da competência 10.

`app/docs/CORTES.md:710`, `app/docs/CORTES.md:713`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:161`, `x_1_aval.txt:4`.

O PRONTO definitivo da frota permanece [nao verificado]. Isso não altera a cor da conferência do aval.

## D. Minutos antes do marco

### Caminho até o gravado

Com a janela vigente e aplicável, o caminho existente é suficiente.

| Etapa | Autoridade |
|---|---|
| Par fechado pelo juiz | `app/ponto/turnos.py:1500` |
| Motor recebe o pareamento | `app/ponto/motor_calculo_v2.py:551` |
| Conversão em período | `app/ponto/motor_calculo_v2.py:578` |
| Consulta das duas pontas | `app/ponto/motor_calculo_v2.py:3053` |
| Cadastro, vigência, L-084 e decisão | `app/ponto/motor_calculo_v2.py:1677` |
| Recorte da entrada | `app/ponto/janela_he.py:127` |
| Publicação do excesso da entrada | `app/ponto/motor_calculo_v2.py:1895` |
| Base efetiva de cálculo da HE | `app/ponto/motor_calculo_v2.py:3058` |
| Cálculo do excedente | `app/ponto/motor_calculo_v2.py:3147` |
| Pendência que sobrevive à célula missing | `app/ponto/services/espelho.py:760` |
| Publicação de `he_fora_da_janela` | `app/ponto/services/espelho.py:817` |
| Atribuição de `sem_decisao` | `app/ponto/services/he_pendente_lavrado.py:104` |
| Gravação do retrato | `app/ponto/services/he_pendente_lavrado.py:238` |
| Gestão de HE lê o retrato | `app/ponto/views.py:942` |

O dinheiro segue pelo `FechamentoMensal` e pelo `DiaPago`, provenientes do resultado do motor. O recorte antecede a escrita das rubricas. `app/ponto/services/fechamento.py:1217-1222`, `app/ponto/services/fechamento.py:1420`, `app/ponto/services/dia_pago.py:204-207`, `app/ponto/services/dia_pago.py:395`.

### Janela desligada

**A garantia universal de HE pendente não existe com a janela desligada.** A leitura do cadastro devolve `None`, a entrada continua crua, a saída também continua crua e o espelho deixa de produzir pendências da janela. `app/ponto/motor_calculo_v2.py:1562-1567`, `app/ponto/motor_calculo_v2.py:1720-1722`, `app/ponto/motor_calculo_v2.py:1876-1878`, `app/ponto/motor_calculo_v2.py:1928-1930`, `app/ponto/services/espelho.py:743-768`.

Existe inclusive selo exigindo a preservação do cálculo com a janela desligada. `app/ponto/tests/test_janela_he_regra.py:161-168`.

Contraexemplo de fixture, em dia comum, com o par de 780 min, previsto líquido de 432 min e 60 min suprimidos:

- Janela ligada, piso zero, extra declarada zero: base 492 min. HE = 492 − (432 + 60) = **0 min**.
- Janela desligada: base 780 min. HE = 780 − (432 + 60) = **288 min**, sendo 120 HE50 e 168 HE100.

`app/ponto/janela_he.py:127-136`, `app/ponto/motor_calculo_v2.py:3053-3059`, `app/ponto/motor_calculo_v2.py:3147-3162`.

Para impor pendência mesmo com o cadastro desligado, seria necessário alterar a guarda da janela em `app/ponto/motor_calculo_v2.py:1562` e seu leitor no espelho em `app/ponto/services/espelho.py:743`. Isso mudaria expressamente o comportamento cadastral da L-097. A autorização dessa alteração está [nao verificado].

**Motor intocado na cura autorizada.** O DIFF precisa exercitar a condição desligada. Se aparecer aumento de HE crua, a condição financeira do aval impede o pouso. A configuração efetiva dos demais pares da frota está [nao verificado]. `app/docs/LEIS.md:117`, `CLAUDE.md:31-32`, `x_1_aval.txt:3`.

## E. Volta da t9

| Arquivo e função | Destino para a 1/N |
|---|---|
| `app/ponto/turnos.py:1453` — `parear_turnos` | Manter a recuperação seletiva do fecho, limitada à classe autorizada. |
| `app/ponto/turnos.py:172` — carimbo | Aproveitar o conceito de excesso da t9. Carimbar os fatos no ramo que decidiu, com situação por par. |
| `app/ponto/turnos.py:190` — leitor | Ler separados e fechados com aviso, confirmando a situação no resultado final. |
| `app/ponto/turnos.py:390` — envelope | Preservar as 26 h. |
| `app/ponto/turnos.py:1014` — O68b | Voltar integralmente à main. |
| `app/ponto/turnos.py:1091` — O95 | Voltar integralmente à main. |
| `app/ponto/turnos.py:1245` — `_vespera` | Voltar à main, incluindo a guarda de ocupação. |
| `app/ponto/turnos.py:1356` — absorção | Voltar à main, retirando `separadas_na_absorcao`. |
| `app/ponto/turnos.py:1507` — pós-passes | Voltar às chamadas da main. Retirar o julgamento tardio generalizado do excesso. |
| `app/ponto/services/teto_na_lista.py:39` — `medir` | Aproveitar a leitura do aviso, mantendo também os separados. |
| `app/ponto/services/teto_na_lista.py:110` — `lavrar` | Preservar chave histórica e idempotência. |
| `app/escala/services/cadastro_realidade.py:105` — assinatura C9 | Texto compatível com as duas situações e dono vindo do juiz. |
| `app/escala/services/cadastro_realidade.py:431` — `_teto_do_dia` | Aproveitar a formatação, com situação por item. |
| `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — `handle` | Resumir o universo misto. |

### Lista do admin

A t9, como fornecida, é insuficiente. Seu leitor contempla somente fechados, e o snapshot inteiro recebe `pares_fechados=True`. A main contempla somente separados. `x_7_diff_t9_sem_testes.patch`, `app/ponto/turnos.py:190-219`.

O contrato da 1/N exige:

- Uma linha por identidade das duas batidas, por PK e identidade de instância quando não houver PK.
- Situação individual, **par separado** ou **jornada fechada, conferir excesso**.
- Validação do resultado final para descartar carimbos de candidatas posteriormente absorvidas.
- Compatibilidade com snapshots históricos, que representam pares separados.
- Contador igual ao universo lavrado, preservando horário cadastrado, horário real, vínculo do dia e dono.

`app/ponto/turnos.py:190-219`, `app/ponto/services/teto_na_lista.py:75-105`, `app/escala/services/cadastro_realidade.py:431-444`, `CLAUDE.md:28-30`.

A ausência de duplicação na futura implementação precisa do RED de troca de segmentos. [nao verificado].

## F. Censo fechado

Censo estático dos leitores diretos do teto, carimbo, pareamento e suas portas, incluindo os destinos de publicação e escrita relevantes à fatia. A integração executada dos consumidores transitivos permanece [nao verificado].

### leitores:

- `app/escala/servico_jornada.py:104` — juiz da classe.
- `app/ponto/turnos.py:190` — leitor do carimbo.
- `app/ponto/turnos.py:237` — envelope da véspera.
- `app/ponto/turnos.py:1071` — O68b.
- `app/ponto/turnos.py:1162` — O95.
- `app/ponto/turnos.py:1440` — teto do fecho.
- `app/ponto/turnos.py:1544` — batidas carregadas.
- `app/ponto/turnos.py:1958` — pareamento por segmentos.
- `app/ponto/turnos.py:2067` — encerramento do dia.
- `app/ponto/turnos.py:2123` — dias encerrados.
- `app/ponto/turnos.py:2155` — leitura de turnos.
- `app/ponto/turnos.py:2194` — leitura de turnos.
- `app/ponto/turnos.py:2310` — turno aberto vivo.
- `app/ponto/turnos.py:3224` — carga em lote.
- `app/ponto/turnos.py:3358` — `CargaDaJanela.turnos`.
- `app/ponto/turnos.py:3363` — turnos para grade.
- `app/ponto/turnos.py:3436` — leitura por dia.
- `app/ponto/motor_calculo_v2.py:551` — pareamento do motor.
- `app/ponto/motor_calculo_v2.py:985` — turnos do juiz.
- `app/ponto/adaptador_motor.py:36` — conversão em períodos.
- `app/ponto/motor_calculo_v2.py:3053` — janela do par.
- `app/ponto/motor_calculo_v2.py:3198` — janela no Partido.
- `app/ponto/motor_calculo_v2.py:3509` — janela no Comercial.
- `app/ponto/services/teto_na_lista.py:68` — lavra C9.
- `app/ponto/services/teto_na_lista.py:120` — leitura do snapshot.
- `app/escala/services/cadastro_realidade.py:431` — lista C9.
- `app/escala/services/cadastro_realidade.py:1022` — incorporação à lista.
- `app/chamados/services/vigia_fio.py:192` — fio do admin.
- `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — comando da lavra.
- `app/ponto/management/commands/e6_oraculo.py:159` — turnos para julgamento do dono.
- `app/escala/utils.py:1141` — turnos pela carga.
- `app/escala/utils.py:1587` — alimentação da grade.
- `app/escala/utils.py:2050` — grade consome o juiz.
- `app/escala/servico_jornada.py:249` — turno noturno completo.
- `app/escala/servico_jornada.py:403` — classificação de falta.
- `app/escala/regua_defesa.py:153` — observado.
- `app/escala/regua_defesa.py:353` — realizado.
- `app/escala/services/semana_do_posto.py:120` — semana.
- `app/escala/services/meio_periodo.py:168` — meio período.
- `app/escala/services/propositor.py:117` — proposta.
- `app/escala/services/propositor.py:152` — pares fechados da proposta.
- `app/escala/services/propositor.py:522` — proposta por escala.
- `app/escala/services/impacto_troca.py:18` — impacto da troca.
- `app/escala/services/escala_auto.py:87` — escala automática.
- `app/escala/detector_proposta.py:65` — detector de proposta.
- `app/ponto/services/espelho.py:632` — espelho.
- `app/ponto/services/he_pendente_lavrado.py:101` — pendências de HE.
- `app/ponto/services/gestao_he.py:428` — Gestão de HE.
- `app/ponto/services/gestao_he.py:483` — Central.
- `app/folha/porta_export.py:205` — predicado de retenção por HE.
- `app/folha/export.py:1136` — retenção do colaborador.
- `app/ponto/nucleo.py:48` — materialização.
- `app/ponto/utils_turno_orfao.py:31` — órfãos.
- `app/ponto/services/diagnostico_escala.py:143` — diagnóstico.
- `app/ponto/services/piso_intervalo.py:48` — intervalo.
- `app/ponto/services/lastro.py:317` — lastro.
- `app/ponto/services/triagem_batida.py:176` — triagem.
- `app/ponto/services/passivo_s84.py:82` — passivo.
- `app/ponto/services/esmeril_espelho.py:104` — esmeril.
- `app/ponto/services/vigia_pareador_celula.py:99` — vigia.
- `app/ponto/services/bordas_realizado.py:66` — realizado.
- `app/ponto/status_dia.py:273` — estado do dia.
- `app/ponto/views.py:1603` — leitura de turnos.
- `app/ponto/views.py:1648` — entrada indexada por PK.
- `app/ponto/views.py:3440` — leitura histórica.
- `app/ponto/turno_leitura.py:89` — janela larga.
- `app/ponto/turno_leitura.py:95` — janela estreita.
- `app/chamados/juizes.py:464` — disputa.
- `app/chamados/juizes.py:2458` — cruzamento.
- `app/chamados/models.py:1413` — fato turno aberto.
- `app/chamados/services/disputa_emissao.py:783` — emissão.
- `app/chamados/services/materializacao.py:403` — materialização.
- `app/chamados/services/materializacao.py:522` — contagem.
- `app/chamados/services/fila_por_causa.py:197` — fila.
- `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:146` — migração.
- `app/colaboradores/services/feriado_do_posto.py:474` — feriado.
- `app/colaboradores/services/drawer.py:50` — presença.
- `app/colaboradores/services/calendario.py:355` — calendário.
- `app/relatorios/pdf_espelho.py:252` — PDF.
- `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:124` — divergências.
- `app/ponto/management/commands/reconciliar_fantasmas.py:96` — reconciliação.
- `app/ponto/management/commands/censo_fase_12x36.py:180` — censo de fase.
- `app/ponto/management/commands/verificar_nucleo.py:29` — conferência do núcleo.
- `app/ponto/management/commands/vigia_plantio_overnight.py:38` — vigia.
- `app/ponto/management/commands/detectar_par_relampago.py:56` — par relâmpago.
- `app/ponto/management/commands/detectar_ausencias.py:339` — ausências.
- `app/ponto/management/commands/marcar_abandono_provisorio.py:46` — abandono.
- `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88` — emissão retroativa.
- `app/ponto/management/commands/dna_x_batida_real.py:69` — DNA x realizado.

### escritores:

- `app/ponto/turnos.py:187` — carimbo em memória.
- `app/ponto/turnos.py:1453` — decisão do fecho em fluxo.
- `app/ponto/turnos.py:1500` — turno fechado.
- `app/ponto/turnos.py:1080` — fecho O68b.
- `app/ponto/turnos.py:1168` — fecho O95.
- `app/ponto/services/teto_na_lista.py:113` — snapshot C9.
- `app/config/crons.py:561` — disparo da lavra C9.
- `app/ponto/nucleo.py:63` — `TurnoMaterializado`.
- `app/ponto/motor_calculo_v2.py:2012` — rubrica da dobra.
- `app/ponto/motor_calculo_v2.py:3013` — relato Cadastro x Realidade do motor.
- `app/ponto/services/espelho.py:817` — publicação da pendência.
- `app/ponto/services/he_pendente_lavrado.py:252` — snapshot de HE.
- `app/ponto/management/commands/lavrar_he_pendente.py:38` — disparo da lavra.
- `app/ponto/portas/he.py:66` — decisão humana grava

[truncado em 20000 de 26922 caracteres]

## 18/12 13:43 · sessao fe72ccd9190a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar conferencia e seguir construtor da fatia a | onde: bin/disjuntor.py:3388

**A. Aval confere.**

- O objetivo da 3b e o congelamento estão comprovados pelos anexos x_2 e x_3. O corte posterior redefine a ordem autorizada, conforme `CLAUDE.md:208-211` e `app/docs/CORTES.md:700`.
- Os 276 turnos e 1,208 ponto de cota constam em `app/docs/BACKLOG.md:2965`. São totais de 99 minutos, equivalentes a 0,732 ponto/hora (`x_5_recorte_vivo.md:17`). Medição bruta e posterior [nao verificado].
- Sem conflito com a lei viva. A separação entre mecânica e política respeita L-002, L-004 e L-117 (`app/docs/LEIS.md:60,62,140`). A prioridade decorre do corte literal.

**B. Ordem.**

- A fatia a pode seguir com o contrato conferido, inclusive a separação dos selos pétreos. O orquestrador permanece sem construtor até o registro pousar (`x_4_contrato_registro.md:13-17`, `x_1_aval.txt:2-4`, `CLAUDE.md:293-305`).
- Atenção ao portão existente. Para nova abertura, o disjuntor exige o recibo do aval mais recente vinculado à obra. A existência desse recibo [nao verificado]. (`bin/disjuntor.py:3388-3390,3568-3577`).

**C. Dossiê futuro.**

- Quem publica o próximo passo e quem decide acordar a sessão, preservando os juízes existentes (`bin/acorda.py:85-106`, `CLAUDE.md:251-260`).
- Migração da ACORDA e do PROXIMO, com reserva única e prevenção de despacho duplicado (`bin/acorda.py:215-245`).
- Encaixe da fatia b por dependência técnica, preservando o portão da pétrea e a cobertura integral do registro (`x_4_contrato_registro.md:11-17`).
- Janelas comparáveis de 99 minutos, mesma unidade de medida e zero ociosidade entre passos efetivamente despacháveis (`x_5_recorte_vivo.md:17`, `.claude/skills/fila-e-dossie/SKILL.md:16-35`).

São definições técnicas do dossiê, regidas pela PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:40-46`).

perguntas de lei: 0

## 18/12 13:41 · sessao 3af221f76355 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir e certificar contra a main | onde: app/ponto/motor_calculo_v2.py:1739

A comparação com a main utiliza o lado removido de x_2. A cópia não contém metadados Git que permitam executar independentemente a revisão 161af1299. Identidade integral com a main por execução [nao verificado].

## BLOQUEIOS

### B1. A L-084 não conserva integralmente o resultado da main

- **Releitura v3.** O controle de 330 minutos brutos com pausa batida de 30 afirma corretamente que o 12x36 mantém 330 minutos no v2. Entretanto, a main v3 recalculava o período pelos segmentos e descontava a pausa interna, chegando a 300. A candidata pula essa releitura quando `intra_devida` está preenchido, inclusive quando vale zero. Há divergência demonstrável entre as fórmulas. `app/ponto/tests/test_intervalo_pre_assinalado.py:744`, `app/ponto/calculador/periodo.py:334`, `app/ponto/calculador/periodo.py:747` e lado removido de x_2.
- **Pontualidade.** A guarda diária zera a tolerância inclusive quando o par, comparado aos marcos que efetivamente lhe competem, teria apenas uma ponta distante. Isso altera o julgamento por período da main e alcança a Zona 5 do Partido. `app/ponto/motor_calculo_v2.py:2412`, `app/ponto/motor_calculo_v2.py:2645`, `app/ponto/motor_calculo_v2.py:3570`.
- **Mínimo nominal.** `minimo_main` usa `self.intrajornada_cadastrada`, cuja alimentação mudou. A main consultava as pausas do dia corrente antes de decidir sobre múltiplas pausas. A candidata consulta todas as pausas nominais. Um modelo com duas pausas e override diário pode, portanto, produzir indenização diferente mesmo dentro da L-084. `app/ponto/juiz_batida.py:154`, `app/ponto/motor_calculo_v2.py:940`, `app/ponto/motor_calculo_v2.py:2123` e lado removido de x_2.

### B2. O julgamento único do dia está incompleto

O resultado negativo do julgamento diário não é reaproveitado de maneira uniforme.

- A alimentação julga as bordas em `app/ponto/motor_calculo_v2.py:1688`.
- A janela pode perguntar novamente pelo par em `app/ponto/motor_calculo_v2.py:1764`.
- A tolerância volta a perguntar em `app/ponto/motor_calculo_v2.py:2416`.
- A releitura introduzida no CE não entrega `bordas_do_dia`. Consequentemente, num dia descrito e com janela ativa, pode repetir exatamente a pergunta já feita sobre as mesmas pontas. `app/ponto/motor_calculo_v2.py:4019`.

A asserção de uma única chamada existe apenas no ramo de casos com CxR esperado. Não protege os julgamentos negativos. `app/ponto/tests/test_intervalo_pre_assinalado.py:1243`.

### B3. A herança pode liberar HE de outro dia sem decisão

O motor preserva a origem julgada da entrada, mas a guarda da janela consulta o **dia atribuído para pagamento**. Cruzar essas duas respostas permite que uma L-084 de D dispense a janela de um par reconhecido em D+1. `app/ponto/motor_calculo_v2.py:1737`, `app/ponto/motor_calculo_v2.py:2891`, `app/ponto/motor_calculo_v2.py:2959`.

Contraexemplo estático, para dois pares herdados pelo intervalo de quatro horas:

| Jornada | Cadastro | Batidas |
|---|---|---|
| D | 08:00–17:00 | 15:00–23:00 |
| D+1 | 04:00–12:00 | 03:00–11:00 |

D satisfaz L-084 pelos deltas 420 e 360. D+1 tem deltas de 60 minutos e permanece sujeito à janela. Se o segundo par herdar D, a candidata pode dispensar o recorte dos 60 minutos anteriores às 04:00. A main consultava a geometria do dia do juiz. `app/ponto/motor_calculo_v2.py:1033`, `app/ponto/motor_calculo_v2.py:1739`, `app/ponto/motor_calculo_v2.py:2870` e lado removido de x_2.

Ocorrência dessa geometria na frota [nao verificado].

### B4. A precedência da ata mudou e pode perder uma recusa

Na main, uma ata L-084 era descartada antes da reivindicação. Agora ela pode reservar batidas, calar seus papéis e impedir a reivindicação da ata seguinte. `app/ponto/turnos.py:1811`, `app/ponto/turnos.py:1818` e lado removido de x_2.

Há ainda uma consequência concreta. Se nenhum papel tiver sido publicado, o dicionário vazio pode carregar `atas_recusadas`. O `or None` do motor descarta esse objeto e sua recusa antes do pareamento. `app/ponto/motor_calculo_v2.py:555`, `app/ponto/turnos.py:1510`.

O teste c65 cobre a primeira ata descrita e a segunda L-084. Falta a ordem inversa. `app/ponto/tests/test_intervalo_pre_assinalado.py:1165`.

## Respostas aos dez quesitos

**1. Caso de origem.** A fixture monta 06/11 e 12/11, comercial 5x2, marcos 14:40–23:00, pausa 18:00–19:00, E10:00:06/S18:22:06 e uma E posterior. Exige 502 trabalhados, desconto zero, indenização 60, HE zero e pendência zero, com três combinações de janela. Pela fórmula removida da main, o desconto e a HE do motor também são zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:1254`, `app/ponto/motor_calculo_v2.py:2135`, `app/ponto/motor_calculo_v2.py:3866`.

A correspondência integral com o cadastro, as batidas e o espelho reais de col1023 [nao verificado].

**2. Quatro motores.**

| Motor | Resultado da leitura |
|---|---|
| 12x36 | Reproduz o gatilho de desconto acima de 360 e a tolerância de intra de 10 minutos no ramo L-084. `app/ponto/motor_calculo_v2.py:2138` |
| Comercial | Reproduz desconto acima de 240 e indenização acima de 360 líquidos. `app/ponto/motor_calculo_v2.py:2138` |
| Partido | Reconstitui a indenização por vão, mas altera a pontualidade da Zona 5 e substitui a construção anterior do mapa dos turnos. `app/ponto/motor_calculo_v2.py:2151`, `app/ponto/motor_calculo_v2.py:3570` |
| Intermitente | Herda o cálculo do 12x36. `app/ponto/motor_calculo_v2.py:4036` |

O par sem saída retorna aberto. A alimentação diária exige saída, salvo a borda posicional reconhecida pelo juiz. O dia autorizado continua com as pontas integrais nos clipadores. `app/ponto/motor_calculo_v2.py:3338`, `app/ponto/motor_calculo_v2.py:1673`, `app/ponto/motor_calculo_v2.py:2978`, `app/ponto/motor_calculo_v2.py:1840`, `app/ponto/motor_calculo_v2.py:1894`.

Leitores de `dias_cadastro_x_realidade` incluem fechamento, espelho, lista CxR e oráculo E6. `app/ponto/services/fechamento.py:121`, `app/ponto/services/espelho.py:761`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/management/commands/e6_oraculo.py:170`.

**3. Juiz único.** O método central permanece com `and` estrito acima de 180. Sobram chamadas repetidas, conforme B2, e a comparação própria preexistente no fechamento do turno. A janela continua devolvendo quatro ou cinco elementos. O sexto elemento introduzido em `turnos.py` transporta deltas da ata. Não apareceu causa específica de pausa parcial nos escritores examinados. `app/ponto/motor_calculo_v2.py:2370`, `app/ponto/motor_calculo_v2.py:1924`, `app/ponto/turnos.py:1450`, `app/ponto/turnos.py:1720`, `app/ponto/motor_calculo_v2.py:1692`.

**4. Pausa parcial e HE.** A interseção da pausa cadastrada com a janela efetiva é descontada, inclusive quando há vários pares agrupados. `app/ponto/motor_calculo_v2.py:2176`, `app/ponto/motor_calculo_v2.py:2201`.

Existe, expressamente, o caminho de HE paga superior à main pedido no quesito. O próprio teste usa cadastro legado: [nao verificado]

- Escala 08:00–16:00, pausa 15:30–17:30, batidas 08:00–17:00.
- Candidata: 480 na janela, desconto 30, trabalhado 450, limite 360, HE paga 90 e fora da janela 60.
- Main pela fórmula de x_2: trabalhado 480, indenização 120, limite 480, HE paga zero.

`app/ponto/tests/test_intervalo_pre_assinalado.py:780`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/motor_calculo_v2.py:3864`.

Os 90 minutos são excedente dentro da janela, pela regra normal prevista em x_8 item 2. Distinguem-se do problema de HE de ponta sem decisão identificado no B3. A identidade nesse exemplo é `360 + 90 + 60 = 510` minutos realizados antes da exclusão dos pendentes. A conservação universal para dois pares e caudas [nao verificado].

**5. Escopo dos deltas.**

Em **x_1**, os trechos de produção têm motivação identificável:

- Restauração do relato por par, mas com repetição do julgamento — B2.
- Preservação da origem e exclusão do par herdado, mas com a guarda aplicada ao dia de pagamento — B3. [nao verificado]
- Tipagem e tratamento da saída ausente — explicados pela passagem das bordas.
- Releitura do CE para restaurar a publicação acima do teto, mas repetindo a pergunta — B2.

`app/ponto/motor_calculo_v2.py:2416`, `app/ponto/motor_calculo_v2.py:2863`, `app/ponto/motor_calculo_v2.py:2957`, `app/ponto/motor_calculo_v2.py:4019`.

Em **x_2**, os trechos que exigem lastro adicional são:

- Mudança da leitura nominal, que alcança a própria fórmula de preservação da main. `app/ponto/juiz_batida.py:154`.
- Mudança do aceite integral e da herança da ata, com efeito sobre o pareamento e o dia pago. `app/ponto/motor_calculo_v2.py:582`, `app/ponto/motor_calculo_v2.py:748`, `app/ponto/motor_calculo_v2.py:2891`, `app/ponto/turnos.py:1811`.
- Remoção da releitura antiga também para períodos classificados L-084. `app/ponto/calculador/periodo.py:747`.
- Remoção do tratamento de exceção na consulta de vínculo do calculador e introdução de consultas de cadastro por jornada. `app/ponto/calculador/alimentacao.py:549`, `app/ponto/motor_calculo_v2.py:2054`.

Os demais grupos têm relação identificável com a obra anterior de pausa: leitura do DNA, flag indenizável, apuração e transporte do intervalo, noturnas, R3 e composição do contador. `app/escala/alimentacao.py:298`, `app/ponto/juiz_batida.py:176`, `app/ponto/motor_calculo_v2.py:2107`, `app/ponto/motor_calculo_v2.py:3122`, `app/ponto/calculador/alimentacao.py:100`, `app/ponto/calculador/regras.py:780`, `app/ponto/services/fechamento.py:123`.

O limite exato do escopo já construído em c68, para atribuir cada mudança de x_2 à sua volta original, [nao verificado].

**6. Estado e ordem.** No caminho mensal, há reinicialização das listas, dos marcos, do mapa do dia e de `_l084_do_dia_acusado`. `_intervalo_preparado` é limpo em `finally`. `app/ponto/motor_calculo_v2.py:2711`, `app/ponto/motor_calculo_v2.py:2839`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:3119`.

O caminho avulso reinicia a acusação, mas reutiliza `_ec`, `_marcos_do_dia_fn` e o mapa anterior, se presentes. A independência de uma chamada avulsa posterior ao cálculo mensal fica sem certificação. `app/ponto/motor_calculo_v2.py:2225`.

As bordas são ordenadas, porém o rateio por duração, os vãos entre pares e a escolha do portador dependem da ordem recebida. Os trechos R3 são acrescentados posteriormente. `app/ponto/motor_calculo_v2.py:2971`, `app/ponto/motor_calculo_v2.py:2198`, `app/ponto/motor_calculo_v2.py:2216`, `app/ponto/motor_calculo_v2.py:3049`. Equivalência sob permutação dos pares [nao verificado].

**7. Exportada, guarda e escrita.** Os deltas fornecidos não modificam diretamente `GUARDA_COMPETENCIA` nem os escritores de batida. O cálculo mensal trabalha sobre cópias. `app/ponto/services/fechamento.py:773`, `app/ponto/services/fechamento.py:1106`, `app/ponto/motor_calculo_v2.py:2696`.

Existe alcance indireto sobre dinheiro gravado e elegibilidade do export, pelos consumidores do resultado e das pendências. `app/ponto/services/fechamento.py:1462`, `app/ponto/services/fechamento.py:1517`, `app/folha/porta_export.py:189`. Impacto efetivo em competências exportadas [nao verificado].

**8. RED e expectativas antigas.** X_9 registra 208 testes verdes e um único `AssertionError` no mutante c71, na asserção correta do mapa vazio. O alvo corresponde à guarda em `app/ponto/turnos.py:1819` e à asserção em `app/ponto/tests/test_flip_auto_relogio.py:67`.

F9c, B19 e o feriado 15:00–23:00 têm lastro aritmético nas fórmulas da main recuperáveis de x_2. `app/ponto/tests/test_o280_bateria_da_lei.py:3462`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:201`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:183`. Os demais mutantes e a suíte integral [nao verificado].

**9. Delta c70.**

- **a)** As três linhas novas de pendência são compatíveis com o leitor da grade, que acrescenta a ponta mesmo sem recorte do motor. Entretanto, as alterações no pareamento e no mapa do dia podem modificar a alimentação da grade. Os resultados exatos das três fixtures na main [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:1297`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1317`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1359`, `app/ponto/janela_he.py:305`.
- **b)** A releitura usa o dia atribuído e não reaplica o desconto. Pode repetir o julgamento, conforme B2. `app/ponto/motor_calculo_v2.py:4019`.
- **c)** O controle c62 justifica preservar a origem, mas não demonstra identidade com a main em todo dia herdado. O contraexemplo do B3 impede certificação geral. `app/ponto/tests/test_intervalo_pre_assinalado.py:207`.
- **d)** A volta da pergunta por par reproduz o corpo antigo da tolerância fora da guarda diária. Dentro da guarda pode zerar pontualidade que anteriormente seria cobrada. Fora dela, o relato continua sem deduplicação por dia. `app/ponto/motor_calculo_v2.py:2412`, `app/ponto/motor_calculo_v2.py:2416`.

**10. Delta c71. Verde no recorte apresentado.** Ambos os dublês carregam a constante e o método da fonte real por AST. As duas asserções antigas foram preservadas. O novo teste verifica duas pontas distantes e cada ponta distante isoladamente. `app/ponto/tests/dia_batida_c1_apoio.py:41`, `app/ponto/tests/dia_batida_c1_apoio.py:149`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/tests/test_flip_auto_relogio.py:48`, `app/ponto/tests/test_flip_auto_relogio.py:59`, `app/ponto/tests/test_flip_auto_relogio.py:67`.

O mutante fornecido morde pela asserção certa, conforme x_9. O outro dublê com `MotorBase=object` substitui também o módulo de turnos. Nenhum outro dublê alcançando o pareador foi identificado na busca estática. `app/ponto/tests/test_atela_pergunta_sem_par.py:250`. Censo dinâmico completo [nao verificado].

## FILA

1. **Comparação própria das duas pontas no fechamento do turno**, preexistente no trecho que x_2 não altera. `app/ponto/turnos.py:1450`.
2. **Pendência da grade independente do recorte do motor**, mecanismo preexistente que merece conciliação com o relato e a porta de export. `app/ponto/janela_he.py:305`, `app/ponto/services/espelho.py:747`.
3. **Memos preexistentes por data sem reinicialização equivalente à acusação diária**, incluindo previsto, intervalo declarado e decisões HE. O agravamento decorrente dos novos leitores de pausa [nao verificado]. `app/ponto/motor_calculo_v2.py:1398`, `app/ponto/motor_calculo_v2.py:1482`, `app/ponto/motor_calculo_v2.py:1568`.

**Pendente de certificação:** os 15 dias/814 minutos, a lista dos cadastros com pausa além do fim da escala e o DIFF das competências 10/11/12 [nao verificado].

## 18/12 13:39 · sessao c50f9b43cfee · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: construir o residual pela apuração compartilhada e incluir a carga semanal na prova da lavra O317 | onde: app/ponto/services/fechamento.py:167

# BRIEF DO CONSTRUTOR

PAPEL: construir — mão única, RED pela regra antes do código. `CLAUDE.md:39–49,168–174`

OBRA: EC141-JORNADA-42H-1012-1110 — fatia mínima para fechar corretamente a competência 12/2026, de 21/11 a 20/12 nas empresas com corte 21. `app/docs/PROMPTS.md:3651,3733,3751` · `app/ponto/janelas.py:22–33,66–69`

BASE: `63582266e3c2c61d5480f70b41a00b3a7a3b1872`, informada como INTERVALO c71, acrescida do cadastro x_1 e da O317 f5 x_3. A cópia permite conferir o código da c71. Identidade Git, integração efetiva dos dois patches e pousos em produção [nao verificado]. A PAR encerrou sem pouso e deixou de travar esta obra. `app/docs/BACKLOG.md:2010–2011,2165`

ARQUIVOS:

- `app/core/regua_cct.py` — leitor da vigência por dia e posto comprovado. `app/core/regua_cct.py:297–380`
- `app/core/configuracao_efeito.py` — atualizar a declaração de efeito da carga entregue por x_1. `app/core/configuracao_efeito.py:34–39,254–265`
- `app/core/views_config.py` — corrigir o aviso de carga sem efeito entregue por x_1. `x_1_cadastro.patch`, hunk `app/core/views_config.py:438`
- `app/core/tests/test_carga_semanal.py` — adequar o selo do efeito entregue por x_1. `x_1_cadastro.patch`, arquivo `app/core/tests/test_carga_semanal.py:1–258`
- `app/ponto/motor_calculo_v2.py` — eliminar as referências fixas de carga nos cálculos abrangidos e publicar a classificação dos minutos. `app/ponto/motor_calculo_v2.py:3648–3684,3695,3880–3963`
- `app/ponto/services/fechamento.py` — alimentação, composição, fotografia dos insumos, lavra e guarda da obra. `app/ponto/services/fechamento.py:167,419–444,648,1454–1498`
- `app/ponto/services/espelho.py` — levar a competência correta à autoridade compartilhada. `app/ponto/services/espelho.py:1029,1222–1227,1300`
- `app/ponto/calculador/alimentacao.py` — alimentar o oráculo com a parcela residual decidida pela autoridade comum. `app/ponto/calculador/alimentacao.py:409–428,579–610`
- `app/ponto/services/dia_pago.py` — assegurar que a classificação residual chegue às rubricas lavradas, inclusive quando a partição classificar FT como trabalho comum. `app/ponto/services/dia_pago.py:197–245,280–302`
- `app/folha/export.py` — publicar lacunas e conferir a destinação das rubricas pela porta existente. `app/folha/export.py:802–855,879–912,1094–1144`
- `app/folha/views.py` — conferir K6 sob a trava da entrega no ato desta obra. `app/folha/views.py:103–105,133–140`
- `app/ponto/tests/test_ramo2b_c2u_escopo.py` — atualizar exclusivamente os selos de corpo atingidos pelo aval nominal do motor. `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–82` · `app/docs/PROMPTS.md:3733`
- `app/ponto/tests/test_ec141_competencia_12.py` — arquivo novo proposto para os REDs e mutantes. `CLAUDE.md:39–49,168–174`

## CENSO FECHADO

### Reconferência da c56 para a c71

O delta integral Git entre as duas bases está [nao verificado]. O histórico disponível e o código presente permitem fechar as seguintes mudanças que interessam à EC141.

| Mudança | Consequência para o construtor |
|---|---|
| c57 e c58 levaram a autoridade da pausa à juíza do vínculo, incluindo a origem congelada da célula por `para_dna=True`. | Alimentar a carga pelo vínculo vigente do dia, preservando a origem do DNA usada para apurar a pausa. São perguntas distintas. `app/docs/RELATO.md:9630,9662–9665` · `app/ponto/motor_calculo_v2.py:2044–2088` · `app/escala/alimentacao.py:240–298` |
| c59 corrigiu o dia civil da pausa, a perda da apuração do aberto, os defaults e a interrupção da frota por cadastro indisponível. c60 preservou o tipo declarado no cálculo avulso sem identidade. | O residual lê o dia julgado e os minutos já publicados, inclusive o crédito comprovado de turno aberto. `app/docs/RELATO.md:9730–9737,9742,9756` · `app/ponto/motor_calculo_v2.py:2990–3058,3105–3149` |
| Os selos posteriores cobrem ata legada, herança da pausa, janela fixa, dois dias julgados e L-084. | Preservar os resultados da INTERVALO. A identificação de cada commit posterior à c60 está [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:207,293,416,987,1031,1056,1089,1131,1165` |
| O aplicador de pausa está presente nos três motores, inclusive no Partido. | A EC141 recebe a base produzida depois da pausa, sem uma segunda dedução. `app/ponto/motor_calculo_v2.py:2222–2255,3345,3454,3711` |
| A composição da c71 preserva a geometria da virada e o mapa do dia da jornada. | A vigência semanal entra como insumo financeiro. Preservar o pareamento e a atribuição existentes. `app/ponto/services/fechamento.py:155–169,349–392,434–439` |
| O oráculo continua produzindo HE pela referência diária e lendo as pontas do motor para a divisão noturna. | Uma HE semanal publicada somente no motor produziria divergência na segunda lavra. Alimentar o residual comum também nessa composição. `app/ponto/calculador/regras.py:888–929` · `app/ponto/services/fechamento.py:1510–1543` |

### Mapa atualizado das referências de x_2

| Sítio | c71 |
|---|---|
| Base admitida da HE | `app/ponto/motor_calculo_v2.py:284–288` |
| `_aplicar_intervalo`, antes em 2161 | `app/ponto/motor_calculo_v2.py:2222–2255` |
| `MotorBase.calcular_mes`, identidade dos períodos e crédito de abertos | `app/ponto/motor_calculo_v2.py:2696,2851–2926,2990–3058,3105–3149` |
| DSR no motor base | `app/ponto/motor_calculo_v2.py:3150–3240` |
| `Motor12x36.calcular_periodo` e HE diária | `app/ponto/motor_calculo_v2.py:3336–3425` |
| Partido, antes em 3302 e 3496–3526 | `app/ponto/motor_calculo_v2.py:3427,3445,3463,3648–3684` |
| Comercial, constante de 44 h | `app/ponto/motor_calculo_v2.py:3686,3695` |
| Comercial, diária, banco e DSR | `app/ponto/motor_calculo_v2.py:3840–3878,3880–3915,3916–3963` |
| Apuração compartilhada e montagem mensal | `app/ponto/services/fechamento.py:167,419–444,972,991–993` |
| Espelho, antes em 1021 e 1212–1219 | `app/ponto/services/espelho.py:1029,1169,1222–1224,1300` |
| Partição de folga e publicação mensal | `app/ponto/services/fechamento.py:1216–1236,1244–1255` |
| Lavra e fechamento em memória | `app/ponto/services/fechamento.py:1383–1389,1454–1498,1510–1543,2169–2177` |
| PA15, cláusulas anteriormente citadas em LEIS 598/608/618 | `app/docs/LEIS.md:615,625,635` |
| Registro da obra e encerramento da PAR | `app/docs/BACKLOG.md:2010–2011` |

### leitores:

- **Carga e convenção:** `core.regua_cct.regua_para` resolve o vínculo do dia. O leitor `_carga_na_data`, trazido por x_1, seleciona a vigência inclusiva ativa e prioriza o posto sobre a regra geral. `get_motor_cct` tem um retorno antecipado quando o switch convencional está desligado. A entrada da carga será independente desse switch. `app/core/regua_cct.py:297–339,428–458` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`
- **Autoridade comum:** `apurar_por_fatia` monta motores, chama `calcular_mes` e compõe os períodos e seus dias julgados. É o ponto de fechamento do residual depois de reunir as fatias de vínculo. `app/ponto/services/fechamento.py:167,419–444,972,991–993`
- **Ciclo e geometria:** `get_motor` escolhe a classe pela geometria e pelo cadastro. Um ciclo semanal pode usar a classe de geometria 12×36. A incidência semanal ou mensal da EC141 segue o ciclo comprovado, inclusive quando a classe do motor for compartilhada. `app/ponto/motor_calculo_v2.py:3970–4044,4064–4160`
- **Partição da FT:** `particionar_ft` distingue folga remunerada em rubrica própria, feriado em dobro e trabalho comum. O fechamento ainda executa essa partição depois da apuração compartilhada. Antecipar sua resposta para alimentar a classificação residual e reutilizá-la nos leitores. `app/ponto/calculador/regras.py:398–431` · `app/ponto/services/fechamento.py:1224–1255`
- **Mensal, espelho e PDF:** o painel lê `fechamento_lido`, a lista lê `FechamentoMensal` gravado e o espelho chega à apuração por `autoridade_do_periodo`. O resumo visual pode ter extensão diferente da competência financeira. O cartão e o PDF consomem essa composição. `app/ponto/views.py:1005–1015,1157–1163` · `app/ponto/services/fechamento.py:2169–2177` · `app/ponto/services/espelho.py:1222–1224,1293–1326,1363–1370` · `app/relatorios/cartao_pela_celula.py:55–69,289–351` · `app/relatorios/pdf_espelho.py:176–181,292–309`
- **Lavra e Gestão de HE:** `dia_pago.lavrar` recebe os períodos classificados e o mapa dos dias. A Gestão lê a HE lavrada e acrescenta a informação de pontas pendentes pelo espelho. Uma HE residual dentro dos marcos pode aumentar a HE lavrada com zero minutos novos de ponta pendente. `app/ponto/services/dia_pago.py:197–208,768–795` · `app/ponto/services/gestao_he.py:256–279` · `app/ponto/services/he_pendente_lavrado.py:60–96`
- **Outros consumidores da autoridade:** a autorização de HE por período e a conferência da porta do export devem receber a mesma classificação quando abrangerem a competência. `app/ponto/services/autorizacao_he_periodo.py:72–103` · `app/folha/porta_export.py:73–77`
- **TXT:** `classificar_export` determina a entrada do colaborador. `montar_linhas_export` usa o fechamento em memória e o mapa de rubricas. A emissão é em horas, com as unidades próprias dos eventos de falta e afastamento. `app/folha/export.py:215–220,802–855,879–912,1154–1161`

### escritores:

- O cadastro pertence à porta de x_1, `carga_semanal.cadastrar` e `corrigir`, com vigências, fechamento, desativação e trilha transacional. `x_1_cadastro.patch`, `app/core/services/carga_semanal.py:50–129`.
- O motor publica os períodos. `recalcular_fechamento_mes` grava o mensal e chama a lavra de `DiaPago`, incluindo a versão do oráculo quando aplicável. `app/ponto/services/fechamento.py:648,1383–1498,1510–1543`.
- A O317 f5 acrescenta `ContextoDaLavra`, a fotografia de entrada, a conferência da prova e a cobertura de pedidos dentro do ato. `x_3_o317_f5.patch`, `app/ponto/services/efeito_mensal.py:16–152` e `app/ponto/services/fechamento.py:634–769,1776–1801`, linhas resultantes do anexo.
- O TXT entregue é registrado em `ExportacaoDominio`, com conteúdo e hash. `app/folha/views.py:234–237,264–269` · `app/folha/models.py:174–186`.

### DECISOES:

1. **Vigência pelo cadastro, em cada dia da jornada.** Consumir `carga_semanal_min`, `repousos_semana` e `carga_fonte` de x_1. Carregar os dias necessários em lote, inclusive os repousos, usando o vínculo julgado. A exceção documentada de posto vence a regra geral. Para PA3, somar o trabalho do mesmo vínculo no dia e aplicar o menor limite diário comprovado dos postos efetivos. O limite diário depende do título e da grade documentada. A carga semanal de x_1, isoladamente, não demonstra uma divisão diária. Preservar a seleção convencional e tornar verdadeiro o aviso das telas de carga. `app/core/regua_cct.py:328–380,428–458` · `app/ponto/models.py:84–105` · `app/escala/utils.py:2391–2440` · `app/docs/LEIS.md:64` · `app/docs/PROMPTS.md:3680,3733` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`.

2. **Lacuna de cadastro.** Uma resposta `None` deixa indeterminado o teto ou repouso dependente. Publicar os dias, postos, fonte e efeito pendente para o DP. Preservar trabalhado, previsto, batidas e rubricas decididas por fundamento independente. Liberar zero minutos novos pelo componente indeterminado e impedir a liquidação silenciosa dessa parcela pelo export. Uma lavra incompleta quanto à carga também não satisfaz a prova de cobertura financeira integral. Distinguir dia sem vínculo de dia vinculado sem cadastro de carga. `app/escala/alimentacao.py:281–298` · `app/docs/LEIS.md:64,122,138` · `app/folha/export.py:843–849,1094–1144` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`.

3. **Um residual semanal para os ciclos abrangidos.** Compor a semana de segunda a domingo depois das fatias de vínculo.

   - Teto da semana, em minutos, igual à soma da carga vigente de cada dia elegível dividida por sete.
   - Calcular `max(0, base elegível − HE diária já reconhecida − teto)`, respeitando a partição de FT e dobra. A base nasce de `_trabalhado_da_base_da_he`, da pausa e da janela já julgadas.
   - Atribuir à faixa concreta prevista pelo instrumento. No silêncio dele, à última faixa elegível, com o percentual devido e o correspondente split noturno.
   - Usar a precisão dos minutos até a apresentação. Desativar o residual anterior de `semanal_44` e a segunda tolerância desse ramo quando a apuração comum assumir a classificação.
   - Incluir o crédito comprovado dos turnos abertos publicado pela c71. Preservar L-031, L-032, L-084 e L-097. [nao verificado]
   - Para a primeira semana da competência, 16–22/11, ler o antecedente necessário em memória. Publicar apenas as parcelas cujo dia da jornada pertence à competência julgada. O pad atual de batidas e células é insuficiente para abranger a semana inteira.
   - O oráculo diário mantém suas verificações próprias e recebe a parcela residual pela origem publicada. A classificação da HE noturna já transportada pelas pontas entra uma vez. [nao verificado]

   `app/docs/PROMPTS.md:3651,3653,3680` · `app/docs/LEIS.md:79–82,117,119,138` · `app/ponto/motor_calculo_v2.py:284–288,3105–3149,3607,3648–3684` · `app/ponto/janelas.py:9–19` · `app/ponto/turnos.py:1851–1864` · `app/ponto/calculador/regras.py:398–431,888–929`.

   **PA4 condicional.** A hipótese documental de HE75 tem resposta pela regra, mas a representação atual dispõe de HE50 e HE100 e respectivos subconjuntos noturnos. A incidência concreta de HE75 e seu mapeamento [nao verificado]. Se encontrada na 12, resolver sua destinação antes da emissão. `app/ponto/motor_calculo_v2.py:208–226` · `app/folha/models.py:13–36` · `app/folha/export.py:419–475`.

4. **12×36 válida.** A semana serve ao controle. Preservar a HE diária da prorrogação real admitida e apurar o residual mensal pela carga vigente nos dias de vínculo. Aplicar PA1 quando instrumento e grade provarem que a projeção regular completa cabe no teto correspondente. Aplicar PA14 proporcionalizando o teto pelo dia de gala ou nojo, mantendo o trabalho computado pelas batidas. Liquidar a parcela determinada até o corte. A referência mensal usada pelo título e a janela financeira têm funções próprias. Na janela 21/11–20/12 completa, a soma proporcional geral é `(25 × 2640 + 5 × 2520)/7 = 78.600/7 min`. O controle do mês civil de dezembro de PA10 tem referência própria e será concluído quando existirem seus fatos posteriores ao corte. `app/docs/PROMPTS.md:3653,3680,3751` · `app/ponto/motor_calculo_v2.py:3336–3425` · `app/escala/utils.py:2391–2440` · `app/ponto/services/efeito_ausencia.py:10–30`.

5. **Banco pelo título válido.** No comercial, usar a referência de grade pactuada ou de teto proporcional conforme o instrumento. Sem título comprovado, constituir zero débito novo. Na 12×36, destinar à folga adicional exclusivamente o residual estrutural abrangido por cláusula expressa e prazo. Pagar a prorrogação real, o saldo vencido e o saldo de rescisão segundo PA7. Os campos convencionais de compensação servem à triagem, pois ainda não são consumidos pelo cálculo. Resolver a incidência da 12 por lastro concreto. `app/docs/PROMPTS.md:3653,3680` · `app/core/regua_cct.py:72–89` · `app/ponto/motor_calculo_v2.py:3880–3915`.

6. **Repousos, DSR, tolerância e fatos decididos.** Ler os repousos separadamente da carga. PA2 exige o segundo repouso mesmo na exceção pública de 44 h vigente. PA12 admite diferimento ou ciclo especial exclusivamente com requisitos documentados. Compor o DSR uma vez por semana, depois da classificação das extras, preservando a elegibilidade no vínculo parcial e o efeito de falta decidida. PA8 cumpre 5 min por marcação e 10 min absolutos no dia. PA13 preserva os minutos positivos decididos, aplicando o rateio existente. Furo continua pergunta em aberto. O primeiro DSR do horista e o reflexo são tratados pela folha, com zero evento próprio de DSR no TXT do ponto. `app/docs/PROMPTS.md:3170,3680` · `app/docs/LEIS.md:89,115,119,122` · `app/docs/CORTES.md:529` · `app/ponto/motor_calculo_v2.py:3150–3240,3916–3963` · `app/ponto/models.py:890–901` · `app/folha/export.py:95–143,169–185,467–475`.

7. **K6 e competência exportada.** Excluir do ato EC141 toda tripla empresa/mês/ano entregue por `competencia_entregue`. Fazer a seleção antes da apuração para escrita e reconferir sob `travar_entrega`, respeitando a ordem Empresa → Colaborador. O veto antecede também a reutilização de prova O317 e a abertura da porta do TXT. A guarda atual lista 09 e o caminho genérico aceita recálculo de entregue fora dela pela L-113. Vale a proibição específica desta obra, inclusive para 10, 11 e 12 entregue. Preservar mensal, diárias, registro vigente, conteúdo e hash. A eventual diferença informativa usa Pauta DP com entregue e devido em memória. O entregue vem do conteúdo vigente do TXT. Liquidação efetiva [nao verificado]. `app/ponto/services/fechamento.py:39–53,746–799,1106–1140` · `app/folha/export.py:599–619,668–705` · `app/ponto/portas/regen_exportada.py:265–286` · `app/folha/views.py:133–140` · `app/folha/services/vigia_txt.py:53–96,120–192` · `app/pautas/services.py:113–123` · `app/docs/LEIS.md:160–161` · `app/docs/PROMPTS.md:3651,3733,3751`.

8. **PA9 e PA10.** O TXT segue em horas. O DP altera Horas mês para 210 no Domínio, com data de 16/12/2026, antes de calcular dezembro. O aval admite o efeito do divisor 210 sobre a HE de 1–15/12. A jornada iniciada em 20/12 pertence à competência 12, inclusive sua cauda em 21/12. O saldo conhecido somente depois do corte entra uma vez na folha seguinte, marcado com origem dezembro, descontada a parcela já liquidada. A execução desse saldo posterior constitui a próxima fatia. `app/docs/PROMPTS.md:3751` · `app/docs/LEIS.md:77,119` · `app/folha/export.py:34–45,843–855`.

9. **Carga semanal na fotografia da lavra O317. SIM, é insumo obrigatório.** Acrescentar à `_insumos_da_lavra` de x_3 as vigências capazes de interferir na resposta financeira, gerais e específicas, para o envelope efetivamente consultado pelo cálculo. Incluir os postos dos vínculos e os postos efetivos comprovados. Quando a prova de PA3 ler uma ordem de substituição, fotografar também a linha correspondente da ordem.

   A fotografia precisa conservar a identidade, alcance, início, fim, atividade, minutos, repousos e fonte das linhas relevantes, em ordem determinística. A ausência de uma linha aplicável também faz parte da resposta. Usar a alimentação correspondente à fotografia efetivamente consumida pela apuração.

   A inclusão, substituição, desativação, encerramento ou alteração relevante de vigência deve tornar falsa a conferência da prova anterior. A ampliação do envelope para completar a semana inicial inclui as demais autoridades utilizadas nesses dias. Uma prova completa, com iguais insumos e gravado, permite cobertura sem segunda lavra. A publicação e a confirmação continuam dentro do contexto transacional entregue por x_3. `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:634–769,1050–1066,1776–1801` e `app/ponto/services/efeito_mensal.py:16–152` · `app/ponto/models.py:84–103,1087–1101`.

   **Integração anterior necessária.** O anexo f5 retira o argumento `lavras_regen` de `recalcular_por_evento`. Existem chamados com esse argumento na cópia c71. Conferir o pouso completo da O317 antes de abrir a obra, inclusive a compatibilidade desses chamados. Integração final desses sítios [nao verificado]. `app/ponto/portas/celula.py:570–571,1400–1409` · `app/ponto/portas/regen_exportada.py:211,274–305` · `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:2436–2510`.

perguntas de lei: 0

PA1–PA8 e PA11–PA14 têm os critérios decididos pelo dossiê e pelo aval de 10/12. PA9 e PA10 foram respondidos literalmente em 11/12. PA15 está registrado como zero dobra convencional na PR000251/2026. A cláusula 10, p. 5, disciplina o adicional noturno, a cláusula 38, pp. 16–17, a 12×36, e a cláusula 25, pp. 11–12, o SDF. PA16 obedece à proibição 

[truncado em 20000 de 41711 caracteres]

## 18/12 13:38 · sessao 5f3d6a77b8b8 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar conferencia e abrir construtor da fatia a | onde: x_6_texto_corrigido.md:13 [nao verificado]

### A. Item D do LAÇO

Os quatro textos foram incorporados no sentido literal.

- Linha 9 — cobertura das chamadas diretas, identidade única e vínculo ao pai.
- Linha 11 — censo fechado, zero DESCOBERTO, zero ilegível e cobertura integral.
- Linha 13 — inclusão das portas comuns, respeitando a pétrea.
- Linha 23 — execução comprovadamente não nascida, identidade incerta, RC bruto e prova da decisão final.

Nenhuma frase anterior contraria essas quatro correções. (`x_4_conferencia_4.md:30-35`, `x_6_texto_corrigido.md:9,11,13,23`)

### B. Aval e lei

Sem contradição remanescente. A cobertura integral, o escritor único, a política externa e a preservação do RC atendem ao aval e às leis aplicáveis. (`x_1_aval.txt:2-6`, `app/docs/LEIS.md:59-65,103`, `x_6_texto_corrigido.md:18-30`)

A marca administrativa no BACKLOG continua exigida pelo aval, expressamente preservado em x_6. Sua aplicação está [nao verificado]. (`x_1_aval.txt:5`, `x_6_texto_corrigido.md:1`)

**Construção e RED, sem bloquear o texto**

- Atomicidade, recuperação de órfãos, identidade do executor e prazo de 2 s. (`x_6_texto_corrigido.md:19-23,30`)
- Censo efetivo das nascentes e ausência de duplicação entre pai e filho. (`x_6_texto_corrigido.md:7-11,24`)
- Preservação da lease e do protocolo da ACORDA. (`bin/acorda.py:195-245`)
- Equivalência do leitor, exigida no RED da b. (`x_6_texto_corrigido.md:16`)

### C. Fatia a

**Pode abrir**, após registrar o contrato e colher o recibo válido da conferência. (`CLAUDE.md:223-225`, `.claude/skills/fila-e-dossie/SKILL.md:36`)

Arquivos previstos:

- `bin/registro_job.py` e selo próprio.
- `bin/suite.sh`, `bin/volta_intermediaria.sh`, `bin/acorda.py`.
- `bin/sombra.sh`, `bin/suite_impacto_host.sh`.

Nenhuma dessas portas integra a JUIZ-FECHADA. (`x_6_texto_corrigido.md:13`, `bin/codex_pergunta.sh:297-302`)

Selos pétreos identificados:

- `bin/tests/test_acorda.sh:60-61`
- `bin/tests/test_suite_rota_pista.sh:15,44`
- `bin/tests/test_sombra_guarda_num_sitio.sh:8`

A necessidade efetiva de alterá-los está [nao verificado]. Se necessária, aplica-se a separação e a dependência da PETREA previstas em `x_6_texto_corrigido.md:14`, conforme `CLAUDE.md:301-305`.

Publicação do contrato e recibo da conferência [nao verificado].

perguntas de lei: 0

## 18/12 13:35 · sessao 6f26470b338b · - · - · origem=Ronald (tmux)

A c71 mantém `apurar_por_fatia` como composição compartilhada, agora com juízo da virada, geometria e identidade dos períodos pelo dia da jornada. O residual deve ser composto depois das fatias, respeitando a partição de folga já existente. `app/ponto/services/fechamento.py:155–169,349–440` · `app/ponto/calculador/regras.py:398–431`

A fotografia de x_3 precisa incluir as vigências de carga e as demais autoridades realmente consultadas para fechar as semanas. O RED deve alterar exclusivamente a vigência entre a primeira lavra e o callback, exigir recusa da prova antiga e nova lavra com o valor corrigido. Há um molde desse teste na cópia. `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:633–842` · `app/chamados/tests/test_o317_b1_lavra_unica.py:472–529`

A sombra deve chamar `recalcular_fechamento_mes(12, 2026, ..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True, agora=instante_fixo)` nas duas árvores, preservando lacunas e usando a classificação em minutos dos períodos para explicar causas. O ensaio `diff_frota.medir` executa mutações dentro de rollback, portanto seu método de comparação pode ser aproveitado sem executar a mutação. `app/ponto/services/fechamento.py:648–671,746,2162–2177` · `app/ponto/services/diff_frota.py:45–98,101–126`

A versão oráculo de `DiaPago` também precisa receber a parcela residual pela autoridade compartilhada, pois atualmente recompõe HE diária. `app/ponto/services/fechamento.py:1510–1543` · `app/ponto/calculador/alimentacao.py:579–610` · `app/ponto/calculador/regras.py:888–929`

O pouso completo de x_3 permanece por confirmar, pois o anexo remove o argumento `lavras_regen`, ainda presente nos chamadores da cópia. `app/ponto/portas/celula.py:570–571,1400–1409` · `app/ponto/portas/regen_exportada.py:274–305` · `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:2436–2449`. SHA Git, dados reais e execução dos REDs [nao verificado].

## 18/12 13:34 · sessao 1279a7ec747b · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: colher recibo e abrir construtor da fatia a | onde: x_6_texto_corrigido.md:13 [nao verificado]

### A. Incorporação do LAÇO

Os quatro textos foram incorporados no sentido literal.

- Cobertura das chamadas diretas, identidade por tentativa e vínculo ao pai. (`x_6_texto_corrigido.md:9`)
- Censo fechado, zero DESCOBERTO, zero ilegível e término com causa. (`x_6_texto_corrigido.md:10`)
- Inclusão das portas comuns na fatia a, respeitando a pétrea. (`x_6_texto_corrigido.md:13-14`)
- Fecho órfão condicionado à prova de morte e à decisão final da porta. RC bruto insuficiente para determinar veredito. (`x_6_texto_corrigido.md:23`)

Nenhuma frase anterior contradiz essas correções. (`x_6_texto_corrigido.md:7-17,19-26`)

### B. Aval e lei

**Sem contradição restante.** O texto respeita L-001, L-003 e L-007, preserva o RC e mantém a política nas portas existentes. A declaração imutável e a marcação do BACKLOG continuam exigidas pelo aval original. (`app/docs/LEIS.md:59-65`, `x_6_texto_corrigido.md:1,19-30`, `x_1_aval.txt:2-6`)

**Lista para construção e RED**

- Provar reserva exclusiva, durabilidade, idempotência e recuperação após morte ou reinício. (`x_6_texto_corrigido.md:20-26`)
- Provar cobertura das chamadas diretas e ausência de duplicação entre pai e filho. (`x_6_texto_corrigido.md:7-11,24`)
- Provar preservação do RC, inclusive falha de registro, RC composto e prazo de 2 s. (`x_6_texto_corrigido.md:8,30`)
- Usar a mensagem efetiva `SELOS HOST: bwrap indisponível` como evidência. (`bin/suite_impacto_host.sh:293`)

### C. Fatia a

**Pode abrir pelo texto conferido**, mediante registro do contrato e recibo válido da reconferência. Esses atos estão [nao verificado]. (`CLAUDE.md:223-225`, `app/docs/PISTA.md:174-180`)

Arquivos da parte comum, todos fora da JUIZ-FECHADA (`x_6_texto_corrigido.md:13`, `bin/codex_pergunta.sh:297-302`):

- `bin/registro_job.py` e selo próprio.
- `bin/suite.sh`
- `bin/volta_intermediaria.sh`
- `bin/acorda.py`
- `bin/sombra.sh`
- `bin/suite_impacto_host.sh`
- Eventualmente `bin/colher_rc.py`, pela extração da mecânica de publicação. (`bin/colher_rc.py:66-85`)

Selos pétreos com cruzamento comprovado:

- `bin/tests/test_acorda.sh:60-61`
- `bin/tests/test_suite_rota_pista.sh:15,44`
- `bin/tests/test_sombra_guarda_num_sitio.sh:8`
- `bin/tests/test_deploy_portoes_antes_do_migrate.sh:16-17`

A necessidade efetiva de alterá-los está [nao verificado]. Se necessária, a parte dependente sai da a e puxa a PETREA, conforme o próprio texto e o rito vigente. (`x_6_texto_corrigido.md:14`, `CLAUDE.md:301-307`)

perguntas de lei: 0

_4248 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
