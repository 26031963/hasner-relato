# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 03:58** · publicado em **17/12/2026 04:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 03:58 · sessao c33f796b7b8a · - · - · origem=Ronald (tmux)

| Linha | Ainda cabe? | Prova e destino |
|---|---|---|
| PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA | parte | A E3/L-129 já publica quem tem ação. O C9 só mede vencimento. A tarefa preserva a prioridade do colaborador e exige ação alcançável para publicar o admin. Existe recobrança de pessoa ou disputa, com prazo e aviso. A ação de decisão pelo silêncio segue à espera do corte. A Folha usa o fio para encaminhar retenções, e o efeito em valores [não verificado]. Os 2.333 são colab-dias da sombra de novembro. `app/docs/BACKLOG.md:781`, `app/docs/CORTES.md:550`, `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814`, `app/chamados/catalogo/motor.py:54`, `app/chamados/services/cobranca.py:75`, `app/chamados/services/disputa_emissao.py:1846`, `app/folha/fora_da_folha.py:62`. |
| TOLERANCIA-NA-JUSTIFICATIVA | não, fechar a linha antiga | `JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO` substituiu PELA-SOMA, que originava a hipótese dos 13 dias. O negócio sucessor segue em `JUSTIFICATIVA-PAGA-O-PERIODO`. Hoje o DP grava aprovação, o fechamento a injeta como conjunto de datas, e o motor só inclui no abono as datas justificadas sem período trabalhado. UI do sindicato salva tolerâncias, mas a régua as declara sem efeito e a HE tem constante 10. O sucessor pode mexer em abono/falta/DSR de competência aberta. Entregue fica como foto pela decisão. Sobreposição de motor com PAR. `app/docs/BACKLOG.md:782`, `app/docs/CORTES.md:574`, `app/docs/BACKLOG.md:2527`, `app/ponto/services/justificativa.py:232`, `app/ponto/services/fechamento.py:871`, `app/ponto/motor_calculo_v2.py:2894`, `app/core/views_config.py:283`, `app/core/regua_cct.py:72`, `app/ponto/motor_calculo_v2.py:51`, `app/docs/BACKLOG.md:800`. |
| CXR-MEDIDO-EM-AUTO-NOW | sim | A obra CXR corrigiu a passagem de um único relógio para medir. A publicação segue usando a hora de escrita do snapshot como `medido_em`. Cron chama o comando, `lavrar` atualiza o snapshot, `ultimo_lavrado` o lê e `cadastro_realidade` usa a lavra. É defeito de metadado, sem escrita de rubrica/exportada pelo fluxo. Possível informar que o campo é hora da gravação. `app/docs/BACKLOG.md:935`, `app/ponto/management/commands/lavrar_cxr_do_motor.py:27`, `app/ponto/services/cxr_na_lista.py:142`, `app/ponto/services/cxr_na_lista.py:160`, `app/inteligencia/models.py:96`, `app/escala/services/cadastro_realidade.py:234`. |
| TETO-NA-LISTA-DOIS-RELOGIOS | sim | O comando tira `hoje` primeiro, e `medir` tira seu próprio `agora` para o juiz do dono. `lavrar` e `ultimo_lavrado` escrevem e leem o snapshot de lista. O par continua separado e exportada é leitura pelo comando. A correção da CXR é molde existente para o relógio único. Compartilha `ponto/turnos.py` com PAR e saldo de ESPURIA, como fonte do pareamento que a medida observa. A correção cabe no comando/medidor. `app/ponto/management/commands/lavrar_teto_do_dia.py:8`, `app/ponto/management/commands/lavrar_teto_do_dia.py:27`, `app/ponto/services/teto_na_lista.py:47`, `app/ponto/services/teto_na_lista.py:72`, `app/ponto/services/teto_na_lista.py:110`, `app/escala/services/cadastro_realidade.py:433`, `app/docs/BACKLOG.md:2128`, `app/docs/BACKLOG.md:3325`. |
| E2-EMISSORES-FATOS-DO-DIA | sim | O detector ainda lê somente `faixa == 'feriado'` do juiz, consulta a célula em seguida e usa `ChamadoColaborador.abrir`. Cadastro não unifica as decisões. O E2 levou o encerramento de feriado/folga para os eventos e a varredura para o vigia, e F1C4 curou outros quatro emissores. Sobreposição de escritor com DESLIGADO em `chamados/models.py:900` se a proposta mexer na porta, dispensável se o reparo ficar no detector. O recorte anunciado de COBPARC-FUROS está em `folha/causas.py`. Dinheiro direto/ocorrências atuais [não verificado]. `app/ponto/management/commands/detectar_ausencias.py:621`, `app/ponto/management/commands/detectar_ausencias.py:636`, `app/ponto/management/commands/detectar_ausencias.py:704`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:3`, `app/docs/BACKLOG.md:1094`, `app/docs/BACKLOG.md:1220`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:929`. |

Sondas de leitura verificadas na cópia:

- **PORTA**. O recorte atual da pauta usa `PerguntaDisputa.q_vivas()`, disputa aberta, `espera_o_texto_do_colaborador`, `pergunta_viva`, e C9 no prazo do pai (`p.disputa.chamado.prazo_sla`). Adicionar data forte e agrupar por colab-dia. `tarefa_do_dia` e `porta_da_tarefa` dão a porta publicada. Para o caso simultâneo em que sai `colab`, chamar o juiz real `_portas_da_tarefa` em `deepcopy(tarefa)`, com `carga._portas`, âncoras da própria `carga._perg[(cid,dia)]` via `chamado_que_lista(p)` e `pendentes_app=frozenset()`. A função altera só a cópia em memória e retorna `None`. `checar_cobranca` mede possibilidade de um aviso nas datas retornadas. `app/chamados/services/cobranca.py:51`, `app/chamados/services/cobranca.py:221`, `app/chamados/services/tarefa_do_dia.py:734`, `app/chamados/services/tarefa_do_dia.py:790`, `app/chamados/services/tarefa_do_dia.py:1240`.
- **CXR**. Consultar snapshots da `CHAVE` e frota. Comparar `timezone.localtime(s.calculado_em).date()` com `s.data_ref`, contar snapshots e `(colab, data)` dos `detalhe['itens']`. Chamar o leitor real `ultimo_lavrado()` para a medição que hoje é servida, cujo `medido_em` e `data_ref` vêm prontos. O histórico persiste uma versão por dia e fica sem tentativas sobrescritas. `app/ponto/services/cxr_na_lista.py:142`, `app/ponto/services/cxr_na_lista.py:152`.
- **TETO**. Cenário de virada, comparar `medir(hoje=D)` e `medir(hoje=D-1)` contra o mesmo instante simulado de madrugada de D, com patch em memória do `timezone.now`. Medir diferenças por `(colab,data,entrada,saida,dono)` e mostrar só IDs e contagens. Os snapshots não guardam o instante de leitura do juiz, então a frequência histórica precisa ficar [não verificado]. `app/ponto/services/teto_na_lista.py:39`, `app/ponto/services/teto_na_lista.py:72`, `app/ponto/services/teto_na_lista.py:110`.
- **E2**. Usar `chamados.services.feriado_reavaliar.universo()` e `espurios(qs)` para o acervo vivo cuja premissa já morreu segundo a função real. Separar folga de feriado por `fatos_do_dia`. Para outras faixas, só indício quando `dia_sem_trabalho(cel)` é verdadeiro e `celula_veta_cobranca` não vetou, respeitando a cobertura parcial. Emissão original [não verificado]. `app/chamados/services/feriado_reavaliar.py:15`, `app/chamados/services/feriado_reavaliar.py:24`, `app/chamados/juizes.py:507`, `app/ponto/marcos.py:169`.
- **Tolerância, se incluído diagnóstico do sucessor**. Data/colaborador de Justificativa aprovada. Ler `minutos_previstos_do_dia` e `realizado_do_dia(...).minutos`, comparar `max(0,previsto-realizado)` com o abono lavrado em `DiaPago` versão motor e separar `competencia_entregue`. A comparação é um indicador, pois podem coexistir outros abonos. `0 < realizado-previsto <= 16` sozinho mede excesso de trabalho, e a soma do desenho antigo fica [não verificado]. `app/ponto/models.py:147`, `app/escala/utils.py:2391`, `app/ponto/turnos.py:757`, `app/ponto/models.py:353`, `app/folha/export.py:668`.

## 17/12 03:57 · sessao 7220b2d429aa · - · - · origem=Ronald (tmux)

- **O125 — parte.** O vigia real ainda mede furos sem cobrança na competência atual, até ontem, e pula as competências trancadas. A cobrança existe pelo cartório. O anexo traz 2 colaboradores e 2 dias e manda reabrir a partir de 10. A CXR-TELA-LE-O-MOTOR entregou as assinaturas C12 da lavra do motor. A cobertura dos cinco casos antigos segue [não verificado]. Para medir o saldo CADASTRO, compare `Command().apurar(..., sem_leitura=...)` de `pautas_discordantes` com `dias_na_lista(lista(...))`, agrupando por colaborador e data e declarando as leituras inconclusivas. A saída é usar a lista e a cobrança existentes. O efeito monetário indireto depende de regularização e recálculo. Destino cadastro. `app/docs/BACKLOG.md:935,1406`; `app/docs/LEIS.md:176`; `app/ponto/services/furos_sem_cobranca.py:38,85,109,117`; `app/ponto/management/commands/pautas_discordantes.py:56,116`; `app/escala/services/cadastro_realidade.py:447,1278`.
- **GESTAO-HE-FATIA-2-LOTE-E-LIMITE — parte.** A O214 entregou limite de 15 por empresa com recusa automática, autorização diária e autorização do período de um colaborador com prévia. A seleção arbitrária e o controle visual `?dono=` faltam. O cadastro de HE pode ser editado no admin Django e o formulário operacional de empresa usa outro conjunto de campos. `decidir_he` grava e audita `DecisaoHE`, a Gestão consome `ler` e `enriquecer`, e a autorização do período pode afetar o gravado na aberta e gerar Pauta DP na exportada. A medida real é `itens_sem_decisao(..., so_acima=True)`, contando dias e colaboradores e distinguindo retrato ausente com `ler`. Saída operacional simples é usar a autorização diária ou a prévia de período. Espera PAR-PELO-TURNO, com `app/ponto/views.py` explicitamente em comum, além de `app/ponto/portas/he.py` na revisão da recusa. `app/docs/BACKLOG.md:1328,1443`; `app/docs/RELATO.md:4587,5864`; `app/colaboradores/models.py:82`; `app/colaboradores/admin.py:7–19`; `app/colaboradores/views.py:564`; `app/ponto/urls.py:17–25`; `app/ponto/views.py:949–963`; `app/templates/ponto/gestao_he.html:177–217`; `app/ponto/portas/he.py:178,297,554`; `app/ponto/services/gestao_he.py:397`; `app/ponto/services/he_pendente_lavrado.py:311`; `app/ponto/services/autorizacao_he_periodo.py:288–302`.
- **O311 — parte.** O206 pôs Cobrar no modal de disputa sem apagar respostas. A via específica `recobrar_questionario` grava prazo, nota e auditoria e declara envio mesmo se o FCM respondeu que falhou. O FCM lê o token gravado pela API. O recibo do aparelho segue [não verificado]. Meça com `q_nao_respondida` e `pergunta_viva(p, agora=agora)` os colaboradores e dias de perguntas vivas, e conte o subconjunto sem token nativo. `core.canal.canal_de_push` permite identificar quem tem algum canal, inclusive web. Usar o gesto Cobrar e mostrar o retorno real são saídas simples. Sem efeito monetário direto nessa via; impacto de retenção ou valores [não verificado]. Dependência certa com uma das cinco [não verificado]. `disputa_emissao.py` consta como sítio a classificar no COBPARC, que tem recorte ativo em `folha/causas.py`. `app/docs/BACKLOG.md:929,1654,1791`; `app/templates/chamados/partials/modal_fio.html:373–390`; `app/chamados/views_cobrar.py:35–57`; `app/chamados/views.py:1440–1452`; `app/chamados/services/disputa_emissao.py:1868–1894`; `app/chamados/fcm_utils.py:85–106`; `app/api/views_core.py:995–998`; `app/core/canal.py:19`; `app/chamados/juizes.py:971,1826`.
- **C2-REVISAO-SO-PELO-POSTO — sim.** O detector semanal grava o retrato, e `colabs_em_revisao` usa o mesmo posto e exclusão pelo estado de desligamento. A C8 lê essa função e o geofence troca a acusação `ponto_fora` por `vinculo_divergente` quando a revisão está presente. A régua `vinculo_diverge` atual fica fora da decisão. Meça a interseção entre a revisão atual e `vinculo_diverge(c) is False`, com um dia de observação e sem atribuir data histórica da correção [não verificado]. O posto já permite corrigir coordenadas, e a lavra semanal deixa um saldo de classificação. O código afeta cadastro e alerta, sem efeito direto no dinheiro. Destino obra se medido. `app/docs/BACKLOG.md:1875,1910`; `app/config/crons.py:646`; `app/ponto/services/vinculo_na_lista.py:113,140`; `app/escala/services/cadastro_realidade.py:395`; `app/ponto/services/geofence.py:64,70,308–327`; `app/colaboradores/views.py:803,898,915`.
- **H12H06-A-FILA — rótulo vivo.** O Raio-X usa a lista real dos dias após RAIOX-DIAS-DERIVA, mas ainda rotula só pela presença da data. A porta grava data antecipada no agendamento e só depois efetiva `situacao`. Meça comparando o rótulo com `esta_desligado(c)` nas linhas de `dias_que_seguram`, contando as datas da matriz. O estado pronto para apresentação existe em `com_estado_do_desligamento`. A etiqueta não escreve folha. O H12 e o H06 corrigiram as respectivas regras de dinheiro, e o teste agora consulta o juiz da grade, mas só com previsto zero na fixture. DESLIGADO toca `app/api/views.py`, incluindo a rota usada pelo teste como arquivo comum, e PAR compartilha `app/folha/views.py` em outro endpoint. `app/docs/BACKLOG.md:745,2079–2080,2108`; `app/docs/RELATO.md:4126,5492`; `app/folha/views.py:574–599,644`; `app/folha/fora_da_folha.py:129–178`; `app/folha/export.py:55–60,971–984`; `app/colaboradores/services/desligamento.py:26,103,145,166`; `app/chamados/services/materializacao.py:1144–1150`; `app/api/tests/test_falta_na_resposta.py:44–60`.

## 17/12 03:57 · sessao 006c2f20a2df · - · - · origem=Ronald (tmux)

- **V-FASE-FILA-PENDENTE-912 — parte, espera O141/L-118.** A O261-V-FASE eliminou o cálculo na API. `censo_fase_12x36 --lavrar` escreve a foto e a rota lê `ultimo_lavrado`. A entrada `_p` ainda atribui à rota a descrição antiga de classe C. O resíduo é documental e o rito de baixa exige condição literal, sonda de frota e contador no mesmo commit. Sem efeito direto sobre dinheiro. [app/ponto/management/commands/censo_fase_12x36.py:270] [app/api/views_mensageria.py:1695] [app/core/juizes.py:999] [app/docs/BACKLOG.md:1969] [app/docs/LEIS.md:141] [nao verificado]
- **V-FASE-FILA-FIO-ADMIN-SEM-PORTA — não, fechar.** CADASTRO tem link no fio e Plano de Folgas no vínculo do dia, inclusive antes do piso. O teste abre e efetiva a correção. A porta exigível do vigia passou a vir da tarefa, deixando `fio_do_admin` como classificação legal de dias sem porta da tarefa. A FOLGA-ALCANCA-O-DIA removeu o corte da competência anterior da correção de folga. [app/escala/services/cadastro_realidade.py:796] [app/escala/services/cadastro_realidade.py:1098] [app/escala/tests/test_o261_v_fase_na_lista.py:210] [app/chamados/services/vigia_fio.py:637] [app/chamados/services/vigia_fio.py:660] [app/docs/BACKLOG.md:2866] [nao verificado]
- **V-FASE-FILA-MIUDOS — parte, medir.** O fio oferece a primeira proposta. O POST já procura pela assinatura e vínculo. A sonda usa `propostas(hoje=hoje)` e `proposta_do_fio(colab)` para contar os vínculos omitidos e os dias explícitos em `chamados_que_morreriam[*]['dia']`. C10 ainda lê `aplicavel` lavrado, que pode defasar até o cron de 08:33, mas a URL atual usa o dono e o vínculo. Compare `ultimo_lavrado(hoje)['itens']` com `piso_de_aplicacao(Empresa, hoje)` para contar deriva. O teste substring continua, o pré-filtro de pautas tem selo de correção e `JUIZES.md` ainda não declara a lavra de fase. C9 ainda lê última lavra global sem passar o dia. A decisão da proposta grava pela porta com guarda de competência, por padrão a partir do piso corrente. O propositor lê `ponto/turnos.py`, arquivo comum à PAR e ao saldo da ESPURIA-TELA, sem dependência de pouso provada para exibir propostas adicionais. [app/chamados/services/proposta_no_fio.py:59] [app/chamados/services/proposta_no_fio.py:105] [app/escala/services/propositor.py:617] [app/escala/services/propositor.py:730] [app/escala/services/cadastro_realidade.py:431] [app/escala/services/cadastro_realidade.py:473] [app/config/crons.py:692] [app/escala/tests/test_o261_v_fase_na_lista.py:205] [app/escala/tests/test_o261_v_fase_na_lista.py:442] [app/docs/JUIZES.md:147] [app/escala/services/propositor.py:106] [app/docs/BACKLOG.md:753] [app/docs/BACKLOG.md:3325]
- **O-OUTBOX-PUSH-ANTES-DO-COMMIT — sim.** O repasse envia dentro de `atomic`, a recobrança envia dentro do `atomic` da view, e o detector pode enviar dentro do `atomic` do cartório. Web Push, FCM e supervisão são consumidores. É ordem de efeito externo, sem alteração direta de rubrica. O O-OUTBOX entregue trata `EventoCelula`. A única medida de leitura disponível é de exposição, usando `qs_na_fila(agora=agora)`, `dias_do_fato`, `chamado_orfao_e_regularizavel` e `dia_na_lista_do_admin`. Envio que sobreviveu a rollback fica [nao verificado]. `disputa_emissao.py` é comum à ficha COBPARC, mas como sítio a classificar. O recorte de obra registrado é `folha/causas.py`. [app/chamados/services/disputa_emissao.py:1072] [app/chamados/services/disputa_emissao.py:1334] [app/chamados/services/disputa_emissao.py:1882] [app/chamados/services/disputa_emissao.py:1933] [app/chamados/views.py:1429] [app/ponto/services/cartorio.py:2206] [app/ponto/management/commands/detectar_ausencias.py:786] [app/docs/CORTES.md:510] [app/docs/BACKLOG.md:929] [app/docs/BACKLOG.md:2229]
- **E-SEM-VIVA-EMPRESA-1 — não, fechar.** O corte declarou a empresa 1 fora de operação. A CLASSE-D faz `censo_alcance` respeitar `Empresa.em_rollout`, que já é editável na tela. A tupla estática continua no cron do cartório e o resíduo tem a ficha separada EMPRESAS-EM-OPERACAO-LE-CADASTRO. O anexo registra 1 colaborador de teste e 19 dias históricos. Para confirmar cadastro e alarme na sombra, `censo_alcance(empresas=[1], agora=agora)` imprime `alcance_universo` e a classe `alcance_e_detalhe.get('sem_pergunta_viva', 0)`, acompanhadas do valor cadastral. [app/docs/CORTES.md:592] [app/chamados/services/vigia_fio.py:282] [app/chamados/services/vigia_fio.py:560] [app/templates/colaboradores/empresa_form.html:34] [app/config/crons.py:17] [app/config/crons.py:671] [app/docs/BACKLOG.md:2522] [app/docs/BACKLOG.md:2785] [nao verificado]

## 17/12 03:56 · sessao 01a800dde39e · UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: alinhar o total da pílula com o destino e preservar a consulta ao histórico | onde: app/templates/chamados/painel_gestao.html:111

## BLOQUEIA

1. **A pílula pode mostrar 2 e abrir uma tela com 1.** Em 22/11, A tem corte 21 e um dia pendente na anterior, 20/11. B tem corte 25 e um dia pendente na corrente, 22/11. O teste já monta esse recorte de novembro e confirma soma 2 e destino A. O link abre só a foto de A, cujo `totais.sem_decisao` é 1. O teste que segue os links e confere o total após decisões gravadas depois da foto usa uma empresa só. `app/chamados/tests/test_atalho_he_na_central.py:154`, `app/chamados/tests/test_atalho_he_na_central.py:256`, `app/templates/chamados/painel_gestao.html:111`, `app/ponto/views.py:928`, `app/ponto/services/gestao_he.py:389`
2. **Relatórios pode afirmar zero sobre uma foto que pulou.** Se a corrente entregue tem um dia lavrado sem decisão e a anterior está vazia, o card diz “Nenhum dia sem decisão no que já foi lavrado”. A Gestão de HE ainda mostra 1. O TXT pode sair com dia sem decisão abaixo do limite. `app/ponto/services/gestao_he.py:473`, `app/templates/relatorios/index.html:131`, `app/ponto/views.py:943`, `app/templates/ponto/gestao_he.html:57`, `app/folha/porta_export.py:229`
3. **A consulta histórica perde o atalho para um perfil que pode ler HE.** Com a corrente entregue e a anterior vazia, a Central perde o link genérico que existia. Um `staff` com apenas `ver_folha` abre Gestão de HE, mas fica sem o caminho pela Central, pelo índice de Relatórios e pelo atalho do Espelho. O dia segue consultável na Gestão por empresa, mês e ano, e no PDF. `x_1_diff.txt` [nao verificado quanto à linha do anexo], `app/templates/chamados/painel_gestao.html:110`, `app/chamados/views.py:37`, `app/ponto/tests/test_bo_gestao_he_acesso.py:34`, `app/relatorios/views.py:21`, `app/ponto/views.py:175`, `app/ponto/views.py:810`, `app/ponto/views.py:943`

## FILA

1. **O título promete dias “aguardando ciência”.** A soma inclui todo dia sem decisão vigente, inclusive o dia abaixo do limite que cabe ao sistema. A distinção já existe na Gestão de HE. `app/templates/chamados/painel_gestao.html:112`, `app/ponto/services/gestao_he.py:32`, `app/ponto/services/gestao_he.py:305`, `app/ponto/services/gestao_he.py:494`
2. **Custo por carga cheia, tanto no painel quanto no índice.** Antes, 1 consulta de empresas + 1 foto por empresa + 1 consulta de decisões por foto com colaboradores. Depois, 1 de empresas + 2 chamadas K6 por empresa, com uma terceira se a anterior passar na seleção, + 1 foto por tripla que passar no K6 final + 1 consulta de decisões por foto com colaboradores. Cada K6 custa 1 SQL sem registro ou 2 com registro. Com as duas competências sem entrega, são **+4 a +8 SQL por empresa**, ou **+16 a +32** nas quatro da sonda. O parcial HTMX custa **0 SQL de HE**. Totais integrais das páginas e latência [nao verificado]. `app/chamados/views.py:743`, `app/chamados/views.py:763`, `app/relatorios/views.py:49`, `app/ponto/services/he_pendente_lavrado.py:311`, `app/ponto/services/he_pendente_lavrado.py:342`, `app/ponto/services/gestao_he.py:92`, `app/ponto/services/gestao_he.py:473`, `app/folha/export.py:700`, `app/folha/models.py:203`, `x_3_medida.txt:3`

## Contrato conferido

- **Dicionário.** `pendentes_na_central` escreve `mes`, `ano` e `rotulo` para o link e o rótulo, `destino` para o link, `empresas[{pk,nome,pendentes}]` para escolher o destino e detalhar o título, e `sem_retrato` por recorte para o título e o travessão. Relatórios lê `pendentes` total, `sem_retrato` deduplicado e `recortes` para as linhas. `competencias` é a lista cronológica de rótulos, lida pelos testes. Na busca da cópia, os leitores encontrados da forma antiga foram esses templates e testes. Outros consumidores em execução [nao verificado]. `app/ponto/services/gestao_he.py:480`, `app/ponto/services/gestao_he.py:497`, `app/templates/chamados/painel_gestao.html:110`, `app/templates/relatorios/index.html:119`, `app/ponto/tests/test_tela_gestao_he_filtros.py:327`
- **Foto e decisão.** O lavrador escreve `data_ini`, `data_ref`, `colabs[].colab` e `colabs[].dias[].data`. Central e Gestão leem esses campos e consultam a decisão vigente pela mesma chave colaborador × dia, com as duas pontas da janela inclusivas. A data vem do dia da jornada publicado no Espelho. O contador ignora `pendentes` e `estado` congelados na foto. A conta por dia já era paralela à da Gestão e compartilha `estado_por_dia`. A seleção reutiliza a janela e o K6, com uma data local por carga. `app/ponto/services/he_pendente_lavrado.py:74`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/he_pendente_lavrado.py:179`, `app/ponto/services/espelho.py:356`, `app/ponto/services/gestao_he.py:92`, `app/ponto/services/gestao_he.py:267`, `app/ponto/services/gestao_he.py:302`, `app/ponto/services/gestao_he.py:468`
- **Bordas.** Em 22/11, corte 21 abre dezembro e corte 25 mantém novembro. Dezembro vem antes de janeiro na virada. Inativas ficam fora. A corrente sem entrega aparece mesmo zerada. A anterior imediata aparece com pendência ou foto ausente. Foto ausente produz `—` só naquele recorte. TXT vigente tira a tripla, invalidação sem substituta a torna elegível novamente e reemissão vigente volta a tirá-la. `FechamentoMensal` aberto não muda a fila. `app/ponto/janelas.py:36`, `app/colaboradores/queries.py:78`, `app/ponto/services/gestao_he.py:473`, `app/ponto/services/gestao_he.py:501`, `app/templates/chamados/painel_gestao.html:114`, `app/folha/export.py:700`, `app/folha/models.py:174`, `app/ponto/tests/test_tela_gestao_he_filtros.py:345`
- **Selos e produção.** As guardas antigas de decisão viva e nome da empresa sem foto têm substitutos. Falta seguir o link com duas empresas positivas no mesmo recorte. O anexo registra 8.457 testes verdes e dez mutantes mortos. Reexecução, hash Git da cópia, distribuição dos 81 dias por empresa e número efetivamente renderizado em produção [nao verificado]. `app/chamados/tests/test_atalho_he_na_central.py:169`, `app/chamados/tests/test_atalho_he_na_central.py:256`, `app/ponto/tests/test_tela_gestao_he_filtros.py:360`, `x_5_red.txt:1`, `x_2_brief.md:3`

## 17/12 03:55 · sessao 18e3138d64e2 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: medir recuo, plantio e efeito nas comps 10–12 | onde: app/ponto/portas/celula.py:303

O bloqueio é para fechar o O180. A sonda encontrou **5.531 dias-colab, todos passados na rodada**. A cópia ainda tem caminhos que deixam uma célula futura apontar para a geradora vencida ou repõem esse carimbo. A participação desses caminhos nos 5.531 dias está [nao verificado]. `x_2_saida.txt:1` · `app/ponto/portas/celula.py:303` · `app/ponto/portas/celula.py:928`

## 1. O que a sonda contou

**O predicado descrito é o mesmo nos dois relatos**: a data da célula passa do `data_fim` da sua própria geradora. A cópia também registra os 2.986 em 102 colaboradores. A consulta antiga, o recorte e a identidade das linhas entre os retratos estão [nao verificado]. Os números são comparáveis como medidas do mesmo sintoma. **A diferença de 2.545 células não mede plantios novos nem crescimento confirmado do estoque.** Uma célula já existente entra na contagem quando o fim da geradora recua. `x_3_linha.txt:1` · `x_1_sonda.py:138` · `x_2_saida.txt:1` · `app/folha/export.py:1051` · `app/colaboradores/services/vinculo.py:639`

| Campo | O que significa |
|---|---|
| `linha`, `universo` | `O180` identifica o bloco. “Células com geradora de fim declarado” descreve a base de candidatas. `x_1_sonda.py:142` · `x_1_sonda.py:161` · `x_2_saida.txt:1` |
| `candidatas` | **99.165** células cuja geradora tem `data_fim` preenchido. Inclui células dentro da vigência. O bloco não restringe ano, competência, situação da pessoa ou origem da célula. `x_1_sonda.py:142` · `x_2_saida.txt:1` |
| `dias_colab`, `colabs`, `por_id` | **5.531** células após o próprio fim, **213** colaboradores distintos e a contagem por ID de colaborador. A chave única `(colaborador, data)` torna cada célula um dia-colab. `x_1_sonda.py:143` · `x_1_sonda.py:152` · `x_1_sonda.py:162` · `app/escala/models.py:1975` · `x_2_saida.txt:1` |
| `por_competencia` | Contagem por competência do **dia da célula**, empresa e presença de TXT vigente. `exportada` significa TXT vigente. `sem_txt_vigente` ainda admite guarda por holerite publicado. `x_1_sonda.py:47` · `x_1_sonda.py:153` · `app/ponto/services/fechamento.py:1926` · `app/folha/export.py:692` · `app/folha/export.py:709` |
| `carimbos` | **2.933** com `trabalha is True`, **322** com `regenerada_em` preenchido e **5.531** com data estritamente anterior ao dia local da rodada. São contagens sobrepostas. `predicados_divergem` contaria uma linha pós-fim que a função de cobertura aceitasse. A chave ausente equivale a zero incrementos nesse bloco. `x_1_sonda.py:148` · `x_1_sonda.py:158` · `app/escala/alimentacao.py:213` · `x_2_saida.txt:1` |

Por competência, são **614 na 08, 1.247 na 09, 1.596 na 10, 1.685 na 11 e 389 na 12**. As comps 10–12 somam **3.670**, todas nos grupos `sem_txt_vigente`. Os IDs distintos desse recorte e as células que ainda eram futuras **na data do recuo** estão [nao verificado]. O `por_id` global traz 14 para col882. Quais delas pertencem à EC1059 citada no caso antigo está [nao verificado]. `x_2_saida.txt:1` · `x_3_linha.txt:1`

## 2. Quem planta, mantém ou deixa sobrar

Aqui, **futura** é `data > hoje` no ato examinado. O suplemento de cadastro pega as futuras **geradas já existentes**, sem teto. A regeneração do vínculo encerrado limpa a FK se a célula é dele, está liberada pela guarda da lavra e nenhum outro vínculo cobre o dia. Se outro cobre, a limpeza pula o dia. O suplemento chama o vínculo recebido, e a troca da FK depende de chamar também o sucessor. Até hoje, o ramo fora da vigência pode apagar os marcos e conservar a FK histórica. `app/ponto/services/cadastro_futuro.py:7` · `app/ponto/services/cadastro_futuro.py:54` · `app/ponto/portas/celula.py:303` · `app/ponto/management/commands/gerar_celulas.py:269`

| Escritor de célula | Depois do ato, pode sobrar futura com FK vencida? |
|---|---|
| `gerar_celulas_periodo` | **Sim, se já existia.** O gerador pula futuras existentes e editadas. Para plantar, exige cobertura da EC carregada. Como carrega a EC antes do `create`, um recuo concorrente pode ocorrer entre a leitura da EC aberta e o plantio, quando o suplemento ainda não encontra a célula. Ocorrência na sombra [nao verificado]. `app/ponto/portas/celula.py:1008` · `app/ponto/portas/celula.py:1033` · `app/ponto/portas/celula.py:1047` · `app/ponto/services/cadastro_futuro.py:23` |
| `regenerar_celulas_vinculo`, inclusive `regenerar_celulas_dia` | **Sim**, para editadas, dias protegidos pela lavra, dias fora do alcance ou dias cobertos por outro vínculo sem regeneração pelo sucessor. Planta ou troca para a EC recebida quando ela cobre o dia. A porta de exportada pode abrir a guarda por ato e pula dias com mais de um candidato. `app/ponto/portas/celula.py:281` · `app/ponto/portas/celula.py:303` · `app/ponto/portas/celula.py:332` · `app/ponto/portas/celula.py:872` · `app/ponto/portas/regen_exportada.py:241` |
| `editar_dia`, inclusive troca de plantão | **Sim**, se a edição pela juíza recusa a FK vencida ou a lavra barra o ato. Se recebe vínculo explícito que cobre o dia, como no Plano de Folgas, grava a FK válida. `app/ponto/portas/celula.py:685` · `app/ponto/portas/celula.py:704` · `app/ponto/portas/celula.py:725` · `app/ponto/portas/celula.py:812` · `app/escala/folgas.py:399` |
| `reverter_regeneracao_dia` | **Sim, inclusive repõe a FK vencida.** Usa `dna_anterior.vinculo_id` sem testar a cobertura desse vínculo. O teste da cópia afirma a reposição para amanhã após um encerramento sem sucessor. O comando `aplicar_col900` exige dono válido *antes* de chamar a porta, mas esse dono pode ser o sucessor e a foto anterior pode nomear a EC vencida. Uso em produção [nao verificado]. `app/ponto/portas/celula.py:916` · `app/ponto/portas/celula.py:928` · `app/ponto/tests/test_cadastro_futuro_c5.py:244` · `app/ponto/management/commands/aplicar_col900.py:173` |
| `lavrar_veredito`, `desfazer_julgamento_da_futura`, `carimbar`, `carimbar_precedencia`, `carimbar_insumos_em_lote` | **Sim, se já existia.** Mantêm julgamento, ata, precedência ou insumos e preservam a FK. Na remoção da própria EC, o FK tem `SET_NULL`. Snapshot e desfazer do ESCALA-AUTO recusam remover a geradora de uma editada. `app/ponto/portas/celula.py:1282` · `app/ponto/portas/celula.py:1315` · `app/ponto/portas/celula.py:1374` · `app/ponto/portas/celula.py:1398` · `app/ponto/portas/celula.py:1413` · `app/escala/models.py:1831` · `app/colaboradores/services/vinculo.py:1028` · `app/colaboradores/services/vinculo.py:1140` |

O cron, a materialização pelo veredito e o reparo BUG115 chegam à porta de geração. Sinais de vigência e âncora, mudanças de tipo, folgas e feriados chegam à porta de regeneração. No evento de feriado por data, uma geradora recusada pela juíza fica sem chamada para regenerar. `app/config/crons.py:467` · `app/ponto/services/veredito_celula.py:517` · `app/ponto/management/commands/curar_residuo_bug115.py:138` · `app/escala/signals.py:73` · `app/escala/signals.py:125` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/folgas.py:308` · `app/escala/folgas.py:408` · `app/escala/folgas.py:688` · `app/colaboradores/services/vinculo.py:919` · `app/colaboradores/services/vinculo.py:966` · `app/ponto/services/cadastro_futuro.py:87`

### Atos que gravam `data_fim`

| Ato | Resultado para futura com FK vencida |
|---|---|
| **Desligar** por `fechar_vinculos_ativos` → `fechar_vigencia` | Grava o fim em lote e roda o suplemento desde o menor fim + 1. **Pode sobrar** nas guardas acima ou quando outra EC cobre o dia e o ato só chama as encerradas. Uma EC que começa depois da demissão pode ser recusada pelo fechamento e continuar cobrindo aquele dia. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:619` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/services/vinculo.py:655` · `app/colaboradores/services/vinculo.py:853` |
| **Desvincular** na tela ou pelo backfill de desligados → `encerrar_vinculo` | Grava com `save` e o signal chama a regeneração do próprio vínculo. **Pode sobrar** pelas guardas ou por outro vínculo válido sem passada do sucessor. `app/escala/views.py:283` · `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:57` · `app/colaboradores/services/vinculo.py:833` · `app/escala/signals.py:54` · `app/escala/signals.py:80` |
| **Aplicar vínculo ou troca** | Fecha ativas anteriores e inativas sobrepostas em `D-1`, reabre a EC reaproveitada com `None` ou cria a nova aberta, e chama o sucessor. As futuras geradas e liberadas cobertas pelo sucessor migram. **Podem sobrar** editadas, protegidas ou, conforme a transação do chamador, células cuja passada do sucessor falhe após o bloco que gravou a vigência. Absorver posteriores altera `ativa` e conserva o fim. `app/colaboradores/services/vinculo.py:213` · `app/colaboradores/services/vinculo.py:243` · `app/colaboradores/services/vinculo.py:279` · `app/colaboradores/services/vinculo.py:309` · `app/colaboradores/services/vinculo.py:327` · `app/colaboradores/services/vinculo.py:797` |
| **ESCALA-AUTO aplicar ou desfazer** | Aplicar fecha a antiga em `D-1`. Desfazer depois do início fecha a nova na véspera da volta. O executor chama o sucessor até o máximo de células existentes, e **podem sobrar** as protegidas pela guarda ou pela edição. Desfazer antes do início reabre a antiga com `None` e remove a nova, sujeito à recusa por célula editada. `app/colaboradores/services/vinculo.py:1116` · `app/colaboradores/services/vinculo.py:1133` · `app/colaboradores/services/vinculo.py:1149` · `app/escala/services/escala_auto_executor.py:52` · `app/escala/services/escala_auto_executor.py:99` · `app/escala/services/escala_auto_executor.py:143` |
| **Corrigir vigência impossível** | Reabre ou estende o fim inválido e chama o suplemento. O comando também fecha outras ECs em `D-1`. **Pode sobrar** FK das outras se o alvo já estava são, a reabertura foi pulada e o fechamento viu cobertura pelo alvo. `app/colaboradores/services/vinculo.py:709` · `app/colaboradores/services/vinculo.py:728` · `app/colaboradores/services/vinculo.py:744` · `app/escala/management/commands/corrigir_vinculo_vigencia.py:85` · `app/escala/management/commands/corrigir_vinculo_vigencia.py:98` |
| **Corrigir escala retroativa** | No lugar, grava novo fim com `save`, aciona o signal e chama o suplemento do alvo. **Pode sobrar** pelas guardas ou por cobertura de uma EC que o comando não regenerou. `--novo-trecho` cria uma EC já finita e chama a regeneração do alvo, sem recuar a EC original por essa criação. `app/colaboradores/services/vinculo.py:972` · `app/colaboradores/services/vinculo.py:982` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:243` |
| **Restaurar snapshot na recusa de aceite** | Restaura fins por `update` e chama todas as ECs preservadas. **Podem sobrar** editadas ou protegidas cuja geradora continua no snapshot. A exclusão de uma EC retira a FK das suas células, sujeita à recusa por edição humana. `app/chamados/services/acoes_chamado.py:149` · `app/colaboradores/services/vinculo.py:1011` · `app/colaboradores/services/vinculo.py:1028` · `app/colaboradores/services/vinculo.py:1037` |

O model admin da cópia é somente leitura. Atos manuais de produção fora desses caminhos estão [nao verificado]. `app/escala/admin.py:31`

## 3. O que muda nos leitores

**Pode mudar número e tela, mesmo com dia e marcos iguais aos de uma sucessora válida.** Com FK vencida, `vinculo_do_dia` devolve `None` antes de considerar qualquer outra EC. A aritmética de vigência só escolhe uma alternativa quando o mapa não fornece célula com geradora. Há caso escrito no teste para a coexistência de FK vencida e sucessora válida. `app/escala/alimentacao.py:281` · `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:320`

| Leitor | Efeito da recusa da geradora |
|---|---|
| Previsto e portão do TXT | `minutos_previstos_do_dia` devolve zero. O portão pode reter em `cadastro_zero` quando o mensal está zerado, há pelo menos duas batidas apuráveis e nenhum dia com previsto na janela. O código registra col882 como testemunha histórica. `app/escala/utils.py:2417` · `app/folha/export.py:1049` |
| Juiz da batida, turnos, espelho, cartão/PDF e fechamento | O juiz devolve `desalinhado` antes de ler as lâmpadas. Espelho e PDF usam o vínculo resolvido para o regime exibido. O fechamento fatia por vigência e ainda tem um ramo separado de horas órfãs, portanto o resultado mensal não se deduz do zero de previsto. `app/ponto/juiz_batida.py:249` · `app/ponto/turnos.py:1645` · `app/ponto/services/espelho.py:281` · `app/relatorios/pdf_espelho.py:249` · `app/ponto/services/fechamento.py:266` · `app/ponto/services/fechamento.py:1029` |
| Precedência, frota e Dia do Colaborador | A precedência ainda lê `trabalha` congelado. O relatório de frota pode perder o ciclo ou sair do filtro por ciclo e ainda contar o `trabalha` da célula. O Dia do Colaborador pode continuar mostrando marcos da ata/DNA. O diagnóstico de escala também lê marcos do DNA e seleciona o rótulo de vigência pela cobertura. `app/ponto/precedencia.py:347` · `app/relatorios/dia_da_frota.py:37` · `app/ponto/services/dia_do_colab.py:84` · `app/ponto/services/diagnostico_escala.py:49` · `app/ponto/services/diagnostico_escala.py:137` |
| Feriado, extra do calendário, cobrança e vigia | O feriado local usa o lugar do vínculo resolvido. O calendário pode ficar com zero de extra declarada. O suprajuiz pode classificar o caso como cadastro. O vigia mede futuras geradas cuja geradora foi recusada, antes do cron. `app/core/feriados.py:135` · `app/colaboradores/services/calendario.py:502` · `app/ponto/supra_juiz.py:162` · `app/ponto/services/vigia_cadastro_futuro.py:24` · `app/ponto/services/vigia_cadastro_futuro.py:61` |

Quantos dos 5.531 têm sucessora válida, quantos têm desenho igual e quantos efetivamente alteram tela, minutos, retenção ou rubrica estão [nao verificado]. A sonda mede o carimbo vencido e três atributos da célula. `x_1_sonda.py:148` · `x_2_saida.txt:1`

## 4. Sonda de leitura para 10, 11 e 12/2026

O script repete o recorte O180 e cruza **a criação da linha** com o último recuo **documentado** que tirou aquele dia da vigência. Ele parte do fim atual e segue para trás enquanto os fins da trilha encadeiam. `gerada_em` não data uma troca posterior de FK. Trilhas legadas com ID ambíguo, atos sem antes/depois estruturado e trocas anteriores de FK podem deixar a origem [nao verificado]. `app/escala/models.py:1841` · `app/core/models.py:295` · `app/colaboradores/services/vinculo.py:645` · `app/colaboradores/services/vinculo.py:1037` · `app/escala/services/vigencia_sem_trilha.py:9`

Para o desenho, usa a juíza sem o carimbo investigado, calcula o triestado de trabalho da EC válida e compara os marcos do DNA, incluindo a segunda pausa. Cada saída traz contagens, IDs, cruzamento dos três eixos e o plantio mais recente da competência. Execução contra a sombra e valores dos baldes [nao verificado]. `app/escala/alimentacao.py:297` · `app/escala/models.py:1391` · `app/escala/models.py:1791` · `app/ponto/management/commands/gerar_celulas.py:73`

```python
import json
from collections import defaultdict
from datetime import date

from django.db import connection, transaction
from django.db.models import F
from django.utils import timezone
from django_tenants.utils import schema_context

from core.models import LogAuditoria
from escala.alimentacao import (
    escalas_do_periodo_por_colab, folgas_do_periodo,
    vinculo_cobre_a_data, vinculo_do_dia,
)
from escala.models import CelulaDia
from ponto.management.commands.gerar_celulas import montar_dna
from ponto.services.fechamento import competencia_do_fato


def fim_auditado(valor):
    return None if valor in (None, 'None') else date.fromisoformat(valor)


def ordem_do_plantio(cel, atos):
    fim = cel.escala_geradora.data_fim
    for pk, instante, antes, depois in atos:
        if antes == depois:
            continue
        try:
            anterior, novo = fim_auditado(antes), fim_auditado(depois)
        except (TypeError, ValueError):
            return 'fim_auditado_invalido', pk
        if anterior == novo:
            continue
        if novo != fim:
            return 'trilha_descontinua', pk
        if anterior is None or cel.data <= anterior:
            if cel.gerada_em == instante:
                return 'mesmo_instante', pk
            ordem = 'antes' if cel.gerada_em < instante else 'depois'
            return ordem + '_do_recuo_documentado', pk
        fim = anterior
    return 'sem_recuo_documentado', None


def comparar(cel, valida, folgas):
    if valida is None:
        return 'sem_vigencia_valida', 'sem_referencia'
    esperado = valida.eh_dia_trabalho_calculado(cel.data, folgas=folgas)
    if cel.trabalha is not esperado:
        return 'com_vigencia_valida', 'diferentes'
    if 'marcos' not in (cel.dna or {}):
        return 'com_vigencia_valida', 'sem_foto_de_marcos'
    dna = montar_dna(valida, cel.data, esperado)
    lidos = CelulaDia.marcos_presentes(cel.dna['marcos'])
    previstos = CelulaDia.marcos_presentes(dna['marcos'])
    return 'com_vigencia_valida', ('iguais' if lidos == previstos else 'diferentes')


def medir():
    comps = {m: [] for m in (10, 11, 12)}
    qs = CelulaDia.objects.filter(
        escala_geradora__data_fim__isnull=False,
        data__gt=F('escala_geradora__data_fim'),
    ).select_related('escala_geradora', 'colaborador__empresa').order_by('pk')
    for c in qs.iterator(chunk_size=500):
        mes, ano = competencia_do_fato(c.colaborador, c.data)
        if ano == 2026 and mes in comps and not vinculo_cobre_a_data(c.escala_geradora, c.data):
            comps[mes].append(c)

    celulas = [c for lista in comps.values() for c in lista]
    vinculos, folgas = {}, {}
    atos = defaultdict(list)
    if celulas:
        ini = min(c.data for c in celulas)
        fim = max(c.data for c in celulas)
        vinculos = escalas_do_periodo_por_colab({c.colaborador_id for c in celulas}, ini, fim)
        folgas = folgas_do_periodo({e.pk for grupo in vinculos.values() for e in grupo}, ini, fim)
        logs = LogAuditoria.objects.filter(
            modelo='EscalaColaborador', acao='editar',
            objeto_id__in={c.escala_geradora_id for c in celulas},
            valor_antes__has_key='data_fim', valor_depois__has_key='data_fim',
        ).order_by('-criado_em', '-pk').values_list(
            'objeto_id', 'pk', 'criado_em', 'valor_antes', 'valor_depois',
        )
        for ec_id, pk, instante, antes, depois in logs.iterator(chunk_size=500):
            atos[ec_id].append((pk, instante, antes['data_fim'], depois['data_fim']))

    for mes, lista in comps.items():
        baldes = defaultdict(list)
        for c in lista:
            cid, ec_id = c.colaborador_id, c.escala_geradora_id
            valida = vinculo_do_dia(cid, c.data, vinculos.get(cid, []), celulas={})
            cobertura, desenho = comparar(c, valida, folgas)
            plantio, log_id = ordem_do_plantio(c, atos[ec_id])
            baldes[plantio, cobertura, desenho].append([
                c.pk, cid, c.data.isoformat(), ec_id,
                valida.pk if valida else None, log_id,
                c.origem, bool(c.regenerada_em),
            ])
        recente = max((c.gerada_em for c in lista), default=None)
        print(json.dumps({
            'competencia': f'2026-{mes:02d}',
            'dias_colab': len(lista),
            'colabs': len({c.colaborador_id for c in lista}),
            'plantio_mais_recente': timezone.localtime(recente).isoformat() if recente else None,
            'celula_ids_no_plantio_mais_recente': [c.pk for c in lista if c.gerada_em == recente],
            'colunas': ['celula_id', 'colab_id', 'dia', 'geradora_id', 'vigente_id',
                        'log

[truncado em 20000 de 22217 caracteres]

## 17/12 03:54 · sessao bbb663008a63 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir O179 na sombra, conferir O314 no recibo e abrir o diff por matrícula da O294 | onde: x_1_sonda.py:105

## O314 — sair do previsto não gera uma segunda rubrica de desconto

A sonda encontrou **125 dias-colab de falta com minutos em 47 pessoas**. Em **122 dias de 46 pessoas**, o previsto que entra no fechamento fica em zero, o juiz da escala devolve previsto positivo e a data entra na lista de falta. São **121 dias classificados como `falta` e um como `fora_vinculo`**. O balde de sobreposição com ausência supressora ficou vazio pelo predicado da sonda. A lista de datas, sozinha, ainda não prova que a linha foi emitida ou importada. [x_2_saida.txt:4] [app/ponto/services/dia_pago.py:421–437] [app/folha/export.py:828–855]

### Um dia com 660 minutos previstos e 660 minutos de falta

A conta abaixo supõe uma data de falta sem trabalho, crédito ou outra ocorrência remunerável no dia. Os 660 minutos de falta são o **rateio da ausência aprovada**. O rateio pode ser diferente da jornada prevista, pois divide os minutos do registro pelo número de datas da ausência inteira. [app/folha/export.py:95–122] [app/folha/export.py:125–143] [app/ponto/services/dia_pago.py:191–213] [app/ponto/services/dia_pago.py:293–323]

| Campo | O que esse dia acrescenta ao gravado e ao TXT |
|---|---|
| Previsto, abono e realizado da grade | **0 min previstos, 0 min abonados e 0 min realizados** para a soma da grade. Em relação a um dia de trabalho de 660 min, são **−660 min e −1 dia previsto**. A lista somada admite `trabalho` e `ausencia`; `falta` e `fora_vinculo` ficam fora. [app/ponto/services/fechamento.py:1289–1310] [app/ponto/services/fechamento.py:1329–1332] [app/ponto/services/dia_pago.py:421–437] |
| Falta em horas | **660 ÷ 60 = 11,00 h** em `DiaPago.horas_falta` e **+11,00 h** no total mensal antes do arredondamento do fechamento. O mapa é o mesmo nas duas gravações. O emissor não lê `horas_falta` para gerar uma linha de horas de falta integral. [app/ponto/services/fechamento.py:1136–1138] [app/ponto/services/fechamento.py:1241–1244] [app/ponto/services/fechamento.py:1425–1438] [app/ponto/services/dia_pago.py:305–308] [app/folha/export.py:843–855] |
| Falta em dias | **+1 dia** no valor do registro `10` e **um registro filho `11`** com a data, se a pessoa passar pelo portão, o mensal tiver status elegível e a rubrica estiver configurada. Na `8792` do tipo `dias`, um único dia no bloco sai com o campo de valor `000000001`, mais `11AAAAMMDD1`. O código da rubrica vem do cadastro da empresa ou do global. [app/folha/export.py:34–45] [app/folha/export.py:146–185] [app/folha/export.py:215–221] [app/folha/export.py:799] [app/folha/export.py:828–855] [app/folha/export.py:1109–1116] |
| Horas normais | **+0 h trabalhadas** nesse exemplo. `horas_trabalhadas` vem das horas apuradas, com os acréscimos previstos pelo fechamento para sobras e folga sem escala certa. O TXT mensal não emite evento de horas normais. [app/ponto/services/fechamento.py:1216–1227] [app/folha/export.py:453–475] |
| HE, folga trabalhada e adicional noturno | **+0 h** em cada campo nesse exemplo. O TXT lê HE50, HE100 comum (`HE100 − HE100 feriado`), HE100 feriado segundo a vigência, folga trabalhada e adicional noturno. As parcelas noturnas das HE ficam discriminadas no gravado e não geram outra linha de HE no TXT. Um trabalho efetivamente apurado no mesmo dia precisa ser conferido pelos campos do dia. [app/ponto/services/fechamento.py:1188–1224] [app/folha/export.py:388–397] [app/folha/export.py:434–461] |
| Falta parcial e intrajornada | **+0 h** nas duas nesse exemplo. A `8069` soma atraso e saída antecipada; não recebe as 11 h de falta integral. A intrajornada indenizada tem evento próprio e recebe o que o motor apurou. [app/ponto/services/fechamento.py:1234–1244] [app/folha/export.py:400–416] [app/folha/export.py:462–466] |
| DSR | **Depende da semana e do motor.** Se o dia for obrigatório e ficar sem trabalho e sem justificativa, ele entra nas faltas do motor. Se for a única falta que derruba aquela semana, a conta muda de **1 semana DSR OK para 1 perdida**, e o reflexo de HE daquela semana passa a **0 h**. Se outra falta já derrubava a semana, o contador não perde uma segunda semana por este dia. O reflexo vai para o ajuste mensal de `DiaPago`; o TXT não emite nem a perda nem o reflexo de DSR. [app/ponto/services/fechamento.py:904–951] [app/ponto/motor_calculo_v2.py:2886–2948] [app/ponto/motor_calculo_v2.py:3751–3798] [app/ponto/services/fechamento.py:1347–1350] [app/ponto/services/dia_pago.py:380–390] [app/folha/export.py:467–475] |
| Banco | **+0 min de trabalho para o banco** nesse exemplo. No motor comercial, o saldo da semana é `trabalho − extras pagos − 2.640 × dias de trabalho no recorte ÷ dias de trabalho na semana`. Numa semana inteira com dias de trabalho, a meta é **2.640 min**. A contribuição marginal do dia à meta numa fatia parcial depende do calendário do vínculo. O saldo fica no mensal e no ajuste de `DiaPago`; não há evento de banco no TXT. [app/ponto/motor_calculo_v2.py:3493] [app/ponto/motor_calculo_v2.py:3619–3625] [app/ponto/motor_calculo_v2.py:3717–3749] [app/ponto/services/fechamento.py:1350] [app/ponto/services/dia_pago.py:380–390] [app/folha/export.py:453–475] |

**Mensalista e horista.** O `minutos_previstos` mensal alimenta a prontidão e o saldo exibido no cartão. Mantidas as horas trabalhadas, retirar 660 min melhora esse **saldo exibido em 11 h**. O emissor não usa o escalar para calcular rubrica em nenhum dos dois casos. Há efeitos internos do **previsto diário do motor**, que é outra entrada: por exemplo, a lista de dias obrigatórios do DSR e as horas de falta calculadas pelo motor. As horas de falta persistidas no mensal vêm do mapa de ausências aprovadas. [app/folha/export.py:1156–1211] [app/relatorios/cartao_pela_celula.py:107–115] [app/folha/export.py:830–855] [app/ponto/services/fechamento.py:935–951] [app/ponto/motor_calculo_v2.py:2886–2915] [app/ponto/services/fechamento.py:1136–1138] [app/ponto/services/fechamento.py:1243]

**Veredito.** Na interface com o Domínio há **uma ocorrência de falta por data** no exemplo, quando emitida. As 11 h gravadas e o dia na `8792` são duas representações da mesma falta. A cópia entrega o PDF de holerite recebido e não contém a conta de salário-base, proventos, descontos ou líquido do Domínio. Para o **mensalista**, o valor descontado pelo dia e eventual DSR no recibo estão [não verificado]. Para o **horista**, estão [não verificado] tanto a base de horas remuneradas quanto se o Domínio aplica um desconto sobre horas já excluídas dessa base. Assim, o teste de dupla cobrança **pelo escalar `minutos_previstos`** fecha no código do emissor. A conclusão sobre os 122 recibos segue aberta. Cabe um aviso na origem para o caso `fora_vinculo`: a folha inclui a data pelo cadastro da ausência enquanto a grade a exclui por vínculo. Se a falta desse dia foi lançada incorretamente, [não verificado]. [app/folha/export.py:125–143] [app/folha/export.py:215–221] [app/folha/export.py:843–855] [app/holerite/models.py:103–110] [app/holerite/views.py:1375–1388] [app/escala/services/leitor_celula.py:515–523] [x_2_saida.txt:4] [nao verificado]

### Sonda O314

O script usa os **122 pares exatos** do anexo. Para cada par, mede a falta pelas funções reais, lê o gravado e verifica a data no TXT que sairia hoje e no vigente, quando houver. O contrafactual repõe **só em memória** o previsto mensal daquele dia e roda o mesmo emissor. A saída traz contagens, IDs, campos diários e totais de DSR e banco. A aplicação em reais no recibo continua [não verificado]. [x_2_saida.txt:4] [app/folha/export.py:802–855] [app/folha/services/vigia_txt.py:78–95] [app/ponto/services/fechamento.py:1113–1118] [app/ponto/services/fechamento.py:1347–1362]

Os dois blocos são independentes e preparados para `python -B -`, a partir de `app`, no ambiente da sombra. Desativei a configuração de logging no bootstrap porque o settings padrão abre arquivos de log. A transação é de leitura. A execução das sondas na sombra está [não verificado]. [app/manage.py:9] [app/config/settings/sombra.py:27–51] [app/config/settings/saas.py:118–139] [app/config/settings/saas.py:160–166]

```python
import json
import os
import sys
from collections import defaultdict
from copy import copy
from datetime import date

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
if not os.path.isdir("/app/logs"):
    raise SystemExit("/app/logs deve existir antes de carregar o settings da sombra.")

import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from escala.utils import minutos_previstos_do_dia
from folha.export import (
    classificar_export, competencia_entregue, datas_falta_janela,
    eventos_do_fechamento_da_competencia, grade_do_fechamento,
    minutos_de_falta_por_dia, montar_linhas_export,
)
from folha.services.vigia_txt import _desmontar
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.dia_pago import CAMPOS_DIA, por_dia_da_grade
from ponto.services.efeito_ausencia import efeitos_da_ausencia
from ponto.services.fechamento import recalcular_fechamento_mes

ANO, MES = 2026, 10
# id | dias de setembro | dias de outubro — x_2_saida.txt:4
AMOSTRA = """
55 - 19
113 - 10
173 - 17
200 - 10
206 - 03
207 28 -
248 - 10
304 - 06,07,08,09
307 - 17
335 25 -
370 - 17
373 - 18
427 - 10,12,14,16,18,20
432 21 -
444 - 16
507 - 01,02
510 - 08
569 - 08
576 29 -
577 23 -
622 - 10
643 21,23 -
655 - 15
666 28,29 03
697 - 08,09,13,14,15,16
699 - 01,02,03,05,06,07,08,09,10,13,14,15,16,17,19,20
718 26 -
736 - 04
752 - 09
769 - 12
833 - 07
857 - 15
885 - 13,14
889 - 13
893 - 03,13
915 - 17,18,19,20
921 - 06,07,08,09,11,12,13,14,15,16,18,19,20
924 - 10,17,18,19
928 - 15
929 22,23,24,25,26,28,29,30 -
944 22 05
950 22 13
951 - 06
954 22,24,25,26 01,02
966 29 01,03,05,07,09,11,13,15,17,19
968 - 20
"""
amostra = {
    int(cid): sorted(
        date(ANO, mes, int(dia))
        for mes, dias in ((9, set_out), (10, out))
        if dias != "-"
        for dia in dias.split(",")
    )
    for cid, set_out, out in (linha.split() for linha in AMOSTRA.strip().splitlines())
}
if len(amostra) != 46 or sum(map(len, amostra.values())) != 122:
    raise ValueError("A amostra precisa ter 46 pessoas e 122 dias.")

TOTAIS = (*CAMPOS_DIA, "dias_previstos", "semanas_dsr_ok",
          "semanas_dsr_perdido", "horas_reflexo_dsr", "saldo_banco_horas")


def campos(objeto, nomes):
    return {nome: getattr(objeto, nome) for nome in nomes} if objeto is not None else None


def medir(agora):
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            mes=MES, ano=ANO, colaborador_id__in=amostra
        ).select_related("colaborador__empresa")
    }
    pagos = {
        (p.colaborador_id, p.data): p
        for p in DiaPago.objects.filter(
            mes=MES, ano=ANO, colaborador_id__in=amostra, versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
    }
    furos = {}
    vivos = recalcular_fechamento_mes(
        MES, ANO, colaborador_ids=sorted(amostra), somente_leitura=True,
        calcular_devido=True, retornar_objeto=True, coletar_furos=furos,
        propagar_falha=True, agora=agora,
    )
    por_empresa, baldes, linhas_saida = {}, defaultdict(list), []
    for cid, dias in sorted(amostra.items()):
        f = mensais.get(cid)
        if f is None:
            baldes["sem_mensal"].extend((cid, d) for d in dias)
            continue

        c = f.colaborador
        ini, fim = janela_fechamento(MES, ANO, c.empresa)
        grade = grade_do_fechamento(f)
        abono, previsto, real = por_dia_da_grade(grade)
        tipos = {linha["data"]: linha["tipo_dia"] for linha in grade["dias"]}
        faltas = minutos_de_falta_por_dia(c, ini, fim)
        datas = datas_falta_janela(c, ini, fim)
        efeitos = efeitos_da_ausencia(c, ini, fim)
        eventos_base = eventos_do_fechamento_da_competencia(f)
        mat = (c.codigo_dominio or "").strip().zfill(10)
        itens, txt_base, txt_datas, vigente, vig_datas = [], None, {}, None, {}
        if c.empresa_id:
            if c.empresa_id not in por_empresa:
                itens_emp = classificar_export(c.empresa, MES, ANO)
                vig = competencia_entregue(c.empresa_id, MES, ANO, registro=True)
                vig_linhas = (vig.conteudo or "").split("\r\n") if vig else []
                _, vig_d, _, _ = _desmontar([linha for linha in vig_linhas if linha])
                por_empresa[c.empresa_id] = (
                    {i["colaborador_id"]: [i] for i in itens_emp}, vig, vig_d,
                )
            itens_por_id, vigente, vig_datas = por_empresa[c.empresa_id]
            itens = itens_por_id.get(cid, [])
            txt_base, _ = montar_linhas_export(
                c.empresa, MES, ANO, itens=itens, fechamentos=[f],
            )
            _, txt_datas, _, _ = _desmontar(txt_base)

        for d in dias:
            chave = (cid, d)
            prev_escala = minutos_previstos_do_dia(c, d) if ini <= d <= fim else None
            prev_grade, falta_min = previsto.get(d, 0), faltas.get(d, 0)
            ocorrencias = datas.count(d)
            repetiu = (
                prev_escala is not None and prev_escala > 0 and prev_grade == 0
                and falta_min > 0 and ocorrencias > 0 and f.horas_falta > 0
            )
            baldes["reproduziu_sonda" if repetiu else "dados_mudaram"].append(chave)
            alterou_txt = alterou_eventos = None
            if repetiu and f.minutos_previstos is not None and f.dias_previstos is not None:
                com_previsto = copy(f)
                com_previsto.minutos_previstos += prev_escala
                if d not in previsto:
                    com_previsto.dias_previstos += 1
                alterou_eventos = (
                    eventos_do_fechamento_da_competencia(com_previsto) != eventos_base
                )
                if txt_base is not None:
                    txt_contrafactual, _ = montar_linhas_export(
                        c.empresa, MES, ANO, itens=itens, fechamentos=[com_previsto],
                    )
                    alterou_txt = txt_contrafactual != txt_base

            dia_txt = d.strftime("%Y%m%d")
            hoje_8792 = txt_datas.get((mat, "8792"), []).count(dia_txt)
            vigente_8792 = (
                vig_datas.get((mat, "8792"), []).count(dia_txt) if vigente else None
            )
            pago = pagos.get(chave)
            furo = d in furos[cid] if cid in furos else None
            for nome, valor in (
                ("txt_muda_ao_repor_previsto", alterou_txt),
                ("eventos_mudam_ao_repor_previsto", alterou_eventos),
                ("8792_no_txt_de_hoje", None if txt_base is None else hoje_8792 > 0),
                ("8792_no_txt_vigente", None if vigente is None else vigente_8792 > 0),
                ("furo_afirmavel_do_motor", furo),
            ):
                baldes[f"{nome}={valor}"].append(chave)
            linhas_saida.append({
                "id": cid, "dia": d, "tipo_grade": tipos.get(d),
                "previsto_escala": prev_escala, "previsto_grade": previsto.get(d),
                "abono_grade": abono.get(d), "realizado_grade": real.get(d),
                "min_falta_rateado": falta_min, "ocorrencias_lista_falta": ocorrencias,
                "supressora": d in efeitos["suprimidas"],
                "justificada": d in efeitos["justificadas"], "furo_motor": furo,
                "dia_pago_gravado": campos(pago, CAMPOS_DIA),
                "hoje_8792": hoje_8792 if txt_base is not None else None,
                "vigente_id": vigente.pk if vigente else None, "vigente_8792": vigente_8792,
                "txt_muda_ao_repor_previsto": alterou_txt,
            })

    return {
        "contagens": {
            nome: {"dias_colab": len(pares), "ids": sorted({cid for cid, _ in pares}),
                   "colabs": len({cid for cid, _ in pares}), "id_dia": pares}
            for nome, pares in sorted(baldes.items())
        },
        "mensais": {
            cid: {"gravado": campos(mensais.get(cid), TOTAIS),
                  "recalculado": campos(vivos.get(cid), TOTAIS)}
            for cid in sorted(amostra)
        },
        "dias": linhas_saida,
        "desconto_no_recibo_dominio": "[nao verificado]",
    }


with schema_context("juliani"), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    resultado = medir(timezone.now())

print(json.dumps(resultado, ensure_ascii=False, default=str))
```

## O179 — corrigir a sonda antes de classificar

A linha 105 executa `d['minutos_realizados'] > 0`. O espelho copia `_real_dia.minutos`, e a autoridade devolve **`None` quando não há turno naquele dia**. `None > 0` levanta `TypeError`. Há outra ocorrência do mesmo problema no `sum` da linha 117, se uma data civil com batida não tiver realizado numérico. O script preserva nulo, zero e positivo como respostas distintas. [x_1_sonda.py:103–119] [x_2_saida.txt:1] [app/ponto/services/espelho.py:811–819] [app/ponto/turnos.py:702–704] [app/ponto/turnos.py:748–754]

**O sistema já calcula certo? Quantas pessoas e dias?** A saída nova falhou antes de responder. O histórico nomeia **3 pessoas** (`30`, `366`, `948`), com **9.900 min previstos, 0,00 h trabalhadas e 3–4 batidas em 1–2 dias**. A quantidade de dias com trabalho apurado e o total da frota estão [não verificado]. O portão `cadastro_zero` exige ausência de previsto vivo na janela, além de zero trabalhadas e pelo menos duas batidas apuráveis nesse ramo. Portanto, previsto gravado positivo por si só não decide retenção nem autoria da discrepância. [app/docs/BACKLOG.md:1627] [x_2_saida.txt:1] [app/folha/export.py:1025–1088]

**Cabe na origem?** Cabe avisar na conciliação quando houver realização no espelho e zero no mensal, mostrando também as horas de folga e os dias de jornada. Se houver trabalho apurado e faltar a parcela correspondente no fechamento, há base para investigar estrutura. Se houver só batida sem jornada apurada, vai para a lista de batida/pareamento. Se o previsto vivo estiver ausente, o portão já tem o caminho de cadastro nas condições acima. Qual desses caminhos atende os três IDs está [não verificado]. [app/docs/BACKLOG.md:1627] [app/ponto/services/espelho.py:794–819] [app/ponto/services/fechamento.py:1216–1224] [app/folha/export.py:1025–1088]

```python
import json
import os
import sys
from datetime import datetime, time, timedelta

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
if not os.path.isdir("/app/logs"):
    raise SystemExit("/app/logs deve existir antes de carregar o settings da sombra.")

import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django_tenants.utils import schema_context
from escala.utils import minutos_previstos_do_dia
from folha.export import classificar_export
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.espelho import espelho_do_colab
from ponto.turnos import batidas_apuraveis

ANO = 2026
ALVOS = {30, 366, 948}


def contar(pares):
    ids = sorted({cid for cid, _ in pares})
    return {"dias_colab": len(pares), "colabs": len(ids),
            "ids": ids, "id_dia": sorted(pares)}


def medir(mes, agora):
    hoje = timezone.localtime(agora).date()
    base = FechamentoMensal.objects.filter(mes=mes, ano=ANO)
    candidatos = list(base.filter(
        Q(minutos_previstos__gt=0, horas_trabalhadas=0)
        | Q(c

[truncado em 20000 de 27697 caracteres]

## 17/12 03:52 · sessao 9e79b9ba5963 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: bloqueia 34 | proximo: corrigir a transação de criar, a anuência e a releitura da tranca, depois medir o SQL dos dois tetos | onde: app/chamados/models.py:1158

As 34 ocorrências são as do anexo, contando os três subcasos da API separadamente. Os dois tracebacks de `criar` acabam truncados no `count()` posterior ao veto. A atribuição de cada SQL da candidata, a ocorrência dos defeitos em produção e o verde após as curas ficam [nao verificado]. [nao verificado]

## Causa por falha

| Causa | Testes | Produção ou teste | Linha do diff | Cura mínima e prova preservada | [nao verificado]
|---|---|---|---|---|
| **1. Veto de `criar` contamina a transação externa.** O veto do motor e a urgência inválida levantam `ValueError` dentro do novo `atomic(savepoint=False)`. O teste captura o veto e tenta consultar na mesma transação. | `test_veto_do_motor_impede_nascimento` e `test_criar_recusa_valor_nao_declarado` **(2)**. `app/chamados/tests/test_motor_emissao.py:28`, `app/chamados/tests/test_porta_chamado_ciclo.py:662` | **Produção.** Um chamador que capture o veto e prossiga dentro de um `atomic` externo fica sujeito ao mesmo problema. A colisão de nota mostrada no anexo tem savepoint e recuperação por chave próprios. O encadeamento exato daquela exceção até o traceback truncado fica [nao verificado]. `app/chamados/services/nota.py:102`, `app/core/observ.py:128` | `app/chamados/models.py:1158`, `:1171`, `:1195` | Usar `atomic` com savepoint em `criar`, preservando trava, releitura e gravação do chamado com seu evento. Manter os dois testes. Eles exigem veto antes do nascimento **e** uma transação ainda consultável, inclusive com zero chamados. A volta de `savepoint=False` morde nos dois. `app/chamados/models.py:1166`, `:1198` |
| **2. Anuência perdeu a captura de exceção.** O push roda após o bloco de escrita, antes do contexto de sucesso e da limpeza da sessão. | `test_anuencia_erro_interno_nao_vaza_excecao` **(1)**. `app/ponto/tests/test_f9a3_excecao_crua.py:60` | **Produção.** `XPTO` vem do mock. O push real avalia consultas sem tratamento nesse nível e a view chama o ramo diretamente. Uma exceção ali pode interromper a resposta depois da escrita. `app/chamados/push_utils.py:98`, `app/ponto/views.py:358` | `app/ponto/services/triagem_batida.py:325`, `:384` | Restaurar a captura externa ao `atomic`, o log e a mensagem neutra, abrangendo o push. Manter o teste de `anuencia_erro` sem texto interno. Retirar a captura volta a morder. `app/ponto/services/triagem_batida.py:328`, `:390`, `app/ponto/tests/test_f9a3_excecao_crua.py:72` |
| **3a. A tranca mudou e a releitura reutilizou o memo.** O primeiro C já está registrado quando a sonda aquece o memo. A trava completa repete C com a mesma estampa. O teste grava `PeriodoFechado` no intervalo, confirma que uma leitura fria dá zero e observa duas ressuscitações. | `test_RED_12_tranca_entre_a_leitura_e_a_trava_nao_e_servida_pelo_memo_de_antes`, nas duas classes **(2)**. `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:282`, `:302`, `:318` | **Produção.** A porta real pode gravar a reabertura compensadora e limpar o carimbo com a decisão velha. `trancar_periodo` grava a competência antes do tratamento da fila, sem esperar pela trava C nessa gravação. `app/chamados/models.py:1788`, `app/ponto/services/fechamento.py:1706` | `app/chamados/models.py:1655`, `:1667`, `:1714`, `:1735` | Levar o veto de desligamento para logo após a trava completa e julgar a releitura em `tranca_da_consulta` fria, inclusive se o chamador já trouxe C. Manter zero retornos e zero atos compensadores. O mutante que restaura o memo quente precisa de um caso com C já adquirido. `app/chamados/services/trava_do_colaborador.py:49`, `:58`, `app/chamados/juizes.py:1307`, `:1346` |
| **3b. O mutante do relógio encontrou duas travas.** A seleção AST exigia uma chamada única e abortou antes de trocar o código. | `test_MORDE_r3_mutante_instante_lido_antes_da_trava` **(1)**. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:75`, `:97`, `:273` | **Teste**, efeito da mesma adição de 3a. `app/chamados/models.py:1667`, `:1714` | `app/chamados/models.py:1667` | Ao tirar a trava inicial, volta a haver a chamada única. Se houver duas chamadas depois da cura, localizar a que recebe `chamados` e `perguntas`. O mutante ainda tem de antecipar o relógio à trava efetiva e falhar pela incoerência do instante. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:172`, `:275` |
| **4a. Custo novo no caminho de escrita da batida.** O agregado passou a percorrer o fecho transitivo e as portas passaram a consultar a situação do mesmo dono repetidamente. | `test_registrar_batida_com_1_furo_vivo_que_fica`, `test_registrar_batida_com_3_furos_vivos_que_ficam` **(2)**. `app/ponto/tests/test_selo_chokepoint_escrita.py:526`, `:531` | **Produção, desempenho.** As duas medições excederam os tetos. A decomposição completa da execução fica [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:343`, `:520` | `app/chamados/services/disputa_emissao.py:543`, `:656`, `app/chamados/models.py:1005`, `:1007`, `:3497` | Enxugar o fecho por ato e compartilhar a releitura sob C. Manter os tetos e a asserção de chamado vivo. O mutante de fecho ou releitura por item deve ser cobrado pelo SQL capturado. `app/ponto/tests/test_selo_chokepoint_escrita.py:524`, `PLANO_PISCADA.md:10` |
| **4b. Os dois mutantes A3 removem a trava certa, mas o agregador toma o mesmo conjunto em seguida.** A âncora funciona. A sequência observada continua ordenada. | Os dois `test_MORDE_sem_a_trava_do_ato`, de `A3DeclararHoraTest` e `A3AplicarDeclaracaoTest` **(2)**. `app/chamados/tests/test_e1_fila.py:209`, `:450` | **Teste com proteção redundante introduzida em produção.** O fecho no núcleo alcança a disputa fechada e os chamados que o mutante deixou de travar. `app/chamados/services/disputa_emissao.py:649`, `:976` | `app/chamados/services/declaracao_texto.py:358`, `:687`, `app/chamados/services/disputa_emissao.py:543` | Restringir o núcleo da agregação ao que ele próprio toca e manter a trava do ato A3. A variante sem essa trava tem de expor a aquisição tardia da D fechada ou do Ch/P alvo. Se houver proteção redundante necessária, o teste deve observar a cobertura **antes da chamada à emissão**. `app/chamados/tests/test_e1_fila.py:182`, `:200`, `:442` |
| **4c. O teste de ordem espera SQL de D num cenário sem D pré-existente.** O fecho passa uma lista vazia e a catraca pula esse `FOR UPDATE`. | `test_RED_porta_da_disputa_trava_o_colaborador_antes_da_disputa` **(1)**. `app/chamados/tests/test_e1_volta2.py:169` | **Teste.** O cenário não prova a ordem da atualização de uma disputa existente. `app/chamados/tests/test_e1_volta2.py:33`, `:156` | `app/chamados/services/disputa_emissao.py:543`, `:1044`, `app/chamados/models.py:3304` | Semear D aberta e exigir seu `FOR UPDATE` depois de C. O mutante que trava D primeiro ainda falha pelo SQL. A volta da chamada com `abertas_do_colaborador=True` pode apagar o vermelho original sem fortalecer essa prova. `app/chamados/tests/test_e1_volta2.py:156`, `:173` |
| **5a. A catraca de identidade pegou uma projeção conjunta usada para dois donos.** O teste equipara essa forma ao fallback `P ou D`, mas a porta trava e avalia os dois sujeitos. | `test_RED_zero_derivador_paralelo_do_colaborador_em_chamados` **(1)**. `app/chamados/tests/test_e1_fila.py:94`, `:119` | **Teste de forma.** O dono da P é seu FK. O dono da D importa porque a relavra pode religar a D. O alcance de legado com FKs divergentes está previsto no código, e sua ocorrência na frota fica [nao verificado]. `app/chamados/models.py:3035`, `:4368`, `app/chamados/services/relavra_via.py:261`, `app/chamados/services/disputa_emissao.py:976` | `app/chamados/services/relavra_via.py:226`, `:232`, `:233` | Fotografar P e D com papéis nomeados, travar a união dos donos e conferir os vínculos no relido. Usar os dois cadastros na leitura já feita sob trava. O selo pode continuar mordendo o fallback e a projeção conjunta usada para ocultá-lo. `app/chamados/services/relavra_via.py:237`, `app/chamados/tests/test_e1_fila.py:130` |
| **5b. O vigia recompôs o predicado de desligamento no JSON.** | `test_MORDE_arvore_e_leitor_cru_plantado` **(1)**. `app/core/tests/test_selo_leitores_de_desligamento.py:183` | **Produção, autoridade de leitura.** O cadastro já passa pelo juiz na consulta anterior. O filtro de auditoria repetiu o literal. Uma classificação concreta errada por esse filtro fica [nao verificado]. `app/chamados/services/trilha_reabertura.py:53`, `:57` | `app/chamados/services/trilha_reabertura.py:57`, literal em `:59` | Compor o predicado pelo juiz com o caminho `valor_depois`, preservando ordenação, efetivação sem instante e os três grupos. Conferir a expressão no JSON pelo teste do vigia. O leitor cru plantado continua sendo detectado. `app/colaboradores/services/desligamento.py:27`, `:45`, `app/chamados/tests/test_desligado_porta_do_chamado.py:165`, `app/core/tests/test_selo_leitores_de_desligamento.py:188` |
| **6a. O mutante sem C atinge a montagem da pergunta.** A nova guarda recusa em `abrir_pergunta`, antes de validar ou desfazer. | `test_MORDE_validar_sem_a_trava_do_colaborador`, `test_MORDE_desfazer_sem_a_trava_do_colaborador` **(2)**. `app/chamados/tests/test_e1_v5_ordem_trava.py:264`, `:280` | **Teste.** O patch remove C também da fixture. `app/chamados/tests/test_e1_v5_ordem_trava.py:54`, `:228` | `app/chamados/models.py:3495`, `:3497` | Montar a pergunta e o carimbo antes do mutante, limpar o registro do ato de fixture e aplicar a ablação só à porta alvo. Exigir a recusa `ColaboradorNaoTravado` e a evidência SQL de P sem C. O positivo continua provando C antes de P. `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28`, `app/chamados/models.py:5314`, `app/chamados/services/relavra_via.py:232` |
| **6b. A emissão recusada deixou de gerar pergunta órfã para o desligado.** O `.get()` do teste pressupõe a pergunta que a porta agora recusa. | `test_MORDE_desligado_segue_o_gate_do_c2` **(1)**. `app/chamados/tests/test_emissao_reata_orfa.py:41`, `:67` | **Teste e contrato alterado pela obra.** O teste cria a D diretamente e chama a geração. `_nascer` devolve recusa, e a geração termina sem acrescentar P. `app/chamados/services/disputa_emissao.py:448`, `:470`, `:482` | `app/chamados/models.py:3463`, `:3497`, `app/chamados/services/disputa_emissao.py:482` | Na emissão, exigir zero P e zero chamado do dia. Se o selo de C2 precisar cobrir estoque, preparar uma órfã quando ativa, desligar no cadastro e chamar o reatamento separadamente. Retirar o veto de nascimento da P ainda morde no primeiro caso. `app/chamados/reconciliador.py:1100`, `:1890` |
| **6c. `_gravar_estado` recebeu `None` na fixture.** O estoque encerrado era montado pela porta `abrir` com o dono já desligado. | `test_DESLIGADO_nao_reabre` **(1)**. `app/chamados/tests/test_selo_dedup_premissa_viva.py:64`, `:128` | **Teste.** O `None` é a recusa da porta, e a chamada a `_gravar_estado` nesse traceback é da fixture. `app/chamados/models.py:1007`, `app/chamados/tests/test_selo_dedup_premissa_viva.py:71` | `app/chamados/models.py:1007` | Montar o encerrado com o dono ativo, gravar o desligamento sem modificar a via da fixture e invocar o emissor com a instância anterior. Exigir `(None, False)` e o encerramento preservado. Um mutante que aceite a foto antiga ou devolva um encerrado pelo dedup fica exposto. `app/chamados/tests/test_selo_dedup_premissa_viva.py:75`, `app/chamados/models.py:1009` |
| **7a. CEF C3 compilou o corpo sem os novos globais.** O `NameError` acontece antes do merge. Nos dois subtestes, o erro ao serializar vem durante o registro dessa falha. | Os seis `test_A1_*` de `RecepcaoTest` **(6)**. `app/chamados/tests/test_cef_c3_sem_banco.py:94`, `:103`, `:110`, `:117`, `:123`, `:132` | **Teste em memória.** A função é extraída com namespace explícito. `app/chamados/tests/test_cef_c1_sem_banco.py:30`, `app/chamados/tests/test_cef_c3_sem_banco.py:51` | `app/chamados/services/disputa_emissao.py:543`, `:544` | Se o núcleo voltar à trava estreita, o dublê de `trava_na_ordem` já existe. Fornecer o veredito ativo e usar rótulos serializáveis nos subtestes. O merge real segue cobrindo omissões, sobrescrita e contador. `sempre_preserva` e `sempre_substitui` continuam com contraprovas. `app/chamados/tests/test_cef_c3_sem_banco.py:24`, `:51`, `:123` |
| **7b. O módulo falso de fio não exporta a exceção da ação.** | `test_RED_detalhe_entra_no_runtime_pela_acao_real` **(1)**. `app/chamados/tests/test_e4b_c6_memoria.py:148` | **Teste em memória.** O namespace exporta `chamado_que_lista`. A classe existe no fio real. `app/chamados/tests/test_e4b_classe_e_memoria.py:339`, `app/chamados/services/fio.py:2563` | `app/chamados/services/acoes_chamado.py:299` | Exportar a classe no dublê. Manter a ação e o runtime reais na prova de uma pauta. Contornar `transicionar_com_pauta` ainda morde. `app/chamados/tests/test_e4b_c6_memoria.py:156`, `app/chamados/services/fecho_runtime.py:181` |
| **7c. A costura em memória não tem registro real de C.** `_nascer` agora chega à releitura de dono sob trava. | `test_RED_reuso_recusado_conserva_FK_nula` **(1)**. `app/chamados/tests/test_raiz_disputa_costura.py:129`, `:143` | **Teste em memória.** O modelo e o `atomic` do cenário são dublês. `app/chamados/tests/test_raiz_disputa_costura.py:129`, `app/chamados/services/trava_do_colaborador.py:87` | `app/chamados/models.py:3497` | Dublar o veredito ativo na fronteira. Preservar o mesmo PK, `criada=False`, FKs nulas e a única trilha de recusa. O save prematuro das FKs ainda morde. `app/chamados/tests/test_raiz_disputa_costura.py:143`, `:150` |
| **7d. O POST isolado só tem `ChamadoColaborador` no módulo falso.** Os três casos quebram antes de eleger a cobrança. | `test_RED_post_le_o_dia_da_cobranca_e_recusa_ambiguidade`, dia da célula, ambígua e dia declarado sem célula **(3)**. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:107`, `:153` | **Teste em memória.** O colaborador já tem `pk`. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:110`, `:128` | `app/api/views.py:1925`, `:1929`, `:1930` | Dublar a trava e a recusa negativa. Segue provando dia da célula, fallback de contexto, 400 na ambiguidade e ausência de abertura. A busca legada já tem contraprova no dublê. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:135`, `:150`, `:154` |
| **7e. O ambiente AST do repasse omite o leitor e a classe nova.** O `NameError` da classe no `except` mascara o primeiro. O `Mock` de `abrir` também precisa devolver a tupla que o código agora desempacota. | `test_RED_c11_B2_o_repasse_leva_a_origem_da_lavra_ao_nascimento` **(1)**. `app/ponto/tests/test_atela_pergunta_sem_par.py:623`, `:635`, `:662` | **Teste em memória.** O carregador coleta funções e constantes. `app/chamados/tests/e4_apoio.py:52` | `app/chamados/services/disputa_emissao.py:865`, `:1059`, `:1098`, `:1362` | Injetar veredito ativo, `RepasseDeDesligado` e retorno `(pergunta, True)`. Preservar as duas tuplas de destino, motivo, dia e origem. Fixar origem `nominal` ou omiti-la ainda morde. `app/ponto/tests/test_atela_pergunta_sem_par.py:663` |
| **7f. O dublê do aviso de horário não exporta `PerguntaDisputa`.** | `test_aviso_usa_a_regua_do_turno_da_tentativa` **(1)**. `app/ponto/tests/test_dia_batida_c1.py:55`, `:68` | **Teste em memória.** A falha ocorre no import, antes da asserção da régua. `app/ponto/tests/test_dia_batida_c1.py:66` | `app/ponto/services/triagem_batida.py:442`, `:445` | Dublar trava e recusa negativa. A saída às 07h30 ainda tem de usar a régua do turno anterior e medir 30 minutos. O mutante do dia civil continua exposto. `app/ponto/tests/test_dia_batida_c1.py:68` |
| **8a. Âncora literal do `except` envelheceu.** O mutante encontra zero ocorrências. | `test_MORDE_sem_catch_recusa_crua_nas_tres_portas` **(1)**. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:298` | **Teste.** A exceção de crescimento continua coberta pela tupla nova. `app/chamados/services/disputa_emissao.py:1362` | `app/chamados/services/disputa_emissao.py:1362` | Mutar a tupla para capturar só `RepasseDeDesligado`. O teste continua exigindo `UniversoMudouSobATrava` cru nas três entradas sob o mutante. Os REDs de produção continuam cobrando sentinela, trilha e ausência de D/P novas. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:238`, `:289`, `:307` |
| **8b. `[[526]]` é a lista de chamadas contendo um argumento em lote.** O gancho guardava o argumento bruto e comparava com um escalar. | `test_RED_aplicar_declaracao_recusa_com_pk_e_sem_validar`, `test_RED_declaracao_colab_recusa_pelo_json_400` **(2)**. `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:524`, `:534` | **Teste.** A API de trava aceita o lote. A asserção do gancho falha na saída do contexto. `app/chamados/models.py:3268`, `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:143`, `:156` | `app/chamados/services/declaracao_texto.py:296`, `app/chamados/services/disputa_emissao.py:1035` | Normalizar o primeiro argumento para sequência de donos e exigir o dono esperado na primeira aquisição, mantendo a absorção antes dela. Seguem as provas de 400, PK e ausência de efeitos de resposta/validação. Antecipar H4 ou retirar sua guarda ainda morde. `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:143`, `:524`, `:534` |
| **8c. `forca_desligado` virou mutante equivalente nesse cenário.** Trocar renascer por `reabrir(humano=True)` agora também recusa o desligado sem assinatura. | `test_mutante_forca_desligado` **(1)**. `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:250`, `:301` | **Teste.** As duas portas recusam a fixture. `app/chamados/models.py:1108`, `:1440`, `:1493` | `app/chamados/models.py:1440`, `:1479`, `:1495` | Apontar para o bypass de escrita já usado pelo mutante irmão, com o caso desligado como contraprova. O serviço contabiliza a reabertura se o bypass avançar e a trilha gravar. O RED exige zero aplicações, estado íntegro e motivo da recusa. `app/ponto/services/cluster_espurio.py:289`, `:306`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:168`, `:232` |

## Tetos de `registrar_batida`

A captura inclui a entrada das 07h e seus efeitos. Os 1 ou 3 chamados já existem antes da captura e cobram a saída das 19h. Os excessos são **19** e **32 consultas sobre os tetos**. O próprio selo registra, em medições anteriores, a emissão e `_nascer` nos dois cenários, e uma costura C20 no de três furos. O anexo da candidata traz apenas os totais. `app/ponto/tests/test_selo_chokepoint_escrita.py:267`, `:275`, `:277`, `:287`, `:291`, `:501`, `:520`

| Origem | Custo demonstrável pelo código |
|---|---|
| **Agregação de disputa**, chamada pela fábrica por motivo | O fecho lê Ch, P e D, **3 SELECTs por rodada**. A variante completa roda o fecho antes de C, sob C e após D/Ch/P. Com duas rodadas em cada fase, são **18 SELECTs simples por chamada**, mais **1** de dono e a diferença das consultas de trava em relação à base. A segunda aquisição também pede C. `app/chamados/services/fabrica_da_celula.py:167`, `app/chamados/services/disputa_emissao.py:543`, `:991`, `:1034`, `:1036`, `:1045`, `app/chamados/models.py:3298` |
| **Abertura do chamado pelo C2**, sem filtro de estado, e abertura do pai | O C2 passa pelo `somente_donos` de `abrir`: **2 fechos**, portanto **12 SELECTs** com duas rodadas em cada fase, mais **1 SELECT** do dono. O pai com filtro de vivos dispensa esse fecho, mas acrescenta **1 SELECT** de dono se o ramo for atingido. Uma execução a mais do C2 nessas condições custaria **13**, compatível com a diferença entre os excessos. A execução e o número de rodadas desta candidata ficam [nao verificado]. `app/chamados/reconciliador.py:1100`, `app/chamados/models.py:1002`, `:1005`, `:1007`, `app/chamados/services/disputa_emissao.py:587`, `:1041` |
| **Geração e recusa** | A borda nova de `criar_ou_atualizar_disputa`, quando aninhada, acrescenta **2 com

[truncado em 20000 de 30570 caracteres]

## 17/12 03:52 · sessao 76d798bbd1cd · - · - · origem=Ronald (tmux)

A origem pode deixar célula futura com geradora vencida. Ao encerrar, o suplemento examina as futuras geradas existentes, mas a regeneração preserva a FK quando outro vínculo cobre o dia. O desligamento e a desvinculação chamam apenas o vínculo encerrado. Edições humanas e dias protegidos pela lavra também podem preservar a FK. [app/colaboradores/services/desligamento.py:185](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/services/desligamento.py:185) [app/escala/signals.py:80](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/escala/signals.py:80) [app/ponto/services/cadastro_futuro.py:23](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/services/cadastro_futuro.py:23) [app/ponto/portas/celula.py:303](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/portas/celula.py:303)

Dois caminhos adicionais permitem FK vencida. O desfazer da regeneração restaura a FK do DNA anterior sem consultar a cobertura. O gerador usa a vigência carregada antes do `create`, de modo que um fechamento concorrente pode ocorrer depois da leitura do vínculo e antes da criação de uma célula ainda ausente do suplemento. Ocorrência ou reprodução em produção [nao verificado]. [app/ponto/portas/celula.py:923](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/portas/celula.py:923) [app/ponto/portas/celula.py:1008](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/portas/celula.py:1008) [app/ponto/portas/celula.py:1033](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/portas/celula.py:1033)

Separe `gerada_em`, a criação da linha, do instante em que passou a apontar para a geradora atual. Para provar um recuo auditado, use data anterior e posterior estruturadas no `LogAuditoria` do vínculo, com `criado_em`. Ausência de trilha conclusiva fica indeterminada. A restauração de snapshot grava `data_fim` sem auditoria estruturada do vínculo. [app/escala/models.py:1841](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/escala/models.py:1841) [app/core/models.py:295](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/core/models.py:295) [app/colaboradores/services/vinculo.py:644](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/services/vinculo.py:644) [app/colaboradores/services/vinculo.py:1035](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/services/vinculo.py:1035)

## 17/12 03:52 · sessao 01e4074820f6 · - · - · origem=Ronald (tmux)

A geradora vencida muda o veredito de vínculo. A juíza devolve `None` mesmo quando existe uma sucessora válida com o mesmo desenho. O teste cobre explicitamente a coexistência da geradora vencida com outra escala válida. `app/escala/alimentacao.py:281`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:320`

- O previsto diário devolve zero. O portão do TXT usa esse previsto e pode reter o colaborador como `cadastro_zero` se o fechamento e os demais critérios se enquadram. O código documenta col882 como testemunha histórica. `app/escala/utils.py:2417`, `app/folha/export.py:1049`
- O juiz da ata devolve `desalinhado` antes de comparar as lâmpadas com os marcos. O pareamento de turnos consome essa decisão. `app/ponto/juiz_batida.py:249`, `app/ponto/turnos.py:1645`
- O realizado no espelho e cartão usa a configuração sem vínculo, com `livre=False` e pausa `(None, None)`. O calculador deixa a jornada sem marcos para pontualidade. O fechamento ainda tem um ramo que soma horas órfãs, logo um vínculo recusado pode ter horas realizadas. `app/ponto/services/espelho.py:262`, `app/ponto/calculador/alimentacao.py:205`, `app/ponto/services/fechamento.py:1029`
- A frota perde a classificação por ciclo e pode sair do filtro, ao mesmo tempo que continua lendo o `trabalha` congelado para os totais. A precedência também lê `trabalha` da célula e consulta o vínculo para a folga do calendário. `app/relatorios/dia_da_frota.py:37`, `app/ponto/precedencia.py:347`
- O suprajuiz pode classificar como cadastro em vez de furo. Feriados locais perdem o lugar do vínculo quando a juíza devolve `None`. O calendário usa zero de extra declarada nesse caso. `app/ponto/supra_juiz.py:162`, `app/ponto/tests/test_fnd_pergunta_a_juiza.py:66`, `app/core/feriados.py:135`, `app/colaboradores/services/calendario.py:502`
- O Dia do Colaborador preserva os marcos expostos pela ata/DNA. O serviço de diagnóstico carrega a geradora como candidata, usa o primeiro vínculo que cobre a data para o rótulo de vigência e usa o DNA para os marcos. `app/ponto/services/dia_do_colab.py:26`, `app/ponto/services/dia_do_colab.py:84`, `app/ponto/services/diagnostico_escala.py:49`, `app/ponto/services/diagnostico_escala.py:137`

Para medir o desenho do cadastro válido, usar `vinculo_do_dia(cid, d, escalas, celulas={})`, `eh_dia_trabalho_calculado(d)`, `montar_dna` e `CelulaDia.marcos_presentes`. O último inclui a segunda pausa e elimina diferença meramente representacional entre chave ausente e valor nulo. A igualdade descritiva ainda deixa em aberto o efeito no previsto, realizado, cobrança, feriado e TXT. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:297`, `app/escala/models.py:1391`, `app/escala/models.py:1791`, `app/ponto/management/commands/gerar_celulas.py:73`

O carimbo de plantio é `gerada_em`, imutável na reescrita. O recuo exige `LogAuditoria.criado_em` com antes/depois comprovando que o fim atravessou aquele dia. Há trilhas com `str(None)`, reabertura com log em prosa ou ausente nas condições da função e rollback do ajuste automático que reabre sem mesma trilha estruturada. Casos sem evidência estruturada suficiente ficam indeterminados. `app/escala/models.py:1841`, `app/core/models.py:295`, `app/colaboradores/services/vinculo.py:637`, `app/colaboradores/services/vinculo.py:727`, `app/colaboradores/services/vinculo.py:839`, `app/colaboradores/services/vinculo.py:1138`

O vigia de cadastro futuro lê as células existentes antes do cron e mede geradas cuja geradora foi recusada. Os testes documentam que o encerramento limpa futura gerada alcançável e preserva editada e exportada, além de reter o carimbo no ramo passado. É um denominador diferente do O180 e a execução dele na sombra atual permanece [nao verificado]. `app/ponto/services/vigia_cadastro_futuro.py:24`, `app/ponto/services/vigia_cadastro_futuro.py:61`, `app/ponto/tests/test_cadastro_futuro_c4.py:60`

A regra de decisão está em `CLAUDE.md:233`, a separação de cadastro e estrutura em `app/docs/LEIS.md:124` e a lista ao admin com autorização para regenerar passado em `app/docs/GRADE-MESTRA.md:83`.

## 17/12 03:52 · sessao db4ea6a71919 · - · - · origem=Ronald (tmux)

O escritor que pode **recolocar** uma geradora vencida é `reverter_regeneracao_dia`. Ele restaura `vinculo_id` do DNA anterior sem revalidar a vigência, inclusive para dia futuro. O teste da cópia exige que, após fechar sem sucessor, o desfazer recoloque a geradora encerrada. O comando `aplicar_col900 --reverter --aplicar` exige vínculo atual válido, mas pode restaurar o anterior vencido se houver um sucessor válido no momento do ato. Uso em produção [nao verificado]. `app/ponto/portas/celula.py:916-952`, `app/ponto/tests/test_cadastro_futuro_c5.py:244-252`, `app/ponto/management/commands/aplicar_col900.py:173-188`.

| Escritor | Resultado para FK vencida futura |
|---|---|
| `gerar_celulas_periodo` | Planta com cobertura pelo vínculo carregado. Conserva célula futura existente. No passado, pode só preencher DNA nulo, mantendo a FK. Lê ECs em lote sem revalidar antes da inserção, portanto recuo simultâneo pode escapar à limpeza de células já existentes. Ocorrência [nao verificado]. `app/ponto/portas/celula.py:1008-1064`, `app/ponto/services/cadastro_futuro.py:23-33` |
| `regenerar_celulas_vinculo` e porta pontual `regenerar_celulas_dia` | Plantam ou mudam FK com cobertura. Sem sucessor, a futura gerada dentro do alcance e sem guarda perde o carimbo. Até hoje, conserva a FK histórica no ramo fora de vínculo. Editadas, lavradas protegidas, dias fora de alcance e dias de outro vínculo sem a passada do sucessor podem sobrar. `app/ponto/portas/celula.py:279-353`, `app/ponto/portas/celula.py:872` |
| `editar_dia`, inclusive `trocar_plantao` | Sem vínculo explícito, a juíza cala diante da FK vencida, a edição recusa e a célula sobra. Com vínculo explícito que cobre a data, como no Plano de Folgas, grava a FK válida. Lavra protegida pode barrar antes. `app/ponto/portas/celula.py:685-734`, `app/ponto/portas/celula.py:812`, `app/escala/alimentacao.py:281-298`, `app/escala/folgas.py:399` |
| `lavrar_veredito`, `desfazer_julgamento_da_futura`, carimbos (cartório, precedência, backfill B5) | Mudam julgamento, ata, status e insumos. Preservam uma eventual FK vencida. `app/ponto/portas/celula.py:1282-1289`, `app/ponto/portas/celula.py:1300-1303`, `app/ponto/portas/celula.py:1358-1360`, `app/ponto/portas/celula.py:1374-1430` |
| Remoção indireta da EC | FK usa `SET_NULL`. Snapshot e reversão do ESCALA-AUTO recusam remover vínculo referenciado por uma célula editada. `app/escala/models.py:1831-1835`, `app/colaboradores/services/vinculo.py:1028-1043`, `app/colaboradores/services/vinculo.py:1140-1147` |

Entradas de geração/manutenção incluem cron (`app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:303-353`), materialização pelo veredito (`app/ponto/services/veredito_celula.py:517`) e reparo específico (`app/ponto/management/commands/curar_residuo_bug115.py:138`). Entradas de regeneração incluem sinais do vínculo (`app/escala/signals.py:73`, `:81`, `:125`, `:132`), cadastro de tipo (`app/escala/services/cadastro_tipo.py:354`, `:372`), folgas (`app/escala/folgas.py:308`, `:313`, `:408`, `:418`, `:688`), feriado (`app/core/signals.py:35`, `:43`, `app/ponto/services/cadastro_futuro.py:87-96`), ESCALA-AUTO (`app/escala/services/escala_auto_executor.py:107`, `:147`), correção retroativa (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:231`, `:243`), abertura por ato da competência exportada (`app/ponto/portas/regen_exportada.py:269`) e correção COL900 (`app/ponto/management/commands/aplicar_col900.py:236`). O contrato AST da cópia declara a porta única com lista vazia de exceções, sem execução nesta leitura. `app/ponto/tests/test_chokepoint_celula_gate.py:19-23`, `app/ponto/tests/test_chokepoint_celula_gate.py:48-85`.

A perícia temporal usa `LogAuditoria.criado_em` e antes/depois do `data_fim`, quando o registro comprova EC e transição. A data de fim é da vigência. `gerada_em` marca a criação, `regenerada_em` só a última regeneração e `dna_anterior` só a versão imediatamente anterior, portanto a FK atual pode divergir da FK no plantio. Há trilhas ambíguas por ID legado e atos que não têm antes/depois estruturado. `app/core/models.py:295-307`, `app/escala/models.py:1841-1868`, `app/escala/services/vigencia_sem_trilha.py:9-24`, `app/colaboradores/services/vinculo.py:639-649`, `app/colaboradores/services/vinculo.py:1037-1043`.

A soma em memória do anexo confirmou 213 chaves em `por_id` e 5.531 células. As competências 10, 11 e 12 totalizam 1.596, 1.685 e 389 respectivamente, 3.670 juntas. O ID 882 aparece com 14 na sonda, enquanto o backlog relata 44 da EC1059 no recorte histórico. O anexo não cruza ID de EC pelo ID de colaborador. `x_2_saida.txt:1`, `x_3_linha.txt:1`, `app/docs/BACKLOG.md:1628`.

## 17/12 03:49 · sessao b6dbdf9786ef · - · - · origem=Ronald (tmux)

- **Tranca RED12, duas ocorrências, regressão de produção.** A nova aquisição de C antecede a sonda, que aquece o memo do request. A aquisição posterior de D/Ch/P deixa a estampa de C intacta. A releitura usa o mesmo memo e grava REABERTURA mais descarimbe para perguntas que o C6 frio já dá como caladas. A escrita concorrente de `PeriodoFechado` existe em produção e antecede os efeitos de chamados. Abra uma `tranca_da_consulta([])` fria para a releitura e mova o veto de desligamento para a trava completa original. O escopo frio também cobre quem chama com C já travado. O mutante que o remove deve produzir novamente `n=2` e atos compensadores. Incidência em produção [nao verificado]. `app/chamados/models.py:1667,1695,1714,1735,1788,1790`; `app/chamados/services/trava_do_colaborador.py:49,58`; `app/chamados/juizes.py:1307,1346,1643`; `app/ponto/services/fechamento.py:1706`; `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:282,302,318,375`.

- **M3 do instante, mutante em texto/AST.** A busca por uma única `trava_na_ordem` agora acha duas. Se sair a primeira chamada, cai a falha de montagem. Se ela ficar, ancore na trava que leva `chamados` e `perguntas`, a mesma que o cenário espiona. M3 continua antecipando `_agora_r` e exigindo que a REABERTURA fique aquém do relógio da trava e seja rejeitada por `_coerente`. `app/chamados/models.py:1667,1714,1779`; `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:84,97,172,197,272`.

- **E1 v5, duas fixtures sob mutação.** A guarda nova do nascimento exige C e o teste já o remove durante `_respondida`/`_carimbada`, antes de validar ou desfazer. Prepare as linhas com portas reais, use `fim_do_ato_anterior` para retirar do registro de travas o vestígio da preparação no `TestCase` e só então instale o mutante. Ambos devem observar P travada sem C e `ColaboradorNaoTravado` na porta alvo, em validação pelo registrador e no desfazer pela leitura de dono. `app/chamados/models.py:3495,5319`; `app/chamados/services/relavra_via.py:233`; `app/chamados/tests/test_e1_v5_ordem_trava.py:55,228,236,259,264,275,280`; `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28`.

- **A3, duas mordidas mascaradas pela ampliação do núcleo.** Os mutantes ainda removem a chamada certa, mas o próximo emissor agora trava o fecho transitivo, inclusive a D fechada e o Ch terminal da fixture. A sonda registra só a primeira trava por PK. Restaure escopo estreito no núcleo de emissão e mantenha sob C o veto. A borda geral que agora mantém a transação durante a geração de perguntas precisa cobrir a D fechada e o Ch que seu reuso de fato tocar, ou recuperar as fronteiras da base e tratar a recusa após a corrida. A declaração já trava seu conjunto no topo. Se mantida proteção redundante, cobre no mutante que esse conjunto esteja adquirido antes da primeira chamada de emissão. `app/chamados/services/declaracao_texto.py:296,358,687`; `app/chamados/services/disputa_emissao.py:543,649,656,694,707,976,1024`; `app/chamados/models.py:3586`; `app/chamados/tests/test_e1_fila.py:182,209,450`; `app/chamados/tests/test_e1_v9.py:46`.

- **E1 volta 2, fixture sem D anterior.** A nova função entrega IDs explícitos, e `trava_na_ordem` pula D quando o conjunto vem vazio. Prepare uma D aberta para provar C antes de travar e atualizar uma linha real. A restauração da consulta original com `abertas_do_colaborador=True` também restaura a presença de SQL sobre D nessa fixture, que sozinha mede aquisição da consulta sem garantir linha encontrada. `app/chamados/services/disputa_emissao.py:543,1043`; `app/chamados/models.py:3302`; `app/chamados/tests/test_e1_volta2.py:33,156,169`.

- **Recusa de repasse, âncora antiga.** Troque a âncora para a tupla nova e remova do mutante apenas `UniversoMudouSobATrava`, preservando o catch de `RepasseDeDesligado`. Continue exigindo exceção crua nas três portas no mutante. Os REDs do fonte real preservam escrita externa ao savepoint, trilha e ausência de D/P novas. `app/chamados/services/disputa_emissao.py:1362`; `app/chamados/services/fio.py:2563`; `app/chamados/tests/test_e1_fila_v2_2_integracao.py:238,289,298`.

- **Catraca da relavra.** `PerguntaDisputa.colaborador_id` é a autoridade para o dono da P. `DisputaSupervisao.colaborador_id` rege o dono da D, necessário para o app/C6 e para a reabertura da D eventualmente causada por relavra. A linha atual usa dois donos independentes, e o AST interpreta a dupla projeção como fallback. Preserve ambos em papéis nomeados, com `select_related('disputa')` ou projeções de cada entidade, e mantenha o selo contra `p.colaborador_id or p.disputa.colaborador_id`. Pode aproveitar o SELECT existente de releitura para carregar `colaborador` e `disputa__colaborador`, verificar a cobertura das travas com `exigir_colaboradores_travados` e julgar com `esta_desligado` sobre objetos relidos, poupando as consultas avulsas de situação. Vínculos divergentes na frota [nao verificado]. O fecho documenta o suporte a ambos no legado. `app/chamados/models.py:1969,2692,3035,4373`; `app/chamados/juizes.py:1149,2603`; `app/chamados/services/disputa_emissao.py:976`; `app/chamados/services/pergunta_no_app.py:45`; `app/chamados/services/relavra_via.py:226,233,239,248,263`; `app/chamados/tests/test_e1_fila.py:84,119,130`.

- **Cortes extras.** Dois decoradores `atomic` consecutivos em `executar_vinculo` são redundantes, mantendo-se a releitura sob C. O fecho de repasse aplicado indiscriminadamente no núcleo de emissão amplia o universo e introduz uma recusa por crescimento sem catch na emissão comum. Retirar o helper do núcleo faz desaparecer o `NameError` do CEF nesse sítio, com o dublê de `dono_desligado_sob_trava` ainda necessário. `app/colaboradores/services/vinculo.py:178,179,190`; `app/chamados/services/disputa_emissao.py:543,544,685,1049,1362`; `app/chamados/tests/test_cef_c3_sem_banco.py:57`.

## 17/12 03:49 · sessao 7499c921bb8a · - · - · origem=Ronald (tmux)

- Os números 167 e 256 excedem os tetos em 19 e 32. O anexo só traz os totais. A fixture cria os chamados antes da captura e grava uma entrada às 07h para um furo que cobra a saída às 19h. O histórico do selo registra emissão de disputa nos dois cenários, `_nascer` nos dois e costura C20 apenas no de três furos. A decomposição da execução desta candidata é [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:267`, `:275`, `:277`, `:287`, `:291`, `:501`, `:520`.
- A batida dispara o cartório, que já adquire a trava do colaborador e relê a célula antes da fábrica. A fábrica chama a emissão por motivo, podendo reatar órfã. O diff põe o fecho transitivo em toda agregação e faz uma releitura C+Empresa por checagem de desligamento. Cada ronda do fecho faz três SELECTs, um em Ch, P e D. O fecho completo repete a coleta três vezes. O modo `somente_donos` repete duas. Num grafo que estabiliza em duas rondas, são 18 e 12 SELECTs respectivamente, antes das travas e leituras de condição. `app/ponto/registro_batida.py:221`, `app/ponto/signals.py:114`, `:168`, `app/ponto/services/cartorio.py:1090`, `:1171`, `app/chamados/services/fabrica_da_celula.py:167`, `app/chamados/services/disputa_emissao.py:543`, `:991`, `:1034`, `:1036`, `:1045`, `app/chamados/services/trava_do_colaborador.py:100`.
- O `abrir` do C2 passa sem filtro de estado e por isso alcança os dois fechos mais uma releitura do dono. O custo condicional de 13 explica uma origem para a diferença de 13 entre os excedentes, com duas rondas por fase e uma chamada adicional. O número de rondas, a atribuição completa e o retorno aos tetos são [nao verificado]. Somam ainda, quando alcançados, +2 comandos de savepoint da nova borda da emissão, +1 SELECT do dono por `abrir` do pai e +1 por `_nascer`. O repasse ordinário já fazia o fecho, e o diff acrescenta +1 por ato, +1 por complemento efetivamente alcançado e as verificações do pai e da pergunta. `app/chamados/reconciliador.py:1100`, `app/chamados/models.py:1005`, `:1007`, `:3497`, `app/chamados/services/disputa_emissao.py:587`, `:656`, `:1098`, `:1114`.
- A relavra tem uma foto simples por pergunta, contra uma leitura anterior com instância ou duas com PK, e consulta o dono uma vez por identidade distinta que chegar à checagem, 1 normalmente e até 2 se cruzadas. A ressuscitação tem +2 comandos de savepoint se aninhada, +1 SELECT de trava C e +1 releitura C+Empresa por entrada. Seu filtro por desligamento compõe o SELECT existente. O cartório só entra nela com pergunta anterior e fio morto. `app/chamados/services/relavra_via.py:226`, `:233`, `:237`, `app/chamados/models.py:1607`, `:1655`, `:1667`, `:1668`, `app/ponto/services/cartorio.py:1960`, `:1991`.
- Cura para o construtor. Limitar a coleta transitiva aos atos que alcançam outras linhas, preparar o conjunto uma vez no topo desse ato e conservar a conferência de crescimento sob trava. Entregar uma releitura em lote dos donos depois de C aos gates do mesmo ato, inclusive o leitor C20 da costura, com vida limitada ao ato e às travas efetivamente adquiridas. `entregar_dono_relido` hoje só troca Empresa na FK já carregada. A releitura integral de `situacao` continua necessária. Uma reabertura chamada por `_renascer_por_premissa_viva` repete fecho, refresh e releitura já feitos na porta anterior, tal como a de `desarquivar`. `app/chamados/models.py:1108`, `:1123`, `:1477`, `:1566`, `app/chamados/views_arquivar.py:71`, `:81`, `app/chamados/services/fio.py:1047`, `app/chamados/services/trava_do_colaborador.py:112`.
- A race da tranca vem da aquisição antecipada de C. As duas seleções passam a usar a mesma estampa, pois a trava reentrante não registra aquisição nova. A tranca de competência escreve `PeriodoFechado` antes do tratamento da fila, então uma releitura com a mesma estampa pode enxergar memo envelhecido mesmo com C adquirido. Abrir `tranca_da_consulta` fria na releitura decisiva sob as travas. Ocorrência em produção [nao verificado]. `app/chamados/models.py:1667`, `:1695`, `:1714`, `:1735`, `app/chamados/services/trava_do_colaborador.py:58`, `app/chamados/juizes.py:1322`, `:1346`, `app/ponto/services/fechamento.py:1706`, `:1714`, `:1732`.
- O `@atomic` duplicado de `executar_vinculo` pode sair, mantendo a trava e releitura novas dentro do `atomic` original. `app/colaboradores/services/vinculo.py:178`, `:179`, `:190`.

## 17/12 03:48 · sessao 70b2a77f2c9e · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: corrigir o escritor do previsto na obra existente e rodar as sondas na sombra | onde: app/ponto/services/fechamento.py:1954

O bloqueio é a escrita sem guarda em `FechamentoMensal`. A REGEN nominal restaurou os dois carimbos da 09, e o escritor que pode apagá-los continua ativo. Os números históricos abaixo são do anexo. Estado atual da produção e execução da sonda [nao verificado]. `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954`, `app/docs/BACKLOG.md:1530`, `app/docs/BACKLOG.md:1531`

| Linha | Ainda cabe? | Prova | Dinheiro | Afetados | Saída simples possível | Destino |
|---|---|---|---|---|---|---|
| DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO | parte | C7 já sabe decidir o fecho sem consultar `resolucao`. `fechar` grava o estado, `becos` oferece a rota para pai terminal e o app lê `fechada_em`. A cura antiga filtrava `resolucao` preenchida e deixou a 4418 fora. No anexo, 1 colaborador e 61 perguntas, dias [nao verificado]. **DESLIGADO** cruza `app/chamados/models.py`, a mesma porta de fecho. `app/chamados/models.py:2077`, `app/chamados/services/becos.py:25`, `app/chamados/services/disputa_emissao.py:36`, `app/docs/BACKLOG.md:1294`, `app/docs/BACKLOG.md:1303`, `app/docs/BACKLOG.md:2344`, `app/docs/CORTES.md:431` | Efeito direto e competência monetária [nao verificado]. O efeito provado é o estado de revisão lido pelo app. `app/chamados/services/disputa_emissao.py:36` | sonda | Lista dos IDs elegíveis pela porta C7. Cadastro não determina o fecho. `app/chamados/models.py:2077` | espera RAIZ-DA-DISPUTA `app/docs/BACKLOG.md:2598` |
| WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | parte | O adendo **VINCULO-LINHA-DO-TEMPO** substituiu a janela pedida pelo início da vigência que cobre o dia errado e a tela também aceita data declarada. A prévia oferece o início da vigência, a gravação ainda aplica o piso da janela anterior. A legenda do cinza e o aviso de zero dias mantêm saldo de interface. **O10-D** cruza a regeneração em `app/ponto/portas/celula.py`. `app/docs/BACKLOG.md:1275`, `app/docs/LEIS.md:162`, `app/colaboradores/views_fase.py:66`, `app/colaboradores/services/vinculo.py:70`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:324`, `app/templates/colaboradores/partials/_calendario_fase.html:8`, `app/docs/CORTES.md:597` | A regeneração pode alterar a apuração da aberta ou da anterior. A porta confere a guarda da lavra. Delta dos casos do anexo [nao verificado]. `app/ponto/portas/celula.py:244`, `app/ponto/portas/celula.py:975` | sonda | Mostrar D e o piso antes de confirmar. Afirmar zero dias quando a comparação da prévia der zero. `app/colaboradores/views_fase.py:91`, `app/templates/colaboradores/partials/_fase_12x36.html:35` | fechar a linha de alcance `app/docs/BACKLOG.md:1275` |
| PREVISTO-EM-DUAS-[nome] | sim | O motor consulta `minutos_previstos_do_dia`. O cartório grava o previsto da grade na ata, e o leitor da folha prefere a ata quando ela traz valor. A lavra usa essa grade no mensal e no `DiaPago`. O caminho permite divergência fora da exceção declarada do intermitente. No anexo, 1 colaborador-dia com 660 × 139, causa exata dos 139 [nao verificado]. Caiu a antiga recusa à leitura da exportada. **PAR** cruza `app/escala/utils.py` e `app/ponto/services/cartorio.py` pela grade e pela ata. `app/ponto/motor_calculo_v2.py:1375`, `app/escala/utils.py:2222`, `app/ponto/services/cartorio.py:774`, `app/ponto/services/cartorio.py:2183`, `app/escala/services/leitor_celula.py:527`, `app/ponto/services/fechamento.py:1294`, `app/ponto/services/dia_pago.py:428`, `app/docs/BACKLOG.md:1450`, `app/docs/BACKLOG.md:3329`, `app/docs/LEIS.md:75`, `app/docs/LEIS.md:161` | Pontualidade de turno aberto já zerada. Falta, abono e piso ainda consomem previsto. Há exposição possível em aberta e diferença comparável com a foto exportada, valor efetivo [nao verificado]. `app/ponto/motor_calculo_v2.py:1258`, `app/ponto/motor_calculo_v2.py:2062`, `app/ponto/services/dia_pago.py:428`, `app/ponto/services/fechamento.py:650` | sonda | Aviso ajuda na triagem. Corrigir a divergência pede conferir a origem da ata e a regra do ciclo. `app/escala/services/leitor_celula.py:527`, `app/docs/LEIS.md:75` | espera PAR-PELO-TURNO para mexer na grade/ata `app/docs/BACKLOG.md:3329` |
| 09-TURNO-ABERTO-EXPOSTA | não | **PONTUALIDADE-EM-TURNO-ABERTO** já zera atraso e antecipada quando a autoridade acusa turno aberto. O anexo registra correção aplicada, TXT 27 emitido e 26 invalidado. **ESPURIA** compartilha `app/ponto/services/espelho.py` e sua fatia de exibição consta no ar. A autoridade usa batidas apuráveis. `app/ponto/motor_calculo_v2.py:1233`, `app/ponto/motor_calculo_v2.py:1258`, `app/docs/BACKLOG.md:1448`, `app/docs/BACKLOG.md:1451`, `app/folha/models.py:143`, `app/ponto/services/espelho.py:182`, `app/ponto/services/espelho.py:1067`, `app/docs/BACKLOG.md:2268` | 09 exportada. Anexo: −0,35 h de atraso, −63,81 h de antecipada, outras 17 rubricas com delta zero. Saldo atual [nao verificado]. `app/docs/BACKLOG.md:1451` | 14 colab-dias históricos. 444 colab-dias em 141 colaboradores no universo. 4 de 607 mensais alterados. `app/docs/BACKLOG.md:1451` | A guarda já faz a correção no motor. `app/ponto/motor_calculo_v2.py:1258` | fechar `app/docs/BACKLOG.md:1451` |
| PREVISTO-ZERADO-SEM-GUARDA | sim | `post_save` de vínculo chama `invalidar_previsto`, que zera `previsto_em` e adianta `atualizado_em` sem consultar a guarda. `prontidao` usa o carimbo para escolher a leitura. A **REGEN-09-PREVISTO-612-935** restaurou o dado nominal, e a obra da fonte segue registrada. Dependência das cinco [nao verificado]. `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954`, `app/folha/export.py:1176`, `app/docs/BACKLOG.md:1530`, `app/docs/BACKLOG.md:1531`, `app/docs/CORTES.md:675` | Escrita indevida na 09 exportada/guardada. Os campos alterados são carimbos, excluídos do hash monetário. Mudança de rubrica causada pelo defeito [nao verificado]. `app/docs/BACKLOG.md:1530`, `app/ponto/portas/regen_exportada.py:35` | sonda | Guarda no escritor. Aviso ou validação de cadastro não protegem a linha mensal. `app/ponto/services/fechamento.py:1867`, `app/ponto/services/fechamento.py:1954` | obra já registrada `app/docs/BACKLOG.md:1530` |
| BUG-PLANTIO-NOTURNO-MAIS-1 | não | **FIO-E0-V4-E1-ENTRADAS (b)** absorveu a emissão. A pergunta de hora nasce com dia do turno, e o plantio resolve D/D+1 pelos marcos. O vigia já mede divergências remanescentes com pergunta vinculada. **PAR** cruza o juiz em `app/ponto/turnos.py`. `app/docs/BACKLOG.md:2273`, `app/docs/BACKLOG.md:2715`, `app/escala/servico_jornada.py:495`, `app/chamados/services/disputa_emissao.py:435`, `app/chamados/services/materializacao.py:786`, `app/chamados/juizes.py:313`, `app/ponto/management/commands/vigia_plantio_overnight.py:60`, `app/docs/BACKLOG.md:2128` | Batida plantada pode alterar a apuração. Competências e valor do passivo [nao verificado]. `app/chamados/services/materializacao.py:1703`, `app/ponto/management/commands/vigia_plantio_overnight.py:60` | sonda | Usar o vigia existente para identificar o passivo com lastro. `app/ponto/management/commands/vigia_plantio_overnight.py:60` | fechar a linha de emissão `app/docs/BACKLOG.md:2273` |
| INTERVALO-SEM-PREVISTO | sim | A regeneração grava DNA e carimbo, marca órfãs e acorda o reconciliador. A pergunta pode continuar viva se C6 ainda ler acusação de outro marco ou resposta pendente. O app lê C6. O caso 40588 é órfã da regeneração no anexo. Os dois casos com intervalo indenizável pedem leitura própria da célula e da escala. **O10-D** cruza `app/ponto/portas/celula.py`; **COBPARC** cita `app/chamados/services/disputa_emissao.py` como leitor a classificar. Dependência funcional de COBPARC [nao verificado]. `app/ponto/portas/celula.py:345`, `app/ponto/management/commands/gerar_celulas.py:232`, `app/chamados/reconciliador.py:829`, `app/chamados/reconciliador.py:1663`, `app/chamados/juizes.py:1653`, `app/chamados/juizes.py:1684`, `app/chamados/services/pergunta_no_app.py:70`, `app/docs/BACKLOG.md:929`, `app/docs/BACKLOG.md:2880`, `app/docs/BACKLOG.md:2886`, `app/docs/CORTES.md:597` | Comp. 11 é o recorte histórico. Pergunta indevida pode afetar retenção ou plantio. Valor e efeito em TXT [nao verificado]. `app/folha/fora_da_folha.py:129`, `app/chamados/services/materializacao.py:1703` | sonda | Aviso ao admin encaminha a órfã. A cura na origem é reavaliar os marcos após regenerar. `app/docs/BACKLOG.md:2886` | espera RAIZ-DA-DISPUTA-REAGE-A-REGEN, prevista após ACORDA fatia 2 `app/docs/BACKLOG.md:2886` |
| C20-FIO-MUDO | não | **C11/E3** passou a acordar pelo evento e **E4A-2** fez a varredura virar vigia. A abertura elegível emite, o reconciliador consulta a fábrica da célula e `contador_fio_mudo` mede o resíduo. Os 494 do anexo são universo, e os cinco atos de perda completos [nao verificado]. **DESLIGADO** cruza a porta de abertura em `app/chamados/models.py`, dependência para o contador [nao verificado]. `app/docs/BACKLOG.md:951`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:2586`, `app/docs/CORTES.md:499`, `app/chamados/signals.py:195`, `app/chamados/reconciliador.py:1608`, `app/chamados/management/commands/disparar_perguntas_competencia.py:77` | O vigia mede falta de canal na corrente. Delta em folha [nao verificado]. `app/chamados/management/commands/disparar_perguntas_competencia.py:77` | sonda | Acompanhar o contador existente. `app/chamados/management/commands/disparar_perguntas_competencia.py:77` | fechar a linha própria `app/docs/BACKLOG.md:2586` |
| BO-DISPUTA-SEM-PERGUNTA | sim | O emissor cria a disputa no `atomic` interno e tenta criar a pergunta depois. A emissão pode pular pergunta de hora sem dia. S127 barra o pai e o relatório expõe `SEM_PERGUNTA`. C7 sabe fechar a vazia, mas a lacuna de nascimento segue com **RAIZ-DA-DISPUTA F2**. **DESLIGADO** cruza `app/chamados/models.py`. `app/chamados/services/disputa_emissao.py:435`, `app/chamados/services/disputa_emissao.py:534`, `app/chamados/services/disputa_emissao.py:602`, `app/chamados/services/disputa_emissao.py:659`, `app/chamados/juizes.py:2721`, `app/chamados/relatorios_disputa.py:11`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:2592`, `app/docs/BACKLOG.md:2598`, `app/docs/CORTES.md:575` | Bloqueio do fluxo do chamado. Rubrica e competência monetária [nao verificado]. `app/chamados/juizes.py:2721` | sonda | Lista ao DP para o passivo. A validação da entrada precisa estar na unidade que cria disputa e pergunta. `app/docs/BACKLOG.md:2592`, `app/docs/BACKLOG.md:2593` | espera RAIZ-DA-DISPUTA F2 `app/docs/BACKLOG.md:2598` |
| BUG-PAR-FROTA-1110 | parte | **BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS** já valida e materializa o par pela mesma porta. A eleição ainda usa disputa, data e ocorrência do marco. O estoque de meia pausa e a identidade por célula ficam com **RAIZ-DA-DISPUTA F4**. O anexo registra 77 colab-dias, 48 colaboradores e 18 na comp. 11. `app/ponto/turnos.py` é comum com **ESPURIA** pela seleção de batidas, e a fatia de exibição já consta no ar. `app/chamados/services/validacao.py:656`, `app/chamados/services/materializacao.py:137`, `app/chamados/services/materializacao.py:186`, `app/chamados/services/materializacao.py:1969`, `app/docs/BACKLOG.md:2597`, `app/docs/BACKLOG.md:2598`, `app/docs/BACKLOG.md:2758`, `app/docs/BACKLOG.md:3325` | Plantio pode mover apuração da aberta. K6 identifica entregues e o tratamento da frota pede Pauta DP ou aval, conforme o caso. Valor [nao verificado]. `app/chamados/services/materializacao.py:875`, `app/docs/BACKLOG.md:2597`, `app/docs/BACKLOG.md:2640` | sonda | Já existe aviso da metade faltante. Conferir o estoque pela porta do par. `app/chamados/services/materializacao.py:164`, `app/chamados/services/materializacao.py:186` | espera RAIZ-DA-DISPUTA F4 `app/docs/BACKLOG.md:2598` |
| DISPUTA-ZUMBI-1110 | parte | C7 já é usado por `lavrar_sem_turno_aberto` e pelo explicador desde **FIO-E0-V4-E3-LEITORES**. O evento do beco cobre o recorte de pai terminal. Ainda cabe disputa elegível sem esse gatilho. O anexo registra 18 fechadas em 481. **DESLIGADO** cruza `app/chamados/models.py`. `app/chamados/reconciliador.py:409`, `app/chamados/services/explicador.py:178`, `app/chamados/services/becos.py:25`, `app/chamados/signals.py:235`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:2563`, `app/docs/BACKLOG.md:2680` | Zero dinheiro na cura do lote informado. Efeito e competência de eventual resíduo [nao verificado]. `app/docs/BACKLOG.md:2680` | sonda | Contador e lista dos elegíveis por C7. A recorrência depende de quem carimba a última pergunta. `app/chamados/models.py:2077`, `app/docs/BACKLOG.md:2680` | espera RAIZ-DA-DISPUTA F3/F4 `app/docs/BACKLOG.md:2680` |
| LOTE-VALIDAR-REGRESSAO-0311 | parte | A proposta **LOTE-VALIDAR-VIRA-JOB** foi encerrada sem alteração. Os dois POSTs ainda chamam o executor síncrono, que classifica, trava e valida por referência. A causa e a regressão de tempo desde 03/11 [nao verificado]. A prévia já tem leitor real por classe. Arquivo em comum com dependência das cinco [nao verificado]. `app/docs/BACKLOG.md:2287`, `app/docs/BACKLOG.md:2717`, `app/chamados/views_cobrar.py:279`, `app/chamados/views_cobrar.py:405`, `app/chamados/services/validacao.py:1157`, `app/chamados/services/validacao.py:1367` | Validar pode materializar ponto da aberta. A guarda consulta a competência do fato. Perda monetária ou exportada por demora [nao verificado]. `app/chamados/services/validacao.py:213`, `app/chamados/services/validacao.py:704`, `app/chamados/services/materializacao.py:1703` | sonda | Aviso de processamento é possível. Volume e tempo da prévia ajudam a dimensionar, e a duração do POST segue [nao verificado]. `app/chamados/services/validacao.py:1367` | fechar a proposta antiga `app/docs/BACKLOG.md:2287` |
| BO-0611-07-E4B-COBRE | parte | **FIO-E0-V4-E4B** pousou. O vigia lê dias retidos sem porta e o backfill usa o plano da tarefa para despachar pelas portas canônicas. O anexo identifica o item 07 apenas pelo número. Caso, dia e cobertura específica [nao verificado]. Dependência das cinco [nao verificado]. `app/docs/BACKLOG.md:2587`, `app/docs/BACKLOG.md:2719`, `app/chamados/services/vigia_fio.py:524`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:202` | O plano pode incluir materialização ou rejulgamento. O censo explícito exclui guardadas. Rubrica e competência do item 07 [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:103`, `app/chamados/services/vigia_fio.py:575` | sonda | Lista de dias e portas para conferir o item quando houver ID ou data. `app/chamados/services/vigia_fio.py:530`, `app/docs/BACKLOG.md:2719` | espera O261 para residual identificado `app/docs/BACKLOG.md:2719` |
| FDS-S1-C4-SEM-PORTA | parte | C7 bloqueia o fecho com pergunta viva ou resposta sem veredito. O app só põe pergunta viva sem resposta entre as pendentes de disputa aberta. A tarefa do dia informa a ação por instância. O dono da C4 é **RAIZ-DA-DISPUTA-REAGE-A-REGEN**. **DESLIGADO** compartilha `app/chamados/models.py`; a dependência explícita está na C5. `app/chamados/models.py:2077`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/tarefa_do_dia.py:1240`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:2357`, `app/docs/BACKLOG.md:2358` | Pode reter a folha na comp. 11. Interseção dos oito com dias retidos e efeito no TXT [nao verificado]. `app/folha/fora_da_folha.py:129`, `app/docs/BACKLOG.md:2357` | sonda | Lista ao DP dos casos sem ação disponível. O aviso sozinho não oferece a resposta nem retira uma cobrança obsoleta. `app/chamados/services/tarefa_do_dia.py:1240`, `app/docs/BACKLOG.md:2129` | espera RAIZ-DA-DISPUTA-REAGE-A-REGEN `app/docs/BACKLOG.md:2357` |
| LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA | parte | A configuração atual declara que o recálculo de frota não tem cron. Eventos de batida e célula recalculam os tocados. O48 lê o devido em memória e o TXT ainda tem caminho pelo mensal gravado. Logo, a dispersão cabe pelo mecanismo atual. No anexo, 171 mensais em três datas e 37 de 47 reescritos após o corte. **PAR** compartilha `app/ponto/turnos.py`, **COBPARC** compartilha `app/folha/causas.py` no cálculo e **O10-D** compartilha `app/ponto/portas/celula.py` na origem do evento. `app/config/crons.py:1234`, `app/ponto/portas/celula.py:975`, `app/ponto/services/fechamento.py:843`, `app/ponto/services/fechamento.py:1323`, `app/ponto/services/fechamento.py:2104`, `app/folha/export.py:832`, `app/docs/BACKLOG.md:929`, `app/docs/BACKLOG.md:2128`, `app/docs/BACKLOG.md:2611`, `app/docs/BACKLOG.md:2780`, `app/docs/BACKLOG.md:3296` | Aberta. Horários distintos explicam a mistura de bases do anexo. Divergência monetária atual pede comparar rubricas, e dias de rubrica não são recuperáveis só pelo carimbo mensal. `app/docs/BACKLOG.md:3296`, `app/ponto/models.py:468`, `app/folha/export.py:388` | sonda | Avisar o frescor e comparar na base por colaborador. Aviso não rederiva um mensal divergente. `app/docs/BACKLOG.md:3296`, `app/ponto/services/fechamento.py:2104` | espera FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO `app/docs/BACKLOG.md:2611` |
| ORIGEM-DISPUTA-NAO-DECLARADOS-VAZIO | sim | A origem `disputa_s84_retro` ganhou opção na obra **ORIGEM-DISPUTA-S84-RETRO**. O selo em questão injeta mapa vazio e exercita `manual`. O escritor de `disputa_ancora` segue fora das opções. `procedencia` devolve a origem crua como rótulo de fallback. **ESPURIA** compartilha os leitores `app/ponto/services/espelho.py`, `app/colaboradores/services/calendario.py` e `app/relatorios/pdf_espelho.py`, com exibição já registrada no ar. `app/ponto/models.py:16`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:13`, `app/chamados/tests/test_e4c_f8_sem_banco.py:116`, `app/chamados/services/materializacao.py:1827`, `app/ponto/services/procedencia_batida.py:28`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:3441`, `app/docs/BACKLOG.md:3442` | A lacuna provada é de rótulo e selo. Alteração de rubrica ou TXT por essa lacuna [nao verificado]. `app/ponto/services/procedencia_batida.py:28`, `app/ponto/turnos.py:3001` | sonda | Declarar a origem no catálogo e fazer o selo exercitar um valor de escritor real. `app/ponto/models.py:16`, `app/chamados/services/materializacao.py:1827`, `app/chamados/tests/test_e4c_f8_sem_banco.py:125` | cadastro de origens `app/docs/BACKLOG.md:3441` |

Na linha **INTERVALO**, 88/2.403 são perguntas no recorte histórico, com 68 da empresa 2 e 20 da 3. Na **BO sem pergunta**, são sete disputas. Na **FDS C4**, são oito disputas e oito colaboradores em um universo de 1.740 vivos, e a sonda abaixo mede o critério reproduzível pelos leitores atuais. A paridade com o classificador histórico S1 [nao verificado]. `app/docs/BACKLOG.md:2880`, `app/docs/BACKLOG.md:2592`, `app/docs/BACKLOG.md:2357`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/tarefa_do_dia.py:1240`

### Sonda única

O código abaixo é para `bin/sonda_leitura.sh --sombra <arquivo.py>`. Os blocos usam transações de leitura independentes e imprimem tipo, localização e SQLSTATE quando há erro. O texto livre da exceção fica fora da saída para preservar os identificadores permitidos. O wrapper tem operações auxiliares próprias. Execução em Django e resultado da sombra [nao verificado]. `bin/sonda_leitura.sh:5`, `bin/sonda_leitura.sh:29`, `bin/sonda_leitura.sh:98`, `bin/sonda_leitura.sh:239`

```python
import io
import json
import logging
import traceback
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, timedelta
from itertools import groupby, islice
from pathlib import PurePath
from time import perf_counter

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django_tenants.utils

[truncado em 20000 de 44628 caracteres]

## 17/12 03:48 · sessao 6bd90f8fc422 · - · - · origem=Ronald (tmux)

- **CEF C3, 6 ocorrências.** Os corpos AST carregam só os globais fornecidos pelo teste. A nova chamada à trava falha primeiro. Fornecer `_trava_do_repasse` e um leitor de dono ativo. Preservar merge real, IDs iguais e distintos, ausência de ID, sobrescrita seletiva e contador. Os mutantes `sempre_preserva` e `sempre_substitui` continuam com contraprovas. Os dois erros de pickle são secundários ao `NameError` no anexo. `app/chamados/tests/test_cef_c1_sem_banco.py:30`, `app/chamados/tests/test_cef_c3_sem_banco.py:24,51,94,123,132`, `app/chamados/services/disputa_emissao.py:543`.
- **C6 detalhe, 1.** O módulo isolado de fio só tem `chamado_que_lista`. Exportar a classe real `UniversoMudouSobATrava` no dublê. O teste continua exigindo a pauta emitida pela ação real e pega o desvio do runtime. O fechamento ainda chama o dublê `transicionar` sem o novo kwarg. `app/chamados/tests/test_e4b_classe_e_memoria.py:339`, `app/chamados/tests/test_e4b_c6_memoria.py:148`, `app/chamados/services/acoes_chamado.py:299`, `app/chamados/services/fio.py:2563`, `app/chamados/services/fecho_runtime.py:181`.
- **Costura, 1.** `_nascer` real usa `PerguntaDisputa` e `atomic` falsos. A leitura nova exige a trava real e encontra registro vazio. Dublar a leitura ativa nesse teste. Manter a prova de que a pergunta reaproveitada conserva FKs nulas e só grava `costura_recusada`. Morde persistência prematura da FK preparada. `app/chamados/tests/test_raiz_disputa_costura.py:129,143,150`, `app/chamados/models.py:3494`, `app/chamados/services/trava_do_colaborador.py:87`.
- **API justificativa, 3 subcasos.** O namespace só exporta `ChamadoColaborador`. Completar trava de `PerguntaDisputa` e veredito ativo. O colab já tem `pk`. Preservar dia da célula, fallback sem célula, HTTP 400 na ambiguidade, vínculo e zero chamada a `abrir`. O dublê já distingue a busca legada, que segue sendo mutante relevante. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:110,128,135,150,154`, `app/api/views.py:1925,1929`.
- **Repasse origem da lavra, 1.** O ambiente AST exclui imports e classes. Injetar leitor ativo, a exceção real `RepasseDeDesligado` e a tupla de retorno de `PerguntaDisputa.abrir`. O Mock nu falharia no novo desempacotamento. Preservar as duas tuplas destino, motivo, dia e origem, com `batida_sem_par` e `nominal`. Morde fixar origem nominal ou omiti-la. `app/chamados/tests/e4_apoio.py:52`, `app/ponto/tests/test_atela_pergunta_sem_par.py:635,638,663`, `app/chamados/services/disputa_emissao.py:865,1059,1098,1362`.
- **Régua da tentativa, 1.** Dublar trava e recusa em fora-do-horário. Conservar a saída da virada que encontra 07h do turno anterior e mede 30 min. Morde usar o dia civil. `app/ponto/tests/test_dia_batida_c1.py:55,66,69`, `app/ponto/services/triagem_batida.py:410,442,446`.
- **H4, 2.** O gancho guarda o argumento bruto, agora `[pk]`; o resultado observado é `[[526]]` por definição. A API de produção aceita lote. Se a trava nova ficar, normalize o argumento provando dono e ordem, preserve a absorção imediatamente antes da trava real e mantenha HTTP 400, PK do admin, zero followup, RESPOSTA e VALIDAÇÃO. Morde retirar H4 ou decidir com leitura anterior. Se voltar à trava focal antiga junto com a retirada do fecho amplo interno, o primeiro argumento volta a ser escalar e o teste antigo pode ficar. `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:143,156,524,534`, `app/chamados/services/declaracao_texto.py:296,358,687`, `app/chamados/services/disputa_emissao.py:1035,1580`, `app/chamados/models.py:3268`.
- **O169, 1.** Mutante que troca renascer por `reabrir(humano=True)` agora continua recusando desligado sem assinatura. Retargetar para bypass deliberado de escrita ou da guarda tanto no renascimento quanto na reabertura, preservando o controle de estado, trilha e contagem. Pode usar o formato do bypass já existente. Mordida após a cura [nao verificado]. `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:168,232,250,301`, `app/ponto/services/cluster_espurio.py:289`, `app/chamados/models.py:1108,1440,1477,1493`.
- **Adicionais.** A falha de XPTO expõe exceção real possível na view, pois o push ocorre depois do atomic e antes de escrever o contexto ou limpar a sessão. A consulta real do push pode propagar erro. Ocorre na candidata em produção [nao verificado]. O `criar` com `savepoint=False` incorpora ao atomic externo vetos que antes ficavam fora. O dedup de nota tem recuperação própria e a exceção final dos dois tracebacks está truncada. Retirar o decorator duplicado de `executar_vinculo` mantém a transação e a releitura. Escopar os atomics de justificativa e horário à seção que trava e escreve evita envolver GET ou a avaliação da régua. `app/ponto/services/triagem_batida.py:384,396,430`, `app/ponto/views.py:358`, `app/chamados/push_utils.py:102`, `app/chamados/models.py:1158,1171,1193`, `app/chamados/services/nota.py:102`, `app/colaboradores/services/vinculo.py:178,190`, `app/api/views.py:1901,1929,1977`.

## 17/12 03:43 · sessao 481da4db20f5 · - · - · origem=Ronald (tmux)

| Linha | Ainda cabe? | Prova e destino |
|---|---|---|
| DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO | parte | A cura de setembro filtrava `resolucao` escrita, que 4418 não tinha (`app/docs/BACKLOG.md:1294`, `:1303`). O C7 já responde se a disputa pode fechar, incluindo a ausência de resposta sem veredito. O beco já tem classificador, porta e evento (`app/docs/CORTES.md:431`, `app/chamados/models.py:2077`, `app/chamados/services/becos.py:25`, `:38`, `app/chamados/signals.py:242`). O escritor é `fechar` e o app lê `fechada_em` (`app/chamados/models.py:2323`, `app/chamados/services/disputa_emissao.py:36`, `app/api/views.py:1319`). Um colaborador e 61 perguntas históricos, dias e dinheiro [nao verificado]. Sonda `fio_vivo`, `pode_fechar` e `becos.classificar` em todas as abertas, marcando 4418 por ID. Sem alternativa de cadastro. Fechar como item próprio se a sonda confirmar cura pelo fluxo existente. DESLIGADO cruza `app/chamados/models.py:2088` (`app/docs/BACKLOG.md:2344`). |
| WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | parte | O Adendo VINCULO-LINHA-DO-TEMPO absorveu o alcance da competência anterior. A tela lê início da vigência que cobre o dia errado e oferece data declarada. O escritor recusa antes do piso da competência anterior e regenera pelo vínculo (`app/docs/BACKLOG.md:1275`, `app/colaboradores/views_fase.py:66`, `app/escala/services/fase_na_tela.py:125`, `app/colaboradores/services/vinculo.py:70`, `:324`). O calendário pinta antes de D sem explicar o cinza e a tela distingue mesma fase sem provar operação idempotente (`app/templates/colaboradores/partials/_calendario_fase.html:8`, `app/templates/colaboradores/partials/_fase_12x36.html:35`, `app/colaboradores/services/vinculo.py:119`). Um aviso com D e o piso serve ao saldo de interface. Dinheiro potencial da regeneração, com `apesar_da_lavra` por motivo explícito, e mudança efetiva [nao verificado] (`app/ponto/portas/celula.py:244`, `:977`). O10-D cruza essa porta pela troca em `app/ponto/portas/celula.py:763` (`app/docs/BACKLOG.md:2780`). |
| PREVISTO-EM-DUAS-[nome] | sim | A grade de escala calcula minutos (`app/escala/utils.py:1755`) e, na exceção intermitente, adota o realizado (`:2222`). Cartório a usa para escrever a ata (`app/ponto/services/cartorio.py:1370`, `:774`, `:2183`). `grade_da_celula` dá precedência à ata, consulta o juiz quando falta valor, e o fechamento alimenta o `DiaPago` (`app/escala/services/leitor_celula.py:527`, `app/folha/export.py:329`, `app/ponto/services/fechamento.py:1297`, `:1438`, `app/ponto/services/dia_pago.py:399`). O motor consulta diretamente o juiz para previsto e piso (`app/ponto/motor_calculo_v2.py:1375`, `:2062`). O antigo veto da leitura exportada caiu, e hoje a opção de devido calcula inclusive guardada (`app/ponto/services/fechamento.py:627`, `:675`, `:719`, `app/docs/LEIS.md:161`). Um dia e um colaborador históricos com 660 × 139. Causa exata e efeito atual em dinheiro e nas abertas ou exportadas [nao verificado] (`app/docs/BACKLOG.md:1450`). Sonda grade × juiz × `DiaPago`, em separado por competência, estado do turno pela autoridade e ciclo intermitente. Aviso não corrige as duas leituras. PAR cruza grade/ata/espelho (`app/docs/BACKLOG.md:3329`). |
| 09-TURNO-ABERTO-EXPOSTA | não | Guarda real zera pontualidade quando o motor acusa turno aberto ou par nulo (`app/ponto/motor_calculo_v2.py:1233`, `:1258`). `PONTUALIDADE-EM-TURNO-ABERTO` e correção aplicada na 09 exportada, com 14 colab-dias medidos no universo de 444, 141 colaboradores nesse universo, 4 de 607 fechamentos alterados, atraso −0,35 h e antecipada −63,81 h, TXT 27 emitido e 26 invalidado (`app/docs/BACKLOG.md:1448`, `:1451`). Saldo atual [nao verificado]. Sonda `autoridade_do_periodo` e `_dia_de(p, aut.resultado.dia_da_jornada)` contra `DiaPago` de pontualidade. Fechar. ESPURIA tem arquivo comum `app/ponto/services/espelho.py:182`, `:1017`, `:1067`, com exibição e apuração em chamadas distintas. |
| PREVISTO-ZERADO-SEM-GUARDA | sim | O `post_save` continua a apagar o carimbo inclusive em linha guardada (`app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954`). Prontidão usa o carimbo para decidir se lê o gravado (`app/folha/export.py:1156`, `:1176`). A REGEN restaurou os dois colaboradores da 09 exportada, com 463/463 sem diferença monetária ou de motivo, e o escritor segue em obra (`app/docs/BACKLOG.md:1530`, `:1531`, `app/docs/CORTES.md:675`). Sonda `empresas_com_competencia_guardada`, mensais guardados com carimbo presente e vínculo para exposição futura, nulos como passivo sem atribuição de causa. Dois colaboradores históricos, sem dia identificável para carimbo mensal. Guarda no escritor; seguir a obra existente. Arquivo comum com as cinco [nao verificado]. |
| BUG-PLANTIO-NOTURNO-MAIS-1 | não para a emissão corrigida | A E1 absorveu a correção; a origem declara o dia do turno (`app/docs/BACKLOG.md:2273`, `:2715`, `app/escala/servico_jornada.py:495`, `app/chamados/detector_anomalias.py:47`, `app/chamados/services/disputa_emissao.py:435`). O leitor aceita D/D+1 pelos marcos com `timezone.localtime`, e o plantio usa o leitor (`app/chamados/juizes.py:313`, `app/chamados/services/materializacao.py:786`, `app/chamados/tests/test_plantio_noturno_mais1.py:83`). Passivo [nao verificado]. Sonda pronta `batidas_fora_do_turno_da_pergunta`, que retorna IDs e data do turno pelo juiz, com universo de batidas vinculadas à pergunta e plantadas no recorte (`app/ponto/management/commands/vigia_plantio_overnight.py:60`). O acervo sem `pergunta_origem` fica fora (`app/chamados/services/materializacao.py:1541`). Fechar a duplicata da cura, medir o passivo. PAR cruza `app/ponto/turnos.py:3079` (`app/docs/BACKLOG.md:2128`). |

## 17/12 03:43 · sessao a99ffbe8301c · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: verde | proximo: Code executar a suíte Django e os quatro mutantes | onde: app/ponto/portas/celula.py:1094

A cura está nos quatro arquivos do brief, sem commit. `_trocar_plantao` nomeia o modelo em cada ramo da trava, preserva a ordem das consultas e monta `_kw` de uma vez. `permutar_plantoes` exige `agora` por palavra-chave e recusa `None` antes da transação. A carta ganhou a inscrição de bolha, e `CLASSIFICAR` ganhou exatamente `_trocar_plantao` e `permutar_plantoes` em `B2_menos_B1`. [celula.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/celula.py:858) [validação de agora](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/celula.py:1124) [carta_permuta.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/carta_permuta.py:3) [CLASSIFICAR](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/core/tests/test_medida_turno_do_par.py:431) [nao verificado]

**RED observado.** Cinco verificações reproduziram as falhas da j10 na base. Na candidata, passaram 32 verificações estáticas em memória. Os dois casos novos falharam na base porque a assinatura rejeitava `agora`. Com dublês, a candidata passou nos dois casos, o mutante **a** deixou de levantar `ValueError` e o **b** entregou outro instante à segunda metade. Os dublês também detectaram a ausência da trava em **c** e a perda de `permuta_id` em **d**. A execução com Django e banco, incluindo os selos de SQL e de trilha, fica [nao verificado]. [trava](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/chamados/tests/test_e1_v7_catracas.py:390) [relógio](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_cadastro_futuro_c5e.py:602) [casos novos](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:143) [nao verificado]

**Outras catracas.** Não encontrei infração adicional no mapa, na medida, nos chokepoints nem no censo estático da porta de `CartaPermuta`. Três casos do censo que carregam o registro real de modelos ficaram [nao verificado]. [mapa](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/core/tests/test_selo_mapa_contrato.py:41) [medida](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/core/tests/test_medida_turno_do_par.py:634) [chokepoint](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_chokepoint_celula_gate.py:70) [censo de CartaPermuta](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/core/tests/test_censo_escritas.py:361) [casos de registro](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/core/tests/test_censo_escritas.py:312)

**Argumentos.** Nenhum teste encontrado muda com a decisão 2. As duas chamadas continuam passando as cartas por posição e os demais argumentos por nome. O teste de rollback conta chamadas, e os dublês que encaminham a troca usam `*args` e `**kwargs`. [troca simples](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/celula.py:828) [permuta](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/celula.py:1219) [rollback](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:547) [dublê de trava](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:615) [nao verificado]

### Mutantes

Cada diff se aplica isoladamente a partir da raiz da cópia e altera o tamanho de `celula.py`. [celula.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/portas/celula.py:858)

**a.** Aceita `None` lendo o relógio. [Teste](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:143) [nao verificado]

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1124,3 +1124,3 @@
     if agora is None:
-        raise ValueError('permutar_plantoes: agora=None -- o instante vem da borda do ato (L-128)')
+        agora = timezone.now()
     if not getattr(autor, 'pk', None):
```

**b.** Avança o instante da segunda metade em um segundo. [Teste](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:155) [nao verificado]

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1218,2 +1218,4 @@
             for _ced, _sub in (('a_cede', 'b_assume'), ('b_cede', 'a_assume')):
+                if _ced == 'b_cede':
+                    _kw['agora'] = agora + datetime.timedelta(seconds=1)
                 if _trocar_plantao(_c[_ced], _c[_sub], **_kw) == 'recusada':
```

**c.** Retira a trava do ramo `Ausencia`. [Selo SQL](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:668)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -861,3 +861,3 @@
             else:
-                _sob_trava = Ausencia.objects.select_for_update(of=('self',))
+                _sob_trava = Ausencia.objects
             _cartas = {a.pk: a for a in _sob_trava.select_related('colaborador')
```

**d.** Retira `permuta_id` dos argumentos da edição. [Selo de trilha](/home/ronald/wt-codex-o10-d-permuta-reciproca-033718/app/ponto/tests/test_o10d_permuta_reciproca.py:194)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -887,3 +887,3 @@
             _kw = dict(autor=autor, motivo='troca de plantao: %s' % motivo.strip(), barrados=_locais,
-                       apesar_da_lavra=apesar_da_lavra, agora=agora, rabo_adiado=_rabo, permuta_id=permuta_id)
+                       apesar_da_lavra=apesar_da_lavra, agora=agora, rabo_adiado=_rabo)
             # A edição reencontra as travas do ato e segue a mesma ordem das células.
```

## 17/12 03:43 · sessao e97109d23a0e · - · - · origem=Ronald (tmux)

| Linha | Ainda cabe? | Prova, dinheiro e destino |
|---|---|---|
| LOTE-VALIDAR-REGRESSAO-0311 | Sim para o POST síncrono. A regressão temporal permanece [nao verificado]. | A proposta de job foi encerrada sem alteração. Os dois POSTs chamam o mesmo executor, que reclassifica, trava e valida cada pergunta na requisição. A escrita pode materializar ponto, com guarda da competência do fato. A prévia de leitura mede tamanho e latência da classificação. Um aviso de andamento é possível. Destino obra se a sonda e uma medição autorizada do POST confirmarem impacto. `app/docs/BACKLOG.md:2287`, `app/docs/BACKLOG.md:2717`, `app/chamados/views_cobrar.py:279`, `app/chamados/views_cobrar.py:405`, `app/chamados/services/validacao.py:215`, `app/chamados/services/validacao.py:1157`, `app/chamados/services/validacao.py:1367` |
| BO-0611-07-E4B-COBRE | Parte. | FIO-E0-V4-E4B pousou e tem DRY geral comp. 11 de 253→1 e 10 de 132→0. A identidade e a cobertura do item 07 seguem [nao verificado]. A amostra posterior de 14 dias da 11 aberta teve zero delta em dinheiro, sem vínculo provado com 07. Sonda com `censo_alcance` e `ato_do_dia` classifica planos na 11 e publica o escopo, pois competência explícita exclui empresas guardadas. Destino medir para fechar ou encaminhar residual à O261. `app/docs/BACKLOG.md:2587`, `app/docs/BACKLOG.md:2719`, `app/docs/BACKLOG.md:2404`, `app/chamados/services/vigia_fio.py:524`, `app/chamados/services/vigia_fio.py:575`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85` |
| FDS-S1-C4-SEM-PORTA | Parte. | C7 é a porta que fecha e confere viva e resposta sem veredito. No app, pergunta viva sem resposta só recebe a apresentação como pendente quando a disputa está aberta. Sonda agrupa perguntas vivas não respondidas ausentes de `consulta_do_app(...)[“pendentes”]` por disputa e colab-dia, sem misturar respostas que aguardam veredito. Histórico 8 disputas e 8 colabs, dias [nao verificado]. Cruze com `dias_que_seguram` para medir eventual efeito no TXT. Destino espera RAIZ-DA-DISPUTA-REAGE-A-REGEN. `app/chamados/models.py:2077`, `app/chamados/models.py:2088`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:106`, `app/folha/fora_da_folha.py:129`, `app/docs/BACKLOG.md:2129`, `app/docs/BACKLOG.md:2357` |
| LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA | Parte. | O48 lê o cálculo atualizado na tela. A manutenção do gravado agora é por evento, inclusive criação de células às 05:50 para pessoas tocadas. O TXT pode ler o gravado. A dispersão de carimbos é possível e o delta atual precisa da sonda. Comp. aberta. Use `universo_da_competencia`, `janela_atual`, `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, propagar_falha=True)` e `eventos_do_fechamento_da_competencia`, conte linhas faltantes, divergências de rubrica e datas de `derivado_em` e `atualizado_em` por competência. Aviso de frescor só informa, sem reparar eventual delta. Destino obra condicionada à divergência. `app/docs/BACKLOG.md:1503`, `app/docs/BACKLOG.md:3296`, `app/config/crons.py:1234`, `app/ponto/portas/celula.py:975`, `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:627`, `app/ponto/services/fechamento.py:1356`, `app/ponto/views.py:1015`, `app/folha/export.py:388`, `app/folha/export.py:832` |
| ORIGEM-DISPUTA-NAO-DECLARADOS-VAZIO | Sim para o selo. | `disputa_s84_retro` ganhou opção e teste específico. O teste que injeta `NAO_DECLARADOS={}` verifica apenas `manual` e o escritor de `disputa_ancora` continua fora das opções; o leitor exibe código cru sem rótulo. Sonda `procedencia(batidas)` por lotes e compara `origem` às `ORIGEM_CHOICES`; conte IDs por competência via `timezone.localtime`. Apuração da batida filtra retratação, efeito direto em dinheiro da lacuna de teste [nao verificado]. A saída simples é declarar a opção no catálogo e prender a relação escritor-catálogo por selo. `app/docs/BACKLOG.md:3441`, `app/docs/BACKLOG.md:3442`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:13`, `app/ponto/tests/test_procedencia_batida.py:64`, `app/chamados/tests/test_e4c_f8_sem_banco.py:125`, `app/chamados/services/materializacao.py:1828`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/turnos.py:3001` |

C4 compartilha `app/chamados/models.py` com DESLIGADO-PORTA-DO-CHAMADO, cuja dependência direta no FDS está registrada na C5. Na LAVRA, PAR-PELO-TURNO e COBPARC-FUROS-LEITOR-PARCIAL podem mudar os números lidos via `app/ponto/turnos.py` e `app/folha/causas.py`, respectivamente. O10-D-PERMUTA-RECIPROCA compõe `trocar_plantao` no arquivo que agenda o mensal. ORIGEM compartilha os leitores de calendário, espelho e PDF com ESPURIA-TELA-RETRATADA-UM-JEITO, cuja primeira fatia está registrada no ar. `app/docs/BACKLOG.md:929`, `app/docs/BACKLOG.md:2128`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:2358`, `app/docs/BACKLOG.md:2780`, `app/ponto/services/fechamento.py:843`, `app/ponto/services/fechamento.py:1323`, `app/ponto/portas/celula.py:763`, `app/ponto/services/espelho.py:770`, `app/colaboradores/services/calendario.py:730`, `app/relatorios/pdf_espelho.py:656`

## 17/12 03:42 · sessao 17a94ea0d8d8 · - · - · origem=Ronald (tmux)

| Linha | Ainda cabe? | Resultado |
|---|---|---|
| INTERVALO-SEM-PREVISTO | Sim | A regeneração grava DNA anterior e carimbo, marca a cobrança órfã e acorda o fluxo de reavaliação. O consumidor só retrata se C6 der a pergunta por morta, e C6 pode mantê-la viva se a célula ainda acusa outro marco ou se a resposta segue pendente. O leitor do app usa C6. O dono registrado é RAIZ-DA-DISPUTA-REAGE-A-REGEN, depois da ACORDA fatia 2. O10-D cruza a porta da célula, então a correção nessa porta pede coordenação. O anexo registra 88 de 2.403 perguntas na comp. 11, sem total distinto de pessoas e dias. Aviso ao admin cabe como orientação, a cura exige reavaliação da pergunta. Possível efeito no plantio da batida, valor [nao verificado]. `app/ponto/portas/celula.py:345`, `app/ponto/management/commands/gerar_celulas.py:232`, `app/chamados/reconciliador.py:829`, `app/chamados/reconciliador.py:1663`, `app/chamados/juizes.py:1653`, `app/chamados/juizes.py:1684`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/materializacao.py:1703`, `app/docs/BACKLOG.md:2880`, `app/docs/BACKLOG.md:2886`, `app/docs/CORTES.md:597` |
| C20-FIO-MUDO | Não como obra própria | C11 absorveu e E4A-2 fez a varredura virar vigia. O sinal acorda no nascimento/retorno elegível, e o consumidor consulta a fábrica de perguntas pela célula atual. O 494 do anexo é universo histórico, valor afetado [nao verificado]. Fechar a linha própria e acompanhar a métrica existente. `app/docs/BACKLOG.md:951`, `app/docs/BACKLOG.md:2586`, `app/docs/CORTES.md:499`, `app/chamados/signals.py:195`, `app/chamados/reconciliador.py:1608`, `app/chamados/services/fabrica_da_celula.py:288` |
| BO-DISPUTA-SEM-PERGUNTA | Sim | O escritor cria a disputa dentro do atomic interno e o chamador tenta gerar perguntas depois. O gerador pode sair sem data. S127 ainda impede encerrar o pai quando a disputa aberta tem zero perguntas, e o relatório classifica `SEM_PERGUNTA`. A cura integra RAIZ-DA-DISPUTA F2. `chamados/models.py` é comum com DESLIGADO-PORTA-DO-CHAMADO, cujo escopo próprio é desligamento. O dado registra sete casos, valor e dias afetados [nao verificado]. Aviso simples não restaura a atomicidade. `app/chamados/services/disputa_emissao.py:534`, `app/chamados/services/disputa_emissao.py:602`, `app/chamados/services/disputa_emissao.py:659`, `app/chamados/services/disputa_emissao.py:435`, `app/chamados/juizes.py:2721`, `app/chamados/models.py:163`, `app/chamados/relatorios_disputa.py:11`, `app/docs/CORTES.md:575`, `app/docs/BACKLOG.md:2592`, `app/docs/BACKLOG.md:2598`, `app/docs/BACKLOG.md:2344` |
| BUG-PAR-FROTA-1110 | Parte | A porta atual avalia a pausa projetada e planta as duas metades em savepoint. A eleição ainda usa disputa, data e ocorrência do marco; o residual por célula está com RAIZ-DA-DISPUTA F4. A leitura de competência K6 destina entregues à Pauta DP, e o efeito nas abertas depende de plantio efetivo. O anexo dá 77 colab-dias, 48 colaboradores e 18 na comp. 11. O aviso da metade faltante já existe. `ponto/turnos.py` é comum com a primeira fatia da ESPURIA, que já está no ar. `app/chamados/services/materializacao.py:108`, `app/chamados/services/materializacao.py:137`, `app/chamados/services/materializacao.py:164`, `app/chamados/services/materializacao.py:186`, `app/chamados/services/materializacao.py:876`, `app/chamados/services/validacao.py:656`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:2597`, `app/docs/BACKLOG.md:2598`, `app/docs/BACKLOG.md:2640`, `app/docs/BACKLOG.md:2758`, `app/docs/BACKLOG.md:3325` |
| DISPUTA-ZUMBI-1110 | Parte | O anexo registra 18/481 fechadas sem dinheiro. FIO-E0-V4-E3-LEITORES b6 alinhou o explicador ao C7 e `lavrar_sem_turno_aberto` já consulta a mesma porta. Ainda cabe disputa elegível sem gatilho, pois o evento do save só fecha o recorte de beco com pai terminal. A classe permanece na RAIZ-DA-DISPUTA, e há arquivo em comum com DESLIGADO, `chamados/models.py`. Mudar cadastro ou mensagem não fecha automaticamente a disputa. `app/docs/BACKLOG.md:2563`, `app/docs/BACKLOG.md:2680`, `app/docs/BACKLOG.md:2344`, `app/chamados/models.py:2077`, `app/chamados/services/explicador.py:178`, `app/chamados/reconciliador.py:409`, `app/chamados/signals.py:235`, `app/chamados/services/becos.py:25` |

Sondas com as funções reais:

- **Intervalo**. No recorte de 21/10–20/11/2026 e empresas 2–4, leia os dois motivos de intervalo. Use `pergunta_viva(p)` e procure a `CelulaDia` pelo colaborador e dia, depois `pausas_de_celulas(cid, dia, dia, celulas={(cid, dia): cel}).get(dia, ())`. Conte distinta a célula ausente, a origem `batida_sem_par` e a escala geradora com intervalo indenizável. A trilha `pergunta_emitida` dá o carimbo de nascimento quando existe. `dia_reescrito_apos` compara esse carimbo com a reescrita. `app/chamados/juizes.py:971`, `app/chamados/models.py:2938`, `app/chamados/models.py:3574`, `app/escala/models.py:107`, `app/escala/models.py:1831`, `app/escala/utils.py:112`, `app/escala/services/regeneracao.py:108`
- **C20**. `contador_fio_mudo(hoje=timezone.localdate(), agora=timezone.now())` devolve `numero` e `alvos` com `(colab, dia, motivo)`. Use o universo de chamados vivos da janela corrente com célula. Conte pessoas e dias distintos dos alvos usando só `colab.pk`. `app/chamados/management/commands/disparar_perguntas_competencia.py:77`
- **BO sem pergunta**. Em todas as disputas abertas, conte `not ps` e peça `d.pode_fechar(perguntas=ps)` ou `relatorios_disputa.classificar(d)`. Havendo pai, `dia_do_fato(d.chamado, fortes=True)` dá o dia quando a fonte responde. `app/chamados/models.py:2077`, `app/chamados/relatorios_disputa.py:11`, `app/chamados/juizes.py:2721`
- **BUG-PAR**. Agrupe metades complementares por disputa, data e sufixo de `instancia_marco`. Use `DecisaoPergunta.composta(p).validada_em`, `pergunta_viva(outra)` e `par_do_intervalo` para classificar possibilidade de plantio. `respostas_intervalo_recusadas_paridade()` cobre o U163 congelado e serve de medida complementar à frota. `app/chamados/models.py:5003`, `app/chamados/juizes.py:971`, `app/chamados/services/materializacao.py:137`, `app/chamados/services/materializacao.py:186`, `app/chamados/services/materializacao.py:313`
- **Zumbi**. Em todas as disputas abertas, use `d.pode_fechar(perguntas=ps)` e estratifique `becos.classificar(d)`. A instrumentação deve chamar o predicado diretamente, pois o comando do vigia chama `get_user_sistema` antes de classificar. `app/chamados/models.py:2077`, `app/chamados/services/becos.py:25`, `app/chamados/management/commands/fechar_becos_disputa.py:30`

## 17/12 03:15 · sessao 57c9454543f1 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir O179 e O314 na sombra | onde: app/docs/BACKLOG.md:1627 e :1794

A competência 09/2026 é exportada e guardada. A 10/2026 foi paga à mão, estava sem TXT na medição de 25/11 e saiu da guarda pela **GUARDA-10-B**. A sonda consulta a entrega por empresa. Estado atual em produção [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/docs/BACKLOG.md:2154`, `app/folha/export.py:668`.

| linha | ainda cabe? | prova | dinheiro | afetados | saída simples possível | destino |
|---|---|---|---|---|---|---|
| **O179** | sim | O R4 corrigiu o caso de **previsto zero**. Com previsto positivo e trabalhadas zero, `classificar_export` passa desse crivo e segue às demais travas. O fechamento escreve trabalhadas e previsto, o export lê o mensal, e a linha do espelho dá o realizado independente do total mensal. `app/folha/export.py:898`, `app/folha/export.py:1049`, `app/ponto/services/fechamento.py:1220`, `app/ponto/services/fechamento.py:1329`, `app/ponto/services/espelho.py:817` | Pode afetar o mensal. A competência exata da amostra original e o valor devido seguem [nao verificado]. `app/docs/BACKLOG.md:1627` | **sonda**. Histórico de 3 colabs, com batidas em 1–2 dias por pessoa. `app/docs/BACKLOG.md:1627` | Se o espelho tem horas e o cálculo atual devolve zero, apurar ESTRUTURA. Se a prova da jornada está incompleta, encaminhar a BATIDA. O previsto positivo, sozinho, não indica correção de cadastro. `app/docs/LEIS.md:124` | **obra** se confirmar perda no cálculo |
| **O180** | parte | **CASA-ESCALA-E4** corrigiu a leitura e a geração. A juíza descarta a geradora vencida e o gerador consulta a vigência antes de escrever. `fechar_vigencia` escreve `data_fim` e alcança células futuras. O estoque histórico pode conservar a geradora antiga. **O10-D-PERMUTA-RECIPROCA** divide `app/ponto/portas/celula.py`; são atos distintos. `app/docs/BACKLOG.md:1878`, `app/escala/alimentacao.py:281`, `app/colaboradores/services/vinculo.py:639`, `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:1033`, `app/docs/CORTES.md:597` | Potencial em grade e export. O R4 já protege o portão no caso medido de cadastro sem previsto. O impacto do estoque por competência é [nao verificado]. `app/folha/export.py:1049`, `app/docs/LEIS.md:95` | **sonda**. Histórico de 2.986 células em 102 colabs. `app/docs/BACKLOG.md:1628` | Lista por ID para o DP, com a vigência válida e a competência. A exceção de regeneração já existe. `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:137` | **cadastro** |
| **O293** | sim | **O292** acertou as parcelas em `medir`. `lavrar` ainda grava a soma sem as parcelas. Hoje `estado_da_porta` lê o snapshot para o veredito da tentativa. O somador lê as parcelas vivas. **PAR-PELO-TURNO** divide `app/folha/porta_export.py` pelo `medir`; a lacuna está no `lavrar`. `app/folha/porta_export.py:798`, `app/folha/porta_export.py:815`, `app/folha/porta_export.py:1410`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:290`, `app/docs/BACKLOG.md:3328` | Sem valor de rubrica. A soma atende à pergunta zero/positivo do portão. O defeito é na série. `app/folha/porta_export.py:789`, `app/folha/porta_export.py:1425` | **sonda** de carimbos e empresas-competência. Colabs e dias de dinheiro fora do universo da métrica. `app/folha/porta_export.py:815` | Gravar as duas parcelas e a identidade no detalhe pelo escritor atual. Aviso não recupera as parcelas históricas. `app/folha/porta_export.py:798`, `app/folha/porta_export.py:819` | **obra** |
| **O294** | parte | O vigia já compara o acervo escrito por `ExportacaoDominio.registrar` com o TXT montado do gravado e separa mudança de valor de mudança da porta. A atribuição de quem moveu o mensal histórico segue [nao verificado]. A trilha atual do recálculo exportado encaminha mudança à Pauta DP. `app/folha/models.py:184`, `app/folha/services/vigia_txt.py:120`, `app/folha/services/vigia_txt.py:207`, `app/ponto/services/fechamento.py:613` | **09 exportada e guardada**. A troca 0270→0243 é histórica. Valor atual e efeito no pagamento [nao verificado]. `app/docs/BACKLOG.md:1774`, `app/ponto/services/fechamento.py:39` | **sonda**. Histórico de 2 matrículas e 2 linhas; dias [nao verificado]. `app/docs/BACKLOG.md:1774` | Usar o DIFF e os IDs da trilha para Pauta DP se a divergência persistir. `app/folha/services/vigia_txt.py:132`, `app/ponto/services/fechamento.py:617` | **obra** de apuração, se persistir |
| **O314** | parte | No motor, ausência `DESCONTA` preserva o dia previsto. No mensal, o escritor também lê a grade lavrada para o denominador. A grade pode marcar `falta`, e a soma do previsto só inclui `trabalho` e `ausencia`. O TXT escreve a falta pelo 8792. Assim, a interseção cabe; uma segunda dedução no pagamento segue [nao verificado]. `app/ponto/services/fechamento.py:904`, `app/ponto/services/fechamento.py:1137`, `app/ponto/services/fechamento.py:1260`, `app/escala/utils.py:1335`, `app/ponto/services/dia_pago.py:422`, `app/folha/export.py:851` | **10 paga à mão, sem TXT na medição**. Separar efeito no previsto, incidência no 8792 e efeito no pagamento. `app/ponto/services/fechamento.py:46`, `app/folha/export.py:1176` | **sonda**. 28 mensais com falta eram o universo histórico, não a contagem da interseção. `app/docs/BACKLOG.md:1794` | Falta aprovada legítima segue como cadastro. Confirmada a dupla incidência no cálculo devido, corrigir a origem do cálculo. `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1794` | **obra** se confirmar o efeito |
| **O198** | não | A porta de ausência e a declaração do dia chamam o veto. Ele recusa jornada literalmente `False` e deixa `None` para cadastro. Censo e baixa em **O198**; **AUSENCIA-FALTA-SEM-JORNADA** confirmou a porta e fechou sem outra cura. `app/ponto/services/ausencia.py:629`, `app/ponto/services/declarar_dia.py:120`, `app/ponto/precedencia.py:529`, `app/ponto/precedencia.py:536`, `app/docs/CORTES.md:404`, `app/docs/BACKLOG.md:2194` | O passivo medido é da **09 exportada**. A falta aprovada alimenta o leitor do 8792. `app/docs/BACKLOG.md:1646`, `app/folha/export.py:851` | Histórico **4 colabs, 11 dias na 09**, dos quais 1 sem escala. **0 na 10**. `app/docs/BACKLOG.md:1646` | Veto com motivo já existe. Limbo e passivo vão ao cadastro. `app/ponto/precedencia.py:529` | **fechar** |
| **LASTRO-FOLGA-FORA-DO-CATALOGO** | parte | A porta atual valida o catálogo vivo antes de escrever. `faixa_de('folga')` ainda cai em `atestado`; `folga_compensatoria` e `feriado_folga` têm mapeamento. **EFEITO-NONE-UM-LEITOR** registra a divergência de leitores do legado. Autor da #5356 [nao verificado]. `app/ponto/services/ausencia.py:380`, `app/ponto/services/ausencia.py:666`, `app/ponto/precedencia.py:53`, `app/docs/BACKLOG.md:2089` | Tipo desconhecido pode suprimir o previsto no mensal e receber outra leitura no espelho. Competência da #5356 e efeito efetivo [nao verificado]. `app/ponto/services/fechamento.py:904`, `app/ponto/services/efeito_ausencia.py:52` | **sonda**. O anexo identifica 1 registro. `app/docs/BACKLOG.md:2109` | Confirmar a intenção do lançamento e encaminhar ao DP pelo catálogo. A validação de entrada já existe. `app/ponto/catalogo/ausencias.py:284`, `app/ponto/services/ausencia.py:380` | **cadastro** |
| **FURO-APURADO-FALSO-EM-20378-LINHAS** | parte | **RÉGUA-DO-PERÍODO** recompõe `datas_falta`, hoje colhida e passada à lavra. O instrumento O140 atual seleciona exclusivamente `NULL`, portanto não recarimba `False` incorreto. O leitor atual do portão consulta falta de apuração, por `NULL`. Leitor produtivo que distinga `False` de `True` [nao verificado]. **PAR-PELO-TURNO** compartilha o caminho de apuração e `app/folha/porta_export.py`; **COBPARC-FUROS-LEITOR-PARCIAL** declara `app/folha/causas.py`, sem dependência demonstrada para recarimbar. `app/docs/BACKLOG.md:1809`, `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:1114`, `app/ponto/services/dia_pago.py:605`, `app/ponto/services/dia_pago.py:684`, `app/folha/porta_export.py:486`, `app/docs/BACKLOG.md:929` | O campo é carimbo. O portão lê `NULL` em competência sem exportação. Efeito de `False`→`True` em dinheiro ou TXT [nao verificado]. `app/ponto/services/dia_pago.py:702`, `app/folha/porta_export.py:757` | **sonda**. 20.378 `False` históricos, dos quais 20.179 na 10. Quantos estavam errados [nao verificado]. `app/docs/BACKLOG.md:1819` | Aviso distingue `NULL` de `False`. Para divergência confirmada, o instrumento precisaria de contrato próprio para o carimbo já respondido. `app/ponto/services/dia_pago.py:662` | **obra** se a sonda confirmar resíduo e uso |
| **ESPURIA-E-O-QUE-E** | parte | A grade classifica sobras por ocorrência, o cartório grava e o leitor preserva o legado sem razão. A ação de dia sem trabalho já encaminha para HE por **DIA-SEM-TRABALHO-PORTA**. Entrada acesa por saída é mensurável na ata. **ESPURIA-TELA-RETRATADA-UM-JEITO** divide `app/templates/ponto/espelho.html`, com saldo no app em `app/api/views.py`; o censo independe da tela. **PAR** cruza a grade e o espelho. `app/escala/utils.py:1027`, `app/ponto/services/cartorio.py:739`, `app/ponto/services/cartorio.py:807`, `app/escala/services/leitor_celula.py:247`, `app/docs/BACKLOG.md:2257`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:3329` | Possível efeito em HE na **11**. Dono e valor por classe [nao verificado]. `app/templates/ponto/espelho.html:202`, `app/docs/BACKLOG.md:2107` | **sonda**. Histórico de 477 dias, 175 sem trabalho. Colabs [nao verificado]. `app/docs/BACKLOG.md:2107` | Ação de HE já existe. Para ata sem razão ou marca de tipo oposto, medir antes de definir correção. `app/ponto/services/cartorio.py:813`, `app/templates/ponto/espelho.html:202` | **obra** para resíduo provado |
| **C6-RELOGIO-BORDA** | parte | O `date.today()` descrito saiu. **E4a-1** abriu a injeção e **F5 v4 P3** corrigiu o dia local. Ainda há chamador sem instante, como `perguntas_vivas_de`. O veredito lê o ato composto e a janela. Arquivo em comum com as cinco obras [nao verificado]. `app/chamados/juizes.py:654`, `app/chamados/juizes.py:994`, `app/chamados/juizes.py:1634`, `app/chamados/juizes.py:1736`, `app/chamados/tests/test_e4a_relogio_injetado.py:26`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:30` | Direto na fila de perguntas. Efeito financeiro e competência afetada [nao verificado]. `app/chamados/juizes.py:1630` | **sonda** de chamadas e comportamento na borda | Injetar o instante onde o chamador já o tem, com selo da virada local. `app/chamados/juizes.py:654` | **obra** se houver divergência residual |
| **LASTRO-PARTE-2-FILA-OPUS** | parte | **LASTRO-2/3** passou a distinguir dispensa e isenção no lastro e a emitir evento de `batida_ausente` condicionalmente. `00:00` é texto verdadeiro; sobra o fallback para luz ausente. `dia_do_colab` e `diagnostico_escala` ainda rotulam qualquer lâmpada acesa como `bateu`, ao contrário do status. `V7/D1` [nao verificado]. **PAR** divide `app/ponto/turnos.py` pelo pareamento lido pelo vigia. `app/docs/BACKLOG.md:2061`, `app/docs/BACKLOG.md:2063`, `app/ponto/services/lastro.py:302`, `app/ponto/services/lastro.py:385`, `app/chamados/signals.py:195`, `app/ponto/services/dia_do_colab.py:38`, `app/ponto/services/diagnostico_escala.py:156`, `app/ponto/status_dia.py:182` | Direto em diagnóstico e fecho do chamado. Efeito financeiro [nao verificado]. `app/ponto/services/lastro.py:505` | **sonda**. O fecho da parte 3 registra zero sem evento na medição histórica. `app/docs/BACKLOG.md:2063` | Corrigir os dois leitores pelo significado da lâmpada que o lastro já lê. `app/ponto/services/lastro.py:385` | **obra** |
| **O168-FILA-OPUS** | parte | (1) Pai legado ainda pula o gate pela categoria. (2) CSF ainda lê com `ignorar_tranca=True`; trancada tem ato próprio. (3) B2/L-130 alinhou texto e instante. (4) Fix A ainda rejeita justificativa pendente ao fechar. (5) Auxiliar removido pela L-111. (6) Referência velha ainda no CORTES. (7) Registro do aval específico [nao verificado]. (8) JUIZES cita a regra, com registro próprio em `core/juizes.py`. **DESLIGADO-PORTA-DO-CHAMADO** divide `app/chamados/models.py` e a condição de resposta sem veredito. `app/chamados/models.py:727`, `app/ponto/supra_juiz.py:723`, `app/chamados/services/competencia_trancada.py:124`, `app/docs/LEIS.md:153`, `app/chamados/reconciliador.py:657`, `app/chamados/juizes.py:2847`, `app/docs/CORTES.md:532`, `app/docs/JUIZES.md:118`, `app/core/juizes.py:317`, `app/docs/BACKLOG.md:2344` | Escreve estado de chamado, pergunta e justificativa. Valor efetivamente movido [nao verificado]. `app/chamados/reconciliador.py:651`, `app/ponto/services/justificativa.py:363` | **sonda**. 4 pais retidos e 345 retratáveis eram universos históricos; 345 rejeições não estão demonstradas. `app/docs/BACKLOG.md:1616` | Atualizar a referência separadamente. Para o gate e Fix A, medir os candidatos antes de mexer no fecho. `app/docs/CORTES.md:532`, `app/chamados/reconciliador.py:657` | **espera DESLIGADO-PORTA-DO-CHAMADO** para o gate |
| **FERIADO-FILA-OPUS-FINAL** | parte | **FERIADO-SEM-LIMITE-DO-SUPRIMIDO** pousou no escritor da dobra e na conferência. Ainda há comando da 09 que chega à restauração antes do veto e falha de trilha da guarda que o caminho ordinário registra no logger e absorve. O RED histórico e os itens c11o 3/4/7 [nao verificado] além do relato da fila. **PAR** divide `app/ponto/motor_calculo_v2.py` e `app/folha/porta_export.py`. `app/docs/BACKLOG.md:2038`, `app/docs/BACKLOG.md:2138`, `app/ponto/services/fechamento.py:1202`, `app/ponto/services/fechamento.py:1551`, `app/ponto/services/fechamento.py:1675`, `app/ponto/management/commands/aplicar_09_he_intra.py:147`, `app/folha/porta_export.py:731`, `app/docs/BACKLOG.md:3328` | Guarda da 09 exportada; prova de reversão da 10/11; HE100 e intra na folha. Impacto residual em dinheiro [nao verificado]. `app/docs/BACKLOG.md:2038`, `app/ponto/services/fechamento.py:39` | **sonda** para sobreposição e trilhas registradas. Dívida de teste e reversão pede inspeção de código. `app/folha/tests/test_export_59a.py:90`, `app/ponto/services/fechamento.py:70` | Recusa na entrada, selo pela chamada real e prova de reversão no ensaio. `app/docs/BACKLOG.md:2038` | **obra** |
| **FERIADO-GUARDA-11** | sim | A lei **FERIADO-B-2811-2010** pede feriado do mensal a partir da 11 mesmo sob guarda. `_feriado_no_mensal` força o histórico para qualquer guardada, e o teste atual exige esse ramo numa 11 guardada sintética. O mensal escreve HE100 e o export lê pelo seletor. Arquivo comum obrigatório com as cinco obras [nao verificado]. `app/docs/BACKLOG.md:2039`, `app/ponto/services/fechamento.py:1192`, `app/folha/export.py:388`, `app/folha/export.py:1145`, `app/folha/tests/test_export_59a.py:112` | Pode mudar rubrica de competência **exportada e guardada** a partir da 11. A única guarda declarada é da 09. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1875` | **0 colabs / 0 dias pela configuração atual**. `app/ponto/services/fechamento.py:39` | Corrigir seletor e selo antes de cadastrar a segunda guarda. `app/docs/BACKLOG.md:2039` | **obra** |
| **RAIZ-DA-DISPUTA-FILA** | parte | K9 já avisa depois do ato se a célula não foi relavrada; a prévia ainda carece do aviso. (a) reversão antiga já recusa. (b/e) dois predicados com mesmo escritor de FK, decisão de 13/12 sem obra. (c) contador de chamados existe; o escritor de perguntas não devolve total. (d) tela e escrita têm guardas reais em pontos distintos. Dependência do aviso/contador com as cinco obras [nao verificado]. `app/ponto/services/declarar_dia.py:126`, `app/ponto/services/declarar_dia.py:191`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:532`, `app/chamados/rejuncao.py:130`, `app/chamados/services/fio.py:1235`, `app/chamados/reconciliador.py:1671`, `app/chamados/services/fio.py:380`, `app/chamados/services/validacao.py:769` | Folga pode mudar a escala em aberta. K9 cerca a relavra onde há entrega ou holerite publicado. Efeito financeiro de (d) [nao verificado]. `app/escala/folgas.py:278`, `app/folha/export.py:709` | **sonda**. Histórico de 4 dias em (b/e), 394 perguntas cobertas e 204 por medir em (d). IDs históricos [nao verificado]. `app/docs/BACKLOG.md:858` | Aviso K9 na prévia e contador no ato de rejunção. Medir (d) antes de abrir outra cura. `app/docs/BACKLOG.md:858` | **cadastro** para o aviso; **obra** para o contador |
| **V3-AUTORIDADE2-DIVERGE** | parte | Há dois números comparáveis hoje. O resultado cru do motor e o mensal podem divergir porque o escritor promove HE100 da folga-feriado depois do cálculo. O cartão lê o mensal. A identidade do leitor histórico `autoridade2_h` segue [nao verificado]. **PAR** divide `app/ponto/motor_calculo_v2.py`. `app/docs/BACKLOG.md:2074`, `app/ponto/services/espelho.py:1017`, `app/ponto/motor_calculo_v2.py:349`, `app/ponto/services/fechamento.py:1192`, `app/relatorios/cartao_pela_celula.py:84`, `app/docs/BACKLOG.md:3327` | HE100 da **10**, paga à mão na referência. Os dois totais por lote não provam diferença no pagamento. `app/docs/RELATO-ARQUIVO.md:48654`, `app/ponto/services/fechamento.py:46` | **sonda**. P5/P6 são dois lotes, com pessoas e dias históricos [nao verificado]. `app/docs/BACKLOG.md:2074` | Medir se a promoção explica a diferença atual e identificar o leitor antes de alterar o motor. `app/ponto/services/fechamento.py:1195`, `app/ponto/services/dia_pago.py:139` | **espera PAR-PELO-TURNO** para mudança no motor |

### Sonda única

Script para `bin/sonda_leitura.sh --sombra <arquivo.py>`. Entrego em texto porque o wrapper prepara permissões e grava trilha. Execução e resultados [nao verificado]. Em O179 adotei 09 e 10 para localizar os três IDs sem presumir a competência original. Em O294 a trilha retorna candidatos por ID, e em RAIZ a comparação usa as guardas de leitura sem executar a validação. `bin/sonda_leitura.sh:56`, `bin/sonda_leitura.sh:157`, `bin/sonda_leitura.sh:246`, `app/docs/BACKLOG.md:1627`, `app/docs/BACKLOG.md:1774`, `app/chamados/services/validacao.py:704`.

```python
import ast
import json
import logging
import traceback
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime, time, timedelta, timezone as utc
from pathlib import Path

from django.db import connection, transaction
from django.db.models import F, Q
from django.utils import timezone
from django_tenants.utils import schema_context

ANO = 2026
AGORA = timezone.now()
HOJE = timezone.localtime(AGORA).date()


def mensal(mes):
    from ponto.models import FechamentoMensal

    return FechamentoMensal.objects.filter(mes=mes, ano=ANO).select_related(
        'colaborador__empresa'
    )


def janela(colab, mes):
    from ponto.janelas import janela_fechamento

    return janela_fechamento(mes, ANO, colab.empresa)


def empresas(mes):
    from colaboradores.models import Empresa

    ids = mensal(mes).values('colaborador__empresa_id')
    return Empresa.objects.filter(pk__in=ids).order_by('pk')


def fim_da_janela(colab, dia):
    from ponto.services.fechamento import competencia_do_fato

    return competencia_do_fato(colab, dia)


def grupo(empresa_id, mes, ano=ANO):
    from folha.export import competencia_entregue

    entregue = bool(empresa_id and competencia_entregue(empresa_id, mes, ano))
    return f'{ano}-{mes:02d}/emp{empresa_id}/' + (
        'exportada' if entregue else 'sem_txt_vigente'
    )


def dias_e_colabs(chaves):
    return {'dias_colab': len(chaves), 'colabs': len({cid for cid, _ in chaves})}


def celulas_da_competencia(mes):
    from escala.models import CelulaDia

    for emp in empresas(mes):
        from ponto.janelas import janela_fechamento

        ini, fim = janela_fechamento(mes, ANO, emp)
        yield from CelulaDia.objects.filter(
            colaborador__empresa=emp, data__range=(ini, fim)
        ).select_related('colaborador__empresa').iterator(chunk_size=500)


def o179():
    from escala.utils import m

[truncado em 20000 de 52158 caracteres]

## 17/12 03:14 · sessao d1d8e28f149b · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: verde 340 sem banco | proximo: Code roda o recorte ORM e o opus verifica os mutantes | onde: app/chamados/models.py:3742

O escritor do silêncio agora inclui `ato_texto=lida.resposta_colab`, com o texto lido no corte. A linha já trazia a pergunta, o ato, o instante, o autor e o motivo. Conferi o lote, os dois leitores, o `registrar` e a chave da linha. O RED chamou `executar_desligamento` e reproduziu o `KeyError` na base. Com a cura, a muda e a respondida viva encerram, a validada conserva seu estado e o silêncio legado preserva o texto de espaços. `chamados/models.py:3734,3885,5036,5120,5286,5372` · `chamados/tests/test_os6_relogio_memoria.py:196`

| Teste ou grupo | Causa | Produto ou teste | Arquivo e linha da cura | [nao verificado]
|---|---|---|---|
| Desligamento, rollback, C7, A27, E4b/C12, E4c e O261 | O silêncio chegava ao carimbo sem a chave que a leitura exige. | Produto | `chamados/models.py:3742` |
| `test_aceite_aplica_live_e_cria_chamado` | O aceite registra o push em `on_commit`. O `TestCase` observava o mock sem executar a fila. O teste agora verifica que o push fica pendente e sai uma vez, para o colaborador e o chamado certos. `colaboradores/services/vinculo.py:440` | Teste | `colaboradores/tests/test_escala_aceite.py:98` |
| `test_imediato_registra_uma_vez_e_avisa_depois_do_commit` e censo do painel | A URL nomeada resolve para `/vincular/<id>/painel/`. O push do desligamento é um novo usuário dessa rota. O teste agora confere o destino exato e o censo exige o novo chamador. `colaboradores/urls.py:12` · `colaboradores/services/desligamento.py:277` | Teste | `colaboradores/tests/test_desligamento_liquida_fio.py:53` · `colaboradores/tests/test_ui_vinculo_mostra_calendario.py:391` |
| `test_sanidade_ve_as_travas_do_HEAD` | Disputa e pergunta passaram a receber `select_for_update` em variáveis de queryset na própria `trava_na_ordem`. O resolvedor agora segue essas atribuições e o selo exige as quatro travas reais. `chamados/models.py:3298,3309,3325,3332` | Teste | `chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:87,160` |
| E1 v15g e fila v2.2 | O v15g buscava a quebra de linha antiga antes de `order_by`. A fila v2.2 já tinha na base o dublê da consulta à cascata e passou. `chamados/models.py:3330` | Teste | `chamados/tests/test_e1_v15g.py:233` · `chamados/tests/test_e1_fila_v2_2_trava.py:128` |
| Colisão D2, E4 Expand e C45 | Os dublês precisavam da via de desligamento, da exclusão do lote ou da releitura do dono sob trava. `chamados/models.py:2796,3822` · `chamados/services/disputa_emissao.py:1746` · `chamados/juizes.py:2004` | Teste | `chamados/tests/test_carimbo_colisao_d2_sem_banco.py:49` · `chamados/tests/test_e4_expand.py:64,199,345,412` · `chamados/tests/test_saida_noturna_c45_sem_banco.py:311,340` |
| Catálogo e juiz de via | O catálogo ganhou `desligamento`. O juiz encerra a conversa por essa via sem absolver o fato. `chamados/models.py:3136` · `chamados/juizes.py:774` | Teste | `chamados/tests/test_via_resolucao.py:11` · `chamados/tests/test_juiz_via.py:38` |
| Lista sem relógio | As três entradas já tinham congelamento reconhecido pelo selo. `colaboradores/tests/test_desligar_guards.py:13` · `colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96` · `colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139` | Teste | `core/tests/testes_sem_relogio.txt:215` |
| Ponto C48 e R10, fora do recorte A | O dublê compartilhado do Resolver precisava da via usada pela correção e do estado da cascata lido pelo fecho. `chamados/services/acoes_disputa.py:328` · `chamados/models.py:2189` | Teste | `ponto/tests/test_resolver_f1a.py:109,518` |

Usei dois arquivos fora da lista. `test_os6_relogio_memoria.py` fornece a infraestrutura para executar a porta real sem banco. `test_resolver_f1a.py` contém o dublê compartilhado que quebrou na varredura de ponto. `chamados/tests/test_os6_relogio_memoria.py:196` · `ponto/tests/test_resolver_f1a.py:62,109,510`

**Mutantes executados em memória**

| Arquivo e linha | Patch exato | Resultado observado |
|---|---|---|
| `chamados/models.py:3742` | Apagar `ato_texto=lida.resposta_colab, ` | O RED pela porta voltou a dar `KeyError: 'ato_texto'` em `chamados/models.py:5036`. |
| `chamados/models.py:3742` | Trocar `ato_texto=lida.resposta_colab` por `ato_texto=''` | O RED falhou porque a linha do legado perdeu `' \t'`. `chamados/tests/test_os6_relogio_memoria.py:269` |
| `chamados/models.py:3309` | Trocar `disputas_qs.select_for_update()` por `disputas_qs.all()` | O selo acusou a falta da trava de disputa. `chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:171` |
| `chamados/models.py:3332` | Trocar `perguntas_qs.select_for_update(of=('self',))` por `perguntas_qs.all()` | O selo acusou a falta da trava de pergunta. `chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:174` |

**[nao verificado]** O recorte ORM do anexo, incluindo persistência, rollback, concorrência, o push no `TestCase` e o mutante SQL `order_by('pk')` → `order_by('-pk')` da tabela de perguntas. Conferi a âncora do mutante no fonte. Também ficaram pendentes os testes dependentes de Django ou renderização, incluindo o retrato de folha e o caso de erro de banco em ponto. `colaboradores/tests/test_desligamento_liquida_fio.py:20,88` · `colaboradores/tests/test_escala_aceite.py:98` · `chamados/tests/test_e1_v15g.py:266` · `folha/tests/test_retrato_porta_pelo_motivo.py:232` · `ponto/tests/test_juiz_unico_eventos.py:453`

_3567 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
