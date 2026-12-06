# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 17:54** · publicado em **06/12/2026 17:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 17:54 · sessao 2b13ff694f23 · REGEN-09-PREVISTO-612-935 · sonda · origem=Code

RESUMO: verde 0 | proximo: encerrar a prova de frota | onde: app/docs/PROMPTS.md:3562

**PRONTO na prova de frota pós-apply da empresa 2, competência 09/2026.** O dado raspado informa hash `074370a06688` pelos dois métodos e zero mudanças de dinheiro, hora ou motivo nos **463/463 pares**. Esse é o critério do `!` para a prova de frota. [app/docs/PROMPTS.md:3562](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/docs/PROMPTS.md:3562)

**1. Hash.** A função real e a receita retornaram `074370a06688` no AGORA, igual ao ANTES de 04/12 às 04:00. A sequência dos anexos foi `48a90fc29725 → 64b3497f1af5 → 074370a06688`. O hash de frota inclui `previsto_em` e `derivado_em` e exclui `atualizado_em`. [app/ponto/portas/regen_exportada.py:164](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/ponto/portas/regen_exportada.py:164) · [app/ponto/management/commands/lavrar_dias_pagos.py:68](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/ponto/management/commands/lavrar_dias_pagos.py:68)

**2. Comparação campo a campo.** A sonda informa **463 linhas no AGORA, 463 pares e 0 sem par**, com **2 diferenças de campo** no total. O modelo define um fechamento por colaborador, mês e ano. [app/ponto/models.py:488](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/ponto/models.py:488)

**(a) `previsto_em` / `derivado_em` — 0 DIF.** Os anexos registram a reposição de `previsto_em` para `2026-09-30T19:56:52.034336Z` em 612 e `2026-09-30T19:56:46.635332Z` em 935, os valores do ANTES registrados na obra. [app/docs/BACKLOG.md:1520](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/docs/BACKLOG.md:1520)

**(b) `atualizado_em` / `aprovado_*` / `criado_em` — 2 DIF.** As duas linhas abaixo são do dado raspado, em UTC. O escritor da REGEN avança `atualizado_em` ao repor `previsto_em`. [app/ponto/services/fechamento.py:1641](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/ponto/services/fechamento.py:1641)

| colaborador_id | campo | antes | agora |
|---:|---|---|---|
| 612 | `atualizado_em` | `2026-09-30T19:56:52.035399Z` | `2026-12-06T20:51:10.614329Z` |
| 935 | `atualizado_em` | `2026-09-28T03:44:52.971120Z` | `2026-12-06T20:51:12.045039Z` |

**(c) Qualquer outro campo — 0 DIF em 463/463 pares.** As duas linhas de (b) esgotam o total informado pela sonda. [app/docs/PROMPTS.md:3562](/home/ronald/codex_ws/e36dfb405af769ae089596cdb51c96eec4a5add3/app/docs/PROMPTS.md:3562)

A execução e o COPY integral da sonda ficam [nao verificado] de forma independente. Os resultados de produção acima vêm do trecho raspado fornecido.

## 06/12 17:47 · sessao 808c9512b53d · ACORDA-FATIA2-0612 · leitura · origem=Code

RESUMO: achado | proximo: fixar o relogio do PROXIMO no juiz unico e provar os dois sentidos da troca | onde: bin/rc_sem_colher.py:324

**ACORDA-FATIA2-0612, árvore `de5863b4c`.** Conferi os arquivos citados contra o commit. Os dois pontos da segunda reprovação são o relógio do rc na validação da porta e a decisão de consumo repetida em `ja_publicado`. Fiz sondas em memória. Os selos de shell ficaram sem execução, pois criam e apagam arquivos. `logs/ACORDA-FATIA2-0612/final/laudo_c2.md:3–7`, `bin/tests/test_colher_rc.sh:6–7`, `bin/tests/test_rc_sem_colher.sh:80–81`.

## 1. Censo fechado e efeito por leitor

Em `bin/`, incluindo `bin/tests/`, a busca no commit encontrou **quatro chamadas diretas executáveis de `vai_consumir`** (`colheu`, `proximo_colhido`, `paradas` e um selo) e **duas de `consumiu`** (`colheu` e `paradas`). A porta usa o apelido de módulo `juiz`. A busca em `app/` e por apelidos adicionais de método deu zero chamadas. Os casos que exercitam os métodos pela saída do juiz estão no quadro. `bin/rc_sem_colher.py:331`, `bin/rc_sem_colher.py:453`, `bin/rc_sem_colher.py:553–554`, `bin/colher_rc.py:16`, `bin/tests/test_colher_rc.sh:237–241`.

| Leitor | Pergunta e relógio de hoje | Efeito de contar da publicação |
|---|---|---|
| `colheu` → `_obras_vivas` | Para rc zero, pergunta primeiro por `LANCADO` do caminho com hora ≥ `int(mtime_rc)`. Se faltar, pergunta se é gatilho em `pendentes` e se `agora - mtime_rc < 180`. A foto retira os colhidos da seleção e desconsidera escritos nas suas pastas ao calcular `outro`. | Rc velho com plano fresco passa a sair da seleção. Rc novo com plano vencido volta a concorrer. Um `LANCADO` válido continua retirando o rc zero, mesmo sem PROXIMO. `bin/rc_sem_colher.py:245–250`, `bin/rc_sem_colher.py:319–331`. |
| `sem_colher` via `_obras_vivas` | Usa o rc selecionado, idade pelo mtime do rc, marca V6, fim da obra e avanço pelo mtime de `outro` ou do PROXIMO, com folga de 5 s. | Pode mudar o rc selecionado e, com ele, a linha. Um PROXIMO recém-armado mais de 5 s depois do rc velho já cala **essa** linha hoje. No sentido inverso, rc novo e sem marca pode aparecer com o PROXIMO velho. `bin/rc_sem_colher.py:245–250`, `bin/rc_sem_colher.py:408–423`. |
| `paradas`, ramo de caminho | Para arquivo existente, cobra se faltarem tanto `consumiu` (trilha × mtime do alvo) quanto `vai_consumir` (idade do alvo), respeitando fim, job, lease e a deduplicação com `sem_colher`. Pode apontar para `logs/OUTRA-OBRA/...`. | Rc velho com plano fresco deixa de acusar pelo caminho. Rc novo com plano vencido passa a poder acusar, salvo se já saiu em `RC SEM COLHER` ou outro filtro se aplicar. O relógio é o do plano que fornece **aquele gatilho**, inclusive quando a trava é de outra obra. `bin/rc_sem_colher.py:286–301`, `bin/rc_sem_colher.py:533–559`. |
| `sem_proxima` → `proximo_colhido` | Recebe a foto e o mesmo `ac`. A classe `armada` consulta `vai_consumir` pelo mtime do rc. A lista tem seu próprio prazo, mais de 15 min desde o fim do minuto da marca V6. | Rc velho com marca vencida e plano fresco pode deixar de listar. Rc novo com plano vencido volta à seleção, mas a marca **desse rc novo** ainda não pode ter 15 min. A troca também pode mudar qual rc antigo chegaria à lista. `bin/rc_sem_colher.py:245–250`, `bin/rc_sem_colher.py:440–454`, `bin/rc_sem_colher.py:479–504`. |
| `colher_rc._prepara`, **candidato** | `juiz.Acorda(..., plano=plano)` recebe o candidato em memória e usa o mtime do rc. `ja_publicado` vale quando o arquivo de destino existe e tem o mesmo texto. Numa troca de plano, a porta também veta caminho de gatilho ou lançador já reservado. | Candidato novo com rc velho pode passar usando a publicação que a porta está prestes a realizar. Candidato idêntico ao arquivo vencido usa a idade do arquivo existente e só recupera `armada` por consumo válido. Repetir a chamada não renova a versão publicada. `bin/colher_rc.py:86–87`, `bin/colher_rc.py:104–120`, `bin/colher_rc.py:159–171`. |
| `colher_rc._prepara`, **plano atual** | A segunda chamada, com `ja_publicado=True`, classifica o PROXIMO atual para a mesma chave V6. Com marca antiga e classe válida, preserva o plano. Senão, `_passo` ainda pode impedir a substituição por haver passo utilizável. | Um plano atual fresco pode ganhar a classe com rc velho. Um plano vencido com rc novo perde a classe por pendência, mas a guarda de `_passo` ainda pode levar a rc 2 em vez de autorizar a substituição. Consumo válido ainda preserva o plano. `bin/colher_rc.py:120–128`, `bin/colher_rc.py:184–186`, `bin/rc_sem_colher.py:449–462`. |
| Selo direto `armada_sem_reserva_extra` | Instancia `juiz.Acorda` com `ob.agora`, chama `vai_consumir` com mtime de rc de 60 s e compara com `juiz.proximo_colhido`. A reserva de outro lançador para o mesmo rc não tira a pendência do juiz. | O plano recém-escrito continua fresco. A asserção deve migrar para a assinatura nova e continuar provando a mesma política de reserva. `bin/tests/test_colher_rc.sh:232–241`, `bin/rc_sem_colher.py:286–301`. |

**Leitores da saída.** `ESPERA_UNICA` pergunta ao juiz na entrada. No laço, só pergunta quando algum `.rc` tem `ctime` posterior à marca recuada 180 s. Se um plano for publicado agora para rc com `ctime` antigo e for o único caso, a espera pode entrar enquanto o plano está fresco e deixar passar o vencimento até o próximo chamado, mesmo que o juiz já pudesse listar. O `vercodex` executa o juiz sem flags e imprime sua saída. `OCIOSA` recebe a mesma foto, mas usa `ultimo`, calculado antes de excluir qualquer escrita por consumo, e seu prazo próprio de 600 s. `bin/disjuntor.py:3042–3056`, `/home/ronald/.local/bin/vercodex:163–169`, `bin/rc_sem_colher.py:245–250`, `bin/rc_sem_colher.py:715–728`.

**`bin/acorda.py`.** É a fonte de `_plano` e `_passo`. O executor consulta esses dois, a pausa e as reservas por caminho. Pode lançar com PROXIMO de qualquer idade. Já hoje, um par `RESERVADO` pode ser pendente para o juiz e bloqueado para o executor. Assim, vencer os 180 s devolve o rc à avaliação da sessão e o cron ainda pode lançar esse passo. As menções do Stop nessa busca são autoridades que o vigia consulta, e o selo de RAIAS chama `defeito_raias`. `bin/rc_sem_colher.py:137–139`, `bin/rc_sem_colher.py:286–301`, `bin/acorda.py:111–152`, `bin/rc_sem_colher.py:682–689`, `bin/tests/test_raias_viva.sh:60–66`.

## 2. Onde a publicação fica registrada

- **Arquivo e escritores.** A versão visível fica em `logs/<OBRA>/PROXIMO.md`, com `- estado: armada`, `- quem: pista`, `- travada por`, `- lanca`, `- sha` e `- cadeia` opcional. Há **dois caminhos de escrita** na árvore. Na F1, `codex_pergunta.sh::_enc_grava` publica por `mv` sob `lanca.lock`, após o commit da porta. A porta de colheita usa `_publica` com `os.replace` sob a mesma trava, antes da marca V6. O “UM escritor” do wrapper é declarado **dentro daquela porta**. `bin/acorda.py:30–32`, `bin/acorda.py:39–73`, `bin/codex_pergunta.sh:587–615`, `bin/codex_pergunta.sh:1184–1189`, `bin/colher_rc.py:66–81`, `bin/colher_rc.py:143–171`.
- **Instante disponível.** O `st_mtime` do PROXIMO publicado é legível e o vigia já lê texto e mtime pelo mesmo descritor. É a hora da escrita da versão, que pode anteceder o rename. Na colheita há `flush`, `fsync` e conferência entre escrita e rename. O arquivo não tem campo com instante de publicação. O `fim` do `.id` do wrapper antecede o armamento, o `ARMOU` do stderr não carimba a hora e a V6 registra a marca da colheita e o minuto do rc. `bin/rc_sem_colher.py:235–239`, `bin/acorda.py:30–32`, `bin/codex_pergunta.sh:590–611`, `bin/codex_pergunta.sh:1179–1187`, `bin/colher_rc.py:70–76`, `bin/rc_sem_colher.py:146–148`.
- **Trilha e lei.** `disparos.tsv` tem escritor único, `acorda._registra`. Coluna 1 é a hora do evento, colunas 4 e 5 são rc e lançador. `SHA_PLANO`, `RESERVADO` e `LANCADO` são registrados durante o despacho. Um PROXIMO pode estar publicado antes de existir qualquer linha na trilha. A proposta adota o **mtime da versão publicada** como relógio operacional, com os escritores existentes. Exigir o instante exato do rename ou um histórico durável de publicações requer fechar pela LEI-AKITA 7/9 a fonte e seu escritor canônico, cobrindo também a F1 pétrea. `bin/acorda.py:104–108`, `bin/acorda.py:132–152`, `bin/tests/test_colher_rc.sh:133–140`, `CLAUDE.md:26–32`, `bin/codex_pergunta.sh:297–302`.

## 3. Contraexemplos concretos

| À hora `T` | Hoje → relógio da publicação |
|---|---|
| **Rc zero `T−2400 s`, PROXIMO armado `T−10 s`, sem `LANCADO`.** | `vai_consumir` falso → verdadeiro. Na porta, publicar pela primeira vez passa de recusa a aceite se passar as demais guardas. No vigia, com V6 de 35 min atrás, some `RC SEM PROXIMA`. Sem V6, a folga de `sem_colher` já deixa o rc fora, mas `OBRA PARADA` pela trava de caminho pode sumir com a troca. `bin/rc_sem_colher.py:324–331`, `bin/rc_sem_colher.py:414–422`, `bin/rc_sem_colher.py:490–503`, `bin/rc_sem_colher.py:550–556`, `bin/colher_rc.py:104–116`. |
| **PROXIMO armado `T−300 s`, rc zero `T−30 s`, sem `LANCADO`.** | `vai_consumir` verdadeiro → falso. Sem marca ou avanço, aparece `RC SEM COLHER`. Com marca recente, pode aparecer `OBRA PARADA` pela trava de caminho. No laço da espera com `ctime` recente, o novo veredito já pode acordar na primeira consulta que enxergar o rc. `bin/rc_sem_colher.py:324–331`, `bin/rc_sem_colher.py:408–423`, `bin/rc_sem_colher.py:550–556`, `bin/tests/test_rc_sem_colher.sh:1045–1057`. |
| **Rc zero sem PROXIMO e sem `LANCADO`.** | `vai_consumir` falso nos dois relógios. Sem marca nem avanço, pode dar `RC SEM COLHER`. Com marca vencida, pode dar `RC SEM PROXIMA`. Se a sessão trouxer um candidato válido para a primeira publicação, aplica-se o caso da porta acima. `bin/rc_sem_colher.py:286–301`, `bin/rc_sem_colher.py:408–423`, `bin/rc_sem_colher.py:484–503`, `bin/colher_rc.py:104–116`. |
| **PROXIMO armado, rc zero e `LANCADO` do par depois do rc.** | `consumiu` verdadeiro mesmo depois do teto. `colheu` retira o rc e `paradas` deixa de acusar pelo caminho. A porta ainda precisa aceitar o plano idêntico ao recuperar uma colheita interrompida entre publicar e gravar a V6. `bin/rc_sem_colher.py:319–331`, `bin/rc_sem_colher.py:455–462`, `bin/rc_sem_colher.py:553–555`, `bin/tests/test_colher_rc.sh:287–311`. |

## 4. O que `ja_publicado` acrescenta

`consumiu(caminho, mtime)` responde por **qualquer lançador** registrado para aquele caminho de rc. O ramo `ja_publicado` só chega depois de `vai_consumir` falso e exige plano publicado, rc zero e `LANCADO` do **par exato** `(gatilho, lanca)` de uma das arestas do plano. Ambos usam `>= int(mtime_rc)`. Exemplo com pendência falsa: `LANCADO(red/r.rc, outra/lanca.sh)` satisfaz `consumiu` hoje, mas o plano publicado `red/r.rc → inteira/lanca.sh` é recusado. Uma delegação direta à assinatura atual aceitaria esse falso positivo. Apagar o ramo sem repor o reconhecimento do par perderia o retry legítimo após `LANCADO`. `bin/rc_sem_colher.py:273–282`, `bin/rc_sem_colher.py:319–322`, `bin/rc_sem_colher.py:449–462`, `bin/tests/test_colher_rc.sh:287–311`.

A delegação preserva os casos se **`Acorda.consumiu` oferecer a consulta pelo par do plano publicado**, além da consulta por caminho que `colheu` e `paradas` já fazem. A colheita fornece a versão lida do destino. O juiz associa a aresta e consulta a trilha. Um candidato diferente só passa pela consulta de pendência antes da publicação. `bin/colher_rc.py:86–109`, `bin/colher_rc.py:120–128`, `bin/rc_sem_colher.py:273–282`, `bin/rc_sem_colher.py:319–331`, `bin/rc_sem_colher.py:455–462`.

## 5. Selos e lacunas

- **RED previsto — `armada_fora_do_teto`.** O rc tem 40 min e o PROXIMO acabou de ser escrito. O selo exige `RC SEM PROXIMA`, que some com o relógio novo. Para provar vencimento, a fixture precisa envelhecer o PROXIMO explicitamente. O caso atual serve para provar que o plano novo segura o rc velho. `bin/tests/test_colher_rc.sh:51–76`, `bin/tests/test_colher_rc.sh:224–229`.
- **RED previsto — `caso_espera_pendente`.** A fixture arma o plano com 300 s de idade e cria o rc no laço. Hoje exige silêncio até o teto. Pela publicação, o juiz lista. `caso_espera_pendente_vence` já usa plano de 300 s e exige alerta em menos de 4 s. Deve continuar passando, mas pode passar **já na entrada** e deixar de provar a transição. As âncoras textuais dos mutantes `parada-sem-pendente` e `pendente-sem-teto` também dependem da expressão atual. `bin/tests/test_rc_sem_colher.sh:1028–1057`, `bin/tests/test_rc_sem_colher.sh:1255–1257`, `bin/tests/test_rc_sem_colher.sh:1268–1276`.
- **Controles.** `armada` e `dispara` usam rc de 60 s. `sem_marca_orfa` e `mesmo_rc` protegem os retries. `caso_encadeado` cobre rc não zero, recibo anterior ao rc refeito e linha parcial. `caso_trava_satisfeita` cobre arquivo já consumido. O selo da ACORDA cobre despacho e devolução à sessão. O selo do wrapper prova a publicação F1. `bin/tests/test_colher_rc.sh:133–155`, `bin/tests/test_colher_rc.sh:287–311`, `bin/tests/test_colher_rc.sh:343–368`, `bin/tests/test_rc_sem_colher.sh:932–957`, `bin/tests/test_acorda.sh:674–745`, `bin/tests/test_codex_pergunta.sh:1184–1209`.
- **Lacunas a selar.** Primeira publicação pela porta com rc zero de mais de 3 min, seguida de passagem real da ACORDA. Mesmo rc e plano com relógio controlado nos lados de 180 s, inclusive etapa tardia da cadeia. Retry com par exato, par diferente e só `RESERVADO`. `paradas` por caminho de outra obra. Espera com `ctime` velho e sem outro `.rc` para provocar nova consulta. `bin/tests/test_colher_rc.sh:224–241`, `bin/tests/test_colher_rc.sh:287–311`, `bin/tests/test_rc_sem_colher.sh:943–957`, `bin/tests/test_rc_sem_colher.sh:1040–1057`, `bin/tests/test_acorda.sh:674–698`, `bin/disjuntor.py:3053–3056`.
- **Pétrea.** A proposta de código fica em `bin/rc_sem_colher.py` e `bin/colher_rc.py`, com selo em `bin/tests/test_colher_rc.sh`. Reancorar `test_rc_sem_colher.sh` exige mão autorizada pela Pétrea. `test_acorda.sh`, `test_agente_no_modelo.sh` e `test_codex_pergunta.sh` também caem na regra dos selos. Mudar a frequência da espera seria alteração explícita em `bin/disjuntor.py` e no contrato descrito no `CLAUDE.md`. `bin/codex_pergunta.sh:285–302`, `bin/tests/test_rc_sem_colher.sh:3`, `bin/tests/test_acorda.sh:764`, `bin/tests/test_agente_no_modelo.sh:397–434`, `bin/tests/test_codex_pergunta.sh:1184–1209`, `CLAUDE.md:196–210`.

## 6. Contrato proposto de `Acorda.vai_consumir`

1. Recebe o caminho canônico do rc. A instância de `Acorda` tem a raiz, um `agora`, a trilha e a foto dos planos. `bin/rc_sem_colher.py:309–327`.
2. Cada gatilho pendente carrega o lançador e o `st_mtime` do PROXIMO que o originou, com texto e mtime do mesmo descritor. Toda a cadeia herda a mesma publicação. `bin/rc_sem_colher.py:235–239`, `bin/rc_sem_colher.py:286–301`, `bin/acorda.py:88–101`.
3. Na validação prévia da porta, candidato novo usa `agora` como instante hipotético da publicação. Se o texto for o da versão já instalada, usa o `st_mtime` lido do destino. `bin/colher_rc.py:45–51`, `bin/colher_rc.py:86–109`, `bin/colher_rc.py:159–171`.
4. O universo vem de `_plano` e `_passo`, com rc zero, lançador utilizável, regras da cadeia e trilha de reservas de hoje. Em pausa, o conjunto de pendências é vazio. `bin/acorda.py:39–101`, `bin/rc_sem_colher.py:286–301`.
5. Retorna verdadeiro se o caminho é o gatilho desse passo e `agora − instante_da_publicação < 180 s`. A igualdade vence. Ausência de plano, de passo ou de instante para versão publicada dá falso. `bin/rc_sem_colher.py:143`, `bin/rc_sem_colher.py:324–327`.
6. `consumiu` usa `LANCADO >= int(mtime_rc)`, por caminho para os leitores gerais e pelo par exato na recuperação de plano publicado com rc zero. Sai `ja_publicado` como ramo de decisão. `bin/rc_sem_colher.py:273–282`, `bin/rc_sem_colher.py:319–331`, `bin/rc_sem_colher.py:449–462`.
7. `colheu`, `sem_colher`, `sem_proxima`, `paradas` e a porta herdam o veredito. O teto governa a pendência vista pela sessão. O executor continua julgando o despacho pelas regras de `_passagem`. `bin/rc_sem_colher.py:809–817`, `bin/colher_rc.py:104–128`, `bin/acorda.py:111–152`.

## 06/12 17:43 · sessao e85ab9b0f171 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: revisar os 62 juizos paralelos com caminho para dinheiro | onde: app/core/contratos_estruturais.py:229

## Resultado

No commit `ae65946fbacd02a1d80f233bbd90fcec43a1944f`, **232 ocorrências vivas, zero MORTO**. Conferi os arquivos do REGISTRO contra os blobs do commit e localizei cada expressão no escopo e ordinal que o teste usa. São **198 linhas de dados no REGISTRO**. A diferença de **34** vem das linhas com mais de um ordinal. A `DIVIDA_DIA_DA_BATIDA` seleciona **87** das 232 ocorrências pela classe J registrada. `app/ponto/tests/test_contract_no_batida_date.py:110`, `app/ponto/tests/test_contract_no_batida_date.py:150`, `app/ponto/tests/test_contract_no_batida_date.py:487`, `app/ponto/tests/test_contract_no_batida_date.py:506`.

Encontrei **64 DINHEIRO + J pela classe registrada** e **62 DINHEIRO + J pela função que a expressão exerce hoje**. O destino segue o uso do valor no ramo. Um comando pode chegar a DINHEIRO quando a data muda o plantio, a lavra ou a retenção do TXT. A tabela indica os caminhos condicionais e os ramos para os quais só há prova em teste. Variação de valores em produção [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:146`, `app/ponto/services/fechamento.py:1384`, `app/ponto/portas/celula.py:1130`, `app/folha/views.py:187`.

As **oito expressões** de `FORMAS_LEGADAS`, em **seis escopos**, já estão nas linhas abaixo. São `nucleo.py:184` duas vezes, `:227`, `:241`, `diff_calculador.py:244`, `e6_piso_autopsia.py:91`, `motor_calculo_v2.py:2691` e `triagem_batida.py:560`. O detector inclui essas formas antes de numerar as ocorrências. As duas chaves baixadas de `fechar_adesao_com_batida` já estão fora do REGISTRO. `app/ponto/tests/test_contract_no_batida_date.py:124`, `app/ponto/tests/test_contract_no_batida_date.py:134`, `app/ponto/tests/test_contract_no_batida_date.py:148`, `app/ponto/tests/test_contract_no_batida_date.py:620`.

### Referências usadas na tabela

Os caminhos da tabela começam em `app/`. Classe sem seta significa que confere. `J→P`, por exemplo, significa J no REGISTRO e P pelo uso atual. Quando as ocorrências têm a mesma prova, a linha da tabela dá todos os endereços. `×2` na mesma linha física indica duas expressões distintas. `app/ponto/tests/test_contract_no_batida_date.py:125`, `app/ponto/tests/test_contract_no_batida_date.py:146`, `app/ponto/tests/test_contract_no_batida_date.py:497`.

| Juiz ou operação citada | Resposta e endereço |
|---|---|
| `dia_do_turno_da_batida` | Dia da marca identificada por PK. Pode reapresentar a marca para o julgamento. `ponto/turnos.py:2977` |
| `dia_das_batidas` | Mapa por PK. Usa o dia do turno reclamante e mantém o dia físico para a marca sem reclamante. `ponto/turnos.py:2942`, `ponto/turnos.py:2997` |
| `Turno.data_turno` | Dia já atribuído pelo pareador. `_data_do_turno` resolve a véspera e `_mk` publica o dia. `ponto/turnos.py:255`, `ponto/turnos.py:319`, `ponto/turnos.py:1177` |
| `batidas_do_dia_turno` / `batidas_apuraveis` | O primeiro dá as marcas do dia julgado. O segundo dá o universo e admite limites por instante. `ponto/turnos.py:3307`, `ponto/turnos.py:2907` |
| `dia_do_turno_da_celula` / `EC.marcos_do_dia` | A célula já declara o dia. O vínculo fornece os marcos para esse dia. `ponto/turnos.py:2991`, `escala/models.py:1109` |
| `ResultadoMes.dia_da_jornada` | Mapa por identidade do período no resultado calculado. Dentro do motor, `_dia_do_turno` fornece o mapa de entrada antes da publicação do resultado. `ponto/motor_calculo_v2.py:987`, `ponto/motor_calculo_v2.py:2744`, `ponto/motor_calculo_v2.py:3011` |
| `data_local` | Conversão para o dia físico no fuso local. Serve à geometria e à apresentação civil. `ponto/turnos.py:52` |

As últimas etapas abaixo se repetem. As linhas da tabela citam o ponto por onde o valor entra em cada cadeia.

| Cadeia citada | Caminho comprovado |
|---|---|
| **Registro de batida** | `ponto/registro_batida.py:212` grava → `:216` e `:249` passam o evento → `ponto/services/fechamento.py:2173` recalcula → `:1384` grava o mensal e `:1424` lavra `DiaPago`. |
| **Lavratura da célula** | `chamados/signals.py:195` e `:227–230` reabrem o julgamento da célula do dia forte → `ponto/services/cartorio.py:2237`, `:2014` e `:2037` julgam e lavram → `ponto/portas/celula.py:1393` e `:1117–1130` agendam recálculo quando a lavra muda → `ponto/services/fechamento.py:2173`. A retenção também lê o veredito lavrado em `folha/export.py:1084`, `:1368` e `:1424`. |
| **Pergunta de hora** | `chamados/services/disputa_emissao.py:419–460`, `:684` e `:696` emitem a pergunta → `chamados/services/validacao.py:711` processa a validação → `chamados/services/materializacao.py:2099` chama o ramo que planta em `:1630` → registro de batida. |
| **Motor e mensal** | `ponto/urls.py:31` → `ponto/views.py:1284` → `ponto/services/fechamento.py:964` chama a apuração, que roda `calcular_mes` em `:412` → mensal em `:1384` e `DiaPago` em `:1424`. |
| **Grade viva** | `escala/utils.py:2228` ou `:2230` → `:2481` → `ponto/services/fechamento.py:599` e `:608`. Na falta de foto, `escala/services/leitor_celula.py:260–270` vincula sobras da grade às batidas. O resultado muda `FechamentoMensal.turnos_abertos` em `ponto/services/fechamento.py:1244–1249` e `:1399`. A grade também entra na lavratura da célula por `ponto/services/cartorio.py:1275`. |

## Censo por sítio

### API e chamados

| Arquivo:linha | Função | Classe | Destino | Juiz a perguntar | Prova |
|---|---|---|---|---|---|
| `api/views.py:303` | `api_me` | E | TELA | SEM JUIZ para contador civil. `dia_das_batidas` se o indicador passar a ser por jornada. | `api/urls.py:64` → resposta em `api/views.py:363`. |
| `api/views.py:591` | `api_bater_ponto` | J | DINHEIRO | SEM JUIZ para a marca retroativa inédita. `dia_do_turno_da_batida` exige PK. Depois de fixado o dia, `EC.marcos_do_dia` fornece o previsto. | `api/urls.py:67` → `api/views.py:595–607` escolhe vínculo, marcos e tipo → `:661` registra. |
| `api/views.py:629` | `api_bater_ponto` | J | DINHEIRO | SEM JUIZ para a S inédita sem turno aberto. A marca aceita pode consultar `dia_do_turno_da_batida`. | `api/urls.py:67` → `api/views.py:629–633` decide incluir o motivo → `:755–776` emite pergunta de hora. |
| `api/views.py:632` | `api_bater_ponto` | J→P | TELA | `dia_do_turno_da_batida`, já chamado em `api/views.py:757`. | `api/urls.py:67` → `api/views.py:755–763` apaga ou substitui esse valor provisório antes da emissão em `:775`. O valor civil inicial termina ali. |
| `api/views.py:646` | `api_bater_ponto` | J | DINHEIRO | `Turno.data_turno` do turno aberto em `api/views.py:643`, via `turno_aberto_de` em `ponto/turnos.py:2282`. | `api/urls.py:67` → `api/views.py:643–651` consulta a falta e decide o motivo → `:775` emite pergunta de hora. |
| `api/views.py:726` | `api_bater_ponto` | J | DINHEIRO | `dia_do_turno_da_batida`, com a marca registrada em `api/views.py:661`. | `api/urls.py:67` → `api/views.py:724–739` carimba `data_turno` na auditoria → `chamados/catalogo/modulos.py:168` e `chamados/signals.py:227–230` usam o dia para disparar a lavratura da célula. |
| `api/views.py:1016` ×2 | `api_chamados_v2.<lambda>` | E | TELA | SEM JUIZ. São carimbos de criação e atualização do chamado. | As duas chaves ordenam a lista em `api/views.py:1013–1016` → `api/urls.py:73`. |
| `api/views_core.py:289` | `api_me` | E | TELA | SEM JUIZ para contador civil. `dia_das_batidas` se a pergunta for por jornada. | `config/urls_core.py:6` → `api/urls_core.py:13` → resposta em `api/views_core.py:349`. |
| `api/views_core.py:575` | `api_bater_ponto` | J | DINHEIRO | SEM JUIZ pré-PK para a retroativa inédita. `EC.marcos_do_dia` recebe o dia quando conhecido. | `api/urls_core.py:14` → `api/views_core.py:579–591` escolhe vínculo, marcos e tipo → `:650` registra. |
| `api/views_core.py:618` | `api_bater_ponto` | J | DINHEIRO | SEM JUIZ para S inédita sem turno aberto. Depois do registro, `dia_do_turno_da_batida`. | `api/urls_core.py:14` → `api/views_core.py:618–623` decide o motivo → `:747–768` emite pergunta de hora. |
| `api/views_core.py:621` | `api_bater_ponto` | J→P | TELA | `dia_do_turno_da_batida`, já consultado em `api/views_core.py:749`. | `api/urls_core.py:14` → `api/views_core.py:747–755` apaga ou substitui o valor provisório antes da emissão em `:767`. |
| `api/views_core.py:635` | `api_bater_ponto` | J | DINHEIRO | `Turno.data_turno` do aberto retornado em `api/views_core.py:632`. | `api/urls_core.py:14` → `api/views_core.py:632–641` decide o motivo → `:767` emite pergunta de hora. |
| `api/views_core.py:718` | `api_bater_ponto` | J | DINHEIRO | `dia_do_turno_da_batida` com a marca de `api/views_core.py:650`. | `api/urls_core.py:14` → `api/views_core.py:716–739` data a auditoria → `chamados/catalogo/modulos.py:168` e `chamados/signals.py:227–230` selecionam a célula a julgar. |
| `chamados/detector_anomalias.py:140` | `detectar_batida_fora_escala` | J | DINHEIRO | `dia_do_turno_da_batida` pela PK que já está com o chamador. Depois, vínculo e `EC.marcos_do_dia`. | `:146–166` escolhe vínculo e avaliação → `api/views.py:711–739` ou `api/views_core.py:700–739` gera auditoria no ramo leve → lavratura da célula. O ramo grave vai à pergunta de escolha em `chamados/catalogo/perguntas.py:82–85`. |
| `chamados/juizes.py:55` | `_dia_da_batida` | J | DINHEIRO | `dia_do_turno_da_batida` pela PK de `:54`. | `chamados/juizes.py:133` → `chamados/services/disputa_emissao.py:231–254` seleciona chamado/dia → `:419–460` emite pergunta de hora, a partir de `api/views.py:775` e `api/urls.py:67`. |
| `chamados/juizes.py:172` | `_dia_do_contexto_fraco` | J | DINHEIRO | SEM JUIZ para ISO legado sozinho. Pode ser hora de recepção. Se houver PK recuperável, `dia_do_turno_da_batida`. | `chamados/juizes.py:154–168` identifica a limitação → `:141` e `:232` devolvem o fallback → `chamados/services/disputa_emissao.py:231–254` usa dia do fato na emissão de pergunta de hora. |
| `chamados/juizes.py:206` | `dias_do_fato` | J | DINHEIRO | `dia_das_batidas`, em lote por colaborador e PK. | `ponto/management/commands/curar_residuo_bug115.py:66`, `:77–87` e `:133–146` usam o dia para gerar e julgar célula → lavratura da célula. |
| `chamados/juizes.py:278` | `_plantio_na_hora_do_slot` | J→P | DINHEIRO | `dia_do_turno_da_celula` ou `data_evento` quando disponível. SEM JUIZ para o `ts` do slot sem essa âncora. | `chamados/juizes.py:274–287` monta bordas físicas para procurar plantadas → `:841` verifica lastro → `chamados/services/materializacao.py:2111–2117` confirma ou desfaz a batida da pergunta de hora. |
| `chamados/management/commands/auditar_disputas.py:111` | `Command.handle` | J | COMANDO | `dia_do_turno_da_batida`. A seguir, `EC.marcos_do_dia`. | `Command.handle` em `:62` → `:112–123` escolhe os marcos → saída de auditoria em `:239`. |
| `chamados/management/commands/carimbar_por_batida_coincidente.py:81` | `Command.handle` | J | COMANDO | `dia_do_turno_da_batida` para a candidata de `:80`. | `Command.handle` em `:47` → `:82–100` escolhe célula e carimba auditoria leve → saída em `:109–112`. |
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py:103` | `_fonte_viva` | P | DINHEIRO | `Turno.data_turno` e `dia_do_turno_da_batida` em `:161` dão o dia novo. `data_local` compara a chave histórica. | `:156` chama `_fonte_viva` → `Command.handle` em `:196`, `:213` e `:242` seleciona a migração → `:445` re-chaveia pergunta viva → `chamados/services/materializacao.py:1620–1630` usa o novo dia se a resposta for plantada. |
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py:159` | `classificar` | P | COMANDO | `dia_do_turno_da_batida`, já consultado em `:161`. `data_local` identifica a chave antiga. | `:152–161` só chega à expressão no ramo já materializado → `Command.handle` em `:213`, `:242` e `:445` pode re-chavear a pergunta, preservando o plantio existente conforme `chamados/services/fio.py:1317–1324`. |
| `chamados/services/acoes_chamado.py:36` | `acao_aprovar_excecao` | P→J | DINHEIRO | `dia_do_fato` forte se houver dia declarado, `chamados/juizes.py:89–124`. SEM JUIZ para reconstruir o dia da marca apenas de `criado_em` e hora. | `chamados/urls.py:15` → `chamados/views.py:429` → `acoes_chamado.py:38–51` compõe o instante e registra a marca aprovada. |
| `chamados/services/acoes_chamado.py:396` | `montar_contexto_detalhe` | E | TELA | SEM JUIZ para a inspeção crua. `dia_das_batidas` para uma inspeção por jornada. | `chamados/views.py:550–552` → `chamados/urls.py:15`. |
| `chamados/services/desvio_escala.py:61` ×2 | `medir_desvio` | P | TELA | `batidas_apuraveis` com limites por instante para a carga. | `:103` e `:110` → `chamados/services/explicador.py:201` → `chamados/services/fio.py:559` → `chamados/views.py:890` e `chamados/urls.py:42`. Ambas as pontas alimentam a amostra. |
| `chamados/services/desvio_escala.py:65` | `medir_desvio` | J | TELA | `dia_das_batidas` com PKs. `:65–68` hoje agrupa por data civil e recua a madrugada. | Mesma cadeia do modal. O outro consumidor usa o resultado como nota/causa de auditoria em `ponto/management/commands/flip_automatico.py:67–80` e `ponto/services/flip_batida.py:47–50`. |
| `chamados/services/disputa_emissao.py:729`, `:730` | `_orfao_resolvido_cross_meianoite` | J | DINHEIRO | `Turno.data_turno` para pertinência. `data_local` para medir a travessia física. | As duas datas decidem `dref in (de, ds)` em `:731` → `:797`, `:810`, `:1080` e `:1102` permitem ou suprimem a pergunta → `ponto/management/commands/detectar_ausencias.py:795–805` é uma raiz de emissão. |
| `chamados/services/disputa_emissao.py:1213` | `criar_disputa_a_partir_de_chamados_orfaos` | J | DINHEIRO | `resolver_data_evento` em `escala/servico_jornada.py:495`, que consulta `dia_do_turno_da_batida`. Já é chamado depois da classificação, em `:1219`. | `ponto/management/commands/detectar_ausencias.py:805` → `:1214–1231` decide motivo e emite pergunta de hora. |
| `chamados/services/limbo_folgas.py:36` | `sugerir_folga` | J | DINHEIRO | `dia_das_batidas` para agrupar as entradas por jornada. | `ponto/management/commands/detectar_ausencias.py:237` → `limbo_folgas.py:63–70` grava sugestão → `chamados/views.py:435` aceita pela rota `chamados/urls.py:15` → `limbo_folgas.py:82–92` muda folgas → `escala/services/cadastro_tipo.py:353–356` regenera e invalida o mensal. |
| `chamados/services/limbo_folgas.py:37` ×2 | `sugerir_folga` | P | DINHEIRO | `batidas_apuraveis` com janela por instante para ambas as pontas. | As duas pontas selecionam a amostra que vira a sugestão persistida em `limbo_folgas.py:63–70` e aplicada em `:92`, pela cadeia de `:36`. |
| `chamados/services/limbo_folgas.py:158` ×2 | `semana_muda` | J | DINHEIRO | SEM JUIZ de atribuição para a pergunta literal sobre sete dias civis sem registro. `batidas_apuraveis` por instante atende essa pergunta. `dia_das_batidas` se a regra passar a contar dias de turno. | As duas pontas decidem o booleano de `:156–158` → `:167` → `ponto/management/commands/detectar_ausencias.py:761–765` decide agrupamento e `:795–805` pode emitir pergunta de hora. Também `limbo_folgas.py:325–332` → `:284` fecha cobrança. |
| `chamados/services/materializacao.py:402` | `_achar_batida_origem` | P | DINHEIRO | SEM JUIZ para `criado_em` isolado. Carga por instante e `dia_do_turno_da_batida` após identificar a marca. | `chamados/services/disputa_emissao.py:1201–1219` escolhe a origem e a pergunta de hora → raiz em `ponto/management/commands/detectar_ausencias.py:805`. |
| `chamados/services/materializacao.py:452` | `_plantio_preenche_furo_na_data` | J | COMANDO | SEM JUIZ para o plantio hipotético desse ramo sem pergunta nem PK. | O ramo exige `pergunta is None` em `:451`. Os chamadores de produção em `:236`, `:958` e `:1533` passam a pergunta. O ramo é exercitado em `ponto/tests/test_plantio_adapter.py:50`, `:59` e `:65`. Chamador de produção que o ative [nao verificado]. |
| `chamados/services/materializacao.py:473` | `_plantio_preenche_furo_na_data` | P | DINHEIRO | `dia_do_turno_da_celula` para o dia declarado. `data_local` para comparar o instante com a geometria de seus marcos. | `:1533` consulta a guarda antes da criação em `:1630` → pergunta de hora e registro de batida. |
| `chamados/services/passivo_validado.py:119` | `_dia_do_plantio` | J | DINHEIRO | `dia_do_turno_da_celula` ou dia forte da pergunta. SEM JUIZ para o instante hipotético sem ambos. | `chamados/management/commands/materializar_passivo_validado.py:68` e `:104` → `passivo_validado.py:361–380` escolhe a competência → `:499` e `:509` executam plantio e regeneração. |
| `chamados/services/passivo_validado.py:365` | `reparar` | E | COMANDO | SEM JUIZ a substituir no contador que compara a competência do instante com a do fato. `:361` já obtém o dia do fato. | `:365–366` aumenta contador de divergência → saída em `chamados/management/commands/materializar_passivo_validado.py:113`. |
| `chamados/services/passivo_validado.py:603` | `_plantar_o_dia` | E | COMANDO | SEM JUIZ a substituir na lista de datas físicas da mensagem. | `:603` produz os dias impressos em `:608–612` → `reparar` e o comando em `materializar_passivo_validado.py:104–113`. |
| `chamados/services/passivo_validado.py:605` | `_plantar_o_dia` | J→P | DINHEIRO | `data_local` para testar a distância física à janela medida. O dia de referência vem da pergunta/célula. | `:499` → `:593–605` testa a borda e pode desfazer o plantio em `:607–623` → raiz em `materializar_passivo_validado.py:104`. |
| `chamados/services/tarefa_do_dia.py:132` | `instancias_do_turno` | E | TELA | `dia_do_turno_da_celula` e `EC.marcos_do_dia` para a origem do marco previsto. A data publicada é a do instante do marco. | `tarefa_do_dia.py:703`, `:720` e `:1224` → `colaboradores/services/calendario.py:115`, `:163` → `colaboradores/views.py:2045` e `colaboradores/urls.py:24`. |
| `chamados/services/verbos.py:211` | `coletar_lente` | E | TELA | SEM JUIZ. Agrupa pelo carimbo de abertura do chamado. | `chamados/views.py:1500` → `chamados/urls.py:26`. |
| `chamados/services/verbos.py:321` | `placar_aceite._jan_pos_cobranca` | E | TELA | SEM JUIZ. Data do log da cobrança. | `verbos.py:347–351` → `chamados/views.py:1508` → `chamados/urls.py:26`. |
| `chamados/services/verbos.py:347` | `placar_aceite` | E | TELA | SEM JUIZ. Data da resposta à cobrança. | `verbos.py:351` → `chamados/views.py:1508` e `folha/views_retrato.py:549–551`, que publica o placar. |

### Colaboradores, core, escala, férias, folha e pautas

| Arquivo:linha | Função | Classe | Destino | Juiz a perguntar | Prova |
|---|---|---|---|---|---|
| `colaboradores/management/commands/corrigir_escala_retroativa.py:96` ×2, `:97` | `Command._rodar` | E | COMANDO | SEM JUIZ a substituir para a coluna física `BATEU`. `dia_das_batidas` se a inspeção for por jornada. | `handle:48` → as duas pontas e a projeção alimentam `:124` e `:131–136`. A aplicação em `:162` tem seus próprios argumentos. |
| `colaboradores/services/calendario.py:378` | `contexto_calendario` | E | TELA | SEM JUIZ para a data física de evidência. `marcacoes_cruas_por_dia` em `ponto/turnos.py:3009` responde à exibição histórica por jornada, inclusive para retratadas. | Calendário em `colaboradores/services/calendario.py:768` → `colaboradores/views.py:2045`, `:2065` → `colaboradores/urls.py:24`. |
| `colaboradores/services/detalhe.py:36` ×2, `:39`, `:41` | `contexto_detalhe` | E | TELA | SEM JUIZ para as duas janelas civis de evidência GPS. | `:20–22` e `:45–49` → `colaboradores/views.py:493` → `colaboradores/urls.py:23`. |
| `core/cell.py:10`, `:15` | `cell_ultimas_batidas` | E | TELA | SEM JUIZ para os dois contadores civis do feed. | Registro em `core/cell.py:6`, render em `:20` → `core/live_cell.py:13–22` → `core/urls.py:16`. |
| `core/esteira_vigia.py:1082` | `instante_de_ontem` | P | COMANDO | SEM JUIZ. Dia de relógio usado na suíte. | `core/esteira_vigia.py:1358–1361` → CLI em `:1627`, `:1653`. |
| `core/filtro.py:133` | `dia_de` | P | TELA | SEM JUIZ. Conversor de ca

[truncado em 20000 de 59048 caracteres]

## 06/12 17:37 · sessao 6da91199c4a8 · - · - · origem=Ronald (tmux)

Conferi os 88 sítios das linhas 151–290 do REGISTRO e enviei ao agente principal as provas e os subtotais. O sinal de criação de chamado faz os carimbos das APIs escolherem a célula a julgar e, sob as guardas da lavra, a competência a recalcular. A projeção em `materializacao.py:452` existe no código, mas encontrei apenas testes que exercitam seu ramo, pois os três chamadores de produção fornecem `pergunta`. [app/chamados/signals.py:222](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/chamados/signals.py:222) [app/ponto/portas/celula.py:1130](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/ponto/portas/celula.py:1130) [app/chamados/services/materializacao.py:452](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/chamados/services/materializacao.py:452)

## 06/12 17:36 · sessao fa800ef714d2 · - · - · origem=Ronald (tmux)

Auditei as linhas 292–402 do REGISTRO. As provas de chamada, destinos, juízes e divergências foram enviadas ao agente principal por função e ocorrência.

Os pontos com efeito financeiro demonstrado incluem a guarda de competência, os ramos do motor, a aceitação de batidas, o cartório, o crédito parcial e a lavra de `DiaPago`. O cartório também afeta a retenção do TXT pelo veredito e pelos protestos gravados. app/ponto/janelas.py:96, app/ponto/motor_calculo_v2.py:2663, app/ponto/registro_batida.py:194, app/ponto/services/cartorio.py:2014, app/ponto/services/fechamento.py:1236, app/ponto/services/dia_pago.py:395, app/folha/export.py:1084.

As divergências mais nítidas de classe são `detectar_par_relampago` J→P, pois a data só monta o recorte e o dia vem de `par_completo`, e `flip_automatico` J→E, pois a data alimenta diagnóstico e notas. Em `esmeril_espelho`, :179 conserva J pelo limiar de dias distintos e :186 é evidência E, pois o limiar subsequente conta elementos agrupados pelo valor de HE. app/ponto/management/commands/detectar_par_relampago.py:178, app/ponto/management/commands/detectar_par_relampago.py:181, app/ponto/management/commands/flip_automatico.py:65, app/ponto/management/commands/flip_automatico.py:77, app/ponto/services/esmeril_espelho.py:179, app/ponto/services/esmeril_espelho.py:186.

O fallback civil do oráculo está vivo e coberto em teste. A lavra passa pares já identificados pelo mapa do motor, portanto o efeito do fallback na lavra efetiva fica [nao verificado]. A versão `oraculo` grava sua própria linha de `DiaPago`. app/ponto/calculador/nucleo.py:141, app/ponto/tests/test_calculador_regras.py:171, app/ponto/calculador/alimentacao.py:92, app/ponto/services/fechamento.py:1479, app/ponto/services/fechamento.py:1504.

A contagem independente do literal deu 198 linhas de dados, expandidas em 232 sítios, dos quais 87 J, 90 P e 55 E. As seis chaves de `FORMAS_LEGADAS` abrangem oito expressões já presentes no REGISTRO. app/ponto/tests/test_contract_no_batida_date.py:124, app/ponto/tests/test_contract_no_batida_date.py:134, app/ponto/tests/test_contract_no_batida_date.py:150, app/ponto/tests/test_contract_no_batida_date.py:497.

## 06/12 17:35 · sessao 6ab5069c9402 · - · - · origem=Ronald (tmux)

Auditei os 78 ordinais de 60 linhas do REGISTRO entre 403 e 483. Pela classe registrada, são 52 DINHEIRO, 7 TELA, 14 COMANDO e 5 RELATORIO. A classificação mantém explícito o fallback de `papel_por_minuto_da_ata` presente no código sem chamador de produção encontrado que omita `batidas`. `app/ponto/tests/test_contract_no_batida_date.py:403`, `app/ponto/tests/test_contract_no_batida_date.py:483`, `app/ponto/turnos.py:1610`, `app/ponto/turnos.py:1910`, `app/ponto/turnos.py:2271`, `app/ponto/motor_calculo_v2.py:548`, `app/ponto/services/fechamento.py:403`.

A cadeia de `_autoresolve_f2_f4` alcança o fechamento quando a transição da cobrança altera a ata ou o veredito. A escolha civil do chamado acontece antes da transição que aciona o cartório. `app/ponto/services/triagem_batida.py:590`, `app/ponto/services/triagem_batida.py:611`, `app/chamados/models.py:683`, `app/chamados/models.py:313`, `app/chamados/signals.py:230`, `app/ponto/services/cartorio.py:2037`, `app/ponto/portas/celula.py:1130`.

## 06/12 17:32 · sessao c941b103d332 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: obter a trilha do FM 2761 e medir a frota em leitura | onde: app/ponto/services/fechamento.py:504

**O FM 2761 de 07/2026 está no universo na foto fornecida.** A sonda mostra `no_universo True` nos sete FMs do col145. A situação na data da criação e na data da aprovação é [nao verificado].

### 1. Quem criou e quem aprovou

- **Criação.** O FM traz `criado_em` de **31/07/2026 às 00:50:25.614606 UTC−3**. A função que cria na cópia é `recalcular_fechamento_mes`, via `get_or_create` com status `aberto`. O botão Recalcular, o comando com `--apply` e o recálculo por evento chamam essa função. O trecho fornecido não inclui eventos de `LogAuditoria`. Usuário e porta que disparou a criação em julho [nao verificado]. `app/ponto/models.py:481`, `app/ponto/services/fechamento.py:1165`, `app/ponto/views.py:1284`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/services/fechamento.py:2173`.
- **Aprovação.** O FM traz `aprovado_por=656` e `aprovado_em` de **19/08/2026 às 15:17:55.367386 UTC−3**. O ato pelo `LogAuditoria` e a função que o executou em agosto são [nao verificado]. Na cópia, `aprovar_lote` grava tanto para o botão do Ponto quanto para **Gerar TXT**. `aprovar` grava para a aprovação individual. Como `atualizado_em` é anterior à aprovação na sonda, os carimbos são compatíveis com o `update()` de `aprovar_lote`, que preserva esse campo. O TXT registra `aprovacao_por_geracao` com `objeto_id=0`, competência, empresa e quantidade, sem discriminar os FMs. `app/ponto/models.py:474`, `app/ponto/models.py:482`, `app/ponto/services/fechamento.py:1588`, `app/ponto/services/fechamento.py:1600`, `app/ponto/views.py:1394`, `app/ponto/views.py:1547`, `app/folha/views.py:215`.
- **Demais escritores de linhas existentes na cópia.** O recálculo atualiza os campos derivados e preserva o carimbo de aprovação. `restaurar_fechamento` atualiza os campos recebidos. As reaberturas limpam o carimbo e as invalidações atualizam os campos de projeção. `app/ponto/services/fechamento.py:1368`, `app/ponto/services/fechamento.py:1384`, `app/ponto/services/fechamento.py:1611`, `app/ponto/services/fechamento.py:1619`, `app/ponto/services/fechamento.py:1674`, `app/ponto/services/fechamento.py:1736`, `app/ponto/services/fechamento.py:1938`, `app/ponto/services/fechamento.py:1985`.

### 2. Desligamento, competência e portas

- **Regra do universo.** Quem tem `situacao='desligado'` entra se `data_demissao` for igual ou posterior ao **início** da janela da empresa. Data nula ou anterior exclui. Com corte 21, a janela de 07/2026 vai de **21/06 a 20/07**. A sonda não traz a situação, a data de desligamento nem o corte efetivo do col145 [nao verificado]. `app/colaboradores/services/desligamento.py:38`, `app/ponto/services/fechamento.py:554`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:66`.
- **Nascimento e aprovação.** `recalcular_fechamento_mes` parte do universo e só o restringe ao receber IDs. O endpoint **Aprovar em lote** opera sobre FMs abertos já existentes e pode carimbar um FM fora do universo se ele passar pelas travas. Com `0,00 h`, o lote sem seleção barra por `conta_vazia`. Com IDs selecionados, dispensa essa trava e mantém as de turno aberto e 12×36 sem âncora. A aprovação individual exige leitura no universo, e o TXT monta seus candidatos a partir dessa apuração. Qual porta foi usada no FM 2761 [nao verificado]. `app/ponto/services/fechamento.py:722`, `app/ponto/views.py:1302`, `app/ponto/views.py:1336`, `app/ponto/views.py:1394`, `app/ponto/views.py:1512`, `app/folha/export.py:934`, `app/folha/views.py:181`.
- **Saldo na rescisão.** A posição lê o saldo gravado do último FM `aprovado` ou `exportado`, sem filtro de universo. Na amostra, ela selecionaria o **2761**, com saldo `0,0 h`. A data do rótulo vem do fim da janela desse FM. `app/folha/services/rescisao.py:71`, `app/folha/services/rescisao.py:125`.

### 3. Outros FMs da frota

**Zero no recorte do col145. Total da frota [nao verificado].** Para medir em leitura, selecionar FMs com `status` em `('aprovado', 'exportado')`, excluir o `pk=2761` para contar os demais e, em cada par `(mes, ano)`, excluir os `colaborador_id` retornados por `universo_da_competencia(mes, ano)`. Contar as linhas restantes por competência, empresa e status, e somar. `app/ponto/models.py:401`, `app/ponto/services/fechamento.py:504`, `app/ponto/services/fechamento.py:554`.

## 06/12 17:32 · sessao 48b25c538629 · - · - · origem=Ronald (tmux)

- A sonda mostra o FM 2761 `aprovado`, `no_universo=True`, criado em **31/07/2026 00:50:25.614606 UTC−3** e com carimbo do usuário **656** em **19/08/2026 15:17:55.367386 UTC−3**. O trecho não inclui linhas de `LogAuditoria`. Autor da criação, identidade além do ID e portas acionadas em produção [nao verificado]. Os campos do carimbo e os timestamps são definidos em `app/ponto/models.py:474-482`.
- O escritor regular de criação na cópia é `recalcular_fechamento_mes`, com `get_or_create` que nasce `aberto` em `app/ponto/services/fechamento.py:1157-1168`. Grava cálculos de abertos em `:1361-1368` e atualiza cálculos dos demais preservando o carimbo em `:1369-1385`. Entradas que convergem nele incluem botão Recalcular (`app/ponto/views.py:1284`), CLI `--apply` (`app/ponto/management/commands/recalcular_fechamento.py:121-132`), recálculo por evento (`app/ponto/services/fechamento.py:2142,2173`) e regeneração de exportada (`app/ponto/portas/regen_exportada.py:190`). A CLI e o recálculo por evento trazem referências a 24/09 e 27/09 no código, respectivamente, então o censo atual não permite atribuí-los a julho (`app/ponto/management/commands/recalcular_fechamento.py:1-12`, `app/ponto/services/fechamento.py:2100`).
- Os escritores de aprovação são `aprovar_lote` (`app/ponto/services/fechamento.py:1588-1597`) para o botão de lote (`app/ponto/views.py:1394`) e o carimbo do TXT (`app/folha/views.py:215-225`), e `aprovar` (`app/ponto/services/fechamento.py:1600-1605`) para a aprovação individual (`app/ponto/views.py:1547`). `atualizado_em` anterior a `aprovado_em` é compatível com os dois atos de `aprovar_lote`; `aprovar` usa `save()` integral e aciona o `auto_now` (`app/ponto/models.py:482`). O TXT registra evento agregado `aprovacao_por_geracao` com `objeto_id=0` (`app/folha/views.py:223-225`). No censo de alterações da linha, `restaurar_fechamento` pode atualizar campos explicitamente recebidos, inclusive os do carimbo, pois a implementação exclui apenas as chaves identificadoras (`app/ponto/services/fechamento.py:1644-1654,1665-1679`). Reaberturas e invalidações gravam em `app/ponto/services/fechamento.py:1611,1619,1736,1938,1985`.
- Pela regra, estado desligado é `situacao='desligado'`; nesse estado só entra com demissão não nula e igual ou posterior ao início da janela da empresa. O filtro tem limite inferior, sem limite superior (`app/colaboradores/services/desligamento.py:26-47`, `app/ponto/services/fechamento.py:554-565`, `app/ponto/janelas.py:22-33,66-69`). A sonda não inclui situação, data ou corte e os sete FMs constam `True`. O recálculo usa obrigatoriamente o universo (`app/ponto/services/fechamento.py:721-726`). O botão de lote começa com FMs gravados e carimba os que passam pelas travas, sem confrontar o universo (`app/ponto/views.py:1302-1308,1327-1344,1394`). Conta vazia trava o modo cego, e a seleção explícita dispensa essa trava (`app/folha/export.py:937-942`, `app/ponto/views.py:34,1336`). Na cópia, aprovação individual recusa `fechamento_lido is None` (`app/ponto/views.py:1512-1517`), e TXT usa apuração no universo (`app/folha/views.py:181-188,215-221`). A tela de rescisão escolhe o último FM gravado `aprovado` ou `exportado` (`app/folha/services/rescisao.py:71-85`).
- Frota [nao verificado]. Em sonda somente leitura, filtrar `status__in=('aprovado','exportado')`, agrupar as competências existentes e, para cada `(mes, ano)`, contar os FMs cujo `colaborador_id` está fora de `universo_da_competencia(mes, ano).values('pk')`. Reportar total e por competência e status, excluindo o PK 2761 em “outros” (`app/ponto/models.py:401-413`, `app/ponto/services/fechamento.py:554-565`). Para a trilha complementar, buscar também `Colaborador/145` para o desligamento (`app/colaboradores/services/desligamento.py:265-270`) e `FechamentoMensal/0` para a aprovação do TXT (`app/folha/views.py:223-225`).

## 06/12 17:32 · sessao ef44aa1b62f7 · - · - · origem=Ronald (tmux)

A sonda mostra o FM 2761 aprovado e dentro do universo (`no_universo=True`), assim como os outros seis FMs do col145. A data de demissão, a situação cadastral, o corte da empresa e o pertencimento na data dos atos são [nao verificado]. O predicado da cópia inclui quem não está em situação `desligado` ou tem `data_demissao >= início` da janela da empresa. O predicado não testa o fim. `app/ponto/services/fechamento.py:554`, `app/colaboradores/services/desligamento.py:38`, `app/ponto/janelas.py:66`.

- **Criação** — O FM traz `criado_em` de 31/07/2026 às 00:50:25.614606 UTC−3. Criador e ato de `LogAuditoria` [nao verificado]. `recalcular_fechamento_mes` é o escritor de criação localizado na cópia e insere com `get_or_create`, status inicial `aberto`, após filtrar pelo universo. `app/ponto/models.py:481`, `app/ponto/services/fechamento.py:626`, `app/ponto/services/fechamento.py:722`, `app/ponto/services/fechamento.py:1165`.
- **Aprovação** — O FM traz usuário de ID `656` e 19/08/2026 às 15:17:55.367386 UTC−3. Atribuição pelo `LogAuditoria` e escritor histórico [nao verificado]. `aprovar_lote` é chamado pelo botão da competência e pela geração de TXT. `aprovar` é chamado pela porta individual. O `atualizado_em` anterior ao carimbo de aprovação é compatível com a escrita em lote, que não altera esse campo, enquanto a individual faz `save()` com `auto_now`. O log do TXT é agregado, com `objeto_id=0`. `app/ponto/models.py:474`, `app/ponto/models.py:482`, `app/ponto/services/fechamento.py:1588`, `app/ponto/services/fechamento.py:1600`, `app/ponto/views.py:1394`, `app/ponto/views.py:1547`, `app/folha/views.py:215`, `app/folha/views.py:223`.
- **Lacuna de escopo da aprovação** — O botão em lote recebe FMs gravados, abertos e filtrados por competência, empresa opcional e IDs opcionais, sem filtrar pelo universo. A seleção explícita dispensa `conta_vazia`, mas aplica as demais travas. O caminho individual lê o universo e recusa quando não obtém apuração. O TXT usa a apuração do mesmo universo e só carimba linhas classificadas para entrar. `app/ponto/views.py:34`, `app/ponto/views.py:1302`, `app/ponto/views.py:1328`, `app/ponto/views.py:1336`, `app/ponto/views.py:1512`, `app/ponto/services/fechamento.py:2088`, `app/folha/views.py:181`, `app/folha/views.py:215`.
- **Contagem na frota** — [nao verificado]. Proposta em leitura: selecionar `FechamentoMensal` com `status__in=('aprovado','exportado')`, excluir `pk=2761` para contar os demais, iterar pelos pares distintos `mes, ano` e para cada par excluir `colaborador_id__in=universo_da_competencia(mes, ano).order_by().values('pk')`. Somar e exibir por competência e status. `app/ponto/models.py:401`, `app/ponto/services/fechamento.py:554`.

## 06/12 17:32 · sessao 03b3629a5c97 · ACORDA-FATIA2-0612 · construtor · origem=Code

**Cura aplicada.** O selo `test_colher_rc.sh` passou com 11 casos. [Saída final do selo](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:155) [nao verificado]

- `travada` exige `lei`, `!`, `B3` ou `pre-requisito` com motivo nomeado. `nova/r.rc` e `raiz.rc` são recusados como motivo e geram `RC SEM PROXIMA` quando aparecem no plano legado. [Regra](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:464) · [Teste](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:209)
- O ramo armado usa `Acorda.vai_consumir` com o teto de 180 s. A recusa de publicar um plano novo sobre caminhos reservados fica na porta de colheita. [Juiz](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:324) · [Ramo armado](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:448) · [Publicação](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/colher_rc.py:111)

**RED-CERTO.** Os três casos falharam por `AssertionError` na base `58c3fb1d2`. Os mutantes voltaram a aceitar um `.rc` pendente como trava, omitiram o teto e reintroduziram `rcs_reservados` no ramo armado. Cada mutante derrubou seu caso, e o mutante combinado derrubou os três. [RED na base](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:1) · [Mutantes](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:68)

O commit ficou pendente porque o índice da worktree está fora das raízes autorizadas. A mensagem com `OBRA` e os seis campos de `LEI-AKITA` está no relatório. `test_disjuntor.sh` [nao verificado]. O cenário integrado cria `.git` e executa commits e merges. Certificação pelo Code, veredito do Opus e medição em produção [nao verificado]. [Índice da worktree](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:205) · [Cenário do Disjuntor](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_disjuntor.sh:1344) · [Relatório](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:1) [nao verificado]

## 06/12 17:32 · sessao 213a1281166b · - · - · origem=Ronald (tmux)

O FM 2761 aparece com `no_universo=True` na sonda. Todos os sete FMs do col145 estão no universo das respectivas competências e apenas o de julho está aprovado. A sonda fornecida deixa a situação cadastral, `data_demissao`, o corte da empresa e os atos do `LogAuditoria` [nao verificado]. O registro mostra criação às **00:50:25.614606 de 31/07/2026** e aprovação atribuída ao usuário **656**, às **15:17:55.367386 de 19/08/2026**, ambos UTC−3, conforme os campos do modelo em `app/ponto/models.py:474-482`.

O universo inclui quem tem situação diferente de `desligado` e quem tem `data_demissao` a partir do início da janela da empresa, inclusive após o fim. Julho de 2026 começa no dia de corte de junho. Com corte 21, a janela vai de 21/06 a 20/07. A condição que incluiu o col145 está [nao verificado]. `app/colaboradores/services/desligamento.py:26-47`, `app/ponto/services/fechamento.py:550-565`, `app/ponto/janelas.py:22-33`, `app/ponto/janelas.py:48-69`.

`recalcular_fechamento_mes` parte do universo, restringe por IDs quando fornecidos, cria `aberto` e conserva os carimbos de aprovação ao recalcular. `app/ponto/services/fechamento.py:721-726`, `app/ponto/services/fechamento.py:1165-1168`, `app/ponto/services/fechamento.py:1361-1384`.

`aprovar_fechamento` pode aprovar um FM aberto de fora do universo pelo filtro de competência e status. A seleção por IDs dispensa a trava de `conta_vazia`, aplicável aos FMs de 0 h, e mantém as travas de turno e âncora. `aprovar_lote` grava por `update`, compatível com `aprovado_em` posterior a `atualizado_em`. A autoria desse ato permanece [nao verificado]. `app/ponto/views.py:34-52`, `app/ponto/views.py:1302-1308`, `app/ponto/views.py:1322-1344`, `app/ponto/views.py:1390-1395`, `app/folha/export.py:934-954`, `app/ponto/services/fechamento.py:1588-1605`.

A aprovação individual exige saída de `fechamento_lido`; o TXT também obtém candidatos por leitura do universo e registra a aprovação em lote no `LogAuditoria` com `objeto_id=0`. `app/ponto/views.py:1512-1517`, `app/ponto/views.py:1546-1548`, `app/ponto/services/fechamento.py:2082-2090`, `app/folha/views.py:181-191`, `app/folha/views.py:215-225`.

O saldo da rescisão seleciona o FM aprovado ou exportado mais recente pela competência, usa seu saldo gravado e rotula com o fim da janela. Pelos sete FMs fornecidos, essa seleção retorna o 2761. `app/folha/services/rescisao.py:71-85`, `app/folha/services/rescisao.py:125`.

O total da frota está [nao verificado]. Para medi-lo em leitura, listar competências distintas dos FMs `aprovado`/`exportado`, excluir em cada competência os FMs cujo `colaborador_id` pertença a `universo_da_competencia(mes, ano)`, excluir `pk=2761` para o total de outros e contar por status e competência. `app/ponto/models.py:401-413`, `app/ponto/services/fechamento.py:550-565`.

## 06/12 17:24 · sessao dbe5bc3c09a8 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado 1 | proximo: conferir a trilha de criação e aprovação do FM 07/2026 do col145 e aplicar o mesmo diagnóstico aos colabs do item 5 | onde: app/folha/services/rescisao.py:74

## 1. De onde vêm o saldo e a data

- `GET /folha/rescisao/` abre o drawer com a lista. O link do colaborador faz `GET /folha/rescisao/<id>/`. A view `posicao` exige `ver_folha`, busca o PK entre os colaboradores visíveis ao usuário e chama `rescisao.posicao` quando há `data_demissao`. `app/config/urls.py:34` `app/folha/urls.py:8` `app/folha/urls.py:13` `app/templates/folha/_rescisao_colaborador.html:1` `app/folha/views_rescisao.py:26` `app/folha/views_rescisao.py:50`
- `rescisao.posicao` chama `saldo_banco_da_rescisao(colaborador)`. A relação reversa `colaborador.fechamentos` fixa o colaborador pela FK. A consulta aceita `status IN ('aprovado', 'exportado')`, ordena por `ano DESC, mes DESC` e pega a primeira linha, lendo apenas `ano`, `mes` e `saldo_banco_horas`. A chave é única por colaborador, mês e ano. A consulta percorre todas as competências desse colaborador, sem filtro adicional de empresa, vínculo, universo, data do desligamento ou carimbo de derivação. `app/folha/services/rescisao.py:71` `app/folha/services/rescisao.py:119` `app/ponto/models.py:408` `app/ponto/models.py:484`
- O valor é o `saldo_banco_horas` gravado, formatado com duas casas. A data é o **fim da competência do FM escolhido**, calculado por `janela_fechamento(mes, ano, colaborador.empresa)` com o corte do cadastro atual da empresa. Com corte 21, julho/2026 vai de 21/06 a 20/07. O template imprime o rótulo e o valor recebidos. Isso explica a data do smoke se o FM selecionado foi o de julho, como registrado no aval. `app/folha/services/rescisao.py:80` `app/ponto/janelas.py:22` `app/ponto/janelas.py:62` `app/templates/folha/_rescisao_posicao.html:38` `app/docs/PROMPTS.md:3598`

## 2. Quem grava e como pode aparecer um FM aprovado e zerado

- **Criação em produção.** A porta declarada é `ponto/services/fechamento.py`. O ponto de inserção encontrado é `mensais.get_or_create` em `recalcular_fechamento_mes`, pela chave `(colaborador, mes, ano)`, com `status='aberto'`. O recálculo grava o aberto por `save()` e atualiza os campos calculados de linhas já fechadas por `update()`, preservando o status. O botão Recalcular, o comando com `--apply`, o recálculo por evento e a regeneração delegam ao mesmo serviço. `app/core/portas.py:503` `app/ponto/services/fechamento.py:1159` `app/ponto/services/fechamento.py:1361` `app/ponto/services/fechamento.py:1404` `app/ponto/views.py:1284` `app/ponto/management/commands/recalcular_fechamento.py:130` `app/ponto/services/fechamento.py:2142` `app/ponto/services/fechamento.py:2173` `app/ponto/portas/regen_exportada.py:190`
- **Demais `save()` identificados.** `aprovar` salva a linha já buscada por PK pela view. `reabrir` salva os três campos do carimbo da linha existente. O `save` do modelo protege a reedição de um aprovado e delega a persistência, sem guarda de universo. Os dois scripts de restauração em `bin/` usam `save(update_fields=...)` apenas quando encontram uma linha. Os construtores do ramo de leitura e de `fechamento_em_memoria` ficam em memória. As chamadas diretas de criação nos testes semeiam fixtures, como as da própria rescisão. `app/ponto/views.py:1502` `app/ponto/views.py:1547` `app/ponto/views.py:1473` `app/ponto/views.py:1484` `app/ponto/services/fechamento.py:1600` `app/ponto/services/fechamento.py:1614` `app/ponto/models.py:495` `bin/restore_relavratura_10_2026.py:74` `bin/restore_o263_comp10.py:43` `app/ponto/services/fechamento.py:1138` `app/ponto/services/fechamento.py:2055` `app/folha/tests/test_rescisao.py:147`
- **Guarda do escritor atual.** `recalcular_fechamento_mes` começa por `universo_da_competencia`. O predicado inclui quem tem situação diferente de `desligado` ou tem `data_demissao >= início da janela` da própria empresa. Para quem consta como desligado, demissão anterior ao início ou data nula deixa a pessoa fora. É uma guarda de cadastro e janela. O filtro de entrada dispensa checagem de admissão e de vínculo de escala vigente. Informar o ID do colaborador só restringe o universo. `app/colaboradores/services/desligamento.py:38` `app/ponto/services/fechamento.py:550` `app/ponto/services/fechamento.py:721` `app/ponto/services/fechamento.py:827`
- **Como o zero pode chegar a aprovado.** O recálculo grava `0.0` no saldo quando a consulta da janela fica sem batidas apuráveis e sem ausências de folha. O código documenta um defeito anterior que admitia desligados entre o dia 2 e o corte real da empresa e lhes gravava FM zerado. Uma linha também pode passar a ficar fora após o cadastro mudar. Sobre uma linha aberta já existente, **Aprovar em lote com seleção** pode carimbar `aprovado` mesmo fora do universo atual, se as demais travas passarem. O lote parte dos FMs abertos, dispensa `conta_vazia` na seleção e usa `travas_aprovacao`, mesmo quando o veredito do TXT indica rescisão. A aprovação individual consulta `fechamento_lido` e recusa quando ele não responde. A aprovação pelo TXT também parte do universo da apuração e exige veredito `entra`. `app/ponto/services/fechamento.py:535` `app/ponto/services/fechamento.py:841` `app/ponto/services/fechamento.py:1348` `app/colaboradores/services/desligamento.py:166` `app/ponto/views.py:1302` `app/ponto/views.py:1321` `app/ponto/views.py:1336` `app/ponto/views.py:1394` `app/ponto/services/fechamento.py:1588` `app/folha/export.py:936` `app/folha/export.py:972` `app/ponto/views.py:1512` `app/folha/views.py:181` `app/folha/views.py:215`
- **Col145.** O aval registra o FM de julho aprovado, zerado e fora do universo. A posição aceita essa linha porque a seleção usa a FK e o status, sem consultar o universo. A origem histórica da linha, a data de desligamento usada na criação e o ato que a aprovou seguem **[nao verificado]**. Os campos `criado_em`, `aprovado_em` e `aprovado_por` são pontos de partida para conferir a trilha. `app/docs/PROMPTS.md:3598` `app/folha/services/rescisao.py:71` `app/ponto/models.py:474`

## 3. Por que os rótulos variam

| Condição | O que sai |
|---|---|
| Há FM aprovado ou exportado | `Saldo em DD/MM/AAAA`, com o fim da competência vencedora e o valor gravado, inclusive `0,00 h`. A data pode variar pela competência escolhida ou pelo corte da empresa. `app/folha/services/rescisao.py:74` `app/folha/services/rescisao.py:82` `app/folha/tests/test_rescisao.py:147` `app/folha/tests/test_rescisao.py:177` |
| Nenhum FM passa pelo filtro de status, inclusive quando só há aberto | `Saldo de banco de horas` / `sem fechamento`. `app/folha/services/rescisao.py:74` `app/folha/tests/test_rescisao.py:117` |
| Cadastro sem `data_demissao` | A view entrega `posicao=None` e o template mostra `Sem data de desligamento registrada.` `app/folha/views_rescisao.py:56` `app/templates/folha/_rescisao_posicao.html:99` |

A diferença de texto ou data, isoladamente, é prevista pelos ramos acima. A mesma causa do col145 se aplica aos outros casos em que o FM vencedor também falha em `universo_da_competencia`. Os FMs vencedores dos demais colaboradores do item 5 seguem **[nao verificado]**. `app/folha/services/rescisao.py:71` `app/ponto/services/fechamento.py:550` `app/docs/PROMPTS.md:3598`

## 4. Autoridade e LEI-AKITA 2

O aval da v1 escolheu como fonte o **saldo gravado do último FM fechado**, com rótulo no fim da competência. A decisão documenta a falta de uma autoridade para saldo numa data arbitrária dentro da competência e veda criar juiz novo ou calcular saldo até a data. O motor fornece saldo do período e `janela_fechamento` dá as datas da competência. `app/docs/PROMPTS.md:3527` `app/docs/RELATO.md:906` `app/ponto/motor_calculo_v2.py:3728` `app/ponto/janelas.py:66`

A posição **lê o valor gravado** e usa a autoridade de calendário. `saldo_banco_da_rescisao` decide localmente qual FM vence e compartilha essa seleção com o PDF. O ponto da LEI-AKITA 2 neste achado é a seleção ignorar a autoridade já existente para **quem pertence à competência**, `universo_da_competencia`. `fechamento_lido` já respeita essa autoridade para um mês e ano explícitos. `CLAUDE.md:14` `app/folha/services/rescisao.py:71` `app/relatorios/pdf_espelho.py:735` `app/ponto/services/fechamento.py:504` `app/ponto/services/fechamento.py:2082`

## 5. Quem mais lê

| Leitor | Filtro ou fonte |
|---|---|
| **PDF da rescisão** | Mesmo filtro e mesmo rótulo, pela chamada ao próprio `saldo_banco_da_rescisao`. Uma emissão nova pode repetir o achado. O histórico serve os bytes já registrados. `app/relatorios/pdf_espelho.py:735` `app/relatorios/pdf_espelho.py:496` `app/folha/views_rescisao.py:81` `app/folha/views_rescisao.py:108` |
| **Holerite** | Lê registros `Holerite` e seus PDFs. A matriz usa documentos por empresa e competência, com seu universo de vínculo. `app/holerite/views.py:1216` `app/holerite/views.py:1375` `app/holerite/matriz.py:80` `app/holerite/matriz.py:138` |
| **TXT mensal** | Consulta FM gravado por empresa, mês e ano, com `aberto/aprovado`, para existência e carimbo. A geração monta as rubricas com os objetos da apuração e só emite quem tem veredito `entra`. A consulta direta do montador, quando recebe `fechamentos=None`, também fixa empresa, mês, ano e `aberto/aprovado`. `app/folha/views.py:155` `app/folha/views.py:181` `app/folha/views.py:234` `app/folha/export.py:792` `app/folha/export.py:819` |
| **Painel lateral e lista de fechamento** | O painel busca o PK por colaborador, mês e ano e lê os números via `fechamento_lido`. A tela mensal e seu lote consultam a competência explícita e restringem ao `universo_da_competencia`. `app/ponto/views.py:1011` `app/ponto/views.py:1020` `app/ponto/views.py:1108` `app/ponto/views.py:1143` `app/ponto/views.py:1166` |
| **Outras leituras próximas** | O histórico da Inteligência ordena por `-ano, -mes` por colaborador, com qualquer status. O painel da Inteligência e o dashboard do supervisor leem a competência corrente por empresa. `marcos_da_competencia` aceita `aprovado/exportado` sem checar o universo, mas testa existência por empresa e competência explícita. Assim, uma linha fora do universo pode contar para o marco `aprovada`. `app/inteligencia/resumo.py:36` `app/inteligencia/views.py:112` `app/core/views.py:426` `app/ponto/janelas.py:104` `app/ponto/services/fechamento.py:1818` |

Leitura estática entregue na resposta, conforme a restrição de só leitura. A correspondência com o hash informado e a trilha do registro em produção ficam **[nao verificado]**.

## 06/12 17:16 · sessao 70131a123680 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

**c85 verde no recorte local.** Os mesmos 121 testes sem banco passaram de 47 erros e 2 falhas para zero. São 84 testes dos três módulos autorizados e 37 dos cinco arquivos tratados na c84. O diff dos três dublês fica na cópia para o Code. [r.md:1](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:1) [nao verificado]

No pai main `18eb4d592`, O66 ainda não existia, E4B passou nos 60 casos e dispensa passou nos oito casos do pai com a fronteira Django substituída em memória. A comparação AST confirmou que os 84 métodos de teste da cópia foram preservados. [r.md:7](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:7) · [r.md:16](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:16) · [r.md:22](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:22)

Cada mutante testado em memória provocou falha de asserção e zero erros:

- **O66.** Fixar `dispensa_falta_de_batida=False` fez o caso pós-demissão voltar a acusar furo. [r.md:30](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:30)
- **Dispensa.** Retirar `dispensar_por_ausencia` da montagem da ata sem adesão deixou a lâmpada apagada. [r.md:31](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:31)
- **E4B.** Esvaziar a lista de cobranças legadas elegíveis eliminou a nota exigida pelo teste. [r.md:32](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:32) [nao verificado]
- **c84.** Desativar a guarda de competência sobrescreveu a foto anterior. Substituir T4.2 pelo corte cru de demissão derrubou o insumo de cadastro. Consultar as células de novo rompeu a identidade da instância, e retirar o cache duplicou a carga de regeneração. [r.md:33](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:33)

Suíte integral, produção e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 06/12 17:12 · sessao 0f730e78d44f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado | proximo: ajustar a guarda D3 ao alcance da lei antes de repetir a medida | onde: medida_d3.py:139

**1. Qual escrita e qual competência?** O veto ocorreu no `UPDATE` de uma `DisputaSupervisao` já aberta, selecionada pelo colaborador. O `save` atualiza `contexto` e, se a lista mudou, `motivos`. A disputa agrega ocorrências de vários dias. A célula que disparou a emissão veio da fila de competências **não entregues**, e `cel.data` foi passada como a data da nova ocorrência. A D3 vetou pelo `chamado_id` da disputa, pois esse ID estava no conjunto protegido por uma pergunta ou célula de janela exportada, ou pelo dia do próprio chamado apurado com `dia_do_fato(..., fortes=True)`. `c4.out:9–10`, `c4.out:17–34`, `app/chamados/services/disputa_emissao.py:539–580`, `app/chamados/services/fabrica_da_celula.py:172`, `medida_d3.py:53–70`, `medida_d3.py:133–139`, `medida_d3.py:191–220`.

A competência exata do vínculo, a empresa, o dia e qual critério incluiu o chamado na guarda estão **[nao verificado]**. A única linha ativa da `GUARDA_COMPETENCIA` é `(9, 2026)`, em `app/ponto/services/fechamento.py:39`. Ela cobre o recálculo do fechamento das empresas que exportaram **09/2026**. A D3 monta suas janelas a partir de todas as entregas reconhecidas por `competencia_entregue`, então o veto sozinho não identifica a linha de setembro. `app/ponto/services/fechamento.py:746–748`, `app/ponto/services/fechamento.py:828–830`, `app/ponto/services/fechamento.py:1845–1857`, `medida_d3.py:160–166`, `medida_d3.py:202–220`.

**2. Qual lei responde?** **L-113 e L-050/O44**, com o corte de emissão **F1C4-3**. A L-113 responde expressamente que um chamado pode nascer mesmo em competência já paga. A L-050/O44 mantém a emissão em dia de trabalho exportado. Para o limbo (`trabalha=None`) em competência entregue, a fábrica manda o dia e o motivo à Pauta DP. Quando a emissão é devida e há disputa aberta, a porta agrega nela pelo colaborador. `app/docs/LEIS.md:91`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:369`, `app/docs/RELATO.md:9156`, `app/chamados/services/fabrica_da_celula.py:210–231`, `app/chamados/services/disputa_emissao.py:539–580`.

A disputa pertence ao fluxo de **chamados**, com vínculo a `ChamadoColaborador`. **Pauta DP** é o encaminhamento da diferença entre pago e devido na L-092 e também o destino específico do limbo entregue. Em DINHEIRO 2, o **gravado** protegido no caminho genérico é `FechamentoMensal` da competência guardada. DINHEIRO 3 disciplina o TXT e seu histórico. É esse o alcance de “exportada = Pauta DP sem tocar o gravado” sobre dinheiro. A **L-088 + ATELA-L088** manda a pergunta própria do sem par nascer da lavra de `FURO_PARCIAL` e limita essa mudança da ATELA à competência não exportada. `app/chamados/models.py:1910–1931`, `app/docs/LEIS.md:120`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–44`, `CLAUDE.md:174–179`, `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:3578`.

**3. O que a D3 veta?** Instala `BEFORE INSERT OR UPDATE OR DELETE` em 11 tabelas, pelos modelos abaixo. `medida_d3.py:128–149`.

- **Por instrução SQL, sem recorte de competência:** `ExportacaoDominio`, `FechamentoMensal`, `DiaPago` e `Batida`. `medida_d3.py:96–98`, `medida_d3.py:128–132`.
- **Por linha, olhando `OLD` e/ou `NEW`:** `CelulaDia`, `EventoCelula`, `PerguntaDisputa`, `DecisaoPergunta`, `ChamadoColaborador`, `FollowupChamado` e `DisputaSupervisao`. O gatilho casa a data com a janela ou usa IDs protegidos, conforme os argumentos de cada tabela. Para a disputa, o critério é exclusivamente o `chamado_id` protegido. A sonda ainda instala um `pre_save` em `ChamadoColaborador` pelo dia forte do fato. `medida_d3.py:99–120`, `medida_d3.py:133–139`, `medida_d3.py:231–244`.

**Sim, a D3 é mais larga que a lei.** Ela barra inclusive um acerto em `Batida` de competência aberta e a agregação de uma ocorrência de dia aberto a uma disputa cujo chamado já está no conjunto protegido. O segundo caso é o que explica o veto em `:579`. `medida_d3.py:96–118`, `medida_d3.py:128–139`, `app/docs/LEIS.md:155`, `app/chamados/services/disputa_emissao.py:539–580`, `c4.out:9–10`, `c4.out:33–34`.

**4. O que muda na c4 e como classificar?** Comparei `f7d4baa31` com seu pai `8df352159`. A c4 muda a classificação do sem par e a ordem em que a ata alimenta o julgamento dos chamados, preserva o filtro de competência entregue para o novo protesto e trata a recusa de repasse por colaborador no comando do cron. A chamada geral da fábrica continua no mesmo ramo de `julgar_colab`, e `fabrica_da_celula.py` e `disputa_emissao.py` são idênticos aos do pai. `app/docs/RELATO.md:504`, `8df352159:app/ponto/services/cartorio.py:1104`, `8df352159:app/ponto/services/cartorio.py:1592`, `f7d4baa31:app/ponto/services/cartorio.py:1103`, `f7d4baa31:app/ponto/services/cartorio.py:1566–1596`, `f7d4baa31:app/ponto/management/commands/processar_cartorio.py:65–76`, `app/chamados/services/fabrica_da_celula.py:219`, `app/chamados/services/disputa_emissao.py:579`.

**A agregação é preexistente e permitida pela lei de exportação.** O main `dde277bd4` da sonda e a cópia `18eb4d592` têm o mesmo caminho de emissão, e o anexo confirma que a c4 também chega ao `save`. O achado para a LEI-AKITA 6 está na guarda da medida, que trata essa escrita de chamados como violação da exportada. D1, D2, estoque e igualdade dos hashes ao fim da comparação ficam **[nao verificado]**. `app/docs/RELATO.md:522`, `app/docs/RELATO.md:527`, `app/ponto/services/cartorio.py:1105`, `app/chamados/services/disputa_emissao.py:579`, `app/docs/LEIS.md:155`, `CLAUDE.md:24–25`, `c4.out:9–10`, `c4.out:33–34`.

## 06/12 17:06 · sessao 335719e47cde · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: autorizar ajuste dos três dublês fora do escopo e rodar a suíte pelo Code | onde: chamados/tests/test_o66_classe_c_memoria.py:100

Resolvi os **sete blocos nos cinco arquivos**. O supra mantém `_celulas` compartilhado, o cache de regeneração e o executor CSF do main. A chamada usa a assinatura presente na cópia, que recebe o colaborador e consulta `_fora`. O cartório preserva o pulo da lavra fora do vínculo em competência fechada nos dois ramos. O [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:3) lista, por bloco, os dois lados e a resolução.

**Verificação local:** `py_compile` passou nos cinco arquivos com a gravação de bytecode interceptada. O `grep` encontrou zero linhas de marcadores em `app/`. Os **37 testes focados passaram**, incluindo os 35 preservados e os dois novos. [r.md:18](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:18) [nao verificado]

- **RED da lavra:** no pai main, a execução forçada sobrescreve a foto anterior. O mutante que troca a guarda por `if False:` falha na mesma comparação. [test_e3_nb_impressao_memoria.py:262](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/ponto/tests/test_e3_nb_impressao_memoria.py:262)
- **RED do supra:** o pai main e o mutante que troca `_fora` por `data > data_demissao` perdem o insumo esperado de cadastro. Duplicar a consulta de células quebra a identidade entre cadastro e executor. Retirar o cache causa duas cargas de regeneração. [test_os6_lastro_sem_banco.py:54](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/ponto/tests/test_os6_lastro_sem_banco.py:54)

A rodada complementar de 84 testes registrou **47 erros e 2 falhas**, incluindo subtestes. Os três módulos com dublês incompatíveis estão fora do escopo autorizado. Suíte integral, certificação pelo Code e pelo opus e produção [nao verificado]. [r.md:22](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:22) [nao verificado]

## 06/12 16:33 · sessao 9e3590b32d9c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em main e c4 sob a mesma trava da sombra | onde: app/docs/RELATO.md:500, bin/sombra.sh:182  
leis lidas: L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), ATELA-L088-0612-1310 (`app/docs/PROMPTS.md:3578`), E2 (`CLAUDE.md:150`) e O217 (`bin/sombra.sh:609`).

- **D1 e D2.** A definição histórica está em `app/docs/RELATO.md:3684` nesta cópia. `contexto_calendario` entrega a frase de `do_dia` e o status de `status_dos_dias_lavrados`. A sonda conta D1 quando a frase contém “Em aberto” e o status dispensa decisão. Conta D2 quando o status pede decisão e a frase deixa de mostrar “Em aberto”. Usa `STATUS_QUE_PEDEM_DECISAO` da tela e imprime a classe como `(status, veredito_dia)`. `app/colaboradores/services/calendario.py:93`, `app/colaboradores/services/calendario.py:731`, `app/colaboradores/services/calendario.py:839`, `app/colaboradores/services/calendario.py:845`
- **Estoque.** `julgar_colab` executa o corpo alterado pela c4. O protesto de sem par e o marco `batida_sem_par` vêm desse corpo. A sonda exige ambos na lavra e uma `PerguntaDisputa` do motivo desse marco, nascida durante o ato e ainda viva ao final pelo juiz `pergunta_viva`. A unidade é a PK da célula, única por colaborador e dia. A diferença `c4 − main` dá o estoque que passou a ter pergunta. A saída também mostra os totais observados em cada árvore e as eventuais perdas. `obra_c4.diff → app/ponto/services/cartorio.py:1563`, `obra_c4.diff → app/ponto/supra_juiz.py:88`, `app/ponto/services/cartorio.py:989`, `app/ponto/services/cartorio.py:1103`, `app/chamados/models.py:3350`, `app/chamados/juizes.py:962`, `app/escala/models.py:1847`
- **Exportadas.** `competencia_entregue` identifica as entregas vigentes e `_hash_dos_fechamentos` calcula o hash por empresa e competência. A sonda confere o hash dentro de cada execução, antes e depois da lavra, e compara os mapas entre as duas árvores. O lote recebe apenas células de competências abertas. As proteções temporárias cobrem as tabelas financeiras e os fatos datados listados no bloco, pois o cartório também chama rotinas que percorrem o colaborador inteiro. Uma recusa dessas proteções invalida a rodada. `app/folha/export.py:661`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `app/chamados/reconciliador.py:732`
- **Recorte da sonda.** Cada empresa e competência aberta com célula passada entra no censo. Para cada colaborador dessa fila, D1/D2 percorrem os dias passados que o calendário devolve na janela da competência. Fixei o relógio em 06/12 às 16:14, horário do despacho, e usei `forcar=False` para medir também os pulos do caminho normal. A equivalência com o recorte da sonda histórica, a execução do bloco e os números de main e c4 ficam [nao verificado]. `app/docs/RELATO.md:508`, `app/docs/RELATO.md:3684`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/management/commands/processar_cartorio.py:45`, `app/colaboradores/services/calendario.py:308`

```python
# medida_d3.py — conteúdo para bin/sombra.sh --rodar.
import ast
import io
import logging
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from pathlib import Path

from django.db import DatabaseError, connection, transaction
from django.db.models.signals import post_save, pre_save
from django.utils import timezone
from freezegun import freeze_time

from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
    FollowupChamado, PerguntaDisputa,
)
from chamados.services.fio import UniversoMudouSobATrava
from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    STATUS_QUE_PEDEM_DECISAO, contexto_calendario,
)
from escala.models import CelulaDia, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from inteligencia.models import MetricaSnapshot
from ponto import supra_juiz
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.management.commands.lavrar_dias_pagos import Command as LavraPagos
from ponto.models import Batida, DiaPago, FechamentoMensal
from ponto.services.cartorio import contadores, julgar_colab
from ponto.services.dia_decidido import EM_ABERTO, PALAVRA
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD

AGORA = datetime.fromisoformat("2026-12-06T16:14:00-03:00")
C4 = hasattr(supra_juiz, "protesto_da_ponta_sem_par")
SAIDA_MAIN = Path("/sombra/medida_d3_main.out")
MARCADOR = "D3_AMOSTRA "
ERRO_EXPORTADA = "D3_ESCRITA_EXPORTADA"


class ReverterMedida(Exception):
    pass


class MedidaIncompleta(Exception):
    pass


def proteger_exportadas(janelas, exportada):
    ids = defaultdict(set)
    for pk, cid, dia in CelulaDia.objects.values_list("pk", "colaborador_id", "data").iterator():
        if exportada(cid, dia):
            ids["celula"].add(pk)

    perguntas = PerguntaDisputa.objects.values_list(
        "pk", "colaborador_id", "data_evento", "celula_id", "chamado_destino_id",
    )
    for pk, cid, dia, celula_id, chamado_id in perguntas.iterator():
        if celula_id in ids["celula"] or exportada(cid, dia):
            ids["pergunta"].add(pk)
            if chamado_id is not None:
                ids["chamado"].add(chamado_id)

    for chamado in ChamadoColaborador.objects.select_related("celula").iterator():
        if exportada(chamado.colaborador_id, dia_do_fato(chamado, fortes=True)):
            ids["chamado"].add(chamado.pk)

    with connection.cursor() as cur:
        cur.execute("""
            CREATE TEMP TABLE d3_janela (
                colaborador_id bigint, inicio date, fim date
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany("INSERT INTO d3_janela VALUES (%s, %s, %s)", janelas)
        cur.execute("CREATE INDEX ON d3_janela (colaborador_id)")
        cur.execute("""
            CREATE TEMP TABLE d3_id (
                tipo text, pk bigint, PRIMARY KEY (tipo, pk)
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany(
            "INSERT INTO d3_id VALUES (%s, %s)",
            [(tipo, pk) for tipo, pks in ids.items() for pk in pks],
        )
        cur.execute("""
            CREATE FUNCTION pg_temp.d3_guardar() RETURNS trigger
            LANGUAGE plpgsql AS $$
            DECLARE
                linhas jsonb[] := ARRAY[]::jsonb[];
                linha jsonb;
            BEGIN
                IF TG_NARGS = 0 THEN
                    RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                END IF;
                IF TG_OP <> 'INSERT' THEN
                    linhas := array_append(linhas, to_jsonb(OLD));
                END IF;
                IF TG_OP <> 'DELETE' THEN
                    linhas := array_append(linhas, to_jsonb(NEW));
                END IF;
                FOREACH linha IN ARRAY linhas LOOP
                    IF EXISTS (
                        SELECT 1 FROM pg_temp.d3_janela j
                        WHERE j.colaborador_id = (linha->>'colaborador_id')::bigint
                          AND (linha->>TG_ARGV[0])::date BETWEEN j.inicio AND j.fim
                    ) OR EXISTS (
                        SELECT 1
                        FROM unnest(TG_ARGV) AS campo(nome)
                        JOIN pg_temp.d3_id i
                          ON i.tipo = split_part(campo.nome, ':', 1)
                         AND i.pk = (linha->>split_part(campo.nome, ':', 2))::bigint
                        WHERE strpos(campo.nome, ':') > 0
                    ) THEN
                        RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                    END IF;
                END LOOP;
                IF TG_OP = 'DELETE' THEN
                    RETURN OLD;
                END IF;
                RETURN NEW;
            END
            $$
        """)
        guardas = (
            (ExportacaoDominio, ()),
            (FechamentoMensal, ()),
            (DiaPago, ()),
            (Batida, ()),
            (CelulaDia, ("data", "celula:id")),
            (EventoCelula, ("data", "celula:celula_id")),
            (PerguntaDisputa, ("data_evento", "pergunta:id", "celula:celula_id")),
            (DecisaoPergunta, ("", "pergunta:pergunta_id")),
            (ChamadoColaborador, ("", "chamado:id", "celula:celula_id")),
            (FollowupChamado, ("", "chamado:chamado_id")),
            (DisputaSupervisao, ("", "chamado:chamado_id")),
        )
        for modelo, campos in guardas:
            tabela = connection.ops.quote_name(modelo._meta.db_table)
            nivel = "ROW" if campos else "STATEMENT"
            argumentos = ", ".join(repr(campo) for campo in campos)
            cur.execute(
                f"CREATE TRIGGER d3_guardar BEFORE INSERT OR UPDATE OR DELETE "
                f"ON {tabela} FOR EACH {nivel} "
                f"EXECUTE FUNCTION pg_temp.d3_guardar({argumentos})"
            )


def medir():
    with connection.cursor() as cur:
        cur.execute("SELECT current_database(), current_schema()")
        if cur.fetchone() != ("sombra", "juliani"):
            raise MedidaIncompleta("banco ou schema divergente")

    hoje = timezone.localdate(AGORA)
    empresas = Empresa.objects.in_bulk()
    entregues = {
        (eid, ano, mes)
        for eid, ano, mes in ExportacaoDominio.objects.order_by().values_list(
            "empresa_id", "ano", "mes"
        ).distinct()
        if competencia_entregue(eid, mes, ano)
    }
    comando = LavraPagos()

    def hashes():
        return {
            (eid, ano, mes): comando._hash_dos_fechamentos(empresas[eid], mes, ano)
            for eid, ano, mes in sorted(entregues)
        }

    hash_antes = hashes()
    lavra = (
        MetricaSnapshot.objects.filter(chave=CHAVE_LAVRA_DE_PROD, escopo="frota")
        .order_by("-data_ref", "-pk").values_list("detalhe", flat=True).first()
    )
    lavra_md5 = (lavra or {}).get("md5")
    if not lavra_md5:
        raise MedidaIncompleta("marcador de lavra ausente")

    cels_por_colab = defaultdict(list)
    grupos = defaultdict(set)
    destino_da_celula = {}
    colabs = {}
    cels = CelulaDia.objects.filter(
        data__lt=hoje, colaborador__empresa_id__in=empresas,
    ).select_related("colaborador__empresa").order_by("colaborador_id", "data")
    for cel in cels.iterator():
        colab = cel.colaborador
        _, fim = janela_atual(cel.data, colab.empresa)
        grupo = (colab.empresa_id, fim.year, fim.month)
        if grupo in entregues:
            continue
        colabs[colab.pk] = colab
        cels_por_colab[colab.pk].append(cel)
        grupos[grupo].add(colab.pk)
        destino_da_celula[cel.pk] = grupo

    janelas_empresa = defaultdict(list)
    for eid, ano, mes in sorted(entregues):
        janelas_empresa[eid].append(janela_fechamento(mes, ano, empresas[eid]))
    from colaboradores.models import Colaborador

    janelas_colab = {
        cid: janelas_empresa[eid]
        for cid, eid in Colaborador.objects.values_list("pk", "empresa_id").iterator()
        if eid in janelas_empresa
    }

    def exportada(cid, dia):
        return dia is not None and any(
            inicio <= dia <= fim for inicio, fim in janelas_colab.get(cid, ())
        )

    proteger_exportadas(
        [(cid, ini, fim) for cid, janelas in janelas_colab.items() for ini, fim in janelas],
        exportada,
    )

    nascidas = set()
    vetos_exportada = []
    recusas_repasse = 0

    def registrar_nascimento(sender, instance, created, **kwargs):
        if created and not instance.conversa:
            nascidas.add(instance.pk)

    def guardar_chamado(sender, instance, **kwargs):
        if exportada(instance.colaborador_id, dia_do_fato(instance, fortes=True)):
            vetos_exportada.append(1)
            raise MedidaIncompleta(ERRO_EXPORTADA)

    def detectar_veto(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except DatabaseError as exc:
            if ERRO_EXPORTADA in str(exc):
                vetos_exportada.append(1)
            raise

    post_save.connect(registrar_nascimento, sender=PerguntaDisputa, weak=False)
    pre_save.connect(guardar_chamado, sender=ChamadoColaborador, weak=False)
    try:
        with connection.execute_wrapper(detectar_veto):
            for cid, fila in cels_por_colab.items():
                try:
                    with transaction.atomic():
                        julgar_colab(
                            colabs[cid], fila, hoje=hoje, agora=AGORA, apply_=True,
                            emissor=Emissor(), out=contadores(), forcar=False,
                        )
                except UniversoMudouSobATrava:
                    if not C4:
                        raise
                    recusas_repasse += 1

            d = Counter()
            for (eid, ano, mes), cids in sorted(grupos.items()):
                for cid in sorted(cids):
                    tela = contexto_calendario(
                        colabs[cid], {"modo": "competencia", "mes": mes, "ano": ano},
                        agora=AGORA,
                    )
                    for dia in tela["dias"]:
                        if dia["data"] >= hoje:
                            continue
                        if not dia["em_aberto_perguntado"]:
                            raise MedidaIncompleta("texto do calendario sem resposta")
                        mostra = PALAVRA[EM_ABERTO] in dia["palavra_dia"]
                        pede = dia["status"] in STATUS_QUE_PEDEM_DECISAO
                        if mostra != pede:
                            classe = (dia["status"], dia["veredito_dia"])
                            d[(eid, ano, mes, "D1" if mostra else "D2", *classe)] += 1

            estoque = defaultdict(set)
            # A consulta descarta IDs de perguntas desfeitas por savepoint.
            perguntas = PerguntaDisputa.objects.filter(pk__in=nascidas).select_related("celula")
            for pergunta in perguntas.iterator():
                cel = pergunta.celula
                if cel is None or cel.pk not in destino_da_celula:
                    continue
                if (pergunta.colaborador_id, pergunta.data_evento) != (cel.colaborador_id, cel.data):
                    continue
                marco = (cel.ata or {}).get("batida_sem_par")
                if (
                    marco and marco["motivo"] == pergunta.motivo
                    and "FURO_PARCIAL" in (cel.protestos or ())
                    and pergunta_viva(pergunta, agora=AGORA)
                ):
                    estoque[destino_da_celula[cel.pk]].add(cel.pk)
    finally:
        pre_save.disconnect(guardar_chamado, sender=ChamadoColaborador)
        post_save.disconnect(registrar_nascimento, sender=PerguntaDisputa)

    hash_depois = hashes()
    if vetos_exportada or hash_antes != hash_depois:
        raise MedidaIncompleta(ERRO_EXPORTADA)

    return {
        "arvore": "c4" if C4 else "main",
        "agora": AGORA.isoformat(),
        "lavra_md5": lavra_md5,
        "universo": {k: len(v) for k, v in sorted(grupos.items())},
        "d": dict(d),
        "estoque": {k: sorted(v) for k, v in estoque.items()},
        "hash": hash_depois,
        "recusas_repasse": recusas_repasse,
    }


def comparar(antes, depois):
    if antes["arvore"] != "main":
        raise MedidaIncompleta("referencia de main ausente")
    for campo in ("agora", "lavra_md5", "universo", "hash"):
        if antes[campo] != depois[campo]:
            raise MedidaIncompleta(f"main x c4 divergem em {campo}")

    print("D1_D2 empresa ano mes medida status veredito ante depois")
    for k in sorted(antes["d"].keys() | depois["d"].keys(), key=repr):
        print("D1_D2", *k, antes["d"].get(k, 0), depois["d"].get(k, 0))

    print("ESTOQUE empresa ano mes main c4 passaram_a_ter deixaram_de_ter")
    for k in depois["universo"]:
        a = set(antes["estoque"].get(k, ()))
        b = set(depois["estoque"].get(k, ()))
        print("ESTOQUE", *k, len(a), len(b), len(b - a), len(a - b))

    print("HASH_EXPORTADAS_N", len(depois["hash"]))
    for k, hash_c4 in depois["hash"].items():
        print("HASH_EXPORTADA", *k, antes["hash"][k], hash_c4)
    print("RECUSAS_REPASSE", antes["recusas_repasse"], depois["recusas_repasse"])
    print("D3_OK")


try:
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with freeze_time(AGORA), transaction.atomic():
                resultado = medir()
                raise ReverterMedida
    except ReverterMedida:
        pass

    if C4:
        [linha_main] = [
            linha[len(MARCADOR):]
            for linha in SAIDA_MAIN.read_text(encoding="utf-8").splitlines()
            if linha.startswith(MARCADOR)
        ]
        comparar(ast.literal_eval(linha_main), resultado)
    else:
        print(MARCADOR + repr(resultado))
except MedidaIncompleta as exc:
    print("D3_FALHA", str(exc))
    raise SystemExit(1) from None
except Exception as exc:
    print("D3_FALHA", type(exc).__name__)
    raise SystemExit(1) from None
```

São **duas execuções** do mesmo bloco. `SOMBRA_ARVORE` escolhe o `app` montado em cada processo. Aponte para a árvore main do despacho e para uma árvore completa com a c4. O anexo é o delta de c3 para c4. O terceiro argumento é o rótulo da saída do lançador. `sombra/medida_d3_main` coloca o resultado de main no diretório que a segunda execução recebe montado em `/sombra`. A trava externa cobre o par inteiro. O lançador repõe a lavra a cada chamada, e a sonda exige o mesmo marcador nas duas. `app/docs/RELATO.md:500`, `app/docs/RELATO.md:508`, `bin/sombra.sh:157`, `bin/sombra.sh:182`, `bin/sombra.sh:615`, `bin/sombra_trava.sh:3`

```bash
(
  . bin/sombra_trava.sh
  trancar_sombra medida_d3 || exit 1

  SOMBRA_ARVORE="$ARVORE_MAIN/app" \
    bin/sombra.sh --rodar medida_d3.py sombra/medida_d3_main
  rg -q '^D3_AMOSTRA ' logs/sombra/medida_d3_main.out || exit 1

  SOMBRA_ARVORE="$ARVORE_C4/app" \
    bin/sombra.sh --rodar medida_d3.py medida_d3_c4
  rg -q '^D3_OK$' logs/medida_d3_c4.out
)
```

O bloco lê apenas a saída textual da própria rodada de main para comparar as árvores. `D3_OK` sai após o rollback da c4 e a conferência dos dois mapas de hash. A aplicação das proteções temporárias no banco lateral e a cobertura integral de efeitos indiretos na árvore completa da c4 ficam [nao verificado]. `bin/sombra.sh:622`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `obra_c4.diff → app/ponto/services/cartorio.py:1563`

## 06/12 16:24 · sessao 1beb5500a590 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar o critério de inclusão no estoque da competência não exportada na sonda original | onde: app/docs/RELATO.md:3510, app/docs/RELATO.md:3511  
leis lidas: RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), A-TELA-V13-DESENHO-2511 (`app/docs/PROMPTS.md:2955`), L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), O217 (`bin/sombra.sh:609`), E2 (`CLAUDE.md:150`).

- **D1** — dia por colaborador cujo texto mostra “Em aberto” e cujo status dispensa decisão. A medição histórica da competência 11 registrou 394. `app/docs/RELATO.md:3681`
- **D2** — dia por colaborador cujo status pede decisão e cujo texto deixa de mostrar “Em aberto”. A mesma medição registrou 788. O uso de `D2` em `adiar_pela_lampada` trata da releitura do cartório no ensaio v13. Q1 e Q2 tratam, respectivamente, da janela de pareamento e da retenção na folha. `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:3475`, `app/docs/RELATO.md:3674`
- **Estoque** — não definido em `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:2940`, `app/docs/RELATO.md:3508` a `app/docs/RELATO.md:3521`, `app/docs/BACKLOG.md:2094` e `app/docs/BACKLOG.md:2239`. O relato da v10 registra `acusadas_antes`, `rejulgadas` e totais por empresa e competência, mas deixa em aberto o critério de entrada dos dias sem par na contagem da competência não exportada. O total 71 pertence ao PAR-RELÂMPAGO. `app/docs/RELATO.md:3510`, `app/docs/RELATO.md:3511`, `app/docs/PROMPTS.md:2940`

Os dossiês de `logs/A-TELA-DO-DIA-LE-UM-JUIZ/` e `logs/A-TELA-DO-DIA/` estavam ausentes da cópia. O critério usado pela sonda original e a régua citada em `final_c3/r.md:8` ficam [nao verificado]. A entrega do bloco Python depende da recuperação desse critério de estoque. `app/docs/RELATO.md:3511`, `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:504`

O bloqueio anterior do lançador está resolvido. `--rodar` é a porta da sonda, `lavra_de_prod` lê o snapshot em produção e o importa no banco lateral, e o despacho prevê a medida em `atomic` com `raise`. O método real `_hash_dos_fechamentos` começa na linha 54 da cópia. D1, D2, estoque e igualdade dos hashes entre main e c4 [nao verificado]. `bin/sombra.sh:136`, `bin/sombra.sh:157`, `bin/sombra.sh:609`, `app/config/settings/sombra.py:47`, `app/docs/RELATO.md:507`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`

## 06/12 16:18 · sessao 0d6938a0c18f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: recuperar a regua do item D e confirmar uma entrada de sombra sem importacao de prod e com recorte de competencia | onde: bin/sombra.sh:621, app/ponto/management/commands/processar_cartorio.py:49, app/docs/CORTES.md:649  
leis lidas: LEI-AKITA 8 (`CLAUDE.md:29`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38`, `:1845`).

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from hashlib import sha256

from django.conf import settings
from django.core.management import call_command
from django.core.serializers.json import DjangoJSONEncoder
from django.db import connection, transaction
from django.utils import timezone

from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import (
    classificar_export,
    competencia_entregue,
    hash_do_txt,
    motivos_retencao_celula,
)
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from ponto.services.fechamento import (
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
)


EMPRESA_ID = 2
CLASSES = ("E", "S", "sem_marca_lavrada", "tipo_inesperado", "sem_celula")
SEM_MEDIDA = "[nao verificado]"


class SaidaReservada:
    def write(self, mensagem):
        return len(mensagem)

    def flush(self):
        pass


class EncoderDaFoto(DjangoJSONEncoder):
    def default(self, valor):
        if isinstance(valor, datetime) and timezone.is_aware(valor):
            return timezone.localtime(valor).isoformat(timespec="microseconds")
        return super().default(valor)


def emitir(**campos):
    print(json.dumps(campos, sort_keys=True), file=sys.__stdout__, flush=True)


def hash_das_linhas(queryset):
    digest = sha256()
    total = 0
    for linha in queryset.order_by("pk").values().iterator(chunk_size=500):
        serializada = json.dumps(
            linha, cls=EncoderDaFoto, sort_keys=True, separators=(",", ":")
        )
        digest.update(serializada.encode("utf-8"))
        digest.update(b"\n")
        total += 1
    return total, digest.hexdigest()


def foto_exportadas(fase, anteriores=()):
    # K6 e a guarda reais. O acervo inclui as versões da mesma tripla.
    # app/folha/export.py:661; app/ponto/services/fechamento.py:1845
    triplas_com_txt = ExportacaoDominio.objects.order_by().values_list(
        "empresa_id", "mes", "ano"
    ).distinct()
    entregues = {tripla for tripla in triplas_com_txt if competencia_entregue(*tripla)}
    foto = {}
    for empresa_id, mes, ano in sorted(entregues.union(anteriores)):
        exportacoes = ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=mes, ano=ano)
        mensais = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=mes, ano=ano
        )
        chave = (empresa_id, mes, ano)
        n_export, sha_export = hash_das_linhas(exportacoes)
        n_mensal, sha_mensal = hash_das_linhas(mensais)
        registro = {
            "entregue": int(chave in entregues),
            "guardada": int(bool(empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id))),
            "n_exportacoes": n_export,
            "sha256_exportacoes": sha_export,
            "n_mensais": n_mensal,
            "sha256_mensais": sha_mensal,
        }
        foto[chave] = registro
        emitir(fase=fase, empresa=empresa_id, mes=mes, ano=ano, **registro)
        for pk, conteudo in exportacoes.order_by("pk").values_list("pk", "conteudo").iterator():
            emitir(fase=fase, exportacao_id=pk, sha256_txt=hash_do_txt(conteudo))
    emitir(fase=fase, competencias_entregues=len(entregues))
    return foto


def classe_da_ata(ata):
    # Lê o tipo que o cartório gravou na ata. Não julga batida.
    # wt-144600/app/ponto/services/cartorio.py:1584, :2011
    marco = (ata or {}).get("batida_sem_par")
    if marco is None:
        return "sem_marca_lavrada"
    tipo = marco.get("tipo")
    return tipo if tipo in ("E", "S") else "tipo_inesperado"


def foto_aberta(fase, empresa, ini, fim, agora):
    # Mesma apuração em memória e mesmo classificador da porta do TXT.
    # app/folha/views.py:181; app/folha/export.py:1084, :1298
    lidos = recalcular_fechamento_mes(
        fim.month, fim.year, empresa_id=empresa.pk, somente_leitura=True,
        retornar_objeto=True, propagar_falha=True, agora=agora,
    )
    itens = classificar_export(empresa, fim.month, fim.year, fechamentos=lidos.values())
    retidos = {
        item["colaborador_id"] for item in itens
        if item["status"] == "fora" and item["motivo"] == "furo_espelho"
    }

    classes = {}
    celulas_por_classe = Counter()
    colabs_por_classe = defaultdict(set)
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(ini, fim)
    ).values_list("pk", "colaborador_id", "ata")
    for pk, colaborador_id, ata in celulas.iterator(chunk_size=500):
        classe = classe_da_ata(ata)
        classes[pk] = classe
        celulas_por_classe[classe] += 1
        colabs_por_classe[classe].add(colaborador_id)

    dias_retidos = Counter()
    retidos_por_classe = defaultdict(set)
    for colaborador_id in sorted(retidos):
        _, dias = motivos_retencao_celula(
            lidos[colaborador_id].colaborador, ini, fim, hoje=agora.date(), com_dias=True
        )
        for dia in dias:
            pk = dia["celula_id"]
            classe = "sem_celula" if pk is None else classes[pk]
            dias_retidos[classe] += 1
            retidos_por_classe[classe].add(colaborador_id)

    emitir(fase=fase, empresa=empresa.pk, mes=fim.month, ano=fim.year,
           universo_txt=len(itens), n_retidos_furo_espelho=len(retidos),
           ids_retidos_furo_espelho=sorted(retidos))
    for classe in CLASSES:
        emitir(fase=fase, classe=classe, celulas=celulas_por_classe[classe],
               colabs_com_celula=len(colabs_por_classe[classe]),
               dias_retidos=dias_retidos[classe],
               n_retidos_furo_espelho=len(retidos_por_classe[classe]),
               ids_retidos_furo_espelho=sorted(retidos_por_classe[classe]),
               estoque=SEM_MEDIDA, D1=SEM_MEDIDA, D2=SEM_MEDIDA)


def medir():
    with transaction.atomic():
        # bin/sombra.sh:184, :622; app/config/settings/sombra.py:47
        if (not settings.HASNER_SOMBRA or connection.settings_dict["NAME"] != "sombra"
                or connection.settings_dict["HOST"] != "sombra_db"
                or connection.schema_name != "juliani"):
            raise SystemExit("BLOQUEADO_AMBIENTE")

        inicio = foto_exportadas("INICIO")
        agora = timezone.localtime(timezone.now())
        hoje = agora.date()
        empresa = Empresa.objects.get(pk=EMPRESA_ID)
        ini, fim = janela_atual(hoje, empresa)
        if competencia_do_dia_entregue(hoje, empresa):
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_COMPETENCIA_ENTREGUE")

        foto_aberta("ANTES_DO_LOTE", empresa, ini, fim, agora)
        # O comando real pega todas as células passadas e não oferece recorte.
        # app/ponto/management/commands/processar_cartorio.py:25, :49, :61
        fora_da_janela = CelulaDia.objects.filter(
            colaborador__empresa=empresa, data__lt=hoje
        ).exclude(data__range=(ini, fim)).count()
        emitir(celulas_passadas_fora_da_janela=fora_da_janela)
        if fora_da_janela:
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_LOTE_FORA_DA_COMPETENCIA")

        reservada = SaidaReservada()
        call_command("processar_cartorio", empresa=empresa.pk, apply=True,
                     stdout=reservada, stderr=reservada)
        if timezone.localtime(timezone.now()).date() != hoje:
            raise SystemExit("BLOQUEADO_VIROU_DIA_LOCAL")
        foto_aberta("DEPOIS_DO_LOTE", empresa, ini, fim, agora)
        fim_exportadas = foto_exportadas("FIM", inicio)
        emitir(hashes_exportadas_iguais=int(inicio == fim_exportadas))
        if inicio != fim_exportadas:
            raise SystemExit("DIVERGENCIA_EXPORTADAS_ROLLBACK")
        raise SystemExit(0)


nivel_anterior = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with redirect_stdout(SaidaReservada()), redirect_stderr(SaidaReservada()):
        medir()
except Exception as erro:
    # A falha sai com código não zero, sem imprimir mensagens com dados pessoais.
    raise SystemExit(f"FALHA_MEDIDA {type(erro).__name__}") from None
finally:
    logging.disable(nivel_anterior)
```

- **D1 e D2** — o corte pede ambos por classe e **não define** nenhum. O relato histórico registra D1 como “texto ‘Em aberto’ x status sem decisao” e D2 como “status pede decisao x texto nao”. A régua do `final_c3/r.md:8` está [nao verificado]. `app/docs/CORTES.md:649`, `app/docs/RELATO.md:3674`.
- **Estoque** — a resposta exige “estoque na sombra antes + hash exportadas igual” e **não define** o estoque da A-TELA. O `71` da mesma linha pertence ao PAR-RELÂMPAGO. `app/docs/PROMPTS.md:2940`.
- **Classes e retenção** — `E` e `S` são os tipos do marco gravado na ata. `dias_retidos` conta os dias devolvidos pelo juiz para os IDs cujo veredito do TXT é `fora/furo_espelho`. Um ID pode aparecer em mais de uma classe. A contagem é por colaborador ou por dia, conforme o campo. `wt-144600/app/ponto/services/cartorio.py:1584`, `app/folha/views.py:181`, `app/folha/export.py:1084`, `:1315`.
- **Hashes** — por empresa, mês e ano, os dois agregados incluem todos os campos das respectivas linhas em ordem de PK. `sha256_txt` mede o conteúdo de cada TXT pelo leitor canônico. `guardada=1` identifica a interseção da guarda com a entrega vigente. `app/folha/models.py:75`, `app/ponto/models.py:401`, `app/folha/export.py:568`, `:661`, `app/ponto/services/fechamento.py:1845`.
- **Lote** — o script conta as células passadas fora da janela e para se o total for positivo. A c4 muda a recusa por colaborador no comando e a ordem entre guarda de entrega, ata, protesto e repasse. O próprio cartório pode gravar células e disparar recálculo. `app/ponto/management/commands/processar_cartorio.py:49`, `wt-144600/app/ponto/management/commands/processar_cartorio.py:66`, `wt-144600/app/ponto/services/cartorio.py:1574`, `:2037`, `wt-144600/app/ponto/management/commands/detectar_ausencias.py:820`, `app/ponto/portas/celula.py:1116`.
- **Lançador** — `--rodar` usa `config.settings.sombra`, tenant `juliani` e grava a saída em `logs/<rotulo>.out`. Antes de iniciar o Python, lê a lavra de produção e grava dois snapshots na sombra, fora do `atomic()` acima. Essa versão do lançador bloqueia as duas rodadas sob as restrições do pedido. Execução e números [nao verificado]. `bin/sombra.sh:136`, `:157`, `:184`, `:615`.

## 06/12 16:17 · sessao d80ea5e684b7 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Apliquei o anexo com `git apply -3` em um índice temporário e resolvi os nove conflitos do driver conforme a decisão. A entrega ficou na árvore de trabalho. O relato registra cada resolução, as asserções alteradas, a adaptação do teste de interceptação do main ao helper e o diff final de 51 arquivos. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:1) [nao verificado]

O RED em memória observou **3 → 1 → 3** respostas ao mesmo `favicon` na base, na cura e com `MUT_RESPONDE_PAUSA_REPETIDA`. Esse mutante remove a reserva de `(sessionId, requestId)` antes da escrita no pipe. [RED e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:28)

Passaram 90 testes Python e dois testes dos lançadores. Outros 13 testes CDP passaram com os dublês em memória. A ausência de `node` bloqueou `node --check` e os testes CDP em subprocesso. Chromium real e produção [nao verificado]. [Verificações](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:33) [nao verificado]

## 06/12 16:15 · sessao 36aa567695e4 · TIPO-NA-FONTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: concluir a série com ATELA c4 e abrir o RED do item 3 sobre a base recomposta | onde: app/docs/RELATO.md:499  
leis lidas: LEI-AKITA 1, 2, 4, 5, 7, 8, 9 e 13 (`CLAUDE.md:11`, `:14`, `:19`, `:22`, `:26`, `:29`, `:31`, `:39`), PADRÃO-NA-CURA e TRAVA JUIZ-NOVO (`CLAUDE.md:61`, `:70`), LEI-SO-QUANDO-NOVA-2611 (`CLAUDE.md:180`), DOSSIE-ANTES-DO-CONSTRUTOR e DEPENDENCIA-PUXA (`.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`).

## 1. Mapa curto

- **Base e ordem.** O RELATO registra a puxada às 14:35 e o pouso da E4B em `dd003c450` às 15:50. A leitura usa a árvore entregue localmente. A identidade Git do HEAD e o original `logs/CADEIA-DO-CONTRATO-20/situa_c1/r.md` ficam [nao verificado]. A função real `core.arquitetura_leitura.contratos_estruturais()` devolveu **18/20** nesta árvore, com `turno/marcos` e `chamado` parciais em `um juiz por pergunta`. O item 3 abre a cadeia de `chamado`, cuja célula só vira depois do LASTRO. `app/docs/RELATO.md:511`, `:512`, `:493`, `:495`, `app/core/arquitetura_leitura.py:49`, `app/core/contratos_estruturais.py:225`, `:265`, `app/docs/BACKLOG.md:2082`.
- **Entrega do item 3.** Acessor de tipo fechado para `CelulaDia.ata`, com `LAVRADA`, `NAO_LAVRADA` e variantes `LEGADO_*` nomeadas no Expand. A leitura exige escolha explícita de estado, sem coerção por `bool`, `len`, iteração ou default. A dupla `orfas`/`n_orfas` sai por `gravar_orfas`, inclusive na ata sintética. O aceite exige dois selos por nome com mutante, tripwire de execução `acessos_crus_ata` e DIFF de frota zero por leitor. `app/docs/BACKLOG.md:2081`, `:2781`, `app/docs/PROMPTS.md:2207`, `:2577`, `app/docs/RELATO.md:3524`.
- **O que já existe.** O item 1 está registrado como pousado. RAZAO-DA-SOBRA pousou em `c45e9d33a`. O juiz vigente `razao_da_sobra` publica PK, instante ISO, data da linha, tipo, hora e razão de cada ocorrência. O cartório ainda monta `orfas` com as horas da grade, deriva `n_orfas` dessa lista e, quando cabível, anexa `razoes_orfas`. O leitor existente `sobras_da_ata` devolve uma lista, inclusive `[]` quando falta foto. `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:672`, `app/escala/orfa_classe.py:27`, `:68`, `:105`, `app/ponto/services/cartorio.py:768`, `:798`, `app/escala/services/leitor_celula.py:186`, `:191`.
- **Quanto se usa.** Na árvore local há **1** sítio de chamada do juiz `razao_da_sobra`, alimentado pelos dois ramos da grade, **7** chamadas a `sobras_da_ata` nos sítios abaixo e **3** a `sobras_das_linhas`, no espelho, calendário e fechamento. Rodei a ferramenta real do item 1. O modo padrão devolveu `rc=2` pela declaração obsoleta `_orfas_da_ata`. Com `--sem-declaracoes`, as seções de produção devolveram **14 / 5 / 1** linhas para `orfas` / `n_orfas` / `razoes_orfas`, com a cópia integral `*` em cada seção. São eventos reconhecidos pela ferramenta nesse modo diagnóstico. O censo histórico anotou **158.721 células** no schema Juliani, com **142.485** pares casados, **16.236** atas nulas e **0** nos quatro casos legados contados naquela execução. Estoque e frequência de uso em produção para esta árvore [nao verificado]. `app/escala/utils.py:1036`, `:1126`, `:2211`, `app/escala/services/leitor_celula.py:219`, `:269`, `:499`, `app/ponto/services/cartorio.py:800`, `:810`, `app/ponto/supra_juiz.py:541`, `app/relatorios/cartao_pela_celula.py:281`, `app/ponto/services/espelho.py:508`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `bin/leitores_de_chave.py:4`, `:78`, `:813`, `:822`, `:841`, `app/docs/RELATO.md:3524`, `:3531`.

## 2. Censo de escritores e leitores

**Escritores e atos sobre a ata**

| Sítio | O que faz com o estado |
|---|---|
| `app/ponto/services/cartorio.py:756`, `:768`, `:798` | `ata_do_dia` monta a dupla e anexa a razão quando aplicável. A mesma montagem alimenta o ramo `nunca_bateu`, a ata em curso e a lavra principal. `app/ponto/services/cartorio.py:1357`, `:1402`, `:1563`, `:2010`. |
| `app/escala/utils.py:2017`, `:2026`, `:2029` | Segundo produtor da dupla no perímetro, em cópia de célula entregue ao pareador. Hoje só escreve a lista. O desenho já manda que essa cópia nasça `LAVRADA` pela porta. `app/docs/RELATO.md:3524`, `app/docs/BACKLOG.md:2081`. |
| `app/escala/models.py:1832`, `app/ponto/portas/celula.py:1199`, `:1254`, `:1281`, `:1373` | A porta de célula recebe e persiste a foto. O cartório usa `save=False` e `carimbar` conclui o save do ato. A projeção em curso copia a foto para o consumidor. `app/ponto/services/cartorio.py:2014`, `:2037`, `app/ponto/portas/celula.py:1156`, `app/chamados/juizes.py:472`. |
| `app/ponto/portas/celula.py:1397`, `:1357` | `carimbar_precedencia` preserva o conteúdo e pode produzir uma ata só com precedência, classificada `NAO_LAVRADA` pelo corte já aplicado. A regeneração autorizada de célula futura pode limpar a ata, com trilha e proteção da decisão humana. `app/docs/RELATO.md:3524`, `app/ponto/portas/celula.py:1314`, `:1347`, `:1360`. |

**Leitores da dupla e da anotação que a acompanha**

| Sítio | Quem mais lê |
|---|---|
| `app/escala/services/leitor_celula.py:186`, `:191`, `:258`, `:499` | Presença de foto, horas, contagem e razões. A projeção chega ao espelho, calendário e fechamento. A grade projetada chega à contagem de furos, causas da folha e classificação do dia. `app/ponto/services/espelho.py:508`, `:856`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `:1321`, `app/escala/services/furos_diarios.py:22`, `:43`, `app/folha/causas.py:43`, `:100`, `app/ponto/supra_juiz.py:528`. |
| `app/ponto/services/cartorio.py:798`, `:810`, `:888`, `:1161`, `:1542` | Composição da razão na própria lavra, medida de cobertura, triestado de entrada/saída e preservação da foto anterior ao horizonte. O triestado também chega ao backfill e ao vigia B5. `app/ponto/management/commands/backfill_b5_insumos.py:73`, `app/ponto/management/commands/vigia_b5_ausencia.py:79`. |
| `app/chamados/juizes.py:554`, `:566`, `:571` | `_celula_furada` usa existência de sobra na premissa de furo. O julgamento em curso pode fornecer a ata por projeção. `app/chamados/juizes.py:472`, `:520`. |
| `app/chamados/services/materializacao.py:458`, `:467` | Usa as horas conhecidas na guarda de plantio, pela célula dona da pergunta. `app/chamados/services/materializacao.py:451`, `:470`, `:478`. |
| `app/ponto/juiz_batida.py:190`, `:206` | Projeta horas junto da resposta dos períodos. A mesma função serve ao pareador e a leitores de cadastro, chamados e folha. `app/ponto/turnos.py:1643`, `app/escala/services/cadastro_realidade.py:300`, `app/chamados/juizes.py:1077`, `app/folha/export.py:1272`. |
| `app/ponto/services/cluster_espurio.py:15`, `:29`, `:31` | Lê lista e lâmpadas para abrir, manter ou fechar pelo lastro do próprio dia. `app/ponto/services/cluster_espurio.py:47`, `:74`, `:126`, `app/docs/LEIS.md:146`. |
| `app/ponto/services/esmeril_espelho.py:130`, `app/ponto/services/vigia_pareador_celula.py:74`, `app/ponto/management/commands/tripwire_celulas.py:264` | Contagem de carga do esmeril, conjunto de horas condicionado pela contagem no vigia e peneira de sobra na borda. A carga lavrada chega à lista Cadastro × Realidade. `app/ponto/services/esmeril_espelho.py:237`, `app/escala/services/cadastro_realidade.py:1055`, `app/ponto/services/vigia_pareador_celula.py:109`, `app/ponto/management/commands/tripwire_celulas.py:135`. |
| `app/ponto/supra_juiz.py:532`, `:535`, `:541`, `app/relatorios/cartao_pela_celula.py:268`, `:281` | O supra lê a anotação da foto para detalhar o protesto. O leitor de cartão projeta o conjunto de horas conhecidas. HTML e PDF consomem também a projeção de ocorrências do espelho. `app/ponto/supra_juiz.py:543`, `app/templates/ponto/espelho.html:262`, `app/relatorios/pdf_espelho.py:575`. |
| `bin/snapshot_o118_col221.py:25`, `:32` | Leitor operacional avulso do JSON. O script também grava um artefato em disco. A conferência foi pela fonte. `bin/snapshot_o118_col221.py:30`. |

A fronteira do censo é a dupla persistida ou sintética e a sua projeção. `dia['orfas']` também é a saída da grade, consumida por status, propositor, furos e turnos. `FuroDiario.orfas` é uma agregação. Essas ocorrências entram no DIFF pela saída que consomem. As fixtures de contagem legada, duplicidade, horizonte e paridade HTML/PDF dão entradas para os REDs. `app/escala/utils.py:1936`, `app/ponto/status_dia.py:188`, `app/ponto/propositor.py:39`, `app/ponto/turnos.py:2711`, `app/escala/services/furos_diarios.py:54`, `:136`, `app/escala/tests/test_t41_leitor_celula.py:75`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `app/ponto/tests/test_razao_sobra_leitores.py:144`.

## 3. Leis herdadas

- **INSTANTE-NA-FONTE.** O instante de fato pertence à fonte. Nesta cadeia, primeiro vem o tipo fechado do par existente, depois `orfas` como instantes ISO na fonte. O corte `(A)` retirou a chave paralela `orfas_instantes` do item 3. `app/docs/PROMPTS.md:2183`, `:2184`, `:2227`, `app/docs/RELATO.md:7351`, `app/docs/BACKLOG.md:2082`.
- **CORTE-TIPO-SOMA e LEI-AKITA 2 e 7.** Ausência de lavra e lavra vazia têm respostas distintas. A lista e a contagem nascem juntas por um escritor. Os consumidores leem essa autoridade. A sequência é escritor, estoque, leitores e tripwire. `app/docs/PROMPTS.md:2929`, `app/docs/GLOSSARIO.md:34`, `app/docs/PLANO-PADROES.md:50`, `CLAUDE.md:14`, `:26`, `app/docs/LEIS.md:95`.
- **Contrato `chamado × um juiz por pergunta`.** A célula segue parcial até o LASTRO. O LASTRO é o primeiro cliente declarado do acessor. A regra dessa obra exige faixa nomeada para cada tipo ativo, recusa nomeada para tipo sem faixa, contador esperado zero e RED para PK 5356 e tipo fantasma. O `faixa_de` local ainda usa `atestado` por default. `app/core/contratos_estruturais.py:265`, `:273`, `app/docs/BACKLOG.md:2082`, `:2219`, `app/ponto/precedencia.py:52`, `:76`.
- **Prova.** Cada RED fixa a resposta pela regra antes do código. O DIFF zero por leitor mede impacto nessa troca. Os selos precisam morder pelo resultado, inclusive nos escapes por parâmetro, alias e ternário registrados na volta anterior. `CLAUDE.md:22`, `:39`, `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:7350`.

## 4. Contrato de entrada e matriz RED

**Fonte, unidade e universo.** A entrada é a ata da célula por colaborador e data da linha, persistida, em curso ou sintética do pareador. Uma unidade é uma ocorrência de sobra. A dupla usa a lista visual `HH:MM` e a cardinalidade em ocorrências. A anotação vigente conserva o instante com fuso e o PK quando lavrados. O cartório entrega ao montador as batidas apuráveis na janela do ato, incluindo pendentes de DP e excluindo retratadas. A linha produtora fornece a data da sobra. A apuração do turno conserva a autoridade sobre o dia de início, inclusive na virada da meia-noite. `app/escala/models.py:1787`, `app/escala/utils.py:1941`, `:2017`, `:2175`, `app/ponto/services/cartorio.py:1257`, `:1275`, `app/ponto/turnos.py:2907`, `app/escala/orfa_classe.py:105`, `app/docs/LEIS.md:117`, `:119`.

**Exclusões do item 3.** Conversão da dupla para ISO, adianto do LASTRO, Contract estrito, migração das onze chaves vizinhas, mudança do DNA e mudança de juiz pertencem aos cortes e etapas próprios. Para o histórico, valem o horizonte da razão e a guarda aplicável à competência. `app/docs/BACKLOG.md:2081`, `:2082`, `:2772`, `:2773`, `:2774`, `:2781`, `app/docs/CORTES.md:658`, `app/ponto/services/cartorio.py:1535`, `app/docs/LEIS.md:145`, `:156`.

| RED | Entrada → resposta esperada pela regra |
|---|---|
| 1. Sem lavra | Ata `None`, ou ata com só `precedencia` → `NAO_LAVRADA`. Com célula de trabalho e cluster sem insumo, a resposta é `não medido`. Se a autoridade declara dia sem trabalho, prevalece a resposta dessa autoridade. `app/docs/RELATO.md:3524`, `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cluster_espurio.py:15`, `:25`, `app/docs/LEIS.md:146`. |
| 2. Primeira lavra vazia | Dia julgado com zero sobras → `LAVRADA` com `[]` e `0`. A foto vazia dá resposta medida. Exercitar `None` no mesmo teste exige saída de estado distinta. `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cartorio.py:768`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:594`. |
| 3. Primeira lavra com sobras | Duas ocorrências de PKs distintos no mesmo `HH:MM` → `LAVRADA` com duas entradas e contagem `2`. O instante e a razão já lavrados continuam ligados ao PK correto, inclusive em D+1. `app/escala/orfa_classe.py:105`, `app/escala/services/leitor_celula.py:227`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/docs/LEIS.md:117`. |
| 4. Lavra antiga com chaves ausentes | Ata efetivamente lavrada sem a dupla → estado legado nomeado e contado. Só lista → variante própria, com as horas disponíveis. Só contagem → variante própria, com a quantidade disponível e hora desconhecida onde ela falta. O Expand mantém a resposta anterior de cada leitor por caso explícito. `app/docs/PROMPTS.md:2207`, `app/docs/RELATO.md:5793`, `app/escala/services/leitor_celula.py:205`, `:211`, `app/escala/tests/test_t41_leitor_celula.py:75`. |
| 5. Lavra antiga com par descasado | Lista de uma hora com contagem `2`, e o adversarial com contagem abaixo do tamanho da lista → legado de divergência contado e leitura explícita. As evidências disponíveis sobrevivem. Na projeção atual, uma hora mais uma ocorrência de hora desconhecida é a resposta do primeiro caso. `app/docs/PROMPTS.md:2207`, `app/escala/services/leitor_celula.py:198`, `:205`, `:211`. |
| 6. Escrita nova ilegal ou incompleta | Tentar nascer com só uma chave, contagem incompatível ou forma inválida → recusa no escritor, sem persistência parcial. A ata sintética com uma sobra → `LAVRADA` com lista de uma e contagem `1`, antes de alimentar o pareador. `CLAUDE.md:26`, `app/docs/GLOSSARIO.md:34`, `app/docs/RELATO.md:3524`, `app/escala/utils.py:2017`. |
| 7. Releitura e relavra | Repetir a mesma entrada → mesma foto, sem novo carimbo por diferença artificial. Antes do horizonte, a foto antiga sobrevive sem fato novo. Com fato novo, a relavra usa a regra vigente daquele dia. `app/ponto/portas/celula.py:1205`, `:1248`, `app/ponto/services/cartorio.py:1535`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `:158`, `app/docs/LEIS.md:145`. |
| 8. Escape e observabilidade | Mutante com leitura crua fora da porta, ou que colapse o estado por coerção/default → selo vermelho com a violação identificada. Célula passada sem lavra → entra em `nao_lavrada_passado`. Exercitar banco e cópia sintética cobre as duas origens. `app/docs/BACKLOG.md:2081`, `:2208`, `:2777`, `app/docs/RELATO.md:7350`, `CLAUDE.md:22`, `:26`. |

## 5. Padrão nomeado

**`padrao=TIPO-SOMA`**, na fase **Expand** de **Parallel Change / Expand-Contract**. O primeiro nome é o corte específico do item 3. O Contract estrito tem ordem própria, após o contador de forma de estoque chegar a zero na frota. `app/docs/GLOSSARIO.md:19`, `:34`, `app/docs/PLANO-PADROES.md:88`, `app/docs/BACKLOG.md:2781`.

## 6. Arquivos tocados × obras em voo

| Obra | Cruzamento |
|---|---|
| **ATELA-PERGUNTA-PROPRIA-SEM-PAR c4** | **Série**, por **`app/ponto/services/cartorio.py`** e **`app/ponto/supra_juiz.py`**. O primeiro escreve a dupla. O segundo lê a anotação da foto. Dos outros dois nomes da c4, `processar_cartorio.py` é chamador da lavra e `test_atela_pergunta_sem_par_lote.py` é teste da c4. A lista vem do RELATO de `f7d4baa31`, com RED-CERTO e sombra ainda registrados como próximos. `app/docs/RELATO.md:499`, `app/ponto/services/cartorio.py:768`, `app/ponto/supra_juiz.py:532`, `app/ponto/management/commands/processar_cartorio.py:65`. |
| **SMOKE-CHROMIUM-ENCERRA-0** | **Zero arquivos em comum no perímetro nomeado**. O JS de smoke e os testes de encerramento, interceptação e clique ficam no perímetro Chromium. O conflito registrado ali é com a E4B já pousada. `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:493`, `:498`, `:500`, `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/test_smoke_feriado_encerramento.py:100`, `app/core/tests/test_smoke_chromium_interceptacao.py:134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619`. |
| **REGEN-09-PREVISTO-612-935** | **Interseção pelo log do ramo [nao verificado]**. O aval nomeia a porta `regen_exportada.py` e o escritor em `fechamento.py`. O fechamento consta neste censo como consumidor de `sobras_das_linhas`. A coincidência de referência fica registrada para o cruzamento do diff. `app/docs/BACKLOG.md:1520`, `app/docs/PROMPTS.md:3562`, `:3589`, `app/ponto/services/fechamento.py:590`, `:608`. |

A regra **arquivo em comum = série** dá um bloqueio de construção confirmado, a ATELA c4. A trava anterior da E4B está baixada pelo pouso registrado. `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:493`, `:499`, `:512`.

## 7. Perguntas de lei

**0 — abre pela lei.** A série com a ATELA c4 determina a ordem de construção. `CLAUDE.md:180`, `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:499`.

1. **Triada e respondida — o carimbo isolado de precedência constitui lavra de sobras?** LEI-AKITA 7 não responde porque fixa escritor e trilha. L-061 não responde porque fixa a fonte de leitura. O CORTE-TIPO-SOMA, aplicado expressamente no RELATO, responde `NAO_LAVRADA`. `CLAUDE.md:26`, `app/docs/LEIS.md:95`, `app/docs/PROMPTS.md:2929`, `app/docs/RELATO.md:3524`.
2. **Triada e respondida — o que fazer no Expand com ata lavrada sem evidência para reconstituir o par?** LEI-AKITA 2 não responde porque fixa a autoridade de leitura. INSTANTE-NA-FONTE não responde porque fixa a origem do instante. O corte `TIPO-ITEM3-LEGADO=(A)` manda nomear e contar o legado, com Contract posterior. A medida histórica levou a pergunta de estoque a zero no schema examinado. Estoque atual [nao verificado]. `CLAUDE.md:14`, `app/docs/PROMPTS.md:2184`, `:2207`, `app/docs/BACKLOG.md:2781`, `app/docs/RELATO.md:3524`, `:3531`.

_10977 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
