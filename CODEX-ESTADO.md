# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 02:27** · publicado em **05/12/2026 02:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 02:27 · sessao 5253dde4d075 · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o parser e os horarios por empresa, regerar o diagrama e repetir a inteira | onde: app/config/crons.py:629
leis lidas: LEI-AKITA e suite verde antes do pouso (CLAUDE.md:11,22,31,162), fonte unica dos crons (.claude/skills/crons-e-tabuleiro/SKILL.md:21), diagrama gerado (.claude/skills/mapa-sistema/SKILL.md:11), despacho e lista fechada (CLAUDE.md:220,240; bin/codex_pergunta.sh:268,278).

**1. A recusa deve ficar.** `render` gera o crontab só a partir do código. O argumento `raiz` é documentado para `corrente`, mas o parser o oferece aos três verbos. Com isso, `render -` e `sombra -` aceitam e descartam o posicional. No caso do anexo, `--crontab-do-host` continua desconhecido. O shell lê o crontab do host para comparar e usa `crontab -` para instalar, em chamadas separadas do `render`. `app/core/management/commands/crons.py:1,23,28,35,41` · `bin/crons.sh:18,25,30`

O teste acerta o contrato e é frágil na forma: compara a lista intermediária de `parse_known_args`. Em memória, o Python 3.12 local deixou os dois tokens como desconhecidos, enquanto o anexo em 3.13 deixou só a opção. A cura é restringir `raiz` a `corrente` e testar a rejeição de `render -` e `render --crontab-do-host -` pelo parser completo. O aval da virada trata do horário do ensaio e do carimbo. Uma revogação declarada da recusa no `git diff main...HEAD` e a atribuição da mudança do parser à c2/c3 ficam **[nao verificado]**. A cópia de leitura vem de `git archive` e não traz a base `main`. `app/core/tests/test_crons_marca_cobre_install.py:30,35` · `app/core/management/commands/crons.py:23` · `app/Dockerfile:1` · `app/docs/PROMPTS.md:3467` · `bin/codex_pergunta.sh:775`

**2. As duas falhas do diagrama têm a mesma origem.** A geração em memória apontou três rótulos no bloco **(b) PIPELINE DIARIO**. Os 69 nós, as arestas e as contagens por papel batem com a cópia. O segundo teste restaura o `.mmd` original e reencontra a divergência no `--check` final. `app/docs/ARQUITETURA.mmd:15,206,389` · `app/core/management/commands/gerar_diagrama.py:161,229,393,911` · `app/core/tests/test_selo_diagrama_do_codigo.py:88,94,98`

| Nó | Horário no `.mmd` → gerado | Origem |
|---|---|---|
| `calcular_scores` | 03:25 → 03:24 (`app/docs/ARQUITETURA.mmd:21`) | `app/config/crons.py:422` |
| `censo_fase_12x36` | 07:38 → 07:39 (`app/docs/ARQUITETURA.mmd:60`) | `app/config/crons.py:669` |
| `vigia_b5_ausencia` | 07:22 → 07:13 (`app/docs/ARQUITETURA.mmd:77`) | `app/config/crons.py:694` |

**3. Donos.** Opus ajusta `app/config/crons.py` e qualquer arquivo da lista fechada. Codex construtor ajusta `app/core/management/commands/crons.py`, `app/core/tests/test_crons_marca_cobre_install.py` e o selo B6 em `app/chamados/tests/test_contract_crons.py`, e regenera `app/docs/ARQUITETURA.mmd` com `manage.py gerar_diagrama` no container montado na cópia. O comando também gera `app/docs/MAPA.md`. `CLAUDE.md:225` · `bin/codex_pergunta.sh:268,278` · `app/core/management/commands/gerar_diagrama.py:931,953`

**4. A inteira deixou passar sobreposições por empresa.** A c3 muda `supra_juiz --encerrada --alarme` para 07:30/32/34. Com os 88 s do JSON, o disparo das 07:30 vai até 07:31:28, cruzando `lavrar_jornada_lixo`. O das 07:32 vai até 07:33:28, cruzando tanto `lavrar_previsto_cego` quanto o primeiro `supra_juiz --alarme` da competência corrente. No render atual, o disparo corrente das 07:35 também alcança `lavrar_furo_sem_canal` às 07:36. O B6 compara só o **último** disparo de cada entrada, embora o render expanda as três empresas. São sobreposições calculadas pelo código e pelo JSON. Ocorrência em produção **[nao verificado]**. `app/config/crons.py:535,552,561,626,633,1949,1957` · `app/config/crons_duracao.json:80` · `app/chamados/tests/test_contract_crons.py:336,343`

Há também uma divergência com o registro da c1. O relato diz que o medidor lê o crontab instalado. Nesta cópia, `bin/crons_duracao.py` usa o horário derivado da configuração, descarta a amostra do horário antigo de 04:11 e pode levantar `CronNaoCabe` durante a filtragem, antes de gravar o JSON. Codex construtor é o dono do medidor. A entrada ou saída da cura da c1 no diff fica **[nao verificado]**. `app/docs/RELATO.md:19074,19080` · `bin/crons_duracao.py:34,73,97` · `app/config/crons.py:287,369,2385` · `CLAUDE.md:225`

## 05/12 02:25 · sessao 8662e6c161e8 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar a recusa no RED Django e corrigir a ordem do fecho CSF no cartório | onde: app/ponto/services/cartorio.py:1643  
leis lidas: LEI-AKITA 1, 2, 5 e 7 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:26`), L-020, L-061, L-073, L-099, L-123 e L-126 (`app/docs/LEIS.md:71`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:100`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), O168-JUIZ-CSF (`app/docs/CORTES.md:522`).

**(1) Caminho do segundo ato e ponto da falha**

1. O MORDE cria um `batida_ausente` vivo para a segunda-feira, com `data_turno` e sem `marcos_faltantes`. O `post_save` já julga a segunda sob a escala antiga. A fábrica pode abrir perguntas pelos marcos apagados e, quando a derivação direta por categoria e subcategoria falha, a costura da órfã reaproveita o chamado vivo pelo módulo e pela data. O `RELATO` registra `saida_sem_entrada` e `orfao_14h` ancoradas nesse mesmo teste em uma rodada anterior. As perguntas efetivamente gravadas na c8 ficam [nao verificado]. `app/colaboradores/tests/test_contract_porta_2ato.py:147`, `app/chamados/signals.py:222`, `app/ponto/services/cartorio.py:1072`, `app/chamados/services/disputa_emissao.py:211`, `app/chamados/services/disputa_emissao.py:468`, `app/chamados/reconciliador.py:976`, `app/chamados/reconciliador.py:1096`, `app/docs/RELATO.md:7822`.
2. `_rodar(apply=True)` corrige o vínculo no lugar e chama a regeneração. A porta grava a segunda com `trabalha=False`, DNA novo e `regenerada_em`, insere o evento da folga no mesmo `atomic` e chama `julgar_celula(..., apply_=True, forcar=True)` em seguida, no próprio ato. O cartório encontra a cobrança por colaborador, módulo de furo, `data_turno` e estado vivo. A folga deixa de protestar e a cobrança legada fica fora tanto do fecho por marco quanto da fila `_adiados_pela_lampada` que aciona o E2. `app/colaboradores/tests/test_contract_porta_2ato.py:105`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:211`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231`, `app/ponto/portas/celula.py:225`, `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:481`, `app/ponto/services/cartorio.py:146`, `app/chamados/catalogo/modulos.py:105`, `app/ponto/services/cartorio.py:1394`, `app/ponto/services/cartorio.py:1423`, `app/ponto/services/cartorio.py:1503`, `app/ponto/services/cartorio.py:1581`.
3. **A c8 tenta fechar cedo demais.** Ela grava `ata.lavra_csf` com o ID do chamado e o carimbo da reescrita, o que dá ao juiz CSF a lavra específica. Em seguida chama `_retratar` **antes** de gravar o veredito ordinário da segunda. No gate de `reconciliar`, o C6 lê `p.celula.veredito` persistido. Se ele ainda acusa, a pergunta segue viva e, sem outro destino elegível, o gate devolve `pergunta_viva_na_competencia_aberta` antes de `_gravar_estado`. A etapa E2 só roda se houver candidatos na fila da qual a legada foi excluída. Esse é o defeito de ordem demonstrável na cópia. O motivo efetivamente registrado na inteira c8 fica [nao verificado]. `app/ponto/services/cartorio.py:1629`, `app/ponto/services/cartorio.py:1929`, `app/ponto/portas/celula.py:1035`, `app/ponto/supra_juiz.py:560`, `app/chamados/reconciliador.py:609`, `app/chamados/models.py:368`, `app/chamados/models.py:395`, `app/chamados/models.py:449`, `app/chamados/models.py:679`, `app/chamados/juizes.py:1567`, `app/ponto/services/cartorio.py:1020`.
4. O pós-vínculo pula a data devolvida em `julgados`. O `on_commit` agenda rejunção e reavaliação de falta espúria, enquanto o consumidor do outbox tem sua própria passagem com E2 antes do CSF. O teste lê `status_local` logo após o comando, dentro de `TestCase`. O resultado posterior por essas outras vias fica [nao verificado]. `app/colaboradores/services/pos_vinculo.py:67`, `app/ponto/portas/celula.py:543`, `app/chamados/reconciliador.py:1578`, `app/chamados/tests/test_pvmuda_carimbo_em_voo.py:17`, `app/colaboradores/tests/test_contract_porta_2ato.py:156`.

**(2) Classe.** Defeito da obra no encadeamento entre lavra e fecho de cobrança indevida. O contrato Django já acusa `aberto` depois de reler o banco. O ensaio em memória injeta os vivos e o turno encerrado e substitui `_retratar` por um retorno que simula o fecho, deixando de exercitar a guarda terminal real. Os 15 `CronNaoCabe` informados pertencem à marca CRON-15 vencida. `app/docs/BACKLOG.md:2495`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`, `app/ponto/tests/test_e4b_c5_sem_banco.py:311`, `app/ponto/tests/test_e4b_c5_sem_banco.py:402`, `app/core/tests/marca_cron15.py:27`, `app/core/tests/marca_cron15.py:55`.

**(3) Cura na origem.** No cartório, executar o CSF síncrono da folga legada na ordem **gravar a lavra do dia → E2 → `pode_executar_csf` e `_retratar` → releitura**, usando o mesmo motivo e escritor. O RED existente é `test_MORDE_derruba_a_cobranca_viva_do_dia_que_virou_folga`, que encontrou `aberto` na c8 fornecida. `app/ponto/services/cartorio.py:1020`, `app/ponto/services/cartorio.py:1046`, `app/ponto/services/cartorio.py:1643`, `app/ponto/portas/celula.py:1138`, `app/chamados/reconciliador.py:757`, `app/colaboradores/tests/test_contract_porta_2ato.py:147`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`.

**(4) Chromium.** Flake do driver de teste. O preparo do smoke passa por arquivos da obra, inclusive `ausencia.py` e o signal que chama o cartório. A falha reportada vem depois de o teste conferir HTTP 204 e `falta/aprovada` no banco. Ela estoura na leitura de `motivo` do driver CDP, antes das asserções da interface. O comando CDP exato que falhou e uma rodada isolada na c8 ficam [nao verificado]. `app/docs/RELATO.md:568`, `app/ponto/views.py:2978`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:85`, `app/ponto/signals.py:148`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:78`.

A mesma assinatura apareceu na `SITUACAO-LEITOR-CRU inteira2`, na mesma etapa e com delta sem ausências ou template. Apareceu também na `RESOLVER-PASSA-NA-FRENTE inteira_c2`, com delta sem ausências. Nos dois casos o módulo isolado passou 3/3 na mesma cópia. `app/docs/RELATO.md:19306`, `app/docs/RELATO.md:19308`, `app/docs/RELATO.md:976`, `app/docs/RELATO.md:977`.

## 05/12 02:25 · sessao a756ebc7b4dd · - · - · origem=Ronald (tmux)

A cobrança da fixture entra no universo do cartório por colaborador, `FURO_MODULES`, `data_turno` e `VIVOS`. Na folga reescrita, `_protesta` devolve falso, mas o filtro a tira do fecho por não protesto. Sem `marcos_faltantes`, ela também passa pelo bloco de marcos inexistentes sem fechar. A c8 tenta lavrá-la e fechá-la pelo CSF síncrono em `app/ponto/services/cartorio.py:1629`. `app/colaboradores/tests/test_contract_porta_2ato.py:147`, `app/chamados/catalogo/furo_modulos.py:15`, `app/chamados/catalogo/modulos.py:105`, `app/ponto/services/cartorio.py:146`, `:1394`, `:1423`, `:1503`, `:1581`, `:1610`, `app/ponto/services/lastro.py:110`.

A c8 grava `ata.lavra_csf` e o evento juntos, antes do juiz, e o juiz exige o PK e carimbo correspondentes. Ele também exige dia passado e encerrado, ausência de marcos pendentes, orfandade e conversa impeditiva. O caminho normal dos marcos em folga usa a reserva do template quando o DNA tem `marcos=None`. A fixture 08–17 continua com um horário de fim calculável. `app/ponto/portas/celula.py:1022`, `:1035`, `app/ponto/supra_juiz.py:560`, `:586`, `app/ponto/turnos.py:2121`, `app/escala/models.py:326`, `:1135`, `app/colaboradores/tests/test_contract_porta_2ato.py:64`.

Se autorizado, `_retratar` passa pelo gate `reconciliar` e grava `status_local` na unidade atômica S128. A classe também tem o caminho do outbox e um callback `on_commit` para rejunção/falta espúria. O fecho síncrono da c8 antecede o callback e a gravação do veredito geral. O `TestCase` não executa o callback durante o ato. A primeira saída efetiva na inteira c8, seja antes da relavra, na autorização, no gate ou por rollback, está [nao verificado]. Os `except` existentes das duas chamadas a `julgar_celula` permitem que uma exceção no cartório chegue ao teste como `aberto` após refresh. `app/ponto/services/cartorio.py:1640`, `:1929`, `app/chamados/reconciliador.py:555`, `:569`, `:595`, `:609`, `app/chamados/models.py:313`, `:679`, `app/ponto/portas/celula.py:481`, `:484`, `:555`, `app/colaboradores/services/pos_vinculo.py:67`, `:76`, `app/chamados/tests/test_pvmuda_carimbo_em_voo.py:17`.

A ordem tem um risco concreto para a classe se houver fio. A c8 oferece ao CSF a ata em curso, enquanto o gate de pergunta viva lê o veredito ainda persistido em `p.celula`. Um veredito anterior que acusa pode segurar a transição. A fábrica comum não deriva destino diretamente para o par `ponto/marco_furado` da fixture, que fica fora do mapa. A presença de fio ancorado na execução c8 fica [nao verificado]. `app/ponto/services/cartorio.py:1633`, `:1929`, `app/chamados/models.py:376`, `:447`, `:4395`, `app/chamados/juizes.py:1567`, `:2356`, `app/chamados/services/disputa_emissao.py:198`, `app/colaboradores/tests/test_contract_porta_2ato.py:150`.

É vermelho da classe da obra. A inteira c3 registrou somente o smoke como falha, e o contrato de integração já acusa a cobrança viva em c8. O ensaio em memória começa após a seleção, injeta encerramento verdadeiro e simula retratação e escrita de status. Cura proposta, a confirmar no RED Django: fazer o CSF e `_retratar` síncronos no cartório depois de gravar a ata/veredito do mesmo julgamento, preservando os gates e as portas existentes. O RED é `test_MORDE_derruba_a_cobranca_viva_do_dia_que_virou_folga`. `app/docs/BACKLOG.md:2495`, `app/docs/RELATO.md:673`, `app/ponto/services/cartorio.py:1640`, `:1929`, `app/ponto/tests/test_e4b_c5_sem_banco.py:311`, `:387`, `:402`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`.

## 05/12 02:25 · sessao 078ff1612ff0 · - · - · origem=Ronald (tmux)

O ponto de falha sustentado pelo código é a ordem no cartório. A c8 grava `ata['lavra_csf']` e chama `_retratar` antes de gravar o veredito ordinário da folga. O juiz do CSF lê a lavra especial, mas a guarda terminal do chamado relê a célula persistida das perguntas e o C6 ainda encontra o veredito acusador da escala anterior. Uma pergunta viva sem outro destino produz a recusa `pergunta_viva_na_competencia_aberta`. A inteira c8 confirma o chamado `aberto`. A trilha efetiva da recusa nessa execução [nao verificado]. `app/ponto/services/cartorio.py:1629–1644,1929–1952`, `app/ponto/portas/celula.py:1039–1050`, `app/ponto/supra_juiz.py:560–569`, `app/chamados/models.py:368–395,401–420,449–458`, `app/chamados/juizes.py:1531,1566–1582`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`.

As perguntas podem nascer no `post_save` do chamado, ainda na escala antiga. `ponto/marco_furado` não entra nos mapas da derivação direta. O segundo caminho é `reatar_pergunta_orfa` → C2, que encontra o `batida_ausente` vivo pela data, reaproveita o mesmo chamado e costura as perguntas do mesmo dia. A ocorrência anterior do mesmo MORDE registra `saida_sem_entrada` e `orfao_14h` como perguntas destino. `app/chamados/signals.py:222–230`, `app/ponto/services/cartorio.py:1072–1076`, `app/chamados/services/disputa_emissao.py:211–213,468–474`, `app/chamados/models.py:4395–4412,974–992`, `app/chamados/reconciliador.py:1841–1854,976–983,1052,1096`, `app/chamados/juizes.py:2482–2507`, `app/docs/RELATO.md:7822`.

A regeneração reescreve os campos da segunda no `atomic` e faz o julgamento síncrono forçado. A legada fica fora dos candidatos por marco e do E2 reservado aos adiados. O pós-vínculo pula o dia que o primeiro julgamento devolveu. A reavaliação por `on_commit` e o consumidor do outbox são outras vias. `app/ponto/portas/celula.py:225,297–328,393,469–489,543–555`, `app/ponto/services/cartorio.py:1581–1584,1020–1028`, `app/colaboradores/services/pos_vinculo.py:61–75`, `app/chamados/reconciliador.py:1578–1587`.

Cura na origem em uma linha. Na trilha síncrona, executar o CSF da cobrança legada após a lavra ordinária e o E2, antes da segunda passada, preservando a lavra específica e a porta `_retratar`. O RED é o `test_MORDE_derruba_a_cobranca_viva_do_dia_que_virou_folga`, que lê o status no banco. O recorte em memória substitui `_retratar` pelo mock e, por isso, não aciona a guarda terminal real. `app/ponto/services/cartorio.py:1017–1050,1629–1644`, `app/ponto/portas/celula.py:1138`, `app/chamados/reconciliador.py:757–771`, `app/colaboradores/tests/test_contract_porta_2ato.py:147–160`, `app/ponto/tests/test_e4b_c5_sem_banco.py:311–340`.

## 05/12 02:22 · sessao 2b1eb922bc78 · - · - · origem=Ronald (tmux)

A falha (b) tem a assinatura do flake do driver Chromium. A sonda usa “aguardando o GET após o clique” para identificar a última medição antes da recarga. O Python verifica o `motivo` devolvido pelo driver antes das asserções da interface. O driver intercepta requisições via CDP, responde pelo `requestId` e propaga erros do protocolo com a última etapa registrada. O comando e a URL exatos da falha c8 e o resultado de um rerun isolado c8 ficam [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `:83`, `:161`, `:168`, `app/core/tests/smoke_feriado_chromium.js:34`, `:48`, `:58`, `:78`, `:110`, `app/docs/RELATO.md:19311`.

O ponto que acusa a falha fica em `app/core/tests`. A preparação anterior ao Chromium passa por arquivo de produção compartilhado com a obra. O POST chama `editar_ausencia_registro`, cujo `save()` aciona o receiver que encaminha ao cartório. O teste já passou pela verificação de HTTP 204, sucesso e `falta/aprovada` gravada antes da falha do driver. `app/ponto/views.py:2978`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:85`, `:148`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `:161`.

A mesma falha, com a mesma etapa, apareceu na `inteira2` de SITUACAO-LEITOR-CRU, que tinha delta sem ausências ou template. O módulo isolado passou 3/3 na mesma cópia. A `inteira_c2` de RESOLVER-PASSA-NA-FRENTE também registrou o erro sem delta de ausências e passou 3/3 no mesmo SHA. O COMBOIO-0412-0350 registrou o mesmo erro e o módulo isolado e a segunda inteira ficaram verdes. `app/docs/RELATO.md:19306`, `:19308`, `:976`, `:977`, `:537`, `:539`, `:545`.

## 05/12 02:15 · sessao 7e85246571b3 · UI-RESCISAO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir saldo, fonte e universo de apuracao, completar a matriz RED e refazer a certificacao | onde: app/templates/folha/_rescisao_posicao.html:25
leis lidas: LEI-AKITA 1, 2, 5 e 9 (`CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:31`), chave de busca (`CLAUDE.md:122`), L-025/L-026/L-095 (`app/docs/LEIS.md:76`, `app/docs/LEIS.md:113`), H12 (`app/folha/export.py:54`), DINHEIRO item 3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:40`), O58/O59 (`app/docs/BACKLOG.md:1503`), cláusula pétrea (`bin/codex_pergunta.sh:273`).

**1. Escopo.** Zero cálculo de verba rescisória, alteração em `core/juizes.py` ou porta de TXT nova no delta fornecido. O drawer entra pela barra da Folha e suas sete rotas ficam sob `/folha/`. O botão **Gerar TXT** que aparece no índice pertence ao formulário mensal. O drawer abre o PDF por POST, usando o mesmo serviço que o Card 4 avulso passou a chamar. A rota preexistente em `/relatorios/` ganhou o registro O58 v1 com período, arquivo, autor e `hash_sha256=None`. Registro separado da obra futura de TXT de rescisão [nao verificado]. `app/templates/folha/index.html:14`, `app/templates/folha/index.html:67`, `app/templates/folha/index.html:113`, `app/config/urls.py:34`, `app/folha/urls.py:8`, `app/templates/folha/_rescisao_posicao.html:16`, `app/templates/folha/_rescisao_posicao.html:74`, `app/relatorios/views.py:1165`, `app/relatorios/services.py:101`.

**2. Testemunha lê.** A posição repassa `dias` e `resumo` do coletor do Card 4. O coletor lê `espelho_do_colab` com período exato. Realizado e rubricas diárias chegam pelo espelho e pelo `DiaPago`. Faltas vêm da porta da Folha, ausências da porta de aprovadas, férias dos juízes de data, e H12 e os dias informativos vêm de `folha.export`. O serviço converte o instante recebido em data civil e delega o corte a `ate_ontem`. No template, a classe visual Crédito/Débito é escolhida pelo sinal recebido. `app/folha/services/rescisao.py:81`, `app/folha/services/rescisao.py:94`, `app/folha/services/rescisao.py:99`, `app/relatorios/pdf_espelho.py:238`, `app/ponto/services/espelho.py:773`, `app/folha/export.py:169`, `app/ponto/turnos.py:2548`, `app/folha/export.py:1339`, `app/templates/folha/_rescisao_posicao.html:29`.

- **Bloqueio 1 — saldo e resumo.** No recorte parcial, o drawer mostra `resultado.saldo_banco_horas`, a apuração do motor para o intervalo entre o corte e o último dia encerrado. A fonte lavrada guarda o banco como ajuste mensal. A equivalência desse número ao saldo de banco **na data da demissão** fica [nao verificado]. O resumo visível traz HE e banco, e o realizado aparece por dia. O coletor já entrega `total_trabalhadas`, que o resumo do drawer omite. `app/relatorios/pdf_espelho.py:194`, `app/relatorios/pdf_espelho.py:241`, `app/relatorios/pdf_espelho.py:288`, `app/ponto/motor_calculo_v2.py:3602`, `app/ponto/services/dia_pago.py:380`, `app/templates/folha/_rescisao_posicao.html:23`.
- **Bloqueio 2 — fonte omitida.** Para corte 21 e demissão em 05/10, `competencia_do_periodo` devolve `None`, pois 21/09–05/10 é um recorte parcial. `folha_manda` só publica `fonte_dos_totais` para competência inteira. O template então mostra os números sem o rótulo. O caso a exigir é recorte parcial sem fechamento **e** sem lavratura → `sem apuracao ainda`. A autoridade distingue também `lavratura` quando ela existe. `app/relatorios/cartao_pela_celula.py:27`, `app/relatorios/cartao_pela_celula.py:327`, `app/relatorios/cartao_pela_celula.py:344`, `app/templates/folha/_rescisao_posicao.html:25`.

**3. Busca e bordas.** A consulta usa CPF normalizado de 11 dígitos ou `nome__iexact`, sem consulta por matrícula ou trecho de nome. Rodei os dois testes de período e conferi em memória, com corte 21: 20/10 → 21/09–20/10, 21/10 → 21/10–21/10, 21/12 → 21/12–21/12 e 05/01 → 21/12–05/01. A competência dos dois últimos casos termina em 20/01. Posição e PDF recebem o mesmo recorte. `app/folha/services/rescisao.py:12`, `app/folha/services/rescisao.py:19`, `app/ponto/janelas.py:26`, `app/ponto/janelas.py:35`, `app/folha/views_rescisao.py:80`, `app/folha/tests/test_rescisao_periodo.py:11`.

**4. Escala.** Uma consulta de dados por página, sem N+1 no ORM. A lista usa `CASE/EXISTS` correlacionado ao histórico de vínculo e `select_related('empresa')`. O histórico usa `colaborador_id IN (subquery)`, traz o autor por `select_related` e adia os bytes do PDF. Ambos buscam até 21 linhas para exibir 20. O CHECK-DE-TELA captura lista e histórico com renderização em 10 e 200 pessoas. A medição da requisição completa e a latência com 5.000 ficam [nao verificado]. `app/colaboradores/services/desligamento.py:103`, `app/folha/services/rescisao.py:35`, `app/folha/services/rescisao.py:47`, `app/folha/services/rescisao.py:54`, `app/folha/tests/test_rescisao.py:185`, `app/folha/tests/test_rescisao.py:209`, `placar.txt:6`.

**5. Universo e hora local. Bloqueio 3.** A autoridade do espelho carrega por `batidas_apuraveis`. O mesmo coletor também chama `turnos_do_colab`, que recompõe `retratada_em__isnull=True` e entrega a lista ao pareador. A retratada fica excluída nos dois caminhos, mas o segundo contorna a porta única. No HTML, as batidas e o horário de emissão usam o filtro `date` com `USE_TZ=True` e fuso `America/Sao_Paulo`. No PDF, as batidas passam por `timezone.localtime` explicitamente. `app/ponto/services/espelho.py:1017`, `app/relatorios/pdf_espelho.py:251`, `app/ponto/turnos.py:1869`, `app/ponto/turnos.py:1928`, `app/ponto/turnos.py:2961`, `app/templates/folha/_rescisao_posicao.html:44`, `app/templates/folha/_rescisao_historico.html:12`, `app/config/settings/base.py:94`, `app/relatorios/pdf_espelho.py:573`.

**6. RED-CERTO.**

- **Bloqueio 4 — matriz incompleta.** O teste cobre home office aprovado e pendente. O código distingue apenas home office e, na ausência dele, imprime uma frase única sobre trabalhado ou indenizado. Faltam casos separados para essas modalidades e um GET com o coletor real que exija `sem apuracao ainda`. O teste de posição substitui o coletor e usa saldo de fixture. `app/folha/tests/test_rescisao.py:99`, `app/folha/tests/test_rescisao.py:109`, `app/folha/services/rescisao.py:107`, `app/templates/folha/_rescisao_posicao.html:86`.
- **Bloqueio 5 — certificação incompleta.** O placar reporta GREEN, vizinhos OK e três mutantes mortos. As falhas mostram o alcance de cada prova: censo textual do leitor, registro estrutural B2 e exibição de `Furo no espelho` na mesma fixture com dois sinais de saldo. Nenhuma delas prova que o rótulo chega no recorte parcial ou que outras classes do informativo aparecem. O RED executado contra `bdb99948b`, com o motivo de cada falha, fica [nao verificado]. As guardas conhecidas são módulo ausente no teste de período e link/rotas ausentes no teste de entrada. A inteira pré-Opus fechou com `rc=1` e 15 erros, atribuídos no relato fornecido à CRON-15. Inteira verde, Opus final novo e smoke [nao verificado]. Rodei os quatro testes estruturais em memória, com `unittest.TestCase` no lugar da classe Django. Os quatro passaram. `placar.txt:6`, `placar.txt:8`, `placar.txt:10`, `placar.txt:12`, `placar.txt:14`, `placar.txt:16`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:112`, `app/core/tests/test_medida_turno_do_par.py:575`, `app/folha/tests/test_rescisao.py:47`, `app/folha/tests/test_rescisao.py:123`, `app/folha/tests/test_rescisao_periodo.py:12`.

**7. Posição sem emitir e pétrea.** Pela leitura do caminho, abrir o drawer executa a lista, e o GET da posição lê os fatos. O caminho de folha consultado usa `somente_leitura=True`. A gravação da emissão fica no POST do PDF, e o GET do arquivo lê os bytes guardados. O teste congela o relógio e verifica zero registros de PDF após consultar a posição. Zero `try/except` novo, fallback de apuração ou expressão de band-aid nos trechos adicionados. O delta fornecido passa fora de `JUIZ-FECHADA`, `crons.py`, `models/` e `.claude/`. A alteração de modelo está em `app/relatorios/models.py`, com migration própria. `app/folha/views_rescisao.py:19`, `app/folha/views_rescisao.py:43`, `app/folha/views_rescisao.py:74`, `app/folha/views_rescisao.py:89`, `app/ponto/services/fechamento.py:1939`, `app/relatorios/pdf_base.py:92`, `app/folha/tests/test_rescisao.py:25`, `app/folha/tests/test_rescisao.py:128`, `bin/codex_pergunta.sh:273`, `app/relatorios/models.py:27`, `app/relatorios/migrations/0003_registro_pdf_livre.py:8`.

## 05/12 02:12 · sessao b202a5dfbfbe · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: isolar a coleta do caminho da suite, corrigir o recibo e comprovar RED-CERTO, inteira verde e efeito real | onde: bin/suite.sh:1144
leis lidas: SUITE-IMPACTO-ESCOPO-0512-0105 (literal fornecido), SUITE-IMPACTO-EFEITO-0412-2235 (app/docs/PROMPTS.md:3515), LEI-AKITA (CLAUDE.md:8), RED-CERTO (bin/codex_pergunta.sh:897), JUIZ-FECHADA (bin/codex_pergunta.sh:293).

## 1. Caminho da suite — bloqueia [nao verificado]

Comparei a cópia com o `delta.diff` fornecido de `82cd87218..a835fa5c1`. Os cinco blobs da cópia conferem com os índices novos do anexo. A comparação usa o diff fornecido como fonte da base. `delta.diff:1`

- **Flags, `--dir`, trava e rota nominal.** O diff preserva as validações, a filtragem de `--volta`, a guarda de motivo, o `pede` da pista e o argv de `trava_teste.sh → --na-vez → docker → manage.py test`. A chamada direta aceita pre-opus com `--only` ou extras permitidos nas duas versões. Extras continuam levando à VM quando a chamada passa pela escolha de pista. A recusa de `--volta` com `--only` ou extras permanece. O wrapper de volta continua recusando flags de recorte no pre-opus e no pouso. `bin/suite.sh:291`, `bin/suite.sh:344`, `bin/suite.sh:362`, `bin/suite.sh:456`, `bin/suite.sh:511`, `bin/suite.sh:543`, `bin/suite.sh:744`, `bin/suite.sh:867`, `bin/suite.sh:1030`, `bin/suite.sh:1114`, `bin/volta_intermediaria.sh:13`
- **VM muda os descritores e pode mudar o rc do run.** Com captura ativa, `stderr` do filho também sai pelo `stdout` do chamador. O run passa a escrever num pipe e a suite espera o `tee` antes de devolver o rc. Em uma sonda em memória com o mesmo redirecionamento e o leitor encerrado, um comando que escrevia e saía 7 passou a sair 1. A criação do descritor pode suceder mesmo quando o processo de captura falha. `bin/suite.sh:1142`, `bin/suite.sh:1151`, `bin/suite.sh:1180`
- **Sinais e tempo de saída mudam.** A c7b instala traps de `TERM`, `INT` e `HUP` antes do run, adia sinais durante `pede` e durante o append entre pistas, e ignora esses sinais no fechamento da pista. O `flock -x` do recibo não tem prazo e pode atrasar tanto o rc final quanto o pedido no segundo host. `bin/suite.sh:274`, `bin/suite.sh:403`, `bin/suite.sh:839`, `bin/suite.sh:875`, `bin/suite.sh:1044`
- **Os retornos nominais continuam explícitos.** `--seco` válido sai 0 antes da rota. As recusas de uso e da árvore viva continuam em 2. A VM ainda devolve 75 quando a trava recusa a vez. Na pista, a tradução de 75 e 3 remotos para 1 e as recusas de infra em 71 permanecem. Mudam as esperas, os sinais e os avisos em volta desses retornos. `bin/suite.sh:279`, `bin/suite.sh:530`, `bin/suite.sh:543`, `bin/suite.sh:595`, `bin/suite.sh:1012`, `bin/suite.sh:1049`, `bin/suite.sh:1185`, `bin/trava_teste.sh:35`

## 2. Recibo nas duas saídas — bloqueia

| Caminho | O que a c7b grava |
|---|---|
| Pista, rc 0 ou vermelho com log aceito | Tenta gravar com o host, o ID e o log coletado. Infra 71 antes de `_RP_LOG` ser preenchido grava pedido sem medição. Remoto 75 ou 3 fica no motivo quando diverge do rc final e perde a medição. `bin/suite.sh:239`, `bin/suite.sh:271`, `bin/suite.sh:952`, `bin/suite.sh:968`, `bin/suite.sh:1000`, `bin/suite.sh:1045` |
| VM, rc 0, diferente de 0, 71, 75 ou 2 do run | Tenta gravar o rc devolvido pelo filho. Em 75 descarta `Ran`. Se o `mktemp` da captura falhar, o run segue e o recibo pode sair sem medição mesmo tendo havido execução. `bin/suite.sh:239`, `bin/suite.sh:1143`, `bin/suite.sh:1180`, `bin/tests/test_suite_impacto.py:1259` |
| Recusa rc 2 e `--seco` | O trap cobre rc 2 de uso e há registro explícito da recusa de `--dir`. `--seco` válido sai sem recibo. `--seco` com falha de LABELS também sai sem recibo, mas `--seco` com erro de uso rc 2 pode gravar. Os modos de manutenção saem antes do trap. `bin/suite.sh:97`, `bin/suite.sh:162`, `bin/suite.sh:282`, `bin/suite.sh:316`, `bin/suite.sh:530`, `bin/suite.sh:543`, `bin/tests/test_suite_impacto.py:1288` |

Quando há testemunha única e representável, o recibo classifica seu argv. Todas as LABELS dão `inteira`, um recorte explícito ou com filtro dá `recorte`, e o conjunto de `--volta` que coincide com `ONLY` após a filtragem dá `selecao`. Se a testemunha faltar, repetir ou trouxer `nao-representavel`, o recibo usa o **argv enviado** e ainda pode declarar `inteira`. O ESTADO conta essa linha com `Ran` mesmo quando a coluna `prova` registra a falta de evidência. `bin/suite.sh:242`, `bin/suite.sh:368`, `bin/suite.sh:456`, `bin/suite_impacto_recibo.py:40`, `bin/suite_impacto_estado.py:75`

`Ran N` e duração vêm da última linha que casa com o padrão no log coletado. A checagem `Found − podados = Ran` só acrescenta texto ao recibo de pre-opus rc 0. Ela não impede que o ESTADO conte a linha. Em sonda em memória, o leitor aceitou `inteira` com `Ran 0` e testemunha ausente. Uma janela só com pedidos `-` também publica zero nos dois numeradores. `bin/suite.sh:226`, `bin/suite.sh:261`, `bin/suite_impacto_recibo.py:21`, `bin/suite_impacto_recibo.py:50`, `bin/suite_impacto_estado.py:17`

## 3. Bloqueios do ver_c1

O texto do `ver_c1` e a versão exata à qual pertencem `bin/suite.sh:871`, `bin/suite.sh:339` e `bin/suite_impacto_estado.py:78` não vieram no dado. A correspondência histórica dos três bloqueios é [nao verificado]. Na c7b, a filtragem de LABELS continua antes do executor, a captura interfere no run da VM e o leitor aceita escopo inferido do pedido. **O bloqueio (2) segue aberto** pelos contraexemplos de cobertura e escopo acima. `bin/suite.sh:242`, `bin/suite.sh:456`, `bin/suite.sh:1144`, `bin/suite_impacto_recibo.py:50`

## 4. Escritor, legado e concorrência

- Há um ponto nominal de append, no caminho da viva, usado pelo chamador tanto para pista quanto para VM. O `LOCK_EX` do escritor e o `LOCK_SH` do leitor serializam acessos cooperantes ao mesmo inode. O diff não cria segundo arquivo persistente de recibos. Concorrência em produção [nao verificado]. `bin/recursos.sh:105`, `bin/suite.sh:193`, `bin/suite.sh:274`, `bin/suite.sh:601`, `bin/suite.sh:1188`, `bin/suite_impacto_estado.py:40`
- **Há outra via de escrita no mesmo arquivo.** Se `VOLTA_PORQUE` apontar para `suites.log`, o seletor trunca o destino antes do append, fora do `flock`. Depois o escritor de recibo pula a linha. O próprio teste espera que reste a saída do seletor, sem TSV. Vale também para `--seco`. `bin/suite.sh:198`, `bin/suite.sh:429`, `bin/tests/test_suite_impacto.py:1132`
- O leitor aceita TSV de 5, 9 e 11 campos. O legado de 5 conserva o escopo sem inventar `Ran`. Duplicatas idênticas contam uma vez na janela e uma vez por linha física no total. Duas representações diferentes do mesmo `(executor, job)`, inclusive legado e novo, podem invalidar o relatório inteiro. `bin/suite_impacto_recibo.py:39`, `bin/suite_impacto_estado.py:50`, `bin/suite_impacto_estado.py:75`

## 5. RED-CERTO — bloqueia

Por inspeção, o teste da VM vermelha tem um RED pertinente na base: depois de conferir o rc e o `Ran`, exige o arquivo que a base não escreve. Já o teste que confere a filtragem de LABELS e exige ausência do recibo com o serializador removido exercita comportamento que a base já tinha. Ele serve como teste de preservação, sem demonstrar RED da cura. `bin/tests/test_suite_impacto.py:845`, `bin/tests/test_suite_impacto.py:1105`, `bin/suite.sh:456`

Um mutante que deixe de descartar `Ran` para **75/3 remotos** sobrevive aos casos remotos correspondentes por inspeção: o dublê entrega log vazio nos dois. O caso que injeta um `Ran` espúrio cobre apenas 75 da VM. O caso de pre-opus nas duas rotas também fixa como esperado o uso do argv enviado diante de testemunhas contraditórias. Execução dos REDs na base e dos mutantes [nao verificado]. Os testes completos criam arquivos temporários. `bin/tests/test_suite_impacto.py:62`, `bin/tests/test_suite_impacto.py:884`, `bin/tests/test_suite_impacto.py:917`, `bin/tests/test_suite_impacto.py:956`, `bin/tests/test_suite_impacto.py:970`

## 6. Escopo do diff e evidência de aceite

Os cinco caminhos do diff ficam em `bin/` e deram falso no `JUIZ-FECHADA` aplicado ao texto da cópia. O teste alterado não ganhou referência que o torne pétreo. O diff não acrescenta `try/except` nem as expressões de band-aid listadas na LEI-AKITA. Há fallback funcional para argv enviado e para execução sem captura. A verificação foi somente leitura, com sondas em memória. `delta.diff:1`, `bin/codex_pergunta.sh:293`, `CLAUDE.md:11`, `bin/suite.sh:242`, `bin/suite.sh:1143`

- **Inteira verde — bloqueia.** O placar informa os dois selos de host em rc 0 e a inteira `1205014525_a835fa5c` em rc 1, com 18.983 testes, 15 `CronNaoCabe` e zero `FAIL`. A atribuição a outra obra consta do placar. O critério de inteira verde segue pendente. `placar.txt:2`, `placar.txt:4`, `placar.txt:7` [nao verificado]
- **Primeiro efeito real — bloqueia.** O dado traz a inteira de pre-opus, sem uma volta intermediária real que ligue seleção efetiva, `Ran` e linha em `logs/suites.log`. Primeiro efeito [nao verificado]. `placar.txt:4`, `app/docs/PROMPTS.md:3515`

## 05/12 02:00 · sessao ff5fefb7daaa · RESOLVER-F1 · construtor · origem=Code

Atualizei as duas entradas da catraca. A ocorrência B1 passou de 276 para 277, e `CLASSIFICAR` ganhou `Command._medir_ids`. A catraca inteira passou com **35 testes**. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:4) [nao verificado]

Reproduzi as duas falhas do `RED_base` com os diffs completos. Em memória, restaurar `[276]` fez falhar só a assert de linhas. Remover `_medir_ids` fez falhar só a assert de publicação. O executor amplo do E3 parou na importação de `django.db`. Os demais resultados estão no relatório. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:11)

O commit ficou pendente pela proibição de `git commit` no brief. O HEAD segue em `a88d2e46d`. A mensagem com `LEI-AKITA` está pronta. [msg_c13.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c13.txt:1)

## 05/12 01:56 · sessao fb3b2c0a8df0 · CRON-15-PRAZO-1212 · construtor · origem=Code

A marca CRON-15 agora vale até **12/12/2026, 23:59:59 em Brasília**. `hoje_do_prazo()` lê o relógio a cada consulta em `America/Sao_Paulo`. O decorador usa essa mesma regra quando `TestCase.run()` lê `__unittest_expecting_failure__` antes de executar o teste. [marca_cron15.py:58](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:58) · [case.py:620](/usr/lib/python3.12/unittest/case.py:620) [nao verificado]

Na base `997730fb9`, os três casos congelados falharam. Sob `TZ=UTC`, a marca já tinha vencido às 22h de Brasília. À meia-noite, um módulo importado um segundo antes ainda considerava a marca válida, e o `unittest` registrava a falha em `expectedFailures`. Na c2, os três passaram. [test_marca_cron15.py:108](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/test_marca_cron15.py:108)

**Mutantes executados em memória**

- Trocar `ZoneInfo` pelo fuso do processo derrubou o caso das 22h. [r.md:15](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:15)
- Voltar a guardar `_HOJE_REAL = hoje_do_prazo()` no import derrubou a consulta à meia-noite e o teste decorado antes da virada. [r.md:16](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:16) [nao verificado]
- Guardar o booleano ao decorar derrubou o teste executado depois da virada. [r.md:17](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:17) [nao verificado]

O selo passou a usar `unittest.TestCase` para rodar sem Django. A execução local deu `Ran 8 tests` e `OK`. A CLI de `py_compile` compilou os dois arquivos em memória. A suíte Django e a certificação pelo Code e pelo opus seguem [nao verificado]. [r.md:19](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:19) [nao verificado]

Entregues o censo dos leitores e o relato em [r.md:1](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:1) e a mensagem em [msg_c2.txt:1](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/msg_c2.txt:1).

## 05/12 01:52 · sessao a304c650589e · RESOLVER-F1 · leitura · origem=Code

RESUMO: verde 58 | proximo: consolidar o lote 2 com os demais lotes | onde: lote2_pares.tsv:2–117   [nao verificado]
leis lidas: `app/docs/LEIS.md:122` (L-099), `app/docs/CORTES.md:654` e `app/docs/PROMPTS.md:2175` (DECLARADO-X-GRAVADO), `app/chamados/juizes.py:874–892` (F5 CONTRATO-V2, item 5).

### Atribuição por ID

Os trios seguem a ordem **veredito / ramo / testemunha**. `—` indica testemunha vazia. Em **Fotos**, o número indica a linha em ambos os anexos, `base.tsv` e `obra.tsv`. Os digests estão na ordem `apuraveis_sha256 / dna_sha256 / insumos_sha256`. Os 58 pares têm o mesmo `corte` de `2026-12-05T04:17:07.035516+00:00`. `base.tsv:64–121`, `obra.tsv:64–121`, `lote2_pares.tsv:1–117`.

| ID | Trio base | Trio obra | Base → obra | Fotos | Digests | Resultado | Campo decisivo e linhas do par |
|---:|---|---|---|---|---|---|---|
| 15557 | nao / slot_sem_lastro / — | sim / destino_encerrado / 16377 | nao → sim | s · 64 | s/s/s | obra | B+D. `slot_tipo` S para volta E. `destino` fechado e fora da janela viva. `lote2_pares.tsv:2–3` |
| 15675 | sim / slot / 87591 | nao / slot_sem_lastro / — | sim → nao | s · 65 | s/s/s | obra | A. `primeira_do_juiz` E às 13:00. `janelas.slot` da obra vazia, 14:10–14:50. `lote2_pares.tsv:4–5` |
| 15711 | nao / slot_sem_lastro / — | sim / destino_encerrado / 16509 | nao → sim | s · 66 | s/s/s | obra | B+D. `slot_tipo` E para saída S. `destino` resolvido e fora da janela viva. `lote2_pares.tsv:6–7` |
| 15722 | nao / slot_sem_lastro / — | sim / destino_encerrado / 16560 | nao → sim | s · 67 | s/s/s | obra | B+D. `slot_tipo` E deixou de fora 86100, de tipo S. `destino` fechado e fora da janela viva. `lote2_pares.tsv:8–9` |
| 15857 | sim / slot / 87507 | nao / slot_sem_lastro / — | sim → nao | s · 68 | s/s/s | obra | A. `primeira_do_juiz` E às 12:00. `janelas.slot` da obra vazia, 12:40–13:20. `lote2_pares.tsv:10–11` |
| 15890 | sim / slot / 86101 | nao / slot_sem_lastro / — | sim → nao | s · 69 | s/s/s | obra | A. `primeira_do_juiz` S às 13:20. `janelas.slot` da obra vazia, 11:40–12:20. `lote2_pares.tsv:12–13` |
| 16037 | nao / slot_sem_lastro / — | sim / destino_encerrado / 16794 | nao → sim | s · 70 | s/s/s | obra | B+D. `slot_tipo` E deixou de fora 85702, de tipo S. `destino` fechado e fora da janela viva. `lote2_pares.tsv:14–15` |
| 16190 | nao / slot_sem_lastro / — | sim / destino_encerrado / 16981 | nao → sim | s · 71 | s/s/s | obra | B+D. `tipo_divergiu=true`, `plantio_linha=712`. `destino` fechado e fora da janela viva. `lote2_pares.tsv:16–17` |
| 16411 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17179 | nao → sim | s · 72 | s/s/s | obra | B+D. `slot_tipo` E deixou de fora 82355, de tipo S. `destino` resolvido e fora da janela viva. `lote2_pares.tsv:18–19` |
| 20805 | sim / slot / 87654 | nao / slot_sem_lastro / — | sim → nao | s · 73 | s/s/s | obra | A. `primeira_do_juiz` E às 21:00. `janelas.slot` da obra vazia, 07:40–08:20. `lote2_pares.tsv:20–21` |
| 20841 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17702 | nao → sim | s · 74 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 21:00 estava vazia. `destino` fechado e fora da janela viva. `lote2_pares.tsv:22–23` |
| 20843 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17700 | nao → sim | s · 75 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 20:00 estava vazia. `destino` fechado e fora da janela viva. `lote2_pares.tsv:24–25` |
| 20846 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17699 | nao → sim | s · 76 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 20:00 estava vazia. `destino` fechado e fora da janela viva. `lote2_pares.tsv:26–27` |
| 20849 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17698 | nao → sim | s · 77 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 20:00 estava vazia. `destino` fechado e fora da janela viva. `lote2_pares.tsv:28–29` |
| 20850 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17698 | nao → sim | s · 78 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 21:00 estava vazia. O mesmo `destino` atende a volta do intervalo do dia. `lote2_pares.tsv:30–31` |
| 20860 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17722 | nao → sim | s · 79 | s/s/s | obra | B+D. `slot_tipo` S deixou de fora 85706, de tipo E. `destino` resolvido e fora da janela viva. `lote2_pares.tsv:32–33` |
| 20866 | sim / slot / 85708 | nao / slot_sem_lastro / — | sim → nao | s · 80 | s/s/s | obra | A. `primeira_do_juiz` S às 20:00. `janelas.slot` da obra vazia, 18:40–19:20. `lote2_pares.tsv:34–35` |
| 20872 | sim / slot_vinculada / 96591 | nao / slot_sem_lastro / — | sim → nao | s · 81 | s/s/s | obra | A. `vinculadas` S às 20:00, na luz de `hii`, fora das novas janelas centradas às 19:00. `lote2_pares.tsv:36–37` |
| 20875 | sim / slot_vinculada / 94642 | nao / slot_sem_lastro / — | sim → nao | s · 82 | s/s/s | obra | A. `vinculadas` S às 20:00, na luz de `hii`, fora das novas janelas centradas às 19:00. `lote2_pares.tsv:38–39` |
| 20878 | sim / slot_vinculada / 94563 | nao / slot_sem_lastro / — | sim → nao | s · 83 | s/s/s | obra | A. `vinculadas` S às 20:00 de 01/08 entrava em `vinculo_D+1` na base. A obra termina a janela de D+1 às 19:20. `lote2_pares.tsv:40–41` |
| 20883 | nao / slot_sem_lastro / — | sim / destino_encerrado / 17232 | nao → sim | s · 84 | s/s/s | obra | B+D. `tipo_divergiu=true`; a vinculada 94561 é S e o fato cobra volta E. `destino` fechado e fora da janela viva. `lote2_pares.tsv:42–43` |
| 20934 | sim / slot / 83306 | nao / slot_sem_lastro / — | sim → nao | s · 85 | s/s/s | obra | A. `primeira_do_juiz` E às 14:12. `janelas.slot` da obra vazia, 14:20–15:00. `lote2_pares.tsv:44–45` |
| 20991 | sim / slot / 87009 | nao / slot_sem_lastro / — | sim → nao | s · 86 | s/s/s | obra | A. `primeira_do_juiz` S às 14:00. `janelas.slot` da obra vazia, 12:40–13:20. `lote2_pares.tsv:46–47` |
| 21041 | sim / slot / 85711 | nao / slot_sem_lastro / — | sim → nao | s · 87 | s/s/s | obra | A. `primeira_do_juiz` E às 20:00. A janela da obra começa às 20:01. `lote2_pares.tsv:48–49` |
| 21093 | nao / slot_sem_lastro / — | sim / destino_encerrado / 18125 | nao → sim | s · 88 | s/s/s | obra | B+D. `slot_tipo` S para volta E. `destino` fechado e fora da janela viva. `lote2_pares.tsv:50–51` |
| 21122 | sim / slot / 86115 | nao / slot_sem_lastro / — | sim → nao | s · 89 | s/s/s | obra | A. `primeira_do_juiz` E às 18:00. `janelas.slot` da obra vazia, 18:40–19:20. `lote2_pares.tsv:52–53` |
| 21274 | nao / slot_sem_lastro / — | sim / slot / 88815 | nao → sim | s · 90 | s/s/s | obra | A. `janelas.slot` da base vazia, 22:40–23:20. Na obra, `primeira_do_juiz` 88815, E viva às 19:00, dentro de 18:40–19:20. `lote2_pares.tsv:54–55` |
| 21300 | sim / slot / 86136 | nao / sem_lastro / — | sim → nao | s · 91 | s/s/s | base | `primeira_do_juiz` 86136 é S para volta E. A 87014 é E no minuto de `hfi`, sem vínculo. Obra sem slot ou trilha, com `destino.status=superado`. `lote2_pares.tsv:56–57` |
| 22026 | sim / slot / 87598 | nao / slot_sem_lastro / — | sim → nao | s · 92 | s/s/s | obra | A. `primeira_do_juiz` E às 11:00. `janelas.slot` da obra vazia, 11:40–12:20. `lote2_pares.tsv:58–59` |
| 22269 | nao / slot_sem_lastro / — | sim / destino_encerrado / 19018 | nao → sim | s · 93 | s/s/s | obra | B+D. `slot_tipo` S para volta E. `destino` `turno_aberto`, resolvido e fora da janela viva. `lote2_pares.tsv:60–61` |
| 23356 | sim / slot_vinculada / 106093 | nao / slot_sem_lastro / — | sim → nao | s · 94 | s/s/s | obra | A. `vinculadas` E às 13:00, na luz de `hfi`, fora das novas janelas de 13:10–13:50. `lote2_pares.tsv:62–63` |
| 23359 | nao / slot_sem_lastro / — | sim / destino_encerrado / 19142 | nao → sim | s · 95 | s/s/s | obra | B+D. `tipo_divergiu=true`, `plantio_linha=712`. `destino` fechado e fora da janela viva. `lote2_pares.tsv:64–65` |
| 24950 | nao / slot_sem_lastro / — | sim / destino_encerrado / 20151 | nao → sim | s · 96 | s/s/s | obra | B+D. `tipo_divergiu=true`; 90734 é E e o fato cobra saída S. `destino` fechado e fora da janela viva. `lote2_pares.tsv:66–67` |
| 25140 | nao / slot_sem_lastro / — | sim / destino_encerrado / 20798 | nao → sim | s · 97 | s/s/s | obra | B+D. `tipo_divergiu=true`; 96572 é E e o fato cobra saída S. `destino` fechado e fora da janela viva. `lote2_pares.tsv:68–69` |
| 25441 | nao / slot_sem_lastro / — | sim / destino_encerrado / 21001 | nao → sim | s · 98 | s/s/s | obra | B+D. `tipo_divergiu=true`; 96574 é E e o fato cobra saída S. `destino` fechado e fora da janela viva. `lote2_pares.tsv:70–71` |
| 25844 | nao / slot_sem_lastro / — | sim / lampada_espelho / 112688 | nao → sim | s · 99 | s/s/s | base | `marcos_espelho.hfi` casa com a vinculada 112688, E viva em 09/09 às 21:00. Base procurava S no slot de 20:01 e a vinculada ficava fora de D e D+1. `lote2_pares.tsv:72–73` |
| 25863 | nao / slot_sem_lastro / — | sim / destino_encerrado / 21207 | nao → sim | s · 100 | s/s/s | obra | B+D. `slot_tipo` S para volta E; `hfi.tipo_real=S`; a vinculada S estava fora da janela base. `destino` resolvido e fora da janela viva. `lote2_pares.tsv:74–75` |
| 26103 | nao / slot_sem_lastro / — | sim / destino_encerrado / 21788 | nao → sim | s · 101 | s/s/s | obra | B+D. `slot_tipo` E para saída S. `destino` `turno_aberto`, resolvido e fora da janela viva. `lote2_pares.tsv:76–77` |
| 26574 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22224 | nao → sim | s · 102 | s/s/s | obra | B+D. `tipo_divergiu=true`, `plantio_linha=712`. `destino` fechado e fora da janela viva. `lote2_pares.tsv:78–79` |
| 26738 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22228 | nao → sim | s · 103 | s/s/s | obra | C+D. `plantio_linha=719`; a janela base de 12:00 estava vazia. `destino` fechado e fora da janela viva. `lote2_pares.tsv:80–81` |
| 26842 | sim / slot_vinculada / 102940 | nao / slot_sem_lastro / — | sim → nao | s · 104 | s/s/s | obra | A. `vinculadas` E às 14:12, na luz de `hfi`. A nova janela D termina às 14:09. `lote2_pares.tsv:82–83` |
| 26882 | nao / slot_sem_lastro / — | sim / lampada_espelho / 104155 | nao → sim | s · 105 | s/s/s | base | `marcos_espelho.hii` casa com a vinculada 104155, S viva em 09/09 às 11:00. Base procurava E no slot de 14:00 e a vinculada ficava fora de D e D+1. `lote2_pares.tsv:84–85` |
| 26883 | sim / slot_vinculada / 104156 | nao / slot_sem_lastro / — | sim → nao | s · 106 | s/s/s | obra | A. `vinculadas` E às 12:00, na luz de `hfi`, fora das novas janelas de 14:40–15:20. `lote2_pares.tsv:86–87` |
| 26931 | sim / slot_vinculada / 130964 | nao / slot_sem_lastro / — | sim → nao | s · 107 | s/s/s | obra | A. `vinculadas` S às 11:00, na luz de `hii`. A nova janela D começa às 11:09. `lote2_pares.tsv:88–89` |
| 26932 | sim / slot_vinculada / 130965 | nao / slot_sem_lastro / — | sim → nao | s · 108 | s/s/s | obra | A. `vinculadas` E às 12:00, na luz de `hfi`. A nova janela D começa às 12:09. `lote2_pares.tsv:90–91` |
| 26940 | nao / slot_sem_lastro / — | sim / destino_encerrado / 21871 | nao → sim | s · 109 | s/s/s | obra | B+D. `slot_tipo` E para saída S. `destino` resolvido e fora da janela viva. `lote2_pares.tsv:92–93` |
| 27080 | sim / slot_vinculada / 130956 | nao / slot_sem_lastro / — | sim → nao | s · 110 | s/s/s | obra | A. `vinculadas` S às 11:00, fora das novas janelas de 11:10–11:50. A janela bruta da obra contém 90635, E, e `primeira_do_juiz` é vazia. `lote2_pares.tsv:94–95` |
| 27105 | sim / slot_vinculada / 106123 | nao / slot_sem_lastro / — | sim → nao | s · 111 | s/s/s | obra | A. `vinculadas` E às 23:00, na luz de `hfi`. A nova janela D começa às 23:03. `lote2_pares.tsv:96–97` |
| 27222 | sim / slot_vinculada / 110381 | nao / sem_lastro / — | sim → nao | s · 112 | s/s/s | obra | B+E. `vinculadas` S viva às 22:00 na janela base. Obra com `tipo_divergiu=true`, sem slot, `hii` apagada, destino em análise e trilha vazia. `lote2_pares.tsv:98–99` |
| 27224 | sim / slot_vinculada / 112676 | nao / sem_lastro / — | sim → nao | s · 113 | s/s/s | obra | B+E. `vinculadas` S viva às 22:00 na janela base. Obra com `tipo_divergiu=true`, sem slot, `hii` apagada, destino em análise e trilha vazia. `lote2_pares.tsv:100–101` |
| 27249 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22561 | nao → sim | s · 114 | s/s/s | obra | B+D. `tipo_divergiu=true`, `plantio_linha=712`. `destino` fechado e fora da janela viva. `lote2_pares.tsv:102–103` |
| 27250 | sim / slot_vinculada / 104804 | nao / slot_sem_lastro / — | sim → nao | s · 115 | s/s/s | obra | A. `vinculadas` S às 17:00, na luz de `hii`. A nova janela D começa às 17:02. `lote2_pares.tsv:104–105` |
| 27252 | sim / slot_vinculada / 110226 | nao / slot_sem_lastro / — | sim → nao | s · 116 | s/s/s | obra | A. `vinculadas` E às 12:00, fora das novas janelas de 12:40–13:20. `espelho_reconhece_marcos=false`. `lote2_pares.tsv:106–107` |
| 27329 | sim / slot_vinculada / 102794 | nao / slot_sem_lastro / — | sim → nao | s · 117 | s/s/s | obra | A. `vinculadas` E às 12:05, fora das novas janelas de 12:40–13:20. A janela bruta contém 95666, S, e `primeira_do_juiz` é vazia. `lote2_pares.tsv:108–109` |
| 27348 | sim / slot_vinculada / 103784 | nao / slot_sem_lastro / — | sim → nao | s · 118 | s/s/s | obra | A. `vinculadas` S às 02:00 de 01/09, em D+1 na base. A nova janela D+1 termina às 01:22. `lote2_pares.tsv:110–111` |
| 27381 | sim / slot_vinculada / 106356 | nao / slot_sem_lastro / — | sim → nao | s · 119 | s/s/s | obra | A. `vinculadas` E às 03:00 de 13/09, em D+1 na base. A nova janela D+1 começa às 03:06. `lote2_pares.tsv:112–113` |
| 27390 | sim / slot_vinculada / 102944 | nao / slot_sem_lastro / — | sim → nao | s · 120 | s/s/s | obra | A. `vinculadas` E às 14:12, na luz de `hfi`. A nova janela D termina às 14:10. `lote2_pares.tsv:114–115` |
| 27393 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22627 | nao → sim | s · 121 | s/s/s | obra | B+D. `tipo_divergiu=true`, `plantio_linha=712`. `destino` fechado e fora da janela viva. `lote2_pares.tsv:116–117` |

### Contagens

| Ramo base → ramo obra | `obra` | `base` | `dado` | `[nao verificado]` | Total |
|---|---:|---:|---:|---:|---:|
| `slot_sem_lastro` → `destino_encerrado` | 26 | 0 | 0 | 0 | 26 |
| `slot` → `slot_sem_lastro` | 10 | 0 | 0 | 0 | 10 |
| `slot_vinculada` → `slot_sem_lastro` | 16 | 0 | 0 | 0 | 16 |
| `slot_sem_lastro` → `slot` | 1 | 0 | 0 | 0 | 1 |
| `slot` → `sem_lastro` | 0 | 1 | 0 | 0 | 1 |
| `slot_sem_lastro` → `lampada_espelho` | 0 | 2 | 0 | 0 | 2 |
| `slot_vinculada` → `sem_lastro` | 2 | 0 | 0 | 0 | 2 |
| **Total** | **55** | **3** | **0** | **0** | **58** |

Contagem por par, inclusive os 58 trios conferidos nas duas fotos e as 58 igualdades em cada digest. As diferenças decisivas aparecem nos campos do juiz e nas janelas conferidas na tabela. `lote2_pares.tsv:2–117`, `base.tsv:64–121`, `obra.tsv:64–121`, `app/docs/LEIS.md:122`.

### Cortes aplicáveis aos resultados `obra`

- **A · Hora declarada e janela do slot.** Com célula vinculada e resposta vigente, o derivador usa a hora declarada quando o tipo é compatível. Nas perdas, a prova da base era viva, do colaborador e do tipo cobrado, cabia na janela antiga e ficou fora da nova. Nas vinculadas, a conferência inclui `pergunta_origem_id` e as datas D e D+1. As janelas brutas da obra ficaram sem batida admissível, inclusive nos dois casos com batida de tipo oposto. Com `SLOT`, o juiz procura a vinculada na janela, depois a primeira batida do tipo no slot e, por fim, trilha. A lâmpada e o destino entram na rota sem slot. Em 21274, o mesmo corte põe a E viva 88815 dentro da janela da volta declarada. `app/docs/PROMPTS.md:2175`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:240–286`, `app/chamados/juizes.py:831–847`, `app/chamados/juizes.py:908–912`, `lote2_pares.tsv:4–115`.
- **B · Marco oposto.** O retorno em `plantio_linha=712` deriva da divergência entre as fontes do tipo (`tipo_divergiu=true`) ou do tipo eleito incompatível com a metade de intervalo cobrada. O registro `tipo_marco_divergente` incrementa `engolidos` nesse caminho. As linhas com `engolidos=1` trazem também a divergência e o retorno efetivo do plantio, que permitem fechar a atribuição. `app/docs/PROMPTS.md:2175`, `app/chamados/services/materializacao.py:598–606`, `app/chamados/services/materializacao.py:702–712`, `app/core/observ.py:73–81`, `lote2_pares.tsv:2–117`.
- **C · Resposta vigente sem instante derivável.** Nos seis pares marcados C, a base obteve `SLOT` na hora do marco do destino, com janela vazia. A obra registrou `hora_fonte=null`, chegou ao retorno de conversão da linha 719 e produziu `PLANTIO_SEM_TS`. O texto bruto da resposta fica `[nao verificado]`. A condição que abriu o caminho do destino está registrada. `app/chamados/services/materializacao.py:702–719`, `app/chamados/juizes.py:419–433`, `lote2_pares.tsv:22–31`, `lote2_pares.tsv:80–81`.
- **D · Destino encerrado fora da janela viva.** Nos 26 pares marcados D, o PK aceito corresponde ao `destino` dos dois lados. Conferem o colaborador, o dia do fato, o motivo em `motivos_atendidos`, o tipo de destino, o status `resolvido` ou `fechado`, o `encerrado_em` anterior ao corte e `janela_viva.dentro=false`. A base terminou no ramo de slot sem lastro. Na obra, B ou C tirou o slot e abriu o caminho previsto pelo F5 CONTRATO-V2, item 5. O tipo `turno_aberto` cobre as perguntas de intervalo do mesmo dia. `app/chamados/juizes.py:874–892`, `app/chamados/juizes.py:2407–2418`, `app/chamados/models.py:4416–4433`, `app/chamados/catalogo/motor.py:29–31`, `lote2_pares.tsv:2–117`.
- **E · Prova por lâmpada e trilha quando o slot deixa de existir.** Em 27222 e 27224, a vinculada comprovava a saída na janela da base. Depois do corte B, `hii` está apagada, os destinos estão em análise e `trilha` está vazia. Isso fecha o `sem_lastro` da obra no corte da sonda. `app/chamados/juizes.py:293–304`, `app/chamados/juizes.py:739–743`, `app/chamados/juizes.py:846–893`, `lote2_pares.tsv:98–101`.

### Regressões e histórico

- **Regressões apuradas: 0.** Os 55 resultados `obra` têm os cortes indicados na tabela. Os três resultados `base` têm falha material no legado. Em 21300, a prova aceita era uma saída para uma pergunta de volta. Em 25844 e 26882, a vinculada viva da própria pergunta, antes do corte, coincide com o tipo e o minuto civil completo do único marco exigido na célula do fato. `app/chamados/juizes.py:846–863`, `app/chamados/juizes.py:1021–1026`, `app/chamados/juizes.py:1029–1078`, `lote2_pares.tsv:56–57`, `lote2_pares.tsv:72–73`, `lote2_pares.tsv:84–85`.
- **Direção diferente das fotos: 0 IDs.** Os dois trios, inclusive as testemunhas, conferem em todos os pares. A direção da execução histórica c10, por ID, fica `[nao verificado]`: os anexos fornecidos trazem os trios das fotos e da nova sonda. A chamada do modo c10 omite `agora`. `base.tsv:64–121`, `obra.tsv:64–121`, `lote2_pares.tsv:2–117`, `app/chamados/management/commands/medir_passivo_slot_celula.py:107–118`.

## 05/12 01:52 · sessao 03726a25ef90 · RESOLVER-F1 · leitura · origem=Code

RESUMO: verde 59 | proximo: consolidar as atribuições do lote 3 | onde: lote3_pares.tsv:2–119   [nao verificado]
leis lidas: L-020 (`app/docs/LEIS.md:71`), L-061 (`app/docs/LEIS.md:95`), L-073 (`app/docs/LEIS.md:100`), L-099 (`app/docs/LEIS.md:122`), L-124 (`app/docs/LEIS.md:145`), L-130 (`app/docs/LEIS.md:151`).

**59 IDs conferidos.** Os dois trios de cada ID coincidem com as fotos e os três digests são iguais em cada par. Na tabela, `s/s/s` segue a ordem `apuraveis_sha256`, `dna_sha256`, `insumos_sha256`. `—` indica testemunha vazia. As linhas 123–181 das duas fotos correspondem, na mesma ordem, aos 59 pares da tabela. `base.tsv:123–181`, `obra.tsv:123–181`, `lote3_pares.tsv:1–119`.

### Atribuição por ID

| ID | Trio base | Trio obra | Direção base → obra | Fotos | Digests | Resultado | Campos decisivos |
|---:|---|---|---|:---:|:---:|---|---|
| 27394 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22626 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:2–3`) |
| 27395 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22625 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:4–5`) |
| 27396 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22624 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:6–7`) |
| 27397 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22623 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:8–9`) |
| 27398 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22622 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:10–11`) |
| 27399 | sim / slot_vinculada / 102842 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 13:20 → 12:00, `janelas`, `vinculadas.tipo=S` (`lote3_pares.tsv:12–13`) |
| 27460 | sim / slot_vinculada / 110382 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 13:00 → 14:00, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:14–15`) |
| 27471 | nao / slot_sem_lastro / — | sim / destino_encerrado / 19141 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:16–17`) |
| 27567 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22686 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:18–19`) |
| 27569 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22685 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:20–21`) |
| 27675 | sim / slot_vinculada / 106429 | nao / sem_lastro / — | sim → nao | s | s/s/s | obra | `tipo_divergiu`, `plantio_linha=712`, `marcos_espelho`, `destino`, `trilha` (`lote3_pares.tsv:22–23`) |
| 29252 | sim / slot_vinculada / 106103 | nao / sem_lastro / — | sim → nao | s | s/s/s | base | `vinculadas.tipo=S`, `marcos_espelho.tipo_cobrado=E` (`lote3_pares.tsv:24–25`) |
| 29373 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22472 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:26–27`) |
| 29928 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22315 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:28–29`) |
| 31177 | sim / slot_vinculada / 106079 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 01:00 → 01:24, `vinculo_D+1`, `vinculadas.tipo=E` (`lote3_pares.tsv:30–31`) |
| 31178 | sim / slot_vinculada / 106095 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 13:00 → 13:28, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:32–33`) |
| 31353 | nao / slot_sem_lastro / — | sim / destino_encerrado / 22360 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:34–35`) |
| 31418 | sim / slot_vinculada / 146565 | nao / sem_lastro / — | sim → nao | s | s/s/s | base | `vinculadas.tipo=S`, `marcos_espelho.tipo_cobrado=E` (`lote3_pares.tsv:36–37`) |
| 31464 | nao / slot_sem_lastro / — | sim / destino_encerrado / 21864 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:38–39`) |
| 31833 | sim / slot_vinculada / 103833 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 02:00 → 03:00, `vinculo_D+1`, `vinculadas.tipo=E` (`lote3_pares.tsv:40–41`) |
| 31938 | nao / slot_sem_lastro / — | sim / destino_encerrado / 33631 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:42–43`) |
| 31942 | nao / slot_sem_lastro / — | sim / destino_encerrado / 33633 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:44–45`) |
| 32340 | nao / slot_sem_lastro / — | sim / destino_encerrado / 20841 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:46–47`) |
| 32652 | nao / slot_sem_lastro / — | sim / destino_encerrado / 23311 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:48–49`) |
| 32684 | sim / slot_vinculada / 104158 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 12:05 → 13:00, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:50–51`) |
| 33509 | nao / slot_sem_lastro / — | sim / lampada_espelho / 156711 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` S 14:00, `hora_fonte` base 16:00 (`lote3_pares.tsv:52–53`) |
| 33585 | nao / slot_sem_lastro / — | sim / destino_encerrado / 23728 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:54–55`) |
| 33586 | nao / slot_sem_lastro / — | sim / destino_encerrado / 23728 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:56–57`) |
| 33654 | nao / slot_sem_lastro / — | sim / destino_encerrado / 24048 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:58–59`) |
| 33727 | nao / slot_sem_lastro / — | sim / lampada_espelho / 106261 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` E 15:00, `hora_fonte` base 14:00 (`lote3_pares.tsv:60–61`) |
| 33772 | nao / slot_sem_lastro / — | sim / slot_vinculada / 106170 | nao → sim | s | s/s/s | obra | `hora_fonte` 12:00 → 12:30, `janelas`, `vinculadas` S 12:30 (`lote3_pares.tsv:62–63`) |
| 33818 | nao / slot_sem_lastro / — | sim / lampada_espelho / 126669 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` S 16:00, `hora_fonte` base 13:00 (`lote3_pares.tsv:64–65`) |
| 33819 | nao / slot_sem_lastro / — | sim / lampada_espelho / 126670 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` E 17:00, `hora_fonte` base 14:00 (`lote3_pares.tsv:66–67`) |
| 33930 | nao / slot_sem_lastro / — | sim / destino_encerrado / 24010 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:68–69`) |
| 33931 | nao / slot_sem_lastro / — | sim / destino_encerrado / 24010 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:70–71`) |
| 33956 | nao / slot_sem_lastro / — | sim / lampada_espelho / 138709 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` S 16:00, `hora_fonte` base 18:00 (`lote3_pares.tsv:72–73`) |
| 33978 | nao / slot_sem_lastro / — | sim / destino_encerrado / 24146 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:74–75`) |
| 33979 | nao / slot_sem_lastro / — | sim / destino_encerrado / 24146 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:76–77`) |
| 34040 | nao / slot_sem_lastro / — | sim / destino_encerrado / 23958 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:78–79`) |
| 34191 | nao / slot_sem_lastro / — | sim / lampada_espelho / 109299 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` E 14:00, `hora_fonte` base 13:00 (`lote3_pares.tsv:80–81`) |
| 34504 | sim / slot_vinculada / 109363 | nao / sem_lastro / — | sim → nao | s | s/s/s | base | `vinculadas.tipo=S`, `marcos_espelho.tipo_cobrado=E` (`lote3_pares.tsv:82–83`) |
| 34578 | sim / slot_vinculada / 112660 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 13:00 → 10:55, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:84–85`) |
| 34672 | nao / slot_sem_lastro / — | sim / lampada_espelho / 137910 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` S 12:00, `hora_fonte` base 08:00 (`lote3_pares.tsv:86–87`) |
| 34807 | sim / slot_vinculada / 109978 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 15:40 → 14:40, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:88–89`) |
| 35281 | sim / slot_vinculada / 110056 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 12:00 → 01:00, `janelas`, `vinculadas.tipo=S` (`lote3_pares.tsv:90–91`) |
| 35300 | nao / slot_sem_lastro / — | sim / destino_encerrado / 26926 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:92–93`) |
| 35529 | nao / slot_sem_lastro / — | sim / destino_encerrado / 25023 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:94–95`) |
| 35844 | sim / slot_vinculada / 132247 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 12:00 → 15:09, `janelas`, `vinculadas.tipo=S` (`lote3_pares.tsv:96–97`) |
| 35960 | sim / slot_vinculada / 120591 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 11:00 → 11:30, `janelas`, `vinculadas.tipo=S` (`lote3_pares.tsv:98–99`) |
| 36073 | nao / slot_sem_lastro / — | sim / destino_encerrado / 25297 | nao → sim | s | s/s/s | base | `plantio_linha=712`, `destino` (`lote3_pares.tsv:100–101`) |
| 36075 | nao / slot_sem_lastro / — | sim / destino_encerrado / 25647 | nao → sim | s | s/s/s | base | `slot_tipo=S` na base, batida bruta E, `plantio_linha=712`, `destino` (`lote3_pares.tsv:102–103`) |
| 36147 | sim / slot_vinculada / 113376 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 12:00 → 12:30, `janelas` com batida bruta E, vinculada S fora (`lote3_pares.tsv:104–105`) |
| 36389 | sim / slot_vinculada / 130963 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 12:00 → 12:28, `janelas`, `vinculadas.tipo=E` (`lote3_pares.tsv:106–107`) |
| 36412 | nao / slot_sem_lastro / — | sim / destino_encerrado / 25646 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:108–109`) |
| 37232 | nao / slot_sem_lastro / — | sim / lampada_espelho / 126698 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` S 16:00, `hora_fonte` base 13:00 (`lote3_pares.tsv:110–111`) |
| 37233 | nao / slot_sem_lastro / — | sim / lampada_espelho / 126699 | nao → sim | s | s/s/s | base | `marcos_espelho`, `vinculadas` E 17:00, `hora_fonte` base 14:00 (`lote3_pares.tsv:112–113`) |
| 37383 | nao / slot_sem_lastro / — | sim / destino_encerrado / 26355 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:114–115`) |
| 37384 | nao / slot_sem_lastro / — | sim / destino_encerrado / 26355 | nao → sim | s | s/s/s | base | `plantio_linha=719`, `destino` (`lote3_pares.tsv:116–117`) |
| 38129 | sim / slot_vinculada / 130962 | nao / slot_sem_lastro / — | sim → nao | s | s/s/s | obra | `hora_fonte` 11:00 → 11:30, `janelas`, `vinculadas.tipo=S` (`lote3_pares.tsv:118–119`) |

### Contagem por resultado e classe

| Ramo base → ramo obra | obra | base | dado | [nao verificado] | Total | Fonte |
|---|---:|---:|---:|---:|---:|---|
| `slot_sem_lastro` → `destino_encerrado` | 0 | 31 | 0 | 0 | 31 | `lote3_pares.tsv:2–119`, `ramo` e `destino` |
| `slot_vinculada` → `slot_sem_lastro` | 14 | 0 | 0 | 0 | 14 | `lote3_pares.tsv:12–119`, `ramo` e `pergunta.janelas` |
| `slot_sem_lastro` → `lampada_espelho` | 0 | 9 | 0 | 0 | 9 | `lote3_pares.tsv:52–113`, `ramo` e `pergunta.marcos_espelho` |
| `slot_vinculada` → `sem_lastro` | 1 | 3 | 0 | 0 | 4 | `lote3_pares.tsv:22–25`, `lote3_pares.tsv:36–37`, `lote3_pares.tsv:82–83` |
| `slot_sem_lastro` → `slot_vinculada` | 1 | 0 | 0 | 0 | 1 | `lote3_pares.tsv:62–63` |
| **Total** | **16** | **43** | **0** | **0** | **59** | `lote3_pares.tsv:2–119` |

### Mudanças intencionais atribuídas à obra

- **27399, 27460, 31177, 31178, 31833, 32684, 34578, 34807, 35281, 35844, 35960, 36147, 36389 e 38129.** Para intervalo com célula e resposta vigente, o código usa a hora declarada. O marco fixo fica reservado aos casos previstos na guarda. Em cada par, a mesma batida vinculada, viva e do tipo cobrado entra na janela da base e fica fora das duas janelas de vínculo da obra. A primeira batida elegível na janela da obra fica vazia. Em 36147, a batida bruta 110125 é `E` e o slot exige `S`. Com `SLOT` derivado, o juiz consulta as provas do slot e a trilha. A lâmpada e o destino encerrado são consultados quando falta slot. O corte explica os 14 retornos `slot_sem_lastro` na leitura da sonda. `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:272–286`, `app/chamados/juizes.py:419–433`, `app/chamados/juizes.py:831–847`, `app/chamados/juizes.py:908–912`, `lote3_pares.tsv:12–119`, nos pares indicados na tabela.
- **33772.** O mesmo corte desloca a janela de `11:40–12:20` para `12:10–12:50` em `D` e `D+1`. A batida 106170 é `S`, está viva, pertence ao colaborador da pergunta, tem `pergunta_origem_id=33772` e cai às 12:30 de `D`. A base a deixou fora, e a obra a aceita pela janela da hora declarada. `lote3_pares.tsv:62–63`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:272–286`, `app/chamados/juizes.py:837–842`.
- **27675.** A base aceitou a vinculada viva 106429, `S` às 16:00, dentro da janela de `D` e do tipo da saída cobrada. A obra lê `hora_fonte=12:00`, registra `tipo_divergiu=true` e sai pela guarda de marco oposto na linha 712. Fica sem slot, com lâmpada apagada, destino `em_analise` e trilha vazia. O contador `engolidos=1` é compatível com o registro de divergência de tipo. A operação individual que incrementou o contador fica **[nao verificado]**. `lote3_pares.tsv:22–23`, `app/chamados/services/materializacao.py:598–606`, `app/chamados/services/materializacao.py:702–712`, `app/chamados/juizes.py:429–432`, `app/chamados/juizes.py:846–893`, `app/core/observ.py:57–82`.

### Lastro das atribuições à base

- **31 destinos encerrados.** Em cada par, o PK da testemunha corresponde ao destino do mesmo colaborador e dia, de tipo `batida_ausente`, com o motivo da pergunta em `motivos_atendidos`, status `resolvido` ou `fechado`, carimbo anterior ao corte e dia fora da janela viva. Na base, o `SLOT` termina em `slot_sem_lastro`, sem primeira batida elegível. Em 36075 a lista bruta tem uma `E`, enquanto o slot da base exige `S`. Na obra, 19 retornos do plantio saem pela guarda de tipo da linha 712 e 12 pela falha de leitura da hora da linha 719. Os 31 chegam ao destino já presente, admissível pelo F5-CONTRATO-V2 item 5. O conteúdo textual que levou à linha 719 e os valores de categoria e subcategoria raspados ficam **[nao verificado]**. `lote3_pares.tsv:2–119`, nos 31 pares marcados `destino_encerrado`, `app/chamados/services/materializacao.py:702–719`, `app/chamados/juizes.py:874–893`, `app/chamados/juizes.py:2407–2418`, `app/chamados/catalogo/motor.py:30`, `app/chamados/models.py:73`, `app/chamados/models.py:256–259`, `app/chamados/models.py:4075–4082`.
- **9 lâmpadas.** Cada par mostra a célula do colaborador e dia da pergunta, um marco exigido, luz acesa e uma vinculada viva do tipo cobrado, no mesmo minuto civil completo da luz e anterior ao corte. A base procura outro horário e o tipo oposto ao marco cobrado. Em 33818 e 37232 há uma `S` na lista bruta da janela legada, mas a consulta legada pede `E` e `primeira_do_juiz` está vazia. A obra chega à prova da lâmpada após `PLANTIO_SEM_TS`. `lote3_pares.tsv:52–53`, `lote3_pares.tsv:60–61`, `lote3_pares.tsv:64–67`, `lote3_pares.tsv:72–73`, `lote3_pares.tsv:80–81`, `lote3_pares.tsv:86–87`, `lote3_pares.tsv:110–113`, `app/chamados/juizes.py:240–252`, `app/chamados/juizes.py:846–863`, `app/chamados/juizes.py:1021–1078`, `app/ponto/juiz_batida.py:231–257`.
- **29252, 31418 e 34504.** A testemunha legada é `S` e está na janela do vínculo, mas o fato cobrado é a volta do intervalo, `hfi/E`. Em 29252 e 34504 a luz está acesa com tipo real `S`. Em 31418 está apagada. Nos três, a obra fica sem slot, sem destino encerrado e sem trilha de retratação. `lote3_pares.tsv:24–25`, `lote3_pares.tsv:36–37`, `lote3_pares.tsv:82–83`, `app/chamados/juizes.py:272–286`, `app/chamados/juizes.py:846–893`, `app/chamados/juizes.py:1021–1026`.

### Regressões

**0 regressões confirmadas na sonda.** Os 16 resultados `obra` têm incidência documentada da mudança de hora ou da guarda de marco oposto. A classificação se refere ao julgamento no corte da sonda. Aplicação retroativa ao passivo fica **[nao verificado]**. `lote3_pares.tsv:2–119`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:831–912`, `app/docs/LEIS.md:145`, `app/docs/PROMPTS.md:2175`.

### Direções divergentes das fotos

**Nenhum ID do lote.** A concordância independente com a rodada histórica c10 fica **[nao verificado]**, pois a saída dela por ID não consta nos anexos entregues. O ID 38431 aparece nas fotos e fica fora dos 59 pares deste lote. `base.tsv:123–181`, `obra.tsv:123–181`, `base.tsv:186`, `obra.tsv:186`, `lote3_pares.tsv:2–119`, `app/chamados/management/commands/medir_passivo_slot_celula.py:107–118`.

## 05/12 01:51 · sessao 604b5b8a29d2 · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado 1 | proximo: reconciliar o c10 do ID 38431 | onde: lote4_pares.tsv:10  
leis lidas: L-061 (`app/docs/LEIS.md:95`), L-073 (`app/docs/LEIS.md:100`), L-099 (`app/docs/LEIS.md:122`), L-090 (`app/docs/LEIS.md:123`).

**Lote 4: 56 IDs.** Atribuição: **24 `obra`** por mudança intencional, **31 `base`**, **0 `dado`** e **1 `[nao verificado]`**. Os 56 pares reproduzem os trios das fotos e têm os três digests iguais entre base e obra. O `38431` tem divergência com o c10 citado no anexo. `lote4_pares.tsv:2–113` · `base.tsv:182–237` · `obra.tsv:182–237` · `diff_passivo_limpo.txt:723–726` (citado no anexo).

### Atribuição por ID

O trio é `(veredito, ramo, testemunha)`, com `—` para testemunha vazia. Em **Fotos**, o número é a linha nos dois anexos, `base.tsv` e `obra.tsv`. Em **Digests**, a ordem é `apuraveis_sha256 / dna_sha256 / insumos_sha256`. `lote4_pares.tsv:1` · `base.tsv:1` · `obra.tsv:1`.

| ID | Trio base | Trio obra | Base → obra | Fotos | Digests | Resultado | Campo decisivo |
|---|---|---|---|---|---|---|---|
| 38151 | nao, slot_sem_lastro, — | sim, destino_encerrado, 27106 | nao → sim | s (182) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:2–3` |
| 38161 | nao, slot_sem_lastro, — | sim, destino_encerrado, 26987 | nao → sim | s (183) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:4–5` |
| 38291 | sim, slot_vinculada, 118656 | nao, slot_sem_lastro, — | sim → nao | s (184) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:20 fora da janela centrada em 12:00, `lote4_pares.tsv:6–7` |
| 38430 | sim, slot_vinculada, 120562 | nao, slot_sem_lastro, — | sim → nao | s (185) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 17:00 fora da janela centrada em 13:00, `lote4_pares.tsv:8–9` |
| 38431 | sim, slot_vinculada, 119701 | nao, sem_lastro, — | sim → nao | s (186) | s/s/s | [nao verificado] | `pergunta.slot_motivo` e `pergunta.engolidos`, `lote4_pares.tsv:10–11`. c10 `sim → sim`, `diff_passivo_limpo.txt:723–726` (citado no anexo) |
| 38829 | sim, slot_vinculada, 119678 | nao, slot_sem_lastro, — | sim → nao | s (187) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:00 fora da janela centrada em 13:30, `lote4_pares.tsv:12–13` |
| 38875 | nao, slot_sem_lastro, — | sim, destino_encerrado, 27620 | nao → sim | s (188) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:14–15` |
| 38967 | nao, slot_sem_lastro, — | sim, lampada_espelho, 122698 | nao → sim | s (189) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: S em `2026-10-01T16:00`, `lote4_pares.tsv:16–17` |
| 39009 | sim, slot_vinculada, 131020 | nao, slot_sem_lastro, — | sim → nao | s (190) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:00 antes do início às 13:02, `lote4_pares.tsv:18–19` |
| 39571 | sim, slot_vinculada, 118659 | nao, slot_sem_lastro, — | sim → nao | s (191) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 10:00 antes do início às 10:08, `lote4_pares.tsv:20–21` |
| 39772 | sim, slot_vinculada, 120612 | nao, sem_lastro, — | sim → nao | s (192) | s/s/s | obra | `pergunta.plantio_linha=712`, `tipo_divergiu=true`, hora 02:00, `lote4_pares.tsv:22–23` |
| 40000 | nao, slot_sem_lastro, — | sim, slot_vinculada, 119741 | nao → sim | s (193) | s/s/s | base | `vinculadas` e `pergunta.janelas`: E às 07:00 entra na janela da obra, `lote4_pares.tsv:24–25` |
| 40151 | sim, slot_vinculada, 119983 | nao, slot_sem_lastro, — | sim → nao | s (194) | s/s/s | obra | `pergunta.janelas`: S das 11:05 fora, E das 11:37 dentro, `primeira_do_juiz=null`, `lote4_pares.tsv:26–27` |
| 40199 | nao, slot_sem_lastro, — | sim, destino_encerrado, 28753 | nao → sim | s (195) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:28–29` |
| 40200 | nao, slot_sem_lastro, — | sim, lampada_espelho, 133011 | nao → sim | s (196) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: E em `2026-10-05T14:20`, `lote4_pares.tsv:30–31` |
| 40233 | sim, slot_vinculada, 130960 | nao, slot_sem_lastro, — | sim → nao | s (197) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 fora da janela centrada em 12:30, `lote4_pares.tsv:32–33` |
| 40435 | sim, slot_vinculada, 125669 | nao, slot_sem_lastro, — | sim → nao | s (198) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:12 antes do início às 12:20, `lote4_pares.tsv:34–35` |
| 40726 | nao, slot_sem_lastro, — | sim, destino_encerrado, 29032 | nao → sim | s (199) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:36–37` |
| 41013 | nao, slot_sem_lastro, — | sim, destino_encerrado, 29255 | nao → sim | s (200) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:38–39` |
| 41355 | sim, slot, 125643 | nao, slot_sem_lastro, — | sim → nao | s (201) | s/s/s | obra | `batidas_ramo` e `pergunta.janelas`: S às 13:20 fora da janela centrada em 12:00, `lote4_pares.tsv:40–41` |
| 42486 | nao, slot_sem_lastro, — | sim, lampada_espelho, 131230 | nao → sim | s (202) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: S em `2026-10-11T16:00`, `lote4_pares.tsv:42–43` |
| 42487 | sim, slot_vinculada, 131231 | nao, slot_sem_lastro, — | sim → nao | s (203) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 17:00 fora da janela centrada em 13:00, `lote4_pares.tsv:44–45` |
| 42502 | nao, slot_sem_lastro, — | sim, destino_encerrado, 30483 | nao → sim | s (204) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:46–47` |
| 42634 | sim, slot_vinculada, 130959 | nao, slot_sem_lastro, — | sim → nao | s (205) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 antes do início às 12:09, `lote4_pares.tsv:48–49` |
| 42772 | sim, slot_vinculada, 125649 | nao, sem_lastro, — | sim → nao | s (206) | s/s/s | obra | `pergunta.plantio_linha=712`, `tipo_divergiu=true`, hora 12:40, `lote4_pares.tsv:50–51` |
| 43443 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31057 | nao → sim | s (207) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:52–53` |
| 43581 | sim, slot_vinculada, 127905 | nao, slot_sem_lastro, — | sim → nao | s (208) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 fora da janela centrada em 11:00, `lote4_pares.tsv:54–55` |
| 43630 | nao, slot_sem_lastro, — | sim, destino_encerrado, 30888 | nao → sim | s (209) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:56–57` |
| 43843 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31361 | nao → sim | s (210) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:58–59` |
| 43879 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31119 | nao → sim | s (211) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:60–61` |
| 43880 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31119 | nao → sim | s (212) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:62–63` |
| 44046 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31165 | nao → sim | s (213) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:64–65` |
| 44366 | sim, slot_vinculada, 130957 | nao, slot_sem_lastro, — | sim → nao | s (214) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 fora da janela centrada em 12:30, `lote4_pares.tsv:66–67` |
| 44430 | sim, slot_vinculada, 131240 | nao, slot_sem_lastro, — | sim → nao | s (215) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:20 fora da janela centrada em 12:00, `lote4_pares.tsv:68–69` |
| 44662 | sim, slot_vinculada, 131944 | nao, slot_sem_lastro, — | sim → nao | s (216) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 10:00 fora da janela centrada em 10:30, `lote4_pares.tsv:70–71` |
| 44757 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31872 | nao → sim | s (217) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:72–73` |
| 44758 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31872 | nao → sim | s (218) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:74–75` |
| 45046 | nao, slot_sem_lastro, — | sim, lampada_espelho, 131895 | nao → sim | s (219) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: E em `2026-10-17T15:00`, `lote4_pares.tsv:76–77` |
| 45200 | sim, slot_vinculada, 138844 | nao, slot_sem_lastro, — | sim → nao | s (220) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:20 fora da janela centrada em 12:00, `lote4_pares.tsv:78–79` |
| 45221 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31986 | nao → sim | s (221) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:80–81` |
| 45222 | nao, slot_sem_lastro, — | sim, destino_encerrado, 31986 | nao → sim | s (222) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:82–83` |
| 45225 | sim, slot_vinculada, 135114 | nao, slot_sem_lastro, — | sim → nao | s (223) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 fora da janela centrada em 11:00, `lote4_pares.tsv:84–85` |
| 45601 | nao, slot_sem_lastro, — | sim, destino_encerrado, 32279 | nao → sim | s (224) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:86–87` |
| 45738 | sim, slot_vinculada, 138772 | nao, sem_lastro, — | sim → nao | s (225) | s/s/s | base | `vinculadas.tipo=S`, `pergunta.marcos_espelho[].tipo_cobrado=E`, `lote4_pares.tsv:88–89` |
| 45819 | nao, slot_sem_lastro, — | sim, destino_encerrado, 32780 | nao → sim | s (226) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:90–91` |
| 45884 | nao, slot_sem_lastro, — | sim, destino_encerrado, 32521 | nao → sim | s (227) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:92–93` |
| 45885 | nao, slot_sem_lastro, — | sim, destino_encerrado, 32521 | nao → sim | s (228) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:94–95` |
| 45991 | nao, slot_sem_lastro, — | sim, destino_encerrado, 32535 | nao → sim | s (229) | s/s/s | base | `destino` e `pergunta.slot_motivo`, `lote4_pares.tsv:96–97` |
| 45999 | sim, slot_vinculada, 133012 | nao, slot_sem_lastro, — | sim → nao | s (230) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:20 fora da janela centrada em 12:00, `lote4_pares.tsv:98–99` |
| 46025 | sim, slot_vinculada, 135110 | nao, slot_sem_lastro, — | sim → nao | s (231) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 12:00 fora da janela centrada em 11:00, `lote4_pares.tsv:100–101` |
| 46434 | nao, slot_sem_lastro, — | sim, lampada_espelho, 153122 | nao → sim | s (232) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: S em `2026-10-20T16:00`, `lote4_pares.tsv:102–103` |
| 46435 | sim, slot_vinculada, 153124 | nao, slot_sem_lastro, — | sim → nao | s (233) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 17:00 fora da janela centrada em 13:00, `lote4_pares.tsv:104–105` |
| 46753 | nao, slot_sem_lastro, — | sim, slot_vinculada, 153225 | nao → sim | s (234) | s/s/s | base | `vinculadas` e `pergunta.janelas`: E às 07:00 entra na janela da obra, `lote4_pares.tsv:106–107` |
| 47144 | sim, slot_vinculada, 139813 | nao, slot_sem_lastro, — | sim → nao | s (235) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 13:00 fora da janela centrada em 13:30, `lote4_pares.tsv:108–109` |
| 48752 | sim, slot_vinculada, 141676 | nao, slot_sem_lastro, — | sim → nao | s (236) | s/s/s | obra | `pergunta.janelas` e `vinculadas`: 14:00 depois do fim às 13:50, `lote4_pares.tsv:110–111` |
| 49126 | nao, slot_sem_lastro, — | sim, lampada_espelho, 144710 | nao → sim | s (237) | s/s/s | base | `pergunta.marcos_espelho` e `vinculadas`: E em `2026-10-23T01:00` (D+1), `lote4_pares.tsv:112–113` |

### Contagem por classe e resultado

| Ramo base → ramo obra | obra | base | dado | [nao verificado] | Total |
|---|---:|---:|---:|---:|---:|
| `slot_sem_lastro → destino_encerrado` | 0 | 22 | 0 | 0 | 22 |
| `slot_sem_lastro → lampada_espelho` | 0 | 6 | 0 | 0 | 6 |
| `slot_sem_lastro → slot_vinculada` | 0 | 2 | 0 | 0 | 2 |
| `slot_vinculada → slot_sem_lastro` | 21 | 0 | 0 | 0 | 21 |
| `slot_vinculada → sem_lastro` | 2 | 1 | 0 | 1 | 4 |
| `slot → slot_sem_lastro` | 1 | 0 | 0 | 0 | 1 |
| **Total** | **24** | **31** | **0** | **1** | **56** |

São **30 `nao → sim`** e **26 `sim → nao`**. A comparação usa os registros materiais das janelas além dos digests. `lote4_pares.tsv:2–113` · `app/chamados/juizes.py:240–286`.

### Conferência material das atribuições `base`

- **22 destinos encerrados.** O PK aceito coincide com o destino da pergunta nos dois lados. O colaborador, o dia do fato e o motivo atendido conferem. Os destinos são `batida_ausente`, têm status `resolvido` ou `fechado`, carimbo anterior ao corte e dia anterior a `2026-10-20`, início da janela viva da sonda. A base ficou no ramo de slot sem lastro e a obra chegou ao destino por `PLANTIO_SEM_TS`. Nas janelas brutas de `42502`, `43443` e `43843` havia batida de tipo diferente do slot legado, com `primeira_do_juiz=null`. Em `43843`, a vinculada das 07:00 também estava fora da janela legada. `lote4_pares.tsv:2–113` (22 linhas de atribuição na tabela, com as exceções em `46–47`, `52–53` e `58–59`) · `app/chamados/models.py:4074–4082` · `app/chamados/catalogo/motor.py:30` · `app/chamados/juizes.py:864–892`.
- **Seis lâmpadas.** Em cada caso, a célula corresponde ao colaborador e ao dia do turno, e o marco cobrado tem luz acesa, tipo real igual ao cobrado e vinculada viva da própria pergunta no mesmo minuto civil, anterior ao corte. A vinculada estava fora das janelas legadas D e D+1. Em `49126`, a luz e a vinculada são de 01:00 em D+1, após o fim da janela legada às 00:20. `lote4_pares.tsv:16–17,30–31,42–43,76–77,102–103,112–113` · `app/ponto/juiz_batida.py:231–252` · `app/chamados/juizes.py:846–863,1029–1078`.
- **Dois vínculos recuperados.** Em `40000` e `46753`, a batida E das 07:00 tem o colaborador correto, vínculo com o próprio ID e `retratada_em=null`. A obra passou pelo derivador até `plantio_linha=725` e encontrou a batida na janela D de 06:40 a 07:20. As janelas legadas, centradas em 12:00 e 14:30, respectivamente, deixavam a mesma batida de fora. `lote4_pares.tsv:24–25,106–107` · `app/chamados/services/materializacao.py:660–677,702–725` · `app/chamados/juizes.py:255–286,831–842`.
- **45738.** A base aceitou a vinculada viva `138772` pela janela de 12:00, mas ela é S e o fato cobrado é a volta do intervalo, E. A obra registrou `PLANTIO_SEM_TS`, lâmpada apagada, destino ausente e trilha vazia. `lote4_pares.tsv:88–89` · `app/chamados/juizes.py:255–286,846–893,1021–1026`.

### Cortes aplicáveis aos 24 resultados `obra`

| IDs | Corte documentado e incidência |
|---|---|
| `38291`, `38430`, `38829`, `39009`, `39571`, `40151`, `40233`, `40435`, `42487`, `42634`, `43581`, `44366`, `44430`, `44662`, `45200`, `45225`, `45999`, `46025`, `46435`, `47144`, `48752` | **Mudança intencional.** Com célula e resposta vigente, o derivador usa a hora declarada. O juiz testa a vinculada em D e D+1 e reserva a lâmpada e o destino ao caminho sem slot derivável. Em cada par, a vinculada viva do tipo cobrado era a primeira exibida na janela da base e fica fora das duas janelas da obra. A lâmpada continua mostrando o minuto antigo. A janela bruta da obra está vazia, salvo em `40151`, cuja batida bruta é E e o slot cobra S. A incidência individual está em `pergunta.janelas` e `vinculadas` nas linhas da tabela. `app/chamados/services/materializacao.py:702–725` · `app/chamados/juizes.py:419–433,255–286,839–847,908–912` · `lote4_pares.tsv:26–27`. |
| `41355` | **Mudança intencional pelo mesmo corte da hora vigente.** A batida `125643` é S, viva, do mesmo colaborador e primeira da janela base. O vínculo dela é com outra pergunta, admissível no ramo `slot`. Na obra, fica fora da janela de 11:40 a 12:20 e a lista bruta está vazia. `lote4_pares.tsv:40–41` · `app/chamados/services/materializacao.py:702–725` · `app/chamados/juizes.py:240–252,908–912`. |
| `39772`, `42772` | **Mudança intencional pelo veto de marco oposto.** `tipo_divergiu=true` e `plantio_linha=712` identificam a saída explícita do derivador. A base tinha vinculada S viva no marco fixo, às 22:00 e às 17:00, respectivamente. A obra recebeu 02:00 e 12:40 e ficou com `PLANTIO_SEM_TS`, lâmpada apagada, destino aberto e trilha vazia. O contador `engolidos=1` é compatível com o registro da própria divergência de tipo, e a linha 712 identifica o retorno do derivador. `lote4_pares.tsv:22–23,50–51` · `app/chamados/services/materializacao.py:598–606,702–712` · `app/chamados/juizes.py:429–432,846–893`. |

**Regressões comprovadas: 0.** A classificação de mudança intencional refere-se à regra de **leitura do juiz** documentada nos trechos acima. O aval `DECLARADO-X-GRAVADO` registra a regra para frente e trata o passivo em separado. A aplicação de eventual correção gravada a esses IDs fica `[nao verificado]`. `lote4_pares.tsv:2–113` · `app/chamados/juizes.py:419–433,746–752` · `app/docs/PROMPTS.md:2175` · `app/docs/CORTES.md:654`.

### Direção das fotos e histórico c10

**Nenhum ID diverge entre sonda e fotos.** O `38431` é a divergência histórica identificada: **sonda e fotos `sim → nao`**, **c10 `sim → sim`** conforme o anexo. Na sonda, `119701` é S, viva, vinculada à própria pergunta e está em D às 16:00, dentro dos 15:40–16:20 da base. A obra mostra hora-fonte 12:00, `tipo_divergiu=true`, `plantio_linha=712`, `PLANTIO_SEM_TS`, janelas vazias, lâmpada apagada, destino `em_analise` e trilha vazia. O caminho histórico c10 chama o juiz sem `agora` explícito. A causa da divergência histórica e a atribuição do ID ficam **`[nao verificado]`**. `lote4_pares.tsv:10–11` · `base.tsv:186` · `obra.tsv:186` · `diff_passivo_limpo.txt:723–726` (citado no anexo) · `app/chamados/management/commands/medir_passivo_slot_celula.py:107–118`.

## 05/12 01:51 · sessao b9a1de0741ea · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado 2 | proximo: aplicar a regra ao lote 2 | onde: lote1_pares.tsv:16–17,126–127  
leis lidas: L-099 (`app/docs/LEIS.md:122`), DECLARADO-X-GRAVADO (`app/chamados/services/materializacao.py:702–725`), F5 CONTRATO-V2 item 5 e HX-FALLBACK-TETO-JANELA (`app/chamados/juizes.py:874–893`).

## Atribuição por ID

Os trios estão na ordem **veredito, ramo, testemunha**. `—` indica testemunha vazia. A coluna **Fotos** compara os dois trios completos e indica a linha comum dos anexos `base.tsv` e `obra.tsv`. Os três `s` da coluna **Digests** correspondem, na ordem, a `apuraveis_sha256`, `dna_sha256` e `insumos_sha256`. A conferência usa o corte comum `2026-12-05T04:17:07.035516+00:00`. `base.tsv:2–64`, `obra.tsv:2–64`, `lote1_pares.tsv:1–127`.

| ID | Trio base | Trio obra | Base → obra | Fotos | Digests | Resultado | Campo decisivo |
|---:|---|---|---|---|---|---|---|
| 2667 | nao, slot_sem_lastro, — | sim, destino_encerrado, 5131 | nao → sim | s (2) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:2–3` |
| 2750 | sim, slot, 60688 | nao, slot_sem_lastro, — | sim → nao | s (3) | s/s/s | obra | `pergunta.janelas`: 15:30 fora de 14:40–15:20. `lote1_pares.tsv:4–5` |
| 2900 | sim, slot, 60670 | nao, slot_sem_lastro, — | sim → nao | s (4) | s/s/s | obra | `pergunta.janelas`: 14:00 fora de 12:00–12:40. `lote1_pares.tsv:6–7` |
| 3499 | nao, slot_sem_lastro, — | sim, destino_encerrado, 7690 | nao → sim | s (5) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:8–9` |
| 3828 | nao, slot_sem_lastro, — | sim, destino_encerrado, 8615 | nao → sim | s (6) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:10–11` |
| 3964 | nao, slot_sem_lastro, — | sim, destino_encerrado, 8882 | nao → sim | s (7) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:12–13` |
| 4064 | nao, slot_sem_lastro, — | sim, destino_encerrado, 9003 | nao → sim | s (8) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:14–15` |
| 4518 | sim, plantio_sem_slot_existencia, 61980 | nao, sem_lastro, — | sim → nao | s (9) | s/s/s | base | `vinculadas` e `pergunta.marcos_espelho`: 07:00 e luz às 05:01 no mesmo dia civil. Destino e trilha vazios. `lote1_pares.tsv:16–17` |
| 4618 | sim, slot, 69909 | nao, slot_sem_lastro, — | sim → nao | s (10) | s/s/s | obra | `pergunta.janelas`: 23:00 fora de 23:30–00:10. `lote1_pares.tsv:18–19` |
| 4634 | sim, slot, 66685 | nao, slot_sem_lastro, — | sim → nao | s (11) | s/s/s | obra | `pergunta.janelas`: 22:00 fora de 09:03–09:43. `lote1_pares.tsv:20–21` |
| 4635 | sim, slot, 64862 | nao, slot_sem_lastro, — | sim → nao | s (12) | s/s/s | obra | `pergunta.janelas`: 22:00 fora de 08:50–09:30. `lote1_pares.tsv:22–23` |
| 4637 | sim, slot, 69002 | nao, slot_sem_lastro, — | sim → nao | s (13) | s/s/s | obra | `pergunta.janelas`: 14:00 fora de 12:40–13:20. `lote1_pares.tsv:24–25` |
| 4755 | sim, slot, 69021 | nao, slot_sem_lastro, — | sim → nao | s (14) | s/s/s | obra | `pergunta.janelas`: em D+1, 02:00 fora de 00:38–01:18. `lote1_pares.tsv:26–27` |
| 4898 | sim, slot, 69047 | nao, slot_sem_lastro, — | sim → nao | s (15) | s/s/s | obra | `pergunta.janelas`: 13:00 fora de 11:05–11:45. `lote1_pares.tsv:28–29` |
| 4939 | nao, slot_sem_lastro, — | sim, destino_encerrado, 7103 | nao → sim | s (16) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:30–31` |
| 4995 | sim, slot, 85650 | nao, slot_sem_lastro, — | sim → nao | s (17) | s/s/s | obra | `pergunta.janelas`: 13:00 fora de 13:40–14:20. `lote1_pares.tsv:32–33` |
| 6034 | sim, slot, 65103 | nao, slot_sem_lastro, — | sim → nao | s (18) | s/s/s | obra | `pergunta.janelas`: 14:00 fora de 01:40–02:20. `lote1_pares.tsv:34–35` |
| 6258 | sim, slot, 74990 | nao, slot_sem_lastro, — | sim → nao | s (19) | s/s/s | obra | `pergunta.janelas`: 17:00 fora de 14:49–15:29. `lote1_pares.tsv:36–37` |
| 6369 | nao, slot_sem_lastro, — | sim, destino_encerrado, 10891 | nao → sim | s (20) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:38–39` |
| 6373 | nao, slot_sem_lastro, — | sim, destino_encerrado, 11548 | nao → sim | s (21) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:40–41` |
| 7009 | nao, slot_sem_lastro, — | sim, destino_encerrado, 11740 | nao → sim | s (22) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:42–43` |
| 7747 | sim, slot, 86077 | nao, slot_sem_lastro, — | sim → nao | s (23) | s/s/s | obra | `pergunta.janelas`: 13:20 fora de 11:40–12:20. `lote1_pares.tsv:44–45` |
| 8746 | sim, slot, 69910 | nao, slot_sem_lastro, — | sim → nao | s (24) | s/s/s | obra | `pergunta.janelas`: 23:00 fora de 23:21–00:01. `lote1_pares.tsv:46–47` |
| 8973 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14039 | nao → sim | s (25) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:48–49` |
| 9310 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14039 | nao → sim | s (26) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:50–51` |
| 9716 | nao, slot_sem_lastro, — | sim, destino_encerrado, 9957 | nao → sim | s (27) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:52–53` |
| 9886 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14039 | nao → sim | s (28) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:54–55` |
| 10208 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15234 | nao → sim | s (29) | s/s/s | obra | `pergunta.tipo_divergiu=true`, `plantio_linha=712` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:56–57` |
| 10995 | sim, slot, 78739 | nao, slot_sem_lastro, — | sim → nao | s (30) | s/s/s | obra | `pergunta.janelas`: 13:00 fora de 13:44–14:24. `lote1_pares.tsv:58–59` |
| 11067 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14821 | nao → sim | s (31) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:60–61` |
| 11263 | sim, slot, 88723 | nao, slot_sem_lastro, — | sim → nao | s (32) | s/s/s | obra | `pergunta.janelas`: 15:00 fora de 00:40–01:20. `lote1_pares.tsv:62–63` |
| 11732 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15349 | nao → sim | s (33) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:64–65` |
| 11770 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15265 | nao → sim | s (34) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:66–67` |
| 11983 | nao, slot_sem_lastro, — | sim, destino_encerrado, 12171 | nao → sim | s (35) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:68–69` |
| 11988 | nao, slot_sem_lastro, — | sim, destino_encerrado, 11547 | nao → sim | s (36) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:70–71` |
| 12007 | nao, slot_sem_lastro, — | sim, destino_encerrado, 10862 | nao → sim | s (37) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:72–73` |
| 12013 | nao, slot_sem_lastro, — | sim, destino_encerrado, 10094 | nao → sim | s (38) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:74–75` |
| 12037 | nao, slot_sem_lastro, — | sim, destino_encerrado, 9223 | nao → sim | s (39) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:76–77` |
| 12043 | nao, slot_sem_lastro, — | sim, destino_encerrado, 8664 | nao → sim | s (40) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:78–79` |
| 12051 | nao, slot_sem_lastro, — | sim, destino_encerrado, 8393 | nao → sim | s (41) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:80–81` |
| 12054 | nao, slot_sem_lastro, — | sim, destino_encerrado, 7837 | nao → sim | s (42) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:82–83` |
| 12067 | nao, slot_sem_lastro, — | sim, destino_encerrado, 7480 | nao → sim | s (43) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:84–85` |
| 12081 | nao, slot_sem_lastro, — | sim, destino_encerrado, 6219 | nao → sim | s (44) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:86–87` |
| 12088 | nao, slot_sem_lastro, — | sim, destino_encerrado, 5445 | nao → sim | s (45) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:88–89` |
| 12092 | nao, slot_sem_lastro, — | sim, destino_encerrado, 5036 | nao → sim | s (46) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:90–91` |
| 12300 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14238 | nao → sim | s (47) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:92–93` |
| 12426 | nao, slot_sem_lastro, — | sim, destino_encerrado, 18332 | nao → sim | s (48) | s/s/s | obra | `pergunta.tipo_divergiu=true`, `plantio_linha=712` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:94–95` |
| 12465 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14630 | nao → sim | s (49) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:96–97` |
| 12608 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15234 | nao → sim | s (50) | s/s/s | obra | `pergunta.tipo_divergiu=true`, `plantio_linha=712` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:98–99` |
| 13029 | nao, slot_sem_lastro, — | sim, destino_encerrado, 7064 | nao → sim | s (51) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:100–101` |
| 13036 | nao, slot_sem_lastro, — | sim, destino_encerrado, 9512 | nao → sim | s (52) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:102–103` |
| 13040 | nao, slot_sem_lastro, — | sim, destino_encerrado, 10061 | nao → sim | s (53) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:104–105` |
| 13044 | nao, slot_sem_lastro, — | sim, destino_encerrado, 11421 | nao → sim | s (54) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:106–107` |
| 13048 | nao, slot_sem_lastro, — | sim, destino_encerrado, 13584 | nao → sim | s (55) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:108–109` |
| 13295 | nao, slot_sem_lastro, — | sim, destino_encerrado, 14039 | nao → sim | s (56) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:110–111` |
| 13319 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15469 | nao → sim | s (57) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:112–113` |
| 14548 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15739 | nao → sim | s (58) | s/s/s | obra | `pergunta.tipo_divergiu=true`, `plantio_linha=712` e `destino` resolvido, fora da janela viva. `lote1_pares.tsv:114–115` |
| 14756 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15774 | nao → sim | s (59) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:116–117` |
| 14897 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15374 | nao → sim | s (60) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:118–119` |
| 14901 | nao, slot_sem_lastro, — | sim, destino_encerrado, 15909 | nao → sim | s (61) | s/s/s | obra | `pergunta.slot_motivo` e `destino` fechado, fora da janela viva. `lote1_pares.tsv:120–121` |
| 15233 | nao, slot_sem_lastro, — | sim, destino_encerrado, 16106 | nao → sim | s (62) | s/s/s | obra | `pergunta.slot_motivo` e `destino` resolvido, tipo `turno_aberto`, fora da janela viva. `lote1_pares.tsv:122–123` |
| 15450 | sim, slot_vinculada, 100122 | nao, slot_sem_lastro, — | sim → nao | s (63) | s/s/s | obra | `vinculadas` e `pergunta.janelas`: 13:20 em D na base, fora de D e D+1 na obra. `lote1_pares.tsv:124–125` |
| 15542 | sim, slot, 78873 | nao, sem_lastro, — | sim → nao | s (64) | s/s/s | base | `batidas_ramo.tipo=E`, `marcos_espelho.tipo_cobrado=S`, `destino.status=em_analise` e `trilha=[]`. `lote1_pares.tsv:126–127` |

## Contagem

| Ramo base → ramo obra | obra | base | dado | [nao verificado] | Total |
|---|---:|---:|---:|---:|---:|
| `slot_sem_lastro` → `destino_encerrado` | 45 | 0 | 0 | 0 | 45 |
| `slot` → `slot_sem_lastro` | 15 | 0 | 0 | 0 | 15 |
| `slot_vinculada` → `slot_sem_lastro` | 1 | 0 | 0 | 0 | 1 |
| `plantio_sem_slot_existencia` → `sem_lastro` | 0 | 1 | 0 | 0 | 1 |
| `slot` → `sem_lastro` | 0 | 1 | 0 | 0 | 1 |
| **Total** | **61** | **2** | **0** | **0** | **63** |

O contador fecha em **63 IDs distintos**, com 45 `nao → sim` e 18 `sim → nao`. `lote1_pares.tsv:2–127`.

## Cortes aplicáveis aos 61 casos `obra`

- **15 casos `slot → slot_sem_lastro`.** O corte DECLARADO-X-GRAVADO usa a hora da resposta vigente para pergunta de intervalo vinculada à célula. Em cada par, a primeira batida lida na base era do colaborador, do tipo cobrado, viva e dentro da janela antiga. Na obra, a hora da resposta desloca a janela, a batida cai fora e a lista bruta da nova janela e a trilha vêm vazias. Em **4755**, o vínculo com outra pergunta é compatível com a consulta de `slot`, que filtra colaborador, tipo e instante. `app/docs/PROMPTS.md:2175`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:240–252,419–433,908–912`, `lote1_pares.tsv:4–7,18–29,32–37,44–47,58–59,62–63`.
- **15450, `slot_vinculada → slot_sem_lastro`.** A batida `100122` é viva, vinculada à própria pergunta e do tipo `S`. Entra na janela D da base, centrada em 13:20. Na obra, o slot centrado em 12:00 exclui a batida nas janelas D e D+1. A lâmpada coincide com a vinculada às 13:20, mas o juiz consulta essa prova quando falta slot. A janela bruta da obra e a trilha vêm vazias. `lote1_pares.tsv:124–125`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:255–286,837–863,908–912`.
- **45 casos `slot_sem_lastro → destino_encerrado`.** A guarda de tipo ou divergência do DECLARADO-X-GRAVADO retorna em `plantio_linha=712`, e o juiz passa de `SLOT` na base a `PLANTIO_SEM_TS` na obra. A primeira batida admissível no slot da base é vazia. Na obra, o F5 CONTRATO-V2 item 5 admite o destino do mesmo colaborador e dia, que atende ao motivo, tem status `resolvido` ou `fechado`, carimbo anterior ao corte e `janela_viva.dentro=false`. O destino `turno_aberto` de **15233** atende aos motivos de intervalo do mesmo dia pelo mapa do juiz. `app/chamados/services/materializacao.py:686–712`, `app/chamados/juizes.py:427–433,874–893,2407–2418`, `app/chamados/models.py:4396–4433`, `lote1_pares.tsv:2–3,8–15,30–31,38–43,48–57,60–61,64–123`.
- **10208, 12426, 12608 e 14548** têm `engolidos=1` e `tipo_divergiu=true` em ambos os lados. O código registra a própria divergência de tipo nesse contador, e a linha 712 confirma a recusa na obra. A prova pelo destino fecha com os campos do TSV. A chave da operação contada na base fica **[nao verificado]**, pois o anexo traz apenas o total. `app/chamados/services/materializacao.py:598–606,707–712`, `app/core/observ.py:73–77`, `lote1_pares.tsv:56–57,94–95,98–99,114–115`.

## Erros da base

- **4518.** A base aceitou a existência de `61980`. É a única vinculada listada, viva, do mesmo colaborador e do tipo `S`, mas em `2026-08-04T07:00`. Para o marco `hf` do turno de 03/08, a luz é `2026-08-04T05:01`. Falta a testemunha no mesmo minuto civil. Na obra, o slot está ausente, o destino é nulo e a trilha está vazia. `lote1_pares.tsv:16–17`, `app/chamados/juizes.py:846–863,880–893`.
- **15542.** A base aceitou `78873`, viva e dentro da janela que ela calculou, com tipo `E`. O fato é `intervalo_saida`, cujo marco `hii` cobra `S`. A obra fica sem slot, a lâmpada tem `tipo_real=E`, as vinculadas e a trilha estão vazias e o destino está `em_analise`. `lote1_pares.tsv:126–127`, `app/chamados/juizes.py:846–893,1021–1026`.

## Regressões e divergências das fotos

- **Regressões demonstradas: 0.** Os 61 casos `obra` têm corte aplicável ao par, conforme os campos citados na tabela. `lote1_pares.tsv:2–127`, `app/chamados/services/materializacao.py:702–725`, `app/chamados/juizes.py:837–893,908–912`.
- **Divergências das fotos: 0.** Os 63 pares repetem os dois trios das fotos. A direção individual no c10 fica **[nao verificado]** para este lote: o único caso com direção c10 explicitada no anexo é **38431**, fora destes 63 IDs. A contagem de atribuição vale para as trocas reproduzidas no corte comum da sonda. `base.tsv:2–64,186`, `obra.tsv:2–64,186`, `lote1_pares.tsv:2–127`, `regra_atribuicao.md:26`.

## 05/12 01:50 · sessao b2d86b474072 · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado 23 | proximo: consolidar os cinco lotes | onde: lote5_pares.tsv:2–71  
leis lidas: L-061 e L-099 (app/docs/LEIS.md:95,122), LEI-DO-MIOLO-CEDE-A-LAMPADA (app/docs/CORTES.md:423)

**35 IDs conferidos.** Resultado da sonda pareada: **23 `obra`**, todos com corte documentado, **12 `base`**, **0 `dado`**, **0 `[nao verificado]`**. Os dois trios coincidem com as fotos em todos os pares. (lote5_pares.tsv:2–71, base.tsv:238–272, obra.tsv:238–272)

### Atribuição por ID

Cada trio está na ordem `veredito / ramo / testemunha`. `∅` indica testemunha vazia. A coluna **Fotos** indica se ambos os trios conferem e dá a linha comum em `base.tsv` e `obra.tsv`. Os digests estão na ordem `apuraveis_sha256 / dna_sha256 / insumos_sha256`. (lote5_pares.tsv:1–71, base.tsv:238–272, obra.tsv:238–272)

| ID | Trio base | Trio obra | Direção | Fotos | Digests iguais? | Resultado | Campo decisivo |
|---:|---|---|---|---|---|---|---|
| 50079 | sim / slot_vinculada / 137515 | nao / slot_sem_lastro / ∅ | sim → nao | s · 238 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 14:00, centro 14:00 → 13:00. `lote5_pares.tsv:2–3` |
| 50080 | sim / slot / 137515 | nao / sem_lastro / ∅ | sim → nao | s · 239 | s/s/s | base | `batidas_ramo.tipo`: S na primeira batida da janela; `marcos_espelho` cobra volta E, sem vinculada no minuto. `lote5_pares.tsv:4–5` |
| 50663 | sim / slot_vinculada / 163710 | nao / slot_sem_lastro / ∅ | sim → nao | s · 240 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 01:00 em D+1, centro 01:00 → 02:06. `lote5_pares.tsv:6–7` |
| 50756 | sim / slot_vinculada / 139815 | nao / slot_sem_lastro / ∅ | sim → nao | s · 241 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 13:30. `lote5_pares.tsv:8–9` |
| 50801 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 164708 | nao → sim | s · 242 | s/s/s | base | `pergunta.marcos_espelho`: `hfi` E em 27/10 15:00; janela base terminava às 12:47. `lote5_pares.tsv:10–11` |
| 51086 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 140609 | nao → sim | s · 243 | s/s/s | base | `pergunta.marcos_espelho`: `hii` S em 28/10 13:00; janela base começava às 14:40. `lote5_pares.tsv:12–13` |
| 51892 | sim / slot_vinculada / 144692 | nao / slot_sem_lastro / ∅ | sim → nao | s · 244 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 12:00, centro 12:00 → 11:00. `lote5_pares.tsv:14–15` |
| 52239 | sim / slot_vinculada / 151777 | nao / slot_sem_lastro / ∅ | sim → nao | s · 245 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 13:30; `hfi` apagada. `lote5_pares.tsv:16–17` |
| 53174 | sim / slot_vinculada / 151776 | nao / slot_sem_lastro / ∅ | sim → nao | s · 246 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 13:30. `lote5_pares.tsv:18–19` |
| 53446 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 144947 | nao → sim | s · 247 | s/s/s | base | `pergunta.marcos_espelho`: `hfi` E em 28/10 13:00; janela base terminava às 12:20. `lote5_pares.tsv:20–21` |
| 53898 | sim / slot_vinculada / 151779 | nao / slot_sem_lastro / ∅ | sim → nao | s · 248 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 13:30. `lote5_pares.tsv:22–23` |
| 54223 | sim / slot_vinculada / 164824 | nao / slot_sem_lastro / ∅ | sim → nao | s · 249 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 12:00, centro 12:00 → 11:00. `lote5_pares.tsv:24–25` |
| 54583 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 147753 | nao → sim | s · 250 | s/s/s | base | `pergunta.marcos_espelho`: `hii` S em 03/11 12:00; janela base começava às 14:40. `lote5_pares.tsv:26–27` |
| 54584 | sim / slot_vinculada / 147755 | nao / slot_sem_lastro / ∅ | sim → nao | s · 251 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 16:00. `lote5_pares.tsv:28–29` |
| 54789 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 162585 | nao → sim | s · 252 | s/s/s | base | `pergunta.marcos_espelho`: `hii` S em 07/11 02:00, cauda do turno de 06/11; fora das janelas base de 20:40 a 21:20 em D e D+1. `lote5_pares.tsv:30–31` |
| 54797 | sim / slot_vinculada / 162586 | nao / slot_sem_lastro / ∅ | sim → nao | s · 253 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 07/11 03:00, centro 07/11 03:00 → 06/11 22:00, também fora da janela vinculada de D+1 na obra. `lote5_pares.tsv:32–33` |
| 57517 | sim / slot_vinculada / 162571 | nao / sem_lastro / ∅ | sim → nao | s · 254 | s/s/s | obra B | `pergunta.plantio_linha=712`, `tipo_divergiu=true`; a S de 07/11 21:00 difere da luz de 08/11 03:00. `lote5_pares.tsv:34–35` |
| 57990 | sim / slot_vinculada / 163850 | nao / slot_sem_lastro / ∅ | sim → nao | s · 255 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 15:00, centro 15:00 → 12:10. `lote5_pares.tsv:36–37` |
| 58113 | sim / slot_vinculada / 158540 | nao / slot_sem_lastro / ∅ | sim → nao | s · 256 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 20:00, centro 20:00 → 18:00. `lote5_pares.tsv:38–39` |
| 58122 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 158538 | nao → sim | s · 257 | s/s/s | base | `pergunta.marcos_espelho`: `hfi` E em 14/11 21:00; janela base terminava às 19:20. `lote5_pares.tsv:40–41` |
| 58552 | sim / slot_vinculada / 162544 | nao / slot_sem_lastro / ∅ | sim → nao | s · 258 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 01:00 em D+1, centro 01:00 → 02:03. `lote5_pares.tsv:42–43` |
| 58762 | sim / slot_vinculada / 148460 | nao / sem_lastro / ∅ | sim → nao | s · 259 | s/s/s | obra B | `pergunta.plantio_linha=712`, `tipo_divergiu=true`; `hii` acesa com `minuto_luz=null` e `tipo_real=null`. `lote5_pares.tsv:44–45` |
| 59061 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 158520 | nao → sim | s · 260 | s/s/s | base | `pergunta.marcos_espelho`: `hfi` E em 13/11 13:00; janela base terminava às 12:50. `lote5_pares.tsv:46–47` |
| 59063 | sim / slot_vinculada / 158523 | nao / slot_sem_lastro / ∅ | sim → nao | s · 261 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 12:00, centro 12:00 → 11:30. `lote5_pares.tsv:48–49` |
| 59092 | sim / slot_vinculada / 158525 | nao / slot_sem_lastro / ∅ | sim → nao | s · 262 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 12:00, centro 12:00 → 11:30. `lote5_pares.tsv:50–51` |
| 59123 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 158524 | nao → sim | s · 263 | s/s/s | base | `pergunta.marcos_espelho`: `hfi` E em 17/11 13:00; janela base terminava às 12:50. `lote5_pares.tsv:52–53` |
| 59680 | sim / slot_vinculada / 162566 | nao / slot_sem_lastro / ∅ | sim → nao | s · 264 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 01:00 em D+1, centro 01:00 → 02:00. `lote5_pares.tsv:54–55` |
| 60524 | sim / slot_vinculada / 166760 | nao / slot_sem_lastro / ∅ | sim → nao | s · 265 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 20:00, centro 20:00 → 21:00. `lote5_pares.tsv:56–57` |
| 60593 | sim / slot_vinculada / 169824 | nao / slot_sem_lastro / ∅ | sim → nao | s · 266 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: S 01:00 em D+1, centro 01:00 → 01:30. `lote5_pares.tsv:58–59` |
| 60596 | sim / slot_vinculada / 169826 | nao / slot_sem_lastro / ∅ | sim → nao | s · 267 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 02:00 em D+1, centro 02:00 → 02:30. `lote5_pares.tsv:60–61` |
| 60872 | sim / slot / 161322 | nao / sem_lastro / ∅ | sim → nao | s · 268 | s/s/s | base | `batidas_ramo.tipo`: S para volta E; a vinculada E de 18:00 difere da luz de 17:15. `lote5_pares.tsv:62–63` |
| 61136 | nao / slot_sem_lastro / ∅ | sim / lampada_espelho / 165139 | nao → sim | s · 269 | s/s/s | base | `pergunta.marcos_espelho`: `hii` S em 22/11 12:00; janela base começava às 13:17. `lote5_pares.tsv:64–65` |
| 61184 | sim / slot_vinculada / 165140 | nao / slot_sem_lastro / ∅ | sim → nao | s · 270 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 13:00, centro 13:00 → 14:38. `lote5_pares.tsv:66–67` |
| 62031 | sim / slot_vinculada / 170203 | nao / slot_sem_lastro / ∅ | sim → nao | s · 271 | s/s/s | obra A | `pergunta.janelas` e `vinculadas`: E 14:20, centro 14:20 → 15:15. `lote5_pares.tsv:68–69` |
| 63358 | sim / slot_vinculada / 166753 | nao / sem_lastro / ∅ | sim → nao | s · 272 | s/s/s | base | `vinculadas.tipo`: E para saída S; `hii` sem vinculada no minuto, destino aberto e `trilha=[]`. `lote5_pares.tsv:70–71` |

Nos nove `lampada_espelho`, a célula corresponde ao colaborador e ao dia do turno, e o marco listado está aceso com `tipo_real = tipo_cobrado`. Cada vinculada aponta para a própria pergunta, está viva, tem o mesmo tipo e coincide com o minuto civil completo da luz antes do corte. A base tinha janela de slot vazia e a mesma vinculada fora das janelas D e D+1. (lote5_pares.tsv:10–13,20–21,26–27,30–31,40–41,46–47,52–53,64–65, app/chamados/juizes.py:846–863,1029–1078)

Em 50080 e 60872, a única batida da janela base era a `primeira_do_juiz` e tinha tipo S. Em 63358, a única vinculada era E e o filtro de vínculo aceitava pelo timestamp. O fato cobrado era, respectivamente, volta E, volta E e saída S. Na obra, os três pares têm `PLANTIO_SEM_TS`, sem vinculada que case com a luz, sem destino admissível e com `trilha=[]`. (lote5_pares.tsv:4–5,62–63,70–71, app/chamados/juizes.py:255–286,846–893,1021–1026)

### Contagem por classe de troca

| Ramo base → ramo obra | obra | base | dado | [nao verificado] | Total | Referência |
|---|---:|---:|---:|---:|---:|---|
| `slot_vinculada → slot_sem_lastro` | 21 | 0 | 0 | 0 | 21 | `lote5_pares.tsv:2–3,6–9,14–19,22–25,28–29,32–33,36–39,42–43,48–51,54–61,66–69` |
| `slot_vinculada → sem_lastro` | 2 | 1 | 0 | 0 | 3 | `lote5_pares.tsv:34–35,44–45,70–71` |
| `slot → sem_lastro` | 0 | 2 | 0 | 0 | 2 | `lote5_pares.tsv:4–5,62–63` |
| `slot_sem_lastro → lampada_espelho` | 0 | 9 | 0 | 0 | 9 | `lote5_pares.tsv:10–13,20–21,26–27,30–31,40–41,46–47,52–53,64–65` |
| **Total** | **23** | **12** | **0** | **0** | **35** | `lote5_pares.tsv:2–71` |

### Cortes que sustentam os resultados `obra`

- **A — Hora da resposta vigente para o slot de intervalo.** Nos 21 IDs marcados `obra A`, a base ancorou a janela na hora de `marco_destino` e aceitou a vinculada viva, do tipo cobrado e da própria pergunta. A obra chegou a `plantio_linha=725` com outra `hora_fonte`. A vinculada ficou fora de D e D+1, a lista bruta do slot veio vazia, `primeira_do_juiz=null` e `trilha=[]`. O código usa a hora da resposta vigente para a pergunta vinculada à célula, aplica ±20 minutos à janela e reserva a prova por lâmpada ao caminho sem `SLOT`. (app/chamados/services/materializacao.py:702–725, app/chamados/juizes.py:240–252,272–286,419–433,839–847,908–912, lote5_pares.tsv:2–3,6–9,14–19,22–25,28–29,32–33,36–39,42–43,48–51,54–61,66–69)
- **B — Recusa da hora que cai no marco oposto.** Em **57517** e **58762**, a base aceitou a S viva da própria pergunta na sua janela D. Na obra, `tipo_divergiu=true` e `plantio_linha=712` demonstram a recusa documentada. O código registra a divergência de tipo em `engolidos` e ela é suficiente para esse retorno de plantio. Sem slot, **57517** falha pelo minuto civil diferente e **58762** falha pelos campos nulos de minuto e tipo real da luz. Os dois destinos estão dentro da janela viva e as duas trilhas estão vazias. A origem dos campos nulos em 58762 fica `[nao verificado]`. (app/chamados/services/materializacao.py:598–606,702–712, app/chamados/juizes.py:429–433,846–893, lote5_pares.tsv:34–35,44–45)

**Regressões:** nenhuma identificada nos 23 resultados `obra` da sonda. (app/chamados/services/materializacao.py:702–725, app/chamados/juizes.py:839–863,908–912, lote5_pares.tsv:2–71)

**Direção diferente das fotos:** nenhum ID. A direção por ID no diff original do c10 fica `[nao verificado]`. As fotos e a sonda fornecidas coincidem, e a rotina c10 chamava o juiz com o relógio implícito. (base.tsv:238–272, obra.tsv:238–272, lote5_pares.tsv:2–71, app/chamados/management/commands/medir_passivo_slot_celula.py:100–116)

## 05/12 01:46 · sessao 52922514af47 · CRON-15-PRAZO-1212 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o relógio da marca e provar a virada no mesmo processo | onde: app/core/tests/marca_cron15.py:52  
leis lidas: LEI-AKITA 2, 5 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`), L-062 (`app/docs/LEIS.md:96`), esmeril de fuso (`.claude/skills/cura-e-selos/SKILL.md:25`), certificação de pista (`.claude/skills/suite-e-pistas/SKILL.md:45`).

1. **Prazo duro — bloqueia.** Em memória, com `America/Sao_Paulo` e um import novo em cada horário, a marca valeu às **22:00** e às **23:59:59** de 12/12/2026 e venceu às **00:00** de 13/12. Às 22:00 locais já eram 01:00 UTC de 13/12. Repetindo o mesmo instante com o processo em UTC, a marca saiu cedo. `date.fromtimestamp(time.time())` usa o fuso do processo. O Django da cópia configura `America/Sao_Paulo`, e o fuso efetivo do processo em produção é [nao verificado]. [`marca_cron15.py:27`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:27) [`marca_cron15.py:52`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:52) [`marca_cron15.py:57`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:57) [`base.py:94`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/config/settings/base.py:94)

   **Contraexemplo no mesmo processo.** Importei às 23:59:59 e avancei o relógio para 00:00. `no_prazo()` continuou verdadeiro, o decorador continuou aplicando `expectedFailure` e o render do install ainda aceitou a linha da sombra do host de teste. Com um novo import às 00:00, o render recusou com `CronNaoCabe`. A leitura única no import já existia na base e está registrada no backlog. Ela impede a garantia literal de expiração à meia-noite. [`marca_cron15.py:20`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:20) [`marca_cron15.py:52`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:52) [`marca_cron15.py:60`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:60) [`crons.py:97`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/management/commands/crons.py:97) [`BACKLOG.md:2703`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/docs/BACKLOG.md:2703)

2. **Escopo literal — confere no diff fornecido.** Os dois blobs conferem com o `index` do anexo. Só mudam a docstring e a constante `PRAZO`, de 04/12 para 12/12. O texto vincula a prorrogação a `CRON-15-SOMBRA-CABE` e `SOMBRA-DA-VIRADA` e exige novo aval para outra prorrogação. O tripwire, o corredor de 4680 s, os leitores e os 15 nomes ficam intactos. A varredura AST encontrou os mesmos 15 decoradores na cópia. O diff acrescenta zero `try/except`. `delta.diff:1`, `delta.diff:9`, `delta.diff:24`, `app/core/tests/marca_cron15.py:8`, `app/core/tests/marca_cron15.py:12`, `app/core/tests/marca_cron15.py:29`, `app/core/tests/marca_cron15.py:32`, `app/core/tests/test_marca_cron15.py:48`.

3. **Leitores — coerentes com a constante.** O comando passa `hoje=None` no caminho normal e imprime `2026-12-12` a partir de `PRAZO.isoformat()`. `bin/crons.sh` delega ao comando e só passa o crontab do host no `install`. Os dois selos usam `PRAZO` e `PRAZO + 1 dia`, com data injetada ou `_HOJE_REAL` substituído. Assim, cobrem a comparação e deixam a virada do processo fora do teste. A docstring de `test_marca_cron15.py` ainda cita 14/11. `app/core/management/commands/crons.py:57`, `app/core/management/commands/crons.py:71`, `app/core/management/commands/crons.py:119`, `bin/crons.sh:23`, `app/core/tests/test_marca_cron15.py:7`, `app/core/tests/test_marca_cron15.py:73`, `app/core/tests/test_crons_marca_cobre_install.py:99`, `app/core/tests/test_crons_marca_cobre_install.py:122`.

4. **Inteira — verde no anexo.** O recibo da pista registra o SHA `997730fb979b67c22195f214f1be150154a8c2b8`, `Ran 18983 tests in 2391.930s`, `OK (skipped=95, expected failures=43)`, `rc=0` e `oom=0`. A certificação formal de pouso fica [nao verificado]. A linha anexada termina em `rc=0 -> 0`, e a rota de pouso registra `certifica_rc` em campo próprio. `inteira_resumo.txt:4`, `inteira_resumo.txt:6`, `inteira_resumo.txt:10`, `bin/suite.sh:790`, `bin/suite.sh:808`.

## 05/12 01:45 · sessao 1200e87c7871 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter os TSVs completos, a regra Atribuicao por ID e as fotos de 01:17 | onde: obra_parte01.tsv:8  
leis lidas: L-061 e L-099 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:122`); LEI-DO-MIOLO-CEDE-A-LAMPADA (`app/docs/CORTES.md:423`); F5 Contrato V2, item 5 (`app/chamados/juizes.py:836`).

O trecho recebido tem **165 IDs distintos com trio da obra legível**, dos quais 164 têm linha completa. O ID 34807 termina no meio de `vinculadas`. As partes da base, as tabelas de `prova_c12_r.md` e as fotos de 01:17 ficaram [nao verificado]. A conferência de 271 IDs em cada lado foi informada no pedido. Nesta leitura, o pareamento material foi **0 de 271**. O conteúdo parcial segue abaixo, em texto. A gravação de `r.md` está vedada pela regra de somente leitura do pedido. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:683`, `app/docs/RELATO.md:705`.

### Contagem por resultado e classe de troca

| Resultado | IDs | Evidência |
|---|---:|---|
| `obra` | 0 confirmados | [nao verificado] |
| `base` | 0 confirmados | [nao verificado] |
| `insumo` | 0 confirmados | [nao verificado] |
| `[nao verificado]` | 271 pendentes no universo declarado | 165 com trio da obra visível e 106 com identidade [nao verificado]. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:705` |

A classe `ramo base → ramo obra` está [nao verificado] para os 271. No trecho visível, o ramo **da obra** soma `95 destino_encerrado + 50 slot_sem_lastro + 9 sem_lastro + 9 lampada_espelho + 1 slot + 1 slot_vinculada = 165`. A cobertura fecha em `165 + 106 = 271` sobre o universo declarado. A contagem por classe de troca permanece [nao verificado]. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:705`.

### Conferência material, cortes e regressões

| ID | Campo material observado na obra | Fonte |
|---|---|---|
| 2667 | `pergunta.slot_motivo=PLANTIO_SEM_TS`; `destino.id=5131`, `encerrado=true` e `janela_viva.dentro=false`. A cópia documenta a validade do destino encerrado fora da janela viva. | `obra_parte00.tsv:2`, `app/chamados/juizes.py:836`, `app/chamados/juizes.py:851` |
| 15450 | `pergunta.janelas` registra `primeira_do_juiz=null` no slot; `vinculadas` registra a batida 100122 às 13:20, após o fim da janela do slot às 12:20. | `obra_parte00.tsv:63` |
| 21274 | `pergunta.janelas` aponta `primeira_do_juiz.id=88815`; `batidas_ramo` contém a mesma batida, do tipo `E`, com `retratada_em=null`. | `obra_parte00.tsv:91` |
| 25844 | `pergunta.marcos_espelho` registra `hfi` acesa, `tipo_cobrado=E`, `tipo_real=E` e a vinculada 112688 no minuto da luz. O corte documenta saída e retorno de intervalo como lâmpadas do DNA da célula. | `obra_parte00.tsv:100`, `app/docs/CORTES.md:423` |
| 27080 | `pergunta.slot_tipo=S`; a janela contém a batida 90635 do tipo `E` e registra `primeira_do_juiz=null`. A busca por janela na cópia filtra pelo tipo. | `obra_parte00.tsv:111`, `app/chamados/juizes.py:248` |
| 33772 | `vinculadas` e `batidas_ramo` registram a batida 106170, com `pergunta_origem_id=33772`, `retratada_em=null` e horário dentro da janela informada. | `obra_parte00.tsv:153` |

A classificação por ID como mudança intencional ou regressão está [nao verificado]. Os campos acima são observações de um lado. Os cortes citados dão a regra aplicável aos exemplos, e atribuir uma troca à obra ainda exige o par e a tabela de resultado da `prova_c12_r.md` [nao verificado]. `app/docs/LEIS.md:122`, `app/docs/RELATO.md:695`.

### Direção histórica da c10

O relato registra **118 `sim→nao` e 153 `nao→sim`** na c10. Para as fotos de 01:17, registra **154 `nao→sim` e 116 `sim→nao`** na contagem de 270, e destaca o ID **38431**, `sim→sim` na c10 e `sim→nao` nas fotos. Para 38431, a direção nesta sonda é **[nao verificado]** porque o ID não aparece no trecho recebido. A concordância por ID entre fotos e sonda também é **[nao verificado]** pela ausência dos pares. `app/docs/RELATO.md:651`, `app/docs/RELATO.md:694`, `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`.

### Tabela parcial por ID

Para cada ID abaixo, **trio base**, **direção base→obra**, **igualdade dos três digests** (`apuraveis`, `dna`, `insumos`), **resultado** e **linha decisiva da conferência material** ficam `[nao verificado]`. A coluna de fonte cita os campos `veredito`, `ramo` e `testemunha` da obra. `—` representa testemunha vazia. `obra_parte00.tsv:1`, `obra_parte01.tsv:8`, `app/docs/RELATO.md:695`.

| ID | Trio obra | Fonte |
|---:|---|---|
| 2667 | sim, destino_encerrado, 5131 | `obra_parte00.tsv:2` |
| 2750 | nao, slot_sem_lastro, — | `obra_parte00.tsv:3` |
| 2900 | nao, slot_sem_lastro, — | `obra_parte00.tsv:4` |
| 3499 | sim, destino_encerrado, 7690 | `obra_parte00.tsv:5` |
| 3828 | sim, destino_encerrado, 8615 | `obra_parte00.tsv:6` |
| 3964 | sim, destino_encerrado, 8882 | `obra_parte00.tsv:7` |
| 4064 | sim, destino_encerrado, 9003 | `obra_parte00.tsv:8` |
| 4518 | nao, sem_lastro, — | `obra_parte00.tsv:9` |
| 4618 | nao, slot_sem_lastro, — | `obra_parte00.tsv:10` |
| 4634 | nao, slot_sem_lastro, — | `obra_parte00.tsv:11` |
| 4635 | nao, slot_sem_lastro, — | `obra_parte00.tsv:12` |
| 4637 | nao, slot_sem_lastro, — | `obra_parte00.tsv:13` |
| 4755 | nao, slot_sem_lastro, — | `obra_parte00.tsv:14` |
| 4898 | nao, slot_sem_lastro, — | `obra_parte00.tsv:15` |
| 4939 | sim, destino_encerrado, 7103 | `obra_parte00.tsv:16` |
| 4995 | nao, slot_sem_lastro, — | `obra_parte00.tsv:17` |
| 6034 | nao, slot_sem_lastro, — | `obra_parte00.tsv:18` |
| 6258 | nao, slot_sem_lastro, — | `obra_parte00.tsv:19` |
| 6369 | sim, destino_encerrado, 10891 | `obra_parte00.tsv:20` |
| 6373 | sim, destino_encerrado, 11548 | `obra_parte00.tsv:21` |
| 7009 | sim, destino_encerrado, 11740 | `obra_parte00.tsv:22` |
| 7747 | nao, slot_sem_lastro, — | `obra_parte00.tsv:23` |
| 8746 | nao, slot_sem_lastro, — | `obra_parte00.tsv:24` |
| 8973 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:25` |
| 9310 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:26` |
| 9716 | sim, destino_encerrado, 9957 | `obra_parte00.tsv:27` |
| 9886 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:28` |
| 10208 | sim, destino_encerrado, 15234 | `obra_parte00.tsv:29` |
| 10995 | nao, slot_sem_lastro, — | `obra_parte00.tsv:30` |
| 11067 | sim, destino_encerrado, 14821 | `obra_parte00.tsv:31` |
| 11263 | nao, slot_sem_lastro, — | `obra_parte00.tsv:32` |
| 11732 | sim, destino_encerrado, 15349 | `obra_parte00.tsv:33` |
| 11770 | sim, destino_encerrado, 15265 | `obra_parte00.tsv:34` |
| 11983 | sim, destino_encerrado, 12171 | `obra_parte00.tsv:35` |
| 11988 | sim, destino_encerrado, 11547 | `obra_parte00.tsv:36` |
| 12007 | sim, destino_encerrado, 10862 | `obra_parte00.tsv:37` |
| 12013 | sim, destino_encerrado, 10094 | `obra_parte00.tsv:38` |
| 12037 | sim, destino_encerrado, 9223 | `obra_parte00.tsv:39` |
| 12043 | sim, destino_encerrado, 8664 | `obra_parte00.tsv:40` |
| 12051 | sim, destino_encerrado, 8393 | `obra_parte00.tsv:41` |
| 12054 | sim, destino_encerrado, 7837 | `obra_parte00.tsv:42` |
| 12067 | sim, destino_encerrado, 7480 | `obra_parte00.tsv:43` |
| 12081 | sim, destino_encerrado, 6219 | `obra_parte00.tsv:44` |
| 12088 | sim, destino_encerrado, 5445 | `obra_parte00.tsv:45` |
| 12092 | sim, destino_encerrado, 5036 | `obra_parte00.tsv:46` |
| 12300 | sim, destino_encerrado, 14238 | `obra_parte00.tsv:47` |
| 12426 | sim, destino_encerrado, 18332 | `obra_parte00.tsv:48` |
| 12465 | sim, destino_encerrado, 14630 | `obra_parte00.tsv:49` |
| 12608 | sim, destino_encerrado, 15234 | `obra_parte00.tsv:50` |
| 13029 | sim, destino_encerrado, 7064 | `obra_parte00.tsv:51` |
| 13036 | sim, destino_encerrado, 9512 | `obra_parte00.tsv:52` |
| 13040 | sim, destino_encerrado, 10061 | `obra_parte00.tsv:53` |
| 13044 | sim, destino_encerrado, 11421 | `obra_parte00.tsv:54` |
| 13048 | sim, destino_encerrado, 13584 | `obra_parte00.tsv:55` |
| 13295 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:56` |
| 13319 | sim, destino_encerrado, 15469 | `obra_parte00.tsv:57` |
| 14548 | sim, destino_encerrado, 15739 | `obra_parte00.tsv:58` |
| 14756 | sim, destino_encerrado, 15774 | `obra_parte00.tsv:59` |
| 14897 | sim, destino_encerrado, 15374 | `obra_parte00.tsv:60` |
| 14901 | sim, destino_encerrado, 15909 | `obra_parte00.tsv:61` |
| 15233 | sim, destino_encerrado, 16106 | `obra_parte00.tsv:62` |
| 15450 | nao, slot_sem_lastro, — | `obra_parte00.tsv:63` |
| 15542 | nao, sem_lastro, — | `obra_parte00.tsv:64` |
| 15557 | sim, destino_encerrado, 16377 | `obra_parte00.tsv:65` |
| 15675 | nao, slot_sem_lastro, — | `obra_parte00.tsv:66` |
| 15711 | sim, destino_encerrado, 16509 | `obra_parte00.tsv:67` |
| 15722 | sim, destino_encerrado, 16560 | `obra_parte00.tsv:68` |
| 15857 | nao, slot_sem_lastro, — | `obra_parte00.tsv:69` |
| 15890 | nao, slot_sem_lastro, — | `obra_parte00.tsv:70` |
| 16037 | sim, destino_encerrado, 16794 | `obra_parte00.tsv:71` |
| 16190 | sim, destino_encerrado, 16981 | `obra_parte00.tsv:72` |
| 16411 | sim, destino_encerrado, 17179 | `obra_parte00.tsv:73` |
| 20805 | nao, slot_sem_lastro, — | `obra_parte00.tsv:74` |
| 20841 | sim, destino_encerrado, 17702 | `obra_parte00.tsv:75` |
| 20843 | sim, destino_encerrado, 17700 | `obra_parte00.tsv:76` |
| 20846 | sim, destino_encerrado, 17699 | `obra_parte00.tsv:77` |
| 20849 | sim, destino_encerrado, 17698 | `obra_parte00.tsv:78` |
| 20850 | sim, destino_encerrado, 17698 | `obra_parte00.tsv:79` |
| 20860 | sim, destino_encerrado, 17722 | `obra_parte00.tsv:80` |
| 20866 | nao, slot_sem_lastro, — | `obra_parte00.tsv:81` |
| 20872 | nao, slot_sem_lastro, — | `obra_parte00.tsv:82` |
| 20875 | nao, slot_sem_lastro, — | `obra_parte00.tsv:83` |
| 20878 | nao, slot_sem_lastro, — | `obra_parte00.tsv:84` |
| 20883 | sim, destino_encerrado, 17232 | `obra_parte00.tsv:85` |
| 20934 | nao, slot_sem_lastro, — | `obra_parte00.tsv:86` |
| 20991 | nao, slot_sem_lastro, — | `obra_parte00.tsv:87` |
| 21041 | nao, slot_sem_lastro, — | `obra_parte00.tsv:88` |
| 21093 | sim, destino_encerrado, 18125 | `obra_parte00.tsv:89` |
| 21122 | nao, slot_sem_lastro, — | `obra_parte00.tsv:90` |
| 21274 | sim, slot, 88815 | `obra_parte00.tsv:91` |
| 21300 | nao, sem_lastro, — | `obra_parte00.tsv:92` |
| 22026 | nao, slot_sem_lastro, — | `obra_parte00.tsv:93` |
| 22269 | sim, destino_encerrado, 19018 | `obra_parte00.tsv:94` |
| 23356 | nao, slot_sem_lastro, — | `obra_parte00.tsv:95` |
| 23359 | sim, destino_encerrado, 19142 | `obra_parte00.tsv:96` |
| 24950 | sim, destino_encerrado, 20151 | `obra_parte00.tsv:97` |
| 25140 | sim, destino_encerrado, 20798 | `obra_parte00.tsv:98` |
| 25441 | sim, destino_encerrado, 21001 | `obra_parte00.tsv:99` |
| 25844 | sim, lampada_espelho, 112688 | `obra_parte00.tsv:100` |
| 25863 | sim, destino_encerrado, 21207 | `obra_parte00.tsv:101` |
| 26103 | sim, destino_encerrado, 21788 | `obra_parte00.tsv:102` |
| 26574 | sim, destino_encerrado, 22224 | `obra_parte00.tsv:103` |
| 26738 | sim, destino_encerrado, 22228 | `obra_parte00.tsv:104` |
| 26842 | nao, slot_sem_lastro, — | `obra_parte00.tsv:105` |
| 26882 | sim, lampada_espelho, 104155 | `obra_parte00.tsv:106` |
| 26883 | nao, slot_sem_lastro, — | `obra_parte00.tsv:107` |
| 26931 | nao, slot_sem_lastro, — | `obra_parte00.tsv:108` |
| 26932 | nao, slot_sem_lastro, — | `obra_parte00.tsv:109` |
| 26940 | sim, destino_encerrado, 21871 | `obra_parte00.tsv:110` |
| 27080 | nao, slot_sem_lastro, — | `obra_parte00.tsv:111` |
| 27105 | nao, slot_sem_lastro, — | `obra_parte00.tsv:112` |
| 27222 | nao, sem_lastro, — | `obra_parte00.tsv:113` |
| 27224 | nao, sem_lastro, — | `obra_parte00.tsv:114` |
| 27249 | sim, destino_encerrado, 22561 | `obra_parte00.tsv:115` |
| 27250 | nao, slot_sem_lastro, — | `obra_parte00.tsv:116` |
| 27252 | nao, slot_sem_lastro, — | `obra_parte00.tsv:117` |
| 27329 | nao, slot_sem_lastro, — | `obra_parte00.tsv:118` |
| 27348 | nao, slot_sem_lastro, — | `obra_parte00.tsv:119` |
| 27381 | nao, slot_sem_lastro, — | `obra_parte00.tsv:120` |
| 27390 | nao, slot_sem_lastro, — | `obra_parte00.tsv:121` |
| 27393 | sim, destino_encerrado, 22627 | `obra_parte00.tsv:122` |
| 27394 | sim, destino_encerrado, 22626 | `obra_parte00.tsv:123` |
| 27395 | sim, destino_encerrado, 22625 | `obra_parte00.tsv:124` |
| 27396 | sim, destino_encerrado, 22624 | `obra_parte00.tsv:125` |
| 27397 | sim, destino_encerrado, 22623 | `obra_parte00.tsv:126` |
| 27398 | sim, destino_encerrado, 22622 | `obra_parte00.tsv:127` |
| 27399 | nao, slot_sem_lastro, — | `obra_parte00.tsv:128` |
| 27460 | nao, slot_sem_lastro, — | `obra_parte00.tsv:129` |
| 27471 | sim, destino_encerrado, 19141 | `obra_parte00.tsv:130` |
| 27567 | sim, destino_encerrado, 22686 | `obra_parte00.tsv:131` |
| 27569 | sim, destino_encerrado, 22685 | `obra_parte00.tsv:132` |
| 27675 | nao, sem_lastro, — | `obra_parte00.tsv:133` |
| 29252 | nao, sem_lastro, — | `obra_parte00.tsv:134` |
| 29373 | sim, destino_encerrado, 22472 | `obra_parte00.tsv:135` |
| 29928 | sim, destino_encerrado, 22315 | `obra_parte00.tsv:136` |
| 31177 | nao, slot_sem_lastro, — | `obra_parte00.tsv:137` |
| 31178 | nao, slot_sem_lastro, — | `obra_parte00.tsv:138` |
| 31353 | sim, destino_encerrado, 22360 | `obra_parte00.tsv:139` |
| 31418 | nao, sem_lastro, — | `obra_parte00.tsv:140` |
| 31464 | sim, destino_encerrado, 21864 | `obra_parte00.tsv:141` |
| 31833 | nao, slot_sem_lastro, — | `obra_parte00.tsv:142` |
| 31938 | sim, destino_encerrado, 33631 | `obra_parte00.tsv:143` |
| 31942 | sim, destino_encerrado, 33633 | `obra_parte00.tsv:144` |
| 32340 | sim, destino_encerrado, 20841 | `obra_parte00.tsv:145` |
| 32652 | sim, destino_encerrado, 23311 | `obra_parte00.tsv:146` |
| 32684 | nao, slot_sem_lastro, — | `obra_parte00.tsv:147` |
| 33509 | sim, lampada_espelho, 156711 | `obra_parte00.tsv:148` |
| 33585 | sim, destino_encerrado, 23728 | `obra_parte00.tsv:149` |
| 33586 | sim, destino_encerrado, 23728 | `obra_parte00.tsv:150` |
| 33654 | sim, destino_encerrado, 24048 | `obra_parte00.tsv:151` |
| 33727 | sim, lampada_espelho, 106261 | `obra_parte00.tsv:152` |
| 33772 | sim, slot_vinculada, 106170 | `obra_parte00.tsv:153` |
| 33818 | sim, lampada_espelho, 126669 | `obra_parte00.tsv:154` |
| 33819 | sim, lampada_espelho, 126670 | `obra_parte00.tsv:155` |
| 33930 | sim, destino_encerrado, 24010 | `obra_parte00.tsv:156` |
| 33931 | sim, destino_encerrado, 24010 | `obra_parte00.tsv:157` |
| 33956 | sim, lampada_espelho, 138709 | `obra_parte00.tsv:158` |
| 33978 | sim, destino_encerrado, 24146 | `obra_parte01.tsv:1` |
| 33979 | sim, destino_encerrado, 24146 | `obra_parte01.tsv:2` |
| 34040 | sim, destino_encerrado, 23958 | `obra_parte01.tsv:3` |
| 34191 | sim, lampada_espelho, 109299 | `obra_parte01.tsv:4` |
| 34504 | nao, sem_lastro, — | `obra_parte01.tsv:5` |
| 34578 | nao, slot_sem_lastro, — | `obra_parte01.tsv:6` |
| 34672 | sim, lampada_espelho, 137910 | `obra_parte01.tsv:7` |
| 34807 | nao, slot_sem_lastro, — | `obra_parte01.tsv:8` (linha truncada) |

## 05/12 01:44 · sessao e315595bbd29 · SUITE-POR-IMPACTO · construtor · origem=Code

Corrigi `--volta` na origem. Na c7, `tenants.tests` fazia a suite sair com rc 1 antes de preencher `ONLY`. A cura restaura a filtragem da base `82cd87218`: o rótulo fora das `LABELS` é descartado e `appA.tests.test_x` chega sozinho à trava. O recibo observa o resultado da execução. [Causa e cura](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:6) · [Filtro restaurado](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:459)

**Verificação:** os 91 testes Python passaram. O trecho do selo pétreo que reproduz a regressão passou na base e na cura, e falhou na c7 com as duas mensagens do anexo. Os mutantes desse trecho também foram rejeitados na cura. [Saídas registradas](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:14) [nao verificado]

Os cinco mutantes dirigidos produziram o RED esperado:

- Recusar toda a seleção ao encontrar um rótulo externo trocou o rc 7 da trava por rc 1. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1105) [nao verificado]
- Antecipar a recusa de um rótulo malformado trocou o rc 2 da guarda por rc 1. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1122) [nao verificado]
- Remover a guarda do gravador deixou o recibo acrescentar TSV ao arquivo de `VOLTA_PORQUE`. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1132) [nao verificado]
- Tornar a captura obrigatória trocou o rc 99 da trava por rc 3. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1259) [nao verificado]
- Adiar a leitura de `LABELS` para depois da validação das flags trocou o rc 1 por rc 2. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1305) [nao verificado]

**Pendências:** os dois selos Bash completos ficaram [nao verificado] porque criam `.git` e fazem commits nas fixtures. O commit da entrega ficou pendente pela proibição do brief. A mensagem LEI-AKITA está pronta. A equivalência para todo `argv` e sinais também fica [nao verificado]. [Relatório](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:12) · [Mensagem de commit](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c7b.txt:6) [nao verificado]

## 05/12 01:39 · sessao c67b5436f1c1 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher e parear as duas sondas materiais no corte das fotos | onde: plano_c12_r.md:179
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-099, L-092, L-126, L-130 e L-113 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:155`) e L-123 (`app/docs/PLANO-PADROES.md:61`).

### `resolver_f1_prova_c12.py`

Conteúdo integral para o `r.md`, entregue aqui sob a regra de leitura. A sonda traz os 271 IDs das fotos, incluindo `38431`, e usa o timestamp com fuso do arquivo original em ambas as chamadas. A sonda foi compilada em memória e o mapeamento de três retornos do juiz da base foi conferido com consultas simuladas. A execução na Sombra e a prova material dos IDs seguem **[nao verificado]**. `CLAUDE.md:31`, `obra.tsv:2–272`, `base.tsv:2–272`, `plano_c12_r.md:68–176`, `app/chamados/juizes.py:810–821`.

O lado obra roda o juiz que retorna veredito, ramo e testemunha. O lado base observa o juiz booleano e usa o menor PK do queryset que respondeu `exists()` quando esse foi o teste decisivo. As consultas suplementares recebem a marca `sonda` em `fonte` ou `slot_fonte`. Os limites do slot e do vínculo vêm das consultas observadas. As horas e os minutos civis são apresentados no fuso local. `app/chamados/juizes.py:240–298`, `app/chamados/juizes.py:810–871`, `CLAUDE.md:123–124`. [Juiz c12 e retornos](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:746) · [Observação das janelas no medidor c12](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:103)

O TSV expõe códigos, IDs e instantes. Respostas, contextos, ata e DNA bruto entram apenas no cálculo dos digests. `apuraveis_sha256` cobre os pares `(pk, timestamp)` de todas as batidas que a porta retorna para o colaborador, ordenados por PK. Esse universo cobre também as leituras do juiz que usam a foto atual e dispensam um limite por timestamp. `dna_sha256` cobre o DNA da célula ligada à pergunta. `insumos_sha256` amplia a comparação aos campos de batida listados no script, às vinculadas, às células lidas, à pergunta, às decisões, à trilha e ao destino. Compare também as batidas brutas das janelas relevantes, pois a primeira do slot pode ser uma retratada. `app/ponto/turnos.py:2941–2968`, `app/escala/models.py:1692–1712`, `app/chamados/models.py:2895–2938`, `app/chamados/models.py:4623–4636`, `app/chamados/juizes.py:240–252`, `app/chamados/juizes.py:868–871`. [Leitura da lâmpada com teto temporal](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:846)

```python
import hashlib
import json
import logging
import re
import sys
from contextlib import ExitStack
from datetime import date, datetime, time, timedelta
from pathlib import Path

from django.core.management.base import CommandError
from django.db import connection, transaction
from django.db.models.query import QuerySet
from django.utils import timezone

from chamados import juizes as j
from chamados.catalogo.modulos import MOTIVOS as TIPOS_DESTINO
from chamados.catalogo.motivos import MOTIVOS
from chamados.catalogo.motor import ENCERRADOS, VIAS_ENCERRAMENTO
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, PerguntaDisputa,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA, MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.services.materializacao import _ts_tipo_do_plantio
from core.models import LogAuditoria
from core.observ import engolidos
from escala.models import CelulaDia
from ponto.juiz_batida import periodos_do_dia
from ponto.models import Batida
from ponto.turnos import batidas_apuraveis

IDS = tuple(map(int, """
2667 2750 2900 3499 3828 3964 4064 4518 4618 4634 4635 4637
4755 4898 4939 4995 6034 6258 6369 6373 7009 7747 8746 8973
9310 9716 9886 10208 10995 11067 11263 11732 11770 11983 11988 12007
12013 12037 12043 12051 12054 12067 12081 12088 12092 12300 12426 12465
12608 13029 13036 13040 13044 13048 13295 13319 14548 14756 14897 14901
15233 15450 15542 15557 15675 15711 15722 15857 15890 16037 16190 16411
20805 20841 20843 20846 20849 20850 20860 20866 20872 20875 20878 20883
20934 20991 21041 21093 21122 21274 21300 22026 22269 23356 23359 24950
25140 25441 25844 25863 26103 26574 26738 26842 26882 26883 26931 26932
26940 27080 27105 27222 27224 27249 27250 27252 27329 27348 27381 27390
27393 27394 27395 27396 27397 27398 27399 27460 27471 27567 27569 27675
29252 29373 29928 31177 31178 31353 31418 31464 31833 31938 31942 32340
32652 32684 33509 33585 33586 33654 33727 33772 33818 33819 33930 33931
33956 33978 33979 34040 34191 34504 34578 34672 34807 35281 35300 35529
35844 35960 36073 36075 36147 36389 36412 37232 37233 37383 37384 38129
38151 38161 38291 38430 38431 38829 38875 38967 39009 39571 39772 40000
40151 40199 40200 40233 40435 40726 41013 41355 42486 42487 42502 42634
42772 43443 43581 43630 43843 43879 43880 44046 44366 44430 44662 44757
44758 45046 45200 45221 45222 45225 45601 45738 45819 45884 45885 45991
45999 46025 46434 46435 46753 47144 48752 49126 50079 50080 50663 50756
50801 51086 51892 52239 53174 53446 53898 54223 54583 54584 54789 54797
57517 57990 58113 58122 58552 58762 59061 59063 59092 59123 59680 60524
60593 60596 60872 61136 61184 62031 63358
""".split()))

NAO_VERIFICADO = '[nao verificado]'
C12 = hasattr(j, '_decisao_materializacao_de_fato')
JUIZ = j._decisao_materializacao_de_fato if C12 else j._pergunta_materializada_de_fato
COD_JUIZ = JUIZ.__code__
COD_VINCULO = j._plantio_na_hora_do_slot.__code__
COD_TRILHA = j._retratada_com_trilha.__code__
COD_SLOT = j._slot_esperado.__code__
COD_PLANTIO = _ts_tipo_do_plantio.__code__
COD_PRIMEIRA = j._batida_existente_na_janela.__code__
COD_ESPELHO = j.fato_do_marco_no_espelho.__code__
COD_JANELA = j._dentro_da_janela_viva.__code__
COD_FILTER, COD_EXISTS = QuerySet.filter.__code__, QuerySet.exists.__code__

RAMOS_VIA = {
    750: 'via_identidade_ou_sem_dia', 752: 'via_fora_da_janela',
    759: 'via_lei_acusa', 763: 'via_lei_sem_acusacao_ou_indisponivel',
}
RAMOS_NEGATIVOS = {
    812: 'veto_sem_lastro', 853: 'sem_lastro',
    870: 'slot_sem_lastro', 871: 'slot_sem_lastro',
}
RAMOS_BATIDA = {'slot', 'slot_vinculada', 'lampada_espelho', 'plantio_sem_slot_existencia'}
MOTIVOS_PUBLICOS = {m.id for m in MOTIVOS} | set(j.MARCO_DA_PERGUNTA)
TIPOS_PUBLICOS = (set(TIPOS_DESTINO) | MOTIVOS_PUBLICOS |
                 set(MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA) |
                 set(MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA) | {'disputa_supervisao'})
STATUS_PUBLICOS = {status for status, _ in ChamadoColaborador.STATUS_CHOICES}
COLUNAS = (
    'id', 'veredito', 'ramo', 'testemunha', 'corte', 'juiz_linha', 'colaborador_id',
    'pergunta', 'batidas_ramo', 'vinculadas', 'destino', 'trilha',
    'apuraveis_n', 'apuraveis_sha256', 'dna_sha256', 'insumos_sha256',
)


def local(instante):
    if instante is None:
        return None
    if timezone.is_naive(instante):
        instante = timezone.make_aware(instante)
    return timezone.localtime(instante).isoformat()


def minuto_civil(instante):
    if instante is None:
        return None
    if timezone.is_aware(instante):
        instante = timezone.localtime(instante).replace(tzinfo=None)
    return instante.replace(second=0, microsecond=0).isoformat(timespec='minutes')


def json_padrao(valor):
    if isinstance(valor, datetime):
        return local(valor)
    if isinstance(valor, date):
        return valor.isoformat()
    raise TypeError('Tipo sem representação canônica')


def json_canonico(valor):
    return json.dumps(valor, default=json_padrao, sort_keys=True, separators=(',', ':'),
                      ensure_ascii=True, allow_nan=False)


def sha(valor):
    return hashlib.sha256(json_canonico(valor).encode('ascii')).hexdigest()


def codigo(valor, permitidos):
    return valor if not valor or valor in permitidos else NAO_VERIFICADO


def hhmm(valor):
    return valor if isinstance(valor, str) and re.fullmatch(
        r'(?:[01]?[0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?', valor) else None


def menor_pk(qs, pid):
    pk = qs.order_by('pk').values_list('pk', flat=True).first()
    if pk is None:
        raise CommandError(f'ID {pid}: exists positivo sem testemunha')
    return pk


def retorno_base(p, aceito, dados, consultas):
    linha, prova, dest_ok = dados['juiz']
    if linha in RAMOS_VIA:
        return aceito, RAMOS_VIA[linha], p.via_resolucao if aceito else None
    if aceito and linha in (819, 821):
        if linha == 819:
            return True, 'plantio_sem_slot_existencia', menor_pk(consultas[COD_JUIZ], p.pk)
        return True, 'slot_vinculada', menor_pk(consultas[COD_VINCULO], p.pk)
    if linha in RAMOS_NEGATIVOS:
        if not aceito:
            return False, RAMOS_NEGATIVOS[linha], None
        if linha == 853 and dest_ok:
            return True, 'destino_encerrado', p.chamado_destino_id
        if COD_TRILHA in consultas:
            return True, 'retratacao_com_trilha', menor_pk(consultas[COD_TRILHA], p.pk)
        if linha in (870, 871) and prova is not None:
            return True, 'slot', prova.pk
    raise CommandError(f'ID {p.pk}: retorno da base sem mapa na linha {linha}')


def observar(p, dia, hoje, agora):
    dados, consultas = {}, {}

    def colher(frame, evento, retorno):
        if evento != 'return':
            return
        code = frame.f_code
        pai = frame.f_back.f_code if frame.f_back else None
        vars_frame = frame.f_locals
        if code is COD_JUIZ and vars_frame.get('p') is p:
            dados['juiz'] = (frame.f_lineno, vars_frame.get('_prova'), vars_frame.get('_dest_ok'))
        elif code is COD_EXISTS and retorno is True and pai in (COD_JUIZ, COD_VINCULO, COD_TRILHA):
            consultas[pai] = vars_frame['self']
        elif code is COD_PLANTIO and pai is COD_SLOT:
            dados['plantio'] = (frame.f_lineno, vars_frame.get('_hora_fonte'),
                                vars_frame.get('_tm'), vars_frame.get('_div'))
        elif code is COD_FILTER and pai is COD_VINCULO:
            dados['vinculo'] = (vars_frame['args'], vars_frame['kwargs'])
        elif pai in (COD_JUIZ, observar.__code__):
            if code is COD_SLOT:
                dados['slot'] = retorno
            elif code is COD_PRIMEIRA:
                dados['primeira'] = (vars_frame['ini'], vars_frame['fim'], retorno)
            elif code is COD_ESPELHO:
                dados['espelho'] = (vars_frame.get('_chaves', ()), retorno)
            elif code is COD_JANELA:
                dados['janela_viva'] = (vars_frame.get('ini_ant'), vars_frame.get('fim'), retorno)

    with ExitStack() as restaurar:
        restaurar.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(colher)
        bruto = JUIZ(p, hoje=hoje, agora=agora)
        decisao = bruto if C12 else retorno_base(p, bruto, dados, consultas)
        fontes = {
            campo: 'juiz' if campo in dados else 'sonda'
            for campo in ('slot', 'primeira', 'vinculo', 'espelho', 'janela_viva')
        }
        if 'slot' not in dados:
            j._slot_esperado(p, agora=agora)
        slot = dados['slot']
        if slot.motivo == 'SLOT':
            if 'primeira' not in dados:
                j._batida_existente_na_janela(p.disputa.colaborador, slot.ts, slot.tipo)
            if 'vinculo' not in dados:
                j._plantio_na_hora_do_slot(p, slot.ts, p.batidas_plantadas.filter(retratada_em__isnull=True))
        if 'espelho' not in dados:
            j.fato_do_marco_no_espelho(p, **({'ler_lampada': True} if C12 else {}))
        if 'janela_viva' not in dados:
            j._dentro_da_janela_viva(dia or hoje, hoje=hoje)
    return decisao, dados, fontes


def batida(b):
    return {
        'id': b.pk, 'colaborador_id': b.colaborador_id, 'pergunta_origem_id': b.pergunta_origem_id,
        'tipo': codigo(b.tipo, ('E', 'S')), 'timestamp_local': local(b.timestamp),
        'minuto_civil': minuto_civil(b.timestamp), 'retratada_em': local(b.retratada_em),
    }


def janelas_do_slot(dados, fontes, colab_id):
    if 'primeira' not in dados:
        return []
    ini, fim, primeira = dados['primeira']
    candidatas = Batida.objects.filter(colaborador_id=colab_id, timestamp__range=(ini, fim))
    saida = [{
        'janela': 'slot', 'fonte': fontes['primeira'], 'inicio': local(ini), 'fim': local(fim),
        'primeira_do_juiz': batida(primeira) if primeira is not None else None,
        'batidas_na_janela': [batida(b) for b in candidatas.order_by('timestamp', 'pk')],
    }]
    args, kwargs = dados['vinculo']
    filtros = [dict(q.children) for q in args[0].children] if args else [kwargs]
    nomes = ('vinculo_D', 'vinculo_D+1') if args else ('vinculo_data_hora',)
    for nome, filtro in zip(nomes, filtros, strict=True):
        saida.append({
            'janela': nome, 'fonte': fontes['vinculo'],
            'inicio': local(filtro['timestamp__gte']), 'fim': local(filtro['timestamp__lte']),
        })
    return saida


def marcos_do_espelho(p, dados, vinculadas):
    chaves, resultado = dados['espelho']
    if not chaves:
        return []
    cel = p.celula
    papeis = ()
    if resultado is not None:
        papeis = resultado if C12 else periodos_do_dia(cel, None, com_intervalo=False)['papeis']
    por_chave = {papel['chave']: papel for papel in papeis}
    marcos_dna = (cel.dna or {}).get('marcos') or {}
    tipo, _ = j.MARCO_DA_PERGUNTA[p.motivo]
    marcos = []
    for chave in chaves:
        papel = por_chave.get(chave, {})
        minuto = minuto_civil(papel.get('instante_luz'))
        marcos.append({
            'chave': chave, 'tipo_cobrado': tipo, 'hora_dna': hhmm(marcos_dna.get(chave)),
            'previsto_local': local(papel.get('instante_marco')), 'acesa': papel.get('acesa'),
            'tipo_real': codigo(papel.get('tipo_real'), ('E', 'S')), 'minuto_luz': minuto,
            'vinculadas_no_minuto': [
                b for b in vinculadas if minuto is not None and b['minuto_civil'] == minuto
            ],
        })
    return marcos


def fato_destino(p, dia, dados, fontes):
    ini_ant, fim, dentro = dados['janela_viva']
    ini = ini_ant - timedelta(days=1) if ini_ant is not None else None
    janela = {
        'dia_testado': dia, 'dentro': dentro if dia and ini is not None else None,
        'fonte': fontes['janela_viva'],
        'inicio_local': local(datetime.combine(ini, time.min)) if ini is not None else None,
        'fim_dia_inclusivo': fim,
        'fim_local_exclusivo': local(datetime.combine(fim + timedelta(days=1), time.min))
        if fim is not None and ini is not None else None,
    }
    d = p.chamado_destino
    if d is None:
        return {'id': None, 'janela_viva': janela}
    return {
        'id': d.pk, 'colaborador_id': d.colaborador_id, 'dia_do_fato': j.dia_do_fato(d, fortes=True),
        'tipo': codigo(d.modulo_origem, TIPOS_PUBLICOS),
        'categoria': codigo(d.categoria, TIPOS_PUBLICOS),
        'subcategoria': codigo(d.subcategoria, TIPOS_PUBLICOS),
        'status': codigo(d.status_local, STATUS_PUBLICOS), 'encerrado': d.status_local in ENCERRADOS,
        'encerrado_em': local(d.resolvido_em), 'via': codigo(d.via_encerramento, VIAS_ENCERRAMENTO),
        'motivos_atendidos': j.motivos_atendidos(d.categoria, d.subcategoria),
        'janela_viva': janela,
    }


def foto_celula(cel):
    if cel is None:
        return None
    return (cel.pk, cel.colaborador_id, cel.data, cel.trabalha, cel.dna, cel.ata, cel.veredito)


def hash_batidas_apuraveis(colab, cache):
    if colab.pk not in cache:
        batidas = batidas_apuraveis(colab).order_by('pk').values_list(
            'pk', 'timestamp', 'tipo', 'pergunta_origem_id', 'is_intervalo', 'escala_id',
        )
        registros = list(batidas.iterator(chunk_size=2000))
        pares = [(pk, ts) for pk, ts, *_ in registros]
        cache[colab.pk] = (len(pares), sha(pares), sha(registros))
    return cache[colab.pk]


def linha(p, corte, hoje, agora, cache):
    antes = engolidos()['total']
    dia = j._dia_de_turno_da_pergunta(p)
    (aceito, ramo, testemunha), dados, fontes = observar(p, dia, hoje, agora)
    slot = dados['slot']
    colab = p.disputa.colaborador
    vinculadas_db = list(p.batidas_plantadas.order_by('pk'))
    vinculadas = [batida(b) for b in vinculadas_db]
    janelas = janelas_do_slot(dados, fontes, colab.pk)
    destino = fato_destino(p, dia, dados, fontes)
    d = p.chamado_destino
    tipo_marco, _ = j.MARCO_DA_PERGUNTA.get(p.motivo, (None, None))
    marco = j.entrada_de_marco(d, p.motivo, slot.tipo or tipo_marco)
    plantio_linha, hora_fonte, tipo_plantio_marco, divergiu = dados.get('plantio', (None,) * 4)
    atos = LogAuditoria.objects.filter(
        acao='retratar_pergunta_obsoleta', modelo='PerguntaDisputa', objeto_id=p.pk,
    ).order_by('pk').values_list('pk', 'acao', 'modelo', 'objeto_id', 'criado_em')
    trilha = [
        dict(id=pk, acao=acao, modelo=modelo, objeto_id=objeto, criado_em=local(ts))
        for pk, acao, modelo, objeto, ts in atos
    ]
    batidas_ramo = []
    if ramo in RAMOS_BATIDA:
        pks = [int(pk) for pk in str(testemunha).split(',')]
        por_pk = Batida.objects.in_bulk(pks)
        if set(pks) != set(por_pk):
            raise CommandError(f'ID {p.pk}: testemunha de batida ausente')
        batidas_ramo = [batida(por_pk[pk]) for pk in pks]
    lida = DecisaoPergunta.composta(p, agora=agora)
    pergunta = {
        'tipo_resposta': p.tipo_resposta, 'motivo': codigo(p.motivo, MOTIVOS_PUBLICOS),
        'instancia_marco': codigo(p.instancia_marco, ('inicio', 'fim', 'int_ida', 'int_volta', 'int_ida:2', 'int_volta:2')),
        'data_evento': p.data_evento, 'dia_do_turno': dia, 'celula_id': p.celula_id,
        'celula_dia': p.celula.data if p.celula else None,
        'celula_colaborador_id': p.celula.colaborador_id if p.celula else None,
        'respondida_em_no_corte': local(lida.respondida_em), 'materializada_em': local(p.materializada_em),
        'slot_motivo': slot.motivo, 'slot_tipo': slot.tipo, 'slot_ts_local': local(slot.ts),
        'slot_fonte': fontes['slot'], 'janelas': janelas,
        'plantio_linha': plantio_linha, 'hora_fonte': hhmm(hora_fonte),
        'tipo_pelo_marco': tipo_plantio_marco, 'tipo_divergiu': divergiu,
        'marco_destino': {'tipo': codigo(marco.get('tipo'), ('E', 'S')), 'hora': hhmm(marco.get('hora'))}
        if marco else None,
        'espelho_reconhece_marcos': dados['espelho'][1] is not None,
        'marcos_espelho': marcos_do_espelho(p, dados, vinculadas),
    }
    n, apuraveis_sha, apuraveis_estendidos_sha = hash_batidas_apuraveis(colab, cache)
    cel_dia = CelulaDia.objects.filter(colaborador_id=colab.pk, data=dia).first() if dia else None
    dna_sha = sha(p.celula.dna if p.celula else None)
    atos_pergunta = sorted(
        (a.pk, a.ato, a.ato_em, a.ato_texto, a.respondida_original_em,
         a.validada_original_em, a.resposta_mantem_validacao)
        for a in p.decisoes.all()
    )
    insumos_sha = sha({
        'apuraveis_estendidos': apuraveis_estendidos_sha, 'celulas': [foto_celula(c) for c in (p.celula, cel_dia)],
        'pergunta': (p.pk, p.colaborador_id, colab.pk, p.disputa_id, p.celula_id, p.motivo,
                     p.instancia_marco, p.data_evento, p.conversa, p.tipo_resposta,
                     p.resposta_colab, p.respondida_em, p.validada_em, p.materializada_em,
                     p.via_resolucao, p.disputa.contexto),
        'decisoes': atos_pergunta, 'trilha': trilha,
        'vinculadas': [(b.pk, b.colaborador_id, b.pergunta_origem_id, b.tipo, b.timestamp,
                       b.retratada_em) for b in vinculadas_db],
        'destino': (d.pk, d.colaborador_id, d.celula_id, d.modulo_origem, d.categoria,
                    d.subcategoria, d.status_local, d.via_encerramento, d.resolvido_em,
                    d.contexto_json, foto_celula(d.celula)) if d else None,
    })
    pergunta['engolidos'

[truncado em 20000 de 33786 caracteres]

## 05/12 01:31 · sessao 5b67ae53f467 · UI-RESCISAO · construtor · origem=Code

Apliquei a cura c1e na cópia. As três ausências da fixture agora registram `self.ator`, e a ausência sem decisão usa `aguardando_decisao`. Declarei a tela **Folha → Rescisão → posição do colaborador**, que exibe **“Fonte do resumo:”**, e publiquei `rescisao.py::posicao` em `B2_menos_B1`, no `CLASSIFICAR` do selo do turno. [Fixture](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/tests/test_rescisao.py:99) · [Leitores](/home/ronald/wt-codex-ui-rescisao-001531/app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42) · [Turno](/home/ronald/wt-codex-ui-rescisao-001531/app/core/tests/test_medida_turno_do_par.py:420) [nao verificado]

Antes da cura, os dois censos produziram **39 testes, 2 falhas**. Depois, passaram **3 testes de leitores, 36 de turno e 15 casos do selo do diagrama**, com adaptadores em memória. [Execuções](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:11) · [REDs](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:35) [nao verificado]

O `MUT_SEM_INFORMATIVO` substituiu em memória o iterador de `posicao['informativo']` por `()`. A sonda passou com o código original e falhou com o mutante por falta de **“Furo no espelho”**. A execução pelo GET do Django está [nao verificado]. [Prova do mutante](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:38) [nao verificado]

**MAPA a regenerar pela sessao.** A falta de Django bloqueou a regeneração do par e a execução da matriz de rescisão. [Relato](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1e.txt:1) [nao verificado]

## 05/12 01:26 · sessao c2c6bd0cbda4 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: conferir as provas materiais por ID e reconciliar o histórico de 38431 | onde: plano_c12_r.md:179  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-099, L-092, L-126, L-130 e L-113 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:155`) e L-123 (`app/docs/PLANO-PADROES.md:61`).

**Veredito para o opus final: não.** O cruzamento fecha em **271 de 271 IDs**. O diff c10 fornecido contém **270 trocas de veredito**, todas reproduzidas nas fotos. **0 de 270** têm dono comprovado. No universo das fotos, a contagem por dono fecha em `obra=0`, `base=0`, `dado=0`, `[nao verificado]=271`. `obra.tsv:2–272`, `base.tsv:2–272`, `diff_passivo_limpo.txt:5–1050`, `plano_c12_r.md:179–189`

| Base → obra nas fotos | `igual` | `inverte` | `ausente` | Total |
|---|---:|---:|---:|---:|
| `nao → sim` | 154 | 0 | 0 | 154 |
| `sim → nao` | 116 | 0 | 1 | 117 |
| **Total** | **270** | **0** | **1** | **271** |

Contagem pelos vereditos dos anexos, pareados por ID. A previsão do plano era de 153 ganhos e 118 perdas no c10. O trecho fornecido registra **154 ganhos, 116 perdas e 1 par `sim → sim`**. O ID **27394** é um dos ganhos e tem os dois lados em hunks diferentes. `obra.tsv:2–272`, `base.tsv:2–272`, `diff_passivo_limpo.txt:5–1050`, `diff_passivo_limpo.txt:482–488`, `plano_c12_r.md:12`

- **38431** fica `ausente` na coluna de direção porque o c10 registra `sim → sim`. As fotos registram `sim → nao`, de `slot_vinculada` com testemunha `119701` na base para `sem_lastro` na obra. A causa da diferença histórica fica **[nao verificado]**. `diff_passivo_limpo.txt:723–726`, `base.tsv:186`, `obra.tsv:186`, `plano_c12_r.md:179`
- **Prova de dono.** Nos 154 ganhos reproduzidos, os ramos da obra apontam 124 destinos encerrados, 26 lâmpadas do espelho, 3 slots com vinculada e 1 slot. Nas 116 perdas reproduzidas, a base aponta 85 slots com vinculada, 30 slots e 1 `plantio_sem_slot_existencia` (4518). Os TSVs localizam as testemunhas por PK. A confirmação material da janela e do destino, do tipo, minuto e marco das batidas, e da igualdade dos insumos fica **[nao verificado]**. `obra.tsv:2–272`, `base.tsv:2–272`, `base.tsv:9`, `plano_c12_r.md:181–189`
- **Pouso pela L-099.** Há **0 IDs com `dono=obra` comprovado e 0 contradições confirmadas**. O bloqueio é o fechamento da atribuição por ID. A cópia traz o juiz booleano, incluindo a aceitação por existência no ramo legado. O `arquivo:linha` executado na obra `a88d2e46d` por ID fica **[nao verificado]**. `app/docs/LEIS.md:122`, `plano_c12_r.md:181–189`, `app/chamados/juizes.py:720`, `app/chamados/juizes.py:810–821`

A tabela segue a ordem dos TSVs. Contando o cabeçalho como linha 1, cada linha da tabela tem o mesmo número nos dois anexos. A direção usa `<` como base e `>` como obra no diff c10. `obra.tsv:1–272`, `base.tsv:1–272`, `diff_passivo_limpo.txt:5–1050`, `plano_c12_r.md:9`

```text
id	valor_obra	valor_base	direcao_c10	dono
2667	sim	nao	igual	[nao verificado]
2750	nao	sim	igual	[nao verificado]
2900	nao	sim	igual	[nao verificado]
3499	sim	nao	igual	[nao verificado]
3828	sim	nao	igual	[nao verificado]
3964	sim	nao	igual	[nao verificado]
4064	sim	nao	igual	[nao verificado]
4518	nao	sim	igual	[nao verificado]
4618	nao	sim	igual	[nao verificado]
4634	nao	sim	igual	[nao verificado]
4635	nao	sim	igual	[nao verificado]
4637	nao	sim	igual	[nao verificado]
4755	nao	sim	igual	[nao verificado]
4898	nao	sim	igual	[nao verificado]
4939	sim	nao	igual	[nao verificado]
4995	nao	sim	igual	[nao verificado]
6034	nao	sim	igual	[nao verificado]
6258	nao	sim	igual	[nao verificado]
6369	sim	nao	igual	[nao verificado]
6373	sim	nao	igual	[nao verificado]
7009	sim	nao	igual	[nao verificado]
7747	nao	sim	igual	[nao verificado]
8746	nao	sim	igual	[nao verificado]
8973	sim	nao	igual	[nao verificado]
9310	sim	nao	igual	[nao verificado]
9716	sim	nao	igual	[nao verificado]
9886	sim	nao	igual	[nao verificado]
10208	sim	nao	igual	[nao verificado]
10995	nao	sim	igual	[nao verificado]
11067	sim	nao	igual	[nao verificado]
11263	nao	sim	igual	[nao verificado]
11732	sim	nao	igual	[nao verificado]
11770	sim	nao	igual	[nao verificado]
11983	sim	nao	igual	[nao verificado]
11988	sim	nao	igual	[nao verificado]
12007	sim	nao	igual	[nao verificado]
12013	sim	nao	igual	[nao verificado]
12037	sim	nao	igual	[nao verificado]
12043	sim	nao	igual	[nao verificado]
12051	sim	nao	igual	[nao verificado]
12054	sim	nao	igual	[nao verificado]
12067	sim	nao	igual	[nao verificado]
12081	sim	nao	igual	[nao verificado]
12088	sim	nao	igual	[nao verificado]
12092	sim	nao	igual	[nao verificado]
12300	sim	nao	igual	[nao verificado]
12426	sim	nao	igual	[nao verificado]
12465	sim	nao	igual	[nao verificado]
12608	sim	nao	igual	[nao verificado]
13029	sim	nao	igual	[nao verificado]
13036	sim	nao	igual	[nao verificado]
13040	sim	nao	igual	[nao verificado]
13044	sim	nao	igual	[nao verificado]
13048	sim	nao	igual	[nao verificado]
13295	sim	nao	igual	[nao verificado]
13319	sim	nao	igual	[nao verificado]
14548	sim	nao	igual	[nao verificado]
14756	sim	nao	igual	[nao verificado]
14897	sim	nao	igual	[nao verificado]
14901	sim	nao	igual	[nao verificado]
15233	sim	nao	igual	[nao verificado]
15450	nao	sim	igual	[nao verificado]
15542	nao	sim	igual	[nao verificado]
15557	sim	nao	igual	[nao verificado]
15675	nao	sim	igual	[nao verificado]
15711	sim	nao	igual	[nao verificado]
15722	sim	nao	igual	[nao verificado]
15857	nao	sim	igual	[nao verificado]
15890	nao	sim	igual	[nao verificado]
16037	sim	nao	igual	[nao verificado]
16190	sim	nao	igual	[nao verificado]
16411	sim	nao	igual	[nao verificado]
20805	nao	sim	igual	[nao verificado]
20841	sim	nao	igual	[nao verificado]
20843	sim	nao	igual	[nao verificado]
20846	sim	nao	igual	[nao verificado]
20849	sim	nao	igual	[nao verificado]
20850	sim	nao	igual	[nao verificado]
20860	sim	nao	igual	[nao verificado]
20866	nao	sim	igual	[nao verificado]
20872	nao	sim	igual	[nao verificado]
20875	nao	sim	igual	[nao verificado]
20878	nao	sim	igual	[nao verificado]
20883	sim	nao	igual	[nao verificado]
20934	nao	sim	igual	[nao verificado]
20991	nao	sim	igual	[nao verificado]
21041	nao	sim	igual	[nao verificado]
21093	sim	nao	igual	[nao verificado]
21122	nao	sim	igual	[nao verificado]
21274	sim	nao	igual	[nao verificado]
21300	nao	sim	igual	[nao verificado]
22026	nao	sim	igual	[nao verificado]
22269	sim	nao	igual	[nao verificado]
23356	nao	sim	igual	[nao verificado]
23359	sim	nao	igual	[nao verificado]
24950	sim	nao	igual	[nao verificado]
25140	sim	nao	igual	[nao verificado]
25441	sim	nao	igual	[nao verificado]
25844	sim	nao	igual	[nao verificado]
25863	sim	nao	igual	[nao verificado]
26103	sim	nao	igual	[nao verificado]
26574	sim	nao	igual	[nao verificado]
26738	sim	nao	igual	[nao verificado]
26842	nao	sim	igual	[nao verificado]
26882	sim	nao	igual	[nao verificado]
26883	nao	sim	igual	[nao verificado]
26931	nao	sim	igual	[nao verificado]
26932	nao	sim	igual	[nao verificado]
26940	sim	nao	igual	[nao verificado]
27080	nao	sim	igual	[nao verificado]
27105	nao	sim	igual	[nao verificado]
27222	nao	sim	igual	[nao verificado]
27224	nao	sim	igual	[nao verificado]
27249	sim	nao	igual	[nao verificado]
27250	nao	sim	igual	[nao verificado]
27252	nao	sim	igual	[nao verificado]
27329	nao	sim	igual	[nao verificado]
27348	nao	sim	igual	[nao verificado]
27381	nao	sim	igual	[nao verificado]
27390	nao	sim	igual	[nao verificado]
27393	sim	nao	igual	[nao verificado]
27394	sim	nao	igual	[nao verificado]
27395	sim	nao	igual	[nao verificado]
27396	sim	nao	igual	[nao verificado]
27397	sim	nao	igual	[nao verificado]
27398	sim	nao	igual	[nao verificado]
27399	nao	sim	igual	[nao verificado]
27460	nao	sim	igual	[nao verificado]
27471	sim	nao	igual	[nao verificado]
27567	sim	nao	igual	[nao verificado]
27569	sim	nao	igual	[nao verificado]
27675	nao	sim	igual	[nao verificado]
29252	nao	sim	igual	[nao verificado]
29373	sim	nao	igual	[nao verificado]
29928	sim	nao	igual	[nao verificado]
31177	nao	sim	igual	[nao verificado]
31178	nao	sim	igual	[nao verificado]
31353	sim	nao	igual	[nao verificado]
31418	nao	sim	igual	[nao verificado]
31464	sim	nao	igual	[nao verificado]
31833	nao	sim	igual	[nao verificado]
31938	sim	nao	igual	[nao verificado]
31942	sim	nao	igual	[nao verificado]
32340	sim	nao	igual	[nao verificado]
32652	sim	nao	igual	[nao verificado]
32684	nao	sim	igual	[nao verificado]
33509	sim	nao	igual	[nao verificado]
33585	sim	nao	igual	[nao verificado]
33586	sim	nao	igual	[nao verificado]
33654	sim	nao	igual	[nao verificado]
33727	sim	nao	igual	[nao verificado]
33772	sim	nao	igual	[nao verificado]
33818	sim	nao	igual	[nao verificado]
33819	sim	nao	igual	[nao verificado]
33930	sim	nao	igual	[nao verificado]
33931	sim	nao	igual	[nao verificado]
33956	sim	nao	igual	[nao verificado]
33978	sim	nao	igual	[nao verificado]
33979	sim	nao	igual	[nao verificado]
34040	sim	nao	igual	[nao verificado]
34191	sim	nao	igual	[nao verificado]
34504	nao	sim	igual	[nao verificado]
34578	nao	sim	igual	[nao verificado]
34672	sim	nao	igual	[nao verificado]
34807	nao	sim	igual	[nao verificado]
35281	nao	sim	igual	[nao verificado]
35300	sim	nao	igual	[nao verificado]
35529	sim	nao	igual	[nao verificado]
35844	nao	sim	igual	[nao verificado]
35960	nao	sim	igual	[nao verificado]
36073	sim	nao	igual	[nao verificado]
36075	sim	nao	igual	[nao verificado]
36147	nao	sim	igual	[nao verificado]
36389	nao	sim	igual	[nao verificado]
36412	sim	nao	igual	[nao verificado]
37232	sim	nao	igual	[nao verificado]
37233	sim	nao	igual	[nao verificado]
37383	sim	nao	igual	[nao verificado]
37384	sim	nao	igual	[nao verificado]
38129	nao	sim	igual	[nao verificado]
38151	sim	nao	igual	[nao verificado]
38161	sim	nao	igual	[nao verificado]
38291	nao	sim	igual	[nao verificado]
38430	nao	sim	igual	[nao verificado]
38431	nao	sim	ausente	[nao verificado]
38829	nao	sim	igual	[nao verificado]
38875	sim	nao	igual	[nao verificado]
38967	sim	nao	igual	[nao verificado]
39009	nao	sim	igual	[nao verificado]
39571	nao	sim	igual	[nao verificado]
39772	nao	sim	igual	[nao verificado]
40000	sim	nao	igual	[nao verificado]
40151	nao	sim	igual	[nao verificado]
40199	sim	nao	igual	[nao verificado]
40200	sim	nao	igual	[nao verificado]
40233	nao	sim	igual	[nao verificado]
40435	nao	sim	igual	[nao verificado]
40726	sim	nao	igual	[nao verificado]
41013	sim	nao	igual	[nao verificado]
41355	nao	sim	igual	[nao verificado]
42486	sim	nao	igual	[nao verificado]
42487	nao	sim	igual	[nao verificado]
42502	sim	nao	igual	[nao verificado]
42634	nao	sim	igual	[nao verificado]
42772	nao	sim	igual	[nao verificado]
43443	sim	nao	igual	[nao verificado]
43581	nao	sim	igual	[nao verificado]
43630	sim	nao	igual	[nao verificado]
43843	sim	nao	igual	[nao verificado]
43879	sim	nao	igual	[nao verificado]
43880	sim	nao	igual	[nao verificado]
44046	sim	nao	igual	[nao verificado]
44366	nao	sim	igual	[nao verificado]
44430	nao	sim	igual	[nao verificado]
44662	nao	sim	igual	[nao verificado]
44757	sim	nao	igual	[nao verificado]
44758	sim	nao	igual	[nao verificado]
45046	sim	nao	igual	[nao verificado]
45200	nao	sim	igual	[nao verificado]
45221	sim	nao	igual	[nao verificado]
45222	sim	nao	igual	[nao verificado]
45225	nao	sim	igual	[nao verificado]
45601	sim	nao	igual	[nao verificado]
45738	nao	sim	igual	[nao verificado]
45819	sim	nao	igual	[nao verificado]
45884	sim	nao	igual	[nao verificado]
45885	sim	nao	igual	[nao verificado]
45991	sim	nao	igual	[nao verificado]
45999	nao	sim	igual	[nao verificado]
46025	nao	sim	igual	[nao verificado]
46434	sim	nao	igual	[nao verificado]
46435	nao	sim	igual	[nao verificado]
46753	sim	nao	igual	[nao verificado]
47144	nao	sim	igual	[nao verificado]
48752	nao	sim	igual	[nao verificado]
49126	sim	nao	igual	[nao verificado]
50079	nao	sim	igual	[nao verificado]
50080	nao	sim	igual	[nao verificado]
50663	nao	sim	igual	[nao verificado]
50756	nao	sim	igual	[nao verificado]
50801	sim	nao	igual	[nao verificado]
51086	sim	nao	igual	[nao verificado]
51892	nao	sim	igual	[nao verificado]
52239	nao	sim	igual	[nao verificado]
53174	nao	sim	igual	[nao verificado]
53446	sim	nao	igual	[nao verificado]
53898	nao	sim	igual	[nao verificado]
54223	nao	sim	igual	[nao verificado]
54583	sim	nao	igual	[nao verificado]
54584	nao	sim	igual	[nao verificado]
54789	sim	nao	igual	[nao verificado]
54797	nao	sim	igual	[nao verificado]
57517	nao	sim	igual	[nao verificado]
57990	nao	sim	igual	[nao verificado]
58113	nao	sim	igual	[nao verificado]
58122	sim	nao	igual	[nao verificado]
58552	nao	sim	igual	[nao verificado]
58762	nao	sim	igual	[nao verificado]
59061	sim	nao	igual	[nao verificado]
59063	nao	sim	igual	[nao verificado]
59092	nao	sim	igual	[nao verificado]
59123	sim	nao	igual	[nao verificado]
59680	nao	sim	igual	[nao verificado]
60524	nao	sim	igual	[nao verificado]
60593	nao	sim	igual	[nao verificado]
60596	nao	sim	igual	[nao verificado]
60872	nao	sim	igual	[nao verificado]
61136	sim	nao	igual	[nao verificado]
61184	nao	sim	igual	[nao verificado]
62031	nao	sim	igual	[nao verificado]
63358	nao	sim	igual	[nao verificado]
```

_10558 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
