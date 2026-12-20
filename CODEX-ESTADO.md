# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 12:27** · publicado em **20/12/2026 12:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 12:27 · sessao 06ae6a62d352 · ORFAS-VOLTOU · sonda · origem=Code

RESUMO: abre | proximo: RED da entrega administrativa das respostas vivas sem formulario proprio | onde: app/chamados/services/fio.py:260

## 1. O contador continua subindo

As referências aos anexos e ao DADO RASPADO usam as linhas do texto fornecido na solicitação, contadas a partir de `sonda_leitura`.

| Medida | 18/12 | Hoje | Variação | Fonte |
|---|---:|---:|---:|---|
| Universo | 4.758 | 4.930 | **+172** | x_2:4; DADO RASPADO:4 |
| Colaboradores | 215 | 222 | +7 | mesmas fontes |
| Disputas | 215 | 222 | +7 | mesmas fontes |
| Respondidas | 353 | 373 | +20 | x_2:7; DADO RASPADO:7 |
| Validadas | 4 | 4 | 0 | mesmas fontes |
| Mudas vivas | 4.011 | 4.163 | +152 | x_2:11; DADO RASPADO:11 |
| Mudas mortas | 394 | 394 | 0 | mesmas fontes |
| Respondidas vivas | 349 | 369 | +20 | mesmas fontes |
| Pais abertos | 150 | 156 | +6 | x_2:13; DADO RASPADO:13 |
| Pais em análise | 21 | 21 | 0 | mesmas fontes |
| `sem_pai` | 44 | 45 | +1 | mesmas fontes |

| Motivo | 18/12 | Hoje | Crescimento |
|---|---:|---:|---:|
| `saida_sem_entrada` | 1.273 | 1.334 | +61 |
| `intervalo_volta` | 1.232 | 1.263 | +31 |
| `intervalo_saida` | 1.202 | 1.234 | +32 |
| `orfao_14h` | 1.051 | 1.099 | +48 |

Fonte: x_2:6; DADO RASPADO:6.

O crescimento está nos fatos de novembro (+1) e dezembro (+171). Entre as respondidas, `indefinida` caiu de 209 para 197 e `furo` subiu de 99 para 131. Fonte: x_2:5,8; DADO RASPADO:5,8.

**O universo cresceu 3,6%.** Das órfãs atuais, 174 nasceram desde o pouso da fatia 2, envolvendo 38 colaboradores. Quantos colab-dias distintos representam e quais perguntas antigas saíram do universo estão [nao verificado]. DADO RASPADO:63. [nao verificado]

O contador mede perguntas dos quatro motivos, sem FK de destino, em disputa aberta e sem carimbo de materialização. A vitalidade é julgada separadamente. `app/chamados/reconciliador.py:1951–1972`.

O rótulo `sem_pai` merece cuidado. `chamado_pai_da_defesa_1` devolve `None` tanto na ausência do pai quanto quando ele está encerrado. A distribuição real dos 45 entre essas situações está [nao verificado]. `app/chamados/services/disputa_emissao.py:2243–2248`.

### Caso de origem

| Pergunta | Resposta do corte | Estado hoje | Destino |
|---|---|---|---|
| 72012 | 08:00 | Respondida, sem validação | Nulo |
| 72013 | 12:00 | Respondida, sem validação | Nulo |
| 72014 | 13:00 | Respondida, sem validação | Nulo |
| 72015 | 17:00 | Respondida, sem validação | Nulo |

As quatro continuam na disputa 8979, aberta, com pai 45261 aberto e veredito `furo`. Fonte: x_1; x_2:16–19; DADO RASPADO:16–19.

A medida nominal de 18/12 já demonstrava formulário de validação disponível para as quatro, na competência aberta. O acesso hoje e a execução efetiva do POST permanecem [nao verificado]. x_4:3–6.

## 2. Estado dos três objetivos do corte

| Objetivo de `app/docs/CORTES.md:774` | Estado comprovado |
|---|---|
| **1. Estancar o nascimento** | **Falta.** O escritor ainda aceita destino nulo e o emissor tenta reatar depois do INSERT. `app/chamados/models.py:3674–3700`; `app/chamados/services/disputa_emissao.py:480–521`. |
| **2. Destinar o estoque** | **Parcial.** Existem validação administrativa, encerramento por absolvição, encerramento pela lâmpada e lista administrativa. A cobertura integral está pendente. `app/chamados/services/fio.py:405–445,845–882`; `app/chamados/reconciliador.py:680–760,1372–1426`; `app/chamados/services/vigia_fio.py:202–278`. |
| **3. Pai e disputa com um estado** | **Falta.** Há C7 e tratamento nos dois sentidos, porém os receivers admitem recusa e falha independente. `app/chamados/models.py:2137–2146`; `app/chamados/signals.py:20–55,97–128`. |

**Fatia 1.** A porta nominal já existia. `chamado_que_lista` apresenta a pergunta sem destino no cartão do pai, e o POST confere essa mesma âncora. Há teste de materialização sem destino. `app/chamados/services/fio.py:98–118,845–882`; `app/chamados/tests/test_materializar_sem_destino.py:36–45`.

A correção mais abrangente proposta em x_3 continua faltando no produtor dos cartões. `_carga_disputas_do_fio` inclui apenas as disputas abertas eleitas no corpo do fio. Uma concorrente aberta pode ficar de fora. `app/chamados/services/fio.py:260–276,324–349`.

**Fatia 2.** Comprovada na cópia e registrada como no ar desde 19/12 às 02:33. A trilha grava `destino_no_nascimento` e o resultado da tentativa imediata. A sonda encontrou zero nascimento sem o campo. `app/docs/BACKLOG.md:2261`; `app/chamados/models.py:3692–3696`; `app/chamados/services/disputa_emissao.py:490–519`; DADO RASPADO:20.

**Vigia.** O produtor da contagem existe. A publicação no ESTADO e RELATO continua registrada na obra própria `VIGIA-ORFAS-NO-ESTADO`. `app/chamados/management/commands/reconciliar_chamados.py:113–114,132–133`; `app/docs/BACKLOG.md:2206`.

PRONTO do corte ainda vermelho pela subida do contador. DIFF de dinheiro e smoke atual das quatro respostas [nao verificado]. `app/docs/CORTES.md:775`.

## 3. Nascimentos sem destino

Dos 961 nascimentos, 474 tiveram destino inicialmente nulo, equivalentes a 49,3%. A decomposição abaixo usa a trilha da fatia 2. DADO RASPADO:20–62.

### 3.1. Grupo que segue pela pergunta de escolha ou cadastro

| Motivo | Perguntas | Pessoas distintas por motivo | Ramo |
|---|---:|---|---|
| `batida_fora_escala_grave` | 165 | Pelo menos 69 | Escolha |
| `foto_ausente` | 99 | Pelo menos 59 | Escolha |
| `sem_posto` | 3 | Pelo menos 1 | Posto |
| `device_comprometido` | 3 | Pelo menos 2 | Escolha |
| **Total** | **270** | União [nao verificado] | `nao_tentou` |

Fontes: DADO RASPADO:21–62; `app/chamados/catalogo/perguntas.py:36–40,82–110`.

Esses motivos ficam fora dos dois conjuntos que derivam destino. `_ch_dest` começa nulo e a emissão pode chegar a `abrir` ou `abrir_conversa`. O reate imediato é restrito aos quatro motivos do dia. `app/chamados/models.py:4617,4660–4661`; `app/chamados/services/disputa_emissao.py:414–479,490`.

A escolha possui tratamento próprio no materializador. Pergunta viva, muda e em disputa aberta aparece no app, inclusive sem destino. Uma resposta pode chegar ao admin pelo cartão do pai. `app/chamados/services/materializacao.py:2184–2195`; `app/chamados/services/pergunta_no_app.py:44–80,106–119`; `app/chamados/services/fio.py:98–118,380–386`.

Dos 270, 191 estão em `concorde`, 37 em `fato_sem_previsao`, 33 em `furo`, 3 em `cobrado`, 2 em `discordante`, 2 em `cobranca_indevida` e 2 sem veredito. DADO RASPADO:21–62.

Esses vereditos sozinhos são insuficientes para decidir a cobrança. C6 também lê resposta, tranca, decisão humana, teto e testemunha. Quantas dessas 270 têm efetivamente app, validação ou lista está [nao verificado]. `app/chamados/juizes.py:1595–1688`.

### 3.2. Grupo dos quatro motivos do vigia

| Motivo | Recusou e segue sem destino | Ligou | Recusou com destino | Encerrou | Total |
|---|---:|---:|---:|---:|---:|
| `saida_sem_entrada` | 71 | 2 | 1 | 2 | 76 |
| `orfao_14h` | 47 | 5 | 0 | 0 | 52 |
| `intervalo_saida` | 34 | 5 | 1 | 0 | 40 |
| `intervalo_volta` | 32 | 4 | 0 | 0 | 36 |
| **Total** | **184** | **16** | **2** | **2** | **204** |

Fonte: DADO RASPADO:21–62.

- **Saída sem entrada e órfão 14h.** Passam pelo derivador obrigatório dos motivos que precisam de chamado de destino. `app/chamados/services/disputa_emissao.py:435–449`.
- **Intervalos.** Deduplicam pelo dia e também pedem a resolvedora ao derivador. `app/chamados/services/disputa_emissao.py:416–434`.
- **Recusou e segue sem destino.** Nasce primeiro, depois o reate percorre derivação, histórico, C1 e C2. As recusas deixam a pergunta gravada. A primeira guarda que recusou em cada ocorrência está [nao verificado]. `app/chamados/services/disputa_emissao.py:471–521`; `app/chamados/reconciliador.py:1999–2111`.
- **Ligou.** O tratamento imediato conseguiu registrar destino. `app/chamados/services/disputa_emissao.py:497–519`.
- **Encerrou.** Existe o ramo C1 que carimba sem costurar, com teste específico do resultado. `app/chamados/tests/test_emissao_reata_orfa.py:197–217`.
- **Recusou com destino.** A trilha registra retorno e destino separadamente. O caminho exato que produziu as duas ocorrências está [nao verificado]. `app/chamados/services/disputa_emissao.py:513–519`.

As 184 recusadas que seguiram sem destino se distribuem assim.

| Veredito | Quantidade | Destinação já escrita |
|---|---:|---|
| `indefinida` | 92 | App se exigível e viva. Lista quando houver assinatura administrativa aplicável. |
| `furo` | 76 | Cobrança do marco devido, preservando pergunta de intervalo. |
| `concorde` | 7 | Encerramento quando o próprio fato estiver resolvido. Resposta viva pode ainda exigir validação. |
| `discordante` | 9 | Destinação pelo dono da divergência. |

Fontes: DADO RASPADO:21–62; `app/docs/LEIS.md:83,122,124,151`; `app/chamados/juizes.py:1619–1665`; `app/chamados/services/tarefa_do_dia.py:307–350`.

A maior classe isolada é `saida_sem_entrada`, recusou, `indefinida`, com 41 perguntas de 30 pessoas. Dias distintos e pessoas realmente sem qualquer porta [nao verificado]. DADO RASPADO:23.

### 3.3. Menor mudança admissível na origem

O ponto de escrita é `PerguntaDisputa._nascer`, sob a trava do colaborador e antes de `save(force_insert=True)`. O retorno regular de recusa já existe e é propagado pelo emissor. `app/chamados/models.py:3455–3469,3488–3506,3674–3685`; `app/chamados/services/disputa_emissao.py:480–483,767–778`.

O recorte mínimo é a pergunta nova dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, com recusa somente quando a autoridade existente comprovar a dispensa da cobrança ou a sua destinação legítima por outra porta. Preservar o contrato da conversa, da declaração e das perguntas de escolha. `app/chamados/models.py:3443–3451,4660–4661`; `app/chamados/services/declaracao_texto.py:403–406`; `app/docs/LEIS.md:83,122,124,151`.

Há um caso concreto para o primeiro RED. O teste atual exige que o veto `FURO_PRE_ADOCAO` impeça o chamado, mas ainda conserve a pergunta órfã. A regra de cobrança já está decidida pela origem. `app/chamados/tests/test_emissao_reata_orfa.py:183–195`; `app/chamados/reconciliador.py:998–1114`.

**Uma guarda universal `chamado_destino is None` seria incorreta.** Ela alcançaria as escolhas e poderia eliminar a cobrança exigível que hoje chega pelo app. Também retiraria o insumo de publicação da C11. `app/chamados/services/pergunta_no_app.py:44–80,106–119`; `app/chamados/services/tarefa_do_dia.py:347–350`; `app/escala/services/cadastro_realidade.py:549–599`.

A menor mudança deve reutilizar os vetos existentes cuja resposta já autoriza recusar o nascimento. Para as demais recusas de C2, falta demonstrar o destino que sobra. O retorno falso do reate, isoladamente, não fornece essa prova. `app/chamados/reconciliador.py:1999–2095`; `app/docs/CORTES.md:776`.

## 4. ENTRADA-DE-OBRA das fatias restantes

Aplicam-se as três perguntas de `CLAUDE.md:233–239` e a quarta, vigente pelo corte de `app/docs/CORTES.md:855`. A unidade da medida é pessoa e colab-dia afetados pela classe.

| Fatia | Já faz? | Quanto afeta | Cabe na origem? | Depende de juiz em obra? | Decisão |
|---|---|---|---|---|---|
| Entrega nominal 72012–72015 | Sim, formulário comprovado em 18/12. | 1 pessoa, 1 dia. | Porta existente. | O38 se houver problema na efetiva validação. | **Não abre isoladamente.** Smoke pelo pai 45261. |
| Entrega das respondidas vivas sem formulário próprio | Parcial. | 66 perguntas, 20 pessoas, 31 dias na competência aberta, em 18/12. | Sim, produtor administrativo do fio. | Independente para corrigir seleção de cartões. O38 possui a validação e o seu resultado. | **Abre a fatia de entrega**, começando pelo RED do leitor. |
| Estancar o nascimento | Parcial. | 174 perguntas novas no universo atual, 38 pessoas. Dias e incidência específica da ausência de porta [nao verificado]. | Sim, escritor único. | DIA se alterar identidade do dia. Q-VIVAS se alterar julgamento de vitalidade. | Continua pendente sob o corte atual. Falta estratificar a recusa admissível antes de liberar a guarda geral. |
| Encerrar mudas já resolvidas | Sim, há consumidores próprios. | No residual aberto, 54 perguntas de 13 pessoas e 28 dias. Nenhuma reconhecida pelos leitores de absolvição ou encerramento pela lâmpada. | Consumidores existentes. | Q-VIVAS, ABSOLVIDA e DIA. | **Não abre encerramento em massa.** |
| Resíduo mudo, trancado e sem lista | Parcial. | 52 perguntas, 12 pessoas, 27 dias na competência aberta. | Lista administrativa existente, quando o dono reconhecido permitir. | Juiz do dono e tranca. | Entregar o residual ao admin/DP pela porta cabível. Classe estrutural específica [nao verificado]. |
| Pai e disputa | Parcial. | 45 `sem_pai`. Quantos efetivamente inconsistentes e seus dias [nao verificado]. | Sim, agregado da disputa. | RAIZ-DA-DISPUTA e REABRIR. | **Fatia da dona RAIZ-DA-DISPUTA.** |

Fontes por linha:

- Nominal e entrega residual: x_4:3–6,30,33,41–44,51–56; `app/chamados/services/fio.py:260–276,405–445`; `app/docs/BACKLOG.md:1499`.
- Nascimento: DADO RASPADO:63; `app/chamados/models.py:3476–3700`; `app/docs/BACKLOG.md:1722,1929`.
- Mudas e lista: x_4:16–30,37–40; `app/chamados/reconciliador.py:829,1372–1426`; `app/chamados/services/vigia_fio.py:202–278`; `app/docs/BACKLOG.md:2741`.
- Pai: DADO RASPADO:13; `app/chamados/signals.py:20–55,97–128`; `app/docs/BACKLOG.md:2620,3331`.

A medida das 66 justifica investigar e corrigir a classe sem entrega própria. A atribuição das 66 especificamente ao filtro da disputa eleita permanece [nao verificado]. O RED deve comprovar o defeito concreto antes da alteração, preservando as recusas legítimas de validação. `CLAUDE.md:22–25`; `app/chamados/services/fio.py:260–276,380–386`.

### Saída dos demais restos

- **4.071 no app**, 157 pessoas e 1.279 dias. Prosseguem pela cobrança existente.
- **188 com validação**, 22 pessoas e 69 dias. Prosseguem pela validação administrativa.
- **39 respondidas sem porta própria em competência exportada**, até oito pessoas pela soma dos grupos, seguem para apreciação do DP pela regra da competência. Valor exportado indevidamente [nao verificado].
- **335 mudas em competência exportada sem lista**, 57 pessoas e 190 dias. Lista ao DP para exame do passivo. A prova de fato resolvido continua faltando.
- **84 instantes sem texto**, dos quais 82 em competência entregue, 10 pessoas e 38 dias, e duas perguntas de uma pessoa e um dia com porta L-130 admissível. A L-130 já determina o tratamento do estoque.

Fontes: x_4:7–15,31–36; `app/docs/LEIS.md:124,153,160–161`.

## 5. Brief da fatia que abre

**Unidade** — resposta viva em competência aberta, sem formulário administrativo próprio, preservando sua identidade e a autoridade de validação. `app/docs/CORTES.md:773–776`; `app/chamados/services/fio.py:380–445`.

**Padrão** — Single Source of Truth para a leitura e Single Writer Principle para a validação. `app/docs/GLOSSARIO.md:11–12`.

### Arquivos, leitores e escritores

| Papel | Endereço |
|---|---|
| Eleição do cabeçalho e carga do corpo | `app/chamados/services/fio.py:260–276,298–358` |
| Âncora única da pergunta | `app/chamados/services/fio.py:98–118` |
| Guarda e leitor do formulário disponível | `app/chamados/services/fio.py:380–445` |
| Formulário existente | `app/templates/chamados/partials/modal_fio.html:285–322` |
| Detalhe local | `app/chamados/views.py:516–535`; `app/templates/chamados/partials/_pergunta_card.html:54–108` |
| Fio completo | `app/chamados/views.py:694–732` |
| POST administrativo | `app/chamados/services/fio.py:845–882` |
| Escritor da validação | `app/chamados/services/validacao.py:705–842` |
| Escritor da materialização | `app/chamados/services/materializacao.py:2098–2236` |

O menor recorte de código proposto é fazer o corpo administrativo receber as respostas vivas das disputas concorrentes que pertencem à âncora correta, reutilizando o formulário e o POST existentes. `app/chamados/services/fio.py:260–276,331–349,380–386,845–882`.

### Casos RED e mutantes

| Caso RED | Resposta da regra | Mutante que deve morrer |
|---|---|---|
| Quatro perguntas do caso de origem no pai vivo | As quatro aparecem e oferecem validação quando admissíveis. `app/docs/CORTES.md:773` | Excluir perguntas de destino nulo. |
| Duas disputas abertas sob o mesmo pai, respostas em ambas | O administrador alcança cada resposta viva pela sua identidade e âncora. `app/chamados/services/fio.py:98–118,260–276` | Restaurar o filtro exclusivo pela disputa eleita. |
| Cartão de outro chamado ou colaborador | POST recusado. `app/chamados/services/fio.py:858–882` | Retirar a conferência da âncora. |
| Pergunta morta, bloqueada ou já validada | A guarda existente impede validação indevida. `app/chamados/services/fio.py:380–386,430–443` | Liberar todo formulário com resposta. |
| Acesso ao GET sem decisão humana | Nenhuma batida materializada. `app/docs/CORTES.md:776` | Invocar materialização pela exposição do cartão. |
| Validação legítima das horas, inclusive o par do intervalo | Passa pelo escritor existente e respeita a guarda do par. `app/chamados/services/validacao.py:657–705,827–842` | Plantar uma metade indevidamente ou contornar a validação. |

Bases existentes: `app/chamados/tests/test_validar_pergunta_listada.py:75–83,145–175`; `app/chamados/tests/test_materializar_sem_destino.py:36–45`.

### REDs necessários para a fatia posterior do nascimento

| Caso | Resultado exigido |
|---|---|
| Veto legítimo de pré-adoção | Recusa regular quando a regra dispensa a cobrança. `app/chamados/tests/test_emissao_reata_orfa.py:183–195`. |
| Chamado admissível do mesmo fato | Pergunta nova com destino correto. `app/chamados/tests/test_emissao_reata_orfa.py:111–127`. |
| Furo exclusivamente de intervalo | Cobrança do colaborador preservada e dia pagável. `app/docs/LEIS.md:83`. |
| Escolha e conversa legítimas | Preservar nascimento e acesso existentes. `app/chamados/models.py:3443–3451`; `app/chamados/catalogo/perguntas.py:82–110`. |
| Fato repetido ou resposta anterior | Reuso canônico e preservação da resposta. `app/chamados/models.py:3560–3666`; `app/docs/LEIS.md:153`. |
| Recusa de todos os filhos da emissão | Sem disputa vazia. Batida de origem preservada. `app/chamados/services/disputa_emissao.py:767–778`; `app/api/views.py:757`; `app/ponto/services/triagem_batida.py:747`. |

Mutantes obrigatórios do nascimento: recusar toda FK nula, ignorar o veto, retirar a guarda de identidade, descartar o retorno da recusa e liberar push para filho recusado. O contrato de emissão e sua trilha são as testemunhas. `app/chamados/services/disputa_emissao.py:480–519,767–782`; `app/chamados/models.py:3674–3700`.

### Cruzamento com obras vivas

| Obra | Arquivos ou autoridade compartilhada | Encaixe |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | `models.py`, `disputa_emissao.py`, juiz de `ponto/turnos.py:3027` | Toda mudança de identidade do dia pertence à DIA. `app/docs/BACKLOG.md:1929`; `app/docs/CORTES.md:779–782`. |
| REABRIR-QUESTIONARIO-DESTRUTIVO | `models.py`, `disputa_emissao.py:1801,1987` | Preservação de resposta, reabertura e recobrança na porta da família chamado. `app/docs/BACKLOG.md:3331`. |
| Q-VIVAS | `raiox.py:65–89`, `cobranca.py:221–237`, `janela_colab.py:63`, `veredito_celula.py:204–209` | Mudança de julgamento da vitalidade vai à dona. O escritor do veredito já refina candidatas pelo C6. `app/docs/BACKLOG.md:1722`. |
| O38 | `fio.py`, `validacao.py:705` | Motivo da validação sem batida e retorno administrativo pertencem à O38. `app/docs/BACKLOG.md:1499`. |
| ABSOLVIDA-PELA-FOLGA | `fio.py:1313`, identidade do fato e consumidor de absolvição | Absolvição pelo dia errado pertence à ABSOLVIDA. `app/docs/BACKLOG.md:2741`. |
| RAIZ-DA-DISPUTA | `models.py:2137–2148`, `signals.py`, `disputa_emissao.py` | Agregado, fechamento consistente e disputa vazia. `app/docs/BACKLOG.md:2620`. |

A certificação inclui RED pela porta real, mutantes e DIFF dos dias que mudarem antes do pouso. Nenhum juiz novo é necessário para a fatia de entrega administrativa. `CLAUDE.md:22–29,17

[truncado em 20000 de 20608 caracteres]

## 20/12 12:27 · sessao ee30c4932d2b · ROTULO-APLICADA-SEM-BATIDA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir a apresentação integral do encerramento, a promessa da Pauta e o custo da leitura da tranca | onde: app/chamados/services/explicador.py:105

## Achados bloqueantes

### B1 — BLOQUEIA — O resumo e a área de ação do modal ainda se contradizem

Contraexemplo concreto. Uma disputa aberta contém uma pergunta muda de dia trancado, exatamente como a fixture de `test_RED_muda_trancada_encerrada_no_cartao_e_no_modal`. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347`

- O explicador informa encerramento sem resposta e «Nada a fazer». `app/chamados/services/explicador.py:105-113`
- O carregador inclui as perguntas da disputa aberta na área de ação, inclusive as mortas pelo C6. `app/chamados/services/fio.py:330-347`
- Essa área continua exibindo «Aguardando resposta do colaborador». `app/templates/chamados/partials/modal_fio.html:356-358`

O RED procura a ausência de `Aguardando o COLABORADOR`, frase da gaveta. A frase contraditória da área de ação tem outra grafia e escapa à asserção. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:347`

Na respondida de dia trancado há outra manifestação da contradição. A gaveta declara encerramento, enquanto a área de ação pode oferecer Validar e Rejeitar. A guarda do formulário admite, por exemplo, uma escolha respondida sem validação e sem pendência administrativa. `app/chamados/services/explicador.py:117-124`, `app/chamados/services/fio.py:380-386`, `app/templates/chamados/partials/modal_fio.html:285-338`

### B2 — BLOQUEIA — A entrega à Pauta do DP não está garantida

Contraexemplo concreto. Uma disputa tem uma pergunta respondida de 29/09 e outra viva de 22/10, ambas no mesmo chamado-container. Tranca-se a competência 10, com corte no dia 21.

O explicador promete que a primeira resposta vai para a Pauta. Contudo, a competência do chamado segue o fato mais recente e a segunda pergunta impede o fechamento da disputa. Sem outros chamados ou disputas a encerrar, `acoes=0` e o processo de publicação retorna antes de escrever a Pauta. `app/chamados/services/explicador.py:119-124`, `app/chamados/juizes.py:2642-2677`, `app/chamados/services/competencia_trancada.py:101-110,174-193,305-312`

Há ainda duas saídas adicionais sem publicação da resposta individual:

- Pauta anterior ainda viva para a competência: devolve seu ID sem atualizar o conteúdo.
- Ausência de superusuário ativo para assinar: retorna `None`.

`app/chamados/services/competencia_trancada.py:241-261`

O teste novo confere a promessa textual e a liberação pelo C7. Ele cria diretamente `PeriodoFechado` e nunca exige a Pauta correspondente. O teste antigo que efetivamente verifica a publicação cobre o caso favorável. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:83-86,421-454`, `app/chamados/tests/test_competencia_trancada.py:140-162`

### B3 — BLOQUEIA — A volta 3 acrescenta consultas por pergunta trancada no render

O memo do C6 guarda o resultado de vitalidade. O resultado negativo da procura por toque administrativo tem outra política de memoização e é consultado novamente. `app/chamados/juizes.py:968-981,1382-1418`

O explicador acrescentou uma chamada avulsa ao C20 tanto na muda encerrada quanto na respondida. Cada pergunta trancada sem toque administrativo pode pagar novamente de duas a cinco consultas da trilha e dos respectivos vínculos. `app/chamados/services/explicador.py:107-123`, `app/chamados/juizes.py:1111-1118,1450-1507`

O teste de cinco consultas usa duas perguntas já validadas. Portanto, passa ao largo dos ramos novos que consultam a tranca. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`, `app/chamados/models.py:3714-3722`

### B4 — BLOQUEIA — Pergunta carimbada sem resposta continua entrando na categoria «desta resposta»

Contraexemplo concreto. A calibração da âncora retrata uma pergunta muda de âncora enquanto a disputa conserva outro motivo. O produtor real chama `remover_motivo`, que grava `VIA_MOTIVO_RETRATADO` e preserva o texto vazio. A existência dessa classe é coberta pelo teste da calibração. `app/escala/signals.py:168-182`, `app/chamados/models.py:2540-2569,3974-3984`, `app/escala/tests/test_signal_ancora.py:38-41,61-73`

A pergunta carimbada entra em `RESOLVIDA`, passa pelo ramo verdadeiro de identidade, recebe `prova_batida=False` e acaba contabilizada como «sem prova de batida desta resposta». Nenhuma resposta existiu. `app/chamados/models.py:3718-3722`, `app/chamados/juizes.py:776-789`, `app/chamados/services/explicador.py:139-155`, `app/chamados/services/desenlace.py:72-80`

A cura da volta 3 alcança a muda sem carimbo. Falta contemplar o encerramento carimbado sem resposta.

### B5 — BLOQUEIA — A pendência administrativa pode ocultar uma batida comprovável

Contraexemplo concreto. Uma resposta de 13:00 sem régua identificável planta pelo motivo e acende a pendência de conferência do tipo. Esse comportamento tem produtor e teste próprios. `app/chamados/tests/test_hx_tipo_pelo_marco.py:124-136`, `app/chamados/services/materializacao.py:729-744,1554-1562,1684-1694,1746-1750`

O explicador retorna antecipadamente `pendencia_admin`, com a mensagem de que o sistema não plantou a batida, antes de consultar o juiz de materialização. Se C7 permite fechar, esse item entra em «sem prova de batida desta resposta», mesmo quando a batida está presente e pode ser identificada pelo juiz. `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:67-80`, `app/chamados/juizes.py:816-821`

A mensagem precisa preservar simultaneamente a existência da batida e a pendência de conferência.

## Achados de fila

| Achado | Contraexemplo concreto |
|---|---|
| **F1 — FILA — Escolha com motivo genérico** | Uma confirmação de presença legítima aparece como «Encerrada: encerrada sem prova de batida desta resposta». O motivo poderia explicar que a escolha resolve por decisão. `app/chamados/catalogo/perguntas.py:87-98`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:293-308` |
| **F2 — FILA — Repetição entre cartões** | Uma disputa com container A e destino B fornece a mesma explicação aos dois cartões. Ambos exibem o item encerrado sem prova. `app/chamados/services/fio.py:161-182,319-349,558-573` |
| **F3 — FILA — Contagem positiva omitida** | Uma batida comprovada, uma recusa e uma resolução por outra via resultam numa frase que enumera a recusa e a outra via. A batida comprovada fica sem contagem visível pela condição da linha 77. `app/chamados/services/desenlace.py:74-94`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:258-277` |
| **F4 — FILA — Registro documental incompleto** | O registro C20 enumera seus leitores e omite o explicador, o Resolver e o leitor em lote do calendário. `app/core/juizes.py:159-164`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379-384` |

A incidência desses casos no acervo de produção está [nao verificado].

## 1. Ramos verdadeiros do juiz

| Ramo | Testemunha de batida viva desta resposta | Fundamento |
|---|---|---|
| `slot` | Sim, pelo slot | Colaborador, tipo, janela e ausência de retratação. `app/chamados/juizes.py:241-253,887-890` |
| `slot_vinculada` | Sim, pelo vínculo e horário | Batida vinculada, viva e na janela. `app/chamados/juizes.py:256-287,816-821` |
| `lampada_espelho` | Sim, pelo vínculo com a luz | Instantes e tipos das lâmpadas correspondem às batidas vinculadas vivas. `app/chamados/juizes.py:825-842` |
| `escolha_carimbo` | Dispensada | Carimbo da escolha. `app/chamados/juizes.py:803-806` |
| `via_identidade_ou_sem_dia` | Indeterminada | Via de resolução. `app/chamados/juizes.py:776-789` |
| `via_fora_da_janela` | Indeterminada | Via e horizonte temporal. `app/chamados/juizes.py:790-791` |
| `via_lei_sem_acusacao_ou_indisponivel` | Indeterminada | Via aceita após consulta à lei ou indisponibilidade dela. `app/chamados/juizes.py:792-802` |
| `destino_encerrado` | Indeterminada | Chamado-destino encerrado. `app/chamados/juizes.py:859-871` |
| `turno_saida` | Completude do turno | Turnos do dia fechados. `app/chamados/juizes.py:437-461,893-894` |
| `retratacao_com_trilha` | Indeterminada | Ato de auditoria. `app/chamados/juizes.py:294-305,744-748` |

**A constante está correta para classificar a testemunha retornada.** Os quatro retornos indiretos por `_materializacao_por_retratacao` também foram contemplados. `app/chamados/juizes.py:752,812,872,891,895`

O alcance é a prova fornecida pelo juiz. O ramo `slot` admite reaproveitamento de batida existente. O ramo `slot_vinculada` confere vínculo e instante. Uma via de identidade pode coexistir com batida viva, como prova o teste de retratação do motivo. `app/chamados/juizes.py:241-287`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-256`

## 2. Leitores

| Leitor | Consumo |
|---|---|
| Explicador Python | Veredito, ramo, tranca, vitalidade e estados de recusa. `app/chamados/services/explicador.py:98-171` |
| Desenlace | Estado e indicadores dos itens. `app/chamados/services/desenlace.py:67-106` |
| Fio | Explicação por disputa, testemunha e guarda de validação. `app/chamados/services/fio.py:362-386,558-599,661-667` |
| Materializador | Estados da testemunha, incluindo espera e paridade. `app/chamados/services/materializacao.py:360-377,830-838` |
| Calendário | `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126-133` |
| Templates | Frase do desenlace, estado de aplicação e detalhes dos itens. `app/templates/chamados/partials/modal_fio.html:118-121,237-283,477-489`, `app/templates/chamados/partials/_pergunta_card.html:47-48` |
| JavaScript | Recebe e insere o HTML. `app/templates/chamados/painel_gestao.html:556-564` |
| API do colaborador | Serializa pergunta, resposta e rótulo próprios. `app/api/views.py:1127-1152,2485-2497` |
| App web do colaborador | Chama o montador com o explicador desativado. `app/chamados/views.py:601-604`, `app/chamados/services/fio.py:448,556-558` |

Entre os consumidores internos examinados, nenhuma comparação depende do antigo estado `aplicada` ou da frase literal do resumo. As ocorrências homônimas no intake e na IA pertencem a outros atos. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`

Consumidores externos por API, e-mail e aplicativos nativos [nao verificado].

## 3. Matriz do resumo

Considerando chamado vivo, C7 favorável e ausência da precedência de filhos vivos. `app/chamados/services/desenlace.py:48-63`

| Combinação | Resultado |
|---|---|
| Tudo com prova | Tudo validado e gravado. `:102-104` |
| Batida e outra via | Tudo resolvido: N com batida no espelho e M sem prova de batida desta resposta (motivo por pergunta abaixo). `:77-80,98-101` |
| Somente outra via | Tudo resolvido: M sem prova de batida desta resposta (motivo por pergunta abaixo). `:79-80,98-101` |
| Recusa | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N encerrada(s) pela recusa da porta (o fato de chao prevaleceu). `:85-94` |
| Validada sem gravar | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N validada(s) e NAO gravada(s) (motivo por pergunta abaixo). `:85-94` |
| Sem itens | Nenhuma pergunta nesta disputa. `:102-104` |
| Escolha confirmada | Tudo resolvido: N sem prova de batida desta resposta (motivo por pergunta abaixo). `:79-80,98-101` |
| Muda encerrada sem carimbo | Tudo resolvido: N encerrada(s) sem resposta do colaborador (motivo por pergunta abaixo). `:81-82,98-101` |
| Respondida trancada | Tudo resolvido: N encerrada(s) com resposta para decisao na Pauta do DP (motivo por pergunta abaixo). `:83-84,98-101` |

Referências da tabela em `app/chamados/services/desenlace.py`.

Com C7 desfavorável, o desenlace usa o resumo por responsável do explicador. A precedência de filhos vivos produz «Resposta em outro cartao deste mesmo caso». `app/chamados/services/desenlace.py:57-61,105-106`, `app/chamados/services/explicador.py:206-233`

## 4. Escolha e confirmação

A frase nova é literalmente verdadeira para a escolha legítima. Seu escritor resolve deliberadamente sem criar ou remover batida, e o juiz aceita o carimbo. O problema restante é explicar a finalidade da escolha, conforme F1. `app/chamados/services/materializacao.py:1866-1885`, `app/chamados/juizes.py:803-806`

## 5. Custo antes e depois

Na fixture de materialização, a decomposição registrada é:

| Operação | Antes | Depois |
|---|---:|---:|
| Carga compartilhada | 3 | 3 |
| Pergunta data/hora provada pelo slot | 2 | 2 |
| Escolha carimbada | 0 | 0 |
| Total | 5 | 5 |

`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`

A substituição da projeção booleana pela leitura do ramo conserva uma chamada ao mesmo juiz. `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:140-142`

Para uma disputa isolada de uma pergunta trancada, com os demais memos aquecidos e sem consulta em lote:

| Estado | Leituras da trilha antes | Depois |
|---|---:|---:|
| Muda, dia sem célula | 2 | 4 |
| Muda, dia com célula e chamado vinculado | 5 | 10 |
| Respondida, dia sem célula | 4 | 6 |
| Respondida, dia com célula e chamado vinculado | 10 | 15 |

Contagem estática das etapas do toque, incluindo a leitura de célula e chamado. O C7 também pergunta ao C20 diretamente para a respondida. `app/chamados/juizes.py:1203-1222,1382-1418,1450-1507`, `app/chamados/models.py:2127-2146`, `app/chamados/services/explicador.py:105-124`

As consultas iniciais de empresa, período e usuário de sistema dependem do estado dos memos. SQL efetivamente capturado antes/depois para esses casos [nao verificado].

## 6. RED, mutantes e testes alterados [nao verificado]

O placar fornecido registra controle de 172 testes e seis falhas no RED da volta 3. Na volta 4, registra controle de 30 testes e duas falhas no RED. `x_4_placar.txt:1-8` [nao verificado]

A correspondência entre as falhas da volta 3 e as propriedades testadas é:

| Mutante | Falhas | Mordida observável pelo nome e pela asserção do teste | [nao verificado]
|---|---:|---|
| M1 | 7 | Classificação sem prova e apresentação da recusa e do legado. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:136-154,177-198,258-292` |
| M2 | 10 | Prova positiva/negativa, retratação, escolha e custo. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:155-175,210-256,293-308` |
| M3 | 3 | Contagens exclusivas na mistura de recusa e falha. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:177-198,393-419` |
| M4 | 6 | Estado `carimbada` da testemunha. `app/chamados/tests/test_estado_aplicacao.py:72-78`, `app/chamados/tests/test_bug_par_projetado.py:1165-1173` |
| M5 | 10 | Mesmo conjunto de falhas de M2. `x_4_placar.txt:10,13` |
| M6 | 7 | Exibição dos itens encerrados na gaveta. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:258-308,333-375,442-446` |
| M7 | 1 | Prova da lâmpada vinculada. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:310-325` |
| M8 | 1 | Disputa vazia. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:327-331` |
| M9 | 6 | Mesmo conjunto do RED da volta 3. `x_4_placar.txt:8,17` |
| M10 | 4 | Itens encerrados e sua composição. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347,367-375,393-446` |
| M11 | 4 | Tranca, destranca e distinção da espera viva. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-365,377-391,421-454` |
| M12 | 1 | Frase e indicador da resposta encaminhada ao DP. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:421-454` |

Os patches dos mutantes da volta 3 e as mensagens completas de falha não foram fornecidos. O motivo exato de execução de cada morte está [nao verificado].

**Volta 4, certificação estrutural aprovada.**

- RED e M12 removem a permissão necessária. A diferença de conjuntos detecta a chamada não declarada. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448`
- M13 declara `competencia_trancada`. A chamada real fica fora da lista e a interseção do papel declarado com as chamadas encontradas fica vazia. As duas asserções mordem. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448,475-479`
- O teste R6 executa as próprias asserções de O44, justificando sua falha nos três casos. `app/ponto/tests/test_resolver_passa_na_frente.py:545-554`

**Testes alterados.** As duas ordens de validação continuam exigindo batidas, horários, vínculo com pergunta, carimbo e idempotência. O teste do passivo conserva a igualdade da fotografia e ausência de plantio indevido. `app/chamados/tests/test_bug_par_projetado.py:108-117,1150-1173,1208-1220`

As alterações de literais conservam a exigência do estado da testemunha. O dublê do resumo positivo ganhou a prova explícita, acompanhada pela contraparte legada sem prova. `app/chamados/tests/test_estado_aplicacao.py:72-78`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123`, `app/chamados/tests/test_bug_par_projetado.py:310-313`, `app/chamados/tests/test_desenlace.py:40-45`

## 7. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo identificado. C6, C7 e C20 conservam suas autoridades. `app/chamados/services/explicador.py:100-119,206` |
| Derivação paralela | A classificação de ramos usa a testemunha existente. A promessa da Pauta excede o que C20 responde, conforme B2. `app/chamados/juizes.py:752,1096-1118` |
| Import circular | Importações novas locais à função. `app/chamados/services/explicador.py:98-101` |
| Consulta por pergunta no render | **B3 confirmado.** `app/chamados/services/explicador.py:109,119` |
| Selo sem mordida | O44 morde os dois mutantes. Os REDs de apresentação, entrega e custo deixam os casos B1–B5 descobertos. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-479`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224,333-454` |
| Órfão | Os três indicadores novos têm produtores e leitores. `app/chamados/services/explicador.py:112,121,144`, `app/chamados/services/desenlace.py:70-74`, `app/templates/chamados/partials/modal_fio.html:480` |
| Rótulo que mente para o outro lado | B4 e B5 permanecem no caminho de apresentação. `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:72-80` |

A volta fornecida registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1` [nao verificado]

Alteração de dinheiro, exportação ou batidas pelo delta da obra não foi identificada. Efeitos efetivamente observados em produção [nao verificado].

## 8. Destino dos achados de x_9

| Achado de x_9 | Situação |
|---|---|
| B1 — Contradição da pergunta trancada | **Parcialmente corrigido.** Resumo e gaveta concordam. A área de ação mantém a espera, conforme B1 atual. `app/chamados/services/explicador.py:105-124`, `app/templates/chamados/partials/modal_fio.html:356-358,483-486` |
| F1 — Motivo genérico da escolha | Permanece em fila. `app/chamados/services/explicador.py:145-146` |
| F2 — Repetição entre cartões | Permanece em fila. `app/chamados/services/fio.py:558-573` |

## 9. Modal e as duas cascas

O GET inicial e o re-render parcial usam `com_explicacao=True` e o mesmo template. `app/chamados/views.py:924,962-979`, `app/chamados/services/fio.py:697-706,754-758`

| Estado do item | Gaveta de explicação |
|---|---|
| `sem_resposta` | Dia, pergunta e espera pelo colaborador. |
| `aguarda_validacao` | Dia, pergunta e resposta aguardando decisão. |
| `validada_sem_gravar` | Dia, pergunta, motivo, responsável e ação. |
| `pendencia_admin` | Dia, pergunta e ação. |
| `resolvida`, prova falsa ou ausente | Dia, pergunta e motivo do encerramento. |
| `resolvida`, recusa | Motivo da recusa. |
| `resolvida`, prova verdadeira e sem recusa | Ocultada na gaveta. |

`app/templates/chamados/partials/modal_fio.html:480-489`

As interpolações da gaveta usam o escape ordinário do Django. A pergunta é truncada a 60 caracteres. A execução de teste de escape com conteúdo malicioso está [nao verificado]. `app/templates/chamados/partials/modal_fio.html:479-48

[truncado em 20000 de 23078 caracteres]

## 20/12 12:26 · sessao fed929166051 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: continuar | proximo: curar a classe de cadastro anterior à trava e repetir a certificação | onde: app/chamados/reconciliador.py:1721

## 1. Veredito dos três bloqueios

**Os três procedem.** A m4 introduz uma regressão específica no outbox e amplia o alcance de duas janelas concorrentes preexistentes. A cura cabe nas portas de trava e releitura que o sistema já possui. (`app/chamados/reconciliador.py:1721`, `app/ponto/management/commands/marcar_abandono_provisorio.py:72`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`, `app/ponto/services/fechamento.py:2323`)

### BLOQUEIA 1 — Limite de HE anterior à trava

**CONFIRMADO.**

Intercalação:

1. Empresa A possui limite zero. O consumidor trava o Colaborador C e materializa C com A pelo `select_related('empresa')`. (`app/chamados/reconciliador.py:1714–1716`)
2. A fábrica trabalha com o PK de C e consulta suas próprias instâncias pelas células. A instância entregue pelo consumidor conserva A com limite zero. (`app/chamados/services/fabrica_da_celula.py:290–304`)
3. Durante a fábrica, o administrador confirma limite 15. O cadastro permite editar esse campo e o `save` grava a linha de Empresa. (`app/colaboradores/admin.py:7–19`, `app/colaboradores/models.py:172–175`)
4. O atomic da fábrica termina. A condição externa consulta A antiga, encontra zero e pula integralmente o atomic da HE. (`app/chamados/reconciliador.py:1719–1727`)
5. A baixa ocorre normalmente, sem recusa e sem tentativa adicional. (`app/chamados/reconciliador.py:1733–1741`)

**Travas do escritor.** O escritor cadastral não chama `travar_entrega`. Seu `UPDATE`, entretanto, disputa fisicamente a mesma linha de Empresa protegida pelo `SELECT FOR NO KEY UPDATE` dessa porta. A trava de Colaborador mantida pela fábrica protege outra linha. (`app/colaboradores/models.py:172–175`, `app/folha/export.py:611–618`, `app/chamados/models.py:3304`)

Portanto, adquirir Empresa e reler o cadastro antes de decidir pelo limite fecha essa janela. A m4 deixa de adquirir a trava precisamente no caso que precisa dessa releitura. (`app/chamados/reconciliador.py:1721–1725`)

### BLOQUEIA 2 — Abandono entre empresas

**CONFIRMADO.**

Intercalação:

1. O comando materializa C pertencente à empresa A, aberta, e conserva C na lista de candidatos. (`app/ponto/management/commands/marcar_abandono_provisorio.py:42`, `:72`)
2. O cadastro transfere C para B. A edição direta aceita `empresa_id` e chama `salvar_inteiro`. A transferência de posto também pode alterar a empresa pela mesma porta. (`app/colaboradores/views.py:1432`, `:1461`, `:1516–1517`)
3. O escritor trava C, confere sua situação e grava. Pode confirmar a transferência mesmo depois de o comando ter travado A, desde que C ainda esteja livre. (`app/colaboradores/services/colaborador.py:72–91`, `:152–160`, `app/ponto/management/commands/marcar_abandono_provisorio.py:77–78`)
4. O comando continua com C antigo. Mesmo que `C.empresa` seja carregada posteriormente, o identificador conservado pela instância é A. Calcula a competência e consulta K10 para A. (`app/ponto/management/commands/marcar_abandono_provisorio.py:99–100`, `app/ponto/services/fechamento.py:1983–1993`)
5. A porta da ausência recebe C antigo, utiliza seus identificadores para as travas e grava a falta vinculada ao PK de C, cuja empresa atual é B. (`app/ponto/services/ausencia.py:84–95`, `:480–486`, `:674`, `:706`)

**Travas do escritor.** A transferência toma a trava de Colaborador pela `PerguntaDisputa.trava_na_ordem`. A trava de Empresa A não impede essa transferência. (`app/colaboradores/services/colaborador.py:72–91`, `app/chamados/models.py:3304`)

Reler somente A sob a sua trava é insuficiente. É necessário travar C, reler C com sua Empresa e conferir que a Empresa efetiva foi travada anteriormente. A recusa automática de HE já demonstra essa conferência. (`app/ponto/portas/he.py:398–410`)

### BLOQUEIA 3 — Pauta com corte antigo

**CONFIRMADO.**

Intercalação:

1. O queryset da pauta materializa A com corte 21. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`)
2. O cadastro confirma corte 15 pela tela de Empresa. (`app/colaboradores/views.py:551–554`, `:575–579`, `app/colaboradores/services/estrutura.py:18–22`)
3. A pauta trava A pelo PK, descartando o resultado da consulta da trava, e lê K10 para outubro. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–105`, `app/folha/export.py:612–618`)
4. A janela é calculada pela instância anterior. Corte 21 produz 21/09–20/10. Corte 15 produz 15/09–14/10. Assim, 18/10 pertence a novembro pelo cadastro confirmado. (`app/ponto/janelas.py:22–44`, `:48–69`)
5. O predicado do beco consulta os limites recebidos. A pauta pode escrever 18/10 sob a âncora de outubro. (`app/escala/services/cadastro_realidade.py:538–542`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:117–129`, `:149–157`)

**Travas do escritor.** `atualizar_empresa` faz `save()` da Empresa. O admin também permite alterar o corte. Ambos disputam fisicamente a linha que `travar_entrega` protege. (`app/colaboradores/services/estrutura.py:18–22`, `app/colaboradores/admin.py:7–19`, `app/folha/export.py:612–613`)

Reler Empresa após adquirir essa trava fecha a janela do corte. A transferência de colaboradores exige adicionalmente a proteção de C, quando a decisão depende da sua filiação empresarial. (`app/chamados/services/trava_do_colaborador.py:103–123`, `app/ponto/portas/he.py:398–400`)

## 2. Origem e classificação pelo PRINCÍPIO (7b)

O portão considera regressão criada pela volta, corrupção silenciosa, alteração de exportada, dinheiro errado e bug provado no caminho da fatia por porta de produção. A dúvida bloqueia. (`CLAUDE.md:162–167`)

| Bloqueio | Origem demonstrável | Classificação |
|---|---|---|
| **1 — Outbox** | A m4 introduz o `select_related` antecipado e o desvio pelo limite antigo antes do segundo atomic. No lado removido de x_3, `decidir_eventos` era chamado diretamente depois da fábrica. A base já admitia mudança de limite depois da leitura feita pelo decisor, mas a janela específica durante a fábrica aumenta com a m4. `app/chamados/reconciliador.py:1716–1727`, `app/ponto/services/ponta_pequena.py:94`, `:117` | **Regressão da volta e bug no caminho da fatia.** |
| **2 — Abandono** | A sequência candidato → empresa antiga → consulta → ausência já existia na k3. O patch x_3 troca K6 por K10 naquele mesmo gesto. A m4 amplia a falha para uma B exclusivamente marcada. `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105` | **Mistura silenciosa de dado e bug no caminho da fatia.** |
| **3 — Pauta** | O lado removido de x_3 já calculava a janela pela Empresa materializada antes da escrita. A m4 acrescenta a trava, conserva a instância e amplia o universo para pagamento externo. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–118` | **Mistura silenciosa de competência e bug no caminho da fatia.** |

A comparação histórica está demonstrada entre k3 e m4 pelo patch fornecido. Uma comparação independente com o HEAD anterior à abertura da obra está [nao verificado].

Sobre dinheiro e exportada:

- B1 deixa uma decisão automática por fazer. O próprio cadastro declara que esse limite determina a necessidade de intervenção administrativa e não altera o pagamento dos minutos. (`app/colaboradores/models.py:82–89`)
- B2 nasce como falta aguardando decisão. O desconto efetivo ou a alteração de valor exportado está [nao verificado]. (`app/ponto/management/commands/marcar_abandono_provisorio.py:105–112`, `app/ponto/services/ausencia.py:173–186`)
- B3 escreve uma pauta com competência incorreta. Alteração do TXT ou do gravado financeiro por esse caminho está [nao verificado]. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–157`)

**Conclusão do portão.** Os três continuam bloqueando. O ramo de bug provado no caminho da fatia também alcança defeito preexistente que a fatia atravessa. (`CLAUDE.md:24–25`, `:162–167`)

## 3. Mesma classe do bloqueio da k3?

**Não, considerando a causa concreta que a cura precisa eliminar.** Existe uma família comum de incoerência temporal, com mecanismos distintos nos dois laudos. (`app/folha/models.py:234–270`, `app/chamados/reconciliador.py:1721`)

| Laudo | Trecho determinante |
|---|---|
| x_2, bloqueio 1 | “`anotar_vigencia` consulta novamente o banco, encontra B e anota A como não vigente.” A eleição combinava dois acervos de instantes diferentes. `app/folha/models.py:244`, `app/folha/export.py:700` |
| x_1, bloqueio 1 | “O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.” `app/chamados/reconciliador.py:1721–1741` |
| x_1, bloqueio 2 | “A consulta K10 e a criação da ausência continuam usando essa instância.” `app/ponto/management/commands/marcar_abandono_provisorio.py:99–106` |
| x_1, bloqueio 3 | “Calcula a janela usando a mesma instância depois de adquirir a trava.” `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–117` |

A cura da k3 está presente. K6 e K10 elegem a vigência pelo próprio acervo materializado, com o desempate `(gerado_em, pk)`. Os três bloqueios da m4 sobrevivem mesmo com essa eleição correta. (`app/folha/models.py:234–270`, `app/folha/export.py:700`, `app/folha/services/competencia_paga.py:59`)

Há ainda uma distinção no gatilho literal da PARADA 3(c). Os dois `onde` fornecidos apontam para arquivos diferentes e as suítes fornecidas estão verdes. O gatilho por repetição do mesmo arquivo ou dos mesmos testes vermelhos não se configura pelas evidências dadas. (`CLAUDE.md:212–218`, primeiras linhas de x_1 e x_2) [nao verificado]

O corte **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado no `app/docs/CORTES.md` desta cópia. Seu teor literal está [nao verificado].

## 4. Caminho sustentado pela lei e pelos fatos

**DECIDIDO PELA LEI L-001, L-002, L-123 e PRINCÍPIO (7b) — CONTINUAR | contestável.** (`app/docs/LEIS.md:59–60`, `:146`, `CLAUDE.md:162–170`)

Continuar significa curar a classe antes de prosseguir com a migração dos consumidores. Há uma autoridade de pagamento implementada, uma autoridade de janela e portas existentes de trava e releitura. (`app/folha/services/competencia_paga.py:23–69`, `app/ponto/janelas.py:48–72`, `app/ponto/services/fechamento.py:2323–2343`)

A redução permanente dos consumidores contraria o escopo registrado, que exige migração na mesma obra e veda meia migração no pouso. (`app/docs/BACKLOG.md:2546`)

O redesenho integral de K10 também carece de justificativa pelos três bloqueios, pois os erros ocorrem na alimentação da decisão e nas fronteiras dos atos de escrita. (`app/chamados/reconciliador.py:1721`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:117`)

**O que pesa contra continuar:** a multiplicação de sítios que usam cadastro anterior às travas e o custo de corrigir a ordem em operações de lote. A releitura unitária já existente precisa respeitar as fronteiras transacionais de cada chamador. (`app/ponto/services/fechamento.py:2323–2343`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `:77`)

**Impacto.** O corte LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência pela função real antes da decisão de laço. Os anexos contêm contraexemplos e certificação, sem a medida produtiva desses três defeitos. Quantidade de colaboradores, minutos e frequência das intercalações estão [nao verificado]. Por isso, a decisão de direção acima permanece condicionada à medida exigida pelo corte. Não há fundamento para aplicar a redução por menos de dez colaboradores. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 5. Censo da classe e portas existentes

### Consumidores já migrados

| Sítio | Achado |
|---|---|
| Outbox e recusa da ponta | A instância antiga seleciona se haverá atomic. Dentro da porta de recusa escrita, C e E são relidos e a precedência é conferida, mas somente depois dos atalhos do consumidor. `app/chamados/reconciliador.py:1721–1727`, `app/ponto/services/ponta_pequena.py:49–66`, `:94–117`, `app/ponto/portas/he.py:398–410` |
| Abandono | Conserva C anterior à trava. `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105` |
| Pauta de folga | Conserva E anterior à trava. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–118` |
| Lavra de HE | O comando seleciona Empresa e competência antes de apurar. A apuração captura janela e limite antes da revisão de recusas e da trava do retrato. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–230` |
| Revogação de recusa automática | Recebe o limite calculado externamente, trava o dono e decide utilizando aquele limite. `app/ponto/portas/he.py:517–558` |
| Relavra individual do retrato | Conserva empresa e janela na operação de atualização do retrato. `app/ponto/services/he_pendente_lavrado.py:292–310` |
| Vigia seco de ponta pequena | Carrega E, limite e C antes da consulta seca que trava C e DecisaoHE. O efeito desse caminho é de leitura. `app/ponto/management/commands/recusar_ponta_pequena.py:56–100`, `app/ponto/portas/he.py:379–416` |

A cobrança, a central de HE e a seleção de competências também possuem leituras cadastrais, mas sem aquisição da trava de Empresa nessa seleção. São janelas adjacentes que precisam ser distinguidas do uso literal de instância anterior à trava. (`app/chamados/services/cobranca_folha.py:62–70`, `app/chamados/views_cobrar.py:91–116`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`)

### Consumidores da espinha ainda a migrar

O escopo formal identificável nesta cópia está em `app/docs/BACKLOG.md:2546`. A composição exata de cada lote posterior está [nao verificado].

| Sítio | Achado |
|---|---|
| Exportação pela view | Carrega E antes de `travar_entrega` e passa a instância anterior à classificação e montagem do TXT. Corte e parâmetros cadastrais continuam sendo lidos dessa instância. `app/folha/views.py:145–158`, `:209`, `:260`, `app/folha/export.py:851`, `:935`, `:1137` |
| Fechamento em lote | Materializa C e E antes de travar empresas. Usa o corte carregado e, posteriormente, confere somente o identificador da Empresa. Uma mudança de corte na mesma empresa escapa dessa conferência. `app/ponto/services/fechamento.py:771–791`, `:859`, `:1111–1138` |
| Regeneração de células | Calcula `_exp` antes do atomic e das travas E/C, depois utiliza esse resultado na escrita. `app/ponto/portas/celula.py:257`, `:273–285`, `:316`, `:342` |
| Edição de célula | Consulta a guarda antes da trava C. `app/ponto/portas/celula.py:716–735` |
| Reversão de regeneração | Consulta a guarda antes do ato de atualização, sem reconferência equivalente demonstrada. `app/ponto/portas/celula.py:1354–1376` |
| Encerramento humano de chamado | Consulta a competência pelas ancoradas antes da trava C adquirida pelo escritor do estado. `app/chamados/models.py:142`, `:180–203`, `:231`, `:325`, `:397–416` |
| Re-chaveamento no reuso | Calcula o veto antes da porta que trava C. Essa porta relê a pergunta, sem repetir o veto cadastral. `app/chamados/services/fio.py:1403–1409`, `:1339–1345` |
| Cartório | Recebe C previamente carregado, escolhe E por essa instância, trava E/C e relê células. Posteriormente consulta a competência por C recebido. `app/ponto/management/commands/processar_cartorio.py:62–71`, `app/ponto/services/cartorio.py:1067`, `:1091–1113`, `:1414` |

Outros sítios adjacentes identificados:

- A pauta de pago versus devido fotografa C e a competência antes da trava C. O hash posterior protege o gravado, mas não reconfirma a filiação empresarial. Sua inclusão formal no próximo lote está [nao verificado]. (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137`, `:163–168`, `:198–208`)
- O selo de leitores recebe E e consulta a ativação da HE antes da trava de Empresa, passando a instância anterior ao retrato. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–53`)
- O enumerador de competências protegidas da célula materializa Empresa e corte e enumera TXT/holerite. Uma migração que altere apenas o predicado final deixará incompleto o universo quando existir somente marca externa. (`app/ponto/management/commands/gerar_celulas.py:163–185`, `app/folha/export.py:709–740`)

### Portas que já resolvem a classe

| Porta existente | O que entrega |
|---|---|
| `travar_entrega` | Trava Empresa, registra a aquisição e retorna sem entregar a instância. `app/folha/export.py:599–618` |
| `trava_na_ordem` | Trava os colaboradores em PK crescente pela ordem canônica. `app/chamados/models.py:3239`, `:3301–3306` |
| `donos_relidos_sob_a_trava` | Confere C travado e devolve C com E materializada sob a trava. `app/chamados/services/trava_do_colaborador.py:103–123`, `:135–143` |
| `exigir_entrega_travada` | Confere existência e precedência da trava E. `app/folha/export.py:650–665` |
| **`_colaborador_do_evento_travado`** | **Já toma E→C, relê C+E, confere a empresa efetiva e repete quando houve transferência.** `app/ponto/services/fechamento.py:2322–2343` |

Existe, portanto, uma porta composta para o ato unitário, já utilizada pelo efeito financeiro. A sua reutilização no outbox é o caminho mais curto. (`app/ponto/services/fechamento.py:2261–2276`, `:2323–2343`)

Ela precisa de adequação para o abandono em lote. Seu `continue` dentro de um atomic aninhado pode conservar as travas da transação externa. Reiniciar a aquisição de E após C nessa situação violaria a ordem. (`app/ponto/services/fechamento.py:2334–2342`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/folha/export.py:664`)

O regerador de TXT já oferece o exemplo correto para operações somente de Empresa, tomando a trava e carregando E em seguida. (`app/folha/management/commands/regerar_txt_dominio.py:67–68`)

## 6. Menor cura e RED de cada bloqueio

### B1 — Outbox

Mudança mínima:

- Em `app/chamados/reconciliador.py:1721–1727`, remover a seleção pelo limite anterior à trava. Todo colaborador presente passa pelo ato separado de HE, reutilizando a aquisição e releitura de `app/ponto/services/fechamento.py:2323–2343`.
- Entregar C relido a `decidir_eventos`. O limite zero continua sendo decidido pelo leitor existente, com os demais atalhos e cálculos feitos depois da confirmação de E/C. (`app/ponto/services/ponta_pequena.py:49`, `:94`, `:117`)
- Ajustar o T9, que hoje exige ausência de trava E no limite zero estável. A expectativa funcional continua sendo zero decisão e zero consulta ao espelho. (`app/folha/tests/test_consumidores_competencia_paga.py:252–295`)

**RED proposto.** Estender T9 em `TransactionTestCase`.

1. Competência aberta, janela de HE vigente e dia encerrado com ponta real de nove minutos. Limite inicial zero.
2. Emitir o evento pela porta real.
3. Intercalar o POST do admin em conexão independente imediatamente depois de `1716`, durante a fábrica. Confirmar limite 15 antes do fim da fábrica.
4. Consumir e exigir uma decisão `NAO`, origem sistema, nove minutos e baixa normal.
5. Controle inverso de 15→0, exigindo ausência de recusa. Controle de transferência A→B entre os atomics, exigindo que a decisão utilize B sob a ordem correta.

Hoje o primeiro caso deixa a decisão ausente. A testemunha atual usa espelho simulado, portanto o novo RED deve utilizar a janela vigente e a produção real dos minutos. (`app/ponto/portas/celula.py:1513`, `app/chamados/reconciliador.py:1716–1741`, `app/folha/tests/test_consumidores_competencia_paga.py:217`, `:252`, `app/colaboradores/models.py:58`)

Execução do RED proposto [nao verificado].

### B2 — Abandono

Mudança mínima:

- Depois de adquirir todas as empresas candidatas em `app/ponto/management/commands/marcar_abandono_provisorio.py:77–78`, adquirir todos os C candidatos em ordem crescente, antes da primeira consulta K10.
- Util

[truncado em 20000 de 28317 caracteres]

## 20/12 12:23 · sessao aba5af269c7c · - · - · origem=Ronald (tmux)

**BLOQUEIA 2 confirmado.** O comando conserva a instância do colaborador anterior à transferência. A troca K6→K10 amplia o universo em que a falha pode ocorrer, mas a sequência de leitura e escrita já existia na k3, conforme o hunk de `x_3_mudou.patch` relativo a `marcar_abandono_provisorio.py:99`.

- O comando lê C(A) e guarda a instância na lista de abandonos. Trava A, calcula a competência utilizando C(A) e passa a mesma instância à porta da ausência. `app/ponto/management/commands/marcar_abandono_provisorio.py:42`, `:72`, `:77`, `:99`, `:105`.
- O cadastro pode confirmar a transferência para B antes ou depois da aquisição da trava A, desde que C ainda esteja livre. Tanto a edição direta quanto a transferência de posto usam `salvar_inteiro`, que trava C e confere a situação antes do save. `app/colaboradores/views.py:1432`, `:1461`, `:1516`, `:1517`, `app/colaboradores/services/colaborador.py:72`, `:90`, `:152`, `app/chamados/models.py:3304`.
- A porta da ausência toma as travas pelos identificadores antigos e cria a falta vinculada ao PK do colaborador, agora em B. Não reconfirma sua empresa. `app/ponto/services/ausencia.py:84`, `:480`, `:674`, `:706`.
- A falta nasce aguardando decisão. O desconto monetário imediato é [nao verificado]. O bloqueio caracteriza bug provado no caminho da fatia mediante produtor real de cadastro. `app/ponto/management/commands/marcar_abandono_provisorio.py:111`, `app/ponto/services/ausencia.py:173`.

**Cura.** Após adquirir todas as empresas candidatas, tomar todos os colaboradores por PK crescente, usar `donos_relidos_sob_a_trava`, exigir precedência da empresa efetiva e reiniciar o ato inteiro se alguma empresa tiver mudado para outra ainda não travada. `app/chamados/models.py:3277`, `:3304`, `app/chamados/services/trava_do_colaborador.py:103`, `:138`, `app/folha/export.py:650`.

O contexto existente `_colaborador_do_evento_travado` já toma Empresa→Colaborador e devolve C com E relida, repetindo em caso de transferência. É precedente para atos unitários. Seu `continue` dentro do atomic pode conservar travas quando aninhado num atomic externo, portanto precisa de adequação para ser reutilizado pelo abandono em lote. `app/ponto/services/fechamento.py:2322`, `:2334`, `:2342`.

**RED proposto.** A e B com corte 21, A aberta, B marcada em outubro. Usar a fixture T5 com entrada em 20/10 às 00:50, turno de 19/10 e relógio em 23/10 às 00:50. Intercalar a transferência por `salvar_inteiro` em outra conexão após a materialização da lista de abandonos e antes de C ser travado. Executar o comando real com `--apply`. Hoje nascem faltas de 20–22/10. O resultado esperado após a cura é 21–22/10, preservado o veto do dia adicional 20/10. O teste deve usar `TransactionTestCase`, pois a fixture atual antecipa travas em `setUpTestData`. Execução [nao verificado]. `app/folha/tests/test_consumidores_competencia_paga.py:347`, `:362`, `:367`.

**Sítios adicionais dos próximos consumidores.**

- Encerramento humano do chamado consulta as vivas antes da trava C da escrita. O encerramento automático `reconciliar` relê as ancoradas após C, porém não serializa pagamento/corte por E. `app/chamados/models.py:142`, `:198`, `:231`, `:325`, `:397`, `:416`, `:695`, `:727`, `:798`.
- Re-chaveamento no reuso consulta o veto antes de travar C. A porta de escrita relê a pergunta, mas não repete o veto de competência. `app/chamados/services/fio.py:1403`, `:1343`, `:1345`.
- A cerca e as retenções consultam o PK da empresa no primeiro acesso ao memo. `app/chamados/services/fio.py:1702`, `:1731`, `:1821`. Não há prova universal de que todos os chamadores seguram E [nao verificado].
- A conferência do estoque de decisões já relê pergunta, C e E sob C e exige E anterior. `app/chamados/models.py:5425`, `:5435`, `:5450`.
- Regeneração de célula calcula janelas protegidas antes da trava E/C e usa-as depois. Edição e reversão consultam a guarda antes da escrita, sem reconferência de cadastro. `app/ponto/portas/celula.py:257`, `:283`, `:316`, `:342`, `:716`, `:735`, `:1354`, `:1374`.
- O enumerador de competências da célula carrega empresa e corte, e hoje enumera apenas TXT e holerite. A migração precisa alcançar a marca externa nessa enumeração, preservando a composição K9. `app/ponto/management/commands/gerar_celulas.py:163`, `:170`, `:178`, `:185`, `app/folha/export.py:709`, `:730`.
- O fechamento carrega C e E, calcula o intervalo antes da trava e, na guarda financeira, compara apenas `empresa_id` relido. Mudança do corte na mesma empresa permanece possível antes da trava. `app/ponto/services/fechamento.py:771`, `:782`, `:859`, `:1127`, `:1133`.
- O exportador POST carrega empresa antes de travá-la e entrega essa instância à classificação e montagem. O regerador já relê corretamente a Empresa após adquirir E. `app/folha/views.py:145`, `:157`, `:209`, `:260`, `app/folha/management/commands/regerar_txt_dominio.py:67`, `:68`.
- A pauta pago versus devido fotografa C e a âncora antes de adquirir C. Depois confere o hash gravado, sem reconfirmar o cadastro. Sua inclusão formal no lote seguinte [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`, `:137`, `:166`, `:202`, `:208`.

Nenhuma escrita ou execução de banco realizada.

## 20/12 12:23 · sessao 926e03024dce · - · - · origem=Ronald (tmux)

**BLOQUEIA 3 confirmado.** A pauta lê `Empresa` antes da trava, trava somente pelo PK e calcula a janela com a instância anterior. Uma alteração confirmada de corte 21 para 15 desloca 18/10 de outubro para novembro, mas a pauta continua consultando outubro e pode registrar esse dia indevidamente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`, `:104`, `:117`, `:149`; `app/ponto/janelas.py:22`, `:36`, `:48`; `app/escala/services/cadastro_realidade.py:538`.

- O POST de cadastro grava pela porta `atualizar_empresa`, que executa `save()` integral. O admin também permite editar o corte. Ambos disputam fisicamente a mesma linha que `travar_entrega` seleciona com `FOR NO KEY UPDATE`, apesar de dispensarem a chamada explícita à porta. Portanto, reler a Empresa depois da trava fecha essa janela. `app/colaboradores/views.py:540`, `:575`; `app/colaboradores/services/estrutura.py:18`; `app/colaboradores/admin.py:7`; `app/folha/export.py:599`.
- O gesto básico já existia na k3, pelo lado removido do patch x_3. A m4 amplia seu alcance às competências marcadas externamente. O defeito bloqueia por bug provado no caminho da fatia e mistura silenciosa da competência da pauta. Alteração monetária ou do TXT decorrente dessa pauta [nao verificado]. `CLAUDE.md:162`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `:117`, `:149`.
- Cura mínima: obter a Empresa atual depois da aquisição da trava existente e entregar essa instância aos leitores da janela. A própria `travar_entrega` pode devolver a instância do `select_for_update`, mantendo seu registro e a mesma ordem. `app/folha/export.py:612`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104`.
- RED em `TransactionTestCase`, com beco em 18/10 e outubro marcado. Intercalar a confirmação do corte 15 por escritor real em conexão independente após materializar o queryset do comando, antes de adquirir a trava. Exigir ausência de pauta de outubro. A testemunha existente de beco usa gravações diretas de célula e ata. `app/folha/tests/test_consumidores_competencia_paga.py:394`; `app/escala/tests/test_f3_beco1_folga_na_lista.py:91`, `:120`.

**Outros sítios relevantes**

| Sítio | Evidência |
|---|---|
| Gerar TXT | Empresa lida antes da trava e usada para corte, faltas, flags e limite de HE. `app/folha/views.py:145`, `:157`, `:260`; `app/folha/export.py:851`, `:935`, `:1137`. |
| Fechamento | Colaboradores e empresas materializados antes da trava de Empresa. Confere posteriormente o identificador da empresa, conservando os demais insumos antigos. `app/ponto/services/fechamento.py:771`, `:782`, `:791`, `:859`, `:1132`. |
| Regeneração de células | Estoque de janelas protegidas consultado antes do atomic e utilizado após as travas. `app/ponto/portas/celula.py:257`, `:273`, `:284`, `:342`; `app/ponto/management/commands/gerar_celulas.py:163`, `:185`. |
| Cartório | Colaborador previamente carregado, travas E/C, releitura somente das células e consulta de competência pelo colaborador anterior. `app/ponto/management/commands/processar_cartorio.py:62`, `:69`; `app/ponto/services/cartorio.py:1067`, `:1091`, `:1414`. |
| Lavra/revisão de HE | Seleção e limite anteriores à trava do retrato, que não serializa o cadastro da Empresa. `app/ponto/management/commands/lavrar_he_pendente.py:31`; `app/ponto/services/he_pendente_lavrado.py:192`, `:226`, `:268`, `:292`; `app/ponto/portas/he.py:526`, `:549`. |
| Selo dos leitores | Empresa e ativação da janela anteriores à trava de Empresa; retrato posterior usa a instância recebida. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29`, `:40`, `:43`, `:49`. |

O regerador de TXT exemplifica a sequência correta, travando e consultando a Empresa em seguida. `app/folha/management/commands/regerar_txt_dominio.py:67`.

`donos_relidos_sob_a_trava` já confere o registro de Colaborador e devolve a instância com Empresa carregada, enquanto `travar_entrega` atualmente devolve `None`. A proteção do corte exige também a precedência da trava da Empresa correspondente. `app/chamados/services/trava_do_colaborador.py:103`, `:135`; `app/folha/export.py:599`, `:650`.

O corte literal `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado no material consultado [nao verificado]. Os cortes disponíveis exigem medida de impacto e estratificação pela causa. Não existe medida dos três contraexemplos nos anexos fornecidos [nao verificado]. `app/docs/CORTES.md:736`, `:743`.

## 20/12 12:22 · sessao 41fb6a83e53f · - · - · origem=Ronald (tmux)

**BLOQUEIA 1 confirmado, com regressão específica da m4.**

- A fábrica recebe `colab` com Empresa materializada em `app/chamados/reconciliador.py:1714-1718`. Ela usa o PK recebido e carrega outras instâncias de Colaborador e Empresa pelas células, sem atualizar a instância original. `app/chamados/services/fabrica_da_celula.py:290-304`.
- O admin pode salvar o limite de HE, pois somente o regime trabalhista é readonly. `app/colaboradores/admin.py:7-19`. O `save` delega ao ORM. `app/colaboradores/models.py:172-175`.
- A fábrica trava Colaborador, cuja linha é distinta da Empresa. `app/chamados/models.py:3301-3306`. O UPDATE cadastral da Empresa conflita fisicamente com o `select_for_update(no_key=True)` da mesma linha empregado por `travar_entrega`. `app/folha/export.py:611-618`.
- Com limite 0→15 confirmado durante a fábrica, o consumidor ainda usa zero, pula o atomic da HE e baixa o evento. `app/chamados/reconciliador.py:1721-1727`, `:1733-1741`.
- A base, pelo trecho removido de x_3, carregava Colaborador sem `select_related` e chamava `decidir_eventos` imediatamente após a fábrica. A leitura lazy do limite ocorria então. `app/ponto/services/ponta_pequena.py:115-123`. Existia a janela após essa leitura, mas a m4 introduziu o descarte pela fotografia anterior à aquisição da trava.
- Bloqueia por regressão e bug comprovável no caminho produtivo da fatia. `CLAUDE.md:162-167`. O limite decide se a ponta demanda intervenção humana, sem alterar o dinheiro. `app/colaboradores/models.py:82-89`.

**Cura existente.** `_colaborador_do_evento_travado` já oferece a ordem Empresa–Colaborador, releitura conjunta, conferência da empresa e retomada quando houve transferência. `app/ponto/services/fechamento.py:2322-2343`. É usado pelo efeito financeiro serializado pós-commit. `app/ponto/services/fechamento.py:2261-2276`, `:2291-2296`.

Reutilizar esse contexto no atomic separado da HE para todo colaborador presente, inclusive limite zero, antes dos atalhos de `decidir_eventos`. `app/chamados/reconciliador.py:1721-1727`, `app/ponto/services/ponta_pequena.py:49-66`, `:94-123`. Preservar o comportamento para colaborador desaparecido. A mudança de empresa exige retomar em transação própria, nunca tomar outra Empresa depois de Colaborador. `app/folha/export.py:650-665`.

**RED:** estender T9 com janela de HE vigente, ponta real de nove minutos e competência aberta. Após a leitura da Empresa com limite zero, durante a fábrica, outro ator confirma o POST cadastral alterando o limite para 15. Após a conclusão da fábrica, exigir decisão `NAO`, origem sistema, nove minutos, e baixa normal. Hoje a decisão falta. A prova de limite zero estável deve continuar exigindo ausência de decisão e espelho, com a ordem de trava corrigida. `app/folha/tests/test_consumidores_competencia_paga.py:252`, `app/chamados/reconciliador.py:1721-1741`. Execução [nao verificado].

**Demais sítios encontrados.**

| Sítio | Situação |
|---|---|
| `app/ponto/management/commands/lavrar_he_pendente.py:31-38`, `app/ponto/services/he_pendente_lavrado.py:192-209` | Empresa, corte e limite anteriores aos atos individuais de revisão. |
| `app/ponto/portas/he.py:151-167`, `:517-528`, `:549-558` | Revogação recebe limite anterior, trava Colaborador e adquire Empresa somente pela guarda antiga. |
| `app/ponto/services/he_pendente_lavrado.py:224-230` | Publicação trava retrato, empregando Empresa e janela anteriores. |
| `app/ponto/management/commands/recusar_ponta_pequena.py:56-64`, `:79-100`, `app/ponto/portas/he.py:379`, `:394-416` | Vigia seco utiliza Empresa e limite anteriores à trava do Colaborador e da decisão. Efeito de leitura. |
| `app/folha/views.py:145`, `:157-158`, `:167-183` | Exportação carrega Empresa antes de travá-la e entrega a instância original ao portão. |
| `app/ponto/portas/celula.py:255-257`, `:264-286` | Consulta competências antes de travar Empresa e Colaborador. |
| `app/ponto/services/fechamento.py:771-791`, `:1111-1138`, `:1141` | Materializa colaboradores e Empresas antes das travas. Confirma apenas FK, usando cadastro e resultado anteriores. |
| `app/folha/management/commands/regerar_txt_dominio.py:64-76`, `:91` | Controle correto: trava Empresa e depois carrega a instância. |

Central de HE e seleção de competências são leituras sem aquisição de trava própria. `app/ponto/services/gestao_he.py:469-494`, `app/ponto/services/he_pendente_lavrado.py:330-346`. A cobrança materializa seleção e cache antes do envio, também sem trava nessa seleção. `app/chamados/services/cobranca_folha.py:62-68`, `app/chamados/views_cobrar.py:91-97`, `:116`.

**Classe:** k3 e m4 compartilham a família de incoerência temporal de leitura, mas a causa concreta de k3 era a eleição TXT mediante segunda consulta de acervo. Essa causa foi curada pela materialização única. `app/folha/models.py:234-270`, `app/folha/export.py:700`, `app/folha/services/competencia_paga.py:59`. A m4 introduz a decisão cadastral anterior à trava. `app/chamados/reconciliador.py:1721`. Os arquivos dos dois resumos são distintos, portanto o gatilho literal de arquivo idêntico da PARADA 3(c) não se satisfaz. `CLAUDE.md:212-218`, anexos x_1 e x_2, primeira linha.

Minha recomendação é continuar a obra com a cura da classe pelas portas existentes, condicionada à verificação dos bloqueios restantes e sem migração pela metade. `app/docs/LEIS.md:59-60`, `app/docs/BACKLOG.md:2546`, `CLAUDE.md:162-170`. Ocorrência produtiva, quantidade de colaboradores e minutos efetivamente afetados [nao verificado]. Nenhuma escrita de arquivo realizada.

## 20/12 12:16 · sessao 2e5a124de724 · O38 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar os testes | onde: app/chamados/tests/test_dia_batida_c1.py:320

## Entrega

- **D1:** Injetada a classe real `Resultado` por `resultado_da_fonte()` no único ambiente que executa `_materializar_uma`. `app/chamados/tests/test_dia_batida_c1.py:320,343`.
- **D2:** Dublê retorna `{q.pk: 'batida_criada'}`. `app/chamados/tests/test_validacao_respeita_tranca.py:91`.
- **D3:** O teste utiliza banco de teste. O recibo persiste a validação pela fixture canônica antes do retorno. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:41,180-184`.
- **D4:** Diff limitado aos três arquivos autorizados, com todas as asserções preservadas.

## RED e mutantes

Reversões pontuais para certificação pelo Code.

| Mutante | Falha esperada |
|---|---|
| Remover `Resultado=resultado_da_fonte()` | Falha ao resolver `Resultado` em `app/chamados/services/materializacao.py:2138`. |
| Restaurar `return_value=True` | Recusa por ausência do mapa em `app/chamados/services/materializacao.py:2227`. |
| Remover `carimbar_na_fixture` do recibo | Contagem de validadas igual a zero, contrariando `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:190`. |

## Conferência

Sintaxe AST aprovada nos três arquivos. `git diff --check` aprovado.

Suite, REDs e mortes dos mutantes [nao verificado]. Certificação pelo Code e opus verificador pendente. [nao verificado]

LEI-AKITA: origem=contrato real da unidade de plantio nos dubles, testemunha=desfecho devolvido pelo materializador, RED=app/chamados/tests/test_dia_batida_c1.py:363, quem-mais-le=app/chamados/services/materializacao.py:2295 e app/chamados/services/validacao.py:857 e app/chamados/views_cobrar.py:228, juizes novos=0, padrao=juiz unico.

## 20/12 12:15 · sessao 0efecc1947e1 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | fila 7 | proximo: corrigir as releituras sob trava e certificar novamente | onde: app/chamados/reconciliador.py:1721

## Achados bloqueantes

### BLOQUEIA 1 — O consumidor pode baixar um evento usando o limite de HE anterior à trava

O consumidor carrega a Empresa no atomic da fábrica. Depois do commit, decide se abrirá o atomic da HE usando essa instância, sem releitura quando o limite é zero. `app/chamados/reconciliador.py:1716`, `:1721`.

Contraexemplo:

1. Uma empresa tem janela de HE vigente e limite de decisão automática igual a zero.
2. O consumidor carrega essa empresa e executa a fábrica.
3. Durante a fábrica, o administrador altera o limite para 15. A fábrica segura somente o Colaborador.
4. O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.
5. Um dia encerrado, com ponta de nove minutos e competência aberta, fica sem decisão.

O cadastro permite alterar o limite pelo admin. O evento pode nascer pela porta real da célula. A baixa ocorre mesmo sem ter entrado em `decidir_eventos`. `app/colaboradores/admin.py:7`, `app/ponto/portas/celula.py:1513`, `app/chamados/reconciliador.py:1721`, `:1741`.

O teste T9 verifica o limite zero estável. Ele não intercala a alteração do cadastro entre as duas transações. `app/folha/tests/test_consumidores_competencia_paga.py:252`.

### BLOQUEIA 2 — Abandono pode consultar K10 para uma empresa e gravar a falta de um colaborador de outra

O comando guarda a instância do colaborador antes de travar as empresas. A consulta K10 e a criação da ausência continuam usando essa instância. `app/ponto/management/commands/marcar_abandono_provisorio.py:72`, `:77`, `:99`, `:105`.

Contraexemplo:

1. O colaborador é candidato ao abandono na empresa A, com competência aberta.
2. O cadastro transfere o colaborador para B, cuja competência está marcada como paga.
3. O comando trava A e consulta K10 para A.
4. A porta de ausência grava a falta pelo identificador do colaborador, agora pertencente a B.

A transferência tem escritor real. A porta de ausência adquire as travas pelos identificadores recebidos e prossegue para a criação sem conferir novamente a empresa do colaborador. `app/colaboradores/views.py:1432`, `:1461`, `app/colaboradores/services/colaborador.py:152`, `app/ponto/services/ausencia.py:480`, `:481`, `:674`, `:706`.

A proteção adotada na recusa automática de HE já demonstra a conferência necessária. `app/ponto/portas/he.py:398`.

### BLOQUEIA 3 — A pauta pode lavrar dias na competência errada após alteração do corte

A pauta recebe a Empresa do queryset anterior à trava e calcula a janela usando a mesma instância depois de adquirir a trava. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`, `:104`, `:117`.

Contraexemplo:

- Empresa com corte 21, competência 10/2026 marcada como paga.
- Após a leitura da Empresa, o cadastro confirma corte 15.
- A pauta toma a trava e utiliza o corte antigo.
- Um beco de folga em 18/10 entra na pauta de outubro, embora pelo cadastro confirmado pertença a novembro, que pode estar aberto.

O corte tem escritor real e a consulta do beco aceita a janela recebida. `app/colaboradores/views.py:551`, `:578`, `app/colaboradores/services/estrutura.py:18`, `app/ponto/janelas.py:22`, `:36`, `app/escala/services/cadastro_realidade.py:538`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149`.

A ocorrência efetiva dos três contraexemplos em produção é [nao verificado].

## Achados de fila

| Achado | Contraexemplo e evidência |
|---|---|
| FILA 1 — Reaplicação da migration ainda aceita parte dos esquemas incompatíveis | Tabela com todas as colunas nomeadas e índice parcial correto, porém sem FK de autoria, passa pela conferência. `app/folha/migrations/0014_competenciapagaforadosistema.py:21` |
| FILA 2 — Catraca incompleta para formulários | Dentro de `save_model`, `f = form` seguido de `f.save()` escapa da proibição literal e da atribuição pelo parâmetro `obj`. `app/core/censo_escritas.py:609`, `:734`, `app/folha/tests/test_chokepoint_folha_gate.py:125` |
| FILA 3 — RED com estado montado diretamente | O holerite recebe o estado publicado correto, porém sem executar a publicação. T8 e T10 recebem nove minutos de um espelho simulado mesmo com a janela de HE desligada na fixture. `app/folha/tests/test_competencia_ja_paga.py:221`, `app/folha/tests/test_consumidores_competencia_paga.py:217`, `app/ponto/tests/test_o214_ponta_pequena.py:53`, `app/colaboradores/models.py:58`, `app/ponto/services/espelho.py:743` |
| FILA 4 — K10 ainda pode combinar dois instantes | K10 lê ausência de marca. Outra transação marca o pagamento e depois revoga o TXT sem substituta. K10 lê o TXT revogado e responde falso, embora tenha havido pagamento durante todo o intervalo. A porta de invalidação admite esse ato, mas seu chamador de produção sem substituta é [nao verificado]. `app/folha/services/competencia_paga.py:52`, `:56`, `app/folha/models.py:174` |
| FILA 5 — Desfazimento sem retomada automática da recusa | Evento baixado enquanto a competência estava marcada. Desfeita a marca, a decisão volta a ser elegível, porém o vigia pode considerar o evento anterior suficiente. Dias históricos também ficam fora de sua janela ordinária. `app/folha/services/competencia_paga.py:124`, `app/chamados/reconciliador.py:1741`, `app/ponto/services/vigia_de_hora.py:108`, `:120`, `:163` |
| FILA 6 — Vocabulário de entrega passou a representar pagamento | Uma competência exclusivamente marcada recebe `entregue=True`, motivo `competencia entregue` e pode produzir `todas_entregues=True`. `app/ponto/portas/he.py:411`, `app/ponto/services/ponta_pequena.py:35`, `app/ponto/services/gestao_he.py:519`, `app/templates/relatorios/index.html:129` |
| FILA 7 — K10 ausente do registro vivo de juízes | Há autoridade implementada e chamada, mas a declaração de pagamento não consta junto de K6–K9. `app/folha/services/competencia_paga.py:37`, `app/core/juizes.py:185`, `:352`, `:362` |

## 1. Cura dos achados da k3

| Achado de x_4 | Veredito |
|---|---|
| Dupla leitura concorrente da vigência | **Curado na origem.** K6 e K10 elegem o vigente sobre o acervo já materializado. O desempate permanece `(gerado_em, pk)`. `app/folha/export.py:700`, `app/folha/models.py:234`, `:244`, `app/folha/services/competencia_paga.py:59` |
| Migration aceita tabela sem restrição | **Curado para o contraexemplo original.** Confere colunas, unicidade, ordem das colunas, validade e predicado parcial. Resta FILA 1. `app/folha/migrations/0014_competenciapagaforadosistema.py:21` |
| Gerente reverso e `form.save()` | **Parcialmente curado.** O gerente reverso foi eliminado no modelo e migration. A proibição direta de `form.save()` existe no teste específico. Resta FILA 2. `app/folha/models.py:78`, `app/folha/migrations/0014_competenciapagaforadosistema.py:68`, `app/folha/tests/test_chokepoint_folha_gate.py:109`, `:120` |
| Reversão antes do commit ou em outro banco | **Curado para os casos originais.** A reversão aplicada trava as empresas do manifesto antes da consulta e distingue carga inexistente de carga inteiramente desfeita. `app/folha/management/commands/carregar_competencias_pagas.py:112`, `:118` |
| Fixture de holerite pendente | **Estado corrigido.** A testemunha da publicação real continua pendente na FILA 3. `app/folha/tests/test_competencia_ja_paga.py:221`, `app/holerite/management/commands/processar_lote_holerite.py:127` |

A cura da vigência também alcança a carga de tarefa, o histórico por competência, o regerador e os dois leitores do vigia de TXT. `app/chamados/services/tarefa_do_dia.py:619`, `app/folha/haiku_export.py:69`, `app/folha/management/commands/regerar_txt_dominio.py:74`, `app/folha/services/vigia_txt.py:215`, `:300`.

## 2. Semântica dos consumidores

Em estado estável, K10 responde:

| Estado | K6 | K10 |
|---|---|---|
| TXT vigente | Sim | Sim |
| TXT revogado sem substituta e sem marca | Não | Não |
| Somente marca ativa | Não | Sim |
| Marca desfeita sem TXT vigente | Não | Não |
| Sem fechamento, com marca ativa | Não | Sim |
| Sem fechamento, sem marca e sem TXT | Não | Não |

`app/folha/export.py:700`, `app/folha/services/competencia_paga.py:52`, `:64`.

### Consumidores migrados

| Consumidor | Pergunta e efeito da troca |
|---|---|
| Cobrança | **Pagamento.** Conserva empresa, competência do dia e cache. Passa a excluir da cobrança a marcada externamente. `app/chamados/services/cobranca_folha.py:62` |
| Competências a lavrar | **Pagamento da anterior.** Conserva a corrente incondicional e exclui a anterior marcada externamente. `app/ponto/services/he_pendente_lavrado.py:341` |
| Central de HE | **Pagamento.** Também exclui a corrente marcada, conservando os recortes por empresa e competência. `app/ponto/services/gestao_he.py:473` |
| Leitura da ponta pequena | **Pagamento.** Passa a vetar a recusa automática por marca ativa. `app/ponto/services/ponta_pequena.py:58` |
| Porta da recusa | **Pagamento.** A marca passa a impedir criação ou reativação da decisão automática. A decisão humana conserva sua porta. `app/ponto/portas/he.py:410`, `:422`, `:178` |
| Abandono | **Pagamento.** Veta somente a falta do alcance adicional. O alcance anterior continua passando diretamente à porta de ausência. `app/ponto/management/commands/marcar_abandono_provisorio.py:96` |
| Pauta de folga | **Pagamento.** Passa a criar pauta para a marcada externamente, usando texto correspondente à fonte e a mesma identidade da pauta. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:32`, `:105`, `:139` |

Há uma consequência adicional da seleção da anterior. O cron de HE deixa de chamar `apurar_lote` nessa competência quando ela está marcada. Essa função também revisa e revoga recusas antigas. Portanto, a troca restringe tanto a publicação do retrato quanto essa revisão automática. `app/ponto/management/commands/lavrar_he_pendente.py:34`, `app/ponto/services/he_pendente_lavrado.py:195`, `:206`.

A cobrança passa a contar `paga_fora`, mas a view ainda devolve somente `fora_da_folha_exportada` e `fora_da_folha_sem_data`. Trata-se da pendência expressamente reservada ao próximo lote em D3. `app/chamados/services/cobranca_folha.py:70`, `app/chamados/views_cobrar.py:109`.

### Convivência de K6 e K10 na mesma operação

A pauta consulta K10 para escolher a competência e, pelo predicado do beco, chega à tarefa do dia, que continua consultando K6. Em uma competência exclusivamente marcada, K10 autoriza a pauta enquanto K6 ainda permite determinadas extensões administrativas da tarefa. Isso pode alterar a composição do beco conforme a fonte do pagamento. As duas perguntas têm finalidades distintas no código. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `:118`, `app/escala/services/cadastro_realidade.py:552`, `:558`, `app/chamados/services/tarefa_do_dia.py:289`, `:620`.

O consumidor do outbox também pode fabricar pergunta de limbo pelo K6 e vetar a HE automática pelo K10. O primeiro decide o destino da cobrança da célula e o segundo decide a recusa da HE. `app/chamados/services/fabrica_da_celula.py:216`, `:225`, `app/ponto/services/ponta_pequena.py:62`.

A equivalência integral dos encaminhamentos de uma competência marcada e de uma exportada permanece [nao verificado]. Os consumidores ainda reservados ao lote seguinte não foram contabilizados como achados.

## 3. Ordem das travas

| Caminho | Ordem observada |
|---|---|
| Marcar e desfazer | Empresa, escrita da marca, trilha. `app/folha/services/competencia_paga.py:108`, `:130` |
| Carga e reversão | Empresas em ordem crescente de PK, depois marcas. `app/folha/management/commands/carregar_competencias_pagas.py:85`, `:112` |
| Recusa automática com escrita | Empresa, Colaborador, DecisaoHE, conferência de precedência e LOCK SHARE do TXT. `app/ponto/portas/he.py:376`, `:379`, `:398`, `:409` |
| Recusa automática em dry-run | Colaborador e DecisaoHE, sem escrita. `app/ponto/portas/he.py:379`, `:413` |
| Pauta | Empresa, leitura da fonte e do beco, escrita da pauta. Ressalva do BLOQUEIA 3. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:102` |
| Abandono | Empresas candidatas, depois Colaborador pela porta da ausência. Ressalva do BLOQUEIA 2. `app/ponto/management/commands/marcar_abandono_provisorio.py:77`, `app/ponto/services/ausencia.py:84` |

### Chamadores da recusa automática

- `decidir_dias` é o chamador da escrita. `decidir_eventos` o alimenta pelo outbox. `app/ponto/services/ponta_pequena.py:110`, `:123`.
- O comando vigia utiliza `dry_run=True`. `app/ponto/management/commands/recusar_ponta_pequena.py:99`.
- Se o chamador chega com Colaborador travado sem Empresa anterior, a porta não adquire Empresa tardiamente. Uma decisão já vigente retorna idempotentemente. Para uma decisão nova ou revogada, a conferência levanta `EntregaNaoTravada` antes da escrita. `app/ponto/portas/he.py:376`, `:381`, `:399`, `app/folha/export.py:658`.
- Se a Empresa mudou, a porta utiliza o colaborador relido sob a trava e exige precedência da empresa relida. `app/ponto/portas/he.py:398`.

### Consumidor do outbox

O chamador de produção localizado é o management command, protegido pela exclusividade por schema. Ele chama o consumidor sem atomic externo declarado. `app/chamados/management/commands/consumir_eventos_celula.py:17`, `:31`, `app/chamados/reconciliador.py:1548`, `:1557`.

Existe uma etapa financeira anterior e preexistente que trava `EventoCelula` antes de encaminhar o recálculo. Sua ordem merece ser considerada em qualquer certificação global de travas. `app/chamados/reconciliador.py:1762`, `:1769`.

### Relação com as demais portas

- Batida de chão grava pela porta e encaminha o fechamento por evento. `app/ponto/registro_batida.py:203`, `:223`, `:228`.
- Recálculo por evento agenda o efeito após commit e o efeito financeiro toma Empresa antes do Colaborador. `app/ponto/services/fechamento.py:2294`, `:2336`.
- Cartório toma Empresa antes do Colaborador na lavra ordinária e possui tratamento da ordem inversa. `app/ponto/services/cartorio.py:1081`, `:1091`, `:2435`.
- Exportação e regeração tomam Empresa antes da montagem e do registro do TXT. `app/folha/views.py:157`, `:300`, `app/folha/management/commands/regerar_txt_dominio.py:67`, `:124`.

Não encontrei um ciclo novo demonstrável entre essas portas e a aquisição Empresa–Colaborador da recusa automática. Execução concorrente dessas combinações [nao verificado].

## 4. Entrega, falha e repetição do outbox

| Situação | Resultado |
|---|---|
| Recusa efetuada | Confirma a decisão e posteriormente baixa o evento. `app/chamados/reconciliador.py:1727`, `:1741` |
| Competência paga | K10 veta a decisão e o evento recebe baixa normal. `app/ponto/services/ponta_pequena.py:64`, `app/chamados/reconciliador.py:1741` |
| Falha na fábrica | O atomic da fábrica reverte e o evento recebe tentativa e erro. `app/chamados/reconciliador.py:1714`, `:1728`, `:1735` |
| Falha na recusa | A fábrica anteriormente confirmada permanece. O atomic da HE reverte e o evento continua sem baixa. `app/chamados/reconciliador.py:1722`, `:1735` |
| Falha repetida | Após cinco tentativas o evento sai da fila viva e entra no contador de mortos. `app/chamados/reconciliador.py:1542`, `:1582`, `:1588` |
| Adiamento | Continua pendente sem consumir tentativa. `app/chamados/reconciliador.py:1736` |

A repetição da fábrica consulta novamente a célula e desconta os motivos já existentes. A repetição da HE encontra a decisão vigente e retorna sem gravar outra. `app/chamados/services/fabrica_da_celula.py:154`, `:290`, `app/ponto/portas/he.py:381`.

T10 morde precisamente a separação dos atomics e a repetição das perguntas. A baixa silenciosa pela seleção antiga do limite e a retomada depois do desfazimento não são exercitadas. `app/folha/tests/test_consumidores_competencia_paga.py:297`, `app/chamados/reconciliador.py:1721`.

## 5. Campos, unidades e relógio

| Campo ou valor | Escritor e leitor |
|---|---|
| Marca `empresa_id`, `mes`, `ano`, `ativo`, autoria, motivo, datas e `carga_id` | Escrita em `marcar`/`desfazer`. Leitura por K10, admin, planejamento e reversão. `app/folha/services/competencia_paga.py:84`, `:113`, `:139`, `app/folha/admin.py:15`, `app/folha/management/commands/carregar_competencias_pagas.py:23`, `:116` |
| TXT `gerado_em`, `pk`, `invalidada_em` | Registro e invalidação pelo modelo. Vigência por maior par `(gerado_em, pk)` e validade por ausência de invalidação. `app/folha/models.py:189`, `:205`, `:234`, `app/folha/export.py:703` |
| Dia da competência | Janela da empresa, identificada pelo mês e ano do fim. Limites inclusivos. Corte 15 faz 14/12 pertencer a dezembro e 15/12 a janeiro seguinte. `app/ponto/janelas.py:22`, `:36`, `app/folha/services/competencia_paga.py:29` |
| `EventoCelula.data`, `criado_em` | Porta de emissão grava o dia da célula. Consumidor usa o máximo entre o instante da rodada e o instante dos eventos daquele dia. `app/ponto/portas/celula.py:1524`, `app/escala/models.py:2021`, `app/ponto/services/ponta_pequena.py:119` |
| `processado_em`, `tentativas`, `erro` | Consumidor grava a baixa ou a falha. A fila consulta ausência de baixa e tentativas restantes. `app/chamados/reconciliador.py:1733`, `:1582` |
| `limite_decisao_he_min`, minutos da ponta e `minutos_na_decisao` | Limite cadastral em minutos, espelho como fonte dos minutos e porta HE como escritor da decisão. A borda é inclusiva, 15 cabe no limite 15. `app/colaboradores/models.py:82`, `app/ponto/services/he_pendente_lavrado.py:90`, `app/ponto/portas/he.py:67`, `:313` |
| Abandono | Parte do dia do turno, conserva o instante da entrada e compara com a meia-noite civil local. `app/ponto/management/commands/marcar_abandono_provisorio.py:33`, `:65`, `:97` |

O projeto configura `America/Sao_Paulo` e datetimes com fuso. Não identifiquei nova conversão de unidade ou calendário paralelo nesses consumidores. `app/config/settings/base.py:94`, `:96`, `app/ponto/janelas.py:72`, `app/ponto/services/fechamento.py:1983`.

A ressalva temporal e semântica está nos BLOQUEIAS 1–3 e nas FILAS 4–6.

## 6. Migration e marca

- **Ida.** Cria cadastro com FKs protegidas, histórico e unicidade da marca ativa por tripla. `app/folha/migrations/0014_competenciapagaforadosistema.py:52`.
- **Volta.** Retira o modelo do estado migratório, preservando fisicamente a tabela. `app/folha/migrations/0014_competenciapagaforadosistema.py:40`.
- **Reaplicação.** Reutiliza a tabela preservada após as conferências de esquema. Há RED para coluna e restrição ausentes, além da preservação do histórico. `app/folha/tests/test_competencia_ja_paga.py:496`, `:518`, `:540`.
- **Carga.** Abrange empresas cadastradas, inclusive inativas, até agosto de 2026. Exclui marcas já ativas, grava manifesto e utiliza a porta. `app/folha/management/commands/carregar_competencias_pagas.py:23`, `:85`, `:94`.
- **Reversão.** Exige o UUID da carga, atividade da marca e presença da tripla no manifesto. Preserva marca substituta de outro lote. `app/folha/management/commands/carregar_competencias_pagas.py:116`.
- **Tenants.** `folha` está no conjunto de apps dos tenants e a migration respeita o router. O RED apresentado usa uma conexão. Ida, volta e reaplicação em dois ou mais schemas efetivos [nao verificado]. `app/config/settings/saas.py:34`, `:45`, `:93`, `app/folha/migrations/0014_competenciapagaforadosistema.py:14`, `app/folha/tests/test_competencia_ja_paga.py:540`.

## 7. RED, dublês e mutantes

### Qualidade das testemunhas

As marcas A são produzidas pela porta `marcar`, B usa `ExportacaoDominio.registrar`, D registra e invalida o TXT. Os consumidores principais são chamados diretamente. `app/folha/tests/test_consumidores_competencia_paga.py:43`, `:73`, `:124`, `:217`.

A prova de abandono cria escala, gera células, confirma o turno aberto real e invoca o comando. A batida inicial é inserida por `bulk_create`. `app/ponto/tests/test_abandono_nucleo.py:55`, `:70`, `:74`.

T10 injeta diretamente ata 

[truncado em 20000 de 25652 caracteres]

## 20/12 12:14 · sessao 4d208f662299 · Q-VIVAS-LEITORES-SEM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code conferir controle e mutante | onde: app/chamados/tests/test_c1_janela_colab.py:196

**Causa confirmada.** O nascimento de um chamado fechado dispara o S128, que varre as disputas abertas do colaborador e fecha aquelas sem credor vivo (`app/chamados/signals.py:96`, `app/chamados/services/disputa_emissao.py:2390`, `:2453`).

**Cura.** Todos os chamados nascem antes das disputas. Os lotes têm 2 e 10 chamados, com colaboradores distintos e o mesmo corte de competência. Antes da medição, cada disputa corrigível é conferida no banco (`app/chamados/tests/test_c1_janela_colab.py:196`).

O comportamento de `_caso` para os demais testes foi preservado (`app/chamados/tests/test_c1_janela_colab.py:108`).

**Mutante RED-CERTO.** Trocar `.prefetch_related('decisoes').order_by()` por `.order_by()` em `app/chamados/services/janela_colab.py:75` faz a leitura das decisões gerar consultas por pergunta (`app/chamados/models.py:5038`). A igualdade entre as contagens deve falhar (`app/chamados/tests/test_c1_janela_colab.py:228`). Execução do mutante [nao verificado].

**Prova.** Sintaxe validada com `PYTHONDONTWRITEBYTECODE=1`. Diff restrito ao arquivo solicitado, com as demais asserções preservadas. Suíte e mutante aguardam certificação pelo Code. [nao verificado]

## 20/12 12:11 · sessao 0972007e65fd · O38 · construtor · origem=Code

RESUMO: achado 3 | proximo: completar dubles fora da lista e certificar pelo Code | onde: app/chamados/tests/test_dia_batida_c1.py:317

Relatório completo com D1–D8, censo dos 19 leitores, seis REDs e mutantes aplicáveis: [r.md](/tmp/tmp.eVucJ4t0HP/r.md).

## Entrega

| Decisão | Cura | Referência |
|---|---|---|
| D1 | Desfecho pelo estado relido, com atribuição correta dos erros das irmãs. | `app/chamados/services/validacao.py:882` |
| D2 | Validações efetivas e pendências recalculadas pelo juiz existente. | `app/chamados/views_cobrar.py:227` |
| D3 | Motivos visíveis no inline, deduplicados e com tipo de toast correspondente ao desfecho. | `app/templates/chamados/partials/_lista_chamados.html:150` |
| D4 | Aviso de reuso condicionado à materialização bem-sucedida. | `app/chamados/services/materializacao.py:2285` |
| D5 | Tradução de posto restrita à marca `posto_dropdown`. | `app/chamados/catalogo/recusa.py:59` |
| D6 | `Resultado` de módulo, mapa obrigatório e leitores diretos. Cinco arquivos de dublês ajustados. | `app/chamados/services/materializacao.py:2106` |
| D7 | Âncora e pergunta de posto emitidas pelos produtores reais. | `app/chamados/tests/test_validar_diz_o_desfecho.py:85,512` |

A D5 preserva a tradução legítima de posto e os demais motivos conhecidos. O texto desconhecido continua preservado pelo catálogo. `app/chamados/catalogo/recusa.py:59,95`.

## Achados fora da lista autorizada — D8

- `app/chamados/tests/test_dia_batida_c1.py:317` — ambiente AST precisa receber a classe `Resultado`.
- `app/chamados/tests/test_validacao_respeita_tranca.py:91` — dublê positivo precisa devolver o mapa da pergunta.
- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:180` — recibo simulado precisa persistir a validação pela fixture canônica.

## RED e mutantes

Os patches completos estão no [r.md](/tmp/tmp.eVucJ4t0HP/r.md:57).

| Mutante | Regra removida | RED |
|---|---|---|
| M1 | Saída antecipada por reabertura. | `test_validar_diz_o_desfecho.py:242` |
| M2 | Releitura da materialização e atribuição da recusa à irmã. | `test_validar_diz_o_desfecho.py:267` |
| M3 | Recontagem das pendências pelo juiz. | `test_validar_diz_o_desfecho.py:298` |
| M4 | Apresentação dos motivos no JavaScript. | `test_validar_diz_o_desfecho.py:362` |
| M5 | Condição de publicação do reuso após sucesso. | `test_validar_diz_o_desfecho.py:383` |
| M6 | Restrição da tradução de posto. | `test_validar_diz_o_desfecho.py:461` |

**Conferências:** sintaxe AST dos dez arquivos Python aprovada. Os seis patches passaram em `git apply --check --recount --unidiff-zero`.

Suite, RED na base, mortes dos mutantes e execução JavaScript [nao verificado]. Node indisponível nesta cópia. A certificação permanece com o Code e o opus verificador. [nao verificado]

## 20/12 12:08 · sessao 1694950721fb · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: pouso do diff conferido | onde: app/ponto/services/ausencia.py:518

**1. `savepoint=False`**

Nenhuma regressão transacional identificada. Percorri os quatro `try` de `_lancar_ausencia`.

- O veto de precedência e o `full_clean` convertem as exceções em `AusenciaInvalida` e as propagam. `app/ponto/services/ausencia.py:693-707`.
- O INSERT conserva seu savepoint próprio. A captura limpa o anexo e relança a exceção original ou a recusa traduzida. `app/ponto/services/ausencia.py:731-751`.
- A falha posterior à criação limpa o anexo e propaga a exceção. `app/ponto/services/ausencia.py:756-778`.

Nas chamadas internas, a trilha conserva seu savepoint, a invalidação do fechamento conserva seus savepoints por competência e a reabertura conserva o isolamento de `_ato_com_anexo` e `mudar_estado`. `app/core/observ.py:137`, `app/ponto/services/fechamento.py:2051-2074`, `app/ponto/services/ausencia.py:376,1155,1554-1576`.

Mesmo que uma captura interna já deixe a transação marcada para rollback, essa condição chegaria ao mesmo `atomic()` externo na base. A nova borda fica integralmente dentro dele. `app/ponto/services/ausencia.py:499-518`.

**2. Chamadores com transação própria**

Protegidos pelo savepoint de `criar_ausencia`, situado antes da nova borda transacional. `app/ponto/services/ausencia.py:499-518`.

- `espelhar_ferias` captura a recusa, continua o laço e grava Pauta. O teste exige cinco recusas, uma Pauta e idempotência na repetição. `app/ponto/services/ausencia.py:1589,1645-1662`, `app/ponto/tests/test_hj091_ferias_derivadas.py:459-474`.
- `veredito_celula` conserva seu tratamento de recusa e rollback. `app/ponto/services/veredito_celula.py:365,505-513`.
- O copiloto determina explicitamente rollback. `app/core/views_ia.py:998-1005`.

**3. Commit e anexo** [nao verificado]

`marcar_commit` continua registrado antes das travas, condicionado ao autocommit original. A execução continua dependente do commit externo. As condições e os momentos de limpeza do anexo são preservados, inclusive na reabertura. `app/ponto/services/ausencia.py:346-385,489-515,731-775,1554-1576`.

**4. Travas e consultas**

A ordem permanece Empresa → Colaborador → Ausência → cadastro `FOR SHARE`. O decorador adicionado entra em transação já aberta, sem criar savepoint SQL adicional. `app/ponto/services/ausencia.py:91-125,499-564`.

Contagem de consultas idêntica por inspeção do fluxo. Medição comparativa de SQL [nao verificado].

**5. RED, controle, mutante e comboio**

- **Host:** motivo correto. A violação da base aponta exatamente para a trava que ganhou cobertura. O varredor reconhece o decorador parametrizado. `x_3_placar.txt:3`, `bin/atomicidade_da_porta.py:28-34,63-81`.
- **Controle:** 64 testes verdes. `x_3_placar.txt:1`. [nao verificado]
- **M1:** os três erros são compatíveis com a perda do savepoint externo. O contraexemplo é a primeira recusa do espelho comprometer a transação e impedir as consultas dos dias seguintes. O teste exige precisamente essa continuidade. `app/ponto/tests/test_hj091_ferias_derivadas.py:459-474`, `x_3_placar.txt:2`. A exceção efetiva dos três erros, sem traceback, está [nao verificado].
- **Comboio:** o placar indica 65/65 chamadas cobertas. O SQL cru `FOR SHARE`, fora da pergunta da AST, tem guarda explícita de transação. `x_3_placar.txt:3`, `app/ponto/services/ausencia.py:91-100`. A atribuição de outros sítios ao merge `4c2c73a30` está [nao verificado], pois a cópia não disponibiliza histórico Git.

**6. Classes de reprovação**

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum introduzido. `x_1_diff.patch:1-10`. |
| Selo sem mordida | RED específico observado. `x_3_placar.txt:3`. |
| Órfão | A limpeza existente continua nos caminhos de falha e o helper tem chamador. `app/ponto/services/ausencia.py:504,511-513,736,775`. |
| Texto que diz mais que o código | As afirmações estruturais do construtor conferem com o fluxo. `app/ponto/services/ausencia.py:499-518`. A causalidade observada do M1 permanece [nao verificado]. |

**Volta:** rc=0, 21.078 testes, zero vermelhos, ruff=0, no hash solicitado, conforme `x_4_volta.txt:1`. [nao verificado]

**BLOQUEIA 0 · FILA 0.** Nenhum contraexemplo de regressão demonstrado no diff entregue. `x_1_diff.patch:1-10`, `x_4_volta.txt:1`.

## 20/12 12:05 · sessao 3dddcb6a027b · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/colaboradores/views.py:2750

## PR6 — Cura construída

- **D1–D2.** A preferência passa a ser gravada exclusivamente pelo POST autorizado. A validação consulta `pracas_visiveis` e é compartilhada pela tela e pelos lotes. GET com praça inválida, inclusive na preferência legada, apresenta todas as praças e preserva a preferência armazenada. POST inválido responde 400. A porta permanece fora do censo de recusas, conforme seu critério de inclusão. `app/colaboradores/views.py:2716`, `:2749`, `:2940`; `app/core/tests/test_contrato_recusa_critica.py:83`.
- **D3–D5.** Removidas a fila, a praça pendente e o parâmetro de consulta auxiliar. A escolha envia imediatamente o POST com CSRF e os filtros atuais. O formulário aguarda a confirmação. Em falha, recupera a praça da lista aplicada e apresenta aviso. Adotei prazo de 15 segundos com `AbortController`. `app/templates/colaboradores/partials/painel_situacional.html:157`, `:187`, `:195`, `:219`.
- **D6.** As duas portas consomem os filtros do envelope uma vez. A reabertura contextual do modal também funciona pelo marcador de diagnóstico. `app/templates/core/_posicao_volta.html:42`, `:118`; `app/templates/core/dashboard2.html:23`; `app/templates/colaboradores/partials/botao_painel_situacional.html:67`.
- **D7.** A sentinela transporta a praça efetivamente aplicada, inclusive vazia. `app/colaboradores/views.py:2875`, `:2910`, `:2980`.
- **D8.** Saúde e Pendências compartilham a montagem da URL do diagnóstico. Corrigidos os três fechamentos excedentes. A alteração adicional em `_ps_linha.html` foi necessária para migrar o segundo consumidor dessa URL. `app/templates/core/_posicao_volta.html:47`; `app/templates/colaboradores/partials/_ps_linha.html:4`; `app/templates/colaboradores/partials/pendencias_disputa.html:10`; `app/templates/colaboradores/partials/painel_situacional.html:361`.
- **D9.** O destino padrão da regularização é o painel operacional. Seu juiz encaminha ao dashboard quando falta a permissão situacional. `app/colaboradores/views.py:3173`; `app/core/views.py:617`.

### Quem ganha e quem perde o botão

| Situação | Resultado | Fonte |
|---|---|---|
| Supervisão, DP e TI sem `is_staff`, com a permissão semeada | Ganham | `app/colaboradores/mixins.py:354` |
| Supervisão, DP e TI com `is_staff` e a permissão | Conservam | `app/colaboradores/mixins.py:354` |
| Gestor regional, supervisor de posto e demais usuários staff sem a permissão | Perdem | `app/core/credenciais.py:132` |
| Usuários de outros setores com autorização individual | Ganham se anteriormente excluídos pelo requisito staff | `app/colaboradores/mixins.py:322` |
| Superuser | Conserva | `app/colaboradores/mixins.py:326` |

O botão consulta `perms.colaboradores.rbac_ver_painel_situacional`. `app/templates/colaboradores/partials/botao_painel_situacional.html:2`.

Distribuição efetiva dos usuários em produção [nao verificado].

## RED-CERTO — Mutantes

Os sete patches passaram por `git apply --check`, individualmente, sobre a cópia construída. A execução dos testes na base e nos mutantes permanece [nao verificado]. [nao verificado]

### M1 — Transferir a escrita novamente ao GET

**Teste:** `test_post_confirma_praca_e_get_inclusive_da_volta_nao_escreve`. O RED esperado é a alteração da preferência A pela leitura de B. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:67`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2750,6 +2750,7 @@
     if request.method == 'POST':
         if f_praca is None:
             return HttpResponse('Praça inválida.', status=400)
+    if request.method == 'GET' and 'praca_id' in filtros and f_praca is not None:
         PreferenciaUI.set_pref(request.user, 'situacional_praca', f_praca)
     f_praca = f_praca or ''
     f_periodo = filtros.get('periodo', '7d')
```

### M2 — Eliminar a recusa da praça inválida

**Teste:** `test_praca_invalida_recusada_no_post_e_neutra_nas_leituras`. O RED esperado é a ausência do HTTP 400 e a perda da preferência válida. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:104`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2748,8 +2748,6 @@
     pracas = pracas_visiveis()
     f_praca = _praca_situacional(request, filtros, pracas)
     if request.method == 'POST':
-        if f_praca is None:
-            return HttpResponse('Praça inválida.', status=400)
         PreferenciaUI.set_pref(request.user, 'situacional_praca', f_praca)
     f_praca = f_praca or ''
     f_periodo = filtros.get('periodo', '7d')
```

### M3 — Eliminar a recuperação do select após falha

**Teste:** `test_falha_so_da_gravacao_preserva_praca_aviso_e_busca_ate_confirmar`. O RED esperado é encontrar B no select após a falha da gravação. O cenário também cobre falhas de rede, HTTP, prazo e perda da resposta após a escrita. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:673`.

```diff
diff --git a/app/templates/colaboradores/partials/painel_situacional.html b/app/templates/colaboradores/partials/painel_situacional.html
--- a/app/templates/colaboradores/partials/painel_situacional.html
+++ b/app/templates/colaboradores/partials/painel_situacional.html
@@ -219,7 +219,6 @@
         if(pedido!==pedidoPainel||!root.isConnected||corpo.hasAttribute('data-ps-carregando')||(!gravar&&e.name==='AbortError'))return;
         var aviso=root.querySelector('[data-ps-erro]');
         if(gravar){
-          qc.elements.praca_id.value=new URLSearchParams(root.dataset.voltaFiltros).get('praca_id');
           aviso.textContent='Não foi possível confirmar a praça. Tente novamente.';
         }
         aviso.hidden=false;
```

### M4 — Eliminar a identificação da gravação em andamento

**Teste:** `test_fechar_e_reabrir_durante_gravacao_e_depois_da_confirmacao_nas_duas_portas`. O RED esperado é uma leitura concorrente durante a gravação. O cenário abrange também a abertura por envelope com praça A e preferência B. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:699`.

```diff
diff --git a/app/templates/colaboradores/partials/painel_situacional.html b/app/templates/colaboradores/partials/painel_situacional.html
--- a/app/templates/colaboradores/partials/painel_situacional.html
+++ b/app/templates/colaboradores/partials/painel_situacional.html
@@ -184,7 +184,6 @@
       var opcoes={signal:ctl.signal};
       if(gravar){
         guardarFoco();
-        root.setAttribute('data-ps-gravando','');
         qc.inert=true;
         opcoes.method='POST';
         opcoes.headers={'X-CSRFToken':qc.elements.csrfmiddlewaretoken.value};
```

### M5 — Omitir a praça aplicada da sentinela [nao verificado]

**Teste:** `test_sentinela_conserva_praca_confirmada_inclusive_todas`. O RED esperado é o lote original consultar a preferência B e devolver um universo diferente do inicial. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:137`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2907,7 +2907,6 @@
     ultimo venceria: a partir do terceiro lote a tabela repetiria linhas."""
     qs = filtros.copy()
     qs.pop('offset', None)
-    qs['praca_id'] = f_praca
     return qs.urlencode()
 
 
```

### M6 — Retirar o envelope do clique de Pendências

**Teste:** `test_voltar_de_pendencias_reabre_diagnostico_inclusive_fora_da_saude`. O RED esperado é a ausência do recorte e marcador no destino do diagnóstico. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:784`.

```diff
diff --git a/app/templates/colaboradores/partials/pendencias_disputa.html b/app/templates/colaboradores/partials/pendencias_disputa.html
--- a/app/templates/colaboradores/partials/pendencias_disputa.html
+++ b/app/templates/colaboradores/partials/pendencias_disputa.html
@@ -7,7 +7,7 @@
   <div style="display:flex;justify-content:space-between;gap:12px;padding:8px 10px;border-top:1px solid #f1f5f9;cursor:pointer;"
        onmouseover="this.style.background='#f8fafc'" onmouseout="this.style.background='white'"
        data-volta-reabrir="diagnostico-{{ it.colaborador_id }}"
-       onclick="abrirDiagnosticoSituacional(this,'{{ it.nome|escapejs }}',{{ it.colaborador_id }})">
+       onclick="abrirDrawer('{{ it.nome|escapejs }}', '/colaboradores/colab/{{ it.colaborador_id }}/diagnostico-drawer/')">
     <span style="color:#0f172a;font-weight:600;">{{ it.nome|truncatechars:42 }}</span>
     <span style="color:var(--hx-slate-500);white-space:nowrap;">{{ it.dias }}d</span>
   </div>
```

### M7 — Restaurar o destino e a autorização anteriores

**Testes:** `test_regularizar_sem_dashboard_de_gestao_e_botao_pela_acao_situacional` e `test_botao_abre_painel_para_usuario_sem_staff_nem_dashboard_de_gestao`. Os REDs esperados são o destino incorreto e a ausência do botão para o usuário autorizado. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:219`; `app/core/tests/test_smoke_clique_painel_situacional_busca.py:743`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3170,7 +3170,7 @@
         if reg is None:
             from chamados.services.trilha_reabertura import MENSAGEM_VINCULO_ENCERRADO
             return recusar(HttpResponseBadRequest, MENSAGEM_VINCULO_ENCERRADO, colab)
-        return resposta_acao(request, ok=True, volta_padrao=reverse('core:painel_operacional'),
+        return resposta_acao(request, ok=True, volta_padrao=reverse('core:dashboard'),
                              somente_redirect=True)
     return render(request, 'colaboradores/partials/_form_regularizar.html', {
         'colab': colab,
diff --git a/app/templates/colaboradores/partials/botao_painel_situacional.html b/app/templates/colaboradores/partials/botao_painel_situacional.html
--- a/app/templates/colaboradores/partials/botao_painel_situacional.html
+++ b/app/templates/colaboradores/partials/botao_painel_situacional.html
@@ -1,5 +1,5 @@
 {# S115 — Botao Painel Situacional + Modal Fullscreen #}
-{% if perms.colaboradores.rbac_ver_painel_situacional %}
+{% if request.user.is_superuser or request.user.is_staff %}
 <button id="btn-painel-sit" type="button" onclick="abrirPainelSit()" class="hx-stat-fx" style="display:inline-flex;align-items:center;gap:6px;font-size:11px;font-weight:600;padding:5px 10px;border-radius:999px;background:#eff6ff;border:1px solid #bfdbfe;color:#1e40af;cursor:pointer;line-height:1;text-decoration:none;" title="Painel Situacional">
   &#x1F4CA; Painel Situacional
 </button>
```

## Conferência da entrega

- Sintaxe Python conferida por `ast.parse`, rc 0 nos três arquivos Python alterados. `app/colaboradores/views.py:2716`; `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:67`; `app/core/tests/test_smoke_clique_painel_situacional_busca.py:469`.
- Os quatro testes de recusa da PR5 foram preservados. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:260`.
- O adaptador do smoke passa a entregar respostas produzidas pelo Django Client conforme o método HTTP observado e reexecuta as operações para conferir a preferência persistida. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:57`, `:545`.
- `git diff --check` e verificação de aplicabilidade dos sete mutantes retornaram rc 0. Execução da suite, Chromium, REDs e morte dos mutantes [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=app/colaboradores/views.py:2750, testemunha=app/colaboradores/models.py:205, RED=app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:67 e app/core/tests/test_smoke_clique_painel_situacional_busca.py:673, quem-mais-le=app/colaboradores/views.py:2940 e app/templates/core/_posicao_volta.html:118, juizes novos=0, padrao=escritor unico.

## 20/12 11:58 · sessao 05500e7b43fd · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/templates/ponto/ausencias.html:317

## Entrega

- **D1:** leitura de `msg`, `mensagem` e `erro`, nessa ordem. O texto escolhido alimenta o toast e o histórico. Campos vazios acionam `falhaLoteERecarregar`. (`app/templates/ponto/ausencias.html:317-326`)
- **D2:** cancelamento com `ok === true` recarrega imediatamente. Os demais resultados passam pelo tratador compartilhado. (`app/templates/ponto/ausencias.html:292-295`)
- **D3:** a cura está restrita ao consumidor JSON. As decisões, contagens e mensagens continuam nas portas existentes. (`app/ponto/views.py:2359-2487`)

## REDs

Todos em `app/ponto/tests/test_aviso_abono_portas_f2.py`.

| Teste | Resultado esperado na base | [nao verificado]
|---|---|
| `test_RED_recusa_de_permissao_das_tres_acoes_mostra_texto_e_recarrega` (:500) | Vermelho. Aprovação e rejeição perdem o texto do 403. Cancelamento descarta a resposta. |
| `test_RED_cancelamento_parcial_mostra_resultado_real_antes_e_depois_do_get` (:534) | Vermelho. O cancelamento parcial recarrega silenciosamente. |
| `test_cancelamento_inteiro_recarrega_sem_toast_novo` (:555) | Verde por caracterização. | [nao verificado]
| `test_RED_lote_respeita_ordem_dos_campos_e_texto_de_falha` (:578) | Vermelho. Exercita adicionalmente a precedência e a ausência de texto com respostas sintéticas. |

O smoke transporta corpo, status HTTP e Content-Type da resposta, além dos múltiplos IDs selecionados. As asserções anteriores de recuperação foram preservadas. (`app/ponto/tests/test_aviso_abono_portas_f2.py:596-656`)

## Mutantes

### M1 — Retira `mensagem` e `erro` da leitura

Morte esperada pelo RED de permissão e pelo RED da ordem dos campos, na comparação do toast recuperado (`app/ponto/tests/test_aviso_abono_portas_f2.py:607`).

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -318 +318 @@
-  var msg = d.msg || d.mensagem || d.erro;
+  var msg = d.msg;
```

### M2 — Restaura a recarga cega do cancelamento

Morte esperada pelo RED do cancelamento parcial e pelo cenário de cancelamento do RED de permissão (`app/ponto/tests/test_aviso_abono_portas_f2.py:523-524`, `:552-553`, `:607`).

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -292,4 +292 @@
-    }).then(function (r) { return r.json(); }).then(function (d) {
-      if (d.ok === true) location.reload();
-      else toastLoteERecarregar(d);
-    }, falhaLoteERecarregar);
+    }).then(function (r) { return r.json(); }).then(function () { location.reload(); }, falhaLoteERecarregar);
```

### M3 — Retira o texto do histórico

Morte esperada pelos REDs de permissão e cancelamento parcial. O toast imediato sobrevive, mas a contagem do texto no documento recarregado falha (`app/ponto/tests/test_aviso_abono_portas_f2.py:607`).

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -321 +321 @@
-  history.replaceState({...history.state, ausenciaLote: {msg: msg, tipo: d.ok ? 'sucesso' : 'erro'}}, '');
+  history.replaceState({...history.state, ausenciaLote: {tipo: d.ok ? 'sucesso' : 'erro'}}, '');
```

## Prova

- Sintaxe Python conferida com `ast.parse`, retorno 0, usando `PYTHONDONTWRITEBYTECODE=1`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:1`)
- Execução dos REDs, caracterização, Chromium, aplicação e morte dos mutantes, suite e ocorrência em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/ponto/ausencias.html::toastLoteERecarregar, testemunha=app/ponto/views.py:2359-2487 e app/core/middleware.py:19-40, RED=app/ponto/tests/test_aviso_abono_portas_f2.py:500-593, quem-mais-le=app/templates/ponto/ausencias.html:212-216 e :284-350, juizes novos=0, padrao=fonte unica

## 20/12 11:52 · sessao 9ac24526993b · O38 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar ajuste do duble de recusa | onde: app/chamados/tests/test_fio_le_o_juiz.py:251

A D6 exige corrigir um arquivo fora da lista autorizada. O dublê de `_materializar_uma` retorna implicitamente `None`, incompatível com a leitura direta de `resultado.desfechos` exigida pela decisão. `app/chamados/tests/test_fio_le_o_juiz.py:251` e `app/chamados/services/validacao.py:857`.

Parei conforme a D8. Nenhum arquivo alterado. Cura, REDs e mutantes pendentes [nao verificado].

## 20/12 11:50 · sessao d3cb7108dc06 · AVISO-ABONO-EM-DIA-TRABALHADO · leitura · origem=Code

RESUMO: continuar | proximo: fechar o retorno JSON das três ações pelo tratador existente | onde: app/templates/ponto/ausencias.html:314

## 1. Bloqueio da g3

**B3 confirmado. Deve bloquear o pouso.** (`CLAUDE.md:162-167`) [nao verificado]

| Gesto | Comportamento confirmado |
|---|---|
| Usuário autorizado a visualizar, sem permissão de edição, seleciona e pede aprovação | A porta devolve 403 com `erro`; o middleware acrescenta `mensagem`; a tela lê exclusivamente `msg`. `app/ponto/views.py:2360-2362`, `app/core/middleware.py:18-41`, `app/templates/ponto/ausencias.html:314-317` |
| O mesmo usuário pede cancelamento | A tela descarta o JSON e recarrega silenciosamente. `app/templates/ponto/ausencias.html:284-293` |
| DP seleciona A válida e B já rejeitada e confirma cancelamento | A é cancelada, B conta como falha e a mensagem do resultado parcial é descartada. `app/ponto/views.py:2460-2487`, `app/templates/ponto/ausencias.html:292` |

**A main já apresenta os dois defeitos.** Nos anexos x_5 e x_6, aprovação e rejeição leem somente `d.msg`, enquanto cancelamento descarta a resposta inteira. O delta x_3 acrescenta tratamento de promessa rejeitada. B3 antecede a g3 e permanece funcionalmente equivalente nas situações demonstradas. (`app/templates/ponto/ausencias.html:292`, `:314-345`)

Há produtores em portas reais. As permissões são distintas, podem ser administradas pelo quadro e a lista oferece seleção e ações a quem possui somente visualização. (`app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8-9`, `app/core/views_quadro.py:43-45`, `app/ponto/views.py:2185-2189`, `app/templates/ponto/ausencias.html:117-124`, `:151`)

Ocorrências efetivas, usuários atingidos e frequência em produção são [nao verificado].

O PRINCIPIO estabelece dois critérios independentes, regressão criada pela volta e bug provado no caminho da fatia. B3 satisfaz o segundo. A cadeia de resposta das ações é precisamente a que D2 modificou. A LEI-AKITA 6 manda curar o bug provado nesse caminho, e a emenda vigente admite prova pela porta de produção. (`CLAUDE.md:24-25`, `:162-168`, `app/docs/BACKLOG.md:3376`)

## 2. Comparação com a g2

As causas imediatas são distintas.

- **B1 da g2:** perda da recusa crítica anterior. A g3 preserva o motivo original antes de acrescentar o aviso de abono. (`app/ponto/views.py:2616-2624`, `app/core/respostas.py:158-160`)
- **B2 da g2:** exceção técnica interrompe o lote e rejeita a promessa antes de chegar ao toast. A g3 acrescenta a recuperação. (`app/ponto/views.py:2385-2398`, `app/templates/ponto/ausencias.html:320-332`)
- **B3 da g3:** a promessa resolve com JSON, mas o consumidor perde seu conteúdo. (`app/templates/ponto/ausencias.html:292`, `:314-317`)

B2 e B3 convergem no mesmo tratador da tela, o que favorece uma única correção localizada. (`app/templates/ponto/ausencias.html:314-345`)

Pelos resumos fornecidos, o disparo automático da PARADA 3(c) sequer ocorreu. Os bloqueios caíram de dois para um e o arquivo do `onde:` mudou. Repetição de vermelhos na inteira [nao verificado]. (`CLAUDE.md:212-217`)

## 3. Caminho

**DECIDIDO PELA LEI LEI-AKITA 6 e PRINCIPIO 7b: CONTINUAR | contestavel.** (`CLAUDE.md:24-25`, `:162-168`)

A entrega de aviso permanece no escopo registrado da fatia 2. O conserto restante cabe no tratamento da resposta da tela, preservando as decisões e contagens das portas existentes. (`app/docs/BACKLOG.md:2920`, `app/ponto/views.py:2385-2411`, `:2427-2487`)

As três ações devem passar pelo `toastLoteERecarregar`, que já existe e concentra toast, histórico e recarga. A casa também possui `showToast`, com o adaptador `hxToast`, e tratamento global de erros HTMX. Os lotes usam `fetch`, portanto os eventos HTMX não recebem suas respostas. (`app/templates/ponto/ausencias.html:314-345`, `app/templates/core/_dialogo.html:26-87`, `:245`)

**O que pesa contra continuar:** B3 é anterior à obra, e D2 delimita a recuperação originalmente pedida a HTML e rede, preservando o sucesso do cancelamento. Isso restringe a cura ao consumidor compartilhado. (`app/docs/LEIS.md:59-62`, `app/templates/ponto/ausencias.html:292`)

O corte de medição do impacto também merece registro. O dossiê original menciona 14 colaboradores para o aviso de abono. O impacto específico de B3 em colaboradores, dias e minutos é [nao verificado]. (`app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2920`)

## 4. Menor conjunto de mudanças

Dois arquivos bastam pela leitura.

| Arquivo | Mudança |
|---|---|
| `app/templates/ponto/ausencias.html:314-322` | Consumir os campos existentes do contrato JSON, `msg`, `mensagem` e `erro`. Usar o mesmo texto no toast imediato e no histórico, respeitando `ok`. |
| `app/templates/ponto/ausencias.html:284-293` | Encaminhar a resposta do cancelamento ao tratador comum. Preservar a recarga imediata no sucesso e apresentar o resultado quando houver falha. |
| `app/ponto/tests/test_aviso_abono_portas_f2.py:468-580` | Ampliar o smoke existente para transportar status HTTP real e múltiplos IDs. Hoje o arranjo admite um ID e fabrica a resposta JSON com status 200. |

A origem da deficiência está no consumidor. As portas já fornecem os motivos e os contadores, e o middleware já fornece `mensagem` para as recusas. (`app/ponto/views.py:2360-2362`, `:2410-2411`, `:2480-2487`, `app/core/middleware.py:18-41`)

### REDs que faltam

**RED 1 — Recusa de permissão.** Com usuário que tenha `ver_ausencias` sem `editar_ausencias`, abrir a lista, selecionar uma ausência e confirmar Aprovar ou Cancelar. Para rejeição, chamar a função pelo arranjo existente do smoke, pois a barra oferece somente Aprovar e Cancelar. (`app/templates/ponto/ausencias.html:117-124`, `:336`, `app/ponto/tests/test_aviso_abono_portas_f2.py:550-552`)

Exigir a resposta real 403, toast de erro com `Acesso negado.`, uma recarga, o mesmo texto no documento recarregado e consumo de `ausenciaLote`. Hoje a aprovação perde o texto e o cancelamento descarta a resposta. (`app/ponto/views.py:2360-2362`, `:2415-2418`, `:2455-2457`, `app/templates/ponto/ausencias.html:212-216`, `:292`, `:314-317`)

**RED 2 — Cancelamento parcial.** Lançar A e B por portas reais, abrir a lista, cancelar B por outra operação, selecionar A+B no documento anterior e confirmar Cancelar. Exigir A cancelada, B preservada, `ok=false`, `canceladas=1`, `falhas=1` e apresentação do `msg` real antes e depois da recarga. Hoje o texto é descartado. (`app/ponto/views.py:2562-2569`, `:2460-2487`, `app/templates/ponto/ausencias.html:292`)

São vermelhos previstos por inspeção. Execução efetiva [nao verificado].

Depois da cura, seguir os portões de mão única, com prova dos REDs, mutantes, censo, verificação Codex, inteira da junção e opus final. (`CLAUDE.md:146-150`, `:158-174`)

## 5. Fila de x_1

**Nenhum dos dois itens demonstrou obrigação adicional antes do pouso.** [nao verificado]

- **FILA 1 → ESMERIL.** O problema de exceções dentro do próprio tratador existe na cadeia da promessa. Porém, as três portas devolvem objetos JSON. Produtor real de `null` ou falha efetiva de `history.replaceState` [nao verificado]. (`app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314-345`)
- **FILA 2 → ESMERIL.** A tentativa de recarga está implementada. Sessão invalidada ou indisponibilidade total da rede podem impedir o GET atualizado. A violação demonstrada do contrato D2 nesses cenários permanece [nao verificado]. (`app/templates/ponto/ausencias.html:317-321`, `app/core/signals.py:46-53`, `app/static/sw.js:28-49`)

A destinação segue o PRINCIPIO vigente para os achados restantes. (`CLAUDE.md:166-170`)

Identidade dos HEADs por Git, execução dos testes e ocorrência dos contraexemplos em produção permanecem [nao verificado]. [nao verificado]

## 20/12 11:49 · sessao 389bad8b57a6 · - · - · origem=Ronald (tmux)

**B3 confirmado pelo código; recomendo manter o bloqueio e continuar com correção pontual.** O PRINCIPIO bloqueia bug provado no caminho da fatia, independentemente de ser anterior à volta (CLAUDE.md:162-167). B3 atinge diretamente as respostas das três ações alteradas pela g3 (app/templates/ponto/ausencias.html:292,314-345).

- O perfil com visualização e sem edição é possível pelas permissões distintas e pelo quadro administrativo. A lista só exige visualização e exibe seleção, Aprovar e Cancelar (app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8-9, app/colaboradores/mixins.py:322-330, app/core/views_quadro.py:43-45, app/ponto/views.py:2065-2070,2185-2189, app/templates/ponto/ausencias.html:117-124,151).
- As três portas retornam 403 com `erro`. O middleware acrescenta `mensagem`, enquanto o tratador lê `msg` e o consumidor posterior exige texto (app/ponto/views.py:2360-2362,2415-2418,2455-2457, app/core/middleware.py:19-43, app/config/settings/base.py:62, app/templates/ponto/ausencias.html:212-216,314-317).
- Cancelamento parcial é reproduzível sem concorrência. Lance A e B, cancele B, mantenha a lista sem filtro de status, selecione ambas e confirme Cancelar. A recebe a decisão, B conta como falha e o texto retornado é descartado pela tela (app/ponto/views.py:2248-2262,2461-2487, app/ponto/turnos.py:3474-3497, app/templates/ponto/ausencias.html:147-151,292).
- Main já contém ambas as falhas, conforme os hunks de x_5 e x_6. O delta x_3 acrescenta recuperação de promessas rejeitadas, sem corrigir o consumo de JSON válido. Portanto B3 não nasce nem cresce funcionalmente na g3. Ocorrência concreta em produção [nao verificado].
- B2 g2 e B3 g3 atingem o retorno da tela, com causas imediatas diferentes. B2 envolve exceção técnica e promessa rejeitada. B3 envolve promessa resolvida cujo resultado é lido incorretamente ou descartado (app/ponto/views.py:2385-2398, app/templates/ponto/ausencias.html:292,314-345).
- O RED mínimo usa requisições reais Django, com permissão efetivamente limitada e com cancelamento parcial por registros produzidos pelas portas. Reutiliza o smoke existente e exige texto exato imediato, texto uma vez após GET, estado consumido, um POST e uma recarga. O arranjo precisaria transportar status HTTP e aceitar múltiplos IDs (app/ponto/tests/test_aviso_abono_portas_f2.py:468-569). Rejeição é acionada diretamente pelo smoke porque a barra só oferece Aprovar e Cancelar (app/templates/ponto/ausencias.html:117-124,336, app/ponto/tests/test_aviso_abono_portas_f2.py:550-552). Execução do RED [nao verificado].

O gatilho formal de laço também merece registro. Os laudos g2 e g3 apresentam arquivos diferentes no `onde:` e redução de dois bloqueios para um, sem suites consecutivas vermelhas informadas. A condição automática da PARADA 3(c) não está satisfeita (CLAUDE.md:212-217). A comparação solicitada pode ser decidida pela lei viva.

## 20/12 11:49 · sessao 1d483f425b08 · - · - · origem=Ronald (tmux)

**O tratador existente basta.** O ponto comum é `toastLoteERecarregar`, que já concentra apresentação, persistência no histórico e recarga. Aprovar e rejeitar passam por ele, cancelar descarta o JSON válido. (`app/templates/ponto/ausencias.html:292`, `:314-345`)

- O componente compartilhado `hxToast` adapta o `showToast` único. O tratador global de erros acompanha eventos HTMX, enquanto os lotes usam `fetch`. (`app/templates/core/_dialogo.html:26-87`, `:245`)
- O middleware já normaliza as recusas HTTP acrescentando `mensagem`. O reparo mínimo seria consumir `msg`, `mensagem` e `erro` no tratador local, persistindo o mesmo texto mostrado, e fazer as três ações passarem por ele. (`app/core/middleware.py:19-44`, `app/templates/ponto/ausencias.html:314-345`)
- Preservar a recarga imediata do cancelamento bem-sucedido, conforme D2 do brief fornecido. O erro do cancelamento deve ter a mesma recuperação das outras ações. (`app/templates/ponto/ausencias.html:292`)

**RED por gesto real**

1. Usuário autorizado a visualizar, sem permissão de edição, abre a lista e tenta cada ação. Capture a resposta HTTP 403 da própria porta. Verifique o texto exato da recusa no toast imediato e após a recarga, com consumo da chave. (`app/colaboradores/mixins.py:322-331`, `app/ponto/views.py:2360-2362`, `:2415-2418`, `:2455-2457`)
2. Abra a lista com duas ausências aprovadas, selecione ambas, cancele B por outra operação e envie o lote A+B. Deve aparecer a mensagem real de resultado parcial, com uma cancelada e uma falha. (`app/ponto/views.py:2460-2487`)
3. Estenda o smoke existente para transportar o status HTTP real e selecionar múltiplos IDs. A sonda hoje fabrica uma resposta HTTP 200 para o JSON e admite somente um ID. (`app/ponto/tests/test_aviso_abono_portas_f2.py:510-546`). Vermelho efetivamente executado [nao verificado].

O PRINCIPIO distingue regressão criada de bug provado no caminho da fatia. B3 pertence ao caminho de tratamento diretamente tocado pelo D2, embora seja anterior. Recomendo continuar com esse conserto localizado. (`CLAUDE.md:162-170`, `app/templates/ponto/ausencias.html:292`, `:332`, `:345`)

Os dois itens de fila permanecem fora do bloqueio. JSON `null` e falha de `history.replaceState` não têm ocorrência demonstrada [nao verificado]. A recuperação diante de indisponibilidade completa da navegação depende de conectividade e sessão, com ocorrência concreta [nao verificado]. (`app/templates/ponto/ausencias.html:314-321`, `app/static/sw.js:28-49`). O impacto em colaboradores e dias também é [nao verificado].

## 20/12 11:49 · sessao f6b05b8225b1 · - · - · origem=Ronald (tmux)

**CONTINUAR**, pelo critério do PRINCIPIO 7b. O tratamento do retorno do lote é parte da cadeia modificada pela fatia. Bug provado nesse caminho bloqueia independentemente de constituir regressão. A prova por porta de produção dispensa comprovação de ocorrência histórica em produção. CLAUDE.md:24-25, CLAUDE.md:162-170.

Pesa contra continuar a literalidade do D2, que trata especificamente HTML e rede, preservando o sucesso do cancelamento. A correção deve limitar-se ao retorno da tela e conservar esse caminho de sucesso. LEIS.md:59-62.

O disparo automático do LACO não ocorreu pelos resumos fornecidos, pois o arquivo mudou e os bloqueios caíram de dois para um. CLAUDE.md:211-218. A comparação expressamente pedida continua cabível.

O corte de medição do impacto consta em CORTES.md:736, com registro ainda aberto em BACKLOG.md:2964. O dossiê original indica 14 colaboradores, mas a quantidade atingida pelo B3 é [nao verificado]. BACKLOG.md:2920.

Os itens de fila sem produtor demonstrado ou fora da entrega obrigatória seguem ao ESMERIL. O pouso exige volta, revisão Codex, inteira, mutantes, censo, opus final e linha LEI-AKITA, conforme CLAUDE.md:58-60, CLAUDE.md:146-150 e CLAUDE.md:158-174. [nao verificado]

## 20/12 11:47 · sessao d8465808cea4 · O38 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: corrigir a testemunha do inline e o desfecho sem plantio | onde: app/chamados/views_cobrar.py:227

## 1. Censo das portas

Censo dos chamadores de produção na cópia examinada.

| Autoridade chamada | Chamador | Consumo do retorno |
|---|---|---|
| `validar_pergunta` | app/chamados/services/acoes_disputa.py:21 | Lê `estado`, `ok`, `msg`, `irmas`. |
| Idem | app/chamados/services/acoes_disputa.py:460 | Correção administrativa lê `ok`, `erros`, `msg`. |
| Idem | app/chamados/services/declaracao_texto.py:747 | Propaga `ok`, `estado`, `msg`, `erros`, `desfecho`. |
| Idem | app/ponto/services/veredito_celula.py:310 | Converte para a tupla própria da grade. |
| Idem | app/api/foto_recebida.py:96 | Conta `ok`. |
| Idem | app/chamados/management/commands/validar_classe_a.py:132 | Conta `ok` e `estado`. |
| `acao_validar_pergunta` | app/chamados/views.py:534 | Recebe a resposta HTTP. |
| Idem | app/chamados/services/fio.py:891 | Recebe a resposta HTTP. |
| Idem | app/chamados/views_cobrar.py:226 | Recebe o dicionário. |
| Idem | app/chamados/services/validacao.py:1253 | Recebe o dicionário. |
| `materializar_perguntas_validadas_da_disputa` | app/chamados/services/validacao.py:878 | Consome erros, reusos e desfechos. |
| Idem | app/chamados/services/fio.py:952 | Consome contadores e erros. |
| Idem | app/chamados/services/acoes_disputa.py:166 | Consome contadores e erros. |
| Idem | app/chamados/management/commands/backfill_fio_morto_e4b.py:235 | Descarta o retorno. |
| `_materializar_uma` | app/chamados/services/validacao.py:686 | Confere os carimbos do par e recolhe o mapa. |
| Idem | app/chamados/services/validacao.py:856 | Recolhe o mapa. |
| Idem | app/chamados/services/materializacao.py:1977 | Testa valor booleano e recolhe o mapa. |
| Idem | app/chamados/services/materializacao.py:2513 | Testa valor booleano e agrega o mapa. |
| Idem | app/chamados/services/passivo_validado.py:633 | Testa valor booleano. |

São 19 sítios de chamada. O reexport pelo módulo `models` também permanece disponível em app/chamados/models.py:5590.

Nenhum desses consumidores exige identidade com `True` ou `False`, desempacota diretamente o novo `Resultado(int)` ou o serializa. As comparações booleanas continuam funcionando. A casca tem deliberadamente dois tipos de retorno, definidos pelo retorno do callback injetado. app/chamados/services/acoes_disputa.py:34; app/chamados/services/materializacao.py:2128.

A correção da grade desempacota a tupla de **outra função**, `acao_corrigir_resposta`, cujo contrato permanece preservado. app/ponto/services/veredito_celula.py:305.

## 2. Correspondência entre desfecho e escrita

| Entrada | Resultado efetivo |
|---|---|
| Par do intervalo gravado pela irmã | O laço conserva o desfecho anteriormente recolhido e pula a pergunta já materializada. app/chamados/services/materializacao.py:2505 |
| Irmã puxada pela principal | O mapa da irmã é incorporado após o savepoint bem-sucedido. app/chamados/services/materializacao.py:1977,1993 |
| Savepoint desfeito | `_validar_o_par` descarta o resultado e os relatos locais. A recusa por competência recebe desfecho próprio. app/chamados/services/validacao.py:683 |
| Batida encontrada durante a corrida | O escritor devolve a existente sem a marca de criação. O materializador registra reaproveitamento. app/ponto/registro_batida.py:193; app/chamados/services/materializacao.py:1692,1735 |
| `data_hora` | Classifica criação ou reaproveitamento pela marca do escritor. Continua sujeito à aprovação pelo juiz do lastro. app/chamados/services/materializacao.py:1867,2213 |
| `escolha` | Pode resolver a pergunta sem criar batida. app/chamados/services/materializacao.py:1871 |
| `declara_falta` | Pode criar ausência pelo escritor próprio. Resposta sem correspondência no mapa resolve sem criar ausência. app/chamados/services/materializacao.py:1065 |
| Aceite de folga | Folga nova e folga existente retornam `resolvida_sem_batida`. A recusa anterior ou durante a escrita retorna `recusada`. app/chamados/services/validacao.py:543,577,595,625,642 |
| Competência aprovada | F6 recusa a criação administrativa. Para uma declaração de hora sem resolução terminal, a validação pode ser devolvida. app/ponto/registro_batida.py:205; app/chamados/services/validacao.py:296 |
| Competência entregue | K6 continua sendo consultado nas metades do intervalo, inclusive na reconferência posterior ao ato. app/chamados/services/validacao.py:815,859 |
| Espera do aval 163 | A espera antecipada recusa antes do carimbo. A espera tardia desfaz o plantio e preserva o motivo que sustenta a espera. app/chamados/services/validacao.py:796; app/chamados/services/materializacao.py:2191,2286 |
| Disputa fechada | O detalhe recusa. O fio admite a pergunta viva, reconferida sob trava, com `sem_reabrir=True`. A grade também transmite esse parâmetro. app/chamados/views.py:527; app/chamados/services/fio.py:871; app/ponto/services/veredito_celula.py:314 |

Nenhuma alteração nova no escritor de batidas ou no veto de competência aparece no delta fornecido. A integridade financeira efetiva da produção permanece [nao verificado].

**FILA F1 — A âncora reaproveitada ainda produz trilha de criação.** Uma âncora `data_hora` confirmada no instante de uma entrada já existente pode receber `batida_reaproveitada`, enquanto a ocorrência anexada ao chamado afirma que a batida foi criada. O produtor de âncoras existe em produção. app/chamados/services/disputa_emissao.py:1546; app/ponto/registro_batida.py:193; app/chamados/services/materializacao.py:1833,1867.

## 3. `sem_plantio`

O valor é o fallback quando a pergunta não aparece em nenhum mapa de desfechos e seu carimbo de materialização estava vazio na fotografia anterior à validação. app/chamados/services/validacao.py:822,881.

Pode surgir quando:

- Outro ato materializa a pergunta antes de ela ser selecionada pelo laço. app/chamados/services/materializacao.py:2392,2505.
- A pergunta deixa de ter validação vigente antes da reconferência do laço. app/chamados/services/materializacao.py:2510.
- O escopo do plantio muda, provocando a saída da iteração sem publicação de desfecho. Nesse caso há um erro associado. app/chamados/services/materializacao.py:2497.

**BLOQUEIA B1 — O fallback pode afirmar uma validação que já foi desfeita.**

Contraexemplo pelo código:

1. O detalhe valida uma pergunta de escolha. O primeiro `atomic` registra a validação, e o plantio da escolha fica para o laço posterior. app/chamados/services/validacao.py:824,852,878.
2. Entre os dois atos, a supervisão reabre o questionário. Uma pergunta respondida com `materializada_em=None` continua corrigível. A reabertura retira resposta e validação. app/chamados/views.py:1467; app/chamados/juizes.py:1698,1966; app/chamados/services/disputa_emissao.py:1832,1891.
3. O laço da primeira requisição já não seleciona a pergunta. O desfecho cai em `sem_plantio`. A releitura de `validada_em` ocorre, mas o resultado final pode continuar `ok=True`, com “Pergunta validada.” app/chamados/services/materializacao.py:2397; app/chamados/services/validacao.py:882,883,951.

A janela concorrente está demonstrada pela separação das transações. Sua ocorrência concreta em produção está [nao verificado].

## 4. Mudança da condição de recusa

Há uma regressão possível no outro sentido, incluída em B1.

Considere uma escolha respondida e uma irmã cuja competência aprovada impede o plantio. Entre a validação da escolha e o início do laço, outro ato da disputa materializa a escolha. O primeiro ato encontra somente a irmã recusada. Pela condição anterior, o carimbo final da escolha tornava falso o último termo da recusa. Pela nova condição, `sem_plantio` com erros verdadeiros devolve `nao_gravou`, podendo atribuir à escolha o erro da irmã. app/chamados/services/validacao.py:878–924; x_7_delta.patch.

Uma pergunta adicional ainda viva pode manter a disputa aberta durante essa sequência. app/chamados/models.py:2137.

O caminho inverso, com desfecho de sucesso preservado e carimbo posteriormente retirado, depende da intervenção concorrente efetivamente admissível naquele estado [nao verificado].

## 5. Mensagem de reuso

- A descoberta inicial de batida existente conserva a mensagem. A descoberta pelo dedup do escritor passa também a produzi-la. app/chamados/services/materializacao.py:1570,1735.
- A recusa pelo escritor, incluindo competência ou colisão, sai antes da mensagem. Para disputa administrativa, o escritor devolve `None` com o conflito. app/ponto/registro_batida.py:210,220; app/chamados/services/materializacao.py:1698–1734.
- Uma batida devolvida por chave exata pode estar retratada. A mensagem de reuso é inserida antes dessa verificação. app/ponto/registro_batida.py:200; app/chamados/services/materializacao.py:1735–1743.
- A reprovação posterior pelo juiz ou pelo carimbo desfaz a escrita, mas a lista Python de avisos não participa do rollback. app/chamados/services/materializacao.py:2213,2258,2277.

**FILA F2 — Reuso prematuro.** Uma batida reaproveitada posteriormente reprovada pode deixar uma mensagem afirmando que a pendência foi encerrada. O `finally` transfere o aviso para `reusos` mesmo quando `_materializou` é falso. Uma validação bem-sucedida de outra pergunta da disputa pode propagar esse aviso contraditório. app/chamados/services/materializacao.py:2275–2292; app/chamados/services/validacao.py:954.

O consumidor do prefixo `__REUSO__` é `_materializar_uma`. Os consumidores subsequentes recebem o texto sem o prefixo, pela lista `reusos`. app/chamados/services/materializacao.py:2277–2281.

## 6. Lote, inline e consumidores de tela

O lote continua contando pela validação composta efetivamente existente. O inline passou a contar pelo `ok` retornado. Ambos usam `desfecho` para identificar ausência de criação de batida. app/chamados/services/validacao.py:1260; app/chamados/views_cobrar.py:227.

**BLOQUEIA B2 — O inline conta uma validação efetiva como pendente.**

Uma âncora `data_hora` em competência aprovada pode conservar sua validação e receber `ok=False`, `desfecho='recusada'`. O inline seleciona perguntas vivas respondidas sem restringir o tipo a `hora`. Depois do ato, incrementa `pendentes` por diferença aritmética, embora a validação tenha ficado e o C6 retire a pergunta da fila de validação. app/chamados/services/disputa_emissao.py:1546; app/chamados/services/validacao.py:196,910,924; app/chamados/views_cobrar.py:174,227–234; app/chamados/juizes.py:1605.

**BLOQUEIA B3 — A interface inline perdeu o aviso da irmã recusada.**

O novo RED do inline exige simultaneamente uma validação bem-sucedida e a presença do aviso da irmã. O JSON satisfaz essa exigência. O JavaScript, ao receber `ok=True`, apresenta somente `validadas` e `pendentes`, descartando todos os avisos. Antes, o retorno `aviso` levava o leitor ao ramo que mostrava o motivo. A cura regrediu a testemunha visível nesse cenário. app/chamados/tests/test_validar_diz_o_desfecho.py:193; app/chamados/views_cobrar.py:227–234; app/templates/chamados/partials/_lista_chamados.html:156,167; x_7_delta.patch.

| Leitor do front | Campos efetivamente consumidos |
|---|---|
| Preview do lote | `validadas`, `recusados`, `nao_gravados`, incluindo motivo. app/templates/chamados/partials/_lote_preview.html:6–9 |
| Inline | `validadas`, `pendentes`, `avisos` apenas no ramo de falha. Não apresenta `nao_gravados`. app/templates/chamados/partials/_lista_chamados.html:150–168 |
| Copiloto | `validadas`, `recusados`. Recebe `nao_gravados` da API, sem apresentá-lo. app/chamados/views_cobrar.py:285; app/templates/core/_copiloto.html:254–256 |

**FILA F3 — O título mistura resultados distintos.** “Validadas sem gravar o ponto” é literalmente aplicável à ausência de batida nova naquele toque, mas reúne recusa, reaproveitamento e resolução legítima sem batida. A pergunta já materializada pode inclusive ter sido absorvida por ausência. app/templates/chamados/partials/_lote_preview.html:9; app/chamados/services/validacao.py:946–949; app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:575.

A premissa sobre escolha no lote precisa de ressalva. `classe_do_lote` exclui escolhas da classe A. Elas podem chegar ao `nao_gravados` do inline, mas não ao lote normal por essa classificação. app/chamados/services/validacao.py:1250,1365–1371.

## 7. Permissões de aplicar declaração pelo fio

| Guarda | Detalhe | Fio/modal |
|---|---|---|
| Gestor | `_is_gestor` | `_is_gestor` |
| Departamento dono | `pode_agir_chamado` | `pode_agir_chamado` |
| Identidade do chamado | PK de chamado local | PK e colaborador do fio |
| Disputa aberta | A aplicação de texto não exige | A aplicação de texto não exige |

Referências: app/chamados/views.py:389,443,511,693,903; app/chamados/services/fio.py:824–836; app/chamados/utils.py:68.

As duas portas chegam à mesma aplicação, que reconfere sob trava a proposta, o fato e o followup. app/chamados/services/acoes_disputa.py:57; app/chamados/services/declaracao_texto.py:680–701.

O detalhe possui adicionalmente `ticket_id_glpi__isnull=True`, ausente do fio. Um chamado GLPI de módulo elegível, com a proposta aceita, seria alcançável pelo fio e recusado pelo detalhe. A existência desse produtor específico está [nao verificado]. app/chamados/views.py:393; app/chamados/services/fio.py:830.

## 8. Escape, dados pessoais e deploy [nao verificado]

Os novos textos de template usam interpolação Django normal. O toast utiliza `textContent`. Não encontrei inserção HTML crua nos trechos alterados. app/templates/chamados/partials/_lote_preview.html:9; app/templates/chamados/partials/modal_fio.html:493; app/templates/core/_dialogo.html:37.

**FILA F4 — O motivo pode expor conteúdo cru e traduzir incorretamente a causa.** O catálogo preserva texto desconhecido integralmente. O materializador inclui conteúdo da exceção na lista de erros, e a nova apresentação do lote imprime o motivo. Uma exceção contendo dado pessoal poderia aparecer na tela. Ocorrência concreta com dado pessoal [nao verificado]. app/chamados/catalogo/recusa.py:95–105; app/chamados/services/materializacao.py:2270; app/templates/chamados/partials/_lote_preview.html:9.

A mesma regra de catálogo contém outro contraexemplo preciso. A recusa genérica de uma pergunta `hora` por reprovação do juiz contém `nao gerou batida`. O catálogo casa essa expressão com `NAO_GERA_BATIDA` e explica que a resposta escolhe posto. A grade e a aplicação de texto passam a receber essa tradução. app/chamados/services/materializacao.py:2220; app/chamados/catalogo/recusa.py:60; app/ponto/services/veredito_celula.py:317; app/chamados/services/declaracao_texto.py:750. A reprodução existente força a reprovação por dublê do juiz. app/chamados/tests/test_hx_materializa_depois_julga.py:28.

Compatibilidade durante o deploy: [nao verificado]

- Template novo com processo antigo pode exibir `falta validar:  (PK)`, pois o contexto antigo não contém `marco`. app/templates/chamados/partials/modal_fio.html:493; x_7_delta.patch.
- Processo novo com template antigo conserva a frase antiga e omite a apresentação detalhada do motivo do lote. x_7_delta.patch.
- Formulário novo do modal com processo antigo envia uma ação que cai em “Nada a fazer.” app/chamados/services/fio.py:1028; x_7_delta.patch.

A estratégia real de publicação simultânea dos arquivos está [nao verificado].

## 9. RED, mutantes, voltaB e h4

### Força dos testes adaptados [nao verificado]

- **voltaB:** mantém a prova de que a resposta composta chega à casca correta. O dublê ganhou o retorno exigido pelo inline. O teste nunca provava a escrita efetiva da batida. app/chamados/tests/test_e4c_f5_voltaB_sitios.py:176.
- **h4:** conserva a prova do horário corrigido, da validação composta, do ato de absorção e da trilha. A frase nova é compatível com a existência anterior do carimbo de absorção. app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:560–590.

**FILA F5 — Estados artificiais em dois componentes dos REDs.**

| Teste | Conferência do estado | [nao verificado]
|---|---|
| Hora grava / escolha aceita | Tipos e motivos admissíveis pelo catálogo. app/chamados/catalogo/perguntas.py:88; app/chamados/tests/test_validar_diz_o_desfecho.py:106 |
| Reuso da irmã | Produção admite disputa agregada e batida existente. O teste comprova também o vínculo da origem. app/chamados/services/disputa_emissao.py:580; app/chamados/tests/test_validar_diz_o_desfecho.py:124 |
| Lote / inline | O cenário de irmã validada e recusada é compatível com C7. Entretanto, a âncora do segundo cenário nasce artificialmente com data do fato e chamado de categoria `Ausencia`. A porta real exige `ancora_limbo` e cria conversa com a data da emissão. app/chamados/tests/test_validar_diz_o_desfecho.py:57,181; app/chamados/services/disputa_emissao.py:1483,1547; app/chamados/models.py:3443 |
| Competência / declaração | A recusa F6 e a devolução da validação são caminhos reais. app/ponto/registro_batida.py:205; app/chamados/services/validacao.py:296 |
| Modal aplica declaração | Há produtor de texto livre pelo app e produtor de chamado anterior ao repasse para a disputa. app/api/views.py:970; app/ponto/management/commands/detectar_ausencias.py:705,818 |
| Modal lista duas PKs | A terceira pergunta usa `sem_posto` como `escolha/Confirma`. O catálogo produz `posto_dropdown`, cuja resposta exige ID entre as opções. app/chamados/tests/test_validar_diz_o_desfecho.py:285; app/chamados/catalogo/perguntas.py:36; app/chamados/services/disputa_emissao.py:1626 |

Assim, a prova da âncora da classe A nas condições exatas da porta real e a prova do terceiro estado do último teste têm lacunas. [nao verificado]

O fechamento após o primeiro lote obedece ao C7 existente. Uma pergunta que conserva validação deixa de ser viva mesmo quando não materializada. A recusa de `responder_automaticamente` em disputa fechada também preexistia à O38. app/chamados/models.py:2137; app/chamados/juizes.py:1605; app/chamados/services/disputa_emissao.py:1929; x_7_delta.patch.

### Placar fornecido

| Mutante | Falha registrada | Avaliação |
|---|---|---|
| M1 | Hora/escolha e controle h4 | Coerente com regressão das frases. |
| M2 | Reuso da irmã | Coerente com apropriação indevida da mensagem. |
| M3 | Lote e inline | Coerente com contagem pelo tipo do aviso. |
| M4 | Competência/declaração | Coerente com tradução da recusa. |
| M5 | Modal aplica declaração | Coerente com regressão da porta. |
| M6 | Lista das duas PKs | Coerente com regressão do conteúdo apresentado. |
| M7 | Reuso e controle das três portas | Coerente com regressão de reuso. |
| M8 | Competência/declaração | Coerente com regressão dessa mensagem. |
| M9 | Modal aplica declaração | Coerente com regressão do formulário ou da porta. |

Fonte das falhas: x_4_placar.txt:3–11. Correspondência exata de cada mudança mutante com a asserção que falhou [nao verificado].

**FILA F6 — Certificação dos mutantes incompleta para conferência independente.** O mutante denominado M7 pelo construtor da dz2 restaura a exigência de disputa no template. Entretanto, no placar, M7 derruba os testes de reuso e M9 derruba o teste do modal. Os patches efetivamente executados e as mensagens de falha não foram fornecidos. x_2_construtor.md; x_4_placar.txt:9–11. [nao verificado]

O placar informa controle verde de 277 testes, RED com oito falhas e todos os nove mutantes mortos. A volta informa 20.989 testes, zero vermelhos, zero fora da catraca e Ruff verde. x_4_placar.txt:1–11; x_5_volta.txt:1. Execuções e causas exatas das falhas [nao verificado]. [nao verificado]

## 10. Juízes e desenho do retorno

- **Segundo juiz:** o mapa registra o resultado da execução do escritor existente, sem redefinir K6, F6, C6 ou C7. app/chamados/services/materializacao.py:1692,2213,2258.
- **Derivação paralela:** a distinção criação/reaproveitamento usa `criada_neste_toque`, emitida pelo chokepoint. app/ponto/registro_batida.py:226; app/chamados/services/materializacao.py:1692.
- **Dois significados:** `ok` a

[truncado em 20000 de 25117 caracteres]

## 20/12 11:46 · sessao f0c9c057fb28 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: tratar as respostas JSON de erro e preservar o retorno do lote | onde: app/templates/ponto/ausencias.html:314

## 1. Os bloqueios de x_8

**B1 — RESOLVIDO.** Refiz o contraexemplo do terceiro atestado da competência.

- Sem batida, o terceiro lançamento produz o alerta médico e uma linha de recusa do tipo `aviso`.
- Com batida apurável, produz o mesmo alerta médico, acrescenta o aviso de abono à tela e grava exatamente uma linha com o motivo anterior.
- O motivo é capturado antes de acrescentar o aviso de abono. O envelope respeita a lista explícita de recusas.

(`app/ponto/views.py:2605-2624`, `app/core/respostas.py:158-160`)

**B2 — RESOLVIDO no cenário definido pelo brief.** Refiz o contraexemplo do lote A, B, C.

1. A é aprovada e sua transação termina.
2. B é aprovada dentro do atomic, mas a consulta do aviso levanta `RuntimeError`. B sofre rollback.
3. C permanece pendente, pois a exceção interrompe o lote.
4. Recebendo HTTP 500 em HTML, o JavaScript entra no tratador de falha, apresenta o aviso de possível gravação parcial e solicita a recarga.

(`app/ponto/views.py:2385-2398`, `app/templates/ponto/ausencias.html:314-332`, `app/ponto/tests/test_aviso_abono_portas_f2.py:311-329`)

A ocorrência dessa exceção técnica em produção é [nao verificado].

## 2. As quatro combinações de `lancar_ausencia`

Para a tabela, S significa `Ausencia lancada para <nome>.`, A representa o conjunto dos alertas anteriores e B representa o texto informativo do abono.

| Alerta anterior | Aviso de abono | Main | Código novo | Linhas de recusa main → novo |
|---|---|---|---|---|
| Não | Não | Sucesso, S | Sucesso, S | 0 → 0 |
| Não | Sim | Sucesso, S | Sucesso, S + B | 0 → 0 |
| Sim | Não | Aviso, S + A | Aviso, S + A | 1 → 1, motivo S + A |
| Sim | Sim | Aviso, S + A | Aviso, S + A + B | 1 → 1, motivo S + A |

Comparação com a main pelo hunk fornecido de `app/ponto/views.py:2601` e código novo em `app/ponto/views.py:2616-2624`. A semântica das recusas está em `app/core/respostas.py:154-160`.

Mesmo quando existem dois alertas anteriores, a lista explícita contém uma única recusa, com os dois motivos concatenados, preservando o comportamento da main. (`app/ponto/views.py:2598-2624`)

Para os leitores das linhas:

- Porta, usuário, objeto, tipo e motivo têm a mesma origem. `colab` e `dia` continuam ausentes neste lançamento específico. (`app/core/recusa_critica.py:70-85`)
- O parser continua recebendo o mesmo formato. A contagem por usuário, porta e data local da linha permanece equivalente. (`app/core/recusa_critica.py:45-49`, `:108-123`)
- O consumidor específico do Resolver continua filtrando sua própria porta. (`app/core/recusa_critica.py:126-130`, `app/api/views_mensageria.py:1886`)

A igualdade dos registros efetivamente produzidos em produção é [nao verificado].

## 3. Respostas das três ações em lote

### Comportamento da tela

| Resultado do pedido | Aprovar | Rejeitar | Cancelar |
|---|---|---|---|
| HTTP 500 HTML | Toast de falha, recarga em 900 ms | Igual | Igual |
| HTTP 403 HTML | Toast de falha, recarga em 900 ms | Igual | Igual |
| HTTP 403 JSON da própria view | Toast de erro sem o texto da recusa, recarga | Igual | Recarga imediata, sem mensagem |
| Redirecionamento ao login com HTML | Toast de falha, tentativa de recarga | Igual | Igual |
| POST interrompido pela rede | Toast de falha, tentativa de recarga | Igual | Igual |
| JSON normal com `ok=false` | Toast de erro com `msg`, recarga | Igual | Recarga imediata, sem mensagem |
| JSON normal com `ok=true` | Toast de sucesso com `msg`, recarga | Igual | Recarga imediata |

Fontes: `app/ponto/views.py:2359-2487`, `app/templates/ponto/ausencias.html:284-345`, `app/templates/core/_dialogo.html:26-45`, `:245`.

A barra da tela possui botões de aprovação e cancelamento. O RED chama diretamente a função de rejeição, que existe nesse template. (`app/templates/ponto/ausencias.html:117-124`, `:336`, `app/ponto/tests/test_aviso_abono_portas_f2.py:550-552`)

### O que fica gravado

- **Aprovação:** cada item concluído permanece aprovado. Exceção dentro do atomic novo desfaz o item corrente. (`app/ponto/views.py:2385-2398`)
- **Rejeição:** cada item concluído permanece rejeitado, com o motivo acrescentado à descrição quando fornecido. A decisão é atômica por item. (`app/ponto/views.py:2427-2439`, `app/ponto/services/ausencia.py:1235-1282`)
- **Cancelamento:** cada item concluído fica rejeitado, preservando o documento, com descrição e carimbos da decisão. Uma exceção posterior ao término de `decidir` pode encontrar o item corrente já gravado. (`app/ponto/views.py:2461-2479`, `app/ponto/services/ausencia.py:1285-1328`)
- **403 produzido pelo gate de permissão, CSRF recusado ou autenticação interceptada antes da view:** nenhum item do pedido é decidido. (`app/ponto/views.py:2360-2364`, `:2415-2418`, `:2455-2457`, `app/core/views.py:1210-1219`, `app/config/settings/base.py:59-60`)
- **Falha de rede ou HTTP 500 genérico:** o código da tela desconhece quantos itens chegaram a ser processados. A mensagem de possível gravação parcial é adequada a essa incerteza. (`app/templates/ponto/ausencias.html:320-321`)

### B3 — BLOQUEIA — Respostas JSON de erro ficam sem comunicação utilizável

Há produtor real de um JSON que o tratador não sabe apresentar.

**Contraexemplo 1:** usuário com `ver_ausencias`, sem `editar_ausencias`, abre a lista, seleciona uma ausência e pede aprovação. A lista possui gate de visualização separado e oferece checkbox e botão de aprovação. (`app/ponto/views.py:2065-2070`, `:2185-2189`, `app/templates/ponto/ausencias.html:117-124`, `:151`)

A view devolve HTTP 403 com:

```json
{"ok": false, "erro": "Acesso negado."}
```

(`app/ponto/views.py:2360-2362`)

O middleware acrescenta `mensagem`, enquanto o tratador lê exclusivamente `msg`. O toast recebe `undefined` e o estado persistido também fica sem texto utilizável. Após a recarga, a condição `lote.msg` impede sua exibição. (`app/core/middleware.py:18-41`, `app/templates/ponto/ausencias.html:314-317`, `:212-216`)

A mesma resposta é produzida pelas portas de rejeição e cancelamento. As permissões podem ser alteradas pela porta administrativa real. (`app/ponto/views.py:2415-2418`, `:2455-2457`, `app/core/views_quadro.py:43-45`)

**Contraexemplo 2:** selecionar A e B para cancelamento, com A válida e B já rejeitada por outra operação. A é cancelada e o servidor devolve `ok=false`, `canceladas=1`, `falhas=1`. O texto explica a falha parcial, mas o JavaScript descarta a resposta inteira e recarrega silenciosamente. (`app/ponto/views.py:2460-2487`, `app/templates/ponto/ausencias.html:292`)

Os dois caminhos já apresentavam essa deficiência na main, conforme os hunks de `app/templates/ponto/ausencias.html:283` e `:313` em x_1. Classifico o conjunto como um bloqueio novo no laudo pelo critério de bug demonstrável com produtor em porta real. O brief específico de B2 cobre HTML e falha de rede. A ocorrência concreta dessas recusas em produção é [nao verificado].

### FILA 1 — O tratador de falha não cobre exceções do próprio tratador de sucesso

O segundo argumento de `.then(toastLoteERecarregar, falhaLoteERecarregar)` trata a rejeição da promessa anterior. Uma exceção levantada dentro de `toastLoteERecarregar` produz outra promessa rejeitada, sem tratamento posterior. (`app/templates/ponto/ausencias.html:314-332`, `:345`)

**Contraexemplo:** receber JSON válido contendo `null`. A leitura de `d.msg` levanta antes do agendamento da recarga. Uma exceção de `history.replaceState` também interromperia o caminho antes de `setTimeout`. As três views normais devolvem objetos JSON, de modo que produtor real de `null` ou ocorrência da exceção do navegador em produção é [nao verificado]. (`app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314-317`)

### FILA 2 — A mensagem genérica pressupõe que o GET seguinte será utilizável

**Contraexemplo:** uma sessão de staff é invalidada por outro login. O POST pode receber HTML de login ou uma recusa CSRF. O toast genérico aparece, mas a recarga da lista pode levar ao dashboard e depois ao login. Nesse caso, o lote foi barrado antes de decidir qualquer item e a lista ainda não está disponível para conferência. (`app/core/signals.py:46-53`, `app/ponto/views.py:2185-2189`, `app/core/views.py:137-138`, `:1210-1219`, `app/templates/ponto/ausencias.html:320-321`)

Com a rede inteiramente indisponível, o service worker tenta a navegação pela rede e recorre ao cache ou a um erro de rede. Portanto, chamar `location.reload()` não garante uma lista atualizada. (`app/static/sw.js:28-49`)

O texto genérico atende ao D2 do brief, mas sua instrução de conferir a lista depende de autenticação e conectividade. A apresentação efetiva nesses cenários é [nao verificado].

## 4. Recarga e histórico

No caminho normal de aprovação, rejeição e falha tratada:

1. O toast imediato é apresentado.
2. `history.replaceState` grava `ausenciaLote` na entrada corrente.
3. O GET posterior carrega o template.
4. O `DOMContentLoaded` apaga a chave antes de apresentar o toast recuperado.

Assim, há duas apresentações durante o fluxo completo, uma imediata e uma após a recarga. A apresentação recuperada acontece uma vez por estado consumido. (`app/templates/ponto/ausencias.html:204-216`, `:314-321`)

O estado `ausenciaEditada` é consumido separadamente, e o deep-link `_abrir_volta` continua sendo interpretado. (`app/templates/ponto/ausencias.html:205-221`)

`replaceState` opera na entrada corrente do histórico. Depois do consumo, voltar a uma entrada já processada não encontra `ausenciaLote` para reapresentar. Para documentos restaurados pelo BFCache, existe ainda o `pageshow` que solicita nova recarga. (`app/templates/ponto/ausencias.html:214-216`, `app/static/pwa.js:431`, `app/templates/base.html:20`)

O smoke testa a chave consumida e a recarga. Ele desabilita `pwa.js` e não executa uma navegação de ida e volta pelo histórico. Restauração efetiva pelo navegador, inclusive após redirecionamento ao login, [nao verificado]. (`app/ponto/tests/test_aviso_abono_portas_f2.py:468-487`, `:551-569`)

## 5. Escritores, origens e leitores

### Dados persistidos

| Campo ou valor | Escritor ou origem | Leitores relevantes |
|---|---|---|
| `status` | `criar_ausencia` e `mudar_estado` | Gate, decisões, aviso. `app/ponto/services/ausencia.py:627-631`, `:1158-1177`, `:262` |
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Criação, edição e derivação do modelo | Cobertura, aviso, folha e auditoria. `app/ponto/services/ausencia.py:627`, `:803-824`, `:275`, `app/ponto/models.py:883-929` |
| `efeito`, `fim`, `medico` | Cadastro de `TipoAusencia` | Catálogo vigente, aviso e alerta médico. `app/ponto/views_tipos_ausencia.py:72-86`, `app/ponto/services/ausencia.py:1987`, `:268`, `app/ponto/models.py:855`, `app/ponto/services/alertas_ausencia.py:48` |
| `colaborador`, `colaborador_id`, `nome` | Criação da ausência e cadastro do colaborador | Consulta de batidas, agrupamento por colaborador, texto. `app/ponto/services/ausencia.py:627`, `:276`, `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2390`, `:2409` |
| `timestamp`, `tipo`, `aprovada`, `retratada_em` da batida | `registrar_batida`, triagem e retratação | Universo apurável e pareamento. `app/ponto/registro_batida.py:221`, `:398`, `app/ponto/services/triagem_batida.py:725`, `app/ponto/turnos.py:2992-3025` |
| `data_turno` | Geometria do turno | `batidas_do_dia_turno`. `app/ponto/turnos.py:330`, `:1177`, `:3436` |
| `situacao` | Porta de cadastro do colaborador | Lançamento INSS. `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2579`, `:2601` |
| `documento`, `documento_referencia` | Criação, anexação, reabertura e vínculo legado | Gate, limpeza e grupo de irmãos. `app/ponto/services/ausencia.py:635`, `:1190`, `:1525`, `:921`, `app/ponto/views.py:2589`, `:2797-2800` |
| `hora_ini`, `hora_fim`, `aprovado_por`, `aprovada_em`, `descricao` | `decidir` e `_decidir_no_ato` | Período aprovado, trilha, fechamento. `app/ponto/services/ausencia.py:1278-1328` |
| `_antes_do_ato` | Escritor edita ou cancela | Auditoria da view. `app/ponto/services/ausencia.py:803`, `:1272`, `app/ponto/views.py:2476`, `:3015` |

### Valores transitórios

| Valor | Produtor | Consumidor |
|---|---|---|
| `ids`, `motivo` | Seleção da tela e pergunta de rejeição | Views dos lotes. `app/templates/ponto/ausencias.html:310-345`, `app/ponto/views.py:2366`, `:2421-2422`, `:2459` |
| `ok`, contadores, `msg` | Views dos lotes | Tratadores JavaScript. `app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314` |
| `_avisos`, `_recusas`, `tipo` | Lançamento | Envelope e logger. `app/ponto/views.py:2616-2624`, `app/core/respostas.py:158-160` |
| `datas_aviso_abono` | Serviço do veredito | Agregação da view. `app/ponto/services/veredito_celula.py:540-546`, `app/ponto/views.py:3615`, `:3643` |
| `ausenciaLote` | Tratador JavaScript | Consumidor no DOMContentLoaded. `app/templates/ponto/ausencias.html:316`, `:212-216` |

Todos os retornos antecipados do serviço do Resolver sem a chave nova possuem `ok=False`. A view acessa a chave dentro do ramo de sucesso. O outro consumidor localizado, `_escrever_falta`, lê `ok` e `erros`. (`app/ponto/services/veredito_celula.py:364`, `:376`, `:383`, `:403`, `:409`, `:470`, `:480`, `:505`, `:515`, `:523`, `:545`, `app/ponto/views.py:3613-3615`, `app/ponto/services/declarar_dia.py:213-218`)

### Significado de dia

Existem três eixos distintos, preservados no código.

- **Aviso de abono:** dia da jornada. Entrada em D às 19h e saída em D+1 às 07h identificam o mesmo turno de D. (`app/ponto/services/ausencia.py:275-276`, `app/ponto/turnos.py:3416-3444`, `app/ponto/tests/test_aviso_abono_portas_f2.py:163-174`)
- **Alerta médico:** datas da cobertura da ausência dentro da competência da empresa. (`app/ponto/services/alertas_ausencia.py:36-54`, `app/ponto/janelas.py:72-75`)
- **Contador de recusas:** data local da linha de log, representando o dia da tentativa. (`app/core/recusa_critica.py:108-123`)

Não identifiquei troca desses significados pela fatia.

## 6. REDs e mutantes

### Estados montados pelos REDs

| RED em `app/ponto/tests/test_aviso_abono_portas_f2.py` | Conferência do produtor |
|---|---|
| `:116` — pendentes, retratadas e reabertura | Batida pendente tem produtor real na triagem. A fixture de retratação possui a limitação já registrada na FILA 3 de x_8. `app/ponto/services/triagem_batida.py:725`, `app/ponto/registro_batida.py:398` |
| `:138` — coexistência médico/abono | O terceiro atestado aprovado pode nascer pelo lançamento administrativo. `app/ponto/views.py:2562-2569` |
| `:163` — turno noturno | O escritor recebe os timestamps de entrada e saída, e o juiz os atribui ao turno. `app/ponto/registro_batida.py:221`, `app/ponto/turnos.py:3416` |
| `:176` — fim aberto ou fechado | A duração do tipo é configurável pela porta real do cadastro. `app/ponto/views_tipos_ausencia.py:72-86` |
| `:196` — rollback com anexo | POST real de lançamento. O mock injeta falha após a persistência inicial. `app/ponto/views.py:2562-2589` |
| `:219`, `:239` — irmãos e rollback | Porta real de aprovação com grupo legado montado por ORM, limitação registrada na FILA 3 de x_8. `app/ponto/views.py:2797-2814` |
| `:261`, `:311` — lote e rollback corrente | POST real com pendências artificiais, abrangidas pela FILA 3 de x_8. `app/ponto/services/ausencia.py:1096-1104` |
| `:338`, `:354`, `:364` — edição | Porta real modifica tipo, período e minutos, e inclui trilha no atomic. `app/ponto/views.py:3004-3022` |
| `:389`, `:399` — período parcial | Ausência aprovada por minutos tem produtor administrativo. `app/ponto/views.py:2562-2569`, `:2860-2865` |
| `:430`, `:443` — Resolver | O cenário usa células que o gerador pode produzir, POST real, deduplicação e recusa pela porta de ausências. `app/ponto/portas/celula.py:1468`, `app/ponto/views.py:3610-3618`, `app/ponto/services/veredito_celula.py:506-515` |
| `:475` — sobrevivência do toast | GET e POST reais do cliente Django. O Chromium recebe a resposta do POST por interceptação. `app/ponto/tests/test_aviso_abono_portas_f2.py:475-487`, `:547` |
| `:489`, `:492` — HTTP 500 e rede | HTML 500 fabricado e POST efetivamente recusado pela interceptação Chromium. O GET posterior é servido com HTML fornecido pelo teste. `app/ponto/tests/test_aviso_abono_portas_f2.py:541-546`, `:575-579`, `app/core/tests/smoke_feriado_chromium.js:181-203` |

O teste de composição adicional simula o resultado do juiz e verifica a união das datas e a ausência de recusas. Sua finalidade é testar a composição do retorno. (`app/ponto/tests/test_resolver_passa_na_frente.py:548-560`)

Os REDs novos de navegador provam a recuperação diante de falha do POST, com GET posterior disponível. Falha simultânea do POST e do GET, sessão expirada, 403 JSON e restauração pelo histórico são [nao verificado].

### Mordida dos mutantes de g3

Avaliei os patches fornecidos em x_2 contra as asserções e os resultados de x_4.

| Mutante | Motivo da morte esperado pela leitura | Placar |
|---|---|---|
| M1 | Com batida, muda o tipo para sucesso e viola `self.toast(..., tipo='aviso')`. A recusa explícita ainda existe nesse mutante. `app/ponto/tests/test_aviso_abono_portas_f2.py:151` | 1 falha, `x_4_placar.txt:3` |
| M2 | O motivo vazio recai no `msg` completo, contaminando a linha com B. A comparação exata do logger detecta. `app/core/respostas.py:159`, `app/ponto/tests/test_aviso_abono_portas_f2.py:156-160` | 1 falha, `x_4_placar.txt:4` |
| M3 | Abono isolado cria recusa explícita indevida. O mock exige zero chamadas. `app/ponto/tests/test_aviso_abono_portas_f2.py:124-127` | 1 falha, `x_4_placar.txt:5` |
| M4 | Retira a recuperação de aprovação. Os dois cenários perdem toast e recarga. `app/ponto/tests/test_aviso_abono_portas_f2.py:495-508` | 2 falhas, `x_4_placar.txt:6` |
| M5 | Mesmo defeito na rejeição. `app/ponto/tests/test_aviso_abono_portas_f2.py:498-508` | 2 falhas, `x_4_placar.txt:7` |
| M6 | Mesmo defeito no cancelamento. `app/ponto/tests/test_aviso_abono_portas_f2.py:498-508` | 2 falhas, `x_4_placar.txt:8` |
| M7 | Preserva apenas o toast imediato. Falha a exigência do documento recarregado nas três ações e nos dois cenários. `app/ponto/tests/test_aviso_abono_portas_f2.py:502-508` | 6 falhas, `x_4_placar.txt:9` |

As quantidades e nomes das falhas correspondem às mordidas esperadas. A asserção ou erro exato atingido em cada execução é [nao verificado], pois o placar não contém tracebacks.

O controle registra 61 testes verdes. O RED registra sete falhas nos cenários médico e de navegador. (`x_4_placar.txt:1-2`) [nao verificado]

## 7. Classes de reprovação anteriores

| Classe | Resultado |
|---|---|
| Segundo juiz | O diff chama o juiz existente de abono com batidas, que consulta o catálogo e a geometria de turno. `app/ponto/services/ausencia.py:260-276` |
| Segundo escritor | As decisões continuam passando por `decidir` e `mudar_estado`. A edição continua passando por `editar_ausencia_registro`. `app/ponto/views.py:86-90`, `:3004`, `app/ponto/services/ausencia.py:1132`, `:1236` |
| Relógio fora da borda | O teto de ausência aberta continua dependente de `timezone.localdate()` no juiz existente. Um lote atravessando a meia-noite pode consultar tetos distintos. Consequência concreta em produção [nao verificado]. `app/ponto/services/ausencia.py:273` |
| Derivação paralela | A view agrega as datas já decididas pelo juiz. O conjunto do Resolver e o agrupamento por colaborador do lote não refazem o julgamento. `app/ponto/views.py:2388-2394`, `:3615`, `:3643` |
| Selo sem mordida | Os sete mutantes apresentam resultado diferencial compatível. Permanecem as limitações de fixtures e a falta de traceback descritas acima. `x_4_placar.txt:3-9` |
| Ordem de trava | Os atomics novos envolvem as portas anteriores. `_abrir_ato` conserva a aquisição dos donos e a releitura da ausência sob

[truncado em 20000 de 21633 caracteres]

_5618 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
