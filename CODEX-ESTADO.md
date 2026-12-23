# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 13:52** · publicado em **23/12/2026 13:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 23/12 13:42 · sessao bafb19f1e209 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: verde | proximo: Code repetir recorte, mutantes e suite inteira, seguido do opus verificador | onde: app/ponto/tests/test_v3_dobra_split_noturno_porta.py:183

- **R-1:** S2 retirado. S1 e gêmeo preservados (`app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230`).
- **R-2 e R-3:** col1023 e col879 retirados. Ambos os arquivos conferidos byte a byte contra `b83ca6726` (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:733`, `app/ponto/tests/test_o280_bateria_da_lei.py:6304`).
- **R-4:** referência ao fundamento da deduplicação acrescentada à docstring (`app/ponto/tests/test_bateria_lavratura.py:1623`).
- **R-5:** S4 e sábado intactos (`app/ponto/tests/test_inventario_escala.py:530`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:306`).

**Mutante MA:** conservar a segunda saída, às 21:02, produz 662 contra 660, conforme o anexo `x_1_verificador.md`, seção 3 (`app/escala/utils.py:1483`).

RED, mutantes e suíte nesta volta: [nao verificado]. [nao verificado]

## 23/12 13:42 · sessao a0eb4fc76f1d · - · - · origem=Ronald (tmux)

**Histórico:** a cópia não contém repositório Git. O commit exato que introduziu ou retirou a pergunta está [nao verificado]. [nao verificado]

A documentação permite localizar a sequência.

- A c64 descontava a pausa em dia L-084 e foi bloqueada. `app/docs/RELATO.md:14785`.
- A c68 (`5c4bd06b2`) foi superada pelo aval específico da L-084. `app/docs/RELATO.md:14872-14876`.
- A c69 teve RED `8ab3debb1` e cura `d1d09c9f7`. A c70 teve RED `21901a81c` e cura `96b3d9268`. A c70 perguntava a `_cadastro_nao_descreve` em `turnos.py:1819`, segundo o registro da volta ainda vermelha. `app/docs/RELATO.md:14915,14941,14968`.
- As primeiras tentativas foram encerradas sem pouso. `app/docs/CORTES.md:859,977`.
- A b1 (`220d058f6`), restrita à pausa fixa, pousou em `939e356b1`, em 21/12 às 22:55. `app/docs/RELATO.md:12407,12487`. A obra foi posteriormente fechada. `app/docs/BACKLOG.md:2955`.

**Correção mínima proposta:** inserir a consulta à autoridade existente dentro de `_pausa_pre_assinalada`, antes do carimbo, usando as pontas reais e o dia do juiz. Reutilizar os marcos datados e a função de distância empregados pela janela de HE. `app/ponto/motor_calculo_v2.py:1805-1820,2190-2219,2321-2337`; `app/ponto/janela_he.py:20-69`.

A consulta deve funcionar também com a janela HE desligada, pois a janela retorna antes de perguntar à L-084 quando não encontra empresa habilitada. `app/ponto/motor_calculo_v2.py:1791-1793`.

A testemunha é composta pelo carimbo da pré-assinalação, as janelas financeiras e o caso das duas pontas afastadas. Corrigir o gabarito de 480 para 500, incluir contraprova de dia descrito e exigir a publicação em CADASTRO x REALIDADE. `app/ponto/motor_calculo_v2.py:2217-2230`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:737-753`; `app/docs/RELATO.md:4139-4141`.

Os leitores são os dois ramos do motor, o adicional noturno, o teto da pausa batida, a agregação diária e o calculador. `app/ponto/motor_calculo_v2.py:1149,1169-1178,3196-3198,3663-3665,3817`; `app/ponto/calculador/alimentacao.py:128,150-152,557`; `app/ponto/calculador/periodo.py:766-772,797`; `app/ponto/calculador/regras.py:414,460,963`.

**Exige ! novo de Ronald.** A correção proposta toca o motor. O aval de 21/12 era específico daquela fatia, já fechada. `CLAUDE.md:122-123`; `app/docs/PROMPTS.md:4175`; `app/docs/BACKLOG.md:2955`.

## 23/12 13:41 · sessao d809af7bc37c · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI L-084.** As duas pontas do caso col1023 distam 280 minutos. A pausa cadastrada deve descontar zero e o dia contabiliza 500 minutos trabalhados, pelas batidas fornecidas e pela exceção nominal. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.

- `PROMPTS.md:3990` estabelece a regra geral de desconto parcial. `:3996` resolve expressamente a exceção L-084. `:4175` autoriza reconstruir a fatia O49/L-031/L-032. `:4201` reafirma o desconto parcial no contexto da pergunta de desenho.
- `CORTES.md:859` e `CORTES.json:2819` reafirmam que o caso col1023 de 06/11 pertence à matriz L-084 da refatoração no juiz.
- `LEIS.md:82` registra a regra geral. `:118` define o cadastro que não descreve o dia. `:140` exige corte literal para lei nova. `:555` registra a refatoração como corte de obra.
- `BACKLOG.md:1957` registra expressamente a classe pausa × cadastro em dia L-084. `:2955` registra o encerramento da obra e a passagem dos saldos do calculador à bateria V3.
- `RELATO.md:14875` confirma que o aval L-084 tornou a candidata c68 superada. `:149` delimita as duas perguntas de desenho posteriores. `:131` registra a resposta geral de 21/12. `:4140` confirma a obrigação de publicar o dia em CADASTRO × REALIDADE.

A revogação da exceção nominal está [nao verificado]. A lei escrita responde ao caso.

A medição histórica registrada em `RELATO.md:14901` encontrou 23, 9 e 6 dias L-084 com pausa em parte nas comps 10, 11 e 12, respectivamente, com 596, 191 e 112 minutos. Esses números pertencem à sombra de 18/12. Sua reprodução pelo código do hash atual está [nao verificado].

## 23/12 13:38 · sessao d234bb87fa9a · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os casos S2, col1023 e col879, repetir recorte e mutantes, colher suite inteira a parte | onde: app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:738

## 1. Conferência dos sete casos pela regra

| Caso | Conta pela regra | Veredito |
|---|---|---|
| S1 | 240 + 180 = 420 minutos noturnos. 420 × 60 ÷ 52,5 = **480** legais. | Correto. `app/docs/LEIS.md:85`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:223` |
| S2 | Pausa integral: 0 + 60 = **60**. Pausa de 20: 40 + 60 = **100**. | A aritmética fecha. A vigência e a classificação da fixture precisam de correção. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` |
| S4 | 12x36: 22–05 = **420** legais. 6x1: 420 − 60 = 360; 360 × 60 ÷ 52,5 = **411,428571** legais. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:530` |
| Sábado | 08–12, sem pausa declarada = **240** minutos. | Correto. `app/docs/LEIS.md:71`, `app/docs/CORTES.md:811`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:279` |
| col1023 | 10–18:20 = **500** minutos. As duas pontas distam 280 minutos dos marcos. Aplica-se L-084. | **BLOQUEIA 2.** `app/docs/PROMPTS.md:3996` |
| col211 | 19–07 = 720; pausa 21–22 = 60; líquido **660**. | Correto, com ressalva sobre a lei citada. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1619` |
| col879 | Jornada prevista de 480 minutos. Cauda de 08:00 do dia 17 até 05:27 do dia 18 = **1.287** minutos. | **BLOQUEIA 3 e 4.** `app/ponto/tests/test_o280_bateria_da_lei.py:6333`, `:6344` |

### BLOQUEIA 1 — S2 usa uma competência fora da vigência citada

O aval da folga trabalhada estabelece vigência a partir da competência 10. A fixture usa 01/09, pertencente à competência 09 pelo corte 21. `app/docs/PROMPTS.md:299`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:253`, `app/ponto/tests/test_o280_bateria_da_lei.py:1155`, `app/ponto/janelas.py:22`.

**Contraexemplo:** uma implementação que aplique corretamente a regra a partir da competência 10 pode continuar falhando nesse teste. [nao verificado]

Além disso, a fixture injeta manualmente os períodos normal e FT no mesmo dia. Para aquele único vínculo, o motor consulta o mesmo dia da jornada para classificar ambos os períodos. O teste exercita a composição de rubricas depois da classificação. A origem dessa combinação pelas batidas apresentadas permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:257`, `app/ponto/motor_calculo_v2.py:2864`.

### BLOQUEIA 2 — col1023 afirma o número contrário ao corte nominal

O teste utiliza o aval das 10:13 de 18/12, que manda descontar somente o trecho alcançado da pausa. Às 11:42 houve resposta específica determinando que, em dia L-084, a pausa pré-assinalada não seja descontada pelo cadastro. O texto nomeia expressamente col1023 em 06/11. `app/docs/PROMPTS.md:3990`, `:3996`.

**Contraexemplo:** entrada 10:00 contra 14:40 e saída 18:20 contra 23:00. Ambas as distâncias são 280 minutos, superiores ao limite de 180 da L-084. Pela exceção nominal, são 500 minutos trabalhados. `app/docs/LEIS.md:118`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:745`.

Os avais gerais posteriores reafirmam o desconto parcial e intra zero. Uma revogação expressa da exceção nominal [nao verificado]. `app/docs/PROMPTS.md:4175`, `:4201`.

O MB demonstra sensibilidade ao desconto duplicado, com 460 contra 480. Esse resultado ainda carece do gabarito correto pela L-110. `x_6_provas.txt:6`, `app/docs/LEIS.md:138`.

### BLOQUEIA 3 — col879 tem geometria e decisão incompatíveis com o gabarito

O corte determina HE zero e 747 minutos pendentes. A fixture descreve uma cauda de 1.287 minutos e fornece 747 como argumento da autorização. A porta guarda esse argumento como fotografia da decisão. `app/docs/CORTES.md:869`, `app/ponto/tests/test_o280_bateria_da_lei.py:6344`, `:6361`, `app/ponto/portas/he.py:183`.

**Contraexemplo:** os próprios 120 + 1.167 minutos do gêmeo totalizam 1.287, diferença de 540 minutos perante o corte. `app/ponto/tests/test_o280_bateria_da_lei.py:6391`.

Há ainda uma recusa administrativa vigente no dia 16. Mesmo corrigindo a herança da jornada, o retrato consulta essa recusa pela data e publica `nao`. A revogação automática existente alcança recusas do sistema. O fundamento para transformar essa recusa administrativa em `sem_decisao` permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6359`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/portas/he.py:520`.

### BLOQUEIA 4 — col879, a montagem e o controle

A ata é produzida manualmente com as primeiras quatro batidas. Ficam ausentes os minutos realizados e o registro das sobras. O escritor de produção grava esses campos, inclusive quando vazios. O leitor aceita a ata incompleta e assume realizado zero na ausência do campo. `app/ponto/tests/test_o280_bateria_da_lei.py:6351`, `app/ponto/services/cartorio.py:778`, `app/escala/services/leitor_celula.py:553`.

A produção gerar essa ata para as seis batidas apresentadas está [nao verificado].

**Contraexemplo:** um calculador que continuasse pagando 1.287 minutos mesmo sem a autorização do dia 17 poderia deixar o controle verde. O controle descarta justamente as quatro rubricas de HE e cobra apenas `(5, 'nao')`, decorrente da ponta de entrada. `app/ponto/tests/test_o280_bateria_da_lei.py:6393`, `app/ponto/janela_he.py:282`.

### FILA 1 — col211, referência incompleta

O número 660 encontra fundamento adicional no corte que dá preferência à batida mais próxima do marco. A saída de 21:00 coincide com o marco e a de 21:02 está dentro do mesmo grupo de 15 minutos. `app/docs/CORTES.md:737`, `app/escala/orfa_classe.py:16`.

A LEI-PAR-ANINHADO trata de uma **pausa inteira** contida em outra. O teste apresenta somente uma saída interior repetida. `app/docs/PROMPTS.md:2003`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

**Contraexemplo para ampliar a cobertura:** acrescentar S21:15/E21:35 dentro da pausa externa 21–22. Isso exercitaria o par interno completo.

### FILA 2 — sábado, contrato histórico concorrente

O teste antigo já exige 60 minutos do leitor datado diante de um override vazio. Quando o leitor passar a responder zero pela regra, esse teste antigo também precisará ser revisto na obra de correção. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:189`, `:203`, `:306`.

## 2. Expected failures e gêmeos

O recorte fornecido terminou com 326 testes, 15 skips e 18 expected failures. Os cinco pinos novos possuem gêmeos que chamam os mesmos auxiliares. `x_6_provas.txt:2`. [nao verificado]

| Pino | Falha esperada pela leitura | Gêmeo de hoje |
|---|---|---|
| S1 | Primeira asserção, 420 contra 240. | 240 e 274,285714. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:238` |
| S2 | Asserção da tupla 60/100 contra 0/0. | 0 e 0. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:281` |
| S4 | Segunda asserção, 420 contra 480. | 411,428571 e 480. `app/ponto/tests/test_inventario_escala.py:535` |
| Sábado | Segunda posição da tupla, zero contra 60. | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302` |
| col879 | Asserção final da tupla divergente. | `(120, 1167, 0, 0, 5, 'nao')`. `app/ponto/tests/test_o280_bateria_da_lei.py:6388` |

Nenhuma exceção de montagem compartilhada foi identificada nesses cinco auxiliares após a v2. Os gêmeos também executam as importações, consultas e asserções intermediárias. Os tracebacks individuais dos expected failures permanecem [nao verificado].

Os relógios estão congelados. O S4 associa resultados por data e usa `assertAlmostEqual`. O S2 usa `id()` somente para associar os objetos da própria execução. As tuplas de minutos dos demais gêmeos utilizam valores inteiros esperados. `app/ponto/tests/test_inventario_escala.py:494`, `:524`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`, `:269`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_o280_bateria_da_lei.py:6307`.

Uma correção que satisfaça integralmente a asserção normativa torna o gêmeo incompatível e produz `unexpectedSuccess`. No S2 e col879, os bloqueios acima podem impedir que uma implementação correta da regra satisfaça a fixture problemática. `app/ponto/tests/test_o280_bateria_da_lei.py:50`.

## 3. col211 e MA

A batida interior efetivamente influencia o caminho exercitado. MA altera a deduplicação para conservar a segunda saída, às 21:02, e o teste cai por **662 != 660**. `app/escala/utils.py:1483`, `x_6_provas.txt:3`, `:6`.

A retirada do expectedFailure do col211 é justificada para esse caso específico. A cobertura do aninhamento integral permanece conforme a FILA 1. `app/ponto/tests/test_bateria_lavratura.py:1619`.

## 4. Integridade do diff e dados pessoais

- O diff fornecido é aditivo nos seis arquivos autorizados. Não há alteração de teste antigo identificada nele. Comparação independente contra a base [nao verificado]. [nao verificado]
- Os novos nomes são nomes de fixture. Existem CPF literais na cópia, com padrão numérico aparentemente construído. A origem fictícia dos números e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:195`, `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_o280_bateria_da_lei.py:6338`.
- Nenhum relógio solto identificado nos casos novos, incluindo o congelamento local do col211. `app/ponto/tests/test_bateria_lavratura.py:1604`.

## 5. S3

A exclusão está expressa no contrato v1, decisão D-8. A falta de resposta normativa também está registrada em `app/docs/PROMPTS.md:4215`, que retira o número proposto para o dia misto e encaminha a pergunta da L-093 ao BACKLOG.

A exclusão está correta.

**Conclusão:** o recorte e os dois mutantes têm as provas fornecidas em `x_6_provas.txt:2`. Os quatro bloqueios são de conteúdo e montagem dos testes. A suíte inteira fica em `proximo:`, pendente de resultado [nao verificado]. [nao verificado]

## 23/12 13:34 · sessao 2afa463642ee · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suite e conferir o G-4 | onde: app/chamados/services/fio.py:607

### G-1 e G-2 — Executados

`empresas_exportadas_no_escopo` restaurada byte a byte ao texto de `b83ca6726`. O restante de `fechamento.py` foi conferido byte a byte contra a BASE.

Diff final da volta de quatro linhas adicionadas e quatro retiradas, exclusivamente em `app/ponto/services/fechamento.py:1880`.

### G-3 — Respostas da guarda

| Cenário | Fonte K10 | `exportada` | Guarda de exportação |
|---|---|---|---|
| Marca ativa, sem TXT | `paga_fora_do_sistema` | False | Não inclui |
| TXT vigente e marca ativa | `exportacao` | True | Inclui |
| TXT vigente e holerite publicado | `exportacao` | True | Inclui | [nao verificado]

O TXT tem precedência sobre a marca no K10. A guarda responde como na main nesses três cenários, considerando os mesmos dados. Referências `app/folha/services/competencia_paga.py:57`, `app/ponto/services/fechamento.py:1902` e `app/ponto/services/fechamento.py:1926`.

### G-4 — Diff contra `b83ca6726`

Inventário de produção obtido por `git diff --name-only b83ca6726 -- app ':!*/tests/*' ':!app/docs'`.

| Arquivo e função | Resposta sem marca |
|---|---|
| `app/chamados/services/fio.py:607` — `montar_chamados_fio` | **Diferente.** Com cabeçalho fechado e sem alvo da porta, o formulário passa a aparecer e usa o contador do cabeçalho. |
| `app/ponto/management/commands/materializar_turnos.py:37` — `handle` | Igual. Preserva os vetos por TXT vigente e holerite publicado. |
| `app/folha/models.py:233` — `anotar_vigencia` | Igual na chamada padrão. A opção `acervo_completo` acrescenta eleição pela leitura já realizada. |
| `app/ponto/services/fechamento.py:1880` — `empresas_exportadas_no_escopo` | Corpo idêntico. Mesma resposta com dados estáveis. |
| `app/ponto/services/fechamento.py:1905` — `marcos_da_competencia` | Marco visual diferente por decisão da K1. |
| `app/chamados/services/cobranca_folha.py:39` — `muda_a_folha` | Mesmo predicado com dados estáveis, acrescentando motivo e destino. |
| `app/chamados/views_cobrar.py:24` — `cobrar_chamado` | Diferente. Passa a recusar cobrança individual com TXT vigente. |
| `app/chamados/views_cobrar.py:69` — `cobrar_massa` | Acrescenta informações de exclusão à resposta. |
| `app/templates/chamados/painel_gestao.html:69` | Acrescenta a lista de excluídos na confirmação da cobrança. |
| `app/core/juizes.py:367` | Novo registro do K10. |
| `app/core/portas.py:78` | Novo registro da entidade e da porta de escrita. |
| `app/folha/admin.py:24` | Novos métodos administrativos do cadastro da marca. |
| `app/folha/services/competencia_paga.py:23` | K10 e suas funções auxiliares são novos. |
| `app/folha/migrations/0014_competenciapagaforadosistema.py:10` | Nova operação de esquema. |

**Outro achado independente da marca:** `app/core/censo_escritas.py` também mudou.

- `__init__`, `_colher_ligacoes` e `visit_ClassDef` passam a registrar modelos do admin e origem dos parâmetros (`:293`, `:410`, `:507`).
- `_modelos_do_admin`, `visit_Call` e `_escrita_do_admin` passam a reconhecer escritas administrativas (`:517`, `:559`, `:609`).
- `_candidatos_por_vinculo`, `_valor_dos_vinculos` e `_projecao` passam a compartilhar a resolução de vínculos, inclusive parâmetros (`:637`, `:667`, `:690`).

O resultado do censo pode mudar independentemente da existência de marca. Inventário executado [nao verificado].

Há ainda uma diferença possível sob concorrência na guarda. O K10 julga a fotografia de TXT já lida, enquanto a leitura direta do K6 consulta novamente o acervo na anotação de vigência. A igualdade em todas as intercalações concorrentes permanece [nao verificado]. Referências `app/folha/models.py:242`, `app/folha/export.py:702` e `app/folha/tests/test_competencia_ja_paga.py:103`.

### RED e mutante

Nenhum teste foi alterado. O mutante consiste em recolocar o import de `competencia_entregue` na função restaurada e retornar diretamente pelo K6. [nao verificado]

Os selos existentes fornecem a resposta por `marcos_da_competencia`, conforme `app/chamados/tests/test_e4_backfill_porta_c3.py:774` e `app/chamados/tests/test_e4_backfill_guarda_competencia.py:37`.

Suíte, motivo individual dos 22 vermelhos e morte do mutante [nao verificado]. A certificação fica com o Code e o verificador. [nao verificado]

## 23/12 13:27 · sessao 9e7e5d63b46b · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e os mutantes | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6355

### E-2 — Causa

A fixture cadastrava o colaborador ativo, mas faltava a célula lavrada do dia 16. O espelho recebia uma grade vazia e `apurar` omitía o colaborador do retrato. A montagem foi corrigida com DNA e ata das quatro batidas do turno previsto.

Referências: `app/ponto/services/he_pendente_lavrado.py:101`, `:156`, `:178`, `app/escala/services/leitor_celula.py:529`, `app/ponto/tests/test_o280_bateria_da_lei.py:6351`.

### Resultados previstos

| Caso | Resultado esperado | Onde |
|---|---|---|
| Col211 | Verde, 660 min. Gêmeo removido conforme medição x_1. | `app/ponto/tests/test_bateria_lavratura.py:1624` |
| Col879, lei | RED por asserção contra `(0, 0, 0, 0, 747, 'sem_decisao')` | `app/ponto/tests/test_o280_bateria_da_lei.py:6388` |
| Col879, gêmeo | `(120, 1167, 0, 0, 5, 'nao')` [nao verificado] | `app/ponto/tests/test_o280_bateria_da_lei.py:6391` |
| Col879, controle sem autorização do dia 17 | `(5, 'nao')` [nao verificado] | `app/ponto/tests/test_o280_bateria_da_lei.py:6394` |

O controle cobra a entrada às 19:55, cinco minutos antes do marco das 20:00. A retirada da marcação dessa ponta em `app/ponto/janela_he.py:282` deve derrubá-lo por asserção.

A previsão do gêmeo considera a herança da jornada pelo vão de três horas, a autorização do dia 17 e a divisão do excedente pelo calculador. Base de 480 min, cauda de 1287 min, HE50 de 120 e HE100 de 1167 [nao verificado]. Referências: `app/ponto/motor_calculo_v2.py:1952`, `:2802`, `:2826`, `app/ponto/calculador/regras.py:900`, `:932`, `:947`.

### MA — Pausa externa substituída pela batida interior

A deduplicação passa a conservar a última batida repetida. Resultado previsto de 662 min contra 660 [nao verificado].

Teste que deve matar o mutante: `app/ponto/tests/test_bateria_lavratura.py:1624`.

```diff
diff --git a/app/escala/utils.py b/app/escala/utils.py
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1483,6 +1483,7 @@
         for _loc in seq:
             _ts, _tp = _loc[0], _loc[1]
             if _out and _out[-1][1] == _tp and (_ts - _out[-1][0]) < _DUP:
+                _out[-1] = _loc
                 continue
             _out.append(_loc)
         return _out
```

### MB — Desconto duplicado da pausa pré-assinalada

A rubrica desconta novamente os 20 minutos já retirados dos segmentos. Resultado previsto de 460 min contra 480 [nao verificado]. Referência `app/ponto/calculador/alimentacao.py:154`.

Teste que deve matar o mutante: `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:752`.

```diff
diff --git a/app/ponto/calculador/regras.py b/app/ponto/calculador/regras.py
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -860,7 +860,9 @@
             return Rubricas({}, _nd, det)
         det['intermitente_segue_como_trabalho'] = True
 
-    val['horas_trabalhadas'] = trab / 60
+    val['horas_trabalhadas'] = (
+        trab - float(pausa_min or 0) if intra_indenizada_do_motor_min is not None else trab
+    ) / 60
 
     # O PISO QUANDO O JUIZ NAO SABE O PREVISTO (S5b item 2, 28/09). O motor faz exatamente isto em
     # `MotorBase._intra_minima`: quando o previsto e 0 -- e o juiz devolve 0 tambem para "sem escala
```

**Validação local:** sintaxe AST, `git diff --check` e `git apply --check` dos dois mutantes passaram. Apenas os dois arquivos de teste autorizados foram alterados. Suite, RED e morte dos mutantes [nao verificado], pendentes do Code e do opus verificador. [nao verificado]

## 23/12 13:02 · sessao 7f21629c79de · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os casos, conferir gêmeos e mutantes, seguir ao opus verificador | onde: app/ponto/tests/test_v3_dobra_split_noturno_porta.py:233

| Caso | Teste | Resposta da regra (min) | Lei | Espera hoje | Gêmeo previsto | [nao verificado]
|---|---|---|---|---|---|
| S1 | `test_v3_dobra_split_noturno_porta.py:233` | 420 relógio, 480 legais | L-035 | Vermelho | 240 relógio, 274,285714 legais (`:241`) |
| S2 | `test_v3_dobra_split_noturno_porta.py:276` | 60 e 100 de intra | L-031, PROMPTS.md:299 | Vermelho | 0 e 0 (`:283`) |
| S4 | `test_inventario_escala.py:530` | 360 relógio, 411,428571 legais no 6x1, 420 legais no plantão anterior | L-036 | Vermelho | 411,428571 e 480 (`:539`) |
| col1023 | `test_intervalo_pre_assinalado_contrato.py:738` | 480 trabalhados, intra zero | L-031/032/097 | Verde | — | [nao verificado]
| col211 | `test_bateria_lavratura.py:1621` | 660 realizados | PROMPTS.md:2003 | Vermelho | 662 (`:1628`) |
| Item 3 | `test_o62_pausa_sem_marco_no_dia.py:306` | Pausa 0, realizado 240 | L-020/032 | Vermelho | Histórico 60, DNA 0, realizado 240 (`:302`) |
| col879 | `test_o280_bateria_da_lei.py:6370` | HE zero, 747 pendentes no dia 16 | L-085/097, CORTES.md:869 | Vermelho | HE zero, 5 recusados (`:6377`) |

Todos os testes da tabela estão em `app/ponto/tests/`. As previsões de execução e os gêmeos permanecem [nao verificado]. [nao verificado]

### Mutantes para o RED-CERTO

| Caso | Mutante a matar |
|---|---|
| S1 | Perder a prorrogação quando a pausa divide o par (`calculador/regras.py:82-89`). |
| S2 | Descartar a intra da FT na composição diária (`calculador/regras.py:885-896`). |
| S4 | Aplicar o fator mensal a todos os vínculos (`calculador/alimentacao.py:479-495,650-653`). |
| col1023 | Descontar a pausa inteira ou repetir o desconto dos 20 minutos (`motor_calculo_v2.py:2217-2220`). |
| col211 | Exigir adjacência das pontas da pausa externa (`escala/utils.py:467-487`). |
| Item 3 | Usar a pausa escalar em lugar da pausa do sábado (`juiz_batida.py:164-189`). |
| col879 | Usar a autorização do dia seguinte e deixar de devolver os 747 minutos à pendência da jornada (`CORTES.md:869`). |

### Ressalvas

- **S4:** na fixture, a referência mensal é o último vínculo. A asserção inclui o plantão anterior para capturar o fator indevido (`app/ponto/services/fechamento.py:1104-1107`).
- **col1023:** a janela de HE foi desligada na fixture para isolar o desconto de 20 minutos. A pendência financeira real permanece [nao verificado].
- **col879:** o total trabalhado ficou de fora, conforme D-7. A geometria integral e a célula de D+1 permanecem [nao verificado].
- **S3:** excluído por falta de resposta de lei (`app/docs/PROMPTS.md:4215`).

**Entrega:** sete casos normativos e seis gêmeos. Inspeção AST e `git diff --check` concluídas, com alterações exclusivamente aditivas nos seis arquivos autorizados. Suíte, REDs e morte dos mutantes [nao verificado]. [nao verificado]

## 23/12 12:58 · sessao 0513ed644b20 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code executar recorte e mutantes | onde: app/folha/services/competencia_paga.py:30

### Retiradas

- T-1/T-2 — Retirada de `tripla_da_competencia`, de seu import local e da prosa obsoleta. `_tripla` preservada. `app/folha/services/competencia_paga.py:30,66`
- T-3 — Retirada exclusiva de `test_RED_tripla_respeita_janela_da_empresa`. `app/folha/tests/test_competencia_ja_paga.py:342`
- T-4 — Retirada da projeção no dublê e da menção ao K10 no comentário. `app/folha/tests/test_consumidores_competencia_paga.py:76,281`
- T-5 — Apenas os três arquivos modificados. Busca na cópia encontrou zero referências restantes à função retirada.

Leitores preservados em `app/chamados/services/cobranca_folha.py:78` e `app/ponto/services/fechamento.py:1920`.

### M3

Reintroduz a leitura do K10 na ponta pequena. `test_RED_c_ponta_pequena_leitura_igual_antes_durante_e_depois` deve falhar ao receber `'competencia entregue'` em vez de `None`. `app/folha/tests/test_consumidores_competencia_paga.py:217` [não verificado em execução]

```diff
diff --git a/app/ponto/services/ponta_pequena.py b/app/ponto/services/ponta_pequena.py
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -43,3 +43,4 @@
     `competencia_do_dia_entregue` para quem pergunta varios dias da mesma competencia."""
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
+    from ponto.janelas import janela_atual
     from escala.models import CelulaDia
@@ -57,3 +58,9 @@
         return MOTIVO_SEM_CELULA
-    if competencia_do_dia_entregue(data, colaborador.empresa, memo):
+    _, fim = janela_atual(data, colaborador.empresa)
+    tripla = (colaborador.empresa_id, fim.month, fim.year)
+    if memo is None:
+        memo = {}
+    if tripla not in memo:
+        memo[tripla] = competencia_ja_paga(*tripla)
+    if memo[tripla]:
         return MOTIVO_ENTREGUE
```

### M4

Reintroduz a leitura do K10 na porta de HE. `test_RED_c_porta_he_dry_run_com_marca` deve falhar ao receber `recusada=False` na competência A. `app/folha/tests/test_consumidores_competencia_paga.py:229` [não verificado em execução]

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -385,3 +385,4 @@
 
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
+    from ponto.janelas import janela_atual
     if not dry_run:
@@ -396,3 +397,4 @@
             cursor.execute(f'LOCK TABLE {tabela} IN SHARE MODE')
-    if competencia_do_dia_entregue(data, colaborador.empresa):
+    _, fim = janela_atual(data, colaborador.empresa)
+    if competencia_ja_paga(colaborador.empresa_id, fim.month, fim.year):
         return {'recusada': False, 'ja_decidido': None, 'minutos': _min, 'entregue': True}
```

### Conferência

- `git diff --check` passou, assim como a análise sintática dos três arquivos. [nao verificado]
- Ambos os mutantes passaram em `git apply --check` e ficaram somente neste relatório.
- Suite e morte dos mutantes por FAIL pendentes de certificação pelo Code. [não verificado] [nao verificado]

## 23/12 12:55 · sessao 8722612aa078 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: medir as portas reais dos 55 dias na sombra | onde: app/ponto/supra_juiz.py:290

Há duas lacunas na explicação de x_1.

- O `sem_ancora` que o juiz utiliza inclui `folga_nao_definida`. A ata guarda somente o indicador da grade. Portanto, a sonda anterior pode encontrar `sem_ancora=False` na ata e o juiz ter recebido `sem_ancora=True`. `app/ponto/supra_juiz.py:290`, `app/ponto/services/cartorio.py:784`.
- O cartório pode avançar `julgada_em` conservando `veredito_em`. Conferir o encerramento no maior dos dois instantes deixa escapar uma possível lavra prematura original. `app/ponto/portas/celula.py:1761-1781`, `app/ponto/portas/celula.py:1877-1889`.

Qual dessas portas atingiu cada um dos 55 dias permanece **[nao verificado]**.

## 1. Portas do silêncio

A cura BUG-CONCORDE-SEM-ENTRADA existe e continua alcançável. Seu portão literal é este.

> `elif ((batidas_no_dia or protesto_da_ponta) and not real and dia_encerrado and dia_de_cobranca and prev`
>
> `      and not coberto_o_dia_inteiro and (protesto_da_ponta or (_n_missing and _cels_j and not sem_ancora))):`

`app/ponto/supra_juiz.py:519-520`

Ao passar pelos portões e pelas precedências de cobertura e vínculo, ela acrescenta `FURO_PARCIAL`, que deriva `furo`. A lista vazia deriva `concorde`. `app/ponto/supra_juiz.py:521-531`, `app/escala/models.py:1769-1790`.

| Porta | Trecho literal e efeito | Escritor, campo e prova |
|---|---|---|
| `sem_ancora` | `sem_ancora = bool(dia.get('sem_ancora')) or bool(folga_nao_definida)` — `app/ponto/supra_juiz.py:290` | A grade escreve `sem_ancora`. O carregador `cadastro_do_dia` acrescenta o defeito do vínculo. Conferir ambos os valores recebidos pelo classificador. `app/escala/utils.py:1930-1931`, `app/ponto/supra_juiz.py:248-252`. |
| `dia_encerrado` | `dia_encerrado = bool(turno_encerrado)` — `app/ponto/supra_juiz.py:334` | O cartório pergunta a `dias_encerrados`. O resultado depende do turno vivo e do fim previsto. A impressão recebe `enc` ou `teto` quando aplicável. Conferir os dois instantes de lavra separadamente. `app/ponto/services/cartorio.py:1345-1356`, `:1656-1660`, `app/ponto/turnos.py:2066-2096`. |
| `dia_de_cobranca` | `dia_de_cobranca = tipo_dia == 'trabalho' or (tipo_dia == 'ausencia' and cobertura_parcial)` — `app/ponto/supra_juiz.py:360` | A grade escreve `tipo_dia` e `cobertura_parcial`. O cartório guarda esses insumos na ata. Conferir grade atual, ata e decisão de ausência. `app/escala/utils.py:1340-1385`, `app/ponto/services/cartorio.py:780-815`. |
| `coberto_o_dia_inteiro` | `coberto_o_dia_inteiro = coberto_aprovado and not cobertura_parcial` — `app/ponto/supra_juiz.py:324` | A ausência tem status, autor e instante de aprovação. O cartório grava `CelulaDia.ausencia` e os indicadores na ata. Conferir a cobertura para cobrança e sua parcialidade. `app/ponto/services/ausencia.py:1309-1331`, `app/ponto/models.py:814-829`, `app/ponto/portas/celula.py:1883`. |
| `cobrancas_vivas` | `and not cobrancas_vivas and not coberto_o_dia_inteiro` — `app/ponto/supra_juiz.py:396` | Este portão pertence ao furo **sem batida**. O cartório conta chamados com pergunta viva, por `fio_vivo`. O estado do chamado é gravado em `status_local`, e a resolução da pergunta em `via_resolucao`. `app/ponto/services/cartorio.py:1642-1648`, `app/chamados/models.py:261`, `:3171`, `app/chamados/juizes.py:1707-1720`. |
| `pre_adocao` | `pre_adocao = bool(data and em_operacao_desde and data < em_operacao_desde)` — `app/ponto/supra_juiz.py:344` | Derivado do dia da primeira batida apurável pelo cartório. Quando a falta de batida é exigível, produz `FURO_PRE_ADOCAO`. Conferir `em_operacao_desde` recebido pelo juiz. `app/ponto/services/cartorio.py:1438-1446`, `app/ponto/supra_juiz.py:415-418`. |
| Veredito administrativo | `if cel.veredito_via == VIA_HUMANA: return cel.veredito, cel.veredito_via` — `app/ponto/portas/celula.py:1643-1644` | A porta humana grava `veredito_via`, `veredito_em` e trilha `veredito_celula`. Conferir `LogAuditoria.usuario_id`, `ator`, `criado_em` e `valor_depois`. `app/ponto/services/veredito_celula.py:246`, `app/ponto/portas/celula.py:1777-1789`. |
| Célula editada | `cel.save(update_fields=['trabalha', 'dna', 'escala_geradora', 'origem', 'editada_em', 'editada_por'])` — `app/ponto/portas/celula.py:801` | A edição altera os insumos do dia e deixa trilha `editar_dia`. Conferir os campos, a ata e os códigos do novo julgamento. `app/ponto/portas/celula.py:792-815`. |
| Dia decidido no Calendário | `ESTA FUNCAO NAO DECIDE NADA -- ela TRADUZ.` — `app/ponto/services/dia_decidido.py:365` | O Calendário lê a decisão administrativa da célula e o cartão da ausência. A autoria da ausência vem de `aprovado_por` ou `registrado_por`, com `aprovada_em` ou `criado_em`. `app/colaboradores/services/calendario.py:621-627`, `:765-768`, `app/ponto/services/dia_decidido.py:559-622`. |

### Outras portas encontradas

**Folga 6x1 indefinida.** O defeito oculto na sonda merece destaque.

> `return not FolgaDia.objects.filter(escala_colaborador=self, data__year=data.year, data__month=data.month).exists()`

`app/escala/models.py:1388-1397`

A existência da folga cadastrada no mês pode determinar a entrada no ramo de `FURO_PARCIAL`.

**Batida existente no pareador, mas ausente do insumo da classificação.**

> `n_bat = (sum(1 for x in (dia.get('celulas') or [])`
>
> `             if isinstance(x, dict) and not x.get('missing') and not x.get('dispensada'))`
>
> `         + len(dia.get('orfas') or []))`

`app/ponto/services/cartorio.py:1699-1702`

O número recebido pelo supra-juiz vem da grade. A sonda deve conferir `batidas_no_dia` mesmo quando x_1 apresenta uma batida no turno.

**Outras condições verificáveis:**

- Isenção. `if isento_ponto: return out`. Campo de cadastro `Colaborador.isento_ponto`. `app/ponto/supra_juiz.py:273-274`, `app/colaboradores/models.py:294`.
- Justificativa aprovada. `if dia.get('justificado'):` remove os `FURO_*` do ramo sem batida. A grade também limpa marcos dispensados. `app/ponto/supra_juiz.py:453-454`, `app/escala/utils.py:1386-1391`.
- Falta de batida inexigível. `elif falta_batida_exigivel:` condiciona os códigos de furo total. A dispensa vem da classificação do vínculo na borda. `app/ponto/supra_juiz.py:443-452`, `app/escala/services/leitor_celula.py:27-28`.
- Dia sem marcos faltantes. O ramo com realizado exige `_n_missing and _cels_j`. Isso importa também para os integrantes de x_1 com minutos realizados e zero marcos faltantes. `app/ponto/supra_juiz.py:498-508`, `x_1_dias.jsonl:17`, `:25`.
- Pulo por impressão igual. `if (_em_dia and not forcar ...): ... continue`. O cartório conserva o julgamento gravado. `app/ponto/services/cartorio.py:1667-1685`.
- Conservação da foto de sobras antigas, sem fato novo, pela L-124. `app/ponto/services/cartorio.py:1686-1694`.
- Guardas de competência fechada sem vínculo e de competência entregue com batida sem par. `app/ponto/services/cartorio.py:1305-1325`, `:1677-1681`.

**Duas distinções importantes para o caso dos 55 dias.**

`cobrancas_vivas`, `pre_adocao` e `falta_batida_exigivel` estão fora do portão específico da batida sem par com previsto. O dia pode chegar a esses portões caso o insumo real `batidas_no_dia` seja zero. `app/ponto/supra_juiz.py:394-454`, `:519-531`.

Além disso, a proteção HX-ADMIN-DECIDE-O-DIA existe, mas os valores administrativos permitidos hoje são:

> `VEREDITOS_ADMIN = ('trabalhou', 'faltou', 'justificado')`

`app/escala/models.py:1919`

Um `concorde` gravado com `veredito_via='admin'` exigiria explicação histórica própria [nao verificado].

## 2. O que acontece quando `julgada_em` anda?

**O cartório pode reclassificar o dia e conservar o veredito.** Há três casos demonstráveis.

| Caso | Trecho literal |
|---|---|
| Julgamento pulado | `_em_dia and not forcar` seguido de `continue`. `app/ponto/services/cartorio.py:1683-1685`. |
| Julgamento repetido com mesmo veredito, protestos e ata | `return []  # a mesma lavra de novo: nenhum save, nenhum evento`. `app/ponto/portas/celula.py:1761-1764`. |
| Decisão humana protegida | `return _ata + _st`. A ata e o status podem mudar enquanto permanece o veredito humano. `app/ponto/portas/celula.py:1745-1754`. |

Depois da lavra, o cartório chama `carimbar`. Esta é a porta que pode avançar a data com a mesma palavra.

> `cel.julgada_em = agora`
>
> `cel.impressao = impressao`
>
> `cel.insumos_em = agora`

`app/ponto/portas/celula.py:1881-1885`

Há ainda uma limitação relevante na impressão. Ela registra batidas, cobertura, chamados, DNA, teto, versão e outros insumos, mas `folga_nao_definida` não figura na assinatura nem nas partes do hash. `app/ponto/services/cartorio.py:504-595`. Se isso produziu um pulo indevido nos 55 dias [nao verificado].

Exemplo do dado raspado, col204 em 18/11, com `veredito_em=18/11 15:40` e `julgada_em=21/12 06:27`. O encerramento no segundo instante não demonstra encerramento no primeiro. `x_1_dias.jsonl:1`, `app/ponto/turnos.py:2066-2096`.

## 3. Há chamado para esses dias?

Existência, quantidade, status e autoria dos chamados nos 55 dias **[nao verificado]**.

Os leitores que respondem são:

- `dias_do_fato(chamados)` para associar todos os chamados ao dia correto. `app/chamados/juizes.py:177-183`.
- `chamados_que_falam_de_batida(colab)` para o universo específico do cartório, por `dia_do_fato(ch, fortes=True)`. `app/ponto/services/cartorio.py:133-159`.
- `fio_vivo(perguntas)` para distinguir chamado existente de cobrança efetivamente viva. `app/chamados/juizes.py:1707-1720`.

O `concorde` sem protestos tem consequências concretas.

**Impede a emissão de furo parcial**, porque o emissor exige:

> `_cobraria_parcial = ('FURO_PARCIAL' in cods and not esta_desligado(c) and not _fora_do_piso)`

`app/ponto/services/cartorio.py:2158`

**Impede a pergunta da fábrica:**

> `if cel.veredito and cel.veredito not in CelulaDia.VEREDITOS_ACUSAM:`
>
> `    return []   # nasceria muda`

`app/chamados/services/fabrica_da_celula.py:120-121`

**Pode absolver chamado existente**, conforme os predicados de lastro, marcos pendentes e conversa. O reconciliador dos chamados de turno lê `_absolvido_pela_celula`; a guarda `perguntas_que_seguram_csf` preserva determinadas conversas. `app/chamados/reconciliador.py:1297-1343`.

Um chamado vivo também pode coexistir com `concorde` quando ficou sem fio ou deixou de protestar. `app/ponto/services/cartorio.py:1783-1807`.

A folha lê a mesma lavra:

> `elif c.veredito in CelulaDia.VEREDITOS_ACUSAM:`

`app/folha/export.py:1478`

`concorde` está fora dessa tupla. Isso é compatível com o `segura=null` de x_1. `app/escala/models.py:1927-1928`, `x_1_dias.jsonl:1-55`.

## 4. Lei, corte e obra dona

| Referência | Texto literal |
|---|---|
| L-073 — `app/docs/LEIS.md:102` | `so valem comparar INSTANTE ou exigir FATO ENCERRADO` |
| L-061 — `app/docs/LEIS.md:97` | `O CONSUMIDOR LE A LAMPADA, nunca re-julga: chamado, pergunta, tela e folha leem a celula/ata` |
| L-099 — `app/docs/LEIS.md:124` | `se aparece errado no espelho, esta errado em todo lugar do sistema; se aparece certo, esta certo em todo lugar.` |
| L-124 — `app/docs/LEIS.md:147` | `o passado fica FOTO ate fato novo; o alcance do corte 07/10 acontece UMA vez, no BACKFILL UNICO no fim, nao a cada pouso.` |
| Corte atual — `app/docs/CORTES.md:1503` | `quero uma regra fixa que, quando o dia cair nessas condicoes, chama o DP para resolver e decidir.` |
| Corte atual — `app/docs/CORTES.md:1506` | `O DONO DE CADA DIA, pela L-099 (app/docs/LEIS.md:124), sem veredito automatico.` |

Há precedentes registrados para classes vizinhas.

- **CELULA-CONCORDE-NO-MEIO-DO-TURNO**, fechada em 26/10. A cura acrescentou `enc` à impressão para rejulgar depois do fim do turno. `app/docs/BACKLOG.md:1918`.
- **CONCORDE-CLASSE-B**, fechada em 24/10, com dono CADASTRO por `folga_nao_definida`, no universo com realizado positivo. `app/docs/BACKLOG.md:1729`.
- **LAVRA-PREMATURA-CONCORDE**, fechada em 11/12, com a indicação literal `MORTA, sem mexida e sem dono`. `app/docs/BACKLOG.md:2770`.
- **BACKFILL-UNICO**, `SO REGISTRADA, sem construir`. `app/docs/BACKLOG.md:1110`.
- **DIA-DA-BATIDA-JUIZ-UNICO**, com lista única ao DP e desenho em leitura. `app/docs/BACKLOG.md:1943`.

A obra atual abrange a investigação e o desenho da lista. A causa demonstrada e o dono específico de cada um destes 55 dias continuam **[nao verificado]**.

## 5. Sonda somente leitura

A sonda abaixo fixa os 55 registros de x_1, executa o julgamento normal e o forçado em sombra, seguindo a seleção histórica do cartório. Instrumenta os insumos e retornos das funções reais em memória. `app/ponto/management/commands/processar_cartorio.py:64-70`, `app/ponto/services/cartorio.py:1015-1037`, `:1237`.

Os totais saem por competência, porta e universo, com pessoas distintas dentro de cada parte. As portas simultâneas podem sobrepor-se. A apuração histórica usa os campos e a trilha sobreviventes, por isso conserva `[nao verificado]` quando falta a fotografia do ato original. Execução em produção [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import traceback
from collections import Counter, defaultdict
from datetime import date, timedelta

logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.motor import VIVOS
from chamados.juizes import dias_do_fato, fio_vivo
from chamados.models import ChamadoColaborador
from chamados.services.fabrica_da_celula import motivos_a_perguntar
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from core.constants import isento_ponto
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_entregue, motivos_retencao_celula
from ponto import supra_juiz
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, Batida, DiaPago
from ponto.services import cartorio
from ponto.services.dia_decidido import decididos_do_periodo
from ponto.services.dia_pago import pago_do_dia
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import CargaDaJanela, dia_das_batidas, dia_encerrado_motivo

PARTE = "0/4"
COMPS = ((10, 2026), (11, 2026), (12, 2026))
EMPRESAS = (1, 2, 3, 4)
NV = "[nao verificado]"
UM = timedelta(days=1)

# x_1_dias.jsonl:1-55. Lista fixa, independente do resultado atual.
X1 = {
    10: {
        924: "09-27 10-04", 964: "10-09 10-11 10-16",
        988: "10-14", 473: "09-21", 945: "10-18",
        362: "09-21", 446: "09-25", 618: "10-17",
        622: "10-18", 822: "09-21", 243: "09-26",
        583: "10-04", 787: "10-03",
    },
    11: {
        204: "11-18", 564: "11-03 11-20", 964: "10-23",
        945: "10-24", 1005: "11-10 11-17",
        174: "10-24 10-26 11-01 11-15", 346: "11-14",
        618: "10-21", 826: "11-07",
        919: "11-05 11-08 11-12 11-15 11-17",
    },
    12: {
        564: "11-26", 836: "12-20", 1104: "12-20",
        1060: "12-05 12-07", 469: "12-04",
        1057: "11-23 11-28 12-12", 1105: "12-17",
        1061: "11-28", 346: "11-29", 618: "12-14",
        990: "11-23", 1046: "11-22", 735: "12-17",
        819: "11-25", 903: "11-29", 919: "11-26 11-30",
    },
}

ALVOS = {
    (cid, (mes, 2026), date.fromisoformat("2026-" + texto))
    for mes, pessoas in X1.items()
    for cid, dias in pessoas.items()
    for texto in dias.split()
}
assert len(ALVOS) == 55

# app/ponto/services/cartorio.py, linhas desta copia.
PULOS = {
    1491: "competencia_fechada_sem_vinculo",
    1507: "competencia_entregue_sem_par",
    1510: "impressao_igual",
    1638: "competencia_fechada_sem_vinculo",
    1641: "cedo_no_teto",
    1673: "dia_ausente_na_grade",
    1681: "competencia_entregue_sem_par",
    1685: "impressao_igual",
    1694: "L124_foto_sobras_sem_fato_novo",
    1777: "impressao_igual_apos_comparar_sem_par",
}
ERROS = []
CONTAS = defaultdict(Counter)
GENTE = defaultdict(set)


def col(cid):
    return "col%03d" % cid


def local(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def dias(ini, fim):
    return (ini + i * UM for i in range((fim - ini).days + 1))


def sai(tipo, **dados):
    print(tipo, json.dumps(dados, ensure_ascii=False,
                           default=str, sort_keys=True), flush=True)


def tentar(quem, etapa, fn, padrao=NV):
    try:
        with transaction.atomic():
            return fn()
    except Exception:
        tipo, _, tb = sys.exc_info()
        ERROS.append(quem)
        sai("ERRO", quem=quem, etapa=etapa, tipo=tipo.__name__,
            onde=["%s:%d:%s" % (f.filename.rsplit("/", 1)[-1],
                                 f.lineno, f.name)
                  for f in traceback.extract_tb(tb)[-4:]])
        return padrao


def sombra(p, cels, datas, agora, forcar):
    # Le os locais do juiz real no retorno e os continues do cartorio.
    # Nao chama lavrar_veredito, nem com save=False:
    # aquela porta tambem pode escrever LogAuditoria.
    reg = defaultdict(dict)
    codigo_juiz = supra_juiz.classificar_dia.__code__
    codigo_cartorio = cartorio._julgar_colab_corpo.__code__
    campos_juiz = (
        "tipo_dia", "prev", "real", "n_ok", "_n_missing",
        "sem_ancora", "folga_nao_definida", "sem_fase",
        "regua_degenerada", "sem_vinculo_no_dia",
        "sem_vinculo_em_dia_de_trabalho", "dia_encerrado",
        "turno_encerrado", "dia_de_cobranca",
        "coberto_o_dia_inteiro", "cobertura_status",
        "cobertura_parcial", "periodo_parcial",
        "chamados_vivos", "chamados_total", "cobrancas_vivas",
        "pre_adocao", "em_operacao_desde", "isento_ponto",
        "batidas_no_dia", "falta_batida_exigivel",
        "_tem_fato_dia", "_parcial_sem_resto", "ponta_sem_par",
    )

    def trace(frame, evento, arg):
        codigo = frame.f_code
        if codigo == codigo_juiz:
            if evento == "return" and isinstance(arg, list):
                f = frame.f_locals
                d = f.get("data")
                if d in datas:
                    ins = {x: f[x] for x in campos_juiz if x in f}
                    dia = f.get("dia") or {}
                    ins.update(
                        sem_ancora_grade=bool(dia.get("sem_ancora")),
                        justificado=bool(dia.get("justificado")),
                        celulas_grade=len(dia.get("celulas") or []),
                        orfas=len(dia.get("orfas") or []),
                        protesto_da_ponta=bool(f.get("protesto_da_ponta")),
                    )
                    reg[d]["insumos"] = ins
                    reg[d]["retorno_juiz"] = [x[0] for x in arg]
            return trace

        if codigo != codigo_cartorio:
            return None

        if evento == "line":
            f = frame.f_locals
            cel = f.get("cel")
            d = getattr(cel, "data", None)
            if d not in datas:
                return trace

            linha = frame.f_lineno
            r = reg[d]
            if linha in PULOS:
                r["pulo"] = PULOS[linha]
                r["linha_pulo"] = linha
                r["impressao_igual"] = f.get(
                    "_em_dia", f.get("_em_dia_nb", NV))
            elif linha == 1511:
                r["pulo"] = "sem_adesao_ramo_especial"
                r["linha_pulo"] = linha
            elif linha == 1815:
                r["lavra_prevista"] = f["_par_da_lavra"]
                r["impressao_igual"] = f["_em_dia"]
                r["impressao_atual"] = f["imp"]
                r["veredito_explicito"] = f["_vd"]
                r["ausencia_cobranca"] = getattr(f.get("cob"), "pk", None)
                r["versao_regra"] = f["_regra_cache"].get(d)
                r["motivo_encerramento"] = f["_enc"].get("m", {}).get(d, NV)
            elif linha == 2159:
                r["emissao"] = {
                    "cobraria_parcial": f["_cobraria_parcial"],
 

[truncado em 20000 de 36534 caracteres]

## 23/12 12:50 · sessao 3cb094b3a9cb · - · - · origem=Ronald (tmux)

- `app/chamados/services/fabrica_da_celula.py:120-121` impede a pergunta quando `if cel.veredito and cel.veredito not in CelulaDia.VEREDITOS_ACUSAM: return []`.
- `app/ponto/services/cartorio.py:2158-2182` exige `FURO_PARCIAL` nos códigos para emitir a cobrança parcial. O `concorde` com códigos vazios fica fora desse caminho.
- `app/chamados/reconciliador.py:1321-1343` absolve chamados de turno conforme o veredito, salvo ata provisória. `:1305-1306` protege a conversa pendente. `app/chamados/juizes.py:1627-1631` protege resposta discordante ainda não decidida pelo administrador.
- Leitura dos chamados por dia com `dias_do_fato` (`app/chamados/juizes.py:177`). Consultar todos os estados, com `VIVOS` definido em `app/chamados/catalogo/motor.py:24`. A existência de chamado nos 55 dias permanece [nao verificado].
- `app/docs/LEIS.md:147` determina que “o passado fica FOTO ate fato novo”, com BACKFILL-UNICO registrado em `app/docs/BACKLOG.md:1110`. `app/docs/BACKLOG.md:1918` registra cura anterior da lavra prematura. `:2770` registra LAVRA-PREMATURA-CONCORDE como fechada sem mexida e sem dono. O corte atual `app/docs/CORTES.md:1502-1512` exige lista, desenho em papel e apuração do dono, sem construção.
- A sonda pode chamar `cartorio.julgar_celula(..., apply_=False, forcar=True)` e instrumentar `ponto.supra_juiz.classificar_dia` para recolher os argumentos reais (`app/ponto/services/cartorio.py:1048,1115,1399-1402,1748-1755,2423,2510-2513`). Evitar `reconciliaria()` em transação READ ONLY, pois a leitura passa por uma trava `select_for_update` (`app/chamados/models.py:712-716,796-798,3304`).

Todas as citações detalhadas foram encaminhadas ao agente principal.

## 23/12 12:49 · sessao faf823b71aa3 · - · - · origem=Ronald (tmux)

A porta mais relevante é `sem_ancora`: o juiz combina a âncora da grade com `folga_nao_definida`, mas a ata guarda somente o primeiro indicador. Assim, `ata.sem_ancora=False` ainda pode calar `FURO_PARCIAL` por defeito de cadastro 6x1 (`app/ponto/supra_juiz.py:290`, `app/escala/models.py:1388`, `app/ponto/services/cartorio.py:783`). Aplicação aos 55 dias [nao verificado].

`julgada_em` pode avançar quando os insumos mudam, mesmo que o veredito permaneça idêntico. A decisão humana também conserva seu veredito enquanto o cartório atualiza ata/status (`app/ponto/portas/celula.py:1745`, `:1761`, `:1868`). A porta atual aceita somente `trabalhou`, `faltou`, `justificado` como vereditos administrativos (`app/escala/models.py:1919`).

O Calendário traduz decisões de ausência e lê decisões administrativas da célula, sem gravar `concorde` (`app/colaboradores/services/calendario.py:621`, `:765`, `app/ponto/services/dia_decidido.py:365`).

A sonda pode executar `julgar_colab` em lote, `apply_=False, forcar=True`, sob transação READ ONLY, instrumentando em memória a função real `classificar_dia` para capturar os insumos. A janela completa é necessária para preservar o pareamento (`app/ponto/services/cartorio.py:1015`, `:1034`, `:1048`, `:1237`).

## 23/12 12:49 · sessao 718ad71f7918 · - · - · origem=Ronald (tmux)

API de sombra recomendada: `cartorio.julgar_colab(p, cels, hoje=hoje, agora=agora, apply_=False, emissor=None, out=cartorio.contadores(), forcar=False/True)`, com células ordenadas da janela inteira. `forcar` ignora a impressão, mas preserva as guardas de entrega. A execução sem `apply_` não lavra nem emite. Verificação em produção [nao verificado]. `app/ponto/services/cartorio.py:1015-1038,1130,1237,1680-1694,2204-2241`.

Para identificar a porta sem reproduzir predicados, `sys.settrace` pode registrar:

- `_julgar_colab_corpo`: linhas 1491, 1507, 1510, 1638, 1641, 1673, 1681, 1685, 1694 e 1777 identificam pulos. Linha 1815 já dispõe de `cods` e `_par_da_lavra`.
- `supra_juiz.classificar_dia`: evento `return` fornece os locais `sem_ancora`, `dia_encerrado`, `dia_de_cobranca`, `coberto_o_dia_inteiro`, `pre_adocao`, `_tem_fato_dia`, `_n_missing`, `real`, `prev`, `n_ok`, `batidas_no_dia` e `cobrancas_vivas`. `app/ponto/supra_juiz.py:255-531`.

O dado anterior conferia `ata.sem_ancora`, mas o classificador soma `folga_nao_definida`, que vem do vínculo. `app/ponto/supra_juiz.py:247-254,287`. Também conferia encerramento em `max(julgada_em,veredito_em)`, o que não exclui lavra inicial anterior ao fechamento [nao verificado]. Medir os dois instantes separadamente.

O admin não recebe `concorde` entre vereditos válidos. `VEREDITOS_ADMIN = ('trabalhou', 'faltou', 'justificado')`. `app/escala/models.py:1920`; `app/ponto/portas/celula.py:1756-1759`. A trilha de autoria está em `LogAuditoria`, ação `veredito_celula`, modelo `CelulaDia`; selecionar apenas ator, `usuario_id`, instante e campos controlados de veredito. `app/ponto/portas/celula.py:1784-1790`; `app/core/models.py:285-308`.

A API de calendário `decididos_do_periodo` lê ausências inclusive rejeitadas, enquanto `veredito_do_dia` traduz fatos para apresentação. `app/ponto/services/dia_decidido.py:358-433,588-622`.

Os chamados podem ser consultados por `dias_do_fato` e por `cartorio.chamados_que_falam_de_batida`, incluindo estados vivos e históricos. Campos úteis são `status_local`, `via_encerramento`, `respondido_por_id`, `resolvido_em`, `criado_em` e `superado_por_id`. `app/ponto/services/cartorio.py:133-159`; `app/chamados/models.py:41-82`.

## 23/12 12:49 · sessao 5c454e9875b3 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: corte sobre o papel da primeira S na sequência S/E/S | onde: app/escala/utils.py:527-555

## 1. A L-033 deixa passar por quê?

**O dia de x_1 não cabe materialmente na L-033.** A entrada foi esquecida, conforme `x_1_lista.md:3`.

A lei exige literalmente:

> dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL

`app/docs/LEIS.md:83`

A própria folha tem teste para a situação correta, com entrada apagada, pausa completa e saída acesa: [nao verificado]

```python
ata=_ata(None, '12:01', '13:02', '17:03')
self.assertEqual(['espelho_furo'], self._motivos())
```

`app/folha/tests/test_furo_so_intervalo_nao_retem.py:94-96`

O problema nasce no **casamento**. A folha consulta `periodos_do_dia`, reconhece a entrada acesa e aplica a isenção quando só há marco de pausa apagado. Seu contrato diz literalmente:

> Aqui so se LE a resposta dela (LEI-AKITA 2).

`app/folha/export.py:1299-1331`

O leitor já migrou para a autoridade declarada. A lacuna está na atribuição do papel da primeira batida. Portanto, a pergunta da LEI-AKITA 4 não resolve este caso. `CLAUDE.md:18-20`, `app/escala/utils.py:471,554-555`.

## 2. O alcance do corte de 28/10

O corte JUIZ-DO-PAR-CURA-NA-FONTE está expresso no sítio do casamento:

> a ENTRADA senta na VOLTA de uma pausa so quando essa volta e o marco MAIS PROXIMO dela [...] em qualquer outro caso ela e a CABECA do turno e senta no 1o marco

`app/escala/utils.py:527-535`

**O texto fala do papel de entrada atribuído pelo pareador.** A implementação alcança tanto E quanto S gravadas, pois atribui à primeira batida o papel:

```python
out = [(_ks[0], 'ent')]
```

`app/escala/utils.py:450-487`

Os testes examinados fixam os seguintes casos. [nao verificado]

| Fonte | Trecho literal ou condição fixada | Alcance |
|---|---|---|
| `app/escala/tests/test_ata_x_turno_entrada.py:108-125` | “entrada que nao cumpriu a VOLTA e a CABECA do turno” | Entrada gravada E, às 13:41. |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138-149` | “E 11:50 e S 19:00, sem par” | Cabeça atrasada permanece no `hi`. |
| `app/ponto/tests/test_o271_pontualidade_no_comercial.py:193-210` | Casos de entrada atrasada e volta da pausa | Controle do col060 e col345. |
| `app/ponto/tests/test_calculador_portoes_de_marco.py:54-63` | “EM CIMA de um marco dele -- so nao e o marco de entrada” | Volta da pausa sem atraso de entrada. |

Nenhum desses testes reproduz especificamente a primeira S na saída da pausa, seguida de E/S. A classificação desejada para essa sequência permanece [nao verificado]. [nao verificado]

O corte SAIDA-VALIDA-VIRA-ORFA protege a saída do turno fechado. O corte de concorrência entre marcos protege a batida mais próxima quando outras disputam o mesmo marco. Ambos pressupõem uma atribuição de papel ou uma disputa de marco já identificada. `app/escala/utils.py:527-535`, `app/docs/BACKLOG.md:1261`, `app/docs/CORTES.md:737`, `app/docs/CORTES.json:2112-2117`.

### O tipo gravado pode entrar na decisão?

A L-087 diz:

> O TIPO GRAVADO NAO DECIDE [...] o pareador nunca adivinha papel pelo campo `tipo`

`app/docs/LEIS.md:121`

O corte de 28/10 reafirma:

> o MARCO manda, nunca o tipo gravado

`app/docs/CORTES.md:632`, `app/docs/CORTES.json:1342`

**A lei veda dar autoridade decisória ao tipo gravado.** Usá-lo como evidência conjunta da sequência e da geometria dentro do próprio juiz não tem proibição literal identificada. A combinação específica dessas evidências ainda precisa de definição. `app/docs/LEIS.md:121,184`.

## 3. Saídas, da menor para a maior

| Opção | O que muda e quem mais lê | Consequência e autorização |
|---|---|---|
| **Menor — lista ao DP** | Confirmar e incluir a entrada pela regularização existente. `app/templates/chamados/regularizacao_editar.html:49-68` | Cabe hoje na L-099. Resolve individualmente, mediante confirmação. |
| **(i) Só folha** | Alterar a isenção em `nao_retem_pela_pausa`, lida também pelo vigia, prévia e fora da folha. `app/folha/export.py:1334-1349`, `app/folha/services/vigia_pausa.py:125-127`, `app/folha/previa.py:180`, `app/folha/fora_da_folha.py:125` | Criaria um segundo julgamento dos marcos. A cobrança continuaria errada. Uma exceção própria de retenção pediria corte. |
| **(ii) Só chamado** | Fazer a emissão pedir a entrada, usando, por exemplo, a contagem existente em `classificar_falta`. `app/escala/servico_jornada.py:480-489`, `app/chamados/services/disputa_emissao.py:1314-1342` | Criaria divergência com a ata e a folha. Alterar somente o texto também deixaria a ação vinculada ao marco errado. `app/chamados/services/tarefa_do_dia.py:301-354` |
| **(iii) Casamento** | A primeira batida ocupa `hii`, deixando `hi` apagado. A ata, o chamado e a folha passam a reconhecer a entrada faltante. `app/escala/utils.py:523-605`, `app/ponto/services/cartorio.py:2328-2354`, `app/folha/export.py:1324-1331` | Cura na fonte, mediante corte que delimite a classe. |

A opção (ii) conflita diretamente com o contrato do cartório:

> recasar aqui seria um segundo dono do mesmo fato

`app/ponto/services/cartorio.py:2287-2299`

A opção (iii) tem alcance maior. O juiz fornece a:

> MESMA resposta para a ata, para a Zona 5 e para cumpriu_a_volta

`app/escala/utils.py:617-627`

Uma alteração ampla quebraria o caso de cabeça realmente atrasada protegido pelo corte de 28/10. Também pode alterar os períodos considerados pelo cálculo, inclusive nos dias atualmente positivos. O impacto exato em minutos e rubricas está [nao verificado]. `app/ponto/motor_calculo_v2.py:689-692`.

## 4. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?** A regularização individual existe. A identificação sistemática do marco faltante apresenta o defeito medido nos 36 dias. `x_1_lista.md:3-5`, `app/escala/utils.py:554-605`.

**(2) Quanto afeta?**

| Competência | Pessoas | Dias | Primeira perna prevista | Dias zerados |
|---|---:|---:|---:|---:|
| 11 | 12 | 12 | 3.660 min | 4 |
| 12 | 20 | 24 | ≈ 6.900 min | 6 |

`x_1_lista.md:7-51`. A soma dos valores exibidos na comp. 12 é 114,8 h, arredondada para 115 h.

As duas competências superam o limite de dez pessoas. A estratificação com falsos positivos e negativos zerados no universo inteiro está [nao verificado], conforme a exigência de `CLAUDE.md:263-268`. A ausência de TXT entregue é informação do enunciado [nao verificado na cópia].

**(3) Cabe em saída existente?** Sim, para resolver os casos conhecidos, pela lista ao DP e regularização. `x_1_lista.md:5`, `app/templates/chamados/regularizacao_editar.html:49-68`.

**(4) Depende de juiz em obra?** Sim.

JUIZ-DO-PAR-GRUPO-1 determina:

> migram para perguntar ao juiz (`escala/utils.py::_match_marcos`), um por vez, cada um com RED e DIFF

`app/docs/BACKLOG.md:958`

A obra dona é **DIA-DA-BATIDA-JUIZ-UNICO**, que já absorveu MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:959,1943`. Vale o comando:

> Se sim, nao abre: vira fatia k/N da dona.

`CLAUDE.md:273-275`

**(5) Apetite sugerido.** Zero voltas agora. Uma volta após o corte específico, respeitando o teto vigente da obra dona:

> construcao que estourar encerra com lista e volta ao chat, sem segunda volta

`app/docs/CORTES.md:1219`

O corte DIA-LISTA-UNICA-AO-DP-V3 de 23/12 reserva expressamente a decisão de construção ao Ronald. Seu alcance literal são as causas nele enumeradas. A sobreposição com os 36 dias está [nao verificado]. `app/docs/CORTES.md:1502-1512`, `app/docs/CORTES.json:3574`.

## 5. VEREDITO — FALTA LEI

A lacuna é distinguir **entrada realmente atrasada** de **entrada esquecida com a pausa batida** antes de atribuir o papel de cabeça.

As candidatas foram examinadas:

- **L-033** — determina a isenção conforme o furo identificado. Falta a classificação da primeira batida. `app/docs/LEIS.md:83`.
- **L-085** — “A JORNADA PERTENCE AO DIA DE INICIO”. Decide o dia da jornada. `app/docs/LEIS.md:119`.
- **L-087** — estabelece a autoridade do papel sobre o tipo gravado. Falta o critério para atribuir aquele papel nesta sequência. `app/docs/LEIS.md:121`.
- **L-032** — “batida de intervalo fora do horario exato mas dentro do envelope E o intervalo”. Pressupõe que a batida seja reconhecida como intervalo. `app/docs/LEIS.md:82`.
- **L-088** — “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. Falta identificar qual marco. `app/docs/LEIS.md:122`.
- **L-115** — resolve a saída posicional depois de uma pausa fechada. Falta a regra da cabeça. `app/docs/LEIS.md:158`.
- **L-002, L-061 e L-099** — determinam autoridade única, coerência dos leitores e dono do defeito. A escolha do papel continua aberta. `app/docs/LEIS.md:60,97,124`.
- **Corte de 28/10** — protege a cabeça atrasada após seu reconhecimento como entrada. Os testes específicos não fixam a sequência de x_1. `app/escala/utils.py:527-535`, `app/escala/tests/test_ata_x_turno_entrada.py:108-125`.

### Duas opções para o corte

| Decisão | Comp. 11 | Comp. 12 |
|---|---:|---:|
| **A. Preservar o casamento vigente e encaminhar a classe ao DP.** | 0 novas retenções automáticas pela causa | 0 novas retenções automáticas pela causa |
| **B. Reconhecer a saída da pausa na fonte e deixar a entrada em aberto.** | Até 12 pessoas sujeitas à retenção | Até 20 pessoas sujeitas à retenção |

Custos calculados sobre `x_1_lista.md:7-51`, pela regra existente de `app/folha/export.py:1324-1349`. O incremento efetivo de pessoas retidas está [nao verificado], pois pode haver outras pendências ou isenções.

**Minha escolha submetida ao Ronald é B.** Ela permite que os consumidores reconheçam o mesmo furo pela autoridade existente, respeitando L-001, L-002 e L-061. `app/docs/LEIS.md:59-60,97`.

Nota de leitura: um explorador relatou ter solicitado uma janela de 152 linhas no teste `app/escala/tests/test_ata_x_turno_entrada.py`, acima da dieta sem justificativa prévia.

## 23/12 12:49 · sessao a428bf833f3c · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: 1 volta de construtor, exclusivamente de testes pela regra | onde: app/docs/BACKLOG.md:1779

## 1. Onde está a bateria

A bateria existe na cópia. O censo estático dos arquivos em `app/ponto/tests/` encontrou:

| Arquivo | Métodos de teste | [nao verificado]
|---|---:|
| `test_o280_bateria_da_lei.py:1110` | 180 |
| `test_o287_leg2_absurdos_do_esmeril.py:242` | 11 |
| `test_bob_dia_pago_se_contradiz.py:131` | 10 |
| `test_v3_dobra_sem_noturna.py:60` | 6 |
| `test_v3_dobra_split_noturno_porta.py:75` | 5 |
| `test_v3_parei_p5_parte_menor_que_todo.py:50` | 34 |
| `test_s6_intermitente_feriado.py:133` | 6 |
| `test_feriado_sem_limite_do_suprimido.py:31` | 33 |
| `test_inventario_escala.py:188` | 15 |
| `test_inventario_ausencia.py:27` | 12 |
| `test_bateria_lavratura.py:2` | 52 |

A O280 tem **152 casos catalogados**, 139 marcados como exercitáveis, 13 classificados como `fora`, 60 chaves na MATRIZ e 13 métodos com `expectedFailure`. Métodos, casos catalogados e subcasos são unidades distintas. (`test_o280_bateria_da_lei.py:199`, `:284`, `:1110-1139`).

**Propriedades fixas da L-110**

| Propriedade | Cobertura |
|---|---|
| Partes somam o total | Sim. Presença, trabalhadas, intervalo, HE e respectivas sub-rubricas. `test_o280_bateria_da_lei.py:2945-2980`. |
| Idempotência | Sim. `test_o280_bateria_da_lei.py:2872-2882`, `:5538-5565`. |
| Previsto independente do realizado | Sim. Muda as batidas e conserva 440 previstos. `test_bob_dia_pago_se_contradiz.py:236-244`. |
| Todo leitor lê o mesmo número | Parcial. Há provas entre fechamento, exportação, DiaPago e cartão para rubricas específicas. `test_feriado_um_juiz_porta.py:67-98`, `:220-242`. A propriedade geral nas quatro pontas permanece [nao verificado]. |

**BACKLOG velho:** os 174 testes OK, CASOS 151, MATRIZ 76 e a referência à `wt-v3` são registros históricos. A cobertura dos cinco casos originais pela porta real está distribuída entre arquivos, incluindo `test_inventario_escala.py:47-71`, `:252-292` e `test_prorrogacao_pos5h_por_cadastro.py:149-206`. A reunião dos cinco numa única bateria, o verde atual e a situação de commit estão [nao verificado]. (`app/docs/BACKLOG.md:1779`).

## 2. Casos pendentes

Os cadastros sintéticos abaixo são propostas de fixtures para o construtor. Os horários reais ausentes permanecem identificados como FALTA DADO.

| Caso | Teste existente | Cadastro mínimo, batidas e previsto | Resposta pela regra | [nao verificado]
|---|---|---|---|
| **col879, 16/10** | Não integralmente. `test_h_portao_teto_do_dia.py:32-36` cobre somente o fecho do par. | Fixture de x_2. CLT 12x36, 20–05, pausa 01–02, previsto 480, janela ativa. E19:55, S01, E02, S05, E08, S05:27 do dia 18. Recusa de 5 em D e autorização de 747 em D+1. FALTA DADO da CCT, pausa interna real, segundos e célula de D+1. | Vão de 180 < 360, pertence a D. Trabalhadas **545 − 60 + 1287 = 1772**. Noturnas **(360 + 420) × 8/7 = 891,428571**. HE e intra zero. D+1 recebe zero trabalhado. Os 1767 do laudo antecedem a emenda dos cinco minutos da entrada. L-085, L-097, L-035, L-031/032. `LEIS.md:79-85`, `:117-120`, `CORTES.md:818`, `:869`. |
| **S1 — Prorrogação após pausa** | Parcial. `test_o280_bateria_da_lei.py:1915`, `test_v3_dobra_split_noturno_porta.py:96`. | Sintético. CLT 6x1 noturno, E00 S04 E05 S08, previsto 420. FALTA DADO da geometria original. | **240 + 180 = 420** minutos noturnos de relógio. **420 × 8/7 = 480** legais. A pausa preserva a continuidade da jornada. L-035, `LEIS.md:85`. |
| **S2 — Intra normal + FT** | Parcial. `test_dia_pago_soma.py:273-297` tem dia misto, sem cobrar a soma da intra. | Sintético. Normal E07 S14, pausa preassinalada 11–12, previsto 360. FT classificada no mesmo dia, E15 S22, sem pausa gozada. FALTA DADO da geometria e classificação originais. | **0 + 60 = 60** de intra. Variante com normal suprimida de 40: **40 + 60 = 100**. L-031, `LEIS.md:79-80`, e FOLGA-TRABALHADA-NAO-APAGA-RUBRICA item 2, `PROMPTS.md:299`. Registro específico desse corte em LEIS/CORTES [nao verificado]. |
| **S3 — FT no teto L-093** | Não. `test_teto_pausa_batida.py:503` cobre outra condição envolvendo FT. | Previsto 660, trabalho normal 630, FT 420. Fixture sintética: 07–19, pausa 11–12, E07:30 S11 E12 S19, FT de 420 atribuída ao mesmo dia. `BACKLOG.md:2955`. | **SEM LEI:** o trabalhado do dia da L-093 inclui a FT do dia misto? Se inclui, `max(660 − 630 − 420, 0) = 0`. Se exclui, `660 − 630 = 30`. `LEIS.md:113`, `PROMPTS.md:4215`. |
| **S4 — col174, fator no 6x1** | Parcial. `test_cl38d_hora_reduzida_12x36.py:140`, `test_o280_bateria_da_lei.py:4440`. | Sintético. CCT Vigilantes, vínculo 12x36 no início da competência, mudança para 6x1. E22 S02 E03 S05, previsto 360. FALTA DADO de 07/11 e dos elementos necessários para fechar as rubricas de 14/11. `BACKLOG.md:2574`. | **420 − 60 = 360** de relógio. **360 × 60/52,5 = 411,428571** legais. Cl. 38-d afasta a redução exclusivamente no 12x36. L-036, `LEIS.md:86`. |
| **INTERVALO-REFATORA-NO-JUIZ** | Parcial. `test_intervalo_pre_assinalado_contrato.py:408-444` cobre a pausa parcialmente alcançada e a não alcançada. Falta a prova da autoridade única. | col1023, 06/11, escala 14:40–23, pausa fixa 18–19, preassinalada. E10 S18:20. Previsto 440. `RELATO.md:14756`, `:14760`. | **500 − 20 = 480** trabalhadas, **480 − 440 = 40** HE pendente, HE paga e intra zero. O juiz entrega o desconto de 20 uma única vez. L-031/032/097, `LEIS.md:79-82`, `:117`, `CORTES.md:859`. FALTA DADO dos sete casos c71 e dos 18 dias da medida, `CORTES.md:977`. |
| **col211, 03/09** | Não. `test_bateria_lavratura.py:919-971` cobre duas pausas adjacentes. | X_6 identifica pausa 21:01:59.219–22:00 e batida interior às 21:02:07.573. FALTA DADO das bordas, tipos, cadastro e previsto real. Sintético: 12x36 19–07, E19 S21, solta21:02, E22 S07, previsto 660. | **720 − 60 = 660**. A batida interior não desfaz a pausa externa nem cria segundo desconto. L-085/087, `LEIS.md:119`, `:121`. LEI-PAR-ANINHADO literal em `PROMPTS.md:2003`. Sua presença em LEIS/CORTES [nao verificado]. |
| **INTERVALO-FILA-DO-OPUS, item 3** | Parcial. `test_o62_pausa_sem_marco_no_dia.py:105-117`, `:190-221` cobre DNA sem pausa e fallback histórico, sem selar igualdade dos ramos. | X_4 mostra tipos 180 e 178, com declarado 0 no cadastro e 60 no histórico. FALTA DADO do HPD, modo, DNA, marcos, batidas e previsto dos seis casos. Sintético: 6x1 padrão 08–17, pausa 12–13, sábado fixo 08–12 sem pausa. E08 S12, previsto 240. | Para o sábado sintético, pausa declarada **0**, realizado **240 − 0 = 240**. O DNA do dia governa. L-020/032, `LEIS.md:71`, `:82`, `CORTES.md:811`. O devido dos dias reais depende da jornada e do cadastro faltantes. |

O item 3 reúne cinco pessoas na competência 11 e uma na 12, conforme o registro de encerramento. O anexo parcial identifica col028, col030 e col032. A identificação das outras três está [nao verificado]. (`BACKLOG.md:1779`, `:3003`, `RELATO.md:1559`).

## 3. O que cabe agora

| Caso | Arquivo indicado em `app/ponto/tests/` | Vermelho previsto pela leitura |
|---|---|---|
| col879 | `test_o280_bateria_da_lei.py:5251` | Sim. RED histórico registrado em `RELATO.md:3894`. |
| S1 | `test_v3_dobra_split_noturno_porta.py:96` | Sim. Perda da prorrogação no recorte. `ponto/calculador/regras.py:82-89`. |
| S2 | `test_v3_dobra_split_noturno_porta.py:150` | Sim. Falta da soma da intra no dia misto. `ponto/calculador/regras.py:885-896`, `:1006-1010`. |
| S3 | `test_o280_bateria_da_lei.py:284` | Skip com a pergunta de lei. |
| S4 | `test_inventario_escala.py:252` | Sim. A régua mensal conserva o fator após a troca do vínculo. `ponto/calculador/alimentacao.py:479-495`, `:597-608`, `:653`. |
| REFATORA | `test_intervalo_pre_assinalado_contrato.py:408` | RED estrutural previsto pelo contrato de autoridade única. `CORTES.md:859`. |
| col211 | `test_bateria_lavratura.py:919` | Sim. O consumidor exige adjacência das pontas. `app/escala/utils.py:467-487`. |
| Item 3 | `test_o62_pausa_sem_marco_no_dia.py:190` | Sim, no contrato da leitura da pausa declarada para o mesmo dia. `ponto/juiz_batida.py:153-189`. |

A execução desses REDs nesta cópia está [nao verificado].

**Como a casa guarda o vermelho conhecido.** A O280 usa `@unittest.expectedFailure`, com gabarito da lei intacto, dono da pendência e remoção obrigatória do pino quando ocorrer sucesso inesperado. O contrato do arquivo também exige o gêmeo medido, cuja caracterização não conta como caso pela L-110. Há precedente explícito em `test_o280_bateria_da_lei.py:50-67`, `:6225-6229` e `BACKLOG.md:2980`. Para S3, a regra específica é `skip` com a pergunta escrita (`BACKLOG.md:1779`).

## 4. Tamanho

**Sugestão: uma volta de construtor.** Sete casos com resposta normativa, utilizando fixtures sintéticas onde necessário, e uma pergunta pendente de lei registrada como skip. Reaproveitar os arquivos indicados no bloco 3, conforme o pedido atual.

Ficam fora:

- Cura de produção e certificação por comparação de motores. `LEIS.md:138`.
- Resolução numérica de S3. `BACKLOG.md:2955`.
- Reprodução integral dos casos reais cujos insumos faltam.
- Completar a propriedade geral das quatro pontas e recuperar os casos ausentes da antiga `wt-v3`. `BACKLOG.md:1779`.

Leitura concluída. Nenhum arquivo criado, editado ou apagado. Resultados de execução [nao verificado].

_6812 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
