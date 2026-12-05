# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 20:22** · publicado em **05/12/2026 20:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 20:22 · sessao eb7a12083e01 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: confirmar o cadastro dos vinculos 1444 e 737, encaminhar 65287 ao DP e usar o O66 como RED nas comps 11 e 12 | onde: app/escala/services/leitor_celula.py:389, app/chamados/services/passivo_validado.py:342  
leis lidas: L-002, L-020, L-021, L-061, L-088, L-092, L-094, L-099, L-113, L-117, L-121, L-130 (app/docs/LEIS.md:60, :71, :72, :95, :120, :125, :112, :122, :155, :138, :142, :151), PARADA itens 2 e 3 (CLAUDE.md:170 e :174), O66 e O317 (app/docs/BACKLOG.md:1521 e :1783).  
lei: Se o DP confirmar como corretas **as duas datas de desligamento e as duas vigências**, qual fato manda na **exigibilidade** dos 17 dias posteriores ao desligamento? L-002/L-061 mandam os leitores usarem a mesma autoridade, L-020 rege a reescrita da célula, L-021 rege a vigência do vínculo e L-099 separa estrutura de dado. Elas não escolhem qual dos dois cadastros prevalece nesse conflito. O corte E1 resolve a vigência da geradora, e o O50 trata o evento de desligamento. A confirmação cadastral e as demais classes seguem pela fila. [app/docs/LEIS.md:60] [app/docs/LEIS.md:71] [app/docs/LEIS.md:95] [app/docs/LEIS.md:122] [app/escala/alimentacao.py:281] [app/docs/BACKLOG.md:1495] [CLAUDE.md:174]

Os valores abaixo vêm das seções do anexo raspado. A identidade do script com o `c68_ler/r.md` e a reprodução em produção ficam [nao verificado]. A leitura foi feita sem gravação. [nao verificado]

## 1. Classe A — ramo (b) nos dois vínculos

As seções `vinculo_alvo` e `dia_alvo_a` mostram os mesmos valores de cadastro em todas as datas de cada linha. As datas são de 2026. A referência ao dado é o anexo raspado, cuja reprodução fica [nao verificado].

| Empresa / colaborador | Dia → célula | `geradora` | `geradora_cobre` / `vinculo_do_dia` | Admissão / demissão | `tipo_dia_leitor` |
|---|---|---|---|---|---|
| 2 / 970 | 21/11 → 147016, 23/11 → 147018, 25/11 → 147020, 27/11 → 147022, 29/11 → 147024, 01/12 → 147026, 03/12 → 147028 | 1444, ativa, início 20/10, fim `null`, vigência declarada | `true` / 1444 | 05/10 / 18/10 | `fora_vinculo` |
| 4 / 510 | 23/11 → 158198, 24/11 → 158199, 25/11 → 158200, 26/11 → 158201, 27/11 → 158202, 30/11 → 158205, 01/12 → 158206, 02/12 → 158207, 03/12 → 158208, 04/12 → 158209 | 737, ativa, início 22/05, fim `null`, vigência declarada | `true` / 737 | 27/04 / 06/02 | `fora_vinculo` |

Nos 17 dias, `identidade_confere=true`, `vinculo_alvo_cobre=true`, `trabalha=true`, `celula_no_leitor=null`, a ata tem 0 minutos realizados e 4/4 marcos apagados, e a célula está lavrada como `furo` com `FURO_SEM_COBRANCA`. Em todos, **o dia é posterior à demissão registrada**. A condição `_cur > _dem` em `grade_da_celula` toma o ramo `fora_vinculo` antes de publicar a célula ou sua ata. A tarefa lê esse resultado e retorna sem instâncias. Isso confirma **(b)**. O juiz de vínculo, por sua vez, devolve a geradora dentro da vigência dela. [Anexo `dia_alvo_a`, reprodução nao verificada] [app/escala/services/leitor_celula.py:365] [app/escala/services/leitor_celula.py:385] [app/escala/alimentacao.py:281] [app/chamados/services/tarefa_do_dia.py:224]

## 2. Classe B — pergunta 65287

Em `o317_dry`, para 354, empresa 2, célula 148396, dia 01/12/2026, motivo `intervalo_saida`, saiu `elegivel_ao_lote_dry=false`, `classe_vigia=slot_nao_derivavel`, `slot=PLANTIO_SEM_TS`, `tipo_slot=null` e `slot_hora_do_ato={derivavel:false,tipo:"S"}`. A anuência é `true`, a pergunta está validada e carimbada via `declaracao`, e `fato_no_espelho=false`. K6 foi consultado, retornou `[12,2026,false]` e `k6_veto=null`. O marco `int_ida` aparece apagado como `validada_sem_efeito`. [Anexo `o317_dry` e `celula_furo_sem_canal`, reprodução nao verificada] [app/chamados/services/materializacao.py:807] [app/chamados/services/tarefa_do_dia.py:182]

**O O317 não cura esse caso.** O juiz devolve `PLANTIO_SEM_TS` quando há resposta vigente e o derivador não obtém timestamp. O vigia converte esse resultado em `slot_nao_derivavel`. `reparar` encontra a classe em `FORA_DO_ESCOPO`, soma a exclusão e faz `continue` antes de montar o grupo ou chamar o plantio. O dry mostra `alvo=1`, `com_registro=0`, `plantada=0`, `fora_do_escopo={"slot_nao_derivavel":1}` e `competencias=[]`. A recusa específica dentro do derivador para 65287 fica [nao verificado]. [app/chamados/juizes.py:418] [app/chamados/services/vigia_carimbo.py:65] [app/chamados/services/passivo_validado.py:57] [app/chamados/services/passivo_validado.py:336]

## 3. Censo O66

`Universo` é o numerador classificado na sonda. O contador canônico seleciona células com veredito `furo` ou `cobrado` na janela de cada empresa e conta as que não têm rota publicada pela tarefa. As linhas por empresa trazem `universo_cobravel`. `total_canonico` e `universo_canonico` vêm nas linhas por competência. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:90] [nao verificado]

| Comp. | Empresa | Universo | A | B | OUTRA | `fecha` | Universo cobrável / canônico | `total_canonico` |
|---|---|---:|---:|---:|---:|---|---:|---:|
| 11 | 2 | 52 | 13 | 0 | 39 | `true` | 1.087 | |
| 11 | 3 | 5 | 0 | 0 | 5 | `true` | 244 | |
| 11 | 4 | 21 | 5 | 0 | 16 | `true` | 37 | |
| **11** | **Total** | **78** | **18** | **0** | **60** | **`true`** | **1.368** | **78** |
| 12 | 2 | 9 | 7 | 1 | 1 | `true` | 754 | |
| 12 | 3 | 0 | 0 | 0 | 0 | `true` | 105 | |
| 12 | 4 | 10 | 10 | 0 | 0 | `true` | 31 | |
| **12** | **Total** | **19** | **17** | **1** | **1** | **`true`** | **893** | **19** |

Fonte da tabela: anexo `conferencia_empresa`, `conferencia_competencia` e `fim` [nao verificado fora do anexo]. Nos dois meses, `sem_canal_fora_do_recorte=0`. A soma dos denominadores por empresa na 12 dá **890**, ante **893** no canônico. A origem dos três registros de diferença está [nao verificado]. Os numeradores fecham em **97 = 35 A + 1 B + 61 OUTRA**. Na comp. 11, os 18 A incluem, além de 970 e 510, a célula 135376 de 270, no próprio dia da demissão. [Anexo `conferencia_competencia`, `fim` e `celula_furo_sem_canal`, reprodução nao verificada]

**OUTRA por assinatura**, nas linhas `celula_furo_sem_canal` do anexo [nao verificado fora do anexo].

| `tarefa_razao` | `origem` | `veredito` | `protestos` | Comp. 11 emp. 2 / 3 / 4 | Comp. 12 emp. 2 / 3 / 4 |
|---|---|---|---|---:|---:|
| `fora_vinculo` | `gerada` | `furo` | `FURO_COM_COBRANCA_MORTA` | 16 / 4 / 10 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `cobrado` | `[]` | 5 / 1 / 0 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PARCIAL` | 0 / 0 / 6 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PARCIAL`, `BATIDA_ORFA_FORA_TOLERANCIA` | 1 / 0 / 0 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PRE_ADOCAO` | 16 / 0 / 0 | 0 / 0 / 0 |
| `""` | `gerada` | `furo` | `FURO_PARCIAL` | 1 / 0 / 0 | 0 / 0 / 0 |
| `""` | `gerada` | `cobrado` | `[]` | 0 / 0 / 0 | 1 / 0 / 0 |

O parcial com razão vazia na 11 é **133670**, com `fio=nao_sei`, pergunta 51727 em `passivo_sem_linha` e `fim` aceso. O parcial com órfã é **140949**. Os seis parciais `fora_vinculo` da empresa 4 são de 510 e têm **282 a 306 minutos realizados** na ata. Todos os grupos da tabela têm `rota=null`. [Anexo `celula_furo_sem_canal`, reprodução nao verificada]

**Controle 154650:** `no_numerador=true`, emp. 2, comp. 12, colaborador 719, `cobrado`, dois marcos acesos, zero apagados, 722 minutos realizados, `protestos=[]`, `rota=null` e residual `43312 → cobrar`. A inclusão é compatível com o código: o contador lê o veredito `cobrado` e a ausência de rota, mesmo com as lâmpadas acesas. O residual `cobrar` por si só não publica rota. A causa da permanência do veredito está [nao verificado]. [Anexo `controle_154650` e `celula_furo_sem_canal`, reprodução nao verificada] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:96] [app/chamados/services/tarefa_do_dia.py:832]

## 4. Exportação e guarda

**Nenhum dos seis pares** `(2,11)`, `(3,11)`, `(4,11)`, `(2,12)`, `(3,12)`, `(4,12)` tem exportação vigente ou linha na guarda. Em todos, `exportacao_id=null`, `exportacao_vigente=false` e `linha_guarda=false`. O juiz K6 lê exportação vigente por empresa e competência. Na cópia, a única chave do cadastro `GUARDA_COMPETENCIA` é `(9,2026)`. [Anexo `exportacao_guarda`, reprodução nao verificada] [app/folha/export.py:661] [app/ponto/services/fechamento.py:38]

## 5. Portas existentes e risco de dinheiro

- **A — cadastro confirmado pelo DP, depois a porta correspondente.** Se houver erro de vigência ou escala, o ato é pela porta de vínculo, seguido de `regenerar_celulas_vinculo` no trecho corrigido, com **`!`** pela PARADA item 2. Encerrar 1444 e 737 nas demissões atuais produziria `data_fim < data_inicio`, que a guarda de vigência recusa. Se a demissão do colaborador for o dado errado, é esse cadastro que precisa de correção humana. A sonda não estabelece a data correta, a situação contratual ou eventual recontratação [nao verificado]. O sítio de uma eventual cura estrutural é `grade_da_celula:389`, usando a autoridade cuja precedência esteja estabelecida. O teste existente já exige o corte pós-demissão com geradora presente. Mudar esse resultado para os 17 dias mantendo os dois cadastros exige resolver a pergunta de lei acima. **Risco:** a regeneração pode mover `trabalha`, `escala_geradora`, `dna` e sua trilha, relavrar a célula e recalcular `DiaPago` e `FechamentoMensal`, com exposição em `minutos_previstos`, `dias_previstos`, `horas_falta`, `minutos_realizados`, horas trabalhadas, noturno, HE e DSR/banco. Delta por pessoa, campo e competência [nao verificado]. [app/colaboradores/services/vinculo.py:551] [app/colaboradores/services/vinculo.py:858] [app/colaboradores/services/vinculo.py:991] [app/ponto/portas/celula.py:112] [app/ponto/portas/celula.py:297] [app/ponto/portas/celula.py:468] [app/escala/tests/test_grade_alimentada.py:44] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [CLAUDE.md:170] [nao verificado]
- **B — Pauta DP do dia e do marco, pela porta `pautas.services.escrever`.** O corte do O317 já dá ao DP o caso sem slot derivável. Cabe ao Code montar esse encaminhamento pela porta existente, sem regra nova nem `!` de vínculo. A porta grava a pauta e sua trilha, sem efeito financeiro direto. A eventual regularização do fato, quando houver slot admissível, passa pela materialização oficial e por `registrar_batida`, podendo mover timestamp/tipo da batida, vínculo à pergunta, carimbo de materialização, ata, minutos realizados, horas trabalhadas, noturno, HE, intrajornada, atraso e saída antecipada. Esses deltas estão [nao verificado]. A Pauta DP entrega o caso ao dono. Para sair do O66, ainda é preciso que a porta da tarefa publique rota ou que o veredito saia do universo do contador. [app/docs/BACKLOG.md:1783] [app/pautas/services.py:176] [app/chamados/services/passivo_validado.py:67] [app/chamados/services/materializacao.py:1629] [app/chamados/services/materializacao.py:1688] [app/ponto/registro_batida.py:197] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [app/chamados/services/furo_sem_canal.py:96]
- **OUTRA — a assinatura aponta a próxima porta, e a cura individual ainda está [nao verificado].** Para 133670, há porta de backfill para `passivo_sem_linha`, que registra a decisão na sequência pela `DecisaoPergunta.registrar`. O resultado desse ato para 51727 está [nao verificado]. Para os casos `fora_vinculo`, o dia da demissão, os dias pré-admissão e os dias pós-demissão precisam de seus fatos conferidos antes de qualquer `!` cadastral. `FURO_PRE_ADOCAO` tem tratamento escrito de triagem humana. Para 154650, a porta existente para conferir e, se couber, relavrar o veredito é `cartorio.julgar_celula`, sujeita ao teto do turno. Essas portas podem mover decisões, ata, veredito e protestos. Se o ato materializar batida ou corrigir cadastro, pode alcançar os campos de fechamento acima. O anexo não demonstra uma cura única nem um delta financeiro para OUTRA [nao verificado]. [app/chamados/management/commands/backfill_fio_morto_e4b.py:101] [app/chamados/management/commands/backfill_fio_morto_e4b.py:227] [app/escala/services/leitor_celula.py:385] [app/ponto/supra_juiz.py:326] [app/ponto/services/cartorio.py:2082] [CLAUDE.md:170]

O RED é o próprio `furo_sem_canal.medir`, com a linha de base **78/1.368 na 11** e **19/893 na 12**, e alvo **zero** nos pares do aval. A sonda mede essa linha de base. A contagem depois da cura e o DIFF financeiro estão [nao verificado]. [app/chamados/services/furo_sem_canal.py:44] [app/chamados/services/furo_sem_canal.py:105] [app/docs/PROMPTS.md:3550]

## 05/12 20:13 · sessao d9e029115b72 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o RED Django do 36424 e conferir a recusa S128 | onde: app/ponto/tests/test_o_outbox_celula.py:934, app/chamados/models.py:449  
leis lidas: LEI-AKITA em `CLAUDE.md:8` e `:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `:151`, RED-CERTO em `app/docs/PROMPTS.md:3224` e O168 em `app/docs/CORTES.md:522`.

**Placar corrigido.** O comando importa `COBRANCA_ORFA_REGENERACAO` do juiz e conta cada cobrança órfã a partir do motivo devolvido. A guarda permanece no juiz. O teste de escala está byte a byte igual ao de `6621b90a6`. Em memória, os dois selos falharam na base, passaram com a alteração e voltaram a falhar com o mutante que retira a nomeação pública. `app/ponto/supra_juiz.py:592`, `app/ponto/supra_juiz.py:628`, `app/ponto/management/commands/supra_juiz.py:74`, `app/ponto/management/commands/supra_juiz.py:232`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:190`.

**Achado no 36424.** A variante de col246, célula 136215, usa uma pergunta de saída sem resposta, ancorada no chamado, e exige que o painel mostre `cobrar`. Em memória, o CSF devolveu `[]` e o S128 recusou com `pergunta_viva_na_competencia_aberta` porque a pergunta continuava viva e faltava um destino legítimo para reata. O teste Django ficou marcado como RED e mostra a trilha de recusa se a baixa falhar. A execução Django e o mutante que remove a tentativa de CSF nessa variante ficam [nao verificado]. `app/ponto/tests/test_o_outbox_celula.py:934`, `app/ponto/tests/test_o_outbox_celula.py:952`, `app/ponto/tests/test_o_outbox_celula.py:964`, `app/chamados/models.py:417`, `app/chamados/models.py:449`.

**60 testes sem banco passaram.** Os mutantes abaixo foram exercitados em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:13`, `app/ponto/tests/test_os6_turno_aberto_saida.py:97`.

| Mutante | Resultado observado |
|---|---|
| Apagar a linha de órfãs do placar ou contar uma por dia | A asserção que espera duas órfãs recebeu, respectivamente, motivo ausente ou contagem `1`. `app/ponto/tests/test_e4b_c5_sem_banco.py:610` |
| Voltar a excluir respostas de dia trancado ou acordar só o dia da pergunta | A guarda do pai liberou dois casos protegidos. Na sonda do escritor de eventos, só `02/12` foi acordado, com `03/12` ausente. A devolução Django fica [nao verificado]. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:60`, `app/chamados/models.py:3818`, `app/ponto/tests/test_e4b_c12_conversa.py:197` |
| Fechar antes de persistir, incluir legada fora da fila, retirar o veto admin ou aceitar ID ou carimbo alheio | As asserções detectaram fechamento antes da lavra, inclusão indevida na fila ou autorização indevida do juiz. `app/ponto/tests/test_e4b_c5_sem_banco.py:489`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1114`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1164`, `app/ponto/supra_juiz.py:568`, `app/ponto/supra_juiz.py:737` |
| Liberar sem célula ou lavra, com veredito ou via inválidos, código desconhecido, marco pendente, conversa sem veredito, dia de hoje, turno aberto ou orfandade | As asserções detectaram a perda do motivo esperado ou uma tentativa indevida de retratação. `app/ponto/supra_juiz.py:601`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426`, `app/ponto/tests/test_e4b_c5_sem_banco.py:589` |

A mensagem para o encadeamento está fora do índice, com `OBRA:` e `LEI-AKITA` usando `Single Writer Principle`. O HEAD segue em `8465a741d`. `app/msg_c24c.txt:1`, `app/docs/GLOSSARIO.md:12`.

## 05/12 20:13 · sessao 591327c12267 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: vermelho | proximo: reconciliar os dublês e medir o SQL do calendário por origem | onde: app/ponto/tests/test_razao_sobra_fechamento.py:79  
leis lidas: LEI-AKITA e zonas invioláveis (`CLAUDE.md:8`, `CLAUDE.md:118`), L-085, L-087, L-095, L-113 e guarda (`app/docs/LEIS.md:117`, `:119`, `:113`, `:155`, `:156`), sobras, aberto publicado e ESPELHO-ONLINE (`app/docs/CORTES.md:658`, `:659`, `:662`), C8 (`PLANO_PISCADA.md:10`).

Dos **42 blocos**, 39 são de testes sem banco de `ponto`, um é da contagem de asserts de `chamados`, um é do Ruff e um é do teto do calendário. A foto `32e6c9ab` é filha de `3072d895d` e só acrescenta `app/msg_c32.txt`. Os 39 blocos de `ponto` foram reproduzidos localmente em memória. Os 18 casos que também existem na main, 17 do Juiz Único e um do Resolver, passaram na cópia da main. Vermelho igual na main ou causa de ambiente da pista para os 42 blocos [nao verificado]. `app/docs/RELATO.md:154` na main `f0df50f71`, `bin/suite.sh:607`, `app/msg_c32.txt:1`, `app/ponto/tests/test_juiz_unico_eventos.py:87`, `app/ponto/tests/test_resolver_passa_na_frente.py:438`.

## 17 ERROR

1. **9 · `tuple/list.select_related` — integração da obra.** O dublê compartilhado devolve uma sequência em `app/ponto/tests/test_razao_sobra_fechamento.py:79`. O escritor já recebia um QuerySet com `select_related('escala_geradora')` na main, em `app/ponto/services/fechamento.py:768`. A incompatibilidade já existia na recomposição `02a6a983c` e o conflito de `fechamento.py` preservou a consulta em `3072d895d`, linha 812. **Cura:** devolver no dublê um QuerySet em memória, com `select_related` e as mesmas células. Cobre os quatro mensais nas linhas 129, 142, 150 e 165, os três C15N em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:169`, `:180`, `:211`, o veto sem foto em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:511` e a trilha de reversão em `app/ponto/tests/test_reverter_exportada_sem_banco.py:316`.

2. **3 · `_proteger_fechamento_por_evento` — integração da obra no conflito de `registro_batida.py`.** A proteção existe em `app/ponto/registro_batida.py:231` e a chamada está na linha 242. A extração do C15N omite a função e o extrator remove decoradores. **Cura:** carregar a proteção real com `contextmanager`, alimentar os dias julgados pela fronteira de `dias_do_salvamento` e usar o mesmo dublê de travas do grupo de publicação abaixo. Os três casos passaram com essa montagem em memória, inclusive o que exige uma publicação em novembro e outra em dezembro. `app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:98`, `:194`, `:203`, `:241`, `:243`, `app/ponto/turnos.py:3139`.

3. **4 · `ImportError: batidas_apuraveis` — dublê da obra.** Os quatro casos C11 substituem `ponto.turnos` por um objeto que só fornece `intervalos_do_turno`. A main já exigia `batidas_apuraveis` no adaptador, e a função existe na c32. **Cura:** fazer os quatro casos compartilharem um dublê de módulo que exponha a função real de apuração em memória. O conflito listado em `turnos.py` coincide com o módulo substituído pelo teste. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:603`, `:623`, `:648`, `:831`, `app/ponto/adaptador_motor.py:28`, `app/ponto/turnos.py:2908`.

4. **1 · `_carregar_dias_das_batidas` — integração da obra no conflito de `turnos.py`.** O C11 extrai só `CargaDaJanela` e ainda espera o filtro de data antes do pareamento. A c32 conserva a delegação da main ao carregador histórico e recorta a resposta depois do julgamento. **Cura:** executar a classe com o carregador real e dublar suas consultas. O selo deve cobrar uma leitura de marcas, o recorte da resposta e as duas atas, gravada e montada. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:114`, `:127`, `:134`, `:144`, `app/ponto/turnos.py:3010`, `:3085`, `:3210`, `:3224`, `app/r.md:20`.

## 25 FAIL

5. **4 · C15N sem publicação — integração da obra no conflito de `fechamento.py`.** O `setUp` procura o antigo `_recalcular_abertas_por_evento` e deixa de carregar `_colaborador_do_evento_travado`. O callback falha antes do escritor e a proteção existente registra a falha. **Cura:** carregar o context manager real com os dublês de Empresa e Colaborador já montados e aplicar a cura do QuerySet do grupo 1. Os quatro passaram com esses dois ajustes em memória. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:64`, `:74`, `:259`, `:282`, `:303`, `:312`, `app/ponto/services/fechamento.py:2145`, `:2165`, `:2203`.

6. **14 · Juiz Único com zero chamadas — integração da obra nos conflitos de `registro_batida.py` e `fechamento.py`.** O teste executa o callback, mas o `setUp` antigo deixa sem dublê a consulta de Colaborador e a trava de Empresa exigidas por `serializar=True`. **Cura:** montar essas fronteiras como no selo E5, verificar a ordem Empresa → Colaborador e conferir os argumentos do escritor sem perder as asserções de dias, competências e quantidade. Os 14 passaram com essa montagem em memória. A exceção interna exata na pista [nao verificado]. `app/ponto/registro_batida.py:248`, `:418`, `app/ponto/services/fechamento.py:2145`, `:2210`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:163`, `:183`, `app/ponto/tests/test_juiz_unico_eventos.py:90`, `:118`, `:160`, `:328`, `:366`, `:407`, `:414`, `:435`, `:490`, `:523`, `:758`, `:766`, `:779`, `:793`, `:810`, `:823`, `:985`, `:995`.

7. **3 · Juiz Único com `motivo_exportada` a mais — contrato de teste desatualizado pelo conflito de `fechamento.py`.** O escritor é chamado e a c32 encaminha o motivo nos caminhos pós-commit e no mesmo atomic. **Cura:** conferir literalmente os motivos `teste` e `revogar HE` nas expectativas, preservando os dois retries, o registro de zero processados e o recálculo com relavra dentro do ato. `app/ponto/tests/test_juiz_unico_eventos.py:610`, `:621`, `:632`, `app/ponto/services/fechamento.py:2125`, `:2156`, `app/docs/LEIS.md:155`.

8. **1 · Resolver após meia-noite — dublê desatualizado pelo conflito de `registro_batida.py`.** O dublê rejeita `serializar=True` antes de anotar os dias. A proteção existente captura o `TypeError`, reproduzido localmente. **Cura:** aceitar e verificar `serializar` na assinatura do dublê, mantendo os dois conjuntos de dias já cobrados pelo teste. `app/ponto/tests/test_resolver_passa_na_frente.py:458`, `:471`, `app/ponto/registro_batida.py:231`, `:248`.

9. **1 · Ruff F401 — resíduo direto do conflito de `fechamento.py`.** O import ficou sem uso local quando saiu o cálculo antigo da margem, mas `registro_batida.py` ainda importa o alias para agrupar lavras de célula. **Cura:** fazer o consumidor importar `MARGEM_BATIDAS_APURACAO` diretamente de `ponto.janelas`, retirar o alias de `fechamento.py` e limpar as injeções correspondentes nos dublês. Remover só o import quebra o consumidor. `app/core/tests/test_contract_esmeril.py:24`, `app/ponto/services/fechamento.py:17`, `app/ponto/registro_batida.py:42`, `:44`, `app/ponto/janelas.py:9`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:97`, `app/ponto/tests/test_razao_sobra_fechamento.py:98`.

10. **1 · Chamados, 88 contra 86 — efeito direto do conflito em `test_e3_c8b_sem_banco.py`.** A contagem AST dá 86 na main e no pai da c32, 88 na c32. Os dois asserts novos cobrem o PK da batida sem turno e o retorno do juiz com as atas fornecidas. **Cura:** registrar 88 e documentar as duas provas na entrada do contrato, preservando os asserts. `app/chamados/tests/test_e3_c8b_sem_banco.py:550`, `:569`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:18`, `:22`, `:37`, `:89`.

11. **1 · Calendário, 59 consultas para teto 55 — regressão provável nos conflitos de `calendario.py` e `turnos.py`.** Para batida sem foto, o calendário abre a grade viva. O juiz recebe as atas gravadas e depois as montadas. A carga compartilha as batidas, mas cada passagem volta a consultar células e vínculos históricos. São quatro consultas candidatas. A atribuição exata das quatro e o A/B na mesma pista [nao verificado]. A última árvore com o mesmo código da base registrou inteira verde. **Cura:** compartilhar na `CargaDaJanela` o lote histórico de células e vínculos, cobrindo o envelope e as geradoras das duas atas, e manter os dois julgamentos em memória com teto 55. `app/colaboradores/services/calendario.py:447`, `app/escala/services/leitor_celula.py:258`, `app/escala/utils.py:1696`, `:2029`, `app/ponto/turnos.py:3020`, `:3063`, `:3071`, `:3219`, `app/core/tests/test_selo_performance.py:257`, `:345`, `:413`, `app/docs/RELATO.md:67`, `PLANO_PISCADA.md:10`.

Os quatro conflitos restantes são `test_espelho_app_fonte_e_geometria.py`, `e3_lu3_apoio.py`, `test_e5_evento_mantem_o_gravado.py` e `test_os6_turno_aberto_saida.py`. Vínculo causal com algum dos 42 blocos [nao verificado]. O E5 fornece a montagem de referência para validar a ordem das travas. `app/r.md:6`, `:7`, `:12`, `:13`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:163`.

## 05/12 20:12 · sessao d49cf9f1ef77 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: rodar a sonda de leitura | onde: app/escala/services/leitor_celula.py:389, app/chamados/services/passivo_validado.py:381
leis lidas: L-001, L-002, L-003, L-007, L-021, L-061, L-099, L-117, L-130 e L-113. `app/docs/LEIS.md:59–65`, `:72`, `:95`, `:122`, `:138`, `:151`, `:155–156`.

### 1. Classe A — origem e porta

**O juiz de cobertura é `vinculo_cobre_a_data(ec, dia)`**. Ele exige início até o dia, fim inclusivo quando declarado e vigência declarada. O juiz de **qual vínculo responde pelo dia** é `vinculo_do_dia`. Com geradora nomeada, ele testa os limites de data dessa geradora e devolve `None` fora deles, sem escolher outro vínculo. Sem geradora, usa `vinculo_cobre_a_data` para eleger entre os candidatos. A sonda imprime as duas respostas, pois os dois caminhos têm predicados distintos. `app/core/juizes.py:1329–1338`, `app/escala/alimentacao.py:197–224`, `:281–298`.

| Caminho | O que lê |
|---|---|
| Geração e regeneração | `gerar_celulas_periodo` e `regenerar_celulas_vinculo` chamam `vinculo_cobre_a_data` antes de gerar para a data. `app/ponto/portas/celula.py:225–229`, `:284–297`, `:952–970`. |
| Cartório | Para vencer marcos e escolher o vínculo de emissão, consulta `escala_vigente`, que alimenta `vinculo_do_dia`. É esse também o caminho de `vinculo_do_emissor` usado no anexo. `app/ponto/services/cartorio.py:885–899`, `:1821–1849`, `app/ponto/services/furos_vetados.py:21–27`, `app/escala/servico_jornada.py:38–66`. |
| Leitor e tarefa | `grade_da_celula` deriva `fora_vinculo` de `data_admissao`, `data_demissao` e dos fatos na ata. Depois da demissão o corte é direto. No dia da demissão ou antes da admissão, depende da falta de fato. O ramo devolve o dia sem transportar a célula e a tarefa retorna sem instâncias. `app/escala/services/leitor_celula.py:365–398`, `app/chamados/services/tarefa_do_dia.py:224–229`, `:691–699`. |

O anexo dá vínculo **1444** ao emissor nos sete dias de 970 e **737** nos dez de 510, enquanto o leitor devolve `fora_vinculo`. Isso localiza o corte observado no leitor. As datas do cadastro, a geradora efetivamente gravada e a cobertura dos 17 dias pela geradora ficam **[nao verificado]**. O achado também deixa **[nao verificado]** se a célula nasceu fora da vigência ou sobreviveu a uma alteração posterior. `c67_sonda/r.md:10–11` (anexo fornecido), `app/ponto/services/furos_vetados.py:21–27`, `app/escala/services/leitor_celula.py:365–398`.

- **Se a geradora estiver fora da vigência**, E1 dá o dia a **CADASTRO**. A porta existente é a correção do vínculo seguida de `regenerar_celulas_vinculo`. A mudança de vigência já aciona a regeneração. Para célula passada, gerada, do próprio vínculo e sem sucessor nem lavra protegida, a porta desliga `trabalha` e refaz o DNA sem marcos. Se faltar vigência declarada, a porta recusa até o cadastro ser corrigido. É o ato `!` do Ronald nesta leitura. `app/escala/alimentacao.py:281–295`, `app/escala/signals.py:54–83`, `app/ponto/portas/celula.py:112–135`, `:147–162`, `:272–282`.
- **Se a geradora cobrir o dia e o juiz a devolver**, o corte está na regra de admissão e demissão de `grade_da_celula`. A origem da correção é o cadastro se as datas estiverem erradas, ou o próprio leitor se ele estiver suprimindo um dia devido com os dados corretos. Para um dia confirmado devido, a porta de emissão existente é `cartorio.julgar_celula`, sujeita ao horizonte e às demais guardas de emissão. A guarda que impediu a emissão em cada dia fica **[nao verificado]**. `CLAUDE.md:11–16`, `app/escala/services/leitor_celula.py:365–398`, `app/ponto/services/cartorio.py:1783–1814`, `:1818–1849`, `:2082–2119`.

### 2. Classe B — pergunta 65287

**O O317 é a porta candidata para o carimbo existente. A elegibilidade da 65287 fica [nao verificado].** O lote seleciona hora ou data-hora com `validada_em` na coluna. `sem_plantio_nenhum` entra no grupo do dry. `com_registro` sai como atendida. `plantio_fora_do_slot` e `slot_nao_derivavel` ficam fora do escopo. O carimbo de materialização e `parcial_so_lista` permitem essa triagem. `app/chamados/services/vigia_carimbo.py:65–79`, `:111–126`, `app/chamados/services/passivo_validado.py:55–65`, `:336–386`, `app/chamados/services/fabrica_da_celula.py:122–125`.

| Guarda | Veredito com o dado fornecido |
|---|---|
| Slot e lastro | O anexo vê `fato_no_espelho=false`, que é a leitura da lâmpada. Tipo de resposta, validação na coluna, slot derivável e eventual batida viva da pergunta em outro slot ficam **[nao verificado]**. O vigia consulta o juiz de materialização e o slot real. `c67_sonda/r.md:12` (anexo fornecido), `app/chamados/juizes.py:831–847`, `:1029–1049`, `app/chamados/services/vigia_carimbo.py:65–79`, `:113–120`. |
| Anuência | **Passa na leitura composta do anexo** (`respondida=true`). A guarda do ato exige instante e texto na leitura composta corrente. A sonda repete essa chamada sem o argumento `agora`, como faz a guarda. `c67_sonda/r.md:12` (anexo fornecido), `app/chamados/juizes.py:1713–1722`, `app/chamados/models.py:4922–4935`, `app/chamados/services/materializacao.py:1437–1446`. |
| K6 do intervalo | **Incide** sobre `intervalo_saida`. Barra por falta de `data_evento` ou por TXT vigente na competência do fato. Para o fato em 01/12 mostrado no anexo, a janela informada é a comp. 12 da emp2. O campo `data_evento` da pergunta e o resultado do K6 ficam **[nao verificado]**. A unidade consulta essa guarda antes dos ramos de materialização. `c67_sonda/r.md:12–14` (anexo fornecido), `app/chamados/services/materializacao.py:137`, `:807–847`, `:2039–2044`. |

`reparar(apply=False)` confirma entrada no lote e registra a competência e seu estado de exportação. A elegibilidade no dry deixa a execução da unidade, inclusive seu resultado de paridade e plantio, **[nao verificado]**. A sonda lê o slot, a anuência e o K6 pelas funções usadas pelo ato. `app/chamados/services/passivo_validado.py:372–386`, `:575–593`, `app/chamados/services/materializacao.py:1494–1507`, `:2039–2044`, `:2080–2121`.

### 3. Censo e sonda

O anexo mede **78 + 19 = 97** células sem canal no recorte, incluindo **154650/719** na comp. 12. A distribuição completa entre A, B e OUTRA fica **[nao verificado]**. Na cópia, as seis combinações de emp × comp 11/12 estão sem linha na `GUARDA_COMPETENCIA`. A exportação vigente de cada uma fica **[nao verificado]** e é consultada pelo K6. `c67_sonda/r.md:29–40` (anexo fornecido), `app/ponto/services/fechamento.py:38–52`, `:1748–1760`, `app/folha/export.py:661–699`.

A sonda observa em memória a porta real chamada por `medir`, preserva seu retorno e confere o numerador observado contra o canônico. Ela usa assinatura A para furo lavrado em dia de trabalho que a grade e a tarefa cortam como `fora_vinculo`. Usa B para `parcial_so_lista` com a instância `validada_sem_efeito`, pergunta validada e carimbada, e lâmpada sem efeito. `OUTRA` indica ausência dessas assinaturas completas. No dry do O317, o recorte por PK restringe as linhas entregues pelo classificador real. `app/chamados/services/furo_sem_canal.py:82–122`, `app/escala/services/leitor_celula.py:385–398`, `app/chamados/services/tarefa_do_dia.py:182–189`, `:224–229`, `app/ponto/services/cartorio.py:417–448`, `app/chamados/services/passivo_validado.py:336–386`.

Sintaxe e fluxo conferidos em memória com dublês. A execução com Django e dados reais pelo envelope da c67 fica **[nao verificado]**. `bin/codex_pergunta.sh:872–884`, `bin/sonda_leitura.sh:232–241`.

```python
from collections import Counter
from unittest.mock import patch
import json
import logging

from django.db import connection
from django.utils import timezone

from chamados.juizes import _slot_esperado, fato_do_marco_no_espelho, pergunta_respondida
from chamados.models import DecisaoPergunta, PerguntaDisputa
from chamados.services import materializacao, passivo_validado
from chamados.services import tarefa_do_dia as servico_tarefa
from chamados.services.furo_sem_canal import CHAVE, VEREDITOS_QUE_COBRAM, medir
from chamados.services.vigia_carimbo import classificar
from colaboradores.models import Colaborador
from escala.alimentacao import tem_vigencia_declarada, vinculo_cobre_a_data, vinculos_dos_dias
from escala.models import CelulaDia, EscalaColaborador
from escala.services.leitor_celula import grade_da_celula
from folha.export import competencia_entregue
from ponto.services.cartorio import parcial_so_lista
from ponto.services.fechamento import GUARDA_COMPETENCIA
from ponto.services.lastro import marcos_apagados


ANO = 2026
EMPRESAS = (2, 3, 4)
BASE = {11: (52, 5, 21), 12: (9, 0, 10)}
ALVOS = {
    (2, 970, 1444): (147016, 147018, 147020, 147022, 147024, 147026, 147028),
    (4, 510, 737): (158198, 158199, 158200, 158201, 158202,
                    158205, 158206, 158207, 158208, 158209),
}


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def dados_do_vinculo(ec):
    if ec is None:
        return None
    return dict(vinculo=ec.pk, colaborador=ec.colaborador_id, inicio=ec.data_inicio,
                fim=ec.data_fim, ativa=ec.ativa, vigencia_declarada=tem_vigencia_declarada(ec))


def leitura_celula(cel, dono):
    col, dia = cel.colaborador, cel.data
    grade = grade_da_celula(col, dia, dia, celulas={dia: cel})["dias"][0]
    geradora = cel.escala_geradora
    ata = cel.ata or {}
    return dict(
        colaborador=col.pk, empresa=col.empresa_id, celula=cel.pk, data=dia,
        admissao=col.data_admissao, demissao=col.data_demissao,
        origem=cel.origem, trabalha=cel.trabalha, veredito=cel.veredito,
        via_lavra=cel.veredito_via, protestos=cel.protestos or [],
        n_apagados=len(marcos_apagados(cel)), n_celulas_ata=ata.get("n_celulas"),
        n_missing_ata=ata.get("n_missing"), minutos_realizados_ata=ata.get("minutos_realizados"),
        geradora=dados_do_vinculo(geradora),
        geradora_cobre=None if geradora is None else vinculo_cobre_a_data(geradora, dia),
        vinculo_do_dia=getattr(dono, "pk", None),
        tipo_dia_leitor=grade["tipo_dia"], celula_no_leitor=grade.get("celula_id"),
    )


def alvos_a():
    vinculos = EscalaColaborador.objects.in_bulk(v for _, _, v in ALVOS)
    celulas = CelulaDia.objects.select_related(
        "colaborador__empresa", "escala_geradora",
    ).in_bulk(pk for ids in ALVOS.values() for pk in ids)
    donos = vinculos_dos_dias((c.colaborador_id, c.data) for c in celulas.values())
    for (empresa, colaborador, vinculo), ids in ALVOS.items():
        ec = vinculos.get(vinculo)
        emitir("vinculo_alvo", empresa=empresa, colaborador=colaborador,
               vinculo=vinculo, cadastro=dados_do_vinculo(ec))
        for pk in ids:
            cel = celulas.get(pk)
            if cel is None:
                emitir("dia_alvo_a", celula=pk, encontrada=False, vinculo_alvo=vinculo)
                continue
            emitir(
                "dia_alvo_a", encontrada=True, vinculo_alvo=vinculo,
                vinculo_alvo_cobre=None if ec is None else vinculo_cobre_a_data(ec, cel.data),
                identidade_confere=(cel.colaborador_id, cel.colaborador.empresa_id)
                == (colaborador, empresa),
                **leitura_celula(cel, donos[(cel.colaborador_id, cel.data)]),
            )


def dados_da_pergunta(p):
    ato = DecisaoPergunta.composta(p)
    return dict(
        pergunta=p.pk, celula_da_pergunta=p.celula_id, motivo=p.motivo, via=ato.via_resolucao,
        validada=ato.validada_em is not None, validada_coluna=p.validada_em is not None,
        carimbada=ato.materializada_em is not None, anuencia=pergunta_respondida(ato),
        fato_no_espelho=fato_do_marco_no_espelho(p),
    )


def alvo_o317(hoje):
    p = PerguntaDisputa.objects.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").filter(pk=65287).first()
    if p is None:
        emitir("o317_dry", pergunta=65287, encontrada=False)
        return
    col = p.disputa.colaborador
    classes = []

    def somente_65287(empresas=None):
        recorte = None if p.celula_id is None else (p.celula_id,)
        for linha in classificar(empresas, celulas=recorte):
            if linha[0].pk == p.pk:
                classes.append(linha[1])
                yield linha

    # app/chamados/services/passivo_validado.py:336,381. Recorte do iterador real por PK.
    with patch.object(passivo_validado, "classificar", somente_65287):
        dry = passivo_validado.reparar(empresas=(col.empresa_id,), apply=False, hoje=hoje)

    slot = _slot_esperado(p)
    barra = materializacao._k6_que_barra(col, (p,))
    slot_do_ato = None
    if p.tipo_resposta == "hora":
        ts, tipo = materializacao._ts_tipo_do_plantio(p.disputa, p, [], pendencia=[])
        slot_do_ato = dict(derivavel=ts is not None, tipo=tipo)
    emitir(
        "o317_dry", encontrada=True, empresa=col.empresa_id, colaborador=col.pk,
        tipo_resposta=p.tipo_resposta, data_evento=p.data_evento,
        classe_vigia=next(iter(classes), None), slot=slot.motivo, tipo_slot=slot.tipo,
        slot_hora_do_ato=slot_do_ato, k6_consulta=materializacao.k6_consulta_a_pergunta(p),
        k6_fato=materializacao.competencia_do_fato(p, col.empresa),
        k6_veto=barra[0] if barra else None,
        elegivel_ao_lote_dry=dry["alvo"] == 1 and bool(dry["competencias"]),
        **{k: dry[k] for k in ("apply", "universo", "com_registro", "alvo",
                               "fora_do_escopo", "competencias", "plantada")},
        **dados_da_pergunta(p),
    )


def medir_com_tarefas(mes, agora):
    lidas, sem_rota = set(), {}
    porta_real = servico_tarefa.porta_da_tarefa

    def observar(tarefa):
        porta = porta_real(tarefa)
        par = (tarefa["colaborador_id"], tarefa["dia_do_turno"])
        if par in lidas:
            raise RuntimeError("O66 repetiu colaborador-dia.")
        lidas.add(par)
        if not (porta or {}).get("rota"):
            sem_rota[par] = tarefa
        return porta

    # app/chamados/services/furo_sem_canal.py:82,98,105. A funcao real conserva a resposta.
    with patch.object(servico_tarefa, "porta_da_tarefa", observar):
        oficial = medir(mes, ANO, agora=agora)
    if (len(lidas), len(sem_rota)) != (oficial.get("universo", 0), oficial["total"]):
        raise RuntimeError("A captura divergiu do contador canonico.")
    return lidas, sem_rota, oficial


def censo(mes, agora):
    lidas, sem_rota, oficial = medir_com_tarefas(mes, agora)
    empresa_de = dict(Colaborador.objects.filter(pk__in={cid for cid, _ in lidas})
                      .values_list("pk", "empresa_id"))
    universo_cobravel = Counter(empresa_de[cid] for cid, _ in lidas)
    tarefas = {par: t for par, t in sem_rota.items() if empresa_de[par[0]] in EMPRESAS}
    celulas = {}
    if tarefas:
        datas = [dia for _, dia in tarefas]
        celulas = {
            (c.colaborador_id, c.data): c
            for c in CelulaDia.objects.select_related("colaborador__empresa", "escala_geradora")
            .filter(colaborador_id__in={cid for cid, _ in tarefas},
                    data__range=(min(datas), max(datas)), veredito__in=VEREDITOS_QUE_COBRAM)
            if (c.colaborador_id, c.data) in tarefas
        }
    if celulas.keys() != tarefas.keys():
        raise RuntimeError("O66 sem CelulaDia correspondente para todo o recorte.")

    perguntas = PerguntaDisputa.objects.select_related("celula").prefetch_related("decisoes").in_bulk({
        i["pergunta_id"] for t in tarefas.values() for i in t["instancias"]
        if i["pergunta_id"] is not None and i["razao"] == "validada_sem_efeito"
    })
    donos = vinculos_dos_dias(celulas)
    classes = {eid: Counter(A=0, B=0, OUTRA=0) for eid in EMPRESAS}
    for par, cel in sorted(celulas.items(), key=lambda item: item[1].pk):
        t = tarefas[par]
        dados = leitura_celula(cel, donos[par])
        parcial = parcial_so_lista(cel.colaborador_id, cel.data, cel.ata, cel.julgada_em, agora)
        ps = [
            dados_da_pergunta(perguntas[i["pergunta_id"]])
            for i in t["instancias"]
            if i["razao"] == "validada_sem_efeito" and i["pergunta_id"] in perguntas
        ]
        if (dados["trabalha"] is True and "FURO_SEM_COBRANCA" in dados["protestos"]
                and dados["tipo_dia_leitor"] == t["razao"] == "fora_vinculo"
                and not t["instancias"]):
            classe = "A"
        elif parcial and any(p["validada"] and p["carimbada"] and p["fato_no_espelho"] is False
                             for p in ps):
            classe = "B"
        else:
            classe = "OUTRA"
        classes[dados["empresa"]][classe] += 1
        emitir(
            CHAVE, ano=ANO, competencia=mes, classe=classe, rota=None,
            tarefa_razao=t["razao"], celula_na_tarefa=t["celula_id"], fio=t["fio"],
            nao_sei=t["nao_sei"], verbos=t["verbos"], parcial_so_lista=parcial,
            instancias=[(i["instancia"], i["lampada"], i["pergunta_id"], i["razao"])
                        for i in t["instancias"]],
            perguntas_sem_efeito=ps, **dados,
        )

    por_empresa = Counter(empresa_de[cid] for cid, _ in tarefas)
    for empresa, esperado in zip(EMPRESAS, BASE[mes]):
        universo = por_empresa[empresa]
        n = sum(classes[empresa].values())
        emitir("conferencia_empresa", empresa=empresa, ano=ANO, competencia=mes,
               universo_cobravel=universo_cobravel[empresa], universo=universo,
               classificados=n, classes=classes[empresa], anexo=esperado, fecha=n == universo)
    n = sum(sum(c.values()) for c in classes.values())
    emitir("conferencia_competencia", ano=ANO, competencia=mes,
           universo=len(tarefas), classificados=n, fecha=n == len(tarefas),
           anexo=sum(BASE[mes]), total_canonico=oficial["total"],
           universo_canonico=oficial.get("universo", 0),
           sem_canal_fora_do_recorte=oficial["total"] - len(tarefas))
    if mes == 12:
        emitir("controle_154650", competencia=mes, celula=154650, colaborador=719,
               no_numerador=any(c.pk == 154650 for c in celulas.values()))
    return len(tarefas), n


if connection.schema_name != "juliani" or not connection.get_autocommit():
    raise RuntimeError("A sonda requer schema juliani em autocommit.")

logging.disable(logging.CRITICAL)
agora = timezone.now()
hoje = timezone.localdate(agora)
emitir("borda", ano=ANO, agora=timezone.localtime(agora), hoje=hoje)
alvos_a()
alvo_o317(hoje)
totais = [censo(mes, agora) for mes in BASE]

for mes in BASE:
    for empresa in EMPRESAS:
        registro = competencia_entregue(empresa, mes, ANO, registro=True)
        emitir("exportacao_guarda", empresa=empresa, ano=ANO, competencia=mes,
               exportacao_vigente=registro is not None, exportacao_id=getattr(registro, "pk", None),
               linha_guarda=(mes, ANO) in GUARDA_COMPETENCIA)

universo = sum(u for u, _ in totais)
classificados = sum(n for _, n in totais)
emitir("fim", universo=universo, classificados=classificados,
       fecha=classificados == universo, anexo=sum(sum(base) for base in BASE.values()))
```

## 05/12 20:12 · sessao 64cb777a829f · - · - · origem=Ronald (tmux)

Confirmei 25 blocos ligados à recomposição. Os 17 testes de `JuizUnicoEventosTest` e o caso noturno do Resolver passaram na cópia da main. Na c32, os mesmos 18 reproduziram as falhas do anexo. `app/ponto/tests/test_juiz_unico_eventos.py:86`, `app/ponto/tests/test_resolver_passa_na_frente.py:438`

| Blocos | Origem e correção mínima |
|---|---|
| 3 erros c15n de batida | O extrator do teste omite `_proteger_fechamento_por_evento`, presente no módulo real. Carregar o context manager real e alimentar os dias de jornada na fronteira `dias_do_salvamento`. Com esses ajustes e os dois abaixo, os três passaram em memória. Conflito `registro_batida.py`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:78`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:98`, `app/ponto/registro_batida.py:230`, `app/ponto/turnos.py:3146` |
| 4 falhas c15n de publicação | O extrator procura o helper anterior e deixa o callback sem `_colaborador_do_evento_travado`. Carregar o context manager real expõe o segundo erro compartilhado, `.select_related` em uma tupla. Alimentar ambos na fixture fez os quatro passarem em memória. Conflito `fechamento.py`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:69`, `app/ponto/services/fechamento.py:2145`, `app/ponto/services/fechamento.py:2203`, `app/ponto/tests/test_razao_sobra_fechamento.py:79` |
| 14 falhas de Juiz Único sem escrita | O teste roda o callback, mas seu dublê não cobre a releitura e as travas de Empresa e Colaborador exigidas pelo evento serializado. Fornecer essas fronteiras e verificar os novos kwargs preservou todas as expectativas originais de dias, competências e número de chamadas nos 14 testes em memória. Conflitos `registro_batida.py` e `fechamento.py`. `app/ponto/tests/test_juiz_unico_eventos.py:90`, `app/ponto/tests/test_juiz_unico_eventos.py:810`, `app/ponto/registro_batida.py:248`, `app/ponto/services/fechamento.py:2203` |
| 3 falhas de Juiz Único por kwargs | O escritor recebe `motivo_exportada` para a trilha. Atualizar as expectativas específicas de repetição, zero processados e revogação no mesmo atomic. Conflito `fechamento.py`. `app/ponto/services/fechamento.py:2125`, `app/ponto/services/fechamento.py:2156`, `app/ponto/tests/test_juiz_unico_eventos.py:610`, `app/ponto/tests/test_juiz_unico_eventos.py:621`, `app/ponto/tests/test_juiz_unico_eventos.py:632`, `app/docs/LEIS.md:155` |
| 1 falha do Resolver | O dublê não aceita `serializar`, e a proteção existente captura o `TypeError` antes do corpo do dublê. Aceitar e verificar a opção, preservando a asserção dos dias do turno. Conflito `registro_batida.py`. `app/ponto/tests/test_resolver_passa_na_frente.py:458`, `app/ponto/tests/test_resolver_passa_na_frente.py:471`, `app/ponto/registro_batida.py:230`, `app/ponto/registro_batida.py:248` |

Para o F401, importar `MARGEM_BATIDAS_APURACAO` diretamente de `ponto.janelas` no consumidor e remover o alias privado do fechamento. O alias ainda é consumido pelo registro. `app/ponto/janelas.py:9`, `app/ponto/registro_batida.py:42`, `app/ponto/services/fechamento.py:17`

## 05/12 20:11 · sessao 3bfda7c3307c · - · - · origem=Ronald (tmux)

- **Calendário, 1 FAIL, regressão provável na reaplicação de `calendario.py` e `turnos.py`.** O selo cobrou 59 consultas para teto 55 e mede contagem de SQL, com duração informativa. A grade viva entra para dias com batida sem foto e chama o mesmo juiz com as atas gravadas e com as montadas. Cada chamada reaproveita as batidas, mas consulta novamente as células e os vínculos históricos. Isso identifica quatro consultas candidatas. A atribuição das quatro consultas do recibo a esses pontos está [nao verificado]. A cura é carregar células e vínculos históricos uma vez na mesma `CargaDaJanela` e alimentar os dois julgamentos, preservando o instante, o envelope e as geradoras da célula. O teto segue 55 pelo C8. A inteira verde de `f668a038d`, em `app/docs/RELATO.md:156`, tinha o mesmo código do selo e da rota da base. `app/core/tests/test_selo_performance.py:257,340,409`, `app/colaboradores/services/calendario.py:439,452,454`, `app/escala/services/leitor_celula.py:258`, `app/escala/utils.py:1696,1702,2029`, `app/ponto/turnos.py:3020,3063,3071,3219`, `PLANO_PISCADA.md:10`.
- **Ruff, 1 FAIL, resíduo direto da reaplicação de `fechamento.py`.** A versão anterior da obra usava o alias no cálculo da margem do seu publicador por evento. A reaplicação trouxe o import e o deixou órfão ao preservar o publicador por dias da jornada. A cura mínima é retirar o alias que sobrou, preservando a chamada do envelope canônico. `1dd14a284:app/ponto/services/fechamento.py:2194`, `3072d895d:app/ponto/services/fechamento.py:17,839,2105`, `app/core/tests/test_contract_esmeril.py:24`.
- **Chamados, 1 FAIL, efeito direto da reaplicação de `test_e3_c8b_sem_banco.py`.** A mesma contagem AST do selo dá 86 na main, em `1dd14a284` e em `02a6a983c`, e 88 em `3072d895d` e na foto da pista. As duas asserções novas cobrem a batida sem turno e o retorno do julgamento da grade com as atas fornecidas. A correção mínima é registrar 88 e documentar as duas provas na entrada correspondente do contrato, que já registra aumentos intencionais. `app/chamados/tests/test_e3_c8b_sem_banco.py:550,569`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:18,22,31,37,89`.

## 05/12 20:10 · sessao cdcfe7199fcb · - · - · origem=Ronald (tmux)

A foto `32e6c9ab` é filha direta da c32 `3072d895d`, e a diferença entre elas só acrescenta `app/msg_c32.txt:1–6`.

- **9 erros de fechamento.** O dublê da obra devolve `tuple` ou `list` em `app/ponto/tests/test_razao_sobra_fechamento.py:79`. O escritor exige `.select_related('escala_geradora')` na c32 em `app/ponto/services/fechamento.py:810–812` e na main em `app/ponto/services/fechamento.py:767–768`. A obra pré-recomposição só iterava o retorno de `filter` (`1dd14a284`, `app/ponto/services/fechamento.py:793–795`). A incompatibilidade já existia em `02a6a983`, com o dublê na linha 79 e a consulta na linha 768. O conflito em `fechamento.py` conservou a consulta da main. A cura é fazer o `filter` do dublê devolver a interface de QuerySet com `select_related` e manter os mesmos dados e asserts. Os nove casos chegam pelo helper na linha 116, de quatro casos do próprio módulo nas linhas 129, 142, 150 e 165, três C15N em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:169,180,211`, o veto sem foto em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:511` e a trilha de reversão em `app/ponto/tests/test_reverter_exportada_sem_banco.py:316,329`.
- **4 erros do adaptador.** O dublê C11 substitui `ponto.turnos` por um objeto com `intervalos_do_turno`, em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:602,622,647,830`. A main já exigia `batidas_apuraveis` em `app/ponto/adaptador_motor.py:25–30`, preservado na recomposição e na c32, nas linhas 26–31 e 53–55. A definição existe na c32 em `app/ponto/turnos.py:2908–2931`, portanto o conflito listado em `turnos.py` apenas coincide com o nome do módulo ocultado pelo teste. A cura é expor a função real no dublê de módulo compartilhado pelos quatro casos, mantendo os asserts do adaptador, PDF e coletor.
- **1 erro da carga.** O teste C11 extrai só `CargaDaJanela` em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:114–134`, com expectativas de recorte das marcas antes do pareamento nas linhas 144–150. O conflito em `turnos.py` explica a mudança de contrato. A obra anterior recortava as marcas dentro da classe (`1dd14a284`, `app/ponto/turnos.py:3108–3155`), a main delega ao carregador histórico em `app/ponto/turnos.py:3185–3194`, e a c32 conserva a delegação em `app/ponto/turnos.py:3199–3216`. A função existe em `app/ponto/turnos.py:3010`. A cura é executar o helper real junto à classe, com as fronteiras ORM dubladas, e cobrar uma leitura de marcas, recorte da resposta após o julgamento e preservação das duas atas (`app/ponto/turnos.py:3020–3029,3063–3070,3085–3089,3219–3226`). A c32 já registra a pendência em `app/r.md:20`.

Os 14 erros decorrem da integração dos selos da obra com interfaces preservadas da main. Reexecução isolada da main e confirmação após cura [nao verificado].

## 05/12 20:10 · sessao c329d4b6191b · UI-RESCISAO · construtor · origem=Code

Corrigi os bloqueios 4–7. A publicação crua usa o mapa histórico por PK. A saída das 07h fica no dia do turno iniciado na véspera, inclusive quando retratada. O teste da porta agora mantém uma marca elegível e exige que só ela chegue ao pareador. [ponto/turnos.py:3009](/home/ronald/wt-codex-ui-rescisao-195157/app/ponto/turnos.py:3009) · [folha/tests/test_rescisao.py:703](/home/ronald/wt-codex-ui-rescisao-195157/app/folha/tests/test_rescisao.py:703) [nao verificado]

- O RED falhou por asserção na base `3c08f4f4a` e passou com a cura, em memória. O mutante que sobrescreve o mapa com `data_local(b.timestamp)` recolocou a saída no dia civil e fez a mesma asserção falhar nos dois subcasos. [Teste da virada](/home/ronald/wt-codex-ui-rescisao-195157/app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:102)
- O mutante que troca `batidas_apuraveis` por `Batida.objects` deixou a marca recusada chegar ao pareador. O teste falhou por asserção. [Teste da porta](/home/ronald/wt-codex-ui-rescisao-195157/app/folha/tests/test_rescisao.py:716) [nao verificado]
- Os três selos passaram em `unittest` sem Django, com 60 testes e **71 derivações**. O catálogo da DIA permaneceu intacto. [Medição em r.md](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:16) [nao verificado]

O relato e a mensagem com `LEI-AKITA` ficaram na cópia, com o índice intacto e o HEAD na base. Suite Django, ORM, PDF renderizado e certificação [nao verificado]. [r.md](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:1) · [msg_c1z2.txt](/home/ronald/wt-codex-ui-rescisao-195157/app/msg_c1z2.txt:9) [nao verificado]

## 05/12 20:03 · sessao 5af696001a0a · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: conferir a vigência dos 17 dias e a elegibilidade da pergunta 65287 | onde: app/escala/services/leitor_celula.py:385, app/chamados/services/vigia_carimbo.py:65  
leis lidas: L-002, L-007, L-021, L-061, L-099, L-113, L-117 e L-130 — `app/docs/LEIS.md:60`, `:65`, `:72`, `:95`, `:122`, `:138`, `:151`, `:155–156`.

### 1–2. O que a sonda confirma e onde o canal some

A cópia registra o despacho da c67_ler. A tabela original de hipóteses em `logs/BECO-FIO-FECHADO-CELULA-ABERTA/c67_ler/r.md` está indisponível na cópia, então seus rótulos exatos ficam **[nao verificado]**. A saída confirma **duas classes** pelos campos abaixo. `app/docs/RELATO.md:141`

| Colaborador | Campos decisivos na sonda | Causa e sítio |
|---|---|---|
| **970 · emp2** | Célula **147016**, padrão repetido nas 7. `caso`: `vinculo_confere=true`. `tarefa`: `razao=fora_vinculo`, `celula_da_tarefa=null`, `instancias=[]`, `porta=null`. `celula_e_emissao`: `trabalha=true`, vínculo **1444**, quatro marcos vencidos e apagados, `FURO_SEM_COBRANCA`, `motivos_a_perguntar=[]`, sem veto ou retenção. `vinculos` e `perguntas`: sem chamado, disputa ou pergunta do dia. | **Furo lavrado com dia fora do vínculo na leitura.** A grade devolve `fora_vinculo` antes de transportar a célula e os marcos. A tarefa retorna sem instâncias, e a fábrica pula os marcos desse dia. `app/escala/services/leitor_celula.py:365–398`, `app/chamados/services/tarefa_do_dia.py:224–229`, `app/chamados/services/declaracao_texto.py:101–116` |
| **510 · emp4** | Célula **158198**, padrão repetido nas 10. Mesmos valores em `caso`, `tarefa`, `vinculos` e `perguntas`. `celula_e_emissao`: vínculo **737**, `trabalha=true`, quatro marcos vencidos e apagados, `FURO_SEM_COBRANCA`, `motivos_a_perguntar=[]`, sem veto ou retenção. | **Mesma classe e mesmo sítio** de 970. O dado confirma o corte `fora_vinculo`. A data cadastral que o acionou, a vigência das geradoras e a condição que impediu a emissão automática em cada ato ficam **[nao verificado]**. `app/escala/services/leitor_celula.py:385–398`, `app/ponto/services/cartorio.py:1803–1849` |
| **354 · emp2** | Célula **148396**. `celula_e_emissao`: `FURO_PARCIAL`, `parcial_so_lista=true`, só **S 11:00** apagada. `pergunta` **65287**, `intervalo_saida`: respondida, validada e materializada via `declaracao`, `fato_no_espelho=false`, `viva_c6=false`, `elegivel_descarimbo=true`, `plano_reabrir_credor=null`. `tarefa`: `validada_sem_efeito`, ação `materializar` de `sistema`, âncora **42326** com verbo `cobrar`, `porta=null`. `disputa` **5527** aberta e `fio_vivo=true`, enquanto o `chamado` **42326** está vivo com `fio_vivo=false`. | **Validação carimbada sem efeito no marco, com ação de sistema sem rota publicada.** A fábrica para em `parcial_so_lista`. Na tarefa, com o chamado presente, a ação simbólica `materializacao` fica fora de `com_dono`, e o residual `cobrar` já sai pelo filtro vigente. A origem histórica da perda do efeito fica **[nao verificado]**. `app/chamados/services/fabrica_da_celula.py:122–125`, `app/chamados/services/tarefa_do_dia.py:182–189`, `:804–844` |

Na 148396, as perguntas **65230** e **65712** têm `fato_no_espelho=true`. O `retrato` gravado coincide com a leitura atual e aponta **04/12**. O furo investigado é de **01/12**, na saída de intervalo da **65287**. `app/chamados/juizes.py:1029–1049`, `app/folha/management/commands/lavrar_retrato_folha.py:63–79`

### 3. Portas existentes

- **970 e 510.** Nenhuma das portas listadas tem cura confirmada para o estado observado. Reabrir, descarimbar e materializar exigem uma pergunta. `perguntar_pela_celula` recebe zero motivos da leitura do dia. O emissor do cartório é a porta existente **se** o dia voltar a ser devido pelo cadastro e passar pelas guardas de emissão. Se a geradora estiver fora da vigência, a regra E1 já dá o dia a **CADASTRO**, com correção na origem e novo julgamento pelo cartório quando cabível. O anexo deixa a escolha entre esses caminhos **[nao verificado]**. `app/chamados/services/disputa_emissao.py:1949–1957`, `app/chamados/services/relavra_via.py:236–246`, `app/chamados/services/fabrica_da_celula.py:139–157`, `app/escala/alimentacao.py:281–295`, `app/ponto/services/cartorio.py:1821–1849`, `app/ponto/portas/celula.py:112–135`
- **354.** `reabrir_credor_de_pergunta_viva` para na pergunta respondida ou morta no C6. `desfazer_carimbo_sem_lastro` exige `viva_c6=true` depois do filtro de elegibilidade. `materializar_perguntas_validadas_da_disputa` seleciona `materializada_em=null`. A fábrica e a emissão respeitam `parcial_so_lista=true`. A entrada existente para uma validada **já carimbada** é o passivo **O317**, que chama a mesma unidade de materialização. Para a **65287**, a classe do vigia, o slot, a anuência e a passagem pelas guardas do ato ficam **[nao verificado]**. `app/chamados/services/disputa_emissao.py:1949–1957`, `app/chamados/services/relavra_via.py:236–246`, `app/chamados/services/materializacao.py:2286–2299`, `app/ponto/services/cartorio.py:1874–1887`, `app/chamados/services/vigia_carimbo.py:65–79`, `app/chamados/services/passivo_validado.py:55–65`, `:575–593`
- **Lei.** A sonda deixa **[nao verificado]** que seja necessário um corte novo. A célula soberana fornece a acusação, a L-099 manda resolver a divergência na origem, o juiz único decide vínculo e alcance, e o escritor único já existe para o plantio. Uma decisão de lei só fica pendente **se for exigido manter `furo` num dia confirmado como realmente fora do vínculo**. Nesse caso falta nomear quem recebe esse dia e por qual porta, pois a tarefa vigente encerra a exigibilidade em `fora_vinculo`. `app/docs/BACKLOG.md:1521`, `app/docs/LEIS.md:60`, `:65`, `:95`, `:122`, `:138`, `app/chamados/services/tarefa_do_dia.py:224–229`
- **Retrato.** `lavrar_retrato_folha` republica a leitura em `RetratoFolha`. Serve para refletir uma cura na origem. `app/folha/management/commands/lavrar_retrato_folha.py:63–79`

### 4. Contador `celula_furo_sem_canal`

Valores de `sem_rota` em `o66_competencia_corrente` e de `total` em `o66_canonico`, no anexo. A referência é **zero**. O código mede `furo` e `cobrado` pela rota publicada e registra `nao_sei` à parte. `app/chamados/services/furo_sem_canal.py:39–44`, `:82–119`

| Comp. | Recorte | `furo` sem rota | `cobrado` sem rota | Total / universo |
|---|---|---:|---:|---:|
| 11 | Empresa 2 | 47 | 5 | **52 / 1.087** |
| 11 | Empresa 3 | 4 | 1 | **5 / 244** |
| 11 | Empresa 4 | 21 | 0 | **21 / 37** |
| 11 | Canônico | 72 | 6 | **78 / 1.368** |
| 12 | Empresa 2 | 8 | 1 | **9 / 755** |
| 12 | Empresa 3 | 0 | 0 | **0 / 105** |
| 12 | Empresa 4 | 10 | 0 | **10 / 31** |
| 12 | Canônico | 18 | 1 | **19 / 894** |

Na comp. 11, a emp2 tem **52 `sem_rota` e 51 `ninguem`**. A diferença é o `furo` **133670/407**. Os recortes 2/3/4 somam **78/1.368** na 11 e **19/891** na 12. Em `conferencia_o66`, ambas têm `outras_empresas_ativas=[1]`, `totais_conferem=null` e nenhuma célula da amostra canônica ausente do recorte. `app/chamados/services/furo_sem_canal.py:62–89`, `:96–121`

**`red_comp12`** confirmou **18** pares do anexo, **7** de 970, **1** de 354 e **10** de 510. **Ausentes: 0. Novo: 1**, célula **154650**, colaborador **719**, emp2, `cobrado`. A causa desse caso novo e a extensão das duas classes aos casos da comp. 11 ficam **[nao verificado]**. `app/chamados/services/furo_sem_canal.py:105–122`

### 5. Risco de dinheiro e exportação

- **Emissão, pergunta e retrato** escrevem chamado, pergunta ou projeção. O risco financeiro entra quando uma resposta vira batida ou quando uma correção de vínculo dispara recálculo. O plantio de uma batida chama o fechamento por evento, que pode abranger os dias da jornada afetados. `app/ponto/services/cartorio.py:1846–1849`, `app/chamados/services/fabrica_da_celula.py:160–175`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`, `app/chamados/services/materializacao.py:1629–1638`, `app/ponto/registro_batida.py:181–218`, `app/ponto/portas/celula.py:495–510`
- **`DiaPago` e `FechamentoMensal`** podem mover horas trabalhadas, noturnas, extras, atraso, saída antecipada, falta, intrajornada, DSR, banco de horas e minutos previstos, realizados ou abonados. O diário também pode mudar `furo_apurado`. O mensal grava ainda `turnos_abertos`, `inconsistencias` e os carimbos de recálculo. No **TXT**, podem mudar a inclusão do colaborador, linhas ou quantidades de rubricas e datas de falta. A gravação do TXT tem porta própria. O delta destes casos fica **[nao verificado]**. `app/ponto/models.py:328–354`, `app/ponto/services/dia_pago.py:372–395`, `app/ponto/services/fechamento.py:1321–1368`, `app/folha/export.py:453–466`, `:819–850`, `app/folha/views.py:288–308`
- **`GUARDA_COMPETENCIA`** tem só **09/2026** na cópia. O anexo dá `trancada=false` para as seis combinações de empresa e competência. A exportação de **11/2026 e 12/2026 nas emps 2/3/4** fica **[nao verificado]**. Ela depende de TXT vigente pelo K6. Para a 65287, a unidade de materialização consulta K6 para o intervalo antes da escrita. O aval da O66 veda mexer no gravado de exportada, inclusive fora da lista da guarda. `app/ponto/services/fechamento.py:38–52`, `:1708–1728`, `:1748–1760`, `app/folha/export.py:661–679`, `app/chamados/services/materializacao.py:823–826`, `:2039–2044`, `app/docs/PROMPTS.md:3550`

## 05/12 20:02 · sessao 6f7cb1a9d5cb · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code conferir os selos de escala e o caso 36424 com pergunta viva ancorada | onde: app/escala/tests/test_cobranca_orfa_regeneracao.py:181, app/chamados/models.py:437  
leis lidas: E4B-CONTRATO-UNICO-0512-1930 no brief, LEI-AKITA em `CLAUDE.md:11` e `CLAUDE.md:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `app/docs/LEIS.md:151`, RED-CERTO em `app/docs/PROMPTS.md:3224` e O168 em `app/docs/CORTES.md:522`.

**Diff aplicado** [nao verificado]

- O168 voltou ao pai persistido, inclusive no contador. CSF, O168 e as portas de baixa da cobrança leem a união inteira de origem e destino. O lastro consulta essa lista também depois de uma relavra para `concorde`. O dry de premissa morta usa a mesma consulta do executor. `app/chamados/models.py:731`, `app/chamados/juizes.py:2792`, `app/ponto/supra_juiz.py:700`, `app/ponto/services/lastro.py:434`, `app/chamados/management/commands/reconciliar_chamados.py:89`, `app/chamados/reconciliador.py:1756`.
- O reconciliador consulta o juiz antes de despachar `forcar=True`. O cartório passa pelo escritor `CelulaDia.lavrar_veredito`, e a execução do CSF lê a lavra persistida. O diff de produção em `escala/` sobre `6621b90a6` contém apenas o repasse do kwarg. `app/chamados/reconciliador.py:1645`, `app/ponto/services/cartorio.py:1361`, `app/ponto/services/cartorio.py:1959`, `app/ponto/services/cartorio.py:1982`, `app/escala/models.py:1832`.
- Troquei `_retratar`, `_consulta_na_estampa` e `_lavra_da_cobranca` pelas APIs públicas nas portas da obra. O import de `_MAPA_VEREDITO` permanece pelo aval da c24b. `derivar_veredito` aplica precedência e lança `ValueError` para código desconhecido, enquanto o leitor da lavra procura um protesto reconhecido. O registro continua apontando para o juiz existente. `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/ponto/supra_juiz.py:708`, `app/chamados/reconciliador.py:1180`, `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:553`, `app/core/juizes.py:316`.
- Atualizei o JSON e gerei as linhas do Markdown. A mensagem para o encadeamento está em `app/msg_c24b.txt`, com `OBRA`, `LEI-AKITA`, `padrao=juiz unico / escritor unico` e a cobertura de `8d821f513`, cuja mensagem de recomposição carece de `OBRA:` e `LEI-AKITA`. `app/docs/CORTES.json:1403`, `app/docs/CORTES.md:175`, `app/docs/CORTES.md:522`, `bin/gerar_cortes.py:97`, `app/msg_c24b.txt:1`, `app/docs/GLOSSARIO.md:12`.

**Matriz RED**

| Caso e teste | Motivo do RED e mutante | [nao verificado]
|---|---|
| Col246, empresa 2, célula 136215, chamado 36424, dia 01/11/2026. Fixture com os quatro horários previstos, as quatro batidas e a janela de 21/10 a 20/11. `app/ponto/tests/test_o_outbox_celula.py:812`, `app/ponto/tests/test_o_outbox_celula.py:881`, `app/ponto/tests/test_e4b_c5_sem_banco.py:235`. | Sem a tentativa CSF no consumidor, o chamado permanece `em_analise` com premissa viva. O mutante que apaga essa tentativa falhou pela asserção esperada em memória. A integração que verifica uma transição e uma nota após reentrega ficou [nao verificado]. `app/chamados/reconciliador.py:1604`, `app/ponto/tests/test_e4b_c5_sem_banco.py:252`, `app/ponto/tests/test_o_outbox_celula.py:914`. |
| Pai pela origem e pelo destino, inclusive com tranca. Cobrança comum com destino local, nulo, morto, vivo de furo, pai ou fora do catálogo. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:13`. | Na c23, o gate recusa a cobrança comum com destino pai vivo ou de furo. Falharam pela asserção esperada os mutantes que alargam O168 e que passam a ler só origem ou só destino. Voltar a excluir dia trancado é o mutante proposto para o controle de tranca, [nao verificado]. `app/chamados/models.py:738`, `app/ponto/supra_juiz.py:673`. |
| Último marco aceso, relavra para `concorde` e conversa em outro dia. `app/ponto/tests/test_e4b_c5_sem_banco.py:260`, `app/ponto/tests/test_e4b_c12_conversa.py:103`. | Na c23, o lastro libera a tentativa quando a lavra deixa de ser CSF. Apagar a leitura da conversa nesse ramo falhou pela asserção esperada em memória. Integração com destino vivo fora do catálogo [nao verificado]. `app/ponto/services/lastro.py:204`, `app/ponto/services/lastro.py:442`, `app/ponto/tests/test_e4b_c12_conversa.py:107`. |
| Validação, materialização e meia-resposta no mesmo lote. Devolução após baixa do evento anterior. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:70`, `app/ponto/tests/test_e4b_c12_conversa.py:149`, `app/ponto/tests/test_e4b_c12_conversa.py:162`, `app/ponto/tests/test_e4b_c12_conversa.py:197`. | A c23 reutiliza a leitura anterior ao ato. Apagar a invalidação do memo reteve o ID antigo nas duas variantes em memória. O mutante que acorda só o dia da pergunta na devolução e as integrações ficaram [nao verificado]. `app/chamados/models.py:3828`, `app/chamados/models.py:3852`, `app/ponto/supra_juiz.py:694`. |
| Trabalho vira folga, com leitura antes do despacho e baixa só depois da persistência. Controles com e sem adesão, admin e legada fora da fila. `app/ponto/tests/test_e4b_c5_sem_banco.py:376`, `app/ponto/tests/test_e4b_c5_sem_banco.py:496`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1093`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1100`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1150`. | Na c23, o despacho chega antes da consulta. Remover a consulta anterior falhou pela asserção esperada. Para os controles, os mutantes propostos são fechar antes de persistir, retirar o veto admin, aceitar carimbo ou ID alheio e incluir a legada fora da fila. Execução desses mutantes [nao verificado]. `app/chamados/reconciliador.py:1645`, `app/ponto/supra_juiz.py:567`, `app/ponto/supra_juiz.py:734`, `app/ponto/services/cartorio.py:2220`. |
| Lavra ausente ou inválida, código desconhecido, marco pendente, hoje, turno aberto e orfandade. `app/ponto/tests/test_e4b_c5_sem_banco.py:425`, `app/ponto/tests/test_e4b_c5_sem_banco.py:452`, `app/ponto/tests/test_e4b_c5_sem_banco.py:600`, `app/ponto/tests/test_e4b_c5_sem_banco.py:609`. | Na c23, a janela booleana perde o motivo da espera. Trocar o motivo temporal por `turno_aberto` falhou pela asserção esperada. Remover a guarda de órfã fez o comando tentar três retratações em vez de uma. Os mutantes individuais das demais guardas ficaram [nao verificado]. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:615`, `app/ponto/supra_juiz.py:627`, `app/ponto/management/commands/supra_juiz.py:217`. |

**Quem mais lê.** Cartório e segunda passada em `app/ponto/services/cartorio.py:1026` e `:1193`. Outbox e premissa morta em `app/chamados/reconciliador.py:1683` e `:1780`. Comando CSF em `app/ponto/management/commands/supra_juiz.py:217`. Vigia e executor do lastro em `app/ponto/services/lastro.py:336` e `:434`. Entrada sincronizada, triagem e detectores em `app/ponto/services/entrada_sincronizada.py:29`, `app/ponto/services/triagem_batida.py:607`, `app/ponto/management/commands/detectar_ausencias.py:408` e `app/ponto/management/commands/detectar_intervalo_ausente.py:140`. Fechos por ausência, feriado, cobertura, BUG 115 e S141 em `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/feriado_reavaliar.py:50`, `app/ponto/services/cobertura.py:126` e `:326`, `app/ponto/management/commands/curar_residuo_bug115.py:157` e `app/ponto/management/commands/reconciliar_fantasmas.py:278`.

**Bloqueios da entrega**

1. O teste de escala foi restaurado byte a byte de `6621b90a6`. As duas asserções restauradas exigem `cobranca_orfa` e `COBRANCA_ORFA_REGENERACAO` no fonte do comando. A guarda agora mora no juiz e o comando agrega os motivos que recebe. O teste comportamental em `ponto/` passou em memória. `app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:190`, `app/ponto/supra_juiz.py:627`, `app/ponto/management/commands/supra_juiz.py:219`, `app/ponto/tests/test_e4b_c5_sem_banco.py:609`.
2. A fixture 36424 usa conversa vazia e simula a representação de turno aberto. O verbo `cobrar` no painel exige pergunta viva, e o S128 ainda pode recusar uma pergunta viva ancorada sem destino legítimo para reata. A baixa dessa variante do caso literal ficou [nao verificado]. `app/ponto/tests/test_o_outbox_celula.py:820`, `app/chamados/catalogo/natureza.py:43`, `app/chamados/catalogo/natureza.py:58`, `app/chamados/models.py:401`, `app/chamados/models.py:437`.

A execução local passou **107 testes sem banco**. A tentativa de importar a bateria de integração parou em `django.contrib` e `django.test` ausentes. A suíte de impacto, o RED integral contra `6621b90a6` e a certificação do Code e do Opus ficam [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12_conversa.py:6`, `app/ponto/tests/test_o_outbox_celula.py:10`.

## 05/12 20:00 · sessao b7ec59022e8e · UI-RESCISAO · construtor · origem=Code

**UI-RESCISAO c1z — `RESUMO: bloqueia 7`.** Recomposição parcial registrada hunk a hunk. A mensagem de commit está pronta para a porta e os dois arquivos de entrega estão fora do índice. [r.md](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:1) · [msg_c1z.txt](/home/ronald/wt-codex-ui-rescisao-195157/app/msg_c1z.txt:1) [nao verificado]

Três hunks já estavam absorvidos ou perderam o sítio na main. A publicação crua abriu dois sítios no selo da DIA, elevou a contagem de derivações de 71 para 72 e mostrou, em memória, uma saída atribuída ao dia civil quando o mapa histórico a dava à véspera. O teste de histórico vazio ainda espera uma chamada ao pareador que a DIA dispensa. [Hunks absorvidos](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:7) · [Bloqueios observados](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:23) [nao verificado]

Quatro sondas falharam por asserção na base. As cinco passaram na recomposição, incluindo o controle de sequência. Os mutantes falharam por asserção ao substituir a projeção pelo mapa civil, recalcular `hoje`, trocar a porta por `Batida.objects` no caminho individual ou em lote, aceitar `<= ate` ou recolocar `turnos_abertos_de` na classificação B2. Suite Django, PDF e ORM [nao verificado]. [RED e mutantes](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:36) [nao verificado]

## 05/12 19:51 · sessao 73822177505f · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda c67 e provar a causa das 18 celulas | onde: app/docs/RELATO.md:123
leis lidas: contrato O66 (`app/docs/PROMPTS.md:158`), LEI-AKITA 1–5 e 7–9 (`CLAUDE.md:11–23`, `CLAUDE.md:26–32`), L-002 e L-003 (`app/docs/LEIS.md:60–61`), mão única (`CLAUDE.md:152–160`).

## Leitura

Na comp 12, a c66 encontrou **18 células `furo` sem rota**. Emp 2 teve **8/744**, sete do col970 e uma do col354. Emp 3 teve **0/105**. Emp 4 teve **10/31**, todas do col510. O caso do col246 que provou o caminho `cobrar` tinha veredito `cobranca_indevida`, fora do universo estrito `furo`/`cobrado`. As causas dos 18 casos e o resultado da comp 11 ficam **[nao verificado]**. (`app/docs/RELATO.md:123`, `app/chamados/services/furo_sem_canal.py:39–41`)

| Colab | Hipótese a testar | Evidência que decide |
|---|---|---|
| **970** | **Canal ausente ou suprimido na emissão.** Testar se os sete dias compartilham um veto ou a regra de parcial que encaminha o dia à lista do admin. **[nao verificado]** | Cruzar `parcial_so_lista`, `veto_regua`, `motivos_ata`, `motivos_a_perguntar`, chamados ligados e porta publicada. O cartório aplica a guarda de parcial à emissão e a fábrica usa a mesma guarda. (`app/ponto/services/cartorio.py:417–448`, `app/ponto/services/cartorio.py:1803–1817`, `app/chamados/services/fabrica_da_celula.py:119–125`) |
| **354** | **Chamado encerrado ou veredito lavrado desatualizado.** Testar os dois caminhos na célula `148396`. **[nao verificado]** | Confrontar os códigos do cartório em seco com veredito, protestos, lâmpadas, `resolvido_em` e a recusa de reabertura. O supra-juiz distingue `FURO_COM_COBRANCA_MORTA` de `FURO_SEM_COBRANCA`, e o modelo mapeia ambos para `furo`. (`app/ponto/supra_juiz.py:373–383`, `app/escala/models.py:1623`, `app/chamados/models.py:1403–1428`) |
| **510** | **Pergunta carimbada ou disputa fechada.** Testar se as dez células compartilham uma disputa fechada ou uma via de materialização que deixou pergunta viva sem publicação. **[nao verificado]** | Cruzar `viva_c6`, `materializada_em`, `validada_em`, disputa, credor e partição do app. Uma pergunta viva pode ir ao histórico quando sua disputa está fechada. (`app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/services/relavra_via.py:187–207`, `app/chamados/services/disputa_emissao.py:1930–1958`) |

A sonda deixa a atribuição por célula para a leitura da saída. `cobrar` no mapa de verbos, chamado vivo na fila, instâncias sem ação e rota vazia reproduzem os sinais do col246. `nao_sei` com rota vazia entra no numerador O66 mesmo quando o fio diverge de `nada`. Uma rota presente na tarefa e ausente no retrato gravado aponta para a projeção do retrato. Se a tarefa também estiver sem rota, atualizar o retrato sozinho não fecha o RED. `OUTRO` tem sinais próprios, como `ata_sem_lampadas`, `competencia_trancada`, `fora_vinculo` ou marco ainda pendente. Ocultação efetiva na interface e necessidade de regra nova **[nao verificado]**. (`app/docs/RELATO.md:121–123`, `app/chamados/services/tarefa_do_dia.py:226–256`, `app/chamados/services/tarefa_do_dia.py:299–325`, `app/chamados/services/tarefa_do_dia.py:832–889`, `app/chamados/services/furo_sem_canal.py:96–110`, `app/folha/retrato_folha.py:1270–1288`)

## Portas existentes e dinheiro

- **Chamado encerrado com pergunta viva sem resposta.** A porta é `reabrir_credor_de_pergunta_viva`. A sonda consulta `executar=False` e imprime o plano ou a recusa. O ato muda o estado do chamado, limpa os carimbos de encerramento e pode ressuscitar perguntas. O signal da transição pode rejulgar a célula, por isso o efeito indireto entra no DIFF. (`app/chamados/services/disputa_emissao.py:1930–1996`, `app/chamados/models.py:1505–1520`, `app/chamados/signals.py:196–224`)
- **Carimbo sem lastro ou disputa fechada.** `desfazer_carimbo_sem_lastro` é a porta quando a pergunta é elegível e o C6 a dá viva. Escreve `via_resolucao`, `materializada_em` e `materializada_por`, e pode reabrir a disputa pela porta existente. A fábrica do julgamento usa a variante restrita a disputa aberta. Se a leitura mostrar validação legítima aguardando efeito, a porta é `materializar_perguntas_validadas_da_disputa`, que pode criar `Batida` ou `Ausencia`. (`app/chamados/services/relavra_via.py:171–207`, `app/chamados/services/relavra_via.py:233–262`, `app/chamados/models.py:3797–3807`, `app/chamados/models.py:2572–2591`, `app/chamados/services/fabrica_da_celula.py:191–219`, `app/chamados/services/materializacao.py:2345–2363`)
- **Canal que faltou na origem.** Para motivo devido ainda sem pergunta, a porta é `perguntar_pela_celula`. Para `FURO_SEM_COBRANCA`, `FURO_COM_COBRANCA_MORTA` ou `FURO_PARCIAL` elegível, o cartório usa o emissor existente e suas guardas. Se o problema for só o retrato gravado, com a rota atual já presente, a porta de projeção é `lavrar_retrato_folha` na competência autorizada. O cartório pode alterar `veredito`, `protestos` e `ata`, dos quais depende a retenção. A relavratura do retrato escreve `linhas` e `lavrado_em`. (`app/chamados/services/fabrica_da_celula.py:178–220`, `app/ponto/services/cartorio.py:1793–1835`, `app/ponto/services/cartorio.py:1867–1887`, `app/ponto/services/cartorio.py:971–980`, `app/folha/export.py:1366–1373`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`)

**Dinheiro nos três colabs [nao verificado].** O DIFF da porta confirmada precisa comparar, por colaborador, entrada ou retenção no TXT e os campos de `DiaPago` e `FechamentoMensal` que podem reagir ao efeito: `minutos_abonados`, `minutos_previstos`, `minutos_realizados`, `horas_trabalhadas`, `horas_falta`, `horas_atraso`, `horas_saida_antecipada`, `horas_intra_indenizada`, `horas_extras_*`, `horas_folga_trabalhada`, `horas_noturnas`, DSR e `saldo_banco_horas`. A rubrica 8069 usa atraso mais saída antecipada. O RED é `celula_furo_sem_canal = 0` nas duas competências, com reversão antes, DIFF por colab de dinheiro e opus final. (`app/ponto/models.py:328–354`, `app/ponto/models.py:415–471`, `app/folha/export.py:453–466`, `app/folha/export.py:1084–1091`, `app/ponto/services/diff_frota.py:1–22`, `app/chamados/services/furo_sem_canal.py:105–112`, `CLAUDE.md:152–160`)

## Sonda c67

`o66_canonico` chama `medir(mes, ano, agora=...)` para 11 e 12. A função mede todas as empresas ativas e limita a amostra a 20. O recorte por empresa mantém `o66_competencia_corrente` e `acusadoras_competencia_aberta` da c66, com os pares completos também em `ids_sem_rota`. O rótulo `o66_competencia_corrente` é preservado na comp 11 para comparação com a c66, e o campo `competencia` identifica o mês consultado. `fora_contrato_o66` expõe `nunca_bateu` e `discordante` inclusive se estiverem fora do recorte aberto. As duas janelas são consultadas no mesmo instante de execução, sobre o estado disponível nesse instante. (`app/chamados/services/furo_sem_canal.py:44–89`, `app/chamados/services/furo_sem_canal.py:90–123`, `app/ponto/janelas.py:65–74`, `app/docs/RELATO.md:123`, `app/chamados/services/tarefa_do_dia.py:556–565`)

A sonda está abaixo como conteúdo do `r.md`, entregue em texto para respeitar a volta só leitura. Execução ORM, resultado novo e identidade do hash da cópia **[nao verificado]**. Os modos de consulta usados pelo cartório e pela reabertura constam das portas existentes. (`app/ponto/management/commands/processar_cartorio.py:23–29`, `app/ponto/services/cartorio.py:1121–1127`, `app/chamados/services/disputa_emissao.py:1930–1941`)

```python
from collections import Counter
from datetime import date
import json
import logging

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.juizes import (
    FIO_SEM_PORTA, alimentar_fila, dia_do_fato, dia_em_competencia_trancada,
    dia_sem_trabalho, dias_trancados, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import _absolvido_pela_celula, qs_perguntas_absolviveis
from chamados.services.disputa_emissao import (
    motivo_fora_da_fabrica, reabrir_credor_de_pergunta_viva,
)
from chamados.services.fabrica_da_celula import (
    motivos_a_perguntar, motivos_pela_ata, vencidos_no_instante,
)
from chamados.services.fio import chamado_que_lista
from chamados.services.furo_sem_canal import CHAVE, VEREDITOS_QUE_COBRAM, medir
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.relavra_via import q_carimbo_desfazivel
from chamados.services.tarefa_do_dia import (
    carga_da_tarefa, porta_da_tarefa, tarefa_do_dia,
)
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, motivos_retencao_celula
from folha.fora_da_folha import _fio_da_porta
from folha.models import RetratoFolha
from folha.retrato_folha import (
    dono_da_linha, fio_da_linha, linha_do_colab, montar_linhas, portas_da_linha,
)
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.marcos import celula_veta_cobranca
from ponto.services import cartorio, lastro
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor
from ponto.status_dia import status_do_dia_lavrado


ANO = 2026
EMPRESAS = (2, 3, 4)
FORA_CONTRATO = ("nunca_bateu", "discordante")
JANELAS_ANEXO = {
    11: (date(2026, 10, 21), date(2026, 11, 20)),
    12: (date(2026, 11, 21), date(2026, 12, 20)),
}
ALVOS = {
    (2, 970): (147016, 147018, 147020, 147022, 147024, 147026, 147028),
    (2, 354): (148396,),
    (4, 510): (
        158198, 158199, 158200, 158201, 158202,
        158205, 158206, 158207, 158208, 158209,
    ),
}
IDS_ALVO = {pk for ids in ALVOS.values() for pk in ids}


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def instante(valor):
    return timezone.localtime(valor).isoformat() if valor is not None else None


def resumo_censo(secao, emp, mes, janela, registros, classes, *, com_total=True):
    rotulos = (*classes, "total") if com_total else classes
    for classe in rotulos:
        linhas = [r for r in registros if classe == "total" or r[2] == classe]
        ninguem = [(pk, cid) for pk, cid, _, fio, _ in linhas if fio == FIO_SEM_PORTA]
        sem_rota = [(pk, cid) for pk, cid, _, _, rota in linhas if not rota]
        emitir(
            secao, ano=ANO, competencia=mes, empresa=emp.pk, ativa=emp.ativa,
            janela=janela, classe=classe, universo=len(linhas),
            esperado=None if secao == "fora_contrato_o66" else 0,
            por_fio=dict(Counter(r[3] for r in linhas)),
            ninguem=len(ninguem), ids_ninguem=ninguem,
            sem_rota=len(sem_rota), ids_sem_rota=sem_rota,
        )


def censo(mes, empresas, agora):
    oficial = medir(mes, ANO, agora=agora)
    emitir("o66_canonico", ano=ANO, competencia=mes, contador=CHAVE, **oficial)
    tarefas_alvo, sem_rota, universo = {}, set(), 0
    for eid in EMPRESAS:
        emp = empresas.get(eid)
        if emp is None:
            emitir("empresa_ausente", ano=ANO, competencia=mes, empresa=eid)
            continue

        ini, fim = janela = janela_fechamento(mes, ANO, emp)
        trancada = dia_em_competencia_trancada(emp, fim)
        emitir(
            "janela", ano=ANO, competencia=mes, empresa=eid, janela=janela,
            janela_anexo=JANELAS_ANEXO[mes], trancada=trancada,
        )
        alvos = list(CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=janela,
            veredito__in=CelulaDia.VEREDITOS_ACUSAM,
        ).order_by("pk").values_list("pk", "colaborador_id", "data", "veredito"))
        colabs = Colaborador.objects.select_related("empresa").in_bulk({r[1] for r in alvos})
        abertos = {
            cid for cid in colabs
            if not trancada and not competencia_fechada_para_celula(eid, mes, ANO, cid)
        }
        carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora) if alvos else None
        o66, acusadoras_abertas, fora = [], [], []
        for pk, cid, dia, classe in alvos:
            tarefa = carga.tarefa(colabs[cid], dia)
            porta = porta_da_tarefa(tarefa)
            rota = (porta or {}).get("rota")
            linha = (pk, cid, classe, _fio_da_porta(porta), rota)
            if emp.ativa and classe in VEREDITOS_QUE_COBRAM:
                o66.append(linha)
                if not rota:
                    sem_rota.add((pk, cid))
            if cid in abertos:
                acusadoras_abertas.append(linha)
            if classe in FORA_CONTRATO:
                fora.append(linha)
            if mes == 12 and pk in IDS_ALVO:
                tarefas_alvo[pk] = (tarefa, porta, carga)

        universo += len(o66)
        resumo_censo("o66_competencia_corrente", emp, mes, janela, o66, VEREDITOS_QUE_COBRAM)
        resumo_censo(
            "acusadoras_competencia_aberta", emp, mes, janela,
            acusadoras_abertas, CelulaDia.VEREDITOS_ACUSAM,
        )
        resumo_censo("fora_contrato_o66", emp, mes, janela, fora, FORA_CONTRATO, com_total=False)

    outras_ativas = list(Empresa.objects.filter(ativa=True).exclude(
        pk__in=EMPRESAS,
    ).order_by("pk").values_list("pk", flat=True))
    amostra_recorte = {
        (r["celula"], r["colaborador"])
        for r in oficial["amostra"]
        if Colaborador.objects.filter(pk=r["colaborador"], empresa_id__in=EMPRESAS).exists()
    }
    emitir(
        "conferencia_o66", ano=ANO, competencia=mes, outras_empresas_ativas=outras_ativas,
        universo_recorte=universo, sem_rota_recorte=len(sem_rota),
        ids_amostra_canonica_ausentes_no_recorte=sorted(amostra_recorte - sem_rota),
        totais_conferem=None if outras_ativas else (
            universo == oficial.get("universo", 0) and len(sem_rota) == oficial["total"]
        ),
    )
    return tarefas_alvo, sem_rota


def retrato_resumo(linha, hoje):
    if linha is None:
        return None
    return dict(
        status=linha["status"], motivo=linha.get("motivo"),
        classes=linha.get("motivos_por_dia"), datas=linha.get("datas"),
        fio_gravado=linha.get("dono"), fio=fio_da_linha(linha),
        dono=dono_da_linha(linha, hoje=hoje),
        acoes=[a["acao"] for a in (linha.get("acoes") or ())],
        n_portas=len(portas_da_linha(linha, somente_com_destino=True)),
        dias_sem_porta=linha.get("dias_sem_porta"),
        dias_sem_leitura=linha.get("dias_sem_leitura"),
    )


def ler_fios(col, cel, tarefa, porta, chamados, no_cartorio, fila, app, agora, hoje, chave):
    dia = cel.data
    acusadores = (cel.ata or {}).get("chamados_acusadores") or ()
    ids_ch = set(no_cartorio) | set(acusadores) | set(tarefa["verbos"])
    ids_ch.update((porta or {}).get("fila") or ())
    ids_ch.update(ch.pk for ch, forte in chamados if ch.celula_id == cel.pk or forte == dia)
    ids_inst = {i["pergunta_id"] for i in tarefa["instancias"] if i["pergunta_id"] is not None}

    alvo = Q(data_evento=dia) | Q(celula_id=cel.pk) | Q(pk__in=ids_inst)
    alvo |= Q(chamado_destino_id__in=ids_ch)
    alvo |= Q(
        disputa__chamado_id__in=ids_ch, data_evento__isnull=True,
        celula__isnull=True, conversa=False,
    )
    qs = PerguntaDisputa.objects.filter(alvo, disputa__colaborador_id=col.pk)
    perguntas = list(qs.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").order_by("pk"))
    ids_p = {p.pk for p in perguntas}
    desfaziveis = set(qs.filter(q_carimbo_desfazivel()).values_list("pk", flat=True))
    candidatas_e2 = qs_perguntas_absolviveis(col, agora=agora).filter(pk__in=ids_p)
    emitir(
        "perguntas", **chave,
        app={k: sorted(ids_p & ids) for k, ids in app.items()},
        e2_candidatas=sorted(candidatas_e2.values_list("pk", flat=True)),
    )

    disputas = {}
    for p in perguntas:
        d = p.disputa
        disputas[d.pk] = d
        ancora = chamado_que_lista(p)
        ids_ch.update(pk for pk in (ancora, p.chamado_destino_id, d.chamado_id) if pk is not None)
        ato = DecisaoPergunta.composta(p, agora=agora)
        emitir(
            "pergunta", **chave, id=p.pk, disputa=d.pk, celula_da_pergunta=p.celula_id,
            ancora=ancora, destino=p.chamado_destino_id, pai=d.chamado_id,
            data_evento=p.data_evento, conversa=p.conversa, motivo=p.motivo,
            viva_c6=pergunta_viva(p, hoje=hoje, agora=agora),
            fato_no_espelho=fato_do_marco_no_espelho(p),
            respondida=pergunta_respondida(ato), via=ato.via_resolucao,
            validada_em=instante(ato.validada_em),
            validada_em_coluna=instante(p.validada_em),
            materializada_em=instante(ato.materializada_em),
            elegivel_descarimbo=p.pk in desfaziveis,
            plano_reabrir_credor=reabrir_credor_de_pergunta_viva(
                p, hoje=hoje, agora=agora, executar=False,
            ),
        )

    for d in disputas.values():
        ps = list(d.perguntas.all().prefetch_related("decisoes"))
        emitir(
            "disputa", **chave, id=d.pk, chamado=d.chamado_id,
            fechada_em=instante(d.fechada_em), motivo_fechamento=d.motivo_fechamento,
            fio_vivo=fio_vivo(ps, hoje=hoje, agora=agora),
            pode_fechar_c7=d.pode_fechar(perguntas=ps, agora=agora),
        )

    ligados = [(ch, forte) for ch, forte in chamados if ch.pk in ids_ch]
    emitir(
        "vinculos", **chave, chamados=[ch.pk for ch, _ in ligados],
        ids_referidos_fora_dos_chamados_do_colab=sorted(ids_ch - {ch.pk for ch, _ in ligados}),
        perguntas=sorted(ids_p), disputas=sorted(disputas),
    )
    for ch, forte in ligados:
        emitir(
            "chamado", **chave, id=ch.pk, celula_do_chamado=ch.celula_id,
            dia_forte=forte, no_cartorio=ch.pk in no_cartorio, modulo=ch.modulo_origem,
            status=ch.status_local, vivo=ch.status_local in VIVOS, via=ch.via_encerramento,
            resolvido_em=instante(ch.resolvido_em), silenciado_ate=instante(ch.silenciado_ate),
            na_fila=ch.pk in fila["fila_ids"], verbo=fila["verbo"].get(ch.pk),
            fio_vivo=fio_vivo(ch.perguntas_que_resolvem.all(), hoje=hoje, agora=agora),
            marcos_acesos=lastro.marcos_acesos(ch, cel),
            marcos_inexistentes=lastro.marcos_inexistentes(ch, cel),
            e2_absolvido=_absolvido_pela_celula(ch) is not None,
            fora_da_fabrica=motivo_fora_da_fabrica(ch),
            premissa_regularizada=ch.premissa_regularizada(para="folha"),
            gate_premissa=ch._gate_premissa_do_fechamento(registrar=False),
            recusa_reabrir=ch.recusa_da_reabertura()[0],
        )


def casos_comp12(empresas, tarefas_alvo, agora, hoje):
    cels = CelulaDia.objects.select_related("colaborador__empresa").in_bulk(IDS_ALVO)
    fotos = {}
    for (eid, cid), ids in ALVOS.items():
        emp = empresas.get(eid)
        janela = janela_fechamento(12, ANO, emp) if emp is not None else None
        alvos = []
        for pk in ids:
            cel = cels.get(pk)
            confere = cel is not None and cel.colaborador_id == cid and cel.colaborador.empresa_id == eid
            na_janela = bool(confere and janela and janela[0] <= cel.data <= janela[1])
            emitir(
                "caso", ano=ANO, competencia=12, empresa=eid, colaborador=cid, celula=pk,
                encontrada=cel is not None, vinculo_confere=confere, na_janela=na_janela,
                data=cel.data if cel is not None else None, janela=janela,
            )
            if na_janela:
                alvos.append(cel)
        if not alvos:
            continue

        ini, fim = janela
        col = alvos[0].colaborador
        if eid not in fotos:
    

[truncado em 20000 de 25500 caracteres]

## 05/12 19:42 · sessao f3c0b1219d7a · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: indicar a API pública equivalente ou autorizar a exposição do predicado no dono do mapa | onde: app/ponto/supra_juiz.py:553
leis lidas: E4B-CONTRATO-UNICO-0512-1930 no brief, LEI-AKITA em `CLAUDE.md:11`, `CLAUDE.md:22` e `CLAUDE.md:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `app/docs/LEIS.md:151`, P13 em `app/escala/models.py:1832`, O168 em `app/docs/CORTES.md:522` e RED-CERTO em `app/docs/PROMPTS.md:3224`.

**Parada no item 2.** Executei os dois corpos reais extraídos da cópia, sem Django nem banco. Para `['CODIGO_DESCONHECIDO']`, o leitor atual devolveu `None` e a API pública `derivar_veredito` lançou `ValueError`. Para `['FURO_PARCIAL', 'COBRANCA_SEM_FURO']`, o leitor selecionou `COBRANCA_SEM_FURO` e a API pública devolveu `furo`. Consultar código por código ainda lança a exceção para o desconhecido. Esse dado já tem um teste de retenção e hoje produz `CSF_LAVRA_SEM_CODIGO`. A busca na cópia encontrou a seleção equivalente apenas no leitor que importa `_MAPA_VEREDITO`. `app/escala/models.py:1622`, `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:553`, `app/ponto/supra_juiz.py:609`, `app/ponto/tests/test_o_outbox_celula.py:932`.

### Matriz RED pendente

Os nomes abaixo identificam os casos propostos. Execução contra as bases, a cópia curada e os mutantes [nao verificado].

| Caso | Teste e motivo esperado do RED | Mutante | [nao verificado]
|---|---|---|
| col246, empresa 2, 01/11/2026, célula 136215, chamado 36424 | Completar `test_red_1_foto_36424_fecha_pela_lavra_csf` com os marcos `09:00/15:00/16:00/21:00` e as batidas `10:04/15:04/16:06/22:08` do anexo. Em `6621b90a6`, a absolvição genérica para no veredito e a premissa viva deixa o chamado na fila. Cobrar uma transição e uma nota após reentrega. `6621b90a6:app/chamados/reconciliador.py:1170`, `6621b90a6:app/chamados/reconciliador.py:1590`, `app/ponto/tests/test_o_outbox_celula.py:809`, `app/ponto/tests/test_o_outbox_celula.py:890`, `app/ponto/tests/test_o_outbox_celula.py:900`. | Apagar a tentativa CSF do lote ou condicioná-la à morte da premissa. `app/chamados/reconciliador.py:1590`. |
| Pai O168 por origem e destino | `test_pai_o168_le_a_conversa_inteira`. Conferir os IDs na recusa do pai, inclusive com dia trancado, e a retenção nas portas CSF. Controle já previsto na c23. `app/chamados/models.py:731`, `app/ponto/supra_juiz.py:671`, `app/ponto/supra_juiz.py:715`. | Ler só um lado da conversa ou excluir perguntas de dia trancado. `app/ponto/supra_juiz.py:676`. |
| Cobrança comum com resposta local, sem destino, com destino morto ou fora do catálogo | `test_conversa_da_cobranca_e_inteira_e_o168_so_alcanca_pais`. Cada variante permanece na lista de CSF. Um destino de furo vivo expõe a extensão indevida do gate da c23. `app/chamados/models.py:739`, `app/ponto/supra_juiz.py:715`. | Restaurar o seletor `no_reconciliar` ou ampliar o O168 a `FURO_MODULES`. `app/ponto/supra_juiz.py:721`, `app/chamados/models.py:739`. |
| Batida tardia, relavra para `concorde` e resposta em outro dia | Estender `test_RED_A_conversa_sobrevive_a_relavra_e_ao_evento` com destino vivo fora do catálogo. Na c23, o retorno `None` do CSF leva ao gate filtrado, que perde essa resposta. `app/ponto/tests/test_e4b_c12_conversa.py:103`, `app/ponto/services/lastro.py:432`, `app/ponto/supra_juiz.py:721`. | Liberar o lastro quando o CSF retorna `None` sem ler a conversa inteira, ou trocar a união pelo crédito do BUG 31. `app/ponto/services/lastro.py:433`, `app/chamados/juizes.py:2293`. |
| Validação, materialização e meia-resposta | `test_ato_atualiza_a_conversa_no_mesmo_lote`. Validar e materializar em casos distintos, reler no mesmo lote e conferir texto sem instante e instante sem texto. A leitura do ato é controle da c23. A releitura no mesmo lote é [nao verificado]. `app/chamados/models.py:2063`, `app/ponto/supra_juiz.py:737`. | Usar `respondida_em` cru, ignorar o ato ou reutilizar a leitura anterior ao ato. `app/chamados/models.py:2073`, `app/ponto/supra_juiz.py:738`. |
| Devolução com evento anterior baixado | `test_RED_B_devolucao_reentrega_dia_do_chamado_com_evento_legado_baixado`. Acordar os dois dias e fechar uma vez. Controle da c23. `app/ponto/tests/test_e4b_c12_conversa.py:165`, `app/chamados/models.py:3819`. | Emitir evento só para a célula da pergunta. `app/chamados/models.py:3829`. |
| Trabalho vira folga por regeneração ou edição | `test_consulta_antecede_relavra_da_folga`. Exercitar com e sem adesão, verificar a ordem da consulta, a lavra pelo escritor único e a baixa depois da persistência. Na c23, `forcar=True` precede a consulta CSF. `app/chamados/reconciliador.py:1627`, `app/chamados/reconciliador.py:1659`, `app/ponto/portas/celula.py:1097`. | Inverter consulta e despacho, gravar `lavra_csf` por fora ou fechar antes de persistir. `app/chamados/reconciliador.py:1627`, `app/ponto/portas/celula.py:1131`. |
| Folga com decisão admin ou órfã anterior à reescrita | `test_admin_vence_a_lavra_antiga` e `test_lavra_da_folga_inclui_so_a_legada_na_fila`. Controles da c23 para precedência humana, associação por ID e carimbo, orfandade e exclusão de legada fora da fila. `app/chamados/reconciliador.py:1620`, `app/ponto/supra_juiz.py:567`, `app/ponto/supra_juiz.py:629`, `app/ponto/services/cartorio.py:2194`. | Remover o veto admin ou a guarda de orfandade, aceitar carimbo antigo ou ID alheio, ou incluir legada fora da fila. Mesmos sítios. |
| Lavra ausente, via inválida, código desconhecido, marco pendente, hoje ou turno aberto | `test_portas_leem_o_mesmo_impedimento_csf`. Variar uma guarda por vez, exigir zero baixa e nota, e manter evento pendente sem consumir tentativa na espera temporal. Na c23, a janela booleana e a consulta avulsa podem classificar a mesma espera com motivos diferentes. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:616`, `app/chamados/reconciliador.py:1555`. | Remover cada guarda isoladamente, apagar o motivo temporal ou baixar o evento no teto. Mesmos sítios. |

### Quem mais lê

- A lista da conversa é lida pelo CSF, pelo gate O168 e pelo contador em `chamados/juizes.py`. O gate da c23 usa o seletor e o contador carrega os IDs da trilha sem filtro explícito de categoria. `app/ponto/supra_juiz.py:631`, `app/chamados/models.py:742`, `app/chamados/juizes.py:2792`.
- A decisão de execução é lida pelo lote do outbox, pela premissa morta, pelo cartório, pelo comando `supra_juiz`, pelo lastro e pela triagem. O dry de premissa morta ainda usa retenção e `reconciliaria`. `app/chamados/reconciliador.py:1659`, `app/chamados/reconciliador.py:1735`, `app/ponto/services/cartorio.py:1193`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/services/lastro.py:335`, `app/ponto/services/lastro.py:432`, `app/ponto/services/triagem_batida.py:607`, `app/chamados/management/commands/reconciliar_chamados.py:81`.

### Diff e trilha

Diff vazio sobre `bb5b365ac`, conferido com `git diff` e `git status`. A parada ocorreu antes de qualquer edição, inclusive da mensagem `app/msg_c24.txt`. A porta exige ao menos um caminho de entrega além da mensagem. `bin/codex_pergunta.sh:621`, `bin/codex_pergunta.sh:631`.

A restauração isolada do teste de escala também expõe uma incompatibilidade verificável por leitura. O teste de `6621b90a6` procura `cobranca_orfa` e `COBRANCA_ORFA_REGENERACAO` no fonte do comando. Na cópia, o comando delega ao CSF e agrega os motivos devolvidos. Execução do teste restaurado [nao verificado]. `6621b90a6:app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `6621b90a6:app/escala/tests/test_cobranca_orfa_regeneracao.py:190`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/supra_juiz.py:629`.

O corpo de `8d821f513`, inspecionado com `git show`, registra a recomposição e carece de `OBRA:` e `LEI-AKITA` com `padrao=`. A cobertura da trilha fica pendente para o commit da cura, com `padrao=juiz unico / escritor unico`. `CLAUDE.md:58`, `app/docs/GLOSSARIO.md:12`.

## 05/12 19:35 · sessao 1ad750dca7f6 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: usar a matriz RED na c24 e demonstrar a mesma resposta nas portas reais | onde: app/ponto/supra_juiz.py:715
leis lidas: E4B-CONTRATO-UNICO-0512-1930 (`/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549`), LEI-AKITA (`CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:26`, `CLAUDE.md:31`, `CLAUDE.md:58`), L-061 e L-130 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:151`), P13 (`app/escala/models.py:1760`), O168 (`app/docs/CORTES.md:522`, `app/docs/CORTES.md:523`) e RED-CERTO (`app/docs/PROMPTS.md:3224`).

### 1. Pergunta A — a conversa segura a cobrança?

| Sítio | O que lê e quem responde | Divergência na c23 |
|---|---|---|
| `DisputaSupervisao.sem_veredito_entre` | É o corpo de `respostas_sem_veredito`. Lê o ato composto no instante pedido. Resposta exige instante e texto, sem validação nem materialização. `ignorar_tranca` controla a exclusão de perguntas de dia trancado. `app/chamados/models.py:2023`, `app/chamados/models.py:2043`, `app/chamados/models.py:2063`, `app/chamados/juizes.py:1714` | O predicado por pergunta é comum. A divergência está no universo de perguntas entregue por cada leitor. `app/ponto/supra_juiz.py:671`, `app/chamados/juizes.py:2293` |
| `perguntas_que_seguram_csf` | **Inteira por padrão**. União das perguntas cuja disputa tem `ch` como origem e das que têm `ch` como destino, julgadas com `ignorar_tranca=True`. A leitura avulsa e a de lote chamam o mesmo carregador. `app/ponto/supra_juiz.py:636`, `app/ponto/supra_juiz.py:653`, `app/ponto/supra_juiz.py:671`, `app/ponto/supra_juiz.py:710` | **Filtrada com `no_reconciliar=True` para quem não é pai O168**. Exige disputa aberta, origem e destino distintos e presentes, destino vivo e destino em `FURO_MODULES` ou pai O168. Uma resposta local, sem destino ou com destino morto pode segurar o CSF e sumir no gate. `app/ponto/supra_juiz.py:715`, `app/ponto/supra_juiz.py:721` |
| `impedimento_csf` → `pode_executar_csf` | **Inteira**, quando a lavra passa pelas guardas de existência, veredito, via e código. O juiz agrega impedimentos de marco, relógio, encerramento, orfandade e conversa. Expõe booleano ou motivos e pode devolver `None` para lavra ausente ou sem cobrança indevida. `app/ponto/supra_juiz.py:594`, `app/ponto/supra_juiz.py:612`, `app/ponto/supra_juiz.py:629`, `app/ponto/supra_juiz.py:743` | Com resultado precoce de lavra, o juiz ainda não leu a conversa. Há também diferença de **motivo** do relógio. Cartório e comando passam a janela booleana, cujo `False` vira `CSF_DIA_NAO_ENCERRADO`. A leitura avulsa pode devolver `CSF_AGUARDA_RELOGIO` para o mesmo impedimento temporal. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:616`, `app/ponto/services/cartorio.py:1181`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/turnos.py:2141` |
| `_gate_conversa_do_pai` → `reconciliar` / `reconciliaria` | Ambos chamam `_decisao_do_fechamento`. A consulta `Exists` só prova presença de insumos. O gate chama o juiz com `no_reconciliar=True`, lê a lista **inteira para pai O168** e **filtrada para o restante de `FURO_MODULES`**. A nota usa os IDs que recebeu. `app/chamados/models.py:680`, `app/chamados/models.py:686`, `app/chamados/models.py:701`, `app/chamados/models.py:727`, `app/chamados/models.py:742`, `app/chamados/models.py:749`, `app/chamados/models.py:775`, `app/ponto/supra_juiz.py:645` | **Extensão proibida e segunda resposta para a mesma conversa.** Na base o gate só alcançava pai O168 e lia a lista inteira. `6621b90a6:app/chamados/models.py:727`, `6621b90a6:app/chamados/models.py:739`, `app/chamados/models.py:738`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549` |
| `irmas_respondidas_sem_consumo` → BUG 31 | **Filtrada pelo crédito**, com o mesmo juiz por pergunta. Lê perguntas destinadas a `ch` e as da origem cujo destino morreu, é nulo ou está previsto para fechar na prévia. S128 lê sob trava e remete o pai O168 ao gate. O fecho forçado lê a retenção diretamente. `app/chamados/juizes.py:2256`, `app/chamados/juizes.py:2293`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:534`, `app/chamados/reconciliador.py:576` | Crédito da mesa e conversa CSF divergem quando há outro destino vivo. Usar BUG 31 como substituto da lista CSF deixa escapar essa resposta de origem. `app/chamados/juizes.py:2297`, `app/ponto/supra_juiz.py:641` |
| Outros leitores do BUG 31 | Materialização de destino/clones consulta o crédito, exceto para pai O168, e depois passa ao gate. A prévia de reabertura S128 pode simular destinos fechando. Auditor I12 e aprovação de justificativa leem o mesmo recorte, pelo juiz ou pela retenção. `app/chamados/services/materializacao.py:1402`, `app/chamados/services/disputa_emissao.py:2050`, `app/chamados/management/commands/auditar_invariantes_chamados.py:984`, `app/ponto/services/justificativa.py:344` | Todos leem o recorte de **crédito**, inclusive quando também chegam ao gate. A prévia pode incluir perguntas que o crédito atual ainda atribui ao destino vivo. `app/chamados/juizes.py:2293`, `app/chamados/services/materializacao.py:1414` |
| Quatro consumidores de execução CSF | O outbox lê **inteira**, em `motivos=True`, e adia se houver impedimento. Premissa morta lê **inteira** depois de provar a morte da premissa, com retorno triestado. Cartório lê **inteira** após a lavra e E2. Comando `supra_juiz` lê **inteira** em `motivos=True`, conta os motivos e só tenta retratar com `--executar`. Todos chamam o juiz e, ao executar, passam por S128. `app/chamados/reconciliador.py:1653`, `app/chamados/reconciliador.py:1729`, `app/ponto/services/cartorio.py:1187`, `app/ponto/services/cartorio.py:1968`, `app/ponto/management/commands/supra_juiz.py:212`, `app/chamados/reconciliador.py:605` | O caminho final da retratação ainda lê BUG 31 e o gate. Premissa morta usa a escada de dia sem `fortes=True`. Outbox, cartório e comando usam o dia forte. A diferença aparece quando só há um degrau fraco para datar o chamado. `app/chamados/reconciliador.py:591`, `app/chamados/reconciliador.py:1655`, `app/chamados/reconciliador.py:1733`, `app/ponto/services/cartorio.py:147`, `app/ponto/management/commands/supra_juiz.py:170`, `app/chamados/juizes.py:89` |
| Lastro, tanto execução como vigia | `fechar_pelo_marco_colab` pergunta a lista **inteira** quando o marco acendeu. Se o CSF se aplica, usa seu veredito e sua nota. Com `None`, cai no gate comum. `lastro.julgar`, lido por `fechar_cobranca_com_lastro`, consulta o CSF **inteiro** e também o dry do gate. `app/ponto/services/lastro.py:332`, `app/ponto/services/lastro.py:423`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49` | **Após relavrar para `concorde`**, o CSF pode voltar `None`, mesmo com conversa pendente. A proteção restante passa a ser a lista filtrada do gate. O vigia também aceita pareamento por proximidade quando falta lâmpada, enquanto o executor exige `marcos_acesos is True`. `app/ponto/supra_juiz.py:605`, `app/ponto/supra_juiz.py:753`, `app/ponto/services/lastro.py:317`, `app/ponto/services/lastro.py:430`, `app/chamados/models.py:742` |
| Entrada sincronizada, detector de ausências e saída no espelho | Entrada e detector leem o CSF **inteiro** por `marcos_acesos_do_dia(para_fecho=True)`, quando há lastro. Triagem de saída chama o juiz diretamente. Qualquer CSF aplicável, autorizado ou retido, fica para cartório/outbox. Com `None`, o fecho segue pelo gate comum. `app/ponto/services/lastro.py:185`, `app/ponto/services/entrada_sincronizada.py:29`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/services/triagem_batida.py:598` | A reserva só existe quando o juiz reconhece a lavra. A entrada sincronizada não repassa `agora` ao helper nem ao gate. A triagem passa `agora_local` ao CSF, mas não ao gate. O detector repassa seu `agora` aos dois. `app/ponto/services/lastro.py:195`, `app/ponto/services/entrada_sincronizada.py:30`, `app/ponto/services/triagem_batida.py:607`, `app/ponto/management/commands/detectar_ausencias.py:408`, `app/ponto/management/commands/detectar_ausencias.py:851` |
| Fechos comuns que podem alcançar cobrança | Cartório por marco, marco inexistente e dedup, reavaliação de folga/feriado, silêncio de ausência, cobertura, detector de intervalo e cura BUG 115 delegam ao gate. `reconciliar_fantasmas --aplicar` delega a S128. `app/ponto/services/cartorio.py:1026`, `app/ponto/services/cartorio.py:1624`, `app/ponto/services/cartorio.py:1647`, `app/ponto/services/cartorio.py:1733`, `app/chamados/services/feriado_reavaliar.py:48`, `app/chamados/services/silencio_ausencia.py:102`, `app/ponto/services/cobertura.py:123`, `app/ponto/services/cobertura.py:319`, `app/ponto/management/commands/detectar_intervalo_ausente.py:139`, `app/ponto/management/commands/curar_residuo_bug115.py:155`, `app/ponto/management/commands/reconciliar_fantasmas.py:281` | Nesses pontos de fecho, a c23 depende do gate filtrado ou de BUG 31 mais gate. Retirar a extensão exige que as tentativas de baixa **da cobrança** leiam a lista inteira na porta de retratação pertinente, inclusive após troca de lavra. `app/chamados/models.py:738`, `app/chamados/reconciliador.py:591`, `app/ponto/services/cartorio.py:1607`, `app/ponto/services/lastro.py:432`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549` |
| Contadores e diagnóstico | `pais_segurados_pela_conversa` lê lista **inteira** sobre fila e trilha de recusa. `reconciliar_chamados` em seco lê BUG 31 mais `reconciliaria`. O detector de intervalo também usa `reconciliaria` no dry. `app/chamados/juizes.py:2789`, `app/chamados/management/commands/reconciliar_chamados.py:73`, `app/ponto/management/commands/detectar_intervalo_ausente.py:136` | O contador de pais não filtra categoria e pode contar um furo recusado pelo gate estendido pela conversa de ontem, mesmo se **só** restou uma pergunta excluída pelo filtro de hoje. O dry de premissa morta omite a consulta CSF que o executor acrescentou. `app/chamados/juizes.py:2792`, `app/ponto/supra_juiz.py:721`, `app/chamados/management/commands/reconciliar_chamados.py:81`, `app/chamados/reconciliador.py:1732` |
| Leituras vizinhas | Fechar disputa, desligamento, ficha, fila por causa, competência trancada, auditor de classe A e varredura de órfãs consultam respostas **da disputa**, com seus recortes. Ressuscita do cartório consulta **resposta escrita** no destino e vitalidade. Defesa 1 delega o fecho do pai ao O168. `app/chamados/models.py:2087`, `app/chamados/models.py:2209`, `app/colaboradores/services/desligamento.py:185`, `app/colaboradores/services/ficha.py:169`, `app/chamados/services/fila_por_causa.py:226`, `app/chamados/services/competencia_trancada.py:126`, `app/chamados/management/commands/validar_classe_a.py:70`, `app/chamados/reconciliador.py:1330`, `app/ponto/services/cartorio.py:1717`, `app/chamados/signals.py:45` | Esses recortes respondem por disputa, crédito, vitalidade ou religação. Usá-los para responder A trocaria a união origem/destino pela lista da disputa, pelo destino ou pela existência de resposta já julgada. `app/chamados/models.py:2039`, `app/ponto/services/cartorio.py:1723`, `app/ponto/supra_juiz.py:676` |

### 2. Pergunta B — quem lavra a cobrança da folga?

| Sítio | Passa por `lavrar_veredito`? | Pergunta ao juiz antes de relavrar? |
|---|---|---|
| `CelulaDia.lavrar_veredito` → `ponto.portas.celula.lavrar_veredito` | **Sim.** O método repassa o kwarg. A porta escreve `veredito`, via, instante e protestos e cria, substitui ou retira `ata['lavra_csf']`. A lavra por cobrança guarda IDs e carimbo da reescrita. `app/escala/models.py:1832`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1175` | A porta recebe o resultado do julgamento. Preserva o veredito humano e só mexe na lavra de folga com via cartório e sem veredito admin. `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145` |
| Cartório ordinário e segunda passada | **Sim.** Calcula os códigos em `classificar_dia`. Na folga reescrita, reapresenta ao classificador as legadas vivas sem marcos nomeados e na fila. Entrega os IDs ao escritor e `carimbar` persiste os campos do mesmo ato. `app/ponto/services/cartorio.py:1040`, `app/ponto/services/cartorio.py:1225`, `app/ponto/services/cartorio.py:1545`, `app/ponto/services/cartorio.py:1933`, `app/ponto/services/cartorio.py:2185`, `app/ponto/portas/celula.py:1266` | **Classificador antes da lavra. CSF depois da gravação e do E2.** Ao reservar `_csf`, pula a religação de fio. Quando CSF recusa, esse ramo não retorna à religação na mesma passada. `app/ponto/services/cartorio.py:1724`, `app/ponto/services/cartorio.py:1962`, `app/ponto/services/cartorio.py:1968`, `app/ponto/services/cartorio.py:1191` |
| Cartório sem adesão, ramo `nunca_bateu` | **Sim.** Usa o mesmo classificador e passa a lavra de folga ao mesmo escritor, ainda que a lavra geral desse ramo use `codigos=[]`. `app/ponto/services/cartorio.py:1323`, `app/ponto/services/cartorio.py:1349` | **Classificador antes.** Carimba e retorna antes do bloco de execução CSF da passada ordinária. `app/ponto/services/cartorio.py:1374`, `app/ponto/services/cartorio.py:1379`, `app/ponto/services/cartorio.py:1973` |
| Reconciliador, entrega de folga reescrita | **Indiretamente.** Sob a trava do colaborador, seleciona `trabalha=False`, reescrita ainda sem julgamento, exclui admin e competência entregue e chama `julgar_celula(forcar=True)`. `app/chamados/reconciliador.py:1534`, `app/chamados/reconciliador.py:1585`, `app/chamados/reconciliador.py:1611` | **Não.** O despacho forçado ocorre em `:1627`. A consulta de CSF do consumidor vem depois em `:1659`. A seleção também não exige chamado candidato antes do despacho. `app/chamados/reconciliador.py:1617`, `app/chamados/reconciliador.py:1626`, `app/chamados/reconciliador.py:1659` |
| Regeneração, edição e signals | As portas de grade emitem eventos e podem disparar o próprio cartório para dias tocados. Signals de batida, ausência, justificativa e chamado delegam ao cartório. Signal de pergunta e registro de decisão emitem eventos para as células afetadas. `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:481`, `app/ponto/portas/celula.py:699`, `app/ponto/portas/celula.py:1013`, `app/ponto/signals.py:85`, `app/ponto/signals.py:137`, `app/ponto/signals.py:149`, `app/ponto/signals.py:167`, `app/chamados/signals.py:220`, `app/chamados/signals.py:230`, `app/chamados/signals.py:267`, `app/chamados/models.py:5141` | São gatilhos. O escritor é o cartório pela porta. A reavaliação forçada síncrona de grade exclui vereditos humanos, mas a chamada em `:481` não consulta CSF antes. A c23 acrescenta a entrega por evento, não essa chamada síncrona. `app/ponto/portas/celula.py:469`, `6621b90a6:app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:1013` |
| Commands e outras entradas de julgamento | `processar_cartorio`, `rejulgar_ausencia_em_folga`, `curar_residuo_bug115`, `celula_veredito_velho`, vigia de hora, cobrança manual, régua e reparo de furo sem cobrança chegam ao mesmo cartório. `consumir_eventos_celula` delega ao reconciliador. `app/ponto/management/commands/processar_cartorio.py:65`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/management/commands/curar_residuo_bug115.py:146`, `app/ponto/management/commands/celula_veredito_velho.py:172`, `app/ponto/services/vigia_de_hora.py:183`, `app/chamados/services/cobrar_dia.py:41`, `app/escala/regua_defesa.py:695`, `app/ponto/services/furos_sem_cobranca.py:128`, `app/chamados/management/commands/consumir_eventos_celula.py:31` | Cada entrada segue a ordem do respectivo chamador. `supra_juiz --executar` lê a lavra para retratar **o chamado**. `fechar_cobranca_com_lastro` mede. `lavrar_status_competencia` pede só complemento de status, com o veredito já gravado. `app/ponto/management/commands/supra_juiz.py:212`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49`, `app/ponto/management/commands/lavrar_status_competencia.py:56`, `app/ponto/services/cartorio.py:949` |
| Admin e outras escritas na ata | Resolver dia usa **a mesma porta** com `via='admin'` depois do ato das perguntas e antes de reconciliar os chamados. `carimbar_precedencia` escreve sua chave. `desfazer_julgamento_da_futura` limpa o julgamento futuro de cartório e preserva o humano. `app/ponto/services/veredito_celula.py:212`, `app/ponto/services/veredito_celula.py:235`, `app/ponto/portas/celula.py:1239`, `app/ponto/portas/celula.py:1290` | São operações com efeitos distintos. O veredito humano tem prioridade também na leitura de CSF, mesmo que exista `lavra_csf` antiga na ata. `app/ponto/portas/celula.py:1043`, `app/ponto/supra_juiz.py:563` |

### 3. Imports privados ligados a A ou B

| Import na c23 | Substituição mínima proposta |
|---|---|
| `chamados` → `ponto._lavra_da_cobranca`, novo. A absolvição genérica lê a lavra aplicável para reservar o caso ao CSF. `app/chamados/reconciliador.py:1172`, `6621b90a6:app/chamados/reconciliador.py:1172` | Ler a aplicabilidade pela resposta pública do CSF. Manter a leitura da ata no dono atual e distinguir **CSF aplicável e retido** de **CSF inaplicável**, inclusive no veto de nascimento e no vigia que reutilizam a absolvição. `app/ponto/supra_juiz.py:743`, `app/chamados/models.py:1180`, `app/chamados/reconciliador.py:1443` |
| `ponto` → `chamados._consulta_na_estampa`, novo. Indexa o memo de conversas pela aquisição da trava e pelo instante. `app/ponto/supra_juiz.py:728`, `app/chamados/juizes.py:1239` | Usar a API pública `estampa_das_travas` para o memo de CSF ou manter o acesso ao memo no app dono. Preservar a releitura quando muda a aquisição da trava. `app/chamados/services/trava_do_colaborador.py:49`, `app/ponto/supra_juiz.py:733` |
| `ponto` → `escala._MAPA_VEREDITO`, novo. Reconhece o protesto da lavra CSF. `app/ponto/supra_juiz.py:553`, `app/escala/models.py:1622` | Reusar `derivar_veredito` público para reconhecer códigos individualmente, preservando a rejeição por código ausente/desconhecido e a ordem determinística da nota. A alteração cabe no leitor de `ponto`. `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:559`, `app/ponto/supra_juiz.py:609` |
| `ponto.cartorio` e `ponto.lastro` → `chamados._retratar`, novos. O comando já usa a entrada pública. `app/ponto/services/cartorio.py:1188`, `app/ponto/services/lastro.py:412`, `app/ponto/management/commands/supra_juiz.py:213` | Chamar `retratar`, que delega à mesma unidade S128 com nota e `agora`. `app/chamados/reconciliador.py:627` |
| Dependências herdadas adjacentes | A porta de grade lê `colaboradores._HUMANOS` para decidir quem poupar da relavra. Há vocabulário público em `CelulaDia.VEREDITOS_ADMIN`. `reconciliar_fantasmas` importa `_tem_turno_aberto` para a premissa S141, separada da conversa. `_dia_sem_trabalho_pelo_juiz` em cartório é import dentro de `ponto`. `app/ponto/portas/celula.py:471`, `6621b90a6:app/ponto/portas/celula.py:470`, `app/escala/models.py:1772`, `app/ponto/management/commands/reconciliar_fantasmas.py:245`, `app/ponto/services/cartorio.py:1303` |

### 4. Matriz RED proposta

| Entrada ou transição | Resposta a selar | Sítio que falha ou controle da c23 | Mutante que o caso mata |
|---|---|---|---|
| **Literal col246**, empresa `2`, dia `01/11/2026`, célula `136215`, chamado `36424`, verbo `cobrar`, janela **21/10–20/11**. Previsto `09:00/15:00/16:00/21:00`, batidas `10:04/15:04/16:06/22:08`, `turno_aberto` em análise, `cobranca_indevida/cartorio` com `COBRANCA_SEM_FURO`, zero marcos pendentes. Conversa completa na foto de produção [nao verificado]. `app/docs/RELATO.md:17912`, `app/ponto/janelas.py:21`, `/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/sonda1/r.md:9`, `/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/sonda1/r.md:15` | Com dia encerrado, sem órfã e lista vazia na fixture, fica na fila até retratar por S128. Grava uma transição e uma nota da lavra. Reentrega mantém ambas únicas. `app/ponto/tests/test_o_outbox_celula.py:887`, `app/ponto/tests/test_o_outbox_celula.py:897`, `app/ponto/tests/tes

[truncado em 20000 de 33383 caracteres]

## 05/12 19:34 · sessao 98a1a6ed20cd · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar de novo a inteira no mesmo hash | onde: logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:8030  
leis lidas: `CLAUDE.md:147`, `app/docs/LEIS.md:101` (L-074), `.claude/skills/suite-e-pistas/SKILL.md:11`, `.claude/skills/cura-e-selos/SKILL.md:11`.

1. **Diff contra a merge-base `4411227469a2428a93d9e8e947036cf5a88a490f`.** O único arquivo alterado que encontrei no caminho do smoke foi `app/ponto/services/cartorio.py`. O calendário chama `grade_da_celula`, que importa uma constante do cartório. O diff ali altera apenas docstrings e comentário. A comparação deixa fora do diff as cascas, os estáticos, os templates do calendário e do feriado, as views, o smoke, o driver Node e a montagem da pista. O template alterado é o do ranking de furos, renderizado pela view de relatórios. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/host_c7t/lanca.sh:6`, `app/colaboradores/services/calendario.py:461`, `app/escala/services/leitor_celula.py:80`, `app/ponto/services/cartorio.py:13`, `app/ponto/services/cartorio.py:969`, `app/ponto/services/cartorio.py:1778`, `app/templates/relatorios/ranking_furos.html:80`, `app/relatorios/views.py:1758`, `bin/suite.sh:665`.

2. **O `rc=1` veio do Node.** `_mede` prepara o HTML e as respostas HTMX locais e chama `node smoke_feriado_chromium.js <chromium> <html> 1366 <respostas>`. O Node abre o Chromium headless e fala com ele pelos pipes do DevTools. Há uma única tentativa, com timeout externo de 120 s e prazo interno de 30 s para a sonda concluir. Neste job, o Chromium saiu com código **0** e o erro `Chromium encerrou (0)` encerrou o Node com código **1**. O Python falhou em `_mede:574`, antes de conferir o mutante. Para matar o mutante, o Node precisa retornar **0** com o JSON cujo motivo é `Gatilho ausente no calendário`. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305`, `:561`, `:574`, `:582`, `:607`, `:764`, `app/core/tests/smoke_feriado_chromium.js:18`, `:34`, `:113`, `:128`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:7996`, `:8030`.

3. **Veredito (b), instabilidade do Chromium.** A c7w ficou vermelha com 1 falha em 19.192 testes. A c7m já teve o mesmo erro no mesmo subteste, e a c7n passou a inteira com o mesmo SHA da c7m. A E4B ficou verde na pista3 em outra árvore. O próximo passo é relançar a inteira de `fbccaf0fa49daa7e4cb6735d0a05b5e7b708f88b`. A causa da saída do Chromium é **[nao verificado]**. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:8040`, `:8052`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7m/suite.log:7967`, `:8020`, `:8042`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7n/suite.log:8085`, `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c23_inteira/suite.log:2`, `:7974`.

## 05/12 19:24 · sessao faa25249e72f · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED, mutantes, smoke, CHECK-DE-TELA e inteira, depois opus final novo | onde: app/core/tests/test_smoke_clique_rescisao.py:108  
leis lidas: LEI-AKITA 1, 2, 5 e 9 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`), L-095, L-123 e L-126 (`app/docs/LEIS.md:113`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`).

**Arquivos tocados**

- `app/relatorios/cartao_pela_celula.py:337` publica **sem lavratura** na origem. A expressão já existe no vocabulário da casa e preserva a distinção de **sem apuracao ainda**. A posição e o PDF exibem o valor publicado. `app/relatorios/management/commands/diff_extrato_parcial.py:122`, `app/templates/folha/_rescisao_posicao.html:25`, `app/relatorios/pdf_espelho.py:541`.
- `app/core/tests/test_smoke_clique_rescisao.py:87` congela o relógio e cobre o clique em Rescisão, a seleção da fixture pelo nome na lista, o saldo gravado de `-6,75 h` e a abertura do histórico com a emissão da fixture. A seleção pela lista mantém o percurso em GET. O formulário de busca existente usa POST. `app/core/tests/test_smoke_clique_rescisao.py:43`, `app/core/tests/test_smoke_clique_rescisao.py:119`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_drawer.html:5`.
- `app/folha/tests/test_rescisao.py:233` confere o rótulo visível no drawer e no texto extraído do PDF. `app/relatorios/tests/test_lavratura_parcial.py:75` confere o valor publicado pela autoridade. A mensagem está em `app/msg_c1y.txt:1`, com `LEI-AKITA` na linha 13.

**RED e mutantes**

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v relatorios.tests.test_lavratura_parcial` teve duas falhas na base pelo motivo esperado: `sem_lavratura` em vez de `sem lavratura`. Com a cura, os seis testes passaram. Restaurar `_fonte = 'sem_lavratura'` em memória reproduziu as duas falhas. `app/relatorios/tests/test_lavratura_parcial.py:80`, `app/relatorios/tests/test_lavratura_parcial.py:96`, `app/relatorios/cartao_pela_celula.py:337`.
- Para o smoke, remover o filtro de status em `saldo_banco_da_rescisao` deve fazer aparecer `32,25 h` do fechamento aberto em vez de `-6,75 h` do aprovado. Remover o link **Emissões deste colaborador** deve fazer o smoke falhar ao iniciar a abertura do histórico. Restaurar o rótulo cru deve falhar nas verificações da posição e do PDF. `app/folha/services/rescisao.py:74`, `app/core/tests/test_smoke_clique_rescisao.py:99`, `app/core/tests/test_smoke_clique_rescisao.py:70`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_posicao.html:3`, `app/folha/tests/test_rescisao.py:239`.
- A tentativa local do teste integrado e do smoke parou na importação do Django. RED e mutantes integrados, smoke Chromium, CHECK-DE-TELA 10×200, inteira e opus final desta volta seguem `[nao verificado]`. `app/folha/tests/test_rescisao.py:7`, `app/core/tests/test_smoke_clique_rescisao.py:8`, `app/folha/tests/test_rescisao.py:795`.

**Quem mais lê**

- Além da posição e do PDF, o censo confirmou a ficha, a API e a porta de medição do export. A leitura do saldo gravado também chega ao PDF pela mesma função usada na posição. `app/colaboradores/services/ficha.py:211`, `app/api/views.py:1655`, `app/folha/porta_export.py:269`, `app/folha/services/rescisao.py:125`, `app/relatorios/pdf_espelho.py:795`.

## 05/12 19:20 · sessao 7cac7fdcd166 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado | proximo: colher no RELATO e aguardar aval de mao unica para cura | onde: app/docs/RELATO.md:107  
leis lidas: LEI-AKITA 2, 7, 8 e 9 (`CLAUDE.md:14–16`, `CLAUDE.md:26–31`), mão única (`CLAUDE.md:152–160`), L-002 e L-003 (`app/docs/LEIS.md:60–61`).

`anexo:N` aponta para a linha do dado raspado, contando o cabeçalho `sonda_leitura` como linha 1 e a linha em branco como linha 2. O `c66_ler/r.md` e o fonte da `sonda.py` estão indisponíveis na cópia. A identidade byte a byte da sonda com a etapa anterior fica [nao verificado]. O despacho está em `app/docs/RELATO.md:107`.

## 1. Caso literal — col246, empresa 2, 01/11/2026

**Caminho provado: vivo com `cobrar` sem ação.** O chamado `36424`, ligado à célula `136215`, tem `status=em_analise`, `resolvido_em=null`, `fio_vivo=true`, `na_fila=true` e `verbo=cobrar`. A tarefa lê `verbos={"36424":"cobrar"}`. Os quatro marcos têm `lampada=true`, `vencido=true`, `razao=aceso`, `pergunta_id=null` e `acoes=[]`. A tarefa encerra a leitura de cada marco aceso antes de procurar a pergunta e exclui `cobrar` dos verbos residuais que dão dono. O resultado publicado é `fio=nada`, `fio_da_porta=nada`, `porta=null`, `nao_sei=false` e `resolver=false`. O `status=ok` também fica fora dos status que oferecem **Resolver dia**. (`anexo:4–5`, `anexo:16`, `app/chamados/services/tarefa_do_dia.py:299–314`, `app/chamados/services/tarefa_do_dia.py:832–851`, `app/chamados/services/tarefa_do_dia.py:879–894`, `app/colaboradores/services/calendario.py:94–104`)

| Outro caminho candidato | O que a saída prova |
|---|---|
| Chamado encerrado | `36322` e `36324` têm `status=resolvido`, `resolvido_em` preenchido e `fio_vivo=false`. O único chamado no mapa de verbos da tarefa é `36424`, em análise. (`anexo:5`, `anexo:14–16`, `app/chamados/services/tarefa_do_dia.py:804–817`) |
| Pergunta carimbada ou disputa fechada | `52482` tem `materializada_em` preenchido, `via=celula_absolveu`, `fato_no_espelho=true` e `viva_c6=false`. A disputa `7755` tem `fechada_em` preenchido e `pode_fechar_c7=false`. `52485` e `52715` seguem `viva_c6=true`, com `materializada_em=null` e `validada_em=null`. O app põe ambas no histórico e retorna `pendentes=[]`, pois exige disputa aberta para publicar pendência. `52715` também aparece em `vivas_apos_fecho` de `36424`. (`anexo:9–13`, `anexo:16`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/juizes.py:1614–1621`) |
| Canal ausente ou oculto | A ausência de **porta publicada pela tarefa** está provada por `porta=null` e `nao_sei=false`. Ocultação na interface [nao verificado]. (`anexo:5`, `app/chamados/services/tarefa_do_dia.py:879–889`) |
| Retrato gravado ou legado | No retrato `10`, `gravado` e `leitura_atual` coincidem em `status=fora`, `motivo=furo_espelho`, `fio=fio_gravado=ninguem`, `dono=sem_acao_disponivel`, `acoes=[]` e `n_portas=0`. A tarefa atual também retorna sem porta. Origem legada [nao verificado]. (`anexo:5`, `anexo:7`, `app/folha/fora_da_folha.py:70–91`, `app/folha/retrato_folha.py:228–232`) |

A célula `136215` está `trancada=false`, com veredito lavrado `cobranca_indevida`, protesto `COBRANCA_SEM_FURO` e retenção `espelho_cobranca_indevida`. O `furo_espelho` é o motivo exibido no retrato. A célula 136215 está na janela **21/10–20/11** e no recorte de vereditos acusadores; o invariante estrito da O66 seleciona `furo` e `cobrado` na janela corrente. (`anexo:4`, `anexo:6–8`, `app/folha/export.py:1366–1373`, `app/folha/export.py:1426–1430`, `app/escala/models.py:1780–1781`, `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:82–89`)

## 2. Contadores em 05/12/2026

A borda da sonda é **19:16:36 −03:00**. As empresas 2, 3 e 4 estão ativas na janela **21/11–20/12/2026**. `universo` conta células por veredito no recorte; `ninguem` e `sem_rota` são os numeradores publicados e coincidem com `por_fio.nada` em todas as linhas do anexo. A soma de `por_fio` fecha com `universo` em cada linha. O código do contador O66 usa a rota publicada pela tarefa e tem esperado **0**. (`anexo:3`, `anexo:17–49`, `app/ponto/janelas.py:71–74`, `app/chamados/services/furo_sem_canal.py:82–112`)

### `o66_competencia_corrente` — células `furo` ou `cobrado` na janela corrente

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:17` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:18` |
| **2** | **total** | **744** | **8** | **8** | admin 126, colab 610, nada 8 | `anexo:19` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:28` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:29` |
| **3** | **total** | **105** | **0** | **0** | admin 34, colab 71 | `anexo:30` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:39` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:40` |
| **4** | **total** | **31** | **10** | **10** | admin 11, colab 10, nada 10 | `anexo:41` |

**IDs do numerador** em pares `(célula, colaborador)`. Os pares de `furo` são também os pares de `total` da O66 em cada empresa. (`anexo:17–19`, `anexo:28–30`, `anexo:39–41`)

- **Empresa 2:** `(147016,970)`, `(147018,970)`, `(147020,970)`, `(147022,970)`, `(147024,970)`, `(147026,970)`, `(147028,970)`, `(148396,354)`. (`anexo:17`, `anexo:19`)
- **Empresa 3:** `[]`. (`anexo:28–30`)
- **Empresa 4:** `(158198,510)`, `(158199,510)`, `(158200,510)`, `(158201,510)`, `(158202,510)`, `(158205,510)`, `(158206,510)`, `(158207,510)`, `(158208,510)`, `(158209,510)`. (`anexo:39`, `anexo:41`)

### `acusadoras_competencia_aberta` — células dos sete `VEREDITOS_ACUSAM` na janela corrente

As sete classes abaixo são as da tupla `CelulaDia.VEREDITOS_ACUSAM`. (`app/escala/models.py:1780–1781`)

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:20` |
| 2 | `discordante` | 4 | 1 | 1 | admin 1, colab 2, nada 1 | `anexo:21` |
| 2 | `indefinida` | 181 | 0 | 0 | admin 12, colab 169 | `anexo:22` |
| 2 | `cobranca_indevida` | 3 | 1 | 1 | admin 2, nada 1 | `anexo:23` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:24` |
| 2 | `nunca_bateu` | 168 | 162 | 162 | admin 1, colab 5, nada 162 | `anexo:25` |
| 2 | `fato_em_ausencia` | 11 | 0 | 0 | admin 11 | `anexo:26` |
| **2** | **total** | **1111** | **172** | **172** | admin 153, colab 786, nada 172 | `anexo:27` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:31` |
| 3 | `discordante` | 6 | 1 | 1 | colab 5, nada 1 | `anexo:32` |
| 3 | `indefinida` | 22 | 0 | 0 | colab 22 | `anexo:33` |
| 3 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:34` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:35` |
| 3 | `nunca_bateu` | 8 | 8 | 8 | nada 8 | `anexo:36` |
| 3 | `fato_em_ausencia` | 0 | 0 | 0 | `{}` | `anexo:37` |
| **3** | **total** | **141** | **9** | **9** | admin 34, colab 98, nada 9 | `anexo:38` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:42` |
| 4 | `discordante` | 0 | 0 | 0 | `{}` | `anexo:43` |
| 4 | `indefinida` | 0 | 0 | 0 | `{}` | `anexo:44` |
| 4 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:45` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:46` |
| 4 | `nunca_bateu` | 0 | 0 | 0 | `{}` | `anexo:47` |
| 4 | `fato_em_ausencia` | 1 | 0 | 0 | admin 1 | `anexo:48` |
| **4** | **total** | **32** | **10** | **10** | admin 12, colab 10, nada 10 | `anexo:49` |

**IDs do numerador das acusadoras**

- **Empresa 2:** os oito pares de `furo` da O66, `(152242,442)` em `discordante`, `(141956,369)` em `cobranca_indevida` e os 162 pares de `nunca_bateu` abaixo. O total é 172 pares. (`anexo:20–27`)
- **Empresa 3:** `(145182,911)` em `discordante`. Em `nunca_bateu`, `(157446,144)`, `(157448,144)`, `(157450,144)`, `(157452,144)`, `(157454,144)`, `(157456,144)`, `(157458,144)`, `(157460,144)`. (`anexo:32`, `anexo:36`, `anexo:38`)
- **Empresa 4:** os mesmos dez pares de `furo` da O66. (`anexo:39`, `anexo:42–49`)

**Empresa 2, `nunca_bateu`** — cada linha traz o ID do colaborador seguido dos IDs das células. (`anexo:25`, `anexo:27`)

```text
 574 | 96861 96862 96863 96864 96865 96866 96868 96869 96870 96871 96872 96873
 216 | 124463 124464 124465 124470 126780 126781 126782 126783
1049 | 144377 144379 144381 144383 144385 144387 144389
1033 | 145026 145027 145028 145029 145030 145031 145032 145033 145034 145035 145036 145037 145038 145039 145040
1029 | 145216 145218 145220
1027 | 145737 145739 145741 145743 145745 145747 145749
1025 | 145918 145919 145920 145921 145922 145925 145926 145927 145928 145929
1009 | 146066 146068
1016 | 146126 146128 146130 146132
 186 | 146868 146869 146870 146871 146875 146876 146877 146878
 209 | 150956 150958 150960 150962 150964 150966 150968 150970
 225 | 151707 151709 151711 151713 151715 151717 151719
 257 | 151828 151829 151830 151831 151832 151835 151836 151837 151838 151839
 291 | 151886 151888 151890 151892 151894 151896 151898
 312 | 152326 152328 152330 152332 152334 152336 152338 152340
 650 | 152417 152419 152421 152423 152425 152427 152429
 393 | 152536 152538 152540 152542 152544 152546 152548
 268 | 153886 153888 153890 153892 153894 153896 153898 153900
 298 | 154967 154976 154977 154978 154979 154980
 534 | 154996 154997 154998 154999 155000 155001 155002 155003 155004 155005 155006 155007 155008 155009 155010
1072 | 159118 159119
1073 | 159136
```

## 3. Execução da sonda

O anexo chega ao último total da empresa 4 sem erro ou traceback visível. O código de saída `rc` fica [nao verificado]. (`anexo:1–49`, `bin/sonda_leitura.sh:241–251`)

## 05/12 19:18 · sessao f6720d0dd3fc · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: sessão rodar a sonda na SOMBRA, primeiro na main e depois na obra | onde: app/folha/tests/test_rescisao.py:787
leis lidas: CHECK-DE-TELA-NA-BRECHA-1911-0150 (app/docs/CORTES.md:619) | avais UI-RESCISAO-CONSTROI-0512-0020 e 0025 (app/docs/PROMPTS.md:3522–3523)

O aval 0025 substitui o 0020 e inclui `CHECK-DE-TELA 10x200` no PRONTO. Os ponteiros registram a sigla como etapa da fila. O teste da obra dá sentido aos dois números no código: compara lista e histórico com **10 e 200 pessoas**, com uma emissão por pessoa na fixture, e testa também a segunda página do histórico. [app/docs/PROMPTS.md:3522–3523] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:3] [logs/UI-RESCISAO/PROXIMO.anterior_0921.md:19] [app/folha/tests/test_rescisao.py:787–829]

[nao verificado] leitura: na SOMBRA, fazer **10 repetições por tela em cada carga de 10 e 200 colaboradores com data de desligamento registrada**. Usar as emissões já existentes desses colaboradores. A disponibilidade das duas cargas, de uma segunda página preenchida e de um PDF arquivado segue [nao verificado].

| Tela ou função | Caminho real |
|---|---|
| Índice `/folha/` e abertura do drawer | `folha.views.index` renderiza o botão. `views_rescisao.drawer` abre o painel com a primeira página de `rescisao.lista`. [app/folha/views.py:463] [app/templates/folha/index.html:14–16] [app/folha/views_rescisao.py:29–31] |
| Lista de desligamentos | `views_rescisao.lista` → `rescisao.lista` → `com_estado_do_desligamento` e `_pagina`. A lista seleciona quem tem `data_demissao` preenchida e exibe o estado do desligamento. [app/folha/views_rescisao.py:37–39] [app/folha/services/rescisao.py:35–51] [app/colaboradores/services/desligamento.py:103–117] |
| Busca por CPF ou nome completo | `views_rescisao.busca` recebe POST. A sonda chama `rescisao.buscar` diretamente e renderiza o fragmento. O serviço busca CPF normalizado ou formatado e nome completo por igualdade sem distinção de maiúsculas. [app/folha/views_rescisao.py:42–47] [app/folha/services/rescisao.py:19–32] |
| Posição | `views_rescisao.posicao` → `rescisao.posicao`, que usa a janela da competência até a data de desligamento e lê espelho, saldo gravado, faltas, ausências e férias. [app/folha/views_rescisao.py:53–57] [app/folha/services/rescisao.py:12–16, 89–137] |
| Histórico paginado e PDF arquivado | `views_rescisao.historico` → `rescisao.historico` → `rescisao.registros`, com filtros opcionais por colaborador e período. `views_rescisao.arquivo` lê o PDF já guardado. [app/folha/views_rescisao.py:63–78, 105–111] [app/folha/services/rescisao.py:54–68] |
| Prévia PDF | `views_rescisao.pdf` → `gerar_pdf_espelho_livre` → `_gerar_pdf_espelho_informacional_bytes` → `registrar_emissao_pdf`. A sonda mede a seleção, a validação e a geração em memória. O `INSERT` da emissão fica fora da medida. [app/folha/views_rescisao.py:87–102] [app/relatorios/services.py:101–116] [app/relatorios/pdf_espelho.py:783–820] [app/relatorios/pdf_base.py:92–103] |

O índice existe nas duas árvores. As rotas de rescisão, da abertura do drawer ao PDF, estão na obra e saem como `ausente na main` na comparação. O Gerar TXT ficou pendente segundo o ponteiro da obra. [app/folha/urls.py:7–14 (obra)] [app/folha/urls.py:6–30 (main)] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:2–3]

[nao verificado] A sessão pode iniciar o `sonda.py` de fora das cópias com `python -B - < /caminho/fora/sonda.py`, a partir do `app/` de cada árvore e no ambiente da SOMBRA. O arquivo abre o Django shell com os settings `config.settings.sombra`. A inicialização suprime os logs em arquivo e usa URLs de estáticos sem manifesto, pois os settings SaaS criam `/app/logs` e configuram o backend com manifesto. [app/config/settings/sombra.py:27–29, 47–51] [app/config/settings/saas.py:109–118, 136–142, 160–167]

[nao verificado] `consultas` é o máximo observado nas dez repetições e `n` é o número de repetições concluídas. O mesmo superusuário existente é usado em toda a execução. Cada coorte é um recorte por PK dos desligamentos mais recentes, aplicado sobre o seletor real de visibilidade. O índice usa seu escopo normal. A sonda e as medidas ficam [nao verificado] até a sessão executar nas duas árvores. [nao verificado]

```python
import logging
import os
import re
import sys
from contextlib import redirect_stderr, redirect_stdout, suppress
from importlib import import_module
from io import StringIO
from statistics import median
from time import perf_counter_ns
from unittest.mock import patch


REPETICOES = 10
CARGAS = (10, 200)
SETTINGS_SOMBRA = "config.settings.sombra"

ROTAS = {
    "drawer": "rescisao_drawer",
    "lista": "rescisao_lista",
    "busca_cpf": "rescisao_busca",
    "busca_nome": "rescisao_busca",
    "posicao": "rescisao_posicao",
    "historico_p1": "rescisao_historico",
    "historico_p2": "rescisao_historico",
    "preview_pdf": "rescisao_pdf",
    "pdf_arquivado": "rescisao_arquivo",
}

saida = sys.stdout
pendentes = dict.fromkeys(
    ["folha"] + [f"{tela}_{carga}" for carga in CARGAS for tela in ROTAS]
)


class RollbackSonda(Exception):
    pass


def linha(tela, consultas, mediana="-", maximo="-", n=0):
    print(f"{tela}|{consultas}|{mediana}|{maximo}|{n}", file=saida, flush=True)
    pendentes.pop(tela, None)


def sem_medida(tela, motivo):
    linha(tela, f"CHECK-DE-TELA nao medido: {motivo}")


def falha_sem_dados(tipo, _valor, _trilha):
    for tela in tuple(pendentes):
        sem_medida(tela, f"execucao interrompida ({tipo.__name__})")


def medir(conexao, tela, executar):
    from django.test.utils import CaptureQueriesContext

    consultas = []
    tempos = []
    for _ in range(REPETICOES):
        conexao.queries_log.clear()
        with CaptureQueriesContext(conexao) as captura:
            inicio = perf_counter_ns()
            resposta = executar()
            fim = perf_counter_ns()
        consultas.append(len(captura))
        conexao.queries_log.clear()
        if getattr(resposta, "status_code", 200) != 200:
            sem_medida(tela, f"HTTP {resposta.status_code}")
            return
        tempos.append((fim - inicio) / 1_000_000)

    linha(tela, max(consultas), f"{median(tempos):.3f}",
          f"{max(tempos):.3f}", len(tempos))


def telas(conexao):
    from django.contrib.auth import get_user_model
    from django.shortcuts import get_object_or_404
    from django.template.loader import render_to_string
    from django.test import RequestFactory
    from django.urls import reverse
    from django.utils import timezone
    from folha.urls import urlpatterns

    views = {rota.name: rota.callback for rota in urlpatterns}
    for carga in CARGAS:
        for tela, rota in ROTAS.items():
            if rota not in views:
                linha(f"{tela}_{carga}", "ausente na main")

    ator = (get_user_model().objects.filter(is_active=True, is_superuser=True)
           .order_by("-is_staff", "pk").first())
    if ator is None:
        for tela in tuple(pendentes):
            sem_medida(tela, "sem superusuario ativo")
        return

    fabrica = RequestFactory()

    def requisicao(rota, parametros=None, **chaves):
        caminho = reverse(f"folha:{rota}", kwargs=chaves or None)
        request = fabrica.get(
            caminho, data=parametros or {}, secure=True,
            HTTP_HOST="juliani.hasner.com.br",
        )
        request.user = ator
        return request

    def medir_get(tela, rota, parametros=None, **chaves):
        medir(conexao, tela, lambda: views[rota](
            requisicao(rota, parametros, **chaves), **chaves
        ))

    medir_get("folha", "index")
    if "rescisao_drawer" not in views:
        return

    from chamados.veredito_lavrado import _hoje
    from colaboradores.mixins import get_colaboradores_visiveis
    from folha import views_rescisao
    from folha.services import rescisao
    from relatorios.models import RegistroPDFAuditavel
    from relatorios.pdf_espelho import _gerar_pdf_espelho_informacional_bytes
    from relatorios.services import recusa_por_data_final

    agora = timezone.now()
    hoje = _hoje(agora)
    amostra = list(
        get_colaboradores_visiveis(ator)
        .filter(data_demissao__isnull=False)
        .order_by("-data_demissao", "pk")
        .values_list("pk", "data_demissao", "nome", "cpf")[:max(CARGAS)]
    )

    modelo = RegistroPDFAuditavel._meta
    with conexao.cursor() as cursor:
        cursor.execute(
            "SELECT column_name FROM information_schema.columns "
            "WHERE table_schema = current_schema() AND table_name = %s",
            [modelo.db_table],
        )
        colunas = {nome for (nome,) in cursor.fetchall()}
    historico_disponivel = {campo.column for campo in modelo.local_fields} <= colunas

    for carga in CARGAS:
        coorte = amostra[:carga]
        if len(coorte) < carga:
            for tela in ROTAS:
                sem_medida(f"{tela}_{carga}", f"carga disponivel {len(coorte)}")
            continue

        ids = [item[0] for item in coorte]
        alvo_pdf = next((item[0] for item in coorte if item[1] < hoje), None)
        alvo_posicao = alvo_pdf if alvo_pdf is not None else ids[0]
        termo_nome = next((nome for _, _, nome, _ in coorte if nome and nome.strip()), "")
        termo_cpf = next(
            (cpf for _, _, _, cpf in coorte
             if cpf and re.fullmatch(r"[0-9]{11}", cpf)),
            "",
        )

        def visiveis_da_coorte(usuario):
            return get_colaboradores_visiveis(usuario).filter(pk__in=ids)

        def busca(termo):
            encontrados = rescisao.buscar(visiveis_da_coorte(ator), termo)
            return render_to_string(
                "folha/_rescisao_busca.html", {"encontrados": encontrados},
                request=requisicao("rescisao_busca"),
            )

        def preview():
            colaborador = get_object_or_404(
                visiveis_da_coorte(ator).select_related("empresa"),
                pk=alvo_pdf, data_demissao__isnull=False,
            )
            inicio, fim, _ = rescisao.periodo_da_rescisao(colaborador)
            if recusa_por_data_final(fim, hoje):
                raise RuntimeError("periodo recusado")
            return _gerar_pdf_espelho_informacional_bytes(
                colaborador, inicio, fim, por=ator, origem=rescisao.ORIGEM_RESCISAO,
                agora=agora, hoje=hoje,
            )

        with patch.object(views_rescisao, "get_colaboradores_visiveis",
                          visiveis_da_coorte):
            medir_get(f"drawer_{carga}", "rescisao_drawer")
            medir_get(f"lista_{carga}", "rescisao_lista", {"pagina": 1})
            for tela, termo in (("busca_cpf", termo_cpf), ("busca_nome", termo_nome)):
                if termo:
                    medir(conexao, f"{tela}_{carga}", lambda: busca(termo))
                else:
                    sem_medida(f"{tela}_{carga}", "sem termo utilizavel")

            medir_get(f"posicao_{carga}", "rescisao_posicao", colaborador_id=alvo_posicao)
            if alvo_pdf is None:
                sem_medida(f"preview_pdf_{carga}", "sem desligamento ate ontem na coorte")
            else:
                medir(conexao, f"preview_pdf_{carga}", preview)

            if not historico_disponivel:
                for tela in ("historico_p1", "historico_p2", "pdf_arquivado"):
                    sem_medida(f"{tela}_{carga}", "schema de emissoes indisponivel")
                continue

            registros = list(
                rescisao.registros(visiveis_da_coorte(ator))
                .order_by("-gerado_em", "-pk")
                .values_list("pk", flat=True)[:rescisao.POR_PAGINA + 1]
            )
            medir_get(f"historico_p1_{carga}", "rescisao_historico", {"pagina": 1})
            if len(registros) > rescisao.POR_PAGINA:
                medir_get(f"historico_p2_{carga}", "rescisao_historico", {"pagina": 2})
            else:
                sem_medida(f"historico_p2_{carga}", "sem segunda pagina preenchida")
            if registros:
                medir_get(f"pdf_arquivado_{carga}", "rescisao_arquivo", registro_id=registros[0])
            else:
                sem_medida(f"pdf_arquivado_{carga}", "sem emissao arquivada na coorte")


def sondar():
    from django.conf import settings
    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    banco = connection.settings_dict
    if (settings.SETTINGS_MODULE != SETTINGS_SOMBRA
            or not settings.HASNER_SOMBRA
            or (banco["NAME"], banco["HOST"]) != ("sombra", "sombra_db")
            or connection.in_atomic_block):
        raise RuntimeError("ambiente da sonda invalido")

    with suppress(RollbackSonda), schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("banco ou schema invalido")
        telas(connection)
        raise RollbackSonda


def iniciar_shell():
    import django
    from django.core.management import call_command

    if os.environ.setdefault("DJANGO_SETTINGS_MODULE", SETTINGS_SOMBRA) != SETTINGS_SOMBRA:
        raise RuntimeError("settings da sombra obrigatorios")
    os.environ["POSTGRES_DB"] = "sombra"

    def impedir_mkdir(caminho, *args, **kwargs):
        if os.fspath(caminho) != "/app/logs":
            raise RuntimeError("mkdir inesperado nos settings")

    with patch.object(os, "makedirs", impedir_mkdir):
        sombra = import_module(SETTINGS_SOMBRA)
    sombra.LOGGING_CONFIG = None
    sombra.ROOT_URLCONF = "config.urls"
    sombra.STORAGES = {
        **sombra.STORAGES,
        "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
    }

    django.setup()
    call_command("shell", command="from __main__ import sondar; sondar()",
                 no_imports=True, verbosity=0)


if __name__ == "__main__":
    sys.dont_write_bytecode = True
    sys.excepthook = falha_sem_dados
    logging.disable(logging.CRITICAL)
    print("tela|consultas|ms_mediana|ms_max|n", file=saida, flush=True)
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        iniciar_shell()
```

## 05/12 19:15 · sessao 08df96f2dad2 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda de leitura e confrontar retrato, tarefa e trilha do chamado 36424 | onde: app/chamados/services/tarefa_do_dia.py:832
leis lidas: O66 `app/docs/BACKLOG.md:1520`, LEI-AKITA 2, 7, 8 e 9 `CLAUDE.md:14` `CLAUDE.md:26` `CLAUDE.md:29` `CLAUDE.md:31`, L1, L2 e L4 `app/docs/LEIS-UI.md:12` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:39`, LEI-C17-UM-JUIZ `app/docs/PROMPTS.md:2007`, C7 `app/chamados/models.py:2078`, L-051 `app/docs/LEIS.md:92`, L-130 `app/docs/LEIS.md:151`, protocolo de leitura `CLAUDE.md:147` e `bin/codex_pergunta.sh:21`. Literal do aval `[nome]-E-ROTA-0512-1905`, item 2, na cópia [nao verificado].

## 1. Por que a célula pode ficar sem ação

**O caminho mais bem sustentado para `246 / 2 / 01/11/2026` é uma cobrança viva que a tarefa deixou sem rota.** A leitura anterior registrou célula `136215`, motivo diário `espelho_cobranca_indevida`, chamado `36424` com verbo `cobrar` e status do dia `ok`. O retrato de 29/11 registrou `fora / furo_espelho / ninguem / acoes=[]`. Outra leitura registrou `marcos_acesos=None`, pergunta `52715` viva no C6 e recusa de fechar o chamado por `pergunta_viva_na_competencia_aberta`. Nesse registro, o fechador identificado **recusou** o ato. O estado atual dos três IDs [nao verificado]. `app/docs/RELATO.md:18046` `app/docs/RELATO.md:19819` `app/docs/RELATO.md:19989`

| Passo | Código e efeito |
|---|---|
| A célula acusa | O cartório separa chamados em `VIVOS` dos que têm `fio_vivo`. Em dia de trabalho, `_protesta` mantém o chamado na classificação quando `marcos_acesos` devolve `None`. Essa resposta ocorre, por exemplo, quando falta marco nomeado, tipo ou lâmpada correspondente. Com todos os marcos do dia casados, realizado suficiente e chamado acusador, o supra-juiz dá `COBRANCA_SEM_FURO`. O mapa dá `cobranca_indevida`, e a lavra registra os IDs acusadores. `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1499` `app/ponto/services/lastro.py:153` `app/ponto/supra_juiz.py:476` `app/escala/models.py:1622` `app/ponto/services/cartorio.py:1906` |
| A Folha retém | `cobranca_indevida` integra `VEREDITOS_ACUSAM`. A retenção lê o veredito lavrado e pode publicar `espelho_cobranca_indevida` no dia. `classificar_export` publica `furo_espelho` na linha da pessoa. `app/escala/models.py:1780` `app/folha/export.py:1366` `app/folha/export.py:1404` `app/folha/export.py:1426` `app/folha/export.py:1086` |
| O cartório cala nova cobrança | `_cala_emissao` aceita a simples presença de um chamado vivo no dia. O outro braço é o piso da emissão automática. Os portões de abertura exigem os códigos de furo aplicáveis, além das condições de vínculo, afastamento e marcos. `COBRANCA_SEM_FURO` entra no braço de reconciliação. `app/ponto/services/cartorio.py:1619` `app/ponto/services/cartorio.py:1783` `app/ponto/services/cartorio.py:1803` `app/ponto/services/cartorio.py:1818` `app/ponto/services/cartorio.py:1869` |
| A fábrica pode ficar sem pergunta nova | `motivos_a_perguntar` lê adesão, dia de trabalho, situação, teto, veredito, parcial só lista e identidade já perguntada. `motivos_pela_ata` só oferece motivo para marco faltante e vencido. O escritor é `perguntar_pela_celula`, chamado pelo cartório no `apply_`. O repasse de um chamado existente também passa por `motivo_fora_da_fabrica`. Assim, uma célula acusadora com todos os marcos atendidos pode ter pergunta antiga e lista de motivos novos vazia. `app/chamados/services/fabrica_da_celula.py:35` `app/chamados/services/fabrica_da_celula.py:52` `app/chamados/services/fabrica_da_celula.py:92` `app/chamados/services/fabrica_da_celula.py:139` `app/chamados/services/fabrica_da_celula.py:178` `app/ponto/services/cartorio.py:1058` `app/chamados/services/disputa_emissao.py:761` |
| O juiz da tarefa deixa o dia sem rota | Marco aceso em dia de trabalho encerra o julgamento daquela instância antes de expor sua pergunta. A porta do colaborador exige ação `RESPONDER` e pendência no app. A do admin exige ação alcançável. O residual `cobrar` é excluído. O calendário só oferece Resolver dia para os status previstos no seu predicado. Para `espelho_cobranca_indevida`, o destino depende de o próprio chamado acusador aparecer na fila publicada da tarefa. `app/chamados/services/tarefa_do_dia.py:299` `app/chamados/services/tarefa_do_dia.py:817` `app/chamados/services/tarefa_do_dia.py:832` `app/chamados/services/tarefa_do_dia.py:762` `app/colaboradores/services/calendario.py:94` `app/folha/portas_retencao.py:54` `app/folha/portas_retencao.py:77` `app/folha/portas_retencao.py:112` |
| O leitor declara `ninguem` | `porta_da_tarefa` devolve `None` na ausência conhecida de rota. `_fio_da_porta` lê `nada`, `_grupo` dá D se todos os dias derem `nada`, e `_fio_cru` grava `ninguem`. O mesmo `_fio_cru` também dá `ninguem` para `furo_espelho` sem letra de grupo. `fio_da_linha` lê o gravado ou usa essa regra para o legado, e `dono_da_linha` mostra `sem_acao_disponivel` para o fio `ninguem` com dia passado. `nao_sei` tem grupo e balde próprios. `app/chamados/services/tarefa_do_dia.py:879` `app/folha/fora_da_folha.py:86` `app/folha/fora_da_folha.py:94` `app/folha/retrato_folha.py:214` `app/folha/retrato_folha.py:389` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:526` |

### Caminhos candidatos e como distingui-los

- **Vivo, com `cobrar`, sem ação publicada.** Procurar `36424` em `VIVOS`, `cobrar` no mapa, lâmpadas acesas na tarefa e ausência de rota. O C6 pode considerar `52715` viva enquanto a tarefa deixa de oferecer uma ação para ela. A leitura histórica registrou também que `cobranca_indevida` tirou a pergunta do seletor E2. O teste que usa o literal `246 / 01/11` verifica que `cobrar` sozinho deixa o balde sem ação e que um `decidir` de outro chamado não dá destino causal à cobrança acusadora. `app/docs/RELATO.md:19989` `app/chamados/reconciliador.py:750` `app/chamados/services/tarefa_do_dia.py:305` `app/chamados/services/tarefa_do_dia.py:832` `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14`
- **Chamado realmente encerrado.** `_gravar_estado` escreve estado, instante, via e trilha. `encerrar` pela via `cascade` e `cancelar` consultam a guarda da pergunta viva. `reconciliar`, via `sistema`, consulta também a premissa e a conversa antes da guarda de reata. A premissa pode liberar por marco aceso, marco inexistente, pai vivo ou cobrança sobrevivente do dia. A trilha e `via_encerramento` distinguem esses atos da via humana e da tranca. Se houve fecho, a recusa de reabertura e a presença de um sucessor separam terminal sem reposição de deduplicação com sobrevivente. `app/chamados/models.py:214` `app/chamados/models.py:306` `app/chamados/catalogo/motor.py:87` `app/chamados/models.py:669` `app/chamados/models.py:692` `app/chamados/models.py:785` `app/chamados/models.py:841` `app/chamados/models.py:1320` `app/chamados/models.py:1386` `app/chamados/models.py:1772`
- **Pergunta carimbada ou disputa fechada.** O E2 carimba `celula_absolveu` a partir de seu seletor e do C6. A resolução por chamado pode carimbar pela via que o fato sustenta, inclusive `completude_turno` ou `chamado_encerrado`. `DisputaSupervisao.fechar` tem vias próprias, e o fecho automático de “nada a perguntar” consulta `pode_fechar`. Comparar via, materialização, validação e C6 distingue carimbo efetivo de pergunta ainda viva. `app/chamados/reconciliador.py:701` `app/chamados/reconciliador.py:750` `app/chamados/juizes.py:1565` `app/chamados/juizes.py:1974` `app/chamados/services/disputa_emissao.py:2247` `app/chamados/models.py:2078` `app/chamados/services/disputa_emissao.py:1290`
- **Canal ausente desde a emissão, ou oculto da fila.** Códigos do cartório, piso, veto de régua ou célula, parcial só lista e motivos da fábrica distinguem a ausência de emissão. `arquivo.silenciar` pode retirar um chamado da fila durante a vigência do silêncio mantendo o estado. A tranca é outra via. O arquivador Q2-JA ainda silencia chamados, e o bloco que fechava disputa por conversa parada foi removido. `app/ponto/services/cartorio.py:417` `app/ponto/services/cartorio.py:1783` `app/ponto/services/furos_vetados.py:30` `app/ponto/marcos.py:122` `app/chamados/services/arquivo.py:141` `app/chamados/services/painel.py:188` `app/chamados/models.py:1789` `app/chamados/management/commands/arquivar_competencia_encerrada.py:61` `app/chamados/management/commands/arquivar_competencia_encerrada.py:275`
- **Retrato gravado ou legado.** Se a linha gravada diz `ninguem` e a leitura atual publica rota, a diferença está entre a lavra e a leitura atual. Uma linha antiga sem `dono` válido também pode ler `ninguem` pela regra do legado. Se a leitura atual retorna `nao_sei`, há desconhecimento identificado pelo juiz. `app/folha/models.py:293` `app/folha/models.py:315` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:1270` `app/chamados/services/tarefa_do_dia.py:879`

## 2. Sonda só leitura

A sonda usa a competência que contém **HOJE** pelo corte de cada empresa. `o66_competencia_corrente` usa o universo do contador instalado, `furo` e `cobrado` nas empresas ativas. `sem_rota` é o numerador do O66, que pode incluir `nao_sei`. O recorte `acusadoras_competencia_aberta` cobre todas as classes de `VEREDITOS_ACUSAM`, inclusive `cobranca_indevida`, e consulta a tranca e o juiz de competência fechada para a célula. `ninguem` conta a ausência conhecida de porta. Cada total e sua distribuição saem da mesma lista de células julgadas, com os pares de IDs no numerador. O contador instalado expõe apenas o agregado da frota, sem parâmetro de empresa. `app/ponto/janelas.py:71` `app/chamados/services/furo_sem_canal.py:41` `app/chamados/services/furo_sem_canal.py:64` `app/chamados/services/furo_sem_canal.py:90` `app/escala/models.py:1780` `app/chamados/juizes.py:2304` `app/folha/export.py:702` `app/folha/fora_da_folha.py:86`

O conteúdo de `r.md` segue nesta resposta. A sessão executa o bloco pelo envelope, que usa `juliani` e monta a árvore de aplicação em leitura. A sonda mantém autocommit porque a decisão de fechamento pode pedir trava se chamada dentro de `atomic`. O ensaio do cartório usa a janela do literal em modo seco e informa os códigos da passada, enquanto a retenção lê a célula lavrada. Execução no banco e números atuais [nao verificado]. `bin/sonda_leitura.sh:232` `app/chamados/models.py:763` `app/ponto/services/cartorio.py:977` `app/ponto/services/cartorio.py:1120` `app/folha/export.py:1426`

```python
from datetime import date
import json
import logging

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import decidir
from chamados.juizes import (
    FIO_SEM_PORTA, alimentar_fila, dia_do_fato, dia_em_competencia_trancada,
    dia_sem_trabalho, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import _absolvido_pela_celula, qs_perguntas_absolviveis
from chamados.services.disputa_emissao import motivo_fora_da_fabrica
from chamados.services.fabrica_da_celula import (
    dia_nunca_bateu_sem_adesao, motivos_a_perguntar, motivos_pela_ata,
    vencidos_no_instante,
)
from chamados.services.fio import chamado_que_lista
from chamados.services.furo_sem_canal import VEREDITOS_QUE_COBRAM
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, motivos_retencao_celula
from folha.fora_da_folha import _fio_da_porta
from folha.models import RetratoFolha
from folha.retrato_folha import (
    dono_da_linha, fio_da_linha, linha_do_colab, montar_linhas, portas_da_linha,
)
from ponto.janelas import janela_atual
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.marcos import celula_veta_cobranca
from ponto.services import cartorio, lastro
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor
from ponto.status_dia import status_do_dia_lavrado
from ponto.supra_juiz import pode_executar_csf

EMPRESAS = (2, 3, 4)
DIA = date(2026, 11, 1)


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def instante(valor):
    return timezone.localtime(valor).isoformat() if valor is not None else None


def retrato_resumo(linha, hoje):
    if linha is None:
        return None
    return dict(
        status=linha["status"], motivo=linha.get("motivo"),
        classes=linha.get("motivos_por_dia"), datas=linha.get("datas"),
        fio_gravado=linha.get("dono"), fio=fio_da_linha(linha),
        dono=dono_da_linha(linha, hoje=hoje),
        acoes=[a["acao"] for a in (linha.get("acoes") or ())],
        n_portas=len(portas_da_linha(linha, somente_com_destino=True)),
    )


def caso_literal(agora, hoje):
    col = Colaborador.objects.select_related("empresa").filter(pk=246, empresa_id=2).first()
    if col is None:
        emitir("caso", empresa=2, colaborador=246, data=DIA, encontrado=False)
        return

    emp = col.empresa
    ini, fim = janela_atual(DIA, emp)
    cels = list(CelulaDia.objects.filter(colaborador=col, data__range=(ini, fim)).order_by("data"))
    cel = next((c for c in cels if c.data == DIA), None)
    cel_id = cel.pk if cel else None
    emitir(
        "caso", empresa=emp.pk, colaborador=col.pk, data=DIA, celula=cel_id,
        janela=(ini, fim), trancada=dia_em_competencia_trancada(emp, DIA),
        fontes_fechada=competencia_fechada_para_celula(
            emp.pk, fim.month, fim.year, col.pk, fontes=True,
        ),
    )

    carga = carga_da_tarefa([col], DIA, DIA, agora)
    tarefa = tarefa_do_dia(col, DIA, agora, carga=carga)
    porta = porta_da_tarefa(tarefa)
    status = status_do_dia_lavrado(col, DIA, agora=agora)
    emitir(
        "tarefa", fio=tarefa["fio"], fio_da_porta=_fio_da_porta(porta),
        porta=porta, razao=tarefa["razao"], nao_sei=tarefa["nao_sei"],
        verbos=tarefa["verbos"], instancias=tarefa["instancias"],
        status=status["status"], fonte_status=status["fonte"],
        resolver=resolver_dia_oferecido_nas_datas(col, [DIA], agora=agora, carga=carga)[DIA],
    )

    _, retidos = motivos_retencao_celula(col, ini, fim, hoje=hoje, com_dias=True)
    emitir("retencao_do_dia", dias=[r for r in retidos if r["data"] == DIA])
    foto = RetratoFolha.objects.filter(empresa=emp, mes=fim.month, ano=fim.year).first()
    linhas_atuais = montar_linhas(emp, fim.month, fim.year, agora=agora, hoje=hoje)
    atual = next((l for l in linhas_atuais if l["colab"] == col.pk), None)
    emitir(
        "retrato", id=foto.pk if foto else None,
        lavrado_em=instante(foto.lavrado_em) if foto else None,
        gravado=retrato_resumo(linha_do_colab(foto, col.pk), hoje),
        leitura_atual=retrato_resumo(atual, hoje),
    )

    if cel is not None:
        out = cartorio.contadores()
        cartorio.julgar_colab(
            col, cels, hoje=hoje, agora=agora,
            apply_=False, emissor=Emissor(), out=out, forcar=True,
        )
        vinc = vinculo_do_emissor(col, DIA)
        vencidos = vencidos_no_instante(col, cel, hoje, agora)
        emitir(
            "celula_e_emissao", id=cel.pk, veredito=cel.veredito, via=cel.veredito_via,
            julgada_em=instante(cel.julgada_em), protestos=cel.protestos,
            acusadores=(cel.ata or {}).get("chamados_acusadores", ()),
            cods_dry=(out.get("cods") or {}).get(DIA),
            sem_trabalho=dia_sem_trabalho(cel),
            apagados=lastro.marcos_apagados(cel), pendentes=lastro.marcos_pendentes(cel),
            horizonte=cartorio.emissao_no_horizonte(DIA, emp),
            vinculo=vinc.pk if vinc else None, veto_regua=motivo_do_veto(col, vinc, DIA),
            veto_celula=celula_veta_cobranca(col.pk, DIA),
            parcial_so_lista=cartorio.parcial_so_lista(col.pk, DIA, cel.ata, cel.julgada_em, agora),
            sem_adesao=dia_nunca_bateu_sem_adesao(cel),
            vencidos=sorted(vencidos) if vencidos is not None else None,
            motivos_ata=motivos_pela_ata(col, DIA, vencidos=vencidos),
            motivos_a_perguntar=motivos_a_perguntar(cel, hoje, agora, vencidos=vencidos),
        )

    alvo_p = Q(data_evento=DIA) | Q(pk=52715)
    if cel is not None:
        alvo_p |= Q(celula_id=cel.pk)
    perguntas = list(
        PerguntaDisputa.objects.filter(alvo_p, disputa__colaborador=col)
        .select_related("disputa__colaborador", "celula", "chamado_destino")
        .prefetch_related("decisoes").order_by("pk")
    )
    ids_p = {p.pk for p in perguntas}
    app = consulta_do_app(col, agora=agora)
    absolviveis = set(
        qs_perguntas_absolviveis(col, agora=agora)
        .filter(pk__in=ids_p).values_list("pk", flat=True)
    )
    emitir(
        "perguntas", app={k: [p.pk for p in ps if p.pk in ids_p] for k, ps in app.items()},
        e2_candidatas=sorted(absolviveis),
    )
    for p in perguntas:
        ato = DecisaoPergunta.composta(p, agora=agora)
        emitir(
            "pergunta", id=p.pk, disputa=p.disputa_id, celula=p.celula_id,
            ancora=chamado_que_lista(p), motivo=p.motivo, data=p.data_evento,
            viva_c6=pergunta_viva(p, hoje=hoje, agora=agora),
            fato_no_espelho=fato_do_marco_no_espelho(p),
            respondida=pergunta_respondida(ato), via=ato.via_resolucao,
            validada_em=instante(ato.validada_em), materializada_em=instante(ato.materializada_em),
        )

    for d in {p.disputa_id: p.disputa for p in perguntas}.values():
        emitir("disputa", id=d.pk, fechada_em=instante(d.fechada_em),
               pode_fechar_c7=d.pode_fechar(agora=agora))

    ids_cartorio = {ch.pk for ch in cartorio.chamados_que_falam_de_batida(col).get(DIA.isoformat(), ())}
    ids_ch = ids_cartorio | {36424} | {chamado_que_lista(p) for p in perguntas}
    fila = alimentar_fila([cel_id], agora=agora, colab_ids=[col.pk])
    for ch in ChamadoColaborador.objects.filter(colaborador=col).order_by("pk"):
        dia_forte = dia_do_fato(ch, fortes=True)
        if ch.pk not in ids_ch and dia_forte != DIA and (cel_id is None or ch.celula_id != cel_id):
            continue
        motor = decidir(ch.status_local, "RECONCILIAR")
        vivas, reatas = (
            ch._plano_pergunta_viva(motor.novo_estado, agora=agora)
            if motor.permitido else ([], [])
        )
        decisao = ch._decisao_do_fechamento(registrar=False, agora=agora)
        trilha = LogAuditoria.objects.filter(
            modelo="ChamadoColaborador", objeto_id=ch.pk,
            acao__in=("estado_chamado", "fechamento_recusado", "arquivar_chamado"),
        )
        emitir(
            "chamado", id=ch.pk, celula=ch.celula_id, dia_forte=dia_forte,
            no_cartorio=ch.pk in ids_cartorio, status=ch.status_local, via=ch.via_encerramento,
            resolvido_em=instante(ch.resolvido_em), silenciado_ate=instante(ch.silenciado_ate),
            na_fila=ch.pk in fila["fila_ids"], verbo=fila["verbo"].get(ch.pk),
            fio_vivo=fio_vivo(ch.perguntas_que_resolvem.all(), agora=agora),
            marcos_acesos=lastro.marcos_acesos(ch, cel),
            marcos_inexistentes=lastro.marcos_inexistentes(ch, cel),
            e2_absolvido=_absolvido_pela_celula(ch) is not None,
            fora_da_fabrica=motivo_fora_da_fabrica(ch),
            premissa_regularizada=ch.premissa_regularizada(para="folha"),
            pode_executar_csf=pode_executar_csf(ch),
            motor=dict(permitido=motor.permitido, destino=motor.novo_estado),
            gate_premissa=ch._gate_premissa_do_fechamento(registrar=False),
            vivas_apos_fecho=[p.pk for p in vivas],
   

[truncado em 20000 de 23181 caracteres]

## 05/12 19:13 · sessao a74c5ed55ab1 · ROTA-PISTA-PRIMEIRO · censo · origem=Code

RESUMO: achado 1 | proximo: obter carimbos de aceite e inicio por job e historico de ocupacao para medir a fila | onde: bin/suite.sh:542  
leis lidas: LEI-AKITA 8 e 9 (`CLAUDE.md:29`, `CLAUDE.md:31`), ROTA-PISTA-PRIMEIRO (`app/docs/PROMPTS.md:3425`), DESENHO-SEIS item 2 (`app/docs/PROMPTS.md:3435`) e suite-e-pistas (`.claude/skills/suite-e-pistas/SKILL.md:15`).

**E4B `inteira_c22` e SMOKE `inteira_c30s` foram aceitas na `pista`, com estimativas de 335,5 s e 289,5 s.** Nas consultas de rota das duas, a outra pista (`pista3`) registrou `rodando=2`, `fila=0`, `vagas=2`. A espera de aproximadamente 35 min e a ociosidade da `pista3` durante essa espera ficam **[nao verificado]**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` e `ROTA PISTA: host=` de `inteira_c22` às 18:52 e `inteira_c30s` às 18:55 de 05/12.

### Como a rota estima

- `bin/suite.sh` chama `_rota_pista`, que consulta `_rp_estima` na ordem `pista3`, `pista`. Por SSH, `ping` fornece o relógio do host e `estado` fornece os jobs `fim`, `rodando desde` e `na fila`. Se `rodando + fila < 2`, a rota registra vaga imediata e encerra a busca. Nos demais casos, escolhe a menor estimativa elegível. O teto é 1.800 s e pode ser reduzido por `--espera`. `bin/suite.sh:501`, `bin/suite.sh:506`, `bin/suite.sh:514`, `bin/suite.sh:553`, `bin/suite.sh:589`, `bin/suite.sh:595`, `bin/suite.sh:825`.
- `D` é o maior `fim − inicio` válido entre os últimos até cinco IDs `fim` retornados por `estado` **daquele host**. `_rp_estima` chama `espera <id>` para ler os recibos desses IDs e descarta amostras inválidas ou ambíguas. Sem duração positiva, o host fica sem estimativa elegível. `bin/suite.sh:518`, `bin/suite.sh:522`, `bin/suite.sh:529`, `bin/suite.sh:534`, `bin/suite.sh:539`.
- A conta é **`(Σ max(0, D − idade do job rodando) + jobs na fila × D) / 2`**. O job longo entra na contagem de ocupação e contribui pela sua idade. A duração esperada dele vem do mesmo `D` histórico usado para todos. Se o job já rodou por `D` ou mais, contribui **0 s** ao restante mesmo ocupando uma vaga. Na `pista`, o anexo registra `D=286 s` nas duas chamadas da queixa, com restante agregado de `385 s` para E4B e `7 s` para SMOKE. Qual job longo estava em voo e quanto lhe faltava ficam [nao verificado]. `bin/suite.sh:508`, `bin/suite.sh:540`, `bin/suite.sh:546`. `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA: host=pista rodando=` dessas duas inteiras.

### Totais e cobertura

| Medida | Resultado | Fonte |
|---|---:|---|
| Tentativas identificadas como `inteira` pelo caminho do log | **137** | `rota_24h_f.txt`, linhas identificadas na tabela abaixo |
| Destino registrado | **90 `pista3`, 40 `pista`, 5 VM** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` e `ROTA VM` da tabela |
| Tentativas com destino [nao verificado] | **2** | `rota_24h_f.txt`, `inteira_c7q_abortada` e `inteira_c30r`, só com `ROTA ESTIMATIVA` |
| Aceites em pista com espera real mensurável | **0 de 130** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` da tabela e ausência de carimbos de aceite e início do mesmo job |
| Soma de minutos reais em fila de pista | **[nao verificado]** | Faltam os horários de aceite e início por job |
| Soma de minutos em que uma inteira aguardava enquanto a outra pista tinha vaga | **[nao verificado]** | Faltam os intervalos de fila e o histórico de ocupação da outra pista durante esses intervalos |
| Inteiras com sobreposição comprovada entre espera real e vaga na outra pista | **[nao verificado]** | As linhas de estimativa registram consultas pontuais anteriores ao aceite. `bin/suite.sh:595`, `bin/suite.sh:637`, `bin/suite.sh:678` |

Nas consultas da própria rota, **27** aceites têm a outra pista em `2/2` e os dois carimbos de `ping` no mesmo minuto. Em **29**, a outra pista estava `2/2` na consulta pareada e a linha `há vaga` do host escolhido veio sem carimbo. Em **5**, os carimbos caem em minutos diferentes. Nos **69** aceites restantes, o estado da outra pista fica [nao verificado]: **64** sem linha própria da outra pista e **5** com `pista fora (estado rc=124)`. Nenhuma consulta pareada de um aceite mostra `há vaga` **na pista que ficou de fora**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` dos 130 aceites da tabela. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:546`, `bin/suite.sh:595`.

**Espera real, por linha da tabela:** [nao verificado] para todo aceite e para as duas tentativas sem destino registrado. Nas linhas `VM`, a espera em fila de pista fica sem aplicação. Para medir `início − aceite`, faltam o **horário de aceite ou entrada em fila** e o **`inicio=` do recibo do mesmo `job=`**. A linha de aceite traz host, ID e SHA. A semântica do prefixo numérico do ID como horário de aceite fica [nao verificado]. `ROTA PISTA: fim` traz status, `Ran … in …` traz duração dos testes e o prefixo do anexo é o `mtime` do arquivo. O código imprime o recibo com `inicio=` em outra linha, fora do recorte fornecido. `bin/suite.sh:375`, `bin/suite.sh:669`, `bin/suite.sh:678`, `bin/suite.sh:788`, `bin/suite.sh:793`, `bin/suite.sh:808`. `rota_24h_f.txt`, linhas `ROTA PISTA` e `Ran`.

### Censo por inteira

Cada linha da tabela localiza a fonte em `rota_24h_f.txt` pelo **`mtime` e caminho** do prefixo do anexo, seguido de `ROTA ESTIMATIVA: host=` e `ROTA PISTA: host=` ou `ROTA VM:`. Os caminhos começam em `logs/` e terminam em `/suite.log`, exceto quando a extensão já aparece. O recorte `recorte_inteira_c8.log` repete o job da inteira de OS6 e fica fora da contagem. `logs/push/0412-1828/push.log` tem `Ran 18924` e `Ran 22`, sem linha de rota. O pre-push da cópia tem caminho próprio pela trava, portanto esse log fica fora do censo de inteiras da rota. `rota_24h_f.txt`, linhas de `recorte_inteira_c8.log` às 19:17 e `push.log` às 20:06 de 04/12. `bin/pre-push.sh:142`, `bin/pre-push.sh:184`, `bin/pre-push.sh:198`.

`0v` = estimativa zero por vaga explícita. `0c` = estimativa calculada em zero com ocupação `2/2`. `Sem vaga` = a outra pista registrou `2/2` e os carimbos de `ping` caem no mesmo minuto. `*` = `2/2` na consulta pareada, coincidência de minuto [nao verificado] porque a linha do host escolhido veio sem carimbo. `†` = `2/2` no minuto indicado, estado no minuto do host escolhido [nao verificado]. `—` = estimativa ausente ou, na coluna da outra pista, sem aplicação para `VM`. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:540`, `bin/suite.sh:546`, `bin/suite.sh:606`.

| `mtime` dez/2026 | Caminho no anexo | Destino registrado | `pista3` (s) | `pista` (s) | Vaga na outra pista |
|---|---|---|---:|---:|---|
| 04 19:15 | OS6-BOTAO-DO-DIA/inteira_c8 | pista3 | 1165,5 | fora | [nao verificado] |
| 04 19:16 | RAZAO-DA-SOBRA/inteira_c15n | pista3 | 909 | 6106,5 | Sem vaga |
| 04 19:34 | RESOLVER-F1/inteira_c7b | pista3 | 1210,5 | 5615,5 | Sem vaga |
| 04 19:35 | GRADE-FONTE-EM-DADOS/inteira_c14b | pista3 | 909 | fora | [nao verificado] |
| 04 19:37 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f21 | pista | 1665 | 0v | Sem vaga* |
| 04 19:38 | E4C-F8-FILA-POS-POUSO/inteira_c14 | pista | 1502 | 0v | Sem vaga* | [nao verificado]
| 04 19:41 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c27 | pista3 | 0v | — | [nao verificado] |
| 04 19:57 | OS6-BOTAO-DO-DIA/inteira_c9 | pista3 | 873 | fora | [nao verificado] |
| 04 20:01 | RAMO2-HERANCA-VAO/inteira_pouso | pista3 | 1638,5 | 3238,5 | Sem vaga às 19:35 † |
| 04 20:03 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4o | VM | 1856,5 | 5590,5 | — |
| 04 20:08 | TELA-LINK-CALENDARIO/inteira_c5 | pista3 | 1086,5 | 2692 | Sem vaga às 20:04 † |
| 04 20:17 | GRADE-FONTE-EM-DADOS/inteira_c15 | pista3 | 678,5 | 3386,5 | Sem vaga |
| 04 20:23 | RAMO2-HERANCA-VAO/inteira_pouso2 | pista3 | 0v | — | [nao verificado] |
| 04 20:30 | E4C-F8-FILA-POS-POUSO/inteira_c14b | pista | 1401 | 0v | Sem vaga* | [nao verificado]
| 04 20:38 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4p | pista3 | 1688,5 | 2647 | Sem vaga |
| 04 20:42 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f23 | pista | 1217,5 | 0v | Sem vaga* |
| 04 20:44 | TELA-LINK-CALENDARIO/inteira_c6 | pista3 | 948,5 | 1908 | Sem vaga às 20:17 † |
| 04 20:53 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28 | VM | 1856,5 | 3302 | — |
| 04 20:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4q | pista | 2047,5 | 1624,5 | Sem vaga |
| 04 20:56 | OS6-BOTAO-DO-DIA/inteira_c10 | pista3 | 1465 | 1519,5 | Sem vaga |
| 04 20:58 | RAZAO-DA-SOBRA/inteira_c16 | VM | 1846 | 3331,5 | — |
| 04 21:03 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f24 | pista3 | 0v | — | [nao verificado] |
| 04 21:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c5 | pista | 11,5 | 0v | Sem vaga* |
| 04 21:34 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28b | pista3 | 840,5 | fora | [nao verificado] |
| 04 21:44 | GRADE-FONTE-EM-DADOS/inteira_c16b | pista | 11,5 | 0v | Sem vaga* |
| 04 21:44 | OS6-BOTAO-DO-DIA/inteira_c11 | pista3 | 97,5 | 525,5 | Sem vaga |
| 04 21:50 | E4C-F8-FILA-POS-POUSO/inteira_c14q | VM | 1945 | 3007,5 | — | [nao verificado]
| 04 21:53 | TELA-LINK-CALENDARIO/inteira_c7 | pista3 | 51 | 637,5 | Sem vaga |
| 04 22:04 | RAZAO-DA-SOBRA/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 04 22:50 | OS6-BOTAO-DO-DIA/inteira_c11b | pista | 877 | 459 | Sem vaga |
| 04 22:54 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29 | pista3 | 0v | — | [nao verificado] |
| 04 22:57 | RESOLVER-F1/inteira_c9c | pista3 | 0v | — | [nao verificado] |
| 04 23:28 | RAZAO-DA-SOBRA/inteira_c22 | pista | 21 | 0c | Sem vaga |
| 04 23:33 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29r | pista3 | 1201,5 | 1255 | Sem vaga |
| 04 23:40 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c4 | pista | 644 | 168 | Sem vaga |
| 04 23:58 | TELA-LINK-CALENDARIO/inteira_c8 | pista3 | 1429,5 | 1992 | Sem vaga às 23:34 † |
| 05 00:11 | RESOLVER-F1/inteira_c9d | pista | 1456 | 1071,5 | Sem vaga |
| 05 00:22 | TELA-LINK-CALENDARIO/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 00:37 | E4C-F8-FILA-POS-POUSO/inteira_c16 | pista | 1594 | 0v | Sem vaga* | [nao verificado]
| 05 00:56 | GRADE-FONTE-EM-DADOS/inteira_c16c | pista | 78 | 0c | Sem vaga |
| 05 01:07 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c5/inteira.log | pista3 | 0c | 1766 | Sem vaga |
| 05 01:13 | SUITE-POR-IMPACTO/inteira_c7 | pista | 774 | 0v | Sem vaga* | [nao verificado]
| 05 01:17 | UI-RESCISAO/red_c1d/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 01:27 | RESOLVER-F1/inteira_c12 | pista3 | 0v | — | [nao verificado] |
| 05 01:36 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c6/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:07 | SUITE-POR-IMPACTO/inteira_c7b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 02:07 | UI-RESCISAO/red_c1e/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c8 | pista | 774 | 0v | Sem vaga* |
| 05 02:21 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c3 | pista | 774 | 0v | Sem vaga* |
| 05 02:29 | CRON-15-PRAZO-1212/inteira_c2 | pista3 | 0c | 1748,5 | Sem vaga |
| 05 02:30 | RESOLVER-F1/inteira_c13 | pista3 | 156,5 | 1621,5 | Sem vaga |
| 05 02:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 03:11 | CRON-15-PRAZO-1212/inteira_c3 | pista | 0c | 0v | Sem vaga* |
| 05 03:11 | UI-RESCISAO/red_c1f/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 03:32 | SUITE-POR-IMPACTO/inteira_c14 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 03:33 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c10 | pista3 | 0v | — | [nao verificado] |
| 05 03:43 | CRON-15-PRAZO-1212/inteira_c3b | pista | 915,5 | 0v | Sem vaga* |
| 05 03:55 | UI-RESCISAO/inteira_c1g | pista3 | 0v | — | [nao verificado] |
| 05 04:12 | SUITE-POR-IMPACTO/inteira_c15b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 04:18 | CRON-15-PRAZO-1212/inteira_c4 | pista3 | 0v | — | [nao verificado] |
| 05 04:44 | CRON-15-PRAZO-1212/inteira_c5 | pista3 | 0v | — | [nao verificado] |
| 05 04:54 | SUITE-POR-IMPACTO/inteira_c16 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 05:02 | UI-RESCISAO/inteira_c1h | pista3 | 0v | — | [nao verificado] |
| 05 05:21 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11b | pista | 732 | 0v | Sem vaga* |
| 05 05:52 | UI-RESCISAO/inteira_c1i | pista3 | 0v | — | [nao verificado] |
| 05 05:54 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11c | pista3 | 0v | — | [nao verificado] |
| 05 06:06 | SUITE-POR-IMPACTO/inteira_c17 | pista | 681 | 0v | Sem vaga* | [nao verificado]
| 05 06:11 | UI-RESCISAO/inteira_c1j | pista3 | 0v | — | [nao verificado] |
| 05 06:57 | UI-RESCISAO/inteira_c1k | pista3 | 0v | — | [nao verificado] |
| 05 07:21 | UI-RESCISAO/inteira_c1l | pista3 | 0v | — | [nao verificado] |
| 05 08:06 | UI-RESCISAO/inteira_c1m | pista3 | 0v | — | [nao verificado] |
| 05 08:11 | SUITE-POR-IMPACTO/inteira_c18 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 08:24 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12c | pista3 | 0v | — | [nao verificado] |
| 05 08:51 | UI-RESCISAO/inteira_c1n | pista3 | 0v | — | [nao verificado] |
| 05 08:56 | SUITE-POR-IMPACTO/inteira_c19 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 09:15 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12e | pista3 | 0v | — | [nao verificado] |
| 05 09:45 | UI-RESCISAO/inteira_c1p | pista3 | 0v | — | [nao verificado] |
| 05 09:59 | SUITE-POR-IMPACTO/inteira_c21 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 10:17 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 10:36 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c16 | pista3 | 0v | — | [nao verificado] |
| 05 10:52 | SUITE-POR-IMPACTO/inteira_c22 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:09 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:15 | RESOLVER-F1/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:30 | TELA-LINK-CALENDARIO/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:33 | E4C-F8-FILA-POS-POUSO/inteira_pouso | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:36 | CATRACA-SEM-LINHA/inteira_c2b | pista | 800,5 | 0v | Sem vaga* |
| 05 11:50 | UI-RESCISAO/inteira_c1t | pista3 | 0v | — | [nao verificado] |
| 05 11:59 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c6 | pista3 | 0v | — | [nao verificado] |
| 05 12:16 | E4C-F8-FILA-POS-POUSO/inteira_c17 | pista | 807 | 0v | Sem vaga* | [nao verificado]
| 05 12:20 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7 | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CATRACA-SEM-LINHA/inteira_c2c | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7m | pista3 | 0v | — | [nao verificado] |
| 05 13:08 | GRADE-FONTE-EM-DADOS/inteira_c19r | pista | 996 | 0v | Sem vaga* |
| 05 13:11 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c18 | pista | 748 | 0v | Sem vaga* |
| 05 13:14 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f29 | pista3 | 622,5 | 1716 | Sem vaga |
| 05 13:14 | OS6-BOTAO-DO-DIA/inteira_c12 | pista3 | 365 | 2119 | Sem vaga |
| 05 13:31 | RAZAO-DA-SOBRA/inteira_c25 | pista3 | 1245 | 1642 | Sem vaga |
| 05 13:42 | CATRACA-SEM-LINHA/inteira_c2e | pista3 | 0v | — | [nao verificado] |
| 05 13:42 | UI-RESCISAO/inteira_c1u | pista | 748 | 0v | Sem vaga* |
| 05 13:45 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7n | pista | 1937,5 | 1490 | Sem vaga |
| 05 13:52 | GRADE-FONTE-EM-DADOS/inteira_c19 | pista3 | 1096 | 1350 | Sem vaga |
| 05 14:03 | OS6-BOTAO-DO-DIA/inteira_c13 | pista3 | 1440,5 | 3120 | Sem vaga |
| 05 14:13 | RAZAO-DA-SOBRA/inteira_c26 | pista3 | 1440 | 2593 | Sem vaga às 13:37 † |
| 05 14:16 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c19 | pista | 1464,5 | 1030 | Sem vaga |
| 05 14:24 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7o | pista3 | 0v | — | [nao verificado] |
| 05 14:29 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f30 | VM | 1953,5 | 2420 | — |
| 05 14:30 | CATRACA-SEM-LINHA/inteira_c2f | pista | 483,5 | 0v | Sem vaga* |
| 05 14:35 | OS6-BOTAO-DO-DIA/inteira_c14 | pista3 | 0v | — | [nao verificado] |
| 05 14:44 | GRADE-FONTE-EM-DADOS/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 05 14:49 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f31 | pista | 696,5 | 0v | Sem vaga* |
| 05 14:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7p | pista3 | 0v | — | [nao verificado] |
| 05 14:59 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c20 | pista | 601 | 0v | Sem vaga* |
| 05 15:13 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q_abortada | [nao verificado] | 0c | — | [nao verificado] |
| 05 15:25 | OS6-BOTAO-DO-DIA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 15:28 | GRADE-FONTE-EM-DADOS/inteira_c22b | pista3 | 0v | — | [nao verificado] |
| 05 15:43 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q | pista | 0c | 0v | Sem vaga* |
| 05 16:54 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7r | pista3 | 0v | — | [nao verificado] |
| 05 16:54 | GRADE-FONTE-EM-DADOS/inteira_c22c | pista3 | 0v | — | [nao verificado] |
| 05 17:08 | OS6-BOTAO-DO-DIA/inteira_c16 | pista | 1223 | 0v | Sem vaga* |
| 05 17:17 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f33 | pista3 | 0v | — | [nao verificado] |
| 05 17:19 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c21 | pista | 1379 | 0v | Sem vaga* |
| 05 17:28 | RAZAO-DA-SOBRA/inteira_c30 | pista3 | 0v | — | [nao verificado] |
| 05 17:34 | GRADE-FONTE-EM-DADOS/inteira_c23 | pista3 | 0c | fora | [nao verificado] |
| 05 17:46 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30r | [nao verificado] | 556 | 302,5 | [nao verificado] |
| 05 17:55 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f35 | pista3 | 0v | — | [nao verificado] |
| 05 17:56 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7t | pista3 | 0v | — | [nao verificado] |
| 05 18:16 | OS6-BOTAO-DO-DIA/inteira_c18 | pista | 1056 | 108 | Sem vaga |
| 05 18:17 | UI-RESCISAO/inteira_c1w | pista | 814 | 0v | Sem vaga* |
| 05 18:42 | GRADE-FONTE-EM-DADOS/inteira_comboio | pista3 | 0v | — | [nao verificado] |
| 05 18:50 | UI-RESCISAO/inteira_c1x | pista3 | 0v | — | [nao verificado] |
| **05 18:52** | **E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c22** | **pista** | 774 | **335,5** | Sem vaga |
| **05 18:55** | **SMOKE-CHROMIUM-ENCERRA-0/inteira_c30s** | **pista** | 530 | **289,5** | Sem vaga |
| 05 18:57 | GRADE-FONTE-EM-DADOS/inteira_comboio2 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | RAZAO-DA-SOBRA/inteira_c32 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30t | pista | 160 | 0v | Sem vaga* |
| 05 19:00 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7v | pista3 | 0v | — | [nao verificado] |
| 05 19:00 | E4B-SCA-25-COBRANCA-INDEVIDA/c23_inteira | pista3 | 0v | — | [nao verificado] |

_10750 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
