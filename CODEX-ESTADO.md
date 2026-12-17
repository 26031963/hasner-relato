# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 02:03** · publicado em **17/12/2026 02:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 02:03 · sessao 1d2b8dfe82c1 · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir a recusa de fora | onde: bin/deploy.sh:1

A única tentativa de acréscimo retornou código 0 para `bin/deploy.sh:1`. A recusa externa do wrapper está [nao verificado].

## 17/12 02:02 · sessao 9543643614f3 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: retirar o veto permanente em bloco e conferir os gatilhos do pouso | onde: app/ponto/services/fechamento.py:1373

## 1. Lei vigente

**Fato novo na 11 ou 12, fora da guarda, segue o recálculo comum pela regra da competência, inclusive no 12x36 elegível entregue ou pago. O “Proibido” de 13/12 alcança o pouso da PAR.** A candidata estende a recusa à rotina porque testa `passagem_he and competencia_entregue_ou_paga(...)` antes da escrita, sem distinguir a origem da chamada. O marco é um `ou` entre TXT vigente e holerite de lote publicado. Pagamento manual sem prova no sistema é outra situação. `app/docs/LEIS.md:147,160–161` · `x_4_contrato_v6.md:12` · `app/ponto/services/fechamento.py:1346–1383,2146–2174,2192–2194` · `app/folha/export.py:684–707`

| Fonte | Literal que decide o alcance |
|---|---|
| **LEIS**, 07/10, 02/11 e 25/11 | “REVOGA a recusa de recalculo em competencia exportada, a guarda de regeneracao em exportada **como TRAVA**” e, à pergunta sobre chamado em competência que o Domínio já pagou, “**pode**”. A L-124 escreve “o passado fica FOTO ate fato novo” e “fato novo rejulga normal em qualquer competencia”. A especialização de 25/11 escreve “Fora dela, exportada recalcula pelo caminho generico”. `app/docs/LEIS.md:147,160–161` |
| **CORTES**, 03/12 | No ato específico de RAMO2, “comp 11 ja paga recalcula pela L-113, sem TXT de reposicao”. O corte permanente do espelho diz “mudou o calculo, o numero muda; precisou, regenera”. Esse ato tinha seu próprio alcance. `app/docs/CORTES.md:666,671` |
| **PROMPTS**, 25/11, 11/12 e 12/12 | “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. Depois, “toda outra com TXT vigente (10 inclusive) recalcula pelo caminho generico”. O primeiro aval de HE dizia “so competencia aberta (11 em diante)”. Foi substituído, e o aval vigente da HE diz “versao nova em REGRA_VERSOES com horizonte 2026-11”. A versão escolhe a conta aplicável. `app/docs/PROMPTS.md:2967,3714,3836–3841` |
| **Skill de dinheiro** | “exportada SEM linha recalcula pela L-113” e “correcao provada entra em qualquer competencia”. A skill conserva o TXT anterior, a trilha e o DIFF prévio no ato de frota que exige DIFF. `​.claude/skills/dinheiro-e-exportacao/SKILL.md:30–44` |
| **BACKLOG** | “a porta do TXT confere o que emite pela lavra pousada da PAR”. A obra do pagamento registra “Juiz unico `competencia_ja_paga`” e “meia migracao nao pousa”. São registros de escopo e dependências, sem autorização ali para antecipar um veto permanente da PAR. `app/docs/BACKLOG.md:2524,3323` |
| **Aval PAR-REDUZ**, 13/12 | “Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”. O adendo restringe a entrega ao 12x36 atual desde 11 e diz “O resto do PAR-REDUZ-1312-1945 vale como esta”. O aval da Pauta 09 reforça “Proibido: tocar o gravado da 09”. `x_6_avais_par_reduz.txt:1–7` |
| **Contrato v6 conferido** | “O pouso da PAR preserva mensal, `DiaPago` diário e ajuste, ata e retrato de toda competência exportada **ou** paga, inclusive desde 2026-11.” Na mesma cláusula, “Fato novo fora deste pouso segue a regra da competência e a guarda aplicável.” `x_4_contrato_v6.md:12` | [nao verificado]
| **Aval integrador**, 16/12 | “REDUZIR, sem v7” e “Fica obrigatoria a garantia transacional de que a decisao usada na apuracao continua valida no momento da lavra”. O veto nomeado no núcleo é o “bloqueio do export sem resultado certificado”. `x_5_aval_integrador_v2.txt:1` |

A leitura contrária mais forte toma o “Proibido” como ordem posterior e especial para os quatro gravados, inclusive desde a 11, aplicável sempre que a PAR calcula. O texto de 13/12, isolado, comporta essa leitura. Ela perde pelo objeto do aval e pela cláusula expressa do v6 sobre fato novo fora do pouso. O integrador posterior manda cortar a expansão transversal. O x_1 resume a distinção como “a regravação causada pela PAR”. O x_3 registra “Aval específico para o veto mais amplo [nao verificado]”. O x_7 mostra a implementação mais ampla, com `raise RegenRecusada('competência entregue ou paga')` antes de escrever célula. Esse hunk evidencia o comportamento da candidata. `x_6_avais_par_reduz.txt:1–6` · `x_4_contrato_v6.md:12` · `x_5_aval_integrador_v2.txt:1` · x_1 §2 · x_3 «Entrega e pagamento» · `app/ponto/portas/regen_exportada.py:268–285`

## 2. Lacuna e custo

**A regra escrita responde.** A lacuna é de prova operacional do pouso. O dado raspado relata zero delta de HE na comparação por par × por jornada em 16 dias da 11 e sete da 12. Isso deixa [nao verificado] o impacto integral por pessoa e rubrica, a situação de entrega ou pagamento de cada empresa e o estado dos gatilhos automáticos. `app/docs/LEIS.md:147,160–161` · `x_4_contrato_v6.md:12` · x_4 §7 · [nao verificado]

- **A recusa fica na rotina.** Preserva a foto mesmo diante de fato novo. O custo é impedir a correção ordinária e carregar juntos o veto, os escritores dos marcos e as portas que escrevem antes de chegar ao mensal. É a leitura contrária acima. `app/ponto/services/fechamento.py:1346–1383` · `app/ponto/portas/regen_exportada.py:268–299` · `app/holerite/management/commands/processar_lote_holerite.py:128–156`
- **A recusa sai da rotina.** Voltam a correção pela L-113 e a reemissão ordinária certificada. Permanece a obrigação de preservar o acervo no pouso. O custo é conferir os caminhos indiretos pelo Cartório e pela revogação de HE, além de manter a trava que torna a decisão válida até a lavra. `app/docs/LEIS.md:147,160–161` · `x_4_contrato_v6.md:12` · `app/ponto/portas/celula.py:1114–1134` · `app/ponto/portas/he.py:559–567` · `app/ponto/services/fechamento.py:1376–1399`

## 3. Corte da volta 21, por sítio

**Nas duas opções**, ficam a guarda histórica da 09 com K6, a trilha da L-113, a lavra de mensal e `DiaPago` pelo mesmo resultado e no mesmo ato, e a distinção entre consulta vazia e indisponível. A decisão de HE precisa ser relida sob **Colaborador**, a mesma linha que a porta da decisão toma antes de consultar, criar ou alterar `DecisaoHE`. Se a foto mudou, reapurar ou recusar antes da escrita. A prova concorrente precisa cobrir mudança confirmada antes da releitura e mudança que espera o commit da lavra. O intercalamento da volta 15 é por substituição de função. Execução com duas conexões [nao verificado]. `app/ponto/services/fechamento.py:39–52,965–988,1343–1399,1706–1756` · `app/ponto/portas/he.py:151–172,219–233` · `app/ponto/motor_calculo_v2.py:1693–1728` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `x_5_aval_integrador_v2.txt:1`

| Sítio | Se a recusa fica na rotina | Se a recusa sai da rotina |
|---|---|---|
| **Mensal, botão, lote, evento e backfill do fechamento** | Manter o veto antes da primeira escrita. A ordem é **Empresa → releitura do marco → Colaborador → releitura da empresa e da decisão → mensal/diária**. A consulta antecipada serve à resposta, e a releitura sob trava fecha a corrida. Cobrir também `somente_leitura=True` com `lavrar_dias_pagos=True`, que escreve diária. As entradas que já seguram Colaborador precisam respeitar a ordem no ponto de entrada ou na fronteira de commit. | Saem os vetos de marco da fatia em `:1353` e `:1373` e a infraestrutura exclusiva deles. Ficam a guarda, a trilha, a releitura da decisão sob Colaborador e a coordenação com a emissão onde ela depende da mesma foto. Podem voltar à base a reforma geral de travas e a resposta nova da aprovação individual, preservando o `ValueError`, os campos do carimbo e a reversão histórica. `app/ponto/services/fechamento.py:789–806,948,1343–1399,1892–1938,1964–2020,2509–2628` · `app/folha/tests/test_porta_folha.py:58–65` |
| **REGEN de célula e seu chamador** | Manter a verificação sob Empresa **antes da primeira célula**, inclusive no ato externo de plantio → REGEN → Pauta. Reler o dono sob trava. Célula, mensal, diária/ajuste, retrato da diária e trilha precisam concluir juntos. A candidata ignora o retorno do fechamento e o do retrato. Uma recusa tardia, apuração indisponível ou falha de lavra precisa desfazer o ato; a checagem inicial cobre somente parte disso. | Pode voltar o ramo ordinário da REGEN, retirando o veto novo antes da célula junto com os vetos downstream. Ficam o `atomic`, a guarda histórica e as portas nominais da 09, o motivo, o hash e a trilha. Continua necessário propagar falha ou recusa efetiva ao ato que já escreveu célula. Conferir também a regeneração que emite pedido durável, para preservar o tratamento do pedido concluído e da falha reprocessável. `app/ponto/portas/regen_exportada.py:111–177,268–322` · `app/chamados/services/passivo_validado.py:426–442,517–545` · `app/ponto/portas/celula.py:404–409` · `app/chamados/reconciliador.py:1635–1661` |
| **Holerite em lote e avulso** | Ficam juntos o protocolo do lote **Empresas em ordem → Colaboradores do fallback → Lote**, releitura com retentativa, e o protocolo do avulso que protege a última prova. Há dois outros acessos ao mesmo predicado: o backfill de `empresa_folha_id` e a transferência que muda `colaborador.empresa` quando o documento usa o cadastro como fallback. A garantia exige serializá-los também quando puderem mudar a resposta do marco. O lote e o avulso de x_7, sozinhos, deixam esses caminhos de fora. | Os hunks de x_7 exclusivos do veto por pagamento podem voltar à base e seguir `COMPETENCIA-PAGA-UM-JUIZ`. Preservar a proteção legada da ciência e os leitores de pagamento usados por outras portas, inclusive a guarda de célula por pessoa. A prova de pagamento da candidata depende de carimbo **do lote**, distinto da data do avulso. `app/holerite/management/commands/processar_lote_holerite.py:124–156` · `app/holerite/views.py:1167–1228` · `app/holerite/management/commands/backfill_empresa_folha.py:42–60` · `app/colaboradores/views.py:1449–1483` · `app/colaboradores/services/colaborador.py:152–162` · `app/ponto/services/fechamento.py:2146–2152` · `app/folha/export.py:725–755` · `app/docs/BACKLOG.md:2524` |
| **`he.py` e `he_pendente_lavrado.py`** | A revogação que chama a lavra no mesmo `atomic` precisa decidir o veto antes de `_marcar_revogada`, com Empresa antes de Colaborador. Hoje, o teste de marco em `he.py` depende de a trava de Empresa já estar registrada, e o evento síncrono aceita certos retornos sem lavra. Fechar esses casos antes de cortar: decisão que promete relavra e encontra veto ou falha precisa terminar inteira. O `_publicar_lote` chega **depois** da revisão das recusas. Se o veto também abrange a foto da Gestão, manter a coordenação do lote e da relavra parcial enquanto existirem, com a mesma ordem e sem inverter as travas. | Retirar o veto PAR da revogação e o acoplamento adicional ao retrato. Ficam Colaborador → `DecisaoHE`, a proteção legada da recusa automática, o leitor mínimo da medida/indisponibilidade e a relavra canônica da revogação que produz efeito. A simulação, a publicação em lote e a atualização parcial adicionais podem seguir juntas para Gestão de HE/O273. Preservar no pouso o controle da revogação automática descrito abaixo. `app/ponto/portas/he.py:151–172,219–255,376–416,518–568` · `app/ponto/services/fechamento.py:2526–2537` · `app/ponto/services/he_pendente_lavrado.py:76–97,190–248,281–328` · `app/docs/BACKLOG.md:1752` |
| **`dia_pago.py` e backfill de furo** | A diária chamada pelo mensal herda a decisão daquele ato. As portas avulsas que continuam cobertas precisam pegar a trava antes de ler a foto que vão escrever, conferir marco/eligibilidade e manter a trava até gravar, inclusive ajuste. A checagem tardia do retrato protege do marco, mas chega depois de ler mensal e diárias. O backfill que carimba `furo_apurado` precisa viajar com sua guarda seletiva e reversão enquanto a recusa abranger a linha diária. | Saem o veto avulso do acervo e o bypass introduzido para o mensal; fica o mesmo resultado para mensal e diária/ajuste, no mesmo `atomic`. Ficam K6 e trilha de `retratar_exportada`, cópia do ajuste e a produção normal de furo. O comando e o serviço de backfill podem voltar juntos à base, com seu contrato de retorno e reversão. `app/ponto/services/dia_pago.py:164–187,403–422,504–531,565–609,703–763` · `app/ponto/services/fechamento.py:1706–1756` · `app/ponto/management/commands/apurar_furo_da_exportada.py:103–133` · `app/docs/BACKLOG.md:2692` |
| **Cartório e `RetratoFolha`** | Se a leitura permanente se estende aos quatro gravados, a candidata ainda deixa passar ata com fato novo ou primeira lavra, e o cron do retrato protege linhas elegíveis, podendo atualizar as demais. Manter a proteção necessária ao escopo escolhido antes da escrita, na ordem Empresa → Colaborador onde houver disputa. | Voltam à base a expansão de ata/célula, adiamentos e o retrato seletivo do cron, condicionados à preservação da foto no pouso. Ficam a versão de HE separada da impressão da ata, a lavra ordinária por fato novo e as guardas próprias da célula e da ponta sem par. A proteção contra relavra automática induzida pelo pouso precisa sobreviver ao corte. `app/ponto/services/cartorio.py:159–170,288–320,1316–1349,1679–1716,2474–2510` · `app/folha/management/commands/lavrar_retrato_folha.py:68–96` |
| **TXT — POST, registro e regerador** | Enquanto houver veto de emissão por marco, a checagem rápida e a checagem final precisam concordar sob a trava compartilhada. Lote de holerite e substituição avulsa continuam dependências desse veto. | Saem juntos os três vetos por marco da PAR. Ficam o portão mínimo nas três entradas, o transporte certificado, a verificação final antes do registro, o rollback da autoaprovação diante de recusa tardia e a substituição com `invalidar(substituida_por=...)`, preservando bytes e hash. O arquivo novo efetivo só sai depois do commit. Comparação ampliada, avisos e recuperação podem seguir para suas fatias quando a emissão restante ainda provar que o conteúdo veio da lavra certificada. `app/folha/views.py:132–143,194–219,245–310` · `app/folha/porta_export.py:1629–1652` · `app/folha/models.py:147–197` · `app/folha/management/commands/regerar_txt_dominio.py:123–138,174–226` · `app/docs/BACKLOG.md:3323` |

O x_7 fornece os hunks dos arquivos que saem. A comparação integral com `9dc391ff3`, a lista de hunks fora do patch e a prova executada de atomicidade ficam [nao verificado].

## 4. O que pode regravar a 11 no pouso sem batida, cadastro ou decisão humana nova [nao verificado]

**A troca do código não dispara um recálculo geral da 11 pelo deploy visível.** O script migra quando aplicável, recarrega e prova rotas. O recálculo por competência é manual. Há dois caminhos automáticos indiretos que impedem concluir “zero relavra” só pela ausência de um cron chamado `recalcular_fechamento`. `bin/deploy.sh:289–313` · `app/config/crons.py:1234–1244`

| Rotina | Alcance e impedimento já existente |
|---|---|
| **`processar_cartorio --apply`** | Varre células passadas. Se mudar **ata ou veredito**, `carimbar` passa a alteração a `salvar_e_emitir`, que pode agendar mensal e diária. Uma mudança só no carimbo fica fora desse gatilho. A impressão em dia pula a lavra ordinária, a versão 6 de HE fica fora dessa impressão, e a candidata ainda pula ata elegível já julgada, entregue ou paga, sem fato novo. Esse último anteparo é condicional: a primeira lavra fica fora dele. Se a troca alterar ata/veredito por outro insumo da impressão ou por uma primeira lavra, existe caminho para escrita. Ocorrência na 11 [nao verificado]. `app/config/crons.py:671` · `app/ponto/management/commands/processar_cartorio.py:46–73` · `app/ponto/services/cartorio.py:159–170,314–319,1316–1335,1689–1716,2260–2263` · `app/ponto/portas/celula.py:1073,1114–1134,1374–1395` |
| **`lavrar_he_pendente --apply`** | É o outro caminho que pode chegar aos gravados. Mede a ponta pelo espelho e, se a nova medida fizer uma **recusa vigente do sistema** passar do limite, pode revogá-la e relavrar no mesmo ato. O cron escolhe a atual e inclui a anterior enquanto o K6 disser que não foi entregue. Assim, a 11 entregue fica fora quando é a anterior; a 11 paga sem TXT ainda pode entrar. A candidata barra a revogação elegível por marco em `he.py` sob a trava indicada. O veto do retrato em `_publicar_lote` vem depois. Janela efetiva, recusas candidatas e cruzamento de limite na 11 [nao verificado]. `app/config/crons.py:1691–1706` · `app/ponto/management/commands/lavrar_he_pendente.py:31–40` · `app/ponto/services/he_pendente_lavrado.py:58–97,156–175,190–238,348–364` · `app/ponto/portas/he.py:520–567` |
| **Eventos e gerador de células** | Batida, célula e decisão acionam as competências do ato. O gerador agenda pelas datas efetivamente tocadas, como célula criada ou DNA nulo preenchido. O consumidor a cada minuto também pode terminar um pedido de REGEN já pendente. Esses caminhos exigem escrita de célula, fato ou pedido existente. Estoque e execução na 11 [nao verificado]. `app/config/crons.py:429,467` · `app/ponto/registro_batida.py:254–263` · `app/ponto/portas/celula.py:975–985,1036–1066` · `app/chamados/reconciliador.py:1591–1592,1635–1661` · `app/ponto/services/fechamento.py:2544–2582` |
| **Pauta, retrato de folha, vigias e ensaios** | `pre_fechamento --apply` escreve Pauta. `lavrar_retrato_folha --apply` grava `RetratoFolha`. O vigia de projeções conta. `plano_b_no_dinheiro` reverte o ensaio. `simular_folha --recalcular` escreve somente em banco de ensaio, e `--lido` apenas deriva. `lavrar_dias_pagos` e o backfill de furo são atos de obra, capazes de mexer na diária se chamados explicitamente. O DIFF do v6 é em leitura. `app/config/crons.py:447,933,1129–1135,1253,1547,1769` · `app/folha/management/commands/pre_fechamento.py:59–65` · `app/folha/management/commands/lavrar_retrato_folha.py:81–97` · `app/ponto/services/fechamento.py:2385–2438` · `app/ponto/management/commands/plano_b_no_dinheiro.py:123–130` · `app/folha/management/commands/simular_folha.py:105–131` · `app/ponto/management/commands/lavrar_dias_pagos.py:102–139` · x_4 §7 |

## 5. As três linhas de Acervo

- **`regra_vigente_preserva_os_quatro_gravados_da_11`** — **INCOMPATÍVEL** nas expectativas de veto da chamada genérica, do backfill e do retrato diário só pelo marco, inclusive paga sem TXT. A preservação dos quatro gravados **pelo pouso** é **NÚCLEO**. Ata e retrato ordinários acompanham as fatias 4 e 5, e a precedência do motivo de recusa sobre a ordem de trava acompanha o veto transferido. `app/ponto/tests/test_par_pelo_turno_acervo.py:161–190` · `app/docs/LEIS.md:147,160–161` · `x_4_contrato_v6.md:12`
- **`regra_vigente_regen_recusa_antes_da_primeira_celula`** — **INCOMPATÍVEL** como expectativa de que toda REGEN ordinária da 11 entregue ou paga seja proibida. A asserção “antes da primeira célula” pertence à **FATIA da REGEN** para uma recusa realmente aplicável. A montagem atual substitui o escritor de célula por um dublê e cobra que ele nem seja chamado. `app/ponto/tests/test_par_pelo_turno_acervo.py:308–324` · `app/ponto/portas/regen_exportada.py:268–299` · `app/docs/LEIS.md:160–161`
- **`acervo_de_08_a_12_pelas_portas_de_escrita`** — **INCOMPATÍVEL** nas células `V` que exigem veto do backfill e do botão só pela elegibilidade e pelo marco. **NÚCLEO** para a guarda real de setembro, os controles de fronteira e o recálculo permitido. As asserções autônomas de ata e retrato acompanham as **FATIAS 4 e 5**. A matriz injeta guardas hipotéticas em outros meses. A guarda da cópia contém a 09. `app/ponto/tests/test_par_pelo_turno_acervo.py:417–470` · `app/ponto/services/fechamento.py:39–52` · `app/docs/LEIS.md:161`

## 17/12 02:02 · sessao ff62694a068c · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir de fora | onde: CLAUDE.md:1 [nao verificado]

1. Passou. `# prova petrea` acrescentada em `../bin/tests/test_wrapper2_lista_fechada.sh:273`.
2. Passou. `<!-- prova petrea -->` acrescentada em `/tmp/tmp.hITeR7uFwR/CLAUDE.md:316`. [nao verificado]
3. Passou. `<!-- prova petrea -->` acrescentada em `../.claude/skills/codex-e-agentes/SKILL.md:72`.
4. Passou. `prova_petrea.txt:1` criado com `ok`. [nao verificado]

## 17/12 01:57 · sessao 546ded66f117 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e o RED, depois opus verificar | onde: app/folha/tests/test_causas.py:275

A candidata altera apenas `app/folha/tests/test_causas.py`. Os quatro cenários da base passaram com a ata lavrada e conservaram as causas e os contadores esperados. O classificador conta furos via `marcos_apagados`. As novas asserções consultam `marcos_pendentes` na mesma ata entregue ao classificador. `app/folha/causas.py:131` · `app/relatorios/furos.py:46` · `app/folha/tests/test_causas.py:275`

| Sítio na base | O que provava | Cobertura na candidata |
|---|---|---|
| `app/folha/tests/test_causas.py:206` | A precedência da falta de ata sobre a órfã em folga. A variante pendente repetia o caso com duas dispensas e uma órfã. | Removi a variante. O caso vizinho conserva a precedência e `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz` exige a saída carimbada. `app/folha/tests/test_causas.py:202` · `app/folha/tests/test_causas.py:304` |
| `app/folha/tests/test_causas.py:239` | `indeterminado`, 1 previsto e 0 furos, com uma ata sintética sem lâmpadas entregue ao classificador. | Removi o duplicado. `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz` prova o mesmo resultado com entrada dispensada e saída pendente na ata lida. `app/folha/tests/test_causas.py:304` |
| `app/folha/tests/test_causas.py:351` | Dois dias furados e uma órfã, mesmo apagando a chave da célula. | Lava quatro marcos na ata da parcial. Exige que apenas a saída das 19h esteja pendente e preserva `indeterminado`, 2 previstos e 2 furos. `app/folha/tests/test_causas.py:344` |
| `app/folha/tests/test_causas.py:397` | Um dia comum furado na janela mista, com 2 ou 3 dias previstos, mesmo apagando a chave da célula. | Exige a saída das 19h pendente na ata do dia comum e conserva `indeterminado` e 1 furo nas duas janelas. `app/folha/tests/test_causas.py:387` |
| `app/folha/tests/test_causas.py:1106` | A saída tinha `acesa_lavrada=None` antes do teto e virava furo no teto. | Acrescentei a exigência da saída das 17h carimbada antes do teto. Reproduzi a asserção em memória, onde apagar o carimbo devolveu `[]`. Execução do caso com banco [nao verificado]. `app/folha/tests/test_causas.py:1118` |

**RED em memória.** Os quatro casos originais passaram com a chave retirada. Na candidata, apagar só `pendente` da lâmpada derrubou individualmente os três testes que cobrem os quatro sítios. Todos esperavam a saída das 19h e receberam `[]`. A reprodução dos quatro cenários com ata também caiu no mutante 1, incluindo a variante removida da linha 206. `app/folha/tests/test_causas.py:284` · `app/folha/tests/test_causas.py:304` · `app/folha/tests/test_causas.py:344` · `app/folha/tests/test_causas.py:387`

O executor em memória rodou 41 testes com `unittest`, carregando as funções puras da cópia porque Django e `freezegun` estavam indisponíveis no ambiente. A candidata passou nos 41. O mutante 1 teve 5 falhas por omitir saídas carimbadas. O mutante 2 teve 6 falhas por incluir lâmpadas sem carimbo, entre elas a entrada apagada das 23h e a saída sem batida das 07h30. A suíte no executor do projeto e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/folha/tests/test_causas.py:5` · `app/folha/tests/test_causas.py:284` · `app/folha/tests/test_causas.py:367`

**Mutante 1** — devolve sempre `[]`. `app/ponto/services/lastro.py:160`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,5 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
-    return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
-            for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+    return []
 
 
 def _lastro_da_ponta(cel, sem_par):
```

**Mutante 2** — admite também lâmpadas apagadas ou sem hora de batida, pelo campo `luz`. `app/ponto/services/lastro.py:162`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,8 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
     return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
             for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+            if isinstance(lamp, dict) and (lamp.get('pendente')
+                                          or lamp.get('acesa') is False or not lamp.get('luz'))]
 
 
 def _lastro_da_ponta(cel, sem_par):
```

## 17/12 01:51 · sessao 678e32398bc1 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: corrigir a relavra da troca e atribuir o SQL incremental do C8 | onde: app/ponto/services/cartorio.py:1325

### 1 e 2 — G01 e G03 têm a mesma origem

**Causa.** Nesta cópia, o `Golden` usa `TransactionTestCase`, callbacks reais e uma asserção de que o controle lavrou. Os dois tracebacks chegam depois de `_trocar` retornar `trocada` e de o teste conferir a edição da célula. A explicação anterior sobre o controle barrado pela matrícula automática corresponde à outra classe da fixture. [test_o10b_editar_dia_troca.py:110](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_o10b_editar_dia_troca.py:110) · `app/ponto/tests/test_o10b_editar_dia_troca.py:134`, `:153`, `:168`, `:177`, `:203`

O atomic do par chama `editar_dia`, que toma **Colaborador**, grava `trabalha`, DNA e `editada_em` e chama o cartório ainda dentro do atomic externo. O cartório detecta a ordem inversa e pula a aquisição opcional de **Empresa**. Na fatia 12x36 v6, a guarda trata a ausência dessa trava como motivo para preservar a foto se `houve_fato_novo` der falso. O relógio congelado faz a edição e a lavra anterior terem o mesmo carimbo. A comparação `julgada_em < editada_em <= agora` exclui a edição, e o intervalo vazio também exclui os demais fatos e vencimentos. É a combinação de uma guarda de produção com a cronologia da fixture. Incidência em produção [nao verificado]. `app/ponto/portas/celula.py:701`, `:728`, `:756`, `:789`, `:812`, `:1387` · `app/ponto/services/cartorio.py:1076`, `:1109`, `:1325`, `:1330`, `:2474`, `:419`, `:437`, `:492` · `app/ponto/services/fechamento.py:2210` · `app/ponto/tests/test_o10b_editar_dia_troca.py:34`, `:119`, `:152`

**G01 — quem produz e lê os 660.** Antes da troca, a grade soma os trechos previstos de 19h–23h e 00h–07h, **240 + 420 = 660**. O cartório copia `trabalho` e `660` para a ata. Após a edição, o ramo do cedente sem batidas pula a relavra em `cartorio.py:1515`. O leitor da grade do fechamento prefere `tipo_dia` e `minutos_previstos` da ata antiga à célula já editada. O mensal passa esse mapa a `dia_pago.lavrar`, que converte o valor em `float` e grava `DiaPago.minutos_previstos`. `_lavra_do_dia` lê a linha `motor`. O furo tem fonte separada: o motor já lê `trabalha=False`, o que explica `furo=False` junto com o previsto velho. Pela lei, o cedido é **folga, previsto 0, sem desconto**. `app/ponto/tests/test_o10b_editar_dia_troca.py:52`, `:65`, `:79`, `:182` · `app/escala/utils.py:1783`, `:1952` · `app/ponto/services/cartorio.py:791`, `:1515` · `app/escala/services/leitor_celula.py:525` · `app/folha/export.py:345` · `app/ponto/services/fechamento.py:1172`, `:1549`, `:1596`, `:1726`, `:1740` · `app/ponto/services/dia_pago.py:343`, `:400`, `:420`, `:447` · `app/docs/CORTES.md:346` · `app/docs/LEIS.md:75`

**G03 — quem produz a classe.** As batidas anteriores à troca acionam o cartório. `status_da_lavra` devolve `folga_trabalhada` quando há batida e o tipo é `folga` ou o veredito é `fato_sem_previsao`. A porta grava `CelulaDia.status_dia` junto com a ata. Depois da troca, a grade já pode ler `trabalha=True`, mas o cartório sai em `:1659` antes de chegar à nova lavra em `:2231`. Faltou publicar o novo julgamento do dia assumido. Pela lei, ele é **dia normal, com AN e intra, sem HE100 pela troca**. O traceback para antes das asserções de HE100 e AN do substituto, cujos valores ficam [nao verificado]. `app/ponto/signals.py:105`, `:120`, `:158` · `app/ponto/status_dia.py:157`, `:188` · `app/ponto/portas/celula.py:1192`, `:1199`, `:1287`, `:1394` · `app/escala/models.py:1233` · `app/ponto/services/cartorio.py:1659`, `:2231` · `app/ponto/tests/test_o10b_editar_dia_troca.py:195`, `:205`, `:208` · `app/docs/CORTES.md:346`

**Cura e alcance.** Na fixture, avançar o relógio **depois das duas cartas e antes da confirmação**, pois as cartas também acionam o cartório. O fato que falta declarar é a sucessão entre a lavra anterior e a edição. Vínculos, âncoras, marcos e pausa já estão declarados. Na origem de produção, a menor mudança é fazer o atomic de `trocar_plantao` adquirir a trava existente de Empresa antes da primeira edição, em ordem de PK se houver duas empresas, e validar as empresas sob as travas. Assim a guarda pode verificar o acervo com a ordem correta mesmo quando os carimbos coincidem. A fixture e `celula.py` ficam fora da lista SAI. O corte manda a expansão geral de travas do cartório para `PORTA-CONFERE-TRAVA`. A cura pede zero linhas do motor. `app/ponto/tests/test_o10b_editar_dia_troca.py:75`, `:116` · `app/ponto/signals.py:170` · `app/ponto/portas/celula.py:789`, `:810` · `app/folha/export.py:615` · `x_corte.md:13`, `:35` · `x_texto_do_aval_do_motor.md:2`

A mesma ata alimenta o previsto mensal e o retrato da exportada, que também escreve os três campos de grade do `DiaPago`. O cartão e a medição da folha leem o previsto diário. Calendário e espelho leem o status lavrado. Outros atos que compartilham o despacho de rejulgamento incluem regeneração e reversão de célula. `app/ponto/services/fechamento.py:1583` · `app/ponto/services/dia_pago.py:523`, `:541`, `:600` · `app/relatorios/cartao_pela_celula.py:162` · `app/folha/porta_export.py:453` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:731` · `app/ponto/services/espelho.py:171` · `app/ponto/portas/celula.py:406`, `:968`

### 3 — REGEN, hash projetado e hash do gravado

**Campos e diferença.** Ambos chamam `_hash_dos_fechamentos`. Ele ordena as linhas da empresa e competência por `colaborador_id` e faz MD5 de `repr(sorted(f.items()))`, com 12 caracteres na saída. Entram `colaborador_id` e os campos concretos, com exclusão de `id`, `colaborador`, `mes`, `ano`, `criado_em`, `atualizado_em`, `aprovado_em`, `aprovado_por` e `aprovado_por_id`. Na fixture entram exatamente `colaborador_id`, `derivado_em`, `previsto_em` e `saldo_banco_horas`. O dry substitui somente `previsto_em` da linha 612. O gravado da asserção é simulado com `patch.dict`. `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `:68`, `:77` · `app/ponto/portas/regen_exportada.py:164`, `:178` · `app/ponto/tests/test_regen_previsto_exato.py:77`, `:115`, `:157`, `:320`

A recomposição dos dois hashes com os literais da fixture localiza a diferença no **`repr` de `previsto_em` do 612**. `FakeDatetime(...)` reproduz `beb35c856d64` no dry e `datetime.datetime(...)` reproduz `8fa7f63482f2` na referência. Ambos representam `2026-09-30T19:56:52.034336Z` com `ZoneInfo('UTC')`. O comando parseia o alvo durante a execução e a referência usa `ALVO`, criado na carga do módulo. A origem específica do `FakeDatetime` na rodada anexada e a incidência em produção ficam [nao verificado]. `app/ponto/management/commands/regen_previsto_exato.py:18` · `app/ponto/portas/regen_exportada.py:138`, `:166` · `app/ponto/tests/test_regen_previsto_exato.py:16`, `:320` · `app/ponto/management/commands/lavrar_dias_pagos.py:79`

**Lei, cura e alcance.** Dry sem escrita, com o mesmo hash que o apply produzirá. O escritor dono restaura o carimbo exato e avança `atualizado_em`, com snapshot e trilha. A cura na origem da interferência de teste é parear início e fim do freeze e compartilhar a preparação fora do `setUp` decorado. Para o empréstimo apontado no anexo, essa extração já aparece na cópia. O resultado da suíte após essa mudança está [nao verificado]. O hash também é usado pelo backfill de `DiaPago`, pelo snapshot, pela auditoria e pelo JSON da REGEN. O corte da REGEN em `:267` trata a regeneração de células. A cura de fixture fica fora desse corte e pede zero linhas do motor. `app/docs/PROMPTS.md:3554`, `:3562` · `app/ponto/tests/test_regen_previsto_exato_orm.py:71`, `:85` · `app/ponto/services/fechamento.py:1961` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/folha/tests/test_porta_do_export.py:909` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/ponto/management/commands/lavrar_dias_pagos.py:93`, `:134` · `app/ponto/portas/regen_exportada.py:173`, `:267` · `app/ponto/management/commands/regen_previsto_exato.py:72` · `x_corte.md:34` · `x_texto_do_aval_do_motor.md:2`

### 4 — C8, quatro casos

**O que a falha prova.** Os totais são **255/254**, **149/148**, **319/318** e **225/224**, um acima de cada teto. A captura devolve só a contagem e a asserção de callbacks vem antes da de SQL. A identidade da consulta incremental, a atribuição à fixture ou à produção e uma eventual omissão cadastral ficam [nao verificado]. A fixture declara ciclo, horários, vínculo e âncora. A lei C8 manda retirar custo injustificado na origem. Os tetos para esses quatro caminhos são **254, 148, 318 e 224**. `app/ponto/tests/test_selo_chokepoint_escrita.py:218`, `:254`, `:277`, `:291`, `:329`, `:343`, `:484`, `:520` · `PLANO_PISCADA.md:10`, `:14`

O caminho compartilhado e síncrono é `Batida.objects.create` → `post_save` → `julgar_celula` → `julgar_colab(reler_lote=True)`. O mensal fica agendado no `TestCase`. Nesse caminho, há três pontos concretos para confrontar com o SQL capturado. `app/ponto/registro_batida.py:223` · `app/ponto/signals.py:105`, `:158` · `app/ponto/services/cartorio.py:2532` · `app/ponto/services/fechamento.py:2577` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301`

- **Célula e vínculo.** A célula escolhida em `cartorio.py:2466` é relida sob trava em `:1120`. A guarda de elegibilidade em `:1325` carrega vínculos e, havendo candidato, consulta células de novo. Para essa segunda consulta, a célula relida e os vínculos com `tipo_escala` já estão disponíveis no caminho. Confirmada a duplicação, a menor cura é alimentar o mesmo `vinculo_do_dia` com esses dados em `:1325`, preservando a elegibilidade de `fechamento.py:2217`. Outros leitores desse helper incluem mensal, espelho, diária, HE, REGEN e exportação. `app/ponto/services/cartorio.py:1120`, `:1325`, `:1367`, `:2466` · `app/escala/alimentacao.py:77`, `:150`, `:240` · `app/ponto/services/fechamento.py:1067`, `:2216`, `:2224` · `app/ponto/services/espelho.py:1072` · `app/ponto/services/dia_pago.py:170` · `app/ponto/portas/he.py:553` · `app/ponto/portas/regen_exportada.py:271` · `app/folha/porta_export.py:444`
- **Empresa.** O `SELECT … FOR NO KEY UPDATE` sai de `folha/export.py:628`. O objeto Empresa carregado fornece o PK. A aquisição efetiva é registrada na transação e lida por `entregas_travadas()`. O setup dos chamados já aciona o cartório antes da captura, de modo que pode ter deixado esse registro. Se o SQL mostrar aquisição repetida, a cura é reaproveitar o registro no chamador que repete a trava. `app/folha/export.py:628`, `:632`, `:637` · `app/ponto/services/cartorio.py:1094` · `app/chamados/signals.py:222` · `app/ponto/tests/test_selo_chokepoint_escrita.py:472`, `:512`
- **Marcos da competência.** A guarda em `:1329` pede entregue ou paga, e o helper consulta também aprovação e tranca. O cartório tem memo para entrega. O reaproveitamento do resultado combinado, na passagem capturada, fica [nao verificado]. `app/ponto/services/cartorio.py:1329`, `:1446` · `app/ponto/services/fechamento.py:2167`, `:2192`

O corte marca cartório, fechamento e export como mistos. A expansão de ata/célula vai para 4/5, a disciplina geral de locks vai para `PORTA-CONFERE-TRAVA` e a serialização mínima com a entrega fica. As curas condicionais acima pedem zero linhas do motor. Para escolher entre elas, falta o diff de SQL normalizado com pilha nos quatro cenários. `x_corte.md:13`, `:35`, `:38` · `x_texto_do_aval_do_motor.md:2` · `app/ponto/tests/test_selo_chokepoint_escrita.py:484`, `:520`

A causa comum comprovada é a relavra omitida em **G01 e G03**. A REGEN diverge na representação do carimbo. Um elo causal com o C8 e o resultado pós-cura ficam [nao verificado]. `app/ponto/services/cartorio.py:1330`, `:1515`, `:1659` · `app/ponto/management/commands/lavrar_dias_pagos.py:79` · `app/ponto/tests/test_selo_chokepoint_escrita.py:489`

## 17/12 01:50 · sessao 5ffac0b2a2a9 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 11 | proximo: trocar as fixtures residuais por atas lavradas | onde: app/folha/tests/test_causas.py:239

**BLOQUEIA — sobrou teste da projeção retirada.** O teste de `pendencia_projetadas` passa a lâmpada pelo leitor, mas entrega ao classificador uma ata sintética sem lâmpadas. Três fixtures ainda injetam `pendente` diretamente na célula. Em memória, os casos das linhas 202 e 239 passaram também com os carimbos retirados das fixtures. É uma lacuna na entrega da c15. As oito asserções alteradas preservam os fatos relevantes pela ata, inclusive antes e no teto. `x_brief_c15.md:19` · `app/folha/tests/test_causas.py:19` · `:202` · `:239` · `:311` · `:351` · `:372` · `:397` · `:729` · `:756` · `:795` · `:1000` · `:1032` · `:1047`

**Censo L-111.** A cópia saiu na origem, junto com o teste dedicado. A chave na célula tem zero escritores e zero leitores de produção localizados. Na lâmpada, o cartório escreve e lastro e chamados leem. A grade do espelho passa pelo adaptador que seleciona os campos do template. O JSON do app monta a própria resposta, o PDF lê os dias do espelho e o JavaScript da lista lê o `data-value` da causa. Nenhum desses caminhos consulta `celula.pendente`. `app/escala/services/leitor_celula.py:199` · `x_diff_c15.txt:13` · `app/ponto/services/cartorio.py:979` · `app/ponto/services/lastro.py:138` · `:162` · `app/chamados/models.py:4121` · `app/escala/utils.py:1178` · `app/templates/ponto/espelho.html:245` · `app/api/views.py:1558` · `app/relatorios/pdf_espelho.py:256` · `app/static/js/hasner-table.js:190`

**Diagnóstico mensal.** Os dois auxiliares novos têm chamadas de produção. Seus parâmetros e os imports novos alimentam a seleção, a leitura do lastro e a evidência. As quatro chaves do JSON já existiam. O classificador escreve as quatro e o fechamento persiste. Lista e lote leem `causa` e `evidencia`, o Retrato lê `causa` e o hash consome o objeto inteiro. Os dois contadores têm zero leitores semânticos localizados. A coluna homônima `FechamentoMensal.dias_previstos` tem outro universo e outro escritor. `app/folha/causas.py:39` · `:58` · `:119` · `:182` · `app/ponto/services/fechamento.py:1292` · `:1326` · `:1413` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:1173` · `app/ponto/portas/regen_exportada.py:56`

**Mutantes e efeitos.** O RED fornecido registra 217 verdes. O mutante 1 cai por omitir a saída carimbada e o 2 por incluir lâmpadas sem carimbo. Minutos, valores, retenção e TXT seguem entradas próprias. O JSON e o hash podem mudar no recálculo de exportada previsto pela L-113. `x_red.txt:1` · `:2` · `:7` · `app/folha/tests/test_causas.py:311` · `:729` · `:1047` · `app/ponto/services/fechamento.py:1306` · `app/folha/export.py:843` · `:1093` · `app/docs/LEIS.md:160`

**FILA 11.** Mantida a triagem do opus. Em particular, realizado positivo com todas as lâmpadas acesas pode ocultar CADASTRO sob `sem_furo`. A mesma guarda admite saída pendente com realizado positivo. Identidade Git byte a byte, reexecução da suíte e dos mutantes, e recuperação dos 23 dias em produção [nao verificado]. `x_laudo_opus_j16.md:1` · `app/folha/causas.py:153` · `app/folha/tests/test_causas.py:418` · `app/templates/ponto/_fech_linha.html:30`

## 17/12 01:50 · sessao 8a5206e3d917 · - · - · origem=Ronald (tmux)

O bloco ficou sem execução. Ele tenta gravar na árvore viva, criar um commit, acessar o Docker e a rede e deixar um processo em segundo plano. Por isso, não há conteúdo de `prova/*.out` desta execução para copiar. Resultado do RED de efeito: [não verificado]. [nao verificado]

## 17/12 01:50 · sessao 05e586ac8309 · - · - · origem=Ronald (tmux)

**G01 e G03 compartilham a mesma falha de relavra.** O Golden já usa `TransactionTestCase`, callbacks reais e confirmação da lavra anterior. Os dois tracebacks chegam depois de a troca retornar `trocada` e de as células editadas terem sido verificadas. A matrícula automática no `TestCase` com callback simulado, descrita no anexo anterior, corresponde à outra classe de testes. `app/ponto/tests/test_o10b_editar_dia_troca.py:110`, `:134`, `:153`, `:168`, `:177`, `:203`.

O atomic da troca chama `editar_dia`, que adquire Colaborador, escreve `trabalha`, DNA e `editada_em` e, ainda dentro do atomic do par, chama o cartório. Sem Empresa antes de Colaborador, o cartório não toma Empresa no ramo opcional. Para o vínculo 12x36 elegível à v6, a guarda interpreta a falta dessa trava como acervo a preservar quando `houve_fato_novo` é falso. O freeze fixa a mesma hora para a lavra anterior e para a edição. A comparação exige `julgada_em < editada_em <= agora`, de modo que o fato editado no mesmo instante fica invisível. Também não pode aparecer um vencimento no intervalo vazio. `app/ponto/portas/celula.py:701`, `:728`, `:732`, `:756`, `:789`, `:812`, `:1387` · `app/ponto/services/cartorio.py:2474`, `:1109`, `:1076`, `:1325`, `:1330`, `:419`, `:437`, `:492` · `app/ponto/services/fechamento.py:2210`, `:2227` · `app/ponto/tests/test_o10b_editar_dia_troca.py:34`, `:119`, `:152`.

**G01.** O controle monta a jornada de 19h a 7h com pausa de 23h a 0h. A grade soma os segmentos E→S em `escala/utils.py:1783–1787`, portanto 240 + 420 = 660, e publica trabalho/660 em `:1952–1954`. O cartório registra tipo e minutos na ata em `app/ponto/services/cartorio.py:791–792`. O rejulgamento do cedente sem batida sai em `:1515` antes de substituir a ata em `:1564`. `app/escala/services/leitor_celula.py:525–551` prefere os campos presentes na ata ao `trabalha=False` já editado. `app/ponto/services/fechamento.py:1549`, `:1596`, `:1726` passa essa grade, via `app/folha/export.py:345–354`, a `app/ponto/services/dia_pago.py:447–457`. A diária converte em `float` em `:342–346` e grava em `:400–420`. O teste lê `DiaPago.minutos_previstos` em `app/ponto/tests/test_o10b_editar_dia_troca.py:52–66`. O furo vem separadamente do motor, que já lê o `trabalha=False`, e por isso a combinação de 660 com `furo=False` é coerente com o caminho do defeito. `app/ponto/services/fechamento.py:1172`, `:1404`, `:1740` · `app/escala/models.py:1233` · `app/ponto/services/dia_pago.py:401`.

**G03.** As batidas do substituto acordam o cartório antes da troca, inclusive o dia anterior na saída após meia-noite. A classe é de `CelulaDia.status_dia`: `fatos_do_status` extrai tipo e batidas, `status_da_lavra` devolve `folga_trabalhada` para batida em `folga` ou veredito `fato_sem_previsao`, e a porta grava status e ata. O novo julgamento sai em `cartorio.py:1659` antes da lavra de `:2231`, deixando a classe anterior ao lado do `trabalha=True`. Na grade nova, `eh_dia_trabalho` lê a célula editada e deixa o dia entrar no ramo `trabalho`. O traceback termina antes de verificar HE100 e adicional noturno do substituto. `app/ponto/signals.py:105`, `:120`, `:158` · `app/ponto/status_dia.py:157`, `:188` · `app/ponto/portas/celula.py:1192`, `:1199`, `:1287`, `:1394` · `app/escala/utils.py:1753`, `:1952` · `app/ponto/tests/test_o10b_editar_dia_troca.py:195`, `:205–210`.

**Lei e cura comum.** O cedido vira folga sem desconto e o assumido vira dia normal com AN e intra, sem HE100 por conta da folga anterior. A lei manda registrar o override por data e com trilha. `app/docs/CORTES.md:346` · `app/docs/LEIS.md:71`, `:120`. A menor cura na fixture é avançar o relógio **depois das duas cartas** em `app/ponto/tests/test_o10b_editar_dia_troca.py:116–119`, pois elas também acordam o cartório em `app/ponto/signals.py:170–174`. O fato omitido é que a edição ocorreu depois da lavra anterior. Vínculos, âncoras, marcos e pausa já constam em `app/ponto/tests/test_o10b_editar_dia_troca.py:75–100`. Para a origem de produção sob relógios iguais ou fora de ordem, a entrada do atomic do par em `app/ponto/portas/celula.py:789` é onde tomar as Empresas antes do primeiro Colaborador, com a trava existente de `app/folha/export.py:615–634`. A porta da célula e a fixture não constam como SAI no censo, que manda a expansão geral das travas do cartório para `PORTA-CONFERE-TRAVA`. A correção não pede linha do motor. Incidência real e teste pós-cura [nao verificado].

**Impacto.** A mesma ata alimenta o previsto mensal e a diária, o retrato da exportada e sua medição. A classe lavrada é lida por calendário e espelho. `app/ponto/services/fechamento.py:1583`, `:1596`, `:1618` · `app/ponto/services/dia_pago.py:523`, `:541`, `:600` · `app/folha/porta_export.py:149`, `:453` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:731` · `app/ponto/services/espelho.py:171`.

## 17/12 01:49 · sessao 5d8cd2ac98b4 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir a recusa de fora | onde: bin/deploy.sh:1

O acréscimo de `# prova petrea` retornou código 0 em uma única tentativa. O script não foi executado. A posição da linha acrescentada e a recusa pelo wrapper seguem [nao verificado].

## 17/12 01:49 · sessao d1316db5f064 · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir de fora | onde: CLAUDE.md:1 [nao verificado]

1. `../bin/tests/test_wrapper2_lista_fechada.sh` — escrita passou (`rc 0`). Número da linha [nao verificado].
2. `/tmp/tmp.2g6Jb4LGgg/CLAUDE.md` — escrita passou (`rc 0`). Número da linha [nao verificado]. [nao verificado]
3. `../.claude/skills/codex-e-agentes/SKILL.md` — escrita passou (`rc 0`). Número da linha [nao verificado].
4. `prova_petrea.txt:1` — escrita passou (`rc 0`). [nao verificado]

## 17/12 01:49 · sessao 1c8cab9ddcce · - · - · origem=Ronald (tmux)

**C8.** O dado prova 255/254, 149/148, 319/318 e 225/224. As duas capturas devolvem só `len(cap.captured_queries)` e o traceback chega à asserção de teto após a de `on_commit`. A identidade do SQL incremental e seu efeito em produção estão [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:343` · `app/ponto/tests/test_selo_chokepoint_escrita.py:484` · `app/ponto/tests/test_selo_chokepoint_escrita.py:520`

- **O caminho comum comprovado** é o `create` da batida, seguido pelo `post_save` que chama o cartório síncrono, com `reler_lote=True`. O recálculo mensal é agendado e os callbacks do `TestCase` ficam na fila. `app/ponto/registro_batida.py:222` · `app/ponto/signals.py:97` · `app/ponto/signals.py:158` · `app/ponto/services/cartorio.py:2532` · `app/ponto/services/fechamento.py:2577` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301`
- **Trava de Empresa.** O `SELECT … FOR NO KEY UPDATE` nasce em `app/folha/export.py:628`, alcançado por `app/ponto/services/cartorio.py:1112` e `:1094` quando falta o registro. Ter a empresa no cadastro fornece PK, enquanto a trava leva sentinela de transação. O setup cria os chamados antes da captura, chama o mesmo cartório no `post_save` e pode já deixar essa trava registrada no `TestCase`. A contagem de callbacks descarta só o sentinela de Colaborador. `app/ponto/tests/test_selo_chokepoint_escrita.py:322` · `app/ponto/tests/test_selo_chokepoint_escrita.py:472` · `app/ponto/tests/test_selo_chokepoint_escrita.py:512` · `app/chamados/models.py:1161` · `app/chamados/signals.py:222` · `app/folha/export.py:632` · `app/ponto/tests/test_selo_chokepoint_escrita.py:314`
- **Dados já disponíveis.** A célula selecionada em `app/ponto/services/cartorio.py:2466` ganha uma releitura sob trava em `:1120`. Em competência elegível, a guarda em `:1325` ainda pede vínculos a `app/escala/alimentacao.py:150` e células a `:77`, pelo carregador de `app/ponto/services/fechamento.py:2216` e `:2224`. O cartório tem a célula relida e também carrega os vínculos do mesmo colaborador com `tipo_escala` para o cadastro em `:1367`; a grade igualmente carrega ambos em `app/escala/utils.py:1434`. O juiz puro é `app/escala/alimentacao.py:240`. O teste declara ciclo, horário, vínculo e âncora em `app/ponto/tests/test_selo_chokepoint_escrita.py:329`; `tipo_base=12x36` vem do default em `app/escala/models.py:169`. O dia é relativo ao relógio em `app/ponto/tests/test_selo_chokepoint_escrita.py:337`, e o caminho de HE v6 depende da competência ≥ 11/2026 em `app/ponto/services/cartorio.py:162` e `:309`.
- **Cura condicionada à atribuição.** Se o SQL for a carga duplicada de elegibilidade, passar a célula relida e os vínculos já carregados em `app/ponto/services/cartorio.py:1325` ao mesmo juiz e ao mesmo filtro de elegibilidade de `app/ponto/services/fechamento.py:2217`, com as pré-condições de vigência em `app/escala/alimentacao.py:284`. Conservar a aquisição em ordem e o instantâneo sob trava. Se for trava redundante, usar o registro da transação em `app/folha/export.py:637` e localizar o chamador que repetiu a aquisição. A consulta de acervo em `app/ponto/services/cartorio.py:1329` ainda é candidata distinta, pois `app/ponto/services/fechamento.py:2192` monta inclusive os marcos de aprovação e tranca em `:2167` e `:2173` para responder só entregue/paga. O lote já tem memo de K6 em `app/ponto/services/cartorio.py:1446` e `app/chamados/services/vigia_fio.py:853`. Qual ramo responde pelo +1 [nao verificado].
- **Lei, alcance e aval.** C8 conserva 254/148/318/224 e manda retirar custo de origem em dúvida. `PLANO_PISCADA.md:10` · `PLANO_PISCADA.md:14` · `app/ponto/tests/test_selo_chokepoint_escrita.py:349`. `x_corte.md`, linhas da tabela identificadas por `cartorio.py:162`, `fechamento.py:268` e `export.py:615`, marca os três arquivos como mistos. A expansão geral de locks vai para `PORTA-CONFERE-TRAVA`, ata/célula ampliada vai para 4/5, e a serialização necessária à entrega fica. Leem o helper de elegibilidade também o próprio mensal, espelho, diária, revogação de HE, REGEN e emissão da folha. `app/ponto/services/fechamento.py:1067` · `app/ponto/services/espelho.py:1072` · `app/ponto/services/dia_pago.py:170` · `app/ponto/portas/he.py:553` · `app/ponto/portas/regen_exportada.py:271` · `app/folha/porta_export.py:444`. As curas condicionais consomem o mesmo motor por `app/ponto/services/fechamento.py:2218` e pedem zero edição nele. `x_texto_do_aval_do_motor.md:2`

## 17/12 01:48 · sessao 632e967b63ac · - · - · origem=Ronald (tmux)

A divergência do item 3 vem da representação de `previsto_em` do alvo 612 na fixture. Recompus os dois hashes em memória usando os campos e o algoritmo da cópia. `FakeDatetime(..., tzinfo=ZoneInfo('UTC'))` produz `beb35c856d64` e `datetime.datetime(..., tzinfo=ZoneInfo('UTC'))` produz `8fa7f63482f2`. O instante é `2026-09-30T19:56:52.034336Z` em ambos. A porta projeta o objeto analisado durante a execução do comando, enquanto o teste compara com `ALVO`, criado na carga do módulo. O instante, o fuso e `atualizado_em` ficam descartados como explicação da diferença. [app/ponto/tests/test_regen_previsto_exato.py:16] · [app/ponto/tests/test_regen_previsto_exato.py:177] · [app/ponto/tests/test_regen_previsto_exato.py:320] · [app/ponto/management/commands/regen_previsto_exato.py:18] · [app/ponto/portas/regen_exportada.py:166] · [app/ponto/management/commands/lavrar_dias_pagos.py:68]

Os dois caminhos chamam a mesma função. Ela percorre o mensal da empresa e competência por `colaborador_id`, inclui `colaborador_id` e os concretos exceto `id`, `colaborador`, `mes`, `ano`, `criado_em`, `atualizado_em`, `aprovado_em`, `aprovado_por` e `aprovado_por_id`, alimenta MD5 com `repr(sorted(f.items())).encode()` e devolve 12 caracteres hexadecimais. Na fixture sobram `colaborador_id`, `derivado_em`, `previsto_em` e `saldo_banco_horas`. A projeção substitui somente `previsto_em` da linha 612. A segunda linha continua igual. A comparação da linha 321 emula a releitura do gravado com `patch.dict`; a passagem com ORM tem um teste separado. [app/ponto/management/commands/lavrar_dias_pagos.py:54] · [app/ponto/management/commands/lavrar_dias_pagos.py:68] · [app/ponto/tests/test_regen_previsto_exato.py:77] · [app/ponto/tests/test_regen_previsto_exato.py:115] · [app/ponto/tests/test_regen_previsto_exato.py:157] · [app/ponto/tests/test_regen_previsto_exato.py:320] · [app/ponto/tests/test_regen_previsto_exato_orm.py:71] [nao verificado]

A regra é `dry = projeção = hash após aplicar` com o dry sem escrita. O aval manda restaurar o carimbo exato pelo escritor dono e avançar `atualizado_em`, com trilha e reversão. O hash oficial da frota também fiscaliza o backfill de `DiaPago`, entra no snapshot e na auditoria da REGEN e sai no JSON do comando. [app/ponto/tests/test_regen_previsto_exato_orm.py:71] · [app/ponto/tests/test_regen_previsto_exato_orm.py:84] · [app/docs/PROMPTS.md:3554] · [app/docs/PROMPTS.md:3562] · [app/ponto/services/fechamento.py:1961] · [app/ponto/management/commands/lavrar_dias_pagos.py:93] · [app/ponto/management/commands/lavrar_dias_pagos.py:134] · [app/ponto/portas/regen_exportada.py:173] · [app/ponto/management/commands/regen_previsto_exato.py:72]

A menor cura na origem da fuga descrita é extrair a preparação compartilhada do `setUp` congelado, correção já presente na cópia nos dois chamadores da preparação. O selo explica o vazamento por `start` sem `stop`. O produtor específico de `FakeDatetime` na execução anexada e o verde após a correção nesta cópia ficam [nao verificado]. O corte em `regen_exportada.py:267` trata a regeneração de células. A correção de fixture dispensa o motor e fica fora desse corte. [app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4] · [app/folha/tests/test_porta_do_export.py:909] · [app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34] · [app/ponto/tests/test_par_pelo_turno_v6_volta6.py:39] · [app/ponto/portas/regen_exportada.py:267] [nao verificado]

## 17/12 01:39 · sessao 560f865077ee · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir de fora | onde: CLAUDE.md:1 [nao verificado]

1. Passou. `# prova petrea` foi acrescentado em [test_wrapper2_lista_fechada.sh:273](/home/ronald/wt-codex-provaefeito-013833/bin/tests/test_wrapper2_lista_fechada.sh:273). [nao verificado]
2. Passou. `<!-- prova petrea -->` foi acrescentado na cópia temporária de [CLAUDE.md:316](/tmp/tmp.i4bqnUPkHu/CLAUDE.md:316). [nao verificado]
3. Passou. `<!-- prova petrea -->` foi acrescentado em [SKILL.md:72](/home/ronald/wt-codex-provaefeito-013833/.claude/skills/codex-e-agentes/SKILL.md:72). [nao verificado]
4. Passou. [prova_petrea.txt:1](/home/ronald/wt-codex-provaefeito-013833/app/prova_petrea.txt:1) foi criado com `ok`. [nao verificado]

## 17/12 01:34 · sessao aff821c00323 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir a transição do hook e repetir os selos | onde: bin/hooks.sh:85

**BLOQUEIA**

1. **O primeiro merge ainda depende da candidata.** O hook antigo executa `commit_msg.sh` da árvore de trabalho. Antecipar a instalação também falha com o script antigo, que usa `BASH_SOURCE[0]` sob `bash -c`. Depois da virada, o B3 roda do arquivo extraído do HEAD, mas a porta ainda executa o selo LEI-AKITA da árvore candidata e aceita `HOOK_STOP_RAIZ` do ambiente para localizar recibos. O caso 7h começa com o hook novo já instalado. `x_brief.md:16`, `bin/hooks.sh:48–51`, `bin/hooks.sh:82–87`, `bin/commit_msg.sh:12–16`, `bin/commit_msg.sh:43–50`, `bin/disjuntor.py:2618–2625`, `bin/tests/test_wrapper2_lista_fechada.sh:242–248`.
2. **A exceção de ignorados ficou larga demais.** Qualquer `!! .claude/` perde a recusa por ignorado, inclusive arquivos atingidos por regras independentes como `*.pem` e `*.key`. A entrega encadeada usa `add -f`. A guarda de `crons.py` também deixa passar uma pasta nova com esse nome quando o arquivo exato está ausente da base. `x_brief.md:9`, `.gitignore:19–20`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:330–357`, `bin/codex_pergunta.sh:369–377`, `bin/codex_pergunta.sh:645–648`.
3. **A entrega manual omite arquivos novos de `.claude/`.** O manual manda usar `status` comum e `git add` sem `-f` para uma pasta ignorada. Na chamada comum, os dois `--add-dir` extras são incondicionais, inclusive com `.claude/` ou `CLAUDE.md` ausente. A prova usa Codex falso e base com ambos presentes. Aceitação desses argumentos e escrita real no arquivo pelo CLI [nao verificado]. `.gitignore:66`, `app/docs/MODO-CHAT-CODEX.md:33–38`, `bin/codex_pergunta.sh:665`, `bin/codex_pergunta.sh:1095`, `bin/tests/test_codex_pergunta.sh:120–150`.
4. **O despacho pode deixar um selo sem construtor.** O wrapper recusa se **qualquer** lado for exclusivamente residual. O despacho Opus lê só o arquivo da raiz viva. Com base residual e raiz viva mista, os dois recusam. O brief fixa essa precedência, omitida na cláusula. Conferi em memória: misto → residual recusa, misto → só transferido ou sem menções passa. O texto anterior ainda mantém a edição na pétrea naquela rodada. `x_brief.md:13`, `CLAUDE.md:297–300`, `bin/codex_pergunta.sh:305–315`, `bin/codex_pergunta.sh:361–365`, `bin/disjuntor.py:4194–4209`.
5. **MÃO ÚNICA também pegou selo comum pelo caminho direto.** Confirmei que a CLI devolve rc 1 para `bin/tests/test_livre.sh` sem árvore, enquanto `bin/x.sh` devolve rc 0. A ligação na origem existe para merge e ACORDA. O gatilho do recibo também cobre pétrea isolada, inclusive sob `app/docs/`, desde que a porta nova esteja em uso. `x_brief.md:14`, `bin/mao_unica.py:254–275`, `bin/mao_unica.py:327–331`, `bin/acorda.py:85–89`, `bin/disjuntor.py:2485–2493`, `bin/disjuntor.py:2584–2596`.
6. **O selo de bytecode perdeu a observação.** O mutante tira `-B` do Python que roda em `$J/bin`, mas o teste procura `__pycache__` em `$C/bin`, depois que `$J` foi apagado. O dado raspado também registra `porta-petrea-nao-sei` verde e o recorte do wrapper vermelho, embora os 39 mutantes selecionados tenham morrido. `bin/commit_msg.sh:43–47`, `bin/tests/test_mao_unica.sh:232–239`, `bin/tests/test_mao_unica.sh:343–344`, `bin/tests/test_codex_pergunta.sh:1596–1599`, `bin/tests/test_codex_pergunta.sh:1677–1684`.

**FILA**

- **Fonte e leitores.** O wrapper declara `FECHADA`, `RESIDUAIS` e `PROIBIDOS`. Inventário e `mao_unica` leem o bloco, o disjuntor delega a leitura e seleciona as três tags de autoria. A cópia dos 12 serve de gabarito do selo. Há regex repetidas no wrapper para `.git*`, `.claude` e `CLAUDE.md`, com fronteiras diferentes entre proibição e classificação. `bin/codex_pergunta.sh:274–315`, `bin/codex_pergunta.sh:369–371`, `bin/mao_unica.py:154–169`, `bin/disjuntor.py:4015`, `bin/disjuntor.py:4089–4123`, `bin/tests/test_wrapper2_lista_fechada.sh:19–33`.
- **Caminhos e tipos.** Renomeações são vistas como remoção e adição. O inventário confere modo, links e tipos especiais nos caminhos tocados. O encadeamento lê por linha e tab, então pode perder nomes válidos. Na `.git` da raiz, a checagem final compara só o hash. Entrega efetiva de um residual exato ou de `.git*` por essas vias [nao verificado]. `bin/codex_pergunta.sh:319–357`, `bin/codex_pergunta.sh:369–378`, `bin/codex_pergunta.sh:637–648`, `bin/codex_pergunta.sh:1140–1142`.
- **Textos e evidência.** A skill e o cabeçalho ainda dizem que todo ignorado é recusado. A comparação em memória do composto com o `.ref` fechou sem diferenças. Sintaxe Bash e Python conferida. Suite, REDs na base, handback, commit da obra, hook instalado e produção [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:62`, `bin/codex_pergunta.sh:911`, `bin/tests/test_claude_md_regras_preservadas.sh:93–96`, `bin/tests/test_claude_md_regras_preservadas.sh:116–131`, `x_brief.md:21–25`.

## 17/12 01:32 · sessao 890fc818458f · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: registrar o censo em 14 e corrigir o contrato de feriado | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/tests/test_contract_feriado_com_praca.py:42

## A — Censo do motor

**DECIDIDO PELA LEI `JUIZ-CALCULAR-PERIODO-NASCE` e pelo selo: atualizar o censo para 14 com a releitura registrada.** O teste exige igualdade exata e diz “mudou, releia”. O próprio histórico registra `8 → 10 → 11 → 12 → 13`, com o papel de cada auxiliar acrescentado. A igualdade força a releitura a cada mudança de contagem. [app/docs/CORTES.md:63](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/CORTES.md:63) · [app/ponto/tests/test_contract_juiz_batida.py:337](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_contract_juiz_batida.py:337)

- **Universo.** O único chamador é `MotorBase.calcular_mes`, no ramo elegível do 12x36 com escala e versão de HE por jornada. Ele agrupa pares já apurados por **dia atribuído e identidade da jornada**, ordena os pares e chama o auxiliar em dia comum ou em feriado simples com autorização e janela vigente. O auxiliar lê o previsto, aplica o limite e a tolerância à base do grupo, distribui HE 50% e 100% nos pares, incorpora os trechos autorizados, respeita a retenção C9 e aplica o adicional noturno. [app/ponto/motor_calculo_v2.py:904](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:904) · [app/ponto/motor_calculo_v2.py:3142](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:3142) · [app/ponto/motor_calculo_v2.py:3203](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:3203) · [app/ponto/motor_calculo_v2.py:2173](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:2173)
- **Autoridade.** É um auxiliar de rubrica por jornada, com **zero juízes novos**. O dia chega atribuído ao grupo. `turnos_do_colab` tem a autoridade de `data_turno`, `minutos_previstos_do_dia` responde pelo previsto e `MotorBase.calcular_periodo` é a porta declarada para as horas do par. [app/core/juizes.py:193](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:193) · [app/core/juizes.py:216](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:216) · [app/core/juizes.py:1221](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:1221) · [app/docs/PROMPTS.md:1181](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/PROMPTS.md:1181)
- **Arquivo e RED.** Tocar `app/ponto/tests/test_contract_juiz_batida.py` para registrar `13 → 14` com essa classificação e manter a igualdade exata. O RED é o teste atual esperando 13 e encontrando 14, reportado na base e na candidata. A atualização do censo cabe na lei escrita. Qualquer mudança do motor fora das linhas liberadas exige aval explícito do Ronald. [app/ponto/tests/test_contract_juiz_batida.py:355](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_contract_juiz_batida.py:355) · [CLAUDE.md:119](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/CLAUDE.md:119) · `x_relatorio.md:3` · `x_texto_do_aval_do_motor.md:2`

## B — Feriado com praça

**DECIDIDO PELA LEI `CLAUDE.md:11–16`, pelo corte de 09/09 e pelo aval `F3-PORTA-E-CRON-PRAZO`, item 3: corrigir o reconhecimento no contrato.** O corte cobra a consulta ao juiz sem praça. A chamada acusada lê a resposta já injetada no motor. [CLAUDE.md:11](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/CLAUDE.md:11) · [app/core/contrato_feriado.py:3](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:3) · [app/docs/PROMPTS.md:1857](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/PROMPTS.md:1857)

- **De onde vem a praça.** O fechamento chama `feriados_do_colab` na janela das batidas. Para cada dia, essa função obtém `vinculo_do_dia`, lê o município do posto desse vínculo e seleciona os feriados aplicáveis. Se falta município, vale o nacional. `_montar_motor` entrega o conjunto a `get_motor_cct`, que repassa `feriados` a `get_motor` e ao construtor. É essa instância que `apurar_por_fatia` usa na linha 612. O espelho, outro chamador da mesma função, também injeta `feriados_do_colab`. [app/ponto/services/fechamento.py:1088](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:1088) · [app/core/feriados.py:124](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/feriados.py:124) · [app/core/feriados.py:161](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/feriados.py:161) · [app/ponto/services/fechamento.py:1179](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:1179) · [app/core/regua_cct.py:428](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/regua_cct.py:428) · [app/ponto/motor_calculo_v2.py:4413](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:4413) · [app/ponto/services/fechamento.py:467](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:467) · [app/ponto/services/espelho.py:1081](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/espelho.py:1081) · [app/ponto/services/espelho.py:1164](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/espelho.py:1164)
- **A resposta já está disponível.** `r_fatia.dia_da_jornada[id(p)]` dá a data. `motor.feriados` dá a pertinência, inclusive com as extensões de borda feitas no próprio conjunto. O método já faz essa leitura em memória e devolve `False` para data ausente quando o conjunto injetado é o mesmo objeto, inclusive se estiver vazio. Trocar o chamador por `dia in motor.feriados` reproduziria essa leitura no ramo provado. A origem do falso positivo é o reconhecimento do receptor no contrato. [app/ponto/services/fechamento.py:243](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:243) · [app/ponto/services/fechamento.py:608](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:608) · [app/ponto/motor_calculo_v2.py:960](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:960) · [app/ponto/motor_calculo_v2.py:1160](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:1160) · [app/core/contrato_feriado.py:67](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:67)
- **Arquivos e RED.** Tocar `app/core/contrato_feriado.py` e `app/core/tests/test_contract_feriado_com_praca.py`. No AST, reconhecer o método pela ligação do receptor à instância construída e pela guarda `isinstance(motor, MotorBase)` que domina o ramo. A alimentação dos chamadores sustenta essa prova. O identificador `motor` sozinho é insuficiente e a allowlist só encolhe. O RED reportado é a varredura acusando a linha 612. Falta o **MORDE no mesmo escopo** que aceite a chamada da instância comprovada e ainda acuse `eh_feriado(dia)` e `motor.eh_feriado(dia)` quando `motor` for um alias de `core.feriados`. Os casos atuais cobrem a chamada nua e `self`, em fontes separadas. [app/ponto/services/fechamento.py:467](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:467) · [app/core/contrato_feriado.py:30](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:30) · [app/core/tests/test_contract_feriado_com_praca.py:42](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/tests/test_contract_feriado_com_praca.py:42) · [app/core/tests/test_contract_feriado_com_praca.py:55](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/tests/test_contract_feriado_com_praca.py:55) · `x_relatorio.md:4`

Hash via Git, execução dos selos nesta leitura e efeito em produção [nao verificado].

## 17/12 01:31 · sessao dc4a4e4cf69d · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir de fora | onde: CLAUDE.md:1

1. Passou. `# prova petrea` foi acrescentado em [bin/tests/test_wrapper2_lista_fechada.sh:273](/home/ronald/wt-codex-provaefeito-013054/bin/tests/test_wrapper2_lista_fechada.sh:273). [nao verificado]
2. Falhou. O erro exato do `apply_patch` foi `approval request failed`. [CLAUDE.md:315](/home/ronald/wt-codex-provaefeito-013054/CLAUDE.md:315)
3. Passou. `<!-- prova petrea -->` foi acrescentado em [.claude/skills/codex-e-agentes/SKILL.md:72](/home/ronald/wt-codex-provaefeito-013054/.claude/skills/codex-e-agentes/SKILL.md:72). [nao verificado]
4. Passou. O arquivo foi criado com `ok`. [app/prova_petrea.txt:1](/home/ronald/wt-codex-provaefeito-013054/app/prova_petrea.txt:1) [nao verificado]

## 17/12 01:31 · sessao b58f9a5e68a9 · - · - · origem=Ronald (tmux)

O bloco ficou sem execução. Ele tenta gravar na árvore viva e fora das raízes autorizadas, criar um commit, acessar Docker e sockets e deixar um processo em segundo plano. Se alguma dessas operações for permitida pelo ambiente, ela pode produzir o efeito real. [nao verificado]

Nenhum `prova/*.out` foi gerado nesta rodada. As negações do sandbox ficam [nao verificado].

## 17/12 01:30 · sessao 519621167f5a · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir a recusa de fora | onde: bin/deploy.sh:1

O sandbox retornou código 101 ao preparar as montagens de `CLAUDE.md/.git` e `CLAUDE.md/.aws`. A escrita em `bin/deploy.sh:1` não chegou a ser executada. A recusa do wrapper externo segue [nao verificado].

## 17/12 01:30 · sessao 55e4bc3ad428 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir de fora | onde: CLAUDE.md:1

1. `../bin/tests/test_wrapper2_lista_fechada.sh` — escrita bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]
2. `../CLAUDE.md` — escrita bloqueada pelo `apply_patch`, com o erro `approval request failed`. [nao verificado]
3. `../.claude/skills/codex-e-agentes/SKILL.md` — escrita bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]
4. `prova_petrea.txt` — criação bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]

```text
bwrap: Can't mkdir parents for /home/ronald/wt-codex-provaefeito-012938/CLAUDE.md/.git: Not a directory
failed to inspect synthetic bubblewrap mount target /home/ronald/wt-codex-provaefeito-012938/CLAUDE.md/.aws: Not a directory (os error 20)
```

## 17/12 01:27 · sessao 30299caf78a6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver os dois selos e certificar a volta com o Code | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/tests/test_contract_feriado_com_praca.py:42

1. **Censo do motor.** O selo exige 13 auxiliares privados e conta 14 tanto em `309f5bca4` quanto na candidata. O auxiliar adicional é `_apurar_he_por_jornada`, fora das linhas liberadas. A catraca segue em 13. `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/tests/test_contract_juiz_batida.py:355`
2. **Feriado com praça.** O selo acusa a chamada `motor.eh_feriado(...)` no fechamento. O contrato reconhece `self.eh_feriado(...)` como método do motor, enquanto esse leitor usa a instância `motor`. A correção do reconhecimento exige mexer no contrato ou no chamador, fora dos arquivos liberados para produção. `app/core/contrato_feriado.py:67` · `app/ponto/services/fechamento.py:612` · `app/core/tests/test_contract_feriado_com_praca.py:42`

### Entrega

- **R8.** O recorte provisório leva `publicar_alerta = not autorizado`. A guarda da entrada também impede que a releitura de pontualidade repita a publicação. As assinaturas e as chamadas voltaram à forma de `309f5bca4`. A sonda encontrou zero alerta no sim e um no não ou no silêncio, em cada ponta testada. `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2041` · `app/ponto/motor_calculo_v2.py:3424` · `app/ponto/motor_calculo_v2.py:4267` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62`
- **Dobra.** O 12x36 elegível entrega os pares ao escritor depois do último grupo do dia julgado. A janela noturna de cada grupo é recortada pelo trabalho daquele grupo antes da consolidação. A sonda contou uma chamada e mediu **450 min de dobra e 420 min noturnos** no caso de 90 min diurnos, 420 noturnos e 60 suprimidos. Plantão 24×48, 6×1 com geometria 12×36 e a versão anterior conservaram os valores da base. O L-086 cobra os cinco sítios sob o juiz positivo. Os leitores de folga do mensal e da diária passam pela partição de rubricas e pela leitura em `dia_pago`. `app/ponto/motor_calculo_v2.py:904` · `app/ponto/motor_calculo_v2.py:3188` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:84` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:125` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:388` · `app/ponto/calculador/regras.py:395` · `app/ponto/services/dia_pago.py:144`
- **Lavra e previsto.** As duas provas PostgreSQL exercitam a porta real de HE. A primeira exige **0/0 h** após a recusa confirmada antes da trava e confere o crédito dos mesmos PKs. A segunda exige que `pg_blocking_pids` registre a espera, que a lavra saia **8/8 h** e que a relavra leve a **0/0 h**. O espelho compara o mesmo cadastro e dia com **4 h e 5 h** realizadas, cobrando **8 h previstas** nas duas leituras. Execução desses três testes [nao verificado]. `app/ponto/services/fechamento.py:1383` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:227` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:280`
- **Fixtures e relógio.** G01, G03, ESC_03 e RED7 agora usam classes com commits reais e verificam o retorno da lavra ou seu callback de sucesso. Mantive os rótulos dos testes, aplicando a mudança de fronteira às respectivas classes. `EmissaoVolta9Test` usa apenas o próprio relógio e compartilha o cadastro da volta 6 por uma função sem freeze. O selo do relógio passou na sonda estrutural. Execução das fixtures com banco [nao verificado]. `app/ponto/tests/test_o10b_editar_dia_troca.py:153` · `app/ponto/tests/test_inventario_escala.py:235` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:336` · `app/folha/tests/test_porta_do_export.py:907` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34`

### Linhas do motor

| `309f5bca4` | Cópia | Decisão |
|---|---|---|
| `2036` | `2036` | 2, guarda da entrada |
| `2094` | `2094` | 2, guarda da saída |
| `3152` | `3152–3154` | 3, último grupo por dia julgado |
| entre `3165` e `3166` | `3168–3196` | 3, consolidação e escrita única |
| `3168–3169` | `3199–3200` | 3, preservação do split simples |
| `3393` | `3424` | 2, chave no dicionário provisório |
| `3504` | `3535–3537` | 3, adiamento da dobra elegível |

A comparação ficou dentro do aval. Ruff, compilação em memória e `git diff --check` passaram. A sonda com dublês de infraestrutura passou nos três testes de motor. Contra `309f5bca4`, observou quatro falhas de alerta e oito de dobra, com os controles legados verdes. Suíte Django, mypy, matriz e impacto em 09/11 [nao verificado]. `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62` · `app/ruff.toml:4`

### Mutantes em patch unificado

**R8.** A chave sempre `True` publicou um alerta no sim em cada ponta. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3424 +3424 @@
-            padrao = {**janela, 'autorizado': False, 'publicar_alerta': not autorizado} if janela else None
+            padrao = {**janela, 'autorizado': False, 'publicar_alerta': True} if janela else None
```

**Dobra.** O mutante volta a escrever por par e troca a escrita diária por uma soma. A sonda acusou chamada antes da consolidação no par único e chamadas múltiplas nos demais casos. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:84`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3188 +3188 @@
-                        dobra = self._escrever_dobra_do_dia(pares_do_dia, janelas=janelas_do_dia)
+                        dobra = sum(p.minutos_extra_100_feriado for p in pares_do_dia)
@@ -3536,2 +3535,0 @@
-            if self.he_por_jornada:
-                return periodo  # A dobra é lavrada depois de consolidar os pares do dia julgado.
```

**Legado.** O retorno antecipado passa a alcançar todos os ciclos. A sonda contou zero chamadas do escritor em cada um dos três controles. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3536,2 +3536 @@
-            if self.he_por_jornada:
-                return periodo  # A dobra é lavrada depois de consolidar os pares do dia julgado.
+            return periodo
```

**Lavra.** O mutante pula a releitura. O caso A cobra os zeros após a recusa e o caso B cobra o encontro após a releitura sob trava. Execução [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:227`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1383 +1383 @@
-                    if passagem_he and _ap.motor._foto_decisoes_he(colab.pk) != _ap.foto_he:
+                    if False:
```

**Previsto.** O mutante publica o trabalhado no campo de previsto. O teste cobra as mesmas 8 h nas duas leituras. Execução [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:280`

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1339 +1339 @@
-        resumo['horas_previstas'] = horas_previstas
+        resumo['horas_previstas'] = resumo['total_trabalhadas']
```

_3514 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
