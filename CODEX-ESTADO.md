# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 00:37** · publicado em **06/12/2026 00:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 00:37 · sessao e8008297dd08 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

A regressão nasceu na **c76 (`d6db74eea`)**. Em `d6db74eea:app/ponto/services/cartorio.py:1264`, a K9 passou a pular a primeira lavra da célula sem adesão porque a fixture já trazia `ok`, sem carimbos. A pergunta ficou fora da lista de vivas que a porta `desligamento` carimba. A falha do anexo ocorre em `[CONTROLE]`, com `materializada_em=None`. [Fixture da cerca](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_e4c_b2_cerca_retratar.py:543)

Corrigi a guarda do cartório para permitir a primeira lavra quando faltam `julgada_em` e `veredito_em`. A K9 continua protegendo a lavra registrada e os dias inexigíveis da O66. O teste da cerca ficou intacto. [Cura](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1171) [nao verificado]

**RED em memória.** Base `2779507b4`, c74 e c75 deram `Ran 1 / OK` cada. c76 e c77 deram `Ran 1 / FAILED (failures=1)` cada. O mutante remove a condição que libera a primeira lavra e seu `return False`. Deu `Ran 1 / FAILED (failures=1)` ao manter `('ok', None, None)` onde o teste exige `nunca_bateu` e os dois carimbos. [Asserção do RED](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:243)

**Contagens.** O66 em memória `Ran 9 / OK`, pós-suite E3 `Ran 7 / OK`, impressão sem adesão `Ran 24 / OK` e OS6 `Ran 8 / OK`. Juntos, `Ran 48 / OK`. A cerca, o RED ORM da O66 e `chamados` inteiro saíram com rc 1 antes de `Ran`, por falta de `django.core`. Integração ORM [nao verificado]. [Contagens por módulo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:10) [nao verificado]

O commit ficou pendente pela proibição de escrever em `.git`. A mensagem com `LEI-AKITA` e `padrao=Single Writer Principle` está no `r.md`, fora do índice. [Mensagem proposta](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:19) [nao verificado]

## 06/12 00:35 · sessao 90b8eec0478c · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

O render agora entrega ao encadeado um prazo absoluto. Para o cartório, a grade e o orçamento dão **06:52:50**, com a folga de **5 min** que adotei. Nos elos seguintes, o prazo avança pelo orçamento de cada elo. O Bash continua liberando a execução pelos carimbos. [Cálculo do prazo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/config/orcamento_cron.py:23) · [Espera no Bash](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/encadeado.sh:88)

**Selo de host, rc 0.** Nos casos de 254 s e 588 s, o furo rodou após o último carimbo, sem ALARME. Com o último carimbo ausente, alarmou às 06:52:50 com rc 2. Os três casos falharam por asserção na base. O mutante recolocou `t0` no início da espera e restaurou os 900 s relativos. Os três casos voltaram a falhar, incluindo o de 588 s. [Verde](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-verde.txt:1) · [RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-red.txt:1) · [Mutante](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-mutante.txt:3) [nao verificado]

O `r.md` traz o censo do quarto argumento, o antes/depois para o opus aplicar em `crons.py` e a mensagem `LEI-AKITA` para o commit, que ficou pendente pela restrição de escrita em Git. Suite Django, produção e certificação Code/opus [nao verificado]. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/r.md:25) [nao verificado]

## 06/12 00:34 · sessao d3643629643e · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte literal do Ronald para a escrita de previsto_em | onde: app/ponto/services/fechamento.py:1037  
leis lidas: LEI-AKITA 4, 5 e 7 (CLAUDE.md:19, :22 e :26), L-123 e L-126 (app/docs/LEIS.md:144 e :147).

O selo identifica `recalcular_fechamento_mes` como dono da escrita em lote. A porta REGEN exige uma competência guardada. Para essa mesma condição, o dono retorna `competencia_entregue` antes de escrever, inclusive na reconferência após a trava de Empresa. `restaurar_fechamento` também recusa a competência listada na guarda. (app/ponto/tests/test_selo_gravado_um_escritor_em_lote.py:10, app/ponto/portas/regen_exportada.py:143, app/ponto/services/fechamento.py:1037, :1054 e :1578)

O hash de frota exclui `atualizado_em` antes da consulta dos campos e do cálculo. Avançar o carimbo preserva o hash para os mesmos valores incluídos. O valor `074370a06688` em produção fica [nao verificado]. (app/ponto/management/commands/lavrar_dias_pagos.py:68)

Registrei a parada exigida no item 2 em [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:1). A cura ficou pendente, e teste com banco, mutantes e contagens ficaram [nao verificado]. O commit ficou pendente pela proibição expressa no brief. [nao verificado]

Ronald, você autoriza um corte explícito no escritor canônico para restaurar `previsto_em` e avançar `atualizado_em` em competência guardada, preservando o veto ao recálculo? (app/ponto/services/fechamento.py:1037, app/ponto/portas/regen_exportada.py:143)

## 06/12 00:27 · sessao b691a9c7d1ca · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: fixar o RED da folga pós-julgamento na regen de frota | onde: app/escala/services/cadastro_tipo.py:355  
leis lidas: L-002 app/docs/LEIS.md:60, L-007 app/docs/LEIS.md:65, L-061 app/docs/LEIS.md:95, P13 app/docs/ADR/0002-celula-e-o-dia.md:44, juiz CSF app/docs/CORTES.md:522, E4B-CONTRATO-UNICO app/docs/PROMPTS.md:3549. Registro na árvore do aval E4B-PERGUNTA-SAI-DO-RECONCILIADOR-0612-0020 [nao verificado].

### 1. Definição

- `app/ponto/supra_juiz.py:724` | `pode_executar_csf(ch, cel, *, agora, janelas_regen, motivo_dia_encerrado=None, motivos=False, quando_aplicavel=False, para_relavra=False)`.
- `app/ponto/supra_juiz.py:735` | `para_relavra=True` responde se a folga deve ser encaminhada ao cartório. Devolve `False` sem célula, se `trabalha is not False` ou se a via é `admin`. Fora disso, devolve `True` quando há carimbo de reescrita e `julgada_em` é nulo ou estritamente anterior a ele. O carimbo é o mais recente entre `regenerada_em` e `editada_em`. `app/ponto/supra_juiz.py:738`, `app/ponto/supra_juiz.py:741`, `app/escala/services/regeneracao.py:72`
- `app/ponto/supra_juiz.py:742` | Com o padrão `False`, responde se o sistema pode executar a cobrança sem furo. Exige lavra de cobrança indevida do cartório, código reconhecido, dia encerrado, ausência de marco pendente, de cobrança órfã e de conversa sem veredito. Devolve booleano por padrão, lista de impedimentos com `motivos=True`, ou `None` com `quando_aplicavel=True` se falta lavra ou se ela tem outro veredito. `app/ponto/supra_juiz.py:601`, `app/ponto/supra_juiz.py:613`, `app/ponto/supra_juiz.py:628`, `app/ponto/supra_juiz.py:744`

### 2. Censo de chamadas e referências em `app/` e `bin/`

| Arquivo:linha | Passa `para_relavra`? | O que faz com a resposta |
|---|---|---|
| `app/chamados/reconciliador.py:626` | Não | Se `False`, recusa o fecho. Se `True`, prossegue para a baixa das perguntas ancoradas e o fecho. `app/chamados/reconciliador.py:633` |
| `app/chamados/reconciliador.py:1226` | Não | Qualquer resposta diferente de `None` retira a folga da absolvição genérica. `app/chamados/reconciliador.py:1228` |
| `app/chamados/reconciliador.py:1691` | **Sim, `True`** | Se `True`, consulta a competência e, se aberta, chama o cartório com `forcar=True`. `app/chamados/reconciliador.py:1697` |
| `app/chamados/reconciliador.py:1729` | Não | `None` pula, lista com impedimentos adia, lista vazia tenta retratar e conta o fecho. `app/chamados/reconciliador.py:1731` |
| `app/chamados/reconciliador.py:1826` | Não | Devolve `(cel, csf)`, convertendo `None` em `False` se há conversa. A premissa morta usa `True` para tentar CSF e `None` para seguir ao fecho comum. `app/chamados/reconciliador.py:1827`, `app/chamados/reconciliador.py:1802` |
| `app/ponto/management/commands/supra_juiz.py:218` | Não | Conta impedimentos no placar. Lista vazia permite simular ou tentar retratação, conforme a opção e a trava. `app/ponto/management/commands/supra_juiz.py:220` |
| `app/ponto/services/cartorio.py:1199` | Não | Pula a cobrança se `False`. Se `True`, tenta retratar com o motivo da lavra. `app/ponto/services/cartorio.py:1202` |
| `app/ponto/services/lastro.py:201` | Não | Suprime o fecho por marco quando o CSF se aplica ou há conversa. `app/ponto/services/lastro.py:204` |
| `app/ponto/services/lastro.py:336` | Não | Usa `False` como retenção. Com `None`, consulta a conversa antes de classificar o chamado no placar do lastro. `app/ponto/services/lastro.py:337` |
| `app/ponto/services/lastro.py:434` | Não | `True` tenta CSF, `False` preserva, `None` segue para as guardas do fecho por marco. `app/ponto/services/lastro.py:435` |
| `app/ponto/services/triagem_batida.py:607` | Não | Qualquer resposta diferente de `None`, ou conversa, impede o fecho pela batida. `app/ponto/services/triagem_batida.py:609` |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339` | Não | Confere `CSF_COM_CONVERSA_PRESERVADO` com o dia trancado. |
| `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:82` | Não | Confere `CSF_COM_CONVERSA_PRESERVADO` nos destinos da conversa. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:275` | Não | Confere o impedimento por conversa redirecionada. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:500` | Não | Confere os impedimentos por veredito ou código incompatível. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:865` | Não | Confere `CSF_MARCO_PENDENTE` na célula da FK. |
| `app/ponto/tests/test_o_outbox_celula.py:959` | Não | Confere lista vazia antes da retratação da foto 36424. |
| `app/ponto/tests/test_o_outbox_celula.py:1037` | Não | Confere a preservação de conversa sem veredito. |
| `app/ponto/tests/test_supra_juiz_executor.py:63` | Não | Devolve o booleano aos testes com e sem conversa. `app/ponto/tests/test_supra_juiz_executor.py:66` |

| Arquivo:linha | Passa `para_relavra`? | Referência ou uso do parâmetro |
|---|---|---|
| `app/ponto/supra_juiz.py:725` | — | Declara o parâmetro com padrão `False`. |
| `app/ponto/supra_juiz.py:732` | — | Documenta o modo de encaminhamento. |
| `app/ponto/supra_juiz.py:735` | — | Lê o parâmetro e seleciona a pergunta. |
| `app/core/juizes.py:316` | — | Registra a função pelo nome como juiz do CSF. |
| `app/chamados/models.py:755` | — | Cita a função no texto da recusa por conversa. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:102` | — | Extrai a função pelo nome para o módulo em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:103` |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:422` | — | Entrega a função a `Mock(wraps=...)`. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:423` | — | Instala o mock para inspecionar as chamadas anteriores à lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:427` |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:696` | — | Lê e substitui a função por um mock que delega à original. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:710` | — | Lê `call_args_list` para conferir o dia consultado. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1253` | — | Injeta um dublê que responde `True`. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:516` | — | Injeta a função real no módulo de teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:23` |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:353` | — | Procura a definição pelo nome na AST. |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:355` | — | Usa o nome como raiz da travessia de chamadas. As definições sintéticas da catraca estão em `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:418`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:438`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:451`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:456`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:461`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:466`. |
| `app/chamados/tests/e4b_c7_mutantes.py:38` | Não, texto | Copia a chamada de lastro como alvo de mutação. |
| `app/chamados/tests/e4b_c7_mutantes.py:78` | — | Procura `para_relavra=False` na assinatura como âncora textual. |
| `app/chamados/tests/e4b_c7_mutantes.py:79` | — | Reescreve a assinatura no mutante, mantendo `para_relavra=False` e acrescentando `evento_de_celula`. |
| `app/chamados/tests/e4b_c7_mutantes.py:93` | Não, texto | Troca a consulta do cartório por um trecho que ignora a resposta. |

Chamadas adicionais por apelido de import, `getattr` ou em `bin/` [nao verificado].

### 3. Segunda pergunta no reconciliador

- `app/config/crons.py:394` → `app/chamados/management/commands/consumir_eventos_celula.py:31` → `app/chamados/reconciliador.py:1593` → `app/chamados/reconciliador.py:1640` | O consumidor chega ao despacho depois da rejunção, antes de carimbar perguntas e tentar CSF. A regen e a edição de dia emitem eventos para folgas reescritas até hoje. `app/chamados/reconciliador.py:1638`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:699`, `app/ponto/portas/celula.py:1017`
- `app/chamados/reconciliador.py:1676` | Seleciona folgas do lote com `regenerada_em` ou `editada_em`. Escolhe o primeiro chamado vivo de `FURO_MODULES` por dia forte, em ordem de PK. `app/chamados/reconciliador.py:1683`, `app/chamados/juizes.py:89`
- `app/chamados/reconciliador.py:1691` | **Sim:** competência entregue pula o dia. Na aberta, força `julgar_celula`, que pode lavrar a cobrança da folga. **Não:** pula o despacho, inclusive se o julgamento já alcançou a reescrita ou se a via é `admin`. Em ambos os casos, a etapa seguinte relê a célula e usa a pergunta normal de CSF. `app/chamados/reconciliador.py:1693`, `app/chamados/reconciliador.py:1697`, `app/ponto/supra_juiz.py:738`, `app/ponto/services/cartorio.py:1955`, `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1729`

### 4. Cobertura na regen

- **Sim, na regen com recálculo.** A reescrita da célula gerada carimba `regenerada_em` e conserva o julgamento anterior para dias até hoje. `_o_chao_do_dia_mudou` força `julgar_celula` nos dias tocados até hoje, excluídos os vereditos humanos. A edição usa o mesmo caminho com `editada_em`. `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:312`, `app/ponto/portas/celula.py:393`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:481`, `app/ponto/portas/celula.py:676`, `app/ponto/portas/celula.py:700`
- **A porta viva já recebe a folga pós-julgamento.** O cartório usa a reescrita e o código do classificador para selecionar cobranças legadas vivas na fila sem `marcos_faltantes`. Passa `(reescrita, ids)` a `CelulaDia.lavrar_veredito` no ramo normal e no ramo sem adesão. A porta delegada grava ou retira `ata.lavra_csf`, respeita o admin, e `carimbar` registra `julgada_em`. `app/ponto/services/cartorio.py:2201`, `app/ponto/services/cartorio.py:2220`, `app/ponto/services/cartorio.py:1355`, `app/ponto/services/cartorio.py:1955`, `app/escala/models.py:1839`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145`, `app/ponto/portas/celula.py:1279`
- **Não, no ato da regen de frota.** `salvar_tipo` passa `recalculo=False`, então a regen emite o evento e pula aquela chamada síncrona ao cartório. Hoje o despacho de `:1691` cobre essa passagem. A troca de município e a regen de hoje pelo cron também passam `recalculo=False`. `app/escala/services/cadastro_tipo.py:323`, `app/escala/services/cadastro_tipo.py:355`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:469`, `app/chamados/reconciliador.py:1691`, `app/colaboradores/services/vinculo.py:972`, `app/ponto/management/commands/gerar_celulas.py:324`
- **Borda da cobertura.** O ramo de dia passado fora do fim do vínculo grava `trabalha` e `dna` sem novo carimbo. Se não havia carimbo de reescrita, a lavra específica da folga fica sem esse insumo. `app/ponto/portas/celula.py:272`, `app/ponto/portas/celula.py:279`, `app/ponto/services/cartorio.py:2207`

### 5. Testes e RED [nao verificado]

- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` | É o selo direto do **sim** com `julgada_em` anterior à reescrita. Exige que o consumidor consulte o juiz, despache uma vez e feche pela lavra fabricada no dublê. A exigência de despacho muda de sentido com (b). O mutante correspondente retira essa chamada. `app/ponto/tests/test_e4b_c5_sem_banco.py:418`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`, `app/chamados/tests/e4b_c7_mutantes.py:88`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271:test_red_2_intervalo_frota_sem_recalculo` | Fixa a ordem em ORM: antes do consumo, folga e evento pendente sem `lavra_csf`; depois, `resolvido/sistema` e trilha de lavra. A fixture cria o dia sem armar `julgada_em` anterior, por isso o caso pós-julgamento precisa do RED próprio. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:285`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:295`, `app/chamados/tests/_dia_regularizado.py:11`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:309:test_red_2_editar_dia_entrega_a_folga` | Controle do **não** por `admin`: a edição gera evento, preserva `trabalhou/admin` e o chamado segue vivo. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:315`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:329`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:387:test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | Controle com julgamento posterior à edição e lavra já válida. O evento espera a virada e retrata uma vez. `app/ponto/tests/test_e4b_c5_sem_banco.py:391`, `app/ponto/tests/test_e4b_c5_sem_banco.py:405`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1345:test_RED_juiz_responde_igual_para_os_tres_chamadores` | Fixa a pergunta normal de CSF. A âncora do mutante depende da assinatura antiga. As fixtures E4B e OS6 também extraem o helper do reconciliador por nome. `app/chamados/tests/e4b_c7_mutantes.py:78`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:340`
- **RED de cadastro.** Alterar o template de um vínculo ativo para transformar em folga um dia passado de competência aberta, antes de trabalho, com `furo/cartorio`, `julgada_em=t0` e `intervalo_pendente` vivo da fila sem `marcos_faltantes`. Após reescrita em `t1 > t0`, esperar que a regen julgue a nova folga pela porta P13 antes do consumo. Conferir `julgada_em >= t1` e a trilha de `COBRANCA_EM_DIA_SEM_TRABALHO` para o chamado antes do fecho. O CSF retrata uma vez quando as guardas liberam. A segunda passada pode retirar a chave da ata depois do fecho. `app/escala/services/cadastro_tipo.py:353`, `app/ponto/tests/test_e4b_c5_sem_banco.py:415`, `app/ponto/portas/celula.py:1131`, `app/ponto/portas/celula.py:1141`, `app/ponto/portas/celula.py:1279`, `app/ponto/services/cartorio.py:1996`, `app/ponto/services/cartorio.py:1047`, `app/ponto/portas/celula.py:1136`
- **RED do consumidor.** Entregar isoladamente o evento dessa folga com `julgada_em=t0 < t1`, `furo/cartorio` antigo e sem lavra de CSF da reescrita. Esperar zero despacho ao cartório pelo consumidor, `None` na consulta com `quando_aplicavel=True` e zero retratação **por CSF**. Hoje a segunda pergunta aceita o despacho. Execução dos RED [nao verificado]. `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/chamados/reconciliador.py:1729`, `app/ponto/supra_juiz.py:606`, `app/ponto/supra_juiz.py:744`

### 6. Leitores do resultado

- `app/chamados/reconciliador.py:1640` | Único chamador do despacho. Descarta o dicionário de `julgar_celula`. Os leitores recebem a célula e o estado do chamado gravados. `app/chamados/reconciliador.py:1697`, `app/ponto/services/cartorio.py:2198`
- `app/ponto/supra_juiz.py:563` | Lê semanticamente `ata.lavra_csf` se a cobrança está nomeada e o carimbo coincide com a reescrita. Alimenta a autorização e o motivo da retratação usados pelos chamadores do item 2. `app/ponto/supra_juiz.py:569`, `app/ponto/supra_juiz.py:581`, `app/ponto/supra_juiz.py:603`
- `app/chamados/reconciliador.py:1642` | Carimba perguntas absolvidas pela célula. `app/chamados/reconciliador.py:847`
- `app/chamados/reconciliador.py:1645` | Relê a lavra para CSF e devolve fechados e adiamento. `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1738`
- `app/chamados/reconciliador.py:1647` | Testa a absolvição genérica, que cede quando há CSF aplicável. O mesmo predicado é lido pelo vigia e pelas guardas de nascimento de chamados de turno. `app/chamados/reconciliador.py:1226`, `app/chamados/reconciliador.py:1498`, `app/chamados/models.py:1029`, `app/chamados/models.py:1138`, `app/chamados/models.py:1182`
- `app/chamados/reconciliador.py:1651` | A etapa de premissa morta relê célula e CSF. O vigia usa a mesma consulta para medir retenções. `app/chamados/reconciliador.py:1802`, `app/chamados/management/commands/reconciliar_chamados.py:89`
- `app/chamados/reconciliador.py:1654` | Órfãs leem lâmpadas e vitalidade. `app/chamados/reconciliador.py:1287`
- `app/chamados/reconciliador.py:1662` | O fechador de lastro relê célula, marcos e CSF. `app/ponto/services/lastro.py:431`
- `app/chamados/reconciliador.py:1603` | A fábrica relê as células dos dias do lote e sai para dia sem trabalho. `app/chamados/services/fabrica_da_celula.py:112`, `app/chamados/services/fabrica_da_celula.py:299`
- `app/chamados/reconciliador.py:1604` | A ponta pequena verifica a presença de veredito para os dias do lote. `app/ponto/services/ponta_pequena.py:55`, `app/ponto/services/ponta_pequena.py:118`
- `app/chamados/reconciliador.py:1593` | O consumidor lê o adiamento e acumula os contadores. Na baixa, falha gasta tentativa, adiamento conserva a pendência e sucesso grava `processado_em`. `app/chamados/reconciliador.py:1594`, `app/chamados/reconciliador.py:1611`
- `app/chamados/management/commands/consumir_eventos_celula.py:31` | Único leitor de produção do dicionário retornado pelo consumidor. O comando do cron exibe `retratados`, `premissa`, `orfas`, `disputas_barradas`, `adiados` e `falhas`. Os vigias de reconciliação, órfãs e lastro consultam o estado persistido da fila. `app/chamados/management/commands/consumir_eventos_celula.py:35`, `app/config/crons.py:394`, `app/chamados/management/commands/reconciliar_chamados.py:69`, `app/chamados/reconciliador.py:1417`, `app/ponto/services/lastro.py:465`

## 06/12 00:25 · sessao 70db488e4e7f · - · - · origem=Ronald (tmux)

6. Censo do resultado

- `app/chamados/reconciliador.py:1640` | Único chamador de `_julgar_folgas_reescritas_do_lote`. O efeito é persistido na célula e no chamado. O retorno de `julgar_celula` é descartado em `app/chamados/reconciliador.py:1697` e produzido em `app/ponto/services/cartorio.py:2198`.
- `app/chamados/reconciliador.py:1642` | Perguntas absolvidas leem a célula e a vitalidade para carimbar. `app/chamados/reconciliador.py:732`, `app/chamados/reconciliador.py:747`, `app/chamados/reconciliador.py:847`.
- `app/chamados/reconciliador.py:1645` | O CSF relê as células dos dias do lote e retorna fechos e adiamento. `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1729`.
- `app/chamados/reconciliador.py:1647` | A absolvição genérica de turno relê a célula e cede quando o CSF se aplica. `app/chamados/reconciliador.py:1190`, `app/chamados/reconciliador.py:1218`, `app/chamados/reconciliador.py:1226`. A mesma leitura abastece o vigia e a guarda de nascimento. `app/chamados/reconciliador.py:1498`, `app/chamados/models.py:1029`, `app/chamados/models.py:1138`, `app/chamados/models.py:1182`.
- `app/chamados/reconciliador.py:1651` | Premissa morta reconsulta a célula e o CSF. `app/chamados/reconciliador.py:1802`, `app/chamados/reconciliador.py:1825`. O vigia usa o mesmo retorno para contar retidos. `app/chamados/management/commands/reconciliar_chamados.py:89`.
- `app/chamados/reconciliador.py:1654` | Órfãs consultam lâmpada e vitalidade. `app/chamados/reconciliador.py:1287`.
- `app/chamados/reconciliador.py:1662` | Lastro relê célula e CSF. `app/ponto/services/lastro.py:431`.
- `app/chamados/reconciliador.py:1603` | A fábrica relê as células do lote e sai para dia sem trabalho. `app/chamados/services/fabrica_da_celula.py:299`, `app/chamados/services/fabrica_da_celula.py:112`.
- `app/chamados/reconciliador.py:1604` | A decisão de ponta pequena por dia do lote verifica se há veredito. `app/ponto/services/ponta_pequena.py:55`, `app/ponto/services/ponta_pequena.py:118`.
- `app/chamados/reconciliador.py:1593` | O consumidor lê o adiamento para deixar o evento pendente, registrar falha ou marcá-lo processado. `app/chamados/reconciliador.py:1611`.
- `app/chamados/management/commands/consumir_eventos_celula.py:31` | Único leitor de produção do dicionário do consumidor. Exibe retratados, premissa, órfãs, disputas barradas, adiados e falhas. `app/chamados/management/commands/consumir_eventos_celula.py:35`, `app/config/crons.py:394`.
- `app/chamados/management/commands/reconciliar_chamados.py:69` | Vigia do estado persistido. Também leem a pendência os vigias de órfãs e lastro. `app/chamados/reconciliador.py:1417`, `app/ponto/services/lastro.py:464`.
- `app/ponto/supra_juiz.py:563` | Único leitor semântico de `ata['lavra_csf']`. A autorização e o texto da retratação consomem sua resposta. `app/ponto/supra_juiz.py:569`, `app/ponto/supra_juiz.py:581`, `app/ponto/supra_juiz.py:603`.
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271:test_red_2_intervalo_frota_sem_recalculo` | O teste ORM exige evento pendente sem `lavra_csf` após regen e, após consumo, resolução via sistema e auditoria da lavra. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:285`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:295`. A fixture grava ata e DNA. O `julgada_em` anterior à regen não está demonstrado nela. `app/chamados/tests/_dia_regularizado.py:11`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` | O teste com `julgada_em` anterior à reescrita exige despacho e consulta do consumidor e uma única ocorrência. `app/ponto/tests/test_e4b_c5_sem_banco.py:418`, `app/ponto/tests/test_e4b_c5_sem_banco.py:437`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:224` | A fixture extrai a função privada por nome. Outra extração está em `app/ponto/tests/test_os6_turno_aberto_saida.py:340`. O mutante da chamada ao cartório está em `app/chamados/tests/e4b_c7_mutantes.py:88`.

## 06/12 00:25 · sessao 57db95eeecf7 · - · - · origem=Ronald (tmux)

- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` fixa o SIM de `para_relavra`. A célula está em folga editada, com `furo/cartorio` e `julgada_em` anterior à reescrita. O teste exige que o consumidor consulte o juiz, chame o cartório uma vez e resolva o chamado pela lavra criada no dublê. Essa ordem muda com (b). `app/ponto/tests/test_e4b_c5_sem_banco.py:416`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`
- `app/chamados/tests/e4b_c7_mutantes.py:88` remove o despacho ao cartório para matar o teste acima. `app/chamados/tests/e4b_c7_mutantes.py:78` usa `para_relavra=False` como âncora textual em outro mutante. A igualdade da resposta CSF entre consumidor, comando e cartório continua coberta em `app/ponto/tests/test_e4b_c5_sem_banco.py:1345:test_RED_juiz_responde_igual_para_os_tres_chamadores`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:523:test_RED_E_folga_reescrita_contorna_a_lavra`, `app/ponto/tests/test_e4b_c5_sem_banco.py:527:test_RED_c21_consumidor_so_le_a_lavra_gravada` e `app/ponto/tests/test_e4b_c5_sem_banco.py:535:test_RED_evento_entrega_folga_reescrita_com_lavra_humana` testam a leitura da lavra gravada e a precedência do admin. A fixture chama diretamente `_retratar_cobrancas_das_celulas_do_lote`. `app/ponto/tests/test_e4b_c5_sem_banco.py:448`, `app/ponto/tests/test_e4b_c5_sem_banco.py:457`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:224` e `app/ponto/tests/test_os6_turno_aberto_saida.py:340` extraem `_julgar_folgas_reescritas_do_lote` por nome. Se a definição sair, a extração falha em `app/chamados/tests/e4_apoio.py:18`.
- RED de cadastro. Edite um template compartilhado para tornar folga um dia passado em competência aberta. A célula anterior é de trabalho, `furo/cartorio`, `julgada_em=t0`, com cobrança legada da fila sem `marcos_faltantes`. A reescrita marca `t1>t0`. Esperado em (b) é julgamento da nova folga na regen, lavra `COBRANCA_EM_DIA_SEM_TRABALHO` para o chamado pela porta P13, seguida de execução CSF quando as guardas permitem. O ato de lavra deve poder ser visto na trilha, pois uma segunda passada após o fecho pode retirar `ata.lavra_csf`. A frota passa `recalculo=False` e hoje pula o julgamento explícito da regen. `app/escala/services/cadastro_tipo.py:323`, `app/escala/services/cadastro_tipo.py:355`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1141`, `app/ponto/services/cartorio.py:1047`
- RED do consumidor. Entregue o evento de uma folga reescrita em `t1`, com `julgada_em=t0<t1`, veredito anterior `furo/cartorio` e ata sem lavra CSF aplicável. Esperado em (b) é zero despacho ao cartório, zero retratação CSF e `None` na consulta com `quando_aplicavel=True`. Hoje a segunda pergunta permite o despacho. `app/ponto/tests/test_e4b_c5_sem_banco.py:415`, `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/chamados/reconciliador.py:1729`, `app/ponto/supra_juiz.py:606`, `app/ponto/supra_juiz.py:744`
- Leis lidas: `app/docs/LEIS.md:60` L-002, `app/docs/LEIS.md:65` L-007, `app/docs/LEIS.md:95` L-061, `app/docs/ADR/0002-celula-e-o-dia.md:44` porta P13, `app/docs/PROMPTS.md:3549` E4B-CONTRATO-UNICO-0512-1930. Registro do aval E4B-PERGUNTA-SAI-DO-RECONCILIADOR-0612-0020 na árvore [nao verificado].

## 06/12 00:24 · sessao def412e67c2e · - · - · origem=Ronald (tmux)

4. **Sim na regen com recálculo.** A regeneração atualiza `trabalha` e `regenerada_em`, preserva o julgamento anterior no passado e chama `julgar_celula(..., forcar=True)` nos dias tocados até hoje, excluídos os vereditos humanos. `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:312`, `app/ponto/portas/celula.py:393`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:481`

- O cartório recebe a folga com reescrita registrada e usa o classificador para identificar a cobrança legada viva sem `marcos_faltantes` na fila. Passa `(reescrita, ids)` a `CelulaDia.lavrar_veredito` nos dois ramos. A porta grava ou retira `ata['lavra_csf']` e preserva o veredito do admin. `app/ponto/services/cartorio.py:1335`, `app/ponto/services/cartorio.py:1355`, `app/ponto/services/cartorio.py:1613`, `app/ponto/services/cartorio.py:1955`, `app/ponto/services/cartorio.py:2205`, `app/ponto/services/cartorio.py:2220`, `app/escala/models.py:1839`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145`
- **Não no ato da regen de frota.** A alteração de template chama a regen com `recalculo=False`; a folga tocada gera evento, e hoje o reconciliador encaminha ao cartório se `julgada_em` for anterior à reescrita. O teste da frota fixa essa ordem, inclusive a consulta à segunda pergunta antes da lavra. `app/escala/services/cadastro_tipo.py:353`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:469`, `app/ponto/supra_juiz.py:741`, `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf`
- A folga decorrente de encerramento de vínculo no passado tem um ramo que grava apenas `trabalha` e `dna`. Sem carimbo anterior de regeneração ou edição, essa folga não entra na lavra específica de reescrita. `app/ponto/portas/celula.py:272`, `app/ponto/portas/celula.py:279`, `app/ponto/services/cartorio.py:2207`

Leis lidas — escritor único e juiz único em `app/docs/PROMPTS.md:3549`, testemunha lê em `app/docs/LEIS.md:60`, declaração do juiz CSF em `app/docs/CORTES.md:522`. Aval nominal c28 na árvore [nao verificado].

## 06/12 00:24 · sessao a4e3cf9812d4 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

Cura c3 implementada na cópia. O leitor gravado consulta `turno_aberto_de` pela forma em lote e devolve a linha materializada cuja entrada coincide com a julgada. O dashboard inicial e o JSON usam a mesma lista para o número e o card. A rota `/ponto/turnos-abertos/` também consulta o juiz em lote. Apliquei na cópia a baixa desse pendente, com zero juízes novos. [r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:6) [nao verificado]

Na base `5bc408acf`, os cinco testes focados produziram seis falhas por asserção, contando as duas variantes sem prazo. Com a cura, 39 testes passaram na execução local com dublês do Django. A contagem de carga foi de cinco chamadas para um colaborador e cinco para seis. [REDs e contagem](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:11)

Cada mutante derrubou o teste correspondente: [nao verificado]

- **M1** restaurou o prazo pelo vínculo da data gravada, desligando a consulta ao juiz. [r.md:15](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15)
- **M2** voltou a incluir linhas com prazo `None` que o juiz não selecionou. [r.md:16](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:16)
- **M3** retirou do lote as bordas da véspera, fazendo a batida solta das 06h59 contar às 23h30. [r.md:17](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:17)
- **M4a** restaurou a contagem do dashboard pelo estoque e o recorte de 24h do card. **M4b** restaurou o pareamento histórico e o corte de 26h da tela de abertos. [r.md:18](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:18)

O runner padrão parou no import de `django.core`. A comparação SQL está no teste para a inteira. PostgreSQL, execução no runner da casa e impacto em produção [nao verificado]. O censo e o corpo do commit estão no `r.md` para conferência pelo Code e pelo Opus. [r.md:23](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:23) [nao verificado]

## 06/12 00:10 · sessao ec26c34e85ca · INVENTARIO-GERADOR · construtor · origem=Code

Implementei a cura c18. O validador único aceita `corte:` pela frase literal `corte Ronald` em `CORTES.md` ou pelo ID da mesma linha. A auditoria registrou as 65 etiquetas e corrigiu 28. AUS-06 passou a citar os artigos de férias da CLT. CMP-16 e CMP-14-DSR ficaram com pendências explícitas. [Validador](/home/ronald/wt-codex-inventario-gerador-211854/app/folha/tests/_inventario_bateria.py:51) · [Auditoria](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:8) [nao verificado]

O RED reproduziu a aceitação indevida de `aval`, `corte`, `RETOMA` e `LU-01` na base. O selo passou após a cura. [Evidência do RED e do aceite local](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:152) [nao verificado]

- **M1** voltou a importar IDs de `PROMPTS.md`. O selo falhou para `aval`, `corte` e `RETOMA`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:194)
- **M2** retirou a exigência de `corte Ronald` na frase literal. O selo falhou para `LU-01`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:214)
- **M3** retirou a frase literal e conservou só o ID. O selo falhou para a frase registrada. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:235)
- **M4** restaurou o formato restrito de ID e prefixo. O selo falhou para `RESPOSTAS-COERENCIA-1.6`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:256)

Selo dirigido, publicação, censo e controle locais retornaram `rc 0`. Suíte em banco, produção e certificação pelo Code e pelo opus [nao verificado]. [Resultados finais](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:312) [nao verificado]

## 06/12 00:03 · sessao d652be3dd4d3 · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: declarar regen_previsto_exato em FORA_DE_PIPELINE e rodar o recorte no Code | onde: app/config/crons.py:769  
leis lidas: LEI-AKITA 1, 5, 7 e 9 (`CLAUDE.md:11`, `:22`, `:26`, `:31`), L-092, L-123 e L-126 (`app/docs/LEIS.md:125`, `:144`, `:147`).

Na cópia, a REGEN usa a trava canônica de Colaborador entre as travas de Empresa e `FechamentoMensal`. A restauração e o recálculo compartilham o mesmo `update` no serviço de fechamento. A restauração repassa o `atualizado_em` lido sob trava para que só `previsto_em` mude de valor. O snapshot precede a escrita e a auditoria estrita a sucede. [Porta REGEN](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/portas/regen_exportada.py:133) · [Escritor](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/services/fechamento.py:1548)

| Falha da c1 | Base `82de75956` → HEAD `37f1e3464` |
| --- | --- |
| 1. Command sem casa | Command novo na c1, em `ponto/management/commands/regen_previsto_exato.py:33`. O contrato lê a mesma casa nos dois hashes, em `chamados/tests/test_contract_crons.py:220` e `config/crons.py:769`. |
| 2. Trava | Trava direta nova na c1, em `ponto/portas/regen_exportada.py:135`. Na base, a REGEN delegava o recálculo em `ponto/portas/regen_exportada.py:184`. O dono da trava está em `chamados/tests/test_e1_v7_catracas.py:85`. |
| 3. Porta da folha | Escrita nova fora do dono, em `ponto/portas/regen_exportada.py:164` na c1. O escritor do recálculo está em `ponto/services/fechamento.py:1321` nos dois hashes. |
| 4. Carimbo | A escrita nova da c1 passa só `previsto_em`, em `ponto/portas/regen_exportada.py:164`. O escritor preexistente já passava `atualizado_em` nos dois hashes, em `ponto/services/fechamento.py:1322`. |
| 5. Lote do gravado | O mesmo `update` novo da c1 aparece fora do dono. O selo identifica o dono pelo arquivo e usa a linha para reportar o achado, em `ponto/tests/test_selo_gravado_um_escritor_em_lote.py:39` e `:85`. |

A mudança preservou as âncoras e as listas dos selos. O bloqueio B6.1 fica na casa pétrea. A entrada exata para `app/config/crons.py:769` é:

```python
    'regen_previsto_exato':
        'CORRECAO AVULSA SOB ORDEM (REGEN-09-PREVISTO-612-935): restaura previsto_em exato '
        'pela porta REGEN, com trilha e snapshot de reversao; nao agendar.',
```

**Contagens locais.** O runner Django tentou os seis módulos e parou antes de executar testes porque faltava `django.core`. Pelo `unittest`, a c1 original passou **16/16** e a REGEN da cópia passou **18/18**. Os recortes auxiliares deram catracas **22/22**, porta da folha **5/5**, escritor em lote **3/3** e carimbo **4/4** no recorte estático. B6.1 deu **1/2** na cópia e **2/2** com a entrada proposta aplicada só em memória. [Import do runner](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/manage.py:11) · [Contagens e limites](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:32) [nao verificado]

**RED-CERTO.** Os dois testes novos falharam na c1. O mutante que omite `PerguntaDisputa.trava_do_colaborador` quebrou a asserção de ordem. O mutante que restaura o `update` direto da c1 deixou o escritor compartilhado com zero chamadas. Cada mutante produziu uma falha no teste correspondente. [Testes RED](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/tests/test_regen_previsto_exato.py:209) [nao verificado]

O patch ficou na cópia, fora do índice e sem commit, conforme a vedação de escrita em `.git` do brief. O corpo proposto com `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:50). Suite Django, certificação Code/opus e estado de produção [nao verificado]. [nao verificado]

## 06/12 00:02 · sessao 0ba08cb4f0d2 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

**13 falhas causadas pela c76 e 9 alheias.** A triagem das 22 está no relatório. As nove alheias repetem o mesmo controle de desligamento. O C6 devolveu `False` para a pergunta nos dois hashes em memória. A reprodução integral no pai via PostgreSQL segue [nao verificado]. [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:4)

A cura libera a relavra explícita e o preenchimento isolado do status pelo D5. A K9 continua protegendo a lavra genérica, o pós-vínculo automático e o dia inexigível da O66. [cartorio.py](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1171) [pos_vinculo.py](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/colaboradores/services/pos_vinculo.py:80)

| Módulo sem banco | Resultado |
|---|---:|
| `test_e3_pos_suite_sem_banco` | 7 passaram |
| `test_o66_classe_c_memoria` | 8 passaram |
| `test_e3_nb_impressao_memoria` | 24 passaram |
| `test_os6_turno_aberto_saida` | 8 passaram |
| **Total** | **47 passaram** |

Os dois RED novos deram quatro falhas de asserção na c76 e passaram com a cura. Cada mutante deu duas falhas no teste correspondente. [Contagens](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:51) [nao verificado]

- **M1** remove a autorização de relavra explícita antes da K9 e volta a produzir zero julgamentos. [Teste](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:267) [nao verificado]
- **M2** remove a passagem do D5 antes da K9 e volta a produzir zero status completáveis. [Teste](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:285) [nao verificado]
- **M3** ignora a proteção do pós-vínculo e permite relavrar a foto fechada pelo caminho automático. [Teste](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:269) [nao verificado]

A execução dos sete módulos PostgreSQL segue [nao verificado] pela restrição de banco do brief. O commit ficou pendente pela proibição expressa de `git commit` e de escrita em `.git`. O corpo com `LEI-AKITA` está no `r.md`, fora do índice. [Execução](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:71) [Corpo do commit](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:75) [nao verificado]

## 05/12 23:41 · sessao 66ce235cddde · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

Implementei a restauração exata de `previsto_em` pela REGEN. Cada ato confere a guarda vigente e o valor anterior sob trava, altera somente esse campo e grava auditoria estrita com os hashes da empresa. [Porta REGEN](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/portas/regen_exportada.py:105)

O comando usa `--dry` por padrão e projeta o resultado pela função canônica de hash. `--aplicar` exige um snapshot sincronizado antes da escrita. Para reverter, troque `--antes` e `--depois`, usando `NULL` quando for o valor do snapshot. [Comando](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/management/commands/regen_previsto_exato.py:34) · [Hash canônico](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/management/commands/lavrar_dias_pagos.py:54)

**RED-CERTO em memória:** 17 falhas na base, 16 testes novos verdes com a cura e 54 verdes com as regressões adjacentes. Os 18 mutantes detectados incluem retirar a comparação do anterior, tornar a auditoria tolerante a falhas, truncar os microssegundos, escrever em `--dry` e aplicar sem snapshot. [Evidência e descrição dos mutantes](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/red_c1_evidencia.txt:6) [nao verificado]

A suíte inteira, a certificação do Code e do opus e o retorno do hash de produção a `074370a06688` estão **[nao verificado]**. [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:1)

## 05/12 23:28 · sessao 3affc25e1b4e · REGEN-09-PREVISTO-612-935 · censo · origem=Code

RESUMO: achado | proximo: construir a operacao restrita da REGEN e provar os RED em sombra | onde: app/ponto/portas/regen_exportada.py:87  
leis lidas: LEI-AKITA 1–9 e 13 (`CLAUDE.md:11–45`), L-007, L-009, L-092, L-113 e L-123 (`app/docs/LEIS.md:65,67,125,144,155–156`), DINHEIRO 2 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39`), RESPOSTA-09-0512-2305 itens 1–3 (`app/docs/PROMPTS.md:3554`) e DOSSIE-ANTES-DO-CONSTRUTOR (`.claude/skills/fila-e-dossie/SKILL.md:32–34`).

## LEITORES:

- **Tela de fechamento.** `prontidao` testa a presença de `previsto_em` e de `minutos_previstos`. Com ambos, usa o previsto materializado. Sem eles, consulta a grade. A página e os lotes chamam `montar_resumos`, que calcula a prontidão quando há empresa selecionada. `simular_folha` usa o mesmo leitor na foto dos retidos. `app/folha/export.py:1149–1175,1200–1237` · `app/ponto/services/fechamento_lista.py:54,83–90,109–121` · `app/ponto/views.py:1108–1117,1167–1183` · `app/templates/ponto/_fech_linha.html:5–11` · `app/folha/management/commands/simular_folha.py:72–90`
- **PDF e TXT.** O PDF do espelho lê horas, rubricas e `minutos_previstos`. O PDF do export salvo lê `reg.conteudo`, o de retidos lê a classificação e o de validação usa as linhas do export e a ata de `CelulaDia`. O TXT principal e o parcial de retificação usam `montar_linhas_export`, que consome classificação, faltas e rubricas sem testar `previsto_em`. O parcial seleciona os casos por `regen['mudou']`, cuja digital hoje exclui o carimbo. `app/relatorios/pdf_espelho.py:322` · `app/relatorios/cartao_pela_celula.py:67–120,328–330` · `app/folha/views.py:215–220,273–289,845–886` · `app/folha/pdf_export.py:54–66,173–185` · `app/folha/validacao_pdf.py:40–69` · `app/folha/export.py:388–397,434–475,819–849` · `app/chamados/management/commands/materializar_passivo_validado.py:276–302` · `app/ponto/portas/regen_exportada.py:35–38,194–203,221–225`
- **Cópias e fotos.** `_destacar_fechamento` copia o carimbo da linha guardada e também o carrega ao preparar o objeto de leitura nas demais competências. A forma de saída por `CAMPOS` o exclui. A foto persistida da E4B o inclui por metadados e a foto online o exclui. O recálculo lê o carimbo calculado para persistir e a invalidação consulta se está preenchido. As sondas O118, O119 e O120 o incluem em fotos e digitais próprias. `app/ponto/services/fechamento.py:725–732,1102–1107,1349,1838–1841,1963–1987` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78` · `app/chamados/services/foto_e4b.py:15,248–253,291,325–334` · `bin/relavrar_o118_col221.py:22–39` · `bin/relavrar_o119_col221.py:21–38` · `bin/relavrar_o120_col221_09.py:25–29,61–68`
- **Hash alvo.** `_hash_dos_fechamentos` calcula MD5 truncado a 12 caracteres, por empresa e competência, com linhas ordenadas por `colaborador_id`. Inclui `previsto_em` e `derivado_em` e exclui `atualizado_em`. Seus consumidores são o próprio comando antes e depois da lavra, a chamada da fatia de deploy para 09 e 10 e o teste que importa `Command` como `_Lavra` e chama o método pelo alias `_h`. `hash_do_gravado` da REGEN e `carimbo_gravado` têm digitais distintas, ambas com exclusão explícita dos dois carimbos de frescor. `app/ponto/management/commands/lavrar_dias_pagos.py:54–78,91,132–139` · `fatias_agendadas/abono-no-ar/esteira.sh:41–50` · `app/ponto/tests/test_o214_ponta_pequena.py:395–407` · `app/ponto/portas/regen_exportada.py:35–38,56–74` · `app/ponto/management/commands/carimbo_gravado.py:24–36`
- **Crons declarados.** `lavrar_dias_pagos`, `simular_folha` e o backfill E4B constam como atos. `calcular_scores` recebe o mensal destacado, mas usa pontualidade e escala. `gerar_alertas` lê horas extras, `pre_fechamento` lê bloqueios e marcos, `projecoes_vencidas` mede `derivado_em`, o retrato de folha lê veredito, causa e `atualizado_em`, e `vigiar_txt_dominio` compara o SHA do TXT. Agendamento instalado e disparos em produção [nao verificado]. `app/config/crons.py:401,406,746,822–824,1069–1077,1190–1194,1484,1640–1642,1680–1682` · `app/inteligencia/management/commands/calcular_scores.py:87–96` · `app/inteligencia/management/commands/gerar_alertas.py:121–142` · `app/folha/management/commands/pre_fechamento.py:41–77` · `app/ponto/services/fechamento.py:1924–1928` · `app/folha/retrato_folha.py:1163–1182,1433–1435` · `app/folha/services/vigia_txt.py:231–244`

## ESCRITORES:

Censo por AST com resolução de apelidos, seguido da conferência de atribuições, `save()`, argumentos de `update()` e dicionários repassados por `**`. `app/core/censo_escritas.py:287–329,701–741`

| Escritor e apelido | Escrita e consulta à guarda |
|---|---|
| `recalcular_fechamento_mes`, instância `fechamento` | `get_or_create` pode inserir `NULL` inicial. A grade atribui `timezone.now()` ou `None`. O mensal aberto usa `save()` integral e os demais usam `update(previsto_em=fechamento.previsto_em, ...)`. **Consulta a guarda**, com exportação vigente e reconferência sob trava. `app/ponto/services/fechamento.py:700–702,781–784,1029–1063,1111–1114,1264–1280,1291–1350,1748–1760` |
| `invalidar_previsto`, chamada por `_ec_invalida_previsto` | Zera todos os carimbos preenchidos do colaborador e avança `atualizado_em`. **Sem consulta à guarda.** O `post_save` de `EscalaColaborador` chama a função a cada salvamento, inclusive parcial. `app/ponto/services/fechamento.py:1835–1841` · `app/escala/signals.py:137–151` · `app/escala/apps.py:4–9` |
| `restaurar_fechamento`, via `**_upd` | Aceita o campo pelo dicionário e também avança `atualizado_em`, com `derivado_em=NULL` por padrão. **Consulta a tabela da guarda diretamente** e recusa qualquer par listado. `desvio_o68b --reverter` pode encaminhar o campo se a chave vier preenchida no JSON. Os recortes dos outros chamadores identificados o excluem. `app/ponto/services/fechamento.py:1540–1584` · `app/ponto/management/commands/desvio_o68b.py:148–166,192–199` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78,249–251,295–298` · `app/ponto/management/commands/diff_reclassificar_partido.py:285–287` · `app/ponto/management/commands/aplicar_09_he_intra.py:39–40,139–150` |
| `aprovar(fechamento)`, chamado como `_fech.aprovar` | Escrita incidental por `save()` integral da instância gravada. Pode repor um carimbo carregado antes de outra escrita. **Sem consulta à guarda no escritor.** O `save()` do modelo veta aprovado → aprovado. Ocorrência em produção [nao verificado]. `app/ponto/views.py:1502–1512,1546–1547` · `app/ponto/services/fechamento.py:1517–1523` · `app/ponto/models.py:495–506` |

A migração introduz o campo anulável. Há escrita direta em fixtures de teste. Os dois restauradores em `bin/` usam `save(update_fields=VALOR)`, com `VALOR` derivado do recorte que exclui o carimbo. `app/ponto/migrations/0044_fechamentomensal_minutos_previstos.py:27–32` · `app/folha/tests/test_porta_folha.py:94–98` · `app/colaboradores/tests/test_feriado_previa_da_marca.py:80–82` · `bin/restore_relavratura_10_2026.py:29–34,74–81` · `bin/restore_o263_comp10.py:21–27,43–50` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

## DECISOES:

1. **Encaixe.** Operação explícita em `regen_exportada.py`, um colaborador e um mensal existente por ato. O ramo atual recebe um intervalo, chama células, recálculo e retrato. Na guardada, o motivo abre a passagem da célula, enquanto o recálculo e o retrato barram suas escritas. O ramo do carimbo termina após alterar `previsto_em` e gravar a trilha, dentro do escopo específico do item 2. A prova de frota compara os demais campos antes e depois. `app/ponto/portas/regen_exportada.py:87–119,174–217` · `app/ponto/portas/celula.py:213–226` · `app/ponto/services/fechamento.py:781–784,1470–1493` · `app/ponto/services/dia_pago.py:481–493` · `app/docs/PROMPTS.md:3554` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39`
2. **Contrato da porta.** Receber identidade do mensal, colaborador, empresa, competência, valor anterior esperado, valor de destino, autor staff persistido e motivo escrito de ao menos dez caracteres após `strip`. Dentro de `atomic`, seguir a ordem Empresa → Colaborador → mensal, com a trava canônica de entrega, releitura do colaborador e `select_for_update` do mensal. Conferir a identidade e o valor anterior até o microssegundo. Consultar `empresas_com_competencia_guardada`, que exige par na tabela e TXT vigente para aquela empresa. Atualizar exatamente uma linha e somente `previsto_em`. `NULL` é um valor explícito de reversão. `app/ponto/portas/regen_exportada.py:109–117` · `app/folha/export.py:599–611,661–699` · `app/ponto/services/fechamento.py:1029–1063,1748–1760` · `app/ponto/models.py:456–467,481–506`
3. **Trilha e selos.** Dentro do mesmo `atomic`, usar `evento(..., ator=autor, estrito=True)`, com identidade do mensal e do colaborador, direção, motivo, valores exatos antes/depois e hash empresarial nos dois lados. A exceção de auditoria propaga e desfaz a escrita, sem `try/except` novo. Compartilhar a implementação do hash da lavra, preservando a chamada existente no comando. A escrita precisa de uma exceção nominal no selo de escritor e de cobertura explícita no selo de `auto_now`, que hoje exige `atualizado_em` em `update()`. O selo da REGEN deve reconhecer a função exata e exigir que a única coluna escrita seja `previsto_em`. Padrão do dossiê: escritor único. `app/core/observ.py:94–110,137–152` · `app/core/models.py:295–307` · `app/ponto/management/commands/lavrar_dias_pagos.py:54–78` · `app/core/portas.py:496–504` · `app/folha/tests/test_chokepoint_folha_gate.py:34–44,58–73` · `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:41–65,141–177,204–224` · `app/docs/GLOSSARIO.md:12`
4. **Comando e volta.** `regen_previsto_exato` com um colaborador por invocação. `--dry` confere e apresenta o plano, sem escrita no banco nem trilha de ato. `--aplicar` exige `--snapshot`. Guardar em `logs/`, antes do `UPDATE`, a identidade, o valor relido sob trava, o destino, o hash inicial e os valores de `atualizado_em` e `derivado_em` como testemunhas. Serializar instantes em UTC com seis casas e nulos como `null`. Na volta, usar a mesma operação, vincular a trilha do apply confirmado, exigir que o valor aplicado ainda esteja presente e repor a imagem anterior com nova trilha e novos hashes. `app/docs/RELATO.md:308–311` · `app/docs/BACKLOG.md:1516` · `app/ponto/management/commands/aplicar_09_corte_b.py:199–224` · `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–242` · `app/core/observ.py:137–152`
5. **Critério de pronto e risco residual.** Para 09/2026, empresa 2, os destinos são **612 → `2026-09-30T19:56:52.034336+00:00`** e **935 → `2026-09-30T19:56:46.635332+00:00`**. A foto registrou 463 pares e `48a90fc29725` após o zeramento. Após os dois atos, a releitura pelo hash canônico deve retornar **`074370a06688`**, se as linhas e os outros campos do hash continuarem iguais aos da foto. O sinal de escala ainda pode zerar o carimbo após o commit. A cura desse escritor tem aval próprio após a E4B. Estado atual, autoria do disparo histórico e hash após aplicação [nao verificado]. `app/docs/BACKLOG.md:1515–1516` · `app/docs/RELATO.md:4–7,283` · `app/docs/PROMPTS.md:3554` · `app/ponto/management/commands/lavrar_dias_pagos.py:68–78` · `app/escala/signals.py:137–151`

**RED propostos** · `CLAUDE.md:22–28,39–45` · `app/docs/RELATO.md:311`

| Cadastro | Ato | Resposta da regra |
|---|---|---|
| Dois mensais na 09/2026 emp 2, TXT vigente, carimbos nulos e demais campos conhecidos | Staff aplica os dois instantes exatos em atos separados | Um campo de uma linha e uma trilha por ato. O hash da massa de teste retorna ao mesmo hash calculado antes de zerar os carimbos. `app/docs/BACKLOG.md:1516` · `app/ponto/management/commands/lavrar_dias_pagos.py:54–78` |
| Mês exportado fora da tabela, ou 09 listada para empresa sem TXT vigente | Aplicar com staff e motivo válido | Recusa antes de escrever ou auditar o ato. `app/ponto/services/fechamento.py:1748–1760` · `app/folha/export.py:685–699` |
| Mensal guardado, usuário não staff ou motivo vazio | Aplicar ou reverter | Recusa sem alteração e sem trilha de ato. `app/ponto/portas/regen_exportada.py:109–117` |
| Mensal inexistente, identidade divergente ou anterior diferente por um microssegundo | Aplicar com a foto antiga | Recusa sem sobrescrever nem criar mensal. `app/ponto/models.py:456,484–488` · `CLAUDE.md:26–32` |
| Mensal elegível e falha na criação de `LogAuditoria` | Aplicar pela porta real | O erro propaga. A releitura confirma o valor e o hash anteriores e a ausência de trilha de sucesso. `app/core/observ.py:94–110,137–152` · `app/escala/tests/test_vigencia_um_escritor.py:119` |
| Apply confirmado com `null` no snapshot | Reverter pela mesma operação, incluindo variante em que outro ato mudou o carimbo depois | Repõe `NULL` e grava trilha própria quando o aplicado confere. Com divergência, recusa. `app/docs/BACKLOG.md:1516` · `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–242` |
| Alvo elegível e snapshot ausente, inválido ou impossível de persistir | Rodar `--dry` e depois tentar `--aplicar` | A prévia lê sem escrever no banco. O apply para antes da escrita se faltar a imagem de reversão. `app/ponto/management/commands/aplicar_09_corte_b.py:199–224` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:33–39` |

Entrega somente em conversa, com inspeção estática da cópia. Vínculo do checkout ao HEAD indicado e execução dos RED [nao verificado].

perguntas de lei: 0 (`CLAUDE.md:174–184` · `app/docs/PROMPTS.md:3554` · `app/docs/BACKLOG.md:1515–1516`)

## 05/12 23:27 · sessao 64cb1b7dc700 · - · - · origem=Ronald (tmux)

- **Tela e simulação.** `prontidao` usa a presença de `previsto_em` e de `minutos_previstos` para escolher o snapshot. Sem eles, usa a grade. A página principal e os lotes da tela usam o mesmo `montar_resumos` com empresa selecionada. `simular_folha` usa `prontidao` na foto dos retidos. `app/folha/export.py:1149-1175,1200-1237` · `app/ponto/services/fechamento_lista.py:83-90,109-121` · `app/ponto/views.py:1108-1117,1167-1183` · `app/templates/ponto/_fech_linha.html:5-11` · `app/folha/management/commands/simular_folha.py:72-90,124-134`.
- **Cópia, auditoria e invalidação.** `_destacar_fechamento` copia todos os campos concretos fora PK e colaborador, inclusive o carimbo gravado da guardada. A foto persistida E4B lê o carimbo por metadados e a foto online o exclui. O recálculo lê o valor calculado para o `update`, e a invalidação consulta se ele está preenchido. `app/ponto/services/fechamento.py:725-732,1102-1107,1349,1835-1841,1963-1987` · `app/chamados/services/foto_e4b.py:15,248-253,291,325-334`. Os scripts de ato `bin/relavrar_o118_col221.py:22-39`, `bin/relavrar_o119_col221.py:21-38` e `bin/relavrar_o120_col221_09.py:25-29,61-68` incluem o campo em suas próprias digitais e snapshots.
- **Hash alvo.** `_hash_dos_fechamentos` calcula MD5 truncado a 12, ordenado por colaborador no recorte empresa/competência. Inclui `previsto_em` e `derivado_em`. O comando lê e compara antes/depois. A fatia de deploy chama o comando para 09 e 10, e o teste `_h` verifica estabilidade em outro ato da 09. `app/ponto/management/commands/lavrar_dias_pagos.py:54-78,91,132-139` · `app/ponto/models.py:456-466` · `fatias_agendadas/abono-no-ar/esteira.sh:41-50` · `app/ponto/tests/test_o214_ponta_pequena.py:393-409`. A digital por colaborador da REGEN e a foto `carimbo_gravado` têm exclusão explícita dos dois carimbos. `app/ponto/portas/regen_exportada.py:35-38,56-84` · `app/ponto/management/commands/carimbo_gravado.py:24-36,50-56`.
- **PDF e TXT.** O espelho em PDF usa rubricas, horas e `minutos_previstos` sem condicionar pelo carimbo. PDF do TXT salvo usa `reg.conteudo`. PDF dos retidos usa a classificação. PDF de validação junta as linhas do export e referência de `CelulaDia.ata`. TXT principal classifica e monta a partir dos objetos em leitura. TXT parcial seleciona plantadas/exportadas com `regen['mudou']`, carrega os mensais gravados dos afetados e usa o mesmo montador, publicando SHA do conteúdo. Na REGEN existente, `mudou` vem da digital que exclui `previsto_em`. `app/relatorios/pdf_espelho.py:322,529-531` · `app/relatorios/cartao_pela_celula.py:67-74,87-120,328-330` · `app/folha/pdf_export.py:54-66,173-185` · `app/folha/views.py:215-220,273-289,867-886` · `app/folha/validacao_pdf.py:40-52,58-69` · `app/folha/export.py:388-397,434-475,819-849` · `app/chamados/management/commands/materializar_passivo_validado.py:276-302` · `app/ponto/portas/regen_exportada.py:35-38,194-203`.
- **Crons.** `lavrar_dias_pagos`, `simular_folha` e `backfill_fio_morto_e4b` são declarados atos na cópia. `vigiar_txt_dominio` compara a digital SHA do conteúdo TXT, `pre_fechamento` lê bloqueios e marcos, `projecoes_vencidas` mede `derivado_em`. `calcular_scores` recebe o mensal destacado e usa os campos de pontualidade/escala, `gerar_alertas` usa horas extras e o retrato folha usa veredito/causa e `atualizado_em`. `app/config/crons.py:401,406,746,822-824,1069-1077,1190-1194,1484,1640-1642,1680-1682` · `app/folha/services/vigia_txt.py:231-244` · `app/folha/management/commands/pre_fechamento.py:41-61,69-77` · `app/ponto/services/fechamento.py:1924-1928` · `app/inteligencia/management/commands/calcular_scores.py:87-96` · `app/inteligencia/management/commands/gerar_alertas.py:121-142` · `app/folha/retrato_folha.py:1163-1182,1433-1435`. Agendamento instalado e disparos efetivos [nao verificado].

## 05/12 23:26 · sessao e4fe95d9bf81 · - · - · origem=Ronald (tmux)

- **Recálculo.** O alias `fechamento` recebe `timezone.now()` com grade ou `None` quando a grade não responde. Persiste por `save()` integral em mensal aberto e por `update(previsto_em=...)` nos demais estados. Na criação, `get_or_create` admite o valor inicial nulo. Consulta `GUARDA_COMPETENCIA` e a exportação vigente, com conferência sob as travas existentes. `app/ponto/services/fechamento.py:681-702,781-784,1029-1063,1111-1114,1267,1280,1291-1305,1321-1349,1748-1760`
- **Invalidação.** `invalidar_previsto` zera o carimbo preenchido em todas as competências do colaborador e avança `atualizado_em`. A busca encontrou um chamador no `post_save` de `EscalaColaborador` e nenhuma consulta à guarda nesse caminho. A correção da invalidação tem aval próprio e fila após a E4B. `app/ponto/services/fechamento.py:1835-1841` · `app/escala/signals.py:137-151` · `app/escala/apps.py:4-9` · `app/docs/PROMPTS.md:3554` · `app/docs/BACKLOG.md:1515`
- **Restauração genérica.** `restaurar_fechamento` aceita o campo pelo `**_upd`, recusa toda competência que conste da tabela de guarda, avança `atualizado_em` e põe `derivado_em=NULL` por padrão. `desvio_o68b --reverter` pode passar `previsto_em` se a chave constar do JSON com valor não nulo em um colaborador selecionado pela divergência. Os demais chamadores identificados passam recortes sem o campo. `app/ponto/services/fechamento.py:1540-1584` · `app/ponto/management/commands/desvio_o68b.py:148-166,192-199` · `app/ponto/management/commands/aplicar_09_corte_b.py:71-78,249-251,295-298` · `app/ponto/management/commands/diff_reclassificar_partido.py:285-287` · `app/ponto/management/commands/aplicar_09_he_intra.py:39-40,139-150`
- **Aprovação individual.** `aprovar(fechamento)` executa `save()` integral e, por isso, pode regravar incidentalmente o `previsto_em` carregado na instância. A tela passa a instância gravada e o método `save()` só veta a transição aprovado → aprovado. A leitura do objeto destacado para decidir a aprovação não protege a escrita contra uma instância desatualizada. Ocorrência em produção [nao verificado]. `app/ponto/views.py:1502-1512,1546-1547` · `app/ponto/services/fechamento.py:1517-1523` · `app/ponto/models.py:495-506`
- **Método.** AST com o varredor da cópia, que segue apelidos de importação, escopos e gerentes, complementado por inspeção de atribuições, argumentos, literais e repasses dinâmicos. Em `bin/`, os dois restauradores com `setattr` limitam a escrita a `CAMPOS` e excluem o carimbo por esse recorte. A migração acrescenta o campo nulo. Os testes gravam diretamente o campo em fixture e também usam objetos sem persistência. `app/core/censo_escritas.py:287-329,701-741` · `bin/restore_relavratura_10_2026.py:29-34,74-81` · `bin/restore_o263_comp10.py:21-27,43-50` · `app/ponto/management/commands/aplicar_09_corte_b.py:71-78` · `app/ponto/migrations/0044_fechamentomensal_minutos_previstos.py:27-32` · `app/folha/tests/test_porta_folha.py:94` · `app/colaboradores/tests/test_feriado_previa_da_marca.py:80-82` · `app/ponto/tests/test_fech_tique_pelo_juiz.py:46-53` · `app/chamados/tests/test_e4b_c4v7_memoria.py:357`
- **Impactos no encaixe.** O selo atual declara `services/fechamento.py` como único módulo escritor de `FechamentoMensal`. A operação nominal da REGEN precisa entrar na declaração e ter selo por operação e estado. Para a guarda vigente, usar a autoridade que exige o TXT vigente e seguir a ordem existente Empresa → Colaborador → mensal. A trava da linha protege o ato, enquanto o sinal existente pode voltar a zerar o carimbo após o commit. `app/core/portas.py:496-504` · `app/folha/tests/test_chokepoint_folha_gate.py:34-44,58-73` · `app/folha/export.py:599-611,661-699` · `app/ponto/services/fechamento.py:1029-1063,1835-1841` · `app/docs/RELATO.md:308-313`

## 05/12 23:25 · sessao 8d191ace38e2 · - · - · origem=Ronald (tmux)

A porta REGEN pode receber uma operação restrita a um mensal, com staff persistido, motivo, `atomic`, trava canônica da empresa e `select_for_update` no mensal. A aplicação deve reconfirmar a guarda combinada com exportação vigente, identidade do mensal e valor anterior exato. Um `UPDATE` restrito a `previsto_em` preserva `atualizado_em`, inclusive em mensal aprovado. A trilha estrita deve integrar a mesma transação. `app/ponto/portas/regen_exportada.py:109-117` · `app/folha/export.py:599-611` · `app/ponto/services/fechamento.py:1748-1760,1835-1841` · `app/ponto/models.py:481-506` · `app/core/observ.py:94-110,137-152`

O snapshot deve estar disponível antes da escrita e registrar a identidade, a preimagem, o valor a aplicar e os hashes consultados. A volta usa a mesma operação, exige que o valor aplicado ainda esteja presente e repõe a preimagem com trilha própria. A função canônica de hash é a de `lavrar_dias_pagos`, que inclui os dois carimbos de frescor. O hash atual da REGEN os exclui, e executar o comando de lavratura pode escrever `DiaPago`. `app/ponto/management/commands/aplicar_09_corte_b.py:199-224` · `app/ponto/management/commands/lavrar_dias_pagos.py:54-78,104-108,118-139` · `app/ponto/portas/regen_exportada.py:35-38,62-74`

O aval específico cobre a restauração dos dois carimbos com trilha e reversão. O item 3 reserva a correção da invalidação para outra obra. A fotografia registra `48a90fc29725` após o zeramento e `074370a06688` antes, com 463 pares e dois carimbos diferentes no universo do hash. O valor atual e o efeito de uma aplicação permanecem [nao verificado]. `app/docs/PROMPTS.md:3554` · `app/docs/BACKLOG.md:1515-1516` · `app/docs/RELATO.md:4-7`

## 05/12 23:15 · sessao baa4d8572a2f · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

A c76 consulta a K9 da própria célula antes da relavra, mesmo quando a reativação encerra a dispensa. No teste de demissão em 20/11 e reativação em 21/11, a competência 11 entregue preservou `concorde` e O66 `0`. A competência 11 aberta relavrou para `furo/FURO_SEM_COBRANCA` após a consulta à K9. [Cartório](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1435) · [Testes](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:198) [nao verificado]

**RED-CERTO.** Na c75, a célula entregue voltou a `furo/FURO_SEM_COBRANCA`, com O66 `1` e zero chamadas à K9. Com a cura, passaram **66 testes em memória**. Os testes derrubaram quatro mutantes que restringiam a K9 aos dias ainda dispensados, pulavam também a competência aberta, removiam a guarda no ramo sem adesão ou consultavam a competência do julgamento. [Evidência](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c76_evidencia.txt:3) [nao verificado]

**RED ORM da c74 [nao verificado].** O ambiente falhou nos imports de `django.core` e `django.contrib`. A execução em memória com os blobs integrais da c74 registrou três falhas de asserção pela regra da classe C. [Evidência ORM e c74](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c76_evidencia.txt:32)

**Commit pendente.** O brief proíbe `git commit` e escrita em `.git`. A cura ficou na cópia com o índice vazio. [Registro da entrega](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c76_evidencia.txt:52) · [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:1) [nao verificado]

## 05/12 23:13 · sessao 8ab1657428e7 · REGEN-09-PREVISTO-612-935 · leitura · origem=Code

RESUMO: achado | proximo: desenhar na REGEN a operacao restrita de restaurar e reverter previsto_em | onde: app/ponto/portas/regen_exportada.py:87  
leis lidas: LEI-AKITA 1, 5, 7–9 (`CLAUDE.md:11-31`), L-007, L-009, L-092 e L-113 (`app/docs/LEIS.md:65,67,125,155-156`), DINHEIRO 2 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`), RESPOSTA-09-0512-2305 itens 2 e 3 (`app/docs/PROMPTS.md:3554`).

### 1. O que a REGEN faz hoje

**A porta atual não aceita um valor para `previsto_em`.** Ela recebe um colaborador e um intervalo, regenera as células por vínculo e tenta recalcular o mensal e retratar `DiaPago`. Nas competências em que o recálculo escreve, ele persiste os campos calculados do mensal, incluindo horas, DSR, saldo, grade, motivos e carimbos. Com grade calculada, `previsto_em` recebe `timezone.now()`. Se a grade ficar sem resposta, recebe `NULL`. Nenhum desses ramos repõe o instante do dump. [app/ponto/portas/regen_exportada.py:87](/home/ronald/codex_ws/603559c71cbff193c5c488dbde523d2215383cf4/app/ponto/portas/regen_exportada.py:87) · `app/ponto/portas/regen_exportada.py:174-193` · `app/ponto/services/fechamento.py:1264-1280,1298-1350`

**Na 09/2026 guardada da empresa 2, o recálculo e o retrato são barrados.** O motivo passado pela REGEN abre a guarda da **célula** via `apesar_da_lavra`. A guarda do **mensal** continua barrando a escrita, e `retratar_exportada` também retorna barrado. A porta ignora esses retornos e segue até a trilha. Assim, pode haver regeneração de células e registro `regen_em_exportada` com o mensal intacto e `previsto_em` ainda nulo. `app/ponto/portas/regen_exportada.py:174-217` · `app/ponto/portas/celula.py:213-226` · `app/ponto/services/fechamento.py:700-702,781-784,1470-1493,1748-1760` · `app/ponto/services/dia_pago.py:481-493`

O chamador de produção encontrado no código é `materializar_passivo_validado` → `reparar` → `_trabalhar_o_par`, após plantar batida em competência exportada. O comando é declarado como ato sob aval. A própria REGEN exige `autor.is_staff`, uma instância de `Colaborador` e motivo escrito de pelo menos dez caracteres. A Pauta DP e o TXT parcial ficam no chamador. `app/config/crons.py:885-890` · `app/chamados/management/commands/materializar_passivo_validado.py:67-83,112-114,276-300` · `app/chamados/services/passivo_validado.py:479-516` · `app/ponto/portas/regen_exportada.py:107-119`

A trilha persistida fica em `LogAuditoria`, ação `regen_em_exportada`, modelo `FechamentoMensal` e `objeto_id` igual ao **PK do colaborador**. `usuario` e `criado_em` registram quem e quando. O motivo vai na descrição e os hashes, a régua e o recorte dos campos ficam em `valor_antes` e `valor_depois`. Há também um `WARNING`. O hash da porta e sua foto de campos omitem `previsto_em`, e a auditoria usada hoje pode falhar sem abortar o ato. `app/ponto/portas/regen_exportada.py:35-38,56-84,204-225` · `app/ponto/management/commands/aplicar_09_corte_b.py:71-78` · `app/core/auditoria.py:17-27` · `app/core/observ.py:94-110,128-152` · `app/core/models.py:295-307`

### 2. Menor encaixe dentro da porta

**Hoje não há caminho pela REGEN para restaurar o instante exato com trilha e reversão.** O restaurador genérico `restaurar_fechamento` recusa a mera presença do par na guarda e, onde pode escrever, avança `atualizado_em` e põe `derivado_em` em `NULL` por padrão. A reversão existente da REGEN de célula repõe DNA do dia. `app/ponto/services/fechamento.py:1540-1584` · `app/ponto/portas/celula.py:820-847`

O menor encaixe é uma operação explícita em `regen_exportada.py`, **um colaborador por ato**, com as mesmas exigências de staff e motivo. Sob transação e trava da linha, conferir a guarda vigente, a empresa, a competência, o mensal existente e o valor anterior esperado. O único campo escrito seria `previsto_em`, com o timestamp UTC exato do aval. Ida e volta usariam a mesma operação, com `NULL` aceito na volta quando constar no snapshot. Registrar os valores exatos e o hash da empresa antes/depois com o escritor canônico `evento(..., estrito=True)`, para a falha de auditoria desfazer a escrita, sem `try/except` novo. O ramo termina após a conferência do mensal e a trilha, sem chamar regeneração de células, recálculo ou retrato. `app/docs/PROMPTS.md:3554` · `app/docs/BACKLOG.md:1516` · `app/ponto/portas/regen_exportada.py:107-119,174-217` · `app/ponto/services/fechamento.py:1748-1760` · `app/core/observ.py:94-110,137-152`

### 3. Hash e critério de pronto

O hash de `lavrar_dias_pagos` **inclui `previsto_em` e `derivado_em` e exclui `atualizado_em`**. Na foto da `autopsia09c`, os 463 pares tiveram quatro diferenças, das quais só os dois `previsto_em` entram no hash. Restaurar **612 → `2026-09-30T19:56:52.034336+00:00`** e **935 → `2026-09-30T19:56:46.635332+00:00`** basta para voltar a **`074370a06688`** se o conjunto de linhas e os demais campos do hash continuarem iguais à foto. Valor atual em produção e hash após restauração [nao verificado]. [app/ponto/management/commands/lavrar_dias_pagos.py:68](/home/ronald/codex_ws/603559c71cbff193c5c488dbde523d2215383cf4/app/ponto/management/commands/lavrar_dias_pagos.py:68) · [autopsia09c/r.md:4-15](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/autopsia09c/r.md:4)

### 4. Risco de zerar de novo

**O signal está ativo.** Qualquer `post_save` de `EscalaColaborador`, inclusive criação, salvamento parcial ou salvamento sem mudança efetiva, chama `invalidar_previsto`. O filtro alcança todas as competências do colaborador com o carimbo preenchido. Portanto, um novo `save` de um vínculo de 612 ou 935 basta para zerar de novo a 09 e avançar `atualizado_em`. `app/escala/apps.py:4-9` · `app/escala/signals.py:137-151` · `app/ponto/services/fechamento.py:1835-1841`

- **Tela e portas de cadastro.** A tela de vínculo chama `executar_vinculo`, que faz `save()` ou `create()`. Troca de calendário, encerramento pela tela e correção retroativa também passam por `save()`. A REGEN do mensal chama a porta de células com os vínculos já carregados. `app/colaboradores/views.py:245-246,449` · `app/escala/views.py:270-273` · `app/colaboradores/services/vinculo.py:284-300,453-465,829-848,991-998` · `app/ponto/portas/regen_exportada.py:143-147,174-185`
- **Cron.** Nas rotinas declaradas que conferi, `termometro_regua` grava o vínculo via `QuerySet.update()`, e `efetivar_desligamentos_agendados` fecha vigências também via `update()`. Ambos passam sem `post_save`. O `censo_fase_12x36` agendado roda com `--lavrar`. A chamada que salva vínculo fica no ramo `--curar`. `ajustar_escalas_auto` pode criar vínculo, mas é declarado como ato sob aval, sem cron. Agendamento instalado em produção, novo disparo para esses dois e autoria do evento de 04/12 [nao verificado]. `app/config/crons.py:428-441,628-639,1220-1222` · `app/escala/regua_defesa.py:745,768` · `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:52-58` · `app/colaboradores/services/desligamento.py:167-169` · `app/colaboradores/services/vinculo.py:641-655,858-868,1062-1084,1116-1130` · `app/ponto/management/commands/censo_fase_12x36.py:267-268,423-427` · [autopsia09c/r.md:21](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/autopsia09c/r.md:21)

### 5. Snapshot de reversão

Por colaborador, guardar em `logs/` **antes do apply** a identidade (`FechamentoMensal.pk`, `colaborador_id`, empresa, mês e ano) e o `previsto_em` lido sob trava, com `NULL` explícito ou UTC com microssegundos. Esse é o campo a repor na volta. Guardar também `atualizado_em` e `derivado_em` como testemunhas de que os outros carimbos ficaram intactos, mais o hash empresarial antes/depois. A volta deve conferir que o valor ainda é o aplicado, repor o valor do snapshot pela mesma porta e gravar sua própria trilha. O `NULL` visto para ambos na autópsia é histórico. O snapshot tem de ler o valor do momento do ato. `app/docs/BACKLOG.md:1516` · `app/ponto/models.py:408-412,456-488` · `app/ponto/management/commands/lavrar_dias_pagos.py:68-78` · [autopsia09c/r.md:10-15](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/autopsia09c/r.md:10)

A entrega foi somente leitura, aqui na conversa. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 05/12 23:12 · sessao 9b941914c9e4 · INVENTARIO-GERADOR · construtor · origem=Code

A c17 acrescenta dois testes. A c16 já aplicava as duas regras, então o validador foi mantido. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c17_evidencia.txt:9) [nao verificado]

- **M6** tornou `art.` opcional. O teste falhou porque o gerador aceitou `clt: 66`. [Teste](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_fonte_em_dados.py:820) · [RED](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c17_evidencia.txt:16) [nao verificado]
- **M7** deu ao gerador uma cópia do validador com regex próprio. O teste falhou na identidade da função. Na execução sem mutação, o teste também confirmou que gerador e censo chamam o validador da bateria. [Teste](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_fonte_em_dados.py:825) · [RED](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c17_evidencia.txt:40) [nao verificado]

Os **124 testes** dos dois módulos passaram, incluindo os dois novos. Certificação pelo Code e pelo opus [nao verificado]. [Regressão](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c17_evidencia.txt:77) [nao verificado]

O commit ficou bloqueado pela proibição de commit e de escrita em `.git` no brief. [Relato](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:8) [nao verificado]

## 05/12 23:02 · sessao d16918ac8345 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c2 passou em **16 testes isolados**, com dublês de ORM e fuso. Os mutantes (a) e (c) falharam em memória pelas asserções esperadas. A suíte Django e os dados de produção ficam [nao verificado]. A certificação cabe ao Code e a verificação final ao opus. [Evidência da execução](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/red_c2_evidencia.txt:4) [nao verificado]

- **Mutante (a).** Troquei a chamada ao juiz por `agora - margem > fim`, usando apelidos para `janela_turno_de` e `timedelta`. `test_ninguem_recalcula_o_prazo_da_aberta` apontou o leitor mutado. O novo teste da guarda também falhou nos três subcasos ao reinstalar a versão da c1, que só reconhecia soma. [Guarda AST](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_contract_juiz_expiracao.py:164) [nao verificado]
- **Mutante (c).** Troquei `data_turno` pela data de `agora` na consulta do vínculo. `test_noturno_sem_fim_gravado_conserva_o_vinculo_da_vespera_ate_o_prazo` falhou porque a candidata já havia sumido às 11h de 30/10. Na c2, ela ainda conta às 11h e sai às 11h00min01s. [Teste noturno](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_colabs_em_turno_stored.py:127) [nao verificado]
- **Semselo5.** O teste passou com o sítio legado presente no censo e falhou ao suprimir, separadamente, a detecção de sítios novos e a de entradas velhas. A checagem da árvore foi renomeada como guarda estrutural e acusou a exceção antiga recolocada em `ABERTO`. [Evidência do semselo5](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/red_c2_evidencia.txt:20) [nao verificado]

[R.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:1) · [Evidência RED-CERTO](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/red_c2_evidencia.txt:8)

_10810 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
